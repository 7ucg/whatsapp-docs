<!-- src-sha1: 7e2bbc1fa501638f657c6b7aa07b68cdef056147 -->
# WhatsApp Beta-, Debug- und Developer-Features — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Beta-, Debug-, Developer-, interne (Mitarbeiter/Dogfood), Test-/Mock-, Diagnose- und noch nicht gestartete Features in Consumer `com.whatsapp` und Business `com.whatsapp.w4b` 2.27.2.2: Aktivierungsmechanismen (AB Props, Prefs, Intents, Systemproperties, Build-Gates), verifizierter Feature-Katalog, Features die existieren aber aus sind, Unterschiede Consumer vs. Business, Beta-Kanal und Build-Ablauf, Gotchas, Grenzen

---

## 1. Überblick

Statischer Sweep über zwei Builds (Consumer `AppShell`, Business `SmbAppShell`, beide 2.27.2.2, apktool-Bäume). Frage: Welche Beta-/Debug-/Developer-/internen/Test-/Diagnose-/Dark-Features existieren im Code, was schaltet sie jeweils, und was ist der einkompilierte Default. Quelle: Research archive `Etc/dev-beta-features-2.27.2.2/` (13 Angle-Sweeps, 349 Feature-Keys, 240 tief verifiziert in 40 Gruppen; wo Sweep und Deep-Datei widersprechen, gilt die Deep-Datei). Nichts wurde auf einem Gerät oder Server ausgeführt: keine Zeile ist `tested`.

### 1.1 Kurzantworten

| Frage | Antwort | Tier |
|---|---|---|
| Debuggable Build? | Nein. `android:debuggable="false"` in beiden Manifests, kein `android:testOnly` | found |
| Geheime Dialer-Codes? | Keine. Null `android_secret_code` / `SECRET_CODE` Intent-Filter in beiden Manifests | found |
| Build-Typ-Flags | Meta-Harness-Klasse `com.facebook.endtoend.EndToEnd` loggt `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` alle false ("Not debug build" beim Start) | found |
| Was schaltet Live-Developer-/interne Oberflächen? | Server-gelieferte AB Props: numerischer Code über einen Resolver, einkompilierter Default fast immer `false`. Nichts clientseitig schaltet sie in einer normalen Installation um | found (Mechanismus), unknown (Serverwert pro Account) |
| Meta-interner Debug-Hub | Entfernt. `DebugToolsActivity`, Wamo-Debug-Screens, WAMO-Dogfooding-Hub, `com.whatsapp.debug.*` existieren nur als Menü-Handler oder Startstellen; die Klassen sind in keinem Dex beider APKs | found |
| Inerte Hooks | Prefs, Intent-Extras, Marker-Dateien und Systemproperties, die Release-Code liest, die aber nichts in der App schreibt. Nur umschaltbar mit Zugriff auf app-privaten Speicher oder die Geräte-Shell | found (Reader, kein Writer), unknown (dynamische/JNI-Writer) |
| Beta-Kanal? | Ja. Konstanten `release_channel=beta`, `app_build=beta`; About zeigt "Version 2.27.2.2 (Beta)"; einkompilierter Ablauf 2027-02-01 06:05:08 UTC (Business 06:06:54), 47 Tage nach Build-Zeit | found; Play-Beta-Track inferred |
| Nutzer-Opt-ins | Einstellungen > "Early access to features" (Oxygen-Gruppe `wa_public_beta`, AB 22039, nur in Consumer funktional) und eine interne Zeile "Join Beta" / "Become a dogfooder" (AB 22822). Beide standardmäßig versteckt | found |

### 1.2 Feature-Klassen

| Kind | Bedeutung |
|---|---|
| debug UI | Screen, Overlay, Menüpunkt oder Geste für Entwickler |
| internal row | Mitarbeiter-/Dogfood-Zeile in einem normalen Screen |
| beta program | Opt-in, QA-Session oder Kanal-Marker |
| dev tool | Lokaler Override oder Tooling |
| endpoint override | Wählt Staging/Tier/Host |
| test hook | Pref, Extra, Datei oder Property, die Testcode liest |
| build gate | Compile-Time- oder Manifest-Fakt |
| diagnostic | Logging, Bugreporting, Crash/ANR |
| dark feature | Ausgelieferter Produktcode, Default aus |
| mechanism | Infrastruktur, von der andere Zeilen abhängen (kein Feature an sich) |

### 1.3 Evidenzregeln für diesen Report

- Tiers nach `IMPORTANT.md`: `found` = in zitiertem Smali/Res/Manifest/Native-Strings gelesen; `inferred` = aus gefundenen Fakten abgeleitet; `unknown` = nicht bestimmt. "found (code), inferred (audience)" = Codepfad gelesen, Zielgruppe abgeleitet.
- "Default" = einkompilierter Default (Consumer-Tabelle `X/07U`, Business `X/07H`; wertgleich außer Code 45720). Der Live-Serverwert pro Account ist für jeden AB Prop `unknown`.
- AB-Prop-Namen stammen aus dem Legacy-Katalog 2.26.35.8, verknüpft über den numerischen Code; nur 43,7 % der Codes haben einen Namen, Namen sind für 2.27.2.2 `inferred`, Codes sind `found`.
- "Absent" in Smali = kein `rg`-Treffer; dynamischer oder JNI-Zugriff ist nicht ausgeschlossen, Abwesenheit ist also `unknown`, nicht false.
- Business-Native-Libs sind im Superpack `libs.so` gepackt und wurden nicht entpackt: jede Business-Native-Aussage ist `unknown`.
- Obfuskierte IDs (`X/07T`, ...) sind in diesem Build aufgelöste 2.27.2.2-Zeiger und rotieren pro Build. Stabile Handles: Strings, Pref-Keys, Manifest-Namen, AB-Codes.
- Dieser Report beschreibt, wie Code gegated ist. Er ist keine Methode, um Bans, Authentifizierung, Attestation oder serverseitige Schutzmaßnahmen zu umgehen.

---

## 2. Aktivierungsmechanismen

### 2.1 AB Props und MobileConfig (der Hauptschalter)

| Teil | Detail (2.27.2.2) | Tier |
|---|---|---|
| Resolver | Consumer `X/07T` (abstrakt) mit Subklasse `X/07U`, die fünf einkompilierte Default-Maps hält; Business `X/07G` mit `X/07H`. Typisierte Reads: `A1J(code)` bool, `A0n` int, `A0v` string, `A13` JSON, `A0l` float | found |
| Lokaler Store | SharedPreferences-Datei `ab-props`, ein Key pro Dezimalcode. Gespeicherter Wert gewinnt, sonst einkompilierter Default (genaue Fallback-Reihenfolge in `X/07T.A08` nicht geprüft) | found |
| Server-Schreibpfad | IQ `get` im Namespace `abt` mit einem Hash, geschrieben vom Refresh (`ab_props:sys:refresh`) | found |
| Crash-Loop-Rollback | Zwei Recoveries auf einem Crash-Zähler: gespeicherte Datei bei 5 zurückgetauscht, ein weiterer Schritt bei 10 | found |
| Form der Default-Tabelle (Consumer) | 24.599 Codes: bool 19.404 (1.614 `true`, 17.790 `false`), int 3.898, string 929, JSON 184, float 184. 50 Props mit KILL/KILLSWITCH im Legacy-Namen haben Default `true` | found |
| Typisierte Deskriptoren | Tragen einen Produktions- und einen Debug-Default; der Debug-Default weicht bei 1.108 Props (Business 1.118) vom Produktions-Default ab, der Debug-Slot wird aber im Release nie gelesen: tote Daten | found |
| Tamper-Hash | `X/19R` hasht `ab-props` (ohne Keys `ab_props:`, `prop_override:`, `mc_expo:`) und speichert ihn verschlüsselt; keine UI | found (sweep-level) |
| Das ist kein Dev-Override | Die `ab-props`-Prefs sind der Cache der server-zugewiesenen Werte | found |

**Identitäts-Props, die "interne" Zweige freischalten** (alle Default `false`, server-zugewiesen; Namen `inferred`):

| Code | Hex | Legacy-Name | Gates (1777 und 2945: Read-Sites gefunden; Wirkung der übrigen aus Namen abgeleitet) |
|---|---|---|---|
| 1777 | 0x6f1 | IS_META_EMPLOYEE_OR_INTERNAL_TESTER | Master-Schalter: Private-Processing-(TEE-)Tier-Zeile und Dialog für interne Features, Bug-Bash-Route und Session-Preload, interne Bugreport-Variante |
| 2945 | 0xb81 | IS_INTERNAL_TESTER | Payments-Server-Länder-Override-IQ |
| 1570 | 0x622 | IS_META_EMPLOYEE | Mitarbeiter-Zweige |
| 12978 | 0x32b2 | IS_EMPLOYEE_ACCOUNT | Extras im Debug-Info-Upload |
| 13886 | 0x363e | WAMO_IS_INTERNAL_TESTER | WAMO-interne Zweige (der Hub selbst ist entfernt) |
| 549 | 0x225 | BLOKS_IS_EMPLOYEE_ANDROID | Bloks-Mitarbeiter-Zweige |

