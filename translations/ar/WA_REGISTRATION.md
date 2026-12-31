<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp التسجيل — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** تسجيل رقم الهاتف والتحقق منه في عميل Android الأساسي (النسخة العادية `com.whatsapp` ونسخة Business `com.whatsapp.w4b`، كلتاهما 2.27.2.2): التدفق الكامل وآلة حالة العميل، المضيفات والنقل والترويسات وترميز الجسم، فهرس نقاط النهاية `/v2/*` (16 مساراً)، معاملات الطلب والاستجابات لكل نقطة، طرق OTP والتحقق مع شروط التفعيل، تشفير التسجيل، هوية الجهاز ومدخلات الإثبات (attestation)، معالجة الأخطاء وحدود المعدل، ما بعد التسجيل، فروق Business، الطبقة الأصلية (JNI/WAMSYS)، سطح ما قبل التسجيل وdoc_ids عمليات `w:mex` في مجال التسجيل، التغييرات مقارنة بـ 2.26.x، المجهولات

---

## 1. نظرة عامة

تسجيل الهاتف الأساسي بروتوكول طلب/استجابة عبر HTTPS إلى `v.whatsapp.net`، وليس تبادل XMPP/chatd ولا Noise. يرسل العميل مجموعة معاملات لكل خطوة، ويردّ الخادم بـ JSON فيه `status` و`reason`. فقط بعد أن يعيد `/v2/register` القيمة `status=ok` يفتح العميل اتصال chatd Noise بـ `g.whatsapp.net` (القسم 11). كل ما يلي تحليل ساكن لـ APK المشحون (smali والموارد والمانيفست وتفريغات المكتبات الأصلية) وأدلة research archive؛ لم يُرصد شيء على السلك.

