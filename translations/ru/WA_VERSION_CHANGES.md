<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# WhatsApp Version-to-Version Changes — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** журнал изменений Android-приложения по сборкам (consumer `com.whatsapp`, Business `com.whatsapp.w4b`) от 2.26.41.6 через 2.26.45.10 до 2.27.2.2, новые и удалённые пакеты, кластеры функций, дельты proto, изменения GraphQL/MEX `doc_id`, изменения набора нативных библиотек, факты о сборке/подписи/канале, опровергнутые утверждения, ограничения

---

## 1. Обзор

Отчёт фиксирует, что изменилось **в приложении** между проанализированными сборками. Это не журнал этого репозитория (`CHANGELOG.md`). Каждая строка имеет уровень `found`, если не указано иное; более старые свидетельства сохраняют собственный тег версии. Весь анализ статический; ничто не `tested` на живом сервере.

| Сборка | Пакет | versionCode | Роль в этом журнале | База свидетельств |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | предшественник 41.6 (APK на диске нет) | только закоммиченные свидетельства proto/MEX для 38.10 |
| **2.26.41.6** | consumer | `unknown` (не записан) | базовая сборка этого отчёта; сравнивалась с 2.26.36.1 на диске | дерево apktool/smali, research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (не записан) | второй шаг | дерево apktool + сохранившееся дерево smali 41.6 |
| 2.26.45.7 | Business | `unknown` (не записан) | Business-пара для 45.10 | дерево apktool |
| 2.26.47.6 | consumer | `unknown` (не записан) | промежуточная (только MEX, proto, библиотеки) | `client_persist_ids`, индекс superpack |
| 2.26.48.10 | consumer | 264801000 | промежуточная | бандл Play beta `.apks` |
| 2.26.49.6 | consumer | 264900606 | предыдущая база для 2.27.2.2 | бандл Play beta `.apks` |
| 2.26.49.5 | Business | `unknown` (не записан) | Business-пара для 49.6 | proto + ассет `mex` |
| **2.27.2.2** | consumer + Business | 270200200 (оба) | текущая цель | деревья apktool; `minSdkVersion` 23, `targetSdkVersion` 37 в обоих `apktool.yml` (проверено здесь) |

Сборки 2.26.42.x–2.26.44.x и 2.26.46.x никогда не анализировались; переходы 41.6 к 45.10 и 45.10 к 47.6 охватывают невидимые релизы (`found`, заметки research archive о diff), поэтому число ротаций там больше, чем дал бы шаг в один релиз.

### 1.1 Метрики по сборкам

| Метрика | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Каталоги пакетов `com.whatsapp.*` | `unknown` | 1847 | 1945 | n/a | n/a | n/a | не сравнивалось |
| Классы сообщений proto | 1052 | 1061 | 1089 | 849 (артефакт) | 969 (артефакт) | 1087 | 1102 |
| Извлечено enum proto | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| Операции `mex` | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| Операции `www` | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| Операции `facebook-schema` | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| Операции `wamo` | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| Операции `whatsapp-schema` (+3 `_copied` Bloks) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Поставляемые нативные библиотеки | `unknown` | 81 | 84 | 85 (пакет 47.5) | `unknown` | 84 | 89 |
| Суточные числовые слоты WAM | n/a | 218 | 318 | n/a | n/a | n/a | не сравнивалось |

- Счётчики proto для 47.6 и 48.10 — артефакты пробелов декомпиляции тогдашнего конвейера jadx, а не реальные удаления или добавления; не стройте цепочки дельт через них (`found`, research archive `NOTE.md`). 49.6 и 2.27.2.2 получены извлечением из smali (`protoc` OK), поэтому шаг 1089 к 1087 от 45.10 к 49.6 сравнивает два метода и считается шумом (`inferred`).
- Число нативных библиотек 85 на 47.5 против 84 на 49.6 в research archive не расписано (U19).
- Business 2.27.2.2: 971 сообщение proto, 256 enum (Business 49.5: 959 сообщений).

### 1.2 Что не изменилось

