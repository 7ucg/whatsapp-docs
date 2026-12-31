<!-- src-sha1: 2946b5c6110653ad155c895f737a90cae696d99c -->
# WhatsApp أمان الحساب — تقرير RE كامل
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-10-22
**النطاق:** التحقق من رقم الهاتف في حساب موجود (`/v2/*` تسجيل HTTP)، أساليب العامل الثاني، PIN التحقق بخطوتين وبريد الاستعادة، كلمة مرور الحساب (مغلّف `#PWD_WA`، الاعتماد على canonical-user)، كود OPAQUE / VOPRF الأصلي وما يخدمه فعلياً، تسجيل دخول passkey وإدارته، الأجهزة الموثوقة، استعادة الحساب (تبادل nonce لـ canonical user)، تسجيل خروج ناعم / إعادة تسجيل الدخول، عمليات w:mex (doc_ids، المتغيرات، جذور الاستجابة)، أعلام الميزات، ملاحظات Baileys

---

## 1. ما هو (تقنياً)

"أمان الحساب" في عميل Android ليس نظاماً فرعياً واحداً. إنه خمس آليات مستقلة متراكبة على تدفق تسجيل رقم الهاتف. كل العبارات هي تحليل ثابت للـ APK المفكوك؛ لم يُسجَّل شيء على السلك. المستوى: **found** = مقروء في الكود أو الأصول، **inferred** = مُستنتج من الكود، **unknown** = غير محسوم. الأسماء المُعتَّمة خاصة بكل build وأُعيد حلّها في 2.26.41.6؛ وإعادة الفحص في 2.27.2.2 (القسم 1.1) تَسِم كل ادعاء مَسَّته بوسم مضمَّن.

| الآلية | أين تُفرض | بيانات التفويض | الأصناف الرئيسية للعميل (2.26.41.6) |
|-----------|---------------------|------------|-------------------------------|
| التحقق من رقم الهاتف (OTP) | تسجيل HTTP، `/v2/exist` → `/v2/code` → `/v2/register` | SMS / صوت / flash / جهاز قديم / OTP بريد / مصادقة صامتة | `K49` (`RegistrationHttpManager`)، `KotlinRegistrationBridge`، `AbstractC45307Jps` |
| العامل الثاني عند التسجيل | `/v2/register` بسبب `security_code`، ثم `VerifyTwoFactorAuth` | PIN من 6 أرقام، كلمة مرور الحساب، OTP بريد | `VerifyTwoFactorAuth`، `EnumC43759JAu`، `HOZ` |
| التحقق بخطوتين (PIN + بريد) | IQ `urn:xmpp:whatsapp:account` `<2fa>` | PIN من 6 أرقام، بريد استعادة اختياري | `C1DP` (`TwoFactorAuthManager`)، `C1DT` (`TwoFactorXmppMethods`) |
| كلمة مرور الحساب | w:mex (`whatsapp-android-mex`، `whatsapp-android-www`) | 8-20 حرفاً، حرف + رقم | `PasswordRepository`، `PasswordServerApiImpl`، `CanonicalPasswordService` |
| Passkey (WebAuthn) | `/v2/passkey_auth` عند تسجيل الدخول؛ IQ `passkey` أو w:mex للإدارة | passkey المنصة عبر Credential Manager | `PasskeyServerApiImpl`، `PasskeyCreateFlow`، `PasskeyVerifier`، `K15` |
| الجهاز الموثوق | w:mex | سجل من جهة الخادم مفتاحه `ANDROID_ID` مُجزَّأ | `TrustedDevicesServerApiImpl`، `RegTrustedDeviceGraphQLHelper` |
| تسجيل خروج ناعم / إعادة تسجيل الدخول | w:mex | لا شيء (علم حالة) | `LogoutManager`، `LogoutPushManager` |
| استعادة الحساب | w:mex، Meta canonical user | مغلّف RSA/AES لسرّ ينشئه العميل | `AccountRecoveryManager` |

نقطتان تحسمان التقرير كله:

- آلة حالة OPAQUE في `libwhatsapp.so` موصولة بكلمة مرور **النسخة الاحتياطية المشفّرة تشفيراً تاماً** (معالجات `encb/*`)، وليست بكلمة مرور الحساب (القسم 6).
- كلمة مرور الحساب في هذا البناء تُنشأ وتُغيَّر عبر `XfbWaCreatePasswordMutation` / `XfbWaChangePasswordMutation` بمغلّف RSA/AES (‏`#PWD_WA:11`)، وفقط إذا كان التطبيق يحمل بيانات تفويض canonical-user من Meta (القسم 5).

### 1.1 إعادة فحص 2.27.2.2 (ثابت، لم يُختبر شيء)

بقيت الترويسة على 2.26.41.6: أُعيد فحص الادعاءات أدناه فقط مقابل consumer 2.27.2.2 (شجرة apktool، أصول persisted-id، فروقات research archive)؛ وكل ما عداها بلا وسم ولم يُعاد التحقق منه. معرّفات الأصناف في هذا التقرير (`K49`، `C1DP`، `HOZ`، ...) هي من 2.26.41.6 وتدور مع كل build؛ والأصناف المسمّاة (غير المُعتَّمة) في الجدول أعلاه كلها ما زالت موجودة في 2.27.2.2 (found).

| العنصر | نتيجة 2.27.2.2 | المستوى |
|------|-----------------|------|
| خمسة doc_ids للاستعلامات تختلف عن القيم أدناه (`HasPassword`، `GetTwofa`، `GetTrustedDevices`، `PasskeyListExistResponse`، `PasskeyExistResponse`)؛ كما تختلف `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` | صُحّحت في مكانها في 2.3 / 2.4. كل المعرّفات الأخرى في 2.3 / 2.4 / 6.4 لم تتغيّر في 2.27.2.2 (قورنت مع `whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json`) | found |
| عمليتان جديدتان `GetAccountEmailStateQuery`، `GetAccountEmailsOptInQuery` | القسم 2.5 | found (المعرّفات، الشكل)؛ الغرض inferred |
| مسار بناء `#PWD_WA:11` ما زال موجوداً؛ و `#PWD_WAFFLE` يحمل الإصدار `12` | الأقسام 3.6، 5.3 | found |
| `libvoprf-*.so` بلا مُستدعٍ Java من WhatsApp؛ رموز ACS تمرّ عبر `libohai.so`؛ ولـOPAQUE مكدّس عميل ثانٍ (Vesta) | صُحّحت الأقسام 6.3-6.5 | found؛ حيوية Vesta unknown |
| أعلام 26215، 25565، 20409، 16591، 21638، 10452 / 10453 / 10461، 28809 ما زالت تحكم الأصناف نفسها بالثابت؛ 28755 و 30530 لم يُعاد حلّهما | القسم 11 | found / لم يُعاد التحقق |
| رسائل protobuf لأمان الحساب | لا مدخل في فرق proto بين 2.26.49.6 -> 2.27.2.2 (بحث بالاسم فقط) | found (غياب بالاسم) |

---

## 2. وسائل النقل وفهرس العمليات

### 2.1 أربع وسائل نقل

| وسيلة النقل | تُستخدم لـ | الدليل |
|-----------|----------|----------|
| HTTPS `/v2/<name>` (مكدّس التسجيل) | التحقق من الهاتف، العامل الثاني عند تسجيل الدخول، تأكيد passkey، تأكيد الجهاز | found: ثوابت المسارات في `AbstractC45307Jps` (القسم 3.1) |
| IQ `xmlns="urn:xmpp:whatsapp:account"` | ضبط PIN / البريد، الفحص والجلب؛ OTP بريد الحساب؛ اسم المستخدم وغيره | found |
| IQ `xmlns="passkey"` (smax ids 125، 126، 129) | بدء / إنهاء / مسح passkey القديم | found، محكوم بالأعلام 10452 / 10453 / 10461 |
| IQ `xmlns="w:mex"` | كل عمليات GraphQL أدناه | found |

### 2.2 مغلّف w:mex ومصدر doc_id

تُرسَل المتغيرات كـ JSON. تقريباً كل mutation تغلّف حقولها في كائن واحد: الدالة المساعِدة `AbstractC197058a0.A17(obj, vars)` تخزّن الكائن تحت المفتاح `input` (found). استثناءات: اثنان من mutations كلمة المرور `Xfb*` يضعان `encrypted_password` تحت `data` (found)؛ `PasskeyDeleteMutation` تستخدم أيضاً `input` (عبر `c16770ig.A00(obj, "input")`).

doc_ids ليست قيماً حرفية في الكود. يرسل العميل اسم العملية إضافة إلى اسم تهيئة (`whatsapp-android-mex`، `whatsapp-android-www`، `whatsapp-android-facebook-schema`)؛ يُقرأ المعرّف العددي من `assets/whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` (found). كل doc_id أدناه قُرئ من تلك الأصول في 2.26.41.6 وتم فحص اسم العملية مقابل موضع استدعاء. لا شيء منها `tested`. أُعيدت المقارنة مع أصول 2.27.2.2: المعرّفات الموسومة "2.27.2.2" في الجداول تغيّرت، وكل الباقي مطابق (found).

### 2.3 فهرس العمليات (مواضع الاستدعاء موجودة)

المتغيرات داخل `input` إلا إذا ذُكر غير ذلك. "الجذر" هو اسم كائن الاستجابة الذي يقرأه العميل.

