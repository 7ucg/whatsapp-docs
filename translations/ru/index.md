<!-- src-sha1: d4fa0213e5fe9e344fa5319eb75f8e8d1db3b6df -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Реверс-инжиниринговая документация по внутреннему устройству **WhatsApp Android**. Статический анализ APK, без перехвата трафика.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    Жизненный цикл WFAC, BizIntegrityQuery, маркировка подозрительных аккаунтов, спам-сигналы, превентивные меры.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Антиспам-токены аттестации, синхронизация NctSalt, stanza, proto-поля, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    JID ботов, proto-поля, протокол запрос/ответ, почему Baileys не работает.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reporting](WA_REPORTING.md)**

    ---

    Типы жалоб, stanza SMAX spam_list, 97 значений spam_flow, токены жалоб, процесс блокировки.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Аттестация Keystore, Play Integrity, WASafe, флаги телеметрии, что отправляется.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    Сценарии сопряжения по QR и коду, подписанная идентичность ADV, список устройств, отвязка.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Операции с именем пользователя, ключ имени пользователя, связь с LID, doc_id из w:mex.

    `APK 2.26.41.6`

-   :material-lock-check: **[Account Security](WA_ACCOUNT_SECURITY.md)**

    ---

    Вход по паролю (конверт #PWD_WA), PIN, email восстановления, passkeys, доверенные устройства, нативный OPAQUE.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Registration](WA_REGISTRATION.md)**

    ---

    Регистрация номера телефона на Android через HTTPS API /v2/*: таблица endpoint 2.27.2.2, методы OTP и их выбор, поля запроса и ответа по каждому endpoint, 46 причин ошибок, поля ожидания, проверки устройства, key bundle, push-доставка и mex doc_ids.

    `APK 2.27.2.2`

-   :material-sync: **[App-State Sync](WA_APPSTATE_SYNC.md)**

    ---

    Коллекции syncd, патчи и снапшоты, MAC и LTHash, обмен ключами, 96 sync-действий.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise Transport](WA_NOISE_TRANSPORT.md)**

    ---

    chatd по TCP, Noise XX handshake, ClientPayload, бинарное кодирование node, backoff переподключения, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Tigon Transport](WA_TIGON_TRANSPORT.md)**

    ---

    Стек Meta Tigon HTTP/MNS и шлюз DistribGW в WhatsApp: семейства классов, TigonHttpClientConfig, новые DGWTigonService и libdgw-tigon-service.so, канал Tigon Noise, реле OHTTP, libtigon-ue-reporter, маршрутизация против chatd.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Push Notifications and Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    Регистрация push через FCM и Meta FBNS, обработка токена и ключей payload, config IQ urn:xmpp:whatsapp:push, типы входящих push, OTP регистрации, доставляемый через push, и удаление Amazon ADM в 2.27.2.2.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Call Signaling](WA_CALL_SIGNALING.md)**

    ---

    Stanza звонков, offer и call key, rekey, relay и медиапуть, групповые звонки, ссылки, журнал звонков.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Media Upload](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URL загрузки и скачивания, медиаключи HKDF, AES-CBC + HMAC, resume и повторные попытки, коды результата, нативное усиление защиты.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    Stanza USync, 4 режима, 10 контекстов, 30 типов синхронизации, синхронизация контактов и устройств, маппинг LID.

    `APK 2.26.41.6`

-   :material-account-group: **[Group History](WA_GROUP_HISTORY.md)**

    ---

    Пакет истории для новых участников, синхронизация истории компаньон-устройств, режимы адресации, лимиты.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Broadcast Lists](WA_BROADCAST_LISTS.md)**

    ---

    IQ списков w:b, рассылка (fan-out), месячная квота, баны за спам-предупреждения, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM Analytics](WA_WAM_ANALYTICS.md)**

    ---

    Модель событий WAM, 4 канала, загрузка w:stats, приватная статистика, ежедневные события, формат буфера.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Таблицы флагов (21 424 id), MobileConfig, синхронизация props, хранение, переопределения, каталог флагов.

    `APK 2.26.41.6`

-   :material-database: **[Local Storage](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db и wa.db, ключевые таблицы, prefs, кеши, бэкапы, пути очистки при выходе из аккаунта.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[WhatsApp App Data Root](WA_APP_DATA_ROOT.md)**

    ---

    Пофайловая карта приватного каталога данных приложения: структура нескольких аккаунтов, семейства shared_prefs, все 19 баз данных, files/, cache/ и малые каталоги с указанием записывающего компонента, жизненного цикла и чувствительности, только структура.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Local Storage: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Полный каталог shared_prefs: механизм фабрики, файлы по областям с владельцем/происхождением, семейства ключей и типы, prefs с учётными данными (только имена), флаги AI ToS и дрейф 2.26.34.4 → 2.27.2.2.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Local Storage: Caches and Telemetry](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    Кеши на устройстве (трассы QPL, метрики VoIP, Tigon/watls/Bloks/Flows, медиа, WebView) и хранилища телеметрии Falco/Lacrima: расположение, форматы, срок хранения и локальные классы данных, только статический анализ.

    `APK 2.27.2.2`

-   :material-import: **[Android Session Import](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    Хранение ключа Noise в keystore.xml и расшифровка PBKDF2+AES-OFB, сопоставление полей axolotl.db с auth state основного устройства и повторная проверка class-id в 2.27.2.2.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Message Secrets](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, ключи use-case HKDF, зашифрованные реакции, опросы и события, расширения stanza.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Crypto Constructions Catalog](WA_CRYPTO_SCHEMES.md)**

    ---

    Каталог документированных криптоконструкций WhatsApp (#PWD_WA:11, HKDF message-secret, медиаключи, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, ключи звонков, crypt15) с параметрами KDF/шифра, покрытием wa-decrypt и уровнями evidence.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Интероп со сторонними чатами (отключён): IQ w:interop, InteropMessage, домены JID, согласие.

    `APK 2.26.41.6`

-   :material-shield-off: **[Censorship Circumvention](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, SOCKS-туннель Psiphon, push для разблокировки, relay регистрации, что отсутствует.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Server-Driven UI](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows и WhatsApp Flows, форматы payload, действия, безопасность.

    `APK 2.26.41.6`

-   :material-account-off: **[Account-less Surface](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Экраны до регистрации, deep links, хосты, идентификаторы, 97 экспортируемых компонентов.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Deep Links and Intents](WA_DEEP_LINKS.md)**

    ---

    Алиас DeepLinkActivity, парсер и диспетчер, схемы и хосты для consumer и Business, шлюзы reject-reason, ссылки bugbash и override-abprops, а также intent-действия экспортируемых компонентов.

    `APK 2.27.2.2`

-   :material-web: **[In-App Browser Scripts](WA_IN_APP_BROWSER.md)**

    ---

    16 скриптов iabjs_*, внедряемых во встроенный WebView WhatsApp: унифицированный JS-мост с защитой nonce, хуки автозаполнения логина/платежей/OTP, телеметрия, нативные классы-инжекторы, свойства безопасности и открытые вопросы.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Payments](WA_PAYMENTS.md)**

    ---

    Типы платёжных сообщений, уровень учётных данных India UPI/NPCI CL, doc_id GraphQL, обработка отказов/ошибок.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Payments: UPI, NPCI OTP Rules and Common Library](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    Набор ассетов NPCI Common Library (шаблоны версий, валидация, коды ошибок CL, значения credType), форматы блоков credential/challenge и набор из 7 правил автоматического чтения OTP для обоих поколений CL, 2.26.34.4 → 2.27.2.2.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Managed Account](WA_MANAGED_ACCOUNT.md)**

    ---

    Родительский контроль (sponsor/dependent), отличие от делегирования бизнеса BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[View-Once](WA_VIEW_ONCE.md)**

    ---

    Маркировка в proto, принудительный FLAG_SECURE, локальная задача удаления, случай ошибки недоступности.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Client Mod Detection](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Поверхность обнаружения модов/вмешательства, общий зонд ACRA для модов, поверхность атаки WaEnhancer.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Code Transparency](WA_CODE_TRANSPARENCY.md)**

    ---

    JWT прозрачности кода APK (RS256, сертификат Meta, манифесты дайджестов по версиям) и отдельный верификатор артефактов Ed25519 в libtransparency.so: схемы, профили, ключи по id, коды результата.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[APK Signing and Release Channel](WA_APK_SIGNING.md)**

    ---

    Схемы подписи APK v1-v3.1, линия подписанта WhatsApp LLC/Brian Acton с публичными отпечатками, source stamp Google Play, паритет consumer/Business, константы бета-канала релизов и механика 47-дневного встроенного срока действия сборки.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Third-Party Clients and Mods](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    Сравнивает zapo-js (протокольный клиент), WAEnhancer (Xposed-модуль хуков) и FaWhatsApp (репак семейства GB): что каждый меняет, что наблюдает штатное обнаружение 2.27.2.2 и что остаётся неизвестным.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Channels & Newsletters](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    JID канала/процесс подписки, инвайты администратора, типы сообщений newsletter, протокол IQ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[Polls](WA_POLLS.md)**

    ---

    История версий сообщения-опроса (v2–v6), модель приватности голосования, снапшоты результатов, хеширование вариантов.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Stickers](WA_STICKERS.md)**

    ---

    Типы сообщений sticker/lottie/pack, контракт intent и content-provider для стороннего пакета.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Events](WA_EVENTS.md)**

    ---

    События в стиле календаря, зашифрованные ответы RSVP, жизненный цикл, модель видимости.

    `APK 2.26.41.6`

-   :material-link-variant: **[Call Links](WA_CALL_LINKS.md)**

    ---

    Гостевые ссылки на звонки, handshake link_query/link_join, зона ожидания, выделение гостевого JID, передача relay/ключа.

    `APK 2.26.41.6`

-   :material-account-group: **[Groups & Communities](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Структура группы против сообщества, `w:g2`/`w:gp2`, полный каталог MEX-операций для групп и сообществ, инвайты, настройки администратора, подтверждение вступления в сообщество.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Org Accounts](WA_ORG_ACCOUNTS.md)**

    ---

    Модель сущности org-аккаунта, процесс вступления по инвайт-ссылке + email-OTP, операции `GraphQlOrgApi`/`OrgEmailCodeClient`, отличие от Managed Account и делегирования Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse AI Agent](WA_HATCH_MUSE.md)**

    ---

    Транспорт через аттестованную Noise-gateway VM, нативный carrier + аттестация SEV-SNP, поток agent-browser noVNC, workspace, идентичность/восстановление PIN Vesta OPAQUE, платный тариф, вердикт о достижимости.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Business App](WA_BUSINESS_APP.md)**

    ---

    Структурное различие Business APK и потребительского WhatsApp — эксклюзивные корни пакетов, стек React Native, различие нативных библиотек, асимметрия doc_id GraphQL/MEX.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Teen Accounts](WA_TEEN_ACCOUNTS.md)**

    ---

    Процесс проверки родителем/опекуном аккаунта несовершеннолетнего, модель навигации, шлюз проверки возраста, исходы approve/decline/cannot-review.

    `APK 2.26.45.10`

-   :material-numeric: **[Binary Node Encoding](WA_BINARY_NODE_ENCODING.md)**

    ---

    Кодек бинарного XMPP-stanza ниже уровня транспорта: флаги фрейма, таблица байтов тегов, структура node, сжатие строк, кодирование JID, словарь токенов v3.

    `APK 2.26.36.1 (повторно проверено на 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanzas](WA_XML_STANZAS.md)**

    ---

    Корпус IQ Web Smax RPC, диспетчеризация stanza с server-push, каталог namespace `xmlns` для Android, протокол VoIP `<call>`, SyncD, сопряжение компаньона.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[XMPP Namespaces (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Полный каталог Android-пространств имён xmlns/IQ по функциям: направление, глаголы, атрибуты, токены уведомлений, дельты версий до 2.27.2.2 (29 consumer, 30 Business с префиксом) и уровни evidence.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Каталог атрибутов и дочерних node message-stanza, узлы `biz`/`meta`/`bot`/`hsm`/`reporting`, инвентаризация диспетчеризации 34 обработчиков, таблица неправильного использования со стороны Baileys.

    `APK 2.26.35.8 (повторно проверено вплоть до 2.26.47.6)`

-   :material-bug-outline: **[Beta, Debug & Dev Features](WA_DEV_BETA_FEATURES.md)**

    ---

    Каждая бета-, отладочная, разработческая, внутренняя и ещё не включённая функция в потребительской и Business-сборках: что она делает, чем управляется (AB props, prefs, intents, флаги сборки), её значение по умолчанию в поставке, а также механика бета-канала и срока действия.

    `APK 2.27.2.2`

-   :material-code-braces: **[Protobuf Schema Recovery](WA_PROTO_SCHEMA.md)**

    ---

    Как схема protobuf восстанавливается из RawMessageInfo protobuf-lite (2.27.2.2: 1102 сообщения consumer / 971 Business), независимый от имён diff с 2.26.49.6, дельты по темам, использование name_map, скачиваемые файлы .proto.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Wire Message Catalog](WA_MESSAGE_CATALOG.md)**

    ---

    Сгенерированный индекс 114 каталогизированных wire-сообщений: номера полей Message и типы proto, перечитанные из proto 2.27.2.2, ключевые поля, группа, уровень evidence, счётчики использования, ссылки на документы, 8 некаталогизированных полей.

    `APK 2.27.2.2`

-   :material-source-branch: **[Version-to-Version Changes](WA_VERSION_CHANGES.md)**

    ---

    Журнал изменений приложения по сборкам от 2.26.41.6 через 2.26.45.10 до 2.27.2.2: пакеты, функции, дельты proto, изменения doc_id, нативные библиотеки, подпись и факты бета-канала, исправленные утверждения.

    `APK 2.27.2.2`

-   :material-graphql: **[GraphQL/Mex Query ID Reference](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Каждый известный `doc_id` из 6 собственных систем query-ID (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), плюс расхождение ID между Android и Web.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Native Libraries Reference](WA_NATIVE_LIBS.md)**

    ---

    Все 89 нативных библиотек `.so`: размер, экспорты, происхождение, покрытие декомпиляции, назначение inferred/found — каждая со скачиваемым `.zip` реконструированного исходного кода.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[RE Methodology & Tools](WA_RE_METHODOLOGY.md)**

    ---

    Конвейер статического анализа за каждым отчётом: безаппаратное извлечение нативных библиотек Superpack, восстановление обфусцированных имён, реконструкция схемы protobuf, массовая нативная декомпиляция.

    `APK 2.27.2.2`

</div>

!!! info "Coming soon"
    Скоро появятся новые отчёты: новые темы и обновления для каждой новой версии APK.

## Contribute

Нашли ошибку, хотите новую функцию или тему, которую пока не покрывает ни один отчёт? Откройте issue — это самый быстрый способ.

[:material-bug: Report an error](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Suggest a feature](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Request a topic](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Links

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## How to read the reports

!!! success "found"
    Прочитано непосредственно в декомпилированном коде APK.

!!! warning "inferred"
    Выведено из контекста кода или именования. Не подтверждено во время выполнения.

!!! failure "(2.26.26.4, not re-verified)"
    Перенесено из более старой APK. Считать потенциально устаревшим.

Каждый отчёт заканчивается таблицей **Changes vs 2.26.26.4**. Обфусцированные имена классов (например, `C51530MtC`) меняются с каждой сборкой.

## Scope

- Ban-система: жизненный цикл WFAC, GraphQL BizIntegrityQuery, уровни доверия
- Маркировка подозрительных аккаунтов: когда, почему, сигналы, превентивные меры
- Система жалоб: stanza SMAX, spam_list, типы жалоб
- Детали XMPP: структуры stanza, бинарный словарь токенов
- Клиентские сигналы: dhash, скорость отправки сообщений, лимиты рассылок, WaFA
- Жалобы, целостность клиента, сопряжение компаньон-устройств, имена пользователей
</content>
</invoke>
