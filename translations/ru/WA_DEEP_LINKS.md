<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp Deep Links и Intents — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** URL-схемы и хосты, обрабатываемые WhatsApp Android (consumer и Business), структура alias `DeepLinkActivity` / парсер / диспетчер, семейства маршрутов за ними, gating по reject-reason, ссылки bug-bash и AB-override, а также intent-действия и extras экспортируемых компонентов (мосты Meta-приложений, providers, receivers, компоненты, включаемые в рантайме, тестовые хуки)

---

## 1. Обзор

WhatsApp Android пропускает почти все внешние ссылки через одну неэкспортируемую activity, `com.whatsapp.deeplink.ui.DeepLinkActivity`, доступную только через экспортируемые записи `activity-alias`. Alias `com.whatsapp.TextAndDirectChatDeepLink` несёт веб-хосты (`wa.me`, `api.whatsapp.com`, пути `whatsapp.com`) и кастомные схемы `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet`. Парсер (`X/Hsh` в 2.27.2.2) превращает URI в целочисленный код маршрута или reject reason; диспетчер (`X/JRS`) строит целевой `Intent`; legacy packed-switch на 276 кодов в `DeepLinkActivity` запускает обработчик, при этом сначала пробуется более новый резолвер "DFA".

Ключевые числа (2.27.2.2, `found` разбором манифеста, оба приложения):

| Факт | Consumer | Business |
|------|----------|----------|
| Intent-фильтры с данными | 44 (149 фильтров всего, research archive) | 43 |
| Хосты `whatsapp://` | 56 различных (research archive насчитал 57) | 54 |
| Хосты `whatsapp-consumer://` | 58 | - |
| Хосты `whatsapp-smb://` | 1 (`r`) | 61 |
| Хосты `whatsapp-sheet://` | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Redirect action | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Экспортируемые компоненты манифеста | 103 (32 aliases, 23 activities, 18 services, 18 receivers, 12 providers) | не считалось |

Уровни доказательности следуют контракту research archive: `found` = литерал в манифесте или smali 2.27.2.2, `inferred` = прочтение control flow или совпадение имён между сборками, `unknown` = не определено. Ничего здесь не `tested`; ни одна ссылка не разрешалась на устройстве. Обфусцированные id классов меняются в каждой сборке и помечены версией, в которой они были прочитаны. Каталог по маршрутам (раздел 5) получен из скана 2.26.35.2 и заново не запускался.

Связанные отчёты: поведение ссылок до регистрации (`whatsapp://s/signup`, ссылки OTP по email, `/dl?wsu=`, gate до регистрации) описано в `WA_ACCOUNT_LESS_SURFACE.md`, раздел 4; dev/beta-активаторы и сводка bug-bash — в `WA_DEV_BETA_FEATURES.md`, раздел 2.3; ссылки на приглашения в группы, звонки и события — в `WA_GROUPS_AND_COMMUNITIES.md` и `WA_CALL_LINKS.md`. Этот отчёт охватывает структуру диспетчеризации, таблицы хостов/схем и поверхность экспортируемых компонентов в одном месте и не повторяет эти разборы.

---

## 2. Точки входа манифеста

### 2.1 Компоненты обработки ссылок (2.27.2.2, consumer)

| Компонент | Тип / цель | Фильтры (autoVerify отмечен) | Уровень |
|-----------|------------|------------------------------|---------|
| `TextAndDirectChatDeepLink` | экспортируемый alias -> `DeepLinkActivity` | см. 2.2 | found |
| `OrgInviteLinkDeepLink` | экспортируемый alias -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | экспортируемый alias -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | в этом манифесте фильтра нет | found |
| `WhatsAppVpcEntryActivity` | экспортируется, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | экспортируется, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; путь `/oauth_account_linking_mobile/login_redirect` находится на главном alias | found |
| `HomeActivity` | экспортируется | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` и `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | экспортируется | `whatsapp://consent` (атрибут autoVerify задан на кастомной схеме; эффекта нет, inferred) | found |
| `Conversation` | экспортируется | `sms:` / `smsto:` VIEW и SENDTO; также action `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | экспортируются | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` требует `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | экспортируется, permission `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | экспортируется, но `enabled=false` | `upi://pay`, `upi://mandate` | found |

У `DeepLinkActivity` нет собственных фильтров; Android Auto, виджеты и share targets описаны в 7.4 и 8.1.

