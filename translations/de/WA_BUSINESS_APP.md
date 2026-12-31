<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp Business-App — Full RE Report
**Version:** 2.27.2.2 (Consumer und Business, gleicher Build; frühere Punkte inline getaggt 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6) | **Datum:** 2026-12-31
**Umfang:** struktureller Diff der WhatsApp-Business-APK (`com.whatsapp.w4b`) gegen Consumer-WhatsApp (`com.whatsapp`) über fünf Build-Paare (2.26.37.6 bis 2.27.2.2) — Business-exklusive Package-Roots, der React-Native-Stack, Native-Library-Diff, GraphQL/MEX/`www`/`facebook-schema`-doc_id-Katalog-Asymmetrie, Permission-/Manifest-/Asset-Diff, Wire-Level-Parität (Namespaces, `Message`-Container), Business-only- und Consumer-only-Developer-/Debug-/Mock-Oberflächen, server-gegatete Business-Features mit Default aus; Abgrenzung zur WhatsApp Business API/Cloud API und zum Managed Account

---

## 1. Überblick

WhatsApp Business ist eine eigenständige App (`com.whatsapp.w4b`), kein Modus-Umschalter innerhalb von Consumer-WhatsApp. Sie teilt sich den Signal-Protocol-Kern, den Noise-Transport und den Großteil der Chat-UI mit Consumer-WhatsApp, bringt aber ihren eigenen Package-Satz für Business-only-Features mit und bündelt eine Abhängigkeit — eine vollständige React-Native-Runtime —, die Consumer überhaupt nicht mitführt.

Dieser Report deckt nur die **App selbst** ab, als APK gegen Consumer-WhatsApp diffed. Das ist eine andere Achse als zwei weitere "business"-nahe Konzepte, die in diesem Repo bereits dokumentiert sind:

| Konzept | Was es ist | Report |
|---|---|---|
| **WhatsApp-Business-App** (dieser Report) | Eine eigenständige Client-APK (`com.whatsapp.w4b`), die ein Unternehmen auf einem Handy installiert, mit eigener UI für Katalog, Labels, Abwesenheitsnachrichten, Ads | hier |
| **WhatsApp Business API / Cloud API** | Server-seitige Infrastruktur, die die Nachrichten einer Business-Nummer hostet/relayt, anstatt oder zusätzlich zur Business-App genutzt; in jedem Client nur über Verified-Name-Zertifikatfelder (`host_storage`, `actual_actors`, Issuer-Präfix `smb:`/`ent:`) und `business_state_id`-Coexistence-Banner erkennbar | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | Das eigene Consumer-Konto eines Minderjährigen, von einem Elternteil/Erziehungsberechtigten überwacht (`ManagedAccount*`/PAA/PMA/PMTA); unabhängig von beiden Business-Konzepten, es gibt kein "managed"-Label für den Business-Fall | `WA_MANAGED_ACCOUNT.md` §1-8 |

Ein einzelnes Unternehmen kann alle drei kombinieren: die Business-App auf einem Gerät betreiben, Teile seines Traffics an einen Cloud-API-Anbieter delegieren (Coexistence), während das Konto des Chat-Partners ein gewöhnliches Consumer-Konto ist. Siehe §9, wie diese zusammenspielen.

Evidenzquelle: ein statischer Package-/Asset-/Manifest-Diff zwischen `WA-Business_2.26.45.7.apk` und `WhatsApp_2.26.45.10.apk` (aktuelles Beta-Paar zum Diff-Zeitpunkt, kein Version-über-Version-Vergleich). Kein vollständiger jadx-Decompile wurde auf einer der beiden Seiten durchgeführt (harte Sicherheitsregel); alle Befunde unten liegen auf apktool-Smali-Baum-, Asset-JSON- und Reconstruct-Manifest-Ebene. Tiers folgen `found`/`inferred`/`unknown` gemäß dem Evidence-Contract des Research archive.

