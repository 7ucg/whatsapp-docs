<!-- src-sha1: 60824b3aa07e58262877b53f933e918c3124b1a1 -->
# WhatsApp القنوات والنشرات (Channels & Newsletters) — Full RE Report
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-11-01
**النطاق:** نطاق JID الخاص بـ `@newsletter` والتسمية الداخلية "newsletter"، المتابعة/إلغاء المتابعة، إنشاء القناة، أدوار الإدارة ونقل الصلاحيات، حقول البروتو الستة `newsletterAdmin*`/`newsletterFollower*`/`newsletterScheduledMessage`، بيانات القناة الوصفية (الاسم، الوصف، الصورة، التوثيق، الحالة)، التفاعلات على المنشورات، عدادات المشاهدة/المتابعين، تدفق دعوة/إلغاء/قبول الإدارة، عمليات GraphQL/MEX الخاصة بالنشرات (doc_ids)، التخزين المحلي، أعلام الميزات (feature flags)، حالات الخطأ

---

## 1. ما هي من الناحية التقنية

"القناة" (channel) هي الاسم الموجّه للمستهلك لما يسميه العميل داخليًا **newsletter**: JID بث من واحد إلى متعدد مع تخزين من جانب الخادم (غير مشفر من طرف إلى طرف)، ومجموعة صغيرة من الأدوار (مالك/مشرف/مشترك/ضيف)، وغالبية عمليات مستوى التحكم تمر عبر `w:mex` GraphQL بدلًا من طلبات XMPP IQ التقليدية. أما تسليم المحتوى (جلب المنشورات، جلب الحالات، الرسائل المجدولة، الاشتراك في التحديثات المباشرة) فلا يزال يستخدم مساحة اسم IQ مخصصة ضمن XMPP، وهي `xmlns="newsletter"`. جميع المعطيات هنا ناتجة عن تحليل ساكن (static analysis) للـ APK المُفكَّك؛ لم يُسجَّل أي شيء على السلك (wire). المستويات: **found** = قُرئ في الكود، **inferred** = مُستنتج من الكود، **unknown** = غير محسوم. وعلى عكس معظم تقارير هذا المستودع التي تتعامل مع أسماء مشوَّشة (obfuscated)، فإن حزمة النشرات المرئية للعميل (`com.whatsapp.newsletter.*`، 122 ملفًا) تأتي بأسماء صفوف وأساليب (classes/methods) **مقروءة** في 2.26.41.6؛ فقط البنية التحتية المشتركة (JID، بروتو الرسائل، باني الـ IQ) مشوَّشة، ويُعاد حلّها هنا من سلاسل نصية مستقرة. (2.27.2.2: الحزمة لا تزال مقروءة، 98 صف smali تحت `com/whatsapp/newsletter`، إضافةً إلى 46 تحت `newsletterenforcements`؛ رقم "122 ملفًا" كان عدّ ملفات JADX في 2.26.41.6 ولا يصحّ مقارنته. تحمل المعرّفات المشوَّشة أدناه كتابتها في 2.26.41.6 وقد تدوَّرت؛ القسم 1.1 يعيد حلّ المهم منها، وقد عُثر عليها عبر السلاسل/الثوابت في smali الإصدار 2.27.2.2. نطاق إعادة التحقق: الترويسة تبقى 2.26.41.6، والادعاءات المُمَسّة موسومة في موضعها.)

خارج النطاق: قوائم البث التقليدية (classic broadcast lists) و`status@broadcast` — انظر [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md). آليات البحث عن جهات الاتصال/الأجهزة المُعاد استخدامها من قبل النشرات (وليست خاصة بالنشرات) — انظر [WA_USYNC.md](WA_USYNC.md).

| الكيان | القيمة | المستوى |
|--------|-------|------|
| خادم JID | `newsletter` (مثال: `120363000000000000@newsletter`) | found |
| `Jid.getType()` | **21** (أُعيد التحقق في 2.27.2.2: `X/0Cj.A0a` يقارن بالقيمة `0x15`) | found |
| التشفير | `EnumC14260eC.NON_E2EE` — محتوى القناة **غير مشفر من طرف إلى طرف** | found |
| صف النموذج المحلي | `C2130898y` ("NewsletterInfo")، يمتد من صف المحادثة العام `C14220e7` | found |
| صف JID | `C1Y7` (`NewsletterJid`) (2.27.2.2: `X/1wG`، سلسلة الخادم `"newsletter"`، ثابت النوع `0x15` = 21) | found |
| رابط الدعوة | `https://whatsapp.com/channel/<invite_code>` | found |
| جدول قاعدة البيانات المحلي | `newsletter` (يتضمن الأعمدة `membership`، `invite_code`، مفهرسة) | found |

| المكوّن | الاسم في 2.26.41.6 | الدور |
|-----------|----------------|------|
| محلّل JID | `C0DL.A03` (مُبدِّل على سلسلة الخادم)، `C1Y7` (JID)، `C1Y8` (رفيق/ذاكرة تخزين مؤقت لـ JID) | يتحقق من الرقم المعرّف (بلا صفر بادئ)، يبني/يخزّن `C1Y7` مؤقتًا |
| محدِّدات (predicates) JID | `C0DZ.A0a(jid)` = `getType()==21`؛ `C0DZ.A0M` يضم النوع 21 إلى المجموعة التي تحتوي أيضًا المجموعات (18)، قوائم البث (3)، الحالة (5) إلخ | isNewsletter / مجموعة "قادرة على استلام متعددي المستقبلين" |
| النموذج المحلي | `C2130898y` | الدور، التوثيق، الإسكات (mute)، إعداد التفاعل، الحالة، العدادات |
| الأدوار | `C9U5` (تعداد محلي)، `C9U4` (تعداد سلسلة نصية على السلك) | القسم 4 |
| مهمة البيانات الوصفية | `BaseMetadataNewsletterGraphqlJob`، `GetNewsletterAdminMetadataJob` | `NewsletterMetadata` / `NewsletterAdminMetadataQuery` |
| مهمة التحديث | `UpdateNewsletterGraphqlJob` | `NewsletterMetadataUpdate` |
| مهمة الإنشاء/الحذف | ضمن `com.whatsapp.newsletter.editcreate`، `com.whatsapp.newsletter.delete` | `NewsletterCreate(Verified)` / `NewsletterDelete` |
| جلب الرسائل | `GetNewsletterMessagesJob`، `GetNewsletterMessagesUpdatesJob`، `GetNewsletterMyAddOnMessagesJob`، `SendNewsletterMessageJob`، `SendViewReceiptJob` | `com.whatsapp.newsletter.messages.job` |
| جلب الحالة (تحديثات القناة) | `GetNewsletterStatusesJob`، `GetNewsletterStatusUpdatesJob`، `GetStatusMyAddOnsJob` | `com.whatsapp.newsletter.status.job` |
| باني IQ | `C9EN` (باني `xmlns="newsletter"`)، `C9E2` (مجموعات قيم دور العرض / العنصر الفرعي) | القسم 6 |
| إرسال دعوة الإدارة | `C9m6` (`UserActionsNewsletterMessaging`)، `C213489Am` | القسم 5.4 |
| مخزن التفاعلات | `C12H`، `C23768ANd` ← جدول `newsletter_message_reaction` | القسم 7 |

### 1.1 معرّفات مشوَّشة أُعيد حلّها في 2.27.2.2 (found، سلاسل/ثوابت في smali؛ المعرّفات تتدوّر مع كل بناء)

| المعرّف في 2.26.41.6 | المعرّف في 2.27.2.2 | حُلّ عبر |
|--------------|--------------|-------------|
| `C0DL` (محلّل JID) / `C0DZ` (محدِّدات) | `X/0Cb` / `X/0Cj` | مُبدِّل سلسلة الخادم `"newsletter"` والسلسلة `"Identifier must be a valid number starting with non-zero"` في `0Cb`؛ `0Cj.A0a` يفحص النوع `0x15` |
| `C1Y7` (JID) | `X/1wG` | سلسلة الخادم `"newsletter"`، النوع `0x15` |
| `Message` (`C30628DTw`) | `X/DAz` | ثوابت `NEWSLETTER_*_FIELD_NUMBER` (القسمان 5.1 و6) |
| `NewsletterAdminInviteMessage` (`C30596DSq`) | `D9A` | `name_map.json` الخاص بمستخرج البروتو |
| `NewsletterFollowerInviteMessage` (`C30585DSf`) | `C0188D8c` | نفسه |
| `FutureProofMessage` (`BD2`) | `C0243DAf` | نفسه |
| `C9m6` `UserActionsNewsletterMessaging` (إرسال دعوة الإدارة) | `X/3Aw` | سلسلة السجل `userActionSendNewsletterAdminInviteMessages`، وسم نوع الرسالة `0x5e` = 94 (بلا تغيير) |
| دور السلك `C9U4` | `X/BXY` | السلاسل `ADMIN GUEST OWNER SUBSCRIBER` |
| `state.type` `C9UA` | `X/BXf` | `ACTIVE DELETED GEOSUSPENDED NON_EXISTING SUSPENDED` |
| `verification` `EnumC216369Tx` | `X/BXP` | `UNVERIFIED VERIFIED`؛ مُشار إليه من محلّل `thread_metadata` ‏`X/B06` |
| `verification_source` `EnumC216219Ti` | `X/BX9` | `LEGACY_MANUAL_REVIEW META_VERIFIED_SUBSCRIPTION` |
| `reaction_codes` `C9U3` | `X/BXX` | `ALL BASIC BLOCKLIST NONE` |
| `settings[].type` `EnumC216349Tv` | `X/BXN` | `MUTE_ADMIN_ACTIVITY MUTE_FOLLOWER_ACTIVITY` |
| حالة التنفيذ المحلية `C9T2` / مصدر التوثيق `C9T1` / إعداد التفاعل `C9TA` | `X/BWG` / `X/BWF` / `X/BWT` | `NOT_ENFORCED SUSPENDED GEOSUSPENDED` / `UNKNOWN_VERIFICATION_SOURCE ...` / `DEFAULT ALL NONE BLOCKLIST` (نفس ترتيب الأرقام الترتيبية) |
| تعداد إجراء دعوة الإدارة `EnumC215899Sc` | `X/2qZ` | `NOT_SUPPORTED INVITE ACCEPT_INVITE REVOKE DISMISS` |
| سلسلة استجابة `xwa2_newsletter` ‏`C208048tR`... | `X/B0B` (العقدة)، `X/B06` (`thread_metadata`) | الحرف `"xwa2_newsletter"`، أسماء الحقول `creation_time ... wamo_sub` |

