<!-- src-sha1: a7ee1f8f6bfd4694f57a15a87eba4eb39ea11454 -->
# WhatsApp Аналитика WAM — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-23
**Область:** телеметрия Android WAM ("WhatsApp Metrics") — модель событий (идентификаторы событий, поля, каналы REGULAR / REALTIME / PRIVATE / channel 3), конвейер логирования на Java, сэмплирование и веса по событиям, нативный рантайм (`libwhatsapp.so`), общие атрибуты, буферы на диске, wire-формат WAM, обычная выгрузка (`w:stats` IQ), приватная выгрузка (credential IQ + отдельный транспорт), `wam_daily` и ежедневный cron, идентификаторы private-stats и их ротация, обработка приватности, feature-флаги, заметные семейства событий, сравнение с Baileys, что остаётся неизвестным

---

## 1. Что такое WAM в этой сборке

WAM — это клиентский конвейер метрик: типизированные события создаются в Java (либо конвертируются из нативной статистики звонков), сэмплируются, передаются нативному рантайму, который сериализует их в бинарные буферы, хранящиеся в `files/wam/`, и выгружаются на сервер. Это только исходящая телеметрия. Ничто в протоколе чатов от неё не зависит. Все утверждения получены статическим анализом декомпилированного APK (`versionCode 264100600`), нативных строк `libwhatsapp.so` и структуры файлов буферов, найденных в каталоге данных приложения этой сборки. Уровни достоверности: **found** = прочитано в коде или в файле буфера, **inferred** = выведено логически, **unknown** = статически не разрешимо. Обфусцированные имена привязаны к сборке и были повторно разрешены по стабильным строкам в 2.26.41.6 (строки лога, имена событий `wam_*`, значения атрибутов IQ).

| Сущность | Имя в 2.26.41.6 | Роль |
|--------|----------------|------|
| Базовый класс события | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`; абстрактные `getFieldsMap()` (числовые id), `getFieldsMapForFalco()` (имена), `getEventNameForFalco()`, `validate()` |
| Кортеж сэмплирования | `C036300x` | уровни весов; `A00` — вес, используемый сэмплером |
| Резолвер сэмплирования | `C0Fg` + `C06580Fh` | переопределение веса по событию из prefs `field-stats-events-sampling` |
| Логгер (фасад рантайма WAM) | `C06650Fo` (`InterfaceC06640Fn`); `C40098Hdb` распределяет вызовы в него и в Java-логгер Falco `C40099Hdc` | `CNW` post, `CNI` post с сэмплированием, `CXW` flush, `CUj` reset, `CXZ` flush и ожидание (2500 мс); инициализация в `RunnableC29323CoA` case 33 |
| JNI-мост | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` Java → native, `jnidispatch*` native → Java |
| Общие атрибуты | `C06590Fi` (`CYl(value, attrId, channel)`), инициализация в `RunnableC29340CoR` case 0 | глобальные атрибуты по каналу |
| Обработчик AB-props | `C28894Cgv` | разбирает `<props>`, включая `event_code` / `sampling_weight` |
| Ежедневное событие | `C0Fp` (`wam_daily`, id 1158) | состояние устройства и приложения |
| Ежедневный cron | `C28643Ccj` (`WamDailyEventDailyCron`), будильник в `BEL` (`DailyCronAction`) | строит и отправляет `C0Fp` |
| Событие звонка | `com.whatsapp.fieldstats.events.WamCall` (id 462) | создаётся из нативной статистики звонков, отправляется `C24895Anr` |
| Нативный рантайм | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | буферы, идентификаторы, выгрузки |

### 1.1 Обновление 2.27.2.2 (2026-12-31, частичная перепроверка)

Заголовок остаётся на 2.26.41.6: только названные здесь утверждения были перепроверены по дереву apktool 2.27.2.2 (consumer, versionCode 270200200) и research archive (`Protocols/wam-analytics`, `Protocols/wam-daily`, "2.27.2.2 re-verification"); всё остальное по-прежнему является прочтением 2.26.41.6 и не несёт утверждений о 2.27.2.2. Только статика, вживую ничего не тестировалось. Обфусцированные id снова изменились; хэндлы 2.27.2.2, каждый заново разрешён по строке или поведению (found):

| Роль | 2.26.41.6 | 2.27.2.2 | Разрешено по |
|------|-----------|----------|-------------|
| Базовый класс события | `C0Fc` | `X/0Ef` | абстрактные `getEventNameForFalco` / `getFieldsMap` / `getFieldsMapForFalco` / `getFieldsMapForLogging`, `DEFAULT_SAMPLING_RATE` |
| Кортеж сэмплирования | `C036300x` | `X/00Y` | конструктор `(a,b,c,flag)` делегирует в `(a,b,b,c,flag)`, поля `A02,A01,A00,A03`; `A00 = b` по-прежнему вес сэмплера; `DEFAULT_SAMPLING_RATE` по-прежнему `(1,20,20)` |
| Резолвер сэмплирования | `C0Fg` + `C06580Fh` | `X/0Ek` (`A00(00Y,int,bool)`), строка prefs в `X/0El` | "(sampled with weight " / "(dropped)" в `X/0RI.A02` |
| Логгер / путь post | `C06650Fo`; runnable `X.1Fc` | `X/0RI`; runnable `X/1P6` | "Unsupported channel type: ", `wam-event/`, проверка allowlist channel-3, защёлка `0RI.A0I` |
| Allowlist channel-3 | `AbstractC38512Gog` | `X/GL3` (`A00` — 3 id, `A01` — 5 id) | те же 8 id, что и 8 событий channel-3 |
| Конфигурация инициализации рантайма | `RunnableC29323CoA` case 33 | `X/Of3` | ключи `platform_code` ... `enable_ps_upload_v2`, "WAJContextInitWAMRuntime" |
| Общие атрибуты | `C06590Fi` / `RunnableC29340CoR` | `X/OhJ` (`A01(…, attrId)`) | атрибут 17 = `"2.27.2.2"`, 21 = `true`, гейт 0x315d |
| Ежедневное событие / cron / будильник | `C0Fp` / `C28643Ccj` / `BEL` | `X/MpA` / `X/OWS` / `X/Mkp` | id 1158, `WamDailyEventDailyCron`, `com.whatsapp.action.DAILY_CRON` |

Без изменений в 2.27.2.2 (found): `JniBridge` (30 не-native диспетчеров `jnidispatch*` с телами, 49 `native jvidispatch*`), `WamCall` и `WamJoinableCall` как единственные оставшиеся классы в `fieldstats.events`, заглушки `serialize`, бросающие `NullPointerException("serialize")` на пустой интерфейс-приёмник (`X/3nl`), нет `libwamsys.so`. Нативные строки `libwhatsapp.so` по-прежнему присутствуют (только наличие, побайтовый дифф невозможен): `WAMBeacon`, `no-enough-storage`, `wamt-o`, "buffer/rotated stream id", `wam-metadata`, `WAMMetadataPSIDProfile`, `WAMMetadataPrivateCredential`, `WAMPSIDProfileRotatePSID`, "invalid rotationInDays", `RTPS`, строки ключей private-stats из 2.3 (`default_ps_id`, `id_pre_metrics`, `id_ttl_daily/weekly/monthly/90_days`, `group_exit_experience_id`, `group_safety_check_id`), "beginning upload v2", `WAGAggregation`, строки учётных данных privatestats ("renewing", "401, no more endpoints", "Invalid signature received from server").

