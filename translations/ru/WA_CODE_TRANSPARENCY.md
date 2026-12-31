<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp Code Transparency — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** code-transparency JWT APK (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): формат, сертификат подписи, содержимое манифеста по версиям, локальная проверка, использование в приложении; а также не связанный с ними нативный верификатор artifact-transparency `libtransparency.so` (профили Ed25519, раскладка protobuf, коды результата)

---

## 1. Обзор

Под "transparency" в Android-APK WhatsApp понимаются два **не связанных** механизма. Не смешивать.

| | Bundle code transparency | Native artifact transparency |
|---|---|---|
| Что | Два подписанных JWT-файла со списком SHA-256 дайджестов поставляемых файлов кода | `libtransparency.so`, JNI-верификатор Ed25519 для подписанных сервером записей об артефактах |
| Файлы | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 экспорт), Java-класс `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Охватывает | Собственный код APK: `classes*.dex`, `lib/**/*.so`, некоторые дескрипторы в `assets/`, `AndroidManifest.xml` | Загружаемые/создаваемые артефакты: реестр on-device ML-моделей (детекция скама), задания federated-analytics |
| Подписант | Самоподписанный RSA-сертификат Meta, встроенный в каждый JWT (`x5c`) | Ключи Meta Ed25519, встроенные в `.so` (4 публичных ключа) |
| Проверяется | Не приложением (ссылок не найдено, раздел 6); внешней стороной, имеющей JWT + APK | Самим приложением, в рантайме, для каждого артефакта |
| Tier связи между ними | в коде не найдено (`inferred` по отсутствию) | |

Документ research archive `Etc/code-transparency.md` описывает только сторону JWT и называет `libtransparency.so` дополнением; в коде нет потока данных между ними (`inferred`, раздел 8).

Evidence: структура JWT `found` (декодированные заголовок/payload/сертификат, плюс пересчёт хешей в 2.27.2.2); назначение схемы на платформе `inferred` (общее знание об Android App Bundle, в файлах не заявлено); факты ELF и декомпиляция `libtransparency.so` `found`; ничего не `tested` на живом сервере или устройстве. Связанные отчёты: `WA_NATIVE_LIBS.md` (каталог библиотек), `WA_CENSORSHIP_CIRCUMVENTION.md` (прокси-мост `libgojni.so`), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (имена debug-политик).

---

## 2. Bundle code transparency: файлы и формат

### 2.1 Файлы

| Файл | Путь в APK | Размер 2.26.34.4 | Размер 2.27.2.2 consumer | Размер 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19,690 B | 28,286 B | 9,722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9,462 B | 21,658 B | 10,298 B |

Оба файла есть и в consumer, и в Business по тем же двум путям (`found`, 2.26.33.74 Business, 2.26.49.5 и 2.27.2.2 Business). Размеры в столбце 2.26.34.4 относятся к consumer-сборке.

### 2.2 Конверт

| Элемент | Значение | Tier |
|---|---|---|
| Формат | JWS compact serialization, `header.payload.signature`, base64url | `found` |
| Заголовок | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| Длина подписи | 512 байт (размер модуля RSA-4096, `inferred` по длине; оба файла, 2.27.2.2 consumer) | `found` (длина), `inferred` (размер ключа) |
| `x5c` | ровно один DER-сертификат, base64 (стандартный, не base64url) | `found` |
| Проверка подписи | не выполнялась ни в research archive, ни здесь | `unknown` |

### 2.3 Сертификат подписи (`x5c[0]`)

DER-байты побайтно идентичны в обоих файлах и в consumer и Business; проверено через `openssl x509` на всех четырёх извлечениях в 2.26.34.4 и повторно в 2.26.49.6 / 2.27.2.2 (`found`). Ключ не менялся с 2.26.34.4.

| Поле | Значение |
|---|---|
| Subject = Issuer (самоподписан) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| SHA-256 fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

Двухлетнее окно, начинающееся 2026-08-18, указывает на недавно выпущенный ключ (`inferred`); заменил ли он более старый сертификат, `unknown` (старые снимки APK не сравнивались). Сертификат самоподписан, поэтому сам по себе не является trust anchor: верификатору нужен fingerprint из независимого канала.

### 2.4 Предполагаемая схема (`inferred`)

bundletool от Google может при сборке бандла выпускать подписанный code-transparency JWT. Собственный ключ разработчика (отдельный от upload/distribution-ключа Play) подписывает манифест всех DEX- и нативных файлов библиотек с их SHA-256. Сторона, у которой есть JWT и доставленный APK/split, может пересчитать хеши и обнаружить повторную подпись или модификацию кода, внесённую дистрибьютором. Стандартный инструментарий ограничивает охват `classes*.dex` и `lib/**/*.so`. Это назначение в самих файлах не заявлено.

---

## 3. Схемы манифеста

Два файла структурно различны, это не копии (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Корень payload | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Обёртка версии | да, `version: 4` | нет |
| Ключ дайджеста | `digest` | `sha256` |
| Ключ пути | `apkPath` (плоский, относительно APK) | `path` (относительно бандла, с префиксом модуля) + `apkPath` только для нативных библиотек |
| Ключ `type` | только у записи манифеста (`ANDROID_MANIFEST_V2`); остальные записи без типа | у каждой записи: `NATIVE_LIBRARY` или `DEX` |
| Запись `AndroidManifest.xml` | да | нет |
| Охват | `lib/`, `assets/` (дескрипторы модулей), `classes*.dex` (с 2.26.49.6), манифест | `classes*.dex`, нативные библиотеки всех модулей |
| Ближе к стандартному bundletool | нет; префикс `fb_` намекает на надмножество Meta (`inferred`) | да |

Формы записей:

| Схема | Запись | Ключи |
|---|---|---|
| `fb_` | manifest | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (без `apkPath`) |

В обоих файлах дайджесты — 64 hex-символа (SHA-256). Для библиотек, присутствующих в обоих файлах, дайджесты равны (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, другие).

### 3.1 Атрибуция модуля в поле `path` META-INF

| Префикс модуля | Значение | Tier |
|---|---|---|
| `base/` | базовый модуль (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | dynamic-feature/asset-модуль с `libgojni.so` (4 ABI) | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | asset-модули Qualcomm QNN HTP, только consumer | `found` |

JWT `fb_` перечисляет дескрипторы модулей `assets/app_modules/contents/proxyservice.json` и `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` с дайджестами (`found`, идентичны в consumer и Business в 2.27.2.2).

---

## 4. Содержимое по версиям

### 4.1 Количество записей

| Версия | Приложение | Записей `fb_` | Записей META-INF | Tier |
|---|---|---|---|---|
| 2.26.34.4 | consumer | 94 (1 manifest + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

Количества в 2.27.2.2 равны 2.26.49.6; рост от 2.26.34.4 к 2.26.49.6 произошёл за счёт нового охвата, а не смены схемы.

### 4.2 Разбивка 2.27.2.2

| JWT | Приложение | Состав | Tier |
|---|---|---|---|
| `fb_` | consumer | 1 `ANDROID_MANIFEST_V2` + 104 в `assets/` + 16 в `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 manifest + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | consumer | `base` 32, `proxyservice` 4, 7 модулей QNN x 5 = 35 (всего 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (всего 33; 16 нативных = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABI) | `found` |

Модули QNN (7 x 5 файлов, только consumer META-INF, пути `npu_sr_qnn` в JWT Business нет): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Дайджесты библиотек по версиям (SHA-256, усечённо)

| Библиотека | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | не записано | не записано | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | не записано | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | не записано | не записано | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | не записано | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | не записано | не записано | `4ee16d0c...` |
| `libs.so` (контейнер superpack) | arm64-v8a | не указан | указан (consumer) | `3fc61f23...` (consumer) |
| `libs.so` | x86_64 | не указан | указан | `ddae7a6b...` (consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | не указан | не указан в Business | `a09991fb...` |
| дескриптор `proxyservice.json` | n/a | не записано | не записано | `81cf1770...` |

Все значения `found`. Дайджест arm64 `libgojni.so` в 2.26.34.4 отличается от 2.26.49.6, то есть прокси-бинарник между ними изменился; от 2.26.49.6 к 2.27.2.2 он не менялся. `libsuperpack.so` x86_64 не менялась с 2.26.34.4; `libunwindstack_binary.so` была пересобрана в какой-то момент после 2.26.34.4 (момент изменения `unknown`, 2.26.49.6 для этой библиотеки не сравнивалась).

Прежняя заметка research archive "Business не поставляет `libs.so`" была верна для текста сравнения 2.26.49.6, но **неверна в 2.27.2.2**: Business перечисляет `base/lib/<abi>/libs.so` для всех 4 ABI в своём META-INF JWT, с хешами, отличными от consumer. Business не перечисляет `libSecureComponent.so`. `libs.so` отсутствует в JWT `fb_` Business (`found`). Перечислял ли Business 2.26.49.5 `libs.so`, повторно не проверялось (`unknown`).

### 4.4 Нет `libproxyservice.so`

Ни один JWT не содержит записи `libproxyservice*` ни в одной проверенной версии (`found`). Единственный нативный объект, приписанный модулю `proxyservice`, это `libgojni.so`; модуль появляется в JWT `fb_` только как JSON-дескриптор. О роли прокси-моста см. `WA_CENSORSHIP_CIRCUMVENTION.md`; является ли названная там `libproxyservice.so` старым или переименованным артефактом, `unknown`.

---

## 5. Локальная проверка

### 5.1 Пересчёт хешей (2.27.2.2, `found`)

Метод: декодировать payload JWT, заново хешировать перечисленные файлы из `base.apk` и `split_config.arm64_v8a.apk`, сравнить.

| Проверка | Consumer | Business | Результат |
|---|---|---|---|
| записи `fb_` vs `base.apk` | совпало 120 из 121 (104 assets + 16 dex) | совпало 25 из 26 (8 assets + 17 dex, по подсчёту research archive) | совпадает всё, кроме записи манифеста |
| Количество DEX | `classes.dex` + `classes2..16.dex` = 16 | 17 | равно записям DEX в обоих JWT |
| библиотеки split arm64-v8a | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` совпадают с META-INF JWT | не перепроверялось | `libgojni.so` в локальном split отсутствует, хеш не перепроверен |

`AndroidManifest.xml` не совпадает: дайджест относится к бандловой форме `ANDROID_MANIFEST_V2`, которую нельзя пересчитать из установленного бинарного манифеста. Сходится ли он с бандловым манифестом, `unknown`.

### 5.2 Шаги проверки (собственное наблюдение, не из файлов)

| Шаг | Действие |
|---|---|
| 1 | Разбить JWT по `.`; декодировать base64url заголовок и payload (дополнить padding) |
| 2 | Декодировать base64 `x5c[0]`, выполнить `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256`, сравнить с разделом 2.3 |
| 3 | Проверить подпись RS256 публичным ключом сертификата (в этом проекте не выполнялось) |
| 4 | Для каждого перечисленного пути посчитать SHA-256 файла в APK/split, сравнить с `digest` / `sha256` |
| 5 | Считать решение о доверии допустимым, только если fingerprint получен из независимого источника |

Применение: базовая линия целостности, что локальное дерево декомпиляции равно тому, что подписала сборка Meta; дешёвый diff между версиями (сравнение дайджестов без декомпиляции).

### 5.3 Связь с подписью APK v1

`META-INF/MANIFEST.MF` consumer-APK 2.27.2.2 перечисляет оба JWT-файла с собственными записями SHA-256 (`found`: `META-INF/code_transparency_signed.jwt` и `assets/fb_code_transparency_signed.jwt`). Значит, сами JWT-файлы покрыты обычной подписью APK, отдельно от дайджестов, которые они содержат.

---

## 6. Что приложение делает с JWT

| Вопрос | Ответ | Tier |
|---|---|---|
| Ссылается ли smali на какое-либо из имён файлов (`code_transparency`, `fb_code_transparency`)? | Совпадений нет ни в одном дереве `smali*` consumer 2.27.2.2 (имя содержат только `original/META-INF/MANIFEST.MF` и `BNDLTOOL.SF`) | `found` |
| Разбирает или проверяет ли приложение их в рантайме? | in-app потребителя не найдено; нативный или рефлективный доступ не исключён | `inferred` (отрицание по отсутствию) |
| Кто их потребляет? | Внешний верификатор, имеющий JWT и APK/split (раздел 2.4) | `inferred` |
| Наличие `BNDLTOOL.SF` | `original/META-INF/BNDLTOOL.SF` — файл подписи, созданный bundletool, согласуется с конвейером сборки бандла | `found` (файл), `inferred` (смысл) |

---

## 7. Native artifact transparency: `libtransparency.so`

### 7.1 Факты ELF

| Элемент | 2.26.49.6 | 2.27.2.2 | Tier |
|---|---|---|---|
| Размер | 49,720 B | 50,424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Экспорт | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | тот же, offset 0x4b88 (был 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | идентично | `found` |
| Крипто-импорт | только `crypto_sign_open` (libsodium) | идентично | `found` |
| Импорты | 76 (36.1: 75; +`__register_atfork`, `stderr` заменяет `__sF`) | идентично 49.6 | `found` |
| Размер 2.26.36.1 | 59,960 B | n/a | `found` |

Вердикт 2.27.2.2 (`found`): только пересборка. Та же логика, данные, ключи, профили, namespace'ы и max age. Различия — тулчейн: новая секция `.note.gnu.property`, новый build-id, смещения сдвинуты примерно на 0x8c, несколько вынесенных C++-хелперов (4 крошечные добавленные функции, назначение `inferred`). 13 слотов vtable `SignatureResponse`, значащихся "удалёнными" в function diff, — артефакт массового дампа Ghidra, а не удалённый код (код совпадает слово в слово по сдвинутым адресам).

### 7.2 Java-сторона

| Элемент | Значение | Tier |
|---|---|---|
| Класс | `com.whatsapp.infra.transparency.TransparencyVerifier`, загружает `System.loadLibrary("transparency")` | `found` |
| Нативная сигнатура | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Обёртка | `A00(policyName, proof, expectedDigest)`; проверки "Proof bytes are empty", "Expected digest is empty", "Policy name is empty"; `0` = OK, любое другое `n` превращается в "Transparency verification failed with native error code n" | `found` (smali 2.26.49.6) |
| Вызывающие в 2.26.49.6 | `X/1hO` (проверка реестра ODML-моделей, политика `odml_prod`, SHA-256 подписанного содержимого передаётся как digest), `X/WrO`, `X/Xsh` (рефлективная ссылка `verify([B[BLjava/lang/String;)`), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Вызывающие в 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` в `smali_classes13` | `found` |
| Строки рядом с проверкой модели | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Обфусцированные ID вызывающих ротируются в каждой сборке; наборы 49.6 и 2.27.2.2 различаются, и ни один не актуален для более поздних сборок.

### 7.3 Раскладка protobuf (пакет `facebook.bt`, protobuf-lite 3.20.3)

| Сообщение | Поле | Номер | Тип | Назначение |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | счётчик эпохи |
| `SignatureMessage` | `version` | **1** | uint32 | версия записи |
| | `namespace` | **2** | string | namespace артефакта, проверяется по allow-списку профиля |
| | `timestamp` | **3** | uint64 | миллисекунды |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 содержимого артефакта (хеш считает Java-вызывающий) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | отсоединённая подпись Ed25519, 64 B |
| | `key_id` | **3** | uint32 | необязательно; выбирает ключ проверки |
| | `serialized_message` | **4** | bytes | необязательно; точные подписанные байты |

`found`: номера полей прочитаны из тегов сериализатора (`0x08/0x12/0x18/0x22/0x2a` для `SignatureMessage`, `0x0a/0x12/0x18/0x22` для `SignatureResponse`), без изменений в 2.27.2.2. Та же раскладка встречается и как дескрипторы protobuf-c в `libohai.so` (см. `WA_NATIVE_LIBS.md`).

### 7.4 Профили проверки (аргумент имени политики)

У всех пяти `max_age` 0x76a700 с = 7,776,000 с = 90 дней (`found`, пять записей в экспорте, без изменений в 2.27.2.2).

| Политика | Разрешённые namespace'ы | Набор ключей | Назначение |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 ключа) | артефакты заданий federated-analytics, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` и `prod.whatsapp_federated_analytics_jobs` | debug-объединение (4 ключа) | debug-хук |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 ключа) | реестр on-device ML-моделей |
| `odml_staging` | те же 4 (`test.` + `prod.` x 2 имени) | debug-объединение | staging |
| `odml_debug` | те же 4 | debug-объединение | debug-хук |

Namespace'ы `whatsapp_federated_analytics_jobs` и `whatsapp_odml_scam_detection_groups` впервые появляются в 2.26.49.6; в 2.26.36.1 был только `whatsapp_odml_scam_detection` (`found`). Назначение артефактов `inferred` по именам. Имена debug-политик также перечислены как тестовые хуки в `WA_DEV_BETA_FEATURES.md`; prod-политики — те, которые используют поставляемые вызывающие.

### 7.5 Встроенные ключи

| Набор | ID ключей | Где | Tier |
|---|---|---|---|
| только debug | 177, 206 | `.rodata`, 2.26.49.6 offset 0x29cc, 2 записи | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 offset 0x2a14, 2 записи | `found` |

Формат записи: u32 little-endian ID ключа, затем 32-байтный публичный ключ Ed25519. В 2.27.2.2 все четыре побайтно идентичны по файловым смещениям 10848, 10884, 10920, 10956. Значения ключей — в `functions.md` research archive, раздел 3 (публичные ключи, здесь не воспроизводятся). Каждый ID ключа равен последнему байту его публичного ключа (`found` как закономерность); что это сделано намеренно, `inferred`. Какие ключи активны и у кого приватные половины, `unknown`.

### 7.6 Алгоритм (`found`, декомпиляция 2.26.49.6, без изменений в 2.27.2.2)

```
resp = parse SignatureResponse(proof)           -> fail: 1
policy = lookup profile(policyName)             -> unknown/null: 6
digest argument empty                           -> 3
msg = resp.serialized_message if present else serialize(resp.message)
if key_id absent: try every key of the profile
else:             key = profile.keys[key_id]    -> miss: "Invalid key id"
verify: crypto_sign_open(sig(64) || msg, pk)    -> fail: "Invalid signature"
if serialized_message present:
    reparse it, require equal to resp.message in order:
    version, namespace, timestamp, epoch, digest
    -> "<Field>s are different", logged to std::cout as "Failed match: ..."
any failure above                               -> 2
resp.message.digest != digest argument          -> 3
resp.message.namespace not in profile.ns        -> 4
ts = timestamp/1000; ts < now && now - ts > max_age -> 5
else                                            -> 0
```

| Код | Значение | Tier |
|---|---|---|
| 0 | все проверки пройдены | `found` |
| 1 | proof пуст или разбор `SignatureResponse` не удался | `found` |
| 2 | ошибка подписи или равенства полей | `found` |
| 3 | digest пуст или отличается от ожидаемого | `found` |
| 4 | namespace не разрешён профилем | `found` |
| 5 | старше 90 дней | `found` |
| 6 | политика null, неизвестна или получение JNI-строки не удалось | `found` |

Детали: отсоединённая подпись склеивается перед сообщением, чтобы передать в "attached" `crypto_sign_open` из libsodium (хелпер `FUN_00105e14`, имя присвоено в research archive, не оригинальный символ). Timestamp в будущем никогда не считается истёкшим (проверка возраста защищена условием `ts < now`). В библиотеке нет логики Merkle, inclusion-proof, checkpoint, witness или cosignature: только Ed25519 + равенство полей + namespace + возраст (`found` как декомпиляция; отрицание `inferred` по отсутствию). Такие проверки, если они есть, находятся в другом месте (research archive относит их к `libohai.so`).

---

## 8. Ключевые различия

| Не путать | Причина |
|---|---|
| Bundle code-transparency JWT vs `libtransparency.so` | разный подписант (самоподписанный RSA-сертификат vs 4 встроенных ключа Ed25519), разный объект (файлы кода APK vs рантайм-артефакты), разный верификатор (внешний vs in-app). Общего кода или данных не найдено. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | разная схема, имя ключа дайджеста и охват; пересечение только по дайджестам нативных библиотек |
| Совпадение `digest` в JWT vs валидность подписи | совпадение дайджеста говорит, что файл равен перечисленным байтам; без проверки подписи и fingerprint сертификата это ничего не доказывает (здесь не сделано) |
| Имена debug-политик vs production | `fa_job_debug`, `odml_debug`, `odml_staging` принимают namespace'ы `test.*` и объединение из 4 ключей; поставляемые вызывающие используют `fa_job_prod` / `odml_prod` |
| Key transparency (ключи аккаунтов) vs code/binary transparency | `WA_NATIVE_LIBS.md` перечисляет верификатор key-transparency в `libwhatsappmerged.so`; это отдельная подсистема от обоих механизмов здесь |

---

## 9. Заметки / ограничения

- Только статический анализ. Трафик не перехватывался, запусков на устройстве и взаимодействия с живым сервером не было; ничего здесь не `tested`.
- Факты о JWT получены декодированием встроенных в APK файлов; сырые копии в research archive — только пара 2.26.34.4. Числа 2.26.49.6 и 2.27.2.2 взяты из проходов повторной проверки research archive; проверка отсутствия в smali, записи JAR-манифеста и длина подписи перепроверены напрямую на дереве apktool consumer 2.27.2.2.
- Декомпиляция `libtransparency.so` (алгоритм, схема, ключи) выполнена на 2.26.49.6; 2.27.2.2 сравнивалась через diff и выборочные проверки, вердикт: только пересборка.
- Обфусцированные Java-вызывающие (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) привязаны к версии и изменятся.

Unknown / не проверено:

| # | Пункт | Почему |
|---|---|---|
| 1 | Валидность подписи RS256 у любого из JWT | проверка никогда не выполнялась |
| 2 | Является ли формат `fb_` расширением Meta или вариантом Google, используемым другими издателями | APK других издателей не сравнивались |
| 3 | Совпадает ли дайджест `ANDROID_MANIFEST_V2` с бандловым манифестом | нельзя пересчитать из установленного бинарного манифеста |
| 4 | Потребляют ли JWT Google Play или другая сторона | in-app потребителя не найдено; внешнее использование ненаблюдаемо |
| 5 | Заменил ли сертификат подписи более старый | старые снимки не сравнивались |
| 6 | Версия, в которой `libunwindstack_binary.so` изменилась после 2.26.34.4 | промежуточные версии не сравнивались |
| 7 | Перечислял ли Business 2.26.49.5 `libs.so` | не перепроверялось |
| 8 | Совпадение хеша `libgojni.so` с локальным split | нет в локальном split arm64 |
| 9 | Любая связь по потоку данных между схемой JWT и `libtransparency.so` | только отсутствие свидетельств |
| 10 | Как сервер строит `SignatureResponse` и выбирает `key_id` | не выводится из клиента |
| 11 | Является ли равенство key id = последний байт публичного ключа намеренным | только закономерность `inferred` |
| 12 | Какие из четырёх встроенных ключей Ed25519 активны и кто ими владеет | не выводится из бинарника |
| 13 | Существует ли проверка Merkle/witness вне `libtransparency.so` | не охвачено этим отчётом |
| 14 | Реальные типы артефактов за namespace'ами `odml_*` / `fa_job_*` | только имена (`inferred`) |
| 15 | Рантайм-поведение чего-либо из вышеперечисленного на устройстве | никогда не запускалось |
