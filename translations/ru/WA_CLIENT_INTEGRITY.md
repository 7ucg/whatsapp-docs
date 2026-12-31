<!-- src-sha1: 8b86669c507155d1c5afaf95f8e15c3285975180 -->
# WhatsApp Client Integrity — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-17
**Область:** целостность и аттестация Android-клиента — Keystore key attestation ("blacknoise"), Play Integrity (Java standard API и native classic API), нативная библиотека токенов WASafe, stanza'ы `integrity_payload` / `keystore_attestation`, параметр регистрации `gpia`, самопроверка подписи приложения, флаг источника установки, телеметрия root / эмулятора / модифицированного клиента (`wam_daily`), что блокируется, а что только репортится, что остаётся unknown

---

## 1. Что такое "client integrity" в этой сборке

Единого шлюза не существует. Клиент производит несколько независимых доказательств и сигналов; каждое из них формируется на устройстве и отправляется на сервер. Код, отказывающийся работать на модифицированном, рутованном или пересобранном клиенте, не найден. Все утверждения — результат статического анализа декомпилированного APK (`versionCode 264100600`). Уровни достоверности: **found** = прочитано в коде, **inferred** = выведено, **unknown** = статически не определимо.

Обфусцированные имена привязаны к сборке и были повторно разрешены по стабильным строкам в 2.26.41.6. ID классов и буквы методов в таблицах ниже относятся к 2.26.41.6, если не указано иное; заново разрешённые ID для 2.27.2.2 (versionCode `270200200`, потребитель `com.whatsapp`) приведены в п. 1.1. Версия в заголовке оставлена 2.26.41.6, потому что не каждое утверждение было перепроверено; каждое утверждение, затронутое для 2.27.2.2, несёт inline-пометку. Только статический анализ, вживую ничего не тестировалось.

| Механизм | Производит | Отправляется как | Использование на сервере |
|-----------|----------|---------|-----------|
| Keystore key attestation, внутренний лог-тег `blacknoise` (`C25730yT`) | DER-цепочка сертификатов EC-ключа `AndroidKeyStore` с attestation challenge | stanza `<ib><keystore_attestation>`; передача в native при регистрации; пути passkey и companion-pairing | unknown (не наблюдаемо) |
| Play Integrity, Java standard API (`C45007Jkc`) | Standard Integrity token (`gpia`) | HTTP-параметр регистрации `gpia`; токен companion pairing ("md-pairing") | unknown |
| Play Integrity, native classic API (`libwhatsapp.so`, `WAJIntegrityGpiaStatusRequest`) | Classic Integrity token через JNI | `<ib><integrity_payload>` (Java-sink найден; связь с native-производителем inferred) | unknown |
| WASafe (`libwasafe.so`, `libwasafedeps.so`) | ECIES-подобный зашифрованный blob из переданных вызывающим данных, base64 | unknown sink | unknown |
| Самопроверка подписи приложения (`AbstractC38241gg`, `C27965CCj`) | значение 0/1 | общий атрибут WAM **6251** | unknown |
| Флаг источника установки (`CHH`) | булево значение установщика `com.android.vending` | атрибуты WAM `install_source_official`, **10255** | unknown |
| Флаги состояния устройства (`Cdt` → `C0Fp`) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user` | событие WAM `wam_daily` | unknown |
| Диагностика поддержки (`C00L.A0F`) | тег "rted" | строки "contact-us" / отладочного отчёта | только для поддержки |

Не является аттестацией целостности, не путать (см. п. 11): `com.whatsapp.integrityai` (обнаружение скама на устройстве), `bizintegritysignals`, UI бана WFAC (`com.whatsapp.waffle.wfac`), привязка аккаунта (`com.whatsapp.waffle`).

| Сущность | Имя в 2.26.41.6 | Роль |
|--------|----------------|------|
| Keystore attestation | `C25730yT` | пара ключей, цепочка сертификатов, подписание (`A00`/`A01` alias, `A02` generate, `A03` chain, `A07` sign) |
| Enum режима аттестации | `C02U` | `C02U.A00` = dynamic, `C02U.A01` = static |
| Runnable отправки stanza | `RunnableC48591z1` case 3 через `C41141ly` | отправляет `keystore_attestation` |
| Обработчик подключения | `A01` в обработчике соединения (`smali/X/0Yq`) | планирует `sendKeystoreAttestation` |
| Работа в момент регистрации | `C25810yb`, `KZ2` case 39, `K49.A0s` | статическая аттестация в native, тег `regtime_ka` |
| Предварительный прогрев companion | `H1K` (attestation), `H1J` (Play Integrity) | кэширование цепочки / токена для pairing |
| Обёртка Play Integrity | `C45007Jkc` | подготовка + запрос standard-API |
| HTTP регистрации | `K49` | добавляет `gpia` в параметры запроса |
| JNI-мост | `com.whatsapp.wamsys.JniBridge` | `sendAttestationResult`, `jnidispatch*` callbacks, `wsafeplatform_context` |
| Шлюз подписи | `AbstractC38241gg` | окно версий + SHA-1 сертификата подписи |
| Верификатор подписи | `C27965CCj` | имя пакета + SHA-256 сертификата подписи против встроенных значений |
| Future источника установки | `CHH` | `install_source_official` |
| Событие WAM daily | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | флаги устройства |
| Заполнитель флагов WAM | `Cdt` (smali) | заполняет булевы поля `C0Fp` |
| Хелперы root / эмулятора | `C00L` | `A0F` root, `A0C` эмулятор, `A0B` custom ROM, `A0D` тест-автоматизация (буквы методов изменились в 2.27.2.2, см. п. 1.1) |

### 1.1 Заново разрешённые ID для 2.27.2.2 (found, по строкам и использованию полей в дереве apktool)

ID меняются от сборки к сборке. Каждый ID ниже сопоставлен через те же стабильные строки, ID prop'ов или лог-теги, что и в таблице 2.26.41.6; где класс объединяет много несвязанных случаев (`Oje`, `OjV`, `Oh2`), утверждается только наличие констант, а не принадлежность.

| Имя в 2.26.41.6 | Имя в 2.27.2.2 | Разрешено через |
|----------------|---------------|------------------|
| `C25730yT` (blacknoise) | `X/18X` | `my_personal_mini_pony`, prefs `ka_*`, `attestation-creation` / `-nocertchain` / `-nosign`, props 1934, 2074-2079, 2427, 4878. Буквы методов: `A00` generate (private), `A04` chain (static), `A05` wipe, `A07` gate (prop 1934), `A08` sign. Enum режимов — `X/02A` (соответствие dynamic/static не разрешено заново) |
| `C41141ly` / `RunnableC48591z1` (stanza) | `X/2HN` | строит node `keystore_attestation`, pref `ka_stanza_sent_ts`, props 1935 и 2067, gate `18X.A07()` |
| job обработчика соединения | `X/0b7` | имя job `sendKeystoreAttestation` |
| `K49` (HTTP регистрации) | `X/O52` | `gpia`, `gpia-param-prepare`, `regtime_ka`, props 3753, 4696, 26215 |
| `C45007Jkc` (обёртка Play Integrity) | `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` и `GpiaSuspendingClient` (не обфусцированы) | `setCloudProjectNumber(0x44711c14aa)` = `293955441834` (без изменений), prefs `pref_gpia_prepare_call_count_in_last_interval` / `pref_last_gpia_prepare_call_timestamp`, окно 60000 мс, лимит 5, строки `GPIA_PREPARE_CALL_`, `GPIA_TRIGGER_CALL_` |
| `JCX` / события репортёра ошибок | `X/MrU` | `gpia_at_md_prepare`, `gpia_at_md_generate_attestation`, `ka_at_md_generate_attestation` |
| `H1K` / `H1J` (companion) | `X/Oje` / `X/OjV` (объединённые классы) | props 6430, 6431, 7217 (+6432) в `Oje`; 7006, 7007, 7009, 7010 (+7008) и 6433, 6434 в `OjV`; `md-pairing` в `X/Oqi`, `X/Ovo` и `GpiaLowLatencyClient` |
| `AbstractC38241gg` (gate подписи) | `X/1dT` | SHA-1 строка `OKD31QX-GP7GT780Psqq8xDb15k`, окно версий (см. п. 5.1) |
| `C27965CCj` (верификатор) | `X/MKi` (`A00(pkg, certBytes)`), получение сертификата `X/JQL.A00` | `JQL` также содержит ту же SHA-1 строку; поток верификатора как в п. 5.2 |
| `RunnableC29340CoR` (общие атрибуты) | `X/OhJ` | атрибуты 6251, 10255, 15611 выставляются в одном методе |
| `CHH` (future источника установки) | `X/0xE` (`A01` future) | атрибут 10255; сравнение с `com.android.vending` в `X/OhJ` |
| `C0Fp` / `Cdt` (`wam_daily`) | `X/MpA` (событие, `getEventNameForFalco()` = `wam_daily`) / `X/OXo` (заполнитель полей) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user`, `install_source`; `OXo` выставляет `MpA.A0U/A0V/A0W` |
| `C00L` | `X/00P` | `A0H(telephony helper)` root, `A0E` эмулятор, `A0D` custom ROM, `A0F` тест-автоматизация (`fb.running_sapienz`) |
| `C10V` / `C1Z` / `C28049CFz` / `KH2` | `X/18P` / `X/Nc7` / `X/NvK` / `X/WaB` | `DC-RTED ` + `DC-BACRM `, `rted ` + `nw-wap `, `register-phone-rtd`, `ExtraDeviceInfoCollector` |
| `JniBridge` | `com.whatsapp.wamsys.JniBridge` (без изменений) | `sendAttestationResult`, `safety-net-attestation`, `integrity_payload`, `wsafeplatform_context`, `jvidispatchIOO` |

