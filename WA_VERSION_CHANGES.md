# WhatsApp Version-to-Version Changes — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Per-build change log of the Android app (consumer `com.whatsapp`, Business `com.whatsapp.w4b`) from 2.26.41.6 through 2.26.45.10 to 2.27.2.2, new and removed packages, feature clusters, proto deltas, GraphQL/MEX `doc_id` changes, native-lib set changes, build/signing/channel facts, superseded claims, limits

---

## 1. Overview

This report logs what changed **in the app** between analysed builds. It is not the log of this repo (`CHANGELOG.md`). Each row is `found` unless tagged; older evidence keeps its own version tag. All analysis is static; nothing is `tested` against a live server.

| Build | Package | versionCode | Role in this log | Evidence base |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | predecessor of 41.6 (APK not on disk) | committed 38.10 proto/MEX evidence only |
| **2.26.41.6** | consumer | `unknown` (not recorded) | baseline of this report; diffed against 2.26.36.1 on disk | apktool/smali tree, research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (not recorded) | second step | apktool tree + surviving 41.6 smali tree |
| 2.26.45.7 | Business | `unknown` (not recorded) | Business pair of 45.10 | apktool tree |
| 2.26.47.6 | consumer | `unknown` (not recorded) | bridge (MEX, proto, libs only) | `client_persist_ids`, superpack index |
| 2.26.48.10 | consumer | 264801000 | bridge | Play beta bundle `.apks` |
| 2.26.49.6 | consumer | 264900606 | previous baseline of 2.27.2.2 | Play beta bundle `.apks` |
| 2.26.49.5 | Business | `unknown` (not recorded) | Business pair of 49.6 | proto + `mex` asset |
| **2.27.2.2** | consumer + Business | 270200200 (both) | current target | apktool trees; `minSdkVersion` 23, `targetSdkVersion` 37 in both `apktool.yml` (checked here) |

Builds 2.26.42.x to 2.26.44.x and 2.26.46.x were never analysed; the 41.6 to 45.10 and 45.10 to 47.6 hops each span unseen releases (`found`, research archive diff notes), so rotation counts there are larger than a single-release bump would give.

### 1.1 Metrics per build

| Metric | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `com.whatsapp.*` package dirs | `unknown` | 1847 | 1945 | n/a | n/a | n/a | not diffed |
| Proto message classes | 1052 | 1061 | 1089 | 849 (artifact) | 969 (artifact) | 1087 | 1102 |
| Proto enums extracted | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| `mex` ops | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| `www` ops | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| `facebook-schema` ops | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| `wamo` ops | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| `whatsapp-schema` ops (+3 `_copied` Bloks) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Native libs shipped | `unknown` | 81 | 84 | 85 (47.5 pack) | `unknown` | 84 | 89 |
| WAM daily numeric slots | n/a | 218 | 318 | n/a | n/a | n/a | not diffed |

- Proto counts at 47.6 and 48.10 are decompile-gap artifacts of the then-current jadx pipeline, not real removals or additions; do not chain deltas through them (`found`, research archive `NOTE.md`). 49.6 and 2.27.2.2 are smali-based extractions (`protoc` OK), so the 1089 to 1087 step from 45.10 to 49.6 compares two methods and is `inferred` as noise.
- Native-lib count 85 at 47.5 against 84 at 49.6 is not itemised in the research archive (U19).
- 2.27.2.2 Business: 971 proto messages, 256 enums (Business 49.5: 959 messages).

### 1.2 What did not change

