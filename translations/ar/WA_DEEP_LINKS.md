<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp الروابط العميقة والـ Intents — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** مخططات URL والمضيفات التي يعالجها WhatsApp Android (المستهلك وBusiness)، وبنية alias / المحلِّل (parser) / المُوزِّع (dispatcher) الخاصة بـ `DeepLinkActivity`، وعائلات المسارات خلفها، وحجب أسباب الرفض، وروابط bug-bash وتجاوز AB، وإجراءات الـ intent وإضافاتها (extras) في المكونات المُصدَّرة (جسور تطبيقات Meta، وproviders، وreceivers، والمكونات المُفعَّلة وقت التشغيل، وخطافات الاختبار)

---

## 1. نظرة عامة

يمرّر WhatsApp Android كل الروابط الخارجية تقريبًا عبر activity واحد غير مُصدَّر هو `com.whatsapp.deeplink.ui.DeepLinkActivity`، ولا يُوصَل إليه إلا عبر مدخلات `activity-alias` المُصدَّرة. يحمل الـ alias `com.whatsapp.TextAndDirectChatDeepLink` مضيفات الويب (`wa.me` و`api.whatsapp.com` ومسارات `whatsapp.com`) والمخططات المخصصة `whatsapp` و`whatsapp-consumer` و`whatsapp-smb` و`whatsapp-sheet`. يحوّل المحلِّل (`X/Hsh` في 2.27.2.2) الـ URI إلى رمز مسار عددي أو سبب رفض؛ ويبني المُوزِّع (`X/JRS`) الـ `Intent` الهدف؛ ويشغّل packed-switch قديم من 276 رمزًا في `DeepLinkActivity` المعالج، مع محاولة مُحلِّل "DFA" أحدث أولًا.

أرقام رئيسية (2.27.2.2، **found** بتحليل manifest، في التطبيقين):

| الحقيقة | المستهلك | Business |
|------|----------|----------|
| فلاتر intent الحاملة للبيانات | 44 (149 فلترًا إجمالًا، research archive) | 43 |
| مضيفات `whatsapp://` | 56 متميزًا (عدّ research archive 57) | 54 |
| مضيفات `whatsapp-consumer://` | 58 | - |
| مضيفات `whatsapp-smb://` | 1 (`r`) | 61 |
| مضيفات `whatsapp-sheet://` | 1 (`bizsearch`) | 1 (`bizsearch`) |
| إجراء إعادة التوجيه | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| مكونات manifest المُصدَّرة | 103 (32 alias، 23 activity، 18 service، 18 receiver، 12 provider) | غير معدودة |

تتبع مستويات الأدلة عقد research archive: `found` = حرفي في manifest أو smali الإصدار 2.27.2.2، و`inferred` = قراءة لتدفق التحكم أو مطابقة أسماء بين إصدارات، و`unknown` = لم يُحدَّد. لا شيء هنا `tested`؛ لم يُحَلّ أي رابط على جهاز. تتغير معرّفات الأصناف المشوَّشة في كل إصدار وتوسَم بالإصدار الذي قُرئت فيه. كتالوج المسارات مساراً مساراً (القسم 5) مأخوذ من مسح 2.26.35.2 ولم يُعَد تشغيله.

تقارير ذات صلة: سلوك الروابط قبل التسجيل (`whatsapp://s/signup` وروابط OTP عبر البريد و`/dl?wsu=` وبوابة ما قبل التسجيل) في `WA_ACCOUNT_LESS_SURFACE.md` القسم 4؛ ومفعِّلات dev/beta وملخص bug-bash في `WA_DEV_BETA_FEATURES.md` القسم 2.3؛ وروابط دعوة المجموعات والمكالمات والأحداث في `WA_GROUPS_AND_COMMUNITIES.md` و`WA_CALL_LINKS.md`. يغطي هذا التقرير بنية التوزيع وجداول المضيفات/المخططات وسطح المكونات المُصدَّرة في مكان واحد، ولا يكرر تلك الشروح.

---

## 2. نقاط دخول Manifest

### 2.1 مكونات معالجة الروابط (2.27.2.2، المستهلك)

| المكوّن | النوع / الهدف | الفلاتر (مع تعليم autoVerify) | المستوى |
|-----------|---------------|-----------------------------|------|
| `TextAndDirectChatDeepLink` | alias مُصدَّر -> `DeepLinkActivity` | انظر 2.2 | found |
| `OrgInviteLinkDeepLink` | alias مُصدَّر -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify)، `whatsapp://org` | found |
| `VerifyOtpDeepLink` | alias مُصدَّر -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`، `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`، `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | لا فلتر في هذا manifest | found |
| `WhatsAppVpcEntryActivity` | مُصدَّر، `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify)؛ meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | مُصدَّر، `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`، `whatsapp://third_party_oauth`؛ المسار `/oauth_account_linking_mobile/login_redirect` موجود على الـ alias الرئيسي | found |
| `HomeActivity` | مُصدَّر | `whatsapp://chat`، `whatsapp://call`، `http(s)://call.whatsapp.com` (autoVerify)، NFC `NDEF_DISCOVERED` من النوع `application/com.whatsapp.chat` و`.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify)، `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | مُصدَّر | `whatsapp://consent` (سمة autoVerify مضبوطة على مخطط مخصص؛ لا أثر لها، inferred) | found |
| `Conversation` | مُصدَّر | `sms:` / `smsto:` من نوع VIEW وSENDTO؛ وكذلك الإجراء `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`، `CallContactLandingActivity` | مُصدَّر | `content://com.android.contacts` بنوع MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile` و`.voip.call` و`.video.call`؛ يتطلب `CallContactLandingActivity` الإذن `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | مُصدَّر، الإذن `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | مُصدَّر لكن `enabled=false` | `upi://pay`، `upi://mandate` | found |

لا فلاتر خاصة بـ `DeepLinkActivity`؛ تُغطّى Android Auto والـ widgets وأهداف المشاركة في 7.4 و8.1.

### 2.2 الفلاتر على `TextAndDirectChatDeepLink`

