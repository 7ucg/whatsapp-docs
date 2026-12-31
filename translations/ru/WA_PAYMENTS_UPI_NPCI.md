<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp Payments: UPI, NPCI OTP Rules and Common Library — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** набор ассетов NPCI Common Library (CL) (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), шаблоны полей во фрагментах base64 и их декодирование, жёстко заданный построитель `salt`, перечисления `credType` и коды ошибок CL, форматы блоков credential/challenge, набор правил автоматического чтения OTP (`npci_otp_rules.json`, оба поколения) и его потребители, эволюция по версиям (2.26.34.4 → 2.26.49.6 → 2.27.2.2), содержимое сборки Business

---

## 1. Обзор

Ввод UPI PIN в Индии и работа с банковскими учётными данными делегированы встроенной библиотеке NPCI в `org.npci.upi.security.*` («CL»). Этот отчёт охватывает **ассеты данных** CL и **форматы блоков credential/OTP**, которые CL принимает и выдаёт. Более широкая функциональность платежей (proto-сообщения, rails, операции GraphQL, архитектура AIDL, криптография привязки устройства, флаги) описана в `WA_PAYMENTS.md` (разделы 3, 6, 10); этот отчёт добавляет только то, чего там нет, и не пересказывает его. doc_ids GraphQL для операций `Upi*` находятся в `WA_GRAPHQL_MEX_IDS.md`.

| Компонент | Где (2.27.2.2) | Роль | Tier |
|---|---|---|---|
| Шаблоны полей | `assets/version.properties` (14 ключей), `assets/version_cl_1.5.properties` (10 ключей) | фрагменты base64 шаблонов сообщений `{[field]\|[field]\|...}` | `found` (декодирование), логика выбора `unknown` |
| Проверка ввода | `assets/validation.properties` | 3 действующих регулярных выражения + закомментированная более богатая таксономия | `found` |
| Пакет строк | `assets/cl-messages_en_us.properties` (2083 B) | 7 меток payinfo, 3 сообщения валидации, текст ошибок `l05`–`l32` | `found` |
| Пустые заглушки | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 пустых ключа) | плейсхолдеры | `found` |
| Правила OTP | `assets/npci/npci_otp_rules.json` (636 B, 7 правил) | набор SMS sender/trigger/OTP regex | `found` |
| Устаревшее поколение | `assets/cl18/*` (старые копии всего перечисленного + файл OTP из 5 правил) | более старое поколение CL, зеркало потребителя `com.whatsapp.npci.cl18.*` | `found` |
| Загрузчик | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | читает `.properties` для `cl-app`, `validation`, `version`, `cl-messages_` + локаль | `found` |
| Построитель salt | `...pinactivitycomponent.o0000O00` | склеивает поля платежа через `\|` из JSON бандла `salt` | `found` (структура) |
| Построитель challenge | `...pinactivitycomponent.o000000O` | блобы с префиксами `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` | `found` (префиксы) |
| UI PIN/OTP | `...pinactivitycomponent.GetCredential` | строит JSON credential, кэширует тип OTP | `found` |
| Потребитель OTP | `...pinactivitycomponent.o000O0O0` | применяет правила OTP | `found` |

Идентификаторы обфусцированных классов относятся к 2.27.2.2, если не указано иное. Данные research archive из старых сборок помечены (сырые ассеты 2.26.34.4, повторная проверка 2.26.49.6). Весь анализ статический (чтение ассетов, строки smali); ничего не перехватывалось в сети и не запускалось. Привязывает ли платёжный поток во время выполнения поколение верхнего уровня или `cl18`, `unknown`.

---

## 2. Инвентарь ассетов по сборкам

### 2.1 Consumer 2.27.2.2 (`found`)