يوجد تعداد توثيق ثانٍ `X/BXJ` (`UNCONFIRMED UNVERIFIED VERIFIED`)؛ محلّل `thread_metadata` يشير إلى `X/BXP` لا `X/BXJ`، فـ `UNCONFIRMED` ليست قيمة خاصة بالنشرات (found بالنسبة لمرجع المحلّل؛ ما تخدمه `BXJ`: unknown). لم يُعَد حلّها في 2.27.2.2: ‏`C2130898y`، `C9U5`، `C9EN`، `C9E2`، `X/RunnableC24381AnW`، `C12H`، `C23768ANd` (تحتفظ بمعرّفاتها في 2.26.41.6).

---

## 2. JID والنطاق (domain)

### 2.1 التحليل (found، `C0DL.A03`)

```java
// X.0DL (C0DL)
public C1Y7 A03(String str, String str2) throws C09B {
    String strTrim = str.trim();
    if (strTrim.isEmpty() || "0".equals(strTrim) || strTrim.indexOf("0") == 0)
        throw new C09B("Identifier must be a valid number starting with non-zero");
    if (!"newsletter".equals(str2)) throw new C09B(...);
    // cache lookup/insert, returns C1Y7(str)
}
```

تُعيد `C1Y7.getServer()` السلسلة الحرفية `"newsletter"`؛ وتُعيد `getType()` القيمة `21`. نفس قاعدة "الرقم المعرّف بلا صفر بادئ" المطبقة على أنواع JID الأخرى متعددة الأطراف (المجموعات، قوائم البث — انظر [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §2.1). موجِّه JID العام `C0DZ.A01` ينتقل إلى `C1Y7.A03.A02(str)` كحالته الافتراضية عندما تكون السلسلة ليست أحد الأفراد المعروفين (singleton)، ولا `UserJid`، ولا `GroupJid` — أي أن `@newsletter` هو النطاق الافتراضي (fallback) في ذلك المحلّل (found).

### 2.2 الانتماء لمجموعة الأنواع (found، `C0DZ.java`)

```java
public static boolean A0a(Jid jid) { return jid != null && jid.getType() == 21; }   // isNewsletter
public static boolean A0M(Jid jid) {
    int type = jid.getType();
    return type==0||type==1||type==18||type==22||type==3||type==7||type==21||type==26||type==28;
}
```
`A0a` هو المحدِّد المخصص للنشرات. أما `A0M` فيجمع النوع 21 مع المجموعات (18/22)، قوائم البث (3)، المجموعة الكبرى/community (7) وأنواع أخرى في مجموعة أوسع "قادرة على المشاركين المتعددين" (الهدف الدقيق من هذا التجميع غير مُتابَع بالكامل؛ مُستنتَج أنه يتحكم في بنية مشاركين/جلسات مشتركة).

---

## 3. المتابعة / إلغاء المتابعة

المتابعة **ليست** اشتراكًا عبر stanza؛ بل هي عملية تحويل (mutation) عبر `w:mex`، والدور المحلي (`C9U5`) يتبدّل بين `GUEST` و`SUBSCRIBED`.

| العملية | doc_id | المتغيرات (found) |
|-----------|--------|--------------------|
| `NewsletterJoin` | `24658527423838739` | `entry_point`، `record`، `recipient_account_id`، `sessions`، `jid`، `fetch_and_validate_vname`، `call_offer`، `request_bottom_sheet_fragment` |
| `NewsletterLeave` | `25758579043742316` | نفس شكل `NewsletterJoin` تمامًا |

كلا الـ doc_id بلا تغيير في 2.27.2.2 (found، الأصل `whatsapp-android-mex_client_persist_ids.json`). يُبنى كلاهما بواسطة نفس الصف، `X/RunnableC24381AnW.java` (found، معرّف 2.26.41.6؛ لم يُعَد حلّه في 2.27.2.2). مجموعة المتغيرات المشتركة (`entry_point`، `call_offer`، `request_bottom_sheet_fragment`) تشير إلى أن المتابعة/إلغاء المتابعة يعيدان استخدام غلاف تحويل عام لـ "إجراء محادثة" (chat action) يُستخدم أيضًا للمكالمات والإجراءات المُطلَقة من الورقة السفلية (bottom sheet) في أماكن أخرى من التطبيق (inferred).

تحولات الدور المحلي على كائن `C2130898y` ("NewsletterInfo"):

| المساعد (Helper) | الشرط | المعنى |
|--------|-----------|---------|
| `A0p()` | `!muted && role==ADMIN` | مشرف |
| `A0q()` | `!muted && (role==ADMIN \|\| role==OWNER)` | مشرف أو مالك |
| `A0r()` | `role==SUBSCRIBED` | يتابع |
| `A0s()` | `role==GUEST` | لا يتابع (يُستخدم لإجبار `fetch_viewer_metadata=true` عند تحديث البيانات الوصفية — found في `BaseMetadataNewsletterGraphqlJob`) |
| `A0u()` | `!muted && role==OWNER` | مالك |

سلسلة خطأ واجهة المستخدم عند فشل المتابعة: `str1c0d` "Couldn't follow channel"، `str1c0e` "Couldn't follow channel. Check your device's internet connection and try again." (found، `res/values/strings.xml`). (2.27.2.2: النصوص نفسها موجودة، وأسماء الموارد صارت `APKTOOL_RENAMED_0x...` في شجرة apktool، وتوجد سلسلة مطابقة لإلغاء المتابعة "Couldn't unfollow channel. Check your device's internet connection and try again."؛ لم تُدرَج في تمرير 2.26.41.6.)

---

## 4. الأدوار

يوجد تعدادان متوازيان للأدوار: تعداد محلي محفوظ، وتعداد سلسلة نصية على السلك يُستخدم في متغيرات/استجابات GraphQL.

### 4.1 الدور المحلي (found، `C9U5`)

```java
GUEST=0 (A03), SUBSCRIBED=1 (A05), ADMIN=2 (A02), OWNER=3 (A04)
```
تُحوِّل `C9U5.A00()` الترتيب (ordinal) إلى رتبة أولوية: GUEST←4، SUBSCRIBED←3، ADMIN←2، OWNER←1 (الأقل = الأكثر امتيازًا؛ الهدف — ترتيب فرز قوائم الإدارة — inferred).

### 4.2 الدور على السلك (found، `C9U4`، `serverValue` = اسم العنصر في التعداد)

```
UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER
```
يُستخدم كقيمة سمة `view_role` على العنصر الفرعي `smax:any` في طلبات IQ الخاصة بـ XMPP للنشرات (القسم 6)، وكقيمة `viewer_metadata.role` في GraphQL (القسم 8).

### 4.3 الصلاحيات ونقل الإدارة

| الإجراء | عملية GraphQL | doc_id |
|--------|-----------|--------|
| دعوة مستخدم كمشرف | `NewsletterAdminInvite` | `26278681041745438` |
| إلغاء دعوة إدارة معلّقة | `NewsletterAdminInviteRevoke` | `24369392486051948` |
| قبول دعوة إدارة | `NewsletterAcceptAdminInvite` | `24934958956134858` |
| تنزيل رتبة مشرف | `NewsletterAdminDemote` | `25054538847517281` |
| نقل الملكية | `NewsletterChangeOwner` | `24737692515842078` |
| جلب دفعة من ملفات تعريف المشرفين | `NewsletterAdminProfilesQuery` | `28089989690595314` |
| تحديث ملف تعريف المشرف (الاسم/الصورة) | `NewsletterAdminProfileUpdate` | `25959584293627630` |
| البيانات الوصفية الكاملة للإدارة (حقول خاصة بالمشرفين فقط) | `NewsletterAdminMetadataQuery` | `26882701001369256` |
| بوابة الصلاحيات (Capabilities gate) | `NewslettersAdminCapabilitiesQuery` | `27579307995002556` |

تعداد إجراءات تدفق دعوة الإدارة (found، `EnumC215899Sc`، يُستخدم من قِبل `AdminInviteErrorDialog`): `NOT_SUPPORTED=0`، `INVITE=1`، `ACCEPT_INVITE=2`، `REVOKE=3`، `DISMISS=4`. (2.27.2.2: نفس الأسماء الخمسة في `X/2qZ`؛ لم تُعَد قراءة الأرقام الترتيبية. كل doc_ids التسعة في الجدول أعلاه بلا تغيير في 2.27.2.2.)

سلاسل خطأ واجهة المستخدم (found): `str0095` "Couldn't accept the admin invite. Please try again."، `str106c`/`str2bed` "Couldn't transfer ownership. Please try again(.)/ later."، `str2300`/`str2abd` "Channel admin invite"، `str22fb` "Invite %s as admin?"، `str2bd8` "Invite as channel admin". (2.27.2.2: النصوص الستة كلها لا تزال موجودة، وأسماء الموارد `APKTOOL_RENAMED_0x...`.)

---

## 5. دعوة الإدارة — رسالة بين عميل وعميل، لا GraphQL فقط

تملك تجربة دعوة الإدارة آليتين **منفصلتين** تعملان معًا: عملية تحويل عبر MEX (`NewsletterAdminInvite`، منح من جانب الخادم)، و**رسالة** عادية ثنائية (1:1) مشفرة من طرف إلى طرف تحمل حمولة الدعوة إلى المدعو، مبنيّة بشكل مستقل عن MEX.

### 5.1 البروتو (found، يؤكد ويوسّع المادة الأولية في `Messages/newsletterAdminInviteMessage`)

`Message.newsletterAdminInviteMessage` — الحقل **78** في `Message` (`C30628DTw`)، من النوع `NewsletterAdminInviteMessage` (مشوَّش إلى `C30596DSq` في 2.26.41.6؛ ثوابت JADX على الصف نفسه، وليس رقم الحقل على `Message`، إذ لم يكن ثابت حقل دعوة الإدارة ضمن المجموعة المستخرجة بـ grep — الحقل 78 يطابق مرجعًا سابقًا في WAProto.proto، ويتأكد بشكل مستقل من تطابق جميع الحقول الأخرى أدناه بدقة):

| الحقل | الرقم | النوع |
|-------|-------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `inviteExpiration` | **5** | int64 |
| `contextInfo` | **6** | `ContextInfo` |

(2.27.2.2: `Message` هي `X/DAz`؛ و`NEWSLETTER_ADMIN_INVITE_MESSAGE_FIELD_NUMBER` = `0x4e` = 78 تُقرأ الآن مباشرة من الصف، ما يُغلق التحفظ "ليست ضمن المجموعة المفحوصة بـ grep" أعلاه؛ الرسالة الفرعية `D9A`، الحقول 1-6 مطابقة في `whatsapp-deobfuscated.proto`، ومقارنة البروتو بين 2.26.49.6 و2.27.2.2 لا تُظهر أي تغيير في رسائل النشرات.)

ثوابت أرقام الحقول المؤكَّدة `CAPTION_FIELD_NUMBER=4`، `CONTEXT_INFO_FIELD_NUMBER=6`، `INVITE_EXPIRATION_FIELD_NUMBER=5`، `JPEG_THUMBNAIL_FIELD_NUMBER=3`، `NEWSLETTER_JID_FIELD_NUMBER=1`، `NEWSLETTER_NAME_FIELD_NUMBER=2` مقروءة مباشرة من `C30596DSq` (found) — تطابق خريطة حقول سابقة تمامًا لهذا الإصدار.

### 5.2 مسار الإرسال (found، `C9m6` = `UserActionsNewsletterMessaging`)

```java
public final void A00(Context context, C1Y7 c1y7, String name, String caption, HashMap userJidToExpiration) {
    byte[] thumbnail = A01(context, c1y7);           // JPEG of the channel picture, quality 80
    for (entry in userJidToExpiration) {
        C213489Am item = new C213489Am(..., 94, ...); // message-type tag 94
        item.A01 = c1y7;          // newsletterJid
        item.A03 = name;          // newsletterName
        item.A00 = entry.value;   // inviteExpiration
        item.A02 = caption;
        item.A0O(thumbnail, false);
        // enqueued as a normal E2E message to the invitee's UserJid
    }
}
```
سطر السجل: `"UserActionsNewsletterMessaging/userActionSendNewsletterAdminInviteMessages"`. (2.27.2.2: سلسلة السجل في `X/3Aw`، ووسم نوع الرسالة لا يزال `0x5e` = 94؛ وتوجد سلسلة سجل موازية `UserActionsNewsletterMessaging/userActionSendNewsletterFollowerInviteMessages` في `X/3eP`، أي أن رسالة دعوة المتابعين (القسم 6.1) لها مسار إرسال خاص بها، found كسلسلة فقط، لم يُتابَع التدفق، ولم تُدرَج في تمرير 2.26.41.6.) تُرسَل رسالة واحدة لكل مدعو، تحمل كل منها طابع انتهاء صلاحية خاصًا بها — أي أن الدعوة هي **رسالة مشفرة من طرف إلى طرف لكل مستقبل**، في حين أن عملية `NewsletterAdminInvite` عبر MEX (من جانب الخادم) هي سجل المنح الرسمي (العلاقة بين المسارين مُستنتَجة؛ كلاهما موجود في الكود، والترتيب/التبعية بينهما غير مُتابَع).

### 5.3 القبول

يستدعي عميل المدعو `NewsletterAcceptAdminInvite` (MEX). يحمل طلبه بالفعل مجموعة متغيرات جلب البيانات الوصفية الكاملة (`fetch_followers_count`، `fetch_state`، `fetch_verification`، `fetch_viewer_metadata`، …) — أي أن قبول الدعوة وإعادة جلب بيانات القناة الوصفية يحدثان في جولة طلب/استجابة واحدة (found، المتغيرات من `X/AbstractC23610Aaw.java`).

---

## 6. رسائل النشرات الأخرى: دعوة المتابعين، ملف تعريف المشرف، المجدولة

### 6.1 `newsletterFollowerInviteMessage` / `newsletterFollowerInviteMessageV2`

مؤكَّد في 2.26.41.6 تمامًا كما تنص المادة الأولية، وأُعيد التحقق منه هنا بشكل مستقل: كلا حقلَي `Message` موجودان (`NEWSLETTER_FOLLOWER_INVITE_MESSAGE_FIELD_NUMBER` = **108**، `NEWSLETTER_FOLLOWER_INVITE_MESSAGE_V2_FIELD_NUMBER` = **113**، كلاهما found كثابتَين مسمّيَين على `C30628DTw`)، و**كلاهما يشير إلى نفس نوع الرسالة الفرعية**، `C30585DSf`:

| الحقل | الرقم | النوع |
|-------|-------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `contextInfo` | **5** | `ContextInfo` |

(2.27.2.2: الثوابت `0x6c` = 108 و`0x71` = 113 على `X/DAz`، وكلاهما لا يزال نوعًا واحدًا، `C0188D8c`، الحقول 1-5 بلا تغيير.)

سبب وجود رقمَي حقل لنوع واحد لا يزال **unknown** — لم يُعثر على انقسام سلوكي على مستوى جافا في هذا التمرير أيضًا (متوافق مع نتيجة سابقة).

### 6.2 `newsletterAdminProfileMessage` / `newsletterAdminProfileStatusMessage` / `newsletterScheduledMessage`

الثلاثة مؤكَّدون كثوابت مسمّاة على `C30628DTw` (`NEWSLETTER_ADMIN_PROFILE_MESSAGE_FIELD_NUMBER` = **116**، `NEWSLETTER_ADMIN_PROFILE_STATUS_MESSAGE_FIELD_NUMBER` = **126**، `NEWSLETTER_SCHEDULED_MESSAGE_FIELD_NUMBER` = **132**)، وجميعها الثلاثة تشير إلى نفس نوع الغلاف العام ذي الحقل الواحد، `BD2` (= `FutureProofMessage`):

```java
public final class BD2 { public C30628DTw message_; }   // field "message", number 1, type Message (recursive)
```

(2.27.2.2: الثوابت `0x74` = 116 و`0x7e` = 126 و`0x84` = 132 على `X/DAz`، وكلها الثلاثة لا تزال من النوع `FutureProofMessage` = `C0243DAf` في البروتو المستخرج.)

لا يوجد صف عرض/تحقق (render/validator) خاص بأي من الثلاثة (found، يطابق ملاحظة سابقة لـ `newsletterAdminProfileMessage` و`newsletterScheduledMessage`). يملك `newsletterScheduledMessage` سطح عرض مخصّصًا غير مرتبط بالبروتو: الجدول المحلي `newsletter_scheduled_message` (`chat_row_id`، `scheduled_server_id`، مفهرس بشكل فريد) والعنصر الفرعي للـ IQ على السلك `<scheduled_messages/>` (القسم 6.3) — *ميزة* الجدولة حقيقية ومُتابَعة؛ فقط حقل البروتو `Message.newsletterScheduledMessage` نفسه يبقى غلافًا غير موسَّع.

### 6.3 الجداول المحلية ذات الصلة

`newsletter_scheduled_message`، `newsletter_admin_profile` (`chat_row_id`، `admin_profile_id`، `timestamp`) تدعمان `NewsletterAdminProfilesQuery`/`NewsletterAdminProfileUpdate` وواجهة الجدولة على التوالي (found، `C0SG.java`، `C0S3.java`).

---

## 7. منشورات القناة: الجلب، الإرسال، التفاعلات، عدادات المشاهدة

### 7.1 مساحة اسم IQ لـ XMPP: `newsletter` (found، `C9EN`)

يستخدم جلب المحتوى وعدد قليل من إجراءات الكتابة مساحة اسم IQ مخصصة، منفصلة عن MEX:

```xml
<iq xmlns="newsletter" type="get" to="<jid>@newsletter" id="…">
  <messages count="N">
    <smax:any type="jid" jid="<jid>@newsletter" view_role="admin|guest|owner|subscriber"/>
    <before count="N"/> <!-- or <after count="N"/> -->
  </messages>
</iq>
```

| العنصر الفرعي | المُنشِئ (Constructor) | الغرض |
|---------------|-------------|------|
| `<messages count/>` + `<before>`/`<after>` | `C9EN(C9EB, C9E2, id, count)` | تقسيم منشورات القناة إلى صفحات |
| `<message_updates count since/>` | `C9EN(C1Y7, C9E8, Long, id, count)` | مزامنة تفاضلية للمنشورات المعدَّلة/المحذوفة |
| `<statuses count/>` | `C9EN(C9E9, C9E2, id, count)` | جلب حالة/تحديث القناة |
| `<status_updates count since/>` | `C9EN(C1Y7, C9EA, Long, id, count)` | مزامنة تفاضلية لمنشورات الحالة |
| `<scheduled_messages count/>` | `C9EN(C1Y7, C31085Dfd, id, count)` | المنشورات المجدولة المعلّقة |
| `<question_responses server_id count/>` (عادي ومع `type="status"`) | `C9EN(...)` | إجابات استبيان/سؤال على منشور |
| `<my_question_responses server_id/>` | `C9EN(C1Y7, String, long)` | إجابات المستدعي الخاصة |
| `<my_addons type="status" limit jid/>` | `C9EN(C1Y7, String, int, long)` | تفاعلات/إضافات المستدعي الخاصة |
| `<live_updates/>` (`type="set"`) | `C9EN(C1Y7, String)` | الاشتراك في البث المباشر لقناة |

(2.27.2.2: حروف العناصر الفرعية `messages` و`message_updates` و`statuses`/`status_updates` و`scheduled_messages` و`question_responses` و`my_question_responses` و`my_addons` و`live_updates` والسمة `view_role` كلها لا تزال موجودة في smali؛ معرّفات الباني `C9EN`/`C9E2` لم تُعَد حلّها، وأشكال العناصر لم تُعَد قراءتها.)

تحمل سمة `view_role` على `smax:any` سلسلة دور المستدعي الخاصة (`C9U4`) (مشرف/ضيف/مالك/مشترك) مع كل طلب IQ لجلب المحتوى — يبدو أن الخادم يتحكم في محتوى الاستجابة (مثل الحقول الخاصة بالمشرفين فقط) على مستوى كل طلب، لا عبر حالة الجلسة فقط (inferred).

### 7.2 الإرسال (found، `SendNewsletterMessageJob`) وإيصالات المشاهدة

يعيد النشر في القناة استخدام خط أنابيب الإرسال القياسي (غير مُفصَّل أكثر هنا؛ تلفّ المهمة آلية stanza `<message>` العادية). مشاهدة منشور فعل صريح ومنفصل عن إيصالات التسليم/القراءة:

```java
// com.whatsapp.newsletter.messages.job.SendViewReceiptJob
<receipt to="<jid>@newsletter" id="…" type="view">
  <list><item server_id="…"/> …</list>
</receipt>
```
يجمع إيصال `view` واحد عدة معرفات رسائل من الخادم في دفعة واحدة. هذه هي الآلية التي تُغذّي **عداد المشاهدة** لكل منشور الظاهر في واجهة القناة (found؛ العداد نفسه مُجمَّع من جانب الخادم — العميل يُرسل التقرير فقط، ولا يقرأ عددًا عبر هذا الـ IQ أبدًا).

### 7.3 التفاعلات (found)

التفاعلات على منشورات القناة **مُجمَّعة، وليست مُسنَدة** في التخزين المحلي:

```sql
CREATE UNIQUE INDEX newsletter_message_reaction_index
  ON newsletter_message_reaction (message_row_id, reaction);
-- columns include: reaction, reaction_count
```
أي سطر واحد لكل زوج `(رسالة، إيموجي)` مع عدّاد جارٍ، لا سطر واحد لكل مستخدم متفاعل — بما يطابق واجهة القناة التي تعرض عددًا إجماليًا لكل إيموجي بدلًا من قائمة المتفاعلين كما في المستخدمين العاديين. يحتفظ `newsletter_my_reaction_orphan_message` (`chat_row_id`، `server_message_id`، مفهرس بشكل فريد) بتفاعل المستدعي **الخاص** عندما يصل قبل المنشور الذي يستهدفه، لتسويته بعد وصول المنشور.

تظهر هوية المتفاعلين فقط للمشرفين، عبر استعلام MEX مخصص:

| العملية | doc_id | المتغيرات |
|-----------|--------|-----------|
| `NewsletterReactionSendersList` | `25219734117717032` | `server_id` |

سياسة التفاعل قابلة للتهيئة لكل قناة (القسم 8.2، `reaction_codes`): `ALL`، `BASIC`، `BLOCKLIST`، `NONE` (سلاسل نصية على السلك، انظر `C9U3`/`C9TA` أدناه؛ 2.27.2.2: ‏`X/BXX` / `X/BWT`، نفس القيم).

### 7.4 عدادات المتابعين / المشاهدة في البيانات الوصفية

تُعاد `thread_metadata.followers_count` كجزء من `NewsletterMetadata` (القسم 8.1). توجد أيضًا عملية مُقسَّمة إلى صفحات مخصصة:

| العملية | doc_id | المتغيرات |
|-----------|--------|-----------|
| `NewsletterFollowers` | `25646542368289354` | `newsletter_id`، `count` |

عدادات المشاهدة لكل منشور لا تُعاد عبر عملية مستقلة موثَّقة في هذا التمرير؛ يُستنتَج أنها تعيش داخل البيانات الوصفية لكل رسالة ضمن استجابة IQ `messages`/`message_updates` (القسم 7.1)، التي لم تُوسَّع أكثر هنا (اسم الحقل الدقيق unknown).

---

## 8. بيانات القناة الوصفية (شكل استجابة GraphQL)

### 8.1 استجابة `NewsletterMetadata` (found، السلسلة `C208048tR → C208038tQ → C208028tP`، عقدة GraphQL `xwa2_newsletter`)

معرّف doc_id في Android للعملية: ‏`NewsletterMetadata` = `26629010453445271` (found، `whatsapp-android-mex_client_persist_ids.json`؛ مطابق في 2.26.41.6 و2.26.45.10 و2.26.49.6 و2.27.2.2؛ لم يسجّله تمرير 2.26.41.6). 2.27.2.2: الحرف الدلالي للعقدة `xwa2_newsletter` في `X/B0B`، وحقول `thread_metadata` في `X/B06` بنفس الأسماء (`creation_time`، `description`، `followers_count`، `handle`، `invite`، `name`، `picture`، `pinned_messages`، `preview`، `settings`، `verification`، `verification_source`، `wamo_sub`)؛ والحرفان `refresh_after_interval_sec` و`wamo_sub_status` لا يزالان موجودين أيضًا.

```
xwa2_newsletter {
  id
  refresh_after_interval_sec
  state { type }                                    // C9UA
  status_metadata { last_status_sent_time, last_status_server_id }
  thread_metadata {
    creation_time
    description { text, id }
    followers_count
    handle
    invite                                           // invite code / link token
    name { text, id }
    picture { direct_path, type, url, id }
    pinned_messages[]
    preview
    settings { reaction_codes { value } }            // C9U3
    verification                                     // EnumC216369Tx
    verification_source                              // EnumC216219Ti
    wamo_sub { plan_id }
  }
  viewer_metadata {
    role                                             // C9U4
    settings[]                                       // { type, value } = EnumC216349Tv / EnumC216359Tw
    wamo_sub_status                                  // EnumC216229Tj
  }
}
```

### 8.2 التعدادات (found)

| التعداد | القيم (سلاسل `server-value` حيثما تنطبق) |
|------|---|
| `state.type` (`C9UA`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `ACTIVE`، `DELETED`، `GEOSUSPENDED`، `NON_EXISTING`، `SUSPENDED` |
| `verification` (`EnumC216369Tx`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `UNVERIFIED`، `VERIFIED` |
| `verification_source` (`EnumC216219Ti`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `LEGACY_MANUAL_REVIEW`، `META_VERIFIED_SUBSCRIPTION` |
| `viewer_metadata.role` (`C9U4`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `ADMIN`، `GUEST`، `OWNER`، `SUBSCRIBER` |
| `wamo_sub_status` (`EnumC216229Tj`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `ACTIVE`، `INACTIVE` |
| `settings[].type` (`EnumC216349Tv`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `MUTE_ADMIN_ACTIVITY`، `MUTE_FOLLOWER_ACTIVITY` |
| `settings[].value` (`EnumC216359Tw`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `OFF`، `ON` |
| `reaction_codes.value` (`C9U3`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`، `ALL`، `BASIC`، `BLOCKLIST`، `NONE` |

(2.27.2.2: كل مجموعات قيم تعدادات السلك أعلاه أُعيدت قراءتها بلا تغيير في `X/BXf` و`X/BXP` و`X/BX9` و`X/BXY` و`X/BXN` و`X/BXX`؛ المعرّفات في القسم 1.1.)

انعكاسات محلية على `C2130898y` ("NewsletterInfo"): حالة التوثيق `EnumC216079Su` (`NOT_VERIFIED=0`، `VERIFIED=1`)، مصدر التوثيق `C9T1` (`UNKNOWN_VERIFICATION_SOURCE=0`، `META_VERIFIED_SUBSCRIPTION=1`، `LEGACY_MANUAL_REVIEW=2`)، حالة التنفيذ (enforcement) `C9T2` (`NOT_ENFORCED`، `SUSPENDED`، `GEOSUSPENDED` — مقيَّدة القراءة خلف العلم **3877** في `A0w`/`A0x`)، الحالة المحلية "النشطة" `C9T3` (`NOT_SET`، `INACTIVE`، `ACTIVE`)، تقدّم الترحيل/الإنشاء `C9T9` (`NOT_STARTED`، `IN_PROGRESS`، `FAILED`، `COMPLETED`)، ظهور الدليل (directory visibility) `EnumC216039Sq` (`PUBLIC`، `PRIVATE`)، وإعداد التفاعل المحلي `C9TA` (`DEFAULT=0`←سلك `"BASIC"`، `ALL=1`←`"ALL"`، `NONE=2`←`"NONE"`، `BLOCKLIST=3`←`"BLOCKLIST"` — التخطيط مقروء من `UpdateNewsletterGraphqlJob.A0M`).

### 8.3 التحديث (found، `UpdateNewsletterGraphqlJob` ← `NewsletterMetadataUpdate`)

```js
// GraphQl input built for doc_id 27150690864552229
updates: {
  description?: string,   // "" clears
  name?: string,
  picture?: base64,        // "" clears
  admin_profiles_enabled?: { settings: { admin_profiles_enabled, reaction_codes: { value: "ALL"|"BASIC"|"NONE"|"BLOCKLIST" } } }
}
newsletter_id: <jid>
fetch_image: true, fetch_preview: true, fetch_name: true,
fetch_viewer_metadata / fetch_state / fetch_verification / fetch_followers_count: <bool, usually mirrors viewer role>
```

### 8.4 سلاسل واجهة المستخدم للتوثيق (found)

`str136f` "New verified channel"، `str2be2`/`str2be3` "Create verified channel"/أيقونة، `str2c51` "Verified channels"، `str2c78` "Your verified badge will be removed from this channel. Your Meta Verified subscription will remain active."، `str2ca9` "Sorry, you cannot change the name of a verified channel from the app. Please contact customer support for assistance." (تغيّر في 2.27.2.2: الصياغة الآن "You can't change the name of a verified channel from the app. Please contact customer support for assistance."؛ والسلاسل الأخرى في هذه الفقرة بلا تغيير) — أي أن القنوات الموثَّقة تملك اسمًا غير قابل للتغيير يُفرَض من جانب الخادم (واجهة مستخدم من جانب العميل فقط؛ جانب التنفيذ unknown).

### 8.5 ترحيل القنوات إلى المحادثات (Channels-in-Chats) (2.27.2.2؛ للمستهلك والأعمال؛ ساكن، research archive `Etc/dev-beta-features-2.27.2.2`)

تنقل الحزمة `com.whatsapp.newsletter.migration` (المستودع، المُرحِّل التلقائي، الوجهات وجالبات اللقطات، `NewsletterMigrationReviewActivity`، `NewsletterMigrationMovedBottomSheet`، `NewsletterMigrationChannelIdentityView`) القنوات المتابَعة من تبويب التحديثات إلى مجلد القنوات في المحادثات. الأدلة لـ 2.27.2.2:

| البند | القيمة | المستوى |
|------|-------|------|
| عملية الخلفية `NewsletterMigrationDestinationsQuery` | doc_id ‏`38792056207107698` (كتالوج www، `whatsapp-android-www_client_persist_ids.json`، منذ 2.26.41.6، موجود في 2.27.2.2)؛ العقدة `xwa_newsletter_migration_destinations`، الحقول `followed_newsletter_ids` و`administered_newsletter_ids`، الوجهة `ARCHIVE`/الوارد | found (doc_id)، found (الحقول وفق research archive) |
| الحقل **104** في `SyncActionValue` ‏`channelsFolderChatPreferenceAction` (`PV2`، في Business ‏`Ez5`) | جديد في 2.27.2.2؛ رسالة فرعية واحدة، الحقل 1 `preference` تعداد `CHANNELS_FOLDER_CHAT_PREFERENCE_UNKNOWN`=0، `_FOLDER_ONLY`=1، `_ALL_CHATS`=2؛ اسم السلك `channels_folder_chat_preference`، المجموعة `regular_low`؛ الفهرس `[wire name, chat JID]` | أسماء الحقل/التعداد found؛ معنى FOLDER_ONLY مقابل ALL_CHATS inferred |
| القيمة المنطقية `channelsFolder` (الحقل **4**) في الرسالة الفرعية لقدرات الجهاز `newsletterChatsMigration` (`SyncActionValue.deviceCapabilities`=54 / `deviceCapabilitiesV2`=92، الحقل الفرعي 11) | الجهاز المرافق يتبع قيمة الجهاز الأساسي (سجل `NewsletterMigrationCapability/followPrimary`)؛ الغرض inferred | الحقل found، الغرض inferred |
| سلاسل آلة حالة العميل (`NewsletterMigrationMovedBottomSheet`) | `channels_folder`، `chats_review`، `chats_countdown_final_day`، `countdown_final_day`، `migration_complete`، `chats_rollback`، `rolled_back`؛ المُرحِّل التلقائي يسجّل `migrated ... to archive / to inbox` | found |
| البوابة | AB ‏**37159** (`0x9127`) صحيح و AB ‏**37161** (`0x9129`) خاطئ، إضافةً إلى شرط مسبق `Function0` (المحتوى غير معروف)؛ كلا الخاصيتين افتراضيهما false، فالميزة معطّلة افتراضيًا؛ AB ‏**38695** (`0x9727`، الافتراضي false) يختار فقط متغيرًا نصيًا لورقة "moved" وليس البوابة الرئيسية | found (الخاصيات، القيم الافتراضية)؛ أثر الشرط المسبق unknown |
| تفضيل تنقيح | `newsletter_chats_migration_debug_master_forced` (قائمة الواصفات؛ الدلالة غير معروفة) | found (سلسلة)، unknown (الدلالة) |

حالة الطرح من جانب الخادم unknown؛ لم يُشغَّل شيء مباشرةً.

---

## 9. عمليات GraphQL / MEX الخاصة بالنشرات (doc_ids)

جميع doc_ids أدناه أُعيد التحقق منها بشكل مستقل لهذا الإصدار مقابل `assets/whatsapp-android-mex_client_persist_ids.json` داخل `WhatsApp_2.26.41.6.apk` (found — doc_ids إدخالات أصول (asset) ثابتة، غير مشوَّشة، ومستقرة عبر مقارنة الإصدارات التي جُرِّبت هنا). توجد 46 عملية `Newsletter*` في ذلك الأصل إجمالًا؛ هذه هي العمليات غير المُفصَّلة في مكان آخر من هذا التقرير. (تغيّر في 2.27.2.2: الأصل نفسه في 2.27.2.2 (260 عملية إجمالًا) يضم 48 عملية من هذا النوع؛ منذ 2.26.41.6 أُضيفت عمليتان في 2.26.45.10، ‏`NewsletterCounterIncrement` ‏`28362058140139120` و`NewsletterCounterDecrement` ‏`29649372531322040` (الغرض inferred من الأسماء)، وتدوّرت ثلاثة doc_ids في 2.26.45.10 ولم تتحرك منذئذٍ: ‏`NewsletterBlockUser` الآن `28321960174148005`، و`NewsletterQuestionResponseStateUpdate` الآن `28955984354029416`، و`NewsletterRecommended` الآن `29094080403564923`. كل doc_id آخر في الأقسام 3 و4.3 و7 و8 وهذا الجدول مطابق بايتًا ببايت في 2.27.2.2؛ القيم الثلاث المصحَّحة موضحة أدناه.)

| العملية | doc_id | الغرض (مُستنتَج من الاسم/المتغيرات) |
|-----------|--------|------------------------------------------|
| `NewsletterCreate` | `27009199332109318` | إنشاء قناة |
| `NewsletterCreateVerified` | `27777918425146464` | إنشاء قناة موثَّقة مسبقًا (حسابات مميَّزة) |
| `NewsletterDelete` | `31838460859131915` | حذف قناة |
| `NewsletterUpdateVerification` | `27133493439664458` | طلب/تحديث حالة التوثيق |
| `NewsletterHide` / `NewsletterUnhide` | `25033614912931367` / `24551592861177484` | تبديل ظهور الدليل (العداد المحلي `EnumC216039Sq`) |
| `NewsletterFollowing` | `26856957210673444` | قائمة القنوات التي يتابعها الحساب |
| `NewsletterDirectoryList` / `Search` / `CategoryPreview` | `27480627564903390` / `27887355094203575` / `27432651036395658` | تصفّح الدليل العام |
| `NewsletterSimilar` / `NewsletterRecommended` | `36410329795280256` / `29094080403564923` (`NewsletterRecommended` في 2.26.41.6: ‏`26638880912457992`؛ تدوّر في 2.26.45.10، ونفسه في 2.27.2.2) | الاكتشاف |
| `NewsletterInsights` | `24672564052397921` | تحليلات المالك/المشرف |
| `NewsletterPinMessages` / `NewsletterUnpinMessages` | `28521965914059511` / `37386851567568720` | إدارة تثبيت المنشورات (`message_ids`) |
| `NewsletterBlockUser` | `28321960174148005` (2.26.41.6: ‏`25106066249006236`؛ تدوّر في 2.26.45.10، ونفسه في 2.27.2.2) | حظر متابع |
| `NewsletterLogExposures` | `24606408825709914` | تيليمتري انطباعات الدليل |
| `NewsletterLinkPreviewCheck` | `24188786150796507` | التحقق من نطاقات معاينة الروابط في المنشورات |
| `NewsletterPollVoterList` | `24803802869271956` | المصوّتون في استبيان على منشور (`jid`، `vote_hash`) |
| `NewsletterQuestionResponseStateUpdate` | `28955984354029416` (2.26.41.6: ‏`24896618076668076`؛ تدوّر في 2.26.45.10، ونفسه في 2.27.2.2) | حالة إدارة الأسئلة والأجوبة |
| `NewsletterLabelAiContent` / `NewsletterLabelPaidPartnership` | `27470054215955630` / `26221505494211174` | وسم كل منشور بـ "منتج بالذكاء الاصطناعي" / "شراكة مدفوعة" |
| `NewsletterChangeWamoSub` / `Enable`/`DisableWamoSub` | `25201342542835866` / `25122474967344830` / `31916794074578680` | حالة اشتراك تحقيق الدخل (monetization) في واتساب |
| `NewsletterUserReports` / `NewsletterCreateReportAppeal` | `27149305681394065` / `27792557363683798` | الإبلاغ عن التجاوزات / الاستئناف |
| `NewsletterEnforcements` / `NewsletterEnforcementAlertStates` | `27089116857425014` / `27640745535604048` | حالة التنفيذ/التعليق (حزمة خاصة `com.whatsapp.newsletterenforcements`) |
| `NewsletterUpdateUserSetting` | `24935528202764688` | تفضيل واجهة مستخدم لكل مستخدم (مثل عدّاد تلميح منتقي جهات الاتصال) |
| `FetchNewsletterRankingFeatures` | `24742757908756088` | جلب إشارات الترتيب (الدليل/التوصية) |
| `NewsletterCounterIncrement` / `NewsletterCounterDecrement` (2.26.45.10، موجودتان في 2.27.2.2) | `28362058140139120` / `29649372531322040` | زوج عمليات عدّاد؛ الغرض inferred من الأسماء فقط (لم يُقرأ موقع استدعاء) |
| `NewsletterMetadata` | `26629010453445271` | جلب بيانات القناة الوصفية (القسم 8.1)؛ تمرير 2.26.41.6 ترك هذا المعرّف غير مسجَّل |

جميعها طلبات `w:mex` IQ (`type="get"`)، مخطط `whatsapp_mex`، وآلية النقل مؤكَّدة عبر نمط الاستدعاء المشترك `C16880is`/`TreeWithGraphQL` الملاحَظ في §5–8 (found). أشكال الاستجابة بما يتجاوز `NewsletterMetadata` في §8 لم تُوسَّع في هذا التمرير (unknown).

### 9.1 شكل طلب/استجابة `FetchNewsletter` — دليل WhatsApp **Web** Mex (دليل إضافي، found/inferred، إصدار الويب `waVersion 2.3000.1046183720`؛ لم يُعَد استنتاجه على هدف Android ‏2.26.41.6/2.26.45.10 الذي يحلّله هذا التقرير في غير ذلك)

يُغلق جزئيًا بند §15 "شكل الاستجابة الكامل لمعظم عمليات MEX بما يتجاوز `NewsletterMetadata`" — لعملية واحدة (`FetchNewsletter`)، على **WhatsApp Web**، لا Android. المصدر: `wa-spec` (`github.com/vinikjkkj/wa-spec`، `packages/mex/`)، استخراج آلي يومي لحزمة JS الحية الخاصة بـ WhatsApp Web (مصدر مصغَّر (minified) قابل للقراءة، لا bytecode مُفكَّك) — فئة دليل مختلفة عن بقية هذا التقرير (بلا APK، بلا JADX، بلا التقاط حركة شبكة من هذا الاستخراج أو من هذا التقرير). اسم العملية، و`docId`، وشكل الطلب/الاستجابة الخام تُقرأ كرموز مصدر حرفية (found)؛ أما *أنواع* كل حقل ورقي (leaf) فتُستنتَج بعملية الأنابيب (pipeline) المتعدّدة الطبقات الخاصة بها (تحويلات موضع الاستدعاء، جداول تعداد عبر الوحدات، استدلالات اتفاقية التسمية، وأداة التقاط مباشر منفصلة عند توفّرها) — انظر `Protocols/mex-graphql/info.md` و`research/2.3000.1046183720/upstream-README.md` في research archive للمنهجية.

| البند | القيمة | المستوى |
|---|---|---|
| `originalName` | `WAWebMexFetchNewsletterJobQuery` | found |
| `docId` (الويب) | `27456920720571478` | found |
| `operationKind` | `query` | found |
| `clientDocId` | غائب في هذه العملية وفي كل 205 عملية فُحصت في هذا الالتقاط | found (غياب) |
| العلاقة بـ Android | سلسلة جلب `NewsletterMetadata` الخاصة بـ Android في §8.1 (`C208048tR → C208038tQ → C208028tP`) لا تحمل أي حرف doc_id في هذا التقرير؛ وهل يستخدم عميل Android نفس هذا `docId` أو واحدًا مستقلًا لكل منصّة للجلب المكافئ أمر غير محسوم (تغيّر في أدلة 2.27.2.2: أصل Android يسرد `NewsletterMetadata` = `26629010453445271`، وهي قيمة مختلفة عن `27456920720571478` الخاصة بالويب، التي لا ترد في كتالوج Android إطلاقًا؛ أن العمليتين هما الجلب المكافئ inferred من الأسماء، ولم تُقارَن أشكال الطلب/الاستجابة) | found (المعرّفان مختلفان)، inferred (التكافؤ) |

**شكل الطلب (غير مُغطّى في أي مكان آخر من هذا التقرير، found):**

```
variables: fetch_creation_time, fetch_full_image, fetch_pinned_messages,
           fetch_status_metadata, fetch_viewer_metadata, fetch_wamo_sub, input
input: { key: string, type: enum:INVITE|JID, view_role: enum:ADMIN|GUEST|OWNER|SUBSCRIBER }
```

أي أن الجلب يُفهرَس بمفتاح هو إما رمز دعوة أو JID (يحدّد `type` أيّهما)، وأن `view_role` متغيّر يُزوَّد به المستدعي، لا حقل مُعاد فقط.

**مطابقة شكل الاستجابة مقابل تعدادات §8.2 المُستخلَصة من Android:**

| الحقل | Android (§8.2، found) | الويب `FetchNewsletter` (found/inferred) | ملاحظة |
|---|---|---|---|
| `state.type` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, DELETED, GEOSUSPENDED, NON_EXISTING, SUSPENDED` (`C9UA`) | `ACTIVE\|DELETED\|GEOSUSPENDED\|NON_EXISTING\|SUSPENDED` | مطابق باستثناء قيمة الحارس الافتراضية لـ protobuf، التي لا يمكن لمستخرج قائم على المقارنة رصدها بنيويًا (السبب inferred) |
| `verification` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, UNVERIFIED, VERIFIED` (`EnumC216369Tx`) | `UNVERIFIED\|VERIFIED` | مطابق، نفس التنبيه |
| `viewer_metadata.role` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER` (`C9U4`) | `ADMIN\|GUEST\|OWNER\|SUBSCRIBER` | مطابق، نفس التنبيه — توافق بين المنصّتين على تعداد الدور |
| `wamo_sub_status` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, INACTIVE` (`EnumC216229Tj`) | `ACTIVE\|INACTIVE` | مطابق، نفس التنبيه |
| اسم حقل عدّاد المتابعين | `thread_metadata.followers_count` (§8.1) | `subscribers_count` | **يختلف الاسم بين المنصّتين** لما يُفترَض أنه العدّاد نفسه؛ لم يُحسَم إن كان هذا اختلاف مخطط حقيقي أو اسمًا مستعارًا لكل منصّة — يُصنَّف unknown لا مفترَضًا مطابقًا |

كل مجموعة `enum:...` على جانب الويب أعلاه هي حدّ أدنى صريح (فقط القيم التي يُقارِن بها مستدعٍ ما فعليًا في الحزمة؛ research archive `info.md` قسم "الادعاءات الغامضة أو غير القابلة للحل" §3) — "أعضاء مُلاحَظون"، لا مخطط مُغلَق، نفس التنبيه الذي يطبّقه هذا التقرير على جداول تعداد Android في §8.2 نفسها.

**حدّ النطاق:** هذا يُغلق عملية واحدة (`FetchNewsletter`) من أصل 46 doc_id من نوع `Newsletter*` المُدرَجة في §9؛ وتبقى أشكال استجابة الـ 45 الأخرى غير موسَّعة، وبند §15 لا يزال ساريًا على جميعها. يُثبت التقاط الويب أن مجموعات التعداد معقولة عبر المنصّتين؛ لكنه لا يؤكّد أن صيغة سلك عميل Android مطابقة بايتًا ببايت، ولم يُجرَ أي فحص لدوران doc_id (‏`wa-spec` خط أنابيب يومي — فـ`docId` أعلاه لقطة يوم واحد، found عند وقت الالتقاط فقط). لا يمكن التحقق منه من APK لـ 2.27.2.2 ويُترك كما هو (research archive ‏`Protocols/mex-graphql`، إعادة التحقق لـ 2.27.2.2).

---

## 10. التخزين

| الجدول | الأعمدة الأساسية (found) |
|-------|----------------------|
| `newsletter` | `membership` (مفهرس)، `invite_code` (مفهرس) |
| `newsletter_message` | فريد على `(chat_row_id, server_message_id)`؛ `is_autodelete_eligible` (مفهرس) |
| `newsletter_message_reaction` | فريد على `(message_row_id, reaction)`؛ `reaction`، `reaction_count` |
| `newsletter_my_reaction_orphan_message` | فريد على `(chat_row_id, server_message_id)` — تفاعل المستدعي الخاص الواصل قبل المنشور الذي يستهدفه |
| `newsletter_admin_profile` | فريد على `(chat_row_id, admin_profile_id)`؛ `timestamp` (مفهرس) |
| `newsletter_subscribers` | مفهرس على `(chat_row_id, type_of_fetch)` |
| `newsletter_scheduled_message` | فريد على `(chat_row_id, scheduled_server_id)` |
| `newsletter_interaction` | مفهرس على `timestamp_ms` و`(newsletter_jid_row_id, timestamp_ms)` |
| `newsletter_linked_account` | مفهرس على `chat_row_id` |
| `newsletter_pinned_message` | مفهرس على `(chat_row_id, pin_timestamp_ms)` |
| `newsletter_media_clear` | فريد على `(chat_row_id, media_type)` |
| `message_newsletter_admin_invite` (2.27.2.2) | مفهرس على `newsletter_jid_row_id`؛ جدول لكل رسالة لرسالة دعوة الإدارة في القسم 5 |
| `message_newsletter_follower_invite` (2.27.2.2) | مفهرس على `newsletter_jid_row_id`؛ جدول لكل رسالة لرسالة دعوة المتابعين في القسم 6.1 |
| `message_newsletter_fts` (2.27.2.2) | جدول افتراضي FTS4، الأعمدة `content` و`fts_jid` و`fts_namespace` |

أُعيد العثور على كل الجداول/الفهارس الأحد عشر أعلاه كحروف `CREATE ... IF NOT EXISTS` في smali الإصدار 2.27.2.2 (أسماء الفهارس والأعمدة المفتاحية بلا تغيير). الصفوف الثلاثة الأخيرة لم تُدرَج في تمرير 2.26.41.6؛ ولم يُفحص هل هي جديدة في بناء لاحق (found كسلاسل، الغرض inferred من الأسماء).

يُعاد استخدام البنية التحتية المشتركة للمحادثة (`chat`/`chat_view`، أعمدة `message` الأساسية) تمامًا كما مع أي محادثة من نوع `Jid`، مماثل للمجموعات/قوائم البث (انظر [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §3.5) — لم يُفصَّل مجددًا هنا.

---

## 11. أعلام الميزات (feature flags)

المعرّفات كما قُرئت في مواقع الاستدعاء داخل `com.whatsapp.newsletter.*`؛ لم تُحسَم كل القيم الافتراضية في هذا التمرير (مُشار إليها حيثما عُرفت).

| المعرّف (ID) | يتحكم في |
|----|----------|
| **3877** | يقيّد قراءة مساعدات حالة التنفيذ المحلية `A0w`/`A0x` (فحوصات `SUSPENDED`/`GEOSUSPENDED`) على `C2130898y` |
| **1777** | مُحدِّد الدولة في مرشِّحات الدليل (2.27.2.2: غير مُتحقَّق منه، يتعارض مع اسم الكتالوج، انظر 11.1) |
| **5276** | عرض هوية القناة خلال واجهة ترحيل newsletter→شيء ما |
| **6445** | `ShareNewsletterInviteLinkActivity` |
| **6618** | `ViewNewsletterProfilePhoto` |
| **7237** | `NewsletterStatusView` |
| **9096** | `SendNewsletterMessageJob` |
| **12989** | `NewsletterDirectoryCategoriesActivity` |
| **15754** | علامة أداء "messages_fetch_end" في `GetNewsletterMessagesJob` |
| **17985** | `ForwardCounterAcsRepository` (عداد المنشورات المُعاد توجيهها) |
| **19889** | `ForwardCounterApi` |
| **23797** | `NewsletterDescriptionView` |

القيم الافتراضية الدقيقة ومدى السلوك المقيَّد الكامل لم يُتابَعا بما يتجاوز "الصف قابل للوصول فقط عندما يكون العلم مفعّلًا" (مُستنتَج من شكل موقع الاستدعاء)؛ عامِل هذا الجدول كخريطة لمكان البحث، لا كتأكيد للقيم الافتراضية المفعّلة/المعطَّلة (unknown لمعظم الصفوف).

### 11.1 إعادة فحص في 2.27.2.2 (مواقع استدعاء found؛ الأسماء inferred من كتالوج 2.26.35.8 القديم)

أسماء الخاصيات مأخوذة من `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv` (بناء أقدم، فالاسم المقابل للرمز مُستنتَج لـ 2.27.2.2)؛ والقيمة الافتراضية المستهدفة في الكتالوج لكل صف مفهرس أدناه هي `false`؛ القيمة الافتراضية المشحونة لهذه الرموز العشرة في 2.27.2.2 لم تُعَد قراءتها (unknown).

| المعرّف (ID) | الاسم القديم (inferred) | موقع الاستدعاء في 2.27.2.2 (ثابت `0x...` في smali) |
|----|------------------------|---------------------------------------------|
| **3877** (`0xf25`) | غير موجود في الكتالوج | لا يزال يُقرأ في `NewsletterManager` و`RemoteNewsletterPinningManager` وعدة صفوف `X/` (نسبة 2.26.41.6 إلى مساعدات حالة التنفيذ `A0w`/`A0x` لم تُعَد حلّها) |
| **5276** (`0x149c`) | `BLUE_ENABLED` | `NewsletterMigrationChannelIdentityView` |
| **6445** (`0x192d`) | `CHANNELS_STATUS_INVITE_LINKS_PRODUCTION_ENABLED` | `ShareNewsletterInviteLinkActivity` |
| **6618** (`0x19da`) | `META_VERIFIED_NEWSLETTER_ENABLED` | `ViewNewsletterProfilePhoto`، `NewsletterInfoActivity` |
| **7237** (`0x1c45`) | `CHANNELS_ADMIN_REPLY_RECEIVER_ENABLED` | `NewsletterStatusView` |
| **9096** (`0x2388`) | `ANDROID_CHANNEL_VIDEO_SERVER_TRANSCODE_UPLOAD` | `SendNewsletterMessageJob` |
| **12989** (`0x32bd`) | `CHANNELS_CATEGORIES_REPLACE_RECOMMENDED_CHANNELS_ENABLED` | `NewsletterDirectoryCategoriesActivity` |
| **19889** (`0x4db1`) | `NEWSLETTER_FORWARD_COUNTER_INFRA_ENABLED` | `ForwardCounterApi` |
| **15754**، **17985**، **23797** | `CHANNELS_OPEN_QPL_IMPROVEMENTS_ENABLED`، `ACS_LISTENER_STRONG_REF_ENABLED`، `CHANNELS_PHONE_NUMBER_LINK_IN_DESCRIPTION_ENABLED` | الرموز لا تزال في خرائط القيم الافتراضية، لكن لم يُعثر على ثابت مقروء في صفوف `com/whatsapp/newsletter` المسمّاة في الجدول أعلاه (`GetNewsletterMessagesJob` و`NewsletterDescriptionView` لم يعودا يُظهرانه)؛ القارئون الحاليون unknown |
| **1777** (`0x6f1`) | `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (الافتراضي `false`) | لا قراءة في `com/whatsapp/newsletter`؛ صف الجدول أعلاه (مُحدِّد الدولة في مرشِّحات الدليل) لا يُعاد إنتاجه لـ 2.27.2.2 ويتعارض مع اسم الكتالوج، يُعامَل كغير مُتحقَّق منه |

خاصيات جديدة تُقرأ داخل كود النشرات في 2.27.2.2 (found؛ الأسماء inferred؛ القيم الافتراضية من جداول research archive الافتراضية لـ 2.27.2.2): **38274** (`SendNewsletterMessageJob` وقارئ آخر؛ المشحون `false`، واصف التنقيح `true`)؛ **41999** (`AiContentLabelsBottomSheet`؛ المشحون `false`، التنقيح `true`)؛ **3604** ‏`MEX_NEWSLETTER_KILLSWITCH` (المشحون `false`)؛ **17251** ‏`WAMO_SUB_CHANNEL_SUBSCRIPTION_KILL_SWITCH` (المشحون `false`، يُقرأ في `NewsletterInfoActivity`)؛ **25979** ‏`CHANNELS_ANR_HOLDOUT_FIXES_ENABLED` (المشحون `false`). بوابات الترحيل: القسم 8.5.

---

## 12. حالات الخطأ

| العرض (Symptom) | السبب | الحل / السلوك المتوقَّع |
|---------|-------|--------------------------|
| "Couldn't follow channel" (`str1c0d`/`str1c0e`) | فشل `NewsletterJoin` أو انعدام الاتصال | إعادة المحاولة؛ التحقق من الاتصال |
| "Couldn't accept the admin invite. Please try again." (`str0095`) | فشل `NewsletterAcceptAdminInvite` | إعادة المحاولة |
| "Couldn't transfer ownership…" (`str106c`/`str2bed`) | فشل `NewsletterChangeOwner` | إعادة المحاولة لاحقًا |
| "Sorry, you cannot change the name of a verified channel from the app." (`str2ca9`؛ تغيّر في 2.27.2.2: "You can't change the name of a verified channel from the app.") | القناة `VERIFIED`؛ الاسم غير قابل للتغيير من جانب العميل | الاتصال بالدعم (من جانب الخادم؛ التنفيذ الدقيق unknown) |
| تفاعل المستدعي الخاص بلا منشور مطابق بعد | سباق بين stanza/حدث التفاعل ووصول المنشور نفسه | يُحتفَظ به في `newsletter_my_reaction_orphan_message` حتى يصل المنشور، ثم تُسوَّى الحالة |
| `state.type` = `SUSPENDED`/`GEOSUSPENDED` | إجراء تنفيذ (enforcement) ضد القناة | جلب المحتوى لا يزال يُعيد `state`؛ يُفترَض أن إجراءات النشر/الإدارة محظورة من جانب الخادم (البوابة الدقيقة unknown) |
| `state.type` = `DELETED`/`NON_EXISTING` | القناة محذوفة أو لم توجد أبدًا | يجب أن يحذف العميل سطر `newsletter` المحلي (مسار التطبيق غير مُتابَع) |
| إجراء دعوة إدارة = `NOT_SUPPORTED` (`EnumC215899Sc`) | محاولة دعوة/قبول/إلغاء في سياق غير مدعوم (مثل الدور، البناء) | مربع حوار خطأ عام، بلا زر إعادة محاولة (`str5735`) |

---

## 13. تمييزات أساسية

| لا تخلط بين | الفرق |
|----------------|------------|
| النشرة (`@newsletter`، النوع 21) مقابل قائمة البث (`@broadcast`، النوع 3) | النشرة: مخزَّنة على الخادم، غير مشفرة من طرف إلى طرف، نموذج متابعة عام، أدوار؛ قائمة البث: توزيع مفتاح المرسِل (sender-key) مشفر من طرف إلى طرف إلى جهات اتصال محفوظة فقط — انظر [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) |
| IQ بـ `xmlns="newsletter"` مقابل عمليات GraphQL `Newsletter*` عبر `w:mex` | IQ = جلب/تقسيم إلى صفحات/اشتراك في المحتوى (الرسائل، الحالات، المجدولة، التحديثات المباشرة)؛ MEX = البيانات الوصفية، الأدوار، الدليل، الإدارة، تحقيق الدخل |
| `newsletterAdminInviteMessage` (رسالة مشفرة من طرف إلى طرف 1:1، الحقل 78) مقابل `NewsletterAdminInvite` (تحويل عبر MEX) | الرسالة هي الإشعار الخاص بكل مستقبل بطابع انتهاء صلاحيته الخاص؛ عملية MEX هي المنح من جانب الخادم — كلاهما موجود، والعلاقة مُستنتَجة |
| `newsletterFollowerInviteMessage` (الحقل 108) مقابل `newsletterFollowerInviteMessageV2` (الحقل 113) | نوع حمولة مماثل تمامًا (`C30585DSf`)؛ سبب التكرار unknown |
| الدور المحلي `C9U5` (GUEST/SUBSCRIBED/ADMIN/OWNER) مقابل الدور على السلك `C9U4` (…GUEST/ADMIN/OWNER/SUBSCRIBER) | نفس الأربعة أدوار، بترتيب (ordinal) مختلف وتهجٍّة/ترتيب سلسلة نصية مختلفَين — لا تفترض توافق الترتيب (ordinal) |
| قيمة `reaction_codes` على السلك (`ALL`/`BASIC`/`BLOCKLIST`/`NONE`، من `C9U3`) مقابل خريطة الترتيب إلى السلسلة المحلية `C9TA` | الترتيب المحلي 0 (`DEFAULT`) يُسلسَل إلى سلسلة السلك `"BASIC"`، لا `"DEFAULT"` |
| تخزين التفاعل لكل منشور (`newsletter_message_reaction`، عدّاد مُجمَّع) مقابل تفاعلات الرسائل العادية | تخزِّن القنوات سطرًا واحدًا لكل زوج `(رسالة، إيموجي)` مع عدّاد، لا سطرًا واحدًا لكل مستخدم متفاعل |

---

## 14. التدفق الكامل

```
[Admin]  create channel
    │   NewsletterCreate / NewsletterCreateVerified (MEX) ──► [WA Server] allocates <id>@newsletter
    ▼
[Admin]  set name/description/picture, reaction policy
    │   UpdateNewsletterGraphqlJob ──► NewsletterMetadataUpdate (MEX)
    ▼
[Admin]  invite co-admin
    │   C9m6: per-recipient E2E message (newsletterAdminInviteMessage, field 78, own expiration)
    │   + NewsletterAdminInvite (MEX, server-side grant)
    ▼
[Invitee]  NewsletterAcceptAdminInvite (MEX) ──► role GUEST/SUBSCRIBED → ADMIN (C9U5)

[User]  discover channel (directory / shared link https://whatsapp.com/channel/<code>)
    ▼
[Client]  NewsletterJoin (MEX) ──► role → SUBSCRIBED
    ▼
[Client]  <iq xmlns="newsletter" type="get"><messages count view_role=subscriber/></iq>
    │◄── posts, paginated by before/after server_id
    ▼
[User]  views post ──► <receipt type="view"><list><item server_id/></list></receipt> (view count)
[User]  reacts ──► newsletter_message_reaction (aggregate count, own reaction may be orphaned until post lands)

[Admin]  moderates: NewsletterReactionSendersList (who reacted), NewsletterBlockUser,
         NewsletterPinMessages/Unpin, NewsletterUpdateVerification, NewsletterChangeOwner
    ▼
[Owner]  delete channel ──► NewsletterDelete (MEX)
```

---

## 15. مجاهيل (Unknowns)

| العنصر | السبب |
|------|--------|
| العلاقة/الترتيب الدقيق بين رسالة دعوة الإدارة المشفرة من طرف إلى طرف ومنح `NewsletterAdminInvite` عبر MEX | كلاهما موجود في الكود؛ أيّهما السلطة المرجعية، أو هل أحدهما يُفعِّل الآخر، غير مُتابَع |
| سبب تشارك `newsletterFollowerInviteMessage` (108) و`…V2` (113) نوع بروتو واحد | لم يُعثر على انقسام سلوكي على مستوى جافا |
| اسم/موقع حقل عدّاد المشاهدة لكل منشور في استجابة جلب الرسائل | يُستنتَج أنه موجود داخل حمولة IQ لـ `messages`/`message_updates`؛ غير موسَّع |
| التنفيذ من جانب الخادم لعدم قابلية تغيير اسم القنوات الموثَّقة | العميل يعرض فقط سلسلة خطأ ثابتة |
| شكل الاستجابة الكامل لمعظم عمليات MEX بما يتجاوز `NewsletterMetadata` (2.27.2.2: بلا تغيير، لا يزال غير مقروء؛ 48 عملية الآن) | لم تُقرأ في هذا التمرير لـ Android؛ يضيف §9.1 شكل طلب/استجابة `FetchNewsletter` من WhatsApp Web (`wa-spec`، ‏`waVersion 2.3000.1046183720`) — يُغلق 1 من 46 عملية، منصّة الويب فقط، وما زال unknown/غير مقروء للـ 45 الأخرى ولشكل سلك Android نفسه |
| القيم الافتراضية لمعظم أعلام الميزات في §11 | قابلية الوصول للصف فقط، لم تُؤكَّد الحالة الافتراضية |
| الغرض من `NewsletterCounterIncrement`/`Decrement` وجداول `message_newsletter_*` ومسار إرسال دعوة المتابعين (`X/3eP`) | found كأسماء/سلاسل في 2.27.2.2، لم يُتابَع السلوك |
| طرح ترحيل القنوات إلى المحادثات من جانب الخادم (القسم 8.5) | قُرئت بوابات العميل فقط؛ حالة الطرح unknown |
| حركة البيانات / سلوك الخادم الفعلي | لم يُسجَّل شيء؛ تحليل ساكن فقط |

---

## 16. Baileys

غير مُغطّى: `baron-baileys-v2` (فرع (fork) Baileys المستخدم كخط أساس للمقارنة في تقارير هذا المستودع الأخرى) ليس لديه حتى وقت كتابة هذا تنفيذ موثَّق ومُتحقَّق منه مقابل هذا APK لميزة النشرات/القنوات. لم يُفحَص أي كود من جانب Baileys لهذا التقرير. إضافة قسم Baileys دون وقائع مُتحقَّق منها سيخالف قواعد الإثبات في هذا المستودع. إذا/عندما يوفّر `baron-baileys-v2` دعم النشرات، ينبغي ملء هذا القسم مقابل JID (النوع 21، الخادم `newsletter`)، وطلبات IQ بـ `xmlns="newsletter"` في §7.1، ومعرّفات doc_ids لـ MEX في §9.