**2.27.2.2-Refresh (2026-12-31):** beide Apps auf `2.27.2.2` neu gediffed (versionCode `270200200` bei beiden, `com.whatsapp` vs `com.whatsapp.w4b`), nur statisch (apktool-Smali-/Assets-/Manifest-Bäume, Research archive-Proto-Extraktion); nichts `tested`. Zahlen unten behalten ihren 2.26.45.x-Wert, wo nicht neu gemessen, und tragen ein Inline-Tag `(2.27.2.2: ...)`, wo neu gemessen. Nur der Native-Library-Diff (§4) konnte für den Business-Build nicht wiederholt werden und bleibt auf seinem 2.26.45.x-Wert. Die Abschnitte 1.1, 2.4, 4.1, 5.4, 6.1-6.4 und 10-12 ergänzen die versionsübergreifende Business-vs-Consumer-Reihe des Research archive (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) und den Developer-/Beta-/Debug-Sweep von 2.27.2.2; stichprobenartig gegen die apktool-Bäume von 2.27.2.2 geprüft (`debuggable="false"` in beiden Manifesten, `DevSettingsActivity` im Business-Manifest deklariert, `MOCK Insights data requires a Debug build` und `sandbox_subdomain` im Business-Smali, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` nur im Business-`facebook-schema`-Katalog).

### 1.1 Versionsübergreifender Vergleich — found

Fünf Build-Paare wurden vom Research archive statisch verglichen (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Nur 2.26.37.6 und 2.27.2.2 sind Paare mit gleichem Build (identischer `versionCode`); in den anderen sind die beiden Varianten verschiedene Builds, einige Deltas sind also Build-Versatz, keine Varianten-Divergenz.

| Item (Consumer / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Paartyp | gleicher Build, `263700603` | gemischt, `263801000` / `263900300` | gemischt | gemischt, `264900606` / `264900503` | gleicher Build, `270200200` |
| targetSdk | 36 | 36 | nicht erfasst | 37 | 37 |
| Smali-Klassen | 101.386 / 110.305 (+8,8 %) | 103.081 / 112.850 (+9,5 %) | nicht gezählt (Package-Pfad-Verz. 3.710 / 4.281) | 140.476 / 133.520 (Business kleiner: Build-Versatz) | 139.079 / 146.984 (+5,7 %) |
| `mex`-Ops | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| `wamo`-Ops | 23 / 23 | 22 / 22 (1 geteilter `doc_id`-Versatz) | 22 / 22 | 22 / 22 | 22 / 22 |
| `_client-persist`-Einträge | 52 / 52 | nicht gelistet | nicht gelistet | 57 / 57 | 57 / 57 |
| `www`-Ops | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` Business-only / Consumer-only | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| `facebook-schema`-Ops | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` Business-only / Consumer-only | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (abgeleitet) | 230 / 6 |
| `com/whatsapp/*` Business-only / Consumer-only (Zählweise je Pass verschieden) | 44 / 10 | 43 / 9 | 45 Roots / nicht gelistet | 48 / 13 | 53 / 14 |
| `Message`-Container-Felder | 110 in beiden | nicht geprüft | `unknown` (Proto-Stufe fehlgeschlagen) | 119 in beiden | 119 in beiden |
| `xmlns`-Literale | 30 / 31 | 30 / 31 | nicht geprüft | 29 / 30 | 29 / 30 |
| Business-only-`<service>` | keiner | keiner | nicht geprüft | `SmbLinkingService` | `SmbLinkingService` |

Lesart: `mex`/`wamo`/`_client-persist` bleiben in jedem Paar identisch; die Business-spezifische Oberfläche sitzt in `facebook-schema` (Business-only-Ops 188 bis 230 über die Reihe) und in Code-Packages; die Wire-Ebene (§10) divergiert nicht. Unterschiede der `doc_id` bei geteilten Ops treten nur in gemischten Paaren auf: 3 Ops bei 2.26.38.10 / 2.26.39.3 (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, Build-Versatz) und 0 bei 2.27.2.2.

---

## 2. Package-Ebenen-Diff — found

Vergleich jedes Verzeichnisses unter `smali*/` in jedem apktool-Baum: Business hat 4.281 eindeutige Package-Pfad-Verzeichnisse (15 `smali_classesN`-Bäume), Consumer hat 3.710 (14 Bäume). 853 Pfade existieren nur in Business, 282 nur in Consumer. 45 Top-Level-`com/whatsapp/*`-Package-Roots sind Business-exklusiv (das Root-Verzeichnis selbst fehlt in Consumer, nicht nur ein Unterpfad). (2.27.2.2: Business 4.869 Verzeichnisse / 16 `smali_classesN`-Bäume, Consumer 4.178 / 15; 1.022 Pfade nur in Business, 331 nur in Consumer; 53 Business-exklusive und 14 Consumer-exklusive Top-Level-`com/whatsapp/*`-Roots; gezählt als eindeutige Verzeichnisse unter jedem `smali*`-Baum. `maiba` ist aus dem exklusiven Set herausgefallen, siehe §2.2.)

### 2.1 Business-exklusive Package-Roots, nach Feature-Cluster

| Cluster | Package-Roots | Notizen |
|---|---|---|
| Abwesenheit / Begrüßung / Schnellantwort-Messaging | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | Kern-SMB-Auto-Reply-Features |
| Labels / Agenten / Chat-Zuweisung | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, plus `lists/smb/labels` (Unterpfad; `lists`-Root ist shared) | Agent-Seats und Label-Bearbeitung |
| Profil-Einrichtung / Verifizierung | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Katalog/Bestellungen (Management-Seite) | `ordermanagement` | Das Katalog-Browsen/-Bearbeiten selbst (`catalog`, `businessproduct`, `businesscollection`) ist **shared** — siehe §2.2 |
| Ads / Meta-Ads-Integration | `ads4ads`, `adscreation`, `adcreationinterfaces` | siehe §3 für die React-Native-Verbindung |
| Billing / Abonnements (API-Tiers) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| App-zu-API-Coexistence | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | Brücken zur Cloud-API-Seite, §9 |
| Meta-AI-Business-Agent | `bizai`, `genai`, `maiba` | `maiba` ist in 2.27.2.2 kein exklusiver Root mehr: Consumer führt ihn mit einer einzigen Klasse (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`) gegen 384 Klassen in Business (§2.2) |
| Business-Tooling / Compliance | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| In 2.27.2.2 Business-exklusive Roots, nicht in der Tabelle oben (2.27.2.2) | `appointments` (46 Klassen; passt zu den `*SmbBooking*`/`*AppointmentService*`-Ops in §5.3), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (je 1 Klasse) | `found`; ob jeder in 2.27.2.2 neu ist oder in der 2.26.45.7-Tabelle übersehen wurde, ist `unknown` (dieser Baum wird nicht aufbewahrt) |

### 2.2 Shared Roots mit Business-exklusiven Subpackages

Manche Roots existieren in beiden Apps, weil Consumer Business-seitige Daten ansehen/konsumieren kann, aber die Bearbeitungs-/Management-Subpackages sind Business-only:

- `com/whatsapp/businessprofile/` — shared Root; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` sind Business-only. Consumer behält nur die Read-Side-Profil-Ansichts-Subpackages.
- `com/whatsapp/lists/` — shared Root (Label-Datenmodell/UI, `labelitem` in beiden); das Label-**Bearbeitungs**-Subpackage `lists/smb/labels` ist Business-only.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — shared Roots, bestätigt vorhanden im Smali-Baum von Consumer als die Katalog-/Produkt-**Browsing**-UI, die beim Ansehen eines Business-Chats angezeigt wird.
- `com/whatsapp/maiba/` (2.27.2.2) — shared Root, aber Consumer hält eine Klasse (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); die übrigen 383 Business-Klassen (Conversation/Composer, Demo-Modus, `common/ui`, ...) sind Business-only. `found`; der Grund für den Consumer-Stub ist `unknown`.
- Neu geprüft 2.27.2.2: `businessprofile` und `lists` teilen sich weiterhin gleich auf (Business-only `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`, `lists/smb/...`; zusätzliche Business-only-Unterverzeichnisse `businessprofile/ui` und `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Netto-Form: Katalog-/Produkt-Betrachtung, Business-Profil-Betrachtung und Label-Anzeige sind shared; Katalog-/Profil-Bearbeitung, Away/Greeting/Quick-Reply-Messaging, Label-Bearbeitung, Agenten-/Multi-Device-Auth, Ads-Erstellung und Cloud-API-Coexistence sind Business-exklusiv.

### 2.3 Consumer-exklusive Packages — found, nicht geclustert

282 Pfade existieren nur in Consumer. Eine Stichprobenprüfung ergab keinen thematischen Cluster von vergleichbarer Größe wie beim Business-exklusiven Set; der Großteil sind verschachtelte Kinder einer kleineren Anzahl von Consumer-only-Roots. Nicht tiefer untersucht — als offene Lücke in §8 gelistet.

(2.27.2.2: 331 Consumer-only-Pfade, 14 Consumer-exklusive Top-Level-Roots: `bloksconsumer`, `caravan` (eSIM/Pläne, 46 Klassen, passt zu den 11 `Caravan*`-Ops in §5.2), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, passt zu den `WaLabyrinth*`-Ops), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). `found` auf Package-Namen-Ebene; die Funktion jedes Roots ist aus Namen und Op-Namen `inferred`.)

### 2.4 Package-Set-Bewegung über die Versionen — found

Zahlen stammen aus Verzeichnislistings je Pass mit unterschiedlicher Normalisierung (diese Tabelle: `com/whatsapp/*`-Subpackage-Namen; §2.1 oben: Top-Level-Roots), also Bewegungen vergleichen, nicht absolute Zahlen.

| Paar | Business-only | Consumer-only | Bewegung |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | Baseline; Business-only enthält `bizalerts`, `invitelink`, `billingui` |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` in beiden vorhanden (Consumer hat es hinzubekommen); `orbitsso` in beiden Bäumen abwesend (Ursache `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | neu Business-only gegenüber 2.26.37.6: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` nicht mehr Business-only; `orbitsso` zurück in Consumer; `car` shared; `invitelink` und `teetransparency` weg; Summen 298 Consumer- / 333 Business-`com/whatsapp/*`-Verz. |
| 2.27.2.2 | 53 | 14 | weiter Business-only gegenüber der 2.26.37.6-Liste: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (plus die 49.5-Ergänzungen); `maiba`, `car`, `bizalerts` in beiden Bäumen; `invitelink`, `teetransparency`, `aichathistory` haben in keinem ein Verzeichnis; `smbmultideviceagents` Business-only; Summen 306 Consumer- / 345 Business-eindeutige Verz.-Namen |

Von den nach 2.26.37.6 erstmals gesehenen Roots stehen `bizmedia` und `integrityenforcementsinfra` schon in der Root-Liste von 2.26.45.7 (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` fehlen in dieser Liste, sind aber bei 2.26.49.5 vorhanden (die 45.7-Liste kann unvollständig sein: `unknown`). Ob jede Ergänzung von 2.27.2.2 gegenüber 2.26.49.5 neu ist, wurde nicht geprüft: `unknown`.

---

## 3. Der React-Native-Stack — found, Business-exklusiv

Unerwarteter Befund: Business bündelt einen vollständigen React-Native-Stack, der in Consumer auf Package-Ebene komplett fehlt, nicht nur ein zusätzliches Feature-Modul.

| Package | Business | Consumer |
|---|---|---|
| `com/facebook/react/*` (Bridge, Fabric, Animated, DevSupport, TurboModule, …) | 88 Verzeichnisse (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (RN-Bridge-Module, i18n, Safe-Area) | vorhanden (2.27.2.2: 9 + 9 Verzeichnisse) | fehlt |
| `com/facebook/hermes/*` | 3 Verzeichnisse (2.27.2.2: 4, inkl. `reactexecutor`, `instrumentation`) | 1 Verzeichnis (2.27.2.2: 2, `hermes` + `hermes/unicode`, eine Klasse `AndroidUnicodeUtils`) — nur eine verwaiste Referenz, kein `com/facebook/react` zum Paaren, d.h. keine funktionierende RN-Runtime |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | vorhanden | fehlt |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | nur `graphql/cxp_and_master_account`, `tigonhttp/noise`; kein `com/crossapp/graphql/facebook` in einem der beiden 2.27.2.2-Bäume, die Zeile oben gilt also nicht mehr wie geschrieben; `androidsvg` ist weiterhin Business-only |

Bestätigt auf Native-Library-Ebene (§4): `libreactnative.so` (RN-Runtime), `libappmodules.so` (der native Loader des RN-JS-Bundles) und `libimagepipeline.so` (Fresco, die Bildpipeline von RN) sind Business-exklusive `.so`-Dateien.

**Inferred**, nicht bestätigt: manche Business-only-Oberfläche — am plausibelsten Ads-Erstellung (`adscreation/lwi/react/*` hat ein `react`-Subpackage direkt innerhalb von `lwi`), Meta-Billing oder Coexistence-Onboarding — ist als eingebettete React-Native-Screens implementiert statt als native Android-UI. Welche konkrete(n) Feature(s) den RN-Stack nutzen, ist aus den Package-Namen allein nicht bestätigt; dafür wäre ein gezielter Decompile der `adscreation/lwi/react/activity`-Klassen nötig. Das ist die klarste verbleibende "überraschende Abhängigkeit": eine Business-Messaging-App bettet eine plattformübergreifende JS-UI-Runtime ein, offenbar nur für einen oder wenige Screens (Ads-Erstellung ist die stärkste Namens-Übereinstimmung).

### 3.1 RN-Routentabelle und Bundle — found (2.27.2.2)

- Business liefert das Hermes-Bytecode-Bundle `assets/WhatsAppSMBAndroidBundle.js.hbc` (2.178.485 Bytes) aus, geladen aus `assets://` durch `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder`, plus `assets/rctnavigation.json` mit **19** RN-Routen.
- Alle 19 Routen sind Billing-Routen: 17 unter `/business_payments/*` (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) plus `/billing_hub_buat` und `/billing_wizard_buat`.
- Host-Activities im Manifest: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (alle unter `adscreation/lwi/react/activity`), mit `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` in `.../react/fragment`.
- Konsequenz: die geroutete RN-Oberfläche ist der **Ads-/Meta-Billing-Zahlungsflow** (gehostet im Ads-Creation-Package), nicht Ads-Erstellungs-Screens als solche. Das engt die Vermutung "Ads-Erstellung / Meta-Billing / Coexistence" oben auf Billing ein; ob das 2,1-MB-Bundle weitere nicht geroutete Screens enthält, bleibt `unknown` (Hermes-Bytecode nicht disassembliert).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 und `deep/g29.md`.

---

## 4. Native-Library-Diff — found

Verglichen wurde `superpack_index.csv` (das eigene Library-Manifest des SUPERPACK_OB-Containers) zwischen den Reconstruct-Outputs der beiden Apps:

| | Anzahl |
|---|---|
| Consumer-Libraries indexiert | 84 |
| Business-Libraries indexiert | 89 |

**Business-exklusiv (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (Name legt eine von WhatsApp selbst geschriebene RN-Bridge-Component-Library nahe, kein Stock-RN), `libzstddecoder.so` (vermutlich RN-Bundle-/Asset-Dekompression).

**Consumer-exklusiv:** keine — jeder Consumer-Library-Name taucht auch im Business-Index auf.

(2.27.2.2: nicht wiederholt. Der Consumer-Build hat jetzt 89 extrahierte Libraries (Research archive, alle Ghidra-gedumpt); das Business-`libs.so`-Superpack wurde nicht extrahiert, daher sind Business-Library-Liste, die fünf Business-exklusiven Namen und die Identität der sechs geteilten Libraries für 2.27.2.2 `unknown`. Ein `strings`-Scan beider `libs.so`-Container zeigt `libimagepipeline.so` und `libwacomponents.so` nur im Business-Container, konsistent mit der Liste oben; die anderen drei Namen sind so nicht sichtbar. `libs.so` hat 15.409.264 Bytes in Business gegen 15.474.904 in Consumer, die Container unterscheiden sich also.)

Die 6 von der Device-Oracle dekompilierten Libraries, die beide Apps teilen (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`), sind zwischen den beiden Apps identisch (gleiche Größen, gleiche Symbol-/Export-Zahlen) — der Signal-Protocol-/Attestation-/Client-Integrity-Kern ist vom Business-Build unberührt. Der React-Native-+-Fresco-Stack ist sowohl auf Java/Kotlin-Package-Ebene als auch auf Native-Library-Ebene Business-exklusiv — ein konsistenter, zweischichtiger Befund.

### 4.1 Native-Set über die Reihe — found

| Paar | Befund |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` enthält in beiden dieselben drei Dateien (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), als "identisches Set" bezeichnet; verglichen wurden Dateinamen, nicht die Superpack-Payload, das widerspricht also nicht den 5 Business-exklusiven Libraries in §4 |
| 2.26.49.6 / 2.26.49.5 | signierte Code-Transparency-Manifeste (`META-INF`): Consumer listet 55 Native-Libs inkl. dem QNN-HTP-Set (`npu_sr_qnn*`) und `libSecureComponent.so`; Business listet 16 (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` und `libunwindstack_binary.so` byte-identisch; `libs.so` unterscheidet sich (15.474.904 B Consumer vs 15.409.264 B Business); Consumer liefert zusätzlich `libSecureComponent.so`; Code-Transparency-JWT: Consumer 71 Code-Dateien / 55 `.so`-Einträge, Business 33 / 16 (die 4 Libs oben x 4 ABIs); Inhalte der Superpack-Payload nicht gediffed: `unknown` |

---

## 5. GraphQL-/MEX-/`www`-/`facebook-schema`-doc_id-Katalog-Diff — found

Jede App liefert ihren eigenen `assets/whatsapp-android-<schema>_client_persist_ids.json`-doc_id-Katalog aus, direkt aus dem apktool-dekodierten Asset-Baum gelesen (kein Decompile nötig).

| Schema | Business-Ops | Consumer-Ops | Nur Business | Nur Consumer |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — identisches Set |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — identisches Set |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: neu gezählt aus `assets/whatsapp-android-<schema>_client_persist_ids.json` in beiden 2.27.2.2-Bäumen; `found`. Für jeden Op-Namen, der in beiden Apps vorkommt, ist die `doc_id` identisch, in allen vier Schemas.)

### 5.1 `mex` und `wamo` — identisch zwischen den Apps

Beide Kataloge haben in beiden APKs exakt die gleichen Operationsnamen (die Mengendifferenz ist leer, nicht nur gleich in der Anzahl). Business trägt auf dieser Schema-Ebene keine Business-spezifische MEX-/GraphQL-Oberfläche — es teilt sich den Consumer-Katalog vollständig.

### 5.2 `www` — kleine Asymmetrie

- Nur Business (4; unverändert in 2.27.2.2): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Nur Consumer (11; 2.27.2.2: 22, dieselben 11 plus 11 `Caravan*`-Ops: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

Consumer führt eigene Personal-Payments/Autofill- (`WaAutofill*`) und E2E-Chat-Backup- (`WaCreateLabyrinthBackupMutation` etc. — WhatsApps Chat-Backup-System, intern "Labyrinth") Ops, die Business nicht hat; Business führt ein paar Account-Enforcement-Appeal- und Session-/Typeahead-Ops, die Consumer nicht braucht.

### 5.3 `facebook-schema` — der Hauptbefund: 215 Business-only-Ops (2.27.2.2: 230)

Hier liegt die eigentliche Business-spezifische GraphQL-Oberfläche — nicht in `mex`/`wamo`, die zwischen den beiden Apps byte-identisch sind. Business führt 224 Ops in diesem Schema gegen 17 bei Consumer; die 17 von Consumer sind unabhängige Personal-Payment-/Commerce-Nonce-Ops (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey`, etc.), die Business nicht führt. (2.27.2.2: Business 241, davon 230 Business-only; Consumer weiterhin 17, davon 6 Consumer-only: `AcDcCreateDigitalCommerceNonse` (ersetzt `AcDcCreateCanonicalDigitalCommerceNonce`, das in beiden 2.27.2.2-Katalogen fehlt), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; die anderen 11 Consumer-Ops existieren auch in Business.)

Die 215 Business-only-Ops (2.27.2.2: 230; jeder Beispiel-Op-Name in der Tabelle wurde in 2.27.2.2 als vorhanden und Business-only neu geprüft), nach Namen geclustert (beschreibende Gruppierung, aus statischer Analyse abgeleitet, keine bestätigte funktionale Taxonomie):

| Cluster | Beispiel-Ops |
|---|---|
| Knowledge Base / AI-Reply / Simulation ("Coach") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Meta-AI-Biz-Agent / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-Gen / Termine | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) Booking-Ops `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (passen zum `appointments`-Root, §2.1) |
| Auth-Agent / SMB-Multi-Agent / Login | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| App-zu-Cloud-API-Coexistence | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Click-to-WhatsApp-Ads (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Ad-Account / Eligibility | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Katalog-Management (Write-Seite) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Marketing-Message-Broadcast ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Contact Manager / Kundenprofile | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Billing / Abonnement (Meta-abgerechnete Tiers) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Chatverlauf-Export / 3P (GDrive) Integration | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Verknüpftes IG/FB-Konto | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| QE-/Feature-Flag-Plumbing (Business-seitig) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

Die vollständige 215-Namen-Liste ist aus den oben genannten Asset-Dateien der beiden Apps reproduzierbar; hier nicht wörtlich wiedergegeben (2.27.2.2: 230). `www`-/`facebook-schema`-doc_id-**Werte** (nicht nur Op-Namen) wurden für 2.26.45.x nicht gediffed; in 2.27.2.2 schon: kein geteilter Op unterscheidet sich in der `doc_id` zwischen den Apps (`found`). Welche der 15 zusätzlichen Business-only-Ops in 2.27.2.2 neu sind, ist `unknown` (die 2.26.45.7-Asset-Liste wurde nicht aufbewahrt).

### 5.4 Wachstum der Business-only-Ops und Themenzahlen über die Versionen — found

Business-only-`facebook-schema`-Ops je Pass: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, abgeleitet), 230 (2.27.2.2). Die Themenzahlen unten sind nach Namens-Keyword gebildet und überlappen zwischen Buckets; die 2.26.37.6-Buckets sind exklusiv und summieren sich auf 188, die 2.26.39.3-Werte sind ungefähr, und die Gruppen wurden bei 2.27.2.2 **nicht** neu berechnet (`unknown`).

| Thema | 2.26.37.6 | 2.26.39.3 (ca.) |
|---|---|---|
| AI / Agent (Maiba, Coach, AI-Replies, Knowledge-Repo, Simulation, GenAI-Image) | 29 | ~60 (weiter gezählt: enthält Monetarisierungs-GenAI-Image, `MetaAIBizAgentWA*`) |
| Katalog / Commerce (inkl. Lead-Gen, Termin-Flows, Kundenprofile) | 29 | ~39 |
| Onboarding / Auth (inkl. Coexistence bei 39.3) | 17 | ~42 (Coexistence / Onboarding / Auth) |
| Ads / CTWA | 16 | ~11 |
| Business Broadcast / Marketing | 11 | ~24 |
| Coexistence (`Coex*`) | 11 | im Onboarding-/Auth-Bucket aufgegangen |
| Rules / Flows / Termine | 10 | ~16 |
| Billing / Abonnement / Eligibility / QE | 2 | ~16 |
| Sonstiges | 63 | nicht aufgeteilt |

Die Buckets wurden zwischen den Pässen unterschiedlich gezogen, nutzbar ist daher nur die Richtung: das Wachstum konzentriert sich auf AI/Agent, Broadcast Pro und CTWA.

**Op-Churn 2.26.37.6 bis 2.26.39.3 (`found`):** +10 neue Business-only-Ops: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 weggefallen: `BusinessBroadcastProPostCoexOnboardMutation`. Consumer-only-`www` bekam `WaAutofillDeleteContactData` (neu bei 2.26.38.10). Die 2 Business-only-`www`-Ops (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) sind seit 2.26.37.6 konstant; die 2 Enforcement-Appeal-Ops kamen bis 2.26.45.7 dazu.

**Consumer-only-`facebook-schema`-Ops (Namensverlauf):** `AcDcCreateDigitalCommerceNonse` bei 2.26.37.6 und 2.26.38.10, `AcDcCreateCanonicalDigitalCommerceNonce` bei 2.26.45.10 (§5.3), wieder `AcDcCreateDigitalCommerceNonse` bei 2.27.2.2; ob das eine Umbenennung oder zwei getrennte Ops sind, ist `unknown`.

**Persisted-Op-Summen bei 2.27.2.2 (alle Schemas in `assets/*persist*ids.json`):** Consumer 587, Business 793; Business-only 234 (230 `facebook-schema` + 4 `www`), Consumer-only 28 (22 `www` + 6 `facebook-schema`). `found`.

**Cluster-Ergänzungen bei 2.27.2.2 (`found`, Ops nur im Business-`facebook-schema`-Katalog):**

| Cluster | Ops |
|---|---|
| Maiba-Simulation ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (die Research archive-Notiz legt sie unter `www` ab; die Katalogprüfung von 2.27.2.2 setzt sie in `facebook-schema`) |
| Quick-Experiment-Checks und Exposure-Logging | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (String `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Server-seitiger A/B-Arm für den Business-"Vault"-Cloud-Speicher | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`) speichert `in_test`, `fetched_at_ms`, `is_override` in der SharedPreferences-Datei `smb_vault_experiment` (`X/GvE`); Datenklasse `SmbVaultExperimentCheck` (`X/G4n`); `is_override` deutet auf einen Server-/Testnutzer-Override (`inferred`); kein Arm bis zum Fetch (`unknown`) |
| Maiba / BizAi / Knowledge / Simulation / Lead-Gen / Termine | etwa 46 Ops per Namens-Match (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); passend zu 53 `maiba.smb.*`-Manifest-Komponenten (§12) |
| Instagram-Native-Auth | `SetIGWALinkNativeAuthMutation` (§11.1) |

Klassen-IDs in diesem Unterabschnitt (`X/H1e`, `X/GvE`, `X/G4n`) sind nur 2.27.2.2-Locators.

---

## 6. Permission-, Manifest-Komponenten-, Asset- und Build-Flag-Diff — found

### 6.1 Permissions

Aus dem Manifest-Inventar jeder App:

| | Business-exklusiv | Consumer-exklusiv |
|---|---|---|
| Permission | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: plus `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Beide Apps fordern zusätzlich eigene Package-Self-Broadcast-/Maps-Permissions unter ihren jeweiligen Package-Namen an (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) — das sind Package-Namen-gemangelte Äquivalente zueinander, funktional nicht neu, und oben nicht mitgezählt.

(2.27.2.2: 94 `uses-permission`-Einträge in Consumer, 91 in Business; `MIGRATION_CONTENT_PROVIDER` wird von Business angefordert, während Consumer es deklariert (`protectionLevel=signature`) und als `readPermission` seiner Migrations-Provider nutzt. Die Consumer-only-Kalender-/Alarm-Permissions sind gegenüber dieser Tabelle neu; ihre Verwendung ist `unknown`.)

Business fordert kein SMS-Receive an. **Inferred**, nicht aus Code bestätigt: konsistent damit, dass Business-Konten sich öfter über einen Cloud-/Business-API-Pfad registrieren statt sich auf On-Device-SMS-Auto-Read für OTP zu verlassen — aber diese Argumentation ist in diesem Pass nicht gegen Registrierungsflow-Code verifiziert.

Permission-Bewegung über die Reihe (`found`):

| Paar | Consumer-only | Business-only |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (Consumer-zu-Business-Migration) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (Amazon-Device-Messaging-Push) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` jetzt in beiden; ADM weg | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | wie 2.26.49.6 | wie 2.26.49.6 |

### 6.2 Manifest-Komponenten

| Paar | Business-only | Consumer-only |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 Activities, 3 Receiver): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, plus `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 Activities, 9 Services, 6 Provider, 2 Receiver); ~78 der Activities sind `payments.*` (Indien-UPI usw.), wahrscheinlich Build-Versatz plus Varianten-Packaging, Ursache `unknown` |
| 2.27.2.2 (1.123 Consumer vs 1.305 Business gesamt) | 306: Ads `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, Consumer-`payments.indiaupi.*`, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- Business-only-`<service>`: keiner bei 2.26.37.6 und 2.26.39.3; `PKG.accountlinking.ipc.service.SmbLinkingService` (exported, Action `com.whatsapp.w4b.wfl.OPERATION`) ab 2.26.49.5. Consumer-Analogon: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) plus der exportierte `QuickSendsContactsProvider` (`com.whatsapp.qs.contacts`). Consumer-only bei 2.27.2.2: 6 Services (inkl. `WaAccountsCenterService`, Garmin-/WearOS-Services, `ACDCRegistrationService`, `CLRemoteServiceImpl`) und 9 Provider (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); Business-only-Provider: 0.
- Business-only-`<receiver>` (6 bei 2.27.2.2): geplante Marketing-/Premium-Alarm-Receiver, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. Bei 2.26.37.6/39.3 wurden nur die Alarm-Receiver und ein Coexistence-Setup-Reminder-Receiver gesehen.
- Weitere Business-only-exportierte Komponenten (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Ads-Manager-Einstiegspunkte (nur Namen, im Business-Manifest bei 2.26.37.6 und wieder bei 2.27.2.2 vorhanden, 0 Treffer in Consumer): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; `bizdatasharing`-Activities `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity`. Klassenrümpfe nicht geprüft.
- Deep Links: Business `whatsapp-smb://` hat 61 Hosts, Consumer `whatsapp-consumer://` 58; die 58 geteilten Hosts sind gleich; Business-only: `customer-manager`, `r`, `sso`; Consumer hat keine extra. Beide Manifeste tragen `override-abprops`- und `whatsapp://bugbash`-Einträge (§11.3). Genau ein `whatsapp-smb://biz-ai-hub`-Data-Eintrag.
- Orbit-Permissions `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): bei 2.27.2.2 deklariert das Consumer-Manifest `OrbitMessagesProvider`, `OrbitSsoProvider` und ein `permission.SSO`-Token; das `MESSAGES`-Token wurde nicht gefunden (`unknown`). Meta-Wearable-Permissions `com.facebook.wearable.companion.fbpermission.APP_LINKS` und `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` stehen im Consumer-Manifest.

Amazon Device Messaging (ADM): Consumer-only bei 2.26.38.10 (`assets/api_key.txt`, Manifest-Komponenten `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, die zwei ADM-Permissions in 6.1; die 5 Wrapper-Klassen unter `com/whatsapp/infra/push/adm` erweitern `ADMMessageHandlerBase` und wurden in beide Varianten kompiliert, das Gating lief also über Asset + Manifest + Permission, nicht über Klassenpräsenz). Bei 2.26.49.6 und 2.27.2.2 in beiden Manifesten abwesend, `api_key.txt` in beiden abwesend (der einzige "amazon"-Treffer ist ein `in.amazon.mShop.android.shopping`-`<queries>`-Eintrag, in beiden).

### 6.3 Assets

| Seite | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Business-only | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | unverändert; `mediatemplate/` enthält 14 Dateien (`template_list.json` plus SVGs) |
| Consumer-only | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (nur 38.10) | `app_modules/contents` existiert in beiden; Consumer-only ist dessen `i18n_*.json`-Set (inkl. `i18n_de.json`) plus `npu_sr_qnn*`-Configs (v68 bis v81); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), Top-Level-`cl-*.properties`, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

Split-APKs bei 2.27.2.2 (`base.apk` allein: Consumer 175.199.550 B, Business 194.612.605 B; arm64-Split 17 MB / 16 MB, xxhdpi 2,6 / 2,9 MB, Consumer-`i18n_de` 0,4 MB). Die 2.26.37.6-Größen (~148 MB / ~167 MB) waren vermutlich Gesamtinstallationsgrößen und sind nicht vergleichbar (`unknown`).

### 6.4 Build-Level-Flags (2.27.2.2, beide Builds) — found

- `android:debuggable="false"`, `allowBackup="true"`, kein `testOnly`, keine `BuildConfig`-Klasse in beiden Bäumen; Build-Typ-Gates sind herauskompiliert oder werden zur Laufzeit geprüft (z. B. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` byte-identisch in beiden: `base-config cleartextTrafficPermitted="true"` mit System-Trust-Anchors plus `certificates src="user" overridePins="true"` (`overridePins="true"` in beiden Bäumen erneut geprüft); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` Clear-Text aus; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` Clear-Text aus mit SHA-256-Pin-Set. Ob `overridePins` auf User-Anchors die gepinnten Domains schwächt: `inferred` aus dem XML, nicht getestet.
- `<queries>` listet in beiden `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` (Play-Billing-Test-Companion); kein Codepfad gefunden, der Billing-Override im Release aktiviert (`unknown`).

---

## 7. Baileys-/velowa-Notiz

Fast keine Oberfläche dieses Reports ist von einem vanilla WhatsApp-Web-Client (velowa oder einer beliebigen Noise-/Multi-Device-Protokoll-Implementierung) aus erreichbar:

- Die `mex`-/`wamo`-Kataloge sind **identisch** mit denen von Consumer (2.27.2.2: weiterhin identisch) — nichts Business-Spezifisches hinzuzufügen; jeder WA-Web-Client hat bereits die gleichen doc_ids.
- Die 215 (2.27.2.2: 230) `facebook-schema`-Ops (§5.3) sind die echte Business-spezifische GraphQL-Oberfläche, aber das sind Business-**App**-UI-getriebene Flows (Katalog-Bearbeitung, Ads-Erstellung, Coaching/MAIBA, Coexistence-Onboarding, Agent-Auth), gated hinter dem eigenen Account-Zustand der Business-App und, in mehreren Clustern, komplett hinter der Server-Seite der WhatsApp Business API/Cloud API (Coexistence, Billing, Ad-Accounts). Ein WA-Web-Client, der das gewöhnliche Multi-Device-Protokoll spricht, hat zu den meisten davon keinen Zugang — es sind gar keine Wire-Protokoll-Features, sondern REST-/GraphQL-Calls, die die eigene UI der Business-App gegen Metas Business-Platform-Backend macht.
- Die React-Native-Oberfläche für Ads-Erstellung / Billing (§3, §3.1) ist Android-App-UI-only (eingebettete JS-Screens, gerendert von `libreactnative.so`); daran reitet nichts auf dem Chat-Wire-Protokoll.
- Der einzige Bereich mit irgendeiner Multi-Device-Protokoll-Relevanz ist Coexistence (`coexistence`/`connectedaccounts`/`linkedaccounts`), deren Device-/Session-Repräsentation durch die bestehende Dokumentation in `WA_MANAGED_ACCOUNT.md` §9.3 und `WA_LINKED_DEVICE_PAIRING.md` abgedeckt ist (Account-Typ `HOSTED`, Device-ID 99, `platformType` 23/25-27) — das ist bereits so weit, wie eine rein client-seitige Sicht kommen kann.

Fazit: Dieser Report ist nützlich zum Verständnis, was die Business-APK *enthält*, nicht als Quelle neuer Wire-Protokoll-Oberfläche für velowa.

---

## 8. Was dieser Report NICHT verifiziert hat

| Lücke | Warum | Nötiger Follow-up |
|---|---|---|
| Proto-/Wire-Schema-Diff zwischen den beiden Apps | **2.27.2.2: teilweise geschlossen, siehe §8.1.** 2.26.45.x: `unknown`, nicht inferred-same. Die Proto-Stufe der Reconstruct-Pipeline lief für keinen der beiden Builds (`protoc_ok=False` auf beiden Seiten); die tiefere Proto-Extraktion, die in diesem Versions-Refresh-Pass anderswo genutzt wurde (1089 Messages, `protoc`-Exit 0), lief nur gegen den bereits bestehenden jadx-Decompile von Consumer — kein äquivalenter Decompile existiert in diesem Workspace für `com.whatsapp.w4b`. Einen zu erzeugen braucht einen vollständigen jadx-Lauf über die ganze APK, verboten durch die harte Sicherheitsregel dieser Session (hat zuvor die Analysemaschine zum Absturz gebracht). Fehlende Evidenz ist keine Evidenz für Abwesenheit. | Eine auf Message-/Proto-Klassen beschränkte jadx-Extraktion einer einzelnen Klasse oder eines einzelnen DEX (kein vollständiger APK-Decompile) |
| Welche(s) Feature(s) über den Business-exklusiven React-Native-Stack rendern | Nur Package-/Library-Namens-Korrelation (`adscreation/lwi/react/*` ist die stärkste Namensübereinstimmung, aber nicht bestätigt). 2.27.2.2: die 19-Routen-Tabelle ist komplett Billing (§3.1); nicht geroutete Bundle-Inhalte weiterhin unknown | Gezielter Decompile der `com/whatsapp/adscreation/lwi/react/*`-Klassen |
| Consumer-exklusiver Package-Cluster (282 Pfade) | 2.27.2.2: 14 Roots in §2.3 gelistet. 2.26.45.x: in diesem Pass nicht thematisch geclustert — niedrigere Priorität angesichts der Aufgabenstellung auf Business-exklusive Oberfläche | Ein dedizierter Pass über den 282-Pfade-Diff |
| `www`-/`facebook-schema`-doc_id-**Werte** | 2.26.45.x: nur Op-**Namen** wurden gediffed. 2.27.2.2: erledigt, kein geteilter Op weicht ab (§5) | keiner für 2.27.2.2 |
| Business-Native-Library-Liste für 2.27.2.2 | `libs.so`-Superpack für den Business-Build nicht extrahiert (§4) | Device-Oracle-/Frida-Extraktion des Business-`libs.so` |
| Vollständige 215-Op-`facebook-schema`-Liste / Variablen / Response-Shapes | Clustering nur nach Namens-Keyword; keine Call-Site- oder Response-Field-Rekonstruktion versucht | Gezieltes Call-Site-Tracing pro Cluster, wie bei MEX-Ops anderer Reports gemacht |
| Per-Theme-`facebook-schema`-Zahlen und welche Business-only-Ops seit 2.26.49.5 neu sind | 2.27.2.2: Zahlen nicht neu berechnet (§5.4); Asset-Listen von 2.26.45.7 / 2.26.49.5 nicht aufbewahrt | Das 2.27.2.2-Asset neu clustern; Katalog jedes Builds im Research archive aufbewahren |
| Business-Native-Strings und Superpack-Payloads | Business-Native-Libs liegen in `libs.so` (Superpack) und wurden nicht extrahiert; nur Consumer-`Libs/` (§4.1) | Device-Oracle-/Frida-Extraktion |
| Hermes-Bundle-Inhalt (`WhatsAppSMBAndroidBundle.js.hbc`) | nur mit `strings` überflogen (RN-/Relay-/Billing-/Comet-UI-Modulnamen); Bytecode nicht disassembliert; kein `__DEV__`-Toggle über den des Frameworks hinaus ausgewertet | Hermes-Disassembly |
| Handler der `override-abprops`-Route (`0x9a`), DI-Binding von `menuitem_debug_new` und `Email Debug logs` | nicht getraced (§11.3, §11.1) | Route-Handler und DI-Graph tracen |
| AB-Prop-Namen für 115 Business-only- und 90 Consumer-only-Codes; Integer-/String-/JSON-Props | nicht im Legacy-Katalog 2.26.35.8; nur der Boolean-Reader wurde enumeriert; Wrapper um den Reader nicht gescannt (Nutzungszahlen sind eine Untergrenze) (§12) | Namen aus dem 2.27.2.2-Katalog neu ableiten |
| Parität von Node-/Stanza-Encoding und ID-Schema bei 2.27.2.2 | nur die `doc_id`-Parität wurde neu geprüft (§10) | Binary-Node-Token-Dictionary und `w:biz_utils`-Handler vergleichen |
| Beliebiger Default oder serverseitiger Wert eines gegateten Features | nur statisch; kein Geräte- oder Server-Lauf | Runtime-Test (keiner durchgeführt) |

### 8.1 Proto-Diff, Consumer vs Business 2.27.2.2 — Struktur found, Bedeutung inferred (2.27.2.2)

- Research archive-Extraktion (`Tools/proto-extractor/research/2.27.2.2*`): Consumer 1.102 Messages / 256 Enums, Business 971 Messages / 256 Enums, beide `protoc` OK. `found`.
- Namensunabhängiger Signatur-Match (`diff_versions.py`: Feldnummer, Typ-Kind, Label), Consumer → Business über 969 Business-Klassen mit Feldern (1.099 Consumer): **944 identisch**, 14 geändert (Ähnlichkeit >= 0,6), 11 ohne Match; 70 Consumer-Klassen haben keinen Business-Partner. Umgekehrte Richtung: 1.016 identisch, 28 geändert, 55 Consumer-Klassen ohne Match, 13 Business-Klassen ohne Match in Consumer.
- Die 14 geänderten Zeilen sind überwiegend `configOverrides`-/Map-typisierte Felder, die der Extractor neu normalisiert hat (die Research archive-NOTE sagt, solche Zeilen vor der Einstufung als Wire-Änderung zu prüfen), plus `F12` (`loggingContext`, `providerContext`). Die 11 Business-Klassen ohne Match tragen keine Business-benannten Felder (AI-Agent-Request/Response-Envelopes mit `configOverrides`, `UiM`-Revocation-Liste, `F0K`-Musik-User-ID, `P1w`/`P20`-Task-Cards und ein paar Maps mit 1-2 Feldern). Klassen-IDs sind nur 2.27.2.2-Locators.
- `Message`-Wrapper (die Top-Level-Container-Message), Feldzahl: 110 in beiden Varianten bei 2.26.37.6 (Business-Proto aus eigenem Decompile extrahiert), 119 in beiden bei 2.26.49.6 / 2.26.49.5 und bei 2.27.2.2 (max. Feldnummer 142; Feldnummern- und Namenslisten zwischen den Varianten identisch; Wrapper-Klassen-IDs `NEH`/`FHH` bei 2.26.49, `C0260DAz` Consumer / `C0175CTq` Business bei 2.27.2.2). Summen bei 2.27.2.2: Consumer 1.102 Messages + 256 Enums, Business 971 + 256. Kein Business-only-Wire-Message-Typ auf `Message`-Ebene in irgendeinem Paar (`found`).
- Lesart: das Business-Wire-Schema ist eine Beinahe-Teilmenge des Consumer-Schemas; keine Business-only-Proto-Message wurde identifiziert. Das ist **inferred** aus strukturellem Matching (eine generische Signatur mit wenigen Feldern kann zufällig passen); es ist kein semantischer Feld-für-Feld-Diff und nichts wurde live ausgeführt.

---

## 9. Wesentliche Unterscheidungen

| A | B |
|---|---|
| WhatsApp-Business-**App** (`com.whatsapp.w4b`) — eine eigenständige APK mit eigenem Package-Satz, dieser Report | WhatsApp Business-**API / Cloud API** — server-seitiges Hosting/Relaying der Nachrichten einer Business-Nummer; keine dedizierte Client-APK, in jedem Client über Verified-Name-Zertifikatfelder erkennbar (`WA_MANAGED_ACCOUNT.md` §9) |
| Die `coexistence`-/`connectedaccounts`-/`linkedaccounts`-Packages der Business-App — die eigene UI der App zur Brücke zu einem Cloud-API-Anbieter | `business_state_id`-Coexistence-Banner, die der Client eines **Peers** sieht (Consumer oder Business), wenn eine Business-Nummer sowohl die App als auch die API gleichzeitig betreibt (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — das eigene **Consumer**-Konto eines Minderjährigen unter elterlicher Aufsicht | Business-App — das Konto eines Unternehmens, völlig unabhängiges Konzept, kein Code-/Schema-Overlap |
| `mex`-/`wamo`-doc_id-Kataloge — byte-identische Op-Namen-Sets in beiden Apps | `facebook-schema`-doc_id-Katalog — 215 Ops existieren nur in Business; hier liegt die eigentliche Business-spezifische GraphQL-Oberfläche |
| Katalog-/Profil-/Label-**Betrachtung** — shared Package-Roots, auch in Consumer vorhanden (sodass ein Consumer-Nutzer den Katalog eines Unternehmens durchsehen kann) | Katalog-/Profil-/Label-**Bearbeitung** — Business-exklusive Package-Roots (die Write-Seite, die nur das Unternehmen selbst erreichen kann) |

---

## 10. Wire-Level-Parität über die Versionen — found

Auf der Binary-XMPP-Ebene sind die Varianten in jedem Paar nahezu identisch; die Divergenz liegt in der GraphQL-/`doc_id`-Ebene und im App-Code (§5), nicht in der Stanza-Oberfläche.

| Aspekt | Befund | Version |
|---|---|---|
| Business-only-Namespace | genau einer: `w:biz_utils`; kein Consumer-only-Namespace | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Namespace-Literal-Anzahl (`const-string`-Scan des Smali, Untergrenze) | Consumer 30 / Business 31 (2.26.37.6, 2.26.39.3); Consumer 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` ist in keiner App mehr ein Literal) | je Paar |
| `w:biz_utils`-Trägerklasse | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); Klassen-IDs rotieren | je Paar |
| `w:biz_utils`-Attribute | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (brasilianische Steuer-ID), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` und `w:pay`-Actions `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` dort nicht neu gegrept (`unknown`) | je Paar |
| `w:biz_utils`-Zweck | Business-Payment-/Onboarding-Utility-IQ; `inferred` aus Attributnamen, nicht zur Laufzeit verifiziert | alle |
| Geteilte Business-IQ-Namespaces | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (und `w:biz:p2b_report` bis 2.26.39.3): Consumer liefert sie aus, um mit Business-Konten zu interagieren; Business erhält kein privates Katalog-/Order-Stanza-Protokoll, Katalog-/Order-Flows laufen über diese plus GraphQL | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` bei 2.27.2.2 erneut bestätigt |
| `Message`-Container | 110 Felder in beiden (2.26.37.6), 119 in beiden (2.26.49.x, 2.27.2.2); Commerce-Typen (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) existieren bereits im Consumer-Proto | siehe §8.1 |
| Binary-Node-Framing, Token-Dictionary | gemeinsamer Code und gemeinsame Superpack-gepackte Natives, daher keine Node-Layer-Divergenz beobachtet; bei 2.27.2.2 nicht neu geprüft (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| IDs | `mex`/`wamo`/`_client-persist` byte-identisch (§1.1); geteilte `www`-/`facebook-schema`-Ops haben bei 2.27.2.2 0 `doc_id`-Unterschiede; Stanza-ID-/JID-Schema: bei 2.26.37.6 kein Unterschied gesehen | je Paar |

Consumer-`xmlns`-Set bei 2.26.37.6 (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report` waren im älteren `2.26.20.8`-Namespace-Topic des Research archive nicht gelistet; ob sie neu oder nur vorher ungelistet sind, ist `unknown`.

---

## 11. Developer-, Debug-, Mock- und Beta-Oberflächen — found (2.27.2.2)

Statischer Smali-/res-/Manifest-/Assets-Diff beider 2.27.2.2-Builds (Consumer 310.408 vs Business 321.946 eindeutige `const-string`-Werte, gediffed und gefiltert auf `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch`; `res/values/strings.xml`- und `public.xml`-ID-Diff). Alles `found`, sofern nicht getaggt; nichts auf einem Gerät oder Server ausgeführt, jeder "Default" ist also der Code-Default, kein beobachteter Wert. Klassen-IDs (`X/...`) sind 2.27.2.2-Locators; Business- und Consumer-`X/`-IDs sind unverwandt.

### 11.1 Business-only-Oberflächen

| Oberfläche | Evidenz (2.27.2.2) | Default / Erreichbarkeit |
|---|---|---|
| React-Native-`DevSettingsActivity` ("Debug Settings") | Manifest `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, kein Intent-Filter, keine Referenz außer dem Manifest; `PreferenceActivity` mit `js_dev_mode_debug` (Default true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host`; RN-Dev-Support-Manager gestubbt (`ReactHostImpl` `X/YpI` loggt nur `DevSupportManager.onNewReactContextCreated()`); Wirkung der Prefs `inferred` | nicht erreichbar; toter Code |
| RN-Sandbox-Modul `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; JS-aufrufbar `getSandbox(Callback)` / `setSandbox(String)`, speichert `sandbox_subdomain` (Regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, max. 253 Zeichen), Konstruktor-Defaults `facebook.com` / `graph`; Zweck (Graph API auf einen Meta-Dev-Sandbox-Host zeigen) `inferred`; ob die Netzwerkschicht es liest: `unknown` | aus (leer); Aktivierung per JS-Aufruf oder Pref-Edit |
| RN-Framework-Debug-Hooks | `ReactWebViewManager`-Prop `webviewDebuggingEnabled`, `I18nUtil` `FORCE_RTL_FOR_TESTING`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, String `okhttp3.mockwebserver.MockWebServer` | inert, nicht an die UI angebunden |
| Insights-Mock-Daten | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); Enum `X/N2J` `LIVE`/`MOCK`; Intent-Extras `initial_data_mode` (null = LIVE), `metric_ids`; MOCK endet in `IllegalArgumentException("MOCK Insights data requires a Debug build")` (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); Datenquellen-Chooser-Strings `Choose data source` / `Live data` / `Mock data` in `X/OSk`, angezeigt wenn `InsightsOverviewActivity.A09` false ist (`A09` aus `X/NRi.A00()`); Bedingung, die den Chooser im Release zeigt: `unknown`; IDs `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` Business-only | LIVE; MOCK im Release unbenutzbar |
| Business-Home-"Organize your day"-Mock-Szenarien | `X/Nzq` hartkodierte Karten `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` mit Deep Links (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); `X/NB6` Surface `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` fügt dem GraphQL-Request eine Variable `mock_scenario` hinzu (Log `section filters recognized, mock scenario requested: `); Setter `unknown` (kein UI-Aufrufer) | aus; echter QP-Pfad genutzt |
| Maiba "Test your AI" / Demo-Modus | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ `CustomPrompt`-, `Feedback`-Fragmente, `SimulationStatePollingManager`); Entry-Enum `TEST_YOUR_AI` (`X/4Vy`); IDs `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; zugrunde liegende Ops `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); lokale Fixtures `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` mit hartkodiertem Beispiel-Chat | server-gated; AB-/QE-Gate nicht aufgelöst; verwandte Legacy-benannte Props `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), Default false |
| Maiba-Deep-Link-Mock-Routen | Route-Enum `X/4UO` für `whatsapp-smb://biz-ai-hub...` (Handler `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` neben Produktionsrouten (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` liest URI-Query `mock_scenario`, `section_ids` | ein browsbarer `biz-ai-hub`-Eintrag; ob das Release die Mock-Routen beachtet: `unknown` (Handler nicht getraced) |
| Google-Business-Profile-Demo-Flow | Strings `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; Compose-Screen `X/OIq` (`google_place_id_field`, `mock_locations_button`); Activities `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; Lesart als unfertiger Platzhalter-Flow ist `inferred`; nächster benannter Prop `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (Default false) | Gate `unknown` |
| Verstecktes Menü "Debug IG Native Auth" | `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`) im `ConnectedAccountsActivity`-Menü; kein Smali referenziert die ID; Instagram-Native-Auth `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, Default false) gelesen in `IgNativeAuthViewModel$loadAccounts$1` und `IgNativeAuthLauncherImpl` (verifiziert); `SetIGWALinkNativeAuthMutation`, Extra `force_linked_account_refresh` | totes Menü-Item |
| Menü "Email Debug logs" | `X/8D7` fügt Menü-Item-ID 3 hinzu, wenn ein Guava-`Optional`-Feld (`A0B`) vorhanden ist; String in Consumer abwesend; DI-Präsenz unbekannt (als abwesend angenommen) | `unknown` |
| Debug-SharedPreferences (nur Reads, kein Writer gefunden) | `debug_skip_first_send_delay` (Broadcast-"For you"-Karussell, `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (Default true; CTWA-Quality-Survey `CtwaQualitySurveyViewModel$loadQualitySurvey$1` baut eine `[Debug]`-Platzhalter-Umfrage; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` Default false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, erzwingt Detected-Outcomes-Precheck als nicht berechtigt); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, server-getrieben: `inferred`) | nur durch Debug-Build, Root-/Datei-Edit oder server-gepushte Prefs setzbar |
| Billing-BUAT-Routen | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` wirken wie Testrouten; "BUAT" als "business user acceptance test" gelesen ist `inferred` (§3.1) | im gerouteten RN-Set |
| Business-only-exportierte Einstiegspunkte | `SmbLinkingService` (Action `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exported |

### 11.2 Consumer-only-Oberflächen

| Oberfläche | Evidenz (2.27.2.2) | Default |
|---|---|---|
| Labyrinth-Backup-/Sync-Debug-Store | Package `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); Ops `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; SharedPreferences-Datei `labyrinth_debug` (`X/R0l`), nur Schlüsselnamen erfasst: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; `enabled_feature`-Enum `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` loggt `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled`; `debug_toasts_enabled` lässt `LabyrinthSyncJob` Toasts anzeigen | alles aus; kein UI-Writer gefunden |
| Caravan (eSIM / Pläne) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), Receiver `caravan.esim.EsimDownloadReceiver` (Actions `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), Deep-Link-Host `caravan` unter `whatsapp://`, 11 `Caravan*`-Ops | Gate `unknown` (wirkt server-/AB-gated) |
| Hera / ARCI-Wearable (Smart Glasses) | Legacy-benannte Props: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, Code in `X/F6u`, Verbindung `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); Strings `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` bindet `com.facebook.stella`, fällt auf `com.facebook.stella_debug` nur zurück, wenn die App debug-signiert ist (`Release app; not trying debug servers`) | Release-Signatur versucht nie den Debug-Server |
| Indien-UPI-/Payments-Test-Tooling | `psp_test_tool_enabled` (`X/JMY`), Menü `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, Default false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, Default **true**, `IndiaUpiSimVerificationActivity`); `IndiaUpiMpinDebugActivity`-String (beide Builds); `FBPAY_DEBUG_PIN` nur ein Server-Enum-Wert; Business hat eigene `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*`, kein UAT-Prop gefunden | UAT aus |
| Test-Hooks im Produktcode | `PmaGraduationNuxActivity`-Extra `extra_debug_skip_server_call` (Default false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2` baut einen Request mit dem Literal `nbac_mock_appeal_token` (Wirkung unverifiziert); `USE_TEST_AGE_SIGNAL` geteilt | aus |
| Komponenten mit unbekanntem Default-Zustand | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, Actions `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, iOS-Migrations-Export (`migration.export.*`, Action `com.whatsapp.intent.action.migrate.ios.START`), Indien-Gifting (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, Garmin-ConnectIQ-Binding | `unknown` |

### 11.3 In beiden Builds vorhandene Mechanismen

| Mechanismus | Evidenz | Notiz |
|---|---|---|
| Debug-Tools-Activities, die per Namen referenziert, aber **nicht ausgeliefert** werden | Strings `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; keine Smali-Klasse, kein Manifest-Eintrag | existieren nur in internen Builds; `HomeActivity` und AI-Fragmente (`X/4yO`, `X/55o`) behandeln Menü-ID `menuitem_debug_new` (`0x7f0b2add` Consumer / `0x7f0b3400` Business) mit `Intent.setClassName(..., DebugToolsActivity)`; das Menü-Item wird im Code hinzugefügt, welcher Build-Typ es hinzufügt, ist `unknown` |
| Debug-Tools-String-Registry | `X/Wu5` (Consumer) / `X/WG8` (Business) mappen `DEBUG_TOOLS_*`-Keys: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config save/copy/reset/overridden; Warnung "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (On-Demand-Server) | Tool-UI abwesend |
| `OsmosisImporterActivity` | Int-Extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (Default 3) | Startscreen des Chat-Migrations-Importers |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, Label "Backup debug", `exported="false"`, Views `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; nur von Kotlin-Funktionsreferenzen `X/K1u` / `X/Gxf` referenziert | |
| Dogfooder-Diagnostik | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (Prefs `dogfooder_diagnostics_preferences`, Events `dogfooder_diagnostics_events`, Tag `[DogfooderDiagnostics]`); aus dem Code gestartet; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, Default false), direkte Reader-Nutzung nicht gefunden, das Gate ist daher `inferred` | |
| Managed-Account- und weitere Debug-Screens | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (kein Intent-Filter); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, Default false) | |
| Meta-AI-Incognito-/TEE-Debug | Prefs `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; Compose-Zeile "Incognito use case" (`Default (gtm1/ABProp)` oder custom; `X/5O0` Consumer, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| VoIP-Debug-Recording | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` hartkodiert `return false`, nachdem `waDebugBuildSharedPreferences` berührt wurde | Release-Stub, Compile-gegated |
| Debug-Prefs / -Args | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| Beta-Programm-UI | Strings "Join the beta program", "Early access to features", "Leave the beta program?"; IDs `beta_optout_button`, `beta_optout_text`, `beta_text` (Consumer `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); Business-only-Extras: Warteliste-Text "the beta is full right now ... allow more businesses" und Support-Topic "Question about WhatsApp Business (Beta) for Android" | |
| Dogfood-Nudge und Internal-Tester-Props | `SettingsTabActivity` inflated `settings_dogfooding_nudge` (`0x7f0b4025` Consumer / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder"), wenn `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, Default false; in beiden verifiziert); `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `InAppBugReportingActivity` mit `feature_in_development_switch`), alle Default false | |
| Bug Bash | Deep-Link-Host `whatsapp://bugbash` in beiden Manifesten; Strings `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; Text "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; Parser `X/Hsh` (Consumer) / `X/Eic` (Business) | |
| `override-abprops`-Deep-Link | `whatsapp-consumer://override-abprops` und `whatsapp-smb://override-abprops`; beide Parser mappen den Host auf Route-Code `0x9a` mit einem Entry-Point-Integer; der Handler, der `0x9a` konsumiert, wurde nicht gefunden | Verfügbarkeit und Internal-only-Status `unknown` |

Geteilte dev-artige AB-Props (in beiden Builds gelesen, Legacy-Katalog-Default false, sofern nicht anders vermerkt; der Live-Wert pro Konto liegt serverseitig, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (Default true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (Default true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Business-only server-gegatete Features, Default aus — found (2.27.2.2)

Der Code ist vorhanden (`found`); "Default aus" ist der Code-Default, gelesen aus dem `target_default` des Legacy-AB-Katalogs 2.26.35.8 (Tier `inferred` bei 2.27.2.2); der echte Zustand pro Konto ist `unknown`.

Methode: Booleans werden über `->A1J(I)Z` auf dem MobileConfig-Reader gelesen (`LX/07T` Consumer, `LX/07G` Business); jede an ihn übergebene Integer-Konstante wurde extrahiert: Consumer 4.548 Codes, Business 4.796, Business-only 546, Consumer-only 298, geteilt 4.250; Namen aus `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`, 115 Business-only- und 90 Consumer-only-Codes haben dort keinen Namen. Integer-, String- und JSON-Props wurden nicht enumeriert; Wrapper (`A0I`/`A0F`) nicht gescannt, die Zahlen sind also eine Untergrenze.

| Feature | Evidenz | AB-Props (Legacy-Namen, Default) |
|---|---|---|
| AI-Agent (Maiba / Meta Business Agent) | `maiba.smb.*` 53 Manifest-Komponenten (GDrive-Connect, Knowledge-Repository, Partners-Hub, Payments-Home, 1p-Kalender, Rules, Coaching, Chat-History-Export, Review-Chats, Muse-Connect); ~46 passende Ops (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: alle false |
| Business Broadcast / Premium Messages | `marketingmessage*`, `marketingmessagemanagement`-Activities (`BbPro*`-Budget, Messaging-Limits, Verifizierung, Custom Audiences) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; Default true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, `SMBA_PREMIUM_MESSAGES_*`-Interaktivität, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Ads (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Coexistence (Business-App + Cloud API/BSP) | `coexistence.*`, `Coex*`-Ops, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; Consumer-seitig `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (Consumer-only-Code, false) |
| Multi-Device-Agenten | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), Chat-Assignment-Props: false |
| Katalog / Orders / Checkout / Termine / Pages | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| "Project Waldo"-Business-Verzeichnis | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Windows-/XDR-Handoff | Business-only-Code | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| Reach-out-Timelock-UI, Protected Business Accounts, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Business-only-dev-artige Props | verifizierte Reader in 2.27.2.2: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, `X/5kd` bizalerts-Repository), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); außerdem `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), viele Kill-Switches | Default false, außer wo vermerkt |

Code-zu-Verhalten-Verifikation: sieben Codes stichprobenartig in 2.27.2.2 geprüft, `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) und `0x5926`, `0x1128` (beide Builds; `0x278f` und `0x82a` werden ebenfalls in `SettingsTabActivity` gelesen), alle passten zu ihren Legacy-Namen; ein einzelner Code kann dennoch wiederverwendet worden sein (`inferred`).

---

## 13. Zusammenfassung

Bestätigt die von vornherein erwartete Form — Katalog, Business-Profil/Verifizierung, Labels, Quick-Replies/Greeting/Away-Messaging, Agenten-/Multi-Device-Auth-Cluster liegen in Business-only-Code, mit der Betrachtungs-/Anzeige-Hälfte jeweils shared mit Consumer — und fügt zwei nicht erwartete Befunde hinzu:

1. **`facebook-schema` ist dort, wo die echte Business-spezifische GraphQL-Oberfläche liegt** (215 Business-only-Ops: AI-Coach/Knowledge-Base, MAIBA, Lead-Gen, Auth-Agent, Coexistence, CTWA-Ads, Katalog-Write-Ops, Marketing-Broadcast, Billing), nicht die Haupt-`mex`-/`wamo`-Kataloge, die zwischen den beiden Apps byte-identische Op-Namen-Sets sind.
2. **Business bündelt einen vollständigen React-Native-+-Fresco-Stack** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`), der in Consumer sowohl auf Package- als auch auf Native-Library-Ebene komplett fehlt — am plausibelsten für Ads-Erstellungs-Screens, aber die genaue Feature-Grenze ist ohne gezielten Decompile nicht bestätigt.

Der Proto-/Wire-Schema-Diff konnte in diesem Pass nicht durchgeführt werden (§8) und wird als unknown, nicht als inferred-same, vermerkt.

**2.27.2.2-Update:** dieselbe Form gilt. Die Business-only-Oberfläche ist gewachsen (53 exklusive Package-Roots, 230 `facebook-schema`-Ops; `maiba` ist jetzt ein shared Root mit einer Consumer-Klasse), `mex`/`wamo` sind weiterhin identisch (260/22 Ops) und kein geteilter Op weicht in der `doc_id` ab. Die RN-Routentabelle ist komplett Billing (19 Routen, §3.1). Ein namensunabhängiger Proto-Vergleich findet 944 von 969 Business-Klassen strukturell identisch zu Consumer-Klassen (§8.1, inferred Beinahe-Teilmenge). Business-Native-Libraries wurden nicht neu gediffed (§4). Auf 2.27.2.2 neu verifiziert außer §4.


**Versionsübergreifendes Update (2.26.37.6 bis 2.27.2.2):** über fünf Build-Paare divergieren `mex`/`wamo`/`_client-persist` nie, die Business-only-`facebook-schema`-Oberfläche wächst monoton (188, 197, 215, 223, 230 Ops) mit dem Wachstum bei AI-/Agent-, Broadcast-Pro- und CTWA-Ops (§5.4), Business-only-Package-Roots wachsen 44, 43, 48, 53, während Consumer-only-Roots bei 9-14 pendeln und `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` in die exklusiven Sets hinein- und aus ihnen herauswandern (§2.4), der `Message`-Container ist in beiden Varianten identisch mit 110 Feldern (2.26.37.6) und 119 (2.26.49.x, 2.27.2.2), und `w:biz_utils` bleibt der einzige Business-only-Namespace (§10); das Manifest bekam ab 2.26.49.5 einen Business-only-exportierten Service (`SmbLinkingService`) (§6.2). Developer-/Debug-Oberflächen sind in beiden Builds meist tot oder Release-gestubbt (`debuggable="false"` in beiden; Business-RN-`DevSettingsActivity` unreferenziert, Insights-MOCK wirft im Release, `DebugToolsActivity` referenziert, aber nicht ausgeliefert, §11); Business-only-server-gegatete Features (Maiba, Broadcast Pro, Meta Verified, CTWA, Coexistence) werden mit Code-Default aus und unbekanntem Live-Zustand ausgeliefert (§12). Alles ist statisch (`found`/`inferred`); nichts wurde `tested`.