Изменено в 2.27.2.2 (подробности по месту): число классов событий 1008 → 1000 (2.2), заполнителей `wam_daily` 28 → 32 (11.2), ключи инициализации рантайма `enable_extra_logging` / `enable_aggregation` / `aggregation_config` больше не задаются из Java (4), схема `wam_daily` доходит до wire id 380 и 96 различных ключей Falco `sg_*` (11.4).

Не WAM, не путать (см. 17): Java-side shadow-логгер Falco (`C40099Hdc`, `FFLogger`), загрузчик крашей и логов с тегом `wam-event/<name>`, токены ACS для других проектов и слово `fieldstats`, используемое нативной статистикой звонков (`prepare_wa_call_fieldstats`).

Сигналы целостности клиента, которые путешествуют внутри WAM (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, атрибуты 6251 и 10255), описаны в [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) и здесь только упоминаются.

---

## 2. Модель событий

### 2.1 Класс события (`C0Fc`)

Каждое событие — это сгенерированный класс; конструктор — `super(code, samplingTuple, bufferChannel, psId)`, например `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| Член | Значение | Уровень |
|--------|---------|------|
| `code` | числовой id события (1158 для `wam_daily`, 460 `wam_login`, 462 `wam_call`, 854 `wam_message_send`) | found |
| `samplingRate` | `C036300x(a, b, c, flag)` хранится как `A02=a, A01=b, A00=b, A03=c`; сэмплер использует `A00 = b`. По умолчанию `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3, см. 2.2 | found |
| `psId` | `-1` = не приватное; иначе хэш ключа private-stats, см. 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | числовой id поля → значение (передаётся в native) / имя в snake_case → значение | found |
| `validate()` | список нарушений (`.nonnull` и похожие правила), см. 3.2 | found |
| `serialize(C3T8)` | тело — `throw new NullPointerException("serialize")`; сериализация происходит в native | found |
| `getFieldsMapForLogging()` / `writeFieldsForFalco(...)` / `getHasFalcoFieldWriter()` | дополнительные члены классов событий 2.27.2.2 (`X/0Ef`, `X/MpA`); существовали ли они в 2.26.41.6 — неизвестно | found (2.27.2.2) |

Поля используют боксированные типы Java (`Boolean`, `Integer`, `Long`, `Double`, `String`). Enum'ы и таймеры передаются как целые числа (выведено из сеттера атрибута, который принимает только null / String / Integer / Long / Double / Boolean). У `wam_daily` 218 числовых слотов и 205 именованных слотов (13 числовых слотов — только null), что совпадает с более ранним количеством в 2.26.35.8.

### 2.2 Каналы

| `bufferChannel` | События (разобранные) | Название (метки выведены; в Java — простые int) | Уровень |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (требует id private-stats, см. 2.3) | found |
| 3 | 8 | анонимный realtime private-stats, "RTPS" в нативных строках лога (метка выведена) | found / inferred |

Всего разобрано: 1008 классов событий с уникальными id (2.26.41.6). (Изменено в 2.27.2.2: `rg -l getEventNameForFalco smali*` возвращает 1000 файлов, 995 из которых определяют метод; разбивка по каналам заново не выводилась, поэтому счётчики 824 / 8 / 168 / 8 выше остаются данными 2.26.41.6, а дельта 1008 → 1000 — лишь изменение счёта, found для стороны 2.27.2.2.) Отображение передаётся в native без изменений (аргумент канала 0..3 в `jvidispatchIIIIIOO`). Любое другое значение вызывает `IllegalArgumentException("Unsupported channel type")`.

События REALTIME (идентификаторы): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

События channel 3: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01` отбрасывает событие channel-3, если его код не входит в два жёстко заданных массива (`AbstractC38512Gog.A00` — 3 id, `A01` — 5 id). Эти 8 id в точности совпадают с 8 событиями channel-3, так что в данной сборке проверка ничего не отбрасывает (выведено из наборов id). (2.27.2.2: по-прежнему верно, `X/GL3.A00` = 5164, 7312, 7352 и `A01` = 5712, 7956, 6160, 7350, 6158, разрешено по классам событий; те же восемь событий по-прежнему несут channel 3; found.)

### 2.3 Идентификаторы private-stats (`psId`)

| `psId` (int) | Строка ключа в нативном файле профиля | Ротация (дни) | События | Уровень |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | нет (не приватное) | – | 832 (regular + realtime) | found |
| `0` | `none` (глобальный атрибут буфера 6005 содержит строку `none`) | – | 94 (86 private + 8 channel 3) | found; отображение "none" — inferred |
| `113760892` | `default_ps_id` | никогда (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | никогда (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

Строки ключей и дни ротации прочитаны из восьми файлов `WAMMetadataPSIDProfile-*` (см. 6.3), количество событий — из классов событий. (2.27.2.2: все восемь строк ключей по-прежнему присутствуют в `libwhatsapp.so`; psId 56300709 `wam_ps_app_launch` и 37887164 `wam_clock_skew_difference_t` перечитаны в конструкторах событий; счётчики по psId заново не выводились. `wam_ps_app_launch` теперь сэмплируется `(1,200,1000)`, т. е. вес 200; found.)

### 2.4 Веса по каталогу

Эффективный вес схемы `A00` для события (событие сохраняется с вероятностью 1/weight, и вес сохраняется вместе с событием):

| Вес | События | Типичные представители |
|--------|--------|-----------------|
| 1 (всегда) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, все события на `DEFAULT_SAMPLING_RATE` (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

Вес — не переключатель функциональности: сервер может переопределить его для каждого события (8.2). Одно событие с константным весом сборки не попало ни в одну из групп. (Группы — каталог 2.26.41.6; выборочные проверки 2.27.2.2 согласуются: `wam_message_send` 5, `wam_ui_action_real_time` 10, `wam_call_stanza_receive` 1000, `wam_login` на `DEFAULT_SAMPLING_RATE`, `wam_sign_credential` вес 1; found. Размеры групп заново не пересчитывались.)

---

## 3. Конвейер логирования на Java

### 3.1 Путь отправки

`CNW` = `CNI(event, null, false)`: разрешает вес (8.1), прогоняет allowlist channel-3 (`A01`), затем выполняет runnable `X.1Fc` на исполнителе WAM (`C06600Fj.A01`):

| Шаг | Поведение | Уровень |
|------|-----------|------|
| Защёлка рантайма | `C06650Fo.A0K` (`CountDownLatch`) блокирует исполнителя, пока не инициализированы общие атрибуты ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| Валидация | `event.validate()` выполняется только для каналов 0 и 1 (не для класса валидационного события `C40251kT`). Каждое нарушение становится событием `wam_wam_validation_error_event` (id 5560) с кодом нарушившего правило события, случайным значением сессии и частями правил, объединёнными `;` | found |
| Режимы логгера (`A04`) | `3`: для кодов из заданного набора через рефлексию записывает `traceIdInt` (случайные 64 бита) в событие; `10`: для событий, проходящих `C06630Fm` (батч миграции Falco 1..16, не в deny-листе), записывает `dedupKey` (случайные 64 бита); `1` / `3`: дополнительно отправляет событие Falco (`_test$<name>` / `<name>_shadow`) | found |
| Диспетчеризация | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)` после проверки загрузки библиотеки | found |
| Триггер выгрузки логов | строковый AB-параметр **31314** содержит `"code:N;code:M"`; если `Random.nextInt(N)==0` для отправленного кода, репортеру крашей и логов отдаётся команда выгрузить логи устройства с тегом `wam-event/<falco name>`. Это выгружает логи, а не буфер WAM | found |