### 1.1 الكيانات
| الجزء | ماذا | أين |
|------|------|-----|
| واجهة REST `/v2/*` | 16 مساراً في جدول نقاط النهاية إضافةً إلى سطحَي GET | الأقسام 3-6 |
| طرق التحقق | `sms`، `voice`، `flash`، `wa_old`، `email_otp`، `oauth_email`، `send_sms`، `silent_auth`، `silent_auth_ts_43`، `acc_tr`، `passkey`، `discoverable_credential`، `password`، `recaptcha`، `autoconf`، الرمز المسلَّم عبر الدفع، PIN التحقق بخطوتين | القسم 7 |
| آلة حالة العميل | عدد صحيح واحد محفوظ `registration_state` (0..57) توجّهه `com.whatsapp.Main` | القسم 2 |
| تشفير التسجيل | ختم الجسم `ENC=`، إثبات Keystore (`H`، `Authorization`)، `token`، حزمة مفاتيح Signal، التغليف عند التخزين | القسم 8 |
| قيم الإثبات (`gpia`، key attestation) | معاملات طلب إضافية | القسم 9، [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| حمولات الحظر / الاستئناف | `violation_type`، `appeal_token`، `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| شاشات ما قبل التسجيل، الروابط العميقة | السطح بلا حساب | القسم 14، [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| متغيرات مصافحة chatd Noise (XX / IK / ML-KEM الهجين) | النقل بعد التسجيل | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| العامل الثاني / PIN التحقق بخطوتين / كلمة المرور؛ اقتران الرفيق | السبب `security_code`؛ الأجهزة المرافقة لا تستخدم OTP عبر `/v2/*` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) الأقسام 3-5، [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 مستويات الدليل

`found` = قُرئ مباشرة في smali أو المانيفست أو الموارد أو سلاسل/تفريغات المكتبات الأصلية في 2.27.2.2، أو في أدلة research archive بالإصدار الموسوم. `tested` = تم التحقق على خادم حي: **لا شيء في هذا التقرير**. `inferred` = مستنتج من الأسماء أو شكل الشيفرة أو السجلات. `unknown` = لم يُحدَّد؛ غياب الدليل هو `unknown` وليس "false" أبداً. `found / inferred` = الحقيقة `found` وتفسيرها `inferred`.

### 1.3 الحدود (ملزِمة)

- تحليل ساكن فقط. لم يُتصل بأي خادم، ولم يُرسل أي طلب، ولم يُشغَّل التطبيق. سلوك الخادم (المعاملات الإلزامية، قيم حدود المعدل، سلالم الانتظار، دلالات status خارج السلاسل التي يحلّلها العميل، أثر المعاملات المحذوفة أو المشوّهة) هو `unknown`.
- معرّفات الأصناف المشوَّشة تدور مع كل بناء. كل معرّف هنا هو من 2.27.2.2 ما لم يُوسم، ويقترن بسلسلة أو اسم حقل أو وسم سجل أو مقبض مورد؛ طابِق بين البناءات بالمقبض، لا بالمعرّف. الأسماء غير المشوَّشة (`KotlinRegistrationBridge`، `RetryingHttpClient`، `RegisterPhone`، `VerifyPhoneNumber`، ...) ثابتة.
- معرّفات AB-prop / الإعداد أعداد قُرئت من الشيفرة (عشري / سداسي عشري)؛ أسماؤها `inferred` أو `unknown`، والقيم الافتراضية والمقدَّمة من جهة الخادم `unknown`.
- لا يُسجَّل أي رقم حقيقي أو token أو بايت مفتاح أو salt أو digest أو عنوان IP أو معرّف جهاز. الأسرار المضمَّنة تُسمّى بالصنف والحقل (أو المكتبة والعنوان) فقط.
- وصفي فقط: ليس في هذا التقرير أي إرشاد لتجاوز التحقق أو حدود المعدل أو الحظر أو الإثبات.

### 1.4 أبرز النتائج
| # | النتيجة | المستوى |
|---|---------|------|
| 1 | التسجيل HTTPS POST إلى `https://v.whatsapp.net/v2/<name>`، بصيغة form-urlencoded، واستجابات JSON. سلسلة الاستعلام مختومة دائماً (`ENC=`، X25519 مؤقت + AES-256-GCM إلى مفتاح خادم ثابت)، وفي كل النقاط عدا اثنتين موقَّعة بمفتاح Android-Keystore (`&H=`) مع ترويسة `Authorization` تحمل سلسلة شهادات Keystore | `found` |
| 2 | 16 مساراً `/v2/*` في جدول نقاط النهاية (`X/Now`، XOR `0x12`)؛ `/v2/acverify*` غير موجودة في هذا البناء؛ تأكيد الدفاع عن الحساب يستخدم `/v2/device_logout_send` / `/v2/device_logout_fetch` | `found` |
| 3 | محرك HTTP هو Meta Tigon؛ ومسار WAMSYS الأصلي القديم (`JniBridge`، محرك WCR في `libwhatsapp.so`، بناء `ENC` نفسه) يُختار بخاصية AB `0x60ba` أو بالإعداد `0x60bb`؛ الافتراضي في الإنتاج `unknown` | `found` / `unknown` |
| 4 | حالة العميل عدد صحيح واحد محفوظ `registration_state` (0..57) يوجّهه `com/whatsapp/Main.A4k`؛ الأسماء `inferred`، والأعداد والوجهات `found` | `found` / `inferred` |
| 5 | أكثر من 15 رمز تحقق إضافةً إلى رمز FCM push وPIN التحقق بخطوتين؛ اختيار الطريقة تقوده الخادم | `found` |
| 6 | المعامل `token` هو HMAC على بيانات خاصة بالبناء: قيمة أصالة العميل لكل بناء | `found` |
| 7 | Business يستخدم بروتوكول السلك وجدول نقاط النهاية نفسيهما (دوران معرّفات الأصناف فقط)؛ الفروق: رمز UA هو `SMBA`، واسم الحزمة داخل `token`، وتدفق شهادة `vname`، والترحيل المباشر من النسخة العادية، وإنشاء ملف SMB | `found` |

الحوامل المشوَّشة في 2.27.2.2: جدول نقاط النهاية `X/Now` (`smali_classes12`)، باني الطلب `X/Nw7`، باني الجسم `X/NrS`، مساعد حزمة المفاتيح `X/NrP`، الواجهة `X/O52`، الجسر `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (غير مشوَّش). التقرير [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) يسمّي حوامل 2.26.41.6 (`K49`، `AbstractC45307Jps`).

أساس الأدلة: بحث التسجيل في research archive على 2.26.36.1، أُعيد التحقق منه على 2.26.49.6 وعلى 2.27.2.2 (2026-12-31، 13 ملف زاوية ينتهي كل منها بمرور تحقق؛ تُستخدم هنا القيمة المصحَّحة)، إضافةً إلى فحوص 2.27.2.2 لجدول نقاط النهاية، وحزمة المفاتيح، وسلاسل الأسباب، وقراءات مفاتيح الاستجابة لكل محلّل، وسلاسل الدفع، وتفريغات المكتبات الأصلية، ووجود Business.

---

## 2. التدفق الشامل وآلة الحالة

### 2.1 التسلسل

إجراءات جهة الخادم `inferred` من أسماء المعاملات والاستجابات؛ أما نداءات العميل والمحلّلات فهي `found`.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 آلة حالة التسجيل

التخزين: عدد صحيح `registration_state` في `SharedPreferences` (الافتراضي `0`)؛ القارئ `X/0Fa.A02()`، والكاتب `A03` (`apply()` غير متزامن)، وكاتب الآثار الجانبية `X/NZS.A00(int,boolean)`، والواجهة `RegistrationManager.A0J(int)` (نحو 60 موضع استدعاء). موجّه البدء البارد `com/whatsapp/Main.A4k()` يحتوي `packed-switch` واحداً من 58 مدخلاً (0..57)، متطابقاً بايتاً ببايت في النسخة العادية وBusiness. أعداد الحالات ووجهات التوجيه `found`؛ الأسماء `inferred`.

| الحالة | الاسم (inferred) | `Main` يوجّه إلى | مُعيّنات / محفّزات Main | المستوى |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / البداية | `EULA` | `EULA.A0Y`، مسارات إعادة الضبط | `found` / `inferred` |
| 1 | إدخال رقم الهاتف | إعادة ضبط إلى 0 ثم `EULA`؛ `RegisterPhone` عند `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`، مسارات الرجوع | `found` / `inferred` |
| 2 | REGISTER_NAME (الملف الشخصي معلّق) | `RegisterName` | `RegisterPhone.A5D`، `Nwq.A01` | `found` / `inferred` |
| 3 | VERIFIED (مكتمل) | الشاشة الرئيسية (سقوط عبر) | سقوط `Main`، مسارات الرجوع في تغيير الرقم | `found` / `inferred` |
| 4 | إدخال رمز SMS | `NXl` ▶ `VerifyPhoneNumber` (الوضع 0) | `VerifyPhoneNumber.A1W/A1d/A4s`، `OcH.A04` | `found` / `inferred` |
| 5 | إدخال رمز VOICE | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`، `OcH.A01` | `found` / `inferred` |
| 6 | DELETE_ACCOUNT معلّق | `DeleteAccountConfirmation` | المُعيّن `unknown` | `found` (الوجهة) / `unknown` (المُعيّن) |
| 7 | التحقق بخطوتين مطلوب بعد الرمز | `VerifyTwoFactorAuth` | `ODX.BsG`، `ODV.BsG`، `Obi.BuH` | `found` / `inferred` |
| 8 | مكالمة FLASH جارية | إعادة ضبط إلى 4 ثم `VerifyPhoneNumber` | `OcH.A03`، `VerifyPhoneNumber.A1W` | `found` / `inferred` |
| 9 / 10 | BANNED / BLOCKED (استئناف) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`، `VerifyPhoneNumber.A1f` | `found` / `inferred` |
| 11 | اكتمل تصدير MIGRATION | `ExportMigrationDataExportedActivity` | `Oh9.run` | `found` / `inferred` |
| 12 | تحقق AUTOCONF | تغيير الرقم: 4 + `VerifyPhoneNumber`؛ غير ذلك 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | `found` / `inferred` |
| 13 | رمز ثانٍ للدفاع عن الحساب (الوضع 1) | `VerifyPhoneNumber` الوضع 1 | `RegisterPhone.A5I` (حالة exist رقم 19) | `found` / `inferred` |
| 14 | تأكيد الجهاز | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (حالة exist رقم 20)، `VerifyPhoneNumber.A20` | `found` / `inferred` |
| 15 | تبديل الجهاز (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`، `RegisterPhone.A18(..,0xf)` | `found` / `inferred` |
| 17 | إدخال رمز EMAIL OTP | `VerifyPhoneNumber` | `OcH.A01`، `O4x.A0Q` | `found` / `inferred` |
| 18 / 19 | التحقق بخطوتين مطلوب عند exist / تم التحقق من PIN | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`، `VerifyTwoFactorAuth.A4n` | `found` / `inferred` |
| 20 | تسجيل دخول PASSKEY | 1 + `RegisterPhone` | `Obx.CXN` | `found` / `inferred` |
| 21 | حظر WFAC / القاصرين | `WfacBanActivity` (`launch_source`=59) | `WfacManager`، `Ogz.run` | `found` / `inferred` |
| 22 / 42 | SEND-SMS-TO-WA (متغيرات) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` يعيّن 0x2a، `ManualSmsRequest` | `found` / `inferred` |
| 23 | SILENT AUTH | مثل 12 | `RegisterPhone.A5K`، `OcH.A05` | `found` / `inferred` |
| 24 / 38 | النسخ الاحتياطي-الاستعادة / تحقق ثانٍ لنقل الدردشات (الوضعان 4 / 5) | `RegistrationManager.A0Q()` ثم `NXl` | `RestoreFromBackupActivity`، `ChatTransferActivity.A4m` | `found` / `inferred` |
| 25-30, 32, 34, 35, 41, 48, 49 | عائلة الموافقة / العمر / الربط الأساسي | `ConsentFlowActivity` | `StatedAgeCollectionHandler`، `WaConsentRepository`، `Nbt` | `found` (الوجهة) / `inferred` (الأسماء)؛ مُعيّنات 27 و28 و30 و35 و48 `unknown` |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | `found` / `inferred` |
| 33 | معالجة AUTHENTICITY | `AuthenticityActivity` أو إعادة ضبط إلى 0 | `WaConsentRepository.A0B` | `found` / `inferred` |
| 39 / 40 | تحدي EMAIL تسجيل / تحقق | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`، `Ja4.BsG` | `found` / `inferred` |
| 45 | تهيئة PAA / PMA | `PmaOnboardingActivity` | `WaConsentRepository.A00` | `found` / `inferred` |
| 46 | التحقق التلقائي عبر DEEP-LINK | مثل 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | `found` / `inferred` |
| 50 / 51 | LOGGED OUT / تحقق العودة لتسجيل الدخول | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | `found` / `inferred` |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | لم يُعثر على مُعيّن | `found` (الوجهة) |
| 56 | إدارة USERNAME معلّقة | `UsernameManagementFlowActivity` | `0tB.A00` | `found` / `inferred` |
| 57 | PASSWORD العامل الأول | `VerifyPhoneNumber` | `OcH.A07`، `RegisterPhone.A18(..,0x39)` | `found` / `inferred` |
| 16, 36, 37, 43, 44, 47, 52-54 | غير مستخدمة / عابرة | يسجّل `main/invalid/registration state=N; default to EULA` | | `found` |

حقائق مساعدة (`found`): المحمولات على `X/0Fa` (`A04` ==12، `A05` ==17، `A06` ==20، `A07` ==8، `A08` ==3، `A09` ==4، `A0A` ==23، `A0B` ==5، `A0C` ==15، `A0D` ضمن {0,1})؛ `0Fa.A00(method)` يحوّل `voice`→5، `flash`→8، `email_otp`→17، وأي شيء آخر→4. `NXl.A00` (في Business هو `X/FvV`) يحوّل الحالة إلى `code_verification_mode`: 13→1، 24→4، 38→5، وغير ذلك 0 (الوضع 6 = OTP احتياطي للتحقق الديناميكي بخطوتين من `ML3.A08`)؛ الوضعان 4 و5 يتخطّيان كتابة حالة التسجيل. توجد حالة منفصلة `companion_registration_state` للأجهزة المرافقة.

سلّم "كائن الحساب موجود" في `Main.A4k`: الحالتان 50/51 ▶ `PrimaryLoginBackActivity`، 56 ▶ تدفق username، 2 ▶ `RegisterName`، 24/38 ▶ OTP النسخ الاحتياطي، 45 ▶ تهيئة PAA، 41 ▶ حظر العمر بالموافقة، 21 ▶ حظر WFAC، وإلا `A0J(3)` والشاشة الرئيسية (`found`).

### 2.3 انتقالات الشاشات

الانتقالات الرئيسية (`found`): `Main.A4k` ▶ `EULA` (الحالة 0) ▶ `RegisterPhone` (الجهاز اللوحي: `RegTabletIntroActivity`) ▶ `/v2/exist` عبر `CheckIfReinstalledTask`؛ معالج exist `Mxp.A4r` و`RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`؛ قبول OTP (`Nwq.A00/A01`) ▶ المرحلة التالية من `0tB.A00` (56 أو 2)؛ "التحقق بخطوتين مطلوب" ▶ `VerifyTwoFactorAuth` (S7 / S18، قبول PIN: S19 ▶ `RegisterName` أو عرض passkey)؛ "تحقق بطريقة أخرى" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`؛ `sms_required`، `next_method(_required)` ▶ S4 أو الرمز التالي في `fallback_methods`؛ `blocked` ▶ S10 + `BanAppealActivity`؛ `custom_block_screen` ▶ `CustomRegistrationBlockActivity`؛ إعادة الفتح البارد أثناء flash / autoconf تعيد الضبط إلى SMS (الحالة 4)؛ انتهاء `RegisterName` ▶ `BackupTokenEducationScreen`، `PasskeyCreateEducationScreen`، تمهيدات الأذونات، الشاشة الرئيسية.

نقاط الدخول غير التثبيت الجديد (`found`): إعادة التسجيل (`RegLinkChoiceActivity`)، تغيير الرقم (`ChangeNumberOverview` ▶ `ChangeNumber`)، إضافة حساب (الإضافات `add_account_source`، `abandon_add_account_*`)، العودة لتسجيل الدخول بعد الخروج (الحالات 50/51/55)، الاستعادة من نسخة احتياطية، نقل الدردشات (`ChatTransferActivity`)، الترحيل المباشر من النسخة العادية إلى Business، OTP عبر الرابط العميق (`DeepLinkAutoVerifyUseCase`)، التعبئة المسبقة من NTA / accounts-center (`NtaPhoneNumberPicker`)، الحساب التابع (`RegisterAsDependentActivity`).

### 2.4 مُوجِّه الطرق في جهة العميل

ترتيب قرار `RegisterPhone.A0h` (`found`): (1) `pref_server_start_message` غير فارغ ▶ autoconf (S12)؛ (2) `NlX.A01` يعيد email ▶ `A0q(3)`؛ (3) password ▶ `A0q(13)`؛ (4) علم الدفاع عن الحساب ▶ `A5I()` (S13 أو S14)؛ (5) `silent_auth` ==1 ذو أولوية (بيانات الخلوي، AB `0x636d`) ▶ `A5K()` (S23)؛ (6) أهلية نقل الحساب ▶ `A5F()` (S31)؛ (7) تبديل الجهاز ▶ `A0q(2)`؛ (8) علم `silent_auth` != 0 بلا أولوية (العلم 2 يذهب مباشرة إلى silent auth)؛ (9) `send_sms` ▶ `A0a()`؛ (10) أول طريقة مؤهَّلة في قائمة ترتيب الخادم (`pref_reg_methods_order`).

أعداد طرق العميل (`NlX.A01`, `found`): wa_old 2، email_otp 3، flash 4، sms 5 (AUTO_SMS، الافتراضي)، voice 7، silent_auth 9، send_sms 11، password 13. توزيع `RegisterPhone.A0q`: 2 ▶ الحالة 15 + `VerifyPhoneNumber`؛ 3 ▶ email OTP؛ 4 ▶ flash (الشاشات الكبيرة `X/16s.A00()` تتخطى flash وتستخدم SMS)؛ 5/7 ▶ الفرع الافتراضي `NnN.A00`؛ 9 ▶ `A5K`؛ 11 ▶ `A0a`؛ 13 ▶ الحالة 57. المُوجِّه الاحتياطي `NlX.A00(waOld, silentAuth, flashType)` (وسم السجل `SIMBIND_DBG`) قد يعيد 9 أيضاً.

---

## 3. المضيفات والنقل والترويسات والترميز

### 3.1 المضيفات والعنونة
| العنصر | القيمة / السلوك | المقبض | المستوى |
|------|-------------------|--------|------|
| أساس واجهة التسجيل | `https://v.whatsapp.net` (ثابت XOR `0x12`) + المسار من `X/Now`؛ حقل الأساس في Business `X/0pz.A0b` | `X/0qC.A0Z` | `found` |
| GET حالة الخادم | `https://www.whatsapp.com/status.php?v=2`، يقرأ `available` | `X/0qC.A0H`، `X/MKX` (`reg_http_get_server_status`) | `found` |
| فحص تغطية المشغّل | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (أهلية silent-auth؛ المعرّف غير مسجَّل) | `X/0qC.A0T` | `found` |
| نمط إعادة توجيه silent-auth | `Location` يُطابَق مع `https://v.whatsapp.net/v2/register.*` | `X/0qC.A0D` | `found` |
| مضيفات Chatd (لا يستخدمها HTTP التسجيل) | `g.whatsapp.net`، `g-fallback.whatsapp.net` | `X/1UD` | `found` |
| جدول IP الاحتياطي المضمَّن | 18 اسم مضيف (`e1`..`e16`، `g`، `v`، كلٌّ أيضاً بنقطة لاحقة)، 116 مصفوفة IPv4 و52 IPv6 (غير مسجَّلة)؛ يستخدمه `DnsCache`/`WuZ`، ولم يثبت استخدامه من POST التسجيل عبر Tigon | `X/WCo` | `found` / `unknown` (الاستخدام على هذا المسار) |
| مزوّدو domain-fronting | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): المزوّدان `amazon` و`google`؛ قالب URL يحمل `{PATH}` و`{QS}`؛ الترويسات `Host: <provider host>`، `X-Forwarded-Host: <original host>`؛ الملف مطابق في Business | `X/Nqn.A00`، `RetryingHttpClient.A00` | `found` |
| استراتيجيات HOST / PROXY | أعضاء enum موجودة؛ قوائمها فارغة دائماً على هذا المسار | `X/NV2`، `X/N4V` | `found` |

خلفية relay وإعادة المحاولة: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) القسم 7. المضيف الأصلي الاحتياطي: معالج إعادة المحاولة في WAMSYS يعيد كتابة `v.whatsapp.net` إلى `vx.whatsapp.net` بعد فشل قابل لإعادة المحاولة (`found`، القسم 13.4).

### 3.2 محرك HTTP والمهلات وإعادة المحاولة
| الجانب | القيمة | المقبض | المستوى |
|--------|-------|--------|------|
| سلسلة العميل | المستودع ▶ واجهة `X/O52` ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | `found` |
| محدِّد Kotlin مقابل الأصلي | `X/O52.A0h`: جسر Kotlin عند خاصية AB `0x60ba` (`Nta.A02`) أو القيمة المنطقية للإعداد `0x60bb`؛ وإلا WAMSYS (`X/O0D`، `JniBridge`)؛ وسما السجل `<op>/kotlin` مقابل `<op>/wamsys` | `O52.A0h` | `found`؛ الافتراضي `unknown` |
| مهلات Tigon | الاتصال 15000 ms (`0x3a98`)، الخمول 30000 ms (`0x7530`)؛ مهلة الطلب فقط إذا كان معرّف الإعداد `0x9625` > 0 (القيمة `unknown`) | `X/15s.A01` | `found` / `unknown` |
| سقف المحاولات | 4 عند `NfT.isRetryable`، وإلا 1 ما لم تكن AB `0xa6ad` | `RetryingHttpClient.A00` | `found` |
| ترتيب الاستراتيجيات | ORIGINAL (مباشر) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING؛ مع مزوّدَين يجري نداء قابل لإعادة المحاولة 3 محاولات فعلية كحدّ أقصى | `X/NV2` | `found` / `inferred` |
| التراجع قبل المحاولة n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms؛ السقوف n=2 12 ث، n=3 32 ث، n=4 60 ث | `RetryingHttpClient.A00` | `found` / `inferred` |
| غير قابل لإعادة المحاولة | `failureReason` 2 (HTTP 403 `blocked`) و12 (HTTP 400 `bad_param`) يعودان فوراً | | `found` |
| أعلام كل نقطة (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false)؛ `/v2/client_log`، `/v2/pre_pn_client_log` (false, true)؛ الصفوف الـ 12 الأخرى والافتراضي (true, true)؛ 15 صفاً، و`/v2/invite_preview` بلا صف | `NJz` | `found` |
| رمز HTTP ▶ رمز الفشل (`Nok.A00(int)`) | 2xx 0؛ 400 ▶ 12 `bad_param`؛ 403 ▶ 2 `blocked`؛ 408 ▶ -2؛ 429 ▶ 9 `too_many`؛ 5xx بالجدول نفسه | `Nok.A00(I)` | `found` |
| تحليل الاستجابة | HTTP 2xx ▶ JSON عبر `0RV.A03(InputStream, 0xa00000)` (سقف 10 MiB)؛ لا فحص `Content-Type`؛ فشل التحليل يسجّل `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | `found` |

### 3.3 TLS والتثبيت (pinning)
| العنصر | النتيجة | المستوى |
|------|---------|------|
| إعداد أمان الشبكة | المانيفست `android:networkSecurityConfig`؛ الإعداد الأساسي يسمح بالنص الصريح؛ مراسي الثقة `system` و`user` (شهادات CA للمستخدم مع `overridePins="true"`) | `found` |
| النطاقات المثبَّتة | `whatsapp.com`، `whatsapp.net`، `wa.me`، `wl.co` (includeSubdomains، النص الصريح false) مع 22 تثبيت SHA-256 SPKI (بلا انتهاء)؛ domain-config ثانٍ غير مثبَّت لـ `jiomart.com`، `facebook.com`، `instagram.com`، `hatch-api.meta.ai`؛ Business مطابق | `found` |
| هل يفرض Tigon هذه التثبيتات على POST التسجيل؟ | مكدّس أصلي، لا شيفرة تثبيت في غلاف Java | `unknown` |
| الختم في طبقة التطبيق | مستقل عن TLS (القسم 8.1) | `found` |

### 3.4 غلاف الطلب والترميز
| الخطوة | السلوك | المقبض | المستوى |
|------|-----------|--------|------|
| 1 خريطة المعاملات | `LinkedHashMap<String,String>` مرتّبة الإدراج (`Nw7.A00`) + مجموعة مفاتيح خام (مرمَّزة نسبةً مئوية مسبقاً) (`Nw7.A01`) | `X/Nw7` | `found` |
| 2 الضم | `k=v&k=v`؛ المفتاح `URLEncoder.encode(.., "UTF-8")`؛ القيمة تُرمَّز URL ما لم يكن مفتاحها في المجموعة الخام | `X/OkJ` الحالة 47 | `found` |
| 3 الختم | `isEncrypted` مضبوط على true ثابتاً من `RetryingHttpClient.A01` | `X/NrS.A00` | `found` |
| 4 التغليف | الجسم `ENC=<base64url>` (`Now.A05`)؛ مع الإثبات `&H=<sig>` (`Now.A08`) | `NrS` | `found` |
| 5 احتياطي فشل الختم | عند الاستثناء يسجّل `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` ويرسل الاستعلام العادي (مع إلحاق `&H=` إذا كان الإثبات مفعّلاً)؛ قبول الخادم `unknown` | `NrS.A00` | `found` / `unknown` |
| 6 الترويسات | `Content-Type: application/x-www-form-urlencoded`، `Content-Length`؛ `15s.A03` يضيف أيضاً content-type من نوع JSON أولاً (سلوك الاسم المكرَّر `unknown`)؛ ترويسات gzip معطّلة؛ لا `Accept` | `RetryingHttpClient.A00`، `15s.A03` | `found` |
| 7 `Authorization` | Base64 (NO_WRAP) لتسلسل DER لسلسلة شهادات Keystore بترتيب الفهرس المعكوس؛ يُحذف عند تعطيل الإثبات (AB `0x78e`) أو كون السلسلة null؛ السلسلة مخزَّنة مؤقتاً لكل مفتاح ثابت للعميل | `X/Nqv.A00`، `X/18X.A04` | `found` |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`؛ كل رمز يخضع لـ regex `[^,\.\w\-\(\)]` ▶ `_`، والاحتياطي `unknown`؛ التسجيل يستخدم `0nP.A02()` (بلا لاحقة `.beta`)؛ Business `0nC` يستخدم الحرفي `SMBA` بدل `Android` | `X/0nP.A00/A02`، `0nC.A00` | `found` |
| 9 الغياب | الترويستان `WaMsysRequest` / `request_token` لا تظهران في مسار Kotlin | | `found` (الغياب) / `unknown` (مسار WAMSYS) |

مرمِّزات القيم في `Nw7`: `A00` عدد 0/1 ▶ `false`/`true` (غيرهما يُتخطّى)؛ `A01` سلسلة؛ `A02` سلسلة قابلة لـ null؛ `A03` UUID ▶ 16 بايت big-endian ▶ Base64url NO_PADDING|NO_WRAP (UUID غير صالح يُسقَط ويُسجَّل)؛ `A04` بايتات ▶ Base64url؛ `A05`/`A06` بايتات ▶ ترميز نسبة مئوية لكل شيء عدا `[A-Za-z0-9-._~]` (`X/NGW.A00`)، ويُضاف المفتاح إلى المجموعة الخام. معاملات البايت: `authkey`، `e_*`، `client_capabilities`، `client_start_message`، `auth_response`، `encrypted_verifier_data` بصيغة Base64url؛ `id`، `backup_token`، `foa_backup_token`، `wipe_token` بترميز نسبة مئوية؛ `expid` هو UUID كـ 16 بايت ▶ Base64url (`found`).

حركة المرور غير `v.whatsapp.net` في التدفق: GET المشغّل لـ silent-auth عبر `Network` خلوي مربوط (`HttpURLConnection`، لا تُتبع إعادة التوجيه، اتصال 15000 ms / قراءة 30000 ms، الترويسة `X-FB-Request-Analytics-Tags`)؛ IQ `verify_pn` عبر اتصال الدردشة (القسم 7.3)؛ عمليات `w:mex` بعد تسجيل الدخول. المجلد `Libs/*.so` لا يحتوي مساراً `/v2/*` نصياً صريحاً لأن `libwhatsapp.so` يحفظ سلاسل نقاط النهاية في جدول مشفَّر بـ AES (القسم 13.5).

---

## 4. فهرس نقاط النهاية

الأساس `https://v.whatsapp.net`؛ كل نداء تسجيل هو `POST` بالغلاف المذكور في 3.4 ما لم يُذكر خلاف ذلك. "الجسر" هو الطريقة الساكنة المشوَّشة في `KotlinRegistrationBridge` (الاسم من وسم سجلّها). الأعلام هي الزوج `NJz` `(attestation, retryable)`. المسارات تُفكّ من `X/Now` (XOR `0x12`)، والأسماء المستعارة `X/NKx`؛ جدول Business `X/GB7` مطابق. كل الصفوف `found`؛ عمود الغرض `inferred` من الأسماء.

| نقطة النهاية | الجسر (اسم السجل) | الواجهة / اسم QPL | الأعلام | الغرض | متى تُستدعى | ملخص الطلب | ملخص الاستجابة |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`، `O52.A0p`، `CheckIfReinstalledTask` | T/T | فحص الرقم، فحص "الجهاز نفسه" / إعادة التثبيت، أهلية كل الطرق | بعد إدخال الرقم؛ وأيضاً `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, key bundle, ~40 extras | status ok/fail + ~90 مفتاحاً (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`، `RequestCodeRepository` | T/T | طلب OTP / بدء طريقة | بعد اختيار الطريقة، وإعادة الإرسال | cc, in, lg, ids, token, method, context, flash booleans, client_start_message, extras | status sent/attached/ok/fail، حقول wait/length/cli (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`، `VerifyCodeRepository`؛ `O52.A0r`/`A0s` | T/T | إرسال OTP / token / assertion؛ ينشئ جلسة الحساب؛ مسارات security-code | بعد إدخال الرمز | cc, in, lg, ids, code, auth_response, context, method, key bundle, extras | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`، `reg_http_reset_security_code` | T/T | التحقق من PIN التحقق بخطوتين / إعادة ضبطه | بعد السبب `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`، `ChallengeRepository`) | T/T | تحدي البريد (`email_enter`، `email_verify`، `oauth_token`) | بعد السبب `challenge` | ids + حتى 4 أزواج UI | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest، `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | العمر (dob) / قرار الموافقة / PAA | بعد السبب `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | assertion صامت يبدؤه الخادم (FeO2) | أعاد exist القيمة `server_start_message` | consent, client_capabilities (إلزامي) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | خطوة متحقّق autoconf | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | تسجيل دخول بالاعتماد القابل للاكتشاف | تسجيل دخول passkey | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | مصادقة WFAC / waffle (Meta SSO)؛ معرّف الجهاز | تدفق WFAC | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | خصائص AB قبل chatd / إعداد التجارب | قبل / عند إدخال الرقم | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | طلب تأكيد من الجهاز القديم | عند `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | استطلاع حالة التأكيد | بعد الإرسال، عند `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | مسجّل القمع | **F**/T | قياس عن بُعد للقمع | انتقالات الشاشات | current_screen, previous_screen, action_taken | نجاح/فشل فقط |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | قياس القمع قبل رقم الهاتف | قبل معرفة الرقم | lg, lc, expid, access_session_id, event_name, screens | نجاح/فشل فقط |
| `/v2/invite_preview` | لا شيء (`X/NpY`، `X/OfY`) | عبر `Nz2.A03` | لا صف | معاينة دعوة مجموعة / منظمة، **GET** | رابط دعوة عميق | الاستعلام `type` (`public_group` / `org` / `group_creation`)، `code`، و`expid` اختياري | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | لا شيء | `X/MKX` | n/a | توفّر الخادم، **GET** | عند البدء | لا شيء | مفاتيح JSON تُمرَّر |
| عنوان المشغّل من `/v2/code` (`uri` / `silent_auth_uri`) | لا شيء | `X/OvV`، `VerifySilentAuthRepository` | n/a | فحص المشغّل لـ silent-auth، GET عبر الخلوي | silent_auth | لا شيء | إعادة توجيه `Location` تُطابَق مع نمط `/v2/register` |

ملاحظات (`found`):

- لـ `/v2/exist` مستدعيان: مسار التسجيل (`RetryingHttpClient`، مع إعادة المحاولة وfronting) و`BanAppealExistRequester` (`X/15s.A03` مباشرة، بلا إعادة محاولة ولا fronting، يرسل `ban_appeal_token`).
- يُتحقَّق من PIN الأمان إما عبر `/v2/security` أو عبر `/v2/register` مع `security_code` / `reset` / `wipe_token` (`O52.A0r`/`A0s`)؛ العلم المحدِّد يشمل AB `0x6667` وعلم المستدعي (العلم الثاني `unknown`).
- حروف طرق الجسر تتغيّر مع كل بناء (2.26.36.1: `verifySecurityCode` = `A0C`؛ 2.27.2.2: `A0B`)؛ وسوم السجل `KotlinRegistrationBridge/<name>` هي المرساة الثابتة.
- أسماء QPL لكل نقطة موزَّعة على `RequestCodeRepository`، `VerifyCodeRepository`، `X/MsK`، `X/Ogr`، `X/OhH`، `X/OhD`، `X/OuD`، `X/O52`، وكلها محكومة بـ `O52.A0h`.
- `/v2/acverify_request` و`/v2/acverify` (جدول 2.26.36.1) غائبان في 2.26.49.6 و2.27.2.2؛ عنونة الخلف `unknown`.

---

## 5. معاملات الطلب لكل نقطة

القيم سلاسل على السلك. الإلزامي يعني مطلوباً من باني العميل (`found`)؛ أما رفض الخادم لحقل محذوف فهو `unknown`. `*` = مشروط.

### 5.1 كتل التجميع (مساعدات الجسر، `found`)

H-phone `A01(type,cc,in)` يضيف `cc`، `in` (يُتخطّى لنوع الهوية `WA_TWO_FA_CONTACT_POINT`)؛ H-phone3 `A02(cc,in,lg)` يضيف `cc`، `in`، `lg`؛ H-ids `A0R` يضيف `lc`، `fdid`، `expid`، `access_session_id` (يسبقه `lg`)؛ H-tokens `A0S` يضيف `id`، `backup_token` (بايتات مرمَّزة نسبةً مئوية)؛ H-login `A0Q` يضيف `login`، `type` (فقط حين يكون enum الهوية غير null)؛ H-keys `NrP.A00` يضيف حزمة المفاتيح (5.4؛ الفشل يسجّل `e2e keys not available`، ويُرسل الطلب مع ذلك)؛ H-extras `Nw7.A06` يضيف كل مدخل من extras مرمَّزاً نسبةً مئوية، ويُطبَّق أخيراً مستبدلاً المكرَّرات.

### 5.2 الترتيب والإضافات لكل نقطة
| نقطة النهاية | الترتيب على مستوى الجسر | مفاتيح extras (الواجهة) | المستوى |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, كتلة الجهاز (5.5) | `found` |
| `/v2/code` | `cc`,`in`,`lg` (مباشرة)، H-ids, H-tokens, `token` (إلزامي)، `method` (إلزامي)، `context`*، لنوع PHONE: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, كتلة الجهاز | `found` |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (إلزامي)، `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, كتلة mcc/mnc, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (عبر `O52.A0s`)، `reset` / `wipe_token` (عبر `O52.A0r`؛ `reset` فقط إذا كانت AB `0x6667`) | `found` |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (بلا H-login) | خريطة المستدعي | `found` |
| `/v2/consent` (طلب) | H-phone, `lg`, H-ids, H-tokens, `dob`* (غير فارغ)، `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | `found` |
| `/v2/consent` (نتيجة) | كما أعلاه مع `context`, `consent_id`, `consent_decision`, `consent_version` (عشري)، `security_code`*, `advertising_id`* | كما أعلاه | `found` |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (إلزامي)، H-keys, H-extras | لا شيء | `found` |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | لا شيء | `found` |
| `/v2/challenge` | H-phone3, H-ids (بلا H-tokens)، H-keys, H-extras | حتى 4 أزواج اسم/قيمة (الأسماء لم تُتتبَّع)، `rc`, `entrypoint`* | `found` / `unknown` (أسماء الأزواج) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (بلا cc/in/id/backup_token) | `credential` | `found` |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | لا شيء | `found` |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (بلا H-tokens)، H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | `found` |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | `found` |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | `found` |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (بلا cc/in، fdid، id، حزمة المفاتيح) | `event_name` | `found` |
| `/v2/invite_preview` (GET) | الاستعلام `type`، `code` (التفضيل `invite_code_from_referrer`)، `expid`* (UUID بصيغة Base64url، فقط من `X/NpY`) | | `found` |

### 5.3 المعاملات الأساسية
| الاسم | النوع / الترميز | إلزامي | المصدر / الاشتقاق | المستوى |
|------|-----------------|-----------|---------------------|------|
| `cc` | سلسلة | نعم (ليس لهوية contact-point) | `Nf2.A00` من إدخال الهاتف | `found` |
| `in` | سلسلة، الرقم الوطني | نعم (القاعدة نفسها) | `Nf2.A01`؛ ومدخل أيضاً لـ `token` | `found` |
| `lg` | سلسلة | نعم | `O52.A0I` ▶ لغة التطبيق `0Es.A0C()`، مُتحقَّق منها بـ regex | `found` |
| `lc` | سلسلة | نعم | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`، غير الصالح ▶ `ZZ` | `found` |
| `fdid` | نص UUID | نعم (ليس في سجل pre_pn) | التفضيل `phoneid_id` عبر `X/1d3` (UUID عشوائي عند أول قراءة) | `found` |
| `fid` (إضافي) | `phoneyid_id` + `\|` + طابع زمني | إذا وُجد الكائن | `X/Jar.B46()`، التفضيلان `phoneyid_id`، `phoneyid_timestamp` | `found` |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | نعم | التفضيل `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)` وإلا عشوائي (`X/0x8.A03`)؛ محفوظ، وليس لكل طلب | `found` |
| `access_session_id` | UUID ▶ Base64url | فقط إذا لم يكن null | `X/0v5.A02()` UUID عشوائي، يُعاد ضبطه بـ `resetSessionId` | `found` |
| `id` | بايتات، ترميز نسبة مئوية | حيث H-tokens | رمز استعادة من 20 بايت لكل رقم في الملف `rc2` (`getFilesDir()`)، مغلَّف بـ AES؛ يولّده `00P.A0I()` (`KeyGenerator` 160 بت)، `O52.A0x` | `found` |
| `backup_token` | بايتات، ترميز نسبة مئوية | حيث H-tokens | تفضيلات `0DE.A0u()`؛ يُولَّد 20 B إن غاب، ويُخزَّن `0DE.A0p` | `found` |
| `foa_backup_token` | بايتات بنسبة مئوية | exist، إذا لم يكن null | طبقة المستودع؛ صنف المصدر `unknown` | `found` / `unknown` |
| `client_capabilities` | بايتات Base64url | exist*، autoconf (إلزامي) | مزوّد FeO2 `X/Nv5.A01`؛ blob معتم | `found` / `unknown` (البنية) |
| `client_start_message` | بايتات Base64url | code، الطريقة `autoconf` | `Nv5.A03(serverStartMessage)`؛ معتم | `found` |
| `auth_response` | بايتات Base64url | register، autoconf verify | `Nv5.A02(authChallenge)`؛ معتم | `found` |
| `encrypted_verifier_data` | بايتات Base64url | autoconf_verifier | blob في `$verifier`؛ الأصل `unknown` | `found` / `unknown` |
| `advertising_id` | سلسلة | اختياري | `O52.A0t`: مزوّد بديل إذا `NKR.A00`، وإلا GAID ما لم تكن منطقة `cc` هي `eu` (عندها يُحذف) | `found` |
| `login`، `type` | سلسلة، عدد (`N3i`: PHONE 0، WA_TWO_FA_CONTACT_POINT 1) | اختياري | `$twoFaLoginKey`، `$userType` | `found` |
| `token` | Base64 NO_WRAP لـ HMAC-SHA1 | code (إلزامي)، exist (extras)، device_logout_* | القسم 8.4 | `found` |
| `method` | سلسلة | code إلزامي، register اختياري | code: `sms`، `voice`، `flash`، `wa_old`، `autoconf`، `email_otp`، `send_sms`، `acc_tr`؛ register: `email_otp`، `send_sms`، `password`، `silent_auth`، `recaptcha`، `oauth_email`، `voice`، `flash`، `sms`، `passkey`، `discoverable_credential`، `acc_tr`، `silent_auth_ts_43`، `autoconf` | `found` |
| `context` | سلسلة | مشروط | `invite_registration` (التفضيل `server_invite_otp`، AB `0x5100` في register)، `unban_registration` (التفضيل `unban_otp`، العلم `NKR.A02`)، `web_registration` (التفضيل `web_registration_otp`، AB `0x4c20`)، `poll_2fa`، `sim_binding` (`O52.A0d`)؛ `ban_appeal` فقط من `BanAppealExistRequester`؛ الموافقة / passkey يمرّران قيمتهما | `found` |
| `code` | سلسلة | register إلزامي | أرقام OTP؛ لـ `password` كلمة المرور المشفَّرة (`O52.A0L`؛ الشيفرة `unknown`)؛ flash: أرقام من رقم المتصل؛ silent_auth: Base64 لـ `Location` النهائي | `found` / `unknown` (الشيفرة) |
| `reset`، `wipe_token`، `security_code` | سلاسل / بايتات بنسبة مئوية | مسارات التحقق بخطوتين | `wipe_token` يصدره الخادم؛ PIN | `found` |
| `dob`، `supports_paa`، `consent_id`، `consent_decision`، `consent_version`، `age_lower_bound` | سلسلة / عشري | consent | الواجهة؛ صيغة `dob` `unknown` | `found` |
| `clicked_education_link`، `manage_call_permission`، `call_log_permission` | `true` / `false` | code، PHONE فقط | واجهة flash وحالة الأذونات (العدد 2 يُحذف) | `found` |
| `credential` | سلسلة assertion لـ passkey | passkey_auth | `O52.A0q`؛ الصيغة `unknown` | `found` / `unknown` |
| `current_screen`، `previous_screen`، `action_taken`، `event_name` | سلسلة | نقاط السجل | مسجّل القمع | `found` |

### 5.4 حزمة مفاتيح Signal (`NrP.A00`، تُلحق حيثما ينطبق H-keys)

كل القيم مواد عامة إضافةً إلى توقيع واحد؛ لا يُرفع أي مفتاح خاص ولا prekey لمرة واحدة.

| المعامل | الترميز | المصدر | الشرط | المستوى |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` مكوّن زوج المفاتيح الثابت للعميل في AuthKeyStore (البايتات نفسها كـ `18W.A0H()`): المفتاح العام الثابت لـ chatd Noise | دائماً (يرمي `AuthKeyStore/failed to get client static key pair` إن غاب) | `found` / `inferred` (الدور) |
| `e_ident` | Base64url | `0c1.A0q()` المفتاح العام لهوية libsignal، Curve25519، 32 بايت | دائماً | `found` |
| `e_keytype` | Base64url لـ `{0x05}` (على السلك `BQ`) | الثابت `EJD` | دائماً | `found` |
| `e_regid` | Base64url | `0c1.A0r()` معرّف التسجيل، 4 بايت | دائماً | `found` |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` الـ prekey الموقَّع (`Dut.A01/A00/A02`): معرّف 3 بايت، مفتاح عام 32 بايت، توقيع XEdDSA (64 بايت)؛ التوقيع null يُجهض الحزمة (`signedPreKey signature is null`) | دائماً | `found`؛ الخوارزمية `inferred` من الأسماء الأصلية |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` prekey الملاذ الأخير لما بعد الكم (`NhT` من `0fL`) | AB `0x859e` مفعّلة والثلاثة موجودة | `found` / `inferred` (الدلالة) |

