<!-- src-sha1: 2946b5c6110653ad155c895f737a90cae696d99c -->
# WhatsApp Безопасность аккаунта — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-22
**Область:** верификация номера телефона в существующий аккаунт (регистрационный HTTP `/v2/*`), методы второго фактора, PIN двухэтапной верификации и email восстановления, пароль аккаунта (конверт `#PWD_WA`, зависимость от canonical-user), нативный код OPAQUE / VOPRF и то, чему он реально служит, вход и управление passkey, доверенные устройства, восстановление аккаунта (обмен nonce canonical user), мягкий логаут / login-back, операции w:mex (doc_id, переменные, корни ответов), feature flags, заметки для Baileys

---

## 1. Что это такое (технически)

"Безопасность аккаунта" в Android-клиенте — это не одна подсистема. Это пять независимых механизмов, наслоенных на поток регистрации по номеру телефона. Все утверждения — статический анализ декомпилированного APK; ничего не захватывалось на проводе. Уровень: **found** = прочитано в коде или ассетах, **inferred** = выведено из кода, **unknown** = не выяснено. Обфусцированные имена привязаны к конкретной сборке и были переразрешены в 2.26.41.6; перепроверка 2.27.2.2 (раздел 1.1) помечает каждое затронутое утверждение inline.

| Механизм | Где применяется | Credential | Основные классы клиента (2.26.41.6) |
|-----------|---------------------|------------|-------------------------------|
| Верификация номера (OTP) | регистрационный HTTP, `/v2/exist` → `/v2/code` → `/v2/register` | SMS / голос / flash / старое устройство / email OTP / тихая авторизация | `K49` (`RegistrationHttpManager`), `KotlinRegistrationBridge`, `AbstractC45307Jps` |
| Второй фактор при регистрации | `/v2/register` reason `security_code`, затем `VerifyTwoFactorAuth` | 6-значный PIN, пароль аккаунта, email OTP | `VerifyTwoFactorAuth`, `EnumC43759JAu`, `HOZ` |
| Двухэтапная верификация (PIN + email) | IQ `urn:xmpp:whatsapp:account` `<2fa>` | 6-значный PIN, опционально email восстановления | `C1DP` (`TwoFactorAuthManager`), `C1DT` (`TwoFactorXmppMethods`) |
| Пароль аккаунта | w:mex (`whatsapp-android-mex`, `whatsapp-android-www`) | 8-20 символов, буква + цифра | `PasswordRepository`, `PasswordServerApiImpl`, `CanonicalPasswordService` |
| Passkey (WebAuthn) | `/v2/passkey_auth` при входе; IQ `passkey` или w:mex для управления | платформенный passkey через Credential Manager | `PasskeyServerApiImpl`, `PasskeyCreateFlow`, `PasskeyVerifier`, `K15` |
| Доверенное устройство | w:mex | серверная запись, ключ — хешированный `ANDROID_ID` | `TrustedDevicesServerApiImpl`, `RegTrustedDeviceGraphQLHelper` |
| Мягкий логаут / login-back | w:mex | нет (флаг состояния) | `LogoutManager`, `LogoutPushManager` |
| Восстановление аккаунта | w:mex, Meta canonical user | конверт RSA/AES секрета, сгенерированного клиентом | `AccountRecoveryManager` |

Два момента, определяющие весь отчёт:

- Конечный автомат OPAQUE в `libwhatsapp.so` связан с паролем **end-to-end зашифрованного бэкапа** (обработчики `encb/*`), а не с паролем аккаунта (раздел 6).
- Пароль аккаунта в этой сборке создаётся и меняется через `XfbWaCreatePasswordMutation` / `XfbWaChangePasswordMutation` конвертом RSA/AES (`#PWD_WA:11`), и только если у приложения есть Meta canonical-user credentials (раздел 5).

### 1.1 Перепроверка 2.27.2.2 (статически, ничего не тестировалось)

Заголовок оставлен на 2.26.41.6: с consumer 2.27.2.2 (дерево apktool, persisted-id ассеты, дельты research archive) перепроверены только утверждения ниже; всё остальное не помечено и повторно не проверялось. Id классов в этом отчёте (`K49`, `C1DP`, `HOZ`, ...) относятся к 2.26.41.6 и меняются от сборки к сборке; именованные (необфусцированные) классы из таблицы выше все ещё существуют в 2.27.2.2 (found).

| Пункт | Результат 2.27.2.2 | Уровень |
|------|-----------------|------|
| Пять doc_id запросов отличаются от значений ниже (`HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse`); `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` тоже отличаются | исправлено на месте в 2.3 / 2.4. Все остальные id в 2.3 / 2.4 / 6.4 в 2.27.2.2 не изменились (сравнение с `whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json`) | found |
| Новые операции `GetAccountEmailStateQuery`, `GetAccountEmailsOptInQuery` | раздел 2.5 | found (id, форма); назначение inferred |
| Путь сборки `#PWD_WA:11` всё ещё присутствует; `#PWD_WAFFLE` несёт версию `12` | разделы 3.6, 5.3 | found |
| У `libvoprf-*.so` нет Java-вызывающего кода WhatsApp; токены ACS идут через `libohai.so`; у OPAQUE есть второй клиентский стек (Vesta) | разделы 6.3-6.5 исправлены | found; живость Vesta unknown |
| Флаги 26215, 25565, 20409, 16591, 21638, 10452 / 10453 / 10461, 28809 по-прежнему управляют теми же классами по константе; 28755 и 30530 не переразрешены | раздел 11 | found / не перепроверено |
| Protobuf-сообщения безопасности аккаунта | нет записи в proto diff 2.26.49.6 -> 2.27.2.2 (только поиск по имени) | found (отсутствие по имени) |

---

## 2. Транспорты и каталог операций

### 2.1 Четыре транспорта

| Транспорт | Используется для | Доказательство |
|-----------|----------|----------|
| HTTPS `/v2/<name>` (регистрационный стек) | верификация номера, второй фактор при входе, assertion passkey, подтверждение устройства | found: константы путей в `AbstractC45307Jps` (раздел 3.1) |
| IQ `xmlns="urn:xmpp:whatsapp:account"` | установка / проверка / получение PIN и email; email OTP аккаунта; username и т.д. | found |
| IQ `xmlns="passkey"` (smax id 125, 126, 129) | legacy passkey start / finish / clear | found, под флагами 10452 / 10453 / 10461 |
| IQ `xmlns="w:mex"` | все GraphQL-операции ниже | found |

### 2.2 Конверт w:mex и источник doc_id

Переменные отправляются как JSON. Почти каждая мутация оборачивает свои поля в один объект: хелпер `AbstractC197058a0.A17(obj, vars)` сохраняет объект под ключом `input` (found). Исключения: обе мутации пароля `Xfb*` помещают `encrypted_password` под `data` (found); `PasskeyDeleteMutation` тоже использует `input` (через `c16770ig.A00(obj, "input")`).

doc_id не являются литералами в коде. Клиент отправляет имя операции плюс имя конфигурации (`whatsapp-android-mex`, `whatsapp-android-www`, `whatsapp-android-facebook-schema`); числовой id читается из `assets/whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` (found). Каждый doc_id ниже был прочитан из этих ассетов в 2.26.41.6, а имя операции сверено с точкой вызова. Ни один не является `tested`. Повторно сравнено с ассетами 2.27.2.2: id, помеченные "2.27.2.2" в таблицах, изменились, все остальные идентичны (found).

### 2.3 Каталог операций (точки вызова присутствуют)

Переменные находятся внутри `input`, если не указано иное. "Root" — имя объекта ответа, которое читает клиент.