`dedup_key` и `trace_id_int` — поля схемы события (присутствуют в `wam_login`, `wam_app_launch`, `wam_message_send`); они случайны для каждого события и не являются идентификаторами пользователя (выведено из генератора).

### 3.2 Правила валидации

В `C0Fp` (`wam_daily`) поле `ai_widget_installed` всегда помечается как нарушение, потому что за ним не стоит никакого Java-члена (правило `daily .nonnull`), а `default_after_read_enabled` — когда соответствующий член равен null. Следствие (inferred): каждое ежедневное событие на канале 0 также порождает события валидации (id 5560). (2.27.2.2: `X/MpA.validate()` по-прежнему безусловно строит нарушение `.nonnull` для `ai_widget_installed` и для `default_after_read_enabled` при null; found.)

### 3.3 Триггеры flush и жизненного цикла

| Триггер | Вызов | Нативная операция | Уровень |
|---------|------|-----------|------|
| Обработчик соединения подключился | `C0A4.BvO` → `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| Подключение / отключение | `BvP`, `BvQ` → `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| Завершена обработка офлайн-сообщений (`XmppStateManager/offlineProcessComplete`, также очищает `C0A2.A07`) | `BvR` → `CXW(false)` только при AB-параметре **9654** | `jvidispatchIO(10, ctx)` (flush активных буферов) | found |
| Явный flush | `Bba()` → `CXW(true)`; `CXZ()` делает flush и ждёт до 2500 мс | `jvidispatchIO(10, ctx)` | found |
| Завершение звонка | `C24895Anr.A02` отправляет `WamCall`, затем `Bba()`, если звонок помечен флагом либо включён AB-параметр **16047** | flush | found |
| Повторная регистрация / удаление аккаунта | `C25100xS` ("RegistrationManager/reregister/rm-me") → `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

Аргумент состояния 0/1 отражает состояние XMPP-соединения, зеркалируемое в нативные транспорты (строка лога "wameta/transport/status - %d"). (2.27.2.2: flush при завершении офлайн-обработки по-прежнему гейтится AB-параметром 9654, `X/0RI.C5L`; ожидание `CXZ` 2500 мс по-прежнему `0x9c4` в `X/0RI`; found.) Значение 0 = «подключено» получено из отображения в callback, а не из нативного кода (inferred). Состояния `C0A2.A04`: 1 — подключение, 2 — подключено, 3 — отключено, 4 — остановлено; `A07` истинно с момента подключения до завершения обработки офлайн-сообщений, так что `A0N()` означает «подключено и ещё дорабатывает офлайн-сообщения».

### 3.4 JNI-поверхность

| Направление | Сигнатура | Назначение | Уровень |
|-----------|-----------|---------|------|
| Java → native | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | инициализация рантайма (лог "WAJContextInitWAMRuntime"), см. 4 | found |
| Java → native | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | логирование события | found |
| Java → native | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / варианты с int, long | установка общего атрибута (null, string, boolean, double, integer) | found |
| Java → native | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | состояние соединения / flush / reset | found |
| Java → native | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | результат credential IQ (все null при ошибке) | found |
| Native → Java | `jnidispatchIO(6, byte[])` | отправка одного обычного буфера как `w:stats` IQ, возвращает 1 при `result` | found |
| Native → Java | `jnidispatchIO(7, byte[32])` | отправка запроса учётных данных `privatestats` | found |

2.27.2.2: `JniBridge` по-прежнему содержит строки `privatestats` / `sign_credential` и `WamJniBridge/upload postponed` / `FieldStatsXmppImpl/error sending fieldstats IQ`; номера слотов выше там не перечитывались (остаётся прочтение 2.26.41.6).

---

## 4. Инициализация рантайма

`RunnableC29323CoA` case 33 (2.27.2.2: `X/Of3`) строит карту конфигурации и один раз вызывает нативную инициализацию. Путь — `<filesDir>/wam`.

| Ключ конфигурации | AB-параметр | Тип | Вероятное значение | Уровень |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | id платформы Android | found |
| `beacon_probability` | **6977** | int | вероятность для нативного статуса "beaconing" на событие (`WAMBeacon`) | found; значение — inferred |
| `storage_size` | **9822** (× 1024) | long | лимит хранения буферов (KiB → байты); native логирует "no-enough-storage" и отбрасывает события | found; единица — inferred |
| `buffer_timeout` | **12399** | int | таймер ротации буфера | found; значение — inferred |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | дросселирование выгрузки и список исключений | found; значение — inferred, формат неизвестен |
| `enable_extra_logging` | **14310** | bool | подробное нативное логирование | found (2.26.41.6); **изменено в 2.27.2.2: ключ больше не задаётся** (строка отсутствует во всех классах smali и в `libwhatsapp.so`; found, только отсутствие) |
| `enable_ps_upload_v2` | **15205** | bool (только при включении) | нативный лог "beginning upload v2 logic" на приватном транспорте | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (только при включении) / string | включает `WAGAggregation` с его правилами | found; формат неизвестен (2.26.41.6); **изменено в 2.27.2.2: ни один из ключей больше не задаётся из Java** (в smali нет совпадений строк, но `libwhatsapp.so` по-прежнему содержит обе строки ключей и `WAGAggregation`, так что native всё ещё ищет ключи и теперь не получает значения из Java; получающееся значение по умолчанию в native неизвестно) |

Тот же вызов получает объект `networkSession`, созданный `C25810yb`; его использование нативными HTTP-обёртками выведено логически. Значения по умолчанию для AB-параметров задаются сервером и не были разрешены.

2.27.2.2 (`X/Of3`, found): карта теперь содержит `platform_code`, `beacon_probability` (6977), `storage_size` (9822 x 1024), `buffer_timeout` (12399), `throttling_percentage` (9457), `throttling_exempt` (9456) и, только при включённом 15205, `enable_ps_upload_v2`; ключи, параметры и путь `<filesDir>/wam` в остальном без изменений. 12637 по-прежнему гейтит атрибут 15 в `X/OhJ`.

---

## 5. Общие (глобальные) атрибуты

Глобальные атрибуты записываются `RunnableC29340CoR` case 0 через `C06590Fi.CYl(value, attrId, channel)` с каналами 0..3. Один вспомогательный метод устанавливает все четыре канала сразу; другие устанавливают только 0 и 1. Поэтому приватные каналы (2, 3) получают уменьшенный набор.

| Attr id | Источник значения | Каналы | Уровень |
|---------|--------------|----------|------|
| 3 / 5 | MNC / MCC, разобранные из `TelephonyManager.getNetworkOperator()` (5 или 6 цифр, только GSM) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | код платформы `2` / код платформы `2` / константа `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (пропускается при AB-параметре **12637**) / версия приложения `2.26.41.6` (`2.27.2.2` в той сборке, `X/OhJ`) / `true` (флаг beta — inferred; аппаратно задан в этом beta-APK; в 2.27.2.2 по-прежнему `true`) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / строка устройства (не разрешена) | 0 1 | found |
| 655 / 689 / 2617 | метрики памяти и класса устройства (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found; имена — inferred |
| 4473 | ключ AB-конфигурации (`ab_key` из последнего ответа `<props>`, переустанавливается при каждом обновлении AB) | 0 1 | found |
| 5029 | список id экспозиции AB-экспериментов, объединённый запятыми (`BxP`); при AB-параметре **31830** — объединённая карта `ab-props` и `ab-private-abprop` | 0 1; также присутствует в приватном буфере (channel 2) | found |
| 6251 / 10255 | проверка подписи приложения / флаг установки через Play | 6251: 0 1 2 3; 10255: 0 1 | found, см. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | различные значения состояния приложения (12027 — boolean из объекта состояния аккаунта, 707 `primary_platform_name` только когда 12027 истинно, 13293 = AB-параметр **3664**, 15611 — константа WASafe (см. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)), 7335 `true` после выполнения init-хуков) | в основном 0 1; 13293 — все четыре | found; значения — inferred или unknown |
| 47 | время коммита, int32 секунды, добавляется native | все | found (файл буфера) |
| 6005 | значение id private-stats (строка UUID или `none`), добавляется native | приватные буферы | found (файл буфера) |
| 2795, 105 / 6833 | добавляется native, только обычные буферы / значение из `C21730rv`, только каналы 2 и 3 | 0 / 2 3 | found; значения неизвестны |

