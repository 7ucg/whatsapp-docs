# WhatsApp Groups & Communities — Full RE Report
**Version:** 2.26.41.6 (membership-approval/join-approval wire surface additionally verified on 2.26.45.10; 2.27.2.2 spot-check noted inline, report not fully re-verified) | **Date:** 2026-11-15
**Scope:** Group vs. community structural model (parent group, linked sub-groups, default sub-group, general chat), JID addressing, legacy `w:g2`/`w:gp2` wire surface, the `whatsapp-android-mex` group/community GraphQL operation catalog, creation/invite/admin-action flows, invite links, and community join approval (`QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`, the legacy `w:g2` fallback, and the inferred `JoinMembershipForm` submit op).

---

## 1. What it is

A WhatsApp **community** is not a distinct addressable entity. It is a **group** — same JID space, same `<group>` node parser, same `wa_group_admin_settings` table — that plays the role of a **parent group** for a set of **linked sub-groups**. This report pulls together the group/community model that is otherwise scattered across [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2 (classification, addressing), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (DB tables), [WA_REPORTING.md](WA_REPORTING.md) (the `w:g2` report-to-admin surface) and [WA_POLLS.md](WA_POLLS.md) (default-subgroup poll variant), and adds the group/community MEX operation catalog and the 2.26.45.10 community join-approval finding.

### 1.1 Entities

| Entity | Addressing | Relation | Tier |
|--------|-----------|----------|------|
| Group | own `@g.us` JID | — | found |
| Community | **same** `@g.us` JID space as a group; classified, not separately typed | is a group acting as a parent | found |
| Parent group | `<group>` node type **1** (`parent` child present) | top of a community | found |
| Linked sub-group | `<group>` node type **2** (`linked_parent jid` child) | `linked_parent jid` points at the parent's JID | found |
| Default sub-group | `<group>` node type **3** (`default_sub_group` child) | auto-created sub-group of a community; `group_type` **3** locally, also the trigger for `pollCreationMessageV2` (WA_POLLS §1) | found |
| General chat | `<group>` node type **6** (`general_chat` child) | community-wide announcement-style chat | found |
| Normal group | `<group>` node type **0** | no community relation | found |

Classification and parent-JID extraction: `C23201A1a.A01` (type 0/1/2/3/6 above), `C23201A1a.A03` (reads the parent JID from `linked_parent jid`) — both `found` in [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.3, re-cited here rather than re-derived (ids are the 2.26.41.6 ones). `membership_approval_mode` for a sub-group defaults from `parent/default_membership_approval_mode="request_required"`.

(2.27.2.2, `found`, rg over smali) The classifier is now `X/JRR.A02` in the group-node parser `X/JRR` (id rotated; re-resolved by its string literals). Checked order: `parent` child -> **1**; else `default_sub_group` child -> **3**; else `general_chat` child -> **6**; else `linked_parent` child -> **2**; else **0**. So a node with both `parent` and `default_sub_group` classifies as 1. The `parent/default_membership_approval_mode` = `request_required` default is still read in the same class. The type table above is unchanged.

---

## 2. Addressing and participant model

Condensed from [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1–2.2 (full detail there; group-history-specific fields omitted here):

- `<group>` node, legacy path `C23201A1a.A0C` (shared with group notifications); a MEX/SMAX twin exists (`AbstractC23204A1d`, `AN6`, `C23690AKd`). (2.27.2.2: parser class is `X/JRR`; the literals `creator_pn`, `s_o_pn`, `lid`, `phone_number`, `display_name`, `username`, `join_time`, `group_history_sent` are all still present there, `found`. The class ids above are 2.26.41.6 and were not re-mapped.)
- Core attrs: `id`, `creation`, `subject`, `s_t`/`s_o`/`s_o_pn`, `creator`/`creator_pn` (the `_pn` twins carry the phone JID next to a LID).
- `addressing_mode` (`lid` / `pn`) — stored in `wa_group_admin_settings.addressing_mode`; anything other than `pn` is read as `lid`.
- `<participant jid lid phone_number type display_name username join_time group_history_sent>` (`C23201A1a.A05`, `C23205A1e.A0J`). `type` is the per-group role attribute behind admin status; `jid`/`lid`/`phone_number` carry the two address forms depending on `addressing_mode`.

No separate `community_jid` or `newsletter_jid`-style key exists anywhere in the client — confirmed with fresh code evidence in §11.3 below, consistent with §1's "community is a group" model.

---

## 3. Legacy wire protocol (`w:g2` / `w:gp2`)

Pre-MEX group operations still run as binary XMPP IQs under namespace `w:g2`; `w:gp2` is listed as one of the `notification` push-stanza variants (`Protocols/xml-stanzas`, `Protocols/xmpp-namespaces-android` namespace inventories, `found`). Concrete, structurally-recovered example (`found`, `WASmaxGroupsGetGroupInfoRPC`):

```
iq[id=<stanzaId>, to=<groupJid>, type="get", xmlns="w:g2"]
  query[request=<string>, phash=<string?>]
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (optional, min=0 max=1)
```

(2.27.2.2: the `add_request` child with `code` and `expiration` literals is still parsed in `X/QzB`; the RPC class ids above/below are 2.26.41.6 ids and the IQ shape was not re-traced.) Response variants: `ClientError` / `ServerError` / `Success` (full group metadata: participants, subject, creation, description, ephemeral settings). The same namespace carries unrelated group operations documented elsewhere in this repo and not repeated here:

- Report-to-admin (`<iq to=groupJid type=set xmlns=w:g2><reports><report message_id=.../></reports></iq>`) and the admin-report toggle (`allow_admin_reports`/`not_allow_admin_reports`) — [WA_REPORTING.md](WA_REPORTING.md) §9.
- The membership-approval-requests legacy fallback — §11.2 below.

---

## 4. MEX GraphQL surface

`whatsapp-android-mex` persisted-query catalog, `found in` the shipped `whatsapp-android-mex_client_persist_ids.json` asset. `doc_id` values rotate every APK build (95 rotations logged between 2.26.41.6 and 2.26.45.10, `Querys/graphql-diff-2.26.41.6-to-2.26.45.10.md` in the research archive) — the `doc_id (2.26.41.6)` columns below are the original snapshot; the `doc_id (2.27.2.2)` columns were read from the 2.27.2.2 `whatsapp-android-mex_client_persist_ids.json` (`found`, nothing `tested`). Only `CreateGroup` rotated between 2.26.49.6 and 2.27.2.2 (`Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); of the 21 group ops below that were in the 2.26.41.6 catalog, 13 changed `doc_id` since then and 8 did not (marked `=`). The Android catalog is 260 ops in 2.27.2.2 (252 in 2.26.49.6).

### 4.1 Group operations (21)

| Operation | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Type |
|---|---|---|---|
| `AddParticipantsToGroupV2` | `28425601030437902` | `29208808405467271` | Mutation |
| `AddParticipantsToGroupsV3` | `26857242513977310` | `29552535667666170` | Mutation |
| `AddParticipantsToInteropGroup` | `25732168276369451` | = | Mutation |
| `AllowNonAdminGroupCreation` | `32024438593867697` | = | Query |
| `CreateGroup` | `38588807217433890` | `29845454451756663` | Mutation |
| `GetPreRegGroupAddRequestsQuery` | `25018599251091282` | `24289956657350147` | Query |
| `GroupMembershipRequestUpdate` | `29469157542702726` | `28746221238391491` | Mutation |
| `GroupsCreateInteropGroup` | `25726817620301611` | = | Mutation |
| `GroupsStoreAndSendInvitesSMSMutation` | `27018112604523582` | = | Mutation |
| `GroupsStoreInvitesSMSMutation` | `25508574885415377` | = | Mutation |
| `JoinMembershipForm` | absent (new in 2.26.45.10 catalog) | `28997137096573014` | unknown |
| `LeaveInteropGroup` | `25346167795013271` | = | Query |
| `QueryBatchGetGroups` | `28340966318889583` | `40195257903454045` | Query |
| `QueryGroupInfo` | `38342717635376065` | `29285896334373480` | Query |
| `QueryGroupInfoByCode` | `27616410928049563` | `29181721814794962` | Query |
| `QueryInteropGroupInfo` | `32734144032867938` | `39533770812933291` | Query |
| `QueryLinkedGroupInfo` | `28221051120830416` | `29322349470692183` | Query |
| `QueryMembershipApprovalRequests` | `28845604101745223` | `28584744077887639` | Query |
| `QueryParticipatingGroups` | `28394594513526802` | `41042376402019827` | Query |
| `QuerySuggestedGroups` | `26012055225051917` | `24787010514300288` | Query |
| `SetGroupProperty` | `24688994337458819` | = | Mutation |
| `SetGroupResetInviteLink` | `24812851838367451` | = | Mutation |

The table has 22 rows: the heading's "21" counts the ops present in the 2.26.41.6 catalog; `JoinMembershipForm` is the 22nd (absent from it).

#### 4.1a Group operations not in the 2.26.41.6 table (2.27.2.2)

The research archive's `group` bucket holds 32 ops in 2.27.2.2 (`Querys/mex/group.md`): the 22 above plus the 10 below, all `found` in the 2.27.2.2 catalog and absent from the 2.26.41.6 catalog. Four of them (`GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `RemoveGroupParticipants`) are new in 2.27.2.2 vs 2.26.49.6; the other six were already in the catalog at 2.26.49.6 or earlier (exact first-seen version not re-derived here). Callers below were found by rg over the 2.27.2.2 smali (class ids rotate, so the readable `com/whatsapp/...` names are the stable handle); function column is `inferred` from names and variables unless stated.

| Operation | doc_id (2.27.2.2) | Caller / variables (`found`) | Function |
|---|---|---|---|
| `GroupJoin` | `29530803659920714` | `com/whatsapp/community/mex/MexJoinSubgroupApi.joinSubgroup`; `mode` = `JOIN_LINKED_SUBGROUP`, `parent_group_jid`, `subgroup_jid`, `join_linked_subgroup_metadata` inside `group_join_metadata`; result types `XWA2ParticipantSuccess` / `XWA2ParticipantError` | join a community's linked sub-group (`inferred`) |
| `GroupRevokeAddRequests` | `29070987819270580` | no caller found: the name string does not occur in the smali | `unknown` (name suggests revoking add requests) |
| `GroupUpdateParticipantProperty` | `40529848596662073` | `com/whatsapp/group/acknowledge/MexAcknowledgeGroupApi.acknowledgeGroup`; vars `group_id`, `acknowledge`. `AcknowledgeGroupHelper` still holds the legacy `w:g2` ack path (pref `group_ack_unsent_gjids`); per the research archive a default-off AB prop (id 45522) selects the MEX path (`inferred`) | set a per-participant property; the only caller found acknowledges a group |
| `RemoveGroupParticipants` | `31077259161862970` | `X/0bn` (group manager) and `com/whatsapp/community/product/CommunityMembersViewModel`; vars `group_id`, `participants_v2`, `input` | remove members from a group or community (`inferred`) |
| `QueryMembershipForm` | `28900677919617443` | `X/P8J` (class id rotates) | read a group's membership form (`inferred`, variables not recovered) |
| `QueryMembershipFormRequests` | `29191635107172217` | `X/R04`, log tag `MembershipFormAdminApi` | admin-side list of membership-form requests (`inferred`) |
| `QueryGroupRootKey` | `28957279197275836` | `X/Qzf` | group root-key fetch (`inferred` from name; see `group_root_key_mapping`, §12) |
| `GroupIntegritySignalsQuery` | `29546466778291252` | `com/whatsapp/integrityfeatures/GroupIntegrityFeaturesFetcher` | group integrity-signal fetch (`inferred`) |
| `GetPreRegGroupSetupQuery` | `30376131075307164` | `X/CdW` | pre-registration group setup (`inferred`) |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` | `X/Ccy` | pre-registration group invites (`inferred`; `PreRegGroupInviteMessageSender` exists in `com/whatsapp/invite/delivery/`) |

### 4.2 Community operations (4; 5 in 2.27.2.2)

| Operation | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Type |
|---|---|---|---|
| `QueryCommunityParticipantCount` | `31981537024824321` | `24831282379859022` | Query |
| `QueryCommunityParticipants` | absent (new in 2.27.2.2) | `30855910830677640` | Query |
| `QuerySubgroupParticipantCount` | `24784259781196779` | `24822575720735250` | Query |
| `QuerySubgroups` | `25554052094203120` | `25830962826503979` | Query |
| `UpdateCommunityOwner` | `24781435194845316` | `=` | Mutation |

`QueryCommunityParticipants` (new in 2.27.2.2, `found`): caller `com/whatsapp/community/mex/MexGetLinkedGroupsParticipantsApi.getParticipantJids`, variable `group_id`, returns participant JIDs of the community's linked groups (function `inferred` from the class and log strings). `GroupJoin` (§4.1a) is the community sub-group join op.

No `CreateCommunity`-named operation exists in this catalog — `unknown` whether community creation is a client-local wizard that chains `CreateGroup` + linking calls, or a server-side implicit promotion of a group to parent; not resolved in this pass.

### 4.3 Variables recovered from APK call sites (`found`)

| Operation | Variables | Call site |
|---|---|---|
| `CreateGroup` | `participants`, `subject`, `expiration_time_in_sec`, `trigger`, `member_add_mode`, `member_link_mode`, `member_share_group_history_mode`, `username`, `user_lid` | `X/C36500G6k.java` |
| `CreateGroup` (2.27.2.2) | strings in the `CreateGroupApiHandler` (`X/RIu`, `found`) beyond the 2.26.41.6 list: `properties`, `encryption_keys`, `membership_form_key`, `group_encryption_key` (checked to be 32 bytes), `membership_form` with `questions`, `key_id`, `public_key_payload` (checked to be 1 to 2048 bytes), plus `create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`, `description_id`, `bot_jid`, `tctoken`, `privacy_token`. The same class also builds the legacy `w:g2` `create` IQ, and the literals were not separated per transport, so which strings are MEX variables is `unknown`. The creator can attach encrypted-membership-form keys at creation time (`inferred` from names). | `X/RIu` (2.27.2.2) |
| `AddParticipantsToGroupV2` | `mode`, `user_lid`, `username`, `group_id`, `participants`, `add_participants_metadata`, `input` | `X/C08600aH.java` |
| `AddParticipantsToGroupsV3` | `mode`, `group_ids`, `participants`, `tctoken`, `privacy_token`, `add_participants_metadata` | `X/RunnableC24380AnV.java` |
| `QueryGroupInfo` | `group_jid`, `query_context`, `input` | `X/C08630aK.java` |
| `QueryGroupInfoByCode` | `invite_code`, `query_context`, `get`, `input` | `X/C08600aH.java` |
| `QueryLinkedGroupInfo` | `group_jid`, `sub_group_jid_hint`, `query_context`, `input` | `X/JOF.java` |
| `QueryBatchGetGroups` | `group_jid`, `query_context`, `groups`, `request_context` | `X/FGG.java` |
| `QueryParticipatingGroups` | `input` | `X/C16710ou.java` |
| `GroupMembershipRequestUpdate` (2.27.2.2) | `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` (`found`; previously "call site not traced") | `X/Cdo` (2.27.2.2) |
| `JoinMembershipForm` (2.27.2.2) | `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token`, `reporting_token_version`; the join-metadata modes in the same builder are `USE_INVITE_LINK` (`invite_code`), `ACCEPT_ADD_REQUEST` (`add_request_code`, `admin`, `expiration`, `group_jid`), `JOIN_LINKED_SUBGROUP` and `RETRY_MEMBERSHIP_REQUEST` (`group_jid`). See §11.2. | `X/Rgw` (2.27.2.2) |
| `SetGroupProperty` | see §9 | `X/A18.java`, `X/A19.java` |
| `SetGroupResetInviteLink` | `group_id`, `query_context`, `group_input`, `group_jid`, `max_use`, `seconds_for_expiry` | `X/C54392a5.java` (changed in 2.27.2.2: the builder `X/BH9` sets only `group_jid`; the strings `max_use` and `seconds_for_expiry` do not occur anywhere in the 2.27.2.2 smali, so the 2.26.41.6 variable list is not confirmed for this build) |
| `AllowNonAdminGroupCreation` | `allow_non_admin_sub_group_creation` (bool) | `com/whatsapp/community/mex/AllowNonAdminSubGroupCreationGraphQlHandler.java` |
| `QuerySuggestedGroups` | `group_input` | `com/whatsapp/community/mex/GetSuggestedGroupsGraphQlHandler.java` |
| `QuerySubgroups` | `group_input` | `com/whatsapp/community/mex/GetSubgroupsGraphQlHandler.java` |
| `UpdateCommunityOwner` | `new_role`, `group_id`, `role_updates`, `user_jid` | `com/whatsapp/community/mex/TransferCommunityOwnershipGraphQlHandler.java` |
| `GroupsStoreAndSendInvitesSMSMutation` | `server_sent_sms`, `participants`, `entry_point`, `is_bundle_invite`, `participant`, `group_jid` | `com/whatsapp/invite/api/ServerSentGroupInviteMutationHelper.java`, `com/whatsapp/invite/ui/SMSPreviewGroupInviteBottomSheetFragment.java` |
| `GroupsStoreInvitesSMSMutation` | `partcipants` (sic), `group_jid` | `X/C67052zD.java` |
| `AddParticipantsToInteropGroup` | `gid`, `participants`, `jid`, `input` | `X/C3ZT.java` |
| `QueryInteropGroupInfo` | `gid`, `group_input` | `X/C3ZT.java` |

The rest (`GetPreRegGroupAddRequestsQuery`, `GroupsCreateInteropGroup`, `LeaveInteropGroup`, `QueryCommunityParticipantCount`, `QuerySubgroupParticipantCount`) have no static call site recovered: `unknown`, likely sending `{}`.

(2.27.2.2 re-check, `found`: the readable-named handlers `AllowNonAdminSubGroupCreationGraphQlHandler`, `GetSuggestedGroupsGraphQlHandler`, `GetSubgroupsGraphQlHandler`, `TransferCommunityOwnershipGraphQlHandler` still exist under `com/whatsapp/community/mex/` with the variable names above (`new_role`, `role_updates`, `allow_non_admin_sub_group_creation`). The `X/...` call-site ids in the table are 2.26.41.6 ids and rotated; the strings `membership_approval_mode_enabled`, `limit_sharing_trigger`, `limit_sharing_enabled`, `previous_id`, `member_share_group_history_mode`, `sub_group_jid_hint`, `add_participants_metadata`, `server_sent_sms`, `is_bundle_invite` and `partcipants` (sic) are all still present in 2.27.2.2 smali, so those variable names stand.)

---

## 5. Creating a group

`CreateGroup` (§4.3) sets `member_add_mode`, `member_link_mode`, `member_share_group_history_mode` at creation time — the same three admin properties `SetGroupProperty` later edits (§9). `trigger` is a string entry-point tag (`found`, exact value set not enumerated this pass).

(2.27.2.2, `found`) `CreateGroup` `doc_id` rotated `29552849597631736` (2.26.49.6) -> `29845454451756663`. The handler (`CreateGroupApiHandler`, `X/RIu`) rejects a request that has both a `<parent/>` and `<participant/>` child (string `cannot have both <parent/> and <participant/> tags`), so a community (parent) is created without participants; it also carries the membership-form and group-encryption-key strings listed in §4.3. That reading of the parent/participant rule comes from the error string only (`inferred`).

---

## 6. Invite links and invites

| Item | Detail | Tier |
|------|--------|------|
| Reset/create invite link | `SetGroupResetInviteLink`: `group_id`, `group_jid`, `max_use`, `seconds_for_expiry` (2.27.2.2: only `group_jid` is set by the builder `X/BH9`; the other three names are not in the 2.27.2.2 smali, see §4.3) | found (2.26.41.6); partly unconfirmed in 2.27.2.2 |
| Resolve an invite code | `QueryGroupInfoByCode`: `invite_code` -> group info | found |
| SMS invite (bundle) | `GroupsStoreAndSendInvitesSMSMutation`: `participants`, `entry_point`, `is_bundle_invite`, `server_sent_sms` | found |
| SMS invite (store only) | `GroupsStoreInvitesSMSMutation`: `group_jid`, participants | found |
| Allow/deny list | DB `wa_group_add_allow_list`, `wa_group_add_black_list` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |
| Non-WhatsApp invites | DB `group_non_wa_invites` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |

### 6.1 `groupInviteMessage` wire form

`Message.groupInviteMessage`, field **28**, nested type `Message.GroupInviteMessage` (found in WAProto.proto):

| Field | # | Type |
|-------|---|------|
| `groupJid` | 1 | string |
| `inviteCode` | 2 | string |
| `inviteExpiration` | 3 | int64 |
| `groupName` | 4 | string |
| `jpegThumbnail` | 5 | bytes |
| `caption` | 6 | string |
| `contextInfo` | 7 | ContextInfo |
| `groupType` | 8 | enum `GroupType` |

`GroupType`: `DEFAULT` = 0, `PARENT` = 1 — the invite message itself distinguishes a plain group invite from a community (parent-group) invite, consistent with §1's "community is a classified group" model. A second, unrelated top-level `GroupInviteMessage` type exists elsewhere in the same proto file; this table covers only the nested `Message.GroupInviteMessage` used by field 28.

(2.27.2.2, `found`) The extracted 2.27.2.2 proto still has `groupInviteMessage = 28` and `GroupInviteMessage` fields 1-8 with the same numbers and types as the table. The extractor emits `GroupType` only as a single unset stub, so the `DEFAULT` = 0 / `PARENT` = 1 values are not re-confirmed from this build (kept from the WAProto source above). The 2.26.49.6 to 2.27.2.2 proto diff has no group-invite or group/community delta.

---

## 7. Participants: add, suggest, enumerate

| Operation | Purpose (inferred from name + variables) |
|---|---|
| `AddParticipantsToGroupV2` / `V3` | add one or more users to one or more groups |
| `QueryParticipatingGroups` | list groups the caller is in |
| `QueryBatchGetGroups` | batch metadata fetch for a set of group JIDs |
| `QuerySuggestedGroups` | community/group suggestions surface; DB `member_suggested_groups_v2` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) |
| `QuerySubgroups` / `QuerySubgroupParticipantCount` / `QueryCommunityParticipantCount` | community-level counts over the linked sub-groups |

The `<participant type=...>` attribute (§2) carries the per-group admin/role flag, and `group_participant_user.rank` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §3.6) persists it locally — so admin rank exists as a concept, but no explicit promote/demote or remove-participant MEX operation was found in the 2.26.41.6 catalog (the 21/4 group/community ops above are exhaustive for 2.26.41.6). **Unknown**: whether that path still runs purely as a legacy `w:g2` participant-list IQ (consistent with `AddParticipantsToGroupV2`'s own name implying a V1 predecessor existed) or under some operation name outside the `group`/`community` name-substring buckets; not resolved in this pass.

(changed in 2.27.2.2) The catalog now has a remove-participants op: `RemoveGroupParticipants` (`31077259161862970`; vars `group_id`, `participants_v2`, `input`; callers `X/0bn` and `CommunityMembersViewModel`, `found`), plus `GroupUpdateParticipantProperty` (`40529848596662073`) and `QueryCommunityParticipants` (`30855910830677640`), see §4.1a/§4.2. Promote/demote is still unresolved: the only `GroupUpdateParticipantProperty` caller found is the group-acknowledge path, so it is `unknown` whether role changes use it. `X/0bn` also still holds legacy `w:g2` participant IQ literals (`add`, `remove`, `revoke`, `admin`, `found`), so the MEX ops sit next to the legacy path (`inferred` transport migration; for the acknowledge path the research archive records the MEX branch as default-off behind an AB prop).

---

## 8. Interop groups (brief)

`AddParticipantsToInteropGroup`, `GroupsCreateInteropGroup`, `QueryInteropGroupInfo`, `LeaveInteropGroup` — a parallel small set of group operations for third-party-bridged ("interop") groups. Out of scope here beyond listing them; see [WA_INTEROP.md](WA_INTEROP.md) for the interop consent/bridge model they plug into.

---

## 9. Admin settings — `SetGroupProperty`

**Variables** (`found`, `X/A18.java`, `X/A19.java`; 2.27.2.2: op builder is `X/CCk`, and every variable name in the table below is still present as a string in the 2.27.2.2 smali, e.g. `membership_approval_mode_enabled` in `X/Av4`, `limit_sharing_*` in `com/whatsapp/limitsharing/LimitSharingSettingActivity`; the `doc_id` is unchanged, `24688994337458819`):

| Field | Type | Meaning | Tier |
|-------|------|---------|------|
| `group_id` | str | target group | found |
| `subject` | str | group name | found |
| `description` | str | group description | found |
| `previous_id` | str | optimistic-concurrency / prior-value marker (inferred) | inferred |
| `member_add_mode` | str | who can add members (`all_member_add` / other, mirrors the legacy `<member_add_mode>` child, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1) | found |
| `member_link_mode` | str | invite-link permission mode (inferred from name) | inferred |
| `member_share_group_history_mode` | str | `ADMIN_SHARE` / `ALL_MEMBER_SHARE`, full enum and system-message mapping in [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4 — not repeated here | found |
| `membership_approval_mode_enabled` | bool | turns join-request gating on/off for this group — see §11 | found |
| `limit_sharing`, `limit_sharing_enabled`, `limit_sharing_trigger` | str/bool/str | forwarding-limit toggle for this group (inferred: "limit sharing" forwarding restriction) | inferred |
| `input` | str | wrapper/context object (unresolved shape) | unknown |

Server-side notification counterpart and the full `wa_group_admin_settings` column list (`restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `require_membership_approval`, `addressing_mode`, `allow_member_labels`, …) are in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4 — cross-referenced, not duplicated.

---

## 10. Community-specific structure

| Item | Detail | Tier |
|------|--------|------|
| Sub-group enumeration | `QuerySubgroups` (`group_input`) | found |
| Sub-group/community counts | `QuerySubgroupParticipantCount`, `QueryCommunityParticipantCount` | found (ops exist), unknown (variables) |
| Linked-group lookup | `QueryLinkedGroupInfo` (`group_jid`, `sub_group_jid_hint`) — resolves a sub-group given its parent | found |
| Linked-group participants (2.27.2.2) | `QueryCommunityParticipants` (`group_id`) via `MexGetLinkedGroupsParticipantsApi` — participant JIDs of the community's linked groups | found (op, caller, variable); function inferred |
| Join a linked sub-group (2.27.2.2) | `GroupJoin`, mode `JOIN_LINKED_SUBGROUP` (`parent_group_jid`, `subgroup_jid`) via `MexJoinSubgroupApi` | found |
| Ownership transfer | `UpdateCommunityOwner` (`new_role`, `group_id`, `role_updates`, `user_jid`) | found |
| Non-admin sub-group creation toggle | `AllowNonAdminGroupCreation` (`allow_non_admin_sub_group_creation` bool) | found |
| Default-subgroup poll variant | `pollCreationMessageV2` is the poll slot used when the chat is a default sub-group (`group_type == 3`) — [WA_POLLS.md](WA_POLLS.md) §1, §3.3 | found |
| DB tables | `subgroup_info`, `community_settings`, `group_relationship` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4) | found |

---

## 11. Membership approval and community join approval

### 11.1 Groups: request-to-join gating

`membership_approval_mode_enabled` (`SetGroupProperty`, §9) turns on admin-gated joining for a group; `wa_group_admin_settings.require_membership_approval` is the persisted flag ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). For a **sub-group** of a community, the default comes from the parent instead: `parent/default_membership_approval_mode="request_required"` (§1.1, `C23201A1a`). Pending-request storage is split by who can approve: `group_membership_approval_requests` (admin-visible) and `non_admin_group_membership_approval_requests`; `group_membership_form_questions` holds admin-configured questions a joiner must answer, and `group_membership_count` tracks aggregate counts (all `found`, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). `group_membership_form_questions` is the concrete client-side evidence that a membership-form flow exists — directly relevant to `JoinMembershipForm` below.

