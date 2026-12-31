# WhatsApp Payments — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** in-chat payment message types (`sendPaymentMessage`, `requestPaymentMessage`, `declinePaymentRequestMessage`, `cancelPaymentRequestMessage`, split payments, payment invite/reminder) and their proto fields, multi-rail client architecture (India UPI, Brazil Pix, Mexico, Indonesia, generic "UPR" rail), VPA/bank-account linking and UPI onboarding flow, the embedded NPCI "Common Library" (CL) credential/PIN/device-binding layer, transaction-status sync, encryption layering (chat E2E vs NPCI credential blob), GraphQL/MEX payment operations (doc_ids), NPCI OTP auto-read rules, feature flags, decline/error-code handling

---

## 1. What it is (overview)

WhatsApp Android ships one shared in-chat payment protocol (proto message types carried inside the normal E2E `Message`) plus several country-specific payment *rails*, each with its own onboarding UI, GraphQL operations, and (for India) an embedded third-party credential library. All findings are static analysis of the decompiled APK; nothing was captured on the wire. Tiers: **found** = read directly in code/assets, **inferred** = deduced from code, **unknown** = not resolved. Obfuscated names are per-build and were resolved in 2.26.41.6 from stable strings (`FIELD_NUMBER` constants, AIDL interface names, GraphQL operation catalogs, asset file names). **(2.27.2.2)** Every obfuscated id in the body below is the 2.26.41.6 id unless tagged otherwise; the 2.27.2.2 ids that were re-resolved are in section 1.1. Wire facts (field numbers, doc_ids, flag ids, notification types, string keys) were re-checked against 2.27.2.2 and are tagged where they changed.

| Layer | 2.26.41.6 name / path | Role |
|-------|------------------------|------|
| Chat message protocol | `DSJ` SendPaymentMessage, `C30605DSz` RequestPaymentMessage, `C30502DPa` DeclinePaymentRequestMessage, `DPZ` CancelPaymentRequestMessage, `DT0`/`C30535DQh` split payment, `C30586DSg` PaymentInviteMessage, `C43112IrN` PaymentReminderMessage, `DTS` PaymentInfo | fields in section 2 |
| Rail packages | `com.whatsapp.payments.{common,indiaupi,brazilpay,mexico,indonesia,globalorder,upr,dcp,remittances,split,paymentkey,productinfra,integrity,phoenix}` | one package per market/rail, section 3 |
| India UPI credential library | `org.npci.upi.security.{services,pinactivitycomponent}` (`CLRemoteService`, `CLRemoteServiceImpl`, `BinderC48420LDc`, `GetCredential`) | embedded NPCI "Common Library" (CL), section 6 |
| OTP auto-read | `assets/npci/npci_otp_rules.json`, consumer `org.npci.upi.security.pinactivitycomponent.C0315u` | section 10 |
| GraphQL/MEX catalog | `assets/whatsapp-android-www_client_persist_ids.json` (schema `whatsapp`), `whatsapp-android-mex_client_persist_ids.json` (schema `whatsapp_mex`) | doc_ids, section 9 |
| Server push handler | `C24410wL` ("PaymentsMessageHandler", log tag `PaymentsMessageHandler`) | `<notification type="pay\|upi\|fbpay\|transaction\|account-recovery\|alert\|...">`, section 8 |
| Transaction object | `F7F` (local transaction row), `DTS` (wire/history-sync PaymentInfo), built by `EKY.A00` | section 8 |

Rails identified from package/class names (found): **India UPI** (`indiaupi`), **Brazil Pix** (`brazilpay`), **Mexico** (`mexico`), **Indonesia** (`indonesia`), plus a rail-agnostic "**UPR**" package (`upr` — onboarding, account management, bubble UI) and a legacy Meta Pay/Novi reference still present in enum/notification code (`FBPAY`, `NOVI`) though those services are long defunct — kept here only because the literal strings still exist in 2.26.41.6. Evidence below is tagged **India/UPI-specific** or **general** per section; do not assume UPI findings apply to Pix/Mexico/Indonesia.

### 1.1 Id map 2.26.41.6 → 2.27.2.2 (2.27.2.2, found)

All ids rotated. 2.27.2.2 ids come from the proto extraction (`Tools/proto-extractor/research/2.27.2.2`, name-independent field signature match) and `rg` on the 2.27.2.2 smali tree; names are the readable proto names, the ids are build-specific.

| Entity | 2.26.41.6 | 2.27.2.2 |
|---|---|---|
| SendPaymentMessage | `DSJ` | `C0192D8g` |
| RequestPaymentMessage | `C30605DSz` | `D9T` |
| DeclinePaymentRequestMessage | `C30502DPa` | `C0033D2a` |
| CancelPaymentRequestMessage | `DPZ` | `D2Z` |
| PaymentInviteMessage | `C30586DSg` | `C0189D8d` |
| PaymentReminderMessage | `C43112IrN` | `IBb` |
| SplitPaymentMessage / SplitPaymentUpdateMessage / SplitPaymentParticipant | `DT0` / `C30535DQh` / `C30558DRe` | `D9U` / `D5E` / `D75` |
| PaymentInfo | `DTS` | `DA9` |
| Money / MessageKey / PaymentBackground / MediaData | `C30561DRh` / `BD5` / `DTJ` / `C30588DSi` | `D77` / `D8D` / `C0232D9u` / `C0194D8i` |
| Message / WebMessageInfo / ContextInfo | `C30628DTw` / `C30626DTu` / `C30617DTl` | `C0260DAz` / `DAr` / `C0242DAe` |
| PaymentsMessageHandler | `C24410wL` | `X.15C` (`smali/X/15C.smali`, log strings `onPaymentTransactionStatusUpdate`, `onPaymentConsumerStatusUpdate`) |
| Payments prefs accessor (`com.whatsapp_payment_preferences`) | n/a | `X.15R.A03()` (research archive g18) |
| Error-map manager | unknown | `X.IFM` + callback `X.Jfi` (section 12.3) |
| NPCI CL consumer (OTP) | `C0315u` | `o000O0O0` (section 10) |
| CL AIDL binder, cl18 mirror | `BinderC48420LDc` | `X.UbX` (section 6.4) |
| `PaymentsMexGraphQlClient$ApiEventCallBuilder` | same name | same name (class still present, `com.whatsapp.payments.indiaupi.common.graphql`) |

`F7F` (local transaction row), `EKY.A00` (PaymentInfo builder), `D8X.A00`/`C13G`, the USync enum ids in section 8.2 and the `C42325Iq9`/`C42327IqB`/`RunnableC42211IoJ` shared callers in section 9.2 were **not** re-resolved in 2.27.2.2; they stay as 2.26.41.6 ids.

---

## 2. Payment message types and proto fields

### 2.1 Placement in `Message` (found)

All payment message types are direct fields of the top-level `Message` proto (`C30628DTw`, same class documented in `WA_MESSAGE_SECRETS.md`). Most payment sub-messages do **not** expose public `FIELD_NUMBER` constants on `Message` itself; the numbers below were recovered by decoding the class's packed `GeneratedMessageLite` message-info string (a reproducible 2-or-3-char-per-field encoding: field-number char, type-marker char, has-bit-index char; the has-bit index increments by exactly one per entry across the full ~150-field message, which is a strong internal consistency check on the decode).

| Field (Message) | Number | Type |
|---|---|---|
| `sendPaymentMessage` | **16** | `SendPaymentMessage` (`DSJ`) |
| `requestPaymentMessage` | **22** | `RequestPaymentMessage` (`C30605DSz`) |
| `declinePaymentRequestMessage` | **23** | `DeclinePaymentRequestMessage` (`C30502DPa`) |
| `cancelPaymentRequestMessage` | **24** | `CancelPaymentRequestMessage` (`DPZ`) |
| `paymentInviteMessage` | **44** | `PaymentInviteMessage` (`C30586DSg`) |
| `splitPaymentMessage` | **125** (2.27.2.2; same number in the 2.26.41.6 extraction) | `SplitPaymentMessage` (`DT0`; 2.27.2.2 `D9U`) |
| `splitPaymentUpdateMessage` | **128** (2.27.2.2; same in 2.26.41.6) | `SplitPaymentUpdateMessage` (`C30535DQh`; 2.27.2.2 `D5E`) |
| `paymentReminderMessage` | **124** (2.27.2.2; same in 2.26.41.6) | `PaymentReminderMessage` (`C43112IrN`; 2.27.2.2 `IBb`) |

