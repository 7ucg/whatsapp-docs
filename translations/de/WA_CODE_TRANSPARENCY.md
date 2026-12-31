<!-- src-sha1: fa2d985bfc158445597322c2a44286475f2fcaab -->
# WhatsApp Code Transparency — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** APK-Code-Transparency-JWTs (`fb_code_transparency_signed.jwt`, `code_transparency_signed.jwt`): Format, Signaturzertifikat, Manifest-Inhalt pro Version, lokale Verifikation, In-App-Nutzung; sowie der davon unabhängige native Artifact-Transparency-Verifier `libtransparency.so` (Ed25519-Profile, Protobuf-Layout, Ergebniscodes)

---

## 1. Überblick

"Transparency" bezeichnet in der WhatsApp-Android-APK zwei **voneinander unabhängige** Mechanismen. Nicht vermischen.

| | Bundle Code Transparency | Native Artifact Transparency |
|---|---|---|
| Was | Zwei signierte JWT-Dateien mit SHA-256-Digests der ausgelieferten Code-Dateien | `libtransparency.so`, ein JNI-Ed25519-Verifier für serversignierte Artefakt-Records |
| Dateien | `assets/fb_code_transparency_signed.jwt`, `META-INF/code_transparency_signed.jwt` | `libtransparency.so` (1 Export), Java-Klasse `com.whatsapp.infra.transparency.TransparencyVerifier` |
| Deckt ab | Den eigenen Code der APK: `classes*.dex`, `lib/**/*.so`, einige `assets/`-Deskriptoren, `AndroidManifest.xml` | Heruntergeladene/erzeugte Artefakte: On-Device-ML-Modell-Ledger (Scam-Erkennung), Federated-Analytics-Jobs |
| Signierer | Selbstsigniertes Meta-RSA-Zertifikat, in jedem JWT eingebettet (`x5c`) | Meta-Ed25519-Schlüssel, in der `.so` eingebettet (4 Public Keys) |
| Verifiziert von | Nicht von der App (keine Referenz gefunden, Abschnitt 6); von einer externen Partei mit JWT + APK | Von der App selbst, zur Laufzeit, pro Artefakt |
| Tier der Verbindung zwischen beiden | keine im Code gefunden (`inferred` aus Abwesenheit) | |

Das Research archive-Dokument `Etc/code-transparency.md` beschreibt nur die JWT-Seite und nennt `libtransparency.so` ein Komplement; der Code zeigt keinen Datenfluss zwischen beiden (`inferred`, Abschnitt 8).

Evidenz: JWT-Struktur `found` (dekodierter Header/Payload/Zertifikat, plus Hash-Neuberechnung bei 2.27.2.2); Plattformzweck des Schemas `inferred` (allgemeines Android-App-Bundle-Wissen, nicht in den Dateien genannt); `libtransparency.so`-ELF-Fakten und Dekompilat `found`; nichts `tested` auf einem Live-Server oder Gerät. Verwandte Reports: `WA_NATIVE_LIBS.md` (Bibliothekskatalog), `WA_CENSORSHIP_CIRCUMVENTION.md` (`libgojni.so`-Proxy-Bridge), `WA_CLIENT_INTEGRITY.md`, `WA_CLIENT_MOD_DETECTION.md`, `WA_DEV_BETA_FEATURES.md` (Debug-Policy-Namen).

---

## 2. Bundle Code Transparency: Dateien und Format

### 2.1 Dateien

| Datei | Pfad in der APK | Größe 2.26.34.4 | Größe 2.27.2.2 Consumer | Größe 2.27.2.2 Business |
|---|---|---|---|---|
| `fb_code_transparency_signed.jwt` | `assets/` | 19.690 B | 28.286 B | 9.722 B |
| `code_transparency_signed.jwt` | `META-INF/` | 9.462 B | 21.658 B | 10.298 B |

Beide existieren in Consumer und Business unter denselben zwei Pfaden (`found`, 2.26.33.74 Business, 2.26.49.5 und 2.27.2.2 Business). Die Größen der Spalte 2.26.34.4 gelten für den Consumer-Build.

### 2.2 Envelope