Viele Reads sind nur Labels, die an Server gesendet werden, keine Feature-Gates (Wirkung inferred).

**MobileConfig-Overrides-Tabelle.** Meta `MobileConfigOverridesTableHolder` (JNI `mobileconfig-jni`) lädt beim Init eine lokale Override-Datei pro Parameter, falls vorhanden (`hasOverridesFile()`; bool/int/string/Experiment-Overrides). Kein In-App-Writer, keine Datei in einer normalen Installation, Grammatik und Ort nicht dekodiert; Native-Check nur in der Consumer-Lib bestätigt (found; Grammatik unknown).

**Bug-Bash-Varianten und `override-abprops`-Link sind inert.** Die Bug-Bash-Session kann AB-Prop-`variants` tragen, aber der Applier ist ein entfernter Stub (§6.3). Der Host `override-abprops` wird gematcht und an Route 0x9a weitergereicht, ein No-op-`finish()`; es existiert kein Parser.

### 2.2 Lokale Override-Pfade (keine AB Props)

| Pfad | Wo | Wirkung | Writer im Release | Tier |
|---|---|---|---|---|
| Pref `pref_tee_tier_override`, Datei `tee_prefs` | Consumer `X/0u9`, Business `X/0tu` | Private-Processing-Tier PROD oder STAGING (DEBUG herausgefiltert) | Private-Processing-Einstellungszeile (nur sichtbar mit AB 1777) und der Bestätigungsdialog "Internal Feature" | found |
| `pref_tee_debug_config_overrides(_enable)` | TEE-Request-Handler | Debug-Request-/Config-Overrides | keiner gefunden (nur Reader; Menüpunkte, die es schrieben, werden nie erzeugt) | found |
| `aura_flags_prefs`, Keys `flag_override_<AB code>` | Aura-Flags-Sheet | Override des Aura-Gatings pro Benefit | Das Sheet selbst, nur erreichbar mit AB 0x63c7 == 16767 | found |
| Datei `<filesDir>/debug_chat_host` (serialisierter String) | Consumer `X/1TP`, Business `X/1Sp`, bei jedem Chat-Connect gelesen | Überschreibt den Chat-Host | keiner | found |
| `labyrinth_debug` / `debug_toasts_enabled` | Labyrinth-Stack (Consumer) | Debug-Toasts | keiner | found |
| `pref_dogfooding_enabled`, `pref_mocking_enabled`, `payments_sandbox` | `com.whatsapp_payment_preferences` | Payments-Länder-Support-Override; Sandbox-Param `payment_dev_cycle=dev` | keiner | found |
| `voip_prefs` / `debug_force_show_codec_avatar_consent` | VoIP-UI | Erzwingt den Codec-Avatar-Consent-Screen | keiner | found |
| `mock_acs_reqeust` (sic) | DI-Swap | Mock-Request-Provider ("ACS"-Bedeutung inferred) | keiner | found / inferred |
| `pref_skip_cert_verification` | RA-TLS (libohai) | Gelesen und verworfen; natives Flag bis ctx+0xab2 verfolgt; in diesem Build kein aktiver Bypass | keiner | found |
| Business `ae_precheck_debug_override_ineligible`, `maiba_onboarding_prefs`-Keys, BBPro-Skip-Delay-Pref | Business-Prefs | Erzwingen Eligibility / Kadenz / Skip-Delay | BBPro: versteckte Menü-IDs 100+ in `PremiumMessagesMainActivity`; übrige keiner | found |
| `debug_afi_bypass_server_eligibility` | WAMO / AFI | Neutralisiert durch Kill-Switch AB 0x72bc (29372, Default `true`) | keiner | found |
| Server-IQ `get-country-override` | Payments-Init `X/Jv5` | Payments-Länder-Override | Server, nur wenn AB 2945 true | found |

### 2.3 Intents und Deep Links

| Einstieg | Ziel | Gate | Zustand | Tier |
|---|---|---|---|---|
| Pfadform einer einsegmentigen `bugbash`-URL (`feature_id`, `feature_name` erforderlich; `variants`, `min_versions`, `category` optional) | `DeepLinkActivity` Route 0xEA, persistiert eine Bug-Bash-Session | Account auf dem Gerät und AB 1777 | Funktioniert nur für Internal-Tester-Accounts; die Manifest-Form `whatsapp://bugbash` ist tot (Classifier liefert keine Route, Handler verwirft dieses Schema) | found; Web-Link-Form inferred aus dem autoVerify-Filter |
| `whatsapp-consumer://override-abprops`, `whatsapp-smb://override-abprops` | Route 0x9a | keins | Gematcht, No-op-`finish()`; kein AB-Wert kann angewendet werden | found |
| `wajest://test?action=jest_auto_login` | Builder in `RegisterPhone` / Logout-Menüs | n/a | Kein Schema `wajest` und keine `JestE2EDeepLinkActivity` in beiden Manifests: inert | found |
| `whatsapp-smb://biz-ai-hub/review-chats?...&mock_scenario=...`, `/appointments/mock` | Maiba-Mock-Routen | Nur Business, Business-Maiba-Gates | Mock-Datenpfade, aus | found |
| `whatsapp://caravan`, `whatsapp://smartglasses`, `incognito`-Links, Code-Linking-Link (Nonce `adl_deep_link_nonce`) | Gestaffelte Produkt-Links | AB pro Feature | Aus (Caravan beendet sich, solange das Gate aus ist) | found |
| Activities nur per explizitem Intent (kein Filter, nicht exportiert) | `BackupDebugActivity`, `ManagedAccountDebug*Activity`, `DogfooderDiagnosticsActivity`, `InAppBugReportingActivity`, Business `com.facebook.react.devsupport.DevSettingsActivity` | keins | Kein Launcher im Code (Abwesenheit found; dynamischer Start nicht ausgeschlossen) | found |
| Exportiert, aber Caller-geprüft | `WhatsAppBugReportingBridgeActivity` (kein Filter), `InstrumentationAuthActivity` / `InstrumentationService` | Meta-Trusted-Caller-Allowlist (Signatur/Paket) | Nur aufrufbar von Allowlist-Meta-signierten Paketen | found |
| Intent-Extras / Fragment-Args ohne In-App-Builder | `debug_shared_device_prototype` (plus AB 0x8669), `debug_force_smb_intro`, `extra_debug_skip_server_call` (PMA-Graduation, Consumer), `skip_device_binding` | Extra vorhanden | aus | found |
| Deep-Link-Reject-Tabelle | `DeepLinkActivity` 81-Fall-Reject-Reason-Tabelle, AB-Gate pro Link; neuerer "DFA"-Resolver wird zuerst versucht, Legacy-Switch als Fallback | pro Link | Mechanismus | found |

### 2.4 Systemproperties, Marker-Dateien, Umgebung

| Name | Gelesen von | Wirkung | Benötigt | Tier |
|---|---|---|---|---|
| `fb.running_e2e`, `persist.fb.running_e2e` (Android- oder Java-Property == "true") | `EndToEnd.isRunningEndToEndTest`, `X/08m` | Meta-Testmodus: Mock-Kauf, E2E-Proxy-Keys, Age-Collection-Skip, Header-Injection | privilegierter Property-Write | found |
| `files/allow_config_load` (root-eigene reguläre Datei) + `files/e2e/config.json` mit `systemproperties`-Objekt | `EndToEnd.<clinit>` | Setzt Java-Properties, bevor irgendetwas sie liest | root-eigene Marker-Datei | found |
| `fb.e2e.webdriver_config` (Java) | GraphQL-Request-Builder | Fügt Header `X-FB-E2E-Config` hinzu | E2E-Modus, nicht-leerer Wert | found |
| `wa.e2e.isAgeCollectionE2ETest` (Java) | Registrierungs-Handler | Überspringt den Age-Collection-Schritt (Verknüpfung `supports_paa=1` inferred) | Java-Property + E2E-Modus | found |
| `wa.e2e.injectSyntheticPcm` | `JNIUtils.getE2eInjectSyntheticPcm` | Natives Flag `e2e_inject_synthetic_pcm` (native Wirkung unknown) | Property | found (Java), unknown (native) |
| `debug.wa.parallel_export_override` | Chat-Migrations-Exporter | `1`/`true` erzwingen parallelen Chunk-Export, anderes Nicht-Leeres erzwingt sequenziell, ungesetzt folgt AB 0x77cf (30671) | Shell/Root | found |
| `debug.wa.osmosis_override` | `X/NnG` | Erzwingt/verneint die Verfügbarkeit des OS-Level-Datentransfers iOS-zu-Android | Shell/Root | found |
| TEE-Fwdproxy-Hostname-Property | `TeeTigonHttpClient` | Leitet OHTTP/TEE-Traffic über einen Proxy-Host, nur innerhalb des E2E-Modus abgefragt | E2E-Modus + Property | found |
| `debug.fbsystrace.*`, `fb.enable_class_coverage`, `fb.throw_on_class_load`, `fb.running_sapienz`, `fb.report_source=jest_e2e` | Meta-Infra-Klassen | Tracing, Class-Coverage-Logging, Harness-Marker | Property | found |
| Native Env `GLOG_*`, `FB_UNWIND_*` | libglog / libfbunwindstack | Log-Verbosity/-Verzeichnis | Prozess-Umgebung; die App ruft nie `Os.setenv` auf | found (sweep-level) |

