<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp Payments: UPI, NPCI-OTP-Regeln und Common Library — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Asset-Satz der NPCI Common Library (CL) (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), die base64-Fragment-Feldtemplates und ihre Dekodierung, der hartkodierte `salt`-Builder, `credType`-Enumerationen und CL-Fehlercodes, Credential-/Challenge-Blockformate, das OTP-Auto-Read-Regelwerk (`npci_otp_rules.json`, beide Generationen) und seine Konsumenten, Entwicklung pro Version (2.26.34.4 → 2.26.49.6 → 2.27.2.2), Inhalt des Business-Builds

---

## 1. Überblick

Die UPI-PIN-Eingabe und der Umgang mit Bank-Credentials in Indien sind an eine eingebettete, NPCI-eigene Bibliothek unter `org.npci.upi.security.*` (die „CL") delegiert. Dieser Report behandelt die **Daten-Assets** der CL und die **Credential-/OTP-Blockformate**, die die CL konsumiert und erzeugt. Das übrige Payments-Feature (Proto-Messages, Rails, GraphQL-Ops, AIDL-Architektur, Device-Binding-Crypto, Flags) steht in `WA_PAYMENTS.md` (Abschnitte 3, 6, 10); dieser Report ergänzt nur, was dort fehlt, und wiederholt es nicht. Die GraphQL-doc_ids der `Upi*`-Ops stehen in `WA_GRAPHQL_MEX_IDS.md`.

| Baustein | Wo (2.27.2.2) | Rolle | Tier |
|---|---|---|---|
| Feldtemplates | `assets/version.properties` (14 Keys), `assets/version_cl_1.5.properties` (10 Keys) | base64-Fragmente von `{[field]\|[field]\|...}`-Message-Templates | `found` (Dekodierung), Auswahllogik `unknown` |
| Eingabevalidierung | `assets/validation.properties` | 3 aktive Regexe + auskommentierte, reichhaltigere Taxonomie | `found` |
| String-Bundle | `assets/cl-messages_en_us.properties` (2083 B) | 7 payinfo-Labels, 3 Validierungsmeldungen, `l05`–`l32` Fehlertext | `found` |
| Leere Stubs | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 leere Keys) | Platzhalter | `found` |
| OTP-Regeln | `assets/npci/npci_otp_rules.json` (636 B, 7 Regeln) | SMS-Absender/Trigger/OTP-Regex-Satz | `found` |
| Legacy-Generation | `assets/cl18/*` (ältere Kopien von allem oben + 5-Regeln-OTP-Datei) | ältere CL-Generation, Consumer-Spiegel `com.whatsapp.npci.cl18.*` | `found` |
| Loader | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | liest `cl-app`-, `validation`-, `version`-`.properties`, `cl-messages_` + Locale | `found` |
| Salt-Builder | `...pinactivitycomponent.o0000O00` | verbindet Payment-Felder mit `\|` aus dem `salt`-Bundle-JSON | `found` (Struktur) |
| Challenge-Builder | `...pinactivitycomponent.o000000O` | Blobs mit Präfix `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` | `found` (Präfixe) |
| PIN/OTP-UI | `...pinactivitycomponent.GetCredential` | baut Credential-JSON, cached den OTP-Typ | `found` |
| OTP-Consumer | `...pinactivitycomponent.o000O0O0` | wendet OTP-Regeln an | `found` |

Obfuskierte Klassen-IDs gelten für 2.27.2.2, sofern nicht anders getaggt. Research archive-Evidenz älterer Builds ist getaggt (2.26.34.4 Roh-Assets, 2.26.49.6 Re-Verifikation). Die gesamte Analyse ist statisch (Asset-Reads, smali-Strings); nichts wurde auf der Leitung mitgeschnitten oder ausgeführt. Ob der Payment-Flow zur Laufzeit die Top-Level- oder die `cl18`-Generation bindet, ist `unknown`.

---

## 2. Asset-Inventar pro Build