| Область | Диапазон сборок | Результат | Уровень |
|---|---|---|---|
| Таблица тегов и словарь кодека binary-node | 41.6 к 45.10 | байт-в-байт идентичны; сместились только имена классов | `found` |
| Контейнер superpack (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`, версия заголовка 129) | 41.6 к 45.10 | раскладка идентична; рост числа записей 81 к 84 вызван только сменой набора библиотек | `found` |
| Словарь расширений message-stanza | 41.6 к 45.10 | без изменений, кроме одной неразрешённой строки (U9) | `found` |
| Линия подписи APK | 48.10 к 2.27.2.2 | те же дайджесты сертификатов, тот же Google source stamp (раздел 6) | `found` |
| Выборочно проверенные типы сообщений (`requestLocationMessage`, `eventInviteMessage`, админ-типы newsletter, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6 к 45.10 | без изменений | `found` |
| Набор операций `wamo` | 38.10 к 2.27.2.2 | 22 операции в каждой сборке; только ротации `doc_id` | `found` |

---

## 2. 2.26.38.10 к 2.26.41.6 (базовая сборка)

Базой diff на диске была 2.26.36.1; отнесение к 38.10 — `inferred` по закоммиченным свидетельствам 38.10 (U3). Источник: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Основные счётчики (36.1 к 41.6, `found`)

| Показатель | Значение |
|---|---|
| Новые каталоги smali-пакетов `com.whatsapp.*` | 206 |
| Activity в манифесте | 813 к 861 (+84 новых имён, 36 удалено; около 35 удалений — рефакторинг пакета settings, а не удаления) |
| Манифест, прочее | +1 provider, +1 receiver, +3 service (один перемещён), +3 `uses-permission`, +1 объявленный `<permission>`, +2 `<meta-data>` |
| Новые / удалённые ключи `strings.xml` | 2015 / 582 |
| Новые записи `assets/` | 2 (`vmvnc`, `api_key.txt`; файл ключа не читался) |
| Банк булевых AB-prop гейтов `u1` | 564 к 575 (+11); `u2` 20744 к 20785; `u4` 69 к 72; `u6` 34 к 35 (имена гейтов `unknown`, только числовые id) |

### 2.2 Новые кластеры функций

| Кластер | Пакеты / поверхность | Wire и достижимость | Уровень |
|---|---|---|---|
| Hatch / Muse agent + VM agent-browser | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; носитель Noise-gateway, аттестация AMD SEV-SNP, плоскость управления `hatch-api.meta.ai`, поток noVNC | отдельный аттестованный транспорт, недостижим для стороннего клиента; фреймворк старше 41.6 (есть в свидетельствах 38.10), здесь новое — развёртывание транспорта | `found` (пакеты, манифест), `inferred` (сборка-источник) |
| Usernames | `infra.usernames`, `.revocation` | операции `w:mex`: доступность, подсказка, отзыв | `found` |
| Редизайн password / passkey / 2SV / trust-device | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | рефакторинг UI поверх неизменного wire (пароль = OPAQUE, passkey = FIDO2); OAuth linking = WhatsApp как IdP для партнёров | `found` (UI), `inferred` (wire не менялся) |
| Meta Saves | `metasaves.*` | persisted-запросы FOA через мост WAFFLE, не обычный MEX | `found` |
| Запросы на соединение | `connectionrequests.*` | request-to-connect через мост FOA | `found` |
| Группы 3P interop | `interopui.migration`; 7 операций interop MEX | JID `@interop`; wire-поверхность не изменилась относительно снимка 2.26.26.4 | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (поле 122) вырос до 13 полей, новое `status` (13); 16 операций событий `www` | `found` |
| Миграция каналов + планирование | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; stanza запланированного сообщения | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (глубокая заметка research archive, не перепроверялась) | `found` (по research archive) |
| Резервная копия Labyrinth | `labyrinth`, `labyrinth.sync` | 4 операции Labyrinth `www`; крипто нативная (`labyrinth_wa_jni`) | `found`; происхождение `inferred` на 38.10 или раньше |
| Звонки с codec avatar | `calling.codecavatar` | переиспользует действия звонка `extension` 79/81; зависит от оборудования | `found` (пакет), `inferred` (механизм) |
| Brazil Pix | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` — запись на приём | `found` |
| Push Amazon Device Messaging | `infra.push.adm`; receiver `AdmMessageReceiver`; permission `com.amazon.device.messaging.permission.RECEIVE` | только push-транспорт | `found` |
| Живая диктовка / транскрипция | `conversation.composer.livedictation.*`, `speechrecognition` | ML на устройстве | `found` |
| Priority inbox, contacts hub, переключатель аккаунтов | `priorityinbox`, `contactshub`, `switcher.binding` | локально на клиенте | `found` (пакеты), `inferred` (охват) |
| Звуковые стикеры, fun stickers | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 существовал уже в 38.10, не добавлен в 41.6 | `found` |
| Редактор Meta AI / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | серверный GenAI | `found` (пакеты) |
| Прочее | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (промо-допуск Meta, не мод WAEnhancer), `aura.*`, компаньон `orbit`, reCAPTCHA при регистрации, `FamilyAppsCredentialsProvider` | разное | `found` |

### 2.3 Дельты proto (38.10 к 41.6)

Итого (`found`): сообщения 1052 к 1061 (+9), поля 4864 к 4917 (+53); сопоставлено 965 сообщений, 0 удалений полей. Списки добавлений/удалений по сторонам — шум обфускации сталкивающихся мелких вспомогательных типов.

| Хост | Новые поля | Уровень |
|---|---|---|
| `Message` (верхний уровень) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (поле), `inferred` (имена хоста и типа) |
| Метаданные плагина CTWA | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (имя не восстановлено) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| Тип `SyncActionValue` | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (поле), `inferred` (хост) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| Тип `EventInviteMessage` | **13** `status` (enum) | `found` (поле), `inferred` (хост) |
| Метаданные видео | **33** `dashManifestUrl` | `found` (поле), `inferred` (хост) |
| Прочее | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), поля gradient-boost tree 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (поле), `inferred` (хост) |

