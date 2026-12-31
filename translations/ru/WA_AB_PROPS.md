<!-- src-sha1: ad99ee8b8b8867ef5b5eff9fa1432369bea49056 -->
# WhatsApp AB Props — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Область:** AB props / feature flags на Android: числовые id флагов и типизированные таблицы значений по умолчанию, типизированные ридеры и опции чтения, слой MobileConfig (Stable IDs, типы unit, `params_map_v4_u*`, `MetaConfigFetchMutation`), IQ синхронизации props (`xmlns="abt"`: hash, refresh, refresh_id, delta, expo-ключи, веса сэмплирования), props уровня группы, props до регистрации, локальные (офлайн) эксперименты, хранение на устройстве, логирование exposure, пути override и отладки, связь с id флагов из других отчётов, каталог флагов по областям, сравнение с Baileys

---

## 1. Что это (технически)

AB props — это управляемые сервером feature flags клиента. Каждый флаг идентифицируется только числовым **config code** (например, `20548`); имён флагов в APK нет. Клиент поставляется с типизированной таблицей значений по умолчанию для каждого кода, запрашивает у сервера переопределения через IQ, сохраняет ответ в SharedPreferences и читает его через один абстрактный класс-ридер. Рядом работает второй, производный от Meta слой (MobileConfig), который может стать источником истины. Все утверждения получены статическим анализом декомпилированного APK; в сети ничего не перехватывалось. Уровни: **found** = прочитано в коде или данных, **inferred** = выведено, **unknown** = не выяснено. Обфусцированные имена зависят от сборки. Id из 2.26.41.6 заново определены в 2.27.2.2 по строкам, именам полей и константам там, где в таблице указан id 2.27.2.2; id, показанные только с меткой 2.26.41.6, заново не определялись и сохранены как дескрипторы старой сборки. Текст, цитирующий id `C...`, использует id из 2.26.41.6; карта id приведена в 1 и 15.2.

| Слой | Имя в 2.26.41.6 | Имя в 2.27.2.2 (consumer) | Роль |
|------|-----------------|---------------------------|------|
| Базовый ридер | `C00D` (abstract) | `X/07T` (abstract) | типизированные аксессоры, кэши, exposure, переключатель MobileConfig |
| Основное хранилище | `C08J` (`extends C00D`, prefs `ab-props`) | `X/07U` (`extends X/07T`; Business `X/07H`) | содержит пять карт значений по умолчанию, читает все обычные флаги |
| Хранилище pre-chatd | `C0D9` (prefs `ab-prechatd-props`) | `X/0CI` (`extends X/07T`, лог `ABPreChatdProps`) | флаги, получаемые по HTTP до подключения аккаунта |
| Приватное хранилище | `C0ER` (prefs `ab-private-abprop`) | `X/0Dh` (`extends X/07T`) | значения локальных экспериментов |
| Опции чтения | `C00F` (`AbPropsOptions`) | `X/09y` | режим exposure + закрепление первого доступа |
| Типизированные дескрипторы | `C054909t` ABPropBoolean, `C055109v` ABPropInt, `C1OT` ABPropFloat, `C055009u` ABPropString, `C055209w` ABPropJson | `X/09d` bool, `X/09f` int, `X/1Ek` float, `X/09e` string, `X/09g` JSON | id + значение по умолчанию в точке вызова |
| Менеджер синхронизации | `C0D2` (`ABPropsManager`) | `X/0CC` | хранение, hash, refresh, backup, обновление pre-chatd |
| Запрос / ответ | `C27646BzW` (запрос), `C28894Cgv` (ответ + ошибка) | `X/NZx` (запрос), `X/OYK` (ответ + ошибка; лог `AbPropProtocolHelper/onReceiveABProps`) | `<iq xmlns="abt">` |
| Триггер | ветка default в `RunnableC48591z1` (лог `MessageHandler/maybeGetNewAbProps`), `C1S0` — обработчик `<... abprops/>` | `X/2Ha` (лог `MessageHandler/maybeGetNewAbProps`), `X/18M` (Business `X/17x`, обработчик дочернего элемента `abprops`) | когда отправляется fetch |
| Props групп | `C41861nA` (`GroupAbPropsManager`), `C502324k` (триггер), `C28900Ch1` (ответ) | `X/21R` (`GroupAbPropsManager`), `X/3x2` (гейт fetch, лог `GroupAbProps/fetchSkip`), `X/CdJ` (запрос/ответ, `_lastRefreshHash`), `X/CPd` (ошибки клиента) | значения по группам |
| MobileConfig | `C053409d` (фабрика), `C054709r` (`InterfaceC054609q`), `C06510El` (таблица Stable ID), `C34081Wt` / `C34091Wu` (типизированные лямбды), `C06460Eg`, `C053809h` (таблица overrides), `CQN` + `C29448CqB` (fetcher), `C41251mA` (координатор fetch) | `X/08h` (фабрика, `mc_overrides.json`), `X/0E0` (таблица Stable ID), `X/095` / `X/090` / `X/091` (контекст, таблица overrides, читатель файла overrides), `X/1qN` (fetcher), `X/1qK` (координатор fetch `MobileConfigFetchCoordinatorImpl`), `X/2Ha` (`onAbPropsFetch`) | движок на нативной основе, MEX fetch; типизированные лямбды, `C06460Eg` и `C054709r` заново не определялись |
| Exposure | `C42831om`, `BxP`, `C27952CBv`, событие WAM `C44051qo` (5504) | класс события WAM `X/28u` (5504); `C42831om`, `BxP`, `C27952CBv` заново не определялись | ключи exposure |
| Offline AB | `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `ConfigVariable` | `X/Nta` (лог `abprops-offline-assigned-after-registration-verified`), `X/Nwc` (строки офлайн-exposure), `X/NZZ` (карта информации о пользователе); остальные классы заново не определялись | локальное назначение экспериментов |
| Наблюдатели | `C0NE` (3 колбэка), 46 реализаций, например `CY8` | `X/0Hj` (4 колбэка), 76 реализаций (количество по grep), например `X/EfM` | реакция на изменённые значения |

Ключевые моменты:

- Пространство id флагов — единое числовое пространство (максимальный id **47771** (изменено в 2.27.2.2: было 39140), 24 599 id со значением по умолчанию (было 21 424)). `C05Z.A00(n)`, `C1XG.A0I(n)`, целые типы IQ и id WAM — другие числовые пространства (раздел 13).
- Имена до клиента не доходят. Их нет ни в таблицах значений по умолчанию, ни в ответе синхронизации (только `config_code`), ни в ресурсах.
- Есть три параллельных пути синхронизации: `abt` IQ (уровень пользователя), `abt` IQ с `group=` (уровень группы) и MEX fetch MobileConfig (раздел 4). 2.27.2.2: у стороны MobileConfig больше операций fetch, чем названа здесь (3.3).

---

## 2. Модель флагов

### 2.1 Типы и таблицы значений по умолчанию (found, `C08J`; 2.27.2.2: `X/07U`)

Пять неизменяемых карт строятся в конструкторе `C08J` (`buildKeepingLast`, поэтому дублирующиеся put в декомпилированном коде безвредны). Количества — уникальные id на карту. Столбцы 2.26.41.6 — старые id и количества; столбцы 2.27.2.2 пересчитаны проходом с отслеживанием регистров по `X/07U` (bool 19 404, `true` 1 614, диапазон кодов 15..47771, всего 24 599, found; количества int / string / JSON / float взяты из research archive, `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`):

| Тип | Карта (2.27.2.2) | Аксессоры в `C00D` / `X/07T` (2.27.2.2) | Id 2.26.41.6 | Id 2.27.2.2 | Пример |
|-----|------------------|------------------------------------------|--------------|-------------|--------|
| bool | `A1A()` / `A1O()` | `A15(id)`, `A18(ABPropBoolean)`, `A0E(...)` / `A1J(id)`, `A1M(09d)`, `A1K(09y, id)` | 16 668 (1 237 по умолчанию `true`) | 19 404 (1 614 по умолчанию `true`) | `9667` true |
| int | `A1C()` / `A1Q()` | `A0b(id)`, `A0f(ABPropInt)`, `A02(...)` / `A0n(id)`, `A0r(09f)`, `A0o(09y, id)` | 3 530 | 3 898 | `996` 604800 |
| float | `A1B()` / `A1P()` | `A0Z(id)`, `A0a(ABPropFloat)`, `A00(...)` / `A0l(id)`, `A0m(1Ek)` | 177 | 184 | `31535` 0.0 |
| string | `A1E()` / `A1S()` | `A0j(id)`, `A0n(ABPropString)`, `A08(...)` / `A0v(id)`, `A10(09e)`, `A0y(09y, id)` | 867 | 929 | `34350` regex |
| JSON | `A1D()` / `A1R()` | `A0p(id)`, `A0r(ABPropJson)`, `A09(...)` / `A13(id)`, `A15(09g)`, `A14(09y, id)` | 182 | 184 | `21995` `{}` |

Ни один id не присутствует в двух картах (2.27.2.2: перепроверено, пять карт `X/07U` не пересекаются). Статические литеральные чтения (`A15(n)`, `A0b(n)`, `A0j(n)`, `A0Z(n)`, `A0p(n)`): 16 355 мест вызова в `p000X` и `com` в 2.26.41.6; чтения через дескрипторы идут сверх этого (места создания: 492 ABPropBoolean, 482 из них различных, 259 ABPropInt, 30 ABPropFloat, 66 ABPropString, 12 ABPropJson). 2.27.2.2 (found, обход research archive плюс собственный `rg`): 14 308 мест вызова аксессоров с константным кодом по 6 840 кодам; прямые места конструкторов: 907 `09d`, 244 `09f`, 130 `09e`, 21 `09g`, 49 `1Ek`, плюс вызовы статических фабрик (например, 2 100 `09d` через одну фабрику `(IZ)`, 985 через `(IZZ)`); research archive насчитывает 5 418 дескрипторов по 4 691 различному коду. Две сборки считались разными проходами; итоги не являются сравнением «как есть». 13 141 код по умолчанию не имеет ни константной ссылки, ни дескриптора в этой сборке (отсутствие — `unknown`, а не «не используется»). Business `X/07H` идентичен consumer по значениям: те же 24 599 кодов, 0 отличающихся значений по умолчанию (research archive, found).

Разрешение значения по умолчанию (found, `C00D.A0D`, `A01`):

| Шаг | Правило |
|-----|---------|
| 1 | значение, кэшированное в памяти для этого процесса |
| 2 | сохранённое серверное значение в prefs `ab-props` под ключом `String.valueOf(id)` |
| 3 | значение по умолчанию из карты типа данного id |
| 4 | значение по умолчанию дескриптора ABPropX в точке вызова (только если в карте нет записи) |
| 5 | ничего: `IllegalArgumentException("Unknown BooleanField: <id>")` (int: `Unknown IntField`) |

Для всех 482 различных дескрипторов ABPropBoolean id есть в карте, а production-значение по умолчанию дескриптора равно значению по умолчанию в карте. `debugDefaultValue` у ABPropBoolean отличается от production-значения у 182 из них, но нигде не читается, кроме `equals` / `hashCode` / `toString` (smali: поле `A02` упоминается только внутри `09t`; аксессоры используют только id и production-значение). В этой сборке оно не влияет на выполнение.

2.27.2.2 (found): то же самое. `rg` по всем `smali*` находит 0 чтений поля `A02` вне собственного класса дескриптора для всех пяти классов дескрипторов (`X/09d`, `09f`, `09e`, `09g`, `1Ek`); аксессоры (`A1L` / `A1M` / `A1N`) используют только production-значение по умолчанию (`A01`). Research archive насчитывает 1 108 props, у которых debug-значение дескриптора отличается от поставляемого значения по умолчанию (1 033 bool false -> true, 6 bool true -> false, 58 int, 9 string, 2 JSON; 1 106 из них с кодом >= 25 000); цифра 2.26.41.6 (182) получена только по 482 различным дескрипторам ABPropBoolean, то есть на другой базе. Влияния на выполнение по-прежнему нет; переключателя по типу сборки на этом пути нет.

### 2.2 Разбор значения при сохранении (found, `C0D2.A00`; 2.27.2.2: `X/0CC.A01`, те же пять типизированных веток через `A1O()` / `A1Q()` / `A1P()` / `A1S()` / `A1R()`, то же отклонение `ABPropsManager/invalid format for config; configCode=`)

| Карта id | Хранится как | Разбор |
|----------|--------------|--------|
| bool | `putBoolean` | `Integer.parseInt(config_value) != 0` (формат в сети `"1"` / `"0"`) |
| int | `putInt` | `Integer.parseInt` |
| float | `putFloat` | `Float.parseFloat` |
| string | `putString` | как есть |
| JSON | `putString` | проверяется через `new JSONObject(...)`; при ошибке логируется `ABPropsManager/invalid format for config; configCode=...`, prop не сохраняется |
| id нет ни в одной карте | `putString` | сохраняется как строка; типизированное чтение такого id не имеет значения по умолчанию и бросает исключение (2.1 шаг 5) |

В отличие от таблицы WA Web (неизвестные коды отбрасываются), Android сохраняет неизвестные коды как строки (found).

### 2.3 Опции чтения (found, `C00F` = `AbPropsOptions`; 2.27.2.2: `X/09y`, константы `A03` / `A02` / `A06` / `A05` / `A04` с теми же парами режим exposure / first-access, found; три строки режимов `WITHOUT_EXPOSURE_LOGGING`, `WITH_EXPOSURE_LOGGING`, `WITH_URGENT_EXPOSURE_LOGGING` по-прежнему в `X/09y.toString`; хранилище pre-chatd `X/0CI` по-прежнему возвращает `A04`, когда флаг **24317** включён, иначе `A03`)

| Константа | exposureOptions | firstAccessValue | Применение |
|-----------|-----------------|------------------|------------|
| `A03` | WITH_EXPOSURE_LOGGING (1) | false | по умолчанию для всех обычных чтений (`A15`, `A0b`, ...) |
| `A02` | WITH_EXPOSURE_LOGGING | true | `A19(...)`, `A16`, чтения при начальной загрузке MobileConfig |
| `A06` / `A05` | WITHOUT_EXPOSURE_LOGGING (0) | false / true | `A00()` выводит их |
| `A04` | WITH_URGENT_EXPOSURE_LOGGING (2) | false | хранилище pre-chatd, когда флаг **24317** включён |

`firstAccessValue = true` закрепляет первое прочитанное в процессе значение в `C00D.A07` (ConcurrentHashMap); последующие чтения этого id возвращают закреплённое значение даже после синхронизации (found, `C00D.A0D`, `A0i`). Обычные чтения используют кэш `A0P`, который `A0s()` очищает после каждой синхронизации.

### 2.4 Путь чтения и источник истины (found, `C00D.A07` smali; названия переключателей выведены из использования)

```
read(id)
  ├─ A14() true  (A0E && A0b && !A0S)  and A08 set  and MobileConfig context present
  │      └─► MobileConfig value via C34081Wt/C34091Wu  (Stable ID lookup, C054709r.B6F)
  └─ else
         ├─ legacy value: cache A0P ► prefs "ab-props" ► default map
         └─ if A0E && A0G (shadow): also read MobileConfig and compare (A0C)
