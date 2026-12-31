<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# WhatsApp Beta, Debug and Developer Features — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Область:** бета, debug, developer, internal (сотрудники/dogfood), test/mock, диагностические и ещё не запущенные функции в consumer `com.whatsapp` и Business `com.whatsapp.w4b` 2.27.2.2: механизмы активации (AB props, prefs, intents, system properties, build gates), проверенный каталог функций, функции, которые есть, но выключены, различия consumer и Business, бета-канал и срок жизни сборки, подводные камни, ограничения

---

## 1. Обзор

Статический разбор двух сборок (consumer `AppShell`, Business `SmbAppShell`, обе 2.27.2.2, деревья apktool). Вопрос: какие beta/debug/developer/internal/test/diagnostic/dark-функции есть в коде, что управляет каждой и каково скомпилированное значение по умолчанию. Источник: research archive `Etc/dev-beta-features-2.27.2.2/` (13 угловых sweep-ов, 349 ключей функций, 240 глубоко проверены в 40 группах; если sweep и deep-файл расходятся, приоритет у deep-файла). На устройстве или сервере ничего не запускалось: ни одна строка не `tested`.

### 1.1 Краткие ответы

| Вопрос | Ответ | Tier |
|---|---|---|
| Debuggable-сборка? | Нет. `android:debuggable="false"` в обоих манифестах, `android:testOnly` нет | found |
| Секретные коды набора номера? | Нет. Ноль intent-фильтров `android_secret_code` / `SECRET_CODE` в обоих манифестах | found |
| Флаги типа сборки | Класс Meta-харнесса `com.facebook.endtoend.EndToEnd` логирует `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild`, все false («Not debug build» при старте) | found |
| Что включает живые developer/internal-поверхности? | Доставляемые сервером AB props: числовой код через один резолвер, скомпилированное значение почти всегда `false`. В обычной установке на клиенте их ничто не переключает | found (механизм), unknown (серверное значение по аккаунту) |
| Meta-internal debug-хаб | Вырезан. `DebugToolsActivity`, Wamo-debug-экраны, WAMO dogfooding-хаб, `com.whatsapp.debug.*` остались только как обработчики меню или места запуска; классов нет ни в одном dex обоих APK | found |
| Инертные хуки | Prefs, intent extras, маркерные файлы и system properties, которые читает релизный код, но которые ничто в приложении не пишет. Переключаются только при доступе к приватному хранилищу приложения или shell устройства | found (читатели, писателя нет), unknown (динамические/JNI-писатели) |
| Бета-канал? | Да. Константы `release_channel=beta`, `app_build=beta`; About показывает «Version 2.27.2.2 (Beta)»; скомпилированный срок 2027-02-01 06:05:08 UTC (Business 06:06:54), через 47 дней после времени сборки | found; бета-трек Play inferred |
| Пользовательские opt-in | Настройки > «Early access to features» (группа Oxygen `wa_public_beta`, AB 22039, работает только в consumer) и внутренняя строка «Join Beta» / «Become a dogfooder» (AB 22822). Обе скрыты по умолчанию | found |

### 1.2 Классы функций

| Kind | Значение |
|---|---|
| debug UI | Экран, оверлей, пункт меню или жест для разработчиков |
| internal row | Строка для сотрудников/dogfood внутри обычного экрана |
| beta program | Opt-in, QA-сессия или маркер канала |
| dev tool | Локальное переопределение или инструментарий |
| endpoint override | Выбирает staging/tier/host |
| test hook | Pref, extra, файл или property, читаемые тестовым кодом |
| build gate | Факт времени компиляции или манифеста |
| diagnostic | Логирование, баг-репорты, crash/ANR |
| dark feature | Поставляемый продуктовый код, по умолчанию выключен |
| mechanism | Инфраструктура, от которой зависят другие строки (сама не функция) |

### 1.3 Правила доказательности этого отчёта

- Tiers по `IMPORTANT.md`: `found` = прочитано в указанных smali/res/manifest/native strings; `inferred` = выведено из found-фактов; `unknown` = не определено. «found (code), inferred (audience)» = путь в коде прочитан, для кого он, выведено.
- «Default» = скомпилированное значение по умолчанию (consumer-таблица `X/07U`, Business `X/07H`; значения идентичны, кроме кода 45720). Живое серверное значение по аккаунту для каждого AB prop `unknown`.
- Имена AB props взяты из legacy-каталога 2.26.35.8 и сопоставлены по числовому коду; имя есть только у 43.7% кодов, имена для 2.27.2.2 `inferred`, коды `found`.
- «Absent» в smali = нет попадания `rg`; динамический или JNI-доступ не исключён, поэтому отсутствие `unknown`, а не false.
- Нативные библиотеки Business упакованы в superpack `libs.so` и не распаковывались: любое нативное утверждение про Business `unknown`.
- Обфусцированные id (`X/07T`, ...) это указатели 2.27.2.2, разрешённые в этой сборке; они меняются от сборки к сборке. Стабильные ручки: строки, ключи prefs, имена манифеста, AB-коды.
- Отчёт описывает, как код гейтится. Это не способ обойти баны, аутентификацию, аттестацию или серверные защиты.

---

## 2. Механизмы активации

### 2.1 AB props и MobileConfig (главный переключатель)

| Часть | Деталь (2.27.2.2) | Tier |
|---|---|---|
| Резолвер | Consumer `X/07T` (abstract) с подклассом `X/07U`, держащим пять скомпилированных карт значений по умолчанию; Business `X/07G` с `X/07H`. Типизированные чтения: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Локальное хранилище | Файл SharedPreferences `ab-props`, один ключ на десятичный код. Побеждает сохранённое значение, иначе скомпилированное по умолчанию (точный порядок fallback внутри `X/07T.A08` не проверен) | found |
| Путь записи с сервера | IQ `get` в namespace `abt` с хешем, записывается refresh-ом (`ab_props:sys:refresh`) | found |
| Откат при crash-loop | Два восстановления по счётчику крашей: сохранённый файл меняется обратно на 5, ещё один шаг на 10 | found |
| Форма таблицы по умолчанию (consumer) | 24,599 кодов: bool 19,404 (1,614 `true`, 17,790 `false`), int 3,898, string 929, JSON 184, float 184. 50 props с KILL/KILLSWITCH в legacy-имени по умолчанию `true` | found |
| Типизированные дескрипторы | Несут production- и debug-значение по умолчанию; debug-значение отличается от production у 1,108 props (Business 1,118), но debug-слот в релизе никогда не читается: мёртвые данные | found |
| Tamper-хеш | `X/19R` хеширует `ab-props` (кроме ключей `ab_props:`, `prop_override:`, `mc_expo:`) и хранит его в зашифрованном виде; UI нет | found (sweep-level) |
| Это не dev-переопределение | Prefs `ab-props` это кеш значений, назначенных сервером | found |

**Identity-props, открывающие «internal»-ветки** (все по умолчанию `false`, назначаются сервером; имена `inferred`):

| Code | Hex | Legacy name | Что гейтит (найдено 1777 и 2945 мест чтения; эффекты остальных выведены из имён) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Главный переключатель: строка уровня Private Processing (TEE) и internal-диалог функции, маршрут bug-bash и предзагрузка сессии, внутренний вариант баг-репорта |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | IQ переопределения страны сервера платежей |
| 1570 | 0x622 | IS_META_EMPLOYEE | Ветки для сотрудников |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Дополнения в загрузке debug-info |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | WAMO-internal ветки (сам хаб вырезан) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Bloks-ветки для сотрудников |