### 2.2 Фильтры на `TextAndDirectChatDeepLink`

| Группа фильтров | Схема / хост | Пути | Действия | Уровень |
|-----------------|--------------|------|----------|---------|
| Веб-ссылки на чат | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` плюс 71 запись `pathPattern` (`/.`, `/..`, `/...` ...), поэтому подходит любой короткий путь | VIEW | found |
| Пути whatsapp.com | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http и https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| Привязка внутренней рекламы | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Главная группа кастомных схем | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | 43 хоста в этом одном фильтре (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + redirect | found |
| Фильтры с одним хостом | `whatsapp` | `caravan` (только VIEW), `chat-theme` (только VIEW), `bugbash` (только VIEW), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, `profile` с путём `/username` (последние четыре с redirect action) | см. слева | found |
| Группа consumer business | `whatsapp-consumer` | 58 хостов, см. 3.2 | VIEW + redirect | found |

Фильтр `wa.me` / `api.whatsapp.com` имеет `autoVerify="true"` и покрывает только https-хосты. У каждого фильтра кастомной схемы `autoVerify` нет, поэтому любое приложение может претендовать на URI `whatsapp://`, если пользователь его выберет; разрешение, следовательно, не эксклюзивно (inferred из семантики Android, не tested).

---

## 3. Схемы и хосты

### 3.1 `whatsapp://` (consumer, 56 хостов, found)

