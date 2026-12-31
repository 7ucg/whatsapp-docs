<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# WhatsApp In-App-Browser-Skripte — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Die `iabjs_*`-JavaScript-Assets, die WhatsApp Android in seinen eingebetteten In-App-Browser (WebView) injiziert: Inventar pro Build, Verhalten je Skript, die vereinheitlichte JS-Bridge und ihre Nonce, native Injector-/Consumer-Klassen, Erkennung von Login-Formularen und Zahlungsfeldern, Telemetrie, URL-/Origin-Behandlung, Sicherheitseigenschaften und offene Fragen

---

## 1. Überblick

Tippt ein Nutzer im Chat auf einen Link, kann WhatsApp ihn in einer eingebetteten WebView statt im Browser des Betriebssystems öffnen. Eine WebView, die eine normale Seite hostet, hat keinen Rückkanal zur Host-App. Deshalb liefert WhatsApp eigenes JavaScript als Raw-Ressourcen (`res/raw/iabjs_*`, ohne Dateiendung) mit und injiziert es in die Seite. Die Skripte fügen drei Dinge hinzu: eine Seite-zu-Native-Nachrichtenbrücke, Autofill-/Credential-Manager-Hooks (Login-Formulare, Zahlungsfelder, OTP, Sprache) und Telemetrie beim Seitenladen. Dieselbe Familie existiert für iOS (`window.webkit.messageHandlers`); hier wurde nur die Android-Seite analysiert.

| Item | Wert | Tier |
|------|------|------|
| Assets | 16 `iabjs_*`-Raw-Ressourcen in Consumer 2.27.2.2, 11 in Business 2.27.2.2 | `found` |
| Business vs. Consumer | Alle 11 Business-Dateien byte-identisch zu den Consumer-Kopien (`cmp`); 5 reine Consumer-Autofill-Dateien | `found` |
| Skriptstil | Minifiziert, Bezeichner nicht umbenannt (lesbare englische Namen); `//# sourceURL=iabjs://<name>` wird vom Native-Code bei der Injektion angehängt, steht nicht in der Raw-Ressource | `found` |
| Transport | Ein vereinheitlichtes Bridge-Objekt `iabjs_unified_bridge` (JSON `{method, payload, nonce}`), plus ein Legacy-`addJavascriptInterface`-Objekt für den Performance-Logger | `found` |
| Seitenseitiger Einstieg | `window.__call_iabjs_unified_bridge(method, nonce, payload)` und `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Authentifizierung der Aufrufe | Nonce pro Seite wird auf der Native-Seite verglichen; Abweichung wird als `invalid_nonce` erfasst und verworfen | `found` |
| Host-Activities | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Laufzeittests | Keine. Es wurde keine WebView geladen und kein Traffic mitgeschnitten; alles ist statisches Lesen von Raw-Assets und Smali | n/a |

Entscheidende Punkte:

- Der Seite-zu-Native-Kanal trägt strukturelle Metadaten und Ereignissignale (gefundene Feldtypen, Fokus-/Submit-Ereignisse, Timings). Zwei Ausnahmen tragen Daten: `iabjs_autofill_payment_detection` sendet beim Formular-Submit die Werte klassifizierter Kartenfelder (Abschnitt 6.3), und `iabjs_autofill_form_detection` sendet Feld-IDs und `autocomplete`-Tags (Abschnitt 6.2).
- Der Native-zu-Seite-Verkehr besteht aus injiziertem Code (`evaluateJavascript`) plus Aufrufen von Globals, die die Skripte definieren (`window.__autofillFillFields`, `window._AutofillCallbackHandler`); Skripte in Form von Function Expressions (`otp_autofill`, `global_privacy_control`) erhalten ihr Argument von Native.
- 19 der 35 `sourceURL=iabjs://`-Namen im Smali haben keinen Raw-Body im APK (Abschnitt 8); ihr Verhalten ist unbekannt und darf nicht aus den Namen abgelesen werden.

