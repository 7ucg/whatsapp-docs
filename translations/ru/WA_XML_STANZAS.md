<!-- src-sha1: 63d0fdfddd50a3be0e2677a48c4b914185cd8cc2 -->
# WhatsApp XML-стансы — Full RE Report
**Версия:** WhatsApp Web `2.3000.1046183720` (извлечение wa-spec `xml-stanzas`) + деревья узлов WhatsApp Android `2.26.20.8`, литералы namespace повторно проверены вплоть до `2.26.41.6` | **Дата:** 2026-12-03
**Область:** уровень провода binary-XMPP (протокол стансы, туннелированный через Noise), корпус IQ-операций Smax RPC WhatsApp Web, таблица диспетчеризации server-push стансы WhatsApp Web, каталог пространств имён `xmlns` WhatsApp Android, протокол VoIP-стансы `<call>` Android, синхронизация app-state SyncD, сопряжение компаньон-устройств, пространства имён платежей/WAM/encrypt/ToS/bug-report, расхождения namespace/версий между платформами (Web vs. Android)

---

## 1. Обзор

Протокол на проводе WhatsApp ниже транспорта Noise — это binary-XMPP-подобное дерево "стансы" (тег + атрибуты + дети, одна и та же форма на всех платформах клиента). Этот отчёт объединяет две темы brain, документирующие этот уровень с двух разных платформ клиента и двух независимых конвейеров извлечения:

| Поверхность | Платформа | Извлечение | Класс доказательства | Версия |
|---|---|---|---|---|
| Корпус IQ-операций Smax RPC (194 операции) | WhatsApp Web | AST-обход читаемого JS-бандла (`wa-spec` `packages/xml/`) | `found in` (никогда `tested on`) | `2.3000.1046183720` |
| Таблица диспетчеризации server-push стансы (15 корневых тегов) | WhatsApp Web | Тот же конвейер, обход императивных хендлеров | `found in` (никогда `tested on`) | `2.3000.1046183720` |
| Каталог namespace `xmlns` + детальные деревья узлов | WhatsApp Android | Статический декомпайл JADX/Kotlin | `found in` (никогда `tested on`) | `2.26.20.8` (деревья узлов), литералы namespace перепроверены на `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

Оба источника — **чисто статическое** доказательство: трафик не захватывался, ни одна станса не отправлялась и не принималась от живого сервера на любой из платформ. Всё ниже — `found in` исходнике (JS-бандл или декомпилированный APK), если не отмечено явно как `inferred` или `unknown`. Обе платформы используют **независимо пронумерованные схемы версий** — ничто в этом отчёте не сравнивает номер версии Web с номером версии Android; там, где обе документируют одну и ту же концептуальную поверхность (в первую очередь станса `<call>`/`call`), перекрёстная ссылка указана прямо в тексте, а не объединена в одно утверждение.

---

## 2. WhatsApp Web — корпус IQ-операций Smax RPC

### 2.1 Метод извлечения

`found in` собственном README пакета `wa-spec`. Экстрактор обходит каждый модуль `WASmax*RPC` в ежедневно пересобираемом бандле WhatsApp Web. Каждый RPC связывает:

- Один билдер `WASmaxOut*Request` — вызывает `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) с типизированными принудителями атрибутов: `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, опционально обёрнутыми в `OPTIONAL(coercer, val)`.
- N парсеров `WASmaxIn*Response*` — используют примитивы `WASmaxParseUtils.*` (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …) для разбора ответа сервера.
- Обёртки-миксины `*BaseIQ<Type>RequestMixin` — прослежены для восстановления внедряемых атрибутов (`id: generateId()`, тип `get`/`set`).
- Привязка RPC отправляет через `WAComms.sendSmaxStanza`, возвращая первый вариант парсера, у которого `.success` истинно.

Для не-IQ (server-push) стансы используется другой путь восстановления — см. §3.

### 2.2 Размер корпуса

**194 операции** присутствуют в `index.json` этой сборки (верхнеуровневый ключ `operations`). Собственное README пакета указывает, по модулям, а не по именованным операциям: 121 регистрация RPC → 102 дерева запросов + 285 деревьев ответов/входящих, 3541 атрибут, 34 xmlns по всему корпусу IQ. Это **один и тот же корпус в разной гранулярности**, а не расхождение — `found in`.

### 2.3 Разобранный пример — `CompanionHello`

`found in`. Модуль `WASmaxMdCompanionHelloRPC`, корневой тег `iq`, xmlns `md`, тип `set`. Хэндшейк сопряжения компаньона по QR/коду-ссылке; строится через миксин `WASmaxOutMdBaseIQSetRequestMixin`.

```
iq[id=<generated stanzaId>, to="s.whatsapp.net", type="set", xmlns="md"]
  link_code_companion_reg[stage="companion_hello", jid=<userJid, arg t>,
                           contact_point_type=<string, arg t>,
                           contact_point_value=<string, arg n>,
                           should_show_push_notification=<bool?, arg a>]   (min=1 max=1)
    link_code_pairing_wrapped_companion_ephemeral_pub   (presence-only, no content typed)
    companion_server_auth_key_pub                       (presence-only)
    companion_platform_id[]content=bytes                (min=1 max=1)
    companion_platform_display                          (presence-only)
    link_code_pairing_nonce                              (OPTIONAL_CHILD, min=0 max=1)