(2.27.2.2, `found`) Two more local tables belong to the form flow: `group_membership_form_submissions` (admin side: `request_status`, `membership_form_submission`, `membership_form_submission_ciphertext_hash`, `membership_form_submission_state`, keyed by `group_jid` + `requester_jid`; the research archive's `Etc/app-data-root/db-wa.md` lists it as backed up in `wa-backup.db`) and `group_membership_form_requester_answers` (requester side, written by `X/Rgw`, log tags `group_membership_form_requester_answers/save` and `/replace`). The 2.27.2.2 smali holds a `GroupRootKeyJoinAnswersCrypto` decrypt path (`X/REr`: log `decryptAnswers/cryptoFailed` and `keyMissing`, `ML-KEM-1024 decapsulated shared secret unexpected size`, AES-GCM with 12-byte IV and 32-byte key checks). Reading: form answers are stored encrypted and decrypted by the approving admin with a group root key; this is `inferred` from the class names and strings, the key schedule was not traced. All table names above are present in the 2.27.2.2 smali (checked by rg for every table in §12).

### 11.2 Wire surface: MEX primary path + legacy fallback

`com/whatsapp/group/data/GroupFetchAllMembershipApprovalRequestsJob` (`found`, 2.26.45.10 smali; class and package name re-confirmed in 2.27.2.2) implements "fetch pending join requests awaiting admin approval" for a `groupJidRawString`, gated at runtime by `LX/00E;->A0G(LX/00E;LX/00g;)Z` against flag id `LX/4WC;->A04` (read via `LX/00U;->A03(0x10d4)`). Those gate ids are the 2.26.45.10 ones; in 2.27.2.2 no `0x10d4` literal exists in the job, which reads its MEX-vs-legacy switch through a config-flag object (`LX/BfK;->A08`, id label only) with `LX/07T;->A1M`, so the 2.26.45.10 flag id is not carried over:

| Path | Condition | Mechanism |
|------|-----------|-----------|
| MEX | flag on | `GraphQlCallInput` with `query_context="INTERACTIVE"` and the target `GroupJid`, operation **`QueryMembershipApprovalRequests`** on namespace `whatsapp-android-mex` |
| Legacy binary IQ | flag off (`LX/0RD` fallback) | `<iq type="get" xmlns="w:g2" to="<group_jid>" id="..."><membership_approval_requests/></iq>` |

`doc_id` for `QueryMembershipApprovalRequests` rotates normally across builds: `28845604101745223` (2.26.41.6) → `28584744077887639` (2.26.45.10); the same `28584744077887639` is in the 2.27.2.2 catalog (no rotation 2.26.45.10 to 2.27.2.2, `found`). The admin approve/deny mutation, `GroupMembershipRequestUpdate`, is the counterpart (`29469157542702726` → `28746221238391491`, same normal-rotation pattern, `28746221238391491` also in 2.27.2.2); its call site was not traced for 2.26.45.10, but it is the only admin-side group-membership mutation in the catalog that approves or rejects requests (§4.1). (2.27.2.2) Call site found in `X/Cdo`: variables `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` — one mutation carries both approve and reject lists.

(2.27.2.2, `found`) The job has a **third path** next to MEX and legacy: a branch calls `X/R04` (`MembershipFormAdminApi`, MEX op `QueryMembershipFormRequests`, §4.1a), and AB prop id `0x73e9` (29673) is read in the same job via `LX/07T;->A1J`. That the prop gates this branch, and that it means "fetch membership-form requests for groups that have a form", is `inferred` (the branch conditions were not fully decoded). The job also carries fetch-budget and timeout log strings (`Membership review fetch budget exhausted`, `Pending membership requests timed out`), which the 2.26.45.10 description above does not mention (whether they are new in 2.27.2.2 is `unknown`, no old tree). The `INTERACTIVE` query context and the legacy `<membership_approval_requests/>` IQ under `xmlns="w:g2"` are still in the job.

`JoinMembershipForm` (doc_id `28997137096573014`, unchanged in 2.27.2.2) is genuinely new to the 2.26.45.10 catalog — absent from 2.26.41.6, not a rotation of an existing op. Its name, combined with the `group_membership_form_questions` table (§11.1), makes it the best candidate for the submit-side "answer the admin's membership-form questions and request to join" mutation. For 2.26.45.10 its call site was not traced: **inferred**, not found.

(2.27.2.2, `found`) The call site is now located: `X/Rgw` builds a `GraphQlCallInput` named `JoinMembershipForm` on `whatsapp-android-mex` with `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token` and `reporting_token_version`. The same builder fills `group_join_metadata` with one of four modes (`USE_INVITE_LINK`, `ACCEPT_ADD_REQUEST`, `JOIN_LINKED_SUBGROUP`, `RETRY_MEMBERSHIP_REQUEST`; §4.3), and the same class stores the requester's answers in `group_membership_form_requester_answers`. So the join request, the encrypted form answers and the reporting token travel in one mutation; whether the op is sent for every join or only when a membership form exists is `unknown` (the builder branches on a form payload being present; the other branch was not decoded). The role "submit encrypted membership-form answers while joining" stays `inferred` from variable names; response shape `unknown`; not `tested`.

### 11.3 Community join approval specifically (2.26.45.10, found; re-checked 2.27.2.2)

New package `com/whatsapp/community/product/joinapproval/`, one class: `CommunityJoinApprovalNuxBottomSheet` — a local UI explainer sheet ("you'll need admin approval to join this community"), not a network call site itself.

- Constructed by `LX/3IN;->C3f` with bundle args `"group_jid"` (the community's own JID, read as a raw group JID string) and `"community_name"`.
- Primary-button handler `LX/3Ge;->C3f`, `pswitch_28`: reads the stored `GroupJid`, calls `LX/122;->A01(Context, GroupJid, Integer)Intent`, starts it via `LX/0KC;->A02`, dismisses the sheet.
- (2.27.2.2, `found`) The class `com/whatsapp/community/product/joinapproval/CommunityJoinApprovalNuxBottomSheet` is still the only class in that package and is still constructed with `"group_jid"` and `"community_name"` bundle args, now from `X/4zE`; `X/3P1` reads its fields. The two handler ids above are 2.26.45.10 ids and were not re-resolved.

**Key finding:** the community is addressed by `group_jid`, not a distinct `community_jid`/`newsletter_jid`-style key — direct code confirmation, not just naming convention, of the §1/§2 "community is a group" model. There is no `Community*ApprovalRequests`-style operation anywhere in the catalog; a community's pending join requests ride the exact same `QueryMembershipApprovalRequests` / `GroupMembershipRequestUpdate` MEX pair (and the same legacy `w:g2` fallback) a plain group uses, because the membership-approval job only ever sees a `groupJidRawString`.

### 11.4 Verdict

| Claim | Tier |
|-------|------|
| Community addressed by `group_jid`, same code path as groups | found |
| List pending requests: MEX `QueryMembershipApprovalRequests` | found |
| Approve/deny: MEX `GroupMembershipRequestUpdate` | found (op catalogued; call site `X/Cdo` found in 2.27.2.2, vars `group_id`, `approve_participants`, `reject_participants`) |
| Legacy fallback: `<iq xmlns="w:g2"><membership_approval_requests/></iq>` | found |
| Feature gate selecting MEX vs. legacy | found (flag id `0x10d4`, 2.26.45.10, not its current rollout state; not carried over to 2.27.2.2, see §11.2) |
| Third path: membership-form requests via `QueryMembershipFormRequests` (2.27.2.2) | found (op, caller `X/R04`, AB prop `0x73e9` read in the job); gate role inferred |
| `JoinMembershipForm` is built client-side with the variables listed in §11.2 (2.27.2.2) | found |
| Submit side is `JoinMembershipForm` (role of the op) | inferred |
| `JoinMembershipForm` response shape, server validation | unknown |
| Server-side acceptance/validation logic | unknown (static analysis only, no traffic capture) |

---

## 12. Local storage cross-reference

Full column lists are in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md); this is a pointer table, not a duplicate:

| Table | Role |
|-------|------|
| `wa_group_admin_settings` | per-group admin settings (addressing mode, history, approval, forwarding limit, ...) |
| `group_participant_user`, `group_past_participant_user`, `group_participant_device` | current/past participants, rank, per-device sender-key state |
| `group_membership_approval_requests`, `non_admin_group_membership_approval_requests` | pending join requests, split by approver visibility |
| `group_membership_form_questions` | admin-configured membership-form questions (§11.1, §11.2) |
| `group_membership_form_submissions`, `group_membership_form_requester_answers` (2.27.2.2) | admin-side stored submissions (encrypted, state column) and requester-side saved answers, §11.1 |
| `group_membership_count` | aggregate counts |
| `subgroup_info`, `community_settings`, `group_relationship` | community/sub-group structure |
| `member_suggested_groups_v2` | suggested-groups surface |
| `group_suspension_appeal` | group-level suspension appeal state |
| `group_non_wa_invites` | invites to non-WhatsApp contacts |
| `group_root_key_mapping` | sender-key root mapping |

---

## 13. Baileys / velowa implementation notes

All group/community MEX ops use the same `w:mex` IQ envelope as every other persisted query in this repo (`Protocols/mex-graphql`, `graphql-invocation-guide.md`):

```js
const res = await sock.query({
  tag: 'iq', attrs: { to: 's.whatsapp.net', type: 'get', xmlns: 'w:mex' },
  content: [{ tag: 'query', attrs: { query_id: '<doc_id>' },
    content: Buffer.from(JSON.stringify({ queryId: '<doc_id>', variables })) }],
})
```

Legacy group metadata/participant fetch stays on `w:g2` and is already implemented by most WA Web libraries (`groupMetadata`, `groupQuery`-style calls); membership approval needs the IQ from §11.2 added explicitly — most libraries do not query it.

| Why it fails | Fix |
|---------------|-----|
| Hardcoded `doc_id` for any group/community op | `doc_id` rotates every APK build (confirmed: 4 group ops rotated between 2.26.38.10 and 2.26.41.6 alone; 13 of the 21 ops in §4.1 differ between 2.26.41.6 and 2.27.2.2, and `CreateGroup` rotated again from 2.26.49.6 to 2.27.2.2); refresh from a current catalog extraction, don't pin |
| Assuming membership-approval is always legacy `w:g2` | It is feature-flagged; once the flag is on server-side for an account, pending requests only surface via MEX `QueryMembershipApprovalRequests` — implement both paths or MEX-only going forward |
| Assuming a community has its own JID type | It does not — address it with the parent group's own `@g.us` JID, same as any group op |
| Trying to submit a gated join request programmatically | `JoinMembershipForm`'s variable names are `found` (2.27.2.2, §11.2) but the answers are sent as `encrypted_payload` under a `key_id` plus a `reporting_token`; the key and payload construction and the response were not traced, so not implementable with confidence yet |

---

## 14. Key distinctions

- **Community is a classified group, not a separate entity.** No `community_jid`; the community's own JID is a group JID with node type 1 (`parent`).
- **`member_share_group_history_mode`** (who may share recent history with new joiners, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4) is unrelated to **`membership_approval_mode_enabled`** (join-request gating, §9/§11) — both are `SetGroupProperty` fields but control different features.
- **`w:g2` report-to-admin** ([WA_REPORTING.md](WA_REPORTING.md) §9) and **`w:g2` membership-approval-requests fallback** (§11.2) share a namespace but are unrelated child nodes (`reports`/`allow_admin_reports` vs. `membership_approval_requests`).
- **`JoinMembershipForm`**: op, call site and variable names are `found` (2.27.2.2); its role as the submit-side op is still `inferred`, and its payload encryption and response are `unknown`.
- **Promote/demote** has no identified MEX operation; treat as unresolved, not as "runs over legacy `w:g2` only" (assumption, not evidence). **Remove-participant** has `RemoveGroupParticipants` since the 2.27.2.2 catalog (§7).

---

## 15. Community join-approval flow (as currently evidenced)

```
[Member]                         [Client]                              [Server / whatsapp-android-mex]
   │ taps "Request to join"         │                                        │
   ├────────────────────────────────▶ CommunityJoinApprovalNuxBottomSheet    │
   │                                 │  (local explainer, group_jid+name)    │
   │ taps primary button             │                                        │
   ├────────────────────────────────▶ LX/3Ge;->C3f pswitch_28                │
   │                                 │  -> LX/122;->A01(ctx, GroupJid, int)  │
   │                                 │     Intent into group/community flow  │
   │                                 │  (submit side, role inferred)         │
   │                                 ├───────────────────────────────────────▶ JoinMembershipForm (call site X/Rgw, 2.27.2.2)
   │                                 │                                        │
[Admin]                           [Client]                                 │
   │ opens pending-requests screen   │                                        │
   ├────────────────────────────────▶ GroupFetchAllMembershipApprovalRequestsJob
   │                                 │  flag on  ─▶ QueryMembershipApprovalRequests (MEX)
   │                                 │  flag off ─▶ <iq xmlns="w:g2"><membership_approval_requests/></iq>
   │                                 │  form path (2.27.2.2) ─▶ QueryMembershipFormRequests (MEX)
   │                                 │                                        │
   │ approves / denies               │                                        │
   ├────────────────────────────────▶ GroupMembershipRequestUpdate (MEX) ────▶ server
```

---

## 16. Open items / gotchas

- `JoinMembershipForm`: variable names recovered (2.27.2.2, `X/Rgw`, §11.2); response shape, payload encryption/key schedule and when it is sent (every join or only with a form) remain `unknown`.
- `GroupMembershipRequestUpdate`: variables recovered in 2.27.2.2 (`X/Cdo`, §4.3); response shape `unknown`.
- `GroupRevokeAddRequests` (new in 2.27.2.2 catalog): no caller found in the smali.
- `QueryMembershipForm`, `QueryGroupRootKey`, `GroupIntegritySignalsQuery`, `GetPreRegGroupSetupQuery`, `SendPreRegGroupInvitesMutation`: callers located, variables and responses not recovered (§4.1a).
- Promote/demote: no MEX op identified; legacy-only vs. missing-from-catalog is unresolved (remove-participant: `RemoveGroupParticipants`, 2.27.2.2).
- `CreateCommunity`: no such MEX op exists, still true in the 2.27.2.2 catalog (260 ops, no `*Community*Create*` name); community creation path is unresolved (client wizard chaining `CreateGroup` + linking is the working guess, not confirmed). The `CreateGroup` handler carries `parent`-related strings (`create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`) in its handler (2.27.2.2, `found`), which fits creation of a parent group with its settings in one call but does not show it (`inferred`).
- 2.27.2.2: this report was spot-checked, not fully re-verified; sections not re-traced are §3 (legacy `GetGroupInfo` IQ shape) and the `X/` call-site ids in §4.3 and §11.3 (2.26.41.6 / 2.26.45.10 ids, rotated).
- All claims in §11 beyond the DB table existence are static analysis; nothing here is traffic-tested (per the evidence contract — no live server interaction was performed for this report).
