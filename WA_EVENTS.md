# WhatsApp Events — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** calendar-style Events (`eventMessage`, `eventInviteMessage`, `eventCoverImage`), encrypted RSVP (`encEventResponseMessage` / `EventResponseMessage`), "Events v2" app subsystem (`com.whatsapp.eventsv2.*`: local DB, GraphQL sync, MEX push notifications, cover-image pipeline, invite-link/QR), lifecycle (create/edit/cancel/delete/leave), RSVP states, guest/location visibility rules, group vs 1:1 vs community context, companion-device restriction, GraphQL op catalogue, reminders

---

## 1. What it is

An "Event" is a calendar-style object (name, description, time window, location, optional video/voice call link) that can be posted into a 1:1 chat, a group, or shared via a standalone link/QR, with guests able to RSVP (Going / Maybe / Not going). The feature ships over two wire surfaces at once: an ordinary E2E-encrypted chat message (`Message.eventMessage` / `Message.eventInviteMessage`) that renders the invite card in the transcript, and a parallel GraphQL + MEX-push control plane (`com.whatsapp.eventsv2.*`, package new in 2.26.41.6, still present in 2.27.2.2) that keeps a local events database in sync independently of chat history. RSVP crypto (HKDF use case "Event Response", AES-GCM) is shared with reactions/polls/comments and is documented in `WA_MESSAGE_SECRETS.md`; this report covers the event-model and lifecycle layer only.

| Entity | `Message` field | Type (obf.) | Role |
|--------|-----------------|-------------|------|
| `eventMessage` | **75** | `EventMessage` | base calendar event, posted into a chat |
| `encEventResponseMessage` | **76** | `EncEventResponseMessage` (`DRN`) | encrypted RSVP follow-up |
| `eventCoverImage` | **85** | `FutureProofMessage` | generic wrapper, carries the cover photo as a nested `imageMessage` |
| `eventInviteMessage` | **122** | `EventInviteMessage` (`DTQ`) | "Events v2" invite card, superset of `eventMessage` |
| `eventResponses` (repeated) | **61**, on the `WebMessageInfo`-equivalent (`C30626DTu`) | `EventResponse` | per-guest RSVP roll-up carried in history sync |
| `eventAdditionalMetadata` | **64**, same host | `EventAdditionalMetadata` | single `isStale` bool |

All proto fields and the RSVP plaintext fields below were re-read directly from the 2.26.41.6 classes (`DRP`, `DRN`, `DU9`, `E2D`, `C9T8` — **found**) and cross-checked against the top-level `Message` container in `Tools/proto-extractor/research/2.26.41.6/whatsapp-deobfuscated.proto`. Tiers: **found** = read in code/strings, **inferred** = deduced, **unknown** = not resolved.

**Re-verified 2.27.2.2 (2026-12-31, static only, no live test; found).** Wire layer unchanged: `Message` fields 75/76/85/122 and history-sync fields 61/64 keep their numbers, `EventMessage` still 12 fields, `EventInviteMessage` still 13 fields, `EncEventResponseMessage`/`EventResponseMessage` field layout identical (`Tools/proto-extractor/research/2.27.2.2/whatsapp-deobfuscated.proto`). Changed in 2.27.2.2 vs the 2.26.41.6 text: 8 of the 16 GraphQL `doc_id`s listed in §6 rotated (first seen in 2.26.48.10, two rotated again in 2.26.49.6), 3 more Events ops and a third MEX push schema exist (§6, §6.1), and the `EventInviteMessage.status` enum is now recovered (§3). Obfuscated class ids (`DRN`, `DRP`, `DTQ`, `DU9`, `E2D`, `C9T6`/`C9T8`/`C9U0`, `C213509Ao`, ...) and `strNNNN` resource ids below are 2.26.41.6 ids; they rotate per build and were not carried to 2.27.2.2 except where a 2.27.2.2 id is named explicitly.

---

## 2. `EventMessage` (field 75) — base event

Unchanged from the 2.26.35.2-era catalogue; still 12 fields in 2.26.41.6.

| Field | # | Type | Notes |
|-------|---|------|-------|
| `contextInfo` | 1 | `ContextInfo` | standard quoting/mentions carrier |
| `isCanceled` | 2 | bool | set by the cancel action |
| `name` | 3 | string | event title |
| `description` | 4 | string | |
| `location` | 5 | `Message.LocationMessage` | static location pin (lat/long/name/address), *not* live |
| `joinLink` | 6 | string | generic join URL (legacy field; superseded by the Events v2 invite link for new events) |
| `startTime` | 7 | int64 | unix seconds |
| `endTime` | 8 | int64 | unix seconds |
| `extraGuestsAllowed` | 9 | bool | "+1" toggle |
| `isScheduleCall` | 10 | bool | same model used for the "Schedule a call" entry point |
| `hasReminder` | 11 | bool | |
| `reminderOffsetSec` | 12 | int64 | seconds before `startTime` |