التخزين المحلي للمادة نفسها: `axolotl.db` (`identities`، `signed_prekeys`، `prekeys`، `kyber_prekeys`، وفق 2.26.36.1، لم يُعاد فحصه)، انظر [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 إضافات الجهاز وSIM والبيئة (`X/O52`)
| المعامل | القيمة / الاشتقاق | البوابة | نقاط النهاية | المستوى |
|-------|--------------------|------|-----------|------|
| `mistyped` | التفضيل `RegisterPhone.mistyped_state` | غير null | exist, code, register, fetch | `found` |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`)؛ `was_activated_from_stub` في JSON الخاص بـ `offline_ab` | دائماً | exist, code, register, security | `found` |
| `mcc`، `mnc`، `sim_mcc`، `sim_mnc` | سلاسل مشغّل `TelephonyManager`، mnc بصيغة `%03d`، الافتراضي `000` | الاتصالات | code, register | `found` |
| `network_operator_name`، `sim_operator_name`، `device_name` (`Build.DEVICE`)، `has_play_store` | سلاسل / bool | دائماً | exist, register | `found` |
| `read_phone_permission_granted`، `sim_state` | `"1"`، `getSimState()` | `READ_PHONE_STATE` ممنوح | exist | `found` |
| `sim_status` | التفضيل `pref_cached_sim_status`، وإلا `not sent` | | exist, code, register | `found` |
| `simnum`، `hasinrc`، `pid`، `rc`، `network_radio_type` | `"1"`/`"0"` هل رقم الجهاز مقروء (الرقم لا يُرسل)؛ هل الملف `rc2` موجود؛ `Process.myPid()`؛ enum قناة الإصدار؛ عدد نوع الشبكة | دائماً | exist, code, register, security | `found` |
| `sim_type`، `airplane_mode_type`، `cellular_strength`، `roaming_type` | سلاسل أعداد | AB `0x1153` (القوة: API >= 28) | exist, code, register | `found` |
| معامل `Settings.Global` المشوَّش وقت التشغيل | عشري لإعداد عام يُفكّ اسمه وقت التشغيل | AB `0x1f3f` | exist, code, register | `found` / `unknown` (الاسم) |
| `device_ram`، `first_api_level` | GiB بصيغة `DecimalFormat("#.##")`؛ أول مستوى API | دائماً | exist, code, register, security | `found` |
| `entrypoint`، `tos_version`، `rc` | `create_paa` / `suma`؛ `"5"` إن قُبلت شروط الخدمة؛ قناة الإصدار | مشروط | متنوعة | `found` |
| `push_token`، `push_code` | التفضيل `c2dm_reg_id` (FCM)؛ التفضيل `registration_push_notif_code` | غير فارغ | exist؛ code | `found` |
| `gpia` | token السلامة (`X/NpW`، enum حالة الاستخدام `N4U`) | AB `0xea9` | exist, code, register, security | `found` / `inferred` (Play Integrity) |
| `cred_token` | مخزن الاعتماد `O1n` بمفتاح `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | `found` |
| `recaptcha` | token من `VoipRecaptchaClientHandler` | غير فارغ | exist, code, register | `found` |
| `old_phone_number` | `cc\|\|in` السابق (تغيير الرقم) | علم | exist, code, register | `found` |
| `backup_token_error`، `backup_token_source`، `feo2_query_status`، `is_foa_fdid_app_installed`، `tmobile_exp`، `offline_ab`، `nta_registration`، `nta_nonce`، `language_selector_*` | تفضيلات / JSON | مشروط | exist | `found` |
| `vname` | Base64url لبروتوبف شهادة الاسم الموثَّق | موجود (Business عملياً؛ السلاسل في الشجرتين) | register, security | `found` |
| إضافات أصلية | `Map<String,byte[]>` من `JniBridge.jvidispatchOOO(0x10)` بعد `jvidispatchIOO(7)` (`O52.A0W`)؛ المفاتيح `unknown` | دائماً | exist, code, register, consent, security | `found` / `unknown` (المفاتيح) |

حرفيات أخرى موجودة في `KotlinRegistrationBridge` / `X/O52` بلا موضع استدعاء متتبَّع: Business والتعايش (`coex_products`، `coex_usecase`، `is_eu_smb`، `is_meta_verified`)، والويب والدعوة (`web_registration`، `web_registration_otp`، `invite_registration`، `server_invite_otp`، `server_invite_otp_consumed`، `unban_otp`، `unban_registration`)، والقياس عن بُعد (`source`، `exist_entrypoint`، `request_source`، `language_selector_time_spent`، `language_selector_clicked_count`)، وحرفيات الاحتيال / إعادة التثبيت (`rc2`، `jest_e2e`، `suma`، `eu`) ومعناها `unknown`. جرد 2.26.36.1 أحصى 43 معاملاً للباني إضافةً إلى خريطة الاتصالات؛ المجموعة الدنيا لكل نقطة `unknown` (تحتاج التقاطاً).

### 5.6 أشكال طلبات توضيحية (عناصر نائبة فقط)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. الاستجابات لكل نقطة

### 6.0 المعالجة المشتركة
| الجانب | السلوك | المستوى |
|--------|-----------|------|
| الحاوية | كائن JSON؛ `status` و`reason` سلسلتان في كل نداء (`autoconf*` تقرأ `reason` كعدد عبر `optInt`؛ `reg_onboard_abprop` بلا reason) | `found` |
| قيم `status` | `/v2/exist` ok، fail (غير ذلك ▶ سجل `unknown-exist-status`، عدد الفشل 17)؛ `/v2/code` sent ▶ YES، attached ▶ YES_WITH_CODE، ok ▶ OK، fail ▶ switch على reason، غير ذلك ▶ ERROR_UNSPECIFIED؛ `/v2/register` ok ▶ 0، fail ▶ switch على reason، وإلا العدد 2؛ `/v2/security` ok ▶ `N56.OK`؛ `/v2/consent` ok ▶ 0؛ `/v2/challenge` fail 0، ok 1، sent 2؛ `/v2/autoconf` sent 1، fail 0؛ `/v2/autoconf_verifier` ok 1، fail 0؛ `/v2/passkey_auth` ok 1، fail 0؛ `/v2/wfs` و`/v2/reg_onboard_abprop` ok فقط؛ `/v2/device_logout_send` sent 1، ok 2، fail+reason 10..14؛ `/v2/device_logout_fetch` ok 1، fail+reason 10..13؛ `/v2/invite_preview` ok + `group_subject` غير فارغ | `found` |
| السلاسل الغائبة | الحالة `verified` والمفتاح `new_jid` لا يظهران في جسر Kotlin (`verified` يظهر في المحلّل الأصلي)؛ معرّف الحساب يصل كـ `login` (+ `lid`) | `found` (الغياب) |
| وحدة الانتظار | `*_wait` و`retry_after` سلاسل تُحلَّل بـ `X/O4x.A02(String,default)`؛ `VerifyPhoneNumber.A0X` يضرب في 1000 (ثوانٍ على السلك، `inferred`)؛ فشل التحليل يسجّل `time-not-int` ويستخدم 60000 ms | `found` / `inferred` |
| الكائنات المتداخلة | `version_upgrade` (صالح فقط مع `btn_primary_text` و`btn_primary_url`؛ المفاتيح `title`، `body`، `hide_date`) ▶ حوار التحديث الإجباري (`X/Njw`، `A14`)؛ `custom_block_screen` (`title`، `body`، `btn_primary_text/url`، `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | `found` |
| معلومات المخالفة `X/OBf` | `violation_type`، `violated_policy`، `violation_reason`، token الاستئناف / idv، عدد المصدر، `is_eu_smb`؛ `appeal_token` يُجمَّع في `KotlinRegistrationBridge.A0M` من `idv_token`، `violation_type`، `violated_policy`، `is_eu_smb` (صيغة الخرج `unknown`) | `found` / `unknown` |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult)، المحلّل `A0A`
| المفتاح (النوع) | المعنى (inferred ما لم يعطه مقبض UI) | ردّ العميل / التفضيل | المستوى |
|------------|-----------------------------------------------|------------------------|------|
| `status`، `reason` | ok / fail + reason (6.6) | fail: `Mz4` يسجّل `exist: Failure reason:`، ويعرض حوارات الحظر / الإصدار | `found` |
| `login` | معرّف الحساب لهوية contact-point | | `found` |
| `cert` (كائن) | شهادة الجهاز نفسه | `same-device-check/has-cert/`، مخزَّنة | `found` / `inferred` |
| `first_party_migration_initiated`، `fpm_initiated_cross_platform` (bool) | أعلام ترحيل الحساب | `SuccessfulRegistrationStateUtils` | `found` |
| `is_device_trusted` (bool) | جهاز موثوق | `pref_is_device_trusted` | `found` |
| `retry_after`، `sms_wait`، `voice_wait`، `wa_old_wait`، `email_otp_wait`، `send_sms_wait`، `silent_auth_wait`، `flash_wait` | انتظار إعادة الإرسال لكل طريقة | تفضيلات انتظار `Nvz` (`pref_<m>_wait_time`)، المؤقتات | `found` |
| `sms_length`، `voice_length`، `wa_old_length`، `email_otp_length` (int) | طول الرمز المتوقَّع | `registration_sms_code_length`، `registration_voice_code_length` | `found` |
| `server_time` (long)، `reset_method`، `wipe_type`، `wipe_token`، `wipe_wait` (long)، `min_poll` (long) | توقيت إعادة ضبط / مسح التحقق بخطوتين | تفضيلات `registration_wipe_*` | `found` |
| `passkey_auth_challenge`، `passkey_credential` | تحدي / خيارات اعتماد WebAuthn | `PasskeyUseCase` | `found` |
| `first_dbs_eligible` (bool)، `link_choice` (int)، `num_visible_dbs_methods` (int) | ورقة "تحقق بطريقة أخرى"؛ خيار ربط إعادة التسجيل | `pref_num_visible_dbs_methods`، `RegLinkChoiceActivity` | `found` / `inferred` |
| `password_eligible` (int قابل لـ null)، `need_chat_restore_pn_verify` (int) | طريقة كلمة المرور؛ تحقق الاستعادة | `pref_password_eligible` | `found` |
| `flash_type` (int) | إصدار flash V1 / V2 | `pref_flash_type` | `found` |
| `server_start_message`، `autoconf_type`، `autoconf_cf_type` (int) | بدء autoconf | `pref_server_start_message`، `autoconf_cf_type` | `found` |
| `email` | بريد الاستعادة المقنَّع | شاشة email-OTP | `found` |
| `in_app_ban_appeal` (int) | ==1 يفتح استئناف الحظر داخل التطبيق | تدفق `userban` | `found` / `inferred` |
| `wa_old_eligible`، `wa_old_device_name`، `email_otp_eligible`، `silent_auth_eligible`، `silent_auth_ts_43_eligible`، `acc_tr_eligible`، `send_sms_eligible` (ints) | أهلية كل طريقة | تفضيلات `O3d` (`pref_wa_old_eligible`، `pref_email_otp_eligibility`، `pref_silent_auth_eligible`، ...) | `found` |
| `carrier_silent_auth_eligible` (int)، `silent_auth_uri` | silent auth عبر المشغّل | `pref_silent_auth_uri` | `found` |
| `cli_cc`، `cli_prefix`، `cli_match_length` | بيانات مطابقة معرّف المتصل في flash-call | `pref_cli_*` | `found` |
| `pending`، `consent_id` (int)، `consent_version` (int)، `appeal_token`، `age_source`، `jurisdiction` | بوابة الموافقة / العمر | معالج `NlO` | `found` |
| `lid_blocklist` (bool)، `lid`، `paa_role` (int)، `paa_pending`، `coex_products`، `coex_usecase`، `source_acct` (int) | LID، الحساب المُدار من الوالد، التعايش | | `found` |
| `second_factor_methods`، `fallback_methods`، `recommended_method` (مصفوفات)، `verify_pn_device` (int) | احتياطي التحقق بخطوتين، ترتيب الطرق، الرقم المربوط بـ SIM | `pref_second_factor_methods`، `pref_recommended_methods`، `pref_verify_pn_device` | `found` |
| `violation_type`، `violated_policy`، `violation_reason`، `is_eu_smb`، `version_upgrade`، `custom_block_screen` | شاشات الحظر / التحديث | | `found` |

عدد حالة exist (enum الواجهة، وليس `Nok`) يُعالَج في `Mxp.A4r(Nf2, Nr5, int status, long)`، وتوأمه في Business `X/FOv`؛ الأعداد `found`، والأسماء `inferred` من وسوم سجل الفروع: 1 أُعيد تثبيته (تم التحقق، تخطٍّ إلى الاسم / الرئيسية)؛ 2 `phoneNumberRefusedMessage` (لم يُعد قراءة الفرع)؛ 3، 4 خطأ اتصال / غير محدد؛ 5 `blocked` (S10 + استئناف الحظر، أو حوار حظر القاصرين)؛ 6، 7، 8 الرقم طويل جداً / قصير جداً / صيغة خاطئة؛ 9 `temporarily-unavailable` (حوار + منبّه `REGISTRATION_RETRY`)؛ 11 `too-recent` (حوار مع انتظار + منبّه)؛ 12 `old-version` (حوار تحديث)؛ 14، 15 `bad-token`، `invalid-skey`؛ 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`، S18 + `VerifyTwoFactorAuth` أو تحقق ديناميكي بخطوتين)؛ 19، 20 `onStatusNeedsAccountDefenceVerification` نوع التدفق 2 / 1 (S13 رمز ثانٍ / S14 تأكيد الجهاز)؛ 22 `wamsys initialization fails`؛ 23، 25 سلاسل جهات الاتصال المخزَّنة وتوجيه الموافقة / العمر / الربط الأساسي (أي سبب يُقابل أيّها: `unknown`)؛ في Business فقط: حوار `limited-release`.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult)، المحلّل `A08`
| المفتاح (النوع) | المعنى | ردّ العميل | المستوى |
|------------|---------|-----------------|------|
| `status`، `reason` | enum `X/N3M` (31 قيمة) | 6.7a | `found` |
| `login`، `retry_after`، `length` (int)، `code` | معرّف الحساب؛ انتظار؛ طول الرمز؛ `code` في الحالة `attached` (تعبئة تلقائية، `YES_WITH_CODE`) | | `found` |
| `sms_wait`، `voice_wait`، `wa_old_wait`، `flash_wait`، `silent_auth_wait`، `send_sms_wait`، `email_otp_wait` | انتظار كل طريقة؛ الانتظار null أو `"-1"` يزيل رمز تلك الطريقة من القائمة المحلية (`RequestCodeRepository.A00`) | مؤقتات | `found` |
| `param`، `cli_filter`، `cli_cc`، `cli_prefix`، `cli_match_length`، `flash_timeout`، `notify_after` | بيانات مطابقة flash والمهلات؛ اسم المعامل السيئ | `X/NnQ.A01`، flash V1/V2 | `found` |
| `wipe_token`، `wipe_wait`، `reset_method`، `wipe_type`، `auth_challenge`، `passkey_auth_challenge`، `passkey_credential`، `aux_attributes`، `image_blob`، `audio_blob` | مسح التحقق بخطوتين، مادة التحدي، blobs وسائط (الاستخدام `unknown`) | | `found` / `unknown` |
| `autoconf_type` (int)، `email_otp_eligible` (int)، `email`، `send_sms_number`، `uri`، `code_list`، `ts_43_cred`، `ts_43_nonce` | autoconf، OTP البريد، رقم MO-SMS، URI الـ silent-auth، قائمة OTP لنقل الحساب، مدخلات TS.43 | | `found` |
| `first_party_migration_initiated`، `fpm_initiated_cross_platform`، `lid_blocklist`، `lid`، `next_method`، `second_factor_methods`، `fallback_methods`، `recommended_method`، `num_visible_dbs_methods`، `violation_type`، `violated_policy`، `is_eu_smb`، `appeal_token`، `version_upgrade`، `custom_block_screen` | كما في 6.1 | | `found` |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult)، المحلّل `A07`
| المفتاح | المعنى | ردّ العميل | المستوى |
|-----|---------|-----------------|------|
| `status`، `reason`؛ العلم `next_method_required` (= fail والسبب `next_method_required`) | عدد النتيجة 0..22 (6.7b) | | `found` |
| `login`، `lid` | هوية الحساب (مستخدم JID للهاتف وLID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | `found` |
| `cert` | شهادة الاسم الموثَّق / الجهاز نفسه | مخزَّنة | `found` / `inferred` |
| `sim_binding_warning` (int) | تحذير ربط SIM | `SimBindingWarningActivity` | `found` / `inferred` |
| `retry_after`، `guess_wait`، `server_time`، `min_poll`، `wipe_expiry_time`، `wipe_wait`، `wipe_type`، `wipe_token`، `reset_method` | توقيت القفل وإعادة ضبط التحقق بخطوتين | `registration_wipe_*` | `found` |
| `security_code_set` (bool)، `secure_verifier` (bool)، `wa_ac_machine_id`، `password_manager`، `passkey_credential`، `passkey_aaguid` | حالة حماية الحساب | | `found` |
| `autoconf_type`، `sms_length`، `voice_length`، `sms_wait`، `voice_wait`، `flash_wait`، `need_chat_restore_pn_verify`، `edge_routing_info`، `ent_access_token`، `ent_canonical_fbid` | الانتظار، الأطوال، edge routing، tokens المؤسسات (استخدام الأخيرين `unknown`) | | `found` / `unknown` |
| `second_factor_methods`، `fallback_methods`، `is_device_trusted`، `pending`، `consent_id`، `consent_version`، `appeal_token`، `age_source`، `jurisdiction`، `coex_products`، `coex_usecase`، `paa_role`، `paa_pending`، `lid_blocklist`، `first_party_migration_initiated`، `fpm_initiated_cross_platform`، مفاتيح المخالفة، `version_upgrade`، `custom_block_screen` | كما أعلاه | | `found` |

### 6.4 `/v2/security` ▶ `X/NVo`، المحلّل `A0B`

المفاتيح: `status`، `reason`، `login`، `guess_wait`، `server_time`، `reset_method`، `wipe_type`، `wipe_token`، `wipe_wait`، `wipe_expiry_time`، `min_poll`، `security_code_set`، أعلام fpm، `pending`، `consent_id`، `consent_version`، `appeal_token`، `age_source`، `jurisdiction`، `wa_ac_machine_id`، `passkey_credential`، `lid_blocklist`، `paa_*`، `lid`، `coex_*`، مفاتيح المخالفة، `version_upgrade`، `custom_block_screen` (`found`). enum النتيجة `X/N56`: OK (الاسم الثابت `verified`) ▶ قُبل PIN، يُتابَع كما في register-verified؛ FAIL_INCORRECT، FAIL_MISMATCH، FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (عدّ تنازلي من `guess_wait`)، FAIL_RESET_TOO_SOON، FAIL_STALE، FAIL_TEMPORARILY_UNAVAILABLE، FAIL_BLOCKED، FAIL_CONSENT_PENDING، FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED، غير ذلك ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 النقاط الصغيرة
| نقطة النهاية | المفاتيح | ردّ العميل | المستوى |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`، `reason`، `login`، أعلام fpm، `pending` (الحرفي `parent_verification`)، `retry_after`، `consent_id`، `consent_version`، `lid`، `appeal_token`، `age_source`، `jurisdiction`، `paa_link_token`، `lid_blocklist`، `paa_role`، `paa_pending`، `url` (بادئة موافقة الوالد `https://whatsapp.com/parent_consent/`) | الحالة 0 تتابع التدفق المعلّق | `found` |
| `/v2/device_logout_fetch` | `status`، `reason` (`not_allowed`، `security_code`، `temporarily_unavailable`، `incorrect`)، `login`، أعلام fpm، `retry_after`، `lid` | ok ▶ تأكّد الجهاز، يُتابَع | `found` / `inferred` |
| `/v2/device_logout_send` | `status` (`sent`، `ok`، `fail`)، `reason` (`too_recent`، `not_allowed`، `security_code`، `too_many`، `temporarily_unavailable`)، `login`، `retry_after`، `lid` (بلا أعلام fpm) | sent / ok ▶ يستطلع العميل fetch وفق جدول `retry_after` | `found` |
| `/v2/autoconf` | `status` (`sent`/`fail`)، `reason` (int)، `register_start_message`، `attribute_list`، `version_upgrade`، `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | `found` |
| `/v2/autoconf_verifier` | `status`، `reason` (int)، `version_upgrade`، `custom_block_screen` | التفضيل `pref_autoconf_secure_verifier` | `found` |
| `/v2/challenge` | `status`، `login`، `challenge`، `retry_after` | يتابع تحدي recaptcha / البريد | `found` |
| `/v2/reg_onboard_abprop` | `status`، `ab_key`، `ab_hash`، `exp_cfg`، `sim_check` (int)، `retry_after` (long) | يحفظ بيانات AB؛ `sim_check==1` ▶ فحص SIM (`needSimCheck`) | `found` |
| `/v2/wfs` | `status`، `login`، `wa_ac_machine_id`، `reason`، `lid` | تسجيل دخول بلا رمز | `found` / `inferred` |
| `/v2/passkey_auth` | `status`، `reason` (`temporarily_unavailable` 0، `disabled` 2، وإلا -1)، `credential_create`، `login`، `cred_token` | تسجيل دخول / إنشاء passkey | `found` |
| `/v2/client_log`، `/v2/pre_pn_client_log` | مفاتيح الجسم لا تُقرأ؛ enum النتيجة نجاح / فشل | لا شيء | `found` |
| `/v2/invite_preview` | `status`=`ok`، `group_subject`، `group_profile_pic_url`؛ المنظمة: `name`، `icon_url` | معاينة الدعوة | `found` |

### 6.6 مفردات `reason` (`X/Nok`، في Business `X/GAu`)

46 مدخلاً (الرمز 35 غير مستخدم) إضافةً إلى خريطة ثانية `new`=1 / `existing`=2 لمفتاح الاستجابة `type`. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. سلاسل reason خارج الخريطة: `sms_required`، `next_method_required` (فقط `/v2/register`)، `disabled` (فقط `/v2/passkey_auth`). رموز مستوى HTTP في 3.2. أعداد حالة الواجهة في `Mxp.A4r` (6.1) enum منفصل، وليست رموز `Nok`. المعاني `inferred` من الأسماء.

### 6.7 مطابقات النتائج وردود العميل

**أ. أسباب فشل `/v2/code` ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN؛ bad_param ERROR_BAD_PARAMETER؛ too_recent ERROR_TOO_RECENT؛ not_allowed ERROR_NOT_ALLOWED؛ device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP؛ challenge ERROR_CHALLENGE؛ next_method ERROR_NEXT_METHOD؛ send_sms ERROR_SEND_SMS_TO_WA؛ old_version ERROR_OLD_VERSION؛ no_routes ERROR_NO_ROUTES؛ invalid_skey ERROR_INVALID_SKEY_SIGNATURE؛ second_code ERROR_SECOND_OTP؛ blocked ERROR_BLOCKED؛ too_many_guesses ERROR_TOO_MANY_GUESSES؛ security_code SECURITY_CODE؛ too_many_all_methods ERROR_TOO_MANY_ALL_METHODS؛ limited_release ERROR_LIMITED_RELEASE؛ too_many ERROR_TOO_MANY؛ waiting_for_sms ERROR_WAITING_FOR_SMS؛ flash_disabled ERROR_FLASH_CALL_DISABLED؛ missing_param ERROR_MISSING_PARAMETER؛ temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE؛ provider_unroutable ERROR_PROVIDER_UNROUTABLE؛ provider_timeout ERROR_PROVIDER_TIMEOUT؛ format_wrong ERROR_FORMAT_WRONG؛ غير ذلك ERROR_UNSPECIFIED. المعالج `VerifyPhoneNumber.A4t(OBg, method)`:

ردود العميل على هذه النتائج (الحوارات، العدّ التنازلي من `retry_after`، الرجوع إلى طرق أخرى، شاشات التحقق بخطوتين / الدفاع عن الحساب / الحظر؛ المعالج `VerifyPhoneNumber.A4t(OBg, method)`) مبوَّبة بحسب العَرَض في 10.1.

**ب. أسباب فشل `/v2/register` ▶ عدد النتيجة (`X/NnM`، المعالج `VerifyPhoneNumber.A4s`)** (`found`): 0 OK؛ 1 init-failed؛ 2 ERROR_UNSPECIFIED؛ 3 CONNECTIVITY؛ 4 mismatch؛ 5 too_many_guesses؛ 6 guessed_too_fast؛ 7 missing؛ 8 stale؛ 9 temporarily_unavailable؛ 10 blocked؛ 11 security_code؛ 12 limited_release؛ 13 device_confirm_or_second_code؛ 14 second_code؛ 15 not_allowed؛ 16 consent؛ 17 format_wrong؛ 18 consent_parent_linking_already_registered؛ 19 incorrect؛ 20 reset_too_soon؛ 21 challenge (recaptcha)؛ 22 sms_required.

المعالج `VerifyPhoneNumber.A4s`: 0 يسلّم `login`، `lid`، `type`، أعلام fpm ومعلومات المخالفة إلى `A10` (مرحلة اسم المسار / username)؛ 21 يعيد النداء بعد token recaptcha؛ 16 و18 و10 مع token استئناف تذهب إلى معالج الموافقة / الاستئناف `NlO.A01`؛ 22 يطلب OTP عبر SMS؛ العلم `next_method_required` يختار الرمز التالي من `fallback_methods`؛ 11 يبدأ التحقق بخطوتين (يخزّن `second_factor_methods`، `is_device_trusted`)؛ 13 و14 يفتحان `DeviceConfirmationRegistrationActivity`؛ بقية النتائج تستخدم معالجات أخطاء لكل طريقة (الانتظار الافتراضي عند mismatch هو 60000 ms). `found`.

**ج. أسباب فشل `/v2/exist` ▶ عدد (`KotlinRegistrationBridge.A05`، النطاق `X/NGQ`)** (`found`): 1 incorrect، 2 blocked، 3 length_long، 4 length_short، 5 format_wrong، 6 temporarily_unavailable، 7 old_version، 8 bad_token، 9 invalid_skey، 10 security_code، 11 limited_release، 12 biz_not_allowed، 13 not_allowed، 14 device_confirm_or_second_code، 15 second_code، 16 consent، 17 UNKNOWN_REASON (الافتراضي)، 18 consent_parent_linking_already_registered.

**د. سبب `/v2/consent` ▶ الحالة (`X/NGP`)** (`found`): incorrect 5، blocked 6، mismatch 7، too_many_guesses 8، guessed_too_fast 9، temporarily_unavailable 10، security_code 11، consent 12، consent_underage_block 14، consent_impossible_age 15، consent_parent_block 16، old_version 17، consent_minor 18 (REQUIRES_PAA عند ضبط `supports_paa`، وإلا 14)، consent_parent_linking_ineligible 19، `_already_registered` 20، bad_param / missing_param 4، غير ذلك 2؛ 13 (YOUTH_REQUIRED) لا يُنتَج أبداً.

**هـ. أخرى**: `/v2/exist` ok ▶ `processExistResult` الحالة 1 تملأ تفضيلات الأهلية؛ سلسلة `pending` ▶ "pendingFor"؛ register / consent مع token استئناف غير فارغ ▶ `NlO`.

### 6.8 حمولات الموافقة وبوابة العمر والحظر

`found` (الدلالات inferred): محلّل `/v2/consent` `A0V` يقرأ `consent_id`، `consent_version`، `age_source`، `parent_verification`، `jurisdiction`، `paa_link_token`؛ الطلب يحمل `consent`، `consent_decision`، `consent_id`، `consent_version`، `dob`، `supports_paa`. أسباب العمر في enum `/v2/register`: `consent`، `consent_underage_block`، `consent_impossible_age`، `consent_parent_block`، `consent_minor`، `app_store_age`، `consent_parent_linking_ineligible`، `consent_parent_linking_already_registered`. حقول الحساب المرتبط بالوالد `paa_role`، `paa_pending`، `paa_link_token`، `create_paa`، `supports_paa` (توسيع "PAA" `unknown`؛ الشاشة `RegisterAsDependentActivity`، 2.26.36.1). عمليات العمر في `w:mex` في 14.2. حمولات الحظر / المنع: `violation_type`، `violated_policy`، `violation_reason`، `appeal_token`، `in_app_ban_appeal`، `custom_block_screen`، `version_upgrade` (شاشة المنع `CustomRegistrationBlockActivity`؛ آلة الحالة في [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). موافقة المراهق والراعي بعد التسجيل: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. طرق التحقق

`method` هو الرمز على السلك في `/v2/code` و`/v2/register` ومفتاح خرائط الانتظار المحلية. مساعدات الرموز `X/MJY.A1V..A1a` (sms، flash، voice، wa_old، send_sms، email_otp)؛ و`VerifyCodeRepository.A00` يصفّي `method` في `/v2/register` عبر switch من 13 حرفياً (`wa_old` ليس فيه؛ وهل يُحذف `method` عند `wa_old` أمر `inferred`). سلوك التسليم في جهة الخادم `inferred` من أسماء المعاملات.

### 7.1 جرد الطرق
| الرمز | قناة التسليم | الطلب | التحقق | الاستخراج في جهة العميل | المستوى |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SMS إلى رقم SIM | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | مستقبِل Play SMS Retriever (`X/OEK`، `X/NnN`) أو مستقبِل `SMS_RECEIVED` القديم (`X/MLi`)؛ تُطابَق الرسالة بنمط اسم التطبيق مع مجموعتين من 3 أرقام، الرمز = المجموعة1+المجموعة2؛ `SMSRetrieverAppInactiveReceiver` عند موت التطبيق | `found` |
| `voice` | مكالمة آلية تقرأ الرمز | `/v2/code method=voice` | `/v2/register method=voice code=` | لا شيء؛ المستخدم يكتب الأرقام (تفضيل الطول `registration_voice_code_length`)؛ خطوة reCAPTCHA تمهيدية اختيارية (`VoipRecaptchaClientHandler`) | `found` |
| `flash` | مكالمة واردة صامتة؛ رقم المتصل يحمل الرمز | `/v2/code method=flash` + قيم flash المنطقية؛ الرد `cli_filter`، `cli_cc`، `cli_prefix`، `cli_match_length`، `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: مستقبِل `PHONE_STATE` `X/OEL` + مراقب سجل المكالمات `X/MLr`، المطابِق `X/NnQ.A01(num, filter)`؛ V2: مسترجِع المكالمات الفائتة في Play (`X/Ns1`، `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`، موافقة المستخدم) | `found`؛ "الرمز = الأرقام الأخيرة من رقم المتصل" `inferred` |
| `wa_old` | الرمز معروض على الهاتف القديم المسجَّل أصلاً | `/v2/code method=wa_old`؛ الجهاز القديم يجلبه عبر MEX `GetWaOldResponse` (`X/K3x`، doc_id `25784374561179853`، في `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (`method` على السلك محذوف: `inferred`) | المستخدم يقرأ الرمز على الهاتف القديم | `found` / `inferred` |
| `email_otp` | OTP يُرسل بالبريد إلى بريد الاستعادة (العنوان المقنَّع من `email` في exist) | `/v2/code method=email_otp` (الرد `email_otp_wait`) | `/v2/register method=email_otp code=` أو رابط عميق إلى `VerifyEmail` | تحقق تلقائي اختياري بـ Google ID token (`EmailVerificationUtils`، `GET_ACCOUNTS`) | `found` |
| `oauth_email` | Google ID token للبريد المقنَّع، بلا رمز | token في جهة العميل | `/v2/register method=oauth_email` و/أو الحقل `oauth_token` في `/v2/challenge` | `GoogleIdTokenUtils` (Credential Manager) | `found` |
| `send_sms` | SMS صادر من المستخدم إلى رقم WhatsApp (mobile-originated) | `/v2/code method=send_sms` (الرد `send_sms_number`، `code`، `send_sms_wait`) | `/v2/register method=send_sms code=""` (العميل يستطلع) | لا شيء؛ `SendSmsToWa` يؤلّف الرسالة (`sms_body` = نص مترجَم + digest SHA-1 سداسي عشري، المدخلات `unknown`)؛ إذن `SEND_SMS` ▶ الإرسال داخل التطبيق، وإلا `ACTION_SENDTO smsto:` | `found` |
| `silent_auth` | فحص إعادة توجيه المشغّل عبر الخلوي، بلا رمز من المستخدم | `/v2/code method=silent_auth` (الرد `uri`، `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` عبر `Network` خلوي مربوط؛ السلاسل تشير إلى واجهة المشغّل `ipification` | `found` |
| `silent_auth_ts_43` | اعتماد رقمي TS.43 من مشغّل SIM | الرد على `/v2/code` يحمل `ts_43_cred`، `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` مع `vp_token` | Credential Manager (`requestTs43Credential`، `extractVpToken`) | `found` (اسم المعامل `inferred`) |
| `acc_tr` | نقل الحساب من هاتف إلى هاتف | `/v2/code method=acc_tr` (الرد `code_list`) | `/v2/register method=acc_tr`، يُستطلع كل 5000 ms؛ الجهاز القديم يوافق عبر MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | `found` (سقف المحاولات `unknown`) |
| `passkey` | assertion من WebAuthn مقابل `passkey_auth_challenge` | رد exist / code يحمل التحدي | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager، `PasskeyUseCase` / `PasskeyVerifier` | `found` |
| `discoverable_credential` | passkey مقيم، تسجيل دخول بلا كتابة الرقم | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | `found` |
| `password` | كلمة مرور الحساب (بوابة إعادة التسجيل) | لا شيء | `/v2/register method=password code=<encrypted password>` (جلب مفتاح الخادم `O52.A0L`؛ الشيفرة `unknown`) | `VerifyCodeUseCase` | `found` / `unknown` (الشيفرة) |
| `recaptcha` | إشارة تحدٍّ، وليست OTP | | المعامل `recaptcha` (token)؛ النتيجة 21 تعيد النداء | `VoipRecaptchaClientHandler.A07` | `found` |
| `autoconf` | assertion صامت يبدؤه الخادم (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | العقد المنمَّط `X/Nv5` (Query / Authenticate / Start) | `found` |
| مسلَّم عبر الدفع | رسالة بيانات FCM من النوع `RegistrationVerification`، المفتاح `registration_code` | exist يرسل `push_token` (التفضيل `c2dm_reg_id`) | يُعاد كـ `push_code` في `/v2/code`؛ بلا رمز method خاص | `X/OYW.BMd`، التفضيل `registration_push_notif_code`، `GcmListenerService` | `found` |
| PIN التحقق بخطوتين | PIN من ستة أرقام يضعه المستخدم | وضع contact-point `type=1` + `login` لرسالة إعادة الضبط | `/v2/security code=` أو `/v2/register security_code=` | `VerifyTwoFactorAuth` | `found` |

الورقة المقادة من الخادم في 2.26.41.6 (`RequestServerDrivenOtpCodeBottomSheetFragment`) تسرد `sms`، `voice`، `flash`، `wa_old`، `email_otp`، `password`، `passkey`، `send_sms`؛ و`second_factor_methods` يحمل إضافةً `twofac_pin`، `oauth_email`، `wipe_full`، `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). لم يُفحص بشمولية هل أضاف 2.27.2.2 طريقةً غير المذكورة في القسم 7.1 (`unknown`).

### 7.2 البوابات والأهلية والترتيب

- الأهلية تأتي من `/v2/exist` (`*_eligible`، `*_wait`، `*_length`، `flash_type`، `recommended_method`، `fallback_methods`، `second_factor_methods`، `num_visible_dbs_methods`)؛ التفضيلات في `X/O3d` و`X/Nvz`. ترتيب الخادم مخزَّن في `pref_reg_methods_order` ويستهلكه `NlX.A01` بأول مؤهَّل؛ تُمسح القائمة عند النجاح (`Nwq.A02`). `found`؛ ومنطق البوابة في جهة الخادم `inferred`.
- انتظار الطريقة null أو `"-1"` يزيل ذلك الرمز من القائمة المرتبة المخزَّنة (ليس `silent_auth`)؛ وهو ليس علماً للتعطيل (`RequestCodeRepository.A00`).
- الخطوة التالية المفروضة من الخادم: `next_method`، `next_method_required` (استجابتا code وregister)؛ بدائل العميل بعد الفشل توجّهها `flash_disabled`، `sms_required` (`inferred` من الأسباب).
- "تحقق بطريقة أخرى": `RequestServerDrivenOtpCodeBottomSheetFragment` (الإضافات `EXTRA_*_RETRY_TIME`، `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`، ...) و`Dynamic2faMethodSelectionBottomSheet` (الطرق `sms`، `voice`، `flash`، `email_otp`).
- حقول الطلب التي تشكّل اختيار الطريقة: `method`، `context`، `token`، `clicked_education_link`، `manage_call_permission`، `call_log_permission`، `client_start_message`، `advertising_id`، `prefer_sms_over_flash`، `education_screen_displayed`.
- معرّفات AB لاختيار الطريقة (عشري / سداسي عشري؛ الأسماء `inferred`، والقيم الافتراضية والمقدَّمة `unknown`): 21677 `0x54ad` استخدام SMS Retriever دائماً؛ 11185 `0x2bb1` / 11186 `0x2bb2` إعادة تشغيل المسترجِع / إبقاؤه بعد القتل؛ 21865 `0x5569` إشعار المسترجِع غير النشط؛ 18099 `0x46b3` flash V2؛ 8940 `0x22ec` شريط تقدّم flash؛ 20356 `0x4f84` إخفاء "تحقق بطريقة أخرى" في شاشة flash؛ 16081 `0x3ed1` flash في IQ استعادة الدردشة؛ 41786 `0xa33a` عتبات الرجوع من flash ▶ voice؛ 17445 `0x4425` تسجيل MO-SMS؛ 20250 `0x4f1a` MO-SMS على الورقة؛ 26036 `0x65b4` إصلاح انتظار send_sms؛ 6320 `0x18b0` إجبار silent auth على الخلوي؛ 16295 `0x3fa7` تخطّي silent auth عند إيقاف الخلوي؛ 22056 `0x5628` TS.43؛ 18562 `0x4882` / 22103 `0x5657` silent auth على الورقة؛ 25453 `0x636d` silent auth عالي الأولوية عند إدخال الرقم؛ 9810 `0x2652` إزالة شاشة التحقق من silent-auth؛ 11092 `0x2b54` التحقق التلقائي بالبريد؛ 17577 `0x44a9` تدفق ID-token الجديد؛ 19488 `0x4c20` التحقق التلقائي بـ web OTP؛ 20736 `0x5100` التحقق التلقائي بـ OTP الدعوة؛ 16591 `0x40cf` فحص عميل passkey المبكر؛ 25565 `0x63dd` تعطيل الاعتماد القابل للاكتشاف (وهو أيضاً بوابة `cred_token`؛ كونه علماً واحداً أو اثنين `unknown`)؛ 5732 `0x1664` إعادة تصميم التحقق بخطوتين قبل التسجيل؛ 26215 `0x6667` استخدام `/v2/register` لنقطة الأمان؛ 24763 `0x60bb` تجاوز WAMSYS للتسجيل قبل chatd؛ 11505 `0x2cf1` / 23390 `0x5b5e` نقل الحساب؛ 13141 `0x3355` التحقق الثاني من الرقم قبل الاستعادة؛ 18968 `0x4a18` التحقق أثناء العمل في الخلفية؛ 12965 `0x32a5` بصمة العتاد المشوَّشة للتسجيل. تُخدَم القيم عبر `/v2/reg_onboard_abprop` (`ab_key`، `ab_hash`، `exp_cfg`). انظر [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 قناة التحقق غير HTTP (`verify_pn` IQ)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` عبر اتصال الدردشة (`MessageClient`؛ نقل chatd Noise قبل المصادقة لم يُتتبَّع)، رمز المهلة `0x1bc`؛ يُستخدم في `code_verification_mode` 4 / 5 (التحقق الثاني للنسخ الاحتياطي-الاستعادة ونقل الدردشات) وعند `useEmailPNOtpIq`. أبناء الرد `sms_wait_time`، `voice_wait_time`، `flash_wait_time`، `cli_filter`، `flash_timeout`؛ الأخطاء `IQErrorPNOTPTooMany`، `IQErrorPNOTPTooRecent`. التحقق: `type="get"` `<verify_pn><code>..</code>`، الرد `code_match`، `guess_wait_time`؛ الأخطاء `IQErrorPNOTPStale`. IQs ذات صلة: `confirm_email` (`context` تهيئة / إعدادات)، وget الحساب `<2fa>` (`TwoFactorXmppMethods`).

### 7.4 التحقق بخطوتين وpasskey والدفاع عن الحساب ونقل الحساب
| الموضوع | السلوك | المستوى |
|-------|-----------|------|
| التحقق بخطوتين (registration lock) | السبب `security_code` في code / register / exist ▶ `VerifyTwoFactorAuth`؛ `code` في `/v2/security`؛ إعادة ضبط نسيان PIN تستخدم `reset` + `wipe_token` بعد `wipe_wait` (`wipe_type` offline / full، `reset_method`)؛ التفضيلات `registration_wipe_*`؛ تفضيلات خانة الجهاز الموثوق؛ التحقق الديناميكي بخطوتين عبر `second_factor_methods` (قيم `N6H`: `twofac_pin`، `password`، `email_otp`، `oauth_email`، `sms`، `voice`، `flash`، `wipe_full`، `wipe_offline`) | `found` |
| الدفاع عن الحساب (نقل الحساب) | تسجيل رقم نشط على هاتف آخر: الأسباب `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: المسار A `/v2/device_logout_send` (`token`؛ وسم السجل `device_confirm_send`، الصنف `X/OhH`) ثم استطلاع `/v2/device_logout_fetch`، ويظهر إشعار على الهاتف القديم؛ المسار B رمز ثانٍ عبر قناة أخرى من خلال `/v2/code`، يُرسل عبر الحقل نفسه `code` / `security_code` (بلا معامل مخصص، `inferred`)؛ التفضيلات المحلية `AccountDefenceLocalDataRepository_prefs`؛ شاشات الهاتف القديم `OldDeviceMoveAccountNoticeActivity` (الإضافة `server_token`)، `OldDeviceMoveAccountConfirmationDialogFragment`، `OldDeviceSecureAccountActivity`، `OldDeviceSecureAccount2FaActivity` | `found`؛ أجسام السلك `inferred` |
| معلومات ما قبل الحساب في `/v2/exist` | `email` (بريد الاستعادة المقنَّع)، `wa_old_device_name`، `wa_old_eligible`؛ قاعدة الأهلية في جهة الخادم؛ `possible_migration` (مذكور في بحوث أقدم) لا يوجد له تطابق حرفي دقيق في 2.27.2.2 | `found` / `unknown` |
| مسارات النقل ذات الصلة | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`، مشروط بعلم `acc_tr_eligible`)، `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`، يتطلب keyguard آمن)، مزوّدو الترحيل المباشر بين تثبيتات النسخة العادية وBusiness؛ `RegAccountTransferRequestCodeMutation` (مذكورة في ملاحظات 2.26.36.1) لم تُوجد في 2.27.2.2 | `found` |
| Passkey | تسجيل الدخول: `passkey_auth_challenge` / `passkey_credential` من exist؛ التفضيل `passkey_login_stage` يُحوَّل بـ `N5U` إلى `passkey_login_status` (`not_attempted`، `no_credentials`، `success`، `cancel`، `error`)؛ عرض الإنشاء بعد التسجيل (11.5) | `found` |
| تحدي البريد | `challenge_type` في `/v2/challenge` هو `email_enter` / `email_verify`؛ الشاشتان `RegisterEmail`، `VerifyEmail` (الحالتان 39 / 40) | `found` |

### 7.5 المؤقتات والحدود والأذونات
| العنصر | القيمة | المستوى |
|------|-------|------|
| تفضيلات وقت انتهاء إعادة الإرسال | الملف `registration.verifyphone.VerifyPhoneNumber` عبر `X/O1p` (`saveRequestCodeRetryTime`)؛ تفضيلات الانتظار `pref_<method>_wait_time` (`X/Nvz`)؛ إضافات intent `sms_retry_time`، `voice_retry_time`، `flash_retry_time`، `wa_old_retry_time`، `email_otp_retry_time`، `send_sms_retry_time` | `found` |
| محرك المؤقتات | `VerifyPhoneNumber/updateRequestCodeTimers`؛ إعادة النبض 5000 ms أو 1500 ms؛ بثّ التحديث `com.whatsapp.verifynumber.timer_refresh`؛ المنبّه `com.whatsapp.alarm.REGISTRATION_RETRY` | `found` |
| سجل المحاولات | JSON `{m,t}` من `X/NxZ` في `pref_code_request_attempts`؛ الثوابت 172800000 (48 س)، 7200000، 900000 ms داخل `VerifyPhoneNumber.A0W` (الغرض `inferred`) | `found` / `inferred` |
| قفل التحقق بخطوتين | `guess_wait` في `/v2/security`؛ التفضيلات `code_retry_time`، `cooldown_message_is_too_many`؛ تفضيلات المسح | `found` |
| حدود الخادم (السقوف اليومية، السلالم) | ليست في العميل | `unknown` |
| الأذونات (مانيفست النسخة العادية) | `RECEIVE_SMS` (يُطلب وقت التشغيل للمستقبِل القديم فقط)، `SEND_SMS`، `READ_PHONE_STATE`، `READ_PHONE_NUMBERS`، `READ_BASIC_PHONE_STATE`، `READ_CALL_LOG`، `ANSWER_PHONE_CALLS`، `CALL_PHONE`، `MANAGE_OWN_CALLS`، `GET_ACCOUNTS`، `POST_NOTIFICATIONS`؛ المستقبِلات `SMSRetrieverAppInactiveReceiver` (مُصدَّر، محمي بإذن GMS `SEND`)، `RegRetryVerificationReceiver`؛ الاسم المستعار `VerifyOtpDeepLink` لروابط التطبيق `https://v.whatsapp.com` و`https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | `found` |

### 7.6 تسليم الرمز عبر الدفع

`found`: يرسل العميل `push_token` (رمز FCM، التفضيل `c2dm_reg_id`) في `/v2/exist`؛ يرسل الخادم رسالة بيانات FCM صامتة؛ `GcmListenerService` (`FirebaseMessagingService`، `smali_classes8`) يقرأ مفتاح الخريطة `registration_code` (ومفاتيح الحمولة المشفَّرة `enc_p`، `enc_iv`، `enc_c`، `enc_t`؛ وهل تغلّف الرمز `unknown`) ويخزّنه في التفضيل `registration_push_notif_code` (`X/O52`، `RequestCodeRepository`، `X/OYW`)؛ يعيده العميل كـ `push_code` في طلب الرمز ويمسح التفضيل بعد فحص exist (2.26.36.1). معرّف مرسل Firebase (رقم المشروع `293955441834`) و`google_app_id` في `res/values/strings.xml` متطابقان في النسخة العادية وBusiness ويساويان مشروع Play Integrity السحابي (9.2). مصافحة Google check-in / installations / MCS ونسخة iOS (APNS `regcode`) تخصّ عميلاً مرجعياً من طرف ثالث، وليست في هذا APK، و`inferred` فقط.

---

## 8. التشفير

لا تُعاد بايتات المفاتيح والـ salts والـ digests ومفتاح الخادم العام؛ يُسمّى كلٌّ بالصنف والحقل (أو المكتبة والعنوان). كل البُنى قراءات ساكنة؛ لم يُشغَّل شيء ولم يُقارن بالتقاط.

### 8.0 الطبقات

`found`: L1 ختم الجسم `ENC=` (`X/NrS.A00`: X25519 مؤقت، ECDH خام مع مفتاح خادم ثابت، AES-256-GCM)؛ L2 `H` + `Authorization` (`X/Nqv`، `X/18X`: مفتاح توقيع AndroidKeyStore، سلسلة إثبات X.509)؛ L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1)؛ L4 حزمة المفاتيح (`X/NrP.A00`: هوية Curve25519 + prekey موقَّع بـ XEdDSA + prekey الملاذ الأخير الاختياري ML-KEM-1024)؛ L5 chatd Noise (`X/1jx`، `X/1kk`، `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + هجائن ML-KEM، HKDF-SHA256؛ لا تستخدمه نداءات REST)؛ L6 عند التخزين (`X/18W`، `X/18a`، `X/1iU`، `X/18c`، `X/00P`، `X/O4r`: تغليف AES-GCM بـ AndroidKeyStore، PBKDF2 + AES-OFB)؛ L7 المعاملات الحاملة للأسرار (`X/H33`، `X/Ogr`، `X/O52.A0L`، `X/MsK`: أغلفة AES-GCM مغلَّفة بـ RSA، XEdDSA، blobs معتمة)؛ L8 التوأم الأصلي (وحدة WCR في `libwhatsapp.so`: مفتاح الخادم وأسماء المعاملات نفسها، AES-GCM من mbedTLS؛ الدور `inferred`).

### 8.1 ختم الجسم `ENC=` (L1)
| العنصر | القيمة | المقبض | المستوى |
|------|-------|--------|------|
| زوج المفاتيح المؤقت | `EUJ.A01()`، المزوّد `"best"` (`OpportunisticCurve25519Provider`: `libcurve25519.so` الأصلي أو بديل Java)، بايت نوع المفتاح العام 5؛ العدد القياسي من `SHA1PRNG` 32 بايت | `X/EUJ`، `X/1ko`، `X/E8S`، `X/1kr` | `found` |
| مفتاح الخادم | مصفوفة ثابتة 32 بايت مغلَّفة `E8S(const, type 5)`؛ القيمة غير مسجَّلة؛ البايتات الـ 32 نفسها تظهر في `libwhatsapp.so` و`libwasafe.so` ولا في غيرهما تحت `Libs/` | `X/NJB.A00` | `found` |
| الاتفاق / KDF | ناتج X25519 الخام (32 B) يُستخدم مباشرة كمفتاح AES-256؛ بلا KDF | `EUJ.A0B`، `1ko.A03`، `NrS.A00` | `found` |
| الشيفرة | `AES/GCM/NoPadding`، وسم 128 بت، IV ثابت من 12 بايت أصفار (آمن فقط لأن المفتاح جديد لكل طلب)، بلا AAD | `NrS.A00`، `MJY.A11` | `found`؛ AAD في التوأم الأصلي `unknown` |
| النص الصريح / الخرج | سلسلة الاستعلام المضمومة بـ UTF-8؛ الخرج `eph_pub[1:]` (32 B، بايت النوع محذوف) `\|\|` النص المشفَّر `\|\|` الوسم، أعلام Base64url 11 (URL_SAFE، NO_PADDING، NO_WRAP) | `7RG.A1U`، `MJZ.A17` | `found` |
| التوأم الأصلي | `FUN_00468c18` (VA `0x368c18`، 1636 B) يحمّل المفتاح نفسه، بايت النوع 5، IV أصفار، طول الوسم 16، `eph_pub[1:]` أولاً، عبر mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | `found` |
| الاحتياطي العادي | عند الاستثناء يُرسل الاستعلام العادي (3.4 الخطوة 5) | `NrS` | `found` |
| الدوران / معرّف المفتاح | لا معرّف مفتاح في الطلب؛ جدول الدوران `unknown` (بناء واحد محلَّل) | | `unknown` |

### 8.2 إثبات المفتاح: `H` و`Authorization` (L2)
| العنصر | القيمة | المقبض | المستوى |
|------|-------|--------|------|
| مفتاح التبديل لكل مسار | `NfT.sendAttestationPayload`: false فقط لـ `/v2/client_log`، `/v2/pre_pn_client_log` | `NJz.A01` | `found` |
| المفتاح الرئيسي | AB `0x78e` (`18X.A07`): معطّل ▶ `H` يُرسل فارغاً، بلا `Authorization` | `18X` | `found` |
| البيانات الموقَّعة | blob ENC بصيغة Base64url (بدون `ENC=`) عند التشفير، وإلا الاستعلام العادي | `NrS.A00` ▶ `18X.A08` | `found` |
| التوقيع | `Signature.getInstance(<AB string 0x81b>)`، `initSign(AndroidKeyStore private key)`؛ الافتراضي `SHA256withECDSA` في خريطة الإعداد الافتراضية؛ أعلام Base64url 11 | `18X.A08`، `X/07U` | `found` (الافتراضي) / `unknown` (القيمة الحية) |
| خوارزمية المفتاح | AB string `0x81c`، الافتراضي `EC` (يوجد فرع `RSA` + `PKCS1`)؛ `KeyGenParameterSpec` غرض sign، digests SHA-256 / SHA-512؛ لم يُرَ نداء StrongBox | `18X.A00` | `found` |
| الاسم المستعار (alias) | AB string `0x81a` يختار alias في Keystore (alias ثابت للتسجيل، وباني alias ديناميكي مع احتياطي بالبادئة في غيره)؛ الأسماء غير مسجَّلة | `18X`، `07U` | `found` |
| التحدي | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`؛ الحمولة = بايتات المفتاح العام الثابت للعميل (نفسها `authkey`)؛ بايتات عشوائية (الطول AB `0x81e`) فقط عند عدم تمرير حمولة | `18X.A00`، `Nqv.A00` | `found` |
| السلسلة | `KeyStore.getCertificateChain(alias)`؛ DER مضموم بترتيب الفهرس المعكوس؛ `Authorization` = Base64 بأعلام 2؛ مخزَّنة مؤقتاً، وتُعاد الاستفادة منها عند فشل القراءة | `18X.A04`، `Nqv.A00` | `found` |
| التحديث / القياس عن بُعد | التفضيلات `ka_refresh_ts`، `ka_static_refresh_ts`، `ka_retried_ts`؛ السجل `blacknoise/disbabling device ids att`؛ وسوم الأخطاء `attestation-creation`، `attestation-nosign`، `att-gen`، `att-sign` | `18X` | `found` |
| التحقق في جهة الخادم | لا يمكن تحديده من العميل | | `unknown` |

### 8.3 توليد حزمة المفاتيح وتخزينها (L4)
| العنصر | الخوارزمية / المصدر | المقبض | المستوى |
|------|--------------------|--------|------|
| زوج مفاتيح الهوية | Curve25519 عند أول تشغيل (`EUJ.A01()`)، جدول SQLite `identities`؛ المفتاح الخاص لا يغادر الجهاز أبداً | `X/0jC.A02`، `X/0ii` | `found` |
| معرّف التسجيل | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`، يُرسل كـ 4 بايت | `0jC.A02` | `found` |
| الـ prekey الموقَّع | `EUJ.A01()`، مخزَّن في `signed_prekeys` (بروتوبف `D90`)؛ المعرّف 3 بايت عبر `E59.A00()` (`SecureRandom.getInstanceStrong()` عند API >= 26، `nextInt(0xfffffe)`) | `X/E59`، `X/18Y`، `1iy.A04` | `found` |
| توقيع الـ prekey الموقَّع | XEdDSA على المفتاح العام ذي البادئة النوعية (33 بايت) (`EUJ.A0C` ▶ `1ko.A04`، 64 بايت عشوائية)؛ `libcurve25519.so` يصدّر X25519 (`generatePublicKey` VA `0x2cc4`، `calculateAgreement` `0x2dd8`) وتوقيع / تحقق XEdDSA | `X/EUJ`، `libcurve25519.so` | `found` |
| prekey الملاذ الأخير لما بعد الكم | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6، 768=7، 1024=10)، موقَّع بمفتاح الهوية على بايتات `KEMPublicKey` الخام؛ الدوال الأصلية في `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`)؛ سلسلة معلومات PQXDH `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`، `X/0jN`، `X/0fL`، `X/E3y` | `found` |
| prekeys لمرة واحدة | لا شيء في أي طلب تسجيل | مسح `NrP` | `found` (الغياب) |
| زوج `authkey` | `18W.A04` ▶ `1ix.A00()` Curve25519؛ تسلسل 64 بايت مخزَّن مغلَّفاً في ملف التفضيلات `keystore` (`client_static_keypair_enc`، واحتياطي `_pwd_enc`)؛ يُرسل النصف العام فقط | `X/18W`، `X/1ix` | `found` |
| التوأم الأصلي | `FUN_0046ae60` (VA `0x36ae60`) يبني `e_keytype={5}`، `e_regid` من 4 بايت معكوسة الترتيب، `e_skey_id` من 3 بايت، وبوابة PQ على ثلاثة مؤشرات | `libwhatsapp.so` | `found` |
| هل يعمل التوأم الأصلي على Android؟ | البوابة `O52.A0h` (false ▶ `/wamsys`)؛ الافتراضي `unknown` | | `found` (الاتجاه) / `unknown` |

### 8.4 `token` (L3)
| الخطوة | السلوك | المستوى |
|------|-----------|------|
| المدخلات | اسم الحزمة (`Context.getPackageName()`)، مورد مضمَّن في APK، شهادة التوقيع، digest الملف `classes.dex`، والرقم الوطني | `found` |
| البناء | يُشتق المفتاح بـ `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` من اسم الحزمة والمورد المضمَّن مع salt ثابت (`X/NJ9.A00`، في Business `X/Fh6.A00`؛ القيمة غير مسجَّلة)؛ `HMACSHA1` على بايتات الشهادة وdigest الـ dex (احتياطي null) والرقم | `found` |
| الخرج | `Base64.encodeToString(mac, 2)` (الأبجدية القياسية، مع حشو، بلا لفّ)؛ معامل سلسلة عادي | `found` |
| المستدعون | `RequestCodeRepository`، `CheckIfReinstalledTask`، `X/OhH`، `X/OhD`، `X/MKX`، `BanAppealExistParamsCollector` | `found` |
| الاعتماد على البناء | يعتمد على اسم الحزمة وشهادة التوقيع وdigest الـ dex والمورد المضمَّن: قيمة لكل بناء؛ رموز Business تختلف لأن اسم الحزمة يختلف | `inferred` |
| ما يتحقق منه الخادم | | `unknown` |

بقية ثوابت الوصفة (عدد التكرارات، حجم المفتاح، معرّفات الموارد، الـ salt) غير منشورة هنا عمداً.

### 8.5 العشوائية

`found`: عددا Curve25519 القياسيان (المؤقت لـ ENC، الهوية، prekey الموقَّع، ثابت / مؤقت Noise) يأتيان من `SHA1PRNG` 32 بايت ▶ `generatePrivateKey` الأصلي؛ nonce الخاص بـ XEdDSA `getRandom(64)`؛ معرّف التسجيل ومعرّفات prekeys الأولية `SHA1PRNG.nextInt`؛ معرّف prekey الموقَّع `SecureRandom.getInstanceStrong()` (API >= 26)؛ الأسرار ذات 20 بايت (`backup_token`، `id`) `KeyGenerator "AES"` 160 بت (`00P.A0I`)؛ الـ salts / IVs عند التخزين `00P.A0J(n)`؛ IV لـ `#PWD_WA:11` GCM هو 12 بايت عشوائية (`18Y`)؛ `fdid`، `access_session_id` UUIDs عشوائية (`X/1d3`، `X/0v5`). إنتروبيا توليد مفاتيح ML-KEM داخل JNI: `unknown`.

### 8.6 المعاملات الحاملة للأسرار وصيغ tokens المحلية
| العنصر | السلوك | المستوى |
|------|-----------|------|
| مغلّف كلمة المرور `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`؛ blob = AES-GCM مغلَّف بـ RSA (`RSA/ECB/PKCS1Padding`، IV 12 بايت، الوسم قبل النص المشفَّر)، أعلام Base64url 11؛ ينتجه `H33.A01` / `A4l`؛ مفتاح RSA للخادم يُجلب عبر GraphQL `WaPasswordEncryptionKeyQuery` (`wa_password_encryption_key`، `CanonicalPasswordService`) ويستخدمه `O52.A0L` (`encryptRegistrationPassword`) | `found` |
| المتغيّر `#PWD_WAFFLE:12` | بلا حقل IV؛ IV من 16 بايت أصفار، RSA-OAEP-SHA-256 (`H33.A02`) | `found` |
| blob في `/v2/wfs` | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`، فحص معامل RSA >= 4096 بت؛ JSON يسمّي الخوارزمية `rsa2048`، تناقض غير مفسَّر)؛ مفاتيح JSON `foa_authproof`، `wa_ac_ent_enc_pw`؛ المعاملات `foa_authproof`، `wa_ac_ent_id`، `id_ac_sign` (XEdDSA بمفتاح الهوية؛ ترتيب الضمّ `inferred`)، `wfs_enc_blob`، `wa_ac_machine_id` | `found` / `inferred` |
| FeO2 autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`، `NHF`، `Nv5`)؛ محتوى المتحقِّق معتم | `found` / `unknown` |
| ملف `backup_token` | LRU بإصدارين v1 / v2 لمدخلات كل هاتف `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`؛ `AES/OFB/NoPadding`، PBKDF2WithHmacSHA1And8BIT؛ يخزّن `backup_token(_v2)`، `foa_backup_token(_v2)` + Block Store | `found` |

### 8.7 Noise في chatd بعد التسجيل (L5، للسياق)

تسجيل REST ليس Noise. مقبس Noise في Java (`NoiseSocket`، `X/1jx`، `X/1kk`، `X/1l2`) هو نقل chatd اللاحق ويستهلك زوج `authkey` كمفتاحه الثابت (`inferred`). التفصيل: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| العنصر | القيمة | المستوى |
|------|-------|------|
| الأنماط | جدول من 12 مدخلاً يشمل `Noise_XX_25519_AESGCM_SHA256`، `Noise_IK_25519_AESGCM_SHA256`، XXfallback وهجائن ML-KEM (`XXkem`، `XXkem-FS`، `XXkemEph`، `IKkem`، `IKkem-FS`، `IKkem2`)؛ الأسماء > 32 B تُجزَّأ بـ SHA-256، وXX/IK تُحشى بأصفار إلى 32 B | `found` |
| المقدمة / prologue | `0x57 0x41 0x06 0x03` (`"WA"` + 6، 3) تُمزج كـ prologue وتُكتب أولاً (`X/1jx.A04`)؛ ترويسة edge-routing اختيارية `45 44 00 01` + طول 3 بايت + معلومات التوجيه (التفضيل `routing_info`، Base64 بأعلام 3) | `found` |
| الحالة المتماثلة | `mixHash` SHA-256، HKDF-SHA256 (`1l8`/`1l9`، 64 B ▶ 32 + 32)، AES-GCM مع AAD = الـ hash الحالي، nonce = 4 بايت أصفار + عدّاد BE من 8 بايت | `found` |
| الرسائل | `HandshakeMessage` { ClientHello=2، ServerHello=3، ClientFinish=4 }؛ حقول `ClientHello` ephemeral=1، static=2، payload=3، useExtended=4، extendedCiphertext=5، paddedBytes=6؛ `ServerHello` ephemeral=1، static=2، payload=3، extendedStatic=4، paddingBytes=5، extendedCiphertext=6؛ `ClientFinish` static=1، payload=2، extendedCiphertext=3، paddedBytes=4، simulateXxkemFs=5؛ enum `pqMode` 0 UNKNOWN، 1 XXKEM، 2 XXKEM_FS، 3 WA_CLASSICAL، 4 WA_PQ، ... (`XXKEM_EPH` 9) | `found` |
| مصادقة الخادم | يُحلَّل `ServerHello.payload` المفكوك كـ `CertChain` (ورقة، وسيط)؛ فحوص الجهة المصدِرة / الرقم التسلسلي؛ الجذر المثبَّت `WhatsAppLongTerm1` (`X/2BZ`)؛ مفاتيح الخادم الثابتة (وPQ الثابتة) المتعلَّمة في التفضيلين `server_static_public`، `server_static_pq_public` | `found` |
| الجدول بايتاً ببايت مقابل التقاط | لم يُنجَز | `unknown` |

---

## 9. هوية الجهاز ومدخلات الإثبات والسلامة

### 9.1 المعرّفات والحالة الدائمة ("الجهاز نفسه" بالنسبة للخادم)
| الحالة | التخزين | العمر | المستوى |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`، `phoneid_timestamp`) | التفضيلات عبر `X/08H` | حتى مسح البيانات | `found` |
| `fid` (`phoneyid_id` + `\|` + طابع زمني) | التفضيلات (`X/Jar.B46`) | نفسه | `found` |
| `expid` (`perf_device_id`) | التفضيلات (`X/0x8`)؛ UUID من النوع 3 لـ `ANDROID_ID`، فيمكن اشتقاقه ثانية على الجهاز نفسه | نفسه | `found` |
| `access_session_id` | التفضيلات (`0DE.A09`)، UUID عشوائي كسول | الجلسة؛ `resetSessionId` | `found` |
| رمز الاستعادة `id` | الملف `rc2`، مفتاح لكل رقم | يبقى بعد الاستعادة فقط إن بقي الملف | `found` |
| `backup_token`، `foa_backup_token` | التفضيلات + Block Store + ملفات `*_v2` | قد يبقى Block Store بعد إعادة التثبيت على حساب Google نفسه | `found` |
| زوج Noise الثابت `authkey` | تفضيلات مغلَّفة بـ AndroidKeyStore | الجهاز | `found` |
| قناة الإصدار `rc` | enum `1dH`: RELEASE 0، BETA 1، ALPHA 2، DEBUG 3؛ هذا البناء يرسل BETA (1)؛ في Business `1ci/1cj` BETA 1 | البناء | `found` |

### 9.2 Play Integrity (`gpia`) وما يتصل به
| العنصر | التفصيل | المستوى |
|------|--------|------|
| الواجهة | Play Integrity القياسي (`IntegrityManagerFactory.createStandard` ▶ prepare / request) في `GpiaLowLatencyClient`؛ ثابت رقم المشروع السحابي `0x44711c14aa` (عشري 293955441834)؛ تفضيلات حفظ استدعاءات prepare / المشغّل `pref_last_gpia_prepare_call_timestamp`، `pref_gpia_prepare_call_count_in_last_inter...` | `found` |
| hash الطلب / nonce | Base64 (أعلام 3) لبايتات المفتاح العام `authkey`، عبر `Ovi`، `Ouq`، `OmA`، `GpiaLowLatencyClient.A02` | `found` |
| المعامل | `gpia` = بايتات UTF-8 لسلسلة من الصنف المشفَّر السلاسل `registration/core/integritysignals/F43FA254595FE297CBAE8` عبر coroutine `Cbd`؛ البوابة AB `0xea9`؛ لا token ▶ يُحذف المعامل؛ تحويل token إلى معامل `unknown` | `found` / `unknown` |
| enum حالة الاستخدام `X/N4U` | `registration_exist`، `registration_request_code`، `registration_register`، `registration_verify_security_code`، `ban_appeal_exist`؛ enum المستدعي `N5n` {REGISTRATION، APPEAL} | `found` |
| exist الاستئناف فقط | `gpia`، `_gg` (`gpia_native`)، `_gi` (`integrity_payload`)؛ الحرفي `_gp` المذكور في ملاحظات أقدم لا تطابق له في Java لكنه موجود في جدول السلاسل الأصلي | `found` |
| الأصلي | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`)، Play Integrity الكلاسيكي عبر JNI، `WCAAPISha256Create`، `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`)، السلامة الدورية (`_WCAAPIInitiatePeriodicIntegrityRequest`، `_WCAAPISendNonce`) | `found` (الأسماء) / `unknown` (البنية) |