Numbers 16/22/23/24/44 re-confirmed in the 2.27.2.2 proto extraction (found). The stanza-level `<message type="pay">` classifier (shared with other add-on types) is documented in `WA_MESSAGE_SECRETS.md` section on the type chooser (`AbstractC30999De0.A02`); not re-derived here.

### 2.2 SendPaymentMessage (`DSJ`, found)

| Field | Number | Type | Use |
|---|---|---|---|
| `noteMessage` | **2** | `Message` (`C30628DTw`) | the "note" attached to a payment is itself a full `Message` (normally carries only an `extendedTextMessage` or sticker) |
| `requestMessageKey` | **3** | `MessageKey` (`BD5`) | present when this send is a reply to a prior `requestPaymentMessage` |
| `background` | **4** | `PaymentBackground` (`DTJ`) | section 2.7 |
| `transactionData` | **5** | string | opaque; default value in decompiled source is a shared empty-string constant, not a real default |
| `gift` | **6** | `Gift` (2.27.2.2 `C0195D8j`) | **(added after 2.26.41.6; first seen in the 2.26.48.10 extraction, present in 2.27.2.2, found)** sub-fields `version` **1** uint32, `look` **2** string, `design` **3** uint32, `seed` **4** int64, `occasion` **5** enum (`DdP`, labels erased). Ties to the India UPI gifting UI `com.whatsapp.payments.indiaupi.gifting.*` (`IndiaUpiGiftActivity`, `GiftRevealActivity`, `GiftBubbleArtView`; consumer-only per research archive, found); the link field to UI is `inferred` from names |

Field number 1 is unused/reserved (no `FIELD_NUMBER` constant for it).

### 2.3 RequestPaymentMessage (`C30605DSz`, found)

| Field | Number | Type | Use |
|---|---|---|---|
| `currencyCodeIso4217` | **1** | string | ISO 4217 code |
| `amount1000` | **2** | uint64 (corrected: was written int64; extraction shows `uint64` in 2.26.41.6 and 2.27.2.2) | amount × 1000 (fixed-point, no decimals in the wire value) |
| `requestFrom` | **3** | string | requester identifier (JID string observed in call sites) |
| `noteMessage` | **4** | `Message` | same pattern as 2.2 |
| `expiryTimestamp` | **5** | int64 | unix seconds |
| `amount` | **6** | `Money` (`C30561DRh`) | structured amount, section 2.7 |
| `background` | **7** | `PaymentBackground` (`DTJ`) | section 2.7 |

### 2.4 DeclinePaymentRequestMessage / CancelPaymentRequestMessage (found)

Both messages are minimal — a single field referencing the original request:

| Class | Field | Number | Type |
|---|---|---|---|
| `DeclinePaymentRequestMessage` (`C30502DPa`) | `key` | **1** | `MessageKey` (`BD5`) |
| `CancelPaymentRequestMessage` (`DPZ`) | `key` | **1** | `MessageKey` (`BD5`) |

**Neither message carries a reason/error code field.** Decline and cancel are protocol no-ops beyond "this request (identified by `key`) is declined/cancelled" — any reason text shown in the UI is local only, not part of the wire payload (found: no second field exists on either class; see section 12).

### 2.5 Split payments (found)

`SplitPaymentMessage` (`DT0`):

| Field | Number | Type |
|---|---|---|
| `splitId` | **1** | string |
| `totalAmount` | **2** | `Money` |
| `description` | **3** | string |
| `requesterJid` | **4** | string |
| `participants` | **5** | repeated `SplitPaymentParticipant` (`C30558DRe`) |
| `createdAtMs` | **6** | int64 |
| `contextInfo` | **17** | `MessageContextInfo`-like (`C30617DTl`; in 2.27.2.2 field 17 is `C0242DAe`, whose first fields `stanzaId` 1 / `participant` 2 match `ContextInfo`, so "MessageContextInfo-like" is better read as `ContextInfo`) |

`SplitPaymentParticipant` (`C30558DRe`; 2.27.2.2 `D75`): `jid` (**1**, string), `amount` (**2**, `Money`), `status` (**3**, enum `Dc9`, labels erased) (found in the 2.27.2.2 extraction).

`SplitPaymentUpdateMessage` (`C30535DQh`): `splitId` (**1**, string), `participantJid` (**2**, string) — a per-participant status ping, no amount/status payload of its own.

### 2.6 PaymentInviteMessage / PaymentReminderMessage (found)

`PaymentInviteMessage` (`C30586DSg`): `serviceType` (**1**, int/enum — ties to the `UPI`/`PIX`/`NOVI`/`FBPAY` service codes seen in section 8), `expiryTimestamp` (**2**, int64), `incentiveEligible` (**3**, bool), `referralId` (**4**, string), `inviteType` (**5**, int/enum).

`PaymentReminderMessage` (`C43112IrN`):

| Field | Number | Type |
|---|---|---|
| `reminderId` | **1** | string |
| `instanceId` | **2** | string |
| `description` | **3** | string |
| `frequency` | **4** | int/enum |
| `status` | **5** | int/enum |
| `payeeVpa` | **6** | string |
| `payeeJid` | **7** | string |
| `payerJid` | **8** | string |
| `amount` | **9** | `Money` |

`payeeVpa` (field 6) is a **literal VPA field in the wire protocol** — direct proto-level confirmation that UPI virtual payment addresses travel inside chat messages, not just through GraphQL side-channels.

### 2.7 Supporting types (found)

| Type | Class | Fields |
|---|---|---|
| `Money` | `C30561DRh` | `value` (**1**, int64), `offset` (**2**, uint32 — decimal-point offset; corrected from int32, extraction shows `uint32` in both versions), `currencyCode` (**3**, string) |
| `MessageKey` | `BD5` | `remoteJid` (**1**, string), `fromMe` (**2**, bool), `id` (**3**, string), `participant` (**4**, string) |
| `PaymentBackground` | `DTJ` | `id` (**1**, string), `fileLength` (**2**, uint64), `width` (**3**, uint32), `height` (**4**, uint32), `mimetype` (**5**, string), `placeholderArgb` (**6**, fixed32), `textArgb` (**7**, fixed32), `subtextArgb` (**8**, fixed32) (types corrected to the extraction in 2.26.41.6/2.27.2.2; the report previously wrote int64/int32), `mediaData` (**9**, `MediaData` `C30588DSi`), `type` (**10**, enum) |

### 2.8 PaymentInfo — transaction status object (found)

`DTS` ("PaymentInfo") is **not** a chat message type; it is attached to `WebMessageInfo` (`C30626DTu`, the history-sync/companion carrier documented in `WA_MESSAGE_SECRETS.md`) as `paymentInfo_` and `quotedPaymentInfo_`. It represents the current known status of a payment transaction, built from the local transaction row by `EKY.A00`:

| Field | Number | Type | Note |
|---|---|---|---|
| `currencyDeprecated` | **1** | enum | legacy |
| `amount1000` | **2** | uint64 | (type corrected from int64) |
| `receiverJid` | **3** | string | |
| `status` | **4** | enum | coarse status |
| `transactionTimestamp` | **5** | uint64 | (type corrected from int64) |
| `requestMessageKey` | **6** | `MessageKey` | |
| `expiryTimestamp` | **7** | uint64 | (type corrected from int64) |
| `futureproofed` | **8** | bool | set when the sender's local transaction object has no resolvable currency/amount (schema-evolution escape hatch) |
| `currency` | **9** | string | |
| `txnStatus` | **10** | enum | finer-grained status (NPCI-level), separate enum from `status` |
| `useNoviFiatFormat` | **11** | bool | legacy Meta Pay/Novi display-format flag |
| `primaryAmount` | **12** | `Money` | |
| `exchangeAmount` | **13** | `Money` | cross-currency display |