| العملية | doc_id | التهيئة | المتغيرات | الجذر والحقول المقروءة |
|-----------|--------|--------|-----------|----------------------|
| `HasPasswordQuery` | `25379221318423478` (2.27.2.2: `25386132944400003`) | mex | لا شيء | `xwa2_has_password`: `has_password`، `upgrade_needed` |
| `DeletePasswordMutation` | `27247058691550586` | mex | لا شيء | `xwa2_delete_password`: `success`، `twofa_auto_disabled`؛ الخطأ 409 يعني "يحتاج بريداً" |
| `GetTwofaQuery` | `27608881388708005` (2.27.2.2: `27607098285573573`) | mex | `device_id` | `xwa2_get_twofa`: `twofa_enabled`، `twofa_methods[]{method,value,state}`، `is_device_trusted`، `latitude`، `longitude` (تغيّرت قراءته في 2.27.2.2: أصل نوع السلك Argo يسرد `twofa_methods{method}` و `is_device_trusted` لهذه العملية؛ و `twofa_enabled` تنتمي إلى `GetRegMethodsInfoQuery`، فتُعامَل على أنها ليست جزءاً من هذه الاستجابة) |
| `SetTwofaMutation` | `28092515560345874` | mex | `twofa_enabled` (bool)، `device_id` | `xwa2_set_twofa`: `success`، `twofa_already_enabled`، `is_device_trusted` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` | www | لا شيء | `wa_password_encryption_key`: `public_key` (PEM)، `key_id` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` | www | `data.encrypted_password` (ليس تحت `input`) | `xfb_wa_create_password` (حقول النجاح / الخطأ غير محسومة) |
| `XfbWaChangePasswordMutation` | `27534818572826036` | www | `data.encrypted_password` | `xfb_wa_change_password` |
| `AddTrustedDeviceMutation` | `24522952587403287` | mex | `device_id`، `device_name` | `xwa2_add_trusted_device.list_of_trusted_device[]` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | mex | `device_id`، `reason` (`"REREG"` في الاستدعاء الوحيد) | الجذر غير محسوم |
| `DeleteTrustedDeviceMutation` | `33867503889559538` | mex | `device_id` | `xwa2_delete_trusted_device` (bool) |
| `GetTrustedDevicesQuery` | `27391232653862770` (2.27.2.2: `27153479274308570`) | mex | `device_id` | `xwa2_get_trusted_devices.list_of_trusted_device[]`: `device_id`، `device_name`، `latitude`، `longitude`، `last_ts` |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | facebook-schema | `client_mutation_id`، `payment_type="TRUST_BINDING"`، `platform_trust_token`، `actor_id` / `logging_id` / `product_id` فارغة | ربط ثقة المدفوعات (`RunnableC53437NtS`)، ليس الجهاز الموثوق لتسجيل الدخول |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | mex | لا شيء | `xwa2_passkey_start_register.credential_create` (نص) |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | mex | `credential`، `key_attestation` | `xwa2_passkey_finish_register` (bool) |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` | mex | `credential` | `xwa2_passkey_enable` (bool) |
| `RegistrationPasskeyClear` | `25111972538494859` | mex | لا شيء | `xwa2_passkey_clear` (bool) |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | mex | `credential`، `status` (true) | `xwa2_passkey_update_client_encryption_status` (bool) |
| `PasskeyListExistResponseQuery` | `26930537423220681` (2.27.2.2: `29302342196118997`) | mex | لا شيء | `xwa2_passkey_exist_v2`: `result`، `uuid`، `passkeys[]{credential,create_ts_s,used_ts_s,password_manager,aaguid,usecases,is_disabled}` |
| `PasskeyDeleteMutation` | `25225683640428243` | mex | `credential_ids` (قائمة) | `xwa2_passkey_delete.credential_ids` |
| `AccountLoginMutation` | `27298465499757127` | mex | `phone_number` (نص JID خام) | غير مقروء |
| `AccountLogoutMutation` | `26863447609979194` | mex | `enabled_biometric` (bool)، `phone_number` | غير مقروء؛ مهلة العميل 5 ثوانٍ |
| `WWWTriggerAcountRecovery` | `24896267680055094` | mex | `nonce_encryption_key` (PEM بصيغة base64)، `use_case`، `registration_trace_id`، `request_id` | يُسلَّم nonce عبر إشعار (القسم 9) |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | mex | `nonce`، `use_case`، `encrypted_password`، `request_id`، `registration_trace_id` | رمز وصول |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | mex | `fbid`، `nonce_encryption_key`، `encrypted_password`، `request_id`، `registration_trace_id` | canonical user للجهاز المرافق |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | mex | `token` | فحص OTP لنقل الحساب، مهلة 60 ثانية |
| `ValidateVerifierConfidence` | `25879669248324812` | mex | `authResponse` (base64) | نبضة ثقة autoconf |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationDynamicUpsellShown` | `24265038133175291` / `32273353145641323` / `25435755019399064` (تغيّرت منذ 2.26.41.6، دارت بحلول 2.26.45.10 ولم تتغيّر في 2.27.2.2: `7568663459923361` / `28809288025418238`؛ و `RegistrationDynamicUpsellShown` لم يتغيّر) | mex | shown: `input="PASSKEYS"` (نص) | جدولة ترويج التسجيل |

### 2.4 عمليات في الأصول بلا موضع استدعاء في هذا البناء

جُرِي البحث في `java_src` و smali بالاسم؛ لا مرجع (found). متغيراتها واستجاباتها غير معروفة.

| العملية | doc_id |
|-----------|--------|
| `SetPasswordMutation` | `33855141324134176` |
| `CheckPasswordMutation` | `26881928138061632` |
| `PasskeyExistResponseQuery` | `25188064727509430` (2.27.2.2: `29959071793682838`) |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |

أُعيد الفحص في 2.27.2.2: لا يظهر أي من هذه الأسماء الستة (ولا `WaAcsGetConfig` / `WaAcsIssueCredentials`، القسم 6.4) في شجرة smali، فحالة "بلا موضع استدعاء" قائمة (found؛ لا يمكن استبعاد الاستخدام بالانعكاس أو عبر Argo).

في 2.26.41.6 لا يستخدم تسجيل دخول passkey عمليات الطلب / التحقق؛ بل يستخدم `/v2/passkey_auth` (القسم 7.1). عمليات المدفوعات (`PaymentsPasskey*`) والبرازيل (`BrPasskey*`) الخاصة بـ passkey أسطح مستقلة ولا تدخل ضمن التغطية.

### 2.5 جديد في 2.27.2.2

| العملية | doc_id | التهيئة | الشكل (أصل نوع السلك Argo) | ملاحظات |
|-----------|--------|--------|------------------------------|-------|
| `GetAccountEmailStateQuery` | `40577184611896434` | mex | الجذر `xwa2_get_reg_methods_info` -> `email` -> `has_email`؛ enum ‏`XWA2EmailVerificationState` | ليست في فهرس 2.26.49.6 (found). المستدعي هو شارة إعدادات بريد الحساب (جلب "يحتاج انتباهاً"، `AccountEmailBadgeManager`، صنف موضع الاستدعاء `X/5OF`، خاص بالـbuild)؛ والغرض "حالة بريد الاستعادة" inferred؛ الاستجابة الحية unknown |
| `GetAccountEmailsOptInQuery` | `39843909978589355` | mex | الجذر `xwa2_get_account_emails_opt_in` -> `opted_in` | نفس كتلة Argo؛ النص موجود في `X/Cdg` (خاص بالـbuild)؛ المتغيرات والمُشغِّل غير متتبَّعين |

العلاقة ببريد استعادة PIN (القسم 4) غير مثبتة: هذه قراءات w:mex، أما بريد PIN فيستخدم IQ ‏`<2fa>`.

---

## 3. التحقق من رقم الهاتف في حساب موجود

### 3.1 مكدّس التسجيل والنقاط النهائية

`K49` (`RegistrationHttpManager`) يبني الطلبات ويحلّل النتائج. يوجد مكدّسا HTTP: جسر Kotlin (`KotlinRegistrationBridge`، `RetryingHttpClient`) وعميل `wamsys` أصلي يُوصل إليه عبر `AbstractC45509Jtc` و `JniBridge.jvidispatch*`. المحدِّد `K49.A0b` يُعيد true إذا كانت التهيئة 24762 أو العلم **24763** مضبوطاً (found)؛ وسوم السجل تنتهي بـ `/kotlin` أو `/wamsys`.

المسارات معتَّمة بـ XOR 0x12 في `AbstractC45307Jps` وتُحَل إلى (found):

| المسار | دالة Kotlin | الحقول المُرسلة (إضافة إلى حقول الجهاز / e2e) |
|------|-----------------|------------------------------------------|
| `/v2/exist` | `performSameDeviceCheck` / `checkIfExists` | `lg`، `cc`، `in`، `foa_backup_token`، `client_capabilities`، `advertising_id`، `context`، `id`، `backup_token` |
| `/v2/challenge` | `challengeRequest` | تحدي تسجيل الدخول؛ الاستجابة `login`، `challenge`، `retry_after` |
| `/v2/code` | `generateAuthCode` | `token`، `method`، `context`، `advertising_id`، `clicked_education_link`، `manage_call_permission`، `call_log_permission`، `client_start_message` |
| `/v2/register` | `registerPhoneNumber` | `code`، `auth_response` (bytes)، `method`، `context`، `advertising_id`، إضافة إلى مُدخلات map مثل `security_code`، `reset`، `wipe_token`، `cred_token` |
| `/v2/security` | `verifySecurityCode` | `code`، `reset`، `wipe_token` (مسار قديم، العلم 26215 مُعطَّل) |
| `/v2/passkey_auth` | `passkeyAuth` | `lg`، `context`، `credential` (نتيجة التأكيد) |
| `/v2/device_logout_send`، `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation`، `fetchAccountDefenceDeviceConfirmation` | `token` |
| `/v2/wfs` | `wfsAuth` | مصادقة Meta SSO (‏"WFS")، الاستجابة `login`، `wa_ac_machine_id`، `lid` |
| `/v2/consent`، `/v2/client_log`، `/v2/pre_pn_client_log`، `/v2/autoconf`، `/v2/autoconf_verifier`، `/v2/invite_preview`، `/v2/reg_onboard_abprop` | الموافقة، سجلات القمع، التحقق الصامت، خصائص AB | ليست خاصة بالأمان |