| مجموعة الفلاتر | المخطط / المضيف | المسارات | الإجراءات | المستوى |
|--------------|---------------|-------|---------|------|
| روابط محادثة الويب | `http(s)://wa.me`، `api.whatsapp.com` (autoVerify) | `/` بالإضافة إلى 71 إدخال `pathPattern` (`/.` و`/..` و`/...` ...)، فأي مسار قصير يطابق | VIEW | found |
| مسارات whatsapp.com | `https://whatsapp.com`، `www.whatsapp.com` (autoVerify) | `/aimediainput`، `/aivoice`، `/channel`، `/channel_status`، `/updates`؛ `/download`، `/download/`؛ `/privacy/disclosure`؛ `/dl` (http وhttps)؛ `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| ربط الإعلانات الداخلية | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`، `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| مجموعة المخططات المخصصة الرئيسية | `whatsapp`، `whatsapp-sheet`، `whatsapp-smb` | 43 مضيفًا في هذا الفلتر الواحد (`archive_settings` و`bizsearch` و`calendar-auth` و`call-phone-number` و`calling` و`calluser` ...) | VIEW + redirect | found |
| فلاتر المضيف الواحد | `whatsapp` | `caravan` (VIEW فقط)، `chat-theme` (VIEW فقط)، `bugbash` (VIEW فقط)، `subscriptions`، `vpc`، `hatch` + `hatch-start-onboarding`، `profile` مع المسار `/username` (الأربعة الأخيرة مع إجراء redirect) | انظر اليسار | found |
| مجموعة أعمال المستهلك | `whatsapp-consumer` | 58 مضيفًا، انظر 3.2 | VIEW + redirect | found |

فلتر `wa.me` / `api.whatsapp.com` يحمل `autoVerify="true"` ويغطي مضيفات https فقط. كل فلاتر المخططات المخصصة تفتقر إلى `autoVerify`، ولذا يستطيع أي تطبيق المطالبة بـ URIs من نوع `whatsapp://` حين يختاره المستخدم؛ فالحل إذن غير حصري (inferred من دلالات Android، لم يُختبر).

---

## 3. المخططات والمضيفات

### 3.1 `whatsapp://` (المستهلك، 56 مضيفًا، found)

| المجموعة | المضيفات |
|-------|-------|
| محادثة / مكالمة / مراسلة | `chat`، `call`، `calling`، `calluser`، `call-phone-number`، `send`، `message`، `ph`، `directory`، `media-picker`، `status`، `updates`، `channel`، `channel_status`، `event` |
| الإعدادات / الحساب | `settings`، `privacy`، `archive_settings`، `disappearing_messages`، `favorites`، `new-list`، `set-about`، `profile` (المسار `/username`)، `tos`، `help`، `support`، `family`، `guia` |
| الربط / المصادقة | `code-linking`، `third_party_oauth`، `qr`، `r`، `s`، `consent`، `vpc`، `man-link`، `calendar-auth` |
| التجارة / المدفوعات | `catalog`، `category`، `collection`، `product`، `pay`، `upi`، `meta_verified`، `subscriptions`، `stickerpack` |
| ميزات / مرحلية | `smartglasses`، `caravan`، `hatch`، `hatch-link`، `hatch-start-onboarding`، `chat-theme`، `org`، `wamo`، `suspicious-link`، `bugbash` |

### 3.2 `whatsapp-consumer://` (المستهلك، 58 مضيفًا) و`whatsapp-smb://` (Business، 61 مضيفًا)

القائمتان هما المجموعة نفسها الموجَّهة للأعمال؛ يستخدمها WhatsApp للمستهلك لتسليم روابط الأعمال إلى تطبيق Business (inferred من أسماء المضيفات وإجراء إعادة التوجيه؛ لم يُعثر على مُرسِل للإجراء). مجموعة المستهلك (found): `ad-details`، `advertise`، `automatic-events`، `billing-hub`، `biz-add-product`، `biz-ai-hub`، `biz-broadcast-home`، `biz-catalog-settings`، `biz-edit-catalog`، `biz-edit-description`، `biz-edit-profile`، `biz-hours`، `biz-link-facebook`، `biz-link-instagram`، `biz-linked-accounts`، `biz-location`، `biz-price-tier`، `biz-profile-completeness`، `biz-username`، `biz-website`، `biztab`، `biztools`، `business-broadcast`، `calendar-auth`، `call-phone-number`، `calluser`، `channel`، `clabe`، `code-linking`، `ctwa-messaging-guide`، `daily-ads-summary`، `event-link`، `fpm`، `hatch`، `hatch-link`، `hatch-start-onboarding`، `help`، `incognito`، `lists`، `man-link`، `manage-ads`، `marketingmessages`، `meta_verified`، `override-abprops`، `pay`، `ph`، `pix`، `premium`، `scale-good-campaign`، `send`، `settings`، `smartglasses`، `subscriptions`، `support`، `upi`، `upi-qr-code`، `upr-payments-home`، `username`.

مضيفات Business `whatsapp-smb://` هي القائمة نفسها مع `customer-manager` و`sso` و`r` (found، 61). مدخل خاص بـ Business فقط: `https://b.whatsapp.com/sso/callback` يعالجه `WebLoginResultHandlerActivity` (research archive، لم يُعَد قراءته).

### 3.3 مخططات ومضيفات ويب أخرى

| URI | المكوّن | ملاحظات | المستوى |
|-----|-----------|-------|------|
| `https://wa.me/<phone>`، `/send?phone=&text=`، `/message/<token>`، `/ais/<id>`، `/qr/<token>`، `/stickerpack/<id>` | alias عبر المحلِّل | عائلات المسارات في القسم 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | رمز المحلِّل 193 | تسليم تسجيل الويب | found؛ انظر `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | الـ alias الرئيسي | المضيف الوحيد المتبقي على هذا المخطط (مدخل 35.2 `whatsapp-sheet://smartglasses` اختفى منذ 2.26.49.6) | found |
| `whatsapp-plus` | smali المحلِّل فقط | ظهوران في `X/Hsh`؛ لا فلتر في manifest | found (السلسلة)، inferred (المعنى غير معروف) |
| `wajest://` | لا شيء | سلاسل بانٍ (builder) فقط، لا مخطط في أي من manifest، انظر 8.4 | found |

