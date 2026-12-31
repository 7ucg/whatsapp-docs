<!-- src-sha1: 28ce99ebdfd4c7dcb54bf597f6162eb118944777 -->
# WhatsApp Платежи — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Область:** типы платёжных сообщений в чате (`sendPaymentMessage`, `requestPaymentMessage`, `declinePaymentRequestMessage`, `cancelPaymentRequestMessage`, разделённые платежи (split payments), приглашение/напоминание о платеже) и их proto-поля, мультирейловая архитектура клиента (India UPI, Brazil Pix, Mexico, Indonesia, универсальный рейл "UPR"), привязка VPA/банковского счёта и процесс онбординга UPI, встроенный слой учётных данных/PIN/привязки устройства NPCI "Common Library" (CL), синхронизация статуса транзакций, уровни шифрования (E2E чата vs NPCI credential blob), платёжные операции GraphQL/MEX (doc_id), правила автосчитывания OTP от NPCI, feature flags, обработка кодов отказа/ошибок

---

## 1. Что это (обзор)

WhatsApp Android использует единый общий протокол платежей в чате (proto-типы сообщений, переносимые внутри обычного E2E `Message`) плюс несколько специфичных для страны платёжных *рейлов* (rails), каждый со своим UI онбординга, операциями GraphQL и (для Индии) встроенной сторонней библиотекой учётных данных. Все находки — результат статического анализа декомпилированного APK; ничего не перехватывалось на канале передачи. Уровни достоверности: **found** = прочитано непосредственно в коде/ассетах, **inferred** = выведено из кода, **unknown** = не установлено. Обфусцированные имена меняются от сборки к сборке и были разрешены в 2.26.41.6 на основе стабильных строк (константы `FIELD_NUMBER`, имена AIDL-интерфейсов, каталоги GraphQL-операций, имена файлов ассетов). **(2.27.2.2)** Каждый обфусцированный id в теле ниже — это id из 2.26.41.6, если не указано иное; заново разрешённые id 2.27.2.2 приведены в разделе 1.1. Факты на уровне протокола (номера полей, doc_id, id флагов, типы уведомлений, строковые ключи) перепроверены по 2.27.2.2 и помечены там, где изменились.

| Слой | Имя/путь в 2.26.41.6 | Роль |
|-------|------------------------|------|
| Протокол сообщений чата | `DSJ` SendPaymentMessage, `C30605DSz` RequestPaymentMessage, `C30502DPa` DeclinePaymentRequestMessage, `DPZ` CancelPaymentRequestMessage, `DT0`/`C30535DQh` split payment, `C30586DSg` PaymentInviteMessage, `C43112IrN` PaymentReminderMessage, `DTS` PaymentInfo | поля в разделе 2 |
| Пакеты рейлов | `com.whatsapp.payments.{common,indiaupi,brazilpay,mexico,indonesia,globalorder,upr,dcp,remittances,split,paymentkey,productinfra,integrity,phoenix}` | один пакет на рынок/рейл, раздел 3 |
| Библиотека учётных данных India UPI | `org.npci.upi.security.{services,pinactivitycomponent}` (`CLRemoteService`, `CLRemoteServiceImpl`, `BinderC48420LDc`, `GetCredential`) | встроенная NPCI "Common Library" (CL), раздел 6 |
| Автосчитывание OTP | `assets/npci/npci_otp_rules.json`, потребитель `org.npci.upi.security.pinactivitycomponent.C0315u` | раздел 10 |
| Каталог GraphQL/MEX | `assets/whatsapp-android-www_client_persist_ids.json` (схема `whatsapp`), `whatsapp-android-mex_client_persist_ids.json` (схема `whatsapp_mex`) | doc_id, раздел 9 |
| Обработчик server push | `C24410wL` ("PaymentsMessageHandler", лог-тег `PaymentsMessageHandler`) | `<notification type="pay\|upi\|fbpay\|transaction\|account-recovery\|alert\|...">`, раздел 8 |
| Объект транзакции | `F7F` (локальная строка транзакции), `DTS` (PaymentInfo для канала/history-sync), строится функцией `EKY.A00` | раздел 8 |

Рейлы, определённые по именам пакетов/классов (found): **India UPI** (`indiaupi`), **Brazil Pix** (`brazilpay`), **Mexico** (`mexico`), **Indonesia** (`indonesia`), а также рейл-агностический пакет "**UPR**" (`upr` — онбординг, управление аккаунтом, bubble UI) и устаревшее упоминание Meta Pay/Novi, всё ещё присутствующее в коде enum/уведомлений (`FBPAY`, `NOVI`), хотя эти сервисы давно не действуют — приводится здесь только потому, что литеральные строки всё ещё существуют в 2.26.41.6. Ниже доказательства по каждому разделу помечены как **India/UPI-specific** или **общее**; не следует считать, что находки по UPI применимы к Pix/Mexico/Indonesia.

### 1.1 Карта id 2.26.41.6 → 2.27.2.2 (2.27.2.2, found)

Все id изменились. id 2.27.2.2 получены из извлечения proto (`Tools/proto-extractor/research/2.27.2.2`, сопоставление по сигнатуре полей, не зависящее от имён) и `rg` по smali-дереву 2.27.2.2; имена — читаемые имена proto, а id привязаны к конкретной сборке.

| Сущность | 2.26.41.6 | 2.27.2.2 |
|---|---|---|
| SendPaymentMessage | `DSJ` | `C0192D8g` |
| RequestPaymentMessage | `C30605DSz` | `D9T` |
| DeclinePaymentRequestMessage | `C30502DPa` | `C0033D2a` |
| CancelPaymentRequestMessage | `DPZ` | `D2Z` |
| PaymentInviteMessage | `C30586DSg` | `C0189D8d` |
| PaymentReminderMessage | `C43112IrN` | `IBb` |
| SplitPaymentMessage / SplitPaymentUpdateMessage / SplitPaymentParticipant | `DT0` / `C30535DQh` / `C30558DRe` | `D9U` / `D5E` / `D75` |
| PaymentInfo | `DTS` | `DA9` |
| Money / MessageKey / PaymentBackground / MediaData | `C30561DRh` / `BD5` / `DTJ` / `C30588DSi` | `D77` / `D8D` / `C0232D9u` / `C0194D8i` |
| Message / WebMessageInfo / ContextInfo | `C30628DTw` / `C30626DTu` / `C30617DTl` | `C0260DAz` / `DAr` / `C0242DAe` |
| PaymentsMessageHandler | `C24410wL` | `X.15C` (`smali/X/15C.smali`, лог-строки `onPaymentTransactionStatusUpdate`, `onPaymentConsumerStatusUpdate`) |
| Аксессор prefs платежей (`com.whatsapp_payment_preferences`) | н/д | `X.15R.A03()` (research archive g18) |
| Менеджер карты ошибок | unknown | `X.IFM` + callback `X.Jfi` (раздел 12.3) |
| Потребитель NPCI CL (OTP) | `C0315u` | `o000O0O0` (раздел 10) |
| AIDL-binder CL, зеркало cl18 | `BinderC48420LDc` | `X.UbX` (раздел 6.4) |
| `PaymentsMexGraphQlClient$ApiEventCallBuilder` | то же имя | то же имя (класс по-прежнему присутствует, `com.whatsapp.payments.indiaupi.common.graphql`) |

`F7F` (локальная строка транзакции), `EKY.A00` (построитель PaymentInfo), `D8X.A00`/`C13G`, id enum USync в разделе 8.2 и общие вызывающие `C42325Iq9`/`C42327IqB`/`RunnableC42211IoJ` в разделе 9.2 в 2.27.2.2 **не** разрешались заново; они остаются id из 2.26.41.6.

---

## 2. Типы платёжных сообщений и proto-поля

### 2.1 Расположение в `Message` (found)

Все типы платёжных сообщений являются прямыми полями верхнеуровневого proto `Message` (`C30628DTw`, тот же класс, что документирован в `WA_MESSAGE_SECRETS.md`). Большинство платёжных под-сообщений **не** предоставляют публичных констант `FIELD_NUMBER` на самом `Message`; номера ниже были восстановлены декодированием упакованной строки message-info `GeneratedMessageLite` этого класса (воспроизводимая кодировка по 2-3 символа на поле: символ номера поля, символ-маркер типа, символ индекса has-bit; индекс has-bit увеличивается ровно на единицу на каждую запись по всему сообщению из ~150 полей, что служит строгой внутренней проверкой согласованности декодирования).

| Поле (Message) | Номер | Тип |
|---|---|---|
| `sendPaymentMessage` | **16** | `SendPaymentMessage` (`DSJ`) |
| `requestPaymentMessage` | **22** | `RequestPaymentMessage` (`C30605DSz`) |
| `declinePaymentRequestMessage` | **23** | `DeclinePaymentRequestMessage` (`C30502DPa`) |
| `cancelPaymentRequestMessage` | **24** | `CancelPaymentRequestMessage` (`DPZ`) |
| `paymentInviteMessage` | **44** | `PaymentInviteMessage` (`C30586DSg`) |
| `splitPaymentMessage` | **125** (2.27.2.2; тот же номер в извлечении 2.26.41.6) | `SplitPaymentMessage` (`DT0`; 2.27.2.2 `D9U`) |
| `splitPaymentUpdateMessage` | **128** (2.27.2.2; то же в 2.26.41.6) | `SplitPaymentUpdateMessage` (`C30535DQh`; 2.27.2.2 `D5E`) |
| `paymentReminderMessage` | **124** (2.27.2.2; то же в 2.26.41.6) | `PaymentReminderMessage` (`C43112IrN`; 2.27.2.2 `IBb`) |

