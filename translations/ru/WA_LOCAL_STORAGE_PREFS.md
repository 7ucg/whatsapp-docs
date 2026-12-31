<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp Локальное хранилище: Shared Preferences — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** Каталог XML-файлов Android `shared_prefs/`: фабрика и механизм именования, инвентарь файлов по областям с владельцем/писателем/читателем и источником данных, семейства ключей и типы значений структурно важных файлов, prefs с безопасностью/учётными данными (только имена ключей), каталог флагов AI ToS, дрейф по версиям 2.26.34.4 – 2.27.2.2, файлы сторонних библиотек и модов, раскладка нескольких аккаунтов

---

## 1. Обзор

`shared_prefs/*.xml` — небольшой слой «ключ/значение» локального хранилища на устройстве: XML Android `SharedPreferences` (`<map>` из записей `boolean | int | long | float | string | set`), один файл на владельца функции. SQLite-базы, бэкапы, `files/` и кэши описаны в [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (его раздел 8 — краткая таблица фабрики и ключей; этот отчёт — полный каталог и заменяет его для prefs). Здесь добавлены инвентарь файлов, владельцы, источник данных и дрейф по версиям.

| Тема | Где |
|------|-----|
| Фабрика, именование, особые наборы | раздел 2 |
| Доказательная база по версиям | раздел 3 |
| Полный каталог файлов по областям | раздел 4 |
| Семейства ключей структурных файлов (ab-props, light prefs, startup, syncd, media_conn, ...) | раздел 5 |
| Prefs с учётными данными / ключами (только имена) | раздел 6 |
| Каталог флагов AI ToS | раздел 7 |
| Prefs телеметрии / ежедневных метрик | раздел 8 |
| Файлы сторонних библиотек и модов | раздел 9 |
| Дрейф версий, раскладка нескольких аккаунтов | разделы 10-11 |
| Ключевые различия, заметки и ограничения | разделы 12-13 |

Уровни по контракту research archive: `found` = прочитано в prefs-файле в каталоге данных устройства либо как строковый литерал / место вызова в APK; `inferred` = выведено из имён и потока; `unknown` = не выяснено. Ничто здесь не является `tested` в рантайме. Весь анализ статический (smali/JADX APK плюс чтение только имён ключей в каталогах данных устройств). **Значения не воспроизводятся**: никаких номеров телефонов, JID, токенов, байтов ключей, отображаемых имён, e-mail-адресов и временных меток отдельных пользователей; только имена ключей, типы значений, имена файлов и нечувствительные структурные константы (id перечислений, сентинелы, id параметров протокола).

Перекрёстные ссылки: wire-формат AB props [WA_AB_PROPS.md](WA_AB_PROPS.md); синхронизация app-state [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); статические ключи Noise [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / безопасность аккаунта [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); целостность клиента / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); соль tctoken [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); медиа-маршрут [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); телеметрия WAM [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); interop [WA_INTEROP.md](WA_INTEROP.md); обнаружение модов [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Механизм

### 2.1 Фабрика и именование

| Факт | Уровень | Версия |
|------|---------|--------|
| Prefs открываются через обёртку, а не напрямую: `C033100h.A02(ctx, "<name>")` вызывает `c00r.A05("<name>")` | `found` | 2.26.36.1 |
| Большинство владельцев открывает файл лениво через лямбду-фабрику (`new C34481Ye(this, <caseNo>)`, ветка `invoke()` возвращает prefs); класс, держащий это поле, — владелец/менеджер | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`) возвращает собственную реализацию поверх `<dataDir>/shared_prefs/<name>.xml` (обёртка файла `C052308r`), с откатом на системный `getSharedPreferences(name, 0)`, если каталог не удаётся создать | `found` | 2.26.41.6 |
| Наборы имён с особой обработкой лежат в `AbstractC051008e` (наборы флагов `A02`/`A03`, наборы по областям `A00`/`A01`/`A04`); семантика флагов `C00G(boolean,boolean,boolean)` | `unknown` | 2.26.41.6 |
| Набор `A05` нельзя создавать этой фабрикой: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (текст ошибки: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). Литерал ошибки в smali (`X/03g`) и все пять имён по-прежнему присутствуют | `found` | 2.26.41.6; литералы перепроверены 2.27.2.2 |
| Имена основных файлов происходят из `AbstractC051108f`: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) записывает время загрузки каждого prefs-файла (`load`, `load2`), пропуская `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` (телеметрия о самих prefs) | `found` | 2.26.41.6 |
| `C09E` (устаревший god-класс «Me»/prefs) оборачивает `com.whatsapp_preferences_light` (`C1WL`, case 23); обёртки `C1DH`, `C56902Wq`, `C0G1` — представления этого одного файла | `found` | 2.26.41.6 |
| Стандартный `com.whatsapp_preferences` — обычный файл Android; `chatCounts` — отдельный файл (`RP5`) | `found` | 2.26.41.6 |
| Некоторые имена строятся в рантайме и не имеют единого литерала: `acs_token_` + имя сервиса (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + суффикс `20210210`, имена при перестройке `ab_table` | `found` | 2.26.36.1 / 2.27.2.2 |
| Формат на диске реализации фабрики (стандартный Android XML?) код фабрики не показывает (только расширение); каталоги данных устройств показывают стандартный Android XML | код фабрики `unknown`; файлы `found` | 2.26.41.6 / устройство |

### 2.2 Теги источника, используемые в каталоге

| Тег | Значение |
|-----|----------|
| `WA` | файлом владеет собственный код WhatsApp |
| `3P` | сторонняя библиотека (Google/Firebase/WebView), не код WhatsApp |
| `Meta` | общая библиотека Meta, встроенная в WhatsApp (`lacrima`) |
| `MOD` | не WhatsApp: артефакт мода в стиле WAEnhancer (раздел 9.2) |

Словарь источников данных, используемый в разделе 4: **server** (ответ IQ/GraphQL/MEX, push конфигурации), **user** (настройки/ввод), **local** (счётчики, ежедневные свёртки, флаги миграции), **native** (записано из `.so` через JNI). Источник помечен `found`, где research archive указывает место вызова, иначе `inferred` из роли владельца.

---

## 3. Доказательная база

| Источник | Версия | Содержимое | Уровень |
|----------|--------|------------|---------|
| Каталог данных тестового аккаунта, 190 файлов | 2.26.34.4 | имена файлов, имена ключей, типы значений 25 выбранных файлов | `found` (устройство) |
| Каталог данных тестового аккаунта, 193 файла | 2.26.36.1 | все 193 файла структурно просканированы; вручную прослежены владелец/писатель/читатель 15 файлов, связанных с безопасностью | `found` (устройство + JADX) |
| Литералы имён ключей в smali/JADX | 2.26.41.6 | фабрика, таблицы ключей раздела 8 [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) | `found` |
| Перепроверка литералов (smali) | 2.26.49.6 | системные ключи ab-props, syncd, media_conn, enum ToS, OHAI, keystore | `found` |
| Снимок структуры устройства (`app-data-root`, обновлён с 2.26.47.5) | 2.26.49.6 | 261 файл верхнего уровня, 158 файлов на аккаунт; только имена | `found` |
| Перепроверка литералов в smali, дерево apktool consumer | 2.27.2.2 | все стабильные ключи ниже; число файлов и значения недоступны (нет каталога данных) | `found` |
| Выборочная проверка, деревья apktool consumer + Business | 2.27.2.2 | литералы имён файлов присутствуют в обеих сборках (раздел 10.3) | `found` |

Обфусцированные id классов в этом отчёте (`C266012a`, `X/0jX`, ...) помечены версией столбцом или предложением, где они встречаются: id в разделах 4 и 6 относятся к **2.26.36.1**, если не указан id 2.27.2.2 со своей меткой. Id ротируются в каждой сборке и для 2.27.2.2 не пере-разрешались; это лишь указатели.

---

## 4. Каталог файлов по областям

Владелец = класс, открывающий файл (id 2.26.36.1). Счётчики по областям взяты из инвентаря 2.26.36.1 (193 файла); на устройстве 2.26.49.6 261 файл верхнего уровня (раздел 10).

### 4.1 Флаги функций / эксперименты

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + статические значения по умолчанию | кэш A/B-значений по числовому коду конфигурации | WA |
| `ab-props-backup` (и литерал имени `ab-props-back-up`) | `C048807t` | более старый снимок `ab-props` | резервный кэш | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | флаги pre-chatd + ключи экспозиции | WA |
| `ab-private-abprop` | `C0E7` | server (приватный вариант, `PrivateABExpFetcher`) | учёт приватных экспериментов | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | server IQ по JID группы | A/B props уровня группы | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | версия инициализации перестройки адресной книги; **удалён**, состояние теперь в `wa.db` `wa_props` (раздел 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | гейт раннего доступа | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | гейт раннего превью alpha | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | server A/B | кэш флагов Kaleidoscope | WA |
| `field-stats-events-sampling` | `C0BK` | config | фильтр сэмплирования телеметрии | WA |
| `critical_event_client_prefs` | `C21S` | AB props + версия сборки | правила сэмплирования критических событий | WA |

### 4.2 Ядро состояния приложения, регистрация, аккаунт

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `com.whatsapp_preferences` | `C00R` core | server IQ (AB-тесты) + local | `ab_props:hash_v2`, наборы офлайн-экспозиции, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | `C00R` light-вариант (`C09E`) | подмножество пользовательских настроек, много идентификаторов | ~239 ключей: приватность, регистрация, ADV, push, nux, cron, emoji, магазин стикеров (раздел 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | батчер ежедневных событий | local | агрегаты ежедневных событий | WA |
| `com.whatsapp_preferences_waffle_client_cache` | кэш WAFFLE | server IQ + local | кэшированное состояние целостности/аттестации WAFFLE | WA |
| `startup_prefs` | `O77` | user + server ToS + NTP | состояние загрузки, флаги ToS, расхождение часов (раздел 5.3) | WA |
| `reg_prefs` | `C06210Dp` (конечный автомат регистрации) | ввод пользователя + server | код, доступность SMS, 2FA, e-mail, метки EULA, состояние устройства (разбиение по ключам `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | ввод пользователя | код страны / ввод телефона (читает `C40797Hur` для логирования переноса) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | prefs Activity / `C40942HyL` | user + server OTP | состояние регистрации по Activity | WA |
| `regregistration_recovery` | `C723537o` | флаги пользовательских действий | `has_sent_recovery_request_for_group_<jid>` по группам | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | регистрация accounts-center | состояние ошибки привязки NTA | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | поток регистрации | время ожидания SMS/голоса (троттлинг account-defence) | WA |
| `multi_account_metadata` | `C28817CfO` | счётчики/метки времени | состояние сессии нескольких аккаунтов; только фабрика MultiAccount | WA |
| `switcher_prefs` | `C5Qi` | конфигурация переключателя приложений | состояние многозадачности | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | флаг sandbox + счётчик сообщений | WA |
| `connection_requests` | `C55P` | server IQ + user | состояние запроса на сопряжение связанного устройства | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | user + server pull; конечный автомат апселла | состояние username, показы/закрытия апселла pin | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | server IQ/GraphQL + локальное подтверждение | уведомления, флаги согласия, троттлинг получения ToS | WA |

### 4.3 Криптография, ключи, учётные данные (только имена ключей; раздел 6)

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (ключи рукопожатия, квота ротации) + AndroidKeyStore | статические ключи Noise, включая PQ-ключ сервера | WA |
| `wacrypto` | `CEZ`, миграция `CNV` | local | флаг миграции seed для id signed-prekey | WA |
| `nc_prefs` | `C0YP`, `C268012u` | ключ метаданных от сервера | ключи шифрования метаданных контактов | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | server, handshake экспорта | предварительно полученный ключевой материал зашифрованного экспорта чатов | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (получение key-config OHAI) | ciphersuite HPKE + ключ шлюза | WA |
| `security_prefs` | `C13700e6` | server, синхронизация приватности; ежедневный cron | defense-mode, lockout, учёт выгрузки privacy-token | WA |
| `bot_pki_crl_prefs` | `DN7` | server IQ (доставка сертификатов) | цепочка сертификатов bot PKI и блобы CRL | WA |
| `canonical_ent_credentials` | `C29411Dn` | выдача учётных данных companion (HTTP/JSON) | учётные данные Meta ENT | WA |
| `fb_credentials_prefs` | `C18190m1` | тот же путь выдачи | зашифрованные учётные данные FB + сертификаты | WA |
| `account_linking_prefs` | `C18080lq` | ответ XMPP IQ | токены целостности WAFFLE до согласия | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | клиентский кэш привязки аккаунтов WAFFLE | WA |
| `mft_trusted_device_prefs` | `L0X` | ответ мутации GraphQL | блоб фактора доверенного устройства | WA |
| `chat_lock` | `C13200dG` | действие пользователя | состояние блокировки по чатам | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (имя = `acs_token_` + сервис) | сервис токенов ACS | токен авторизации ACS по сервису | WA |

### 4.4 Companion / связанные устройства / синхронизация

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | состояние мультиустройственной синхронизации | FSM начальной загрузки синхронизации app-state (раздел 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | хранилище мутаций app-state; событие выхода; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | жизненный цикл сопряжения; protobuf-рукопожатие возможностей | `registered_devices`, ключи возможностей по устройствам | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + синхронизация с сервером | гейтинг тегов участников на companion | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | IQ связанных устройств / local | бейдж companion, апселл десктопа | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | привязка аккаунтов / IQ companion | разрешение профилей, несколько аккаунтов | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | server IQ | backoff/последняя синхронизация по доменам | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | user + local; GraphQL; поток бэкапа | кэш контактов, подсказки, оркестрация восстановления | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IQ привязки IG; приглашения с сервера | разрешение аккаунта-источника, список приглашений | WA |
| `pixel_besties` | `C85463lw` | поток сопряжения устройства | `device_identifier` companion | WA |

### 4.5 Бэкап, перенос, хранилище

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `backup_prefs` | `D1O` (`C22090sX` в 41.6) | UI настроек бэкапа + провайдер | размер/статус бэкапа по БД, провайдер, флаги восстановления (раздел 5.5) | WA |
| `backup_ui_prefs` | `HXV` | UI зашифрованного бэкапа | эфемерное состояние UI | WA |
| `chat_transfer_prefs` | `C14G` | пользовательские настройки | конфигурация переноса чатов | WA |
| `vault_backups` | `C30575DMz` | резолвер уровня бэкапа | метаданные vault-бэкапа (провайдер/уровень), кэш размера БД чатов | WA |
| `pref_sticker_shared_file` | `C25659BAf` | user / состояние Drive | метаданные общих стикеров | WA |

### 4.6 Функции сообщений и состояние UI

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `status_prefs` | `C17540kw` | выбор пользователя | аудитория/приватность/получатели статуса | WA |
| `status_client_prefs` | `C24017Acb` | версия миграции | миграция архива статусов | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | ежедневные метрики syncd | вовлечённость по статусам | WA |
| `status_logged_qp_events` | `C171577Zv` | набор id залогированных событий QP | события быстрых промо статусов | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | состояние ранжирования; загрузка ML-модели с сервера | версии моделей ранжирования и allowlist статусов; JSON-блобы по дням, ключ — календарная дата | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | server IQ (синхронизация push-name); нативный счётчик; user | настройки уведомлений групп, UX массового добавления, состояние сообществ | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | server GraphQL | состояние синхронизации/миграции каналов | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | user + метка времени | состояние таймера режима исчезающих сообщений | WA |
| `stickers` | `C11080Zd` (StickerStore) | счётчики использования | счётчики отправки/удаления стикеров, флаги миграции | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / native | частота и состояние голосовых/видеозаметок, телеметрия скетчей, анимация реакций, индекс embed, соль flows, голосовая почта | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | нативные отложенные задачи; stanza с сервера; метаданные с сервера | задержка отправки/очереди, кэш дедупликации stanza, атрибуты сообщений и маршрутизация источников | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | подсистема уведомлений; состояние UI; конфигурация сервера | счётчик бейджа, очередь необработанных уведомлений, состояние вкладок и раскрытий | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | действия пользователя | состояние UI премиума/апселла | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | кэш Bloks; server GraphQL (QP/PSA) | кэш определений компонентов, показы поверхности QP | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | состояние сетевых загрузок; нативная инициализация | версионирование и вытеснение предзагрузки/кэша ассетов | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | server JSON (`media_conn`) | кэш медиа-маршрута (раздел 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | server GraphQL/JSON | локализованные строки причин блокировки/жалоб | WA |
| `biz_opt_out` | `C44721rk` | server IQ + local | отказ от бизнес-коммерции по jid/бренду | WA |

### 4.7 Звонки

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `voip_prefs` | `C14D` | определение камеры/кодеков/relay | JSON возможностей по каждой камере, флаги поддержки кодеков, `previous_call_peer_id` и `previous_relay_call_uuid` (идентификаторы; значения здесь не читались) | WA |
| `voip_time_series_pref` | `C29469CrA` | агрегатор аналитики VoIP | временной ряд качества звонков | WA |
| `unacked_call_stanzas` | `C78153Uo` | буфер XMPP stanza | надёжная доставка событий звонков | WA |
| `outgoing_offer_tracker` | `C43561po` | логирование user/платежей | конечный автомат платёжных предложений (не offer звонка, несмотря на группу, в которой появился) | WA |

### 4.8 Платежи

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | server IQ + user | prefs способов оплаты, конфигурация UPI | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | нативные ежедневные корзины; состояние формы; синхронизация использования | метрики использования, поиск handle, счётчики способов по бизнесу | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | user + server (UPI) | состояние транзакций VPA/QR и ежедневные лимиты | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | действия пользователя | состояние UI платежей P2P | WA |

Саму платёжную поверхность см. в [WA_PAYMENTS.md](WA_PAYMENTS.md).

### 4.9 AI

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | режим выбора модели, счётчики подсказок, метки квот, JSON `serialized_model_selection_modes` | WA |
| `bonsai_prefs` | `C4EV` | ввод пользователя (мигрировано из age_experience) | принятие ToS по функциям (раздел 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | server GraphQL | уровень/кредиты/преимущества | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | server GraphQL/IQ + согласие | учёт согласий на AI (consumer, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | допустимость привязки Meta-AI (FOA), режимы выбора модели | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | загрузчик моделей | управление моделью integrity-AI | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | переопределение уровня конфигурации + срок; тестовая конфигурация | выбор уровня TEE (Theia) на устройстве | WA |
| `music_prefs` | `C8XY` | server/GraphQL | id музыкальных провайдеров для Theia/статуса (вид идентификатора, не читались) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | н/д (появились после 36.1) | н/д | литералы имён присутствуют в smali (1, 3, 2, 6 классов); содержимое не читалось | WA |
| файлы prefs `hatch_*` / `muse_*` | н/д (появились после 36.1) | н/д | см. раздел 4.10 | WA |

### 4.10 Prefs Hatch / Muse (новые с 36.1)

На устройстве 2.26.49.6 87 новых файлов (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` и другие; `found`, только имена). Литералы имён prefs-файлов в smali-дереве consumer 2.27.2.2 (`found`; содержимое не читалось):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` и `hatch_group_agent_debug` создаются только фабрикой MultiAccount (раздел 2.1). Назначение каждого `inferred` из имени; см. [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Телеметрия и ежедневные метрики

| Файл | Владелец (36.1) | Источник | Содержимое / назначение | Src |
|------|-----------------|----------|-------------------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | коллектор WAM; состояние AFS; WAMO + server AB | кэш метрик аналитики, асинхронный flush, сэмплирование/переключатели | WA |
| `chatCounts` | `L49`/`C13130d9` | локальные счётчики + WAM | счётчики по чатам, `thread_user_secret` (раздел 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | конвейер отправки/получения | WAM `thread_user_secret` + время старта; ежедневные счётчики сообщений/тредов по бизнесу; хэши доставленных сообщений | WA |
| `integrity_ai_inference_daily` | `E7T` | нативный AI-инференс | аналитика инференса integrity-AI | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | оценка вовлечённости по доменам; метка создания + проход CMC | оценка вовлечённости тредов по доменам | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | замеры пропускной способности; ежедневные логи | адаптация битрейта/качества, аналитика вовлечённости медиа | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | трекер присутствия; счётчики | метрики времени вовлечённости и переключения тредов | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, ежедневный логгер, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | нативные/локальные счётчики | метрики ежедневных свёрток и воронок | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | нативные события старта; жизненный цикл; счётчики NTP | холодный/тёплый старт, пробуждения, метки synth-exit audio-NR, heartbeat синхронизации времени, упаковка устройства | WA |

### 4.12 Сторонние и общие файлы Meta

| Файл | Источник | Содержимое / назначение |
|------|----------|-------------------------|
| `com.google.android.gms.appid` | `3P` Play Services | id экземпляра приложения Play |
| `com.google.firebase.messaging` | `3P` FCM | токен/состояние подписки FCM |
| `com.google.mlkit.internal` | `3P` ML Kit | id экземпляра SDK + метаданные моделей |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | heartbeat; имя файла содержит base64-строку проекта/установки (здесь не декодировалась) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | аналитика WebView, флаги функций/версия |
| `lacrima` | `Meta` crash reporter Lacrima | события падений, метка загрузки, межприложенческий id пользователя (вид идентификатора, не читался); файлы кэша Lacrima см. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a |

---

## 5. Семейства ключей структурных файлов

### 5.1 Семейство `ab-props` (обзор 2.26.34.4, устройство 2.26.49.6, литералы 2.27.2.2)

| Семейство ключей | Тип | Значение | Версия |
|------------------|-----|----------|--------|
| `<numeric code>` (голая числовая строка, напр. 5 цифр) | boolean / int / string / float / long | значение AB prop, кэшированное по wire-коду; имена никогда не покидают клиент, код — ключ кэша (соответствует [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4; 6 321 числовых ключей из 6 357 строк (boolean 5 180, int 891, string 242, float 36, long 3, один set) |
| `<code>_expo_key` | string | токен логирования экспозиции по prop (подмножество кодов); назначение `inferred` | 34.4: ~20 кодов; устройство 49.6: 412 записей |
| `ab_props:sys:last_daily_expo_key_update` | long | метка ежедневного обновления ключа экспозиции | `found` в литералах 49.6 и 2.27.2.2 |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (опечатка сохранена), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | учёт получения | `found` литералы 2.27.2.2 |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | разные | присутствуют как литералы в 2.27.2.2; на устройстве 49.6 `last_version` и `fetch_app_version` встречаются только в `ab-props-backup`, а `last_refresh_time`/`config_hash` — ни в одном файле ab-props | литералы `found` 2.27.2.2; устройство `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | второе пространство имён ключей экспозиции | `found` устройство 49.6 и литералы 2.27.2.2 |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | учёт `ab-private-abprop` (7 ключей на устройстве 49.6) | `found` |
| `ab-prechatd-props` | н/д | 34.4: один ключ (`last_daily_expo_key_update`); устройство 49.6: пустая map в 65 байт. Литерал имени файла по-прежнему используется в 2.27.2.2; пуст ли он там, `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (JSON-строка), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (наборы меток когорт, разделённых `|`) | string / set | хэш целостности каталога и офлайн-когорты экспозиции (значения не воспроизводятся) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; добавлены `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (встречаются и префиксы `N-N@g.us` с дефисом) | boolean / string / long / set | props уровня группы, ключ — JID группы (JID не воспроизводится) | 34.4 базовые суффиксы; дополнительные `found` 49.6; все пять литералов `found` 2.27.2.2 |

Перекрёстная проверка (`found` 34.4, только совпадение кодов): `groupAbProps` содержит коды **27025**, **23245**, **23246**, **28358**, совпадающие с четырьмя props уровня группы в [WA_AB_PROPS.md](WA_AB_PROPS.md) (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). Что это «один и тот же prop» у разных клиентов, `inferred`. Коды **31456**, **29275**, **21609** в той таблице не нашли соответствия (`inferred`: более новые group props, чем снимок AB-props).

### 5.2 `com.whatsapp_preferences_light` (обзор 34.4: 490 строк, ~239 ключей)

Типы: boolean 62, int 49, long 80, string 291 вхождение, одна map, 3 set. Манифест локально отслеживаемых областей функций; только имена ключей.

| Тема | Имена ключей | Тип |
|------|--------------|-----|
| Настройки приватности | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | int enum (все/контакты/никто) / bool |
| Батчинг tctoken | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / соль; см. [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Регистрация / идентичность этой установки | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; очищается `RegistrationManager.A0I` (41.6); значения скрыты |
| ADV / id телефона | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | разные; значения скрыты |
| Push / близкое к идентичности | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; значения скрыты |
| Переключатели функций | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Онбординг nux | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Учёт cron | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / клавиатура | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Синхронизация магазина стикеров | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Выдача runtime-разрешений | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (метка выдачи, `inferred`) |

Около 150 дополнительных ключей (хэширование уведомлений о звонках, токены бэкапа, верификация autoconf/FEO2, таймеры live-location, счётчики синхронизации вступления в группы, кэш стран с доступной музыкой, цикл апселла username-pin) не перечислялись (`unknown`, указано в разделе 13).

### 5.3 `startup_prefs` (36 ключей на 34.4)

| Ключ / семейство | Тип | Значение | Версия |
|------------------|-----|----------|--------|
| `registration_state` | int enum | FSM регистрации; предикаты `C06810Gk` проверяют 0/1 начальное, 3, 4, 5, 8 (flash verify), 12, 15, 17 (email OTP), 20, 23 | `found` 41.6 |
| `startup_migrated_version` | int | целевая миграция **20** в 2.26.41.6, **21** в 2.27.2.2 (`WaStartupSharedPreferences` сравнивает с `0x15`, логирует `upgrade from: N to: 21`, выполняет список миграций ниже цели) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | локальное зеркало принятия AI ToS (раздел 7); флаги `*_discover_tos_accepted` существуют только на 34.4 | `found` 34.4; литералы 2.27.2.2 в `X/1ec` |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | состояние функции/блокировки | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | гейты задач при смене версии | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | принудительная проверка целостности msgstore / `wa.db` (сбрасываются `C0HS.BoJ`, `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | очередь ремонта базы данных | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | расхождение часов (мс) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (малый ordinal), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (строка версии приложения), `privacy_fingerprint_enabled`, `night_mode` | разные | структурные | `found` 34.4 / 41.6 |
| `push_name` | string | собственное отображаемое имя | только ключ; значение скрыто |

### 5.4 `syncd_prefs`

| Ключ | Тип | Версия / примечание |
|------|-----|---------------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; литералы в `X/0jX` / `X/0l8` на 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` в `X/0eu` на 2.27.2.2 |
| `syncd_bootstrapped_mutations` | set из ~51 имени типов мутаций (напр. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; на устройстве 49.6 встречается только в копии на аккаунт |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | разные | добавлены после 34.4 (`found` 49.6; литералы без изменений в 2.27.2.2) |

Совпадает ли `syncd_bootstrapped_mutations` со списком типов действий в [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md), не сверялось (`unknown`; имена это подсказывают, `inferred`). У `syncd_prefs` верхнего уровня на устройстве 49.6 только 3 ключа, так что большинство ключей относится к аккаунту или зависит от состояния.

### 5.5 `backup_prefs` (44 ключа на 34.4)

| Семейство ключей | Тип | Значение |
|------------------|-----|----------|
| `<db>_backup_size`, `<db>_backup_status` для `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` | long / int enum | учёт бэкапа по каждой базе |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (напр. метка провайдера), `gdrive_setup_user_prompted_count` | int / string / long / bool | состояние провайдера и восстановления (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | флаги восстановления |

### 5.6 `route_selector_prefs`

Один ключ, `media_conn` (string, JSON). JSON также содержит auth-токен и IP-токен, поэтому значение никогда не воспроизводится. Имена полей (`found` 34.4, 49.6, 2.27.2.2; классы `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (массив `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; в 2.27.2.2 также видны литералы `type`, `upload`, `download`. Контекст wire: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Урок: структурно безобидное имя файла всё равно может скрывать токен внутри строкового значения JSON.

### 5.7 Малые структурные файлы

| Файл | Ключи (типы) | Примечания |
|------|--------------|------------|
| `chatCounts` | счётчики по чатам; `thread_user_secret` (32 случайных байта, base64) | `WamThreadIdManager` делает HMAC id тредов с этим секретом; `RP5.A0w` сохраняет его при сбросе (41.6); литерал в 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: ~50 троек `<event>:<sample-rate>:<epoch-ms>`, соединённых `;`) | правила сэмплирования, метки обновления конфигурации; литералы `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, `lockout_*` по категориям (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` и defense-mode пишет `C24420AjD.Bpz(Map)` из синхронизации приватности с сервера; метку выгрузки — `C24044Ad3` (тег `PrivacyToken`) по ежедневному cron |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (int enum), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | суффикс `20210210`, строится как префикс + суффикс; поле «seconds» имеет масштаб миллисекунд (1 день), несоответствие имени/единицы `inferred` |
| `username_prefs` | `username_reservation_state` (string enum), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) не является литералом в 49.6 или 2.27.2.2; на устройстве 49.6 `username_ever_reserved` и `username_fetched` отсутствовали, а `username_ever_created` присутствовал |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (int enums), `has_previously_onboarded` (bool), строки имён приложений с числовыми ключами, набор `optedInIntegratorNames` | литерал `has_previously_onboarded` в `InteropSettingsMainFragment`, `X/Juj` (2.27.2.2); на устройстве 49.6 отсутствует |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | литерал 2.27.2.2 `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + один long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (секунды), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` — сентинел «не задано») | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON локализованных подписей), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | long backoff/полной синхронизации по доменам `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture`; `contact_version` (int); один ключ содержит значение вида e-mail (ключ здесь скрыт, значение не читалось) | 34.4 |
| `network_resources_pref` | 76 ключей `int downloadstate/<asset-id>`, единственное наблюдаемое значение 3 (сентинел «завершено», `inferred`) | 34.4 |
| `stickers` | int-счётчики использования (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), bool-флаги миграции (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (int enum), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; флаг-зеркало AB, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: id/тип/заголовок/подзаголовок/иконка модели), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Prefs с учётными данными и ключами (только имена)

Ни одно значение в этих файлах не воспроизводится и не читалось для этого отчёта сверх имён ключей. Id владельца/писателя/читателя относятся к 2.26.36.1 (`found`), если не указана метка.

| Файл | Ключи / структура | Писатель (источник данных) | Читатель / назначение | Уровень |
|------|-------------------|----------------------------|-----------------------|---------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (32-байтовый X25519), `server_static_pq_public` (~800-байтовый публичный ключ PQ KEM), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` запечатывает статическую клиентскую пару ключей Noise через AndroidKeyStore (JNI); `_pwd_enc` — запасной вариант с паролем-KDF при `can_user_android_key_store=false`; ротация `C17V`: квота из ответа IQ auth-key, backoff повтора 30 мин, минимальный интервал 24 ч | статические ключи рукопожатия Noise; восстановление при превышении порога сбоев. Соответствие расшифровки/Baileys: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (там `tested`, 2.26.36.1) | `found`; литералы 2.27.2.2 `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | получение key-config OHAI (`WaOhaiHttpClient`, `X/HcW` на 2.27.2.2); фактическое место записи в Java не видно | `HUF` (менеджер OHAI) инкапсулирует запросы Private Processing. Наблюдаемые id на устройстве 36.1: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; это исправляет прежнюю догадку про ChaCha20-Poly1305. Значения приходят с сервера и на 2.27.2.2 не перечитывались | поля `found`; место записи `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (набор ротации с id ключей), `Base64(protobuf)` | `C268012u.A05()` из ключа метаданных, предоставленного сервером | `C268012u.A01()/A02()` шифруют/расшифровывают ClientContactMetadata; `A04()` очищает | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` из handshake экспорта с сервера | `A01()` выводит ключи шифрования экспорта (`seed` — базовый материал, `server_salt` — соль KDF); `A08()` стирает ключи по завершении | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` локальная миграция | переключает устаревшую и основанную на seed генерацию id signed-prekey Signal | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` через `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (выдача учётных данных companion по HTTP/JSON, shim `C18180m0` = FBCredentialsStore) | `A00()` читает структуру учётных данных, гейт `A04()` (сохранённый `user_lid` должен совпадать с LID текущего аккаунта) и AB props. Сторона Meta-аккаунта входа; сторона WhatsApp — OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (зашифрованный JSON-блоб), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` из того же пути выдачи, шифруется через `C18270m9.A01()` | `C18180m0.A03()` расшифровывает; привязка WAFFLE/accounts-center | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; в дампе пусты) | `C139275yi` (обработчик `BloksPreConsentGraphqlIntegrityCheck`) из ответа XMPP IQ | `C118705Cl.A00()` подаёт в валидацию привязки WAFFLE | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (JSON proto), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` после MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` предзагрузка; проверка TTL `A00()` (`now - last_refreshed >= cache_ttl*1000`) гейтит зашифрованный вложенный бандл аккаунта | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: привязка устройства + `family_device_id`) | `L0X` из мутации GraphQL `fbpay_create_authentication_ticket_based_factor` | фактор доверенного устройства | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` из server IQ доставки сертификатов | цепочка сертификатов bot PKI + CRL (публичный материал CA, блобы опущены) | имена ключей `found` |
| `security_prefs` | раздел 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` гейтит применение приватности, UI defense-mode, обнаружение прослушивания | `found` |
| `device_capabilities` | `registered_devices` (набор JID устройств companion), `chat_lock_support_level:<deviceJid>` по устройствам, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | `C721936w.A03(Set)` в жизненном цикле сопряжения; `C3FP.Bgx(DeviceJid, caps)` из protobuf-рукопожатия возможностей устройства | `C721936w.A01()`; int по устройствам гейтят применение chat-lock и UI возможностей. Контекст связанных устройств: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (из protobuf-флагов `primaryFeature_`), `C0SG` (событие выхода), `C051408u` | флаги синхронизации/bootstrap companion, подписанная идентичность | `found` |
| `acs_token_*` | одна запись токена на сервис ACS | `AcsTokenRepository` | авторизация ACS по сервису | имя `found`; содержимое не читалось |

Другие файлы со значениями вида идентификаторов (имена ключей отмечены, значения не читались): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (ключи идентичности выше).

---

## 7. Каталог флагов AI ToS

Два зеркала: `bonsai_prefs` хранит `ai_entry_point_<NAME>_TOS` (int, маркер версии ToS `YYYYMMDD`) или простые boolean; `startup_prefs` хранит boolean `*_tos_accepted` (раздел 5.3). Владелец `C4EV` (bonsai, 36.1); класс startup `X/1ec` (2.27.2.2).

| Эпоха | Имена | Уровень |
|-------|-------|---------|
| 34.4 (`bonsai_prefs`, 15 ключей) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; bool `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | записи `*_DISCOVER_TOS` и их флаги startup исчезли; добавлены `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` и региональные варианты BR/US/EU; `bonsai_prefs` на устройстве 49.6 также содержит ключ `bot_command_last_fetch_<jid>` по ботам | `found` |
| 2.27.2.2 enum `X/1mU` | по-прежнему содержит `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` и варианты BR/EU/UK/US; нулевое число совпадений `DISCOVER_TOS` во всём smali-дереве | `found`; региональные/inline-имена не перечитывались |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `.enum` с размером `$VALUES` 23 (0x17): 16 простых констант (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 подклассов с телом константы `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. Был ли на 49.6 тот же набор, `unknown` | `found` / дельта `unknown` |

Примечание: предыдущий проход research archive трактовал одноэлементные классы `X/1q5`..`X/1qB` как *не* `BotInteractionType`; перепроверка это опровергла (это тела констант enum с `.super BotInteractionType`).

---

## 8. Prefs телеметрии и ежедневных метрик: форма

190-файловый каталог в основном состоит из учёта. Повторяющиеся формы (`found` структурно по 193-файловому скану, 36.1):

| Форма | Примеры | Содержимое |
|-------|---------|------------|
| Ежедневные свёрнутые счётчики | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | счётчики `int` + `long` последней свёртки |
| Backoff синхронизации / метки последней синхронизации | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` по домену синхронизации |
| Отслеживание показов / QP | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | наборы id событий, метки последнего показа (ограничение частоты) |
| JSON-блобы по дням | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON с ключом — календарная дата; имена полей `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; счётчики — реальная активность и не воспроизводятся |
| Таблицы сэмплирования / конфигурации | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | таблицы частот из AB props / сервера |
| Оценка взаимодействия с тредами | `thread_interaction_*` (8 файлов, одна фабрика `C48460Lfi`) | оценки вовлечённости по доменам + метки создания + флаг прохода |
| Пустые заглушки `<map/>` | напр. `about_consumption_daily_logger` в дампе 36.1 | нет ключей |

Семантика событий WAM: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. Файлы не от WhatsApp

### 9.1 Сторонние

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 файлов, `3P`); `lacrima` — `Meta` (раздел 4.12).

### 9.2 Файлы модов (в стиле WAEnhancer)

| Файл | Ключи | Статус |
|------|-------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | хранилище настроек мода, пишется хуком Xposed; литералы `ghostmode`/`WaGlobal` нигде не встречаются в smali 2.26.36.1 или 2.27.2.2 (`found`, только отсутствие) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; id строковых ресурсов | кэш деобфускации классов/строк мода в рантайме |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | отнесён к артефактам мода в заметке 36.1; **опровергнуто** на 49.6/2.27.2.2: штатный smali `X/Gsl` / `X/EfQ` логирует `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. Имя файла и оба имени ключей не являются строковыми литералами в 49.6 или 2.27.2.2. Происхождение имени файла остаётся `unknown`; трактовка как штатного компонента `inferred` |

Каталог данных 36.1 получен с модифицированной установки, поэтому эти файлы нельзя приписывать WhatsApp. Ни одного из трёх нет на устройстве 49.6 (ни на верхнем уровне, ни на аккаунт); это ничего не доказывает о том, устанавливался ли там когда-либо мод (`unknown`). Связано: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Дрейф версий

### 10.1 Количество файлов и ключей

| Версия | Источник | Файлов верхнего уровня | Примечания |
|--------|----------|------------------------|------------|
| 2.26.34.4 | устройство | 190 | исходный обзор |
| 2.26.36.1 | устройство | 193 | добавлены, в частности, `nta_bundle_cache`, `migration_export`, prefs WAFFLE |
| 2.26.49.6 | устройство, обновлено с 47.5 | 261 (+ 158 на аккаунт) | 87 новых, 14 документированных файлов исчезли |
| 2.27.2.2 | только smali | `unknown` | нет каталога данных |

`ab-props.xml` 2.26.49.6: 8 075 числовых ключей, 412 `<code>_expo_key`; типы boolean 6 618, int 1 097, string 726, float 51, long 2, set 2 (34.4: 6 321 числовых, boolean 5 180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Изменения (сверено с 2.26.34.4, если не указано иное)

| Пункт | Изменение | Уровень | Версия |
|-------|-----------|---------|--------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | файл удалён; состояние перенесено в строки `wa.db` `wa_props` `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). Это **контрольная точка перестройки адресной книги** (`AbTableInitStore`), а не A/B-props экспериментов. Литерал `ab_table_last_completed_init_ver` есть в `AbTableInit$startRebuild$1` и `X/3Wd`; литералов prefs нет ни в consumer, ни в Business 2.27.2.2 | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | один ключ на 34.4, пустая map на 49.6 | `found` | 49.6 |
| `ab-private-abprop` | 1 ключ на 34.4, 7 ключей на 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` отсутствуют, `username_ever_created` присутствует | `found` | устройство 49.6 |
| `interop_ui` | документированный набор ключей на устройстве отсутствует | `found` | устройство 49.6 |
| `startup_prefs` | набор флагов AI ToS изменён (раздел 7); `startup_migrated_version` 20 → 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | добавлено шесть ключей (раздел 5.4); литералы перемещены между классами на 2.27.2.2, набор ключей не изменился | `found` | 49.6 / 2.27.2.2 |
| Удалены с устройства 49.6 | 14 документированных файлов, включая `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` | `found` | устройство 49.6 |
| Новые на 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (имена) | устройство 49.6 |
| Литерал всё ещё в smali 2.27.2.2 | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (каждый в 1–8 классах, consumer и Business). Наличие литерала не показывает, что файл создаётся; на устройстве 49.6 их не было. `chat_lock` и `device_capabilities` — короткие общие строки и могут использоваться для других целей | литералы `found`; создание `unknown` | 2.27.2.2 |

### 10.3 Выборочная проверка литералов 2.27.2.2

Число smali-классов, содержащих точное имя в кавычках, consumer `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, собственная проверка, 2026-12-31). Business показывает тот же общий слой prefs; содержимое не сравнивалось.

| Имя | Consumer | Business |
|-----|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | по 1 | по 1 |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | не проверялось |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | по 1 | не проверялось |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | 0 для `ab_table_init_prefs`; остальные не проверялись |

### 10.4 Раскладка нескольких аккаунтов (устройство 2.26.49.6, `found`)

Prefs аккаунта лежат в `accounts/<dir_id>/shared_prefs/` (158 файлов, каталог `1013`); 155 из этих имён существуют и на верхнем уровне. `syncd_bootstrapped_mutations` встречается только в копии на аккаунт. Файлы, имена которых входят в набор только для MultiAccount (раздел 2.1), должны создаваться через `MultiAccountSharedPreferencesFactory`. Какие файлы на 2.27.2.2 относятся к аккаунту, а какие глобальны, `unknown`.

---

## 11. Сводка по источникам данных

| Источник | Файлы (репрезентативно) | Уровень |
|----------|-------------------------|---------|
| Конфигурация сервера / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (defense/lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found`, где указано место вызова, иначе `inferred` |
| Ввод пользователя / настройки | `com.whatsapp_preferences_light` (приватность, переключатели), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Локальные счётчики / ежедневные свёртки | файлы телеметрии (раздел 8), `stickers`, `chatCounts` | `inferred` |
| Native (`.so` через JNI) | запечатывание клиентского ключа `keystore`, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; место записи `ohai_key_config` предположительно native/inline | смешанный |
| Выдача companion (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Ключевые различия

| Не путать | С |
|-----------|---|
| `ab-props` (SharedPreferences, значения A/B-экспериментов по wire-коду) | строки `wa.db` `wa_props` `ab_table_*` (контрольная точка перестройки адресной книги) |
| статические ключи Noise в `keystore.xml` | ключи сессий/идентичности Signal в `axolotl.db` (другое хранилище, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) раздел 5) |
| `canonical_ent_credentials` (учётные данные Meta ENT, выдаются companion) | вход по паролю OPAQUE (сторона WhatsApp, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (кэш привязки аккаунтов WAFFLE; NTA = клиентский кэш привязки аккаунтов, разрешено в коде 36.1) | любое значение «NTA» в смысле анализа трафика |
| `WaGlobal` / `Unobfuscator*` (мод) | prefs WhatsApp |
| `outgoing_offer_tracker` (платёжные предложения) | offer звонков (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (обычный файл Android, хэши AB) | `com.whatsapp_preferences_light` (настройки с множеством идентификаторов, `C09E`) |
| `tos_gating_prefs` (гейтинг получения ToS с сервера) | флаги принятия AI ToS в `startup_prefs`/`bonsai_prefs` |
| имена prefs только для MultiAccount | имена, которые может создавать обычная фабрика |

Случай ошибки: создание имени только для MultiAccount через стандартную фабрику завершается сообщением `Pref not allowed to instantiate using SharedPreferencesFactory` (раздел 2.1).

---

## 13. Заметки / ограничения

Только статический анализ; трафик не наблюдался, и ничто здесь не является `tested` в рантайме. Строки, полученные с устройств, взяты из чтения только имён ключей в локальных каталогах данных (2.26.34.4, 2.26.36.1, 2.26.49.6); строки smali — это строковые литералы и структура классов. Обфусцированные id классов специфичны для версии и для 2.27.2.2 не пере-разрешались (id в разделах 4 и 6 относятся к 2.26.36.1, если не помечено иначе). Инвентарь владельца/писателя/читателя из 174 файлов составлен автоматическим многопроходным трассированием на 2.26.36.1 и не проверялся вручную по строкам; вручную проверены только 15 файлов, связанных с безопасностью, и файлы модов. Версия в заголовке 2.27.2.2 отражает проверки литералов разделов 5-7 и 10; сам каталог — это картина устройств 36.1 – 49.6.

| # | Неизвестно / не перепроверено | Уровень |
|---|-------------------------------|---------|
| 1 | Число файлов, распределения типов значений и раскладка по аккаунтам установки 2.27.2.2 (каталог данных не читался) | `unknown` |
| 2 | Id классов владельца/писателя/читателя для 2.27.2.2 (ротировались; видны лишь id, названные в разделах 5-7) | `unknown` |
| 3 | Пуст ли `ab-prechatd-props.xml` на 2.27.2.2 | `unknown` |
| 4 | Динамическое построение `username_fetched` (не литерал на 49.6/2.27.2.2) | `unknown` |
| 5 | Происхождение имени файла `sender_key_bucketing_rollback` и двух его ключей | `unknown` |
| 6 | Место записи `ohai_key_config` (не видно в Java) и значения `kem`/`kdf`/`aead`, предоставленные сервером на 2.27.2.2 | `unknown` |
| 7 | Никогда ли не устанавливался мод или был удалён на устройстве 49.6 | `unknown` |
| 8 | Равен ли `syncd_bootstrapped_mutations` списку типов действий в [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (сверка не проводилась) | `unknown` |
| 9 | Были ли на 49.6 те же 23 значения `BotInteractionType`; региональные BR/EU/UK/US и имена `*_INLINE_*` в `X/1mU` не перечитывались | `unknown` |
| 10 | Семантика флагов фабрики `C00G(boolean,boolean,boolean)` и особых наборов имён `A00`-`A04` | `unknown` |
| 11 | Создаются ли по-прежнему файлы, литералы которых остались в 2.27.2.2 (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) | `unknown` |
| 12 | Содержимое, ключи и назначение 87 файлов, новых на 49.6 (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`); известны только имена | `unknown` |
| 13 | Около 150 ключей `com.whatsapp_preferences_light` не перечислены в research archive | `unknown` |
| 14 | Отличия Business в содержимом prefs (сравнивалось только наличие литералов; литералы только consumer из раздела 10.3 в Business не проверялись) | `unknown` |
| 15 | Точность по строкам автоматического инвентаря из 174 файлов (владелец, источник, читатель) | `inferred` |
| 16 | Назначение ключей экспозиции `<code>_expo_key` и `mc_expo:*` сверх «токенов логирования экспозиции» | `inferred` |

Не читалось для этого отчёта: любые значения prefs, содержимое бинарных кэшей, слой SQLite (см. [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) и файлы кэша Lacrima/WatLS.