```

| Поле | Источник | Значение (inferred) |
|------|----------|---------------------|
| `A0F` | pref `23048` (bool), только `C08J` | MobileConfig инициализирован для этого аккаунта |
| `A0E` | `A0F` или pref `27668` (int) > 0 | MobileConfig активен (только `C08J`; false для `C0D9`, `C0ER`) |
| `A0b` | pref `24896` | MobileConfig — источник истины |
| `A0S` | pref `25403`, перечитывается в `A0s()` | override обратно на legacy-путь |
| `A0G` | pref `22646` | shadow-сравнение включено |
| `A0c` | pref `38895` == 1 | кэш на чтение `A0d` для значений MobileConfig |
| `A08` | AtomicBoolean, устанавливается в `C054709r.BN4` (инициализация MobileConfig) | MobileConfig готов; только тогда выбирается путь MobileConfig (found); в конструкторе сбрасывается в false |

Все шесть сами являются AB props, читаются прямо из файла prefs при конструировании (found). Shadow-режим строит запись сравнения `N25` и отправляет событие field-stats (`C56612Vl`, значение `mobile_config_inconsistent_value`) с сэмплированием 1 из флага **22647** (по умолчанию 10) (found). Когда источником является MobileConfig, а у id нет Stable ID, типизированная лямбда возвращает `false` / `0` / `""` с источником значения `INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`, а не значение из карты по умолчанию (found в `C34081Wt`; влияние на 70 id, имеющих только значение по умолчанию, inferred).

**2.27.2.2 (found, `X/07T.<init>` и `A1I()`):** логика переключения не изменилась по форме; поля переименованы, часть входных данных переехала.

| Поле 2.26.41.6 | Поле 2.27.2.2 | Источник в 2.27.2.2 |
|----------------|---------------|---------------------|
| `A0F` | `A0H` | pref `23048` (bool), только когда хранилище — `X/07U` |
| `A0E` | `A0F` | `A0H` или pref `27668` (int) > 0, только для `X/07U` (false для `X/0CI`, `X/0Dh`) |
| `A0b` | `A0h` | pref `24896` |
| `A0S` | `A0W` (AtomicBoolean) | pref `25403`, перечитывается в `A16()` |
| `A0G` | `A0I` | pref `22646` (shadow-сравнение, тег лога `WAMCShadowTestingLogger`) |
| `A0c` | `A0i` | pref `38895` == 1 |

`A1I()` = `A0F && A0h && !A0W` (чтение smali), то же условие, что у `A14()` выше. В 2.27.2.2 в конструкторе также читаются, а в тексте 2.26.41.6 отсутствуют: int `42418` / `42419` (поля `A01` / `A00`, только `X/07U`), bool `43759` (`A0J`), `46322` (`A0K`, по умолчанию `true` в карте), `42714` (`A0E`), `46642` (`A0G`); значение unknown. `A08` таблицы 2.26.41.6 (MobileConfig готов) заново не определялся; в конструкторе теперь два AtomicBoolean `A0A` / `A0B` помимо `A0W`.

---

## 3. Слой MobileConfig

### 3.1 Stable IDs (found, `C06510El.A0J`; 2.27.2.2: `X/0E0.A00`)

`long[39141]`, индексируется config code, 21 380 ненулевых записей. `C054709r.B6F(id)` возвращает запись (0 = нет). 21 354 id есть и в картах значений по умолчанию, и в этой таблице; 70 id только в значениях по умолчанию, 26 только в Stable ID.

**2.27.2.2 (found, разобрано по заполнениям `aput-wide` в `X/0E0`; массив выделен с `0xba9c`):** `long[47772]`, 24 609 ненулевых записей (идентично в Business, research archive). 24 599 id есть и в картах значений по умолчанию, и в этой таблице; **0 только в значениях по умолчанию** (было 70), **10 только в Stable ID** (было 26): 27792 (string/JSON), 27802 (int), 27957, 29077, 29774, 31360, 33000, 33045, 35211, 38041 (bool; 35211 — id GROUP без записи по умолчанию, 33000 несёт бит bool-true). Раскладка полей ниже перепроверена на всех 24 609 записях и сохраняется: тип значения 1 bool 19 412, 2 int 3 899, 3 string или JSON 1 114, 4 float 184 (расхождений с картами значений по умолчанию нет); тип unit 1 SESSIONLESS 671, 2 SESSIONBASED 23 905, 6 GROUP 33; индекс конфигурации `0..23904`, уникален (23 905 значений); биты 60-63 равны `2` у 1 615 записей (все 1 614 id с true по умолчанию плюс 33000). Поэтому эффект «70 id только со значением по умолчанию» (3.1 / 2.4) в этой сборке больше не применим.

| Биты | Поле | Свидетельство |
|------|------|---------------|
| 0-15 | индекс слота | `C053809h.A00`: `j & 65535`; значение inferred |
| 32-47 | индекс конфигурации, `0..20780` (2.27.2.2: `0..23904`), по одному на запись в порядке id | `C06460Eg.A00`: `(j >>> 32) & 65535`, `C053409d.A08(int)` (имена: 2.26.41.6; раскладка бит перепроверена на таблице 2.27.2.2, не на ридерах) |
| 48-53 | тип значения: 1 bool, 2 int, 3 string или JSON, 4 float | перекрёстная сверка с картами значений по умолчанию, без исключений (2.27.2.2: повторный прогон, 0 расхождений) |
| 54-59 | тип unit: 1 SESSIONLESS (564 id), 2 SESSIONBASED (20 781), 6 GROUP (35) | перекрёстная сверка; раздел 3.2. 2.27.2.2: 671 / 23 905 / 33 |
| 60-63 | значение `2` тогда и только тогда, когда bool по умолчанию `true` | 1 231 из 1 231 id; 6 id с true по умолчанию не имеют Stable ID. 2.27.2.2: 1 614 из 1 614 id с true по умолчанию, плюс только-Stable-ID 33000 |

### 3.2 Типы unit и `params_map_v4_u*` (found; значения 2.27.2.2 в таблице и ниже)

`assets/params_map_v4_u<N>.txt` загружается `N3E`, где `N` = тип unit MobileConfig (`AbstractC24817AmY.A00`): 0 NULL_VALUE, 1 SESSIONLESS, 2 SESSIONBASED, 3 PAGEID, 4 ADMINID, 6 GROUP, 7 FAMILY_DEVICE_ID, 8 FRLID, 9 AD_ACCOUNT_ID, 10 WEARABLE_DEVICE_OWNER_ID (2.27.2.2: переключатель имён типов unit в `X/08h` добавляет 12 GUEST_ID; 5 и 11 не являются типами unit, `%d is not a MobileConfigUnitType`). Суффикс — тип unit, а не ширина значения. Нативная библиотека содержит ту же строку формата `params_map_v4_u%d.txt` (`libmobileconfig-jni.so`).

| Файл | Unit | Записей | Ключ версии | Id внутри диапазона кодов WA |
|------|------|---------|-------------|------------------------------|
| `u1` | SESSIONLESS (доступен до входа) | 575 (2.27.2.2: 684) | 565 (672) | 564 (671) |
| `u2` | SESSIONBASED | 20 844 (23 988) | 20785 (23914) | 20 781 (23 905) |
| `u4` | ADMINID | 72 (79) | 2 (2) | 0 (id 112607..121623, тот же диапазон в 2.27.2.2) |
| `u6` | GROUP | 35 (33) | 35 (33) | 35 (33) |
| `u12` (новый в 2.27.2.2) | GUEST_ID | 11 | 1 | 0 (все 11 записей несут код 123447) |

Значения в скобках — 2.27.2.2, разобраны из `assets/params_map_v4_u*.txt` (found). Заголовок — 30 байт полей u16, затем 32-символьный hash; количество записей = (размер файла - заголовок) / 8 и совпадает с полем заголовка 5; ключ версии — поле заголовка 4.

Запись (8 байт, два little-endian u32, раскладка заголовка как в файле: magic `v4`, проверка `0x7fff`, ключ версии, количество, 32-символьный hash):

| Поле | Находка |
|------|---------|
| `int2 >> 12` | config code WA: для `u1`/`u2`/`u6` совпадает с таблицей Stable-ID (564 / 20 781 / 35 совпадений; 2.27.2.2: 671 / 23 905 / 33 совпадений, каждый код в диапазоне найден) и картами значений по умолчанию; младшие 12 бит равны 0 у всех записей, кроме нескольких (2.27.2.2: 12 в `u1`, 76 в `u2`, 77 из 79 в `u4`, 10 из 11 в `u12`) |
| младшие 16 бит `int1` | маска типа значения: `0x881` bool, `0x1001` int, `0x1801` string/JSON, `0x2001` float (`u2`); бит 15 установлен ровно для bool по умолчанию `true` (25 + 1 206 = 1 231; 2.27.2.2: 41 в `u1` + 1 574 в диапазоне в `u2` = 1 615 = 1 614 true по умолчанию + только-Stable-ID 33000). 2.27.2.2: маски `u1` несут дополнительный бит 10 (`0xc81` bool, `0x1401` int, `0x1c01` string/JSON, `0x2401` float, `0x8c81` bool true) |
| `int1 >> 16` | сквозной номер слота (inferred) |
| id `u4` | вне диапазона кодов WA; назначение unknown |

Младшие 9 бит `int1` равны только 1 или 129; это не id параметра.

35 id GROUP (found, 2.26.41.6): 18205, 23245, 23246, 23397, 23398, 24075, 26013, 26269, 26270, 26862, 27009, 27025, 27247, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 33673, 34075, 34277, 34333, 35211, 35227, 35639, 35772, 36156, 36504, 36505, 37523, 37524, 38082, 38083. Изменено в 2.27.2.2 (found, `params_map_v4_u6.txt` и `X/0E0`): 33 id; **23397, 26269 и 26270 исчезли** (нет ни значения по умолчанию, ни Stable ID), **46220** новый (int, по умолчанию 1); остальные 32 id без изменений. У 35211 есть Stable ID GROUP, но нет записи по умолчанию (только Stable ID, bool). Флаг **18205** читается по группам в `GroupAbPropsManager` (раздел 4.7).

### 3.3 MobileConfig fetch через MEX (found, `CQN`, `C29448CqB`; 2.27.2.2: `X/1qN`, `X/HB8`, `X/Ok0`)

MEX-мутация `MetaConfigFetchMutation`, схема `whatsapp-android-www`, doc_id **28207206725568030** (2.27.2.2: без изменений, тот же doc_id в файлах persisted-id 2.26.49.6 и 2.27.2.2, research archive), корневое поле `xwa2_mobile_config_fetch` (изменено в 2.27.2.2: `X/HB8` строит запрос с именем `MetaConfigFetchMutation` и корневым полем `xwa_wa_meta_config_fetch`; строки `xwa2_mobile_config_fetch` нет нигде в дереве 2.27.2.2; было ли поле переименовано или имя 2.26.41.6 взято из другого источника, unknown). Поля ввода, задаваемые в `CQN`: `api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`; всегда null на прочитанных путях: `batch_size`, `bln_li_hashes`, `bool_opt_policy`, `contact_point`. Лог: `WAMobileConfigFetcher/fetchWwwConfigs/request unit_type=...`. 2.27.2.2 (found, `X/1qN`): задаются те же имена полей ввода (`api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`) плюс поле `queries`; четыре всегда-null имени больше не встречаются как строки в `X/1qN` / `X/HB8`; лог запроса теперь также печатает `isAuthenticated`, `queriesLen` и `blnQueriesLen`. Ответ: blob конфигурации, передаваемый нативному менеджеру (`onComplete(true, blob)`), а также `ep_refresh_id` и `ab_key`. `ab_key` сохраняется как `mc_expo:sys:ab_key` (2.27.2.2: строка по-прежнему в `X/0CC` и `X/Oj4`).

Добавления 2.27.2.2 (found; существовали ли они в 2.26.41.6, в этом отчёте не записано): `X/1qN` также содержит `GuestMetaConfigFetchMutation` (корневое поле `xwa_wa_guest_meta_config_fetch`, doc_id `29849076458110414`, новый в диффе research archive 2.26.49.6 -> 2.27.2.2, переменная `input`; используется на неаутентифицированном пути, как подсказывает флаг лога `isAuthenticated`: inferred), второй путь fetch `fetchErlangConfigs` с MEX-запросом `MobileConfigFetchQuery` (схема `whatsapp-android-mex`, входы `unit_type` `SESSIONBASED` / `SESSIONLESS`, `fetch_type`, например `SYNC_FULL`, `api_version`, `global_value_hash`, `client_config_hash`, `ep_refresh_id`, `mc_debug_id`; лог `WAMobileConfigFetcher/fetchErlangConfigs/request`), `MobileConfigConsistencyLoggingQuery` (`sendConsistencyLogging`) и fetch информации QE `mobileconfig_qe_info` (`fetchQEInfo`). `MetaConfigNameFetchMutation` также перечислена в файлах persisted-id (назначение здесь не прослежено).

`C41251mA` (`MobileConfigFetchCoordinatorImpl`) решает, когда этот fetch запускается после fetch AB props: ABPropInt **36185** (по умолчанию 0) выбирает опцию: значение 2 ждёт возобновления офлайна (`waiting for offline resume`), любое другое значение запрашивает сразу; значение 1 сверяет сохранённую версию fetch по unit с версией `abprops` (`C054709r.A01`), delta-запрос сравнивает версию приложения последнего handle с `2.26.41.6`. `C054709r.CpO` вызывает `updateConfigs`, лог колбэка `WAMobileConfigFetcher/updateConfigs() callback: succeeded=`; при успехе сохраняется `last_full_fetch_ms:<unit>:<key>`.

Изменено в 2.27.2.2 (found, `X/2Ha`, `X/1qK`, `X/OE4`): координатор — `X/1qK` (лог `MobileConfigFetchCoordinatorImpl/runPendingFetch`, `WAMobileConfigFunctions/maybeRunFetch: fetchPlan=`); опция — дескриптор ABPropInt `X/0Bt.A0G` (id **36185**, по умолчанию 0), читается в `X/2Ha` (`MobileConfigFetchCoordinatorImpl/onAbPropsFetch option=... mcEpVersion=... abPropsVersion=... abPropsFetch=...`) и `X/1qK`. В `X/2Ha` значения **2, 3 и 5** идут по ветке `waiting for offline resume` (затем `offline resume already completed`, если гейт возобновления офлайна уже пройден), любое другое значение логирует `fetching now`; в `X/1qK` проверяются значения 1, 3, 4 и 5, причём 4 / 5 дополнительно ветвятся по фабрике MobileConfig `X/08h`. Точное значение каждого варианта не выяснено. Сравнение версии приложения в `X/1qK` теперь использует литерал `2.27.2.2`. Лог колбэка `updateConfigs` — `WAMobileConfigFunctions/updateConfigs() callback: succeeded=` (`X/OE4`; `emergencyPushConfigs() callback: succeeded=` в `X/2Ft`), а не `WAMobileConfigFetcher/...`; `last_full_fetch_ms:` по-прежнему записывается в `X/1qK`. Опция фазы инициализации **35778** — `X/0Bt.A0A`, читается в `X/09A`.

Stanza `<success>` при логине также несёт `mc_ep_version` (версия emergency-push MobileConfig) рядом с `props` и `abprops` (found, `HandlerThreadC12340b0`; 2.27.2.2: разбирается в `X/0fh`, `X/2Ha` логирует `mcEpVersion`); потребитель не прослежен.

---

## 4. Синхронизация props

### 4.1 Запрос (found, `C27646BzW.A00(boolean force, boolean delta, int refreshId)`; 2.27.2.2: `X/NZx.A00(ZZI)V`, форма и правила перечитаны, без изменений)

```xml
<iq to="s.whatsapp.net" type="get" id="..." xmlns="abt">
  <props protocol="1" hash="<stored config_hash | empty>" [refresh_id="<last_version>"]/>
