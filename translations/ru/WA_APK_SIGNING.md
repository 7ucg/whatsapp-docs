<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp APK Signing and Release Channel — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** схемы подписи APK (v1, v2, v3, v3.1, v4), число подписантов и линия сертификатов v3 с публичными отпечатками, Google Play source stamp, паритет consumer и Business, split APK, история по сборкам, прочие подписи внутри пакета (code-transparency JWT, permissions уровня `signature`, самопроверка клиента), константы канала релиза бета-сборки, механика истечения сборки (зашитая в код и управляемая сервером), пути opt-in в бета/тестирование

---

## 1. Обзор

Рассматриваются две разные вещи, обе про вопрос «откуда взялась эта сборка и как долго она живёт»:

| Тема | Что это | Раздел |
|---|---|---|
| Подпись APK | Подпись пакета Android (v1 JAR + v2 + v3 + v3.1 + Google Play source stamp). Доказывает, что файлы — неизменённые артефакты, распространённые через Play, с идентичностью подписи WhatsApp | 2-6 |
| Прочие подписи в APK | Code-transparency JWT (другой ключ), permissions уровня `signature`, собственная самопроверка сертификата клиентом | 7 |
| Канал релиза | Константы «Beta»-flavour сборки 2.27.2.2, заданные при компиляции, метки телеметрии | 8 |
| Истечение сборки | Скомпилированная дата истечения плюс принудительный серверный override (Roadblocks) | 9 |
| Пути доставки беты | Opt-in через Meta Oxygen, ссылка отказа от тестирования в Google Play | 10 |

Цели: consumer `com.whatsapp` и Business `com.whatsapp.w4b`, оба `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, `apktool.yml` + manifest обоих деревьев).

Ключевые факты (`found`, перепроверены через `apksigner` build-tools 36.0.0 на распакованном `base.apk` и всех split APK обоих приложений для этого отчёта):

| Факт | Значение |
|---|---|
| Проверенные схемы | v1, v2, v3, v3.1 = true; v4 = false (нет отдельного `.idsig`, ожидаемо) |
| Source stamp | проверен, подписан `CN=Android, OU=Android, O=Google Inc.` |
| Число подписантов `apksigner` | 1 (линия proof-of-rotation v3 из двух сертификатов) |
| Текущий подписант (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Устаревший подписант (SDK 24-32 и v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer vs Business | Идентичная линия подписантов и идентичный сертификат source stamp |
| Скомпилированное истечение | 2027-02-01 06:05:08 UTC (consumer), через 47 дней после скомпилированного времени сборки |
| Метка канала | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

Связанные отчёты: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 клиентская самопроверка подписи, источник установки), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 заново разрешённые id), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 бета-программа и истечение, те же факты об истечении в форме каталога функций), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (защищённый подписью `MigrationContentProvider`).

---

## 2. Проверка схем подписи

### 2.1 Результат по схемам (2.27.2.2, consumer и Business, base и все splits)

| Схема | Проверена | Примечания | Tier |
|---|---|---|---|
| v1 (JAR signing) | true | Файлы блока `META-INF/BNDLTOOL.SF` и `BNDLTOOL.DSA` (имена файлов указывают на bundletool как инструмент подписи; `inferred`). `.SF` содержит `Created-By: 1.0 (Android)` и `X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | Несёт линию ротации (§3) | found |
| v3.1 | true | Проверена `apksigner`; ротация нацелена на SDK 33+ (§3.2) | found |
| v4 | false | Рядом с распакованными файлами нет `.idsig`. Не оценивалась | found |
| SourceStamp | true | §4 | found |
| Число подписантов | 1 | Линия считается одним подписантом | found |

`X-Android-APK-Signed: 2, 3` в v1 `.SF` — атрибут защиты от удаления подписей со стороны JAR: верификатор, видящий только v1, может обнаружить, что блоки v2 и v3 были удалены (общее поведение Android, назначение `inferred`; сам текст заголовка `found`).

### 2.2 Какая схема применяется для какой версии Android

| SDK устройства | Действующая подпись | Tier |
|---|---|---|
| 23 | только v1 (v2 начинается с SDK 24; `minSdkVersion` в manifest равен 23, поэтому установка на SDK 23 опирается на JAR-подпись, то есть на устаревший сертификат DSA) | inferred |
| 24-32 | подписант v3 `minSdkVersion=24..32`, устаревший сертификат (§3.3) | found |
| 33+ | подписант v3 `minSdkVersion=33..2147483647`, текущий сертификат (§3.2) | found |

