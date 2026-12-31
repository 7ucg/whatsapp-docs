<!-- src-sha1: ad99ee8b8b8867ef5b5eff9fa1432369bea49056 -->
# WhatsApp AB Props — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** AB Props / Feature-Flags auf Android: numerische Flag-IDs und typisierte Default-Tabellen, typisierte Reader und Read-Optionen, MobileConfig-Schicht (Stable IDs, Unit-Typen, `params_map_v4_u*`, `MetaConfigFetchMutation`), Props-Sync-IQ (`xmlns="abt"`: hash, refresh, refresh_id, delta, Expo-Keys, Sampling-Gewichte), Props auf Gruppenebene, Props vor der Registrierung, On-Device-(Offline-)Experimente, Speicherung auf dem Gerät, Exposure-Logging, Override- und Debug-Pfade, Bezug zu den Flag-IDs aus anderen Reports, Flag-Katalog nach Bereichen, Vergleich mit Baileys

---

## 1. Was es ist (technisch)

AB Props sind die serverseitig gesteuerten Feature-Flags des Clients. Jedes Flag wird nur über einen numerischen **config code** identifiziert (z. B. `20548`); im APK existiert kein Flag-Name. Der Client liefert pro Code eine typisierte Default-Tabelle mit, fragt den Server per IQ nach Overrides, speichert die Antwort in SharedPreferences und liest sie über eine abstrakte Reader-Klasse. Daneben läuft eine zweite, von Meta abgeleitete Schicht (MobileConfig), die zur Source of Truth werden kann. Alle Aussagen stammen aus statischer Analyse des dekompilierten APK; nichts wurde auf der Leitung mitgeschnitten. Tiers: **found** = im Code oder in Daten gelesen, **inferred** = abgeleitet, **unknown** = nicht aufgelöst. Obfuskierte Namen gelten pro Build. Die 2.26.41.6-IDs wurden in 2.27.2.2 über Strings, Feldnamen und Konstanten neu aufgelöst, sofern die Tabelle eine 2.27.2.2-ID zeigt; IDs, die nur mit dem Label 2.26.41.6 stehen, wurden nicht neu aufgelöst und bleiben als Handles des alten Builds erhalten. Fließtext, der eine `C...`-ID zitiert, meint die 2.26.41.6-ID; die ID-Map steht in 1 und 15.2.

| Schicht | Name in 2.26.41.6 | Name in 2.27.2.2 (Consumer) | Rolle |
|---------|-------------------|-----------------------------|-------|
| Reader-Basis | `C00D` (abstract) | `X/07T` (abstract) | typisierte Accessoren, Caches, Exposure, MobileConfig-Umschaltung |
| Haupt-Store | `C08J` (`extends C00D`, Prefs `ab-props`) | `X/07U` (`extends X/07T`; Business `X/07H`) | hält die fünf Default-Maps, liest alle normalen Flags |
| Pre-chatd-Store | `C0D9` (Prefs `ab-prechatd-props`) | `X/0CI` (`extends X/07T`, Log `ABPreChatdProps`) | Flags, die per HTTP geholt werden, bevor der Account verbunden ist |
| Private Store | `C0ER` (Prefs `ab-private-abprop`) | `X/0Dh` (`extends X/07T`) | Werte der On-Device-Experimente |
| Read-Optionen | `C00F` (`AbPropsOptions`) | `X/09y` | Exposure-Modus + First-Access-Pinning |
| Typisierte Deskriptoren | `C054909t` ABPropBoolean, `C055109v` ABPropInt, `C1OT` ABPropFloat, `C055009u` ABPropString, `C055209w` ABPropJson | `X/09d` bool, `X/09f` int, `X/1Ek` float, `X/09e` string, `X/09g` JSON | ID + Call-Site-Default |
| Sync-Manager | `C0D2` (`ABPropsManager`) | `X/0CC` | Speicherung, Hash, Refresh, Backup, Pre-chatd-Update |
| Request / Response | `C27646BzW` (Request), `C28894Cgv` (Response + Fehler) | `X/NZx` (Request), `X/OYK` (Response + Fehler; Log `AbPropProtocolHelper/onReceiveABProps`) | `<iq xmlns="abt">` |
| Trigger | `RunnableC48591z1` Default-Branch (Log `MessageHandler/maybeGetNewAbProps`), `C1S0` Handler von `<... abprops/>` | `X/2Ha` (Log `MessageHandler/maybeGetNewAbProps`), `X/18M` (Business `X/17x`, Handler des `abprops`-Childs) | wann ein Fetch gesendet wird |
| Gruppen-Props | `C41861nA` (`GroupAbPropsManager`), `C502324k` (Trigger), `C28900Ch1` (Response) | `X/21R` (`GroupAbPropsManager`), `X/3x2` (Fetch-Gate, Log `GroupAbProps/fetchSkip`), `X/CdJ` (Request/Response, `_lastRefreshHash`), `X/CPd` (Client-Fehler) | Werte pro Gruppe |
| MobileConfig | `C053409d` (Factory), `C054709r` (`InterfaceC054609q`), `C06510El` (Stable-ID-Tabelle), `C34081Wt` / `C34091Wu` (typisierte Lambdas), `C06460Eg`, `C053809h` (Overrides-Tabelle), `CQN` + `C29448CqB` (Fetcher), `C41251mA` (Fetch-Koordinator) | `X/08h` (Factory, `mc_overrides.json`), `X/0E0` (Stable-ID-Tabelle), `X/095` / `X/090` / `X/091` (Kontext, Overrides-Tabelle, Overrides-Datei-Reader), `X/1qN` (Fetcher), `X/1qK` (Fetch-Koordinator `MobileConfigFetchCoordinatorImpl`), `X/2Ha` (`onAbPropsFetch`) | nativ gestützte Engine, MEX-Fetch; die typisierten Lambdas sowie `C06460Eg` / `C054709r` wurden nicht neu aufgelöst |
| Exposure | `C42831om`, `BxP`, `C27952CBv`, WAM-Event `C44051qo` (5504) | WAM-Event-Klasse `X/28u` (5504); `C42831om`, `BxP`, `C27952CBv` nicht neu aufgelöst | Exposure-Keys |
| Offline AB | `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `ConfigVariable` | `X/Nta` (Log `abprops-offline-assigned-after-registration-verified`), `X/Nwc` (Offline-Exposure-Strings), `X/NZZ` (User-Info-Map); die übrigen Klassen nicht neu aufgelöst | lokale Experiment-Zuweisung |
| Observer | `C0NE` (3 Callbacks), 46 Implementierer, z. B. `CY8` | `X/0Hj` (4 Callbacks), 76 Implementierer (grep-Zählung), z. B. `X/EfM` | reagieren auf geänderte Werte |

Entscheidende Punkte:

- Der Flag-ID-Raum ist ein einziger numerischer Raum (maximale ID **47771** (geändert in 2.27.2.2: war 39140), 24.599 IDs mit Default (waren 21.424)). `C05Z.A00(n)`, `C1XG.A0I(n)`, IQ-Typ-Ints und WAM-IDs sind andere Zahlenräume (Abschnitt 13).
- Namen erreichen den Client nie. Weder in den Default-Tabellen, noch in der Sync-Response (nur `config_code`), noch in einer Resource.
- Es gibt drei parallele Sync-Pfade: die `abt`-IQ (Nutzerebene), die `abt`-IQ mit `group=` (Gruppenebene) und den MobileConfig-MEX-Fetch (Abschnitt 4). 2.27.2.2: Die MobileConfig-Seite hat mehr Fetch-Operationen als die hier genannte (3.3).

---

## 2. Flag-Modell

### 2.1 Typen und Default-Tabellen (found, `C08J`; 2.27.2.2: `X/07U`)

Fünf unveränderliche Maps werden im `C08J`-Konstruktor gebaut (`buildKeepingLast`, doppelte Puts im Decompile sind daher harmlos). Die Zahlen sind eindeutige IDs pro Map. Die Spalten 2.26.41.6 sind die alten IDs und Zählungen; die Spalten 2.27.2.2 wurden mit einem Register-Tracking-Durchlauf über `X/07U` neu gezählt (bool 19.404, `true` 1.614, Code-Bereich 15..47771, gesamt 24.599, found; die Zählungen für int / string / JSON / float stammen aus dem Research archive, `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`):

| Typ | Map (2.27.2.2) | Accessoren auf `C00D` / `X/07T` (2.27.2.2) | IDs 2.26.41.6 | IDs 2.27.2.2 | Beispiel |
|-----|----------------|--------------------------------------------|---------------|--------------|----------|
| bool | `A1A()` / `A1O()` | `A15(id)`, `A18(ABPropBoolean)`, `A0E(...)` / `A1J(id)`, `A1M(09d)`, `A1K(09y, id)` | 16.668 (1.237 mit Default `true`) | 19.404 (1.614 mit Default `true`) | `9667` true |
| int | `A1C()` / `A1Q()` | `A0b(id)`, `A0f(ABPropInt)`, `A02(...)` / `A0n(id)`, `A0r(09f)`, `A0o(09y, id)` | 3.530 | 3.898 | `996` 604800 |
| float | `A1B()` / `A1P()` | `A0Z(id)`, `A0a(ABPropFloat)`, `A00(...)` / `A0l(id)`, `A0m(1Ek)` | 177 | 184 | `31535` 0.0 |
| string | `A1E()` / `A1S()` | `A0j(id)`, `A0n(ABPropString)`, `A08(...)` / `A0v(id)`, `A10(09e)`, `A0y(09y, id)` | 867 | 929 | `34350` regex |
| JSON | `A1D()` / `A1R()` | `A0p(id)`, `A0r(ABPropJson)`, `A09(...)` / `A13(id)`, `A15(09g)`, `A14(09y, id)` | 182 | 184 | `21995` `{}` |

Keine ID steht in zwei Maps (2.27.2.2: erneut geprüft, die fünf Maps von `X/07U` sind disjunkt). Statische Literal-Reads (`A15(n)`, `A0b(n)`, `A0j(n)`, `A0Z(n)`, `A0p(n)`): in 2.26.41.6 16.355 Call-Sites in `p000X` und `com`; Deskriptor-Reads kommen hinzu (Konstruktionsstellen: 492 ABPropBoolean, davon 482 verschieden, 259 ABPropInt, 30 ABPropFloat, 66 ABPropString, 12 ABPropJson). 2.27.2.2 (found, Research archive-Sweep plus eigenes rg): 14.308 Call-Sites von Accessoren mit konstantem Code über 6.840 Codes; direkte Konstruktor-Stellen 907 `09d`, 244 `09f`, 130 `09e`, 21 `09g`, 49 `1Ek`, dazu statische Factory-Aufrufe (zum Beispiel 2.100 `09d` über eine `(IZ)`-Factory, 985 über eine `(IZZ)`-Factory); das Research archive zählt 5.418 Deskriptoren über 4.691 verschiedene Codes. Die beiden Builds wurden mit unterschiedlichen Durchläufen gezählt; die Summen sind kein Delta auf gleicher Basis. 13.141 Default-Codes haben in diesem Build keine Konstant-Code-Referenz und keinen Deskriptor (Abwesenheit ist `unknown`, nicht "ungenutzt"). Business `X/07H` ist Wert für Wert identisch mit Consumer: dieselben 24.599 Codes, 0 abweichende Defaults (Research archive, found).

Default-Auflösung (found, `C00D.A0D`, `A01`):

| Schritt | Regel |
|---------|-------|
| 1 | im Speicher gecachter Wert für diesen Prozess |
| 2 | gespeicherter Serverwert in den Prefs `ab-props` unter dem Key `String.valueOf(id)` |
| 3 | Default aus der Map des ID-Typs |
| 4 | Call-Site-Default eines ABPropX-Deskriptors (nur wenn die Map keinen Eintrag hat) |
| 5 | keiner: `IllegalArgumentException("Unknown BooleanField: <id>")` (int: `Unknown IntField`) |

Für alle 482 verschiedenen ABPropBoolean-Deskriptoren existiert die ID in der Map, und der Produktions-Default des Deskriptors entspricht dem Map-Default. `debugDefaultValue` von ABPropBoolean weicht in 182 davon vom Produktions-Default ab, wird aber nirgends gelesen außer in `equals` / `hashCode` / `toString` (Smali: das Feld `A02` wird nur innerhalb von `09t` referenziert; die Accessoren nutzen nur ID und Produktions-Default). In diesem Build hat es keine Laufzeitwirkung.

2.27.2.2 (found): dasselbe gilt. `rg` über alle `smali*` findet 0 Reads des Felds `A02` außerhalb der eigenen Klasse des Deskriptors, für alle fünf Deskriptor-Klassen (`X/09d`, `09f`, `09e`, `09g`, `1Ek`); die Accessoren (`A1L` / `A1M` / `A1N`) nutzen nur den Produktions-Default (`A01`). Das Research archive zählt 1.108 Props, deren Debug-Default des Deskriptors vom ausgelieferten Default abweicht (1.033 bool false zu true, 6 bool true zu false, 58 int, 9 string, 2 JSON; 1.106 davon mit Code >= 25.000); die 2.26.41.6-Zahl (182) wurde nur über 482 verschiedene ABPropBoolean-Deskriptoren erhoben, also auf anderer Basis. Weiterhin keine Laufzeitwirkung; auf diesem Pfad gibt es keinen Build-Typ-Schalter.

### 2.2 Wert-Parsing beim Speichern (found, `C0D2.A00`; 2.27.2.2: `X/0CC.A01`, dieselben fünf typisierten Zweige über `A1O()` / `A1Q()` / `A1P()` / `A1S()` / `A1R()`, dieselbe Ablehnung `ABPropsManager/invalid format for config; configCode=`)

| Map der ID | Gespeichert als | Parse |
|------------|-----------------|-------|
| bool | `putBoolean` | `Integer.parseInt(config_value) != 0` (Wire-Form `"1"` / `"0"`) |
| int | `putInt` | `Integer.parseInt` |
| float | `putFloat` | `Float.parseFloat` |
| string | `putString` | unverändert |
| JSON | `putString` | validiert mit `new JSONObject(...)`; bei Fehler loggt es `ABPropsManager/invalid format for config; configCode=...` und das Prop wird nicht gespeichert |
| ID in keiner Map | `putString` | als String gespeichert; ein typisierter Read einer solchen ID hat keinen Default und wirft (2.1 Schritt 5) |

Anders als in der WA-Web-Tabelle (unbekannte Codes werden verworfen) behält Android unbekannte Codes als Strings (found).

### 2.3 Read-Optionen (found, `C00F` = `AbPropsOptions`; 2.27.2.2: `X/09y`, Konstanten `A03` / `A02` / `A06` / `A05` / `A04` mit denselben Paaren aus Exposure-Modus / First-Access, found; die drei Modus-Strings `WITHOUT_EXPOSURE_LOGGING`, `WITH_EXPOSURE_LOGGING`, `WITH_URGENT_EXPOSURE_LOGGING` stehen weiterhin in `X/09y.toString`; der Pre-chatd-Store `X/0CI` liefert weiterhin `A04`, wenn Flag **24317** an ist, sonst `A03`)

| Konstante | exposureOptions | firstAccessValue | Verwendet als |
|-----------|-----------------|------------------|---------------|
| `A03` | WITH_EXPOSURE_LOGGING (1) | false | Default für alle einfachen Reads (`A15`, `A0b`, ...) |
| `A02` | WITH_EXPOSURE_LOGGING | true | `A19(...)`, `A16`, MobileConfig-Bootstrap-Reads |
| `A06` / `A05` | WITHOUT_EXPOSURE_LOGGING (0) | false / true | `A00()` leitet sie ab |
| `A04` | WITH_URGENT_EXPOSURE_LOGGING (2) | false | Pre-chatd-Store, wenn Flag **24317** an ist |

`firstAccessValue = true` pinnt den ersten im Prozess gelesenen Wert in `C00D.A07` (ConcurrentHashMap); spätere Reads dieser ID liefern den gepinnten Wert, auch nach einem Sync (found, `C00D.A0D`, `A0i`). Einfache Reads nutzen den Cache `A0P`, den `A0s()` nach jedem Sync leert.

### 2.4 Read-Pfad und Source of Truth (found, `C00D.A07` Smali; Namen der Schalter aus der Verwendung inferred)

```
read(id)
  ├─ A14() true  (A0E && A0b && !A0S)  and A08 set  and MobileConfig context present
  │      └─► MobileConfig value via C34081Wt/C34091Wu  (Stable ID lookup, C054709r.B6F)
  └─ else
         ├─ legacy value: cache A0P ► prefs "ab-props" ► default map
         └─ if A0E && A0G (shadow): also read MobileConfig and compare (A0C)