| Element | Wert | Tier |
|---|---|---|
| Format | JWS Compact Serialization, `header.payload.signature`, base64url | `found` |
| Header | `{"typ":"jwt","alg":"RS256","x5c":[<1 entry>]}` | `found` |
| Signaturlänge | 512 Bytes (RSA-4096-Modulusgröße, `inferred` aus der Länge; beide Dateien, 2.27.2.2 Consumer) | `found` (Länge), `inferred` (Schlüsselgröße) |
| `x5c` | genau ein DER-Zertifikat, base64 (Standard, nicht base64url) | `found` |
| Signaturverifikation | weder im Research archive noch hier durchgeführt | `unknown` |

### 2.3 Signaturzertifikat (`x5c[0]`)

Die DER-Bytes sind über beide Dateien und über Consumer und Business byte-identisch, verifiziert mit `openssl x509` an allen vier Extraktionen bei 2.26.34.4 und erneut bei 2.26.49.6 / 2.27.2.2 (`found`). Der Schlüssel wurde seit 2.26.34.4 nicht rotiert.

| Feld | Wert |
|---|---|
| Subject = Issuer (selbstsigniert) | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.` |
| notBefore | 2026-08-18 19:47:11 GMT |
| notAfter | 2028-08-17 19:47:11 GMT |
| Serial | `3171FA94189FD3FD6924A48D160607F559CBA4F4` |
| SHA-256-Fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` |

Ein 2-Jahres-Fenster ab 2026-08-18 deutet auf einen frisch ausgestellten Schlüssel hin (`inferred`); ob er ein älteres Zertifikat ersetzt hat, ist `unknown` (ältere APK-Snapshots wurden nicht verglichen). Das Zertifikat ist selbstsigniert und daher für sich kein Trust Anchor: Ein Verifier braucht den Fingerprint über einen unabhängigen Kanal.

### 2.4 Beabsichtigtes Schema (`inferred`)

Googles bundletool kann beim Bundle-Build ein signiertes Code-Transparency-JWT erzeugen. Der eigene Schlüssel des Entwicklers (getrennt vom Play-Upload-/Distributionsschlüssel) signiert ein Manifest jeder DEX- und Native-Library-Datei mit ihrem SHA-256. Eine Partei mit JWT plus ausgelieferter APK/Split kann die Hashes neu berechnen und Re-Signierung oder vom Distributor eingebrachte Code-Änderungen erkennen. Standard-Tooling beschränkt es auf `classes*.dex` und `lib/**/*.so`. Dieser Zweck steht nicht in den Dateien selbst.

---

## 3. Manifest-Schemata

Die beiden Dateien sind strukturell verschieden, keine Kopien (`found`).

| | `assets/fb_code_transparency_signed.jwt` | `META-INF/code_transparency_signed.jwt` |
|---|---|---|
| Payload-Root | `{"versions":[{"version":4,"codeTransparencyRelatedFile":[...]}]}` | `{"codeRelatedFile":[...]}` |
| Versions-Wrapper | ja, `version: 4` | keiner |
| Digest-Key | `digest` | `sha256` |
| Pfad-Key | `apkPath` (flach, APK-relativ) | `path` (bundle-relativ, modul-präfigiert) + `apkPath` nur für Native Libs |
| `type`-Key | nur am Manifest-Eintrag (`ANDROID_MANIFEST_V2`); alle anderen Einträge ohne Typ | an jedem Eintrag: `NATIVE_LIBRARY` oder `DEX` |
| `AndroidManifest.xml`-Eintrag | ja | nein |
| Scope | `lib/`, `assets/` (Modul-Deskriptoren), `classes*.dex` (seit 2.26.49.6), Manifest | `classes*.dex`, Native Libs aller Module |
| Nächster am Standard-bundletool | nein; das Präfix `fb_` deutet auf ein Meta-Superset (`inferred`) | ja |

Eintragsformen:

| Schema | Eintrag | Keys |
|---|---|---|
| `fb_` | manifest | `apkPath`, `digest`, `type: "ANDROID_MANIFEST_V2"`, `manifestAndResources: {}` |
| `fb_` | lib / asset / dex | `apkPath`, `digest` |
| META-INF | `NATIVE_LIBRARY` | `type`, `path`, `apkPath`, `sha256` |
| META-INF | `DEX` | `type`, `path`, `sha256` (kein `apkPath`) |

