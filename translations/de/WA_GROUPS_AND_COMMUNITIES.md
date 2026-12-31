<!-- src-sha1: aa82bc24ddce8e6fe9a80da3067e603e13526cc3 -->
# WhatsApp Gruppen & Communities — Full RE Report
**Version:** 2.26.41.6 (membership-approval/join-approval wire surface additionally verified on 2.26.45.10; 2.27.2.2 spot-check noted inline, report not fully re-verified) | **Datum:** 2026-11-15
**Umfang:** Group vs. community structural model (parent group, linked sub-groups, default sub-group, general chat), JID addressing, legacy `w:g2`/`w:gp2` wire surface, the `whatsapp-android-mex` group/community GraphQL operation catalog, creation/invite/admin-action flows, invite links, and community join approval (`QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`, the legacy `w:g2` fallback, and the inferred `JoinMembershipForm` submit op).

---

## 1. Was es ist

Eine WhatsApp-**Community** ist keine eigenständig adressierbare Entität. Es ist eine **Gruppe** — gleicher JID-Raum, gleicher `<group>`-Node-Parser, gleiche `wa_group_admin_settings`-Tabelle —, die die Rolle einer **Parent-Gruppe** für eine Menge **verlinkter Sub-Gruppen** einnimmt. Dieser Report führt das Gruppen-/Community-Modell zusammen, das sonst über [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2 (Klassifizierung, Adressierung), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (DB-Tabellen), [WA_REPORTING.md](WA_REPORTING.md) (die `w:g2` Report-to-Admin-Surface) und [WA_POLLS.md](WA_POLLS.md) (Default-Subgroup-Poll-Variante) verteilt ist, und ergänzt den Gruppen-/Community-MEX-Operationskatalog sowie den 2.26.45.10-Fund zur Community-Join-Approval.

### 1.1 Entitäten

| Entität | Adressierung | Beziehung | Tier |
|--------|-----------|----------|------|
| Gruppe | eigene `@g.us`-JID | — | found |
| Community | **dieselbe** `@g.us`-JID-Namensraum wie eine Gruppe; klassifiziert, nicht separat typisiert | ist eine Gruppe, die als Parent agiert | found |
| Parent-Gruppe | `<group>`-Node-Typ **1** (Kindelement `parent` vorhanden) | Spitze einer Community | found |
| Verlinkte Sub-Gruppe | `<group>`-Node-Typ **2** (Kindelement `linked_parent jid`) | `linked_parent jid` zeigt auf die JID der Parent-Gruppe | found |
| Default-Sub-Gruppe | `<group>`-Node-Typ **3** (Kindelement `default_sub_group`) | automatisch erzeugte Sub-Gruppe einer Community; lokal `group_type` **3**, zugleich Trigger für `pollCreationMessageV2` (WA_POLLS §1) | found |
| General Chat | `<group>`-Node-Typ **6** (Kindelement `general_chat`) | Community-weiter Announcement-artiger Chat | found |
| Normale Gruppe | `<group>`-Node-Typ **0** | keine Community-Beziehung | found |

Klassifizierung und Parent-JID-Extraktion: `C23201A1a.A01` (Typen 0/1/2/3/6 oben), `C23201A1a.A03` (liest die Parent-JID aus `linked_parent jid`) — beides `found` in [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.3, hier zitiert statt neu abgeleitet (die IDs sind die von 2.26.41.6). `membership_approval_mode` einer Sub-Gruppe übernimmt standardmäßig `parent/default_membership_approval_mode="request_required"`.

(2.27.2.2, `found`, rg über Smali) Der Klassifizierer ist jetzt `X/JRR.A02` im Group-Node-Parser `X/JRR` (ID rotiert; über seine String-Literale neu aufgelöst). Geprüfte Reihenfolge: Kindelement `parent` -> **1**; sonst Kindelement `default_sub_group` -> **3**; sonst Kindelement `general_chat` -> **6**; sonst Kindelement `linked_parent` -> **2**; sonst **0**. Ein Node mit `parent` und `default_sub_group` wird also als 1 klassifiziert. Der Default `parent/default_membership_approval_mode` = `request_required` wird weiterhin in derselben Klasse gelesen. Die Typtabelle oben bleibt unverändert.

---

## 2. Adressierungs- und Teilnehmermodell

Verdichtet aus [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1–2.2 (volles Detail dort; group-history-spezifische Felder hier ausgelassen):

- `<group>`-Node, legacy Pfad `C23201A1a.A0C` (gemeinsam mit Group-Notifications genutzt); ein MEX/SMAX-Pendant existiert (`AbstractC23204A1d`, `AN6`, `C23690AKd`). (2.27.2.2: Parser-Klasse ist `X/JRR`; die Literale `creator_pn`, `s_o_pn`, `lid`, `phone_number`, `display_name`, `username`, `join_time`, `group_history_sent` sind dort alle weiterhin vorhanden, `found`. Die Klassen-IDs oben sind die von 2.26.41.6 und wurden nicht neu gemappt.)
- Kern-Attribute: `id`, `creation`, `subject`, `s_t`/`s_o`/`s_o_pn`, `creator`/`creator_pn` (die `_pn`-Pendants führen die Phone-JID neben einer LID mit).
- `addressing_mode` (`lid` / `pn`) — gespeichert in `wa_group_admin_settings.addressing_mode`; alles außer `pn` wird als `lid` gelesen.
- `<participant jid lid phone_number type display_name username join_time group_history_sent>` (`C23201A1a.A05`, `C23205A1e.A0J`). `type` ist das pro Gruppe gültige Rollen-Attribut hinter dem Admin-Status; `jid`/`lid`/`phone_number` führen die beiden Adressformen je nach `addressing_mode`.

Es existiert nirgends im Client ein separater `community_jid`- oder `newsletter_jid`-artiger Schlüssel — bestätigt mit frischer Code-Evidenz in §11.3 unten, konsistent mit dem "Community ist eine Gruppe"-Modell aus §1.

---

## 3. Legacy-Wire-Protokoll (`w:g2` / `w:gp2`)

Pre-MEX-Gruppenoperationen laufen weiterhin als binäre XMPP-IQs unter dem Namespace `w:g2`; `w:gp2` ist als eine der `notification`-Push-Stanza-Varianten gelistet (`Protocols/xml-stanzas`, `Protocols/xmpp-namespaces-android` Namespace-Inventare, `found`). Konkretes, strukturell rekonstruiertes Beispiel (`found`, `WASmaxGroupsGetGroupInfoRPC`):

```
iq[id=<stanzaId>, to=<groupJid>, type="get", xmlns="w:g2"]
  query[request=<string>, phash=<string?>]
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (optional, min=0 max=1)
```

(2.27.2.2: das Kindelement `add_request` mit den Literalen `code` und `expiration` wird weiterhin in `X/QzB` geparst; die RPC-Klassen-IDs oben/unten sind 2.26.41.6-IDs und die IQ-Form wurde nicht neu getraced.) Antwort-Varianten: `ClientError` / `ServerError` / `Success` (vollständige Gruppen-Metadaten: Teilnehmer, Subject, Erstellungsdatum, Beschreibung, Ephemeral-Einstellungen). Derselbe Namespace trägt weitere, unabhängige Gruppenoperationen, die anderswo in diesem Repo dokumentiert sind und hier nicht wiederholt werden:

- Report-to-Admin (`<iq to=groupJid type=set xmlns=w:g2><reports><report message_id=.../></reports></iq>`) und der Admin-Report-Toggle (`allow_admin_reports`/`not_allow_admin_reports`) — [WA_REPORTING.md](WA_REPORTING.md) §9.
- Der Legacy-Fallback für Membership-Approval-Requests — §11.2 unten.

---

## 4. MEX-GraphQL-Surface

`whatsapp-android-mex`-Persisted-Query-Katalog, `found in` dem mitgelieferten `whatsapp-android-mex_client_persist_ids.json`-Asset. `doc_id`-Werte rotieren mit jedem APK-Build (95 Rotationen zwischen 2.26.41.6 und 2.26.45.10 protokolliert, `Querys/graphql-diff-2.26.41.6-to-2.26.45.10.md` im Research archive) — die Spalten `doc_id (2.26.41.6)` unten sind der ursprüngliche Snapshot; die Spalten `doc_id (2.27.2.2)` wurden aus der 2.27.2.2-`whatsapp-android-mex_client_persist_ids.json` gelesen (`found`, nichts `tested`). Nur `CreateGroup` rotierte zwischen 2.26.49.6 und 2.27.2.2 (`Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); von den 21 Gruppen-Ops unten, die im 2.26.41.6-Katalog waren, änderten 13 seitdem ihre `doc_id` und 8 nicht (mit `=` markiert). Der Android-Katalog hat in 2.27.2.2 260 Ops (252 in 2.26.49.6).

### 4.1 Gruppenoperationen (21)

| Operation | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Typ |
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
| `JoinMembershipForm` | fehlt (neu im 2.26.45.10-Katalog) | `28997137096573014` | unknown |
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

Die Tabelle hat 22 Zeilen: das „21" in der Überschrift zählt die Ops, die im 2.26.41.6-Katalog vorhanden waren; `JoinMembershipForm` ist die 22. (dort nicht vorhanden).

#### 4.1a Gruppenoperationen, die nicht in der 2.26.41.6-Tabelle stehen (2.27.2.2)

Der `group`-Bucket des Research archive enthält in 2.27.2.2 32 Ops (`Querys/mex/group.md`): die 22 oben plus die 10 unten, alle `found` im 2.27.2.2-Katalog und im 2.26.41.6-Katalog nicht vorhanden. Vier davon (`GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `RemoveGroupParticipants`) sind in 2.27.2.2 gegenüber 2.26.49.6 neu; die anderen sechs waren bereits in 2.26.49.6 oder früher im Katalog (die genaue Erstsichtung-Version wurde hier nicht neu abgeleitet). Die Caller unten wurden per rg über das 2.27.2.2-Smali gefunden (Klassen-IDs rotieren, daher sind die lesbaren `com/whatsapp/...`-Namen der stabile Anker); die Spalte Funktion ist `inferred` aus Namen und Variablen, sofern nicht anders angegeben.

| Operation | doc_id (2.27.2.2) | Caller / Variablen (`found`) | Funktion |
|---|---|---|---|
| `GroupJoin` | `29530803659920714` | `com/whatsapp/community/mex/MexJoinSubgroupApi.joinSubgroup`; `mode` = `JOIN_LINKED_SUBGROUP`, `parent_group_jid`, `subgroup_jid`, `join_linked_subgroup_metadata` innerhalb von `group_join_metadata`; Ergebnistypen `XWA2ParticipantSuccess` / `XWA2ParticipantError` | einer verlinkten Sub-Gruppe einer Community beitreten (`inferred`) |
| `GroupRevokeAddRequests` | `29070987819270580` | kein Caller gefunden: der Name-String kommt im Smali nicht vor | `unknown` (der Name legt das Widerrufen von Add-Requests nahe) |
| `GroupUpdateParticipantProperty` | `40529848596662073` | `com/whatsapp/group/acknowledge/MexAcknowledgeGroupApi.acknowledgeGroup`; Vars `group_id`, `acknowledge`. `AcknowledgeGroupHelper` hält weiterhin den Legacy-`w:g2`-Ack-Pfad (Pref `group_ack_unsent_gjids`); laut Research archive wählt eine standardmäßig deaktivierte AB-Prop (ID 45522) den MEX-Pfad (`inferred`) | eine Eigenschaft pro Teilnehmer setzen; der einzige gefundene Caller bestätigt eine Gruppe |
| `RemoveGroupParticipants` | `31077259161862970` | `X/0bn` (Group-Manager) und `com/whatsapp/community/product/CommunityMembersViewModel`; Vars `group_id`, `participants_v2`, `input` | Mitglieder aus einer Gruppe oder Community entfernen (`inferred`) |
| `QueryMembershipForm` | `28900677919617443` | `X/P8J` (Klassen-ID rotiert) | Membership-Form einer Gruppe lesen (`inferred`, Variablen nicht rekonstruiert) |
| `QueryMembershipFormRequests` | `29191635107172217` | `X/R04`, Log-Tag `MembershipFormAdminApi` | adminseitige Liste der Membership-Form-Requests (`inferred`) |
| `QueryGroupRootKey` | `28957279197275836` | `X/Qzf` | Abruf des Group-Root-Keys (`inferred` aus dem Namen; siehe `group_root_key_mapping`, §12) |
| `GroupIntegritySignalsQuery` | `29546466778291252` | `com/whatsapp/integrityfeatures/GroupIntegrityFeaturesFetcher` | Abruf von Group-Integrity-Signalen (`inferred`) |
| `GetPreRegGroupSetupQuery` | `30376131075307164` | `X/CdW` | Pre-Registration-Gruppen-Setup (`inferred`) |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` | `X/Ccy` | Pre-Registration-Gruppen-Invites (`inferred`; `PreRegGroupInviteMessageSender` existiert in `com/whatsapp/invite/delivery/`) |

### 4.2 Community-Operationen (4; 5 in 2.27.2.2)

| Operation | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Typ |
|---|---|---|---|
| `QueryCommunityParticipantCount` | `31981537024824321` | `24831282379859022` | Query |
| `QueryCommunityParticipants` | fehlt (neu in 2.27.2.2) | `30855910830677640` | Query |
| `QuerySubgroupParticipantCount` | `24784259781196779` | `24822575720735250` | Query |
| `QuerySubgroups` | `25554052094203120` | `25830962826503979` | Query |
| `UpdateCommunityOwner` | `24781435194845316` | `=` | Mutation |

`QueryCommunityParticipants` (neu in 2.27.2.2, `found`): Caller `com/whatsapp/community/mex/MexGetLinkedGroupsParticipantsApi.getParticipantJids`, Variable `group_id`, liefert die Teilnehmer-JIDs der verlinkten Gruppen der Community (Funktion `inferred` aus Klasse und Log-Strings). `GroupJoin` (§4.1a) ist die Op zum Beitritt zu einer Community-Sub-Gruppe.

Es existiert keine Operation mit dem Namen `CreateCommunity` in diesem Katalog — `unknown`, ob die Community-Erstellung ein rein clientseitiger Wizard ist, der `CreateGroup` + Linking-Calls verkettet, oder eine serverseitige implizite Promotion einer Gruppe zum Parent; in diesem Durchgang nicht geklärt.

### 4.3 Aus APK-Call-Sites rekonstruierte Variablen (`found`)

| Operation | Variablen | Call-Site |
|---|---|---|
| `CreateGroup` | `participants`, `subject`, `expiration_time_in_sec`, `trigger`, `member_add_mode`, `member_link_mode`, `member_share_group_history_mode`, `username`, `user_lid` | `X/C36500G6k.java` |
| `CreateGroup` (2.27.2.2) | Strings im `CreateGroupApiHandler` (`X/RIu`, `found`) über die 2.26.41.6-Liste hinaus: `properties`, `encryption_keys`, `membership_form_key`, `group_encryption_key` (geprüft auf 32 Bytes), `membership_form` mit `questions`, `key_id`, `public_key_payload` (geprüft auf 1 bis 2048 Bytes), dazu `create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`, `description_id`, `bot_jid`, `tctoken`, `privacy_token`. Dieselbe Klasse baut auch die Legacy-`w:g2`-`create`-IQ, und die Literale wurden nicht pro Transport getrennt, daher ist `unknown`, welche Strings MEX-Variablen sind. Der Ersteller kann bei der Erstellung verschlüsselte Membership-Form-Keys anhängen (`inferred` aus Namen). | `X/RIu` (2.27.2.2) |
| `AddParticipantsToGroupV2` | `mode`, `user_lid`, `username`, `group_id`, `participants`, `add_participants_metadata`, `input` | `X/C08600aH.java` |
| `AddParticipantsToGroupsV3` | `mode`, `group_ids`, `participants`, `tctoken`, `privacy_token`, `add_participants_metadata` | `X/RunnableC24380AnV.java` |
| `QueryGroupInfo` | `group_jid`, `query_context`, `input` | `X/C08630aK.java` |
| `QueryGroupInfoByCode` | `invite_code`, `query_context`, `get`, `input` | `X/C08600aH.java` |
| `QueryLinkedGroupInfo` | `group_jid`, `sub_group_jid_hint`, `query_context`, `input` | `X/JOF.java` |
| `QueryBatchGetGroups` | `group_jid`, `query_context`, `groups`, `request_context` | `X/FGG.java` |
| `QueryParticipatingGroups` | `input` | `X/C16710ou.java` |
| `GroupMembershipRequestUpdate` (2.27.2.2) | `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` (`found`; zuvor „Call-Site nicht getraced") | `X/Cdo` (2.27.2.2) |
| `JoinMembershipForm` (2.27.2.2) | `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token`, `reporting_token_version`; die Join-Metadata-Modi im selben Builder sind `USE_INVITE_LINK` (`invite_code`), `ACCEPT_ADD_REQUEST` (`add_request_code`, `admin`, `expiration`, `group_jid`), `JOIN_LINKED_SUBGROUP` und `RETRY_MEMBERSHIP_REQUEST` (`group_jid`). Siehe §11.2. | `X/Rgw` (2.27.2.2) |
| `SetGroupProperty` | siehe §9 | `X/A18.java`, `X/A19.java` |
| `SetGroupResetInviteLink` | `group_id`, `query_context`, `group_input`, `group_jid`, `max_use`, `seconds_for_expiry` | `X/C54392a5.java` (in 2.27.2.2 geändert: der Builder `X/BH9` setzt nur `group_jid`; die Strings `max_use` und `seconds_for_expiry` kommen im gesamten 2.27.2.2-Smali nicht vor, die 2.26.41.6-Variablenliste ist für diesen Build also nicht bestätigt) |
| `AllowNonAdminGroupCreation` | `allow_non_admin_sub_group_creation` (bool) | `com/whatsapp/community/mex/AllowNonAdminSubGroupCreationGraphQlHandler.java` |
| `QuerySuggestedGroups` | `group_input` | `com/whatsapp/community/mex/GetSuggestedGroupsGraphQlHandler.java` |
| `QuerySubgroups` | `group_input` | `com/whatsapp/community/mex/GetSubgroupsGraphQlHandler.java` |
| `UpdateCommunityOwner` | `new_role`, `group_id`, `role_updates`, `user_jid` | `com/whatsapp/community/mex/TransferCommunityOwnershipGraphQlHandler.java` |
| `GroupsStoreAndSendInvitesSMSMutation` | `server_sent_sms`, `participants`, `entry_point`, `is_bundle_invite`, `participant`, `group_jid` | `com/whatsapp/invite/api/ServerSentGroupInviteMutationHelper.java`, `com/whatsapp/invite/ui/SMSPreviewGroupInviteBottomSheetFragment.java` |
| `GroupsStoreInvitesSMSMutation` | `partcipants` (sic), `group_jid` | `X/C67052zD.java` |
| `AddParticipantsToInteropGroup` | `gid`, `participants`, `jid`, `input` | `X/C3ZT.java` |
| `QueryInteropGroupInfo` | `gid`, `group_input` | `X/C3ZT.java` |

Für den Rest (`GetPreRegGroupAddRequestsQuery`, `GroupsCreateInteropGroup`, `LeaveInteropGroup`, `QueryCommunityParticipantCount`, `QuerySubgroupParticipantCount`) wurde keine statische Call-Site gefunden: `unknown`, vermutlich wird `{}` gesendet.

(2.27.2.2-Nachprüfung, `found`: die sprechend benannten Handler `AllowNonAdminSubGroupCreationGraphQlHandler`, `GetSuggestedGroupsGraphQlHandler`, `GetSubgroupsGraphQlHandler`, `TransferCommunityOwnershipGraphQlHandler` existieren weiterhin unter `com/whatsapp/community/mex/` mit den obigen Variablennamen (`new_role`, `role_updates`, `allow_non_admin_sub_group_creation`). Die `X/...`-Call-Site-IDs in der Tabelle sind 2.26.41.6-IDs und rotiert; die Strings `membership_approval_mode_enabled`, `limit_sharing_trigger`, `limit_sharing_enabled`, `previous_id`, `member_share_group_history_mode`, `sub_group_jid_hint`, `add_participants_metadata`, `server_sent_sms`, `is_bundle_invite` und `partcipants` (sic) sind alle weiterhin im 2.27.2.2-Smali vorhanden, die Variablennamen gelten also weiter.)

---

## 5. Eine Gruppe erstellen

`CreateGroup` (§4.3) setzt `member_add_mode`, `member_link_mode`, `member_share_group_history_mode` bereits bei der Erstellung — dieselben drei Admin-Eigenschaften, die `SetGroupProperty` später bearbeitet (§9). `trigger` ist ein String-Tag für den Entry-Point (`found`, genaue Werte-Menge in diesem Durchgang nicht erfasst).

(2.27.2.2, `found`) Die `doc_id` von `CreateGroup` rotierte `29552849597631736` (2.26.49.6) -> `29845454451756663`. Der Handler (`CreateGroupApiHandler`, `X/RIu`) lehnt einen Request ab, der sowohl ein `<parent/>`- als auch ein `<participant/>`-Kindelement hat (String `cannot have both <parent/> and <participant/> tags`); eine Community (Parent) wird also ohne Teilnehmer erstellt; er trägt außerdem die in §4.3 gelisteten Membership-Form- und Group-Encryption-Key-Strings. Diese Lesart der Parent-/Participant-Regel stammt nur aus dem Fehler-String (`inferred`).

---

## 6. Invite-Links und Invites

| Item | Detail | Tier |
|------|--------|------|
| Invite-Link zurücksetzen/erstellen | `SetGroupResetInviteLink`: `group_id`, `group_jid`, `max_use`, `seconds_for_expiry` (2.27.2.2: nur `group_jid` wird vom Builder `X/BH9` gesetzt; die anderen drei Namen stehen nicht im 2.27.2.2-Smali, siehe §4.3) | found (2.26.41.6); in 2.27.2.2 teilweise unbestätigt |
| Invite-Code auflösen | `QueryGroupInfoByCode`: `invite_code` -> Gruppeninfo | found |
| SMS-Invite (Bundle) | `GroupsStoreAndSendInvitesSMSMutation`: `participants`, `entry_point`, `is_bundle_invite`, `server_sent_sms` | found |
| SMS-Invite (nur Speicherung) | `GroupsStoreInvitesSMSMutation`: `group_jid`, Teilnehmer | found |
| Allow/Deny-Liste | DB `wa_group_add_allow_list`, `wa_group_add_black_list` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |
| Non-WhatsApp-Invites | DB `group_non_wa_invites` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |

### 6.1 `groupInviteMessage`-Wire-Form

`Message.groupInviteMessage`, Feld **28**, verschachtelter Typ `Message.GroupInviteMessage` (found in WAProto.proto):

| Feld | # | Typ |
|-------|---|------|
| `groupJid` | 1 | string |
| `inviteCode` | 2 | string |
| `inviteExpiration` | 3 | int64 |
| `groupName` | 4 | string |
| `jpegThumbnail` | 5 | bytes |
| `caption` | 6 | string |
| `contextInfo` | 7 | ContextInfo |
| `groupType` | 8 | enum `GroupType` |

`GroupType`: `DEFAULT` = 0, `PARENT` = 1 — die Invite-Message selbst unterscheidet zwischen einer reinen Gruppen-Einladung und einer Community-Einladung (Parent-Gruppe), konsistent mit dem "Community ist eine klassifizierte Gruppe"-Modell aus §1. Ein zweiter, unabhängiger Top-Level-Typ `GroupInviteMessage` existiert anderswo in derselben Proto-Datei; diese Tabelle deckt nur den verschachtelten `Message.GroupInviteMessage`-Typ ab, der von Feld 28 verwendet wird.

(2.27.2.2, `found`) Das extrahierte 2.27.2.2-Proto hat weiterhin `groupInviteMessage = 28` und `GroupInviteMessage` Felder 1-8 mit denselben Nummern und Typen wie in der Tabelle. Der Extractor gibt `GroupType` nur als einzelnen ungesetzten Stub aus, daher sind die Werte `DEFAULT` = 0 / `PARENT` = 1 aus diesem Build nicht neu bestätigt (übernommen aus der WAProto-Quelle oben). Der Proto-Diff 2.26.49.6 zu 2.27.2.2 enthält kein Group-Invite- oder Gruppen-/Community-Delta.

---

## 7. Teilnehmer: hinzufügen, vorschlagen, auflisten

| Operation | Zweck (aus Name + Variablen abgeleitet) |
|---|---|
| `AddParticipantsToGroupV2` / `V3` | fügt einen oder mehrere Nutzer zu einer oder mehreren Gruppen hinzu |
| `QueryParticipatingGroups` | listet die Gruppen auf, in denen sich der Aufrufer befindet |
| `QueryBatchGetGroups` | Batch-Metadaten-Abruf für eine Menge von Gruppen-JIDs |
| `QuerySuggestedGroups` | Community-/Gruppen-Vorschlagsoberfläche; DB `member_suggested_groups_v2` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) |
| `QuerySubgroups` / `QuerySubgroupParticipantCount` / `QueryCommunityParticipantCount` | Community-Level-Zählwerte über die verlinkten Sub-Gruppen |

Das `<participant type=...>`-Attribut (§2) führt das Admin-/Rollen-Flag pro Gruppe, und `group_participant_user.rank` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §3.6) persistiert es lokal — Admin-Rang existiert also als Konzept, aber im 2.26.41.6-Katalog wurde keine explizite Promote-/Demote- oder Remove-Participant-MEX-Operation gefunden (die 21/4 Gruppen-/Community-Ops oben sind für 2.26.41.6 vollständig). **Unknown**: ob dieser Pfad weiterhin rein über eine Legacy-`w:g2`-Teilnehmerlisten-IQ läuft (konsistent damit, dass der Name `AddParticipantsToGroupV2` einen V1-Vorgänger impliziert) oder unter einem Operationsnamen außerhalb der `group`-/`community`-Namenssubstring-Buckets; in diesem Durchgang nicht geklärt.

(geändert in 2.27.2.2) Der Katalog hat jetzt eine Remove-Participants-Op: `RemoveGroupParticipants` (`31077259161862970`; Vars `group_id`, `participants_v2`, `input`; Caller `X/0bn` und `CommunityMembersViewModel`, `found`), dazu `GroupUpdateParticipantProperty` (`40529848596662073`) und `QueryCommunityParticipants` (`30855910830677640`), siehe §4.1a/§4.2. Promote/Demote ist weiterhin ungeklärt: der einzige gefundene `GroupUpdateParticipantProperty`-Caller ist der Group-Acknowledge-Pfad, daher ist `unknown`, ob Rollenänderungen sie verwenden. `X/0bn` hält zudem weiterhin Legacy-`w:g2`-Teilnehmer-IQ-Literale (`add`, `remove`, `revoke`, `admin`, `found`), die MEX-Ops liegen also neben dem Legacy-Pfad (`inferred` Transport-Migration; für den Acknowledge-Pfad verzeichnet das Research archive den MEX-Zweig als standardmäßig deaktiviert hinter einer AB-Prop).

---

## 8. Interop-Gruppen (kurz)

`AddParticipantsToInteropGroup`, `GroupsCreateInteropGroup`, `QueryInteropGroupInfo`, `LeaveInteropGroup` — eine parallele, kleine Menge von Gruppenoperationen für Drittanbieter-gebrückte ("Interop")-Gruppen. Hier nur gelistet, außerhalb des Scopes; siehe [WA_INTEROP.md](WA_INTEROP.md) für das Interop-Consent-/Bridge-Modell, in das sie eingebunden sind.

---

## 9. Admin-Einstellungen — `SetGroupProperty`

**Variablen** (`found`, `X/A18.java`, `X/A19.java`; 2.27.2.2: der Op-Builder ist `X/CCk`, und jeder Variablenname in der Tabelle unten ist weiterhin als String im 2.27.2.2-Smali vorhanden, z. B. `membership_approval_mode_enabled` in `X/Av4`, `limit_sharing_*` in `com/whatsapp/limitsharing/LimitSharingSettingActivity`; die `doc_id` ist unverändert, `24688994337458819`):

| Feld | Typ | Bedeutung | Tier |
|-------|------|---------|------|
| `group_id` | str | Zielgruppe | found |
| `subject` | str | Gruppenname | found |
| `description` | str | Gruppenbeschreibung | found |
| `previous_id` | str | Optimistic-Concurrency-/Vorwert-Marker (inferred) | inferred |
| `member_add_mode` | str | wer Mitglieder hinzufügen darf (`all_member_add` / andere, spiegelt das Legacy-Kindelement `<member_add_mode>`, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1) | found |
| `member_link_mode` | str | Berechtigungsmodus für Invite-Links (aus dem Namen abgeleitet) | inferred |
| `member_share_group_history_mode` | str | `ADMIN_SHARE` / `ALL_MEMBER_SHARE`, vollständiges Enum und System-Message-Mapping in [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4 — hier nicht wiederholt | found |
| `membership_approval_mode_enabled` | bool | schaltet Join-Request-Gating für diese Gruppe ein/aus — siehe §11 | found |
| `limit_sharing`, `limit_sharing_enabled`, `limit_sharing_trigger` | str/bool/str | Toggle für Forwarding-Limit dieser Gruppe (inferred: "limit sharing"-Weiterleitungsbeschränkung) | inferred |
| `input` | str | Wrapper-/Kontextobjekt (Form nicht aufgelöst) | unknown |

Server-seitiges Notification-Pendant und die vollständige Spaltenliste von `wa_group_admin_settings` (`restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `require_membership_approval`, `addressing_mode`, `allow_member_labels`, …) stehen in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4 — querverwiesen, nicht duplicated.

---

## 10. Community-spezifische Struktur

| Item | Detail | Tier |
|------|--------|------|
| Sub-Gruppen-Auflistung | `QuerySubgroups` (`group_input`) | found |
| Sub-Gruppen-/Community-Zählwerte | `QuerySubgroupParticipantCount`, `QueryCommunityParticipantCount` | found (Ops existieren), unknown (Variablen) |
| Linked-Group-Lookup | `QueryLinkedGroupInfo` (`group_jid`, `sub_group_jid_hint`) — löst eine Sub-Gruppe anhand ihres Parents auf | found |
| Linked-Group-Teilnehmer (2.27.2.2) | `QueryCommunityParticipants` (`group_id`) via `MexGetLinkedGroupsParticipantsApi` — Teilnehmer-JIDs der verlinkten Gruppen der Community | found (Op, Caller, Variable); Funktion inferred |
| Beitritt zu einer verlinkten Sub-Gruppe (2.27.2.2) | `GroupJoin`, Modus `JOIN_LINKED_SUBGROUP` (`parent_group_jid`, `subgroup_jid`) via `MexJoinSubgroupApi` | found |
| Ownership-Transfer | `UpdateCommunityOwner` (`new_role`, `group_id`, `role_updates`, `user_jid`) | found |
| Toggle für Non-Admin-Sub-Gruppen-Erstellung | `AllowNonAdminGroupCreation` (`allow_non_admin_sub_group_creation` bool) | found |
| Default-Subgroup-Poll-Variante | `pollCreationMessageV2` ist der Poll-Slot, der verwendet wird, wenn der Chat eine Default-Sub-Gruppe ist (`group_type == 3`) — [WA_POLLS.md](WA_POLLS.md) §1, §3.3 | found |
| DB-Tabellen | `subgroup_info`, `community_settings`, `group_relationship` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4) | found |

---

## 11. Membership Approval und Community-Join-Approval

### 11.1 Gruppen: Request-to-Join-Gating

`membership_approval_mode_enabled` (`SetGroupProperty`, §9) schaltet admin-gated Joining für eine Gruppe ein; `wa_group_admin_settings.require_membership_approval` ist das persistierte Flag ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). Für eine **Sub-Gruppe** einer Community kommt der Default stattdessen vom Parent: `parent/default_membership_approval_mode="request_required"` (§1.1, `C23201A1a`). Die Speicherung ausstehender Requests ist danach aufgeteilt, wer approven darf: `group_membership_approval_requests` (admin-sichtbar) und `non_admin_group_membership_approval_requests`; `group_membership_form_questions` hält admin-konfigurierte Fragen, die ein Beitretender beantworten muss, und `group_membership_count` trackt aggregierte Zählwerte (alles `found`, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). `group_membership_form_questions` ist der konkrete clientseitige Beleg dafür, dass ein Membership-Form-Flow existiert — direkt relevant für `JoinMembershipForm` unten.