```

| Feld | Quelle | Bedeutung (inferred) |
|------|--------|----------------------|
| `A0F` | Pref `23048` (bool), nur `C08J` | MobileConfig für diesen Account initialisiert |
| `A0E` | `A0F` oder Pref `27668` (int) > 0 | MobileConfig aktiv (nur `C08J`; false für `C0D9`, `C0ER`) |
| `A0b` | Pref `24896` | MobileConfig ist Source of Truth |
| `A0S` | Pref `25403`, neu gelesen in `A0s()` | Override zurück auf den Legacy-Pfad |
| `A0G` | Pref `22646` | Shadow-Vergleich an |
| `A0c` | Pref `38895` == 1 | Per-Read-Cache `A0d` für MobileConfig-Werte |
| `A08` | AtomicBoolean, gesetzt in `C054709r.BN4` (MobileConfig-Init) | MobileConfig bereit; nur dann wird der MobileConfig-Pfad genommen (found); im Konstruktor auf false zurückgesetzt |

Alle sechs sind selbst AB Props und werden bei der Konstruktion direkt aus der Prefs-Datei gelesen (found). Der Shadow-Modus baut einen Vergleichsdatensatz `N25` und sendet ein Field-Stats-Event (`C56612Vl`, Wert `mobile_config_inconsistent_value`), gesampelt 1 zu Flag **22647** (Default 10) (found). Wenn MobileConfig die Quelle ist und eine ID keine Stable ID hat, liefert das typisierte Lambda `false` / `0` / `""` mit der Value-Source `INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`, nicht den Wert aus der Default-Map (found in `C34081Wt`; Wirkung auf die 70 Default-only-IDs inferred).

**2.27.2.2 (found, `X/07T.<init>` und `A1I()`):** Die Schaltlogik ist in der Form unverändert; die Felder wurden umbenannt und einige Eingaben verschoben.

| Feld 2.26.41.6 | Feld 2.27.2.2 | Quelle in 2.27.2.2 |
|----------------|---------------|--------------------|
| `A0F` | `A0H` | Pref `23048` (bool), nur wenn der Store `X/07U` ist |
| `A0E` | `A0F` | `A0H` oder Pref `27668` (int) > 0, nur für `X/07U` (false für `X/0CI`, `X/0Dh`) |
| `A0b` | `A0h` | Pref `24896` |
| `A0S` | `A0W` (AtomicBoolean) | Pref `25403`, neu gelesen in `A16()` |
| `A0G` | `A0I` | Pref `22646` (Shadow-Vergleich, Log-Tag `WAMCShadowTestingLogger`) |
| `A0c` | `A0i` | Pref `38895` == 1 |

`A1I()` = `A0F && A0h && !A0W` (Smali gelesen), dieselbe Bedingung wie `A14()` oben. In 2.27.2.2 werden im Konstruktor außerdem gelesen, und stehen nicht im 2.26.41.6-Text: die Ints `42418` / `42419` (Felder `A01` / `A00`, nur `X/07U`), die Bools `43759` (`A0J`), `46322` (`A0K`, Default `true` in der Map), `42714` (`A0E`), `46642` (`A0G`); Bedeutung unbekannt. `A08` der 2.26.41.6-Tabelle (MobileConfig bereit) wurde nicht neu aufgelöst; der Konstruktor hat jetzt neben `A0W` zwei AtomicBooleans `A0A` / `A0B`.

---

## 3. MobileConfig-Schicht

### 3.1 Stable IDs (found, `C06510El.A0J`; 2.27.2.2: `X/0E0.A00`)

`long[39141]`, indiziert nach Config Code, 21.380 Einträge ungleich null. `C054709r.B6F(id)` liefert den Eintrag (0 = keiner). 21.354 IDs existieren sowohl in den Default-Maps als auch in dieser Tabelle; 70 IDs sind nur im Default, 26 nur als Stable ID vorhanden.

**2.27.2.2 (found, aus den `aput-wide`-Befüllungen von `X/0E0` geparst; Array mit `0xba9c` angelegt):** `long[47772]`, 24.609 Einträge ungleich null (identisch in Business, Research archive). 24.599 IDs existieren sowohl in den Default-Maps als auch in dieser Tabelle; **0 nur im Default** (waren 70), **10 nur als Stable ID** (waren 26): 27792 (string/JSON), 27802 (int), 27957, 29077, 29774, 31360, 33000, 33045, 35211, 38041 (bool; 35211 ist eine GROUP-ID ohne Default-Eintrag, 33000 trägt das Bool-true-Bit). Das Feld-Layout unten wurde an allen 24.609 Einträgen erneut geprüft und gilt: Werttyp 1 bool 19.412, 2 int 3.899, 3 string oder JSON 1.114, 4 float 184 (keine Abweichung gegen die Default-Maps); Unit-Typ 1 SESSIONLESS 671, 2 SESSIONBASED 23.905, 6 GROUP 33; Config-Index `0..23904`, eindeutig (23.905 Werte); Bits 60-63 mit Wert `2` bei 1.615 Einträgen (alle 1.614 IDs mit Default true plus 33000). Der Effekt der "70 Default-only-IDs" (3.1 / 2.4) trifft auf diesen Build daher nicht mehr zu.

| Bits | Feld | Evidenz |
|------|------|---------|
| 0-15 | Slot-Index | `C053809h.A00`: `j & 65535`; Bedeutung inferred |
| 32-47 | Config-Index, `0..20780` (2.27.2.2: `0..23904`), einer pro Eintrag in ID-Reihenfolge | `C06460Eg.A00`: `(j >>> 32) & 65535`, `C053409d.A08(int)` (Namen: 2.26.41.6; das Bit-Layout wurde an der 2.27.2.2-Tabelle erneut geprüft, nicht die Reader) |
| 48-53 | Werttyp: 1 bool, 2 int, 3 string oder JSON, 4 float | Kreuztabelle gegen die Default-Maps, keine Ausnahme (2.27.2.2: erneut gelaufen, 0 Abweichungen) |
| 54-59 | Unit-Typ: 1 SESSIONLESS (564 IDs), 2 SESSIONBASED (20.781), 6 GROUP (35) | Kreuztabelle; Abschnitt 3.2. 2.27.2.2: 671 / 23.905 / 33 |
| 60-63 | Wert `2` genau dann, wenn der Bool-Default `true` ist | 1.231 von 1.231 IDs; 6 IDs mit Default true haben keine Stable ID. 2.27.2.2: 1.614 von 1.614 IDs mit Default true, plus das nur als Stable ID vorhandene 33000 |

### 3.2 Unit-Typen und `params_map_v4_u*` (found; Werte 2.27.2.2 in der Tabelle und darunter)

`assets/params_map_v4_u<N>.txt` wird von `N3E` geladen, mit `N` = MobileConfig-Unit-Typ (`AbstractC24817AmY.A00`): 0 NULL_VALUE, 1 SESSIONLESS, 2 SESSIONBASED, 3 PAGEID, 4 ADMINID, 6 GROUP, 7 FAMILY_DEVICE_ID, 8 FRLID, 9 AD_ACCOUNT_ID, 10 WEARABLE_DEVICE_OWNER_ID (2.27.2.2: der Unit-Typ-Namens-Switch in `X/08h` ergänzt 12 GUEST_ID; 5 und 11 sind keine Unit-Typen, `%d is not a MobileConfigUnitType`). Das Suffix ist der Unit-Typ, keine Wertbreite. Die native Bibliothek trägt denselben Format-String `params_map_v4_u%d.txt` (`libmobileconfig-jni.so`).

| Datei | Unit | Einträge | Version-Key | IDs im WA-Code-Bereich |
|-------|------|----------|-------------|------------------------|
| `u1` | SESSIONLESS (vor dem Login nutzbar) | 575 (2.27.2.2: 684) | 565 (672) | 564 (671) |
| `u2` | SESSIONBASED | 20.844 (23.988) | 20785 (23914) | 20.781 (23.905) |
| `u4` | ADMINID | 72 (79) | 2 (2) | 0 (IDs 112607..121623, gleicher Bereich in 2.27.2.2) |
| `u6` | GROUP | 35 (33) | 35 (33) | 35 (33) |
| `u12` (neu in 2.27.2.2) | GUEST_ID | 11 | 1 | 0 (alle 11 Einträge tragen Code 123447) |

Werte in Klammern sind 2.27.2.2, aus `assets/params_map_v4_u*.txt` geparst (found). Der Header besteht aus 30 Bytes u16-Feldern, dann dem 32-stelligen Hash; Eintragszahl = (Dateigröße - Header) / 8 und stimmt mit Header-Feld 5 überein; der Version-Key ist Header-Feld 4.

Eintrag (8 Bytes, zwei Little-Endian-u32, Header-Layout wie in der Datei: Magic `v4`, `0x7fff`-Check, Version-Key, Anzahl, 32-stelliger Hash):

| Feld | Befund |
|------|--------|
| `int2 >> 12` | der WA Config Code: für `u1`/`u2`/`u6` deckt er sich mit der Stable-ID-Tabelle (564 / 20.781 / 35 Treffer; 2.27.2.2: 671 / 23.905 / 33 Treffer, jeder Code im Bereich getroffen) und den Default-Maps; die unteren 12 Bits sind bei allen bis auf wenige Einträge 0 (2.27.2.2: 12 in `u1`, 76 in `u2`, 77 von 79 in `u4`, 10 von 11 in `u12`) |
| `int1` untere 16 Bits | Werttyp-Maske: `0x881` bool, `0x1001` int, `0x1801` string/JSON, `0x2001` float (`u2`); Bit 15 ist genau bei Bool-Defaults `true` gesetzt (25 + 1.206 = 1.231; 2.27.2.2: 41 in `u1` + 1.574 im Bereich in `u2` = 1.615 = 1.614 Defaults true + das nur als Stable ID vorhandene 33000). 2.27.2.2: `u1`-Masken tragen ein zusätzliches Bit 10 (`0xc81` bool, `0x1401` int, `0x1c01` string/JSON, `0x2401` float, `0x8c81` bool true) |
| `int1 >> 16` | laufende Slot-Nummer (inferred) |
| `u4`-IDs | außerhalb des WA-Code-Bereichs; Zweck unbekannt |

Die unteren 9 Bits von `int1` sind nur 1 oder 129; sie sind keine Parameter-ID.

Die 35 GROUP-IDs (found, 2.26.41.6): 18205, 23245, 23246, 23397, 23398, 24075, 26013, 26269, 26270, 26862, 27009, 27025, 27247, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 33673, 34075, 34277, 34333, 35211, 35227, 35639, 35772, 36156, 36504, 36505, 37523, 37524, 38082, 38083. Geändert in 2.27.2.2 (found, `params_map_v4_u6.txt` und `X/0E0`): 33 IDs; **23397, 26269 und 26270 sind entfallen** (kein Default, keine Stable ID) und **46220** ist neu (int, Default 1); die übrigen 32 IDs sind unverändert. 35211 hat eine GROUP-Stable-ID, aber keinen Default-Eintrag (nur als Stable ID vorhanden, bool). Flag **18205** wird pro Gruppe von `GroupAbPropsManager` gelesen (Abschnitt 4.7).

### 3.3 MobileConfig-Fetch über MEX (found, `CQN`, `C29448CqB`; 2.27.2.2: `X/1qN`, `X/HB8`, `X/Ok0`)

MEX-Mutation `MetaConfigFetchMutation`, Schema `whatsapp-android-www`, doc_id **28207206725568030** (2.27.2.2: unverändert, dieselbe doc_id in den Persisted-ID-Dateien von 2.26.49.6 und 2.27.2.2, Research archive), Root-Feld `xwa2_mobile_config_fetch` (geändert in 2.27.2.2: `X/HB8` baut den Request mit dem Namen `MetaConfigFetchMutation` und dem Root-Feld `xwa_wa_meta_config_fetch`; der String `xwa2_mobile_config_fetch` kommt im 2.27.2.2-Baum nirgends vor; ob das Feld umbenannt wurde oder der 2.26.41.6-Name aus einer anderen Quelle stammt, ist unbekannt). In `CQN` gesetzte Input-Felder: `api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`; in den gelesenen Pfaden immer null: `batch_size`, `bln_li_hashes`, `bool_opt_policy`, `contact_point`. Log: `WAMobileConfigFetcher/fetchWwwConfigs/request unit_type=...`. 2.27.2.2 (found, `X/1qN`): dieselben Input-Namen werden gesetzt (`api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`) plus ein Feld `queries`; die vier immer-null-Namen kommen in `X/1qN` / `X/HB8` nicht mehr als Strings vor; das Request-Log gibt jetzt zusätzlich `isAuthenticated`, `queriesLen` und `blnQueriesLen` aus. Response: ein Config-Blob, der an den nativen Manager übergeben wird (`onComplete(true, blob)`), plus `ep_refresh_id` und `ab_key`. `ab_key` wird als `mc_expo:sys:ab_key` gespeichert (2.27.2.2: der String steht weiterhin in `X/0CC` und `X/Oj4`).

Ergänzungen in 2.27.2.2 (found; ob jede davon in 2.26.41.6 existierte, ist in diesem Report nicht festgehalten): `X/1qN` enthält außerdem `GuestMetaConfigFetchMutation` (Root-Feld `xwa_wa_guest_meta_config_fetch`, doc_id `29849076458110414`, neu im Research archive-Diff 2.26.49.6 zu 2.27.2.2, Variable `input`; verwendet auf dem nicht authentifizierten Pfad, wie das Log-Flag `isAuthenticated` nahelegt: inferred), einen zweiten Fetch-Pfad `fetchErlangConfigs` mit der MEX-Query `MobileConfigFetchQuery` (Schema `whatsapp-android-mex`, Inputs `unit_type` `SESSIONBASED` / `SESSIONLESS`, `fetch_type` z. B. `SYNC_FULL`, `api_version`, `global_value_hash`, `client_config_hash`, `ep_refresh_id`, `mc_debug_id`; Log `WAMobileConfigFetcher/fetchErlangConfigs/request`), `MobileConfigConsistencyLoggingQuery` (`sendConsistencyLogging`) und einen QE-Info-Fetch `mobileconfig_qe_info` (`fetchQEInfo`). `MetaConfigNameFetchMutation` steht ebenfalls in den Persisted-ID-Dateien (Zweck hier nicht verfolgt).

`C41251mA` (`MobileConfigFetchCoordinatorImpl`) entscheidet, wann dieser Fetch nach einem AB-Props-Fetch läuft: ABPropInt **36185** (Default 0) wählt die Option: Wert 2 wartet auf Offline-Resume (`waiting for offline resume`), jeder andere Wert fetcht sofort; Wert 1 prüft eine gespeicherte Fetch-Version pro Unit gegen die `abprops`-Version (`C054709r.A01`), ein Delta-Request vergleicht die App-Version des neuesten Handles mit `2.26.41.6`. `C054709r.CpO` ruft `updateConfigs` auf, Callback-Log `WAMobileConfigFetcher/updateConfigs() callback: succeeded=`; bei Erfolg wird `last_full_fetch_ms:<unit>:<key>` gespeichert.

Geändert in 2.27.2.2 (found, `X/2Ha`, `X/1qK`, `X/OE4`): Der Koordinator ist `X/1qK` (Log `MobileConfigFetchCoordinatorImpl/runPendingFetch`, `WAMobileConfigFunctions/maybeRunFetch: fetchPlan=`); die Option ist der ABPropInt-Deskriptor `X/0Bt.A0G` (ID **36185**, Default 0), gelesen in `X/2Ha` (`MobileConfigFetchCoordinatorImpl/onAbPropsFetch option=... mcEpVersion=... abPropsVersion=... abPropsFetch=...`) und `X/1qK`. In `X/2Ha` nehmen die Werte **2, 3 und 5** den Zweig `waiting for offline resume` (danach `offline resume already completed`, wenn das Offline-Resume-Gate schon durch ist), jeder andere Wert loggt `fetching now`; in `X/1qK` werden die Werte 1, 3, 4 und 5 getestet, und 4 / 5 verzweigen zusätzlich auf die MobileConfig-Factory `X/08h`. Die genaue Bedeutung pro Wert ist nicht aufgelöst. Der App-Versions-Vergleich in `X/1qK` nutzt jetzt das Literal `2.27.2.2`. Das Log des `updateConfigs`-Callbacks ist `WAMobileConfigFunctions/updateConfigs() callback: succeeded=` (`X/OE4`; `emergencyPushConfigs() callback: succeeded=` in `X/2Ft`), nicht `WAMobileConfigFetcher/...`; `last_full_fetch_ms:` wird weiterhin in `X/1qK` geschrieben. Die Init-Phase-Option **35778** ist `X/0Bt.A0A`, gelesen in `X/09A`.

Die `<success>`-Stanza des Logins trägt neben `props` und `abprops` auch `mc_ep_version` (Emergency-Push-Version von MobileConfig) (found, `HandlerThreadC12340b0`; 2.27.2.2: geparst in `X/0fh`, wobei `X/2Ha` `mcEpVersion` loggt); Verbraucher nicht verfolgt.

---

## 4. Props-Sync

### 4.1 Request (found, `C27646BzW.A00(boolean force, boolean delta, int refreshId)`; 2.27.2.2: `X/NZx.A00(ZZI)V`, Form und Regeln erneut gelesen und unverändert)

```xml
<iq to="s.whatsapp.net" type="get" id="..." xmlns="abt">
  <props protocol="1" hash="<stored config_hash | empty>" [refresh_id="<last_version>"]/>