Verwandte Reports: Die kurze iabjs-Zusammenfassung und die `SecureWebView`-Host-Policy der separaten WhatsApp-Flows-WebView stehen in `WA_SERVER_DRIVEN_UI.md` (Abschnitt 5.3 und die Flows-Bridge-Abschnitte); dieser Report ist die vollständige Behandlung und ersetzt die iabjs-Tabelle dort für 2.27.2.2. WebView-Prefs auf dem Gerät sind in `WA_LOCAL_STORAGE.md` aufgeführt. Die Bloks-Aktion `bk.fx.action.OpenURLInIAB` (Abschnitt 3 von `WA_SERVER_DRIVEN_UI.md`) ist ein servergesteuerter Weg in denselben In-App-Browser.

---

## 2. Inventar und Versionshistorie

Größen sind Bytes der Raw-Ressource. Evidenz-Versionen: 2.26.34.4 (ursprüngliche Research archive-Studie), 2.26.49.6 (Re-Verifikation), 2.27.2.2 (Consumer- + Business-apktool-Bäume, hier gelesene Dateien).

| Skript (Präfix `iabjs_`) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 Consumer | 2.27.2.2 Business | Tier |
|--------------------------|-----------|-----------|-------------------|-------------------|------|
| `iabjs_bridge_init` (Datei `iabjs_iabjs_bridge_init`) | 433 | changed | 1349 | present | `found` |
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

- 2.26.34.4: 11 Skripte, byte-identisch zwischen Consumer 2.26.34.4 und Business 2.26.33.74 (`found`, `diff`).
- 2.26.49.6: 15 Consumer / 10 Business; die 10 gemeinsamen waren identisch; 4 neue Consumer-Skripte (`found`, Research archive-Re-Verifikation, hier nicht erneut gelesen).
- 2.27.2.2: 16 Consumer / 11 Business. Einzige Ergänzung ist `global_privacy_control`; Business enthält es und `otp_autofill`, die reine Consumer-Menge sind also die fünf Autofill-Skripte (`found`, `ls` + `cmp`).
- Größenänderungen pro Spalte von 34.4 bis 2.27.2.2 bedeuten, dass jedes ältere Skript mindestens einmal neu geschrieben wurde; die ursprünglichen 34.4-Kopien im Research archive (`research/2.26.34.4/`) sind daher nicht der aktuelle Code.

---

## 3. Vereinheitlichte Bridge

### 3.1 Seitenseite (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Element | Verhalten |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | Bekommt in der Raw-Ressource das Literal `"%s"` zugewiesen; der Native-Code ersetzt es vor der Injektion durch die Nonce der Seite |
| `window.__iabjs.documentId` | Namespace-Objekt, falls nicht vorhanden angelegt; `documentId` ist `crypto.randomUUID()`, wenn verfügbar, sonst ein v4-förmiger `Math.random()`-Fallback |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | Existiert `window.iabjs_unified_bridge`: `postMessage(JSON.stringify({method, payload, nonce}))`, gibt true zurück. Sonst Fallback auf `window.webkit.messageHandlers[method].postMessage(payload)` (iOS-Pfad, keine Nonce) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | Dasselbe, fügt aber zuvor `documentId` zu Nicht-Array-Objekt-Payloads hinzu |