(2.27.2.2, `found`) Zwei weitere lokale Tabellen gehören zum Form-Flow: `group_membership_form_submissions` (Admin-Seite: `request_status`, `membership_form_submission`, `membership_form_submission_ciphertext_hash`, `membership_form_submission_state`, geschlüsselt über `group_jid` + `requester_jid`; die `Etc/app-data-root/db-wa.md` des Research archive listet sie als in `wa-backup.db` gesichert) und `group_membership_form_requester_answers` (Requester-Seite, geschrieben von `X/Rgw`, Log-Tags `group_membership_form_requester_answers/save` und `/replace`). Das 2.27.2.2-Smali enthält einen `GroupRootKeyJoinAnswersCrypto`-Decrypt-Pfad (`X/REr`: Log `decryptAnswers/cryptoFailed` und `keyMissing`, `ML-KEM-1024 decapsulated shared secret unexpected size`, AES-GCM mit Prüfung auf 12-Byte-IV und 32-Byte-Key). Lesart: Formular-Antworten werden verschlüsselt gespeichert und vom genehmigenden Admin mit einem Group-Root-Key entschlüsselt; das ist `inferred` aus Klassennamen und Strings, der Key-Schedule wurde nicht getraced. Alle oben genannten Tabellennamen sind im 2.27.2.2-Smali vorhanden (per rg für jede Tabelle in §12 geprüft).

