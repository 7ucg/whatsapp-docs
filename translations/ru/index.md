<!-- src-sha1: 20250c1263de832f47645a977c376c68b42a0615 -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Документация по внутреннему устройству **WhatsApp Android**, полученная методом реверс-инжиниринга. Статический анализ APK, без перехвата трафика.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Система банов](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    Жизненный цикл WFAC, BizIntegrityQuery, пометка как подозрительного, спам-сигналы, предотвращение.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken и CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Антиспам-токены аттестации, синхронизация NctSalt, станзы, поля proto, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    JID ботов, поля proto, протокол запрос/ответ, почему Baileys не работает.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Жалобы](WA_REPORTING.md)**

    ---

    Типы жалоб, станза SMAX spam_list, 97 значений spam_flow, токены жалоб, процесс блокировки.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Целостность клиента](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore attestation, Play Integrity, WASafe, флаги телеметрии, что отправляется.

    `APK 2.26.41.6`

-   :material-link-variant: **[Привязка устройств](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    Сценарии QR и pair-кода, подписанная идентичность ADV, список устройств, отвязка.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Операции с username, ключ username, связь с LID, doc_id w:mex.

    `APK 2.26.41.6`

-   :material-lock-check: **[Безопасность аккаунта](WA_ACCOUNT_SECURITY.md)**

    ---

    Вход по паролю (конверт #PWD_WA), PIN, резервная почта, passkeys, доверенные устройства, нативный OPAQUE.

    `APK 2.26.41.6`

-   :material-sync: **[Синхронизация состояния](WA_APPSTATE_SYNC.md)**

    ---

    Коллекции syncd, патчи и снапшоты, MAC и LTHash, обмен ключами, 96 sync actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Транспорт Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd поверх TCP, рукопожатие Noise XX, ClientPayload, кодирование binary node, backoff переподключения, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Сигнализация звонков](WA_CALL_SIGNALING.md)**

    ---

    Stanza звонков, offer и call key, rekey, relay и медиа-путь, групповые звонки, ссылки, журнал звонков.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Загрузка медиа](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, URL загрузки и скачивания, медиаключи HKDF, AES-CBC + HMAC, докачка и повторы, коды результатов, нативное hardening.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

    ---

    Stanza USync, 4 режима, 10 контекстов, 30 типов sync, синхронизация контактов и устройств, LID-маппинг.

    `APK 2.26.41.6`

-   :material-account-group: **[История групп](WA_GROUP_HISTORY.md)**

    ---

    Пакет истории для новых участников, history sync companion-устройств, режимы адресации, лимиты.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Списки рассылки](WA_BROADCAST_LISTS.md)**

    ---

    IQ списков w:b, fan-out, месячная квота, баны за спам-предупреждения, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[Аналитика WAM](WA_WAM_ANALYTICS.md)**

    ---

    Модель событий WAM, 4 канала, загрузка w:stats, приватная статистика, ежедневные события, формат буфера.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Таблицы флагов (21 424 id), MobileConfig, синхронизация props, хранение, overrides, каталог флагов.

    `APK 2.26.41.6`

-   :material-database: **[Локальное хранилище](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db и wa.db, ключевые таблицы, prefs, кэши, бэкапы, пути очистки при выходе.

    `APK 2.26.41.6`

-   :material-key-chain-variant: **[Секреты сообщений](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, ключи HKDF по сценариям, зашифрованные реакции, опросы и события, расширения stanza.

    `APK 2.26.41.6`

-   :material-swap-horizontal: **[Интероперабельность](WA_INTEROP.md)**

    ---

    Интероперабельность чатов со сторонними сервисами (отключена): IQ w:interop, InteropMessage, домены JID, согласие.

    `APK 2.26.41.6`

-   :material-shield-off: **[Обход блокировок](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    Прокси WhatsApp, SOCKS-туннель Psiphon, push разблокировки, relay регистрации, чего нет в сборке.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Серверный UI](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows и WhatsApp Flows, форматы payload, действия, безопасность.

    `APK 2.26.41.6`

-   :material-account-off: **[Поверхность без аккаунта](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Экраны до регистрации, deep links, хосты, идентификаторы, 97 экспортируемых компонентов.

    `APK 2.26.41.6`

-   :material-credit-card-outline: **[Платежи](WA_PAYMENTS.md)**

    ---

    Типы платёжных сообщений, слой credentials UPI/NPCI CL (Индия), GraphQL doc_ids, отказы и ошибки.

    `APK 2.26.41.6`

-   :material-account-child-outline: **[Управляемый аккаунт](WA_MANAGED_ACCOUNT.md)**

    ---

    Родительский надзор (sponsor/dependent), отдельно от бизнес-делегирования BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Просмотр один раз](WA_VIEW_ONCE.md)**

    ---

    Маркировка в proto, применение FLAG_SECURE, локальная задача удаления, случай ошибки unavailable.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Обнаружение модов клиента](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Поверхность обнаружения модов/подделки, общий зонд ACRA, поверхность атаки WaEnhancer.

    `APK 2.26.41.6`

-   :material-bullhorn-variant-outline: **[Каналы и рассылки](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    JID канала/подписка, приглашения админов, типы сообщений newsletter, протокол IQ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[Опросы](WA_POLLS.md)**

    ---

    История версий сообщений опроса (v2-v6), модель приватности голосования, снапшоты результатов, хеширование вариантов.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Стикеры](WA_STICKERS.md)**

    ---

    Типы сообщений sticker/lottie/pack, контракт intent и content provider для сторонних паков.

    `APK 2.26.41.6`

-   :material-calendar-star: **[События](WA_EVENTS.md)**

    ---

    События в стиле календаря, зашифрованные ответы RSVP, жизненный цикл, модель видимости.

    `APK 2.26.41.6`

-   :material-link-variant: **[Ссылки на звонок](WA_CALL_LINKS.md)**

    ---

    Гостевые ссылки на звонок, рукопожатие link_query/link_join, зал ожидания, выделение JID гостю, передача relay/ключа.

    `APK 2.26.41.6`

-   :material-account-group: **[Группы и сообщества](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Структура группы vs. сообщества, `w:g2`/`w:gp2`, полный каталог MEX-операций для групп и сообществ, приглашения, настройки админа, подтверждение вступления в сообщество.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Аккаунты организаций](WA_ORG_ACCOUNTS.md)**

    ---

    Модель сущности аккаунта организации, flow вступления по invite-ссылке + email-OTP, операции `GraphQlOrgApi`/`OrgEmailCodeClient`, отличие от Managed Account и делегирования Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[ИИ-агент Hatch/Muse](WA_HATCH_MUSE.md)**

    ---

    Транспорт VM через Noise-gateway с аттестацией, нативная carrier- + SEV-SNP-аттестация, noVNC-стрим агент-браузера, workspace, OPAQUE-идентичность Vesta/восстановление PIN, платный уровень, вердикт достижимости.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Бизнес-приложение](WA_BUSINESS_APP.md)**

    ---

    Структурный diff Business APK vs. потребительского WhatsApp — эксклюзивные package roots, стек React Native, diff нативных библиотек, асимметрия GraphQL/MEX doc_id.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Аккаунты подростков](WA_TEEN_ACCOUNTS.md)**

    ---

    Flow проверки родителем/опекуном аккаунта несовершеннолетнего, модель навигации, gate верификации возраста, исходы approve/decline/cannot-review.

    `APK 2.26.45.10`

-   :material-binary: **[Кодирование бинарных узлов](WA_BINARY_NODE_ENCODING.md)**

    ---

    Кодек бинарных XMPP-стансов ниже транспорта: байт флагов фрейма, таблица tag-байтов, структура узла, сжатие строк, кодирование JID, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML-стансы](WA_XML_STANZAS.md)**

    ---

    Корпус Web Smax RPC IQ, диспетчеризация server-push стансов, каталог Android-namespace `xmlns`, протокол VoIP `<call>`, SyncD, companion-пейринг.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Каталог атрибутов и child-нод message-стансы, ноды `biz`/`meta`/`bot`/`hsm`/`reporting`, инвентарь 34 диспетчер-хендлеров, таблица неверного использования Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

</div>

!!! info "Скоро"
    Скоро появятся новые отчёты: новые темы и обновления для каждой новой версии APK.

## Участие

Нашли ошибку, хотите новую функцию или тему, которую ещё не охватывает ни один отчёт? Откройте issue — это самый быстрый способ.

[:material-bug: Сообщить об ошибке](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Предложить функцию](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Запросить тему](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Ссылки

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Репозиторий](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Список изменений](CHANGELOG.md){ .md-button }

## Как читать отчёты

!!! success "found"
    Прочитано напрямую в декомпилированном коде APK.

!!! warning "inferred"
    Выведено из контекста кода или именования. Не подтверждено во время выполнения.

!!! failure "(2.26.26.4, not re-verified)"
    Перенесено из более старого APK. Считать возможно устаревшим.

Каждый отчёт заканчивается таблицей **Changes vs 2.26.26.4**. Обфусцированные имена классов (например, `C51530MtC`) меняются с каждой сборкой.

## Область

- Система банов: жизненный цикл WFAC, GraphQL BizIntegrityQuery, уровни доверия
- Пометка как подозрительного: когда, почему, сигналы, предотвращение
- Система жалоб: станзы SMAX, spam_list, типы жалоб
- Детали XMPP: структуры станз, бинарный словарь токенов
- Клиентские сигналы: dhash, скорость сообщений, лимиты рассылок, WaFA
- Жалобы, целостность клиента, привязка устройств, username