### 2.1 Consumer 2.27.2.2 (`found`)

| Datei | Top-Level | `cl18/` | Hinweise |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | leer |
| `cl-util.properties` | 11 B (Keys `1`–`4`, leere Werte) | 14 B | kein Inhalt |
| `validation.properties` | 570 B | 585 B (CRLF) | beide inhaltsgleich mit der Research-Kopie von 2.26.34.4 (Diff nach CR-Entfernung leer) |
| `version.properties` | 1014 B, **14 Keys** | 624 B, 10 Keys | Keys 1–10 zwischen den Generationen identisch (`cl18` ohne abschließenden Zeilenumbruch); Keys 11–14 nur Top-Level |
| `version_cl_1.5.properties` | 577 B, 10 Keys | fehlt | unterscheidet sich von `version.properties` nur in Key `4` |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | nur Zeile `l30` unterscheidet sich (6 vs. 15 `credType`-Werte) |
| `npci/npci_otp_rules.json` | 636 B, 7 Regeln | 490 B, 5 Regeln | Abschnitt 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Prüfung | Ergebnis |
|---|---|
| CL-Assets in `assets/` | nur `version_cl_1.5.properties` (byte-identisch mit der Consumer-Datei) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | fehlen |
| `org/npci`-smali-Referenz | keine |
| Business-Stand 2.26.49.6 | nicht geprüft (`unknown`) |

Business trägt in diesem Build also keine CL-Runtime; sein India-UPI-Code ist das separate Paket `payments.indiaupi.smb.*` (siehe `WA_PAYMENTS.md` Abschnitt 3).

---

## 3. `version.properties`: Fragment-Templates

### 3.1 Header (`found`, 2.26.34.4 und 2.27.2.2 identisch)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

Die beiden auskommentierten `1.0=`-Zeilen beschreiben eine ältere Feldreihenfolge (`commonLibraryVersion`, `componentMessage`, `randomNumber`), die nicht mehr zum kodierten Payload passt; der Hinweis „Changed Number 4" passt dazu, dass der Payload nach dem Schreiben der Kommentare geändert wurde (`inferred`). Die Auflösung „Common Library" ist `inferred` aus dem Literal `[commonLibraryVersion]` und der Benennung `CLRemoteService`/`cl-`; kein String schreibt sie aus.

### 3.2 Keys 1–10: Offset-Slices eines base64-Strings (`found`, in 2.27.2.2 reproduziert)

Keys 1–10 sind keine aufeinanderfolgenden Stücke. Jeder ist ein exakter Substring des base64 des untenstehenden Templates an den angegebenen Offsets (10 von 10 passen, per Skript gegen die 2.27.2.2-Datei geprüft; dieselben Offsets wie bei der Research-Dekodierung von 2.26.34.4):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Key | Offset in base64 | Eigenständige Dekodierung (2.26.34.4 Research) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | kein gültiges UTF-8 |
| 3 | 33 | kein gültiges UTF-8 |
| 4 | 85 | kein gültiges UTF-8 (`...[deviceId]\|[credType]}`-Tail) |
| 5 | 39 | Längenfehler |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | Längenfehler |
| 9 | 49 | Längenfehler |
| 10 | 5 | Längenfehler |

Die Verkettung der Keys 1→10 rekonstruiert den String nicht (sauberer Text mit Binärdaten durchsetzt, `found` als Negativergebnis). Welche Slices zur Laufzeit in welcher Reihenfolge gewählt werden, ist `unknown`: der Loader `OooOOOO` wurde nur bis zum `Properties.getProperty`-Aufruf gelesen, der Fragment-Consumer wurde nicht verfolgt.

### 3.3 Keys 11–14 (`found`)

| Key | Inhalt | Dekodierstatus |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | Slice des eRupee-Variant-Templates, Offset 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | Slice desselben Templates, Offset 118 (beginnt dort, wo Key 11 endet) |
| 13 | volles base64, gepaddet | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | volles base64, ungepaddet | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

