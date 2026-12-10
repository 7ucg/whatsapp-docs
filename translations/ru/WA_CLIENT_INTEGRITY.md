<!-- src-sha1: 5b13c3f7b36a9c8020c6b30e797517ca2cfae4d1 -->
# WhatsApp Client Integrity — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-17
**Область:** целостность и аттестация Android-клиента — Keystore key attestation ("blacknoise"), Play Integrity (Java standard API и native classic API), нативная библиотека токенов WASafe, stanza'ы `integrity_payload` / `keystore_attestation`, параметр регистрации `gpia`, самопроверка подписи приложения, флаг источника установки, телеметрия root / эмулятора / модифицированного клиента (`wam_daily`), что блокируется, а что только репортится, что остаётся unknown

---

## 1. Что такое "client integrity" в этой сборке

Единого шлюза не существует. Клиент производит несколько независимых доказательств и сигналов; каждое из них формируется на устройстве и отправляется на сервер. Код, отказывающийся работать на модифицированном, рутованном или пересобранном клиенте, не найден. Все утверждения — результат статического анализа декомпилированного APK (`versionCode 264100600`). Уровни достоверности: **found** = прочитано в коде, **inferred** = выведено, **unknown** = статически не определимо.

Обфусцированные имена привязаны к сборке и были повторно разрешены по стабильным строкам в 2.26.41.6.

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
| Хелперы root / эмулятора | `C00L` | `A0F` root, `A0C` эмулятор, `A0B` custom ROM, `A0D` тест-автоматизация |

---

## 2. Keystore key attestation ("blacknoise")

### 2.1 Генерация ключа (`C25730yT.A02`)

Полностью зависит от ab-prop **1934** (`A06()`, по умолчанию `true`).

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

`Signature.getInstance(prop 2075)` над переданным вызывающей стороной payload со static-ключом. Отсутствующая запись ключа -> `attestation-nosign` "cannot sign payload, att pair missing". Вызывающие стороны `A07` в декомпилированном коде не найдены (возможны пробелы декомпиляции); куда отправлялась бы подпись — unknown.

### 2.5 Четыре потребителя цепочки

| № | Триггер | Режим | Nonce | Sink | Уровень |
|---|---------|------|-------|------|------|
| 1 | Подключение к серверу (`handleConnected` в обработчике соединения, имя job `sendKeystoreAttestation`) | dynamic (`C02U.A00`) | публичный static-ключ клиента (Noise) (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` через `C10140Tq.A0X(node, 6)` | found |
| 2 | Регистрация (`K49.A0s`, job `regtime_ka`, runnable `KZ2` case 39) | static (`C02U.A01`) | публичный static-ключ клиента | `JniBridge.jvidispatchIOO(1, ctx, chain)` в native, с retry/backoff (ab-props **2863** 1000 мс, **2864** 5 попыток); `K49.A0s` ждёт до ab-prop **4696** (1880 мс), когда это требуется | found (использование в native — unknown) |
| 3 | Начало регистрации companion (`C0YS` `startcompanionreg` -> `H1K.A00`) | dynamic | публичный static-ключ клиента | кэшируется в `H1K` (поле `A02`), обновляется хелпером типа `KeyAttestationLifetimeManager`; зависит от ab-props **6430** (по умолчанию `true`), **7217** (bucket), интервала **6431** (600000 мс), повторов **6433**/**6434** | found (кэш); потребитель кэшированных байт не определён: unknown |
| 4 | Server API пасскея (`I16` case 18, `PasskeyServerApiImpl`) | dynamic | байты, предоставленные сервером | возвращается вызывающей стороне passkey | found (что делает вызывающая сторона — unknown) |

Условие отправки stanza для #1: `A06()` и ab-prop **1935** (по умолчанию `true`), и не чаще раза в ab-prop **2067** секунд (по умолчанию 86400), хранится в pref `ka_stanza_sent_ts`. Пустая (null) цепочка логирует `blacknoise: got null attestation chain in custom stanza` и ничего не отправляет (found).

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

Строка типа метрики `safety-net-attestation` — это устаревший лейбл; API SafetyNet не используется (см. п. 10). Утверждение "native `WAJIntegrityGpiaStatusRequest` производит строку `integrity_payload`" является **inferred** по именам; цепочка вызовов внутри зачищенного (stripped) native-кода не трассировалась. Что запускает native status request (расписание клиента vs запрос сервера) — unknown.

Native читает ab-props через `jnidispatchIII(feature, kind)`; сопоставленные ID (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` возвращает строковый ab-prop **10266** (по умолчанию пустая строка). Назначение этих prop'ов — unknown.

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
| `jnidispatchI(5)` | возвращает pref `runtime_override` из SharedPreferences `wsafeplatform_context`, иначе константу `1090327562` | found |
| Атрибут WAM **15611** | та же константа, записана как строка `1090327562` в общих атрибутах | found |

Значение `1090327562` — unknown (возможная версия: значение runtime / типа детекции WASafe, не подтверждено).

### 4.2 `libwasafe.so` (14480 байт, arm64, stripped)

Экспорты: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Импорты: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) и `WASafeDepsCrypto*` из `libwasafedeps.so`.