### 11.2 Wire-Surface: MEX-Primärpfad + Legacy-Fallback

`com/whatsapp/group/data/GroupFetchAllMembershipApprovalRequestsJob` (`found`, 2.26.45.10 smali; Klassen- und Package-Name in 2.27.2.2 erneut bestätigt) implementiert "fetch pending join requests awaiting admin approval" für einen `groupJidRawString`, zur Laufzeit gated durch `LX/00E;->A0G(LX/00E;LX/00g;)Z` gegen Flag-ID `LX/4WC;->A04` (gelesen via `LX/00U;->A03(0x10d4)`). Diese Gate-IDs sind die von 2.26.45.10; in 2.27.2.2 existiert im Job kein `0x10d4`-Literal, er liest seinen MEX-vs-Legacy-Schalter über ein Config-Flag-Objekt (`LX/BfK;->A08`, nur ID-Label) mit `LX/07T;->A1M`, daher wird die 2.26.45.10-Flag-ID nicht übernommen:

| Pfad | Bedingung | Mechanismus |
|------|-----------|--------------|
| MEX | Flag an | `GraphQlCallInput` mit `query_context="INTERACTIVE"` und der Ziel-`GroupJid`, Operation **`QueryMembershipApprovalRequests`** auf Namespace `whatsapp-android-mex` |
| Legacy-Binär-IQ | Flag aus (`LX/0RD`-Fallback) | `<iq type="get" xmlns="w:g2" to="<group_jid>" id="..."><membership_approval_requests/></iq>` |

