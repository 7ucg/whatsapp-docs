# WhatsApp Managed Account — Full RE Report
**Version:** 2.26.41.6 | **Date:** 2026-11-01
**Scope:** the client-visible "managed account" parental-supervision system (sponsor/dependent linking, roles, age experience, PIN, privacy settings, unlink, w:mex operations, local storage, feature flags); the separate, unrelated signal set for business numbers operated by a Business Solution Provider over the Cloud API (verified-name certificate issuer, host-storage/actual-actors fields, coexistence UI, hosted multi-device account type); how the two are told apart

---

## 1. What "managed" means in this client

Two unrelated systems in 2.26.41.6 use language an outside reader would call "managed account." They share no code, no proto, no w:mex schema. All statements are static analysis of the decompiled APK; nothing was captured on the wire. Tier: **found** = read in code or assets, **inferred** = deduced from code, **unknown** = not resolved.

| System | Internal name(s) in code | What is "managed" | Where | Section |
|---|---|---|---|---|
| Parental supervision | `com.whatsapp.managedaccount.*`, `com.whatsapp.pma.*`, `com.whatsapp.pmta.*`; internal codenames **PAA**, **PMA**, **PMTA** (found in package/class/pref names, never expanded in strings) | a minor's ("dependent") own WhatsApp account, supervised by a parent/guardian ("sponsor") account | `w:mex`, local SQLite/SharedPrefs | 2-8 |
| Business-number delegation to a provider | no "BSP" or "tech provider" string anywhere in the client; the UI calls it "a secure service from Meta" or "other companies" | a **business's** WhatsApp number, whose messages are hosted/handled by Meta's cloud infrastructure and/or a third-party provider instead of the business's own device | verified-name certificate (`w:biz`), multi-device "hosted" account type | 9 |

The string resources `str2fc9`/`str3139` ("Managed account"), `str30ae`, `str3109`, `str439d`/`str439f` and the settings screen they belong to are **all** the parental system (section 2). There is no "Managed account" label anywhere in the client for a business run by a BSP; that case is signalled purely through certificate fields and chat/call banners (section 9). This is the key correction to make before using the term: a reverse-engineering note or ticket that says "managed account" about a *business* number is talking about section 9, not about anything named `ManagedAccount*` in code.

---

## 2. Parental supervision: roles and account relationship

### 2.1 Roles

`EnumC08540Ng` (found), with a debug label per constant:

| Role | Debug label | Who |
|---|---|---|
| `NONE` | "None" | no supervision relationship |
| `DEPENDENT` | "Dependent" | the minor's own account |
| `SPONSOR` | "Sponsor" | the parent/guardian account |
| `SPONSOR_ADMIN` | "Sponsor Admin" | a sponsor with elevated rights (exact extra rights not traced) |

(2.27.2.2: the role enum is now `X/0XO`, same four constants and debug labels, found.) The current device's role is read from local state by `SharedPreferencesOnSharedPreferenceChangeListenerC08490Nb.A04()` and cached by `C08530Nf` ("ManagedAccountStartupPreferences", name inferred from its log tag `ManagedAccountStartupPreferences/...`).

### 2.2 The relationship is account-to-account, not device-to-device

The dependent has its **own phone number and its own full WhatsApp registration** (its own primary device, its own multi-device companions if any). The sponsor likewise is a normal, independently registered account. What links them is a server-side record, mirrored locally as:

```
ManagedAccountConnection(
  connectionLid,      // C14080dr — the dependent's LID, found
  role,                // EnumC08540Ng, found
  linkTs,              // long, link creation time, found
  connectionPnJid,     // PhoneUserJid — the dependent's phone-number JID, found
  graduationState,      // C4DV, section 2.3
  ageExperience)        // EnumC96934Gf, section 2.3
```

(`AnonymousClass586`, found; fields confirmed by its `toString`.) (changed in 2.27.2.2: the record class is `X/NvC` and its `toString` has a seventh field `snoozeStatus`, persisted in the connections table as column `snooze_status`, found; meaning of the value not traced. Graduation-state enum is `X/N2G`, age-experience enum `X/14J`, same constants as listed in 2.3.) There is no pairing QR, no ADV signature, no companion key exchange anywhere in this package — compare the actual companion-device protocol in `WA_LINKED_DEVICE_PAIRING.md` section 5, which is unrelated. The onboarding entry point is a deep link handled by `ManagedAccountSponsorOnboardingViewModel` (package `managedaccount.deeplink`, found), not a scan-based flow.