(2.27.2.2: атрибуты 3, 5, 11, 13, 15, 17, 21, 12027, 707 перечитаны в `X/OhJ`; остальная часть таблицы не перечитывалась.) Среди общих атрибутов, записываемых Java, нет номера телефона, JID или id аккаунта. Обычный транспорт связан с аккаунтом через аутентифицированное соединение, по которому он отправляется (inferred, см. 9).

---

## 6. Нативное хранение

Строки из `libwhatsapp.so` (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) и файлы установленного каталога данных 2.26.41.6 согласуются друг с другом.

### 6.1 Каталог `files/wam/`

| Файл | Содержимое | Уровень |
|------|-----------|------|
| `wamt-a-<channel>-0-<seq>` | активный буфер, 65 559 байт (выделен заранее, дополнен нулями); нативная строка `wamt-o` указывает на ротированные буферы (inferred) | found |
| `wam-metadata` | контейнер `MTD` версии 4 с счётчиками по каждому каналу; сохранённый следующий номер последовательности для канала 0 равен максимальному номеру среди файлов плюс один | found; структура — inferred |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | один профиль private-stats на хэш ключа (найдено 8 файлов) | found |
| `WAMMetadataPrivateCredential-<n>` | сохранённые учётные данные для приватного транспорта (`signed_credential`, ключ, config id; v2, ~120 байт) | found; структура — inferred |

Третье число в имени файла — id потока (лог "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"; в примере всегда `0`), последнее — номер последовательности буфера.

### 6.2 Структура файла буфера

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

Найдено для каждого байта со значением; поля с пометкой "?" неизвестны.

### 6.3 Профиль private-stats

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78–90 байт), структура прочитана из всех восьми файлов:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

