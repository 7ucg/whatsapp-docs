<!-- src-sha1: e120596fb6af25d7118010c32e21e26a006982e6 -->
# WhatsApp GraphQL / Mex Sorgu ID Referansı — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp'ın 6 first-party sorgu-ID sisteminin (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`) tamamındaki her GraphQL/Mex persisted-query `doc_id`'si, research archive deposunun `Querys/` kataloglarından üretilmiştir; `mex` için işlem başına tür/işlev/değişken tablosu ve tüm işlemlerin JSON/CSV indirmeleri ile birlikte

---

## 1. Genel Bakış

`doc_id`, WhatsApp Android istemcisinin bir GraphQL/Mex işlemi için sorgu metni yerine hat üzerinden gönderdiği sayısal persisted-query ID'sidir. Aşağıdaki tüm ID'ler, WhatsApp'ın kendi APK'sı içinde gönderdiği first-party JSON/binary varlıklarda (`assets/*_client_persist_ids.json` ve ilgili dosyalarda) `found in` durumdadır, obfuscated bytecode'dan çıkarılmamıştır — canlı bir trafik yakalamasının hemen altındaki en güçlü kanıt katmanı. Sadece statik analiz: bunların hiçbiri canlı bir sunucuda `tested on` değildir ve bir ID, uygulama sürümleri arasında bildirimde bulunulmadan rotate edilebilir veya retire edilebilir (2.26.49.6 -> 2.27.2.2 için §4'e, daha eski farklar için research archive'deki her sistemin `info.md` dosyasına bakın).

Hedef: consumer `com.whatsapp` 2.27.2.2 (versionCode `270200200`). Tablodaki ve §3.2'deki Business `com.whatsapp.w4b` 2.27.2.2 sayıları doğrudan açılmış Business APK varlıklarından sayıldı (`found`; bu dosyalar research archive'in `Querys/*/research/` altında arşivlenmemiştir), dolayısıyla üreticide bu ağaç mevcut olmayan her katalog için Business sütunu `unknown`'dır.