The `status`/`txnStatus` enum constant **names** are erased by the obfuscator at the javalite-bytecode level (only ordinals + `EnumVerifier` classes remain); their ordinal→label mapping is `unknown` from this pass. `EKY.A00` reads the local transaction object's currency/amount and, when absent, sets `futureproofed=true` instead of guessing — found in code (`f7fA00.A03 == 5 || !f7fA00.A0N()` guard).

---

## 3. Multi-rail client architecture ("payment-common-library")

Payment code is organized as one shared UI/infrastructure package plus one package per market rail (found, from package layout under `com.whatsapp.payments`):

| Package | Rail | Content (found) |
|---|---|---|
| `common` | shared | `p144ui` (generic payment bottom sheets, settings, transaction history, method pickers), `pin` (PIN entry UI shared across rails), `paymentkeys`, `compliance`, `care` (CSAT), `qpl` (quality/perf logging markers) |
| `indiaupi` | India UPI | onboarding, bank/VPA linking, mandates, bill payments, UPI Lite, QR, account recovery — section 4 |
| `brazilpay` | Brazil Pix | Pix key management, biometric/passkey enrollment, CPF |
| `mexico`, `indonesia` | local rails | present as packages; not explored beyond existence in this pass (`unknown` detail) |
| `upr` | rail-agnostic | `nux` (onboarding), `accountmanagement`, `bubble` (in-chat payment-options sheet), `shared` (institution/account-type pickers) — maps to the `GenUprPaymentConfig`/`GenUprPaymentConfigForViewer` GraphQL ops (section 9); "UPR" expansion not spelled out in any string found (`inferred`: "Universal/Unified Payment Rail") |
| `mpwwallet`, `alerts` | mixed | **(2.27.2.2, found)** present as packages under `com.whatsapp.payments`: `mpwwallet` = `MpwWalletActivity`/`MpwWalletSectionView` (first documented by the research archive in 2.26.45.10, ties to the `WaWallet*` ops), `alerts` = `AlertCardListActivity`/`AlertCardListFragment`; not in the 2.26.41.6 package list above |
| `globalorder`, `remittances`, `split`, `paymentkey`, `productinfra`, `integrity`, `dcp`, `phoenix` | mixed | present as packages (all still present in 2.27.2.2 consumer); `integrity` holds a payment "friction" bottom sheet (risk/step-up UI), `dcp` and `phoenix` had no files resolved under their top two directory levels in this pass (`unknown`) |

Cross-rail GraphQL transport is wrapped by `PaymentsMexGraphQlClient$ApiEventCallBuilder` (`com.whatsapp.payments.indiaupi.common.graphql`, despite the package name it is the shared MEX call wrapper, found) — it decorates every payment MEX call with QPL/event-logging start/success/failure callbacks (`FDA.BYz`) before delegating to the underlying `InterfaceC17070jD` transport. This is the closest match in this build to a "payment common library" at the **client** level: one obfuscated call-wrapper class, reused by India UPI's GraphQL managers (`IndiaUpiChangeMpinGraphqlManager`, `IndiaUpiCheckBalanceGraphqlManager`, `IndiaUpiEnrollIncentiveGraphqlManager`, etc. — found, same package). **(2.27.2.2)** `PaymentsMexGraphQlClient$ApiEventCallBuilder`, `IndiaUpiChangeMpinGraphqlManager` and `IndiaUpiEnrollIncentiveGraphqlManager` still exist in `indiaupi.common.graphql`; a class named `IndiaUpiCheckBalanceGraphqlManager` was **not** found (the `CheckUpiBalance` string now sits in obfuscated `X.K3A`; `IndiaUpiCheckBalanceActivity` exists in `indiaupi.ui`). The same package also holds `IndiaUpiGetAccountsGraphqlManager`, `IndiaUpiGetBankListGraphqlManager`, `IndiaUpiGetPaymentLinkMetadataGraphqlManager`, `IndiaUpiCheckDeviceRegistrationGraphqlManager`, `IndiaUpiGraphqlQueryExecutor`, `IndiaUpiGraphqlRequestRunner` (found).

Separately, India ships an embedded **third-party** library under the NPCI-owned package `org.npci.upi.security.*` (not `com.whatsapp.*`) — this is the "CL" ("Common Library") referenced by NPCI's own `.properties` assets (`version.properties`, `validation.properties`, `cl-*.properties`) and is covered in section 6. **(2.27.2.2)** Business `com.whatsapp.w4b` ships its own `payments.indiaupi.smb.*` / `brazilpay.smb.*` code (research archive, found) and, of the CL assets, only `version_cl_1.5.properties`; no `org/npci` smali reference was found in Business (research archive recheck, found). All CL findings below are consumer-only. The NPCI assets' own vocabulary (`salt`, `payInfo`, `controls`, `configuration`, `trust`, `keyXmlPayload`, `keyCode`) matches the exact bundle-key strings found in this build's `CLRemoteService.Acc`/`Acf` implementations (section 6) — direct corroboration, in this build, of an earlier assets-only analysis. The literal expansion "Common Library" is still not spelled out anywhere as a string (`inferred`, now corroborated by the `CLRemoteService`/`CLResultReceiver`/`CLRemoteServiceImpl` class names themselves, which is new evidence this pass).

---

## 4. VPA / bank-account linking and UPI onboarding (India-specific)

Activity names recovered from `com.whatsapp.payments.indiaupi.*` (found, class existence and naming only — exact navigation order between them is `inferred` from naming and NOT traced via intent graphs in this pass):

| Step | Activity/Fragment |
|---|---|
| Entry / value props | `IndiaUpiPaymentsValuePropsActivity`, `IndiaUpiPaymentsValuePropsBottomSheetActivity`, `IndiaUpiPaymentsTosActivity` |
| SIM verification | `IndiaUpiSimPickerDialogFragment`, `IndiaUpiSimVerificationActivity` |
| Bank selection | `IndiaUpiBankPickerActivity` (`onboarding` package), `IndiaUpiBankAccountPickerActivity` |
| Identity/card verification | `IndiaUpiDebitCardVerificationActivity`, `IndiaUpiAadhaarCardVerificationActivity`, `IndiaUpiDobPickerActivity` |
| Device binding | `IndiaUpiDeviceBindStepActivity` (see section 6 for the crypto behind this step) |
| PIN set-up | `IndiaUpiPinPrimerDialogFragment` / `...FullSheetActivity`, `IndiaUpiPinHandlerActivity`, `IndiaUpiPinSetUpCompletedActivity`, `IndiaUpiChangePinActivity`, `IndiaUpiForgotPinDialogFragment` (**2.27.2.2: this one class name was not found in the smali tree; the other names in this table were all found**) |
| Completion | `IndiaUpiBankAccountAddedLandingActivity`, `IndiaUpiPaymentsAccountSetupActivity` |
| Number-to-VPA mapper | `IndiaUpiMapperValuePropsActivity` → `IndiaUpiMapperLinkActivity` → `IndiaUpiMapperPendingActivity` → `IndiaUpiMapperConfirmationActivity`; `IndiaUpiCreateCustomNumberActivity` for a non-default mobile number |
| VPA contact resolution | `IndiaUpiVpaContactInfoActivity`, `IndiaUpiSendPaymentToVpaFragment` |

"Mapper" here is NPCI's own term for the phone-number↔VPA directory service; the four `mapper.register.*` activities implement that specific registration sub-flow (found: package path `indiaupi.p148ui.mapper.register`).

Linking-relevant GraphQL operations with call-site-verified variables (found at 2.26.41.6; doc_ids re-checked against the 2.27.2.2 asset, from `com.whatsapp.payments.indiaupi.common.graphql.*` and related `X/*` classes; see section 9 for the full catalog):