Digests sind in beiden 64 Hex-Zeichen (SHA-256). Für Bibliotheken, die in beiden Dateien vorkommen, sind die Digests gleich (`found`: `libunwindstack_binary.so`, `libsuperpack.so`, weitere).

### 3.1 Modulzuordnung im META-INF-Feld `path`

| Modul-Präfix | Bedeutung | Tier |
|---|---|---|
| `base/` | Basismodul (`base/dex/classesN.dex`, `base/lib/<abi>/...`) | `found` |
| `proxyservice/` | Dynamic-Feature-/Asset-Modul mit `libgojni.so` (4 ABIs) | `found` |
| `npu_sr_qnn`, `npu_sr_qnn_v68`, `_v69`, `_v73`, `_v75`, `_v79`, `_v81` | Qualcomm-QNN-HTP-Asset-Module, nur Consumer | `found` |

Das `fb_`-JWT listet die Modul-Deskriptoren `assets/app_modules/contents/proxyservice.json` und `proxyservice.config.{x86_64,x86,armeabi_v7a,arm64_v8a}.json` mit Digests (`found`, bei 2.27.2.2 in Consumer und Business identisch).

---

## 4. Inhalt pro Version

### 4.1 Eintragszahlen

| Version | App | `fb_`-Einträge | META-INF-Einträge | Tier |
|---|---|---|---|---|
| 2.26.34.4 | Consumer | 94 (1 Manifest + 93 lib/assets) | 28 (16 `NATIVE_LIBRARY` + 12 `DEX`) | `found` |
| 2.26.33.74 | Business | 27 | 24 | `found` |
| 2.26.49.6 | Consumer | 137 | 71 (55 + 16) | `found` |
| 2.26.49.5 | Business | 38 | 33 | `found` |
| 2.27.2.2 | Consumer | 137 | 71 (55 `NATIVE_LIBRARY` + 16 `DEX`) | `found` |
| 2.27.2.2 | Business | 38 | 33 (16 + 17) | `found` |

Die Zahlen bei 2.27.2.2 entsprechen 2.26.49.6; das Wachstum von 2.26.34.4 zu 2.26.49.6 kam von neuer Abdeckung, nicht von einer Schema-Änderung.

### 4.2 Aufschlüsselung 2.27.2.2

| JWT | App | Zusammensetzung | Tier |
|---|---|---|---|
| `fb_` | Consumer | 1 `ANDROID_MANIFEST_V2` + 104 unter `assets/` + 16 unter `lib/` + 16 `classes*.dex` | `found` |
| `fb_` | Business | 1 Manifest + 8 `assets/` + 12 `lib/` + 17 dex | `found` |
| META-INF | Consumer | `base` 32, `proxyservice` 4, 7 QNN-Module x 5 = 35 (gesamt 71) | `found` |
| META-INF | Business | `base` 29, `proxyservice` 4 (gesamt 33; 16 nativ = `libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary` x 4 ABIs) | `found` |

QNN-Module (7 x 5 Dateien, nur Consumer-META-INF, kein `npu_sr_qnn`-Pfad in den Business-JWTs): `libQnnHtp.so`, `libQnnSystem.so`, `libQnnHtpV<nn>Skel.so`, `libQnnHtpV<nn>Stub.so`, `libqnn_htp_<variant>_abi_placeholder.so` (`found`).

### 4.3 Bibliotheks-Digests pro Version (SHA-256, gekürzt)