Plattform-Hinweis (inferred): Systemproperties setzen oder app-private Prefs editieren braucht Shell-/Root-Zugriff. Das sind Test-Infrastruktur-Hooks, keine Nutzer-Features.

### 2.5 Build-, Manifest- und Identitäts-Gates

| Gate | Fakt | Tier |
|---|---|---|
| Application-Flags | `debuggable=false`, kein `testOnly`; Consumer `gwpAsanMode` 1 auf API 31+ (Business `default`); `hasFragileUserData`; Consumer `largeHeap` false, Business true | found |
| Kein `BuildConfig` | Keine App-Level-Klasse `BuildConfig` in beiden Bäumen; der Build-Typ wird über String-Literale und die Harness-Konstanten ausgedrückt | found |
| Beta-Marker | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` in der Experimentation-User-Info-Map (`X/NZZ` Consumer, `X/Fxc` Business mit `platform=smba`); About-String "Version %s (Beta)"; Telemetrie `app_is_beta_release` | found |
| Installer-Gate | Provider-Factory vergleicht bei jeder Installation das Installer-Paket mit Google Play | found |
| Meta-Marker-App | Installiertes Paket `com.meta.testing`, mit gepinntem Meta-Key signiert und mit Meta-Data `com.meta.testing.group`, speist die Experimentgruppe | found (code), unknown (device) |
| Debug-signierter Wearable-Trust | `stella_debug`-Paket-Trust und `SocketClientTransport`-Debug-Server-Fallback brauchen ein mit Dev-Key signiertes WhatsApp selbst | found |
| Play-Billing-Test-Companion | Library-Pfad (billing-eap) nur genutzt, wenn App-Meta-Data `enableBillingOverridesTesting` true ist; Meta-Data in beiden Manifests abwesend: tot | found |
| Exopackage-Dex-Fallback | Zwei Buck-Exopackage-Hooks im Dex-Loader; der erste Lookup muss fehlschlagen, tut er hier nicht | found |
| Dextricks-GK-Experimente | 35 Konstanten, die Dex-Loader-/ART-Schalter benennen (z. B. `disable_dex_verifier`), Marker-/GK-Dateien | found |
| DCC-Cert-Check bei Debug | AB 23916 (0x5d6c) `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED`, Default `true`, kein Java-Reader (inert) | found |
| Network Security Config | Byte-identisch in beiden Apps: `base-config` Cleartext erlaubt, Trust-Anchors `system` und `user` (User-Eintrag `overridePins="true"`); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` Domain-Configs Cleartext aus; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` tragen ein 22-Pin-Set. Dass das Pin-Set die Base-Anchors erbt, ist aus Plattformregeln inferred. Gleicher Block in 2.25.20.83 vorhanden, in 2.24.1.71 abwesend. Gilt nur für Plattform-HTTP-Stacks; Noise-/chatd-Socket nicht abgedeckt (inferred). Statischer Read, kein Traffic beobachtet | found / inferred |
| Identitäts-Heuristiken (clientseitig, nur Mechanismus) | QPL-Upload-Worker taggt `is_employee` / `is_tester` (fiktive 555-artige und interne Domain-Identitäten); Kontaktfilter verwirft Mitarbeiter-artige Kontakte bei AB 20700 an; Passkey-Schicht behandelt ein Testnummern-Muster als Sonderfall | found |

### 2.6 Versteckte Gesten und Menüpunkte

Keine Dialer-Codes. Erreichbare Gesten sind alle AB-gegated:

| Geste / Punkt | Gate | Tier |
|---|---|---|
| Telefon schütteln (Rage Shake) | AB 0x1128 (4392) intern; AB 0x278f (10127) öffentlich plus Nutzer-Pref | found |
| Sprachnachricht lang drücken | AB 0x21b8 (8632) und Master-Transkription AB 0xb4a (2890) | found |
| Design-System-Listenzeile lang drücken | AB 0x1eac (7852) plus Layout-Attribut pro Zeile (bei 219 von 792 Zeilen gesetzt) | found |
| Status-Viewer-Overflow "Media Quality" | AB 15770 | found |
| Chat-Backup-Einstellungen-Overflow "Backup Info" | AB 0x8ac5 (35525), nicht unter Sapienz | found |
| Aura-Overflow "Aura Flags" | AB 0x63c7 (25543) gleich 16767 | found |
| Handler für `menuitem_debug_new`, `menuitem_wamo_afs_dogfooding_hub`, `menuitem_psp_test_tool`, Business "Email Debug logs" | Menü-Producer oder DI-Binding (0x21f) abwesend | found |

---

## 3. Feature-Katalog (verifiziert)

Eine Zeile pro eigenständigem Feature; doppelte Deep-File-Einträge sind gebündelt. **APK:** C Consumer, B Business.

### 3.1 In-App-Debug-Oberflächen und interne Zeilen

| Feature | Kind | APK | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|---|
| Backup Info (`BackupDebugActivity`) | debug UI | C+B | Read-only-Report: AB Props, Backup-Größenschätzung, Storage-Banner-Zustand, In-die-Zwischenablage-kopieren | Menüpunkt in den Chat-Backup-Einstellungen, AB 0x8ac5 | off | found |
| PTT-Transkription "[Debug Only]"-Aktionen | debug UI | C+B | Sprachnachricht lang drücken: Transkription löschen, Debug-Transkript, Nur-manuell-Modus für lange Nachrichten | AB 0x21b8 AND Master-AB 0xb4a | off | found |
| WDS-Listenelement-Debug-Panel | debug UI | C+B | Debug-Panel per Long-Press auf Design-System-Zeilen | AB 0x1eac AND Attribut pro Zeile | off | found |
| Status-Audience-Ranker-Debugzeile | debug UI | C+B | Debug-Header im Status-Audience-Picker | AB 0x52b1 (21169) | off | found |
| Debug-Menüpunkte pro Oberfläche | debug UI | C+B | Ein aktiver Punkt "Media Quality" im Status-Viewer; 7 weitere Debug-Punkte nur als Handler | AB 15770 | off | found |
| Video-Debug-Overlay (`FbVideoDebugDialog`, Hero-Player) | debug UI | C+B | Text-Overlay mit Player-Interna | AB 20031 (0x4e3f) | off | found |
| Interner Gruppenindikator | internal row | C+B | "INTERNAL"-Badge unter dem Gruppennamen | AB 18109 (0x46bd) AND Flag pro Gruppe am Gruppenobjekt | hidden | found |
| ARCI-/Hera-Log-Erhöhung | diagnostic | C | Erhöht die Log-Verbosity des Wearable-Stacks (`com.meta.wearable.warp`), startet periodisches Connectivity-Stats-Logging; keine UI (das Label "debug view" ist eine Fehlbenennung) | AB 9245 (0x241d), an drei Stellen gelesen | off | found |
| Aura-Flags-Sheet und Subscription-Simulation | dev tool | C+B | Lokaler Override der Aura-Benefit-Flags (WhatsApp Plus / Meta One); "WA+ Simulation Mode" | Menü braucht AB 0x63c7 == 16767; Simulation braucht AB 26086 (0x65e6) | off | found |
| Private-Processing-Zeile "internal features" und Bestätigungsdialog | internal row | C+B | Einstellungszeile, die den TEE-Tier-Override auf STAGING setzt; Bestätigungsdialog nur für Mitarbeiter | AB 1777; Dialog braucht zusätzlich keinen Tier-Override, AI-TEE-Gruppen-ToS, Meta-AI-Bot in der Gruppe | hidden | found |
| Interne Zeile "Log out" (plus Legacy-Variante "[Internal][Old]") | internal row | C+B | Einstellungen > Konto Logout mit Behalten-oder-Löschen-Dialog | AB 16405 (0x4015) true und Primary-Logout-AB 28385 false; Legacy-Zeile, wenn 28385 aus ist | hidden | found |
| Meta-AI-Quality-Report-Icon | internal row | C+B | Bug-Icon in Titel-/Action-Bar des Side-Chats, öffnet das interne Bug-Formular mit Meta-AI-Flag | AB 23833 (0x5d19) / 0x5ad9 (23257) | off | found |
| Server-Länder-Override (Payments) | internal row | C+B | `PaymentsCountryManager` fragt den Server nach einem Länder-Override | AB 2945 | off | found |
| Internes Dogfooding der Business-Suche | internal row | C+B | Force-on-Override für die Business-Oberfläche in der globalen Suche | AB 6743 (0x1a57); optionaler String-Token 6744, Blocklist 6777 | off | found |
| Mitarbeiter aus Vorschlägen entfernen | internal row | C+B | Filtert Mitarbeiter-artige Kontakte aus dem Vorschlags-Ranking | AB 20700 (0x50dc) | off | found |
| Dogfood-gegatetes Instrumentation-Linking | internal row | C+B | Produktlinien-Gates der exportierten `InstrumentationAuthActivity` (Smart-Glasses-Companion-Registrierung, CRSC v3 / QR) | Server-AB plus vertrauenswürdiger Meta-signierter Caller, der die Extras `device_type` / `pairing_mode` sendet | off | found (gates), inferred (purpose) |
| Dogfood-Assets für animierte Emojis | test hook | C+B | Alternative Animations-Asset-IDs für reine Emoji-Nachrichten | AB 12495 (0x30cf); keine UI oder Build-Prüfung | off | found |
| `SAVE_CAPTURE_INTERNAL` | internal row | C+B | Kamera-Bild-Task speichert Aufnahmen an ein internes Ziel | nur AB 401; keine Build- oder Mitarbeiter-Prüfung | off | found |
| Hatch "[Debug Only]" Feed-/Goals-Tabs | debug UI | C+B | Debug-Tabs und -Screens (`HatchFeedActivity`, `HatchGoalsActivity`) in der Muse-Agent-Chat-Info | `isEnabled()` hart auf false kodiert: nicht aktivierbar | off | found |

### 3.2 Bugreporting und Diagnose

| Feature | Kind | APK | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|---|
| In-App-Bugreporting-Stack | internal row | C+B | `InAppBugReportingActivity`, `BugReportingCategoriesActivity`, `WAAIBugReportingActivity`; interne Variante (Kategorie "fishfooding", Schalter "feature in development"), Rage Shake, Upload-Worker, MEX-Submit-Mutation | Intern: AB 2090 (0x82a) + 18303 (0x477f); Rage Shake 4392 / 10127 (+ 19892 Bottom-Sheet-Variante); Help-Eintrag AB 18302; Offline-Block AB 18501 (Default `true`) | off | found (code), inferred (audience) |
| Cross-App-Bugreport-Bridge | dev tool | C+B | Exportierte `WhatsAppBugReportingBridgeActivity` lädt WhatsApp-Logs für Meta-First-Party-Apps hoch | Expliziter Intent plus Meta-Trusted-Caller-Prüfung | nur von Allowlist-Callern aufrufbar | found |
| Help-Gruppe "Share logs" | diagnostic | C+B | Versteckte Help-Zeilen: aktuelle Logs teilen (10 Min, 2 h), alle Logs, benutzerdefinierter Bereich | Versteckter ViewStub; AB-Gate | off | found |
| `DogfooderDiagnosticsActivity` | diagnostic | C+B | On-Device-Liste von Ghost-View-/Crash-Typ-Events plus Report-Submit (Präfix "[DogfooderDiagnostics]") | Kein Launcher und kein Event-Writer im Code | dormant | found |
| Labyrinth-Debug-Store | dev tool | C | Debug-Toasts und AB-40520/40521-Toggles für den Labyrinth-Stack (Nachrichten-Sync/Backup); Companion-Testnachrichtenpfad in `LabyrinthJniBridge` | Pref-Datei `labyrinth_debug`, Key `debug_toasts_enabled`; kein Writer | off | found |
| VoIP-Debug-/Mock-Params | test hook | C (native) | Native Struct-Felder mit Debug-/Mock-Semantik (Verbose-Logging, FEC-Entscheidungslog, Zeitreihen) | Lieferung aus Server-voip_settings inferred; Business-Lib gepackt | off | found (strings), inferred |
| VoIP-Call-Capture-Taps, Network Conditioner, Debug-Build-Prefs | diagnostic | C+B (native C) | Java hat die Empfängerseite eines Media-Dumps (RAW_CAPTURED, OUTGOING_ENCODED, ...); Conditioner-Getter sind native Stubs; `getDebugVoipRecord*`-Stubs liefern false | Native/server-gesteuert; kein Java-Trigger | off | found |
| Call-Debug-Overlay-Layout, AR-Engine-Debug-Overlay, Breakpad-Crash-Test-Hooks, verwaiste JNI-Exports | debug UI | C+B | Layouts/Natives ohne Java-Caller (`cycleDebugOverlaySetup`, `panicInRust()`, `sigsegvInRust()`) | Keine: konstant-aus-Argumente, kein Inflater | dead | found |
| Transparency-Debug-Key-IDs | test hook | C+B | libtransparency-Key-IDs `odml_debug`, `odml_staging`, `fa_job_debug` als Policy-Strings an `nativeVerifyTransparency` | Policy-String; Prod-Policy wird genutzt | prod | found |

### 3.3 Endpoint-, Tier- und Umgebungs-Overrides

| Feature | Kind | APK | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|---|
| TEE-Tier-Auswahl | endpoint override | C+B | Enum PROD / STAGING / DEBUG wählt Private-Processing-Endpoints; DEBUG über die UI nicht wählbar; 16 OHAI-Client-Policies (`WaTeeTLSSession`) | `pref_tee_tier_override` + AB 1777 | PROD | found |
| TEE-Cluster-Tier-Zuweisung | mechanism | C+B | App-State-Action `teeClusterAssignmentAction` (Feld 103) trägt Cluster-ID, Key, Tier-String; lokaler Override ist nur STAGING | Synchronisierte Action | PROD | found |
| TEE-Debug-Config-Overrides, Incognito-interne Einstellungen | dev tool | C+B | Lokale Overrides der TEE-Client-Config; interne Einstellungs-Activity für Meta-AI-Incognito | Master-Schalter plus Liste/Dialog; kein Writer für die Override-Pref | off | found |
| OHAI-Staging-Policies, Hatch-Chip-Allowlist-Envs | endpoint override | C (native) | libohai-Policy-Tabelle mit Staging-Einträgen; Umgebungsnamen für `HatchChipAllowlistVerifier` in libwhatsappmerged | Tier-Auswahl / native Config; Business-Libs gepackt | PROD / unknown | found (strings) |
| TEE-Fwdproxy-Property, E2E-Tigon-Proxy-Keys | endpoint override | C+B | Proxy-Host für den Tigon-HTTP-Client, den OHTTP/TEE-Traffic nutzt | Nur innerhalb des E2E-Modus (gegenüber Sweep korrigiert) | off | found |
| Voice-TEE-Staging-Endpoint | endpoint override | C+B | `VoiceTeeHttpSignalingHandler` kann einen Staging-Endpoint ansteuern | Guard-String, Tier-/E2E-gegated | off | found |
| Datei `debug_chat_host` | endpoint override | C+B | Überschreibt den Chat-Host bei jedem Connect | Serialisierter String in `<filesDir>` (braucht App-Data-Write) | absent | found |
| RN-Relay-Sandbox-Subdomain | endpoint override | B | `RelayAPIConfigModule.setSandbox("<label>")` schaltet den GraphQL-Host auf eine Sandbox-Subdomain | JS-seitiger Aufruf; Caller unbekannt | off | found (method), unknown (callers) |
| Pix-Sandbox-Passkey-RP, `RequestStream`-Sandbox-Stub | endpoint override | C+B | Sandbox-Relying-Party-Konstanten in `PixNativePaymentsEnabler`; Java-Stub der Sandbox-Auswahl des Realtime-Clients | Konstanten / Stub | off | found |
| Passkey-Dev-RP für Testnummern | test hook | C+B | Liefert eine Dev-WebAuthn-Relying-Party-ID, wenn die Account-Identität einem Testnummern-Muster entspricht (nur Mechanismus) | Account-Identitätsmuster | Prod-RP für normale Accounts | found |
| MobileConfig-Overrides-Tabelle | mechanism | C+B | Siehe §2.1 | Datei; kein In-App-Writer | off | found |

### 3.4 Test-Hooks und Harness

| Feature | Kind | APK | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|---|
| Meta-`EndToEnd`-Harness | test hook | C+B | Modus-Flags, Config-Loader, Test-Overrides; 13 referenzierende Klassen; Build-Typ-Flags zu Konstanten gefaltet | Property `fb.running_e2e`, oder root-eigener Marker + `e2e/config.json` (§2.4) | off | found |
| E2E-Modus-Effekte | test hook | C+B | Mock-In-App-Kauf (`is_mock_purchase`), Age-Collection-Skip, Header `X-FB-E2E-Config`, Synthetic-PCM-Flag. Die Allowlist `X/TAS`, die bei SSL-Fehlern `proceed()` aufrufen könnte, wird nie befüllt (Zweig wirkt unerreichbar); das Bloks-Payload-Size-Signal wird durch E2E unterdrückt, nicht aktiviert | E2E-Modus (§2.4) | off | found |
| Jest-E2E-Deep-Links, Coex-Reonboard-Jest-Flag | test hook | C+B / B | `wajest://`-Builder ohne Schema oder Activity; Business `CoexAutomaticReonboardingManager`-Test-Failure-Zweig | Inert; AB 22984 (0x59c8) | inert / off | found |
| MobileConfig-E2E-Test-Hooks, `REG_HTTP_MOCKING_ENABLED` | test hook | C+B | `sessionbasedMcE2ETestValues`, Prereg-Test-Read; AB 4126 hat nur einen Default-Tabelleneintrag und Mapping (kein Reader) | AB 0x7237 (29239) usw.; keine Build-Prüfung | off | found |
| Play-Billing-Test-Companion | test hook | C+B | Billing-Lab-Override-Client | Meta-Data `enableBillingOverridesTesting` (abwesend) | off, dead | found |
| `com.meta.testing`-Marker-App, `stella_debug`-Trust, Exopackage, Dextricks GK | test hook | C+B (stella C, teils B) | Siehe §2.5 | Marker-App / dev-signierter Build / GK-Dateien | off | found (code), unknown (device) |
| `debug.wa.*`-Property-Overrides | test hook | C+B | Osmosis-Verfügbarkeit und Erzwingen des parallelen Chat-Exports (reflektiver `SystemProperties`-Reader `X/05i`) | Shell-/Root-Property | unset | found |
| Bundle versteckter Debug-Prefs/-Extras | test hook | C+B | `debug_force_smb_intro`, `debug_afi_bypass_server_eligibility`, `debug_key_validity_ms` (tot), `debug_simulate_new_years_day`, Shared-Device-Prototyp (+AB 0x8669), Codec-Avatar-Consent, `skip_device_binding`, Muse-FAB-Forced-Pref, `extra_debug_skip_server_call` (C), `psp_test_tool_enabled` (C) | Prefs/Extras/Dateien mit je einem Read, kein Writer | off | found |
| Payments-Dogfood/-Mocking und Sandbox | test hook | C+B | `pref_dogfooding_enabled` / `pref_mocking_enabled` Länder-Support-Override (gehören zur Payments-Eligibility-Familie `X/15n`), `payments_sandbox` hängt `payment_dev_cycle=dev` an | Prefs, kein Writer | off | found |
| India-UPI-Test-Tooling | dev tool | C (B nur Menü-ID) | PSP-Test-Tool, Bill-Pay-Env, Skip-Prechecks-Props | Braucht menüergänzenden Code, der fehlt; AB Props | PSP-Tool off; Bill-Pay prod; Skip-Prechecks on | found |
| Garmin-WAG-Debug-Menü-Prop | test hook | C (Java) | `wag_enable_debug_menu` ist ein Boolean des Peripheral-Props-Sets, das an die Watch-App geliefert wird | Native Regeltabelle entscheidet | off | found / inferred |
| Hera `MockRawAudioSource/Sink`, `SocketClientTransport`-Fallback | test hook | C | Mock-Audio im Wearable-Stack innerhalb von libsmartglasses-bundle; Debug-Server-Socket-Service | Kein anderer Caller / dev-signiertes WhatsApp | off, dead | found (probe), inferred |
| Aletheia-Mock-/Lasttest-Request-Felder | dark feature | C+B | `AletheiaRequest` trägt `mockSoteriaLookup`, `loadTestQps`, `loadTestRunningPeriodInSec`; kein Client-Code füllt sie | keiner gefunden | unknown | found (sweep-level) |