Die Keys 11 + 12 zusammengefügt (mit einem Dummy-Zeichen vorne, um auf eine 4-Zeichen-Grenze zu kommen) dekodieren zu `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). Sie sind Slices des 8-Felder-Templates mit `[eRupeeWalletAddress]` vor `[credType]`, die Offsets passen zu `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` als volles Template; nur der Tail ist direkt dekodiert).

### 3.4 `version_cl_1.5.properties` (`found`)

Gleicher Header und gleiche Keys wie `version.properties`, außer dass Key `4` kürzer ist (`mVyXXxbZGV2aWNlSWRdfQ==`). Alle zehn Fragmente passen an denselben Offsets zu Substrings des Templates **ohne** `[credType]`:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

Der Dateiname enthält die CL-Version `1.5`; der Verzeichnisname `cl18` deutet auf CL 1.8 hin (`inferred`; das Challenge-Präfix `2.3-v1.8` in Abschnitt 7.2 stützt das). Ob `version_cl_1.5` ein Fallback, ein Rollback-Ziel oder toter Ballast ist, ist `unknown`. Es ist das einzige CL-Asset, das Business ausliefert.

### 3.5 Feldvokabular

| Feld | Im 8-Felder-Template | In Key 13 | In Key 14 | Im Salt-Builder `o0000O00` (Abschnitt 4) |
|---|---|---|---|---|
| `txnAmount` | ja | ja | ja | ja |
| `txnId` | ja | ja | ja | nein (als Argument übergeben, `inferred`) |
| `payerAddr` / `payeeAddr` | ja | ja | ja | ja |
| `appId`, `mobileNumber`, `deviceId` | ja | ja | ja | ja |
| `credType` | ja | ja | ja | nein (Argument, `inferred`) |
| `txnTimestamp` | nein | ja | ja | ja |
| `purposeCode`, `initiationMode` | nein | ja | nein | nein |
| `eRupeeWalletAddress` | nur Keys 11/12 | nein | nein | ja |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | nein | nein | nein | ja |

---

## 4. Hartkodierter `salt`-Builder (`o0000O00`, 2.27.2.2, Struktur `found`)

`o0000O00.OooO00o(Context, String, String, String)` liest das `salt`-Bundle-JSON (Keys unten aufgelistet) und baut einen mit `|` verbundenen String. Aus smali gelesen (kein Decompile), daher ist die Register-zu-Feld-Zuordnung aus der Instruktionsreihenfolge `inferred`.

| Schritt | Detail |
|---|---|
| Aus dem `salt`-JSON gelesene Felder | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (Strings, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (String) |
| Join | `StringBuilder` zuerst mit zwei String-Argumenten (Identität nicht verfolgt), dann jedes Nicht-null-Feld gefolgt von `\|` |
| Anfüge-Reihenfolge (aus Registern `inferred`) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (falls nicht leer), `bioAuthRef` |
| Tail | abschließendes `\|` wird entfernt, wenn es das letzte Zeichen ist |
| `random` | in diesem Pfad gelesen, aber nicht angehängt (`inferred`) |
| Übergabe | Ergebnis wird mit den App-/Trust-Werten an `o000oOoO.OooO00o(String,String,String,String)` übergeben |

Diese hartkodierte Reihenfolge weicht von den `version.properties`-Templates ab (die mit `txnAmount` beginnen). Wie sich Templates und dieser Builder zueinander verhalten (Template nach CL-Version gewählt vs. Template in diesem Pfad ungenutzt), ist `unknown`. Die Asset-Templates nicht mit der On-the-wire-Salt-Reihenfolge gleichsetzen.

Ein zweiter Per-Credential-JSON-Pfad in `GetCredential` (`OooO00o` rund um das Literal `{ "version": "1.0", "credType": "`) liest `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` mit Default `""` und einem `|`-Trenner (`found`-Strings; zusammengesetzte Reihenfolge nicht verfolgt).

---

## 5. `validation.properties` (`found`)

| Key | Wert |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Auskommentierte (inaktive) Taxonomie mit zur Laufzeit substituierten `[min]`/`[max]`: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. Der Header-Kommentar sagt, die Datei „is read by the component and the validation is imposed based on that" (`found`). Die Verwendung der begrenzten Varianten an anderer Stelle zur Laufzeit ist `unknown`. `cl18/validation.properties` (585 B, CRLF-Zeilenenden) ist nach CR-Entfernung inhaltsgleich mit der 570-B-Top-Level-Datei (`found`, Diff leer).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Labels und Validierungsmeldungen (`found`)

| Key | Text |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 CL-Fehlertabelle `l05`–`l32` (`found`)

In `o0000O00` referenzierte `L`-Codes (2.27.2.2, const-string-Zählung): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, dazu `L40`. `L05`, `L18`–`L23`, `L26` werden in dieser Klasse nicht referenziert (andere Klassen nicht durchsucht, die Verwendung ist daher `unknown`).

| Code | Meldung | In `o0000O00` referenziert |
|---|---|---|
| l05 | Technical Issue, please try after some time | nein |
| l06 | Key Code has not been provided in input | ja |
| l07 | Error while parsing Key Code from input | ja |
| l08 | XML Payload has not been provided in input | ja |
| l09 | Error while parsing XML Payload from input | ja |
| l10 | Error while parsing Controls from input | ja |
| l11 | Error while parsing Configuration from input | ja |
| l12 | Salt has not been provided in input | ja |
| l13 | Error while parsing Salt from input | ja |
| l14 | Error while parsing Pay Info from input | ja |
| l15 | Error while parsing Locale from input | ja |
| l16 | Unknown error occurred | nur Code (`L16`, kein Message-Key) |
| l17 | Trust has not been provided | ja |
| l18 | Mandatory salt values have not been provided | nein |
| l19 | Error while parsing mandatory salt values | nein |
| l20 | Trust is not valid | nein |
| l21 | Need to initialize first | nein |
| l22 | Valid SecurePinUrl missing from Cred Allowed | nein |
| l23 | Invalid response received from issuer bank for ATM Pin | nein |
| l24 | CredType is missing | ja |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | ja |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | nein |
| l27 | CredType and TransactionId should be an array | ja |
| l28 | TransactionId count is not same as CredType | ja |
| l29 | TransactionId can not be same | ja |
| l30 | Invalid cred type. Supported-[...] (Abschnitt 6.3) | ja |
| l31 | Transaction Id is missing | ja |
| l32 | Invalid Controls combo received. | ja |
| `L40` | `Lite or Biometric key not found` (Literal im Code, **kein** Bundle-Key) | ja (neu gegenüber dem Bundle von 2.26.34.4) |

Im selben Method gesehene Auslösebedingungen (`inferred` aus `String.contains`-Prüfungen, Kontrollfluss nicht dekompiliert): `L32` feuert, wenn der Controls-String sowohl `AADHAAR` als auch `ATMPIN` enthält; `L40` feuert, wenn er `BIOAUTH`, `ARQC` oder `IDENTITY` enthält und kein `NPCI-LITE`-Key vorhanden ist. Die übrigen Auslöser (was `L25`, `L28` usw. auslöst) wurden nicht verfolgt.

### 6.3 `credType`-Werte pro Generation (`found`)

| `credType` | `cl18`-Bundle (6 Werte) | Top-Level-Bundle (15 Werte) |
|---|---|---|
| `setMpin` | ja | ja |
| `changeMpin` | nein | ja |
| `pay` | ja | ja |
| `collect` | ja | ja |
| `reqBalChk` | ja | ja |
| `reqBalEnq` | ja | ja |
| `mandate` | nein | ja |
| `binding` | ja | ja |
| `kyc` | nein | ja |
| `setTpin` | nein | ja |
| `changeTpin` | nein | ja |
| `logs` | nein | ja |
| `clsync` | nein | ja |
| `walletsync` | nein | ja |
| `mandateUpiLite` | nein | ja |

Kombinationsregeln aus `l25`/`l26` (`found` als Meldungstext): `pay` oder `collect` muss von `reqBalChk` begleitet sein; `credType` und `TransactionId` sind Arrays gleicher Länge mit verschiedenen Transaktions-IDs (`l27`–`l29`). Der Enforcement-Code wurde nicht verfolgt. Die neuen Werte entsprechen Features, die an anderer Stelle dokumentiert sind: `mandate` (UPI-Mandate), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, siehe `WA_PAYMENTS.md` Abschnitt 4), `walletsync` und das eRupee-Template-Feld (CBDC-Rail, Service-Typ `ERUPEE`, Abschnitt 7.2). Die Zuordnung von `credType` zu konkreten GraphQL-Ops ist nicht belegt (`unknown`).

