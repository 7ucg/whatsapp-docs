# WhatsApp GraphQL / Mex Query ID Reference — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Every GraphQL/Mex persisted-query `doc_id` across WhatsApp's 6 first-party query-ID systems (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), generated from the project's research archive's `Querys/` catalogs, with a per-operation kind/function/variables table for `mex` and JSON/CSV downloads of all operations

---

## 1. Overview

`doc_id` is the numeric persisted-query ID WhatsApp's Android client sends on the wire for a GraphQL/Mex operation instead of the query text. All IDs below are `found in` first-party JSON/binary assets WhatsApp ships inside its own APK (`assets/*_client_persist_ids.json` and related), not extracted from obfuscated bytecode — the strongest evidence tier short of a live traffic capture. Static analysis only: none of these were `tested on` a live server, and an ID may be rotated or retired between app versions without notice (see §4 for 2.26.49.6 -> 2.27.2.2 and each system's `info.md` in the research archive for older diffs).

Target: consumer `com.whatsapp` 2.27.2.2 (versionCode `270200200`). Business `com.whatsapp.w4b` 2.27.2.2 figures in the table and in §3.2 were counted directly from the unpacked Business APK assets (`found`; those files are not archived under the research archive's `Querys/*/research/`), so the Business column is `unknown` for any catalog where that tree was unavailable to the generator.

| System | `schema` value | Ops (consumer / Business) | Notable |
|---|---|---|---|
| [`mex`](#21-mex-whatsapp_mex) | `whatsapp_mex` | 260 / 260 | The main Mex catalog; byte-identical consumer vs Business at 2.27.2.2; **diverges from WA Web IDs for the same operation name** — see §3.1 |
| [`www`](#22-www-whatsapp) | `whatsapp` | 288 / 270 | Payments (Brazil/India/Pix/Caravan), GenAI (`Imagine*`/`MetaAi*`/`AiSticker*`/`Wass*Muse*`), blob storage (`Mcs*`), Events; Business lacks 22 consumer ops and adds 4 (§3.2) |
| [`facebook-schema`](#23-facebook-schema-facebook) | `facebook` | 17 / 241 | Business app has 230 exclusive operations: catalog/product management, marketing messages, ads/CTWA, lead-gen |
| [`wamo`](#24-wamo-wamo) | `wamo` | 22 / 22 | Small, stable catalog; "WAMO" meaning not otherwise evidenced |
| [`whatsapp-schema`](#25-whatsapp-schema-whatsapp-distinct-catalog) | `whatsapp` | 57 / 57 (+3 `_copied` Bloks, no `doc_id`) | Distinct from `www` despite the same schema value; dominated by `GenAIImagine*`/`MetaAI*`/`MEmu*`-prefixed operations plus `DCP*`/`IAC*` (digital-content purchase) |
| [`whatsapp-client-persist`](#26-whatsapp-client-persist-hash-derived-doc_id) | `whatsapp` | 57 | Same asset as `whatsapp-schema`, shown for the `doc_id` **derivation**: `client_doc_id` = `operation_name_hash ∥ operation_text_hash` (re-verified by the generator: 0 mismatches over 647 entries across all catalogs incl. `_copied`); the numeric `doc_id` itself is server-assigned |

Not included below: `media-connection` (the `media_conn` REST-ish endpoint, not a GraphQL catalog — see `WA_MEDIA_UPLOAD.md`) and `mex-argo-response-types` (response **type** definitions for the `mex` catalog, no `doc_id`s of their own).

Tags in the tables: `(added in V)` = first seen in the research archive's retained snapshot V (only shown for snapshots after 2.26.41.6); `(rotated in 2.27.2.2; was ...)` = same operation name, new `doc_id` vs 2.26.49.6; struck-through rows are operations kept from earlier snapshots that the 2.27.2.2 asset no longer ships.

---

## 2. Query ID tables

### 2.1 Mex (`whatsapp_mex`)

#### 2.1.1 Account (9 ops)

Source: `Querys/mex/account.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AccountLoginMutation` | `27298465499757127` |
| `AccountLogoutMutation` | `26863447609979194` |
| `GetAccountEmailStateQuery` | `40577184611896434` (added in 2.27.2.2) |
| `GetAccountEmailsOptInQuery` | `39843909978589355` (added in 2.26.47.6) |
| `OrgSendEmailCode` | `28659396457057459` (added in 2.26.45.10) |
| `OrgVerifyEmailCode` | `29096159596657036` (added in 2.26.45.10) |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` |
| `RemoveAccountReachoutTimelock` | `25040013452293167` |
| `SetAccountEmailsOptInMutation` | `29718277574430491` (added in 2.26.47.6) |

#### 2.1.2 Business Catalog (4 ops)

Source: `Querys/mex/business-catalog.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AgeCollection` | `28777969948525048` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` |
| `WamoAfsAgeCollection` | `26154657254175071` |
| `WamoAssetCollection` | `29685834197684623` |

#### 2.1.3 Community (5 ops)

Source: `Querys/mex/community.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `QueryCommunityParticipantCount` | `24831282379859022` |
| `QueryCommunityParticipants` | `30855910830677640` (added in 2.27.2.2) |
| `QuerySubgroupParticipantCount` | `24822575720735250` |
| `QuerySubgroups` | `25830962826503979` |
| `UpdateCommunityOwner` | `24781435194845316` |

#### 2.1.4 Group (32 ops)

Source: `Querys/mex/group.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AddParticipantsToGroupV2` | `29208808405467271` |
| `AddParticipantsToGroupsV3` | `29552535667666170` |
| `AddParticipantsToInteropGroup` | `25732168276369451` |
| `AllowNonAdminGroupCreation` | `32024438593867697` |
| `CreateGroup` | `29845454451756663` (rotated in 2.27.2.2; was `29552849597631736`) |
| `GetPreRegGroupAddRequestsQuery` | `24289956657350147` |
| `GetPreRegGroupSetupQuery` | `30376131075307164` (added in 2.26.45.10) |
| `GroupIntegritySignalsQuery` | `29546466778291252` (added in 2.26.45.10) |
| `GroupJoin` | `29530803659920714` (added in 2.27.2.2) |
| `GroupMembershipRequestUpdate` | `28746221238391491` |
| `GroupRevokeAddRequests` | `29070987819270580` (added in 2.27.2.2) |
| `GroupUpdateParticipantProperty` | `40529848596662073` (added in 2.27.2.2) |
| `GroupsCreateInteropGroup` | `25726817620301611` |
| `GroupsStoreAndSendInvitesSMSMutation` | `27018112604523582` |
| `GroupsStoreInvitesSMSMutation` | `25508574885415377` |
| `JoinMembershipForm` | `28997137096573014` (added in 2.26.45.10) |
| `LeaveInteropGroup` | `25346167795013271` |
| `QueryBatchGetGroups` | `40195257903454045` |
| `QueryGroupInfo` | `29285896334373480` |
| `QueryGroupInfoByCode` | `29181721814794962` |
| `QueryGroupRootKey` | `28957279197275836` (added in 2.26.45.10) |
| `QueryInteropGroupInfo` | `39533770812933291` |
| `QueryLinkedGroupInfo` | `29322349470692183` |
| `QueryMembershipApprovalRequests` | `28584744077887639` |
| `QueryMembershipForm` | `28900677919617443` (added in 2.26.45.10) |
| `QueryMembershipFormRequests` | `29191635107172217` (added in 2.26.47.6) |
| `QueryParticipatingGroups` | `41042376402019827` |
| `QuerySuggestedGroups` | `24787010514300288` |
| `RemoveGroupParticipants` | `31077259161862970` (added in 2.27.2.2) |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` (added in 2.26.45.10) |
| `SetGroupProperty` | `24688994337458819` |
| `SetGroupResetInviteLink` | `24812851838367451` |

#### 2.1.5 Managed Account (16 ops)

Source: `Querys/mex/managed-account.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `ManagedAccountAcceptLinkingMutation` | `26708926155457677` |
| `ManagedAccountAcknowledgeTransitionMutation` | `29732909109637030` (added in 2.26.49.6) |
| `ManagedAccountCompleteLinkingMutation` | `26866501363013203` |
| `ManagedAccountGetSponsorAgeVerificationInfoQuery` | `29104233315860238` |
| `ManagedAccountGraduationLinkingQuery` | `30706865882246449` (added in 2.26.49.6) |
| `ManagedAccountGraduationSetAgeExperienceMutation` | `40426055237041295` (added in 2.26.49.6) |
| `ManagedAccountInitiateLinkingQuery` | `28264032386609618` |
| `ManagedAccountQuery` | `29121455097488792` |
| `ManagedAccountRevokeLinkingMutation` | `30074286548926705` (rotated in 2.27.2.2; was `27435058196100677`) |
| `ManagedAccountSyncActivities` | `26594352680227840` |
| `ManagedAccountUpdatePinMutation` | `27653949584193082` |
| `ManagedAccountValidateLinkingQuery` | `28035190062820424` |
| `MultiAccountRevokeAccount` | `25846242091639661` |
| `VpcDecideConsent` | `27431173896580682` (added in 2.26.48.10) |
| `VpcRedeemConsent` | `30279632131623655` (added in 2.26.48.10) |
| `VpcRequestConsent` | `29459387233691016` (added in 2.26.48.10) |
| ~~`AddMultiAccountLink`~~ | ~~`25502812266025193`~~ (absent from the 2.27.2.2 asset; last seen in the 2.26.38.10 snapshot) |

#### 2.1.6 Newsletter (48 ops)

Source: `Querys/mex/newsletter.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `FetchNewsletterRankingFeatures` | `24742757908756088` |
| `NewsletterAcceptAdminInvite` | `24934958956134858` |
| `NewsletterAdminDemote` | `25054538847517281` |
| `NewsletterAdminInvite` | `26278681041745438` |
| `NewsletterAdminInviteRevoke` | `24369392486051948` |
| `NewsletterAdminMetadataQuery` | `26882701001369256` |
| `NewsletterAdminProfileUpdate` | `25959584293627630` |
| `NewsletterAdminProfilesQuery` | `28089989690595314` |
| `NewsletterBlockUser` | `28321960174148005` |
| `NewsletterChangeOwner` | `24737692515842078` |
| `NewsletterChangeWamoSub` | `25201342542835866` |
| `NewsletterCounterDecrement` | `29649372531322040` (added in 2.26.45.10) |
| `NewsletterCounterIncrement` | `28362058140139120` (added in 2.26.45.10) |
| `NewsletterCreate` | `27009199332109318` |
| `NewsletterCreateReportAppeal` | `27792557363683798` |
| `NewsletterCreateVerified` | `27777918425146464` |
| `NewsletterDelete` | `31838460859131915` |
| `NewsletterDirectoryCategoryPreview` | `27432651036395658` |
| `NewsletterDirectoryList` | `27480627564903390` |
| `NewsletterDirectorySearch` | `27887355094203575` |
| `NewsletterDisableWamoSub` | `31916794074578680` |
| `NewsletterEnableWamoSub` | `25122474967344830` |
| `NewsletterEnforcementAlertStates` | `27640745535604048` |
| `NewsletterEnforcements` | `27089116857425014` |
| `NewsletterFollowers` | `25646542368289354` |
| `NewsletterFollowing` | `26856957210673444` |
| `NewsletterHide` | `25033614912931367` |
| `NewsletterInsights` | `24672564052397921` |
| `NewsletterJoin` | `24658527423838739` |
| `NewsletterLabelAiContent` | `27470054215955630` |
| `NewsletterLabelPaidPartnership` | `26221505494211174` |
| `NewsletterLeave` | `25758579043742316` |
| `NewsletterLinkPreviewCheck` | `24188786150796507` |
| `NewsletterLogExposures` | `24606408825709914` |
| `NewsletterMetadata` | `26629010453445271` |
| `NewsletterMetadataUpdate` | `27150690864552229` |
| `NewsletterPinMessages` | `28521965914059511` |
| `NewsletterPollVoterList` | `24803802869271956` |
| `NewsletterQuestionResponseStateUpdate` | `28955984354029416` |
| `NewsletterReactionSendersList` | `25219734117717032` |
| `NewsletterRecommended` | `29094080403564923` |
| `NewsletterSimilar` | `36410329795280256` |
| `NewsletterUnhide` | `24551592861177484` |
| `NewsletterUnpinMessages` | `37386851567568720` |
| `NewsletterUpdateUserSetting` | `24935528202764688` |
| `NewsletterUpdateVerification` | `27133493439664458` |
| `NewsletterUserReports` | `27149305681394065` |
| `NewslettersAdminCapabilitiesQuery` | `27579307995002556` |

#### 2.1.7 Other (95 ops)

Source: `Querys/mex/other.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AddTrustedDeviceMutation` | `24522952587403287` |
| `BizIntegrityQuery` | `40370505212564418` |
| `BusinessHoldoutsExposeQuery` | `29899218756363389` (added in 2.27.2.2) |
| `BusinessHoldoutsQuery` | `29098585676507303` (added in 2.27.2.2) |
| `ContactDiscoveryQuery` | `39826015427012232` |
| `ContactIntegrityQuery` | `39508682322113090` |
| `ContactsBackupKeysQuery` | `29469397949415468` |
| `ContactsBackupMutation` | `25507366408898459` |
| `ContactsBackupQuery` | `40527828633482597` |
| `ContactsDeltaSyncMutation` | `28484595634556713` |
| `ContactsUploadMutation` | `26270332909283337` |
| `CreateEnforcementAppeal` | `26933630359642347` |
| `CreateInviteCode` | `28129537000053664` |
| `DeleteTrustedDeviceMutation` | `33867503889559538` |
| `EntListBackupContainers` | `28945353335091722` |
| `EntListBackupFiles` | `28985280494458257` |
| `EscpsMigration` | `25342222212064844` |
| `FetchBotPKICRL` | `34584235367888222` |
| `FetchReachoutTimelockQuery` | `28799938419666228` |
| `FetchUserNoticesByID` | `24915568951426291` |
| `FetchUserPictureInfo` | `25816959087973107` |
| `FmxStartChatContextIntegrityQuery` | `28554422367590496` |
| `GenerateLinkingDataBundle` | `29616293324638717` |
| `GetAgeExperience` | `39911998051779941` |
| `GetAutoConfConfidenceChallenge` | `25578301865133112` |
| `GetCacheableUnlinkedDataBundle` | `28227909353555527` |
| `GetDsbInfo` | `24832343819719050` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` |
| `GetInviteInfo` | `28739831402335149` |
| `GetRegistrationUpsells` | `7568663459923361` |
| `GetTrustedDevicesQuery` | `27153479274308570` |
| `GetTwofaQuery` | `27607098285573573` |
| `GetUnlinkedDataBundle` | `27312253971806041` |
| `GetUnpauseWithoutFoaNonce` | `29267872862838654` |
| `GetWaMeLinkQuery` | `28524705720558348` |
| `GetWaOldResponse` | `25784374561179853` |
| `HasBusinessIntent` | `29432807179650832` |
| `IntegrityFeaturesContextQuery` | `28816340578029460` |
| `IplsClientHandshakeInitRequest` | `28529461280028767` |
| `IplsClientHelloPayload` | `25376330595367716` |
| `IplsdClientHelloV2` | `26561780580105679` |
| `IplsdClientInitV2` | `39502578799390736` |
| `LinkedProfilesRemove` | `24537675509265525` |
| `LinkedProfilesSet` | `25013968611531010` |
| `LinkedProfilesUpdate` | `24876967165297614` |
| `LogEventInviteCreate` | `27409709725288255` |
| `LogServerSentInviteIntent` | `26580640204871219` |
| `MessageCappingOteRequestMutation` | `36625113040420390` |
| `MigrateBlocklistLid` | `25028600226770432` |
| `MobileConfigConsistencyLoggingQuery` | `40810973575156506` |
| `MobileConfigFetchQuery` | `38808546565425547` |
| `NotifyPushName` | `25900490552974543` |
| `OhaiKeyConfigQuery` | `24125252010416736` |
| `PathfinderUnsamplingConfigQuery` | `28440535365563793` |
| `PrimaryContactsFullSyncMutation` | `28200214626340879` |
| `ProfilePictureMutation` | `24714239711610700` |
| `QRCodeScan` | `28094661400207385` |
| `QueryInviteLink` | `24886959990956186` |
| `RegistrationDynamicUpsellShown` | `25435755019399064` |
| `RegistrationUpsellShown` | `25896605016620945` |
| `ReminderCreate` | `32149118614673399` |
| `ReminderDelete` | `25462476600019778` |
| `RequestPeerLogsUploadForBugMutation` | `25383561471254437` |
| `SelfContactsQuery` | `29166244983007672` |
| `SetAgeExperienceMutation` | `26051006311231325` |
| `SetTwofaMutation` | `28092515560345874` |
| `SetWamoUserIdVersion` | `8148672891859281` |
| `SideContactsFullSyncMutation` | `28792183310440938` |
| `StartChatContextIntegrityQuery` | `29182815628016301` |
| `SubmitAge` | `26049558371296621` |
| `SuggestedContactsV2` | `29369474772663779` (rotated in 2.27.2.2; was `27975928708752469`) |
| `SuggestedInviteContacts` | `28874300802264098` (added in 2.26.45.10) |
| `TeeChatParticipationGenerateToken` | `28732163623100345` |
| `TosSetResult` | `25225843213776555` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` |
| `UpiOnboardingSendOtpMutation` | `25829794080022469` |
| `UpiOnboardingVerifyOtpQuery` | `28872007139074500` |
| `UserCountryCodeGet` | `28521691434198653` |
| `UsyncQuery` | `29124469490552615` |
| `ValidateVerifierConfidence` | `25879669248324812` |
| `WABinaryDemoQuery` | `25407430348912370` |
| `WWWCreateAccessToken` | `7956082757804344` |
| `WWWCreateUser` | `8548056818544135` |
| `WWWDeleteUser` | `7989555047767245` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` |
| `WWWGetCertificates` | `26134625216181237` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` |
| `WWWTriggerAcountRecovery` | `24896267680055094` |
| `WWWValidateCanonicalUser` | `26336216866031557` |
| `WamoFetchAdhocNoticeById` | `24836056786043942` |
| `WamoFetchIdentityToken` | `24861280723500826` |
| `WamoSubGetComplianceInfo` | `25390091053909083` |
| `WamoUserIdVersion` | `7832084743535023` |
| `XWA2MessageCappingInfoQuery` | `29760748933527446` |

#### 2.1.8 Payment (1 ops)

Source: `Querys/mex/payment.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `PaymentsIsAccountRecoverable` | `28800417202900855` |

#### 2.1.9 Privacy (10 ops)

Source: `Querys/mex/privacy.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `GetPrivacyContactListQuery` | `26075242322176909` |
| `GetPrivacySettingsQuery` | `26255867887379573` |
| `InteropPrivacySettingWithContactListUpdate` | `24913399124998598` |
| `InteropPrivacySettingsQuery` | `24110014502008943` |
| `InteropPrivacySettingsUpdate` | `25421856497452763` |
| `IplsLidVaultClientHello` | `28857513227253545` (added in 2.26.47.6) |
| `IplsLidVaultHandshakeInit` | `29014477421568075` (added in 2.26.47.6) |
| `PnSharingPhoneNumberFetch` | `29229648029980096` (added in 2.26.45.10) |
| `SetPrivacySettingMutation` | `26887749497493182` |
| `UpdatePrivacyContactListMutation` | `26375158178762799` |

#### 2.1.10 Registration Auth (26 ops)

Source: `Querys/mex/registration-auth.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `CheckPasswordMutation` | `26881928138061632` |
| `DeletePasswordMutation` | `27247058691550586` |
| `GetRegMethodsInfoQuery` | `28676776871949577` (added in 2.26.45.10) |
| `HasPasswordQuery` | `25386132944400003` |
| `PasskeyDeleteMutation` | `25225683640428243` |
| `PasskeyExistResponseQuery` | `29959071793682838` |
| `PasskeyListExistResponseQuery` | `29302342196118997` |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `PaymentsPasskeyAuthChallengeMutation` | `26425370627105628` |
| `PaymentsPasskeyCleanupMutation` | `26538338805859092` |
| `PaymentsPasskeyEnrollChallengeMutation` | `25233109079721001` |
| `PaymentsPasskeyEnrollVerifyMutation` | `26563835863283058` |
| `PaymentsPasskeyHasCredential` | `35935510929380751` |
| `PaymentsPasskeyRegisterFinishMutation` | `26658791263822236` |
| `PaymentsPasskeyToggleChallengeMutation` | `26133062322993192` |
| `PaymentsPasskeyToggleCleanupMutation` | `26492078607084840` |
| `PaymentsPasskeyToggleOffMutation` | `26267673096201391` |
| `PaymentsPasskeyToggleOnMutation` | `25841989828834577` |
| `RegistrationPasskeyClear` | `25111972538494859` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` |
| `SetPasswordMutation` | `33855141324134176` |

#### 2.1.11 Status (6 ops)

Source: `Querys/mex/status.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `GetTextStatusList` | `7749651435149679` |
| `QueryOnlineStatusFromPDP` | `29323471907278973` |
| `QueryOnlineStatusLastSeenFromPDP` | `39591023553876390` |
| `ReportSimStatus` | `36650869897861120` |
| `UpdateTextStatus` | `25863197129975892` |
| `UpdateUserStatus` | `30677474071896971` |

#### 2.1.12 Username (8 ops)

Source: `Querys/mex/username.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `UsernameCheck` | `28847520141576154` |
| `UsernameCheckMulti` | `28753992470932227` |
| `UsernameGet` | `39273761942272284` |
| `UsernameGetRecommendationsQuery` | `25772260475802447` |
| `UsernamePhoneNumberPrivacyGetQuery` | `29264643203229836` (added in 2.26.45.10) |
| `UsernamePhoneNumberPrivacyUpdateMutation` | `28835748819379698` (added in 2.26.45.10) |
| `UsernamePinSet` | `25529696019976770` |
| `UsernameSet` | `27108705368767936` |

### 2.2 WWW (`whatsapp`)

#### 2.2.1 Account (4 ops)

Source: `Querys/www/account.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `WaAutofillFetchContactData` | `27086384111052120` |
| `WaAutofillSaveContactData` | `27154333200864745` |
| `WaThirdPartyLinkingGetDisconnectUrlQuery` | `27923307147368660` |
| `WaThirdPartyLinkingGetIntegrationStatusQuery` | `27266730613002885` |
| ~~`WaAutofillDeleteContactData`~~ | ~~`27500497289555231`~~ (absent from the 2.27.2.2 asset; last seen in the 2.26.38.10 snapshot) |

#### 2.2.2 Ai Genai (41 ops)

Source: `Querys/www/ai-genai.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AREffectCollectionMetadataQuery` | `40157674040544871` (added in 2.26.48.10) |
| `AiProactiveCampaignSend` | `28821852090769871` (added in 2.26.45.10) |
| `AiStickerImagineCreateMutation` | `29246551025006770` (added in 2.27.2.2) |
| `AiStickerImagineEditMutation` | `28485789394428525` (added in 2.27.2.2) |
| `AiStickersEntryEligibilityQuery` | `30042812505336437` (added in 2.27.2.2) |
| `DeleteAllMetaAiReminders` | `27588074600864955` |
| `DeleteMetaAiGroupReminder` | `27900206086345049` |
| `DeleteMetaAiReminder` | `27452652767721924` |
| `EditAGenAiTask` | `24357066917314968` |
| `GenAIImagine3pForIntentsWA` | `26873302172253406` |
| `GetAiPredictedAge` | `34158896507030941` |
| `GetMetaAiGroupReminders` | `28080709051599571` |
| `GetMetaAiReminders` | `29408839642106428` (rotated in 2.27.2.2; was `28346439451700907`) |
| `ImagineCanvasContentQuery` | `30071873682400348` (rotated in 2.27.2.2; was `29219080834448338`) |
| `ImagineEditMutation` | `27763243023298501` |
| `ImagineExpandMutation` | `28781860801475183` |
| `ImagineGenerateAnimateMutation` | `38078338298448754` |
| `ImagineIntentsMutation` | `27226922903577247` |
| `ImagineReportMutation` | `36732882843023849` |
| `MaibaAssistanceEligibility` | `29547972018137067` (added in 2.26.45.10) |
| `MetaAIVoiceWAOptionsFetchQuery` | `25173439348954281` |
| `MetaAIVoiceWAOptionsWithDefaultFetchQuery` | `32678535865070707` |
| `MetaAiCommandGetQuery` | `26391941983796719` |
| `MetaAiInAppSurveyEvent` | `24253041714395748` |
| `MetaAiInAppSurveySubmit` | `9286290901495750` |
| `MetaAiNullStateExposure` | `27916265274723234` |
| `MetaConfigNameFetchMutation` | `28794619956824423` (added in 2.26.45.10) |
| `NativeMLModelBatchedQuery` | `29695726556779024` (added in 2.26.48.10) |
| `SupportChatAuthRefreshMutation` | `39665131956464344` (added in 2.26.47.6) |
| `UnifiedConversationStartersQuery` | `34344055808526007` |
| `WAGenAIPresetsQuery` | `29435974589341042` |
| `WALiveEditingEffectQuery` | `28872965522374382` (added in 2.26.48.10) |
| `WAMetaAiFetchReelQuery` | `29110548108572424` (added in 2.26.47.6) |
| `WAStatusTemplatesCatalogueQuery` | `29088501530810286` (added in 2.26.48.10) |
| `WaActivityCentersQuery` | `28430591013275795` |
| `WaReadAloudAudioStreamQuery` | `29724815893781346` (added in 2.26.47.6) |
| `WaffleUserAgeCheckQuery` | `26764575806469446` |
| `WassCreateGroupMuseMemberTicketMutation` | `29620145307624878` (added in 2.27.2.2) |
| `WassCreateGroupMuseMutation` | `40169104789401617` (added in 2.26.47.6) |
| `WassGetGroupMuseTrainingQuery` | `30687837567471875` (added in 2.27.2.2) |
| `WassSetGroupMuseTrainingMutation` | `29696597649956323` (added in 2.27.2.2) |
| ~~`ImagineSpotlightMutation`~~ | ~~`24814269768178582`~~ (absent from the 2.27.2.2 asset; last seen in the 2.26.49.6 snapshot) |

#### 2.2.3 Business Catalog (20 ops)

Source: `Querys/www/business-catalog.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `BusinessInteractionPillsQuery` | `26641674408836111` |
| `BusinessPillsGeneratorBucketedQuery` | `28356499610617598` |
| `BusinessSearchPrefixBucketQuery` | `28046620631627169` |
| `GetBusinessProfileWebsiteShimUrlQuery` | `32216187747994820` |
| `OrgCheckDisplayName` | `28738875225734024` (added in 2.26.45.10) |
| `OrgCheckEmailEligibility` | `28705126895811065` (added in 2.26.45.10) |
| `OrgDirectory` | `28683672538000804` |
| `OrgGet` | `30272810935741150` (rotated in 2.27.2.2; was `27050759911288116`) |
| `OrgInvitePreview` | `29166886682947630` (added in 2.26.45.10) |
| `OrgJoin` | `29366364109633604` (added in 2.26.45.10) |
| `OrgLeaveMutation` | `28491454287217875` (added in 2.26.45.10) |
| `OrgList` | `29042472852120035` (rotated in 2.27.2.2; was `29345578898425062`) |
| `WAWebBizCreateOrderJobMutation` | `26504097415860764` |
| `WAWebBizGraphQLRefreshCartJob` | `25888664220811280` |
| `WAWebBizQueryOrderJobQuery` | `26400495852915746` |
| `WhatsAppBizIntegrityDeleteP2BReportQuery` | `27591014990598238` |
| `WhatsAppBizIntegrityP2BReportQuery` | `27458413440504781` |
| `WhatsappCatalogReportProduct` | `31943750621890740` |
| `WorkPublicContactInfoQuery` | `29154186964216430` (added in 2.26.45.10) |
| `WorkPublicOrgInfoQuery` | `28899689926378846` (added in 2.26.45.10) |
| ~~`OrgMemberSearch`~~ | ~~`39884553687825642`~~ (absent from the 2.27.2.2 asset; last seen in the 2.26.45.10 snapshot) |

#### 2.2.4 Events (18 ops)

Source: `Querys/www/events.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AddEventInvitations` | `29376320798686684` |
| `CreateEvent` | `29727161516972974` |
| `CreateEventGroupChat` | `29983411581263470` (added in 2.26.45.10) |
| `DeleteEvent` | `24671535952543811` |
| `GetEvent` | `30061625710097374` |
| `GetEventCoverImage` | `28048111841543330` |
| `GetEventLinkPreview` | `29125143903844645` |
| `GetOrCreateEventInviteLink` | `26392982740362906` |
| `JoinEventViaLink` | `40372299142415213` |
| `ListEvents` | `29170478519276516` |
| `NotifyEventHostPushName` | `40572844648981290` (added in 2.26.45.10) |
| `RemoveEventInvitations` | `29504337342536946` |
| `RemoveSelfEventInvitation` | `27063717026648637` |
| `RotateEventInviteLink` | `27134834146102810` |
| `SendEventInviteSms` | `28445289165145593` (added in 2.26.48.10) |
| `UpdateEvent` | `27442441785378771` |
| `UpdateEventRsvp` | `29926921576891681` |
| `ValidateCachedEventIDs` | `27508030125525954` |

#### 2.2.5 Managed Account (6 ops)

Source: `Querys/www/managed-account.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `WassAccountDeleteMutation` | `27325998463768336` |
| `WassAccountListProfilesQuery` | `39354589990852193` |
| `WassAccountRegisterMutation` | `28630766809946584` |
| `WassAccountRotateMutation` | `28027584810258514` |
| `WassAccountUpdateProfileMutation` | `28834460342877000` |
| `WassBotProfileQuery` | `39532700399676520` |

#### 2.2.6 Mcs Storage (19 ops)

Source: `Querys/www/mcs-storage.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `McsBeginTransaction` | `39327964580152540` |
| `McsCancelTransaction` | `28280164578318579` |
| `McsCommitTransaction` | `28478853561784838` |
| `McsCreateContainer` | `28303152332639785` |
| `McsDeleteContainerById` | `28769804612707501` |
| `McsDeleteContainerByKey` | `38532075046437558` |
| `McsDeleteFileByKey` | `28719627394394104` |
| `McsDeleteFilesByKeys` | `27531857006489039` |
| `McsGetContainerById` | `28458295163829623` |
| `McsGetContainerByKey` | `28898510263170685` |
| `McsGetFileByKey` | `28926028747081732` |
| `McsGetUsageSummaryForUseCase` | `38985840437728493` |
| `McsListContainers` | `29335618909359082` |
| `McsListFiles` | `29422456824085064` (rotated in 2.27.2.2; was `28931289856456672`) |
| `McsListPendingNewFiles` | `28191066843889238` |
| `McsListStorageTiers` | `39511576798488412` |
| `McsUpdateContainerById` | `28324984593849033` |
| `McsUpdateContainerByKey` | `26288821944148510` |
| `McsUpdateFileByKey` | `27969232962773496` |

#### 2.2.7 Other (50 ops)

Source: `Querys/www/other.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `AiSubscriptionStateQuery` | `27296789283296819` |
| `BotAnnouncementsControlUpdate` | `28111218478505420` |
| `BotProactiveMessageControlStatus` | `24651002484600325` |
| `BotProactiveMessageControlStatusUpdate` | `24122315620764244` |
| `BotProfilesSyncQuery` | `25828046330205657` |
| `CanonicalEntQueryFeature` | `24676915942008137` |
| `CanonicalEntSetupFeature` | `24192659730425374` |
| `CanonicalEntTeardownFeature` | `30858669277110518` |
| `CreateDogfoodingTaskMutation` | `26434237576236230` |
| `CreateGroupSuspensionAppealMutation` | `25646047815072526` |
| `CreateScheduledStatus` | `30183035244619401` (added in 2.26.45.10) |
| `FacebookAccountNameQuery` | `25250471057951834` |
| `GetSubscriptionsAndFeatureFlags` | `40734078632873745` (rotated in 2.27.2.2; was `29660112830252293`) |
| `GuestMetaConfigFetchMutation` | `29849076458110414` (added in 2.27.2.2) |
| `HatchChannelUnlinkMutation` | `27340642188918250` |
| `HatchContactsMuseStatusQuery` | `29195518256787308` (added in 2.26.49.6) |
| `HatchCreateAbraLinkMutation` | `29600386076216773` |
| `HatchGenAbraAccessTokenMutation` | `28872869399048438` |
| `HatchLinkedStatusGetQuery` | `28917918717862164` |
| `HatchMuseInviteCodeGetMutation` | `28800490139628192` (added in 2.27.2.2) |
| `HatchRemoveAbraLinkMutation` | `28655588770729058` (added in 2.26.45.10) |
| `InstagramAccountNameQuery` | `25214758521544979` |
| `ListPresetCoverImages` | `34976018872012652` |
| `MetaConfigFetchMutation` | `28207206725568030` |
| `MetaPoiTypeAhead` | `24998731673114764` |
| `NewsletterMigrationDestinationsQuery` | `38792056207107698` |
| `OxygenChannelOptInMutation` | `32987565744221084` |
| `OxygenChannelOptOutMutation` | `25230178203329240` |
| `OxygenChannelStatusQuery` | `25600766796255945` |
| `PaslGetLoggerConfig` | `25514254748263113` |
| `PmtaGetAiControlsQuery` | `35629699809954692` |
| `PmtaSetAiControlsMutation` | `35241761128770993` |
| `QuickPromotionWhatsAppBatchFetchRoot` | `28040209612333857` |
| `ResolveScheduledStatus` | `28894468926879240` (added in 2.26.45.10) |
| `SubmitBugReportMutation` | `25907249708909478` |
| `SupportContactFormMutation` | `25272895205718040` |
| `WABloksGetLayoutQuery` | `30475734565350111` (added in 2.26.49.6) |
| `WAQuickPromotionLogMutation` | `24712276558462963` |
| `WASupportMessageFeedbackMutation` | `25850332711237186` |
| `WWWAppGenerateCanonicalNonce` | `27842686628725617` |
| `WWWCanonicalUserValid` | `25129145013440739` |
| `WaBrowserPrivacyJurisdictions` | `30117197341206131` (added in 2.27.2.2) |
| `WaCreateLabyrinthBackupMutation` | `28879733168330431` |
| `WaDeleteLabyrinthAccountMutation` | `28265363833148886` |
| `WaDeleteLabyrinthThreadsMutation` | `28225921937086662` (added in 2.26.45.10) |
| `WaRotateLabyrinthEpochMutation` | `28362799320029789` |
| `WaUploadLabyrinthMessagesMutation` | `27777694425205287` |
| `WaVerifyDeepLinkQuery` | `29667450026226787` (added in 2.26.49.6) |
| `WdsAdoptionFetcherQuery` | `28985643297804738` (added in 2.26.48.10) |
| `WhatsAppBizIntegrityGenerateP2BReportQuery` | `28111261921817857` |
| ~~`WAGizmoPostMetadataQuery`~~ | ~~`26390610653941047`~~ (absent from the 2.27.2.2 asset; last seen in the 2.26.38.10 snapshot) |

#### 2.2.8 Payment (119 ops)

Source: `Querys/www/payment.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `BackfillStorageBenefitMutation` | `28766400626389551` (added in 2.26.45.10) |
| `BrAuthorizeBiometricPayment` | `28271291015865566` |
| `BrCompleteEnrollmentRegistration` | `28325056190435582` |
| `BrCreateCustomPaymentMethod` | `28743210128631546` |
| `BrDeletePaymentsDYIReport` | `29803955319210813` (added in 2.26.47.6) |
| `BrGeneratePaymentsDYIReport` | `29632845859735727` (added in 2.26.47.6) |
| `BrGetAuthOptions` | `35659782770336201` |
| `BrGetBizDiscoveryPartners` | `29048680764720543` |
| `BrGetMethods` | `28707496158888158` |
| `BrPasskeyAuthChallenge` | `27290935710545786` |
| `BrPasskeyCleanup` | `27302183602805607` |
| `BrPasskeyEnrollChallenge` | `26830925379936168` |
| `BrPasskeyEnrollVerify` | `36474095418872933` |
| `BrPasskeyHasCredential` | `27008709595464075` |
| `BrPasskeyRegisterFinish` | `27121137594174831` |
| `BrPasskeyToggleOff` | `27468284876142319` |
| `BrRemoveCustomPaymentMethod` | `38417669474513193` |
| `BrResolvePaymentAccountLink` | `39685990701047242` (added in 2.26.45.10) |
| `BrSaveCPF` | `25491798377107610` |
| `BrSetDefaultCustomPaymentMethod` | `28383932004559925` |
| `BrUpdateCustomPaymentMethod` | `29287718627495325` |
| `BrandIdsGetPhoneNumbers` | `28021532657522205` |
| `CaravanAcceptTermsMutation` | `29286619444301872` (added in 2.26.48.10) |
| `CaravanCancelPlanMutation` | `29241169002230269` (added in 2.26.48.10) |
| `CaravanCheckoutMutation` | `29806563668947890` (added in 2.26.48.10) |
| `CaravanContractQuery` | `29602180289415344` (added in 2.27.2.2) |
| `CaravanDestinationsQuery` | `29874825312125279` (added in 2.26.48.10) |
| `CaravanEligibilityQuery` | `29736139362665349` (rotated in 2.27.2.2; was `28625249227170258`) |
| `CaravanInstallInfoQuery` | `29048328514826883` (added in 2.26.48.10) |
| `CaravanMyPlansQuery` | `29880377474918900` (added in 2.26.48.10) |
| `CaravanOrderQuery` | `29592299283707124` (added in 2.26.48.10) |
| `CaravanPlanDetailsQuery` | `29322657750739209` (rotated in 2.27.2.2; was `40411609621817676`) |
| `CaravanPlansQuery` | `28967113656274868` (added in 2.26.48.10) |
| `CheckUpiBalance` | `37205951525662520` |
| `CommerceMetadataTranslations` | `29400083072980304` (added in 2.26.48.10) |
| `CompletePixTransaction` | `25561969973442564` |
| `CompleteUpiOnboardingDev` | `28386728884291675` |
| `CreateEnrollment` | `27165641776466176` |
| `CreateUpiBillCheckoutSession` | `29495333573459090` (added in 2.27.2.2) |
| `DeleteUserBillAccount` | `24937622855831031` |
| `EnrollAndGetIncentiveReferralId` | `26794756530116494` |
| `EnrollUpiIncentive` | `26023594000671724` |
| `FetchRemittancePrefillDetails` | `28914424388175072` |
| `GenCreatePaymentKey` | `24662763616751127` |
| `GenDeletePaymentKey` | `25206218195637619` |
| `GenGetPaymentComplaintById` | `27091436020525260` |
| `GenGetPaymentComplaintEligibility` | `39538245112456854` |
| `GenInstitutionList` | `27006363375654584` |
| `GenOnboardUpiSmb` | `35018733734408997` |
| `GenPayWithPixPrecheck` | `26447769208231336` |
| `GenRaisePaymentComplaint` | `27569318002686860` |
| `GenShareRemittanceTransactionIntent` | `27219114284360648` |
| `GenSyncPaymentComplaintStatus` | `37437592085855656` |
| `GenUpdatePaymentKey` | `31853210500991234` |
| `GenUprPaymentConfig` | `26905963415743456` |
| `GenUprPaymentConfigForViewer` | `37307071662269517` |
| `GetBillComplaintUrl` | `33320245170908123` |
| `GetBillReceipt` | `24825217813815706` |
| `GetBillerPlans` | `29554356477499437` |
| `GetCanonicalSubscriptionsAndFeatureFlags` | `29781210598234022` (added in 2.26.47.6) |
| `GetEligibility` | `26212557348384404` |
| `GetEnrollmentRegistrationOptions` | `27217118251309232` |
| `GetMerchantPixInfo` | `32899184613062020` |
| `GetPaymentKey` | `27880014938364373` |
| `GetPixBankList` | `28562400420037091` |
| `GetPixInfo` | `28089877760638572` |
| `GetPixNativeInfo` | `27960478203639972` |
| `GetRemittanceTransactionDetails` | `27920492104259161` |
| `GetUpiAccounts` | `25691302307224710` |
| `GetUpiBankList` | `27764018976534565` |
| `GetUpiListKeys` | `27862733263311623` |
| `GetUpiLiteDetails` | `25808397275476137` |
| `GetUpiP2mConfig` | `26960446340300058` |
| `GetUpiP2mPaymentLinkMetadata` | `28613848234981109` (added in 2.26.45.10) |
| `GetUpiPurposeLimitingKey` | `25956012240759793` |
| `GetUpiRecoveryConfiguration` | `29133187799715030` (rotated in 2.27.2.2; was `40357066317210847`) |
| `GetUpiSmsContentAndVmn` | `27381815234778100` |
| `GetUpiToken` | `37628063080114238` |
| `HatchCvmWaitlistGetMutation` | `29661407333451896` (added in 2.26.48.10) |
| `HatchGenFrlPaymentsAccessTokenMutation` | `28082251558121402` (added in 2.26.45.10) |
| `HatchSubscriptionCatalogGetMutation` | `40764483286529243` (rotated in 2.27.2.2; was `29523179280646986`) |
| `HatchSubscriptionChangeMutation` | `39526056197042142` (added in 2.26.45.10) |
| `HatchSubscriptionGetMutation` | `28882928758025219` (added in 2.26.45.10) |
| `HatchSubscriptionNameSaveMutation` | `29684926594446512` (added in 2.26.47.6) |
| `HatchSubscriptionNativePurchaseStartMutation` | `28998665956492747` (added in 2.26.47.6) |
| `HatchSubscriptionNativeTerminalMutation` | `40396983066559468` (added in 2.26.47.6) |
| `HatchSubscriptionPaymentPortalMutation` | `28538112905888138` (added in 2.26.45.10) |
| `PaymentHealthChecks` | `29702865622634804` |
| `PaymentReminderCancel` | `24755605054137414` |
| `PaymentReminderCreate` | `26322317040760200` |
| `PaymentReminderGet` | `26644104721946832` |
| `PaymentReminderStop` | `26813099368301639` |
| `RevokeEnrollment` | `27363464346658702` |
| `SaveRemittancePaymentMessageId` | `26662893096684911` |
| `SaveSenderPaymentMessagePreference` | `35084492951197547` |
| `SetUpiChangeMpin` | `27149786891388216` |
| `SubsBenefitStatus` | `29411934941830259` |
| `SyncSubscriptionNotificationLocale` | `29130278859957835` (added in 2.26.47.6) |
| `UpiAcceptMandate` | `26786867597629452` |
| `UpiCreateMandate` | `26775212245448044` |
| `UpiExecuteMandate` | `26461549356828409` |
| `UpiPauseMandate` | `27067583129520630` |
| `UpiRegister` | `29261864896770038` (added in 2.26.48.10) |
| `UpiRejectMandate` | `26669988755996836` |
| `UpiResumeMandate` | `26691956223780313` |
| `UpiRevokeMandate` | `25917438317930591` |
| `WaAutofillAcknowledgeWalletTerms` | `29161083453575751` (added in 2.26.45.10) |
| `WaAutofillFetchSettings` | `39631171136530849` |
| `WaAutofillUpdateNegativeInteraction` | `28230445276622828` |
| `WaAutofillUpdateSaveCvv` | `29335689902697354` |
| `WaWalletExperienceGateQuery` | `30067108596222510` (added in 2.26.45.10) |
| `WaWalletServiceQuery` | `28091056513894180` (added in 2.26.45.10) |
| `WamoAfsSubscriptionInfoQuery` | `26173991525527519` |
| `WamoPromoIdDeleteMutation` | `35985621974354822` |
| `WamoPromoIdQuery` | `35176707691976469` |
| `WamoPromoIdSetMutation` | `27944525051814324` |
| `WamoSubCancelSubscription` | `24229142763394573` |
| `WamoSubOverrideSubscriptionStatusMutation` | `24524888373876351` |
| `WamoSubQueryStatus` | `25015488928115162` |

#### 2.2.9 Registration Auth (11 ops)

Source: `Querys/www/registration-auth.md` in the project's research archive (category only; `doc_id`s re-keyed from the 2.27.2.2 asset).

| Operation | doc_id |
|---|---|
| `CreateAccessToken` | `34539768132288875` |
| `ExternalCtxAuthoriseWAChat` | `31162432756736008` |
| `GetLoginUrl` | `25750171664637700` |
| `GetSignupMetadata` | `28575726832079097` |
| `RegisterAllAccounts` | `29771348539183337` (rotated in 2.27.2.2; was `29659751013629239`) |
| `RegisterInit` | `25224082377250598` |
| `WaAcsGetConfig` | `27388182297440754` |
| `WaAcsIssueCredentials` | `26645395115100537` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` |
| `XfbWaChangePasswordMutation` | `27534818572826036` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` |

### 2.3 Facebook Schema (`facebook`)

Source: `Querys/facebook-schema/info.md` in the project's research archive.

#### 2.3.1 Operations (consumer 17 total; 15 here, 2 in §2.3.2) (15 ops)

| Operation | doc_id | In Business app? |
|---|---|---|
| `AcDcCreateDigitalCommerceNonse` | `28934830669490644` | No — main-app-only |
| `BizAlertsNotificationList` | `25131061249916279` | Yes, identical |
| `BizAlertsOrdersDeprecationAlertMutation` | `39455366487443723` (added in 2.26.45.10) | Yes, identical |
| `BizAlertsUpdateMutation` | `31887288120915506` | Yes, identical |
| `CtwaAdsContextBizQuery` | `28454201244247378` | Yes, identical |
| `DigitalContentIAPPurchaseQuoteMutation` | `24407486212227381` | Yes, identical |
| `FBARScriptingPackagesLatestVersionQuery` | `30566163129651433` (added in 2.26.48.10) | Yes, identical |
| `GetCompliance` | `25758882000383882` | Yes, identical |
| `GetCustomUrlsQuery` | `29596016440009136` (rotated in 2.27.2.2; was `24381430531538259`) | Yes, identical |
| `GetDcpProductsQuery` | `24562080436794785` | Yes, identical |
| `SetCompliance` | `25904531552477562` | Yes, identical |
| `WaAutofillAddPayCreditCard` | `29134839332774684` | No — main-app-only |
| `WaAutofillFetchPaymentData` | `30461937843393118` | No — main-app-only |
| `WaGetServerEncryptionKey` | `27456385417377565` | No — main-app-only |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | Yes, identical |

#### 2.3.2 Added in 2.26.36.1 (2 ops)

| Operation | doc_id | note | In Business app? |
|---|---|---|---|
| `WaAutofillBindCard` | `28179983854996363` | bind a payment card for autofill | No — main-app-only |
| `WaAutofillGetEncryptedPan` | `27992001657136028` | retrieve the encrypted PAN (card number) | No — main-app-only |

### 2.4 WAMO (`wamo`)

Source: `Querys/wamo/info.md` in the project's research archive.

#### 2.4.1 Operations (consumer 22 total; 21 here, 1 in §2.4.2) (21 ops)

| Operation | doc_id (consumer) | doc_id (Business) |
|---|---|---|
| `WamoAdvertisersYouSawQuery` | `29054741224209633` | same |
| `WamoAutoClearLpaConsentMutation` | `27157017957286380` | same |
| `WamoBloksGetLayoutQuery` | `35761428053502962` | same |
| `WamoCreateUserMutation` | `26643102025382056` | same |
| `WamoDYIJobCreateMutation` | `35432158949761169` | same |
| `WamoDYIJobDeleteMutation` | `35418212507825478` | same |
| `WamoDYIJobStatusQuery` | `26233222629644328` | same |
| `WamoDeleteUserMutation` | `26847597944871230` | same |
| `WamoFrxReportPromoMutation` | `28395941500007169` | same |
| `WamoHeartbeatMutation` | `26147852544878404` | same |
| `WamoHidePageMutation` | `26762670266664464` | same |
| `WamoHidePromoMutation` | `26672924455626300` | same |
| `WamoLeadGenFormQuery` | `30044006371879126` (rotated in 2.27.2.2; was `28621697057489457`) | same |
| `WamoLinkUserMutation` | `26986545907702584` | same |
| `WamoRecentPromoActivityQuery` | `26763213160017946` | same |
| `WamoReportPromoAppealV2Mutation` | `26867425009592691` | same |
| `WamoReportPromoFetchQuery` | `36309881008625497` | same |
| `WamoReportPromoMutation` | `26170110515981669` | same |
| `WamoStartViewerSessionV2Mutation` | `27513021238282069` | same |
| `WamoUnhidePageV2Mutation` | `26343585518664598` | same |
| `WamoUserBasicQuery` | `26217108451265493` | same |
| ~~`WamoUnhidePageMutation`~~ | ~~`26357347627241174`~~ | removed in `2.26.38.10` (last seen in the 2.26.37.6 snapshot) |

#### 2.4.2 Added in 2.26.36.1 (1 ops)

| Operation | doc_id | note | doc_id (Business) |
|---|---|---|---|
| `WamoLeadGenSubmitMutation` | `27590772603957866` | submit a lead-generation (ads) form | same |

### 2.5 WhatsApp Schema (`whatsapp`, distinct catalog)

Source: `Querys/whatsapp-schema/info.md` in the project's research archive.

#### 2.5.1 Operations table (57 ops)

| Operation | doc_id |
|---|---|
| `AddMEmuProfilePhotos` | `24668200096214475` |
| `CreateMEmuProfile` | `26069800429275529` |
| `CreateMEmuProfileFromProfilePic` | `36272020892442764` |
| `DCPCreatePurchaseQuoteMutation` | `28854016507552741` |
| `DCPCreatePurchasedOrderMutation` | `28937156755945230` |
| `DCPFulfillIAPTransactionsMutation` | `40622569324008836` (added in 2.26.45.10) |
| `DCPInternalSandboxCreateSessionMutation` | `28960861510250494` (added in 2.26.45.10) |
| `DCPProductInfoQuery` | `29170205049243008` |
| `DropInImagineGenerate` | `34481380128115807` |
| `FbMEmuPermissionQuery` | `26457099770583124` |
| `FetchMetaAiModes` | `40490992453882143` |
| `GenAIEditAnimateMutation` | `37687562200859415` |
| `GenAIEditBackdropSuggestions` | `6884142735042929` |
| `GenAIEditImageBackdropMutation` | `24768153272860375` |
| `GenAIEditSuggestions` | `27713400524973656` |
| `GenAIEditUploadAuthenticImageMutation` | `8289643261132632` |
| `GenAIImagineBulkSendMediaToChat` | `9621096711262311` |
| `GenAIImagineCanvasAPI` | `26120441040992058` |
| `GenAIImagineDownloadMediaQuery` | `28103192979379977` |
| `GenAIImagineEditMutation` | `28074278208869412` |
| `GenAIImagineGenerateFlashMutation` | `25517143427978589` |
| `GenAIImagineGenerateFromImageMutation` | `26234794616158746` |
| `GenAIImagineGenerateMutation` | `27953547864308176` |
| `GenAIImagineGenerateStreamingMutation` | `27670368139253438` |
| `GenAIImagineHasMEmuProfile` | `26855593650801626` |
| `GenAIImagineInspirationCanvasAPI` | `26630710513263727` |
| `GenAIImaginePromptSummarizationMutation` | `8356011394456431` |
| `GenAIImagineRegenerateMutation` | `25723954363936655` |
| `GenAIImagineRestyleSectionsQuery` | `28124419147260484` |
| `GenAIImagineSendMediaToChat` | `9040988989304072` |
| `GenAIImagineSuggestionsQuery` | `26477038211947362` |
| `GenAIImagineUpdateMEmuProfilePermission` | `24987386417587033` |
| `GenAIMEmuUpdateVoiceMutation` | `39653045987676303` |
| `GenAISocialEntityDetailsQuery` | `28956235387371759` |
| `GenAIVerifyMEmuPhotos` | `30310486848564932` |
| `GetMEmuStickerByID` | `8894972063896486` |
| `IACQueryProductInfo` | `9496763827093731` (added in 2.26.45.10) |
| `IACQuoteDisplay` | `29192923743740052` (rotated in 2.27.2.2; was `28658992247114414`) |
| `IACSandboxPlatformMode` | `29313764611541489` (added in 2.26.45.10) |
| `MAIUnifiedUserMutation` | `24664034623258598` |
| `MAIUnifiedUserQuery` | `28436545289351748` |
| `MAIUnifiedUserResetMutation` | `26233658572900960` |
| `MEmuPreviewPhotoMutation` | `7416457868478773` |
| `MEmuProfileQuery` | `25494748856799178` |
| `MEmuUpdateProfileQuery` | `8634007059959370` |
| `MetaAIFeedbackMutation` | `38624754017169007` |
| `MetaAIIntentCardNuxEligibilityResetMutation` | `7906012969525854` |
| `MetaAIIntentCardNuxImpresionMutation` | `29146653178312915` |
| `MetaAIIntentCardNuxImpresionQuery` | `7397847270321576` |
| `MetaAIModesQuery` | `36229266300053026` |
| `MetaAIRichPlaceDetailsQuery` | `28834733859552128` |
| `MetaAISideBySideSurveyResponseMutation` | `23972248465795461` |
| `MetaAIStopGenerationMutation` | `25449755391321783` |
| `MetaAiBizAgentVoiceAttachmentsQuery` | `32359943033604852` |
| `MetaAiCustomizationGenAiSetModeMutation` | `31825632867051634` |
| `SimpleEcho` | `8800911093353750` |
| `UpdateMEmuSelfie` | `26374541155506567` |

### 2.6 WhatsApp Client-Persist (hash-derived doc_id)

Source: `Querys/whatsapp-client-persist/info.md` in the project's research archive. Same asset as §2.5 (`whatsapp-android_client-persist.json`), listed with its `schema` field.

#### 2.6.1 Operations table (57) (57 ops)

| Operation | doc_id | schema |
|---|---|---|
| `AddMEmuProfilePhotos` | `24668200096214475` | `whatsapp` |
| `CreateMEmuProfile` | `26069800429275529` | `whatsapp` |
| `CreateMEmuProfileFromProfilePic` | `36272020892442764` | `whatsapp` |
| `DCPCreatePurchaseQuoteMutation` | `28854016507552741` | `whatsapp` |
| `DCPCreatePurchasedOrderMutation` | `28937156755945230` | `whatsapp` |
| `DCPFulfillIAPTransactionsMutation` | `40622569324008836` | `whatsapp` |
| `DCPInternalSandboxCreateSessionMutation` | `28960861510250494` | `whatsapp` |
| `DCPProductInfoQuery` | `29170205049243008` | `whatsapp` |
| `DropInImagineGenerate` | `34481380128115807` | `whatsapp` |
| `FbMEmuPermissionQuery` | `26457099770583124` | `whatsapp` |
| `FetchMetaAiModes` | `40490992453882143` | `whatsapp` |
| `GenAIEditAnimateMutation` | `37687562200859415` | `whatsapp` |
| `GenAIEditBackdropSuggestions` | `6884142735042929` | `whatsapp` |
| `GenAIEditImageBackdropMutation` | `24768153272860375` | `whatsapp` |
| `GenAIEditSuggestions` | `27713400524973656` | `whatsapp` |
| `GenAIEditUploadAuthenticImageMutation` | `8289643261132632` | `whatsapp` |
| `GenAIImagineBulkSendMediaToChat` | `9621096711262311` | `whatsapp` |
| `GenAIImagineCanvasAPI` | `26120441040992058` | `whatsapp` |
| `GenAIImagineDownloadMediaQuery` | `28103192979379977` | `whatsapp` |
| `GenAIImagineEditMutation` | `28074278208869412` | `whatsapp` |
| `GenAIImagineGenerateFlashMutation` | `25517143427978589` | `whatsapp` |
| `GenAIImagineGenerateFromImageMutation` | `26234794616158746` | `whatsapp` |
| `GenAIImagineGenerateMutation` | `27953547864308176` | `whatsapp` |
| `GenAIImagineGenerateStreamingMutation` | `27670368139253438` | `whatsapp` |
| `GenAIImagineHasMEmuProfile` | `26855593650801626` | `whatsapp` |
| `GenAIImagineInspirationCanvasAPI` | `26630710513263727` | `whatsapp` |
| `GenAIImaginePromptSummarizationMutation` | `8356011394456431` | `whatsapp` |
| `GenAIImagineRegenerateMutation` | `25723954363936655` | `whatsapp` |
| `GenAIImagineRestyleSectionsQuery` | `28124419147260484` | `whatsapp` |
| `GenAIImagineSendMediaToChat` | `9040988989304072` | `whatsapp` |
| `GenAIImagineSuggestionsQuery` | `26477038211947362` | `whatsapp` |
| `GenAIImagineUpdateMEmuProfilePermission` | `24987386417587033` | `whatsapp` |
| `GenAIMEmuUpdateVoiceMutation` | `39653045987676303` | `whatsapp` |
| `GenAISocialEntityDetailsQuery` | `28956235387371759` | `whatsapp` |
| `GenAIVerifyMEmuPhotos` | `30310486848564932` | `whatsapp` |
| `GetMEmuStickerByID` | `8894972063896486` | `whatsapp` |
| `IACQueryProductInfo` | `9496763827093731` | `whatsapp` |
| `IACQuoteDisplay` | `29192923743740052` | `whatsapp` |
| `IACSandboxPlatformMode` | `29313764611541489` | `whatsapp` |
| `MAIUnifiedUserMutation` | `24664034623258598` | `whatsapp` |
| `MAIUnifiedUserQuery` | `28436545289351748` | `whatsapp` |
| `MAIUnifiedUserResetMutation` | `26233658572900960` | `whatsapp` |
| `MEmuPreviewPhotoMutation` | `7416457868478773` | `whatsapp` |
| `MEmuProfileQuery` | `25494748856799178` | `whatsapp` |
| `MEmuUpdateProfileQuery` | `8634007059959370` | `whatsapp` |
| `MetaAIFeedbackMutation` | `38624754017169007` | `whatsapp` |
| `MetaAIIntentCardNuxEligibilityResetMutation` | `7906012969525854` | `whatsapp` |
| `MetaAIIntentCardNuxImpresionMutation` | `29146653178312915` | `whatsapp` |
| `MetaAIIntentCardNuxImpresionQuery` | `7397847270321576` | `whatsapp` |
| `MetaAIModesQuery` | `36229266300053026` | `whatsapp` |
| `MetaAIRichPlaceDetailsQuery` | `28834733859552128` | `whatsapp` |
| `MetaAISideBySideSurveyResponseMutation` | `23972248465795461` | `whatsapp` |
| `MetaAIStopGenerationMutation` | `25449755391321783` | `whatsapp` |
| `MetaAiBizAgentVoiceAttachmentsQuery` | `32359943033604852` | `whatsapp` |
| `MetaAiCustomizationGenAiSetModeMutation` | `31825632867051634` | `whatsapp` |
| `SimpleEcho` | `8800911093353750` | `whatsapp` |
| `UpdateMEmuSelfie` | `26374541155506567` | `whatsapp` |

#### 2.6.2 `_copied` Bloks operations (no `doc_id`) (3 ops)

| Operation | operation_name_hash | operation_text_hash | client_doc_id | schema |
|---|---|---|---|---|
| `BloksActionRootQuery` | `4038488658` | `1591024010731003908` | `40384886581591024010731003908` | `whatsapp` |
| `BloksAppRootQuery` | `520030679` | `13023915042404650010` | `52003067913023915042404650010` | `whatsapp` |
| `BloksComponentQuery` | `309508069` | `381593882182750906` | `309508069381593882182750906` | `whatsapp` |

---

## 3. Android vs. WA Web ID divergence

### 3.1 Android vs WA Web

A prior pass sourced Mex query IDs from **wa-spec** (a WA **Web** JS-bundle extraction). Cross-checking against the Android APK catalog (`mex/`) found the two platforms use **different operation names and different numeric IDs for the same feature** in most cases — only one operation (`NewsletterAdminMetadataQuery`, `26882701001369256`) matched exactly by name across both; it is still `26882701001369256` in the 2.27.2.2 mex asset. The WA Web side was not re-extracted in this refresh (`unknown` for any newer Web build). Treat any WA-Web-sourced query ID as **not confirmed for Android**, and vice versa; a client impersonating Android should use the IDs in §2.1 above, not Web-sourced ones.

### 3.2 Consumer vs Business app (2.27.2.2)

Compared key-by-key (`json.load`, set diff on `operation_name`, then `doc_id` on shared names) between the consumer assets (`Querys/*/research/2.27.2.2/`) and the Business APK assets (`found`, nothing `tested`).

| Catalog | consumer | Business | consumer-only | Business-only | shared with different `doc_id` |
|---|---|---|---|---|---|
| `mex` | 260 | 260 | 0 | 0 | 0 |
| `www` | 288 | 270 | 22 | 4 | 0 |
| `facebook-schema` | 17 | 241 | 6 | 230 | 0 |
| `wamo` | 22 | 22 | 0 | 0 | 0 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 0 |

- `mex`, `wamo`, `whatsapp-schema` (+ `_copied` and the `whatsapp-schema-persist-ids.json` signature file): the Business assets carry the same operation set and `doc_id`s as the consumer ones at 2.27.2.2.
- `www` consumer-only (22): `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`, `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.
- `www` Business-only (4): `BPAccessTokenAndSessionCookiesMutation` = `26685322887756790`, `CatkitTypeaheadProxy` = `25653452594332333`, `WACreateEnforcementAppeal` = `27464198649846560`, `WAGetEnforcementAppealStatus` = `26013291318313836`.
- `facebook-schema`: 230 Business-only operations; consumer ops absent from Business (6): `AcDcCreateDigitalCommerceNonse`, `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`. Shared operations carry identical `doc_id`s.
- Earlier builds showed per-app ID splits for shared names (research archive `info.md` history: `ImagineEditMutation`, `ImagineGenerateAnimateMutation`, `OrgMemberSearch` at 2.26.33.74; `GetPixBankList`, `WamoLeadGenFormQuery` at 2.26.38.10 vs Business 2.26.39.3; `DCPCreatePurchaseQuoteMutation` at 2.26.39.3). At 2.27.2.2 the shared-name `doc_id` set is identical in every catalog (0 differing, table above), so no per-app ID selection is needed for shared operations in this build; selection by app identity only matters for the operations that exist in one app only.
- Caveat: one Business build (2.27.2.2) vs one consumer build; whether other Business builds differ is `unknown`.

---

## 4. 2.26.49.6 -> 2.27.2.2 changes

Re-keyed by `operation_name` between `research/2.26.49.6/` and `research/2.27.2.2/` of each catalog (`found`). Matches the research archive's `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`.

### 4.1 Counts

| Catalog | 2.26.49.6 | 2.27.2.2 | added | removed | rotated |
|---|---|---|---|---|---|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 |

`whatsapp-client-persist` is the same asset as `whatsapp-schema` (row above); its `_copied` file (3 Bloks ops) is unchanged in operation names.

### 4.2 Added

Function readings come from the research archive's 2.27.2.2 caller traces (name/string search over the apktool tree) and are `inferred`; response shapes are `unknown`.

| Catalog | Operation | doc_id | Function (inferred) |
|---|---|---|---|
| `mex` | `BusinessHoldoutsExposeQuery` | `29899218756363389` | reports that a business account was exposed to a holdout experiment bucket (filed `other`) |
| `mex` | `BusinessHoldoutsQuery` | `29098585676507303` | fetches the holdout assignment for the business-integrity-signals feature (filed `other`) |
| `mex` | `GetAccountEmailStateQuery` | `40577184611896434` | reads account-email state for the settings "needs attention" badge (filed `account`) |
| `mex` | `GroupJoin` | `29530803659920714` | joins a community's linked subgroup (`MexJoinSubgroupApi`) (filed `group`) |
| `mex` | `GroupRevokeAddRequests` | `29070987819270580` | name suggests revoking pending add requests; caller not located (`unknown`) (filed `group`) |
| `mex` | `GroupUpdateParticipantProperty` | `40529848596662073` | sets a per-participant group property; one caller uses it to acknowledge a group (filed `group`) |
| `mex` | `QueryCommunityParticipants` | `30855910830677640` | lists participant JIDs of a community's linked groups (filed `community`) |
| `mex` | `RemoveGroupParticipants` | `31077259161862970` | removes members from a group or community (admin path) (filed `group`) |
| `www` | `AiStickerImagineCreateMutation` | `29246551025006770` | generate an AI sticker from a prompt (filed `ai-genai`) |
| `www` | `AiStickerImagineEditMutation` | `28485789394428525` | edit an existing sticker image (carries an `e2ee_attachment`) (filed `ai-genai`) |
| `www` | `AiStickersEntryEligibilityQuery` | `30042812505336437` | whether to show the AI Stickers entry point; variables `unknown` (filed `ai-genai`) |
| `www` | `CaravanContractQuery` | `29602180289415344` | fetch an https contract/terms link for a Caravan plan package (var `package_id`) (filed `payment`) |
| `www` | `CreateUpiBillCheckoutSession` | `29495333573459090` | create a hosted bill-payment checkout session (India UPI bill payments, `BillCheckoutGraphqlFlow`) (filed `payment`) |
| `www` | `GuestMetaConfigFetchMutation` | `29849076458110414` | likely the logged-out variant of the Meta config fetch (`WAMobileConfigFetcher`); pre-registration use `unknown` (filed `other`) |
| `www` | `HatchMuseInviteCodeGetMutation` | `28800490139628192` | fetch a Muse invite code (`HatchMuseInviteCodeFetcher`) (filed `other`) |
| `www` | `WaBrowserPrivacyJurisdictions` | `30117197341206131` | privacy jurisdictions list for the in-app browser; variables `unknown` (filed `other`) |
| `www` | `WassCreateGroupMuseMemberTicketMutation` | `29620145307624878` | obtain a member ticket for a group Muse bot (filed `ai-genai`) |
| `www` | `WassGetGroupMuseTrainingQuery` | `30687837567471875` | read whether a group Muse bot has training enabled (var `group_jid`) (filed `ai-genai`) |
| `www` | `WassSetGroupMuseTrainingMutation` | `29696597649956323` | toggle group Muse training; input names `unknown` (filed `ai-genai`) |

### 4.3 Removed

| Catalog | Operation | last `doc_id` (2.26.49.6) | note |
|---|---|---|---|
| `www` | `ImagineSpotlightMutation` | `24814269768178582` | absent from the shipped asset; why it went (rename, merge into another Imagine op, or server-side move) is `unknown` |

### 4.4 Rotated `doc_id`

| Catalog | Operation | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|
| `mex` | `CreateGroup` | `29552849597631736` | `29845454451756663` |
| `mex` | `ManagedAccountRevokeLinkingMutation` | `27435058196100677` | `30074286548926705` |
| `mex` | `SuggestedContactsV2` | `27975928708752469` | `29369474772663779` |
| `www` | `CaravanEligibilityQuery` | `28625249227170258` | `29736139362665349` |
| `www` | `CaravanPlanDetailsQuery` | `40411609621817676` | `29322657750739209` |
| `www` | `GetMetaAiReminders` | `28346439451700907` | `29408839642106428` |
| `www` | `GetSubscriptionsAndFeatureFlags` | `29660112830252293` | `40734078632873745` |
| `www` | `GetUpiRecoveryConfiguration` | `40357066317210847` | `29133187799715030` |
| `www` | `HatchSubscriptionCatalogGetMutation` | `29523179280646986` | `40764483286529243` |
| `www` | `ImagineCanvasContentQuery` | `29219080834448338` | `30071873682400348` |
| `www` | `McsListFiles` | `28931289856456672` | `29422456824085064` |
| `www` | `OrgGet` | `27050759911288116` | `30272810935741150` |
| `www` | `OrgList` | `29345578898425062` | `29042472852120035` |
| `www` | `RegisterAllAccounts` | `29659751013629239` | `29771348539183337` |
| `wamo` | `WamoLeadGenFormQuery` | `28621697057489457` | `30044006371879126` |
| `facebook-schema` | `GetCustomUrlsQuery` | `24381430531538259` | `29596016440009136` |
| `whatsapp-schema` | `IACQuoteDisplay` | `28658992247114414` | `29192923743740052` |

17 rotations in total; `whatsapp-schema` rotation (`IACQuoteDisplay`) is mirrored byte-identically in the `www/research/2.27.2.2/` copy of `whatsapp-schema-persist-ids.json`.

### 4.5 Grouping by name (inferred)

- Group/community Mex: `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` added; `CreateGroup` rotated.
- AI: `AiSticker*` (3) and `Wass*GroupMuse*` (3) added; `ImagineSpotlightMutation` removed.
- Payments: `CaravanContractQuery`, `CreateUpiBillCheckoutSession` added; `CaravanEligibilityQuery`, `CaravanPlanDetailsQuery`, `GetUpiRecoveryConfiguration` rotated.
- Not re-verified for this build: `flatbuffer-strings.md` companions (still pinned to 2.26.34.4 in the research archive) and the per-op `guides/` pages.

---

## 5. Mex per-operation detail (260 ops)

Per `mex` operation: kind, inferred function and request variables. `doc_id`s are in §2.1. Same rows for all systems are in §6.

| Field | Tier | Source |
|---|---|---|
| Kind | `inferred` | research archive `Querys/mex/guides/*.md` `type` (derived from the operation name; guides pinned to 2.26.41.6); name pattern (`Mutation`/`Query`) where no guide entry exists; empty = `unknown` |
| Function | `inferred` | 12 ops: reading of a `found` caller (research archive `Querys/mex/info.md` caller traces, 2.26.49.6 / 2.27.2.2); all others: label derived from the name only (`Reads:`/`Writes:`), no code evidence; empty = `unknown` |
| Variables | `found` | `name:type` (type as recovered, usually `str`) from the APK call site in build 2.26.37.6 (research archive `graphql-op-variables-2.26.37.6.json`; obfuscated caller classes rotate per build and are only in the downloads); 153/260 ops have a call site, the rest are `unknown` (an op may still send `{}`); nothing was `tested` on a live server, response shapes are `unknown` |

| Operation | Kind | Function (inferred) | Variables |
|---|---|---|---|
| `AccountLoginMutation` | Mutation | Writes: Account Login | `phone_number:str` |
| `AccountLogoutMutation` | Mutation | Writes: Account Logout | `enabled_biometric:str`, `phone_number:str` |
| `AddParticipantsToGroupV2` | Mutation | Writes: Add Participants To Group V2 | `mode:str`, `user_lid:str`, `username:str`, `group_id:str`, `participants:str`, `add_participants_metadata:str`, `input:str` |
| `AddParticipantsToGroupsV3` | Mutation | Writes: Add Participants To Groups V3 | `mode:str`, `group_ids:str`, `participants:str`, `tctoken:str`, `privacy_token:str`, `add_participants_metadata:str` |
| `AddParticipantsToInteropGroup` | Mutation | Writes: Add Participants To Interop Group | `gid:str`, `participants:str`, `jid:str`, `input:str` |
| `AddTrustedDeviceMutation` | Mutation | Writes: Add Trusted Device | `device_id:str`, `device_name:str`, `input:str` |
| `AgeCollection` | Query | Reads: Age Collection | `input:str` |
| `AllowNonAdminGroupCreation` | Query | Reads: Allow Non Admin Group Creation | `allow_non_admin_sub_group_creation:bool` |
| `BizIntegrityQuery` | Query | Reads: Biz Integrity | `unknown` |
| `BusinessHoldoutsExposeQuery` | Query | Reports that a business account was exposed to a holdout experiment bucket. | `unknown` |
| `BusinessHoldoutsQuery` | Query | Fetches the holdout assignment for the business-integrity-signals feature, versioned by client version and epoch. | `unknown` |
| `CheckPasswordMutation` | Mutation | Writes: Check Password | `unknown` |
| `ContactDiscoveryQuery` | Query | Reads: Contact Discovery | `unknown` |
| `ContactIntegrityQuery` | Query | Reads: Contact Integrity | `unknown` |
| `ContactsBackupKeysQuery` | Query | Reads: Contacts Backup Keys | `unknown` |
| `ContactsBackupMutation` | Mutation | Writes: Contacts Backup | `contacts_backup_enabled:str`, `input:str` |
| `ContactsBackupQuery` | Query | Reads: Contacts Backup | `unknown` |
| `ContactsDeltaSyncMutation` | Mutation | Writes: Contacts Delta Sync | `lid:str`, `modifier:str`, `normalized_phone:str`, `context:str`, `primary_contacts_add:str`, `primary_contacts_remove:str`, `side_contacts_add:str`, `input:str` |
| `ContactsUploadMutation` | Mutation | Writes: Contacts Upload | `client_key:str`, `interop_key:str`, `lid_key:str`, `pn_key:str`, `metadata_containers:str`, `input:str` |
| `CreateEnforcementAppeal` | Mutation | Writes: Create Enforcement Appeal | `appeal_reason:str`, `enforcement_id:str`, `entity_id:str`, `additional_appeal_reason:str`, `locale:str` |
| `CreateGroup` | Mutation | Writes: Create Group | `participants:str`, `subject:str`, `expiration_time_in_sec:int`, `trigger:str`, `member_add_mode:str`, `member_link_mode:str`, `member_share_group_history_mode:str`, `username:str`, `user_lid:str` |
| `CreateInviteCode` | Mutation | Writes: Create Invite Code | `entry_point:str`, `receiver:str`, `create_guest_lid:str`, `create_pending_invite_thread_lid:str`, `is_bundle_invite:str`, `is_pending_message:str`, `proposed_invite_code:str`, `receiver_contact_point_type:str`, `server_send_sms:str`, `call_media:str`, `invite_info:str` |
| `DeletePasswordMutation` | Mutation | Writes: Delete Password | `unknown` |
| `DeleteTrustedDeviceMutation` | Mutation | Writes: Delete Trusted Device | `device_id:str`, `input:str` |
| `EntListBackupContainers` | Query | Reads: Ent List Backup Containers | `unused:str` |
| `EntListBackupFiles` | Query | Reads: Ent List Backup Files | `container_id:str`, `filters:str`, `page_size:str`, `page_token:str`, `sort_direction:str`, `sort_field:str` |
| `EscpsMigration` | Query | Reads: Escps Migration | `fbid:str`, `nonce:str`, `tag:str`, `version:str`, `algorithm:str`, `encrypted_metadata:str`, `user_info:str`, `timestamp_sec:str`, `request_context:str` |
| `FetchBotPKICRL` | Query | Reads: Fetch Bot PKICRL | `crl_name:str` |
| `FetchNewsletterRankingFeatures` | Query | Reads: Fetch Newsletter Ranking Features | `unknown` |
| `FetchReachoutTimelockQuery` | Query | Reads: Fetch Reachout Timelock | `draft_reminder_draft_id:str` |
| `FetchUserNoticesByID` | Query | Reads: Fetch User Notices By ID | `notice_ids:str`, `dependent_id:str` |
| `FetchUserPictureInfo` | Query | Reads: Fetch User Picture Info | `unknown` |
| `FmxStartChatContextIntegrityQuery` | Query | Reads: Fmx Start Chat Context Integrity | `unknown` |
| `GenerateLinkingDataBundle` | Mutation | Writes: Generate Linking Data Bundle | `version:str`, `timestamp:str`, `access_token:str`, `client_pub_key:str`, `client_pub_key_type:str`, `linking_authblob:str` |
| `GetAccountEmailStateQuery` | Query | Reads the account-email state to decide whether the settings badge should show "needs attention". | `unknown` |
| `GetAccountEmailsOptInQuery` | Query | `unknown` | `unknown` |
| `GetAgeExperience` | Query | Reads: Get Age Experience | `unused:str`, `input:str` |
| `GetAutoConfConfidenceChallenge` | Query | Reads: Get Auto Conf Confidence Challenge | `autoconf_cf_last_ping:str` |
| `GetCacheableUnlinkedDataBundle` | Query | Reads: Get Cacheable Unlinked Data Bundle | `timestamp_sec:str`, `request_context:str`, `wa_name:str`, `wa_rpc_session_id:str` |
| `GetDsbInfo` | Query | Reads: Get Dsb Info | `entity_id:str`, `input:str` |
| `GetDynamicRegistrationUpsells` | Query | Reads: Get Dynamic Registration Upsells | `unknown` |
| `GetInviteInfo` | Query | Reads: Get Invite Info | `code:str` |
| `GetPreRegGroupAddRequestsQuery` | Query | Reads: Get Pre Reg Group Add Requests | `unknown` |
| `GetPreRegGroupSetupQuery` | Query | `unknown` | `unknown` |
| `GetPrivacyContactListQuery` | Query | Reads: Get Privacy Contact List | `category:str`, `dhash:str`, `privacy_contact_list_type:str`, `input:str` |
| `GetPrivacySettingsQuery` | Query | Reads: Get Privacy Settings | `privacy_features:str` |
| `GetRegMethodsInfoQuery` | Query | `unknown` | `unknown` |
| `GetRegistrationUpsells` | Query | Reads: Get Registration Upsells | `unknown` |
| `GetTextStatusList` | Query | Reads: Get Text Status List | `jid:str`, `last_update_time:str`, `input:str` |
| `GetTrustedDevicesQuery` | Query | Reads: Get Trusted Devices | `device_id:str`, `input:str` |
| `GetTwofaQuery` | Query | Reads: Get Twofa | `device_id:str`, `input:str` |
| `GetUNKUAgeCollectionInfoQuery` | Query | Reads: Get UNKU Age Collection Info | `unknown` |
| `GetUnlinkedDataBundle` | Query | Reads: Get Unlinked Data Bundle | `timestamp_sec:str`, `bundle_type:str`, `request_context:str`, `src_acct_type:str`, `wa_name:str`, `wa_rpc_session_id:str`, `rpc_1_fields:str`, `rpc_2_fields:str` |
| `GetUnpauseWithoutFoaNonce` | `unknown` | `unknown` | `unknown` |
| `GetWaMeLinkQuery` | Query | Reads: Get Wa Me Link | `wa_me_code:str`, `input:str` |
| `GetWaOldResponse` | Query | Reads: Get Wa Old Response | `unknown` |
| `GroupIntegritySignalsQuery` | Query | `unknown` | `unknown` |
| `GroupJoin` | `unknown` | Joins a community's linked subgroup; the response carries `XWA2ParticipantSuccess` / `XWA2ParticipantError`. | `unknown` |
| `GroupMembershipRequestUpdate` | `unknown` | `unknown` | `unknown` |
| `GroupRevokeAddRequests` | `unknown` | Name suggests revoking pending add requests (the legacy `w:g2` path in `X/0bn` also has an `add_request` + `revoke` pair); caller `unknown`. | `unknown` |
| `GroupUpdateParticipantProperty` | `unknown` | Sets a per-participant property on a group; this caller uses it to acknowledge a group (e.g. an added-to-group notice). | `unknown` |
| `GroupsCreateInteropGroup` | Mutation | Writes: Groups Create Interop Group | `unknown` |
| `GroupsStoreAndSendInvitesSMSMutation` | Mutation | Writes: Groups Store And Send Invites SMS | `server_sent_sms:bool`, `participants:str`, `entry_point:str`, `is_bundle_invite:str`, `participant:str`, `group_jid:str` |
| `GroupsStoreInvitesSMSMutation` | Mutation | Writes: Groups Store Invites SMS | `partcipants:str`, `group_jid:str` |
| `HasBusinessIntent` | Query | Reads: Has Business Intent | `input:str` |
| `HasPasswordQuery` | Query | Reads: Has Password | `unknown` |
| `IntegrityFeaturesContextQuery` | Query | Reads: Integrity Features Context | `dhash:str`, `use_case:str`, `integrity_signals:str` |
| `InteropPrivacySettingWithContactListUpdate` | Query | Reads: Interop Privacy Setting With Contact List Update | `contact_list_type:str`, `contacts:str`, `dhash:str`, `feature:str`, `setting:str` |
| `InteropPrivacySettingsQuery` | Query | Reads: Interop Privacy Settings | `feature:str`, `dhash:str`, `interop_privacy_settings_query_input:str`, `input:str` |
| `InteropPrivacySettingsUpdate` | Mutation | Writes: Interop Privacy Settings Update | `feature:str`, `setting:str`, `input:str` |
| `IplsClientHandshakeInitRequest` | Mutation | Writes: Ipls Client Handshake Init Request | `session_id:str`, `request_type:str`, `api_version:str` |
| `IplsClientHelloPayload` | Query | Reads: Ipls Client Hello Payload | `native_contacts:str`, `client_hello_payload:str`, `api_version:str` |
| `IplsLidVaultClientHello` | `unknown` | `unknown` | `unknown` |
| `IplsLidVaultHandshakeInit` | `unknown` | `unknown` | `unknown` |
| `IplsdClientHelloV2` | Query | Reads: Iplsd Client Hello V2 | `client_hello_payload:str`, `namespace:str`, `api_version:str` |
| `IplsdClientInitV2` | Query | Reads: Iplsd Client Init V2 | `namespace:str`, `session_id:str`, `request_type:str`, `api_version:str` |
| `JoinMembershipForm` | `unknown` | `unknown` | `unknown` |
| `LeaveInteropGroup` | Query | Reads: Leave Interop Group | `unknown` |
| `LinkedProfilesRemove` | Mutation | Writes: Linked Profiles Remove | `unknown` |
| `LinkedProfilesSet` | Mutation | Writes: Linked Profiles Set | `profiles:str`, `algorithm:str`, `nonce:str`, `tag:str`, `version:str`, `encrypted_metadata:str`, `fbid:str`, `user_info:str` |
| `LinkedProfilesUpdate` | Mutation | Writes: Linked Profiles Update | `unknown` |
| `LogEventInviteCreate` | Mutation | Writes: Log Event Invite Create | `receiver_pns:str`, `wa_event_id:str`, `entry_point:str`, `event_invite_code:str` |
| `LogServerSentInviteIntent` | Query | Reads: Log Server Sent Invite Intent | `entry_point:str`, `receiver:str`, `create_guest_lid:str`, `create_pending_invite_thread_lid:str`, `is_bundle_invite:str`, `is_pending_message:str`, `proposed_invite_code:str`, `receiver_contact_point_type:str`, `server_send_sms:str`, `input:str` |
| `ManagedAccountAcceptLinkingMutation` | Mutation | Writes: Managed Account Accept Linking | `linking_token:str`, `pairing_material:str`, `sponsor_pin:str`, `hashed_pin:str` |
| `ManagedAccountAcknowledgeTransitionMutation` | Mutation | `unknown` | `unknown` |
| `ManagedAccountCompleteLinkingMutation` | Mutation | Writes: Managed Account Complete Linking | `sponsor_jid:str`, `hashed_pin:str`, `sponsor_pin:str` |
| `ManagedAccountGetSponsorAgeVerificationInfoQuery` | Query | Reads: Managed Account Get Sponsor Age Verification Info | `unknown` |
| `ManagedAccountGraduationLinkingQuery` | Query | `unknown` | `unknown` |
| `ManagedAccountGraduationSetAgeExperienceMutation` | Mutation | `unknown` | `unknown` |
| `ManagedAccountInitiateLinkingQuery` | Query | Reads: Managed Account Initiate Linking | `dummy:str`, `input:str` |
| `ManagedAccountQuery` | Query | Reads: Managed Account | `unused:str` |
| `ManagedAccountRevokeLinkingMutation` | Mutation | Writes: Managed Account Revoke Linking | `jid:str`, `revoked_connections:str`, `input:str` |
| `ManagedAccountSyncActivities` | Query | Reads: Managed Account Sync Activities | `activities:str` |
| `ManagedAccountUpdatePinMutation` | Mutation | Writes: Managed Account Update Pin | `unknown` |
| `ManagedAccountValidateLinkingQuery` | Query | Reads: Managed Account Validate Linking | `linking_token:str`, `pairing_material:str` |
| `MessageCappingOteRequestMutation` | Mutation | Writes: Message Capping Ote Request | `message_capping_ote_response:str`, `capping_status:str`, `ote_status:str`, `mv_status:str`, `status:str`, `xwa2_message_capping_ote_request:str`, `subscription_status:str` |
| `MigrateBlocklistLid` | Mutation | Writes: Migrate Blocklist Lid | `display_name:str`, `guest_name:str`, `pn_jid:str`, `unknown_identifier:str`, `username:str`, `dhash:str`, `blocklist:str`, `dirty_ack:bool`, `identifier:str`, `jid:str` |
| `MobileConfigConsistencyLoggingQuery` | Query | Reads: Mobile Config Consistency Logging | `unknown` |
| `MobileConfigFetchQuery` | Query | Reads: Mobile Config Fetch | `unknown` |
| `MultiAccountRevokeAccount` | Mutation | Writes: Multi Account Revoke Account | `unknown` |
| `NewsletterAcceptAdminInvite` | Mutation | Writes: Newsletter Accept Admin Invite | `fetch_followers_count:str`, `jid:str`, `country_codes:str`, `newsletter_id:str`, `limit:str`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_name:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `capability:str`, `exposures:str`, `metrics:str` |
| `NewsletterAdminDemote` | Query | Reads: Newsletter Admin Demote | `fetch_followers_count:str`, `jid:str`, `country_codes:str`, `newsletter_id:str`, `limit:str`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_name:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `capability:str`, `exposures:str`, `metrics:str` |
| `NewsletterAdminInvite` | Query | Reads: Newsletter Admin Invite | `unknown` |
| `NewsletterAdminInviteRevoke` | Mutation | Writes: Newsletter Admin Invite Revoke | `unknown` |
| `NewsletterAdminMetadataQuery` | Query | Reads: Newsletter Admin Metadata | `unknown` |
| `NewsletterAdminProfileUpdate` | Mutation | Writes: Newsletter Admin Profile Update | `picture:str`, `admin_profile:str` |
| `NewsletterAdminProfilesQuery` | Query | Reads: Newsletter Admin Profiles | `newsletter_id:str`, `admin_profile_ids:str` |
| `NewsletterBlockUser` | Query | Reads: Newsletter Block User | `unknown` |
| `NewsletterChangeOwner` | Query | Reads: Newsletter Change Owner | `unknown` |
| `NewsletterChangeWamoSub` | Query | Reads: Newsletter Change Wamo Sub | `unknown` |
| `NewsletterCounterDecrement` | `unknown` | `unknown` | `unknown` |
| `NewsletterCounterIncrement` | `unknown` | `unknown` | `unknown` |
| `NewsletterCreate` | Mutation | Writes: Newsletter Create | `fetch_viewer_metadata:str`, `fetch_image:str`, `fetch_preview:str`, `fetch_state:str`, `fetch_followers_count:str`, `description:str`, `picture:str`, `fetch_name:str`, `fetch_verification:str`, `newsletter_input:str` |
| `NewsletterCreateReportAppeal` | Mutation | Writes: Newsletter Create Report Appeal | `report_id:str`, `reason:str` |
| `NewsletterCreateVerified` | Mutation | Writes: Newsletter Create Verified | `fetch_followers_count:str`, `fetch_name:str`, `fetch_verification:str`, `description:str`, `picture:str`, `metadata:str`, `newsletter_input:str` |
| `NewsletterDelete` | Mutation | Writes: Newsletter Delete | `newsletter_id:str` |
| `NewsletterDirectoryCategoryPreview` | Query | Reads: Newsletter Directory Category Preview | `fetch_state:bool`, `fetch_creation_time:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:bool` |
| `NewsletterDirectoryList` | Query | Reads: Newsletter Directory List | `categories:str`, `country_codes:str`, `fetch_state:bool`, `fetch_creation_time:bool`, `fetch_refresh_after_interval:bool`, `fetch_pinned_messages:bool`, `filters:str`, `limit:str`, `start_cursor:str`, `use_personalization:str`, `view:str`, `session_fields:str`, `input:str` |
| `NewsletterDirectorySearch` | Query | Reads: Newsletter Directory Search | `search_text:str`, `categories:str`, `limit:int`, `start_cursor:str`, `fetch_state:bool`, `fetch_creation_time:str`, `fetch_refresh_after_interval:bool`, `fetch_pinned_messages:bool`, `session_fields:str` |
| `NewsletterDisableWamoSub` | Mutation | Writes: Newsletter Disable Wamo Sub | `unknown` |
| `NewsletterEnableWamoSub` | Mutation | Writes: Newsletter Enable Wamo Sub | `unknown` |
| `NewsletterEnforcementAlertStates` | Query | Reads: Newsletter Enforcement Alert States | `unknown` |
| `NewsletterEnforcements` | Query | Reads: Newsletter Enforcements | `channel_id:str`, `locale:str` |
| `NewsletterFollowers` | Query | Reads: Newsletter Followers | `newsletter_id:str`, `count:str` |
| `NewsletterFollowing` | Query | Reads: Newsletter Following | `fetch_name:str`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_verification:str`, `fetch_followers_count:str` |
| `NewsletterHide` | Query | Reads: Newsletter Hide | `unknown` |
| `NewsletterInsights` | Query | Reads: Newsletter Insights | `fetch_followers_count:str`, `fetch_name:str`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `fetch_state:str`, `capability:str`, `exposures:str`, `limit:str`, `metrics:str` |
| `NewsletterJoin` | Query | Reads: Newsletter Join | `entry_point:str`, `record:str`, `recipient_account_id:str`, `sessions:str`, `jid:str`, `fetch_and_validate_vname:str`, `call_offer:str`, `request_bottom_sheet_fragment:str` |
| `NewsletterLabelAiContent` | Query | Reads: Newsletter Label Ai Content | `server_id:str`, `message_type:str` |
| `NewsletterLabelPaidPartnership` | Query | Reads: Newsletter Label Paid Partnership | `server_id:str`, `message_type:str` |
| `NewsletterLeave` | Query | Reads: Newsletter Leave | `entry_point:str`, `record:str`, `recipient_account_id:str`, `sessions:str`, `jid:str`, `fetch_and_validate_vname:str`, `call_offer:str`, `request_bottom_sheet_fragment:str` |
| `NewsletterLinkPreviewCheck` | Mutation | Writes: Newsletter Link Preview Check | `url_domains:str` |
| `NewsletterLogExposures` | Query | Reads: Newsletter Log Exposures | `fetch_viewer_metadata:bool`, `capability:str`, `exposures:str`, `newsletter_id:str` |
| `NewsletterMetadata` | Query | Reads: Newsletter Metadata | `fetch_viewer_metadata:bool` |
| `NewsletterMetadataUpdate` | Mutation | Writes: Newsletter Metadata Update | `fetch_viewer_metadata:str`, `fetch_image:bool`, `fetch_preview:bool`, `fetch_state:bool`, `fetch_name:bool`, `newsletter_id:str`, `description:str`, `picture:str`, `admin_profiles_enabled:str`, `reaction_codes:str`, `settings:str`, `fetch_verification:str`, `fetch_followers_count:str`, `updates:str` |
| `NewsletterPinMessages` | Mutation | Writes: Newsletter Pin Messages | `message_ids:str` |
| `NewsletterPollVoterList` | Query | Reads: Newsletter Poll Voter List | `jid:str`, `vote_hash:str`, `limit:str` |
| `NewsletterQuestionResponseStateUpdate` | Mutation | Writes: Newsletter Question Response State Update | `state:str` |
| `NewsletterReactionSendersList` | Query | Reads: Newsletter Reaction Senders List | `server_id:str` |
| `NewsletterRecommended` | Query | Reads: Newsletter Recommended | `fetch_refresh_after_interval:str` |
| `NewsletterSimilar` | Query | Reads: Newsletter Similar | `country_codes:str`, `newsletter_id:str`, `limit:int`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_followers_count:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str` |
| `NewsletterUnhide` | Query | Reads: Newsletter Unhide | `unknown` |
| `NewsletterUnpinMessages` | Query | Reads: Newsletter Unpin Messages | `message_ids:str` |
| `NewsletterUpdateUserSetting` | Mutation | Writes: Newsletter Update User Setting | `pref_contact_picker_tooltip_shown_count:str`, `newsletter_id:str` |
| `NewsletterUpdateVerification` | Mutation | Writes: Newsletter Update Verification | `fetch_followers_count:bool`, `jid:str`, `fetch_name:str`, `fetch_verification:str`, `description:str`, `picture:str`, `updated_verification:str`, `updated_metadata:str`, `update_verification_input:str` |
| `NewsletterUserReports` | Query | Reads: Newsletter User Reports | `locale:str` |
| `NewslettersAdminCapabilitiesQuery` | Query | Reads: Newsletters Admin Capabilities | `unknown` |
| `NotifyPushName` | Query | Reads: Notify Push Name | `participants:str`, `group_jid:str` |
| `OhaiKeyConfigQuery` | Query | Reads: Ohai Key Config | `unknown` |
| `OrgSendEmailCode` | Mutation | Writes: sendet einen Email-OTP-Code für die Org-Join-E-Mail-Verifizierung. | `unknown` |
| `OrgVerifyEmailCode` | Mutation | Writes: verifiziert den per `OrgSendEmailCode` versandten OTP-Code. | `unknown` |
| `PasskeyDeleteMutation` | Mutation | Writes: Passkey Delete | `credential_ids:str` |
| `PasskeyExistResponseQuery` | Query | Reads: Passkey Exist Response | `unknown` |
| `PasskeyListExistResponseQuery` | Query | Reads: Passkey List Exist Response | `unknown` |
| `PasskeyRequestChallengeMutation` | Mutation | Writes: Passkey Request Challenge | `unknown` |
| `PasskeyVerifyChallengeMutation` | Mutation | Writes: Passkey Verify Challenge | `unknown` |
| `PathfinderUnsamplingConfigQuery` | Query | Reads: Pathfinder Unsampling Config | `unknown` |
| `PaymentsIsAccountRecoverable` | Query | Reads: Payments Is Account Recoverable | `unknown` |
| `PaymentsPasskeyAuthChallengeMutation` | Mutation | Writes: Payments Passkey Auth Challenge | `unknown` |
| `PaymentsPasskeyCleanupMutation` | Mutation | Writes: Payments Passkey Cleanup | `unknown` |
| `PaymentsPasskeyEnrollChallengeMutation` | Mutation | Writes: Payments Passkey Enroll Challenge | `unknown` |
| `PaymentsPasskeyEnrollVerifyMutation` | Mutation | Writes: Payments Passkey Enroll Verify | `public_key_credential:str` |
| `PaymentsPasskeyHasCredential` | Query | Reads: Payments Passkey Has Credential | `unknown` |
| `PaymentsPasskeyRegisterFinishMutation` | Mutation | Writes: Payments Passkey Register Finish | `public_key_credential:str` |
| `PaymentsPasskeyToggleChallengeMutation` | Mutation | Writes: Payments Passkey Toggle Challenge | `unknown` |
| `PaymentsPasskeyToggleCleanupMutation` | Mutation | Writes: Payments Passkey Toggle Cleanup | `unknown` |
| `PaymentsPasskeyToggleOffMutation` | Mutation | Writes: Payments Passkey Toggle Off | `credential:str` |
| `PaymentsPasskeyToggleOnMutation` | Mutation | Writes: Payments Passkey Toggle On | `unknown` |
| `PnSharingPhoneNumberFetch` | Query | Reads: Pn Sharing Phone Number Fetch | `unknown` |
| `PrimaryContactsFullSyncMutation` | Mutation | Writes: Primary Contacts Full Sync | `last:bool`, `page_index:int`, `session_id:str`, `context:str`, `primary_contacts:str`, `cursor:str`, `input:str` |
| `ProfilePictureMutation` | Mutation | Writes: Profile Picture | `picture_binary:str`, `profile_picture_set_input:str` |
| `QRCodeScan` | Query | Reads: QR Code Scan | `code:str` |
| `QueryBatchGetGroups` | Query | Reads: Batch Get Groups | `group_jid:str`, `query_context:str`, `groups:str`, `request_context:str` |
| `QueryCommunityParticipantCount` | Query | Reads: Community Participant Count | `unknown` |
| `QueryCommunityParticipants` | Query | Lists participant JIDs of a community's linked groups. | `unknown` |
| `QueryGroupInfo` | Query | Reads: Group Info | `group_jid:str`, `query_context:str`, `input:str` |
| `QueryGroupInfoByCode` | Query | Reads: Group Info By Code | `invite_code:str`, `query_context:str`, `get:str`, `input:str` |
| `QueryGroupRootKey` | Query | `unknown` | `unknown` |
| `QueryInteropGroupInfo` | Query | Reads: Interop Group Info | `gid:str`, `group_input:str` |
| `QueryInviteLink` | Query | Reads: Invite Link | `group_id:str`, `query_context:str`, `group_input:str` |
| `QueryLinkedGroupInfo` | Query | Reads: Linked Group Info | `group_jid:str`, `sub_group_jid_hint:str`, `query_context:str`, `input:str` |
| `QueryMembershipApprovalRequests` | Query | `unknown` | `unknown` |
| `QueryMembershipForm` | Query | `unknown` | `unknown` |
| `QueryMembershipFormRequests` | Query | `unknown` | `unknown` |
| `QueryOnlineStatusFromPDP` | Query | Reads: Online Status From PDP | `tc_token:str`, `online_status_input:str`, `jid:str` |
| `QueryOnlineStatusLastSeenFromPDP` | Query | Reads: Online Status Last Seen From PDP | `tc_token:str`, `online_or_last_status_input:str`, `last_active_filter:str`, `jid:str`, `input:str` |
| `QueryParticipatingGroups` | Query | Reads: Participating Groups | `input:str` |
| `QuerySubgroupParticipantCount` | Query | Reads: Subgroup Participant Count | `unknown` |
| `QuerySubgroups` | Query | Reads: Subgroups | `group_input:str` |
| `QuerySuggestedGroups` | Query | Reads: Suggested Groups | `group_input:str` |
| `RegAccountTransferVerifyTokenMutation` | Mutation | Writes: Reg Account Transfer Verify Token | `token:str`, `input:str` |
| `RegistrationDynamicUpsellShown` | Query | Reads: Registration Dynamic Upsell Shown | `input:str` |
| `RegistrationPasskeyClear` | Query | Reads: Registration Passkey Clear | `unknown` |
| `RegistrationPasskeyDisableMutation` | Mutation | Writes: Registration Passkey Disable | `unknown` |
| `RegistrationPasskeyEnableMutation` | Mutation | Writes: Registration Passkey Enable | `credential:str` |
| `RegistrationPasskeyFinishRegisterMutation` | Mutation | Writes: Registration Passkey Finish Register | `credential:str`, `key_attestation:str` |
| `RegistrationPasskeyStartRegisterMutation` | Mutation | Writes: Registration Passkey Start Register | `xwa2_passkey_start_register:str` |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | Mutation | Writes: Registration Passkey Update Client Encryption Status | `credential:str`, `status:str` |
| `RegistrationUpsellShown` | Query | Reads: Registration Upsell Shown | `unknown` |
| `ReminderCreate` | Mutation | Writes: Reminder Create | `timestamp_s:str` |
| `ReminderDelete` | Mutation | Writes: Reminder Delete | `reminder_id:str` |
| `RemoveAccountReachoutTimelock` | Mutation | Writes: Remove Account Reachout Timelock | `unknown` |
| `RemoveGroupParticipants` | `unknown` | Removes members from a group or community (admin remove path). | `unknown` |
| `ReportSimStatus` | Query | Reads: Report Sim Status | `sim_status:str`, `action:str`, `xwa2_report_sim_status:str` |
| `RequestPeerLogsUploadForBugMutation` | Mutation | Writes: Request Peer Logs Upload For Bug | `bug_id:str`, `participant_ids:str`, `reporter_id:str`, `up_to_timestamp_secs:int` |
| `SelfContactsQuery` | Query | Reads: Self Contacts | `include_lid_info:bool`, `include_encrypted_metadata_v2:bool`, `include_interop_contacts:bool`, `cursor:str`, `context:str`, `telemetry:str`, `batch_size:str`, `xwa2_fetch_wa_users:str` |
| `SendPreRegGroupInvitesMutation` | Mutation | `unknown` | `unknown` |
| `SetAccountEmailsOptInMutation` | Mutation | `unknown` | `unknown` |
| `SetAgeExperienceMutation` | Mutation | Writes: Set Age Experience | `age_experience:str`, `input:str` |
| `SetGroupProperty` | Mutation | Writes: Set Group Property | `member_share_group_history_mode:str`, `input:str`, `member_add_mode:str`, `membership_approval_mode_enabled:bool`, `member_link_mode:str`, `group_id:str`, `subject:str`, `limit_sharing_enabled:str`, `limit_sharing_trigger:str`, `limit_sharing:str`, `description:str`, `previous_id:str` |
| `SetGroupResetInviteLink` | Mutation | Writes: Set Group Reset Invite Link | `group_id:str`, `query_context:str`, `group_input:str`, `group_jid:str`, `max_use:str`, `seconds_for_expiry:str` |
| `SetPasswordMutation` | Mutation | Writes: Set Password | `unknown` |
| `SetPrivacySettingMutation` | Mutation | Writes: Set Privacy Setting | `feature:str`, `setting:str` |
| `SetTwofaMutation` | Mutation | Writes: Set Twofa | `twofa_enabled:str`, `device_id:str`, `input:str` |
| `SetWamoUserIdVersion` | Mutation | Writes: Set Wamo User Id Version | `version:str` |
| `SideContactsFullSyncMutation` | Mutation | Writes: Side Contacts Full Sync | `last:bool`, `page_index:int`, `session_id:str`, `context:str`, `side_contacts:str`, `cursor:str`, `input:str` |
| `StartChatContextIntegrityQuery` | Query | Reads: Start Chat Context Integrity | `xwa2_fetch_wa_users:str`, `is_sender_suspicious:int`, `is_sender_new_account:int`, `jid:str`, `created_ts:str`, `start_chat_trust_signals:str`, `dhash:str`, `use_case:str`, `integrity_signals:str`, `integrity_signals_info:str`, `is_new_account:str`, `is_suspicious_start_chat:str` |
| `SubmitAge` | Mutation | Writes: Submit Age | `year:str`, `day:str`, `month:str`, `over18:str`, `dob:str`, `input:str` |
| `SuggestedContactsV2` | Query | Reads: Suggested Contacts V2 | `input:str` |
| `SuggestedInviteContacts` | `unknown` | Query that sends a list of phone_numbers (input variable) and returns suggested contacts to invite; backs the invite-chaining feature. | `unknown` |
| `TeeChatParticipationGenerateToken` | Mutation | Writes: Tee Chat Participation Generate Token | `tier:str`, `request:str` |
| `TosSetResult` | Mutation | Writes: Tos Set Result | `notice_stage:str`, `dependent_id:str` |
| `UntrustTrustedDeviceMutation` | Mutation | Writes: Untrust Trusted Device | `device_id:str`, `reason:str`, `input:str` |
| `UpdateCommunityOwner` | Mutation | Writes: Update Community Owner | `new_role:str`, `group_id:str`, `role_updates:str`, `user_jid:str` |
| `UpdatePrivacyContactListMutation` | Mutation | Writes: Update Privacy Contact List | `unknown` |
| `UpdateTextStatus` | Mutation | Writes: Update Text Status | `text:str`, `content:str`, `emoji:str`, `ephemeral_duration_sec:str`, `text_status_input:str` |
| `UpdateUserStatus` | Mutation | Writes: Update User Status | `unknown` |
| `UpiOnboardingSendOtpMutation` | Mutation | Writes: Upi Onboarding Send Otp | `skip_saga_copy:str`, `saga_copy:str`, `user_id:str`, `auth_token:str`, `account_type:str`, `app_source:str`, `account_source:str`, `language:str`, `locale:str`, `connection_acquisition_start:str`, `connection_acquisition_end:str`, `response_headers_received:str` |
| `UpiOnboardingVerifyOtpQuery` | Query | Reads: Upi Onboarding Verify Otp | `unknown` |
| `UserCountryCodeGet` | Query | Reads: User Country Code Get | `input:str` |
| `UsernameCheck` | Query | Reads: Username Check | `username:str`, `include_suggestions:bool`, `source:str`, `session_id:str` |
| `UsernameCheckMulti` | Query | Reads: Username Check Multi | `usernames:str` |
| `UsernameGet` | Query | Reads: Username Get | `unknown` |
| `UsernameGetRecommendationsQuery` | Query | Reads: Username Get Recommendations | `unknown` |
| `UsernamePhoneNumberPrivacyGetQuery` | Query | Reads: aktuellen Stand aller 3 Telefonnummer-Audienz-Listen (`allow_list`/ | `unknown` |
| `UsernamePhoneNumberPrivacyUpdateMutation` | Mutation | Writes: Telefonnummer-Sichtbarkeits-Audienz (wer meine Nummer sehen darf). | `unknown` |
| `UsernamePinSet` | Mutation | Writes: Username Pin Set | `pin:str` |
| `UsernameSet` | Mutation | Writes: Username Set | `username:str`, `reserved:bool`, `session_id:str`, `source:str`, `pin:str` |
| `UsyncQuery` | Query | Reads: Usync | `include_lid:bool`, `include_linked_profiles:bool`, `version:int`, `timestamp:str`, `access_token:str`, `ping_interval:int`, `context:str`, `telemetry:str`, `common_group:str`, `include_about_status:bool`, `dhash:str`, `about_status:str`, `client_known_username:str`, `include_username:bool`, `include_reachability:bool`, `include_picture:bool`, `include_biz:str`, `include_ddm:bool`, `include_devices:bool`, `include_orgs:bool` |
| `ValidateVerifierConfidence` | Query | Reads: Validate Verifier Confidence | `unknown` |
| `VpcDecideConsent` | `unknown` | Mutation by which the sponsor (parent/guardian) submits a decision (action, likely approve or decline) on a verifiable-parental-consent request, using a token and a scopes list. Part of the VPC (Verifiable Parental Consent, program INDIA_DPDP) flow. | `unknown` |
| `VpcRedeemConsent` | `unknown` | Mutation that redeems a consent token received by a sponsor (action REDEEM) so the VPC consent can be validated and used. Returns a consent with a subject (VpcRedeemedConsent holds VpcConsent and VpcConsentSubject). | `unknown` |
| `VpcRequestConsent` | `unknown` | Mutation by which the teen/child account (the requester) asks a named recipient (sponsor) for verifiable parental consent under the INDIA_DPDP program. The action is REQUEST and the call is made from the teen QR-code flow. | `unknown` |
| `WABinaryDemoQuery` | Query | Reads: WA Binary Demo | `unknown` |
| `WWWCreateAccessToken` | Mutation | Writes: WWW Create Access Token | `timestamp:str`, `password:str`, `encrypted_password:str`, `encrypted_fbid:str`, `use_case:str`, `request_id:str`, `registration_trace_id:str` |
| `WWWCreateUser` | Mutation | Writes: WWW Create User | `timestamp:str`, `password:str`, `encrypted_password:str`, `use_case:str` |
| `WWWDeleteUser` | Mutation | Writes: WWW Delete User | `timestamp:str`, `use_case:str`, `reason:str` |
| `WWWExchangeNonceForAccessToken` | Query | Reads: WWW Exchange Nonce For Access Token | `version:int`, `timestamp:str`, `password:str`, `nonce:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str`, `encrypted_password:str`, `input:str` |
| `WWWGetCertificates` | Query | Reads: WWW Get Certificates | `request_time:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str` |
| `WWWGetNonceForCompanionDevice` | Query | Reads: WWW Get Nonce For Companion Device | `device_id:str`, `fbid:str`, `nonce_encryption_key:str`, `encrypted_password:str`, `request_id:str`, `registration_trace_id:str`, `input:str` |
| `WWWTradeNonceForAccessTokens` | Query | Reads: WWW Trade Nonce For Access Tokens | `nonce:str`, `client_pub_key:str`, `request_id:str`, `registration_trace_id:str`, `input:str` |
| `WWWTriggerAcountRecovery` | Mutation | Writes: WWW Trigger Acount Recovery | `nonce_encryption_key:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str`, `input:str` |
| `WWWValidateCanonicalUser` | Query | Reads: WWW Validate Canonical User | `fbid:str`, `encrypted_password:str`, `input:str` |
| `WamoAfsAgeCollection` | Query | Reads: Wamo Afs Age Collection | `unknown` |
| `WamoAssetCollection` | Query | Reads: Wamo Asset Collection | `unknown` |
| `WamoFetchAdhocNoticeById` | Query | Reads: Wamo Fetch Adhoc Notice By Id | `notice_id:str`, `dependent_id:str`, `input:str` |
| `WamoFetchIdentityToken` | Query | Reads: Wamo Fetch Identity Token | `unknown` |
| `WamoSubGetComplianceInfo` | Query | Reads: Wamo Sub Get Compliance Info | `unknown` |
| `WamoUserIdVersion` | Query | Reads: Wamo User Id Version | `unknown` |
| `XWA2MessageCappingInfoQuery` | Query | Reads: XWA2 Message Capping Info | `fail_to_ack_stanza:str`, `has_new_community_admin_dialog_been_acknowledged:int`, `spam_detection:int`, `unacked_count_:str`, `call_stanza_drop:str`, `draft_message_reminder:str` |

---

## 6. Downloads

Machine-readable export of every operation in this report (generated by `Tools/docs-export/gen_doc_ids_download.py`), 647 rows.

| File | Format | Rows |
|---|---|---|
| [doc_ids-2.27.2.2.json](/downloads/graphql/doc_ids-2.27.2.2.json) | JSON: `meta` + `operations[]` (`variables` as an object, `variables_src` as a list) | 647 |
| [doc_ids-2.27.2.2.csv](/downloads/graphql/doc_ids-2.27.2.2.csv) | CSV, header row; `variables` as `name:type;name:type`, `variables_src` joined by a pipe character | 647 |

Rows per `system`: `mex` 260, `www` 288, `facebook-schema` 17, `wamo` 22, `whatsapp-schema` 57, `whatsapp-schema-copied` 3. `whatsapp-schema-copied` = the `_copied` Bloks ops (§2.6.2): no numeric `doc_id`, only the hash-derived `client_doc_id`. `whatsapp-client-persist` is the same asset as `whatsapp-schema` and is not duplicated.

| Column | Tier | Meaning |
|---|---|---|
| `system`, `operation`, `doc_id`, `client_doc_id` | `found` | read from the shipped `*_client_persist_ids.json` / `client_persist.json` asset of 2.27.2.2; never `tested` on a live server |
| `first_seen`, `in_business` | `found` | earliest retained snapshot in the research archive (2.26.34.4 is the oldest, so it means "present since at least"); presence in the Business 2.27.2.2 asset (empty for `_copied`) |
| `kind`, `kind_tier` | `inferred` / `unknown` | Query / Mutation / Subscription, see §5 |
| `function`, `function_tier`, `function_basis` | `inferred` / `unknown` | `caller-trace` (reading of a `found` caller) or `name` (label from the name only), see §5 |
| `variables`, `variables_tier`, `variables_build`, `variables_src` | `found` / `unknown` | request variables recovered at the APK call site of build `variables_build` (obfuscated class path in `variables_src`); `unknown` = no call site located |

Response shapes are `unknown` for almost every operation and are not part of the export. An ID may rotate between app versions (§4): re-pull the file for the build in use.

---

## Maintenance

This page is generated by `Tools/docs-export/gen_graphql_page.py` in the project's research archive from `Querys/<catalog>/research/<version>/*.json` (doc_ids, counts, diffs), `Querys/<catalog>/*.md` (category assignment), `Querys/<catalog>/guides/*.md` and `Querys/<catalog>/info.md` (kind, function), `Querys/graphql-op-variables-*.json` (variables) and, when present, the unpacked Business APK assets (§3.2). The §6 downloads come from `gen_doc_ids_download.py` (`site-extra/downloads/graphql/`). Regenerate both after a research archive refresh instead of hand-editing.
