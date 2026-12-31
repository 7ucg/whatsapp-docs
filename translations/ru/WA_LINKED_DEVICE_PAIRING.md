<!-- src-sha1: 9ac0aeae0f85e804ff5ab7d0438508b5e39e4fbd -->
# WhatsApp Привязка связанных устройств — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-17
**Область:** сторона основного устройства при привязке компаньона, QR-поток, поток номер телефона / код привязки, станзы `pair-device` и `pair-success`, ключевой материал, подписанная идентичность устройства ADV и список индексов ключей, список устройств и лимиты, отвязка, ошибки, сравнение с Baileys

---

## 1. Что это такое (технически)

Связанное устройство (компаньон) — это второй endpoint того же аккаунта. Основной телефон авторизует его, создавая ADV (account device verification) подпись над ключом идентичности компаньона. Все утверждения — результат статического анализа декомпилированного APK; ничего не перехватывалось на проводе. Уровень достоверности: **found** = прочитано в коде, **inferred** = выведено из кода, **unknown** = не выяснено.

Обфусцированные имена привязаны к конкретной сборке и были заново определены по устойчивым строкам в 2.26.41.6. Тело отчёта относится к 2.26.41.6; частичная повторная проверка 2.27.2.2 (consumer, статически, 2026-12-31) помечена прямо в тексте и сведена в 1.1; заголовок версии не обновлён, потому что 5.2, 6.2, 8.x и 9.5-9.6 не перечитывались.

| Сущность | Имя в 2.26.41.6 | Роль |
|--------|----------------|------|
| QR/pair-оркестратор | `C45850K0w` (лог-префикс `CompanionDeviceQrHandler`) | парсит QR, строит ADV-протобуфы, отправляет `pair-device` |
| Строитель IQ `pair-device` | `RunnableC46606KYf` | строит IQ |
| Хелпер запроса/ответа `pair-device` | `KRI` (`devicePairRequest/*`) | отправка, повтор, парсинг `device` / `companion-props` / подсказок повтора |
| Маршрутизатор ошибок | `C44661Jem` | маппит код ошибки сервера на UI-callback |
| Парсер строки QR | `C45741Jxy` → `C45423Jrn` | payload QR в данные привязки |
| Разобранные данные привязки | `C44423JaU` | ref, ключи компаньона, adv secret, платформа |
| Утилита ADV | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId, индекс ключа, timestamp, построение и подпись списка индексов ключей |
| Обновлятель списка индексов ключей | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | отправляет подписанный список на сервер |
| Верификатор ADV | `C24230w2` (`DeviceADVInfoHandler`) | проверяет идентичности и списки, увиденные на проводе |
| Обработчик уведомлений о списке устройств | анонимный класс в `C1S0` (`DeviceUpdateNotificationHandler`), `RunnableC29334CoL` | уведомление `devices` |
| Обработчик уведомления о коде привязки | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | notification id 252 |
| Менеджер кода привязки (основное устройство) | `KZ3` (ввод кода, `primary_hello`), `KYB` (`companion_finish`), `C10L`, `C77` | поток pair-code |
| Криптоутилита кода привязки | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF, PBKDF2, base32 |
| Менеджер устройств | `C0XQ` (`companion-device-manager`) | список, логаут |
| Хелпер удаления | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| Обёртка Signal-кривой | `C38851hm` | провайдер `org.whispersystems.curve25519` "best" |
| Протобуф-классы ADV | `C25815BBy`, `C25792BBb`, `C25785BAt`, `C25786BAu`, `BCB` | см. раздел 5 |
| DeviceProps | `C43105IrG` (enum `EnumC25120ArW`) | `companion-props` в результате `pair-device` |
| Client props | `C43107IrI` | дочерний узел `client-props` |
| Тип аккаунта/шифрования | `EnumC32116E1o` | `E2EE` 0, `HOSTED` 1, `NON_E2EE` 2 |

В основном UI существуют три режима входа (`EnumC26221BZl`): `QR_CODE`, `PHONE_NUMBER_AND_CODE`, `EXTERNAL_DEEPLINK_QR_CODE` (found; 2.27.2.2: все три имени по-прежнему присутствуют в `X/Pv4`).

Тот же APK содержит и код регистрации в роли компаньона (конечный автомат `C0YS`, логи `companion/registration/*`). Он вне области этого отчёта; описаны только те части, которые нужны, чтобы объяснить, что получает основное устройство (раздел 9.6).

### 1.1 Карта имён для 2.27.2.2 (consumer, заново определена по строкам; found)

Каждый обфусцированный id в этом отчёте является id из 2.26.41.6, если не указано иное; id меняются от сборки к сборке, и несколько id из 2.26.41.6 теперь обозначают несвязанные классы в 2.27.2.2 (например, `LX/R9f`, `LX/RAN`, `LX/RA1`, `LX/RUe` существуют, но это не сообщения silent-linking). Заново определённые id, сопоставленные по процитированной строке, а не по позиции:

