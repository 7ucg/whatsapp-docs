# WhatsApp Business App — Full RE Report
**Version:** 2.27.2.2 (consumer and Business, same build; earlier points inline-tagged 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **Date:** 2026-12-31
**Scope:** structural diff of the WhatsApp Business APK (`com.whatsapp.w4b`) against consumer WhatsApp (`com.whatsapp`) across five build pairs (2.26.37.6 to 2.27.2.2) — Business-exclusive package roots, the React Native stack, native-library diff, GraphQL/MEX/`www`/`facebook-schema` doc_id catalog asymmetry, permission/manifest/asset diff, wire-level parity (namespaces, `Message` container), Business-only and consumer-only developer/debug/mock surfaces, server-gated default-off Business features; distinction from the WhatsApp Business API/Cloud API and from Managed Account

---

## 1. Overview

WhatsApp Business is a separate app (`com.whatsapp.w4b`), not a mode switch inside consumer WhatsApp. It shares the Signal-protocol core, the Noise transport, and most of the chat UI with consumer WhatsApp, but ships its own package set for business-only features and bundles a dependency — a full React Native runtime — that consumer does not carry at all.

This report covers only the **app itself**, diffed as an APK against consumer WhatsApp. It is a different axis from two other "business"-adjacent concepts already documented in this repo:

| Concept | What it is | Report |
|---|---|---|
| **WhatsApp Business app** (this report) | A distinct client APK (`com.whatsapp.w4b`) a business installs on a phone, with its own UI for catalog, labels, away messages, ads | here |
| **WhatsApp Business API / Cloud API** | Server-side infrastructure that hosts/relays a business number's messages, used instead of or alongside the Business app; signalled in any client only via verified-name certificate fields (`host_storage`, `actual_actors`, issuer prefix `smb:`/`ent:`) and `business_state_id` coexistence banners | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | A minor's own consumer account, supervised by a parent/guardian (`ManagedAccount*`/PAA/PMA/PMTA); unrelated to either business concept, no "managed" label exists for the business case | `WA_MANAGED_ACCOUNT.md` §1-8 |

A single business can combine all three: run the Business app on a device, delegate parts of its traffic to a Cloud API provider (coexistence), while the chat partner's account is an ordinary consumer account. See §9 for how these interact.

Evidence source: a static package/asset/manifest diff between `WA-Business_2.26.45.7.apk` and `WhatsApp_2.26.45.10.apk` (current beta pair at diff time, not a version-over-version comparison). No full-APK jadx decompile was run on either side (hard safety rule); all findings below are apktool smali-tree, asset-JSON, and reconstruct-manifest level. Tiers follow `found`/`inferred`/`unknown` per the research archive's evidence contract.

**2.27.2.2 refresh (2026-12-31):** both apps re-diffed on `2.27.2.2` (versionCode `270200200` on both, `com.whatsapp` vs `com.whatsapp.w4b`), static only (apktool smali/assets/manifest trees, research archive proto extraction); nothing `tested`. Figures below keep their 2.26.45.x value where not re-measured and carry an inline `(2.27.2.2: ...)` tag where re-measured. Only the native-library diff (§4) could not be repeated for the Business build and stays at its 2.26.45.x value. Sections 1.1, 2.4, 4.1, 5.4, 6.1-6.4 and 10-12 add the research archive's version-spanning Business-vs-consumer series (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) and the 2.27.2.2 developer/beta/debug sweep; spot-checked against the 2.27.2.2 apktool trees (`debuggable="false"` in both manifests, `DevSettingsActivity` declared in the Business manifest, `MOCK Insights data requires a Debug build` and `sandbox_subdomain` in Business smali, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` only in the Business `facebook-schema` catalog).

### 1.1 Version-spanning comparison — found

Five build pairs were compared statically by the research archive (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Only 2.26.37.6 and 2.27.2.2 are same-build pairs (identical `versionCode`); in the others the two variants are different builds, so some deltas are build skew, not variant divergence.

| Item (consumer / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Pair type | same build, `263700603` | mixed, `263801000` / `263900300` | mixed | mixed, `264900606` / `264900503` | same build, `270200200` |
| targetSdk | 36 | 36 | not recorded | 37 | 37 |
| Smali classes | 101,386 / 110,305 (+8.8 %) | 103,081 / 112,850 (+9.5 %) | not counted (package-path dirs 3,710 / 4,281) | 140,476 / 133,520 (Business smaller: build skew) | 139,079 / 146,984 (+5.7 %) |
| `mex` ops | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| `wamo` ops | 23 / 23 | 22 / 22 (1 shared `doc_id` skew) | 22 / 22 | 22 / 22 | 22 / 22 |
| `_client-persist` entries | 52 / 52 | not listed | not listed | 57 / 57 | 57 / 57 |
| `www` ops | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` Business-only / consumer-only | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| `facebook-schema` ops | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` Business-only / consumer-only | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (derived) | 230 / 6 |
| `com/whatsapp/*` Business-only / consumer-only (counting differs per pass) | 44 / 10 | 43 / 9 | 45 roots / not listed | 48 / 13 | 53 / 14 |
| `Message` container fields | 110 in both | not checked | `unknown` (proto stage failed) | 119 in both | 119 in both |
| `xmlns` literals | 30 / 31 | 30 / 31 | not checked | 29 / 30 | 29 / 30 |
| Business-only `<service>` | none | none | not checked | `SmbLinkingService` | `SmbLinkingService` |

Reading: `mex`/`wamo`/`_client-persist` stay identical in every pair; the Business-specific surface sits in `facebook-schema` (Business-only ops 188 to 230 across the series) and in code packages; the wire-level layer (§10) does not diverge. Shared-op `doc_id` differences appear only in mixed pairs: 3 ops at 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, build skew) and 0 at 2.27.2.2.

---

## 2. Package-level diff — found

Comparing every directory under `smali*/` in each apktool tree: Business has 4,281 unique package-path directories (15 `smali_classesN` trees), consumer has 3,710 (14 trees). 853 paths exist only in Business, 282 only in consumer. 45 top-level `com/whatsapp/*` package roots are Business-exclusive (root directory itself absent from consumer, not just a sub-path). (2.27.2.2: Business 4,869 directories / 16 `smali_classesN` trees, consumer 4,178 / 15; 1,022 paths Business-only, 331 consumer-only; 53 Business-exclusive and 14 consumer-exclusive top-level `com/whatsapp/*` roots; counted as distinct directories under every `smali*` tree. `maiba` moved out of the exclusive set, see §2.2.)

### 2.1 Business-exclusive package roots, by feature cluster

| Cluster | Package roots | Notes |
|---|---|---|
| Away / greeting / quick-reply messaging | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | core SMB auto-reply features |
| Labels / agents / chat assignment | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, plus `lists/smb/labels` (sub-path; `lists` root is shared) | agent seats and label editing |
| Profile setup / verification | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Catalog/orders (management side) | `ordermanagement` | catalog browsing/editing itself (`catalog`, `businessproduct`, `businesscollection`) is **shared** — see §2.2 |
| Ads / Meta Ads integration | `ads4ads`, `adscreation`, `adcreationinterfaces` | see §3 for the React Native link |
| Billing / subscriptions (API tiers) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| App-to-API coexistence | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | bridges to the Cloud API side, §9 |
| Meta AI business agent | `bizai`, `genai`, `maiba` | `maiba` is no longer an exclusive root in 2.27.2.2: consumer carries it with a single class (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) against 384 classes in Business (§2.2) |
| Business tooling / compliance | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| Roots Business-exclusive in 2.27.2.2, absent from the table above (2.27.2.2) | `appointments` (46 classes; matches the `*SmbBooking*`/`*AppointmentService*` ops in §5.3), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (1 class each) | `found`; whether each is new in 2.27.2.2 or was missed in the 2.26.45.7 table is `unknown` (that tree is not kept) |

### 2.2 Shared roots with Business-exclusive subpackages

Some roots exist in both apps because consumer can view/consume business-side data, but the editing/management subpackages are Business-only:

- `com/whatsapp/businessprofile/` — shared root; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` are Business-only. Consumer keeps only the read-side profile-view subpackages.
- `com/whatsapp/lists/` — shared root (label data model/UI, `labelitem` in both); the label-**editing** subpackage `lists/smb/labels` is Business-only.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — shared roots, confirmed present in consumer's smali tree as the catalog/product **browsing** UI shown when viewing a business chat.
- `com/whatsapp/maiba/` (2.27.2.2) — shared root, but consumer holds one class (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); the other 383 Business classes (conversation/composer, demo mode, `common/ui`, ...) are Business-only. `found`; the reason for the consumer stub is `unknown`.
- Re-checked 2.27.2.2: `businessprofile` and `lists` still split the same way (Business-only `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`, `lists/smb/...`; additional Business-only sub-dirs `businessprofile/ui` and `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Net shape: catalog/product viewing, business-profile viewing, and label display are shared; catalog/profile editing, away/greeting/quick-reply messaging, label editing, agent/multi-device auth, ads creation, and Cloud-API coexistence are Business-exclusive.

### 2.3 Consumer-exclusive packages — found, not clustered

282 paths exist only in consumer. A spot-check did not surface a thematic cluster comparable in size to the Business-exclusive set; the bulk are nested children of a smaller number of consumer-only roots. Not deep-dived — listed as an open gap in §8.

(2.27.2.2: 331 consumer-only paths, 14 consumer-exclusive top-level roots: `bloksconsumer`, `caravan` (eSIM/plans, 46 classes, matching the 11 `Caravan*` ops in §5.2), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, matching the `WaLabyrinth*` ops), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). `found` at package-name level; the function of each root is `inferred` from names and op names.)