| Bibliothek | ABI | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|---|---|---|---|---|
| `libgojni.so` (`proxyservice`) | arm64-v8a | `aa8dc6d4...` | `75ddf6b2...` | `75ddf6b2...` (Consumer = Business) |
| `libgojni.so` | x86_64 / x86 / armeabi-v7a | nicht erfasst | nicht erfasst | `ab043589...` / `8349b0d1...` / `4257d08f...` |
| `libsuperpack.so` | x86_64 | `481c4ce7...` | nicht erfasst | `481c4ce7...` |
| `libsuperpack.so` | arm64-v8a | nicht erfasst | nicht erfasst | `fe24d809...` |
| `libunwindstack_binary.so` | x86_64 | `20a153c3...` | nicht erfasst | `42a71d55...` |
| `libunwindstack_binary.so` | arm64-v8a | nicht erfasst | nicht erfasst | `4ee16d0c...` |
| `libs.so` (Superpack-Container) | arm64-v8a | nicht gelistet | gelistet (Consumer) | `3fc61f23...` (Consumer) |
| `libs.so` | x86_64 | nicht gelistet | gelistet | `ddae7a6b...` (Consumer), `578de9b3...` (Business) |
| `libs.so` | arm64-v8a, Business | nicht gelistet | in Business nicht gelistet | `a09991fb...` |
| `proxyservice.json`-Deskriptor | n/a | nicht erfasst | nicht erfasst | `81cf1770...` |

Alle Werte `found`. Der `libgojni.so`-arm64-Digest von 2.26.34.4 weicht von 2.26.49.6 ab, das Proxy-Binary hat sich also dazwischen geändert; von 2.26.49.6 auf 2.27.2.2 hat es sich nicht geändert. `libsuperpack.so` x86_64 ist seit 2.26.34.4 unverändert; `libunwindstack_binary.so` wurde irgendwann nach 2.26.34.4 neu gebaut (Änderungszeitpunkt `unknown`, 2.26.49.6 für diese Lib nicht verglichen).

Die frühere Research archive-Notiz "Business liefert kein `libs.so` aus" stimmte für den Vergleichstext von 2.26.49.6, ist aber bei 2.27.2.2 **falsch**: Business listet `base/lib/<abi>/libs.so` für alle 4 ABIs in seinem META-INF-JWT, mit anderen Hashes als beim Consumer. Business listet `libSecureComponent.so` nicht. `libs.so` fehlt im Business-`fb_`-JWT (`found`). Ob Business 2.26.49.5 `libs.so` gelistet hat, wurde nicht erneut geprüft (`unknown`).

### 4.4 Kein `libproxyservice.so`

Kein JWT enthält bei irgendeiner geprüften Version einen `libproxyservice*`-Eintrag (`found`). Das einzige native Objekt, das dem Modul `proxyservice` zugeordnet ist, ist `libgojni.so`; das Modul erscheint im `fb_`-JWT nur als Deskriptor-JSON. Zur Rolle der Proxy-Bridge siehe `WA_CENSORSHIP_CIRCUMVENTION.md`; ob das dort genannte `libproxyservice.so` ein älteres oder umbenanntes Artefakt ist, ist `unknown`.

---

## 5. Lokale Verifikation

### 5.1 Hash-Neuberechnung (2.27.2.2, `found`)

Methode: JWT-Payload dekodieren, die gelisteten Dateien aus `base.apk` und `split_config.arm64_v8a.apk` neu hashen, vergleichen.

| Check | Consumer | Business | Ergebnis |
|---|---|---|---|
| `fb_`-Einträge vs `base.apk` | 120 von 121 stimmen (104 assets + 16 dex) | 25 von 26 stimmen (8 assets + 17 dex, wie vom Research archive gezählt) | alle stimmen außer dem Manifest-Eintrag |
| DEX-Anzahl | `classes.dex` + `classes2..16.dex` = 16 | 17 | entspricht den DEX-Einträgen in beiden JWTs |
| arm64-v8a-Split-Libs | `libsuperpack.so`, `libunwindstack_binary.so`, `libs.so` stimmen mit dem META-INF-JWT | nicht erneut ausgeführt | `libgojni.so` liegt nicht im lokalen Split, Hash nicht erneut geprüft |

`AndroidManifest.xml` stimmt nicht: Der Digest gilt für die `ANDROID_MANIFEST_V2`-Bundle-Form, die sich aus dem installierten Binär-Manifest nicht neu berechnen lässt. Ob er gegen das Bundle-Manifest verifiziert, ist `unknown`.

### 5.2 Verifikationsschritte (eigene Beobachtung, nicht aus den Dateien)