</iq>
```

| Attribut | Regel |
|----------|-------|
| `protocol` | Konstante `1` |
| `hash` | gespeicherter `ab_props:sys:config_hash`; leerer String, wenn `force` oder `delta` gesetzt ist oder nichts gespeichert ist |
| `refresh_id` | nur wenn `delta` gesetzt und `refreshId > 0`; Wert = gespeicherter `ab_props:sys:last_version` |
| Senden | `MessageClient.A0W(callback, node, id, 220, 32000L)`: IQ-Request-Typ-Int 220, Timeout 32.000 ms |

### 4.2 Response (found, `C28894Cgv.CFS`; 2.27.2.2: `X/OYK`, Log `AbPropProtocolHelper/onReceiveABProps`; Node- und Attributnamen, `ab-props-backup`, Default 86.400 s und Untergrenze 600.000 ms erneut gelesen und unverändert)

```xml
<iq type="result"><props ab_key="..." hash="..." refresh="86400" refresh_id="N" [delta_update="true"]>
  <prop config_code="20548" config_value="1" config_expo_key="..."/>     <!-- one per changed flag -->
  <prop event_code="1094" sampling_weight="N"/>                         <!-- event sampling, no config_code -->
</props><erid>...</erid></iq>
```

| Element | Behandlung |
|---------|------------|
| `config_code` + `config_value` | typisierte Speicherung nach 2.2, Key `String.valueOf(code)` |
| `config_expo_key` | gespeichert als `<code>_expo_key`, wenn nicht leer und der Wert gespeichert wurde (Exposure-Key des Experiments / der Gruppe, in der der Account sitzt; Format des Keys unbekannt) |
| `ab_key` | gespeichert als `ab_props:sys:config_key`; als WAM-Attribut **4473** gesetzt (beide Kanäle), wenn MobileConfig nicht die Quelle ist |
| `hash` | Content-Hash des gesamten Sets; gespeichert als `ab_props:sys:config_hash`; eine Response ohne Hash und ohne `delta_update` ändert keine Werte |
| `refresh` | Sekunden, Default 86400; gespeichert x 1000 ms in `ab_props:sys:refresh`, Untergrenze 600.000 ms; wird durch ein Delta nicht aktualisiert |
| `refresh_id` | Version des Sets; gespeichert als `ab_props:sys:last_version` (auch nach einem Delta) |
| `delta_update="true"` | Merge in die bestehenden Prefs; Hash, Key, Refresh und `last_refresh_time` bleiben unangetastet |
| Hash vorhanden | vorherige Prefs werden nach `ab-props-backup` kopiert (vorher geleert) |
| Vollständiges Update (Hash vorhanden, kein Delta) | Store geleert (`refresh` und `last_exposure_keys` bleiben), alle Props geschrieben |
| `event_code` + `sampling_weight` | Zeilen ohne `config_code`; umgeschrieben in die Prefs `field-stats-events-sampling` (Key = Event-Code, Wert = Gewicht); Code **1094** setzt zusätzlich `app_launch_event_sampling_weight` |
| `<erid>` | verschlüsselte rid: bei aktivem Flag **3664** wird sie gelöscht, bei aktivem **6084** und geändertem Wert als `encrypted_rid` gespeichert |

Nach einem erfolgreichen vollständigen Update: `last_refresh_time` = jetzt (ms), `fetch_app_version` = `2.26.41.6` (2.27.2.2: das Literal in `X/OYK` ist `2.27.2.2`), Fehlerzähler zurückgesetzt, Observer benachrichtigt (4.8). 2.27.2.2: das Gating von `encrypted_rid` in `X/OYK` erneut gelesen: Flag **3664** (`0xe50`) an löscht ihn, Flag **6084** (`0x17c4`) an und ein geänderter Wert speichert ihn, unverändert.

### 4.3 Trigger (found, sofern nicht anders markiert)

2.27.2.2-Fundstellen: Parsing des Login-`<success>` in `X/0fh` (liest `props`, `abprops`, `mc_ep_version`), Versionsvergleich und die Log-Strings `MessageHandler/maybeGetNewAbProps: AB props fetch: versionMismatch:` / `AB Props too old:` in `X/2Ha`, Push-Child-Handler `X/18M` (Stanza-Tag-ID `0xeb` = 235, Business `X/17x`; Log `MessagingSendMethods/forceFetchABPropsAndMobileConfig/fetch`, Skip-Log `.../skip: message sending not ready`). Das `push-config`-Child desselben Handlers (Typ `gcm`) erzwingt einen Push-Token-Replace, und ein `log`-Child (mit `bug_id`, `is_bug_reporter`) löst auf dem Client eine Diagnose-Erfassung aus (Research archive, found; was das Gerät verlässt, ist unbekannt).

| Trigger | Bedingung |
|---------|-----------|
| Login `<success abprops="N">` (auch `props`, `mc_ep_version`) | Version `N` > gespeicherte `last_version`: Request mit `force` + `delta` + `refresh_id`; Modus DELTA (Log `versionMismatch`) |
| gleicher Pfad | `last_refresh_time + refresh < now`, oder `now < last_refresh_time` (Uhr zurückgestellt; Branch im Smali gelesen, der Decompile lässt den else-Zweig aus): normaler Request mit gespeichertem Hash; Modus FULL (Log `AB Props too old`) |
| eingehendes `<... abprops/>`-Child (geroutet mit den Children `log` und `push-config`; Parent `ib` inferred) | `forceFetchABPropsAndMobileConfig`: `A00(true, false, 0)` (leerer Hash, vollständig), wenn der Nachrichtenversand bereit ist; danach MobileConfig `BMu` + `CpO` |
| Registrierung | Pre-chatd-Fetch (4.6); Offline-Zuweisung (6) |

### 4.4 Refresh-Intervall und Fehler (found)

| Element | Wert |
|---------|------|
| Default-Intervall | `ab_props:sys:refresh` Default 86.400.000 ms |
| Server-`refresh` | Sekunden, x 1000, Untergrenze 600.000 ms |
| gezählte Fehlercodes | 207, 304, 400-503 (`C28894Cgv.Brt`); andere Codes loggen nur `unknown error code` |
| Retry-Buchführung | `fetch_attemp_count` +1 pro Fehler; bei 3 wird `last_refresh_time` = jetzt gesetzt und der Zähler zurückgesetzt, sodass der nächste Versuch ein Intervall wartet |
| letzter Fehler | `ab_props:sys:last_error_code`, bei Erfolg gelöscht |
| Zustellfehler (`Bog`) | No-op |

### 4.5 Reads während des Fetch-Fensters

`<props>` kann eintreffen, nachdem die ersten Screens Flags gelesen haben. Der erste Read einer ID, bevor Daten existieren, nutzt den Default; mit `firstAccessValue`-Pinning (2.3) bleibt der gepinnte Default für den Prozess bestehen (found); Registrierungs-Screens warten mit Timeout auf Online-Props (Log-Strings `RegisterPhoneViewModel/cancelOnlineAbPropsTimeout`, `OnlineAbpropsAsyncStatus`, found; genaue Wartezeit unbekannt).

### 4.6 Pre-chatd-Props (found, `C44707Jfc`, `C43414Iwr`, `K49`, `C0D2.A08`; 2.27.2.2: Request `X/O52` (Strings `checkPreChatdABProps`, `reg-onboard-abprop-request`, `pref_pre_chatd_ab_hash`), Store `X/0CI` (`pref_expo_keys`, `ABPreChatdProps`), State-Keys in `X/0CC`; die Prefs `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` und die Funnel-Strings `abprop_exposure` / `ab_prechatd_exposure` (`X/Nqh`) sind weiterhin vorhanden)

Bevor der Account verbunden ist, ruft der HTTP-Client der Registrierung `checkPreChatdABProps` (`reg-onboard-abprop-request`) mit `ab_hash` auf (Pref `pref_pre_chatd_ab_hash`). Das Ergebnis enthält einen neuen Hash, ein `expConfigs`-JSON-Array aus `{config_code, config_value, config_expo_key}`, einen `ab_key` und eine Verzögerung bis zum nächsten Fetch (`pref_pre_chatd_ab_next_fetch_time` = jetzt + Verzögerung). `C0D2.A08` leert den Pre-chatd-Store (`A04`) und schreibt ihn mit denselben Typisierungsregeln (2.2) in die Prefs `ab-prechatd-props` neu. Exposure wird in `pref_expo_keys` gehalten (JSON-Array aus `<expo_key>,<timestamp>`) und über das Registration-Funnel-Log gesendet (`abprop_exposure` / `ab_prechatd_exposure`, mit `ab_key` aus `pref_pre_chatd_ab_key`), nicht über WAM 5504. Pre-chatd-Reads nutzen die Optionen `A04` (urgent), wenn Flag **24317** an ist, sonst `A03`.

### 4.7 Props auf Gruppenebene (found, `C41861nA`, `C502324k`, `C28900Ch1`; 2.27.2.2: `X/21R`, `X/3x2`, `X/CdJ`, `X/CPd`)

```xml
<iq to="s.whatsapp.net" type="get" xmlns="abt"><props group="<group jid>" hash="<cached | empty>"/></iq>
```

Gleicher Typ 220 und 32.000 ms wie in 4.1. Das Request-Attribut-Array hat zwei Einträge: `group` und `hash` (Smali). Gate: Flag **16206** (Master) und eine geöffnete Gruppenkonversation (`COK` / `Bnc`); übersprungen mit `reason=cacheValid` bis `_nextRefreshTimeInSeconds`, oder mit `reason=disabled`. Response: `hash`, `refresh` auf 600..604.800 s begrenzt (Default 86.400), `refresh_id`, `<prop config_code config_value config_expo_key>`, typisiert über dieselben Default-Maps (bool, int, float, sonst string). Die IDs liegen im gemeinsamen ID-Raum; der Unit-Typ GROUP (3.2) markiert die 35 dafür vorgesehenen IDs, und der Flag-Read für eine Gruppe ist `A04(groupJid, id)`. Reads liefern `null`, wenn die Gruppe keinen gespeicherten Wert hat (der Aufrufer fällt dann zurück, nicht verfolgt). Keys in den Gruppen-Prefs (`groupAbProps`, Name aus `C00E` inferred): `<jid>_<id>_value`, `<jid>_<id>_exposureKey`, `<jid>_exposureKeysSet`, `<jid>_nextRefreshTimeInSeconds`, `<jid>_lastRefreshHash`. Kein JSON-Typ für Gruppenwerte.

2.27.2.2 (found): Das Gate-Flag **16206** wird in `X/21R` gelesen (Konstante `0x3f4e`), der Per-Gruppe-Read von **18205** läuft über `X/21R.A04(groupJid, 0x471d)` aus `X/3x2`; die Log-Strings `GroupAbProps/fetchSkip ... reason=disabled` / `reason=cacheValid nextRefreshTime=`, `GroupAbProps/fetchSend ... cachedHash= isFirstFetch=` und `GroupAbPropsManager/onOfflineResumeCompleted/deferring: group abprops not loaded yet` sind vorhanden; `GroupAbPropsClient/malformedResponse` mit `noPropsChild` / `parseFailed` steht in `X/CPd`. Ein weiterer Key taucht in `X/21R` auf: `<jid>_lastExposureKeyUpdateTime` (long; die Exposure-Keys einer Gruppe werden aufgefrischt, wenn seit diesem Zeitpunkt mehr als 86.400.000 ms vergangen sind); im 2.26.41.6-Abschnitt nicht festgehalten, ob es ihn damals gab, ist unbekannt. `X/3x2` enthält außerdem die Funnel-Marker `group_abprops_blocking_load`, `group_abprops_load_start`, `group_abprops_load_end`.

### 4.8 Observer (found)

`C0NE` hat drei Callbacks: `BhX` vor dem Schreiben der neuen Werte (Event 34), `Bfk` und `C2K` danach (Events 33, 32). Beispiel `CY8` (`PQKeysUploadABPropsObserver`): merkt sich Flag **21198** in `BhX`; wenn es in `Bfk` von `true` auf `false` gewechselt ist, loggt er `PQ_KEYS_UPLOAD_CODE changed from true to false, deleting all kyber prekeys` und reiht `DeleteKyberPreKeysJob` ein. 46 Klassen implementieren `C0NE` (grep-Zählung).

Geändert in 2.27.2.2 (found): Die Schnittstelle ist `X/0Hj` mit **vier** Callbacks (`Bls`, `Bn2`, `BpC`, `CDM`), versendet aus einem Event-Switch in `X/HHn`; 76 Klassen implementieren sie (grep-Zählung). `X/EfM` (`PQKeysUploadABPropsObserver`, weiterhin Flag **21198** = `0x52ce`) merkt sich das Flag in `BpC` (vor dem Schreiben) und vergleicht in `Bn2` (danach), loggt dann denselben String und reiht `DeleteKyberPreKeysJob` ein; sein `Bls` ist ein No-op-Default. Welche Events auf `Bls` / `CDM` abgebildet werden, wurde nicht aufgelöst.

---

## 5. Speicherung auf dem Gerät

| Prefs-Datei / Key | Inhalt |
|-------------------|--------|
| `ab-props` (`C08J`, `C0D2.A00`; 2.27.2.2: geschrieben von `X/0CC` / `X/OYK`, gelesen von `X/07U`) | `<id>`-Wert, `<id>_expo_key` und die unten genannten `ab_props:sys:*`-Keys |
| `ab_props:sys:config_hash`, `config_key`, `last_version`, `refresh`, `last_refresh_time`, `fetch_app_version`, `fetch_attemp_count`, `last_error_code` | Sync-Zustand |
| `ab_props:sys:last_exposure_keys` (String-Set), `last_daily_expo_key_update` | Exposure-Zustand |
| `ab_props:sys:private_experimentation_id` | Zufalls-ID für On-Device-Experimente (6) |
| `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` | Exposure der Offline-Experimente (in `ab-props`) |
| `ab-props-backup` | Kopie des vorherigen Stores, bei jedem vollständigen Update neu geschrieben. 2.27.2.2 (found für die Strings, Research archive für den Tausch): die Crash-Loop-Recovery `X/0A6` (Strings `ForegroundAppCrashLoop`, `BackgroundAppCrashLoop`, Datei `crash_counter`, Pref `mc_instacrash_recovery_enabled`, Default false, `mc_instacrash_recovery_pending`) und `X/NWi` stellen dieses Backup ohne Server-Roundtrip über `ab-props` wieder her; die Quelle des Werts von `mc_instacrash_recovery_enabled` ist inferred, nicht verfolgt |
| `ab-prechatd-props` | Pre-chatd-Werte plus `pref_expo_keys` |
| `ab-private-abprop` | `last_read_time_ms` (höchstens stündlich aktualisiert) und private Werte |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys`, `mc_expo:sys:last_exposure_keys_without_logging` | MobileConfig-seitiger Exposure-Zustand |
| `ab_props:hash_v2` (2.27.2.2: `X/19P`, `X/1fy`) | String-Pref in der `ab-props`-Familie; Zweck nicht verfolgt (neu in diesem Report, ob es in 2.26.41.6 existierte, ist unbekannt) |
| `field-stats-events-sampling` | Event-Code auf Sampling-Gewicht |
| `groupAbProps` | Gruppenwerte (4.7); 2.27.2.2 ergänzt `<jid>_lastExposureKeyUpdateTime` |
| `<dataDir>/mobileconfig/mc_overrides.json`, `id_name_mapping.json` | MobileConfig-Override-Tabelle, ID-Namen-Map (Dateinamen in `C053409d` gefunden; im APK nicht vorhanden; 2.27.2.2: `mc_overrides.json` in `X/08h`, `X/08j`, `X/0DG`, `id_name_mapping` in `X/08h`, Dateien weiterhin nicht ausgeliefert) |
| `pref_pre_chatd_ab_hash`, `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` | Pre-chatd-Zustand (Registrierungs-Prefs) |