تفاصيل مكدّس السلامة: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). الإنفاذ في جهة الخادم `unknown`.

### 9.3 إشارات الاتصالات وSIM والبيئة

معاملات الاتصالات وحالة الجهاز (`mcc`، `mnc`، `sim_*`، `network_*`، `roaming_type`، `cellular_strength`، `airplane_mode_*`، `device_ram`، `first_api_level`، `hasinrc`، `simnum`) مبوَّبة في 5.5. ربط SIM: وسم السجل `SIMBIND` في `performSameDeviceCheck`، و`sim_check` من استجابة AB-prop، و`sim_binding_warning` من register، والتفضيل `pref_cached_sim_status`، و`CheckIfReinstalledTask`، والقمع `reg_sim_binding_passed` (حرفيات `found`؛ الآلية `inferred`).

### 9.4 إشارات WASafe / WAFFLE وفحوص أخرى
| العنصر | التفصيل | المستوى |
|------|--------|------|
| `libwasafe.so` | يصدّر `WASafeSignalsConfigure`، `WASafeSignalsPrepare` (1092 B عند `0x103bf4`، يفكّ 14 اسماً مشوَّشاً، يضبط رموز الحالة `0x564d01..0a`)، `WASafeStatus`، `WASafeSignalsCreate` (1848 B عند `0x104058`، 17 مساراً مفكوكاً، 13 فحص `stat()`) | `found` (البنية) / `unknown` (الأسماء، الدلالات) |
| `libwasafedeps.so` | 8 صادرات `WASafeDepsCrypto*` (ضبط المفتاح العام للخادم، تشفير Base64)؛ الوصفة نفسها كـ L1 (`inferred`) | `found` / `inferred` |
| الوصول إلى التسجيل | المحدِّد `0x10` في `jvidispatchOOO` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release عبر dlsym؛ مفاتيح الخريطة الناتجة `unknown` | `found` / `unknown` |
| مرشّح المدخلات المحلي | `X/Mxs.A2y()` (AB `0x1f0a`) يقرأ `Settings.Global adb_enabled`؛ المعامل على السلك هو عدد `Settings.Global` المشوَّش وقت التشغيل (AB `0x1f3f`) | `found` / `inferred` |
| فحوص root / المحاكي | `00P.A0H` (`test-keys`، مسارات `su`) موجود؛ لا مفتاح root / محاكٍ في مجموعة معاملات exist / code / register؛ حدث WAM `WamAndroidRootedDeviceCheck` موجود | `found` (الغياب في المعاملات) |
| أخرى | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`، `X/NCF`)، Play Age Signals (`AgeSignalsService`، `X/Npx`، `X/Nnx`)، إثبات passkey عبر Credential Manager (`RegistrationPasskeyFinishRegisterMutation` `credential_create`، `key_attestation`)، JWT شفافية شيفرة App Bundle ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | `found` |

---

## 10. الأخطاء وحدود المعدل ومكافحة الإساءة (منظور العميل)

يُوثَّق منظور العميل فقط. العتبات والنوافذ والتقييم والمعنى الخادمي لأي سبب هي `unknown`. الصفوف تصف ما يعرضه العميل ويحفظه.

### 10.1 العَرَض / السبب / ردّ العميل
| العَرَض (على السلك) | السبب (بقدر ما يُظهره العميل) | ردّ العميل | المستوى |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`، الرمز 12) / 403 (`blocked`، الرمز 2) | مطابقة على مستوى النقل `Nok.A00(I)` | بلا إعادة محاولة، يُعرض كخطأ / حظر | `found` |
| HTTP 429 (`too_many`، 9)، 5xx، المهلات، أخطاء IO | النقل | إعادة المحاولة حتى 4 محاولات على النقاط القابلة لذلك، التراجع `rand*(n^2-1)*4 s` بسقف 60 ث، ثم مزوّدو fronting | `found` |
| `too_recent` (`/v2/code`، exist) | طُلب الرمز قريباً جداً لهذه الطريقة | حوار، عدّ تنازلي من `retry_after`؛ حالة exist رقم 11 تجدول أيضاً منبّه `REGISTRATION_RETRY` | `found` |
| `too_many` | طلبات كثيرة جداً لطريقة واحدة | تُقفل الطريقة، ويُعرض بديل (`showErrorOrOfferAnotherWay`) | `found` |
| `too_many_all_methods` | استُنفدت كل الطرق | تُقفل كل الطرق، القمع `verify-tma`، التفضيل `pref_fail_too_many_attempts`، عرض التواصل مع الدعم | `found` |
| `too_many_guesses` / `guessed_too_fast` (register، security) | إدخالات رمز خاطئة أو سريعة جداً | قفل حتى `guess_wait` / `retry_after`؛ القمع `verify-tmg` | `found` |
| `mismatch` / `incorrect` | رمز خاطئ | رسالة رمز خاطئ؛ تهدئة من `retry_after`، الافتراضي 60000 ms إن تعذّر التحليل | `found` |
| `stale` / `missing` | انتهى الرمز / لا رمز مسجَّل | "أُرسل الرمز منذ وقت طويل"، يُطلب مجدداً | `found` |
| `temporarily_unavailable`، `provider_timeout` | عَرَضي في الخادم / المزوّد | حوار عدّ تنازلي، مؤقت إعادة المحاولة | `found` |
| `provider_unroutable`، `no_routes` | لا مسار للطريقة / الرقم | حوار `noRouteSms` / `noRouteVoice`، الرجوع إلى voice أو طريقة أخرى | `found` |
| `flash_disabled` | مكالمة flash غير متاحة | الرجوع إلى voice | `found` |
| `next_method` / `next_method_required` | الخادم يوجّه إلى طريقة أخرى | التبديل إلى الرمز التالي من `fallback_methods` | `found` |
| `sms_required` (register) | يجب استخدام SMS | يطلب OTP عبر SMS (الحالة 4) | `found` |
| `send_sms` / `waiting_for_sms` | SMS صادر مطلوب / معلّق | `SendSmsToWa` (الحالتان 22 / 42) | `found` |
| `old_version`، `bad_token`، `invalid_skey` | العميل قديم جداً؛ رُفض `token` / حزمة المفاتيح (`inferred` من الأسماء) | حوار `version_upgrade`؛ سجل `/bad-token`، `/invalid-skey` | `found` / `inferred` |
| `blocked` (+ `violation_*`، `appeal_token`) | الرقم أو الجهاز محظور | S10 + `BanAppealActivity` عند وجود token استئناف ونوع مخالفة عددي (`VerifyPhoneNumber.A1f`)، وإلا حوار حظر (`O4x.A09/A0A/A0B`) أو `custom_block_screen`؛ لا يُميَّز المؤقت عن الدائم في هذه الطبقة | `found` / `unknown` |
| `security_code` | قفل التسجيل مضبوط | `VerifyTwoFactorAuth` (S7 / S18) | `found` |
| `device_confirm_or_second_code`، `second_code` | الدفاع عن الحساب | `DeviceConfirmationRegistrationActivity` (S13 / S14) | `found` |
| `challenge`، `challenge_email_start` | تحدٍّ مطلوب | إعادة recaptcha (النتيجة 21) أو تحدي البريد (S39 / S40) | `found` |
| `consent*`، `app_store_age` | بوابة العمر / الموافقة | عائلة `ConsentFlowActivity`، `/v2/consent` | `found` |