| Schritt | Aktion |
|---|---|
| 1 | JWT an `.` splitten; Header und Payload base64url-dekodieren (Padding ergänzen) |
| 2 | `x5c[0]` base64-dekodieren, `openssl x509 -inform DER -noout -subject -issuer -dates -serial -fingerprint -sha256` ausführen, mit Abschnitt 2.3 vergleichen |
| 3 | RS256-Signatur mit dem Public Key des Zertifikats verifizieren (in diesem Projekt nicht durchgeführt) |
| 4 | Für jeden gelisteten Pfad die Datei in APK/Split mit SHA-256 hashen, mit `digest` / `sha256` vergleichen |
| 5 | Eine Vertrauensentscheidung nur als gültig behandeln, wenn der Fingerprint aus einer unabhängigen Quelle stammt |

Nutzen: Integritäts-Baseline, dass ein lokaler Dekompilat-Baum dem entspricht, was Metas Build signiert hat; günstiger Diff zwischen Versionen (Digests vergleichen, keine Dekompilierung nötig).

### 5.3 Bezug zur APK-v1-Signatur

`META-INF/MANIFEST.MF` der 2.27.2.2-Consumer-APK listet beide JWT-Dateien mit eigenen SHA-256-Einträgen (`found`: `META-INF/code_transparency_signed.jwt` und `assets/fb_code_transparency_signed.jwt`). Die JWT-Dateien selbst sind also von der normalen APK-Signatur abgedeckt, getrennt von den Digests, die sie enthalten.

---

## 6. Was die App mit den JWTs macht

| Frage | Antwort | Tier |
|---|---|---|
| Referenziert Smali einen der Dateinamen (`code_transparency`, `fb_code_transparency`)? | Kein Treffer in irgendeinem `smali*`-Baum des Consumer 2.27.2.2 (nur `original/META-INF/MANIFEST.MF` und `BNDLTOOL.SF` enthalten den Namen) | `found` |
| Parst oder verifiziert die App sie zur Laufzeit? | kein In-App-Consumer gefunden; nativer oder reflektiver Zugriff nicht ausgeschlossen | `inferred` (Negativ aus Abwesenheit) |
| Wer konsumiert sie? | Ein externer Verifier mit JWT und APK/Split (Abschnitt 2.4) | `inferred` |
| Vorhandensein von `BNDLTOOL.SF` | `original/META-INF/BNDLTOOL.SF` ist die von bundletool erzeugte Signaturdatei, konsistent mit der Bundle-Build-Pipeline | `found` (Datei), `inferred` (Bedeutung) |

---

## 7. Native Artifact Transparency: `libtransparency.so`

### 7.1 ELF-Fakten

| Element | 2.26.49.6 | 2.27.2.2 | Tier |
|---|---|---|---|
| Größe | 49.720 B | 50.424 B (+704) | `found` |
| sha256 | `c0246271...f6ae` | `716c1410...45f7` | `found` |
| build-id | `4466f12f1a8761cba32b8f8ad32ac13ae2702cea` | `32f4553400046a574e7a3cd255db1a79c864112a` | `found` |
| Export | 1: `Java_com_whatsapp_infra_transparency_TransparencyVerifier_nativeVerifyTransparentArtifact` | gleich, Offset 0x4b88 (vorher 0x4afc) | `found` |
| NEEDED | `libsodium.so`, `liblog.so`, `libc++_shared.so`, `libc.so` | identisch | `found` |
| Crypto-Import | nur `crypto_sign_open` (libsodium) | identisch | `found` |
| Imports | 76 (36.1: 75; +`__register_atfork`, `stderr` ersetzt `__sF`) | identisch mit 49.6 | `found` |
| Größe 2.26.36.1 | 59.960 B | n/a | `found` |

Urteil 2.27.2.2 (`found`): nur Rebuild. Gleiche Logik, Daten, Schlüssel, Profile, Namespaces und Max Age. Die Unterschiede betreffen die Toolchain: neue `.note.gnu.property`-Section, neue build-id, um etwa 0x8c verschobene Offsets, einige ausgelagerte C++-Helper (4 winzige hinzugekommene Funktionen, Zweck `inferred`). Die 13 `SignatureResponse`-Vtable-Slots, die im Funktions-Diff als "entfernt" gelistet sind, sind ein Ghidra-Bulk-Dump-Artefakt, kein entfernter Code (der Code stimmt Wort für Wort an verschobenen Adressen überein).

