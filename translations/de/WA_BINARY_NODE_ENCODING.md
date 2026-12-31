<!-- src-sha1: 8ae340d2c370ca8ac37de305e65b42a783c1f775 -->
# WhatsApp Binary Node Encoding — Full RE Report
**Version:** 2.27.2.2 (Baseline 2.26.36.1; erneut verifiziert bei 2.26.45.10, 2.26.47.6, 2.26.48.10, 2.26.49.6; Wire-Format unverändert, außer wo markiert) | **Datum:** 2026-12-31
**Umfang:** Binär-XMPP-Stanza-Codec unterhalb des Transports: Frame-Flags-Byte, Tag-Byte-Tabelle, Node-(`LIST`)-Layout, String-Kompressionsleiter, JID-Kodierung (JID_INTEROP/AD_JID/JID_PAIR), Token-Dictionary v3, obfuszierte Klassen-Map über mehrere Builds, Cobalt- (Web/Desktop) vs. Android-Abweichungen

---

## 1. Überblick

Dies ist die Wire-Schicht direkt unterhalb des [`chatd`-Noise-Transports](WA_NOISE_TRANSPORT.md): die Byte-Sequenz, die ein Transport-Frame als Payload trägt und in die hinein bzw. aus der heraus [USync](WA_USYNC.md) und jeder andere IQ-/Stanza-Namespace letztlich serialisiert wird. Es ist nicht der Transport (Framing/Verschlüsselung, siehe `WA_NOISE_TRANSPORT.md`) und nicht die Protobuf-Bodies, die innerhalb von `<enc>`-Blobs reiten — dieser Codec wandelt nur einen Stanza-Baum (Tag-Name, Attribut-Map, Inhalt) in kompakte Bytes um und zurück.