(2.27.2.2: `ab_props:sys:last_error_code`, `fetch_app_version`, `last_daily_expo_key_update` (`X/23P`) und `private_experimentation_id` als Strings erneut gefunden; `fetch_attemp_count`, `last_refresh_time`, `refresh`, `config_hash`, `config_key`, `last_version`, `last_exposure_keys` in `X/OYK` / `X/0CC`.)

Alle Dateien werden über `C00S.A05(name)` geöffnet (ein `SharedPreferences`-Handle im app-privaten Datenverzeichnis); ob diese Factory Verschlüsselung oder Obfuskierung hinzufügt, wurde nicht geprüft (unknown).

---

## 6. Exposure, Experimente, Gruppen

### 6.1 Exposure-Logging (found)

| Schritt | Detail |
|---------|--------|
| 1 | ein Read mit Exposure-Logging (2.3) ruft `A0B(options, this, "<id>_expo_key")` -> `A12` auf |
| 2 | nicht leerer Expo-Key, der noch nicht in `last_exposure_keys` steht: hinzugefügt und persistiert |
| 3 | Haupt-Store: `C42831om.A01` postet das WAM-Event **5504** `WamWefrClientExposure` (`wam_wefr_client_exposure`), debounced auf mindestens 1 s; `BxP` ruft die WAM-Runtime auf (`C0D6.CYl(value, 5029, ...)`; "Attribut" aus der Aufrufform inferred) mit den kommagetrennten Keys (Merge pro Quelle, wenn Flag **31830** an ist) |
| 4 | nach einem vollständigen Sync bleiben nur Keys im Set, die die neue Response noch trägt |
| 5 | täglicher Resend: beim Foreground-Callback `A0A0.BvR`, wenn seit `last_daily_expo_key_update` mehr als 24 h vergangen sind (`sent_with_daily` = true) |
| 6 | Pre-chatd: der `C27952CBv`-Pulse-Thread sendet das Funnel-Log (4.6); der URGENT-Modus löst es sofort aus |