| Операция | doc_id | Конфигурация | Переменные | Root и читаемые поля |
|-----------|--------|--------|-----------|----------------------|
| `HasPasswordQuery` | `25379221318423478` (2.27.2.2: `25386132944400003`) | mex | нет | `xwa2_has_password`: `has_password`, `upgrade_needed` |
| `DeletePasswordMutation` | `27247058691550586` | mex | нет | `xwa2_delete_password`: `success`, `twofa_auto_disabled`; ошибка 409 означает "нужен email" |
| `GetTwofaQuery` | `27608881388708005` (2.27.2.2: `27607098285573573`) | mex | `device_id` | `xwa2_get_twofa`: `twofa_enabled`, `twofa_methods[]{method,value,state}`, `is_device_trusted`, `latitude`, `longitude` (изменено в чтении 2.27.2.2: Argo wire-type ассет для этой операции перечисляет `twofa_methods{method}` и `is_device_trusted`; `twofa_enabled` относится к `GetRegMethodsInfoQuery`, поэтому считать его не входящим в этот ответ) |
| `SetTwofaMutation` | `28092515560345874` | mex | `twofa_enabled` (bool), `device_id` | `xwa2_set_twofa`: `success`, `twofa_already_enabled`, `is_device_trusted` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` | www | нет | `wa_password_encryption_key`: `public_key` (PEM), `key_id` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` | www | `data.encrypted_password` (не под `input`) | `xfb_wa_create_password` (поля success / error не выяснены) |
| `XfbWaChangePasswordMutation` | `27534818572826036` | www | `data.encrypted_password` | `xfb_wa_change_password` |
| `AddTrustedDeviceMutation` | `24522952587403287` | mex | `device_id`, `device_name` | `xwa2_add_trusted_device.list_of_trusted_device[]` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | mex | `device_id`, `reason` (`"REREG"` в единственном вызове) | root не выяснен |
| `DeleteTrustedDeviceMutation` | `33867503889559538` | mex | `device_id` | `xwa2_delete_trusted_device` (bool) |
| `GetTrustedDevicesQuery` | `27391232653862770` (2.27.2.2: `27153479274308570`) | mex | `device_id` | `xwa2_get_trusted_devices.list_of_trusted_device[]`: `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | facebook-schema | `client_mutation_id`, `payment_type="TRUST_BINDING"`, `platform_trust_token`, null `actor_id` / `logging_id` / `product_id` | привязка доверия платежей (`RunnableC53437NtS`), не доверенное устройство входа |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | mex | нет | `xwa2_passkey_start_register.credential_create` (строка) |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | mex | `credential`, `key_attestation` | `xwa2_passkey_finish_register` (bool) |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` | mex | `credential` | `xwa2_passkey_enable` (bool) |
| `RegistrationPasskeyClear` | `25111972538494859` | mex | нет | `xwa2_passkey_clear` (bool) |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | mex | `credential`, `status` (true) | `xwa2_passkey_update_client_encryption_status` (bool) |
| `PasskeyListExistResponseQuery` | `26930537423220681` (2.27.2.2: `29302342196118997`) | mex | нет | `xwa2_passkey_exist_v2`: `result`, `uuid`, `passkeys[]{credential,create_ts_s,used_ts_s,password_manager,aaguid,usecases,is_disabled}` |
| `PasskeyDeleteMutation` | `25225683640428243` | mex | `credential_ids` (список) | `xwa2_passkey_delete.credential_ids` |
| `AccountLoginMutation` | `27298465499757127` | mex | `phone_number` (строка JID в сыром виде) | не читается |
| `AccountLogoutMutation` | `26863447609979194` | mex | `enabled_biometric` (bool), `phone_number` | не читается; таймаут клиента 5 с |
| `WWWTriggerAcountRecovery` | `24896267680055094` | mex | `nonce_encryption_key` (base64 PEM), `use_case`, `registration_trace_id`, `request_id` | nonce доставляется уведомлением (раздел 9) |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | mex | `nonce`, `use_case`, `encrypted_password`, `request_id`, `registration_trace_id` | access token |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | mex | `fbid`, `nonce_encryption_key`, `encrypted_password`, `request_id`, `registration_trace_id` | canonical user сопутствующего устройства |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | mex | `token` | проверка OTP переноса аккаунта, таймаут 60 с |
| `ValidateVerifierConfidence` | `25879669248324812` | mex | `authResponse` (base64) | пинг доверия autoconf |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationDynamicUpsellShown` | `24265038133175291` / `32273353145641323` / `25435755019399064` (изменились с 2.26.41.6, ротированы к 2.26.45.10 и не менялись в 2.27.2.2: `7568663459923361` / `28809288025418238`; `RegistrationDynamicUpsellShown` не изменилась) | mex | shown: `input="PASSKEYS"` (строка) | планирование регистрационных upsell |

### 2.4 Операции в ассетах без точки вызова в этой сборке

Искались в `java_src` и smali по имени; ссылка не найдена (found). Их переменные и ответы неизвестны.

| Операция | doc_id |
|-----------|--------|
| `SetPasswordMutation` | `33855141324134176` |
| `CheckPasswordMutation` | `26881928138061632` |
| `PasskeyExistResponseQuery` | `25188064727509430` (2.27.2.2: `29959071793682838`) |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |

Перепроверено в 2.27.2.2: ни одно из этих шести имён (как и `WaAcsGetConfig` / `WaAcsIssueCredentials`, раздел 6.4) не встречается в дереве smali, так что статус "без точки вызова" сохраняется (found; рефлексивное или управляемое Argo использование исключить нельзя).

В 2.26.41.6 вход по passkey не использует мутации request / verify; он использует `/v2/passkey_auth` (раздел 7.1). Операции passkey для платежей (`PaymentsPasskey*`) и Бразилии (`BrPasskey*`) — отдельные поверхности, здесь не рассматриваются.

### 2.5 Новое в 2.27.2.2

| Операция | doc_id | Конфигурация | Форма (Argo wire-type ассет) | Примечания |
|-----------|--------|--------|------------------------------|-------|
| `GetAccountEmailStateQuery` | `40577184611896434` | mex | root `xwa2_get_reg_methods_info` -> `email` -> `has_email`; enum `XWA2EmailVerificationState` | нет в каталоге 2.26.49.6 (found). Вызывающий — бейдж настроек email аккаунта (запрос "требует внимания", `AccountEmailBadgeManager`, класс точки вызова `X/5OF`, зависит от сборки); назначение "статус email восстановления" inferred; живой ответ unknown |
| `GetAccountEmailsOptInQuery` | `39843909978589355` | mex | root `xwa2_get_account_emails_opt_in` -> `opted_in` | тот же блок Argo; строка присутствует в `X/Cdg` (зависит от сборки); переменные и триггер не прослежены |

Связь с email восстановления PIN (раздел 4) не установлена: это чтения w:mex, email PIN использует IQ `<2fa>`.

---

## 3. Верификация номера телефона в существующий аккаунт

### 3.1 Регистрационный стек и эндпоинты

`K49` (`RegistrationHttpManager`) строит запросы и парсит результаты. Существуют два HTTP-стека: Kotlin-мост (`KotlinRegistrationBridge`, `RetryingHttpClient`) и нативный клиент `wamsys`, достижимый через `AbstractC45509Jtc` и `JniBridge.jvidispatch*`. Селектор `K49.A0b` возвращает true, если установлена конфигурация 24762 или флаг **24763** (found); теги логов заканчиваются на `/kotlin` или `/wamsys`.

Пути обфусцированы XOR 0x12 в `AbstractC45307Jps` и декодируются в (found):

| Путь | Kotlin-функция | Отправляемые поля (кроме полей устройства / e2e) |
|------|-----------------|------------------------------------------|
| `/v2/exist` | `performSameDeviceCheck` / `checkIfExists` | `lg`, `cc`, `in`, `foa_backup_token`, `client_capabilities`, `advertising_id`, `context`, `id`, `backup_token` |
| `/v2/challenge` | `challengeRequest` | login-challenge; ответ `login`, `challenge`, `retry_after` |
| `/v2/code` | `generateAuthCode` | `token`, `method`, `context`, `advertising_id`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message` |
| `/v2/register` | `registerPhoneNumber` | `code`, `auth_response` (байты), `method`, `context`, `advertising_id`, плюс записи карты, такие как `security_code`, `reset`, `wipe_token`, `cred_token` |
| `/v2/security` | `verifySecurityCode` | `code`, `reset`, `wipe_token` (legacy путь, флаг 26215 отключён) |
| `/v2/passkey_auth` | `passkeyAuth` | `lg`, `context`, `credential` (результат assertion) |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation`, `fetchAccountDefenceDeviceConfirmation` | `token` |
| `/v2/wfs` | `wfsAuth` | Meta SSO ("WFS") авторизация, ответ `login`, `wa_ac_machine_id`, `lid` |
| `/v2/consent`, `/v2/client_log`, `/v2/pre_pn_client_log`, `/v2/autoconf`, `/v2/autoconf_verifier`, `/v2/invite_preview`, `/v2/reg_onboard_abprop` | consent, логи воронки, тихая верификация, AB-свойства | не специфичны для безопасности |

### 3.2 Шаги

| № | Шаг | Доказательство |
|---|------|------|
| 1 | `/v2/exist` возвращает состояние аккаунта: какие методы OTP доступны, время ожидания, `second_factor_methods`, `is_device_trusted`, `passkey_auth_challenge`, `password_eligible`, состояние wipe | found (3.3) |
| 2 | Если присутствует `passkey_auth_challenge` и он не просрочен, предлагается вход по passkey (раздел 7.1) | found |
| 3 | Пользователь выбирает метод; `/v2/code` с `method` | found |
| 4 | Пользователь вводит OTP; `/v2/register` с `code` и `method` | found |
| 5 | `status=ok` завершает регистрацию (из результата читаются `login`, `lid`, `ent_access_token`, `ent_canonical_fbid`). `status=fail` с причиной (3.5) | found |
| 6 | Причина `security_code` означает, что у аккаунта есть второй фактор: `VerifyTwoFactorAuth` собирает PIN, пароль или email OTP и снова вызывает `/v2/register` (3.6) | имя причины найдено; навигация выведена |
| 7 | После успеха: `RegisterName`, регистрация доверенного устройства (раздел 8), upsell passkey (раздел 7.2) | found |

"Существующий аккаунт" — не отдельный API: сервер отвечает на `/v2/exist` и `/v2/register` для номера, у которого уже есть аккаунт, той же словарной базой статусов / причин. Поля `possible_migration`, `need_chat_restore_pn_verify`, `acc_tr_eligible` (перенос аккаунта) и `wa_old_eligible` (верификация через старый телефон) показывают, что сервер направляет потоки для существующего аккаунта через те же два вызова (поля found, смысл выведен из имён).

### 3.3 Поля ответа `/v2/exist`, читаемые клиентом

| Поле | Тип | Назначение |
|-------|------|-----|
| `status` (`ok`/`fail`), `reason` | строка | результат |
| `login`, `lid` | строка | идентификаторы аккаунта, возвращаемые клиенту (потребитель не отслежен) |
| `is_device_trusted` | bool | сохраняется как `pref_is_device_trusted`; скрывает чекбокс доверенного устройства |
| `second_factor_methods` | массив строк | сохраняется как `pref_second_factor_methods`; значения — wire-строки `EnumC43759JAu` |
| `passkey_auth_challenge`, `passkey_credential` | строка | challenge сохраняется как `reg_passkey_auth_challenge` с таймстампом; credential id — подсказка |
| `password_eligible` | int | право на upsell пароля |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `retry_after` | строка | задержки по каждому каналу |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` | int | ожидаемая длина кода |
| `email_otp_eligible`, `wa_old_eligible`, `silent_auth_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible` | int | право на метод |
| `email`, `wa_old_device_name` | строка | маскированный email / метка старого устройства (маскирование не проверено) |
| `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `server_time` | смешанный | поток "забыли PIN" (3.7) |
| `fallback_methods`, `recommended_method`, `num_visible_dbs_methods` | массив / int | порядок в UI |
| `ent_access_token`, `ent_canonical_fbid` (в `/v2/register`) | строка | Meta canonical-user credentials |
| `violation_type`, `violated_policy`, `appeal_token`, `in_app_ban_appeal`, `version_upgrade`, `custom_block_screen` | смешанный | экраны блокировки / апгрейда (см. отчёт по банам) |

### 3.4 Методы OTP

Лист запроса кода, управляемый сервером (`RequestServerDrivenOtpCodeBottomSheetFragment`, `C46760Kbq`), предлагает следующие строки `method` (found): `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`. `silent_auth` и "перенос аккаунта" имеют собственные поля права доступа.

### 3.5 Причины отказа `/v2/register` (парсер в `KotlinRegistrationBridge`)

| `reason` | Значение (found: имя; значение выведено) |
|----------|-----------------------------------------|
| `incorrect` | неверный код или неверный PIN |
| `security_code` | требуется второй фактор |
| `second_code`, `device_confirm_or_second_code` | требуется второй фактор или подтверждение устройства |
| `too_many_guesses`, `guessed_too_fast` | лимит скорости попыток; возвращается `guess_wait` |
| `stale`, `mismatch`, `missing`, `format_wrong` | код просрочен / не совпадает / отсутствует / неверного формата |
| `sms_required` | обязательна верификация через SMS |
| `blocked`, `not_allowed`, `limited_release` | забанен, не разрешено, ограничение раскатки |
| `temporarily_unavailable` | временно |
| `challenge` | требуется раунд challenge (`/v2/challenge`) |
| `reset_too_soon` | сброс "забыли PIN" запрошен слишком рано |
| `consent`, `consent_parent_linking_already_registered` | экраны согласия |

### 3.6 Методы второго фактора

`EnumC43759JAu` (found): `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`. При флаге **28755** экран управляется `second_factor_methods` ("динамический 2FA", строка контекста `twofac_dynamic`), а "подтвердить другим способом" открывает `Dynamic2faMethodSelectionBottomSheet`.

`K49.A0o` (`verifySecurityCode`):

| Условие | Провод |
|-----------|------|
| флаг 26215 отключён | legacy: `/v2/security` с `code` (и `reset`, `wipe_token` при сбросе) |
| флаг 26215 включён, метод не `password` | `/v2/register` с `security_code` = секрет в открытом виде в карте запроса, `method` |
| флаг 26215 включён, метод `password` | пароль сначала шифруется `HOZ.A08` в `#PWD_WA:11:<epoch>:<blob>` (раздел 5.3; 2.27.2.2: тот же путь сборки, классы переименованы в `X/H33` / `X/HE6` / `X/Ogr`, шлюз 26215 = `0x6667` проверяется в регистрационном репозитории `X/O52`); блоб отправляется на позиции `code` в `/v2/register`; при ошибке шифрования QPL сообщает `PASSWORD_ENCRYPT_FAILED` |