### 2.3 Age experience and graduation

`EnumC96934Gf` (found): `UNKNOWN`, `U13`, `U16_BR`, `U18_BR`, `U18`, `STANDARD` (Brazil has its own age bands). `A00()` on this enum returns true for `U16_BR`, `U18_BR`, `U18` — the states the code treats as "about to age out."

`C4DV` (graduation state, found): `PRE_GRADUATION`, `GRADUATION`, `PRE_GRADUATION_IMMINENT`, `UNKNOWN`. `ManagedAccountGraduationManager` and its `triggerTeenGraduationEagerly` path (found) move a dependent out of supervision as it approaches/crosses an age threshold; `ManagedAccountPmtaSponsorGraduationNuxActivity` and `ManagedAccountSponsorGraduationNuxActivity` show the sponsor-side NUX for this transition.

`ManagedAccountLinkingRepository.A00` (found) refetches the age experience on an HTTP 409 conflict from the linking call, i.e. the server can reject linking because the stored age experience is stale and the client must re-query `WaAgeExperienceRepository` before retrying.

---

## 3. Linking flow and w:mex operations

### 3.1 Operation catalog

All nine operation names and `doc_id` values below were read directly from `assets/whatsapp-android-mex_client_persist_ids.json` in this build (found) — not inferred from a third-party client. Schema for all nine is `whatsapp-android-mex` (asset key: `whatsapp_mex`).

| Operation | doc_id | Call site found | Variables (this build) |
|---|---|---|---|
| `ManagedAccountInitiateLinkingQuery` | `26671873552498548` (changed in 2.27.2.2: `28264032386609618`) | `MexManagedAccountInitiateLinkingApi.A00` | `input:{"dummy": null}` (2.27.2.2: the call still passes a single `input` object; the `dummy` member was not re-read) — **no `phone_number`** is sent; a prior assumption that this call carries the dependent's number does not hold for this call site |
| `ManagedAccountQuery` | `27232244463035262` (changed in 2.27.2.2: `29121455097488792`; 2.27.2.2 call site is `ManagedAccountMonoApi` `paaQuery`) | `ManagedAccountStateSynchronizer.A01` | `input:{"unused": null}` — **no `jid`**; the query is session-bound, not parameterised by JID at this call site |
| `ManagedAccountValidateLinkingQuery` | `35449808311284430` (changed in 2.27.2.2: `28035190062820424`) | referenced (name match in assets); variables not traced to a call site in this build (2.27.2.2: `MexSponsorValidateLinkingApi`) | unknown (2.27.2.2, found: `linking_token`, `pairing_material`) |
| `ManagedAccountAcceptLinkingMutation` | `26708926155457677` (unchanged in 2.27.2.2) | referenced; variables not traced (2.27.2.2: `MexSponsorAcceptLinkingApi`) | unknown (2.27.2.2, found: `linking_token`, `pairing_material`, `sponsor_pin`) |
| `ManagedAccountCompleteLinkingMutation` | `26866501363013203` (unchanged in 2.27.2.2) | referenced; variables not traced (2.27.2.2: `MexManagedAccountCompleteLinkingApi`) | unknown (2.27.2.2, found: `sponsor_jid`, `sponsor_pin`) |
| `ManagedAccountRevokeLinkingMutation` | `27435058196100677` (changed in 2.27.2.2: `30074286548926705`, operation text hash also changed; consumer and Business) | referenced; variables not traced (2.27.2.2: `ManagedAccountRevokeLinkingApi`) | unknown (2.27.2.2, found: input `jid`; response key `revoked_connections`) |
| `ManagedAccountSyncActivities` | `26594352680227840` (unchanged in 2.27.2.2) | referenced; variables not traced (2.27.2.2: `MexSyncActivitiesApi`) | unknown (2.27.2.2, found as input-builder keys: `jid`, `pn_jid`, `username`, `notify_name`, `common_groups_count`, `common_group_names`; the direction of the data flow is inferred) |
| `ManagedAccountUpdatePinMutation` | `27653949584193082` (unchanged in 2.27.2.2) | referenced; variables not traced (2.27.2.2: `ManagedAccountUpdatePinApi`) | unknown (2.27.2.2, found: `dependent_jid`, `sponsor_pin` = Base64 of a byte array) |
| `ManagedAccountGetSponsorAgeVerificationInfoQuery` | `26433623289634522` (changed in 2.27.2.2: `29104233315860238`) | referenced; variables not traced (2.27.2.2: `MexSponsorAgeVerificationApi`, no string constants) | unknown |
| `ManagedAccountGraduationLinkingQuery` (2.27.2.2) | `30706865882246449` | `GraduationLinkingRefresher` / `GraduationLinkingRecord` family | unknown |
| `ManagedAccountGraduationSetAgeExperienceMutation` (2.27.2.2) | `40426055237041295` | `ManagedAccountGraduationCommitApi` (input `age_experience`: `STANDARD`/`U18`/`U18_BR`/`U16_BR`/`U13`) | `age_experience` (found) |
| `ManagedAccountAcknowledgeTransitionMutation` (2.27.2.2) | `29732909109637030` | `ManagedAccountAcknowledgeTransitionApi` | `dependent_jid` (found) |