Номера 16/22/23/24/44 повторно подтверждены в извлечении proto 2.27.2.2 (found). Классификатор уровня stanza `<message type="pay">` (общий с другими дополнительными типами) документирован в разделе `WA_MESSAGE_SECRETS.md`, посвящённом выбору типа (`AbstractC30999De0.A02`); здесь повторно не выводится.

### 2.2 SendPaymentMessage (`DSJ`, found)

| Поле | Номер | Тип | Назначение |
|---|---|---|---|
| `noteMessage` | **2** | `Message` (`C30628DTw`) | «заметка» (note), прикреплённая к платежу, сама является полноценным `Message` (обычно содержит только `extendedTextMessage` или стикер) |
| `requestMessageKey` | **3** | `MessageKey` (`BD5`) | присутствует, когда эта отправка является ответом на предыдущий `requestPaymentMessage` |
| `background` | **4** | `PaymentBackground` (`DTJ`) | раздел 2.7 |
| `transactionData` | **5** | string | непрозрачное значение; значение по умолчанию в декомпилированном исходнике — общая константа пустой строки, а не настоящий дефолт |
| `gift` | **6** | `Gift` (2.27.2.2 `C0195D8j`) | **(добавлено после 2.26.41.6; впервые замечено в извлечении 2.26.48.10, присутствует в 2.27.2.2, found)** подполя `version` **1** uint32, `look` **2** string, `design` **3** uint32, `seed` **4** int64, `occasion` **5** enum (`DdP`, метки стёрты). Связано с UI подарков India UPI `com.whatsapp.payments.indiaupi.gifting.*` (`IndiaUpiGiftActivity`, `GiftRevealActivity`, `GiftBubbleArtView`; только consumer по данным research archive, found); связь поля с UI — `inferred` по именам |

Номер поля 1 не используется/зарезервирован (для него нет константы `FIELD_NUMBER`).

### 2.3 RequestPaymentMessage (`C30605DSz`, found)

| Поле | Номер | Тип | Назначение |
|---|---|---|---|
| `currencyCodeIso4217` | **1** | string | код ISO 4217 |
| `amount1000` | **2** | uint64 (исправлено: ранее было записано int64; извлечение показывает `uint64` в 2.26.41.6 и 2.27.2.2) | сумма × 1000 (fixed-point, без десятичных знаков в значении на проводе) |
| `requestFrom` | **3** | string | идентификатор запрашивающего (строка JID, наблюдаемая в местах вызова) |
| `noteMessage` | **4** | `Message` | та же схема, что в 2.2 |
| `expiryTimestamp` | **5** | int64 | unix-секунды |
| `amount` | **6** | `Money` (`C30561DRh`) | структурированная сумма, раздел 2.7 |
| `background` | **7** | `PaymentBackground` (`DTJ`) | раздел 2.7 |

### 2.4 DeclinePaymentRequestMessage / CancelPaymentRequestMessage (found)

Оба сообщения минимальны — единственное поле, ссылающееся на исходный запрос:

| Класс | Поле | Номер | Тип |
|---|---|---|---|
| `DeclinePaymentRequestMessage` (`C30502DPa`) | `key` | **1** | `MessageKey` (`BD5`) |
| `CancelPaymentRequestMessage` (`DPZ`) | `key` | **1** | `MessageKey` (`BD5`) |

**Ни одно из сообщений не содержит поля причины/кода ошибки.** Decline и cancel на уровне протокола — это no-op, не несущие ничего, кроме «этот запрос (идентифицированный `key`) отклонён/отменён» — любой текст причины, показанный в UI, является исключительно локальным и не входит в передаваемую полезную нагрузку (found: у обоих классов не существует второго поля; см. раздел 12).

### 2.5 Split payments (found)

`SplitPaymentMessage` (`DT0`):

| Поле | Номер | Тип |
|---|---|---|
| `splitId` | **1** | string |
| `totalAmount` | **2** | `Money` |
| `description` | **3** | string |
| `requesterJid` | **4** | string |
| `participants` | **5** | repeated `SplitPaymentParticipant` (`C30558DRe`) |
| `createdAtMs` | **6** | int64 |
| `contextInfo` | **17** | `MessageContextInfo`-like (`C30617DTl`; в 2.27.2.2 поле 17 — это `C0242DAe`, первые поля которого `stanzaId` 1 / `participant` 2 совпадают с `ContextInfo`, поэтому «MessageContextInfo-like» лучше читать как `ContextInfo`) |

`SplitPaymentParticipant` (`C30558DRe`; 2.27.2.2 `D75`): `jid` (**1**, string), `amount` (**2**, `Money`), `status` (**3**, enum `Dc9`, метки стёрты) (found в извлечении 2.27.2.2).

`SplitPaymentUpdateMessage` (`C30535DQh`): `splitId` (**1**, string), `participantJid` (**2**, string) — пинг статуса по конкретному участнику, без собственной полезной нагрузки суммы/статуса.

### 2.6 PaymentInviteMessage / PaymentReminderMessage (found)

`PaymentInviteMessage` (`C30586DSg`): `serviceType` (**1**, int/enum — связан с кодами сервисов `UPI`/`PIX`/`NOVI`/`FBPAY`, встречающимися в разделе 8), `expiryTimestamp` (**2**, int64), `incentiveEligible` (**3**, bool), `referralId` (**4**, string), `inviteType` (**5**, int/enum).

`PaymentReminderMessage` (`C43112IrN`):

| Поле | Номер | Тип |
|---|---|---|
| `reminderId` | **1** | string |
| `instanceId` | **2** | string |
| `description` | **3** | string |
| `frequency` | **4** | int/enum |
| `status` | **5** | int/enum |
| `payeeVpa` | **6** | string |
| `payeeJid` | **7** | string |
| `payerJid` | **8** | string |
| `amount` | **9** | `Money` |

`payeeVpa` (поле 6) — это **буквальное поле VPA в протоколе передачи** — прямое подтверждение на уровне proto того, что виртуальные платёжные адреса (VPA) UPI передаются внутри сообщений чата, а не только через побочные каналы GraphQL.

### 2.7 Supporting types (found)

| Тип | Класс | Поля |
|---|---|---|
| `Money` | `C30561DRh` | `value` (**1**, int64), `offset` (**2**, uint32 — смещение десятичной точки; исправлено с int32, извлечение показывает `uint32` в обеих версиях), `currencyCode` (**3**, string) |
| `MessageKey` | `BD5` | `remoteJid` (**1**, string), `fromMe` (**2**, bool), `id` (**3**, string), `participant` (**4**, string) |
| `PaymentBackground` | `DTJ` | `id` (**1**, string), `fileLength` (**2**, uint64), `width` (**3**, uint32), `height` (**4**, uint32), `mimetype` (**5**, string), `placeholderArgb` (**6**, fixed32), `textArgb` (**7**, fixed32), `subtextArgb` (**8**, fixed32) (типы исправлены по извлечению в 2.26.41.6/2.27.2.2; ранее в отчёте было int64/int32), `mediaData` (**9**, `MediaData` `C30588DSi`), `type` (**10**, enum) |

### 2.8 PaymentInfo — объект статуса транзакции (found)

`DTS` ("PaymentInfo") **не** является типом сообщения чата; он прикрепляется к `WebMessageInfo` (`C30626DTu`, носитель history-sync/companion, документированный в `WA_MESSAGE_SECRETS.md`) как `paymentInfo_` и `quotedPaymentInfo_`. Он представляет текущий известный статус платёжной транзакции и строится из локальной строки транзакции функцией `EKY.A00`:

| Поле | Номер | Тип | Примечание |
|---|---|---|---|
| `currencyDeprecated` | **1** | enum | устаревшее |
| `amount1000` | **2** | uint64 | (тип исправлен с int64) |
| `receiverJid` | **3** | string | |
| `status` | **4** | enum | грубый статус |
| `transactionTimestamp` | **5** | uint64 | (тип исправлен с int64) |
| `requestMessageKey` | **6** | `MessageKey` | |
| `expiryTimestamp` | **7** | uint64 | (тип исправлен с int64) |
| `futureproofed` | **8** | bool | устанавливается, когда локальный объект транзакции отправителя не содержит определяемой валюты/суммы (лазейка для эволюции схемы) |
| `currency` | **9** | string | |
| `txnStatus` | **10** | enum | более детальный статус (на уровне NPCI), отдельный enum от `status` |
| `useNoviFiatFormat` | **11** | bool | устаревший флаг формата отображения Meta Pay/Novi |
| `primaryAmount` | **12** | `Money` | |
| `exchangeAmount` | **13** | `Money` | отображение при конвертации валют |