### 3.5 Entfernt, tot oder inert (nur als Strings, Handler oder Ressourcen vorhanden)

| Feature | APK | Zustand | Tier |
|---|---|---|---|
| `DebugToolsActivity`, Wamo-Debug-Screens (inkl. `WamoStatusDebugActivity`), WAMO-Dogfooding-Hub (`wamo_dogfooding_hub_prefs`), Debug-Drawer-Pref-Registry, `com.whatsapp.debug.*` | C+B | Klassen in allen 16 Dex-Dateien jedes APK abwesend; Startstellen und Menü-Handler bleiben (`RegisterPhone`, `RegisterName`, Contacts-/Home-Menüs, ein "BCall"-Bubble-Click mit ungeschütztem `startActivity` auf eine abwesende Klasse) | found |
| `ManagedAccountDebug*Activity` ("Debug Connections", Passcode-Auth-Test) | C+B | Vorhanden, kein Launcher; nur expliziter Intent | found |
| Einstellungen-Zeile "[Internal] Debug" | C+B | ViewStub nie inflated | found |
| Verwaiste Debug-Ressourcen (Call-Overlay-Layout, "[Internal] Set location to Colombia", Sticker-"[DEBUG]"-Tools, Zoom-Controls) | C+B | Kein Inflater/Caller | found |
| Menüpunkt "Debug IG Native Auth" (AB 26751 für Native Auth selbst) | B | Unsichtbarer Punkt; kein Code macht ihn sichtbar | found |
| Menüpunkt "Email Debug logs" | B | Braucht optionales DI-Binding 0x21f; keine Implementierung im Build | found + inferred |
| `override-abprops`-Link, Jest-Links, Bug-Bash-Varianten-Applier | C+B | Siehe §2.3 | found |
| `SqliteShell`-Reparatur | C+B | Kein Dev-Feature: gewöhnliche DB-Recovery beim Backup-Restore | found |