Die `doc_id` von `QueryMembershipApprovalRequests` rotiert normal über die Builds hinweg: `28845604101745223` (2.26.41.6) → `28584744077887639` (2.26.45.10); dieselbe `28584744077887639` steht im 2.27.2.2-Katalog (keine Rotation 2.26.45.10 zu 2.27.2.2, `found`). Die Admin-Approve/Deny-Mutation, `GroupMembershipRequestUpdate`, ist das Gegenstück (`29469157542702726` → `28746221238391491`, gleiches normales Rotationsmuster, `28746221238391491` ebenfalls in 2.27.2.2); ihre Call-Site wurde für 2.26.45.10 nicht getraced, aber sie ist die einzige adminseitige Group-Membership-Mutation im Katalog, die Requests approved oder rejected (§4.1). (2.27.2.2) Call-Site in `X/Cdo` gefunden: Variablen `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` — eine Mutation trägt sowohl die Approve- als auch die Reject-Liste.

(2.27.2.2, `found`) Der Job hat neben MEX und Legacy einen **dritten Pfad**: ein Zweig ruft `X/R04` (`MembershipFormAdminApi`, MEX-Op `QueryMembershipFormRequests`, §4.1a) auf, und die AB-Prop-ID `0x73e9` (29673) wird im selben Job via `LX/07T;->A1J` gelesen. Dass die Prop diesen Zweig steuert und „Membership-Form-Requests für Gruppen mit Formular abrufen" bedeutet, ist `inferred` (die Zweigbedingungen wurden nicht vollständig dekodiert). Der Job trägt außerdem Fetch-Budget- und Timeout-Log-Strings (`Membership review fetch budget exhausted`, `Pending membership requests timed out`), die die 2.26.45.10-Beschreibung oben nicht erwähnt (ob sie in 2.27.2.2 neu sind, ist `unknown`, kein alter Tree). Der `INTERACTIVE`-Query-Context und die Legacy-`<membership_approval_requests/>`-IQ unter `xmlns="w:g2"` sind weiterhin im Job.