| Группа | Хосты |
|--------|-------|
| Чат / звонки / сообщения | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Настройки / аккаунт | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (путь `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Привязка / авторизация | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Коммерция / платежи | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Функции / staged | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (consumer, 58 хостов) и `whatsapp-smb://` (Business, 61 хост)

Оба списка представляют один и тот же бизнес-ориентированный набор; consumer WhatsApp использует его, чтобы передавать бизнес-ссылки в приложение Business (inferred по именам хостов и redirect action; отправитель этого action не найден). Consumer-набор (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Хосты Business `whatsapp-smb://` — тот же список плюс `customer-manager`, `sso` и `r` (found, 61). Вход только для Business: `https://b.whatsapp.com/sso/callback`, обрабатывается `WebLoginResultHandlerActivity` (research archive, заново не читалось).

### 3.3 Другие схемы и веб-хосты

| URI | Компонент | Примечания | Уровень |
|-----|-----------|------------|---------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | alias через парсер | семейства маршрутов в разделе 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | код парсера 193 | передача веб-регистрации | found; см. `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | главный alias | единственный оставшийся хост этой схемы (запись 35.2 `whatsapp-sheet://smartglasses` исчезла с 2.26.49.6) | found |
| `whatsapp-plus` | только smali парсера | два вхождения в `X/Hsh`; фильтра в манифесте нет | found (строка), inferred (значение неизвестно) |
| `wajest://` | нет | только строки builder, схемы нет ни в одном манифесте, см. 8.4 | found |

---

## 4. Структура диспетчеризации

### 4.1 Конвейер

| Этап | id в 2.27.2.2 | id в 2.26.49.6 | id в 2.26.35.2 | Роль |
|------|---------------|----------------|----------------|------|
| Вход через alias | `TextAndDirectChatDeepLink` | то же | то же | экспортируется, имя стабильно |
| Парсер (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k строк; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI в код маршрута или reject reason |
| Таблица маршрутов / построитель Intent | `X/JRS` (~27k строк, `A04`/`A05`/`A06` возвращают `Intent`, 80 констант `http://wa.me/`) | `X/Ll5` (81 константа) | `X/FC7.A05` (154 прямые URL-ссылки) | код в целевой `Intent` |
| Switch обработчиков | packed-switch `DeepLinkActivity`, 276 записей (коды 1..276) | - | - | обработчики по кодам |
| Новый резолвер | "DFA" (`handleByGlobalUriResolver`) пробуется перед legacy switch | - | - | код и имя флага `unknown` |
| Verification-запрос | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | отправляет platform `ANDROID`, `release_channel` `BETA` |

Все id — `found` для своей сборки; ни один не актуален вне своей версии. Строки логов, пишущиеся парсером и activity (стабильны между сборками): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. Эти строки `DEBUG/` — обычное release-логирование, а не debug UI (found).

### 4.2 Коды маршрутов, замеченные в коде (2.27.2.2, found)

| Код | Маршрут | Gate / примечание |
|-----|---------|-------------------|
| 30 | `whatsapp://support` | нужна связь |
| 62 | `whatsapp://help/<segment>` | offline-ветка пишет в лог `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560, nonce, см. 4.4 |
| 154 (0x9a) | хост `override-abprops` | попадает в ветку default (отклоняется), см. 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | только regex |
| 216 | `whatsapp://s/signup` | AB 25005 или 25801 |
| 234 (0xea) | сегмент пути `bugbash` | аккаунт на устройстве и AB 1777, см. 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, gate `unknown` |
| 257 (0x101), 266 (0x10a) | семейство `hatch` | вне таблицы на 276 записей, на практике обрабатывается за её пределами (путь DFA) |
| 277 (0x115) | `whatsapp://caravan` | gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | gate `unknown` |

Коды 0x101/0x10a/0x115/0x117 лежат за пределами packed-switch 1..276; где они реально обрабатываются — `unknown` (research archive: путь DFA или другой диспетчер). Около 111 кодов в switch ведут в ветку default (`pswitch_0` -> `goto_4`), то есть обработчика в legacy switch нет (found, число из research archive).

### 4.3 Таблица reject reason

`DeepLinkActivity.A0Y(Integer)` сопоставляет 81 целое число с аналитическими метками. Многие из них — имена feature kill-switch, так что таблица — самое близкое к списку gates (found). Выборочные записи:

| Int | Метка | Int | Метка |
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

Другие строки отказа (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. Путь отказа отправляет `release_channel "BETA"` в verification-запрос в поставляемой сборке (found; использование на сервере `unknown`).

### 4.4 Ссылки под gate (found, если не помечено иное)

| Ссылка | Gate | Детали |
|--------|------|--------|
| `whatsapp://code-linking` (и `whatsapp-consumer://`) | AB 4560 (0x11d0, имя в каталоге `ENABLE_CODE_LINKING_DEEP_LINK`, имя `inferred` из 2.26.35.8, по умолчанию `false`) | лог `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; prefs nonce `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; окно 300000 (единица inferred: мс); nonce создаётся только consumer `/altLinkingPrefillRequest` |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | reject reason 37 `hatch_disabled` | онбординг AI-агентов; обработчик вне таблицы на 276 |
| `whatsapp://chat-theme` | причины 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | ссылка на пресет темы чата |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | лог `handleAi*Link: entry point disabled` | точки входа Meta AI; см. `WA_META_AI.md` |
| Ссылка переноса чатов с `otpCode` | лог `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | перенос аккаунта только по ссылке отклоняется |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | компонент `enabled=false`, включается в рантайме (см. 8.1) | India UPI |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | причина `smart_glasses_no_match` | bottom-sheet подключения |
| `whatsapp://caravan` | маршрут 0x115, gate `unknown` | только consumer; `EsimDownloadReceiver` не экспортируется |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | маршрут 0x117, gate `unknown` | родительская проверка / family-center (по имени, inferred) |
| `whatsapp://consent` | `unknown` | экспортируемая `ConsentActivity` |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | приглашение в организацию; см. `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | привязка внутренней рекламы |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` и `r` — хосты регистрации и email-OTP в `WA_ACCOUNT_LESS_SURFACE.md` |

Поведение до регистрации: каждый обработчик сам проверяет состояние регистрации; `not_allowed_before_registration` — типичный отказ (см. `WA_ACCOUNT_LESS_SURFACE.md`, раздел 4.3).

---

## 5. Семейства маршрутов (каталог 2.26.35.2)

Источник: URL-скан `WhatsApp_2.26.35.2.apks` (12 dex-файлов, 190 URL-записей: 174 прямых, 8 фильтров манифеста, 5 маршрутов парсера, 3 литерала ресурсов). Счёт на 2.27.2.2 **не** перезапускался; набор маршрутов — нижняя граница для текущей сборки, а присутствующий здесь путь мог переместиться, сменить gate или быть удалён. В 2.26.35.2 154 строки `http(s)://wa.me/...` находились в `X/FC7.A05`; те же пути ожидаются теперь в `X/JRS` (inferred по 80 константам `http://wa.me/` там, diff не делался). Полный список по маршрутам находится в research archive `Etc/deep-links/info.md`.

| Семейство (пути под `https://wa.me/` и `api.whatsapp.com/`) | Примеры | Назначение (по статическому чтению имён) |
|---------------------------------------------------------------|---------|-------------------------------------------|
| Вход в чат | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | прямой чат, чат с собой, создание группы, короткая бизнес-ссылка |
| Настройки | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | открыть экран настроек; `?source=` и `?page=` передаются дальше |
| Приватность | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | экраны приватности |
| Разрешения | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | запросы разрешений |
| Профиль | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | редактирование профиля и username |
| Бизнес-инструменты | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | экраны управления приложения Business |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (также `?s=26` из виджета), `ais/<id>` | вход в AI-ввод и AI-разговор |
| Подсказки по звонкам | `calling/awareness/{calls-tab,group-call}` | подсказки о функциях |
| Обучающие PSA в чате | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | демонстрации функций в чате |
| Сообщества / статус / прочее | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | разное |
| Smart glasses | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | sheet подключения; `parser route candidate`, средняя уверенность |

`foa_native_playground` по имени — тестовая поверхность Meta family-of-apps (inferred); достижим ли маршрут в release — `unknown`. Два результата 2.26.35.2 остаются только фактами манифеста: точный URL `wa.me`/`api.whatsapp.com` с `smartglasses` в DEX не найден; записи фильтра `smartglasses` — только для кастомных схем.

Прямые URL-ссылки по вызывающим в 2.26.35.2 (первые три, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Остальные вызывающие — единичные ссылки из `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` и корутины платёжных переводов.

---

## 6. Скрытые активаторы и внутренние ссылки

### 6.1 Ссылка `bugbash` (found, оба приложения)

Назначение: переводит устройство в сессию bug-bash для одной функции: при необходимости применяет именованный вариант AB-prop, записывает сессию и связывает последующие баг-репорты в приложении с id функции. Внутренняя тестерская функция Meta.

| Элемент | Деталь |
|---------|--------|
| Манифест | VIEW-фильтр `whatsapp://bugbash` (consumer и Business) |
| Gate парсера (`X/Hsh` consumer, `X/Eic` Business) | сегмент пути `bugbash` требует аккаунт на устройстве (`hasMe`) И AB prop 1777 (0x6f1); даёт код 0xea |
| Имя AB 1777 | имя в каталоге `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, boolean, по умолчанию `false` (`inferred` для 2.27.2.2: тот же код, каталог 2.26.35.8); тот же prop управляет dev-видом `InAppBugReportingActivity` |
| Обработчик | отбрасывает ссылку, если схема `whatsapp`; иначе нужен ровно один сегмент пути `bugbash` |
| Параметры запроса | `feature_id`, `feature_name` (оба обязательны, непустые), `variants`, `min_versions`, `category` |
| `variants` | JSON-массив `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | JSON-массив `{platform, build_type, min_version}`; с запущенной `2.27.2.2` сравниваются только записи с platform `android` и build type `beta` |
| Хранение сессии | SharedPreferences `X/JLQ`, ключи `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; runnable-тег `bugbash_variant_override` |
| Внутренний URL Meta | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (диалоговый помощник `X/JMp`) |
| UI | диалоги "Start bug bash" / "Leave session"; текст о слишком низкой версии просит последнюю beta-, alpha- или debug-сборку |

Достижимая форма: фильтр манифеста `whatsapp://bugbash` фактически мёртв, потому что ветка схемы `whatsapp` возвращает причину 4 `no_match`, а обработчик отбрасывает схему `whatsapp` (found, 4.3). Достижимая форма — веб-ссылка из одного сегмента на `wa.me` или `api.whatsapp.com`, так как 71 запись `pathPattern` подходит под любой короткий путь (inferred; на устройстве не разрешалось). Где карта вариантов `JLQ` потребляется читателем AB-prop — `unknown`; среди пользователей `JLQ` — `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW`. Состояние по умолчанию на обычном аккаунте: выключено внутренним тестерским prop (`inferred`); серверный override `unknown`.

### 6.2 Ссылка `override-abprops` (found; эффект `inferred` отключён)

| Элемент | Деталь |
|---------|--------|
| Манифест | `whatsapp-consumer://override-abprops` (consumer), `whatsapp-smb://override-abprops` (Business); VIEW + redirect action; не под `whatsapp://` |
| Парсер | `X/Hsh` сопоставляет хост с reject reason 38 `abprop_override_not_allowed`, код 0x9a (154) |
| Диспетчеризация | код 154 попадает в ветку default switch на 276 записей, как и около 111 других кодов |
| Обработчик | не найден тот, что читает запрос `abprop` или `value` для этого маршрута |
| Прочтение | вид ссылки AB-override существует как reject-заглушка; фильтр манифеста — остаток (`inferred`) |

### 6.3 Прочие ссылки внутреннего назначения

| Ссылка | Наблюдение | Уровень |
|--------|------------|---------|
| `whatsapp://caravan` | маршрут 0x115, только consumer, eSIM/caravan (по имени) | found; значение inferred |
| `whatsapp-consumer://incognito` | настройки incognito-чата Meta AI (`IncognitoChatSettingsActivity`, не экспортируется) | found; gate `unknown` |
| `whatsapp://hatch*` | онбординг Hatch (AI-агенты), reject `hatch_disabled` | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; gate `unknown` |
| `whatsapp://s/signup` | AB 25005 или 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

Состояние staged-ссылок по функциям (выкл / gated) сведено в таблицу в `WA_DEV_BETA_FEATURES.md`, раздел 2.3.

---

## 7. Экспортируемые компоненты, не являющиеся ссылками

`exp` = `android:exported="true"`. "No permission" означает, что в манифесте ничего не объявлено; проверки вызывающего на уровне кода названы там, где найдены. Количества: 32 aliases, 23 activities, 18 services, 18 receivers, 12 providers экспортируются в манифесте consumer (found).

### 7.1 Мосты Meta-приложений и проверки вызывающего

| Компонент | Действия / extras | Защита | Уровень |
|-----------|-------------------|--------|---------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | нет (явный запуск) | exp, без permission; проверка вызывающего `X/JNg.A03(context, intent)`, лог `Failed caller check` -> `setResult(0)`; при успехе загружает логи (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | extras `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, без permission; проверка вызывающего; лог `rejected retired Silent QR linking mode` | found; назначение (привязка smart-glasses / Meta companion) inferred |
| `instrumentation.product.api.InstrumentationService` | action `com.whatsapp.instrumentation.REQUEST` | exp, без permission; provider `InstrumentationProvider` не экспортируется (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | extras `qr_data`, `return_result_only`, `companion_platform_display` | exp, без permission; проверка `getCallingPackage()` ("untrusted caller"); AB 38033 (0x9491), имя из лога `enable_orbit_companion_link is off, linking nothing` | found (имя в логе); кода нет в каталоге 2.26.35.8 |

Класс allowlist вызывающих `X/JNg` (2.27.2.2): содержит публичную цепочку Meta Android code-signing CA и allowlist пакетов, включающий `com.facebook.stella_debug`. Записи `<meta-data>` манифеста используют модель `fbpermission` (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). Блок `<queries>` перечисляет `com.facebook.stella_debug` и `com.meta.testing` (тестовые companion-приложения Meta; назначение inferred).

### 7.2 Providers без permission в манифесте (проверки на уровне кода)

| Provider | Authority / строка permission | Примечания |
|----------|-------------------------------|------------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, контракты пагинации |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, выпуск auth-token; отказывает companion и неактивным аккаунтам |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | family-of-apps; пути URI не перечислены |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | возвращает `FEATURE_DISABLED`, когда выключено |
| `PixelBestiesApiContentProvider` | permission манифеста `com.google.permission.besties.API` | интеграция с Google Pixel |
| `ExportMigrationContentProvider` | permission манифеста `com.apple.movetoios.ACCESS` | перенос с iOS на Android |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | read permission `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | миграция |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | нет | сторонний API стикеров; см. `WA_STICKERS.md` |

Всё found (research archive, 2.27.2.2). Это межприложенческие интерфейсы, а не отладочные функции.

### 7.3 Services и receivers

| Компонент | Action | Примечания | Уровень |
|-----------|--------|------------|---------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, прокладка привязки Garmin | - | вызывающие неизвестны помимо имён | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | handshake автозаполнения OTP; проверяет "OTP intent has no caller info"; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | то же семейство handshake | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | push-канал | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | запрос phone-id семейства | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | перенос аккаунта Google | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | жизненный цикл | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | защищён `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | защищён `android.permission.DUMP` | found |

Неэкспортируемые receivers уведомлений (например, `DeclineIntentReceiver` с `com.whatsapp.calling.hangup_call`, `reject_call`; `AlarmBroadcastReceiver` с `com.whatsapp.action.DAILY_CRON`) не несут debug-действия (found). Динамические вызовы `registerReceiver` не перечислялись.

### 7.4 Хуки share, стикеров, голоса и системы

| Компонент | Action | Примечания |
|-----------|--------|------------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| alias `SetAsProfilePhoto` -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | alias отключён в манифесте, включается в рантайме (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `SENDTO` / `VIEW` на `sms`, `smsto` | exp |

Кастомные permissions, объявленные обоими приложениями (все уровня signature, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Компоненты, включаемые в рантайме, и debug-поверхность

### 8.1 Компоненты, поставляемые с `enabled="false"` и включаемые через `setComponentEnabledSetting`

| Компонент | Включатель (2.27.2.2) | Gate | Уровень |
|-----------|-----------------------|------|---------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, лог `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, имя в каталоге `ENABLE_ANDROID_AUTO_UI_UPGRADE`, по умолчанию `false`, имя inferred) плюс проверка установки Android Auto; включатель есть и в Business | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, лог `MetaAiEngagementBoostReconciler/setEnabled` | config 45252 (0xb0c4) / 45268 (0xb0d4); имена `unknown` | found |
| `metaai.FbQpImageDraftCapability` (action `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, лог `MetaAiQpDraftCapabilityReconciler/reconcile` | config 42608 (0xa670); имя `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; только Индия | found |
| `migration.export.ui.ExportMigrationActivity` (action `com.whatsapp.intent.action.migrate.ios.START`, permission `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| Launcher-алиасы `AppIcon01` .. `AppIcon14` | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | альтернативные иконки; выбор не прослежен | found |

### 8.2 Debug- и dev-activities, объявленные в манифесте

| Компонент | Экспорт | Примечания |
|-----------|---------|------------|
| `backup.debugscreen.BackupDebugActivity` | нет | пункт "Backup Info" в `SettingsGoogleDrive` только когда AB 35525 (0x8ac5) включён и нет запуска под Sapienz |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | нет | launcher-классы `X/CZa`, `X/Cch`, `X/CAm`; gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | нет | вызывающие `X/K3K`, `X/K1v`, `X/Hrn`; gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | нет | extras `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; AB 1777 управляет dev-видом; pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | нет | extras `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | нет | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (по умолчанию 3) выбирает стартовый экран кросс-платформенного импортёра |
| `debug.core.library.DebugToolsActivity` | класс отсутствует | `setClassName` из `HomeActivity` (пункт меню `menuitem_debug_new` 0x7f0b2add, есть в `public.xml`, но ни в одном `res/menu`), `X/4yO`, `X/TZ9` и четырёх классов регистрации/согласия; activity вырезана (inferred: debug-меню существует только во внутренних сборках); родственные имена (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) также отсутствуют |

Ни один экспортируемый компонент на уровне манифеста не принимает extra `debug` или `test` (found для искавшихся строк). Найденные extras с debug в имени — это упомянутый выше `OSMOSIS_DEBUG_INITIAL_SCREEN`, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 использований, переопределение внешнего вида) и `com.whatsapp.action.FORCE_REPLACE` (повторная регистрация FCM в `RegistrationIntentService`).

### 8.3 Хуки тестового окружения (found; для установки нужен adb или root)

| Свойство | Читатель | Эффект |
|----------|----------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (кэшируется через `/system/bin/getprop`) | детектор Meta Sapienz; скрывает "Backup Info" |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | режим E2E; `AbstractAppShellDelegate.onCreate` пишет в лог `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | метаданные Meta CI для логирования и конфигурации; заголовок `X-FB-E2E-Config` встречается в 3 классах |
| JVM-свойство `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (лог `RegistrationE2ETestUtils`) | тестовый путь сбора возраста в `X/OhH`, `X/Ofy`, `X/O52` |
| `wa.e2e.injectSyntheticPcm` (по умолчанию true при читаемости) | `JNIUtils.getE2eInjectSyntheticPcm()` | инъекция синтетического PCM в VoIP; нативный эффект `unknown` |

Те же строки есть в сборке Business (подсчитано в smali).

### 8.4 Ссылки Jest E2E `wajest://` (строки found; в release мертвы, inferred)

Строки: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected`, пункт 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. Схемы `wajest` нет ни в одном манифесте, класса `JestE2EDeepLinkActivity` в smali нет, а пункт меню 0x66 никогда не добавляется в `onCreateOptionsMenu`. Сообщение guard говорит, что ссылки игнорируются, если сборка не debug или SMOKE, поэтому автоматизация Jest в этом release вырезана (`inferred`).

### 8.5 Прочие факты манифеста

- `android:debuggable="false"` в обоих манифестах, `testOnly` нет, `allowBackup="true"` (found).
- Фильтра `SECRET_CODE` / `android_secret_code` и обработки dialer `*#*#` не найдено; `rg SECRET_CODE` попадает только в несвязанные классы UI секретного кода ChatLock (found для искавшихся строк, не для нативных библиотек).

---

## 9. Перекрёстные ссылки

| Тема | Отчёт |
|------|-------|
| Регистрация, OTP и ссылки под gate регистрации, полный список экспорта манифеста | `WA_ACCOUNT_LESS_SURFACE.md` |
| Staged и dev/beta-активаторы ссылок с состоянием по умолчанию | `WA_DEV_BETA_FEATURES.md` |
| Broadcast Phoenix `br_verify_card_deeplink` (с ограничением по пакету) и Bloks-действия `OpenUniversalLink` | `WA_SERVER_DRIVEN_UI.md` |
| Ссылка code-linking и nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, incognito | `WA_META_AI.md` |
| Ссылка-приглашение в организацию | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` и providers стикеров | `WA_STICKERS.md` |

---

## 10. Примечания / ограничения

Только статический анализ (манифест apktool и smali деревьев consumer и Business 2.27.2.2, плюс исследования research archive для 2.26.35.2, 2.26.35.8 и 2.26.49.6). Ни одна ссылка не разрешалась на устройстве, трафик не перехватывался; каждое утверждение о "достижимости" — `inferred` из формы фильтров и control flow. Повторно проверено для этого отчёта на 2.27.2.2 (разбор манифеста): количества фильтров, наборы схем/хостов, фильтры alias и activities, количества экспортируемых компонентов, флаг debuggable, redirect actions, наличие компонентов моста и Orbit. Всё остальное в разделах 4, 6, 7 и 8 взято из исследований smali research archive для 2.27.2.2 и заново не читалось.

Неизвестное или непроверенное:

| # | Пункт |
|---|-------|
| 1 | Research archive насчитывает 57 различных хостов `whatsapp://`; разбор манифеста здесь даёт 56. Причина расхождения на единицу не установлена |
| 2 | Каталог по маршрутам (раздел 5) относится к 2.26.35.2; 174 прямых / 5 маршрутов парсера не перезапускались на 2.27.2.2 или Business, поэтому добавления, удаления и смены gate неизвестны |
| 3 | Код и имя флага, управляющего резолвером "DFA" |
| 4 | Обработчик и gate для кодов за пределами 276 (hatch, caravan, vpc, incognito, subscriptions) |
| 5 | Gates для `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, хостов `s`/`r` помимо имён reject reason |
| 6 | Отправитель `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (строка не является константой smali) |
| 7 | Потребитель карты вариантов bug-bash в читателе AB-prop (пользователи `X/JLQ` не прослежены) |
| 8 | Разрешается ли `https://wa.me/bugbash` как описано (inferred из списка `pathPattern`, не запускалось) |
| 9 | Значение `whatsapp-plus` в `X/Hsh` и существует ли ещё `wa.me/qr/` в парсере (строка `wa.me/qr` в `X/Hsh` не найдена; присутствовала в 2.26.49.6) |
| 10 | Имена AB-prop для 38033, 45252, 45268, 42608 (нет в каталоге 2.26.35.8); 1777, 4560, 26387 — имена, перенесённые из более старой сборки |
| 11 | Gates запуска для dogfooder diagnostics, debug-activities managed-account, включаемых в рантайме виджетов, UPI receiver, activity экспорта iOS |
| 12 | Пути URI providers family-app и частичные имена методов provider Orbit не перечислены |
| 13 | Динамические компоненты `registerReceiver` не перечислены; обработка dialer-кодов в нативных библиотеках не искалась |
| 14 | Обработчики Business проверены только по наличию строк и diff манифеста, не прочитаны по каждому обработчику |
| 15 | Имеет ли атрибут autoVerify у `whatsapp://consent` какой-либо эффект на кастомной схеме (inferred: нет) |

Обфусцированные id в этом отчёте (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) действительны только для 2.27.2.2; более старые id помечены своей версией и для любой другой сборки должны заново определяться по строкам.
