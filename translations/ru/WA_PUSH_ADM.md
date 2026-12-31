<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# WhatsApp Push Notifications and Amazon Device Messaging — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** каналы push-доставки Android (FCM/GCM, предустановленный Meta FBNS, удалённый путь Amazon Device Messaging), регистрация и хранение токенов, конфигурационные IQ `urn:xmpp:whatsapp:push`, ключ шифрования push-нагрузки, разбор входящих push (типы `nt`), регистрационный OTP, доставляемый через push, обработка push при выходе из аккаунта и что изменилось в 2.27.2.2

---

## 1. Обзор

WhatsApp Android получает push-сообщения для пробуждения и с содержимым максимум по трём каналам провайдеров. Постоянный сокет chatd (см. `WA_NOISE_TRANSPORT.md`) несёт все настоящие станзы; push — это внеполосный путь, который будит остановленный клиент, доставляет короткую (опционально зашифрованную) подсказку или несёт регистрационный OTP.

| Канал | Провайдер | Точка входа клиента (2.27.2.2) | Присутствует в 2.27.2.2 | Уровень |
|---------|----------|-------------------------------|------------------|------|
| FCM (метка в логе `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | да, consumer и Business | `found` |
| FBNS (метка в логе `FBNS`) | Meta Facebook Notification Service через предустановленное системное приложение Meta | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), менеджер токенов `X/20c` | да, consumer и Business; только клиентская часть, сам сервис FBNS в APK отсутствует | `found` |
| ADM (Amazon Device Messaging) | Amazon | нет | **нет**: нет классов SDK, ресивера, разрешения, `assets/api_key.txt`; строка `adm` сохранилась только как значение enum платформы в push-конфиге (раздел 4.3) | `found` (отсутствие) |
| Вендорский push HMS / Xiaomi / OPPO / vivo | разные | нет | нет пути SDK-пакета ни в одной smali-директории; единственные записи `huawei` в манифесте — разрешения для бейджей лаунчера (раздел 2.3) | `found` (отсутствие) |

Push используется для четырёх задач (все `found`, если не указано иное):

| Задача | Механизм | Раздел |
|-----|-----------|---------|
| Пробуждение для сообщений / звонков | FCM data-сообщение, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| Регистрационный OTP | тихое FCM data-сообщение с `registration_code`, возвращается как `push_code` | 8 |
| Разблокировка (резервные IP, конфиг, список прокси) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` раздел 5.3 |
| Служебные действия при выходе / удалении аккаунта | отключение/повторное включение `LogoutPushManager`, push-конфиг `<clear>` | 9 |

Перекрёстные ссылки вместо дублирования: поля нагрузки unblocking описаны в `WA_CENSORSHIP_CIRCUMVENTION.md` (написан для 2.26.41.6, транспорты там перечислены как `ADM`, `GCM`, `FBNS`; раздел 7 исправляет это для 2.27.2.2); поток регистрации `/v2/*` и размещение `push_token` — в `WA_ACCOUNT_SECURITY.md`; экспортируемая поверхность манифеста (включая удаление ресивера ADM) — в `WA_ACCOUNT_LESS_SURFACE.md`; пространства имён станз — в `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`, «Push-notification tokens»).

Основа доказательств: данные research archive для 2.26.36.1 (цикл регистрационного push, перекрёстная ссылка на Cobalt), 2.26.38.10/2.26.41.6 (ключ ADM), 2.26.49.6 и 2.27.2.2 (отсутствие ADM). Всё, помеченное `2.27.2.2 check`, было перечитано напрямую в деревьях apktool 2.27.2.2 (consumer и Business) для этого отчёта. Весь анализ статический.

---

## 2. Поверхность манифеста (2.27.2.2)

### 2.1 Push-компоненты

| Компонент | Тип | Exported | Условие | Примечания |
|-----------|------|----------|------|-------|
| `com.whatsapp.infra.push.GcmListenerService` | service | нет | intent `com.google.firebase.MESSAGING_EVENT` | приёмник сообщений FCM; расширяет `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | нет, `directBootAware` | `MESSAGING_EVENT` | точка входа библиотеки по умолчанию, также объявлена |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | нет | `BIND_JOB_SERVICE` | задача получения токена / повторной отправки конфига (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | да | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | да | нет; категория `com.whatsapp` | action `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | нет | нет | регистраторы: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | нет | нет | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