| Operation | doc_id | Variables (found) |
|---|---|---|
| `GetUpiBankList` | `27764018976534565` | `account_type`, `provider_type`, `request` |
| `GetUpiAccounts` | `25691302307224710` | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `GetUpiToken` | `37628063080114238` (**changed since 2.26.41.6, re-read in 2.27.2.2**: rotated at 2.26.47.6, was `25639185495767704`) | `challenge`, `device_id`, `token_type`, `provider_type` |
| `GenCreatePaymentKey` | `24662763616751127` | `add_bank`, `account_holder_name`, `display_name`, `payment_method_type`, `payment_account`, … (noisy superset, caller shared across several ops — see section 9 caveat) |
| `SetUpiChangeMpin` | `27149786891388216` | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |

---

## 5. Payment setup / onboarding (general, cross-rail)

The `upr` package implements a rail-agnostic onboarding shell: `UprOnboardingActivity` → `UprOnboardingFragment` → `UprAccountTypePickerBottomSheet` → `AddPaymentMethodFragment` / `UprInstitutionPickerBottomSheet` (found, class names only; flow order `inferred`). Account management after setup goes through `UprAccountManagementActivity`/`UprAccountManagementListFragment`, and the in-chat payment trigger surfaces via `UprPaymentOptionsBottomSheet`/`UprPaymentAccountDetailBottomSheet` ("bubble" package — the floating payment-options sheet opened from a chat).

Server-side configuration for this shell is fetched via `GenUprPaymentConfig` (doc_id `26905963415743456`) and `GenUprPaymentConfigForViewer` (doc_id `37307071662269517`) — found in the doc_id catalog, not independently call-site-verified this pass (`unknown` variables). **(2.27.2.2)** both doc_ids unchanged (found in the 2.27.2.2 www asset).

---

## 6. NPCI "Common Library" (CL): credential, PIN and device binding (India/UPI-specific)

### 6.1 Architecture (found)

India UPI PIN entry and bank-credential handling is delegated to an embedded, NPCI-owned Android AIDL service, entirely separate from WhatsApp's own `com.whatsapp.*` code:

```
org.npci.upi.security.services.CLRemoteService      <- AIDL interface
org.npci.upi.security.services.CLResultReceiver     <- AIDL callback interface
org.npci.upi.security.pinactivitycomponent.CLRemoteServiceImpl  <- Android Service, binds the AIDL
org.npci.upi.security.pinactivitycomponent.BinderC48420LDc      <- Binder implementation of CLRemoteService
org.npci.upi.security.pinactivitycomponent.GetCredential        <- PIN-entry Activity launched by the binder
org.npci.upi.security.pinactivitycomponent.Keypad               <- on-screen keypad widget
```

`CLRemoteService` methods (found, interface signatures): `AQR(otpResultJson)`, `AZO(mode, nonce)` (device-binding challenge/response, section 6.2), `Acc(...)`/`Acf(...)` (launch the PIN activity with a credential bundle), `BBj(...)` (balance read), `BVz/CRh/CRi(...)` (device-cert / state validation), `BW1()` (device integrity check).

### 6.2 Device binding and credential exchange (found)

`BinderC48420LDc.AZO(mode, nonce)`:
- "initial" mode: builds `deviceId|randomHex|nonce`, RSA-encrypts it against a bundled NPCI certificate (`MYU.A00`), base64-encodes, returns `"2.3-v1.8|" + ciphertext`. The `2.3-v1.8` prefix is a hardcoded CL protocol-version tag (found literal).
- subsequent mode: derives an AES key from the stored credential record, AES/GCM-encrypts the same `deviceId|randomHex|nonce` triple with a fresh random IV, returns `ciphertext|iv` under the same version prefix.

`BinderC48420LDc.Acc`/`Acf` build a `Bundle` with keys `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` and start the `GetCredential` activity with it (found, literal string keys) — this is the exact vocabulary an earlier assets-only analysis of `version.properties`/`validation.properties` inferred the "CL" scheme would use (`salt`, `payInfo`); this build's code confirms those are real runtime bundle keys, not just asset-file placeholders.

`C51962N8y` (crypto helper used throughout the binder):
- `A00`: generates an **RSA-2048 keypair inside the Android KeyStore**, `CN=NPCI_CERT`, SHA-512/PSS, requires secure hardware (`isInsideSecureHardware()`, throws otherwise) and (SDK-dependent) user authentication within a short validity window — this is the device-binding key.
- `A03`/`A04`: AES/GCM-NoPadding, 128-bit tag, explicit caller-supplied key and IV — session-level encrypt/decrypt.
- `A02`: SHA-256 digest (challenge hashing).
- `A01`: decrypts a `ciphertext|iv`-shaped string using a stored AES key — paired with `AZO`'s output format above.

`BinderC48420LDc.BW1()` runs a root/tamper check (build tags, common `su` binary paths, `which su` probe) **and** verifies the RSA key just generated is StrongBox/TEE-backed; a failed check causes `BW1()` to return `false`, which gates the credential-issuance path upstream (found: boolean return consumed by `CRh`/`CRi` logic paths, not independently traced to a UI message).

### 6.3 What this means for message content

The UPI MPIN itself never appears in a chat message or in this report's section-2 proto fields — it is handled entirely inside the `GetCredential` activity and exchanged with the issuer bank/NPCI switch through the RSA/AES layer above, producing an opaque *credential blob* that is what eventually reaches GraphQL variables such as `new_mpin`/`old_mpin`/`mpin` in `SetUpiChangeMpin`/`CheckUpiBalance` (section 9). That the string a GraphQL variable actually carries is already NPCI-encrypted (rather than client-plaintext protected only by TLS) is **inferred** from the purpose of the CL flow that precedes the call, not independently confirmed by reading the GraphQL call site's byte content.

### 6.4 2.27.2.2 layout: two CL generations side by side (found unless tagged)

The 6.1/6.2 class names are 2.26.41.6. In 2.27.2.2 the same CL concepts ship twice in the consumer app (Business: no CL code, section 3):

| Aspect | Legacy mirror `com.whatsapp.npci.cl18.org.npci.upi.security.*` | Top-level `org.npci.upi.security.*` |
|---|---|---|
| Manifest | `CLRemoteServiceImpl` service (action `com.whatsapp.npci.cl18.org.npci.upi.security.services.CLRemoteService`), `GetCredential`, `UserAuthInfoActivity` | `GetCredential`, `UserAuthInfoActivity` with `android:process=":npci"`, plus host service `com.whatsapp.security.npci.NpciClHostService` in `:npci` |
| AIDL binder | `X.UbX` implements the cl18 `CLRemoteService`; interface methods `AjX`, `AjY`, `BIi`, `Bb2`, `Bb3`, `Ci5`, `Ci6`, `execute`, `getChallenge`, `registerApp` | `CLRemoteService` with readable names: `execute`, `getBalance`, `getChallenge`, `getClVersion`, `getConsentData`, `getCredential`, `getCredentialIntent`, `isBound`, `isOfflineSupported`, `offlineTxnFlow`, `registerApp`, `registerState`, `registerVaultOnboarding`, `removeBioAuthData`, `unBindData`, `unBindDevice`; facade `org.npci.upi.security.services.CLServices` with service types `UPI` and `ERUPEE` |
| Bundle keys | `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` in `AjX`/`AjY` (also `org.npci.upi.language.pref`) | same keys in `o0000O00` / `OooOo` |
| `2.3-v1.8\|` tag | `X.UbX.getChallenge` (also `X.VMx`) | `o000000O`, `Oooo000` |

Mapping of the 6.1 method names onto the cl18 interface is **inferred** from shared string literals, not traced method by method: `Acc`/`Acf` → `AjX`/`AjY` (bundle build), `AZO` → `getChallenge` (`initial` mode, `\|` join, `AES/GCM/NoPadding`, `2.3-v1.8\|`), `BW1` → `Bb3` (`test-keys`, `su` paths, `which su`, AndroidKeyStore, RSA, `demo_key`), `CRh`/`CRi` → `Ci5`/`Ci6` (`STATE`/`DEVICE-CERT`, `ACSTATUS`/`DA`), `BBj` → `BIi` (`BAL`, `PendingTxn`, `ServerRiskParams`), `AQR` → `execute` (`TRIGGERED_OTP_RESPONSE`, `TRIGGERED_AADHAAR_OTP_RESPONSE`). Which generation the payment flow selects at runtime is `unknown` (also unknown in the research archive).