WAM-5504-Felder (Falco-Namen): `dedup_key`, `device_exp_id`, `exposure_key`, `from_metaconfig`, `sent_with_daily`. 2.27.2.2 (found): die Event-Klasse ist `X/28u` (ID `0x1580` = 5504, `wam_wefr_client_exposure`, `WamWefrClientExposure {`); ihre Serialisierung listet neun Felder, die fünf oben plus `canonical_ent_last_validation_ts_ms`, `guest_id`, `is_canonical_ent_present`, `user_lid`; die vier zusätzlichen Namen stehen nicht im 2.26.41.6-Text, ob es sie damals gab, ist unbekannt. Der Exposure-Key-Set-Manager ist `X/23P` (Keys kommagetrennt, täglicher Resend, wenn seit `ab_props:sys:last_daily_expo_key_update` mehr als 86.400.000 ms vergangen sind, `mc_expo:sys:last_exposure_keys`); der Code, der das WAM-Attribut 5029 und Flag **31830** nutzt, steht in `X/MKh` (beide Konstanten vorhanden; das Attribut zu Flag **4473** in `X/OYK`); `device_exp_id` taucht in `X/ZBp` auf. Die Schritte 1, 4 und 6 oben wurden in 2.27.2.2 nicht erneut verfolgt. `device_exp_id` ist ein String, abgeleitet vom Device-Identity-Objekt (`C09E.A0J().A03()`); Ableitung nicht verfolgt (unknown).

### 6.2 Experiment- und Gruppen-IDs

| ID | Wo | Bedeutung |
|----|----|-----------|
| `config_expo_key` | pro `<prop>` | Exposure-Key des Experiment-Arms; für den Client opak, wird nur verglichen und geloggt |
| `ab_key` | `<props>`-Attribut | Key des gesamten zugewiesenen Sets; WAM-Attribut 4473 |
| `refresh_id` | `<props>`-Attribut | Version des Sets; wird mit `abprops` aus dem Login-`<success>` verglichen |
| `hash` | `<props>`-Attribut | Content-Hash, der für "keine Änderung" genutzt wird |
| `private_experimentation_id` | lokal | Zufalls-ID, die als Unit für On-Device-Experimente dient |
| `device_id`, `unit_id` | MEX-Fetch | MobileConfig-Unit-Identität |

Serverseitiges Targeting (Land, Kohorte, Prozentsatz) ist nicht sichtbar; der Client sieht nur die resultierenden Werte (unknown).

### 6.3 Sampling-Gewichte (found)

Die Zeilen `<prop event_code sampling_weight>` speisen den Field-Stats-Logger: pro Event ein 1-zu-N-Sampling-Gewicht. Event **1094** (App-Start) wird nach `app_launch_event_sampling_weight` gespiegelt. Der Key ist ein WAM-Event-Code, keine Flag-ID.

---

## 7. Lokale Auswertung, Overrides, Debug-Pfade

### 7.1 Offline AB (found, `C24976ApB`, `C27629BzE`, `C60839RQl`; 2.27.2.2: teilweise neu aufgelöst, siehe das Ende dieses Abschnitts)

In das APK einkompilierte Experimente (`C60839RQl.A00`, Liste aus `ON0` -> `ON1` -> `C53973OMy` -> `ConfigVariable{id, name, value, type}`) werden gegen eine lokale User-Info-Map ausgewertet und mit denselben Typisierungsregeln in den `ab-props`-Store geschrieben. Bedingungen (`RM2`-Baum) dürfen nur die Properties `platform`, `app_version`, `app_build`, `release_channel`, `os_version` verwenden (`C0ER.A0B`). User-Info-Keys: `device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country` (SIM-Land), `private_experimentation_id`. In dieser Beta sind `app_build` und `release_channel` die Konstante `beta`. Bei einer Zuweisung werden die Sync-Keys (`config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version`) entfernt, damit der nächste Online-Fetch vollständig ist, und ein kritisches Log `abprops-offline-assigned-after-registration-verified` feuert, wenn die Zuweisung bei `registration_state == 3` erfolgt. Die Experiment-Definitionen werden hier nicht aufgezählt (unknown).

2.27.2.2 (found): Die User-Info-Map wird in `X/NZZ` mit denselben Keys gebaut (`device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country`, `private_experimentation_id`, gelesen aus `ab_props:sys:private_experimentation_id`); `app_build` und `release_channel` sind weiterhin das Literal `beta` und `app_version` ist das Literal `2.27.2.2`; wenn die System-Property `fb.report_source` gleich `jest_e2e` ist, wird `device_id` durch ein festes Test-UUID-Literal ersetzt. Der Zuweisungscode `X/Nta` loggt weiterhin `abprops-offline-assigned-after-registration-verified`, entfernt `config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version` und schreibt `ab_offline_props:offline_exposure_strings` / `offline_exposure_hash_strings`; `X/Nwc` baut die Funnel-Parameter für Offline AB (`exposure`, `exp_hash`, `metrics`, plus Konnektivitätsattribute wie `is_wifi`, `is_vpn`, `client_mcc`). Die Klassen der Experiment-Definitionen (`C60839RQl` und die Kette `ON0` / `ON1`) wurden nicht neu aufgelöst.

2.27.2.2, separater Pfad (found, `com.whatsapp.infra.privateexp.PrivateABExpFetcher`; das Research archive beschreibt ihn als datenschutzfreundliche Zuweisung privater Experimente neben den normalen Props): `fetchAndAssignIfNeeded` synchronisiert private Experiment-Universen nur, wenn `last_fetch_time_ms` älter ist als ein vom Server vorgegebenes Intervall (ein Intervall <= 0 bedeutet "private experiment not enabled") und innerhalb der letzten 7 Tage ein privates Abprop gelesen wurde (`last_read_time_ms` in `ab-private-abprop`, Fenster `0x240c8400` ms = 604.800.000); er sendet `sync_request_id`, `sync_time_delay_min` und die `encrypted_rid`, hält die zugewiesenen Codes in `ab_private_props:sys:last_assigned_codes` fest, begrenzt die Universe-Anzahl (`universe_count_exceeded:`) und führt `pe_integrity_<...>_state`-Keys; API-Klasse `PrivateExperimentConfigApi` (`fetchPrivateUniverses`). Ob dieser Pfad in 2.26.41.6 existierte, ist unbekannt; die Serverseite und der Experiment-Inhalt sind nicht sichtbar.

### 7.2 MobileConfig-Overrides (found, Wirkung inferred)

`C053809h` lädt `mc_overrides.json` (`hasOverridesFile`, `boolOverrideForParam`, `intOverrideForParam`, `stringOverrideForParam`, `doubleOverrideForParam`, Key ist die gepackte 64-Bit-Stable-ID), `C053409d.getOrCreateOverridesTable` gibt sie an die Engine zurück. Overrides gelten nur für den MobileConfig-Pfad, nicht für den Legacy-Prefs-Pfad. Ob die Engine die Tabelle in einem Release-Build befragt, ist unbekannt; es gibt keinen Hinweis auf einen Laufzeittest.

2.27.2.2 (found, `X/08h`, `X/095`, `X/090`, `X/091`): Die Datei ist `<dataDir>/mobileconfig/mc_overrides.json` (`X/08h`); `X/091` parst sie (UTF-8-JSON-Objekt, Fehler werden verschluckt), und der Kontext `X/095` fragt die Overrides-Tabelle (`hasBoolOverrideForParam` und die Varianten für int / double / string) vor dem MobileConfig-Wert ab und markiert einen Treffer mit der Value-Source `OVERRIDE`. Die Leseseite befragt die Tabelle in diesem Release-Build also, wenn die Datei existiert (found); es wird keine Datei ausgeliefert, und im App-Code gibt es keinen Writer: die nativen `updateOverrideForBool` / `Int` / `Double` / `String` / `QE`, `removeAllOverrides` und `setSandboxURL` haben nur Deklarationen, ohne Java-Aufrufer (rg, found); wer die Datei in einer Produktiv-Installation anlegen könnte, bleibt unbekannt (der app-private Pfad macht sie für andere Apps ohne Root unerreichbar, inferred). `X/08h` registriert außerdem einen Callback, damit eine geänderte Datei neu gelesen wird (`onOverridesFileUpdated`).