---

## 2. Keystore key attestation ("blacknoise")

### 2.1 Генерация ключа (`C25730yT.A02`)

Полностью зависит от ab-prop **1934** (`A06()`, по умолчанию `true`). (2.27.2.2: в `X/18X` видны те же ID prop'ов 1934, 2074, 2075, 2076, 2078, 2079, 2427, 4878 и те же имена pref `ka_*`, запасной alias `my_personal_mini_pony`, `EC`/`RSA`+`PKCS1`, дайджесты `SHA-256`/`SHA-512` и та же структура challenge; gate теперь `A07()`. Значения по умолчанию не перечитывались.)

| Параметр | Значение | Уровень |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| Назначение ключа | `4` (`PURPOSE_SIGN`), digest'ы `SHA-256`, `SHA-512`, аутентификация пользователя не требуется | found |
| Алгоритм | ab-prop **2076**, по умолчанию `"EC"`; `"RSA"` добавляет padding `PKCS1` | found |
| Алгоритм подписи | ab-prop **2075**, по умолчанию `"SHA256withECDSA"` | found |
| Базовый alias | ab-prop **2074**, по умолчанию `the_well_of_wishes_awaits_in_the_crypt_of_decay`; жёстко заданный fallback `my_personal_mini_pony`, когда prop равен null | found |
| Alias | dynamic: `<base>[_<suffix>]`; static: `<base>_static[_<suffix>]`; suffix = случайный UUID, хранится в prefs `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`, обновляется, если при регенерации находится уже существующий suffix | found |
| Срок действия сертификата | текущее время + ab-prop **2079** секунд (по умолчанию 86400) | found |
| Attestation challenge | устанавливается только на SDK >= 24 | found |
| Device-properties attestation | `setDevicePropertiesAttestationIncluded(true)` на SDK >= 31; при `ProviderException` повтор без него (лог `blacknoise/disbabling device ids att`) | found |

Структура attestation challenge (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 Обновление и throttling

| Pref / prop | Значение | По умолчанию | Уровень |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | dynamic-ключ пересоздаётся, если старше этого значения | 86400 с | found |
| `ka_static_refresh_ts` + ab-prop **4878** | обновление static-ключа | 600 с | found |
| `ka_retried_ts` + ab-prop **2427** | dynamic: попытка регенерации слишком рано -> лог `regeneration attempted too soon, waiting` | 600 с | found |
| `A04()` | удаляет оба alias и обнуляет все prefs `ka_*` | – | found |

### 2.3 Цепочка сертификатов (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`, каждый сертификат через `getEncoded()` (DER), конкатенируются в обратном порядке (root первым, leaf последним) в один массив байт. Пустая цепочка логирует `empty list of certificates found`. Сбои репортятся в error reporter как `attestation-creation`, `attestation-nocertchain`, `attestation-nosign` (found). Тайминг логируется как `att-gen` / `att-sign` (found).

### 2.4 Подписание (`C25730yT.A07`)

`Signature.getInstance(prop 2075)` над переданным вызывающей стороной payload со static-ключом. Отсутствующая запись ключа -> `attestation-nosign` "cannot sign payload, att pair missing". Вызывающие стороны `A07` в декомпилированном коде не найдены (возможны пробелы декомпиляции); куда отправлялась бы подпись — unknown. (Изменено в 2.27.2.2: подписывающий метод — `X/18X.A08(payload, nonce)`, и у него есть вызывающие. `JniBridge.jnidispatchOO` case 4 подписывает массив байт, переданный native-кодом, nonce = байты `X/18W.A0H()`; `X/NrS` (Kotlin) вызывает его и превращает результат в строку через `X/MJZ.A17`. `A08` перед подписью вызывает метод генерации ключа с nonce (условия не прослежены). Что именно подписывает native и куда уходит подпись: unknown. found для мест вызова.)

### 2.5 Четыре потребителя цепочки

| № | Триггер | Режим | Nonce | Sink | Уровень |
|---|---------|------|-------|------|------|
| 1 | Подключение к серверу (`handleConnected` в обработчике соединения, имя job `sendKeystoreAttestation`) | dynamic (`C02U.A00`) | публичный static-ключ клиента (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` через `C10140Tq.A0X(node, 6)` | found |
| 2 | Регистрация (`K49.A0s`, job `regtime_ka`, runnable `KZ2` case 39) | static (`C02U.A01`) | публичный static-ключ клиента | `JniBridge.jvidispatchIOO(1, ctx, chain)` в native, с retry/backoff (ab-props **2863** 1000 мс, **2864** 5 попыток); `K49.A0s` ждёт до ab-prop **4696** (1880 мс), когда это требуется | found (использование в native — unknown) |
| 3 | Начало регистрации companion (`C0YS` `startcompanionreg` -> `H1K.A00`) | dynamic | публичный static-ключ клиента | кэшируется в `H1K` (поле `A02`), обновляется хелпером типа `KeyAttestationLifetimeManager`; зависит от ab-props **6430** (по умолчанию `true`), **7217** (bucket), интервала **6431** (600000 мс), повторов **6433**/**6434** | found (кэш); потребитель кэшированных байт не определён: unknown |
| 4 | Server API пасскея (`I16` case 18, `PasskeyServerApiImpl`) | dynamic | байты, предоставленные сервером | возвращается вызывающей стороне passkey | found (что делает вызывающая сторона — unknown) |

Условие отправки stanza для #1: `A06()` и ab-prop **1935** (по умолчанию `true`), и не чаще раза в ab-prop **2067** секунд (по умолчанию 86400), хранится в pref `ka_stanza_sent_ts`. Пустая (null) цепочка логирует `blacknoise: got null attestation chain in custom stanza` и ничего не отправляет (found). (2.27.2.2: props условия stanza 1935 и 2067, pref `ka_stanza_sent_ts`, job `sendKeystoreAttestation` и имя node `keystore_attestation` снова видны в `X/2HN` / `X/0b7`; потребитель passkey `PasskeyServerApiImpl` по-прежнему присутствует, места вызова потребителей #2-#4 не прослеживались заново. Props 2863/2864 встречаются в объединённом классе `X/Oh2`, 4696 — в `X/O52`, companion-props 6430/6431/7217 — в `X/Oje`; в `X/Oje` появился новый соседний prop 6432, значение unknown.)

Форма stanza (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` также является токеном словаря (второй словарь, `AbstractC40911lb.A01[0]`), поэтому на проводе кодируется как токен (found).

Привязка: поскольку nonce в #1–#3 — это собственный публичный static-ключ клиента (Noise), расширение challenge в цепочке сертификатов несёт идентификационный ключ, связывая аппаратный ключ со static-ключом аккаунта (inferred из выбора nonce; серверная проверка — unknown).

---

## 3. Play Integrity

### 3.1 Java standard API (`C45007Jkc`)

| Параметр | Значение | Уровень |
|------|-------|------|
| API | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| Номер облачного проекта | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| Prepare (`A00(callback, tag)`) | с тегом; пропускается, если провайдер токена уже существует; отказывает без сети; максимум 5 prepare за 60 с (pref `pref_gpia_prepare_call_count_in_last_interval`) | found |
| Request (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`; завершается с ошибкой 1003 без провайдера | found |
| Внутренние коды ошибок (`JCX`) | 1001 нет сети, 1002 слишком много prepare-вызовов, 1003 не подготовлено, 1004 таймаут (`C47238Kk7`), 1005 нет static-ключа (`Kmc`) | found |
| События error reporter (`GKY`) | `ka_at_md_generate_attestation`, `gpia_at_md_prepare`, `gpia_at_md_generate_attestation` | found |

Места вызова prepare (found): `RegisterPhone` (тег `register_phone`), `VerifyPhoneNumber` (тег `verify_phone`), companion pairing (тег `md-pairing`, `H1J`), а также путь повтора в `C41354Hz3`.

(2.27.2.2, found) Обёртка теперь — необфусцированная пара `com.whatsapp.integritysignals.waiutils.GpiaLowLatencyClient` (prepare: `StandardIntegrityManager.prepareIntegrityToken`, номер облачного проекта прежний `293955441834`, не более 5 prepare за 60000 мс в тех же prefs, строковые теги `GPIA_PREPARE_CALL_` / `GPIA_TRIGGER_CALL_`) и `GpiaSuspendingClient` (вариант на корутинах; читает prop 4263 и отслеживает тайминги `_queue` / `_call`). Её хук ошибок принимает теги `md-pairing` и `debugtool`. Класс на стороне регистрации `com.whatsapp.registration.core.integritysignals.*` оборачивает запрос в корутину с `caller_budget_ms` = prop 4263 и меткой ошибки `on_failure_exception/1004` (1004 = таймаут в таблице кодов 2.26.41.6; соответствие inferred). Новы ли `GpiaLowLatencyClient` / `GpiaSuspendingClient` в 2.27.2.2 по сравнению с 2.26.49.6: unknown (не сравнивалось). Внутренние коды ошибок 1001-1005 и места вызова `RegisterPhone` / `VerifyPhoneNumber` не перечитывались.

### 3.2 Параметр HTTP регистрации `gpia`

`K49.A0V` добавляет одно поле в карту HTTP-запроса регистрации:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| Параметр | Значение | Уровень |
|------|-------|------|
| Условие | ab-prop **3753**, по умолчанию `false` | found |
| Nonce | base64 (flags 3) публичного static-ключа клиента (`C25710yR.A0H()`); пустой ключ -> ошибка 1005 | found |
| Добавляется в | `checkIfExists` (два пути кода), `verifySecurityCode` | found |
| Другие запросы (запрос кода, финальная регистрация) | `A0V` там в декомпилированном коде не вызывается | found (отсутствие в декомпиляции) |
| Метрика тайминга | `gpia-param-prepare` | found |

Значение по умолчанию `false` означает, что параметр отправляется только тогда, когда сервер включает prop 3753. Требуется ли он сервером регистрации — unknown.

(2.27.2.2, found) По-прежнему в `X/O52` за prop **3753**, ключ карты `gpia`, метрика времени `gpia-param-prepare`. Изменилось: запрос теперь идёт через корутины Kotlin (помощник `X/OvP` и Kotlin-класс запроса подают его; бюджет — prop 4263), а значение в карте — `byte[]`, полученный из строки токена (`X/7RG.A1U(String)`), а не `String`, как показано выше; кодировка байт не читалась (inferred UTF-8). Prop **26215** по-прежнему виден в `X/O52`; prop **4696** тоже (ожидание `regtime_ka`).

### 3.3 Токен companion pairing

`H1J` (управляется через `A07(...)`, prop **7006** по умолчанию `false`, интервал **7007** = 21600000 мс) готовит ("md-pairing"), а `I16` case 3 запрашивает токен с nonce = base64(публичный static-ключ, flags 3), таймаут prop **7010** (1000 мс). Сбои логируются как `gpia_at_md_prepare` / `gpia_at_md_generate_attestation`. Потребитель токена не определён (unknown).

### 3.4 Native classic API и `integrity_payload`

Строки в `libwhatsapp.so` (found): `WAJIntegrityGpiaStatusRequest`, `WAJIntegrityGpiaStatusRequestAttributes`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, а также JNI-сигнатуры для `IntegrityManagerFactory.create(Context)`, `IntegrityTokenRequest.Builder` (`setNonce`, `setCloudProjectNumber`), `IntegrityManager.requestIntegrityToken`. Таким образом native-код сам управляет Play Integrity (classic request) через JNI.

Java-sink (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

(2.27.2.2, found) В `libwhatsapp.so` по-прежнему есть все строки `WAJIntegrityGpiaStatusRequest*`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`, `safesignals/prepare` / `safesignals/generate` и `WASafeSignalsStub`; Java-приёмник в `JniBridge` (`integrity_payload`, `safety-net-attestation`, `sendAttestationResult`) не изменился. Эта же библиотека содержит также строки `WAJIntegrityDataStore*`, `WAJIntegrityEncryptionUtils`, `WAJIntegrityHashUtils`, `_WAJIntegrityCreateEncryptedAES256CBC`, `_WAJIntegrityHashCreateFileSHABase64EncodedData` (присутствуют; новые ли они по сравнению с 2.26.41.6 и что защищают: unknown; назначение только по именам, inferred).

Строка типа метрики `safety-net-attestation` — это устаревший лейбл; API SafetyNet не используется (см. п. 10). Утверждение "native `WAJIntegrityGpiaStatusRequest` производит строку `integrity_payload`" является **inferred** по именам; цепочка вызовов внутри зачищенного (stripped) native-кода не трассировалась. Что запускает native status request (расписание клиента vs запрос сервера) — unknown.

Native читает ab-props через `jnidispatchIII(feature, kind)`; сопоставленные ID (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` возвращает строковый ab-prop **10266** (по умолчанию пустая строка). Назначение этих prop'ов — unknown. (2.27.2.2: prop 10266 по-прежнему читается в `JniBridge`; таблица соответствий `jnidispatchIII` не перечитывалась.)

### 3.5 Другие потребители Play Integrity

| Класс | Использование | Уровень |
|-------|-----|------|
| `JK4`, `KM0` семейство | SDK reCAPTCHA Enterprise (`recaptcha.net`) со своим `StandardIntegrityManager`; результат идёт в HTTP-параметр `recaptcha` (`K49.A0Z`), если присутствует | found |
| `KLL`, `KLN`, `C42885In8`… | встроенная реализация Play Core integrity (код библиотеки) | found |

---

## 4. Нативная библиотека WASafe

### 4.1 Java-сторона

| Хук | Поведение | Уровень |
|------|-----------|------|
| `jnidispatchI(4)` | загружает `libwasafe.so` (`"wasafe"`), логирует `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` при `UnsatisfiedLinkError` | found |
| `jnidispatchI(5)` | возвращает pref `runtime_override` из SharedPreferences `wsafeplatform_context`, иначе константу `1090327562` (изменено в 2.27.2.2: константа — `1142674896` = `0x441bd5d0`) | found |
| Атрибут WAM **15611** | та же константа, записана как строка `1090327562` в общих атрибутах (изменено в 2.27.2.2: строка `1142674896`, выставляется в `X/OhJ`) | found |

Значение `1090327562` — unknown (возможная версия: значение runtime / типа детекции WASafe, не подтверждено). (Разрешено в 2.27.2.2, found: `0x441bd5d0` — это build id приложения. Тот же литерал находится в сборщике строки версии `X/00X.A00()` рядом с `"2.27.2.2"` и в поле `build_id` сборщика отчётов об ошибках `X/18P`. То есть "константа" меняется в каждой сборке, не является типом детекции WASafe, а 15611 репортит build id. То, что `1090327562` был build id 2.26.41.6, — inferred отсюда, в той сборке не проверялось.)

### 4.2 `libwasafe.so` (14480 байт, arm64, stripped; сборка 2.26.41.6, в 2.27.2.2 заменена, см. п. 4.2a)

Экспорты: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Импорты: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) и `WASafeDepsCrypto*` из `libwasafedeps.so`.

| Функция | Декомпилированное поведение | Уровень |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | сохраняет `x` (тип детекции) в глобальную переменную, очищает вторую глобальную переменную | found |
| `WASafeSignalsPrepare()` | записывает константу статуса `0x1092` в глобальную переменную; больше ничего не делает | found |
| `WASafeSignalsGetBase64EncodedData()` | пропускает данные/длину контекста через шифрование+base64 (`sub_6a00`) и возвращает `{ptr, len}` | found |

Эта сборка (2.26.41.6) `libwasafe.so` не содержит никакого сбора сигналов (для 2.27.2.2 это неверно, см. п. 4.2a): нет строк root, debugger, hook, эмулятора или путей файлов, и единственный импорт для файловой системы — `stat`. `libwhatsapp.so` также содержит строку `WASafeSignalsStub` и `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` с лог-тегами `safesignals/prepare` и `safesignals/generate` (found). Откуда берутся шифруемые данные — unknown.

#### 4.2a `libwasafe.so` в 2.27.2.2: заглушка заменена реальными проверками (изменено в 2.27.2.2; источник: дельта `native-libs/libwasafe.so` в research archive, `readelf`/`nm`, декомпиляция Ghidra)

| Элемент | 2.26.49.6 (заметка research archive) | 2.27.2.2 | Уровень |
|------|------------------------|----------|------|
| Размер | 12 960 Б | 21 608 Б, sha256 `3a1c8321...e7d9a6`, build-id `b9b9e586...22bb52f874e5` | found |
| Экспорты | 6 | те же 6 имён (`Configure`, `Create`, `GetBase64EncodedData`, `Prepare`, `Release`, `WASafeStatus`) | found |
| Новые импорты libc | | `getauxval`, `__system_property_get`, `strncmp`, `memcmp` (плюс `stat`, `rand`, `srand`, `gettimeofday`, замеченные ранее) | found |
| `WASafeSignalsPrepare` | заглушка, сохраняет `0x1092` | 0x444 байта; принимает аргумент-битовую маску; при установленном бите 0 декодирует 14 строк и выполняет 10 проверок: сравнения системных свойств (коды `0x564d01`..`0x564d07`, четыре из них через классификатор значений с блок-листом из 7 токенов) и три проверки существования через `stat()` (`0x564d08`..`0x564d0a`); срабатывание сохраняет свой код и увеличивает счётчик; без срабатываний сохраняет `0x1092`, как раньше | found (структура) |
| Смысл кодов | | старшая половина `0x564d` — ASCII "VM": читается как маркеры обнаружения виртуальной машины / эмулятора | inferred |
| Имена свойств, пути файлов, токены | | зашифрованы в покое, не декодированы | unknown |
| Защита строк | один декодер (FNV-1a keyed Feistel) | два варианта декодера с новыми константами (`WASafeSignalsCreate` 17 строк, `Prepare` 14, классификатор 8) | found |
| `WASafeSignalsCreate` (0x738 Б) | строит текстовый blob на 240 байт, 13 проверок `stat`, 19 полей, слово состояния последним | та же раскладка; последнее поле теперь несёт результат Prepare, так что зашифрованный токен сообщает, какая проверка сработала | found (связка), inferred (смысл) |
| Конструктор `_INIT_0` | | читает `getauxval(AT_HWCAP)`; на Exynos 9810 (`ro.arch` начинается с `exynos9810`) отключает атомики LSE; не логика безопасности | found / inferred (назначение) |
| Публичный ключ сервера | 32-байтная константа | побайтово идентичен (префикс sha256 `eb99a0d5`), перемещён на смещение файла `0xe4b`; ротация относительно 2.26.36.1 unknown | found |

Следствия: утверждения п. 4.2 "записывает константу статуса `0x1092` и больше ничего не делает" и "нет сбора сигналов" для 2.27.2.2 больше не верны, а утверждение об отсутствии "нет строк root/эмулятора в native" из п. 6.4 ослаблено (строки зашифрованы в покое, поэтому отсутствие открытого текста ничего не доказывает). Что за аргумент передаётся в `Prepare` / `Configure` из `libwhatsapp.so`, каковы свойства и пути и использует ли сервер коды VM: unknown. Ничего из этого не наблюдалось на устройстве.

### 4.3 `libwasafedeps.so`

Экспортирует `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; импортирует mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Структура (found, по импортам и именам): эфемерный случайный ключ, общий секрет с публичным ключом сервера, AES-GCM, base64. Точная кривая и KDF не были повторно декомпилированы для этой сборки; конструкция Curve25519 ECDH + AES-GCM — **inferred**. Значение и ротация публичного ключа сервера — unknown. (2.27.2.2, found: `libwasafedeps.so` — 15 384 Б и имеет тот же sha256, что и сборка 2.26.49.6; экспортирует те же 8 функций `WASafeDepsCrypto*`, импортирует `mbedtls_gcm_*`, `ctr_drbg`, `entropy`, `platform_zeroize` и `MCIBase64EncodeURLSafeCreateASCIIString`, то есть выходная строка — URL-safe base64. Совпадает ли с бинарником 2.26.36.1 / 2.26.41.6: не сравнивалось.)

#### 4.3a Декомпилированная конструкция `WASafeDepsCryptoEncryptBase64` (доказательство: декомпиляция в Ghidra 2.26.36.1 `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` была декомпилирована (а не только выведена по импортам/именам) в выгрузке 2.26.36.1 этих двух библиотек. Приведённое выше предложение "inferred" из п. 4.3 для этой конструкции заменяется: она **found**, статический RE полностью завершён, без использования Frida/runtime-шага:

| Шаг | Операция | Уровень |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 случайных байта, затем clamping Curve25519 (AND-маска младших бит с `0xf8`, OR-установка 6-го бита, очистка верхнего бита) → эфемерный приватный скаляр X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → эфемерный публичный ключ X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH X25519 с публичным ключом сервера, переданным вызывающей стороной (`WASafeDepsCryptoInputSetServerPublicKey`) → общий секрет; эфемерный скаляр затем обнуляется через `mbedtls_platform_zeroize` | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM шифрует данные сигналов (`WASafeDepsCryptoInputSetData`) под ключом, выведенным из общего секрета; длина входных данных ограничена `< 0x2801` (10241 байт) | found |
| 5 | Выход = `ephemeral_pub ‖ AES-GCM ciphertext+tag`, кодируется в base64 — это значение, которое `WASafeSignalsGetBase64EncodedData` (п. 4.2) возвращает как токен | found |

Имена функций приведены как при декомпиляции (`FUN_0010597c` и т. п. — это автоматические имена Ghidra в этой выгрузке, не сопоставленные с символом библиотеки). Остаётся открытым в этой сборке, не определено выше и не переводится в found: KDF из общего секрета X25519 в ключ AES-GCM, вывод nonce для GCM, а также значение/ротация публичного ключа сервера (все unknown, как и в п. 4.3). Конкретные сигналы устройства, шифруемые этой конструкцией, и значения enum `WASafeDetectionType` также unknown — в этой сборке `WASafeSignalsPrepare` является заглушкой (п. 4.2, "записывает константу статуса `0x1092` в глобальную переменную; больше ничего не делает"), поэтому кода сбора сигналов для декомпиляции не наблюдалось; более полная сборка или данные, переданные вызывающей стороной через `...SetData`, несли бы реальные байты сигналов, но не эта. (Изменено в 2.27.2.2: `Prepare` больше не заглушка, см. п. 4.2a; декомпиляция `libwasafedeps.so` из 36.1 всё ещё должна применяться, так как библиотека побайтово идентична сборке 2.26.49.6, но тождество 36.1 и 49.6 не проверялось.)

---

## 5. Самопроверка подписи приложения и источник установки

### 5.1 Условие (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window (2.27.2.2: 270200200 .. 270200208, `X/1dT`)
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

Окно версий начинается с `versionCode` этой сборки (264100600). Результат кэшируется в статическом поле. (2.27.2.2, found: окно — `0x101aed88`..`0x101aed90` = 270200200..270200208 = `versionCode` этой сборки и +8, то есть оно снова меняется с каждой сборкой; SHA-1 строка `OKD31QX-GP7GT780Psqq8xDb15k` не изменилась. Gate — `X/1dT.A00`, результат 1 только когда совпали и окно, и SHA-1.)

### 5.2 Верификатор (`C27965CCj.A00(pkg, certBytes)`)

| Шаг | Поведение | Уровень |
|------|-----------|------|
| 1 | Имя пакета маскируется XOR с 5-байтовым ключом и сравнивается с двумя встроенными байтовыми массивами, которые декодируются в `com.whatsapp` и `com.whatsapp.w4b` | found |
| 2 | Если пакет ни один из них: сразу возвращает `true` | found |
| 3 | Иначе SHA-256 байт сертификата, маскируется XOR и сравнивается с двумя встроенными 32-байтовыми значениями; совпадение -> `false`, несовпадение -> `true` | found |

Декомпиляция этого метода не удалась; шаги прочитаны из дампа инструкций. (2.27.2.2: верификатор — `X/MKi.A00(pkg, certBytes)`, сертификат через `X/JQL.A00`; сравнения XOR-замаскированного пакета и SHA-256 по-прежнему на месте. Встроенные значения заново не сравнивались.)

### 5.3 Потребитель

Внутри `initializeCommonAttributes` WAM (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

(2.27.2.2, found: та же логика в `X/OhJ`: `1dT.A00` = 1, затем `MKi.A00` true даёт 0, false даёт 1; общий атрибут 6251 выставляется там же, рядом с 10255 и 15611.)

Таким образом **6251 = 1** означает "сертификат подписи совпадает с встроенными значениями WhatsApp" (found); 0 означает несовпадение или сборку вне окна (found). Значение только репортится в телеметрию. Ничего в клиенте на него не реагирует (не найдено ни одного пути кода, который читал бы результат для блокировки или деградации). Использование на сервере — unknown.

### 5.4 Источник установки

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, иначе `getInstallerPackageName`) сравнивается с `com.android.vending` (`C18970md`, `RunnableC29340CoR`): хранится в future `CHH.A01`. Репортится как атрибут WAM **10255** и как `install_source_official` в наборах атрибутов логирования (`HO4`, `C08650Nr`, `AbstractC35718FdU`). Также поле `install_source` в `C0Fp` (`wam_daily`). Отдельные использования того же сравнения выбирают установщик модуля Voltron (`AbstractC12860bs`) (found). Результат — это телеметрия плюс маршрутизация загрузки модулей; принуждения (enforcement) не найдено. (2.27.2.2, found: атрибут 10255 выставляется в `X/OhJ` из future `X/0xE.A01`, и `OhJ` содержит литерал `com.android.vending`. `getInstallerPackageName` теперь вызывается из 15 smali-файлов, включая `WhatsAppLibLoader` (лог `load-startup-libs: install source`), `com.facebook.common.dextricks.DexStoreUtils` и 13 обфусцированных классов `X/*`, 7 из которых содержат литерал `com.android.vending`. Что запускает несовпадение там: unknown; принуждения (enforcement) не найдено.)

---

## 6. Сигналы root, эмулятора и модифицированного клиента

### 6.1 Флаги устройства `wam_daily`

`C0Fp` — это событие `wam_daily` (`getEventNameForFalco()`); его поля ниже заполняются в `Cdt` (smali). Репортится, но не принудительно применяется (found).

| Поле | Источник | Уровень |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` (2.27.2.2: `X/00P.A0H(telephony helper)`) | found |
| `is_using_custom_rom` | `C00L.A0B()` (строки ядра/производителя/дисплея: cyanogen, debug, Darky, XDAndroid, MIUI…) (2.27.2.2: `X/00P.A0D()`, тот же список строк) | found |
| `is_whatsapp_plus_user` | успешный `Class.forName("org.acra.ACRA")` (2.27.2.2: литерал `org.acra.ACRA` по-прежнему в `X/OXo`, `X/18P`, `X/Nc7`) (класс отсутствует в этом APK; обычно встраивается сторонними клиентами) | found (проверка); "обычно встраивается" — inferred |
| `is_genymotion` | проверка пакета для региона `com.genymotion.superuser` в `Cdt`; точное условие прослежено частично (2.27.2.2, `X/OXo`: true, когда существует файл `/dev/com.genymotion.superuser.daemon` или установлен пакет `com.genymotion.superuser`) | found (проверка), логика inferred в 2.26.41.6; found в 2.27.2.2 |
| `is_monkeyrunner_running` | источник не определён (2.27.2.2, `X/OXo`: запускает `ps` через `Runtime.exec` и ищет в выводе `com.android.commands.monkey`) | unknown в 2.26.41.6; found в 2.27.2.2 |
| `google_play_services_available`, `google_play_services_version`, `install_source` | присутствуют в том же событии | found |

### 6.2 Эвристика root `C00L.A0F`

Кэшируется в статическом поле. Истина при любом из: `Build.TAGS` содержит `test-keys`; существует `/system/app/Superuser.apk`; исполняемый файл `su` по пути `/system/bin/su` или `/system/xbin/su` (`canExecute`), с дополнительным логированием `app/dly`; эмулятороподобные product/model/manufacturer (`sdk`) или отсутствие SIM/telephony (флаг `z` используется только для суффикса лога, found). Связанные хелперы: `A0C` эмулятор (`generic` brand/device, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` тест-автоматизация (системное свойство `fb.running_sapienz`).

(Изменено в 2.27.2.2, found: все четыре хелпера переехали в `X/00P` с новыми буквами: root `A0H`, эмулятор `A0E`, custom ROM `A0D`, тест-автоматизация `A0F`. Проверки root в `A0H` те же (`test-keys`, `/system/app/Superuser.apk`, `/system/bin/su`, `/system/xbin/su`, лог `app/dly `). Список эмулятора вырос: помимо строк выше он теперь также совпадает с `unknown`, `sdk_google`, `sdk`, `sdk_x86`, `sdk_gphone64_arm64`, `vbox86p`, `emulator`, `simulator`. Список custom ROM по-прежнему содержит `cyanogen`, `debug`, `Darky`, `XDAndroid`, `MIUI` и другие. С какими полями Build сопоставляются строки эмулятора, заново не читалось.)

### 6.3 Где используется `A0F`

| Потребитель | Использование | Уровень |
|----------|-----|------|
| Построитель отладочного отчёта `C10V` | добавляет `DC-RTED` (root) и `DC-BACRM` (custom ROM) в текст диагностики | found |
| Карта диагностики "contact-us" `C1Z` | ключ `diagnostic` = `rted ` (и `nw-wap `, если присутствует `org.acra.ACRA`) | found |
| `C28049CFz` (состояние потока верификации) | контекст "contact-us" `register-phone-rtd` на экране номера телефона | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector` записывает флаг root (`test-keys`, `Superuser.apk`, `su` в `PATH`) в отчёты о крашах | found |

(2.27.2.2: потребители заново разрешены как `X/18P` (`DC-RTED ` через `A0H`, `DC-BACRM ` через `A0D`), `X/Nc7` (`rted `, `nw-wap `), `X/NvK` (`register-phone-rtd`), `X/WaB` (репортёр падений `ExtraDeviceInfoCollector`, `lacrima`), `X/OXo` -> `MpA` (`wam_daily`). Новые места вызова `A0F` (тест-автоматизация) есть в `X/NbW`, `X/MKX`, `ChatTransferActivity` и `SettingsGoogleDrive`; что они с ним делают, не читалось.)

Ни один из них не блокирует регистрацию или обмен сообщениями (found: не найдено ветки, завершающей поток по этим булевым значениям). Учитывает ли сервер флаги `wam_daily` — unknown.

### 6.4 Не найдено

| Проверка | Результат |
|-------|--------|
| Строки Magisk, Xposed (`de.robv`), Substrate, Frida в коде WhatsApp (`libwhatsapp.so`, Java) | не найдено (2.27.2.2: заново не просматривалось; ослаблено, так как новый `libwasafe.so` декодирует свои строки во время выполнения, п. 4.2a) |
| Самопроверка `ro.kernel.qemu`, `FLAG_DEBUGGABLE` | не найдено |
| Список запрещённых пакетов для именованных мод-клиентов (GB, FM, Plus) | не найдено (2.27.2.2: заново не просматривалось) |
| Самопроверка CRC dex / assets | не найдено за этот проход (не искалось исчерпывающе) |
| Проверка ключа, защищённого аппаратно (`KeyInfo.isInsideSecureHardware`) в собственном коде аттестации WhatsApp | не найдено (только в библиотечных классах `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | не найдено нигде в APK (Java, smali, assets, native) (2.27.2.2: `FetchIntegritySignals` и `IntegrityChallengeResponse` по перепроверке research archive по-прежнему отсутствуют в дереве apktool; третье имя заново не искалось; отсутствие в дереве не доказывает, что их нет на стороне сервера или веба) |
| API `SafetyNet` | не найдено (2.27.2.2: `safety-net-attestation` по-прежнему лишь метка метрики в `JniBridge`) |

`isDebuggerConnected` встречается только в детекторе ANR (`SigquitBasedANRDetector`) и хелперах обработки крашей.

---

## 7. Флаги функций и ab-props

| ID | Значение / по умолчанию | Управляет |
|----|-----------------|----------|
| **1934** | `true` | главный переключатель blacknoise (`C25730yT.A06`) |
| **1935** | `true` | отправка stanza `keystore_attestation` после подключения |
| **2067** | 86400 | минимум секунд между отправками stanza |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | базовый alias ключа |
| **2075** | `SHA256withECDSA` | алгоритм подписи |
| **2076** | `EC` | алгоритм ключа |
| **2078** | 32 | длина случайного nonce |
| **2079** | 86400 | срок действия сертификата и секунды обновления dynamic |
| **2427** | 600 | минимум секунд между регенерациями dynamic |
| **4878** | 600 | секунды обновления static |
| **2863** / **2864** | 1000 / 5 | база backoff в момент регистрации (мс) / попытки |
| **4696** | 1880 | ожидание attestation при регистрации (мс) |
| **3753** | `false` | параметр регистрации `gpia` |
| **4263** | 1800 | таймаут запроса `gpia` |
| **6430** | `true` | предварительный прогрев attestation companion (`H1K`) |
| **6431** | 600000 | возраст кэша attestation companion (мс) |
| **6433** / **6434** | 5 / 1000 | попытки / таймаут lifetime-manager attestation companion |
| **7217** | 1 | модуль bucket attestation companion |
| **7006** | `false` | предварительный прогрев Play Integrity companion (`H1J`) |
| **7007** | 21600000 | возраст кэша токена companion (мс) |
| **7009** / **7010** | 5 / 1000 | попытки / таймаут Play Integrity companion |
| **10266** | пустая строка | строка, передаваемая в native через `jnidispatchO(1)` |
| **26215** | `false` | альтернативный путь verifySecurityCode в `K49` (не связано с integrity) |

Значения по умолчанию — это скомпилированные значения; сервер может переопределять ab-props (found: таблица prop; значения сервера — unknown).

Проверка 2.27.2.2 (found для ID, значения по умолчанию не перечитывались): ID 1934, 1935, 2067, 2074, 2075, 2076, 2078, 2079, 2427, 2863, 2864, 3753, 4263, 4696, 4878, 6430, 6431, 6433, 6434, 7006, 7007, 7009, 7010, 7217, 10266 и 26215 все по-прежнему встречаются в классах целостности, перечисленных в п. 1.1 (`X/18X`, `X/2HN`, `X/O52`, `X/Oje`, `X/OjV`, `X/Oh2`, `JniBridge`, клиенты Gpia). ID prop'ов не перенумеровывались; ни один ID из таблицы не сдвинулся. Принадлежность companion-prop'ов (объединённые классы `Oje`/`OjV`) одной функции не разрешена. Новые соседи 6432 и 7008 встречаются рядом с companion-prop'ами (значение unknown).

---

## 8. Ошибочные случаи

| Симптом | Причина | Исправление / примечание |
|---------|-------|-----------|
| Нет stanza `keystore_attestation` | prop 1934 или 1935 false; отправлено в пределах последних 2067 с; пустая цепочка | по дизайну |
| Отчёт об ошибке `attestation-creation` | сбой генерации ключа (`ProviderException`, нет TEE) | повтор позже, ограничен 2427 |
| `attestation-nocertchain` | `getCertificateChain` завершился сбоем или пустая цепочка | – |
| `attestation-nosign` | `A07` вызван без записи static-ключа | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts` в пределах 600 с | ожидание |
| `blacknoise: not boostrapped for reg` | `C25810yb.A00` false в момент регистрации | attestation пропускается для этой регистрации |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | нет сети / > 5 prepare за 60 с / не подготовлено / таймаут / нет static-ключа | внутренние коды (`JCX`) |
| `gpia` отсутствует в запросе регистрации | prop 3753 false или запрос завершился сбоем (пустой результат ставится как пустая строка) | см. п. 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | только лог (2.27.2.2: строка `JniCallbacksAndroidIntegrity/WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` по-прежнему в `JniBridge`) |
| Атрибут подписи 6251 = 0 | пересобранный APK, другой сертификат или сборка вне `264100600..264100608` (2.27.2.2: `270200200..270200208`) | только телеметрия |

---

## 9. Клиенты Baileys / протокольные клиенты

| Параметр | Утверждение | Уровень |
|------|-----------|------|
| Проверки на стороне приложения | Чисто протокольный клиент никогда не выполняет ни один из описанных выше кодов | found (по определению) |
| Stanza `keystore_attestation` / `integrity_payload` | Клиент, который их пропускает, просто не отправляет их; отклоняет ли, ограничивает или помечает сервер такие аккаунты — unknown | unknown |
| Параметр регистрации `gpia` | Опционален по умолчанию (prop 3753 `false`); принуждение на стороне сервера по региону/аккаунту — unknown | unknown |
| Подделка attestation | Цепочка должна быть привязана к корням доверия аппаратуры/Google и содержать challenge; нет клиентского секрета для копирования, валидация живёт на сервере | inferred |
| Известный риск | Серверная политика зависит от данных, которые этот отчёт не может наблюдать (поведение, возраст аккаунта) | unknown |

Исправление: статически вывести не удаётся. Отправка подделанных значений не подтверждается никакими найденными здесь доказательствами.

---

## 10. Ключевые различия

| Не путать | Факт |
|----------------|------|
| Строка метрики `safety-net-attestation` vs SafetyNet | только лейбл; payload поступает из Play Integrity; API SafetyNet в коде не существует |
| `keystore_attestation` vs `integrity_payload` | разные stanza: цепочка сертификатов DER (байты) vs строка токена Play Integrity; разные производители (Java/Keystore vs native/Play) |
| Java `gpia` (standard API, request hash) vs native classic GPIA | разные API и sink'и (HTTP-параметр vs `<ib>`); построение nonce для native-варианта не прослежено |
| Static vs dynamic attestation | static alias `..._static` (регистрация), dynamic alias (после подключения, companion, passkey) |
| Nonce | публичный static-ключ клиента в трёх потребителях; байты сервера в потребителе passkey |
| `blacknoise` vs WASafe | Keystore attestation (Java) vs нативная библиотека зашифрованных blob'ов |
| WASafe vs "сигналы" | `libwasafe.so` 2.26.41.6 ничего не собирает; название подразумевает сигналы, код — нет. Изменено в 2.27.2.2: `Prepare` теперь выполняет проверки системных свойств и `stat` (п. 4.2a), так что название больше не вводит в заблуждение; набор сигналов по-прежнему unknown |
| 6251 vs 10255 | совпадение подписи vs установщик Play |
| `is_whatsapp_plus_user` vs allowlist мод-клиентов | одна рефлективная проверка класса; allowlist не существует |
| `integrityai`, `bizintegritysignals` | функции контента / безопасности бизнеса (обнаружение скама, UI бизнес-сигналов), а не аттестация клиента |
| Build id vs значение WASafe | 2.27.2.2: атрибут 15611 и значение по умолчанию `jnidispatchI(5)` — это build id приложения `1142674896`, а не тип WASafe |
| WFAC / `waffle` | UI бана и привязка аккаунта, не компонент аттестации |
| Репортинг vs принуждение | все найденные результаты root, эмулятора, подписи и установщика — это телеметрия или текст поддержки |

---

## 11. Связанные компоненты, не относящиеся к client attestation

| Компонент | Факты | Уровень |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, загрузка модели (`IntegrityAiModelDownloadCoordinator`, уровень устройства), opt-in UI `ScamDetectionSettingsActivity`; тег хранилища результатов `IntegrityAi/ScamDetectionResultStore`; нативный классификатор по имени `kaleidoscope` не был повторно подтверждён в этой сборке (2.27.2.2: по research archive `kaleidoscope` в `librust.so` читается как валидатор типов файлов вложений, валидаторы zip/gz/PDF/`was` и сопоставление jpeg/png, без строк ban/scam/phishing; "не классификатор целостности" — inferred; `review/ScamVerdictReviewWorker` читает таблицу `integrity_analysis_result`, метки и защищённые действия unknown) | found (структура); нативная часть — unknown |
| `com.whatsapp.bizintegritysignals` | fetcher GraphQL и менеджер для сигналов целостности бизнеса, показываемых в UI | found |
| `com.whatsapp.waffle.wfac` | UI решения о бане (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` и соседние | привязка аккаунта, SSO, кросспостинг, проверка возраста (каталоги 2.27.2.2: accountlinking, age, api, clientcacheprivate, companions, crossposting, deeplink, foagraph, foalinking, integration, reglinkingupsell, sso, wfac; `clientcacheprivate` и `foalinking`, возможно, новые, назначение unknown) | found |

---

## 12. Сквозной (end-to-end) поток

ID классов на диаграмме относятся к 2.26.41.6; эквиваленты для 2.27.2.2 — в п. 1.1. Форма потока не прослеживалась заново от начала до конца в 2.27.2.2; изменения: клиенты Gpia вместо `C45007Jkc`, значение `gpia` в виде `byte[]`, подписывающий метод, вызываемый из JNI (п. 2.4), и не-заглушечный WASafe (п. 4.2a).

```
[Registration screens: RegisterPhone / VerifyPhoneNumber]
    │  C45007Jkc.A00  prepareIntegrityToken (cloud project 293955441834, tag register_phone / verify_phone)
    │  K49.A0s  "regtime_ka": C25730yT.A03(static)  nonce = static pubkey
    │      └── JniBridge.jvidispatchIOO(1, ctx, chain)  ──►  [native wamsys]  (use unknown)
    ▼
[K49 HTTP: exist / verifySecurityCode]
    │  if ab-prop 3753:  gpia = standard-API token, requestHash = b64(static pubkey)
    ▼
[WA registration server]  (validation not observed)

[Connected session]
    │  handleConnected ─► job "sendKeystoreAttestation"
    │  ab-props 1934 && 1935, once per 86400 s
    │  C25730yT.A03(dynamic, nonce = static pubkey) ─ AndroidKeyStore EC key, challenge = ts ‖ 0x1F ‖ nonce
    ▼
<ib><keystore_attestation>DER chain, root first</keystore_attestation></ib>
    ▼
[WA server]  (use unknown)

[Native libwhatsapp]  WAJIntegrityGpiaStatusRequest ─► classic IntegrityManager via JNI   (inferred link)
    │  JniBridge callback sendAttestationResult
    ▼
<ib><integrity_payload>token</integrity_payload></ib>   (node code 194)
    ▼
[WA server]  (use unknown)

[Companion pairing]
    │  C0YS startcompanionreg ─► H1K (chain cache) + H1J (GPIA token, tag md-pairing)
    ▼  consumer of cached bytes/token: unknown

[Telemetry, daily and common attributes]
    │  6251 signature match, 10255 Play installer, 15611 wasafe constant
    │  wam_daily: is_rooted, is_genymotion, is_using_custom_rom, is_whatsapp_plus_user, install_source
    ▼
[WA server]  (use unknown)
```

---

## 13. Неизвестные (Unknowns)

| Вопрос | Почему unknown |
|----------|-------------|
| Серверная проверка и принуждение по любому токену | сторона сервера, трафик не наблюдался |
| Что запускает native `WAJIntegrityGpiaStatusRequest` и как строится nonce | зачищенный native-код не прослежен (декомпилятор для большой библиотеки здесь недоступен) |
| Откуда берутся входные данные WASafe и что означает `1090327562` | производитель не найден в зачищенных native-библиотеках. 2.27.2.2: число — это build id приложения (п. 4.1), разрешено; происхождение данных остаётся unknown (`Create` строит собственный blob на 240 байт, п. 4.2a) |
| Вывод ключа AES-GCM из общего секрета X25519 (KDF) и вывод nonce для GCM в WASafe (п. 4.3a) | повторно не декомпилировано; тела функций после шага ECDH не прослежены |
| Значение/ротация публичного ключа сервера WASafe (п. 4.3a) | передаётся вызывающей стороной через `WASafeDepsCryptoInputSetServerPublicKey`, производитель не найден |
| Конкретные сигналы устройства WASafe и значения enum `WASafeDetectionType` (п. 4.3a) | 2.26.41.6: `WASafeSignalsPrepare` — заглушка (п. 4.2). 2.27.2.2: реальные проверки есть (п. 4.2a), но их имена свойств, пути файлов и токены зашифрованы в покое и не декодированы; реальные аргументы `Configure` / `Prepare` из `libwhatsapp.so` не читались |
| Использование сервером кодов VM WASafe `0x564d01`..`0x564d0a` (п. 4.2a) | свидетельств со стороны сервера нет; прочтение "VM" — inferred по ASCII-старшей половине |
| Использование в native байт attestation времени регистрации | видна только точка входа JNI (`jvidispatchIOO(1)`) |
| Потребители кэшированной цепочки `H1K` и токена `H1J` | места вызова не определены в декомпилированном коде |
| Значение ab-prop 10266 и ID функций `jnidispatchIII` | только значения |
| Источник `is_monkeyrunner_running`, точное условие `is_genymotion` | не прослежено в 2.26.41.6; прослежено в 2.27.2.2 (вывод `ps` содержит `com.android.commands.monkey`; файл демона Genymotion или пакет, п. 6.1) |
| Вызывающие стороны `C25730yT.A07` (подписание) | не найдено в 2.26.41.6; возможны пробелы декомпиляции. 2.27.2.2: вызывающие найдены (`JniBridge.jnidispatchOO` case 4, `X/NrS`, п. 2.4); подписываемый native payload и назначение подписи unknown |
| Существует ли какое-либо принуждение для телеметрических флагов | ветки клиента не найдено; сервер — unknown |
</content>
