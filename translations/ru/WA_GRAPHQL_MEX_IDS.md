<!-- src-sha1: f53c6a7b6b68761c67a899c6a1584f1121fb72b5 -->
# WhatsApp Справочник GraphQL / Mex Query ID — Full RE Report
**Версия:** 2.26.49.6 | **Дата:** 2026-12-10
**Область:** Все `doc_id` persisted-query GraphQL/Mex из 6 собственных (first-party) систем query-ID WhatsApp (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), сформированные из каталогов `Querys/` репозитория brain

---

## 1. Обзор

`doc_id` — это числовой ID persisted-query, который Android-клиент WhatsApp отправляет по сети для операции GraphQL/Mex вместо текста запроса. Все ID ниже `found in` собственных (first-party) JSON/binary ассетах, которые WhatsApp поставляет внутри своего APK (`assets/*_client_persist_ids.json` и аналогичные), а не извлечены из обфусцированного байткода — это самый сильный уровень доказательности за исключением перехвата живого трафика. Только статический анализ: ни один из них не был `tested on` на живом сервере, и ID может быть сменён или выведен из обращения между версиями приложения без предупреждения (см. `info.md` каждой системы в brain для различий между версиями).

| Система | значение `schema` | Операции (main / Business) | Примечание |
|---|---|---|---|
| [`mex`](#21-mex-whatsapp_mex) | `whatsapp_mex` | 252 / ~225 | Основной каталог Mex; **расходится с ID WA Web для одного и того же имени операции** — см. §3 |
| [`www`](#22-www-whatsapp) | `whatsapp` | 220 / 214 | Платежи (Бразилия/Индия/Pix), GenAI (`Imagine*`/`MetaAi*`), блоб-хранилище (`Mcs*`), события |
| [`facebook-schema`](#23-facebook-schema-facebook) | `facebook` | 15 / 211 | В приложении Business ~197 эксклюзивных операций: управление каталогом/товарами, маркетинговые сообщения, реклама/CTWA, лид-генерация |
| [`wamo`](#24-wamo-wamo) | `wamo` | 22 / 22 | Небольшой, стабильный каталог; значение «WAMO» иными свидетельствами не подтверждено |
| [`whatsapp-schema`](#25-whatsapp-schema-whatsapp-distinct-catalog) | `whatsapp` | 52 / 52 | Отличается от `www`, несмотря на одинаковое значение schema; преобладают операции с префиксами `GenAIImagine*`/`MetaAI*`/`MEmu*` |
| [`whatsapp-client-persist`](#26-whatsapp-client-persist-hash-derived-doc_id) | `whatsapp` | 55 | Показывает **вывод (derivation)** `doc_id`: `client_doc_id` = `operation_name_hash ∥ operation_text_hash` (проверено, 0 несовпадений); сам числовой `doc_id` присваивается сервером |

Не включено ниже: `media-connection` (REST-подобный эндпоинт `media_conn`, не каталог GraphQL — см. `WA_MEDIA_UPLOAD.md`) и `mex-argo-response-types` (определения **типов** ответов для каталога `mex`, без собственных `doc_id`).

---

## 2. Таблицы Query ID

### 2.1 Mex (`whatsapp_mex`)

#### 2.1.1 Аккаунт (8 операций)

Источник: `Querys/mex/account.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AccountLoginMutation` | `27298465499757127` |
| `AccountLogoutMutation` | `26863447609979194` |
| `GetAccountEmailsOptInQuery` | `39843909978589355` |
| `OrgSendEmailCode` | `28659396457057459` |
| `OrgVerifyEmailCode` | `29096159596657036` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` |
| `RemoveAccountReachoutTimelock` | `25040013452293167` |
| `SetAccountEmailsOptInMutation` | `29718277574430491` |

#### 2.1.2 Каталог для бизнеса (4 операции)

Источник: `Querys/mex/business-catalog.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AgeCollection` | `28777969948525048` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` |
| `WamoAfsAgeCollection` | `26154657254175071` |
| `WamoAssetCollection` | `29685834197684623` |

#### 2.1.3 Сообщество (4 операции)

Источник: `Querys/mex/community.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `QueryCommunityParticipantCount` | `24831282379859022` |
| `QuerySubgroupParticipantCount` | `24822575720735250` |
| `QuerySubgroups` | `25830962826503979` |
| `UpdateCommunityOwner` | `24781435194845316` |

#### 2.1.4 Группа (29 операций)

Источник: `Querys/mex/group.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AddParticipantsToGroupV2` | `29208808405467271` |
| `AddParticipantsToGroupsV3` | `29552535667666170` |
| `AddParticipantsToInteropGroup` | `25732168276369451` |
| `AllowNonAdminGroupCreation` | `32024438593867697` |
| `CreateGroup` | `29552849597631736` |
| `GetPreRegGroupAddRequestsQuery` | `24289956657350147` |
| `GetPreRegGroupSetupQuery` | `30376131075307164` |
| `GroupIntegritySignalsQuery` | `29546466778291252` |
| `GroupMembershipRequestUpdate` | `28746221238391491` |
| `GroupsCreateInteropGroup` | `25726817620301611` |
| `GroupsStoreAndSendInvitesSMSMutation` | `27018112604523582` |
| `GroupsStoreInvitesSMSMutation` | `25508574885415377` |
| `JoinMembershipForm` | `28997137096573014` (новое в каталоге 2.26.45.10, отсутствует в 2.26.41.6) |
| `JoinMembershipForm` | `28997137096573014` |
| `LeaveInteropGroup` | `25346167795013271` |
| `QueryBatchGetGroups` | `40195257903454045` |
| `QueryGroupInfo` | `29285896334373480` |
| `QueryGroupInfoByCode` | `29181721814794962` |
| `QueryGroupRootKey` | `28957279197275836` |
| `QueryInteropGroupInfo` | `39533770812933291` |
| `QueryLinkedGroupInfo` | `29322349470692183` |
| `QueryMembershipApprovalRequests` | `28584744077887639` |
| `QueryMembershipForm` | `28900677919617443` |
| `QueryMembershipFormRequests` | `29191635107172217` |
| `QueryParticipatingGroups` | `41042376402019827` |
| `QuerySuggestedGroups` | `24787010514300288` |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` |
| `SetGroupProperty` | `24688994337458819` |
| `SetGroupResetInviteLink` | `24812851838367451` |

#### 2.1.5 Управляемый аккаунт (17 операций)

Источник: `Querys/mex/managed-account.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| ~~`AddMultiAccountLink`~~ (сомнительно: отсутствует в `2.26.41.6` grep) | ~~`25502812266025193`~~ |
| `ManagedAccountAcceptLinkingMutation` | `26708926155457677` |
| `ManagedAccountAcknowledgeTransitionMutation` | `29732909109637030` |
| `ManagedAccountCompleteLinkingMutation` | `26866501363013203` |
| `ManagedAccountGetSponsorAgeVerificationInfoQuery` | `29104233315860238` |
| `ManagedAccountGraduationLinkingQuery` | `30706865882246449` |
| `ManagedAccountGraduationSetAgeExperienceMutation` | `40426055237041295` |
| `ManagedAccountInitiateLinkingQuery` | `28264032386609618` |
| `ManagedAccountQuery` | `29121455097488792` |
| `ManagedAccountRevokeLinkingMutation` | `27435058196100677` |
| `ManagedAccountSyncActivities` | `26594352680227840` |
| `ManagedAccountUpdatePinMutation` | `27653949584193082` |
| `ManagedAccountValidateLinkingQuery` | `28035190062820424` |
| `MultiAccountRevokeAccount` | `25846242091639661` |
| `VpcDecideConsent` | `27431173896580682` |
| `VpcRedeemConsent` | `30279632131623655` |
| `VpcRequestConsent` | `29459387233691016` |

#### 2.1.6 Рассылки (50 операций)

Источник: `Querys/mex/newsletter.md` в репозитории brain.

| Операция | doc_id |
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
| `NewsletterCounterDecrement` | `29649372531322040` (новое в 2.26.45.10 — счётчик звёзд/избранного) |
| `NewsletterCounterIncrement` | `28362058140139120` (новое в 2.26.45.10 — счётчик звёзд/избранного) |
| `NewsletterCounterDecrement` | `29649372531322040` |
| `NewsletterCounterIncrement` | `28362058140139120` |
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

#### 2.1.7 Прочее (92 операции)

Источник: `Querys/mex/other.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AddTrustedDeviceMutation` | `24522952587403287` |
| `BizIntegrityQuery` | `40370505212564418` |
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
| `SuggestedContactsV2` | `27975928708752469` |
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

#### 2.1.8 Платежи (1 операция)

Источник: `Querys/mex/payment.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `PaymentsIsAccountRecoverable` | `28800417202900855` |

#### 2.1.9 Приватность (10 операций)

Источник: `Querys/mex/privacy.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `GetPrivacyContactListQuery` | `26075242322176909` |
| `GetPrivacySettingsQuery` | `26255867887379573` |
| `InteropPrivacySettingWithContactListUpdate` | `24913399124998598` |
| `InteropPrivacySettingsQuery` | `24110014502008943` |
| `InteropPrivacySettingsUpdate` | `25421856497452763` |
| `IplsLidVaultClientHello` | `28857513227253545` |
| `IplsLidVaultHandshakeInit` | `29014477421568075` |
| `PnSharingPhoneNumberFetch` | `29229648029980096` |
| `SetPrivacySettingMutation` | `26887749497493182` |
| `UpdatePrivacyContactListMutation` | `26375158178762799` |

#### 2.1.10 Регистрация и авторизация (26 операций)

Источник: `Querys/mex/registration-auth.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `CheckPasswordMutation` | `26881928138061632` |
| `DeletePasswordMutation` | `27247058691550586` |
| `GetRegMethodsInfoQuery` | `28676776871949577` |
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

#### 2.1.11 Статус (6 операций)

Источник: `Querys/mex/status.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `GetTextStatusList` | `7749651435149679` |
| `QueryOnlineStatusFromPDP` | `29323471907278973` |
| `QueryOnlineStatusLastSeenFromPDP` | `39591023553876390` |
| `ReportSimStatus` | `36650869897861120` |
| `UpdateTextStatus` | `25863197129975892` |
| `UpdateUserStatus` | `30677474071896971` |

#### 2.1.12 Имя пользователя (8 операций)

Источник: `Querys/mex/username.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `UsernameCheck` | `28847520141576154` |
| `UsernameCheckMulti` | `28753992470932227` |
| `UsernameGet` | `39273761942272284` |
| `UsernameGetRecommendationsQuery` | `25772260475802447` |
| `UsernamePhoneNumberPrivacyGetQuery` | `29264643203229836` |
| `UsernamePhoneNumberPrivacyUpdateMutation` | `28835748819379698` |
| `UsernamePinSet` | `25529696019976770` |
| `UsernameSet` | `27108705368767936` |

### 2.2 WWW (`whatsapp`)

#### 2.2.1 Аккаунт (3 операции)

Источник: `Querys/www/account.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| ~~`WaAutofillDeleteContactData`~~ (сомнительно: отсутствует в `2.26.41.6` grep) | ~~`27500497289555231`~~ |
| `WaAutofillFetchContactData` | `27086384111052120` |
| `WaAutofillSaveContactData` | `27154333200864745` |

#### 2.2.2 AI/GenAI (38 операций)

Источник: `Querys/www/ai-genai.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AREffectCollectionMetadataQuery` | `40157674040544871` |
| `AiProactiveCampaignSend` | `28821852090769871` |
| `DeleteAllMetaAiReminders` | `27588074600864955` |
| `DeleteMetaAiGroupReminder` | `27900206086345049` |
| `DeleteMetaAiReminder` | `27452652767721924` |
| `EditAGenAiTask` | `24357066917314968` |
| `GenAIImagine3pForIntentsWA` | `26873302172253406` |
| `GetAiPredictedAge` | `34158896507030941` |
| `GetMetaAiGroupReminders` | `28080709051599571` |
| `GetMetaAiReminders` | `28346439451700907` |
| `ImagineCanvasContentQuery` | `29219080834448338` |
| `ImagineEditMutation` † | `27763243023298501` |
| `ImagineEditMutation` | `27763243023298501` |
| `ImagineExpandMutation` | `28781860801475183` |
| `ImagineGenerateAnimateMutation` † | `38078338298448754` |
| `ImagineGenerateAnimateMutation` | `38078338298448754` |
| `ImagineIntentsMutation` | `27226922903577247` |
| `ImagineReportMutation` | `36732882843023849` |
| `ImagineSpotlightMutation` | `24814269768178582` |
| `MaibaAssistanceEligibility` | `29547972018137067` |
| `MetaAIVoiceWAOptionsFetchQuery` | `25173439348954281` |
| `MetaAIVoiceWAOptionsWithDefaultFetchQuery` | `32678535865070707` |
| `MetaAiCommandGetQuery` | `26391941983796719` |
| `MetaAiInAppSurveyEvent` | `24253041714395748` |
| `MetaAiInAppSurveySubmit` | `9286290901495750` |
| `MetaAiNullStateExposure` | `27916265274723234` |
| `MetaConfigNameFetchMutation` | `28794619956824423` |
| `NativeMLModelBatchedQuery` | `29695726556779024` |
| `SupportChatAuthRefreshMutation` | `39665131956464344` |
| `UnifiedConversationStartersQuery` | `34344055808526007` |
| `WALiveEditingEffectQuery` | `28872965522374382` |
| `WAMetaAiFetchReelQuery` | `29110548108572424` |
| `WAStatusTemplatesCatalogueQuery` | `29088501530810286` |
| `WaActivityCentersQuery` | `28430591013275795` |
| `WaReadAloudAudioStreamQuery` | `29724815893781346` |
| `WaffleUserAgeCheckQuery` | `26764575806469446` |
| `WAGenAIPresetsQuery` | `29435974589341042` |
| `WassCreateGroupMuseMutation` | `40169104789401617` |

#### 2.2.3 Каталог для бизнеса (22 операции)

Источник: `Querys/www/business-catalog.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `BusinessInteractionPillsQuery` | `26641674408836111` |
| `BusinessPillsGeneratorBucketedQuery` | `28356499610617598` |
| `BusinessSearchPrefixBucketQuery` | `28046620631627169` |
| `GetBusinessProfileWebsiteShimUrlQuery` | `32216187747994820` |
| `OrgCheckDisplayName` | `28738875225734024` |
| `OrgCheckEmailEligibility` | `28705126895811065` |
| `OrgDirectory` | `28683672538000804` |
| `OrgGet` | `27050759911288116` |
| `OrgInvitePreview` | `29166886682947630` |
| `OrgJoin` | `29366364109633604` |
| `OrgLeaveMutation` | `28491454287217875` |
| `OrgList` | `29345578898425062` |
| `OrgMemberSearch` † | `28199835469697557` |
| `WAWebBizCreateOrderJobMutation` | `26504097415860764` |
| `WAWebBizGraphQLRefreshCartJob` | `25888664220811280` |
| `WAWebBizQueryOrderJobQuery` | `26400495852915746` |
| `WhatsAppBizIntegrityDeleteP2BReportQuery` † | `27591014990598238` |
| `WhatsAppBizIntegrityDeleteP2BReportQuery` | `27591014990598238` |
| `WhatsAppBizIntegrityP2BReportQuery` | `27458413440504781` |
| `WhatsappCatalogReportProduct` | `31943750621890740` |
| `WorkPublicContactInfoQuery` | `29154186964216430` |
| `WorkPublicOrgInfoQuery` | `28899689926378846` |

#### 2.2.4 События (18 операций)

Источник: `Querys/www/events.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `AddEventInvitations` | `29376320798686684` |
| `CreateEvent` | `29727161516972974` |
| `CreateEventGroupChat` | `29983411581263470` |
| `DeleteEvent` | `24671535952543811` |
| `GetEvent` | `30061625710097374` |
| `GetEventCoverImage` | `28048111841543330` |
| `GetEventLinkPreview` | `29125143903844645` |
| `GetOrCreateEventInviteLink` | `26392982740362906` |
| `JoinEventViaLink` | `40372299142415213` |
| `ListEvents` | `29170478519276516` |
| `NotifyEventHostPushName` | `40572844648981290` |
| `RemoveEventInvitations` | `29504337342536946` |
| `RemoveSelfEventInvitation` | `27063717026648637` |
| `RotateEventInviteLink` | `27134834146102810` |
| `SendEventInviteSms` | `28445289165145593` |
| `UpdateEvent` | `27442441785378771` |
| `UpdateEventRsvp` | `29926921576891681` |
| `ValidateCachedEventIDs` | `27508030125525954` |

#### 2.2.5 Управляемый аккаунт (6 операций)

Источник: `Querys/www/managed-account.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `WassAccountDeleteMutation` | `27325998463768336` |
| `WassAccountListProfilesQuery` | `39354589990852193` |
| `WassAccountRegisterMutation` | `28630766809946584` |
| `WassAccountRotateMutation` | `28027584810258514` |
| `WassAccountUpdateProfileMutation` | `28834460342877000` |
| `WassBotProfileQuery` | `39532700399676520` |

#### 2.2.6 Хранилище Mcs (19 операций)

Источник: `Querys/www/mcs-storage.md` в репозитории brain.

| Операция | doc_id |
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
| `McsListFiles` | `28931289856456672` |
| `McsListPendingNewFiles` | `28191066843889238` |
| `McsListStorageTiers` | `39511576798488412` |
| `McsUpdateContainerById` | `28324984593849033` |
| `McsUpdateContainerByKey` | `26288821944148510` |
| `McsUpdateFileByKey` | `27969232962773496` |

#### 2.2.7 Прочее (43 операции)

Источник: `Querys/www/other.md` в репозитории brain.

| Операция | doc_id |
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
| `FacebookAccountNameQuery` | `25250471057951834` |
| `GetSubscriptionsAndFeatureFlags` | `29660112830252293` |
| `HatchChannelUnlinkMutation` | `27340642188918250` |
| `HatchContactsMuseStatusQuery` | `29195518256787308` |
| `HatchCreateAbraLinkMutation` | `29600386076216773` |
| `HatchGenAbraAccessTokenMutation` | `28872869399048438` |
| `HatchLinkedStatusGetQuery` | `28917918717862164` |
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
| `SubmitBugReportMutation` | `25907249708909478` |
| `SupportContactFormMutation` | `25272895205718040` |
| `WABloksGetLayoutQuery` | `30475734565350111` |
| `WaCreateLabyrinthBackupMutation` | `28879733168330431` |
| `WaDeleteLabyrinthAccountMutation` | `28265363833148886` |
| ~~`WAGizmoPostMetadataQuery`~~ (сомнительно: отсутствует в `2.26.41.6` grep) | ~~`26390610653941047`~~ |
| `WAQuickPromotionLogMutation` | `24712276558462963` |
| `WaRotateLabyrinthEpochMutation` | `28362799320029789` |
| `WASupportMessageFeedbackMutation` | `25850332711237186` |
| `WaUploadLabyrinthMessagesMutation` | `27777694425205287` |
| `WaVerifyDeepLinkQuery` | `29667450026226787` |
| `WhatsAppBizIntegrityGenerateP2BReportQuery` | `28111261921817857` |
| `WWWAppGenerateCanonicalNonce` † | `27842686628725617` |
| `WWWCanonicalUserValid` | `25129145013440739` |

#### 2.2.8 Платежи (117 операций)

Источник: `Querys/www/payment.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `BackfillStorageBenefitMutation` | `28766400626389551` |
| `BrAuthorizeBiometricPayment` | `28271291015865566` |
| `BrCompleteEnrollmentRegistration` | `28325056190435582` |
| `BrCreateCustomPaymentMethod` | `28743210128631546` |
| `BrDeletePaymentsDYIReport` | `29803955319210813` |
| `BrGeneratePaymentsDYIReport` | `29632845859735727` |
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
| `BrResolvePaymentAccountLink` | `39685990701047242` |
| `BrSaveCPF` | `25491798377107610` |
| `BrSetDefaultCustomPaymentMethod` | `28383932004559925` |
| `BrandIdsGetPhoneNumbers` | `28021532657522205` |
| `BrUpdateCustomPaymentMethod` | `29287718627495325` |
| `CaravanAcceptTermsMutation` | `29286619444301872` |
| `CaravanCancelPlanMutation` | `29241169002230269` |
| `CaravanCheckoutMutation` | `29806563668947890` |
| `CaravanDestinationsQuery` | `29874825312125279` |
| `CaravanEligibilityQuery` | `28625249227170258` |
| `CaravanInstallInfoQuery` | `29048328514826883` |
| `CaravanMyPlansQuery` | `29880377474918900` |
| `CaravanOrderQuery` | `29592299283707124` |
| `CaravanPlanDetailsQuery` | `40411609621817676` |
| `CaravanPlansQuery` | `28967113656274868` |
| `CheckUpiBalance` | `37205951525662520` |
| `CommerceMetadataTranslations` | `29400083072980304` |
| `CompletePixTransaction` | `25561969973442564` |
| `CompleteUpiOnboardingDev` | `28386728884291675` |
| `CreateEnrollment` | `27165641776466176` |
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
| `GetCanonicalSubscriptionsAndFeatureFlags` | `29781210598234022` |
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
| `GetUpiP2mPaymentLinkMetadata` | `28613848234981109` |
| `GetUpiPurposeLimitingKey` | `25956012240759793` |
| `GetUpiRecoveryConfiguration` | `40357066317210847` |
| `GetUpiSmsContentAndVmn` | `27381815234778100` |
| `GetUpiToken` | `37628063080114238` |
| `HatchCvmWaitlistGetMutation` | `29661407333451896` |
| `HatchGenFrlPaymentsAccessTokenMutation` | `28082251558121402` |
| `HatchSubscriptionCatalogGetMutation` | `29523179280646986` |
| `HatchSubscriptionChangeMutation` | `39526056197042142` |
| `HatchSubscriptionGetMutation` | `28882928758025219` |
| `HatchSubscriptionNameSaveMutation` | `29684926594446512` |
| `HatchSubscriptionNativePurchaseStartMutation` | `28998665956492747` |
| `HatchSubscriptionNativeTerminalMutation` | `40396983066559468` |
| `HatchSubscriptionPaymentPortalMutation` | `28538112905888138` |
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
| `SyncSubscriptionNotificationLocale` | `29130278859957835` |
| `UpiAcceptMandate` | `26786867597629452` |
| `UpiCreateMandate` | `26775212245448044` |
| `UpiExecuteMandate` | `26461549356828409` |
| `UpiPauseMandate` | `27067583129520630` |
| `UpiRegister` | `29261864896770038` |
| `UpiRejectMandate` | `26669988755996836` |
| `UpiResumeMandate` | `26691956223780313` |
| `UpiRevokeMandate` | `25917438317930591` |
| `WaAutofillAcknowledgeWalletTerms` | `29161083453575751` |
| `WaAutofillFetchSettings` | `39631171136530849` |
| `WaAutofillUpdateNegativeInteraction` | `28230445276622828` |
| `WaAutofillUpdateSaveCvv` | `29335689902697354` |
| `WaWalletExperienceGateQuery` | `30067108596222510` |
| `WaWalletServiceQuery` | `28091056513894180` |
| `WamoAfsSubscriptionInfoQuery` | `26173991525527519` |
| `WamoPromoIdDeleteMutation` | `35985621974354822` |
| `WamoPromoIdQuery` | `35176707691976469` |
| `WamoPromoIdSetMutation` | `27944525051814324` |
| `WamoSubCancelSubscription` | `24229142763394573` |
| `WamoSubOverrideSubscriptionStatusMutation` | `24524888373876351` |
| `WamoSubQueryStatus` | `25015488928115162` |

#### 2.2.9 Регистрация и авторизация (12 операций)

Источник: `Querys/www/registration-auth.md` в репозитории brain.

| Операция | doc_id |
|---|---|
| `CreateAccessToken` | `34539768132288875` |
| `ExternalCtxAuthoriseWAChat` | `31162432756736008` |
| `GetLoginUrl` | `25750171664637700` |
| `GetSignupMetadata` | `28575726832079097` |
| `RegisterAllAccounts` | `29659751013629239` |
| `RegisterInit` | `25224082377250598` |
| `WWWAppGenerateCanonicalNonce` | `27842686628725617` |
| `WaAcsGetConfig` | `27388182297440754` |
| `WaAcsIssueCredentials` | `26645395115100537` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` |
| `XfbWaChangePasswordMutation` | `27534818572826036` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` |

### 2.3 Facebook Schema (`facebook`)

Источник: `Querys/facebook-schema/info.md` в репозитории brain.

#### 2.3.1 Операции (основное приложение, всего 17) (15 операций)

| Операция | doc_id | Есть в приложении Business? |
|---|---|---|
| `AcDcCreateDigitalCommerceNonse` | `28934830669490644` | Нет — только в основном приложении |
| `BizAlertsNotificationList` | `25131061249916279` | Да, идентично |
| `BizAlertsOrdersDeprecationAlertMutation` | `39455366487443723` | unknown (в этом проходе APK Business не сравнивался) |
| `BizAlertsUpdateMutation` | `31887288120915506` | Да, идентично |
| `CtwaAdsContextBizQuery` | `28454201244247378` | Да, идентично |
| `DigitalContentIAPPurchaseQuoteMutation` | `24407486212227381` | Да, идентично |
| `GetCompliance` | `25758882000383882` | Да, идентично |
| `GetCustomUrlsQuery` | `24381430531538259` | Да, идентично |
| `GetDcpProductsQuery` | `24562080436794785` | Да, идентично |
| `SetCompliance` | `25904531552477562` | Да, идентично |
| `WaAutofillAddPayCreditCard` | `29134839332774684` | Да, идентично |
| `WaAutofillFetchPaymentData` | `30461937843393118` | Да, идентично |
| `WaGetServerEncryptionKey` | `27456385417377565` | Да, идентично |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | Да, идентично |
| `FBARScriptingPackagesLatestVersionQuery` | `30566163129651433` | unknown (новое в `2.26.48.10`; APK Business в этом проходе не сравнивался) |

#### 2.3.2 Добавлено в 2.26.36.1 (2 операции)

| Операция | doc_id | примечание |
|---|---|---|
| `WaAutofillBindCard` | `28179983854996363` | привязка платёжной карты для автозаполнения |
| `WaAutofillGetEncryptedPan` | `27992001657136028` | получение зашифрованного PAN (номера карты) |

### 2.4 WAMO (`wamo`)

Источник: `Querys/wamo/info.md` в репозитории brain.

#### 2.4.1 Операции (основное приложение 22, оба варианта приложения) (22 операции)

| Операция | doc_id (main) | doc_id (Business) |
|---|---|---|
| `WamoAdvertisersYouSawQuery` | `29054741224209633` | совпадает |
| `WamoAutoClearLpaConsentMutation` | `27157017957286380` | совпадает |
| `WamoBloksGetLayoutQuery` | `35761428053502962` | совпадает |
| `WamoCreateUserMutation` | `26643102025382056` | совпадает |
| `WamoDYIJobCreateMutation` | `35432158949761169` | совпадает |
| `WamoDYIJobDeleteMutation` | `35418212507825478` | совпадает |
| `WamoDYIJobStatusQuery` | `26233222629644328` | совпадает |
| `WamoDeleteUserMutation` | `26847597944871230` | совпадает |
| `WamoFrxReportPromoMutation` | `28395941500007169` | совпадает |
| `WamoHeartbeatMutation` | `26147852544878404` | совпадает |
| `WamoHidePageMutation` | `26762670266664464` | совпадает |
| `WamoHidePromoMutation` | `26672924455626300` | совпадает |
| `WamoLeadGenFormQuery` | `28621697057489457` | `27709051572093058` (отличается — см. выше) |
| `WamoLinkUserMutation` | `26986545907702584` | совпадает |
| `WamoRecentPromoActivityQuery` | `26763213160017946` | совпадает |
| `WamoReportPromoAppealV2Mutation` | `26867425009592691` | совпадает |
| `WamoReportPromoFetchQuery` | `36309881008625497` | совпадает |
| `WamoReportPromoMutation` | `26170110515981669` | совпадает |
| `WamoStartViewerSessionV2Mutation` | `27513021238282069` | совпадает |
| ~~`WamoUnhidePageMutation`~~ | ~~`26357347627241174`~~ | удалено в `2.26.38.10` (было: `совпадает`) |
| `WamoUnhidePageV2Mutation` | `26343585518664598` | совпадает |
| `WamoUserBasicQuery` | `26217108451265493` | совпадает |

#### 2.4.2 Добавлено в 2.26.36.1 (1 операция)

| Операция | doc_id | примечание |
|---|---|---|
| `WamoLeadGenSubmitMutation` | `27590772603957866` | отправка формы лид-генерации (реклама) |

### 2.5 WhatsApp Schema (`whatsapp`, отдельный каталог)

Источник: `Querys/whatsapp-schema/info.md` в репозитории brain.

#### 2.5.1 Таблица операций (52 операции)

| Операция | doc_id |
|---|---|
| `AddMEmuProfilePhotos` | `24668200096214475` |
| `CreateMEmuProfile` | `26069800429275529` |
| `CreateMEmuProfileFromProfilePic` | `36272020892442764` |
| `DCPCreatePurchaseQuoteMutation` | `28854016507552741` |
| `DCPCreatePurchasedOrderMutation` | `28937156755945230` |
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

### 2.6 WhatsApp Client-Persist (doc_id, производный от хэша)

Источник: `Querys/whatsapp-client-persist/info.md` в репозитории brain.

#### 2.6.1 Таблица операций (52) (52 операции)

| Операция | doc_id | schema |
|---|---|---|
| `AddMEmuProfilePhotos` | `24668200096214475` | `whatsapp` |
| `CreateMEmuProfile` | `26069800429275529` | `whatsapp` |
| `CreateMEmuProfileFromProfilePic` | `36272020892442764` | `whatsapp` |
| `DCPCreatePurchaseQuoteMutation` | `28854016507552741` | `whatsapp` |
| `DCPCreatePurchasedOrderMutation` | `28937156755945230` | `whatsapp` |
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

#### 2.6.2 `_copied`-операции Bloks (без `doc_id`) (3 операции)

| Операция | operation_name_hash | operation_text_hash | client_doc_id | schema |
|---|---|---|---|---|
| `BloksActionRootQuery` | `4038488658` | `1591024010731003908` | `40384886581591024010731003908` | `whatsapp` |
| `BloksAppRootQuery` | `520030679` | `13023915042404650010` | `52003067913023915042404650010` | `whatsapp` |
| `BloksComponentQuery` | `309508069` | `381593882182750906` | `309508069381593882182750906` | `whatsapp` |

---

## 3. Расхождение ID: Android vs. WA Web

В предыдущем проходе ID запросов Mex были получены из **wa-spec** (извлечение из JS-бандла WA **Web**). Перекрёстная проверка с каталогом Android APK (`mex/`) показала, что обе платформы в большинстве случаев используют **разные имена операций и разные числовые ID для одной и той же функции** — только одна операция (`NewsletterAdminMetadataQuery`, `26882701001369256`) совпала по имени точно на обеих платформах. Любой ID запроса, полученный из WA Web, следует считать **неподтверждённым для Android**, и наоборот; клиент, имитирующий Android, должен использовать ID из §2.1 выше, а не полученные из Web.

---

## Обслуживание

Эта страница сгенерирована из каталога `Querys/` репозитория brain. После обновления brain перегенерируйте её заново, а не редактируйте вручную.