Statische RE von WhatsApp Android, abgeglichen gegen **Cobalt**, eine Java-Reimplementierung des WhatsApp Web/Desktop-Clients (Package `stanza.binary`: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt zielt auf Web/Desktop ab; dieser Report ist die Android-APK. Tag-Bytes, die Kompressionsleiter, JID-Formen, Node-Layout und das Token-Dictionary sind **found** (Klassen unten zitiert) und über unabhängige Android-Builds erneut verifiziert; Tag-Bytes, Node-Layout, Frame-Flags und Dictionary-Version sind bis 2.27.2.2 unverändert, aber die Single-Byte-Token-Ordinale oberhalb von etwa Index 42 haben sich bei 2.26.48.10 verschoben, und die Details zu JID_INTEROP/Nibble/ausgehendem DEFLATE änderten sich (inline markiert, §2/§5/§6/§7). Erneut verifiziert bei 2.27.2.2 (Consumer-Baum, Smali-Lektüre; Business-Baum nicht gelesen, nichts **tested**). Keine Keys, Tokens, JIDs oder Dictionary-Inhalte werden hier vollständig reproduziert (siehe `info.md` Raw-Spec-Referenz im Research archive für die vollständigen Arrays).

### 1.1 Kernkomponenten

| Rolle | 2.26.36.1-Klasse | 2.26.45.10-Klasse | 2.26.47.6-Klasse | 2.27.2.2-Klasse | Cobalt-Gegenstück |
|---|---|---|---|---|---|
| Decoder (Bytes → Baum) | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` (`smali/`) (2.27.2.2) | `StanzaReader` |
| Encoder (Baum → Bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` (`smali_classes2/`) (2.27.2.2) | `StanzaWriter` |
| Token-Dictionary-Tabellen | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` (`smali_classes2/`) (2.27.2.2) | `StanzaTokens` |
| Reverse-Lookup-Token-Map | `C41311m3` (Einträge `C41451mH`) | nicht neu lokalisiert (`unknown`) | nicht neu lokalisiert (`unknown`) | Singleton-Holder `X/1o6` (statische `A00`-Map, Null-Guard-String `"tokenReverseLookup"`), Eintrag `X/1oh` (2.27.2.2) | `StanzaTokens` Hash-Index |
| Intro-/Handshake-Header (trägt Dictionary-Version) | `C40361kE` (`.A04`) | nicht neu lokalisiert (`unknown`) | nicht neu lokalisiert (`unknown`) | `X/1jx` (`.A04()`) (2.27.2.2) | n/a (Transport) |
| Dekodierte Node / Attribut-Typ | `C0PF` / `C0PD` | in diesem Durchgang nicht neu lokalisiert | in diesem Durchgang nicht neu lokalisiert | nicht neu lokalisiert (`unknown`) | `Stanza` / `StanzaAttribute` |
| Decoder-Interface | n/a erfasst | `LX/14C` | `LX/12s` | nicht neu lokalisiert (`unknown`) | n/a |
| Decoder-Platzhalter/Field-Holder | n/a erfasst | `LX/14B` | `LX/12q` | nicht neu lokalisiert (`unknown`) | n/a |

Alle Rollen **found** per Smali-/Jadx-Lektüre bei jeder gelisteten Version, außer den mit `unknown`/„nicht neu lokalisiert“ markierten Zeilen (nicht erforderlich, um das Wire-Format zu bestätigen, offen gelassen). Zwischenbuilds (2.26.48.10: Decoder `X/C11H`, Encoder `X/C39201o8`, Dictionary `X/AbstractC39681ov`; 2.26.49.6: Dictionary `X/1mY`, Codec `X/14Y`) sind hier keine Spalten. Der Reverse-Lookup-Holder und die Intro-Header-Klasse wurden bei 2.26.48.10/2.27.2.2 neu lokalisiert (**found**); der Inline-Holder `C39671ou`/`C39761p5` bei 2.26.48.10 ist keine Behauptung einer strukturellen Änderung, R8 benennt bei jedem Build um (**inferred**). Die Feldbezeichnungen `isDouble`/`dictTag`/`index` für `X/1oh` sind eine **inferred** Lesart der Feldverwendung.

---

## 2. Frame-Flags-Byte (`found`)

Jeder kodierten Stanza geht ein 1-Byte-Flags-Header voraus, von Decoder/Encoder oben gelesen/geschrieben:

| Bitmaske | Bedeutung | Evidenz |
|---|---|---|
| **`& 2`** | Payload ist DEFLATE-komprimiert. Decoder inflated, wenn gesetzt (das Flags-Byte wird vor dem Inflate via `InflaterInputStream` erneut vorangestellt). | Decoder-Inflate-Branch; entspricht Cobalts `StanzaReader.COMPRESSION_FLAG = 2` |
| **`& 1`** | Fragmentierungs-Flag. Decoder wirft `"server to client stanza fragmentation not supported"`, wenn gesetzt. | Derselbe Literal-String wortwörtlich in der Decoder-Klasse bei allen geprüften Versionen (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`, 2.26.48.10 `C11H`, 2.27.2.2 `X/15j`, wo er zweimal vorkommt; `X/15j.Bko` prüft `& 2`, dann `& 1`) |

Der Standard-Ausgangspfad schreibt `0x00` für dieses Byte — Kompression ist **standardmäßig nur eingehend**. Entspricht Cobalts `writeByte(0)`-Flags-Emission. (geändert in 2.27.2.2: Die frühere Aussage, der Writer nutze `DeflaterOutputStream` nie, ist ab 2.26.48.10 falsch; der Encoder hat einen flag-gesteuerten ausgehenden DEFLATE-Pfad: `X/1nE.DEg(node)` ruft `DEh(node, 1)` auf, und `DEh` prüft `flags & 2`, schreibt bei gesetztem Flag einen 1-Byte-Header `0x02` plus einen `DeflaterOutputStream`-Body, sonst `0` — **found**; ob irgendein Aufrufer das Flag gesetzt übergibt, ist nicht etabliert, `unknown`.)

---

## 3. Tag-Bytes (`found`)

Das führende Byte jedes kodierten Werts wählt dessen Form. Mehrbyte-Integer sind **big-endian**. Byte-Werte, bestätigt identisch (hex, direkt aus Smali gelesen) über alle geprüften Builds (2.26.36.1 bis 2.27.2.2): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, sowie `0xec` als Start des `DICTIONARY_0..3`-Bereichs (2.27.2.2: Decoder-`packed-switch` `0xec..0xef` und `0xfa..0xff` in `X/15j`; keine `0xf5`/`0xf6`-Konstante in `X/15j` oder `X/1nE`).

