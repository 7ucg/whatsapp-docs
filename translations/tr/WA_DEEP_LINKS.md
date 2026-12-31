<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp Deep Link'ler ve Intent'ler — Tam RE Raporu
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Android'in (consumer ve Business) işlediği URL scheme'leri ve host'ları, `DeepLinkActivity` alias / parser / dispatcher yapısı, arkasındaki route aileleri, reject-reason gating'i, bug-bash ve AB-override link'leri ile export edilmiş bileşenlerin (Meta-app bridge'leri, provider'lar, receiver'lar, runtime'da etkinleştirilen bileşenler, test hook'ları) intent action'ları ve extra'ları

---

## 1. Genel bakış

WhatsApp Android, hemen hemen tüm harici link'leri export edilmemiş tek bir activity'den geçirir: `com.whatsapp.deeplink.ui.DeepLinkActivity`. Bu activity'ye yalnızca export edilmiş `activity-alias` girdileri üzerinden ulaşılır. `com.whatsapp.TextAndDirectChatDeepLink` alias'ı web host'larını (`wa.me`, `api.whatsapp.com`, `whatsapp.com` path'leri) ve `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet` özel scheme'lerini taşır. Bir parser (2.27.2.2'de `X/Hsh`) URI'yi tamsayı bir route koduna veya bir reject reason'a çevirir; bir dispatcher (`X/JRS`) hedef `Intent`'i oluşturur; `DeepLinkActivity` içindeki 276 kodluk eski bir packed-switch handler'ı çalıştırır, öncesinde daha yeni bir "DFA" resolver denenir.

Temel sayılar (2.27.2.2, manifest parse ile `found`, her iki uygulama):

| Olgu | Consumer | Business |
|------|----------|----------|
| Veri taşıyan intent filter'lar | 44 (toplam 149 filter, research archive) | 43 |
| `whatsapp://` host'ları | 56 farklı (research archive 57 saymış) | 54 |
| `whatsapp-consumer://` host'ları | 58 | - |
| `whatsapp-smb://` host'ları | 1 (`r`) | 61 |
| `whatsapp-sheet://` host'ları | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Redirect action | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Export edilmiş manifest bileşenleri | 103 (32 alias, 23 activity, 18 service, 18 receiver, 12 provider) | sayılmadı |

Evidence tier'lar research archive sözleşmesini izler: `found` = 2.27.2.2 manifest'inde veya smali'sinde birebir geçen değer, `inferred` = kontrol akışının okunması veya build'ler arası ad eşleşmesi, `unknown` = belirlenmedi. Burada hiçbir şey `tested` değildir; hiçbir link bir cihazda çözümlenmedi. Obfuscate edilmiş sınıf id'leri her build'de değişir ve okundukları sürümle etiketlenmiştir. Route-route katalog (bölüm 5) bir 2.26.35.2 taramasından gelir ve yeniden çalıştırılmadı.