```

Ответы (2 варианта, совпадают с собственным примером README): `WASmaxInMdCompanionHelloResponseError` (атрибуты `from`: jid, `id`: stanzaId, плюс тело ошибки) и успешный вариант `NotifyCompanion`.

### 2.4 Разобранный пример — `GetGroupInfo`

`found in`. Модуль `WASmaxGroupsGetGroupInfoRPC`, корневой тег `iq`, xmlns `w:g2`, тип `get`; миксин `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Ответы (3 варианта): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. Дерево `Success` (полные метаданные группы — участники, тема, создание, описание, настройки disappearing) существует в `index.json`, но не транскрибировано в файле brain (**unknown** деталь сверх этого указания).

---

## 3. WhatsApp Web — таблица диспетчеризации server-push стансы

### 3.1 Диспетчеризация по корневому тегу

`found in`. Всё, что клиент только *получает*, маршрутизируется через внешний switch по корневому тегу в `WAWebCommsHandleLoggedInStanza`. `index.json` этой сборки (ключ `stanzas`) содержит **15 записей корневых тегов**:

| Корневой тег | Дискриминируется? |
|---|---|
| `ack` | нет |
| `call` | слияние `__variants` (24 варианта, см. §3.4) |
| `chatstate` | слияние `__variants` |
| `error` | нет |
| `failure` | нет |
| `ib` | нет |
| `iq` | `discriminator` + карта `variants` |
| `message` | `discriminator` + карта `variants` |
| `notification` | `discriminator` (`type`) + карта `variants` (29 вариантов, см. §3.2) |
| `presence` | слияние `__variants` |
| `receipt` | `discriminator` (`type`) + карта `variants` (см. §3.3) |
| `status` | нет |
| `stream:error` | нет |
| `success` | нет |
| `xmlstreamend` | `noSchema: true` — маркер закрытия потока, логируется/подтверждается, без полезной нагрузки (`found in`) |

Собственный заглавный счёт README для этой поверхности, по модулям хэндлеров, а не по корневым тегам: 13 диспетчеризуемых корневых тегов / 37 под-вариантов / 46 извлечённых деревьев хэндлеров — тот же корпус, другая гранулярность (`found in`).

Не-IQ хэндлеры восстанавливаются обходом таблицы диспетчеризации и, для каждого модуля `WAWebHandle*`, распознаванием одного из трёх стилей разбора: фабрика `WADeprecatedWapParser`, цепочка встроенных методов `ParsableWapNode` (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), либо делегирование Smax-операции `receive*RPC` (записывается как `delegatesToRPC`, схема тогда живёт в корпусе §2, не дублируясь). Наборы значений enum разрешаются на месте прослеживанием ссылок `attrStringEnum`/`attrEnum`/`contentStringEnum` обратно к их таблице на уровне модуля (`WASmaxIn*Enums`, объект `Common` на стороне хэндлера, либо обёрнутая фабрика `$InternalEnum`/`$Mirrored`) — `enumValues` в IR это конкретные разрешённые списки, а не имена-ссылки (`found in`).