### 3.2 الخطوات

| # | الخطوة | الدليل |
|---|------|----------|
| 1 | `/v2/exist` يُعيد حالة الحساب: أي أساليب OTP مؤهّلة، أوقات الانتظار، `second_factor_methods`، `is_device_trusted`، `passkey_auth_challenge`، `password_eligible`، حالة المحو | found (3.3) |
| 2 | إذا كان `passkey_auth_challenge` موجوداً وغير منتهٍ، يُعرَض تسجيل دخول passkey (القسم 7.1) | found |
| 3 | يختار المستخدم أسلوباً؛ `/v2/code` مع `method` | found |
| 4 | يكتب المستخدم OTP؛ `/v2/register` مع `code` و `method` | found |
| 5 | `status=ok` يُنهي التسجيل (تُقرأ `login`، `lid`، `ent_access_token`، `ent_canonical_fbid` من النتيجة). `status=fail` مع سبب (3.5) | found |
| 6 | السبب `security_code` يعني أن الحساب يملك عاملاً ثانياً: `VerifyTwoFactorAuth` يجمع PIN أو كلمة مرور أو OTP بريد ويستدعي `/v2/register` مرة أخرى (3.6) | اسم السبب found؛ التنقّل inferred |
| 7 | بعد النجاح: `RegisterName`، تسجيل الجهاز الموثوق (القسم 8)، ترويج passkey (القسم 7.2) | found |

"الحساب الموجود" ليس واجهة برمجة مستقلة: يجيب الخادم على `/v2/exist` و `/v2/register` لرقم يملك حساباً من قبل بنفس مفردات `status` / `reason`. حقول مثل `possible_migration`، `need_chat_restore_pn_verify`، `acc_tr_eligible` (نقل الحساب) و `wa_old_eligible` (التحقق عبر الهاتف القديم) تُظهر أن الخادم يوجّه تدفقات الحساب الموجود عبر نفس النداءين (الحقول found، المعنى inferred من الأسماء).

### 3.3 حقول استجابة `/v2/exist` التي يقرأها العميل

| الحقل | النوع | الاستخدام |
|-------|------|-----|
| `status` (`ok`/`fail`)، `reason` | نص | النتيجة |
| `login`، `lid` | نص | معرّفات الحساب المُعادة للعميل (المستهلك غير متتبَّع) |
| `is_device_trusted` | bool | يُخزَّن كـ `pref_is_device_trusted`؛ يخفي مربّع الجهاز الموثوق |
| `second_factor_methods` | مصفوفة نصوص | تُخزَّن كـ `pref_second_factor_methods`؛ القيم هي نصوص سلكية `EnumC43759JAu` |
| `passkey_auth_challenge`، `passkey_credential` | نص | التحدي يُخزَّن كـ `reg_passkey_auth_challenge` مع طابع زمني؛ تلميح معرّف بيانات التفويض |
| `password_eligible` | int | أهلية ترويج كلمة المرور |
| `sms_wait`، `voice_wait`، `wa_old_wait`، `email_otp_wait`، `send_sms_wait`، `silent_auth_wait`، `retry_after` | نص | فترات التهدئة لكل قناة |
| `sms_length`، `voice_length`، `wa_old_length`، `email_otp_length` | int | طول الرمز المتوقَّع |
| `email_otp_eligible`، `wa_old_eligible`، `silent_auth_eligible`، `carrier_silent_auth_eligible`، `send_sms_eligible`، `acc_tr_eligible` | int | أهلية الأسلوب |
| `email`، `wa_old_device_name` | نص | بريد مُقنَّع / تسمية الجهاز القديم (التقنيع غير مُتحقَّق منه) |
| `reset_method`، `wipe_type`، `wipe_token`، `wipe_wait`، `wipe_expiry_time`، `server_time` | مختلط | تدفق نسيان PIN (3.7) |
| `fallback_methods`، `recommended_method`، `num_visible_dbs_methods` | مصفوفة / int | ترتيب الواجهة |
| `ent_access_token`، `ent_canonical_fbid` (في `/v2/register`) | نص | بيانات تفويض canonical user من Meta |
| `violation_type`، `violated_policy`، `appeal_token`، `in_app_ban_appeal`، `version_upgrade`، `custom_block_screen` | مختلط | شاشات الحظر / الترقية (انظر تقرير الحظر) |

### 3.4 أساليب OTP

ورقة طلب الرمز المُوجَّهة من الخادم (`RequestServerDrivenOtpCodeBottomSheetFragment`، `C46760Kbq`) تعرض نصوص `method` هذه (found): `sms`، `voice`، `flash`، `wa_old`، `email_otp`، `password`، `passkey`، `send_sms`. `silent_auth` و "نقل الحساب" لهما حقلا أهلية خاصان بهما.

### 3.5 أسباب فشل `/v2/register` (المحلِّل في `KotlinRegistrationBridge`)

| `reason` | المعنى (found: الاسم؛ المعنى inferred) |
|----------|-----------------------------------------|
| `incorrect` | رمز خاطئ أو PIN خاطئ |
| `security_code` | يلزم عامل ثانٍ |
| `second_code`، `device_confirm_or_second_code` | يلزم عامل ثانٍ أو تأكيد جهاز |
| `too_many_guesses`، `guessed_too_fast` | تحديد معدّل المحاولات؛ يُعاد `guess_wait` |
| `stale`، `mismatch`، `missing`، `format_wrong` | الرمز منتهٍ / غير مطابق / غائب / مشوَّه |
| `sms_required` | يجب التحقق عبر SMS |
| `blocked`، `not_allowed`، `limited_release` | محظور، غير مسموح، حاجز إطلاق تدريجي |
| `temporarily_unavailable` | مؤقت |
| `challenge` | يلزم جولة تحدٍّ (‏`/v2/challenge`) |
| `reset_too_soon` | طُلِب إعادة ضبط نسيان PIN قبل الأوان |
| `consent`، `consent_parent_linking_already_registered` | شاشات الموافقة |

### 3.6 أساليب العامل الثاني

`EnumC43759JAu` (found): `twofac_pin`، `password`، `email_otp`، `oauth_email`، `sms`، `voice`، `flash`، `wipe_full`، `wipe_offline`. مع العلم **28755** تُوجَّه الشاشة بواسطة `second_factor_methods` ("2FA ديناميكي"، نص السياق `twofac_dynamic`)، و "تحقّق بطريقة أخرى" تفتح `Dynamic2faMethodSelectionBottomSheet`.

`K49.A0o` (‏`verifySecurityCode`):

| الشرط | السلك |
|-----------|------|
| العلم 26215 مُعطَّل | قديم: `/v2/security` مع `code` (و `reset`، `wipe_token` عند إعادة الضبط) |
| العلم 26215 مُفعَّل، الأسلوب ليس `password` | `/v2/register` مع `security_code` = السرّ بنص صريح في map الطلب، `method` |
| العلم 26215 مُفعَّل، الأسلوب `password` | تُشفَّر كلمة المرور أولاً بواسطة `HOZ.A08` إلى `#PWD_WA:11:<epoch>:<blob>` (القسم 5.3؛ 2.27.2.2: نفس مسار البناء، أُعيدت تسمية الأصناف إلى `X/H33` / `X/HE6` / `X/Ogr`، والبوابة 26215 = `0x6667` تُفحَص في مستودع التسجيل `X/O52`)؛ تُرسَل الـblob في موضع `code` من `/v2/register`؛ إذا فشل التشفير يرفع QPL `PASSWORD_ENCRYPT_FAILED` |

مفتاح المغلّف يأتي من `WaPasswordEncryptionKeyQuery` عبر `CanonicalPasswordService.A04(..., true)` (يُستدعى من `C47204KjV`، found). أي حقل طلب يحمل الـblob بالضبط على السلك قُرئ من ترتيب وسائط المُنشئ، وليس من طلب مُسجَّل (inferred).

### 3.7 نسيان PIN والمحو وإعادة الضبط بالبريد

يمكن أن يُعيد `/v2/exist` أو `/v2/register` حقول `reset_method`، `wipe_type` (‏`offline` أو `full`)، `wipe_wait` (ثوانٍ)، `wipe_token`، `wipe_expiry_time`، `server_time` (found). `VerifyTwoFactorAuth.A03` يخطّط هذه إلى أربع حالات (found): 0 غير مسموح، 1 في فترة تهدئة ("0_7 أيام، offline_info")، 2 `offline` ("7_30")، 3 `full` ("أكثر من 30"). يرسل نداء إعادة الضبط `reset=<mode>` و `wipe_token`؛ `wipe_full` و `wipe_offline` عاملان ثانيان (3.6). ما يحذفه الخادم في المحو `offline` مقابل `full` غير معروف.

---

## 4. التحقق بخطوتين (PIN) وبريد الاستعادة

### 4.1 حالة العميل

