<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# WhatsApp Protobuf Schema Recovery — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Wie das vollständige Protobuf-Schema des WhatsApp-Android-APK aus protobuf-lite-Klassen rekonstruiert wird (RawMessageInfo-Layout und Konstanten, Object[]-Namensarrays, Extraktions-Pipeline), die 2.27.2.2-Ergebnisse für Consumer und Business, der namensunabhängige Diff gegen 2.26.49.6, nennenswerte Deltas nach Thema, die Verwendung der Cobalt-`name_map` und die herunterladbaren rekonstruierten `.proto`-Dateien

---

## 1. Überblick

WhatsApp Android liefert jede Wire-Nachricht als protobuf-lite-Klasse `GeneratedMessageLite` aus. Jede Klasse trägt ihr eigenes Schema in einem Aufruf innerhalb von `dynamicMethod()`: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (einige Klassen bauen direkt `new RawMessageInfo(...)`). Der Info-String ist der `RawMessageInfo`-Stream (Feldnummern, Wire-Typen, Oneof-/Has-Bit-Layout); das `Object[]` enthält die Feldnamen (`"name_"`) und die Klassenreferenzen für Enum-, Repeated-Message-, Oneof- und Map-Felder. Das Research archive-Tool `Tools/proto-extractor` dekodiert beides und baut daraus eine protoc-gültige `proto2`-Datei plus ein maschinenlesbares `schema.json`. Das ist die Quelle jeder Proto-Feldtabelle in den Reports dieses Repos.

| Artefakt | Was es ist | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Extractor-Ausgabe; Nachrichten- und Enum-Typnamen sind obfuskierte Klassen-IDs | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | Dasselbe Schema, bei dem ein Teil der Typen durch Abgleich mit Cobalts WhatsApp-Web-Proto auf echte Namen umbenannt wurde | `inferred` (Umbenennungen) |
| `diff-from-<old>.md` | Namensunabhängiger struktureller Diff zwischen zwei Builds | `found` (Struktur), `inferred` (Deutungen) |
| Downloads (Abschnitt 10) | Die eigene Rekonstruktion dieses Projekts für 2.27.2.2, Consumer und Business, mit Disclaimer-Header | `found` / `inferred` wie oben |

Was exakt rekonstruiert wird (`found`): Feldnummer, Feldname, Wire-Typ, Label (optional / repeated / Oneof-Mitglied / map), Oneof-Gruppierung, Map-Key- und Value-Arten, Klassenverweise bei Message-Feldern. Was **nicht** rekonstruiert wird: echte Typnamen (der Build ist obfuskiert), die meisten Enum-Werte (Abschnitt 5.3), die Namen der Oneof-Mitglieder und von 83 Consumer-Feldern (Abschnitt 3.4).

2.27.2.2 im Überblick (Consumer `com.whatsapp`, Business `com.whatsapp.w4b`, beide versionCode 270200200, `found`):

