<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# WhatsApp In-App Browser Scripts — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** JavaScript-ассеты `iabjs_*`, которые WhatsApp Android внедряет во встроенный браузер (WebView): состав по сборкам, поведение каждого скрипта, единый JS-мост и его nonce, нативные классы-инжекторы и потребители, детекция форм входа и платёжных полей, телеметрия, обработка URL и origin, свойства безопасности и открытые вопросы

---

## 1. Обзор

Когда пользователь нажимает ссылку в чате, WhatsApp может открыть её во встроенном WebView вместо браузера ОС. У WebView с обычной страницей нет канала обратно к приложению-хосту, поэтому WhatsApp поставляет собственный JavaScript как сырые ресурсы (`res/raw/iabjs_*`, без расширения файла) и внедряет его в страницу. Скрипты добавляют три вещи: мост сообщений от страницы к нативному коду, хуки автозаполнения / credential-manager (формы входа, платёжные поля, OTP, язык) и телеметрию загрузки страницы. Такое же семейство есть для iOS (`window.webkit.messageHandlers`); здесь анализировалась только Android-сторона.

| Пункт | Значение | Уровень |
|-------|----------|---------|
| Ассеты | 16 сырых ресурсов `iabjs_*` в consumer 2.27.2.2, 11 в Business 2.27.2.2 | `found` |
| Business против consumer | Все 11 файлов Business побайтово идентичны копиям consumer (`cmp`); 5 файлов автозаполнения только в consumer | `found` |
| Стиль скриптов | Минифицированы, идентификаторы не переименованы (читаемые английские имена); `//# sourceURL=iabjs://<name>` дописывается нативным кодом при внедрении и отсутствует в сыром ресурсе | `found` |
| Транспорт | Один единый объект моста `iabjs_unified_bridge` (JSON `{method, payload, nonce}`) плюс один устаревший объект `addJavascriptInterface` для логгера производительности | `found` |
| Точка входа на стороне страницы | `window.__call_iabjs_unified_bridge(method, nonce, payload)` и `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Аутентификация вызовов | Nonce для каждой страницы сверяется на нативной стороне; несовпадение записывается как `invalid_nonce` и отбрасывается | `found` |
| Activity-хосты | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Тестирование в рантайме | Нет. WebView не загружался, трафик не перехватывался; всё это статическое чтение сырых ассетов и smali | н/д |

Ключевые моменты:

- Канал от страницы к нативному коду несёт структурные метаданные и сигналы событий (найденные типы полей, события focus/submit, тайминги). Два исключения несут данные: `iabjs_autofill_payment_detection` отправляет значения классифицированных полей карты при submit формы (§6.3), а `iabjs_autofill_form_detection` отправляет id полей и теги `autocomplete` (§6.2).
- Трафик от нативного кода к странице — это внедряемый код (`evaluateJavascript`) плюс вызовы глобальных функций, которые определяют скрипты (`window.__autofillFillFields`, `window._AutofillCallbackHandler`); скрипты-function-expression (`otp_autofill`, `global_privacy_control`) получают аргумент от нативного кода.
- 19 из 35 имён `sourceURL=iabjs://` в smali не имеют сырого тела в APK (§8); их поведение неизвестно и не должно выводиться из имён.

Связанные отчёты: краткая сводка по iabjs и политика хоста `SecureWebView` отдельного WebView WhatsApp Flows находятся в `WA_SERVER_DRIVEN_UI.md` (§5.3 и разделы о мосте Flows); этот отчёт — полное описание и заменяет таблицу iabjs оттуда для 2.27.2.2. Настройки WebView на устройстве перечислены в `WA_LOCAL_STORAGE.md`. Bloks-действие `bk.fx.action.OpenURLInIAB` (§3 `WA_SERVER_DRIVEN_UI.md`) — серверно управляемый маршрут в тот же встроенный браузер.

---

## 2. Состав и история версий

Размеры указаны в байтах сырого ресурса. Версии свидетельств: 2.26.34.4 (исходное исследование research archive), 2.26.49.6 (повторная проверка), 2.27.2.2 (деревья apktool consumer и Business, файлы прочитаны здесь).