---

## 4. بنية التوزيع

### 4.1 خط المعالجة

| المرحلة | معرّف 2.27.2.2 | معرّف 2.26.49.6 | معرّف 2.26.35.2 | الدور |
|-------|-------------|--------------|--------------|------|
| مدخل alias | `TextAndDirectChatDeepLink` | نفسه | نفسه | مُصدَّر، اسم ثابت |
| المحلِّل (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10، ~13k سطر؛ Business `X/Eic`) | `X/Jug` | `X/1mM` | URI إلى رمز مسار أو سبب رفض |
| جدول المسارات / باني Intent | `X/JRS` (~27k سطر، `A04`/`A05`/`A06` تُرجع `Intent`، 80 ثابتًا `http://wa.me/`) | `X/Ll5` (81 ثابتًا) | `X/FC7.A05` (154 إشارة URL مباشرة) | رمز إلى `Intent` الهدف |
| مفتاح المعالجات | packed-switch في `DeepLinkActivity`، 276 مدخلًا (الرموز 1..276) | - | - | معالجات لكل رمز |
| مُحلِّل أحدث | "DFA" (`handleByGlobalUriResolver`) يُجرَّب قبل المفتاح القديم | - | - | رمز العلم `unknown` |
| استعلام التحقق | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | يرسل المنصة `ANDROID` و`release_channel` `BETA` |

كل المعرّفات **found** لكل إصدار؛ لا أحد منها حالي خارج إصداره. سلاسل السجل التي يكتبها المحلِّل والـ activity (ثابتة بين الإصدارات): `DeepLinkHelper/parseUri/web signup uri` و`.../ig invite uri` و`.../user invite uri` و`.../server invite uri` و`.../unban uri` و`DeepLinkActivity/onCreate deepLinkType=` و`DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution` و`DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. هذه الأسطر `DEBUG/` سجلات إصدار عادية، وليست واجهة تصحيح (found).

### 4.2 رموز المسارات المرئية في الكود (2.27.2.2، found)

| الرمز | المسار | البوابة / ملاحظة |
|------|-------|-------------|
| 30 | `whatsapp://support` | يحتاج اتصالًا |
| 62 | `whatsapp://help/<segment>` | يسجّل فرع عدم الاتصال `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560، nonce، انظر 4.4 |
| 154 (0x9a) | المضيف `override-abprops` | يقع في الفرع الافتراضي (مرفوض)، انظر 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | regex فقط |
| 216 | `whatsapp://s/signup` | AB 25005 أو 25801 |
| 234 (0xea) | مقطع المسار `bugbash` | حساب على الجهاز وAB 1777، انظر 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`، البوابة `unknown` |
| 257 (0x101)، 266 (0x10a) | عائلة `hatch` | خارج جدول الـ 276 مدخلًا، وتُعالَج عمليًا خارجه (مسار DFA) |
| 277 (0x115) | `whatsapp://caravan` | البوابة `unknown` |
| 279 (0x117) | `whatsapp://vpc` | البوابة `unknown` |

الرموز 0x101/0x10a/0x115/0x117 تقع خارج packed-switch الممتد 1..276؛ وأين تُعالَج فعليًا `unknown` (research archive: مسار DFA أو مُوزِّع آخر). نحو 111 رمزًا في المفتاح تُحال إلى الفرع الافتراضي (`pswitch_0` -> `goto_4`)، أي لا معالج لها في المفتاح القديم (found، العدد من research archive).

### 4.3 جدول أسباب الرفض

يحوّل `DeepLinkActivity.A0Y(Integer)` عدد 81 عددًا صحيحًا إلى تسميات تحليلات. كثير منها أسماء مفاتيح إيقاف ميزات، فالجدول أقرب ما يكون إلى قائمة بوابات (found). مدخلات مختارة:

| Int | التسمية | Int | التسمية |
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

سلاسل رفض أخرى (found): `not_allowed_before_registration` و`caller_not_allowed` و`companion_mode` و`account_mismatch` و`accounts_paused` و`no_accounts_linked` و`invalid_deeplink_params` و`smart_glasses_no_match` و`chat_theme_invalid` و`chat_theme_preset_unavailable`. يرسل مسار الرفض `release_channel "BETA"` إلى استعلام التحقق في البناء المُشحَّن (found؛ استخدام الخادم `unknown`).

### 4.4 أنواع الروابط المحجوبة (found ما لم يُذكر خلاف ذلك)

| الرابط | البوابة | التفصيل |
|------|------|--------|
| `whatsapp://code-linking` (و`whatsapp-consumer://`) | AB 4560 (0x11d0، اسم الكتالوج `ENABLE_CODE_LINKING_DEEP_LINK`، الاسم `inferred` من 2.26.35.8، الافتراضي `false`) | السجل `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`؛ تفضيلات nonce هي `adl_deep_link_nonce` و`adl_deep_link_nonce_gen_timestamp`؛ النافذة 300000 (الوحدة inferred ms)؛ لا يُنشأ الـ nonce إلا بواسطة `/altLinkingPrefillRequest` في المستهلك |
| `whatsapp://hatch`، `hatch-link`، `hatch-start-onboarding` | سبب الرفض 37 `hatch_disabled` | إعداد وكلاء الذكاء الاصطناعي (onboarding)؛ المعالج خارج جدول الـ 276 |
| `whatsapp://chat-theme` | الأسباب 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | رابط preset سمة المحادثة |
| `https://whatsapp.com/aimediainput`، `/aivoice`، `/aimediagallery` | السجل `handleAi*Link: entry point disabled` | نقاط دخول Meta AI؛ انظر `WA_META_AI.md` |
| رابط نقل المحادثات مع `otpCode` | السجل `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | يُرفَض نقل الحساب عبر الرابط وحده |
| `whatsapp://upi/pay`، `upi://pay`، `upi://mandate` | المكوّن `enabled=false`، يُفعَّل وقت التشغيل (انظر 8.1) | India UPI |
| `whatsapp://smartglasses`، `whatsapp-consumer://smartglasses` | السبب `smart_glasses_no_match` | bottom-sheet الاتصال |
| `whatsapp://caravan` | المسار 0x115، البوابة `unknown` | للمستهلك فقط؛ `EsimDownloadReceiver` غير مُصدَّر |
| `whatsapp://vpc`، `familycenter.meta.com/approval/confirm_info_proto/` | المسار 0x117، البوابة `unknown` | تحقق الأبوين / مركز العائلة (مبني على الاسم، inferred) |
| `whatsapp://consent` | `unknown` | `ConsentActivity` المُصدَّر |
| `whatsapp://org`، `https://www.whatsapp.com/org/` | `unknown` | دعوة المؤسسة؛ انظر `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`، `/wamo/status/link-*-in-house-ad` | `unknown` | ربط الإعلانات الداخلية |
| `whatsapp://s`، `whatsapp://r`، `set-about`، `suspicious-link`، `calendar-auth` | `unknown` | `s` و`r` مضيفا التسجيل وOTP البريد في `WA_ACCOUNT_LESS_SURFACE.md` |