**Оговорка, перенесённая из источника, без смягчения:** не-IQ схемы — это наблюдение полей best-effort, а не строгая спецификация. Обязательность/опциональность выводится из варианта аксессора (`attrX` vs `maybeAttrX`); кардинальность выводится из паттернов вызова `forEachChildWithTag`/`mapChildrenWithTag`. Считайте корпус IQ из §2 более строгой из двух поверхностей.

### 3.2 `notification` — диспетчеризация на 29 вариантов

`found in`. Дискриминатор `type`, варианты: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

Разобранный пример — вариант `newsletter`, выбран потому, что он делегирует/прививается, а не разбирается вручную:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: клиент отправляет `ack` обратно (`class="notification"`, `id`, `to`, `type`) — модуль `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

```
notification[from=<newsletterJid>, id=<stanzaId>, offline=<int?>, t=<int>, type="newsletter"]
  live_updates                                    (min=1 max=1)
    messages                                      (min=1 max=1)
      message[server_id=<int 99..2147476647>, id=<stanzaId?>, type=<literal "text"?>,
               edit=<literal "3"?>, is_sender=<literal "true"?>, t=<int?>]  (min=0 max=300)
        __variants: NewsletterQuestion, NewsletterEdit, NewsletterQuestionReply,
                     NewsletterRevoke, NewsletterText, NewsletterMedia,
                     NewsletterPollCreation, NewsletterQuizCreation,
                     NewsletterPollResultSnapshot, NewsletterWAMOEmpty,
                     NewsletterViewsCountViews, NewsletterViewsCountDeprecated
        meta[original_msg_t=<int 1577865600..4102473600>]      (min=1 max=1)
        plaintext[]content=bytes(1..1048576)                    (min=1 max=1)
        reactions -> reaction[code=<string>, count=<int, min=1>]   (max=1000)
        votes -> vote[count=<int, min=1>]content=bytes(32..32)     (max=1000)
        responses_count[count=<int, min=0>]
        rcat[]content=bytes
        forwards_count[count=<int, min=0>]
        views_count[count=<int, min=0>, type=<literal "views"?>]  (max=2)
```

12 видов newsletter-сообщений с контентом (правка/реакция/голос в опросе/счётчик просмотров/…) делят один тег `message`, различаемые по тому, какие опциональные атрибуты/дети заполнены — тот же механизм "объединения дизъюнкцией", что используется для `presence`/`chatstate`.

### 3.3 `receipt` — вариант `is-not-call-receipt`

`found in`. Дискриминатор `type`, 4 верхнеуровневых группы: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. Обычная квитанция о доставке сообщения — это `is-not-call-receipt`, делегирующая парсеру `incomingMsgReceiptParser` (модуль `WAWebHandleMsgReceiptParser`), хэндлер `WAWebHandleMsgReceipt.default`.

| Атрибут | Направление | Тип / значения |
|---|---|---|
| `from` | входящее | jid |
| `id` | оба | stanzaId |
| `t` | оба | время |
| `to` | оба | jid |
| `type` | оба | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | оба | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | оба | userJid? |
| `recipient` | оба | userJid? |
| `is_lid` | входящее | bool? |
| `offline` | входящее | int? |
| `server_id` | исходящее | int |
| `sts` | исходящее | string? |
| `client_thread_id` | исходящее | string? |
| `conversation_thread_id` | исходящее | string? |
| `privacy_token` | исходящее | литерал `"false"` |
| `participant_pn` | входящее | userJid? |
| `participant_username` | входящее | string? |
| `peer_participant_pn` | оба | userJid? |
| `category` | оба | string |

### 3.4 `call` — объединённый узел, сторона Web

`found in`, отмечен экстрактором как best-effort. Единый объединённый узел, хэндлер `WAWebHandleVoipCall.handleCall`. Корневые атрибуты: `e` (время?), `from` (jid), `id` (stanzaId, оба), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (время?), `to` (jid, оба), `version` (int?), плюс `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (опционально), `group-jid` (опционально jid), `notify` (опционально).

Дизъюнкция дочерних `__variants` на 24 варианта: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