</iq>
```

| Атрибут | Правило |
|---------|---------|
| `protocol` | константа `1` |
| `hash` | сохранённый `ab_props:sys:config_hash`; пустая строка, если задан `force` или `delta` либо ничего не сохранено |
| `refresh_id` | только если задан `delta` и `refreshId > 0`; значение = сохранённый `ab_props:sys:last_version` |
| отправка | `MessageClient.A0W(callback, node, id, 220, 32000L)`: целочисленный тип IQ-запроса 220, таймаут 32 000 мс |

### 4.2 Ответ (found, `C28894Cgv.CFS`; 2.27.2.2: `X/OYK`, лог `AbPropProtocolHelper/onReceiveABProps`; имена узлов и атрибутов, `ab-props-backup`, значение по умолчанию 86 400 с и минимум 600 000 мс перечитаны, без изменений)

```xml
<iq type="result"><props ab_key="..." hash="..." refresh="86400" refresh_id="N" [delta_update="true"]>
  <prop config_code="20548" config_value="1" config_expo_key="..."/>     <!-- one per changed flag -->
  <prop event_code="1094" sampling_weight="N"/>                         <!-- event sampling, no config_code -->
</props><erid>...</erid></iq>
```

| Элемент | Обработка |
|---------|-----------|
| `config_code` + `config_value` | типизированное сохранение по 2.2, ключ `String.valueOf(code)` |
| `config_expo_key` | сохраняется как `<code>_expo_key`, если не пуст и значение было сохранено (ключ exposure эксперимента / группы, в которой состоит аккаунт; формат ключа unknown) |
| `ab_key` | сохраняется как `ab_props:sys:config_key`; устанавливается как атрибут WAM **4473** (оба канала), когда MobileConfig не является источником |
| `hash` | хэш содержимого всего набора; сохраняется как `ab_props:sys:config_hash`; ответ без hash и без `delta_update` не меняет значений |
| `refresh` | секунды, по умолчанию 86400; сохраняется x 1000 мс в `ab_props:sys:refresh`, минимум 600 000 мс; delta не обновляет |
| `refresh_id` | версия набора; сохраняется как `ab_props:sys:last_version` (также после delta) |
| `delta_update="true"` | слияние в существующие prefs; hash, key, refresh и `last_refresh_time` не затрагиваются |
| hash присутствует | предыдущие prefs копируются в `ab-props-backup` (предварительно очищается) |
| полное обновление (hash есть, не delta) | хранилище очищается (сохраняются `refresh` и `last_exposure_keys`), все props записываются заново |
| `event_code` + `sampling_weight` | строки без `config_code`; перезаписываются в prefs `field-stats-events-sampling` (ключ = код события, значение = вес); код **1094** также устанавливает `app_launch_event_sampling_weight` |
| `<erid>` | зашифрованный rid: при включённом флаге **3664** очищается, при включённом **6084** и изменённом значении сохраняется как `encrypted_rid` |

После успешного полного обновления: `last_refresh_time` = сейчас (мс), `fetch_app_version` = `2.26.41.6` (2.27.2.2: литерал в `X/OYK` — `2.27.2.2`), счётчики ошибок сбрасываются, наблюдатели уведомляются (4.8). 2.27.2.2: гейтинг `encrypted_rid` перечитан в `X/OYK`: включённый флаг **3664** (`0xe50`) очищает его, включённый **6084** (`0x17c4`) и изменённое значение сохраняют, без изменений.

### 4.3 Триггеры (found, если не отмечено иное)

2.27.2.2, локаторы: разбор `<success>` при логине `X/0fh` (читает `props`, `abprops`, `mc_ep_version`), сравнение версий и строки логов `MessageHandler/maybeGetNewAbProps: AB props fetch: versionMismatch:` / `AB Props too old:` в `X/2Ha`, обработчик push-дочернего элемента `X/18M` (id тега stanza `0xeb` = 235, Business `X/17x`; лог `MessagingSendMethods/forceFetchABPropsAndMobileConfig/fetch`, лог пропуска `.../skip: message sending not ready`). Дочерний элемент `push-config` того же обработчика (тип `gcm`) принудительно заменяет push-токен, а дочерний `log` (с `bug_id`, `is_bug_reporter`) запускает на клиенте сбор диагностики (research archive, found; что покидает устройство, unknown).

| Триггер | Условие |
|---------|---------|
| логин `<success abprops="N">` (также `props`, `mc_ep_version`) | версия `N` > сохранённого `last_version`: запрос с `force` + `delta` + `refresh_id`; режим DELTA (лог `versionMismatch`) |
| тот же путь | `last_refresh_time + refresh < now` либо `now < last_refresh_time` (часы переведены назад; ветка прочитана в smali, декомпиляция опускает else): обычный запрос с сохранённым hash; режим FULL (лог `AB Props too old`) |
| входящий дочерний элемент `<... abprops/>` (маршрутизируется вместе с дочерними `log` и `push-config`; родитель `ib` inferred) | `forceFetchABPropsAndMobileConfig`: `A00(true, false, 0)` (пустой hash, полный), когда отправка сообщений готова; затем MobileConfig `BMu` + `CpO` |
| регистрация | pre-chatd fetch (4.6); офлайн-назначение (6) |

### 4.4 Интервал refresh и ошибки (found)

| Элемент | Значение |
|---------|----------|
| интервал по умолчанию | `ab_props:sys:refresh` по умолчанию 86 400 000 мс |
| серверный `refresh` | секунды, x 1000, минимум 600 000 мс |
| учитываемые коды ошибок | 207, 304, 400-503 (`C28894Cgv.Brt`); прочие коды только логируют `unknown error code` |
| учёт повторов | `fetch_attemp_count` +1 на ошибку; при 3 `last_refresh_time` = сейчас и счётчик сбрасывается, так что следующая попытка ждёт один интервал |
| последняя ошибка | `ab_props:sys:last_error_code`, очищается при успехе |
| сбой доставки (`Bog`) | no-op |

### 4.5 Чтения во время окна fetch

`<props>` может прийти после того, как первые экраны прочитали флаги. Первое чтение id до появления данных использует значение по умолчанию; при закреплении `firstAccessValue` (2.3) закреплённое значение по умолчанию остаётся на весь процесс (found); экраны регистрации ждут с таймаутом онлайн-props (строки логов `RegisterPhoneViewModel/cancelOnlineAbPropsTimeout`, `OnlineAbpropsAsyncStatus`, found; точное время ожидания unknown).

### 4.6 Props pre-chatd (found, `C44707Jfc`, `C43414Iwr`, `K49`, `C0D2.A08`; 2.27.2.2: запрос `X/O52` (строки `checkPreChatdABProps`, `reg-onboard-abprop-request`, `pref_pre_chatd_ab_hash`), хранилище `X/0CI` (`pref_expo_keys`, `ABPreChatdProps`), ключи состояния в `X/0CC`; prefs `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` и строки воронки `abprop_exposure` / `ab_prechatd_exposure` (`X/Nqh`) по-прежнему присутствуют)

До подключения аккаунта HTTP-клиент регистрации вызывает `checkPreChatdABProps` (`reg-onboard-abprop-request`) с `ab_hash` (pref `pref_pre_chatd_ab_hash`). Результат содержит новый hash, JSON-массив `expConfigs` из `{config_code, config_value, config_expo_key}`, `ab_key` и задержку до следующего fetch (`pref_pre_chatd_ab_next_fetch_time` = сейчас + задержка). `C0D2.A08` очищает хранилище pre-chatd (`A04`) и перезаписывает его с теми же правилами типизации (2.2) в prefs `ab-prechatd-props`. Exposure хранится в `pref_expo_keys` (JSON-массив `<expo_key>,<timestamp>`) и отправляется через лог воронки регистрации (`abprop_exposure` / `ab_prechatd_exposure`, с `ab_key` из `pref_pre_chatd_ab_key`), а не через WAM 5504. Чтения pre-chatd используют опции `A04` (urgent), когда флаг **24317** включён, иначе `A03`.

### 4.7 Props уровня группы (found, `C41861nA`, `C502324k`, `C28900Ch1`; 2.27.2.2: `X/21R`, `X/3x2`, `X/CdJ`, `X/CPd`)

```xml
<iq to="s.whatsapp.net" type="get" xmlns="abt"><props group="<group jid>" hash="<cached | empty>"/></iq>
```

Тот же тип 220 и 32 000 мс, что в 4.1. Массив атрибутов запроса состоит из двух элементов: `group` и `hash` (smali). Условия: флаг **16206** (master) и открытие группового чата (`COK` / `Bnc`); пропускается с `reason=cacheValid` до `_nextRefreshTimeInSeconds` либо с `reason=disabled`. Ответ: `hash`, `refresh`, ограниченный диапазоном 600..604 800 с (по умолчанию 86 400), `refresh_id`, `<prop config_code config_value config_expo_key>`, типизируется теми же картами значений по умолчанию (bool, int, float, иначе string). Id находятся в общем пространстве id; тип unit GROUP (3.2) помечает 35 id, предназначенных для этого, а чтение флага для группы выполняется через `A04(groupJid, id)`. Чтения возвращают `null`, когда у группы нет сохранённого значения (вызывающий код тогда использует запасной вариант, не прослежено). Ключи в prefs групп (`groupAbProps`, имя inferred из `C00E`): `<jid>_<id>_value`, `<jid>_<id>_exposureKey`, `<jid>_exposureKeysSet`, `<jid>_nextRefreshTimeInSeconds`, `<jid>_lastRefreshHash`. Типа JSON для значений групп нет.

2.27.2.2 (found): флаг-гейт **16206** читается в `X/21R` (константа `0x3f4e`), чтение **18205** по группам идёт через `X/21R.A04(groupJid, 0x471d)` из `X/3x2`; присутствуют строки логов `GroupAbProps/fetchSkip ... reason=disabled` / `reason=cacheValid nextRefreshTime=`, `GroupAbProps/fetchSend ... cachedHash= isFirstFetch=` и `GroupAbPropsManager/onOfflineResumeCompleted/deferring: group abprops not loaded yet`; `GroupAbPropsClient/malformedResponse` с `noPropsChild` / `parseFailed` находится в `X/CPd`. В `X/21R` появляется ещё один ключ: `<jid>_lastExposureKeyUpdateTime` (long; ключи exposure группы обновляются, когда с него прошло более 86 400 000 мс); в разделе 2.26.41.6 не записан, существовал ли он тогда, unknown. `X/3x2` также содержит маркеры воронки `group_abprops_blocking_load`, `group_abprops_load_start`, `group_abprops_load_end`.

### 4.8 Наблюдатели (found)

У `C0NE` три колбэка: `BhX` до записи новых значений (событие 34), `Bfk` и `C2K` после (события 33, 32). Пример `CY8` (`PQKeysUploadABPropsObserver`): запоминает флаг **21198** в `BhX`; если в `Bfk` он сменился с `true` на `false`, логирует `PQ_KEYS_UPLOAD_CODE changed from true to false, deleting all kyber prekeys` и ставит в очередь `DeleteKyberPreKeysJob`. 46 классов реализуют `C0NE` (количество по grep).

Изменено в 2.27.2.2 (found): интерфейс — `X/0Hj` с **четырьмя** колбэками (`Bls`, `Bn2`, `BpC`, `CDM`), диспетчеризуется переключателем событий в `X/HHn`; его реализуют 76 классов (количество по grep). `X/EfM` (`PQKeysUploadABPropsObserver`, по-прежнему флаг **21198** = `0x52ce`) запоминает флаг в `BpC` (до записи) и сравнивает в `Bn2` (после), затем логирует ту же строку и ставит в очередь `DeleteKyberPreKeysJob`; его `Bls` — no-op по умолчанию. Какие события соответствуют `Bls` / `CDM`, не выяснено.

---

## 5. Хранение на устройстве

| Файл prefs / ключ | Содержимое |
|-------------------|------------|
| `ab-props` (`C08J`, `C0D2.A00`; 2.27.2.2: пишется `X/0CC` / `X/OYK`, читается `X/07U`) | значение `<id>`, `<id>_expo_key` и ключи `ab_props:sys:*` ниже |
| `ab_props:sys:config_hash`, `config_key`, `last_version`, `refresh`, `last_refresh_time`, `fetch_app_version`, `fetch_attemp_count`, `last_error_code` | состояние синхронизации |
| `ab_props:sys:last_exposure_keys` (набор строк), `last_daily_expo_key_update` | состояние exposure |
| `ab_props:sys:private_experimentation_id` | случайный id для локальных экспериментов (6) |
| `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` | exposure офлайн-экспериментов (в `ab-props`) |
| `ab-props-backup` | копия предыдущего хранилища, перезаписывается при каждом полном обновлении. 2.27.2.2 (found для строк, research archive для подмены): восстановление после crash-loop `X/0A6` (строки `ForegroundAppCrashLoop`, `BackgroundAppCrashLoop`, файл `crash_counter`, pref `mc_instacrash_recovery_enabled`, по умолчанию false, `mc_instacrash_recovery_pending`) и `X/NWi` восстанавливают эту копию поверх `ab-props` без обращения к серверу; источник значения `mc_instacrash_recovery_enabled` inferred, не прослежен |
| `ab-prechatd-props` | значения pre-chatd плюс `pref_expo_keys` |
| `ab-private-abprop` | `last_read_time_ms` (обновляется не чаще раза в час) и приватные значения |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys`, `mc_expo:sys:last_exposure_keys_without_logging` | состояние exposure на стороне MobileConfig |
| `ab_props:hash_v2` (2.27.2.2: `X/19P`, `X/1fy`) | строковый pref в семействе `ab-props`; назначение не прослежено (новое для этого отчёта, существовал ли в 2.26.41.6, unknown) |
| `field-stats-events-sampling` | код события -> вес сэмплирования |
| `groupAbProps` | значения групп (4.7); 2.27.2.2 добавляет `<jid>_lastExposureKeyUpdateTime` |
| `<dataDir>/mobileconfig/mc_overrides.json`, `id_name_mapping.json` | таблица overrides MobileConfig, карта id-имя (имена файлов найдены в `C053409d`; в APK отсутствуют; 2.27.2.2: `mc_overrides.json` в `X/08h`, `X/08j`, `X/0DG`, `id_name_mapping` в `X/08h`, файлы по-прежнему не поставляются) |
| `pref_pre_chatd_ab_hash`, `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` | состояние pre-chatd (prefs регистрации) |