| Byte (dez. / hex) | Name | Body | Hinweise |
|---|---|---|---|
| **0** / `0x00` | LIST_EMPTY / abwesend / Stream-Ende | (keiner) | Reader liefert bei 0 leer; Writer schreibt eine bloße `0` |
| **1..235** | SINGLE_BYTE_TOKEN | — | Das Byte selbst ist der Index in die Single-Byte-Token-Tabelle; ganzer String in einem Byte |
| **236** / `0xec` | DICTIONARY_0 | `index:u8` in Dict-Tabellen-Slot 0 | Start des 4-Slot-Dictionary-Tag-Bereichs |
| **237** | DICTIONARY_1 | `index:u8` in Dict-Tabellen-Slot 1 | |
| **238** | DICTIONARY_2 | `index:u8` in Dict-Tabellen-Slot 2 | |
| **239** | DICTIONARY_3 | `index:u8` in Dict-Tabellen-Slot 3 | |
| **244** / `0xf4` | JID_INTEROP | `(user:str, device:u16, integrator:u16, domain:u8=0)` | Siehe §6 |
| **247** / `0xf7` | AD_JID (Multi-Device-JID) | `(domain:u8, device:u8, user:str)` | Siehe §6 |
| **248** / `0xf8` | LIST_8 | `count:u8` | |
| **249** / `0xf9` | LIST_16 | `count:u16` (BE) | |
| **250** / `0xfa` | JID_PAIR | `(user:str \| 0x00, server:str)` | Siehe §6 |
| **251** / `0xfb` | HEX_8 | `(lenAndOddBit:u8, payload)`, Nibbles `[0-9A-F]` | |
| **252** / `0xfc` | BINARY_8 | `(len:u8, payload)` | |
| **253** / `0xfd` | BINARY_20 | `(len:u20 in 3 Bytes, payload)` | |
| **254** / `0xfe` | BINARY_32 | `(len:u32, payload)` | |
| **255** / `0xff` | NIBBLE_8 | `(lenAndOddBit:u8, payload)`, Nibbles `[0-9]` + `-`/`.` | |

Der Decoder weist jedes führende Byte `>= 240` zurück, das nicht eine der obigen Formen ist.

---

## 4. Node-(Stanza-)Layout (`found`)

Eine Node ist `LIST(size)`, dann `description`, dann Attribute, dann optionaler Inhalt.

```
listSize    = readListSize(read())          // 0, or 248 -> u8, or 249 -> u16
tag         = read(); if tag == 2 -> null    // stream-end marker
description = readString(tag)
attrCount   = ((listSize - 2) + (listSize % 2)) / 2
for each attr: key = readString(read()); value = readAttrValue(read())
if listSize % 2 == 1 -> node has no content (odd size)
else content tag = read():
   0 | 248 | 249   -> child-node list
   252 | 253 | 254  -> binary blob (u8 / u20 / u32 length)
   255 | 251        -> packed nibble / hex string
   else              -> readString(tag)   (token / dict / utf8)
```

`size`-Slot-Rechnung: **1** (description) + **2 pro Attribut** (Key + Value) + **1** optionaler Content-Slot. Eine **ungerade** `size` bedeutet, dass die Node keinen Inhalt hat. Der Encoder spiegelt diese Struktur identisch; die Einfüge-Reihenfolge der Attribute wird über eine `LinkedHashMap` erhalten.

---

## 5. String-Kompressionsleiter (`found`)

Jede Description, jeder Attribut-Key, jeder Attribut-Value und jeder Textinhalt durchläuft, in dieser Reihenfolge:

| Schritt | Regel | Ergebnis |
|---|---|---|
| 1 | Exakter Treffer in der Single-Byte-Reverse-Token-Map | 1 Byte (der Index, `1..235`) |
| 2 | Exakter Treffer in einem der 4 Double-Byte-Dictionaries | 2 Bytes (Tag `236..239` + Index) |
| 3 | Slot erlaubt eine JID, und der String parst als eine | Kodiert als JID-Tag (§6) |
| 4 | UTF-8-Länge `< 128` und packbar: jedes Zeichen `[0-9]`/`-`/`.` (geändert in 2.26.48.10, bestätigt 2.27.2.2: auch `:`, gepackt als Nibble `12`) | NIBBLE_8 (`255`) |
| 4b | UTF-8-Länge `< 128`, nicht Nibble-packbar, jedes Zeichen `[0-9A-F]` (Großbuchstaben) | HEX_8 (`251`) |
| 5 | Sonst: längenpräfixiertes UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, sonst) |