The three rows marked 2.27.2.2 are in the 2.27.2.2 catalog (the research archive records 12 `ManagedAccount*` ops identical to 2.26.49.6 except Revoke); whether they existed in 2.26.41.6 was not checked. The 2.27.2.2 argo wire-type asset names the response roots `xwa2_paa_*` (e.g. `xwa2_paa_initiate_linking {pairing_material, base_url, linking_token, expiration_time}`, `xwa2_paa_validate_linking {dependent_user, lid_jid}`, `xwa2_paa_revoke_linking {ended_graduation_window}`; found), not `xwa2_managed_account_*`. Response bodies beyond generic success/error wrappers were not read for any of the nine; `ManagedAccountInitiateLinkingQuery`'s success result (`C135065o7`, `toString()` literally `"PAA Initiate Linking Success"`, found) carries two strings and an int whose field names are not resolved — almost certainly a linking token/deep-link URL and an expiry, but that is inferred, not read from a named field (2.27.2.2: the argo root lists `pairing_material`, `base_url`, `linking_token`, `expiration_time`, found as names; the mapping of the two strings and the int to these names is inferred).

A separate, non-mex path exists: `C14E.java` (`PaaAcceptLinkingIBHandler`) parses an inbound stanza/notification carrying a `sponsor_jid` attribute (found) — this is a server push that prompts the UI, not the `AcceptLinkingMutation`'s own request.

### 3.2 Delivery-failure retry

`MexManagedAccountInitiateLinkingApi.A01` retries the initiate call up to a caller-supplied count on error code **471** ("delivery failure"), logging `MexManagedAccountInitiateLinkingApi/requestSponsorLinkingMaterial delivery failure, retrying` (found; log string and the 0x1d7 = 471 constant re-found in 2.27.2.2).

---

## 4. Device/session model

There is **no companion-style device link** between sponsor and dependent, and none between either account and any WhatsApp-operated infrastructure. Each side is an ordinary, independently registered WhatsApp account (own phone number, own primary device, own optional linked devices under the normal multi-device system described in `WA_LINKED_DEVICE_PAIRING.md`). The supervision relationship is a server-side record keyed by the dependent's LID and phone-number JID (section 2.2), synchronized to both sides over `w:mex`, not a new session, pairing, or ADV identity.

This is a structural difference from the BSP/Cloud-API case in section 9, where the business number's "device" is not a phone at all — see section 9.3 for how that is represented in the existing multi-device model instead.

---

## 5. Settings and permissions

### 5.1 Dependent-side privacy screen

`DependentAccountPrivacyActivity` (found) groups settings into three sections via enum `C9SE`:

| Section | `C9SE` constant | Content |
|---|---|---|
| Visibility | `VISIBILITY` (0) | who can see the dependent's profile info |
| Contact | `CONTACT` (1) | who can contact the dependent |
| Sponsor control | `SPONSOR_CONTROL` (2) | settings the sponsor, not the dependent, controls |

The screen links out to "parental controls" via string `str2fc8`: *"Your account is managed by your parent or guardian. They can make changes in parental controls."* A local pref gate exists for one such control: `privacy_dependent_account_messages` (int, default `1`), read by `C08520Ne.A06()` and only consulted when the account is a sponsor (found) — i.e. who may message the dependent is something the **sponsor's** app state gates, not a value the dependent sets.