### 7.2 Java-Seite

| Element | Wert | Tier |
|---|---|---|
| Klasse | `com.whatsapp.infra.transparency.TransparencyVerifier`, lädt `System.loadLibrary("transparency")` | `found` |
| Native Signatur | `nativeVerifyTransparentArtifact([B proof, [B expectedDigest, String policyName)I` | `found` |
| Wrapper | `A00(policyName, proof, expectedDigest)`; Guards "Proof bytes are empty", "Expected digest is empty", "Policy name is empty"; `0` = OK, anderes `n` wird zu "Transparency verification failed with native error code n" | `found` (2.26.49.6-Smali) |
| Aufrufer 2.26.49.6 | `X/1hO` (ODML-Modell-Ledger-Check, Policy `odml_prod`, SHA-256 des signierten Inhalts als Digest übergeben), `X/WrO`, `X/Xsh` (reflektive Referenz `verify([B[BLjava/lang/String;)`), `FaReportingOrchestrator` (`fa_job_prod`) | `found` |
| Aufrufer 2.27.2.2 | `smali/X/1gh`, `X/Rid`, `X/Qnl`, `FaReportingOrchestrator` (`fa_job_prod`); `TransparencyVerifier` in `smali_classes13` | `found` |
| Strings nahe dem Modell-Check | `LEDGER_VERIFICATION_FAILED`, "Failed to build SignatureResponse for model " | `found` |

Obfuskierte Aufrufer-IDs rotieren pro Build; die Sets von 49.6 und 2.27.2.2 unterscheiden sich, und keines ist für spätere Builds aktuell.

### 7.3 Protobuf-Layout (Package `facebook.bt`, protobuf-lite 3.20.3)

| Message | Feld | Nummer | Typ | Verwendung |
|---|---|---|---|---|
| `Epoch` | `inner` | **1** | uint64 | Epoch-Zähler |
| `SignatureMessage` | `version` | **1** | uint32 | Record-Version |
| | `namespace` | **2** | string | Artefakt-Namespace, gegen die Allow-List des Profils geprüft |
| | `timestamp` | **3** | uint64 | Millisekunden |
| | `epoch` | **4** | `Epoch` | |
| | `digest` | **5** | bytes | SHA-256 des Artefaktinhalts (Hash vom Java-Aufrufer berechnet) |
| `SignatureResponse` | `message` | **1** | `SignatureMessage` | |
| | `signature` | **2** | bytes | Detached-Ed25519-Signatur, 64 B |
| | `key_id` | **3** | uint32 | optional; wählt den Verifikationsschlüssel |
| | `serialized_message` | **4** | bytes | optional; die exakt signierten Bytes |

`found`: Feldnummern aus den Serializer-Tags gelesen (`0x08/0x12/0x18/0x22/0x2a` für `SignatureMessage`, `0x0a/0x12/0x18/0x22` für `SignatureResponse`), bei 2.27.2.2 unverändert. Dasselbe Layout erscheint auch als protobuf-c-Deskriptoren in `libohai.so` (siehe `WA_NATIVE_LIBS.md`).

### 7.4 Verifikationsprofile (Policy-Name-Argument)

Alle fünf tragen `max_age` 0x76a700 s = 7.776.000 s = 90 Tage (`found`, fünf Stores im Export, bei 2.27.2.2 unverändert).

| Policy | Erlaubte Namespaces | Key-Set | Verwendung |
|---|---|---|---|
| `fa_job_prod` | `prod.whatsapp_federated_analytics_jobs` | prod (2 Keys) | Federated-Analytics-Job-Artefakte, `FaReportingOrchestrator` |
| `fa_job_debug` | `test.` und `prod.whatsapp_federated_analytics_jobs` | Debug-Union (4 Keys) | Debug-Hook |
| `odml_prod` | `prod.whatsapp_odml_scam_detection`, `prod.whatsapp_odml_scam_detection_groups` | prod (2 Keys) | On-Device-ML-Modell-Ledger |
| `odml_staging` | dieselben 4 (`test.` + `prod.` x 2 Namen) | Debug-Union | Staging |
| `odml_debug` | dieselben 4 | Debug-Union | Debug-Hook |