Всё `found`, `2.27.2.2 check`. Business `com.whatsapp.w4b` содержит тот же набор (те же имена классов, тот же проект FCM, раздел 3.1).

### 2.2 Разрешения

| Разрешение | Назначение | Присутствует |
|------------|-----|---------|
| `com.google.android.c2dm.permission.RECEIVE` | приём FCM (устаревшее разрешение c2dm, всё ещё запрашивается) | consumer, Business |
| `android.permission.POST_NOTIFICATIONS` | runtime-разрешение на уведомления Android 13+ | consumer, Business |
| `android.permission.WAKE_LOCK` | wakelock обработки push | consumer |
| `android.permission.FOREGROUND_SERVICE*` | типизированные foreground-сервисы | consumer |
| `com.amazon.device.messaging.permission.RECEIVE` | приём ADM | **отсутствует** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | пользовательское разрешение ADM | **отсутствует** (больше не объявлено, см. `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | старое пользовательское разрешение GCM | отсутствует |

### 2.3 Проверки отсутствия (2.27.2.2 check, `found`)

| Проверка | Результат |
|-------|--------|
| `assets/api_key.txt` (JWT Amazon ADM) | отсутствует, consumer и Business (нет `api_key*` в `assets/`) |
| smali grep по `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` | 0 совпадений, во всех директориях и манифесте |
| smali grep по `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` | 0 совпадений |
| `huawei` в манифесте | 3 записи, все `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (бейдж иконки лаунчера, не push) |
| оставшиеся строки Amazon | allowlist установщиков `com.amazon.venezia` (`X/JQo`, ротация с `X/J1l` в 2.26.49.6) и запись `<queries>` `in.amazon.mShop.android.shopping` (consumer строка 96, Business строка 100); ни то, ни другое не относится к push |

---

## 3. Путь регистрации FCM

### 3.1 Идентичность Firebase (`found`, 2.27.2.2 check)

| Значение | Ресурс (`res/values/strings.xml`) | Примечания |
|-------|-------------------------------------|-------|
| GCM sender id / номер проекта `293955441834` | `gcm_defaultSenderId` | одно и то же значение в consumer и Business |
| Firebase app id `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | одно и то же значение в consumer и Business |
| Firebase project id `whatsapp-messenger` | `project_id` | |
| Firebase API key | `google_api_key`, `google_crash_reporting_api_key` | значение здесь не воспроизводится (встроенный ключ, только по адресу) |
| `firebase_analytics_collection_deactivated` = true | manifest `<meta-data>` | сбор Firebase Analytics отключён |

Тот же номер проекта является номером облачного проекта Play Integrity (данные research archive 2.26.36.1, `setCloudProjectNumber`); см. `WA_CLIENT_INTEGRITY.md`. Обе сборки содержат один и тот же Firebase app id, поэтому клиент Business регистрирует свой токен в consumer-приложении Firebase (`found` в ресурсах; влияние на серверную маршрутизацию `unknown`).

### 3.2 Жизненный цикл токена (2.27.2.2 check, `found`, если не указано иное)

| Шаг | Класс (2.27.2.2) | Поведение |
|------|------------------|-----------|
| Триггер | `RegistrationIntentService` (база `X/1zU`, рабочее тело `X/1zT`) | job-сервис; логирует `RegistrationIntentService/onHandleWork/finished`; неизвестный action интента логирует `GCM: registration intent action was unknown` |
| Инициализация Firebase | `X/1zT` | `GCM: Init firebase success:` |
| Получение токена | `X/1zT` `blockThreadAndGetToken` | блокирует рабочий поток на задаче Firebase; тег watchdog `gcm-get-token-stuck` (константа таймаута `0x1e` = 30, единица не определена) |
| Результат токена | `X/OHd` | читает `registrationId` из результирующего интента; логирует `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` |
| Сохранение | `X/OHd` | пишет `c2dm_reg_id` (строка токена) и `c2dm_app_vers` (int, версия приложения на момент регистрации) |
| Обнаружен новый токен | `X/OHd` | логирует `GCM: sending client config due to new token`, ставит `saved_gcm_token_server_unreg` = true, пока сервер не получит токен, затем отправляет IQ push-конфига (раздел 4) |
| Другие причины повторной отправки | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (конфиг отправляется повторно при изменении состояния mute или версии нагрузки call push) |
| Устаревший токен | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Сбой безопасности | `RegistrationIntentService.A04` | `SecurityException`, сообщение которого содержит `com.google.android.c2dm.permission.RECEIVE` или `process is bad`: логирует `GCM: security exception caught; switching to long-connect` и вызывает `X/1e7.A03` (очищает prefs регистрации GCM); затем клиент полагается на постоянный сокет вместо push |

### 3.3 Куда попадает токен (`found`, 2.27.2.2 check)

| Приёмник | Класс | Как |
|------|-------|-----|
| IQ push-конфига `<config>` для платформы `gcm` | `X/E2r` (consumer), `X/DIF` (Business) | раздел 4 |
| Регистрационный `push_token` (аттестованные вызовы `/v2/*`) | `X/O52` (RegistrationHttpManager) | читает `c2dm_reg_id`, кладёт `push_token` в карту запроса (длина UTF-8 байтов проверяется) |
| Отключение push при выходе | `LogoutPushManager` | читает `c2dm_reg_id`; лог `/no gcm token available, skipping`, если пусто |
| Мульти-аккаунт | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. IQ push-конфига (`urn:xmpp:whatsapp:push`)

Пространство имён `urn:xmpp:whatsapp:push` («Push-notification tokens») — одно из 29 литералов пространств имён с префиксом (`WA_XML_STANZAS.md`). В 2.27.2.2 найдены три построителя (`found`); имена атрибутов станз — литералы в построителях, формы ответов `unknown`.

### 4.1 Установка конфига (`X/E2r.A00`, Business `X/DIF`)

Строка лога построителя: `Sending config for platform:`. Форма узла (реконструирована по литералам построителя; валидаторы в стиле схемы с диапазонами min/max):

| Элемент | Атрибут / дочерний | Тип / диапазон в коде | Значение (по именам) |
|---------|-------------------|---------------------------|--------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | запрос |
| дочерний config (`config`) | `id` | строка (токен / регистрационный id) | push-регистрационный id |
| | `platform` | enum `adm`, `fbns`, `gcm` | канал провайдера |
| | `pkey` | строка, диапазон `0..` ограничен | ключевой материал push-нагрузки (раздел 5) |
| | `num_acc` | целое до 2^53-1 | число аккаунтов на устройстве |
| | `app_mute` | целое, замечены границы `0x40` / `0x400` | флаг настроек mute на уровне приложения |
| | `settings` | целое | битовое поле push-настроек (семантика не определена) |
| | `voip_payload_type` | целое | версия нагрузки call push (ср. лог `calling push payload version`) |
| (константы валидатора) | enum из 4 числовых строк и enum `0`,`1`,`2` | | значение не определено (раздел 12) |

Какое поле соответствует какому диапазону валидатора, прочитано из констант построителя; точная вложенность атрибутов/дочерних элементов не прослежена узел за узлом (`inferred` для раскладки выше, `found` для существования каждого литерала).

### 4.2 Получение конфига (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; класс `X/1od extends X/0T1` принимает одну строку (значение атрибута `version`). `found`; потребитель ответа не прослежен.

### 4.3 Очистка конфига (`X/Jyh`, Business `X/Buh`)

Строка лога `Sending clear config for platform:`; узел `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. Место вызова находится в потоке удаления аккаунта (`RemoveAccountActivity`, с вызовом MEX `MultiAccountRevokeAccount` в том же классе; doc id `25846242091639661`, research archive `Querys/mex/managed-account.md`). Передаётся `gcm`. Валидатор платформы для `clear` — отсортированный enum из 14 значений (`gcm` — его индекс 6):

| Значение | Прочтение (выведено из имён; в коде не документировано) |
|-------|--------------------------------------------------------|
| `fbns` | Meta FBNS (этот клиент) |
| `gcm` | Google FCM (этот клиент) |
| `apple`, `apple_dev`, `apple_inhouse` | сборки iOS APNS production / development / enterprise |
| `ent` | enterprise-сборка |
| `fb` | приложение семейства Facebook |
| `smbi`, `smbi_dev` | приложение iOS Business production / development |
| `web` | web push |
| `wns` | Windows notification service |
| `worki`, `worki_dev`, `worki_inhouse` | iOS-варианты семейства Workplace |

`adm` **отсутствует** в enum `clear`, но присутствует в enum set-config (4.1, 4.4). `found` для литералов, `inferred` для каждого прочтения в правом столбце.

### 4.4 Остаток ADM (2.27.2.2 check)

Литерал `adm` остаётся в enum платформы set-config (`X/E2r`, значения `adm`, `fbns`, `gcm`), хотя клиентский код ADM не поставляется, а в enum `clear` (4.3) нет `adm`. Состояние: `found` (литерал); то, что enum является общим enum серверной схемы, а не живым клиентским путём, — `inferred`. В проверенных деревьях ни один путь кода не выбирает `adm`.

---

## 5. Ключ шифрования push-нагрузки

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, `found` для фактов ниже):

| Факт | Деталь |
|------|--------|
| Ключ | 32 случайных байта (`const 0x20`), лог `PushEncryptionHelper/created new shared secret` |
| Хранение | pref `push:push_pkey_data` (хранится как JSON-массив, разбирается в `getSavedPKey`; сбой разбора логирует `getSavedPKey failed to parse`) |
| Время генерации | pref `push:push_pkey_generate_ts` |
| Срок действия | ключ пересоздаётся, когда старше `0x9a7ec800` мс = 2 592 000 000 мс = **30 дней** (`isKeyExpired yes`) |
| Синхронизация с сервером | `pKey hash mismatch with server` логируется, когда хеш, сообщённый сервером, отличается; ключ отправляется как `pkey` в IQ push-конфига (4.1) |
| Точки входа расшифровки | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (ошибки: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (мульти-аккаунт: пробует pKey каждого неактивного аккаунта) |
| Формат на проводе | JSON-объект с ключами `payload`, `IV`, `tag` (читается в `X/O3E`) |

Шифр и KDF здесь не названы литералом; AES-GCM — `inferred` по именам полей `IV`/`tag` (тот же вывод, что в `WA_CENSORSHIP_CIRCUMVENTION.md`). Связь между хешем `pkey` и полями FCM `enc_p/enc_iv/enc_c/enc_t` (раздел 6.1) не установлена.

---

## 6. Входящий push

### 6.1 Ключи данных FCM, читаемые `GcmListenerService.onMessageReceived` (2.27.2.2 check, `found`)

| Ключ | Группа | Использование |
|-----|-------|-----|
| `from`, `message_type`, `collapse_key` | конверт FCM | обычные метаданные FCM |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | приоритет FCM | логируются как `originalPriority`, `deliveredPriority`, `providerSentTime`; защита `Invalid sent time:` |
| `pim` | WhatsApp | JSON `push_infra_metadata`; читается ключ `pjid`; невалидный JSON логирует `invalid push_infra_metadata:` |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | push id, `ip`, id клиентской сессии (`sessionId`), информация о маршрутизации (`routingInfo`), `notifyOnFailure` (сравнивается с `"1"`) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | пакетирование / тайминг; `pushTs` |
| `pn` | WhatsApp | присутствует в 2.26.36.1 и 2.27.2.2 (значение не определено) |
| `registration_code` | WhatsApp | регистрационный OTP (раздел 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | поля зашифрованной нагрузки (флаг `has encPayload` в логах) |
| `data_payload_title`, `data_payload_body` | WhatsApp | поля отображаемого текста |
| `pf` | WhatsApp | логируется как `pf=`; значение не определено |

Теги логов обработки: `IncomingPushHandler/pushWait type=` с типом `group`, `1to1` или `call` плюс `heldMs` / `budgetMs` (ожидание с ограничением по времени для каждого класса push); `PushProcessingReturnManager/waitForProcessing interrupted`; для обработки push берётся wakelock (`acquiring push processing wakelock for`). Числовые бюджеты не определены.

### 6.2 Обработчик и метки транспорта (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` логирует `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. Метка — `FBNS`, если push пришёл по пути FBNS, иначе `GCM`.

Изменение относительно 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: транспорты `ADM`, `GCM`, `FBNS`): набор меток в 2.27.2.2 — **только `FBNS` / `GCM`**; строка `ADM` в обработчике отсутствует (`found`, 2.27.2.2 check). Другие prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; ключи метрик `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 Типы нагрузки `nt` (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Читаемые ключи нагрузки | Эффект |
|------|-------------------|--------|
| `message` | `from_jid`, `display_name`, `sender_pn` | подсказка о сообщении 1:1 |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | подсказка о групповом сообщении |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | входящий звонок 1:1 |
| `voip_call_offer_group` | то же, что выше, плюс `group_jid` | входящий групповой звонок |
| `call_terminate` | `call_id` | отменяет ожидающий push звонка |
| `wfac_ban` | `decision` | push с решением о бане (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | см. `WA_CENSORSHIP_CIRCUMVENTION.md` раздел 5.3 |
| `pre_reg`, `post_reg` | собираются в карту с `registration_code`, `content_title`, `content_text`, `push_payload` | push фазы регистрации |
| `reserved_username_activation` | `version`, `event_id` | **новое в этом отчёте**: подсказка об активации резервирования username (класс `X/Mt5`, строится из `nt`, `version`, `event_id`); ранее не было в research archive и других документах; наличие в более ранних версиях не проверялось |
| всё остальное | | логируется `PushPayloadParser/fromJSON unknown nt:` |

`reserved_username_activation` соответствует состоянию `RESERVED` username (`WA_USERNAME.md`), но серверный триггер и клиентский потребитель `X/Mt5` не прослежены (связь `inferred`).

---

## 7. FBNS (предустановленный push Meta)

FBNS — клиент Facebook Notification Service, который приложения Meta используют через предустановленное системное приложение. WhatsApp содержит только клиентскую часть (`found`, 2.27.2.2 check, consumer `X/20c`, Business `X/1zr`).

| Элемент | Деталь |
|------|--------|
| Ресивер | `WAFbnsPreloadReceiver`, exported, без разрешения; executor с wakelock (`FBNSPreloadWakefulExecutor/Notification skipped` при отбрасывании) |
| Интент регистрации | `com.facebook.rti.fbns.intent.REGISTER` с extras `pkg_name`, `appid` |
| Целевые сервисы | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (предустановка Meta/Oxygen), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (пакет `com.oculus.vrshell`; `com.oculus.horizon` также совпадал) |
| Менеджер токенов | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; маркеры трассировки `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Ошибка | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Значение платформы на сервере | `fbns` (enum set-config и 14-значный enum clear, раздел 4) |

Предустанавливает ли какое-либо поставляемое устройство сервис FBNS для WhatsApp и какой из токенов выигрывает, когда есть и токен FCM, и токен FBNS, — поведение времени выполнения/сервера и `unknown`.

---

## 8. Регистрационный OTP через push

Поток регистрации `/v2/*` может доставлять код подтверждения как тихий push вместо SMS/голоса. Связка на стороне Android перепроверена на 2.27.2.2 (`found`); механика транспорта ниже клиента Android (Google check-in, MCS, APNS) `inferred` из эталонного клиента Cobalt и в APK отсутствует.

| Шаг | Данные research archive 2.26.36.1 | 2.27.2.2 check |
|------|--------------------------|----------------|
| Токен объявляется | `push_token` из pref `c2dm_reg_id` на `/v2/exist` и аттестованных эндпоинтах (класс `I0R`) | `X/O52` читает `c2dm_reg_id`, кладёт `push_token` |
| OTP-push | ключ данных FCM `registration_code` читается в `GcmListenerService` | тот же ключ в `GcmListenerService`; также обрабатывается в `X/O3E` (карта `pre_reg`/`post_reg`), `X/F6r`, `X/0DE`, `X/OYW` |
| Мост через pref | `registration_push_notif_code` (класс `IP0`) | имя pref присутствует в `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` |
| Отправка | `push_code` в запросе кода, pref очищается после проверки exist | литерал `push_code` в `com.whatsapp.registration.ui.task.RequestCodeRepository` |

Поверхность параметров запроса/ответа и таблица эндпоинтов `/v2/*` — в `WA_ACCOUNT_SECURITY.md`; повторная проверка research archive для 2.27.2.2 не обнаружила изменений поведения относительно 2.26.49.6 для этой поверхности, только ротацию id классов. Оборачивают ли `enc_p/enc_iv/enc_c/enc_t` сам OTP или только метаданные — `unknown`.

### 8.1 Механика на основе Cobalt (`inferred`, не проверялась, исследование research archive 2.26.36.1)

| Этап | Деталь (из Java-реимплементации Cobalt, не из APK) |
|-------|--------------------------------------------------------------------|
| Google check-in | сжатый gzip protobuf `AndroidCheckin` на эндпоинт check-in Google возвращает id устройства и токен безопасности |
| Firebase Installations | JSON-запрос возвращает подтверждённый FID и токен авторизации (FID = 17 случайных байт, старший ниббл `0111`, URL-safe base64, 22 символа) |
| `c2dm/register3` | form POST с `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` возвращает регистрационный токен FCM |
| Поток MCS | TLS на `mtalk.google.com:5228`, байт версии `41`, фреймы `[tag][varint len][protobuf]`, теги `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; heartbeat каждые 10 минут; OTP приходит как запись `app_data` `registration_code` в `DataMessageStanza` |
| iOS APNS | топики `net.whatsapp.WhatsApp(.voip)` и `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP в JSON-поле NOTIFICATION `regcode`; активация устройства с утёкшей цепочкой FairPlay (только Cobalt, кода iOS в этом APK нет) |

Ничего из этого не `tested`; APK не содержит клиент Google check-in/MCS (он живёт в Google Play Services) и не содержит кода APNS.

---

## 9. Обработка push при выходе и в мульти-аккаунте

| Элемент | Деталь | Уровень |
|------|--------|------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | при soft logout отключает GCM push для аккаунта (`disable`), включает снова при откате; ждёт переподключения XMPP (до 5000 мс, `awaitXmppReconnect`); логирует параметры push: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; пропускает, когда xmpp не подключён или нет токена (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; research archive 2.26.41.6: `WA_ACCOUNT_SECURITY.md` |
| Удаление аккаунта | `RemoveAccountActivity` отправляет `<clear platform=gcm>` (4.3) | `found` |
| Добавление мульти-аккаунта | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Неактивные аккаунты | `decryptPushPayloadForInactiveAccounts` пробует pKey каждого неактивного аккаунта | `found` |

Push-конфиг несёт `num_acc`, поэтому сервер узнаёт число аккаунтов на устройстве (`inferred` по имени атрибута).

---

## 10. Локальное хранилище

| Файл / pref | Ключ | Значение | Владелец | Уровень |
|-------------|-----|-------|-------|------|
| prefs WhatsApp (имя файла не определено; читается через `X/0Eo.A02`) | `c2dm_reg_id` | регистрационный токен FCM | WhatsApp | `found` |
| | `c2dm_app_vers` | версия приложения на момент получения токена | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | токен ещё не подтверждён сервером | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | токен FBNS и служебные данные | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | ключ нагрузки и время создания | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | служебные данные доставки | WhatsApp | `found` |
| | `registration_push_notif_code` | полученный регистрационный OTP (очищается после использования) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | кэшированный токен FCM (хранилище Firebase IID) | Firebase SDK, не код WhatsApp | `found` (дамп устройства 2.26.47.x) |
| `com.google.firebase.messaging.xml` | флаг инициализации | | Firebase SDK | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | id установки Firebase, кэш токена авторизации | | Firebase SDK | `found` (дамп устройства 2.26.47.x) |

Значения здесь не записываются. Перекрёстная ссылка: `WA_LOCAL_STORAGE.md` (инвентарь prefs). Очистка: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) удаляет `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg`.

---

## 11. История Amazon Device Messaging и изменения 2.27.2.2

### 11.1 Хронология ADM

| Версия | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Уровень | Источник |
|---------|-------------------------|-----------------------------|------|--------|
| 2.26.36.1 | нет `api_key.txt` | не проверялось | `found` | research archive |
| 2.26.38.10 | **новый** `assets/api_key.txt` (единственный новый текстовый ассет относительно 36.1); классы ADM SDK `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; строка `com.amazon.venezia` | н/д | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` отсутствует | `found` | research archive |
| 2.26.41.6 | `api_key.txt` всё ещё присутствует (та же форма JWT) | | `found` | research archive |
| 2.26.49.6 | **исчез**: нет `api_key.txt`, нет классов ADM (smali grep + поиск по 125 173 классам), нет разрешения или ресивера ADM | 2.26.49.5 чисто | `found` | повторная проверка research archive 2026-12-10 |
| 2.27.2.2 | по-прежнему отсутствует (проверка этого отчёта, раздел 2.3) | по-прежнему отсутствует | `found` | 2.27.2.2 check |
| 45.10 до 48.10 | версия удаления между 41.6 и 49.6 | | `unknown` | не проверялось |

### 11.2 Чем был ключ ADM (исторически, 38.10 / 41.6)

`assets/api_key.txt` был компактным JWT (`RSA-SHA256`, издатель Amazon, тип `APIKey`), который SDK ADM требует для регистрации (его читает `ADM.startRegister()`). Это публичная клиентская конфигурация, не секрет: пакет `com.whatsapp`, client id Amazon OAuth, id семейства приложений/приложения/варианта приложения, эндпоинты `https://www.amazon.com/ap/oa` (авторизация) и `https://api.amazon.com/auth/o2/token` (обмен токена), а также SHA-256 сертификата подписи WhatsApp (`appsigSha256`), привязывающий его к APK. `found` для декодированных полей (research archive, 38.10 и 41.6); подпись и сырой JWT не сохраняются.

Назначение: push на устройствах Amazon (планшеты/телефоны Fire, установки из Amazon Appstore) без Google Play Services. Это `inferred` из стандартной интеграции ADM (`api_key.txt` + `ADMMessageReceiver`) и остаётся `inferred`; проверить это больше не на чем. Это не была интеграция «Login with Amazon» или шоппинга (`business_has_shopping_flow` / `fab_shopping` — несвязанные коммерческие флаги Business). Ключ в этом цикле поставлялся только в consumer-сборку; утверждение «только consumer» из `Etc/wa-vs-business-comparison.md` 38.10 больше не выполняется (ни в одной сборке в 2.27.2.2 нет ADM).

### 11.3 Что изменилось, одной таблицей

| Область | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Уровень |
|------|-----------|-----------|----------|------|
| Ассет ключа ADM | есть | нет | нет | `found` |
| Классы SDK ADM / ресивер | есть | нет | нет | `found` |
| Пользовательское разрешение `RECEIVE_ADM_MESSAGE` | объявлено | не перечислено повторно | **не объявлено** | `found` |
| Метки транспорта входящего push | `ADM`, `GCM`, `FBNS` | не перечитывалось | `FBNS`, `GCM` | `found` (41.6 по `WA_CENSORSHIP_CIRCUMVENTION.md`, 2.27.2.2 по этой проверке) |
| Enum платформы push-конфига | не читалось | не читалось | `adm`, `fbns`, `gcm` (литерал `adm` остаётся) | `found` |
| Компоненты FCM | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | не перечитывалось | тот же набор, те же имена | `found` |
| FCM sender / app id | `293955441834` | подтверждено (`push-registration`) | то же | `found` |
| Набор `nt` в `PushPayloadParser` | 9 значений (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | не перечитывалось | эти 9 плюс `reserved_username_activation` | `found` |
| Обфусцированные id | обработчик входящего push `C28912ChD`/парсер `CLl` (как названо в `WA_CENSORSHIP_CIRCUMVENTION.md`) | | `X/O3E` (Business `X/QMF`) | ротируется с каждой сборкой |
| Id регистрационных классов | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | ротируется с каждой сборкой |

---

## 12. Ключевые различия

| Не путать | С | Различие |
|----------------|------|------------|
| Литерал платформы `adm` ADM (всё ещё присутствует) | рабочая поддержка ADM | литерал — значение enum схемы; клиентский код ADM, ключ или запись манифеста не поставляются |
| Токен FCM (`c2dm_reg_id`) | `push:push_pkey_data` | токен адресует устройство у Google; pkey — 32-байтовый ключ нагрузки уровня приложения, ротируемый каждые 30 дней |
| Метка лога `GCM` | устаревший GCM | метка историческая; сервис — Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS идёт через предустановленный сервис Meta (`PreloadedFbnsService`, Oculus `VrFbnsService`); FCM — через Google Play Services |
| `registration_code` (push OTP) | OTP по SMS/голосу | push OTP доставляется через FCM и отправляется как `push_code`; эндпоинты не изменились |
| Поле push `fbips` | станза `<ib><fbip>` и `media_conn` `fallback_*` | разные носители, см. `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Файлы Firebase `FirebaseHeartBeat`/`PersistedInstallation` | prefs WhatsApp | артефакты стороннего SDK, не код WhatsApp |
| Очистка push-конфига `platform=gcm` | удаление аккаунта | clear удаляет push-регистрацию для этой платформы (поток удаления аккаунта), а не сам аккаунт |

---

## 13. Сквозной поток

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. Примечания / ограничения

- Только статический анализ (чтение smali/манифеста/ресурсов деревьев apktool 2.27.2.2 плюс данные research archive). Трафик не перехватывался, ничего не `tested`, живого push и взаимодействия с сервером не было.
- Теги версий: данные research archive приводятся для своей версии (2.26.36.1 регистрация и Cobalt, 2.26.38.10 / 2.26.41.6 ключ ADM, 2.26.49.6 отсутствие). Версия в заголовке 2.27.2.2 — самая новая версия, с которой эта страница реально сверялась; утверждения с пометкой `2.27.2.2 check` перечитаны и в consumer-, и в Business-деревьях. Обфусцированные id (`X/O3E`, `X/NtU`, `X/E2r`, ...) действительны только для 2.27.2.2.
- Ключи, токены, учётные данные, id устройств и данные аккаунтов не воспроизводятся; Firebase API key и JWT Amazon указаны только по адресу. Номер проекта Firebase, app id и project id — публичные клиентские идентификаторы.
- Не перепроверялось в этом проходе: механика Google check-in / FIS / MCS / APNS на основе Cobalt (раздел 8.1); сериализация запросов регистрации `/v2/*`; точная вложенность узла push-конфига.
- Серверное поведение (выбор провайдера, приоритет, пакетирование, как используется `pkey`, таймауты push) из APK не наблюдаемо.

Неизвестные / непроверенные пункты:

| # | Пункт | Почему |
|---|------|-----|
| 1 | Версия, в которой удалены ключ, классы и ресивер ADM (между 2.26.41.6 и 2.26.49.6) | промежуточные сборки 45.10 до 48.10 не проверялись |
| 2 | Почему `adm` остаётся в enum платформы push-конфига (устаревшая схема или живое серверное значение) | не найден путь кода, который его выбирает; прочтение `inferred` |
| 3 | Шифр, KDF и точное использование `pkey` для расшифровки `payload`/`IV`/`tag`, и его связь с полями FCM `enc_p/enc_iv/enc_c/enc_t` | тело расшифровки в `X/O3E` не прослежено; AES-GCM `inferred` по именам полей |
| 4 | Значение enum-валидаторов в построителе set-config (4 числовые строки, `0`/`1`/`2`) и раскладки битов `settings` и `app_mute` | константы прочитаны, семантика не определена |
| 5 | Семантика ключей FCM `pn`, `pf`, `er_ri`, `ip` и `pim`/`pjid` (`push_infra_metadata`) | только имена и чтения |
| 6 | Бюджеты ожидания push по классам (`group`, `1to1`, `call`) и единица watchdog получения токена `0x1e` | числовые константы не определены |
| 7 | Доставляет ли какое-либо устройство push через FBNS (и его приоритет над FCM) | поведение времени выполнения / сервера |
| 8 | Серверный эффект регистрации приложения Business под consumer Firebase app id | один проект в обеих сборках, маршрутизация не наблюдаема |
| 9 | Клиентский потребитель и серверный триггер `reserved_username_activation` (`X/Mt5`) и существовал ли `nt` до 2.27.2.2 | прочитаны только литерал парсера и конструктор; 2.26.49.6 не перепроверялась |
| 10 | Формы ответов IQ push-конфига get/set/clear | только построители, парсер ответа не прослежен |
| 11 | Google check-in / FIS / MCS и вся сторона APNS | на основе Cobalt (`inferred`), в APK отсутствует |
| 12 | Прочтение значений платформы для 14 значений `clear` (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | выведено из имён, в коде не документировано |