### 10.2 حفظ الحدود في جهة العميل
| العنصر | التفصيل | المستوى |
|------|--------|------|
| أعلام الفشل | `pref_fail_too_many`، `pref_fail_too_many_attempts`، `pref_fail_too_many_guesses` (`X/NvK.A00`) | `found` |
| سجل المحاولات | `pref_code_request_attempts` (`{m,t}`، نافذة 48 س) | `found` / `inferred` |
| منبّه إعادة المحاولة | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`؛ التفضيل `reg_retry_verification_timer_scheduled`؛ إعادة الاستقطاب `EnterPhoneNumberNotificationReceiver`، `OnboardingIncompleteReceiver` | `found` |
| قفل التحقق بخطوتين | `VerifyTwoFactorAuth.A09` يصنّف حالة إعادة الضبط (تسميات `NOT_ALLOWED`، 0-7 أيام، 7-30 يوماً، أكثر من 30 يوماً؛ العتبات `inferred` من التسميات) من `registration_wipe_type`، `_wait`، `_expiry`، `_server_time` | `found` / `inferred` |
| إشارات الانتظار على السلك | `retry_after`، `*_wait`، `guess_wait`، `min_poll`، `notify_after`، `wipe_wait`، `wipe_expiry_time`، `server_time`؛ الوحدات `inferred` كثوانٍ، وعتبات الخادم `unknown` | `found` / `unknown` |

### 10.3 إخفاقات أول تسجيل دخول إلى chatd بعد `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` يصبح `LoginFailureException(type, serverCode)`؛ حقول `X/1pO` تشمل `ageCollection`، `ageSource`، `ageTimelockJurisdiction`، `banAppealToken`، `banMessage`، `code`، `expiration_time`، `faqUrl`، `isEu`، `logout*`، `regInfo`، `violationReason`، `violationSourceAcct`، `violationType`.

المطابقة (`found`): 402 ▶ وسيط 13 (رمز فرعي 106)، 14 (107)، 15 (109)، وإلا 2، يُعاد كتابته إلى 17 / 18 للولاية القضائية `ID` (`0fh.A0M`)، السمات `code`، `expire`، `message`، `url`، `appeal_token`، `age_collection`، `age_source`؛ 403 ▶ 7 (`vt`، `violation_reason`، `appeal_token`، `is_eu`، `reg_info`)؛ 405 ▶ 3 (`expiration_time`)؛ 406 ▶ 5 (`code`)؛ 416 ▶ 11 (`vt`، `violation_reason`، `source_acct`، `appeal_token`)؛ 500..599 ▶ 4.

فروع المعالج (`X/0dw`): `perm-banned`، `U13Banned`، `U13Banned from OS age`، `U13 Banned PAA Pending`، `underage-account`، `wf-underage-account`، `VPC required timelock`، `age unknown timelock`، `not authorized`، `missing self LID`، `exception-password`، `login-back in progress` (السلاسل `found`؛ المعنى الخادمي `inferred`).

### 10.4 استئناف الحظر وإعادة استخدام exist

`BanAppealExistRequester` يرسل `/v2/exist` مع `context=ban_appeal`، `ban_appeal_token`، `token`، cc/in/lg/lc، `id`، `backup_token`، `gpia`، `_gg`، `_gi`، `recaptcha`، `fdid`، حزمة المفاتيح؛ الشروط المسبقة مسجَّلة (`no key bundle`، `attestation preparation failed`)؛ الإشارات من `BanAppealSignalsAggregator`، `BanAppealExistParamsCollector`، `FirstApiLevelSignalCollector`؛ الواجهة `BanAppealActivity` (الإضافات `is_eu_smb`، `appeal_request_token`، `ban_violation_*`)، حالات `BanAppealRepository` هي `IN_REVIEW`، `UNKNOWN_IN_CLIENT`؛ MEX `CreateEnforcementAppeal` (لم يُعاد التحقق منه في 2.27.2.2). `found`؛ انظر [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 معرّفات AB أخرى والقياس عن بُعد

معرّفات AB المرئية في شيفرة التسجيل بأسماء أو آثار مجهولة: 42669 `0xa6ad` ميزانية إعادة المحاولة على النقاط غير القابلة لها؛ 26242 `0x6682` QPL لنقاط reg؛ 24686 `0x606e` أيقونة الدعم؛ 17577 `0x44a9`؛ 16644 `0x4104` إعداد عددي (إعادات الاعتماد القابل للاكتشاف، `inferred`)؛ 47286، 35178، 30037، 30038، 30589، 32520، 39149، 36568، 38641؛ 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`، القارئ غير محدَّد الموضع). المعرّف `0xddc` (3548) في محلّل `/v2/code` هو `"ok".hashCode()`، وليس خاصية AB (`found`).