Дни ротации, прочитанные из файлов: -1 (`default_ps_id`, `id_pre_metrics`), 1, 7, 30, 30, 30, 90 (см. 2.3). Нативные строки называют операции `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" и проверки повреждения (`invalid rotationInDays`). UUID — то, что попадает в глобальный атрибут 6005 приватных буферов. Управляется ли ротация локальным временем или сервером — неизвестно.

---

## 7. Wire-формат WAM

Подтверждено на реальных буферах: декодер, написанный по схеме тегов ниже, разобрал глобальные атрибуты и события двух буферов (обычного и приватного) без остатка.

### 7.1 Кодирование записи

Каждая запись — это `[tag][field id][payload]`.

| Часть | Кодирование | Уровень |
|------|------------|------|
| Младший полубайт тега | роль: `0` global, `1` маркер события, `2` поле; ИЛИ `0x04` последний в группе; ИЛИ `0x08` id поля — `u16 LE` вместо `u8` | found |
| Старший полубайт тега | тип значения: `0x00` null, `0x10` int 0, `0x20` int 1, `0x30` int8, `0x40` int16 LE, `0x50` int32 LE, `0x60` int64 LE, `0x70` float64 LE, `0x80` строка (длина u8), `0x90` строка (длина u16 LE), `0xA0` строка (длина u32 LE) | found для int 0/1, int8, int16, int32, строк u8 и u16 (все декодированы из буферов); остальные — inferred из схемы и энкодера Baileys |
| Целые числа, строки, порядок байт | наименьшая форма целого (0 и 1 живут в самом теге); строки UTF-8; little-endian повсюду (кодек stanza — big-endian) | found |

### 7.2 Маркер события

Маркер события — это роль `1` с id события в качестве id поля. Его значение — вес сэмплирования, хранится положительным в буферах: события с весом схемы 20 (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) несут 20, события с весом 1 несут 1 (found). Далее идут поля с ролью `2` (флаг последнего поля `0x04` не проверялся). Блок глобальных атрибутов (роль `0`) записывается при изменении атрибутов, поэтому глобальные атрибуты повторяются между событиями (время коммита 47 перезаписывается многократно, found).

Полезная нагрузка IQ составляет от 4 до 126 976 байт (9). То, что она равна буферу начиная со смещения 24 (с заголовка `WAM`), не показано кодом; это выведено из структуры и из того, что Baileys отправляет такой же заголовок (15).

---

## 8. Сэмплирование и веса по событиям

### 8.1 Разрешение (`C0Fg.A00`, упрощённо; 2.27.2.2: `X/0Ek.A00`, та же форма)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

(2.27.2.2: строки prefs `field-stats-events-sampling` и `app_launch_event_sampling_weight` и строки атрибутов `event_code` / `sampling_weight` по-прежнему присутствуют, последние — в `X/1o7`, `X/OYK` и других; обработчик `<props>` не был заново сведён к одному классу; found как строки.)

| Пункт | Значение | Уровень |
|------|-------|------|
| Локальные переопределения | файл prefs `field-stats-events-sampling` (ключ = код события) и `app_launch_event_sampling_weight` (событие 1094); вес 1 сохраняется всегда | found |
| Нативная защита | "wameta/logger event weight exceeds max, dropped"; лимит задан в native | found; значение неизвестно |
| Сэмплирование по звонку | `WamCall`: поле `logSampleRatio` (id 1120) события определяет вес, `new C036300x(i, i)` | found |

### 8.2 Доставка с сервера (ответ AB-props)

`C28894Cgv.CFS` обрабатывает результат AB-props (узел `<props>`). Каждый дочерний элемент `<prop>` — это либо конфигурационный параметр, либо запись сэмплирования события:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

Когда `hash` не пуст, prefs сэмплирования очищаются и перезаписываются из всех пар `event_code`/`sampling_weight`; запись 1094 также записывает `app_launch_event_sampling_weight` (и удаляет его при отсутствии). Таким образом сервер управляет весами по каждому событию, и веса возвращаются обратно вместе с каждым событием, чтобы сервер мог масштабировать счётчики (выведено из того, что поле путешествует вместе с событием; использование сервером неизвестно).

Таким образом сервер формирует WAM через AB-параметры, веса сэмплирования и приватные учётные данные; через сам IQ выгрузки ничего не передаётся (IQ получает только `result`).

---

## 9. Обычная выгрузка (`w:stats`)

Native вызывает `JniBridge.jnidispatchIO(6, bytes)`. Java строит и отправляет:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| Пункт | Значение | Уровень |
|------|-------|------|
| Транспорт | обычный аутентифицированный поток чата (`C10140Tq`), как любой IQ | found |
| `t`, границы, таймаут | `t` = текущие unix-секунды (добавляется только в диапазоне 1 577 865 600..4 102 473 600); нагрузка проверяется на 4..126 976 байт; таймаут IQ 32 000 мс (синхронное ожидание) | found |
| Успех | атрибут ответа `type == "result"` → учёт `C0VI.A02(len, 32)`, возврат 1 | found |
| Ошибка | иной тип или прерывание → лог "FieldStatsXmppImpl/error sending fieldstats IQ", возврат 0 (повторы решает native; существует "_WAMTransportManagerUploadFailedPermanently") | found |
| Отложено во время звонка | возврат 0 с логом "WamJniBridge/upload postponed", если активен звонок, если не включён AB-параметр **15507**, либо звонок групповой и включён AB-параметр **468** | found (поток декомпилятора, значение по умолчанию группового флага принято ложным) |
| Отложено во время офлайн-обработки | возврат 0, если `C0A2.A0N()` (подключено и офлайн-сообщения ещё не слиты) и включён AB-параметр **9654**; при отключённом 9654 IQ отправляется | found |
| Привязка к аккаунту / сжатие | в нагрузке нет id аккаунта, сервер видит аутентифицированную сессию; на пути Java сжатия нет | inferred / found |

(2.27.2.2: `JniBridge` по-прежнему проверяет AB-параметры 9654, 15507 и 468 на пути отложенной отправки; found.) Тот же параметр 9654 включает flush при `offlineProcessComplete` (3.3). В совокупности: при включённом 9654 выгрузки ждут, пока очередь офлайн-сообщений не опустеет, и в этот момент выполняется flush (выведено из двух точек вызова; время повтора после отложенной попытки — native и неизвестно).

---

## 10. Приватная выгрузка

Приватные каналы (2 и 3) не отправляются как `w:stats`. Нативный `WAMTransportPrivate` выгружает по отдельному HTTP-транспорту (`WCIHTTPImpl`) с анонимными учётными данными. Всё ниже получено из нативных строк лога и Java-обработчика учётных данных.

### 10.1 Запрос учётных данных

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| Часть | Детали | Уровень |
|------|--------|------|
| Отправитель | `JniBridge.jnidispatchIO(7, byte[32])`; код ошибки в трекере IQ — 239, таймаут 32 000 мс | found |
| Ответ (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`; три массива байт передаются в native через `jvidispatchIOOOO(4, ctx, ...)`; при ошибке или отсутствии ответа native получает null | found |
| Телеметрия | событие 2242 `wam_sign_credential` (обычный канал) со статусом 3 = ошибка, 1 = успех, и затраченным временем | found |
| Проверка и хранение | нативные строки "Invalid signature received from server", "fails validation" (клиент проверяет подпись); хранится в `WAMMetadataPrivateCredential-<n>`, обновляется при 401 ("send failed, renew credentials") | found |
| Схема | слепой запрос, подписанный ответ, публичный ключ ACS: анонимные учётные данные, поэтому учётные данные не связывают приватные выгрузки с аккаунтом | inferred |

Отдельный общий отправитель `C1N8` использует то же пространство имён с `<sign_credential version="2">` и `project_name` для других проектов ACS (prefs `acs_token_*`); это не путь WAM.

### 10.2 Выгрузка

| Пункт | Детали | Уровень |
|------|--------|------|
| Эндпоинты | нативные логи "url/received", "fetch_endpoints/custom_endpoints - got endpoints: %d", "invalid_ps_endpoint, ignoring"; в Java или в `libwhatsapp.so` нет литерала URL | found; источник списка неизвестен |
| Обработка ошибок и таймер | "try next endpoint", "have next credentials", "401, no more endpoints"; таймер транспорта ("timer/started - interval: %.1f seconds") запускается при "connection_ready", останавливается при "connection_unavailable" | found; интервал неизвестен |
| Приватный realtime | буферы на каждое событие: "create_buffer/realtime/buffer-created ... event id", "sendsingleeventimpl/realtime" | found |
| Заголовки, структура тела, сжатие | не видны | unknown |

Логгер Falco `C40099Hdc` в режиме 9 отбрасывает события с каналом 2 или 3 или с заданным `psId` из собственного пути и считает их как `wa:dropped_private_stats` (found), так что приватные события не дублируются в этот логгер (inferred).

---

## 11. `wam_daily` и периодические события

Событие id 1158, имя Falco `wam_daily`, канал 0, вес 1, 218 числовых / 205 именованных полей. Поля для root, эмулятора, кастомных ROM и mod-клиентов см. в [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); здесь зафиксирована только обвязка.

### 11.1 Планирование (found; перечитано в 2.27.2.2: класс будильника `X/Mkp`, jitter-параметр 5529, действия `DAILY_CRON` / `DAILY_CATCHUP_CRON` и pref `last_daily_cron` без изменений)

| Элемент | Детали |
|-------|--------|
| Будильник | `BEL.A01`: следующая локальная полночь + случайный джиттер `nextInt(AB-параметр 5529)` (единица конвертируется `C20D.A02`), действие `com.whatsapp.action.DAILY_CRON` |
| Догон | действие `com.whatsapp.action.DAILY_CATCHUP_CRON`, повтор каждые 15 минут, пока "last_daily_cron" не относится к сегодняшнему дню |
| Защита | пропускается с "too frequent", если cron уже выполнялся сегодня (pref `last_daily_cron`); все cron-ы пропускаются во время переноса чата; cron-ы, нуждающиеся в хранилище сообщений, пропускаются, если оно не готово |
| Исполнитель | перебирает набор DI `InterfaceC29983D2n` cron-ов (`Bo5`); `C28643Ccj` (тег `WamDailyEventDailyCron`) выполняется только когда `anonymousClass091.BS3()` (состояние аккаунта, значение не разрешено) |

### 11.2 Заполнение

