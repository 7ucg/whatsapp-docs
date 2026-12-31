<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp Регистрация — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** регистрация и верификация по номеру телефона основного Android-клиента (consumer `com.whatsapp` и Business `com.whatsapp.w4b`, оба 2.27.2.2): сквозной поток и конечный автомат клиента, хосты/транспорт/заголовки/кодирование тела, каталог из 16 путей `/v2/*`, параметры запроса и ответы по каждому endpoint, методы OTP и верификации с gating, криптография регистрации, идентичность устройства и входные данные аттестации, обработка ошибок и rate limit, пострегистрационный этап, отличия Business, нативный слой (JNI/WAMSYS), поверхность до регистрации и doc_id `w:mex` области регистрации, изменения относительно 2.26.x, unknowns

---

## 1. Обзор

Регистрация основного телефона — это HTTPS-протокол запрос/ответ к `v.whatsapp.net`, а не обмен XMPP/chatd и не Noise. Клиент отправляет один набор параметров на каждом шаге, сервер отвечает JSON с `status` и `reason`. Только после того, как `/v2/register` вернёт `status=ok`, клиент открывает Noise-соединение chatd к `g.whatsapp.net` (раздел 11). Всё ниже — статический анализ поставляемого APK (smali, ресурсы, manifest, дампы нативных библиотек) и данные research archive; на проводе ничего не наблюдалось.

### 1.1 Сущности
| Часть | Что | Где |
|------|------|------|
| REST API `/v2/*` | 16 путей в таблице endpoint-ов плюс 2 поверхности GET | разделы 3-6 |
| Методы верификации | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, код, доставленный через push, PIN 2FA | раздел 7 |
| Конечный автомат клиента | один сохраняемый int `registration_state` (0..57), маршрутизируется `com.whatsapp.Main` | раздел 2 |
| Криптография регистрации | запечатывание тела `ENC=`, Keystore-аттестация (`H`, `Authorization`), `token`, пакет ключей Signal, защита at-rest | раздел 8 |
| Значения аттестации (`gpia`, key attestation) | дополнительные параметры запроса | раздел 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Данные бана / апелляции | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Экраны до регистрации, deep links | поверхность без аккаунта | раздел 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Варианты Noise-рукопожатия chatd (XX / IK / гибрид ML-KEM) | транспорт после регистрации | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Второй фактор / PIN 2FA / пароль; сопряжение companion | причина `security_code`; companion не используют OTP `/v2/*` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) разделы 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Уровни доказательств

`found` = прочитано непосредственно в smali, manifest, ресурсах или нативных строках/дампах 2.27.2.2, либо в данных research archive для указанной версии. `tested` = проверено на живом сервере: **в этом отчёте ничего**. `inferred` = выведено из имён, формы кода или логов. `unknown` = не определено; отсутствие доказательств — это `unknown`, а не «false». `found / inferred` = факт найден, его интерпретация выведена.

### 1.3 Ограничения (обязательные)

- Только статический анализ. Ни один сервер не затрагивался, ни один запрос не отправлялся, приложение не запускалось. Поведение сервера (обязательные параметры, значения rate limit, лестницы ожидания, семантика status за пределами строк, которые разбирает клиент, эффект пропущенных или искажённых параметров) — `unknown`.
- Обфусцированные id классов меняются от сборки к сборке. Каждый id здесь относится к 2.27.2.2, если не указан тег, и сопровождается строкой, именем поля, тегом лога или ресурсным handle; между сборками сопоставляйте по handle, а не по id. Необфусцированные имена (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) стабильны.
- AB-prop / config id — числовые id, прочитанные из кода (десятичные / hex); их имена `inferred` или `unknown`, значения по умолчанию и выдаваемые значения находятся на сервере и `unknown`.
- Не записаны ни реальные номера, токены, байты ключей, соли, дайджесты, IP-адреса, ни идентификаторы устройств. Встроенные секреты названы только по классу и полю (или библиотеке и адресу).
- Только описательно: никакая часть отчёта не является руководством по обходу верификации, rate limit, банов или аттестации.

### 1.4 Главные находки
| # | Находка | Tier |
|---|---------|------|
| 1 | Регистрация — это HTTPS POST на `https://v.whatsapp.net/v2/<name>`, form-urlencoded, ответы JSON. Строка запроса всегда запечатана (`ENC=`, эфемерный X25519 + AES-256-GCM на статический ключ сервера) и на всех endpoint-ах, кроме двух, подписана ключом Android-Keystore (`&H=`) плюс заголовок `Authorization` с цепочкой сертификатов Keystore | found |
| 2 | 16 путей `/v2/*` в таблице endpoint-ов (`X/Now`, XOR `0x12`); `/v2/acverify*` в этой сборке не существуют; подтверждение защиты аккаунта идёт через `/v2/device_logout_send` / `/v2/device_logout_fetch` | found |
| 3 | HTTP-движок — Meta Tigon; устаревший нативный путь WAMSYS (`JniBridge`, движок WCR в `libwhatsapp.so`, та же конструкция `ENC`) выбирается AB prop `0x60ba` ИЛИ конфигом `0x60bb`; значение по умолчанию в production — `unknown` | found / unknown |
| 4 | Состояние клиента — один сохраняемый int `registration_state` (0..57), маршрутизируется `com/whatsapp/Main.A4k`; имена inferred, int-ы и цели found | found / inferred |
| 5 | 15+ токенов верификации плюс push-код FCM и PIN 2FA; выбор метода определяется сервером | found |
| 6 | Параметр `token` — это HMAC над данными конкретной сборки: значение подлинности клиента для каждой сборки | found |
| 7 | Business использует тот же протокол и таблицу endpoint-ов (меняются только id классов); отличия: токен UA `SMBA`, имя пакета внутри `token`, поток сертификата `vname`, прямая миграция из consumer, создание профиля SMB | found |

Обфусцированные носители 2.27.2.2: таблица endpoint-ов `X/Now` (`smali_classes12`), построитель запроса `X/Nw7`, построитель тела `X/NrS`, помощник пакета ключей `X/NrP`, фасад `X/O52`, мост `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (необфусцирован). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) называет носители 2.26.41.6 (`K49`, `AbstractC45307Jps`).

База доказательств: исследование регистрации в research archive на 2.26.36.1, перепроверено на 2.26.49.6 и на 2.27.2.2 (2026-12-31, по 13 файлов-ракурсов, каждый завершается проходом верификации; здесь используется исправленное значение), плюс проверки 2.27.2.2: таблица endpoint-ов, пакет ключей, строки причин, чтения ключей ответа по парсерам, push-строки, нативные дампы и наличие в Business.

---

## 2. Сквозной поток и конечный автомат

### 2.1 Последовательность

Действия на стороне сервера `inferred` по именам параметров и ответов; вызовы и парсеры клиента `found`.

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

### 2.2 Конечный автомат регистрации

Хранилище: int `registration_state` в `SharedPreferences` (по умолчанию `0`); getter `X/0Fa.A02()`, setter `A03` (асинхронный `apply()`), запись с побочными эффектами `X/NZS.A00(int,boolean)`, фасад `RegistrationManager.A0J(int)` (около 60 мест вызова). Роутер холодного старта `com/whatsapp/Main.A4k()` содержит один `packed-switch` на 58 записей (0..57), побайтово идентичный в consumer и Business. Int-ы состояний и цели маршрутизации `found`; имена `inferred`.

| Состояние | Имя (inferred) | `Main` направляет в | Setters в Main / триггеры | Tier |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / старт | `EULA` | `EULA.A0Y`, пути сброса | found / inferred |
| 1 | ввод номера телефона | сброс в 0, затем `EULA`; `RegisterPhone`, когда `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`, пути «назад» | found / inferred |
| 2 | REGISTER_NAME (профиль ожидается) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (завершено) | home (fall-through) | fall-through в `Main`, пути «назад» при смене номера | found / inferred |
| 4 | ввод кода SMS | `NXl` ▶ `VerifyPhoneNumber` (режим 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | ввод кода VOICE | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT ожидается | `DeleteAccountConfirmation` | setter unknown | found (цель) / unknown (setter) |
| 7 | 2FA требуется после кода | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | FLASH-звонок идёт | сброс в 4, затем `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (апелляция) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | MIGRATION EXPORT завершён | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | верификация AUTOCONF | смена номера: 4 + `VerifyPhoneNumber`; иначе 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | второй код ACCOUNT-DEFENCE (режим 1) | `VerifyPhoneNumber`, режим 1 | `RegisterPhone.A5I` (статус exist 19) | found / inferred |
| 14 | DEVICE CONFIRMATION | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (статус exist 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | DEVICE SWITCHING (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | ввод кода EMAIL OTP | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | 2FA требуется при exist / PIN подтверждён | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | вход PASSKEY | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | бан WFAC / несовершеннолетних | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (варианты) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` ставит 0x2a, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | как 12 | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / второй этап верификации при chat transfer (режимы 4 / 5) | `RegistrationManager.A0Q()`, затем `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | семейство consent / возраст / primary-linking | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (цель) / inferred (имена); setters 27, 28, 30, 35, 48 unknown |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | исправление AUTHENTICITY | `AuthenticityActivity` или сброс в 0 | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | EMAIL challenge: регистрация / верификация | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | онбординг PAA / PMA | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK AUTO-VERIFY | как 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / верификация login-back | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | setter не найден | found (цель) |
| 56 | USERNAME management ожидается | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD первый фактор | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | не используются / транзитные | лог `main/invalid/registration state=N; default to EULA` | | found |

Факты о помощниках (`found`): предикаты на `X/0Fa` (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` in {0,1}); `0Fa.A00(method)` отображает `voice`→5, `flash`→8, `email_otp`→17, всё остальное→4. `NXl.A00` (Business `X/FvV`) превращает состояние в `code_verification_mode`: 13→1, 24→4, 38→5, иначе 0 (режим 6 = резервный OTP dynamic-2FA из `ML3.A08`); режимы 4 и 5 пропускают запись registration-state. Отдельный `companion_registration_state` существует для companion-устройств.

Лестница «объект аккаунта существует» в `Main.A4k`: состояния 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ поток username, 2 ▶ `RegisterName`, 24/38 ▶ backup OTP, 45 ▶ онбординг PAA, 41 ▶ consent age ban, 21 ▶ бан WFAC, иначе `A0J(3)` и home (`found`).

### 2.3 Переходы между экранами

Основные переходы (`found`): `Main.A4k` ▶ `EULA` (состояние 0) ▶ `RegisterPhone` (планшет: `RegTabletIntroActivity`) ▶ `/v2/exist` через `CheckIfReinstalledTask`; обработчик exist `Mxp.A4r` и `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP принят (`Nwq.A00/A01`) ▶ следующая стадия из `0tB.A00` (56 или 2); «требуется 2FA» ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN принят: S19 ▶ `RegisterName` или upsell passkey); «подтвердить другим способом» ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 или следующий токен `fallback_methods`; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; холодное повторное открытие во время flash / autoconf сбрасывает на SMS (состояние 4); `RegisterName` завершён ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, праймеры разрешений, Home.

Точки входа помимо чистой установки (`found`): повторная регистрация (`RegLinkChoiceActivity`), смена номера (`ChangeNumberOverview` ▶ `ChangeNumber`), добавление аккаунта (extras `add_account_source`, `abandon_add_account_*`), login-back после выхода (состояния 50/51/55), восстановление из бэкапа, chat transfer (`ChatTransferActivity`), прямая миграция consumer-в-Business, OTP по deep link (`DeepLinkAutoVerifyUseCase`), предзаполнение NTA / accounts-center (`NtaPhoneNumberPicker`), зависимый аккаунт (`RegisterAsDependentActivity`).

### 2.4 Навигатор методов на стороне клиента

Порядок решений `RegisterPhone.A0h` (`found`): (1) `pref_server_start_message` не пуст ▶ autoconf (S12); (2) `NlX.A01` возвращает email ▶ `A0q(3)`; (3) пароль ▶ `A0q(13)`; (4) флаг account-defence ▶ `A5I()` (S13 или S14); (5) `silent_auth` ==1 с приоритетом (мобильные данные, AB `0x636d`) ▶ `A5K()` (S23); (6) перенос аккаунта допустим ▶ `A5F()` (S31); (7) device switching ▶ `A0q(2)`; (8) флаг `silent_auth` != 0 без приоритета (флаг 2 идёт сразу в silent auth); (9) `send_sms` ▶ `A0a()`; (10) первый допустимый метод из серверного списка порядка (`pref_reg_methods_order`).

Int-ы методов клиента (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, по умолчанию), voice 7, silent_auth 9, send_sms 11, password 13. Диспетчеризация `RegisterPhone.A0q`: 2 ▶ состояние 15 + `VerifyPhoneNumber`; 3 ▶ email OTP; 4 ▶ flash (на больших экранах `X/16s.A00()` пропускает flash и использует SMS); 5/7 ▶ ветка по умолчанию `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ состояние 57. Резервный навигатор `NlX.A00(waOld, silentAuth, flashType)` (тег лога `SIMBIND_DBG`) тоже может вернуть 9.

---

## 3. Хосты, транспорт, заголовки и кодирование

### 3.1 Хосты и адресация
| Пункт | Значение / поведение | Handle | Tier |
|------|-------------------|--------|------|
| База API регистрации | `https://v.whatsapp.net` (константа XOR `0x12`) + путь из `X/Now`; поле базы Business `X/0pz.A0b` | `X/0qC.A0Z` | found |
| GET статуса сервера | `https://www.whatsapp.com/status.php?v=2`, читает `available` | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Проба покрытия оператором | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (допустимость silent-auth; id не записан) | `X/0qC.A0T` | found |
| Шаблон redirect для silent-auth | `Location` сопоставляется с `https://v.whatsapp.net/v2/register.*` | `X/0qC.A0D` | found |
| Хосты chatd (не используются HTTP регистрации) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Жёстко зашитая таблица резервных IP | 18 имён хостов (`e1`..`e16`, `g`, `v`, каждое также с точкой в конце), 116 массивов IPv4 + 52 IPv6 (не записаны); используется `DnsCache`/`WuZ`, не показано, что используется POST регистрации через Tigon | `X/WCo` | found / unknown (использование на этом пути) |
| Провайдеры domain fronting | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): провайдеры `amazon` и `google`; шаблон URL содержит `{PATH}` и `{QS}`; заголовки `Host: <provider host>`, `X-Forwarded-Host: <original host>`; файл идентичен в Business | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| Стратегии HOST / PROXY | члены enum существуют; их списки на этом пути всегда пусты | `X/NV2`, `X/N4V` | found |

Справка по relay и повторам: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) раздел 7. Нативный резервный хост: обработчик повторов WAMSYS подменяет `v.whatsapp.net` на `vx.whatsapp.net` после повторяемого сбоя (`found`, раздел 13.4).