Die Namespaces `whatsapp_federated_analytics_jobs` und `whatsapp_odml_scam_detection_groups` erscheinen erstmals bei 2.26.49.6; 2.26.36.1 hatte nur `whatsapp_odml_scam_detection` (`found`). Der Zweck der Artefakte ist aus den Namen `inferred`. Die Debug-Policy-Namen sind auch als Test-Hooks in `WA_DEV_BETA_FEATURES.md` gelistet; die Prod-Policies sind die, die die ausgelieferten Aufrufer nutzen.

### 7.5 Eingebettete Schlüssel

| Set | Key-IDs | Wo | Tier |
|---|---|---|---|
| nur Debug | 177, 206 | `.rodata`, 2.26.49.6 Offset 0x29cc, 2 Einträge | `found` |
| prod | 212, 187 | `.rodata`, 2.26.49.6 Offset 0x2a14, 2 Einträge | `found` |

Eintragsformat: u32 Little-Endian Key-ID, gefolgt von einem 32-Byte-Ed25519-Public-Key. Bei 2.27.2.2 sind alle vier byte-identisch an den Datei-Offsets 10848, 10884, 10920, 10956. Die Schlüsselwerte stehen im Research archive `functions.md` Abschnitt 3 (Public Keys, hier nicht reproduziert). Jede Key-ID entspricht dem letzten Byte ihres Public Keys (`found` als Muster); dass das Absicht ist, ist `inferred`. Welche Schlüssel aktiv sind und wer die privaten Hälften hält, ist `unknown`.

### 7.6 Algorithmus (`found`, Dekompilat von 2.26.49.6, bei 2.27.2.2 unverändert)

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

| Code | Bedeutung | Tier |
|---|---|---|
| 0 | alle Checks bestanden | `found` |
| 1 | Proof leer oder `SignatureResponse`-Parse fehlgeschlagen | `found` |
| 2 | Signatur- oder Feldgleichheits-Fehler | `found` |
| 3 | Digest leer oder abweichend vom erwarteten Digest | `found` |
| 4 | Namespace vom Profil nicht erlaubt | `found` |
| 5 | älter als 90 Tage | `found` |
| 6 | Policy null, unbekannt oder JNI-String-Fetch fehlgeschlagen | `found` |

Details: Die Detached-Signatur wird der Message vorangestellt, um libsodiums Attached-`crypto_sign_open` zu füttern (Helper `FUN_00105e14`, ein im Research archive vergebener Name, kein Original-Symbol). Ein Timestamp in der Zukunft wird nie als abgelaufen gemeldet (Altersprüfung durch `ts < now` geschützt). Die Bibliothek enthält keine Merkle-, Inclusion-Proof-, Checkpoint-, Witness- oder Cosignature-Logik: nur Ed25519 + Feldgleichheit + Namespace + Alter (`found` als Dekompilat; das Negativ ist `inferred` aus Abwesenheit). Solche Checks, falls vorhanden, liegen woanders (das Research archive verortet sie in `libohai.so`).

---

## 8. Wichtige Unterscheidungen