| Файл | Верхний уровень | `cl18/` | Примечания |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | пуст |
| `cl-util.properties` | 11 B (ключи `1`–`4`, пустые значения) | 14 B | нет содержимого |
| `validation.properties` | 570 B | 585 B (CRLF) | оба идентичны по содержимому исследовательской копии 2.26.34.4 (diff без CR пуст) |
| `version.properties` | 1014 B, **14 ключей** | 624 B, 10 ключей | ключи 1–10 идентичны между поколениями (в `cl18` нет завершающего перевода строки); ключи 11–14 только на верхнем уровне |
| `version_cl_1.5.properties` | 577 B, 10 ключей | отсутствует | отличается от `version.properties` только ключом `4` |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | отличается только строка `l30` (6 против 15 значений `credType`) |
| `npci/npci_otp_rules.json` | 636 B, 7 правил | 490 B, 5 правил | раздел 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Проверка | Результат |
|---|---|
| Ассеты CL в `assets/` | только `version_cl_1.5.properties` (побайтово идентичен файлу consumer) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | отсутствуют |
| Ссылки на `org/npci` в smali | нет |
| Состояние Business 2.26.49.6 | не проверялось (`unknown`) |

Таким образом, в этой сборке Business не содержит среды выполнения CL; его код India UPI находится в отдельном пакете `payments.indiaupi.smb.*` (см. `WA_PAYMENTS.md`, раздел 3).

---

## 3. `version.properties`: шаблоны-фрагменты

### 3.1 Заголовок (`found`, 2.26.34.4 и 2.27.2.2 идентичны)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

Две закомментированные строки `1.0=` описывают более старый порядок полей (`commonLibraryVersion`, `componentMessage`, `randomNumber`), который больше не совпадает с закодированной нагрузкой; пометка «Changed Number 4» согласуется с тем, что нагрузку правили после написания комментариев (`inferred`). Расшифровка «Common Library» `inferred` по литералу `[commonLibraryVersion]` и именованию `CLRemoteService`/`cl-`; ни одна строка её не приводит.

### 3.2 Ключи 1–10: срезы по смещениям одной строки base64 (`found`, воспроизведено в 2.27.2.2)

Ключи 1–10 не являются последовательными частями. Каждый из них — точная подстрока base64 шаблона ниже по указанным смещениям (совпали 10 из 10, проверено скриптом на файле 2.27.2.2; те же смещения, что и в декодировании исследования 2.26.34.4):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Ключ | Смещение в base64 | Автономное декодирование (исследование 2.26.34.4) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | не валидный UTF-8 |
| 3 | 33 | не валидный UTF-8 |
| 4 | 85 | не валидный UTF-8 (хвост `...[deviceId]\|[credType]}`) |
| 5 | 39 | ошибка длины |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | ошибка длины |
| 9 | 49 | ошибка длины |
| 10 | 5 | ошибка длины |

Конкатенация ключей 1→10 не восстанавливает строку (чистый текст вперемешку с бинарными данными, негативный результат `found`). Какие срезы выбираются во время выполнения и в каком порядке, `unknown`: загрузчик `OooOOOO` прочитан лишь до вызова `Properties.getProperty`, потребитель фрагментов не прослежен.

### 3.3 Ключи 11–14 (`found`)

| Ключ | Содержимое | Статус декодирования |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | срез шаблона варианта eRupee, смещение 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | срез того же шаблона, смещение 118 (начинается там, где заканчивается ключ 11) |
| 13 | полный base64, с padding | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | полный base64, без padding | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