### 3.6 Business-only-Features

| Feature | Kind | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|
| React-Native-`DevSettingsActivity` ("Debug Settings") | dev tool | Stock-RN-`PreferenceActivity`; RN-Webview-Debug- und RTL-Test-Props | Nur expliziter Intent (`exported=false`, kein Filter) | off | found |
| Insights-v2-LIVE/MOCK-Quelle | test hook | `MockMetricsSource`; MOCK-Auswahl wirft im Release | Dev-UI (tot) | nur live | found |
| Organize-your-day-Mock-Szenarien, Fake-Maiba-Termin-/OAuth-Repos | test hook | Param `mock_scenario` an `MaibaReviewChatsActivity`, Fake-QP-Quelle, Routen `/appointments/mock` | `whatsapp-smb://biz-ai-hub/...` | off / no-op | found |
| BBPro-Skip-Send-Delay | dev tool | Überspringt die Verzögerung des "For you"-Broadcast-Karussells | Versteckte Menü-IDs 100+ schreiben eine Pref | off | found |
| CTWA-Debug-Qualitätsumfrage, AE-Precheck-Override, Maiba-Education-Banner-Overrides | test hook | Erzwingen Umfrage / nicht-eligible Precheck / Kadenz | Debug-Prefs, kein Writer | off | found |
| Maiba "Test your AI"-Demo-Modus (`MaibaDemoModeActivity`), Google-Profil-Demo-Flow | dark feature | Für die Produktion vorgesehene simulierte Agent-Konversation; Compose-Screen "Demo flow - production will use Google OAuth" mit "Mock multiple locations" | Server-gegated / Gate unbekannt | unknown / off | found |
| Biz-Alerts-UI-Debugging-Modus | ab prop | `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (sic), im Alerts-Repo gelesen | Server-AB | off | found (sweep-level) |

### 3.7 Keine Dev-Features (nicht unter Debug ablegen)

`ab-props`-Prefs, AB-Refresh-/Rollback-/Read-Pfad, QPL-Internal-Tester-Tagging, Produktions-URL-Schemata (58 Hosts), exportierte Linking-Einstiegspunkte für Allowlist-Meta-Apps (`WFL_IPC`), Instrumentation-Bridge für Meta-First-Party-Clients (Smart Glasses), `Billing BUAT`-RN-Routen, Nutzer-Proxy-Einstellung, Network Security Config, `SqliteShell`-Reparatur, Play-Installer-Gate. Urteil pro Deep-Pass: Produktion oder Infrastruktur.

---

## 4. Features, die existieren, aber nicht an sind

Ausgelieferter Code mit einkompiliertem Default aus, Kill-Switch oder ohne erreichbaren Einstieg. "Turn-on" = was der Code verlangt; ob irgendein Account es erhält, ist `unknown`.

| Feature | APK | Gate | Was der Code verlangt | Default | Tier |
|---|---|---|---|---|---|
| KI-Sticker ("Imagine") | C+B | AB 0xa3c8 (41928) | Server true, Bot-Terms akzeptiert, Eligibility-Query eligible; Ops `AiStickerImagine*` neu in 2.27.2.2 | off | found |
| Caravan "Travel eSIM" | C | `X/Bo6.A00` (optionales Modul gebunden, kein Minderjähriger, AB 0x9ac6 / 39622; Detail-Screen 0xada7) | Server-Eligibility ELIGIBLE; `whatsapp://caravan` beendet sich, solange aus | off | found |
| Gruppen-Muse-Agent | C+B | `X/2ML.A08` isGroupMuseMemberAccessEnabled; AB 33864 (prod false), 37866 | Server schaltet Props um; jedes Mitglied braucht einen ausreichend neuen Client | off | found |
| Muse-Invite-Code-Onboarding / Upsell | C+B | AB 0xb501 (46337), 0x98d8 (39128), 0x93e7 (37863) | Server; viele Eligibility-Ablehnungen (under_18, business_app, companion_device, ...) | off | found |
| Hatch-(Muse-)Agent-Suite | C+B | 50 Activities (`exported=false`); 9 `ai_hatch_*`-Flags an AB-Codes gebunden (z. B. 37223, 37854, 38652, 39093); Debug-Default-true für 36472, 36027 ist tote Daten | Server | off | found (existence), inferred (purpose) |
| Channels-zu-Chats-Migration | C+B | AB 37159 (0x9127) true und 0x9129 (37161) false; Snapshot `NewsletterMigrationDestinationsQuery` | Server | off | found |
| Aura / WhatsApp Plus / Meta One | C+B (Promo C) | AB 23270 (0x5ae6) an, Kill-Switch 28345 (0x6eb9) aus; Props pro Benefit | Server pro Account/Promo | off | found |
| Meta-AI-Incognito-Chat | C+B | AB 29865 (0x74a9) und Session-Manager; Links `whatsapp-consumer://incognito`, `whatsapp-smb://incognito` | Server | off | found |
| Android-Auto-`CarAppService` (2 Services) | C+B | `enabled=false`; `CarServiceEnabler` (Gearhead-Check) | Runtime-Enabler plus AB | off | found |
| Meta-AI-Einstiegspunkte (Tile, Text-Action, Widget; 5 Komponenten) | C (B leere Stubs) | Deaktivierte Komponenten, von Reconcilern umgeschaltet | Runtime-Reconciler, AB | off | found |
| Android-zu-iOS-Export (`ExportMigrationActivity/Provider`, Move-to-iOS-Handshake) | C (B nur Code) | Deaktivierte Komponenten | Runtime-Enabler / AB | off | found |
| Code-Linking-Deep-Link | C+B | Nonce `adl_deep_link_nonce` nur von Consumer `/altLinkingPrefillRequest` erzeugt | Consumer-Flow | off | found |
| Shared-Device-Onboarding ("[Internal test]"-Text) | C+B | AB 0x8669 (34409) plus Extra `debug_shared_device_prototype` | Server plus Extra | off | found |
| Semantic-Search-Embeddings | C+B | AB 0x62cf (25295): Indexing-Job für Kontaktnamen-Embeddings | Server | off | found |
| History Sync on demand (Android-Beta) | C+B | AB 0x1027 (4135) Beta-Variante oder 0xd09 (3337) | Server; Primary beantwortet die Anfrage eines Linked Device und annonciert `history_sync_on_demand` | off | found |
| CAWC-Beta-Testzweig | C+B | AB 20087 (0x4e77) und ein Call-Option-Ad-Link | Experimentzweig im Call-Link-Flow der Click-to-WhatsApp-Ads (Rollout-Benennung, keine Nutzer-Beta) | off | found |
| Usernames (anlegen, reservieren, suchen) | C+B | AB 4745, 20189, 15956 | Server | off | found (sweep-level) |
| Listen-Zeitplan | C+B | Deskriptor 47577 (0xb9d9); Sync-Action `labelScheduleAction` (105) | Server | off | found (sweep-level) |
| Business: Maiba-KI-Suite (53 Komponenten), Coexistence, Meta Verified, BBPro | B | AB pro Feature, meist Default false; Einstieg `whatsapp-smb://biz-ai-hub` | Server | off/unknown | found |