`C28643Ccj.Bo5` создаёт `new C0Fp()`, вызывает `C4k(C0Fp)` на каждом заполнителе из набора DI (28 файлов определяют заполнитель `C4k(C0Fp)` в 2.26.41.6; **изменено в 2.27.2.2: 32 класса реализуют интерфейс заполнителя `X/P46` (`CGD(MpA)`), found**; `X/OWS` вызывает `CGD` у каждого, затем отправляет событие, а также, как и раньше, выпускает `wam_daily_permission` с AB-параметрами 25576 / 34207), затем `CNW(c0Fp)` со стандартным весом схемы. Заполнитель device-флагов в этой сборке представлен только smali (`smali_classes7/X/Cdt.smali`; декомпилятор на нём отказывает) и читает/пишет pref `last_daily_event` (2.27.2.2: pref читается в заполнителе `X/OXo`, который также выставляет root / custom-ROM / Plus на событии) (время по часам в мс), присваивая `time_delta_since_last_event`. Декомпилированная ветка изменяет delta только с 0 на 1, так что по этому полю не делается никаких утверждений о единице измерения или периодичности. `last_daily_event` — не планировщик (планировщик — будильник из 11.1).

Тот же cron отправляет Falco-only событие `wam_daily_permission` (сэмплируемое): статус разрешения на контакты, разрешение на галерею, предоставление разрешений на камеру / запись звука / грубое и точное местоположение, настройка уведомлений ОС, размеры адресной книги, опциональное количество тредов (AB-параметр **25576**) и `profile_photo_is_set` (AB-параметр **34207**), `os_version` (found).

### 11.3 Другие периодические события

Другие события запуска приложения и периодические события: 1094 `wam_app_launch` (вес переопределяется через `app_launch_event_sampling_weight`), 3300 `wam_ps_app_launch` (приватное, `id_pre_metrics`), 3178 `wam_clock_skew_difference_t` (приватное, `id_ttl_90_days`), семейство `*_daily` (5798 `wam_reaction_daily`, 3680 `wam_polls_daily_stats`; триггеры — inferred).

### 11.4 Обновление количества полей и блок миграции keystore `sg_*` (новое в 2.26.45.10 / повторно подтверждено в 2.26.47.6, обновлено до 2.27.2.2, found/unknown)

Количество 218/205 полей из §11 — это класс `C0BR` в его виде на 2.26.35.8. Два последующих повторных извлечения того же класса события (id 1158, Falco `wam_daily`, сэмплирование `(1,1,1,false)`, канал 0, psId -1 — всё без изменений) существенно увеличили схему:

| Версия APK | Класс | Wire-поля (`getFieldsMap()`) | Поля Falco (`getFieldsMapForFalco()`) | Новые wire-id по сравнению с предыдущей | Удалено |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, суперкласс `C0EN`) | 319 | 296 | 1 (365) | 0 |
| 2.26.48.10 / 2.26.49.6 | `X/YIT` (суперкласс `C0EX`) | не пересчитано (jadx оборачивает большинство wire put во вспомогательные методы) | 308 в 48.10; 307 литеральных put в 49.6 (другой метод, несопоставимо) | 48.10: 9 (370-378); 49.6: 379 (null wire, inferred) | 0 |
| 2.27.2.2 | `X/MpA` (`smali_classes12`, суперкласс `X/0Ef`) | не просуммировано; wire-литералы 264, 265, 267-365, 370-380 (112 id в 264-380) | 308 строковых ключей в `getFieldsMapForFalco()` | 1 (380, null wire, без имени Falco) | 0 |

(found для 2.27.2.2: smali-скан `X/MpA`, 308 `const-string` ключей в `getFieldsMapForFalco()`, wire-литералы id до 380; строка 48.10 / 49.6 взята из заметок `wam-daily` в research archive, не измерялась заново. Прежние строки: found — прямые диффы наборов id между каждой парой `research/<version>/field-catalog.json`, а в 2.26.47.6 — grep `linkedHashMap.put(` по полному дереву jadx: 319 wire put, 296 Falco put)

**Чисто разрешённые новые id:**

| wam_id | Имя Falco | Поле Java | Тип | Впервые замечено |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | неактивно начиная с 2.26.45.10 (см. ниже; в 2.27.2.2 по-прежнему осиротело: id 173 — null wire put, имя Falco — null put) |
| **378** | `proximity_score_backfill_state` | `A11` | Integer | 2.26.48.10 (условный Falco put, только если не null / не 0 / не (-1); привязка перепроверена в 2.27.2.2 как `0x17a` -> `A11`) |
| **380** | – | – | – | 2.27.2.2: null wire put через вспомогательный метод, без аналога Falco (found); смысл неизвестен. 370-377 — null wire put (48.10), 379 — тоже (inferred в 49.6, перечитано в 2.27.2.2) |

**id 267/268 — отдельная мёртвая wire-пара, не часть блока `sg_*` (found).** Два из 100 новых id в 2.26.45.10 попадают между «чисто разрешённой» парой (264-265) и блоком `sg_*` (269-364) и не относятся ни к одной: `wam_id` 267 и 268 — только wire (`falco_name: null`, без поля Java) и объединены собственными инструментами каталогизации research archive в отдельную группу из 4 id/2 имён с неоднозначным соответствием вместе с ранее недокументированными id **207** и **208** — кандидаты на имена Falco: `webc_contacts_table_size` и `webc_filtered_contacts_size` (2 имени на 4 id, та же форма неустранимой неоднозначности, что и разрыв 97-против-92 в блоке `sg_*`, но отдельная группа без общего ключа с подсистемой миграции keystore). Сведение цифры «100 новых id» из таблицы: 264-265 (2, разрешены) + 267-268 (2, эта мёртвая wire-пара) + 269-364 (96, блок `sg_*` ниже) = 100.

**Блок миграции keystore `sg_*` (id 269-364, found):** оставшиеся 96 новых wire-id в 2.26.45.10 образуют блок телеметрии с префиксом `sg_*` для подсистемы миграции безопасных учётных данных / Android Keystore: счётчики присутствия/состояния миграции для учётных данных `auth_token`/`package_key`/`request_token`/`sciek` (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`), счётчики сбоев операций keystore по интервалам, счётчики отложенной отправки миграции и показатели инвентаря/снимка состояния `sg_credential_*` (например, `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). Все 96 id и все 91 имя Falco `sg_*` по отдельности присутствуют в исходном коде (found; «91» — счёт 2.26.45.10 / 47.6 — в 2.27.2.2 простой скан `getFieldsMapForFalco()` в `X/MpA` даёт 96 различных ключей `sg_*`, те же 96, что и счёт 48.10, так что разрыв в 5 имён ниже этим методом не воспроизводится; found); блок идентичен байт-в-байт между 2.26.45.10 и 2.26.47.6, то есть не изменился за этот интервал (found). В 2.27.2.2 wire id 269-364 по-прежнему все присутствуют (found).

**Выделение id 173 / `show_meta_ai_button_setting` (found, по межверсионному соответствию):** в 2.26.35.8 это была чистая пара (`wam_id 173` ↔ поле Java `A0h`). Начиная с 2.26.45.10 `A0h` переназначено на wam_id 172 (`secret_code_active`), оставляя id 173 и имя `show_meta_ai_button_setting` незаполненными (неактивны, но не удалены) в той же области исходного кода, что и новый блок `sg_*` — восстановлены как подтверждённая пара по межверсионному соответствию, а не по какой-либо ссылке внутри класса.