Ключи 11 + 12, склеенные (с одним фиктивным ведущим символом для выравнивания по границе в 4 символа), декодируются в `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). Это срезы 8-польного шаблона с `[eRupeeWalletAddress]`, вставленным перед `[credType]`; смещения совпадают с `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` как полный шаблон; напрямую декодирован только хвост).

### 3.4 `version_cl_1.5.properties` (`found`)

Тот же заголовок и те же ключи, что в `version.properties`, кроме ключа `4`, который короче (`mVyXXxbZGV2aWNlSWRdfQ==`). Все десять фрагментов совпадают с подстроками шаблона **без** `[credType]` по тем же смещениям:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

Имя файла содержит версию CL `1.5`; имя каталога `cl18` намекает на CL 1.8 (`inferred`; префикс challenge `2.3-v1.8` в разделе 7.2 это подтверждает). Является ли `version_cl_1.5` запасным вариантом, целью отката или мёртвым грузом, `unknown`. Это единственный ассет CL, который поставляет Business.

### 3.5 Словарь полей

| Поле | В 8-польном шаблоне | В ключе 13 | В ключе 14 | В построителе salt `o0000O00` (раздел 4) |
|---|---|---|---|---|
| `txnAmount` | да | да | да | да |
| `txnId` | да | да | да | нет (передаётся аргументом, `inferred`) |
| `payerAddr` / `payeeAddr` | да | да | да | да |
| `appId`, `mobileNumber`, `deviceId` | да | да | да | да |
| `credType` | да | да | да | нет (аргумент, `inferred`) |
| `txnTimestamp` | нет | да | да | да |
| `purposeCode`, `initiationMode` | нет | да | нет | нет |
| `eRupeeWalletAddress` | только ключи 11/12 | нет | нет | да |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | нет | нет | нет | да |

---

## 4. Жёстко заданный построитель `salt` (`o0000O00`, 2.27.2.2, структура `found`)

`o0000O00.OooO00o(Context, String, String, String)` читает JSON бандла `salt` (ключи перечислены ниже) и строит одну строку, склеенную через `|`. Прочитано из smali (без декомпиляции), поэтому соответствие регистров полям `inferred` по порядку инструкций.

| Шаг | Деталь |
|---|---|
| Поля, читаемые из JSON `salt` | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (строки, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (строка) |
| Склейка | `StringBuilder` сначала из двух строковых аргументов (их назначение не прослежено), затем каждое не-null поле с последующим `\|` |
| Порядок добавления (по регистрам, inferred) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (если не пуст), `bioAuthRef` |
| Хвост | завершающий `\|` удаляется, если он последний символ |
| `random` | читается, но на этом пути не добавляется (`inferred`) |
| Передача дальше | результат передаётся вместе со значениями app/trust в `o000oOoO.OooO00o(String,String,String,String)` |

Этот жёстко заданный порядок отличается от шаблонов `version.properties` (которые начинаются с `txnAmount`). Как шаблоны и этот построитель соотносятся (шаблон выбирается по версии CL или шаблон на этом пути не используется), `unknown`. Не отождествляйте шаблоны из ассетов с порядком salt в сетевом обмене.

Второй путь JSON для каждого credential в `GetCredential` (`OooO00o` около литерала `{ "version": "1.0", "credType": "`) читает `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` со значением по умолчанию `""` и разделителем `|` (строки `found`; порядок сборки не прослежен).

---

## 5. `validation.properties` (`found`)

| Ключ | Значение |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Закомментированная (неактивная) таксономия с подставляемыми во время выполнения `[min]`/`[max]`: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. Комментарий в заголовке гласит, что файл «is read by the component and the validation is imposed based on that» (`found`). Использование вариантов с границами где-либо ещё во время выполнения `unknown`. `cl18/validation.properties` (585 B, окончания строк CRLF) после удаления CR идентичен по содержимому файлу верхнего уровня в 570 B (`found`, diff пуст).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Метки и сообщения валидации (`found`)

| Ключ | Текст |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 Таблица ошибок CL `l05`–`l32` (`found`)

`L`-коды, на которые ссылается `o0000O00` (2.27.2.2, число const-string): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, плюс `L40`. `L05`, `L18`–`L23`, `L26` в этом классе не упоминаются (другие классы не просматривались, поэтому использование `unknown`).

| Код | Сообщение | Упоминается в `o0000O00` |
|---|---|---|
| l05 | Technical Issue, please try after some time | нет |
| l06 | Key Code has not been provided in input | да |
| l07 | Error while parsing Key Code from input | да |
| l08 | XML Payload has not been provided in input | да |
| l09 | Error while parsing XML Payload from input | да |
| l10 | Error while parsing Controls from input | да |
| l11 | Error while parsing Configuration from input | да |
| l12 | Salt has not been provided in input | да |
| l13 | Error while parsing Salt from input | да |
| l14 | Error while parsing Pay Info from input | да |
| l15 | Error while parsing Locale from input | да |
| l16 | Unknown error occurred | только код (`L16`, без ключа сообщения) |
| l17 | Trust has not been provided | да |
| l18 | Mandatory salt values have not been provided | нет |
| l19 | Error while parsing mandatory salt values | нет |
| l20 | Trust is not valid | нет |
| l21 | Need to initialize first | нет |
| l22 | Valid SecurePinUrl missing from Cred Allowed | нет |
| l23 | Invalid response received from issuer bank for ATM Pin | нет |
| l24 | CredType is missing | да |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | да |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | нет |
| l27 | CredType and TransactionId should be an array | да |
| l28 | TransactionId count is not same as CredType | да |
| l29 | TransactionId can not be same | да |
| l30 | Invalid cred type. Supported-[...] (раздел 6.3) | да |
| l31 | Transaction Id is missing | да |
| l32 | Invalid Controls combo received. | да |
| `L40` | `Lite or Biometric key not found` (литерал в коде, **без** ключа в бандле) | да (новое по сравнению с бандлом 2.26.34.4) |

Условия срабатывания, замеченные в том же методе (`inferred` по проверкам `String.contains`, поток управления не декомпилирован): `L32` срабатывает, когда строка controls содержит и `AADHAAR`, и `ATMPIN`; `L40` срабатывает, когда она содержит `BIOAUTH`, `ARQC` или `IDENTITY`, а ключа `NPCI-LITE` нет. Остальные триггеры (что вызывает `L25`, `L28` и т. д.) не прослежены.

### 6.3 Значения `credType` по поколениям (`found`)

| `credType` | бандл `cl18` (6 значений) | бандл верхнего уровня (15 значений) |
|---|---|---|
| `setMpin` | да | да |
| `changeMpin` | нет | да |
| `pay` | да | да |
| `collect` | да | да |
| `reqBalChk` | да | да |
| `reqBalEnq` | да | да |
| `mandate` | нет | да |
| `binding` | да | да |
| `kyc` | нет | да |
| `setTpin` | нет | да |
| `changeTpin` | нет | да |
| `logs` | нет | да |
| `clsync` | нет | да |
| `walletsync` | нет | да |
| `mandateUpiLite` | нет | да |

Правила комбинаций из `l25`/`l26` (текст сообщений `found`): `pay` или `collect` должны сопровождаться `reqBalChk`; `credType` и `TransactionId` — массивы одинаковой длины с различными id транзакций (`l27`–`l29`). Код принудительного применения не прослежен. Новые значения соответствуют функциям, описанным в других отчётах: `mandate` (мандаты UPI), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, см. `WA_PAYMENTS.md`, раздел 4), `walletsync` и поле шаблона eRupee (рельс CBDC, тип сервиса `ERUPEE`, раздел 7.2). Соответствие `credType` конкретным операциям GraphQL не установлено (`unknown`).

