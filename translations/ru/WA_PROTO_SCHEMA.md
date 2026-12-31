<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# WhatsApp Protobuf Schema Recovery — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** как полная protobuf-схема Android-APK WhatsApp восстанавливается из protobuf-lite классов (раскладка и константы RawMessageInfo, массивы имён Object[], конвейер извлечения), результаты 2.27.2.2 для consumer и Business, не зависящий от имён diff с 2.26.49.6, заметные дельты по темам, использование Cobalt `name_map` и скачиваемые реконструированные `.proto` файлы

---

## 1. Обзор

WhatsApp Android поставляет каждое wire-сообщение как protobuf-lite класс `GeneratedMessageLite`. Каждый класс несёт собственную схему в одном вызове внутри `dynamicMethod()`: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (несколько классов вызывают `new RawMessageInfo(...)` напрямую). Info-строка — это поток `RawMessageInfo` (номера полей, wire-типы, раскладка oneof/has-bit); `Object[]` содержит имена полей (`"name_"`) и ссылки на классы для полей enum, repeated-message, oneof и map. Research archive-инструмент `Tools/proto-extractor` декодирует оба и пересобирает один валидный для protoc файл `proto2` плюс машиночитаемый `schema.json`. Это источник всех таблиц полей proto в отчётах этого репозитория.

| Артефакт | Что это | Уровень |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Вывод экстрактора; имена типов сообщений и enum — обфусцированные id классов | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | Та же схема, где часть типов переименована в настоящие имена сопоставлением с WhatsApp-Web proto из Cobalt | `inferred` (переименования) |
| `diff-from-<old>.md` | Не зависящий от имён структурный diff между двумя сборками | `found` (структура), `inferred` (трактовки) |
| Загрузки (раздел 10) | Собственная реконструкция этого проекта для 2.27.2.2, consumer и Business, с заголовком-дисклеймером | `found` / `inferred` как выше |

Что восстанавливается точно (`found`): номер поля, имя поля, wire-тип, метка (optional / repeated / член oneof / map), группировка oneof, виды ключа и значения map, ссылки на классы в message-полях. Что **не** восстанавливается: настоящие имена типов (сборка обфусцирована), большинство значений enum (раздел 5.3), имена членов oneof и 83 consumer-полей (раздел 3.4).

2.27.2.2 вкратце (consumer `com.whatsapp`, Business `com.whatsapp.w4b`, оба versionCode 270200200, `found`):