| Функция | Декомпилированное поведение | Уровень |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | сохраняет `x` (тип детекции) в глобальную переменную, очищает вторую глобальную переменную | found |
| `WASafeSignalsPrepare()` | записывает константу статуса `0x1092` в глобальную переменную; больше ничего не делает | found |
| `WASafeSignalsGetBase64EncodedData()` | пропускает данные/длину контекста через шифрование+base64 (`sub_6a00`) и возвращает `{ptr, len}` | found |

Эта сборка `libwasafe.so` не содержит никакого сбора сигналов: нет строк root, debugger, hook, эмулятора или путей файлов, и единственный импорт для файловой системы — `stat`. `libwhatsapp.so` также содержит строку `WASafeSignalsStub` и `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` с лог-тегами `safesignals/prepare` и `safesignals/generate` (found). Откуда берутся шифруемые данные — unknown.

### 4.3 `libwasafedeps.so`

Экспортирует `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; импортирует mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Структура (found, по импортам и именам): эфемерный случайный ключ, общий секрет с публичным ключом сервера, AES-GCM, base64. Точная кривая и KDF не были повторно декомпилированы для этой сборки; конструкция Curve25519 ECDH + AES-GCM — **inferred**. Значение и ротация публичного ключа сервера — unknown.

#### 4.3a Декомпилированная конструкция `WASafeDepsCryptoEncryptBase64` (доказательство: декомпиляция в Ghidra 2.26.36.1 `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` была декомпилирована (а не только выведена по импортам/именам) в выгрузке 2.26.36.1 этих двух библиотек. Приведённое выше предложение "inferred" из п. 4.3 для этой конструкции заменяется: она **found**, статический RE полностью завершён, без использования Frida/runtime-шага:

| Шаг | Операция | Уровень |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 случайных байта, затем clamping Curve25519 (AND-маска младших бит с `0xf8`, OR-установка 6-го бита, очистка верхнего бита) → эфемерный приватный скаляр X25519 | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → эфемерный публичный ключ X25519 | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — ECDH X25519 с публичным ключом сервера, переданным вызывающей стороной (`WASafeDepsCryptoInputSetServerPublicKey`) → общий секрет; эфемерный скаляр затем обнуляется через `mbedtls_platform_zeroize` | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM шифрует данные сигналов (`WASafeDepsCryptoInputSetData`) под ключом, выведенным из общего секрета; длина входных данных ограничена `< 0x2801` (10241 байт) | found |
| 5 | Выход = `ephemeral_pub ‖ AES-GCM ciphertext+tag`, кодируется в base64 — это значение, которое `WASafeSignalsGetBase64EncodedData` (п. 4.2) возвращает как токен | found |

Имена функций приведены как при декомпиляции (`FUN_0010597c` и т. п. — это автоматические имена Ghidra в этой выгрузке, не сопоставленные с символом библиотеки). Остаётся открытым в этой сборке, не определено выше и не переводится в found: KDF из общего секрета X25519 в ключ AES-GCM, вывод nonce для GCM, а также значение/ротация публичного ключа сервера (все unknown, как и в п. 4.3). Конкретные сигналы устройства, шифруемые этой конструкцией, и значения enum `WASafeDetectionType` также unknown — в этой сборке `WASafeSignalsPrepare` является заглушкой (п. 4.2, "записывает константу статуса `0x1092` в глобальную переменную; больше ничего не делает"), поэтому кода сбора сигналов для декомпиляции не наблюдалось; более полная сборка или данные, переданные вызывающей стороной через `...SetData`, несли бы реальные байты сигналов, но не эта.

---

## 5. Самопроверка подписи приложения и источник установки

### 5.1 Условие (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

Окно версий начинается с `versionCode` этой сборки (264100600). Результат кэшируется в статическом поле.

### 5.2 Верификатор (`C27965CCj.A00(pkg, certBytes)`)

| Шаг | Поведение | Уровень |
|------|-----------|------|
| 1 | Имя пакета маскируется XOR с 5-байтовым ключом и сравнивается с двумя встроенными байтовыми массивами, которые декодируются в `com.whatsapp` и `com.whatsapp.w4b` | found |
| 2 | Если пакет ни один из них: сразу возвращает `true` | found |
| 3 | Иначе SHA-256 байт сертификата, маскируется XOR и сравнивается с двумя встроенными 32-байтовыми значениями; совпадение -> `false`, несовпадение -> `true` | found |

Декомпиляция этого метода не удалась; шаги прочитаны из дампа инструкций.

### 5.3 Потребитель

Внутри `initializeCommonAttributes` WAM (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

Таким образом **6251 = 1** означает "сертификат подписи совпадает с встроенными значениями WhatsApp" (found); 0 означает несовпадение или сборку вне окна (found). Значение только репортится в телеметрию. Ничего в клиенте на него не реагирует (не найдено ни одного пути кода, который читал бы результат для блокировки или деградации). Использование на сервере — unknown.

### 5.4 Источник установки

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, иначе `getInstallerPackageName`) сравнивается с `com.android.vending` (`C18970md`, `RunnableC29340CoR`): хранится в future `CHH.A01`. Репортится как атрибут WAM **10255** и как `install_source_official` в наборах атрибутов логирования (`HO4`, `C08650Nr`, `AbstractC35718FdU`). Также поле `install_source` в `C0Fp` (`wam_daily`). Отдельные использования того же сравнения выбирают установщик модуля Voltron (`AbstractC12860bs`) (found). Результат — это телеметрия плюс маршрутизация загрузки модулей; принуждения (enforcement) не найдено.

---

## 6. Сигналы root, эмулятора и модифицированного клиента

### 6.1 Флаги устройства `wam_daily`

`C0Fp` — это событие `wam_daily` (`getEventNameForFalco()`); его поля ниже заполняются в `Cdt` (smali). Репортится, но не принудительно применяется (found).

| Поле | Источник | Уровень |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` | found |
| `is_using_custom_rom` | `C00L.A0B()` (строки ядра/производителя/дисплея: cyanogen, debug, Darky, XDAndroid, MIUI…) | found |
| `is_whatsapp_plus_user` | успешный `Class.forName("org.acra.ACRA")` (класс отсутствует в этом APK; обычно встраивается сторонними клиентами) | found (проверка); "обычно встраивается" — inferred |
| `is_genymotion` | проверка пакета для региона `com.genymotion.superuser` в `Cdt`; точное условие прослежено частично | found (проверка), логика inferred |
| `is_monkeyrunner_running` | источник не определён | unknown |
| `google_play_services_available`, `google_play_services_version`, `install_source` | присутствуют в том же событии | found |