---

## 7. Блоки credential и challenge как они найдены

### 7.1 Входной бандл `GetCredential` (`found`, одинаковые ключи в обоих поколениях)

| Ключ бандла | Содержимое |
|---|---|
| `keyCode` | код ключа NPCI (ошибка `l06`/`l07`, если отсутствует/не разбирается) |
| `keyXmlPayload` | XML-нагрузка открытого ключа NPCI (`l08`/`l09`) |
| `controls` | JSON управления credential (`l10`; комбинации проверяются, `L32`/`L40`) |
| `configuration` | конфигурация UI/поведения (`l11`) |
| `salt` | JSON полей платежа из раздела 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | поля отображения для строк `payinfo.*.label` (`l14`) |
| `trust` | токен trust (`l17`/`l20`) |
| `languagePref` | локаль (также pref `org.npci.upi.language.pref`; `l15`) |

Роли `keyCode`/`keyXmlPayload`/`trust` следуют словарю NPCI и тексту ошибок; сами нагрузки не проверялись (`inferred`).

### 7.2 Префиксы строк challenge/credential в `o000000O` (2.27.2.2, литералы `found`)

| Литерал префикса | Литерал сервиса/режима рядом | Значение (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | стандартный challenge/credential UPI CL, тег протокола |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | вариант UPI Lite |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | вариант с токеном (именование CL 1.9) |
| (литерала префикса нет) | `NPCI-ERUPEE` | тип сервиса eRupee, типы `CLServices` `UPI`/`ERUPEE` согласно `WA_PAYMENTS.md`, раздел 6.4 |

`o000000O` также содержит имена полей JSON `txnId` и `credential` и регулярное выражение `\{([^}]*)\}`. Устаревшее поколение несёт простой тег `2.3-v1.8|` (`X.UbX.getChallenge`, `X.VMx`, см. `WA_PAYMENTS.md`, раздел 6.4). Шаги шифрования/подписи за каждым префиксом здесь повторно не прослеживались (криптография привязки устройства: `WA_PAYMENTS.md`, раздел 6.2).

### 7.3 JSON для каждого credential и ключа устройства (`GetCredential`, литералы `found`)

Строковый шаблон блока ключа устройства (собран из литералов в `GetCredential.OooO00o(String,String,String)`, результат преобразуется помощником base64 `X.ClE.A1B`):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Поле | Значение | Tier |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (ключ EC P-256, а не ключ привязки устройства RSA-2048 из `WA_PAYMENTS.md` 6.2) | литерал `found`; что именно несёт `keyValue`, `inferred` (открытый ключ, base64) |
| `ki`, `timestamp` | строки от вызывающего | слоты `found`, семантика `inferred` |

Второй литерал `{ "version": "1.0", "credType": "` встречается примерно на 1000 строк ниже в том же классе (сборка credential с полями salt из раздела 4); он не прочитан до конца (полная форма `unknown`).

Другие литералы в той же activity (`found`): поля записи controls `type`, `subtype`, `dLength`; значения `subtype` `MPIN` (с `setMpin`) и `NMPIN` (с `changeMpin`) встречаются рядом со строками типов credential (связь `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; ключи конфигурации повторной отправки OTP `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (кладётся в JSON controls в `o0000O00`).

---

## 8. Правила автоматического чтения OTP от NPCI

### 8.1 Два файла, одна схема (`found`)

Схема правила: `sender` (массив regex), `message` (regex/подстрока-триггер), `otp` (regex). Каждое правило в обоих файлах имеет `sender: ["[a-zA-Z]+"]` и `otp: "\\d{6}"`; различается только `message`. Ни номеров телефонов, ни названий банков, ни коротких кодов в файлах нет.

| # | триггер `message` | `cl18/` (490 B, 5 правил) | Верхний уровень (636 B, 7 правил) | Порядок на верхнем уровне |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | да (позиция 5) | да | 1 |
| 2 | `is your OTP` | да (1) | да | 2 |
| 3 | `OTP is` | да (2) | да | 3 |
| 4 | `OTP for UPI` | нет | да (новое к 2.26.49.6) | 4 |
| 5 | `UPI PIN` | нет | да (новое к 2.26.49.6) | 5 |
| 6 | `one time password is` | да (3) | да | 6 |
| 7 | `is your one time password` | да (4) | да | 7 |

Файл 2.26.34.4 (5 правил) равен копии `cl18` (`found`, research archive). Ассет не менялся между 2.26.49.6 и 2.27.2.2. Только правила 1 и 4–5 имеют явную форму regex (подстановки `.*` в правиле 1); остальные — буквальные подстроки, которые также разбираются как regex.

### 8.2 Потребители (`found`)

| Аспект | Устаревший `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | Новый `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Путь к ассету | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` передаётся в `o0000Ooo.OooO00o(String, Context)`, который добавляет префикс `"npci/"` и вызывает `AssetManager.open` |
| Читаемые ключи правил | `sender`, `message`, `otp`, `\d{` | только `sender`, `message` (литерала `"otp"` в классе нет) |
| Извлечение OTP | regex `otp` из правила (`\d{6}`); длина `i`, переданная вызывающим, строит `\d{` + `i` + `}` вместо него (закрытие построителя выведено из прочтения 2.26.34.4) | жёстко заданное `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b`, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Сопоставление sender/message | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | то же, через `X.UZI.A1T(regex, input)` |
| Классификация | тело содержит `Aadhaar`/`AADHAAR` → pref `otp_type_aadhaar`, иначе `otp_type_bank` | те же ключи; также упоминаются в `GetCredential`, `o000OO00$OooO0OO` и устаревшем `s` |

Следствие для поведения (`found`): в новом потребителе файл правил лишь определяет, **совпадает ли** SMS; гибкость числа цифр (4/6/8/10/12) задаётся кодом, поэтому `\d{6}` из файлов там — мёртвые данные. В более ранней заметке по 2.26.49.6 разделитель альтернации записан как `/`; литерал 2.27.2.2 использует `|` (описка в старой заметке, не изменение сборки).

Правила — лишь удобство автоматического чтения: OTP выдаёт банк/NPCI, на стороне клиента он только извлекается и кэшируется в SharedPreferences для UI PIN/регистрации. Ничто здесь не генерирует и не проверяет OTP (`found` для пути извлечения; проверка на стороне сервера в банке `inferred`).

### 8.3 Манифест и ограничения

| Пункт | Состояние | Tier |
|---|---|---|
| `android.permission.RECEIVE_SMS` | объявлено (строка 156 манифеста) | `found` |
| `android.permission.READ_SMS` | отсутствует | `found` |
| Питает ли `RECEIVE_SMS` поток NPCI или OTP приходит другим механизмом (например, API пользовательского согласия) | не прослежено | `unknown` |
| Какой бандл (верхнего уровня или `cl18`) выбирается во время выполнения | не прослежено | `unknown` |

`GetCredential` также содержит эквивалентный `AQR` путь результата OTP: литералы AIDL `execute` `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (binder cl18, соответствие `inferred` в `WA_PAYMENTS.md`, раздел 6.4).

---

## 9. Эволюция

| Пункт | 2.26.34.4 (исследование research archive) | 2.26.49.6 (повторная проверка research archive) | 2.27.2.2 (эта проверка) |
|---|---|---|---|
| Ключи `version.properties` | 10 | 14 (ключи 11–14 новые) | 14, без изменений |
| Значения `credType` в `l30` | 6 | 15 | 15 (без изменений); `cl18` сохраняет 6 |
| Каталог `cl18/` | отсутствует (ассеты на верхнем уровне) | есть, устаревшие копии | есть, `cl18/version.properties` 624 B |
| Правила OTP | 5 | 7 | 7 |
| Потребитель OTP | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + устаревший `u` | `o000O0O0` в `smali_classes15`; устаревшие `u`/`s` в `com.whatsapp.npci.cl18` разнесены по `smali_classes6/10/13/14/15` |
| Загрузчик properties | не найден | `OooOOOO` (`smali_classes11`) | `OooOOOO` в `smali_classes15`; логика локали и префикс `cl-messages_` находятся в `OooOOOO`, открытие `cl-messages_en_us.properties` — фиксированная константа в классе-исключении `OooOo00` |
| Аппаратная аттестация (`setAttestationChallenge`) в новом поколении | н/д | н/д | есть (`WA_PAYMENTS.md`, раздел 6.4) |
| Ассеты CL в Business | не проверялось | не проверялось | только `version_cl_1.5.properties` |

Dex-раздел, в котором находится класс, меняется от сборки к сборке; идентификаторы классов нестабильны. При переходе на новую сборку находите их заново по строкам (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`).

---

## 10. Подводные камни и ключевые различия

| Симптом / путаница | Причина | Решение / примечание |
|---|---|---|
| Порядок шаблона из `version.properties` принимают за порядок salt в сетевом обмене | построитель salt `o0000O00` жёстко задаёт другой порядок полей (раздел 4) | рассматривайте шаблоны ассетов и построитель отдельно; связь `unknown` |
| Предположение, что OTP только из 6 цифр | устаревший потребитель по умолчанию использует `\d{6}`, новый принимает 4/6/8/10/12 цифр | для 2.27.2.2 используйте regex нового потребителя |
| «5 правил OTP» из темы research archive 2.26.34.4 | активный файл содержит 7 правил с 2.26.49.6; файл из 5 правил — копия `cl18` | указывайте по поколениям |
| Предположение, что шаблоны `eRupeeWalletAddress`/`purposeCode` декодированы полностью | ключи 11/12 декодируются только как хвост; 13/14 полные | раздел 3.3 |
| JSON ключа устройства `ECwithSPEC256r1` принимают за ключ привязки RSA | разные пути литералов; RSA-2048 `CN=NPCI_CERT` находится у вызывающих `X.UZJ.A0l` | `WA_PAYMENTS.md`, раздел 6.4 |
| Текст ошибок CL приравнивают к кодам, выданным NPCI | `L`-коды — строки внутри библиотеки; через границу AIDL коды не проходят, кроме булевых значений (`WA_PAYMENTS.md`, раздел 12.4) | сообщение на стороне WhatsApp берётся из булева значения |
| Локаль `cl-messages` | загрузчик пробует `cl-messages_` + `Locale.getLanguage()`, запасной вариант `en_US`; поставляется только `en_us` (`found`) | другие локали `unknown` |

---

## 11. Заметки / ограничения

- Только статика: чтение ассетов дерева consumer 2.27.2.2 и деревьев apktool Business, чтение const-string/потока управления в smali. Никакой декомпиляции классов CL сверх процитированного, никакого перехвата трафика, никакого запуска. Ничто здесь не `tested`.
- Повторно проверено на 2.27.2.2 в этом проходе: размеры ассетов и число ключей, смещения фрагментов (скрипт), декодирование ключей 11–14, diff бандлов `l` между поколениями, файлы правил OTP, наличие строк загрузчика/потребителя, построитель salt `o0000O00`, префиксы `o000000O`, литералы JSON `GetCredential`, набор ассетов Business.
- Повторно не проверялось (взято из research archive): сырые копии ассетов 2.26.34.4 и идентификаторы и расположение классов по версиям 2.26.34.4/2.26.49.6; список методов `CLRemoteService` и криптография привязки устройства (см. `WA_PAYMENTS.md`); поведение `C0315u` в 2.26.34.4.
- Строки авторства в заголовке ассета («Created By - ...») — комментарии-литералы исходника и не несут дополнительных свидетельств.
- Ключи, токены, номера телефонов и данные аккаунтов не цитируются; значения `keyCode`/`keyXmlPayload`/`trust` не читались.

| Неизвестно / не проверено | Почему |
|---|---|
| Как фрагменты `version.properties` выбираются/упорядочиваются во время выполнения | потребитель не прослежен |
| Связь между шаблонами ассетов и жёстко заданным порядком salt в `o0000O00` | не прослежено |
| Какое поколение CL (верхнего уровня или `cl18`) привязывает платёжный поток | не прослежено |
| Какой файл правил OTP читается во время выполнения | не прослежено |
| Питает ли поток OTP `RECEIVE_SMS` (а не `READ_SMS`) | не прослежено |
| Использование `L05`, `L18`–`L23`, `L26` и что вызывает `L25`/`L28`/`L29` | просмотрен только `o0000O00` |
| Полная форма JSON credential помимо блока ключа устройства | второй литерал `credType` не прочитан до конца |
| Полный шаблон base64 для ключей 11/12 (начало не декодировано) | декодируется только хвостовой срез |
| Соответствие `credType` операциям GraphQL | соответствие не подтверждено |
| Состояние ассетов CL Business 2.26.49.6 | дерево Business 2.26.49.6 не проверялось |
| Явна ли область UPI | в properties нет литерала «UPI»; область опирается на словарь (`inferred`) |
