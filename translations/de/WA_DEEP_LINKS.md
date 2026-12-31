<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp Deep Links und Intents — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** URL-Schemes und Hosts, die WhatsApp Android (Consumer und Business) verarbeitet, die Struktur aus `DeepLinkActivity`-Alias / Parser / Dispatcher, die dahinterliegenden Route-Familien, Reject-Reason-Gating, die Bug-Bash- und AB-Override-Links sowie die Intent-Actions und Extras exportierter Komponenten (Meta-App-Bridges, Provider, Receiver, zur Laufzeit aktivierte Komponenten, Test-Hooks)

---

## 1. Überblick

WhatsApp Android leitet fast jeden externen Link durch eine einzige nicht exportierte Activity, `com.whatsapp.deeplink.ui.DeepLinkActivity`, die nur über exportierte `activity-alias`-Einträge erreichbar ist. Der Alias `com.whatsapp.TextAndDirectChatDeepLink` trägt die Web-Hosts (`wa.me`, `api.whatsapp.com`, `whatsapp.com`-Pfade) und die Custom-Schemes `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet`. Ein Parser (`X/Hsh` in 2.27.2.2) macht aus der URI einen ganzzahligen Route-Code oder einen Reject-Reason; ein Dispatcher (`X/JRS`) baut den Ziel-`Intent`; ein Legacy-Packed-Switch mit 276 Codes in `DeepLinkActivity` führt den Handler aus, wobei zuerst ein neuerer "DFA"-Resolver versucht wird.

Kennzahlen (2.27.2.2, `found` per Manifest-Parse, beide Apps):

| Fakt | Consumer | Business |
|------|----------|----------|
| Intent-Filter mit Daten | 44 (149 Filter insgesamt, Research archive) | 43 |
| `whatsapp://`-Hosts | 56 verschiedene (Research archive zählte 57) | 54 |
| `whatsapp-consumer://`-Hosts | 58 | - |
| `whatsapp-smb://`-Hosts | 1 (`r`) | 61 |
| `whatsapp-sheet://`-Hosts | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Redirect-Action | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Exportierte Manifest-Komponenten | 103 (32 Aliase, 23 Activities, 18 Services, 18 Receiver, 12 Provider) | nicht gezählt |

Die Evidence-Tiers folgen dem Research archive-Vertrag: `found` = Literal im 2.27.2.2-Manifest oder Smali, `inferred` = Lesart von Kontrollfluss oder Namensabgleich über Builds hinweg, `unknown` = nicht bestimmt. Nichts hier ist `tested`; kein Link wurde auf einem Gerät aufgelöst. Obfuszierte Klassen-IDs rotieren mit jedem Build und sind mit der Version markiert, in der sie gelesen wurden. Der Route-für-Route-Katalog (Abschnitt 5) stammt aus einem 2.26.35.2-Scan und wurde nicht neu ausgeführt.

Verwandte Reports: Das Link-Verhalten vor der Registrierung (`whatsapp://s/signup`, OTP-E-Mail-Links, `/dl?wsu=`, das Pre-Registration-Gate) steht in `WA_ACCOUNT_LESS_SURFACE.md` Abschnitt 4; die Dev/Beta-Aktivatoren und die Bug-Bash-Zusammenfassung stehen in `WA_DEV_BETA_FEATURES.md` Abschnitt 2.3; Gruppeneinladungs-, Anruf- und Event-Links stehen in `WA_GROUPS_AND_COMMUNITIES.md` und `WA_CALL_LINKS.md`. Dieser Report behandelt Dispatch-Struktur, Host/Scheme-Tabellen und die Oberfläche der exportierten Komponenten an einem Ort und wiederholt diese Walkthroughs nicht.

---

## 2. Manifest-Einstiegspunkte

### 2.1 Link-verarbeitende Komponenten (2.27.2.2, Consumer)