(2.27.2.2: `ab_props:sys:last_error_code`, `fetch_app_version`, `last_daily_expo_key_update` (`X/23P`) и `private_experimentation_id` заново найдены как строки; `fetch_attemp_count`, `last_refresh_time`, `refresh`, `config_hash`, `config_key`, `last_version`, `last_exposure_keys` в `X/OYK` / `X/0CC`.)

Все файлы открываются через `C00S.A05(name)` (handle `SharedPreferences` в приватном каталоге данных приложения); добавляет ли эта фабрика шифрование или обфускацию, не проверялось (unknown).

---

## 6. Exposure, эксперименты, группы

### 6.1 Логирование exposure (found)

| Шаг | Деталь |
|-----|--------|
| 1 | чтение с логированием exposure (2.3) вызывает `A0B(options, this, "<id>_expo_key")` -> `A12` |
| 2 | непустой expo-ключ, ещё отсутствующий в `last_exposure_keys`: добавляется и сохраняется |
| 3 | основное хранилище: `C42831om.A01` отправляет событие WAM **5504** `WamWefrClientExposure` (`wam_wefr_client_exposure`) с debounce не менее 1 с; `BxP` вызывает рантайм WAM (`C0D6.CYl(value, 5029, ...)`; «атрибут» inferred по форме вызова) с ключами через запятую (слияние по источникам, когда флаг **31830** включён) |
| 4 | после полной синхронизации в наборе остаются только ключи, которые новый ответ всё ещё содержит |
| 5 | ежедневная повторная отправка: по колбэку перехода на передний план `A0A0.BvR`, когда с `last_daily_expo_key_update` прошло более 24 ч (`sent_with_daily` = true) |
| 6 | pre-chatd: поток-пульс `C27952CBv` отправляет лог воронки (4.6); режим URGENT запускает его немедленно |