Ключ для конверта берётся из `WaPasswordEncryptionKeyQuery` через `CanonicalPasswordService.A04(..., true)` (вызывается из `C47204KjV`, found). Какое именно поле запроса несёт блоб на проводе, было прочитано из порядка аргументов конструктора, а не из захваченного запроса (inferred).

### 3.7 Забытый PIN, wipe и сброс по email

`/v2/exist` или `/v2/register` могут вернуть `reset_method`, `wipe_type` (`offline` или `full`), `wipe_wait` (секунды), `wipe_token`, `wipe_expiry_time`, `server_time` (found). `VerifyTwoFactorAuth.A03` отображает их на четыре состояния (found): 0 не разрешено, 1 в режиме ожидания ("0_7 дней, offline_info"), 2 `offline` ("7_30"), 3 `full` ("более 30"). Вызов сброса отправляет `reset=<mode>` и `wipe_token`; `wipe_full` и `wipe_offline` — методы второго фактора (3.6). Что сервер удаляет при wipe `offline` в сравнении с `full` — неизвестно.

---

## 4. Двухэтапная верификация (PIN) и email восстановления

### 4.1 Состояние клиента

`C1DP` (`TwoFactorAuthManager`) хранит PIN локально (found): pref `two_factor_auth_code`, опционально зашифрован (`two_factor_auth_using_encryption`, расшифровывается `C1DP.A01` через хелпер keystore). Используется для периодического запроса "подтвердите ваш PIN": интервалы напоминания 6 ч, 12 ч, 1 д, 1 д, 3 д, 7 д (`C1DP.A0I`, prefs `two_factor_auth_nag_time`, `two_factor_auth_nag_interval`). Другие prefs: `two_factor_auth_email_set`, `two_factor_auth_dynamic_validated`, `two_factor_auth_last_code_correctness`, `pref_2fa_{sms,voice,flash,email_otp}_wait_time`.