### 5.2 Sponsor-side controls

`SponsorControlsHubActivity` (found) is the sponsor's hub, listing dependents (fragment/log tag `"sponsor-controls-dependents"`) with a contact-photo adapter per dependent. `SponsorControlsDependentInfoActivity` opens one dependent's detail. `ManageNotificationsActivity` / `ManageNotificationsFragment` and `ActivityAlertsFragment` / `ManagedAccountDependentActivityAlertHandler` configure and deliver **activity alerts** — notifications to the sponsor about the dependent's app activity (`ManagedAccountSyncActivities`, section 3.1, is the data source, gated by flag **31562** in `ManagedAccountAlertInfoActivity`, found).

### 5.3 PIN

`SponsorPinSetupFragment`, `SponsorPinConfirmFragment`, `ManagedAccountChangePinActivity`/`ManagedAccountChangePinFragment`/`ManagedAccountConfirmChangePinFragment` (found, by class presence) implement sponsor-set PIN creation and change; the mutation is `ManagedAccountUpdatePinMutation` (section 3.1; exact `old_pin`/`new_pin` field names not confirmed in this build — unknown). A dependent-side sync can fail specifically for a missing PIN: `ManagedAccountStateSynchronizer` logs `"ManagedAccountStateSynchronizer/fetchAndSync missing sponsor PIN for child user"` and returns an error result when the server/response type is `C135095oA` (found) — the dependent's state sync depends on the sponsor's PIN being set.

### 5.4 Unlink

`ManagedAccountUnlinkAccountSettingsActivity` (found) shows one of several confirmation texts depending on flags carried in the fragment arguments: `is_pmta` (a distinct "PMTA" sub-variant), `is_teen_dependent`, and whether the dependent has a push name — strings `str49cb`…`str49d3`, e.g. *"Your account will no longer be managed by %1$s"* / *"...by your parent"*. `ManagedAccountRevokeLinkingMutation` (section 3.1) is the wire operation inferred to back this action; the activity itself was not traced calling it directly in this pass.

### 5.5 Reauthentication gate

`ManagedAccountAuthInterstitialActivity` hosts `PmaAuthInterstitialFragment` (package `com.whatsapp.pma.product.dependent.fragments`, found) and is launched with an `extra_auth_entry_point` string — a re-authentication step gating entry into managed-account screens from a given entry point. The exact auth mechanism (device PIN, biometric, account password) was not traced.

### 5.6 Debug surfaces