`JoinMembershipForm` (doc_id `28997137096573014`, in 2.27.2.2 unverändert) ist tatsächlich neu im 2.26.45.10-Katalog — in 2.26.41.6 nicht vorhanden, keine Rotation einer existierenden Op. Ihr Name macht sie, zusammen mit der `group_membership_form_questions`-Tabelle (§11.1), zum besten Kandidaten für die Submit-seitige Mutation "beantworte die Admin-Membership-Form-Fragen und beantrage den Beitritt". Für 2.26.45.10 wurde ihre Call-Site nicht getraced: **inferred**, nicht found.

(2.27.2.2, `found`) Die Call-Site ist jetzt lokalisiert: `X/Rgw` baut einen `GraphQlCallInput` namens `JoinMembershipForm` auf `whatsapp-android-mex` mit `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token` und `reporting_token_version`. Derselbe Builder füllt `group_join_metadata` mit einem von vier Modi (`USE_INVITE_LINK`, `ACCEPT_ADD_REQUEST`, `JOIN_LINKED_SUBGROUP`, `RETRY_MEMBERSHIP_REQUEST`; §4.3), und dieselbe Klasse speichert die Antworten des Requesters in `group_membership_form_requester_answers`. Join-Request, verschlüsselte Formular-Antworten und Reporting-Token reisen also in einer Mutation; ob die Op bei jedem Join oder nur bei vorhandenem Membership-Form gesendet wird, ist `unknown` (der Builder verzweigt darauf, ob ein Form-Payload vorhanden ist; der andere Zweig wurde nicht dekodiert). Die Rolle „verschlüsselte Membership-Form-Antworten beim Beitritt senden" bleibt `inferred` aus Variablennamen; Response-Form `unknown`; nicht `tested`.