### 4.2 IQ-станзы (`xmlns="urn:xmpp:whatsapp:account"`, таймаут 32 с)

| Действие | Станза | Читаемый ответ | Класс |
|--------|--------|---------------|-------|
| Получить статус (smax 114) | `type=get` `<2fa/>` | `<2fa>`: наличие дочернего `code` означает, что PIN установлен; наличие дочернего `email` устанавливает `two_factor_auth_email_set` | `C1DT.A00`, `C28896Cgx` |
| Установить PIN / email | `type=set` `<2fa><code>PIN</code><email>addr</email></2fa>` (каждый потомок опционален) | успех записывает prefs; код ошибки + текст слушателям | `C1DP.A07`, `C28899Ch0` |
| Проверить PIN | `type=get` `<2fa><code>PIN</code></2fa>` | `<2fa>`, содержащий `code`, означает верно | путь `VerifyTwoFactorAuthCodeDialogFragment`, `HandlerC25225AtN` |

PIN состоит из 6 цифр (`SetCodeFragment`, проверка длины `== 6`). Установка — тип 1, подтверждение — тип 2. `Fetch2FAEmailStatusJob` перечитывает статус (32 с), чтобы узнать, подтверждён ли email. Возвращает ли сервер больше, чем дочерние `code` / `email`, неизвестно.

### 4.3 Email OTP аккаунта (отдельно от `<2fa><email>`)

`C31107Dfz` строит, `KRB` парсит (префикс лога `EmailVerificationXmppMethods`):

| Шаг | Станза | Ответ |
|------|--------|---------|
| запрос OTP | `type=set` `<verify_email><lg/><lc/></verify_email>` (язык / локаль, 2-3 символа) | `verify_email.wait_time` |
| проверка OTP | `type=get` `<verify_email><code>NNNNNN</code></verify_email>` (6 символов) | `verify_email.code_match` (`true`/`false`), `wait_time` |

Сам адрес email в этих станзах не содержится (установлен раньше, путь не отслежен). Используется `VerifyEmailActivity` и вторым фактором `email_otp`.

### 4.4 PIN против пароля против GetTwofa

`GetTwofaQuery` возвращает `twofa_methods[]{method,value,state}`. `PasswordUpsellEligibility` проверяет наличие строк `password` и `pin` в этом списке (found). `SetTwofaMutation` вызывается только после создания пароля, best effort, с хешированным device id (раздел 5.2); `twofa_auto_enabled` / `twofa_auto_disabled` — результирующие флаги. Сам PIN никогда не отправляется через w:mex.

---

## 5. Пароль аккаунта

### 5.1 Сущности

| Сущность | Роль |
|--------|------|
| `PasswordRepository` | оркестрация: `setPassword`, `getTwofa`, device id (`computeDeviceId`) |
| `PasswordServerApiImpl` | `HasPasswordQuery`, `DeletePasswordMutation`, `GetTwofaQuery`, `SetTwofaMutation` |
| `CanonicalPasswordService` | получение ключа, `A03` создание, `A02` изменение (мутации `Xfb*`, схема `whatsapp-android-www`) |
| `HOZ` | шифрование конверта (`A08` → `#PWD_WA:11`) |
| `PasswordCredentialManager` | сохраняет credential в Android Credential Manager (`saveCredential`, пропускается без номера E.164) |
| UI | `CreatePasswordActivity`, `ReplacePinWithPasswordActivity`, `PasswordUpgradeFragment`, `SettingsPassword`, `TrustThisDeviceActivity` |

### 5.2 Установка / изменение / удаление

`PasswordRepository.setPassword` сначала требует canonical credentials; без них завершается ошибкой "No canonical credentials available to set password" (found). Таким образом пароль привязан к Meta canonical user, а не только к номеру WhatsApp.

```
setPassword(pw, isChange, enableTwofa)
  isChange  -> CanonicalPasswordService.A02  XfbWaChangePasswordMutation
  !isChange -> CanonicalPasswordService.A03  XfbWaCreatePasswordMutation
               then, if enableTwofa: GetTwofa/SetTwofa best effort (device_id = base64(SHA-256(ANDROID_ID)))
each: A04 = key fetch (WaPasswordEncryptionKeyQuery) + HOZ.A08 -> data.encrypted_password
```

`device_id` — это `K2M.A01(android_id)` = Base64 (флаг 2, без переноса строк) от SHA-256 от `Settings.Secure.ANDROID_ID` (found). Удаление не отправляет переменных; HTTP-подобный код 409 отображается в результат "блокировано, нужен email" (found). Локальные правила в `CreatePasswordActivity`: длина от 8 до 20, хотя бы одна буква и одна цифра, подтверждение должно совпадать (found).

### 5.3 Конверт `#PWD_WA:11` (`HOZ.A02` / `A08`)

```
epoch   = current time in seconds
aesKey  = random 32 B (AES-256)         iv = random 12 B
ct||tag = AES-GCM(aesKey, iv, utf8(secret))    // no AAD on this path
wrapped = RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)
blob    = 0x01 | key_id(1 B) | iv(12) | len(wrapped) as uint16 LE | wrapped | tag(16) | ct
out     = "#PWD_WA:11:" + epoch + ":" + base64(blob, URL_SAFE | NO_WRAP | NO_PADDING)
```

`key_id` должен быть от 1 до 255 (`CanonicalPasswordService.A01`). RSA-ключ парсится из PEM как X.509 SPKI; путь PKCS1 не проверяет размер модуля (проверка ≥ 4096 бит существует только в `HOZ.A06`, другой вариант OAEP). Один и тот же конверт используется в трёх местах (found): второй фактор регистрации (3.6), создание / изменение canonical (5.2), и восстановление (`exchangeNonce`, раздел 9, обёрнутое в JSON `{version:1,timestamp,password}`).

Другие варианты в `HOZ` (не `#PWD_WA:11`): `A03` и `A06` используют RSA-OAEP-SHA-256 с нулевым IV и AAD (путь Waffle SSO записывает `#PWD_WAFFLE` в `C40069Hd8` / `C40090HdT`). (2.27.2.2: строка Waffle — `#PWD_WAFFLE` с версией `12` (`#PWD_WAFFLE:12:<ts>:...`, в `X/A4l` и `X/ZcH`), а `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` находится в `X/H33`; found как строки, семантика не декомпилировалась, "пароль-блоб, привязанный к WAFFLE" — inferred.)

---

## 6. OPAQUE, VOPRF и нативная криптография

### 6.1 Что присутствует

