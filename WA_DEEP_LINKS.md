# WhatsApp Deep Links and Intents — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** URL schemes and hosts handled by WhatsApp Android (consumer and Business), the `DeepLinkActivity` alias / parser / dispatcher structure, the route families behind it, reject-reason gating, the bug-bash and AB-override links, and the intent actions and extras of exported components (Meta-app bridges, providers, receivers, runtime-enabled components, test hooks)

---

## 1. Overview

WhatsApp Android funnels almost every external link through one non-exported activity, `com.whatsapp.deeplink.ui.DeepLinkActivity`, reachable only through exported `activity-alias` entries. The alias `com.whatsapp.TextAndDirectChatDeepLink` carries the web hosts (`wa.me`, `api.whatsapp.com`, `whatsapp.com` paths) and the custom schemes `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet`. A parser (`X/Hsh` in 2.27.2.2) turns the URI into an integer route code or a reject reason; a dispatcher (`X/JRS`) builds the target `Intent`; a legacy packed-switch of 276 codes in `DeepLinkActivity` runs the handler, with a newer "DFA" resolver tried first.

Key numbers (2.27.2.2, `found` by manifest parse, both apps):

| Fact | Consumer | Business |
|------|----------|----------|
| Data-bearing intent filters | 44 (149 filters in total, research archive) | 43 |
| `whatsapp://` hosts | 56 distinct (research archive counted 57) | 54 |
| `whatsapp-consumer://` hosts | 58 | - |
| `whatsapp-smb://` hosts | 1 (`r`) | 61 |
| `whatsapp-sheet://` hosts | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Redirect action | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Exported manifest components | 103 (32 aliases, 23 activities, 18 services, 18 receivers, 12 providers) | not counted |

Evidence tiers follow the research archive contract: `found` = literal in the 2.27.2.2 manifest or smali, `inferred` = reading of control flow or a cross-build name match, `unknown` = not determined. Nothing here is `tested`; no link was resolved on a device. Obfuscated class ids rotate every build and are tagged with the version they were read in. The route-by-route catalog (section 5) comes from a 2.26.35.2 scan and was not re-run.

Related reports: pre-registration link behaviour (`whatsapp://s/signup`, OTP email links, `/dl?wsu=`, the pre-registration gate) is in `WA_ACCOUNT_LESS_SURFACE.md` section 4; the dev/beta activators and the bug-bash summary are in `WA_DEV_BETA_FEATURES.md` section 2.3; group invite, call and event links are in `WA_GROUPS_AND_COMMUNITIES.md` and `WA_CALL_LINKS.md`. This report covers the dispatch structure, the host/scheme tables and the exported-component surface in one place and does not repeat those walkthroughs.

---

## 2. Manifest entry points

### 2.1 Link-handling components (2.27.2.2, consumer)

| Component | Kind / target | Filters (autoVerify marked) | Tier |
|-----------|---------------|-----------------------------|------|
| `TextAndDirectChatDeepLink` | exported alias -> `DeepLinkActivity` | see 2.2 | found |
| `OrgInviteLinkDeepLink` | exported alias -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | exported alias -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | no filter in this manifest | found |
| `WhatsAppVpcEntryActivity` | exported, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | exported, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; the `/oauth_account_linking_mobile/login_redirect` path sits on the main alias | found |
| `HomeActivity` | exported | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` and `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | exported | `whatsapp://consent` (autoVerify attribute set on a custom scheme; effect none, inferred) | found |
| `Conversation` | exported | `sms:` / `smsto:` VIEW and SENDTO; also action `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | exported | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` requires `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | exported, permission `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | exported but `enabled=false` | `upi://pay`, `upi://mandate` | found |

`DeepLinkActivity` has no filters of its own; Android Auto, widgets and share targets are covered in 7.4 and 8.1.

### 2.2 Filters on `TextAndDirectChatDeepLink`