`C1DP` (‏`TwoFactorAuthManager`) يحفظ PIN محلياً (found): تفضيل `two_factor_auth_code`، مُشفَّر اختيارياً (‏`two_factor_auth_using_encryption`، يفكّه `C1DP.A01` عبر مساعِد keystore). يُستخدم لتذكير دوري "تحقّق من PIN": فترات التذكير 6 س، 12 س، يوم واحد، يوم واحد، 3 أيام، 7 أيام (‏`C1DP.A0I`، التفضيلات `two_factor_auth_nag_time`، `two_factor_auth_nag_interval`). تفضيلات أخرى: `two_factor_auth_email_set`، `two_factor_auth_dynamic_validated`، `two_factor_auth_last_code_correctness`، `pref_2fa_{sms,voice,flash,email_otp}_wait_time`.

### 4.2 نُطُق IQ (‏`xmlns="urn:xmpp:whatsapp:account"`، مهلة 32 ثانية)

| الإجراء | النُطُق | الاستجابة المقروءة | الصنف |
|--------|--------|---------------|-------|
| جلب الحالة (smax 114) | `type=get` `<2fa/>` | `<2fa>`: وجود الابن `code` يعني ضبط PIN؛ وجود الابن `email` يضبط `two_factor_auth_email_set` | `C1DT.A00`، `C28896Cgx` |
| ضبط PIN / بريد | `type=set` `<2fa><code>PIN</code><email>addr</email></2fa>` (كل ابن اختياري) | النجاح يكتب التفضيلات؛ رمز الخطأ + النص إلى المستمعين | `C1DP.A07`، `C28899Ch0` |
| فحص PIN | `type=get` `<2fa><code>PIN</code></2fa>` | وجود `code` في `<2fa>` يعني الصحة | مسار `VerifyTwoFactorAuthCodeDialogFragment`، `HandlerC25225AtN` |

PIN مكوَّن من 6 أرقام (‏`SetCodeFragment`، فحص الطول `== 6`). الضبط نوعه 1، التأكيد نوعه 2. `Fetch2FAEmailStatusJob` يُعيد قراءة الحالة (32 ثانية) ليرى إن تحقَّق البريد. ما إذا كان الخادم يُعيد أكثر من أبناء `code` / `email` غير معروف.

### 4.3 OTP بريد الحساب (مستقل عن `<2fa><email>`)

`C31107Dfz` يبني، `KRB` يحلّل (بادئة السجل `EmailVerificationXmppMethods`):

| الخطوة | النُطُق | الاستجابة |
|------|--------|----------|
| طلب OTP | `type=set` `<verify_email><lg/><lc/></verify_email>` (لغة / محلية، 2-3 أحرف) | `verify_email.wait_time` |
| التحقق من OTP | `type=get` `<verify_email><code>NNNNNN</code></verify_email>` (6 أحرف) | `verify_email.code_match` (‏`true`/`false`)، `wait_time` |

عنوان البريد نفسه ليس في هذه النُطُق (يُضبَط سابقاً، المسار غير متتبَّع). يُستخدَم من `VerifyEmailActivity` والعامل الثاني `email_otp`.

### 4.4 PIN مقابل كلمة المرور مقابل GetTwofa

`GetTwofaQuery` يُعيد `twofa_methods[]{method,value,state}`. `PasswordUpsellEligibility` يفحص وجود النصين `password` و `pin` في تلك القائمة (found). `SetTwofaMutation` يُستدعى فقط بعد إنشاء كلمة مرور، بأفضل جهد، مع معرّف الجهاز المُجزَّأ (القسم 5.2)؛ `twofa_auto_enabled` / `twofa_auto_disabled` هما عَلَما النتيجة. PIN نفسه لا يُرسَل أبداً عبر w:mex.

---

## 5. كلمة مرور الحساب

### 5.1 الكيانات

| الكيان | الدور |
|--------|------|
| `PasswordRepository` | التنسيق: `setPassword`، `getTwofa`، معرّف الجهاز (‏`computeDeviceId`) |
| `PasswordServerApiImpl` | `HasPasswordQuery`، `DeletePasswordMutation`، `GetTwofaQuery`، `SetTwofaMutation` |
| `CanonicalPasswordService` | جلب المفتاح، `A03` إنشاء، `A02` تغيير (mutations `Xfb*`، schema `whatsapp-android-www`) |
| `HOZ` | تشفير المغلّف (‏`A08` → `#PWD_WA:11`) |
| `PasswordCredentialManager` | يحفظ بيانات التفويض في Android Credential Manager (‏`saveCredential`، يُتخَطّى بدون رقم E.164) |
| الواجهة | `CreatePasswordActivity`، `ReplacePinWithPasswordActivity`، `PasswordUpgradeFragment`، `SettingsPassword`، `TrustThisDeviceActivity` |

### 5.2 الضبط / التغيير / الحذف

`PasswordRepository.setPassword` يحتاج أولاً بيانات تفويض canonical؛ بدونها يفشل برسالة "No canonical credentials available to set password" (found). لذا كلمة المرور مرتبطة بـ canonical user من Meta، وليس برقم WhatsApp فقط.

```
setPassword(pw, isChange, enableTwofa)
  isChange  -> CanonicalPasswordService.A02  XfbWaChangePasswordMutation
  !isChange -> CanonicalPasswordService.A03  XfbWaCreatePasswordMutation
               then, if enableTwofa: GetTwofa/SetTwofa best effort (device_id = base64(SHA-256(ANDROID_ID)))
each: A04 = key fetch (WaPasswordEncryptionKeyQuery) + HOZ.A08 -> data.encrypted_password
```

`device_id` هو `K2M.A01(android_id)` = Base64 (العلم 2، بلا تغليف) لـ SHA-256 لـ `Settings.Secure.ANDROID_ID` (found). الحذف لا يرسل متغيرات؛ رمز شبيه بـHTTP 409 يُخطَّط إلى نتيجة "محظور، يحتاج بريداً" (found). قواعد محلية في `CreatePasswordActivity`: طول 8 إلى 20، حرف ورقم على الأقل، يجب أن يتطابق التأكيد (found).

### 5.3 مغلّف `#PWD_WA:11` (‏`HOZ.A02` / `A08`)

```
epoch   = current time in seconds
aesKey  = random 32 B (AES-256)         iv = random 12 B
ct||tag = AES-GCM(aesKey, iv, utf8(secret))    // no AAD on this path
wrapped = RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)
blob    = 0x01 | key_id(1 B) | iv(12) | len(wrapped) as uint16 LE | wrapped | tag(16) | ct
out     = "#PWD_WA:11:" + epoch + ":" + base64(blob, URL_SAFE | NO_WRAP | NO_PADDING)
```

`key_id` يجب أن يكون بين 1 و255 (‏`CanonicalPasswordService.A01`). مفتاح RSA يُحلَّل من PEM كـ X.509 SPKI؛ مسار PKCS1 لا يفحص حجم المُقاس (فحص ≥ 4096 بت موجود فقط في `HOZ.A06`، صيغة OAEP مختلفة). يُستخدَم نفس المغلّف في ثلاثة مواضع (found): العامل الثاني للتسجيل (3.6)، إنشاء / تغيير canonical (5.2)، والاستعادة (‏`exchangeNonce`، القسم 9، مُغلَّف في JSON `{version:1,timestamp,password}`).

صيغ أخرى في `HOZ` (ليست `#PWD_WA:11`): `A03` و `A06` تستخدمان RSA-OAEP-SHA-256 بـIV صفري و AAD (مسار Waffle SSO يكتب `#PWD_WAFFLE` في `C40069Hd8` / `C40090HdT`). (2.27.2.2: نص Waffle هو `#PWD_WAFFLE` بالإصدار `12` (‏`#PWD_WAFFLE:12:<ts>:...`، في `X/A4l` و `X/ZcH`) و `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` موجود في `X/H33`؛ found كنصوص، الدلالات لم تُفكَّك، و"blob كلمة مرور مرتبط بـWAFFLE" inferred.)

---

## 6. OPAQUE وVOPRF والتشفير الأصلي

### 6.1 ما هو موجود

| العنصر | الموضع | المستوى |
|------|-------|------|
| `WESOpaqueClientRegistrationStartResult` (‏.rodata `0xaebae`)، `...LoginStartResult` (‏`0xaebd5`)، `...RegistrationFinishResult` (‏`0xaeda9`)، `...LoginFinishResult` (‏`0xaedd1`)، `...RegistrationState` (‏`0x115042`)، `...LoginState` (‏`0x115072`) | نصوص `libwhatsapp.so` | found |
| `OPAQUE_PBKDF2_SALT` (‏`0x17e129`)، `VOPRF06-HashToGroup-` (‏`0x19465a`)، `VOPRF06-Finalize-` (‏`0x19466f`) | نصوص `libwhatsapp.so` | found |
| `org/whispersystems/curve25519/NativeVOPRFExtension` | نفس المكتبة؛ صنف Java فيه `nativeBlind`، `nativeUnBlind`، `nativePcdBlind` | found |
| `libvoprf-ed25519.so`، `libvoprf-ristretto.so` | مكتبتان مستقلتان، تصدّران `JNI_OnLoad` فقط؛ غلافا Java `com.facebook.privacy.acs.VoprfEd25519` / `VoprfRistretto` | found |
| (2.27.2.2) كل ما سبق أُعيد تأكيده: `strings` على `libwhatsapp.so` في 2.27.2.2 (بايتاته تختلف عن 2.26.41.6) يسرد أنواع `WESOpaque*` الستة، ووسمي `VOPRF06-*` كليهما، و `OPAQUE_PBKDF2_SALT`؛ و `librust.so` يحمل أيضاً نصوص opaque؛ و `libvoprf-*.so` مطابقتان بايتاً ببايت لـ2.26.49.6 عدا ملاحظة build-id (17280 / 16632 بايت) ولا تحويان نصوص `VOPRF06` / `WESOpaque`. يوجد مكدّس عميل OPAQUE ثانٍ: `com/facebook/vesta/VestaClient` -> `libvesta_client_jni.so` -> `opaque-ke` مُضمَّنة في `librust.so` | found؛ أي مكدّس يخدم تسجيل دخول حياً بكلمة مرور unknown |