Gepackte Strings (NIBBLE_8/HEX_8) speichern zwei Zeichen pro Byte, High-Nibble zuerst. Das High-Bit (`0x80`) des Längenbytes markiert eine ungerade Zeichenanzahl, also `nibbleCount = byteCount*2 - oddBit`. Nibble-Alphabet (Write-Seite): `0-9`, `- = 10`, `. = 11`, `: = 12` (der Write-Fall `:`=12 ist neu in 2.26.48.10, `X/1nE.A06` `packed-switch 0x2d..0x3a` in 2.27.2.2; frühere Builds emittierten nur `10`/`11`). Hex-Alphabet: `0-9`, `A-F = 10..15` (nur Großbuchstaben). Odd-Count-Bit: `(len & 1) << 7 | byteCount` (2.27.2.2, `X/1nE.A06`). Listengrößen: `0` -> `0x00`, `<256` -> `0xf8`, `<65536` -> `0xf9`, sonst Fehler `"list too long; count="`; Binary-Schwellen `<256` / `<0x100000` / sonst (**found**, 2.27.2.2 `X/1nE.A04`/`A06`).

---

## 6. JID-Kodierung (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
interop group JID       -> 244, user(str), 0x0000, 0x0000, 0x02         (new in 2.26.48.10, confirmed 2.27.2.2)
agent>0 || device>0      -> 247, domainByte(u8), device(u8), user(str)     (AD_JID)
otherwise                 -> 250, (user(str) | 0x00 if empty), server(str)   (JID_PAIR)
```

### 6.1 AD_JID-Domain-Byte (Maske)

| Bit / Wert | Bedeutung |
|---|---|
| `& 1` | Wählt den LID-Adressraum |
| `& 128` | Wählt den Hosted-Business-Adressraum |
| `0` | `s.whatsapp.net` |
| `1` | `lid` |
| `128` | `hosted` |
| `129` | `hosted.lid` |

Entspricht Cobalts `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID`-Konstanten. 2.27.2.2: Decoder `X/15j.A02` prüft `& 1` und `& 0x80`; der Encoder schreibt `0x80` für Hosted (`X/1nE.A00`) (**found**). Neue Beobachtung in 2.27.2.2 (**found**; ob neu gegenüber 49.6, ist `unknown`): `X/15j.A02` vergleicht die Device-ID `0x63` (99) mit dem Hosted-Flag und loggt bei Abweichung `"Hosted flag mismatch on jid; user="` / `"invalid-hosted-flag"`, fährt dann fort.

### 6.2 JID_INTEROP (`244`)

Setzt sich zu `"{integrator}-{user}:{device}@interop"` zusammen. (geändert in 2.26.48.10, bestätigt 2.27.2.2: das abschließende Domain-Byte ist `0x00` für eine normale Interop-JID **oder** `0x02` für eine Interop-Gruppen-JID, die zu `interop.g.us` dekodiert und Device 0 sowie Integrator 0 voraussetzt, sonst `"invalid interop group jid, invalid device or integrator ID, device="`; jedes andere Byte wirft `"invalid domain received for JID_INTEROP tuple: "` (`X/15j.A03`, **found**). Früherer Text erlaubte nur `0x00`.)

---

## 7. Token-Dictionary — Version 3 (`found`)

Die Token-Tabellen (Single-Byte, `A00`-Äquivalent, 236 Einträge, Index 0 reserviert; Double-Byte, `A01`-Äquivalent, `String[4][256]`) sind das **v3**-Dictionary über alle geprüften Builds (2.27.2.2: `X/1o7.<clinit>` allokiert `0xec` = 236 Single-Byte-Slots, Index 0 null, `A01` = 4 × 256, 0 Nulls; **found**). Die Version reist als 4. Byte des Transport-Intro-Headers:

| Variante | Bytes | Dictionary-Versions-Byte |
|---|---|---|
| Multi-Device / Web | `"WA" 0x06 0x03` | `0x03` (2.27.2.2: `X/1jx.A04()` baut `0x57,0x41,0x06,0x03`, **found**) |
| Mobile | `"WA" 0x05 0x03` | `0x03` (in keinem Build nach 2.26.36.1 lokalisiert, `unknown`) |

Entspricht Cobalts `StanzaTokens.DICTIONARY_VERSION = 3`; „4. Byte = Dictionary-Version“ ist eine aus dem Wert **inferred** Benennung. Die APK-Tabellen waren bei 2.26.36.1 stichprobenhaft byte-identisch, in der Reihenfolge, mit Cobalts v3-Arrays (Cobalt nutzt `""` wo die APK `null` an Index 0 nutzt). (geändert in 2.26.48.10, gleiche Ordinale in 2.27.2.2: diese Parität gilt nicht mehr für die gesamte Tabelle: Indizes `<=41` sind stabil, aber Tokens oberhalb von etwa Index 42 haben sich verschoben; Parität mit Cobalt v3 und mit 49.6/48.10 jenseits der Probe-Tokens ist **unknown**, Cobalt-Quelle nicht erneut geprüft.) Repräsentative Single-Byte-Tokens (Index = Wert), 2.27.2.2 (berechnet mit einem `<clinit>`-const-string/aput-Simulator, **found**): stabil: `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `5=participant`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `42=read`; verschoben gegenüber 2.26.36.1: `50=skmsg`, `83=pkmsg` (war 80), `86=ping` (war 84), `87=w:p` (war 85), `100=call` (war 98), `121=usync` (war 123); `118=lid` (hier zuvor nicht gelistet). Die vollständigen 236 + 4×256 Arrays werden hier nicht reproduziert (siehe Research archive-Raw-Spec).

