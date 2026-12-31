<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp Business App — Full RE Report
**Версия:** 2.27.2.2 (потребительский и Business, одна и та же сборка; более ранние точки помечены в тексте 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **Дата:** 2026-12-31
**Область:** структурное различие между APK WhatsApp Business (`com.whatsapp.w4b`) и потребительским WhatsApp (`com.whatsapp`) по пяти парам сборок (от 2.26.37.6 до 2.27.2.2) — корневые пакеты, эксклюзивные для Business, стек React Native, различие нативных библиотек, асимметрия каталога doc_id GraphQL/MEX/`www`/`facebook-schema`, различие разрешений/манифеста/ассетов, паритет на уровне протокола передачи (пространства имён, контейнер `Message`), поверхности разработчика/отладки/mock, эксклюзивные для Business или для потребительского приложения, серверно-управляемые функции Business, отключённые по умолчанию; разграничение с WhatsApp Business API/Cloud API и с Managed Account

---

## 1. Обзор

WhatsApp Business — это отдельное приложение (`com.whatsapp.w4b`), а не переключение режима внутри потребительского WhatsApp. Оно делит ядро протокола Signal, транспорт Noise и большую часть UI чата с потребительским WhatsApp, но поставляется с собственным набором пакетов для функций, доступных только бизнесу, и включает зависимость — полноценный runtime React Native — которую потребительское приложение не несёт вообще.

Этот отчёт охватывает только **само приложение**, сравниваемое как APK с потребительским WhatsApp. Это отдельная ось от двух других "бизнес"-смежных концепций, уже документированных в этом репозитории:

| Концепция | Что это | Отчёт |
|---|---|---|
| **Приложение WhatsApp Business** (этот отчёт) | Отдельный клиентский APK (`com.whatsapp.w4b`), который бизнес устанавливает на телефон, со своим UI для каталога, меток, сообщений об отсутствии, рекламы | здесь |
| **WhatsApp Business API / Cloud API** | Серверная инфраструктура, которая хостит/передаёт сообщения бизнес-номера, используется вместо или вместе с приложением Business; сигнализируется в любом клиенте только через поля сертификата verified-name (`host_storage`, `actual_actors`, префикс эмитента `smb:`/`ent:`) и баннеры совместного существования `business_state_id` | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | Собственный потребительский аккаунт несовершеннолетнего, под супервизией родителя/опекуна (`ManagedAccount*`/PAA/PMA/PMTA); не связано ни с одной из бизнес-концепций, для бизнес-случая не существует метки "managed" | `WA_MANAGED_ACCOUNT.md` §1-8 |

Один бизнес может комбинировать все три: запустить приложение Business на устройстве, делегировать часть своего трафика провайдеру Cloud API (совместное существование), при этом аккаунт собеседника в чате остаётся обычным потребительским аккаунтом. См. §9 о том, как они взаимодействуют.

Источник доказательств: статическое сравнение пакетов/ассетов/манифеста между `WA-Business_2.26.45.7.apk` и `WhatsApp_2.26.45.10.apk` (текущая пара бета-версий на момент сравнения, не сравнение версии с версией). Полный декомпил jadx не выполнялся ни для одной из сторон (жёсткое правило безопасности); все находки ниже — на уровне дерева smali apktool, JSON ассетов и реконструированного манифеста. Уровни соответствуют контракту доказательств research archive `found`/`inferred`/`unknown`.

**Обновление 2.27.2.2 (2026-12-31):** оба приложения заново сравнены на `2.27.2.2` (versionCode `270200200` у обоих, `com.whatsapp` vs `com.whatsapp.w4b`), только статически (деревья apktool smali/assets/manifest, экстракция proto research archive); ничего не `tested`. Цифры ниже сохраняют значение 2.26.45.x там, где не перемерялись, и несут встроенную пометку `(2.27.2.2: ...)` там, где перемерены. Только различие нативных библиотек (§4) не удалось повторить для сборки Business, и оно остаётся на значении 2.26.45.x. Разделы 1.1, 2.4, 4.1, 5.4, 6.1-6.4 и 10-12 добавляют охватывающую несколько версий серию research archive для сравнения Business с потребительским приложением (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) и проход по функциям разработчика/бета/отладки 2.27.2.2; выборочно проверено по деревьям apktool 2.27.2.2 (`debuggable="false"` в обоих манифестах, `DevSettingsActivity` объявлен в манифесте Business, `MOCK Insights data requires a Debug build` и `sandbox_subdomain` в smali Business, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` только в каталоге `facebook-schema` Business).

### 1.1 Сравнение по нескольким версиям — found

Пять пар сборок статически сравнены research archive (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Только 2.26.37.6 и 2.27.2.2 — пары одной и той же сборки (одинаковый `versionCode`); в остальных два варианта — разные сборки, так что часть различий — рассогласование сборок, а не расхождение вариантов.

| Параметр (потребительский / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Тип пары | одна сборка, `263700603` | смешанная, `263801000` / `263900300` | смешанная | смешанная, `264900606` / `264900503` | одна сборка, `270200200` |
| targetSdk | 36 | 36 | не записан | 37 | 37 |
| Классы smali | 101 386 / 110 305 (+8,8 %) | 103 081 / 112 850 (+9,5 %) | не считались (директорий-путей пакетов 3710 / 4281) | 140 476 / 133 520 (Business меньше: рассогласование сборок) | 139 079 / 146 984 (+5,7 %) |
| Операции `mex` | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| Операции `wamo` | 23 / 23 | 22 / 22 (1 общий `doc_id` с рассогласованием) | 22 / 22 | 22 / 22 | 22 / 22 |
| Записи `_client-persist` | 52 / 52 | не перечислены | не перечислены | 57 / 57 | 57 / 57 |
| Операции `www` | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` только в Business / только в потребительском | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| Операции `facebook-schema` | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` только в Business / только в потребительском | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (выведено) | 230 / 6 |
| `com/whatsapp/*` только в Business / только в потребительском (подсчёт различается по проходам) | 44 / 10 | 43 / 9 | 45 корней / не перечислены | 48 / 13 | 53 / 14 |
| Поля контейнера `Message` | 110 в обоих | не проверялось | `unknown` (этап proto не прошёл) | 119 в обоих | 119 в обоих |
| Литералы `xmlns` | 30 / 31 | 30 / 31 | не проверялось | 29 / 30 | 29 / 30 |
| `<service>` только в Business | нет | нет | не проверялось | `SmbLinkingService` | `SmbLinkingService` |

Вывод: `mex`/`wamo`/`_client-persist` остаются идентичными в каждой паре; специфичная для Business поверхность находится в `facebook-schema` (операций только в Business от 188 до 230 по серии) и в пакетах кода; уровень протокола передачи (§10) не расходится. Различия `doc_id` общих операций появляются только в смешанных парах: 3 операции на 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, рассогласование сборок) и 0 на 2.27.2.2.

---

## 2. Различие на уровне пакетов — found

Сравнение каждой директории под `smali*/` в каждом дереве apktool: у Business 4281 уникальная директория-путь пакета (15 деревьев `smali_classesN`), у потребительского — 3710 (14 деревьев). 853 пути существуют только в Business, 282 — только в потребительском. 45 корневых пакетов верхнего уровня `com/whatsapp/*` эксклюзивны для Business (сама корневая директория отсутствует в потребительском, не только подпуть). (2.27.2.2: Business 4869 директорий / 16 деревьев `smali_classesN`, потребительский 4178 / 15; 1022 пути только в Business, 331 только в потребительском; 53 корня верхнего уровня `com/whatsapp/*`, эксклюзивных для Business, и 14 — эксклюзивных для потребительского; считались уникальные директории по всем деревьям `smali*`. `maiba` выпал из эксклюзивного набора, см. §2.2.)

### 2.1 Корневые пакеты, эксклюзивные для Business, по кластерам функций

| Кластер | Корневые пакеты | Примечания |
|---|---|---|
| Сообщения об отсутствии / приветствие / быстрый ответ | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | основные функции автоответа SMB |
| Метки / агенты / назначение чата | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, плюс `lists/smb/labels` (подпуть; корень `lists` общий) | места агентов и редактирование меток |
| Настройка профиля / верификация | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Каталог/заказы (сторона управления) | `ordermanagement` | сам просмотр/редактирование каталога (`catalog`, `businessproduct`, `businesscollection`) — **общий** — см. §2.2 |
| Реклама / интеграция Meta Ads | `ads4ads`, `adscreation`, `adcreationinterfaces` | см. §3 про связь с React Native |
| Биллинг / подписки (уровни API) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| Совместное существование приложения и API | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | мосты к стороне Cloud API, §9 |
| Бизнес-агент Meta AI | `bizai`, `genai`, `maiba` | `maiba` в 2.27.2.2 больше не эксклюзивный корень: потребительское приложение несёт его с одним классом (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) против 384 классов в Business (§2.2) |
| Бизнес-инструментарий / соответствие | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| Корни, эксклюзивные для Business в 2.27.2.2, отсутствующие в таблице выше (2.27.2.2) | `appointments` (46 классов; соответствует операциям `*SmbBooking*`/`*AppointmentService*` в §5.3), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (по 1 классу) | `found`; новы ли они в 2.27.2.2 или были пропущены в таблице 2.26.45.7 — `unknown` (то дерево не сохранено) |

### 2.2 Общие корни с подпакетами, эксклюзивными для Business

Некоторые корни существуют в обоих приложениях, потому что потребитель может просматривать/потреблять данные бизнес-стороны, но подпакеты редактирования/управления — только в Business:

- `com/whatsapp/businessprofile/` — общий корень; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` — только в Business. Потребительская версия сохраняет только подпакеты просмотра профиля на стороне чтения.
- `com/whatsapp/lists/` — общий корень (модель данных/UI меток, `labelitem` в обоих); подпакет **редактирования** меток `lists/smb/labels` — только в Business.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — общие корни, подтверждённо присутствующие в дереве smali потребительского приложения как UI **просмотра** каталога/продукта, отображаемый при просмотре бизнес-чата.
- `com/whatsapp/maiba/` (2.27.2.2) — общий корень, но потребительское приложение содержит один класс (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); остальные 383 класса Business (разговор/композер, демо-режим, `common/ui`, ...) — только в Business. `found`; причина заглушки в потребительском приложении `unknown`.
- Перепроверено в 2.27.2.2: `businessprofile` и `lists` по-прежнему делятся так же (только в Business `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`, `lists/smb/...`; дополнительные поддиректории только в Business `businessprofile/ui` и `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Итоговая форма: просмотр каталога/продукта, просмотр бизнес-профиля и отображение меток — общие; редактирование каталога/профиля, сообщения об отсутствии/приветствия/быстрого ответа, редактирование меток, авторизация агента/мультиустройства, создание рекламы и совместное существование с Cloud API — эксклюзивны для Business.

### 2.3 Пакеты, эксклюзивные для потребительского приложения — found, без кластеризации

282 пути существуют только в потребительском приложении. Выборочная проверка не выявила тематического кластера, сопоставимого по размеру с набором, эксклюзивным для Business; основная масса — вложенные дочерние элементы меньшего числа корней, эксклюзивных для потребителя. Глубоко не исследовано — перечислено как открытый пробел в §8.

(2.27.2.2: 331 путь только в потребительском, 14 корней верхнего уровня, эксклюзивных для потребительского: `bloksconsumer`, `caravan` (eSIM/тарифы, 46 классов, соответствует 11 операциям `Caravan*` в §5.2), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, соответствует операциям `WaLabyrinth*`), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). `found` на уровне имён пакетов; функция каждого корня `inferred` по именам и именам операций.)

### 2.4 Движение набора пакетов по версиям — found

Счётчики взяты из списков директорий отдельных проходов с разной нормализацией (эта таблица: имена подпакетов `com/whatsapp/*`; §2.1 выше: корни верхнего уровня), поэтому сравнивайте движения, а не абсолютные значения.

| Пара | Только в Business | Только в потребительском | Движение |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | базовая линия; только-Business включает `bizalerts`, `invitelink`, `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` есть в обоих (потребительское приобрело его); `orbitsso` отсутствует в обоих деревьях (причина `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | новые только в Business относительно 2.26.37.6: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` больше не только в Business; `orbitsso` снова в потребительском; `car` общий; `invitelink` и `teetransparency` исчезли; итого 298 потребительских / 333 Business директорий `com/whatsapp/*` |
| 2.27.2.2 | 53 | 14 | дополнительно только в Business относительно списка 2.26.37.6: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (плюс дополнения 49.5); `maiba`, `car`, `bizalerts` в обоих деревьях; `invitelink`, `teetransparency`, `aichathistory` не имеют директории ни в одном; `smbmultideviceagents` только в Business; итого 306 потребительских / 345 Business различных имён директорий |

Из корней, впервые замеченных после 2.26.37.6, `bizmedia` и `integrityenforcementsinfra` уже есть в списке корней 2.26.45.7 (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` отсутствуют в этом списке, но присутствуют на 2.26.49.5 (список 45.7 мог быть неполным: `unknown`). Нова ли каждая добавка 2.27.2.2 относительно 2.26.49.5, не проверялось: `unknown`.

---

## 3. Стек React Native — found, эксклюзивно для Business

Неожиданная находка: Business поставляется с полным стеком React Native, отсутствующим в потребительском приложении на уровне пакетов, а не просто как дополнительный модуль функции.

| Пакет | Business | Потребительский |
|---|---|---|
| `com/facebook/react/*` (bridge, fabric, animated, devsupport, turbomodule, …) | 88 директорий (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (модули-мосты RN, i18n, safe-area) | присутствует (2.27.2.2: 9 + 9 директорий) | отсутствует |
| `com/facebook/hermes/*` | 3 директории (2.27.2.2: 4, включая `reactexecutor`, `instrumentation`) | 1 директория (2.27.2.2: 2, `hermes` + `hermes/unicode`, один класс `AndroidUnicodeUtils`) — только разрозненная ссылка, нет `com/facebook/react` в пару к ней, т.е. не рабочий runtime RN |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | присутствует | отсутствует |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | только `graphql/cxp_and_master_account`, `tigonhttp/noise`; `com/crossapp/graphql/facebook` нет ни в одном дереве 2.27.2.2, так что строка выше в написанном виде больше не верна; `androidsvg` по-прежнему только в Business |

Подтверждено на уровне нативных библиотек (§4): `libreactnative.so` (runtime RN), `libappmodules.so` (нативный загрузчик JS-бандла RN) и `libimagepipeline.so` (Fresco, конвейер изображений RN) — файлы `.so`, эксклюзивные для Business.

**Inferred**, не подтверждено: некоторая поверхность, доступная только в Business — наиболее вероятно создание рекламы (`adscreation/lwi/react/*` имеет подпакет `react` прямо внутри `lwi`), Meta-биллинг или онбординг совместного существования — реализована как встроенные экраны React Native, а не нативный UI Android. Какая конкретная функция(и) использует стек RN не подтверждено одними только именами пакетов; требовался бы точечный декомпил классов `adscreation/lwi/react/activity`. Это самая очевидная оставшаяся "удивительная зависимость": бизнес-приложение для обмена сообщениями встраивает кросс-платформенный JS UI runtime, судя по всему, только для одного или нескольких экранов (создание рекламы — наиболее вероятное совпадение по названию).

### 3.1 Таблица маршрутов RN и бандл — found (2.27.2.2)

- Business поставляет бандл байткода Hermes `assets/WhatsAppSMBAndroidBundle.js.hbc` (2 178 485 байт), загружаемый из `assets://` через `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`, плюс `assets/rctnavigation.json` с **19** маршрутами RN.
- Все 19 маршрутов — биллинговые: 17 под `/business_payments/*` (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) плюс `/billing_hub_buat` и `/billing_wizard_buat`.
- Хост-активити в манифесте: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (все под `adscreation/lwi/react/activity`), с `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` в `.../react/fragment`.
- Следствие: маршрутизируемая поверхность RN — это **платёжный поток рекламы/Meta-биллинга** (размещённый внутри пакета создания рекламы), а не экраны создания рекламы как таковые. Это сужает догадку выше «создание рекламы / Meta-биллинг / совместное существование» до биллинга; содержит ли бандл в 2,1 МБ другие немаршрутизируемые экраны, остаётся `unknown` (байткод Hermes не дизассемблировался).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 и `deep/g29.md`.

---

## 4. Различие нативных библиотек — found

Сравнение `superpack_index.csv` (собственный манифест библиотек контейнера SUPERPACK_OB) между выводами реконструкции двух приложений:

| | Количество |
|---|---|
| Проиндексировано библиотек в потребительском | 84 |
| Проиндексировано библиотек в Business | 89 |

**Эксклюзивно для Business (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (название предполагает библиотеку мостовых компонентов RN авторства WhatsApp, не стоковый RN), `libzstddecoder.so` (вероятно декомпрессия бандла/ассетов RN).

**Эксклюзивно для потребительского приложения:** ни одной — каждое имя библиотеки потребительского приложения также присутствует в индексе Business.

(2.27.2.2: не повторялось. Потребительская сборка теперь имеет 89 извлечённых библиотек (research archive, все выгружены Ghidra); суперпак `libs.so` Business не извлекался, поэтому список библиотек Business, пять имён, эксклюзивных для Business, и идентичность шести общих библиотек для 2.27.2.2 `unknown`. Сканирование `strings` обоих контейнеров `libs.so` показывает `libimagepipeline.so` и `libwacomponents.so` только в контейнере Business, что согласуется со списком выше; остальные три имени так не видны. `libs.so` — 15 409 264 байт в Business против 15 474 904 в потребительском, так что контейнеры различаются.)

6 библиотек, декомпилированных device-oracle, общих для обоих приложений (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`), идентичны между двумя приложениями (одинаковые размеры, одинаковое число символов/экспортов) — ядро протокола Signal/аттестации/целостности клиента не затронуто сборкой Business. Стек React Native + Fresco эксклюзивен для Business как на уровне пакетов Java/Kotlin, так и на уровне нативных библиотек — согласованная находка на двух уровнях.

### 4.1 Набор нативных библиотек по серии — found

| Пара | Находка |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` содержит одни и те же три файла в обоих (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), названо «идентичный набор»; сравнивались имена файлов, а не содержимое superpack, поэтому это не противоречит 5 библиотекам, эксклюзивным для Business, в §4 |
| 2.26.49.6 / 2.26.49.5 | подписанные манифесты прозрачности кода (`META-INF`): потребительское перечисляет 55 нативных библиотек, включая набор QNN HTP (`npu_sr_qnn*`) и `libSecureComponent.so`; Business перечисляет 16 (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` и `libunwindstack_binary.so` побайтово идентичны; `libs.so` различается (15 474 904 Б потребительское vs 15 409 264 Б Business); потребительское дополнительно поставляет `libSecureComponent.so`; JWT прозрачности кода: потребительское 71 файл кода / 55 записей `.so`, Business 33 / 16 (4 библиотеки выше × 4 ABI); содержимое superpack не сравнивалось: `unknown` |

---

## 5. Различие каталога doc_id GraphQL / MEX / `www` / `facebook-schema` — found

Каждое приложение поставляется со своим каталогом doc_id `assets/whatsapp-android-<schema>_client_persist_ids.json`, прочитанным прямо из дерева ассетов, декодированного apktool (декомпил не требуется).

| Схема | Операции Business | Операции потребительского | Только в Business | Только в потребительском |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — идентичный набор |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — идентичный набор |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: пересчитано из `assets/whatsapp-android-<schema>_client_persist_ids.json` в обоих деревьях 2.27.2.2; `found`. Для каждого имени операции, присутствующего в обоих приложениях, `doc_id` идентичен во всех четырёх схемах.)

### 5.1 `mex` и `wamo` — идентичны между приложениями

Оба каталога имеют совершенно одинаковые имена операций в обоих APK (разность множеств пуста, не просто равна по количеству). Business не несёт специфичной для Business поверхности MEX/GraphQL на этом уровне схемы — он полностью разделяет каталог потребительского приложения.

### 5.2 `www` — небольшая асимметрия

- Только в Business (4; без изменений в 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Только в потребительском (11; 2.27.2.2: 22, те же 11 плюс 11 операций `Caravan*`: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

Потребительское приложение несёт собственные операции личных платежей/автозаполнения (`WaAutofill*`) и сквозного резервного копирования чата (`WaCreateLabyrinthBackupMutation` и т.д. — система резервного копирования чатов WhatsApp, внутренне называемая "Labyrinth"), которых нет в Business; Business несёт пару операций апелляции на принудительные меры в отношении аккаунта и сессии/typeahead, которые не нужны потребительскому приложению.

### 5.3 `facebook-schema` — главная находка: 215 операций только в Business (2.27.2.2: 230)

Именно здесь живёт реальная специфичная для Business поверхность GraphQL — не в `mex`/`wamo`, которые побайтово идентичны между двумя приложениями. Business несёт 224 операции в этой схеме против 17 у потребительского приложения; 17 операций потребительского приложения — не связанные операции личных платежей/коммерческих nonce (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey` и т.д.), которых нет в Business. (2.27.2.2: Business 241, из них 230 только в Business; потребительское по-прежнему 17, из них 6 только в потребительском: `AcDcCreateDigitalCommerceNonse` (заменяет `AcDcCreateCanonicalDigitalCommerceNonce`, которой нет в обоих каталогах 2.27.2.2), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; остальные 11 операций потребительского приложения есть и в Business.)

215 операций, доступных только в Business (2.27.2.2: 230; каждое имя-пример в таблице перепроверено как присутствующее и только-Business в 2.27.2.2), кластеризованы по имени (описательная группировка, выведенная из статического анализа, не подтверждённая функциональная таксономия):

| Кластер | Примеры операций |
|---|---|
| База знаний / AI-ответ / симуляция ("коуч") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Бизнес-агент Meta AI / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-gen / встречи | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) операции бронирования `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (соответствуют корню `appointments`, §2.1) |
| Auth agent / SMB multi-agent / вход | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| Совместное существование приложения и Cloud API | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Click-to-WhatsApp реклама (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Рекламный аккаунт / допуск | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Управление каталогом (сторона записи) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Маркетинговая рассылка ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Менеджер контактов / профили клиентов | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Биллинг / подписка (уровни, оплачиваемые Meta) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Экспорт истории чата / интеграция 3P (GDrive) | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Привязанный аккаунт IG/FB | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| Инфраструктура QE/feature-flag (бизнес-сторона) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

Полный список из 215 имён воспроизводим из файлов ассетов двух приложений, упомянутых выше; здесь не воспроизводится буквально (2.27.2.2: 230). **Значения** doc_id для `www`/`facebook-schema` (а не только имена операций) для 2.26.45.x не сравнивались; в 2.27.2.2 сравнивались: ни одна общая операция не отличается по `doc_id` между приложениями (`found`). Какие из 15 дополнительных операций только-Business новы в 2.27.2.2 — `unknown` (список ассетов 2.26.45.7 не сохранён).

### 5.4 Рост операций только в Business и счётчики тем по версиям — found

Операции `facebook-schema` только в Business по проходам: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, выведено), 230 (2.27.2.2). Счётчики тем ниже — по ключевому слову в имени и пересекаются между корзинами; корзины 2.26.37.6 исключающие и дают в сумме 188, значения 2.26.39.3 приблизительные, а группы на 2.27.2.2 **не** пересчитывались (`unknown`).

| Тема | 2.26.37.6 | 2.26.39.3 (прибл.) |
|---|---|---|
| AI / агент (Maiba, coach, AI-ответы, репозиторий знаний, симуляция, GenAI-изображения) | 29 | ~60 (считалось шире: включает монетизацию GenAI-изображений, `MetaAIBizAgentWA*`) |
| Каталог / коммерция (включая lead-gen, потоки встреч, профили клиентов) | 29 | ~39 |
| Онбординг / авторизация (включая совместное существование на 39.3) | 17 | ~42 (совместное существование / онбординг / авторизация) |
| Реклама / CTWA | 16 | ~11 |
| Business Broadcast / маркетинг | 11 | ~24 |
| Совместное существование (`Coex*`) | 11 | слито с корзиной онбординга/авторизации |
| Правила / потоки / встречи | 10 | ~16 |
| Биллинг / подписка / допуск / QE | 2 | ~16 |
| Прочее | 63 | не разделено |

Корзины между проходами строились по-разному, поэтому пригодно только направление: рост сосредоточен в AI/агенте, Broadcast Pro и CTWA.

**Смена операций с 2.26.37.6 до 2.26.39.3 (`found`):** +10 новых операций только в Business: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 исчезла: `BusinessBroadcastProPostCoexOnboardMutation`. `www` только в потребительском приобрели `WaAutofillDeleteContactData` (новая на 2.26.38.10). 2 операции `www` только в Business (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) постоянны с 2.26.37.6; 2 операции апелляции на принудительные меры добавились к 2.26.45.7.

**Операции `facebook-schema` только в потребительском (история имён):** `AcDcCreateDigitalCommerceNonse` на 2.26.37.6 и 2.26.38.10, `AcDcCreateCanonicalDigitalCommerceNonce` на 2.26.45.10 (§5.3), снова `AcDcCreateDigitalCommerceNonse` на 2.27.2.2; переименование это или две разные операции — `unknown`.

**Итоги сохранённых операций на 2.27.2.2 (все схемы в `assets/*persist*ids.json`):** потребительское 587, Business 793; только в Business 234 (230 `facebook-schema` + 4 `www`), только в потребительском 28 (22 `www` + 6 `facebook-schema`). `found`.

**Добавки кластеров на 2.27.2.2 (`found`, операции только в каталоге `facebook-schema` Business):**

| Кластер | Операции |
|---|---|
| Симуляция Maiba ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (заметка research archive относит их к `www`; проверка каталога 2.27.2.2 помещает их в `facebook-schema`) |
| Проверки Quick-Experiment и логирование экспозиции | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (строка `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Серверное A/B-плечо для облачного хранилища "Vault" Business | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`) сохраняет `in_test`, `fetched_at_ms`, `is_override` в файле SharedPreferences `smb_vault_experiment` (`X/GvE`); класс данных `SmbVaultExperimentCheck` (`X/G4n`); `is_override` намекает на серверное/тестовое переопределение пользователя (`inferred`); плеча нет до получения (`unknown`) |
| Maiba / BizAi / знания / симуляция / lead-gen / встречи | около 46 операций по совпадению имён (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); соответствуют 53 компонентам манифеста `maiba.smb.*` (§12) |
| Нативная авторизация Instagram | `SetIGWALinkNativeAuthMutation` (§11.1) |

Id классов в этом подразделе (`X/H1e`, `X/GvE`, `X/G4n`) — только локаторы 2.27.2.2.

---

## 6. Различие разрешений, компонентов манифеста, ассетов и флагов сборки — found

### 6.1 Разрешения

Из инвентаризации манифеста каждого приложения:

| | Эксклюзивно для Business | Эксклюзивно для потребительского |
|---|---|---|
| Разрешение | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: плюс `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Оба приложения дополнительно запрашивают разрешения на само-broadcast/maps собственного пакета под соответствующими именами пакетов (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) — это эквиваленты друг друга с изменённым именем пакета, не функционально новое, и не учтены выше.

(2.27.2.2: 94 записи `uses-permission` в потребительском, 91 в Business; `MIGRATION_CONTENT_PROVIDER` запрашивается Business, тогда как потребительское приложение объявляет его (`protectionLevel=signature`) и использует как `readPermission` своих провайдеров миграции. Разрешения календаря/будильника, эксклюзивные для потребительского приложения, новы относительно этой таблицы; их назначение `unknown`.)

Business не запрашивает приём SMS. **Inferred**, не подтверждено кодом: согласуется с тем, что аккаунты Business чаще регистрируются через путь Cloud/Business API, а не полагаются на автоматическое чтение SMS на устройстве для OTP — но это рассуждение не проверено по коду потока регистрации в этом проходе.

Движение разрешений по серии (`found`):

| Пара | Только в потребительском | Только в Business |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (миграция из потребительского в Business) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (push через Amazon Device Messaging) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` теперь в обоих; ADM исчез | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | как 2.26.49.6 | как 2.26.49.6 |

### 6.2 Компоненты манифеста

| Пара | Только в Business | Только в потребительском |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 activity, 3 receiver): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, плюс `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 activity, 9 service, 6 provider, 2 receiver); ~78 из activity — `payments.*` (India UPI и др.), вероятно рассогласование сборок плюс упаковка вариантов, причина `unknown` |
| 2.27.2.2 (всего 1123 потребительских vs 1305 Business) | 306: реклама `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, потребительские `payments.indiaupi.*`, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- `<service>` только в Business: нет на 2.26.37.6 и 2.26.39.3; `PKG.accountlinking.ipc.service.SmbLinkingService` (exported, action `com.whatsapp.w4b.wfl.OPERATION`) начиная с 2.26.49.5. Аналог в потребительском: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) плюс exported `QuickSendsContactsProvider` (`com.whatsapp.qs.contacts`). Только в потребительском на 2.27.2.2: 6 service (включая `WaAccountsCenterService`, службы Garmin/WearOS, `ACDCRegistrationService`, `CLRemoteServiceImpl`) и 9 provider (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); provider только в Business: 0.
- `<receiver>` только в Business (6 на 2.27.2.2): ресиверы запланированных будильников маркетинга/premium, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. На 2.26.37.6/39.3 замечены только ресиверы будильников и ресивер напоминания о настройке совместного существования.
- Другие exported-компоненты только в Business (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Точки входа менеджера рекламы (только имена, присутствуют в манифесте Business на 2.26.37.6 и снова на 2.27.2.2, 0 совпадений в потребительском): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; activity `bizdatasharing` `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity`. Тела классов не проверялись.
- Deep links: у Business `whatsapp-smb://` 61 хост, у потребительского `whatsapp-consumer://` 58; 58 общих хостов совпадают; только в Business: `customer-manager`, `r`, `sso`; у потребительского лишних нет. Оба манифеста содержат записи `override-abprops` и `whatsapp://bugbash` (§11.3). Ровно одна запись данных `whatsapp-smb://biz-ai-hub`.
- Разрешения Orbit `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): на 2.27.2.2 манифест потребительского объявляет `OrbitMessagesProvider`, `OrbitSsoProvider` и один токен `permission.SSO`; токен `MESSAGES` не найден (`unknown`). Разрешения носимых устройств Meta `com.facebook.wearable.companion.fbpermission.APP_LINKS` и `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` есть в манифесте потребительского.

Amazon Device Messaging (ADM): только в потребительском на 2.26.38.10 (`assets/api_key.txt`, компоненты манифеста `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, два разрешения ADM из 6.1; 5 классов-обёрток в `com/whatsapp/infra/push/adm` расширяют `ADMMessageHandlerBase` и скомпилированы в оба варианта, так что гейтинг шёл через ассет + манифест + разрешение, а не наличие класса). На 2.26.49.6 и 2.27.2.2 отсутствуют в обоих манифестах, `api_key.txt` отсутствует в обоих (единственное совпадение "amazon" — запись `<queries>` `in.amazon.mShop.android.shopping`, в обоих).

### 6.3 Ассеты

| Сторона | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Только в Business | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | без изменений; `mediatemplate/` содержит 14 файлов (`template_list.json` плюс SVG) |
| Только в потребительском | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (только 38.10) | `app_modules/contents` есть в обоих; только в потребительском его набор `i18n_*.json` (включая `i18n_de.json`) плюс конфиги `npu_sr_qnn*` (v68 до v81); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), `cl-*.properties` верхнего уровня, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

Разделённые APK на 2.27.2.2 (только `base.apk`: потребительский 175 199 550 Б, Business 194 612 605 Б; сплит arm64 17 МБ / 16 МБ, xxhdpi 2,6 / 2,9 МБ, потребительский `i18n_de` 0,4 МБ). Размеры 2.26.37.6 (~148 МБ / ~167 МБ), по-видимому, были размерами всей установки и несопоставимы (`unknown`).

### 6.4 Флаги уровня сборки (2.27.2.2, обе сборки) — found

- `android:debuggable="false"`, `allowBackup="true"`, нет `testOnly`, нет класса `BuildConfig` ни в одном дереве; гейты типа сборки вырезаны на этапе компиляции или проверяются в рантайме (напр. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` одинаков побайтово в обоих: `base-config cleartextTrafficPermitted="true"` с системными якорями доверия плюс `certificates src="user" overridePins="true"` (`overridePins="true"` перепроверено в обоих деревьях); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` clear-text выключен; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` clear-text выключен с набором пинов SHA-256. Ослабляет ли `overridePins` на пользовательских якорях пиннированные домены: `inferred` из XML, не тестировалось.
- `<queries>` перечисляет `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` в обоих (тестовый компаньон Play Billing); пути кода, включающего переопределение биллинга в релизе, не найдено (`unknown`).

---

## 7. Примечание Baileys / velowa

Почти ничто из поверхности этого отчёта не достижимо из обычного клиента WhatsApp Web (velowa или любой реализации протокола Noise/multi-device):

- Каталоги `mex`/`wamo` **идентичны** потребительским (2.27.2.2: по-прежнему идентичны) — ничего специфичного для Business там не добавляется; любой клиент WA Web уже имеет те же doc_id.
- 215 (2.27.2.2: 230) операций `facebook-schema` (§5.3) — это настоящая специфичная для Business поверхность GraphQL, но это потоки, управляемые UI самого **приложения** Business (редактирование каталога, создание рекламы, коучинг/MAIBA, онбординг совместного существования, авторизация агента), закрытые состоянием собственного аккаунта приложения Business и, в нескольких кластерах, целиком серверной стороной WhatsApp Business API/Cloud API (совместное существование, биллинг, рекламные аккаунты). Клиент WA Web, говорящий на обычном протоколе multi-device, не имеет пути к большинству из них — это вообще не функции протокола передачи данных, это вызовы REST/GraphQL, которые собственный UI приложения Business делает к бэкенду бизнес-платформы Meta.
- Поверхность React Native для создания рекламы / биллинга (§3, §3.1) — только UI Android-приложения (встроенные экраны JS, рендерящиеся `libreactnative.so`); ничто в ней не идёт через протокол передачи чата.
- Единственная область с какой-либо релевантностью для протокола multi-device — совместное существование (`coexistence`/`connectedaccounts`/`linkedaccounts`), представление устройства/сессии которого покрыто существующей документацией в `WA_MANAGED_ACCOUNT.md` §9.3 и `WA_LINKED_DEVICE_PAIRING.md` (тип аккаунта `HOSTED`, id устройства 99, `platformType` 23/25-27) — эта часть уже настолько далеко, насколько может дойти взгляд только со стороны клиента.

Итого: этот отчёт полезен для понимания того, что *содержит* APK Business, но не как источник новой поверхности протокола передачи данных для velowa.

---

## 8. Что этот отчёт НЕ проверил

| Пробел | Почему | Нужное продолжение |
|---|---|---|
| Различие proto/протокола передачи данных между двумя приложениями | **2.27.2.2: частично закрыто, см. §8.1.** 2.26.45.x: `unknown`, не предполагается идентичным. Этап proto пайплайна реконструкции не выполнялся ни для одной из сборок (`protoc_ok=False` с обеих сторон); более глубокая экстракция proto, использованная в другом месте этого прохода обновления версии (1089 сообщений, `protoc` exit 0), выполнялась только против уже существующего декомпила jadx потребительского приложения — эквивалентного декомпила для `com.whatsapp.w4b` в этом рабочем пространстве не существует. Для его получения нужен полный прогон jadx по APK, запрещённый жёстким правилом безопасности этой сессии (ранее уже приводил к сбою машины анализа). Отсутствие доказательства — не доказательство отсутствия. | Точечная экстракция jadx по одному классу или одному DEX, ограниченная только классами сообщений/proto (не полный декомпил APK) |
| Какая функция(и) рендерится через стек React Native, эксклюзивный для Business | Только корреляция по имени пакета/библиотеки (`adscreation/lwi/react/*` — наиболее вероятное совпадение по названию, но не подтверждено). 2.27.2.2: таблица из 19 маршрутов целиком биллинговая (§3.1); содержимое бандла вне маршрутов по-прежнему неизвестно | Точечный декомпил классов `com/whatsapp/adscreation/lwi/react/*` |
| Кластер пакетов, эксклюзивных для потребительского приложения (282 пути) | 2.27.2.2: 14 корней перечислены в §2.3. 2.26.45.x: в этом проходе тематически не кластеризован — более низкий приоритет, учитывая фокус задачи на поверхности, эксклюзивной для Business | Выделенный проход по различию из 282 путей |
| **Значения** doc_id `www`/`facebook-schema` | 2.26.45.x: сравнивались только **имена** операций. 2.27.2.2: сделано, ни одна общая операция не отличается (§5) | нет для 2.27.2.2 |
| Список нативных библиотек Business для 2.27.2.2 | Суперпак `libs.so` не извлекался для сборки Business (§4) | Извлечение `libs.so` Business через device-oracle/Frida |
| Полный список операций `facebook-schema` из 215 / переменные / формы ответов | Кластеризация только по ключевому слову имени; восстановление точки вызова или поля ответа не предпринималось | Целевая трассировка точки вызова по каждому кластеру, как сделано для MEX-операций в других отчётах |
| Счётчики `facebook-schema` по темам и какие операции только в Business новы с 2.26.49.5 | 2.27.2.2: счётчики не пересчитывались (§5.4); списки ассетов 2.26.45.7 / 2.26.49.5 не сохранены | Заново кластеризовать ассет 2.27.2.2; хранить каталог каждой сборки в research archive |
| Нативные строки Business и содержимое superpack | Нативные библиотеки Business внутри `libs.so` (superpack) и не извлекались; только потребительский `Libs/` (§4.1) | Извлечение через device-oracle/Frida |
| Содержимое бандла Hermes (`WhatsAppSMBAndroidBundle.js.hbc`) | только просмотрен через `strings` (имена UI-модулей RN/Relay/Billing/Comet); байткод не дизассемблирован; никакого переключателя `__DEV__`, кроме фреймворка, не оценивалось | Дизассемблирование Hermes |
| Обработчик маршрута `override-abprops` (`0x9a`), DI-привязка `menuitem_debug_new` и `Email Debug logs` | не прослежено (§11.3, §11.1) | Проследить обработчик маршрута и граф DI |
| Имена AB-props для 115 кодов только в Business и 90 только в потребительском; целочисленные/строковые/JSON props | нет в устаревшем каталоге 2.26.35.8; перечислен только булев читатель; обёртки вокруг читателя не сканировались (счётчики использования — нижняя граница) (§12) | Заново вывести имена из каталога 2.27.2.2 |
| Паритет кодирования node/stanza и схемы ID на 2.27.2.2 | перепроверялся только паритет `doc_id` (§10) | Сравнить словарь токенов binary-node и обработчики `w:biz_utils` |
| Любое значение по умолчанию или серверное значение гейтированной функции | только статика; запуска на устройстве или сервере не было | Тест в рантайме (не выполнялся) |

### 8.1 Различие proto, потребительское vs Business 2.27.2.2 — структура found, смысл inferred (2.27.2.2)

- Экстракция research archive (`Tools/proto-extractor/research/2.27.2.2*`): потребительское 1102 сообщения / 256 enum, Business 971 сообщение / 256 enum, оба `protoc` OK. `found`.
- Независимое от имён сопоставление сигнатур (`diff_versions.py`: номер поля, вид типа, label), прогон потребительское → Business по 969 классам Business с полями (1099 потребительских): **944 идентичных**, 14 изменённых (сходство >= 0.6), 11 несопоставленных; у 70 потребительских классов нет партнёра в Business. Обратное направление: 1016 идентичных, 28 изменённых, 55 несопоставленных потребительских классов, 13 несопоставленных классов Business в потребительском.
- 14 изменённых строк — в основном поля `configOverrides`/map-типа, повторно нормализованные экстрактором (в NOTE research archive сказано проверять такие строки, прежде чем называть их изменениями протокола передачи) плюс `F12` (`loggingContext`, `providerContext`). 11 несопоставленных классов Business не несут полей с именами Business (конверты запрос/ответ AI-агента с `configOverrides`, список отзыва `UiM`, id музыкального пользователя `F0K`, карточки задач `P1w`/`P20` и несколько map-ов с 1-2 полями). Id классов — только локаторы 2.27.2.2.
- Обёртка `Message` (контейнерное сообщение верхнего уровня), число полей: 110 в обоих вариантах на 2.26.37.6 (proto Business извлечён из собственного декомпила), 119 в обоих на 2.26.49.6 / 2.26.49.5 и на 2.27.2.2 (максимальный номер поля 142; списки номеров и имён полей идентичны между вариантами; id классов обёртки `NEH`/`FHH` на 2.26.49, `C0260DAz` потребительское / `C0175CTq` Business на 2.27.2.2). Итоги на 2.27.2.2: потребительское 1102 сообщения + 256 enum, Business 971 + 256. Ни в одной паре нет типа сообщения протокола передачи только для Business на уровне `Message` (`found`).
- Вывод: схема передачи данных Business — почти подмножество потребительской схемы; ни одного proto-сообщения только-Business не выявлено. Это **inferred** из структурного сопоставления (общая сигнатура с малым числом полей может совпасть случайно); это не семантическое различие по полям и ничего не запускалось вживую.

---

## 9. Ключевые различия

| A | B |
|---|---|
| **Приложение** WhatsApp Business (`com.whatsapp.w4b`) — отдельный APK со своим набором пакетов, этот отчёт | WhatsApp Business **API / Cloud API** — серверный хостинг/передача сообщений бизнес-номера; нет отдельного клиентского APK, сигнализируется в любом клиенте через поля сертификата verified-name (`WA_MANAGED_ACCOUNT.md` §9) |
| Пакеты `coexistence`/`connectedaccounts`/`linkedaccounts` приложения Business — собственный UI приложения для соединения с провайдером Cloud API | Баннеры совместного существования `business_state_id`, видимые клиентом **собеседника** (потребительским или Business), когда бизнес-номер одновременно использует приложение и API (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — собственный **потребительский** аккаунт несовершеннолетнего под родительской супервизией | Приложение Business — аккаунт бизнеса, совершенно не связанная концепция, нет пересечения кода/схемы |
| Каталоги doc_id `mex`/`wamo` — побайтово идентичные наборы имён операций в обоих приложениях | Каталог doc_id `facebook-schema` — 215 операций существуют только в Business; именно здесь фактически живёт специфичная для Business поверхность GraphQL |
| **Просмотр** каталога/профиля/меток — общие корневые пакеты, присутствуют и в потребительском (так что потребительский пользователь может просматривать каталог бизнеса) | **Редактирование** каталога/профиля/меток — корневые пакеты, эксклюзивные для Business (сторона записи, доступная только самому бизнесу) |

---

## 10. Паритет на уровне протокола передачи по версиям — found

На уровне бинарного XMPP варианты почти идентичны в каждой паре; расхождение — в слое GraphQL/`doc_id` и коде приложения (§5), а не в поверхности stanza.

| Аспект | Находка | Версия |
|---|---|---|
| Пространство имён только в Business | ровно одно: `w:biz_utils`; пространств имён только в потребительском нет | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Число литералов пространств имён (сканирование `const-string` в smali, нижняя граница) | потребительское 30 / Business 31 (2.26.37.6, 2.26.39.3); потребительское 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` больше не литерал ни в одном приложении) | по паре |
| Класс-носитель `w:biz_utils` | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); id классов ротируются | по паре |
| Атрибуты `w:biz_utils` | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (налоговый id Бразилии), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` и действия `w:pay` `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` там заново не искались (`unknown`) | по паре |
| Назначение `w:biz_utils` | служебный IQ платежей/онбординга Business; `inferred` по именам атрибутов, не проверено в рантайме | все |
| Общие бизнес-пространства имён IQ | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (и `w:biz:p2b_report` до 2.26.39.3): потребительское поставляет их для взаимодействия с бизнес-аккаунтами; Business не получает приватного протокола stanza каталога/заказов, потоки каталога/заказов идут через них плюс GraphQL | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` подтверждены заново на 2.27.2.2 |
| Контейнер `Message` | 110 полей в обоих (2.26.37.6), 119 в обоих (2.26.49.x, 2.27.2.2); коммерческие типы (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) уже есть в потребительском proto | см. §8.1 |
| Фрейминг binary-node, словарь токенов | общий код и общие нативные библиотеки в superpack, поэтому расхождения на уровне node не наблюдалось; на 2.27.2.2 не перепроверялось (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| ID | `mex`/`wamo`/`_client-persist` побайтово идентичны (§1.1); общие операции `www`/`facebook-schema` имеют 0 различий `doc_id` на 2.27.2.2; схема id stanza/JID: различий на 2.26.37.6 не замечено | по паре |

Набор `xmlns` потребительского на 2.26.37.6 (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report` не были перечислены в более старом топике research archive о пространствах имён `2.26.20.8`; новы ли они или просто ранее не были перечислены — `unknown`.

---

## 11. Поверхности разработчика, отладки, mock и бета — found (2.27.2.2)

Статическое сравнение smali/res/manifest/assets обеих сборок 2.27.2.2 (потребительское 310 408 vs Business 321 946 уникальных значений `const-string`, сравнены и отфильтрованы по `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`; различие id в `res/values/strings.xml` и `public.xml`). Всё `found`, если не помечено иначе; на устройстве или сервере ничего не запускалось, поэтому каждое «значение по умолчанию» — значение по умолчанию в коде, а не наблюдаемое. Id классов (`X/...`) — только локаторы 2.27.2.2; `X/`-id Business и потребительского не связаны.

### 11.1 Поверхности только в Business

| Поверхность | Доказательство (2.27.2.2) | По умолчанию / достижимость |
|---|---|---|
| React Native `DevSettingsActivity` ("Debug Settings") | манифест `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, нет intent-фильтра, нет ссылок кроме манифеста; `PreferenceActivity` с `js_dev_mode_debug` (по умолчанию true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host`; менеджер dev-поддержки RN заглушен (`ReactHostImpl` `X/YpI` только логирует `DevSupportManager.onNewReactContextCreated()`); эффект настроек `inferred` | недостижимо; мёртвый код |
| Песочничный модуль RN `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; вызываемые из JS `getSandbox(Callback)` / `setSandbox(String)`, хранит `sandbox_subdomain` (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, макс. 253 символа), значения конструктора по умолчанию `facebook.com` / `graph`; назначение (направить Graph API на dev-песочницу Meta) `inferred`; читает ли его сетевой слой: `unknown` | выключено (пусто); активация вызовом JS или правкой pref |
| Отладочные хуки фреймворка RN | свойство `ReactWebViewManager` `webviewDebuggingEnabled`, `I18nUtil` `FORCE_RTL_FOR_TESTING`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, строка `okhttp3.mockwebserver.MockWebServer` | инертно, не связано с UI |
| Mock-данные Insights | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); enum `X/N2J` `LIVE`/`MOCK`; extras intent `initial_data_mode` (null = LIVE), `metric_ids`; MOCK завершается `IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); строки выбора источника данных `Choose data source` / `Live data` / `Mock data` в `X/OSk`, показываются, когда `InsightsOverviewActivity.A09` равно false (`A09` из `X/NRi.A00()`); условие показа выбора в релизе: `unknown`; id `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` только в Business | LIVE; MOCK непригоден в релизе |
| Mock-сценарии "Organize your day" в Business Home | `X/Nzq` жёстко заданные карточки `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` с deep links (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); `X/NB6` поверхность `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` добавляет переменную `mock_scenario` в запрос GraphQL (лог `section filters recognized, mock scenario requested: `); сеттер `unknown` (нет вызывающего из UI) | выключено; используется реальный путь QP |
| Maiba "Test your AI" / демо-режим | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ фрагменты `CustomPrompt`, `Feedback`, `SimulationStatePollingManager`); enum точки входа `TEST_YOUR_AI` (`X/4Vy`); id `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; операции за ним `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); локальные фикстуры `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` с жёстко заданным примером чата | гейт на сервере; гейт AB/QE не разрешён; связанные props со старыми именами `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), по умолчанию false |
| Mock-маршруты deep link Maiba | enum маршрутов `X/4UO` для `whatsapp-smb://biz-ai-hub...` (обработчики `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` рядом с производственными маршрутами (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` читает query URI `mock_scenario`, `section_ids` | одна просматриваемая запись `biz-ai-hub`; учитывает ли релиз mock-маршруты: `unknown` (обработчик не прослежен) |
| Демо-поток Google Business Profile | строки `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; экран Compose `X/OIq` (`google_place_id_field`, `mock_locations_button`); activity `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; прочтение как незавершённого потока-заглушки `inferred`; ближайшая именованная prop `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (по умолчанию false) | гейт `unknown` |
| Скрытое меню "Debug IG Native Auth" | `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`) в меню `ConnectedAccountsActivity`; ни один smali не ссылается на id; нативная авторизация Instagram `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, по умолчанию false) читается в `IgNativeAuthViewModel$loadAccounts$1` и `IgNativeAuthLauncherImpl` (проверено); `SetIGWALinkNativeAuthMutation`, extra `force_linked_account_refresh` | мёртвый пункт меню |
| Меню "Email Debug logs" | `X/8D7` добавляет пункт меню с id 3, когда присутствует поле Guava `Optional` (`A0B`); строки нет в потребительском; наличие в DI неизвестно (считается отсутствующим) | `unknown` |
| Отладочные SharedPreferences (только чтения, писателя не найдено) | `debug_skip_first_send_delay` (карусель Broadcast "For you", `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (по умолчанию true; опрос качества CTWA `CtwaQualitySurveyViewModel$loadQualitySurvey$1` строит заглушку-опрос `[Debug]`; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` по умолчанию false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, принудительно делает предпроверку detected-outcomes неприменимой); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, управляется сервером: `inferred`) | устанавливается только отладочной сборкой, root/правкой файла или prefs, присланными сервером |
| Маршруты Billing BUAT | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` похожи на тестовые маршруты; прочтение "BUAT" как "business user acceptance test" `inferred` (§3.1) | в наборе маршрутизируемых RN |
| Exported-точки входа только в Business | `SmbLinkingService` (action `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exported |

### 11.2 Поверхности только в потребительском

| Поверхность | Доказательство (2.27.2.2) | По умолчанию |
|---|---|---|
| Отладочное хранилище резервного копирования/синхронизации Labyrinth | пакет `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); операции `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; файл SharedPreferences `labyrinth_debug` (`X/R0l`), записаны только имена ключей: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; enum `enabled_feature` `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` логирует `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`; `debug_toasts_enabled` заставляет `LabyrinthSyncJob` показывать тосты | всё выключено; писателя из UI не найдено |
| Caravan (eSIM / тарифы) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), ресивер `caravan.esim.EsimDownloadReceiver` (действия `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), хост deep link `caravan` под `whatsapp://`, 11 операций `Caravan*` | гейт `unknown` (похоже на гейт сервером/AB) |
| Носимые Hera / ARCI (умные очки) | props со старыми именами: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, код в `X/F6u`, связь `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); строки `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` привязывается к `com.facebook.stella`, откатывается на `com.facebook.stella_debug` только когда приложение подписано отладочно (`Release app; not trying debug servers`) | релизная подпись никогда не пробует отладочный сервер |
| Тестовые инструменты India UPI / платежей | `psp_test_tool_enabled` (`X/JMY`), меню `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, по умолчанию false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, по умолчанию **true**, `IndiaUpiSimVerificationActivity`); строка `IndiaUpiMpinDebugActivity` (обе сборки); `FBPAY_DEBUG_PIN` — только значение серверного enum; у Business свои `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*`, UAT-prop не найдено | UAT выключено |
| Тестовые хуки в продуктовом коде | `PmaGraduationNuxActivity` extra `extra_debug_skip_server_call` (по умолчанию false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` строит запрос с литералом `nbac_mock_appeal_token` (эффект не проверен); `USE_TEST_AGE_SIGNAL` общий | выключено |
| Компоненты с неизвестным состоянием по умолчанию | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, действия `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, экспорт миграции iOS (`migration.export.*`, действие `com.whatsapp.intent.action.migrate.ios.START`), подарки India (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, привязка Garmin ConnectIQ | `unknown` |

### 11.3 Механизмы, присутствующие в обеих сборках

| Механизм | Доказательство | Примечание |
|---|---|---|
| Отладочные activity, упоминаемые по имени, но **не поставляемые** | строки `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; нет класса smali, нет записи в манифесте | существуют только во внутренних сборках; `HomeActivity` и фрагменты AI (`X/4yO`, `X/55o`) обрабатывают id меню `menuitem_debug_new` (`0x7f0b2add` потребительское / `0x7f0b3400` Business) с `Intent.setClassName(..., DebugToolsActivity)`; пункт меню добавляется в коде, какой тип сборки его добавляет — `unknown` |
| Реестр строк отладочных инструментов | `X/Wu5` (потребительское) / `X/WG8` (Business) сопоставляют ключи `DEBUG_TOOLS_*`: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config save/copy/reset/overridden; предупреждение "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (сервер on-demand) | UI инструментов отсутствует |
| `OsmosisImporterActivity` | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (по умолчанию 3) | стартовый экран импортёра миграции чатов |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, метка "Backup debug", `exported="false"`, представления `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; упоминается только ссылками на функции Kotlin `X/K1u` / `X/Gxf` | |
| Диагностика dogfooder | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (prefs `dogfooder_diagnostics_preferences`, события `dogfooder_diagnostics_events`, тег `[DogfooderDiagnostics]`); запускаются из кода; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, по умолчанию false), прямого использования читателя не найдено, так что гейт `inferred` | |
| Managed-account и другие отладочные экраны | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (нет intent-фильтра); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, по умолчанию false) | |
| Отладка Meta AI incognito / TEE | prefs `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; строка Compose "Incognito use case" (`Default (gtm1/ABProp)` или свой; `X/5O0` потребительское, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| Отладочная запись VoIP | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` жёстко `return false` после обращения к `waDebugBuildSharedPreferences` | релизная заглушка, гейт на этапе компиляции |
| Отладочные prefs / аргументы | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| UI бета-программы | строки "Join the beta program", "Early access to features", "Leave the beta program?"; id `beta_optout_button`, `beta_optout_text`, `beta_text` (потребительское `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); дополнительно только в Business: текст листа ожидания "the beta is full right now ... allow more businesses" и тема поддержки "Question about WhatsApp Business (Beta) for Android" | |
| Dogfood-напоминание и props внутреннего тестера | `SettingsTabActivity` надувает `settings_dogfooding_nudge` (`0x7f0b4025` потребительское / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder"), когда `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, по умолчанию false; проверено в обоих); `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `InAppBugReportingActivity` с `feature_in_development_switch`), все по умолчанию false | |
| Bug bash | хост deep link `whatsapp://bugbash` в обоих манифестах; строки `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; тексты "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; парсер `X/Hsh` (потребительское) / `X/Eic` (Business) | |
| Deep link `override-abprops` | `whatsapp-consumer://override-abprops` и `whatsapp-smb://override-abprops`; оба парсера сопоставляют хост с кодом маршрута `0x9a` с целым числом точки входа; обработчик, потребляющий `0x9a`, не найден | доступность и признак «только для внутренних» `unknown` |

Общие «разработческие» AB props (читаются в обеих сборках, в устаревшем каталоге по умолчанию false, если не указано иное; живое значение по аккаунту на сервере, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (по умолчанию true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (по умолчанию true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Серверно-управляемые функции только в Business, отключённые по умолчанию — found (2.27.2.2)

Код присутствует (`found`); «выключено по умолчанию» — значение по умолчанию в коде, прочитанное из `target_default` устаревшего каталога AB 2.26.35.8 (уровень `inferred` на 2.27.2.2); реальное состояние по аккаунту `unknown`.

Метод: булевы значения читаются через `->A1J(I)Z` в читателе MobileConfig (`LX/07T` потребительское, `LX/07G` Business); извлечена каждая целочисленная константа, передаваемая в него: потребительское 4548 кодов, Business 4796, только в Business 546, только в потребительском 298, общих 4250; имена из `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`, у 115 кодов только в Business и 90 только в потребительском там имён нет. Целочисленные, строковые и JSON props не перечислялись; обёртки (`A0I`/`A0F`) не сканировались, так что счётчики — нижняя граница.

| Функция | Доказательство | AB props (старые имена, по умолчанию) |
|---|---|---|
| AI-агент (Maiba / Meta Business Agent) | `maiba.smb.*` 53 компонента манифеста (подключение gdrive, репозиторий знаний, хаб партнёров, домашняя платежей, календарь 1p, правила, коучинг, экспорт истории чата, просмотр чатов, подключение muse); ~46 соответствующих операций (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: все false |
| Business Broadcast / Premium Messages | activity `marketingmessage*`, `marketingmessagemanagement` (`BbPro*` бюджет, лимиты сообщений, верификация, кастомные аудитории) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; по умолчанию true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, интерактивность `SMBA_PREMIUM_MESSAGES_*`, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Реклама (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Совместное существование (приложение Business + Cloud API/BSP) | `coexistence.*`, операции `Coex*`, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; на стороне потребительского `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (код только в потребительском, false) |
| Агенты на нескольких устройствах | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), props назначения чата: false |
| Каталог / заказы / оформление / встречи / страницы | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| Бизнес-каталог "Project Waldo" | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Передача Windows/XDR | код только в Business | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| UI таймлока reach-out, защищённые бизнес-аккаунты, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Props только в Business с «разработческим» привкусом | проверенные читатели в 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, репозиторий bizalerts `X/5kd`), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); также `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), много kill-switch | по умолчанию false, кроме отмеченных |

Проверка соответствия кода поведению: в 2.27.2.2 выборочно проверены семь кодов — `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) и `0x5926`, `0x1128` (обе сборки; `0x278f` и `0x82a` также читаются в `SettingsTabActivity`), все совпали со старыми именами; отдельный код всё же мог быть переиспользован (`inferred`).

---

## 13. Итог

Подтверждает ожидаемую форму на входе — каталог, бизнес-профиль/верификация, метки, быстрые ответы/приветствие/сообщения об отсутствии, кластер авторизации агента/мультиустройства в коде, доступном только в Business, с половиной просмотра/отображения каждой функции, общей с потребительским приложением — и добавляет две находки, которые не предполагались изначально:

1. **`facebook-schema` — это место, где фактически живёт реальная специфичная для Business поверхность GraphQL** (215 операций только в Business: AI-коуч/база знаний, MAIBA, lead-gen, auth-agent, совместное существование, реклама CTWA, операции записи каталога, маркетинговая рассылка, биллинг), а не основные каталоги `mex`/`wamo`, которые представляют собой побайтово идентичные наборы имён операций между двумя приложениями.
2. **Business поставляется с полным стеком React Native + Fresco** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`), полностью отсутствующим в потребительском приложении, как на уровне пакетов, так и на уровне нативных библиотек — наиболее вероятно обслуживая экраны создания рекламы, но точная граница функции не подтверждена без точечного декомпила.

Различие proto/протокола передачи данных не удалось выполнить в этом проходе (§8) и зафиксировано как unknown, а не как предполагаемо идентичное.

**Обновление 2.27.2.2:** та же форма сохраняется. Поверхность только-Business выросла (53 эксклюзивных корня пакетов, 230 операций `facebook-schema`; `maiba` теперь общий корень с одним потребительским классом), `mex`/`wamo` по-прежнему идентичны (260/22 операций), и ни одна общая операция не отличается по `doc_id`. Таблица маршрутов RN целиком биллинговая (19 маршрутов, §3.1). Независимое от имён сравнение proto находит 944 из 969 классов Business структурно идентичными потребительским (§8.1, inferred почти-подмножество). Нативные библиотеки Business заново не сравнивались (§4). Перепроверено на 2.27.2.2, кроме §4.

**Обновление по нескольким версиям (2.26.37.6 до 2.27.2.2):** по пяти парам сборок `mex`/`wamo`/`_client-persist` никогда не расходятся, поверхность `facebook-schema` только в Business растёт монотонно (188, 197, 215, 223, 230 операций), рост приходится на операции AI/агента, Broadcast Pro и CTWA (§5.4), корни пакетов только в Business растут 44, 43, 48, 53, тогда как корни только в потребительском держатся на уровне 9-14, а `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` входят в эксклюзивные наборы и выходят из них (§2.4), контейнер `Message` одинаков в обоих вариантах: 110 полей (2.26.37.6) и 119 (2.26.49.x, 2.27.2.2), а `w:biz_utils` остаётся единственным пространством имён только в Business (§10), и манифест получил один exported-сервис только в Business (`SmbLinkingService`) начиная с 2.26.49.5 (§6.2). Поверхности разработчика/отладки в обеих сборках в основном мёртвые или вырезаны в релизе (`debuggable="false"` в обеих; RN `DevSettingsActivity` Business без ссылок, MOCK Insights в релизе бросает исключение, `DebugToolsActivity` упоминается, но не поставляется, §11); серверно-управляемые функции только в Business (Maiba, Broadcast Pro, Meta Verified, CTWA, совместное существование) поставляются с выключенными по умолчанию значениями в коде и неизвестным живым состоянием (§12). Всё статично (`found`/`inferred`); ничего не `tested`.