### 6.2 الدوال التي تشير إلى النصوص (arm64، vaddr)

العناوين وأسماء الدوال أدناه من `libwhatsapp.so` في 2.26.41.6؛ هذه المكتبة تغيّرت في 2.27.2.2 ولم تُعاد تحديد مواضع الدوال (لم يُعاد التحقق). التحقق المتقاطع بـdecompile لـ2.26.49.6 يضع عميل OPAQUE داخل `libwhatsapp.so` مع VOPRF-06 hash-to-group / finalize خاص به و KSF بـPBKDF2-HMAC-SHA512 يستخدم الحرفي `OPAQUE_PBKDF2_SALT` (found)؛ أما تخطيط KE1/KE2/KE3 ومعرّف مجموعة التشفير وصيغة AKE فتبقى unknown (لم تُفكَّك من جديد لـ2.27.2.2).

| الدالة | الحجم | المحتوى | المستوى |
|----------|------|---------|------|
| `fcn.0075a1c0` | 644 بايت | تشير إلى `VOPRF06-HashToGroup-`؛ تهيئة mbedTLS SHA-512 / تحديث ×6 / إنهاء، ثم تمريرة SHA-512 ثانية | found |
| `fcn.0075b550` | 712 بايت | تشير إلى `VOPRF06-Finalize-` و `OPAQUE_PBKDF2_SALT`؛ SHA-512 على نص finalize، ثم `mbedtls_pkcs5_pbkdf2_hmac` | found |
| `fcn.0075a618`، `fcn.0075ad40` | - | كلاهما يستدعي `fcn.0075b550`، ثم `mbedtls_hkdf_extract` + ثلاث `mbedtls_hkdf_expand` (نوع md `0xb`) | found |
| `fcn.0075a0d4` | - | يستدعي `fcn.0075a1c0` | found |

نداء PBKDF2 في `fcn.0075b550` (تفكيك): طول كلمة المرور `0x40` (64 بايت، خرج OPRF)، طول الملح `0x12` = 18 = طول التسمية `OPAQUE_PBKDF2_SALT` والمخزن المؤقت يُهيَّأ من تلك التسمية، الطول المُستمَد `0x40`، عدد التكرارات يُمرَّر من المستدعي (ليس ثابتاً في هذه الدالة)، نوع md `0xb`. نوع md `0xb` يساوي SHA-512 في ترقيم mbedTLS 3.6 (inferred من قيمة enum والأطوال 64 بايت). إذن خرج OPRF يُغذّي PBKDF2-HMAC-SHA-512 بالتسمية ASCII كملح (found لشكل النداء، inferred للتجزيء).

أدوار الدوال (blind، finalize، registration-finish، login-finish) مُستنتجة من شكل النداء. المجموعة / جناح التشفير (المنحنى، المعرّف المُلحَق ببادئات `VOPRF06-`)، تخطيطات بايتات KE1 / KE2 / KE3، محتويات envelope، وصيغة AKE **غير معروفة**؛ قُرئ الكود الأصلي كتفكيك للدوال المذكورة فقط، لا كـ decompile.

### 6.3 من يستدعيها: النسخة الاحتياطية المشفّرة، لا كلمة مرور الحساب

مدخل Java لآلة الحالة هو بروتوكول النسخة الاحتياطية المشفّرة (بادئة السجل `encb/`):

| الصنف | الدور (found) |
|-------|--------------|
| `EncBackupViewModel` | يُنشئ `C61447Rhg` (معالج تسجيل الدخول) بنص كلمة مرور النسخة الاحتياطية للمستخدم |
| `AbstractC62498S8e` | يرسل النُطُق `sendInitRegIq`، `sendBeginRegIq`، `sendFinishRegIq`، `sendInitLoginIq`، `finishLoginOnSuccess`، `sendDeleteAccountIq` (‏`EncryptedBackupProtocolHelper`) |
| `C62510S8q` (smali `X/S8q`) | معالج الاستجابة؛ `jvidispatchOOO(0xb, password, ...)` يُعيد حالة تسجيل الدخول (‏`Rtz`)، `jvidispatchOO(0x20, state)` الرسالة التالية |
| `C62511S8r` | استجابة بدء تسجيل الدخول: يُحقّق `l2` مع `l2_sig` و `ed_pub` (Ed25519)، يقرأ `count`، `backoff`، `max_attempts`، ثم `jvidispatchOIOOO(1, 100000L, state, ...)` |
| `RunnableC29321Co8` | إنهاء تسجيل الدخول: `jvidispatchOIOO(1, 100000L, state, ...)`، يقرأ حقول النموذج، يفكّ تشفير مفتاح النسخة الاحتياطية بـ AES-GCM، يبني الـproto `C25803BBm` (‏`backupKeyData_`، `r3_`، `opaqueChallenge_`، `transcript_`) |

يُمرَّر `100000` إلى نداءات الإنهاء الأصلية في كلا التسجيل وتسجيل الدخول (found). هو على الأرجح عدد تكرارات PBKDF2 (inferred: الدالة الأصلية تأخذه كمعطى). أن تلك فهارس `jvidispatch` تصب في كود `WESOpaque*` هو استنتاج من الوسائط (نص كلمة المرور داخلاً، كائنات الحالة بين النداءات، حقول `l2` / `r3`) ومن غياب أي مستهلك آخر؛ لا رمز Java يُسمّي OPAQUE. كود كلمة مرور الحساب (القسم 5) لا يلامسها أبداً.

### 6.4 VOPRF الآخر: رموز Meta ACS

`NativeVOPRFExtension` و `libvoprf-ed25519.so` لهما مستهلكا Java `C1N9` (‏`ACSTokenProviderImpl`، بادئة السجل `ACSToken/`) و `KYL` (تغيّر في 2.26.49.6 / 2.27.2.2: `libvoprf-ed25519.so` / `libvoprf-ristretto.so` بلا مُستدعٍ من WhatsApp؛ الأصناف الوحيدة التي تحمّلهما هي أغلفتها `com.facebook.privacy.acs.Voprf*` ولا يشير إليها شيء. كود `ACSToken/` يقع الآن في `X/Z7B` و `X/ZlY` و `X/ZmM` ويستخدم `com.whatsapp.infra.acs.VoprfEd25519` الذي يحمّل `libohai`؛ و `NativeVOPRFExtension` من libsignal (‏`libcurve25519.so`، بلا نصوص `VOPRF06`) تتولى تعمية / فكّ تعمية ACS. الاستخدام بالانعكاس للمكتبات voprf غير مستبعد؛ found): عامل التعمية، الرمز المُعمَّى الموقَّع، برهان DLEQ، فكّ التعمية، السرّ المشترك (نصوص found هي `blinding_factor_string`، `shared_secret_string`، `ACSToken/processSignedBlindedToken`). العمليات المطابقة في الأصول هي `WaAcsGetConfig` (‏`27388182297440754`) و `WaAcsIssueCredentials` (‏`26645395115100537`)؛ لا يظهر أي اسم منهما في الكود، لذا نقل طلب الرمز غير متتبَّع. هذا رمز تفويض مجهول الهوية وليس تسجيل دخول بكلمة مرور.

#### 6.4a جبر `libvoprf-ed25519.so` الأصلي: VOPRF بتعمية إضافية على Ed25519 (decompile أصلي: 2.26.36.1، found)

(2.27.2.2: المكتبة مطابقة بايتاً ببايت لبناء 2.26.49.6 عدا ملاحظة build-id ذات 20 بايت، فكل ما يلي ينتقل بالتطابق البايتي؛ found. عناوين `FUN_` من تشغيل Ghidra لـ2.26.36.1؛ وفي dump لـ2.26.49.6 تُسمّى نقاط دخول JNI: `FUN_00102004` (blind)، `FUN_00102184` (unblind)، `FUN_00102388` (computeSharedSecret)، `FUN_001024e8` (unblindBatched)، `FUN_00102714` (verify).)

§6.4 أعلاه تُسمّي المكتبة فقط بنصوص تصدير JNI وغلاف Java. تفكيك Ghidra لملف `.so` بمعمارية ARM64 (المُوصَّل عبر جسر JNI `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`، يصدّر `initVoprfBuffer`، `blind`/`cleanUpBlind`، `unblind`/`cleanUpUnblind`، `unblindBatched`، `computeSharedSecret`/`cleanUpComputeSharedSecret`، `verifyEd25519`) يُعطي المجموعة والحساب الذي يُشغَّل فعلياً:

| العنصر الأساسي | الدالة/الدوال | المستوى |
|-----------|-------------|------|
| المجموعة: Ed25519، صيغة noclamp | `crypto_scalarmult_ed25519_noclamp`، `crypto_scalarmult_ed25519_base_noclamp`، `crypto_core_ed25519_{add,sub,is_valid_point,scalar_random,scalar_reduce,from_uniform}` | found |
| التجزيء | `crypto_hash_sha512` | found |
| التحويل إلى منحنى | Elligator2، عبر `crypto_core_ed25519_from_uniform` على مُلخَّص SHA-512 ذي 64 بايت | found |

`blind(msg)` — `FUN_00106dc8` (found، decompiled):
1. `r = crypto_core_ed25519_scalar_random()` — عدد عشوائي للتعمية 32 بايت (معطى خرج).
2. `B = crypto_scalarmult_ed25519_base_noclamp(r)` = `r·G`.
3. `h = crypto_hash_sha512(msg)` (64 بايت).
4. `H = crypto_core_ed25519_from_uniform(h)` — تحويل Elligator2 لـ `h` إلى نقطة Ed25519.
5. `blinded = crypto_core_ed25519_add(H, B)` → **`blinded = HashToPoint(SHA512(msg)) + r·G`**.