Das Dictionary-Versions-Byte bei 2.26.45.10/2.26.47.6 wurde nicht erneut bestätigt (Intro-Header-Klasse damals nicht neu lokalisiert); neu lokalisiert bei 2.26.48.10 (`C38691mt.A04()` liefert `{87,65,6,3}`) und 2.27.2.2 (`X/1jx`).

---

## 8. Build-übergreifende Verifikation (`found`)

Fünf statische RE-Durchgänge (2.26.36.1, 2.26.45.10, 2.26.47.6 unten; 2.26.48.10, 2.26.49.6, 2.27.2.2 später ergänzt, siehe die letzten drei Zeilen), jeweils eine direkte Smali-/Jadx-Lektüre gegen eine apktool-Dekodierung (kein voller APK-Jadx-Lauf, gemäß der Safety-Regel des Repos):

| Build | Methode | Ergebnis |
|---|---|---|
| 2.26.36.1 | Vollständige Jadx-Lektüre `java_src/` | Baseline-Herleitung: alles von §2–§7 oben |
| 2.26.45.10 | Direkte Smali-Lektüre (apktool-Dekodierung vorhanden; kein neuer voller Dekompile) | Byte-identisch zur Baseline. Nur obfuszierte Namen geändert |
| 2.26.47.6 | Direkte Smali-Lektüre (ein voller Jadx-Baum existiert für diesen Build unter `WA-APK-BETA/sources/`, nur für eine unabhängige Sibling-Vokabular-Prüfung genutzt — nicht für diesen Codec) | Byte-identisch zur Baseline und zu 2.26.45.10. Nur obfuszierte Namen geändert |
| 2.26.48.10 | Direkte Jadx-Lektüre dieses Baums | Tags/Flags/Layout unverändert; **inhaltliche Änderungen ggü. Baseline**: Single-Byte-Tokens oberhalb von etwa 42 verschoben, abschließendes Interop-Gruppen-Byte `2`, Encoder packt `:` als Nibble 12, flag-gesteuerter ausgehender DEFLATE; Reverse-Lookup-Holder und Intro-Header neu lokalisiert |
| 2.26.49.6 | Smali-Nachprüfung | Probe-Token-Ordinale stimmen mit 48.10 überein (`pkmsg=83`, `ping=86`, `w:p=87`, `call=100`, `usync=121`); Intro-Header, `:`=12-Branch und ausgehender DEFLATE dort nicht erneut gelesen |
| 2.27.2.2 | Smali-Nachprüfung, Consumer-Baum (Business nicht gelesen) | Codec unverändert ggü. 48.10/49.6; nur Klassennamen und das Layout des Reverse-Lookup-Holders haben sich verschoben; die bei 49.6 nicht erneut gelesenen Punkte bestätigt (Intro-Header, `:`=12, ausgehender DEFLATE) |