| Роль (id в 2.26.41.6) | id в 2.27.2.2 | Сопоставлено по |
|---------------------|-------------|------------|
| QR/pair-оркестратор (`C45850K0w`) | `X/R1N` | `CompanionDeviceQrHandler/handleQrCode/invalid qr code, missing companion identity key or adv secret`, `Hosted pairing is not supported`, `startPairDevice invalid local ts`, таймаут 32000 мс (`0x7d00`) |
| Строитель IQ `pair-device` (`RunnableC46606KYf`) | `X/RRi` | `defense mode friction triggered`, `pairing for hosted device is not supported on the consumer build`; здесь читаются флаги **29500** (`0x733c`), **18193** (`0x4711`), **28161** (`0x6e01`) |
| Хелпер запроса/результата `pair-device` (`KRI`) | `X/RIx` | `retry-after-challenges`, `retry-with-method`, `shortcake-with-passkeys`, `companion_qr_origin_source`, `retry-ts`, `encryption-metadata`, `client-props`; код результата 219 (`0xdb`), `ttl` 432000 с (`0x69780`), задержка повтора 3000 мс x 3.0 |
| Парсер строки QR (`C45741Jxy`) | `X/QxU` | `linked_devices#`, `invalid ref` |
| Утилита ADV / обновлятель списка индексов ключей / верификатор (`C24270w6` / `C24250w4` / `C24230w2`) | `X/14v` / `X/14u` / `X/14s` | `CompanionDeviceAdvUtil`, `getTimestampSec invalid ts` / флаг **477** (`0x1dd`), `key index list update fails for more than 5 times` / `fail to verify account signature`, `advTimestampMismatch`, `incoming key-index not matching local state` |
| Обработчик уведомлений о списке устройств (анонимный класс в `C1S0`) | `X/14r` (`unknown type of device notification`), `SyncDeviceNotificationRunnable` = `X/F6x` | строки |
| Обработчик уведомления о коде привязки (`C10J`) / сторона hello и `primary_hello` (`KZ3`) / обработка `companion_finish` (`KYB`) / утилита кода привязки (`K1T`) | `X/17f` / `X/RRw` / `X/RQr` / `X/QzP` | `LinkCodeCompanionRegNotificationHandler`, `companion_finish`; `companion hello is null or expired`; `primary identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted`; `CompanionRegWithLinkCodeUtil`, PBKDF2 в `QzP.A02` |
| Хелпер удаления (`C28905Ch6`) | `X/JgR` | `DeviceRemoveRequestProtocolHelper`, `remove-companion-device`, 32000 мс |
| Маршрутизатор ошибок (`C44661Jem`) | `X/RMO` / `X/RMN` (callback'и `onCompanionPlatformRestricted`, `onCompanionTooOld`) | `receive 465 error`; сам метод маршрутизации повторно не прослеживался |
| DDL таблицы устройств (`C1h8`) | `X/29D` | `history_sync_config_protobuf` |
| DeviceProps / PlatformType (`C43105IrG` / `EnumC25120ArW`) | `X/28X` / `X/Q47` | константы `*_FIELD_NUMBER`; ординалы `0x0`..`0x1e` |
| Client props (`C43107IrI`) | `X/PXB` | поля протобуфа (3.6) |
| Тип аккаунта/шифрования (`EnumC32116E1o`) / режимы входа (`EnumC26221BZl`) / символы платформы QR (`EnumC26332BbY`) | `X/DcO` (`A02` = HOSTED) / `X/Pv4` / `X/Pzi` | проверка hosted `(accountType == HOSTED) == (platform == 0x14)` в `R1N`; строковые таблицы enum |

Не определены заново в 2.27.2.2 (остаются с id из 2.26.41.6): менеджер устройств `C0XQ`, обёртка кривой `C38851hm` (стоковый класс `org.whispersystems.curve25519.NativeCurve25519Provider` по-прежнему существует), протобуф-классы ADV `C25815BBy` / `C25792BBb` / `C25785BAt` / `C25786BAu` / `BCB` (раскладки полей повторно проверены в 5.1), константы префиксов `AbstractC051108f`.

Повторно проверено в 2.27.2.2 (статически, `found`): строки парсинга QR, `Canonical Ent Companion Nonce Encrypt` (`QzP`), `shortcake-passkey-handoff-v1` (`X/Qn0`), строки локальных проверок из 3.2, лимит в 5 сбоев и таймауты из 5.3/7.1 (32000 мс), константы задержки повтора `pair-device` (3000 мс, коэффициент 3.0; число повторов 3 не перечитывалось), `ttl` 432000, флаги 477 / 3816 (`0xee8`, `X/17f`) / 15550 (`0x3cbe`) / 18193 / 28161 / 29500, `md_linked_devices_max_devices_limit`, `at_device_limit`, строки лога верификации ADV из 5.5, `device_id should be 99 for hosted device`, алфавит link-code, `invalid-primary-adv-key-length`, `pairing_handoff_proof`. Найденные изменения помечены прямо в тексте (2.27.2.2) в 3.1, 3.6, 3.7, 5.2a, 6.3, 7.2, 9.3, 9.3a, 9.3b и 9.3c.

---

## 2. Пути привязки в общих чертах

| Путь | Триггер на основном устройстве | Основное устройство отправляет | Секрет, связывающий основное устройство и компаньона |
|------|--------------------|---------------|----------------------------------------|
| QR | сканирование `https://wa.me/settings/linked_devices#<payload>` (или `whatsapp://settings/linked_devices#<payload>`) | `iq xmlns=md` `pair-device` | `adv secret` из поля 4 QR |
| Номер телефона + код | `notification` `link_code_companion_reg` стадия `companion_hello`, пользователь вводит 8-символьный код | `primary_hello`, затем (после `companion_finish`) тот же `pair-device` | `adv secret`, выведенный из двух результатов X25519 плюс случайное значение (раздел 4.4) |

Оба пути сходятся на одном объекте `C44423JaU` и одном IQ `pair-device` (found: `KYB` строит `C44423JaU` из бандла `companion_finish` тем же конструктором `C45850K0w.A01`, что и для QR).

---

## 3. QR-поток (сторона основного устройства)

### 3.1 Payload QR

`C45741Jxy.A01` отрезает префикс `https://wa.me/settings/linked_devices#` или `whatsapp://settings/linked_devices#` и URL-декодирует остаток. `A02` разбивает по `,` (found):

| Idx | Содержимое | Кодирование | Использование |
|-----|---------|----------|-----|
| 0 | `ref` | строка | ссылка привязки; ref, начинающийся на `CAPI_`, отклоняется (`invalid ref`) |
| 1 | публичный ключ компаньона | base64 | отправляется как `pub-key`, соль для nonce-ключа (3.4). Имя выведено: статический Noise-ключ (`companion_server_auth_key_pub` в пути кода) |
| 2 | ключ идентичности компаньона | base64, 32 байта, парсер добавляет `0x05` (тип Curve25519) | над ним ставится подпись аккаунта |
| 3 | `adv secret` | base64 | HMAC-ключ для ADV-обёртки |
| 4 | код платформы (опционально) | один символ | маппится на тип платформы; `j` = hosted-устройство |

- Меньше 3 частей: `qrData/processQR/error/invalid_code parts`. Отсутствует ключ идентичности или adv secret (старый 3-полевой QR): `invalid qr code, missing companion identity key or adv secret` → локальный код **-9**.
- Таблица символов платформы (независима от `EnumC26221BZl`, `EnumC26332BbY`): `0` UNKNOWN, `1` CHROME, `2` EDGE, `3` FIREFOX, `4` IE, `5` OPERA, `6` SAFARI, `7` DESKTOP, `8` UWP, `9` OTHER_WEB, `a` IOS_TABLET, `b` IOS_PHONE, `c` IOS_CATALYST, `d` ANDROID_TABLET, `e` ANDROID_PHONE, `f` ANDROID_AMBIGUOUS, `g` WEAR_OS, `i` AR_DEVICE, `j` HOSTED_DEVICE, `k` VR, `l` SMARTGLASSES, `n` WAIL_WAI, `o` WAIL_ALEXA (found). (2.27.2.2: таблица в `X/Pzi` содержит также `h` AR_WRIST (между `g` и `i`; отсутствует в списке выше) и `p` AUTOMOTIVE после `o`; `m` не используется; список 2.26.41.6 выше в остальном не изменился, found.) Используется только для проверки hosted-статуса и логирования (3.2).

### 3.2 Локальные проверки перед отправкой чего-либо

| Проверка | Код | Локальный код |
|-------|------|------------|
| QR содержит ключ идентичности и adv secret | `C45850K0w.A01` | -9 |
| согласованность hosted-флага: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| уже выполняется другая привязка (`kri.A0N`, или менеджер устройств-компаньонов занят) | `A04` | -17 |
| локальный ADV-timestamp валиден (`C24270w6.A00() != -1`) | `A04` | -8 |
| hosted-компаньон | `A04`: `Hosted pairing is not supported` | -10 |
| требуется friction режима защиты | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (повтор с challenges) |

Hosted-привязка блокируется на стороне клиента в этой сборке (`pairing for hosted device is not supported on the consumer build`).

### 3.3 Перед IQ: очистка syncd и индекс ключа

1. Если состояние syncd "грязное" (`sync-manager/shouldCleanUpSyncdOnPairing`), приложение сначала чистит syncd, затем продолжает (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (в `RunnableC46617KYr`):
   - нет сохранённого rawId или индекса: новый случайный rawId, индекс 1;
   - нет привязанных компаньонов: `rawId + 1`, индекс остаётся 1;
   - компаньоны существуют: `currentIndex + 1`; при переполнении rawId + 1 и все устройства разлогиниваются (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (раздел 5.4).

### 3.4 Что строится

В `C45850K0w.A00`, где `E` = ключ идентичности компаньона (32 Б, raw), `P` = пара ключей идентичности основного устройства (Curve25519), `S` = adv secret:

| Шаг | Операция | Уровень |
|------|-----------|------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | подпись аккаунта = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`; префикс `06 00` (hosted `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` оставлена пустой: её добавляет компаньон) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = сериализованный шаг 3, hmac = HMAC-SHA256(key = S, data = байты шага 3), accountType}`; для hosted данные — `06 05 ‖ bytes` | found |
| 5 | `BCB` (ADVKeyIndexList) из `C24270w6.A01`, подписывается `A02` → `ADVSignedKeyIndexList` (5.3) | found |
| 6 | nonce-ключ `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 Б)`, оборачивается как дочерний узел `pem` | found (вывод); назначение inferred |
| 7 | опциональный `encryption-metadata` (`C38898Gvq`): `encrypted_key`, `nonce`, `encrypted_data`, `auth_tag`, из `AuthProofHelper` (шифрование пароля аккаунта, метка `rsa2048`) | found (структура); что это доказывает — unknown |
| 8 | опциональный `client-props` (`C43107IrI`, раздел 3.6) | found |

Детали по шагу 6: узел `pem` помечен `version=1`, `algorithm=rsa2048`, `ttl ts_s = 5 дней`, `key_id=1`, но его дочерний узел содержит `key.getEncoded()` от 32-байтового вывода HKDF (`SecretKeySpec` с алгоритмом `AES-GCM`). Метка и содержимое не совпадают; почему — неизвестно. Использование на сервере выведено (сервер шифрует per-device nonce для компаньона; ср. столбец `companion_meta_nonce`).

### 3.5 IQ `pair-device` (основное устройство → сервер)

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <pair-device>
    <ref>…</ref>                                    <!-- QR field 0 -->
    <pub-key>…</pub-key>                            <!-- QR field 1 -->
    <device-identity>ADVSignedDeviceIdentityHMAC</device-identity>
    <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
    <client-props>…</client-props>                  <!-- optional -->
    <pem version="1" algorithm="rsa2048"><pem>…</pem><ttl ts_s="432000"/><key_id>1</key_id></pem>
    <encryption-metadata version="1" algorithm="rsa2048">…</encryption-metadata>   <!-- optional -->
    <companion_qr_origin_source>1|2</companion_qr_origin_source>
    <challenges><supported><friction variant="1"/><passkey-create/></supported>
                <completed>…</completed></challenges>                              <!-- optional -->
  </pair-device>
</iq>
```

Found: все имена дочерних узлов, значение атрибута `ts` (timestamp списка индексов ключей), таймаут **32000 мс** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source` равен `1` для значения входа 3 и `2` для значения входа 5 (смысл этих целых значений входа неизвестен). Точный порядок дочерних узлов и ветвление `companion_qr_origin_source` частично повреждены декомпилятором; порядок считать непроверенным.

### 3.6 `client-props` (`C43107IrI`)

| Поле | Номер | Тип | Когда установлено |
|-------|--------|------|----------|
| `isChatDbLidMigrated` | **1** | bool | миграция LID в БД чатов завершена |
| `isSyncdPureLidSession` | **2** | bool | присутствует флаг pure-LID syncd |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | флаг восстановления |
| `isHsThumbnailSyncEnabled` | **4** | bool | флаг синхронизации миниатюр истории |
| `subscriptionSyncPayload` | **5** | bytes | строится, когда включена md-синхронизация (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | JID бота мигрирован в БД |
| `companionAddPeerPayload` | **7** | bytes | (2.27.2.2, found: поле в `X/PXB`; присутствует в протобуфе 2.26.45.10, отсутствует в 2.26.41.6; что его заполняет, не прослежено) |
| `isCompanionRegistrationFgsEnabled` | **8** | bool | (2.27.2.2, found: поле существует, начиная с 2.26.45.10; имя наводит на флаг foreground-сервиса для регистрации компаньона, inferred) |
| `isCompanionPairingProgressUiEnabled` | **10** | bool | (2.27.2.2, found: поле существует, начиная с 2.26.47.6; имя наводит на флаг UI прогресса привязки, inferred; поле 9 не определено) |

### 3.7 Обработка результата (`KRI.CFS`)

Дочерние узлы успешного результата (found):

| Дочерний узел | Использование |
|-------|-----|
| `device`, атрибут `jid` | новый `DeviceJid` компаньона; id устройства **99** маппится на hosted-запись платформы |
| `companion-props` | протобуф `DeviceProps` (`C43105IrG`): `os` **1** (строка), `version` **2** (сообщение), `platformType` **3** (enum), `requireFullSync` **4** (bool), `historySyncConfig` **5** (сообщение); (2.27.2.2: также `deviceName` **6**, строка; поля 1-6 повторно проверены в `X/28X`, found) |
| `retry-ts`, атрибут `ts` | сервер просит более новый timestamp; приложение повторяет (`RunnableC46585KXj`) |
| `retry-after-challenges` | дочерние узлы `friction` (атрибут `variant`, должен быть `1`, опционально `location` "lat,lon") или `passkey-create` (атрибут `created`) |
| `retry-with-method` | дочерние узлы `qr-code` или `shortcake-with-passkeys`; если присутствует второй, 32-байтовый ключ передачи (HKDF от adv secret, info `shortcake-passkey-handoff-v1`) сохраняется (`PairingHandoffKeyHolder`), под контролем abprop (2.27.2.2: строка и держатель ключа повторно проверены; ключ позже управляет флагом `handoffSkip`, 9.3c) |

При успехе приложение сохраняет запись устройства `CJY` (случайная 24-байтовая base64-строка, `adv_key_index` = текущий индекс, `requireFullSync`), сохраняет timestamp списка индексов ключей как `adv_timestamp_sec` (`C24270w6.A05`) и запускает состояние синхронизации истории (`C8N`).

Сбой доставки (`Bog`): до **3** повторов, задержка `3000 * 3^(n-1)` мс (3 с, 9 с, 27 с), если включён флаг повтора (found); затем callback ошибки.

---

## 4. Поток номер телефона / pair-code (сторона основного устройства)

### 4.1 Шаги

| # | Направление | Станза / действие | Класс |
|---|-----------|-----------------|-------|
| 1 | компаньон → сервер → основное устройство | `notification` `link_code_companion_reg`, `stage=companion_hello` | `C10J` (id 252) |
| 2 | основное устройство | сохраняет hello, показывает push-уведомление → `CompanionHelloConfirmationActivity` / экран ввода кода | `C10J`, `C77`, `JYJ` |
| 3 | пользователь | вводит 8-символьный код | `LinkedDevicesEnterCodeActivity` |
| 4 | основное устройство → сервер | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (таймаут 120000 мс) |
| 5 | сервер → основное устройство | `notification` `stage=companion_finish` | `C10J` → `KYB` case 0 |
| 6 | основное устройство → сервер | IQ `pair-device` (раздел 3.5) | `C45850K0w` |
| 7 | другие стадии | `refresh_code` (основное устройство просит обновить код, атрибут `force_manual_refresh`) | `C10J` |

### 4.2 Уведомление `companion_hello` (found)

| Дочерний узел | Использование |
|-------|-----|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | эфемерный ключ X25519 компаньона, обёрнутый кодом (4.3) |
| `companion_server_auth_key_pub` | позже становится `pub-key` в `pair-device` |
| `link_code_pairing_ref` | ref сессии (строка) |
| `companion_platform_id` | строка id платформы |
| `companion_platform_display` | отображаемое имя |
| атрибут `should_show_push_notification` | `true` → push-уведомление |

Хранимое состояние (`C77`/`CE4`, JSON в SharedPrefs `companion_reg_with_link_code_companion_hello_info_json`): ref, id платформы, обёрнутый ключ, ключ server auth, срок действия `now + min(360000, flag 3816 * 1000)` мс. Истёкшее или отсутствующее hello → "companion hello is null or expired" (состояние UI 2). Более новое hello с другим ref отменяет предыдущий ref (`KRJ.A00(oldRef, "true")`).

### 4.3 Криптография кода и обёртки (found)

| Пункт | Значение |
|------|-------|
| Код | 5 случайных байт → 8 символов, по 5 бит каждый, алфавит `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 символа, без `0 I O U`) (`K1T.A00`, генерируется компаньоном) |
| Код → ключ | PBKDF2-HMAC-SHA256, **131072** итераций, 256 бит, пароль = символы кода, соль = первые 32 байта обёрнутого блоба (`K1T.A02`) |
| Обёрнутый эфемерный ключ | `[salt 32 ‖ IV 16 ‖ AES-256-CTR шифртекст]`, открытый текст = 32-байтовый публичный ключ X25519; длина должна быть ≥ 48 |
| Ответ основного устройства | основное устройство создаёт свою пару эфемерных ключей, оборачивает свой публичный ключ тем же способом (свежая 32-байтовая соль, 16-байтовый IV, тот же код) |

### 4.4 `primary_hello` и `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

Дочерние узлы уведомления `companion_finish`: `link_code_pairing_wrapped_key_bundle`, `companion_identity_public`, `link_code_pairing_ref`. Обработка на основном устройстве в `KYB`, case 0:

1. `eph = X25519(primary eph priv, companion eph pub)` (сохранён на момент `primary_hello`).
2. Разметка бандла `[salt 32 ‖ nonce 12 ‖ AES-256-GCM шифртекст+тег]`, минимум 44 байта.
3. Ключ = HKDF-SHA256(salt = соль бандла, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 Б).
4. Открытый текст = `публичный ключ идентичности компаньона (32) ‖ публичный ключ идентичности основного устройства (32) ‖ случайное (32)`.
5. Проверки: идентичность основного устройства должна совпадать с собственным ключом идентичности; идентичность компаньона должна совпадать с `companion_identity_public` из уведомления; иначе ref отбрасывается и UI получает состояние ошибки.
6. `adv secret = HKDF-SHA256(salt = 32 нулевых байта, IKM = eph ‖ X25519(приватный ключ идентичности основного устройства, публичный ключ идентичности компаньона) ‖ случайное, info = "adv_secret", 32 Б)` (`K1T.A03`).
7. Ключ передачи = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (также хранится в `C44423JaU`).
8. `C44423JaU` строится с `pub-key` = `companion_server_auth_key_pub`, идентичностью компаньона, adv secret → тот же IQ `pair-device`, что и для QR.

Внешний эфемерный ECDH существует (это IKM для HKDF на шаге 3). В заметке к более ранней сборке говорилось "в этой стадии нет ECDH"; для данной сборки это неверно.

Маркеры ошибок на стороне основного устройства: `getCompanionPairingDataOnCompanionFinish ref not exists`, `decryption fail`, `primary identity doesn't match`, `companion identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. Подписанная идентичность устройства ADV

### 5.1 Поля протобуфа (found, из строк разметки lite-proto)

| Сообщение | Класс | Поле | Номер | Тип |
|---------|-------|-------|--------|------|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (устанавливается компаньоном) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | packed uint32 |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (только hosted) |

Номера полей и wire-типы прочитаны из сгенерированной информации о сообщении; имена совпадают с каноническими ADV-сообщениями. Имена enum: `EnumC32116E1o` значения E2EE 0, HOSTED 1, NON_E2EE 2.

### 5.2 Префиксы подписей и алгоритмы

| Префикс | Константа | Подписываемые/MAC-данные | Подписант | Уровень |
|--------|----------|---------------------|--------|------|
| `06 00` | `AbstractC051108f.A0F` | подпись аккаунта: `‖ details ‖ публичный ключ идентичности компаньона` | ключ идентичности основного устройства | found |
| `06 05` | `A0G` | hosted-вариант подписи аккаунта; также добавляется к HMAC-данным для hosted | ключ идентичности основного устройства / adv secret | found |
| `06 01` | `A0H` | подпись устройства: `‖ details ‖ публичный ключ идентичности компаньона ‖ accountSignatureKey` | ключ идентичности компаньона | found (сторона верификации) |
| `06 06` | `A0I` | hosted-вариант подписи устройства | ключ идентичности компаньона | found (сторона верификации) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | ключ идентичности основного устройства | found |
| `06 07` | `A0K` | non-E2EE ("гибридная") аттестация (`AeaUtils`), не префикс списка индексов ключей | ключ идентичности основного устройства | found |

- Примитив подписи: `C38851hm.A00("best")` загружает `org.whispersystems.curve25519.OpportunisticCurve25519Provider`; `A03` = `calculateSignature(random 64 Б, priv, msg)`, `A01` = `verifySignature` (64-байтовая подпись), `A02` = `calculateAgreement`. Ключи 32-байтовые с байтом типа `5`. То есть подписи Curve25519 из библиотеки Signal curve25519 (в стиле XEdDSA, выведено из выбора библиотеки, а не из названия алгоритма). Выбор провайдера — native или Java — определяется во время выполнения (неизвестно, какой используется на конкретном устройстве).
- HMAC: `HmacSHA256` через `javax.crypto.Mac` (`AbstractC38971i1.A00`).

#### 5.2a Алгоритм подписи подтверждён нативно — `oxidized-curve25519` / XEdDSA (нативная декомпиляция, сборка 2.26.36.1, found)

§5.2 называет примитив только на основании загрузки провайдера с Java-стороны и помечает "в стиле XEdDSA" как выведенное из выбора библиотеки, а не из названия алгоритма. Нативная декомпиляция `libwhatsapp.so` (2.26.36.1) подтверждает это независимо и повышает алгоритм подписи ADV `accountSignature`/`deviceSignature` и `ADVSignedKeyIndexList` до уровня **found**: это **XEdDSA над Curve25519**.

WhatsApp поставляет вторую, ранее недокументированную нативную реализацию Curve25519 — `oxidized-curve25519`, библиотеку на Rust, отличную от стека `org.whispersystems.curve25519` из §5.2 (`C38851hm`/`OpportunisticCurve25519Provider`) и от классической нативной `libcurve25519.so`. Она регистрируется через JNI как `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`). Встроенные в бинарь строки пути исходников на Rust прямо называют алгоритм:

| Путь исходника (найденная строка) | Содержимое |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — конструкция подписи X25519→Ed25519 (схема Signal) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | Верифицируемая случайная функция (VRF), также экспортируемая этой же библиотекой |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | Отображение точек Elligator2 |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | Базовая арифметика поля/точек: **curve25519-dalek 4.1.3** |

(Изменено с 2.26.36.1, дельта нативных библиотек, found по `nm -D`/strings, без декомпиляции: в 2.26.49.6 экспорт `OxidizedCurve25519_nativeRegister` исчез из `libwhatsapp.so`, а крейт `oxidized-curve25519` (`xeddsa_sign`/`xeddsa_verify`, `curve25519-dalek 4.1.3`) находится в `librust.so` и `libwhatsappmerged.so`; `librust.so` в 2.27.2.2 по-прежнему содержит `liboxidized_curve25519_jni.so` и `VEdDSA_25519_SHA512_Elligator2`, а `ed25519-dalek 2.2.0` убран. Адрес `@0x001124fd` выше относится только к 2.26.36.1. Связка sign/verify в 2.27.2.2 не перепроверялась.)

Плюс строковое свидетельство пути верификации (`VerifySignature: …`, `verifySignature`). Итак: подписи account/device ADV (`06 00`/`06 01`/`06 05`/`06 06`) и подпись списка индексов ключей (`06 02`) работают на **XEdDSA над Curve25519**, построенной на `oxidized-curve25519` / `curve25519-dalek 4.1.3` — found, а не выведено из соглашения.

**Всё ещё неизвестно** (не выяснено этим нативным проходом): точные места вызова, связывающие эту нативную библиотеку с кодом подписи/верификации ADV (`C24270w6`/`C24230w2`), не прослежены. Остаётся `inferred`, а не `found`, что цепочка ADV именно вызывает `oxidized-curve25519`, а не какой-то другой путь кода Curve25519/XEdDSA в том же бинаре — `oxidized-curve25519` — просто единственная библиотека в `libwhatsapp.so`, чьи строки называют XEdDSA. Разрешается ли выбор провайдера "best" во время выполнения из §5.2 (`C38851hm`, native vs Java) именно в эту библиотеку, или это несвязанный путь кода, также не прослежено. Вывод IKM из link-code (какой секрет питает HKDF в §4.3) остаётся неизвестным и не связан с этой находкой.

### 5.3 Список индексов ключей

`C24270w6.A01` строит `ADVKeyIndexList`; `validIndexes` — это набор, составленный из (found): одной записи для слота основного устройства (значение 0, когда не в режиме компаньона; условие ветвления inferred), `adv_key_index` каждого сохранённого компаньона (`CJY.A07`) и `currentIndex`. `A02` подписывает `06 02 ‖ details`.

`C24250w4.A00` отправляет его как:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

Таймаут 32000 мс. Условие `A02`: флаг **477** отличен от нуля, компаньоны есть (или режим компаньона), не в режиме компаньона. При сбое увеличивается `adv_key_index_list_update_retry_count`; выше **5** приложение логирует `adv-key-index-list-update … fails for more than 5 times` и разлогинивает всех компаньонов (`C24270w6.A03`). Успех сбрасывает счётчики (`A05`).

### 5.4 Правило timestamp (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`; `now` = скорректированные по NTP часы, `srv` = время сервера. `ts = max(srv, если |srv - now| <= 86400, иначе now, last + 1)`. Если `last + 1 > now + 86400`, значение недействительно (-1, логируется `getTimestampSec invalid ts`), что блокирует привязку с локальным кодом -8. Монотонно в пределах аккаунта (found).

### 5.5 Верификация на проводе (`C24230w2`)

Для любой идентичности устройства, которую видит основное устройство (своих и компаньонов контактов), оно проверяет по порядку (found):

1. ключ идентичности основного устройства известен (сохранён, либо `accountSignatureKey` из списка), иначе `no primary key`;
2. ключ идентичности компаньона парсится (`0x05`+32 Б), иначе `invalid companion public key`;
3. подпись аккаунта над `prefix ‖ details ‖ companion identity`, иначе `fail to verify account signature`;
4. подпись устройства над `06 01 ‖ details ‖ companion identity ‖ accountSignatureKey` (hosted `06 06`), иначе устройство отвергается;
5. список индексов ключей: подпись над `06 02 ‖ details` ключом основного устройства; `adv timestamp` списка должен быть согласован (`advTimestampMismatch`, `advListTimestampInvalid`); несовпадающий входящий индекс ключа сбрасывает локальное состояние (`incoming key-index not matching local state, resetting`); больший индекс для того же устройства, уже присутствующего, отбрасывает более старую запись (`filterDeviceWithKeyIndexList`).

---

## 6. Список устройств, запись и лимиты

### 6.1 Уведомление `devices` (принимает основное устройство)

`notification` с дочерним узлом `add` или `remove` (что-то иное: `unknown type of device notification`). Атрибуты и дочерние узлы (found): `device_hash`, опционально `device_lid_hash` плюс `lid`, записи `device` (jid, индекс ключа), опциональный `key-index-list` (bytes, атрибут `ts`, `expected_ts`). Если уведомление несёт атрибут `offline`, пользователь ставится в очередь для последующей синхронизации; иначе запускается задание синхронизации (`SyncDeviceNotificationRunnable`). Список принимается только если его timestamp не старше хранимого `adv_timestamp_sec` (иначе `local ts is larger than notification one`).

### 6.2 Хранимая запись устройства (таблица `devices`, `C1h8`)

| Группа | Столбцы (found) |
|-------|-----------------|
| Идентичность | `device_id`, `platform_type`, `device_os`, `adv_key_index`, `companion_meta_nonce`, `instrumentation_device_id`, `nickname`, `place_name` |
| Время | `last_active`, `login_time`, `logout_time` |
| Синхронизация | `full_sync_required`, `full_sync_days_limit`, `full_sync_size_mb_limit`, `recent_sync_days_limit`, `storage_quota_mb`, `inline_initial_hist_sync_payload_enabled`, `history_sync_config_protobuf`, `history_sync_access_type`, `on_demand_ready` |
| Возможности | `support_hosted_group_msg`, `support_biz_hosted_msg`, `support_group_history`, `support_call_log_history`, `support_message_association`, `support_add_on_history_sync_migration`, `support_guest_chat`, `support_bot_user_agent_chat_history`, `support_fbid_bot_chat_history`, `support_manus_history`, `support_hatch_history`, `support_cag_reactions_and_polls_history`, `support_recent_sync_chunk_message_tuning`, `supported_bot_channel_fbids` |

Значения `platform_type` приходят из `companion-props.platformType` (`EnumC25120ArW`): 0 UNKNOWN, 1 CHROME, 2 FIREFOX, 3 IE, 4 OPERA, 5 SAFARI, 6 EDGE, 7 DESKTOP, 8 IPAD, 9 ANDROID_TABLET, 10 OHANA, 11 ALOHA, 12 CATALINA, 13 TCL_TV, 14 IOS_PHONE, 15 IOS_CATALYST, 16 ANDROID_PHONE, 17 ANDROID_AMBIGUOUS, 18 WEAR_OS, 19 AR_WRIST, 20 AR_DEVICE, 21 UWP, 22 VR, 23 CLOUD_API, 24 SMARTGLASSES, 25 WAIL, 26 WASS, 27 BUSINESS_BACK_OFFICE, 28 WAIL_WAI, 29 WAIL_ALEXA, 30 AUTOMOTIVE (found).

### 6.3 Лимиты и флаги

| Флаг / пункт | Значение | Уровень |
|-------------|---------|------|
| **15550** | целое число: максимум связанных устройств (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max` блокирует "привязать устройство"; QR-сканер получает дополнительный `at_device_limit`; `OrbitCompanionLinkActivity` отказывает при достижении лимита) | found (использование); значение по умолчанию неизвестно (abprop, доставляемый сервером); существует поле метрики `md_linked_devices_max_devices_limit` |
| **3816** | секунды, в течение которых действительно `companion_hello`, с ограничением 360 с | found |
| **477** | условие (ненулевое) для обновлений списка индексов ключей | found |
| **18193** | добавляет `friction` (variant 1) к анонсированным `challenges/supported` | found (использование); эффект на сервере неизвестен |
| **28161** | добавляет второй анонсируемый challenge (`passkey-create`) | выведенный маппинг (декомпилятор потерял ветвление) |
| **29500** | условие hosted-привязки, используемое в проверке режима защиты | found (чтение), смысл inferred |
| **31019** | добавляет атрибут `exclude_hosted_companion=true` к удалению всех устройств для некоторых причин | found (2.26.41.6); изменено в 2.27.2.2: строка `exclude_hosted_companion` отсутствует во всём дереве 2.27.2.2, а построитель удаления всех (`X/JgR`) выдаёт только `all` и `reason` (found). Проп `0x792b` (31019) по-прежнему читается в других местах (`X/0E0`, `X/07U`); его текущее назначение неизвестно |

Неизвестно, применяет ли сервер лимит независимо от проверки на клиенте. У основного устройства нет клиентского таймаута неактивности для компаньонов в прочитанном здесь коде; серверный таймаут истечения срока для неактивных компаньонов неизвестен.

---

## 7. Отвязка (сторона основного устройства)

### 7.1 Одно устройство

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`, таймаут 32000 мс. Результат может содержать дочерний узел `coex_token` (передаётся обработчику coexistence). Сбой доставки или ошибка вызывает callback сбоя с кодом -1 (found).

### 7.2 Все устройства

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

(Изменено в 2.27.2.2: атрибут `exclude_hosted_companion` убран, IQ имеет вид `<remove-companion-device all="true" reason="…"/>`, found в `X/JgR`.)

Пустой локальный список сразу вызывает callback успеха. Строки причин, встреченные в коде: `user_initiated`, `unknown_companion`, `invalid_adv_status`, `lid_migration_peer_sync_limit_exceeded`, `lid_migration_peer_sync_message_failed`, `lid_migration_missing_mappings_in_peer_sync_message` (found; список может быть длиннее, исходное выражение обрезано). (2.27.2.2: `user_initiated`, `unknown_companion`, `invalid_adv_status` найдены повторно; трёх строк `lid_migration_*` нет в дереве 2.27.2.2, found через rg по smali, assets и res.)

### 7.3 Автоматические триггеры отвязки (found)

| Триггер | Причина |
|---------|--------|
| обновление списка индексов ключей не удалось более 5 раз | `adv-key-index-list-update`, разлогин всех |
| переполнение индекса ключа | сброс `A03` |
| недействительный ADV-статус / неизвестный компаньон (`KZD` case 43) | `invalid_adv_status` |
| переход типа аккаунта hosted ↔ E2EE | выкидывает все устройства (лог `handleADVMetadata`) |
| сервер присылает уведомление `devices` типа `remove` | локальная запись удаляется (inferred) |
| действие пользователя на экране связанных устройств / `EavesdropMonitor/disconnectDevice` | `user_initiated` (found для монитора; путь UI inferred) |

Удаление аккаунта целиком (`urn:xmpp:whatsapp:account` `remove`) — это другой IQ, не связанный с отвязкой компаньона.

---

## 8. Случаи ошибок

### 8.1 Коды сервера, обрабатываемые `C44661Jem.A01`

| Код | Callback | UI | Уровень |
|------|----------|----|------|
| **465** | `Blp` → `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` → `onCompanionTooOld` | состояние "companion too old" | found |
| 404 / 405 / 443 / 445 | общий `C2w` | маппинг строк `C44648JeY`: у 405 и 443 — отдельные тексты; 404/405/443/445 делят один заголовок | found (строки по id); точный смысл 404/443/445 неизвестен |
| прочие | общий `C2w` | привязка не удалась | found |

`InstrumentationAuthActivity` называет коды результата: 1 `CONSUMER_SMB_CROSS_PAIRING`, 2 `UNSUPPORTED_PRIMARY_VERSION`, 3 `INVALID_QR_CODE`, 4 `COMPANION_PLATFORM_RESTRICTED`, 5 `COMPANION_TOO_OLD`, 6 `MAX_DEVICE_LIMIT_REACHED`, иначе `PAIRING_FAILED` (found). Соответствие серверного 405 случаю consumer/SMB выведено из id строки.

### 8.2 Локальные коды

| Код | Причина | Исправление |
|------|------|------|
| -8 | недействителен локальный ADV-timestamp (часы vs сохранённый last ts + 1) | исправить время устройства; строка UI "invalid device time" |
| -9 | в QR отсутствует ключ идентичности / adv secret | использовать актуальный QR |
| -10 | hosted-привязка на consumer-сборке | н/д |
| -13 | несовпадение платформы и hosted-флага | н/д |
| -17 | выполняется другая привязка | подождать; запрос живёт до 32 с |
| -20 | сервер запросил challenges (`retry-after-challenges`) | выполнить friction / passkey challenge |
| -1 | запрос удаления не отправлен или не удался | повторить |

### 8.3 Сбои link-code

| Симптом (лог) | Причина |
|---------------|-------|
| `companion hello is null or expired` | код введён после истечения срока (флаг 3816, максимум 360 с) |
| `decryption fail` (hello) | неверный код (ключ PBKDF2 отличается; у AES-CTR нет тега, поэтому неверный код даёт мусорный ключ, что отлавливается на последующих шагах; inferred) |
| `primary identity doesn't match` | бандл был построен для другого ключа основного устройства |
| `companion identity doesn't match` | уведомление и бандл расходятся |
| `invalid-primary-adv-key-length` / `adv public key is 0` | проверки на стороне роли компаньона над эфемерным ключом основного устройства |

---

## 9. Важные различия

### 9.1 Что не путать

| A | B |
|---|---|
| `pair-device`, отправляемый **основным устройством** (этот отчёт) | `pair-device`, **получаемый** приложением в роли компаньона (обработчик `AbstractC40501kw`, id 242, несёт ссылки для QR) |
| `ADVSignedDeviceIdentity` (подписан, без HMAC) | `ADVSignedDeviceIdentityHMAC` (обёртка, отправляемая в `device-identity`) |
| дочерний узел `device-identity` у `pair-device` (обёртка HMAC) | дочерний узел `device-identity` в исходящих станзах сообщений (идентичность аккаунта, присоединённая компаньоном; настройка `adv_signed_identity`) |
| подпись аккаунта (ключ основного устройства, префикс `06 00`) | подпись устройства (ключ компаньона, префикс `06 01`) |
| префикс списка индексов ключей `06 02` | `06 07` (non-E2EE аттестация) |
| `pub-key` из QR / `companion_server_auth_key_pub` | ключ идентичности компаньона (тот, на который ставится подпись аккаунта) |
| `rawId` (id на уровне аккаунта, меняющийся при сбросе) | `keyIndex` (на каждого компаньона) |
| символ платформы в QR (`EnumC26332BbY`) | `DeviceProps.platformType` на проводе (`EnumC25120ArW`), другая нумерация |

### 9.2 Hosted-устройство

Id устройства JID **99** (`device_id should be 99 for hosted device`), маркер регистрации/отвязки `hosted_device_pairing`, префиксы подписи `06 05` / `06 06`, `exclude_hosted_companion`. Основное устройство отказывается привязывать hosted-устройство в этой сборке (локальный -10). Всё за пределами этих строк — неизвестно.

### 9.3 Shortcake

`retry-with-method` может содержать `shortcake-with-passkeys`; затем приложение сохраняет ключ передачи и переключает UI. `ShortcakeJni` экспортирует `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` и `nativeResponderStart/Finish` (found). Транскрипт хендшейка нативный и здесь не декомпилировался: неизвестно. (2.27.2.2: константы `ShortcakeJni` повторно проверены, `MLKEM768_PUBLIC_KEY_SIZE=0x4a0`, `CIPHERTEXT=0x440`, `SHARED_SECRET=0x20`, `PRIVATE_KEY=0x40`, `SAS_SIZE=0x20`, `SESSION_KEY_SIZE=0x20`, `MESSAGE_TWO_SIZE=0x482`, `RESPONDER_STATE_SIZE=0x985`; второй класс `ShortcakePqJni` несёт PQ-поток CRSC v3, см. 9.3c; натив-методы вынесены из `libwhatsapp.so`, см. 9.3b.)

#### 9.3a Тихая привязка — привязка tethered/periферийного компаньона + миграция эпох (новое в 2.26.45.10, found)

**Четвёртый** механизм привязки, более узкий, чем три вышеперечисленных (классический ADV/QR, pair-code/CRSC, hosted-устройство): тихая привязка **tethered/периферийных компаньонов** — носимых устройств и смарт-очков, `DeviceProps.platformType` `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES`. Пакет `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`, `SilentLinkingSessionManager$Session`).

**"Тихая" означает отсутствие сканирования QR, а не отсутствие взаимодействия с пользователем.** Строки телеметрии (found) показывают поток подтверждения коротким кодом: `"code displayed to user"` → `"user confirmed code on primary"` → `"companion registration start"`. Периферийное устройство показывает короткий код, и пользователь подтверждает его на телефоне — та же модель присутствия пользователя, что и в потоке pair-code (§4), просто без изображения QR. Точка входа — UI апселла носимого устройства после звонка (`PostCallWearableUpsellBottomSheet`, `com.whatsapp.calling.wearableupsell`), ведущая к `SilentLinkingVerificationActivity` (`android:exported="false"`, только внутренняя, без deep link). (Изменено в 2.27.2.2: в consumer-дереве нет ни класса, ни записи манифеста с именем `SilentLinkingVerificationActivity`, found через rg; пакет `silentlinking` по-прежнему содержит `SilentLinkingNativeRegistration` и `SilentLinkingSessionManager$Session`, лист апселла по-прежнему ссылается на сессию, а строки телеметрии теперь `LinkingFlowTelemetryLogger/code displayed to user`, `…/user confirmed code on primary`, `…/companion registration start` в `X/R2G`. Что заменило activity, неизвестно. Отдельно: `InstrumentationAuthActivity` имеет `exported="true"` с проверкой доверенного вызывающего и обрабатывает режимы `PERIPHERAL`, `VERIFICATION_CODE` и `REVERSE_QR_CODE`, а более старый режим `SILENT_QR_CODE` отклоняется как выведенный из употребления; research archive `Etc/dev-beta-features-2.27.2.2` g13, found.) Триггер исключительно клиентский/UI: ни в одном из этих классов не найдено точки входа через `AlarmManager`/`WorkManager`/серверный push, и ни в одном из них не встречается логики `unlink`/`unpair`/"существующее устройство" — это устанавливает привязку, а не тихо удаляет её.

`SilentLinkingNativeRegistration` арендует слот регистрации у существующего побочного канала CRSC v2/v3 (`CompanionRegOverSideChannelV2Manager`/`V3Manager`, та же инфраструктура, что в §4; 2.27.2.2: существуют только классы `CompanionRegOverSideChannelV3Manager` и `CRSCManager`, класс `V2Manager` отсутствует, а в `X/1z5` остались лишь строки-маркеры `CRSCV2_SET_ENCRYPTED_PAIRING_REQUEST`/`CRSCV2_GET_REF`; удалён ли он в этой сборке, неизвестно) для передачи итоговой регистрации идентичности. Собственно обмен ключами компаньона — отдельное, ранее не документированное семейство протобуфов:

**Семейство RPC-конвертов Shortcake** (found, имена/номера полей из smali, не декомпилировано самостоятельно в Java). Ниже приведены id классов из 2.26.45.10. 2.27.2.2: id изменились, старые id обозначают несвязанные классы; заново определены по раскладке полей в извлечённом proto: `LX/RAN` теперь `X/Xvo` (поля 1-11 идентичны, found), `LX/RA1` теперь `X/PWk` (поля 1-6 идентичны, found), `LX/RUe` теперь `X/Q3h` (`PERIPHERAL_PROPS_PLATFORM_UNKNOWN`/`_IOS`; `_ANDROID` не перечитывался), метки HKDF `LX/SdB` теперь `X/ZBi` (все семь меток найдены повторно), ошибки миграции `LX/TIR` теперь `X/ZnE`/`X/ZnT` (`Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`). Два `oneof`-конверта `LX/R9f` и `LX/RAW` повторно определить не удалось (извлечение не называет их поля; их списки полей ниже относятся только к 2.26.45.10, для 2.27.2.2 не проверены).

| Класс | Роль |
|-------|------|
| `LX/R9f` | Верхнеуровневый конверт `oneof`: `protocolVersion`(1), `bootstrapAndHello`(2), `finishAndReady`(3), `peripheralAck`(4), `postCommitProofEnvelope`(5), `readinessRequestEnvelope`(6), `readinessResponseEnvelope`(7), `exactCleanupRequest`(8), `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1), `setupAttemptId`(2), `epochId`(3), `purpose`(4), `hnSignPub`(5), `hnEpoch1EphPub`(6, классический эфемерный ECDH), `hnMlkemPub`(7, публичный ключ ML-KEM-768), `protocolVersion`(8), `selectedCapabilities`(9), `migrationContextHash`(10), `hnDeviceSerial`(11) |
| `LX/RA1` | Конверт, обёрнутый Signal-шифртекстом: `signalCiphertext`(1), `signalMessageType`(2), `peripheralHello`(3), `signalRequestId`(4), `companionAdvFingerprint`(5), `primarySignalPeerFingerprint`(6) — связывает хендшейк с собственным отпечатком ADV-идентичности компаньона (§5) |
| `LX/RAW` | Второй конверт `oneof`, сторона миграции эпох: `rpcRequest`(1), `rpcResponse`(2), `primaryReady`(3), `peripheralAck`(4), `rotationControl`(5), `requestStatus`(6), `migrationPostCommitProof`(7), `migrationStatusRequest`(8), `migrationStatusResponse`(9), `migrationProbeRequest`(10), `migrationProbeResponse`(11) |
| `LX/RUe` | Enum `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — собственная ОС периферийного устройства |

`RAN.hnEpoch1EphPub` (классический) наряду с `RAN.hnMlkemPub` (ML-KEM-768) подтверждает **гибридный обмен ключами: классический ECDH + постквантовый**, а не только PQ. Это **первый постквантовый криптографический механизм, документированный в этом отчёте**: ML-KEM-768 (FIPS 203 / Kyber-768), работающий через нативный `ShortcakeJni` (liboqs `OQS_KEM_ml_kem_768`, обёрнутый классами libsignal `KEMPublicKey`/`KEMSecretKey` — найдено нативной декомпиляцией в отдельном проходе, см. в research archive `research/2.26.36.1/shortcake-kem-native.md`). Эта схема на стороне Java — разметка транскрипта, которую один только нативный анализ оставил неизвестной; сам побайтовый хендшейк Responder-Start/Finish остаётся только нативным и неизвестным.

**Контекстные метки HKDF** (found, буквальные строки в `LX/SdB`, KDF = HMAC-SHA256 / HKDF-SHA256, тот же примитив, что у KDF обёртки link-code в §4.3): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = сторона основного устройства/телефона; не раскрыто где-либо в дереве, вероятно "Host/Home Network".)

**Ротация/миграция эпох (найденные строки, роль выведена).** `LX/TIR` содержит обширный словарь ошибок миграции (`"Invalid migration frame version"`, `"Migration epoch mismatch"`, `"Migration shadow serial mismatch"`, `migration_shadow` и т. д.), в сочетании с `RAN.epochId` и полями ротации/probe-миграции/статуса/post-commit-proof у `RAW`. В совокупности это фоновый **протокол ротации ключевых эпох для уже установленной tethered-связи** — `SilentLinkingSessionManager$Session` периодически повторно вызывает `SilentLinkingNativeRegistration`, чтобы сменить ключи Shortcake под новым `epochId`, с путём probe/статус/продвижение/replay и "shadow"-записью для откатов. Это выведенное повествование над найденными строками/полями; это не механизм восстановления для потерянной классической сессии компаньона и не серверный push отвязки. Конкретное условие триггера цикла ротации и точный транспорт на проводе для `R9f`/`RAW` (payload побочного канала CRSC или выделенная станза/IQ) неизвестны.

**Нулевая релевантность для Baileys/velowa.** Закрыто за нативной криптографией `ShortcakeJni` и внутренней (`exported="false"`) activity, доступной только из UI внутри приложения, полностью ограничено собственной категорией компаньонов-носимых устройств/смарт-очков WhatsApp. Это не затрагивает классическую привязку компаньона ADV/CRSC (§2-§4, то, что реализует клиент multi-device от третьей стороны), и не найдено механизма, которым это могло бы отвязать или тихо перепривязать компаньона Web/Desktop.

#### 9.3b Нативная реализация ShortcakeJni — таблица регистрации, диспетчеризация ML-KEM и повторное использование KEM PQXDH из libsignal (нативная декомпиляция, сборка 2.26.36.1, found)

Дополняет список методов JNI из §9.3 находками на нативной стороне, полученными декомпиляцией `libwhatsapp.so` (2.26.36.1, Ghidra; found, не протестировано во время выполнения).

**Изменено с 2.26.36.1 (дельта нативных библиотек, found по strings/`nm -D`, без декомпиляции):** всё нижеследующее привязано к 2.26.36.1. В 2.26.49.6 в `libwhatsapp.so` нет строки `ShortcakeJni`/`nativeResponder`; нативные методы Shortcake находятся в `librust.so` (крейт `shortcake-tethered-jni`, вендорный `shortcake 0.1.0-pre.4`, X-Wing, чисто Rust `ml-kem 0.3.4`, ноль строк `OQS_`). В 2.27.2.2 крейт называется `shortcake-jni`, библиотека `libshortcake_jni.so` (была `libshortcake_tethered.so`), `shortcake 0.1.0-pre.5`. Поэтому утверждения для 36.1 о том, что бэкенд ML-KEM — liboqs и вызывается через `KEMPublicKey.encapsulateNative` из libsignal, недействительны для 2.26.49.6 и более поздних (путь KEM PQXDH в libsignal по-прежнему использует liboqs, но Shortcake — уже нет; его роль выведена по вендорным путям). Адреса Ghidra (`FUN_0060c2d4`, `FUN_0060c698`, `FUN_0060a3c4`, `@0x0076c660`, `@0x0076c39c`) относятся только к 2.26.36.1. Размеры ML-KEM-768 (ek 1184 / ct 1088 / ss 32) и константы `ShortcakeJni` повторно проверены в smali 2.27.2.2 (9.3).

**Таблица регистрации и диспетчеризация:**

| Метод | Сигнатура JNI | Зарегистрированная заглушка → реализация |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` → настоящая реализация `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | регистрируются через общий хелпер (отдельные адреса не выяснены) |

Все четыре регистрируются в вызове `RegisterNatives` в стиле `JNI_OnLoad` по адресу `FUN_0060c2d4`. `ResponderStart` принимает два `byte[]` на входе (сообщение инициатора + локальный ключевой материал) и возвращает один `byte[]` (сообщение отвечающей стороны); `ResponderFinish` принимает четыре `byte[]` на входе и возвращает void — согласуется с 3-сообщенческим хендшейком "Missing Shortcake message 1/3", уже названным в §9.3.

**Диспетчеризация варианта ML-KEM (found, декомпилировано):** обёртка инкапсуляции KEM выбирает набор параметров ML-KEM по длине публичного ключа:

| Длина публичного ключа | Вариант | Длина шифртекста | Общий секрет |
|---:|---|---:|---|
| 800 Б (`0x320`) | ML-KEM-512 | 768 Б (`0x300`) | 32 Б |
| **1184 Б (`0x4a0`)** | **ML-KEM-768** (у Shortcake) | **1088 Б (`0x440`)** | 32 Б |
| 1568 Б (`0x620`) | ML-KEM-1024 | 1568 Б (`0x620`) | 32 Б |

Второй 32-байтовый вход, проверяемый на `== 0x20`, — это случайность/коины инкапсуляции — детерминированный (с seed) путь инкапсуляции, соответствующий стилю derand у `OQS_KEM_ml_kem_768_keypair_derand`. Эти размеры (ek 1184 / ct 1088 / ss 32) — это ровно FIPS 203 ML-KEM-768, что подтверждает вариант, уже названный в §9.3.

**Нет собственного кода KEM для Shortcake.** Бэкенд ML-KEM — это **liboqs** (присутствуют символы `OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` — эталонная реализация FIPS 203 от Open Quantum Safe), и функция, в которую вызывает `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate`, — не Shortcake-специфичная обёртка: это **собственный стек JNI PQ-KEM libsignal** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) и `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`), тот же класс KEM, что libsignal использует для собственного **PQXDH** (постквантового расширения X3DH). Хендшейк KEM для tethered-привязки в Shortcake целиком повторно использует существующий PQ-KEM примитив libsignal, а не отдельную привязку ML-KEM, написанную WhatsApp.

**Всё ещё неизвестно** (требуется Frida; не выяснено этим нативным проходом): побайтовый транскрипт хендшейка — как `ResponderStart`/`ResponderFinish` формируют сообщения на проводе и смешивают общий секрет ML-KEM в сессию, а также используемый AEAD/транспорт — это Rust-код по адресу `FUN_0060a3c4` и ниже, мономорфизированный и непрактичный для статической расшифровки; для закрытия этого вопроса нужен живой хук `ShortcakeJni.nativeResponderStart/Finish`, чтобы снять реальные байты `byte[]` с провода. Был ли хендшейк гибридным классический+PQ, не определено на этом чисто нативном уровне; более позднее нахождение схемы на стороне Java в §9.3a (`RAN.hnEpoch1EphPub` наряду с `RAN.hnMlkemPub`) отвечает на это на уровне разметки протокола — сам побайтовый транскрипт внутри `ResponderStart`/`Finish` остаётся открытым.

#### 9.3c Согласование постквантового набора CRSC v3 и пропуск передачи (2.27.2.2, found, если не отмечено иное)

Статическая проверка consumer-дерева (`WA-APK-BETA/2.27.2.2`) и извлечённого proto 2.27.2.2 относительно 2.26.49.6; вживую ничего не тестировалось. Приведены id классов из 2.27.2.2.

| Элемент | Детали | Уровень |
|------|--------|------|
| `CompanionEphemeralIdentity` (`X/D7k`) | `publicKey` **1**, `deviceType` **2**, `ref` **3**, **`offeredSuite` 4** (enum `X/Q32`, единственное значение `XWING=1`); поле 4 новое по сравнению с proto 2.26.49.6 (изменено в 2.27.2.2) | found |
| Эфемерная идентичность основного устройства (`X/PWQ`) | `publicKey` **1**, `nonce` **2**, `selectedSuite` **3** (`Q32`), **`handoffSkip` 4** (bool, новое в 2.27.2.2). Основное устройство всегда записывает `XWING` в `selectedSuite`; читателя `selectedSuite` в этом APK не найдено, поэтому использование на стороне компаньона неизвестно | found (поля, запись); назначение inferred |
| Выбор набора на основном устройстве | `CompanionRegOverSideChannelV3Manager` идёт по постквантовому пути, когда `offeredSuite == XWING` и присутствует обработчик `ShortcakePqJni`; отсутствующее или неизвестное значение после `forNumber` откатывается к `XWING`. "Гибридный KEM X-Wing" как смысл метки — inferred | found (ветвление); трактовка inferred |
| Первое сообщение (`X/D6Y`) | `companionEphemeralIdentity` **1**, `commitment` **2**, `shortcakeMessage1` **3** (проверка размера `0x4e2` = 1250 Б, передаётся в `ShortcakePqJni.checkMessageOne`; PQ-контекст создаётся только если возвращено 0). Ответ основного устройства несёт `primaryEphemeralIdentity` **16** и `shortcakeMessage2` **17** в отдельном сообщении (`MESSAGE_TWO_SIZE=0x482` = 1154 Б) | found |
| `ShortcakePqJni` | пакет `crsc/crscv3/crypto`; натив-методы `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; коды статуса `OK=0`, -1 сбой декодирования, -2 неверная длина, -3 пустой AAD, -4 сбой старта, -5 несовпадение commitment, -6 неверный handle, -7 сбой завершения; загружает `shortcake_jni`. Новизна относительно 2.26.49.6 неизвестна; разметка транскрипта неизвестна | found (API); новизна неизвестна |
| Запись `handoffSkip` | устанавливается в `true` только когда принято доказательство передачи привязки (`validateHandoffProof` в `CompanionRegOverSideChannelV3Manager.A02`): включён feature flag, приложение не в фоне, 32-байтовый ключ HMAC хранится в `PairingHandoffKeyHolder` (ключ из 3.7 / 4.4 шаг 7), доказательство присутствует как `pairing_handoff_proof` в уведомлении passkey-пролога (`X/17n`); `completeRegistration` прерывается при "companion keys differ from the handoff attempt"; activity сканера и ввода кода сохраняют `muse_handoff_pairing_ref`. Что именно пропускает компаньон (сравнение SAS или подтверждение пользователя), не показано; потребляющая сторона неизвестна | found (запись, условие); назначение inferred |

Не относится к привязке: ответ phone-API/носимого устройства `PXH.phoneOffline` **12** и список контактов `PW4.sortOrder` **3** также изменились в 2.27.2.2; они принадлежат каналу phone-API носимых устройств (`PXH.phoneMessageType` содержит `PAIRING_DATA`, `UNPAIR`, ...), приложение их никогда не читает (found).

### 9.4 Friction / режим защиты

`pair-device` анонсирует поддерживаемые challenges и возвращает завершённые при повторе. Основное устройство решает локально требовать friction, когда включён режим защиты (`C271211x.A0N()`), а challenge friction ещё не выполнен; это решение принимается до первого IQ (`defense mode friction triggered`). Серверная политика, присылающая `retry-after-challenges`, не видна (неизвестно).

### 9.5 Нет клиентской аттестации компаньона

Ничто в payload pair-device не доказывает, какое программное обеспечение запускает компаньон: `ref`, `pub-key`, ключ идентичности, adv secret и символ платформы самодекларируются QR-кодом. Подписи доказывают лишь то, что этот основной аккаунт авторизовал данный ключ идентичности. Любая проверка "официального клиента" — на стороне сервера (вердикт 465 обрабатывается только на стороне клиента).

### 9.6 Код роли компаньона в том же APK (кратко)

| Пункт | Находка |
|------|------|
| Дочерние узлы IQ `companion_hello` | `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, `companion_platform_id`, `companion_platform_display`, `link_code_pairing_nonce`; атрибут `should_show_push_notification` (found, `C0YS`) |
| код | `K1T.A00` base32 от 5 случайных байт (4.3) |
| ротация QR | IQ `pair-device-rotate-qr` с атрибутами `stage` 0/1/2 и опционально `sentinel`, дочерний узел `ref` |
| входящие md IQ | `pair-device`, `pair-success`, `ref`, `companion_reg_refresh`, `integrity` (id 242, 243, 266, 278, 279) |
| содержимое `pair-success` и ответ компаньона `pair-device-sign` | не прослежено в этой сборке: неизвестно |

---

## 10. Baileys (`baron-baileys-v2`)

Сравнено с локальным исходным кодом; только совпадения и одно различие, проверенные с обеих сторон.

| Пункт | APK 2.26.41.6 | `baron-baileys-v2` | Результат |
|------|---------------|--------------------|--------|
| Payload QR | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | совпадение (4 поля) |
| Вывод pair-code | PBKDF2-SHA256, 131072 итераций, алфавит `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`, тот же алфавит (`crypto.js`, `generics.js`) | совпадение |
| Ключевой бандл | `[salt32 ‖ nonce12 ‖ GCM]`, info `link_code_pairing_key_bundle_encryption_key`, открытый текст identity ‖ identity ‖ random32 | та же разметка (`messages-recv.js`) | совпадение |
| adv secret | HKDF(нулевая соль, `eph ‖ DH(identity) ‖ random`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | совпадение |
| Обёртка HMAC | HMAC-SHA256(adv secret, [06 05 для hosted ‖] байты ADVSignedDeviceIdentity) | то же (`validate-connection.js`) | совпадение |
| Сообщения подписи аккаунта / устройства | `06 00 ‖ details ‖ companionIdentity`; `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | то же | совпадение |
| Hosted-префикс списка индексов ключей | верификатор и подписант используют `06 02` для любого списка; `06 07` — префикс non-E2EE аттестации | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]`, используется при `accountType == HOSTED` (`chats.js`) | **отличается**; hosted-поток не упражняется в этой consumer-сборке, так что эффект различия неизвестен |

Утверждение "почему не работает" не делается: компаньон Baileys, следующий совпадающим строкам, согласуется с тем, что здесь разбирает основное устройство; принятие сервером статически не проверяется.

---

## 11. Полные потоки

### 11.1 QR-поток

```
[Companion]  shows QR  https://wa.me/settings/linked_devices#ref,noisePub,identityPub,advSecret[,platform]
     │
     ▼
[Primary]    scan → C45741Jxy.A02 → C45423Jrn → C44423JaU
     │       checks: -9 / -13 / -17 / -8 / -10 ; defense mode → challenges (-20)
     │       incrementCurrentKeyIndex ; ts = C24270w6.A00()
     │       details  = ADVDeviceIdentity{rawId, ts, keyIndex, accountType, deviceType}
     │       accSig   = Curve25519.sign(P.priv, 06 00 ‖ details ‖ companionIdentity)
     │       signed   = ADVSignedDeviceIdentity{details, P.pub, accSig}
     │       wrapper  = ADVSignedDeviceIdentityHMAC{signed, HMAC-SHA256(advSecret, signed)}
     │       list     = ADVSignedKeyIndexList (sig 06 02)
     │       K        = HKDF(salt = noisePub, IKM = advSecret, "Canonical Ent Companion Nonce Encrypt")
     ▼
iq set xmlns=md  <pair-device> ref, pub-key, device-identity, key-index-list ts, client-props, pem, … </pair-device>
     │
     ▼
[WA Server]   (not observed) validates, creates device jid, sends pair-device / pair-success to the companion
     │
     ▼
Result to primary: <device jid/> <companion-props/>   (or retry-ts / retry-after-challenges / retry-with-method / error 465, 496, …)
     │
     ▼
[Primary]    store CJY record, adv_timestamp_sec = list ts, start history sync
     │
     ▼
[Server → Primary]  notification devices add{device_hash, device…, key-index-list ts}  → SyncDeviceNotificationRunnable → verify (5.5)
```

### 11.2 Поток pair-code

```
[Companion]  iq link_code_companion_reg stage=companion_hello
     │         wrapped_ephemeral = salt32 ‖ iv16 ‖ AES-CTR(PBKDF2(code, salt), ephPub)
     ▼
[WA Server]  → notification stage=companion_hello  → [Primary] C10J (id 252)
     │                                               store hello (ttl ≤ 360 s), push notification
     │                                               user types 8-char code
     ▼
[Primary]    unwrap companion eph pub ; make own eph pair ; eph = X25519(...)
     │         iq link_code_companion_reg stage=primary_hello
     │             wrapped_primary_ephemeral_pub, primary_identity_pub, link_code_pairing_ref
     ▼
[Companion]  eph = X25519(...) ; bundle = salt32 ‖ nonce12 ‖ GCM(HKDF(eph, salt), companionId ‖ primaryId ‖ random32)
     │         iq stage=companion_finish
     ▼
[WA Server]  → notification stage=companion_finish → [Primary] KYB
     │            decrypt, check both identities, advSecret = HKDF0(eph ‖ DH(id) ‖ random, "adv_secret")
     ▼
[Primary]    pair-device IQ (same as 11.1, pub-key = companion_server_auth_key_pub)
     ▼
(11.1 continues)
```

### 11.3 Отвязка

```
[Primary UI / auto trigger]
     │   remove-companion-device jid=… reason=…     (or all="true")
     ▼
iq set xmlns=md  →  [WA Server]  →  result (optional coex_token)
     │
     ▼
[Primary]   remove local record, new key-index-list on next update (iq key-index-list ts)
[Server → other devices]  notification devices remove{…}
```