هذه تعمية **إضافية** (‏`H + r·G`)، وليست التعمية الضربية `r·HashToPoint(msg)` التي تستخدمها أجنحة VOPRF على نمط RFC 9497. فحوص طول 32 بايت تحرس العدد/النقطة؛ نصوص الفشل "Blinded message doesn't represent a point on Ed25519 curve" و "Failed to add hashedMessagePoint to blindingFactor" تؤكد خطوة إضافة النقطة.

`computeSharedSecret(...)` — `FUN_0010689c` (found، جزئي): يأخذ استجابة الخادم المُقيَّمة إضافة إلى العدد/مادة المفتاح المُخزَّنة للتعمية، يُخصّص مخزناً مؤقتاً للخرج بحجم 0x40 (64 بايت)، ويُستنتج السرّ المشترك بـSHA-512 بعد إزالة حَدّ التعمية `r·G`. السرّ المشترك المُستند إلى SHA-512 بـ64 بايت found؛ جبر فكّ التعمية الدقيق وأي تسمية KDF/فصل مجال في خطوة finalize لم يُنقَلا بالكامل من الـdecompile (unknown). (صُحّح بإعادة الاشتقاق في 2.26.49.6، ولم يتغيّر في 2.27.2.2: ‏`computeSharedSecret` = ‏`SHA-512(message || unblindedSignature)` يُكتب في مخزن مؤقت بـ64 بايت يوفّره المستدعي، وليس مخصَّصاً بـmalloc؛ وفكّ التعمية هو `Z - bf*Y`؛ وتحدّي DLEQ للبرهان المفرد هو `SHA-512(G||Y||M||Z||t2||t3)` بلا تسميات؛ وسياق DLEQ المُجمَّع هو `"OPRFV1-" 0x01 "-ed25519-SHA512"`؛ و `verify` = ‏`crypto_sign_verify_detached`؛ found.)

هذا يُعمّق وصف §6.4 لـACS فقط، لا سؤال OPAQUE لكلمة مرور الحساب: لم تُفكَّك `libvoprf-ristretto.so` الشقيقة في 2.26.36.1، لذا ما إذا كانت تُشغّل نفس بناء Ed25519 الإضافي أو جناحاً مختلفاً (مثل الجناح الضربي القياسي) كان غير معروف (تغيّر في 2.26.49.6، مطابقة بايتياً في 2.27.2.2: ‏`blind = ristretto255_from_hash(SHA-512(msg)) + r*B`، إضافية أيضاً، بسياق `"OPRFV1-" 0x01 "-ristretto255-SHA512"`؛ found)؛ أي مكتبة VOPRF تستدعيها فعلياً آلة حالة OPAQUE في §6.1-§6.3 — هذا مسار Ed25519 لـACS مقابل مسار VOPRF06 الذي توحي به وسوم نصوص `VOPRF06-*` في §6.2 — يبقى غير محسوم، كما تذكر §6.5 و§16 سابقاً. لا شيء هنا من تسجيل حركة سير أو Frida؛ هو تفكيك ثابت للملف `.so` المشحون فقط.

### 6.5 ما يعنيه هذا لـ"تسجيل الدخول بكلمة مرور"

| الدعوى | الحالة في 2.26.41.6 (مع وسم إعادة فحص 2.27.2.2 مضمَّناً) |
|-------|---------------------|
| تسجيل الدخول بكلمة مرور الحساب يستخدم OPAQUE | لا يدعمه الكود: تُرسَل كلمة المرور كمغلّف RSA/AES (‏`#PWD_WA:11`)، ولا تُبنى أي رسالة OPAQUE في المسارات المقروءة؛ `SetPasswordMutation` و `CheckPasswordMutation` بلا موضع استدعاء |
| يوجد عميل OPAQUE أصلي | found (ما زال موجوداً في 2.27.2.2؛ إضافة إلى مكدّس Vesta / `opaque-ke`، القسم 6.1) |
| يخدم كلمة مرور النسخة الاحتياطية المشفّرة | found (مُستدعي Java)، الارتباط بالرموز الأصلية inferred. 2.27.2.2: معالجات `encb/` (‏`EncBackupViewModel`، `sendBeginRegIq`) ومستدعيات `jvidispatchOOO` ما زالت موجودة (دارت معرّفات الأصناف: مثل `X/Hrs`، `X/IZ2`، `X/Zez`)؛ الارتباط لم يتغيّر بحسب شكل الوسائط |
| الخادم يخزّن محقِّقاً (verifier) عوضاً عن كلمة مرور الحساب | unknown |

نصوص Java تبدو كدليل OPAQUE لكنها غير ذات صلة (found): `opaqueChallenge_` (بروتوكول إقلاع النسخة الاحتياطية أعلاه)، `opaquePayload_` (‏`C61318RfY`، إطار نقل tethered)، `OpaqueConfig` / `prefersOpaqueConfig` (تهيئة bitmap في `EnumC167127Ba`)، `OpaqueKey(` (‏`C44715Jfl`، غلاف نص)، `KE1` (‏`X.KE1` صنف Android Compose)، `opaque_client_data` (عمود مزامنة السجل التاريخي).

---

## 7. مفاتيح الدخول (WebAuthn)

### 7.1 تسجيل الدخول عند التسجيل

| الخطوة | الدليل |
|------|----------|
| `/v2/exist` يُعيد `passkey_auth_challenge`؛ `K15.A03` يقبله ما دام أصغر من `SignalCredentialStateController.MAX_RETRY_TIME` | found |
| `PasskeyVerifier.onPasskeyChallengeReceived` يُشغّل تأكيداً لبيانات تفويض قابلة للاكتشاف عبر `androidx.credentials` (‏`PasskeyLowLevelAndroidApiImpl.loginWithPasskey`)؛ تُحفَظ المرحلة في التفضيل `passkey_login_stage` | found |
| `K49.A0l` يرسل النتيجة كـ `credential` إلى `/v2/passkey_auth` | found |
| الاستجابة: `status` (‏`ok`/`fail`)، `reason` (‏`temporarily_unavailable`، `disabled`)، `credential_create` (نص)، `login`، `cred_token` | found |
| `cred_token` يُخزَّن لكل رقم هاتف في `passkey_disabled_cred_token_map` ويُرسَل مرة أخرى كـ `cred_token` في طلبات لاحقة عندما يكون العلم **25565** مُفعَّلاً | found؛ الغرض (إثبات أن passkey عُطِّل) inferred |

نتائج جانب العميل تُسجَّل كـ `passkey_client_login_{cancelled,nopasskey,ineligible,error,success}`. `prepareGetCredential` يُستخدَم فقط على Android 14+ (‏SDK 34) والعلم **21638** (found).

### 7.2 الإنشاء والإدارة

ترويج بعد خطوة 2FA: `VerifyTwoFactorAuth.onCheckPasskeyUpsellAfter2FA` يستخدم `PasskeyCreateEducationScreen` أو بطاقة سفلية؛ العلم **20409** يُبدّل بين تدفق التحكم ومسار الترويج السريع (QP)، العلم **16591** يُضيف فحص أهلية (found).

| العملية | بوابة MEX | احتياط IQ (‏`xmlns="passkey"`) |
|-----------|----------|---------------------------------|
| بدء التسجيل | العلم **10453** | smax 125، `type=get` |
| إنهاء التسجيل | العلم **10452** | smax 126، `type=set` |
| المسح | العلم **10461** | smax 129، `type=set` |
| القائمة / الوجود، الحذف، التفعيل، تحديث حالة التشفير | دائماً MEX | لا شيء |

`credential_create` من بدء التسجيل يُخزَّن مؤقتاً في `passkey_create_challenge`. إنهاء التسجيل يرسل `credential` و `key_attestation`؛ حمولة الـattestation تُبنى فقط إذا كان العلم **28809** مُفعَّلاً (base64 لـkey attestation، `getKeyAttestationPayload`). العلم **8877** يُغلّف البدء / الإنهاء في مساعِد إعادة محاولة / مهلة (‏`C29707Cw7`، الدور inferred). `PasskeyRandomizedDailyCronJob` و `PasskeyExistsCache` يُحدّثان قائمة الوجود؛ استجابة الوجود تخزّن `uuid` في `reg_passkey_exists_uuid`.

### 7.3 PRF والتشفير من جانب العميل

`PasskeyPrfSecrets` يستخدم مُدخل PRF الثابت `WhatsAppPasskeyStaticPrfInputV1` ويخزّن مفتاحاً جذرياً مُستمَداً من PRF في `prf_derived_root_key.key` (تسمية مفتاح التغليف `prf_derived_root_key_file_encapsulation_key`). `RegistrationPasskeyUpdateClientEncryptionStatusMutation` يُخبر الخادم أن passkey يُستخدَم للتشفير من جانب العميل. المستهلك هو تدفق النسخة الاحتياطية المشفّرة (‏`VerifyPasskeyFragment`، inferred من موضع الصنف).

---

## 8. الأجهزة الموثوقة