**Имена** констант enum `status`/`txnStatus` стёрты обфускатором на уровне javalite-байткода (остаются только ординалы и классы `EnumVerifier`); их соответствие ординал→метка — `unknown` в рамках этого прохода. `EKY.A00` читает валюту/сумму локального объекта транзакции и, если они отсутствуют, устанавливает `futureproofed=true` вместо того, чтобы угадывать — найдено в коде (guard `f7fA00.A03 == 5 || !f7fA00.A0N()`).

---

## 3. Мультирейловая архитектура клиента ("payment-common-library")

Код платежей организован как один общий пакет UI/инфраструктуры плюс один пакет на каждый рыночный рейл (found, по структуре пакетов под `com.whatsapp.payments`):

| Пакет | Рейл | Содержимое (found) |
|---|---|---|
| `common` | общий | `p144ui` (универсальные нижние панели платежей, настройки, история транзакций, выбор метода), `pin` (UI ввода PIN, общий для всех рейлов), `paymentkeys`, `compliance`, `care` (CSAT), `qpl` (маркеры логирования качества/производительности) |
| `indiaupi` | India UPI | онбординг, привязка банка/VPA, мандаты, оплата счетов, UPI Lite, QR, восстановление аккаунта — раздел 4 |
| `brazilpay` | Brazil Pix | управление ключами Pix, регистрация биометрии/passkey, CPF |
| `mexico`, `indonesia` | локальные рейлы | присутствуют как пакеты; не исследовались далее факта существования в этом проходе (`unknown` детали) |
| `upr` | рейл-агностический | `nux` (онбординг), `accountmanagement`, `bubble` (панель опций платежа в чате), `shared` (выбор учреждения/типа счёта) — соответствует операциям GraphQL `GenUprPaymentConfig`/`GenUprPaymentConfigForViewer` (раздел 9); расшифровка "UPR" не встречена ни в одной найденной строке (`inferred`: "Universal/Unified Payment Rail") |
| `mpwwallet`, `alerts` | смешанное | **(2.27.2.2, found)** присутствуют как пакеты под `com.whatsapp.payments`: `mpwwallet` = `MpwWalletActivity`/`MpwWalletSectionView` (впервые задокументировано research archive в 2.26.45.10, связано с операциями `WaWallet*`), `alerts` = `AlertCardListActivity`/`AlertCardListFragment`; отсутствуют в списке пакетов 2.26.41.6 выше |
| `globalorder`, `remittances`, `split`, `paymentkey`, `productinfra`, `integrity`, `dcp`, `phoenix` | смешанное | присутствуют как пакеты (все по-прежнему присутствуют в consumer 2.27.2.2); `integrity` содержит нижнюю панель «friction» для платежей (UI риска/step-up), для `dcp` и `phoenix` в этом проходе не было разрешено ни одного файла на двух верхних уровнях каталога (`unknown`) |

Межрейловый транспорт GraphQL оборачивается `PaymentsMexGraphQlClient$ApiEventCallBuilder` (`com.whatsapp.payments.indiaupi.common.graphql`, несмотря на имя пакета это общая обёртка MEX-вызовов, found) — она оборачивает каждый платёжный MEX-вызов callback'ами логирования QPL/событий start/success/failure (`FDA.BYz`) перед делегированием нижележащему транспорту `InterfaceC17070jD`. Это ближайший аналог «payment common library» на уровне **клиента** в этой сборке: один обфусцированный класс-обёртку вызовов, повторно используемый GraphQL-менеджерами India UPI (`IndiaUpiChangeMpinGraphqlManager`, `IndiaUpiCheckBalanceGraphqlManager`, `IndiaUpiEnrollIncentiveGraphqlManager` и т.д. — found, тот же пакет). **(2.27.2.2)** `PaymentsMexGraphQlClient$ApiEventCallBuilder`, `IndiaUpiChangeMpinGraphqlManager` и `IndiaUpiEnrollIncentiveGraphqlManager` по-прежнему существуют в `indiaupi.common.graphql`; класс с именем `IndiaUpiCheckBalanceGraphqlManager` **не** найден (строка `CheckUpiBalance` теперь находится в обфусцированном `X.K3A`; `IndiaUpiCheckBalanceActivity` существует в `indiaupi.ui`). В том же пакете также находятся `IndiaUpiGetAccountsGraphqlManager`, `IndiaUpiGetBankListGraphqlManager`, `IndiaUpiGetPaymentLinkMetadataGraphqlManager`, `IndiaUpiCheckDeviceRegistrationGraphqlManager`, `IndiaUpiGraphqlQueryExecutor`, `IndiaUpiGraphqlRequestRunner` (found).

Отдельно для Индии поставляется встроенная **сторонняя** библиотека в принадлежащем NPCI пакете `org.npci.upi.security.*` (не `com.whatsapp.*`) — это и есть «CL» («Common Library»), на которую ссылаются собственные ассеты NPCI формата `.properties` (`version.properties`, `validation.properties`, `cl-*.properties`); она рассматривается в разделе 6. **(2.27.2.2)** Business `com.whatsapp.w4b` поставляет собственный код `payments.indiaupi.smb.*` / `brazilpay.smb.*` (research archive, found) и из ассетов CL — только `version_cl_1.5.properties`; ссылок на `org/npci` в smali Business не найдено (повторная проверка research archive, found). Все находки по CL ниже относятся только к consumer. Собственный словарь ассетов NPCI (`salt`, `payInfo`, `controls`, `configuration`, `trust`, `keyXmlPayload`, `keyCode`) точно совпадает со строками ключей bundle, найденными в реализациях `CLRemoteService.Acc`/`Acf` этой сборки (раздел 6) — прямое подтверждение, в этой сборке, более раннего анализа, основанного только на ассетах. Буквальная расшифровка «Common Library» до сих пор не встречена ни в одной строке (`inferred`, теперь подтверждено самими именами классов `CLRemoteService`/`CLResultReceiver`/`CLRemoteServiceImpl`, что является новым доказательством в этом проходе).

---

## 4. Привязка VPA/банковского счёта и онбординг UPI (India-specific)

Имена Activity, восстановленные из `com.whatsapp.payments.indiaupi.*` (found, только факт существования классов и их имена — точный порядок навигации между ними — `inferred` по именам, НЕ прослежен через графы intent в этом проходе):

| Шаг | Activity/Fragment |
|---|---|
| Вход / value props | `IndiaUpiPaymentsValuePropsActivity`, `IndiaUpiPaymentsValuePropsBottomSheetActivity`, `IndiaUpiPaymentsTosActivity` |
| Проверка SIM | `IndiaUpiSimPickerDialogFragment`, `IndiaUpiSimVerificationActivity` |
| Выбор банка | `IndiaUpiBankPickerActivity` (пакет `onboarding`), `IndiaUpiBankAccountPickerActivity` |
| Проверка личности/карты | `IndiaUpiDebitCardVerificationActivity`, `IndiaUpiAadhaarCardVerificationActivity`, `IndiaUpiDobPickerActivity` |
| Привязка устройства | `IndiaUpiDeviceBindStepActivity` (криптография этого шага описана в разделе 6) |
| Настройка PIN | `IndiaUpiPinPrimerDialogFragment` / `...FullSheetActivity`, `IndiaUpiPinHandlerActivity`, `IndiaUpiPinSetUpCompletedActivity`, `IndiaUpiChangePinActivity`, `IndiaUpiForgotPinDialogFragment` (**2.27.2.2: только это имя класса не найдено в smali-дереве; все остальные имена в этой таблице найдены**) |
| Завершение | `IndiaUpiBankAccountAddedLandingActivity`, `IndiaUpiPaymentsAccountSetupActivity` |
| Маппер номер→VPA | `IndiaUpiMapperValuePropsActivity` → `IndiaUpiMapperLinkActivity` → `IndiaUpiMapperPendingActivity` → `IndiaUpiMapperConfirmationActivity`; `IndiaUpiCreateCustomNumberActivity` для нестандартного номера телефона |
| Разрешение контакта по VPA | `IndiaUpiVpaContactInfoActivity`, `IndiaUpiSendPaymentToVpaFragment` |

«Mapper» здесь — собственный термин NPCI для службы каталога телефон↔VPA; четыре Activity `mapper.register.*` реализуют именно этот под-процесс регистрации (found: путь пакета `indiaupi.p148ui.mapper.register`).

GraphQL-операции, релевантные для привязки, с переменными, проверенными по месту вызова (found в 2.26.41.6; doc_id перепроверены по ассету 2.27.2.2, из `com.whatsapp.payments.indiaupi.common.graphql.*` и связанных классов `X/*`; полный каталог см. в разделе 9):

| Операция | doc_id | Переменные (found) |
|---|---|---|
| `GetUpiBankList` | `27764018976534565` | `account_type`, `provider_type`, `request` |
| `GetUpiAccounts` | `25691302307224710` | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `GetUpiToken` | `37628063080114238` (**изменено с 2.26.41.6, перечитано в 2.27.2.2**: изменён в 2.26.47.6, был `25639185495767704`) | `challenge`, `device_id`, `token_type`, `provider_type` |
| `GenCreatePaymentKey` | `24662763616751127` | `add_bank`, `account_holder_name`, `display_name`, `payment_method_type`, `payment_account`, … (шумный суперсет, вызывающий код общий для нескольких операций — см. оговорку в разделе 9) |
| `SetUpiChangeMpin` | `27149786891388216` | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |

---

## 5. Настройка платежей / онбординг (general, межрейловый)

Пакет `upr` реализует рейл-агностическую оболочку онбординга: `UprOnboardingActivity` → `UprOnboardingFragment` → `UprAccountTypePickerBottomSheet` → `AddPaymentMethodFragment` / `UprInstitutionPickerBottomSheet` (found, только имена классов; порядок флоу — `inferred`). Управление аккаунтом после настройки проходит через `UprAccountManagementActivity`/`UprAccountManagementListFragment`, а триггер платежа в чате появляется через `UprPaymentOptionsBottomSheet`/`UprPaymentAccountDetailBottomSheet` (пакет "bubble" — всплывающая панель опций платежа, открываемая из чата).

Серверная конфигурация для этой оболочки запрашивается через `GenUprPaymentConfig` (doc_id `26905963415743456`) и `GenUprPaymentConfigForViewer` (doc_id `37307071662269517`) — found в каталоге doc_id, не проверено независимо по месту вызова в этом проходе (`unknown` переменные). **(2.27.2.2)** оба doc_id не изменились (found в www-ассете 2.27.2.2).

---

## 6. NPCI "Common Library" (CL): учётные данные, PIN и привязка устройства (India/UPI-specific)

### 6.1 Архитектура (found)

Ввод PIN и обработка банковских учётных данных для India UPI делегируются встроенному AIDL-сервису Android, принадлежащему NPCI, полностью отдельному от собственного кода WhatsApp `com.whatsapp.*`:

```
org.npci.upi.security.services.CLRemoteService      <- AIDL interface
org.npci.upi.security.services.CLResultReceiver     <- AIDL callback interface
org.npci.upi.security.pinactivitycomponent.CLRemoteServiceImpl  <- Android Service, binds the AIDL
org.npci.upi.security.pinactivitycomponent.BinderC48420LDc      <- Binder implementation of CLRemoteService
org.npci.upi.security.pinactivitycomponent.GetCredential        <- PIN-entry Activity launched by the binder
org.npci.upi.security.pinactivitycomponent.Keypad               <- on-screen keypad widget
```

Методы `CLRemoteService` (found, сигнатуры интерфейса): `AQR(otpResultJson)`, `AZO(mode, nonce)` (challenge-response привязки устройства, раздел 6.2), `Acc(...)`/`Acf(...)` (запускают Activity ввода PIN с bundle учётных данных), `BBj(...)` (чтение баланса), `BVz/CRh/CRi(...)` (проверка device-cert/состояния), `BW1()` (проверка целостности устройства).

### 6.2 Привязка устройства и обмен учётными данными (found)

`BinderC48420LDc.AZO(mode, nonce)`:
- режим "initial": строит `deviceId|randomHex|nonce`, RSA-шифрует его встроенным сертификатом NPCI (`MYU.A00`), кодирует в base64, возвращает `"2.3-v1.8|" + ciphertext`. Префикс `2.3-v1.8` — это жёстко закодированная метка версии протокола CL (found, литерал).
- последующий режим: выводит AES-ключ из сохранённой записи учётных данных, шифрует ту же тройку `deviceId|randomHex|nonce` AES/GCM со свежим случайным IV, возвращает `ciphertext|iv` под тем же префиксом версии.

`BinderC48420LDc.Acc`/`Acf` строят `Bundle` с ключами `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` и запускают с ним Activity `GetCredential` (found, литеральные строковые ключи) — это именно тот словарь, который более ранний анализ, основанный только на ассетах `version.properties`/`validation.properties`, предполагал (`inferred`) для схемы "CL" (`salt`, `payInfo`); код этой сборки подтверждает, что это настоящие ключи runtime-bundle, а не просто плейсхолдеры файлов ассетов.

`C51962N8y` (вспомогательный crypto-класс, используемый во всём binder):
- `A00`: генерирует **пару ключей RSA-2048 внутри Android KeyStore**, `CN=NPCI_CERT`, SHA-512/PSS, требует защищённого аппаратного обеспечения (`isInsideSecureHardware()`, иначе бросает исключение) и (в зависимости от SDK) аутентификации пользователя в коротком окне действия — это ключ привязки устройства.
- `A03`/`A04`: AES/GCM-NoPadding, 128-битный тег, явно переданный вызывающим кодом ключ и IV — шифрование/дешифрование на уровне сессии.
- `A02`: дайджест SHA-256 (хеширование challenge).
- `A01`: расшифровывает строку в формате `ciphertext|iv`, используя сохранённый AES-ключ — согласовано с форматом вывода `AZO` выше.

`BinderC48420LDc.BW1()` выполняет проверку на root/вмешательство (теги сборки, типичные пути бинарника `su`, зонд `which su`) **и** проверяет, что только что сгенерированный RSA-ключ обеспечен StrongBox/TEE; неудачная проверка приводит к тому, что `BW1()` возвращает `false`, что блокирует дальнейший путь выдачи учётных данных выше по цепочке (found: булево значение возврата потребляется логикой `CRh`/`CRi`, не прослежено независимо до сообщения в UI).

### 6.3 Что это значит для содержимого сообщений

Сам MPIN UPI никогда не появляется в сообщении чата или в proto-полях раздела 2 этого отчёта — он полностью обрабатывается внутри Activity `GetCredential` и обменивается с банком-эмитентом/свичем NPCI через описанный выше слой RSA/AES, производя непрозрачный *credential blob*, который в итоге и попадает в переменные GraphQL, такие как `new_mpin`/`old_mpin`/`mpin` в `SetUpiChangeMpin`/`CheckUpiBalance` (раздел 9). То, что строка, фактически переносимая переменной GraphQL, уже зашифрована NPCI (а не является клиентским plaintext, защищённым только TLS), — это **inferred** из назначения предшествующего вызову флоу CL, не подтверждено независимо чтением байтового содержимого места вызова GraphQL.

### 6.4 Раскладка 2.27.2.2: два поколения CL рядом (found, если не указано иное)

Имена классов в 6.1/6.2 — из 2.26.41.6. В 2.27.2.2 те же концепции CL поставляются в consumer-приложении дважды (Business: кода CL нет, раздел 3):

| Аспект | Устаревшее зеркало `com.whatsapp.npci.cl18.org.npci.upi.security.*` | Верхнеуровневый `org.npci.upi.security.*` |
|---|---|---|
| Manifest | сервис `CLRemoteServiceImpl` (action `com.whatsapp.npci.cl18.org.npci.upi.security.services.CLRemoteService`), `GetCredential`, `UserAuthInfoActivity` | `GetCredential`, `UserAuthInfoActivity` с `android:process=":npci"`, плюс host-сервис `com.whatsapp.security.npci.NpciClHostService` в `:npci` |
| AIDL-binder | `X.UbX` реализует cl18 `CLRemoteService`; методы интерфейса `AjX`, `AjY`, `BIi`, `Bb2`, `Bb3`, `Ci5`, `Ci6`, `execute`, `getChallenge`, `registerApp` | `CLRemoteService` с читаемыми именами: `execute`, `getBalance`, `getChallenge`, `getClVersion`, `getConsentData`, `getCredential`, `getCredentialIntent`, `isBound`, `isOfflineSupported`, `offlineTxnFlow`, `registerApp`, `registerState`, `registerVaultOnboarding`, `removeBioAuthData`, `unBindData`, `unBindDevice`; фасад `org.npci.upi.security.services.CLServices` с типами сервиса `UPI` и `ERUPEE` |
| Ключи bundle | `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` в `AjX`/`AjY` (также `org.npci.upi.language.pref`) | те же ключи в `o0000O00` / `OooOo` |
| Метка `2.3-v1.8\|` | `X.UbX.getChallenge` (также `X.VMx`) | `o000000O`, `Oooo000` |

Сопоставление имён методов из 6.1 с интерфейсом cl18 — **inferred** по общим строковым литералам, не прослежено метод за методом: `Acc`/`Acf` → `AjX`/`AjY` (построение bundle), `AZO` → `getChallenge` (режим `initial`, соединение через `\|`, `AES/GCM/NoPadding`, `2.3-v1.8\|`), `BW1` → `Bb3` (`test-keys`, пути `su`, `which su`, AndroidKeyStore, RSA, `demo_key`), `CRh`/`CRi` → `Ci5`/`Ci6` (`STATE`/`DEVICE-CERT`, `ACSTATUS`/`DA`), `BBj` → `BIi` (`BAL`, `PendingTxn`, `ServerRiskParams`), `AQR` → `execute` (`TRIGGERED_OTP_RESPONSE`, `TRIGGERED_AADHAAR_OTP_RESPONSE`). Какое поколение выбирает платёжный флоу во время выполнения — `unknown` (в research archive тоже unknown).