(geändert in 2.27.2.2: die frühere Aussage „keine Protokolländerung über drei Builds / gleiche 236-Einträge-Token-Tabelle“ gilt nur für 2.26.36.1 bis 2.26.47.6. Über alle Builds unverändert: Tag-Bytes, Tabellengröße von 236 Einträgen und `String[4][256]`-Layout, der Fragmentierungs-Guard-String und der JID_PAIR-Gate. Der Encoder von 2.26.47.6 gated den JID_PAIR-Branch auf `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, fällt sonst auf AD_JID zurück; der Gate von 2.27.2.2 wurde als `agent>0 || device>0` -> AD_JID, sonst JID_PAIR gelesen, `X/1nE.A00`.)

### 8.1 Churn der obfuszierten Namen (`found`, Ursache `inferred`)

Nur die Namen änderten sich zwischen den Builds, nicht Struktur oder Verhalten (der Churn selbst ist **found**; ihn der normalen Build-zu-Build-ProGuard/R8-Neuzuordnung zuzuschreiben, statt einer anderen Ursache, ist **inferred**):

| Rolle | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 | 2.27.2.2 |
|---|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` |
| Token-Dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` |
| Decoder-Interface | — | `LX/14C` | `LX/12s` | nicht neu lokalisiert |
| Decoder-Platzhalter-Holder | — | `LX/14B` | `LX/12q` | nicht neu lokalisiert |

Der interne Name des Encoders, `"frame-tree-node-writer"`, ist bereits bei der Baseline 2.26.36.1 **found** (nicht neu). Neu bei 2.26.47.6 ist das längere Diagnose-Literal, das darauf aufbaut: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, String-Literal; der kürzere Basisname geht diesem Build voraus, nur das neue `writeJid`-Fehlerpfad-Suffix wird hier neu bestätigt). Weiterhin vorhanden in 2.27.2.2 (`X/1nE.smali` Zeile 337, **found**).

Der Zweiletter-/Kurztoken-Namensstil (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) unterscheidet sich stilistisch vom längeren `C#####xN`-Stil bei 2.26.36.1, was nahelegt, dass sich das Namensschema des Obfuskators selbst zwischen diesen Builds verschoben hat, nicht nur die Zuordnung (**inferred**, nicht unabhängig gegen eine Zwischenversion bestätigt).

---

## 9. Cobalt-(Web)- vs. Android-Abweichungen (geflaggt)

| # | Abweichung | Android (dieser Codec) | Cobalt (Web/Desktop) | Status |
|---|---|---|---|---|
| 1 | JID_INTEROP-Tag-Byte | **244** | 245 | `found` in der APK; `245` taucht nirgends im Android-Encoder-/Decoder-Pfad auf |
| 2 | JID_FB-Tag | Abwesend — kein dediziertes Facebook-/Messenger-JID-Tag | **246** | `found`; `245` und `246` fehlen beide im Android-Codec. Interop-/Hosted-Adressierung auf Android läuft über `244` (Interop) oder `247` (AD_JID mit Hosted-Domain) |
| 3 | Nibble-Alphabet-Slot 12 | Mappt beim Decodieren auf `':'` (`0x3A`) | Replacement-Character (`U+FFFD`) | `found`; (geändert in 2.26.48.10, bestätigt 2.27.2.2: der Android-**Encoder** emittiert nun ebenfalls `12` für `:` (`X/1nE.A06`); bei 2.26.36.1 emittierte er nur `10`/`11` (`-`/`.`). Cobalts Encoder-Seite wurde nicht erneut geprüft: `unknown`) |

Diese drei werden als **inferred** Plattform-/Versions-Divergenzen eingestuft (Cobalt trackt Web/Desktop; andere Drittclients dokumentieren `245`/`246` ebenfalls für ihre eigenen Ziele), nicht als Fehler in einer der beiden Implementierungen — für die Android-Leitung gelten die APK-Werte aus §3/§6. Ein endgültiger Web-vs.-Android-Abgleich würde einen Live-Capture auf jeder Plattform erfordern; keiner wurde durchgeführt (**unknown**, nichts **tested** in diesem Report — alle Analyse hier ist statisch).

---

## 10. Unknowns

| Punkt | Status | Hinweise |
|---|---|---|
| Reverse-Lookup-Token-Map-Klasse bei 2.26.45.10 / 2.26.47.6 | `unknown` | In keinem der beiden Durchgänge neu lokalisiert; neu lokalisiert bei 2.26.48.10 und 2.27.2.2 (`X/1o6` / `X/1oh`, **found**) |
| Intro-Header-Klasse (Dictionary-Versions-Träger) bei 2.26.45.10 / 2.26.47.6 | `unknown` | Damals nicht neu lokalisiert; neu lokalisiert bei 2.26.48.10 und 2.27.2.2 (`X/1jx.A04()`, `0x03`, **found**). Die Mobile-Variante `"WA" 05 03` ist in keinem Build nach 2.26.36.1 lokalisiert (`unknown`) |
| Dekodierte Node-/Attribut-Typ-Klassen bei 2.26.45.10 / 2.26.47.6 / 2.27.2.2 | `unknown` | Nicht neu lokalisiert; ebenso Decoder-Interface-/Platzhalter-Klassen bei 2.27.2.2 |
| Gesamte Token-Tabelle identisch zu 2.26.49.6/48.10 und zu Cobalt v3 | `unknown` | Nur Probe-Tokens verglichen (2.27.2.2); Rest `inferred` unverändert. Die Byte-Identität mit Cobalt aus der Zeit von 2.26.36.1 gilt oberhalb von etwa Index 42 nicht |
| Ob irgendein ausgehender Aufrufer das DEFLATE-Flag setzt (`X/1nE.DEh(node, flags & 2)`) | `unknown` | Der Standard-Sendepfad übergibt `1` (Flag `0`); kein Wire-Capture |
| Business-(`com.whatsapp.w4b`)-Codec bei 2.27.2.2 | `unknown` | Business-Baum in diesem Refresh nicht gelesen |
| Cobalt-vs.-Android-Divergenzen (§9), Live-Abgleich | `unknown` | Kein Traffic-/Wire-Capture wurde auf einer der beiden Plattformen durchgeführt; alle drei geflaggten Punkte sind rein statische Beobachtungen |
| Verschiebung des Obfuskator-Namensschemas (Kurztoken-Stil vs. langer `C#####xN`-Stil) | `inferred` | Beobachtet zwischen 2.26.36.1 und 2.26.45.10/47.6; nicht gegen einen Zwischenbuild bestätigt, daher ist nicht etabliert, ob die Verschiebung graduell war oder in einem einzigen Release erfolgte |
| Ob das `writeJid`-Fehlerpfad-Suffix (`"frame-tree-node-writer/writeJid/failed to write jid: "`) vor 2.26.47.6 existierte | `unknown` | Der Basisname `"frame-tree-node-writer"` ist bei 2.26.36.1 bestätigt; nur dieses längere Diagnose-Suffix wird bei 2.26.47.6 neu bestätigt, frühere Builds wurden nicht gezielt auf das Suffix gegrept |

---

## Evidenz

**found**: Decoder-, Encoder-, Token-Dictionary-Klassen, Tag-Bytes, Frame-Flags-Byte, Node-Layout, String-Kompressionsleiter, JID-Kodierungsformen und Dictionary-Version 3 — alle per Klassenname pro Build in §1 und §8 zitiert, abgeglichen gegen Cobalts `stanza.binary`-Package. Byte-Werte und Struktur von Tags, Frame-Flags, Node-Layout und Dictionary-Layout sind über alle geprüften Builds identisch (2.26.36.1 bis 2.27.2.2); die Single-Byte-Token-Ordinale oberhalb von etwa 42, das Interop-Gruppen-JID-Byte, Encoder-`:`=12 und der flag-gesteuerte ausgehende DEFLATE änderten sich bei 2.26.48.10 und sind in 2.27.2.2 unverändert (**found**); obfuszierte Klassennamen ändern sich bei jedem Build (**inferred**: normale Build-zu-Build-ProGuard/R8-Neuzuordnung). **inferred**: die drei Cobalt-vs.-Android-Abweichungen in §9 als Plattform-/Versions-Divergenzen statt als Fehler. **unknown**: Klassen für dekodierte Node-/Attribut-Typen, vollständige Tabellenparität mit Cobalt v3, der Mobile-Header `05 03`, Business 2.27.2.2, Live-Abgleich der Cobalt-Abweichungen (§9, §10). Alle Analyse ist statisch (Jadx-/Smali-Lektüre); kein Traffic wurde auf irgendeinem Build mitgeschnitten oder abgefangen.

Querverweise: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (der Transport, der diese Bytes framt und verschlüsselt; auch die Quelle für Intro-Header/Dictionary-Version), [`WA_USYNC.md`](WA_USYNC.md) (ein Binär-IQ-Konsument dieses Codecs).