### 7.3 `override-abprops`-Deep-Link (found)

Manifest-Host `whatsapp-consumer://override-abprops` (exportierter `DeepLinkActivity`-Alias). `IJB` bildet ihn auf die Destination-ID 154 ab (2.27.2.2: `X/Hsh` bildet den Host auf die Route-ID `0x9a` = 154 ab; Business `whatsapp-smb://override-abprops`). `DeepLinkActivity.A0w` parst das Pfadsegment `bugbash` und die Query-Parameter `feature_name`, `feature_id`, `category`, `min_app_version`, `ready_to_test_time` und `variants` (Base64-JSON-Array aus `{label, abprops:[{abprop_key, abprop_value}]}`) zu `BugBashSession` / `BugBashVariant`. Ein Fehlergrund `abprop_override_not_allowed` existiert. Es wurde kein Code gefunden, der `abprop_key` / `abprop_value` in einen Prop-Store schreibt: `BugBashVariant` wird nur vom Parser und seinem Serializer referenziert, und `bugbash_session` wird nur gelesen (`C51723Mxj`). Gate-Bedingung und Apply-Pfad sind unbekannt.

Geändert in 2.27.2.2 (found, `DeepLinkActivity`, `X/JLQ`, `X/Jx9`, `X/JMp`): Das Manifest deklariert außerdem den einfachen Host `whatsapp://bugbash`. Die Query-Parameter sind `feature_id`, `feature_name`, `category`, `variants` und ein JSON-Array `min_versions` aus `{platform, build_type, min_version}` (ersetzt `min_app_version`; `ready_to_test_time` ist kein `DeepLinkActivity`-String mehr). Das Gate vergleicht den Eintrag für die Plattform `android` und den Build-Typ `beta` (beides Literale) mit der Literal-App-Version `2.27.2.2`; die Fehlergründe werden auf Strings abgebildet, darunter `abprop_override_not_allowed`; die Bedingung, die genau diesen Grund liefert, wurde nicht verfolgt. Session-Modell `com.whatsapp.bugbash.BugBashSession(featureName, featureId, category, minVersions, variants)`, `BugBashVariant(name, abProps)`, `BugBashMinVersion(platform, buildType, minVersion)`; der Store `X/JLQ` hält `session`, `active`, `selected_variant_index`, `variant_applied`; der Name der Apply-Task ist `bugbash_variant_override` (`X/Jx9`, `X/JMp`). `BugBashVariant.abProps` wird von keinem Code außerhalb des Bugbash-Pakets gelesen, und der Apply-Schritt läuft über ein injiziertes `Optional` (Research archive, found; der fehlende Writer ist als entferntes internes Modul inferred). Derselbe Override erreicht daher weiterhin nachweislich keinen Prop-Store. Ebenfalls vorhanden: ein Meta-internes Portal-Link, gebaut in `X/JMp`, sowie In-App-Bug-Reporting-Klassen, die die Session referenzieren.

### 7.4 Sonstiges

| Pfad | Detail |
|------|--------|
| ABPropBoolean `debugDefaultValue` | deklariert (182 weichen ab; 2.27.2.2: 1.108 über alle Deskriptor-Typen), nie gelesen (2.1) |
| Debug-UI | `com.whatsapp.backup.debugscreen.BackupAbPropsUiState` (nur Klassenname, Backup-Debug-Screen; 2.27.2.2: String in `X/K1u`) |
| Aura-Flag-Simulation (2.27.2.2, found) | `AuraActivity` zeigt ein Menü "Aura Flags" nur, wenn `X/1Hh.A00` true ist, d. h. das Int-Flag **25543** gleich 16767 ist (Default 0 in der Map); `AuraFlagsBottomSheet` schreibt Booleans `flag_override_<benefitId>` in die Prefs `aura_flags_prefs`, die das echte Gating überschreiben, wenn das Simulations-Flag **26086** (bool, Default false) an ist (Research archive, found; Leseseite hier nicht erneut gelesen) |
| Flags für interne Tester (2.27.2.2, vom Research archive gefunden) | Flag **12978** (bool false) wird an 26 Konstant-Code-Stellen gelesen (`wamo.*`, In-App-Bug-Reporting, Companion-Device-Onboarding); **2945** (bool false) steuert eine `get-country-override`-IQ und einen von drei `is_tester`-Inputs; die Namen `IS_EMPLOYEE_ACCOUNT` / `IS_INTERNAL_TESTER` stammen aus dem Legacy-Katalog von 2.26.35.8 (inferred für diesen Build). Vollständige Liste: `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md` Abschnitt 5 |
| System-Property-Overrides (2.27.2.2, vom Research archive gefunden) | `X/05i` liest `android.os.SystemProperties` per Reflection; `debug.wa.parallel_export_override` ersetzt einen AB-Deskriptor-Wert, `fb.report_source=jest_e2e` erzwingt eine feste Device-ID in der AB-Request-Map (7.1) |
| Per-Read-Profiler | Prefs `31165` (int) und `32010` (bool) speisen `C00D.A0H/A0I/A0J` und eine Zählerklasse (`Pr8`); Zweck nicht aufgelöst |

---

## 8. In anderen Reports zitierte Flag-IDs (verifiziert in 2.26.41.6; erneut verifiziert in 2.27.2.2)

Jede ID wurde in den Default-Maps und der Stable-ID-Tabelle nachgeschlagen. Typen sind die Map-Typen. 2.27.2.2 (found): jede ID unten wurde in den Maps von `X/07U` und in `X/0E0` erneut nachgeschlagen, mit den hier genannten Ergebnissen; alle Defaults und Typen sind unverändert, außer wo markiert, und alle IDs, die in 2.26.41.6 existierten, haben weiterhin einen Default und eine Stable ID (Units: alle SESSIONBASED außer 24317 SESSIONLESS und den GROUP-IDs).

| Report | Ergebnis |
|--------|----------|
| `WA_BAN_SYSTEM_DEEP_EN.md` | 11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 vorhanden, bool Default false; 12840 und 20278 sind **JSON**-Maps (Defaults stimmen überein); 31535 / 31536 sind **float**, Default 0.0. **34166 ist kein Flag**: kein Default, keine Stable ID; `ContactInfoActivity.A0K = C1XG.A0I(34166)` ist eine Injection-ID (die Nachbarn 34165, 34168, 34169 sind von derselben Art). 2923 fehlt (wie berichtet) |
| `WA_TCTOKEN_CSTOKEN.md` | alle 16 IDs vorhanden; Defaults: 996 / 865 / 26897 = 604800, 997 / 909 = 4, 3802 / 22012 = 26, 4063 = 0, 20606 = 2000, alle Bool-IDs false. `299` ist der IQ-Request-Typ-Int der Privacy-Token-IQ, kein Flag |
| `WA_META_AI.md` | 25119, 26189, 27083, 37227, 37852, 37054 bool false; **26190 ist JSON**, Default `""` |
| `WA_USERNAME.md` | alle 18 vorhanden mit den dokumentierten Defaults; **34350 ist ein String-Map-Eintrag** (Regex), **21995 ein JSON-Map-Eintrag** |
| `WA_USYNC.md` | alle 21 Flag-IDs vorhanden mit den dokumentierten Defaults (730 = 35, 471 = 1140, 9667 / 33609 / 20988 = true) |

Derselbe Code-Raum taucht auf WA Web auf: Für 11 aus der öffentlichen WA-Web-Prop-Tabelle bekannte Prop-Namen hat der Android-Eintrag denselben Code, Typ und Default (z. B. 22797 JSON `{}`, 32276 string `info_card, list_card`, 26270 int 1209600, 35639 int -1, 12539 bool true, 25071 / 1133 / 23245 / 28357 / 27009 / 6939 bool false) (found für die Android-Seite, inferred für "gleiches Prop"). Web-only-IDs (3042, 30590, 24037, 25322) haben keinen Android-Default. 12 der 16 Web-Gruppenebenen-IDs sind die Android-GROUP-Unit-IDs (3.2). Geändert in 2.27.2.2 (found für Android): **32276** ist jetzt `info_card, list_card, choices, confirmation` (das Research archive verzeichnet den Default von 2.26.49.6 als `info_card, list_card, choices, confirmation, steps`, also entfiel `steps`; der 2.26.41.6-Wert in diesem Report wird wie geschrieben beibehalten); **26270 existiert nicht mehr** (kein Default, keine Stable ID, keine GROUP-ID mehr), ebenso 23397 und 26269; 22797, 35639, 12539, 25071, 1133, 23245, 28357, 27009, 6939 unverändert; die vier Web-only-IDs haben weiterhin keinen Android-Default. Die Zahl "12 von 16" wurde nicht neu berechnet (der Web-Snapshot wurde nicht aufgefrischt; nach der Änderung der GROUP-Menge bleiben zwischen 9 und 12 davon übrig: unbekannt, welche).

---

## 9. Benennung und Kategorien

| Thema | Befund |
|-------|--------|
| Namen | keine lesbare Namenstabelle in dex oder assets gefunden (eine Suche nach zwei bekannten Legacy-Flag-Namen traf nur Log-Strings); `id_name_mapping.json` ist nur ein Laufzeit-Dateiname in `C053409d` (2.27.2.2: weiterhin nur ein String in `X/08h`, found). Das Research archive verknüpft die Codes mit dem älteren Legacy-Namenskatalog von 2.26.35.8: 10.753 von 24.599 Codes (43,7 %) bekommen einen Namen, 13.846 bleiben unbenannt, 2.923 der 13.676 Katalog-Codes sind nicht mehr in den Maps; diese Namen sind für 2.27.2.2 inferred, nicht aus dem Build gelesen |
| Namen in Logs | einige Log-Strings verwenden Namen wieder: `PQ_KEYS_UPLOAD_CODE` (21198), `abprop_override_not_allowed`; Namen aus älteren Builds oder von WA Web sind der einzige Weg zur Semantik |
| Kategorien | kein Kategorie-Feld. Struktur ergibt sich aus Unit-Typ (SESSIONLESS 564, SESSIONBASED 20.781, GROUP 35) und Werttyp. 2.27.2.2: SESSIONLESS 671, SESSIONBASED 23.905, GROUP 33 |
| Am häufigsten gelesen | die am häufigsten gelesenen Literal-IDs: **20548** (bool true, 511 Stellen), **9970** (false, 312), **1107** (false, 151), **12267** (true, 147), **1600** (string `{"allowed_product_type":"none"}`, 146), **27008** (false, 104), **13989** (int 7, 87). Semantik ungelöst. 2.27.2.2 (found, eigener Register-Tracking-Scan, nur Accessor-Aufrufe mit konstantem Code): diese Zahlen sind **nicht reproduzierbar**; 20548 hat 2 Stellen, 9970 5, 1107 7, 12267 5, 1600 2, 27008 11, und die höchste Zahl eines Codes ist 29, die 2.26.41.6-Werte sind also methodenabhängig und sollten nicht verglichen werden. Top-Codes in 2.27.2.2: **4746** (bool true, 29 Stellen), **12978** (false, 26), **18970** (false, 26), **22957** (false, 26), **22221** (false, 23), **36827** (false, 23), **13886** (false, 23), **6084** (false, 22); 112 Codes haben 10 oder mehr Stellen. Namen, soweit der Legacy-Katalog einen hat, sind inferred (4746 `USERNAME_CONTACT_DISPLAY`, 12978 `IS_EMPLOYEE_ACCOUNT`, 13886 `WAMO_IS_INTERNAL_TESTER`, 6084 `QPL_ENCRYPTED_RID_CONFIG`); 36827 hat keinen Legacy-Namen |

---

## 10. Flag-Katalog nach Bereichen (Defaults in `C08J` gefunden; Verwendung aus den anderen Reports übernommen und hier erneut geprüft; 2.27.2.2: Defaults und Typen jedes Flags unten in `X/07U` erneut gelesen, unverändert, sofern nicht markiert)

### 10.1 Sync- und MobileConfig-Infrastruktur