Поля WAM 5504 (имена Falco): `dedup_key`, `device_exp_id`, `exposure_key`, `from_metaconfig`, `sent_with_daily`. 2.27.2.2 (found): класс события — `X/28u` (id `0x1580` = 5504, `wam_wefr_client_exposure`, `WamWefrClientExposure {`); его сериализация перечисляет девять полей: пять выше плюс `canonical_ent_last_validation_ts_ms`, `guest_id`, `is_canonical_ent_present`, `user_lid`; четырёх дополнительных имён нет в тексте 2.26.41.6, существовали ли они тогда, unknown. Менеджер набора ключей exposure — `X/23P` (ключи через запятую, ежедневная повторная отправка, когда с `ab_props:sys:last_daily_expo_key_update` прошло более 86 400 000 мс, `mc_expo:sys:last_exposure_keys`); код, использующий атрибут WAM 5029 и флаг **31830**, находится в `X/MKh` (обе константы присутствуют; атрибут флага **4473** в `X/OYK`); `device_exp_id` встречается в `X/ZBp`. Шаги 1, 4 и 6 выше в 2.27.2.2 заново не прослеживались. `device_exp_id` — строка, производная от объекта идентичности устройства (`C09E.A0J().A03()`); вывод не прослежен (unknown).

### 6.2 Id экспериментов и групп

| Id | Где | Значение |
|----|-----|----------|
| `config_expo_key` | на каждый `<prop>` | ключ exposure ветки эксперимента; непрозрачен для клиента, только сравнивается и логируется |
| `ab_key` | атрибут `<props>` | ключ всего назначенного набора; атрибут WAM 4473 |
| `refresh_id` | атрибут `<props>` | версия набора; сравнивается с `abprops` из `<success>` при логине |
| `hash` | атрибут `<props>` | хэш содержимого, используемый для «без изменений» |
| `private_experimentation_id` | локально | случайный id, используемый как unit для локальных экспериментов |
| `device_id`, `unit_id` | MEX fetch | идентичность unit MobileConfig |

Серверный таргетинг (страна, когорта, процент) не виден; клиент видит только итоговые значения (unknown).

### 6.3 Веса сэмплирования (found)

Строки `<prop event_code sampling_weight>` питают логгер field-stats: на каждое событие вес сэмплирования 1 из N. Событие **1094** (запуск приложения) дублируется в `app_launch_event_sampling_weight`. Ключ — код события WAM, а не id флага.

---

## 7. Локальное вычисление, overrides, пути отладки

### 7.1 Offline AB (found, `C24976ApB`, `C27629BzE`, `C60839RQl`; 2.27.2.2: частично определены заново, см. конец раздела)

Эксперименты, скомпилированные в APK (`C60839RQl.A00`, список `ON0` -> `ON1` -> `C53973OMy` -> `ConfigVariable{id, name, value, type}`), вычисляются по локальной карте информации о пользователе и записываются в хранилище `ab-props` с теми же правилами типизации. Условия (дерево `RM2`) могут использовать только свойства `platform`, `app_version`, `app_build`, `release_channel`, `os_version` (`C0ER.A0B`). Ключи информации о пользователе: `device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country` (страна SIM), `private_experimentation_id`. В этой бете `app_build` и `release_channel` — константа `beta`. При назначении ключи синхронизации (`config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version`) удаляются, чтобы следующий онлайн-fetch был полным, а критический лог `abprops-offline-assigned-after-registration-verified` срабатывает, когда назначение происходит при `registration_state == 3`. Определения экспериментов здесь не перечислены (unknown).

2.27.2.2 (found): карта информации о пользователе строится в `X/NZZ` с теми же ключами (`device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country`, `private_experimentation_id`, читается из `ab_props:sys:private_experimentation_id`); `app_build` и `release_channel` по-прежнему литерал `beta`, а `app_version` — литерал `2.27.2.2`; когда системное свойство `fb.report_source` равно `jest_e2e`, `device_id` заменяется фиксированным тестовым литералом UUID. Код назначения `X/Nta` по-прежнему логирует `abprops-offline-assigned-after-registration-verified`, удаляет `config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version` и пишет `ab_offline_props:offline_exposure_strings` / `offline_exposure_hash_strings`; `X/Nwc` строит параметры воронки offline-AB (`exposure`, `exp_hash`, `metrics`, а также атрибуты соединения, такие как `is_wifi`, `is_vpn`, `client_mcc`). Классы определений экспериментов (`C60839RQl` и цепочка `ON0` / `ON1`) заново не определялись.

2.27.2.2, отдельный путь (found, `com.whatsapp.infra.privateexp.PrivateABExpFetcher`; research archive описывает его как назначение приватных экспериментов с сохранением приватности рядом с обычными props): `fetchAndAssignIfNeeded` синхронизирует вселенные приватных экспериментов, только когда `last_fetch_time_ms` старше заданного сервером интервала (интервал <= 0 означает «приватный эксперимент не включён») и приватный abprop читался в последние 7 суток (`last_read_time_ms` в `ab-private-abprop`, окно `0x240c8400` мс = 604 800 000); он отправляет `sync_request_id`, `sync_time_delay_min` и `encrypted_rid`, записывает назначенные коды в `ab_private_props:sys:last_assigned_codes`, ограничивает число вселенных (`universe_count_exceeded:`) и хранит ключи `pe_integrity_<...>_state`; класс API — `PrivateExperimentConfigApi` (`fetchPrivateUniverses`). Существовал ли этот путь в 2.26.41.6, unknown; серверная сторона и содержимое экспериментов не видны.

### 7.2 Overrides MobileConfig (found, эффект inferred)

`C053809h` загружает `mc_overrides.json` (`hasOverridesFile`, `boolOverrideForParam`, `intOverrideForParam`, `stringOverrideForParam`, `doubleOverrideForParam`, ключ — упакованный 64-битный Stable ID), `C053409d.getOrCreateOverridesTable` возвращает её движку. Overrides применяются только к пути MobileConfig, не к legacy-пути prefs. Обращается ли движок к таблице в release-сборке, unknown; свидетельств теста во время выполнения нет.

2.27.2.2 (found, `X/08h`, `X/095`, `X/090`, `X/091`): файл — `<dataDir>/mobileconfig/mc_overrides.json` (`X/08h`); `X/091` разбирает его (объект JSON в UTF-8, ошибки подавляются), а контекст `X/095` обращается к таблице overrides (`hasBoolOverrideForParam` и варианты int / double / string) раньше значения MobileConfig, помечая попадание источником значения `OVERRIDE`. Значит, сторона чтения в этой release-сборке к таблице обращается, когда файл существует (found); файл не поставляется, и в коде приложения нет записывающей стороны: нативные `updateOverrideForBool` / `Int` / `Double` / `String` / `QE`, `removeAllOverrides` и `setSandboxURL` имеют только объявления без Java-вызывающего (rg, found); кто мог бы создать файл в production-установке, остаётся unknown (приватный путь приложения делает его недоступным для других приложений без root, inferred). `X/08h` также регистрирует колбэк, чтобы изменённый файл перечитывался (`onOverridesFileUpdated`).

### 7.3 Deep link `override-abprops` (found)