| Элемент | Где | Уровень |
|------|-------|------|
| `WESOpaqueClientRegistrationStartResult` (.rodata `0xaebae`), `...LoginStartResult` (`0xaebd5`), `...RegistrationFinishResult` (`0xaeda9`), `...LoginFinishResult` (`0xaedd1`), `...RegistrationState` (`0x115042`), `...LoginState` (`0x115072`) | строки `libwhatsapp.so` | found |
| `OPAQUE_PBKDF2_SALT` (`0x17e129`), `VOPRF06-HashToGroup-` (`0x19465a`), `VOPRF06-Finalize-` (`0x19466f`) | строки `libwhatsapp.so` | found |
| `org/whispersystems/curve25519/NativeVOPRFExtension` | та же библиотека; Java-класс имеет `nativeBlind`, `nativeUnBlind`, `nativePcdBlind` | found |
| `libvoprf-ed25519.so`, `libvoprf-ristretto.so` | отдельные библиотеки, экспортируют только `JNI_OnLoad`; Java-обёртки `com.facebook.privacy.acs.VoprfEd25519` / `VoprfRistretto` | found |
| (2.27.2.2) всё перечисленное подтверждено повторно: `strings` на `libwhatsapp.so` 2.27.2.2 (байты отличаются от 2.26.41.6) показывает шесть типов `WESOpaque*`, оба тега `VOPRF06-*` и `OPAQUE_PBKDF2_SALT`; `librust.so` тоже содержит строки opaque; `libvoprf-*.so` побайтово идентичны 2.26.49.6 кроме заметки build-id (17280 / 16632 Б) и не содержат строк `VOPRF06` / `WESOpaque`. Существует второй клиентский стек OPAQUE: `com/facebook/vesta/VestaClient` -> `libvesta_client_jni.so` -> вендорный `opaque-ke` в `librust.so` | found; какой стек обслуживает живой вход по паролю — unknown |

### 6.2 Функции, ссылающиеся на эти строки (arm64, vaddr)

Адреса и имена функций ниже взяты из `libwhatsapp.so` 2.26.41.6; эта библиотека изменилась в 2.27.2.2, и функции не были найдены заново (не перепроверено). Перекрёстная проверка декомпила 2.26.49.6 помещает клиент OPAQUE внутрь `libwhatsapp.so` с собственными VOPRF-06 hash-to-group / finalize и KSF PBKDF2-HMAC-SHA512 с литералом `OPAQUE_PBKDF2_SALT` (found); раскладка KE1/KE2/KE3, id ciphersuite и вариант AKE остаются unknown (для 2.27.2.2 не декомпилировались заново).

| Функция | Размер | Содержание | Уровень |
|----------|------|---------|------|
| `fcn.0075a1c0` | 644 Б | ссылается на `VOPRF06-HashToGroup-`; инициализация mbedTLS SHA-512 / update ×6 / finish, затем второй проход SHA-512 | found |
| `fcn.0075b550` | 712 Б | ссылается на `VOPRF06-Finalize-` и `OPAQUE_PBKDF2_SALT`; SHA-512 над транскриптом finalize, затем `mbedtls_pkcs5_pbkdf2_hmac` | found |
| `fcn.0075a618`, `fcn.0075ad40` | - | обе вызывают `fcn.0075b550`, затем `mbedtls_hkdf_extract` + три `mbedtls_hkdf_expand` (тип md `0xb`) | found |
| `fcn.0075a0d4` | - | вызывает `fcn.0075a1c0` | found |

Вызов PBKDF2 в `fcn.0075b550` (дизассемблирование): длина пароля `0x40` (64 Б, выход OPRF), длина соли `0x12` = 18 = длина метки `OPAQUE_PBKDF2_SALT`, и буфер инициализируется этой меткой, длина выхода `0x40`, количество итераций передаётся вызывающей стороной (не константа в этой функции), тип md `0xb`. Тип md `0xb` равен SHA-512 в нумерации mbedTLS 3.6 (inferred из значения enum и 64-байтовых длин). Таким образом выход OPRF подаётся в PBKDF2-HMAC-SHA-512 с ASCII-меткой в качестве соли (found для формы вызова, inferred для хеша).

Роли функций (blind, finalize, registration-finish, login-finish) выведены из формы вызова. Группа / набор шифров (кривая, id, добавляемый после префиксов `VOPRF06-`), раскладка байт KE1 / KE2 / KE3, содержимое envelope и вариант AKE **неизвестны**; нативный код был прочитан как дизассемблирование указанных функций, а не декомпилирован.

### 6.3 Кто его вызывает: зашифрованный бэкап, а не пароль аккаунта

Java-точка входа в конечный автомат — протокол зашифрованного бэкапа (префикс лога `encb/`):

| Класс | Роль (found) |
|-------|--------------|
| `EncBackupViewModel` | создаёт `C61447Rhg` (обработчик входа) со строкой пароля бэкапа пользователя |
| `AbstractC62498S8e` | отправляет IQ `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `finishLoginOnSuccess`, `sendDeleteAccountIq` (`EncryptedBackupProtocolHelper`) |
| `C62510S8q` (smali `X/S8q`) | обработчик ответа; `jvidispatchOOO(0xb, password, ...)` возвращает состояние входа (`Rtz`), `jvidispatchOO(0x20, state)` — следующее сообщение |
| `C62511S8r` | ответ begin-login: проверяет `l2` с `l2_sig` и `ed_pub` (Ed25519), читает `count`, `backoff`, `max_attempts`, затем `jvidispatchOIOOO(1, 100000L, state, ...)` |
| `RunnableC29321Co8` | finish-login: `jvidispatchOIOO(1, 100000L, state, ...)`, читает поля модели, расшифровывает ключ бэкапа AES-GCM, строит proto `C25803BBm` (`backupKeyData_`, `r3_`, `opaqueChallenge_`, `transcript_`) |

`100000` передаётся в нативные finish-вызовы как при регистрации, так и при входе (found). Это вероятное количество итераций PBKDF2 (inferred: нативная функция принимает его как параметр). Что эти индексы `jvidispatch` попадают в код `WESOpaque*`, выведено из аргументов (строка пароля на входе, объекты состояния между вызовами, поля `l2` / `r3`) и из отсутствия какого-либо другого потребителя; никакое Java-имя не называет OPAQUE. Код пароля аккаунта (раздел 5) никогда к ним не обращается.

### 6.4 Другой VOPRF: токены Meta ACS

У `NativeVOPRFExtension` и `libvoprf-ed25519.so` есть Java-потребители `C1N9` (`ACSTokenProviderImpl`, префикс лога `ACSToken/`) и `KYL` (изменено в 2.26.49.6 / 2.27.2.2: у `libvoprf-ed25519.so` / `libvoprf-ristretto.so` нет вызывающего кода WhatsApp; единственные классы, загружающие их, — их собственные обёртки `com.facebook.privacy.acs.Voprf*`, на которые ничто не ссылается. Код `ACSToken/` теперь находится в `X/Z7B`, `X/ZlY`, `X/ZmM` и использует `com.whatsapp.infra.acs.VoprfEd25519`, который загружает `libohai`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`, без строк `VOPRF06`) выполняет blind / unblind ACS. Рефлексивное использование библиотек voprf не исключено; found): коэффициент слепления, подписанный blinded-токен, доказательство DLEQ, unblind, общий секрет (найдены строки `blinding_factor_string`, `shared_secret_string`, `ACSToken/processSignedBlindedToken`). Соответствующие операции в ассетах — `WaAcsGetConfig` (`27388182297440754`) и `WaAcsIssueCredentials` (`26645395115100537`); ни одно из имён не встречается в коде, поэтому транспорт запроса токена не отслежен. Это анонимный токен доказательства, а не вход по паролю.

#### 6.4a Нативная алгебра `libvoprf-ed25519.so`: аддитивное слепление VOPRF над Ed25519 (нативный декомпил: 2.26.36.1, found)

(2.27.2.2: библиотека побайтово идентична сборке 2.26.49.6 кроме 20-байтовой заметки build-id, поэтому всё ниже переносится по байтовой идентичности; found. Адреса `FUN_` взяты из прогона Ghidra 2.26.36.1; дамп 2.26.49.6 называет точки входа JNI `FUN_00102004` (blind), `FUN_00102184` (unblind), `FUN_00102388` (computeSharedSecret), `FUN_001024e8` (unblindBatched), `FUN_00102714` (verify).)