| Nicht verwechseln | Grund |
|---|---|
| Bundle-Code-Transparency-JWT vs `libtransparency.so` | anderer Signierer (selbstsigniertes RSA-Zertifikat vs 4 eingebettete Ed25519-Schlüssel), anderes Objekt (APK-Code-Dateien vs Laufzeit-Artefakte), anderer Verifier (extern vs In-App). Kein gemeinsamer Code oder gemeinsame Daten gefunden. |
| `fb_code_transparency_signed.jwt` vs `code_transparency_signed.jwt` | anderes Schema, anderer Digest-Key-Name und Scope; Überschneidung nur bei Native-Lib-Digests |
| JWT-`digest`-Treffer vs Signaturgültigkeit | ein Digest-Treffer sagt, dass die Datei den gelisteten Bytes entspricht; er beweist nichts, solange Signatur und Zertifikat-Fingerprint nicht geprüft sind (hier nicht geschehen) |
| Debug-Policy-Namen vs Produktion | `fa_job_debug`, `odml_debug`, `odml_staging` akzeptieren `test.*`-Namespaces und die 4-Key-Union; ausgelieferte Aufrufer nutzen `fa_job_prod` / `odml_prod` |
| Key Transparency (Account-Keys) vs Code-/Binary-Transparency | `WA_NATIVE_LIBS.md` listet einen Key-Transparency-Verifier in `libwhatsappmerged.so`; das ist ein von beiden hier behandelten Mechanismen getrenntes Subsystem |

---

## 9. Hinweise / Grenzen

- Nur statische Analyse. Kein Traffic mitgeschnitten, kein Geräte-Lauf, keine Interaktion mit Live-Servern; nichts hier ist `tested`.
- JWT-Fakten stammen aus dem Dekodieren der in der APK eingebetteten Dateien; die im Research archive gehaltenen Rohkopien sind nur das 2.26.34.4-Paar. Die Zahlen für 2.26.49.6 und 2.27.2.2 stammen aus den Re-Verifikationsdurchläufen des Forschungsarchivs; die Smali-Abwesenheitsprüfung, die JAR-Manifest-Einträge und die Signaturlänge wurden direkt am Consumer-2.27.2.2-apktool-Baum erneut geprüft.
- Das `libtransparency.so`-Dekompilat (Algorithmus, Schema, Schlüssel) wurde an 2.26.49.6 erstellt; 2.27.2.2 wurde per Diff und Stichproben verglichen, Urteil nur Rebuild.
- Obfuskierte Java-Aufrufer (`X/1hO`, `X/WrO`, `X/Xsh`, `X/1gh`, `X/Rid`, `X/Qnl`) sind versionsspezifisch und ändern sich.

Unbekannt / nicht verifiziert:

| # | Punkt | Grund |
|---|---|---|
| 1 | RS256-Signaturgültigkeit beider JWTs | Verifikation nie durchgeführt |
| 2 | Ob das `fb_`-Format eine Meta-Erweiterung oder eine von anderen Publishern genutzte Google-Variante ist | keine APK anderer Publisher verglichen |
| 3 | Ob der `ANDROID_MANIFEST_V2`-Digest dem Bundle-Manifest entspricht | aus dem installierten Binär-Manifest nicht neu berechenbar |
| 4 | Ob Google Play oder eine andere Partei die JWTs konsumiert | kein In-App-Consumer gefunden; externe Nutzung nicht beobachtbar |
| 5 | Ob das Signaturzertifikat ein älteres ersetzt hat | keine älteren Snapshots verglichen |
| 6 | Version, bei der sich `libunwindstack_binary.so` nach 2.26.34.4 geändert hat | Zwischenversionen nicht verglichen |
| 7 | Ob Business 2.26.49.5 `libs.so` gelistet hat | nicht erneut geprüft |
| 8 | `libgojni.so`-Hash-Abgleich gegen einen lokalen Split | nicht im lokalen arm64-Split |
| 9 | Jeder Datenfluss-Link zwischen JWT-Schema und `libtransparency.so` | nur Abwesenheit von Evidenz |
| 10 | Wie der Server `SignatureResponse` baut und `key_id` wählt | vom Client nicht ableitbar |
| 11 | Ob Key-ID = letztes Public-Key-Byte Absicht ist | nur `inferred`-Muster |
| 12 | Welche der vier eingebetteten Ed25519-Schlüssel aktiv sind und wer sie hält | aus dem Binary nicht ableitbar |
| 13 | Ob außerhalb von `libtransparency.so` ein Merkle-/Witness-Check existiert | in diesem Report nicht abgedeckt |
| 14 | Echte Artefakttypen hinter den `odml_*` / `fa_job_*`-Namespaces | nur Namen (`inferred`) |
| 15 | Laufzeitverhalten von allem oben auf einem Gerät | nie ausgeführt |