Ключевой материал (2.27.2.2): `CN=NPCI_CERT` задаётся в общем статическом хелпере `X.UZJ.A0l`; вызывающие — `X.Vsk` (RSA-2048, OAEP-паддинг шифрования, назначения encrypt+decrypt), верхнеуровневый `o0ooOOo` и устаревший `X.WGu` (RSA с дайджестом SHA-512 и паддингом подписи PSS, требуется аутентификация пользователя; `isInsideSecureHardware` читается в обоих). **Новое по сравнению с 6.2:** верхнеуровневые `o0ooOOo` и `Oooo0` вызывают `setAttestationChallenge` (аппаратная аттестация ключа); `X.WGu` — нет (found). Утверждение 6.2 «RSA-2048, SHA-512/PSS, защищённое аппаратное обеспечение» таким образом подтверждено для устаревшего пути и по-прежнему не проверено по размеру ключа для PSS-ключа в верхнеуровневом пути.

---

## 7. Уровни шифрования: E2E чата vs NPCI credential blob

В платеже участвуют два независимых уровня шифрования, которые не следует путать (раздел 13):

| Уровень | Защищает | Механизм | Доказательство |
|---|---|---|---|
| E2E сообщений чата | весь proto `Message`, включая каждое поле из раздела 2 (сумма, заметка, VPA в `payeeVpa`, JID, ссылки `MessageKey`) | стандартное шифрование сессии WhatsApp по протоколу Signal/Noise — вне рамок этого отчёта, см. другие RE-отчёты по этому уровню | здесь повторно не выводится |
| NPCI credential/device-binding blob | MPIN, challenge-response привязки устройства, полезные нагрузки риск-проверки, которыми обмениваются с банком-эмитентом через NPCI | RSA-2048 (KeyStore, привязан к TEE, `CN=NPCI_CERT`) для привязки устройства; AES/GCM-128 с явным IV для данных сессии; SHA-256 для хеширования challenge | раздел 6.2, found |

Второй уровень — **India/UPI-specific** и работает ниже/до GraphQL-вызова, никогда внутри proto `Message` чата. Для Brazil Pix или Mexico в этом проходе не найден отдельный платёжный уровень AES/RSA (`unknown` — не исследовалось).

---

## 8. Синхронизация статуса транзакции

### 8.1 Локальный объект и history sync (found)

`F7F` — это объект платёжной транзакции в памяти/локальный объект (получается через `D8X.A00(c13g)` из обобщённой строки сообщения `C13G`). `EKY.A00` преобразует его в `PaymentInfo` уровня передачи (`DTS`, раздел 2.8), прикреплённый к `WebMessageInfo.paymentInfo_`/`quotedPaymentInfo_` для экспорта history-sync/companion.

### 8.2 Статусные обновления от сервера (push) (found, `C24410wL` "PaymentsMessageHandler"; **2.27.2.2: `X.15C`**)

Канал push, видимый клиенту, — это stanza `<notification>` с атрибутом `type`, диспетчеризуемая `PaymentsMessageHandler.A0A`. Наблюдаемые значения `type` и их обработка. **(2.27.2.2)** Повторно подтверждено в `X.15C`: присутствуют литералы `pay` (+ `hash`), `upi`, `fbpay`, `transaction`, `account-recovery`, `alert`, `step_up`, `merchant_status`, `merchant-update`, `kyc-state`, `alias`, `invite`, `document_verification_status`, `age_verification_update`, а также лог-строки `onPaymentTransactionStatusUpdate` / `onPaymentConsumerStatusUpdate`; дополнительные литералы, замеченные там: `account-info`, `account-status`, `card-update`, `onPaymentMerchantStatusUpdate`, `remittance`, `pix_underage_restricted`, `payment_status_update_action_pix_native`, `youth_age_notification` (found, обработка не прослежена):