سلوك ما قبل التسجيل: كل معالج يتحقق من حالة التسجيل بنفسه؛ و`not_allowed_before_registration` هو الرفض الشائع (انظر `WA_ACCOUNT_LESS_SURFACE.md` القسم 4.3).

---

## 5. عائلات المسارات (كتالوج 2.26.35.2)

المصدر: مسح URL لـ `WhatsApp_2.26.35.2.apks` (12 ملف dex، 190 سجل URL: 174 مباشرًا، و8 فلاتر manifest، و5 مسارات محلِّل، و3 literals موارد). **لم** تُعَد العدّات على 2.27.2.2؛ مجموعة المسارات حدٌّ أدنى للبناء الحالي، وقد يكون مسار موجود هنا انتقل أو غيّر بوابته أو أُزيل. في 2.26.35.2 كانت 154 سلسلة `http(s)://wa.me/...` في `X/FC7.A05`؛ ويُتوقع وجود المسارات نفسها في `X/JRS` الآن (inferred من 80 ثابتًا `http://wa.me/` هناك، دون مقارنة diff). القائمة الكاملة لكل مسار في research archive `Etc/deep-links/info.md`.

| العائلة (مسارات تحت `https://wa.me/` و`api.whatsapp.com/`) | أمثلة | الغرض (قراءة الاسم الساكنة) |
|---------------------------------------------------------------|----------|-------------------------------|
| مدخل المحادثة | `<phone>`، `send?phone=&text=`، `message_yourself`، `create/group`، `message/<token>` | محادثة مباشرة، محادثة ذاتية، إنشاء مجموعة، رابط قصير للأعمال |
| الإعدادات | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`، `settings/chats/{backup,history}`، `settings/chats?page=`، `settings/chat-themes`، `settings/interop`، `settings/storage-management`، `settings/home-screen-notifications`، `settings/recommended-channels-notifications` | فتح شاشة إعدادات؛ يُمرَّر `?source=` و`?page=` |
| الخصوصية | `privacy/{calls,checkup,groups,profile}`، `privacy-settings`، `status-privacy`، `disappearing_messages`، `archive_settings` | شاشات الخصوصية |
| الأذونات | `contacts/permission`، `gallery/permission`، `notifications/permission`، `turn-off-do-not-disturb` | مطالبات الأذونات |
| الملف الشخصي | `profile/edit-profile-photo`، `profile/edit-profile-photo-qp`، `profile/username`، `profile/username/key`، `edit-profile-picture`، `profile-photo-sync`، `linked-profiles` | تعديل الملف الشخصي واسم المستخدم |
| أدوات الأعمال | `advertise`، `advertise/{draft-ad,profile,status}`، `manage-ads`، `manage-ads/edit-ad/{boost_id}`، `biz-*` (add-product وhours وlocation وwebsite وprice-tier ...)، `biztab/{catalog,manage-data-sharing,quick-replies}`، `biztools/accounts`، `business-broadcast`، `new-list` | شاشات إدارة تطبيق Business |
| Meta AI | `aimediainput`، `aimediagallery`، `aivoice` (وكذلك `?s=26` من الـ widget)، `ais/<id>` | مدخل إدخال الذكاء الاصطناعي ومحادثته |
| الوعي بالمكالمات | `calling/awareness/{calls-tab,group-call}` | تنبيهات الميزات |
| دروس PSA في المحادثة | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | عروض توضيحية للميزات داخل المحادثة |
| المجتمع / الحالة / متفرقات | `community/create`، `status/gallery`، `favorites`، `fpm`، `invite/invite-a-friend`، `subscriptions`، `bill_payments`، `pay/remittance`، `stickerpack/%s`، `qr/<token>`، `suspicious-link?phishing-chars=`، `foa_native_playground`، `dl` | متنوعة |
| النظارات الذكية | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`، `https://wa.me/smartglasses/connect-bottomsheet` | شاشة الاتصال؛ `parser route candidate`، ثقة متوسطة |

`foa_native_playground` سطح اختبار لعائلة تطبيقات Meta بحسب الاسم (inferred)؛ وهل المسار قابل للوصول في الإصدار النهائي `unknown`. تبقى نتيجتان من 2.26.35.2 حقائق manifest فقط: لم يُعثر في DEX على URL دقيق من `wa.me`/`api.whatsapp.com` يحتوي `smartglasses`؛ وإدخالات فلتر `smartglasses` للمخططات المخصصة فقط.

مراجع URL المباشرة بحسب المستدعي في 2.26.35.2 (الثلاثة الأوائل، found): `X/FC7.A05` 154 و`X/Em5.<init>` 20 و`X/F3o.A02` 4. المستدعون الآخرون إشارات مفردة من `MetaAiAppWidgetProvider.onReceive` و`ShareCatalogLinkActivity` و`ShareProductLinkActivity` و`StickerStorePackPreviewActivity` و`IndiaBillPaymentsBillSummaryActivity` وcoroutine تحويلات المدفوعات.