أحداث WAM (`found`): `wam_reg_init` 2046 (`X/MoT`)، `wam_registration_complete` 1342 (`X/Mou`)، `wam_login` 460 (`X/1pm`)، `login_dns_resolver` 4562 (`X/1Ta`)، `wam_otp_retriever` 3468 (`X/KnR`)، `wam_automatic_identity_verification` 3966 (`X/IDQ`)، `wam_wa_old_code` 3940 (`X/IDK`)، `wam_android_rooted_device_check` 3580 (`X/IDP`)، `wam_wa_fs_backup_token_event` 6790 (`X/IDh`)، `wam_email_event` 5236 (`X/IDk`)، `wam_passkey_event` 4696 (`X/IDn`)، `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`)، `wam_android_direct_migration_improvement` 6406 (`X/Mom`)، `wam_reg_contact_sync` 7512 (`X/MoX`)، `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

القموع: `/v2/client_log`، `/v2/pre_pn_client_log`، مسجّل القمع داخل التطبيق `X/ORn`، علامات QPL `reg_http_*`، `cac_age_*`، `cac_under13_*`، `cac_impossible_age_*`. انظر [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. ما بعد التسجيل

### 11.1 الجدول الزمني للعميل (الترتيب من حواف الاستدعاء وسلاسل السجل؛ التجاور `inferred`)
| الخطوة | المحفِّز | إجراء العميل | المقبض | المستوى |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`؛ الوضعان 4 / 5 يتخطّيان كتابة الحالة | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | `found` |
| 2 | `Nwq.A00` | تحديث backup token للحساب الجديد (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`)، وإنشاء متحقِّق autoconf إن كانت الطريقة معروفة | `X/Nwq`، `X/OgX`، `X/Jxx` | `found` |
| 3 | `Nwq.A01` | يتطلب JID الخاص بـ `login` وكذلك `lid` (وإلا `IllegalStateException`)؛ يخزّن `registration_jid`، `registration_lid` (أحداث الشذوذ `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | `found` |
| 4 | `Nwq.A01` | بدء الوضع السلبي (passive) (`RegistrationManager.A0H`، التفضيل `passive_connection_started`)، إلغاء منبّه `REGISTRATION_RETRY`، مسح الملف `login_failed`؛ `Nwq.A02` يمسح مؤقتات كل طريقة و`pref_reg_methods_order` | `RegistrationManager`، `X/0Fc.A0X` | `found` |
| 5 | `Nwq.A01` | المرحلة التالية من قائمة `pending` للخادم عبر `0tB.A00(list)`: إن احتوت `username` ▶ الحالة 56 وإلا 2؛ `passkey` مؤجَّل | `X/0tB` | `found` |
| 6 | انتهاء الحوار (`VerifyPhoneNumber.A17`) | جلب عروض الترقية السريعة (التفضيل `pref_has_fetched_qp_upsell`)، فحص عرض passkey المبكر، انتظار خصائص AB عبر الإنترنت مع مهلة (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | `found` |
| 7 | المرحلة 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) أو `RegisterName` | `ML3.A04/A0K` | `found` |
| 8 | `RegisterName` | وسم `reg_sim_binding_passed`؛ البحث عن نسخ احتياطية في Google / محلية؛ التحقق من اسم الدفع (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`، `CONTAINS_BLACKLISTED_EMOJI`، ...)؛ صورة اختيارية (المصادر emoji / meta_ai / ig / fb / gallery / camera)؛ `onProfileInfoSubmissionComplete` | `RegisterName`، `X/NX2` | `found` |
| 9 | `showNextScreen` | عروض الترقية (11.4)، تمهيدات الأذونات، الشاشة الرئيسية | `RegisterNameManager.A03/A04` | `found` |
| 10 | المُهيِّئ | `RegistrationInitializer.runInternal` (11.2)، يضبط `registration_state` على 3 | `X/OhN` (في Business `X/Gtx`) | `found` |

`RegistrationCompletedReceiver` (مُصدَّر، إذن توقيع `REGISTRATION`) ليس محفِّز التهيئة؛ سلاسله تخصّ حالة SMB / التثبيت المشترك (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (في النسخة العادية `X/OhN`)

مزامنة جهات الاتصال (`contact_sync_start`، `last_contact_full_sync`)؛ فحص جاهزية قاعدة البيانات واستعادة الرسائل؛ الانتقال إلى النشط (`setconnection/active`، IQ `<iq xmlns="passive" type="set"><active/>`)؛ تحديث قوائم البث والمدفوعات؛ جلب الصور مسبقاً؛ مزامنة البريد (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`)؛ خصائص AB `fetch_app_version`؛ تقرير إكمال التسجيل المعلّق (التفضيلات `pending_registration_completion_session_id`، `..._time`)؛ `A0J(3)` = verified؛ `registration_initialized_time`؛ الاشتراك في الأجهزة المتعددة (`MDOptInInitializer/forceOptIn`)؛ بيانات WFS / NTA من التفضيلات `pref_wfs_user`، `pref_wfs_pw`، `pref_wfs_id_sign`، `pref_nta_disclosure_id`؛ بوابات PAA / PMTA. `found`؛ المعاني `inferred` جزئياً.

### 11.3 حالة المصادقة والحساب المحفوظة (الأسماء فقط)
| العنصر | المخزن | المستوى |
|------|-------|------|
| JID / LID / cc / الرقم الوطني | التفضيلات `registration_jid`، `registration_lid`، `cc`، `ph` (`X/08H.A0m..A0p`) | `found` |
| `registration_state`، الطوابع الزمنية | تفضيلات البدء؛ `registration_success_time_ms`، `registration_initialized_time` | `found` |
| Edge routing | التفضيل `routing_info` (Base64) من `edge_routing_info`، يُعاد قبل مقدمة Noise، سقف 256 بايت (`X/1jz`) | `found` |
| زوج Noise الثابت ("authkey") | ملف التفضيلات `keystore` (مغلَّف بـ AndroidKeyStore)، التدوير `X/OYR` (`AuthkeyRotationManager`، شكل SetAuthkeyIq `unknown`) | `found` |
| PIN التحقق بخطوتين | التفضيلات `two_factor_auth_code`، `two_factor_auth_using_encryption` (الشيفرة `unknown`)، تفضيلات التذكير | `found` |
| الجهاز الموثوق، معلومات المسح | `pref_is_device_trusted`، `registration_wipe_*` | `found` |
| ذاكرات passkey المؤقتة | التفضيلات `reg_passkey_exists`، `reg_passkey_credential_id`، `reg_passkey_created_ts`؛ ملف مفتاح PRF الجذري `prf_derived_root_key.key` مغلَّف بمفتاح Android KeyStore | `found` |

تخطيط التفضيلات في جذر بيانات التطبيق: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 أول تسجيل دخول إلى chatd وعروض الترقية

تجميع `ClientPayload` (مزوّدو `X/1ae`؛ معاملات الاتصال `1ac` من `X/1Tr.A07` / `X/0fh`)؛ أرقام الحقول هي حقول `ClientPayload`، والقيم بالمصدر فقط:

| المزوّد | يضبط | المصدر | المستوى |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (في Business `X/1ec`) | `username`=1 (uint64 لجزء المستخدم في JID؛ قد يكون LID: السجل "using lid for login"، `product`=20 `WHATSAPP_LID`=4) | JID تسجيل الدخول في `1ac.A04` | `found` |
| `X/1e6` SessionInfoProvider | `passive`=3، `sessionId`=9، `shortConnect`=10، `lc`=24 | حالة الاتصال | `found` |
| `X/1hy` CompanionRegInfoProvider | `device`=18 فقط إن كان `registration_device_id` > 0؛ `devicePairingData`=19 فقط في مسار الرفيق | اقتران الرفيق | `found` / `inferred` (الأساسي) |
| `X/1bL` | `userAgent`=5، `memClass`=37، `yearClass`=36، `oc`=23 (احتياطي mcc / mnc `000`) | معلومات الجهاز | `found` |
| `X/1dt`، `X/1dx`، `X/1e9`، `X/1eA` | `trafficAnonymization`=40، `connectAttemptCount`=16، `connectionSequenceInfo`=43، `paaLink`=44، `pairedPeripherals`=47 | حالة الاتصال / التطبيق | `found` |
| لا مُعيّن في Java | `pull`=33، `lidDbMigrated`=41، `accountType`=42، `integrationAttestation`=50 | الملء الأصلي `unknown` | `found` (الغياب) / `unknown` |

النقل: ترويسة edge `45 44 00 01` + طول 3 بايت + blob التوجيه، ثم `57 41 06 03`؛ Noise XX مع هجين ML-KEM-512 اختياري (طول المفتاح العام TLV 800)؛ يُتحقَّق من `CertChain` للخادم مقابل `WhatsAppLongTerm1` (8.7). مدير الوضع السلبي `X/1TM`، `X/F6n` (إحصاءات الاستسلام / التعلّق). `found`.

عروض الترقية عند أول تشغيل (الترتيب كما هو موصول، `found`): عرض passkey المبكر مباشرة بعد التحقق (`passkey_reg_early_upsell_shown`؛ أسباب عدم الأهلية `gms_too_old`، `device_not_secured`، `play_services_disabled`، `android_too_old`، ...)؛ عرض البريد (`EmailEducationScreen`، `RegisterEmail`، `VerifyEmail`، يُتخطّى إن عُرض عرض passkey)؛ عرض backup-token (`BackupTokenEducationScreen`؛ قوالب QP `whatsapp_reg_upsell_add_email`، `wa_reg_upsell_backup_token`)؛ عرض passkey المتأخر (`passkey_reg_late_upsell_shown_with_education`)؛ عرض كلمة المرور (`PasswordUpsellEligibility`)؛ تمهيدات الأذونات والإشعارات (`RegPermissionsExplainerActivity`، `RegNotificationPermissionPrimerActivity`).

### 11.5 سطح IQ وMEX بعد التسجيل

كل IQs تمرّ عبر chatd. اسم نقل MEX هو `whatsapp-android-mex`؛ doc_ids من كتالوج المعرّفات المحفوظة في 2.27.2.2؛ أشكال الاستجابة غير أسماء الحقول المسجَّلة `unknown`؛ لا doc_id بمستوى `tested`. مفردات الـ stanza: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| العملية / IQ | الغرض | ملاحظات / doc_id | المستوى |
|---------|---------|----------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | مغادرة / دخول الوضع السلبي | `X/2B3` | `found` |
| `<iq xmlns="encrypt" type="set">` | رفع prekeys: `registration`، `type`، `identity`، `list{key{id,value}}`، `skey{id,value,signature}`، دفعة PQ (`pq_list`، `pq_last_resort_key`؛ السجل `uploadPqKeys=`، `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | `found` |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`، `email` | قراءة / ضبط PIN التحقق بخطوتين وبريد الاستعادة | `X/1Nt`، `X/1Nr.A07` | `found` |
| `confirm_email` (`context` تهيئة / إعدادات) | تأكيد بريد الحساب | `EmailVerificationXmppMethods.A03` | `found` |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | رفع backup token | `X/JNS` | `found` |
| `<iq xmlns="passkey">` get / set | `credential_create`، `credential`، `key_attestation`، `smax_id` | `PasskeyServerApiImpl` | `found` |
| `w:biz` business_profile | Business فقط | `X/Gtx` | `found` |
| MEX `GetTwofaQuery` `27607098285573573`، `SetTwofaMutation` `28092515560345874`، `GetRegMethodsInfoQuery` `28676776871949577` | حالة التحقق بخطوتين / الطرق | | `found` |
| MEX `AccountLogoutMutation` `26863447609979194`، `AccountLoginMutation` `27298465499757127` | خروج الأساسي / العودة لتسجيل الدخول (الحالتان 50 / 51) | `LogoutManager` | `found` |
| MEX `UsernameSet` `27108705368767936`، `UsernamePinSet` `25529696019976770`، `UsernameCheck` `28847520141576154`، `UsernameGet` `39273761942272284` | username (الحالة 56؛ التدفق `inferred`)؛ انظر [WA_USERNAME.md](WA_USERNAME.md) | | `found` |

عمليات أخرى في مجال التسجيل (كلمة المرور، passkey، الجهاز الموثوق، عروض الترقية، العمر، WAMO، token ACS) في 14.2.

### 11.6 التحقق بخطوتين وكلمة المرور والأجهزة المتعددة والنسخ الاحتياطي

PIN التحقق بخطوتين (`two_factor_auth_code`) يُضبط بعد التسجيل في الإعدادات (`SettingsTwoFactorAuthActivity`)؛ أثناء التسجيل يُتحقَّق من PIN عبر `/v2/security` أو `/v2/register`. كلمة المرور: (أ) مغلّف `#PWD_WA:11` بمفتاح RSA للخادم (8.6)، (ب) كلمة مرور Meta القانونية عبر `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`، (ج) آلات حالة OPAQUE aPAKE في `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`؛ الصلة بطفرات كلمة المرور غير مثبتة). ترقية PIN إلى كلمة مرور عبر `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. الجهاز الموثوق: تفضيلات الخانة؛ إلغاء الثقة بـ `REREG` عند إعادة التسجيل.

`RestoreFromBackupActivity` (حالة التحقق الثاني 24 ▶ `code_verification_mode` 4 عبر IQ `verify_pn`)، ومطالبات مفتاح النسخ الاحتياطي المشفَّر، و`RestoreFromConsumerDatabaseActivity`، و`MigrationStartTransferActivity` (ترحيل التطبيق الشقيق)، ونقل الدردشات (`ChatTransferActivity` ▶ الحالات 38 / 25 / 49 / 7)، واستعادة نسخة جهات الاتصال الاحتياطية (`ContactsBackupRestoreManager`). التسجيل الأساسي لا يرسل `devicePairingData`؛ اقتران الجهاز المرتبط تدفق منفصل ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` كما هو موسوم.

---

## 12. فروق Business (w4b)

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) يستخدم البروتوكول وجدول نقاط النهاية ومفتاح حالة `Main` نفسها بمعرّفات أصناف مختلفة (`found`؛ طابِق بالمقبض).

