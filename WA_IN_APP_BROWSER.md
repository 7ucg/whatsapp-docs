# WhatsApp In-App Browser Scripts — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** The `iabjs_*` JavaScript assets WhatsApp Android injects into its embedded in-app browser (WebView): inventory per build, per-script behaviour, the unified JS bridge and its nonce, native injector/consumer classes, login-form and payment-field detection, telemetry, URL/origin handling, security properties and open questions

---

## 1. Overview

When a user taps a link in a chat, WhatsApp can open it in an embedded WebView instead of the OS browser. A WebView hosting a normal page has no channel back to the host app, so WhatsApp ships first-party JavaScript as raw resources (`res/raw/iabjs_*`, no file extension) and injects it into the page. The scripts add three things: a page-to-native message bridge, autofill / credential-manager hooks (login forms, payment fields, OTP, language), and page-load telemetry. The same family exists for iOS (`window.webkit.messageHandlers`); only the Android side was analysed here.

| Item | Value | Tier |
|------|-------|------|
| Assets | 16 `iabjs_*` raw resources in consumer 2.27.2.2, 11 in Business 2.27.2.2 | `found` |
| Business vs consumer | All 11 Business files byte-identical to the consumer copies (`cmp`); 5 consumer-only autofill files | `found` |
| Script style | Minified, identifiers not renamed (readable English names); `//# sourceURL=iabjs://<name>` is appended by native code at injection, not present in the raw resource | `found` |
| Transport | One unified bridge object `iabjs_unified_bridge` (JSON `{method, payload, nonce}`), plus one legacy `addJavascriptInterface` object for the performance logger | `found` |
| Page-side entry | `window.__call_iabjs_unified_bridge(method, nonce, payload)` and `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Auth of calls | Per-page nonce compared on the native side; mismatch recorded as `invalid_nonce` and dropped | `found` |
| Host activities | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Runtime testing | None. No WebView was loaded and no traffic captured; all of it is static reading of raw assets and smali | n/a |

Decisive points:

- The page-to-native channel carries structural metadata and event signals (field types found, focus/submit events, timings). Two exceptions carry data: `iabjs_autofill_payment_detection` sends the values of classified card fields on form submit (section 6.3), and `iabjs_autofill_form_detection` sends field ids and `autocomplete` tags (section 6.2).
- Native-to-page traffic is injected code (`evaluateJavascript`) plus calls into globals the scripts define (`window.__autofillFillFields`, `window._AutofillCallbackHandler`); function-expression scripts (`otp_autofill`, `global_privacy_control`) take their argument from native.
- 19 of the 35 `sourceURL=iabjs://` names in smali have no raw body in the APK (section 8); their behaviour is not known and must not be read off the names.

Related reports: the short iabjs summary and the `SecureWebView` host policy of the separate WhatsApp Flows WebView are in `WA_SERVER_DRIVEN_UI.md` (section 5.3 and the Flows bridge sections); this report is the full treatment and supersedes the iabjs table there for 2.27.2.2. On-device WebView prefs are listed in `WA_LOCAL_STORAGE.md`. The Bloks action `bk.fx.action.OpenURLInIAB` (section 3 of `WA_SERVER_DRIVEN_UI.md`) is a server-driven route into the same in-app browser.

---

## 2. Inventory and version history

Sizes are bytes of the raw resource. Evidence versions: 2.26.34.4 (original research archive study), 2.26.49.6 (re-verification), 2.27.2.2 (consumer + Business apktool trees, files read here).

| Script (`iabjs_` prefix) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business | Tier |
|--------------------------|-----------|-----------|-------------------|-------------------|------|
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

- 2.26.34.4: 11 scripts, byte-identical between consumer 2.26.34.4 and Business 2.26.33.74 (`found`, `diff`).
- 2.26.49.6: 15 consumer / 10 Business; the 10 shared were identical; 4 new consumer scripts (`found`, research archive re-verification, not re-read here).
- 2.27.2.2: 16 consumer / 11 Business. Only addition is `global_privacy_control`; Business carries it and `otp_autofill`, so the consumer-only set is the five autofill scripts (`found`, `ls` + `cmp`).
- Per-column size changes for 34.4 to 2.27.2.2 mean every older script was rewritten at least once; the original 34.4 copies in the research archive (`research/2.26.34.4/`) are therefore not the current code.