| Area | Build span | Result | Tier |
|---|---|---|---|
| Binary-node codec tag table and dictionary | 41.6 to 45.10 | byte-identical; only class names shifted | `found` |
| Superpack container (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`, header version 129) | 41.6 to 45.10 | identical layout; record count 81 to 84 comes only from the lib-set change | `found` |
| Message-stanza-extension vocabulary | 41.6 to 45.10 | unchanged except one unresolved string (U9) | `found` |
| APK signing lineage | 48.10 to 2.27.2.2 | same certificate digests, same Google source stamp (section 6) | `found` |
| Spot-checked message types (`requestLocationMessage`, `eventInviteMessage`, newsletter admin types, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6 to 45.10 | unchanged | `found` |
| `wamo` operation set | 38.10 to 2.27.2.2 | 22 ops in every build; only `doc_id` rotations | `found` |

---

## 2. 2.26.38.10 to 2.26.41.6 (baseline build)

Diff baseline on disk was 2.26.36.1; 38.10 attribution is `inferred` from committed 38.10 evidence (U3). Source: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Headline counts (36.1 to 41.6, `found`)

| Item | Value |
|---|---|
| New `com.whatsapp.*` smali package dirs | 206 |
| Manifest activities | 813 to 861 (+84 new names, 36 removed; about 35 removals are the settings package refactor, not deletions) |
| Manifest other | +1 provider, +1 receiver, +3 services (one relocated), +3 `uses-permission`, +1 declared `<permission>`, +2 `<meta-data>` |
| New / removed `strings.xml` keys | 2015 / 582 |
| New `assets/` entries | 2 (`vmvnc`, `api_key.txt`; the key file was not read) |
| AB-prop boolean gate bank `u1` | 564 to 575 (+11); `u2` 20744 to 20785; `u4` 69 to 72; `u6` 34 to 35 (gate names `unknown`, numeric ids only) |

### 2.2 New feature clusters

| Cluster | Packages / surface | Wire and reachability | Tier |
|---|---|---|---|
| Hatch / Muse agent + agent-browser VM | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; Noise-gateway carrier, AMD SEV-SNP attestation, `hatch-api.meta.ai` control plane, noVNC stream | separate attested transport, not reachable by a third-party client; framework predates 41.6 (present in 38.10 evidence), transport build-out new here | `found` (packages, manifest), `inferred` (origin build) |
| Usernames | `infra.usernames`, `.revocation` | `w:mex` ops: availability, suggestion, revocation | `found` |
| Password / passkey / 2SV / trust-device revamp | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | UI refactor over unchanged wire (password = OPAQUE, passkey = FIDO2); OAuth linking = WhatsApp as IdP for partners | `found` (UI), `inferred` (wire unchanged) |
| Meta Saves | `metasaves.*` | FOA persisted queries over the WAFFLE bridge, not plain MEX | `found` |
| Connection requests | `connectionrequests.*` | request-to-connect over the FOA bridge | `found` |
| 3P interop groups | `interopui.migration`; 7 interop MEX ops | `@interop` JIDs; wire surface unchanged from the 2.26.26.4 snapshot | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (field 122) grew to 13 fields, new `status` (13); 16 `www` event ops | `found` |
| Channel migration + scheduling | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; scheduled-message stanza | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (research archive deep note, not re-checked) | `found` (per research archive) |
| Labyrinth backup | `labyrinth`, `labyrinth.sync` | 4 `www` Labyrinth ops; crypto native (`labyrinth_wa_jni`) | `found`; origin `inferred` at or before 38.10 |
| Codec avatar calling | `calling.codecavatar` | reuses `extension` call actions 79/81; hardware-gated | `found` (package), `inferred` (mechanism) |
| Brazil Pix | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` is appointment booking | `found` |
| Amazon Device Messaging push | `infra.push.adm`; receiver `AdmMessageReceiver`; permission `com.amazon.device.messaging.permission.RECEIVE` | push transport only | `found` |
| Live dictation / transcription | `conversation.composer.livedictation.*`, `speechrecognition` | on-device ML | `found` |
| Priority inbox, contacts hub, account switcher | `priorityinbox`, `contactshub`, `switcher.binding` | client-local | `found` (packages), `inferred` (scope) |
| Sound stickers, fun stickers | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 already existed in 38.10, not a 41.6 add | `found` |
| Meta AI editor / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | server GenAI | `found` (packages) |
| Misc | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (Meta promo eligibility, not the WAEnhancer mod), `aura.*`, `orbit` companion, reCAPTCHA at registration, `FamilyAppsCredentialsProvider` | mixed | `found` |

### 2.3 Proto deltas (38.10 to 41.6)

Aggregate (`found`): messages 1052 to 1061 (+9), fields 4864 to 4917 (+53); 965 messages matched, 0 field removals. The per-side add/remove lists are obfuscation churn of colliding small helper types.

| Host | New field(s) | Tier |
|---|---|---|
| `Message` (top-level) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (field), `inferred` (host and type names) |
| CTWA plugin metadata | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (name unrecovered) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| `SyncActionValue`-shaped | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (field), `inferred` (host) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| `EventInviteMessage`-shaped | **13** `status` (enum) | `found` (field), `inferred` (host) |
| Video metadata | **33** `dashManifestUrl` | `found` (field), `inferred` (host) |
| Others | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), gradient-boost tree fields 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (field), `inferred` (host) |