§6.4 выше называет библиотеку только по строкам экспорта JNI и Java-обёртке. Декомпиляция Ghidra ARM64 `.so` (связанного через JNI-мост `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, экспорты `initVoprfBuffer`, `blind`/`cleanUpBlind`, `unblind`/`cleanUpUnblind`, `unblindBatched`, `computeSharedSecret`/`cleanUpComputeSharedSecret`, `verifyEd25519`) показывает группу и арифметику, которую он реально выполняет:

| Примитив | Функция(и) | Уровень |
|-----------|-------------|------|
| Группа: Ed25519, вариант noclamp | `crypto_scalarmult_ed25519_noclamp`, `crypto_scalarmult_ed25519_base_noclamp`, `crypto_core_ed25519_{add,sub,is_valid_point,scalar_random,scalar_reduce,from_uniform}` | found |
| Хеш | `crypto_hash_sha512` | found |
| Отображение в кривую | Elligator2, через `crypto_core_ed25519_from_uniform` на 64-байтовом дайджесте SHA-512 | found |

`blind(msg)` — `FUN_00106dc8` (found, декомпилировано):
1. `r = crypto_core_ed25519_scalar_random()` — 32-байтовый слепящий скаляр (выходной аргумент).
2. `B = crypto_scalarmult_ed25519_base_noclamp(r)` = `r·G`.
3. `h = crypto_hash_sha512(msg)` (64 Б).
4. `H = crypto_core_ed25519_from_uniform(h)` — отображение Elligator2 `h` в точку Ed25519.
5. `blinded = crypto_core_ed25519_add(H, B)` → **`blinded = HashToPoint(SHA512(msg)) + r·G`**.

Это **аддитивное** слепление (`H + r·G`), а не мультипликативное `r·HashToPoint(msg)`, которое используют наборы шифров VOPRF в стиле RFC 9497. 32-байтовые проверки длины защищают скаляр/точку; строки ошибок `"Blinded message doesn't represent a point on Ed25519 curve"` и `"Failed to add hashedMessagePoint to blindingFactor"` подтверждают шаг сложения точек.

`computeSharedSecret(...)` — `FUN_0010689c` (found, частично): принимает вычисленный ответ сервера плюс сохранённый слепящий скаляр/ключевой материал, выделяет выходной буфер 0x40 (64 байта) и выводит общий секрет через SHA-512 после удаления слепящего члена `r·G`. 64-байтовый общий секрет на базе SHA-512 найден; точная алгебра unblind и любая метка KDF/domain-separation на шаге finalize не были полностью извлечены из декомпила (unknown). (Исправлено повторным выводом 2.26.49.6, без изменений в 2.27.2.2: `computeSharedSecret` = `SHA-512(message || unblindedSignature)`, записывается в предоставленный вызывающим 64-байтовый буфер, а не в malloc; unblind — это `Z - bf*Y`; challenge DLEQ для одиночного доказательства — `SHA-512(G||Y||M||Z||t2||t3)` без меток; контекст пакетного DLEQ — `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached`; found.)

Это уточняет только описание ACS из §6.4, не вопрос о пароле аккаунта в OPAQUE: парная библиотека `libvoprf-ristretto.so` не декомпилировалась в 2.26.36.1, поэтому было неизвестно, выполняет ли она ту же аддитивную конструкцию над Ed25519 или другую (например, стандартную мультипликативную) схему (изменено в 2.26.49.6, побайтово идентична в 2.27.2.2: `blind = ristretto255_from_hash(SHA-512(msg)) + r*B`, тоже аддитивная, с контекстом `"OPRFV1-" 0x01 "-ristretto255-SHA512"`; found); какую библиотеку VOPRF реально вызывает конечный автомат OPAQUE из §6.1-§6.3 — этот путь Ed25519 ACS против пути libsignal VOPRF06, подразумеваемого тегами строк `VOPRF06-*` в §6.2, — остаётся нерешённым, как уже указано в §6.5 и §16. Ничего здесь не взято из перехвата трафика или Frida; это статическая декомпиляция только поставляемого `.so`.

### 6.5 Что это значит для "входа по паролю"

| Утверждение | Статус в 2.26.41.6 (перепроверка 2.27.2.2 отмечена inline) |
|-------|---------------------|
| Вход по паролю аккаунта использует OPAQUE | не подтверждено кодом: пароль отправляется как конверт RSA/AES (`#PWD_WA:11`), ни одно сообщение OPAQUE не строится на прочитанных путях; у `SetPasswordMutation` и `CheckPasswordMutation` нет точки вызова |
| Существует нативный клиент OPAQUE | found (всё ещё присутствует в 2.27.2.2; плюс стек Vesta / `opaque-ke`, раздел 6.1) |
| Он служит паролю зашифрованного бэкапа | found (Java-вызывающий код), привязка к нативным символам выведена. 2.27.2.2: обработчики `encb/` (`EncBackupViewModel`, `sendBeginRegIq`) и вызывающие `jvidispatchOOO` всё ещё существуют (id классов ротированы: например `X/Hrs`, `X/IZ2`, `X/Zez`); привязка не изменилась по форме аргументов |
| Сервер хранит verifier вместо пароля для пароля аккаунта | unknown |

Java-строки, похожие на доказательство OPAQUE, но не относящиеся к нему (found): `opaqueChallenge_` (proto bootstrap бэкапа выше), `opaquePayload_` (`C61318RfY`, фрейм tethered-миграции), `OpaqueConfig` / `prefersOpaqueConfig` (конфигурация bitmap в `EnumC167127Ba`), `OpaqueKey(` (`C44715Jfl`, строковая обёртка), `KE1` (`X.KE1` — класс Android Compose), `opaque_client_data` (столбец истории синхронизации).

---

## 7. Passkey (WebAuthn)

### 7.1 Вход во время регистрации

| Шаг | Доказательство |
|------|----------|
| `/v2/exist` возвращает `passkey_auth_challenge`; `K15.A03` принимает его, пока он моложе `SignalCredentialStateController.MAX_RETRY_TIME` | found |
| `PasskeyVerifier.onPasskeyChallengeReceived` выполняет discoverable-credential assertion через `androidx.credentials` (`PasskeyLowLevelAndroidApiImpl.loginWithPasskey`); этап хранится в pref `passkey_login_stage` | found |
| `K49.A0l` отправляет результат как `credential` в `/v2/passkey_auth` | found |
| Ответ: `status` (`ok`/`fail`), `reason` (`temporarily_unavailable`, `disabled`), `credential_create` (строка), `login`, `cred_token` | found |
| `cred_token` хранится по номеру телефона в `passkey_disabled_cred_token_map` и отправляется обратно как `cred_token` в последующих запросах, когда включён флаг **25565** | found; назначение (доказать, что passkey был отключён) выведено |

Клиентские исходы логируются как `passkey_client_login_{cancelled,nopasskey,ineligible,error,success}`. `prepareGetCredential` используется только на Android 14+ (SDK 34) и при флаге **21638** (found).

### 7.2 Создание и управление

Upsell после шага 2FA: `VerifyTwoFactorAuth.onCheckPasskeyUpsellAfter2FA` использует `PasskeyCreateEducationScreen` или bottom sheet; флаг **20409** переключает между контрольным потоком и путём быстрого продвижения (QP), флаг **16591** добавляет проверку права доступа (found).

| Операция | Шлюз MEX | Резерв IQ (`xmlns="passkey"`) |
|-----------|----------|---------------------------------|
| start register | флаг **10453** | smax 125, `type=get` |
| finish register | флаг **10452** | smax 126, `type=set` |
| clear | флаг **10461** | smax 129, `type=set` |
| list / exists, delete, enable, update encryption status | всегда MEX | нет |

`credential_create` из start-register кешируется в `passkey_create_challenge`. Finish register отправляет `credential` и `key_attestation`; payload attestation строится только если включён флаг **28809** (base64 от key attestation, `getKeyAttestationPayload`). Флаг **8877** оборачивает start / finish в хелпер retry / timeout (`C29707Cw7`, роль выведена). `PasskeyRandomizedDailyCronJob` и `PasskeyExistsCache` обновляют список exists; ответ exists хранит `uuid` в `reg_passkey_exists_uuid`.

### 7.3 PRF и шифрование на стороне клиента

`PasskeyPrfSecrets` использует статический вход PRF `WhatsAppPasskeyStaticPrfInputV1` и хранит корневой ключ, выведенный из PRF, в `prf_derived_root_key.key` (метка encapsulation-ключа `prf_derived_root_key_file_encapsulation_key`). `RegistrationPasskeyUpdateClientEncryptionStatusMutation` сообщает серверу, что passkey используется для шифрования на стороне клиента. Потребитель — поток зашифрованного бэкапа (`VerifyPasskeyFragment`, выведено из расположения класса).

---

## 8. Доверенные устройства

| Элемент | Значение |
|------|-------|
| `device_id` | `Base64(SHA-256(ANDROID_ID))` (без переноса строк), `K2M.A01` |
| `device_name` | `<MANUFACTURER>-<MODEL>` (`HO4.A00`) |
| Чекбокс | показывается на `VerifyPhoneNumber` и `VerifyTwoFactorAuth`, когда включён флаг **30530** и `pref_is_device_trusted` ложно; prefs `pref_trusted_device_checkbox_shown` / `_checked` |
| Завершение регистрации (`RegisterName`) | согласились: `AddTrustedDeviceMutation`; не согласились: `UntrustTrustedDeviceMutation` с `reason="REREG"` (`C29652Cu9`, found) |
| Настройки | `TrustedDevicesRepository` перечисляет (`GetTrustedDevicesQuery`) и удаляет (`DeleteTrustedDeviceMutation`); `TrustThisDeviceActivity` |
| Эффект | `is_device_trusted` возвращается `/v2/exist`, `/v2/register`, `GetTwofa` и `SetTwofa`; клиент использует его, чтобы пропустить чекбокс. Что доверенное устройство пропускает запрос PIN / пароля — выведено; никакой клиентский код не пропускает второй фактор |

Записи `list_of_trusted_device[]` несут `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` (местоположение последнего использования предоставляется сервером; как оно выводится — неизвестно).

---

## 9. Восстановление аккаунта (Meta canonical user)

`AccountRecoveryManager` не восстанавливает чаты WhatsApp или аккаунт по номеру телефона. Он пересоздаёт Meta canonical-user credentials FB-связанного аккаунта (found).

| Шаг | Детали |
|------|--------|
| Триггер | `maybeRecoverAccount`: нет canonical user, либо credentials недействительны; отложенный вариант под флагом **16017** |
| Клиентский ключ | генерирует пару ключей, отправляет публичный ключ (PEM, base64) как `nonce_encryption_key` в `WWWTriggerAcountRecovery` с `use_case`, `registration_trace_id`, `request_id` |
| Nonce | приходит уведомлением; таймаут выдаёт "Account Recovery Failed due to Nonce notification timeout" |
| Обмен | `WWWExchangeNonceForAccessToken` с `nonce`, `use_case`, `request_id`, `registration_trace_id`, `encrypted_password` = конверт `#PWD_WA:11` случайного клиентского секрета внутри JSON `{version:1,timestamp,password}` |
| Сопутствующее устройство | `WWWGetNonceForCompanionDevice`, `WWWTradeNonceForAccessTokens` делают то же для связанных устройств (`CompanionCanonicalUserNonceManager`, `CompanionCanonicalUserAccessTokenJob`) |
| Связанное | `WWWValidateCanonicalUser`, `WWWCanonicalUserValid`, `WWWAppGenerateCanonicalNonce` (точки вызова есть; поля не читаются) |

Написание `Acount` — собственная орфография WhatsApp. Алгоритм ключа шифрования nonce (пара берётся из `N6T.A02`) не выяснен.

---

## 10. Вход и выход

`LogoutManager` реализует мягкий логаут (мультиаккаунт) и путь login-back (found).

| Действие | Провод | Примечания |
|--------|------|-------|
| Logout | `AccountLogoutMutation` `{phone_number, enabled_biometric}` | `enabled_biometric` — из настройки биометрии; таймаут 5 с, затем логаут продолжается локально ("timed out, proceeding with logout") |
| Push | `LogoutPushManager` отключает / повторно включает GCM push (`"re-enable"` при откате) | found |
| Локально | `markCurrentAccountLoggedOut`, `removeLoggedOutAccountWithCleanup`, `deleteGmsBackupState`, опциональный UI удаления чатов (`DeleteChatsOnLogoutDialog`, `LoggedOutChatsFragmentDialog`) | found |
| Login back | `AccountLoginMutation` `{phone_number}`, затем `loginBack` → `actionReconnect`; ожидание подключения до 7 с | `PrimaryLoginBackActivity` |

Это флаг состояния на стороне сервера в мультиаккаунтной настройке, а не вход по номеру телефона из раздела 3 и не удаление связанного устройства. Флаг **28385** читается в `LogoutManager` (роль не выяснена).

---

## 11. Feature flags

ID выделены полужирным. Типы: B = boolean AB-свойство, C = config. Имена отсутствуют в клиенте; роль — то, что код делает с флагом.

Перепроверка 2.27.2.2 (found, по hex-константе в smali): 26215 (`0x6667`, `X/O52`), 25565 (`0x63dd`, `X/O52` и `PasskeyUseCase`), 20409 (`0x4fb9`) и 16591 (`0x40cf`) в `VerifyTwoFactorAuth`, 21638 (`0x5486`) в `PasskeyAndroidApi`, 10452 / 10453 / 10461 (`0x28d4` / `0x28d5` / `0x28dd`) и 28809 (`0x7089`) в `PasskeyServerApiImpl`. Не переразрешены: 28755 (`0x7053` больше нет в `VerifyTwoFactorAuth`; строка `twofac_dynamic` и bottom sheet динамической 2FA всё ещё существуют), 30530 (`0x7742` встречается в `X/NL3`, класс шлюза не подтверждён), 24762 / 24763, 5156, 5711, 8877, 31281, 16017, 28385.

| ID | Где | Управляет |
|----|-------|----------|
| **24762** (C) / **24763** (B) | `K49.A0b` | Kotlin-регистрационный стек вместо нативного `wamsys` |
| **26215** | `K49` verify / reset security code | второй фактор регистрации через `/v2/register`, включает конверт пароля; выключено = legacy `/v2/security` |
| **25565** | `K49.A0M` | отправка сохранённого `cred_token` |
| **28755** | `VerifyTwoFactorAuth` | динамический выбор метода 2FA из `second_factor_methods` |
| **30530** | `VerifyPhoneNumber`, `VerifyTwoFactorAuth` | чекбокс доверенного устройства |
| **20409** | `VerifyTwoFactorAuth` | QP-upsell passkey после 2FA против контрольного пути |
| **16591** | `VerifyTwoFactorAuth` | проверка права на passkey перед upsell |
| **21638** | `PasskeyAndroidApi` | `prepareGetCredential` (Android 14+) |
| **10452** / **10453** / **10461** | `PasskeyServerApiImpl` | MEX вместо IQ для finish / start / clear |
| **28809** | `PasskeyServerApiImpl` | payload key attestation |
| **8877**, **31281** | `PasskeyCreateFlow` | retry-обёртка; альтернативный путь passkey платежей (роли выведены) |
| **5156** | `SetCodeFragment` | предложить "добавить email" после установки PIN |
| **5711** | `TwoFactorAuthActivity`, `SetCodeFragment` | только layout (скрывает индикатор страницы) |
| **16017** | `AccountRecoveryManager` | отложенная обработка nonce |
| **28385** | `LogoutManager` | не выяснено |

---

## 12. Случаи ошибок

| Симптом | Причина | Решение / примечание |
|---------|-------|------------|
| `/v2/register` причина `security_code` или `second_code` | у аккаунта есть второй фактор | отправить PIN / пароль / email OTP через `/v2/register` (3.6) |
| `PASSWORD_ENCRYPT_FAILED` (QPL) | не удалось получить ключ, `key_id` вне диапазона 1-255, или исключение криптографии (логи `encryptRegistrationPassword/*`) | повторить; клиент прерывает попытку |
| `reset_too_soon` | сброс "забыли PIN" до истечения `wipe_wait` | подождать; состояние UI 1 |
| `too_many_guesses` / `guessed_too_fast` | лимит попыток PIN или OTP | подождать `guess_wait` |
| `No canonical credentials available to set password` | на устройстве нет Meta canonical user | сначала завершить настройку canonical user |
| Создание / изменение пароля не удалось | payload `xfb_wa_*` неуспешен; код ошибки отображается `CanonicalPasswordService.A00` | enum ошибки UI `EnumC49982M3j` |
| `DeletePassword` 409 | перед удалением требуется email аккаунта | сначала добавить email |
| `Account Recovery Failed due to Nonce notification timeout` | уведомление не получено | повторить триггер |
| `...passwordPublicKeyStr is null` / `passwordKeyIdStr is null` | отсутствует сертификат шифрования в обмене восстановления | повторить |
| `LogoutManager/callLogoutApi/timed out` | нет ответа за 5 с | логаут продолжается локально |
| Passkey: `NoCredentialException`, `NotAllowedError`, устаревший GMS, отсутствуют Play services | сбои Credential Manager | откат на другие методы |

---

## 13. Ключевые различия

| A | B |
|---|---|
| Нативный код OPAQUE (пароль зашифрованного бэкапа, HSM-IQ `encb/*`) | пароль аккаунта (`XfbWa*` + `#PWD_WA:11`) |
| `libvoprf-*.so` + `NativeVOPRFExtension` (анонимные токены ACS) | конечный автомат OPAQUE (`WESOpaque*`) |
| PIN (IQ `<2fa>`, 6 цифр) | пароль (w:mex, 8-20 символов) |
| `<2fa><email>` (email восстановления для сброса PIN) | поток OTP `<verify_email>` и второй фактор `email_otp` |
| `SetTwofaMutation` (флаг по device id после пароля) | IQ установки PIN |
| Доверенное устройство (вход, `AddTrustedDeviceMutation`) | `WhatsappTrustedDeviceRegistration` (привязка доверия платежей) |
| `AccountLogoutMutation` (мягкий логаут) | отвязка сопутствующего устройства (`remove-companion-device`) и логаут из-за бана |
| `WWWTriggerAcountRecovery` (canonical-user credentials) | wipe "забыли PIN" (`wipe_*`, `/v2/security`) |
| `#PWD_WA:11` (WhatsApp) | `#PWD_WAFFLE` (Waffle SSO) |
| Операции `PasskeyServerApiImpl` (passkey аккаунта) | `PaymentsPasskey*`, `BrPasskey*` |
| `/v2/passkey_auth` (assertion входа) | `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` (нет точки вызова) |

---

## 14. Baileys (`baron-baileys-v2`)

Сравнение с `src/Socket/privacy.js` и `src/Socket/registration.js`.

| Элемент | APK 2.26.41.6 | Baileys | Результат |
|------|---------------|---------|--------|
| doc_id для доверенных устройств, входа, выхода, паролей, passkey | ассеты | те же числа | совпадает в 2.26.41.6; в 2.27.2.2 ассеты отличаются для `HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse` (раздел 2.3), Baileys заново не сравнивался |
| `accountLogin` / `accountLogout` | `input{phone_number}` / `input{phone_number, enabled_biometric}` | то же | совпадает |
| `getTrustedDevices` | `input{device_id}` всегда отправляется | `{}` | отличается; поведение сервера без `device_id` неизвестно |
| причина по умолчанию `untrustTrustedDevice` | `"REREG"` в единственном вызове | `'USER_INITIATED'` | отличается, другие причины неизвестны |
| операции passkey | переменные `credential`, `key_attestation`, `credential_ids`; корни `xwa2_passkey_*` | не реализовано ни в одном из прочитанных файлов | использовать формы из APK |
| `SetPassword` / `CheckPassword` | нет точки вызова | только doc_id | не проверено, не использовать |
| шифрование `#PWD_WA:11` | раздел 5.3 | отсутствует в прочитанном дереве `src` | реализовать по разделу 5.3 |

Почему автономный клиент терпит неудачу на этих путях (inferred, ничего не протестировано): регистрационные эндпоинты ожидают поля запроса, защищённые e2e, которые строит приложение (`C45446JsB`); вызовы пароля и восстановления требуют canonical-user credentials; assertion passkey требует платформенного аутентификатора.

---

## 15. Полные потоки

### 15.1 Верификация номера, у которого уже есть аккаунт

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

### 15.2 Установка PIN и email восстановления

```
[Client]  IQ get <2fa/> ───────────────► [Server]  <2fa>[<code/>][<email/>]
[Client]  IQ set <2fa><code>NNNNNN</code><email>x</email></2fa> ──► ok | error(code,text)
[Client]  Fetch2FAEmailStatusJob: IQ get <2fa/> until <email> present
[Client]  IQ get <2fa><code>NNNNNN</code></2fa> ──► <2fa><code/></2fa> = correct   (periodic reminder)
```

### 15.3 Создание пароля аккаунта

```
[Client]  canonical credentials present? ── no ─► fail
[Client]  WaPasswordEncryptionKeyQuery ──► public_key (PEM), key_id (1..255)
[Client]  HOZ.A08: AES-GCM + RSA-PKCS1 wrap -> "#PWD_WA:11:<epoch>:<blob>"
[Client]  XfbWaCreatePasswordMutation {data:{encrypted_password}} ──► success
[Client]  (best effort) GetTwofaQuery / SetTwofaMutation {input:{twofa_enabled:true, device_id}}
```

---

## 16. Неизвестное

| Тема | Причина |
|-------|--------|
| Набор шифров OPAQUE (группа, id после `VOPRF06-`), раскладки KE1 / KE2 / KE3 и envelope, вариант AKE | нативный код, прочитан только как дизассемблирование 4 функций |
| Выполняет ли `libvoprf-ristretto.so` ту же аддитивную конструкцию над Ed25519, что и `libvoprf-ed25519.so` (§6.4a) | не декомпилировалась в 2.26.36.1; разрешено как аддитивная в декомпиле 2.26.49.6 (побайтово идентична в 2.27.2.2), см. §6.4a |
| Точная алгебра unblind `computeSharedSecret` и любая метка KDF/domain-separation на её шаге finalize (§6.4a) | не полностью извлечена из декомпила `FUN_0010689c`; позже разрешено как `SHA-512(message \|\| unblindedSignature)` (2.26.49.6, без изменений в 2.27.2.2) |
| Привязка индексов `jvidispatch` зашифрованного бэкапа к коду `WESOpaque*` | по форме аргументов, не по символу |
| Количество итераций PBKDF2 для KSF OPAQUE | передаётся как параметр; `100000` — литерал, передаваемый Java-вызывающими |
| Отправляет ли какой-либо путь пароль через OPAQUE для пароля аккаунта | такой путь не найден; обёртки, скрытые за числовой диспетчеризацией, нельзя исключить |
| Ответы `XfbWa*`, `AccountLogin`, `AccountLogout`, `UntrustTrustedDevice` | root и поля не читаются |
| Операции без точки вызова (2.4) | переменные и ответы неизвестны |
| Точное поле, несущее блоб `#PWD_WA` в `/v2/register` | выведено из порядка конструктора |
| Значение полей `login`, `lid`, возвращаемых `/v2/exist` и `/v2/passkey_auth` | потребители не отслежены |
| Эффект `wipe_full` / `wipe_offline` на сервере | клиент показывает только текст |
| Пропускает ли доверенное устройство второй фактор | серверная сторона; логики пропуска на клиенте нет |
| Алгоритм пары ключей восстановления (`N6T.A02`) | не прочитан |
| Роли флагов 8877, 31281, 28385 | только шлюзы |
| Какой стек OPAQUE (`libwhatsapp.so` или Vesta / `opaque-ke`) обслуживает живой вход по паролю (2.27.2.2) | оба присутствуют в статическом коде |
| Назначение и живой ответ `GetAccountEmailStateQuery` / `GetAccountEmailsOptInQuery` (2.27.2.2) | только форма Argo |
| Реальный трафик | только статический анализ |