Это Web-сторонний взгляд на ту же поверхность провода, которую Android-тема документирует как станса `<call>` — см. §5 и §8 для перекрёстной ссылки; обе схемы выведены независимо и не объединены в одно утверждение.

---

## 4. WhatsApp Android — каталог namespace `xmlns`

`found in`, статический анализ исходников WhatsApp Android APK `2.26.20.8` ("WhatsApp 2.26.20.8 APK sources", собственная заявленная граница источника). Ни одно утверждение в этом разделе не является `tested on`.

### 4.1 Обзор пространств имён

| Namespace (`xmlns`) | Используется для | Детали |
|---|---|---|
| `w:g2` | Группы v2, Сообщества, AI-группы | Покрыто в теме Groups/Communities, не здесь |
| `w:mex` | Социальные функции MEX (GraphQL через WS) | Покрыто в теме `mex-graphql` (Web-сторонний аналог) |
| `usync` | Массовые запросы данных пользователей | Покрыто в теме USync |
| `w:interop` | DMA-интероперабельность (BirdyChat, Haiket) | Покрыто в теме `interop` |
| `status` | Приватность статуса | §4.2 |
| `w:pay` | Платежи UPI / Индия | §4.3 |
| `w:stats` | Отправка статистики WAM | §4.4 |
| `encrypt` | Получение/обмен пре-ключами Signal | §4.5 |
| `privatestats` | Обмен приватность-сохраняющими credential'ами | Покрыто в теме `ban-system` (соседняя) |
| `tos` | Условия обслуживания / согласие CTWA | §4.6 |
| `fb:thrift_iq` | Устаревший баг-репортинг | §4.7 |
| `w:sync:app:state` | Синхронизация app-state SyncD | §4.8 |
| `md` | Регистрация компаньон-устройства (multi-device) | §4.9 |

### 4.2 Приватность статуса (`xmlns="status"`)

`found in`. IQ-стансы с телом `<privacy>`. Все остальные настройки приватности основаны на MEX (§4.10).

```
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← current setting
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← delete a custom list
    </privacy>
← IQ type="result"
```

Внутренний enum `statusDistribution` (`found in`):

| Значение | Атрибут `type` |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (все) |