**Kill-Switches mit ausgeliefertem Default `true`** (Feature bleibt an, bis der Server sie umlegt): 50 Props mit KILL/KILLSWITCH im Legacy-Namen (z. B. 1934, 2337, 4015, 11985, 24866; Polarität an jeder Read-Site nicht geprüft), 0x72bc (AFI-Bypass-Kill-Switch), 17586 `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION`, 23916 DCC-Cert-Check (kein Reader), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED`.

---

## 5. Consumer vs. Business

Gleicher Code, andere obfuskierte IDs. AB-Default-Tabellen sind wertgleich außer Code 45720. Geteilt: `EndToEnd`-Harness, AB-Maschinerie, TEE-Tier-Store, Bug-Bash, Bugreporting, Backup-/ManagedAccount-Debug-Activities, das entfernte Debug-Modul. Manifest: 1.122 Consumer- / 1.304 Business-Komponenten; 306 nur Business, 124 nur Consumer. GraphQL: nur Business 234 Ops, nur Consumer 28. AB-Reads: nur Business 546 Codes, nur Consumer 298, geteilt 4.250.

| Nur in Business | Nur in Consumer |
|---|---|
| React-Native-Stack: `DevSettingsActivity`, `RelayAPIConfigModule.setSandbox`, RN-Webview-Debug-/RTL-Hooks | Labyrinth-Debug-Store und Companion-Testnachricht |
| Insights LIVE/MOCK, Organize-day-Mock-Szenarien, Fake-Maiba-Repos | Caravan Travel eSIM |
| Maiba "Test your AI", Education-Banner-Overrides, BBPro-Skip-Delay, CTWA-Debug-Umfrage, AE-Precheck-Override | Hera/ARCI-Wearable-Log-Erhöhung (AB 9245), `MockRawAudioSource/Sink`, Garmin-WAG-Regeltabelle in Java, `SocketClientTransport`-Debug-Server-Fallback |
| "Debug IG Native Auth", "Email Debug logs", Google-Profil-Demo-Flow, Coex-Reonboard-Jest-Flag, Biz-Alerts-UI-Debugging | India-UPI-Test-Tool-Pref `psp_test_tool_enabled` (B: nur Menü-ID und Handler) |
| Registrierungsmeldung "beta is full" (Server-Code 0x11, Limited Release, Registrierungs-Handler `X/FOv`) | `PmaGraduationNuxActivity`-Debug-Skip, iOS-Export-Activity/-Provider, Orbit-/Pixel-Provider-Komponenten |
| `platform=smba` in der Experimentation-Map; `largeHeap` true | Meta-AI-Tile-/Text-Action-Reconciler laufen tatsächlich (Business: leere Stubs) |

Unterschiede in der Beta-Mechanik:

| Punkt | Consumer | Business |
|---|---|---|
| Early-Access-(Oxygen-)Opt-in | Funktional, wenn AB 22039 true und eine AppManager-Geräte-ID existiert | Gleicher Screen; Opt-in/-out/Availability-Coroutinen loggen bedingungslos "no AppManager device ID, device cannot enroll"; Literal `wa_public_beta` fehlt im Business-Smali |
| "Leave Testing Program" im Ablauf-Dialog | Immer gezeigt (`X/IWu` setzt sichtbar) | Versteckt (`X/FKY` setzt GONE) |
| Ablauf-Konstante | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC |
| Dogfood-Link | Short-Link `df_android` | Short-Link `df_smb` |
| Native Seite | Ghidra-Dumps von 89 Libs | Im Superpack gepackt, `unknown` |

---

## 6. Beta-Programm und Ablaufmechanik

### 6.1 Woran dieser Build als Beta erkennbar ist

| Marker | Wert | Tier |
|---|---|---|
| About-Screen | "Version 2.27.2.2 (Beta)" (Compile-Time-Literal) | found |
| Experimentation-User-Info-Map | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | found |
| Telemetrie | `app_is_beta_release` | found |
| Bug-Bash-Mindestversions-Matching | Kodiert Plattform `android`, Build-Typ `beta`, Versions-Literal `2.27.2.2` hart | found |
| Deep-Link-Reject-Pfad | Sendet `release_channel "BETA"` | found |
| Server-Universen | Namen wie `*_android_beta_universe` in der ~390 Einträge großen Tabelle `X/ZBp`; wie der Server `release_channel=beta` auf Zuweisungen abbildet | found / unknown |
| Support-E-Mail | Betreff "Question about WhatsApp (Beta) for Android" (Business "...Business (Beta)..."); zusätzliches CC nur, wenn AB 0x680 true ist | found (sweep-level) |

### 6.2 Opt-ins und Programme

| Feature | Kind | APK | Was es tut | Wie aktiviert | Default | Tier |
|---|---|---|---|---|---|---|
| Early Access (Oxygen-Opt-in) | beta program | C funktional, B Stub | Einstellungen "Early access to features" (`SettingsEarlyAccessActivity`), Schalter "Join the beta program": GraphQL `OxygenChannelOptInMutation`, `group_identifier=wa_public_beta`, `package_name=com.whatsapp`; Opt-out über `OxygenChannelOptOutMutation`; Erfolg speichert `early_access_enabled` | Zeile wird allein bei AB 0x5617 (22039) inflated; Einstellungs-Suche-Eintrag hat ein zusätzliches Sichtbarkeits-Gate; Geräte-ID von Meta AppManager (Pref `preloads_app_manager_id` oder Content-Resolver `attribution_json`), keine ID = Enrol abgebrochen | hidden | found (structure), inferred (effect) |
| Zeile "Join Beta" / "Become a dogfooder" | beta program | C+B | `WDSListItem` (Icon `wa_ic_science`, Subtext im Code gesetzt), öffnet einen externen Meta-Short-Link; meldet in der App nichts an | AB 0x5926 (22822) true AND 0x5617 false; keine Mitarbeiter-Prüfung | hidden | found |
| Bug-Bash-Session | beta program | C+B | Interne QA: tritt einer Session für ein Feature bei, taggt Bugreports (`key_bug_bash_feature_id`), zeigt den Schalter "feature in development" | Siehe §6.3 | off | found |
| Companion-/Web-Beta | beta program | C+B | Primary annonciert Capability-Strings (`is_primary_beta_build`, `external_web_beta_opt_in`, `history_sync_on_demand` bei AB 4135/3337 true); App-State-Action `external_web_beta` (`ExternalWebBetaAction{isOptIn}`, `SyncActionValue`-Feld 40) von einem verknüpften Web-Beta-Client | Mutation kommt von einem Linked Device; nichts auf dem Telefon sendet sie; das telefonseitige AB-3530-Gate hat keinen Literal-Reader | unknown | found |
| Button "Leave Testing Program" | beta program | C (B hidden) | Öffnet `https://play.google.com/apps/testing/<package>` aus dem Ablauf-Dialog; auch in 2.25.20.83 vorhanden, also geteilter Code, kein Beleg für einen Play-Beta-Track | Auf jedem Consumer-Ablauf-Dialog gezeigt; kein Schalter | off bis Ablauf | found |