| Komponente | Art / Ziel | Filter (autoVerify markiert) | Tier |
|-----------|---------------|-----------------------------|------|
| `TextAndDirectChatDeepLink` | exportierter Alias -> `DeepLinkActivity` | siehe 2.2 | found |
| `OrgInviteLinkDeepLink` | exportierter Alias -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | exportierter Alias -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | Alias -> `DeepLinkActivity` | kein Filter in diesem Manifest | found |
| `WhatsAppVpcEntryActivity` | exportiert, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); Meta-Data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | exportiert, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; der Pfad `/oauth_account_linking_mobile/login_redirect` liegt auf dem Haupt-Alias | found |
| `HomeActivity` | exportiert | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` und `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | Alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | Alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | exportiert | `whatsapp://consent` (autoVerify-Attribut auf einem Custom-Scheme gesetzt; Wirkung keine, inferred) | found |
| `Conversation` | exportiert | `sms:` / `smsto:` VIEW und SENDTO; außerdem Action `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | exportiert | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` verlangt `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | exportiert, Permission `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | exportiert, aber `enabled=false` | `upi://pay`, `upi://mandate` | found |

`DeepLinkActivity` hat keine eigenen Filter; Android Auto, Widgets und Share-Targets sind in 7.4 und 8.1 behandelt.

### 2.2 Filter auf `TextAndDirectChatDeepLink`

| Filtergruppe | Scheme / Host | Pfade | Actions | Tier |
|--------------|---------------|-------|---------|------|
| Web-Chat-Links | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` plus 71 `pathPattern`-Einträge (`/.`, `/..`, `/...` ...), sodass jeder kurze Pfad passt | VIEW | found |
| whatsapp.com-Pfade | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http und https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| In-House-Ad-Linking | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Haupt-Custom-Scheme-Gruppe | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | 43 Hosts in diesem einen Filter (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + Redirect | found |
| Einzel-Host-Filter | `whatsapp` | `caravan` (nur VIEW), `chat-theme` (nur VIEW), `bugbash` (nur VIEW), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, `profile` mit Pfad `/username` (die letzten vier mit der Redirect-Action) | siehe links | found |
| Consumer-Business-Gruppe | `whatsapp-consumer` | 58 Hosts, siehe 3.2 | VIEW + Redirect | found |

Der `wa.me` / `api.whatsapp.com`-Filter hat `autoVerify="true"` und deckt nur https-Hosts ab. Jedem Custom-Scheme-Filter fehlt `autoVerify`, daher kann jede App `whatsapp://`-URIs beanspruchen, wenn der Nutzer sie wählt; die Auflösung ist deshalb nicht exklusiv (inferred aus Android-Semantik, nicht getestet).

---

## 3. Schemes und Hosts

### 3.1 `whatsapp://` (Consumer, 56 Hosts, found)