Поля произвольного списка `<list type="customlist">` (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, дети `<user jid="..."/>`.

**Таймаут:** 32 с; повтор гейтится функциональным флагом **3843** (`found in` — ID/функция флага; обслуживаемое значение контролируется сервером, `unknown`).

### 4.3 Платежи UPI (`xmlns="w:pay"`)

`found in`.

```
→ IQ xmlns="w:pay" type="get" id="{stanza_id}"
    <upi action="upi-get-banks" version="2" provider-type="CREDIT">
      <popular-banks>0,1</popular-banks>
      <account-type>CREDIT,CREDIT_LINE,CURRENT,DEFAULT</account-type>
    </upi>
← IQ type="result"
    <upi><banks>...</banks></upi>
```

Значения `provider-type` / `account-type`: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Другие платёжные операции (PIX Бразилия, управление мандатами, платёжные ключи) идут через HTTPS GraphQL, не через это пространство имён (вне области здесь, согласно источнику).

### 4.4 Статистика WAM (`xmlns="w:stats"`)

`found in`. Отправляется из `JniBridge.java` (ветка `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Обрабатывается нативно `libwa.so`, без участия уровня приложения, согласно описанию источника. Полезная нагрузка `<wam>` — бинарный protobuf-блоб телеметрии (разметка полей: **unknown** здесь). Соседнее покрытие на стороне Web: тема `wam-analytics`.

### 4.5 Обмен ключами шифрования (`xmlns="encrypt"`)

`found in`. Регистрация устройства / обновление ключей — загрузка и получение пре-ключей Signal.

```
→ IQ xmlns="encrypt" type="set"      (upload)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (fetch for a device)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 Условия обслуживания / раскрытие CTWA (`xmlns="tos"`)

`found in`. Раскрытие потребительского согласия CTWA (Click-To-WhatsApp Ad):

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

Также принятие ToS для interop во время инициализации (общая пара id/result `<trackable>`, документированная во флоу инициализации темы `interop`):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS shown)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS accepted)
```

### 4.7 Баг-репортинг (`xmlns="fb:thrift_iq"`)

`found in`. Устаревшая отправка баг-репортов (тег `105`):

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

Существует современный путь через MEX-мутацию `RequestPeerLogsUploadForBugMutation` (вне области здесь; тема `mex-graphql`).

### 4.8 SyncD — синхронизация app-state (`xmlns="w:sync:app:state"`)

`found in`. Синхронизирует чаты/контакты/настройки между multi-device инстансами через peer-сообщения (не напрямую IQ) — зашифрованные protobuf-полезные нагрузки между компаньон-устройствами.

Типы peer-сообщений (зашифрованы Signal, между устройствами):

| Строка типа | Значение |
|---|---|
| `syncd-key-share` | Поделиться ключом шифрования syncd с новым устройством |
| `syncd-key-request` | Запросить ключ syncd у основного устройства |
| `syncd-fatal-exception-notification` | Уведомить основное устройство о фатальной ошибке syncd |
| `companion_syncd_snapshot_fatal_recovery` | Восстановление после повреждения снэпшота |

Имена коллекций (категории app-state):

| Коллекция | Что синхронизирует |
|---|---|
| `critical_block` | Мьюты чатов, закреп, архив (критическое) |
| `default` | Общие настройки чата |
| `regular_high` | Сообщения, медиа |
| `regular_low` | Менее критичное состояние |
| `md_msg_hist` | История сообщений multi-device |

Триггер dirty-синхронизации:

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

См. также тему `appstate-sync` (соседняя, та же подсистема).

### 4.9 Сопряжение компаньон-устройства (`xmlns="md"`)

`found in`. Web-сторонний аналог — операция IQ `CompanionHello` на `xmlns="md"`, §2.3; здесь — взгляд со стороны Android.

Флоу QR-код → связывание компаньона:

1. Основное устройство генерирует QR-код (ref + публичный ключ + ключ идентичности).
2. Компаньон сканирует, отправляет регистрацию `<iq xmlns="md">`.
3. Сервер подтверждает, что устройство связано.
4. Основное устройство отправляет синхронизацию истории компаньону через `syncd-key-share`.

Доставка peer-сообщения (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

Protobuf `SyncActionMessage` несёт мутацию app-state (разметка полей: **unknown** здесь).

### 4.10 Настройки приватности (разделение namespace)

`found in`. Приватность статуса — это `xmlns="status"` (§4.2). Все остальные настройки приватности — MEX-запросы (тема `mex-graphql`), выставляемые через `MexPrivacySettingsHandler`:

| Имя функции | Что контролирует |
|---|---|
| `LAST_SEEN` | Кто видит ваш "был(а) в сети" |
| `ONLINE` | Кто видит, когда вы онлайн |
| `PROFILE_PHOTO` | Кто видит вашу фотографию профиля |
| `STATUS` | Кто видит ваш статус |
| `READ_RECEIPTS` | Видимость отметок о прочтении |
| `GROUPS` | Кто может добавлять вас в группы |
| `CALLS` | Кто может вам звонить |
| `SCREENSHOT` | Блокировка скриншотов |
| `LIVE_LOCATION` | Отправка геопозиции в реальном времени |
| `MESSAGES` | Кто может вам писать |
| `LINKED_PROFILES` | Видимость связывания профилей FB/IG |
| `COVER_PHOTO` | Видимость фото-обложки |
| `GROUPCREATION` | Кто может создавать группы с вами |
| `DEPENDENT_ACCOUNT_MESSAGES` | Сообщения в управляемых аккаунтах |

---

## 5. Android — протокол VoIP-стансы `<call>`

`found in`. Звонки используют собственную станса `<call>` (**не** IQ), узлы строятся через `VoipStanzaChildNode`, отправляются как `<message>` на JID получателя или на `@call`. Android-сторонний взгляд на ту же поверхность, которую §3.4 документирует со стороны Web.

### 5.1 Дочерние теги

| Тег | Направление | Описание |
|---|---|---|
| `offer` | исходящее | Инициировать звонок |
| `accept` | исходящее | Принять входящий звонок |
| `reject` | исходящее | Отклонить входящий звонок |
| `terminate` | оба | Завершить звонок |
| `video` | оба | Метаданные видеозвонка |
| `enc_rekey` | оба | Пере-шифровать ключ звонка (для переподключений) |
| `lobby` | оба | Лобби звонка (групповые звонки) |
| `link_join` | исходящее | Присоединиться через ссылку звонка |
| `link_query` | исходящее | Запросить информацию о ссылке звонка |
| `link_create` | исходящее | Создать ссылку звонка |

### 5.2 Дерево узла `offer`

`found in`, приведено полностью:

```xml
<call to="{recipient_jid}" id="{stanza_id}" call-id="{call_id}">
  <offer>
    <destination>
      <device jid="{device_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
      <device jid="{companion_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
    </destination>
    <device-identity>{binary_identity}</device-identity>   ← companion mode only
  </offer>