### 2.3 Split APK

Каждый bundle поставляется как `base.apk` плюс config/language splits. Все они проверены в 2.27.2.2 (это закрывает прежний пробел «splits не проверялись»).

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, stamp true | то же |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, stamp true | то же |
| `split_config.xxhdpi.apk` | v1-v3.1 true, stamp true | то же |
| `split_i18n_de.apk` | v1-v3.1 true, stamp true | отсутствует в локальном Business bundle |

Каждый split несёт ту же двухсертификатную линию и тот же сертификат source stamp, что и его base. Временные метки source stamp одного bundle отличаются не более чем на 1 с (consumer base `1797629435`, splits `1797629434`; Business base `1797630364`, splits `1797630362`/`1797630363`), то есть штамп ставится при сборке каждого bundle (`found`).

---

## 3. Линия сертификатов подписи

### 3.1 Форма линии

| Свойство | Значение | Tier |
|---|---|---|
| Контейнер | блок подписи v3, цепочка proof-of-rotation из 2 сертификатов | found |
| Старый → новый | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Условие | Новый сертификат применяется начиная с SDK 33; SDK 24-32 сохраняют старый | found |
| Блок v1 | Подписан только устаревшим сертификатом (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Дата ротации | Не в пакете; линия v3 не несёт даты, которую печатает `apksigner` | unknown |

### 3.2 Текущий сертификат (SDK 33+)

| Поле | Значение |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Ключ | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| SHA-256 публичного ключа | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| SHA-1 публичного ключа | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Устаревший сертификат (SDK 24-32 и блок v1)

| Поле | Значение |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Ключ | DSA 1024 (`keytool` помечает алгоритм как отключённый; Android здесь всё равно принимает его для v1/v3) |
| Срок действия (keytool, локальный вид) | 2010-06-26 до 2044-02-16; serial `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| SHA-256 публичного ключа | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| SHA-1 публичного ключа | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

Пара SHA-1/SHA-256 устаревшего сертификата — давно опубликованный отпечаток подписи WhatsApp. Это публичные дайджесты сертификатов, не секреты. Прочтение: долгоживущий ключ был заменён на идентичность `WhatsApp LLC` для современного Android (`inferred`; пакет указывает только цепочку, но не причину).

### 3.4 Перекрёстная таблица отпечатков для проверок

| Применение | С чем сравнивать |
|---|---|
| Отпечаток `adb`/`apksigner` установленной или распакованной сборки на SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| То же на SDK 24-32 или чтение только v1 (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Исторические опубликованные списки отпечатков | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Тест подлинной сборки | Оба сертификата линии плюс проверенный source stamp (§4) |

---

## 4. Google Play source stamp

| Поле | Значение | Tier |
|---|---|---|
| Проверен | `SourceStamp: true` (consumer, Business, все splits) | found |
| DN подписанта | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Ключ | RSA 4096 | found |
| SHA-256 сертификата | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| SHA-1 сертификата | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| MD5 сертификата | `577b8a9fbc7e308321aec6411169d2fb` | found |
| SHA-256 публичного ключа | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| SHA-1 публичного ключа | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Примечание об инструменте | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (информационно; штамп всё равно проверяется) | found |

### 4.1 Что доказывает штамп

| Утверждение | Основание | Tier |
|---|---|---|
| Source stamp внедряется Google Play при распространении и подписывается ключом Google | общее поведение Android/Play | inferred |
| Эти файлы прошли через Play, а не были переподписаны третьей стороной | проверенный штамп + линия WhatsApp вместе | inferred (сильный), каждая часть found |
| Проанализированные APK оригинальные, не репаки | то же | inferred; контраст с данными приложения, модифицированного WAEnhancer, отмеченными в research archive (не собственные prefs WhatsApp) |

### 4.2 Временные метки штампа (Unix-секунды, apksigner «Source Stamp Timestamp»)

| Сборка | Временная метка | UTC | Tier |
|---|---|---|---|
| Consumer `base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (значение), inferred (смысл = время, когда Play поставил штамп на артефакт) |
| Business `base.apk` | `1797630364` | 2026-12-18 21:46:04 | то же |

Штампы примерно на 2 д 15 ч позже скомпилированного времени сборки, используемого проверкой часов при истечении (2026-12-16 06:05:08 UTC, §9.1): только арифметика, связь не доказана.

---

## 5. Consumer vs Business

| Пункт | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| Линия подписантов | `fb920d38…a6c2` / `3987d043…5d44` | идентична | found |
| Сертификат source stamp | `3257d599…bd6d` | идентичен | found |
| Временная метка source stamp | `1797629435` | `1797630364` (+929 s) | found |
| Блок v1 | `BNDLTOOL.SF/.DSA` | то же | found |
| Число permissions с `protectionLevel="signature"` в manifest | 7 | 6 | found |
| Сертификат подписанта code-transparency JWT (§7.1) | `00:47:44:…:79:76` | идентичен по research archive (здесь не извлекался заново) | found (consumer), found in research archive (Business, более старая сборка) |
| Скомпилированное истечение | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

Оба приложения подписаны одной идентичностью, поэтому permissions уровня signature одного приложения могут быть выданы другому (общее правило Android; единственный найденный в пакете потребитель — передача через `MigrationContentProvider`, описанная в [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md), назначение `inferred`).

---

## 6. История по сборкам

| Сборка | Приложение | Схемы | Подписанты | Изменение линии / штампа | Источник | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | consumer | v1, v2, v3, v3.1 true; v4 false | 1 | базовая линия: те же три отпечатка, что ниже | research archive `Etc/apk-signing-certificate.md` | found (research archive) |
| 2.26.49.6 | consumer | то же | 1 | нет относительно 2.26.48.10 | research archive | found (research archive) |
| 2.26.49.5 | Business | то же | 1 | нет; первая проверка Business, идентична consumer | research archive | found (research archive) |
| 2.27.2.2 | consumer + Business | то же | 1 | нет | research archive и повторный прогон в этом отчёте | found |

Вывод по четырём проверенным сборкам: ни сертификат, ни линия не менялись; три SHA-256 дайджеста (текущий, устаревший, source stamp) побайтно идентичны в каждой сборке и в обоих приложениях. Сборки старше 2.26.48.10 и более старые Business-сборки, чем 2.26.49.5, не проверялись (`unknown`).

Воспроизведение:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Прочие подписи в пакете (не путать)

### 7.1 Code-transparency JWT

| Пункт | Значение | Tier |
|---|---|---|
| Файлы | `META-INF/code_transparency_signed.jwt` (21,658 B в 2.27.2.2), `assets/fb_code_transparency_signed.jwt` (28,286 B) | found |
| JWT | `alg RS256`, `x5c` с 1 сертификатом | found |
| DN сертификата | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, самоподписанный | found |
| Срок действия | 2026-08-18 19:47:11 GMT до 2028-08-17 19:47:11 GMT | found |
| Отпечаток SHA-256 | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| Связь с подписью APK | Другой ключ. Идентичность подписи кода Meta Platforms над списком хэшей файлов кода, а не идентичность распространения Play | found (ключ), inferred (роль по конвенции code-transparency в bundletool) |
| Валидность подписи JWT | не проверена (нет trust anchor) | unknown |
| Предупреждение `apksigner` | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` и `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` не покрыты JAR-подписью (предупреждение инструмента о неподписанных записях META-INF, не сбой проверки) | found (research archive, 2.27.2.2) |

Research archive хранит полный декод в `Etc/code-transparency.md` (схемы, списки файлов). Ни один отчёт docs-репозитория не покрывает это сверх однострочного упоминания в [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) (`libtransparency`, другой компонент).

### 7.2 Использование сертификата подписи на стороне клиента

| Механизм | Деталь | Отчёт |
|---|---|---|
| Самопроверка подписи | Gate (`X/1dT.A00` в 2.27.2.2) принимает только version codes `270200200..270200208`, хэширует установленную подпись SHA-1; верификатор (`X/MKi.A00` + `X/JQL.A00`, роль по форме вызова) сравнивает имя пакета и замаскированный XOR SHA-256 со встроенными значениями. Результат уходит в общий атрибут WAM 6251 (только телеметрия, принуждения не найдено) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Источник установки | `getInstallSourceInfo` / `getInstallerPackageName` сравниваются с `com.android.vending`, атрибут WAM 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Встроенные ожидаемые значения сертификата | не сравнивались заново с отпечатками §3 в этом отчёте | unknown |
| AB props dev-подписи | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): места вызова в 2.27.2.2 не найдены (имена из каталога 2.26.35.8, `inferred` для этой сборки; отсутствие читателя по литеральному коду не доказывает отсутствие) | WA_DEV_BETA_FEATURES.md |

### 7.3 Permissions manifest уровня signature (2.27.2.2)

| Пункт | Деталь | Tier |
|---|---|---|
| Consumer permissions с `protectionLevel="signature"` | 7, включая `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | не объявлен в consumer manifest | found |
| Значение | Приложение, подписанное той же линией, может обладать этими permissions; переподписанный репак — нет (правило платформы Android) | inferred |

---

## 8. Константы канала релиза

Поставляемые APK 2.27.2.2 скомпилированы как **beta flavour** без переключателя во время выполнения (`found`). Собственный `BuildConfig` WhatsApp свёрнут R8; маркеры ниже — литералы и константы, разбросанные по классам.

| Маркер | Значение | Где | Tier |
|---|---|---|---|
| Экран About | литерал `"2.27.2.2"` в `Version %s (Beta)` (у Business тот же текст) | `com.whatsapp.settings.ui.help.About` | found |
| Атрибут телеметрии `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) и около 20 других эмиттеров | found |
| Атрибут телеметрии `app_distribution` | `"store"` | те же эмиттеры | found |
| Атрибут телеметрии `app_is_beta_release` | `true` (строка встречается 21x consumer, 23x Business) | то же | found |
| Карта user-info экспериментов | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | см. [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Совпадение `min_versions` bug-bash | платформа `android`, тип сборки `beta`, литерал версии `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Путь отклонения | отправляет `release_channel "BETA"` | отклонение deep-link | found |
| Соседние типы сборки | строки диалога называют `beta`, `alpha`, `debug` отдельными внутренними типами сборки; этот APK — `beta` | строки `DeepLinkActivity` | found |
| Список capabilities companion | безусловные `is_primary_beta_build`, `external_web_beta_opt_in` | `X/Pef.A0f` | found |
| Маркеры схемы БД | строки `wa_db_schema_version` / `schema_version` содержат `ConsumerBeta-<md5>` (три значения в `X/0kr`, `X/29E`, `X/1uS`); смысл (защита обновления/отката по каналу) | | found (строки), inferred (смысл) |
| Только для беты | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, виден только в `toString`) | | found (строки), unknown (эффект) |
| Почта поддержки | тема `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) на `android@support.whatsapp.com` | `X/IF0` | found |
| Серверные universes | имена universe MobileConfig `*_android_beta_universe` в таблице `X/ZBp` примерно на 390 записей (серверные A/B-группы, нацеленные на бета-аудиторию, `inferred` по именам) | | found (имена), inferred (смысл) |

### 8.1 Константы типа сборки, которые все `false`

| Пункт | Значение | Tier |
|---|---|---|
| `android:debuggable` (оба manifest) | `false` | found |
| Флаги `EndToEnd` `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | все свёрнуты в `false` (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Телеметрия `is_debug_build` | константа `false` | found |
| `BuildConfig` сторонних библиотек | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 Изменение относительно базовой линии 2.25.20.83

| Пункт | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (по [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| База истечения | база + (90 + k) дней, jitter из значения, производного от номера телефона | единственная константа через 47 дней после скомпилированного времени сборки | found |

---

## 9. Механика истечения сборки (Roadblocks)

### 9.1 Скомпилированные константы (2.27.2.2)

| Значение | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Истечение (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (перепроверено в smali) |
| Скомпилированное время сборки (проверка часов) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Срок жизни | 47 дней (2026-12-16 до 2027-02-01) | 47 дней | found (арифметика) |
| Остаток на 2026-12-31 | 32 дня | 32 дня | found (арифметика) |
| Окно «далеко за истечением» | `0x757b12c00` ms = 365 дней | то же | found |

Метод истечения у consumer также читает значение, производное от номера телефона, и логирует `Roadblocks/regularExpirationDate: phone number format not valid`, когда его не удаётся разобрать, но возвращаемая им дата — скомпилированная константа в обеих ветвях (`found`, чтение smali; производное значение в возвращаемой дате не используется). Поэтому jitter по аккаунтам из 2.25.20.83 в логике даты 2.27.2.2 отсутствует (`found`).

### 9.2 Разрешение эффективного истечения (`X/0A7.A00()`)

| Приоритет | Источник | Tier |
|---|---|---|
| 1 | pref `software_forced_expiration` (long ms), если > 0 | found |
| 2 | pref `client_expiration_time` (long ms), если > 0 | found |
| 3 | скомпилированная константа (§9.1) | found |

| Метод | Поведение | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, кэшируется в поле | found |
| `A02()` clock-wrong | true, если существует сохранённый `clockWrongDate`, или `now` раньше скомпилированного времени сборки (лог `roadblocks/isclockwrong build time in future`), или `now` более чем на 365 дней позже истечения (лог `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 Серверное истечение

| Путь | Эффект | Tier |
|---|---|---|
| Сбой логина с `expiration_time` (`X/0dw`, логирует `MessageHandler/onSoftwareHasExpired/send` и `.../recv/software-expired`) | записывает pref `software_forced_expiration` (запасной вариант now), затем `X/1Q3.A02` отдаёт управление экрану roadblock | found |
| Код причины сбоя `405` с атрибутом `t` (секунды) | по [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4; не выделялся заново в проходе research archive, написавшем этот отчёт (в том проходе: код `unknown`) | found (docs-отчёт), unknown (ракурс research archive) |
| Дочерний элемент `ib` `client_expiration` с `t` | записывает `client_expiration_time` через `X/0cX.A02(long)` (логирует `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (docs-отчёт) |
| Обновление приложения (`X/5BC`, `Roadblocks/onAppUpdated`) | очищает оба prefs | found |
| Строка причины | `WA_VERSION_EXPIRED`: «This version of WhatsApp is no longer supported. Please download the latest version» (`X/Q0z`) | found |
| Телеметрия | поля WAM `client_expiry_*`; событие строится в диалоге истечения | found |

### 9.4 UI и периодичность

| Элемент | Деталь | Tier |
|---|---|---|
| Периодичность предупреждений | `X/0cX.A01()` возвращает оставшиеся дни; подавляется на 24 ч через pref `software_expiration_last_warned` (логи `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Диалог истечения | `X/IWu`, layout `0x7f0e1686` (id `software_too_old*`): заголовок «Update WhatsApp», «This version of %1$s became out of date on <date>…», «Download» открывает Google Play | found |
| Вариант с неверными часами | «Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart» (ссылка `date-settings`) | found |
| Кнопка отказа от беты | `beta_optout_text` / `beta_optout_button` («Leave Testing Program»), `visibility=gone` в XML, но безусловно выставляется VISIBLE в `X/IWu`; клик (`X/JYH` case `0x20`) открывает `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

Порядок диалогов на домашнем экране (неверные часы, затем истечение, затем предупреждение за последние 3 дня) описан в [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 и здесь не повторяется.

---

## 10. Доставка беты и пути opt-in

| Путь | Механизм | Доказательство | Tier |
|---|---|---|---|
| Meta Oxygen «Early access to features» | Строка в Settings, закрытая AB `0x5617` (22039, имя `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` из каталога 2.26.35.8) и не-companion. Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` на surface `whatsapp-android-www`, переменные `device_id`, `group_identifier`, `package_name`; строка лога consumer содержит `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta`. Для допуска нужен device id Meta AppManager (content provider `content://com.facebook.appmanager.attribution`, pref `preloads_app_manager_id`); без него экран показывает «unavailable» | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Кто может записаться | Только устройства с предустановкой Meta AppManager/Oxygen (`inferred`: у обычного Play-телефона id нет) | | inferred |
| Значения Business Oxygen | `group_identifier` / `package_name` в открытом виде в smali Business не найдены | | unknown |
| Тестирование в Google Play | Ссылка `https://play.google.com/apps/testing/<package>`, открываемая из диалога истечения; UI «join» в приложении нет | `X/07p.A05` | found (ссылка), inferred (бета-трек Play существует; та же ссылка есть и в общем коде 2.25.20.83) |
| Проверка установщика Play | `getInstallerPackageName(self) == "com.android.vending"` выбирает поведение установщика on-demand модулей (`X/1eV`, `X/0sH`) | | found; поведение при sideload inferred |
| Синхронизация web beta | действие app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) от связанного web-клиента; телефон только отражает его | | found |

Подробности по каждой программе (id мутаций Oxygen, строка dogfooder, bug bash) — в [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 и в заметке research archive `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

Цепочка, связывающая подпись и канал (`inferred` в целом, каждый узел `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Подводные камни и ключевые различия

| Путаница | Реальность |
|---|---|
| «У APK 2 подписанта» | Для `apksigner` один подписант; два сертификата — одна линия ротации |
| «Сертификат Brian Acton — текущий» | Только для SDK 24-32 и блока v1; SDK 33+ использует `WhatsApp LLC` |
| «Source stamp = подпись WhatsApp» | Это штамп Google поверх артефакта, распространяемого через Play |
| «Сертификат code-transparency = сертификат подписи APK» | Другой ключ (`00:47:44…`, Meta Platforms Inc.), другое назначение |
| «6251 = 1 что-то принудительно обеспечивает» | Только атрибут телеметрии; принуждения не найдено |
| «Истечение по аккаунтам (jitter от номера телефона)» | Не в 2.27.2.2; одна скомпилированная дата плюс prefs серверного override |
| «`build-channel-gates` говорит, что вшитой даты в сборке нет» | Тот прежний проход research archive нашёл только prefs; скомпилированную константу в `X/0A7` нашёл более поздний проход beta-programs и здесь перепроверил |
| id `X/*` в этом отчёте | Привязаны к версии 2.27.2.2; ротируются в каждой сборке |

---

## 12. Примечания / ограничения

Только статический анализ. Ничего не тестировалось на устройстве или сервере; трафик не перехватывался. Факты о подписи получены из вывода `apksigner`, `keytool` и `openssl` по поставляемым файлам; факты о коде — из smali деревьев apktool 2.27.2.2.

| Пункт | Состояние |
|---|---|
| Проверка цепочки до корня для сертификата source stamp | не выполнена (нет закреплённого trust anchor); `SourceStamp: true` от `apksigner` принят как есть (`unknown` сверх этого) |
| Схема v4 | не оценивалась (нет `.idsig`) (`unknown`) |
| Дата и причина ротации линии | не в пакете (`unknown`) |
| Сборки до 2.26.48.10, Business до 2.26.49.5 | не проверялись (`unknown`) |
| Встроенные ожидаемые значения сертификата самопроверки клиента vs отпечатки §3 | не сравнивались заново (`unknown`) |
| Сертификат code-transparency Business | идентичен по research archive (более старая сборка); для 2.27.2.2 не извлекался заново (`unknown` для этой сборки) |
| Валидность подписи JWT code-transparency | не проверена (`unknown`) |
| Какой код сбоя несёт `expiration_time` / `client_expiration` | записано в docs-отчёте по бете (405 + `t`); проход research archive beta-programs оставил `unknown`; здесь не прослеживалось заново |
| Эффект прочих вызывающих `X/0A7` (регистрация, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) при истечении | не прослежен (`unknown`) |
| Скомпилированные значения AB по умолчанию для 0x5617 и dev-signature props в 2.27.2.2 | известны только значения по умолчанию из каталога 2.26.35.8 (false); актуальное значение назначается сервером по аккаунту (`unknown`) |
| Существует ли бета-трек Play | найдена только ссылка отказа (`inferred`) |
| Business Oxygen `group_identifier` / `package_name` | `unknown` |
| Смысл временной метки source stamp | `inferred` (время, когда Play поставил штамп на артефакт) |
| Не перепроверялось в этом отчёте | внутренности Oxygen/App Manager, bug-bash, счётчики атрибутов телеметрии, имена universe `X/ZBp`, сравнение с базовой линией 2.25.20.83 (взято из research archive и docs-отчёта по бете) |
| Перепроверено в этом отчёте | `apksigner` на consumer и Business `base.apk` и всех локальных splits; сертификат v1 через `keytool`; сертификат code-transparency через `openssl`; константы истечения и порядок приоритетов в smali `X/0A7` / `X/09v`; счётчики permissions manifest; уровни SDK в `apktool.yml` |
| Локальный Business bundle | содержит только `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` (без `split_i18n_de`) |