---

## 7. Credential- und Challenge-Blöcke, wie gefunden

### 7.1 Input-Bundle an `GetCredential` (`found`, gleiche Keys in beiden Generationen)

| Bundle-Key | Inhalt |
|---|---|
| `keyCode` | NPCI-Key-Code (Fehler `l06`/`l07` bei fehlend/nicht parsebar) |
| `keyXmlPayload` | XML-Payload des NPCI-Public-Keys (`l08`/`l09`) |
| `controls` | Credential-Control-JSON (`l10`; Kombinationen geprüft, `L32`/`L40`) |
| `configuration` | UI-/Verhaltens-Konfiguration (`l11`) |
| `salt` | Payment-Feld-JSON aus Abschnitt 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | Anzeigefelder für die `payinfo.*.label`-Strings (`l14`) |
| `trust` | Trust-Token (`l17`/`l20`) |
| `languagePref` | Locale (auch Pref `org.npci.upi.language.pref`; `l15`) |

Die Rollen von `keyCode`/`keyXmlPayload`/`trust` folgen dem NPCI-Vokabular und dem Fehlertext; Payloads wurden nicht inspiziert (`inferred`).

### 7.2 Challenge-/Credential-String-Präfixe in `o000000O` (2.27.2.2, `found`-Literale)