### 3.2 HTTP-движок, таймауты, повторы
| Аспект | Значение | Handle | Tier |
|--------|-------|--------|------|
| Цепочка клиента | repository ▶ фасад `X/O52` ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Селектор Kotlin и native | `X/O52.A0h`: Kotlin-мост при AB prop `0x60ba` (`Nta.A02`) ИЛИ config bool `0x60bb`; иначе WAMSYS (`X/O0D`, `JniBridge`); теги лога `<op>/kotlin` и `<op>/wamsys` | `O52.A0h` | found; значение по умолчанию unknown |
| Таймауты Tigon | соединение 15000 мс (`0x3a98`), idle 30000 мс (`0x7530`); таймаут запроса только если config id `0x9625` > 0 (значение unknown) | `X/15s.A01` | found / unknown |
| Лимит попыток | 4 при `NfT.isRetryable`, иначе 1, если нет AB `0xa6ad` | `RetryingHttpClient.A00` | found |
| Порядок стратегий | ORIGINAL (напрямую) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; при 2 провайдерах повторяемый вызов делает не более 3 реальных попыток | `X/NV2` | found / inferred |
| Backoff перед попыткой n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` мс; потолки: n=2 12 с, n=3 32 с, n=4 60 с | `RetryingHttpClient.A00` | found / inferred |
| Неповторяемые | `failureReason` 2 (HTTP 403 `blocked`) и 12 (HTTP 400 `bad_param`) возвращаются сразу | | found |
| Флаги по endpoint-ам (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); остальные 12 строк и значение по умолчанию (true, true); 15 строк, у `/v2/invite_preview` нет | `NJz` | found |
| HTTP-код ▶ код сбоя (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx по той же таблице | `Nok.A00(I)` | found |
| Разбор ответа | HTTP 2xx ▶ JSON через `0RV.A03(InputStream, 0xa00000)` (лимит 10 MiB); проверки `Content-Type` нет; сбой разбора логирует `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | found |

### 3.3 TLS и pinning
| Пункт | Находка | Tier |
|------|---------|------|
| Network security config | manifest `android:networkSecurityConfig`; базовая конфигурация разрешает cleartext; trust anchors `system` и `user` (пользовательские CA с `overridePins="true"`) | found |
| Pinned-домены | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, cleartext false) с 22 SHA-256 SPKI-пинами (без срока действия); второй domain-config без pin для `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai`; Business идентичен | found |
| Применяет ли Tigon эти pin-ы к POST регистрации? | нативный стек, кода pin в Java-обёртке нет | unknown |
| Прикладное запечатывание | не зависит от TLS (раздел 8.1) | found |

### 3.4 Конверт запроса и кодирование
| Шаг | Поведение | Handle | Tier |
|------|-----------|--------|------|
| 1 Карта параметров | `LinkedHashMap<String,String>` с сохранением порядка вставки (`Nw7.A00`) + набор «сырых» (уже percent-кодированных) ключей (`Nw7.A01`) | `X/Nw7` | found |
| 2 Склейка | `k=v&k=v`; ключ `URLEncoder.encode(.., "UTF-8")`; значение URL-кодируется, если его ключа нет в наборе сырых | `X/OkJ` case 47 | found |
| 3 Запечатывание | `isEncrypted` жёстко true в `RetryingHttpClient.A01` | `X/NrS.A00` | found |
| 4 Обёртка | тело `ENC=<base64url>` (`Now.A05`); при аттестации `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Резерв при сбое запечатывания | при исключении логирует `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` и отправляет простую строку запроса (с добавлением `&H=`, если аттестация включена); принятие сервером unknown | `NrS.A00` | found / unknown |
| 6 Заголовки | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` сначала добавляет ещё JSON content-type (поведение при дубликате имени unknown); gzip-заголовки выключены; `Accept` нет | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Base64 (NO_WRAP) конкатенированного DER цепочки сертификатов Keystore в обратном порядке индексов; опускается, когда аттестация выключена (AB `0x78e`) или цепочка null; цепочка кэшируется по статическому ключу клиента | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; каждый токен regex `[^,\.\w\-\(\)]` ▶ `_`, резерв `unknown`; регистрация использует `0nP.A02()` (без суффикса `.beta`); Business `0nC` использует литерал `SMBA` вместо `Android` | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Отсутствует | заголовки `WaMsysRequest` / `request_token` на пути Kotlin не встречаются | | found (отсутствие) / unknown (путь WAMSYS) |

Кодировщики значений в `Nw7`: `A00` int 0/1 ▶ `false`/`true` (прочие пропускаются); `A01` строка; `A02` nullable-строка; `A03` UUID ▶ 16 байт big-endian ▶ Base64url NO_PADDING|NO_WRAP (недопустимый UUID отбрасывается, логируется); `A04` байты ▶ Base64url; `A05`/`A06` байты ▶ percent-кодирование всего, кроме `[A-Za-z0-9-._~]` (`X/NGW.A00`), ключ добавляется в набор сырых. Байтовые параметры: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` — Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` — percent-кодированные; `expid` — UUID как 16 байт ▶ Base64url (`found`).

Трафик не на `v.whatsapp.net` в потоке: GET оператора для silent-auth через привязанный мобильный `Network` (`HttpURLConnection`, redirect не выполняются, connect 15000 мс / read 30000 мс, заголовок `X-FB-Request-Analytics-Tags`); IQ `verify_pn` по chat-соединению (раздел 7.3); операции `w:mex` после входа. В `Libs/*.so` нет plaintext-путей `/v2/*`, поскольку `libwhatsapp.so` хранит строки endpoint-ов в таблице, зашифрованной AES (раздел 13.5).

---

## 4. Каталог endpoint-ов

База `https://v.whatsapp.net`; каждый вызов регистрации — `POST` с конвертом из 3.4, если не указано иное. «Bridge» — обфусцированный статический метод `KotlinRegistrationBridge` (имя из его тега лога). Флаги — пара `NJz` `(attestation, retryable)`. Пути декодируются из `X/Now` (XOR `0x12`), алиасы `X/NKx`; таблица Business `X/GB7` идентична. Все строки `found`; колонка назначения `inferred` по именам.

| Endpoint | Bridge (имя в логе) | Фасад / имя QPL | Флаги | Назначение | Когда вызывается | Сводка запроса | Сводка ответа |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | проверка номера, проверка «то же устройство» / переустановки, допустимость всех методов | после ввода номера; также `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, пакет ключей, ~40 extras | status ok/fail + ~90 ключей (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | запрос OTP / запуск метода | после выбора метода, повторная отправка | cc, in, lg, ids, token, method, context, булевы flash, client_start_message, extras | status sent/attached/ok/fail, поля wait/length/cli (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | отправка OTP / токена / assertion; создаёт сессию аккаунта; пути security-code | после ввода кода | cc, in, lg, ids, code, auth_response, context, method, пакет ключей, extras | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | проверка / сброс PIN 2FA | после причины `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | email challenge (`email_enter`, `email_verify`, `oauth_token`) | после причины `challenge` | ids + до 4 UI-пар | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | возраст (dob) / решение consent / PAA | после причины `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | тихая assertion, запущенная сервером (FeO2) | exist вернул `server_start_message` | consent, client_capabilities (обязательно) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | шаг verifier в autoconf | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | вход по discoverable-credential | вход по passkey | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | авторизация WFAC / waffle (Meta SSO); machine id | поток WFAC | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | AB props до chatd / конфиг экспериментов | до / при вводе номера | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | попросить старое устройство подтвердить | при `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | опрос состояния подтверждения | после send, при `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | логгер воронки | **F**/T | телеметрия воронки | переходы между экранами | current_screen, previous_screen, action_taken | только success/failure |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | телеметрия воронки до номера телефона | до того, как номер известен | lg, lc, expid, access_session_id, event_name, screens | только success/failure |
| `/v2/invite_preview` | нет (`X/NpY`, `X/OfY`) | через `Nz2.A03` | нет строки | превью приглашения в группу / организацию, **GET** | deep link приглашения | query `type` (`public_group` / `org` / `group_creation`), `code`, необязательно `expid` | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | нет | `X/MKX` | n/a | доступность сервера, **GET** | при старте | нет | перебираются ключи JSON |
| URL оператора из `/v2/code` (`uri` / `silent_auth_uri`) | нет | `X/OvV`, `VerifySilentAuthRepository` | n/a | проверка оператора для silent-auth, GET по мобильной сети | silent_auth | нет | redirect `Location`, сопоставляемый с шаблоном `/v2/register` |

Примечания (`found`):

- У `/v2/exist` два вызывающих: путь регистрации (`RetryingHttpClient`, с повторами и fronting) и `BanAppealExistRequester` (напрямую `X/15s.A03`, без повторов и fronting, отправляет `ban_appeal_token`).
- PIN безопасности проверяется либо через `/v2/security`, либо через `/v2/register` с `security_code` / `reset` / `wipe_token` (`O52.A0r`/`A0s`); выбирающий флаг включает AB `0x6667` плюс флаг вызывающего (второй флаг unknown).
- Буквы методов моста меняются от сборки к сборке (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); теги лога `KotlinRegistrationBridge/<name>` — стабильный якорь.
- Имена QPL по endpoint-ам разбросаны по `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52`, все под gating `O52.A0h`.
- `/v2/acverify_request` и `/v2/acverify` (таблица 2.26.36.1) отсутствуют в 2.26.49.6 и 2.27.2.2; адресация преемника `unknown`.

---

## 5. Параметры запроса по endpoint-ам

Значения на проводе — строки. Mandatory означает «требуется построителем клиента» (`found`); отвергает ли сервер пропущенное поле — `unknown`. `*` = условно.

### 5.1 Блоки сборки (помощники моста, `found`)

H-phone `A01(type,cc,in)` добавляет `cc`, `in` (пропускается для типа идентичности `WA_TWO_FA_CONTACT_POINT`); H-phone3 `A02(cc,in,lg)` добавляет `cc`, `in`, `lg`; H-ids `A0R` добавляет `lc`, `fdid`, `expid`, `access_session_id` (`lg` стоит перед ним); H-tokens `A0S` добавляет `id`, `backup_token` (percent-кодированные байты); H-login `A0Q` добавляет `login`, `type` (только когда enum идентичности не null); H-keys `NrP.A00` добавляет пакет ключей (5.4; сбой логирует `e2e keys not available`, запрос всё равно отправляется); H-extras `Nw7.A06` добавляет каждую запись extras percent-кодированной, применяется последним, перезаписывая дубликаты.

### 5.2 Порядок и extras по endpoint-ам
| Endpoint | Порядок на уровне моста | Ключи extras (фасад) | Tier |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, блок устройства (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (напрямую), H-ids, H-tokens, `token` (обязателен), `method` (обязателен), `context`*, для типа PHONE: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, блок устройства | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (обязателен), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, блок mcc/mnc, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (через `O52.A0s`), `reset` / `wipe_token` (через `O52.A0r`; `reset` только при AB `0x6667`) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (без H-login) | карта вызывающего | found |
| `/v2/consent` (запрос) | H-phone, `lg`, H-ids, H-tokens, `dob`* (непустой), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (результат) | как выше с `context`, `consent_id`, `consent_decision`, `consent_version` (десятичное), `security_code`*, `advertising_id`* | как выше | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (обязателен), H-keys, H-extras | нет | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | нет | found |
| `/v2/challenge` | H-phone3, H-ids (без H-tokens), H-keys, H-extras | до 4 пар имя/значение (имена не прослежены), `rc`, `entrypoint`* | found / unknown (имена пар) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (без cc/in/id/backup_token) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | нет | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (без H-tokens), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (без cc/in, fdid, id, пакета ключей) | `event_name` | found |
| `/v2/invite_preview` (GET) | query `type`, `code` (pref `invite_code_from_referrer`), `expid`* (UUID в Base64url, только из `X/NpY`) | | found |

### 5.3 Основные параметры
| Имя | Тип / кодирование | Обязательно | Источник / вывод | Tier |
|------|-----------------|-----------|---------------------|------|
| `cc` | строка | да (не для идентичности contact-point) | `Nf2.A00` из ввода телефона | found |
| `in` | строка, национальный номер | да (то же правило) | `Nf2.A01`; также вход `token` | found |
| `lg` | строка | да | `O52.A0I` ▶ `0Es.A0C()` язык приложения, проверяется regex | found |
| `lc` | строка | да | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, недопустимое ▶ `ZZ` | found |
| `fdid` | текст UUID | да (не для pre_pn log) | pref `phoneid_id` через `X/1d3` (случайный UUID при первом чтении) | found |
| `fid` (extra) | `phoneyid_id` + `\|` + timestamp | если объект присутствует | `X/Jar.B46()`, prefs `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | да | pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)`, иначе случайный (`X/0x8.A03`); сохраняется, не на каждый запрос | found |
| `access_session_id` | UUID ▶ Base64url | только если не null | `X/0v5.A02()` случайный UUID, сбрасывается `resetSessionId` | found |
| `id` | байты, percent-кодированные | где H-tokens | 20-байтовый токен восстановления на номер в файле `rc2` (`getFilesDir()`), обёрнут AES; генерируется `00P.A0I()` (`KeyGenerator` 160 бит), `O52.A0x` | found |
| `backup_token` | байты, percent-кодированные | где H-tokens | prefs `0DE.A0u()`; при отсутствии генерируются 20 B, сохраняются `0DE.A0p` | found |
| `foa_backup_token` | percent-байты | exist, если не null | слой repository; класс источника unknown | found / unknown |
| `client_capabilities` | байты Base64url | exist*, autoconf (обязателен) | провайдер FeO2 `X/Nv5.A01`; непрозрачный blob | found / unknown (структура) |
| `client_start_message` | байты Base64url | code, метод `autoconf` | `Nv5.A03(serverStartMessage)`; непрозрачный | found |
| `auth_response` | байты Base64url | register, проверка autoconf | `Nv5.A02(authChallenge)`; непрозрачный | found |
| `encrypted_verifier_data` | байты Base64url | autoconf_verifier | blob `$verifier`; происхождение unknown | found / unknown |
| `advertising_id` | строка | необязательно | `O52.A0t`: альтернативный провайдер, если `NKR.A00`, иначе GAID, если регион `cc` не `eu` (тогда опускается) | found |
| `login`, `type` | строка, int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | необязательно | `$twoFaLoginKey`, `$userType` | found |
| `token` | Base64 NO_WRAP от HMAC-SHA1 | code (обязателен), exist (extras), device_logout_* | раздел 8.4 | found |
| `method` | строка | у code обязателен, у register необязателен | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | строка | условно | `invite_registration` (pref `server_invite_otp`, AB `0x5100` у register), `unban_registration` (pref `unban_otp`, флаг `NKR.A02`), `web_registration` (pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` только из `BanAppealExistRequester`; consent / passkey передают свой | found |
| `code` | строка | у register обязателен | цифры OTP; для `password` — зашифрованный пароль (`O52.A0L`; шифр unknown); flash: цифры из номера звонящего; silent_auth: Base64 конечного `Location` | found / unknown (шифр) |
| `reset`, `wipe_token`, `security_code` | строки / percent-байты | пути 2FA | `wipe_token`, выданный сервером; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | строка / десятичное | consent | UI; формат `dob` unknown | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, только PHONE | UI flash и состояние разрешений (int 2 опускается) | found |
| `credential` | строка passkey assertion | passkey_auth | `O52.A0q`; формат unknown | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | строка | endpoint-ы логов | логгер воронки | found |