---

## 6. المفعِّلات المخفية والروابط الداخلية

### 6.1 رابط `bugbash` (found، في التطبيقين)

الغرض: يضع الجهاز في جلسة bug-bash لميزة واحدة: يطبّق اختياريًا متغير AB-prop مسمًّى، ويسجّل الجلسة، ويربط تقارير الأخطاء اللاحقة داخل التطبيق بمعرّف الميزة. ميزة اختبار داخلية لدى Meta.

| البند | التفصيل |
|------|--------|
| Manifest | فلتر VIEW لـ `whatsapp://bugbash` (المستهلك وBusiness) |
| بوابة المحلِّل (`X/Hsh` للمستهلك، `X/Eic` لـ Business) | مقطع المسار `bugbash` يتطلب حسابًا على الجهاز (`hasMe`) وAB prop 1777 (0x6f1)؛ ينتج الرمز 0xea |
| اسم AB 1777 | اسم الكتالوج `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`، منطقي، الافتراضي `false` (`inferred` لـ 2.27.2.2: الكود نفسه، كتالوج 2.26.35.8)؛ الـ prop نفسه يحجب عرض المطور في `InAppBugReportingActivity` |
| المعالج | يُسقِط الرابط إذا كان المخطط `whatsapp`؛ وإلا يحتاج مقطع مسار واحدًا بالضبط هو `bugbash` |
| معاملات الاستعلام | `feature_id`، `feature_name` (كلاهما مطلوب وغير فارغ)، `variants`، `min_versions`، `category` |
| `variants` | مصفوفة JSON من `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | مصفوفة JSON من `{platform, build_type, min_version}`؛ تُقارَن مع الإصدار العامل `2.27.2.2` الإدخالات ذات المنصة `android` ونوع البناء `beta` فقط |
| تخزين الجلسة | مفاتيح SharedPreferences في `X/JLQ`: `session` (JSON) و`active` و`selected_variant_index` و`variant_applied`؛ وسم runnable `bugbash_variant_override` |
| URL داخلي لدى Meta | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (مساعد الحوار `X/JMp`) |
| واجهة المستخدم | حوارات "Start bug bash" / "Leave session"؛ نص الإصدار المنخفض جدًا يطلب أحدث بناء beta أو alpha أو debug |

الشكل القابل للوصول: فلتر manifest `whatsapp://bugbash` ميت فعليًا، لأن فرع المخطط `whatsapp` يُرجع السبب 4 `no_match` والمعالج يُسقِط المخطط `whatsapp` (found، 4.3). والشكل القابل للوصول هو رابط ويب بمقطع واحد على `wa.me` أو `api.whatsapp.com`، لأن إدخالات `pathPattern` الـ 71 تطابق أي مسار قصير (inferred؛ لم يُحَلّ على جهاز). أين تُستهلك خريطة المتغيرات في `JLQ` ضمن قارئ AB-prop `unknown`؛ ومستخدمو `JLQ` يشملون `X/H8t` و`X/58f` و`X/Jzv` و`X/Hru` و`X/JyW`. الحالة الافتراضية على حساب عادي: محجوب بواسطة prop المختبر الداخلي (`inferred`)؛ وتجاوز الخادم `unknown`.

### 6.2 رابط `override-abprops` (found؛ الأثر `inferred` معطَّل)

| البند | التفصيل |
|------|--------|
| Manifest | `whatsapp-consumer://override-abprops` (المستهلك)، `whatsapp-smb://override-abprops` (Business)؛ VIEW + إجراء redirect؛ ليس تحت `whatsapp://` |
| المحلِّل | يربط `X/Hsh` المضيف بسبب الرفض 38 `abprop_override_not_allowed` والرمز 0x9a (154) |
| التوزيع | الرمز 154 يقع في الفرع الافتراضي لمفتاح الـ 276 مدخلًا، مثل نحو 111 رمزًا آخر |
| المعالج | لم يُعثر على أي معالج يقرأ استعلام `abprop` أو `value` لهذا المسار |
| القراءة | نوع رابط تجاوز AB موجود كـ stub للرفض؛ وفلتر manifest بقايا (`inferred`) |

### 6.3 روابط أخرى ذات طابع داخلي

| الرابط | الملاحظة | المستوى |
|------|-------------|------|
| `whatsapp://caravan` | المسار 0x115، للمستهلك فقط، eSIM/caravan (مبني على الاسم) | found؛ المعنى inferred |
| `whatsapp-consumer://incognito` | إعدادات محادثة Meta AI الخفية (`IncognitoChatSettingsActivity`، غير مُصدَّر) | found؛ البوابة `unknown` |
| `whatsapp://hatch*` | إعداد Hatch (وكلاء الذكاء الاصطناعي)، رفض `hatch_disabled` | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found؛ البوابة `unknown` |
| `whatsapp://s/signup` | AB 25005 أو 25801، `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

حالة الروابط المرحلية لكل ميزة (معطَّلة / محجوبة) مجدولة في `WA_DEV_BETA_FEATURES.md` القسم 2.3.

---

## 7. المكونات المُصدَّرة غير الروابط

`exp` = `android:exported="true"`. "بلا إذن" تعني عدم التصريح بأي إذن في manifest؛ وتُذكَر فحوص المستدعي على مستوى الكود حيثما وُجدت. العدّات: 32 alias و23 activity و18 service و18 receiver و12 provider مُصدَّرة في manifest المستهلك (found).

### 7.1 جسور تطبيقات Meta وفحوص المستدعي

| المكوّن | الإجراءات / الإضافات | الحماية | المستوى |
|-----------|------------------|------------|------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | لا شيء (بدء صريح) | exp، بلا إذن؛ فحص المستدعي `X/JNg.A03(context, intent)`، السجل `Failed caller check` -> `setResult(0)`؛ عند النجاح يرفع السجلات (`X/5NU`، "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | الإضافات `companion_registration_only` و`consent_only` و`companion_ephemeral_identity` و`content_variant` و`display_llama4_disclaimer` و`enable_message_recall_indexing` و`device_display_name` و`device_id` و`device_type` و`device_product_line` | exp، بلا إذن؛ فحص المستدعي؛ السجل `rejected retired Silent QR linking mode` | found؛ الغرض (ربط النظارات الذكية / رفيق Meta) inferred |
| `instrumentation.product.api.InstrumentationService` | الإجراء `com.whatsapp.instrumentation.REQUEST` | exp، بلا إذن؛ الـ provider `InstrumentationProvider` غير مُصدَّر (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | الإضافات `qr_data` و`return_result_only` و`companion_platform_display` | exp، بلا إذن؛ فحص `getCallingPackage()` ("untrusted caller")؛ AB 38033 (0x9491)، الاسم من السجل `enable_orbit_companion_link is off, linking nothing` | found (الاسم في السجل)؛ الكود غير موجود في كتالوج 2.26.35.8 |

صنف قائمة السماح للمستدعين `X/JNg` (2.27.2.2): يضمّن سلسلة شهادات CA العامة لتوقيع كود Meta Android وقائمة سماح للحزم تتضمن `com.facebook.stella_debug`. تستخدم مدخلات `<meta-data>` في manifest نموذج `fbpermission` (`com.facebook.katana.fbpermission.SSO_ACCESS` و`LITE_PROVIDER_ACCESS` و`com.facebook.services.fbpermission.FEO2*` و`com.facebook.wearable.companion.fbpermission.APP_LINKS` و`com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). تسرد كتلة `<queries>` كلًّا من `com.facebook.stella_debug` و`com.meta.testing` (رفقاء اختبار لدى Meta؛ الغرض inferred).