Key material (2.27.2.2): `CN=NPCI_CERT` is set in the shared static helper `X.UZJ.A0l`; callers are `X.Vsk` (RSA-2048, OAEP encryption padding, purposes encrypt+decrypt), top-level `o0ooOOo` and legacy `X.WGu` (RSA with SHA-512 digest and PSS signature padding, user-authentication required; `isInsideSecureHardware` is read in both). **New vs 6.2:** the top-level `o0ooOOo` and `Oooo0` set `setAttestationChallenge` (hardware key attestation); `X.WGu` does not (found). The 6.2 claim "RSA-2048, SHA-512/PSS, secure hardware" is therefore confirmed for the legacy path and still unverified in key size for the PSS key in the top-level path.

---

## 7. Encryption layering: chat E2E vs NPCI credential blob

Two independent encryption layers are involved in a payment, and they must not be confused (section 13):

| Layer | Protects | Mechanism | Evidence |
|---|---|---|---|
| Chat message E2E | the whole `Message` proto, including every field in section 2 (amount, note, VPA in `payeeVpa`, JIDs, `MessageKey` references) | WhatsApp's standard Signal-protocol/Noise session encryption — out of scope for this report, see other RE reports for that layer | not re-derived here |
| NPCI credential/device-binding blob | MPIN, device-binding challenge/response, risk-check payloads exchanged with the issuer bank via NPCI | RSA-2048 (KeyStore, TEE-bound, `CN=NPCI_CERT`) for device binding; AES/GCM-128 with explicit IV for session data; SHA-256 for challenge hashing | section 6.2, found |

The second layer is **India/UPI-specific** and runs underneath / before the GraphQL call, never inside the chat `Message` proto. There is no payment-specific AES/RSA layer found for Brazil Pix or Mexico in this pass (`unknown` — not explored).

---

## 8. Transaction status sync

### 8.1 Local object and history sync (found)

`F7F` is the in-memory/local payment-transaction object (fetched via `D8X.A00(c13g)` from the generic message row `C13G`). `EKY.A00` converts it into the wire-level `PaymentInfo` (`DTS`, section 2.8) attached to `WebMessageInfo.paymentInfo_`/`quotedPaymentInfo_` for history-sync/companion export.

### 8.2 Server-pushed status updates (found, `C24410wL` "PaymentsMessageHandler"; **2.27.2.2: `X.15C`**)

The client-facing push channel is a `<notification>` stanza with a `type` attribute dispatched by `PaymentsMessageHandler.A0A`. Observed `type` values and their handling. **(2.27.2.2)** Re-confirmed in `X.15C`: literals `pay` (+ `hash`), `upi`, `fbpay`, `transaction`, `account-recovery`, `alert`, `step_up`, `merchant_status`, `merchant-update`, `kyc-state`, `alias`, `invite`, `document_verification_status`, `age_verification_update`, and log strings `onPaymentTransactionStatusUpdate` / `onPaymentConsumerStatusUpdate` all present; additional literals seen there: `account-info`, `account-status`, `card-update`, `onPaymentMerchantStatusUpdate`, `remittance`, `pix_underage_restricted`, `payment_status_update_action_pix_native`, `youth_age_notification` (found, handling not traced):