### 6.3 Bug-Bash-Codepfad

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

Varianten-AB-Props werden geparst und persistiert, aber nie gelesen (`BugBashVariant.abProps` nur vom Link-Parser und Serializer referenziert). Jeder kann den Link auslösen (exportierter Alias, keine Source-Prüfung), aber für nicht-interne Accounts liefert der Classifier keine Route; die Wirkung für interne Accounts beschränkt sich auf Tagging (inferred).

### 6.4 Build-Ablauf (gewöhnlicher "Roadblocks"-Mechanismus, nicht nur Beta)

| Schritt | Detail | Tier |
|---|---|---|
| Priorität des effektiven Ablaufs | Pref `software_forced_expiration` (> 0), sonst `client_expiration_time` (> 0), sonst einkompilierte Konstante (`X/0A7.A00`, Business `X/09v`) | found |
| Einkompilierte Konstanten | Build-Zeit 2026-12-16 06:05:08 UTC; Ablauf 2027-02-01 06:05:08 UTC (Business beide 06:06:54); genau 47 Tage | found |
| Verbleibende Zeit | 33 Tage am 2026-12-30; 32 Tage am Report-Datum (Arithmetik) | found |
| Clock-wrong-Dialog | Gespeichertes `clockWrongDate` existiert, oder Uhr vor Build-Zeit, oder mehr als 365 Tage nach Ablauf | found |
| Dialog-Reihenfolge auf Home | Clock wrong, dann expired (`SoftwareExpiredDialogFragment`: "became out of date", "Download" öffnet Play), dann about-to-expire (letzte 3 Tage, Schwellen {1,2,3}, höchstens eine Warnung pro 24 h via `software_expiration_last_warned`, gebaut in `X/JNI`) | found |
| Weitere Caller der Ablaufprüfung | Registrierungs-Screens, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`; Verhalten jedes einzelnen nicht verfolgt | found (list), unknown (behaviour) |
| Server-erzwungener Ablauf | Login-`failure` mit Reason 405 und Attribut `t` (Sekunden) schreibt `software_forced_expiration` (kann jedes Datum setzen); ein `ib`-Kind `client_expiration` mit `t` schreibt `client_expiration_time` (kann nur verkürzen, mindestens 3 Tage in der Zukunft, widerrufbar); hängende DB-Migration setzt jetzt + 14 Tage. Beide Prefs werden nach App-Update entfernt (`Roadblocks/onAppUpdated`) | found |
| Vergleich mit 2.25.20.83 | `app_build=release`, Ablauf Basis + (90 + k) Tage mit einem Telefonnummern-Jitter; 2.27.2.2 hat eine einzige Konstante 47 Tage nach Build. Kurze feste Lebensdauer passt zu einem Beta-Kanal | found (facts), inferred (reading) |
| Telemetrie | WAM-Event `client_expiry_*` im Ablauf-Dialog gebaut, gegated durch AB 0xce3 | found |

---

## 7. Gotchas und wichtige Unterscheidungen

| Symptom / Verwechslung | Ursache | Lösung |
|---|---|---|
| "debug view" in einem Flag-Namen bedeutet eine UI | Namen sind Legacy-Katalognamen; z. B. AB 9245 erhöht die Wearable-Log-Verbosity, es existiert keine View | Den Reader-Code lesen, nicht den Namen |
| Ein im Katalog gesehener AB-Prop-Name wird als 2.27.2.2-Fakt genommen | Namen stammen aus 2.26.35.8, über den Code verknüpft; 56,3 % der Codes haben keinen Namen | Den Code zitieren (found), den Namen als inferred |
| "Debug default" weicht im Deskriptor von prod ab, also aktiviert der Debug-Build es | Der Debug-Slot wird im Release nie gelesen | 1.108 abweichende Deskriptoren als tote Daten behandeln |
| `ab-props`-Prefs werden als lokale Override-Datei behandelt | Sie sind der Cache der vom Refresh geschriebenen Serverwerte | Kein Dev-Override |
| `mc_early_access` / `early_access_snapshot` als Beta-Opt-in genommen | Namenskollision: es ist ein MobileConfig-Snapshot | Der Opt-in-Zustand ist `early_access_enabled` |
| `whatsapp://bugbash` soll eine Session starten | Classifier verwirft diese Form; nur die Web-Form mit einem Pfadsegment erreicht Route 0xEA, und nur für AB-1777-Accounts | Siehe §6.3 |
| `override-abprops`-Link soll AB-Werte anwenden | Route 0x9a leitet an ein No-op-`finish()`; Tag `abprop_override_not_allowed` ist Klassifikation, kein Logging | Inert |
| Ein Handler-String impliziert einen erreichbaren Debug-Hub | Handler (`menuitem_debug_new`, WAMO-Hub) zeigen auf Klassen, die in keinem Dex vorhanden sind | Abwesend = hier nicht aktivierbar |
| Pref mit Reader ist ein Schalter, den Nutzer umlegen können | Kein Writer in der App; braucht Zugriff auf app-privaten Speicher | Inerter Hook |
| `pref_skip_cert_verification` ist ein Zertifikats-Bypass | Gelesen und verworfen; natives Flag verfolgt, in diesem Build kein aktiver Bypass | Kein Schalter |
| Network Security Config als Beweis für Interception gelesen | Nur statische Config (User-CA-Anchors mit `overridePins`, Cleartext in base-config); seit 2.25.20.83 vorhanden | Kein Traffic beobachtet; Noise-Socket nicht abgedeckt (inferred) |
| TEE-Fwdproxy-Property funktioniert eigenständig | Wird nur innerhalb des E2E-Modus abgefragt | Braucht zuerst den E2E-Modus |
| E2E-Modus "aktiviert" Payload-Warnungen / SSL-Proceed | Bloks-Payload-Size-Signal wird durch E2E unterdrückt; `X/TAS`-Allowlist nie befüllt | Im Deep-Pass korrigiert |
| "Leave Testing Program" beweist einen Play-Beta-Track | Gleicher Code in 2.25.20.83; Business versteckt den Button | Geteilter Code |
| "Maiba Test your AI", Billing-BUAT-Routen, Instrumentation-Bridge als Dev-Tools | Produktions- oder Meta-First-Party-Interop-Oberflächen | Keine Dev-Features (§3.7) |
| Business-Native-Aussagen | Business-`libs.so` nicht entpackt | `unknown` |