| Script (`iabjs_` prefix) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business | Уровень |
|--------------------------|-----------|-----------|-------------------|-------------------|---------|
| `iabjs_bridge_init` (file `iabjs_iabjs_bridge_init`) | 433 | changed | 1349 | present | `found` |
| `iabjs_register_proxy` | 201 | present | 208 | present | `found` |
| `iabjs_request_idle_callback` | 219 | present | 377 | present | `found` |
| `detect_login_forms` | 14862 | changed | 17267 | present | `found` |
| `navigation_performance_logger_android` | 18893 | changed | 21828 | present | `found` |
| `navigation_timing_logger_new` | 2089 | changed | 2646 | present | `found` |
| `contentful_paint_logger` | 2529 | changed | 3437 | present | `found` |
| `web_vital_reporter` | 561 | changed | 1427 | present | `found` |
| `theme_color` | 569 | changed | 1652 | present | `found` |
| `autofill_form_detection` | 1087 | changed | 1107 | absent | `found` |
| `autofill_form_fill` | 453 | changed | 473 | absent | `found` |
| `autofill_execute_callback` | n/a | new | 89 | absent | `found` |
| `autofill_language_detect` | n/a | new | 778 | absent | `found` |
| `autofill_payment_detection` | n/a | new | 2328 | absent | `found` |
| `otp_autofill` | n/a | new | 282 | present | `found` |
| `global_privacy_control` | n/a | n/a | 236 | present | `found` |

- 2.26.34.4: 11 скриптов, побайтово идентичны между consumer 2.26.34.4 и Business 2.26.33.74 (`found`, `diff`).
- 2.26.49.6: 15 consumer / 10 Business; 10 общих были идентичны; 4 новых скрипта consumer (`found`, повторная проверка research archive, здесь не перечитывалась).
- 2.27.2.2: 16 consumer / 11 Business. Единственное добавление — `global_privacy_control`; Business содержит его и `otp_autofill`, поэтому набор только для consumer — это пять скриптов автозаполнения (`found`, `ls` + `cmp`).
- Изменения размеров по столбцам для 34.4 → 2.27.2.2 означают, что каждый более старый скрипт был переписан минимум один раз; исходные копии 34.4 в research archive (`research/2.26.34.4/`) поэтому не являются текущим кодом.

---

## 3. Единый мост