| | Consumer | Business | 2.26.49.6 consumer |
|---|---|---|---|
| Классы сообщений | **1102** | **971** | 1087 |
| Объявления enum | **256** | **256** | 248 |
| Заглушки `fieldN` | 83 | 84 | 82 |
| Diff с предыдущей сборкой как выдан (identical / changed / unmatched) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Тот же diff с нормализацией map (раздел 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

Связанные отчёты: контекст конвейера и остальные шаги извлечения в [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) раздел 6; тематические отчёты из раздела 7 — о том, что делает каждое новое поле.

---

## 2. Где схема лежит в APK

### 2.1 Два носителя

| Носитель | Содержимое | Форма в smali / Java |
|---|---|---|
| Info-строка | Бинарная раскладка: номера полей, биты типа, индексы has-bit/oneof | Java `String` из символов UTF-16, передаваемая в `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | Имена полей с завершающим подчёркиванием (`"mimetype_"`), имена oneof и держатели has-bit, ссылки на классы (верификатор enum, класс сообщения, держатель map-записи) | Литерал массива либо массив, собираемый вспомогательными методами (`X.A1b(2)` возвращает массив; `X.A0v(objArr, "name_")` заполняет слоты; `X.A1F("type_", verifier, objArr)` принимает массив не первым аргументом) |

Одиночные message-поля **не** несут ссылки в массиве; их класс берётся из объявления Java-поля. Поля enum несут ссылку `EnumVerifier`, чья цель `forNumber` — класс enum. Поля map несут держатель `MapEntryLite(...)`, задающий виды ключа и значения (значения-сообщения сохраняют свой класс).

### 2.2 Классы без декомпилированного тела

Старые исследовательские каталоги получены полным прогоном jadx. Полный прогон jadx по `base.apk` (1.5.6 и 1.5.7 одинаково) записывает только около 740 из примерно 1075 protobuf-классов (`found` в research archive `NOTE.md` для 2.26.49.6; комментарий скрипта говорит «about 390 of about 1130», две цифры не сведены). Причина `unknown`. Эталонный метод с 2.26.49.6 подаёт jadx только smali protobuf-классов (раздел 4).

---

## 3. Декодирование потока RawMessageInfo

Всё это прочитано из `Tools/proto-extractor/wa_proto_extractor.py` (`found`) и проверено поле за полем на `ClientPayload` в research archive.

### 3.1 Читатель

Info-строка читается как поток целых чисел. Символ ниже `0xD800` — это само значение; символ `0xD800` и выше начинает продолжение: младшие 13 бит (`& 0x1FFF`) каждого символа сдвигаются по 13 бит, пока символ ниже `0xD800` не завершит число.

### 3.2 Заголовок и раскладка по полям

| Часть | Читаемые int | Значение |
|---|---|---|
| Заголовок | `flags`, `fieldCount` | `fieldCount == 0` завершает поток (пустое сообщение, 3 в 2.27.2.2: `PUe`, `D1V`, `D1U`) |
| Заголовок, если `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Счётчики раскладки; `numEntries` — число следующих записей полей |
| Для каждого поля | `number`, `typeBits` | Номер поля и слово типа |
| Для каждого поля, условно | третий int | Индекс has-bit (одиночное поле proto2) или индекс oneof (член oneof); отсутствует у repeated, packed и map полей |

Разобранные заголовки из `schema.json` 2.27.2.2: `Any` имеет `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (поля 1 `string`, 2 `bytes`); `EngineState` имеет `entries 2, repc 1` (поле 1 repeated `Any`, поле 2 одиночное сообщение).

### 3.3 Константы (слово типа)

| Константа | Значение | Применение | Уровень |
|---|---|---|---|
| Маска ординала | `typeBits & 0x3F` | ординал `FieldType` protobuf-lite | `found` |
| Флаг присутствия | `typeBits & 0x1000` | Следует третий int (индекс has-bit) | `found` |
| Член oneof | `typeBits & 0xFF` в **51..101** | Ординал = значение − **51**; третий int — индекс oneof; члены делят слот имени своего oneof | `found` |
| Обычный диапазон | ординалы 0..50 (также 0..50 с флагом `0x80` согласно комментарию в коде) | Никогда не попадает в 51..101, чем проверка oneof остаётся однозначной | `found` (комментарий); значение бита `0x80` не документировано, раздел 11 |

Таблица ординалов, используемая экстрактором:

| Ординал | Вид | Метка |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | те же скалярные виды в том же порядке, не packed | repeated |
| 35..48 | packed скалярные виды (`double` .. `sint64`) | repeated |
| 49 | список `group` | repeated |
| 50 | map | map |

### 3.4 Сопоставление с Object[] и правила именования

| Правило | Деталь | Уровень |
|---|---|---|
| Ведущие слоты | `oneofCount * 2 + hasBitsCount` слотов в начале массива пропускаются (держатели имени/case oneof, имена полей has-bit) | `found` |
| Обычное поле | Потребляет один слот `name_`; поля enum, repeated-message, oneof message/enum и map дополнительно потребляют один слот ссылки на класс | `found` |
| Имя члена oneof | Не восстанавливается: называется `<oneofName>__<number>` (например `request__19`, `result__2`); это заглушки, а не имена WhatsApp | `found` |
| Отсутствующий слот имени | Называется `field<number>`, класс получает `warn`: 82 consumer-сообщения предупреждают на поле #1, одно на поле #2 (всего 83); причина: форма хелпера, которую инлайнинг сборщика массива не разрешил | `found` (счётчик), причина `inferred` |
| Недопустимые имена Java-классов | jadx сохраняет имена вроде `1Tb` из сырого smali; экстрактор добавляет префикс `C`, чтобы protoc их принял (отсюда id вроде `C0258DAx`) | `found` |
| Открытые enum | enum в стиле proto3 не хранят верификатор, поэтому класс не восстанавливается: поле типизируется как `int32 /* open enum, class not recoverable */` (132 consumer-поля, 47 Business) | `found` |
| Имена значений enum | Имена значений, конфликтующие между enum, получают префикс (значения proto enum имеют глобальную область); enum без восстановленных значений получают синтезированное `<id>_UNSET = 0` | `found` |

### 3.5 Приёмка разбора

`decode_info` пробует две стратегии присутствия по порядку: (a) третий int только для одиночных ординалов ниже 18 с `0x1000`, (b) третий int всякий раз, когда установлен `0x1000`. Разбор принимается, только если читатель дошёл до конца строки, прочитано ровно `numEntries` полей, номера полей возрастают и лежат в `[minFieldNum, maxFieldNum]`. Результат 2.27.2.2: **0 ошибок разбора** в обеих сборках (`found`, `parse_ok` в `schema.json`).

---

## 4. Конвейер извлечения

| Шаг | Команда / инструмент | Деталь |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | Выбрать smali-файлы, упоминающие `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` или `forNumber`, за вычетом `com/google`, `org`, `androidx`, `kotlin` |
| 2 | тот же скрипт | Добавить вспомогательные классы, заполняющие массивы `Object[]` (цели `invoke-static`, возвращающие `Object[]` или принимающие `[Ljava/lang/Object;`) |
| 3 | `jadx -j 2` (`-Xmx4g`) только по этим файлам | Вывод в `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | Пишет `whatsapp.proto` и `schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | Пишет `name_map.json` и `whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | Проверка валидности (`protoc OK` для обоих выводов 2.27.2.2, повторно на загрузках из раздела 10) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Структурный diff, раздел 6 |

Подводные камни, найденные в 2.26.49.6 и сохранённые как правила (research archive `NOTE.md`, `found`):

| Симптом | Причина | Исправление |
|---|---|---|
| Имена полей сдвинуты относительно номеров (поле 2 AudioMessage названо `seconds`) | Вспомогательные классы отсутствовали на входе jadx | Включить вспомогательный smali (шаг 2) |
| Поля enum теряют класс (15 enum вместо 248) | Локальный алиас верификатора (`Internal.EnumVerifier v = X.A00;`) не инлайнится | Инлайнить алиас в экстракторе |
| Отсутствуют `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` и другие | Эти классы вызывают `new RawMessageInfo(...)` напрямую | `RawMessageInfo` должен входить в выборку |
| `protoc` отвергает id | Имя класса начинается с цифры | Префикс `C` (раздел 3.4) |
| Счётчики и diff по именам для 2.26.47.6 / 2.26.48.10 и старше не являются доказательством | Полные прогоны jadx неполны, а их имена могут быть сдвинуты | Использовать не зависящий от имён diff; переизвлечь через smali-путь |

Перепроверка на деревьях 2.27.2.2 (этот отчёт, `found`): smali-файлы вне библиотечных пакетов, упоминающие `newMessageInfo` или `RawMessageInfo`, дают **1102** (consumer) и **971** (Business), что равно числу извлечённых сообщений. Прямых мест `new-instance ... RawMessageInfo`: 4 (consumer) и 8 (Business), против 12 классов с прямым конструктором, названных для 2.26.49.6; не сведено (раздел 11).

---

## 5. Результаты 2.27.2.2

### 5.1 Счётчики

Подсчитано по файлам `schema.json` и `.proto` в `Tools/proto-extractor/research/` (`found`):

| Метрика | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| Классы сообщений | 1102 | 971 | 1087 |
| Классы хотя бы с одним полем | 1099 | 969 | 1084 |
| Поля | 5255 | 4728 | 5156 |
| optional / repeated / член oneof / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Сообщения, содержащие oneof | 45 | не подсчитано | не подсчитано |
| Крупнейший класс | `C0260DAz`, 119 полей (контейнер верхнего уровня `Message`, см. 5.4) | `C0175CTq`, 119 полей | не подсчитано |
| Объявления enum | 256 | 256 | 248 |
| Поля типа enum (с классом / открытые) | 432 (300 / 132) | 346 (299 / 47) | не подсчитано |
| Ошибки разбора | 0 | 0 | 0 |
| Размер `.proto` (деобфусцированный файл) | 9,899 строк | 8,968 строк | не подсчитано |

Размеры более ранних сборок для контекста (research archive README, `found`): 2.26.36.1 1035 сообщений / 4778 полей, 2.26.38.10 1052 / 4864; обе из полных прогонов jadx и неполны по выводу раздела 2.2.

### 5.2 Consumer и Business

| Находка | Значение | Уровень |
|---|---|---|
| Классы сообщений только в consumer (разница счётчиков) | 131 | `found` |
| Consumer-классы, чья структурная сигнатура (номер поля, вид, метка) не встречается ни в одном Business-классе | 61 | `found` (собственный повторный прогон) |
| Business-классы без consumer-эквивалента | 3 | `found` (собственный повторный прогон) |
| Содержимое 61 | Почти целиком один кластер: хост-протокол носимых устройств / умных очков (состояние call-engine, управление камерой и кодеком-аватаром, записи потоков / сообщений / контактов / передачи файлов, состояние устройства и батареи); примеры `Call`, `CallIntent`, `CameraHardware`, `D91` (звонки, чек-листы, состояния удержания), `DAD` (шарнир очков, крепление, термика), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (имена полей); роль `inferred` |
| 3 только в Business | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); формы onboarding-провайдера и списка задач | `found` (поля); роль `inferred` |

Кластер носимых устройств только для consumer совпадает с заметкой о call-engine Hera в [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) и со спариванием tethered/peripheral в [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 Значения enum в основном не восстановлены

| Факт (2.27.2.2) | Consumer | Business | Уровень |
|---|---|---|---|
| Объявления enum в сгенерированном `.proto` | 256 | 256 | `found` |
| Объявления, являющиеся только синтезированной заглушкой `<id>_UNSET = 0` | 240 | 241 | `found` |
| Объявления с настоящими значениями | 16 (389 значений в файле) | 15 | `found` |
| То же в 2.26.49.6 | 15 со значениями, 233 заглушки из 248 | | `found` |

Цифры «256 enums resolved» в research archive `NOTE.md` поэтому считают **объявления и связи** enum, а не enum со значениями. Рабочий пример: поле 4 `C0170D7k` (`CompanionEphemeralIdentity`, спаривание) типизировано как `enum Q32`, а в proto стоит `Q32_UNSET = 0`; smali `X/Q32` несёт имя константы `XWING`, а [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) фиксирует `XWING = 1`. Чтобы получить значения для enum-заглушки, прочитайте класс enum в smali apktool (строки констант плюс аргументы ординала/значения конструктора). Причина заглушек совпадает с заметкой о связке с декомпилятором в research archive README (jadx 1.5.6 рендерит protobuf enum как инициализаторы `new Enum("NAME", ord, number)`, которые парсер экстрактора `NAME(value)` / `forNumber` не читает), но этот механизм я здесь не перепроверял: `inferred`.

16 enum со значениями в consumer-файле включают `ConnectType` (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` и так далее).

### 5.4 Какие классы несут настоящие имена

`deobfuscate.py` переименовывает только классы, которые может сопоставить с WhatsApp-Web proto из Cobalt, и ни один из крупных Android-контейнеров среди них не оказался:

| Класс (2.27.2.2) | Роль | В `name_map`? |
|---|---|---|
| `C0260DAz` (119 полей) | `Message` верхнего уровня | нет |
| `PXV` (96 полей) | `SyncActionValue` (app-state, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | нет |
| `C0241DAd` (66 полей) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | нет |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | нет |
| `C0257DAw` (45 полей) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | нет |
| `C1lg`, `C28Z` | Noise `ClientHello`, детали цепочки сертификатов ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | нет |

Роли в средней колонке взяты из тематических отчётов (идентификация по набору полей и местам вызова, `inferred`, где так сказано в этих отчётах), а не из `name_map.json`.

---

## 6. Diff между сборками

### 6.1 Метод

`diff_versions.py` идентифицирует класс по набору `(номер поля, нормализованный тип, метка)`. Тип нормализуется через `re.sub(r'^(msg|enum):.*', r'\1', type)`, так что ссылки на сообщения и enum теряют свой (ротирующийся) id класса. Порядок сопоставления для каждого нового класса: идентичный набор; иначе старый класс с наибольшим сходством Жаккара, если оно не меньше 0.6 («changed»); иначе unmatched. Имена ничего не доказывают, потому что id классов ротируются от сборки к сборке. Доказательства — `found` (статика), никогда не `tested`.

### 6.2 Артефакт держателя map

Нормализация **не** покрывает map-поля: тип map-поля — `map:<holder class id>`, и id держателя ротируется, как и любой другой id (пример: `configOverrides` — это `map:Ptf` в `POb` в 2.26.49.6 и `map:QGR` в `PY5` в 2.27.2.2, с идентичными номерами полей, именами и видами). Поэтому любой класс с map-полем выпадает из «identical». Я повторно прогнал тот же алгоритм с добавлением `map` в нормализуемые виды (собственная проверка на файлах `schema.json` из research archive, `found`):

| | Consumer как выдано | Consumer с нормализацией map | Business как выдано | Business с нормализацией map |
|---|---|---|---|---|
| Identical | 1046 | **1067** | 924 | **945** |
| Changed (сходство >= 0.6) | 37 | **25** | 30 | **19** |
| Unmatched (новые или сильно изменённые) | 16 | **7** | 15 | **5** |
| Старые классы без пары | 12 | 2 | 11 | 1 |

12 из 37 строк changed и 9 из 16 строк unmatched — артефакты держателя map (все `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` и подобные). Research archive `NOTE.md` формулирует это как изменение вида ключа/значения map в нормализации экстрактора; причина, видимая в `diff_versions.py`, — id класса держателя. [WA_META_AI.md](./WA_META_AI.md) уже указывает, что добавления `configOverrides` — артефакт экстрактора.

Из оставшихся 25 строк changed 23 добавляют поля (раздел 7). Две (`D6Y`, `D7G`) ничего не добавляют: это классы с 3 полями, чья сигнатура — подмножество несвязанного 4-польного старого класса (сходство 0.75), так что строка «changed» — совпадение, а не удалённое поле.

### 6.3 Чего diff не видит

| Слепое пятно | Эффект |
|---|---|
| Переименования полей при неизменных номере и виде | Сообщается как identical |
| Смена типа внутри вида (`int32` на `int64`, один класс enum на другой) | Сообщается как identical |
| Изменения значений enum | Этот инструмент их не сравнивает; значения вообще есть только у 16 enum (5.3) |
| Класс сообщения, заменённый другим классом той же формы | Сообщается как identical |
| Удалённые поля в сопоставленном классе | Попадают в колонку «removed», только если класс всё ещё сопоставляется при 0.6 и выше |

---

## 7. Заметные дельты по темам (2.26.49.6 в 2.27.2.2)

Сначала consumer id, Business-двойник в скобках, где diff его даёт. Id — это id 2.27.2.2 и они ротируются. Номера полей, имена и виды — `found`; назначение — `inferred`, если связанный отчёт не говорит иного. Обфусцированные id сообщений ниже не несут настоящего имени в `name_map`, если не сказано иное.

| Тема | Id класса (Business) | Дельта | Отчёт |
|---|---|---|---|
| App-state sync | `PXV` (`C0375F1n`), `SyncActionValue` | Новые поля **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Уровень TEE-кластера | `PWE` (`a28`) | Поле **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Расписание ярлыка | `D9D` (`F1J`), unmatched как новый | 6 полей: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Миграция каналов | `C0171D7l` (`C0354F0s`) | Поле **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Спаривание, постквантовое | `C0170D7k` (`C0351F0p`) идентичность companion | Поле **4** `offeredSuite` (enum `Q32`, значение `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Спаривание, постквантовое | `PWQ` (`C0352F0q`) идентичность primary | Поле **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Спаривание, постквантовое | `D6Y` первое сообщение; `C0400PVd` (`Ui9`) unmatched | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: поля **16** `primaryEphemeralIdentity` и **17** `shortcakeMessage2` (bytes), не упоминаются ни одним другим классом схемы | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Noise handshake | `C1lg` (`C1l6`) `ClientHello` | Поле **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Цепочка сертификатов Noise | `C28Z` (`C27j`) | Поля **6** `altKey` (bytes), **8** `certificateProfile` (enum, 7 значений с именами `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65`, значения восстановлены) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / бот | `C0257DAw` (`C0172CTn`) `BotMetadata` | Поля **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / бот | `D83` (`CRV`), достижим через поле 20 `requestWelcomeMessageMetadata` класса `C0259DAy` | Поле **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / запрос private processing | `C0477PYc` (`C0461Ujp`) TEE-запрос чата | Поле **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / ответ private processing | `C0479PYe` (`C0463Ujr`) общие метаданные ответа | Поля **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `C0488PYn` (`C0471Ujz`) | Поле **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `PYU` (`C0453Ujh`), член запроса 19 конверта `C0489PYo` | Вырос с 3 полей (`userJid`, `labyrinthReadBundle`, `userRootKey`, старый `SaG`) до 6: новые **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | нигде больше не описано; только имена полей |
| TEE / private processing | `C0557Xvz` (`a31`), упоминается как `indexStatus` в `PY4` | 20-польный статус индекса: enum `status`, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (в Business-копии поле 1 названо `field1`) | нигде больше не описано; только имена полей |
| Сообщения / история | `C0241DAd` (`C0374F1m`) `Conversation` | Поле **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Сообщения | `PXT` (`C0440Uiu`) 36-польная запись сообщения | Поля **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | нигде больше не описано |
| Запланированный статус | `V7E` (`KOL`), unmatched как новый | 7 полей (`content` — контейнер `Message`, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); локальный дисковый payload запланированных постов статуса, не payload станзы | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Ответы tethered peripheral | `PXH` (`C0480a2i`) | Поле **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Хост носимых устройств (только consumer) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** и `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Хост носимых устройств / peripheral | `PWM` unmatched; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` unmatched | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` поле **3** `sortOrder` (enum); `C0448PWz` поле **7** `isGroup`; `C0415PVs`: `threadId`, oneof result (`PXL` или enum) | нигде больше не описано |
| Coexistence / правка агентом | `C28Y` (`C27i`) | Поле **6** `sentByAgentPairingId` (string) | нигде больше не описано |
| Добавления enum (наборы значений) | 25-значный `AssociationType` (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | нигде больше не описано |
| Добавления enum (наборы значений) | 45-значный enum платформ (`C1bP`, по форме как companion `PlatformType`) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Добавления enum (наборы значений) | 7-значный `C1lo` (профиль сертификата) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; аналога со значениями в 2.26.49.6 нет | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

Строки enum получены моим собственным сравнением наборов имён значений 16 enum со значениями (Жаккар 0.96, 0.93 и 0.00 относительно лучшего старого enum); все прочие изменения enum невидимы (5.3). Business показывает те же не-map дельты в классах, для которых указан Business id; строки без него (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) не имеют изменённого Business-двойника, что соответствует блоку носимых устройств только для consumer из раздела 5.2 (у `D6Y` и `D7G` есть Business-двойники, которые diff перечисляет без сопоставления имён, здесь не назначены).

---

## 8. Использование name_map.json

### 8.1 Структура

`name_map.json` имеет три ключа: `message_map` (`{obfuscatedId: realName}`), `enum_map` (то же для enum) и `detail` (`{obfuscatedId: {real, qualified, method}}`). Ключом служит тот id, который показывает экстрактор, включая id, которые jadx оставил читаемыми (`EngineState`, `Device`, `Call`).

| Статистика (2.27.2.2) | Consumer | Business |
|---|---|---|
| Записи сообщений / различные настоящие имена | 459 / 399 | 449 / 398 |
| Записи enum / различные настоящие имена | 150 / 139 | 150 / 139 |
| Метод сопоставления (сообщения) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Настоящие имена, назначенные более чем одному классу (имена / классы) | 38 / 98 | 35 / 86 |
| Поля в сопоставленных классах сообщений | 1583 из 5255 (30%) | 1559 из 4728 (33%) |

Значение методов (research archive README): `field-names` — точное совпадение сигнатуры имён полей с имеющим настоящие имена proto из Cobalt; `combined` добавляет структурный отпечаток; `structural` — только `(number, type category, label)` (сообщения) или Жаккар по именам значений не менее 0.6 (enum).

### 8.2 Рецепты

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Разрешайте id в новой сборке по форме, а не по имени: возьмите набор полей `(number, name, type kind)` старого класса из старого `schema.json` и найдите в новом `schema.json` класс с тем же набором; `diff_versions.py` делает именно это в масштабе. Имена классов никогда не переносятся.

### 8.3 Подводные камни

| Подводный камень | Доказательство | Правило |
|---|---|---|
| Одно настоящее имя на нескольких классах | `URLMetadata` на 7 consumer-классах (все с 1 полем, в основном `structural`); `ADVSignedDeviceIdentity` на 4 (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` на `C0411PVo`, `V7C`, `C0469PXu` (наборы полей `musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields`, явно разные роли) | Верен не более чем один класс на настоящее имя. Считайте имена на крошечных классах `unknown`, а не совпадением, если только `method` не `field-names` и у класса нет нескольких характерных имён |
| Ложное структурное совпадение | `EngineState` отображается в `UnCountedAssociatedMessageListWithMessageBytes`, хотя jadx сохранил читаемое имя `EngineState` | Предпочитать читаемое имя класса, если экстрактор его сохранил |
| Возраст Cobalt | Эталон — WhatsApp-Web proto, вендоренный из Cobalt (MIT); Android несёт примерно на 40% больше внутренних сообщений, чем Web (README, 2.26.36.1), а крупнейшие Android-контейнеры не сопоставлены (5.4) | Отсутствующее имя означает «нет в эталоне», а не «не существует» |
| Имена не версии | Настоящие имена стабильны между сборками, id — нет | Цитируйте id с тегом версии, никогда не выдавайте старый id за текущий |

---

## 9. Воспроизведение и перепроверка

| Задача | Как |
|---|---|
| Переизвлечь сборку | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (нужны `jadx` и `protoc`); входы 2.27.2.2: `WA-APK-BETA/2.27.2.2/apktool-base` и `2.27.2.2-business/apktool-base` |
| Сравнить две сборки | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; добавьте `map` в нормализующее регулярное выражение для исправления держателя map (6.2) |
| Проверить число классов | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` за вычетом библиотечных путей (5.4 этого отчёта: 1102 и 971) |
| Прочитать значения enum | Откройте smali enum, названный в `enum:<id>` поля, и прочитайте строки констант и ординалы (5.3) |
| Валидировать | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

Исследовательские каталоги research archive для 2.27.2.2: `Tools/proto-extractor/research/2.27.2.2/` (consumer) и `.../2.27.2.2-business/` (Business). `NOTE.md` и `diff-from-2.26.49.6.md` лежат в каталоге consumer, `diff-from-2.26.49.5-business.md` — в каталоге Business. Каталоги до 2.26.48.10 получены полными прогонами jadx и неполны (2.2).

---

## 10. Загрузки

Оба файла — собственная реконструкция этого проекта, **не файлы Meta и не официальная схема**. Каждый начинается с комментария-заголовка, который это говорит. Это `whatsapp-deobfuscated.proto` из research archive для 2.27.2.2 с добавленным в начало заголовком; `protoc` принимает оба.

| Файл | Сборка | Сообщения / enum | Строки |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | consumer `com.whatsapp` | 1102 / 256 | 9,910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8,979 |

Чего ожидать при чтении:

| Элемент | Правило чтения |
|---|---|
| Id типов вроде `C0260DAz` | Обфусцированные id классов 2.27.2.2, действительны только для этой сборки |
| Переименованные типы | `inferred` (раздел 8); проверяйте дубликаты |
| Имена `fieldN` и `<group>__<number>` | Заглушки, а не имена WhatsApp (3.4) |
| enum `<id>_UNSET = 0` | Enum-заглушки без значений (5.3) |
| `int32 /* open enum */` | Открытый enum, класс неизвестен (3.4) |
| `syntax = "proto2"` | Присутствие и метки как прочитаны из сборки |

---

## 11. Заметки / ограничения

Весь анализ статический (smali apktool, jadx по выбранному smali, вывод экстрактора из research archive). Ничего не проверено на живом сервере, трафик не перехватывался, и ни одно поле в этом отчёте не `tested`; читает или пишет ли клиент то или иное новое поле — вне этой страницы и указано, где известно, в связанных тематических отчётах.

Здесь не перепроверено: само извлечение (я не перезапускал `extract_from_smali.sh`); я пересчитал классы, поля, метки, enum и статистику name-map по выходным файлам research archive, повторно прогрепал счётчики классов в smali (5.4), повторно прогнал алгоритм diff с нормализацией map (6.2) и заново вычислил сравнения наборов значений enum и consumer-против-Business.

| # | Неизвестный или непроверенный пункт | Уровень |
|---|---|---|
| 1 | Почему полный прогон jadx теряет около 390 из примерно 1075 protobuf-классов (и почему комментарий скрипта говорит о примерно 1130) | `unknown` |
| 2 | Механизм 240 enum-заглушек без значений; объяснение через рендеринг enum в jadx взято из research archive README и не перепроверено | `inferred` |
| 3 | Конкретные классы enum у 132 consumer / 47 Business полей с открытыми enum | `unknown` |
| 4 | Настоящие имена 83 / 84 слотов `fieldN` и всех членов oneof (`<group>__<number>`) | `unknown` |
| 5 | Какой класс владеет настоящим именем, которое `name_map` даёт нескольким классам (38 имён в consumer) | `unknown` |
| 6 | Настоящие имена несопоставленных крупных контейнеров (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`): взяты из тематических отчётов, не из `name_map` | `inferred` |
| 7 | Возраст вендоренного эталонного proto Cobalt | `unknown` |
| 8 | 2 старых consumer- и 1 старый Business-класс, оставшиеся без пары после diff с нормализацией map, не исследовались | `unknown` |
| 9 | Прямые конструкторы `RawMessageInfo`: найдено 4 и 8 мест, 12 классов названы для 2.26.49.6; не сведено | `unknown` |
| 10 | Значение бита `0x80` и других флагов слова типа, которые экстрактор игнорирует (декодируются только `0x3F`, `0x1000` и диапазон oneof 51..101) | `unknown` |
| 11 | Назначение unmatched или новых классов `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, полей альбома `PXT`, id спаривания агента `C28Y` (имена полей `found`, роли inferred или открыты) | `inferred` / `unknown` |
| 12 | Новый ли `D6Y` или реструктурирован: класса 2.26.49.6 с такой формой нет, старая форма неизвестна | `unknown` |
| 13 | Переименования полей, смены типа того же вида и изменения значений enum между сборками (невидимы для diff, 6.3) | `unknown` |
| 14 | Исследовательские каталоги 2.26.38.10 – 2.26.48.10: изменились бы они при переизвлечении через smali-путь; старых APK и декомпиляций локально нет | `unknown` |
| 15 | Business-специфичные дельты сверх трёх классов только для Business (5.2): Business-diff показывает те же не-map изменения, что и consumer, прочие различия не исследовались | `unknown` |

Правила версий: счётчики и дельты — 2.27.2.2 против 2.26.49.6 (consumer) и 2.26.49.5 (Business); обфусцированные id в разделе 7 — id 2.27.2.2, а «старые» id в research archive-файлах diff — id 2.26.49.6 / 2.26.49.5. `Q32` и `XWING` — enum спаривания, перепроверенный в [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) на 2.27.2.2.