Хост в манифесте `whatsapp-consumer://override-abprops` (exported alias `DeepLinkActivity`). `IJB` отображает его на id назначения 154 (2.27.2.2: `X/Hsh` отображает хост на id маршрута `0x9a` = 154; Business `whatsapp-smb://override-abprops`). `DeepLinkActivity.A0w` разбирает сегмент пути `bugbash` и параметры запроса `feature_name`, `feature_id`, `category`, `min_app_version`, `ready_to_test_time` и `variants` (JSON-массив в base64 из `{label, abprops:[{abprop_key, abprop_value}]}`) в `BugBashSession` / `BugBashVariant`. Существует причина ошибки `abprop_override_not_allowed`. Кода, который записывает `abprop_key` / `abprop_value` в какое-либо хранилище props, не найдено: `BugBashVariant` упоминается только парсером и его сериализатором, а `bugbash_session` только читается (`C51723Mxj`). Условие допуска и путь применения unknown.

Изменено в 2.27.2.2 (found, `DeepLinkActivity`, `X/JLQ`, `X/Jx9`, `X/JMp`): манифест также объявляет простой хост `whatsapp://bugbash`. Параметры запроса — `feature_id`, `feature_name`, `category`, `variants` и JSON-массив `min_versions` из `{platform, build_type, min_version}` (заменяет `min_app_version`; `ready_to_test_time` больше не строка `DeepLinkActivity`). Гейт сравнивает запись для платформы `android` и типа сборки `beta` (оба литерала) с литералом версии приложения `2.27.2.2`; причины отказа отображаются в строки, включая `abprop_override_not_allowed`, условие, дающее именно эту причину, не прослежено. Модель сессии `com.whatsapp.bugbash.BugBashSession(featureName, featureId, category, minVersions, variants)`, `BugBashVariant(name, abProps)`, `BugBashMinVersion(platform, buildType, minVersion)`; хранилище `X/JLQ` держит `session`, `active`, `selected_variant_index`, `variant_applied`; имя задачи применения — `bugbash_variant_override` (`X/Jx9`, `X/JMp`). `BugBashVariant.abProps` не читается никаким кодом вне пакета bugbash, а шаг применения идёт через внедряемый `Optional` (research archive, found; отсутствующая записывающая сторона, inferred, — вырезанный внутренний модуль). Поэтому по-прежнему не показано, что этот override доходит до какого-либо хранилища props. Также присутствуют: внутренняя ссылка на портал Meta, строящаяся в `X/JMp`, классы внутриприложенческих баг-репортов, ссылающиеся на сессию.

### 7.4 Прочее

| Путь | Деталь |
|------|--------|
| ABPropBoolean `debugDefaultValue` | объявлено (182 отличаются; 2.27.2.2: 1 108 по всем типам дескрипторов), никогда не читается (2.1) |
| Debug UI | `com.whatsapp.backup.debugscreen.BackupAbPropsUiState` (только имя класса, debug-экран бэкапа; 2.27.2.2: строка в `X/K1u`) |
| Симуляция флагов Aura (2.27.2.2, found) | `AuraActivity` показывает меню «Aura Flags», только когда `X/1Hh.A00` истинно, то есть int-флаг **25543** равен 16767 (по умолчанию 0 в карте); `AuraFlagsBottomSheet` пишет bool-значения `flag_override_<benefitId>` в prefs `aura_flags_prefs`, которые переопределяют реальный гейтинг, когда включён флаг симуляции **26086** (bool, по умолчанию false) (research archive, found; сторона чтения здесь не перечитывалась) |
| Флаги внутренних тестеров (2.27.2.2, found по research archive) | флаг **12978** (bool false) читается в 26 местах с константным кодом (`wamo.*`, внутриприложенческие баг-репорты, онбординг companion-устройств); **2945** (bool false) управляет IQ `get-country-override` и одним из трёх входов `is_tester`; имена `IS_EMPLOYEE_ACCOUNT` / `IS_INTERNAL_TESTER` взяты из legacy-каталога 2.26.35.8 (inferred для этой сборки). Полный список: `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`, раздел 5 |
| Override через системные свойства (2.27.2.2, found по research archive) | `X/05i` читает `android.os.SystemProperties` через reflection; `debug.wa.parallel_export_override` заменяет одно значение AB-дескриптора, `fb.report_source=jest_e2e` принудительно задаёт фиксированный id устройства в карте AB-запроса (7.1) |
| Профайлер на чтение | prefs `31165` (int) и `32010` (bool) питают `C00D.A0H/A0I/A0J` и класс-счётчик (`Pr8`); назначение не выяснено |

---

## 8. Id флагов, упомянутые в других отчётах (проверено в 2.26.41.6; перепроверено в 2.27.2.2)

Каждый id найден в картах значений по умолчанию и в таблице Stable-ID. Типы — типы карт. 2.27.2.2 (found): каждый id ниже заново найден в картах `X/07U` и `X/0E0` с указанными здесь результатами; все значения по умолчанию и типы без изменений, кроме отмеченных, и все id, существовавшие в 2.26.41.6, по-прежнему имеют значение по умолчанию и Stable ID (unit: все SESSIONBASED, кроме 24317 SESSIONLESS и id GROUP).

| Отчёт | Результат |
|-------|-----------|
| `WA_BAN_SYSTEM_DEEP_EN.md` | 11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 присутствуют, bool по умолчанию false; 12840 и 20278 — карты **JSON** (значения по умолчанию совпадают); 31535 / 31536 — **float**, по умолчанию 0.0. **34166 не флаг**: нет значения по умолчанию, нет Stable ID; `ContactInfoActivity.A0K = C1XG.A0I(34166)` — id внедрения (соседние 34165, 34168, 34169 того же вида). 2923 отсутствует (как и указано) |
| `WA_TCTOKEN_CSTOKEN.md` | все 16 id присутствуют; значения по умолчанию: 996 / 865 / 26897 = 604800, 997 / 909 = 4, 3802 / 22012 = 26, 4063 = 0, 20606 = 2000, все bool id false. `299` — целочисленный тип IQ-запроса privacy-token IQ, а не флаг |
| `WA_META_AI.md` | 25119, 26189, 27083, 37227, 37852, 37054 bool false; **26190 — JSON**, по умолчанию `""` |
| `WA_USERNAME.md` | все 18 присутствуют с задокументированными значениями по умолчанию; **34350 — запись строковой карты** (regex), **21995 — запись карты JSON** |
| `WA_USYNC.md` | все 21 id флагов присутствуют с задокументированными значениями по умолчанию (730 = 35, 471 = 1140, 9667 / 33609 / 20988 = true) |

То же пространство кодов встречается в WA Web: для 11 имён props, известных из публичной таблицы props WA Web, запись Android имеет тот же код, тип и значение по умолчанию (например, 22797 JSON `{}`, 32276 string `info_card, list_card`, 26270 int 1209600, 35639 int -1, 12539 bool true, 25071 / 1133 / 23245 / 28357 / 27009 / 6939 bool false) (found для стороны Android, inferred для «тот же prop»). Id только для Web (3042, 30590, 24037, 25322) не имеют значения по умолчанию в Android. 12 из 16 id уровня группы в Web — это id unit GROUP в Android (3.2). Изменено в 2.27.2.2 (found для Android): **32276** теперь `info_card, list_card, choices, confirmation` (research archive фиксирует значение по умолчанию 2.26.49.6 как `info_card, list_card, choices, confirmation, steps`, то есть `steps` убрано; значение 2.26.41.6 в этом отчёте приведено как записано); **26270 больше не существует** (нет значения по умолчанию, нет Stable ID, больше не id GROUP), как и 23397 и 26269; 22797, 35639, 12539, 25071, 1133, 23245, 28357, 27009, 6939 без изменений; у четырёх id только для Web по-прежнему нет значения по умолчанию в Android. Число «12 из 16» не пересчитывалось (снимок Web не обновлялся; после изменения набора GROUP остаётся от 9 до 12: какие именно, unknown).

---

## 9. Именование и категории

| Тема | Находка |
|------|---------|
| Имена | таблица читаемых имён в dex или assets не найдена (поиск двух известных legacy-имён флагов совпал только со строками логов); `id_name_mapping.json` — лишь имя файла времени выполнения в `C053409d` (2.27.2.2: по-прежнему только строка в `X/08h`, found). Research archive сопоставляет коды с более старым legacy-каталогом имён 2.26.35.8: 10 753 из 24 599 кодов (43,7%) получают имя, 13 846 остаются без имени, 2 923 из 13 676 кодов каталога больше нет в картах; эти имена inferred для 2.27.2.2, не прочитаны из сборки |
| Имена в логах | несколько строк логов повторно используют имена: `PQ_KEYS_UPLOAD_CODE` (21198), `abprop_override_not_allowed`; имена из старых сборок или из WA Web — единственный путь к семантике |
| Категории | поля категории нет. Структура задаётся типом unit (SESSIONLESS 564, SESSIONBASED 20 781, GROUP 35) и типом значения. 2.27.2.2: SESSIONLESS 671, SESSIONBASED 23 905, GROUP 33 |
| Чаще всего читаются | чаще всего читаемые литеральные id: **20548** (bool true, 511 мест), **9970** (false, 312), **1107** (false, 151), **12267** (true, 147), **1600** (string `{"allowed_product_type":"none"}`, 146), **27008** (false, 104), **13989** (int 7, 87). Семантика не выяснена. 2.27.2.2 (found, собственный скан с отслеживанием регистров, только вызовы аксессоров с константным кодом): эти количества **не воспроизводятся**; у 20548 2 места, у 9970 5, у 1107 7, у 12267 5, у 1600 2, у 27008 11, а наибольшее число у любого кода — 29, так что цифры 2.26.41.6 зависят от метода и сравнивать их не следует. Топ-коды 2.27.2.2: **4746** (bool true, 29 мест), **12978** (false, 26), **18970** (false, 26), **22957** (false, 26), **22221** (false, 23), **36827** (false, 23), **13886** (false, 23), **6084** (false, 22); 112 кодов имеют 10 и более мест. Имена, где они есть в legacy-каталоге, inferred (4746 `USERNAME_CONTACT_DISPLAY`, 12978 `IS_EMPLOYEE_ACCOUNT`, 13886 `WAMO_IS_INTERNAL_TESTER`, 6084 `QPL_ENCRYPTED_RID_CONFIG`); у 36827 legacy-имени нет |

---

## 10. Каталог флагов по областям (значения по умолчанию найдены в `C08J`; использование взято из других отчётов и перепроверено здесь; 2.27.2.2: значения по умолчанию и типы каждого флага ниже перечитаны в `X/07U`, без изменений, если не отмечено)

### 10.1 Синхронизация и инфраструктура MobileConfig