Многие чтения лишь метки, отправляемые серверам, а не гейты функций (эффекты inferred).

**Таблица переопределений MobileConfig.** Meta `MobileConfigOverridesTableHolder` (JNI `mobileconfig-jni`) при инициализации загружает локальный файл переопределений по параметрам, если он есть (`hasOverridesFile()`; переопределения bool/int/string/experiment). Писателя в приложении нет, в обычной установке файла нет, грамматика и расположение не расшифрованы; нативная проверка подтверждена только на consumer-библиотеке (found; грамматика unknown).

**Варианты bug-bash и ссылка `override-abprops` инертны.** Сессия bug-bash может нести AB-prop `variants`, но применяющий их код это вырезанная заглушка (§6.3). Хост `override-abprops` распознаётся и диспетчеризуется на маршрут 0x9a, no-op `finish()`; парсера нет.

### 2.2 Локальные пути переопределения (не AB props)

| Путь | Где | Эффект | Писатель в релизе | Tier |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, файл `tee_prefs` | Consumer `X/0u9`, Business `X/0tu` | Уровень Private Processing PROD или STAGING (DEBUG отфильтрован) | Строка настроек Private Processing (видна только при AB 1777) и confirm-диалог «Internal Feature» | found |
| `pref_tee_debug_config_overrides(_enable)` | Обработчики TEE-запросов | Debug-переопределения запроса/конфига | не найдено (только читатели; пункты меню, которые его писали, никогда не создаются) | found |
| `aura_flags_prefs`, ключи `flag_override_<AB code>` | Лист Aura Flags | Переопределение гейтинга Aura по каждому benefit | Сам лист, доступный только при AB 0x63c7 == 16767 | found |
| Файл `<filesDir>/debug_chat_host` (сериализованная String) | Consumer `X/1TP`, Business `X/1Sp`, читается при каждом подключении к чату | Переопределяет chat host | нет | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Стек Labyrinth (consumer) | Debug-тосты | нет | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Переопределение поддержки страны в платежах; sandbox-параметр `payment_dev_cycle=dev` | нет | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | VoIP UI | Принудительно показывает экран согласия codec-avatar | нет | found |
| `mock_acs_reqeust` (sic) | Подмена DI | Mock-провайдер запросов (значение «ACS» inferred) | нет | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Читается и отбрасывается; нативный флаг прослежен до ctx+0xab2; в этой сборке не активный обход | нет | found |
| Business `ae_precheck_debug_override_ineligible`, ключи `maiba_onboarding_prefs`, pref задержки пропуска BBPro | Prefs Business | Принудительная допустимость / периодичность / задержка пропуска | BBPro: скрытые id меню 100+ в `PremiumMessagesMainActivity`; остальные нет | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | Нейтрализован kill switch AB 0x72bc (29372, по умолчанию `true`) | нет | found |
| Серверный IQ `get-country-override` | Инициализация платежей `X/Jv5` | Переопределение страны платежей | сервер, только при AB 2945 true | found |

### 2.3 Intents и deep links