| `type` | Обработка |
|---|---|
| `pay` (с `hash`) | декодируется base64 hash, ставится в очередь как обновление side-list USync (набор протоколов `EnumC21760rz.A0Q`, `C21820s6.A0N`) — повторно использует механизм USync, документированный в `WA_USYNC.md`, вместо того чтобы переносить сам статус |
| `transaction` | разбирает транзакцию через `C24880x6.A07`, логирует `onPaymentTransactionStatusUpdate`, обновляет локальный `F7F`, выводит строку ошибки транзакции в любой подключённый UI (`InterfaceC35566Fb1.BIp`), и (при включённых флагах **1746** + **5049**) может построить карточку order-summary «custom item» для образовательного пуша после платежа |
| `upi` | `consumer_status{value,dhash}` → `onPaymentConsumerStatusUpdate` (India-specific пинг доступности для потребителя, отличается от статуса транзакции) |
| `fbpay` | устаревший пинг доступности Meta Pay, тот же путь обработчика, что у `upi`, но с другим ключом offer-map |
| `account-recovery` | `service=UPI` или `service=BR`; управляет флоу восстановления аккаунта для Индии/Бразилии, под флагами **1644**/**2000** |
| `alert`, `step_up`, `merchant_status`, `merchant-update`, `account`, `kyc-state`, `invite`, `alias`, `age_verification_update`, `document_verification_status` | разные UI-подсказки/compliance-обновления, не статус транзакции |

### 8.3 Учёт синхронизации (found, строки ключей preference)

`payments_all_transactions_last_sync_time`, `payments_block_list_last_sync_time`, `payments_error_map_last_sync_time_millis` — существуют периодические синхронизации полного списка и карты ошибок (потребляющие классы не полностью прослежены в этом проходе; периодичность — `unknown`). **(2.27.2.2)** все три ключа найдены: транзакции — в `PaymentSettingsFragment`, `X.Jxj`, `X.15R`; список блокировок — в `X.15E`, `X.JOM`, `X.IPt`; карта ошибок — в `X.IFM` / `X.Jfi` (раздел 12.3). Периодичность по-прежнему `unknown`.

---

## 9. Платёжные операции GraphQL / MEX

### 9.1 Два транспорта, две схемы (found)

| Схема | Транспорт | Количество (в этой сборке) |
|---|---|---|
| `whatsapp` (каталог `www`) | persisted-doc_id GraphQL POST, сам механизм транспорта — `inferred` (не прослежен до места вызова HTTP/IQ в этом проходе) | 81 операция с платёжным тегом (число для 2.26.41.6). **(2.27.2.2)** www-ассет содержит всего 288 операций (278 в 2.26.49.6); категория `payment` в research archive теперь перечисляет 119 — более широкая группировка (включая Caravan, подписки Hatch, Wamo, wallet/autofill), поэтому 81 против 119 — не сопоставимый рост; повторный подсчёт по старой границе я не выполнял |
| `whatsapp_mex` (каталог `mex`) | `w:mex` IQ over the existing stanza connection (`xmlns="w:mex"`) | 1 операция с платёжным тегом: `PaymentsIsAccountRecoverable` (doc_id `28800417202900855`; **изменено с 2.26.41.6**, изменён в 2.26.45.10, был `27351347491148282`); каталог mex — 260 операций в 2.27.2.2 (found) |

Источник: `assets/whatsapp-android-www_client_persist_ids.json` и `assets/whatsapp-android-mex_client_persist_ids.json`, оба — собственные декларативные ассеты, считываемые во время выполнения (found и в 2.27.2.2, самый сильный уровень, не считая перехвата трафика — сами значения doc_id не «tested», лишь подтверждено их наличие в поставляемом ассете).

### 9.2 Показательные операции с переменными, проверенными по месту вызова (found)

| Операция | doc_id | Тип | Переменные |
|---|---|---|---|
| `GetUpiAccounts` | `25691302307224710` | Query | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `CheckUpiBalance` | `37205951525662520` | Query | `credential_fbid`, `device_id`, `mpin`, `seq_no`, `upi_bank_info`, `vpa`, `cl_version`, `device_ssid`, `request` |
| `SetUpiChangeMpin` | `27149786891388216` | Mutation | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |
| `GetUpiBankList` | `27764018976534565` | Query | `account_type`, `provider_type`, `request` |
| `GetUpiToken` | `37628063080114238` (**изменено с 2.26.41.6, перечитано в 2.27.2.2**: изменён в 2.26.47.6, был `25639185495767704`) | Query | `challenge`, `device_id`, `token_type`, `provider_type` |
| `UpiCreateMandate` / `UpiAcceptMandate` | `26775212245448044` / `26786867597629452` | Mutation | общий вызывающий код (`C42562IuV`): `frequency_rule`, `mandate_no`, `purpose_code`, `recurrence_day`, `recurring_rule`, `ref_id`, `device_id`, `top_up_amount`, `provider_type`, `upi_banks`, `is_revocable`, … |
| `CreateEnrollment` | `27165641776466176` (**изменено с 2.26.41.6, перечитано в 2.27.2.2**: изменён в 2.26.48.10, был `34570903025891763`) | Mutation | `participant_id`, `device_id` |
| `GenRaisePaymentComplaint` | `27569318002686860` | Query | `complaint_type`, `reason`, `transaction_ref_id`, `user_description` |
| `PaymentsIsAccountRecoverable` (MEX) | `28800417202900855` (**изменено с 2.26.41.6, перечитано в 2.27.2.2**; был `27351347491148282`) | Query | не найдено (вероятно `{}`) |

**(2.27.2.2)** doc_id `GetUpiAccounts`, `GetUpiBankList`, `GenCreatePaymentKey`, `SetUpiChangeMpin`, `CheckUpiBalance`, `UpiCreateMandate`, `UpiAcceptMandate`, `GenRaisePaymentComplaint` перечитаны из ассета 2.27.2.2 и не изменились. Строка вызывающего `CheckUpiBalance` теперь находится в `X.K3A`, который строит `credential_fbid`, `device_id`, `mpin`, `vpa`, `request`; `seq_no`, `upi_bank_info`, `cl_version`, `device_ssid` встречаются в других классах (`X.Hrr`, `X.IIV`, `X.HwT`, `X.IIR`), поэтому полный список переменных 2.26.41.6 не перепроверялся в одном месте вызова.

Наличие переменной `mpin` у `CheckUpiBalance`, встречающейся рядом с `cl_version`, согласуется с разделом 6.3: само имя переменной не доказывает, что содержимое предварительно зашифровано, но оно передаётся вместе с явной строкой версии протокола CL, что имеет смысл только если значение происходит из обмена CL.

**Оговорка (found как ограничение метода, а не находка о WhatsApp):** `GenCreatePaymentKey`, `RevokeEnrollment` и `BrSaveCPF` все сводятся к *одним и тем же* общим классам-вызывающим (`C42325Iq9`/`C42327IqB`, `RunnableC42211IoJ`) в каталоге источника, который возвращает каждый строковый литерал рядом с этим вызывающим кодом как «переменные» для всех трёх операций — это приводит к избыточному сбору (например, специфичные для Pix поля, такие как `pix_key`, появляются под операцией с UPI-именем). Длинные списки переменных для этих трёх конкретных операций следует считать шумным суперсетом, а не подтверждённой схемой по операции.

Оставшиеся операции в каталоге из 81 записи (2.26.41.6; имена перепроверены: все перечисленные имена по-прежнему существуют в ассете 2.27.2.2, включая `RevokeEnrollment` и `BrSaveCPF`) (полный список: `UpiPauseMandate`, `UpiResumeMandate`, `UpiRevokeMandate`, `UpiRejectMandate`, `UpiExecuteMandate`, `GetUpiLiteDetails`, `GetUpiP2mConfig`, `GetUpiPurposeLimitingKey`, `GetUpiSmsContentAndVmn`, `PaymentReminderCreate/Get/Cancel/Stop`, `GetBillReceipt`, `GetBillerPlans`, Brazil Pix (`GetPixInfo`, `GetPixBankList`, `GetMerchantPixInfo`, `CompletePixTransaction`, `GenPayWithPixPrecheck`), биометрия/passkey (`Br*Passkey*`, `BrAuthorizeBiometricPayment`), и операции подписки/промо `Wamo*`) каталогизированы со своими doc_id, но не были индивидуально повторно проверены по месту вызова в этом проходе — считать их наличие `found` (это литеральные записи в ассете 2.26.41.6), а точную форму запроса — `unknown`, если не указано иное выше.

### 9.3 Дельта каталога 2.27.2.2 для платёжных операций (found в diff ассетов 2.26.49.6 → 2.27.2.2)

| Операция | Изменение | Детали |
|---|---|---|
| `CreateUpiBillCheckoutSession` | добавлена, doc_id `29495333573459090` | `BillCheckoutGraphqlFlow` (оплата счетов India UPI, research archive); `input` содержит `amount`, `bill_reference_id`, `biller_payment_account_id`, `payment_type`, `request_id`, `success_url` (URL `wa.me/bill_payments`), `device_id`, `external_app_name`, `transaction_referral`, `client_tags`; тип флоу `HPP_PAYMENT_LINK` (hosted payment link). Управляющий AB prop не найден (`unknown`), research archive относит это к dark feature |
| `GetUpiRecoveryConfiguration` | изменён doc_id | `40357066317210847` → `29133187799715030` |

В этом diff ни одна платёжная операция не удалена. Более ранние изменения операций, упомянутых в этом отчёте (`GetUpiToken` 2.26.47.6, `CreateEnrollment` 2.26.48.10, `PaymentsIsAccountRecoverable` 2.26.45.10), учтены в строках выше.

---

## 10. Правила автосчитывания OTP от NPCI (India/UPI-specific)

`assets/npci/npci_otp_rules.json` (found; **изменено с 2.26.41.6, не изменялось 2.26.49.6 → 2.27.2.2 (перепроверка research archive): 636 Б, 7 правил**, было 5 правил в 2.26.34.4/2.26.41.6) потребляется для автоматического извлечения OTP из входящего SMS от банка/NPCI во время флоу UPI, исключительно для удобства набора — он не генерирует, не проверяет и не передаёт OTP. Все правила используют общие `sender: ["[a-zA-Z]+"]` (алфавитный короткий код) и `otp: "\d{6}"`; различается только фраза-триггер. Триггеры в порядке файла (2.27.2.2, found): `".*OTP for Aadhaar.*"`, `"is your OTP"`, `"OTP is"`, `"OTP for UPI"`, `"UPI PIN"`, `"one time password is"`, `"is your one time password"` (два новых триггера `OTP for UPI` и `UPI PIN` появились к 2.26.49.6; правило Aadhaar переместилось на первое место). Тело, содержащее `"Aadhaar"`/`"AADHAAR"`, кешируется под ключом SharedPreferences `otp_type_aadhaar`, иначе — `otp_type_bank` (found, оба потребителя).

В 2.27.2.2 поставляются две копии и два потребителя (found): устаревший файл с 5 правилами `assets/cl18/npci/npci_otp_rules.json` (490 Б, исходные пять триггеров) с устаревшим потребителем `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`), и активный файл с 7 правилами с новым потребителем `org.npci.upi.security.pinactivitycomponent.o000O0O0` (заменяет `C0315u`; оба в `smali_classes15`, разбиение dex меняется между сборками). **Изменение поведения в новом потребителе:** он читает `sender` и `message` каждого правила, но никогда не читает ключ `otp`; извлечение выполняется жёстко заданным regex `\b(\d{4}|\d{6}|\d{8}|\d{10}|\d{12})\b` (`Pattern.compile`, `Matcher.find()`, `group(0)`), поэтому `\d{6}` правила там не применяется. Устаревший потребитель по-прежнему строит regex количества цифр как `\d{` + длина от вызывающего + `}`, используя `otp` правила по умолчанию. Сопоставление sender и message — `find()` без учёта регистра (`Pattern.compile(regex, 2)`). Manifest объявляет `RECEIVE_SMS`, но не `READ_SMS`; питает ли это разрешение данный флоу — `unknown`, как и то, какой из двух наборов выбирается во время выполнения (research archive, found/unknown).

---

## 11. Feature flags

Идентификаторы AB-prop считаны непосредственно из `PaymentsMessageHandler` (`C24410wL`; **2.27.2.2: `X.15C`, все десять id ниже снова найдены как литералы `const/16`, передаваемые в `X.07T.A1J`/`A0v` в тех же ролях мест вызова, found**), если не указано иное. Не найдено ни одного числового ID флага, управляющего самими proto-полями раздела 2 (они безусловны на проводе); все флаги, найденные в этом проходе, управляют *обработкой* server push или UI-подсказок.

| Флаг | Управляет |
|---|---|
| **1458** | удаляет локально кешированный алиас платежа UPI, когда сервер сообщает о его `deregistered` |
| **1644** | право на восстановление аккаунта UPI (`payments-enabled:account-recovery-enabled`) |
| **2000** | право на восстановление аккаунта Brazil Pix (аналогичный гейт для `service=BR`) |
| **1746** + **5049** (оба обязательны) | карточка обучения «custom item»/order-summary после транзакции, показываемая после завершённого платежа (образовательный пуш BIP) |
| **12214** | путь создания FB-пользователя во время восстановления аккаунта UPI (в противовес прямому вызову восстановления) |
| **423** | отслеживание использования приглашения платежей, более старый путь |
| **544** | отслеживание использования приглашения платежей, дополнительный путь (проверяется вместе с 423 через OR) |
| **20869** | проверка allow-list PSP во время обработки уведомления о восстановлении аккаунта; сопутствующий строковый pref `32353` (список PSP, включивших участие, через запятую, считывается через строковый AB prop, не числовой флаг) |

В этом проходе не найдено ID feature flag, специфично управляющих последовательностью Activity онбординга India-UPI (раздел 4) или путём привязки устройства NPCI CL (раздел 6) — `unknown`, не прослежено дальше класса-обработчика выше. **(2.27.2.2, research archive g18/g20/g26, выборочно проверено в smali)** дополнительные AB props и prefs, связанные с платежами, все found, значения по умолчанию по research archive:

| Флаг / pref | Управляет |
|---|---|
| **1774** `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` | `IndiaUpiSimVerificationActivity` (два места): если номер WA не совпадает с номером SIM и prop равен true, логирует `Cannot read sim number, allow device binding` и продолжает с `allow_undetermined_number_device_binding`; по умолчанию в research archive true |
| **17034** (`0x428a`) `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` | выбирает строку окружения backend оплаты счетов `dev` vs `prod` (читается в `X.K0L` и других); не debug UI; по умолчанию выключен |
| **2945** (`0xb81`) `IS_INTERNAL_TESTER` | инициализация платежей (`X.Jv5`, два чтения) может вызвать серверный IQ `get-country-override`; по умолчанию выключен |
| pref `psp_test_tool_enabled` | читается в `X.JMY` (менеджер хранения ключей CL): если true, настройка Android KeyStore пропускается; только читатель, записи не найдено; класс `IndiaUpiPspTestToolActivity`, на который указывает обработчик меню, не поставляется |
| prefs `pref_dogfooding_enabled`, `pref_mocking_enabled` (`X.15o`), `payments_sandbox` (`X.15R`/`X.15I`) | переопределение поддержки страны для платежей и sandbox-режим, добавляющий `payment_dev_cycle=dev` (строка присутствует в `X.IEJ`, `X.A9S`); записи не найдено, выключено. Это тестовые хуки, а не пользовательские функции |

---

## 12. Коды причин ошибки/отказа

### 12.1 Decline/cancel внутри протокола (found)

Как установлено в разделе 2.4, `declinePaymentRequestMessage`/`cancelPaymentRequestMessage` несут **только** ссылку `MessageKey` на исходный запрос — ни enum причины, ни поля свободного текста. Клиент, показывающий «отклонено: недостаточно средств» или подобное, делает это на основании **локального** состояния (собственная копия UI отправителя или сопоставленный более поздний статус `transaction`/`PaymentInfo`, раздел 8), а не на основании чего-либо, передаваемого самим сообщением decline/cancel.

### 12.2 Поля статуса PaymentInfo (found существование, unknown соответствие)

`DTS.status_` (поле 4) и `DTS.txnStatus_` (поле 10) — отдельные поля типа enum (раздел 2.8). Их соответствие ординал→метка не удалось восстановить только из javalite-байткода (имена констант enum стёрты обфускацией классов `Internal.EnumVerifier` в этой сборке) — `unknown`. `futureproofed` (поле 8, bool) — это осознанная лазейка, устанавливаемая, когда локальный объект отправителя не содержит определяемой суммы/валюты, позволяющая получателю на более новом клиенте отрендерить статус, который он иначе не смог бы разобрать.

### 12.3 Карта ошибок от сервера (push) (found ключи pref; потребитель разрешён в 2.27.2.2)

Ключи preference `payments_error_code`, `payments_error_text`, `payments_error_title`, `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` указывают, что коды ошибок разрешаются по **синхронизируемой с сервером карте** (код → заголовок/текст), а не по фиксированному enum или таблице строк на клиенте. Это означает, что *текст* отказа/ошибки, показываемый пользователю, может меняться со временем/по регионам без обновления приложения. Класс, выполняющий эту синхронизацию, не был идентифицирован в 2.26.41.6 (`unknown`). **(2.27.2.2, found)** это `X.IFM` (лог-тег `PAY:ErrorMapAssetManager`, callback загрузки `X.Jfi`, `PAY:PaymentErrorMapAssetManager/triggerBackgroundFetch`): он скачивает `https://static.whatsapp.net/payments/error_map?product_type=payments_p2p_fbpay&country=<c>&lg=<lang>&platform=android&app_type=CONSUMER&api_version=1`, сохраняет файл как `payments_error_map.json` и записывает в prefs `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` и `error_map_key` (вида `<country>_<lang>_1`). Транспорт — обычная загрузка статического ассета, а не вызов GraphQL/IQ; содержимое ответа и поиск код→текст не прочитаны (`unknown`). Использовался ли этот URL уже в 2.26.41.6, не проверено.

### 12.4 Отказы уровня NPCI CL (found, без структурированного кода)

`BinderC48420LDc.BW1()` (проверка целостности устройства), `CRH`/`CRh`/`CRi` (проверка device-cert/состояния) (аналоги cl18 в 2.27.2.2, выведенные в 6.4: `X.UbX.Bb3`/`Ci5`/`Ci6`; поверхность ошибок верхнеуровневого поколения не прослеживалась заново) — все отказывают **тихо**: возвращают `false`/бросают исключение, без какого-либо кода ошибки, передаваемого через границу AIDL сверх булева значения. Поэтому любое видимое пользователю сообщение об отказе уровня CL конструируется полностью на стороне WhatsApp из булева результата, а не из кода, предоставленного NPCI (`inferred`, согласуется с формой AIDL-интерфейса в разделе 6.1, не имеющего методов, возвращающих код ошибки).

---

## 13. India/UPI-specific vs general — явное разделение

| Находка | Область |
|---|---|
| Proto-поля `sendPaymentMessage`/`requestPaymentMessage`/`declinePaymentRequestMessage`/`cancelPaymentRequestMessage`/split payment/`PaymentInviteMessage`/`PaymentReminderMessage` (раздел 2) | **общее** — одни и те же proto-поля `Message` независимо от рейла; `payeeVpa` (раздел 2.6) — единственное имя поля с UPI-окраской, но само поле безусловно присутствует в схеме |
| Объект статуса транзакции `PaymentInfo` (`DTS`) (разделы 2.8, 8) | **общая** структура; `useNoviFiatFormat` и устаревшие коды сервисов `FBPAY`/`NOVI`/`PIX`/`UPI` показывают, что один и тот же путь объекта/уведомления общий для всех рейлов |
| Пакеты рейлов `indiaupi`, `brazilpay`, `mexico`, `indonesia`, `upr` (раздел 3) | явно разделено по пакетам; `upr`/`common` рейл-агностические, остальные — для одной конкретной страны |
| Привязка VPA, флоу маппера UPI, Activity онбординга (раздел 4) | **India/UPI-only** |
| Библиотека учётных данных/привязки устройства NPCI "CL", криптография RSA/AES, автосчитывание OTP (разделы 6, 7, 10) | **India/UPI-only** — весь этот уровень отсутствует для Pix/Mexico/Indonesia в исследованном коде |
| Каталог doc_id GraphQL (раздел 9) | смешанное — сам каталог охватывает операции UPI, Pix, биометрии/passkey (Бразилия) и рейл-агностические (`Wamo*`, `Gen*`) операции в рамках одной схемы; область каждой конкретной операции определяется её именем/префиксом (`Br*` = Бразилия, `Upi*`/`GetUpi*`/`SetUpi*` = Индия) |
| Типы уведомлений `PaymentsMessageHandler` (раздел 8.2) | смешанное — типы вида `pay`/`transaction`/`alert`/`step_up`/`account` являются общими; тип `upi` и ветки `service=UPI` специфичны для Индии, ветки `service=BR` специфичны для Бразилии |

---

## 14. Заметка о Baileys

Клиенты в стиле Baileys могут конструировать и разбирать типы сообщений из раздела 2 (это обычные protobuf-поля стандартного `Message`) и в принципе могут вызывать doc_id GraphQL `whatsapp`/`whatsapp_mex` с вручную составленными переменными. Они **не могут** осмысленно завершить платёж UPI: обмен MPIN/привязкой устройства из раздела 6 проходит через встроенный, подписанный NPCI нативный компонент Android, привязанный к реальным доверительным отношениям с backend банка/NPCI (RSA-ключ, обеспеченный TEE, `CN=NPCI_CERT`), не имеющим аналога за пределами официального приложения. Поэтому `sendPaymentMessage` от Baileys — это протокольно корректное, но функционально нерабочее сообщение, если оно не сопровождается транзакцией, фактически авторизованной через реальный флоу NPCI.

---

## 15. Случаи ошибок / подводные камни

| Симптом | Причина | Исправление / примечание |
|---|---|---|
| Сообщение decline/cancel не содержит видимой причины на проводе | особенность протокола (раздел 2.4) — существует только обратная ссылка `MessageKey` | не ожидать кода причины от самого сообщения; сопоставлять с более поздним уведомлением `transaction` или локальным состоянием |
| Операция с учётными данными, управляемая `BW1()`, завершается с ошибкой без текста ошибки | у устройства нет StrongBox/TEE или оно имеет root | проявляется на стороне WhatsApp только как булев отказ; невозможно отличить от других отказов CL без дополнительного логирования |
| Переменные GraphQL `mpin`/`new_mpin`/`old_mpin` выглядят как plaintext в дампе места вызова декомпилированного кода | они производятся обменом CL (раздел 6.3), а не вводятся напрямую в вызов GraphQL | не предполагать передачу PIN в открытом виде без прослеживания реальных байтов во время выполнения — этот отчёт не заявляет, что это было сделано |
| `GenCreatePaymentKey`/`RevokeEnrollment`/`BrSaveCPF` показывают огромные списки переменных с Pix-окраской | избыточный сбор общего класса-вызывающего кода при извлечении каталога doc_id (раздел 9.2) | считать шумным, проверять по каждому полю перед тем, как на него опираться |
| Значения enum `txnStatus`/`status` невозможно назвать | обфусцированный `EnumVerifier` стирает имена констант | требует сопоставления строк во время выполнения (строки ресурсов UI, сопоставленные с ординалами), не выполнено в этом проходе |

---

## 16. Ключевые различия

| Не путать | Детали |
|---|---|
| E2E сообщения чата vs NPCI credential blob (раздел 7) | два отдельных криптографических уровня; второй — India/UPI-only и находится полностью за пределами proto `Message` |
| `DTS` PaymentInfo vs четыре типа платёжных сообщений чата | `DTS` — объект history-sync/статуса (`WebMessageInfo.paymentInfo_`), никогда самостоятельное отправляемое сообщение чата |
| `status` vs `txnStatus` на `DTS` | два независимых enum, разная степень детализации, оба непрозрачны на уровне ординала в этой сборке |
| схема `www`/`whatsapp` doc_id vs схема `mex`/`whatsapp_mex` doc_id | разный транспорт (persisted-doc_id GraphQL POST vs `w:mex` IQ); почти все платёжные операции в этой сборке находятся на стороне `www`/`whatsapp` |
| рейл-агностический онбординг "UPR" vs онбординг India UPI | UPR (`com.whatsapp.payments.upr`) — более новая, универсальная оболочка; специфичные для Индии Activity онбординга `indiaupi` (раздел 4) — отдельный, более старый и намного более крупный флоу, всё ещё присутствующий параллельно в 2.26.41.6 и 2.27.2.2 (оба пакета найдены в 2.27.2.2) |
| `org.npci.upi.security.*` vs `com.whatsapp.npci.cl18.org.npci.upi.security.*` (2.27.2.2, раздел 6.4) | два параллельных поколения CL в consumer APK; зеркало cl18 — более старое и имеет собственный сервис manifest, ассеты (`assets/cl18/*`) и правила OTP; не смешивать их id классов |
| NPCI "Common Library" (`org.npci.upi.*`) vs собственный код WhatsApp `com.whatsapp.payments.*` | первое — встроенный сторонний компонент со своей собственной поверхностью AIDL; код WhatsApp только запускает его и считывает в ответ непрозрачную строку/bundle |

---

## 17. Полный флоу (India UPI, случай отправки денег)

```
[Payer chat]                 [WhatsApp client]                    [NPCI CL component]            [NPCI / Issuer bank]
     │ tap "Pay"                    │                                      │                             │
     ▼                              ▼                                      │                             │
 open IndiaUpiSendPaymentActivity → IndiaUpiSendPaymentToVpaFragment       │                             │
     │                              │ amount/VPA/note entered              │                             │
     │                              ▼                                      │                             │
     │                     CLRemoteService.Acc(keyCode, keyXmlPayload,     │                             │
     │                       controls, configuration, salt, payInfo, …) ──►│                             │
     │                              │                                GetCredential activity (PIN pad)    │
     │                              │                                      │ user enters MPIN            │
     │                              │                             AZO(): RSA/AES challenge-response ────►│
     │                              │                                      │◄──── signed/verified ────── │
     │                              │◄──── opaque credential blob ─────────│                             │
     │                              │                                      │                             │
     │                     build RequestPaymentMessage / SendPaymentMessage (section 2)                  │
     │                              │ amount, note, requestMessageKey, background                        │
     │                              ▼                                                                     │
     │                     chat E2E encrypt, send as normal <message>                                    │
     │                              │                                                                     │
     │                     CheckUpiBalance / SetUpiChangeMpin / mandate GraphQL op ─────────────────────► │
     │                              │          (credential_fbid, device_id, mpin blob, vpa, seq_no)       │
     │                              │◄──────────────── result / error (section 12.3 error map) ────────── │
     ▼                              ▼                                                                     │
[Payee chat]            server pushes <notification type="transaction"> ──────────────────────────────── │
     │                              │  PaymentsMessageHandler.A0A updates local F7F,                      │
     │                              │  EKY.A00 builds PaymentInfo (DTS) for history sync                  │
     ▼                              ▼
 status shown in chat        transaction row updated, payments_all_transactions_last_sync_time bumped
```

(2.27.2.2: id классов и имена методов CL на диаграмме — из 2.26.41.6, см. разделы 1.1 и 6.4; сама последовательность заново не прослеживалась, и флоу частично `inferred`.)

---

## 18. Неизвестное

| Тема | Причина |
|---|---|
| ~~Номера полей верхнеуровневого `Message` для `splitPaymentMessage`, `splitPaymentUpdateMessage`, `paymentReminderMessage`~~ | **разрешено (2.27.2.2)**: 125 / 128 / 124 (раздел 2.1, из извлечения proto; те же номера в извлечении 2.26.41.6) |
| Соответствие меток enum `DTS.status_`/`txnStatus_` | обфусцированный `EnumVerifier`, имена констант стёрты |
| Точный механизм транспорта для вызовов persisted-doc_id GraphQL схемы `whatsapp` (`www`) | не прослежено до места вызова HTTP/IQ в этом проходе; повсюду помечено как `inferred` |
| ~~Класс(ы)-потребители карты ошибок `payments_error_map_*`, синхронизируемой с сервером~~ | **разрешено (2.27.2.2)**: `X.IFM` / `X.Jfi`, раздел 12.3; содержимое карты и код поиска остаются `unknown` |
| Содержимое пакетов `mexico`/`indonesia`/`dcp`/`phoenix` | существование пакета подтверждено, содержимое не исследовано |
| Несут ли переменные GraphQL `mpin`/`new_mpin`/`old_mpin` уже зашифрованный NPCI blob, или дополнительная защита применяется только на уровне TLS | выведено (`inferred`) из назначения флоу CL, не подтверждено осмотром реального байтового содержимого во время выполнения |
| ID feature flag (если таковые есть), управляющие последовательностью онбординга India-UPI или самим путём привязки устройства CL | не найдено в исследованных классах; **(2.27.2.2)** известно только ослабление предпроверки привязки устройства `1774` (раздел 11) |
| Побайтовая непрерывность `npci_otp_rules.json` и ассетов `.properties` CL между `2.26.34.4` и `2.26.41.6` | не сверено повторно. **(2.27.2.2)** устарело: активный ассет OTP больше не файл с 5 правилами (раздел 10), а ассеты CL существуют как устаревший набор `cl18/` плюс выросший верхнеуровневый набор (research archive: `version.properties` — 14 ключей фрагментов, `cl-messages` `l30` перечисляет 15 значений `credType`); копии 34.4 сохранены как `cl18/*` |
| Какое поколение CL (верхнеуровневое vs `cl18`) платёжный флоу привязывает во время выполнения; размеры ключей/поверхность ошибок верхнеуровневого | не прослежено в 2.27.2.2 (раздел 6.4) |
| Метки enum `status`/`txnStatus`/`Split participant status`/`occasion` в 2.27.2.2 | по-прежнему стёрты (`Dc9`, `DeS`, `DeY`, `DdP` несут только синтезированное нулевое значение) |
| Реальное поведение трафика / живой транзакции | только статический анализ, перехват трафика не выполнялся, живая транзакция не проводилась |

---

## 19. Сводка перепроверки 2.27.2.2

Статическая выборочная проверка по consumer-дереву apktool 2.27.2.2, извлечению proto 2.27.2.2 и ассетам persist-id; ничего не проверялось на живом сервере и не перехватывалось на канале передачи. Business 2.27.2.2 проверялся только по ассетам CL и списку пакетов.

| Область | Результат | Уровень |
|---|---|---|
| Номера и имена полей proto, разделы 2.1-2.8 (16/22/23/24/44, 124/125/128, все поля подсообщений) | не изменились; `gift` (6) в `SendPaymentMessage` добавлено после 2.26.41.6; типы на проводе исправлены (uint64/uint32/fixed32); все обфусцированные id изменились (1.1) | found |
| doc_id в разделах 4, 5, 9 | перечитаны 13 из 13; 3 отличаются от значений 2.26.41.6 (`GetUpiToken`, `CreateEnrollment`, `PaymentsIsAccountRecoverable`), 10 не изменились; добавлена `CreateUpiBillCheckoutSession`, изменён `GetUpiRecoveryConfiguration` | found |
| Типы push-обработчика и AB id 1458/1644/2000/1746/5049/12214/423/544/20869/32353 | все присутствуют с теми же ролями в `X.15C` | found |
| Слой NPCI CL | структурно перетасован: устаревшее зеркало `cl18` плюс верхнеуровневое поколение в `:npci` (6.4); `2.3-v1.8`, ключи bundle, `CN=NPCI_CERT` по-прежнему присутствуют | found; сопоставление классов inferred |
| Правила OTP | 7 правил, новый потребитель с жёстко заданным regex нескольких длин (раздел 10) | found |
| Потребитель карты ошибок | разрешён (`X.IFM`) | found |
| Не перепроверялось | `F7F`/`EKY.A00` и id USync (8.1, 8.2), id общих вызывающих в 9.2, порядок навигации Activity в разделе 4, содержимое Mexico/Indonesia/dcp/phoenix, метки `status`/`txnStatus`, последовательность раздела 17 | н/д |