| Флаг | Тип | По умолчанию | Что контролирует |
|------|-----|--------------|------------------|
| **23048** | bool | false | MobileConfig инициализирован (`A0F`; 2.27.2.2: поле `A0H`) |
| **27668** | int | 0 | `AbstractC06100Cm.A0E`; > 0 активирует MobileConfig (`A0E`; 2.27.2.2: поле `A0F`) |
| **24896** | bool | false | MobileConfig — источник истины (inferred) |
| **25403** | bool | false | возврат к legacy-источнику (inferred) |
| **22646** | bool | false | shadow-сравнение |
| **22647** | int | 10 | сэмплирование shadow-лога |
| **38895** | int | 0 | `== 1`: кэш MobileConfig на чтение |
| **26524**, **28443**, **30441**, **30556** | bool | false | опции фабрики MobileConfig (`CbW`, `BMu`). 2.27.2.2: 26524, 28443, 30441 и 26640 читаются в `X/07T.A19()` (там же новые чтения: id 44597 и 44598); 28443 и 30441 также в `X/09A`; 30556 не найден заново |
| **26525** | int | 600 | опция фабрики MobileConfig (`CbW`), единица не выяснена (2.27.2.2: читается в `X/07T.A19()` и `X/09A`) |
| **26640** | bool | false | параметр инициализации MobileConfig (`BN4`) |
| **35778** / **36185** | int | 0 | фаза инициализации / опция времени fetch (`C054709r.APn`, `C41251mA.A00`; 2.27.2.2: `X/0Bt.A0A` читается в `X/09A`, `X/0Bt.A0G` читается в `X/2Ha` и `X/1qK`) |
| **24317** | bool (SESSIONLESS) | false | чтения pre-chatd используют urgent exposure |
| **31830** | bool | false | слияние атрибута exposure 5029 по источникам |
| **16206** | bool | false | master-условие props групп |
| **18205** | bool (GROUP) | false | чтение по группам в `GroupAbPropsManager` |
| **3664** / **6084** | bool | false | очистка / установка `encrypted_rid` |
| **21198** | bool | false | `PQ_KEYS_UPLOAD`: загрузка prekeys Kyber; `true` -> `false` удаляет их |
| **42418** / **42419** | int | 0 | читаются в конструкторе `X/07T` (только `X/07U`), значение unknown (2.27.2.2) |
| **43759**, **42714**, **46642**, **46322** | bool | false (46322: true) | читаются в конструкторе `X/07T`, значение unknown (2.27.2.2) |

### 10.2 Баны и integrity (`WA_BAN_SYSTEM_DEEP_EN.md`)

11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 (bool false); 12840 (JSON `{"automation_bulk_messaging":{"max_dismiss_count":7,"max_display_days":7}}`); 20278 (JSON `{"max_messages": 10000, "farthest_time_days": 30}`); 31535 / 31536 (float 0.0).

### 10.3 Privacy token и cstoken (`WA_TCTOKEN_CSTOKEN.md`)

| Флаг | Тип | По умолчанию |
|------|-----|--------------|
| **996** / **997** | int | 604800 / 4 |
| **865** / **909** | int | 604800 / 4 |
| **4063** | int | 0 |
| **3802** / **22012** | int | 26 / 26 |
| **20605** / **14303** / **15491** | bool | false |
| **20606** | int | 2000 |
| **24915** / **24941** / **18639** / **25253** | bool | false |
| **26897** | int | 604800 |

### 10.4 Meta AI, username, USync

| Отчёт | Флаги (по умолчанию) |
|-------|----------------------|
| `WA_META_AI.md` | **26189**, **27083**, **25119** (нет ридера), **37227**, **37852**, **37054**: bool false; **26190** JSON `""` |
| `WA_USERNAME.md` | **4745**, **20189**, **23817**, **21199**, **16033**, **8421**, **12402**, **28678**: bool false; **21995** JSON `{}`; **20494** 3, **20459** 35, **34347** 4, **34348** 6, **28127** 30, **29327** 60; **34350** string `^([0-9]{4}\|[A-Z0-9]{6})$` |
| `WA_USYNC.md` | **5751**, **5839**, **20798**, **29769**-**29771**, **9732**, **33432**, **14565**, **26739**, **31261**: bool false; **9667**, **33609**, **20988**: true; **730** 35, **471** 1140, **37780** 0 |

### 10.5 Уровень группы (unit GROUP, 35 id в 2.26.41.6; 33 в 2.27.2.2, список ниже — 2.26.41.6)

Bool false: 18205, 23245, 23246, 26013, 26269, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35211, 35772, 36156, 36504, 36505, 38082, 38083. Int: 26270 (1209600 с = 14 дней), 27247 (0), 23397 / 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1). String: 33673 (`none`). Имена для 26270, 23245, 23246, 26269, 30905, 30906, 28357, 28358, 27009, 27025, 35639, 35772 взяты из WA Web (история группы и настройки опросов; inferred).

2.27.2.2 (found, значения по умолчанию из `X/07U`, unit из `X/0E0` и `params_map_v4_u6.txt`): 33 id. Bool false: 18205, 23245, 23246, 26013, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35772, 36156, 36504, 36505, 38082, 38083 (21). Int: 27247 (0), 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1), **46220 (1, новый)**. String: 33673 (`none`). У **35211** есть Stable ID GROUP и нет записи по умолчанию (bool только в Stable ID). **Исчезли:** 26269 (bool), 26270 (int 1209600) и 23397 (int -1) не имеют ни значения по умолчанию, ни Stable ID в 2.27.2.2. Имена WA Web, перечисленные выше для 26270 и 26269, поэтому не имеют аналога в Android в этой сборке.

---

## 11. Baileys (`baron-baileys-v2`, `src/Socket/chats.js`)

| Тема | Baileys | Android 2.26.41.6 (2.27.2.2: запрос пользователя, ключи ответа и refresh перечитаны, без изменений; класс словаря токенов stanza — `X/1o7`) |
|------|---------|-------------------|
| запрос пользователя | `fetchABProps(protocol='1', hash, refreshId)`: `<props protocol hash? refresh_id?>` в `xmlns="abt"` | та же форма; `hash` присутствует всегда (пустой при force), `refresh_id` только с delta |
| запрос группы | только `{ group }` | `group` + `hash` (массив из 2 в smali) |
| ключи ответа | `reduceBinaryNodeToDictionary(props, 'prop')`: словарь `config_code` -> `config_value` | типизированное хранение; `config_expo_key`, строки `event_code`, `hash`, `refresh`, `refresh_id`, `delta_update` все используются |
| поиск | по имени флага (`abProps['stella_interop_enabled']`) | только по числовому коду |
| legacy props | `fetchProps`: `xmlns="w"` `<props protocol="2" hash>` именованные props | построитель не найден; имена встречаются только в словаре токенов stanza (`AbstractC40911lb`) |
| refresh | нет (один раз за соединение) | интервал + проверка версии + push |

| Симптом | Причина | Исправление |
|---------|---------|-------------|
| `abProps['<name>']` равен `undefined` | ответ `abt` содержит только `config_code` | ключ по коду; пространство кодов — то, что в разделе 8 |
| в словаре появляется ключ `undefined` | у строк `event_code` / `sampling_weight` нет `config_code` | пропускать строки без `config_code` |
| устаревшие значения | нет обработки hash / refresh / `refresh_id`, нет delta | сохранять `hash`, `refresh`, `refresh_id`; отправлять `hash` и `refresh_id` в следующем запросе |
| bool читается как truthy-строка | `config_value` равно `"1"` / `"0"` | разбирать по типу (`!= 0`) |

---

## 12. Случаи ошибок

| Симптом | Причина | Исправление |
|---------|---------|-------------|
| `ABPropsManager/onABPropError; unknown error code: N` | ошибка вне 207 / 304 / 400-503 | нет; счётчик не увеличивается |
| 3 неудачных fetch, нет повтора в течение суток | `fetch_attemp_count` достиг 3, `last_refresh_time` = сейчас | ждать один интервал или повышения версии `abprops` при логине |
| `AbPropProtocolHelper/onReceiveABProps failed to parse response` (`C49828Lvo`; 2.27.2.2: `X/OYK`, лог строится из строк `AbPropProtocolHelper/onReceiveABProps` и `failed to parse response`) | некорректный `<props>` | исключение пробрасывается повторно, хранилище не тронуто |
| `ABPropsManager/invalid format for config; configCode=N; value=V` | нечисловое int/float или некорректный JSON | этот prop пропускается |
| `IllegalArgumentException: Unknown BooleanField: N` | типизированное чтение id без значения по умолчанию в карте и без значения по умолчанию в дескрипторе | добавить значение по умолчанию; `N` — config code |
| чтение MobileConfig возвращает `false` / `0` / `""` | у id нет Stable ID (`INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`; 2.27.2.2: строка по-прежнему в `X/07T`, `X/1gm`, `X/Okf`; ни у одного id из карт по умолчанию больше нет отсутствующего Stable ID, поэтому попасть сюда могут только коды вне карт) | читать через legacy-путь |
| `WAMCEvaluation/invalid json format; key=N` | значение JSON-флага не разбирается на пути MobileConfig | возвращается пустой `JSONObject` |
| `GroupAbPropsClient/malformedResponse ... noPropsChild` / `parseFailed` | ответ группы без `<props>` или ошибка разбора | значение группы не сохраняется |
| `GroupAbProps/fetchSkip reason=cacheValid` / `disabled` | до `_nextRefreshTimeInSeconds` / флаг 16206 выключен | нет |
| `ABPreChatdProps/exception ... error add expo key` | повреждён JSON `pref_expo_keys` | ключ не добавлен |

---

## 13. Ключевые различия

| Не путать | Деталь |
|-----------|--------|
| config code и id внедрения | `A15(20548)` — флаг; `C05Z.A00(66)`, `C1XG.A0I(34166)`, `C00C.A02(61)` — id зависимостей |
| config code и тип IQ-запроса | `A0W(..., 220, 32000L)` (220 здесь, 299 в privacy-token IQ) — целочисленный тип запроса |
| config code и id WAM | 5504 — событие, 5029 и 4473 — атрибуты WAM, 1094 — код события в строках сэмплирования |
| config code и Stable ID | код (<= 39140) индексирует таблицу; Stable ID — 64-битный спецификатор MobileConfig |
| `abt` IQ, props `w` и таблица БД `props` | `abt` = числовые AB props; legacy props `w` = именованные серверные props; SQL-таблица `props` = локальное хранилище ключ-значение |
| props пользователя и props группы | то же пространство id, те же карты; значения групп хранятся в `groupAbProps`, ключ — jid группы, unit GROUP |
| `ab_key`, `config_expo_key`, `hash`, `refresh_id` | ключ набора / ключ эксперимента на каждый prop / хэш содержимого / версия |
| `abprops` при логине и `<props refresh_id>` | текущая версия сервера и версия, сохранённая из последнего ответа |
| MEX `MetaConfigFetchMutation` и `abt` | blob MobileConfig и legacy числовые props; оба работают, когда MobileConfig активен |
| production-значение по умолчанию и debug-значение по умолчанию | читается только production-значение |
| закрепление первого доступа и обычный кэш | закреплённые значения переживают синхронизации до конца процесса |
| офлайн-назначение и онлайн | офлайн-эксперименты пишут в то же хранилище, затем принудительно запускают полный онлайн-fetch |