| Literal-Präfix | Service-/Modus-Literal in der Nähe | Bedeutung (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | Standard-UPI-CL-Challenge/-Credential, Protokoll-Tag |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | UPI-Lite-Variante |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | Token-Variante (CL-1.9-Benennung) |
| (kein Präfix-Literal) | `NPCI-ERUPEE` | eRupee-Service-Typ, `CLServices`-Typen `UPI`/`ERUPEE` laut `WA_PAYMENTS.md` Abschnitt 6.4 |

`o000000O` enthält außerdem die JSON-Feldnamen `txnId` und `credential` sowie den Regex `\{([^}]*)\}`. Die Legacy-Generation trägt den schlichten Tag `2.3-v1.8|` (`X.UbX.getChallenge`, `X.VMx`, siehe `WA_PAYMENTS.md` Abschnitt 6.4). Die Cipher-/Signatur-Schritte hinter jedem Präfix wurden hier nicht erneut verfolgt (Device-Binding-Crypto: `WA_PAYMENTS.md` Abschnitt 6.2).

### 7.3 Per-Credential- und Device-Key-JSON (`GetCredential`, `found`-Literale)

String-Template des Device-Key-Blocks (aus Literalen in `GetCredential.OooO00o(String,String,String)` zusammengesetzt, Ergebnis von einem base64-Helper `X.ClE.A1B` konvertiert):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Feld | Wert | Tier |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (ein EC-P-256-Key, nicht der RSA-2048-Device-Binding-Key aus `WA_PAYMENTS.md` 6.2) | `found` Literal; was `keyValue` trägt, ist `inferred` (Public Key, base64) |
| `ki`, `timestamp` | Caller-Strings | `found` Slots, Semantik `inferred` |

Ein zweites Literal `{ "version": "1.0", "credType": "` kommt ~1000 Zeilen später in derselben Klasse vor (Credential-Zusammenbau mit den Salt-Feldern aus Abschnitt 4); es wurde nicht bis zum Ende gelesen (volle Form `unknown`).

Weitere Literale in derselben Activity (`found`): Control-Eintragsfelder `type`, `subtype`, `dLength`; `subtype`-Werte `MPIN` (mit `setMpin`) und `NMPIN` (mit `changeMpin`) stehen neben den Cred-Type-Strings (Zuordnung `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; OTP-Resend-Config-Keys `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (in `o0000O00` auf das Controls-JSON gesetzt).

---

## 8. NPCI-OTP-Auto-Read-Regeln

### 8.1 Zwei Dateien, ein Schema (`found`)

Schema pro Regel: `sender` (Array von Regex), `message` (Regex-/Substring-Trigger), `otp` (Regex). Jede Regel in beiden Dateien hat `sender: ["[a-zA-Z]+"]` und `otp: "\\d{6}"`; nur `message` unterscheidet sich. In keiner der Dateien kommen Telefonnummern, Banknamen oder Short-Codes vor.

| # | `message`-Trigger | `cl18/` (490 B, 5 Regeln) | Top-Level (636 B, 7 Regeln) | Reihenfolge im Top-Level |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | ja (Position 5) | ja | 1 |
| 2 | `is your OTP` | ja (1) | ja | 2 |
| 3 | `OTP is` | ja (2) | ja | 3 |
| 4 | `OTP for UPI` | nein | ja (neu bis 2.26.49.6) | 4 |
| 5 | `UPI PIN` | nein | ja (neu bis 2.26.49.6) | 5 |
| 6 | `one time password is` | ja (3) | ja | 6 |
| 7 | `is your one time password` | ja (4) | ja | 7 |

Die 2.26.34.4-Datei (5 Regeln) entspricht der `cl18`-Kopie (`found`, Research archive). Das Asset war von 2.26.49.6 → 2.27.2.2 unverändert. Die Regeln 1 und 4–5 sind die einzigen mit expliziter Regex-Form (`.*`-Wildcards in Regel 1); die anderen sind Literal-Substrings, die auch als Regex parsen.

### 8.2 Consumer (`found`)

| Aspekt | Legacy `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | Neu `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Asset-Pfad | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` an `o0000Ooo.OooO00o(String, Context)` übergeben, das `"npci/"` voranstellt und `AssetManager.open` aufruft |
| Gelesene Regel-Keys | `sender`, `message`, `otp`, `\d{` | nur `sender`, `message` (kein `"otp"`-Literal in der Klasse) |
| OTP-Extraktion | Regel-`otp`-Regex (`\d{6}`); eine vom Caller gelieferte Länge `i` baut stattdessen `\d{` + `i` + `}` (Builder-Abschluss aus der 2.26.34.4-Lesung abgeleitet) | hartkodiert `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b`, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Sender-/Message-Match | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | gleich, über `X.UZI.A1T(regex, input)` |
| Klassifikation | Body enthält `Aadhaar`/`AADHAAR` → Pref `otp_type_aadhaar`, sonst `otp_type_bank` | gleiche Keys; zusätzlich referenziert in `GetCredential`, `o000OO00$OooO0OO` und Legacy-`s` |

Verhaltensfolge (`found`): im neuen Consumer entscheidet die Regeldatei nur, **ob** eine SMS passt; die Ziffernanzahl-Flexibilität (4/6/8/10/12) kommt aus dem Code, das `\d{6}` der Dateien ist dort also tote Daten. Die frühere 2.26.49.6-Notiz schrieb den Alternations-Separator als `/`; das 2.27.2.2-Literal verwendet `|` (Übertragungsfehler in der älteren Notiz, keine Build-Änderung).

Die Regeln sind reine Auto-Read-Bequemlichkeit: der OTP wird von der Bank/NPCI ausgestellt, clientseitig nur extrahiert und in SharedPreferences für die PIN-/Registrierungs-UI gecacht. Nichts hier erzeugt oder validiert einen OTP (`found` für den Extraktionspfad; serverseitige Validierung bei der Bank `inferred`).

### 8.3 Manifest und Gating

| Punkt | Zustand | Tier |
|---|---|---|
| `android.permission.RECEIVE_SMS` | deklariert (Manifest Zeile 156) | `found` |
| `android.permission.READ_SMS` | fehlt | `found` |
| Ob `RECEIVE_SMS` den NPCI-Flow speist oder der OTP über einen anderen Mechanismus ankommt (z. B. eine User-Consent-API) | nicht verfolgt | `unknown` |
| Welches Bundle (Top-Level oder `cl18`) zur Laufzeit gewählt wird | nicht verfolgt | `unknown` |

`GetCredential` hält außerdem den `AQR`-äquivalenten OTP-Ergebnispfad: AIDL-`execute`-Literale `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (cl18-Binder, `inferred`-Zuordnung in `WA_PAYMENTS.md` Abschnitt 6.4).

---

## 9. Entwicklung

| Punkt | 2.26.34.4 (Research archive-Research) | 2.26.49.6 (Research archive-Recheck) | 2.27.2.2 (dieser Check) |
|---|---|---|---|
| `version.properties`-Keys | 10 | 14 (Keys 11–14 neu) | 14, unverändert |
| `credType`-Werte in `l30` | 6 | 15 | 15 (unverändert); `cl18` behält 6 |
| `cl18/`-Verzeichnis | fehlt (Assets Top-Level) | vorhanden, Legacy-Kopien | vorhanden, `cl18/version.properties` 624 B |
| OTP-Regeln | 5 | 7 | 7 |
| OTP-Consumer | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + Legacy-`u` | `o000O0O0` in `smali_classes15`; Legacy-`u`/`s` in `com.whatsapp.npci.cl18` verteilt auf `smali_classes6/10/13/14/15` |
| Properties-Loader | nicht lokalisiert | `OooOOOO` (`smali_classes11`) | `OooOOOO` in `smali_classes15`; Locale-Logik und `cl-messages_`-Präfix liegen in `OooOOOO`, das Öffnen von `cl-messages_en_us.properties` ist eine feste Konstante in der exception-typisierten `OooOo00` |
| Hardware-Attestation (`setAttestationChallenge`) in der neuen Generation | n/a | n/a | vorhanden (`WA_PAYMENTS.md` Abschnitt 6.4) |
| Business-CL-Assets | nicht geprüft | nicht geprüft | nur `version_cl_1.5.properties` |

Der Dex-Split, in dem eine Klasse liegt, ändert sich pro Build; Klassen-IDs sind nicht stabil. Beim Wechsel auf einen neuen Build über Strings neu auflösen (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`).

---

## 10. Stolperfallen und wichtige Unterscheidungen

| Symptom / Verwechslung | Ursache | Fix / Hinweis |
|---|---|---|
| Template-Reihenfolge aus `version.properties` als Wire-Salt-Reihenfolge angenommen | der Salt-Builder `o0000O00` hartkodiert eine andere Feldreihenfolge (Abschnitt 4) | Asset-Templates und Builder getrennt behandeln; Beziehung `unknown` |
| Annahme „nur 6-stellige OTPs" | der Legacy-Consumer defaultet auf `\d{6}`, der neue Consumer akzeptiert 4/6/8/10/12 Ziffern | für 2.27.2.2 den Regex des neuen Consumers verwenden |
| „5 OTP-Regeln", zitiert aus dem Research archive-Topic von 2.26.34.4 | die aktive Datei hat seit 2.26.49.6 7 Regeln; die 5-Regeln-Datei ist die `cl18`-Kopie | pro Generation zitieren |
| Annahme, die Templates mit `eRupeeWalletAddress`/`purposeCode` seien vollständig dekodiert | Keys 11/12 dekodieren nur als Tail; 13/14 sind vollständig | Abschnitt 3.3 |
| Das `ECwithSPEC256r1`-Device-Key-JSON als RSA-Binding-Key behandelt | unterschiedliche Literal-Pfade; RSA-2048 `CN=NPCI_CERT` steckt in `X.UZJ.A0l`-Callern | `WA_PAYMENTS.md` Abschnitt 6.4 |
| CL-Fehlertext mit NPCI-ausgestellten Codes gleichgesetzt | `L`-Codes sind In-Library-Strings; über die AIDL-Grenze kommt außer Booleans kein Code (`WA_PAYMENTS.md` Abschnitt 12.4) | WhatsApp-seitige Meldung aus dem Boolean |
| `cl-messages`-Locale | der Loader versucht `cl-messages_` + `Locale.getLanguage()`, Fallback `en_US`; nur `en_us` wird ausgeliefert (`found`) | andere Locales `unknown` |

---

## 11. Hinweise / Grenzen

- Nur statisch: Asset-Reads der apktool-Bäume von Consumer und Business 2.27.2.2, smali-const-string-/Kontrollfluss-Lesung. Keine Dekompilierung der CL-Klassen über das Zitierte hinaus, kein Traffic-Capture, kein Laufzeit-Lauf. Nichts hier ist `tested`.
- In diesem Durchgang gegen 2.27.2.2 neu verifiziert: Asset-Größen und Key-Anzahlen, Fragment-Offsets (Skript), Dekodierung der Keys 11–14, `l`-Bundle-Diff zwischen den Generationen, OTP-Regeldateien, Vorhandensein von Strings in Loader/Consumer, Salt-Builder `o0000O00`, Präfixe in `o000000O`, JSON-Literale in `GetCredential`, Business-Asset-Satz.
- Nicht neu verifiziert (aus dem Research archive übernommen): Roh-Asset-Kopien von 2.26.34.4 und die Klassen-IDs und -Orte pro Version von 2.26.34.4/2.26.49.6; die `CLRemoteService`-Methodenliste und die Device-Binding-Crypto (siehe `WA_PAYMENTS.md`); das Verhalten von `C0315u` in 2.26.34.4.
- Autorenstrings im Asset-Header („Created By - ...") sind Source-Literal-Kommentare und liefern keine weitere Evidenz.
- Es werden keine Keys, Tokens, Telefonnummern oder Kontodaten zitiert; die Werte von `keyCode`/`keyXmlPayload`/`trust` wurden nicht gelesen.

| Unbekannt / unverifiziert | Warum |
|---|---|
| Wie Fragmente aus `version.properties` zur Laufzeit gewählt/geordnet werden | Consumer nicht verfolgt |
| Beziehung zwischen den Asset-Templates und der hartkodierten `o0000O00`-Salt-Reihenfolge | nicht verfolgt |
| Welche CL-Generation (Top-Level vs. `cl18`) der Payment-Flow bindet | nicht verfolgt |
| Welche OTP-Regeldatei zur Laufzeit gelesen wird | nicht verfolgt |
| Ob `RECEIVE_SMS` (nicht `READ_SMS`) den OTP-Flow speist | nicht verfolgt |
| Verwendung von `L05`, `L18`–`L23`, `L26` und was `L25`/`L28`/`L29` auslöst | nur `o0000O00` durchsucht |
| Volle Form des Credential-JSON jenseits des Device-Key-Blocks | zweites `credType`-Literal nicht bis zum Ende gelesen |
| Volles base64-Template für Keys 11/12 (Kopf nicht dekodiert) | nur ein Tail-Slice dekodiert |
| Zuordnung `credType` zu GraphQL-Op | keine Zuordnung belegt |
| Business-2.26.49.6-CL-Asset-Stand | kein 2.26.49.6-Business-Baum geprüft |
| Ob der UPI-Bezug explizit ist | kein Literal „UPI" in den Properties; der Bezug beruht auf Vokabular (`inferred`) |