### 7.1 Wichtige Unterscheidungen

- Einkompilierter Default vs. Live-Wert: jedes "off" hier ist der einkompilierte Default; der Serverwert pro Account ist `unknown`.
- Vorhanden vs. erreichbar vs. aktiviert: Manifest-/Klassen-Präsenz, ein Writer-Pfad und ein AB-Gate sind drei getrennte Prüfungen; die meisten Zeilen scheitern an der zweiten.
- Mitarbeiter-/Internal-Tester-Flags vs. Nutzer-Opt-ins: AB 1777/2945/1570/12978/13886/549 schalten interne Zweige frei; AB 22039/22822 steuern die zwei nutzersichtbaren Zeilen.
- Beta-Flavour vs. Beta-Kanal-Mitgliedschaft: Konstanten lassen den Build sich selbst als Beta ausweisen; der Oxygen-Opt-in ist ein separates, verstecktes, nur-Consumer-Programm.
- Build-Ablauf ist ein Produktionsmechanismus; nur die 47-Tage-Lebensdauer ist Beta-artig.

---

## 8. End-to-End-Abläufe

### 8.1 Wie eine gegatete Debug- oder interne Oberfläche erreicht wird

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

### 8.2 Test-Infrastruktur-Pfad (für Nutzer nicht erreichbar)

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

### 8.3 Ablauf-Lebenszyklus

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

## 9. Grenzen und Unbekanntes

### 9.1 Was kein statischer Pass hier schließen kann

- Welche Accounts irgendeinen der obigen AB Props erhalten, und wann. Jedes "off" ist ein einkompilierter Default.
- Ob ein interner oder Meta-signierter Build das entfernte Modul `com.whatsapp.debug.*`, `DogfooderDiagnosticsActivity`-Events oder einen Handler für Route 0x9a wiederherstellt.
- Grammatik der Datei `mc_overrides.json` / nativen MobileConfig-Override-Datei, und wer sie auf einem von Meta provisionierten Gerät schreibt.
- Native Wirkung von `e2e_inject_synthetic_pcm`; VoIP-Debug-/Mock-Param-Defaults (`libwhatsapp.so` / `libwhatsappmerged.so` haben keinen Ghidra-Dump); alles Native in Business.
- Welche Geräte die AppManager-ID tragen, die der Oxygen-Opt-in braucht, und ob Play für diese Pakete einen Testing-Track listet.
- Namen der meisten AB-Codes oberhalb von etwa 27.000 (kein Legacy-Katalogeintrag); 13.141 Nur-Default-Codes werden eventuell dynamisch oder über JNI gelesen.
- Serververhalten für `is_mock_purchase`, `X-FB-E2E-Config`, `payment_dev_cycle`, `supportsPAA` und ähnliche Testmarker.
- Ob Release-Channel-Builds eine andere Network Security Config ausliefern (kein Store-Build von 2.27.x wurde verglichen); ob das User-CA-Trust beabsichtigt ist.
- Fallback-Reihenfolge in `X/07T.A08`; Business-Oxygen-Bezeichner (keine im Klartext).
- Verbindung zwischen dem Business-Reason-String `limited_release` und Registrierungscode 0x11 (nicht verfolgt).

### 9.2 Methodengrenzen

- Nur statisch (apktool Smali/Res/Manifest plus Native-Strings und Ghidra-Dumps für Consumer). Keine Laufzeit, kein Server, kein beobachteter Traffic.
- 349 Feature-Keys: 240 tief verifiziert in 40 Gruppen mit einem Skeptiker-Pass; 109 blieben auf Sweep-Ebene (einzelner Reader, nicht gegengeprüft). Das verworfene Set wird durch Wiederholen des Merge rekonstruiert, einige Grenz-Keys können also falsch einsortiert sein.
- 234 Summary-Zeilen im Research archive fallen zu den oben genannten eigenständigen Features zusammen; von verschiedenen Deep-Gruppen gesehene Duplikate wurden gebündelt.

### 9.3 Nur Sweep-Ebene (nicht vom Skeptiker verifiziert)

| Punkt | Was der Sweep fand | Tier |
|---|---|---|
| Log-Level hart auf 4 | `Application.attachBaseContext` setzt `Log.level=4` bedingungslos, schreibt einen Header `logfile version=2.27.2.2 level=4`; kein Runtime-Schalter | found (single reader) |
| Debug-Info-Log-Uploader | `X/18P` (Business `X/180`) baut `debuginfo.json` plus `logs.tar.gz`, lädt zum Endpoint `wa_clb_data` mit `is_internal` hoch; Extras hängen von AB 1777, 2090, 2945, 10127, 12978, 13007 ab | found (single reader) |
| Server-Push-Log-Trigger | Stanza-Tag-ID 0xeb mit Kind `log` (`bug_id`, `is_bug_reporter`) lässt den Client einen Diagnose-String bauen; keine Nutzeraktion | found (single reader) |
| QPL-interner Upload | `QPLUploadWorker` postet an `wa_qpl_data` mit `is_employee` / `is_tester` | found (single reader) |
| ANR / OOM / Breakpad | `SigquitBasedANRDetector` (Installation durch AB 36088 gegated), OOM-Heap-Dump-Handler (Bedingungen im Code), Breakpad über libessential; `os-exitinfo`-Capture AB 7771 | found (single reader) |
| Profilo-/Loom-Tracing | AB 11667 (0x2d93) `PROFILO_PROFILING_ENABLED`; 11 `libprofilo*.so`; Chat-Open-Loom AB 5233 | found (single reader) |
| Syncd-Debug-Daten | AB 6614 `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, AB 624 `MD_INTERNAL_APP_LOG` | found (single reader) |
| Weitere Diagnose-AB-Props | 7287 sichtbarer Message-Drop-Platzhalter (nur intern), 25217 Pathfinder-Debug-Toast, 4725 ACE-Umfrage-Debug-Info, 17974 Conversation-Logging-Out-of-Order, 4435 / 7999 ADB-State-Registrierungs-Flags, 25812 optimiertes Log-to-File, 9591 WorkManager-Logs, 22590 `USE_TEST_AGE_SIGNAL` (Fake-Play-Age-Signals-Manager), 24042 TEE-Testrequest in zufälligen Intervallen | found (single reader) |
| Fingerprint-Detektoren | Emulator-/Custom-ROM-/su-Marker und androidx-Espresso-/Robolectric-/Monkey-Erkennung für Reports gesammelt; Probes laufen automatisch, keine Schalter | found (single reader) |
| Falco- und Canary-Natives | `FFSingletonJNILogger`-Debug-Config-Natives (Server-Direktive; kein WhatsApp-seitiger Caller verfolgt); `getCanarySentinelDirectory` (AB 0x7b47 / 31559) | found (single reader) |
| androidx-Receiver | `ProfileInstallReceiver`, `WorkManager DiagnosticsReceiver` exportiert, durch `android.permission.DUMP` geschützt | found (single reader) |
| Weitere Dark Features | UPI-Bill-Checkout (Indien), Me-Tab (AB 4023), Account-E-Mail-Badge, Smart-Glasses-Calling, Orbit-Companion-Link-SSO (AB 0x9491 / 38033), Activation-Sandbox-Anti-Spam (AB 27506), Business-Holdouts (AB 36764), Group-Ack-MEX-Migration (AB 45522) | found (single reader) |