| Flag | Typ | Default | Steuert |
|------|-----|---------|---------|
| **23048** | bool | false | MobileConfig initialisiert (`A0F`; 2.27.2.2: Feld `A0H`) |
| **27668** | int | 0 | `AbstractC06100Cm.A0E`; > 0 aktiviert MobileConfig (`A0E`; 2.27.2.2: Feld `A0F`) |
| **24896** | bool | false | MobileConfig ist Source of Truth (inferred) |
| **25403** | bool | false | zurück zur Legacy-Quelle (inferred) |
| **22646** | bool | false | Shadow-Vergleich |
| **22647** | int | 10 | Shadow-Log-Sampling |
| **38895** | int | 0 | `== 1`: Per-Read-MobileConfig-Cache |
| **26524**, **28443**, **30441**, **30556** | bool | false | MobileConfig-Factory-Optionen (`CbW`, `BMu`). 2.27.2.2: 26524, 28443, 30441 und 26640 werden in `X/07T.A19()` gelesen (dort neu gelesen auch die IDs 44597 und 44598); 28443 und 30441 außerdem in `X/09A`; 30556 nicht neu lokalisiert |
| **26525** | int | 600 | MobileConfig-Factory-Option (`CbW`), Einheit ungelöst (2.27.2.2: gelesen in `X/07T.A19()` und `X/09A`) |
| **26640** | bool | false | MobileConfig-Init-Parameter (`BN4`) |
| **35778** / **36185** | int | 0 | Init-Phase / Fetch-Timing-Option (`C054709r.APn`, `C41251mA.A00`; 2.27.2.2: `X/0Bt.A0A` gelesen in `X/09A`, `X/0Bt.A0G` gelesen in `X/2Ha` und `X/1qK`) |
| **24317** | bool (SESSIONLESS) | false | Pre-chatd-Reads nutzen Urgent-Exposure |
| **31830** | bool | false | Merge pro Quelle des Exposure-Attributs 5029 |
| **16206** | bool | false | Master-Gate der Gruppen-Props |
| **18205** | bool (GROUP) | false | Per-Gruppe-Read in `GroupAbPropsManager` |
| **3664** / **6084** | bool | false | `encrypted_rid` löschen / setzen |
| **21198** | bool | false | `PQ_KEYS_UPLOAD`: Kyber-Prekey-Upload; `true` auf `false` löscht sie |
| **42418** / **42419** | int | 0 | gelesen im Konstruktor von `X/07T` (nur `X/07U`), Bedeutung unbekannt (2.27.2.2) |
| **43759**, **42714**, **46642**, **46322** | bool | false (46322: true) | gelesen im Konstruktor von `X/07T`, Bedeutung unbekannt (2.27.2.2) |

### 10.2 Ban und Integrität (`WA_BAN_SYSTEM_DEEP_EN.md`)

11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 (bool false); 12840 (JSON `{"automation_bulk_messaging":{"max_dismiss_count":7,"max_display_days":7}}`); 20278 (JSON `{"max_messages": 10000, "farthest_time_days": 30}`); 31535 / 31536 (float 0.0).

### 10.3 Privacy-Token und cstoken (`WA_TCTOKEN_CSTOKEN.md`)

| Flag | Typ | Default |
|------|-----|---------|
| **996** / **997** | int | 604800 / 4 |
| **865** / **909** | int | 604800 / 4 |
| **4063** | int | 0 |
| **3802** / **22012** | int | 26 / 26 |
| **20605** / **14303** / **15491** | bool | false |
| **20606** | int | 2000 |
| **24915** / **24941** / **18639** / **25253** | bool | false |
| **26897** | int | 604800 |

### 10.4 Meta AI, Username, USync

| Report | Flags (Default) |
|--------|-----------------|
| `WA_META_AI.md` | **26189**, **27083**, **25119** (kein Reader), **37227**, **37852**, **37054**: bool false; **26190** JSON `""` |
| `WA_USERNAME.md` | **4745**, **20189**, **23817**, **21199**, **16033**, **8421**, **12402**, **28678**: bool false; **21995** JSON `{}`; **20494** 3, **20459** 35, **34347** 4, **34348** 6, **28127** 30, **29327** 60; **34350** string `^([0-9]{4}\|[A-Z0-9]{6})$` |
| `WA_USYNC.md` | **5751**, **5839**, **20798**, **29769**-**29771**, **9732**, **33432**, **14565**, **26739**, **31261**: bool false; **9667**, **33609**, **20988**: true; **730** 35, **471** 1140, **37780** 0 |

### 10.5 Gruppenebene (Unit GROUP, 35 IDs in 2.26.41.6; 33 in 2.27.2.2, die Liste unten ist die von 2.26.41.6)

Bool false: 18205, 23245, 23246, 26013, 26269, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35211, 35772, 36156, 36504, 36505, 38082, 38083. Int: 26270 (1209600 s = 14 Tage), 27247 (0), 23397 / 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1). String: 33673 (`none`). Namen für 26270, 23245, 23246, 26269, 30905, 30906, 28357, 28358, 27009, 27025, 35639, 35772 stammen von WA Web (Gruppenverlauf und Umfrage-Einstellungen; inferred).

2.27.2.2 (found, Defaults aus `X/07U`, Unit aus `X/0E0` und `params_map_v4_u6.txt`): 33 IDs. Bool false: 18205, 23245, 23246, 26013, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35772, 36156, 36504, 36505, 38082, 38083 (21). Int: 27247 (0), 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1), **46220 (1, neu)**. String: 33673 (`none`). **35211** hat eine GROUP-Stable-ID und keinen Default-Eintrag (nur als Stable ID vorhandenes bool). **Entfallen:** 26269 (bool), 26270 (int 1209600) und 23397 (int -1) haben in 2.27.2.2 weder einen Default noch eine Stable ID. Die oben genannten WA-Web-Namen für 26270 und 26269 haben daher in diesem Build keine Android-Entsprechung.

---

## 11. Baileys (`baron-baileys-v2`, `src/Socket/chats.js`)

| Thema | Baileys | Android 2.26.41.6 (2.27.2.2: User-Request, Response-Keys und Refresh erneut gelesen, unverändert; die Klasse des Stanza-Token-Wörterbuchs ist `X/1o7`) |
|-------|---------|-------------------|
| User-Request | `fetchABProps(protocol='1', hash, refreshId)`: `<props protocol hash? refresh_id?>` in `xmlns="abt"` | gleiche Form; `hash` immer vorhanden (leer bei Force), `refresh_id` nur mit Delta |
| Gruppen-Request | nur `{ group }` | `group` + `hash` (Smali-Array mit 2 Einträgen) |
| Response-Keys | `reduceBinaryNodeToDictionary(props, 'prop')`: Dictionary `config_code` -> `config_value` | typisierter Store; `config_expo_key`, `event_code`-Zeilen, `hash`, `refresh`, `refresh_id`, `delta_update` werden alle verwendet |
| Lookup | nach Flag-Name (`abProps['stella_interop_enabled']`) | nur nach numerischem Code |
| Legacy-Props | `fetchProps`: `xmlns="w"` `<props protocol="2" hash>` benannte Props | kein Builder gefunden; Namen tauchen nur im Stanza-Token-Wörterbuch auf (`AbstractC40911lb`) |
| Refresh | keiner (einmal pro Verbindung) | Intervall + Versionsprüfung + Push |

| Symptom | Ursache | Fix |
|---------|---------|-----|
| `abProps['<name>']` ist `undefined` | die `abt`-Response trägt nur `config_code` | nach Code indizieren; der Code-Raum ist der aus Abschnitt 8 |
| ein Key `undefined` erscheint im Dictionary | `event_code`- / `sampling_weight`-Zeilen haben keinen `config_code` | Zeilen ohne `config_code` überspringen |
| veraltete Werte | keine Behandlung von hash / refresh / `refresh_id`, kein Delta | `hash`, `refresh`, `refresh_id` speichern; `hash` und `refresh_id` im nächsten Request senden |
| Bool wird als truthy String gelesen | `config_value` ist `"1"` / `"0"` | nach Typ parsen (`!= 0`) |

---

## 12. Fehlerfälle

| Symptom | Ursache | Fix |
|---------|---------|-----|
| `ABPropsManager/onABPropError; unknown error code: N` | Fehler außerhalb von 207 / 304 / 400-503 | keiner; Zähler wird nicht erhöht |
| 3 fehlgeschlagene Fetches, einen Tag lang kein Retry | `fetch_attemp_count` hat 3 erreicht, `last_refresh_time` = jetzt | ein Intervall warten oder eine Erhöhung der Login-`abprops`-Version |
| `AbPropProtocolHelper/onReceiveABProps failed to parse response` (`C49828Lvo`; 2.27.2.2: `X/OYK`, das Log wird aus den Strings `AbPropProtocolHelper/onReceiveABProps` und `failed to parse response` gebaut) | fehlerhaftes `<props>` | Exception wird erneut geworfen, Store unangetastet |
| `ABPropsManager/invalid format for config; configCode=N; value=V` | nicht numerischer int/float oder ungültiges JSON | dieses Prop wird übersprungen |
| `IllegalArgumentException: Unknown BooleanField: N` | typisierter Read einer ID ohne Map-Default und ohne Deskriptor-Default | Default ergänzen; `N` ist ein Config Code |
| MobileConfig-Read liefert `false` / `0` / `""` | ID hat keine Stable ID (`INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`; 2.27.2.2: String weiterhin in `X/07T`, `X/1gm`, `X/Okf`; keine ID der Default-Map hat mehr keine Stable ID, nur Codes außerhalb der Maps können ihn treffen) | über den Legacy-Pfad lesen |
| `WAMCEvaluation/invalid json format; key=N` | JSON-Flag-Wert auf dem MobileConfig-Pfad nicht parsebar | leeres `JSONObject` wird zurückgegeben |
| `GroupAbPropsClient/malformedResponse ... noPropsChild` / `parseFailed` | Gruppen-Response ohne `<props>` oder fehlerhaftes Parsing | kein Gruppenwert gespeichert |
| `GroupAbProps/fetchSkip reason=cacheValid` / `disabled` | vor `_nextRefreshTimeInSeconds` / Flag 16206 aus | keiner |
| `ABPreChatdProps/exception ... error add expo key` | beschädigtes `pref_expo_keys`-JSON | Key nicht hinzugefügt |

---

## 13. Wichtige Unterscheidungen

| Nicht verwechseln | Detail |
|-------------------|--------|
| Config Code vs. Injection-ID | `A15(20548)` ist ein Flag; `C05Z.A00(66)`, `C1XG.A0I(34166)`, `C00C.A02(61)` sind Dependency-IDs |
| Config Code vs. IQ-Request-Typ | `A0W(..., 220, 32000L)` (220 hier, 299 in der Privacy-Token-IQ) ist ein Request-Typ-Int |
| Config Code vs. WAM-IDs | 5504 ist ein Event, 5029 und 4473 sind WAM-Attribute, 1094 ist ein Event-Code in den Sampling-Zeilen |
| Config Code vs. Stable ID | der Code (<= 39140) indiziert die Tabelle; die Stable ID ist ein 64-Bit-MobileConfig-Specifier |
| `abt`-IQ vs. `w`-Props vs. DB-Tabelle `props` | `abt` = numerische AB Props; Legacy-`w`-Props = benannte Server-Props; die SQL-Tabelle `props` = lokaler Key-Value-Store |
| User-Props vs. Gruppen-Props | gleicher ID-Raum, gleiche Maps; Gruppenwerte liegen in `groupAbProps`, Key ist die Gruppen-JID, Unit GROUP |
| `ab_key` vs. `config_expo_key` vs. `hash` vs. `refresh_id` | Key des Sets / Experiment-Key pro Prop / Content-Hash / Version |
| Login-`abprops` vs. `<props refresh_id>` | aktuelle Version des Servers vs. die aus der letzten Antwort gespeicherte Version |
| MEX `MetaConfigFetchMutation` vs. `abt` | MobileConfig-Blob vs. numerische Legacy-Props; beide laufen, wenn MobileConfig aktiv ist |
| Produktions-Default vs. Debug-Default | nur der Produktions-Default wird gelesen |
| First-Access-Pinning vs. normaler Cache | gepinnte Werte überleben Syncs bis zum Prozessende |
| Offline-Zuweisung vs. online | Offline-Experimente schreiben in denselben Store und erzwingen dann einen vollständigen Online-Fetch |