### 7.2 Providers بلا إذن في manifest (فحوص على مستوى الكود)

| الـ Provider | سلسلة الـ authority / الإذن | ملاحظات |
|----------|-------------------------------|-------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`، `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC، عقود الترقيم (pagination) |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`، `...fbpermission.ORBIT_SSO` | `get_accounts` و`get_nonce` وسَكّ رمز المصادقة؛ يرفض حسابات الرفيق والحسابات غير النشطة |
| `FamilyAppsUserValuesProvider`، `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | عائلة التطبيقات؛ لم تُعدَّد مسارات URI |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`، `...fbpermission.WFL_OPERATIONS` | يُرجع `FEATURE_DISABLED` عند التعطيل |
| `PixelBestiesApiContentProvider` | إذن manifest `com.google.permission.besties.API` | تكامل Google Pixel |
| `ExportMigrationContentProvider` | إذن manifest `com.apple.movetoios.ACCESS` | نقل من iOS إلى Android |
| `MigrationContentProvider`، `DirectMigrationContentProvider` | إذن القراءة `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | ترحيل |
| `StickerCommandProvider`، `WhitelistPackQueryContentProvider`، `StickerPackSubmissionProvider` | لا شيء | واجهة ملصقات الأطراف الثالثة؛ انظر `WA_STICKERS.md` |

كلها found (research archive، 2.27.2.2). هذه واجهات بين التطبيقات، وليست ميزات تصحيح.

### 7.3 Services وReceivers

| المكوّن | الإجراء | ملاحظات | المستوى |
|-----------|--------|-------|------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`، `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`، `BackupNowService`، `BackupStateService`، `WearOsListenerService`، shim ربط Garmin | - | المستدعون غير معروفين فيما وراء الأسماء | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | مصافحة الملء التلقائي لـ OTP؛ يفحص "OTP intent has no caller info"؛ PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | عائلة المصافحة نفسها | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | قناة الدفع | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | طلب phone-id لعائلة التطبيقات | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | نقل حساب Google | found |
| `BootReceiver`، `AppUpdatedReceiver`، `WidgetProvider`، `ExternalMediaStateReceiver` | - | دورة الحياة | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`، `SKIP_FILE`، `SAVE_PROFILE`، `BENCHMARK_OPERATION` | محمي بـ `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | محمي بـ `android.permission.DUMP` | found |

Receivers الإشعارات غير المُصدَّرة (مثل `DeclineIntentReceiver` مع `com.whatsapp.calling.hangup_call` و`reject_call`؛ و`AlarmBroadcastReceiver` مع `com.whatsapp.action.DAILY_CRON`) لا تحمل إجراء تصحيح (found). لم تُعدَّد استدعاءات `registerReceiver` الديناميكية.

### 7.4 خطافات المشاركة والملصقات والصوت والنظام

| المكوّن | الإجراء | ملاحظات |
|-----------|--------|-------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`، `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`، `audio/wav`، `text/plain` | exp |
| alias `SetAsProfilePhoto` -> `ProfileInfoActivity` | `ATTACH_DATA`، `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`، `SEND_MULTIPLE`، `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`، `text/plain` | الـ alias معطَّل في manifest، ويُفعَّل وقت التشغيل (8.1) |
| `Conversation` | `com.whatsapp.Conversation`، `SENDTO` / `VIEW` على `sms` و`smsto` | exp |