### 5.4 Пакет ключей Signal (`NrP.A00`, добавляется везде, где применим H-keys)

Все значения — публичный материал плюс одна подпись; ни приватный ключ, ни одноразовый prekey не загружаются.

| Параметр | Кодирование | Источник | Условие | Tier |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` компонент пары статического ключа клиента AuthKeyStore (те же байты, что `18W.A0H()`): публичный статический ключ Noise для chatd | всегда (бросает `AuthKeyStore/failed to get client static key pair`, если отсутствует) | found / inferred (роль) |
| `e_ident` | Base64url | `0c1.A0q()` публичный ключ идентичности libsignal, Curve25519, 32 байта | всегда | found |
| `e_keytype` | Base64url от `{0x05}` (на проводе `BQ`) | константа `EJD` | всегда | found |
| `e_regid` | Base64url | `0c1.A0r()` registration id, 4 байта | всегда | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` подписанный prekey (`Dut.A01/A00/A02`): id 3 байта, публичный 32 байта, подпись XEdDSA (64 байта); null-подпись прерывает пакет (`signedPreKey signature is null`) | всегда | found; алгоритм `inferred` по нативным именам |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` постквантовый last-resort prekey (`NhT` из `0fL`) | AB `0x859e` включён и все три присутствуют | found / inferred (семантика) |

Локальное хранение того же материала: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, по 2.26.36.1, не перепроверялось), см. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Extras устройства, SIM и окружения (`X/O52`)
| Параметр | Значение / вывод | Gate | Endpoint-ы | Tier |
|-------|--------------------|------|-----------|------|
| `mistyped` | pref `RegisterPhone.mistyped_state` | не null | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `was_activated_from_stub` в JSON `offline_ab` | всегда | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | строки оператора `TelephonyManager`, mnc `%03d`, по умолчанию `000` | телефония | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | строки / bool | всегда | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` выдано | exist | found |
| `sim_status` | pref `pref_cached_sim_status`, иначе `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | `"1"`/`"0"`: читается ли номер устройства (сам номер не отправляется); существует ли файл `rc2`; `Process.myPid()`; enum канала релиза; int типа сети | всегда | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | int-строки | AB `0x1153` (strength: API >= 28) | exist, code, register | found |
| параметр `Settings.Global`, обфусцированный в runtime | десятичное значение глобальной настройки, имя которой декодируется в runtime | AB `0x1f3f` | exist, code, register | found / unknown (имя) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; первый уровень API | всегда | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; `"5"`, если ToS принят; канал релиза | условно | разные | found |
| `push_token`, `push_code` | pref `c2dm_reg_id` (FCM); pref `registration_push_notif_code` | непусто | exist; code | found |
| `gpia` | integrity-токен (`X/NpW`, enum use-case `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | хранилище credential `O1n` с ключом `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | токен от `VoipRecaptchaClientHandler` | непусто | exist, code, register | found |
| `old_phone_number` | предыдущий `cc\|\|in` (смена номера) | флаг | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | prefs / JSON | условно | exist | found |
| `vname` | Base64url protobuf сертификата verified-name | присутствует (на практике Business; строки в обоих деревьях) | register, security | found |
| нативные extras | `Map<String,byte[]>` из `JniBridge.jvidispatchOOO(0x10)` после `jvidispatchIOO(7)` (`O52.A0W`); ключи unknown | всегда | exist, code, register, consent, security | found / unknown (ключи) |

Другие литералы в `KotlinRegistrationBridge` / `X/O52` без прослеженного места вызова: Business и сосуществование (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), web и приглашения (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), телеметрия (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`) и литералы fraud / переустановки (`rc2`, `jest_e2e`, `suma`, `eu`), значение которых `unknown`. Инвентаризация 2.26.36.1 насчитала 43 параметра построителя плюс карту телефонии; минимальный набор на endpoint `unknown` (нужен capture).

### 5.6 Примеры форм запросов (только плейсхолдеры)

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

## 6. Ответы по endpoint-ам