</call>
```

### 5.3 Поля `<enc>`

| Поле | Значение | Смысл |
|---|---|---|
| `v` | `"2"` | Версия протокола Signal |
| `type` | `"pkmsg"` | PreKey-сообщение (первое сообщение) |
| `type` | `"msg"` | Обычное сообщение (последующие) |
| data | binary | Зашифрованный сессионный ключ звонка (protobuf `CallMessage`, разметка полей **unknown** здесь) |

### 5.4 Поведение `terminate` / `enc_rekey`

`found in` (ветка управления прочитана из клиента):

- Звонок активен (`CallState.ACTIVE`) или подключён → `terminate` отправляется **с повтором**.
- Звонок с ботом, либо состояние "подключён в одиночестве" → `terminate` отправляется **без повтора**.
- `preSendTerminate()` сначала очищает ожидающие стансы offer.
- `enc_rekey`: механизм `found in`; назначение "для переподключений" — собственная интерпретация источника (**inferred**, не выведена здесь независимо). Отправляется, когда устройство переподключается в середине звонка — новый зашифрованный E2E-ключ конкретно переподключившемуся устройству. Узел `<enc>` включает счётчик повторов, диапазон **0–4**.

### 5.5 Звонки ботов (звонки AI-групп)

`found in`. Когда `callInfo.isBotCall == true`, полезная нагрузка offer несёт дополнительные поля: `adType` (тип внешнего ad-reply), `callEntryPoint` (гейтится функциональным флагом **24935**), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Инфраструктура протокола Android

`found in`.

### 6.1 `VoipStanzaChildNode`

Подсистема звонков использует собственный тип узла вместо стандартного узла binary-стансы (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` конвертирует между двумя форматами узлов.

### 6.2 `ProtocolJniHelper`

JNI-мост для нативной работы с деревом протокола; используется нативным стеком звонков (`libwa.so`) для построения IQ-стансы на C++ перед передачей на уровень Java/Kotlin.

---

## 7. Инвентарь пространств имён Android — расхождения версий

`found in` (статическое извлечение литералов `xmlns` через `const-string`/`const-string/jumbo` по smali). Деревья узлов в §4–§5 остаются в области `2.26.20.8`; этот раздел отслеживает только поверхность литералов namespace на более поздних сборках.

### 7.1 Набор префиксных (`w:`/`urn:xmpp:`/`fb:`) namespace — стабильно 30 на `2.26.37.6` → `2.26.38.10` → `2.26.41.6`

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

Ни одно префиксное пространство имён не было добавлено или удалено в любой из трёх перепроверок (`2.26.37.6`→`2.26.38.10`: ничего не добавлено, ничего не удалено; `2.26.38.10`→`2.26.41.6`: ничего не добавлено, ничего не удалено).

### 7.2 Расхождение с базовой таблицей `2.26.20.8`

| | Пространства имён |
|---|---|
| Новые/ранее не перечисленные, присутствуют `2.26.37.6`→`2.26.41.6` | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| Перечислены на `2.26.20.8`, отсутствуют как литерал `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`, `w:web` |

Оговорки к обеим строкам (`found in` / явная осторожность источника, **не** повышено до факта):

- Записи "новые" могли существовать уже на `2.26.20.8` и просто не быть перечислены в таблице того снэпшота — зафиксировано как "замечено", не "доказанно добавлено".
- Отсутствие литерала согласуется с удалением, но не доказывает, что подсистема исчезла (namespace может строиться конкатенацией строк) — причина **unknown**, никогда не утверждается как удаление.
- Пространства имён без префикса (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) подтверждены как присутствующие литералы на каждой перепроверке; количество их совпадений доминируется неродственным повторным использованием тех же токенов в строках, поэтому фиксируется присутствие (а не кратность).