| Filter group | Scheme / host | Paths | Actions | Tier |
|--------------|---------------|-------|---------|------|
| Web chat links | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` plus 71 `pathPattern` entries (`/.`, `/..`, `/...` ...), so any short path matches | VIEW | found |
| whatsapp.com paths | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http and https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| In-house ad linking | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Main custom-scheme group | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | 43 hosts in this one filter (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + redirect | found |
| Single-host filters | `whatsapp` | `caravan` (VIEW only), `chat-theme` (VIEW only), `bugbash` (VIEW only), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, `profile` with path `/username` (last four with the redirect action) | see left | found |
| Consumer business group | `whatsapp-consumer` | 58 hosts, see 3.2 | VIEW + redirect | found |

The `wa.me` / `api.whatsapp.com` filter has `autoVerify="true"` and covers https hosts only. Every custom-scheme filter lacks `autoVerify`, so any app can claim `whatsapp://` URIs when the user picks it; resolution is therefore not exclusive (inferred from Android semantics, not tested).

---

## 3. Schemes and hosts

### 3.1 `whatsapp://` (consumer, 56 hosts, found)

| Group | Hosts |
|-------|-------|
| Chat / call / messaging | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Settings / account | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (path `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Linking / auth | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Commerce / payments | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Feature / staged | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (consumer, 58 hosts) and `whatsapp-smb://` (Business, 61 hosts)

Both lists are the same business-oriented set; consumer WhatsApp uses it to hand business links to the Business app (inferred from host names and the redirect action; no sender of the action was found). Consumer set (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Business `whatsapp-smb://` hosts are the same list plus `customer-manager`, `sso` and `r` (found, 61). Business-only entry: `https://b.whatsapp.com/sso/callback` handled by `WebLoginResultHandlerActivity` (research archive, not re-read).

### 3.3 Other schemes and web hosts

| URI | Component | Notes | Tier |
|-----|-----------|-------|------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | alias via parser | route families in section 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | parser code 193 | web sign-up hand-off | found; see `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | main alias | only host left on this scheme (the 35.2 `whatsapp-sheet://smartglasses` entry is gone since 2.26.49.6) | found |
| `whatsapp-plus` | parser smali only | two occurrences in `X/Hsh`; no manifest filter | found (string), inferred (meaning unknown) |
| `wajest://` | none | builder strings only, no scheme in either manifest, see 8.4 | found |

---

## 4. Dispatch structure

### 4.1 Pipeline

| Stage | 2.27.2.2 id | 2.26.49.6 id | 2.26.35.2 id | Role |
|-------|-------------|--------------|--------------|------|
| Alias entry | `TextAndDirectChatDeepLink` | same | same | exported, stable name |
| Parser (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k lines; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI to route code or reject reason |
| Route table / Intent builder | `X/JRS` (~27k lines, `A04`/`A05`/`A06` return `Intent`, 80 `http://wa.me/` constants) | `X/Ll5` (81 constants) | `X/FC7.A05` (154 direct URL refs) | code to target `Intent` |
| Handler switch | `DeepLinkActivity` packed-switch, 276 entries (codes 1..276) | - | - | per-code handlers |
| Newer resolver | "DFA" (`handleByGlobalUriResolver`) tried before the legacy switch | - | - | flag code `unknown` |
| Verification query | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | sends platform `ANDROID`, `release_channel` `BETA` |

All ids are `found` per build; none is current outside its own version. Log strings written by the parser and activity (stable across builds): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. These `DEBUG/` lines are ordinary release logging, not a debug UI (found).

### 4.2 Route codes seen in code (2.27.2.2, found)

| Code | Route | Gate / note |
|------|-------|-------------|
| 30 | `whatsapp://support` | needs connectivity |
| 62 | `whatsapp://help/<segment>` | offline branch logs `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560, nonce, see 4.4 |
| 154 (0x9a) | `override-abprops` host | falls into default branch (rejected), see 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | regex only |
| 216 | `whatsapp://s/signup` | AB 25005 or 25801 |
| 234 (0xea) | `bugbash` path segment | account on device and AB 1777, see 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, gate `unknown` |
| 257 (0x101), 266 (0x10a) | `hatch` family | beyond the 276-entry table in practice handled outside it (DFA path) |
| 277 (0x115) | `whatsapp://caravan` | gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | gate `unknown` |

Codes 0x101/0x10a/0x115/0x117 fall outside the 1..276 packed-switch; where they are actually handled is `unknown` (research archive: DFA path or another dispatcher). About 111 codes in the switch map to the default branch (`pswitch_0` -> `goto_4`), i.e. no handler in the legacy switch (found, count from research archive).

### 4.3 Reject-reason table

`DeepLinkActivity.A0Y(Integer)` maps 81 integers to analytics labels. Many are feature kill-switch names, so the table is the closest thing to a gate list (found). Selected entries:

| Int | Label | Int | Label |
|-----|-------|-----|-------|
| 1 | `not_supported_on_companion` | 2 | `empty_scheme` |
| 4 | `no_match` | 6 | `edit_profile_photo_disabled` |
| 8 | `community_creation_disabled` | 12 | `chat_theme_gate_disabled` |
| 35 | `event_link_disabled` | 37 | `hatch_disabled` |
| 38 | `abprop_override_not_allowed` | 50 | `meta_verified_not_enabled` |
| 51 | `premium_handling_disabled` | 52 | `premium_not_enabled` |
| 53 | `marketing_message_not_enabled` | 56 | `payment_disabled` |
| 61 | `smb_upi_qr_disabled` | 62 | `smb_br_pix_disabled` |
| 63 | `smb_mx_clabe_disabled` | 65 | `smb_biz_tab_data_sharing_disabled` |
| 70 | `settings_feature_disabled` | 72 | `settings_account_email_disabled` |
| 75 | `settings_verify_email_disabled` | 78 | `settings_coex_https_disabled` |

Other reject strings (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. The reject path sends `release_channel "BETA"` to the verification query in the shipped build (found; server use `unknown`).

### 4.4 Gated link kinds (found unless marked)

| Link | Gate | Detail |
|------|------|--------|
| `whatsapp://code-linking` (and `whatsapp-consumer://`) | AB 4560 (0x11d0, catalog name `ENABLE_CODE_LINKING_DEEP_LINK`, name `inferred` from 2.26.35.8, default `false`) | log `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; nonce prefs `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; window 300000 (unit inferred ms); nonce created only by consumer `/altLinkingPrefillRequest` |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | reject reason 37 `hatch_disabled` | AI-agents onboarding; handler outside the 276 table |
| `whatsapp://chat-theme` | reasons 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | chat theme preset link |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | log `handleAi*Link: entry point disabled` | Meta AI entry points; see `WA_META_AI.md` |
| Chat-transfer link with `otpCode` | log `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | link-only account transfer is refused |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | component `enabled=false`, enabled at runtime (see 8.1) | India UPI |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | reason `smart_glasses_no_match` | connect bottom-sheet |
| `whatsapp://caravan` | route 0x115, gate `unknown` | consumer-only; `EsimDownloadReceiver` not exported |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | route 0x117, gate `unknown` | parental / family-center verification (name-based, inferred) |
| `whatsapp://consent` | `unknown` | exported `ConsentActivity` |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | org invite; see `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | in-house ad linking |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` and `r` are the sign-up and email-OTP hosts in `WA_ACCOUNT_LESS_SURFACE.md` |

Pre-registration behaviour: every handler checks registration state itself; `not_allowed_before_registration` is the common reject (see `WA_ACCOUNT_LESS_SURFACE.md` section 4.3).

---

## 5. Route families (2.26.35.2 catalog)

Source: a URL scan of `WhatsApp_2.26.35.2.apks` (12 dex files, 190 URL records: 174 direct, 8 manifest filters, 5 parser routes, 3 resource literals). Counts were **not** re-run on 2.27.2.2; the route set is a lower bound for the current build, and a path present here may have moved, changed gate or been removed. In 2.26.35.2 the 154 `http(s)://wa.me/...` strings sat in `X/FC7.A05`; the same paths are expected in `X/JRS` now (inferred from the 80 `http://wa.me/` constants there, not diffed). The full per-route list lives in the research archive `Etc/deep-links/info.md`.

| Family (paths under `https://wa.me/` and `api.whatsapp.com/`) | Examples | Purpose (static name reading) |
|---------------------------------------------------------------|----------|-------------------------------|
| Chat entry | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | direct chat, self-chat, group creation, business short link |
| Settings | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | open a settings screen; `?source=` and `?page=` forwarded |
| Privacy | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | privacy screens |
| Permissions | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | permission prompts |
| Profile | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | profile and username editing |
| Business tools | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | Business app management screens |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (also `?s=26` from the widget), `ais/<id>` | AI input and AI conversation entry |
| Calling awareness | `calling/awareness/{calls-tab,group-call}` | feature nudges |
| Chat PSA tutorials | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | in-chat feature demos |
| Community / status / misc | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | assorted |
| Smart glasses | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | connect sheet; `parser route candidate`, medium confidence |

`foa_native_playground` is a Meta family-of-apps test surface by name (inferred); whether the route is reachable in release is `unknown`. Two 2.26.35.2 results stay as manifest facts only: no exact `wa.me`/`api.whatsapp.com` URL containing `smartglasses` was found in the DEX; the `smartglasses` filter entries are custom-scheme only.

Direct URL references by caller in 2.26.35.2 (top three, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Other callers are single references from `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` and the payments remittance coroutine.

---

## 6. Hidden activators and internal links

### 6.1 `bugbash` link (found, both apps)

Purpose: puts a device into a bug-bash session for one feature: optionally applies a named AB-prop variant, records the session, and links later in-app bug reports to a feature id. Meta-internal tester feature.

| Item | Detail |
|------|--------|
| Manifest | `whatsapp://bugbash` VIEW filter (consumer and Business) |
| Parser gate (`X/Hsh` consumer, `X/Eic` Business) | path-segment `bugbash` requires an account on the device (`hasMe`) AND AB prop 1777 (0x6f1); yields code 0xea |
| AB 1777 name | catalog name `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, boolean, default `false` (`inferred` for 2.27.2.2: same code, 2.26.35.8 catalog); same prop gates `InAppBugReportingActivity` dev view |
| Handler | drops the link when the scheme is `whatsapp`; otherwise needs exactly one path segment `bugbash` |
| Query parameters | `feature_id`, `feature_name` (both required, non-blank), `variants`, `min_versions`, `category` |
| `variants` | JSON array of `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | JSON array of `{platform, build_type, min_version}`; only entries with platform `android` and build type `beta` are compared with the running `2.27.2.2` |
| Session storage | `X/JLQ` SharedPreferences keys `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; runnable tag `bugbash_variant_override` |
| Meta-internal URL | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (dialog helper `X/JMp`) |
| UI | dialogs "Start bug bash" / "Leave session"; version-too-low text asks for the latest beta, alpha or debug build |

Reachable form: the `whatsapp://bugbash` manifest filter is effectively dead, because the `whatsapp` scheme branch returns reason 4 `no_match` and the handler drops the `whatsapp` scheme (found, 4.3). The reachable form is a one-segment web link on `wa.me` or `api.whatsapp.com`, since the 71 `pathPattern` entries match any short path (inferred; not resolved on a device). Where `JLQ`'s variant map is consumed by the AB-prop reader is `unknown`; users of `JLQ` include `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW`. Default state on a normal account: gated off by the internal-tester prop (`inferred`); server override `unknown`.

### 6.2 `override-abprops` link (found; effect `inferred` disabled)

| Item | Detail |
|------|--------|
| Manifest | `whatsapp-consumer://override-abprops` (consumer), `whatsapp-smb://override-abprops` (Business); VIEW + redirect action; not under `whatsapp://` |
| Parser | `X/Hsh` maps the host to reject reason 38 `abprop_override_not_allowed`, code 0x9a (154) |
| Dispatch | code 154 falls into the default branch of the 276-entry switch, same as about 111 other codes |
| Handler | none found that reads an `abprop` or `value` query for this route |
| Reading | AB-override link kind exists as a reject stub; the manifest filter is a leftover (`inferred`) |

### 6.3 Other internal-leaning links

| Link | Observation | Tier |
|------|-------------|------|
| `whatsapp://caravan` | route 0x115, consumer only, eSIM/caravan (name-based) | found; meaning inferred |
| `whatsapp-consumer://incognito` | Meta AI incognito chat settings (`IncognitoChatSettingsActivity`, not exported) | found; gate `unknown` |
| `whatsapp://hatch*` | Hatch (AI agents) onboarding, `hatch_disabled` reject | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; gate `unknown` |
| `whatsapp://s/signup` | AB 25005 or 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

Staged-link state per feature (off / gated) is tabulated in `WA_DEV_BETA_FEATURES.md` section 2.3.

---

## 7. Exported components other than links

`exp` = `android:exported="true"`. "No permission" means none declared in the manifest; code-level caller checks are named where found. Counts: 32 aliases, 23 activities, 18 services, 18 receivers, 12 providers exported in the consumer manifest (found).

### 7.1 Meta-app bridges and caller checks

| Component | Actions / extras | Protection | Tier |
|-----------|------------------|------------|------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | none (explicit start) | exp, no permission; `X/JNg.A03(context, intent)` caller check, log `Failed caller check` -> `setResult(0)`; on success uploads logs (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | extras `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, no permission; caller check; log `rejected retired Silent QR linking mode` | found; purpose (smart-glasses / Meta companion linking) inferred |
| `instrumentation.product.api.InstrumentationService` | action `com.whatsapp.instrumentation.REQUEST` | exp, no permission; provider `InstrumentationProvider` not exported (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | extras `qr_data`, `return_result_only`, `companion_platform_display` | exp, no permission; `getCallingPackage()` check ("untrusted caller"); AB 38033 (0x9491), name from log `enable_orbit_companion_link is off, linking nothing` | found (name in log); code not in the 2.26.35.8 catalog |

Caller allowlist class `X/JNg` (2.27.2.2): embeds the public Meta Android code-signing CA chain and a package allowlist that includes `com.facebook.stella_debug`. Manifest `<meta-data>` entries use the `fbpermission` model (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). The `<queries>` block lists `com.facebook.stella_debug` and `com.meta.testing` (Meta test companions; purpose inferred).

### 7.2 Providers without manifest permission (code-level checks)

| Provider | Authority / permission string | Notes |
|----------|-------------------------------|-------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, pagination contracts |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, auth-token minting; refuses companion and non-active accounts |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | family-of-apps; URI paths not enumerated |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | returns `FEATURE_DISABLED` when off |
| `PixelBestiesApiContentProvider` | manifest permission `com.google.permission.besties.API` | Google Pixel integration |
| `ExportMigrationContentProvider` | manifest permission `com.apple.movetoios.ACCESS` | iOS-to-Android transfer |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | read permission `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | migration |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | none | third-party sticker API; see `WA_STICKERS.md` |

All found (research archive, 2.27.2.2). These are inter-app interfaces, not debug features.

### 7.3 Services and receivers

| Component | Action | Notes | Tier |
|-----------|--------|-------|------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, Garmin binding shim | - | callers unknown beyond names | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | OTP autofill handshake; checks "OTP intent has no caller info"; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | same handshake family | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | push channel | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | family phone-id request | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | Google account transfer | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | lifecycle | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | guarded by `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | guarded by `android.permission.DUMP` | found |

Not-exported notification receivers (for example `DeclineIntentReceiver` with `com.whatsapp.calling.hangup_call`, `reject_call`; `AlarmBroadcastReceiver` with `com.whatsapp.action.DAILY_CRON`) carry no debug action (found). Dynamic `registerReceiver` calls were not enumerated.

### 7.4 Share, sticker, voice and system hooks

| Component | Action | Notes |
|-----------|--------|-------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| `SetAsProfilePhoto` alias -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | alias disabled in manifest, enabled at runtime (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `SENDTO` / `VIEW` on `sms`, `smsto` | exp |

Custom permissions declared by both apps (all signature level, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Runtime-enabled components and debug surface

### 8.1 Components shipped `enabled="false"`, switched on with `setComponentEnabledSetting`

| Component | Enabler (2.27.2.2) | Gate | Tier |
|-----------|--------------------|------|------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, log `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, catalog name `ENABLE_ANDROID_AUTO_UI_UPGRADE`, default `false`, name inferred) plus Android Auto install check; enabler also in Business | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, log `MetaAiEngagementBoostReconciler/setEnabled` | config 45252 (0xb0c4) / 45268 (0xb0d4); names `unknown` | found |
| `metaai.FbQpImageDraftCapability` (action `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, log `MetaAiQpDraftCapabilityReconciler/reconcile` | config 42608 (0xa670); name `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; India only | found |
| `migration.export.ui.ExportMigrationActivity` (action `com.whatsapp.intent.action.migrate.ios.START`, permission `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| `AppIcon01` .. `AppIcon14` launcher aliases | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | alternate icons; selection not traced | found |

### 8.2 Debug and dev activities declared in the manifest

| Component | Exported | Notes |
|-----------|----------|-------|
| `backup.debugscreen.BackupDebugActivity` | no | "Backup Info" item in `SettingsGoogleDrive` only when AB 35525 (0x8ac5) is on and not running under Sapienz |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | no | launcher classes `X/CZa`, `X/Cch`, `X/CAm`; gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | no | callers `X/K3K`, `X/K1v`, `X/Hrn`; gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | no | extras `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; AB 1777 gates the dev view; pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | no | extras `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | no | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (default 3) picks the start screen of the cross-platform importer |
| `debug.core.library.DebugToolsActivity` | class absent | `setClassName` from `HomeActivity` (menu id `menuitem_debug_new` 0x7f0b2add, in `public.xml` but in no `res/menu`), `X/4yO`, `X/TZ9` and four registration/consent classes; the activity is stripped (inferred: debug menu exists only in internal builds); sibling names (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) are also absent |

No exported component accepts a `debug` or `test` extra at manifest level (found for the strings searched). The debug-named extras located are the `OSMOSIS_DEBUG_INITIAL_SCREEN` extra above, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 uses, appearance override) and `com.whatsapp.action.FORCE_REPLACE` (FCM re-registration in `RegistrationIntentService`).

### 8.3 Test-harness hooks (found; need adb or root to set)

| Property | Reader | Effect |
|----------|--------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (cached via `/system/bin/getprop`) | Meta Sapienz detector; hides "Backup Info" |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | E2E mode; `AbstractAppShellDelegate.onCreate` logs `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | Meta CI metadata for logging and config; header `X-FB-E2E-Config` appears in 3 classes |
| JVM property `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (log `RegistrationE2ETestUtils`) | age-collection test path in `X/OhH`, `X/Ofy`, `X/O52` |
| `wa.e2e.injectSyntheticPcm` (default true when readable) | `JNIUtils.getE2eInjectSyntheticPcm()` | VoIP synthetic PCM injection; native effect `unknown` |

The same strings exist in the Business build (counted in smali).

### 8.4 `wajest://` Jest E2E links (found strings; dead in release, inferred)

Strings: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` item 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. No `wajest` scheme in either manifest, no `JestE2EDeepLinkActivity` class in smali, and menu item 0x66 is never added in `onCreateOptionsMenu`. The guard message says the links are ignored unless built debug or SMOKE, so Jest automation is compiled out of this release (`inferred`).

### 8.5 Other manifest facts

- `android:debuggable="false"` in both manifests, no `testOnly`, `allowBackup="true"` (found).
- No `SECRET_CODE` / `android_secret_code` intent filter and no `*#*#` dialer handling found; `rg SECRET_CODE` hits only unrelated ChatLock secret-code UI classes (found for the strings searched, not for native libs).

---

## 9. Cross-links

| Topic | Report |
|-------|--------|
| Sign-up, OTP and registration-gated links, full manifest export list | `WA_ACCOUNT_LESS_SURFACE.md` |
| Staged and dev/beta link activators with default state | `WA_DEV_BETA_FEATURES.md` |
| Phoenix `br_verify_card_deeplink` broadcast (package-restricted) and Bloks `OpenUniversalLink` actions | `WA_SERVER_DRIVEN_UI.md` |
| Code-linking link and nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, incognito | `WA_META_AI.md` |
| Org invite link | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` and sticker providers | `WA_STICKERS.md` |

---

## 10. Notes / limits

Static analysis only (apktool manifest and smali of the consumer and Business 2.27.2.2 trees, plus research archive research from 2.26.35.2, 2.26.35.8 and 2.26.49.6). No link was resolved on a device and no traffic was intercepted; every "reachable" statement is `inferred` from filter shape and control flow. Re-checked for this report on 2.27.2.2 (manifest parse): filter counts, scheme/host sets, alias and activity filters, exported-component counts, debuggable flag, redirect actions, presence of the bridge and Orbit components. Everything else in sections 4, 6, 7 and 8 is taken from research archive 2.27.2.2 smali research and was not re-read.

Unknown or unverified:

| # | Item |
|---|------|
| 1 | Research archive says 57 distinct `whatsapp://` hosts; the manifest parse here gives 56. Cause of the off-by-one not determined |
| 2 | Per-route catalog (section 5) is 2.26.35.2; 174 direct / 5 parser routes not re-run on 2.27.2.2 or Business, so additions, removals and gate changes are unknown |
| 3 | Flag code and name gating the "DFA" resolver |
| 4 | Handler and gate for codes beyond 276 (hatch, caravan, vpc, incognito, subscriptions) |
| 5 | Gates for `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, `s`/`r` hosts beyond the reject-reason names |
| 6 | Sender of `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (string is not a smali constant) |
| 7 | Consumer of the bug-bash variant map in the AB-prop reader (`X/JLQ` users not traced) |
| 8 | Whether `https://wa.me/bugbash` resolves as described (inferred from `pathPattern` list, not run) |
| 9 | Meaning of `whatsapp-plus` in `X/Hsh` and whether `wa.me/qr/` still exists in the parser (no `wa.me/qr` string found in `X/Hsh`; present at 2.26.49.6) |
| 10 | AB-prop names for 38033, 45252, 45268, 42608 (not in the 2.26.35.8 catalog); 1777, 4560, 26387 are names carried over from an older build |
| 11 | Launch gates for dogfooder diagnostics, managed-account debug activities, runtime-enabled widgets, UPI receiver, iOS export activity |
| 12 | Family-app provider URI paths and partial Orbit provider method names not enumerated |
| 13 | Dynamic `registerReceiver` components not enumerated; dialer-code handling in native libs not searched |
| 14 | Business handlers checked by string presence and manifest diff only, not read per handler |
| 15 | Whether the `whatsapp://consent` autoVerify attribute has any effect on a custom scheme (inferred none) |

Obfuscated ids in this report (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) are valid for 2.27.2.2 only; older ids are tagged with their version and must be re-resolved by string for any other build.