**Неразрешено: соответствие 97-против-92 id/имён внутри блока `sg_*`.** После вычитания выделения id 173 опорный ряд составляет **96 новых последовательных wire-id (269-364, порядок объявления/выделения) против 91 нового имени Falco `sg_*` (строгий алфавитный порядок)** — разрыв в 5, выведенный независимо повторно на 2.26.47.6 из чистого полного декомпиляции jadx (что исключает метод пересборки одного класса в 2.26.45.10 как причину). Эти два порядка не имеют общего ключа внутри `LX/0Tk;` или его суперкласса `C0EN` (прочитан полностью на 2.26.47.6: только `code`/`samplingRate`/`bufferChannel`/`psId` и четыре абстрактных метода map/serialize, никакой таблицы соответствия id полей) — позиционное сопоставление здесь методологически несостоятельно. Это совпадает с уже существующим в этом классе паттерном мёртвых wire-id (id 49, 64 и ряд из 14 id — каждый только wire без соответствия Falco), так что наиболее вероятное объяснение — что 5 из 96 id диапазона `sg_*` являются только wire — **но какие именно 5, неизвестно**, и это невосстановимо из данного класса или его суперкласса. Разрешение вопроса требует либо более широкой декомпиляции класса (если такой есть), владеющего метаданными id полей где-либо ещё в приложении, либо перехваченной «живой» wire-нагрузки `WamDaily`, сопоставленной с её собственной Falco-нагрузкой для того же экземпляра события — оба варианта выходят за рамки данного статического прохода по одному событию. (2.27.2.2: по-прежнему не решено; у `X/MpA` нет таблицы id/имён, а суперкласс `X/0Ef` несёт лишь четыре поля метаданных и абстрактные методы map. Какой wire id несёт какое имя `sg_*`, остаётся неизвестным, а при 96 ключах `sg_*` против 96 wire id гипотеза «только wire» выше не поддерживается и самим счётом (inferred); unknown.)

Перечитанные привязки 2.27.2.2 (found): 60 / 61 / 38 -> `A0V` / `A0W` / `A0X` (`is_rooted`, `is_using_custom_rom`, `is_whatsapp_plus_user`), 264 -> `A1b`, 265 -> `A0a`, 365 -> `A0Q`, 172 -> `A0i`, 378 -> `A11`; детектор root `X/00P.A0H`, детектор custom-ROM `X/00P.A0D`, заполнитель `X/OXo`. Сэмплирование `(1,1,1,false)`, канал 0, psId -1 без изменений. Порядок правил детекторов заново не диффился.

Источники: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`, `research/2.26.35.8/{analysis.md,field-catalog.json}`, `research/2.26.45.10/{notes.md,field-catalog.json}`, `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. Обработка приватности