### 11.3 Community-Join-Approval im Speziellen (2.26.45.10, found; 2.27.2.2 nachgeprüft)

Neues Package `com/whatsapp/community/product/joinapproval/`, eine Klasse: `CommunityJoinApprovalNuxBottomSheet` — ein lokales UI-Erklär-Sheet ("du brauchst Admin-Genehmigung, um dieser Community beizutreten"), keine eigene Netzwerk-Call-Site.

- Konstruiert von `LX/3IN;->C3f` mit Bundle-Args `"group_jid"` (die eigene JID der Community, als roher Group-JID-String gelesen) und `"community_name"`.
- Primary-Button-Handler `LX/3Ge;->C3f`, `pswitch_28`: liest die gespeicherte `GroupJid`, ruft `LX/122;->A01(Context, GroupJid, Integer)Intent` auf, startet sie via `LX/0KC;->A02`, verwirft das Sheet.
- (2.27.2.2, `found`) Die Klasse `com/whatsapp/community/product/joinapproval/CommunityJoinApprovalNuxBottomSheet` ist weiterhin die einzige Klasse in diesem Package und wird weiterhin mit den Bundle-Args `"group_jid"` und `"community_name"` konstruiert, jetzt von `X/4zE`; `X/3P1` liest ihre Felder. Die beiden Handler-IDs oben sind 2.26.45.10-IDs und wurden nicht neu aufgelöst.