### 6.0 Общая обработка
| Аспект | Поведение | Tier |
|--------|-----------|------|
| Контейнер | объект JSON; `status` и `reason` — строки в каждом вызове (`autoconf*` читают `reason` как int через `optInt`; у `reg_onboard_abprop` нет reason) | found |
| Значения `status` | `/v2/exist` ok, fail (прочее ▶ лог `unknown-exist-status`, int сбоя 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ switch по reason, прочее ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ switch по reason, иначе int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` и `/v2/reg_onboard_abprop` только ok; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + непустой `group_subject` | found |
| Отсутствующие строки | status `verified` и ключ `new_jid` не встречаются в Kotlin-мосте (`verified` встречается в нативном парсере); id аккаунта приходит как `login` (+ `lid`) | found (отсутствие) |
| Единица ожидания | `*_wait` и `retry_after` — строки, разбираемые `X/O4x.A02(String,default)`; `VerifyPhoneNumber.A0X` умножает на 1000 (секунды на проводе, `inferred`); сбой разбора логирует `time-not-int` и использует 60000 мс | found / inferred |
| Вложенные объекты | `version_upgrade` (допустим только с `btn_primary_text` и `btn_primary_url`; ключи `title`, `body`, `hide_date`) ▶ диалог принудительного обновления (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| Информация о нарушении `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, токен appeal / idv, int источника, `is_eu_smb`; `appeal_token` собирается в `KotlinRegistrationBridge.A0M` из `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb` (формат вывода unknown) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), парсер `A0A`
| Ключ (тип) | Значение (inferred, если не задано UI-handle) | Реакция клиента / pref | Tier |
|------------|-----------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + reason (6.6) | fail: `Mz4` логирует `exist: Failure reason:`, показывает диалоги блокировки / версии | found |
| `login` | id аккаунта для идентичности contact-point | | found |
| `cert` (объект) | сертификат того же устройства | `same-device-check/has-cert/`, сохраняется | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | флаги миграции аккаунта | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | доверенное устройство | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | ожидания повторной отправки по методам | prefs ожиданий `Nvz` (`pref_<m>_wait_time`), таймеры | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | ожидаемая длина кода | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | тайминг сброса / wipe 2FA | prefs `registration_wipe_*` | found |
| `passkey_auth_challenge`, `passkey_credential` | challenge / параметры credential WebAuthn | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | лист «подтвердить другим способом»; выбор ссылки при повторной регистрации | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (nullable int), `need_chat_restore_pn_verify` (int) | метод password; верификация при восстановлении | `pref_password_eligible` | found |
| `flash_type` (int) | версия flash V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | старт autoconf | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | замаскированный email восстановления | экран email-OTP | found |
| `in_app_ban_appeal` (int) | ==1 открывает in-app апелляцию бана | поток `userban` | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (int-ы) | допустимость по методам | prefs `O3d` (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | silent auth через оператора | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | данные сопоставления caller-id для flash-звонка | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | gating consent / возраста | обработчик `NlO` | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, аккаунт под управлением родителя, сосуществование | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (массивы), `verify_pn_device` (int) | резерв 2FA, порядок методов, номер, привязанный к SIM | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | экраны бана / обновления | | found |

Int статуса exist (UI enum, не `Nok`), обрабатываемый в `Mxp.A4r(Nf2, Nr5, int status, long)`, двойник в Business `X/FOv`; int-ы `found`, имена `inferred` по тегам логов веток: 1 reinstalled (подтверждён, переход к имени / home); 2 `phoneNumberRefusedMessage` (ветка не перечитывалась); 3, 4 ошибка связи / неуточнённая; 5 `blocked` (S10 + апелляция бана, или диалог бана несовершеннолетних); 6, 7, 8 номер слишком длинный / короткий / неверный формат; 9 `temporarily-unavailable` (диалог + будильник `REGISTRATION_RETRY`); 11 `too-recent` (диалог с ожиданием + будильник); 12 `old-version` (диалог обновления); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` или dynamic 2FA); 19, 20 `onStatusNeedsAccountDefenceVerification` тип потока 2 / 1 (S13 второй код / S14 подтверждение устройства); 22 `wamsys initialization fails`; 23, 25 контактные строки сохраняются и маршрутизация consent / возраст / primary-linking (какой reason соответствует чему: unknown); только Business: диалог `limited-release`.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), парсер `A08`
| Ключ (тип) | Значение | Реакция клиента | Tier |
|------------|---------|-----------------|------|
| `status`, `reason` | enum `X/N3M` (31 значение) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | id аккаунта; ожидание; длина кода; `code` в статусе `attached` (автозаполнение, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | ожидания по методам; null или `"-1"` убирает токен метода из локального списка (`RequestCodeRepository.A00`) | таймеры | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | данные сопоставления flash и таймауты; имя неверного параметра | `X/NnQ.A01`, flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | wipe 2FA, материал challenge, медиа-blob-ы (использование unknown) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | autoconf, email OTP, номер MO-SMS, URI silent-auth, список OTP для переноса аккаунта, входы TS.43 | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | как в 6.1 | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), парсер `A07`
| Ключ | Значение | Реакция клиента | Tier |
|-----|---------|-----------------|------|
| `status`, `reason`; флаг `next_method_required` (= fail и reason `next_method_required`) | int результата 0..22 (6.7b) | | found |
| `login`, `lid` | идентичность аккаунта (user JID телефона и LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | сертификат verified-name / того же устройства | сохраняется | found / inferred |
| `sim_binding_warning` (int) | предупреждение привязки SIM | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | тайминг блокировки и сброса 2FA | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | состояние защиты аккаунта | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | ожидания, длины, edge routing, enterprise-токены (использование двух последних unknown) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, ключи нарушений, `version_upgrade`, `custom_block_screen` | как выше | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, парсер `A0B`

Ключи: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, флаги fpm, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, ключи нарушений, `version_upgrade`, `custom_block_screen` (`found`). Enum результата `X/N56`: OK (стабильное имя `verified`) ▶ PIN принят, продолжать как register-verified; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (обратный отсчёт от `guess_wait`), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, прочее ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Малые endpoint-ы
| Endpoint | Ключи | Реакция клиента | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, флаги fpm, `pending` (литерал `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (префикс родительского согласия `https://whatsapp.com/parent_consent/`) | status 0 продолжает ожидающий поток | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, флаги fpm, `retry_after`, `lid` | ok ▶ устройство подтверждено, продолжать | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (без флагов fpm) | sent / ok ▶ клиент опрашивает fetch по расписанию `retry_after` | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | challenge recaptcha / email продолжается | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | сохраняет данные AB; `sim_check==1` ▶ проверка SIM (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | вход без кода | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, иначе -1), `credential_create`, `login`, `cred_token` | вход / создание passkey | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | ключи тела не читаются; enum результата success / failure | нет | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; org: `name`, `icon_url` | превью приглашения | found |

### 6.6 Словарь `reason` (`X/Nok`, Business `X/GAu`)

46 записей (код 35 не используется) плюс вторая карта `new`=1 / `existing`=2 для ключа ответа `type`. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Строки reason вне карты: `sms_required`, `next_method_required` (только `/v2/register`), `disabled` (только `/v2/passkey_auth`). Коды уровня HTTP — в 3.2. UI-int-ы статуса `Mxp.A4r` (6.1) — отдельный enum, не коды `Nok`. Значения `inferred` по именам.

### 6.7 Отображения результатов и реакции клиента

**a. Причины fail `/v2/code` ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; прочее ERROR_UNSPECIFIED. Обработчик `VerifyPhoneNumber.A4t(OBg, method)`:

Реакции клиента на эти результаты (диалоги, обратные отсчёты от `retry_after`, резервные методы, экраны 2FA / account-defence / бана; обработчик `VerifyPhoneNumber.A4t(OBg, method)`) сведены в таблицу по симптомам в 10.1.

**b. Причины fail `/v2/register` ▶ int результата (`X/NnM`, обработчик `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

Обработчик `VerifyPhoneNumber.A4s`: 0 передаёт `login`, `lid`, `type`, флаги fpm и информацию о нарушении в `A10` (этап имени маршрута / username); 21 повторяет вызов после токена recaptcha; 16, 18 и 10 с токеном апелляции идут в обработчик consent / апелляции `NlO.A01`; 22 запрашивает SMS OTP; флаг `next_method_required` выбирает следующий токен `fallback_methods`; 11 запускает 2FA (сохраняет `second_factor_methods`, `is_device_trusted`); 13 и 14 открывают `DeviceConfirmationRegistrationActivity`; прочие результаты используют обработчики ошибок по методам (ожидание по умолчанию при mismatch 60000 мс). `found`.

**c. Причины fail `/v2/exist` ▶ int (`KotlinRegistrationBridge.A05`, домен `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (по умолчанию), 18 consent_parent_linking_already_registered.

**d. Reason `/v2/consent` ▶ status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (REQUIRES_PAA, когда задан `supports_paa`, иначе 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, прочее 2; 13 (YOUTH_REQUIRED) никогда не производится.

**e. Прочее**: `/v2/exist` ok ▶ `processExistResult` status 1 заполняет prefs допустимости; строка `pending` ▶ «pendingFor»; register / consent с непустым токеном апелляции ▶ `NlO`.

### 6.8 Consent, возрастной барьер и данные бана

`found` (семантика inferred): парсер `/v2/consent` `A0V` читает `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; запрос несёт `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa`. Возрастные причины в enum `/v2/register`: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Поля аккаунта, связанного с родителем: `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` (расшифровка «PAA» unknown; экран `RegisterAsDependentActivity`, 2.26.36.1). Возрастные операции `w:mex` — в 14.2. Данные бана / блокировки: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (экран блокировки `CustomRegistrationBlockActivity`; конечный автомат в [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). Согласие подростка и спонсора после регистрации: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. Методы верификации

`method` — токен на проводе в `/v2/code` и `/v2/register` и ключ локальных карт ожиданий. Помощники токенов `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00` фильтрует `method` для `/v2/register` через switch на 13 литералов (`wa_old` в нём нет; опускается ли `method` для `wa_old` — `inferred`). Поведение доставки на стороне сервера `inferred` по именам параметров.

### 7.1 Инвентарь методов
| Токен | Канал доставки | Запрос | Проверка | Извлечение на стороне клиента | Tier |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SMS на номер SIM | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | приёмник Play SMS Retriever (`X/OEK`, `X/NnN`) или устаревший приёмник `SMS_RECEIVED` (`X/MLi`); сообщение сопоставляется шаблоном из имени приложения и двух 3-значных групп, code = group1+group2; `SMSRetrieverAppInactiveReceiver`, когда приложение не работает | found |
| `voice` | автоматический звонок, зачитывающий код | `/v2/code method=voice` | `/v2/register method=voice code=` | нет; пользователь вводит цифры (pref длины `registration_voice_code_length`); необязательный предшаг reCAPTCHA (`VoipRecaptchaClientHandler`) | found |
| `flash` | беззвучный входящий звонок; номер звонящего несёт код | `/v2/code method=flash` + булевы flash; ответ `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: приёмник `PHONE_STATE` `X/OEL` + наблюдатель журнала звонков `X/MLr`, matcher `X/NnQ.A01(num, filter)`; V2: Play missed-call retriever (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, согласие пользователя) | found; «code = замыкающие цифры номера звонящего» inferred |
| `wa_old` | код, показанный на уже зарегистрированном старом телефоне | `/v2/code method=wa_old`; старое устройство получает через MEX `GetWaOldResponse` (`X/K3x`, doc_id `25784374561179853`, в `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (`method` на проводе опускается: inferred) | пользователь читает код на старом телефоне | found / inferred |
| `email_otp` | OTP, отправленный на email восстановления (замаскированный адрес из exist `email`) | `/v2/code method=email_otp` (ответ `email_otp_wait`) | `/v2/register method=email_otp code=` или deep link в `VerifyEmail` | необязательная автоверификация по Google ID token (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | Google ID token для замаскированного email, без кода | токен на стороне клиента | `/v2/register method=oauth_email` и/или поле `/v2/challenge` `oauth_token` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | исходящее (mobile-originated) SMS, отправляемое пользователем на номер WhatsApp | `/v2/code method=send_sms` (ответ `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (клиент опрашивает) | нет; `SendSmsToWa` составляет SMS (`sms_body` = локализованный текст + SHA-1 hex-дайджест, входы unknown); разрешение `SEND_SMS` ▶ отправка в приложении, иначе `ACTION_SENDTO smsto:` | found |
| `silent_auth` | проверка оператора через redirect по мобильной сети, без пользовательского кода | `/v2/code method=silent_auth` (ответ `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` через привязанный мобильный `Network`; строки ссылаются на API оператора `ipification` | found |
| `silent_auth_ts_43` | цифровой credential TS.43 от оператора SIM | ответ `/v2/code` `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` с `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (имя параметра inferred) |
| `acc_tr` | перенос аккаунта с телефона на телефон | `/v2/code method=acc_tr` (ответ `code_list`) | `/v2/register method=acc_tr`, опрос каждые 5000 мс; старое устройство подтверждает через MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | found (лимит попыток unknown) |
| `passkey` | assertion WebAuthn против `passkey_auth_challenge` | ответ exist / code несёт challenge | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | resident passkey, вход без ввода номера | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | пароль аккаунта (барьер повторной регистрации) | нет | `/v2/register method=password code=<encrypted password>` (получение серверного ключа `O52.A0L`; шифр unknown) | `VerifyCodeUseCase` | found / unknown (шифр) |
| `recaptcha` | сигнал challenge, не OTP | | параметр `recaptcha` (токен); результат int 21 повторяет вызов | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | тихая assertion, запущенная сервером (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | типизированный контракт `X/Nv5` (Query / Authenticate / Start) | found |
| доставка через push | сообщение данных FCM типа `RegistrationVerification`, ключ `registration_code` | exist отправляет `push_token` (pref `c2dm_reg_id`) | возвращается как `push_code` в `/v2/code`; собственного токена метода нет | `X/OYW.BMd`, pref `registration_push_notif_code`, `GcmListenerService` | found |
| PIN 2FA | шестизначный PIN, заданный пользователем | режим contact-point `type=1` + `login` для письма сброса | `/v2/security code=` или `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

Серверно-управляемый лист 2.26.41.6 (`RequestServerDrivenOtpCodeBottomSheetFragment`) перечисляет `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`; `second_factor_methods` дополнительно несёт `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). Добавила ли 2.27.2.2 метод сверх раздела 7.1, не проверялось исчерпывающе (`unknown`).

### 7.2 Gating, допустимость и порядок

- Допустимость приходит из `/v2/exist` (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); prefs в `X/O3d` и `X/Nvz`. Серверный порядок хранится в `pref_reg_methods_order` и потребляется по принципу «первый допустимый» через `NlX.A01`; список очищается при успехе (`Nwq.A02`). `found`; логика gating на стороне сервера `inferred`.
- Ожидание по методу, равное null или `"-1"`, убирает этот токен из сохранённого упорядоченного списка (не `silent_auth`); это не флаг отключения (`RequestCodeRepository.A00`).
- Принудительный сервером следующий шаг: `next_method`, `next_method_required` (ответы code и register); резервные переходы клиента после сбоя направляются `flash_disabled`, `sms_required` (`inferred` по reason).
- «Подтвердить другим способом»: `RequestServerDrivenOtpCodeBottomSheetFragment` (extras `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) и `Dynamic2faMethodSelectionBottomSheet` (методы `sms`, `voice`, `flash`, `email_otp`).
- Поля запроса, влияющие на выбор метода: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- AB id выбора метода (десятичные / hex; имена `inferred`, значения по умолчанию и выдаваемые unknown): 21677 `0x54ad` всегда использовать SMS Retriever; 11185 `0x2bb1` / 11186 `0x2bb2` перезапуск retriever / сохранение после kill; 21865 `0x5569` уведомление retriever-inactive; 18099 `0x46b3` flash V2; 8940 `0x22ec` индикатор прогресса flash; 20356 `0x4f84` скрыть verify-another-way на экране flash; 16081 `0x3ed1` flash в IQ восстановления чатов; 41786 `0xa33a` пороги отката flash ▶ voice; 17445 `0x4425` регистрация MO-SMS; 20250 `0x4f1a` MO-SMS на листе; 26036 `0x65b4` исправление ожидания send_sms; 6320 `0x18b0` silent auth принудительно по мобильной сети; 16295 `0x3fa7` silent auth пропускается при выключенной мобильной сети; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` silent auth на листе; 25453 `0x636d` silent auth высокого приоритета при вводе номера; 9810 `0x2652` убрать экран верификации silent-auth; 11092 `0x2b54` автоверификация email; 17577 `0x44a9` новый поток ID-token; 19488 `0x4c20` автоверификация web OTP; 20736 `0x5100` автоверификация invite OTP; 16591 `0x40cf` ранняя проверка клиента passkey; 25565 `0x63dd` отключение discoverable-credential (также gate `cred_token`; один флаг или два — `unknown`); 5732 `0x1664` редизайн 2FA до регистрации; 26215 `0x6667` использовать `/v2/register` для endpoint security; 24763 `0x60bb` обход WAMSYS при регистрации до chatd; 11505 `0x2cf1` / 23390 `0x5b5e` перенос аккаунта; 13141 `0x3355` вторая верификация PN перед восстановлением; 18968 `0x4a18` верификация в фоне; 12965 `0x32a5` обфусцированный аппаратный fingerprint для регистрации. Значения выдаются через `/v2/reg_onboard_abprop` (`ab_key`, `ab_hash`, `exp_cfg`). См. [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Канал верификации не по HTTP (IQ `verify_pn`)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` по chat-соединению (`MessageClient`; транспорт Noise chatd до авторизации не прослежен), код таймаута `0x1bc`; используется для `code_verification_mode` 4 / 5 (второй этап верификации backup-restore, chat-transfer) и при `useEmailPNOtpIq`. Дочерние элементы ответа `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; ошибки `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Проверка: `type="get"` `<verify_pn><code>..</code>`, ответ `code_match`, `guess_wait_time`; ошибки `IQErrorPNOTPStale`. Связанные IQ: `confirm_email` (`context` onboarding / settings), account `<2fa>` get (`TwoFactorXmppMethods`).

### 7.4 2FA, passkey, account defence, перенос аккаунта
| Тема | Поведение | Tier |
|-------|-----------|------|
| 2FA (registration lock) | reason `security_code` в code / register / exist ▶ `VerifyTwoFactorAuth`; `/v2/security` `code`; сброс забытого PIN использует `reset` + `wipe_token` после `wipe_wait` (`wipe_type` offline / full, `reset_method`); prefs `registration_wipe_*`; prefs чекбокса доверенного устройства; dynamic 2FA через `second_factor_methods` (значения `N6H` `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Account defence (перенос аккаунта) | регистрация номера, активного на другом телефоне: reason `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: путь A `/v2/device_logout_send` (`token`; тег лога `device_confirm_send`, класс `X/OhH`), затем опрос `/v2/device_logout_fetch`, на старом телефоне появляется уведомление; путь B второй код по другому каналу через `/v2/code`, отправляется в том же поле `code` / `security_code` (отдельного параметра нет, `inferred`); локальные prefs `AccountDefenceLocalDataRepository_prefs`; экраны старого телефона `OldDeviceMoveAccountNoticeActivity` (extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; тела на проводе inferred |
| Информация до аккаунта в `/v2/exist` | `email` (замаскированный email восстановления), `wa_old_device_name`, `wa_old_eligible`; правило допустимости на стороне сервера; у `possible_migration` (названо в более старом исследовании) нет точного совпадения строки в 2.27.2.2 | found / unknown |
| Связанные пути переноса | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` под флагом), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, требует защищённый keyguard), провайдеры прямой миграции между установками consumer и Business; `RegAccountTransferRequestCodeMutation` (названа в заметках 2.26.36.1) не найдена в 2.27.2.2 | found |
| Passkey | вход: exist `passkey_auth_challenge` / `passkey_credential`; pref стадии `passkey_login_stage` отображается `N5U` в `passkey_login_status` (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); upsell создания после регистрации (11.5) | found |
| Email challenge | `/v2/challenge` `challenge_type` `email_enter` / `email_verify`; экраны `RegisterEmail`, `VerifyEmail` (состояния 39 / 40) | found |

### 7.5 Таймеры, лимиты, разрешения
| Пункт | Значение | Tier |
|------|-------|------|
| Prefs времени окончания повторной отправки | файл `registration.verifyphone.VerifyPhoneNumber` через `X/O1p` (`saveRequestCodeRetryTime`); prefs ожидания `pref_<method>_wait_time` (`X/Nvz`); extras intent `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Движок таймеров | `VerifyPhoneNumber/updateRequestCodeTimers`; повторный тик 5000 мс или 1500 мс; broadcast обновления `com.whatsapp.verifynumber.timer_refresh`; будильник `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| История попыток | JSON `X/NxZ` `{m,t}` в `pref_code_request_attempts`; константы 172800000 (48 ч), 7200000, 900000 мс внутри `VerifyPhoneNumber.A0W` (назначение inferred) | found / inferred |
| Блокировка 2FA | `guess_wait` у `/v2/security`; prefs `code_retry_time`, `cooldown_message_is_too_many`; prefs wipe | found |
| Серверные лимиты (суточные потолки, лестницы) | в клиенте отсутствуют | unknown |
| Разрешения (manifest consumer) | `RECEIVE_SMS` (запрашивается в runtime только для устаревшего приёмника), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; приёмники `SMSRetrieverAppInactiveReceiver` (exported, защищён разрешением GMS `SEND`), `RegRetryVerificationReceiver`; алиас `VerifyOtpDeepLink` для App Links `https://v.whatsapp.com` и `https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Доставка кода через push

`found`: клиент отправляет `push_token` (токен FCM, pref `c2dm_reg_id`) в `/v2/exist`; сервер присылает беззвучное сообщение данных FCM; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) читает ключ карты `registration_code` (и ключи зашифрованной нагрузки `enc_p`, `enc_iv`, `enc_c`, `enc_t`, оборачивают ли они код — unknown) и сохраняет его в pref `registration_push_notif_code` (`X/O52`, `RequestCodeRepository`, `X/OYW`); клиент возвращает его как `push_code` в запросе кода и очищает pref после проверки exist (2.26.36.1). Firebase sender id (номер проекта `293955441834`) и `google_app_id` в `res/values/strings.xml` идентичны в consumer и Business и совпадают с облачным проектом Play Integrity (9.2). Рукопожатие Google check-in / installations / MCS и вариант iOS (APNS `regcode`) относятся к стороннему эталонному клиенту, в этом APK их нет, и они только `inferred`.

---

## 8. Криптография

Байты ключей, соли, дайджесты и публичный ключ сервера не воспроизводятся; каждый назван по классу и полю (или библиотеке и адресу). Все конструкции — статическое чтение; ничего не запускалось и не сравнивалось с capture.

### 8.0 Слои

`found`: L1 запечатывание тела `ENC=` (`X/NrS.A00`: эфемерный X25519, сырой ECDH со статическим ключом сервера, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: ключ подписи AndroidKeyStore, цепочка аттестации X.509); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 пакет ключей (`X/NrP.A00`: идентичность Curve25519 + подписанный prekey XEdDSA + необязательный last-resort prekey ML-KEM-1024); L5 chatd Noise (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + гибриды ML-KEM, HKDF-SHA256; вызовами REST не используется); L6 at rest (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: обёртка AES-GCM в AndroidKeyStore, PBKDF2 + AES-OFB); L7 параметры с секретами (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: конверты AES-GCM, обёрнутые RSA, XEdDSA, непрозрачные blob-ы); L8 нативный двойник (модуль WCR в `libwhatsapp.so`: тот же ключ сервера и те же имена параметров, mbedTLS AES-GCM; роль inferred).

### 8.1 Запечатывание тела `ENC=` (L1)
| Пункт | Значение | Handle | Tier |
|------|-------|--------|------|
| Эфемерная ключевая пара | `EUJ.A01()`, провайдер `"best"` (`OpportunisticCurve25519Provider`: нативный `libcurve25519.so` или Java-резерв), байт типа публичного ключа 5; скаляр из `SHA1PRNG` 32 байта | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Ключ сервера | 32-байтовый статический массив, обёрнутый `E8S(const, type 5)`; значение не записано; те же 32 байта встречаются в `libwhatsapp.so` и `libwasafe.so` и нигде больше в `Libs/` | `X/NJB.A00` | found |
| Согласование / KDF | сырой вывод X25519 (32 B) используется напрямую как ключ AES-256; KDF нет | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Шифр | `AES/GCM/NoPadding`, 128-битный tag, фиксированный нулевой 12-байтовый IV (безопасно только потому, что ключ свежий на каждый запрос), AAD не задан | `NrS.A00`, `MJY.A11` | found; AAD в нативном двойнике unknown |
| Plaintext / вывод | склеенная UTF-8 строка запроса; вывод `eph_pub[1:]` (32 B, байт типа отброшен) `\|\|` шифртекст `\|\|` tag, флаги Base64url 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Нативный двойник | `FUN_00468c18` (VA `0x368c18`, 1636 B) загружает тот же ключ, байт типа 5, нулевой IV, длину tag 16, `eph_pub[1:]` первым, через mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | found |
| Простой резерв | при исключении отправляется простой запрос (3.4 шаг 5) | `NrS` | found |
| Ротация / id ключа | id ключа в запросе нет; график ротации unknown (проанализирована одна сборка) | | unknown |

### 8.2 Key attestation: `H` и `Authorization` (L2)
| Пункт | Значение | Handle | Tier |
|------|-------|--------|------|
| Переключатель по пути | `NfT.sendAttestationPayload`: false только для `/v2/client_log`, `/v2/pre_pn_client_log` | `NJz.A01` | found |
| Главный переключатель | AB `0x78e` (`18X.A07`): выкл ▶ `H` отправляется пустым, `Authorization` нет | `18X` | found |
| Подписываемые данные | blob ENC в Base64url (без `ENC=`) при шифровании, иначе простой запрос | `NrS.A00` ▶ `18X.A08` | found |
| Подпись | `Signature.getInstance(<AB string 0x81b>)`, `initSign(приватный ключ AndroidKeyStore)`; по умолчанию `SHA256withECDSA` в карте значений конфигурации по умолчанию; флаги Base64url 11 | `18X.A08`, `X/07U` | found (по умолчанию) / unknown (живое значение) |
| Алгоритм ключа | AB string `0x81c`, по умолчанию `EC` (есть ветка `RSA` + `PKCS1`); `KeyGenParameterSpec` назначение sign, дайджесты SHA-256 / SHA-512; вызова StrongBox не замечено | `18X.A00` | found |
| Alias | AB string `0x81a` выбирает alias Keystore (статический alias для регистрации, построитель динамического alias с резервным префиксом в других местах); имена не записаны | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = байты публичного статического ключа клиента (те же, что `authkey`); случайные байты (длина AB `0x81e`) только когда payload не передан | `18X.A00`, `Nqv.A00` | found |
| Цепочка | `KeyStore.getCertificateChain(alias)`; DER конкатенируется в обратном порядке индексов; `Authorization` = Base64 флаги 2; кэшируется, переиспользуется при сбое чтения | `18X.A04`, `Nqv.A00` | found |
| Обновление / телеметрия | prefs `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; лог `blacknoise/disbabling device ids att`; теги ошибок `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Валидация на стороне сервера | не определяется со стороны клиента | | unknown |

### 8.3 Генерация и хранение пакета ключей (L4)
| Пункт | Алгоритм / источник | Handle | Tier |
|------|--------------------|--------|------|
| Ключевая пара идентичности | Curve25519 при первом запуске (`EUJ.A01()`), таблица SQLite `identities`; приватный ключ не покидает устройство | `X/0jC.A02`, `X/0ii` | found |
| Registration id | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, отправляется как 4 байта | `0jC.A02` | found |
| Подписанный prekey | `EUJ.A01()`, хранится в `signed_prekeys` (protobuf `D90`); id 3 байта через `E59.A00()` (`SecureRandom.getInstanceStrong()` на API >= 26, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| Подпись подписанного prekey | XEdDSA над 33-байтовым публичным ключом с префиксом типа (`EUJ.A0C` ▶ `1ko.A04`, 64 случайных байта); `libcurve25519.so` экспортирует X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) и sign / verify XEdDSA | `X/EUJ`, `libcurve25519.so` | found |
| Last-resort PQ prekey | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), подписан ключом идентичности над сырыми байтами `KEMPublicKey`; natives в `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`); info-строка PQXDH `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| Одноразовые prekeys | нет ни в одном запросе регистрации | скан `NrP` | found (отсутствие) |
| Пара `authkey` | `18W.A04` ▶ `1ix.A00()` Curve25519; 64-байтовая сериализация хранится обёрнутой в файле prefs `keystore` (`client_static_keypair_enc`, резерв `_pwd_enc`); отправляется только публичная половина | `X/18W`, `X/1ix` | found |
| Нативный двойник | `FUN_0046ae60` (VA `0x36ae60`) строит `e_keytype={5}`, `e_regid` из 4 байт с обменом порядка байтов, `e_skey_id` из 3 байт, gate PQ по трём указателям | `libwhatsapp.so` | found |
| Работает ли нативный двойник на Android? | gate `O52.A0h` (false ▶ `/wamsys`); значение по умолчанию unknown | | found (направление) / unknown |

### 8.4 `token` (L3)
| Шаг | Поведение | Tier |
|------|-----------|------|
| Входы | имя пакета (`Context.getPackageName()`), ресурс, упакованный в APK, сертификат подписи, дайджест `classes.dex` и национальный номер | found |
| Конструкция | ключ выводится через `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` из имени пакета и упакованного ресурса с фиксированной солью (`X/NJ9.A00`, Business `X/Fh6.A00`; значение не записано); `HMACSHA1` над байтами сертификата, дайджестом dex (резерв null) и номером | found |
| Вывод | `Base64.encodeToString(mac, 2)` (стандартный алфавит, с padding, без переноса); простой строковый параметр | found |
| Вызывающие | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Зависимость от сборки | зависит от имени пакета, сертификата подписи, дайджеста dex и упакованного ресурса: значение для каждой сборки; токены Business отличаются, потому что отличается имя пакета | inferred |
| Что проверяет сервер | | unknown |

Остальные константы рецепта (число итераций, размер ключа, id ресурсов, соль) намеренно здесь не публикуются.

### 8.5 Случайность

`found`: скаляры Curve25519 (эфемерный ENC, идентичность, подписанный prekey, статический / эфемерный Noise) берутся из `SHA1PRNG` 32 байта ▶ нативный `generatePrivateKey`; nonce XEdDSA `getRandom(64)`; registration id и начальные id prekey `SHA1PRNG.nextInt`; id подписанного prekey `SecureRandom.getInstanceStrong()` (API >= 26); 20-байтовые секреты (`backup_token`, `id`) `KeyGenerator "AES"` 160 бит (`00P.A0I`); соли / IV at-rest `00P.A0J(n)`; IV GCM `#PWD_WA:11` 12 случайных байт (`18Y`); `fdid`, `access_session_id` случайные UUID (`X/1d3`, `X/0v5`). Энтропия генерации ключей ML-KEM внутри JNI: `unknown`.

### 8.6 Параметры с секретами и локальные форматы токенов
| Пункт | Поведение | Tier |
|------|-----------|------|
| Конверт пароля `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; blob = AES-GCM, обёрнутый RSA (`RSA/ECB/PKCS1Padding`, 12-байтовый IV, tag перед шифртекстом), флаги Base64url 11; производится `H33.A01` / `A4l`; серверный ключ RSA получается через GraphQL `WaPasswordEncryptionKeyQuery` (`wa_password_encryption_key`, `CanonicalPasswordService`) и используется `O52.A0L` (`encryptRegistrationPassword`) | found |
| Вариант `#PWD_WAFFLE:12` | без поля IV; нулевой 16-байтовый IV, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| blob `/v2/wfs` | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, проверка модуля RSA >= 4096 бит; JSON называет алгоритм `rsa2048`, расхождение не объяснено); ключи JSON `foa_authproof`, `wa_ac_ent_enc_pw`; параметры `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (XEdDSA ключом идентичности; порядок конкатенации inferred), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| FeO2 autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); содержимое verifier непрозрачно | found / unknown |
| Файл `backup_token` | v1 / v2 LRU записей по телефонам `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; хранит `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store | found |

### 8.7 Noise chatd после регистрации (L5, контекст)

Регистрация по REST — не Noise. Java-сокет Noise (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) — это более поздний транспорт chatd, и он использует пару `authkey` как статический ключ (`inferred`). Подробности: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Пункт | Значение | Tier |
|------|-------|------|
| Паттерны | таблица из 12 записей, включая `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback и гибриды ML-KEM (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`); имена > 32 B хешируются SHA-256, XX/IK дополняются нулями до 32 B | found |
| Prologue / intro | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) подмешивается как prologue и пишется первым (`X/1jx.A04`); необязательный заголовок edge-routing `45 44 00 01` + 3-байтовая длина + routing info (pref `routing_info`, Base64 флаги 3) | found |
| Симметричное состояние | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AES-GCM с AAD = текущий хеш, nonce = 4 нулевых байта + 8-байтовый BE-счётчик | found |
| Сообщения | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; поля `ClientHello` ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; enum `pqMode` 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Аутентификация сервера | расшифрованный `ServerHello.payload` разбирается как `CertChain` (leaf, intermediate); проверки issuer / serial; закреплённый корень `WhatsAppLongTerm1` (`X/2BZ`); изученные статические ключи сервера (и PQ static) в prefs `server_static_public`, `server_static_pq_public` | found |
| Побайтовый график против capture | не выполнялось | unknown |

---

## 9. Идентичность устройства, аттестация и integrity-входы

### 9.1 Идентификаторы и постоянное состояние («то же устройство» для сервера)
| Состояние | Хранилище | Время жизни | Tier |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | prefs через `X/08H` | пока данные не очищены | found |
| `fid` (`phoneyid_id` + `\|` + timestamp) | prefs (`X/Jar.B46`) | то же | found |
| `expid` (`perf_device_id`) | prefs (`X/0x8`); UUID типа 3 от `ANDROID_ID`, поэтому восстанавливается на том же устройстве | то же | found |
| `access_session_id` | prefs (`0DE.A09`), ленивый случайный UUID | сессия; `resetSessionId` | found |
| токен восстановления `id` | файл `rc2`, ключ на номер | переживает восстановление только если файл сохранён | found |
| `backup_token`, `foa_backup_token` | prefs + Block Store + файлы `*_v2` | Block Store может пережить переустановку на том же аккаунте Google | found |
| статическая пара Noise `authkey` | prefs, обёрнутые AndroidKeyStore | устройство | found |
| Канал релиза `rc` | enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; эта сборка отправляет BETA (1); Business `1ci/1cj` BETA 1 | сборка | found |

### 9.2 Play Integrity (`gpia`) и связанное
| Пункт | Деталь | Tier |
|------|--------|------|
| API | Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request) в `GpiaLowLatencyClient`; константа номера облачного проекта `0x44711c14aa` (десятичное 293955441834); prefs учёта prepare / trigger `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| Хеш запроса / nonce | Base64 (флаги 3) байтов публичного ключа `authkey`, через `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` | found |
| Параметр | `gpia` = UTF-8 байты строки из класса со строковым шифрованием `registration/core/integritysignals/F43FA254595FE297CBAE8` через корутину `Cbd`; gate AB `0xea9`; нет токена ▶ параметр опускается; преобразование токена в параметр unknown | found / unknown |
| Enum use-case `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; enum вызывающего `N5n` {REGISTRATION, APPEAL} | found |
| Только exist апелляции бана | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); литерал `_gp`, названный в более старых заметках, не имеет совпадения в Java, но есть в нативной таблице строк | found |
| Нативное | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), классический Play Integrity через JNI, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), периодический integrity (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (имена) / unknown (раскладка) |

Подробности стека integrity: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). Применение на сервере `unknown`.