| Аспект | Вывод | Уровень |
|--------|---------|------|
| Устойчивые id в батчах | в общих атрибутах, записываемых Java, нет JID или номера телефона; `dedup_key` и `trace_id_int` случайны для каждого события; обычный канал аутентифицирован потоком, по которому он передаётся | found / inferred |
| Идентификаторы private-stats | UUID на каждый ключ в `WAMMetadataPSIDProfile-*`, глобальный атрибут 6005 в приватных буферах; ротация 1, 7, 30, 90 дней либо никогда | found |
| Анонимные учётные данные | слепой токен, подписанный сервером для приватных выгрузок (10.1) | found; отсутствие связываемости — inferred |
| Хэшированные и обычные идентификаторы | существуют поля с хэшированными id (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`; функция хэширования не прослежена); также существуют строки типа JID (`reported_jid`, `e2e_sender_jid`; хэширование перед логированием не прослежено) | found (имена), unknown |
| Сброс | удаление аккаунта и повторная регистрация вызывают нативный сброс (`jvidispatchIO(12)`); сброс профилей PSID этим вызовом не показан | found / unknown |
| Отказ пользователя | не найдено ни настройки, ни строки, ни флага, отключающего WAM; единственная похожая на согласие строка в ресурсах касается диагностики поддержки. Настройка может существовать в путях кода, которые не были просмотрены | unknown |
| Контроль сервером | веса по событиям (8.2), AB-параметры (13), конфигурация `throttling_*` и `beacon_probability` (4); алгоритмы — native | found; unknown |

---

## 13. Feature-флаги (AB-параметры, прочитанные в рассмотренных выше путях кода)

| Параметр | Тип | Контролирует |
|------|------|----------|
| **9654** | bool | flush при завершении офлайн-обработки (3.3); выгрузка откладывается во время слития офлайн-сообщений (9) |
| **15507** / **468** / **16047** | bool | выгрузка не откладывается во время звонка / во время группового звонка / flush после событий звонка |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | смешанный | ключи конфигурации инициализации рантайма (раздел 4); в 2.27.2.2 код инициализации (`X/Of3`) по-прежнему читает только 6977, 9822, 12399, 9457, 9456 и 15205; 14310, 11981 и 11982 больше не питают ключ конфигурации (found) |
| **31314** | string | `"code:N;..."` частота триггера выгрузки логов по коду события |
| **5529** | int | джиттер ежедневного cron |
| **12637** | bool | пропускает атрибуты версии ОС, производителя и спутниковые (15, 287, 21, 12027, 707) |
| **31830** / **25576** / **34207** | bool | объединённый приватный список AB в атрибуте 5029 / опциональные поля `wam_daily_permission` |
| **34494..34507, 35169, 35170** | – | массив в `AbstractC38513Goh.A01` (16 id, столько же, сколько батчей миграции Falco 1..16); использование — inferred |

Перепроверка 2.27.2.2 (found как константы в названных классах): 9654 (`X/0RI`, `JniBridge`), 15507 и 468 (`JniBridge`), 5529 (`X/Mkp`), 12637 (`X/OhJ`), 31830 (`X/MKh`), 25576 и 34207 (`X/OWS`), 16047 и 31314 — зарегистрированные AB-параметры (`X/09c` содержит 31314); места их чтения (flush при завершении звонка, триггер выгрузки логов) заново не искались, а массив из 16 id `34494..35170` не перепроверялся. Все значения назначаются сервером; значения по умолчанию не были разрешены.

---

## 14. Заметные семейства событий

Имена — это имена Falco; id и каналы — из классов событий. Списки полей — это именованные поля `getFieldsMapForFalco()`. (2.27.2.2: id, канал и вес перечитаны в конструкторах для 854, 460, 2242, 5504, 2098, 2582 (все без изменений); списки полей ниже — прочтение 2.26.41.6 и заново не извлекались.)

### 14.1 Сообщения

| Событие | id | Канал / вес | Заметные поля |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 полей: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`, поля эфемерности, редактирования/отзыва, бота и приватного AI |
| `wam_message_receive` | 450 | 0 / 20 | 58 полей: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`, поля стикеров и контактной карточки |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | private (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 Звонки

`WamCall` (id 462, канал 0) создаётся из нативной статистики (`ConvertFieldStats`, "can not construct com/whatsapp/fieldstats/events/WamCall") и содержит примерно 1700 именованных полей (1716 мест вызова `put` в карте Falco). `WamJoinableCall` — id 2572. Сэмплирование — `logSampleRatio` (поле 1120), событие сбрасывается (flush) при завершении звонка (3.3). Другие события звонков: 2582 `wam_call_stanza_receive` (вес 1000), 3452 `wam_call_critical_events`, 4568 `wam_call_user_journey`. Сама сигнализация звонков описана в [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md).

### 14.3 Логин и регистрация

| Событие | id | Поля |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 слотов); см. [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | тайминги инициализации (`contacts_sync_t`, `groups_init_t`, `total_t`); 30 полей, включая `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`, поля фото профиля и разрешений |
| `wam_account_encryption_attestation` | 8164 | название предполагает результат аттестации (inferred); см. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 Спам, жалобы, блокировка

Потоки описаны в [WA_REPORTING.md](WA_REPORTING.md) и [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) (`wam_wfacp_ban_action`, id 5028); сторона WAM:

| Событие | id | Канал | Поля |
|-------|----|------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | варианты на стороне отправителя |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | причины блокировки бизнес-шаблонов |

### 14.5 Эксперименты

`wam_wefr_client_exposure` (id 5504, realtime) логирует экспозицию с `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily`. Содержит поле LID пользователя (found; использование сервером неизвестно). `wam_ui_action_real_time` (2098, вес 10) содержит только `chatd_internet_connectivity` и `dedup_key`.

---

## 15. Baileys (`baron-baileys-v2`, сравнение с его исходным кодом)

Baileys отправляет буферы WAM тем же IQ, что и Android-клиент.

| Аспект | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | Android 2.26.41.6 | Уровень |
|--------|--------------------------------------------------------|-------------------|------|
| Stanza выгрузки | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | то же | found both |
| Заголовок | `"WAM"`, байт версии 5, байт 4 = `1`, `u16 BE` последовательность в позиции 5, канал `0` в позиции 7 | `"WAM"`, версия 5, байт 4 = `0`, `u16 LE` последовательность в позиции 29, канал в позиции 31 (в файле с контейнером `WMT` перед ним) | found both |
| Кодирование значений | `0/1` в теге, int8, int16/int32 LE, float64 LE, строки с длиной u8/u16 LE/u32 LE, флаг широкого id `0x08` | те же биты | found both |
| Вес события | записывается как `-weight` | хранится положительным в файлах буфера | found both |
| Каналы, flush | только обычный; flush каждые 30 с и после логина, ошибки только логируются | 0..3; нативная ротация и транспорты | found |

Различие в порядке байт последовательности и знаке веса не доказывает ошибку в рамках этого отчёта: файлы Android на диске не обязаны совпадать с байтами, которые выгружает нативный транспорт, а парсер сервера не наблюдался. Ничто в рассмотренных здесь путях кода чата не ожидает состояния WAM; реагирует ли сервер на отсутствующую или нестандартную выгрузку — неизвестно (19).

---

## 16. Случаи ошибок

| Симптом | Причина | Решение / примечание |
|---------|-------|------------|
| Событие отсутствует в буферах | неудачный бросок веса (1-из-N), allowlist channel-3, лимит хранения, нативное "weight exceeds max", "have to drop event" | проверить вес 2.4 и AB-параметры 8.2, 4 |
| Ежедневное событие порождает события валидации | правило `ai_widget_installed` нарушается для каждого `wam_daily` (3.2) | ожидаемо в этой сборке |
| "WamJniBridge/upload postponed" | активен звонок без 15507 / 468, либо офлайн-очередь ещё сливается при 9654 | временно; native повторяет попытку (inferred) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | ошибка IQ, таймаут (32 с) или прерывание | путь нативного повтора / постоянного отказа |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | порядок жизненного цикла native | Java ждёт на `A0K`; завершение — нативное состояние |
| Приватная выгрузка завершается ошибкой с 401 | учётные данные отклонены | обновить через IQ `privatestats` (10.1) |

---

## 17. Ключевые различия

| Пара | Отличие |
|------|------------|
| WAM против Falco | события WAM проходят через нативный рантайм и буферы; Java-логгер Falco (`C40099Hdc`, `FFLogger`) — параллельный путь, использующий те же классы событий по имени Falco. Батч миграции Falco 1..16 задаётся на событие (`internalFalcoMigrationBatchNumber`) |
| Вес события против feature-флага | вес = сэмплирование 1-из-N и множитель, отправляемый вместе с событием; флаги только управляют поведением транспорта |
| Обычная против приватной выгрузки | обычная = IQ `w:stats` в потоке чата; приватная = отдельный HTTP-транспорт со слепыми учётными данными |
| `psId` против глобального атрибута 6005 | `psId` — статический хэш ключа на классе события; 6005 — ротирующийся UUID, записываемый native в приватные буферы |
| id поля против id глобального атрибута | числовые пространства перекрываются (47 — глобальный атрибут; поле 47 события отличается); роль в теге устраняет неоднозначность |
| `wam-event/<name>` против выгрузки WAM | первое выгружает логи устройства через репортер крашей, второе выгружает буферы метрик |
| Буфер на диске против wire-нагрузки | у файла есть контейнер `WMT` и дополнение; структура нагрузки IQ — inferred |

---

## 18. Полный поток

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. Неизвестное

| Вопрос | Почему неизвестно |
|----------|-------------|
| Точные байты полезной нагрузки выгрузки в сравнении с файлом буфера | нативный транспорт не дизассемблирован; видны только границы IQ |
| Сжатие и структура заголовка приватных выгрузок, источник списка эндпоинтов | нет литерала в Java или строках; нативный HTTP-путь не прослежен |
| Интервал нативной ротации, график повторов, максимум веса, правила отброса, алгоритм beaconing | нативный код урезан (stripped), для используемой здесь крупной библиотеки нет декомпилятора |
| Значение атрибутов 495, 6833, 2795, 105 и нескольких флаговых атрибутов; поля `WMT` в смещениях 8, 16, 20; поля `MTD` | источники не разрешены, видны только значения |
| Зависит ли какое-либо поведение сервера от отсутствующего или нестандартного WAM | сторона сервера |
| Хэширование полей `*_jid`; наличие пользовательского отказа (opt-out) | не прослежено по каждому событию / не найдено (отсутствие не является доказательством) |
| Время нативных повторов, триггер ротации PSID (локальное время клиента или команда сервера), значения AB-параметров по умолчанию | нативная логика не прослежена; значения по умолчанию приходят из конфигурации сервера |
| Триггер ежедневных cron-ов, кроме `wam_daily` | прочитаны только реестр cron-ов и cron `wam_daily` |
| Какой wam_id соответствует какому имени Falco `sg_*` для 5 из 96 новых id блока миграции keystore (269-364) в `wam_daily`, по состоянию на 2.26.47.6 (§11.4; в 2.27.2.2 соответствие по-прежнему неизвестно, а счёты id и имён оба равны 96) | 96 wire-id против 91 имени `sg_*`, два независимых порядка без общего ключа в `LX/0Tk;` или его суперклассе `C0EN`; требует более широкой декомпиляции либо сопоставления «живой» wire- и Falco-нагрузки |
| Какому из `wam_id` 207, 208, 267, 268 соответствует `webc_contacts_table_size` или `webc_filtered_contacts_size` в `wam_daily` (§11.4) | 4 id только wire, только 2 кандидатных имени Falco, без общего ключа; та же форма неустранимой неоднозначности, что и в блоке `sg_*`, но отдельная группа |
</content>