### 7.3 Вариант Business

`w:biz_utils` — только для Business, замечен в Business-сборке `2.26.37.6` (`WA-Business_2.26.39.3`, сборка, отличающаяся от потребительских сборок `2.26.38.10`/`2.26.41.6`). Отправляется ли он до сих пор точно на Business-сборках `2.26.38.10` или `2.26.41.6` — **unknown**: пакет `com.whatsapp.w4b` этих точных версий не был доступен локально для проверки. На `2.26.41.6` `w:biz_utils` подтверждён как отсутствующий (0 совпадений) в **потребительском** smali, как и ожидается для namespace, предназначенного только для Business — это не говорит ничего о самой Business-сборке.

### 7.4 Примечания по методу (`found in`)

Извлечение: `grep`/`const-string` скан по всем директориям `smali*` для сборки (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — на одну директорию dex больше, чем `2.26.38.10`, полностью пройдено). Проходы с узким классом символов (`[A-Za-z0-9:_]`) и расширенным классом (`[A-Za-z0-9:._-]`) оба дали один и тот же набор из 30 префиксных namespace на каждой сборке — ни один литерал не был упущен из-за выбора класса символов. Пространства имён, строящиеся динамической конкатенацией строк, вне области для извлечения литералов (**unknown** по построению, не утверждается как отсутствующие).

---

## 8. Связь между платформами (Web vs. Android)

Эта тема в этом репозитории — Web-сторонняя половина документированной пары Web/Android: доказательство Android `xmpp-namespaces-android` явно заявляет, что оно — "Android/APK-сторонний аналог" этого Web-стороннего каталога — один и тот же концептуальный проводной протокол (binary-XMPP-стансы через туннель Noise), захваченный из двух разных кодовых баз клиента двумя разными конвейерами. Точки прямого пересечения:

| Поверхность | Web (§3.4) | Android (§5) |
|---|---|---|
| Корень сигналинга звонков | server-push узел `call`, дизъюнкция `__variants` на 24 варианта | станса `<call>`, 10 документированных дочерних тегов |
| Общие шаги сигналинга | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, метаданные группового звонка | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/групповые звонки |
| Сопряжение компаньона | IQ-операция `CompanionHello`, `xmlns="md"` (§2.3) | флоу регистрации QR→`<iq xmlns="md">` (§4.9) |

Обе схемы **выведены независимо, не перекрёстно проверены друг против друга** — этот отчёт не утверждает их побайтовую идентичность, только что они документируют одну и ту же подсистему с двух углов. За пределами `call` и `md` степень пересечения 1:1 между корпусом операций Web (§2) и каталогом namespace Android (§4) — **unknown**: в доказательствах brain не существует систематического сопоставления между двумя корпусами.

---

## 9. Практический вывод (собственный вывод источника, не утверждение)

**Этот раздел — собственная оценка источника brain, перенесённая как есть — не выведена независимо в этом отчёте.** `baron-baileys-v2` (проект реализации клиента, приостановлен с 2026-11-01 по соглашению репозитория) реализует вручную кодирование/декодирование бинарных узлов в стиле XMPP и полагался на разовые дампы захвата для точечных сверок формы стансы. Собственный взгляд источника brain таков, что `index.json`/`index.d.ts` `wa-spec` (происхождение §2–§3) материально лучше подходит для этой нужды — систематический, версионированный, типизированный по атрибутам, включая разрешённые наборы enum, обновляемый ежедневно — при этом отмечая, что это **не может** заменить живой захват: кардинальность/опциональность выводятся из потока управления парсера, а не из распределения значений по образцу реального трафика. Это конкретно набор стансы WhatsApp Web; пересечение с проводной лексикой Android (§8) *ожидаемо*, но не проверено независимо, поскольку обе платформы говорят с одним и тем же multi-device бэкендом на одном и том же binary-XMPP-протоколе, туннелированном через Noise.

---

## 10. Неразрешённые пространства имён Android