| Gruppe | Hosts |
|-------|-------|
| Chat / Anruf / Messaging | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Einstellungen / Account | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (Pfad `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Linking / Auth | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Commerce / Zahlungen | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Feature / gestaffelt | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (Consumer, 58 Hosts) und `whatsapp-smb://` (Business, 61 Hosts)

Beide Listen sind dieselbe business-orientierte Menge; Consumer-WhatsApp nutzt sie, um Business-Links an die Business-App zu übergeben (inferred aus Host-Namen und der Redirect-Action; kein Sender der Action gefunden). Consumer-Menge (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Die Business-Hosts von `whatsapp-smb://` sind dieselbe Liste plus `customer-manager`, `sso` und `r` (found, 61). Nur-Business-Eintrag: `https://b.whatsapp.com/sso/callback`, verarbeitet von `WebLoginResultHandlerActivity` (Research archive, nicht neu gelesen).

### 3.3 Weitere Schemes und Web-Hosts

| URI | Komponente | Hinweise | Tier |
|-----|-----------|-------|------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | Alias über Parser | Route-Familien in Abschnitt 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | Parser-Code 193 | Web-Sign-up-Übergabe | found; siehe `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | Haupt-Alias | einziger verbliebener Host auf diesem Scheme (der Eintrag `whatsapp-sheet://smartglasses` aus 35.2 ist seit 2.26.49.6 weg) | found |
| `whatsapp-plus` | nur Parser-Smali | zwei Vorkommen in `X/Hsh`; kein Manifest-Filter | found (String), inferred (Bedeutung unknown) |
| `wajest://` | keine | nur Builder-Strings, kein Scheme in beiden Manifesten, siehe 8.4 | found |

---

## 4. Dispatch-Struktur

### 4.1 Pipeline

| Stufe | 2.27.2.2-ID | 2.26.49.6-ID | 2.26.35.2-ID | Rolle |
|-------|-------------|--------------|--------------|------|
| Alias-Einstieg | `TextAndDirectChatDeepLink` | gleich | gleich | exportiert, stabiler Name |
| Parser (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k Zeilen; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI zu Route-Code oder Reject-Reason |
| Route-Tabelle / Intent-Builder | `X/JRS` (~27k Zeilen, `A04`/`A05`/`A06` liefern `Intent`, 80 `http://wa.me/`-Konstanten) | `X/Ll5` (81 Konstanten) | `X/FC7.A05` (154 direkte URL-Referenzen) | Code zu Ziel-`Intent` |
| Handler-Switch | `DeepLinkActivity`-Packed-Switch, 276 Einträge (Codes 1..276) | - | - | Handler pro Code |
| Neuerer Resolver | "DFA" (`handleByGlobalUriResolver`), vor dem Legacy-Switch versucht | - | - | Flag-Code `unknown` |
| Verifikations-Query | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | sendet Plattform `ANDROID`, `release_channel` `BETA` |

Alle IDs sind pro Build `found`; keine ist außerhalb ihrer eigenen Version aktuell. Log-Strings, die Parser und Activity schreiben (über Builds hinweg stabil): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. Diese `DEBUG/`-Zeilen sind gewöhnliches Release-Logging, keine Debug-UI (found).

### 4.2 Im Code gesehene Route-Codes (2.27.2.2, found)

| Code | Route | Gate / Hinweis |
|------|-------|-------------|
| 30 | `whatsapp://support` | braucht Konnektivität |
| 62 | `whatsapp://help/<segment>` | Offline-Zweig loggt `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560, Nonce, siehe 4.4 |
| 154 (0x9a) | `override-abprops`-Host | fällt in den Default-Zweig (abgelehnt), siehe 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | nur Regex |
| 216 | `whatsapp://s/signup` | AB 25005 oder 25801 |
| 234 (0xea) | `bugbash`-Pfadsegment | Account auf dem Gerät und AB 1777, siehe 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, Gate `unknown` |
| 257 (0x101), 266 (0x10a) | `hatch`-Familie | jenseits der 276-Einträge-Tabelle, praktisch außerhalb davon behandelt (DFA-Pfad) |
| 277 (0x115) | `whatsapp://caravan` | Gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | Gate `unknown` |

Die Codes 0x101/0x10a/0x115/0x117 liegen außerhalb des Packed-Switch 1..276; wo sie tatsächlich behandelt werden, ist `unknown` (Research archive: DFA-Pfad oder ein anderer Dispatcher). Etwa 111 Codes im Switch laufen in den Default-Zweig (`pswitch_0` -> `goto_4`), d. h. kein Handler im Legacy-Switch (found, Zahl aus dem Research archive).

### 4.3 Reject-Reason-Tabelle

`DeepLinkActivity.A0Y(Integer)` bildet 81 Integer auf Analytics-Labels ab. Viele davon sind Feature-Kill-Switch-Namen, daher ist die Tabelle das Nächstliegende an einer Gate-Liste (found). Ausgewählte Einträge:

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

Weitere Reject-Strings (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. Der Reject-Pfad sendet im ausgelieferten Build `release_channel "BETA"` an die Verifikations-Query (found; serverseitige Verwendung `unknown`).

### 4.4 Gegatete Link-Arten (found, sofern nicht anders markiert)

| Link | Gate | Detail |
|------|------|--------|
| `whatsapp://code-linking` (und `whatsapp-consumer://`) | AB 4560 (0x11d0, Katalogname `ENABLE_CODE_LINKING_DEEP_LINK`, Name `inferred` aus 2.26.35.8, Default `false`) | Log `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; Nonce-Prefs `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; Fenster 300000 (Einheit inferred ms); Nonce wird nur vom Consumer-`/altLinkingPrefillRequest` erzeugt |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | Reject-Reason 37 `hatch_disabled` | KI-Agenten-Onboarding; Handler außerhalb der 276er-Tabelle |
| `whatsapp://chat-theme` | Reasons 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | Chat-Theme-Preset-Link |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | Log `handleAi*Link: entry point disabled` | Meta-AI-Einstiegspunkte; siehe `WA_META_AI.md` |
| Chat-Transfer-Link mit `otpCode` | Log `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | reiner Link-Account-Transfer wird verweigert |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | Komponente `enabled=false`, zur Laufzeit aktiviert (siehe 8.1) | Indien UPI |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | Reason `smart_glasses_no_match` | Connect-Bottom-Sheet |
| `whatsapp://caravan` | Route 0x115, Gate `unknown` | nur Consumer; `EsimDownloadReceiver` nicht exportiert |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | Route 0x117, Gate `unknown` | Eltern- / Family-Center-Verifikation (namensbasiert, inferred) |
| `whatsapp://consent` | `unknown` | exportierte `ConsentActivity` |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | Org-Einladung; siehe `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | In-House-Ad-Linking |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` und `r` sind die Sign-up- und E-Mail-OTP-Hosts in `WA_ACCOUNT_LESS_SURFACE.md` |

Verhalten vor der Registrierung: Jeder Handler prüft den Registrierungsstatus selbst; `not_allowed_before_registration` ist der übliche Reject (siehe `WA_ACCOUNT_LESS_SURFACE.md` Abschnitt 4.3).

---

## 5. Route-Familien (2.26.35.2-Katalog)

Quelle: ein URL-Scan von `WhatsApp_2.26.35.2.apks` (12 Dex-Dateien, 190 URL-Records: 174 direkt, 8 Manifest-Filter, 5 Parser-Routen, 3 Resource-Literale). Die Zahlen wurden auf 2.27.2.2 **nicht** neu ausgeführt; die Route-Menge ist eine Untergrenze für den aktuellen Build, und ein hier vorhandener Pfad kann verschoben, im Gate geändert oder entfernt worden sein. In 2.26.35.2 lagen die 154 `http(s)://wa.me/...`-Strings in `X/FC7.A05`; dieselben Pfade werden jetzt in `X/JRS` erwartet (inferred aus den 80 dortigen `http://wa.me/`-Konstanten, nicht per Diff geprüft). Die vollständige Liste pro Route liegt im Research archive unter `Etc/deep-links/info.md`.

| Familie (Pfade unter `https://wa.me/` und `api.whatsapp.com/`) | Beispiele | Zweck (statische Namenslesung) |
|---------------------------------------------------------------|----------|-------------------------------|
| Chat-Einstieg | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | direkter Chat, Self-Chat, Gruppenerstellung, Business-Kurzlink |
| Einstellungen | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | öffnet einen Einstellungsbildschirm; `?source=` und `?page=` werden weitergereicht |
| Privatsphäre | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | Privatsphäre-Bildschirme |
| Berechtigungen | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | Berechtigungsabfragen |
| Profil | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | Profil- und Username-Bearbeitung |
| Business-Tools | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | Verwaltungsbildschirme der Business-App |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (auch `?s=26` vom Widget), `ais/<id>` | KI-Eingabe und Einstieg in KI-Konversationen |
| Calling Awareness | `calling/awareness/{calls-tab,group-call}` | Feature-Hinweise |
| Chat-PSA-Tutorials | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | In-Chat-Feature-Demos |
| Community / Status / Sonstiges | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | gemischt |
| Smart Glasses | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | Connect-Sheet; `parser route candidate`, mittleres Vertrauen |

`foa_native_playground` ist dem Namen nach eine Meta-Family-of-Apps-Testoberfläche (inferred); ob die Route im Release erreichbar ist, ist `unknown`. Zwei Ergebnisse aus 2.26.35.2 bleiben reine Manifest-Fakten: Es wurde keine exakte `wa.me`/`api.whatsapp.com`-URL mit `smartglasses` in der DEX gefunden; die `smartglasses`-Filtereinträge sind nur Custom-Scheme.

Direkte URL-Referenzen nach Aufrufer in 2.26.35.2 (Top drei, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Weitere Aufrufer sind einzelne Referenzen aus `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` und der Payments-Remittance-Coroutine.

---

## 6. Versteckte Aktivatoren und interne Links

### 6.1 `bugbash`-Link (found, beide Apps)

Zweck: versetzt ein Gerät in eine Bug-Bash-Session für ein Feature: wendet optional eine benannte AB-Prop-Variante an, zeichnet die Session auf und verknüpft spätere In-App-Bug-Reports mit einer Feature-ID. Meta-internes Tester-Feature.

| Punkt | Detail |
|------|--------|
| Manifest | `whatsapp://bugbash`-VIEW-Filter (Consumer und Business) |
| Parser-Gate (`X/Hsh` Consumer, `X/Eic` Business) | Pfadsegment `bugbash` verlangt einen Account auf dem Gerät (`hasMe`) UND AB-Prop 1777 (0x6f1); ergibt Code 0xea |
| AB-1777-Name | Katalogname `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, boolean, Default `false` (`inferred` für 2.27.2.2: gleicher Code, 2.26.35.8-Katalog); dieselbe Prop gated die Dev-Ansicht von `InAppBugReportingActivity` |
| Handler | verwirft den Link, wenn das Scheme `whatsapp` ist; sonst genau ein Pfadsegment `bugbash` nötig |
| Query-Parameter | `feature_id`, `feature_name` (beide Pflicht, nicht leer), `variants`, `min_versions`, `category` |
| `variants` | JSON-Array aus `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | JSON-Array aus `{platform, build_type, min_version}`; nur Einträge mit Plattform `android` und Build-Typ `beta` werden mit dem laufenden `2.27.2.2` verglichen |
| Session-Speicher | `X/JLQ`-SharedPreferences-Keys `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; Runnable-Tag `bugbash_variant_override` |
| Meta-interne URL | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (Dialog-Helper `X/JMp`) |
| UI | Dialoge "Start bug bash" / "Leave session"; der Text bei zu niedriger Version verlangt den neuesten Beta-, Alpha- oder Debug-Build |

Erreichbare Form: Der Manifest-Filter `whatsapp://bugbash` ist praktisch tot, weil der `whatsapp`-Scheme-Zweig Reason 4 `no_match` liefert und der Handler das Scheme `whatsapp` verwirft (found, 4.3). Die erreichbare Form ist ein Ein-Segment-Weblink auf `wa.me` oder `api.whatsapp.com`, da die 71 `pathPattern`-Einträge jeden kurzen Pfad treffen (inferred; nicht auf einem Gerät aufgelöst). Wo die Varianten-Map von `JLQ` im AB-Prop-Reader konsumiert wird, ist `unknown`; Nutzer von `JLQ` sind u. a. `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW`. Default-Zustand auf einem normalen Account: durch die Internal-Tester-Prop ausgeschaltet (`inferred`); Server-Override `unknown`.

### 6.2 `override-abprops`-Link (found; Wirkung `inferred` deaktiviert)

| Punkt | Detail |
|------|--------|
| Manifest | `whatsapp-consumer://override-abprops` (Consumer), `whatsapp-smb://override-abprops` (Business); VIEW + Redirect-Action; nicht unter `whatsapp://` |
| Parser | `X/Hsh` bildet den Host auf Reject-Reason 38 `abprop_override_not_allowed`, Code 0x9a (154) ab |
| Dispatch | Code 154 fällt in den Default-Zweig des 276-Einträge-Switch, wie etwa 111 andere Codes |
| Handler | keiner gefunden, der für diese Route eine `abprop`- oder `value`-Query liest |
| Lesart | Die AB-Override-Link-Art existiert als Reject-Stub; der Manifest-Filter ist ein Überbleibsel (`inferred`) |

### 6.3 Weitere intern anmutende Links

| Link | Beobachtung | Tier |
|------|-------------|------|
| `whatsapp://caravan` | Route 0x115, nur Consumer, eSIM/Caravan (namensbasiert) | found; Bedeutung inferred |
| `whatsapp-consumer://incognito` | Meta-AI-Inkognito-Chat-Einstellungen (`IncognitoChatSettingsActivity`, nicht exportiert) | found; Gate `unknown` |
| `whatsapp://hatch*` | Hatch-(KI-Agenten-)Onboarding, `hatch_disabled`-Reject | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; Gate `unknown` |
| `whatsapp://s/signup` | AB 25005 oder 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

Der Zustand gestaffelter Links pro Feature (aus / gegatet) ist in `WA_DEV_BETA_FEATURES.md` Abschnitt 2.3 tabelliert.

---

## 7. Exportierte Komponenten außer Links

`exp` = `android:exported="true"`. "Keine Permission" heißt: im Manifest keine deklariert; Aufrufer-Prüfungen im Code sind dort genannt, wo sie gefunden wurden. Anzahlen: 32 Aliase, 23 Activities, 18 Services, 18 Receiver, 12 Provider im Consumer-Manifest exportiert (found).

### 7.1 Meta-App-Bridges und Aufrufer-Prüfungen

| Komponente | Actions / Extras | Schutz | Tier |
|-----------|------------------|------------|------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | keine (expliziter Start) | exp, keine Permission; `X/JNg.A03(context, intent)`-Aufrufer-Prüfung, Log `Failed caller check` -> `setResult(0)`; bei Erfolg Upload der Logs (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + Alias `instrumentation.ui.InstrumentationAuthActivity` | Extras `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, keine Permission; Aufrufer-Prüfung; Log `rejected retired Silent QR linking mode` | found; Zweck (Smart-Glasses- / Meta-Companion-Linking) inferred |
| `instrumentation.product.api.InstrumentationService` | Action `com.whatsapp.instrumentation.REQUEST` | exp, keine Permission; Provider `InstrumentationProvider` nicht exportiert (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | Extras `qr_data`, `return_result_only`, `companion_platform_display` | exp, keine Permission; `getCallingPackage()`-Prüfung ("untrusted caller"); AB 38033 (0x9491), Name aus dem Log `enable_orbit_companion_link is off, linking nothing` | found (Name im Log); Code nicht im 2.26.35.8-Katalog |

Aufrufer-Allowlist-Klasse `X/JNg` (2.27.2.2): bettet die öffentliche Meta-Android-Code-Signing-CA-Kette und eine Paket-Allowlist ein, die `com.facebook.stella_debug` enthält. Die `<meta-data>`-Einträge im Manifest nutzen das `fbpermission`-Modell (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). Der `<queries>`-Block listet `com.facebook.stella_debug` und `com.meta.testing` (Meta-Test-Companions; Zweck inferred).

### 7.2 Provider ohne Manifest-Permission (Prüfungen im Code)

| Provider | Authority / Permission-String | Hinweise |
|----------|-------------------------------|-------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, Paginierungs-Contracts |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, Auth-Token-Minting; verweigert Companion- und nicht aktive Accounts |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | Family of Apps; URI-Pfade nicht enumeriert |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | liefert `FEATURE_DISABLED`, wenn aus |
| `PixelBestiesApiContentProvider` | Manifest-Permission `com.google.permission.besties.API` | Google-Pixel-Integration |
| `ExportMigrationContentProvider` | Manifest-Permission `com.apple.movetoios.ACCESS` | iOS-zu-Android-Transfer |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | Read-Permission `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | Migration |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | keine | Third-Party-Sticker-API; siehe `WA_STICKERS.md` |

Alles found (Research archive, 2.27.2.2). Das sind Inter-App-Schnittstellen, keine Debug-Features.

### 7.3 Services und Receiver

| Komponente | Action | Hinweise | Tier |
|-----------|--------|-------|------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, Garmin-Binding-Shim | - | Aufrufer über die Namen hinaus unbekannt | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | OTP-Autofill-Handshake; prüft "OTP intent has no caller info"; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | gleiche Handshake-Familie | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | Push-Kanal | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | Family-Phone-ID-Anfrage | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | Google-Account-Transfer | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | Lifecycle | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | geschützt durch `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | geschützt durch `android.permission.DUMP` | found |

Nicht exportierte Notification-Receiver (zum Beispiel `DeclineIntentReceiver` mit `com.whatsapp.calling.hangup_call`, `reject_call`; `AlarmBroadcastReceiver` mit `com.whatsapp.action.DAILY_CRON`) tragen keine Debug-Action (found). Dynamische `registerReceiver`-Aufrufe wurden nicht enumeriert.

### 7.4 Share-, Sticker-, Voice- und System-Hooks

| Komponente | Action | Hinweise |
|-----------|--------|-------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| `SetAsProfilePhoto`-Alias -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | Alias im Manifest deaktiviert, zur Laufzeit aktiviert (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `SENDTO` / `VIEW` auf `sms`, `smsto` | exp |

Von beiden Apps deklarierte Custom-Permissions (alle Signature-Level, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Zur Laufzeit aktivierte Komponenten und Debug-Oberfläche

### 8.1 Komponenten, die mit `enabled="false"` ausgeliefert und per `setComponentEnabledSetting` eingeschaltet werden

| Komponente | Enabler (2.27.2.2) | Gate | Tier |
|-----------|--------------------|------|------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, Log `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, Katalogname `ENABLE_ANDROID_AUTO_UI_UPGRADE`, Default `false`, Name inferred) plus Android-Auto-Installationsprüfung; Enabler auch in Business | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, Log `MetaAiEngagementBoostReconciler/setEnabled` | Config 45252 (0xb0c4) / 45268 (0xb0d4); Namen `unknown` | found |
| `metaai.FbQpImageDraftCapability` (Action `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, Log `MetaAiQpDraftCapabilityReconciler/reconcile` | Config 42608 (0xa670); Name `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+Alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; nur Indien | found |
| `migration.export.ui.ExportMigrationActivity` (Action `com.whatsapp.intent.action.migrate.ios.START`, Permission `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| `AppIcon01` .. `AppIcon14`-Launcher-Aliase | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | alternative Icons; Auswahl nicht nachverfolgt | found |

### 8.2 Im Manifest deklarierte Debug- und Dev-Activities

| Komponente | Exportiert | Hinweise |
|-----------|----------|-------|
| `backup.debugscreen.BackupDebugActivity` | nein | Eintrag "Backup Info" in `SettingsGoogleDrive` nur, wenn AB 35525 (0x8ac5) an ist und nicht unter Sapienz läuft |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | nein | Launcher-Klassen `X/CZa`, `X/Cch`, `X/CAm`; Gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | nein | Aufrufer `X/K3K`, `X/K1v`, `X/Hrn`; Gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | nein | Extras `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; AB 1777 gated die Dev-Ansicht; Pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | nein | Extras `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | nein | Int-Extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (Default 3) wählt den Startbildschirm des Cross-Platform-Importers |
| `debug.core.library.DebugToolsActivity` | Klasse fehlt | `setClassName` aus `HomeActivity` (Menü-ID `menuitem_debug_new` 0x7f0b2add, in `public.xml`, aber in keinem `res/menu`), `X/4yO`, `X/TZ9` und vier Registrierungs-/Consent-Klassen; die Activity ist gestrippt (inferred: Debug-Menü existiert nur in internen Builds); Geschwisternamen (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) fehlen ebenfalls |

Keine exportierte Komponente akzeptiert auf Manifest-Ebene ein `debug`- oder `test`-Extra (found für die gesuchten Strings). Die gefundenen Debug-benannten Extras sind das oben genannte Extra `OSMOSIS_DEBUG_INITIAL_SCREEN`, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 Verwendungen, Darstellungs-Override) und `com.whatsapp.action.FORCE_REPLACE` (FCM-Neuregistrierung in `RegistrationIntentService`).

### 8.3 Test-Harness-Hooks (found; zum Setzen braucht es adb oder Root)

| Property | Reader | Wirkung |
|----------|--------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (gecacht via `/system/bin/getprop`) | Meta-Sapienz-Detektor; blendet "Backup Info" aus |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | E2E-Modus; `AbstractAppShellDelegate.onCreate` loggt `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | Meta-CI-Metadaten für Logging und Config; Header `X-FB-E2E-Config` taucht in 3 Klassen auf |
| JVM-Property `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (Log `RegistrationE2ETestUtils`) | Age-Collection-Testpfad in `X/OhH`, `X/Ofy`, `X/O52` |
| `wa.e2e.injectSyntheticPcm` (Default true, wenn lesbar) | `JNIUtils.getE2eInjectSyntheticPcm()` | VoIP-Injektion synthetischer PCM-Daten; native Wirkung `unknown` |

Dieselben Strings existieren im Business-Build (in Smali gezählt).

### 8.4 `wajest://`-Jest-E2E-Links (found-Strings; im Release tot, inferred)

Strings: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` Item 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. Kein `wajest`-Scheme in beiden Manifesten, keine Klasse `JestE2EDeepLinkActivity` im Smali, und Menü-Item 0x66 wird in `onCreateOptionsMenu` nie hinzugefügt. Die Guard-Meldung sagt, die Links würden ignoriert, außer der Build ist Debug oder SMOKE; die Jest-Automatisierung ist also aus diesem Release herauskompiliert (`inferred`).

### 8.5 Weitere Manifest-Fakten

- `android:debuggable="false"` in beiden Manifesten, kein `testOnly`, `allowBackup="true"` (found).
- Kein `SECRET_CODE` / `android_secret_code`-Intent-Filter und keine `*#*#`-Dialer-Behandlung gefunden; `rg SECRET_CODE` trifft nur unverwandte ChatLock-Secret-Code-UI-Klassen (found für die gesuchten Strings, nicht für native Libs).

---

## 9. Querverweise

| Thema | Report |
|-------|--------|
| Sign-up-, OTP- und registrierungsgegatete Links, vollständige Manifest-Exportliste | `WA_ACCOUNT_LESS_SURFACE.md` |
| Gestaffelte und Dev/Beta-Link-Aktivatoren mit Default-Zustand | `WA_DEV_BETA_FEATURES.md` |
| Phoenix-`br_verify_card_deeplink`-Broadcast (paketbeschränkt) und Bloks-`OpenUniversalLink`-Actions | `WA_SERVER_DRIVEN_UI.md` |
| Code-Linking-Link und Nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, Incognito | `WA_META_AI.md` |
| Org-Einladungslink | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` und Sticker-Provider | `WA_STICKERS.md` |

---

## 10. Hinweise / Grenzen

Nur statische Analyse (apktool-Manifest und Smali der Consumer- und Business-2.27.2.2-Bäume, plus Research archive-Recherche aus 2.26.35.2, 2.26.35.8 und 2.26.49.6). Kein Link wurde auf einem Gerät aufgelöst und kein Traffic abgefangen; jede "erreichbar"-Aussage ist aus Filterform und Kontrollfluss `inferred`. Für diesen Report auf 2.27.2.2 neu geprüft (Manifest-Parse): Filterzahlen, Scheme/Host-Mengen, Alias- und Activity-Filter, Zahl exportierter Komponenten, Debuggable-Flag, Redirect-Actions, Vorhandensein der Bridge- und Orbit-Komponenten. Alles andere in den Abschnitten 4, 6, 7 und 8 stammt aus der Research archive-Smali-Recherche zu 2.27.2.2 und wurde nicht neu gelesen.

Unbekannt oder unverifiziert:

| # | Punkt |
|---|------|
| 1 | Das Research archive nennt 57 verschiedene `whatsapp://`-Hosts; der Manifest-Parse hier ergibt 56. Ursache der Abweichung um eins nicht bestimmt |
| 2 | Der Katalog pro Route (Abschnitt 5) ist 2.26.35.2; 174 direkte / 5 Parser-Routen wurden weder auf 2.27.2.2 noch auf Business neu ausgeführt, daher sind Hinzufügungen, Entfernungen und Gate-Änderungen unbekannt |
| 3 | Flag-Code und -Name, die den "DFA"-Resolver gaten |
| 4 | Handler und Gate für Codes jenseits 276 (hatch, caravan, vpc, incognito, subscriptions) |
| 5 | Gates für `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, `s`/`r`-Hosts über die Reject-Reason-Namen hinaus |
| 6 | Sender von `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (String ist keine Smali-Konstante) |
| 7 | Konsument der Bug-Bash-Varianten-Map im AB-Prop-Reader (`X/JLQ`-Nutzer nicht nachverfolgt) |
| 8 | Ob `https://wa.me/bugbash` wie beschrieben aufgelöst wird (inferred aus der `pathPattern`-Liste, nicht ausgeführt) |
| 9 | Bedeutung von `whatsapp-plus` in `X/Hsh` und ob `wa.me/qr/` im Parser noch existiert (kein `wa.me/qr`-String in `X/Hsh` gefunden; in 2.26.49.6 vorhanden) |
| 10 | AB-Prop-Namen für 38033, 45252, 45268, 42608 (nicht im 2.26.35.8-Katalog); 1777, 4560, 26387 sind aus einem älteren Build übernommene Namen |
| 11 | Launch-Gates für Dogfooder-Diagnostics, Managed-Account-Debug-Activities, zur Laufzeit aktivierte Widgets, UPI-Receiver, iOS-Export-Activity |
| 12 | URI-Pfade der Family-App-Provider und teilweise Methodennamen der Orbit-Provider nicht enumeriert |
| 13 | Dynamische `registerReceiver`-Komponenten nicht enumeriert; Dialer-Code-Behandlung in nativen Libs nicht durchsucht |
| 14 | Business-Handler nur per String-Vorkommen und Manifest-Diff geprüft, nicht pro Handler gelesen |
| 15 | Ob das `whatsapp://consent`-autoVerify-Attribut auf einem Custom-Scheme irgendeine Wirkung hat (inferred keine) |

Obfuszierte IDs in diesem Report (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) gelten nur für 2.27.2.2; ältere IDs sind mit ihrer Version markiert und müssen für jeden anderen Build per String neu aufgelöst werden.