**Key Finding:** die Community wird über `group_jid` adressiert, nicht über einen distinkten `community_jid`-/`newsletter_jid`-artigen Schlüssel — direkte Code-Bestätigung, nicht nur Namenskonvention, des "Community ist eine Gruppe"-Modells aus §1/§2. Es existiert keine `Community*ApprovalRequests`-artige Operation irgendwo im Katalog; die ausstehenden Join-Requests einer Community laufen über genau dasselbe `QueryMembershipApprovalRequests`-/`GroupMembershipRequestUpdate`-MEX-Paar (und denselben Legacy-`w:g2`-Fallback), das eine normale Gruppe verwendet, weil der Membership-Approval-Job immer nur einen `groupJidRawString` sieht.

### 11.4 Fazit

| Claim | Tier |
|-------|------|
| Community über `group_jid` adressiert, gleicher Code-Pfad wie Gruppen | found |
| Pending Requests auflisten: MEX `QueryMembershipApprovalRequests` | found |
| Approve/Deny: MEX `GroupMembershipRequestUpdate` | found (Op katalogisiert; Call-Site `X/Cdo` in 2.27.2.2 gefunden, Vars `group_id`, `approve_participants`, `reject_participants`) |
| Legacy-Fallback: `<iq xmlns="w:g2"><membership_approval_requests/></iq>` | found |
| Feature-Gate zur Auswahl MEX vs. Legacy | found (Flag-ID `0x10d4`, 2.26.45.10, nicht ihr aktueller Rollout-Zustand; nicht nach 2.27.2.2 übernommen, siehe §11.2) |
| Dritter Pfad: Membership-Form-Requests via `QueryMembershipFormRequests` (2.27.2.2) | found (Op, Caller `X/R04`, im Job gelesene AB-Prop `0x73e9`); Rolle des Gates inferred |
| `JoinMembershipForm` wird clientseitig mit den in §11.2 gelisteten Variablen gebaut (2.27.2.2) | found |
| Submit-Seite ist `JoinMembershipForm` (Rolle der Op) | inferred |
| `JoinMembershipForm`-Response-Form, serverseitige Validierung | unknown |
| Serverseitige Acceptance-/Validierungslogik | unknown (nur statische Analyse, kein Traffic-Capture) |

---

## 12. Local-Storage-Querverweis

Vollständige Spaltenlisten stehen in [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md); dies ist eine Verweistabelle, keine Duplikat:

| Tabelle | Rolle |
|-------|------|
| `wa_group_admin_settings` | Admin-Einstellungen pro Gruppe (Addressing-Mode, History, Approval, Forwarding-Limit, ...) |
| `group_participant_user`, `group_past_participant_user`, `group_participant_device` | aktuelle/vergangene Teilnehmer, Rang, Sender-Key-State pro Gerät |
| `group_membership_approval_requests`, `non_admin_group_membership_approval_requests` | ausstehende Join-Requests, aufgeteilt nach Approver-Sichtbarkeit |
| `group_membership_form_questions` | admin-konfigurierte Membership-Form-Fragen (§11.1, §11.2) |
| `group_membership_form_submissions`, `group_membership_form_requester_answers` (2.27.2.2) | adminseitig gespeicherte Submissions (verschlüsselt, State-Spalte) und requesterseitig gespeicherte Antworten, §11.1 |
| `group_membership_count` | aggregierte Zählwerte |
| `subgroup_info`, `community_settings`, `group_relationship` | Community-/Sub-Group-Struktur |
| `member_suggested_groups_v2` | Vorschlags-Oberfläche für Gruppen |
| `group_suspension_appeal` | Suspension-Appeal-State auf Gruppenebene |
| `group_non_wa_invites` | Invites an Non-WhatsApp-Kontakte |
| `group_root_key_mapping` | Sender-Key-Root-Mapping |