| Sistem | `schema` değeri | İşlemler (consumer / Business) | Öne çıkan |
|---|---|---|---|
| [`mex`](#21-mex-whatsapp_mex) | `whatsapp_mex` | 260 / 260 | Ana Mex kataloğu; 2.27.2.2'de consumer ile Business bayt bayt aynıdır; **aynı işlem adı için WA Web ID'lerinden farklıdır** — bkz. §3.1 |
| [`www`](#22-www-whatsapp) | `whatsapp` | 288 / 270 | Ödemeler (Brezilya/Hindistan/Pix/Caravan), GenAI (`Imagine*`/`MetaAi*`/`AiSticker*`/`Wass*Muse*`), blob depolama (`Mcs*`), Etkinlikler; Business'ta 22 consumer işlemi yok ve 4 işlem ekleniyor (§3.2) |
| [`facebook-schema`](#23-facebook-schema-facebook) | `facebook` | 17 / 241 | Business uygulamasının 230 özel işlemi var: katalog/ürün yönetimi, pazarlama mesajları, reklamlar/CTWA, lead-gen |
| [`wamo`](#24-wamo-wamo) | `wamo` | 22 / 22 | Küçük, kararlı katalog; "WAMO" anlamı başka türlü kanıtlanmamış |
| [`whatsapp-schema`](#25-whatsapp-schema-whatsapp-distinct-catalog) | `whatsapp` | 57 / 57 (+3 `_copied` Bloks, `doc_id` yok) | Aynı schema değerine sahip olsa da `www`'den ayrı; `GenAIImagine*`/`MetaAI*`/`MEmu*` önekli işlemlerin ve ayrıca `DCP*`/`IAC*` (dijital içerik satın alma) işlemlerinin ağırlıkta olduğu |
| [`whatsapp-client-persist`](#26-whatsapp-client-persist-hash-derived-doc_id) | `whatsapp` | 57 | `whatsapp-schema` ile aynı varlık; `doc_id` **türetimini** göstermek için ayrıca listelenir: `client_doc_id` = `operation_name_hash ∥ operation_text_hash` (üretici tarafından yeniden doğrulandı: `_copied` dahil tüm kataloglarda 647 kayıtta 0 uyumsuzluk); sayısal `doc_id`'nin kendisi sunucu tarafından atanır |

Aşağıya dahil edilmeyenler: `media-connection` (bir GraphQL kataloğu değil, REST benzeri `media_conn` endpoint'i — bkz. `WA_MEDIA_UPLOAD.md`) ve `mex-argo-response-types` (`mex` kataloğu için yanıt **tip** tanımları, kendi `doc_id`'leri yok).

Tablolardaki etiketler: `(added in V)` = research archive'in tuttuğu V anlık görüntüsünde ilk görüldü (yalnızca 2.26.41.6 sonrası anlık görüntüler için gösterilir); `(rotated in 2.27.2.2; was ...)` = aynı işlem adı, 2.26.49.6'ya göre yeni `doc_id`; üstü çizili satırlar, önceki anlık görüntülerden korunan ve 2.27.2.2 varlığının artık göndermediği işlemlerdir.

---

## 2. Sorgu ID tabloları

### 2.1 Mex (`whatsapp_mex`)

#### 2.1.1 Hesap (9 işlem)

Kaynak: research archive deposundaki `Querys/mex/account.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.2 İşletme Kataloğu (4 işlem)

Kaynak: research archive deposundaki `Querys/mex/business-catalog.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `AgeCollection` | `28777969948525048` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` |
| `WamoAfsAgeCollection` | `26154657254175071` |
| `WamoAssetCollection` | `29685834197684623` |

#### 2.1.3 Topluluk (5 işlem)

Kaynak: research archive deposundaki `Querys/mex/community.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `QueryCommunityParticipantCount` | `24831282379859022` |
| `QueryCommunityParticipants` | `30855910830677640` (added in 2.27.2.2) |
| `QuerySubgroupParticipantCount` | `24822575720735250` |
| `QuerySubgroups` | `25830962826503979` |
| `UpdateCommunityOwner` | `24781435194845316` |

#### 2.1.4 Grup (32 işlem)

Kaynak: research archive deposundaki `Querys/mex/group.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.5 Yönetilen Hesap (16 işlem)

Kaynak: research archive deposundaki `Querys/mex/managed-account.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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
| ~~`AddMultiAccountLink`~~ | ~~`25502812266025193`~~ (2.27.2.2 varlığında yok; son görüldüğü anlık görüntü: 2.26.38.10) |

#### 2.1.6 Bülten (48 işlem)

Kaynak: research archive deposundaki `Querys/mex/newsletter.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.7 Diğer (95 işlem)

Kaynak: research archive deposundaki `Querys/mex/other.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.8 Ödeme (1 işlem)

Kaynak: research archive deposundaki `Querys/mex/payment.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `PaymentsIsAccountRecoverable` | `28800417202900855` |

#### 2.1.9 Gizlilik (10 işlem)

Kaynak: research archive deposundaki `Querys/mex/privacy.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.10 Kayıt Kimlik Doğrulama (26 işlem)

Kaynak: research archive deposundaki `Querys/mex/registration-auth.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.1.11 Durum (6 işlem)

Kaynak: research archive deposundaki `Querys/mex/status.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `GetTextStatusList` | `7749651435149679` |
| `QueryOnlineStatusFromPDP` | `29323471907278973` |
| `QueryOnlineStatusLastSeenFromPDP` | `39591023553876390` |
| `ReportSimStatus` | `36650869897861120` |
| `UpdateTextStatus` | `25863197129975892` |
| `UpdateUserStatus` | `30677474071896971` |

#### 2.1.12 Kullanıcı Adı (8 işlem)

Kaynak: research archive deposundaki `Querys/mex/username.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.2.1 Hesap (4 işlem)

Kaynak: research archive deposundaki `Querys/www/account.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `WaAutofillFetchContactData` | `27086384111052120` |
| `WaAutofillSaveContactData` | `27154333200864745` |
| `WaThirdPartyLinkingGetDisconnectUrlQuery` | `27923307147368660` |
| `WaThirdPartyLinkingGetIntegrationStatusQuery` | `27266730613002885` |
| ~~`WaAutofillDeleteContactData`~~ | ~~`27500497289555231`~~ (2.27.2.2 varlığında yok; son görüldüğü anlık görüntü: 2.26.38.10) |

#### 2.2.2 AI GenAI (41 işlem)

Kaynak: research archive deposundaki `Querys/www/ai-genai.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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
| ~~`ImagineSpotlightMutation`~~ | ~~`24814269768178582`~~ (2.27.2.2 varlığında yok; son görüldüğü anlık görüntü: 2.26.49.6) |

#### 2.2.3 İşletme Kataloğu (20 işlem)

Kaynak: research archive deposundaki `Querys/www/business-catalog.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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
| ~~`OrgMemberSearch`~~ | ~~`39884553687825642`~~ (2.27.2.2 varlığında yok; son görüldüğü anlık görüntü: 2.26.45.10) |

#### 2.2.4 Etkinlikler (18 işlem)

Kaynak: research archive deposundaki `Querys/www/events.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.2.5 Yönetilen Hesap (6 işlem)

Kaynak: research archive deposundaki `Querys/www/managed-account.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
|---|---|
| `WassAccountDeleteMutation` | `27325998463768336` |
| `WassAccountListProfilesQuery` | `39354589990852193` |
| `WassAccountRegisterMutation` | `28630766809946584` |
| `WassAccountRotateMutation` | `28027584810258514` |
| `WassAccountUpdateProfileMutation` | `28834460342877000` |
| `WassBotProfileQuery` | `39532700399676520` |

#### 2.2.6 Mcs Depolama (19 işlem)

Kaynak: research archive deposundaki `Querys/www/mcs-storage.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.2.7 Diğer (50 işlem)

Kaynak: research archive deposundaki `Querys/www/other.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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
| ~~`WAGizmoPostMetadataQuery`~~ | ~~`26390610653941047`~~ (2.27.2.2 varlığında yok; son görüldüğü anlık görüntü: 2.26.38.10) |

#### 2.2.8 Ödeme (119 işlem)

Kaynak: research archive deposundaki `Querys/www/payment.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

#### 2.2.9 Kayıt Kimlik Doğrulama (11 işlem)

Kaynak: research archive deposundaki `Querys/www/registration-auth.md` (yalnızca kategori; `doc_id`'ler 2.27.2.2 varlığından yeniden anahtarlandı).

| İşlem | doc_id |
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

### 2.3 Facebook Şeması (`facebook`)

Kaynak: research archive deposundaki `Querys/facebook-schema/info.md`.

#### 2.3.1 İşlemler (consumer toplam 17; burada 15, 2 tanesi §2.3.2'de) (15 işlem)

| İşlem | doc_id | Business uygulamasında mı? |
|---|---|---|
| `AcDcCreateDigitalCommerceNonse` | `28934830669490644` | Hayır — sadece ana uygulamada |
| `BizAlertsNotificationList` | `25131061249916279` | Evet, aynı |
| `BizAlertsOrdersDeprecationAlertMutation` | `39455366487443723` (added in 2.26.45.10) | Evet, aynı |
| `BizAlertsUpdateMutation` | `31887288120915506` | Evet, aynı |
| `CtwaAdsContextBizQuery` | `28454201244247378` | Evet, aynı |
| `DigitalContentIAPPurchaseQuoteMutation` | `24407486212227381` | Evet, aynı |
| `FBARScriptingPackagesLatestVersionQuery` | `30566163129651433` (added in 2.26.48.10) | Evet, aynı |
| `GetCompliance` | `25758882000383882` | Evet, aynı |
| `GetCustomUrlsQuery` | `29596016440009136` (rotated in 2.27.2.2; was `24381430531538259`) | Evet, aynı |
| `GetDcpProductsQuery` | `24562080436794785` | Evet, aynı |
| `SetCompliance` | `25904531552477562` | Evet, aynı |
| `WaAutofillAddPayCreditCard` | `29134839332774684` | Hayır — sadece ana uygulamada |
| `WaAutofillFetchPaymentData` | `30461937843393118` | Hayır — sadece ana uygulamada |
| `WaGetServerEncryptionKey` | `27456385417377565` | Hayır — sadece ana uygulamada |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | Evet, aynı |

#### 2.3.2 2.26.36.1'de eklenenler (2 işlem)

| İşlem | doc_id | not | Business uygulamasında mı? |
|---|---|---|---|
| `WaAutofillBindCard` | `28179983854996363` | autofill için bir ödeme kartı bağlama | Hayır — sadece ana uygulamada |
| `WaAutofillGetEncryptedPan` | `27992001657136028` | şifrelenmiş PAN'ı (kart numarasını) alma | Hayır — sadece ana uygulamada |

### 2.4 WAMO (`wamo`)

Kaynak: research archive deposundaki `Querys/wamo/info.md`.

#### 2.4.1 İşlemler (consumer toplam 22; burada 21, 1 tanesi §2.4.2'de) (21 işlem)

| İşlem | doc_id (consumer) | doc_id (Business) |
|---|---|---|
| `WamoAdvertisersYouSawQuery` | `29054741224209633` | aynı |
| `WamoAutoClearLpaConsentMutation` | `27157017957286380` | aynı |
| `WamoBloksGetLayoutQuery` | `35761428053502962` | aynı |
| `WamoCreateUserMutation` | `26643102025382056` | aynı |
| `WamoDYIJobCreateMutation` | `35432158949761169` | aynı |
| `WamoDYIJobDeleteMutation` | `35418212507825478` | aynı |
| `WamoDYIJobStatusQuery` | `26233222629644328` | aynı |
| `WamoDeleteUserMutation` | `26847597944871230` | aynı |
| `WamoFrxReportPromoMutation` | `28395941500007169` | aynı |
| `WamoHeartbeatMutation` | `26147852544878404` | aynı |
| `WamoHidePageMutation` | `26762670266664464` | aynı |
| `WamoHidePromoMutation` | `26672924455626300` | aynı |
| `WamoLeadGenFormQuery` | `30044006371879126` (rotated in 2.27.2.2; was `28621697057489457`) | aynı |
| `WamoLinkUserMutation` | `26986545907702584` | aynı |
| `WamoRecentPromoActivityQuery` | `26763213160017946` | aynı |
| `WamoReportPromoAppealV2Mutation` | `26867425009592691` | aynı |
| `WamoReportPromoFetchQuery` | `36309881008625497` | aynı |
| `WamoReportPromoMutation` | `26170110515981669` | aynı |
| `WamoStartViewerSessionV2Mutation` | `27513021238282069` | aynı |
| `WamoUnhidePageV2Mutation` | `26343585518664598` | aynı |
| `WamoUserBasicQuery` | `26217108451265493` | aynı |
| ~~`WamoUnhidePageMutation`~~ | ~~`26357347627241174`~~ | `2.26.38.10`'da kaldırıldı (son görüldüğü anlık görüntü: 2.26.37.6) |

#### 2.4.2 2.26.36.1'de eklenenler (1 işlem)

| İşlem | doc_id | not | doc_id (Business) |
|---|---|---|---|
| `WamoLeadGenSubmitMutation` | `27590772603957866` | bir lead-generation (reklam) formu gönderme | aynı |

### 2.5 WhatsApp Şeması (`whatsapp`, ayrı katalog)

Kaynak: research archive deposundaki `Querys/whatsapp-schema/info.md`.

#### 2.5.1 İşlemler tablosu (57 işlem)

| İşlem | doc_id |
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

### 2.6 WhatsApp Client-Persist (hash'ten türetilen doc_id)

Kaynak: research archive deposundaki `Querys/whatsapp-client-persist/info.md`. §2.5 ile aynı varlık (`whatsapp-android_client-persist.json`), `schema` alanıyla birlikte listelenir.

#### 2.6.1 İşlemler tablosu (57) (57 işlem)

| İşlem | doc_id | schema |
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

#### 2.6.2 `_copied` Bloks işlemleri (`doc_id` yok) (3 işlem)

| İşlem | operation_name_hash | operation_text_hash | client_doc_id | schema |
|---|---|---|---|---|
| `BloksActionRootQuery` | `4038488658` | `1591024010731003908` | `40384886581591024010731003908` | `whatsapp` |
| `BloksAppRootQuery` | `520030679` | `13023915042404650010` | `52003067913023915042404650010` | `whatsapp` |
| `BloksComponentQuery` | `309508069` | `381593882182750906` | `309508069381593882182750906` | `whatsapp` |

---

## 3. Android ve WA Web ID ayrışması

### 3.1 Android ve WA Web

Önceki bir geçişte Mex sorgu ID'leri **wa-spec**'ten (bir WA **Web** JS-bundle extraction'ı) alınmıştı. Android APK kataloğuna (`mex/`) karşı yapılan çapraz kontrol, iki platformun çoğu durumda aynı özellik için **farklı işlem adları ve farklı sayısal ID'ler** kullandığını ortaya çıkardı — sadece bir işlem (`NewsletterAdminMetadataQuery`, `26882701001369256`) her ikisinde de ada göre tam eşleşti; 2.27.2.2 mex varlığında hâlâ `26882701001369256`'dır. WA Web tarafı bu yenilemede yeniden çıkarılmadı (daha yeni her Web sürümü için `unknown`). WA-Web kaynaklı herhangi bir sorgu ID'sini **Android için doğrulanmamış** sayın, ve tersi de geçerlidir; Android'i taklit eden bir istemci yukarıdaki §2.1'deki ID'leri kullanmalı, Web kaynaklı olanları değil.

### 3.2 Consumer ve Business uygulaması (2.27.2.2)

Consumer varlıkları (`Querys/*/research/2.27.2.2/`) ile Business APK varlıkları (`found`, hiçbir şey `tested` değil) arasında anahtar anahtar karşılaştırıldı (`json.load`, `operation_name` üzerinde küme farkı, ardından ortak adlarda `doc_id`).

| Katalog | consumer | Business | yalnızca consumer | yalnızca Business | farklı `doc_id` ile ortak |
|---|---|---|---|---|---|
| `mex` | 260 | 260 | 0 | 0 | 0 |
| `www` | 288 | 270 | 22 | 4 | 0 |
| `facebook-schema` | 17 | 241 | 6 | 230 | 0 |
| `wamo` | 22 | 22 | 0 | 0 | 0 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 0 |

- `mex`, `wamo`, `whatsapp-schema` (+ `_copied` ve `whatsapp-schema-persist-ids.json` imza dosyası): Business varlıkları 2.27.2.2'de consumer olanlarla aynı işlem kümesini ve `doc_id`'leri taşır.
- `www` yalnızca consumer (22): `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`, `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.
- `www` yalnızca Business (4): `BPAccessTokenAndSessionCookiesMutation` = `26685322887756790`, `CatkitTypeaheadProxy` = `25653452594332333`, `WACreateEnforcementAppeal` = `27464198649846560`, `WAGetEnforcementAppealStatus` = `26013291318313836`.
- `facebook-schema`: 230 yalnızca Business işlemi; Business'ta bulunmayan consumer işlemleri (6): `AcDcCreateDigitalCommerceNonse`, `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`. Ortak işlemler aynı `doc_id`'leri taşır.
- Önceki sürümlerde ortak adlar için uygulama başına ID ayrışmaları görülmüştü (research archive `info.md` geçmişi: 2.26.33.74'te `ImagineEditMutation`, `ImagineGenerateAnimateMutation`, `OrgMemberSearch`; 2.26.38.10 vs Business 2.26.39.3'te `GetPixBankList`, `WamoLeadGenFormQuery`; 2.26.39.3'te `DCPCreatePurchaseQuoteMutation`). 2.27.2.2'de ortak ad `doc_id` kümesi her katalogda aynıdır (0 farklı, yukarıdaki tablo), bu yüzden bu sürümde ortak işlemler için uygulama başına ID seçimi gerekmez; uygulama kimliğine göre seçim yalnızca tek bir uygulamada bulunan işlemler için önemlidir.
- Uyarı: bir Business sürümü (2.27.2.2) ile bir consumer sürümü karşılaştırıldı; diğer Business sürümlerinin farklı olup olmadığı `unknown`'dır.

---

## 4. 2.26.49.6 -> 2.27.2.2 değişiklikleri

Her katalogun `research/2.26.49.6/` ve `research/2.27.2.2/` dizinleri arasında `operation_name` ile yeniden eşleştirildi (`found`). Research archive'in `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md` dosyasıyla uyumludur.

### 4.1 Sayılar

| Katalog | 2.26.49.6 | 2.27.2.2 | eklenen | kaldırılan | rotate edilen |
|---|---|---|---|---|---|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 |

`whatsapp-client-persist`, `whatsapp-schema` ile aynı varlıktır (yukarıdaki satır); `_copied` dosyasının (3 Bloks işlemi) işlem adları değişmemiştir.

### 4.2 Eklenenler

İşlev okumaları research archive'in 2.27.2.2 caller izlerinden (apktool ağacı üzerinde ad/string araması) gelir ve `inferred`'dır; yanıt şekilleri `unknown`'dır.

| Katalog | İşlem | doc_id | İşlev (inferred) |
|---|---|---|---|
| `mex` | `BusinessHoldoutsExposeQuery` | `29899218756363389` | bir işletme hesabının bir holdout deney kovasına maruz kaldığını bildirir (`other` altında) |
| `mex` | `BusinessHoldoutsQuery` | `29098585676507303` | business-integrity-signals özelliği için holdout atamasını getirir (`other` altında) |
| `mex` | `GetAccountEmailStateQuery` | `40577184611896434` | ayarlar "dikkat gerekli" rozeti için hesap e-postası durumunu okur (`account` altında) |
| `mex` | `GroupJoin` | `29530803659920714` | bir topluluğa bağlı alt gruba katılır (`MexJoinSubgroupApi`) (`group` altında) |
| `mex` | `GroupRevokeAddRequests` | `29070987819270580` | ad, bekleyen ekleme isteklerinin geri alındığını düşündürür; caller bulunamadı (`unknown`) (`group` altında) |
| `mex` | `GroupUpdateParticipantProperty` | `40529848596662073` | katılımcı başına bir grup özelliği ayarlar; bir caller onu bir grubu onaylamak için kullanır (`group` altında) |
| `mex` | `QueryCommunityParticipants` | `30855910830677640` | bir topluluğa bağlı grupların katılımcı JID'lerini listeler (`community` altında) |
| `mex` | `RemoveGroupParticipants` | `31077259161862970` | bir gruptan veya topluluktan üyeleri çıkarır (yönetici yolu) (`group` altında) |
| `www` | `AiStickerImagineCreateMutation` | `29246551025006770` | bir prompt'tan AI sticker üretir (`ai-genai` altında) |
| `www` | `AiStickerImagineEditMutation` | `28485789394428525` | mevcut bir sticker görselini düzenler (bir `e2ee_attachment` taşır) (`ai-genai` altında) |
| `www` | `AiStickersEntryEligibilityQuery` | `30042812505336437` | AI Stickers giriş noktasının gösterilip gösterilmeyeceği; değişkenler `unknown` (`ai-genai` altında) |
| `www` | `CaravanContractQuery` | `29602180289415344` | bir Caravan plan paketi için https sözleşme/şartlar bağlantısını getirir (değişken `package_id`) (`payment` altında) |
| `www` | `CreateUpiBillCheckoutSession` | `29495333573459090` | barındırılan bir fatura ödeme checkout oturumu oluşturur (Hindistan UPI fatura ödemeleri, `BillCheckoutGraphqlFlow`) (`payment` altında) |
| `www` | `GuestMetaConfigFetchMutation` | `29849076458110414` | muhtemelen Meta config fetch'in oturum açmamış varyantı (`WAMobileConfigFetcher`); kayıt öncesi kullanım `unknown` (`other` altında) |
| `www` | `HatchMuseInviteCodeGetMutation` | `28800490139628192` | bir Muse davet kodu getirir (`HatchMuseInviteCodeFetcher`) (`other` altında) |
| `www` | `WaBrowserPrivacyJurisdictions` | `30117197341206131` | uygulama içi tarayıcı için gizlilik yetki alanları listesi; değişkenler `unknown` (`other` altında) |
| `www` | `WassCreateGroupMuseMemberTicketMutation` | `29620145307624878` | bir grup Muse botu için üye bileti alır (`ai-genai` altında) |
| `www` | `WassGetGroupMuseTrainingQuery` | `30687837567471875` | bir grup Muse botunda eğitimin etkin olup olmadığını okur (değişken `group_jid`) (`ai-genai` altında) |
| `www` | `WassSetGroupMuseTrainingMutation` | `29696597649956323` | grup Muse eğitimini açıp kapatır; input adları `unknown` (`ai-genai` altında) |

### 4.3 Kaldırılanlar

| Katalog | İşlem | son `doc_id` (2.26.49.6) | not |
|---|---|---|---|
| `www` | `ImagineSpotlightMutation` | `24814269768178582` | gönderilen varlıkta yok; neden kalktığı (yeniden adlandırma, başka bir Imagine işlemiyle birleştirme veya sunucu tarafına taşıma) `unknown`'dır |

### 4.4 Rotate edilen `doc_id`

| Katalog | İşlem | 2.26.49.6 | 2.27.2.2 |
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

Toplam 17 rotasyon; `whatsapp-schema` rotasyonu (`IACQuoteDisplay`), `whatsapp-schema-persist-ids.json` dosyasının `www/research/2.27.2.2/` kopyasında bayt bayt aynı şekilde yansıtılır.

### 4.5 Ada göre gruplama (inferred)

- Grup/topluluk Mex: `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` eklendi; `CreateGroup` rotate edildi.
- AI: `AiSticker*` (3) ve `Wass*GroupMuse*` (3) eklendi; `ImagineSpotlightMutation` kaldırıldı.
- Ödemeler: `CaravanContractQuery`, `CreateUpiBillCheckoutSession` eklendi; `CaravanEligibilityQuery`, `CaravanPlanDetailsQuery`, `GetUpiRecoveryConfiguration` rotate edildi.
- Bu sürüm için yeniden doğrulanmadı: `flatbuffer-strings.md` eşlikçileri (research archive'de hâlâ 2.26.34.4'e sabitli) ve işlem başına `guides/` sayfaları.

---

## 5. Mex işlem başına ayrıntı (260 işlem)

`mex` işlemi başına: tür, çıkarsanan işlev ve istek değişkenleri. `doc_id`'ler §2.1'dedir. Tüm sistemler için aynı satırlar §6'dadır.

| Alan | Katman | Kaynak |
|---|---|---|
| Tür | `inferred` | research archive `Querys/mex/guides/*.md` `type` (işlem adından türetilmiş; guide'lar 2.26.41.6'ya sabitli); guide kaydı olmayan yerde ad kalıbı (`Mutation`/`Query`); boş = `unknown` |
| İşlev | `inferred` | 12 işlem: bir `found` caller'ın okunması (research archive `Querys/mex/info.md` caller izleri, 2.26.49.6 / 2.27.2.2); diğerlerinin hepsi: yalnızca addan türetilmiş etiket (`Okur:`/`Yazar:`), kod kanıtı yok; boş = `unknown` |
| Değişkenler | `found` | 2.26.37.6 sürümündeki APK çağrı noktasından `name:type` (tip bulunduğu gibi, genelde `str`) (research archive `graphql-op-variables-2.26.37.6.json`; obfuscated caller sınıfları her sürümde rotate olur ve yalnızca indirmelerdedir); 260 işlemin 153'ünün çağrı noktası var, geri kalanı `unknown`'dır (bir işlem yine de `{}` gönderebilir); canlı bir sunucuda hiçbir şey `tested` değil, yanıt şekilleri `unknown`'dır |

| İşlem | Kind | Function (inferred) | Variables |
|---|---|---|---|
| `AccountLoginMutation` | Mutation | Yazar: Account Login | `phone_number:str` |
| `AccountLogoutMutation` | Mutation | Yazar: Account Logout | `enabled_biometric:str`, `phone_number:str` |
| `AddParticipantsToGroupV2` | Mutation | Yazar: Add Participants To Group V2 | `mode:str`, `user_lid:str`, `username:str`, `group_id:str`, `participants:str`, `add_participants_metadata:str`, `input:str` |
| `AddParticipantsToGroupsV3` | Mutation | Yazar: Add Participants To Groups V3 | `mode:str`, `group_ids:str`, `participants:str`, `tctoken:str`, `privacy_token:str`, `add_participants_metadata:str` |
| `AddParticipantsToInteropGroup` | Mutation | Yazar: Add Participants To Interop Group | `gid:str`, `participants:str`, `jid:str`, `input:str` |
| `AddTrustedDeviceMutation` | Mutation | Yazar: Add Trusted Device | `device_id:str`, `device_name:str`, `input:str` |
| `AgeCollection` | Query | Okur: Age Collection | `input:str` |
| `AllowNonAdminGroupCreation` | Query | Okur: Allow Non Admin Group Creation | `allow_non_admin_sub_group_creation:bool` |
| `BizIntegrityQuery` | Query | Okur: Biz Integrity | `unknown` |
| `BusinessHoldoutsExposeQuery` | Query | Bir işletme hesabının bir holdout deney kovasına maruz kaldığını bildirir. | `unknown` |
| `BusinessHoldoutsQuery` | Query | İstemci sürümü ve epoch'a göre sürümlenen, business-integrity-signals özelliği için holdout atamasını getirir. | `unknown` |
| `CheckPasswordMutation` | Mutation | Yazar: Check Password | `unknown` |
| `ContactDiscoveryQuery` | Query | Okur: Contact Discovery | `unknown` |
| `ContactIntegrityQuery` | Query | Okur: Contact Integrity | `unknown` |
| `ContactsBackupKeysQuery` | Query | Okur: Contacts Backup Keys | `unknown` |
| `ContactsBackupMutation` | Mutation | Yazar: Contacts Backup | `contacts_backup_enabled:str`, `input:str` |
| `ContactsBackupQuery` | Query | Okur: Contacts Backup | `unknown` |
| `ContactsDeltaSyncMutation` | Mutation | Yazar: Contacts Delta Sync | `lid:str`, `modifier:str`, `normalized_phone:str`, `context:str`, `primary_contacts_add:str`, `primary_contacts_remove:str`, `side_contacts_add:str`, `input:str` |
| `ContactsUploadMutation` | Mutation | Yazar: Contacts Upload | `client_key:str`, `interop_key:str`, `lid_key:str`, `pn_key:str`, `metadata_containers:str`, `input:str` |
| `CreateEnforcementAppeal` | Mutation | Yazar: Create Enforcement Appeal | `appeal_reason:str`, `enforcement_id:str`, `entity_id:str`, `additional_appeal_reason:str`, `locale:str` |
| `CreateGroup` | Mutation | Yazar: Create Group | `participants:str`, `subject:str`, `expiration_time_in_sec:int`, `trigger:str`, `member_add_mode:str`, `member_link_mode:str`, `member_share_group_history_mode:str`, `username:str`, `user_lid:str` |
| `CreateInviteCode` | Mutation | Yazar: Create Invite Code | `entry_point:str`, `receiver:str`, `create_guest_lid:str`, `create_pending_invite_thread_lid:str`, `is_bundle_invite:str`, `is_pending_message:str`, `proposed_invite_code:str`, `receiver_contact_point_type:str`, `server_send_sms:str`, `call_media:str`, `invite_info:str` |
| `DeletePasswordMutation` | Mutation | Yazar: Delete Password | `unknown` |
| `DeleteTrustedDeviceMutation` | Mutation | Yazar: Delete Trusted Device | `device_id:str`, `input:str` |
| `EntListBackupContainers` | Query | Okur: Ent List Backup Containers | `unused:str` |
| `EntListBackupFiles` | Query | Okur: Ent List Backup Files | `container_id:str`, `filters:str`, `page_size:str`, `page_token:str`, `sort_direction:str`, `sort_field:str` |
| `EscpsMigration` | Query | Okur: Escps Migration | `fbid:str`, `nonce:str`, `tag:str`, `version:str`, `algorithm:str`, `encrypted_metadata:str`, `user_info:str`, `timestamp_sec:str`, `request_context:str` |
| `FetchBotPKICRL` | Query | Okur: Fetch Bot PKICRL | `crl_name:str` |
| `FetchNewsletterRankingFeatures` | Query | Okur: Fetch Newsletter Ranking Features | `unknown` |
| `FetchReachoutTimelockQuery` | Query | Okur: Fetch Reachout Timelock | `draft_reminder_draft_id:str` |
| `FetchUserNoticesByID` | Query | Okur: Fetch User Notices By ID | `notice_ids:str`, `dependent_id:str` |
| `FetchUserPictureInfo` | Query | Okur: Fetch User Picture Info | `unknown` |
| `FmxStartChatContextIntegrityQuery` | Query | Okur: Fmx Start Chat Context Integrity | `unknown` |
| `GenerateLinkingDataBundle` | Mutation | Yazar: Generate Linking Data Bundle | `version:str`, `timestamp:str`, `access_token:str`, `client_pub_key:str`, `client_pub_key_type:str`, `linking_authblob:str` |
| `GetAccountEmailStateQuery` | Query | Ayarlar rozetinin "dikkat gerekli" gösterip göstermeyeceğine karar vermek için hesap e-postası durumunu okur. | `unknown` |
| `GetAccountEmailsOptInQuery` | Query | `unknown` | `unknown` |
| `GetAgeExperience` | Query | Okur: Get Age Experience | `unused:str`, `input:str` |
| `GetAutoConfConfidenceChallenge` | Query | Okur: Get Auto Conf Confidence Challenge | `autoconf_cf_last_ping:str` |
| `GetCacheableUnlinkedDataBundle` | Query | Okur: Get Cacheable Unlinked Data Bundle | `timestamp_sec:str`, `request_context:str`, `wa_name:str`, `wa_rpc_session_id:str` |
| `GetDsbInfo` | Query | Okur: Get Dsb Info | `entity_id:str`, `input:str` |
| `GetDynamicRegistrationUpsells` | Query | Okur: Get Dynamic Registration Upsells | `unknown` |
| `GetInviteInfo` | Query | Okur: Get Invite Info | `code:str` |
| `GetPreRegGroupAddRequestsQuery` | Query | Okur: Get Pre Reg Group Add Requests | `unknown` |
| `GetPreRegGroupSetupQuery` | Query | `unknown` | `unknown` |
| `GetPrivacyContactListQuery` | Query | Okur: Get Privacy Contact List | `category:str`, `dhash:str`, `privacy_contact_list_type:str`, `input:str` |
| `GetPrivacySettingsQuery` | Query | Okur: Get Privacy Settings | `privacy_features:str` |
| `GetRegMethodsInfoQuery` | Query | `unknown` | `unknown` |
| `GetRegistrationUpsells` | Query | Okur: Get Registration Upsells | `unknown` |
| `GetTextStatusList` | Query | Okur: Get Text Status List | `jid:str`, `last_update_time:str`, `input:str` |
| `GetTrustedDevicesQuery` | Query | Okur: Get Trusted Devices | `device_id:str`, `input:str` |
| `GetTwofaQuery` | Query | Okur: Get Twofa | `device_id:str`, `input:str` |
| `GetUNKUAgeCollectionInfoQuery` | Query | Okur: Get UNKU Age Collection Info | `unknown` |
| `GetUnlinkedDataBundle` | Query | Okur: Get Unlinked Data Bundle | `timestamp_sec:str`, `bundle_type:str`, `request_context:str`, `src_acct_type:str`, `wa_name:str`, `wa_rpc_session_id:str`, `rpc_1_fields:str`, `rpc_2_fields:str` |
| `GetUnpauseWithoutFoaNonce` | `unknown` | `unknown` | `unknown` |
| `GetWaMeLinkQuery` | Query | Okur: Get Wa Me Link | `wa_me_code:str`, `input:str` |
| `GetWaOldResponse` | Query | Okur: Get Wa Old Response | `unknown` |
| `GroupIntegritySignalsQuery` | Query | `unknown` | `unknown` |
| `GroupJoin` | `unknown` | Bir topluluğa bağlı alt gruba katılır; yanıt `XWA2ParticipantSuccess` / `XWA2ParticipantError` taşır. | `unknown` |
| `GroupMembershipRequestUpdate` | `unknown` | `unknown` | `unknown` |
| `GroupRevokeAddRequests` | `unknown` | Ad, bekleyen ekleme isteklerinin geri alındığını düşündürür (`X/0bn` içindeki eski `w:g2` yolunda da bir `add_request` + `revoke` çifti vardır); caller `unknown`. | `unknown` |
| `GroupUpdateParticipantProperty` | `unknown` | Bir grupta katılımcı başına bir özellik ayarlar; bu caller onu bir grubu onaylamak için kullanır (ör. gruba eklendi bildirimi). | `unknown` |
| `GroupsCreateInteropGroup` | Mutation | Yazar: Groups Create Interop Group | `unknown` |
| `GroupsStoreAndSendInvitesSMSMutation` | Mutation | Yazar: Groups Store And Send Invites SMS | `server_sent_sms:bool`, `participants:str`, `entry_point:str`, `is_bundle_invite:str`, `participant:str`, `group_jid:str` |
| `GroupsStoreInvitesSMSMutation` | Mutation | Yazar: Groups Store Invites SMS | `partcipants:str`, `group_jid:str` |
| `HasBusinessIntent` | Query | Okur: Has Business Intent | `input:str` |
| `HasPasswordQuery` | Query | Okur: Has Password | `unknown` |
| `IntegrityFeaturesContextQuery` | Query | Okur: Integrity Features Context | `dhash:str`, `use_case:str`, `integrity_signals:str` |
| `InteropPrivacySettingWithContactListUpdate` | Query | Okur: Interop Privacy Setting With Contact List Update | `contact_list_type:str`, `contacts:str`, `dhash:str`, `feature:str`, `setting:str` |
| `InteropPrivacySettingsQuery` | Query | Okur: Interop Privacy Settings | `feature:str`, `dhash:str`, `interop_privacy_settings_query_input:str`, `input:str` |
| `InteropPrivacySettingsUpdate` | Mutation | Yazar: Interop Privacy Settings Update | `feature:str`, `setting:str`, `input:str` |
| `IplsClientHandshakeInitRequest` | Mutation | Yazar: Ipls Client Handshake Init Request | `session_id:str`, `request_type:str`, `api_version:str` |
| `IplsClientHelloPayload` | Query | Okur: Ipls Client Hello Payload | `native_contacts:str`, `client_hello_payload:str`, `api_version:str` |
| `IplsLidVaultClientHello` | `unknown` | `unknown` | `unknown` |
| `IplsLidVaultHandshakeInit` | `unknown` | `unknown` | `unknown` |
| `IplsdClientHelloV2` | Query | Okur: Iplsd Client Hello V2 | `client_hello_payload:str`, `namespace:str`, `api_version:str` |
| `IplsdClientInitV2` | Query | Okur: Iplsd Client Init V2 | `namespace:str`, `session_id:str`, `request_type:str`, `api_version:str` |
| `JoinMembershipForm` | `unknown` | `unknown` | `unknown` |
| `LeaveInteropGroup` | Query | Okur: Leave Interop Group | `unknown` |
| `LinkedProfilesRemove` | Mutation | Yazar: Linked Profiles Remove | `unknown` |
| `LinkedProfilesSet` | Mutation | Yazar: Linked Profiles Set | `profiles:str`, `algorithm:str`, `nonce:str`, `tag:str`, `version:str`, `encrypted_metadata:str`, `fbid:str`, `user_info:str` |
| `LinkedProfilesUpdate` | Mutation | Yazar: Linked Profiles Update | `unknown` |
| `LogEventInviteCreate` | Mutation | Yazar: Log Event Invite Create | `receiver_pns:str`, `wa_event_id:str`, `entry_point:str`, `event_invite_code:str` |
| `LogServerSentInviteIntent` | Query | Okur: Log Server Sent Invite Intent | `entry_point:str`, `receiver:str`, `create_guest_lid:str`, `create_pending_invite_thread_lid:str`, `is_bundle_invite:str`, `is_pending_message:str`, `proposed_invite_code:str`, `receiver_contact_point_type:str`, `server_send_sms:str`, `input:str` |
| `ManagedAccountAcceptLinkingMutation` | Mutation | Yazar: Managed Account Accept Linking | `linking_token:str`, `pairing_material:str`, `sponsor_pin:str`, `hashed_pin:str` |
| `ManagedAccountAcknowledgeTransitionMutation` | Mutation | `unknown` | `unknown` |
| `ManagedAccountCompleteLinkingMutation` | Mutation | Yazar: Managed Account Complete Linking | `sponsor_jid:str`, `hashed_pin:str`, `sponsor_pin:str` |
| `ManagedAccountGetSponsorAgeVerificationInfoQuery` | Query | Okur: Managed Account Get Sponsor Age Verification Info | `unknown` |
| `ManagedAccountGraduationLinkingQuery` | Query | `unknown` | `unknown` |
| `ManagedAccountGraduationSetAgeExperienceMutation` | Mutation | `unknown` | `unknown` |
| `ManagedAccountInitiateLinkingQuery` | Query | Okur: Managed Account Initiate Linking | `dummy:str`, `input:str` |
| `ManagedAccountQuery` | Query | Okur: Managed Account | `unused:str` |
| `ManagedAccountRevokeLinkingMutation` | Mutation | Yazar: Managed Account Revoke Linking | `jid:str`, `revoked_connections:str`, `input:str` |
| `ManagedAccountSyncActivities` | Query | Okur: Managed Account Sync Activities | `activities:str` |
| `ManagedAccountUpdatePinMutation` | Mutation | Yazar: Managed Account Update Pin | `unknown` |
| `ManagedAccountValidateLinkingQuery` | Query | Okur: Managed Account Validate Linking | `linking_token:str`, `pairing_material:str` |
| `MessageCappingOteRequestMutation` | Mutation | Yazar: Message Capping Ote Request | `message_capping_ote_response:str`, `capping_status:str`, `ote_status:str`, `mv_status:str`, `status:str`, `xwa2_message_capping_ote_request:str`, `subscription_status:str` |
| `MigrateBlocklistLid` | Mutation | Yazar: Migrate Blocklist Lid | `display_name:str`, `guest_name:str`, `pn_jid:str`, `unknown_identifier:str`, `username:str`, `dhash:str`, `blocklist:str`, `dirty_ack:bool`, `identifier:str`, `jid:str` |
| `MobileConfigConsistencyLoggingQuery` | Query | Okur: Mobile Config Consistency Logging | `unknown` |
| `MobileConfigFetchQuery` | Query | Okur: Mobile Config Fetch | `unknown` |
| `MultiAccountRevokeAccount` | Mutation | Yazar: Multi Account Revoke Account | `unknown` |
| `NewsletterAcceptAdminInvite` | Mutation | Yazar: Newsletter Accept Admin Invite | `fetch_followers_count:str`, `jid:str`, `country_codes:str`, `newsletter_id:str`, `limit:str`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_name:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `capability:str`, `exposures:str`, `metrics:str` |
| `NewsletterAdminDemote` | Query | Okur: Newsletter Admin Demote | `fetch_followers_count:str`, `jid:str`, `country_codes:str`, `newsletter_id:str`, `limit:str`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_name:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `capability:str`, `exposures:str`, `metrics:str` |
| `NewsletterAdminInvite` | Query | Okur: Newsletter Admin Invite | `unknown` |
| `NewsletterAdminInviteRevoke` | Mutation | Yazar: Newsletter Admin Invite Revoke | `unknown` |
| `NewsletterAdminMetadataQuery` | Query | Okur: Newsletter Admin Metadata | `unknown` |
| `NewsletterAdminProfileUpdate` | Mutation | Yazar: Newsletter Admin Profile Update | `picture:str`, `admin_profile:str` |
| `NewsletterAdminProfilesQuery` | Query | Okur: Newsletter Admin Profiles | `newsletter_id:str`, `admin_profile_ids:str` |
| `NewsletterBlockUser` | Query | Okur: Newsletter Block User | `unknown` |
| `NewsletterChangeOwner` | Query | Okur: Newsletter Change Owner | `unknown` |
| `NewsletterChangeWamoSub` | Query | Okur: Newsletter Change Wamo Sub | `unknown` |
| `NewsletterCounterDecrement` | `unknown` | `unknown` | `unknown` |
| `NewsletterCounterIncrement` | `unknown` | `unknown` | `unknown` |
| `NewsletterCreate` | Mutation | Yazar: Newsletter Create | `fetch_viewer_metadata:str`, `fetch_image:str`, `fetch_preview:str`, `fetch_state:str`, `fetch_followers_count:str`, `description:str`, `picture:str`, `fetch_name:str`, `fetch_verification:str`, `newsletter_input:str` |
| `NewsletterCreateReportAppeal` | Mutation | Yazar: Newsletter Create Report Appeal | `report_id:str`, `reason:str` |
| `NewsletterCreateVerified` | Mutation | Yazar: Newsletter Create Verified | `fetch_followers_count:str`, `fetch_name:str`, `fetch_verification:str`, `description:str`, `picture:str`, `metadata:str`, `newsletter_input:str` |
| `NewsletterDelete` | Mutation | Yazar: Newsletter Delete | `newsletter_id:str` |
| `NewsletterDirectoryCategoryPreview` | Query | Okur: Newsletter Directory Category Preview | `fetch_state:bool`, `fetch_creation_time:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:bool` |
| `NewsletterDirectoryList` | Query | Okur: Newsletter Directory List | `categories:str`, `country_codes:str`, `fetch_state:bool`, `fetch_creation_time:bool`, `fetch_refresh_after_interval:bool`, `fetch_pinned_messages:bool`, `filters:str`, `limit:str`, `start_cursor:str`, `use_personalization:str`, `view:str`, `session_fields:str`, `input:str` |
| `NewsletterDirectorySearch` | Query | Okur: Newsletter Directory Search | `search_text:str`, `categories:str`, `limit:int`, `start_cursor:str`, `fetch_state:bool`, `fetch_creation_time:str`, `fetch_refresh_after_interval:bool`, `fetch_pinned_messages:bool`, `session_fields:str` |
| `NewsletterDisableWamoSub` | Mutation | Yazar: Newsletter Disable Wamo Sub | `unknown` |
| `NewsletterEnableWamoSub` | Mutation | Yazar: Newsletter Enable Wamo Sub | `unknown` |
| `NewsletterEnforcementAlertStates` | Query | Okur: Newsletter Enforcement Alert States | `unknown` |
| `NewsletterEnforcements` | Query | Okur: Newsletter Enforcements | `channel_id:str`, `locale:str` |
| `NewsletterFollowers` | Query | Okur: Newsletter Followers | `newsletter_id:str`, `count:str` |
| `NewsletterFollowing` | Query | Okur: Newsletter Following | `fetch_name:str`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_verification:str`, `fetch_followers_count:str` |
| `NewsletterHide` | Query | Okur: Newsletter Hide | `unknown` |
| `NewsletterInsights` | Query | Okur: Newsletter Insights | `fetch_followers_count:str`, `fetch_name:str`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str`, `fetch_viewer_metadata:bool`, `fetch_image:str`, `fetch_preview:str`, `fetch_state:str`, `capability:str`, `exposures:str`, `limit:str`, `metrics:str` |
| `NewsletterJoin` | Query | Okur: Newsletter Join | `entry_point:str`, `record:str`, `recipient_account_id:str`, `sessions:str`, `jid:str`, `fetch_and_validate_vname:str`, `call_offer:str`, `request_bottom_sheet_fragment:str` |
| `NewsletterLabelAiContent` | Query | Okur: Newsletter Label Ai Content | `server_id:str`, `message_type:str` |
| `NewsletterLabelPaidPartnership` | Query | Okur: Newsletter Label Paid Partnership | `server_id:str`, `message_type:str` |
| `NewsletterLeave` | Query | Okur: Newsletter Leave | `entry_point:str`, `record:str`, `recipient_account_id:str`, `sessions:str`, `jid:str`, `fetch_and_validate_vname:str`, `call_offer:str`, `request_bottom_sheet_fragment:str` |
| `NewsletterLinkPreviewCheck` | Mutation | Yazar: Newsletter Link Preview Check | `url_domains:str` |
| `NewsletterLogExposures` | Query | Okur: Newsletter Log Exposures | `fetch_viewer_metadata:bool`, `capability:str`, `exposures:str`, `newsletter_id:str` |
| `NewsletterMetadata` | Query | Okur: Newsletter Metadata | `fetch_viewer_metadata:bool` |
| `NewsletterMetadataUpdate` | Mutation | Yazar: Newsletter Metadata Update | `fetch_viewer_metadata:str`, `fetch_image:bool`, `fetch_preview:bool`, `fetch_state:bool`, `fetch_name:bool`, `newsletter_id:str`, `description:str`, `picture:str`, `admin_profiles_enabled:str`, `reaction_codes:str`, `settings:str`, `fetch_verification:str`, `fetch_followers_count:str`, `updates:str` |
| `NewsletterPinMessages` | Mutation | Yazar: Newsletter Pin Messages | `message_ids:str` |
| `NewsletterPollVoterList` | Query | Okur: Newsletter Poll Voter List | `jid:str`, `vote_hash:str`, `limit:str` |
| `NewsletterQuestionResponseStateUpdate` | Mutation | Yazar: Newsletter Question Response State Update | `state:str` |
| `NewsletterReactionSendersList` | Query | Okur: Newsletter Reaction Senders List | `server_id:str` |
| `NewsletterRecommended` | Query | Okur: Newsletter Recommended | `fetch_refresh_after_interval:str` |
| `NewsletterSimilar` | Query | Okur: Newsletter Similar | `country_codes:str`, `newsletter_id:str`, `limit:int`, `use_personalization:str`, `fetch_state:str`, `fetch_creation_time:str`, `fetch_description:str`, `fetch_invite:bool`, `fetch_handle:str`, `fetch_followers_count:str`, `fetch_verification:bool`, `fetch_wamo_sub:str`, `fetch_status_metadata:str`, `fetch_refresh_after_interval:str`, `fetch_pinned_messages:str` |
| `NewsletterUnhide` | Query | Okur: Newsletter Unhide | `unknown` |
| `NewsletterUnpinMessages` | Query | Okur: Newsletter Unpin Messages | `message_ids:str` |
| `NewsletterUpdateUserSetting` | Mutation | Yazar: Newsletter Update User Setting | `pref_contact_picker_tooltip_shown_count:str`, `newsletter_id:str` |
| `NewsletterUpdateVerification` | Mutation | Yazar: Newsletter Update Verification | `fetch_followers_count:bool`, `jid:str`, `fetch_name:str`, `fetch_verification:str`, `description:str`, `picture:str`, `updated_verification:str`, `updated_metadata:str`, `update_verification_input:str` |
| `NewsletterUserReports` | Query | Okur: Newsletter User Reports | `locale:str` |
| `NewslettersAdminCapabilitiesQuery` | Query | Okur: Newsletters Admin Capabilities | `unknown` |
| `NotifyPushName` | Query | Okur: Notify Push Name | `participants:str`, `group_jid:str` |
| `OhaiKeyConfigQuery` | Query | Okur: Ohai Key Config | `unknown` |
| `OrgSendEmailCode` | Mutation | Yazar: sendet einen Email-OTP-Code für die Org-Join-E-Mail-Verifizierung. | `unknown` |
| `OrgVerifyEmailCode` | Mutation | Yazar: verifiziert den per `OrgSendEmailCode` versandten OTP-Code. | `unknown` |
| `PasskeyDeleteMutation` | Mutation | Yazar: Passkey Delete | `credential_ids:str` |
| `PasskeyExistResponseQuery` | Query | Okur: Passkey Exist Response | `unknown` |
| `PasskeyListExistResponseQuery` | Query | Okur: Passkey List Exist Response | `unknown` |
| `PasskeyRequestChallengeMutation` | Mutation | Yazar: Passkey Request Challenge | `unknown` |
| `PasskeyVerifyChallengeMutation` | Mutation | Yazar: Passkey Verify Challenge | `unknown` |
| `PathfinderUnsamplingConfigQuery` | Query | Okur: Pathfinder Unsampling Config | `unknown` |
| `PaymentsIsAccountRecoverable` | Query | Okur: Payments Is Account Recoverable | `unknown` |
| `PaymentsPasskeyAuthChallengeMutation` | Mutation | Yazar: Payments Passkey Auth Challenge | `unknown` |
| `PaymentsPasskeyCleanupMutation` | Mutation | Yazar: Payments Passkey Cleanup | `unknown` |
| `PaymentsPasskeyEnrollChallengeMutation` | Mutation | Yazar: Payments Passkey Enroll Challenge | `unknown` |
| `PaymentsPasskeyEnrollVerifyMutation` | Mutation | Yazar: Payments Passkey Enroll Verify | `public_key_credential:str` |
| `PaymentsPasskeyHasCredential` | Query | Okur: Payments Passkey Has Credential | `unknown` |
| `PaymentsPasskeyRegisterFinishMutation` | Mutation | Yazar: Payments Passkey Register Finish | `public_key_credential:str` |
| `PaymentsPasskeyToggleChallengeMutation` | Mutation | Yazar: Payments Passkey Toggle Challenge | `unknown` |
| `PaymentsPasskeyToggleCleanupMutation` | Mutation | Yazar: Payments Passkey Toggle Cleanup | `unknown` |
| `PaymentsPasskeyToggleOffMutation` | Mutation | Yazar: Payments Passkey Toggle Off | `credential:str` |
| `PaymentsPasskeyToggleOnMutation` | Mutation | Yazar: Payments Passkey Toggle On | `unknown` |
| `PnSharingPhoneNumberFetch` | Query | Okur: Pn Sharing Phone Number Fetch | `unknown` |
| `PrimaryContactsFullSyncMutation` | Mutation | Yazar: Primary Contacts Full Sync | `last:bool`, `page_index:int`, `session_id:str`, `context:str`, `primary_contacts:str`, `cursor:str`, `input:str` |
| `ProfilePictureMutation` | Mutation | Yazar: Profile Picture | `picture_binary:str`, `profile_picture_set_input:str` |
| `QRCodeScan` | Query | Okur: QR Code Scan | `code:str` |
| `QueryBatchGetGroups` | Query | Okur: Batch Get Groups | `group_jid:str`, `query_context:str`, `groups:str`, `request_context:str` |
| `QueryCommunityParticipantCount` | Query | Okur: Community Participant Count | `unknown` |
| `QueryCommunityParticipants` | Query | Bir topluluğa bağlı grupların katılımcı JID'lerini listeler. | `unknown` |
| `QueryGroupInfo` | Query | Okur: Group Info | `group_jid:str`, `query_context:str`, `input:str` |
| `QueryGroupInfoByCode` | Query | Okur: Group Info By Code | `invite_code:str`, `query_context:str`, `get:str`, `input:str` |
| `QueryGroupRootKey` | Query | `unknown` | `unknown` |
| `QueryInteropGroupInfo` | Query | Okur: Interop Group Info | `gid:str`, `group_input:str` |
| `QueryInviteLink` | Query | Okur: Invite Link | `group_id:str`, `query_context:str`, `group_input:str` |
| `QueryLinkedGroupInfo` | Query | Okur: Linked Group Info | `group_jid:str`, `sub_group_jid_hint:str`, `query_context:str`, `input:str` |
| `QueryMembershipApprovalRequests` | Query | `unknown` | `unknown` |
| `QueryMembershipForm` | Query | `unknown` | `unknown` |
| `QueryMembershipFormRequests` | Query | `unknown` | `unknown` |
| `QueryOnlineStatusFromPDP` | Query | Okur: Online Status From PDP | `tc_token:str`, `online_status_input:str`, `jid:str` |
| `QueryOnlineStatusLastSeenFromPDP` | Query | Okur: Online Status Last Seen From PDP | `tc_token:str`, `online_or_last_status_input:str`, `last_active_filter:str`, `jid:str`, `input:str` |
| `QueryParticipatingGroups` | Query | Okur: Participating Groups | `input:str` |
| `QuerySubgroupParticipantCount` | Query | Okur: Subgroup Participant Count | `unknown` |
| `QuerySubgroups` | Query | Okur: Subgroups | `group_input:str` |
| `QuerySuggestedGroups` | Query | Okur: Suggested Groups | `group_input:str` |
| `RegAccountTransferVerifyTokenMutation` | Mutation | Yazar: Reg Account Transfer Verify Token | `token:str`, `input:str` |
| `RegistrationDynamicUpsellShown` | Query | Okur: Registration Dynamic Upsell Shown | `input:str` |
| `RegistrationPasskeyClear` | Query | Okur: Registration Passkey Clear | `unknown` |
| `RegistrationPasskeyDisableMutation` | Mutation | Yazar: Registration Passkey Disable | `unknown` |
| `RegistrationPasskeyEnableMutation` | Mutation | Yazar: Registration Passkey Enable | `credential:str` |
| `RegistrationPasskeyFinishRegisterMutation` | Mutation | Yazar: Registration Passkey Finish Register | `credential:str`, `key_attestation:str` |
| `RegistrationPasskeyStartRegisterMutation` | Mutation | Yazar: Registration Passkey Start Register | `xwa2_passkey_start_register:str` |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | Mutation | Yazar: Registration Passkey Update Client Encryption Status | `credential:str`, `status:str` |
| `RegistrationUpsellShown` | Query | Okur: Registration Upsell Shown | `unknown` |
| `ReminderCreate` | Mutation | Yazar: Reminder Create | `timestamp_s:str` |
| `ReminderDelete` | Mutation | Yazar: Reminder Delete | `reminder_id:str` |
| `RemoveAccountReachoutTimelock` | Mutation | Yazar: Remove Account Reachout Timelock | `unknown` |
| `RemoveGroupParticipants` | `unknown` | Bir gruptan veya topluluktan üyeleri çıkarır (yönetici çıkarma yolu). | `unknown` |
| `ReportSimStatus` | Query | Okur: Report Sim Status | `sim_status:str`, `action:str`, `xwa2_report_sim_status:str` |
| `RequestPeerLogsUploadForBugMutation` | Mutation | Yazar: Request Peer Logs Upload For Bug | `bug_id:str`, `participant_ids:str`, `reporter_id:str`, `up_to_timestamp_secs:int` |
| `SelfContactsQuery` | Query | Okur: Self Contacts | `include_lid_info:bool`, `include_encrypted_metadata_v2:bool`, `include_interop_contacts:bool`, `cursor:str`, `context:str`, `telemetry:str`, `batch_size:str`, `xwa2_fetch_wa_users:str` |
| `SendPreRegGroupInvitesMutation` | Mutation | `unknown` | `unknown` |
| `SetAccountEmailsOptInMutation` | Mutation | `unknown` | `unknown` |
| `SetAgeExperienceMutation` | Mutation | Yazar: Set Age Experience | `age_experience:str`, `input:str` |
| `SetGroupProperty` | Mutation | Yazar: Set Group Property | `member_share_group_history_mode:str`, `input:str`, `member_add_mode:str`, `membership_approval_mode_enabled:bool`, `member_link_mode:str`, `group_id:str`, `subject:str`, `limit_sharing_enabled:str`, `limit_sharing_trigger:str`, `limit_sharing:str`, `description:str`, `previous_id:str` |
| `SetGroupResetInviteLink` | Mutation | Yazar: Set Group Reset Invite Link | `group_id:str`, `query_context:str`, `group_input:str`, `group_jid:str`, `max_use:str`, `seconds_for_expiry:str` |
| `SetPasswordMutation` | Mutation | Yazar: Set Password | `unknown` |
| `SetPrivacySettingMutation` | Mutation | Yazar: Set Privacy Setting | `feature:str`, `setting:str` |
| `SetTwofaMutation` | Mutation | Yazar: Set Twofa | `twofa_enabled:str`, `device_id:str`, `input:str` |
| `SetWamoUserIdVersion` | Mutation | Yazar: Set Wamo User Id Version | `version:str` |
| `SideContactsFullSyncMutation` | Mutation | Yazar: Side Contacts Full Sync | `last:bool`, `page_index:int`, `session_id:str`, `context:str`, `side_contacts:str`, `cursor:str`, `input:str` |
| `StartChatContextIntegrityQuery` | Query | Okur: Start Chat Context Integrity | `xwa2_fetch_wa_users:str`, `is_sender_suspicious:int`, `is_sender_new_account:int`, `jid:str`, `created_ts:str`, `start_chat_trust_signals:str`, `dhash:str`, `use_case:str`, `integrity_signals:str`, `integrity_signals_info:str`, `is_new_account:str`, `is_suspicious_start_chat:str` |
| `SubmitAge` | Mutation | Yazar: Submit Age | `year:str`, `day:str`, `month:str`, `over18:str`, `dob:str`, `input:str` |
| `SuggestedContactsV2` | Query | Okur: Suggested Contacts V2 | `input:str` |
| `SuggestedInviteContacts` | `unknown` | phone_numbers listesi gönderen (input değişkeni) ve davet edilecek önerilen kişileri döndüren sorgu; invite-chaining özelliğini destekler. | `unknown` |
| `TeeChatParticipationGenerateToken` | Mutation | Yazar: Tee Chat Participation Generate Token | `tier:str`, `request:str` |
| `TosSetResult` | Mutation | Yazar: Tos Set Result | `notice_stage:str`, `dependent_id:str` |
| `UntrustTrustedDeviceMutation` | Mutation | Yazar: Untrust Trusted Device | `device_id:str`, `reason:str`, `input:str` |
| `UpdateCommunityOwner` | Mutation | Yazar: Update Community Owner | `new_role:str`, `group_id:str`, `role_updates:str`, `user_jid:str` |
| `UpdatePrivacyContactListMutation` | Mutation | Yazar: Update Privacy Contact List | `unknown` |
| `UpdateTextStatus` | Mutation | Yazar: Update Text Status | `text:str`, `content:str`, `emoji:str`, `ephemeral_duration_sec:str`, `text_status_input:str` |
| `UpdateUserStatus` | Mutation | Yazar: Update User Status | `unknown` |
| `UpiOnboardingSendOtpMutation` | Mutation | Yazar: Upi Onboarding Send Otp | `skip_saga_copy:str`, `saga_copy:str`, `user_id:str`, `auth_token:str`, `account_type:str`, `app_source:str`, `account_source:str`, `language:str`, `locale:str`, `connection_acquisition_start:str`, `connection_acquisition_end:str`, `response_headers_received:str` |
| `UpiOnboardingVerifyOtpQuery` | Query | Okur: Upi Onboarding Verify Otp | `unknown` |
| `UserCountryCodeGet` | Query | Okur: User Country Code Get | `input:str` |
| `UsernameCheck` | Query | Okur: Username Check | `username:str`, `include_suggestions:bool`, `source:str`, `session_id:str` |
| `UsernameCheckMulti` | Query | Okur: Username Check Multi | `usernames:str` |
| `UsernameGet` | Query | Okur: Username Get | `unknown` |
| `UsernameGetRecommendationsQuery` | Query | Okur: Username Get Recommendations | `unknown` |
| `UsernamePhoneNumberPrivacyGetQuery` | Query | Okur: aktuellen Stand aller 3 Telefonnummer-Audienz-Listen (`allow_list`/ | `unknown` |
| `UsernamePhoneNumberPrivacyUpdateMutation` | Mutation | Yazar: Telefonnummer-Sichtbarkeits-Audienz (wer meine Nummer sehen darf). | `unknown` |
| `UsernamePinSet` | Mutation | Yazar: Username Pin Set | `pin:str` |
| `UsernameSet` | Mutation | Yazar: Username Set | `username:str`, `reserved:bool`, `session_id:str`, `source:str`, `pin:str` |
| `UsyncQuery` | Query | Okur: Usync | `include_lid:bool`, `include_linked_profiles:bool`, `version:int`, `timestamp:str`, `access_token:str`, `ping_interval:int`, `context:str`, `telemetry:str`, `common_group:str`, `include_about_status:bool`, `dhash:str`, `about_status:str`, `client_known_username:str`, `include_username:bool`, `include_reachability:bool`, `include_picture:bool`, `include_biz:str`, `include_ddm:bool`, `include_devices:bool`, `include_orgs:bool` |
| `ValidateVerifierConfidence` | Query | Okur: Validate Verifier Confidence | `unknown` |
| `VpcDecideConsent` | `unknown` | Sponsorun (ebeveyn/vasi) bir token ve scopes listesi kullanarak doğrulanabilir ebeveyn onayı isteğine ilişkin kararını (action, muhtemelen onay veya ret) gönderdiği mutation. VPC (Verifiable Parental Consent, program INDIA_DPDP) akışının parçasıdır. | `unknown` |
| `VpcRedeemConsent` | `unknown` | Bir sponsorun aldığı onay token'ını kullanan (action REDEEM) ve böylece VPC onayının doğrulanıp kullanılabilmesini sağlayan mutation. Bir subject ile bir onay döndürür (VpcRedeemedConsent, VpcConsent ve VpcConsentSubject'i tutar). | `unknown` |
| `VpcRequestConsent` | `unknown` | Genç/çocuk hesabının (isteyen) adı belirtilmiş bir alıcıdan (sponsor) INDIA_DPDP programı kapsamında doğrulanabilir ebeveyn onayı istediği mutation. Action REQUEST'tir ve çağrı genç QR-kod akışından yapılır. | `unknown` |
| `WABinaryDemoQuery` | Query | Okur: WA Binary Demo | `unknown` |
| `WWWCreateAccessToken` | Mutation | Yazar: WWW Create Access Token | `timestamp:str`, `password:str`, `encrypted_password:str`, `encrypted_fbid:str`, `use_case:str`, `request_id:str`, `registration_trace_id:str` |
| `WWWCreateUser` | Mutation | Yazar: WWW Create User | `timestamp:str`, `password:str`, `encrypted_password:str`, `use_case:str` |
| `WWWDeleteUser` | Mutation | Yazar: WWW Delete User | `timestamp:str`, `use_case:str`, `reason:str` |
| `WWWExchangeNonceForAccessToken` | Query | Okur: WWW Exchange Nonce For Access Token | `version:int`, `timestamp:str`, `password:str`, `nonce:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str`, `encrypted_password:str`, `input:str` |
| `WWWGetCertificates` | Query | Okur: WWW Get Certificates | `request_time:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str` |
| `WWWGetNonceForCompanionDevice` | Query | Okur: WWW Get Nonce For Companion Device | `device_id:str`, `fbid:str`, `nonce_encryption_key:str`, `encrypted_password:str`, `request_id:str`, `registration_trace_id:str`, `input:str` |
| `WWWTradeNonceForAccessTokens` | Query | Okur: WWW Trade Nonce For Access Tokens | `nonce:str`, `client_pub_key:str`, `request_id:str`, `registration_trace_id:str`, `input:str` |
| `WWWTriggerAcountRecovery` | Mutation | Yazar: WWW Trigger Acount Recovery | `nonce_encryption_key:str`, `use_case:str`, `registration_trace_id:str`, `request_id:str`, `input:str` |
| `WWWValidateCanonicalUser` | Query | Okur: WWW Validate Canonical User | `fbid:str`, `encrypted_password:str`, `input:str` |
| `WamoAfsAgeCollection` | Query | Okur: Wamo Afs Age Collection | `unknown` |
| `WamoAssetCollection` | Query | Okur: Wamo Asset Collection | `unknown` |
| `WamoFetchAdhocNoticeById` | Query | Okur: Wamo Fetch Adhoc Notice By Id | `notice_id:str`, `dependent_id:str`, `input:str` |
| `WamoFetchIdentityToken` | Query | Okur: Wamo Fetch Identity Token | `unknown` |
| `WamoSubGetComplianceInfo` | Query | Okur: Wamo Sub Get Compliance Info | `unknown` |
| `WamoUserIdVersion` | Query | Okur: Wamo User Id Version | `unknown` |
| `XWA2MessageCappingInfoQuery` | Query | Okur: XWA2 Message Capping Info | `fail_to_ack_stanza:str`, `has_new_community_admin_dialog_been_acknowledged:int`, `spam_detection:int`, `unacked_count_:str`, `call_stanza_drop:str`, `draft_message_reminder:str` |

---

## 6. İndirmeler

Bu rapordaki her işlemin makine tarafından okunabilir dışa aktarımı (`Tools/docs-export/gen_doc_ids_download.py` ile üretilir), 647 satır.

| Dosya | Biçim | Satır |
|---|---|---|
| [doc_ids-2.27.2.2.json](/downloads/graphql/doc_ids-2.27.2.2.json) | JSON: `meta` + `operations[]` (`variables` nesne olarak, `variables_src` liste olarak) | 647 |
| [doc_ids-2.27.2.2.csv](/downloads/graphql/doc_ids-2.27.2.2.csv) | CSV, başlık satırı; `variables` `name:type;name:type` olarak, `variables_src` boru karakteriyle birleştirilmiş | 647 |

`system` başına satırlar: `mex` 260, `www` 288, `facebook-schema` 17, `wamo` 22, `whatsapp-schema` 57, `whatsapp-schema-copied` 3. `whatsapp-schema-copied` = `_copied` Bloks işlemleri (§2.6.2): sayısal `doc_id` yok, yalnızca hash'ten türetilen `client_doc_id`. `whatsapp-client-persist`, `whatsapp-schema` ile aynı varlıktır ve tekrarlanmaz.

| Sütun | Katman | Anlam |
|---|---|---|
| `system`, `operation`, `doc_id`, `client_doc_id` | `found` | 2.27.2.2'nin gönderilen `*_client_persist_ids.json` / `client_persist.json` varlığından okundu; canlı bir sunucuda asla `tested` değil |
| `first_seen`, `in_business` | `found` | research archive'deki en eski tutulan anlık görüntü (2.26.34.4 en eskisidir, yani "en azından o zamandan beri mevcut" anlamına gelir); Business 2.27.2.2 varlığında bulunma (`_copied` için boş) |
| `kind`, `kind_tier` | `inferred` / `unknown` | Query / Mutation / Subscription, bkz. §5 |
| `function`, `function_tier`, `function_basis` | `inferred` / `unknown` | `caller-trace` (bir `found` caller'ın okunması) veya `name` (yalnızca addan etiket), bkz. §5 |
| `variables`, `variables_tier`, `variables_build`, `variables_src` | `found` / `unknown` | `variables_build` sürümünün APK çağrı noktasında kurtarılan istek değişkenleri (obfuscated sınıf yolu `variables_src` içinde); `unknown` = çağrı noktası bulunamadı |

Yanıt şekilleri hemen her işlem için `unknown`'dır ve dışa aktarıma dahil değildir. Bir ID uygulama sürümleri arasında rotate edilebilir (§4): kullanılan sürüm için dosyayı yeniden çekin.

---

## Bakım

Bu sayfa, research archive deposundaki `Tools/docs-export/gen_graphql_page.py` tarafından `Querys/<catalog>/research/<version>/*.json` (doc_id'ler, sayılar, farklar), `Querys/<catalog>/*.md` (kategori ataması), `Querys/<catalog>/guides/*.md` ve `Querys/<catalog>/info.md` (tür, işlev), `Querys/graphql-op-variables-*.json` (değişkenler) ve varsa açılmış Business APK varlıklarından (§3.2) üretilir. §6 indirmeleri `gen_doc_ids_download.py` ile gelir (`site-extra/downloads/graphql/`). El ile düzenlemek yerine bir research archive yenilemesinden sonra ikisini de yeniden üretin.