| `type` | Handling |
|---|---|
| `pay` (with `hash`) | base64 hash decoded, queued as a side-list USync refresh (`EnumC21760rz.A0Q`, `C21820s6.A0N` protocol set) — reuses the USync mechanism documented in `WA_USYNC.md` rather than carrying the status itself |
| `transaction` | parses the transaction via `C24880x6.A07`, logs `onPaymentTransactionStatusUpdate`, updates the local `F7F`, surfaces a transaction error string to any attached UI (`InterfaceC35566Fb1.BIp`), and (gated by flags **1746** + **5049**) can build an order-summary "custom item" card for a post-payment education nudge |
| `upi` | `consumer_status{value,dhash}` → `onPaymentConsumerStatusUpdate` (India-specific consumer-eligibility ping, distinct from transaction status) |
| `fbpay` | legacy Meta Pay eligibility ping, same handler path as `upi` with a different offer-map key |
| `account-recovery` | `service=UPI` or `service=BR`; drives the India/Brazil account-recovery flows, gated by flags **1644**/**2000** |
| `alert`, `step_up`, `merchant_status`, `merchant-update`, `account`, `kyc-state`, `invite`, `alias`, `age_verification_update`, `document_verification_status` | assorted UI nudges/compliance updates, not transaction status |

### 8.3 Sync bookkeeping (found, preference-key strings)

`payments_all_transactions_last_sync_time`, `payments_block_list_last_sync_time`, `payments_error_map_last_sync_time_millis` — periodic full-list and error-map syncs exist (consumer classes not fully traced this pass; `unknown` cadence). **(2.27.2.2)** all three keys found: transactions in `PaymentSettingsFragment`, `X.Jxj`, `X.15R`; block list in `X.15E`, `X.JOM`, `X.IPt`; error map in `X.IFM` / `X.Jfi` (section 12.3). Cadence still `unknown`.

---

## 9. GraphQL / MEX payment operations

### 9.1 Two transports, two schemas (found)

| Schema | Transport | Count (this build) |
|---|---|---|
| `whatsapp` (`www` catalog) | persisted-doc_id GraphQL POST, transport mechanism itself `inferred` (not traced to an HTTP/IQ call site in this pass) | 81 payment-tagged operations (2.26.41.6 count). **(2.27.2.2)** the www asset has 288 ops in total (278 in 2.26.49.6); the research archive's `payment` category now lists 119, a broader grouping (Caravan, Hatch subscriptions, Wamo, wallet/autofill included), so 81 vs 119 is not a like-for-like growth figure; I did not recount with the old boundary |
| `whatsapp_mex` (`mex` catalog) | `w:mex` IQ over the existing stanza connection (`xmlns="w:mex"`) | 1 payment-tagged operation: `PaymentsIsAccountRecoverable` (doc_id `28800417202900855`; **changed since 2.26.41.6**, rotated at 2.26.45.10, was `27351347491148282`); mex catalog 260 ops in 2.27.2.2 (found) |

Source: `assets/whatsapp-android-www_client_persist_ids.json` and `assets/whatsapp-android-mex_client_persist_ids.json`, both first-party declarative assets read at runtime (found in 2.27.2.2 too, strongest tier short of a traffic capture — the doc_id values themselves are not "tested", only confirmed present in the shipped asset).

### 9.2 Representative operations with call-site-verified variables (found)

| Operation | doc_id | Type | Variables |
|---|---|---|---|
| `GetUpiAccounts` | `25691302307224710` | Query | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `CheckUpiBalance` | `37205951525662520` | Query | `credential_fbid`, `device_id`, `mpin`, `seq_no`, `upi_bank_info`, `vpa`, `cl_version`, `device_ssid`, `request` |
| `SetUpiChangeMpin` | `27149786891388216` | Mutation | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |
| `GetUpiBankList` | `27764018976534565` | Query | `account_type`, `provider_type`, `request` |
| `GetUpiToken` | `37628063080114238` (**changed since 2.26.41.6, re-read in 2.27.2.2**: rotated at 2.26.47.6, was `25639185495767704`) | Query | `challenge`, `device_id`, `token_type`, `provider_type` |
| `UpiCreateMandate` / `UpiAcceptMandate` | `26775212245448044` / `26786867597629452` | Mutation | shared caller (`C42562IuV`): `frequency_rule`, `mandate_no`, `purpose_code`, `recurrence_day`, `recurring_rule`, `ref_id`, `device_id`, `top_up_amount`, `provider_type`, `upi_banks`, `is_revocable`, … |
| `CreateEnrollment` | `27165641776466176` (**changed since 2.26.41.6, re-read in 2.27.2.2**: rotated at 2.26.48.10, was `34570903025891763`) | Mutation | `participant_id`, `device_id` |
| `GenRaisePaymentComplaint` | `27569318002686860` | Query | `complaint_type`, `reason`, `transaction_ref_id`, `user_description` |
| `PaymentsIsAccountRecoverable` (MEX) | `28800417202900855` (**changed since 2.26.41.6, re-read in 2.27.2.2**; was `27351347491148282`) | Query | none found (likely `{}`) |

**(2.27.2.2)** The doc_ids of `GetUpiAccounts`, `GetUpiBankList`, `GenCreatePaymentKey`, `SetUpiChangeMpin`, `CheckUpiBalance`, `UpiCreateMandate`, `UpiAcceptMandate`, `GenRaisePaymentComplaint` were re-read from the 2.27.2.2 asset and are unchanged. The `CheckUpiBalance` caller string now sits in `X.K3A`, which builds `credential_fbid`, `device_id`, `mpin`, `vpa`, `request`; `seq_no`, `upi_bank_info`, `cl_version`, `device_ssid` occur in other classes (`X.Hrr`, `X.IIV`, `X.HwT`, `X.IIR`), so the full 2.26.41.6 variable list was not re-verified at a single call site.

`CheckUpiBalance`'s presence of an `mpin` variable, read next to `cl_version`, is consistent with section 6.3: the variable name alone does not prove the content is pre-encrypted, but it travels alongside an explicit CL protocol-version string, which only makes sense if the value originated from the CL exchange.

**Caveat (found as a limitation, not a finding about WhatsApp):** `GenCreatePaymentKey`, `RevokeEnrollment`, and `BrSaveCPF` all resolve to the *same* shared caller classes (`C42325Iq9`/`C42327IqB`, `RunnableC42211IoJ`) in the source catalog, which returns every string literal near that caller as "variables" for all three ops — this over-collects (e.g. Pix-specific fields like `pix_key` show up under a UPI-named op). Treat the long variable lists for those three specific operations as a noisy superset, not a confirmed per-operation schema.

The remaining operations in the 81-entry catalog (2.26.41.6; names re-checked: all listed names still exist in the 2.27.2.2 asset, `RevokeEnrollment` and `BrSaveCPF` included) (full list: `UpiPauseMandate`, `UpiResumeMandate`, `UpiRevokeMandate`, `UpiRejectMandate`, `UpiExecuteMandate`, `GetUpiLiteDetails`, `GetUpiP2mConfig`, `GetUpiPurposeLimitingKey`, `GetUpiSmsContentAndVmn`, `PaymentReminderCreate/Get/Cancel/Stop`, `GetBillReceipt`, `GetBillerPlans`, Brazil Pix (`GetPixInfo`, `GetPixBankList`, `GetMerchantPixInfo`, `CompletePixTransaction`, `GenPayWithPixPrecheck`), biometric/passkey (`Br*Passkey*`, `BrAuthorizeBiometricPayment`), and the `Wamo*` subscription/promo ops) are catalogued with their doc_ids but were not individually re-verified against a call site in this pass — treat their presence as `found` (they are literal entries in the 2.26.41.6 asset) and their exact request shape as `unknown` unless listed above.

### 9.3 2.27.2.2 catalog delta for payment ops (found in the asset diff 2.26.49.6 → 2.27.2.2)

| Operation | Change | Detail |
|---|---|---|
| `CreateUpiBillCheckoutSession` | added, doc_id `29495333573459090` | `BillCheckoutGraphqlFlow` (India UPI bill payments, research archive); `input` carries `amount`, `bill_reference_id`, `biller_payment_account_id`, `payment_type`, `request_id`, `success_url` (a `wa.me/bill_payments` URL), `device_id`, `external_app_name`, `transaction_referral`, `client_tags`; flow type `HPP_PAYMENT_LINK` (hosted payment link). Gating AB prop not found (`unknown`), research archive lists it as a dark feature |
| `GetUpiRecoveryConfiguration` | rotated | `40357066317210847` → `29133187799715030` |

No payment op was removed in that diff. Earlier rotations of ops quoted in this report (`GetUpiToken` 2.26.47.6, `CreateEnrollment` 2.26.48.10, `PaymentsIsAccountRecoverable` 2.26.45.10) are folded into the rows above.

---

## 10. NPCI OTP auto-read rules (India/UPI-specific)

`assets/npci/npci_otp_rules.json` (found; **changed since 2.26.41.6, unchanged 2.26.49.6 → 2.27.2.2 (research archive re-verification): 636 B, 7 rules**, was 5 rules in 2.26.34.4/2.26.41.6) is consumed to auto-extract an OTP from an incoming bank/NPCI SMS during a UPI flow, purely as typing convenience — it does not generate, validate, or transmit the OTP. All rules share `sender: ["[a-zA-Z]+"]` (alphabetic short-code) and `otp: "\d{6}"`; only the trigger phrase differs. Triggers in file order (2.27.2.2, found): `".*OTP for Aadhaar.*"`, `"is your OTP"`, `"OTP is"`, `"OTP for UPI"`, `"UPI PIN"`, `"one time password is"`, `"is your one time password"` (the two new triggers `OTP for UPI` and `UPI PIN` appeared by 2.26.49.6; the Aadhaar rule moved to first position). A body containing `"Aadhaar"`/`"AADHAAR"` is cached under SharedPreferences key `otp_type_aadhaar`, otherwise `otp_type_bank` (found, both consumers).

Two copies and two consumers ship in 2.27.2.2 (found): the legacy 5-rule file `assets/cl18/npci/npci_otp_rules.json` (490 B, the original five triggers) with legacy consumer `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`), and the active 7-rule file with new consumer `org.npci.upi.security.pinactivitycomponent.o000O0O0` (replaces `C0315u`; both in `smali_classes15`, the dex split moves between builds). **Behavior change in the new consumer:** it reads each rule's `sender` and `message` but never the rule's `otp` key; it extracts with a hardcoded regex `\b(\d{4}|\d{6}|\d{8}|\d{10}|\d{12})\b` (`Pattern.compile`, `Matcher.find()`, `group(0)`), so the rule's `\d{6}` is not applied there. The legacy consumer still builds the digit-count regex as `\d{` + caller length + `}` with the rule's `otp` as default. Sender and message matching is case-insensitive `find()` (`Pattern.compile(regex, 2)`). The manifest declares `RECEIVE_SMS` and not `READ_SMS`; whether that permission feeds this flow is `unknown`, as is which of the two bundles is chosen at runtime (research archive, found/unknown).

---

## 11. Feature flags

AB-prop ids as read directly in `PaymentsMessageHandler` (`C24410wL`; **2.27.2.2: `X.15C`, all ten ids below re-found as `const/16` literals feeding `X.07T.A1J`/`A0v` at the same call-site roles, found**) unless noted. No numeric flag ids were found gating the section-2 proto fields themselves (those are unconditional on the wire); all flags found this pass gate *handling* of server pushes or UI nudges.

| Flag | Controls |
|---|---|
| **1458** | removes a locally cached UPI payment alias once the server reports it `deregistered` |
| **1644** | UPI account-recovery eligibility (`payments-enabled:account-recovery-enabled`) |
| **2000** | Brazil Pix account-recovery eligibility (equivalent gate for `service=BR`) |
| **1746** + **5049** (both required) | post-transaction "custom item"/order-summary education card shown after a completed payment (BIP education nudge) |
| **12214** | create-FB-user path during UPI account recovery (vs. direct recovery call) |
| **423** | payments invite-used tracking, older path |
| **544** | payments invite-used tracking, additional path (checked together with 423 via OR) |
| **20869** | PSP allow-list check during account-recovery notification handling; paired string pref `32353` (comma-separated opted-in PSP list, read via a string-valued AB prop, not a numeric flag) |

No feature-flag IDs were found specifically gating the India-UPI onboarding activity sequence (section 4) or the NPCI CL device-binding path (section 6) in this pass — `unknown`, not traced beyond the handler class above. **(2.27.2.2, research archive g18/g20/g26, spot-checked in smali)** additional payment-related AB props and prefs, all found, defaults per research archive:

| Flag / pref | Controls |
|---|---|
| **1774** `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` | `IndiaUpiSimVerificationActivity` (two sites): if the WA number does not match the SIM number and the prop is true, logs `Cannot read sim number, allow device binding` and continues with `allow_undetermined_number_device_binding`; research archive default true |
| **17034** (`0x428a`) `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` | picks bill-pay backend environment string `dev` vs `prod` (read in `X.K0L` and others); not a debug UI; default off |
| **2945** (`0xb81`) `IS_INTERNAL_TESTER` | payments init (`X.Jv5`, two reads) may call the server IQ `get-country-override`; default off |
| pref `psp_test_tool_enabled` | read in `X.JMY` (CL key storage manager): if true the Android KeyStore setup is skipped; reader only, no writer found; the `IndiaUpiPspTestToolActivity` class the menu handler targets is not shipped |
| prefs `pref_dogfooding_enabled`, `pref_mocking_enabled` (`X.15o`), `payments_sandbox` (`X.15R`/`X.15I`) | payments country-support override and a sandbox mode that appends `payment_dev_cycle=dev` (string present in `X.IEJ`, `X.A9S`); no writer found, off. These are test hooks, not user features |

---

## 12. Error / decline reason codes

### 12.1 In-protocol decline/cancel (found)

As established in section 2.4, `declinePaymentRequestMessage`/`cancelPaymentRequestMessage` carry **only** a `MessageKey` reference to the original request — no reason enum, no free-text field. A client showing "declined: insufficient funds" or similar is doing so from **local** state (the sender's own UI copy, or a correlated later `transaction`/`PaymentInfo` status, section 8), not from anything the decline/cancel message itself transmits.

### 12.2 PaymentInfo status fields (found existence, unknown mapping)

`DTS.status_` (field 4) and `DTS.txnStatus_` (field 10) are separate enum-typed fields (section 2.8). Their ordinal→label mapping could not be recovered from the javalite bytecode alone (enum constant names are erased by the build's obfuscation of the `Internal.EnumVerifier` classes) — `unknown`. `futureproofed` (field 8, bool) is a deliberate escape hatch set when the sender's local object has no resolvable amount/currency, letting a receiver on a newer client render a status it otherwise couldn't parse.

### 12.3 Server-pushed error map (found pref keys; consumer resolved in 2.27.2.2)

Preference keys `payments_error_code`, `payments_error_text`, `payments_error_title`, `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` indicate error codes are resolved against a **server-synced map** (code → title/text), not a fixed client-side enum or string table. This means decline/error *text* shown to a user can change over time/region without an app update. The class that performs this sync was not identified in 2.26.41.6 (`unknown`). **(2.27.2.2, found)** it is `X.IFM` (log tag `PAY:ErrorMapAssetManager`, fetch callback `X.Jfi`, `PAY:PaymentErrorMapAssetManager/triggerBackgroundFetch`): it downloads `https://static.whatsapp.net/payments/error_map?product_type=payments_p2p_fbpay&country=<c>&lg=<lang>&platform=android&app_type=CONSUMER&api_version=1`, stores the file as `payments_error_map.json`, and records `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` and `error_map_key` (`<country>_<lang>_1`-style) in prefs. Transport is a plain static-asset fetch, not a GraphQL/IQ call; response content and the code→text lookup are not read (`unknown`). Whether that URL was already used in 2.26.41.6 is not checked.

### 12.4 NPCI CL layer failures (found, no structured code)

`BinderC48420LDc.BW1()` (device-integrity check), `CRH`/`CRh`/`CRi` (device-cert/state validation) (2.27.2.2 cl18 equivalents inferred in 6.4: `X.UbX.Bb3`/`Ci5`/`Ci6`; the top-level generation's error surface was not re-traced) all fail **silently** — they return `false`/throw, with no error code surfaced across the AIDL boundary beyond the boolean. Any user-visible message for a CL-layer failure is therefore constructed entirely on the WhatsApp side from the boolean result, not from an NPCI-supplied code (`inferred`, consistent with the AIDL interface shape in section 6.1 having no error-code-return methods).

---

## 13. India/UPI-specific vs general — explicit split

| Finding | Scope |
|---|---|
| `sendPaymentMessage`/`requestPaymentMessage`/`declinePaymentRequestMessage`/`cancelPaymentRequestMessage`/split payment/`PaymentInviteMessage`/`PaymentReminderMessage` proto fields (section 2) | **general** — same `Message` proto fields regardless of rail; `payeeVpa` (section 2.6) is the one field name that is UPI-flavored but the field itself is unconditionally present in the schema |
| `PaymentInfo` (`DTS`) transaction-status object (section 2.8, 8) | **general** structure; `useNoviFiatFormat` and the legacy `FBPAY`/`NOVI`/`PIX`/`UPI` service codes show the same object/notification path is shared across all rails |
| Rail packages `indiaupi`, `brazilpay`, `mexico`, `indonesia`, `upr` (section 3) | split explicitly by package; `upr`/`common` are rail-agnostic, the rest are single-country |
| VPA linking, UPI mapper flow, onboarding activities (section 4) | **India/UPI-only** |
| NPCI "CL" credential/device-binding library, RSA/AES crypto, OTP auto-read (sections 6, 7, 10) | **India/UPI-only** — this entire layer is absent for Pix/Mexico/Indonesia in the code explored |
| GraphQL doc_id catalog (section 9) | mixed — catalog itself spans UPI, Pix, biometric/passkey (Brazil), and rail-agnostic (`Wamo*`, `Gen*`) operations under one schema; each op's own scope follows its name/prefix (`Br*` = Brazil, `Upi*`/`GetUpi*`/`SetUpi*` = India) |
| `PaymentsMessageHandler` notification types (section 8.2) | mixed — `pay`/`transaction`/`alert`/`step_up`/`account` style types are generic; `upi` type and `service=UPI` branches are India-specific, `service=BR` branches are Brazil-specific |

---

## 14. Baileys note

Baileys-style clients can construct and parse the section-2 message types (they are plain protobuf fields on the standard `Message`), and can in principle call the `whatsapp`/`whatsapp_mex` GraphQL doc_ids with hand-built variables. They **cannot** meaningfully complete a UPI payment: the MPIN/device-binding exchange in section 6 runs through an embedded, NPCI-signed native Android component bound to a real bank/NPCI backend trust relationship (TEE-backed RSA key, `CN=NPCI_CERT`) that has no equivalent outside the official app. A Baileys `sendPaymentMessage` is therefore a protocol-correct but functionally inert message unless paired with a transaction that was actually authorized through the real NPCI flow.

---

## 15. Error cases / gotchas

| Symptom | Cause | Fix / note |
|---|---|---|
| Decline/cancel message has no visible reason on the wire | protocol design (section 2.4) — only a `MessageKey` back-reference exists | do not expect a reason code from the message itself; correlate with a later `transaction` notification or local state |
| `BW1()`-gated credential operation fails with no error text | device lacks StrongBox/TEE, or is rooted | surfaced only as a boolean failure to the WhatsApp side; cannot be distinguished from other CL failures without additional logging |
| `mpin`/`new_mpin`/`old_mpin` GraphQL variables look like plaintext in a decompiled call-site dump | they are produced by the CL exchange (section 6.3), not typed directly into the GraphQL call | do not assume plaintext PIN transmission without tracing the actual bytes at runtime — this report does not claim to have done so |
| `GenCreatePaymentKey`/`RevokeEnrollment`/`BrSaveCPF` show enormous, Pix-flavored variable lists | shared caller class over-collection in the doc_id catalog extraction (section 9.2) | treat as noisy, verify per-field before relying on it |
| `txnStatus`/`status` enum values can't be named | obfuscated `EnumVerifier` erases constant names | requires runtime string correlation (UI resource strings mapped to ordinals), not done in this pass |

---

## 16. Key distinctions

| Do not confuse | Detail |
|---|---|
| chat-message E2E vs NPCI credential blob (section 7) | two separate crypto layers; the second is India/UPI-only and sits entirely outside the `Message` proto |
| `DTS` PaymentInfo vs the four chat payment message types | `DTS` is a history-sync/status object (`WebMessageInfo.paymentInfo_`), never a standalone sendable chat message |
| `status` vs `txnStatus` on `DTS` | two independent enums, different granularity, both opaque at the ordinal level in this build |
| `www`/`whatsapp` schema vs `mex`/`whatsapp_mex` schema doc_ids | different transport (persisted-doc_id GraphQL POST vs `w:mex` IQ); almost all payment ops are on the `www`/`whatsapp` side in this build |
| "UPR" rail-agnostic onboarding vs India UPI onboarding | UPR (`com.whatsapp.payments.upr`) is a newer, generic shell; the India-specific `indiaupi` onboarding activities (section 4) are a separate, older, much larger flow still present side-by-side in 2.26.41.6 and 2.27.2.2 (both packages found in 2.27.2.2) |
| `org.npci.upi.security.*` vs `com.whatsapp.npci.cl18.org.npci.upi.security.*` (2.27.2.2, section 6.4) | two parallel CL generations in the consumer APK; the cl18 mirror is the older one and has its own manifest service, assets (`assets/cl18/*`) and OTP rules; do not merge their class ids |
| NPCI "Common Library" (`org.npci.upi.*`) vs WhatsApp's own `com.whatsapp.payments.*` code | the former is a third-party embedded component with its own AIDL surface; WhatsApp code only launches it and reads back an opaque string/bundle |

---

## 17. Complete flow (India UPI, send-money case)

(2.27.2.2: class ids and the CL method names in the diagram are the 2.26.41.6 ones, see sections 1.1 and 6.4; the sequence itself was not re-traced and the flow is partly `inferred`.)

```
[Payer chat]                 [WhatsApp client]                    [NPCI CL component]            [NPCI / Issuer bank]
     │ tap "Pay"                    │                                      │                             │
     ▼                              ▼                                      │                             │
 open IndiaUpiSendPaymentActivity → IndiaUpiSendPaymentToVpaFragment       │                             │
     │                              │ amount/VPA/note entered              │                             │
     │                              ▼                                      │                             │
     │                     CLRemoteService.Acc(keyCode, keyXmlPayload,     │                             │
     │                       controls, configuration, salt, payInfo, …) ──►│                             │
     │                              │                                GetCredential activity (PIN pad)    │
     │                              │                                      │ user enters MPIN            │
     │                              │                             AZO(): RSA/AES challenge-response ────►│
     │                              │                                      │◄──── signed/verified ────── │
     │                              │◄──── opaque credential blob ─────────│                             │
     │                              │                                      │                             │
     │                     build RequestPaymentMessage / SendPaymentMessage (section 2)                  │
     │                              │ amount, note, requestMessageKey, background                        │
     │                              ▼                                                                     │
     │                     chat E2E encrypt, send as normal <message>                                    │
     │                              │                                                                     │
     │                     CheckUpiBalance / SetUpiChangeMpin / mandate GraphQL op ─────────────────────► │
     │                              │          (credential_fbid, device_id, mpin blob, vpa, seq_no)       │
     │                              │◄──────────────── result / error (section 12.3 error map) ────────── │
     ▼                              ▼                                                                     │
[Payee chat]            server pushes <notification type="transaction"> ──────────────────────────────── │
     │                              │  PaymentsMessageHandler.A0A updates local F7F,                      │
     │                              │  EKY.A00 builds PaymentInfo (DTS) for history sync                  │
     ▼                              ▼
 status shown in chat        transaction row updated, payments_all_transactions_last_sync_time bumped
```

---

## 18. Unknowns

| Topic | Reason |
|---|---|
| ~~Top-level `Message` field numbers for `splitPaymentMessage`, `splitPaymentUpdateMessage`, `paymentReminderMessage`~~ | **resolved (2.27.2.2)**: 125 / 128 / 124 (section 2.1, from the proto extraction; same numbers in the 2.26.41.6 extraction) |
| `DTS.status_`/`txnStatus_` enum label mapping | obfuscated `EnumVerifier`, constant names erased |
| Exact transport mechanism for `whatsapp`-schema (`www`) persisted-doc_id GraphQL calls | not traced to an HTTP/IQ call site in this pass; marked `inferred` throughout |
| ~~Consumer class(es) for the `payments_error_map_*` server-synced error map~~ | **resolved (2.27.2.2)**: `X.IFM` / `X.Jfi`, section 12.3; the map's content and lookup code remain `unknown` |
| `mexico`/`indonesia`/`dcp`/`phoenix` package contents | package existence confirmed, contents not explored |
| Whether GraphQL `mpin`/`new_mpin`/`old_mpin` variables carry an already-NPCI-encrypted blob or additional protection is applied only at TLS level | inferred from CL flow purpose, not confirmed by inspecting actual runtime byte content |
| Feature-flag IDs (if any) gating the India-UPI onboarding sequence or the CL device-binding path itself | none found in the classes explored; **(2.27.2.2)** only the `1774` device-binding pre-check relaxation (section 11) is known |
| Byte-for-byte continuity of `npci_otp_rules.json` and the `.properties` CL assets between `2.26.34.4` and `2.26.41.6` | not re-diffed. **(2.27.2.2)** superseded: the active OTP asset is no longer the 5-rule file (section 10) and the CL assets exist as a legacy `cl18/` set plus a grown top-level set (research archive: `version.properties` 14 fragment keys, `cl-messages` `l30` lists 15 `credType` values); the 34.4 copies are preserved as `cl18/*` |
| Which CL generation (top-level vs `cl18`) the payment flow binds at runtime; the top-level key sizes/error surface | not traced in 2.27.2.2 (section 6.4) |
| `status`/`txnStatus`/`Split participant status`/`occasion` enum labels in 2.27.2.2 | still erased (`Dc9`, `DeS`, `DeY`, `DdP` carry only the synthesised zero value) |
| Actual traffic / live transaction behavior | static analysis only, no traffic capture, no live transaction performed |

---

## 19. 2.27.2.2 re-verification summary

Static spot-check against the 2.27.2.2 consumer apktool tree, the 2.27.2.2 proto extraction and the persist-id assets; nothing tested on a live server or captured on the wire. Business 2.27.2.2 was checked only for the CL assets and package list.

| Area | Result | Tier |
|---|---|---|
| Proto field numbers and names, sections 2.1-2.8 (16/22/23/24/44, 124/125/128, all sub-message fields) | unchanged; `gift` (6) on `SendPaymentMessage` added since 2.26.41.6; wire types corrected (uint64/uint32/fixed32); obfuscated ids all rotated (1.1) | found |
| doc_ids in sections 4, 5, 9 | 13 of 13 re-read; 3 differ from the 2.26.41.6 values (`GetUpiToken`, `CreateEnrollment`, `PaymentsIsAccountRecoverable`), 10 unchanged; `CreateUpiBillCheckoutSession` added, `GetUpiRecoveryConfiguration` rotated | found |
| Push handler types and AB ids 1458/1644/2000/1746/5049/12214/423/544/20869/32353 | all present with the same roles in `X.15C` | found |
| NPCI CL layer | structurally reshuffled: legacy `cl18` mirror plus top-level generation in `:npci` (6.4); `2.3-v1.8`, bundle keys, `CN=NPCI_CERT` still present | found; class mapping inferred |
| OTP rules | 7 rules, new consumer with hardcoded multi-length regex (section 10) | found |
| Error-map consumer | resolved (`X.IFM`) | found |
| Not re-verified | `F7F`/`EKY.A00` and USync ids (8.1, 8.2), shared-caller ids in 9.2, activity navigation order in section 4, Mexico/Indonesia/dcp/phoenix contents, `status`/`txnStatus` labels, section 17 sequence | n/a |