### 9.3 Телефония, SIM и сигналы окружения

Параметры телефонии и состояния устройства (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) сведены в таблицу в 5.5. Привязка SIM: тег лога `SIMBIND` в `performSameDeviceCheck`, `sim_check` из ответа AB-prop, `sim_binding_warning` из register, prefs `pref_cached_sim_status`, `CheckIfReinstalledTask`, воронка `reg_sim_binding_passed` (литералы `found`; механизм `inferred`).

### 9.4 Сигналы WASafe / WAFFLE и прочие проверки
| Пункт | Деталь | Tier |
|------|--------|------|
| `libwasafe.so` | экспортирует `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (1092 B по `0x103bf4`, декодирует 14 обфусцированных имён, ставит коды статуса `0x564d01..0a`), `WASafeStatus`, `WASafeSignalsCreate` (1848 B по `0x104058`, 17 декодированных путей, 13 проб `stat()`) | found (структура) / unknown (имена, семантика) |
| `libwasafedeps.so` | 8 экспортов `WASafeDepsCrypto*` (установка публичного ключа сервера, шифрование Base64); тот же рецепт, что L1 (`inferred`) | found / inferred |
| Достижение регистрации | селектор `jvidispatchOOO` `0x10` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release через dlsym; ключи итоговой карты unknown | found / unknown |
| Локальный фильтр входов | `X/Mxs.A2y()` (AB `0x1f0a`) читает `Settings.Global adb_enabled`; параметр на проводе — int `Settings.Global`, обфусцированный в runtime (AB `0x1f3f`) | found / inferred |
| Пробы root / эмулятора | `00P.A0H` (`test-keys`, пути `su`) существует; ключа root / эмулятора в наборе параметров exist / code / register нет; событие WAM `WamAndroidRootedDeviceCheck` существует | found (отсутствие в параметрах) |
| Прочее | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), аттестация passkey через Credential Manager (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), JWT code transparency App Bundle ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Ошибки, rate limit и anti-abuse (с точки зрения клиента)

Документируется только вид со стороны клиента. Пороги, окна, скоринг и серверное значение любого reason — `unknown`. Строки описывают, что клиент показывает и сохраняет.

### 10.1 Симптом / причина / реакция клиента
| Симптом (на проводе) | Причина (насколько показывает клиент) | Реакция клиента | Tier |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, код 12) / 403 (`blocked`, код 2) | отображение на транспортном уровне `Nok.A00(I)` | не повторяется, выводится как ошибка / блок | found |
| HTTP 429 (`too_many`, 9), 5xx, таймауты, ошибки IO | транспорт | повтор до 4 попыток на повторяемых endpoint-ах, backoff `rand*(n^2-1)*4 s` с потолком 60 с, затем провайдеры fronting | found |
| `too_recent` (`/v2/code`, exist) | код запрошен слишком недавно для метода | диалог, обратный отсчёт от `retry_after`; статус exist 11 также планирует будильник `REGISTRATION_RETRY` | found |
| `too_many` | слишком много запросов для одного метода | метод блокируется, предлагается другой метод (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | все методы исчерпаны | все методы заблокированы, воронка `verify-tma`, pref `pref_fail_too_many_attempts`, предложение обратиться в поддержку | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | неверные или слишком быстрые вводы кода | блокировка до `guess_wait` / `retry_after`; воронка `verify-tmg` | found |
| `mismatch` / `incorrect` | неверный код | сообщение о неверном коде; пауза от `retry_after`, по умолчанию 60000 мс, если не разбирается | found |
| `stale` / `missing` | код устарел / отсутствует | «код отправлен слишком давно», запросить снова | found |
| `temporarily_unavailable`, `provider_timeout` | временный сбой сервера / провайдера | диалог с обратным отсчётом, таймер повтора | found |
| `provider_unroutable`, `no_routes` | нет маршрута для метода / номера | диалог `noRouteSms` / `noRouteVoice`, переход на voice или другой метод | found |
| `flash_disabled` | flash-звонок недоступен | переход на voice | found |
| `next_method` / `next_method_required` | сервер направляет на другой метод | переключение на следующий токен `fallback_methods` | found |
| `sms_required` (register) | нужно использовать SMS | запрос SMS OTP (состояние 4) | found |
| `send_sms` / `waiting_for_sms` | требуется / ожидается исходящее SMS | `SendSmsToWa` (состояния 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | клиент слишком старый; отклонён `token` / пакет ключей (inferred по именам) | диалог `version_upgrade`; лог `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | номер или устройство заблокированы | S10 + `BanAppealActivity`, когда присутствуют токен апелляции и числовой тип нарушения (`VerifyPhoneNumber.A1f`), иначе диалог бана (`O4x.A09/A0A/A0B`) или `custom_block_screen`; временный и постоянный на этом слое не различаются | found / unknown |
| `security_code` | установлен registration lock | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | account defence | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | требуется challenge | повтор recaptcha (результат 21) или email challenge (S39 / S40) | found |
| `consent*`, `app_store_age` | барьер возраста / consent | семейство `ConsentFlowActivity`, `/v2/consent` | found |