| العنصر | القيمة |
|------|-------|
| `device_id` | `Base64(SHA-256(ANDROID_ID))` (بلا تغليف)، `K2M.A01` |
| `device_name` | `<MANUFACTURER>-<MODEL>` (‏`HO4.A00`) |
| مربّع الاختيار | يُعرَض في `VerifyPhoneNumber` و `VerifyTwoFactorAuth` عندما يكون العلم **30530** مُفعَّلاً و `pref_is_device_trusted` خاطئ؛ التفضيلات `pref_trusted_device_checkbox_shown` / `_checked` |
| إكمال التسجيل (‏`RegisterName`) | وافق: `AddTrustedDeviceMutation`؛ لم يوافق: `UntrustTrustedDeviceMutation` مع `reason="REREG"` (‏`C29652Cu9`، found) |
| الإعدادات | `TrustedDevicesRepository` يسرد (‏`GetTrustedDevicesQuery`) ويحذف (‏`DeleteTrustedDeviceMutation`)؛ `TrustThisDeviceActivity` |
| التأثير | `is_device_trusted` يُعاد من `/v2/exist`، `/v2/register`، `GetTwofa` و `SetTwofa`؛ يستخدمه العميل لتخطّي مربّع الاختيار. أن الجهاز الموثوق يتخطّى مطالبة PIN / كلمة المرور هو استنتاج؛ لا كود عميل يتخطّى العامل الثاني |

عناصر `list_of_trusted_device[]` تحمل `device_id`، `device_name`، `latitude`، `longitude`، `last_ts` (موضع آخر استخدام من جهة الخادم؛ طريقة استنتاجه غير معروفة).

---

## 9. استعادة الحساب (canonical user من Meta)

`AccountRecoveryManager` لا يستعيد محادثات WhatsApp أو حساب رقم الهاتف. يُعيد إنشاء بيانات تفويض canonical-user لحساب مرتبط بـFB (found).

| الخطوة | التفصيل |
|------|------|
| المُحفِّز | `maybeRecoverAccount`: لا canonical user، أو بيانات التفويض غير صالحة؛ صيغة مؤجَّلة محكومة بالعلم **16017** |
| مفتاح العميل | يُنشئ زوج مفاتيح، يرسل المفتاح العام (PEM، base64) كـ `nonce_encryption_key` في `WWWTriggerAcountRecovery` مع `use_case`، `registration_trace_id`، `request_id` |
| Nonce | يصل عبر إشعار؛ المهلة تُنتج "Account Recovery Failed due to Nonce notification timeout" |
| التبادل | `WWWExchangeNonceForAccessToken` مع `nonce`، `use_case`، `request_id`، `registration_trace_id`، `encrypted_password` = مغلّف `#PWD_WA:11` لسرّ عميل عشوائي داخل JSON `{version:1,timestamp,password}` |
| المرافق | `WWWGetNonceForCompanionDevice`، `WWWTradeNonceForAccessTokens` يفعلان نفس الشيء للأجهزة المرتبطة (‏`CompanionCanonicalUserNonceManager`، `CompanionCanonicalUserAccessTokenJob`) |
| ذو صلة | `WWWValidateCanonicalUser`، `WWWCanonicalUserValid`، `WWWAppGenerateCanonicalNonce` (مواضع استدعاء موجودة؛ الحقول غير مقروءة) |

الإملاء `Acount` هو إملاء WhatsApp نفسه. خوارزمية مفتاح تشفير nonce (الزوج يأتي من `N6T.A02`) غير محسومة.

---

## 10. تسجيل الدخول والخروج

`LogoutManager` يُنفّذ تسجيل خروج ناعماً (متعدد الحسابات) ومسار إعادة تسجيل الدخول (found).

| الإجراء | السلك | ملاحظات |
|--------|------|-------|
| تسجيل الخروج | `AccountLogoutMutation` `{phone_number, enabled_biometric}` | `enabled_biometric` من إعداد بيومتري؛ مهلة 5 ثوانٍ، ثم يستمر تسجيل الخروج محلياً ("timed out, proceeding with logout") |
| الدفع | `LogoutPushManager` يُعطِّل / يُعيد تفعيل دفع GCM (‏`"re-enable"` عند التراجع) | found |
| محلي | `markCurrentAccountLoggedOut`، `removeLoggedOutAccountWithCleanup`، `deleteGmsBackupState`، واجهة حذف محادثات اختيارية (‏`DeleteChatsOnLogoutDialog`، `LoggedOutChatsFragmentDialog`) | found |
| إعادة تسجيل الدخول | `AccountLoginMutation` `{phone_number}`، ثم `loginBack` → `actionReconnect`؛ انتظار حتى 7 ثوانٍ للاتصال | `PrimaryLoginBackActivity` |

هو علم حالة في جانب الخادم لإعداد متعدد الحسابات، وليس تسجيل دخول رقم الهاتف في القسم 3 ولا إزالة جهاز مرتبط. العلم **28385** يُقرأ في `LogoutManager` (الدور غير محسوم).

---

## 11. أعلام الميزات

المعرّفات بالخط العريض. الأنواع: B = خاصية AB منطقية، C = تهيئة. الأسماء ليست في العميل؛ الدور هو ما يفعله الكود بالعلم.

إعادة فحص 2.27.2.2 (found، بالثابت السداسي عشري في smali): 26215 (`0x6667`، `X/O52`)، 25565 (`0x63dd`، `X/O52` و `PasskeyUseCase`)، 20409 (`0x4fb9`) و 16591 (`0x40cf`) في `VerifyTwoFactorAuth`، 21638 (`0x5486`) في `PasskeyAndroidApi`، 10452 / 10453 / 10461 (`0x28d4` / `0x28d5` / `0x28dd`) و 28809 (`0x7089`) في `PasskeyServerApiImpl`. لم يُعاد حلّها: 28755 (‏`0x7053` لم يعد في `VerifyTwoFactorAuth`؛ ونص `twofac_dynamic` وورقة سفلية للـ2FA الديناميكي ما زالا موجودين)، 30530 (‏`0x7742` يظهر في `X/NL3`، صنف البوابة غير مؤكد)، 24762 / 24763، 5156، 5711، 8877، 31281، 16017، 28385.

| المعرّف | الموضع | يتحكم في |
|----|-------|----------|
| **24762** (C) / **24763** (B) | `K49.A0b` | مكدّس تسجيل Kotlin بدل `wamsys` الأصلي |
| **26215** | `K49` فحص / إعادة ضبط رمز الأمان | العامل الثاني للتسجيل عبر `/v2/register`، يُفعّل مغلّف كلمة المرور؛ مُعطَّل = `/v2/security` القديم |
| **25565** | `K49.A0M` | إرسال `cred_token` المُخزَّن |
| **28755** | `VerifyTwoFactorAuth` | اختيار أسلوب 2FA الديناميكي من `second_factor_methods` |
| **30530** | `VerifyPhoneNumber`، `VerifyTwoFactorAuth` | مربّع اختيار الجهاز الموثوق |
| **20409** | `VerifyTwoFactorAuth` | ترويج passkey QP بعد 2FA مقابل التحكم |
| **16591** | `VerifyTwoFactorAuth` | فحص أهلية passkey قبل الترويج |
| **21638** | `PasskeyAndroidApi` | `prepareGetCredential` (‏Android 14+) |
| **10452** / **10453** / **10461** | `PasskeyServerApiImpl` | MEX بدل IQ للإنهاء / البدء / المسح |
| **28809** | `PasskeyServerApiImpl` | حمولة key attestation |
| **8877**، **31281** | `PasskeyCreateFlow` | مساعِد إعادة المحاولة؛ مسار بديل لـpasskey المدفوعات (الأدوار inferred) |
| **5156** | `SetCodeFragment` | عرض "إضافة بريد" بعد ضبط PIN |
| **5711** | `TwoFactorAuthActivity`، `SetCodeFragment` | تخطيط فقط (يخفي مؤشر الصفحة) |
| **16017** | `AccountRecoveryManager` | معالجة nonce مؤجَّلة |
| **28385** | `LogoutManager` | غير محسوم |

---

## 12. حالات الخطأ

| العرض | السبب | الإصلاح / الملاحظة |
|---------|-------|------------|
| `/v2/register` بسبب `security_code` أو `second_code` | الحساب يملك عاملاً ثانياً | إرسال PIN / كلمة المرور / OTP البريد عبر `/v2/register` (3.6) |
| `PASSWORD_ENCRYPT_FAILED` (QPL) | فشل جلب المفتاح، `key_id` خارج 1-255، أو استثناء تشفير (سجلات `encryptRegistrationPassword/*`) | إعادة المحاولة؛ يُلغي العميل المحاولة |
| `reset_too_soon` | إعادة ضبط نسيان PIN قبل انقضاء `wipe_wait` | الانتظار؛ حالة الواجهة 1 |
| `too_many_guesses` / `guessed_too_fast` | حدّ محاولات PIN أو OTP | الانتظار `guess_wait` |
| `No canonical credentials available to set password` | لا canonical user من Meta على الجهاز | إكمال إعداد canonical user أولاً |
| فشل إنشاء / تغيير كلمة المرور | حمولة `xfb_wa_*` غير ناجحة؛ رمز الخطأ يُخطَّط بواسطة `CanonicalPasswordService.A00` | enum خطأ الواجهة `EnumC49982M3j` |
| `DeletePassword` 409 | يلزم بريد الحساب قبل الإزالة | إضافة بريد أولاً |
| `Account Recovery Failed due to Nonce notification timeout` | الإشعار لم يُستلَم | إعادة محاولة المُحفِّز |
| `...passwordPublicKeyStr is null` / `passwordKeyIdStr is null` | شهادة التشفير غائبة في تبادل الاستعادة | إعادة المحاولة |
| `LogoutManager/callLogoutApi/timed out` | لا استجابة في 5 ثوانٍ | يستمر تسجيل الخروج محلياً |
| Passkey: `NoCredentialException`، `NotAllowedError`، GMS قديم جداً، خدمات Play غائبة | فشل Credential Manager | التراجع إلى أساليب أخرى |