| Вход | Цель | Гейт | Состояние | Tier |
|---|---|---|---|---|
| Path-форма URL `bugbash` из одного сегмента (`feature_id`, `feature_name` обязательны; `variants`, `min_versions`, `category` опциональны) | `DeepLinkActivity` маршрут 0xEA, сохраняет сессию bug-bash | Аккаунт на устройстве и AB 1777 | Работает только для аккаунтов internal-tester; форма манифеста `whatsapp://bugbash` мертва (классификатор не возвращает маршрут, обработчик отбрасывает эту схему) | found; веб-форма ссылки inferred из autoVerify-фильтра |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Маршрут 0x9a | нет | Распознаётся, no-op `finish()`; применить AB-значение нельзя | found |
| `wajest://test?action=jest_auto_login` | Билдеры в меню `RegisterPhone` / logout | n/a | Ни схемы `wajest`, ни `JestE2EDeepLinkActivity` нет ни в одном манифесте: инертно | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Mock-маршруты Maiba | Только Business, гейты Business Maiba | Пути mock-данных, выключены | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, ссылки `incognito`, ссылка code-linking (nonce `adl_deep_link_nonce`) | Staged-продуктовые ссылки | AB по функции | Выкл (caravan завершается, пока гейт выключен) | found |
| Activities только с explicit intent (без фильтра, не exported) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | нет | В коде нет лаунчера (отсутствие found; динамический запуск не исключён) | found |
| Exported, но с проверкой вызывающего | `WhatsAppBugReportingBridgeActivity` (без фильтра), `InstrumentationAuthActivity` / `InstrumentationService` | Allow-list доверенных вызывающих Meta (подпись/пакет) | Вызываются только пакетами из allow-list, подписанными Meta | found |
| Intent extras / аргументы фрагментов без билдера в приложении | `debug_shared_device_prototype` (плюс AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (PMA graduation, consumer), `skip_device_binding` | extra присутствует | выкл | found |
| Таблица reject deep-link | Таблица причин отказа `DeepLinkActivity` на 81 случай, AB-гейт по каждой ссылке; сначала пробуется новый резолвер «DFA», legacy switch как fallback | по ссылке | mechanism | found |

### 2.4 System properties, маркерные файлы, окружение

| Имя | Кто читает | Эффект | Требуется | Tier |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (Android- или Java-property == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Тестовый режим Meta: mock-покупка, E2E-ключи прокси, пропуск сбора возраста, инъекция заголовков | запись привилегированного property | found |
| `files/allow_config_load` (обычный файл, принадлежащий root) + `files/e2e/config.json` с объектом `systemproperties` | `EndToEnd.<clinit>` | Устанавливает Java properties до того, как их кто-либо прочитает | маркерный файл, принадлежащий root | found |
| `fb.e2e.webdriver_config` (Java) | Билдеры GraphQL-запросов | Добавляет заголовок `X-FB-E2E-Config` | E2E-режим, непустое значение | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Обработчики регистрации | Пропускает шаг сбора возраста (связь с `supports_paa=1` inferred) | Java property + E2E-режим | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Нативный флаг `e2e_inject_synthetic_pcm` (нативный эффект unknown) | property | found (Java), unknown (native) |
| `debug.wa.parallel_export_override` | Экспортёр миграции чатов | `1`/`true` принудительно параллельный экспорт чанков, любое другое непустое принудительно последовательный, не задано следует AB 0x77cf (30671) | shell/root | found |
| `debug.wa.osmosis_override` | `X/NnG` | Принудительно включает/запрещает доступность переноса данных iOS-в-Android на уровне ОС | shell/root | found |
| Hostname-property TEE fwdproxy | `TeeTigonHttpClient` | Направляет трафик OHTTP/TEE через прокси-хост, учитывается только внутри E2E-режима | E2E-режим + property | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Инфраструктурные классы Meta | Трейсинг, логирование class-coverage, маркеры харнесса | property | found |
| Нативное окружение `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Многословность/каталог логов | окружение процесса; приложение никогда не вызывает `Os.setenv` | found (sweep-level) |

Замечание о платформе (inferred): установка system properties или правка приватных prefs приложения требует доступа уровня shell/root. Это хуки тестовой инфраструктуры, а не пользовательские функции.

### 2.5 Гейты сборки, манифеста и идентичности

| Гейт | Факт | Tier |
|---|---|---|
| Флаги приложения | `debuggable=false`, нет `testOnly`; consumer `gwpAsanMode` 1 на API 31+ (Business `default`); `hasFragileUserData`; consumer `largeHeap` false, Business true | found |
| Нет `BuildConfig` | Ни в одном дереве нет класса `BuildConfig` уровня приложения; тип сборки выражен строковыми литералами и константами харнесса | found |
| Маркеры беты | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` в user-info-карте экспериментов (`X/NZZ` consumer, `X/Fxc` Business с `platform=smba`); строка About «Version %s (Beta)»; телеметрия `app_is_beta_release` | found |
| Гейт установщика | Фабрика провайдера при каждой установке сравнивает пакет установщика с Google Play | found |
| Приложение-маркер Meta | Установленный пакет `com.meta.testing`, подписанный закреплённым ключом Meta и несущий meta-data `com.meta.testing.group`, питает группу эксперимента | found (code), unknown (device) |
| Доверие к debug-подписанным носимым | Доверие к пакету `stella_debug` и fallback на debug-сервер в `SocketClientTransport` требуют, чтобы сам WhatsApp был подписан dev-ключом | found |
| Тестовый компаньон Play Billing | Путь библиотеки (billing-eap) используется только если meta-data приложения `enableBillingOverridesTesting` равна true; meta-data нет в обоих манифестах: мёртво | found |
| Fallback dex Exopackage | Два хука Buck exopackage в загрузчике dex; первый поиск должен провалиться, здесь не проваливается | found |
| Эксперименты Dextricks GK | 35 констант, называющих переключатели загрузчика dex/ART (например `disable_dex_verifier`), маркерные/GK-файлы | found |
| Проверка сертификата DCC в debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, по умолчанию `true`, Java-читателя нет (инертно) | found |
| Network security config | Побайтно идентичен в обоих приложениях: `base-config` cleartext разрешён, trust anchors `system` и `user` (запись user с `overridePins="true"`); domain-config для `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` с выключенным cleartext; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` несут набор из 22 pin. Наследование набором pin базовых anchors inferred из правил платформы. Тот же блок есть в 2.25.20.83, отсутствует в 2.24.1.71. Управляет только платформенными HTTP-стеками; сокет Noise/chatd не охвачен (inferred). Статическое чтение, трафик не наблюдался | found / inferred |
| Эвристики идентичности (клиентские, только механизм) | Рабочий поток загрузки QPL помечает `is_employee` / `is_tester` (идентичности в стиле fictional-555 и внутренних доменов); фильтр контактов убирает контакты, похожие на сотрудников, при включённом AB 20700; слой passkey специально обрабатывает шаблон тестового номера | found |

### 2.6 Скрытые жесты и пункты меню

Кодов набора номера нет. Все доступные жесты гейтятся AB:

| Жест / пункт | Гейт | Tier |
|---|---|---|
| Встряхнуть телефон (rage shake) | AB 0x1128 (4392) internal; AB 0x278f (10127) public плюс пользовательский pref | found |
| Долгое нажатие на голосовое сообщение | AB 0x21b8 (8632) и главный AB транскрипции 0xb4a (2890) | found |
| Долгое нажатие на строку списка design-system | AB 0x1eac (7852) плюс атрибут layout по строке (задан у 219 из 792 строк) | found |
| Overflow зрителя статуса «Media Quality» | AB 15770 | found |
| Overflow настроек резервной копии чата «Backup Info» | AB 0x8ac5 (35525), не под Sapienz | found |
| Overflow Aura «Aura Flags» | AB 0x63c7 (25543) равен 16767 | found |
| Обработчики `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business «Email Debug logs» | Производитель меню или DI-привязка (0x21f) отсутствует | found |

---

## 3. Каталог функций (проверенный)

Одна строка на отдельную функцию; дубликаты deep-файлов объединены. **APK:** C consumer, B Business.

### 3.1 Debug-поверхности в приложении и internal-строки

| Функция | Kind | APK | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Отчёт только для чтения: AB props, оценка размера резервной копии, состояние баннера хранилища, копирование в буфер | Пункт меню настроек резервной копии чата, AB 0x8ac5 | выкл | found |
| Действия «[Debug Only]» транскрипции PTT | debug UI | C+B | Долгое нажатие на голосовое: очистить транскрипцию, debug-транскрипт, режим только ручной для длинных сообщений | AB 0x21b8 И главный AB 0xb4a | выкл | found |
| Debug-панель элемента списка WDS | debug UI | C+B | Debug-панель по долгому нажатию на строках design-system | AB 0x1eac И атрибут строки | выкл | found |
| Debug-строка ранкера аудитории статуса | debug UI | C+B | Debug-заголовок в выборе аудитории статуса | AB 0x52b1 (21169) | выкл | found |
| Пункты debug-меню по поверхностям | debug UI | C+B | Один живой пункт «Media Quality» в просмотре статуса; 7 других debug-пунктов только с обработчиком | AB 15770 | выкл | found |
| Debug-оверлей видео (`FbVideoDebugDialog`, плеер Hero) | debug UI | C+B | Текстовый оверлей с внутренностями плеера | AB 20031 (0x4e3f) | выкл | found |
| Индикатор internal-группы | internal row | C+B | Бейдж «INTERNAL» под названием группы | AB 18109 (0x46bd) И флаг группы на объекте группы | скрыт | found |
| Повышение логов ARCI / Hera | diagnostic | C | Повышает многословность логов стека носимых (`com.meta.wearable.warp`), запускает периодическое логирование статистики подключения; UI нет (метка «debug view» вводит в заблуждение) | AB 9245 (0x241d), читается в трёх местах | выкл | found |
| Лист Aura Flags и симуляция подписки | dev tool | C+B | Локальное переопределение флагов benefit Aura (WhatsApp Plus / Meta One); «WA+ Simulation Mode» | Меню требует AB 0x63c7 == 16767; симуляция требует AB 26086 (0x65e6) | выкл | found |
| Строка и confirm-диалог «internal features» Private Processing | internal row | C+B | Строка настроек, ставящая переопределение уровня TEE в STAGING; подтверждающий диалог только для сотрудников | AB 1777; диалогу также нужны: нет переопределения уровня, ToS группы AI TEE, бот Meta AI в группе | скрыта | found |
| Внутренняя строка «Log out» (плюс legacy-вариант «[Internal][Old]») | internal row | C+B | Настройки > Аккаунт, выход с диалогом сохранить-или-стереть | AB 16405 (0x4015) true и AB основного выхода 28385 false; legacy-строка, когда 28385 выключен | скрыта | found |
| Иконка отчёта о качестве Meta AI | internal row | C+B | Иконка бага в заголовке side-chat / action bar, открывающая внутреннюю форму бага с флагом Meta AI | AB 23833 (0x5d19) / 0x5ad9 (23257) | выкл | found |
| Переопределение страны сервера (платежи) | internal row | C+B | `PaymentsCountryManager` запрашивает у сервера переопределение страны | AB 2945 | выкл | found |
| Internal dogfooding поиска бизнесов | internal row | C+B | Принудительное включение поверхности бизнесов в глобальном поиске | AB 6743 (0x1a57); опциональный токен string 6744, blocklist 6777 | выкл | found |
| Удаление сотрудников из подсказок | internal row | C+B | Фильтрует контакты, похожие на сотрудников, из ранжирования подсказок | AB 20700 (0x50dc) | выкл | found |
| Dogfood-гейтед instrumentation linking | internal row | C+B | Гейты линий продуктов exported `InstrumentationAuthActivity` (регистрация компаньона smart-glasses, CRSC v3 / QR) | Серверный AB плюс доверенный вызывающий, подписанный Meta, отправляющий extras `device_type` / `pairing_mode` | выкл | found (gates), inferred (purpose) |
| Dogfood-ассеты анимированных эмодзи | test hook | C+B | Альтернативные id анимационных ассетов для сообщений только из эмодзи | AB 12495 (0x30cf); UI и проверки сборки нет | выкл | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | Задача камеры сохраняет снимки в внутреннее назначение | только AB 401; проверки сборки или сотрудника нет | выкл | found |
| Вкладки Feed/Goals «[Debug Only]» Hatch | debug UI | C+B | Debug-вкладки и экраны (`HatchFeedActivity`, `HatchGoalsActivity`) в информации чата агента Muse | `isEnabled()` жёстко false: включить нельзя | выкл | found |

### 3.2 Баг-репортинг и диагностика

| Функция | Kind | APK | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|---|
| Стек баг-репортинга в приложении | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; внутренний вариант (категория «fishfooding», переключатель «feature in development»), rage shake, рабочие потоки загрузки, MEX-мутация отправки | Internal: AB 2090 (0x82a) + 18303 (0x477f); rage shake 4392 / 10127 (+ вариант bottom-sheet 19892); запись в Help AB 18302; блокировка офлайн AB 18501 (по умолчанию `true`) | выкл | found (code), inferred (audience) |
| Кросс-приложение bridge баг-репортов | dev tool | C+B | Exported `WhatsAppBugReportingBridgeActivity` выгружает логи WhatsApp для first-party приложений Meta | Explicit intent плюс проверка доверенного вызывающего Meta | вызывается только вызывающими из allow-list | found |
| Группа Help «Share logs» | diagnostic | C+B | Скрытые строки Help: поделиться недавними логами (10 мин, 2 ч), всеми логами, произвольным диапазоном | Скрытый ViewStub; AB-гейт | выкл | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | Список на устройстве событий типа ghost-view/crash плюс отправка отчёта (префикс «[DogfooderDiagnostics]») | В коде нет лаунчера и нет писателя событий | dormant | found |
| Debug-хранилище Labyrinth | dev tool | C | Debug-тосты и переключатели AB 40520/40521 для стека Labyrinth (синхронизация/бэкап сообщений); путь тестового сообщения-компаньона в `LabyrinthJniBridge` | Файл prefs `labyrinth_debug`, ключ `debug_toasts_enabled`; писателя нет | выкл | found |
| Debug/mock-параметры VoIP | test hook | C (native) | Поля нативных структур с debug/mock-семантикой (verbose-логирование, лог решений FEC, time series) | Доставка из серверных voip_settings inferred; библиотека Business упакована | выкл | found (strings), inferred |
| Call-capture taps VoIP, network conditioner, debug-build prefs | diagnostic | C+B (native C) | В Java есть принимающая сторона дампа медиа (RAW_CAPTURED, OUTGOING_ENCODED, ...); геттеры conditioner это нативные заглушки; заглушки `getDebugVoipRecord*` возвращают false | Управляется native/сервером; Java-триггера нет | выкл | found |
| Layout debug-оверлея звонка, debug-оверлей движка AR, тестовые хуки краша Breakpad, осиротевшие JNI-экспорты | debug UI | C+B | Layouts/natives без Java-вызывающего (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | Нет: аргументы константно выключены, inflater нет | dead | found |
| Id ключей transparency debug | test hook | C+B | Id ключей libtransparency `odml_debug`, `odml_staging`, `fa_job_debug` как строки политики для `nativeVerifyTransparency` | Строка политики; используется prod-политика | prod | found |

### 3.3 Переопределения endpoint, tier и окружения

| Функция | Kind | APK | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|---|
| Выбор уровня TEE | endpoint override | C+B | Enum PROD / STAGING / DEBUG выбирает endpoints Private Processing; DEBUG через UI невыбираем; 16 клиентских политик OHAI (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| Назначение уровня кластера TEE | mechanism | C+B | Действие app-state `teeClusterAssignmentAction` (поле 103) несёт id кластера, ключ, строку уровня; локальное переопределение только STAGING | Синхронизируемое действие | PROD | found |
| Переопределения debug-конфига TEE, internal-настройки incognito | dev tool | C+B | Локальные переопределения клиентского конфига TEE; activity internal-настроек incognito Meta AI | Главный переключатель плюс список/диалог; писателя pref переопределения нет | выкл | found |
| Политики OHAI staging, окружения allow-list чипов Hatch | endpoint override | C (native) | Таблица политик libohai со staging-записями; имена окружений для `HatchChipAllowlistVerifier` в libwhatsappmerged | Выбор уровня / нативный конфиг; библиотеки Business упакованы | PROD / unknown | found (strings) |
| Property TEE fwdproxy, E2E-ключи прокси Tigon | endpoint override | C+B | Прокси-хост для HTTP-клиента Tigon, используемого трафиком OHTTP/TEE | Только внутри E2E-режима (исправлено относительно sweep) | выкл | found |
| Staging-endpoint голосового TEE | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` может нацеливаться на staging-endpoint | Guard-строка, гейт по tier/E2E | выкл | found |
| Файл `debug_chat_host` | endpoint override | C+B | Переопределяет chat host при каждом подключении | Сериализованная String в `<filesDir>` (нужна запись в данные приложения) | отсутствует | found |
| Sandbox-поддомен RN Relay | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` переключает хост GraphQL на sandbox-поддомен | Вызов со стороны JS; вызывающие неизвестны | выкл | found (method), unknown (callers) |
| Sandbox passkey RP Pix, sandbox-заглушка `RequestStream` | endpoint override | C+B | Константы sandbox relying-party в `PixNativePaymentsEnabler`; Java-заглушка выбора sandbox realtime-клиента | Константы / заглушка | выкл | found |
| Dev RP passkey для тестовых номеров | test hook | C+B | Возвращает id dev WebAuthn relying-party, когда идентичность аккаунта совпадает с шаблоном тестового номера (только механизм) | Шаблон идентичности аккаунта | prod RP для обычных аккаунтов | found |
| Таблица переопределений MobileConfig | mechanism | C+B | См. §2.1 | Файл; писателя в приложении нет | выкл | found |

### 3.4 Тестовые хуки и харнесс

| Функция | Kind | APK | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|---|
| Харнесс Meta `EndToEnd` | test hook | C+B | Флаги режима, загрузчик конфига, тестовые переопределения; 13 ссылающихся классов; флаги типа сборки свёрнуты в константы | Property `fb.running_e2e` или маркер, принадлежащий root, + `e2e/config.json` (§2.4) | выкл | found |
| Эффекты E2E-режима | test hook | C+B | Mock in-app purchase (`is_mock_purchase`), пропуск сбора возраста, заголовок `X-FB-E2E-Config`, флаг synthetic PCM. Allow-list `X/TAS`, который мог бы вызвать `proceed()` при SSL-ошибках, никогда не заполняется (ветка выглядит недостижимой); сигнал размера payload Bloks подавляется, а не включается E2E | E2E-режим (§2.4) | выкл | found |
| Jest E2E deep links, флаг Jest Coex reonboard | test hook | C+B / B | Билдеры `wajest://` без схемы и activity; тестовая ветка отказа Business `CoexAutomaticReonboardingManager` | Инертно; AB 22984 (0x59c8) | inert / выкл | found |
| Тестовые хуки MobileConfig E2E, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, чтение prereg test; у AB 4126 есть только запись в таблице по умолчанию и маппинг (читателя нет) | AB 0x7237 (29239) и др.; проверки сборки нет | выкл | found |
| Тестовый компаньон Play Billing | test hook | C+B | Клиент переопределений Billing Lab | Meta-data `enableBillingOverridesTesting` (отсутствует) | выкл, мёртво | found |
| Приложение-маркер `com.meta.testing`, доверие `stella_debug`, Exopackage, Dextricks GK | test hook | C+B (stella C, частично B) | См. §2.5 | Приложение-маркер / dev-подписанная сборка / GK-файлы | выкл | found (code), unknown (device) |
| Переопределения property `debug.wa.*` | test hook | C+B | Принудительная доступность Osmosis и параллельного экспорта чатов (рефлективный читатель `SystemProperties` `X/05i`) | Property shell/root | не задано | found |
| Пакет скрытых debug prefs/extras | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (мёртв), `debug_simulate_new_years_day`, прототип shared-device (+AB 0x8669), согласие codec-avatar, `skip_device_binding`, принудительный pref Muse FAB, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Prefs/extras/файлы с одним чтением каждый, писателя нет | выкл | found |
| Dogfood/mocking и sandbox платежей | test hook | C+B | `pref_dogfooding_enabled` / `pref_mocking_enabled` переопределение поддержки страны (относятся к семейству допустимости платежей `X/15n`), `payments_sandbox` добавляет `payment_dev_cycle=dev` | Prefs, писателя нет | выкл | found |
| Тестовый инструментарий India UPI | dev tool | C (B только id меню) | PSP test tool, окружение bill-pay, props skip-prechecks | Нужен код добавления меню, которого нет; AB props | PSP tool выкл; bill-pay prod; skip-prechecks вкл | found |
| Prop debug-меню Garmin WAG | test hook | C (Java) | `wag_enable_debug_menu` это один boolean набора peripheral-props, возвращаемого приложению часов | Решает таблица нативных правил | выкл | found / inferred |
| Hera `MockRawAudioSource/Sink`, fallback `SocketClientTransport` | test hook | C | Mock-аудио в стеке носимых внутри libsmartglasses-bundle; сервис сокета debug-сервера | Других вызывающих нет / dev-подписанный WhatsApp | выкл, мёртво | found (probe), inferred |
| Mock/load-test поля запроса Aletheia | dark feature | C+B | `AletheiaRequest` несёт `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec`; клиентский код их не заполняет | не найдено | unknown | found (sweep-level) |

### 3.5 Вырезано, мертво или инертно (есть только как строки, обработчики или ресурсы)

| Функция | APK | Состояние | Tier |
|---|---|---|---|
| `DebugToolsActivity`, Wamo-debug-экраны (вкл. `WamoStatusDebugActivity`), WAMO dogfooding-хаб (`wamo_dogfooding_hub_prefs`), реестр prefs debug drawer, `com.whatsapp.debug.*` | C+B | Классов нет во всех 16 dex-файлах каждого APK; места запуска и обработчики меню остались (`RegisterPhone`, `RegisterName`, меню Contacts/Home, клик по пузырю «BCall», делающий незащищённый `startActivity` на отсутствующий класс) | found |
| `ManagedAccountDebug*Activity` («Debug Connections», тест passcode-auth) | C+B | Присутствуют, лаунчера нет; только explicit intent | found |
| Строка настроек «[Internal] Debug» | C+B | ViewStub никогда не инфлейтится | found |
| Осиротевшие debug-ресурсы (layout оверлея звонка, «[Internal] Set location to Colombia», «[DEBUG]»-инструменты стикеров, zoom-контролы) | C+B | Нет inflater/вызывающего | found |
| Пункт меню «Debug IG Native Auth» (AB 26751 для самой native auth) | B | Невидимый пункт; никакой код не делает его видимым | found |
| Пункт меню «Email Debug logs» | B | Нужна опциональная DI-привязка 0x21f; реализации в сборке нет | found + inferred |
| Ссылка `override-abprops`, Jest-ссылки, применяющий вариант bug-bash | C+B | См. §2.3 | found |
| Ремонт `SqliteShell` | C+B | Не dev-функция: обычное восстановление БД при восстановлении из резервной копии | found |

### 3.6 Функции только для Business

| Функция | Kind | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|
| React Native `DevSettingsActivity` («Debug Settings») | dev tool | Стандартная RN `PreferenceActivity`; тестовые props RN webview-debug и RTL | Только explicit intent (`exported=false`, без фильтра) | выкл | found |
| Источник Insights v2 LIVE/MOCK | test hook | `MockMetricsSource`; выбор MOCK в релизе бросает исключение | Dev UI (мёртв) | только live | found |
| Mock-сценарии Organize-your-day, фейковые репозитории Maiba appointment/OAuth | test hook | Параметр `mock_scenario` в `MaibaReviewChatsActivity`, фейковый источник QP, маршруты `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | выкл / no-op | found |
| Задержка отправки BBPro skip | dev tool | Пропускает задержку карусели рассылок «For you» | Скрытые id меню 100+ пишут pref | выкл | found |
| Debug-опрос качества CTWA, переопределение AE precheck, переопределения баннера Maiba education | test hook | Принудительный опрос / недопустимый precheck / периодичность | Debug prefs, писателя нет | выкл | found |
| Демо-режим Maiba «Test your AI» (`MaibaDemoModeActivity`), демо-поток профиля Google | dark feature | Предназначенный для production симулированный разговор с агентом; экран compose «Demo flow - production will use Google OAuth» с «Mock multiple locations» | Гейт на сервере / гейт unknown | unknown / выкл | found |
| Режим UI-отладки Biz alerts | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic), читается в репозитории alerts | Серверный AB | выкл | found (sweep-level) |

### 3.7 Не dev-функции (не относить к debug)

Prefs `ab-props`, путь AB refresh/rollback/read, internal-теги тестеров QPL, production URL-схемы (58 хостов), exported linking-точки входа для Meta-приложений из allow-list (`WFL_IPC`), Instrumentation bridge для first-party клиентов Meta (smart glasses), маршруты RN `Billing BUAT`, пользовательская настройка прокси, network security config, ремонт `SqliteShell`, гейт установщика Play. Вердикт по deep-проходам: production или инфраструктура.

---

## 4. Функции, которые есть, но не включены

Поставляемый код со скомпилированным значением по умолчанию выкл, kill switch или без достижимой точки входа. «Turn-on» = что требует код; получает ли это какой-либо аккаунт, `unknown`.

| Функция | APK | Гейт | Что требует код | По умолчанию | Tier |
|---|---|---|---|---|---|
| AI-стикеры («Imagine») | C+B | AB 0xa3c8 (41928) | Сервер true, приняты условия бота, запрос допустимости eligible; операции `AiStickerImagine*` новые в 2.27.2.2 | выкл | found |
| Caravan «Travel eSIM» | C | `X/Bo6.A00` (опциональный модуль привязан, не несовершеннолетний, AB 0x9ac6 / 39622; экран деталей 0xada7) | Серверная допустимость ELIGIBLE; `whatsapp://caravan` завершается, пока выкл | выкл | found |
| Групповой агент Muse | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | Сервер переключает props; каждому участнику нужен достаточно новый клиент | выкл | found |
| Онбординг / upsell Muse по коду приглашения | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Сервер; много отказов допустимости (under_18, business_app, companion_device, ...) | выкл | found |
| Набор агентов Hatch (Muse) | C+B | 50 activities (`exported=false`); 9 флагов `ai_hatch_*`, привязанных к AB-кодам (напр. 37223, 37854, 38652, 39093); debug-default-true для 36472, 36027 мёртвые данные | Сервер | выкл | found (existence), inferred (purpose) |
| Миграция Channels в Chats | C+B | AB 37159 (0x9127) true и 0x9129 (37161) false; снимок `NewsletterMigrationDestinationsQuery` | Сервер | выкл | found |
| Aura / WhatsApp Plus / Meta One | C+B (промо C) | AB 23270 (0x5ae6) вкл, kill switch 28345 (0x6eb9) выкл; props по benefit | Сервер по аккаунту/промо | выкл | found |
| Incognito-чат Meta AI | C+B | AB 29865 (0x74a9) и менеджер сессий; ссылки `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Сервер | выкл | found |
| Android Auto `CarAppService` (2 сервиса) | C+B | `enabled=false`; `CarServiceEnabler` (проверка gearhead) | Runtime-enabler плюс AB | выкл | found |
| Точки входа Meta AI (плитка, текстовое действие, виджет; 5 компонентов) | C (B пустые заглушки) | Отключённые компоненты, переключаемые reconciler-ами | Runtime reconciler-ы, AB | выкл | found |
| Экспорт Android-в-iOS (`ExportMigrationActivity/Provider`, handshake Move to iOS) | C (B только код) | Отключённые компоненты | Runtime-enabler / AB | выкл | found |
| Deep link code-linking | C+B | Nonce `adl_deep_link_nonce` создаётся только consumer-ом `/altLinkingPrefillRequest` | Consumer-поток | выкл | found |
| Онбординг shared-device (текст «[Internal test]») | C+B | AB 0x8669 (34409) плюс extra `debug_shared_device_prototype` | Сервер плюс extra | выкл | found |
| Embeddings семантического поиска | C+B | AB 0x62cf (25295): задача индексации embeddings имён контактов | Сервер | выкл | found |
| History sync on demand (Android beta) | C+B | AB 0x1027 (4135) бета-вариант или 0xd09 (3337) | Сервер; основное устройство отвечает на запрос linked-устройства и объявляет `history_sync_on_demand` | выкл | found |
| Тестовая ветка CAWC beta | C+B | AB 20087 (0x4e77) и call-option ad link | Ветка эксперимента в потоке call-ссылки рекламы click-to-WhatsApp (именование rollout, не пользовательская бета) | выкл | found |
| Usernames (создание, резервирование, поиск) | C+B | AB 4745, 20189, 15956 | Сервер | выкл | found (sweep-level) |
| Расписание списков | C+B | Дескриптор 47577 (0xb9d9); sync-действие `labelScheduleAction` (105) | Сервер | выкл | found (sweep-level) |
| Business: набор Maiba AI (53 компонента), coexistence, Meta Verified, BBPro | B | AB по функции, в основном по умолчанию false; вход `whatsapp-smb://biz-ai-hub` | Сервер | выкл/unknown | found |

**Kill switches со скомпилированным значением `true`** (функция остаётся включённой, пока сервер их не переключит): 50 props с KILL/KILLSWITCH в legacy-имени (напр. 1934, 2337, 4015, 11985, 24866; полярность в каждом месте чтения не проверена), 0x72bc (kill switch обхода AFI), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 проверка сертификата DCC (читателя нет), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Consumer и Business

Тот же код, другие обфусцированные id. Таблицы AB по умолчанию идентичны по значениям, кроме кода 45720. Общее: харнесс `EndToEnd`, механика AB, хранилище уровня TEE, bug-bash, баг-репортинг, debug-activities Backup/ManagedAccount, вырезанный debug-модуль. Манифест: 1,122 компонента consumer / 1,304 Business; 306 только Business, 124 только consumer. GraphQL: только Business 234 операции, только consumer 28. Чтения AB: только Business 546 кодов, только consumer 298, общих 4,250.

| Только в Business | Только в consumer |
|---|---|
| Стек React Native: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, RN-хуки webview-debug/RTL | Debug-хранилище Labyrinth и тестовое сообщение-компаньон |
| Insights LIVE/MOCK, mock-сценарии Organize-day, фейковые репозитории Maiba | Caravan Travel eSIM |
| Maiba «Test your AI», переопределения баннера education, BBPro skip-delay, debug-опрос CTWA, переопределение AE precheck | Повышение логов носимых Hera/ARCI (AB 9245), `MockRawAudioSource/Sink`, таблица правил Garmin WAG в Java, fallback debug-сервера `SocketClientTransport` |
| «Debug IG Native Auth», «Email Debug logs», демо-поток профиля Google, флаг Jest coex reonboard, UI-отладка biz-alerts | Pref тестового инструмента India UPI `psp_test_tool_enabled` (B: только id меню и обработчик) |
| Сообщение регистрации «beta is full» (серверный код 0x11, limited release, обработчик регистрации `X/FOv`) | Debug skip `PmaGraduationNuxActivity`, activity/provider экспорта в iOS, компоненты provider Orbit/pixel |
| `platform=smba` в карте экспериментов; `largeHeap` true | Reconciler-ы плитки/текстового действия Meta AI реально работают (Business: пустые заглушки) |

Различия в механике беты:

| Пункт | Consumer | Business |
|---|---|---|
| Opt-in раннего доступа (Oxygen) | Работает, если AB 22039 true и есть id устройства AppManager | Тот же экран; корутины opt-in/out/availability безусловно логируют «no AppManager device ID, device cannot enroll»; литерала `wa_public_beta` нет в smali Business |
| «Leave Testing Program» в диалоге истечения | Показывается всегда (`X/IWu` делает видимым) | Скрыта (`X/FKY` ставит GONE) |
| Константа срока | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Dogfood-ссылка | Короткая ссылка `df_android` | Короткая ссылка `df_smb` |
| Нативная сторона | Дампы Ghidra для 89 библиотек | Упаковано в superpack, `unknown` |

---

## 6. Механика бета-программы и истечения срока

### 6.1 Что определяет эту сборку как бету

| Маркер | Значение | Tier |
|---|---|---|
| Экран About | «Version 2.27.2.2 (Beta)» (литерал времени компиляции) | found |
| User-info-карта экспериментов | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Телеметрия | `app_is_beta_release` | found |
| Сопоставление min-version bug-bash | Жёстко задаёт платформу `android`, тип сборки `beta`, литерал версии `2.27.2.2` | found |
| Путь reject deep-link | Отправляет `release_channel "BETA"` | found |
| Серверные universes | Имена вида `*_android_beta_universe` в таблице `X/ZBp` примерно на 390 записей; как сервер сопоставляет `release_channel=beta` с назначениями | found / unknown |
| Email поддержки | Тема «Question about WhatsApp (Beta) for Android» (Business «...Business (Beta)...»); дополнительная копия только когда AB 0x680 true | found (sweep-level) |

### 6.2 Opt-in и программы

| Функция | Kind | APK | Что делает | Как активируется | По умолчанию | Tier |
|---|---|---|---|---|---|---|
| Ранний доступ (Oxygen opt-in) | beta program | C работает, B заглушка | Настройки «Early access to features» (`SettingsEarlyAccessActivity`), переключатель «Join the beta program»: GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; opt-out через `OxygenChannelOptOutMutation`; при успехе сохраняется `early_access_enabled` | Строка инфлейтится только по AB 0x5617 (22039); запись в поиске настроек имеет дополнительный гейт видимости; id устройства из Meta AppManager (pref `preloads_app_manager_id` или content-resolver `attribution_json`), нет id = регистрация прерывается | скрыт | found (structure), inferred (effect) |
| Строка «Join Beta» / «Become a dogfooder» | beta program | C+B | `WDSListItem` (иконка `wa_ic_science`, подтекст задан в коде), открывающий внешнюю короткую ссылку Meta; в приложении ничего не регистрирует | AB 0x5926 (22822) true И 0x5617 false; проверки сотрудника нет | скрыта | found |
| Сессия bug-bash | beta program | C+B | Internal QA: присоединяет к сессии для одной функции, помечает баг-репорты (`key_bug_bash_feature_id`), показывает переключатель «feature in development» | См. §6.3 | выкл | found |
| Companion/web beta | beta program | C+B | Основное устройство объявляет строки возможностей (`is_primary_beta_build`, `external_web_beta_opt_in`, `history_sync_on_demand` при AB 4135/3337 true); действие app-state `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, поле 40 `SyncActionValue`) от linked web-beta клиента | Мутация приходит с linked-устройства; с телефона её ничто не шлёт; AB 3530 на стороне телефона не имеет литерального читателя | unknown | found |
| Кнопка «Leave Testing Program» | beta program | C (B скрыта) | Открывает `https://play.google.com/apps/testing/<package>` из диалога истечения; есть и в 2.25.20.83, так что общий код, а не доказательство бета-трека Play | Показывается в каждом consumer-диалоге истечения; не переключатель | выкл до истечения | found |

### 6.3 Путь кода bug-bash

```
 link (one-segment bugbash URL, feature_id + feature_name)
   │   whatsapp://bugbash form: classifier returns no route → dropped
   ▼
 DeepLinkActivity classifier (X/Hsh C, X/Eic B): needs account on device AND AB 1777
   ▼
 route 0xEA → parse feature_id, feature_name, category, variants[], min_versions[]
   ▼
 min-version check (android + beta + "2.27.2.2") → VALID / UPDATE_REQUIRED / BUILD_CHECK_WARNING
   ▼
 session persisted: prefs file bugbash_session {session, active, selected_variant_index, variant_applied=false}
   ▼
 variant applier: injected Optional absent in shipped build → NPE stub "applySelectedVariant"
   ▼
 result: reports tagged, NO AB-prop write
```

Варианты AB props разбираются и сохраняются, но никогда не читаются (`BugBashVariant.abProps` упоминается только парсером ссылки и сериализатором). Ссылку может запустить кто угодно (exported alias, проверки источника нет), но для не-internal аккаунтов классификатор не даёт маршрута; эффект для internal-аккаунтов ограничен тегированием (inferred).

### 6.4 Истечение срока сборки (обычный механизм «Roadblocks», не только для беты)

| Шаг | Деталь | Tier |
|---|---|---|
| Приоритет эффективного срока | pref `software_forced_expiration` (> 0), иначе `client_expiration_time` (> 0), иначе скомпилированная константа (`X/0A7.A00`, Business `X/09v`) | found |
| Скомпилированные константы | Время сборки 2026-12-16 06:05:08 UTC; срок 2027-02-01 06:05:08 UTC (Business 06:06:54 оба); ровно 47 дней | found |
| Осталось времени | 33 дня на 2026-12-30; 32 дня на дату отчёта (арифметика) | found |
| Диалог неверных часов | Сохранён `clockWrongDate`, или часы раньше времени сборки, или более 365 дней после срока | found |
| Порядок диалогов на Home | Неверные часы, затем истёк (`SoftwareExpiredDialogFragment`: «became out of date», «Download» открывает Play), затем скоро истечёт (последние 3 дня, пороги {1,2,3}, не более одного предупреждения за 24 ч через `software_expiration_last_warned`, строится в `X/JNI`) | found |
| Другие вызывающие проверку срока | Экраны регистрации, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; поведение каждого не прослежено | found (list), unknown (behaviour) |
| Принудительное истечение сервером | Login `failure` с причиной 405 и атрибутом `t` (секунды) пишет `software_forced_expiration` (можно задать любую дату); дочерний элемент `ib` `client_expiration` с `t` пишет `client_expiration_time` (может только сократить, минимум через 3 дня, отзываемо); застрявшая миграция БД ставит сейчас + 14 дней. Оба pref удаляются после обновления приложения (`Roadblocks/onAppUpdated`) | found |
| Сравнение с 2.25.20.83 | `app_build=release`, срок база + (90 + k) дней с jitter от номера телефона; в 2.27.2.2 одна константа через 47 дней после сборки. Короткий фиксированный срок согласуется с бета-каналом | found (facts), inferred (reading) |
| Телеметрия | Событие WAM `client_expiry_*` строится в диалоге истечения, гейт AB 0xce3 | found |

---

## 7. Подводные камни и ключевые различия

| Симптом / путаница | Причина | Решение |
|---|---|---|
| «debug view» в имени флага означает UI | Имена это legacy-имена каталога; напр. AB 9245 повышает многословность логов носимых, view нет | Читать код читателя, а не имя |
| Имя AB prop из каталога принимают за факт 2.27.2.2 | Имена из 2.26.35.8, сопоставлены по коду; у 56.3% кодов имени нет | Код цитировать как found, имя как inferred |
| «Debug default» в дескрипторе отличается от prod, значит debug-сборка включает | Debug-слот в релизе никогда не читается | Считать 1,108 отличающихся дескрипторов мёртвыми данными |
| Prefs `ab-props` принимают за локальный файл переопределений | Это кеш серверных значений, записанных refresh-ом | Не dev-переопределение |
| `mc_early_access` / `early_access_snapshot` принимают за бета-opt-in | Совпадение имён: это снимок MobileConfig | Состояние opt-in это `early_access_enabled` |
| Считают, что `whatsapp://bugbash` запускает сессию | Классификатор отбрасывает эту форму; маршрута 0xEA достигает только веб-форма с одним сегментом пути, и только для аккаунтов с AB 1777 | См. §6.3 |
| Считают, что ссылка `override-abprops` применяет AB-значения | Маршрут 0x9a диспетчеризуется на no-op `finish()`; тег `abprop_override_not_allowed` это классификация, а не логирование | Инертно |
| Наличие строки обработчика подразумевает достижимый debug-хаб | Обработчики (`menuitem_debug_new`, хаб WAMO) указывают на классы, отсутствующие во всех dex | Отсутствует = здесь не включается |
| Pref с читателем это переключатель, доступный пользователям | Писателя в приложении нет; нужен доступ к приватному хранилищу приложения | Инертный хук |
| `pref_skip_cert_verification` это обход сертификатов | Читается и отбрасывается; нативный флаг прослежен, в этой сборке не активный обход | Не переключатель |
| Network security config читают как доказательство перехвата | Только статический конфиг (user CA anchors с `overridePins`, cleartext в base-config); присутствует с 2.25.20.83 | Трафик не наблюдался; сокет Noise не охвачен (inferred) |
| Property TEE fwdproxy работает сам по себе | Учитывается только внутри E2E-режима | Сначала нужен E2E-режим |
| E2E-режим «включает» предупреждения payload / SSL proceed | Сигнал размера payload Bloks подавляется E2E; allow-list `X/TAS` никогда не заполняется | Исправлено в deep-проходе |
| «Leave Testing Program» доказывает бета-трек Play | Тот же код в 2.25.20.83; Business скрывает кнопку | Общий код |
| «Maiba Test your AI», маршруты Billing BUAT, Instrumentation bridge как dev-инструменты | Production или interop-поверхности first-party Meta | Не dev-функции (§3.7) |
| Нативные утверждения про Business | Business `libs.so` не распакован | `unknown` |

### 7.1 Ключевые различия

- Скомпилированное значение vs живое: каждое «выкл» здесь это скомпилированное значение по умолчанию; серверное значение по аккаунту `unknown`.
- Присутствует vs достижимо vs включено: наличие в манифесте/классе, путь писателя и AB-гейт это три отдельные проверки; большинство строк проваливает вторую.
- Флаги employee/internal tester vs пользовательские opt-in: AB 1777/2945/1570/12978/13886/549 открывают internal-ветки; AB 22039/22822 управляют двумя пользовательскими строками.
- Бета-вариант vs членство в бета-канале: константы заставляют сборку объявлять себя бетой; Oxygen opt-in это отдельная, скрытая программа только для consumer.
- Истечение срока сборки это production-механизм; бета-подобен лишь 47-дневный срок жизни.

---

## 8. Сквозные потоки

### 8.1 Как достигается гейтед debug- или internal-поверхность

```
 [Server]  AB assignment (employee / tester / cohort)
    │
    ▼
 IQ get xmlns="abt" + hash (ab_props:sys:refresh)
    │
    ▼
 [ab-props prefs]  key = decimal code  (crash counter 5 / 10: rollback)
    │
    ▼
 [Resolver X/07T.A1J(code)]  stored value, else compiled default (false)
    │
    ├── false ──────────────────────────────► surface never appears
    ▼ true
 second condition?  other AB (e.g. 0xb4a, 0x5617 false)  |  per-object flag  |  pref  |  not-under-Sapienz
    │
    ├── fails ──────────────────────────────► surface hidden
    ▼ passes
 entry point exists in this build?
    │
    ├── menu producer / class / DI binding absent ──► dead end (stripped hub, handler-only items)
    ├── no inflater, no launcher ──────────────────► dead (orphan layouts, ManagedAccountDebug*)
    ▼ yes
 [User gesture]  shake  |  long-press voice note / list row  |  overflow menu item  |  Settings row
    │
    ▼
 [Debug / internal surface]  Backup Info, PTT debug actions, rage-shake bug form, Media Quality ...
    │
    ▼
 optional local write  (tier pref, aura_flags_prefs)  ──►  next read of the pref changes behaviour
```

### 8.2 Путь тестовой инфраструктуры (недоступен пользователю)

```
 [Device shell / root]  property fb.running_e2e=true   or   root-owned allow_config_load + e2e/config.json
    │
    ▼
 [EndToEnd.<clinit>]  load config → set Java properties → isRunningEndToEndTest()
    │
    ▼
 consumers of the flag:  mock IAP | age-collection skip | X-FB-E2E-Config header |
                         Tigon proxy keys | TEE fwdproxy | synthetic PCM flag
```

### 8.3 Жизненный цикл истечения срока

```
 [Build time 2026-12-16]  ──47 days──►  [Compiled expiry 2027-02-01]
    │                                          │
    │  server may override:                    ▼
    │  reason 405 (any date)            last 3 days: about-to-expire dialog (≤1 per 24 h)
    │  client_expiration (shorten only)        │
    ▼                                          ▼
 Home: clock-wrong? → expired? → about-to-expire?     expired: blocking dialog, "Download" → Play
```

---

## 9. Ограничения и unknowns

### 9.1 Что не может закрыть ни один статический проход здесь

- Какие аккаунты получают любой из перечисленных AB props и когда. Каждое «выкл» это скомпилированное значение по умолчанию.
- Восстанавливает ли internal- или подписанная Meta сборка вырезанный модуль `com.whatsapp.debug.*`, события `DogfooderDiagnosticsActivity` или обработчик маршрута 0x9a.
- Грамматика `mc_overrides.json` / нативного файла переопределений MobileConfig и кто пишет его на provisioned-Meta устройстве.
- Нативный эффект `e2e_inject_synthetic_pcm`; значения по умолчанию debug/mock-параметров VoIP (у `libwhatsapp.so` / `libwhatsappmerged.so` нет дампа Ghidra); всё нативное в Business.
- Какие устройства несут id AppManager, нужный для Oxygen opt-in, и перечисляет ли Play тестовый трек для этих пакетов.
- Имена большинства AB-кодов выше примерно 27,000 (нет записи в legacy-каталоге); 13,141 код только со значением по умолчанию могут читаться динамически или через JNI.
- Поведение сервера для `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` и подобных тестовых маркеров.
- Поставляют ли сборки release-канала другой network security config (store-сборка 2.27.x не сравнивалась); задумано ли доверие к user CA.
- Порядок fallback внутри `X/07T.A08`; идентификаторы Oxygen в Business (в открытом виде нет).
- Связь строки причины Business `limited_release` с кодом регистрации 0x11 (не прослежена).

### 9.2 Ограничения метода

- Только статика (smali/res/manifest apktool плюс нативные строки и дампы Ghidra для consumer). Нет runtime, нет сервера, трафик не наблюдался.
- 349 ключей функций: 240 глубоко проверены в 40 группах с skeptic-проходом; 109 остались на уровне sweep (одно чтение, без перекрёстной проверки). Отброшенный набор восстановлен повтором слияния, поэтому несколько пограничных ключей могут быть рассортированы неверно.
- 234 сводные строки в research archive сворачиваются в перечисленные выше отдельные функции; дубликаты, замеченные разными deep-группами, объединены.

### 9.3 Только уровень sweep (не проверено skeptic-ом)

| Пункт | Что нашёл sweep | Tier |
|---|---|---|
| Уровень лога жёстко 4 | `Application.attachBaseContext` безусловно ставит `Log.level=4`, пишет заголовок `logfile version=2.27.2.2 level=4`; runtime-переключателя нет | found (single reader) |
| Загрузчик debug-info логов | `X/18P` (Business `X/180`) строит `debuginfo.json` плюс `logs.tar.gz`, загружает на endpoint `wa_clb_data` с `is_internal`; дополнения зависят от AB 1777, 2090, 2945, 10127, 12978, 13007 | found (single reader) |
| Триггер логов по server-push | Тег станзы id 0xeb с дочерним `log` (`bug_id`, `is_bug_reporter`) заставляет клиент построить диагностическую строку; без действия пользователя | found (single reader) |
| Internal-загрузка QPL | `QPLUploadWorker` отправляет на `wa_qpl_data` с `is_employee` / `is_tester` | found (single reader) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (установка гейтится AB 36088), обработчик heap-dump при OOM (условия в коде), Breakpad через libessential; захват `os-exitinfo` AB 7771 | found (single reader) |
| Трейсинг Profilo / Loom | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; chat-open loom AB 5233 | found (single reader) |
| Debug-данные Syncd | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (single reader) |
| Прочие диагностические AB props | 7287 видимый плейсхолдер потерянного сообщения (только internal), 25217 debug-тост Pathfinder, 4725 debug-информация опроса ACE, 17974 out-of-order логирования беседы, 4435 / 7999 флаги регистрации состояния ADB, 25812 оптимизированный log-to-file, 9591 логи WorkManager, 22590 `USE_TEST_AGE_SIGNAL` (фейковый менеджер Play Age Signals), 24042 тестовый запрос TEE через случайные интервалы | found (single reader) |
| Детекторы fingerprint | Маркеры эмулятора/custom-ROM/su и детекция androidx Espresso/Robolectric/monkey собираются для отчётов; проверки выполняются автоматически, не переключатели | found (single reader) |
| Natives Falco и canary | Natives debug-конфига `FFSingletonJNILogger` (директива сервера; вызывающий со стороны WhatsApp не прослежен); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (single reader) |
| Ресиверы androidx | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exported, защищены `android.permission.DUMP` | found (single reader) |
| Прочие dark-функции | UPI bill checkout (India), вкладка me (AB 4023), бейдж email аккаунта, звонки smart-glasses, Orbit companion-link SSO (AB 0x9491 / 38033), activation sandbox anti-spam (AB 27506), business holdouts (AB 36764), миграция group-ack MEX (AB 45522) | found (single reader) |