### 10.2 Сохранение лимитов на стороне клиента
| Пункт | Деталь | Tier |
|------|--------|------|
| Флаги сбоя | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Журнал попыток | `pref_code_request_attempts` (`{m,t}`, окно 48 ч) | found / inferred |
| Будильник повтора | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; pref `reg_retry_verification_timer_scheduled`; повторное вовлечение `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| Блокировка 2FA | `VerifyTwoFactorAuth.A09` классифицирует состояние сброса (метки `NOT_ALLOWED`, 0-7 дней, 7-30 дней, более 30 дней; пороги inferred по меткам) по `registration_wipe_type`, `_wait`, `_expiry`, `_server_time` | found / inferred |
| Сигналы ожидания на проводе | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; единицы inferred как секунды, серверные пороги unknown | found / unknown |

### 10.3 Сбои первого входа в chatd после `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` становится `LoginFailureException(type, serverCode)`; поля на `X/1pO` включают `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType`.

Отображение (`found`): 402 ▶ промежуточный 13 (подкод 106), 14 (107), 15 (109), иначе 2, переписывается в 17 / 18 для юрисдикции `ID` (`0fh.A0M`), атрибуты `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

Ветки обработчика (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (строки `found`; серверное значение inferred).

### 10.4 Апелляция бана и повторное использование exist

`BanAppealExistRequester` отправляет `/v2/exist` с `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, пакет ключей; предусловия логируются (`no key bundle`, `attestation preparation failed`); сигналы от `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`; UI `BanAppealActivity` (extras `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), статусы `BanAppealRepository` `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (не перепроверялась на 2.27.2.2). `found`; см. [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Прочие AB id и телеметрия

AB id, замеченные в коде регистрации с неизвестными именами или эффектами: 42669 `0xa6ad` бюджет повторов на неповторяемых endpoint-ах; 26242 `0x6682` QPL для endpoint-ов reg; 24686 `0x606e` иконка поддержки; 17577 `0x44a9`; 16644 `0x4104` int-конфиг (повторы discoverable-credential, inferred); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, читатель не найден). Id `0xddc` (3548) в парсере `/v2/code` — это `"ok".hashCode()`, а не AB prop (`found`).

События WAM (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Воронки: `/v2/client_log`, `/v2/pre_pn_client_log`, in-app логгер воронки `X/ORn`, маркеры QPL `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. См. [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. После регистрации

### 11.1 Временная шкала клиента (порядок по рёбрам вызовов и строкам логов; смежность `inferred`)
| Шаг | Триггер | Действие клиента | Handle | Tier |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; режимы 4 / 5 пропускают запись состояния | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | обновить backup token для нового аккаунта (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), создать verifier autoconf, если метод известен | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | требует и JID `login`, и `lid` (иначе `IllegalStateException`); сохраняет `registration_jid`, `registration_lid` (события-аномалии `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | запуск пассивного режима (`RegistrationManager.A0H`, pref `passive_connection_started`), отмена будильника `REGISTRATION_RETRY`, очистка файла `login_failed`; `Nwq.A02` очищает таймеры по методам и `pref_reg_methods_order` | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | следующая стадия из серверного списка `pending` через `0tB.A00(list)`: содержит `username` ▶ состояние 56, иначе 2; `passkey` откладывается | `X/0tB` | found |
| 6 | диалог завершён (`VerifyPhoneNumber.A17`) | получить upsell-ы quick-promotion (pref `pref_has_fetched_qp_upsell`), проверка раннего upsell passkey, ожидание онлайн AB props с таймаутом (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | стадия 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) или `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | пометить `reg_sim_binding_passed`; поиск бэкапов Google / локальных; валидация push name (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); необязательное фото (источники emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | upsell-ы (11.4), праймеры разрешений, Home | `RegisterNameManager.A03/A04` | found |
| 10 | инициализатор | `RegistrationInitializer.runInternal` (11.2), ставит `registration_state` 3 | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exported, signature-разрешение `REGISTRATION`) не является триггером онбординга; его строки относятся к случаю SMB / совместной установки (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (consumer `X/OhN`)

Синхронизация контактов (`contact_sync_start`, `last_contact_full_sync`); проверка готовности БД и восстановление сообщений; переход в активный режим (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/>`); обновление списков рассылки и платежей; предзагрузка фото; синхронизация email (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-props `fetch_app_version`; ожидающий отчёт о завершении регистрации (prefs `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verified; `registration_initialized_time`; multi-device opt-in (`MDOptInInitializer/forceOptIn`); данные WFS / NTA из prefs `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id`; gates PAA / PMTA. `found`; значения частично inferred.

### 11.3 Сохраняемое состояние auth и аккаунта (только имена)
| Пункт | Хранилище | Tier |
|------|-------|------|
| JID / LID / cc / национальный номер | prefs `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, timestamps | prefs запуска; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge routing | pref `routing_info` (Base64) из `edge_routing_info`, воспроизводится перед intro Noise, лимит 256 байт (`X/1jz`) | found |
| Статическая пара Noise («authkey») | файл prefs `keystore` (обёрнут AndroidKeyStore), ротация `X/OYR` (`AuthkeyRotationManager`, форма SetAuthkeyIq unknown) | found |
| PIN 2FA | prefs `two_factor_auth_code`, `two_factor_auth_using_encryption` (шифр unknown), prefs напоминаний | found |
| Доверенное устройство, информация wipe | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Кэши passkey | prefs `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; файл корневого ключа PRF `prf_derived_root_key.key`, обёрнутый ключом Android KeyStore | found |

Раскладка prefs корня данных приложения: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 Первый вход в chatd и upsell-ы

Сборка `ClientPayload` (провайдеры `X/1ae`; параметры подключения `1ac` из `X/1Tr.A07` / `X/0fh`); номера полей — это поля `ClientPayload`, значения указаны только по источнику:

| Провайдер | Устанавливает | Источник | Tier |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (uint64 от user-части JID; может быть LID: лог «using lid for login», `product`=20 `WHATSAPP_LID`=4) | JID входа в `1ac.A04` | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | состояние соединения | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 только если `registration_device_id` > 0; `devicePairingData`=19 только на пути companion | сопряжение companion | found / inferred (primary) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (резерв mcc / mnc `000`) | информация об устройстве | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | состояние соединения / приложения | found |
| Java-setter нет | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | нативное заполнение unknown | found (отсутствие) / unknown |

Транспорт: заголовок edge `45 44 00 01` + 3-байтовая длина + blob маршрутизации, затем `57 41 06 03`; Noise XX с необязательным гибридом ML-KEM-512 (TLV длина публичного ключа 800); `CertChain` сервера проверяется по `WhatsAppLongTerm1` (8.7). Менеджер пассивного режима `X/1TM`, `X/F6n` (статистика give-up / stuck). `found`.

Upsell-ы первого запуска (порядок как подключено, `found`): ранний upsell passkey сразу после верификации (`passkey_reg_early_upsell_shown`; причины недопустимости `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); upsell email (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, пропускается, если был показан upsell passkey); upsell backup-token (`BackupTokenEducationScreen`; шаблоны QP `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); поздний upsell passkey (`passkey_reg_late_upsell_shown_with_education`); upsell пароля (`PasswordUpsellEligibility`); праймеры разрешений и уведомлений (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 Поверхность IQ и MEX после регистрации

Все IQ идут по chatd. Имя транспорта MEX `whatsapp-android-mex`; doc_id из персистентного каталога id 2.27.2.2; формы ответов за пределами залогированных имён полей `unknown`; ни один doc_id не `tested`. Словарь stanza: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Операция / IQ | Назначение | Примечания / doc_id | Tier |
|---------|---------|---------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | выход из / вход в пассивный режим | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | загрузка prekey: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, пакет PQ (`pq_list`, `pq_last_resort_key`; лог `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | чтение / установка PIN 2FA и email восстановления | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | подтверждение email аккаунта | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | загрузка backup token | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | только Business | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | состояние 2FA / методов | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | выход primary / login-back (состояния 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | username (состояние 56; поток inferred); см. [WA_USERNAME.md](WA_USERNAME.md) | | found |

Прочие операции области регистрации (пароль, passkey, доверенное устройство, upsell, возраст, WAMO, токен ACS) — в 14.2.

### 11.6 Двухэтапная верификация, пароль, multi-device, бэкап

PIN 2FA (`two_factor_auth_code`) устанавливается после регистрации в настройках (`SettingsTwoFactorAuthActivity`); во время регистрации PIN проверяется через `/v2/security` или `/v2/register`. Пароль: (a) конверт `#PWD_WA:11` с серверным ключом RSA (8.6), (b) канонический пароль Meta через `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`, (c) конечные автоматы OPAQUE aPAKE в `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`; связь с мутациями пароля не доказана). Обновление PIN до пароля через `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. Доверенное устройство: prefs чекбокса; снятие доверия с `REREG` при повторной регистрации.

`RestoreFromBackupActivity` (второй этап верификации состояние 24 ▶ `code_verification_mode` 4 через IQ `verify_pn`), запросы ключа зашифрованного бэкапа, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (миграция между родственными приложениями), chat transfer (`ChatTransferActivity` ▶ состояния 38 / 25 / 49 / 7), восстановление бэкапа контактов (`ContactsBackupRestoreManager`). Регистрация primary не отправляет `devicePairingData`; сопряжение linked-device — отдельный поток ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` как отмечено.

---

## 12. Отличия Business (w4b)

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) использует тот же протокол, таблицу endpoint-ов и switch состояний `Main` с другими id классов (`found`; сопоставлять по handle).

| Роль | Consumer | Business |
|------|----------|----------|
| Таблица endpoint-ов / построитель запроса / построитель тела / пакет ключей | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (те же 16 путей, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Фасад / HTTP-клиент / конфиг endpoint-ов | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (таблица алиасов `X/Fiz`) |
| Аттестация / хранилище ключей / карта reason / класс token | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| Таблица URL / обёртка Tigon / silent auth / запускатель состояния роутера | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, клиент Gpia | `smali_classes12` | `smali_classes9` (44389 строк), `smali_classes17` |

| Тема | Поведение Business | Tier |
|-------|--------------------|------|
| Хосты, pins, файл fronting | отличий нет; у `Fhx` те же 15 строк; `domain_fronting_providers.tsv` и network security config идентичны | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | имя пакета `com.whatsapp.w4b` и собственный упакованный ресурс входят в вход HMAC, поэтому токены отличаются от consumer | found |
| `vname` | protobuf сертификата verified-name как параметр Base64url в `/v2/register`; логи `verifyCode/vname-attached` / `vname-absent` | found |
| Reasons | `limited_release` (26) имеет отдельные обработчики Business (`onVerifyGenericCodeErrorLimitedRelease`, статус exist «limited-release»); `biz_not_allowed` (25) в обеих картах; один дополнительный литерал `send_sms` на стороне разбора | found |
| Отличия фасада | нет строк `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e`, нет отдельного `verifySecurityCodeViaRegister` (размещение в другом месте unknown) | found / inferred |
| Дополнительные activity | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, создание профиля SMB в `registration/smb/profilecreation/*` | found |
| `RegisterName` / EULA | шаги профиля SMB (название бизнеса, категория, адрес, описание), `ProfilePhotoReminderManager`; ссылки на ToS и политику конфиденциальности Business | found |
| Прямая миграция из consumer | Business запрашивает через IPC родственного приложения (`MigrationRequesterBroadcastReceiver`, content providers; в manifest consumer есть `MigrationContentProvider`, в Business нет); extra `is_from_direct_migration_flow` | found |
| После регистрации | `RegistrationInitializer` `X/Gtx` устанавливает бизнес-профиль `w:biz` (v=3) и рассылает `com.whatsapp.SMBRegistrationCompleted` (extra `jid`); сосуществование (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Поведение сервера для Business | статически не наблюдается | unknown |

См. также [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Нативный слой (JNI, библиотеки, ключевые функции)

Адреса — виртуальные адреса Ghidra в `libwhatsapp.so` 2.27.2.2 (8 601 656 байт).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Даже на пути Kotlin нативная библиотека задействуется: `O52.A0v` запускает `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`), а `O52.A0W` подмешивает карту нативных сигналов. Значение по умолчанию флагов-селекторов `unknown`.

| Библиотека | Роль в регистрации | Tier |
|---------|----------------------|------|
| `libwhatsapp.so` (24 944 дампнутые функции) | таблица JNI (49 natives), движок WCR (WhatsAppCoreRegistration), GPIA, integrity-пробы, таблица строк, mbedTLS AES-GCM, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | контейнеры MCF / MCI, API base64 и строк; строки ML-KEM / Noise; логики регистрации нет | found / inferred |
| `libcurve25519.so` | natives `NativeCurve25519Provider` X25519 / XEdDSA / VOPRF | found |
| `libwasafe.so`, `libwasafedeps.so` | сигналы WASafe, WAFFLE ECIES (`WASafeDepsCrypto*`), вызываются через dlsym из `libwhatsapp.so` | found |
| `librust.so` | строки клиента OPAQUE / vesta, `jni_registration` (не связанный JNI-крейт); кода endpoint-ов регистрации нет | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | использования в регистрации не найдено | found (отсутствие) |
| `libSecureComponent.so` (split consumer), `libdgw-tigon-service.so` | не исследовались / роль по имени | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) имеет 97 методов: 49 `static native jvidispatch<sig>` (Java ▶ C, первый аргумент int/long — селектор; регистрируются через `RegisterNatives`, VA заглушек `0x444080..0x44ed20`) и 48 Java-статиков, из них 30 `jnidispatch<sig>` — upcalls, ищутся по имени. `X/0fP` (колбэки AndroidRegistration) пуст; результаты приходят через `X/NAr` / `X/Mz4`. Java-класс задачи блокируется на `CountDownLatch.await(60000 ms)` (`found`).

| Семейство JNI / селектор (VA заглушки) | Java-задача / вызывающий | Нативный запрос | Tier |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, класс integrity-signals | инициализация менеджера WCR (`0x4710d8`, `0x451a74`); сохранение тройки PQ last-resort prekey; карта нативных сигналов устройства / integrity (`FUN_004579f4`); генерация параметра GPIA (`0x4642d0`) | found |

Upcalls результатов: `NAr.A00` лог pre_pn, `A01` лог client, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (самый большой), `A0A` code, `A0B` register (включая `coexProducts`), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; роли селекторов 1 и 8-0xb inferred).

| VA | Имя (восстановленное) | Функция | Tier |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | загружает registration id, prekey идентичности / подписанный, auth key | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | хост + путь из таблицы строк; постановка в очередь MCI; POST с телом `ENC=<enc>` и `&H=`, когда установлен бит 0 флага (флаг 0 для abprop, client_log, pre_pn log); percent-кодированные склейки | found |
| `0x468c18` | `WCREncryptQuery` | эфемерный X25519, ECDH со встроенным 32-байтовым ключом, AES-GCM (`0x489f44`), URL-safe Base64 | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; пакет ключей; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | парсеры status / типа входа / ответа / reason / полей бана / имён методов / `second_factor_methods` | набор status {`ok`, `sent`, `fail`, `attached`, `verified`}; тип входа {`new`, `existing`}; 14 имён методов (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); парсер reason имеет 49 значений | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | подмена fronting `{PATH}` / `{QS}`; повтор при HTTP >= 500 / ошибке, резервный хост `vx.whatsapp.net`; максимум попыток и backoff не декодированы | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | расшифровка таблицы строк; примитив X25519 | found (имя inferred) |

Нативный словарь status и reason сверх Kotlin-моста: status `verified`, метод `captcha`, reasons `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint`, и ключи `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (форма списка устройств ICDC, по-видимому для неиспользуемого пути; `found` как принадлежность к набору, интерпретация inferred).

Зашифрованная нативная таблица строк: `FUN_00488578(idx)` расшифровывает запись `idx` таблицы из 104 записей (AES-128-ECB через mbedTLS, ключ хранится рядом с каждой записью; обфускация, а не секретность, `inferred`). Декодированные классы (`found`): пути endpoint-ов (все 16 Java-путей, кроме `/v2/invite_preview`; `/v2/acverify*` ни в одном), `https://v.whatsapp.net`, `ENC`, `H`; записи без найденного загрузчика в дампе (достижимость `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, три хоста `reg-e2ee` семейства Meta; транспорт телеметрии WAM (не регистрация); пути проб root / эмулятора / monkey; проба хеша APK; ключи integrity-сигналов (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

Карта нативных сигналов (`OOO` sel 0x10, `FUN_004579f4`) собирает копии сигналов Google (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), automation / boot id, пробы `su` / эмулятора, хеши библиотек и приложения, хеши загруженных библиотек и `em` из WASafe (под gating булевых значений конфигурации WAJ). Значения не интерпретируются; какие ключи доходят до запросов `/v2/*` — `unknown`. Атрибуты запроса GPIA: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Нативная криптография: тот же закреплённый ключ сервера и раскладка, что в 8.1; Curve25519 / XEdDSA через `libcurve25519.so` и mbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`); prekey ML-KEM-1024 через `KEMKeyPair.generateNative` (`0x2e6e0c`); конечные автоматы OPAQUE (`WESOpaqueClient*`) в `libwhatsapp.so` / `librust.so`. Нативного рукопожатия Noise для вызовов REST регистрации не существует. Находки по библиотекам: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Поверхность до регистрации

### 14.1 Поверхности и deep links
| Поверхность | Когда работает / сеть | Handle | Tier |
|---------|----------------------|--------|------|
| Разбор install-referrer | первый запуск после установки из Play; сети нет | `X/JyD` (Business `X/GtI`) | found |
| Deep links в регистрацию | ссылка из браузера / SMS / Instagram; сети нет до `/v2/exist` | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / конфиденциальность | состояние 0; при принятии сети нет (`tos_version` добавляется в последующие запросы) | `EULA`, `X/Nlw` | found |
| Ввод и валидация телефона | состояние 1; `/v2/exist` после валидации | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| AB props до chatd | вокруг exist, ежедневно; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Превью приглашения в группу | ссылка-приглашение при чистой установке; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Consent / возраст | exist или code возвращает состояние consent; `/v2/consent` + возрастные операции MEX | bridge `A06/A09/A0V`, `dobverification/*` | found |
| Сетевой резерв | сбой HTTP / соединения; хосты fronting, `g-fallback`, пользовательский proxy | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep links (`found`): алиас App Links `com.whatsapp.VerifyOtpDeepLink` для `https://v.whatsapp.com` и `https://b.whatsapp.com` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (6-значный код ▶ pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (query `sc`, 10 алфавитно-цифровых ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (query `ubc`, 6 цифр ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); настройка proxy, код chat-transfer, ссылки code-linking и download-attribution. Ключи install-referrer включают `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (backup token), ключи username-claim. Прочие фильтры: `WhatsAppVpcEntryActivity` (родительское согласие), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; приёмники повторного вовлечения `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Подробности: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Определение страны и валидация: `res/raw/countries.tsv` (243 строки x 24 колонки; код ISO, код вызова, список MCC, допустимые длины, trunk-префиксы, группы форматов, колонка региона ToS `row` / `eu`, используемая в решении об advertising-id); валидаторы `X/JRK.A00(cc, number)` (Business `X/GOM`) со встроенной в DEX копией libphonenumber; страна по умолчанию из SIM; диалог подтверждения номера перед `/v2/exist` (`found`). EULA: ссылки на конфиденциальность / условия, региональный текст, проверка часов (`EULA/clock-wrong`). Смена номера: `ChangeNumberOverview` ▶ `ChangeNumber`, `old_phone_number` в последующих вызовах, экраны уведомления контактов, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, stanza уведомления unknown). Удаление аккаунта: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; формат ответа unknown), состояние холодного старта 6. Забытый PIN: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, ожидание из `wipe_wait`, сброс `/v2/security` с `wipe_token`. Истечение сборки: статическая `Roadblocks/regularExpirationDate` (`X/0A7`) 2027-02-01 для consumer, переопределяется присланным сервером `software_forced_expiration`; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 Операции `w:mex` вокруг регистрации (doc_id как в research archive)

Pando persisted queries через `WaMexCallBuilder`; схема `whatsapp-android-mex` (операции www: `whatsapp-android-www`); doc_id — значения каталога Android для 2.27.2.2 (`found`, сверено с каталогом 2.26.49.6). Переменные, помеченные «(source)», взяты только из исходников стороннего клиента; вложенные поля ответов `unknown`; ничего не `tested`. Мутации сохранили свой doc_id от старых значений источника до 2.27.2.2; запросы ротировались. Полный каталог и история ротации: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Операция | doc_id (2.27.2.2) | Переменные / корень ответа | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | нет; `xwa2_has_password` (значение источника `25379221318423478` устарело) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | нет; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 локальной строки), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | нет; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (более старые значения источника устарели) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (плюс `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); место вызова `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (старых имён в smali нет: inferred) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; нет (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | unknown (место вызова есть только у последней) | found (1 из 3) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | нет (поля допустимости NTA) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | нет / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (семейство токена ACS) | found |
| `WWWTriggerAcountRecovery` (написание как у WhatsApp) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (приложение, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) раздел 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; место вызова `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown; новая в 2.27.2.2 (нет в каталоге 49.6), строка smali в `X/5OF`; связь с регистрацией inferred по имени | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | unknown | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | код приглашения из referrer | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + телеметрия слота SIM (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lids); `platform`, `release_channel`, `url`; нет (ссылок из классов регистрации нет) | found |

ID только из стороннего источника (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`) не встречаются ни в одном первичном каталоге и отсутствуют в 2.27.2.2; тот же источник жёстко зашивает для `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` другие id, чем значения Android `29166244983007672`, `29369474772663779`, `29124469490552615` (третье отличное значение на сборку, поэтому объяснение «WA Web против Android» не подтверждается). `CreateEnforcementAppeal` и операции контактов (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Изменения относительно 2.26.36.1 / 2.26.49.6
| # | Дельта | Направление | Tier |
|---|-------|-----------|------|
| 1 | 16 путей `/v2/*` + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` отсутствуют (также в 49.6); подтверждение account-defence через `/v2/device_logout_send` / `_fetch`; `reg_onboard_abprop` — предзагрузка AB (ранее отображалась неверно); `/v2/wfs` и `/v2/invite_preview` присутствуют (`invite_preview` добавлен в 49.6) | исправлено | found |
| 2 | Тело `ENC=` (+ `&H=` + `Authorization`); карта политик по endpoint-ам `NJz` / `NfT`; Kotlin-клиент повторов со стратегиями fronting и квадратичным backoff (в 36.1 было «экспоненциальный») | новая документация | found |
| 3 | Пакет ключей в каждом запросе моста, кроме `pre_pn_client_log` (36.1: только register); `e_pq_last_resort_{id,val,sig}` только когда присутствуют все три (добавлено в 49.6); `e_keytype` `{5}` перечитан | исправлено | found |
| 4 | Вход пароля для `token` = имя пакета + упакованный ресурс (36.1: только ресурс) | исправлено | found |
| 5 | `expid` = сохраняемый `perf_device_id` (36.1: случайный на запрос); `fdid` = случайный UUID `phoneid_id`; `fid` = `phoneyid_id\|ts` | исправлено | found |
| 6 | Ответ `type`: `new` / `existing`; `login` вместо `new_jid`; status `verified` только в нативном парсере | исправлено | found |
| 8 | Новые параметры относительно базы: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, блок телеметрии SIM / устройства, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | новое | found |
| 9 | Пакет UI реструктурирован в `app/`, `verification/`, `core/`, `ui/task/` (`com.whatsapp.registration.ui.task`, простые имена; 36.1: `p152ui/task`); новые `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, классы upsell passkey / password / QP | структурно | found |
| 10 | Выбор метода управляется сервером (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); 15+ токенов против sms / voice / flash / wa_old | расширено | found |
| 11 | Буквы моста переупорядочены относительно 36.1; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` отсутствуют | таблица 36.1 устарела | found |
| 12 | Жизненный цикл LID (`RegistrationManager/lid-lifecycle/*`): после register нужны и `login`, и `lid`; username в chatd может быть LID | новое | found |
| 13 | Таблица из 12 паттернов Noise не изменилась; prologue `57 41 06 03` прочитан в `X/1jx.A04` (более ранние источники research archive расходились между `[5,2]` и `[5,3]`); заголовок edge `45 44 00 01` | уточнено | found |
| 15 | Новая операция `w:mex` `GetAccountEmailStateQuery`; из doc_id области регистрации снова ротировался только `SuggestedContactsV2` | новое | found |
| 16 | Business 2.27.2.2 прочитан для моста, пакета ключей, push-строк и поведения (раздел 12); статическое истечение сборки 2027-02-01 | новое | found |

Хосты не изменились (`v.whatsapp.net`); более ранние деревья 2.20 / 2.23 содержали полные URL с XOR для 4 endpoint-ов, 2.24+ базу + относительные пути, 2.25 добавила `rupload.facebook.com` (история). Число классов пакета регистрации: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Карта id классов между сборками (по handle): таблица endpoint-ов `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); помощник пакета ключей `X/NrP` / `X/LVl` / `C40430HnC`; таблица Noise `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); таблица URL `X/0qC` (`X/0pz`); карта DNS `X/WCo`; token `X/NVz` (`X/Ftd`); истечение `X/0A7` (`X/09v`). История версий между сборками: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Unknowns и открытые вопросы
| # | Пункт | Почему unknown |
|---|------|-------------|
| U1 | Поведение сервера каждого endpoint: обязательные и необязательные параметры, эффект пропуска, семантика status / reason сверх строк клиента, значения rate limit, лестницы ожидания, потолки; использование на сервере `H`, `Authorization`, `token`, `gpia`, `cert`, пакета ключей, полей телеметрии; принятие резерва с простым запросом после исключения ENC | ничего не отправлялось, нет capture |
| U2 | Живые значения и значения по умолчанию AB / config id `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` (поэтому — является ли в production по умолчанию Kotlin или WAMSYS, а также подпись `H` / алгоритм ключа в runtime); имена AB id 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644; один ли флаг `0x63dd` или два | выдаётся в runtime / нет записи в каталоге |
| U3 | Применяет ли Tigon набор pin-ов для POST регистрации; разрешает ли POST `v.whatsapp.net` через `X/1TI` + резервные IP `X/WCo`; таймаут запроса Tigon; переписывает ли `WAUserAgentInterceptor` UA; поведение при дубликатах заголовков; политика повторов нативного WAMSYS | нативный стек, не декодирован |
| U4 | Второй флаг, выбирающий `/v2/security` против верификации через register (помимо AB `0x6667`); имена пар, добавляемых `O52.A0n` (challenge) и `O52.A0s` (второй фактор) | аргументы не прослежены |
| U5 | Ключи нативной карты extras (`jvidispatchOOO` sel 0x10) и какие из них доходят до `/v2/*`; селекторы 7 / 0xa; достижимость только нативных `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, хостов `reg-e2ee*` | диспетчеризация `RegisterNatives`, нет загрузчика в дампе |
| U6 | Раскладка вывода `WAJIntegrityCreateEncryptedStringUsingKey`; имена, проверяемые `libwasafe.so`; коды статуса `0x564d01..0a`; преобразование токена `gpia` в параметр; AAD нативного вызова AES-GCM; энтропия генерации ключей ML-KEM в JNI; сериализация подписанного `e_pq_last_resort_val` | обфусцировано / не прочитано |
| U7 | Шифр конверта пароля `O52.A0L`, хранения PIN 2FA (`18c.A02`); класс источника `foa_backup_token`; формат `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid`; структура blob `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | частичное чтение, непрозрачно или задаётся из UI |
| U8 | Имена состояний 6 (setter), 16, 27, 28, 30, 35, 48; setters 55; ветка status 2 в `Mxp.A4r`; отображение reason на статус exist 23 против 25; семантика `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type`; порядок `second_factor_methods`; как выбирается `reset_method` | нет однозначных доказательств, непомеченные int / массивы |
| U9 | Активен ли IQ `verify_pn` в production (gate `useEmailPNOtpIq`); форма `SetAuthkeyIq`; stanza уведомления при смене номера; ответ `remove` при удалении аккаунта; точная форма URL ссылок `wsu` / download | gate не разрешён, не извлечено |
| U10 | Были ли `/v2/acverify*` теми же вызовами под другими именами; `possible_migration` (не точная строка в 2.27.2.2); `RegAccountTransferRequestCodeMutation` (не найдена); роль `/v2/invite_preview` помимо превью; применяется ли пользовательский proxy к HTTP `/v2/*`; существует ли какой-либо relay-путь регистрации | нет более старого Java, только отсутствие |
| U11 | Значение `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`; расшифровки «PAA» и «UNKU»; механика silent-auth (TS.43, привязка к мобильной сети, таймауты); лимит перезапусков SMS Retriever; лимит опросов переноса аккаунта; добавила ли 2.27.2.2 метод сверх 7.1; оборачивают ли поля push `enc_*` OTP | только литералы / не перечитывалось |
| U12 | Код flash = замыкающие цифры номера звонящего и его длина; что адресует `type=1` (`WA_TWO_FA_CONTACT_POINT`, убирает `cc` / `in` из code и register); переменные, ответ и связь с регистрацией `GetAccountEmailStateQuery`; переменные и вложенные поля ответов всех операций mex (типизированы Argo) | только структура / не извлечено |
| U13 | Серверное поведение Business и отличия `ClientPayload`; поведение нативного WCR в `libwhatsapp.so` на актуальной сборке Android; раскладка основной БД Signal в 2.27.2.2 | только статическое сравнение |


Остаточные конфликты между файлами-ракурсами research archive, разрешённые: значение alias аттестации по умолчанию (карта значений конфигурации по умолчанию и построитель динамического alias содержат разные значения, см. 8.2); происхождение `fdid` (случайный UUID, `X/1d3`); prologue Noise (найден в `X/1jx.A04`); `_gp` (отсутствует в Java, присутствует в нативной таблице строк); `0x60bb` (config bool, питающий `O52.A0h` вместе с `0x60ba`); таймауты silent-auth переиспользуют константы Tigon `0x3a98` / `0x7530` (роль `0x1388` unknown). Для любого повышения до `tested` потребовалось бы сравнение с живым capture по раскладке ENC, графику Noise и `token`.

---

## 17. Примечания и ограничения

Только статический анализ. Трафик не захватывался и не перехватывался; детали сериализации запросов, серверные пороги и поведение при успехе не наблюдались. Этот отчёт описывает форму протокола регистрации в целях документации и защиты. В нём нет процедур обхода верификации, rate limit, банов или аттестации, и он по замыслу опускает константы рецепта `token`, материал ключей, публичные ключи сервера, alias keystore и учётные данные. Собственные проверки 2.27.2.2 охватывают таблицу endpoint-ов, пакет ключей, 46 строк reason, ключи ответов по парсерам моста, push-строки, нативные дампы, наличие в Business и doc_id mex; всё остальное несёт тег более старой версии.

Ключевые различия:

| Не путать | С | Различие |
|----------------|------|------------|
| Этот отчёт (HTTPS `/v2/*`) | сопряжение companion | устройства companion подключаются к chatd с null JID и данными сопряжения; OTP нет |
| Регистрация `/v2/*` | операции аккаунта `w:mex` | другой транспорт и id; набор mex — управление аккаунтом вокруг регистрации |
| `login` / `lid` в ответах | поля `ent_*` | `login` — JID номера телефона; `ent_access_token` / `ent_canonical_fbid` относятся к каноническому пользователю Meta |
| `security_code` (PIN registration lock) | `code` (OTP) | оба отправляются в `/v2/register`; PIN — второй раунд |
| параметр запроса `token` | `gpia` | `token` — доказательство сборки; `gpia` — токен Play Integrity под gating AB `0xea9` |
| `H` + `Authorization` | `token` | аппаратная подпись запроса и цепочка против HMAC для каждой сборки |
| Подтверждение устройства account-defence | восстановление аккаунта (`WWWTriggerAcountRecovery`) | первое переносит номер на новый телефон, второе пересоздаёт канонические учётные данные Meta |
| `authkey` | `e_ident` | `authkey` — статический ключ Noise для chatd, `e_ident` — ключ идентичности Signal |
| Строки только нативных `/v2/captcha_verify`, `/3p/interop_*` | 16-путевая Java-таблица | присутствуют только в зашифрованной нативной таблице строк; достижимость unknown |