---

## 13. التمييزات الرئيسية

| أ | ب |
|---|---|
| كود OPAQUE الأصلي (كلمة مرور النسخة الاحتياطية المشفّرة، نُطُق HSM `encb/*`) | كلمة مرور الحساب (‏`XfbWa*` + `#PWD_WA:11`) |
| `libvoprf-*.so` + `NativeVOPRFExtension` (رموز ACS مجهولة الهوية) | آلة حالة OPAQUE (‏`WESOpaque*`) |
| PIN (‏IQ `<2fa>`، 6 أرقام) | كلمة مرور (‏w:mex، 8-20 حرفاً) |
| `<2fa><email>` (بريد استعادة لإعادة ضبط PIN) | تدفق OTP `<verify_email>` والعامل الثاني `email_otp` |
| `SetTwofaMutation` (علم لكل معرّف جهاز بعد كلمة المرور) | IQ ضبط PIN |
| الجهاز الموثوق (تسجيل الدخول، `AddTrustedDeviceMutation`) | `WhatsappTrustedDeviceRegistration` (ربط ثقة المدفوعات) |
| `AccountLogoutMutation` (تسجيل خروج ناعم) | إلغاء ربط جهاز مرافق (‏`remove-companion-device`) وتسجيل خروج الحظر |
| `WWWTriggerAcountRecovery` (بيانات تفويض canonical user) | محو نسيان PIN (‏`wipe_*`، `/v2/security`) |
| `#PWD_WA:11` (‏WhatsApp) | `#PWD_WAFFLE` (‏Waffle SSO) |
| عمليات `PasskeyServerApiImpl` (مفاتيح دخول الحساب) | `PaymentsPasskey*`، `BrPasskey*` |
| `/v2/passkey_auth` (تأكيد تسجيل الدخول) | `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` (بلا موضع استدعاء) |

---

## 14. Baileys (‏`baron-baileys-v2`)

مُقارَن مع `src/Socket/privacy.js` و `src/Socket/registration.js`.

| العنصر | APK 2.26.41.6 | Baileys | النتيجة |
|------|---------------|---------|--------|
| doc_ids للأجهزة الموثوقة، تسجيل الدخول، تسجيل الخروج، كلمات المرور، passkeys | الأصول | نفس الأرقام | تطابق في 2.26.41.6؛ وفي 2.27.2.2 تختلف الأصول في `HasPassword`، `GetTwofa`، `GetTrustedDevices`، `PasskeyListExistResponse`، `PasskeyExistResponse` (القسم 2.3)، ولم تُعاد مقارنة Baileys |
| `accountLogin` / `accountLogout` | `input{phone_number}` / `input{phone_number, enabled_biometric}` | نفسه | تطابق |
| `getTrustedDevices` | `input{device_id}` يُرسَل دائماً | `{}` | اختلاف؛ سلوك الخادم بدون `device_id` غير معروف |
| سبب `untrustTrustedDevice` الافتراضي | `"REREG"` في الاستدعاء الوحيد | `'USER_INITIATED'` | اختلاف، الأسباب الأخرى غير معروفة |
| عمليات passkey | المتغيرات `credential`، `key_attestation`، `credential_ids`؛ الجذور `xwa2_passkey_*` | لم تُنفَّذ في الملفات المقروءة | استخدام أشكال APK |
| `SetPassword` / `CheckPassword` | بلا موضع استدعاء | doc_ids فقط | غير مُتحقَّق منه، لا يُعتمَد عليه |
| تشفير `#PWD_WA:11` | القسم 5.3 | غير موجود في شجرة `src` المقروءة | التنفيذ من القسم 5.3 |

لماذا يفشل عميل مستقل على هذه المسارات (inferred، لا شيء مُختبَر): نقاط التسجيل النهائية تتوقّع حقول الطلب المحمية بـe2e التي يبنيها التطبيق (‏`C45446JsB`)؛ نداءات كلمة المرور والاستعادة تحتاج بيانات تفويض canonical user؛ تأكيد passkey يحتاج مُصادِقاً من المنصة.

---

## 15. التدفقات الكاملة

### 15.1 التحقق من رقم يملك حساباً من قبل

```
[User]            [Client]                                   [Server]
  │ enter number    │                                           │
  ▼                 ▼                                           │
            POST /v2/exist ───────────────────────────────────►│
                    │◄── methods, waits, second_factor_methods, │
                    │    passkey_auth_challenge, is_device_trusted
  passkey? ─yes──►  Credential Manager assertion                │
                    POST /v2/passkey_auth {credential} ────────►│
                    │◄── status, login, cred_token              │
  no                ▼                                           │
            POST /v2/code {method} ─────────────────────────────►│  OTP sent (sms/voice/flash/wa_old/email_otp)
  type OTP ──►  POST /v2/register {code, method} ───────────────►│
                    │◄── ok | fail(reason)                      │
   reason=security_code / second_code                           │
  PIN / password ─► POST /v2/register {security_code | #PWD_WA blob, method}
                    │◄── ok (login, lid, ent_access_token)      │
                    ▼                                           │
        optional: AddTrustedDeviceMutation | UntrustTrustedDeviceMutation(REREG)
        optional: passkey upsell -> StartRegister -> Credential Manager -> FinishRegister
  forgot PIN ─────► reset=<mode>, wipe_token (after wipe_wait) ─►│
```

### 15.2 ضبط PIN وبريد استعادة

```
[Client]  IQ get <2fa/> ───────────────► [Server]  <2fa>[<code/>][<email/>]
[Client]  IQ set <2fa><code>NNNNNN</code><email>x</email></2fa> ──► ok | error(code,text)
[Client]  Fetch2FAEmailStatusJob: IQ get <2fa/> until <email> present
[Client]  IQ get <2fa><code>NNNNNN</code></2fa> ──► <2fa><code/></2fa> = correct   (periodic reminder)
```

### 15.3 إنشاء كلمة مرور حساب

```
[Client]  canonical credentials present? ── no ─► fail
[Client]  WaPasswordEncryptionKeyQuery ──► public_key (PEM), key_id (1..255)
[Client]  HOZ.A08: AES-GCM + RSA-PKCS1 wrap -> "#PWD_WA:11:<epoch>:<blob>"
[Client]  XfbWaCreatePasswordMutation {data:{encrypted_password}} ──► success
[Client]  (best effort) GetTwofaQuery / SetTwofaMutation {input:{twofa_enabled:true, device_id}}
```

---

## 16. المجاهيل

| الموضوع | السبب |
|-------|--------|
| جناح تشفير OPAQUE (المجموعة، المعرّف بعد `VOPRF06-`)، تخطيطات KE1 / KE2 / KE3 وenvelope، صيغة AKE | أصلي، قُرئ كتفكيك لـ4 دوال فقط |
| ما إذا كانت `libvoprf-ristretto.so` تُشغّل نفس بناء Ed25519 الإضافي الذي تُشغّله `libvoprf-ed25519.so` (§6.4a) | لم تُفكَّك في 2.26.36.1؛ حُسمت كإضافية في decompile لـ2.26.49.6 (مطابقة بايتياً في 2.27.2.2)، انظر §6.4a |
| جبر فكّ التعمية الدقيق لـ`computeSharedSecret` وأي تسمية KDF/فصل مجال في خطوة finalize لديها (§6.4a) | لم يُنقَل بالكامل من decompile لـ`FUN_0010689c`؛ حُسم لاحقاً كـ `SHA-512(message \|\| unblindedSignature)` (2.26.49.6، لم يتغيّر في 2.27.2.2) |
| ارتباط فهارس `jvidispatch` للنسخة الاحتياطية المشفّرة بكود `WESOpaque*` | عبر شكل الوسائط، لا عبر رمز |
| عدد تكرارات PBKDF2 لـKSF في OPAQUE | يُمرَّر كمعطى؛ `100000` هو الحرفي الذي يُمرّره مستدعو Java |
| ما إذا كان أي مسار يرسل كلمة مرور عبر OPAQUE لكلمة مرور الحساب | لا مسار كهذا وُجد؛ الأغلفة المخفية خلف إرسال عددي لا يمكن استبعادها |
| استجابات `XfbWa*`، `AccountLogin`، `AccountLogout`، `UntrustTrustedDevice` | الجذر والحقول غير مقروءة |
| العمليات بلا موضع استدعاء (2.4) | المتغيرات والاستجابات غير معروفة |
| الحقل الدقيق الذي يحمل blob الـ`#PWD_WA` في `/v2/register` | مُستنتَج من ترتيب المُنشئ |
| معنى حقلي `login`، `lid` المُعادين من `/v2/exist` و `/v2/passkey_auth` | المستهلكون غير متتبَّعين |
| تأثير `wipe_full` / `wipe_offline` على الخادم | العميل يعرض نصاً فقط |
| ما إذا كان الجهاز الموثوق يتخطّى العامل الثاني | جانب الخادم؛ لا منطق تخطّي في العميل |
| خوارزمية زوج مفتاح الاستعادة (‏`N6T.A02`) | غير مقروءة |
| أدوار الأعلام 8877، 31281، 28385 | بوابات فقط |
| أي مكدّس OPAQUE (`libwhatsapp.so` مقابل Vesta / `opaque-ke`) يخدم تسجيل دخول حياً بكلمة مرور (2.27.2.2) | كلاهما موجود في الكود الثابت |
| غرض واستجابة `GetAccountEmailStateQuery` / `GetAccountEmailsOptInQuery` الحية (2.27.2.2) | شكل Argo فقط |
| حركة السير الفعلية | تحليل ثابت فقط |