### 3.1 Сторона страницы (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Элемент | Поведение |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | Присваивается литерал `"%s"` в сыром ресурсе; нативный код подставляет nonce страницы перед внедрением |
| `window.__iabjs.documentId` | Объект пространства имён создаётся, если отсутствует; `documentId` — `crypto.randomUUID()`, если доступен, иначе запасной вариант на `Math.random()` в форме v4 |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | Если `window.iabjs_unified_bridge` существует: `postMessage(JSON.stringify({method, payload, nonce}))`, возвращает true. Иначе переходит на `window.webkit.messageHandlers[method].postMessage(payload)` (путь iOS, без nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | То же, но сначала добавляет `documentId` в payload, если это не массив-объект |

Какие скрипты используют tagged-вызов (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Без tag: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Каталог каналов (от страницы к нативному коду)

| Method / handler name | Механизм | Скрипт | Payload | Уровень |
|-----------------------|----------|--------|---------|---------|
| `iabjs_register_proxy` | unified bridge (tagged) | `iabjs_register_proxy` | `{}` (+ `documentId`); защищён проверкой наличия `__call_iabjs_unified_bridge` и nonce | `found` |
| `iabjs_idle_callback` | unified bridge | `iabjs_request_idle_callback` | `{}`; пропускается в iframe; `requestIdleCallback` (timeout 2000 ms) или `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | unified bridge | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | iOS `messageHandlers` | `detect_login_forms` (iOS) | те же события | `found` (скрипт), потребителя на Android нет |
| `requestAutoFill` | unified bridge | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | unified bridge | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | unified bridge | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | см. §6.2, 6.3 | `found` |
| `languageDetermined` | unified bridge или iOS-обработчик с тем же именем | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | unified bridge (tagged) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | unified bridge (tagged), условие `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | объект `addJavascriptInterface`, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | JSON-телеметрия (§7) | `found` |
| none (console only) | префикс `console.log` `FBNav...` | `web_vital_reporter`, остальное в `navigation_timing_logger_new` | н/д | `found` |

### 3.3 От нативного кода к странице

| Скрипт | Форма | Как нативный код его запускает | Уровень |
|--------|-------|--------------------------------|---------|
| `theme_color` | Вычисляется в значение | `evaluateJavascript(source, callback)` читает обратно `#RRGGBB` (по умолчанию `#FFFFFF`; диапазон альфа в rgba проверяется) | `found` (инжектор 2.26.34.4 `C43851K1q`; скрипт перечитан в 2.27.2.2) |
| `autofill_form_fill` | Один раз определяет `window.__autofillFillFields(fields)` | Нативный код вызывает её с `[{k,v}]`; каждый `v` попадает в первый элемент `[autocomplete*="<k>"]`, затем синтетические события `input` и `change` | `found` |
| `otp_autofill` | Function expression `(function(otp){...})` | Нативный код применяет её к строке OTP; фокусирует `input[autocomplete="one-time-code"]`, задаёт value, отправляет `input` и `change` | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")`, если обработчик определён | Три слота шаблона подставляются нативным кодом; семантика слотов не прослежена | `found` (скрипт), слоты `unknown` |
| `global_privacy_control` | Function expression `(function(enabled){...})` | Определяет неперезаписываемое, неконфигурируемое `navigator.globalPrivacyControl = enabled`, если оно уже не `true` и не равно `enabled`; ошибки проглатываются | `found` |

У `autofill_form_fill` и `otp_autofill` нет собственной проверки origin: допустимой целью является всё, что содержит собственный DOM страницы (`found`, текст скрипта).

---

## 4. Нативная сторона (id классов 2.27.2.2)

Id меняются в каждой сборке; переносятся только строки и поведение. Ниже id 2.27.2.2, найденные в `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` и `com/whatsapp/iab/`.

| Роль | Класс (2.27.2.2) | Свидетельство | Уровень |
|------|------------------|---------------|---------|
| Регистрирует слушатель моста | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` и `removeWebMessageListener` через границу support-библиотеки | `found` |
| Удаляет устаревший интерфейс | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Устаревшая регистрация, внедрение bridge-init и register-proxy, создание nonce | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` и `iabjs_register_proxy`; nonce строится из `W09.A00()` (`UUID.randomUUID()` внутри разрешения StrictMode на чтение с диска) `.toString()`; путь ошибки `nonceScriptString_is_null` | `found` |
| Диспетчер сообщений моста | `X/TRM` | Разбирает JSON, читает `nonce` через `optString`, null-safe сравнение с сохранённым полем `A07`; при совпадении и непустом `A07` затем `method` (`getString`) и `payload` (`getJSONObject`); иначе аннотирует `invalid_nonce` | `found` |
| Потребитель idle callback | `X/TI0` | литерал `iabjs_idle_callback` | `found` |
| Объект интерфейса производительности | `X/TIq` (создаётся `X/UGB` case `0x14`, передаётся через `X/Sy7` поле `A06` в `X/Rxm`) | методы `@JavascriptInterface` `enableLoafReporting()` и `enableSubresourceLogging()` возвращают константу 0 | `found` |
| Регистрация интерфейса производительности | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| Регистрация `IABAPMJSHandler` | `com/whatsapp/iab/IABWebCoreActivity` | строка обработчика присутствует | `found` |
| Инжектор `global_privacy_control` | `X/UGF` | читает сырой ресурс, оборачивает как `(` + arg + `)`, дописывает `sourceURL=iabjs://global_privacy_control`, регистрирует через `X/TKL.A01` с набором origin `{"*"}` (`Collections.singleton`) | `found` |
| Ссылка на ресурс `otp_autofill` | `X/LmI` | ссылка на raw id | `found` |
| Ссылка на `autofill_execute_callback`; строки `requestAutoFill` / `formSubmitted` | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | строки присутствуют; обработка не читалась | `found` (строки), обработка `unknown` |

Более ранние сборки (id классов, 2.26.34.4, `found`): инжектор `C43125Jkh` (читает сырой ресурс, дописывает `sourceURL`, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (сравнение строк по `iabjs_register_proxy`), `C46260L4s` (idle callback), `C43851K1q` (цвет темы). В 2.26.49.6 код моста переехал в `smali_classes11/X/Lbb`, `MFB`, `Ma9` (`found`, research archive). В consumer-сборке 2.26.41.6 эквивалентами диспетчера были `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` (`found`, `WA_SERVER_DRIVEN_UI.md`, где дополнительно описана регистрация в изолированном JS-мире `iab_js`, когда это позволяет support-библиотека; имя этого мира в 2.27.2.2 не перечитывалось, поэтому оно сохранено как `found` только для 2.26.41.6).

Строки без нативного попадания во всём `smali*` (2.27.2.2): `ucmLoginFormsLogger` (обработчик iOS, ожидаемо), `ContentfulPaintLogger` (скрипт также ограничен iOS). `found` (`rg`, отсутствие означает лишь отсутствие литерала).

### 4.1 Поток внедрения (2.27.2.2)

| Шаг | Что происходит | Уровень |
|-----|----------------|---------|
| 1 | Нативный код строит nonce (случайная строка UUID) и подставляет его в `"%s"` скрипта `iabjs_bridge_init` (место подстановки не прослежено) | `found` создание, `unknown` подстановка |
| 2 | `bridge_init` внедряется с `sourceURL=iabjs://iabjs_bridge_init`; определяет `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` | `found` |
| 3 | Объект моста `iabjs_unified_bridge` регистрируется через `addWebMessageListener` (предпочтительно) или `addJavascriptInterface` (запасной вариант) | `found` |
| 4 | `iabjs_register_proxy` отправляет `iabjs_register_proxy` (tagged, `{}`); `X/TRM` сравнивает имя метода | `found` |
| 5 | Функциональные скрипты внедряются со своим `sourceURL`; JS страницы и нативный код обмениваются событиями, как в §3 | `found` |

---

## 5. Свойства безопасности

| Свойство | Наблюдение | Уровень |
|----------|------------|---------|
| Аутентификация страница → нативный код | Nonce в каждом конверте unified bridge, сверяется в `X/TRM`; неверный nonce отбрасывается и аннотируется `invalid_nonce` | `found` |
| Источник nonce | Случайный UUID (`UUID.randomUUID()` в `X/W09`) для каждого внедрения на страницу | `found` (создание), стойкость как неугадываемого секрета `inferred` |
| Доступность nonce | Nonce — JS-глобал (`window.__iabjs_unified_bridge_nonce`), читаемый любым скриптом в том же JS-мире; изолирован ли мир моста от собственных скриптов страницы в 2.27.2.2, не перечитывалось | `inferred` / `unknown` |
| Путь iOS | `messageHandlers[method].postMessage(payload)`: nonce в канале нет | `found` (скрипт) |
| Фильтр origin у `addWebMessageListener` | Нативный код передаёт набор origin, заданный вызывающим; для `global_privacy_control` это `{"*"}`; для самого моста набор не прослежен | `found` (GPC), `unknown` (мост) |
| Устаревший fallback | Объект `addJavascriptInterface` доступен каждому фрейму WebView; фильтра по origin нет (поведение платформы) | `inferred` |
| Диспетчеризация методов | Простое сравнение строк / поиск слушателя по методу, не подписанная и не типизированная таблица | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Экспорт activity-хостов | `WaInAppBrowsingActivity` и `FxWaInAppBrowserActivity` задают `exported="false"`; `IABWebCoreActivity` и `WatchAndBrowseActivity` не объявляют `exported` и intent-фильтров (манифест эпохи `targetSdkVersion` 36, поэтому по умолчанию не экспортируются) | `found` (манифест), поведение по умолчанию `inferred` |
| Область между фреймами | `iabjs_request_idle_callback` завершается сразу при `window.self !== window.top`; `detect_login_forms` работает в документе, куда внедрён | `found` |
| Маркеры `iabjs_*` | Скрипты помечают себя `//# sourceURL=iabjs://...`; логгер производительности классифицирует blame long-animation-frame как `iab` по `IABJS_TSS_PATTERN` (`^iabjs://` или `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) | `found` |
| Сигнал приватности | `global_privacy_control` задаёт `navigator.globalPrivacyControl` для страниц в браузере; какое значение передаёт нативный код (литерал `"true"` есть в `X/UGF`) и при какой настройке, не прослежено | `found` (механизм), `unknown` (выбор) |
| Усиление WebView | URL-политика `SecureWebView` (только https, хост или поддомен стартового URL, доступ к file и content отключён) относится к WebView WhatsApp Flows, а не к семейству iab; собственные настройки WebView у activity iab здесь не читались | см. `WA_SERVER_DRIVEN_UI.md`; настройки iab `unknown` |

---

## 6. Скрипты автозаполнения и учётных данных

### 6.1 Детекция форм входа (`iabjs_detect_login_forms`, 17267 B)

| Аспект | Поведение (строки 2.27.2.2 перепроверены; эвристики как прочитаны в 2.26.34.4) | Уровень |
|--------|--------------------------------------------------------------------------------|---------|
| Переключатель платформы | `ON_IOS` выбирает messageHandler `ucmLoginFormsLogger`; `ON_ANDROID = !ON_IOS` выбирает unified bridge `IABAPMJSHandler` | `found` |
| Цикл сканирования | `MutationObserver` на `document.body`, троттлинг 1000 ms (`THROTTLE_MS`), прекращает после 30 сканирований без прогресса (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| Поля email / username | `input[type=email]`, текстовые / без типа input, у которых `name`, `id`, `autocomplete`, `aria-label`, `placeholder` содержат `email`, `user`, `login` (селекторы по подстроке), `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Поля, эквивалентные паролю | `input[type=password]`, `autocomplete` из `current-password`, `new-password`, `one-time-code` | `found` |
| Фильтр ложных срабатываний | `isLikelyNewsletterOrSubscription`: формулировки про рассылку / купон / промо без формулировок про вход отклоняют поле; форма с одним input без пароля и без контекста входа отклоняется | `found` |
| Кнопка submit | `isValidLoginSubmitButton`: список селекторов (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), исключается при токенах carousel / cart / modal-close или тексте магазина; кнопкам не `type=submit` нужны формулировки про вход или та же форма, что у найденного поля | `found` |
| Видимость | Поле нулевого размера отклоняется, если оно или предок (10 уровней) имеет `display:none` или `visibility:hidden` | `found` |
| Iframe Shop Pay | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, только Android) напрямую вызывает `login_form_detected` | `found` |
| События | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (по `submit` формы) | `found` |
| Отправляемые данные | Только типы полей и сигналы событий; ни введённых значений, ни содержимого страницы | `found` |
| Нативный потребитель / UI | Найдена только регистрация `IABAPMJSHandler` в `IABWebCoreActivity`; приводят ли события к UI credential-manager, не прослежено | `unknown` |

### 6.2 Общие хуки автозаполнения (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Пункт | Поведение | Уровень |
|-------|-----------|---------|
| Слушатели | `focusin`, `focusout`, `click`, `submit` в фазе capture; защита через `window.__autofillListenersAttached` | `found` |
| Подходящие элементы | `INPUT`, `TEXTAREA`, `SELECT`, type не `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | Отправляется при `focusin` / `click` только если поле пустое: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, иначе name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` при любом submit формы | `found` |
| Заполнение | `autofill_form_fill`: задаёт `value` первого совпадения `[autocomplete*="<k>"]`, отправляет `input` и `change` | `found` |
| Нативная обработка | Строки `requestAutoFill` / `formSubmitted` в `X/TRh`, `X/Tkf`, `X/UIe`; поведение не прослежено; в 2.26.34.4 `requestAutoFill` встречался в `L2M` / `C46100Kyw` | `found` (строки), обработка `unknown` |

### 6.3 Платёжные поля (`iabjs_autofill_payment_detection`, 2328 B, новый в 2.26.49.6)

| Пункт | Поведение | Уровень |
|-------|-----------|---------|
| Теги | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`, классифицируются по явному токену `autocomplete` (любой токен `cc-*`, `on`/`off` игнорируются) или по regex над `name` + `id` + `placeholder` + `aria-label` | `found` |
| Подходящие input | `INPUT` с type из `text`, `tel`, `number`, пустой; либо `SELECT` | `found` |
| Сигнал уровня поля | `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` при `focusin` и `click` | `found` |
| При submit | `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` для каждого классифицированного непустого поля отправляемой формы | `found` |
| Следствие | Значения номера карты, срока действия, CVC и имени покидают страницу в сторону нативного кода при submit формы во встроенном браузере. Первая версия с этим поведением неизвестна (2.26.49.6 не сравнивалась повторно) | `found` (2.27.2.2), `unknown` (49.6) |
| Использование нативным кодом | Куда идёт `formSubmitted` с `fields` (хранилище, UI, сеть): не прослежено | `unknown` |

### 6.4 Малые скрипты

| Скрипт | Поведение | Уровень |
|--------|-----------|---------|
| `autofill_language_detect` | Язык страницы из `document.documentElement.lang`, затем `meta[http-equiv=Content-Language]`, затем `html[lang]`; отправляется как `languageDetermined {languageCode}` через обработчик iOS или unified bridge | `found` |
| `otp_autofill` | Заполнение OTP от нативного кода к странице в первый `input[autocomplete=one-time-code]`; проверки origin нет | `found` |

---

## 7. Скрипты телеметрии

| Скрипт | Что измеряет | Приёмник | Уровень |
|--------|--------------|----------|---------|
| `navigation_performance_logger_android` (21828 B) | Тайминги навигации, FCP, LCP (`largestContentfulPaintData`), INP/тайминги событий (`event`, `firstEventMessage`), долгие задачи (`longtask`), paint (`paint`, `paintData`), long-animation-frame (LoAF) с blame по скриптам (`iab` против `publisher` против `third_party`), тайминг подресурсов с хешированием SHA-256 (`crypto.subtle.digest`), глубина прокрутки, число кликов, page-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (строки, 2.27.2.2); детали метрик `found` в 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Отправляется только `FBNavDomContentLoaded` (`DCL`, tagged); остальное через `console.log`, суффикс `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | Все три вызова моста требуют `window.webkit`; путь Android только `console.log` для `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, без моста | `found` |

Условия включения в 2.27.2.2 (`found`): скрипт производительности сначала требует, чтобы `iface.enableLoafReporting()` и `iface.enableSubresourceLogging()` были истинными. Объект, зарегистрированный как `navigationPerformanceLoggerJavascriptInterface` (`X/TIq`), возвращает для обоих константу false, поэтому LoAF и логирование хешей подресурсов статически отключены на этом пути регистрации. Другие реализации интерфейса и существовало ли это условие в 2.26.49.6, неизвестно. Закрыт ли условием какой-либо другой блок метрик (тайминги навигации, прокрутка, число кликов), не читалось.

`detect_login_forms` и скрипты автозаполнения читают состояние DOM; скрипты телеметрии читают записи `performance` / `PerformanceObserver`. Что в скриптах нет собственных вызовов `fetch`, `XMLHttpRequest`, `sendBeacon` или WebSocket, в 2.27.2.2 не проверялось grep (`unknown`, открытый пункт 14).

---

## 8. Скрипты без тела

Smali в 2.27.2.2 даёт 35 различных строк `sourceURL=iabjs://<name>`; 16 соответствуют сырым файлам (`bridge_init`, `register_proxy`, `request_idle_callback` соответствуют `iabjs_iabjs_*`), 19 — нет (`found`, `rg -o` по `smali*`). Число 19 имён без тела также сообщалось для 2.26.49.6 (research archive, заново не выводилось).

| Группа имён без тела | Видимые имена | Уровень |
|----------------------|---------------|---------|
| Скрипты в стиле over-the-air | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (набор `_ota`) | имена `found`; тела и доставка `unknown` |
| Рекордеры / логирование | `session_replay_recorder`, `qr_code_logging` | имена `found`; тела `unknown` |
| Промо | `promo_v2` (также совпадает с `IABJS_TSS_PATTERN`) | имя `found`; тело `unknown` |

Поведение этих скриптов нельзя выводить из имён. Скачиваются ли они, лежат ли в другом месте (ассеты не из `res/raw`, строки dex, сервер) или это мёртвый код, не выяснено. Суффикс `_ota` — лишь подсказка по именованию (`inferred`).

---

## 9. Различия между версиями (сводка)

| Тема | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|------|-----------|-----------|----------|
| Число скриптов (consumer / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Мост | nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | то же, `bridge_init` 1349 B |
| Скрипты только для consumer | нет | 5 скриптов автозаполнения | те же 5 |
| Отправка значений платежа | нет | скрипт новый (поведение значений не сравнивалось) | значения отправляются при `formSubmitted` |
| Условие включения логгера производительности | нет в заметках | unknown | условия `enableLoafReporting` / `enableSubresourceLogging`, константа false |
| Id нативных классов | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global privacy control | нет | нет | `global_privacy_control` |

Все три столбца — `found` для своей версии (свидетельства research archive для 34.4 и 49.6; файлы прочитаны для 2.27.2.2).

---

## 10. Заметки / ограничения

- Только статический анализ. Ни одна страница встроенного браузера не загружалась, ни один вызов моста не наблюдался, ничто не `tested`. `found` здесь означает прочитано в сырых ресурсах, манифесте или smali; это не значит, что поведение было выполнено.
- Обфусцированные id классов (`X/TKL`, `X/Txm`, `X/TRM`, ...) — это id 2.27.2.2, они меняются в каждой сборке; id 2.26.34.4 и 2.26.49.6 остаются помеченными своими версиями.
- Свидетельства research archive для 2.26.34.4 (11 сохранённых копий скриптов в `research/2.26.34.4/`) и для 2.26.49.6 (повторная проверка, без локального дерева) использованы повторно, не перечитывались, для всех эвристик, не указанных как перепроверенные в 2.27.2.2 (эвристики форм входа, список метрик производительности).
- Перепроверено в 2.27.2.2 чтением файлов здесь: состав и размеры сырых ресурсов (consumer и Business), набор файлов Business против consumer, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, объявления activity в манифесте, список попаданий `iabjs_unified_bridge` в smali, наличие ключевых строк в `detect_login_forms` и логгере производительности. Детали smali для `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` взяты из повторной проверки 2.27.2.2 в research archive (в этом проходе не перечитывались).
- Отчёт не охватывает клиент iOS, WebView WhatsApp Flows и компоненты Bloks `WebView` (они в `WA_SERVER_DRIVEN_UI.md`).

Открытые пункты (`unknown`):

| # | Пункт |
|---|-------|
| 1 | Где nonce подставляется в шаблон `%s` и срок жизни nonce (на страницу, на навигацию, на сессию) |
| 2 | Набор разрешённых origin, передаваемый в `addWebMessageListener` для `iabjs_unified_bridge` (известен только `{"*"}` для `global_privacy_control`) |
| 3 | Работает ли слушатель моста в изолированном JS-мире в 2.27.2.2 (изолированный мир `iab_js` найден в 2.26.41.6) и, соответственно, могут ли скрипты страницы читать nonce |
| 4 | Нативная обработка `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) и событий форм входа из `IABAPMJSHandler`; появляется ли в итоге UI credential-manager или автозаполнения |
| 5 | Куда уходят значения полей карты из `autofill_payment_detection` после `formSubmitted` |
| 6 | Отправлял ли `iabjs_autofill_payment_detection` значения полей в 2.26.49.6 |
| 7 | Что выбирает значение `"true"` для `global_privacy_control` в `X/UGF` и какая пользовательская настройка им управляет |
| 8 | Является ли `X/TIq` единственной реализацией интерфейса производительности и существовало ли условие LoAF / подресурсов в 2.26.49.6 |
| 9 | Тела и доставка 19 имён `sourceURL=iabjs://` без тела (§8) |
| 10 | Значение трёх слотов шаблона `autofill_execute_callback` |
| 11 | Настройки WebView у activity iab (JavaScript, доступ к файлам, allowlist URL, `shouldOverrideUrlLoading`, safe-browsing); здесь не читались, поэтому allowlist URL для встроенного браузера не документирован |
| 12 | `X/R3A` и `X/HZA` тоже содержат `invalid_nonce`; их связь с `X/TRM` |
| 13 | Нативная связка `messageHandlers` на iOS |
| 14 | Есть ли в скриптах собственные сетевые примитивы (для 2.27.2.2 не проверялось grep) |

Число неизвестных или непроверенных пунктов в этом отчёте: 14.