`fileSize` and `thumbnail` are Meta AI agent-context fields, not chat media fields (research archive deep note).

### 2.4 `doc_id` changes (38.10 to 41.6)

| Catalog | Count | Added | Removed (retained as uncertain) | Rotated |
|---|---|---|---|---|
| `mex` | 225 to 227 | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 to 220 | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 Labyrinth ops (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | none | none | 2 / 1 / 3 |

### 2.5 Native libs and signing at 41.6

81 libs in the superpack index (`found`, static index). No signing or channel evidence for this build is recorded in the research archive (U1).

---

## 3. 2.26.41.6 to 2.26.45.10 (Business pair 2.26.45.7)

Source: research archive `Etc/whats-new-2.26.45.10/`. The 41.6 side was rebuilt from its surviving smali tree because its original APK is gone (U4).

### 3.1 Package diff

| Item | Value |
|---|---|
| `com.whatsapp.*` package dirs | 1847 to 1945 (14 dex shards vs 13) |
| New / removed | 142 / 44 (net +98), `found` (directory presence) |
| Removed but not deleted | at least 3 of 4 spot-checked: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (renamed into the `dcpiap/iap/consumer` flow), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` survive as R8-merged classes in the shared obfuscated pool (`found`, string-literal survival) |
| Removed, no evidence either way | about 39 of 44 (U6) |
| Probable restructures | `hatch/computer` superseded by `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions`; `ml` and `ml/v2/scheduler` to new `ml/neural` (`inferred`) |
| Removed, status unknown | `infra/push/adm` (ADM push), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 New feature clusters

| # | Cluster | Packages | Concrete surface | Tier |
|---|---|---|---|---|
| 1 | Hatch/Muse product layer | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | per-connector grant/revoke model; data export, reset, import-memory; tiered paid plans with IAP billing; browser-task history with screenshots; idea cards with `IdeaExecuteRequestWire` | `found` |
| 1a | CVM PIN | `hatch/cvm`, `hatch/cvm/pin`, new `libvesta_client_jni.so` | PIN is the password of an OPAQUE PAKE (+ post-quantum wrap) to `hatch-api.meta.ai/hatch/vesta-auth/*` for CVM device-identity recovery and SEV-SNP chip selection (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`); plain HTTPS, not the attested Noise channel; **not a card vault** (no card, PAN or billing field) | `found` |
| 2 | Phone-number-sharing audiences | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); lists `allow_list`, `contact_exclude_list`, `deny_list`, `none`; `dhash` cache key | `found` |
| 3 | Org accounts | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); invite token via referrer | `found` |
| 4 | In-app purchase / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 new `whatsapp-schema` ops (`IAC*`, `DCP*`); Google Play Billing wrapped by `com.facebook.payments.dcp.xapp`; request fields traced only for `DCPFulfillIAPTransactionsMutation` | `found` |
| 5 | Private Search UI | `privateai/privatesearch`, `searchui/search/psisearch` | bot-chat thread kind `PRIVATE_SEARCH`; query sent as an ordinary outgoing bot message (same mechanism as `WA_META_AI.md`); PSI/TEE compute stays native (`libpsi.so`) | `found` |
| 6 | Per-chat theme sending | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | wallpaper uploaded as E2EE media through the generic upload coordinator; no new proto message or MEX op | `found` (send), host field `unknown` (U11) |
| 7 | Community join approval | `community/product/joinapproval` | communities addressed by group JID; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; new `JoinMembershipForm` (submit side `inferred`) | `found` / `inferred` |
| 8 | Ban-appeal rework | `userban/data`, `userban/signals` | Play Integrity prewarm (`BanAppealPlayIntegrityPrewarmer`) before the `ban_appeal` token submit | `found` |
| 9 | Poll editing UI | `polls/ui/edit` | no new proto field; option add `inferred` to ride `pollAddOptionMessage` (121); rename/remove path `unknown` (U12) | `found` (UI) |
| 10 | Newsletter star count | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, up to 100 message ids per job, WorkManager scheduled) | `found` |
| 11 | Bot message PKI | `bot/infra/message/signature` | `FetchBotPKICRL` (field `crl_name`, CRL cache with `nextUpdate` and backoff); the op already existed in the 41.6 catalog (rotated), only the client package is new | `found` |
| 12 | Meta Pay wallet UI | `payments/mpwwallet` | client UI for the `WaWallet*` ops; no op name captured from the class | `found` (UI) |
| 13 | Teen parental sponsor consent | `vpc/sponsor` | approve, decline, cannot-review fragments; decline starts an account-deletion countdown (`account_deletion_time_ms`); "VPC" expansion `inferred`; network path not traced | `found` (UI) |
| 14 | Consolidated spam-report RPCs | `reportinfra` | `SpamReportRepo` plus one RPC per surface (individual, group, channel-status, event, newsletter, status); send-path literal `unknown` | `found` |
| 15 | Client-local | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | OTP confirm sheet, dual camera capture, parallel transfer decrypt, WAFFLE SSO lifecycle | `found` (read), reachability `unknown` where no op captured |

Orphan sweep: 105 of 142 new packages were not named by the first clustering; four were substantial (rows 11-14), about 100 are UI/infra (`found` names, `inferred` role).

### 3.3 Assets and Business

| Item | Result |
|---|---|
| `assets/vmvnc/` | noVNC client in a WebView; native code owns the socket (Tigon, `Authorization: Bearer <jwt>`) and relays RFB over the `AndroidVncBridge` JS object (`found`); adds mechanism detail, not reachability |
| `assets/versioning/phoenix-features.json` | schema/DSL of a rules engine (`pass`, `choice`, `resource` ids such as `send_fds_iq`, `open_bloks_screen_graphql`), not a flag table (`found`) |
| `npci_otp_rules.json` | India UPI OTP regex rules (`found`) |
| Business 2.26.45.7 vs consumer 45.10 | 4281 vs 3710 smali package paths; 45 Business-only `com/whatsapp/*` roots (away/greeting/quick-reply, labels editing, agent auth, ads creation, Cloud-API coexistence, metabilling); React Native + Fresco stack (88 `com/facebook/react` dirs vs 0 in consumer); 215 Business-only `facebook-schema` ops; identical `mex` and `wamo` catalogs; 5 Business-only libs (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); Business proto not diffed at this build (U22) |

### 3.4 Proto (41.6 to 45.10)

| Metric | 41.6 | 45.10 |
|---|---:|---:|
| Messages | 1061 | 1089 (+28) |
| Fields | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Parse failures | 0 | 0 |

- No field added or removed among structurally stable messages once references are normalised (`found`); the growth is real but not attributable to named types (U7).
- One resolved add: **13** `recentConversationsOnDemandRequest` on `peerDataOperationRequestMessage` (host `DKo`, new nested class `L8f`), primary-device-only, gated by an AB prop that is off by default (`found`). The extractor had mislabelled `L8f` as `BwaInfo`.
- Unresolved soft signals (`inferred`): names `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` and enum `AudienceType` missing in the 45.10 maps; within the matcher noise floor (U7).
- The `FMessageStopGeneration` error string `promptMessageKey` is absent in 45.10 (`found`); best explanation `inferred`: stop-generation moved to GraphQL (`MetaAIStopGenerationMutation` in the new unobfuscated `com/meta/metaai/stopgeneration/`) (U10).

### 3.5 `doc_id` changes (41.6 to 45.10, four releases)

| Catalog | Count | Added | Removed | Rotated |
|---|---|---|---|---|
| `mex` | 227 to 242 | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 to 244 | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 wallet (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (GenAI Imagine video: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 to 17 | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 to 57 | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

The rotation share is explained by the four-release gap (`inferred`). Function readings of new ops are `inferred` unless traced in section 3.2.

### 3.6 Native libs and telemetry

| Item | Value | Tier |
|---|---|---|
| Lib set | 81 to 84; added `librust.so` (5,178,480 B), `libsigmux.so` (10,008 B), `libvesta_client_jni.so` (15,888 B); none removed | `found` (static index) |
| Content | 80 of 81 common libs have a new content hash; none byte-identical | `found` |
| Size moves (index-reported) | `libwhatsapp.so` 13,921,640 to 8,588,696 B; `libwhatsappmerged.so` 8,467,304 to 6,987,832 B; `libar-bundle5.so` -2.0 MB; `libctsmarttrim-frame-based-native.so` 1,906,360 to 263,896 B; `libexecutorch.so` +430 KB | `inferred` (index sizes disagree with device-oracle sizes for `libwhatsapp.so`) |
| WAM daily | 218 to 318 numeric slots (+100 ids, 0 removed); event identity (id 1158) unchanged; 96 new ids (269-364) read as keystore / credential-migration counters, id-to-name pairing ambiguous | `found` (count), `inferred` (`sg_*` block) (U8) |
| Stanza vocabulary | `deprecated_lid_session` no longer found verbatim | `unknown` (U9) |

---

## 4. 2.26.45.10 to 2.26.49.6 (bridge builds)

Only MEX catalogs, proto counts and the superpack index were diffed for these builds; no package, manifest or feature sweep exists in the research archive (U5).

### 4.1 `doc_id` deltas per hop

| Hop | `mex` | `www` | Other | Notable adds (`found`) |
|---|---|---|---|---|
| 45.10 to 47.6 | 242 to 247 (+5, 7 rot) | 244 to 256 (+13, -1, 7 rot) | `facebook-schema` 17 to 16 | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; removed `OrgMemberSearch` |
| 47.6 to 48.10 | 247 to 249 (+3, -1, 4 rot) | 256 to 275 (+19, 11 rot) | `facebook-schema` 16 to 17 | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (teen consent); 10 `Caravan*` ops (plans, checkout, install info); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; removed `GetSuggestedContacts` |
| 48.10 to 49.6 | 249 to 252 (+3, 2 rot) | 275 to 278 (+3, 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (age graduation, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; rotations concentrate in Caravan plans and Events |

### 4.2 Other facts

| Item | Result | Tier |
|---|---|---|
| Superpack at 47.x | device-decompressed pack of 85 libs (pack marker `2.26.47.5:arm64-v8a`) used to test byte-exact extraction | `found` |
| Signing at 48.10 | v1, v2, v3, v3.1 true, v4 false (no `.idsig`), SourceStamp true | `found` |
| versionCodes | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| Proto at 49.6 | 1087 messages, 248 enums, 82 `fieldN` placeholders | `found` |

---

## 5. 2.26.49.6 to 2.27.2.2 (current)

Sources: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, the proto diffs, `native-libs/info.md` section "2.27.2.2 update", `Etc/dev-beta-features-2.27.2.2/`. Per-op and per-lib tables live in the linked reports; only deltas are summarised here.

### 5.1 `doc_id` changes (op counts re-checked in the shipped assets: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Catalog | 49.6 | 2.27.2.2 | Added | Removed | Rotated |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

17 rotations in total. Old/new `doc_id` tables: `WA_GRAPHQL_MEX_IDS.md` section 4.

| Group | Added ops | Gate or reading (gate/default `found`, reading `inferred`) |
|---|---|---|
| Group / community MEX | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` rotated) | staged MEX replacement of IQ group ops; `GroupUpdateParticipantProperty` gated by AB 45522 (default false); `GroupRevokeAddRequests` call site not found (U17) |
| AI stickers | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | gate AB 41928, default false; `ImagineSpotlightMutation` removed (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | member-browser path gate AB 33864, prod default false |
| Muse onboarding | `HatchMuseInviteCodeGetMutation` | gate descriptor 46337, false |
| Payments | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | UPI bill checkout consumer-only; Caravan gate AB 39622, default false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | FMX business holdout arm; gate AB 36764, default false |
| Account / config | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | settings badge; pre-registration MobileConfig (`inferred`); in-app-browser privacy list |

### 5.2 Feature state in 2.27.2.2 (all default off; per-account server value `unknown`, U18)

| Feature | APK | New in this build | Evidence |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 ops; UI package newness vs 49.6 `unknown` (U23) | package in both APKs, gate AB 41928 |
| Caravan = "Travel eSIM" (`com.whatsapp.caravan`, 46 smali files) | C only | `CaravanContractQuery`, 2 rotations; the 10 `Caravan*` ops first appeared at 48.10 | gate AB 39622 plus non-minor plus server eligibility |
| Group Muse agent (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 ops; `WassCreateGroupMuseMutation` first appeared at 47.6 | gates 33864, 37866 |
| Muse invite code and upsell | C + B | `HatchMuseInviteCodeGetMutation`; refusal reasons such as `under_18`, `business_app`, `companion_device`, `cvm_disabled` | descriptor 46337 |
| Channels move into Chats | C + B | client state machine documented (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); ops date from 41.6 | gate AB 38695 |
| Incognito chat with Meta AI | C + B | state documented | descriptor 29865 |
| Business holdouts | C + B | 2 ops | `BizIntegritySignalsManager` |
| Smart-glasses calling | C | proto fields on the wearable `Call` message | deep link `whatsapp://smartglasses` |

### 5.3 Proto deltas

Method: name-independent signature match. Consumer: 1046 identical, 37 changed, 16 unmatched new, 12 unmatched old. Business: 924 / 30 / 15 / 11. Map-typed rows (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`) show as changed when the map holder kind changed in the extractor; they are not wire changes unless checked row by row (`found`, method note).

| Field(s) | Host (2.27.2.2 id) | Reading | Tier |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | TEE cluster assignment (new string `tier` on the action, client enum only `DEBUG` and `RC`), channels folder preference, list schedules (mute/hide outside hours) | `found` (fields), `inferred` (semantics) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | album grouping ids; the album UI existed before | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | GenAI response streaming metadata (`inferred`) | `found` (fields), host `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | host not resolved | `found`, host `unknown` (U24) |
| Agent / Hatch state: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | agent state root and admission messages (`inferred`) | `found` (fields) |
| Handshake / auth profile: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | names only | `found` (fields), role `unknown` |
| Smart-glasses calling: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; **16/17** same MACs on `DAM`; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | as listed | wearable call engine | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | as listed | counters and flags; no dark UI found for the counter | `found` |

Obfuscated ids rotate per build: the ids above are valid for 2.27.2.2 only and must not be matched to 49.6 ids except through the signature diff.

### 5.4 Native libs (84 to 89: 63 changed, 20 identical, 6 new, 1 removed)

Verdicts: 20 identical, 33 rebuild only, 26 minor, 4 substantial, 6 new (`found` for ELF, `nm` and `strings` diffs, `inferred` for function-level matching). Per-library detail: `WA_NATIVE_LIBS.md` section 3.

| Change | Libraries |
|---|---|
| Substantial | `libar-bundle5.so` (about 24% smaller, camera/IGLU code moved out), `librust.so` (hatch attestation verifier gone, Shortcake initiator/PQ-v3 JNI API with AAD binding, 538 to 498 exports), `libwasafe.so` (12,960 to 21,608 B; `WASafeSignalsPrepare` stub became a VM/emulator probe), `libwhatsappmerged.so` (Noise PQ hybrid profile, hatch noise-auth labels v1 to v2, SEV verifier and chip-allowlist interface) |
| New | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Removed | `libwa_sandboxed_gifimage.so` (reason unknown, U15); `libfb_sqlite_3530200.so` and `libminscompiler-jni.so` were already gone at 49.6 |
| Toolchain | many libs gained an AArch64 BTI/PAC `.note.gnu.property` and `bti c` PLT stubs (counted as rebuild only) |
| Bundled-library bumps | {fmt} v9 to v12 (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), dav1d 1.5.1 core, Yoga CSS grid |

Business native libs at 2.27.2.2 are packed in the superpack and were not unpacked (U13).

### 5.5 Business at 2.27.2.2

| Item | Value | Tier |
|---|---|---|
| Manifest components | consumer 1123, Business 1305; Business-only 306, consumer-only 124 | `found` |
| Persisted GraphQL ops (all assets) | consumer 587, Business 793; Business-only 234, consumer-only 28 | `found` |
| AB codes read via `A1J` | consumer 4548, Business 4796; shared 4250, Business-only 546, consumer-only 298 | `found` (codes), `inferred` (names from the 2.26.35.8 catalog) |
| Compiled AB default tables | identical for every code except 45720 (consumer-only, int 20, no reader found) | `found` |
| Business-only dev surface | React Native `DevSettingsActivity` (`exported=false`, no launcher, bundle loaded from assets) | `found` |
| Business `mex` asset vs consumer | byte-identical at 49.5; not re-compared at 2.27.2.2 (U14) | `found` / `unknown` |

---

## 6. Build, signing and channel facts across versions

`apksigner verify` was re-run here on the 2.27.2.2 consumer and Business `base.apk`; the 48.10 column is the research archive's earlier verification.

| Fact | 2.26.48.10 consumer | 2.27.2.2 consumer | 2.27.2.2 Business | Tier |
|---|---|---|---|---|
| Schemes verified | v1, v2, v3, v3.1 true; v4 false | same | same | `found` |
| Signer, SDK 33+ | `CN=WhatsApp LLC`, cert SHA-256 `fb920d38...f4a6c2` | same | same | `found` |
| Signer, SDK 24-32 (v3 lineage) | `CN=Brian Acton`, cert SHA-256 `3987d043...5d44` | same | same | `found` |
| Google source stamp | cert SHA-256 `3257d599...bd6d` | same | same | `found` |
| Debuggable / `testOnly` / secret dialer codes | n/a | false / none / none | false / none / none | `found` |
| Release channel | n/a | `release_channel=beta`, `app_build=beta`, About shows "Version 2.27.2.2 (Beta)" | same | `found` |
| Compiled build time / expiry | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 days) | expiry 06:06:54 UTC (+106 s) | `found` |
| Expiry priority | n/a | pref `software_forced_expiration`, then `client_expiration_time`, then compiled constant; server can force via login reason 405 | same | `found` |
| Early access opt-in | n/a | Settings row gated by AB 22039 (default false); Oxygen group `wa_public_beta` | stubbed | `found` |

- No signing change between 48.10 and 2.27.2.2 (`found`). Certificates of 41.6, 45.10, 47.6 and 49.6 were not checked (U21).
- Against 2.25.20.83 (`app_build=release`), whose expiry was base + (90 + k) days with phone-number jitter, 2.27.2.2 has a single constant 47 days after build time (`found`, arithmetic); the beta-channel reading is `inferred`.
- The expired-build dialog always carries a "Leave Testing Program" button (`https://play.google.com/apps/testing/<package>`); the code is shared with 2.25.20.83, so it is not proof of a Play beta track (`found`).
- The Play installer check (`getInstallerPackageName` equals `com.android.vending`) feeds the on-demand module installer; behaviour of sideloaded builds is `inferred`.

---

## 7. Superseded and corrected claims

| Earlier claim | Version tag | Correction | Where |
|---|---|---|---|
| `hatch/cvm` is a PIN-gated virtual-card vault | 45.10 `features.md` summary | CVM is device-identity / chip-attestation recovery with an OPAQUE PAKE; no card field | research archive `deep-hatch-cvm.md` |
| New proto message `BwaInfo` | 45.10 proto diff | matcher mislabel; it is field 13 of `peerDataOperationRequestMessage` | hand-verified, `found` |
| Chat theme tied to `BwaInfo` | 45.10 `features.md` | cross-reference removed; unrelated | research archive `features.md` section 6 |
| Meta Saves and connection requests are plain MEX | 41.6 first pass | six FOA persisted queries over the WAFFLE bridge | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` and `thumbnail` are chat media fields | 41.6 proto diff | Meta AI agent-context fields | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` is a 41.6 add | 41.6 | the oneof already existed in 38.10 | research archive `deep/media-and-creation.md` |
| `p2ppills` belongs to payments | 41.6 first pass | appointment booking | research archive `deep/payments.md` |
| Private Search is native/TEE-only | 45.10 `features.md` | query send is a plain bot-chat message; only PSI compute is native | research archive `deep/private-search-ui.md` |
| All 44 removed packages are deletions | 45.10 | at least 3 are R8 merges | research archive `features.md` removed section |
| Proto message counts at 47.6 and 48.10 reflect real change | 47.6, 48.10 | decompile-gap artifacts | research archive `NOTE.md` per build |

---

## 8. Cross-links

| Topic | Report |
|---|---|
| All `doc_id`s and the 49.6 to 2.27.2.2 tables | `WA_GRAPHQL_MEX_IDS.md` |
| Per-library roles and 2.27.2.2 deltas | `WA_NATIVE_LIBS.md` |
| Beta, debug, developer and dark features of 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| Hatch/Muse agent, CVM/Vesta, VM transport | `WA_HATCH_MUSE.md` |
| Business app surface | `WA_BUSINESS_APP.md` |
| Usernames and phone-number privacy | `WA_USERNAME.md` |
| Channels (migration, scheduling, star count) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| Group history, communities, join approval | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Org accounts | `WA_ORG_ACCOUNTS.md` |
| Teen consent | `WA_TEEN_ACCOUNTS.md` |
| Ban appeal and spam-report RPCs | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Meta AI bot-chat wire, Private Search send | `WA_META_AI.md` |
| App-state actions (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| Client integrity, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Payments, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| WAM telemetry | `WA_WAM_ANALYTICS.md` |
| Interop groups | `WA_INTEROP.md` |
| Stickers | `WA_STICKERS.md` |
| Polls | `WA_POLLS.md` |
| Chat-theme media upload | `WA_MEDIA_UPLOAD.md` |

---

## 9. Notes / limits

- Static analysis only (apktool smali, assets, `apksigner`, `nm`, `strings`). No row is `tested`; nothing here is traffic observation.
- Obfuscated ids (`PXV`, `DKo`, `L8f`) rotate per build and are valid only for the version tagged next to them.
- Header version 2.27.2.2 reflects the parts re-checked here (signing, `apktool.yml`, asset op counts). Older sections carry their build tag and were taken from research archive evidence without re-deriving; deep notes such as `acp2Setting` = 64 were not re-opened against an APK.
- Function-level native-lib verdicts come from fingerprint matching (size, callees, strings) and overstate real change; ELF-level facts are `found`.
- 2.27.2.2 feature rows describe code and compiled defaults, not rollout. The server value of every AB prop per account is `unknown`.
- Tier `found` for research archive-sourced numbers means the research archive recorded it as found; this report did not re-derive it.

### 9.1 Unknown / not verified items

| # | Item | Why open |
|---|---|---|
| U1 | versionCode, signing and release channel of 41.6, 45.10, 47.6 | not recorded in the research archive; APKs superseded |
| U2 | Builds 2.26.42.x to 2.26.44.x and 2.26.46.x | never analysed; the 41.6 to 45.10 and 45.10 to 47.6 diffs span them |
| U3 | 38.10 to 41.6 build attribution | 38.10 APK not on disk; `inferred` from committed evidence |
| U4 | Manifest-component and `strings.xml` diff 41.6 to 45.10 | no 41.6 manifest or resources survive |
| U5 | Package/manifest/string diff 45.10 to 49.6 and 49.6 to 2.27.2.2 | not run; 2.27.2.2 feature rows come from the dev/beta sweep, not a package diff |
| U6 | Removed-vs-moved for about 39 of 44 removed packages (incl. `infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*`) | no successor correlation done |
| U7 | Attribution of +28 messages and +164 fields (41.6 to 45.10); four missing names; `AudienceType` | obfuscation churn, extractor limits |
| U8 | `sg_*` WAM id-to-name pairing (96 ids) | 97-vs-92 count mismatch |
| U9 | `deprecated_lid_session` absence at 45.10 | stanza-extension handler not decompiled |
| U10 | Whether the legacy `FMessageStopGeneration` wire path is dead code | class unreachable from debug info |
| U11 | Host `Message` field carrying the chat-theme wallpaper | not pinned |
| U12 | Wire primitive for poll rename and option removal | click dispatcher unresolved |
| U13 | Business 2.27.2.2 native libs | superpack not unpacked |
| U14 | Business `mex` asset at 2.27.2.2 vs consumer | compared only at 49.5; other Business assets not compared |
| U15 | Why `libwa_sandboxed_gifimage.so` left | no successor identified |
| U16 | Why `ImagineSpotlightMutation` left | rename, merge or server move undetermined |
| U17 | Call site of `GroupRevokeAddRequests` | no `const-string` hit |
| U18 | Server rollout state of all 2.27.2.2 dark features | static only |
| U19 | Lib delta 47.5 (85 libs) to 49.6 (84 libs) | not itemised |
| U20 | Direct proto diff 45.10 to 49.6 | 47.6 and 48.10 counts are artifacts; no chained delta claimed |
| U21 | Signing certificate of 41.6, 45.10, 47.6, 49.6 | only 48.10 (research archive) and 2.27.2.2 (this report) verified |
| U22 | Business proto at 2.26.45.7 | no Business schema built at that time |
| U23 | UI-package newness of AI Stickers and Group Muse vs 49.6 | only the ops are diffed |
| U24 | Host class names for 2.27.2.2 proto fields 46-48 and 22 | not resolved in smali |
