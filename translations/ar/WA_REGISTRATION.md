<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp التسجيل — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** تسجيل رقم الهاتف لعميل Android الأساسي عبر واجهة HTTPS `/v2/*` (جدول نقاط النهاية، حقول الطلب والاستجابة لكل نقطة، طرق تسليم OTP واختيار الطريقة، أسباب الأخطاء، حقول الانتظار وإعادة المحاولة، قيم الجهاز والسلامة المرسلة، حزمة مفاتيح Signal)، أنماط مصافحة Noise في التسجيل، تسليم الرمز عبر الدفع (push)، العامل الثاني لنقل الحساب (`wa_old`)، بوابة الموافقة والعمر، التهيئة بعد التسجيل، وعمليات w:mex في مجال التسجيل مع doc_ids الخاصة بـ 2.27.2.2

---

## 1. نظرة عامة

تسجيل الهاتف الأساسي هو بروتوكول طلب/استجابة عبر HTTPS إلى `v.whatsapp.net`، وليس تبادل XMPP/chatd. يرسل العميل مجموعة معاملات لكل خطوة، ويردّ الخادم بـ JSON فيه `status` و`reason`. فقط بعد أن يعيد `/v2/register` القيمة `status=ok` يفتح العميل اتصال chatd Noise بـ `g.whatsapp.net` (القسم 12). كل ما يلي تحليل ساكن (فحوص سلاسل smali، أدلة research archive)؛ لم يُرصد شيء على السلك.