| الدور | النسخة العادية | Business |
|------|----------|----------|
| جدول نقاط النهاية / باني الطلب / باني الجسم / حزمة المفاتيح | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (المسارات الـ 16 نفسها، `ENC`، `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| الواجهة / عميل HTTP / إعداد النقاط | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (جدول الأسماء المستعارة `X/Fiz`) |
| الإثبات / مخزن المفاتيح / خريطة الأسباب / صنف token | `X/Nqv`، `X/18X`، `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`، `X/188`، `X/187` / `X/GAu` / `X/Ftd` |
| جدول URL / غلاف Tigon / silent auth / مُطلِق حالة الموجّه | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`، عميل Gpia | `smali_classes12` | `smali_classes9` (44389 سطراً)، `smali_classes17` |

| الموضوع | سلوك Business | المستوى |
|-------|--------------------|------|
| المضيفات، التثبيتات، ملف fronting | لا فرق؛ `Fhx` له الصفوف الـ 15 نفسها؛ `domain_fronting_providers.tsv` وإعداد أمان الشبكة متطابقان | `found` |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | `found` |
| `token` | اسم الحزمة `com.whatsapp.w4b` ومورده المضمَّن الخاص يدخلان في مدخل HMAC، فتختلف tokens عن النسخة العادية | `found` |
| `vname` | بروتوبف شهادة الاسم الموثَّق كمعامل Base64url في `/v2/register`؛ السجلات `verifyCode/vname-attached` / `vname-absent` | `found` |
| الأسباب | `limited_release` (26) له معالجات مخصصة في Business (`onVerifyGenericCodeErrorLimitedRelease`، حالة exist "limited-release")؛ `biz_not_allowed` (25) في الخريطتين؛ حرفي إضافي واحد `send_sms` في جهة التحليل | `found` |
| فروق الواجهة | لا سلاسل `preloads_app_manager_id`، `preloads_attribution`، `jest_e2e`، ولا `verifySecurityCodeViaRegister` مستقل (موضعه في مكان آخر `unknown`) | `found` / `inferred` |
| أنشطة إضافية | `businessregistration.OnboardingActivity`، `MigrateFromConsumerDirectlyActivity`، `MigrationConfirmTransferActivity`، `RequestPermissionFromSisterAppActivity`، إنشاء ملف SMB تحت `registration/smb/profilecreation/*` | `found` |
| `RegisterName` / EULA | خطوات ملف SMB (اسم النشاط، الفئة، العنوان، الوصف)، `ProfilePhotoReminderManager`؛ روابط شروط وخصوصية Business | `found` |
| الترحيل المباشر من النسخة العادية | Business يطلب عبر IPC مع التطبيق الشقيق (`MigrationRequesterBroadcastReceiver`، content providers؛ مانيفست النسخة العادية فيه `MigrationContentProvider` وBusiness لا)؛ الإضافة `is_from_direct_migration_flow` | `found` |
| ما بعد التسجيل | `RegistrationInitializer` `X/Gtx` يضبط ملف `w:biz` التجاري (v=3) ويبثّ `com.whatsapp.SMBRegistrationCompleted` (الإضافة `jid`)؛ التعايش (`coex_products`، `coex_usecase`، `CoexReregReonboardingInitializerImpl`) | `found` |
| سلوك الخادم لـ Business | غير قابل للرصد ساكناً | `unknown` |

انظر أيضاً [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. الطبقة الأصلية (JNI والمكتبات والدوال الرئيسية)

العناوين هي عناوين Ghidra الافتراضية في `libwhatsapp.so` 2.27.2.2 (8,601,656 بايت).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

حتى في مسار Kotlin تُدخَل المكتبة الأصلية: `O52.A0v` يهيّئ `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`) و`O52.A0W` يدمج خريطة الإشارات الأصلية. القيمة الافتراضية لأعلام المحدِّد `unknown`.

| المكتبة | الدور في التسجيل | المستوى |
|---------|----------------------|------|
| `libwhatsapp.so` (24,944 دالة مفرَّغة) | جدول JNI (49 دالة أصلية)، محرك WCR (WhatsAppCoreRegistration)، GPIA، فحوص السلامة، جدول السلاسل، AES-GCM من mbedTLS، `curve25519_scalarmult` | `found` |
| `libwhatsappmerged.so` | حاويات MCF / MCI، واجهات base64 والسلاسل؛ سلاسل ML-KEM / Noise؛ لا منطق تسجيل | `found` / `inferred` |
| `libcurve25519.so` | الدوال الأصلية لـ `NativeCurve25519Provider` (X25519 / XEdDSA / VOPRF) | `found` |
| `libwasafe.so`، `libwasafedeps.so` | إشارات WASafe، ECIES الخاص بـ WAFFLE (`WASafeDepsCrypto*`)، تُستدعى عبر dlsym من `libwhatsapp.so` | `found` |
| `librust.so` | سلاسل عميل OPAQUE / vesta، `jni_registration` (حزمة JNI غير ذات صلة)؛ لا شيفرة نقطة نهاية تسجيل | `found` / `inferred` |
| `libohai.so`، `libsodium.so`، `libvoprf-*.so`، `libtransparency.so`، `libvesta_client_jni.so` | لم يُعثر على استخدام في التسجيل | `found` (الغياب) |
| `libSecureComponent.so` (الجزء المنفصل للنسخة العادية)، `libdgw-tigon-service.so` | لم تُفحص / الدور مبني على الاسم | `unknown` |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) فيه 97 دالة: 49 `static native jvidispatch<sig>` (من Java إلى C، أول وسيط int/long هو محدِّد؛ تُسجَّل عبر `RegisterNatives`، عناوين الـ stub `0x444080..0x44ed20`) و48 دالة Java ساكنة، منها 30 استدعاءً عكسياً `jnidispatch<sig>` تُبحث بالاسم. `X/0fP` (استدعاءات AndroidRegistration العكسية) فارغ؛ النتائج تصل عبر `X/NAr` / `X/Mz4`. صنف مهمة Java ينتظر على `CountDownLatch.await(60000 ms)` (`found`).

| عائلة JNI / المحدِّد (VA الـ stub) | مهمة Java / المستدعي | الطلب الأصلي | المستوى |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`، `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | `found` |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | `found` |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | `found` |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`، `O52.A0r/A0s` | `/v2/register` | `found` |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | `found` |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`، `Mz8`، `MzH`/`MzE`، `Mz9` | `/v2/autoconf`، `/v2/wfs`، `/v2/consent`، `/v2/pre_pn_client_log` | `found` |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0، 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`، `_fetch` | `found` |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | `found` |
| `IOO` 0، `IOOO` 0، `OOO` 0x10، `IIDOOOO` | `X/1W1.A04`، `O52.A0v`، `O52.A0W`، صنف integrity-signals | تهيئة مدير WCR (`0x4710d8`، `0x451a74`)؛ تخزين ثلاثية prekey الملاذ الأخير PQ؛ خريطة إشارات الجهاز / السلامة الأصلية (`FUN_004579f4`)؛ توليد معامل GPIA (`0x4642d0`) | `found` |

الاستدعاءات العكسية للنتائج: `NAr.A00` سجل pre_pn، `A01` سجل العميل، `A02` passkey_auth، `A03` fetch، `A04` send، `A05` challenge، `A06` wfs، `A07` abprop، `A08` consent، `A09` exist (الأكبر)، `A0A` code، `A0B` register (يشمل `coexProducts`)، `A0C` security، `A0D` autoconf، `A0E` autoconf_verifier (`found`؛ أدوار المحدِّدات 1 و8-0xb `inferred`).

| VA | الاسم (المستعاد) | الوظيفة | المستوى |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | يحمّل معرّف التسجيل، prekey الهوية / الموقَّع، مفتاح المصادقة | `found` |
| `0x467e3c`، `0x467fd8`، `0x467b08`، `0x4689ec` | `WCRBuildURL`، `_WCRRegistrationDoExecuteRequest`، `WCRCreateURLRequest`، `WCRBuildQueryString` | المضيف + المسار من جدول السلاسل؛ الإدراج في طابور MCI؛ POST بجسم `ENC=<enc>` و`&H=` عند ضبط بت العلم 0 (العلم 0 لـ abprop وclient_log وسجل pre_pn)؛ ضمّ بترميز نسبة مئوية | `found` |
| `0x468c18` | `WCREncryptQuery` | X25519 مؤقت، ECDH مع المفتاح المضمَّن 32 بايت، AES-GCM (`0x489f44`)، Base64 آمن للـ URL | `found` |
| `0x46aaa0`، `0x46ac0c`، `0x46ae60`، `0x46b0cc` | `WCRAddCommonParams`، `WCRAddIdAndBackupToken`، `WCRAddKeyBundleParams`، `WCRAddTokenAndAdId` | `cc`، `in`، `lg`، `lc`، `fdid`، `expid`، `access_session_id`؛ `id`، `backup_token`؛ حزمة المفاتيح؛ `token`، `advertising_id` | `found` |
| `0x46b16c`..`0x46ec24` | محلّلات status / نوع تسجيل الدخول / الاستجابة / السبب / حقول الحظر / اسم الطريقة / `second_factor_methods` | مجموعة status {`ok`، `sent`، `fail`، `attached`، `verified`}؛ نوع تسجيل الدخول {`new`، `existing`}؛ 14 اسم طريقة (`any`، `sms`، `voice`، `flash`، `autoconf`، `wa_old`، `captcha`، `email_otp`، `passkey`، ...)؛ محلّل السبب له 49 قيمة | `found` |
| `0x48cb78`، `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`، `_WCIRetryingHTTPDataCompletionHandler` | إعادة كتابة fronting لـ `{PATH}` / `{QS}`؛ إعادة المحاولة عند HTTP >= 500 / خطأ، المضيف الاحتياطي `vx.whatsapp.net`؛ الحد الأقصى للمحاولات والتراجع لم يُفكّا | `found` / `unknown` |
| `0x488578`، `0x89e1bc` | `WCIDecryptString(idx)`، `curve25519_scalarmult` | فك تشفير جدول السلاسل؛ أولية X25519 | `found` (الاسم `inferred`) |

مفردات status والسبب الأصلية فقط خارج جسر Kotlin: status `verified`، الطريقة `captcha`، الأسباب `app_store_age`، `consent_underage_block`، `consent_impossible_age`، `consent_parent_block`، `challenge_email_start`، `disabled`، `flash_disabled`، `old_platform`، `biz_not_allowed`، `code_checkpoint`، والمفاتيح `icdc_*`، `wa_device_id`، `devices`، `ent_access_token`، `ent_canonical_fbid`، `invited_user_hash`، `idv_token` (بنية قائمة أجهزة ICDC، على ما يبدو لمسار غير مُشار إليه؛ `found` كانتماء إلى مجموعة، والتفسير `inferred`).

جدول السلاسل الأصلي المشفَّر: `FUN_00488578(idx)` يفكّ المدخل `idx` من جدول من 104 مدخلات (AES-128-ECB عبر mbedTLS، المفتاح مخزَّن بجانب كل مدخل؛ تعتيم لا سرية، `inferred`). الفئات المفكوكة (`found`): مسارات نقاط النهاية (كل مسارات Java الـ 16 عدا `/v2/invite_preview`؛ و`/v2/acverify*` في كليهما غائبة)، `https://v.whatsapp.net`، `ENC`، `H`؛ مدخلات بلا محمِّل في التفريغ (إمكانية الوصول `unknown`): `/v2/captcha_verify`، `/v2/fb_icdc_fetch`، `/v2/fb_register_v2`، `/3p/interop_reg`، `/3p/interop_msgr_reg`، ثلاثة مضيفات `reg-e2ee` من عائلة Meta؛ نقل قياس WAM عن بُعد (ليس تسجيلاً)؛ مسارات فحوص root / المحاكي / monkey؛ فحص hash الـ APK؛ مفاتيح إشارات السلامة (`_dh`، `_lh`، `_ln`، `_iln`، `_isb`، `_is`، `_icr`، `_das`، `hwfp`، `_p`، `_ip`، `_n`، `_gg`، `_acg`، `_acj`، `_gi`، `_gp`، `_ga`، `_ge`، `_gs`، `em`، `ai`، `ap`، `ae`، `mu`، `mp`، `bi`، `sv`، `sb`، `su`، `aid`، `did`).