`found in` как строковые константы `xmlns`, присутствующие в исходниках `2.26.20.8`, но не полностью проанализированные источником. "Вероятное назначение" — собственная разметка источника (**inferred**); формы запроса/ответа — **unknown**.

| Namespace | Вероятное назначение (не подтверждено, inferred) |
|---|---|
| `w:auth:backup:token` | Обмен токенами резервного копирования auth |
| `w:auth:key` | Операции с auth-ключами |
| `w:b` | Внутреннее |
| `w:comms` | Коммуникации |
| `w:comms:chat` | Переключатель блокировки чата (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Бизнес-функции |
| `w:biz:catalog` | Каталог бизнеса |
| `w:biz:merchant_info` | Информация о продавце |
| `w:qr` | Операции с QR-кодом (отдельно от MEX `qrCodeScan`) |
| `urn:xmpp:whatsapp:account` | Операции с аккаунтом |
| `urn:xmpp:whatsapp:push` | Токены push-уведомлений |
| `urn:xmpp:ping` | XMPP keepalive-пинг |

Все 12 до сих пор присутствуют как литералы на `2.26.41.6` (§7.1); ни один не был разрешён далее со снэпшота `2.26.20.8`.

---

## 11. Неизвестное

Уровни доказательства по собственному контракту `found`/`tested`/`inferred`/`unknown` каждой темы brain (`IMPORTANT.md`). Ничто в этом отчёте не является `tested on` — обе исходные темы только статические.

**Found (прочитано напрямую из источника, самый сильный уровень здесь):**
- Web: весь структурный корпус §2–§3 — 194 IQ-операции, 15 server-push корневых тегов, все транскрибированные деревья узлов, атрибуты, списки значений enum, имена вариантов.
- Android: все деревья узлов namespace §4–§6, теги/поля стансы звонка, имена классов инфраструктуры протокола, ID функциональных флагов (**3843**, **24935**), и инвентарь литералов namespace §7 по 4 сборкам.

**Inferred (собственное прочтение brain или этого отчёта, не буквальное утверждение источника):**
- Назначение "для переподключений" у `enc_rekey` (§5.4) — механизм найден, назначение — собственная интерпретация Android-источника.
- Колонка "вероятное назначение" §10 для неразрешённых namespace — собственная разметка источника, не выведенная из разобранного дерева узлов.
- Утверждение о пересечении платформ §8 и весь раздел практического вывода §9 — явно собственная оценка brain, а не утверждение источника `wa-spec`/Android.
- Записи "новые, или ранее не перечисленные" namespace в §7.2 — могли существовать и просто не быть перечислены ранее; зафиксировано как "замечено", не "доказанно новое".

**Unknown (отсутствие доказательства, не предполагается ни ложным, ни истинным):**
- Полное дерево ответа `Success` для `GetGroupInfo` (§2.4) — присутствует в исходном `index.json`, не транскрибировано в файле brain.
- Разметка полей бинарного protobuf для `<wam>` (§4.4), `CallMessage` (§5.3) и `SyncActionMessage` (§4.9) — существование полезной нагрузки найдено, внутренние номера полей отсутствуют в доказательствах brain.
- Обслуживаемое (в отличие от определённого) значение функциональных флагов **3843** и **24935** — контролируется сервером, статически не наблюдаемо.
- Паритет namespace/дерева узлов WhatsApp Business на точных сборках `2.26.38.10` и `2.26.41.6` — ни один APK Business этих точных версий не был доступен для проходов извлечения brain (§7.3).
- Удалены ли на самом деле namespace с отсутствующим литералом (`w:biz:merchant_info`, `w:web`), или строятся динамически (конкатенацией строк) — причина отсутствия явно `unknown` на каждой перепроверке (§7.2).
- Систематическое сопоставление 1:1 между корпусом Web Smax RPC (§2) и каталогом namespace Android (§4) за пределами `call`/`md` — в доказательствах brain не существует сопоставления (§8).
- Являются ли наборы значений enum WhatsApp Web `wa-xml` (§2–§3) полными каталогами или нижней границей — источник явно заявляет, что фиксируются только значения из наблюдаемого сравнения, так что разрешённый список `enumValues` — это нижняя граница, а не гарантированно полный набор.