| الجزء | ماذا | أين يُوثَّق |
|------|------|------------------|
| واجهة REST `/v2/*` | 16 نقطة نهاية في جدول 2.27.2.2 (القسم 2) | هذا التقرير |
| طرق OTP | `sms`، `voice`، `flash`، `wa_old`، `email_otp`، `send_sms`، `silent_auth`، `passkey`، الرمز المسلَّم عبر الدفع (القسم 4) | هذا التقرير |
| العامل الثاني، PIN التحقق بخطوتين، كلمة المرور، مسح نسيان PIN | النقاط نفسها، السبب `security_code` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) الأقسام 3-5 |
| قيم الإثبات (`gpia`، `regtime_ka`، key attestation) | معاملات طلب إضافية | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| حمولات الحظر / الاستئناف في الاستجابات | `violation_type`، `appeal_token`، `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| مزوّدو relay واستراتيجيات إعادة المحاولة لـ `v.whatsapp.net` | relay بدالة سحابية، backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) القسم 7 |
| شاشات ما قبل التسجيل، الروابط العميقة، المعرّفات المرسلة قبل تسجيل الدخول | السطح بلا حساب | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| متغيرات مصافحة Noise (XX / IK / ML-KEM-512) | نقل chatd | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| تسجيل الرفيق (الجهاز المرتبط) | مسار مختلف، بلا OTP عبر `/v2/*` | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| عمليات w:mex في مجال التسجيل (كلمات المرور، passkeys، upsells، العمر، رمز ACS) | القسم 14 | هذا التقرير، والمعرّفات أيضاً في [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

المعرّفات المشوَّشة تدور مع كل بناء وتحمل وسم الإصدار. حواملها في 2.27.2.2 التي أُعيد حلّها بالسلاسل: جدول نقاط النهاية `X/Now` (`smali_classes12`)، مدير HTTP للتسجيل `X/O52`، مساعد حزمة المفاتيح `X/NrP`، الجسر `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (اسم غير مشوَّش، 14482 سطر smali في consumer، 14475 في Business). التقرير [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) يسمّي حوامل 2.26.41.6 (`K49`، `AbstractC45307Jps`).

| المستوى | المعنى هنا |
|------|--------------|
| `found` | سلسلة أو توصيل قُرئ في smali 2.27.2.2، أو في أدلة research archive بالإصدار الموسوم |
| `inferred` | مستنتج من الأسماء أو شكل الشيفرة، لم يُقرأ كقيمة |
| `unknown` | غير قابل للحل ساكناً، أو لم يُعاد قراءته |

أساس الأدلة: research archive `Protocols/mobile-registration/` (بحث على 2.26.36.1، أُعيد التحقق منه في 2026-12-10 مقابل 2.26.49.6 وفي 2026-12-30 مقابل 2.27.2.2) إضافةً إلى فحوصي الخاصة على 2.27.2.2 لجدول نقاط النهاية، وسلاسل حزمة المفاتيح، وسلاسل الأسباب، وقراءات مفاتيح الاستجابة لكل محلّل، وسلاسل الدفع، ووجود Business. لا شيء `tested` على خادم حي.

---

## 2. وسيلة النقل والمضيفات وجدول نقاط النهاية

### 2.1 المضيفات

| المضيف | الاستخدام | المستوى |
|------|-----|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (حرفياً في `smali_classes15/X/WCo` و`X/WuY` وفي `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | بوابة Noise (chatd بعد التسجيل) | found (`smali/X/1UD` مع خريطة DNS `e1`..`e16.whatsapp.net`، `X/WCo`) |
| `android.clients.google.com`، `mtalk.google.com:5228`، `firebaseinstallations.googleapis.com` | تسجيل الدفع في Google المستخدم للرموز المسلَّمة عبر الدفع | inferred (عميل طرف ثالث؛ شيفرة Play Services، ليست في APK) |

كلا مضيفَي WhatsApp في قوائم المضيفات المثبَّتة (pinned) في 2.26.36.1 (`found` هناك؛ لم يُعاد قراءتها في 2.27.2.2).

### 2.2 غلاف الطلب

| العنصر | القيمة | المستوى |
|------|-------|------|
| الطريقة | POST، المعاملات كأزواج `name=value` | inferred (التسلسل الدقيق لم يُلتقط) |
| حماية الجسم | تُختم سلسلة المعاملات المرمَّزة بمفتاح عام للخادم مشحون في العميل (X25519 مؤقت + AES-256-GCM، الجسم `ENC=<base64url>`)؛ الحرفي `ENC` موجود في صنف نقاط النهاية `X/Now` في 2.27.2.2، أما البناء فمأخوذ من عميل طرف ثالث يعمل | الحرفي found؛ البناء `inferred` (عميل طرف ثالث)، لم يُعاد قراءته |
| معاملات البايت | `authkey`، `e_*`: Base64 URL-safe بلا حشو؛ `id`، `backup_token`، `foa_backup_token`، `wipe_token`: ترميز نسبة مئوية؛ `expid`: UUID كـ 16 بايت big-endian ثم Base64url | found (باني 2.26.36.1 `C40638HrQ`)، لم يُعاد قراءته |
| اختيار المكدّس | جسر Kotlin مقابل عميل `wamsys` الأصلي، يُختار بالإعداد 24762 / العلم 24763 | found (2.26.41.6، انظر [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| إعادة المحاولة | `RetryingHttpClient`: 4 محاولات كحدّ أقصى، الاستراتيجيات `ORIGINAL`، `HOST`، `PROXY`، `DOMAIN_FRONTING` | found (2.26.41.6، انظر [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 جدول نقاط النهاية (فُكّ XOR 0x12، 2.27.2.2)

المسارات مخزَّنة كسلاسل XOR مع `0x12` وتُفكّ وقت التشغيل (`found`؛ المخطط نفسه في 2.26.36.1 `AbstractC40286Hkc` و2.26.49.6 `X/LSC`). الصنف `X/Now` في 2.27.2.2 يفكّ إلى 16 مساراً بالضبط إضافةً إلى الحرفي `ENC`:

| المسار | طريقة الجسر (الاسم المشوَّش في 2.27.2.2) | الدور | المستوى |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | حالة حساب الرقم، الطرق المؤهَّلة، أزمنة الانتظار، طرق العامل الثاني | found |
| `/v2/code` | `generateAuthCode` (`A08`) | طلب OTP لـ `method` | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | إرسال الرمز (و`security_code`) مع حزمة المفاتيح | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | مسار PIN القديم للتحقق بخطوتين (العلم 26215 مطفأ) | found (بوابة 2.26.41.6) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | جولة تحدٍّ إضافية | found |
| `/v2/consent` | `makeConsentRequest` (`A06`)، `sendConsentResult` (`A09`)، المحلّل `A0V` | بوابة الموافقة والعمر | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | الإعداد التلقائي (تحقق صامت) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | خطوة المتحقِّق في autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | تسجيل الدخول بإثبات passkey | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | مصادقة Meta SSO ("WFS") | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | خصائص AB قبل chatd (`ab_key`، `ab_hash`) | found |
| `/v2/device_logout_send`، `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`)، `fetchAccountDefenceDeviceConfirmation` (`A0C`) | تأكيد الجهاز القديم عند نقل الحساب (القسم 13) | found للمسارات ووسوم الطرق؛ أي مسار تستدعيه كل طريقة: inferred |
| `/v2/client_log`، `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`)، `sendPrePNClientFunnelLog` (`A04`) | قياس عن بُعد للقمع (funnel)، وصيغة ما قبل الرقم ترسل معرّف الهاتف فقط | found |
| `/v2/invite_preview` | غير مربوط بطريقة جسر | أُضيف في 2.26.49.6 | found (المسار)؛ الدور unknown |
| `/v2/acverify_request`، `/v2/acverify` | لا شيء | مدرجان في جدول 2.26.36.1؛ غائبان كسلسلة عادية أو XOR في 2.26.49.6 و2.27.2.2 | أُزيلا أو أُعيد عنونتهما، unknown |

حروف طرق الجسر تغيّرت بين البناءات (2.26.36.1: `verifySecurityCode` = `A0C`؛ 2.27.2.2: `A0B`). وسوم السجل `KotlinRegistrationBridge/<name>` هي المرساة الثابتة.

---

## 3. التدفق وآلة الحالة

| # | الخطوة | نقطة النهاية | الدليل |
|---|------|----------|----------|
| 1 | قُبلت اتفاقية EULA وأُدخل الهاتف (`RegisterPhone`: `cc`، `in`) | لا شيء | found (تفضيل `master_tos_accepted` في 2.26.36.1) |
| 2 | جُلبت خصائص AB قبل chatd (`ab_key`، `ab_hash`؛ والاستجابة تحمل أيضاً `exp_cfg`، `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | حالة الحساب وأهلية الطرق للرقم | `/v2/exist` | found |
| 4 | اختصارات اختيارية: تسجيل دخول passkey إذا وُجد `passkey_auth_challenge`؛ تحقق صامت عبر `/v2/autoconf` | `/v2/passkey_auth`، `/v2/autoconf` | found |
| 5 | يختار المستخدم أو الخادم `method`؛ يُطلب الرمز | `/v2/code` | found |
| 6 | الفروع: `/v2/challenge`، `/v2/consent`، تأكيد الجهاز (القسم 13) | انظر 2.3 | found |
| 7 | يُرسل الرمز؛ لحساب له عامل ثانٍ `reason=security_code` ثم `/v2/register` ثانٍ مع `security_code` | `/v2/register` | found (2.26.41.6 للجولة الثانية) |
| 8 | `status=ok`: يُحلَّل `login`، `lid`، `edge_routing_info`، ...؛ يُفتح اتصال chatd Noise | `/v2/register` ثم `g.whatsapp.net` | found / inferred (القسم 12) |

الحساب الموجود ليس واجهة منفصلة: النداءات نفسها `exist` / `code` / `register` تخدمه، مع حقول استجابة إضافية (`possible_migration`، `acc_tr_eligible`، `wa_old_eligible`؛ انظر [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). ترتيب الخطوات 4-6 `inferred` من مجموعة المحلّلات والشاشات؛ والخادم يقرّر أي فرع ينطبق.

ترتيب الشاشات (inferred من أسماء الأصناف، و`found` للأصناف): مقدمة الجهاز اللوحي (`RegTabletIntroActivity`) > EULA > إدخال الهاتف (`RegisterPhone`) > التحقق (`VerifyPhoneNumber` / شاشات flash-call / البريد) > ورقة طريقة التحقق بخطوتين (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > الاسم والصورة (`RegisterName`) > تمهيدات الأذونات > upsells. تغيير رقم موجود يستخدم `ChangeNumber` / `ChangeNumberNotifyContacts` في عائلة الحزم نفسها (2.26.36.1، `found`).

---

## 4. طرق OTP واختيار الطريقة

### 4.1 قيم `method`

| `method` | التسليم | أصناف العميل (2.27.2.2 ما لم يُوسم) | المستوى |
|----------|----------|------------------------------------------|------|
| `sms` | رسالة نصية بالرمز؛ قراءة تلقائية عبر Play SMS Retriever | `app/verifyphone/*`، `SMSRetrieverAppInactiveReceiver` (مُصدَّر، إذن GMS `SEND`)، المنبّه `RegRetryVerificationReceiver` | found |
| `voice` | مكالمة صوتية تقرأ الرمز؛ معالج reCAPTCHA على هذا المسار | `recaptcha/VoipRecaptchaClientHandler` (موجود في 2.27.2.2) | found؛ دور reCAPTCHA `inferred` من اسم الصنف (خريطة 2.26.36.1) |
| `flash` | مكالمة flash: مكالمة واردة يحمل رقم المتصل فيها الرمز (حقول `cli_*`) | `app/flashcall/*`؛ الأذونات `READ_CALL_LOG`، `ANSWER_PHONE_CALLS`، `MANAGE_OWN_CALLS`، `CALL_PHONE` في المانيفست | found؛ آلية معرّف المتصل `inferred` |
| `wa_old` | يُسلَّم الرمز داخل WhatsApp الحالي للرقم على الهاتف القديم | الحقول `wa_old_eligible`، `wa_old_wait`، `wa_old_length`، `wa_old_device_name` | found (الحقول) |
| `email_otp` | الرمز إلى بريد الاستعادة، وأيضاً عبر الرابط `v.whatsapp.com/<code>` أو `whatsapp://r?c=<code>` | `verification/email`، الحقول `email_otp_eligible`، `email_otp_wait`، `email_otp_length`، `email` | found؛ معالجة الرابط في [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | يرسل المستخدم رسالة SMS إلى رقم يحدده الخادم (`send_sms_number`) | `verification/sendsmstowa`، `app/sendsmstowa`؛ الحقول `send_sms_eligible`، `send_sms_wait` | found؛ الاتجاه (من المستخدم إلى WhatsApp) `inferred` من اسم الصنف `SendSmsToWa` |
| `silent_auth` | تحقق صامت من جهة المشغّل، بلا إدخال من المستخدم | `verification/silentauth/VerifySilentAuthUseCase` (السلسلة `ipification` موجودة)؛ الحقول `silent_auth_eligible`، `carrier_silent_auth_eligible`، `silent_auth_ts_43_eligible`، `silent_auth_uri`، `ts_43_cred`، `ts_43_nonce` | found (سلاسل)؛ آليات TS.43 digital-credential وcellular-binding من خريطة 2.26.36.1، لم يُعاد قراءتها في 2.27.2.2 |
| `passkey` | إثبات FIDO2 في `/v2/passkey_auth` | `verification/passkey`؛ `passkey_auth_challenge`، `passkey_credential` في استجابات `exist` / `code`؛ `credential_create`، `cred_token` في استجابة passkey | found |
| `password` | مغلّف كلمة مرور الحساب في موضع الرمز | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | found هناك |
| مسلَّم عبر الدفع | يصل OTP كدفع صامت، وليس في أي استجابة HTTP (القسم 11) | `GcmListenerService`، `push_token`، `push_code` | found (جهة Android) |

مجموعة القيم `sms`، `voice`، `flash`، `wa_old`، `email_otp`، `password`، `passkey`، `send_sms` هي قائمة 2.26.41.6 للورقة التي يقودها الخادم (`RequestServerDrivenOtpCodeBottomSheetFragment`)؛ لم يُعاد قراءتها في 2.27.2.2 (`unknown` هل أُضيفت طريقة). و`second_factor_methods` يحمل إضافةً `twofac_pin`، `oauth_email`، `wipe_full`، `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 من يختار الطريقة

| الآلية | التفصيل | المستوى |
|-----------|--------|------|
| أهلية الخادم | يعيد `/v2/exist` حقول `*_eligible`، `*_wait`، `*_length` لكل طريقة (القسم 8)؛ ويعرض العميل الطرق المؤهَّلة فقط | found (أسماء الحقول)؛ منطق البوابة `inferred` |
| ترتيب الخادم | `recommended_method`، `fallback_methods`، `num_visible_dbs_methods`، `first_dbs_eligible` (استجابة `exist` / `code`) | found (المفاتيح)؛ استخدام الواجهة `inferred` |
| ورقة يقودها الخادم | `RequestServerDrivenOtpCodeBottomSheetFragment` تعرض قائمة الخادم | found (2.26.36.1 / 2.26.41.6) |
| خطوة تالية يفرضها الخادم | `next_method`، `next_method_required` (استجابتا code وregister)؛ السبب `next_method` | found (المفاتيح) |
| بدائل العميل | بعد الفشل يعرض العميل طريقة أخرى؛ `flash_disabled`، `sms_required` توجّهه | `inferred` من الأسباب |
| مسارات صامتة قبل أي اختيار للمستخدم | `autoconf`، `passkey_auth` | found |

حقول الطلب من العميل التي تشكّل اختيار الطريقة: `method`، `context`، `token` (من استجابة سابقة)، `clicked_education_link`، `manage_call_permission`، `call_log_permission` (flash)، `client_start_message`، `advertising_id`، `prefer_sms_over_flash` (حرفي في `X/O52`)، `education_screen_displayed` (حرفي في `RequestCodeRepository`)، كلاهما في 2.27.2.2.

---

## 5. حقول الطلب

الحرفيات الموجودة في `KotlinRegistrationBridge` و`X/O52` في 2.27.2.2 (`found`). أي طلب يحمل أي حقل لم يُتتبَّع لكل نقطة نهاية لجميعها؛ وعمود نقطة النهاية يذكر فقط ما تتبّعه research archive (2.26.36.1 / 2.26.41.6).

| المجموعة | الحقول | ملاحظات |
|-------|--------|-------|
| الرقم واللغة | `cc`، `in`، `lg`، `lc` | رمز الاتصال الدولي، الرقم الوطني، اللغة، البلد؛ `lg`/`lc` من `Locale` (2.26.36.1) |
| هوية الجهاز | `id`، `fdid`، `expid`، `access_session_id`، `backup_token`، `foa_backup_token`، `advertising_id`، `pid` | `id` و`backup_token` بايتات عشوائية محفوظة؛ `expid` هو UUID؛ `fdid` هو UUID بصمة الجهاز (2.26.36.1، موضع توليد `fdid` unknown) |
| OTP | `method`، `code`، `context`، `token`، `auth_response`، `reason`، `entered`، `mistyped`، `push_token`، `push_code` | `token` هو أيضاً إثبات بناء (القسم 6) |
| العامل الثاني | `security_code`، `reset`، `wipe_token`، `credential`، `cred_token`، `wipe`، `poll_2fa` | انظر [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| مكالمة flash | `clicked_education_link`، `manage_call_permission`، `call_log_permission` | تُرسل في `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`، `encrypted_verifier_data`، `feo2_query_status`، `cred_token` | `feo2_query_status` موجود أيضاً في `X/O52` |
| الموافقة والعمر | `consent`، `consent_id`، `consent_version`، `consent_decision`، `consent_entrypoint`، `dob`، `age_lower_bound`، `age_source`، `supports_paa`، `parent_verification`، `create_paa` | القسم 9 |
| القياس عن بُعد | `action_taken`، `event_name`، `current_screen`، `previous_screen`، `client_metrics`، `source`، `entrypoint`، `exist_entrypoint`، `request_source`، `language_selector_time_spent`، `language_selector_clicked_count`، `tos_version` | سجلات القمع والإسناد |
| Business / coex | `coex_products`، `coex_usecase`، `is_eu_smb`، `is_meta_verified` | تدفقات SMB والتعايش؛ الدلالات `inferred` من الأسماء |
| الويب / الدعوة | `web_registration`، `web_registration_otp`، `invite_registration`، `server_invite_otp`، `server_invite_otp_consumed`، `unban_otp`، `unban_registration`، `nta_nonce`، `nta_registration` | حرفيات في `X/O52`؛ التدفقات لم تُتتبَّع |

جرد 2.26.36.1 يعدّ 43 معاملاً تُمرَّر إلى باني الطلب إضافةً إلى مجموعة الاتصالات الهاتفية المُمرَّرة كخريطة. الحد الأدنى لكل نقطة نهاية `unknown` (يحتاج إلى التقاط).

---

## 6. قيم الجهاز والسلامة المرسلة

| القيمة | المعامل | المصدر | المستوى |
|-------|-------|--------|------|
| معرّف الهاتف | `fdid` (وتفضيل `phoneid_id`) | UUID، عند أول تشغيل | found (2.26.36.1) |
| هوية تسجيل الجهاز | `id` | قيمة Block Store `perf_device_id`، والبديل ملف `backup_token` المحلي | found (2.26.36.1) |
| رابط الاستعادة | `backup_token`، `foa_backup_token` | رمز عشوائي مخزَّن مشفَّراً في حالة السكون (ملفات `backup_token` / `backup_token_v2`)؛ `backup_token_error`، `backup_token_source`، `backup_token_retrieval_error` تبلّغ عن الإخفاقات | حرفيات found؛ التوليد 2.26.36.1 |
| معرّف الإعلانات | `advertising_id` | Google Advertising ID | found |
| الاتصالات الهاتفية | `mcc`، `mnc`، `sim_mcc`، `sim_mnc`، `sim_state`، `simnum`، `sim_type`، `network_radio_type`، `network_operator_name`، `sim_operator_name`، `roaming_type`، `cellular_strength`، `hasinrc`، `device_name` | `TelephonyManager` (MCC/MNC بتعبير نمطي على سلسلة المشغّل، 2.26.36.1) | حرفيات found في `X/O52`؛ الاستخدام لكل نقطة نهاية unknown |
| حالة الجهاز | `device_ram`، `first_api_level`، `airplane_mode_type`، `airplane_mode_on`، `is_foa_fdid_app_installed`، `tmobile_exp`، `preloads_app_manager_id`، `preloads_attribution`، `downloader_stub`، `was_activated_from_stub` | خصائص النظام ومصدر التثبيت | حرفيات found؛ المعنى `inferred` من الأسماء |
| حالة الأذونات | `read_phone_permission_granted`، `call_log_permission`، `manage_call_permission` | فحوص أذونات وقت التشغيل | حرفيات found |
| إثبات أصل العميل | `token` | MAC على شهادة توقيع التطبيق وملخّص `classes.dex` ورقم الهاتف، بمفتاح مشتق من مورد مضمَّن في APK؛ خاص بالبناء | found (2.26.36.1 `C40419Hmz`)، لم يُعاد قراءته في 2.27.2.2: `unknown` هل تغيّر |
| Play Integrity | `gpia` | رمز Standard Integrity، تحكمه خاصية AB **3753** (الافتراضي `false`)، مشروع السحابة `293955441834` | found، انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2؛ فرض الخادم unknown |
| Key attestation | `regtime_ka` (وسم المهمة في `X/O52`) | attestation لمخزن مفاتيح بالاسم المستعار الثابت يُسلَّم للشيفرة الأصلية | found (الوسم)؛ المستهلك unknown، انظر [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | نتيجة reCAPTCHA Enterprise عند وجودها | found (الحرفي موجود أيضاً في `BanAppealExistRequester`) |
| ربط SIM | `sim_binding`، `sim_check`، `sim_binding_warning`، `sim_status`، `pref_cached_sim_status` | وسم السجل `SIMBIND` في `performSameDeviceCheck`؛ `sim_check` يُقرأ من استجابة خصائص AB؛ `CheckIfReinstalledTask` | حرفيات found؛ الآلية `inferred` |
| حالة AB | `ab_key`، `ab_hash`، `offline_ab`، `pref_pre_chatd_ab_hash`، `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| مفتاح Noise الثابت | `authkey` | المفتاح العام الثابت لـ Noise في chatd عند العميل، يربط التسجيل بهوية Noise المستخدمة لاحقاً | found (2.26.36.1)؛ النصف العام `inferred` |
| حزمة Signal | `e_*` | القسم 7 | found |
| الاحتيال / إعادة التثبيت | `rc`، `rc2`، `pid`، `jest_e2e`، `suma`، `eu` | حرفيات في `X/O52` | found؛ المعنى `unknown` |

أي من هذه القيم يزنه الخادم أو يرفض بناءً عليه أو يسجّله فقط هو `unknown`. هذا التقرير لا يصف كيفية إنتاج أي منها أو تغييره.

---

## 7. حزمة مفاتيح تسجيل Signal

تُلحق بـ `/v2/register` بواسطة المساعد `X/NrP` (2.27.2.2؛ `X/LVl` في 2.26.49.6، `C40430HnC` في 2.26.36.1). كل القيم مادة عامة إضافةً إلى توقيع واحد؛ لا يُرفع أي مفتاح خاص.

| المعامل | المحتوى | المستوى |
|-------|---------|------|
| `authkey` | المفتاح العام الثابت لـ Noise في chatd (AuthKeyStore، `client_static_keypair` في `keystore.xml`) | found؛ النصف العام `inferred` |
| `e_ident` | المفتاح العام لهوية libsignal، Curve25519، 32 بايت | found |
| `e_keytype` | نوع المنحنى، القيمة `{5}` (Curve25519) | found 2.26.36.1؛ لم يُعاد قراءته في 2.27.2.2 |
| `e_regid` | معرّف التسجيل، 4 بايت | found |
| `e_skey_id` | معرّف signed-prekey، 3 بايت | found (العرض 2.26.36.1) |
| `e_skey_val` | المفتاح العام لـ signed-prekey، 32 بايت | found |
| `e_skey_sig` | توقيع signed prekey (XEdDSA، 64 بايت)؛ رسالة فحص null `signedPreKey signature is null` | found (الرسالة في `X/NrP`)؛ الخوارزمية `inferred` |
| `e_pq_last_resort_id`، `_val`، `_sig` | معرّف prekey الملاذ الأخير ما بعد الكم، المفتاح العام، التوقيع | found (جديد في 2.26.49.6، موجود في `X/NrP` 2.27.2.2)؛ الدلالات `inferred` |

التخزين المحلي للمادة نفسها: `axolotl.db` (`identities`، `signed_prekeys`، `prekeys`، `kyber_prekeys`)، انظر [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. الاستجابات لكل نقطة نهاية (2.27.2.2)

المفاتيح المقروءة من نتيجة JSON داخل كل محلّل جسر (`JSONObject.opt*` بمفتاح حرفي، `found`). لم تُجدوَل الأنواع والوحدات؛ والمعنى `inferred` من اسم المفتاح ما لم يُذكر خلاف ذلك. كل المحلّلات تشترك في `status` و`reason`.

| نقطة النهاية (المحلّل، حرف 2.27.2.2) | المفاتيح المقروءة |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`، `A0A`) | `login`، `lid`، `is_device_trusted`، `retry_after`، `server_time`؛ أزمنة الانتظار `sms_wait`، `voice_wait`، `wa_old_wait`، `email_otp_wait`، `send_sms_wait`، `silent_auth_wait`، `flash_wait`؛ الأطوال `sms_length`، `voice_length`، `wa_old_length`، `email_otp_length`؛ الأهلية `wa_old_eligible`، `email_otp_eligible`، `silent_auth_eligible`، `silent_auth_ts_43_eligible`، `carrier_silent_auth_eligible`، `send_sms_eligible`، `acc_tr_eligible`، `first_dbs_eligible`؛ `email`، `wa_old_device_name`؛ `reset_method`، `wipe_type`، `wipe_token`، `wipe_wait`؛ `passkey_auth_challenge`، `passkey_credential`؛ `flash_type`، `cli_cc`، `cli_prefix`، `cli_match_length`؛ `silent_auth_uri`؛ `autoconf_type`، `autoconf_cf_type`؛ `link_choice`، `verify_pn_device`، `source_acct`، `server_start_message`؛ `need_chat_restore_pn_verify`، `first_party_migration_initiated`، `fpm_initiated_cross_platform`؛ `second_factor_methods`، `fallback_methods`، `recommended_method`، `num_visible_dbs_methods`؛ `pending`، `consent_id`، `consent_version`؛ `paa_role`، `paa_pending`؛ `coex_products`، `coex_usecase`، `lid_blocklist`، `is_eu_smb`؛ الحظر والترقية: `in_app_ban_appeal`، `appeal_token`، `violation_type`، `violated_policy`، `violation_reason`، `version_upgrade`، `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`، `A08`) | `login`، `lid`، `retry_after`، `length`، `code`؛ أزمنة الانتظار `sms_wait`، `voice_wait`، `wa_old_wait`، `flash_wait`، `silent_auth_wait`، `send_sms_wait`، `email_otp_wait`؛ `param`؛ flash `cli_filter`، `cli_cc`، `cli_prefix`، `cli_match_length`، `flash_timeout`؛ `notify_after`؛ `next_method`؛ `send_sms_number`؛ `email`، `email_otp_eligible`؛ `uri`؛ `code_list`؛ `image_blob`، `audio_blob`، `aux_attributes` (وسائط التحدي)؛ `auth_challenge`، `passkey_auth_challenge`، `passkey_credential`؛ `ts_43_cred`، `ts_43_nonce`؛ `wipe_token`، `reset_method`، `wipe_type`؛ `autoconf_type`؛ `second_factor_methods`، `fallback_methods`، `recommended_method`، `num_visible_dbs_methods`؛ `lid_blocklist`، `is_eu_smb`؛ مفاتيح الحظر والترقية كما سبق |
| `/v2/register` (`parseRegisterPhoneResponse`، `A07`) | `login`، `lid`، `retry_after`، `guess_wait`، `min_poll`، `server_time`، `edge_routing_info`؛ `voice_length`، `sms_length`، `sms_wait`، `voice_wait`، `flash_wait`؛ `next_method_required`؛ `security_code_set`؛ `reset_method`، `wipe_type`، `wipe_token`، `wipe_wait`، `wipe_expiry_time`؛ `wa_ac_machine_id`؛ `ent_access_token`، `ent_canonical_fbid`؛ `secure_verifier`؛ `passkey_credential`، `passkey_aaguid`، `password_manager`؛ `second_factor_methods`، `fallback_methods`، `is_device_trusted`؛ `autoconf_type`؛ `pending`، `consent_id`، `consent_version`؛ `paa_role`، `paa_pending`؛ `sim_binding_warning`؛ `coex_usecase`، `lid_blocklist`، `need_chat_restore_pn_verify`، `first_party_migration_initiated`، `fpm_initiated_cross_platform`؛ مفاتيح الحظر والترقية |
| `/v2/security` (`parseSecurityCodeResponse`، `A0B`) | `login`، `lid`، `guess_wait`، `server_time`، `min_poll`، `wipe_*`، `reset_method`، `security_code_set`، `wa_ac_machine_id`، `passkey_credential`، `consent_id`، `consent_version`، `paa_role`، `paa_pending`، `coex_*`، مفاتيح الحظر والترقية |
| `/v2/challenge` (`parseChallengeResponse`، `A0F`) | `login`، `challenge`، `retry_after` |
| `/v2/consent` (`parseConsentResponse`، `A0V`) | `login`، `lid`، `pending`، `retry_after`، `consent_id`، `consent_version`، `appeal_token`، `paa_link_token`، `paa_role`، `paa_pending`، `age_source`، `parent_verification`، `jurisdiction`، `lid_blocklist`، `first_party_migration_initiated`، `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`، `A0E`) | `register_start_message`، `attribute_list`، `version_upgrade`، `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`، `A0I`) | `version_upgrade`، `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`، `A0J`) | `login`، `credential_create`، `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`، `A0H`) | `login`، `lid`، `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`، `A0G`) | `ab_key`، `ab_hash`، `exp_cfg`، `sim_check` |
| تأكيد الجهاز (`A0C`، `A0D`) | `login`، `lid`، `retry_after`، `first_party_migration_initiated`، `fpm_initiated_cross_platform` |

قيم الحالة المرصودة في الشيفرة وresearch archive: `ok`، `fail`، `sent`، `verified`. `new_jid` (المذكور في نص research archive الأقدم) ليس له أي إصابة في أصناف التسجيل في 2.26.49.6 أو 2.27.2.2؛ لا تعامله كمفتاح استجابة تسجيل.

---

## 9. الموافقة وبوابة العمر وحمولات الحظر

| العنصر | التفصيل | المستوى |
|------|--------|------|
| بوابة الموافقة | `/v2/consent`؛ المحلّل `A0V` يقرأ `consent_id`، `consent_version`، `age_source`، `parent_verification`، `jurisdiction`، `paa_link_token`؛ ويحمل الطلب `consent`، `consent_decision`، `consent_id`، `consent_version`، `dob`، `supports_paa` | found (المفاتيح)؛ الدلالات `inferred` |
| أسباب العمر في enum `/v2/register` | `consent`، `consent_underage_block`، `consent_impossible_age`، `consent_parent_block`، `consent_minor`، `app_store_age`، `consent_parent_linking_ineligible`، `consent_parent_linking_already_registered` | found (كلها موجودة في smali 2.27.2.2) |
| حقول الحساب المرتبط بولي الأمر | `paa_role`، `paa_pending`، `paa_link_token`، `create_paa`، `supports_paa`؛ الشاشة `RegisterAsDependentActivity` (2.26.36.1) | found (المفاتيح)؛ توسيع "PAA" unknown |
| عمليات mex للعمر | `AgeCollection`، `GetAgeExperience`، `SetAgeExperienceMutation`، `SubmitAge`، `GetUNKUAgeCollectionInfoQuery` (القسم 14) | found |
| الحظر / الإغلاق في استجابات التسجيل | `violation_type`، `violated_policy`، `violation_reason`، `appeal_token`، `in_app_ban_appeal`، `custom_block_screen`، `version_upgrade`؛ شاشة الحظر `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found؛ آلة الحالة في [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

موافقة المراهق والراعي بعد التسجيل: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. أسباب الأخطاء وحقول الانتظار وحدود المعدّل

### 10.1 enum الأسباب في `/v2/register` (46 قيمة)

الـ enum في 2.26.36.1 (`HJR`، 46 قيمة، `found`). في 2.27.2.2 تظهر كل سلاسل الـ 46 في smali التسجيل (`found`؛ `old_platform`، `code_checkpoint`، متغيرات `consent_*` و`challenge_email_start` كلٌّ في صنف واحد). المعاني `inferred` من الأسماء؛ وردود فعل العميل (الشاشة، إعادة المحاولة) رُسمت فقط للصفوف الموسومة في القسم 3.5 من [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md).

| المجموعة | الأسباب |
|-------|---------|
| إدخال الرمز | `incorrect`، `format_wrong`، `length_long`، `length_short`، `mismatch`، `missing`، `stale`، `bad_token`، `invalid_skey`، `bad_param`، `missing_param` |
| حدود التخمين والإرسال | `too_many_guesses`، `guessed_too_fast`، `too_many`، `too_many_all_methods`، `too_recent`، `reset_too_soon` |
| التوجيه والمزوّد | `no_routes`، `provider_timeout`، `provider_unroutable`، `temporarily_unavailable`، `ab_server_error`، `waiting_for_sms` |
| توجيه الطريقة | `next_method`، `send_sms`، `sms_required`، `flash_disabled`، `code_checkpoint` |
| العامل الثاني ونقل الحساب | `security_code`، `second_code`، `device_confirm_or_second_code`، `challenge`، `challenge_email_start` |
| السياسة والأهلية | `blocked`، `not_allowed`، `limited_release`، `biz_not_allowed`، `old_version`، `old_platform` |
| الموافقة والعمر | `consent`، `consent_underage_block`، `consent_impossible_age`، `consent_parent_block`، `consent_minor`، `app_store_age`، `consent_parent_linking_ineligible`، `consent_parent_linking_already_registered` |

### 10.2 إشارات حدود المعدّل والانتظار المكتشفة

عتبات الخادم ونوافذه والمحاسبة لكل رقم أو جهاز هي `unknown`. ما يتلقاه العميل ويخزّنه:

| الإشارة | أين | المعنى (inferred من الأسماء) | المستوى |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`، `code`، `register`، `challenge`، `consent`، تأكيد الجهاز | الزمن قبل محاولة أخرى | found (المفتاح)؛ الوحدة unknown |
| `sms_wait`، `voice_wait`، `flash_wait`، `wa_old_wait`، `email_otp_wait`، `send_sms_wait`، `silent_auth_wait` | `exist`، `code`، `register` | فترة تهدئة لكل قناة قبل الطلب التالي | found (المفاتيح)؛ الوحدة unknown |
| `guess_wait` | `register`، `security` | فترة تهدئة بعد التخمينات الخاطئة (الأسباب `too_many_guesses`، `guessed_too_fast`) | found |
| `min_poll`، `notify_after` | `register`، `exist`، `code` | فترة الاستعلام الدوري وتأخير الإشعار للخطوات المعلّقة (تأكيد الجهاز، المسارات الصامتة) | inferred |
| `wipe_wait`، `wipe_expiry_time`، `server_time` | `exist`، `register`، `security` | فترة تهدئة نسيان PIN؛ يربطها العميل بأربع حالات، انظر [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | طول الرمز المتوقع | found |
| إعادة محاولة العميل | `RetryingHttpClient`، backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` مللي ثانية، رموز النتيجة 2 و5 و7 و12 غير قابلة لإعادة المحاولة | إعادة محاولة على مستوى النقل، وليست حدّاً من الخادم | found 2.26.41.6، انظر [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| تذكيرات ما قبل التسجيل | المنبّهات `RegRetryVerificationReceiver`، `OnboardingIncompleteReceiver`، `EnterPhoneNumberNotificationReceiver` | إعادة استقطاب محلية، وليست حدوداً | found |

---

## 11. تسليم الرمز عبر الدفع

يمكن أن يصل الرمز عبر قناة الدفع (push) للمنصة بدلاً من SMS أو الصوت (`found` لربط Android في 2.26.36.1، وأُعيد إيجاد سلاسل المفاتيح في 2.27.2.2).

| الخطوة | التفصيل | المستوى |
|------|--------|------|
| 1 | يرسل العميل `push_token` (رمز تسجيل FCM من التفضيل `c2dm_reg_id`) في `/v2/exist`؛ الحرفي `push_token` في `X/O52` | found (2.27.2.2) |
| 2 | يرسل الخادم رسالة بيانات FCM صامتة؛ `GcmListenerService` (`FirebaseMessagingService`، `smali_classes8`) يقرأ مفتاح الخريطة `registration_code`؛ والخدمة نفسها تقرأ مفاتيح الحمولة المشفَّرة `enc_p`، `enc_iv`، `enc_c`، `enc_t` | found؛ هل تغلّف الحقول المشفَّرة الرمز: unknown |
| 3 | تُخزَّن القيمة في التفضيل `registration_push_notif_code` (سلاسل في `X/O52`، `RequestCodeRepository`، `X/OYW`) | found |
| 4 | يعيدها العميل كـ `push_code` في طلب الرمز (`RequestCodeRepository`)؛ يُمسح التفضيل بعد فحص exist | found (المسح: 2.26.36.1) |

هوية Firebase: معرّف المرسل ومعرّف التطبيق في `res/values/strings.xml` (`gcm_defaultSenderId` = رقم المشروع `293955441834`، `google_app_id`) متطابقان في consumer وBusiness 2.27.2.2 (`found`)؛ ورقم المشروع نفسه هو مشروع سحابة Play Integrity ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). مصافحة Google check-in / installations / MCS ونسخة iOS (APNS `regcode`) آتيتان من عميل مرجعي طرف ثالث؛ وليستا في هذا APK و`inferred` فقط. لا تُعاد إنتاجهما هنا.

---

## 12. بعد `/v2/register`

| الخطوة | التفصيل | المستوى |
|------|--------|------|
| 1 | يصبح `login` هو JID الذاتي، إضافةً إلى `lid`، `server_time`، `edge_routing_info`، `security_code_set`، `wa_ac_machine_id`؛ ويُخزَّن في تفضيلات التسجيل (`registration_jid`، `self_lid`، `registration_state`) | found (المفاتيح 2.27.2.2؛ أسماء التفضيلات 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (مُصدَّر، إذن توقيع `REGISTRATION`) يبثّ الاكتمال؛ إشارة التطبيق الشقيق `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | اتصال chatd Noise بـ `g.whatsapp.net:443`، يُوجَّه بـ `edge_routing_info`؛ أول تسجيل دخول لحساب جديد يحمل بيانات التسجيل بدل تسجيل دخول عادي | `inferred` (النقل الأصلي، وليس Java التسجيل) |
| 4 | رفع prekeys لمرة واحدة (IQ `xmlns="encrypt"`)، فحوص عدد prekeys والملخّص، التبديل passive/active، IQ لـ md وusync، الخصائص، الحضور | الترتيب `inferred`، من عميل طرف ثالث يعمل |
| 5 | تهيئة حالة التطبيق (`syncd_prefs`، `sync.db`)، الاسم والصورة (`RegisterName`)، تسجيل الجهاز الموثوق (`AddTrustedDeviceMutation`، القسم 14)، upsells للـ passkey والبريد | found / inferred |

أنماط Noise لمصافحة chatd (XX، IK، `XXkem`، `XXkem-FS`، `XXkemEph`، `IKkem`، `IKkem-FS`، `IKkem2` ومتغيرات البدائل، هجين ML-KEM-512): جدول من 12 مدخلاً في `X/1l2` (2.27.2.2، `found`)؛ التفصيل في [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). مقدمة (prologue) الجوال `WA` + بايتات الإصدار (`[5,2]` / `[5,3]` متعارضان بين مصادر research archive): تُكتب في طبقة socket/native، `unknown` لـ 2.27.2.2.

---

## 13. نقل الحساب (`wa_old`) ودفاع الحساب

تسجيل رقم نشط على هاتف آخر يستدعي اشتراط عامل ثانٍ (`found` 2.26.36.1، وأُعيد إيجاد السلاسل في 2.27.2.2).

| العنصر | التفصيل | المستوى |
|------|--------|------|
| المُحفِّز | `/v2/register` مع أول رمز `wa_old` يجيب `reason=device_confirm_or_second_code`، ثم `second_code` | found |
| المسار A: تأكيد الجهاز القديم | جسر `sendAccountDefenceDeviceConfirmation` (وسم السجل `device_confirm_send`، الصنف `X/OhH` في 2.27.2.2)؛ يظهر إشعار "تأكيد نقل الهواتف" على الهاتف القديم؛ ويستعلم العميل الجديد دورياً؛ الشاشة `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (سلاسل، أصناف)؛ جسم السلك `inferred` |
| المسار B: رمز ثانٍ | رمز ثانٍ عبر قناة مختلفة (`/v2/code` مع `method=sms|voice|flash`)، يُرسل عبر الحقل نفسه `code` / `security_code`؛ لا معامل مخصص | found (2.26.36.1)؛ السلك `inferred` |
| جهة الجهاز القديم | `OldDeviceMoveAccountNoticeActivity`، `OldDeviceMoveAccountConfirmationDialogFragment`، `OldDeviceSecureAccountActivity`، `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| معلومات ما قبل الحساب في `/v2/exist` | `email` (بريد الاستعادة المقنَّع)، `wa_old_device_name`، `wa_old_eligible`، `possible_migration`، تُعرض فقط عندما يضمّنها الخادم | found (مفاتيح في `A0A`: `email`، `wa_old_device_name`، `wa_old_eligible`)؛ قاعدة الأهلية من جهة الخادم، unknown؛ `possible_migration` غير موجود كسلسلة مطابقة تماماً في 2.27.2.2 |
| مسارات النقل ذات الصلة | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`، `acc_tr_eligible` خلف علم)، `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`، يتطلب keyguard آمناً)، مزوّدو الترحيل المباشر بين تثبيتَي consumer وBusiness | found؛ `RegAccountTransferRequestCodeMutation` غير موجود في 2.27.2.2 |
| العنونة المُزالة | `/v2/acverify_request`، `/v2/acverify` | ليسا في جدول 2.26.49.6 أو 2.27.2.2؛ عنونة تأكيد دفاع الحساب الجديدة unknown |

---

## 14. عمليات w:mex في مجال التسجيل

عمليات على نقل IQ `w:mex` تنتمي إلى إعداد الحساب. doc_ids هي قيم كتالوج Android لـ 2.27.2.2 (`Querys/mex/research/2.27.2.2`، `found`)، وقورنت بكتالوج 49.6. المتغيرات وجذور الاستجابة من مصدر عميل طرف ثالث (`baron-baileys-v2` `REGISTRATION_MEX_IDS`)، `found in` ذلك المصدر فقط؛ الحقول المتداخلة للاستجابة `unknown`. لا شيء هنا `tested`. احتفظت الـ mutations بنفس doc_id من قيمة المصدر الأقدم حتى 2.27.2.2؛ أما الاستعلامات فدارت (نمط، وليس قاعدة). الكتالوج الكامل وتاريخ الدوران: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 كلمة المرور، passkey، الجهاز الموثوق

| العملية | doc_id (2.27.2.2) | المتغيرات (مصدر طرف ثالث) | جذر الاستجابة | ملاحظة |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | لا شيء | `xwa2_has_password` | قيمة المصدر `25379221318423478` قديمة |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | لا شيء | `xwa2_passkey_exist_response` | قيمة المصدر `25188064727509430` قديمة |
| `PasskeyListExistResponseQuery` | `29302342196118997` | لا شيء | `xwa2_passkey_list_exist_response` | قيمة المصدر `26930537423220681` قديمة |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | لا شيء | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`، `authenticator_data`، `client_data_json`، `signature` | `xwa2_passkey_verify_challenge` | حقول الإثبات (assertion) |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | لا شيء | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`، `attestation_object`، `client_data_json` | `xwa2_reg_passkey_finish_register` | حقول attestation |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | لا شيء | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`، `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | موضع الاستدعاء `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

المسار الأقدم `/v2/passkey_auth` هو ما تستخدمه شاشة التسجيل لتسجيل دخول passkey في 2.26.41.6 ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) القسم 7).

### 14.2 Upsells، العمر، بيانات الربط، WAMO، رمز ACS

| العملية | doc_id (2.27.2.2) | المتغيرات | جذر الاستجابة |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | لا شيء | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | لا شيء | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | لا شيء | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | لا شيء | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | لا شيء | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | لا شيء | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | لا شيء | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | لا شيء / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | لا شيء | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`، `user_id` / `input` / لا شيء | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | لا شيء | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (الإملاء من WhatsApp) | `24896267680055094` | `phone_number` (المصدر)؛ `nonce_encryption_key`، `use_case`، `registration_trace_id`، `request_id` (التطبيق، [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) القسم 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`، `confidence` / لا شيء | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`، `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

ملاحظات: `GetAccountEmailStateQuery` جديد في 2.27.2.2 (غائب عن كتالوج 49.6؛ سلسلة smali في `X/5OF`)؛ وصلته بالتسجيل `inferred` من الاسم. `GetImagineMeOnboarded` (`25082125671408942`) و`DeleteImagineMeOnboarding` (`7106989772737677`) يظهران فقط في مصدر الطرف الثالث ولا يظهران في أي كتالوج رسمي (وهما غائبان أيضاً في 2.27.2.2). المصدر نفسه يثبّت معرّفات مختلفة لـ `SelfContactsQuery` و`SuggestedContactsV2` و`UsyncQuery` عن كتالوجات Android؛ قيم Android 2.27.2.2 هي `29166244983007672`، `29369474772663779`، `29124469490552615` (قيمة ثالثة مميَّزة لكل بناء، فتفسير "WA Web مقابل Android" غير مدعوم). العمليات المتعلقة بجهات الاتصال (`ContactsUploadMutation`، `ContactsBackupMutation`، `ContactsBackupQuery`، `UserCountryCodeGet`) مدرجة في [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) و[WA_USYNC.md](WA_USYNC.md). استخدام MEX قبل التسجيل بلا جلسة مستخدم: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) القسم 8.

---

## 15. فروقات الإصدارات

| التغيير | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | المستوى |
|--------|-----------|-----------|----------|------|
| صنف جدول نقاط النهاية | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`، `/v2/acverify` | موجود | غائب | غائب | found |
| `/v2/invite_preview` | غائب | موجود | موجود | found |
| `/v2/wfs` | طريقة `wfsAuth` | لم يُؤكَّد في نص research archive 49.6 | موجود في `X/Now` | found |
| حزمة المفاتيح | 7 معاملات | + `e_pq_last_resort_{id,val,sig}` | المعاملات العشرة نفسها (`X/NrP`) | found |
| صنف مساعد حزمة المفاتيح | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| صنف نمط Noise | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| حزمة المستودع (repository) | `p152ui/task` | لم يُعاد قراءتها | `com.whatsapp.registration.ui.task` (أسماء عادية) | found |
| doc_ids لـ mex (هذا المجال) | خط الأساس | تطابق 28 / دار نحو 24 استعلاماً مقابل القيم الأقدم | دار `SuggestedContactsV2` فقط مجدداً | found |
| عملية mex جديدة | n/a | n/a | `GetAccountEmailStateQuery` | found |
| تطبيق Business | لم يُقرأ | لم يُقرأ | الجسر وحزمة المفاتيح وسلاسل الدفع نفسها موجودة (`smali_classes9` / `X/GDH`) | found (الوجود فقط) |

---

## 16. التمييزات الرئيسية

| لا تخلط بين | وبين | الفرق |
|----------------|------|------------|
| هذا التقرير (`/v2/*` HTTPS) | اقتران الرفيق | أجهزة الرفيق تتصل بـ chatd بـ JID فارغ وبيانات اقتران؛ بلا OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| تسجيل `/v2/*` | عمليات حساب `w:mex` | نقل ومعرّفات مختلفة؛ مجموعة mex هي إدارة الحساب حول التسجيل |
| `login` / `lid` في الاستجابات | حقول `ent_*` | `login` هو JID رقم الهاتف، أما `ent_access_token` / `ent_canonical_fbid` فتخص مستخدم Meta canonical |
| `security_code` (PIN قفل التسجيل) | `code` (OTP) | كلاهما يُرسل إلى `/v2/register`؛ والـ PIN هو الجولة الثانية |
| معامل الطلب `token` | `gpia` | `token` إثبات بناء؛ و`gpia` رمز Play Integrity تحكمه الخاصية 3753 |
| تأكيد جهاز دفاع الحساب | استعادة الحساب (`WWWTriggerAcountRecovery`) | الأول ينقل رقماً إلى هاتف جديد، والثانية تعيد إنشاء بيانات اعتماد Meta canonical |
| `authkey` | `e_ident` | `authkey` هو المفتاح الثابت لـ Noise في chatd، و`e_ident` مفتاح هوية Signal |

---

## 17. التدفق من البداية إلى النهاية

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. ملاحظات / حدود

تحليل ساكن فقط. لم تُلتقط أو تُعترض أي حركة مرور؛ تسلسل الطلب وعتبات الخادم وسلوك النجاح غير مرصودة. يصف هذا التقرير شكل بروتوكول التسجيل لأغراض التوثيق والدفاع؛ وليس فيه أي إجراء لتجنّب التحقق أو حدود المعدّل أو الحظر، ويحذف عمداً ثوابت وصفة إثبات البناء، ومواد المفاتيح، ومفاتيح الخادم العامة، وبيانات الاعتماد.

| العنصر | الحالة |
|------|-------|
| نطاق فحوصي الخاصة على 2.27.2.2 | جدول نقاط النهاية، سلاسل حزمة المفاتيح، 46 سلسلة سبب، مفاتيح الاستجابة لكل محلّل جسر، سلاسل الدفع، وجود Business، mex doc_ids؛ وكل ما عداها يحمل وسم إصداره الأقدم |
| تسلسل الطلب (بناء `ENC=`، الترويسات، `WaMsysRequest`) | عميل طرف ثالث فقط؛ الحرفي `ENC` found؛ البناء unknown لـ 2.27.2.2 |
| وصفة إثبات البناء لـ `token` | قُرئت في 2.26.36.1؛ لم تُعاد قراءتها في 2.27.2.2؛ unknown |
| بايتات مقدمة Noise للجوال (`[5,2]` مقابل `[5,3]`) | مصادر research archive متعارضة؛ طبقة native؛ unknown |
| قيمة `e_keytype` `{5}`، عرض `e_skey_id` | 2.26.36.1 فقط؛ لم يُعاد قراءتهما |
| حقول الطلب المطلوبة لكل نقطة نهاية | unknown (يحتاج إلى التقاط)؛ المعروف فقط وجود الحرفيات |
| وحدات وعتبات الخادم لـ `*_wait`، `retry_after`، `guess_wait`، `min_poll`، `notify_after` | unknown |
| وزن الخادم لـ `gpia`، `regtime_ka`، `token`، ربط SIM، `rc`، `rc2`، `jest_e2e`، `suma` | unknown |
| معنى `rc`، `rc2`، `jest_e2e`، `suma`، `eu`، `pid` | unknown (حرفيات فقط) |
| عنونة خليفة `/v2/acverify*` | unknown |
| دور `/v2/invite_preview` | unknown |
| حقلا `/v2/exist` `possible_migration`، `new_jid` | `possible_migration` غير موجود كسلسلة مطابقة تماماً في 2.27.2.2؛ و`new_jid` ليس مفتاح تسجيل |
| `RegAccountTransferRequestCodeMutation` | مذكور في ملاحظات 2.26.36.1، وغير موجود في smali أو كتالوج 2.27.2.2؛ unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | الاسمان استنتاج من research archive، بلا وسم سجل في 2.26.49.6 أو 2.27.2.2؛ unknown |
| آليات المصادقة الصامتة (بيانات اعتماد TS.43، cellular binding، المهل) | خريطة 2.26.36.1؛ أُعيد إيجاد السلاسل، ولم تُعاد قراءة الآلية |
| اكتمال قائمة الطرق | قيم الورقة التي يقودها الخادم في 2.26.41.6؛ الإضافات في 2.27.2.2 لم تُفحص |
| هل تغلّف حقول الدفع `enc_*` رمز OTP | unknown |
| مصافحة Google push وجهة iOS APNS | عميل طرف ثالث، ليست في APK، `inferred`، لم تُمارَس |
| متغيرات وحقول الاستجابة المتداخلة لعمليات mex | unknown (نوع Argo؛ الجذور من مصدر الطرف الثالث) |
| متغيرات `GetAccountEmailStateQuery` واستجابته وعلاقته بالتسجيل | unknown / inferred |
| توسيع "PAA" و"UNKU" | unknown |
| ترتيب stanzas في chatd بعد التسجيل | inferred من عميل طرف ثالث يعمل، النقل الأصلي لم يُقرأ |
| شيفرة التسجيل الأصلية في `libwhatsapp.so` (مسار wamsys) | لم تُقرأ لـ 2.27.2.2 |
| Business 2.27.2.2 | وجود سلاسل الجسر وحزمة المفاتيح والدفع فقط؛ بلا فرق لكل نقطة نهاية مقابل consumer |
| حرفيات مفاتيح الطلب في `X/O52` لكل نقطة نهاية (التجميع في القسم 5) | التجميع من research archive والأسماء؛ لم يُتتبَّع لكل موضع استدعاء |