---

## 13. Baileys-/velowa-Implementierungshinweise

Alle Gruppen-/Community-MEX-Ops nutzen denselben `w:mex`-IQ-Envelope wie jede andere Persisted Query in diesem Repo (`Protocols/mex-graphql`, `graphql-invocation-guide.md`):

```js
const res = await sock.query({
  tag: 'iq', attrs: { to: 's.whatsapp.net', type: 'get', xmlns: 'w:mex' },
  content: [{ tag: 'query', attrs: { query_id: '<doc_id>' },
    content: Buffer.from(JSON.stringify({ queryId: '<doc_id>', variables })) }],
})
```

Der Legacy-Abruf von Gruppenmetadaten/Teilnehmern bleibt auf `w:g2` und ist bei den meisten WA-Web-Libraries bereits implementiert (`groupMetadata`, `groupQuery`-artige Calls); Membership-Approval braucht die IQ aus §11.2 explizit ergänzt — die meisten Libraries fragen sie nicht ab.

| Warum es scheitert | Fix |
|---------------|-----|
| Fest kodierte `doc_id` für eine Gruppen-/Community-Op | `doc_id` rotiert mit jedem APK-Build (bestätigt: 4 Gruppen-Ops rotierten allein zwischen 2.26.38.10 und 2.26.41.6; 13 der 21 Ops in §4.1 unterscheiden sich zwischen 2.26.41.6 und 2.27.2.2, und `CreateGroup` rotierte von 2.26.49.6 zu 2.27.2.2 erneut); aus einer aktuellen Katalog-Extraktion beziehen, nicht fest pinnen |
| Annahme, Membership-Approval sei immer Legacy-`w:g2` | Es ist feature-gegated; sobald das Flag serverseitig für einen Account an ist, erscheinen ausstehende Requests nur noch via MEX `QueryMembershipApprovalRequests` — beide Pfade implementieren oder künftig MEX-only |
| Annahme, eine Community habe ihren eigenen JID-Typ | Hat sie nicht — über die eigene `@g.us`-JID der Parent-Gruppe adressieren, wie jede andere Gruppen-Op |
| Versuch, einen gated Join-Request programmatisch zu submitten | Die Variablennamen von `JoinMembershipForm` sind `found` (2.27.2.2, §11.2), aber die Antworten werden als `encrypted_payload` unter einer `key_id` plus einem `reporting_token` gesendet; Key- und Payload-Konstruktion sowie die Response wurden nicht getraced, daher noch nicht mit Zuversicht implementierbar |

---

## 14. Wichtige Unterscheidungen

- **Eine Community ist eine klassifizierte Gruppe, keine separate Entität.** Keine `community_jid`; die eigene JID der Community ist eine Gruppen-JID mit Node-Typ 1 (`parent`).
- **`member_share_group_history_mode`** (wer darf neuen Beitretenden aktuelle History teilen, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4) ist unabhängig von **`membership_approval_mode_enabled`** (Join-Request-Gating, §9/§11) — beides sind `SetGroupProperty`-Felder, die aber unterschiedliche Features steuern.
- **`w:g2`-Report-to-Admin** ([WA_REPORTING.md](WA_REPORTING.md) §9) und der **`w:g2`-Membership-Approval-Requests-Fallback** (§11.2) teilen sich einen Namespace, sind aber unabhängige Kindelemente (`reports`/`allow_admin_reports` vs. `membership_approval_requests`).
- **`JoinMembershipForm`**: Op, Call-Site und Variablennamen sind `found` (2.27.2.2); ihre Rolle als Submit-seitige Op ist weiterhin `inferred`, Payload-Verschlüsselung und Response sind `unknown`.
- **Promote/Demote** hat keine identifizierte MEX-Operation; als ungeklärt behandeln, nicht als "läuft nur über Legacy-`w:g2`" (Annahme, keine Evidenz). **Remove-Participant** hat seit dem 2.27.2.2-Katalog `RemoveGroupParticipants` (§7).

---

## 15. Community-Join-Approval-Flow (wie derzeit belegt)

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

## 16. Offene Punkte / Gotchas

- `JoinMembershipForm`: Variablennamen rekonstruiert (2.27.2.2, `X/Rgw`, §11.2); Response-Form, Payload-Verschlüsselung/Key-Schedule und wann sie gesendet wird (bei jedem Join oder nur mit Formular) bleiben `unknown`.
- `GroupMembershipRequestUpdate`: Variablen in 2.27.2.2 rekonstruiert (`X/Cdo`, §4.3); Response-Form `unknown`.
- `GroupRevokeAddRequests` (neu im 2.27.2.2-Katalog): kein Caller im Smali gefunden.
- `QueryMembershipForm`, `QueryGroupRootKey`, `GroupIntegritySignalsQuery`, `GetPreRegGroupSetupQuery`, `SendPreRegGroupInvitesMutation`: Caller lokalisiert, Variablen und Responses nicht rekonstruiert (§4.1a).
- Promote/Demote: keine MEX-Op identifiziert; Legacy-only vs. fehlend-im-Katalog ist ungeklärt (Remove-Participant: `RemoveGroupParticipants`, 2.27.2.2).
- `CreateCommunity`: keine solche MEX-Op existiert, weiterhin gültig im 2.27.2.2-Katalog (260 Ops, kein `*Community*Create*`-Name); der Community-Erstellungspfad ist ungeklärt (Client-Wizard, der `CreateGroup` + Linking verkettet, ist die Arbeits-Vermutung, nicht bestätigt). Der `CreateGroup`-Handler trägt `parent`-bezogene Strings (`create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`) in seinem Handler (2.27.2.2, `found`), was zur Erstellung einer Parent-Gruppe samt Einstellungen in einem Call passt, es aber nicht belegt (`inferred`).
- 2.27.2.2: dieser Report wurde stichprobenartig geprüft, nicht vollständig neu verifiziert; nicht neu getraced sind §3 (Legacy-`GetGroupInfo`-IQ-Form) und die `X/`-Call-Site-IDs in §4.3 und §11.3 (2.26.41.6- / 2.26.45.10-IDs, rotiert).
- Alle Claims in §11 über die reine DB-Tabellen-Existenz hinaus sind statische Analyse; nichts hier ist traffic-getestet (gemäß dem Evidence-Contract — es wurde für diesen Report keine Live-Server-Interaktion durchgeführt).
