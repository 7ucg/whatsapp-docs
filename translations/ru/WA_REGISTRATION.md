<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp Регистрация — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** регистрация по номеру телефона основного Android-клиента через HTTPS API `/v2/*` (таблица endpoint-ов, поля запроса и ответа по каждому endpoint, способы доставки OTP и выбор способа, причины ошибок, поля ожидания и повтора, отправляемые значения устройства и integrity, ключевой пакет Signal), шаблоны Noise-рукопожатия при регистрации, доставка кода через push, второй фактор при переносе аккаунта (`wa_old`), consent и возрастной барьер, bootstrap после регистрации и операции w:mex области регистрации с doc_id 2.27.2.2

---

## 1. Обзор

Регистрация основного телефона — это HTTPS-протокол запрос/ответ к `v.whatsapp.net`, а не обмен XMPP/chatd. Клиент отправляет набор параметров на каждом шаге, сервер отвечает JSON с `status` и `reason`. Только после того, как `/v2/register` вернёт `status=ok`, клиент открывает Noise-соединение chatd к `g.whatsapp.net` (раздел 12). Всё ниже — статический анализ (проверки строк в smali, данные research archive); на проводе ничего не наблюдалось.

| Часть | Что | Где описано |
|------|------|------------------|
| REST API `/v2/*` | 16 endpoint-ов в таблице 2.27.2.2 (раздел 2) | этот отчёт |
| Методы OTP | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, код, доставленный через push (раздел 4) | этот отчёт |
| Второй фактор, PIN 2FA, пароль, сброс при забытом PIN | те же endpoint-ы, причина `security_code` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) разделы 3-5 |
| Значения аттестации (`gpia`, `regtime_ka`, key attestation) | дополнительные параметры запроса | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Данные бана / апелляции в ответах | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Relay-провайдеры и стратегии повтора для `v.whatsapp.net` | cloud-function relay, backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) раздел 7 |
| Экраны до регистрации, deep links, id, отправляемые до входа | поверхность без аккаунта | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Варианты Noise-рукопожатия (XX / IK / ML-KEM-512) | транспорт chatd | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Регистрация companion (связанного устройства) | другой путь, без OTP `/v2/*` | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| Операции w:mex области регистрации (пароли, passkey, upsell-ы, возраст, ACS-токен) | раздел 14 | этот отчёт, id также в [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

Обфусцированные id меняются от сборки к сборке и несут тег версии. Носители 2.27.2.2, переразрешённые по строкам: таблица endpoint-ов `X/Now` (`smali_classes12`), HTTP-менеджер регистрации `X/O52`, помощник ключевого пакета `X/NrP`, мост `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (необфусцированное имя, потребитель 14482 строки smali, Business 14475). Отчёт [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) называет носители 2.26.41.6 (`K49`, `AbstractC45307Jps`).

| Уровень | Значение здесь |
|------|--------------|
| `found` | строка или связка, прочитанная в smali 2.27.2.2 или в данных research archive для указанной версии |
| `inferred` | выведено из имён или формы кода, значение не прочитано |
| `unknown` | статически не определяется или не перечитывалось |

База доказательств: research archive `Protocols/mobile-registration/` (исследование на 2.26.36.1, перепроверено 2026-12-10 на 2.26.49.6 и 2026-12-30 на 2.27.2.2) плюс собственные проверки 2.27.2.2: таблица endpoint-ов, строки ключевого пакета, строки причин, чтения ключей ответа по парсерам, push-строки, наличие в Business. Ничего не `tested` на живом сервере.

---

## 2. Транспорт, хосты и таблица endpoint-ов

### 2.1 Хосты

| Хост | Назначение | Tier |
|------|------------|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (литерал в `smali_classes15/X/WCo`, `X/WuY` и в `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | Noise-шлюз (chatd после регистрации) | found (`smali/X/1UD` с картой DNS `e1`..`e16.whatsapp.net`, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | регистрация Google push, используется для кодов, доставляемых через push | inferred (сторонний клиент; код Play Services, не в APK) |

Оба хоста WhatsApp входят в списки pinned-хостов 2.26.36.1 (там `found`; в 2.27.2.2 не перечитывалось).

### 2.2 Конверт запроса

| Пункт | Значение | Tier |
|------|-------|------|
| Метод | POST, параметры как пары `name=value` | inferred (точная сериализация не захвачена) |
| Защита тела | кодированная строка параметров запечатывается на публичный ключ сервера, поставляемый в клиенте (эфемерный X25519 + AES-256-GCM, тело `ENC=<base64url>`); литерал `ENC` присутствует в классе endpoint-ов 2.27.2.2 `X/Now`, конструкция взята из рабочего стороннего клиента | литерал found; конструкция `inferred` (сторонний клиент), не перечитывалась |
| Байтовые параметры | `authkey`, `e_*`: Base64 URL-safe, без padding; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: percent-encoding; `expid`: UUID как 16 байт big-endian, затем Base64url | found (билдер 2.26.36.1 `C40638HrQ`), не перечитывалось |
| Выбор стека | Kotlin-мост против нативного клиента `wamsys`, выбирается конфигом 24762 / флагом 24763 | found (2.26.41.6, см. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Повтор | `RetryingHttpClient`: не более 4 попыток, стратегии `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, см. [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Таблица endpoint-ов (декодирование XOR 0x12, 2.27.2.2)

Пути хранятся как строки, XOR-нутые с `0x12`, и декодируются во время выполнения (`found`; та же схема, что в 2.26.36.1 `AbstractC40286Hkc`, 2.26.49.6 `X/LSC`). Класс 2.27.2.2 `X/Now` декодируется ровно в 16 путей плюс литерал `ENC`:

| Путь | Метод моста (обфусцированное имя 2.27.2.2) | Роль | Tier |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | состояние аккаунта номера, доступные методы, времена ожидания, методы второго фактора | found |
| `/v2/code` | `generateAuthCode` (`A08`) | запрос OTP для `method` | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | отправка кода (и `security_code`) плюс ключевой пакет | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | устаревший путь PIN 2FA (флаг 26215 выключен) | found (гейт 2.26.41.6) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | дополнительный раунд challenge | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), парсер `A0V` | consent и возрастной барьер | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | автоконфигурация (тихая верификация) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | шаг verifier в autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | вход по passkey-assertion | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | авторизация Meta SSO ("WFS") | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | AB props до chatd (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | подтверждение на старом устройстве при переносе аккаунта (раздел 13) | found для путей и тегов методов; какой путь вызывает каждый метод: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | телеметрия воронки, вариант до номера отправляет только phone id | found |
| `/v2/invite_preview` | не сопоставлен с методом моста | добавлен в 2.26.49.6 | found (путь); роль unknown |
| `/v2/acverify_request`, `/v2/acverify` | нет | указаны в таблице 2.26.36.1; отсутствуют как обычная или XOR-строка в 2.26.49.6 и 2.27.2.2 | удалены или получили другой адрес, unknown |

Буквы методов моста менялись между сборками (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). Стабильный якорь — теги логов `KotlinRegistrationBridge/<name>`.

---

## 3. Поток и конечный автомат

| # | Шаг | Endpoint | Evidence |
|---|------|----------|----------|
| 1 | EULA принята, номер введён (`RegisterPhone`: `cc`, `in`) | нет | found (pref `master_tos_accepted` в 2.26.36.1) |
| 2 | Получены AB props до chatd (`ab_key`, `ab_hash`; ответ также `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Состояние аккаунта и доступность методов для номера | `/v2/exist` | found |
| 4 | Необязательные короткие пути: вход по passkey, если есть `passkey_auth_challenge`; тихая верификация через `/v2/autoconf` | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | Пользователь или сервер выбирает `method`; запрашивается код | `/v2/code` | found |
| 6 | Ветвления: `/v2/challenge`, `/v2/consent`, подтверждение устройства (раздел 13) | см. 2.3 | found |
| 7 | Код отправлен; для аккаунта со вторым фактором `reason=security_code` и второй `/v2/register` с `security_code` | `/v2/register` | found (2.26.41.6 для второго раунда) |
| 8 | `status=ok`: разбираются `login`, `lid`, `edge_routing_info`, ...; открывается Noise-соединение chatd | `/v2/register`, затем `g.whatsapp.net` | found / inferred (раздел 12) |

Существующий аккаунт — не отдельный API: ему служат те же вызовы `exist` / `code` / `register` с дополнительными полями ответа (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; см. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). Порядок шагов 4-6 `inferred` из набора парсеров и экранов; какая ветка применяется, решает сервер.

Порядок экранов (inferred из имён классов, `found` для самих классов): вводный экран планшета (`RegTabletIntroActivity`) > EULA > ввод номера (`RegisterPhone`) > верификация (экраны `VerifyPhoneNumber` / flash-call / email) > шит выбора метода 2FA (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > имя и фото (`RegisterName`) > примеры запроса разрешений > upsell-ы. Смена существующего номера использует `ChangeNumber` / `ChangeNumberNotifyContacts` в том же семействе пакетов (2.26.36.1, `found`).

---

## 4. Методы OTP и выбор метода

### 4.1 Значения `method`

| `method` | Доставка | Классы клиента (2.27.2.2, если не указан тег) | Tier |
|----------|----------|------------------------------------------|------|
| `sms` | текстовое сообщение с кодом; автоматическое чтение через Play SMS Retriever | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exported, разрешение GMS `SEND`), будильник `RegRetryVerificationReceiver` | found |
| `voice` | голосовой звонок с озвучиванием кода; на этом пути обработчик reCAPTCHA | `recaptcha/VoipRecaptchaClientHandler` (есть в 2.27.2.2) | found; роль reCAPTCHA `inferred` по имени класса (карта 2.26.36.1) |
| `flash` | flash-звонок: входящий вызов, номер звонящего которого несёт код (поля `cli_*`) | `app/flashcall/*`; разрешения `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` в манифесте | found; механизм caller-id `inferred` |
| `wa_old` | код доставляется внутри уже существующего WhatsApp номера на старом телефоне | поля `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (поля) |
| `email_otp` | код на email восстановления, также по ссылке `v.whatsapp.com/<code>` или `whatsapp://r?c=<code>` | `verification/email`, поля `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; обработка ссылок в [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | пользователь отправляет SMS на номер, заданный сервером (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; поля `send_sms_eligible`, `send_sms_wait` | found; направление (пользователь к WhatsApp) `inferred` по имени класса `SendSmsToWa` |
| `silent_auth` | тихая верификация на стороне оператора, без ввода пользователя | `verification/silentauth/VerifySilentAuthUseCase` (есть строка `ipification`); поля `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (строки); механика цифровых credential TS.43 и привязки к сотовой сети взята из карты 2.26.36.1, в 2.27.2.2 не перечитывалась |
| `passkey` | FIDO2-assertion на `/v2/passkey_auth` | `verification/passkey`; `passkey_auth_challenge`, `passkey_credential` в ответах `exist` / `code`; `credential_create`, `cred_token` в ответе passkey | found |
| `password` | конверт пароля аккаунта на месте кода | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | found там |
| push-delivered | OTP приходит как тихий push, а не в каком-либо HTTP-ответе (раздел 11) | `GcmListenerService`, `push_token`, `push_code` | found (сторона Android) |

Набор значений `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` — это список 2.26.41.6 серверно управляемого шита (`RequestServerDrivenOtpCodeBottomSheetFragment`); в 2.27.2.2 не перечитывался (`unknown`, добавлен ли метод). `second_factor_methods` дополнительно содержит `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Кто выбирает метод

| Механизм | Деталь | Tier |
|-----------|--------|------|
| Доступность на сервере | `/v2/exist` возвращает поля `*_eligible`, `*_wait`, `*_length` по каждому методу (раздел 8); клиент предлагает только доступные методы | found (имена полей); логика гейтинга `inferred` |
| Порядок от сервера | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (ответ `exist` / `code`) | found (ключи); использование в UI `inferred` |
| Серверно управляемый шит | `RequestServerDrivenOtpCodeBottomSheetFragment` отображает список сервера | found (2.26.36.1 / 2.26.41.6) |
| Принудительный сервером следующий шаг | `next_method`, `next_method_required` (ответы code и register); причина `next_method` | found (ключи) |
| Клиентские fallback-и | после сбоя клиент предлагает другой метод; ими управляют `flash_disabled`, `sms_required` | `inferred` из причин |
| Тихие пути до любого выбора пользователя | `autoconf`, `passkey_auth` | found |

Поля запроса клиента, влияющие на выбор метода: `method`, `context`, `token` (из предыдущего ответа), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (литерал в `X/O52`), `education_screen_displayed` (литерал в `RequestCodeRepository`), оба в 2.27.2.2.

---

## 5. Поля запроса

Литералы, присутствующие в `KotlinRegistrationBridge` и `X/O52` в 2.27.2.2 (`found`). Какой запрос несёт какое поле, для всех из них заново по endpoint-ам не прослеживалось; колонка endpoint-а указывает лишь то, что прослеживал research archive (2.26.36.1 / 2.26.41.6).

| Группа | Поля | Примечания |
|-------|--------|-------|
| Номер и локаль | `cc`, `in`, `lg`, `lc` | код страны, национальный номер, язык, страна; `lg`/`lc` из `Locale` (2.26.36.1) |
| Идентичность устройства | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` и `backup_token` — сохраняемые случайные байты; `expid` — UUID; `fdid` — UUID отпечатка устройства (2.26.36.1, место генерации `fdid` unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` также является доказательством сборки (раздел 6) |
| Второй фактор | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | см. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash-звонок | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | отправляются на `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` есть также в `X/O52` |
| Consent и возраст | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | раздел 9 |
| Телеметрия | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | логи воронки и атрибуция |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | потоки SMB и сосуществования; семантика `inferred` по именам |
| Web / приглашение | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | литералы в `X/O52`; потоки не прослеживались |

Инвентаризация 2.26.36.1 насчитывает 43 параметра, передаваемых билдеру запроса, плюс набор телефонии, передаваемый картой. Минимальный набор на каждый endpoint `unknown` (нужен capture).

---

## 6. Отправляемые значения устройства и integrity

| Значение | Параметр | Источник | Tier |
|-------|-------|--------|------|
| Phone id | `fdid` (и pref `phoneid_id`) | UUID, первый запуск | found (2.26.36.1) |
| Идентичность регистрации устройства | `id` | значение Block Store `perf_device_id`, fallback — локальный файл `backup_token` | found (2.26.36.1) |
| Ссылка восстановления | `backup_token`, `foa_backup_token` | случайный токен, хранимый в зашифрованном виде (файлы `backup_token` / `backup_token_v2`); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` сообщают о сбоях | found литералы; генерация 2.26.36.1 |
| Advertising id | `advertising_id` | Google Advertising ID | found |
| Телефония | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (MCC/MNC по regex из строки оператора, 2.26.36.1) | found литералы в `X/O52`; использование по endpoint-ам unknown |
| Состояние устройства | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | системные свойства и источник установки | found литералы; значение `inferred` по именам |
| Состояние разрешений | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | проверки runtime-разрешений | found литералы |
| Доказательство происхождения клиента | `token` | MAC над сертификатом подписи приложения, дайджестом `classes.dex` и номером телефона, ключ берётся из ресурса, встроенного в APK; зависит от сборки | found (2.26.36.1 `C40419Hmz`), в 2.27.2.2 не перечитывалось: `unknown`, остался ли без изменений |
| Play Integrity | `gpia` | токен Standard Integrity, гейт — ab-prop **3753** (по умолчанию `false`), cloud project `293955441834` | found, см. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; принудительное применение на сервере unknown |
| Key attestation | `regtime_ka` (тег задачи в `X/O52`) | аттестация keystore со статическим alias, передаваемая в нативный код | found (тег); потребитель unknown, см. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | результат reCAPTCHA Enterprise, если есть | found (литерал также в `BanAppealExistRequester`) |
| Привязка SIM | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | лог-тег `SIMBIND` в `performSameDeviceCheck`; `sim_check` читается из ответа AB-prop; `CheckIfReinstalledTask` | found литералы; механизм `inferred` |
| Состояние AB | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Статический ключ Noise | `authkey` | статический публичный ключ Noise клиента chatd, связывает регистрацию с Noise-идентичностью, используемой позже | found (2.26.36.1); публичная половина `inferred` |
| Пакет Signal | `e_*` | раздел 7 | found |
| Fraud / переустановка | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | литералы в `X/O52` | found; значение `unknown` |

Что из этого сервер учитывает, на чём отказывает или только логирует, `unknown`. Этот отчёт не описывает, как создавать или изменять что-либо из этого.

---

## 7. Ключевой пакет регистрации Signal

Прикрепляется к `/v2/register` помощником `X/NrP` (2.27.2.2; `X/LVl` в 2.26.49.6, `C40430HnC` в 2.26.36.1). Все значения — публичный материал плюс одна подпись; приватные ключи не загружаются.

| Параметр | Содержимое | Tier |
|-------|---------|------|
| `authkey` | статический публичный ключ Noise chatd (AuthKeyStore, `client_static_keypair` в `keystore.xml`) | found; публичная половина `inferred` |
| `e_ident` | публичный ключ идентичности libsignal, Curve25519, 32 байта | found |
| `e_keytype` | тип кривой, значение `{5}` (Curve25519) | found 2.26.36.1; в 2.27.2.2 не перечитывалось |
| `e_regid` | registration id, 4 байта | found |
| `e_skey_id` | id signed-prekey, 3 байта | found (ширина 2.26.36.1) |
| `e_skey_val` | публичный signed-prekey, 32 байта | found |
| `e_skey_sig` | подпись signed prekey (XEdDSA, 64 байта); сообщение проверки на null `signedPreKey signature is null` | found (сообщение в `X/NrP`); алгоритм `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | id, публичная часть и подпись постквантового last-resort prekey | found (новое в 2.26.49.6, присутствует в `X/NrP` 2.27.2.2); семантика `inferred` |

Локальное хранение того же материала: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), см. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Ответы по endpoint-ам (2.27.2.2)

Ключи, читаемые из JSON-результата внутри каждого парсера моста (`JSONObject.opt*` с литеральным ключом, `found`). Типы и единицы не табулировались; значение `inferred` по имени ключа, если не указано иное. Все парсеры разделяют `status` и `reason`.

| Endpoint (парсер, буква 2.27.2.2) | Читаемые ключи |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; ожидания `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; длины `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; доступность `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; бан и обновление: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; ожидания `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (медиа challenge); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; ключи бана и обновления как выше |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; ключи бана и обновления |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, ключи бана и обновления |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| подтверждение устройства (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

Значения status, встречающиеся в коде и research archive: `ok`, `fail`, `sent`, `verified`. У `new_jid` (упоминается в старом тексте research archive) нет совпадений в классах регистрации в 2.26.49.6 и 2.27.2.2; не считать его ключом ответа регистрации.

---

## 9. Consent, возрастной барьер и данные бана

| Пункт | Деталь | Tier |
|------|--------|------|
| Consent-барьер | `/v2/consent`; парсер `A0V` читает `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; запрос несёт `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` | found (ключи); семантика `inferred` |
| Возрастные причины в enum `/v2/register` | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (все присутствуют в smali 2.27.2.2) |
| Поля аккаунта, связанного с родителем | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; экран `RegisterAsDependentActivity` (2.26.36.1) | found (ключи); расшифровка "PAA" unknown |
| Операции mex по возрасту | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (раздел 14) | found |
| Бан / блокировка в ответах регистрации | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; экран блокировки `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; конечный автомат в [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

Consent со стороны подростка и спонсора после регистрации: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Причины ошибок, поля ожидания и rate limit-ы

### 10.1 Enum причин `/v2/register` (46 значений)

Enum в 2.26.36.1 (`HJR`, 46 значений, `found`). В 2.27.2.2 каждая из 46 строк встречается в smali регистрации (`found`; `old_platform`, `code_checkpoint`, варианты `consent_*` и `challenge_email_start` — каждая в одном классе). Значения `inferred` по именам; реакции клиента (экран, повтор) сопоставлены только для строк, помеченных в разделе 3.5 [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md).

| Группа | Причины |
|-------|---------|
| Ввод кода | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Лимиты попыток и отправки | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Маршрутизация и провайдер | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Управление методом | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| Второй фактор и перенос аккаунта | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Политика и допустимость | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Consent и возраст | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Найденные сигналы rate limit и ожидания

Пороги сервера, окна и учёт по номеру или устройству `unknown`. Что клиент получает и сохраняет:

| Сигнал | Где | Значение (inferred по именам) | Tier |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, подтверждение устройства | время до следующей попытки | found (ключ); единица unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | cooldown по каналу до следующего запроса | found (ключи); единица unknown |
| `guess_wait` | `register`, `security` | cooldown после неверных попыток (причины `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | интервал опроса и задержка уведомления для ожидающих шагов (подтверждение устройства, тихие пути) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | cooldown при забытом PIN; клиент отображает его в четыре состояния, см. [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | ожидаемая длина кода | found |
| Повтор клиента | `RetryingHttpClient`, backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` мс, коды результата 2, 5, 7, 12 не повторяются | повтор транспорта, не лимит сервера | found 2.26.41.6, см. [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Напоминания до регистрации | будильники `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | локальное возвращение пользователя, не лимиты | found |

---

## 11. Доставка кода через push

Код может прийти по платформенному push-каналу вместо SMS или голоса (`found` для связки на стороне Android в 2.26.36.1, ключевые строки заново найдены в 2.27.2.2).

| Шаг | Деталь | Tier |
|------|--------|------|
| 1 | клиент отправляет `push_token` (регистрационный токен FCM из pref `c2dm_reg_id`) на `/v2/exist`; литерал `push_token` в `X/O52` | found (2.27.2.2) |
| 2 | сервер отправляет тихое data-сообщение FCM; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) читает ключ карты `registration_code`; тот же сервис читает ключи зашифрованной нагрузки `enc_p`, `enc_iv`, `enc_c`, `enc_t` | found; оборачивают ли зашифрованные поля код: unknown |
| 3 | значение сохраняется в pref `registration_push_notif_code` (строки в `X/O52`, `RequestCodeRepository`, `X/OYW`) | found |
| 4 | клиент возвращает его как `push_code` в запросе кода (`RequestCodeRepository`); pref очищается после проверки exist | found (очистка: 2.26.36.1) |

Идентичность Firebase: sender id и app id в `res/values/strings.xml` (`gcm_defaultSenderId` = номер проекта `293955441834`, `google_app_id`) одинаковы в consumer и Business 2.27.2.2 (`found`); тот же номер проекта — cloud project Play Integrity ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). Рукопожатие Google check-in / installations / MCS и вариант iOS (APNS `regcode`) взяты из стороннего эталонного клиента; их нет в этом APK, они только `inferred`. Здесь они не воспроизводятся.

---

## 12. После `/v2/register`

| Шаг | Деталь | Tier |
|------|--------|------|
| 1 | `login` становится собственным JID, плюс `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; сохраняется в prefs регистрации (`registration_jid`, `self_lid`, `registration_state`) | found (ключи 2.27.2.2; имена pref 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exported, signature-разрешение `REGISTRATION`) рассылает завершение; сигнал приложению-сестре `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | Noise-соединение chatd к `g.whatsapp.net:443`, маршрутизация по `edge_routing_info`; первый вход свежего аккаунта несёт данные регистрации вместо обычного входа | `inferred` (нативный транспорт, не Java регистрации) |
| 4 | одноразовая загрузка prekey (IQ `xmlns="encrypt"`), проверки количества и дайджеста prekey, переключение passive/active, IQ md и usync, props, presence | порядок `inferred`, по рабочему стороннему клиенту |
| 5 | bootstrap app-state (`syncd_prefs`, `sync.db`), имя и фото (`RegisterName`), регистрация доверенного устройства (`AddTrustedDeviceMutation`, раздел 14), upsell-ы passkey и email | found / inferred |

Шаблоны Noise для рукопожатия chatd (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` и fallback-варианты, гибрид ML-KEM-512): таблица из 12 записей в `X/1l2` (2.27.2.2, `found`); подробности в [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). Мобильный prologue `WA` + байты версии (`[5,2]` / `[5,3]` конфликтуют между источниками research archive): записывается в слое сокета/нативном слое, `unknown` для 2.27.2.2.

---

## 13. Перенос аккаунта (`wa_old`) и account-defence

Регистрация номера, активного на другом телефоне, запускает требование второго фактора (`found` 2.26.36.1, строки заново найдены в 2.27.2.2).

| Пункт | Деталь | Tier |
|------|--------|------|
| Триггер | `/v2/register` с первым кодом `wa_old` отвечает `reason=device_confirm_or_second_code`, затем `second_code` | found |
| Путь A: подтверждение на старом устройстве | мост `sendAccountDefenceDeviceConfirmation` (лог-тег `device_confirm_send`, класс `X/OhH` в 2.27.2.2); на старом телефоне появляется уведомление "подтвердите перенос телефона"; новый клиент опрашивает; экран `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (строки, классы); тело на проводе `inferred` |
| Путь B: второй код | второй код по другому каналу (`/v2/code` `method=sms|voice|flash`), отправляется через то же поле `code` / `security_code`; отдельного параметра нет | found (2.26.36.1); провод `inferred` |
| Сторона старого устройства | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| Информация до аккаунта в `/v2/exist` | `email` (замаскированный email восстановления), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, показывается только если сервер включил их | found (ключи в `A0A`: `email`, `wa_old_device_name`, `wa_old_eligible`); правило допустимости на стороне сервера, unknown; `possible_migration` как точная строка в 2.27.2.2 не найден |
| Связанные пути переноса | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` за флагом), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, требует защищённый keyguard), провайдеры прямой миграции между установками consumer и Business | found; `RegAccountTransferRequestCodeMutation` в 2.27.2.2 не найден |
| Удалённая адресация | `/v2/acverify_request`, `/v2/acverify` | нет в таблице 2.26.49.6 или 2.27.2.2; новая адресация подтверждения account-defence unknown |

---

## 14. Операции w:mex области регистрации

Операции на транспорте IQ `w:mex`, относящиеся к настройке аккаунта. doc_id — значения каталога Android для 2.27.2.2 (`Querys/mex/research/2.27.2.2`, `found`), сверены с каталогом 49.6. Переменные и корни ответов взяты из исходника стороннего клиента (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), `found in` только этот исходник; вложенные поля ответа `unknown`. Ничего здесь не `tested`. Мутации сохранили тот же doc_id от старого значения источника до 2.27.2.2; запросы ротировались (закономерность, не правило). Полный каталог и история ротации: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Пароль, passkey, доверенное устройство

| Операция | doc_id (2.27.2.2) | Переменные (сторонний источник) | Корень ответа | Примечание |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | нет | `xwa2_has_password` | значение источника `25379221318423478` устарело |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | нет | `xwa2_passkey_exist_response` | значение источника `25188064727509430` устарело |
| `PasskeyListExistResponseQuery` | `29302342196118997` | нет | `xwa2_passkey_list_exist_response` | значение источника `26930537423220681` устарело |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | нет | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | поля assertion |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | нет | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | поля attestation |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | нет | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | место вызова `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

Более старый путь `/v2/passkey_auth` — тот, который экран регистрации использует для входа по passkey в 2.26.41.6 ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) раздел 7).

### 14.2 Upsell-ы, возраст, данные связывания, WAMO, ACS-токен

| Операция | doc_id (2.27.2.2) | Переменные | Корень ответа |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | нет | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | нет | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | нет | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | нет | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | нет | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | нет | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | нет | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | нет / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | нет | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / нет | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | нет | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (написание как у WhatsApp) | `24896267680055094` | `phone_number` (источник); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (приложение, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) раздел 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / нет | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Примечания: `GetAccountEmailStateQuery` новая в 2.27.2.2 (отсутствует в каталоге 49.6; строка smali в `X/5OF`); её связь с регистрацией `inferred` по имени. `GetImagineMeOnboarded` (`25082125671408942`) и `DeleteImagineMeOnboarding` (`7106989772737677`) встречаются только в стороннем источнике и ни в одном каталоге первой стороны (в 2.27.2.2 также отсутствуют). Тот же источник жёстко задаёт для `SelfContactsQuery`, `SuggestedContactsV2` и `UsyncQuery` другие id, чем каталоги Android; значения Android 2.27.2.2: `29166244983007672`, `29369474772663779`, `29124469490552615` (третье различное значение на сборку, поэтому объяснение "WA Web против Android" не подтверждается). Операции, связанные с контактами (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`), перечислены в [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) и [WA_USYNC.md](WA_USYNC.md). Использование MEX до регистрации без пользовательской сессии: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) раздел 8.

---

## 15. Дельты версий

| Изменение | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Tier |
|--------|-----------|-----------|----------|------|
| Класс таблицы endpoint-ов | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | есть | нет | нет | found |
| `/v2/invite_preview` | нет | есть | есть | found |
| `/v2/wfs` | метод `wfsAuth` | не подтверждено в тексте research archive 49.6 | есть в `X/Now` | found |
| Ключевой пакет | 7 параметров | + `e_pq_last_resort_{id,val,sig}` | те же 10 параметров (`X/NrP`) | found |
| Класс помощника ключевого пакета | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Класс шаблонов Noise | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Пакет репозитория | `p152ui/task` | не перечитывалось | `com.whatsapp.registration.ui.task` (обычные имена) | found |
| doc_id mex (эта область) | базовый уровень | 28 совпали / около 24 запросов ротировано относительно старых значений | снова ротирован только `SuggestedContactsV2` | found |
| Новая операция mex | н/д | н/д | `GetAccountEmailStateQuery` | found |
| Приложение Business | не читалось | не читалось | те же строки моста, ключевого пакета и push (`smali_classes9` / `X/GDH`) | found (только присутствие) |

---

## 16. Ключевые различия

| Не путать | С | Различие |
|----------------|------|------------|
| Этот отчёт (HTTPS `/v2/*`) | Pairing companion | companion-устройства подключаются к chatd с null JID и данными pairing; без OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| Регистрация `/v2/*` | Операции аккаунта `w:mex` | другой транспорт и id; набор mex — управление аккаунтом вокруг регистрации |
| `login` / `lid` в ответах | Поля `ent_*` | `login` — JID номера телефона, `ent_access_token` / `ent_canonical_fbid` относятся к каноническому пользователю Meta |
| `security_code` (PIN блокировки регистрации) | `code` (OTP) | оба отправляются на `/v2/register`; PIN — второй раунд |
| Параметр запроса `token` | `gpia` | `token` — доказательство сборки; `gpia` — токен Play Integrity за prop 3753 |
| Подтверждение устройства account-defence | восстановление аккаунта (`WWWTriggerAcountRecovery`) | первое переносит номер на новый телефон, второе пересоздаёт канонические credential Meta |
| `authkey` | `e_ident` | `authkey` — статический ключ Noise chatd, `e_ident` — ключ идентичности Signal |

---

## 17. Сквозной поток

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

## 18. Заметки / ограничения

Только статический анализ. Трафик не захватывался и не перехватывался; сериализация запросов, пороги сервера и поведение при успехе не наблюдались. Этот отчёт описывает форму протокола регистрации для документации и защиты; он не содержит процедур обхода верификации, rate limit-ов или банов и намеренно опускает константы рецепта доказательства сборки, ключевой материал, публичные ключи сервера и credential.

| Пункт | Состояние |
|------|-------|
| Охват собственных проверок 2.27.2.2 | таблица endpoint-ов, строки ключевого пакета, 46 строк причин, ключи ответа по парсерам моста, push-строки, наличие в Business, doc_id mex; всё остальное несёт тег более старой версии |
| Сериализация запросов (конструкция `ENC=`, заголовки, `WaMsysRequest`) | только сторонний клиент; литерал `ENC` найден; конструкция для 2.27.2.2 unknown |
| Рецепт доказательства сборки `token` | прочитан в 2.26.36.1; в 2.27.2.2 не перечитывался; unknown |
| Байты мобильного prologue Noise (`[5,2]` против `[5,3]`) | источники research archive расходятся; нативный слой; unknown |
| Значение `e_keytype` `{5}`, ширина `e_skey_id` | только 2.26.36.1; не перечитывалось |
| Обязательные поля запроса по endpoint-ам | unknown (нужен capture); известно только присутствие литералов |
| Единицы и пороги сервера для `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` | unknown |
| Учёт на сервере `gpia`, `regtime_ka`, `token`, привязки SIM, `rc`, `rc2`, `jest_e2e`, `suma` | unknown |
| Значение `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` | unknown (только литералы) |
| Адресация-преемник `/v2/acverify*` | unknown |
| Роль `/v2/invite_preview` | unknown |
| Поля `/v2/exist` `possible_migration`, `new_jid` | `possible_migration` как точная строка в 2.27.2.2 не найден; `new_jid` не является ключом регистрации |
| `RegAccountTransferRequestCodeMutation` | названа в заметках 2.26.36.1, не найдена в smali или каталоге 2.27.2.2; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | имена — вывод research archive, лог-тега в 2.26.49.6 или 2.27.2.2 нет; unknown |
| Механика silent-auth (credential TS.43, привязка к сотовой сети, таймауты) | карта 2.26.36.1; строки найдены заново, механизм не перечитывался |
| Полнота списка методов | значения серверно управляемого шита 2.26.41.6; добавления в 2.27.2.2 не проверялись |
| Оборачивают ли push-поля `enc_*` OTP | unknown |
| Рукопожатие Google push и сторона iOS APNS | сторонний клиент, не в APK, `inferred`, не проверялось |
| Переменные и вложенные поля ответа операций mex | unknown (типизировано Argo; корни из стороннего источника) |
| Переменные, ответ и связь с регистрацией `GetAccountEmailStateQuery` | unknown / inferred |
| Расшифровки "PAA" и "UNKU" | unknown |
| Порядок stanza chatd после регистрации | inferred по рабочему стороннему клиенту, нативный транспорт не читался |
| Нативный код регистрации `libwhatsapp.so` (путь wamsys) | для 2.27.2.2 не читался |
| Business 2.27.2.2 | только присутствие строк моста, ключевого пакета и push; без построчного сравнения с consumer по endpoint-ам |
| Литералы ключей запроса `X/O52` по endpoint-ам (группировка в разделе 5) | группировка по research archive и именам; по местам вызова не прослеживалась |