---

## 3. Unified bridge

### 3.1 Page side (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Element | Behaviour |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | Assigned the literal `"%s"` in the raw resource; native code substitutes the per-page nonce before injection |
| `window.__iabjs.documentId` | Namespace object created if absent; `documentId` is `crypto.randomUUID()` when available, else a `Math.random()` v4-shaped fallback |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | If `window.iabjs_unified_bridge` exists: `postMessage(JSON.stringify({method, payload, nonce}))`, returns true. Else falls back to `window.webkit.messageHandlers[method].postMessage(payload)` (iOS path, no nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | Same, but adds `documentId` to non-array object payloads first |

Which scripts use the tagged call (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Untagged: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Channel catalog (page to native)

| Method / handler name | Mechanism | Script | Payload | Tier |
|-----------------------|-----------|--------|---------|------|
| `iabjs_register_proxy` | unified bridge (tagged) | `iabjs_register_proxy` | `{}` (+ `documentId`); guarded by `__call_iabjs_unified_bridge` and nonce being present | `found` |
| `iabjs_idle_callback` | unified bridge | `iabjs_request_idle_callback` | `{}`; skipped in iframes; `requestIdleCallback` (timeout 2000 ms) or `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | unified bridge | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | iOS `messageHandlers` | `detect_login_forms` (iOS) | same events | `found` (script), no Android consumer |
| `requestAutoFill` | unified bridge | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | unified bridge | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | unified bridge | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | see sections 6.2, 6.3 | `found` |
| `languageDetermined` | unified bridge or iOS handler of the same name | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | unified bridge (tagged) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | unified bridge (tagged), gated on `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | `addJavascriptInterface` object, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | JSON telemetry (section 7) | `found` |
| none (console only) | `console.log` prefix `FBNav...` | `web_vital_reporter`, rest of `navigation_timing_logger_new` | n/a | `found` |

### 3.3 Native to page

| Script | Form | How native drives it | Tier |
|--------|------|----------------------|------|
| `theme_color` | Evaluates to a value | `evaluateJavascript(source, callback)` reads back `#RRGGBB` (default `#FFFFFF`; rgba alpha range validated) | `found` (2.26.34.4 injector `C43851K1q`; script re-read 2.27.2.2) |
| `autofill_form_fill` | Defines `window.__autofillFillFields(fields)` once | Native calls it with `[{k,v}]`; each `v` goes to the first `[autocomplete*="<k>"]` element, then synthetic `input` and `change` events | `found` |
| `otp_autofill` | Function expression `(function(otp){...})` | Native applies it to an OTP string; focuses `input[autocomplete="one-time-code"]`, sets value, dispatches `input` and `change` | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")` if the handler is defined | Three template slots substituted by native; semantics of the slots not traced | `found` (script), slots `unknown` |
| `global_privacy_control` | Function expression `(function(enabled){...})` | Defines a non-writable, non-configurable `navigator.globalPrivacyControl = enabled` unless it is already `true` or already equals `enabled`; errors swallowed | `found` |

`autofill_form_fill` and `otp_autofill` have no origin check of their own: whatever the page's own DOM contains is a valid target (`found`, script text).

---

## 4. Native side (2.27.2.2 class ids)

Ids rotate every build; only the strings and behaviour carry over. 2.27.2.2 ids below, found in `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` and `com/whatsapp/iab/`.

| Role | Class (2.27.2.2) | Evidence | Tier |
|------|------------------|----------|------|
| Registers bridge listener | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` and `removeWebMessageListener`, via the support-library boundary | `found` |
| Removes legacy interface | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Legacy registration, bridge-init and register-proxy injection, nonce creation | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` and `iabjs_register_proxy`; nonce built from `W09.A00()` (`UUID.randomUUID()` inside a StrictMode disk-read allowance) `.toString()`; error path `nonceScriptString_is_null` | `found` |
| Bridge message dispatcher | `X/TRM` | Parses JSON, reads `nonce` via `optString`, null-safe equals against stored field `A07`; match with non-null `A07` then `method` (`getString`) and `payload` (`getJSONObject`); else annotates `invalid_nonce` | `found` |
| Idle callback consumer | `X/TI0` | literal `iabjs_idle_callback` | `found` |
| Performance interface object | `X/TIq` (built by `X/UGB` case `0x14`, handed through `X/Sy7` field `A06` to `X/Rxm`) | `@JavascriptInterface` methods `enableLoafReporting()` and `enableSubresourceLogging()` return constant 0 | `found` |
| Performance interface registration | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| `IABAPMJSHandler` registration | `com/whatsapp/iab/IABWebCoreActivity` | handler string present | `found` |
| `global_privacy_control` injector | `X/UGF` | reads the raw resource, wraps as `(` + arg + `)`, appends `sourceURL=iabjs://global_privacy_control`, registers via `X/TKL.A01` with origin set `{"*"}` (`Collections.singleton`) | `found` |
| `otp_autofill` resource reference | `X/LmI` | raw id referenced | `found` |
| `autofill_execute_callback` reference; `requestAutoFill` / `formSubmitted` strings | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | strings present; handling not read | `found` (strings), handling `unknown` |

Earlier builds (class ids, 2.26.34.4, `found`): injector `C43125Jkh` (read raw resource, append `sourceURL`, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (string comparison on `iabjs_register_proxy`), `C46260L4s` (idle callback), `C43851K1q` (theme color). In 2.26.49.6 the bridge code moved to `smali_classes11/X/Lbb`, `MFB`, `Ma9` (`found`, research archive). In the 2.26.41.6 consumer build the dispatcher equivalents were `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` (`found`, `WA_SERVER_DRIVEN_UI.md`, there further described as registering in the isolated JS world `iab_js` when the support library allows it; that world name was not re-read in 2.27.2.2, so it is carried as `found` at 2.26.41.6 only).

Strings with no native hit anywhere in `smali*` (2.27.2.2): `ucmLoginFormsLogger` (iOS handler, expected), `ContentfulPaintLogger` (the script is also iOS-gated). `found` (`rg`, absence only meaning no literal).

### 4.1 Injection flow (2.27.2.2)

| Step | What happens | Tier |
|------|--------------|------|
| 1 | Native builds the nonce (random UUID string) and substitutes it into `iabjs_bridge_init`'s `"%s"` (substitution site not traced) | `found` creation, `unknown` substitution |
| 2 | `bridge_init` injected with `sourceURL=iabjs://iabjs_bridge_init`; defines `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` | `found` |
| 3 | Bridge object `iabjs_unified_bridge` registered with `addWebMessageListener` (preferred) or `addJavascriptInterface` (fallback) | `found` |
| 4 | `iabjs_register_proxy` fires `iabjs_register_proxy` (tagged, `{}`); `X/TRM` compares the method name | `found` |
| 5 | Feature scripts injected with their own `sourceURL`; page JS and native exchange events as in section 3 | `found` |

---

## 5. Security properties

| Property | Observation | Tier |
|----------|-------------|------|
| Page-to-native auth | Nonce in every unified-bridge envelope, compared in `X/TRM`; invalid nonce is dropped and annotated `invalid_nonce` | `found` |
| Nonce source | Random UUID (`UUID.randomUUID()` in `X/W09`) per page injection | `found` (creation), strength as unguessable secret `inferred` |
| Nonce exposure | The nonce is a JS global (`window.__iabjs_unified_bridge_nonce`) readable by any script running in the same JS world; whether the bridge world is isolated from the page's own scripts in 2.27.2.2 was not re-read | `inferred` / `unknown` |
| iOS path | `messageHandlers[method].postMessage(payload)`: no nonce on the wire | `found` (script) |
| Origin filter on `addWebMessageListener` | Native passes a caller-supplied origin set; for `global_privacy_control` it is `{"*"}`; for the bridge itself the set was not traced | `found` (GPC), `unknown` (bridge) |
| Legacy fallback | `addJavascriptInterface` object is exposed to every frame of the WebView; there is no per-origin filter (platform behaviour) | `inferred` |
| Method dispatch | Plain string comparison / listener lookup keyed by method, not a signed or typed table | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Host activity export | `WaInAppBrowsingActivity` and `FxWaInAppBrowserActivity` set `exported="false"`; `IABWebCoreActivity` and `WatchAndBrowseActivity` declare no `exported` and no intent filter (manifest is `targetSdkVersion` 36 era, so not exported by default) | `found` (manifest), default behaviour `inferred` |
| Cross-frame scope | `iabjs_request_idle_callback` returns early when `window.self !== window.top`; `detect_login_forms` runs on the document it is injected into | `found` |
| `iabjs_*` markers | The scripts mark themselves with `//# sourceURL=iabjs://...`; the performance logger classifies long-animation-frame blame as `iab` by `IABJS_TSS_PATTERN` (`^iabjs://` or `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) | `found` |
| Privacy signal | `global_privacy_control` sets `navigator.globalPrivacyControl` for pages in the browser; which value native passes (`"true"` literal exists in `X/UGF`) and under which setting is not traced | `found` (mechanism), `unknown` (selection) |
| WebView hardening | `SecureWebView` URL policy (https only, host or subdomain of the launch URL, file and content access off) belongs to the WhatsApp Flows WebView, not to the iab family; the iab activities' own WebView settings were not read here | see `WA_SERVER_DRIVEN_UI.md`; iab settings `unknown` |

---

## 6. Autofill and credential scripts

### 6.1 Login-form detection (`iabjs_detect_login_forms`, 17267 B)

| Aspect | Behaviour (2.27.2.2 strings re-checked; heuristics as read in 2.26.34.4) | Tier |
|--------|---------------------------------------------------------------------------|------|
| Platform switch | `ON_IOS` selects `ucmLoginFormsLogger` messageHandler; `ON_ANDROID = !ON_IOS` selects the unified bridge `IABAPMJSHandler` | `found` |
| Scan loop | `MutationObserver` on `document.body`, throttle 1000 ms (`THROTTLE_MS`), gives up after 30 scans without progress (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| Email / username fields | `input[type=email]`, text / untyped inputs whose `name`, `id`, `autocomplete`, `aria-label`, `placeholder` contain `email`, `user`, `login` (substring selectors), `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Password-equivalent fields | `input[type=password]`, `autocomplete` in `current-password`, `new-password`, `one-time-code` | `found` |
| False-positive filter | `isLikelyNewsletterOrSubscription`: newsletter / coupon / promo wording without login wording rejects the field; single-input form without password and without login context rejected | `found` |
| Submit button | `isValidLoginSubmitButton`: selector list (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), excluded when carousel / cart / modal-close tokens or shop copy appear; non-`type=submit` buttons need login wording or the same form as the detected field | `found` |
| Visibility | Zero-size field is rejected if it or an ancestor (10 levels) is `display:none` or `visibility:hidden` | `found` |
| Shop Pay iframe | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, Android only) fires `login_form_detected` directly | `found` |
| Events | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (on form `submit`) | `found` |
| Data sent | Field types and event signals only; no typed values and no page content | `found` |
| Native consumer / UI | Only `IABAPMJSHandler` registration in `IABWebCoreActivity` located; whether the events drive a credential-manager UI was not traced | `unknown` |

### 6.2 Generic autofill hooks (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Item | Behaviour | Tier |
|------|-----------|------|
| Listeners | `focusin`, `focusout`, `click`, `submit` in capture phase; guarded by `window.__autofillListenersAttached` | `found` |
| Eligible elements | `INPUT`, `TEXTAREA`, `SELECT`, type not `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | Sent on `focusin` / `click` only when the field is empty: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, else name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` on any form submit | `found` |
| Fill | `autofill_form_fill`: sets `value` of the first `[autocomplete*="<k>"]` match, dispatches `input` and `change` | `found` |
| Native handling | `requestAutoFill` / `formSubmitted` strings in `X/TRh`, `X/Tkf`, `X/UIe`; behaviour not traced; in 2.26.34.4 `requestAutoFill` appeared in `L2M` / `C46100Kyw` | `found` (strings), handling `unknown` |

### 6.3 Payment fields (`iabjs_autofill_payment_detection`, 2328 B, new in 2.26.49.6)

| Item | Behaviour | Tier |
|------|-----------|------|
| Tags | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`, classified by explicit `autocomplete` token (any `cc-*` token, `on`/`off` ignored) or by regex over `name` + `id` + `placeholder` + `aria-label` | `found` |
| Eligible inputs | `INPUT` with type in `text`, `tel`, `number`, empty; or `SELECT` | `found` |
| Field-level signal | `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` on `focusin` and `click` | `found` |
| On submit | `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` for every classified non-empty field of the submitted form | `found` |
| Consequence | Card number, expiry, CVC and name values leave the page toward native code when a form is submitted in the in-app browser. The first version carrying this behaviour is unknown (2.26.49.6 not re-diffed) | `found` (2.27.2.2), `unknown` (49.6) |
| Native use | Where `formSubmitted` with `fields` goes (storage, UI, network): not traced | `unknown` |

### 6.4 Smaller scripts

| Script | Behaviour | Tier |
|--------|-----------|------|
| `autofill_language_detect` | Page language from `document.documentElement.lang`, then `meta[http-equiv=Content-Language]`, then `html[lang]`; sent as `languageDetermined {languageCode}` via iOS handler or unified bridge | `found` |
| `otp_autofill` | Native-to-page OTP fill into the first `input[autocomplete=one-time-code]`; no origin check | `found` |

---

## 7. Telemetry scripts

| Script | What it measures | Sink | Tier |
|--------|------------------|------|------|
| `navigation_performance_logger_android` (21828 B) | Navigation timing, FCP, LCP (`largestContentfulPaintData`), INP/event timing (`event`, `firstEventMessage`), long tasks (`longtask`), paint (`paint`, `paintData`), long-animation-frame (LoAF) with per-script blame (`iab` vs `publisher` vs `third_party`), subresource timing with SHA-256 hashing (`crypto.subtle.digest`), scroll depth, click count, page-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (strings, 2.27.2.2); detail of metrics `found` at 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Only `FBNavDomContentLoaded` is posted (`DCL`, tagged); the rest `console.log`, suffix `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | All three bridge calls require `window.webkit`; the Android path only `console.log`s `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, no bridge | `found` |

Gating in 2.27.2.2 (`found`): the performance script first requires `iface.enableLoafReporting()` and `iface.enableSubresourceLogging()` to be truthy. The object registered under `navigationPerformanceLoggerJavascriptInterface` (`X/TIq`) returns constant false for both, so LoAF and subresource-hash logging are statically off on this registration path. Other implementations of the interface and whether the gate existed in 2.26.49.6 are unknown. Whether any other metric block (navigation timing, scroll, click counts) is gated was not read.

`detect_login_forms` and the autofill scripts read DOM state; telemetry scripts read `performance` / `PerformanceObserver` entries. That the scripts contain no `fetch`, `XMLHttpRequest`, `sendBeacon` or WebSocket call of their own was not grepped in 2.27.2.2 (`unknown`, open item 14).

---

## 8. Scripts without a body

Smali in 2.27.2.2 yields 35 distinct `sourceURL=iabjs://<name>` strings; 16 map to raw files (`bridge_init`, `register_proxy`, `request_idle_callback` map to `iabjs_iabjs_*`), 19 do not (`found`, `rg -o` over `smali*`). The count of 19 body-less names was also reported for 2.26.49.6 (research archive, not re-derived).

| Body-less name group | Names visible | Tier |
|----------------------|---------------|------|
| Over-the-air style scripts | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (`_ota` set) | names `found`; bodies and delivery `unknown` |
| Recorders / logging | `session_replay_recorder`, `qr_code_logging` | names `found`; bodies `unknown` |
| Promo | `promo_v2` (also matched by `IABJS_TSS_PATTERN`) | name `found`; body `unknown` |

Behaviour of these scripts must not be inferred from names. Whether they are downloaded, bundled elsewhere (non-`res/raw` assets, dex strings, a server) or dead code is not resolved. The `_ota` suffix is a naming hint only (`inferred`).

---

## 9. Differences across versions (summary)

| Topic | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|-------|-----------|-----------|----------|
| Script count (consumer / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Bridge | nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | same, `bridge_init` 1349 B |
| Consumer-only scripts | none | 5 autofill scripts | same 5 |
| Payment value upload | none | script new (value behaviour not diffed) | values sent on `formSubmitted` |
| Perf logger gating | not present in notes | unknown | `enableLoafReporting` / `enableSubresourceLogging` gates, constant false |
| Native class ids | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global privacy control | none | none | `global_privacy_control` |

All three columns are `found` at their respective version (research archive evidence for 34.4 and 49.6; files read for 2.27.2.2).

---

## 10. Notes / limits

- Static only. No in-app browser page was loaded, no bridge call observed, nothing is `tested`. `found` here means read in raw resources, manifest or smali; it does not mean the behaviour was exercised.
- Obfuscated class ids (`X/TKL`, `X/Txm`, `X/TRM`, ...) are 2.27.2.2 ids and rotate per build; 2.26.34.4 and 2.26.49.6 ids stay tagged with their versions.
- Research archive evidence at 2.26.34.4 (11 stored script copies under `research/2.26.34.4/`) and at 2.26.49.6 (re-verification, no local tree) was reused, not re-read, for all heuristics not listed as re-checked in 2.27.2.2 (login-form heuristics, performance metric list).
- Re-checked in 2.27.2.2 by reading files here: raw resource inventory and sizes (consumer and Business), Business-vs-consumer file set, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, manifest activity declarations, `iabjs_unified_bridge` hit list in smali, key string presence in `detect_login_forms` and the performance logger. The smali details of `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` come from the research archive's 2.27.2.2 recheck (not re-read in this pass).
- This report does not cover the iOS client, the WhatsApp Flows WebView, or Bloks `WebView` components (those are in `WA_SERVER_DRIVEN_UI.md`).

Open items (`unknown`):

| # | Item |
|---|------|
| 1 | Where the nonce is substituted into the `%s` template, and the nonce lifetime (per page, per navigation, per session) |
| 2 | Allowed-origin set passed to `addWebMessageListener` for `iabjs_unified_bridge` (only `{"*"}` for `global_privacy_control` is known) |
| 3 | Whether the bridge listener runs in an isolated JS world in 2.27.2.2 (isolated `iab_js` world found at 2.26.41.6) and so whether page scripts can read the nonce |
| 4 | Native handling of `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) and of the login-form events from `IABAPMJSHandler`; whether a credential-manager or autofill UI results |
| 5 | Where the card field values from `autofill_payment_detection` go after `formSubmitted` |
| 6 | Whether `iabjs_autofill_payment_detection` sent field values in 2.26.49.6 |
| 7 | What selects the `"true"` value for `global_privacy_control` in `X/UGF`, and which user setting drives it |
| 8 | Whether `X/TIq` is the only implementation of the performance interface, and whether the LoAF / subresource gate existed in 2.26.49.6 |
| 9 | Bodies and delivery of the 19 body-less `sourceURL=iabjs://` names (section 8) |
| 10 | Meaning of the three template slots of `autofill_execute_callback` |
| 11 | WebView settings of the iab activities (JavaScript, file access, URL allowlist, `shouldOverrideUrlLoading`, safe-browsing); not read here, so no URL allowlist for the in-app browser is documented |
| 12 | `X/R3A` and `X/HZA` also contain `invalid_nonce`; their relation to `X/TRM` |
| 13 | iOS native wiring of the `messageHandlers` names |
| 14 | Whether the scripts contain any network primitive of their own (not grepped for 2.27.2.2) |

Unknown or unverified count in this report: 14.