---

## 14. Полный поток

```
[Server]            [Login]                 [C0D2 / C27646BzW]               [C08J reads]         [WAM]
   │ <success abprops=N props mc_ep_version>   │                                   │                 │
   ├──────────────────►│ N > last_version? or  │                                   │                 │
   │                   │ last_refresh+refresh<now                                  │                 │
   │                   ├──────────────────────►│ <iq xmlns=abt>                    │                 │
   │◄───────────────────────────────────────── │  <props protocol=1 hash [refresh_id]>             │
   │ <props ab_key hash refresh refresh_id [delta_update]>                          │                 │
   │   <prop config_code config_value config_expo_key/> ... <prop event_code sampling_weight/>      │
   ├──────────────────────────────────────────►│ typed store per id (bool/int/float/string/JSON)   │
   │                                           │ backup, hash, refresh, last_version, ab_key       │
   │                                           ├─ observers BhX ► write ► Bfk / C2K ──────────────►│
   │                                           │ A0s(): clear read cache                           │
   │                                           │                                   │                 │
   │ <ib><abprops/>  (force, empty hash) ─────►│                                   │                 │
   │                                           │                                   │                 │
   │                                      A15(id) / A0b(id) / A0j(id)...           │                 │
   │                                           │          cache ► prefs ► default map ► (descriptor)│
   │                                           │          MobileConfig path if A0E && A0b && !A0S   │
   │                                           │                                   ├ first read ────►│ 5504 exposure
   │                                           │                                   │ + 24 h resend   │ 5029, 4473
   │                                           │                                   │                 │
   │ MEX MetaConfigFetchMutation ◄─────────────┼── C41251mA (option 36185) ────────┤                 │
   │ xwa2_mobile_config_fetch {blob, ep_refresh_id, ab_key} ───► native MobileConfig, Stable IDs    │
   │                                           │                                   │                 │
   │ <iq xmlns=abt><props group hash> (group opened, flag 16206) ► groupAbProps ► A04(groupJid,id)   │
```

---

(2.27.2.2: id на диаграмме — id из 2.26.41.6, карта в 15.2; поток перечитан для триггера при логине, запроса, сохранения ответа, push-дочернего элемента, опции координатора и fetch группы, и форма сохраняется. На шаге MEX корневое поле — `xwa_wa_meta_config_fetch`, 3.3.)

---

## 15. Изменения 2.26.41.6 -> 2.27.2.2

Проверено smali / строковым / константным rg по дереву apktool consumer (`WA-APK-BETA/2.27.2.2/apktool-base`), разбором таблиц `X/07U`, `X/0E0` и `assets/params_map_v4_u*.txt`, а также обходами research archive для 2.27.2.2 (`Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`, `override-mechanisms.md`). У Business 2.27.2.2 те же 24 599 кодов, значения по умолчанию и 24 609 записей Stable ID (research archive, found). Ничего не тестировалось вживую. Дерева 2.26.41.6 здесь нет, поэтому значения «было» взяты из собственного текста этого отчёта для 2.26.41.6.

### 15.1 Что изменилось

| Пункт | 2.26.41.6 | 2.27.2.2 | Уровень |
|-------|-----------|----------|---------|
| Максимальный id флага | 39140 | 47771 | found |
| Id со значением по умолчанию | 21 424 | 24 599 (bool 19 404 / int 3 898 / string 929 / JSON 184 / float 184) | found |
| Bool по умолчанию `true` | 1 237 | 1 614 | found |
| Таблица Stable ID | `long[39141]`, 21 380 записей | `long[47772]`, 24 609 записей | found |
| Id только в значениях по умолчанию / только в Stable ID | 70 / 26 | 0 / 10 | found |
| Разбивка unit (SESSIONLESS / SESSIONBASED / GROUP) | 564 / 20 781 / 35 | 671 / 23 905 / 33 | found |
| Файлы `params_map_v4_u*` | `u1`, `u2`, `u4`, `u6` | + `u12` (GUEST_ID, 11 записей); количества записей 684 / 23 988 / 79 / 33 | found |
| Id GROUP | включая 23397, 26269, 26270 | эти три исчезли; добавлен 46220; у 35211 нет значения по умолчанию | found |
| Значение по умолчанию 32276 в Android | `info_card, list_card` (этот отчёт) | `info_card, list_card, choices, confirmation` | found |
| Дескрипторы с отличающимся debug-значением | 182 из 482 bool-дескрипторов | 1 108 по всем типам дескрипторов (по-прежнему никогда не читается) | found |
| Корневое поле `MetaConfigFetchMutation` | `xwa2_mobile_config_fetch` | `xwa_wa_meta_config_fetch` в `X/HB8` (doc_id без изменений); старой строки нет | found |
| Пути fetch MobileConfig | только `MetaConfigFetchMutation` (этот отчёт) | + `GuestMetaConfigFetchMutation`, `MobileConfigFetchQuery` (`fetchErlangConfigs`), `MobileConfigConsistencyLoggingQuery`, fetch информации QE | found |
| Опция координатора 36185 | значение 2 ждёт возобновления офлайна | значения 2, 3, 5 ждут | found |
| Интерфейс наблюдателя | 3 колбэка, 46 реализаций | 4 колбэка, 76 реализаций | found |
| Deep link `bugbash` | `min_app_version`, `ready_to_test_time` | JSON `min_versions`; простой хост `whatsapp://bugbash` | found |
| Чаще всего читаемые id | 20548 (511 мест) | количества не воспроизводятся; наибольшее число 29 | found |

### 15.2 Карта id (consumer)

| Роль | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Базовый ридер / основное хранилище / pre-chatd / приватное | `C00D` / `C08J` / `C0D9` / `C0ER` | `X/07T` / `X/07U` (Business `X/07H`) / `X/0CI` / `X/0Dh` |
| Опции чтения | `C00F` | `X/09y` |
| Дескрипторы bool / int / string / JSON / float | `C054909t` / `C055109v` / `C055009u` / `C055209w` / `C1OT` | `X/09d` / `X/09f` / `X/09e` / `X/09g` / `X/1Ek` |
| Менеджер синхронизации, запрос, ответ | `C0D2`, `C27646BzW`, `C28894Cgv` | `X/0CC`, `X/NZx`, `X/OYK` |
| Триггер fetch, push-обработчик | `RunnableC48591z1`, `C1S0` | `X/2Ha`, `X/18M` (Business `X/17x`) |
| Менеджер групп, гейт | `C41861nA`, `C502324k` | `X/21R`, `X/3x2` |
| Таблица Stable ID, фабрика MobileConfig | `C06510El`, `C053409d` | `X/0E0`, `X/08h` |
| MEX fetcher, координатор | `CQN` + `C29448CqB`, `C41251mA` | `X/1qN` (+ `X/HB8`, `X/Ok0`), `X/1qK` |
| Событие WAM exposure, менеджер exposure | `C44051qo`, `C42831om` | `X/28u`, `X/23P` |
| Интерфейс наблюдателя, PQ-наблюдатель | `C0NE`, `CY8` | `X/0Hj`, `X/EfM` |
| Назначение offline-AB, карта информации о пользователе | не названы в 7.1 | `X/Nta`, `X/NZZ` |

Заново не определялись: `C054709r`, `C34081Wt` / `C34091Wu`, `C06460Eg`, `C053809h` (частично: overrides находятся в `X/08h` / `X/095` / `X/091`), `BxP`, `C27952CBv`, `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `C44707Jfc` / `C43414Iwr` / `K49` (pre-chatd; запрос — `X/O52`), `HandlerThreadC12340b0` (разбор логина — `X/0fh`), `N3E` / `AbstractC24817AmY` (загрузчик params-map; имена unit в `X/08h`, путь ассета в `X/WIR`).

### 15.3 Без изменений при перечитывании (found)

Форма запроса (`protocol`, `hash`, `refresh_id`, тип 220, 32 000 мс), имена атрибутов ответа, значение по умолчанию 86 400 с и минимум 600 000 мс, коды ошибок 207 / 304 / 400-503, `ab-props-backup` при обновлении с hash, ключи `ab_props:sys:*`, push-дочерний элемент `abprops` (тег stanza `0xeb`), типизированный разбор при сохранении, опции закрепления первого доступа, результат «debug-значение по умолчанию — мёртвые данные», doc_id **28207206725568030**, событие WAM 5504 и атрибут 4473, флаги 3664 / 6084 / 16206 / 18205 / 24317 / 31830 / 21198, все id, упомянутые в разделе 8 (значения по умолчанию и типы).

---

## 16. Неизвестное

| Тема | Причина |
|------|---------|
| Семантика флагов | имён нет; семантика только там, где её определяет место вызова или другой отчёт |
| Серверное назначение | таргетинг, проценты раскатки, определения экспериментов в клиенте отсутствуют |
| Родительская stanza push-дочернего элемента `abprops` | обработчик зарегистрирован под кодом сообщения 235 (2.27.2.2: тег stanza `0xeb` в `X/18M`); `ib` inferred |
| Связь между `abprops` при логине и аргументом версии триггера | триггер принимает `Integer`; разбор логина устанавливает `AtomicReference`; связь inferred |
| `mc_overrides.json` MobileConfig в release-сборках | код таблицы есть, и сторона чтения обращается к ней первой (2.27.2.2, 7.2); файл не поставляется, Java-записывающей стороны нет; кто мог бы его создать, unknown |
| Условие допуска и путь применения `override-abprops` | причина `abprop_override_not_allowed` существует; записи в хранилище props не найдено |
| Вывод `device_exp_id`, формат `config_expo_key` | не прослежено |
| Биты 0-15 Stable-ID, записи unit `u4`, `int1 >> 16` | значение не выяснено |
| Prefs `31165`, `32010`, флаг `35778`, значение каждого варианта `36185` (2.27.2.2: значения 1-5 ветвятся в `X/2Ha` / `X/1qK`), id конструктора 42418 / 42419 / 43759 / 42714 / 46322 / 46642 | прочитано частично (координатор, конструктор `X/07T`) |
| Поведение 70 id, имеющих только значение по умолчанию, под MobileConfig | типизированная лямбда возвращает нулевые значения (found); влияние на функции не прослежено. 2.27.2.2: неактуально, 0 id только со значением по умолчанию; 10 id только в Stable ID не имеют значения по умолчанию и не прослеживались |
| Семантика delta на стороне сервера | какие props несёт delta |
| Было ли корневое поле MetaConfigFetchMutation переименовано или имя 2.26.41.6 было неверным | `xwa2_mobile_config_fetch` отсутствует в 2.27.2.2; старого дерева для сравнения нет |
| Назначение `GuestMetaConfigFetchMutation`, `MetaConfigNameFetchMutation`, вселенных `PrivateABExpFetcher`, `ab_props:hash_v2` | строки и поля прочитаны, поведение не прослежено |
| Реальный трафик и актуальные выдаваемые значения | только статический анализ |