الأذونات المخصصة التي يصرّح بها التطبيقان (كلها بمستوى signature، found): `com.whatsapp.permission.BROADCAST` و`MAPS_RECEIVE` و`IDENTITY_VERIFICATION` و`REGISTRATION` و`MIGRATION_CONTENT_PROVIDER` و`com.whatsapp.sticker.READ` و`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. المكونات المُفعَّلة وقت التشغيل وسطح التصحيح

### 8.1 مكونات تُشحَن `enabled="false"` وتُفعَّل بـ `setComponentEnabledSetting`

| المكوّن | المُفعِّل (2.27.2.2) | البوابة | المستوى |
|-----------|--------------------|------|------|
| `car.androidauto.WhatsAppCarAppService`، `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`، السجل `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713، اسم الكتالوج `ENABLE_ANDROID_AUTO_UI_UPGRADE`، الافتراضي `false`، الاسم inferred) بالإضافة إلى فحص تثبيت Android Auto؛ المُفعِّل موجود في Business أيضًا | found |
| `metaai.engagementboost.AskMetaAiTextAction`، `AskMetaAiTileService` | `X/ORj.A02`، السجل `MetaAiEngagementBoostReconciler/setEnabled` | الإعداد 45252 (0xb0c4) / 45268 (0xb0d4)؛ الأسماء `unknown` | found |
| `metaai.FbQpImageDraftCapability` (الإجراء `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`، السجل `MetaAiQpDraftCapabilityReconciler/reconcile` | الإعداد 42608 (0xa670)؛ الاسم `unknown` | found |
| `MetaAiAppWidgetProvider`، `StatusOnlyWidgetProvider` | `X/HaM`، `X/HZx`، `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`، `X/IQF`، `X/IMN` | `unknown`؛ الهند فقط | found |
| `migration.export.ui.ExportMigrationActivity` (الإجراء `com.whatsapp.intent.action.migrate.ios.START`، الإذن `com.apple.movetoios.ACCESS`) | `X/MMm`، `X/Oh9` | `unknown` | found |
| aliases المشغِّل `AppIcon01` .. `AppIcon14` | `X/0qa`..`X/0qe`، `X/13u`، `LauncherIconUpdateReceiver` | أيقونات بديلة؛ لم يُتتبَّع الاختيار | found |

### 8.2 Activities التصحيح والتطوير المصرَّح بها في manifest

| المكوّن | مُصدَّر | ملاحظات |
|-----------|----------|-------|
| `backup.debugscreen.BackupDebugActivity` | لا | عنصر "Backup Info" في `SettingsGoogleDrive` فقط حين يكون AB 35525 (0x8ac5) مفعَّلًا ولا يعمل تحت Sapienz |
| `dogfood.DogfooderDiagnosticsActivity`، `DetailReportActivity` | لا | أصناف المشغِّل `X/CZa` و`X/Cch` و`X/CAm`؛ البوابة `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`، `DebugConnectionActivity` | لا | المستدعون `X/K3K` و`X/K1v` و`X/Hrn`؛ البوابة `unknown` |
| `inappbugreporting.InAppBugReportingActivity`، `BugReportingCategoriesActivity` | لا | الإضافات `extra_bug_reporting_category` و`extra_bug_reporting_endpoint` و`extra_bug_reporting_entrypoint_name` و`extra_prefill_title` و`extra_prefill_description` و`extra_screenshot_uri` و`extra_message_id` و`extra_chat_jid` و`extra_call_log_key` و`extra_is_calling_bug` و`extra_is_private_ai_bug` و`extra_custom_bloks_*` و`extra_redirected_from_rage_shake_toggle`؛ AB 1777 يحجب عرض المطور؛ التفضيل `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | لا | الإضافات `com.whatsapp.waaibugreporting.extra.FEATURE_NAME` و`...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | لا | الإضافة العددية `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (الافتراضي 3) تحدد شاشة البداية لمستورد المنصات المتعددة |
| `debug.core.library.DebugToolsActivity` | الصنف غير موجود | `setClassName` من `HomeActivity` (معرّف القائمة `menuitem_debug_new` 0x7f0b2add، موجود في `public.xml` لكنه غير موجود في أي `res/menu`)، و`X/4yO` و`X/TZ9` وأربعة أصناف تسجيل/موافقة؛ الـ activity مُجرَّد (inferred: قائمة التصحيح موجودة في البنى الداخلية فقط)؛ والأسماء الشقيقة (`WamoStatusDebugActivity` و`WamoAfsDogfoodingHubActivity` و`BCallSubscriberActivity` و`IndiaUpiPspTestToolActivity`) غير موجودة أيضًا |

لا يقبل أي مكوّن مُصدَّر extra باسم `debug` أو `test` على مستوى manifest (found للسلاسل المبحوثة). والإضافات المسمّاة تصحيحًا التي عُثر عليها هي الإضافة `OSMOSIS_DEBUG_INITIAL_SCREEN` أعلاه و`sagaEmailDebugInfo` و`ContactUsActivity.debug_info` و`com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 استخدامات، تجاوز المظهر) و`com.whatsapp.action.FORCE_REPLACE` (إعادة تسجيل FCM في `RegistrationIntentService`).

### 8.3 خطافات منصة الاختبار (found؛ تحتاج adb أو root للضبط)

| الخاصية | القارئ | الأثر |
|----------|--------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (مخزَّنة مؤقتًا عبر `/system/bin/getprop`) | كاشف Meta Sapienz؛ يخفي "Backup Info" |
| `fb.running_e2e`، `persist.fb.running_e2e`، `fb.running_mobilelab`، `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`، `X/08m`، `X/NnQ`، `X/1gE` | وضع E2E؛ يسجّل `AbstractAppShellDelegate.onCreate` الرسالة `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`، `fb.testing.build_target`، `fb.maui_command_id`، `fb.test_sandcastle_alias(.count)`، `fb.test_name`، `fb.test_run_purpose`، `fb.test_execution_uuid`، `fb.test_diff_number` | `X/Rke`، `X/83o`، `X/Pkc`، `X/Ui4`، `X/WbU`، `X/Vya` | بيانات CI لدى Meta للسجلات والإعداد؛ الترويسة `X-FB-E2E-Config` تظهر في 3 أصناف |
| خاصية JVM `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (السجل `RegistrationE2ETestUtils`) | مسار اختبار جمع العمر في `X/OhH` و`X/Ofy` و`X/O52` |
| `wa.e2e.injectSyntheticPcm` (الافتراضي true عند إمكان القراءة) | `JNIUtils.getE2eInjectSyntheticPcm()` | حقن PCM اصطناعي في VoIP؛ الأثر الأصلي (native) `unknown` |

السلاسل نفسها موجودة في بناء Business (معدودة في smali).

### 8.4 روابط `wajest://` لـ Jest E2E (سلاسل found؛ ميتة في الإصدار النهائي، inferred)