`ManagedAccountDebugConnectionActivity` and `ManagedAccountDebugPinAuthActivity` exist in this build (found). Nothing in this pass establishes whether they are reachable from release UI or only from an internal/debug build flag (inferred: debug-only, by naming convention and lack of any discovered launch path from production screens). (2.27.2.2, from the research archive's dev-beta sweep: both are manifest-declared without `exported` and without an intent filter, consumer and Business, and no `startActivity`/`const-class` targeting them was found, found. The connection screen has "Add Connection", "Change Pin", "Clear Pushname", "Delete All", "Generate Alerts", "Refresh" buttons, and its add action writes a fake link through `ManagedAccountLinkingRepository.A05(lid, phoneJid, role, timestamp)`; the PIN screen has "Set PIN", "Authenticate", "Clear Stored PIN" and "Succeed"/"Fail" buttons, found. Local-only effect and "staged but not wired" are inferred; default state: not reachable from shipped UI as far as found.)

---

## 6. Storage

| Store | Keys / columns | Content |
|---|---|---|
| Local relationship record | `connectionLid`, `role`, `linkTs`, `connectionPnJid`, `graduationState`, `ageExperience` (section 2.2) | one row per sponsor↔dependent connection |
| SharedPrefs | `paa_graduation_nux_pending`, `paa_sponsor_blocked`, `paa_nux_education_banner_dismissed`, `paa_nux_education_banner_start_timestamp`, `paa_review_privacy_settings_banner_dismissed_dependent_<lid>`, `privacy_dependent_account_messages` | NUX/banner dismissal state, sponsor-blocked flag, the one confirmed dependent-messaging gate |

All keys found verbatim in `C08530Nf`, `ManagedAccountBannerManager`, `C08520Ne`.

---

## 7. UI indicator strings

| String id | Text | Where used |
|---|---|---|
| `str2629` | "Create a parent-managed account" | onboarding entry |
| `str2fc9` / `str3139` | "Managed account" | badge/label |
| `str30ae` | "Managed accounts can't see this message. Learn why" | restricted content |
| `str3109` | "This is a managed account. Learn more" | chat/profile notice |
| `str3751` / `str3752` / `str3754` | ineligibility messages ("isn't eligible for a parent-managed account", "Couldn't create parent-managed account") | onboarding failure |
| `str439d` / `str439f` | "Settings for managed accounts" / "View activity and choose settings for managed accounts" | settings entry point |
| `str2fc8` | "Your account is managed by your parent or guardian..." | `DependentAccountPrivacyActivity` |
| `str49cb`-`str49d3` | unlink confirmation variants | `ManagedAccountUnlinkAccountSettingsActivity` |

`ManagedAccountNotAvailableActivity` and `ManagedAccountAgeUnknownActivity` (found by class name) back two more states — the feature not being offered, and the account's age being undetermined — exact copy not resolved.

---

## 8. Feature flags

(2.27.2.2: all five ids below are still present, now in `X/0od` instead of `C08520Ne`, with rotated method letters: **34268** `A04`, **30174** `A05`, **16763** `A07`, **33355** `A08` and `A0C`; the `privacy_dependent_account_messages` int, default `1`, is read in `A09`. **30174** is also re-found in `ManagedAccountSponsorUpsellActivity` and **31562** in `ManagedAccountAlertInfoActivity`. found.)

| ID | Where | Controls |
|---|---|---|
| **30174** | `C08520Ne.A02`, `ManagedAccountSponsorUpsellActivity` | sponsor-upsell eligibility |
| **31562** | `ManagedAccountAlertInfoActivity` | activity-alerts feature gate |
| **34268** | `C08520Ne.A01` | an additional permission check (role unresolved beyond the gate itself) |
| **16763** | `C08520Ne.A04` | unresolved boolean gate |
| **33355** | `C08520Ne.A05` | unresolved boolean gate, conditioned on dependent or a secondary interface |

---

## 9. Business numbers delegated to a provider (Cloud API / BSP)

This is the system that actually corresponds to "a business account operated on-behalf-of by a provider." It shares no class, proto, or w:mex schema with section 2-8. No string in this build says "BSP," "tech provider," "Business Solution Provider," "on-premises API," or "Cloud API" to the user; the signal is structural.

### 9.1 Verified-name certificate: issuer prefix and `PrivacyMode`

The client stores a local verified-name certificate record per business JID with columns (found, `AbstractC218419al`): `verified_name`, `industry`, `city`, `country`, `verified_level`, `cert_blob`, `identity_unconfirmed_since`, `host_storage`, `actual_actors`, `privacy_mode_ts`. These three last fields are parsed off a `w:biz` stanza's `<biz host_storage="" actual_actors="" privacy_mode_ts=""/>`-style child (found, multiple call sites, e.g. `O0F.java`, `C18670m9.java`, `AbstractC24816AmW.java`) into `AnonymousClass118` ("`PrivacyMode`" per its own `toString()`), whose two integer fields are:

| Field | Values seen in code | Meaning |
|---|---|---|
| `hostStorage` | 0 (default/unset), 1, 2 | which infrastructure stores/relays the business's messages; **inferred** mapping to the public WhatsApp Business Platform terms on-premises (self-hosted) vs. Meta-hosted (Cloud API) vs. a third, dual/transitional state — the client has no named constants for these three values |
| `actualActors` | 0 (default/unset), 1, 2 | who actually operates the account day to day; **inferred** mapping to self-operated vs. operated by a provider — again no named constants in this client |

A second, independently found signal on the same certificate wrapper (`AnonymousClass119.A02()`/`A03()`) reads the certificate's **issuer string** (field `A07`) and classifies it by prefix (found, exact code):

```java
public boolean A01() { return this.A01 == 2; }        // hostStorage == 2
public boolean A02() { return this.A07 != null && this.A07.startsWith("ent:"); }
public boolean A03() { return this.A07 != null && this.A07.startsWith("smb:"); }
```

`"ent:"` and `"smb:"` are the two issuer prefixes this client distinguishes (found, literal strings). (2.27.2.2: both literals persist; the wrapper is `X/1Fo` with named fields `hostStorage`, `actualActors`, `privacyModeTs` on the `PrivacyMode` class `X/1Fn`; there `A02()` is `hostStorage == 2`, `A03()` is the `ent:` check, `A04()` is the `smb:` check, found. Method letters differ from the listing below, which stays as seen in 2.26.41.6.) `smb:` matches a certificate issued for the regular, self-operated WhatsApp Business app; `ent:` matches a certificate issued for an enterprise/API-integrated path — this is the closest first-party, code-level equivalent of "self-managed business account" vs. "BSP/Cloud-API-managed business account" (mapping of the prefixes to those two real-world categories is **inferred** from the prefixes themselves and from how they are consumed in `AbstractC198638cc.A00`, not from any in-client documentation string).

`AbstractC198638cc.A00` folds the issuer check and a separate boolean (`A09`, meaning unresolved — possibly "certificate missing/revoked", consistent with the user-facing "no longer an official business account" copy in section 9.2) into a 4-valued "client" code (found):

```java
public static final int A00(AnonymousClass119 c) {
    if (c != null) {
        if (c.A09) return 4;
        if (c.A03()) return 2;   // smb: issuer
        if (c.A02()) return 3;   // ent: issuer
    }
    return 1;                    // default / no certificate
}
```

### 9.2 Coexistence banners and `business_state_id`

`C198628cb` ("`BusinessState`" per its `toString()`) combines the certificate's `PrivacyMode` (9.1), the 4-valued "client" code, and an `isVerified` boolean into one flattened integer the UI calls `business_state_id` (found, set from `c198628cb.A02()` in `EncryptionChangeDialogFragment` and read the same way in `PrivacyInfoBottomSheet`/`ContactInfoActivity`). The mapping function pattern-matches 18 explicit `(client, actualActors, hostStorage, flag)` tuples to the ids **0-17**; the full table could not be reconstructed (JADX reports a region-overflow error on this specific method, and several branches are merged by the decompiler), but the following is established directly from the code:

- id **15** is reached whenever the "client" code equals 4 (certificate missing/revoked), regardless of the other fields.
- ids **5, 6, 9, 10** are the only ids reachable when a side-gate method `A05()` (an unrelated block/mute-style check on the chat) is true, and are also reachable through the normal path when `hostStorage == 2` — these consistently drive the plain *"This business uses a secure service from Meta to manage this chat/call"* strings (`str080d`/`str080f`/`str0c9c`/`str0f5a`, found, resource-id-verified call sites in `C23324A5w`/`ContactInfoActivity`).
- ids **16** and **17** are the residual cases (neither a known tuple nor id 15) and drive the "multiple tools" / "no longer an official business account" family of strings (`str38ef`-`str38fb`, `str08b3`-`str08c7`): *"This business has chosen to use multiple tools to chat with its customers... Chats between only you and this business are managed by a secure service from Meta... this business is using the WhatsApp Business app"* — i.e. the **coexistence** state, where the number is reachable both through the Business app on a device and through an API-hosted path at once, gated by flags **12729**, **18047**, **23933**, **7131**, **29343** (found, in `PrivacyInfoBottomSheet`/`ContactInfoActivity`, each selecting between an older and a newer string pair for the same state). (2.27.2.2: **12729**, **18047**, **23933** re-found in `PrivacyInfoBottomSheet`, **18047** also in `EncryptionChangeDialogFragment`; **7131** and **29343** were not re-located in those two classes or `ContactInfoActivity`, so their placement is unverified for 2.27.2.2. `business_state_id` is still set in `EncryptionChangeDialogFragment` and `PrivacyInfoBottomSheet`.)

The `remove-companion-device` IQ result in the unrelated multi-device flow can carry a `coex_token` child (`WA_LINKED_DEVICE_PAIRING.md` §7.1) — same "coexistence" concept, consumer not traced from that side either.

### 9.3 Device/session model for a provider-hosted number

A business number fully hosted by Meta (the Cloud API case with no physical device at all) is represented inside the **existing** multi-device system, not a new one:

- account type `HOSTED` (`EnumC32116E1o`, value 1) and device id **99** are reserved for this case (`WA_LINKED_DEVICE_PAIRING.md` §5.1, §9.2).
- the `companion-props.platformType` enumeration that the primary stores for its own linked devices includes the value **23 = `CLOUD_API`** (`WA_LINKED_DEVICE_PAIRING.md` §6.2), alongside **27 = `BUSINESS_BACK_OFFICE`** and **25/26 = `WAIL`/`WASS`** — all business-infrastructure platform types sitting in the same enum as ordinary phones/desktops/web.
- the consumer build in this report actively **refuses** to pair a hosted device from the primary side (local error code **-10**, `WA_LINKED_DEVICE_PAIRING.md` §3.2) — hosted/Cloud-API provisioning is not something this client initiates; it only ever observes the resulting account type and platform markers on accounts that already have it.

No pairing, ADV signature, or companion-key flow for the BSP/Cloud-API relationship itself was found anywhere in this APK; account security's canonical-user/password machinery (`WA_ACCOUNT_SECURITY.md`) and the multi-device identity machinery are both unrelated to how a BSP comes to operate a number — that provisioning happens entirely server-side / on Meta's business platform and leaves no trace in this client beyond the markers above.

### 9.4 Telemetry

The `wam_ts_navigation` logging event (`C1EO`, found) carries three independent business-context booleans per logged navigation: `is_cloudapi`, `is_onpremises`, `is_smb`, plus `is_canonical_ent_present` and `is_meta_ai_thread`. `ChatDescription` (`com.whatsapp.gapenforcement.dto`) separately carries `isEnterpriseBusiness`. Neither class exposes how these booleans are computed beyond what section 9.1/9.2 already describes; they are reporting-only and do not gate any user-visible behaviour in the files read. (2.27.2.2: `is_cloudapi`, `is_onpremises`, `is_canonical_ent_present`, `is_meta_ai_thread`, `isEnterpriseBusiness` string constants re-found; the event class id rotated.)

---

## 10. Key distinctions

| A | B |
|---|---|
| "Managed account" (`ManagedAccount*`, PAA/PMA/PMTA) — a **minor's own account**, supervised by a parent | a business number **operated by a provider** over Cloud API — no "managed account" string anywhere for this case |
| Sponsor/dependent link: two independent, normally-registered WhatsApp accounts, no device pairing | hosted business number: one account, `accountType=HOSTED`, device id 99, no companion device at all |
| `w:mex` `ManagedAccount*` operations, schema `whatsapp-android-mex` (section 3.1) | verified-name certificate fields over `w:biz` (`host_storage`, `actual_actors`) — different stanza, different schema |
| `business_state_id` coexistence banners (self-managed Business app **and** API-hosted at once) | a purely self-managed business (regular WhatsApp Business app on its own device, issuer prefix `smb:`) |
| `is_smb` telemetry flag (small/medium business using the Business app) | `is_cloudapi` / `is_onpremises` telemetry flags (API-side hosting) |
| `ManagedAccountRevokeLinkingMutation` (ends parental supervision) | `remove-companion-device` (unrelated: removes a linked device; see `WA_LINKED_DEVICE_PAIRING.md` §7) |

---

## 11. Complete flows

### 11.1 Parental supervision: linking a dependent

```
[Sponsor]                                  [Server]                         [Dependent]
   │ deep link / in-app entry                  │                                 │
   ▼                                            │                                 │
ManagedAccountInitiateLinkingQuery (no vars) ──►│
   │◄── linking material (token/URL, expiry)    │
   │  share with dependent (deep link / code)   │
   │                                            │                                 │
   │                                            │◄── dependent opens link ───────│
   │                                            │   ManagedAccountValidateLinkingQuery {linking_token, pairing_material} (2.27.2.2 MexSponsorValidateLinkingApi)
   │                                            │   ManagedAccountAcceptLinkingMutation {linking_token, pairing_material, sponsor_pin} (2.27.2.2 MexSponsorAcceptLinkingApi)
   │◄── notification: sponsor_jid (PaaAcceptLinkingIBHandler) ────────────────────│
   │                                            │   ManagedAccountCompleteLinkingMutation {sponsor_jid, sponsor_pin} (2.27.2.2 MexManagedAccountCompleteLinkingApi)
   ▼                                            │                                 ▼
local ManagedAccountConnection row created on both sides (role=SPONSOR / DEPENDENT, connectionLid, connectionPnJid, linkTs)
   │                                            │                                 │
   ▼                                            │                                 ▼
periodic ManagedAccountQuery (no vars) + ManagedAccountSyncActivities ──────────► sponsor controls hub / activity alerts
```

### 11.2 Business number delegated to a provider: what the peer's client sees

```
[Peer opens a chat/profile/call with the business number]
   │
   ▼
local verified-name cert for that JID: host_storage, actual_actors, privacy_mode_ts, issuer (smb:/ent:)
   │
   ▼
C198628cb.A02() → business_state_id (0-17)
   │
   ├─ id 15 (certificate missing/revoked)          → "no longer an official business account" (str08b3 family)
   ├─ ids 5/6/9/10 (hostStorage==2, or chat-gated)  → "uses a secure service from Meta to manage this chat/call" (str080d/f family)
   └─ ids 16/17 (coexistence residual states)       → "uses multiple tools... Business app AND a secure service from Meta" (str38ef-fb family)
```

---

## 12. Unknowns

| Topic | Reason |
|---|---|
| Full tuple→`business_state_id` table (all 18 values) | decompiler region-overflow on `C198628cb.A02()`; several branches merged |
| Exact numeric meaning of `hostStorage`/`actualActors` beyond the `smb:`/`ent:` issuer-prefix proxy | no named constants in this client; mapping to on-premises/Cloud-API/BSP terms is inferred from public Business Platform terminology, not read from code |
| Variables/response fields of `ManagedAccountValidateLinkingQuery`, `AcceptLinkingMutation`, `CompleteLinkingMutation`, `RevokeLinkingMutation`, `SyncActivities`, `UpdatePinMutation`, `GetSponsorAgeVerificationInfoQuery` | doc_ids confirmed in assets; no call site with variable names found in the 2.26.41.6 build. 2.27.2.2: request keys read from the `Mex*Api` classes (section 3.1), except `GetSponsorAgeVerificationInfoQuery` (none); response fields still unread beyond argo names |
| Meaning of `A09` boolean feeding "client" code 4 | consumed only as a gate; no name or comment |
| Extra rights of `SPONSOR_ADMIN` vs `SPONSOR` | role exists; differentiated behaviour not traced |
| Expansion of codenames PAA / PMA / PMTA | never spelled out in strings or comments; usage context only |
| Reachability of `ManagedAccountDebugConnectionActivity`/`DebugPinAuthActivity` from release builds | naming suggests debug-only; no launch path found either way (2.27.2.2: not exported, no launcher or `startActivity`/`const-class` found; trigger still unknown) |
| Server-side provisioning of a Cloud-API-hosted number (section 9.3) | entirely server-side; this client never initiates it and only observes resulting markers |
| Whether any client code can distinguish "operated by Meta directly" from "operated by a third-party BSP via Meta's Cloud API" | both appear to collapse into the same `hostStorage`/`actualActors`/platform-type signals; no separate BSP identifier field was found |
| Actual traffic | static analysis only |

---

## 13. 2.27.2.2 re-verification note (2026-12-31)

Spot check of consumer 2.27.2.2 (apktool tree) plus the research archive's `2.27.2.2` deltas; header stays at 2.26.41.6 because the whole report was not re-checked. Static only, nothing tested on a live server.

| Claim group | Result in 2.27.2.2 | Tier |
|---|---|---|
| Parental-supervision class set, role/age/graduation enum constants, PIN/log/pref strings (`triggerTeenGraduationEagerly`, `paa_*`, `privacy_dependent_account_messages`, `is_pmta`, `is_teen_dependent`, `extra_auth_entry_point`) | unchanged; obfuscated ids rotated (see tags in 2.1/2.2/8) | found |
| doc_ids | 5 of 9 rotated vs this report: Query, InitiateLinking, ValidateLinking, GetSponsorAgeVerificationInfo, RevokeLinking (tags in 3.1); 4 unchanged | found |
| New in the 2.27.2.2 catalog vs this report's list | 3 graduation/transition ops, `snoozeStatus` field, graduation classes (`GraduationCommitter`, `PmaGraduationChoiceActivity`, `ManagedAccountMigrationTaskExecutor`); whether they predate 2.27.2.2 was not checked | found (presence) |
| Request keys of the previously untraced ops | resolved from `Mex*Api` classes (3.1) | found; flow direction inferred |
| Business-cert section 9 | `ent:`/`smb:`, `hostStorage`/`actualActors`/`privacyModeTs` re-found; `business_state_id` table (ids 0-17) and the `str...` resource ids not re-verified | found / unverified |