### 2.4 Package-set movement across versions — found

Counts come from per-pass directory listings with different normalisation (this table: `com/whatsapp/*` sub-package names; §2.1 above: top-level roots), so compare movements, not absolute counts.

| Pair | Business-only | Consumer-only | Movement |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | baseline; Business-only includes `bizalerts`, `invitelink`, `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` present in both (consumer gained it); `orbitsso` absent from both trees (cause `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | new Business-only vs 2.26.37.6: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` no longer Business-only; `orbitsso` back in consumer; `car` shared; `invitelink` and `teetransparency` gone; totals 298 consumer / 333 Business `com/whatsapp/*` dirs |
| 2.27.2.2 | 53 | 14 | further Business-only vs the 2.26.37.6 list: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (plus the 49.5 additions); `maiba`, `car`, `bizalerts` in both trees; `invitelink`, `teetransparency`, `aichathistory` have no directory in either; `smbmultideviceagents` Business-only; totals 306 consumer / 345 Business distinct dir names |

Of the roots first seen after 2.26.37.6, `bizmedia` and `integrityenforcementsinfra` are already in the 2.26.45.7 root list (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` are absent from that list but present at 2.26.49.5 (the 45.7 list may be incomplete: `unknown`). Whether each 2.27.2.2 addition is new versus 2.26.49.5 was not checked: `unknown`.

---

## 3. The React Native stack — found, business-exclusive

Unexpected finding: Business bundles a full React Native stack absent from consumer at the package level, not just an extra feature module.

| Package | Business | Consumer |
|---|---|---|
| `com/facebook/react/*` (bridge, fabric, animated, devsupport, turbomodule, …) | 88 dirs (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (RN bridge modules, i18n, safe-area) | present (2.27.2.2: 9 + 9 dirs) | absent |
| `com/facebook/hermes/*` | 3 dirs (2.27.2.2: 4, incl. `reactexecutor`, `instrumentation`) | 1 dir (2.27.2.2: 2, `hermes` + `hermes/unicode`, one class `AndroidUnicodeUtils`) — a stray reference only, no `com/facebook/react` to pair with it, i.e. not a working RN runtime |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | present | absent |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | `graphql/cxp_and_master_account`, `tigonhttp/noise` only; no `com/crossapp/graphql/facebook` in either 2.27.2.2 tree, so the row above no longer holds as written; `androidsvg` is still Business-only |

Corroborated at the native-library level (§4): `libreactnative.so` (RN runtime), `libappmodules.so` (the RN JS bundle's native loader), and `libimagepipeline.so` (Fresco, RN's image pipeline) are Business-exclusive `.so` files.

**Inferred**, not confirmed: some Business-only surface — most plausibly ads creation (`adscreation/lwi/react/*` has a `react` subpackage directly inside `lwi`), Meta-billing, or coexistence onboarding — is implemented as embedded React Native screens rather than native Android UI. Which specific feature(s) use the RN stack is not confirmed from package names alone; it would need a scoped decompile of `adscreation/lwi/react/activity` classes. This is the clearest remaining "surprising dependency": a business messaging app embeds a cross-platform JS UI runtime, apparently just for one or a few screens (ads creation is the strongest naming match).

### 3.1 RN route table and bundle — found (2.27.2.2)

- Business ships the Hermes bytecode bundle `assets/WhatsAppSMBAndroidBundle.js.hbc` (2,178,485 bytes), loaded from `assets://` by `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`, plus `assets/rctnavigation.json` with **19** RN routes.
- All 19 routes are billing routes: 17 under `/business_payments/*` (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) plus `/billing_hub_buat` and `/billing_wizard_buat`.
- Host activities in the manifest: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (all under `adscreation/lwi/react/activity`), with `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` in `.../react/fragment`.
- Consequence: the routed RN surface is the **ads/Meta-billing payment flow** (hosted inside the ads-creation package), not ads-creation screens as such. This narrows the "ads creation / Meta-billing / coexistence" guess above to billing; whether the 2.1 MB bundle holds further non-routed screens stays `unknown` (Hermes bytecode not disassembled).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 and `deep/g29.md`.

---

## 4. Native library diff — found

Compared `superpack_index.csv` (the SUPERPACK_OB container's own library manifest) between the two apps' reconstruct outputs:

| | Count |
|---|---|
| Consumer libraries indexed | 84 |
| Business libraries indexed | 89 |

**Business-exclusive (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (name suggests a WhatsApp-authored RN bridge-component library, not stock RN), `libzstddecoder.so` (likely RN bundle/asset decompression).

**Consumer-exclusive:** none — every consumer library name also appears in the Business index.

(2.27.2.2: not repeated. The consumer build now has 89 extracted libraries (research archive, all Ghidra-dumped); the Business `libs.so` superpack was not extracted, so the Business library list, the five Business-exclusive names and the identity of the six shared libraries are `unknown` for 2.27.2.2. A `strings` scan of both `libs.so` containers shows `libimagepipeline.so` and `libwacomponents.so` only in the Business one, consistent with the list above; the other three names are not visible that way. `libs.so` is 15,409,264 bytes in Business vs 15,474,904 in consumer, so the containers differ.)

The 6 device-oracle-decompiled libraries shared by both apps (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`) are identical between the two apps (same sizes, same symbol/export counts) — the Signal-protocol/attestation/client-integrity core is untouched by the Business build. The React Native + Fresco stack is Business-exclusive at both the Java/Kotlin package level and the native-library level — a consistent, two-layer finding.

### 4.1 Native set across the series — found

| Pair | Finding |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` holds the same three files in both (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), called "identical set"; this compared file names, not the superpack payload, so it does not contradict the 5 Business-exclusive libraries in §4 |
| 2.26.49.6 / 2.26.49.5 | signed code-transparency manifests (`META-INF`): consumer lists 55 native libs incl. the QNN HTP set (`npu_sr_qnn*`) and `libSecureComponent.so`; Business lists 16 (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` and `libunwindstack_binary.so` byte-identical; `libs.so` differs (15,474,904 B consumer vs 15,409,264 B Business); consumer additionally ships `libSecureComponent.so`; code-transparency JWT: consumer 71 code files / 55 `.so` entries, Business 33 / 16 (the 4 libs above x 4 ABIs); superpack payload contents not diffed: `unknown` |

---

## 5. GraphQL / MEX / `www` / `facebook-schema` doc_id catalog diff — found

Each app ships its own `assets/whatsapp-android-<schema>_client_persist_ids.json` doc_id catalog, read directly from the apktool-decoded asset tree (no decompile needed).

| Schema | Business ops | Consumer ops | Business-only | Consumer-only |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — identical set |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — identical set |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: re-counted from `assets/whatsapp-android-<schema>_client_persist_ids.json` in both 2.27.2.2 trees; `found`. For every op name present in both apps, the `doc_id` is identical, in all four schemas.)

### 5.1 `mex` and `wamo` — identical between apps

Both catalogs have the exact same operation names in both APKs (the set difference is empty, not merely equal in count). Business carries no Business-specific MEX/GraphQL surface at this schema level — it shares the consumer catalog wholesale.

### 5.2 `www` — small asymmetry

- Business-only (4; unchanged in 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Consumer-only (11; 2.27.2.2: 22, the same 11 plus 11 `Caravan*` ops: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

Consumer carries its own personal-payments/autofill (`WaAutofill*`) and E2E chat-backup (`WaCreateLabyrinthBackupMutation` etc. — WhatsApp's chat-backup system, "Labyrinth" internally) ops that Business lacks; Business carries a couple of account-enforcement-appeal and session/typeahead ops consumer doesn't need.

### 5.3 `facebook-schema` — the headline finding: 215 Business-only ops (2.27.2.2: 230)

This is where the real Business-specific GraphQL surface lives — not `mex`/`wamo`, which are byte-identical between the two apps. Business carries 224 ops in this schema against consumer's 17; consumer's 17 are unrelated personal-payment/commerce-nonce ops (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey`, etc.) that Business doesn't carry. (2.27.2.2: Business 241, 230 Business-only; consumer still 17, of which 6 consumer-only: `AcDcCreateDigitalCommerceNonse` (replaces `AcDcCreateCanonicalDigitalCommerceNonce`, which is absent from both 2.27.2.2 catalogs), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; the other 11 consumer ops also exist in Business.)

The 215 Business-only ops (2.27.2.2: 230; every example op name in the table was re-checked present and Business-only in 2.27.2.2), clustered by name (descriptive grouping, static-analysis-derived, not a confirmed functional taxonomy):

| Cluster | Example ops |
|---|---|
| Knowledge base / AI-reply / simulation ("coach") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Meta AI biz agent / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-gen / appointments | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) booking ops `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (match the `appointments` root, §2.1) |
| Auth agent / SMB multi-agent / login | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| App-to-Cloud-API coexistence | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Click-to-WhatsApp ads (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Ad account / eligibility | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Catalog management (write side) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Marketing-message broadcast ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Contact manager / customer profiles | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Billing / subscription (Meta-billed tiers) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Chat-history export / 3P (GDrive) integration | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Linked IG/FB account | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| QE/feature-flag plumbing (business-side) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

The full 215-name list is reproducible from the two apps' asset files cited above; not reproduced verbatim here (2.27.2.2: 230). `www`/`facebook-schema` doc_id **values** (not just op names) were not diffed for 2.26.45.x; in 2.27.2.2 they were: no shared op differs in `doc_id` between the apps (`found`). Which of the 15 additional Business-only ops are new in 2.27.2.2 is `unknown` (the 2.26.45.7 asset list was not kept).

### 5.4 Business-only op growth and theme counts across versions — found

Business-only `facebook-schema` ops by pass: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, derived), 230 (2.27.2.2). Theme counts below are by name keyword and overlap between buckets; the 2.26.37.6 buckets are exclusive and sum to 188, the 2.26.39.3 values are approximate, and the groups were **not** recomputed at 2.27.2.2 (`unknown`).

| Theme | 2.26.37.6 | 2.26.39.3 (approx.) |
|---|---|---|
| AI / agent (Maiba, coach, AI replies, knowledge repo, simulation, GenAI image) | 29 | ~60 (counted wider: includes monetization GenAI image, `MetaAIBizAgentWA*`) |
| Catalog / commerce (incl. lead-gen, appointment flows, customer profiles) | 29 | ~39 |
| Onboarding / auth (incl. coexistence at 39.3) | 17 | ~42 (coexistence / onboarding / auth) |
| Ads / CTWA | 16 | ~11 |
| Business Broadcast / marketing | 11 | ~24 |
| Coexistence (`Coex*`) | 11 | merged into the onboarding/auth bucket |
| Rules / flows / appointment | 10 | ~16 |
| Billing / subscription / eligibility / QE | 2 | ~16 |
| Other | 63 | not split |

The buckets were drawn differently between passes, so only the direction is usable: growth concentrates in AI/agent, Broadcast Pro and CTWA.

**2.26.37.6 to 2.26.39.3 op churn (`found`):** +10 new Business-only ops: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 gone: `BusinessBroadcastProPostCoexOnboardMutation`. Consumer-only `www` gained `WaAutofillDeleteContactData` (new at 2.26.38.10). The 2 Business-only `www` ops (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) are constant from 2.26.37.6; the 2 enforcement-appeal ops joined by 2.26.45.7.

**Consumer-only `facebook-schema` ops (name history):** `AcDcCreateDigitalCommerceNonse` at 2.26.37.6 and 2.26.38.10, `AcDcCreateCanonicalDigitalCommerceNonce` at 2.26.45.10 (§5.3), `AcDcCreateDigitalCommerceNonse` again at 2.27.2.2; whether this is a rename or two distinct ops is `unknown`.

**Persisted-op totals at 2.27.2.2 (all schemas in `assets/*persist*ids.json`):** consumer 587, Business 793; Business-only 234 (230 `facebook-schema` + 4 `www`), consumer-only 28 (22 `www` + 6 `facebook-schema`). `found`.

**Cluster additions at 2.27.2.2 (`found`, ops present only in the Business `facebook-schema` catalog):**

| Cluster | Ops |
|---|---|
| Maiba simulation ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (the research archive note files them under `www`; the 2.27.2.2 catalog check puts them in `facebook-schema`) |
| Quick-Experiment checks and exposure logging | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (string `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Server-side A/B arm for the Business "Vault" cloud storage | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`) stores `in_test`, `fetched_at_ms`, `is_override` in the SharedPreferences file `smb_vault_experiment` (`X/GvE`); data class `SmbVaultExperimentCheck` (`X/G4n`); `is_override` suggests a server/test-user override (`inferred`); no arm until fetched (`unknown`) |
| Maiba / BizAi / knowledge / simulation / lead-gen / appointment | about 46 ops by name match (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); matching 53 `maiba.smb.*` manifest components (§12) |
| Instagram native auth | `SetIGWALinkNativeAuthMutation` (§11.1) |

Class ids in this subsection (`X/H1e`, `X/GvE`, `X/G4n`) are 2.27.2.2 locators only.

---

## 6. Permission, manifest-component, asset and build-flag diff — found

### 6.1 Permissions

From each app's manifest inventory:

| | Business-exclusive | Consumer-exclusive |
|---|---|---|
| Permission | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: plus `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Both apps additionally request own-package self-broadcast/maps permissions under their respective package names (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) — these are package-name-mangled equivalents of each other, not functionally new, and are not counted above.

(2.27.2.2: 94 `uses-permission` entries in consumer, 91 in Business; `MIGRATION_CONTENT_PROVIDER` is requested by Business, while consumer declares it (`protectionLevel=signature`) and uses it as `readPermission` of its migration providers. The consumer-only calendar/alarm permissions are new relative to this table; their use is `unknown`.)

Business does not request SMS-receive. **Inferred**, not confirmed from code: consistent with Business accounts more often registering via a Cloud/Business API path rather than relying on on-device SMS auto-read for OTP — but this reasoning is not verified against any registration-flow code in this pass.

Permission movement across the series (`found`):

| Pair | Consumer-only | Business-only |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (consumer-to-Business migration) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (Amazon Device Messaging push) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` now in both; ADM gone | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | same as 2.26.49.6 | same as 2.26.49.6 |

### 6.2 Manifest components

| Pair | Business-only | Consumer-only |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 activities, 3 receivers): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, plus `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 activities, 9 services, 6 providers, 2 receivers); ~78 of the activities are `payments.*` (India UPI etc.), likely build skew plus variant packaging, cause `unknown` |
| 2.27.2.2 (1,123 consumer vs 1,305 Business total) | 306: ads `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, consumer `payments.indiaupi.*`, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- Business-only `<service>`: none at 2.26.37.6 and 2.26.39.3; `PKG.accountlinking.ipc.service.SmbLinkingService` (exported, action `com.whatsapp.w4b.wfl.OPERATION`) from 2.26.49.5 on. Consumer analogue: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) plus the exported `QuickSendsContactsProvider` (`com.whatsapp.qs.contacts`). Consumer-only at 2.27.2.2: 6 services (incl. `WaAccountsCenterService`, Garmin/WearOS services, `ACDCRegistrationService`, `CLRemoteServiceImpl`) and 9 providers (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); Business-only providers: 0.
- Business-only `<receiver>` (6 at 2.27.2.2): scheduled marketing/premium alarm receivers, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. At 2.26.37.6/39.3 only the alarm receivers and a coexistence setup-reminder receiver were seen.
- Other Business-only exported components (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Ads-manager entry points (names only, present in the Business manifest at 2.26.37.6 and again at 2.27.2.2, 0 hits in consumer): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; `bizdatasharing` activities `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity`. Class bodies not checked.
- Deep links: Business `whatsapp-smb://` has 61 hosts, consumer `whatsapp-consumer://` 58; the 58 shared hosts are the same; Business-only: `customer-manager`, `r`, `sso`; consumer has none extra. Both manifests carry `override-abprops` and `whatsapp://bugbash` entries (§11.3). Exactly one `whatsapp-smb://biz-ai-hub` data entry.
- Orbit permissions `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): at 2.27.2.2 the consumer manifest declares `OrbitMessagesProvider`, `OrbitSsoProvider` and one `permission.SSO` token; the `MESSAGES` token was not found (`unknown`). Meta wearable permissions `com.facebook.wearable.companion.fbpermission.APP_LINKS` and `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` are in the consumer manifest.

Amazon Device Messaging (ADM): consumer-only at 2.26.38.10 (`assets/api_key.txt`, manifest components `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, the two ADM permissions in 6.1; the 5 wrapper classes under `com/whatsapp/infra/push/adm` extend `ADMMessageHandlerBase` and were compiled into both variants, so gating was asset + manifest + permission, not class presence). At 2.26.49.6 and 2.27.2.2 absent from both manifests, `api_key.txt` absent in both (the only "amazon" hit is an `in.amazon.mShop.android.shopping` `<queries>` entry, in both).

### 6.3 Assets

| Side | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Business-only | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | unchanged; `mediatemplate/` holds 14 files (`template_list.json` plus SVGs) |
| Consumer-only | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (38.10 only) | `app_modules/contents` exists in both; consumer-only is its `i18n_*.json` set (incl. `i18n_de.json`) plus `npu_sr_qnn*` configs (v68 to v81); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), top-level `cl-*.properties`, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

Split APKs at 2.27.2.2 (`base.apk` alone: consumer 175,199,550 B, Business 194,612,605 B; arm64 split 17 MB / 16 MB, xxhdpi 2.6 / 2.9 MB, consumer `i18n_de` 0.4 MB). The 2.26.37.6 sizes (~148 MB / ~167 MB) were presumably whole-install sizes and are not comparable (`unknown`).

### 6.4 Build-level flags (2.27.2.2, both builds) — found

- `android:debuggable="false"`, `allowBackup="true"`, no `testOnly`, no `BuildConfig` class in either tree; build-type gates are compiled out or checked at runtime (e.g. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` identical bytes in both: `base-config cleartextTrafficPermitted="true"` with system trust anchors plus `certificates src="user" overridePins="true"` (`overridePins="true"` re-checked in both trees); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` clear-text off; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` clear-text off with a SHA-256 pin-set. Whether `overridePins` on user anchors weakens the pinned domains: `inferred` from the XML, not tested.
- `<queries>` lists `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` in both (Play Billing test companion); no code path enabling billing override in release found (`unknown`).

---

## 7. Baileys / velowa note

Almost none of this report's surface is reachable from a vanilla WhatsApp Web client (velowa or any Noise/multi-device-protocol implementation):

- The `mex`/`wamo` catalogs are **identical** to consumer's (2.27.2.2: still identical) — nothing Business-specific to add there; any WA Web client already has the same doc_ids.
- The 215 (2.27.2.2: 230) `facebook-schema` ops (§5.3) are the real Business-specific GraphQL surface, but these are Business-**app**-UI-driven flows (catalog editing, ads creation, coaching/MAIBA, coexistence onboarding, agent auth) gated behind the Business app's own account state and, in several clusters, behind the WhatsApp Business API/Cloud API server side entirely (coexistence, billing, ad accounts). A WA Web client speaking the ordinary multi-device protocol has no path to most of these — they are not wire-protocol features at all, they are REST/GraphQL calls the Business app's own UI makes against Meta's business-platform backend.
- The ads-creation / billing React Native surface (§3, §3.1) is Android-app-UI only (embedded JS screens rendered by `libreactnative.so`); nothing about it rides the chat wire protocol.
- The one area with any multi-device-protocol relevance is coexistence (`coexistence`/`connectedaccounts`/`linkedaccounts`), whose device/session representation is covered by the existing documentation in `WA_MANAGED_ACCOUNT.md` §9.3 and `WA_LINKED_DEVICE_PAIRING.md` (account type `HOSTED`, device id 99, `platformType` 23/25-27) — that part is already as far as a client-side-only view can go.

Net: this report is useful for understanding what the Business APK *contains*, not as a source of new wire-protocol surface for velowa.

---

## 8. What this report has NOT verified

| Gap | Why | Follow-up needed |
|---|---|---|
| Proto/wire-schema diff between the two apps | **2.27.2.2: partly closed, see §8.1.** 2.26.45.x: `unknown`, not inferred-same. The reconstruct pipeline's proto stage did not run for either build (`protoc_ok=False` on both sides); the deeper proto extraction used elsewhere this version-refresh pass (1089 messages, `protoc` exit 0) ran only against consumer's pre-existing jadx decompile — no equivalent decompile exists for `com.whatsapp.w4b` in this workspace. Producing one needs a full-APK jadx run, forbidden by this session's hard safety rule (previously crashed the analysis machine). Absent evidence is not evidence of absence. | A single-class or single-DEX jadx extraction scoped to the message/proto classes only (not a full-APK decompile) |
| Which feature(s) render through the Business-exclusive React Native stack | Package/library-name correlation only (`adscreation/lwi/react/*` is the strongest naming match, but not confirmed). 2.27.2.2: the 19-route table is all billing (§3.1); non-routed bundle content still unknown | Scoped decompile of `com/whatsapp/adscreation/lwi/react/*` classes |
| Consumer-exclusive package cluster (282 paths) | 2.27.2.2: 14 roots listed in §2.3. 2.26.45.x: not thematically clustered this pass — lower priority given the task's framing on Business-exclusive surface | A dedicated pass over the 282-path diff |
| `www`/`facebook-schema` doc_id **values** | 2.26.45.x: only op **names** were diffed. 2.27.2.2: done, no shared op differs (§5) | none for 2.27.2.2 |
| Business native-library list for 2.27.2.2 | `libs.so` superpack not extracted for the Business build (§4) | Device-oracle/Frida extraction of Business `libs.so` |
| Full 215-op `facebook-schema` list / variables / response shapes | Clustering is by name keyword only; no call-site or response-field recovery attempted | Targeted call-site tracing per cluster, as done for other reports' MEX ops |
| Per-theme `facebook-schema` counts and which Business-only ops are new since 2.26.49.5 | 2.27.2.2: counts not recomputed (§5.4); 2.26.45.7 / 2.26.49.5 asset lists not kept | Re-cluster the 2.27.2.2 asset; keep each build's catalog in the research archive |
| Business native strings and superpack payloads | Business native libs are inside `libs.so` (superpack) and were not extracted; consumer `Libs/` only (§4.1) | Device-oracle/Frida extraction |
| Hermes bundle content (`WhatsAppSMBAndroidBundle.js.hbc`) | only skimmed with `strings` (RN/Relay/Billing/Comet UI module names); bytecode not disassembled; no `__DEV__` toggle beyond the framework's was evaluated | Hermes disassembly |
| Handler of the `override-abprops` route (`0x9a`), DI binding of `menuitem_debug_new` and `Email Debug logs` | not traced (§11.3, §11.1) | Trace the route handler and the DI graph |
| AB-prop names for 115 Business-only and 90 consumer-only codes; integer/string/JSON props | not in the 2.26.35.8 legacy catalog; only the boolean reader was enumerated; wrappers around the reader not scanned (usage counts are a lower bound) (§12) | Re-derive names from the 2.27.2.2 catalog |
| Node/stanza encoding and ID scheme parity at 2.27.2.2 | only `doc_id` parity was re-checked (§10) | Compare binary-node token dictionary and `w:biz_utils` handlers |
| Any default or server-side value of a gated feature | static only; no device or server run | Runtime test (none done) |

### 8.1 Proto diff, consumer vs Business 2.27.2.2 — structure found, meaning inferred (2.27.2.2)

- Research archive extraction (`Tools/proto-extractor/research/2.27.2.2*`): consumer 1,102 messages / 256 enums, Business 971 messages / 256 enums, both `protoc` OK. `found`.
- Name-independent signature match (`diff_versions.py`: field number, type kind, label), run consumer → Business over 969 Business field-bearing classes (1,099 consumer): **944 identical**, 14 changed (similarity >= 0.6), 11 unmatched; 70 consumer classes have no Business partner. Reverse direction: 1,016 identical, 28 changed, 55 consumer classes unmatched, 13 Business classes unmatched in consumer.
- The 14 changed rows are mostly `configOverrides`/map-typed fields re-normalised by the extractor (the research archive NOTE says to check such rows before calling them wire changes) plus `F12` (`loggingContext`, `providerContext`). The 11 unmatched Business classes carry no Business-named fields (AI-agent request/response envelopes with `configOverrides`, `UiM` revocation list, `F0K` music user id, `P1w`/`P20` task cards, and a few 1-2 field maps). Class ids are 2.27.2.2 locators only.
- `Message` wrapper (the top-level container message) field count: 110 in both variants at 2.26.37.6 (Business proto extracted from its own decompile), 119 in both at 2.26.49.6 / 2.26.49.5 and at 2.27.2.2 (max field number 142; field-number and name lists identical between variants; wrapper class ids `NEH`/`FHH` at 2.26.49, `C0260DAz` consumer / `C0175CTq` Business at 2.27.2.2). Totals at 2.27.2.2: consumer 1,102 messages + 256 enums, Business 971 + 256. No Business-only wire message type at the `Message` level in any pair (`found`).
- Reading: the Business wire schema is a near-subset of the consumer schema; no Business-only proto message was identified. This is **inferred** from structural matching (a generic few-field signature can match coincidentally); it is not a field-by-field semantic diff and nothing was run live.

---

## 9. Key distinctions

| A | B |
|---|---|
| WhatsApp Business **app** (`com.whatsapp.w4b`) — a distinct APK with its own package set, this report | WhatsApp Business **API / Cloud API** — server-side hosting/relay of a business number's messages; no dedicated client APK, signalled in any client via verified-name certificate fields (`WA_MANAGED_ACCOUNT.md` §9) |
| Business app's `coexistence`/`connectedaccounts`/`linkedaccounts` packages — the app's own UI for bridging to a Cloud API provider | `business_state_id` coexistence banners seen by a **peer's** client (consumer or Business) when a business number runs both the app and the API at once (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — a minor's own **consumer** account under parental supervision | Business app — a business's account, entirely unrelated concept, no code/schema overlap |
| `mex`/`wamo` doc_id catalogs — byte-identical op-name sets in both apps | `facebook-schema` doc_id catalog — 215 ops exist only in Business; this is where Business-specific GraphQL surface actually lives |
| Catalog/profile/label **viewing** — shared package roots, present in consumer too (so a consumer user can browse a business's catalog) | Catalog/profile/label **editing** — Business-exclusive package roots (the write side only the business itself can reach) |

---

## 10. Wire-level parity across versions — found

At the binary-XMPP layer the variants are near-identical in every pair; the divergence is in the GraphQL/`doc_id` layer and app code (§5), not the stanza surface.

| Aspect | Finding | Version |
|---|---|---|
| Business-only namespace | exactly one: `w:biz_utils`; no consumer-only namespace | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Namespace literal count (`const-string` scan of smali, lower bound) | consumer 30 / Business 31 (2.26.37.6, 2.26.39.3); consumer 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` is no longer a literal in either app) | per pair |
| `w:biz_utils` carrier class | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); class ids rotate | per pair |
| `w:biz_utils` attributes | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (Brazil tax id), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` and `w:pay` actions `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` not re-grepped there (`unknown`) | per pair |
| `w:biz_utils` purpose | Business payment/onboarding utility IQ; `inferred` from attribute names, not runtime-verified | all |
| Shared business IQ namespaces | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (and `w:biz:p2b_report` until 2.26.39.3): consumer ships them to interact with business accounts; Business gains no private catalog/order stanza protocol, catalog/order flows run over these plus GraphQL | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` re-confirmed 2.27.2.2 |
| `Message` container | 110 fields in both (2.26.37.6), 119 in both (2.26.49.x, 2.27.2.2); commerce types (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) already exist in the consumer proto | see §8.1 |
| Binary-node framing, token dictionary | shared code and shared superpack-packed natives, so no node-layer divergence observed; not re-checked at 2.27.2.2 (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| IDs | `mex`/`wamo`/`_client-persist` byte-identical (§1.1); shared `www`/`facebook-schema` ops have 0 `doc_id` differences at 2.27.2.2; stanza id/JID scheme: no difference seen at 2.26.37.6 | per pair |

Consumer `xmlns` set at 2.26.37.6 (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report` were not listed in the research archive's older `2.26.20.8` namespace topic; whether they are new or merely previously unlisted is `unknown`.

---

## 11. Developer, debug, mock and beta surfaces — found (2.27.2.2)

Static smali/res/manifest/assets diff of both 2.27.2.2 builds (consumer 310,408 vs Business 321,946 unique `const-string` values, diffed and filtered for `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`; `res/values/strings.xml` and `public.xml` id diff). Everything `found` unless tagged; nothing run on a device or server, so every "default" is the code default, not an observed value. Class ids (`X/...`) are 2.27.2.2 locators; Business and consumer `X/` ids are unrelated.

### 11.1 Business-only surfaces

| Surface | Evidence (2.27.2.2) | Default / reachability |
|---|---|---|
| React Native `DevSettingsActivity` ("Debug Settings") | manifest `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, no intent filter, no reference except the manifest; `PreferenceActivity` with `js_dev_mode_debug` (default true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host`; RN dev-support manager stubbed (`ReactHostImpl` `X/YpI` only logs `DevSupportManager.onNewReactContextCreated()`); effect of the prefs `inferred` | not reachable; dead code |
| RN sandbox module `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; JS-callable `getSandbox(Callback)` / `setSandbox(String)`, stores `sandbox_subdomain` (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, max 253 chars), constructor defaults `facebook.com` / `graph`; purpose (point Graph API at a Meta dev sandbox host) `inferred`; whether the network layer reads it: `unknown` | off (empty); activation by JS call or pref edit |
| RN framework debug hooks | `ReactWebViewManager` prop `webviewDebuggingEnabled`, `I18nUtil` `FORCE_RTL_FOR_TESTING`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, `okhttp3.mockwebserver.MockWebServer` string | inert, not wired to UI |
| Insights mock data | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); enum `X/N2J` `LIVE`/`MOCK`; intent extras `initial_data_mode` (null = LIVE), `metric_ids`; MOCK ends in `IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); data-source chooser strings `Choose data source` / `Live data` / `Mock data` in `X/OSk`, shown when `InsightsOverviewActivity.A09` is false (`A09` from `X/NRi.A00()`); condition that shows the chooser in release: `unknown`; ids `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` Business-only | LIVE; MOCK unusable in release |
| Business Home "Organize your day" mock scenarios | `X/Nzq` hardcoded cards `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` with deep links (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); `X/NB6` surface `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` adds a `mock_scenario` variable to the GraphQL request (log `section filters recognized, mock scenario requested: `); setter `unknown` (no UI caller) | off; real QP path used |
| Maiba "Test your AI" / demo mode | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ `CustomPrompt`, `Feedback` fragments, `SimulationStatePollingManager`); entry enum `TEST_YOUR_AI` (`X/4Vy`); ids `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; backing ops `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); local fixtures `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` with hardcoded sample chat | server-gated; AB/QE gate not resolved; related legacy-named props `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), default false |
| Maiba deep-link mock routes | route enum `X/4UO` for `whatsapp-smb://biz-ai-hub...` (handlers `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` beside production routes (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` reads URI query `mock_scenario`, `section_ids` | one browsable `biz-ai-hub` entry; whether release honours the mock routes: `unknown` (handler not traced) |
| Google Business Profile demo flow | strings `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; Compose screen `X/OIq` (`google_place_id_field`, `mock_locations_button`); activities `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; reading as a not-finished stand-in flow is `inferred`; nearest named prop `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (default false) | gate `unknown` |
| Hidden "Debug IG Native Auth" menu | `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`) in the `ConnectedAccountsActivity` menu; no smali references the id; Instagram native auth `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, default false) read in `IgNativeAuthViewModel$loadAccounts$1` and `IgNativeAuthLauncherImpl` (verified); `SetIGWALinkNativeAuthMutation`, extra `force_linked_account_refresh` | dead menu item |
| "Email Debug logs" menu | `X/8D7` adds menu item id 3 when a Guava `Optional` field (`A0B`) is present; string absent from consumer; DI presence unknown (assumed absent) | `unknown` |
| Debug SharedPreferences (reads only, no writer found) | `debug_skip_first_send_delay` (Broadcast "For you" carousel, `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (default true; CTWA quality survey `CtwaQualitySurveyViewModel$loadQualitySurvey$1` builds a `[Debug]` placeholder survey; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` default false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, forces detected-outcomes precheck ineligible); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, server driven: `inferred`) | settable only by a debug build, root/file edit or server-pushed prefs |
| Billing BUAT routes | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` look like test routes; "BUAT" read as "business user acceptance test" is `inferred` (§3.1) | in the routed RN set |
| Business-only exported entry points | `SmbLinkingService` (action `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exported |

### 11.2 Consumer-only surfaces

| Surface | Evidence (2.27.2.2) | Default |
|---|---|---|
| Labyrinth backup/sync debug store | package `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); ops `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; SharedPreferences file `labyrinth_debug` (`X/R0l`), key names only recorded: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; `enabled_feature` enum `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` logs `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`; `debug_toasts_enabled` makes `LabyrinthSyncJob` show toasts | all off; no UI writer found |
| Caravan (eSIM / plans) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), receiver `caravan.esim.EsimDownloadReceiver` (actions `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), deep-link host `caravan` under `whatsapp://`, 11 `Caravan*` ops | gate `unknown` (looks server/AB gated) |
| Hera / ARCI wearable (smart glasses) | legacy-named props: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, code in `X/F6u`, link `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); strings `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` binds `com.facebook.stella`, falls back to `com.facebook.stella_debug` only when the app is debug-signed (`Release app; not trying debug servers`) | release signature never tries the debug server |
| India UPI / payments test tooling | `psp_test_tool_enabled` (`X/JMY`), menu `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, default false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, default **true**, `IndiaUpiSimVerificationActivity`); `IndiaUpiMpinDebugActivity` string (both builds); `FBPAY_DEBUG_PIN` only a server enum value; Business has its own `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*`, no UAT prop found | UAT off |
| Test hooks in product code | `PmaGraduationNuxActivity` extra `extra_debug_skip_server_call` (default false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` builds a request with the literal `nbac_mock_appeal_token` (effect unverified); `USE_TEST_AGE_SIGNAL` shared | off |
| Components of unknown default state | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, actions `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, iOS migration export (`migration.export.*`, action `com.whatsapp.intent.action.migrate.ios.START`), India gifting (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, Garmin ConnectIQ binding | `unknown` |

### 11.3 Mechanisms present in both builds

| Mechanism | Evidence | Note |
|---|---|---|
| Debug-tools activities referenced by name but **not shipped** | strings `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; no smali class, no manifest entry | exist only in internal builds; `HomeActivity` and AI fragments (`X/4yO`, `X/55o`) handle menu id `menuitem_debug_new` (`0x7f0b2add` consumer / `0x7f0b3400` Business) with `Intent.setClassName(..., DebugToolsActivity)`; the menu item is added in code, which build type adds it is `unknown` |
| Debug-tools string registry | `X/Wu5` (consumer) / `X/WG8` (Business) map `DEBUG_TOOLS_*` keys: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config save/copy/reset/overridden; warning "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (on-demand server) | tool UI absent |
| `OsmosisImporterActivity` | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (default 3) | chat-migration importer start screen |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, label "Backup debug", `exported="false"`, views `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; referenced only by Kotlin function references `X/K1u` / `X/Gxf` | |
| Dogfooder diagnostics | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (prefs `dogfooder_diagnostics_preferences`, events `dogfooder_diagnostics_events`, tag `[DogfooderDiagnostics]`); launched from code; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, default false), direct reader use not found so the gate is `inferred` | |
| Managed-account and other debug screens | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (no intent filter); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, default false) | |
| Meta AI incognito / TEE debug | prefs `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; Compose row "Incognito use case" (`Default (gtm1/ABProp)` or custom; `X/5O0` consumer, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| VoIP debug recording | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` hard-coded `return false` after touching `waDebugBuildSharedPreferences` | release stub, compile-gated |
| Debug prefs / args | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| Beta program UI | strings "Join the beta program", "Early access to features", "Leave the beta program?"; ids `beta_optout_button`, `beta_optout_text`, `beta_text` (consumer `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); Business-only extras: waitlist text "the beta is full right now ... allow more businesses" and support topic "Question about WhatsApp Business (Beta) for Android" | |
| Dogfood nudge and internal-tester props | `SettingsTabActivity` inflates `settings_dogfooding_nudge` (`0x7f0b4025` consumer / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder") when `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, default false; verified in both); `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `InAppBugReportingActivity` with `feature_in_development_switch`), all default false | |
| Bug bash | deep-link host `whatsapp://bugbash` in both manifests; strings `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; text "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; parser `X/Hsh` (consumer) / `X/Eic` (Business) | |
| `override-abprops` deep link | `whatsapp-consumer://override-abprops` and `whatsapp-smb://override-abprops`; both parsers map the host to route code `0x9a` with an entry-point integer; the handler that consumes `0x9a` was not found | availability and internal-only status `unknown` |

Shared dev-ish AB props (read in both builds, legacy catalog default false unless noted; live per-account value server-side, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (default true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (default true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Business-only server-gated features, default off — found (2.27.2.2)

Code is present (`found`); "default off" is the code default read from the 2.26.35.8 legacy AB catalog `target_default` (tier `inferred` at 2.27.2.2); the real per-account state is `unknown`.

Method: booleans are read through `->A1J(I)Z` on the MobileConfig reader (`LX/07T` consumer, `LX/07G` Business); every integer constant passed to it was extracted: consumer 4,548 codes, Business 4,796, Business-only 546, consumer-only 298, shared 4,250; names from `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`, 115 Business-only and 90 consumer-only codes have no name there. Integer, string and JSON props were not enumerated; wrappers (`A0I`/`A0F`) not scanned, so counts are a lower bound.

| Feature | Evidence | AB props (legacy names, default) |
|---|---|---|
| AI agent (Maiba / Meta Business Agent) | `maiba.smb.*` 53 manifest components (gdrive connect, knowledge repository, partners hub, payments home, 1p calendar, rules, coaching, chat-history export, review chats, muse connect); ~46 matching ops (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: all false |
| Business Broadcast / Premium Messages | `marketingmessage*`, `marketingmessagemanagement` activities (`BbPro*` budget, messaging limits, verification, custom audiences) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; default true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, `SMBA_PREMIUM_MESSAGES_*` interactivity, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Ads (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Coexistence (Business app + Cloud API/BSP) | `coexistence.*`, `Coex*` ops, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; consumer-side `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (consumer-only code, false) |
| Multi-device agents | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), chat-assignment props: false |
| Catalog / orders / checkout / appointments / pages | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| "Project Waldo" business directory | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Windows/XDR handoff | Business-only code | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| Reach-out timelock UI, protected business accounts, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Business-only dev-flavoured props | verified readers in 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, `X/5kd` bizalerts repository), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); also `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), many kill-switches | default false except noted |

Code-to-behaviour verification: seven codes spot-checked in 2.27.2.2, `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) and `0x5926`, `0x1128` (both builds; `0x278f` and `0x82a` are also read in `SettingsTabActivity`), all matched their legacy names; a single code can still have been re-used (`inferred`).

---

## 13. Summary

Confirms the expected shape going in — catalog, business-profile/verification, labels, quick-replies/greeting/away messaging, agent/multi-device auth cluster in Business-only code, with the viewing/display half of each shared with consumer — and adds two findings not anticipated:

1. **`facebook-schema` is where the real Business-specific GraphQL surface lives** (215 Business-only ops: AI-coach/knowledge-base, MAIBA, lead-gen, auth-agent, coexistence, CTWA ads, catalog write ops, marketing broadcast, billing), not the main `mex`/`wamo` catalogs, which are byte-identical op-name sets between the two apps.
2. **Business bundles a full React Native + Fresco stack** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`) entirely absent from consumer, at both the package and native-library level — most plausibly backing ads-creation screens, but the exact feature boundary is not confirmed without a scoped decompile.

The proto/wire-schema diff could not be done this pass (§8) and is recorded as unknown, not inferred-same.

**2.27.2.2 update:** the same shape holds. Business-only surface grew (53 exclusive package roots, 230 `facebook-schema` ops; `maiba` is now a shared root with one consumer class), `mex`/`wamo` are still identical (260/22 ops) and no shared op differs in `doc_id`. The RN route table is all billing (19 routes, §3.1). A name-independent proto comparison finds 944 of 969 Business classes structurally identical to consumer ones (§8.1, inferred near-subset). Business native libraries were not re-diffed (§4). Re-verified on 2.27.2.2 except §4.

**Version-spanning update (2.26.37.6 to 2.27.2.2):** across five build pairs `mex`/`wamo`/`_client-persist` never diverge, the Business-only `facebook-schema` surface grows monotonically (188, 197, 215, 223, 230 ops) with the growth in AI/agent, Broadcast Pro and CTWA ops (§5.4), Business-only package roots grow 44, 43, 48, 53 while consumer-only roots hover at 9-14 with `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` moving in and out of the exclusive sets (§2.4), the `Message` container is identical in both variants at 110 fields (2.26.37.6) and 119 (2.26.49.x, 2.27.2.2) and `w:biz_utils` stays the single Business-only namespace (§10), and the manifest picked up one Business-only exported service (`SmbLinkingService`) from 2.26.49.5 (§6.2). Developer/debug surfaces are mostly dead or release-stubbed in both builds (`debuggable="false"` in both; Business RN `DevSettingsActivity` unreferenced, Insights MOCK throws in release, `DebugToolsActivity` referenced but not shipped, §11); Business-only server-gated features (Maiba, Broadcast Pro, Meta Verified, CTWA, coexistence) ship with code defaults off and unknown live state (§12). Everything is static (`found`/`inferred`); nothing was `tested`.