---

## 14. Kompletter Ablauf

```
[Server]            [Login]                 [C0D2 / C27646BzW]               [C08J reads]         [WAM]
   │ <success abprops=N props mc_ep_version>   │                                   │                 │
   ├──────────────────►│ N > last_version? or  │                                   │                 │
   │                   │ last_refresh+refresh<now                                  │                 │
   │                   ├──────────────────────►│ <iq xmlns=abt>                    │                 │
   │◄───────────────────────────────────────── │  <props protocol=1 hash [refresh_id]>             │
   │ <props ab_key hash refresh refresh_id [delta_update]>                          │                 │
   │   <prop config_code config_value config_expo_key/> ... <prop event_code sampling_weight/>      │
   ├──────────────────────────────────────────►│ typed store per id (bool/int/float/string/JSON)   │
   │                                           │ backup, hash, refresh, last_version, ab_key       │
   │                                           ├─ observers BhX ► write ► Bfk / C2K ──────────────►│
   │                                           │ A0s(): clear read cache                           │
   │                                           │                                   │                 │
   │ <ib><abprops/>  (force, empty hash) ─────►│                                   │                 │
   │                                           │                                   │                 │
   │                                      A15(id) / A0b(id) / A0j(id)...           │                 │
   │                                           │          cache ► prefs ► default map ► (descriptor)│
   │                                           │          MobileConfig path if A0E && A0b && !A0S   │
   │                                           │                                   ├ first read ────►│ 5504 exposure
   │                                           │                                   │ + 24 h resend   │ 5029, 4473
   │                                           │                                   │                 │
   │ MEX MetaConfigFetchMutation ◄─────────────┼── C41251mA (option 36185) ────────┤                 │
   │ xwa2_mobile_config_fetch {blob, ep_refresh_id, ab_key} ───► native MobileConfig, Stable IDs    │
   │                                           │                                   │                 │
   │ <iq xmlns=abt><props group hash> (group opened, flag 16206) ► groupAbProps ► A04(groupJid,id)   │
```

(2.27.2.2: Die IDs des Diagramms sind die von 2.26.41.6, Map in 15.2; der Ablauf wurde für den Login-Trigger, den Request, die Response-Speicherung, das Push-Child, die Koordinator-Option und den Gruppen-Fetch erneut gelesen, und die Form gilt weiterhin. Im MEX-Schritt lautet das Root-Feld `xwa_wa_meta_config_fetch`, 3.3.)

---

## 15. Änderungen 2.26.41.6 zu 2.27.2.2

Geprüft per Smali- / String- / Konstanten-rg über den Consumer-apktool-Baum (`WA-APK-BETA/2.27.2.2/apktool-base`), Tabellen-Parsing von `X/07U`, `X/0E0` und `assets/params_map_v4_u*.txt` sowie die 2.27.2.2-Sweeps des Research archive (`Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`, `override-mechanisms.md`). Business 2.27.2.2 hat dieselben 24.599 Codes, Defaults und 24.609 Stable-ID-Einträge (Research archive, found). Nichts wurde live getestet. Hier ist kein 2.26.41.6-Baum verfügbar, daher stammen die "war"-Werte aus dem eigenen 2.26.41.6-Text dieses Reports.

### 15.1 Geänderte Fakten

| Punkt | 2.26.41.6 | 2.27.2.2 | Tier |
|-------|-----------|----------|------|
| Maximale Flag-ID | 39140 | 47771 | found |
| IDs mit Default | 21.424 | 24.599 (bool 19.404 / int 3.898 / string 929 / JSON 184 / float 184) | found |
| Bool-Defaults `true` | 1.237 | 1.614 | found |
| Stable-ID-Tabelle | `long[39141]`, 21.380 Einträge | `long[47772]`, 24.609 Einträge | found |
| Nur-Default- / nur-Stable-ID-IDs | 70 / 26 | 0 / 10 | found |
| Unit-Aufteilung (SESSIONLESS / SESSIONBASED / GROUP) | 564 / 20.781 / 35 | 671 / 23.905 / 33 | found |
| `params_map_v4_u*`-Dateien | `u1`, `u2`, `u4`, `u6` | + `u12` (GUEST_ID, 11 Einträge); Eintragszahlen 684 / 23.988 / 79 / 33 | found |
| GROUP-IDs | inkl. 23397, 26269, 26270 | diese drei entfallen; 46220 hinzugekommen; 35211 hat keinen Default | found |
| Android-Default von 32276 | `info_card, list_card` (dieser Report) | `info_card, list_card, choices, confirmation` | found |
| Deskriptoren mit abweichendem Debug-Default | 182 von 482 Bool-Deskriptoren | 1.108 über alle Deskriptor-Typen (weiterhin nie gelesen) | found |
| Root-Feld von `MetaConfigFetchMutation` | `xwa2_mobile_config_fetch` | `xwa_wa_meta_config_fetch` in `X/HB8` (doc_id unverändert); alter String fehlt | found |
| MobileConfig-Fetch-Pfade | nur `MetaConfigFetchMutation` (dieser Report) | + `GuestMetaConfigFetchMutation`, `MobileConfigFetchQuery` (`fetchErlangConfigs`), `MobileConfigConsistencyLoggingQuery`, QE-Info-Fetch | found |
| Koordinator-Option 36185 | Wert 2 wartet auf Offline-Resume | Werte 2, 3, 5 warten | found |
| Observer-Schnittstelle | 3 Callbacks, 46 Implementierer | 4 Callbacks, 76 Implementierer | found |
| `bugbash`-Deep-Link | `min_app_version`, `ready_to_test_time` | JSON `min_versions`; einfacher Host `whatsapp://bugbash` | found |
| Am häufigsten gelesene IDs | 20548 (511 Stellen) | Zahlen nicht reproduzierbar; höchste Zahl 29 | found |

### 15.2 ID-Map (Consumer)

| Rolle | 2.26.41.6 | 2.27.2.2 |
|-------|-----------|----------|
| Reader-Basis / Haupt-Store / Pre-chatd / privat | `C00D` / `C08J` / `C0D9` / `C0ER` | `X/07T` / `X/07U` (Business `X/07H`) / `X/0CI` / `X/0Dh` |
| Read-Optionen | `C00F` | `X/09y` |
| Deskriptoren bool / int / string / JSON / float | `C054909t` / `C055109v` / `C055009u` / `C055209w` / `C1OT` | `X/09d` / `X/09f` / `X/09e` / `X/09g` / `X/1Ek` |
| Sync-Manager, Request, Response | `C0D2`, `C27646BzW`, `C28894Cgv` | `X/0CC`, `X/NZx`, `X/OYK` |
| Fetch-Trigger, Push-Handler | `RunnableC48591z1`, `C1S0` | `X/2Ha`, `X/18M` (Business `X/17x`) |
| Gruppen-Manager, Gate | `C41861nA`, `C502324k` | `X/21R`, `X/3x2` |
| Stable-ID-Tabelle, MobileConfig-Factory | `C06510El`, `C053409d` | `X/0E0`, `X/08h` |
| MEX-Fetcher, Koordinator | `CQN` + `C29448CqB`, `C41251mA` | `X/1qN` (+ `X/HB8`, `X/Ok0`), `X/1qK` |
| Exposure-WAM-Event, Exposure-Manager | `C44051qo`, `C42831om` | `X/28u`, `X/23P` |
| Observer-Schnittstelle, PQ-Observer | `C0NE`, `CY8` | `X/0Hj`, `X/EfM` |
| Offline-AB-Zuweisung, User-Info-Map | in 7.1 nicht benannt | `X/Nta`, `X/NZZ` |

Nicht neu aufgelöst: `C054709r`, `C34081Wt` / `C34091Wu`, `C06460Eg`, `C053809h` (teilweise: Overrides liegen in `X/08h` / `X/095` / `X/091`), `BxP`, `C27952CBv`, `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `C44707Jfc` / `C43414Iwr` / `K49` (Pre-chatd; der Request ist `X/O52`), `HandlerThreadC12340b0` (Login-Parsing ist `X/0fh`), `N3E` / `AbstractC24817AmY` (Params-Map-Loader; Unit-Namen stehen in `X/08h`, der Asset-Pfad in `X/WIR`).

### 15.3 Bei erneutem Lesen unverändert (found)

Request-Form (`protocol`, `hash`, `refresh_id`, Typ 220, 32.000 ms), Response-Attributnamen, Default 86.400 s und Untergrenze 600.000 ms, Fehlercodes 207 / 304 / 400-503, `ab-props-backup` bei Hash-Refresh, `ab_props:sys:*`-Keys, `abprops`-Push-Child (Stanza-Tag `0xeb`), typisiertes Store-Parsing, die First-Access-Pinning-Optionen, das Ergebnis "Debug-Default ist tote Daten", doc_id **28207206725568030**, WAM-Event 5504 und Attribut 4473, Flags 3664 / 6084 / 16206 / 18205 / 24317 / 31830 / 21198, alle in Abschnitt 8 zitierten IDs (Defaults und Typen).

---

## 16. Unbekanntes

| Thema | Grund |
|-------|-------|
| Flag-Semantik | keine Namen; Semantik nur dort, wo eine Call-Site oder ein anderer Report sie auflöst |
| Serverseitige Zuweisung | Targeting, Rollout-Prozentsätze, Experiment-Definitionen sind nicht im Client |
| Parent-Stanza des `abprops`-Push-Childs | Handler unter Message-Code 235 registriert (2.27.2.2: Stanza-Tag `0xeb` in `X/18M`); `ib` inferred |
| Verbindung zwischen Login-`abprops` und dem Versionsargument des Triggers | der Trigger nimmt ein `Integer`; das Login-Parsing setzt eine `AtomicReference`; Verbindung inferred |
| MobileConfig `mc_overrides.json` in Release-Builds | Tabellen-Code existiert, und die Leseseite befragt sie zuerst (2.27.2.2, 7.2); es wird keine Datei ausgeliefert und es gibt keinen Java-Writer; wer sie anlegen könnte, ist unbekannt |
| Gate und Apply-Pfad von `override-abprops` | Grund `abprop_override_not_allowed` existiert; kein Writer in einen Prop-Store gefunden |
| Ableitung von `device_exp_id`, Format von `config_expo_key` | nicht verfolgt |
| Stable-ID-Bits 0-15, `u4`-Unit-Einträge, `int1 >> 16` | Bedeutung nicht aufgelöst |
| Prefs `31165`, `32010`, Flag `35778`, `36185` Bedeutung pro Wert (2.27.2.2: die Werte 1-5 verzweigen in `X/2Ha` / `X/1qK`), Konstruktor-IDs 42418 / 42419 / 43759 / 42714 / 46322 / 46642 | teilweise gelesen (Koordinator, `X/07T`-Konstruktor) |
| Verhalten der 70 Default-only-IDs unter MobileConfig | typisiertes Lambda liefert Nullwerte (found); Wirkung auf Features nicht verfolgt. 2.27.2.2: gegenstandslos, 0 Default-only-IDs; die 10 nur als Stable ID vorhandenen IDs haben keinen Default und wurden nicht verfolgt |
| Delta-Semantik serverseitig | welche Props ein Delta trägt |
| Ob das Root-Feld von MetaConfigFetchMutation umbenannt wurde oder der 2.26.41.6-Name falsch war | `xwa2_mobile_config_fetch` fehlt in 2.27.2.2; kein älterer Baum zum Vergleichen |
| Zweck von `GuestMetaConfigFetchMutation`, `MetaConfigNameFetchMutation`, `PrivateABExpFetcher`-Universen, `ab_props:hash_v2` | Strings und Felder gelesen, Verhalten nicht verfolgt |
| Tatsächlicher Traffic und live ausgelieferte Werte | nur statische Analyse |