السلاسل: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` العنصر 0x66، `RegisterPhone`) و`wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`) و`JestE2E/screen: ` (`X/7S8`) و`/isJestE2ETest: ` (`X/OhF`) و`JestE2EDeepLinkActivity` (`X/NHu`) و`JestE2ETestLeakDetectorImpl` و`ObjectCountJestE2EBridge` و`MobileConfigJestE2EPanelUtils`. لا مخطط `wajest` في أي من manifest، ولا صنف `JestE2EDeepLinkActivity` في smali، وعنصر القائمة 0x66 لا يُضاف أبدًا في `onCreateOptionsMenu`. تقول رسالة الحارس إن الروابط تُتجاهَل ما لم يُبنَ debug أو SMOKE، لذا أتمتة Jest مُزالة وقت الترجمة من هذا الإصدار (`inferred`).

### 8.5 حقائق manifest أخرى

- `android:debuggable="false"` في كلا manifest، ولا `testOnly`، و`allowBackup="true"` (found).
- لا فلتر `SECRET_CODE` / `android_secret_code` ولا معالجة dialer لـ `*#*#` مما عُثر عليه؛ و`rg SECRET_CODE` لا يصيب إلا أصناف واجهة ChatLock secret-code غير ذات الصلة (found للسلاسل المبحوثة، لا للمكتبات الأصلية native).

---

## 9. روابط متقاطعة

| الموضوع | التقرير |
|-------|--------|
| التسجيل وOTP والروابط المحجوبة بالتسجيل، وقائمة تصدير manifest الكاملة | `WA_ACCOUNT_LESS_SURFACE.md` |
| مفعِّلات الروابط المرحلية وdev/beta مع الحالة الافتراضية | `WA_DEV_BETA_FEATURES.md` |
| بث Phoenix `br_verify_card_deeplink` (مقيَّد بالحزمة) وإجراءات Bloks `OpenUniversalLink` | `WA_SERVER_DRIVEN_UI.md` |
| رابط code-linking والـ nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com` و`call.whatsapp.com` و`event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`، `WA_CALL_LINKS.md`، `WA_EVENTS.md` |
| `profile/username`، `/username` | `WA_USERNAME.md` |
| `aimediainput` و`aivoice` و`ais/` وincognito | `WA_META_AI.md` |
| رابط دعوة المؤسسة | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` وproviders الملصقات | `WA_STICKERS.md` |

---

## 10. ملاحظات / حدود

تحليل ساكن فقط (manifest apktool وsmali لشجرتي المستهلك وBusiness 2.27.2.2، بالإضافة إلى أبحاث research archive من 2.26.35.2 و2.26.35.8 و2.26.49.6). لم يُحَلّ أي رابط على جهاز ولم تُعترَض أي حركة مرور؛ وكل عبارة "قابل للوصول" هي `inferred` من شكل الفلاتر وتدفق التحكم. أُعيد التحقق لهذا التقرير على 2.27.2.2 (تحليل manifest): عدّات الفلاتر ومجموعات المخططات/المضيفات وفلاتر alias وactivity وعدّات المكونات المُصدَّرة وعلم debuggable وإجراءات redirect ووجود مكونات الجسر وOrbit. وكل ما عدا ذلك في الأقسام 4 و6 و7 و8 مأخوذ من أبحاث smali في research archive 2.27.2.2 ولم يُعَد قراءته.

غير معروف أو غير مُتحقَّق منه:

| # | البند |
|---|------|
| 1 | يقول research archive إن مضيفات `whatsapp://` المتميزة 57؛ وتحليل manifest هنا يعطي 56. لم يُحدَّد سبب الفارق بواحد |
| 2 | كتالوج المسارات (القسم 5) من 2.26.35.2؛ 174 مباشرًا / 5 مسارات محلِّل لم يُعَد تشغيلها على 2.27.2.2 أو Business، فالإضافات والإزالات وتغيّرات البوابات غير معروفة |
| 3 | رمز العلم واسمه الحاجبان لمُحلِّل "DFA" |
| 4 | المعالج والبوابة للرموز فوق 276 (hatch وcaravan وvpc وincognito وsubscriptions) |
| 5 | بوابات `caravan` و`vpc` و`consent` و`org` و`wamo` و`incognito` ومضيفات `s`/`r` فيما وراء أسماء أسباب الرفض |
| 6 | مُرسِل `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (السلسلة ليست ثابت smali) |
| 7 | مستهلك خريطة متغيرات bug-bash في قارئ AB-prop (لم يُتتبَّع مستخدمو `X/JLQ`) |
| 8 | هل يُحَلّ `https://wa.me/bugbash` كما وُصف (inferred من قائمة `pathPattern`، لم يُشغَّل) |
| 9 | معنى `whatsapp-plus` في `X/Hsh` وهل لا يزال `wa.me/qr/` موجودًا في المحلِّل (لا سلسلة `wa.me/qr` في `X/Hsh`؛ كانت موجودة في 2.26.49.6) |
| 10 | أسماء AB-prop للأرقام 38033 و45252 و45268 و42608 (غير موجودة في كتالوج 2.26.35.8)؛ والأرقام 1777 و4560 و26387 أسماء منقولة من بناء أقدم |
| 11 | بوابات التشغيل لتشخيصات dogfooder وactivities تصحيح الحسابات المُدارة وwidgets المُفعَّلة وقت التشغيل وreceiver الـ UPI وactivity التصدير إلى iOS |
| 12 | لم تُعدَّد مسارات URI لـ providers تطبيقات العائلة ولا أسماء دوال provider Orbit الجزئية |
| 13 | لم تُعدَّد مكونات `registerReceiver` الديناميكية؛ ولم يُبحَث في معالجة رموز dialer في المكتبات native |
| 14 | معالجات Business فُحصت بوجود السلاسل وبـ diff لـ manifest فقط، ولم تُقرأ معالجًا معالجًا |
| 15 | هل لسمة autoVerify على `whatsapp://consent` أي أثر على مخطط مخصص (inferred لا أثر) |

معرّفات الأصناف المشوَّشة في هذا التقرير (`X/Hsh` و`X/JRS` و`X/Eic` و`X/JNg` و`X/JLQ` ...) صالحة لـ 2.27.2.2 فقط؛ والمعرّفات الأقدم موسومة بإصدارها ويجب إعادة حلّها بالسلاسل لأي بناء آخر.