`fileSize` и `thumbnail` — поля контекста агента Meta AI, а не поля медиа чата (глубокая заметка research archive).

### 2.4 Изменения `doc_id` (38.10 к 41.6)

| Каталог | Количество | Добавлено | Удалено (оставлено как неопределённое) | Ротировано |
|---|---|---|---|---|
| `mex` | 225 к 227 | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 к 220 | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 операции Labyrinth (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | нет | нет | 2 / 1 / 3 |

### 2.5 Нативные библиотеки и подпись на 41.6

81 библиотека в индексе superpack (`found`, статический индекс). Свидетельств о подписи или канале этой сборки в research archive не записано (U1).

---

## 3. 2.26.41.6 к 2.26.45.10 (Business-пара 2.26.45.7)

Источник: research archive `Etc/whats-new-2.26.45.10/`. Сторона 41.6 восстановлена из сохранившегося дерева smali, так как её исходный APK утрачен (U4).

### 3.1 Diff пакетов

| Пункт | Значение |
|---|---|
| Каталоги пакетов `com.whatsapp.*` | 1847 к 1945 (14 dex-шардов против 13) |
| Новые / удалённые | 142 / 44 (итого +98), `found` (наличие каталога) |
| Удалены, но не стёрты | минимум 3 из 4 выборочно проверенных: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (переименован в поток `dcpiap/iap/consumer`), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` сохранились как классы, слитые R8, в общем обфусцированном пуле (`found`, по сохранившимся строковым литералам) |
| Удалены, свидетельств ни за, ни против нет | около 39 из 44 (U6) |
| Вероятные реструктуризации | `hatch/computer` вытеснен `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions`; `ml` и `ml/v2/scheduler` перешли в новый `ml/neural` (`inferred`) |
| Удалены, статус неизвестен | `infra/push/adm` (push ADM), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 Новые кластеры функций

| # | Кластер | Пакеты | Конкретная поверхность | Уровень |
|---|---|---|---|---|
| 1 | Продуктовый слой Hatch/Muse | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | модель grant/revoke по коннекторам; экспорт данных, сброс, import-memory; многоуровневые платные планы с биллингом IAP; история browser-задач со скриншотами; карточки идей с `IdeaExecuteRequestWire` | `found` |
| 1a | PIN CVM | `hatch/cvm`, `hatch/cvm/pin`, новая `libvesta_client_jni.so` | PIN — пароль OPAQUE PAKE (+ пост-квантовая обёртка) к `hatch-api.meta.ai/hatch/vesta-auth/*` для восстановления идентичности устройства CVM и выбора чипа SEV-SNP (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`); обычный HTTPS, не аттестованный канал Noise; **не хранилище карт** (нет полей карты, PAN или биллинга) | `found` |
| 2 | Аудитории phone-number-sharing | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); списки `allow_list`, `contact_exclude_list`, `deny_list`, `none`; ключ кэша `dhash` | `found` |
| 3 | Org-аккаунты | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); токен приглашения через referrer | `found` |
| 4 | Покупки в приложении / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 новых операций `whatsapp-schema` (`IAC*`, `DCP*`); Google Play Billing обёрнут `com.facebook.payments.dcp.xapp`; поля запроса прослежены только для `DCPFulfillIAPTransactionsMutation` | `found` |
| 5 | UI Private Search | `privateai/privatesearch`, `searchui/search/psisearch` | тип треда bot-чата `PRIVATE_SEARCH`; запрос отправляется как обычное исходящее сообщение боту (тот же механизм, что в `WA_META_AI.md`); вычисления PSI/TEE остаются нативными (`libpsi.so`) | `found` |
| 6 | Отправка темы по чату | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | обои загружаются как E2EE-медиа через общий координатор загрузки; нового proto-сообщения или MEX-операции нет | `found` (отправка), поле хоста `unknown` (U11) |
| 7 | Одобрение вступления в сообщество | `community/product/joinapproval` | сообщества адресуются по JID группы; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; новая `JoinMembershipForm` (сторона отправки `inferred`) | `found` / `inferred` |
| 8 | Переработка ban-appeal | `userban/data`, `userban/signals` | прогрев Play Integrity (`BanAppealPlayIntegrityPrewarmer`) перед отправкой токена `ban_appeal` | `found` |
| 9 | UI редактирования опросов | `polls/ui/edit` | нового поля proto нет; добавление варианта, `inferred`, идёт через `pollAddOptionMessage` (121); путь переименования/удаления `unknown` (U12) | `found` (UI) |
| 10 | Счётчик звёзд newsletter | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, до 100 id сообщений на задачу, планирование через WorkManager) | `found` |
| 11 | PKI сообщений ботов | `bot/infra/message/signature` | `FetchBotPKICRL` (поле `crl_name`, кэш CRL с `nextUpdate` и backoff); операция уже была в каталоге 41.6 (ротирована), нов только клиентский пакет | `found` |
| 12 | UI кошелька Meta Pay | `payments/mpwwallet` | клиентский UI для операций `WaWallet*`; имя операции из класса не получено | `found` (UI) |
| 13 | Согласие родителя-спонсора для подростка | `vpc/sponsor` | фрагменты approve, decline, cannot-review; decline запускает обратный отсчёт удаления аккаунта (`account_deletion_time_ms`); расшифровка «VPC» `inferred`; сетевой путь не прослежен | `found` (UI) |
| 14 | Консолидированные RPC жалоб на спам | `reportinfra` | `SpamReportRepo` плюс один RPC на поверхность (личный чат, группа, статус канала, событие, newsletter, статус); литерал пути отправки `unknown` | `found` |
| 15 | Локально на клиенте | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | лист подтверждения OTP, съёмка двумя камерами, параллельное дешифрование при переносе, жизненный цикл WAFFLE SSO | `found` (чтение), достижимость `unknown`, где операция не получена |

Проверка сирот: 105 из 142 новых пакетов не были названы первой кластеризацией; четыре существенны (строки 11-14), около 100 — UI/инфраструктура (`found` имена, `inferred` роль).

### 3.3 Ассеты и Business

| Пункт | Результат |
|---|---|
| `assets/vmvnc/` | клиент noVNC в WebView; нативный код владеет сокетом (Tigon, `Authorization: Bearer <jwt>`) и ретранслирует RFB через JS-объект `AndroidVncBridge` (`found`); добавляет детали механизма, не достижимость |
| `assets/versioning/phoenix-features.json` | схема/DSL движка правил (`pass`, `choice`, id `resource` вроде `send_fds_iq`, `open_bloks_screen_graphql`), а не таблица флагов (`found`) |
| `npci_otp_rules.json` | regex-правила OTP для индийского UPI (`found`) |
| Business 2.26.45.7 против consumer 45.10 | 4281 против 3710 smali-путей пакетов; 45 корней `com/whatsapp/*` только для Business (away/greeting/quick-reply, редактирование ярлыков, аутентификация агента, создание рекламы, сосуществование с Cloud-API, metabilling); стек React Native + Fresco (88 каталогов `com/facebook/react` против 0 в consumer); 215 операций `facebook-schema` только для Business; идентичные каталоги `mex` и `wamo`; 5 библиотек только для Business (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); proto Business на этой сборке не сравнивался (U22) |

### 3.4 Proto (41.6 к 45.10)

| Метрика | 41.6 | 45.10 |
|---|---:|---:|
| Сообщения | 1061 | 1089 (+28) |
| Поля | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Ошибки разбора | 0 | 0 |

- Среди структурно стабильных сообщений после нормализации ссылок ни одно поле не добавлено и не удалено (`found`); рост реален, но не привязывается к именованным типам (U7).
- Одно разрешённое добавление: **13** `recentConversationsOnDemandRequest` в `peerDataOperationRequestMessage` (хост `DKo`, новый вложенный класс `L8f`), только primary-устройство, под AB prop, выключенным по умолчанию (`found`). Экстрактор ошибочно назвал `L8f` как `BwaInfo`.
- Неразрешённые слабые сигналы (`inferred`): имена `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` и enum `AudienceType` отсутствуют в картах 45.10; в пределах уровня шума сопоставления (U7).
- Строка ошибки `FMessageStopGeneration` `promptMessageKey` в 45.10 отсутствует (`found`); лучшее объяснение (`inferred`): stop-generation переехал в GraphQL (`MetaAIStopGenerationMutation` в новом необфусцированном `com/meta/metaai/stopgeneration/`) (U10).

### 3.5 Изменения `doc_id` (41.6 к 45.10, четыре релиза)

| Каталог | Количество | Добавлено | Удалено | Ротировано |
|---|---|---|---|---|
| `mex` | 227 к 242 | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 к 244 | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 кошелька (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (GenAI Imagine video: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 к 17 | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 к 57 | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

Долю ротаций объясняет разрыв в четыре релиза (`inferred`). Функциональные трактовки новых операций — `inferred`, если не прослежены в разделе 3.2.

### 3.6 Нативные библиотеки и телеметрия

| Пункт | Значение | Уровень |
|---|---|---|
| Набор библиотек | 81 к 84; добавлены `librust.so` (5,178,480 B), `libsigmux.so` (10,008 B), `libvesta_client_jni.so` (15,888 B); не удалено ни одной | `found` (статический индекс) |
| Содержимое | у 80 из 81 общих библиотек новый хэш содержимого; байт-в-байт идентичных нет | `found` |
| Изменения размера (по индексу) | `libwhatsapp.so` 13,921,640 к 8,588,696 B; `libwhatsappmerged.so` 8,467,304 к 6,987,832 B; `libar-bundle5.so` -2.0 MB; `libctsmarttrim-frame-based-native.so` 1,906,360 к 263,896 B; `libexecutorch.so` +430 KB | `inferred` (размеры индекса расходятся с размерами device-oracle для `libwhatsapp.so`) |
| Суточный WAM | 218 к 318 числовых слотов (+100 id, 0 удалено); идентичность события (id 1158) не изменилась; 96 новых id (269-364) читаются как счётчики keystore / миграции учётных данных, сопоставление id-имя неоднозначно | `found` (счёт), `inferred` (блок `sg_*`) (U8) |
| Словарь stanza | `deprecated_lid_session` больше не находится дословно | `unknown` (U9) |

---

## 4. 2.26.45.10 к 2.26.49.6 (промежуточные сборки)

Для этих сборок сравнивались только каталоги MEX, счётчики proto и индекс superpack; свипа пакетов, манифеста или функций в research archive нет (U5).

### 4.1 Дельты `doc_id` по переходам

| Переход | `mex` | `www` | Прочее | Заметные добавления (`found`) |
|---|---|---|---|---|
| 45.10 к 47.6 | 242 к 247 (+5, 7 рот.) | 244 к 256 (+13, -1, 7 рот.) | `facebook-schema` 17 к 16 | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; удалена `OrgMemberSearch` |
| 47.6 к 48.10 | 247 к 249 (+3, -1, 4 рот.) | 256 к 275 (+19, 11 рот.) | `facebook-schema` 16 к 17 | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (согласие подростка); 10 операций `Caravan*` (планы, checkout, информация об установке); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; удалена `GetSuggestedContacts` |
| 48.10 к 49.6 | 249 к 252 (+3, 2 рот.) | 275 к 278 (+3, 9 рот.) | `whatsapp-schema` 1 рот. (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (age graduation, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; ротации сосредоточены в планах Caravan и Events |

### 4.2 Прочие факты

| Пункт | Результат | Уровень |
|---|---|---|
| Superpack на 47.x | распакованный на устройстве пакет из 85 библиотек (маркер пакета `2.26.47.5:arm64-v8a`) использован для проверки байт-точного извлечения | `found` |
| Подпись на 48.10 | v1, v2, v3, v3.1 true, v4 false (нет `.idsig`), SourceStamp true | `found` |
| versionCode | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| Proto на 49.6 | 1087 сообщений, 248 enum, 82 заглушки `fieldN` | `found` |

---

## 5. 2.26.49.6 к 2.27.2.2 (текущая)

Источники: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, diff proto, `native-libs/info.md` раздел «2.27.2.2 update», `Etc/dev-beta-features-2.27.2.2/`. Таблицы по операциям и библиотекам находятся в связанных отчётах; здесь резюмируются только дельты.

### 5.1 Изменения `doc_id` (число операций перепроверено в поставляемых ассетах: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Каталог | 49.6 | 2.27.2.2 | Добавлено | Удалено | Ротировано |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

Всего 17 ротаций. Таблицы старых/новых `doc_id`: `WA_GRAPHQL_MEX_IDS.md` раздел 4.

| Группа | Добавленные операции | Гейт или трактовка (гейт/значение по умолчанию `found`, трактовка `inferred`) |
|---|---|---|
| Group / community MEX | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` ротирована) | поэтапная замена групповых IQ-операций на MEX; `GroupUpdateParticipantProperty` под AB 45522 (по умолчанию false); место вызова `GroupRevokeAddRequests` не найдено (U17) |
| AI-стикеры | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | гейт AB 41928, по умолчанию false; `ImagineSpotlightMutation` удалена (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | гейт пути member-browser AB 33864, в prod по умолчанию false |
| Онбординг Muse | `HatchMuseInviteCodeGetMutation` | дескриптор гейта 46337, false |
| Платежи | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | UPI bill checkout только для consumer; гейт Caravan AB 39622, по умолчанию false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | ветка FMX business holdout; гейт AB 36764, по умолчанию false |
| Аккаунт / конфиг | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | значок в настройках; MobileConfig до регистрации (`inferred`); список приватности in-app-browser |

### 5.2 Состояние функций в 2.27.2.2 (все выключены по умолчанию; серверное значение по аккаунту `unknown`, U18)

| Функция | APK | Нового в этой сборке | Свидетельство |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 операции; новизна UI-пакета относительно 49.6 `unknown` (U23) | пакет в обоих APK, гейт AB 41928 |
| Caravan = «Travel eSIM» (`com.whatsapp.caravan`, 46 smali-файлов) | только C | `CaravanContractQuery`, 2 ротации; 10 операций `Caravan*` впервые появились на 48.10 | гейт AB 39622 плюс non-minor плюс серверная допустимость |
| Агент Group Muse (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 операции; `WassCreateGroupMuseMutation` впервые появилась на 47.6 | гейты 33864, 37866 |
| Invite-код Muse и upsell | C + B | `HatchMuseInviteCodeGetMutation`; причины отказа вроде `under_18`, `business_app`, `companion_device`, `cvm_disabled` | дескриптор 46337 |
| Каналы переезжают в Chats | C + B | задокументирован клиентский автомат состояний (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); операции датируются 41.6 | гейт AB 38695 |
| Инкогнито-чат с Meta AI | C + B | состояние задокументировано | дескриптор 29865 |
| Business holdouts | C + B | 2 операции | `BizIntegritySignalsManager` |
| Звонки через smart-glasses | C | поля proto в носимом сообщении `Call` | deep link `whatsapp://smartglasses` |

### 5.3 Дельты proto

Метод: сопоставление сигнатур, не зависящее от имён. Consumer: 1046 идентичных, 37 изменённых, 16 несопоставленных новых, 12 несопоставленных старых. Business: 924 / 30 / 15 / 11. Строки с map-типами (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`) показываются как изменённые, когда в экстракторе изменился вид держателя map; это не изменения wire, пока не проверено построчно (`found`, заметка о методе).

| Поле(я) | Хост (id 2.27.2.2) | Трактовка | Уровень |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | назначение TEE-кластера (новая строка `tier` в действии, клиентский enum только `DEBUG` и `RC`), настройка папки каналов, расписания списков (mute/hide вне часов) | `found` (поля), `inferred` (семантика) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | id группировки альбома; UI альбомов существовал раньше | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | метаданные потоковой выдачи ответа GenAI (`inferred`) | `found` (поля), хост `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | хост не определён | `found`, хост `unknown` (U24) |
| Состояние Agent / Hatch: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | корень состояния агента и сообщения допуска (`inferred`) | `found` (поля) |
| Профиль handshake / auth: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | только имена | `found` (поля), роль `unknown` |
| Звонки smart-glasses: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; **16/17** те же MAC в `DAM`; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | как указано | движок звонков носимого устройства | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | как указано | счётчики и флаги; тёмного UI для счётчика не найдено | `found` |

Обфусцированные id ротируются в каждой сборке: приведённые id действительны только для 2.27.2.2 и не должны сопоставляться с id 49.6 иначе как через diff сигнатур.

### 5.4 Нативные библиотеки (84 к 89: 63 изменены, 20 идентичны, 6 новых, 1 удалена)

Вердикты: 20 идентичных, 33 только пересборка, 26 незначительных, 4 существенных, 6 новых (`found` для ELF, diff `nm` и `strings`, `inferred` для сопоставления на уровне функций). Детали по библиотекам: `WA_NATIVE_LIBS.md` раздел 3.

| Изменение | Библиотеки |
|---|---|
| Существенные | `libar-bundle5.so` (примерно на 24% меньше, код камеры/IGLU вынесен), `librust.so` (верификатор аттестации hatch удалён, JNI API инициатора Shortcake/PQ-v3 с привязкой AAD, экспорты 538 к 498), `libwasafe.so` (12,960 к 21,608 B; заглушка `WASafeSignalsPrepare` стала зондом VM/эмулятора), `libwhatsappmerged.so` (гибридный профиль Noise PQ, метки hatch noise-auth v1 к v2, верификатор SEV и интерфейс chip-allowlist) |
| Новые | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Удалённые | `libwa_sandboxed_gifimage.so` (причина неизвестна, U15); `libfb_sqlite_3530200.so` и `libminscompiler-jni.so` исчезли ещё на 49.6 |
| Тулчейн | многие библиотеки получили AArch64 BTI/PAC `.note.gnu.property` и PLT-заглушки `bti c` (учтены как только пересборка) |
| Обновления встроенных библиотек | {fmt} v9 к v12 (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), ядро dav1d 1.5.1, Yoga CSS grid |

Нативные библиотеки Business на 2.27.2.2 упакованы в superpack и не распаковывались (U13).

### 5.5 Business на 2.27.2.2

| Пункт | Значение | Уровень |
|---|---|---|
| Компоненты манифеста | consumer 1123, Business 1305; только Business 306, только consumer 124 | `found` |
| Persisted-операции GraphQL (все ассеты) | consumer 587, Business 793; только Business 234, только consumer 28 | `found` |
| AB-коды, читаемые через `A1J` | consumer 4548, Business 4796; общих 4250, только Business 546, только consumer 298 | `found` (коды), `inferred` (имена из каталога 2.26.35.8) |
| Скомпилированные таблицы значений AB по умолчанию | идентичны для каждого кода, кроме 45720 (только consumer, int 20, читатель не найден) | `found` |
| Dev-поверхность только Business | React Native `DevSettingsActivity` (`exported=false`, без launcher, бандл грузится из assets) | `found` |
| Ассет `mex` Business против consumer | байт-в-байт идентичен на 49.5; на 2.27.2.2 не пересравнивался (U14) | `found` / `unknown` |

---

## 6. Факты о сборке, подписи и канале по версиям

`apksigner verify` перезапущен здесь на `base.apk` consumer и Business 2.27.2.2; колонка 48.10 — более ранняя проверка research archive.

| Факт | 2.26.48.10 consumer | 2.27.2.2 consumer | 2.27.2.2 Business | Уровень |
|---|---|---|---|---|
| Проверенные схемы | v1, v2, v3, v3.1 true; v4 false | то же | то же | `found` |
| Подписант, SDK 33+ | `CN=WhatsApp LLC`, SHA-256 сертификата `fb920d38...f4a6c2` | то же | то же | `found` |
| Подписант, SDK 24-32 (линия v3) | `CN=Brian Acton`, SHA-256 сертификата `3987d043...5d44` | то же | то же | `found` |
| Google source stamp | SHA-256 сертификата `3257d599...bd6d` | то же | то же | `found` |
| Debuggable / `testOnly` / секретные dialer-коды | n/a | false / нет / нет | false / нет / нет | `found` |
| Канал релиза | n/a | `release_channel=beta`, `app_build=beta`, About показывает "Version 2.27.2.2 (Beta)" | то же | `found` |
| Скомпилированное время сборки / истечение | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 дней) | истечение 06:06:54 UTC (+106 с) | `found` |
| Приоритет истечения | n/a | pref `software_forced_expiration`, затем `client_expiration_time`, затем скомпилированная константа; сервер может принудить через причину логина 405 | то же | `found` |
| Opt-in раннего доступа | n/a | строка в Settings под AB 22039 (по умолчанию false); группа Oxygen `wa_public_beta` | заглушено | `found` |

- Между 48.10 и 2.27.2.2 подпись не менялась (`found`). Сертификаты 41.6, 45.10, 47.6 и 49.6 не проверялись (U21).
- В отличие от 2.25.20.83 (`app_build=release`), чьё истечение равнялось base + (90 + k) дней с джиттером по номеру телефона, у 2.27.2.2 единая константа: 47 дней после времени сборки (`found`, арифметика); трактовка как канала beta — `inferred`.
- Диалог истёкшей сборки всегда содержит кнопку "Leave Testing Program" (`https://play.google.com/apps/testing/<package>`); код общий с 2.25.20.83, поэтому это не доказательство трека Play beta (`found`).
- Проверка установщика Play (`getInstallerPackageName` равен `com.android.vending`) питает установщик модулей on-demand; поведение sideload-сборок — `inferred`.

---

## 7. Опровергнутые и исправленные утверждения

| Прежнее утверждение | Тег версии | Исправление | Где |
|---|---|---|---|
| `hatch/cvm` — хранилище виртуальных карт под PIN | резюме `features.md` 45.10 | CVM — восстановление идентичности устройства / аттестации чипа через OPAQUE PAKE; поля карты нет | research archive `deep-hatch-cvm.md` |
| Новое сообщение proto `BwaInfo` | diff proto 45.10 | ошибочная метка matcher; это поле 13 в `peerDataOperationRequestMessage` | проверено вручную, `found` |
| Тема чата связана с `BwaInfo` | `features.md` 45.10 | перекрёстная ссылка удалена; не связаны | research archive `features.md` раздел 6 |
| Meta Saves и запросы на соединение — обычный MEX | первый проход 41.6 | шесть persisted-запросов FOA через мост WAFFLE | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` и `thumbnail` — поля медиа чата | diff proto 41.6 | поля контекста агента Meta AI | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` добавлено в 41.6 | 41.6 | oneof уже существовал в 38.10 | research archive `deep/media-and-creation.md` |
| `p2ppills` относится к платежам | первый проход 41.6 | запись на приём | research archive `deep/payments.md` |
| Private Search только native/TEE | `features.md` 45.10 | отправка запроса — обычное сообщение bot-чата; нативны только вычисления PSI | research archive `deep/private-search-ui.md` |
| Все 44 удалённых пакета — удаления | 45.10 | минимум 3 — слияния R8 | research archive `features.md` раздел удалённых |
| Счётчики сообщений proto на 47.6 и 48.10 отражают реальное изменение | 47.6, 48.10 | артефакты пробелов декомпиляции | research archive `NOTE.md` по сборкам |

---

## 8. Перекрёстные ссылки

| Тема | Отчёт |
|---|---|
| Все `doc_id` и таблицы 49.6 к 2.27.2.2 | `WA_GRAPHQL_MEX_IDS.md` |
| Роли библиотек и дельты 2.27.2.2 | `WA_NATIVE_LIBS.md` |
| Beta-, debug-, developer- и dark-функции 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| Агент Hatch/Muse, CVM/Vesta, транспорт VM | `WA_HATCH_MUSE.md` |
| Поверхность приложения Business | `WA_BUSINESS_APP.md` |
| Usernames и приватность номера телефона | `WA_USERNAME.md` |
| Каналы (миграция, планирование, счётчик звёзд) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| История групп, сообщества, одобрение вступления | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Org-аккаунты | `WA_ORG_ACCOUNTS.md` |
| Согласие подростков | `WA_TEEN_ACCOUNTS.md` |
| Ban appeal и RPC жалоб на спам | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Wire bot-чата Meta AI, отправка Private Search | `WA_META_AI.md` |
| Действия app-state (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| Целостность клиента, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Платежи, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| Телеметрия WAM | `WA_WAM_ANALYTICS.md` |
| Interop-группы | `WA_INTEROP.md` |
| Стикеры | `WA_STICKERS.md` |
| Опросы | `WA_POLLS.md` |
| Загрузка медиа темы чата | `WA_MEDIA_UPLOAD.md` |

---

## 9. Примечания / ограничения

- Только статический анализ (apktool smali, ассеты, `apksigner`, `nm`, `strings`). Ни одна строка не `tested`; ничто здесь не является наблюдением трафика.
- Обфусцированные id (`PXV`, `DKo`, `L8f`) ротируются в каждой сборке и действительны только для версии, указанной рядом.
- Версия в заголовке 2.27.2.2 отражает части, перепроверенные здесь (подпись, `apktool.yml`, число операций в ассетах). Более старые разделы несут тег своей сборки и взяты из свидетельств research archive без повторного вывода; глубокие заметки вроде `acp2Setting` = 64 не перепроверялись по APK.
- Вердикты по нативным библиотекам на уровне функций получены сопоставлением отпечатков (размер, callees, строки) и завышают реальное изменение; факты уровня ELF — `found`.
- Строки функций 2.27.2.2 описывают код и скомпилированные значения по умолчанию, а не раскатку. Серверное значение каждого AB prop по аккаунту `unknown`.
- Уровень `found` для чисел из research archive означает, что research archive записал их как found; этот отчёт их заново не выводил.

### 9.1 Неизвестные / непроверенные пункты

| # | Пункт | Почему открыт |
|---|---|---|
| U1 | versionCode, подпись и канал релиза 41.6, 45.10, 47.6 | не записаны в research archive; APK заменены |
| U2 | Сборки 2.26.42.x–2.26.44.x и 2.26.46.x | никогда не анализировались; diff 41.6 к 45.10 и 45.10 к 47.6 охватывают их |
| U3 | Отнесение сборки 38.10 к 41.6 | APK 38.10 нет на диске; `inferred` по закоммиченным свидетельствам |
| U4 | Diff компонентов манифеста и `strings.xml` 41.6 к 45.10 | манифест и ресурсы 41.6 не сохранились |
| U5 | Diff пакетов/манифеста/строк 45.10 к 49.6 и 49.6 к 2.27.2.2 | не выполнялся; строки функций 2.27.2.2 взяты из dev/beta-свипа, а не из diff пакетов |
| U6 | Удалён или перемещён для около 39 из 44 удалённых пакетов (вкл. `infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*`) | корреляция с преемниками не проводилась |
| U7 | Отнесение +28 сообщений и +164 полей (41.6 к 45.10); четыре пропавших имени; `AudienceType` | шум обфускации, ограничения экстрактора |
| U8 | Сопоставление id-имя `sg_*` WAM (96 id) | расхождение счёта 97 против 92 |
| U9 | Отсутствие `deprecated_lid_session` на 45.10 | обработчик расширений stanza не декомпилирован |
| U10 | Является ли старый wire-путь `FMessageStopGeneration` мёртвым кодом | класс недостижим по отладочной информации |
| U11 | Поле хоста `Message`, несущее обои темы чата | не определено |
| U12 | Wire-примитив для переименования опроса и удаления варианта | диспетчер кликов не разрешён |
| U13 | Нативные библиотеки Business 2.27.2.2 | superpack не распакован |
| U14 | Ассет `mex` Business на 2.27.2.2 против consumer | сравнивался только на 49.5; прочие ассеты Business не сравнивались |
| U15 | Почему ушла `libwa_sandboxed_gifimage.so` | преемник не найден |
| U16 | Почему ушла `ImagineSpotlightMutation` | переименование, слияние или перенос на сервер не определены |
| U17 | Место вызова `GroupRevokeAddRequests` | нет попадания `const-string` |
| U18 | Состояние серверной раскатки всех dark-функций 2.27.2.2 | только статика |
| U19 | Дельта библиотек 47.5 (85 библиотек) к 49.6 (84 библиотеки) | не расписана |
| U20 | Прямой diff proto 45.10 к 49.6 | счётчики 47.6 и 48.10 — артефакты; цепочечная дельта не заявляется |
| U21 | Сертификат подписи 41.6, 45.10, 47.6, 49.6 | проверены только 48.10 (research archive) и 2.27.2.2 (этот отчёт) |
| U22 | Proto Business на 2.26.45.7 | схема Business тогда не строилась |
| U23 | Новизна UI-пакетов AI Stickers и Group Muse относительно 49.6 | сравнивались только операции |
| U24 | Имена классов хоста для полей proto 46-48 и 22 в 2.27.2.2 | не разрешены в smali |