| | Consumer | Business | 2.26.49.6 Consumer |
|---|---|---|---|
| Message-Klassen | **1102** | **971** | 1087 |
| Enum-Deklarationen | **256** | **256** | 248 |
| `fieldN`-Platzhalter | 83 | 84 | 82 |
| Diff gegen den Vorgänger-Build, wie ausgegeben (identisch / geändert / ohne Partner) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Gleicher Diff, map-normalisiert (Abschnitt 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

Verwandte Reports: Pipeline-Kontext und die übrigen Extraktionsschritte in [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) Abschnitt 6; die in Abschnitt 7 genannten Themen-Reports dazu, was jedes neue Feld tut.

---

## 2. Wo das Schema im APK liegt

### 2.1 Die zwei Träger

| Träger | Inhalt | Form in Smali / Java |
|---|---|---|
| Info-String | Binäres Layout: Feldnummern, Typbits, Has-Bit-/Oneof-Indizes | Ein Java-`String` aus UTF-16-Zeichen, übergeben an `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | Feldnamen mit angehängtem Unterstrich (`"mimetype_"`), Oneof-Namen und Has-Bit-Halter, Klassenverweise (Enum-Verifier, Message-Klasse, Map-Entry-Halter) | Ein Array-Literal oder von Hilfsmethoden aufgebaut (`X.A1b(2)` liefert das Array; `X.A0v(objArr, "name_")` füllt Slots; `X.A1F("type_", verifier, objArr)` nimmt das Array als nicht-ersten Parameter) |

Singuläre Message-Felder tragen **keinen** Verweis im Array; ihre Klasse ergibt sich aus der Java-Felddeklaration. Enum-Felder tragen einen `EnumVerifier`-Verweis, dessen `forNumber`-Ziel die Enum-Klasse ist. Map-Felder tragen einen `MapEntryLite(...)`-Halter, der die Key- und Value-Arten liefert (Message-Values behalten ihre Klasse).

### 2.2 Klassen ohne dekompilierten Body

Alte Research-Verzeichnisse stammen aus einem Full-jadx-Lauf. Ein Full-jadx-Lauf über `base.apk` (1.5.6 und 1.5.7 gleichermaßen) schreibt nur etwa 740 von etwa 1075 Protobuf-Klassen (`found` in der Research archive-`NOTE.md` für 2.26.49.6; der Skript-Kommentar sagt „about 390 of about 1130", die beiden Zahlen sind nicht abgeglichen). Die Ursache ist `unknown`. Die Referenzmethode seit 2.26.49.6 füttert jadx nur mit dem Smali der Protobuf-Klassen (Abschnitt 4).

---

## 3. Dekodierung des RawMessageInfo-Streams

All das ist aus `Tools/proto-extractor/wa_proto_extractor.py` gelesen (`found`) und Feld für Feld gegen `ClientPayload` im Research archive validiert.

### 3.1 Reader

Der Info-String wird als Strom von Integern gelesen. Ein Zeichen unter `0xD800` ist der Wert; ein Zeichen ab `0xD800` leitet eine Fortsetzung ein: die unteren 13 Bit (`& 0x1FFF`) jedes Zeichens werden jeweils um 13 Bit eingeschoben, bis ein Zeichen unter `0xD800` die Zahl beendet.

### 3.2 Header und Layout pro Feld

| Teil | Gelesene Ints | Bedeutung |
|---|---|---|
| Header | `flags`, `fieldCount` | `fieldCount == 0` beendet den Stream (leere Nachricht, 3 in 2.27.2.2: `PUe`, `D1V`, `D1U`) |
| Header, falls `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Layout-Zähler; `numEntries` ist die Anzahl der folgenden Feldeinträge |
| Pro Feld | `number`, `typeBits` | Feldnummer und Typwort |
| Pro Feld, bedingt | dritter Int | Has-Bit-Index (singuläres proto2-Feld) oder Oneof-Index (Oneof-Mitglied); entfällt bei repeated-, packed- und map-Feldern |

Beispiel-Header aus dem 2.27.2.2-`schema.json`: `Any` hat `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (Felder 1 `string`, 2 `bytes`); `EngineState` hat `entries 2, repc 1` (Feld 1 repeated `Any`, Feld 2 singuläre Message).

### 3.3 Konstanten (Typwort)

| Konstante | Wert | Verwendung | Tier |
|---|---|---|---|
| Ordinal-Maske | `typeBits & 0x3F` | protobuf-lite-`FieldType`-Ordinal | `found` |
| Presence-Flag | `typeBits & 0x1000` | Ein dritter Int (Has-Bit-Index) folgt | `found` |
| Oneof-Mitglied | `typeBits & 0xFF` in **51..101** | Ordinal = Wert − **51**; der dritte Int ist der Oneof-Index; Mitglieder teilen sich den Namens-Slot ihres Oneofs | `found` |
| Regulärer Bereich | Ordinale 0..50 (laut Code-Kommentar auch mit `0x80` geflaggte 0..50) | Landet nie in 51..101, wodurch der Oneof-Test eindeutig bleibt | `found` (Kommentar); Bedeutung des `0x80`-Bits nicht dokumentiert, Abschnitt 11 |

Vom Extractor verwendete Ordinal-Tabelle:

| Ordinal | Art | Label |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | dieselben Skalararten in gleicher Reihenfolge, unpacked | repeated |
| 35..48 | gepackte Skalararten (`double` .. `sint64`) | repeated |
| 49 | `group`-Liste | repeated |
| 50 | map | map |

### 3.4 Zuordnung zum Object[] und Namensregeln

| Regel | Detail | Tier |
|---|---|---|
| Führende Slots | `oneofCount * 2 + hasBitsCount` Slots am Array-Anfang werden übersprungen (Oneof-Name-/Case-Halter, Has-Bit-Feldnamen) | `found` |
| Reguläres Feld | Verbraucht einen `name_`-Slot; Enum-, Repeated-Message-, Oneof-Message-/Enum- und Map-Felder verbrauchen zusätzlich einen Klassenverweis-Slot | `found` |
| Name eines Oneof-Mitglieds | Nicht rekonstruierbar: benannt `<oneofName>__<number>` (z. B. `request__19`, `result__2`); das sind Platzhalter, keine WhatsApp-Namen | `found` |
| Fehlender Namens-Slot | Benannt `field<number>`, die Klasse bekommt eine `warn`: 82 Consumer-Nachrichten warnen bei Feld #1, eine bei Feld #2 (83 gesamt); Ursache: eine Hilfsform, die das Inlining des Array-Builders nicht auflöste | `found` (Anzahl), Ursache `inferred` |
| Ungültige Java-Klassennamen | jadx behält Namen wie `1Tb` aus rohem Smali; der Extractor stellt ein `C` voran, damit protoc sie akzeptiert (daher IDs wie `C0258DAx`) | `found` |
| Offene Enums | Proto3-artige offene Enums speichern keinen Verifier, die Klasse ist also nicht rekonstruierbar: Feld typisiert als `int32 /* open enum, class not recoverable */` (132 Consumer-Felder, 47 Business) | `found` |
| Enum-Wertnamen | Wertnamen, die zwischen Enums kollidieren, erhalten ein Präfix (Proto-Enum-Werte haben globalen Scope); Enums ohne rekonstruierten Wert bekommen ein synthetisiertes `<id>_UNSET = 0` | `found` |

### 3.5 Parse-Akzeptanz

`decode_info` probiert nacheinander zwei Presence-Strategien: (a) ein dritter Int nur für singuläre Ordinale unter 18 mit `0x1000`, (b) ein dritter Int immer, wenn `0x1000` gesetzt ist. Ein Parse wird nur akzeptiert, wenn der Reader das Stringende erreicht, genau `numEntries` Felder gelesen wurden, die Feldnummern aufsteigend sind und in `[minFieldNum, maxFieldNum]` liegen. Ergebnis für 2.27.2.2: **0 Parse-Fehler** in beiden Builds (`found`, `parse_ok` in `schema.json`).

---

## 4. Extraktions-Pipeline

| Schritt | Befehl / Tool | Detail |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | Smali-Dateien auswählen, die `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` oder `forNumber` erwähnen, abzüglich `com/google`, `org`, `androidx`, `kotlin` |
| 2 | dasselbe Skript | Die Hilfsklassen hinzufügen, die die `Object[]`-Arrays füllen (`invoke-static`-Ziele, die `Object[]` zurückgeben oder `[Ljava/lang/Object;` nehmen) |
| 3 | `jadx -j 2` (`-Xmx4g`) nur über diese Dateien | Ausgabe in `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | Schreibt `whatsapp.proto` und `schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | Schreibt `name_map.json` und `whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | Validitätsprüfung (`protoc OK` für beide 2.27.2.2-Ausgaben, erneut an den Downloads in Abschnitt 10 gelaufen) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Struktureller Diff, Abschnitt 6 |

In 2.26.49.6 gefundene Fallstricke, als Regeln beibehalten (Research archive-`NOTE.md`, `found`):

| Symptom | Ursache | Fix |
|---|---|---|
| Feldnamen gegenüber Nummern verschoben (AudioMessage-Feld 2 heißt `seconds`) | Hilfsklassen fehlten im jadx-Input | Hilfs-Smali einbeziehen (Schritt 2) |
| Enum-Felder verlieren ihre Klasse (15 Enums statt 248) | Lokaler Verifier-Alias (`Internal.EnumVerifier v = X.A00;`) nicht inlined | Alias im Extractor inlinen |
| `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` und andere fehlen | Diese Klassen rufen direkt `new RawMessageInfo(...)` auf | `RawMessageInfo` muss in der Auswahl sein |
| `protoc` lehnt eine ID ab | Klassenname beginnt mit einer Ziffer | `C`-Präfix (Abschnitt 3.4) |
| Zählungen und namensbasierte Diffs für 2.26.47.6 / 2.26.48.10 und älter sind keine Evidenz | Full-jadx-Läufe sind unvollständig und ihre Namen können verschoben sein | Namensunabhängigen Diff verwenden; mit der Smali-Route neu extrahieren |

Gegenprüfung an den 2.27.2.2-Bäumen (dieser Report, `found`): Smali-Dateien außerhalb von Bibliothekspaketen, die `newMessageInfo` oder `RawMessageInfo` erwähnen, sind **1102** (Consumer) und **971** (Business) und entsprechen den extrahierten Nachrichtenzahlen. Direkte `new-instance ... RawMessageInfo`-Stellen: 4 (Consumer) und 8 (Business), gegenüber 12 für 2.26.49.6 genannten Direkt-Konstruktor-Klassen; nicht abgeglichen (Abschnitt 11).

---

## 5. 2.27.2.2-Ergebnisse

### 5.1 Zählungen

Gezählt aus den `schema.json`- und `.proto`-Dateien in `Tools/proto-extractor/research/` (`found`):

| Metrik | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| Message-Klassen | 1102 | 971 | 1087 |
| Klassen mit mindestens einem Feld | 1099 | 969 | 1084 |
| Felder | 5255 | 4728 | 5156 |
| optional / repeated / Oneof-Mitglied / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Nachrichten mit einem Oneof | 45 | nicht gezählt | nicht gezählt |
| Größte Klasse | `C0260DAz`, 119 Felder (der `Message`-Top-Level-Container, siehe 5.4) | `C0175CTq`, 119 Felder | nicht gezählt |
| Enum-Deklarationen | 256 | 256 | 248 |
| Enum-typisierte Felder (mit Klasse / offen) | 432 (300 / 132) | 346 (299 / 47) | nicht gezählt |
| Parse-Fehler | 0 | 0 | 0 |
| `.proto`-Größe (deobfuskierte Datei) | 9.899 Zeilen | 8.968 Zeilen | nicht gezählt |

Frühere Build-Größen zum Vergleich (Research archive-README, `found`): 2.26.36.1 1035 Nachrichten / 4778 Felder, 2.26.38.10 1052 / 4864; beide aus Full-jadx-Läufen und nach dem Befund in Abschnitt 2.2 unvollständig.

### 5.2 Consumer gegenüber Business

| Befund | Wert | Tier |
|---|---|---|
| Message-Klassen nur im Consumer (Zählungsdifferenz) | 131 | `found` |
| Consumer-Klassen, deren strukturelle Signatur (Feldnummer, Art, Label) in keiner Business-Klasse vorkommt | 61 | `found` (eigener Re-Run) |
| Business-Klassen ohne Consumer-Entsprechung | 3 | `found` (eigener Re-Run) |
| Inhalt der 61 | Fast alles ein Cluster: Host-Protokoll für Wearables / Smart Glasses (Call-Engine-Zustand, Kamera- und Codec-Avatar-Steuerung, Thread-/Nachrichten-/Kontakt-/Dateitransfer-Records, Geräte- und Akkuzustand); Beispiele `Call`, `CallIntent`, `CameraHardware`, `D91` (Anrufe, Checklisten, Hold-Zustände), `DAD` (Brillen-Scharnier, Halterung, Thermik), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (Feldnamen); Rolle `inferred` |
| Die 3 nur im Business | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); Onboarding-Provider- und Task-Listen-Formen | `found` (Felder); Rolle `inferred` |

Der nur im Consumer vorhandene Wearable-Cluster passt zur Hera-Call-Engine-Notiz in [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) und zum Tethered-/Peripheral-Pairing in [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 Enum-Werte werden meist nicht rekonstruiert

| Fakt (2.27.2.2) | Consumer | Business | Tier |
|---|---|---|---|
| Enum-Deklarationen im generierten `.proto` | 256 | 256 | `found` |
| Deklarationen, die nur ein synthetisierter `<id>_UNSET = 0`-Stub sind | 240 | 241 | `found` |
| Deklarationen mit echten Werten | 16 (389 Werte in der Datei) | 15 | `found` |
| Dasselbe in 2.26.49.6 | 15 mit Werten, 233 Stubs von 248 | | `found` |

Die „256 enums resolved"-Angaben in der Research archive-`NOTE.md` zählen daher Enum-**Deklarationen und -Verknüpfungen**, nicht Enums mit Werten. Praxisbeispiel: Feld 4 von `C0170D7k` (`CompanionEphemeralIdentity`, Pairing) ist als `enum Q32` typisiert, und das Proto zeigt `Q32_UNSET = 0`; das Smali von `X/Q32` trägt den Konstantennamen `XWING`, und [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) hält `XWING = 1` fest. Um Werte für ein Stub-Enum zu bekommen, die Enum-Klasse im apktool-Smali lesen (Konstanten-Strings plus Ordinal-/Wert-Argumente des Konstruktors). Die Ursache der Stubs passt zur Decompiler-Kopplungsnotiz im Research archive-README (jadx 1.5.6 rendert Protobuf-Enums als `new Enum("NAME", ord, number)`-Initialisierer, die der `NAME(value)`-/`forNumber`-Parser des Extractors nicht liest), ich habe diesen Mechanismus hier aber nicht erneut verifiziert: `inferred`.

Die 16 Enums mit Werten in der Consumer-Datei enthalten `ConnectType` (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` und so weiter).

### 5.4 Welche Klassen echte Namen tragen

`deobfuscate.py` benennt nur Klassen um, die es Cobalts WhatsApp-Web-Proto zuordnen kann, und keiner der großen Android-seitigen Container gehört dazu:

| Klasse (2.27.2.2) | Rolle | In `name_map`? |
|---|---|---|
| `C0260DAz` (119 Felder) | Top-Level-`Message` | nein |
| `PXV` (96 Felder) | `SyncActionValue` (App-State, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | nein |
| `C0241DAd` (66 Felder) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | nein |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | nein |
| `C0257DAw` (45 Felder) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | nein |
| `C1lg`, `C28Z` | Noise-`ClientHello`, Zertifikatskettendetails ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | nein |

Die Rollen in der mittleren Spalte stammen aus den Themen-Reports (Identifikation über Feldmenge und Aufrufstellen, `inferred`, wo diese Reports es so sagen), nicht aus `name_map.json`.

---

## 6. Diff zwischen Builds

### 6.1 Methode

`diff_versions.py` identifiziert eine Klasse über ihre Menge von `(Feldnummer, normalisierter Typ, Label)`. Der Typ wird mit `re.sub(r'^(msg|enum):.*', r'\1', type)` normalisiert, sodass Message- und Enum-Verweise ihre (rotierende) Klassen-ID verlieren. Zuordnungsreihenfolge pro neuer Klasse: identische Menge; sonst die alte Klasse mit der höchsten Jaccard-Ähnlichkeit, wenn mindestens 0,6 („changed"); sonst ohne Partner. Namen beweisen nichts, weil Klassen-IDs pro Build rotieren. Evidenz ist `found` (statisch), nie `tested`.

### 6.2 Map-Holder-Artefakt

Die Normalisierung deckt Map-Felder **nicht** ab: Der Typ eines Map-Felds ist `map:<holder class id>`, und die Holder-ID rotiert wie jede andere ID (Beispiel: `configOverrides` ist `map:Ptf` auf `POb` in 2.26.49.6 und `map:QGR` auf `PY5` in 2.27.2.2, bei identischen Feldnummern, Namen und Arten). Jede Klasse mit einem Map-Feld fällt dadurch aus „identical" heraus. Ich habe denselben Algorithmus erneut laufen lassen, mit `map` in den normalisierten Arten (eigener Check an den Research archive-`schema.json`-Dateien, `found`):

| | Consumer wie ausgegeben | Consumer map-normalisiert | Business wie ausgegeben | Business map-normalisiert |
|---|---|---|---|---|
| Identisch | 1046 | **1067** | 924 | **945** |
| Geändert (Ähnlichkeit >= 0,6) | 37 | **25** | 30 | **19** |
| Ohne Partner (neu oder stark geändert) | 16 | **7** | 15 | **5** |
| Alte Klassen ohne Partner | 12 | 2 | 11 | 1 |

12 der 37 geänderten und 9 der 16 partnerlosen Zeilen sind Map-Holder-Artefakte (alle `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` und Ähnliche). Die Research archive-`NOTE.md` formuliert das als Änderung der Key-/Value-Art der Map in der Normalisierung des Extractors; die in `diff_versions.py` sichtbare Ursache ist die Holder-Klassen-ID. [WA_META_AI.md](./WA_META_AI.md) stellt bereits fest, dass die `configOverrides`-Ergänzungen ein Extractor-Artefakt sind.

Von den verbleibenden 25 geänderten Zeilen fügen 23 Felder hinzu (Abschnitt 7). Zwei (`D6Y`, `D7G`) fügen nichts hinzu: Es sind 3-Felder-Klassen, deren Signatur eine Teilmenge einer unabhängigen alten 4-Felder-Klasse ist (Ähnlichkeit 0,75), die Zeile „changed" ist also ein Zufall, kein entferntes Feld.

### 6.3 Was der Diff nicht sehen kann

| Blinder Fleck | Wirkung |
|---|---|
| Feld-Umbenennungen bei unveränderter Nummer und Art | Als identisch gemeldet |
| Typwechsel innerhalb einer Art (`int32` zu `int64`, eine Enum-Klasse zu einer anderen) | Als identisch gemeldet |
| Änderungen an Enum-Werten | Von diesem Tool nicht gediffed; nur 16 Enums haben überhaupt Werte (5.3) |
| Message-Klasse gegen eine andere Klasse gleicher Form getauscht | Als identisch gemeldet |
| Entfernte Felder in einer zugeordneten Klasse | Nur in der Spalte „removed" aufgeführt, wenn die Klasse noch mit 0,6 oder mehr zugeordnet wird |

---

## 7. Nennenswerte Deltas nach Thema (2.26.49.6 zu 2.27.2.2)

Consumer-IDs zuerst, Business-Zwilling in Klammern, wo der Diff einen liefert. IDs sind 2.27.2.2-IDs und rotieren. Feldnummern, Namen und Arten sind `found`; der Zweck ist `inferred`, sofern der verlinkte Report nichts anderes sagt. Die unten genannten obfuskierten Message-IDs tragen keinen echten Namen in `name_map`, sofern nicht angegeben.

| Thema | Klassen-ID (Business) | Delta | Report |
|---|---|---|---|
| App-State-Sync | `PXV` (`C0375F1n`), `SyncActionValue` | Neue Felder **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| TEE-Cluster-Tier | `PWE` (`a28`) | Feld **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Label-Zeitplan | `D9D` (`F1J`), als neu ohne Partner | 6 Felder: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Channels-Migration | `C0171D7l` (`C0354F0s`) | Feld **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Pairing, Post-Quantum | `C0170D7k` (`C0351F0p`) Companion-Identität | Feld **4** `offeredSuite` (Enum `Q32`, Wert `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, Post-Quantum | `PWQ` (`C0352F0q`) Primary-Identität | Feld **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, Post-Quantum | `D6Y` erste Nachricht; `C0400PVd` (`Ui9`) ohne Partner | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: Felder **16** `primaryEphemeralIdentity` und **17** `shortcakeMessage2` (bytes), von keiner anderen Schema-Klasse referenziert | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Noise-Handshake | `C1lg` (`C1l6`) `ClientHello` | Feld **12** `serverAuthProfile` (Enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Noise-Zertifikatskette | `C28Z` (`C27j`) | Felder **6** `altKey` (bytes), **8** `certificateProfile` (Enum, 7 Werte mit den Namen `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65`, Werte rekonstruiert) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / Bot | `C0257DAw` (`C0172CTn`) `BotMetadata` | Felder **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (Enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / Bot | `D83` (`CRV`), erreicht über `C0259DAy` Feld 20 `requestWelcomeMessageMetadata` | Feld **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / Private-Processing-Request | `C0477PYc` (`C0461Ujp`) TEE-Chat-Request | Feld **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / Private-Processing-Response | `C0479PYe` (`C0463Ujr`) gemeinsame Response-Metadaten | Felder **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (Enums) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / Private Processing | `C0488PYn` (`C0471Ujz`) | Feld **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / Private Processing | `PYU` (`C0453Ujh`), Request-Mitglied 19 des Envelopes `C0489PYo` | Wuchs von 3 Feldern (`userJid`, `labyrinthReadBundle`, `userRootKey`, alt `SaG`) auf 6: neu **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | anderswo nicht behandelt; nur Feldnamen |
| TEE / Private Processing | `C0557Xvz` (`a31`), von `PY4` als `indexStatus` referenziert | Index-Status mit 20 Feldern: `status`-Enum, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (die Business-Kopie nennt Feld 1 `field1`) | anderswo nicht behandelt; nur Feldnamen |
| Nachrichten / Verlauf | `C0241DAd` (`C0374F1m`) `Conversation` | Feld **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Nachrichten | `PXT` (`C0440Uiu`) Nachrichten-Record mit 36 Feldern | Felder **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | anderswo nicht behandelt |
| Geplanter Status | `V7E` (`KOL`), als neu ohne Partner | 7 Felder (`content` ist der `Message`-Container, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); lokaler On-Disk-Payload geplanter Status-Posts, kein Stanza-Payload | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Tethered-Peripheral-Antworten | `PXH` (`C0480a2i`) | Feld **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Wearable-Host (nur Consumer) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** und `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (Enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Wearable-/Peripheral-Host | `PWM` ohne Partner; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` ohne Partner | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` Feld **3** `sortOrder` (Enum); `C0448PWz` Feld **7** `isGroup`; `C0415PVs`: `threadId`, Oneof-Ergebnis (`PXL` oder Enum) | anderswo nicht behandelt |
| Coexistence / Agent-Edit | `C28Y` (`C27i`) | Feld **6** `sentByAgentPairingId` (string) | anderswo nicht behandelt |
| Enum-Ergänzungen (Wertemengen) | `AssociationType` mit 25 Werten (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | anderswo nicht behandelt |
| Enum-Ergänzungen (Wertemengen) | Plattform-Enum mit 45 Werten (`C1bP`, geformt wie das Companion-`PlatformType`) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Enum-Ergänzungen (Wertemengen) | `C1lo` mit 7 Werten (Zertifikatsprofil) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; keine 2.26.49.6-Entsprechung mit Werten | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

Die Enum-Zeilen stammen aus meinem eigenen Vergleich der Wertnamen-Mengen der 16 wertetragenden Enums (Jaccard 0,96, 0,93 und 0,00 gegen das beste alte Enum); alle anderen Enum-Änderungen sind unsichtbar (5.3). Business zeigt dieselben Nicht-Map-Deltas in den Klassen, für die eine Business-ID angegeben ist; Zeilen ohne eine (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) haben keinen geänderten Business-Zwilling, passend zum reinen Consumer-Wearable-Block aus Abschnitt 5.2 (`D6Y` und `D7G` haben Business-Zwillinge, die der Diff ohne Namenspaarung auflistet, hier nicht zugeordnet).

---

## 8. Verwendung von name_map.json

### 8.1 Struktur

`name_map.json` hat drei Schlüssel: `message_map` (`{obfuscatedId: realName}`), `enum_map` (dasselbe für Enums) und `detail` (`{obfuscatedId: {real, qualified, method}}`). Der Schlüssel ist jeweils die ID, die der Extractor zeigt, einschließlich IDs, die jadx lesbar gelassen hat (`EngineState`, `Device`, `Call`).

| Statistik (2.27.2.2) | Consumer | Business |
|---|---|---|
| Message-Einträge / eindeutige echte Namen | 459 / 399 | 449 / 398 |
| Enum-Einträge / eindeutige echte Namen | 150 / 139 | 150 / 139 |
| Match-Methode (Nachrichten) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Echte Namen, die mehr als einer Klasse zugewiesen sind (Namen / Klassen) | 38 / 98 | 35 / 86 |
| Felder in gemappten Message-Klassen | 1583 von 5255 (30 %) | 1559 von 4728 (33 %) |

Bedeutung der Methode (Research archive-README): `field-names` ist ein exakter Feldnamen-Signatur-Treffer gegen Cobalts Proto mit echten Namen; `combined` ergänzt den strukturellen Fingerabdruck; `structural` ist nur `(number, type category, label)` (Nachrichten) oder ein Wertnamen-Jaccard von mindestens 0,6 (Enums).

### 8.2 Rezepte

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Eine ID in einem neuen Build über die Form statt über den Namen auflösen: die Feldmenge `(number, name, type kind)` der alten Klasse aus dem alten `schema.json` nehmen und im neuen `schema.json` nach der Klasse mit derselben Menge suchen; `diff_versions.py` macht genau das im großen Maßstab. Klassennamen übertragen sich nie.

### 8.3 Fallstricke

| Fallstrick | Evidenz | Regel |
|---|---|---|
| Ein echter Name auf mehreren Klassen | `URLMetadata` auf 7 Consumer-Klassen (alle 1 Feld, meist `structural`); `ADVSignedDeviceIdentity` auf 4 (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` auf `C0411PVo`, `V7C`, `C0469PXu` (Feldmengen `musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields`, klar verschiedene Rollen) | Höchstens eine Klasse pro echtem Namen ist richtig. Namen auf winzigen Klassen als `unknown` behandeln, nicht als Treffer, es sei denn `method` ist `field-names` und die Klasse hat mehrere markante Namen |
| Falscher struktureller Treffer | `EngineState` wird auf `UnCountedAssociatedMessageListWithMessageBytes` gemappt, obwohl jadx den lesbaren Namen `EngineState` behalten hat | Den lesbaren Klassennamen bevorzugen, wenn der Extractor einen behalten hat |
| Cobalt-Jahrgang | Die Referenz ist ein von Cobalt (MIT) übernommenes WhatsApp-Web-Proto; Android trägt etwa 40 % mehr interne Nachrichten als Web (README, 2.26.36.1), und die größten Android-Container sind nicht gemappt (5.4) | Ein fehlender Name bedeutet „nicht in der Referenz", nicht „existiert nicht" |
| Namen sind keine Versionen | Echte Namen sind über Builds stabil, IDs nicht | IDs mit ihrem Versions-Tag zitieren, nie eine alte ID als aktuell |

---

## 9. Reproduzieren und erneut prüfen

| Aufgabe | Wie |
|---|---|
| Einen Build neu extrahieren | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (braucht `jadx` und `protoc`); 2.27.2.2-Inputs: `WA-APK-BETA/2.27.2.2/apktool-base` und `2.27.2.2-business/apktool-base` |
| Zwei Builds diffen | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; für den Map-Holder-Fix `map` in den normalisierenden Regex aufnehmen (6.2) |
| Klassenzahl prüfen | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` abzüglich Bibliothekspfade (5.4 dieses Reports: 1102 und 971) |
| Werte eines Enums lesen | Das vom `enum:<id>` des Felds benannte Enum-Smali öffnen und die Konstanten-Strings und Ordinale lesen (5.3) |
| Validieren | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

Die Research archive-Research-Verzeichnisse für 2.27.2.2 sind `Tools/proto-extractor/research/2.27.2.2/` (Consumer) und `.../2.27.2.2-business/` (Business). `NOTE.md` und `diff-from-2.26.49.6.md` liegen im Consumer-Verzeichnis, `diff-from-2.26.49.5-business.md` im Business-Verzeichnis. Verzeichnisse bis 2.26.48.10 stammen aus Full-jadx-Läufen und sind unvollständig (2.2).

---

## 10. Downloads

Beide Dateien sind die eigene Rekonstruktion dieses Projekts, **keine Meta-Dateien und kein offizielles Schema**. Jede beginnt mit einem Header-Kommentar, der das sagt. Es sind die `whatsapp-deobfuscated.proto` des Forschungsarchivs für 2.27.2.2 mit vorangestelltem Header; `protoc` akzeptiert beide.

| Datei | Build | Nachrichten / Enums | Zeilen |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | Consumer `com.whatsapp` | 1102 / 256 | 9.910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8.979 |

Was beim Lesen zu erwarten ist:

| Punkt | Leseregel |
|---|---|
| Typ-IDs wie `C0260DAz` | Obfuskierte 2.27.2.2-Klassen-IDs, nur für diesen Build gültig |
| Umbenannte Typen | `inferred` (Abschnitt 8); Duplikate prüfen |
| `fieldN`- und `<group>__<number>`-Namen | Platzhalter, keine WhatsApp-Namen (3.4) |
| `<id>_UNSET = 0`-Enums | Wertlose Stubs (5.3) |
| `int32 /* open enum */` | Offenes Enum, Klasse unbekannt (3.4) |
| `syntax = "proto2"` | Presence und Labels, wie aus dem Build gelesen |

---

## 11. Hinweise / Grenzen

Die gesamte Analyse ist statisch (apktool-Smali, jadx auf ausgewähltem Smali, die Extractor-Ausgabe des Forschungsarchivs). Nichts ist gegen einen Live-Server getestet, kein Traffic wurde abgefangen, und kein Feld in diesem Report ist `tested`; ob der Client ein bestimmtes neues Feld liest oder schreibt, liegt außerhalb dieser Seite und steht, wo bekannt, in den verlinkten Themen-Reports.

Hier nicht erneut verifiziert: die Extraktion selbst (ich habe `extract_from_smali.sh` nicht neu ausgeführt); ich habe Klassen, Felder, Labels, Enums und Name-Map-Statistiken aus den Research archive-Ausgabedateien neu gezählt, die Smali-Klassenzahlen neu gegrept (5.4), den Diff-Algorithmus mit Map-Normalisierung neu ausgeführt (6.2) und die Enum-Wertemengen- sowie Consumer-gegen-Business-Vergleiche neu berechnet.

| # | Unbekannter oder nicht verifizierter Punkt | Tier |
|---|---|---|
| 1 | Warum ein Full-jadx-Lauf etwa 390 von etwa 1075 Protobuf-Klassen auslässt (und warum der Skript-Kommentar etwa 1130 nennt) | `unknown` |
| 2 | Mechanismus hinter den 240 wertlosen Enum-Stubs; die jadx-Enum-Rendering-Erklärung stammt aus dem Research archive-README und wurde nicht erneut verifiziert | `inferred` |
| 3 | Konkrete Enum-Klassen der 132 Consumer- / 47 Business-Felder mit offenen Enums | `unknown` |
| 4 | Echte Namen der 83 / 84 `fieldN`-Slots und aller Oneof-Mitglieder (`<group>__<number>`) | `unknown` |
| 5 | Welche Klasse einen echten Namen besitzt, den `name_map` mehreren Klassen gibt (38 Namen im Consumer) | `unknown` |
| 6 | Echte Namen der nicht gemappten großen Container (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`): aus den Themen-Reports übernommen, nicht aus `name_map` | `inferred` |
| 7 | Jahrgang des übernommenen Cobalt-Referenz-Protos | `unknown` |
| 8 | Die 2 alten Consumer- und 1 alte Business-Klasse, die der map-normalisierte Diff ohne Partner lässt, wurden nicht untersucht | `unknown` |
| 9 | Direkte `RawMessageInfo`-Konstruktoren: 4 und 8 Stellen gefunden, 12 Klassen für 2.26.49.6 genannt; nicht abgeglichen | `unknown` |
| 10 | Bedeutung des `0x80`-Bits und der übrigen vom Extractor ignorierten Typwort-Flags (nur `0x3F`, `0x1000` und der Oneof-Bereich 51..101 werden dekodiert) | `unknown` |
| 11 | Zweck der partnerlosen oder neuen Klassen `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, der `PXT`-Album-Felder, der `C28Y`-Agent-Pairing-ID (Feldnamen `found`, Rollen inferred oder offen) | `inferred` / `unknown` |
| 12 | Ob `D6Y` neu oder umstrukturiert ist: keine 2.26.49.6-Klasse mit dieser Form existiert, die alte Form ist nicht bekannt | `unknown` |
| 13 | Feld-Umbenennungen, Typwechsel gleicher Art und Enum-Wert-Änderungen zwischen Builds (für den Diff unsichtbar, 6.3) | `unknown` |
| 14 | Research-Verzeichnisse 2.26.38.10 bis 2.26.48.10: würden sie sich bei Neu-Extraktion über die Smali-Route ändern; keine alten APKs oder Dekompilate lokal | `unknown` |
| 15 | Business-spezifische Deltas jenseits der drei reinen Business-Klassen (5.2): der Business-Diff zeigt dieselben Nicht-Map-Änderungen wie der Consumer, andere Unterschiede wurden nicht untersucht | `unknown` |

Versionsregeln: Zählungen und Deltas sind 2.27.2.2 gegen 2.26.49.6 (Consumer) und 2.26.49.5 (Business); obfuskierte IDs in Abschnitt 7 sind 2.27.2.2-IDs, und die „alten" IDs in den Research archive-Diff-Dateien sind 2.26.49.6- / 2.26.49.5-IDs. `Q32` und `XWING` sind das Pairing-Enum, das in [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) bei 2.27.2.2 gegengeprüft wurde.