### 6.2 Эвристика root `C00L.A0F`

Кэшируется в статическом поле. Истина при любом из: `Build.TAGS` содержит `test-keys`; существует `/system/app/Superuser.apk`; исполняемый файл `su` по пути `/system/bin/su` или `/system/xbin/su` (`canExecute`), с дополнительным логированием `app/dly`; эмулятороподобные product/model/manufacturer (`sdk`) или отсутствие SIM/telephony (флаг `z` используется только для суффикса лога, found). Связанные хелперы: `A0C` эмулятор (`generic` brand/device, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` тест-автоматизация (системное свойство `fb.running_sapienz`).

### 6.3 Где используется `A0F`

| Потребитель | Использование | Уровень |
|----------|-----|------|
| Построитель отладочного отчёта `C10V` | добавляет `DC-RTED` (root) и `DC-BACRM` (custom ROM) в текст диагностики | found |
| Карта диагностики "contact-us" `C1Z` | ключ `diagnostic` = `rted ` (и `nw-wap `, если присутствует `org.acra.ACRA`) | found |
| `C28049CFz` (состояние потока верификации) | контекст "contact-us" `register-phone-rtd` на экране номера телефона | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector` записывает флаг root (`test-keys`, `Superuser.apk`, `su` в `PATH`) в отчёты о крашах | found |

Ни один из них не блокирует регистрацию или обмен сообщениями (found: не найдено ветки, завершающей поток по этим булевым значениям). Учитывает ли сервер флаги `wam_daily` — unknown.

### 6.4 Не найдено

| Проверка | Результат |
|-------|--------|
| Строки Magisk, Xposed (`de.robv`), Substrate, Frida в коде WhatsApp (`libwhatsapp.so`, Java) | не найдено |
| Самопроверка `ro.kernel.qemu`, `FLAG_DEBUGGABLE` | не найдено |
| Список запрещённых пакетов для именованных мод-клиентов (GB, FM, Plus) | не найдено |
| Самопроверка CRC dex / assets | не найдено за этот проход (не искалось исчерпывающе) |
| Проверка ключа, защищённого аппаратно (`KeyInfo.isInsideSecureHardware`) в собственном коде аттестации WhatsApp | не найдено (только в библиотечных классах `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | не найдено нигде в APK (Java, smali, assets, native) |
| API `SafetyNet` | не найдено |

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
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | только лог |
| Атрибут подписи 6251 = 0 | пересобранный APK, другой сертификат или сборка вне `264100600..264100608` | только телеметрия |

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
| WASafe vs "сигналы" | `libwasafe.so` этой сборки ничего не собирает; название подразумевает сигналы, код — нет |
| 6251 vs 10255 | совпадение подписи vs установщик Play |
| `is_whatsapp_plus_user` vs allowlist мод-клиентов | одна рефлективная проверка класса; allowlist не существует |
| `integrityai`, `bizintegritysignals` | функции контента / безопасности бизнеса (обнаружение скама, UI бизнес-сигналов), а не аттестация клиента |
| WFAC / `waffle` | UI бана и привязка аккаунта, не компонент аттестации |
| Репортинг vs принуждение | все найденные результаты root, эмулятора, подписи и установщика — это телеметрия или текст поддержки |

---

## 11. Связанные компоненты, не относящиеся к client attestation

| Компонент | Факты | Уровень |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, загрузка модели (`IntegrityAiModelDownloadCoordinator`, уровень устройства), opt-in UI `ScamDetectionSettingsActivity`; тег хранилища результатов `IntegrityAi/ScamDetectionResultStore`; нативный классификатор по имени `kaleidoscope` не был повторно подтверждён в этой сборке | found (структура); нативная часть — unknown |
| `com.whatsapp.bizintegritysignals` | fetcher GraphQL и менеджер для сигналов целостности бизнеса, показываемых в UI | found |
| `com.whatsapp.waffle.wfac` | UI решения о бане (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` и соседние | привязка аккаунта, SSO, кросспостинг, проверка возраста | found |

---

## 12. Сквозной (end-to-end) поток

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
| Откуда берутся входные данные WASafe и что означает `1090327562` | производитель не найден в зачищенных native-библиотеках |
| Вывод ключа AES-GCM из общего секрета X25519 (KDF) и вывод nonce для GCM в WASafe (п. 4.3a) | повторно не декомпилировано; тела функций после шага ECDH не прослежены |
| Значение/ротация публичного ключа сервера WASafe (п. 4.3a) | передаётся вызывающей стороной через `WASafeDepsCryptoInputSetServerPublicKey`, производитель не найден |
| Конкретные сигналы устройства WASafe и значения enum `WASafeDetectionType` (п. 4.3a) | `WASafeSignalsPrepare` в этой сборке является заглушкой (п. 4.2); кода сбора сигналов для декомпиляции нет |
| Использование в native байт attestation времени регистрации | видна только точка входа JNI (`jvidispatchIOO(1)`) |
| Потребители кэшированной цепочки `H1K` и токена `H1J` | места вызова не определены в декомпилированном коде |
| Значение ab-prop 10266 и ID функций `jnidispatchIII` | только значения |
| Источник `is_monkeyrunner_running`, точное условие `is_genymotion` | не прослежено |
| Вызывающие стороны `C25730yT.A07` (подписание) | не найдено; возможны пробелы декомпиляции |
| Существует ли какое-либо принуждение для телеметрических флагов | ветки клиента не найдено; сервер — unknown |
</content>