İlgili raporlar: kayıt öncesi link davranışı (`whatsapp://s/signup`, OTP e-posta link'leri, `/dl?wsu=`, kayıt öncesi gate) `WA_ACCOUNT_LESS_SURFACE.md` bölüm 4'tedir; dev/beta aktivatörleri ve bug-bash özeti `WA_DEV_BETA_FEATURES.md` bölüm 2.3'tedir; grup daveti, arama ve etkinlik link'leri `WA_GROUPS_AND_COMMUNITIES.md` ve `WA_CALL_LINKS.md` içindedir. Bu rapor dispatch yapısını, host/scheme tablolarını ve export edilmiş bileşen yüzeyini tek yerde toplar ve o anlatımları tekrarlamaz.

---

## 2. Manifest giriş noktaları

### 2.1 Link işleyen bileşenler (2.27.2.2, consumer)

| Bileşen | Tür / hedef | Filter'lar (autoVerify işaretli) | Tier |
|---------|-------------|----------------------------------|------|
| `TextAndDirectChatDeepLink` | export edilmiş alias -> `DeepLinkActivity` | bkz. 2.2 | found |
| `OrgInviteLinkDeepLink` | export edilmiş alias -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | export edilmiş alias -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | bu manifest'te filter yok | found |
| `WhatsAppVpcEntryActivity` | export edilmiş, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | export edilmiş, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; `/oauth_account_linking_mobile/login_redirect` path'i ana alias'ta durur | found |
| `HomeActivity` | export edilmiş | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` ve `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | export edilmiş | `whatsapp://consent` (özel scheme üzerinde autoVerify özniteliği ayarlı; etkisi yok, inferred) | found |
| `Conversation` | export edilmiş | `sms:` / `smsto:` VIEW ve SENDTO; ayrıca action `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | export edilmiş | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` için `android.permission.CALL_PHONE` gerekir | found |
| `IdentityVerificationActivity` | export edilmiş, permission `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | export edilmiş ama `enabled=false` | `upi://pay`, `upi://mandate` | found |

`DeepLinkActivity`'nin kendi filter'ı yoktur; Android Auto, widget'lar ve share target'lar 7.4 ve 8.1'de ele alınır.

### 2.2 `TextAndDirectChatDeepLink` üzerindeki filter'lar

| Filter grubu | Scheme / host | Path'ler | Action'lar | Tier |
|--------------|---------------|----------|------------|------|
| Web sohbet link'leri | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` artı 71 `pathPattern` girdisi (`/.`, `/..`, `/...` ...), yani her kısa path eşleşir | VIEW | found |
| whatsapp.com path'leri | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http ve https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| In-house reklam bağlama | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Ana özel-scheme grubu | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | bu tek filter'da 43 host (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + redirect | found |
| Tek-host filter'lar | `whatsapp` | `caravan` (yalnızca VIEW), `chat-theme` (yalnızca VIEW), `bugbash` (yalnızca VIEW), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, path `/username` ile `profile` (son dördü redirect action ile) | solda | found |
| Consumer business grubu | `whatsapp-consumer` | 58 host, bkz. 3.2 | VIEW + redirect | found |

`wa.me` / `api.whatsapp.com` filter'ında `autoVerify="true"` vardır ve yalnızca https host'larını kapsar. Her özel-scheme filter'ında `autoVerify` yoktur; bu yüzden kullanıcı seçtiğinde herhangi bir uygulama `whatsapp://` URI'lerini üstlenebilir, çözümleme dolayısıyla münhasır değildir (Android semantiğinden inferred, tested değil).

---

## 3. Scheme'ler ve host'lar

### 3.1 `whatsapp://` (consumer, 56 host, found)

| Grup | Host'lar |
|------|----------|
| Sohbet / arama / mesajlaşma | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Ayarlar / hesap | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (path `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Bağlama / kimlik doğrulama | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Ticaret / ödemeler | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Özellik / aşamalı | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (consumer, 58 host) ve `whatsapp-smb://` (Business, 61 host)

İki liste de aynı, işletme odaklı kümedir; consumer WhatsApp bunu işletme link'lerini Business uygulamasına devretmek için kullanır (host adlarından ve redirect action'dan inferred; action'ın bir göndericisi bulunmadı). Consumer kümesi (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Business `whatsapp-smb://` host'ları aynı listedir, ek olarak `customer-manager`, `sso` ve `r` (found, 61). Yalnızca Business'a özgü giriş: `WebLoginResultHandlerActivity` tarafından işlenen `https://b.whatsapp.com/sso/callback` (research archive, yeniden okunmadı).

### 3.3 Diğer scheme'ler ve web host'ları

| URI | Bileşen | Notlar | Tier |
|-----|---------|--------|------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | parser üzerinden alias | route aileleri bölüm 5'te (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | parser kodu 193 | web kayıt devri | found; bkz. `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | ana alias | bu scheme'de kalan tek host (35.2'deki `whatsapp-sheet://smartglasses` girdisi 2.26.49.6'dan beri yok) | found |
| `whatsapp-plus` | yalnızca parser smali | `X/Hsh` içinde iki geçiş; manifest filter'ı yok | found (string), inferred (anlamı unknown) |
| `wajest://` | yok | yalnızca builder string'leri, iki manifest'te de scheme yok, bkz. 8.4 | found |

---

## 4. Dispatch yapısı

### 4.1 Pipeline

| Aşama | 2.27.2.2 id | 2.26.49.6 id | 2.26.35.2 id | Rol |
|-------|-------------|--------------|--------------|-----|
| Alias girişi | `TextAndDirectChatDeepLink` | aynı | aynı | export edilmiş, kararlı ad |
| Parser (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k satır; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI'den route koduna veya reject reason'a |
| Route tablosu / Intent builder | `X/JRS` (~27k satır, `A04`/`A05`/`A06` `Intent` döndürür, 80 `http://wa.me/` sabiti) | `X/Ll5` (81 sabit) | `X/FC7.A05` (154 doğrudan URL referansı) | koddan hedef `Intent`'e |
| Handler switch | `DeepLinkActivity` packed-switch, 276 girdi (kodlar 1..276) | - | - | kod başına handler'lar |
| Daha yeni resolver | "DFA" (`handleByGlobalUriResolver`), eski switch'ten önce denenir | - | - | flag kodu `unknown` |
| Doğrulama sorgusu | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | platform `ANDROID`, `release_channel` `BETA` gönderir |

Tüm id'ler build başına `found`'dur; hiçbiri kendi sürümü dışında geçerli değildir. Parser ve activity'nin yazdığı log string'leri (build'ler arasında kararlı): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. Bu `DEBUG/` satırları sıradan release loglamasıdır, debug arayüzü değildir (found).

### 4.2 Kodda görülen route kodları (2.27.2.2, found)

| Kod | Route | Gate / not |
|-----|-------|------------|
| 30 | `whatsapp://support` | bağlantı gerekir |
| 62 | `whatsapp://help/<segment>` | çevrimdışı dal `DeepLinkActivity/help/no-connectivity` loglar |
| 77 | `whatsapp://code-linking` | AB 4560, nonce, bkz. 4.4 |
| 154 (0x9a) | `override-abprops` host'u | default dala düşer (reddedilir), bkz. 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | yalnızca regex |
| 216 | `whatsapp://s/signup` | AB 25005 veya 25801 |
| 234 (0xea) | `bugbash` path segment'i | cihazda hesap ve AB 1777, bkz. 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, gate `unknown` |
| 257 (0x101), 266 (0x10a) | `hatch` ailesi | 276 girdilik tablonun ötesinde, pratikte tablo dışında işlenir (DFA yolu) |
| 277 (0x115) | `whatsapp://caravan` | gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | gate `unknown` |

0x101/0x10a/0x115/0x117 kodları 1..276 packed-switch'in dışına düşer; gerçekte nerede işlendikleri `unknown`'dır (research archive: DFA yolu veya başka bir dispatcher). Switch'teki yaklaşık 111 kod default dala (`pswitch_0` -> `goto_4`) eşlenir, yani eski switch'te handler'ı yoktur (found, sayı research archive'den).

### 4.3 Reject-reason tablosu

`DeepLinkActivity.A0Y(Integer)` 81 tamsayıyı analitik etiketlere eşler. Çoğu özellik kill-switch adıdır, dolayısıyla tablo bir gate listesine en yakın şeydir (found). Seçilmiş girdiler:

| Int | Etiket | Int | Etiket |
|-----|--------|-----|--------|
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

Diğer reject string'leri (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. Reject yolu, yayınlanmış build'de doğrulama sorgusuna `release_channel "BETA"` gönderir (found; sunucu tarafı kullanımı `unknown`).

### 4.4 Gate'li link türleri (aksi belirtilmedikçe found)

| Link | Gate | Ayrıntı |
|------|------|---------|
| `whatsapp://code-linking` (ve `whatsapp-consumer://`) | AB 4560 (0x11d0, katalog adı `ENABLE_CODE_LINKING_DEEP_LINK`, ad 2.26.35.8'den `inferred`, varsayılan `false`) | log `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; nonce pref'leri `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; pencere 300000 (birim ms, inferred); nonce yalnızca consumer `/altLinkingPrefillRequest` ile oluşturulur |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | reject reason 37 `hatch_disabled` | AI-agent onboarding'i; handler 276 tablosunun dışında |
| `whatsapp://chat-theme` | reason'lar 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | sohbet teması preset link'i |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | log `handleAi*Link: entry point disabled` | Meta AI giriş noktaları; bkz. `WA_META_AI.md` |
| `otpCode` içeren sohbet-aktarım link'i | log `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | yalnızca link ile hesap aktarımı reddedilir |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | bileşen `enabled=false`, runtime'da etkinleştirilir (bkz. 8.1) | Hindistan UPI |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | reason `smart_glasses_no_match` | bağlantı bottom-sheet'i |
| `whatsapp://caravan` | route 0x115, gate `unknown` | yalnızca consumer; `EsimDownloadReceiver` export edilmemiş |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | route 0x117, gate `unknown` | ebeveyn / family-center doğrulaması (ad tabanlı, inferred) |
| `whatsapp://consent` | `unknown` | export edilmiş `ConsentActivity` |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | org daveti; bkz. `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | in-house reklam bağlama |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` ve `r`, `WA_ACCOUNT_LESS_SURFACE.md`'deki kayıt ve e-posta OTP host'larıdır |

Kayıt öncesi davranış: her handler kayıt durumunu kendisi kontrol eder; `not_allowed_before_registration` yaygın reject'tir (bkz. `WA_ACCOUNT_LESS_SURFACE.md` bölüm 4.3).

---

## 5. Route aileleri (2.26.35.2 kataloğu)

Kaynak: `WhatsApp_2.26.35.2.apks` üzerinde bir URL taraması (12 dex dosyası, 190 URL kaydı: 174 doğrudan, 8 manifest filter'ı, 5 parser route'u, 3 resource literal'i). Sayımlar 2.27.2.2'de **yeniden çalıştırılmadı**; route kümesi güncel build için bir alt sınırdır ve burada bulunan bir path taşınmış, gate'i değişmiş veya kaldırılmış olabilir. 2.26.35.2'de 154 `http(s)://wa.me/...` string'i `X/FC7.A05` içindeydi; aynı path'lerin artık `X/JRS` içinde olması beklenir (oradaki 80 `http://wa.me/` sabitinden inferred, diff alınmadı). Route başına tam liste research archive `Etc/deep-links/info.md` içindedir.

| Aile (`https://wa.me/` ve `api.whatsapp.com/` altındaki path'ler) | Örnekler | Amaç (statik ad okuması) |
|-------------------------------------------------------------------|----------|--------------------------|
| Sohbet girişi | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | doğrudan sohbet, kendi kendine sohbet, grup oluşturma, işletme kısa link'i |
| Ayarlar | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | bir ayar ekranını açar; `?source=` ve `?page=` iletilir |
| Gizlilik | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | gizlilik ekranları |
| İzinler | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | izin istemleri |
| Profil | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | profil ve kullanıcı adı düzenleme |
| İşletme araçları | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | Business uygulaması yönetim ekranları |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (widget'tan ayrıca `?s=26`), `ais/<id>` | AI girişi ve AI konuşması giriş noktası |
| Arama farkındalığı | `calling/awareness/{calls-tab,group-call}` | özellik hatırlatmaları |
| Chat PSA öğreticileri | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | sohbet içi özellik demoları |
| Topluluk / durum / çeşitli | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | çeşitli |
| Akıllı gözlükler | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | bağlantı sheet'i; `parser route candidate`, orta güven |

`foa_native_playground`, ada göre bir Meta family-of-apps test yüzeyidir (inferred); route'un release'te erişilebilir olup olmadığı `unknown`'dır. İki 2.26.35.2 sonucu yalnızca manifest olgusu olarak kalır: DEX içinde `smartglasses` içeren kesin bir `wa.me`/`api.whatsapp.com` URL'si bulunmadı; `smartglasses` filter girdileri yalnızca özel scheme'dir.

2.26.35.2'de çağıran başına doğrudan URL referansları (ilk üç, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Diğer çağıranlar `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` ve ödemeler remittance coroutine'inden tekil referanslardır.

---

## 6. Gizli aktivatörler ve dahili link'ler

### 6.1 `bugbash` link'i (found, her iki uygulama)

Amaç: cihazı tek bir özellik için bir bug-bash oturumuna sokar: isteğe bağlı olarak adlandırılmış bir AB-prop varyantı uygular, oturumu kaydeder ve sonraki uygulama içi hata raporlarını bir feature id'ye bağlar. Meta-dahili tester özelliği.

| Öğe | Ayrıntı |
|-----|---------|
| Manifest | `whatsapp://bugbash` VIEW filter'ı (consumer ve Business) |
| Parser gate'i (`X/Hsh` consumer, `X/Eic` Business) | `bugbash` path-segment'i cihazda bir hesap (`hasMe`) VE AB prop 1777 (0x6f1) gerektirir; kod 0xea üretir |
| AB 1777 adı | katalog adı `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, boolean, varsayılan `false` (2.27.2.2 için `inferred`: aynı kod, 2.26.35.8 kataloğu); aynı prop `InAppBugReportingActivity` dev görünümünü de gate'ler |
| Handler | scheme `whatsapp` ise link'i düşürür; aksi halde tam olarak bir `bugbash` path segment'i gerekir |
| Sorgu parametreleri | `feature_id`, `feature_name` (ikisi de zorunlu, boş olmayan), `variants`, `min_versions`, `category` |
| `variants` | `{label, abprops:[{abprop_key, abprop_value}]}` JSON dizisi -> `BugBashVariant` |
| `min_versions` | `{platform, build_type, min_version}` JSON dizisi; yalnızca platform `android` ve build type `beta` olan girdiler çalışan `2.27.2.2` ile karşılaştırılır |
| Oturum depolama | `X/JLQ` SharedPreferences anahtarları `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; runnable etiketi `bugbash_variant_override` |
| Meta-dahili URL | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (dialog yardımcısı `X/JMp`) |
| Arayüz | "Start bug bash" / "Leave session" dialog'ları; sürüm-çok-düşük metni en son beta, alpha veya debug build'i ister |

Erişilebilir biçim: `whatsapp://bugbash` manifest filter'ı fiilen ölüdür, çünkü `whatsapp` scheme dalı reason 4 `no_match` döndürür ve handler `whatsapp` scheme'ini düşürür (found, 4.3). Erişilebilir biçim, `wa.me` veya `api.whatsapp.com` üzerinde tek segment'li bir web link'idir, çünkü 71 `pathPattern` girdisi her kısa path'i eşler (inferred; bir cihazda çözümlenmedi). `JLQ`'nun varyant haritasının AB-prop okuyucusu tarafından nerede tüketildiği `unknown`'dır; `JLQ` kullanıcıları arasında `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW` vardır. Normal bir hesapta varsayılan durum: dahili-tester prop'u tarafından kapalı gate'lenmiştir (`inferred`); sunucu override'ı `unknown`.

### 6.2 `override-abprops` link'i (found; etkisi `inferred` devre dışı)

| Öğe | Ayrıntı |
|-----|---------|
| Manifest | `whatsapp-consumer://override-abprops` (consumer), `whatsapp-smb://override-abprops` (Business); VIEW + redirect action; `whatsapp://` altında değil |
| Parser | `X/Hsh` host'u reject reason 38 `abprop_override_not_allowed`, kod 0x9a (154) ile eşler |
| Dispatch | kod 154, 276 girdilik switch'in default dalına düşer, yaklaşık 111 diğer kodla aynı |
| Handler | bu route için bir `abprop` veya `value` sorgusunu okuyan hiçbir şey bulunmadı |
| Yorum | AB-override link türü bir reject stub'ı olarak vardır; manifest filter'ı artıktır (`inferred`) |

### 6.3 Diğer dahili eğilimli link'ler

| Link | Gözlem | Tier |
|------|--------|------|
| `whatsapp://caravan` | route 0x115, yalnızca consumer, eSIM/caravan (ad tabanlı) | found; anlamı inferred |
| `whatsapp-consumer://incognito` | Meta AI gizli sohbet ayarları (`IncognitoChatSettingsActivity`, export edilmemiş) | found; gate `unknown` |
| `whatsapp://hatch*` | Hatch (AI agent'ları) onboarding'i, `hatch_disabled` reject'i | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; gate `unknown` |
| `whatsapp://s/signup` | AB 25005 veya 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

Özellik başına aşamalı link durumu (kapalı / gate'li) `WA_DEV_BETA_FEATURES.md` bölüm 2.3'te tablolanmıştır.

---

## 7. Link olmayan export edilmiş bileşenler

`exp` = `android:exported="true"`. "No permission", manifest'te hiçbir permission bildirilmediği anlamına gelir; kod düzeyindeki çağıran kontrolleri bulunduğu yerlerde adıyla verilir. Sayımlar: consumer manifest'inde 32 alias, 23 activity, 18 service, 18 receiver, 12 provider export edilmiş (found).

### 7.1 Meta-app bridge'leri ve çağıran kontrolleri

| Bileşen | Action'lar / extra'lar | Koruma | Tier |
|---------|------------------------|--------|------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | yok (açık başlatma) | exp, permission yok; `X/JNg.A03(context, intent)` çağıran kontrolü, log `Failed caller check` -> `setResult(0)`; başarıda logları yükler (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | extra'lar `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, permission yok; çağıran kontrolü; log `rejected retired Silent QR linking mode` | found; amaç (akıllı gözlük / Meta companion bağlama) inferred |
| `instrumentation.product.api.InstrumentationService` | action `com.whatsapp.instrumentation.REQUEST` | exp, permission yok; provider `InstrumentationProvider` export edilmemiş (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | extra'lar `qr_data`, `return_result_only`, `companion_platform_display` | exp, permission yok; `getCallingPackage()` kontrolü ("untrusted caller"); AB 38033 (0x9491), ad `enable_orbit_companion_link is off, linking nothing` logundan | found (ad logda); kod 2.26.35.8 kataloğunda yok |

Çağıran allowlist sınıfı `X/JNg` (2.27.2.2): herkese açık Meta Android code-signing CA zincirini ve `com.facebook.stella_debug` içeren bir paket allowlist'ini gömer. Manifest `<meta-data>` girdileri `fbpermission` modelini kullanır (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). `<queries>` bloğu `com.facebook.stella_debug` ve `com.meta.testing` paketlerini listeler (Meta test companion'ları; amaç inferred).

### 7.2 Manifest permission'ı olmayan provider'lar (kod düzeyinde kontroller)

| Provider | Authority / permission string'i | Notlar |
|----------|---------------------------------|--------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, sayfalama sözleşmeleri |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, auth-token üretimi; companion ve aktif olmayan hesapları reddeder |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | family-of-apps; URI path'leri sayılmadı |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | kapalıyken `FEATURE_DISABLED` döndürür |
| `PixelBestiesApiContentProvider` | manifest permission'ı `com.google.permission.besties.API` | Google Pixel entegrasyonu |
| `ExportMigrationContentProvider` | manifest permission'ı `com.apple.movetoios.ACCESS` | iOS'tan Android'e aktarım |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | okuma permission'ı `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | migration |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | yok | üçüncü taraf sticker API'si; bkz. `WA_STICKERS.md` |

Hepsi found (research archive, 2.27.2.2). Bunlar uygulamalar arası arayüzlerdir, debug özellikleri değildir.

### 7.3 Service'ler ve receiver'lar

| Bileşen | Action | Notlar | Tier |
|---------|--------|--------|------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, Garmin binding shim | - | adların ötesinde çağıranlar bilinmiyor | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | OTP otomatik doldurma el sıkışması; "OTP intent has no caller info" kontrol eder; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | aynı el sıkışma ailesi | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | push kanalı | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | family phone-id isteği | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | Google hesap aktarımı | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | yaşam döngüsü | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | `android.permission.DUMP` ile korunur | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | `android.permission.DUMP` ile korunur | found |

Export edilmemiş bildirim receiver'ları (örneğin `com.whatsapp.calling.hangup_call`, `reject_call` ile `DeclineIntentReceiver`; `com.whatsapp.action.DAILY_CRON` ile `AlarmBroadcastReceiver`) debug action'ı taşımaz (found). Dinamik `registerReceiver` çağrıları sayılmadı.

### 7.4 Paylaşım, sticker, ses ve sistem hook'ları

| Bileşen | Action | Notlar |
|---------|--------|--------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| `SetAsProfilePhoto` alias -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | alias manifest'te devre dışı, runtime'da etkinleştirilir (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `sms`, `smsto` üzerinde `SENDTO` / `VIEW` | exp |

Her iki uygulamanın bildirdiği özel permission'lar (hepsi signature seviyesi, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Runtime'da etkinleştirilen bileşenler ve debug yüzeyi

### 8.1 `enabled="false"` ile gelen, `setComponentEnabledSetting` ile açılan bileşenler

| Bileşen | Etkinleştirici (2.27.2.2) | Gate | Tier |
|---------|---------------------------|------|------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, log `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, katalog adı `ENABLE_ANDROID_AUTO_UI_UPGRADE`, varsayılan `false`, ad inferred) artı Android Auto kurulum kontrolü; etkinleştirici Business'ta da var | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, log `MetaAiEngagementBoostReconciler/setEnabled` | config 45252 (0xb0c4) / 45268 (0xb0d4); adlar `unknown` | found |
| `metaai.FbQpImageDraftCapability` (action `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, log `MetaAiQpDraftCapabilityReconciler/reconcile` | config 42608 (0xa670); ad `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; yalnızca Hindistan | found |
| `migration.export.ui.ExportMigrationActivity` (action `com.whatsapp.intent.action.migrate.ios.START`, permission `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| `AppIcon01` .. `AppIcon14` launcher alias'ları | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | alternatif ikonlar; seçim izlenmedi | found |

### 8.2 Manifest'te bildirilen debug ve dev activity'leri

| Bileşen | Export | Notlar |
|---------|--------|--------|
| `backup.debugscreen.BackupDebugActivity` | hayır | `SettingsGoogleDrive` içindeki "Backup Info" öğesi yalnızca AB 35525 (0x8ac5) açıkken ve Sapienz altında çalışmıyorken görünür |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | hayır | başlatıcı sınıflar `X/CZa`, `X/Cch`, `X/CAm`; gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | hayır | çağıranlar `X/K3K`, `X/K1v`, `X/Hrn`; gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | hayır | extra'lar `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; AB 1777 dev görünümünü gate'ler; pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | hayır | extra'lar `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | hayır | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (varsayılan 3) platformlar arası importer'ın başlangıç ekranını seçer |
| `debug.core.library.DebugToolsActivity` | sınıf yok | `HomeActivity`'den `setClassName` (menü id `menuitem_debug_new` 0x7f0b2add, `public.xml`'de var ama hiçbir `res/menu`'de yok), `X/4yO`, `X/TZ9` ve dört kayıt/consent sınıfı; activity çıkarılmış (inferred: debug menüsü yalnızca dahili build'lerde var); kardeş adlar (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) de yok |

Manifest düzeyinde hiçbir export edilmiş bileşen `debug` veya `test` extra'sı kabul etmez (aranan string'ler için found). Bulunan debug adlı extra'lar yukarıdaki `OSMOSIS_DEBUG_INITIAL_SCREEN` extra'sı, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 kullanım, görünüm override'ı) ve `com.whatsapp.action.FORCE_REPLACE` (`RegistrationIntentService` içinde FCM yeniden kaydı) olanlardır.

### 8.3 Test-harness hook'ları (found; ayarlamak için adb veya root gerekir)

| Property | Okuyucu | Etki |
|----------|---------|------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (`/system/bin/getprop` ile önbelleğe alınır) | Meta Sapienz algılayıcısı; "Backup Info"yu gizler |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | E2E modu; `AbstractAppShellDelegate.onCreate` şunu loglar: `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | loglama ve config için Meta CI metadata'sı; `X-FB-E2E-Config` header'ı 3 sınıfta geçer |
| JVM property `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (log `RegistrationE2ETestUtils`) | `X/OhH`, `X/Ofy`, `X/O52` içindeki yaş-toplama test yolu |
| `wa.e2e.injectSyntheticPcm` (okunabiliyorsa varsayılan true) | `JNIUtils.getE2eInjectSyntheticPcm()` | VoIP sentetik PCM enjeksiyonu; native etkisi `unknown` |

Aynı string'ler Business build'inde de vardır (smali'de sayıldı).

### 8.4 `wajest://` Jest E2E link'leri (found string'ler; release'te ölü, inferred)

String'ler: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` öğe 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. İki manifest'te de `wajest` scheme'i yok, smali'de `JestE2EDeepLinkActivity` sınıfı yok ve menü öğesi 0x66 `onCreateOptionsMenu` içinde hiç eklenmiyor. Guard mesajı, build debug veya SMOKE değilse link'lerin yok sayıldığını söyler; yani Jest otomasyonu bu release'ten derleme dışı bırakılmıştır (`inferred`).

### 8.5 Diğer manifest olguları

- Her iki manifest'te `android:debuggable="false"`, `testOnly` yok, `allowBackup="true"` (found).
- `SECRET_CODE` / `android_secret_code` intent filter'ı ve `*#*#` dialer işlemesi bulunmadı; `rg SECRET_CODE` yalnızca ilgisiz ChatLock secret-code arayüz sınıflarına isabet eder (aranan string'ler için found, native lib'ler için değil).

---

## 9. Çapraz bağlantılar

| Konu | Rapor |
|------|-------|
| Kayıt, OTP ve kayıt-gate'li link'ler, tam manifest export listesi | `WA_ACCOUNT_LESS_SURFACE.md` |
| Varsayılan durumlarıyla aşamalı ve dev/beta link aktivatörleri | `WA_DEV_BETA_FEATURES.md` |
| Phoenix `br_verify_card_deeplink` broadcast'i (paketle kısıtlı) ve Bloks `OpenUniversalLink` action'ları | `WA_SERVER_DRIVEN_UI.md` |
| Code-linking link'i ve nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, incognito | `WA_META_AI.md` |
| Org davet link'i | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` ve sticker provider'ları | `WA_STICKERS.md` |

---

## 10. Notlar / sınırlar

Yalnızca statik analiz (consumer ve Business 2.27.2.2 ağaçlarının apktool manifest'i ve smali'si, ayrıca 2.26.35.2, 2.26.35.8 ve 2.26.49.6'dan research archive araştırması). Hiçbir link bir cihazda çözümlenmedi ve hiçbir trafik yakalanmadı; her "erişilebilir" ifadesi filter şeklinden ve kontrol akışından `inferred`'dır. Bu rapor için 2.27.2.2'de yeniden kontrol edilenler (manifest parse): filter sayıları, scheme/host kümeleri, alias ve activity filter'ları, export edilmiş bileşen sayıları, debuggable bayrağı, redirect action'ları, bridge ve Orbit bileşenlerinin varlığı. Bölüm 4, 6, 7 ve 8'deki diğer her şey research archive 2.27.2.2 smali araştırmasından alınmıştır ve yeniden okunmamıştır.

Bilinmeyen veya doğrulanmamış olanlar:

| # | Öğe |
|---|-----|
| 1 | Research archive 57 farklı `whatsapp://` host'u diyor; buradaki manifest parse 56 veriyor. Bir farkın nedeni belirlenmedi |
| 2 | Route başına katalog (bölüm 5) 2.26.35.2'dir; 174 doğrudan / 5 parser route'u 2.27.2.2'de veya Business'ta yeniden çalıştırılmadı, dolayısıyla eklemeler, kaldırmalar ve gate değişiklikleri bilinmiyor |
| 3 | "DFA" resolver'ı gate'leyen flag kodu ve adı |
| 4 | 276'nın ötesindeki kodların (hatch, caravan, vpc, incognito, subscriptions) handler'ı ve gate'i |
| 5 | `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, `s`/`r` host'ları için reject-reason adlarının ötesindeki gate'ler |
| 6 | `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` göndericisi (string bir smali sabiti değil) |
| 7 | Bug-bash varyant haritasının AB-prop okuyucusundaki tüketicisi (`X/JLQ` kullanıcıları izlenmedi) |
| 8 | `https://wa.me/bugbash` link'inin anlatıldığı gibi çözümlenip çözümlenmediği (`pathPattern` listesinden inferred, çalıştırılmadı) |
| 9 | `X/Hsh` içindeki `whatsapp-plus`'ın anlamı ve `wa.me/qr/`'nin parser'da hâlâ var olup olmadığı (`X/Hsh` içinde `wa.me/qr` string'i bulunmadı; 2.26.49.6'da vardı) |
| 10 | 38033, 45252, 45268, 42608 için AB-prop adları (2.26.35.8 kataloğunda yok); 1777, 4560, 26387 eski bir build'den taşınan adlardır |
| 11 | Dogfooder diagnostics, managed-account debug activity'leri, runtime'da etkinleştirilen widget'lar, UPI receiver, iOS export activity'si için başlatma gate'leri |
| 12 | Family-app provider URI path'leri ve kısmi Orbit provider metot adları sayılmadı |
| 13 | Dinamik `registerReceiver` bileşenleri sayılmadı; native lib'lerde dialer-kodu işlemesi aranmadı |
| 14 | Business handler'ları yalnızca string varlığı ve manifest diff'iyle kontrol edildi, handler başına okunmadı |
| 15 | `whatsapp://consent` autoVerify özniteliğinin özel bir scheme üzerinde herhangi bir etkisi olup olmadığı (etkisi yok, inferred) |

Bu raporda obfuscate edilmiş id'ler (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) yalnızca 2.27.2.2 için geçerlidir; eski id'ler sürümleriyle etiketlenmiştir ve başka bir build için string üzerinden yeniden çözülmelidir.