`reminderOffsetSec` is populated from a fixed picker (`EventReminderBottomSheet`, strings **found**): "Never", "Time of event", "15 minutes before", "30 minutes before", "1 hour before", "1 day before". The 0/900/1800/3600/86400-second mapping is **inferred** (not read as literals; the picker's option-to-seconds table lives in a class — `BXa`/`C27637BzN` — whose constant pool jadx did not resolve).

---

## 3. `EventInviteMessage` (field 122, obf. `DTQ` in 2.26.41.6, `DA7` in 2.27.2.2) — "Events v2" invite

Grew from 9 to 13 fields across releases; 2.26.41.6 carries all 13, and 2.27.2.2 still carries exactly the same 13 (names and numbers unchanged, found in `DA7`). **Correction to the starting material**: the committed `Messages/eventInviteMessage/info.md` (captured at 2.26.35.2) stops at field 9 (`callLink`) and is missing fields 10–13, confirmed present in this build by direct read of `DTQ`:

| Field | # | Type | Added | Notes |
|-------|---|------|-------|-------|
| `contextInfo` | 1 | `ContextInfo` | base | |
| `eventId` | 2 | string | base | server-assigned event id |
| `eventTitle` | 3 | string | base | |
| `jpegThumbnail` | 4 | bytes | base | inline cover thumbnail |
| `startTime` | 5 | int64 | base | |
| `caption` | 6 | string | base | |
| `isCanceled` | 7 | bool | base | |
| `endTime` | 8 | int64 | base | |
| `callLink` | 9 | string | base | `https://call.whatsapp.com/video/...` style |
| `coverImageHandle` | 10 | string | 2.26.38.10 | media-handle reference, alternative to inline `jpegThumbnail` |
| `locationName` | 11 | string | 2.26.38.10 | human-readable location label |
| `lastUpdatedTsUsec` | 12 | int64 | 2.26.38.10 | microseconds; advances on every `UpdateEvent` |
| `status` | 13 | int32 (open enum) | **2.26.41.6** | event-level status; enum class not recoverable statically |

`status` (13) is the only new wire field in the 2.26.41.6 release. In 2.26.41.6 its enum member names were **unknown** at the proto level (jadx could not recover the backing class for this open-enum int32).

**Changed in 2.27.2.2 (found):** the backing enum is recoverable. `DA7` parses field 13 through `X/DeB.forNumber(int)`, and `DeB` carries `UNKNOWN=0, ACTIVE=1, CANCELED=2, SUSPENDED=3, DELETED=4, LEFT_EVENT=5, REMOVED_FROM_INVITE_LIST=6` (smali constants read directly; the extracted `.proto` still shows only a synthesised `DeB_UNSET` stub). It is an event/invitation lifecycle state: it lines up with the cancel/suspend/delete/leave/remove-guest actions in §8 and is a different vocabulary from the RSVP enums in §5.3 (no GOING/MAYBE). That it is populated by the server on every invite or only on state changes is **unknown**; the ids `DA7`/`DeB` are 2.27.2.2-specific. The GraphQL `UpdateEvent.status` variable (§6) is a plausible but unconfirmed analogue of the same state set; no shared wire representation is proven.

---

## 4. `eventCoverImage` (field 85) — cover photo wrapper

`FutureProofMessage { optional Message message = 1; }` — the same generic wrapper used for `lottieStickerMessage`, `statusMentionMessage`, etc. No event-specific fields; the nested `message` carries an ordinary `imageMessage`. Consumer code (`EventCoverImageLoader`, `EventCoverImageThumbnailCreator`, `EventCoverImageUrlResolver`) treats it as a normal image attachment — no additional validation beyond generic wrapper unwrapping was found.

Events v2 also supports **preset** cover images (`EventPresetCoverImagesRepository`, GraphQL-fetched catalogue, `cover_image_blob`/`is_preset_image` variables on `CreateEvent`/`UpdateEvent`) as an alternative to a user-uploaded photo.

---

## 5. RSVP: `encEventResponseMessage` and `EventResponseMessage`

### 5.1 Wire shape (found, `DRN`/`DRP`/`E2D` read directly)

| Carrier | Field | # | Type |
|---------|-------|---|------|
| `EncEventResponseMessage` (`DRN`, field 76) | `eventCreationMessageKey` | 1 | `MessageKey` (`BD5`) |
| | `encPayload` | 2 | bytes |
| | `encIv` | 3 | bytes |
| `EventResponseMessage` (`DRP`, the AES-GCM plaintext) | `response` | 1 | enum `E2D` |
| | `timestampMs` | 2 | int64 |
| | `extraGuestCount` | 3 | int32 |

`E2D` values (found, `E2D.java`): **0 UNKNOWN, 1 GOING, 2 NOT_GOING, 3 MAYBE**. (2.27.2.2, found: the same enum is `DdK`, proto type `EventResponseType`, identical members and values; `EventResponseMessage` is still `response`=1, `timestampMs`=2, `extraGuestCount`=3, with `extraGuestCount` an `int32`.)

This directly confirms `WA_MESSAGE_SECRETS.md` §"encEventResponseMessage **76**" and resolves a conflict in the auto-extracted proto dump (`Etc/whats-new-2.26.41.6/deep/social-and-messaging.md`, which — due to a field-name-recovery bug noted in its own text, "missing name slot at field #3" — lists `EventResponseMessage` as `timestampMs=1, extraGuestCount=2, field3=3`). The direct class read (`DRP`'s `BUILD_MESSAGE_INFO` field-order string and `RESPONSE_FIELD_NUMBER=1`/`TIMESTAMP_MS_FIELD_NUMBER=2`/`EXTRA_GUEST_COUNT_FIELD_NUMBER=3` constants) settles it: **`response` is field 1, not field 3.**

### 5.2 Send path (found, `DU9.ADr`)

`DU9` (event-response use-case handler, extends `F2P`) builds a `DRP` from an app-level `C9T8` enum (`UNKNOWN=0, GOING=1, NOT_GOING=2, MAYBE=3` — numerically identical to `E2D`, confirming it is a straight 1:1 mirror via converter `EW0.A01`) plus a timestamp and `extraGuestCount` int, encrypts it with HKDF use case `"Event Response"` via `MessageSecretCryptoHelper` (`C33285Eeb.A03`), and wraps the ciphertext/IV/original-message-key into a `DRN`. `AAl()` stamps the outgoing stanza's `<meta event_type="response">`. Crypto detail (HKDF derivation, AES-GCM, AAD = `targetId‖0x00‖modifier`, sender/LID retry) is **not repeated here** — see `WA_MESSAGE_SECRETS.md` §2–9, 16.

### 5.3 Three more RSVP-shaped enums (found) — a gotcha

Besides the wire enum `E2D` and its mirror `C9T8`, the app defines at least three *other* RSVP-status enumerations with **different member orderings**, each used in a different layer:

| Enum (obf.) | Members (ordinal) | Used for |
|---|---|---|
| `E2D` | 0 UNKNOWN, 1 GOING, 2 NOT_GOING, 3 MAYBE | wire plaintext `EventResponseMessage.response` |
| `C9T8` | 0 UNKNOWN, 1 GOING, 2 NOT_GOING, 3 MAYBE | app-level mirror of `E2D`, passed into `DU9.ADr` |
| `C9T6` | 0 GOING, 1 NOT_GOING, 2 MAYBE, 3 NO_RESPONSE | local `dbValue` ordering (`EventRsvpBottomSheet`, local DB), **no UNKNOWN slot**, has `NO_RESPONSE` instead |
| `C9U0` | `serverValue` strings: `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `GOING`, `MAYBE`, `NOT_GOING`, `NO_RESPONSE` | GraphQL `rsvp_status` variable (`UpdateEventRsvp`, `JoinEventViaLink`) |

This resolves part of the "RSVP enum unknown" gap noted for the GraphQL surface in `Etc/whats-new-2.26.41.6/deep/social-and-messaging.md`: the `rsvp_status` **GraphQL** variable takes the literal strings `GOING` / `MAYBE` / `NOT_GOING` / `NO_RESPONSE` (found, `C9U0.serverValue`, consumer `C207188s3.B2x()` reading key `"rsvp_status"`). The wire-proto `EventInviteMessage.status` (field 13, §3) enum class was unrecovered in 2.26.41.6 and is **not proven** to share this vocabulary; in 2.27.2.2 it is recovered as the lifecycle enum `DeB` (§3), which does not.

(2.27.2.2, found: the `C9T6` local enum is unchanged, `GOING=0, NOT_GOING=1, MAYBE=2, NO_RESPONSE=3` with a `dbValue` field, now `X/N4H`; the GraphQL `rsvp_status` string enum with `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`/`GOING`/`MAYBE`/`NOT_GOING`/`NO_RESPONSE` exists in two copies, `X/N67` and `X/N68`; no member change.)

A fifth, separate set of integer "status label" values (found, `C2115191e.A00`, used for the chat-forward/preview chip) maps `1 GOING, 2 GOING_WITH_GUEST, 3 NOT_GOING, 4 MAYBE, 5 NOT_RESPONDED, 6 CANCELED, default CREATOR` — a UI debug/display label set, not a wire value.

---

## 6. Events v2 GraphQL surface (`www` schema, found doc_ids)

16 persisted operations (15 `www` + 1 `mex`) existed in the 2.26.41.6 `whatsapp-android-www_client_persist_ids.json`/mex catalog; 2.27.2.2 has 19 (18 `www` + 1 `mex`, see the 2.27.2.2 table below); variables recovered from APK call sites (documented in `Querys/www/guides/events.md`, which this report cross-checked rather than re-deriving).

| Op | doc_id (2.26.41.6) | Op | doc_id (2.26.41.6) |
|----|--------|----|--------|
| `CreateEvent` | `27122934507384369` | `UpdateEvent` | `27442441785378771` |
| `DeleteEvent` | `24671535952543811` | `UpdateEventRsvp` | `27592470423757790` |
| `GetEvent` | `27529572846713636` | `ListEvents` | `27633532006268526` |
| `GetEventCoverImage` | `28048111841543330` | `AddEventInvitations` | `28162575909992756` |
| `GetEventLinkPreview` | `27639296169058396` | `RemoveEventInvitations` | `27696932319970038` |
| `GetOrCreateEventInviteLink` | `26392982740362906` | `RemoveSelfEventInvitation` | `27063717026648637` |
| `JoinEventViaLink` | `27669318929396727` | `RotateEventInviteLink` | `27134834146102810` |
| `ValidateCachedEventIDs` | `27508030125525954` | mex `LogEventInviteCreate` | `27409709725288255` |

**Changed in 2.27.2.2 (found, read from the shipped `client_persist_ids` assets and re-checked in `Querys/www/research/<version>/`):** the `doc_id`s of 8 ops rotated; the other 8 are unchanged. Rotation was first seen in 2.26.48.10 (none in 2.26.45.10/47.6); `GetEvent` and `JoinEventViaLink` rotated again in 2.26.49.6; 2.27.2.2 equals 2.26.49.6 for all Events ops. Persisted `doc_id`s are never `tested` against a live server.

| Op | doc_id (2.27.2.2) | Status vs 2.26.41.6 |
|----|--------|-----|
| `CreateEvent` | `29727161516972974` | rotated |
| `GetEvent` | `30061625710097374` | rotated (twice) |
| `GetEventLinkPreview` | `29125143903844645` | rotated (twice) |
| `JoinEventViaLink` | `40372299142415213` | rotated (twice) |
| `ListEvents` | `29170478519276516` | rotated |
| `AddEventInvitations` | `29376320798686684` | rotated |
| `RemoveEventInvitations` | `29504337342536946` | rotated |
| `UpdateEventRsvp` | `29926921576891681` | rotated |
| `UpdateEvent`, `DeleteEvent`, `GetEventCoverImage`, `GetOrCreateEventInviteLink`, `RemoveSelfEventInvitation`, `RotateEventInviteLink`, `ValidateCachedEventIDs`, mex `LogEventInviteCreate` | as in the 2.26.41.6 table | unchanged |
| `CreateEventGroupChat` | `29983411581263470` | **new** (first seen 2.26.45.10; `doc_id` rotated in 48.10 and 49.6) |
| `NotifyEventHostPushName` | `40572844648981290` | **new** (first seen 2.26.45.10) |
| `SendEventInviteSms` | `28445289165145593` | **new** (first seen 2.26.48.10) |

The three new ops (call-site string literals read in 2.27.2.2, found; the exact variable nesting was not traced, so the variable lists are handles, not a verified schema): `CreateEventGroupChat` (response field `xwa_event_create_group_chat`; literals `event_id`, `group_name`, `members`, `disappearing_messages_duration_sec` and a settings block with `admin_approval_required`, `history_sharing`, `members_can_add_members`, `members_can_edit_settings`, `members_can_invite_via_link`, `members_can_send_messages`; response carries `event_id`, `event_last_updated_ts_usec`, `invitation_last_updated_ts_usec`; call-site class `X/Oqk` in 2.27.2.2) creates a chat group tied to an event; `NotifyEventHostPushName` (`xwa_event_notify_host_push_name`: `event_id`, `push_name`, `target_recipient_lid`, success flag; `X/CbU`) tells an invitee the host's display name; `SendEventInviteSms` (`xwa_event_send_invite_sms`: `event_id`, `invite_code`, `participants`, `pushname`, `entry_point`, response `server_sent_sms`; same `X/CbU` class) asks the server to send an invite by SMS to a non-WhatsApp participant. What each op does is **inferred** from names and variable literals; no request or response was captured.

Key recovered variables (found): `CreateEvent`/`UpdateEvent` take `chat_jid`, `description`, `max_additional_guests`, `is_group_based_event`, `is_shareable`, `cover_image_handle`/`cover_image_blob`/`is_preset_image`, `location_address`/`location_web_url`, `call_link_media_type`, `call_link_waiting_room_enabled`; `UpdateEvent` additionally takes `clear_location`, `clear_location_coordinates`, `hide_invitee_list`, `link_id`, `status`. `UpdateEventRsvp`/`JoinEventViaLink` take `event_id`/`link_token`, `rsvp_status`, `extra_guest_count`. The variable lists in this paragraph are from 2.26.41.6 call sites (not re-read in 2.27.2.2; `CreateEvent` call-site class was `C24618ArU`). Transport is `inferred` (persisted-`doc_id` POST, same pattern as other `www` ops); no traffic was captured.

### 6.1 MEX push notifications (found, distinct from the GraphQL pull above)

`DefaultEventsNotificationRepository` parses two **MEX** push payload schemas — `xwa2_notify_event_on_invite` and `xwa2_notify_event_on_update` (literal node names in thrown exceptions, found; in 2.27.2.2 the `on_invite` literal is still in `DefaultEventsNotificationRepository` and `on_update` is in `X/OkA`) — carrying `start_ts_sec`, `cover_image.handle`/`cover_image.uri`, location, and call-link fields, and upserts them straight into the local events DB (`DefaultLocalEventsDataSource.upsertEvents`). This means an event can appear in a device's local Events list **without** the device ever having received the chat-message plane (`eventMessage`/`eventInviteMessage`) for it — the server actively pushes invite/update notifications through MEX independent of chat delivery. On first invite, the local RSVP status defaults to `NO_RESPONSE` (`C9T6.A05.dbValue`).

**New in 2.27.2.2 (found):** a third MEX push schema, `xwa2_notify_event_on_host_push_name_publish`, is parsed by the same repository (`upsertCreatorPushNameFromMex`; validation errors name `published_ts_usec` and `push_name`, e.g. "push_name is blank") and writes the event creator's push name into the local DB. It pairs with the `NotifyEventHostPushName` op (§6). The 2.26.41.6 text knew two schemas; whether the third existed in 41.6 was not checked.

---

## 7. Local storage and legacy bridge

`EventsDatabaseDataSource` (Room-style local DB) is the canonical store for Events v2; `GraphqlEventsDataSource` fills it from the ops in §6; `FMessageEventsDataSource` bridges the **older** chat-message-only model (`eventMessage`/`eventInviteMessage` as plain `FMessage` rows, class `C213509Ao` — also the class gating `messageSecret` generation for event messages per `WA_MESSAGE_SECRETS.md` §"prepare send") into the same `observeEventPreviews()` stream the UI consumes. Practically: an event created by an older client (or before Events v2 existed) still renders from the chat message; an Events-v2-created event is DB-backed and GraphQL-synced, with the chat message acting as the shareable invite card.

---

## 8. Lifecycle actions

| Action | Who | Mechanism | Effect |
|--------|-----|-----------|--------|
| **Create** | any chat member (group) / either party (1:1) / anyone with a QR-eligible context | `CreateEvent` (GraphQL) then `eventInviteMessage` posted to chat | server assigns `eventId`; `EventComposerFragment` collects name/description/time/location/cover/reminder/guest toggle/call-link media type |
| **Update** | host | `UpdateEvent` (GraphQL); `lastUpdatedTsUsec` (field 12) advances | targeted notification text depending on which fields changed: "Event date has been updated.", "...date and location...", "...date and time...", "...date, time and location...", "...location has been updated.", "...time has been updated.", "...time and location..." (all found, distinct strings per diff) |
| **Cancel** | host | sets `isCanceled`/`status`; confirmation dialog "Cancel event" / "Are you sure you want to cancel this event?" | "Event canceled"; push text "%1$s canceled %2$s"; "Guests can no longer respond to the event." / "You can no longer respond to the event." — RSVP closes |
| **Delete** | host | `DeleteEvent` (GraphQL) | removed from the host's local events list; chat invitation message(s) remain visible; "People on the guest list will see the event has been deleted." |
| **Leave** | guest | local action, no RSVP change implied | guest stops receiving further event updates: "You can only see event changes made before you left." |
| **Remove guest** | host | removes guest; **resets the invite link** (`RotateEventInviteLink`) | "Guest removed and event link reset" — explicit anti-rejoin measure so a removed guest's copy of the link stops working; removing a guest who joined via link does **not** retroactively invalidate others who already used that link |
| **Report event** | guest | sends report to WhatsApp | "No one in the event will know about this report."; may also trigger leaving the event |
| **Suspend** (moderation) | server-side (policy enforcement) | distinct from cancellation | "Event suspended", "can't be changed right now"; a locked state the host cannot edit out of |

(2.27.2.2, found/inferred: the lifecycle states in `DeB` (§3: ACTIVE, CANCELED, SUSPENDED, DELETED, LEFT_EVENT, REMOVED_FROM_INVITE_LIST) mirror these actions one to one; the mapping from action to the exact status value written on the wire is **inferred**. A host can additionally create a group chat for the event (`CreateEventGroupChat`) and trigger an SMS invite for non-WhatsApp invitees (`SendEventInviteSms`), see §6; both are new vs the 2.26.41.6 text.) The 2.26.41.6 UI strings above were spot-checked as still present in the 2.27.2.2 `strings.xml` (update/cancel/delete/leave/remove-guest/report/suspend texts).

Removing invitees individually (`RemoveEventInvitations`) is separate from removing a joined guest (`RemoveEventGuestUseCase`); `AddEventInvitations`/`RemoveSelfEventInvitation` round out invite-list management.

---

## 9. RSVP UI and states

`EventRsvpBottomSheet` offers four radio options bound to resource ids `rsvp_going_btn`, `rsvp_going_with_guest_btn` (shown only when `extraGuestsAllowed` is set and the viewer picks a guest count > 0), `rsvp_not_going_btn`, `rsvp_maybe_btn`; no button is checked for the unanswered/`NO_RESPONSE` state. Labels (found, strings.xml): "Going", "Going with guest", "Maybe", "Not going". A guest can additionally bring a plus-one count (`extraGuestCount`, wire field 3 of `EventResponseMessage`), gated by `EventMessage.extraGuestsAllowed` (field 9) / `"You can't turn off 'Allow guests' for this event."` once guests have already RSVP'd with a plus-one.

Non-WhatsApp-user RSVP is explicitly supported through the join link: `"Guests can respond even if they're not on WhatsApp."` — `JoinEventViaLink` takes `rsvp_status` directly without an authenticated WA session, i.e. the encrypted `encEventResponseMessage` path is not the only RSVP channel; link-based RSVPs go through plaintext GraphQL instead.

---

## 10. Visibility and privacy model

This is the most important "do not confuse" fact about Events: unlike ordinary chat content, **event metadata is explicitly disclosed to the server**, not purely E2E-opaque.

| String (found) | Resource | Meaning |
|---|---|---|
| "Event details will be visible to guests and WhatsApp." | `str19d9` | name/description/time/location are readable server-side (consistent with them being GraphQL `CreateEvent`/`UpdateEvent` variables, not only encrypted proto bytes) |
| "Event details are visible to guests and WhatsApp. Your personal messages and calls remain end-to-end encrypted." | `str1a3f` | explicit scoping: the E2EE guarantee is *not* extended to event details |
| "Your name and response will be visible to other guests and WhatsApp." | `str1a08` | RSVP identity + answer is also server-visible (consistent with `UpdateEventRsvp` being a plaintext GraphQL mutation, separate from the encrypted `encEventResponseMessage` chat-plane echo) |
| "Respond to see the event location and more." / "Respond to see location" | `str19c7`/`str19c4` | location is **gated behind RSVP** for guests who haven't answered yet |
| "You can only see guests in your contacts or who you've messaged on WhatsApp." | `str1974` | guest-list visibility is capped to the viewer's own contact/chat graph, not a full roster |
| "Anyone with the link can see the event and share it with others, even if they're not on WhatsApp." | `str198b` | the invite link/QR bypasses membership entirely — link possession is the access control |

So: the `encEventResponseMessage` E2E encryption (HKDF + AES-GCM, §5, `WA_MESSAGE_SECRETS.md`) protects the RSVP payload **in the chat transcript / against the relay**, but the same RSVP answer and the event's own metadata are independently sent to the server in plaintext over the GraphQL control plane for sync, discovery, and link-based (non-WA) guests. The two planes are not mutually exclusive — they coexist for the same event.

---

## 11. Group vs 1:1 vs community context

- **1:1 chat**: either party can create an event; `is_group_based_event` GraphQL variable is false.
- **Group chat**: `is_group_based_event: true`; the composer shows "Created for:" with the group identified; invites can additionally be sourced from group membership (`EventInviteFromGroupsLoadController`, `EventInviteGroupFetcher`) letting a host invite people from other shared groups.
- **Community**: Events surface at the community level too — "Events in announcements", "Community events", "See all community events" (found strings) — a community-wide events list distinct from a single group's events.
- **Standalone / link-based**: an event need not be tied to any chat; `GetOrCreateEventInviteLink` + `EventInviteLinkQrActivity` produce a shareable link/QR independent of chat membership (§10, `str198b`).

`eventMessage`'s companion-support classification (`WA_MESSAGE_SECRETS.md` §15, `CompanionSupportVerifier`) allows the stanza `type="event"` on a linked (companion) device — i.e. the invite bubble can still be *received and stored* there — but interacting with it is blocked: `EventsCompanionRedirectDialog` + string `"To view or respond to this event, use WhatsApp on your primary device."` (found) redirects companion-device users away from the Events v2 UI entirely. This is a deliberate split: stanza-level delivery is companion-safe, feature-level interaction is primary-device-only.

---

## 12. Reminders and notifications

| Mechanism | Trigger | Found/Inferred |
|---|---|---|
| `hasReminder`/`reminderOffsetSec` (wire fields 11/12 of `EventMessage`) | host-configured, picker options Never / Time of event / 15 min / 30 min / 1 hour / 1 day before start | found (UI strings); seconds mapping inferred |
| Always-on start notification | "Guests also get notified at the time of the event." (`str1a47`) | found — independent of the custom reminder, every guest gets a notification when the event starts |
| "Allow precise event reminders" | OS permission prompt for exact-time alarms | found |
| Update notifications | text varies by which fields changed (§8) | found |
| Cancellation notification | "%1$s canceled %2$s. See event" | found |
| MEX push (`xwa2_notify_event_on_invite`/`_on_update`) | server-initiated sync, independent of chat delivery | found (§6.1) |

---

## 13. Feature flags

No numeric feature-flag IDs gating Events v2 behavior were recovered in this pass — unlike `WA_MESSAGE_SECRETS.md`'s isolated boolean/int gatekeeper call sites, the `eventsv2.*` package's dependency-injection accessors (`C05T.A00(NNNNN)`, `C05Z.A00(NNNNN)`) are component/singleton lookup ids, not flag reads, and no `AbstractC...Gatekeeper`-style boolean check tied to a numeric flag was found guarding event creation, RSVP, or the companion redirect. The two flags already documented for the shared RSVP crypto path remain the relevant ones: **15791** (event-response modifier LID→PN conversion in 1:1 chats; 2.27.2.2, found: named `LID_ONE_TO_ONE_MIGRATION_EVENT_RESPONSE_FORCE_PN_JID`, default `false`, referenced from the use-case dispatcher `EPi`) and the companion-allowlist/message-type-classifier machinery in `WA_MESSAGE_SECRETS.md` §15–16. Unknown whether a separate kill-switch gates the Events v2 UI itself.

**2.27.2.2 additions (found, from the research archive's dev-beta sweep, `Etc/dev-beta-features-2.27.2.2/`):** the deep-link router `DeepLinkActivity` has a reject reason `event_link_disabled` (reason int 35), so event links can be gated off at the deep-link layer (the controlling prop was not traced); and AB prop **38517** (bool, shipped `false`, debug `true`) is listed as referenced by `EventInviteLinkActivity` (+1 other class). I did not re-resolve 38517 inside `EventInviteLinkActivity` itself (the constant appears in helper classes), and what the prop switches is **inferred** (invite-link UI behaviour), not read.

---

## 14. Baileys

No `eventMessage`/`eventInviteMessage` send or receive handling, and no `encEventResponseMessage` RSVP encryption, was found in `baron-baileys-v2` 1.5.17 beyond what `WA_MESSAGE_SECRETS.md` §17 already documents for the shared add-on crypto path (it can decrypt an incoming `encEventResponseMessage` using the generic use-case table, but no event-specific sender or event-model code exists). `eventMessage` and `eventInviteMessage` are otherwise plain `Message` fields and sendable via `snowi.sendjson` with the scalar fields in §2/§3 — composing one does not require the crypto helper at all, only `encEventResponseMessage` (the RSVP) does. No GraphQL client for the `www` ops in §6 exists in Baileys; those require a persisted-`doc_id` GraphQL POST path that is not implemented.

| Topic | Baileys | Android |
|---|---|---|
| Send `eventMessage`/`eventInviteMessage` | plain `Message` field, reachable via `snowi.sendjson` | same |
| Encrypt `encEventResponseMessage` | not implemented (decrypt-only, generic use-case path) | `DU9.ADr` + `MessageSecretCryptoHelper` |
| Events v2 GraphQL ops (§6) | not implemented | `GraphqlEventsDataSource` |
| MEX push sync (§6.1) | not implemented | `DefaultEventsNotificationRepository` |

---

## 15. Error cases / gotchas

| Symptom | Cause | Note |
|---|---|---|
| RSVP decrypt fails / error 51 | wrong original-message key, or sender/target namespace (PN vs LID) mismatch | shared with poll vote / comment path, see `WA_MESSAGE_SECRETS.md` §18 |
| Event visible in Events list but never appeared in chat | MEX push (`xwa2_notify_event_on_invite`) synced it independently of chat delivery | §6.1 |
| Location/guest-list missing for an invitee | not yet RSVP'd (location gated), or guest not in viewer's contacts/chat history (guest-list capped) | §10 |
| Removed guest can still RSVP via old link | guest removal resets the link for *that* guest's record but other holders of the already-shared link are unaffected | §8, `str19ed` |
| "Can't change event" / event locked | event is suspended for policy reasons, not merely canceled | §8 |
| Event shows a lifecycle state the report's §8 table did not list (2.27.2.2) | `EventInviteMessage.status` (13) carries `DeB` (ACTIVE/CANCELED/SUSPENDED/DELETED/LEFT_EVENT/REMOVED_FROM_INVITE_LIST) | §3 |
| Companion device can't open the event | Events v2 interaction is primary-device-only even though the stanza itself is companion-deliverable | §11 |
| `EventInviteMessage.status` (13) can't be parsed/produced precisely (2.26.41.6) | enum class not recoverable in 2.26.41.6; recovered in 2.27.2.2 as `DeB` (§3); not the GraphQL `rsvp_status` vocabulary | §3, §5.3 |

---

## 16. Key distinctions

| This | Not this |
|---|---|
| `eventMessage` (field 75, base, 12 fields, unchanged since pre-41.6 and in 2.27.2.2) | `eventInviteMessage` (field 122, `DTQ`, 13 fields, the active "Events v2" card) |
| `encEventResponseMessage` (E2E-encrypted RSVP echo in the chat) | `UpdateEventRsvp`/`JoinEventViaLink` (plaintext GraphQL RSVP, server-visible) |
| Cancel (sets `isCanceled`, closes RSVP, event stays visible) | Delete (removes from host's list; chat invites remain, marked deleted) |
| Delete (host-initiated, affects host's copy + marks deleted for others) | Leave (guest-initiated, guest stops seeing further updates) |
| Suspend (server moderation lock) | Cancel (host action) |
| Remove guest + reset link (host, invalidates *that* guest's link copy) | Remove invitation (host, before guest has joined) |
| `E2D`/`C9T8` wire-mirroring RSVP enum (GOING=1, NOT_GOING=2, MAYBE=3, UNKNOWN=0) | `C9T6` local-DB enum (GOING=0, NOT_GOING=1, MAYBE=2, NO_RESPONSE=3) — different ordering, same concept |
| `C9U0` GraphQL `rsvp_status` string enum (`GOING`/`MAYBE`/`NOT_GOING`/`NO_RESPONSE`) | `EventInviteMessage.status` (field 13) wire enum `DeB` in 2.27.2.2 (event lifecycle: ACTIVE/CANCELED/SUSPENDED/DELETED/LEFT_EVENT/REMOVED_FROM_INVITE_LIST), unrecovered in 2.26.41.6 |
| Guest-list visibility (capped to viewer's contacts) | Event visibility via link/QR (open to anyone holding the link) |

---

## 17. Complete flow (group event, create → RSVP → update)

```
[Host]                                   [WhatsApp server / GraphQL+MEX]           [Guest]
   │ CreateEvent (GraphQL, www)                   │                                   │
   │  chat_jid, description, location, cover──────▶ stores event, assigns eventId     │
   │◀──────────────────────────────────────────── eventId                             │
   │ compose eventInviteMessage (eventId,          │                                   │
   │   coverImageHandle, locationName, ...)        │                                   │
   │ <message type="event"> (E2E, chat plane)──────┼──────────────────────────────────▶ renders invite card
   │                                                │  xwa2_notify_event_on_invite      │
   │                                                ├──────────────────────────────────▶ event appears in
   │                                                │  (MEX push, independent of chat)    Events list too
   │                                                │                                   │ opens EventRsvpBottomSheet
   │                                                │                                   │ picks Going/Maybe/Not going
   │                                                │◀───────── UpdateEventRsvp (GraphQL, plaintext rsvp_status)
   │                                                │◀───────── encEventResponseMessage (E2E, chat plane)
   │  guest list / "Going" badge updates            │  xwa2_notify_event_on_update?     │
   │  (location now visible to guest)               │  (on edits)                       │
   │                                                │                                   │
   │ UpdateEvent (change location/time)─────────────▶ lastUpdatedTsUsec advances         │
   │                                                ├──────────────────────────────────▶ "Event date and location
   │                                                │                                      have been updated."
```

---

## 18. Unknowns

| Item | State |
|---|---|
| `EventInviteMessage.status` (field 13) enum member names | resolved in 2.27.2.2 (`DeB`, found, §3); was unrecoverable in 2.26.41.6; relation to GraphQL `UpdateEvent.status` strings still unconfirmed |
| `reminderOffsetSec` exact seconds per picker option | inferred (0/900/1800/3600/86400), constant pool not resolved |
| Join-link / QR URL format (`chat.whatsapp.com/event/...` or similar) | not found in strings or manifest intent filters in this pass (not re-checked in 2.27.2.2) |
| Numeric feature-flag IDs gating Events v2 creation/RSVP/companion-redirect | not found in 2.26.41.6; 2.27.2.2 only adds the invite-link prop 38517 (inferred role) and the `event_link_disabled` deep-link reject (see §13) |
| Exact relationship between `EventInviteMessage.status` and the local `C9T6`/`C9T8` app enums | not traced; `DeB` (2.27.2.2) has a different member set from `C9T6`/`C9T8`, so they are not the same enum |
| "Require approval to join" (`str1a34`) behavior | string found; code path not traced |
| Whether `eventResponses`(61)/`eventAdditionalMetadata`(64) history-sync fields are populated on outgoing history sync, incoming, or both | not traced |