خريطة الإشارات الأصلية (`OOO` المحدِّد 0x10، `FUN_004579f4`) تجمع نسخ إشارات Google (`_gg`، `_gi`، `_gp`، `_ga`، `_ge`، `_gs`)، ومعرّف الأتمتة / الإقلاع، وفحوص `su` / المحاكي، وhashes المكتبات والتطبيق، وhashes المكتبات المحمَّلة و`em` من WASafe (محكومة بقيم WAJ المنطقية في الإعداد). القيم لا تُفسَّر؛ وأي المفاتيح تصل إلى طلبات `/v2/*` `unknown`. سمات طلب GPIA: `token`، `sha256`، `packageName`، `code`، `retries` (`0x465220`). التشفير الأصلي: مفتاح الخادم المثبَّت والبنية نفسهما كما في 8.1؛ Curve25519 / XEdDSA عبر `libcurve25519.so` وmbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`)؛ prekey ML-KEM-1024 عبر `KEMKeyPair.generateNative` (`0x2e6e0c`)؛ آلات حالة OPAQUE (`WESOpaqueClient*`) في `libwhatsapp.so` / `librust.so`. لا توجد مصافحة Noise للتسجيل في الطبقة الأصلية لنداءات REST. نتائج المكتبات: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. سطح ما قبل التسجيل

### 14.1 الأسطح والروابط العميقة
| السطح | متى يعمل / الشبكة | المقبض | المستوى |
|---------|---------------------|--------|------|
| تحليل install-referrer | أول تشغيل بعد التثبيت من Play؛ لا شيء | `X/JyD` (في Business `X/GtI`) | `found` |
| الروابط العميقة إلى التسجيل | رابط من المتصفح / SMS / Instagram؛ لا شيء حتى `/v2/exist` | `DeepLinkActivity`، `X/Hsh` | `found` |
| EULA / شروط الخدمة / الخصوصية | الحالة 0؛ لا شيء عند القبول (يُضاف `tos_version` إلى الطلبات اللاحقة) | `EULA`، `X/Nlw` | `found` |
| إدخال الهاتف والتحقق | الحالة 1؛ `/v2/exist` بعد التحقق | `RegisterPhone`، `X/JRK`، `X/18d` | `found` |
| خصائص AB قبل chatd | حول exist، يومياً؛ `/v2/reg_onboard_abprop` | `O52.A06`، `PreChatdABPropsUseCase`، `X/OWi` | `found` |
| معاينة دعوة المجموعة | رابط دعوة على تثبيت جديد؛ `GET /v2/invite_preview` | `X/NpY`، `X/OfY` | `found` |
| الموافقة / العمر | يعيد exist أو code حالة الموافقة؛ `/v2/consent` + عمليات MEX للعمر | الجسر `A06/A09/A0V`، `dobverification/*` | `found` |
| البديل الشبكي | فشل HTTP / الاتصال؛ مضيفات fronting، `g-fallback`، وكيل المستخدم | `RetryingHttpClient`، `X/1UD`، `X/0h5` | `found` |

الروابط العميقة (`found`): الاسم المستعار لروابط التطبيق `com.whatsapp.VerifyOtpDeepLink` لـ `https://v.whatsapp.com` و`https://b.whatsapp.com` ▶ `DeepLinkActivity`؛ `DEEP_LINK_WEB_SIGNUP` (رمز من 6 أرقام ▶ التفضيل `web_registration_otp`، `context=web_registration`)؛ `DEEP_LINK_SERVER_INVITE` (الاستعلام `sc`، 10 أحرف أبجدية رقمية ▶ `server_invite_otp`، `context=invite_registration`)؛ `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (الاستعلام `ubc`، 6 أرقام ▶ `unban_otp`، `context=unban_registration`)؛ `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`)؛ روابط إعداد الوكيل، ورمز نقل الدردشات، وربط الرمز، وإسناد التنزيل. مفاتيح install-referrer تشمل `utm_source`، `wame_code`، `1on1_invite_code`، `invite_code` (▶ `GET /v2/invite_preview type=public_group`)، `event_code`، `org_invite_token` (▶ `type=org`)، `qr_code`، `pre_reg_gc` (▶ `type=group_creation`)، `wsu` (▶ `web_registration_otp`)، `server_invite_code`، `unban_code`، `wa_web_visit_id`، `bct` (backup token)، مفاتيح المطالبة بـ username. مرشّحات أخرى: `WhatsAppVpcEntryActivity` (موافقة الوالد)، `TpalOAuthRedirectActivity`، `cuif.ConsentActivity`؛ مستقبِلات إعادة الاستقطاب `EnterPhoneNumberNotificationReceiver`، `OnboardingIncompleteReceiver`، `RegRetryVerificationReceiver`، `PreRegNotificationLearnMoreReceiver`. التفصيل: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md)، [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

كشف الدولة والتحقق: `res/raw/countries.tsv` (243 صفاً × 24 عموداً؛ رمز ISO، رمز الاتصال، قائمة MCC، الأطوال المسموحة، بوادئ trunk، مجموعات الصيغة، عمود منطقة الشروط `row` / `eu` المستخدم في قرار advertising-id)؛ المدقّقات `X/JRK.A00(cc, number)` (في Business `X/GOM`) مع نسخة libphonenumber داخل DEX؛ الدولة الافتراضية من SIM؛ حوار تأكيد الرقم قبل `/v2/exist` (`found`). EULA: روابط الخصوصية / الشروط، نص المنطقة، فحص الساعة (`EULA/clock-wrong`). تغيير الرقم: `ChangeNumberOverview` ▶ `ChangeNumber`، `old_phone_number` في النداءات اللاحقة، شاشات إخطار جهات الاتصال، `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`، stanza الإخطار `unknown`). حذف الحساب: `DeleteAccountActivity` / `DeleteAccountV2Activity`، IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`؛ صيغة الاستجابة `unknown`)، حالة البدء البارد 6. نسيان PIN: `VerifyTwoFactorAuth.ForgotPinDialog`، `wipe_type` offline / full، الانتظار من `wipe_wait`، إعادة ضبط `/v2/security` بـ `wipe_token`. انتهاء البناء: `Roadblocks/regularExpirationDate` الساكن (`X/0A7`) 2027-02-01 للنسخة العادية، ويتجاوزه `software_forced_expiration` المدفوع من الخادم؛ `minSdkVersion 23`، `targetSdkVersion 37` (`found`).

### 14.2 عمليات `w:mex` حول التسجيل (doc_ids كما في research archive)

استعلامات Pando محفوظة عبر `WaMexCallBuilder`؛ المخطط `whatsapp-android-mex` (عمليات www: `whatsapp-android-www`)؛ doc_ids هي قيم كتالوج Android لـ 2.27.2.2 (`found`، قورنت بكتالوج 2.26.49.6). المتغيرات الموسومة "(source)" مأخوذة من مصدر عميل طرف ثالث فقط؛ حقول الاستجابة المتداخلة `unknown`؛ لا شيء `tested`. الطفرات (mutations) احتفظت بـ doc_id من قيم المصدر الأقدم حتى 2.27.2.2؛ أما الاستعلامات فقد دارت. الكتالوج الكامل وتاريخ الدوران: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| العملية | doc_id (2.27.2.2) | المتغيرات / جذر الاستجابة | المستوى |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | لا شيء؛ `xwa2_has_password` (قيمة المصدر `25379221318423478` قديمة) | `found` |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source)؛ `xwa2_set_password`، `xwa2_check_password`، `xwa2_delete_password` | `found` |
| `GetRegMethodsInfoQuery` | `28676776871949577` | لا شيء؛ `xwa2_get_reg_methods_info`: `has_pin`، `password.has_password`، `eligibleForPinToPasswordUpgrade` | `found` |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 لسلسلة محلية)، `twofa_enabled` | `found` |
| `WaPasswordEncryptionKeyQuery`، `XfbWaCreatePasswordMutation`، `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | `found` |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | لا شيء؛ `xwa2_passkey_exist_response`، `xwa2_passkey_list_exist_response` (قيم المصدر الأقدم قديمة) | `found` |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`، `authenticator_data`، `client_data_json`، `signature` (source)؛ delete: `credential_id` | `found` |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (إضافةً إلى `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`، `attestation_object`، `client_data_json` (source) | `found` |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`، `device_name`، `last_ts`، `latitude`، `longitude`؛ untrust `reason=REREG` (2.26.36.1)؛ موضع الاستدعاء `RegTrustedDeviceGraphQLHelper` | `found` |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`؛ `xwa2_dynamic_reg_upsells` (الأسماء القديمة غائبة من smali: `inferred`) | `found` |
| `RegAccountTransferVerifyTokenMutation`، `GetWaOldResponse` | `7580940708621318`، `25784374561179853` | `token`؛ لا شيء (`expiry_tts`) | `found` |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`؛ `verifier_id`، `confidence`، `auth_challenge` | `found` |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | `found` |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | `unknown` (الأخيرة فقط لها موضع استدعاء) | `found` (1 من 3) |
| `TosSetResult`، `FetchUserNoticesByID`، `WamoFetchAdhocNoticeById` | `25225843213776555`، `24915568951426291`، `24836056786043942` | `tos_id`، `result`، `notice_stage`، `dependent_id`؛ `notice_ids` | `found` |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`، `token`، `scopes` | `found` |
| `GenerateLinkingDataBundle`، `GetCacheableUnlinkedDataBundle`، `GetUnlinkedDataBundle`، `GetDsbInfo`، `GetUnpauseWithoutFoaNonce` | `29616293324638717`، `28227909353555527`، `27312253971806041`، `24832343819719050`، `29267872862838654` | لا شيء (حقول أهلية NTA) | `found` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | لا شيء / `version` | `found` |
| `WWWGetNonceForCompanionDevice`، `WWWExchangeNonceForAccessToken`، `WWWTradeNonceForAccessTokens`، `WWWCreateAccessToken`، `WWWCreateUser`، `WWWDeleteUser`، `WWWGetCertificates`، `WWWValidateCanonicalUser` | `24635485196143064`، `25727187160203620`، `24184092467936760`، `7956082757804344`، `8548056818544135`، `7989555047767245`، `26134625216181237`، `26336216866031557` | `nonce`، `nonces`، `user_id`، `input`، `token` (عائلة token ACS) | `found` |
| `WWWTriggerAcountRecovery` (الإملاء إملاء WhatsApp) | `24896267680055094` | `phone_number` (source)؛ `nonce_encryption_key`، `use_case`، `registration_trace_id`، `request_id` (التطبيق، [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) القسم 9) | `found` |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`؛ موضع الاستدعاء `LogoutManager` | `found` |
| `GetAccountEmailStateQuery` | `40577184611896434` | `unknown`؛ جديدة في 2.27.2.2 (غائبة من كتالوج 49.6)، سلسلة smali في `X/5OF`؛ صلة التسجيل `inferred` من الاسم | `found` |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | `unknown` | `found` |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`؛ `groupJid`، `phoneNumbers`، `emails` | `found` |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | رمز الدعوة من المُحيل | `found` |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | `found` |
| `ReportSimStatus` | `36650869897861120` | `sim_status`، `force_logout`، `device_network_state`، `source` + قياسات شريحة SIM (`SimStatusMexReporter`) | `found` |
| `UserCountryCodeGet`، `WaVerifyDeepLinkQuery` (www)، `OhaiKeyConfigQuery` | `28521691434198653`، `29667450026226787`، `24125252010416736` | `input` (lids)؛ `platform`، `release_channel`، `url`؛ لا شيء (لا إشارة من أصناف التسجيل) | `found` |

المعرّفات الموجودة في مصدر الطرف الثالث فقط (`GetImagineMeOnboarded` `25082125671408942`، `DeleteImagineMeOnboarding` `7106989772737677`) لا تظهر في أي كتالوج رسمي ولا في 2.27.2.2؛ والمصدر نفسه يضمّن معرّفات أخرى لـ `SelfContactsQuery`، `SuggestedContactsV2`، `UsyncQuery` غير قيم Android `29166244983007672`، `29369474772663779`، `29124469490552615` (قيمة ثالثة مختلفة لكل بناء، فتفسير "WA Web مقابل Android" غير مدعوم). `CreateEnforcementAppeal` وعمليات جهات الاتصال (`ContactsUploadMutation`، `ContactsBackupMutation`، `ContactsBackupQuery`، `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)، [WA_USYNC.md](WA_USYNC.md).

---

## 15. التغييرات مقارنة بـ 2.26.36.1 / 2.26.49.6
| # | الفرق | الاتجاه | المستوى |
|---|-------|-----------|------|
| 1 | 16 مساراً `/v2/*` + `ENC` + `H` (XOR `0x12`)؛ `/v2/acverify*` غائبة (وفي 49.6 أيضاً)؛ تأكيد الدفاع عن الحساب عبر `/v2/device_logout_send` / `_fetch`؛ `reg_onboard_abprop` هو الجلب المسبق لـ AB (كان مُطابَقاً خطأً)؛ `/v2/wfs` و`/v2/invite_preview` موجودتان (`invite_preview` أُضيفت في 49.6) | مصحَّح | `found` |
| 2 | الجسم `ENC=` (+ `&H=` + `Authorization`)؛ خريطة سياسة لكل نقطة `NJz` / `NfT`؛ عميل إعادة محاولة Kotlin باستراتيجيات fronting وتراجع تربيعي (36.1 قالت "أُسّي") | توثيق جديد | `found` |
| 3 | حزمة المفاتيح على كل طلب جسر عدا `pre_pn_client_log` (36.1: register فقط)؛ `e_pq_last_resort_{id,val,sig}` فقط عند وجود الثلاثة (أُضيفت في 49.6)؛ `e_keytype` `{5}` أُعيدت قراءته | مصحَّح | `found` |
| 4 | مدخل كلمة مرور `token` = اسم الحزمة + المورد المضمَّن (36.1: المورد فقط) | مصحَّح | `found` |
| 5 | `expid` = `perf_device_id` المحفوظ (36.1: عشوائي لكل طلب)؛ `fdid` = UUID عشوائي `phoneid_id`؛ `fid` = `phoneyid_id\|ts` | مصحَّح | `found` |
| 6 | الاستجابة `type`: `new` / `existing`؛ `login` بدل `new_jid`؛ status `verified` في المحلّل الأصلي فقط | مصحَّح | `found` |
| 8 | معاملات جديدة منذ خط الأساس: `client_metrics`، `gpia`، `cred_token`، `tos_version`، `entrypoint`، `old_phone_number`، كتلة قياس SIM / الجهاز، `recaptcha`، `vname`، `passkey_login_status`، `coex_*`، `lid_blocklist`، `sim_binding_warning`، `next_method_required` | جديد | `found` |
| 9 | إعادة هيكلة حزمة الواجهة تحت `app/`، `verification/`، `core/`، `ui/task/` (`com.whatsapp.registration.ui.task`، أسماء واضحة؛ 36.1: `p152ui/task`)؛ جديد: `simbinding/*`، `RegLinkChoiceActivity`، `NtaPhoneNumberPicker`، `DeepLinkAutoVerifyUseCase`، `RequestServerDrivenOtpCodeBottomSheetFragment`، `PreChatdABPropsUseCase`، أصناف عروض passkey / كلمة المرور / QP | هيكلي | `found` |
| 10 | اختيار الطريقة تقوده الخادم (`fallback_methods`، `recommended_method`، `num_visible_dbs_methods`)؛ أكثر من 15 رمزاً مقابل sms / voice / flash / wa_old | موسَّع | `found` |
| 11 | حروف الجسر أُعيد ترتيبها مقارنة بـ 36.1؛ `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` غائبتان | جدول 36.1 قديم | `found` |
| 12 | دورة حياة LID (`RegistrationManager/lid-lifecycle/*`): `login` و`lid` كلاهما مطلوب بعد register؛ قد يكون username في chatd هو LID | جديد | `found` |
| 13 | جدول أنماط Noise الـ 12 دون تغيير؛ prologue `57 41 06 03` مقروء في `X/1jx.A04` (مصادر research archive الأقدم اختلفت بين `[5,2]` و`[5,3]`)؛ ترويسة edge `45 44 00 01` | موضَّح | `found` |
| 15 | عملية `w:mex` جديدة `GetAccountEmailStateQuery`؛ من doc_ids مجال التسجيل دار `SuggestedContactsV2` فقط مرة أخرى | جديد | `found` |
| 16 | قُرئ Business 2.27.2.2 للجسر وحزمة المفاتيح وسلاسل الدفع والسلوك (القسم 12)؛ انتهاء البناء الساكن 2027-02-01 | جديد | `found` |

المضيفات دون تغيير (`v.whatsapp.net`)؛ الأشجار الأقدم 2.20 / 2.23 احتوت عناوين URL كاملة بـ XOR لأربع نقاط، و2.24+ أساس + مسارات نسبية، وأضافت 2.25 `rupload.facebook.com` (تاريخي). أعداد أصناف حزمة التسجيل: 2.20.13 21، 2.23.10.74 45، 2.24.1.71 67، 2.25.20.83 146، 2.27.2.2 131. خريطة معرّفات الأصناف عبر البناءات (بالمقبض): جدول نقاط النهاية `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1)؛ مساعد حزمة المفاتيح `X/NrP` / `X/LVl` / `C40430HnC`؛ جدول Noise `X/1l2` / `smali/X/1X5` / `C40491kT`؛ AuthKeyStore `X/18W` (في Business `X/187`)؛ جدول URL `X/0qC` (`X/0pz`)؛ خريطة DNS `X/WCo`؛ token `X/NVz` (`X/Ftd`)؛ الانتهاء `X/0A7` (`X/09v`). تاريخ الإصدارات عبر البناءات: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. المجهولات والأسئلة المفتوحة
| # | العنصر | سبب كونه مجهولاً |
|---|------|-------------|
| U1 | سلوك الخادم لكل نقطة: المعاملات الإلزامية مقابل الاختيارية، أثر الحذف، دلالات status / reason خارج سلاسل العميل، قيم حدود المعدل، سلالم الانتظار، السقوف؛ استخدام الخادم لـ `H`، `Authorization`، `token`، `gpia`، `cert`، حزمة المفاتيح، حقول القياس؛ قبول الاحتياطي بالاستعلام العادي بعد استثناء ENC | لم يُرسل شيء، لا التقاط |
| U2 | القيم الحية والافتراضية لمعرّفات AB / الإعداد `0x60ba`، `0x60bb`، `0xa6ad`، `0xea9`، `0x859e`، `0x78e`، `0x81a..0x81f`، `0x9625`، `0x69ab`، `0x945e`، `0x9f31` (وبالتالي هل الافتراضي في الإنتاج Kotlin أم WAMSYS، وتوقيع `H` / خوارزمية المفتاح وقت التشغيل)؛ أسماء معرّفات AB 41786، 47286، 35178، 30037، 30038، 30589، 32520، 39149، 36568، 38641، 14434، 42669، 16644؛ هل `0x63dd` علم واحد أم اثنان | تُخدَم وقت التشغيل / لا مدخل في الكتالوج |
| U3 | هل يفرض Tigon مجموعة التثبيت على POST التسجيل؛ هل يحلّ POST اسم `v.whatsapp.net` عبر `X/1TI` + عناوين IP الاحتياطية `X/WCo`؛ مهلة طلب Tigon؛ هل يعيد `WAUserAgentInterceptor` كتابة UA؛ سلوك الترويسات المكرَّرة؛ سياسة إعادة المحاولة الأصلية في WAMSYS | مكدّس أصلي، لم يُفك |
| U4 | العلم الثاني الذي يختار `/v2/security` مقابل التحقق عبر register (إلى جانب AB `0x6667`)؛ أسماء الأزواج التي يضيفها `O52.A0n` (challenge) و`O52.A0s` (العامل الثاني) | لم تُتتبَّع الوسائط |
| U5 | مفاتيح خريطة الإضافات الأصلية (`jvidispatchOOO` المحدِّد 0x10) وأيها يصل إلى `/v2/*`؛ المحدِّدان 7 / 0xa؛ إمكانية الوصول إلى `/v2/captcha_verify` و`/v2/fb_icdc_fetch` و`/v2/fb_register_v2` و`/3p/interop_*` ومضيفات `reg-e2ee*` الأصلية فقط | توزيع `RegisterNatives`، لا محمِّل في التفريغ |
| U6 | بنية خرج `WAJIntegrityCreateEncryptedStringUsingKey`؛ الأسماء التي يفحصها `libwasafe.so`؛ رموز الحالة `0x564d01..0a`؛ تحويل token `gpia` إلى معامل؛ AAD في نداء AES-GCM الأصلي؛ إنتروبيا توليد مفاتيح ML-KEM في JNI؛ تسلسل `e_pq_last_resort_val` الموقَّع | مشوَّش / لم يُقرأ |
| U7 | شيفرة مغلّف كلمة المرور `O52.A0L`، وتخزين PIN التحقق بخطوتين (`18c.A02`)؛ صنف مصدر `foa_backup_token`؛ صيغة `appeal_token`، `dob`، `hasav`، `entered`، `image_blob`، `audio_blob`، `aux_attributes`، `param`، `ent_access_token`، `ent_canonical_fbid`، `passkey_aaguid`؛ بنية blob في `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | قراءات جزئية، معتم أو مضبوط من الواجهة |
| U8 | أسماء الحالات 6 (المُعيّن)، 16، 27، 28، 30، 35، 48؛ مُعيّنات 55؛ فرع status-2 في `Mxp.A4r`؛ مطابقة السبب إلى حالة exist رقم 23 مقابل 25؛ دلالات `link_choice`، `first_dbs_eligible`، `verify_pn_device`، `flash_type`؛ ترتيب `second_factor_methods`؛ كيف يُختار `reset_method` | لا دليل لا لبس فيه، أعداد / مصفوفات بلا تسميات |
| U9 | هل IQ `verify_pn` فعّال في الإنتاج (بوابة `useEmailPNOtpIq`)؛ شكل `SetAuthkeyIq`؛ stanza إخطار تغيير الرقم؛ استجابة `remove` لحذف الحساب؛ الشكل الدقيق لعنوان URL الخاص بـ `wsu` / روابط التنزيل | لم تُحسم البوابة، لم يُستخرج |
| U10 | هل كانت `/v2/acverify*` النداءات نفسها بأسماء أخرى؛ `possible_migration` (ليست سلسلة مطابقة تماماً في 2.27.2.2)؛ `RegAccountTransferRequestCodeMutation` (لم تُوجد)؛ دور `/v2/invite_preview` خارج المعاينة؛ هل ينطبق وكيل المستخدم على HTTP الخاص بـ `/v2/*`؛ هل يوجد أي مسار relay للتسجيل | لا Java أقدم، الغياب فقط |
| U11 | معنى `rc`، `rc2`، `jest_e2e`، `suma`، `eu`، `pid`؛ توسيعا "PAA" و"UNKU"؛ آليات silent-auth (TS.43، cellular binding، المهلات)؛ سقف إعادة تشغيل SMS Retriever؛ سقف استطلاع نقل الحساب؛ هل أضاف 2.27.2.2 طريقة غير المذكورة في 7.1؛ هل تغلّف حقول دفع `enc_*` رمز OTP | حرفيات فقط / لم يُعد قراءتها |
| U12 | رمز flash = الأرقام الأخيرة من رقم المتصل وطوله؛ ما يخاطبه `type=1` (`WA_TWO_FA_CONTACT_POINT`، يزيل `cc` / `in` من code وregister)؛ متغيرات `GetAccountEmailStateQuery` واستجابتها وعلاقتها بالتسجيل؛ متغيرات وحقول الاستجابة المتداخلة لكل عمليات mex (Argo-typed) | البنية فقط / لم تُستخرج |
| U13 | سلوك خادم Business وفروق `ClientPayload`؛ سلوك WCR الأصلي في `libwhatsapp.so` على بناء Android حالي؛ بنية قاعدة Signal الأساسية في 2.27.2.2 | فرق ساكن فقط |


تعارضات متبقية بين ملفات الزوايا في research archive، حُلّت: القيمة الافتراضية لـ alias الإثبات (خريطة الإعداد الافتراضية وباني alias الديناميكي يحملان قيمتين مختلفتين، انظر 8.2)؛ أصل `fdid` (UUID عشوائي، `X/1d3`)؛ prologue الخاص بـ Noise (وُجد في `X/1jx.A04`)؛ `_gp` (غائب في Java، موجود في جدول السلاسل الأصلي)؛ `0x60bb` (قيمة منطقية للإعداد تغذّي `O52.A0h` مع `0x60ba`)؛ مهلات silent-auth تعيد استخدام ثوابت Tigon `0x3a98` / `0x7530` (دور `0x1388` `unknown`). تحتاج أي ترقية إلى `tested` مقارنةً بالتقاط حي لبنية ENC وجدول Noise و`token`.

---

## 17. ملاحظات وحدود

تحليل ساكن فقط. لم تُلتقط حركة مرور ولم تُعترَض؛ تفاصيل تسلسل الطلبات وعتبات الخادم وسلوك النجاح غير مرصودة. يصف هذا التقرير شكل بروتوكول التسجيل لأغراض التوثيق والدفاع. لا يحتوي أي إجراء لتجنب التحقق أو حدود المعدل أو الحظر أو الإثبات، ويحذف عمداً ثوابت وصفة `token` ومواد المفاتيح ومفاتيح الخادم العامة وأسماء keystore المستعارة وبيانات الاعتماد. فحوص 2.27.2.2 الخاصة تغطي جدول نقاط النهاية وحزمة المفاتيح و46 سلسلة سبب ومفاتيح الاستجابة لكل محلّل جسر وسلاسل الدفع وتفريغات المكتبات الأصلية ووجود Business وdoc_ids الخاصة بـ mex؛ وكل ما عدا ذلك يحمل وسم إصداره الأقدم.

أهم الفوارق:

| لا تخلط | مع | الفرق |
|----------------|------|------------|
| هذا التقرير (`/v2/*` عبر HTTPS) | اقتران الرفيق | الأجهزة المرافقة تتصل بـ chatd بـ JID فارغ وبيانات اقتران؛ بلا OTP |
| تسجيل `/v2/*` | عمليات الحساب في `w:mex` | نقل ومعرّفات مختلفة؛ مجموعة mex هي إدارة الحساب حول التسجيل |
| `login` / `lid` في الاستجابات | حقول `ent_*` | `login` هو JID رقم الهاتف؛ و`ent_access_token` / `ent_canonical_fbid` تخصّ مستخدم Meta القانوني |
| `security_code` (PIN قفل التسجيل) | `code` (OTP) | كلاهما يُرسل إلى `/v2/register`؛ PIN هو الجولة الثانية |
| معامل الطلب `token` | `gpia` | `token` إثبات للبناء؛ و`gpia` token من Play Integrity محكوم بـ AB `0xea9` |
| `H` + `Authorization` | `token` | توقيع طلب وسلسلة مدعومان بالعتاد مقابل HMAC لكل بناء |
| تأكيد جهاز الدفاع عن الحساب | استعادة الحساب (`WWWTriggerAcountRecovery`) | الأول ينقل رقماً إلى هاتف جديد، والثاني يعيد إنشاء بيانات اعتماد Meta القانونية |
| `authkey` | `e_ident` | `authkey` هو المفتاح الثابت لـ Noise في chatd، و`e_ident` مفتاح هوية Signal |
| سلاسل `/v2/captcha_verify` و`/3p/interop_*` الأصلية فقط | جدول Java ذو المسارات الـ 16 | موجودة فقط في جدول السلاسل الأصلي المشفَّر؛ إمكانية الوصول `unknown` |