Welche Skripte den getaggten Aufruf nutzen (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Ungetaggt: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Kanalkatalog (Seite zu Native)

| Methode / Handler-Name | Mechanismus | Skript | Payload | Tier |
|------------------------|-------------|--------|---------|------|
| `iabjs_register_proxy` | Unified Bridge (getaggt) | `iabjs_register_proxy` | `{}` (+ `documentId`); abgesichert durch Vorhandensein von `__call_iabjs_unified_bridge` und Nonce | `found` |
| `iabjs_idle_callback` | Unified Bridge | `iabjs_request_idle_callback` | `{}`; in iframes übersprungen; `requestIdleCallback` (Timeout 2000 ms) oder `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | Unified Bridge | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | iOS-`messageHandlers` | `detect_login_forms` (iOS) | gleiche Ereignisse | `found` (Skript), kein Android-Consumer |
| `requestAutoFill` | Unified Bridge | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | Unified Bridge | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | Unified Bridge | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | siehe Abschnitte 6.2, 6.3 | `found` |
| `languageDetermined` | Unified Bridge oder iOS-Handler gleichen Namens | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | Unified Bridge (getaggt) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | Unified Bridge (getaggt), abhängig von `window.webkit` | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | `addJavascriptInterface`-Objekt, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | JSON-Telemetrie (Abschnitt 7) | `found` |
| keiner (nur Konsole) | `console.log`-Präfix `FBNav...` | `web_vital_reporter`, Rest von `navigation_timing_logger_new` | n/a | `found` |

### 3.3 Native zu Seite

| Skript | Form | Wie Native es steuert | Tier |
|--------|------|-----------------------|------|
| `theme_color` | Wertet zu einem Wert aus | `evaluateJavascript(source, callback)` liest `#RRGGBB` zurück (Default `#FFFFFF`; rgba-Alpha-Bereich wird validiert) | `found` (2.26.34.4-Injector `C43851K1q`; Skript 2.27.2.2 erneut gelesen) |
| `autofill_form_fill` | Definiert einmalig `window.__autofillFillFields(fields)` | Native ruft es mit `[{k,v}]` auf; jedes `v` geht an das erste `[autocomplete*="<k>"]`-Element, danach synthetische `input`- und `change`-Events | `found` |
| `otp_autofill` | Function Expression `(function(otp){...})` | Native wendet es auf einen OTP-String an; fokussiert `input[autocomplete="one-time-code"]`, setzt den Wert, löst `input` und `change` aus | `found` |
| `autofill_execute_callback` | `window._AutofillCallbackHandler(!0,"%s","%s","%s")`, falls der Handler definiert ist | Drei Template-Slots werden von Native ersetzt; Semantik der Slots nicht nachverfolgt | `found` (Skript), Slots `unknown` |
| `global_privacy_control` | Function Expression `(function(enabled){...})` | Definiert ein nicht beschreibbares, nicht konfigurierbares `navigator.globalPrivacyControl = enabled`, außer es ist bereits `true` oder gleich `enabled`; Fehler werden verschluckt | `found` |

`autofill_form_fill` und `otp_autofill` haben keine eigene Origin-Prüfung: Alles, was das DOM der Seite enthält, ist ein gültiges Ziel (`found`, Skripttext).

---

## 4. Native Seite (Klassen-IDs 2.27.2.2)

IDs rotieren mit jedem Build; nur Strings und Verhalten bleiben erhalten. Unten die IDs von 2.27.2.2, gefunden in `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` und `com/whatsapp/iab/`.

| Rolle | Klasse (2.27.2.2) | Evidenz | Tier |
|-------|-------------------|---------|------|
| Registriert Bridge-Listener | `X/TKL` | `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` und `removeWebMessageListener`, über die Support-Library-Grenze | `found` |
| Entfernt Legacy-Interface | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Legacy-Registrierung, Injektion von bridge-init und register-proxy, Nonce-Erzeugung | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` und `iabjs_register_proxy`; Nonce aus `W09.A00()` (`UUID.randomUUID()` innerhalb einer StrictMode-Disk-Read-Ausnahme) `.toString()`; Fehlerpfad `nonceScriptString_is_null` | `found` |
| Bridge-Message-Dispatcher | `X/TRM` | Parst JSON, liest `nonce` per `optString`, null-sicheres equals gegen gespeichertes Feld `A07`; Treffer bei nicht-nullem `A07` dann `method` (`getString`) und `payload` (`getJSONObject`); sonst Annotation `invalid_nonce` | `found` |
| Idle-Callback-Consumer | `X/TI0` | Literal `iabjs_idle_callback` | `found` |
| Performance-Interface-Objekt | `X/TIq` (gebaut von `X/UGB` Case `0x14`, über `X/Sy7` Feld `A06` an `X/Rxm` gereicht) | `@JavascriptInterface`-Methoden `enableLoafReporting()` und `enableSubresourceLogging()` geben konstant 0 zurück | `found` |
| Registrierung des Performance-Interface | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| Registrierung von `IABAPMJSHandler` | `com/whatsapp/iab/IABWebCoreActivity` | Handler-String vorhanden | `found` |
| Injector für `global_privacy_control` | `X/UGF` | liest die Raw-Ressource, wickelt sie als `(` + arg + `)`, hängt `sourceURL=iabjs://global_privacy_control` an, registriert über `X/TKL.A01` mit Origin-Menge `{"*"}` (`Collections.singleton`) | `found` |
| Raw-Ressourcen-Referenz auf `otp_autofill` | `X/LmI` | Raw-ID referenziert | `found` |
| Referenz auf `autofill_execute_callback`; Strings `requestAutoFill` / `formSubmitted` | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | Strings vorhanden; Behandlung nicht gelesen | `found` (Strings), Behandlung `unknown` |

Frühere Builds (Klassen-IDs, 2.26.34.4, `found`): Injector `C43125Jkh` (liest Raw-Ressource, hängt `sourceURL` an, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (String-Vergleich auf `iabjs_register_proxy`), `C46260L4s` (Idle-Callback), `C43851K1q` (Theme-Color). In 2.26.49.6 wanderte der Bridge-Code nach `smali_classes11/X/Lbb`, `MFB`, `Ma9` (`found`, Research archive). Im Consumer-Build 2.26.41.6 waren die Dispatcher-Äquivalente `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` (`found`, `WA_SERVER_DRIVEN_UI.md`, dort weiter beschrieben als Registrierung in der isolierten JS-World `iab_js`, wenn die Support-Library es erlaubt; dieser World-Name wurde in 2.27.2.2 nicht erneut gelesen und wird deshalb nur bei 2.26.41.6 als `found` geführt).

Strings ohne Native-Treffer irgendwo in `smali*` (2.27.2.2): `ucmLoginFormsLogger` (iOS-Handler, erwartet), `ContentfulPaintLogger` (das Skript ist ebenfalls iOS-gated). `found` (`rg`, Abwesenheit bedeutet nur: kein Literal).

### 4.1 Injektionsablauf (2.27.2.2)

| Schritt | Was passiert | Tier |
|---------|--------------|------|
| 1 | Native baut die Nonce (zufälliger UUID-String) und setzt sie in das `"%s"` von `iabjs_bridge_init` ein (Ersetzungsstelle nicht nachverfolgt) | `found` Erzeugung, `unknown` Ersetzung |
| 2 | `bridge_init` wird mit `sourceURL=iabjs://iabjs_bridge_init` injiziert; definiert `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` | `found` |
| 3 | Bridge-Objekt `iabjs_unified_bridge` wird mit `addWebMessageListener` (bevorzugt) oder `addJavascriptInterface` (Fallback) registriert | `found` |
| 4 | `iabjs_register_proxy` feuert `iabjs_register_proxy` (getaggt, `{}`); `X/TRM` vergleicht den Methodennamen | `found` |
| 5 | Feature-Skripte werden mit eigener `sourceURL` injiziert; Seiten-JS und Native tauschen Ereignisse wie in Abschnitt 3 aus | `found` |

---

## 5. Sicherheitseigenschaften

| Eigenschaft | Beobachtung | Tier |
|-------------|-------------|------|
| Seite-zu-Native-Auth | Nonce in jedem Unified-Bridge-Umschlag, verglichen in `X/TRM`; ungültige Nonce wird verworfen und mit `invalid_nonce` annotiert | `found` |
| Nonce-Quelle | Zufällige UUID (`UUID.randomUUID()` in `X/W09`) pro Seiteninjektion | `found` (Erzeugung), Stärke als unerratbares Geheimnis `inferred` |
| Nonce-Exposition | Die Nonce ist ein JS-Global (`window.__iabjs_unified_bridge_nonce`), lesbar für jedes Skript in derselben JS-World; ob die Bridge-World in 2.27.2.2 von den eigenen Skripten der Seite isoliert ist, wurde nicht erneut gelesen | `inferred` / `unknown` |
| iOS-Pfad | `messageHandlers[method].postMessage(payload)`: keine Nonce auf der Leitung | `found` (Skript) |
| Origin-Filter bei `addWebMessageListener` | Native übergibt eine vom Aufrufer gelieferte Origin-Menge; bei `global_privacy_control` ist sie `{"*"}`; für die Bridge selbst wurde die Menge nicht nachverfolgt | `found` (GPC), `unknown` (Bridge) |
| Legacy-Fallback | Das `addJavascriptInterface`-Objekt ist jedem Frame der WebView ausgesetzt; es gibt keinen Origin-Filter pro Origin (Plattformverhalten) | `inferred` |
| Methoden-Dispatch | Einfacher String-Vergleich / Listener-Lookup nach Methode, keine signierte oder typisierte Tabelle | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Export der Host-Activities | `WaInAppBrowsingActivity` und `FxWaInAppBrowserActivity` setzen `exported="false"`; `IABWebCoreActivity` und `WatchAndBrowseActivity` deklarieren weder `exported` noch einen Intent-Filter (Manifest der `targetSdkVersion`-36-Ära, also standardmäßig nicht exportiert) | `found` (Manifest), Standardverhalten `inferred` |
| Cross-Frame-Scope | `iabjs_request_idle_callback` kehrt früh zurück, wenn `window.self !== window.top`; `detect_login_forms` läuft auf dem Dokument, in das es injiziert wird | `found` |
| `iabjs_*`-Markierungen | Die Skripte markieren sich selbst mit `//# sourceURL=iabjs://...`; der Performance-Logger klassifiziert Long-Animation-Frame-Blame per `IABJS_TSS_PATTERN` (`^iabjs://` oder `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) als `iab` | `found` |
| Privacy-Signal | `global_privacy_control` setzt `navigator.globalPrivacyControl` für Seiten im Browser; welchen Wert Native übergibt (das Literal `"true"` existiert in `X/UGF`) und unter welcher Einstellung, ist nicht nachverfolgt | `found` (Mechanismus), `unknown` (Auswahl) |
| WebView-Härtung | Die `SecureWebView`-URL-Policy (nur https, Host oder Subdomain der Start-URL, Datei- und Content-Zugriff aus) gehört zur WhatsApp-Flows-WebView, nicht zur iab-Familie; die eigenen WebView-Einstellungen der iab-Activities wurden hier nicht gelesen | siehe `WA_SERVER_DRIVEN_UI.md`; iab-Einstellungen `unknown` |

---

## 6. Autofill- und Credential-Skripte

### 6.1 Login-Formular-Erkennung (`iabjs_detect_login_forms`, 17267 B)

| Aspekt | Verhalten (2.27.2.2-Strings erneut geprüft; Heuristiken wie in 2.26.34.4 gelesen) | Tier |
|--------|-----------------------------------------------------------------------------------|------|
| Plattform-Umschalter | `ON_IOS` wählt den messageHandler `ucmLoginFormsLogger`; `ON_ANDROID = !ON_IOS` wählt die Unified Bridge `IABAPMJSHandler` | `found` |
| Scan-Schleife | `MutationObserver` auf `document.body`, Throttle 1000 ms (`THROTTLE_MS`), gibt nach 30 Scans ohne Fortschritt auf (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| E-Mail-/Benutzernamen-Felder | `input[type=email]`, Text- / untypisierte Inputs, deren `name`, `id`, `autocomplete`, `aria-label`, `placeholder` `email`, `user`, `login` enthalten (Substring-Selektoren), `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Passwort-äquivalente Felder | `input[type=password]`, `autocomplete` in `current-password`, `new-password`, `one-time-code` | `found` |
| Falsch-Positiv-Filter | `isLikelyNewsletterOrSubscription`: Newsletter-/Gutschein-/Promo-Wortlaut ohne Login-Wortlaut verwirft das Feld; Formular mit einem einzigen Input ohne Passwort und ohne Login-Kontext wird verworfen | `found` |
| Submit-Button | `isValidLoginSubmitButton`: Selektorliste (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), ausgeschlossen bei Carousel-/Warenkorb-/Modal-Close-Tokens oder Shop-Text; Buttons ohne `type=submit` brauchen Login-Wortlaut oder dasselbe Formular wie das erkannte Feld | `found` |
| Sichtbarkeit | Ein Feld der Größe null wird verworfen, wenn es oder ein Vorfahr (10 Ebenen) `display:none` oder `visibility:hidden` ist | `found` |
| Shop-Pay-iframe | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, nur Android) löst `login_form_detected` direkt aus | `found` |
| Ereignisse | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (bei Formular-`submit`) | `found` |
| Gesendete Daten | Nur Feldtypen und Ereignissignale; keine getippten Werte und kein Seiteninhalt | `found` |
| Native Consumer / UI | Nur die Registrierung von `IABAPMJSHandler` in `IABWebCoreActivity` gefunden; ob die Ereignisse eine Credential-Manager-UI steuern, wurde nicht nachverfolgt | `unknown` |

### 6.2 Generische Autofill-Hooks (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Item | Verhalten | Tier |
|------|-----------|------|
| Listener | `focusin`, `focusout`, `click`, `submit` in der Capture-Phase; abgesichert durch `window.__autofillListenersAttached` | `found` |
| Zulässige Elemente | `INPUT`, `TEXTAREA`, `SELECT`, Typ nicht `hidden`/`submit`/`button` | `found` |
| `requestAutoFill` | Wird bei `focusin` / `click` nur gesendet, wenn das Feld leer ist: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, sonst name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | `{}` bei jedem Formular-Submit | `found` |
| Fill | `autofill_form_fill`: setzt `value` des ersten `[autocomplete*="<k>"]`-Treffers, löst `input` und `change` aus | `found` |
| Native Behandlung | Strings `requestAutoFill` / `formSubmitted` in `X/TRh`, `X/Tkf`, `X/UIe`; Verhalten nicht nachverfolgt; in 2.26.34.4 erschien `requestAutoFill` in `L2M` / `C46100Kyw` | `found` (Strings), Behandlung `unknown` |

### 6.3 Zahlungsfelder (`iabjs_autofill_payment_detection`, 2328 B, neu in 2.26.49.6)

| Item | Verhalten | Tier |
|------|-----------|------|
| Tags | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`, klassifiziert über explizites `autocomplete`-Token (beliebiges `cc-*`-Token, `on`/`off` ignoriert) oder per Regex über `name` + `id` + `placeholder` + `aria-label` | `found` |
| Zulässige Inputs | `INPUT` mit Typ `text`, `tel`, `number`, leer; oder `SELECT` | `found` |
| Signal auf Feldebene | `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` bei `focusin` und `click` | `found` |
| Beim Submit | `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` für jedes klassifizierte nicht-leere Feld des abgesendeten Formulars | `found` |
| Konsequenz | Werte für Kartennummer, Ablauf, CVC und Name verlassen die Seite Richtung Native-Code, wenn im In-App-Browser ein Formular abgesendet wird. Die erste Version mit diesem Verhalten ist unbekannt (2.26.49.6 nicht erneut gediffed) | `found` (2.27.2.2), `unknown` (49.6) |
| Native Nutzung | Wohin `formSubmitted` mit `fields` geht (Speicherung, UI, Netzwerk): nicht nachverfolgt | `unknown` |

### 6.4 Kleinere Skripte

| Skript | Verhalten | Tier |
|--------|-----------|------|
| `autofill_language_detect` | Seitensprache aus `document.documentElement.lang`, dann `meta[http-equiv=Content-Language]`, dann `html[lang]`; gesendet als `languageDetermined {languageCode}` über iOS-Handler oder Unified Bridge | `found` |
| `otp_autofill` | Native-zu-Seite-OTP-Eintrag in das erste `input[autocomplete=one-time-code]`; keine Origin-Prüfung | `found` |

---

## 7. Telemetrie-Skripte

| Skript | Was es misst | Senke | Tier |
|--------|--------------|-------|------|
| `navigation_performance_logger_android` (21828 B) | Navigation Timing, FCP, LCP (`largestContentfulPaintData`), INP/Event Timing (`event`, `firstEventMessage`), Long Tasks (`longtask`), Paint (`paint`, `paintData`), Long-Animation-Frame (LoAF) mit Blame pro Skript (`iab` vs. `publisher` vs. `third_party`), Subresource-Timing mit SHA-256-Hashing (`crypto.subtle.digest`), Scrolltiefe, Klickzahl, Page-Show / Before-Unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (Strings, 2.27.2.2); Detail der Metriken `found` bei 2.26.34.4 |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Nur `FBNavDomContentLoaded` wird gepostet (`DCL`, getaggt); der Rest per `console.log`, Suffix `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | Alle drei Bridge-Aufrufe verlangen `window.webkit`; der Android-Pfad schreibt nur `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` per `console.log` | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, keine Bridge | `found` |

Gating in 2.27.2.2 (`found`): Das Performance-Skript verlangt zuerst, dass `iface.enableLoafReporting()` und `iface.enableSubresourceLogging()` truthy sind. Das unter `navigationPerformanceLoggerJavascriptInterface` registrierte Objekt (`X/TIq`) gibt für beide konstant false zurück, daher sind LoAF- und Subresource-Hash-Logging auf diesem Registrierungspfad statisch aus. Andere Implementierungen des Interface und ob das Gate in 2.26.49.6 existierte, sind unbekannt. Ob ein anderer Metrikblock (Navigation Timing, Scroll, Klickzahlen) gegated ist, wurde nicht gelesen.

`detect_login_forms` und die Autofill-Skripte lesen DOM-Zustand; Telemetrie-Skripte lesen `performance`- / `PerformanceObserver`-Einträge. Dass die Skripte keinen eigenen `fetch`-, `XMLHttpRequest`-, `sendBeacon`- oder WebSocket-Aufruf enthalten, wurde in 2.27.2.2 nicht gegrept (`unknown`, offener Punkt 14).

---

## 8. Skripte ohne Body

Smali in 2.27.2.2 liefert 35 verschiedene `sourceURL=iabjs://<name>`-Strings; 16 entsprechen Raw-Dateien (`bridge_init`, `register_proxy`, `request_idle_callback` entsprechen `iabjs_iabjs_*`), 19 nicht (`found`, `rg -o` über `smali*`). Die Zahl von 19 Namen ohne Body wurde auch für 2.26.49.6 gemeldet (Research archive, nicht neu abgeleitet).

| Gruppe von Namen ohne Body | Sichtbare Namen | Tier |
|----------------------------|-----------------|------|
| Skripte im Over-the-Air-Stil | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (`_ota`-Menge) | Namen `found`; Bodies und Auslieferung `unknown` |
| Recorder / Logging | `session_replay_recorder`, `qr_code_logging` | Namen `found`; Bodies `unknown` |
| Promo | `promo_v2` (ebenfalls von `IABJS_TSS_PATTERN` erfasst) | Name `found`; Body `unknown` |

Das Verhalten dieser Skripte darf nicht aus den Namen abgeleitet werden. Ob sie heruntergeladen werden, anderswo gebündelt sind (Assets außerhalb von `res/raw`, Dex-Strings, ein Server) oder toter Code sind, ist nicht geklärt. Das Suffix `_ota` ist nur ein Namenshinweis (`inferred`).

---

## 9. Unterschiede zwischen Versionen (Zusammenfassung)

| Thema | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|-------|-----------|-----------|----------|
| Skriptanzahl (Consumer / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Bridge | Nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | gleich, `bridge_init` 1349 B |
| Reine Consumer-Skripte | keine | 5 Autofill-Skripte | dieselben 5 |
| Upload von Zahlungswerten | keiner | Skript neu (Wertverhalten nicht gediffed) | Werte werden bei `formSubmitted` gesendet |
| Gating des Perf-Loggers | in Notizen nicht vorhanden | unknown | Gates `enableLoafReporting` / `enableSubresourceLogging`, konstant false |
| Native Klassen-IDs | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global Privacy Control | keine | keine | `global_privacy_control` |

Alle drei Spalten sind bei ihrer jeweiligen Version `found` (Research archive-Evidenz für 34.4 und 49.6; gelesene Dateien für 2.27.2.2).

---

## 10. Hinweise / Grenzen

- Nur statisch. Es wurde keine In-App-Browser-Seite geladen, kein Bridge-Aufruf beobachtet, nichts ist `tested`. `found` bedeutet hier in Raw-Ressourcen, Manifest oder Smali gelesen; es bedeutet nicht, dass das Verhalten ausgeführt wurde.
- Obfuskierte Klassen-IDs (`X/TKL`, `X/Txm`, `X/TRM`, ...) sind IDs von 2.27.2.2 und rotieren pro Build; IDs von 2.26.34.4 und 2.26.49.6 bleiben mit ihren Versionen markiert.
- Research archive-Evidenz bei 2.26.34.4 (11 gespeicherte Skriptkopien unter `research/2.26.34.4/`) und bei 2.26.49.6 (Re-Verifikation, kein lokaler Baum) wurde wiederverwendet, nicht erneut gelesen, für alle Heuristiken, die nicht als in 2.27.2.2 erneut geprüft aufgeführt sind (Login-Formular-Heuristiken, Performance-Metrikliste).
- In 2.27.2.2 durch Lesen der Dateien hier erneut geprüft: Inventar und Größen der Raw-Ressourcen (Consumer und Business), Dateimenge Business vs. Consumer, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, Activity-Deklarationen im Manifest, Trefferliste zu `iabjs_unified_bridge` im Smali, Vorhandensein zentraler Strings in `detect_login_forms` und im Performance-Logger. Die Smali-Details von `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` stammen aus dem 2.27.2.2-Recheck des Research archive (in diesem Durchgang nicht erneut gelesen).
- Dieser Report deckt weder den iOS-Client noch die WhatsApp-Flows-WebView noch Bloks-`WebView`-Komponenten ab (diese stehen in `WA_SERVER_DRIVEN_UI.md`).

Offene Punkte (`unknown`):

| # | Item |
|---|------|
| 1 | Wo die Nonce in das `%s`-Template eingesetzt wird, und die Lebensdauer der Nonce (pro Seite, pro Navigation, pro Session) |
| 2 | Erlaubte Origin-Menge, die an `addWebMessageListener` für `iabjs_unified_bridge` übergeben wird (bekannt ist nur `{"*"}` für `global_privacy_control`) |
| 3 | Ob der Bridge-Listener in 2.27.2.2 in einer isolierten JS-World läuft (isolierte `iab_js`-World bei 2.26.41.6 gefunden) und damit, ob Seitenskripte die Nonce lesen können |
| 4 | Native Behandlung von `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) und der Login-Formular-Ereignisse von `IABAPMJSHandler`; ob daraus eine Credential-Manager- oder Autofill-UI entsteht |
| 5 | Wohin die Kartenfeldwerte aus `autofill_payment_detection` nach `formSubmitted` gehen |
| 6 | Ob `iabjs_autofill_payment_detection` in 2.26.49.6 Feldwerte gesendet hat |
| 7 | Was den Wert `"true"` für `global_privacy_control` in `X/UGF` auswählt und welche Nutzereinstellung ihn steuert |
| 8 | Ob `X/TIq` die einzige Implementierung des Performance-Interface ist und ob das LoAF- / Subresource-Gate in 2.26.49.6 existierte |
| 9 | Bodies und Auslieferung der 19 `sourceURL=iabjs://`-Namen ohne Body (Abschnitt 8) |
| 10 | Bedeutung der drei Template-Slots von `autofill_execute_callback` |
| 11 | WebView-Einstellungen der iab-Activities (JavaScript, Dateizugriff, URL-Allowlist, `shouldOverrideUrlLoading`, Safe Browsing); hier nicht gelesen, daher ist keine URL-Allowlist für den In-App-Browser dokumentiert |
| 12 | `X/R3A` und `X/HZA` enthalten ebenfalls `invalid_nonce`; ihr Verhältnis zu `X/TRM` |
| 13 | iOS-Native-Verdrahtung der `messageHandlers`-Namen |
| 14 | Ob die Skripte ein eigenes Netzwerk-Primitiv enthalten (für 2.27.2.2 nicht gegrept) |

Unbekannte oder nicht verifizierte Anzahl in diesem Report: 14.
