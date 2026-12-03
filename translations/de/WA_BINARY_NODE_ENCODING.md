<!-- src-sha1: 8b2f10253bd337d3e36fef994f7fffa55697efcf -->
# WhatsApp Binary Node Encoding — Full RE Report
**Version:** 2.26.36.1 (erneut byte-identisch verifiziert bei 2.26.45.10, 2.26.47.6) | **Datum:** 2026-12-03
**Umfang:** Binär-XMPP-Stanza-Codec unterhalb des Transports: Frame-Flags-Byte, Tag-Byte-Tabelle, Node-(`LIST`)-Layout, String-Kompressionsleiter, JID-Kodierung (JID_INTEROP/AD_JID/JID_PAIR), Token-Dictionary v3, obfuszierte Klassen-Map über drei Builds, Cobalt- (Web/Desktop) vs. Android-Abweichungen

---

## 1. Überblick

Dies ist die Wire-Schicht direkt unterhalb des [`chatd`-Noise-Transports](WA_NOISE_TRANSPORT.md): die Byte-Sequenz, die ein Transport-Frame als Payload trägt und in die hinein bzw. aus der heraus [USync](WA_USYNC.md) und jeder andere IQ-/Stanza-Namespace letztlich serialisiert wird. Es ist nicht der Transport (Framing/Verschlüsselung, siehe `WA_NOISE_TRANSPORT.md`) und nicht die Protobuf-Bodies, die innerhalb von `<enc>`-Blobs reiten — dieser Codec wandelt nur einen Stanza-Baum (Tag-Name, Attribut-Map, Inhalt) in kompakte Bytes um und zurück.

Statische RE von WhatsApp Android, abgeglichen gegen **Cobalt**, eine Java-Reimplementierung des WhatsApp Web/Desktop-Clients (Package `stanza.binary`: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt zielt auf Web/Desktop ab; dieser Report ist die Android-APK. Tag-Bytes, die Kompressionsleiter, JID-Formen, Node-Layout und das Token-Dictionary sind **found** (Klassen unten zitiert) und über drei unabhängige Android-Builds erneut byte-identisch verifiziert. Keine Keys, Tokens, JIDs oder Dictionary-Inhalte werden hier vollständig reproduziert (siehe `info.md` Raw-Spec-Referenz im Brain für die vollständigen Arrays).

### 1.1 Kernkomponenten

| Rolle | 2.26.36.1-Klasse | 2.26.45.10-Klasse | 2.26.47.6-Klasse | Cobalt-Gegenstück |
|---|---|---|---|---|
| Decoder (Bytes → Baum) | `C261810k` | `LX/14D` | `LX/12t` | `StanzaReader` |
| Encoder (Baum → Bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `StanzaWriter` |
| Token-Dictionary-Tabellen | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `StanzaTokens` |
| Reverse-Lookup-Token-Map | `C41311m3` (Einträge `C41451mH`) | nicht neu lokalisiert (`unknown`) | nicht neu lokalisiert (`unknown`) | `StanzaTokens` Hash-Index |
| Intro-/Handshake-Header (trägt Dictionary-Version) | `C40361kE` (`.A04`) | nicht neu lokalisiert (`unknown`) | nicht neu lokalisiert (`unknown`) | n/a (Transport) |
| Dekodierte Node / Attribut-Typ | `C0PF` / `C0PD` | in diesem Durchgang nicht neu lokalisiert | in diesem Durchgang nicht neu lokalisiert | `Stanza` / `StanzaAttribute` |
| Decoder-Interface | n/a erfasst | `LX/14C` | `LX/12s` | n/a |
| Decoder-Platzhalter/Field-Holder | n/a erfasst | `LX/14B` | `LX/12q` | n/a |

Alle Rollen **found** per Smali-/Jadx-Lektüre bei jeder gelisteten Version, außer den beiden mit `unknown` markierten Zeilen (in den Durchgängen 2.26.45.10/2.26.47.6 nicht neu lokalisiert — nicht erforderlich, um das Wire-Format zu bestätigen, offen gelassen).

---

## 2. Frame-Flags-Byte (`found`)

Jeder kodierten Stanza geht ein 1-Byte-Flags-Header voraus, von Decoder/Encoder oben gelesen/geschrieben:

| Bitmaske | Bedeutung | Evidenz |
|---|---|---|
| **`& 2`** | Payload ist DEFLATE-komprimiert. Decoder inflated, wenn gesetzt (das Flags-Byte wird vor dem Inflate via `InflaterInputStream` erneut vorangestellt). | Decoder-Inflate-Branch; entspricht Cobalts `StanzaReader.COMPRESSION_FLAG = 2` |
| **`& 1`** | Fragmentierungs-Flag. Decoder wirft `"server to client stanza fragmentation not supported"`, wenn gesetzt. | Derselbe Literal-String wortwörtlich in der Decoder-Klasse bei allen drei geprüften Versionen (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`) |

Der Encoder schreibt auf dem ausgehenden Pfad immer `0x00` für dieses Byte (`DeflaterOutputStream` existiert für den komprimierten Pfad, wird aber vom Writer in keinem geprüften Build genutzt) — **Kompression ist in der Praxis nur eingehend**. Entspricht Cobalts `writeByte(0)`-Flags-Emission.

---

## 3. Tag-Bytes (`found`)

Das führende Byte jedes kodierten Werts wählt dessen Form. Mehrbyte-Integer sind **big-endian**. Byte-Werte, bestätigt identisch (hex, direkt aus Smali gelesen) über alle drei Builds: `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, sowie `0xec` als Start des `DICTIONARY_0..3`-Bereichs.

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
listSize    = readListSize(read())          // 0, oder 248 -> u8, oder 249 -> u16
tag         = read(); if tag == 2 -> null    // Stream-Ende-Marker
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
| 4 | UTF-8-Länge `< 128` und packbar: jedes Zeichen `[0-9]`/`-`/`.` | NIBBLE_8 (`255`) |
| 4b | UTF-8-Länge `< 128`, nicht Nibble-packbar, jedes Zeichen `[0-9A-F]` (Großbuchstaben) | HEX_8 (`251`) |
| 5 | Sonst: längenpräfixiertes UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, sonst) |

Gepackte Strings (NIBBLE_8/HEX_8) speichern zwei Zeichen pro Byte, High-Nibble zuerst. Das High-Bit (`0x80`) des Längenbytes markiert eine ungerade Zeichenanzahl, also `nibbleCount = byteCount*2 - oddBit`. Nibble-Alphabet (Write-Seite): `0-9`, `- = 10`, `. = 11`. Hex-Alphabet: `0-9`, `A-F = 10..15`.

---

## 6. JID-Kodierung (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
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

Entspricht Cobalts `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID`-Konstanten.

### 6.2 JID_INTEROP (`244`)

Setzt sich zu `"{integrator}-{user}:{device}@interop"` zusammen. Das abschließende Domain-Byte muss `0x00` sein — der Decoder wirft sonst `"invalid domain received for JID_INTEROP tuple"`.

---

## 7. Token-Dictionary — Version 3 (`found`)

Die Token-Tabellen (Single-Byte, `A00`-Äquivalent, 236 Einträge, Index 0 reserviert; Double-Byte, `A01`-Äquivalent, `String[4][256]`) sind das **v3**-Dictionary über alle drei geprüften Builds. Die Version reist als 4. Byte des Transport-Intro-Headers:

| Variante | Bytes | Dictionary-Versions-Byte |
|---|---|---|
| Multi-Device / Web | `"WA" 0x06 0x03` | `0x03` |
| Mobile | `"WA" 0x05 0x03` | `0x03` |

Entspricht Cobalts `StanzaTokens.DICTIONARY_VERSION = 3`. Die APK-Tabellen sind stichprobenhaft byte-identisch, in der Reihenfolge, mit Cobalts v3-`SINGLE_BYTE_TOKENS` und den vier `DICTIONARY_*_TOKENS`-Arrays (Cobalt nutzt `""` wo die APK `null` an Index 0 nutzt). Repräsentative Single-Byte-Tokens (Index = Wert): `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `80=pkmsg`, `84=ping`, `85=w:p`, `98=call`, `123=usync`. Die vollständigen 236 + 4×256 Arrays werden hier nicht reproduziert (siehe Brain-Raw-Spec).

Bei 2.26.45.10/2.26.47.6 nicht erneut verifiziert (`unknown`): Die Intro-Header-Klasse (`C40361kE` bei 2.26.36.1) wurde in keinem der beiden späteren Durchgänge neu lokalisiert, daher wurde das Dictionary-Versions-Byte selbst nicht erneut auf der Leitung über 2.26.36.1 hinaus bestätigt — nur die Struktur und die Seed-Werte der Token-*Tabellen* wurden es.

---

## 8. Build-übergreifende Verifikation (`found`)

Drei unabhängige statische RE-Durchgänge, jeweils eine direkte Smali-/Jadx-Lektüre gegen eine apktool-Dekodierung (kein voller APK-Jadx-Lauf, gemäß der Safety-Regel des Repos):

| Build | Methode | Ergebnis |
|---|---|---|
| 2.26.36.1 | Vollständige Jadx-Lektüre `java_src/` | Baseline-Herleitung: alles von §2–§7 oben |
| 2.26.45.10 | Direkte Smali-Lektüre (apktool-Dekodierung vorhanden; kein neuer voller Dekompile) | Byte-identisch zur Baseline. Nur obfuszierte Namen geändert |
| 2.26.47.6 | Direkte Smali-Lektüre (ein voller Jadx-Baum existiert für diesen Build unter `WA-APK-BETA/sources/`, nur für eine unabhängige Sibling-Vokabular-Prüfung genutzt — nicht für diesen Codec) | Byte-identisch zur Baseline und zu 2.26.45.10. Nur obfuszierte Namen geändert |

Keine Protokolländerung wurde über alle drei Builds gefunden: gleiche Tag-Bytes, gleiche 236-Einträge-Single-Byte-Token-Tabelle, gleiches `String[4][256]`-Double-Byte-Dictionary-Layout, gleicher Decoder-Fragmentierungs-Guard-String, gleiche Encoder-Branch-Logik für JID_INTEROP/AD_JID/JID_PAIR (der Encoder von 2.26.47.6 gated den JID_PAIR-Branch weiterhin auf `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, fällt sonst auf AD_JID zurück).

### 8.1 Churn der obfuszierten Namen (`found`, Ursache `inferred`)

Nur die Namen änderten sich zwischen den Builds, nicht Struktur oder Verhalten (der Churn selbst ist **found**; ihn der normalen Build-zu-Build-ProGuard/R8-Neuzuordnung zuzuschreiben, statt einer anderen Ursache, ist **inferred**):

| Rolle | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 |
|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` |
| Token-Dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` |
| Decoder-Interface | — | `LX/14C` | `LX/12s` |
| Decoder-Platzhalter-Holder | — | `LX/14B` | `LX/12q` |

Der interne Name des Encoders, `"frame-tree-node-writer"`, ist bereits bei der Baseline 2.26.36.1 **found** (nicht neu). Neu bei 2.26.47.6 ist das längere Diagnose-Literal, das darauf aufbaut: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, String-Literal; der kürzere Basisname geht diesem Build voraus, nur das neue `writeJid`-Fehlerpfad-Suffix wird hier neu bestätigt).

Der Zweiletter-/Kurztoken-Namensstil (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) unterscheidet sich stilistisch vom längeren `C#####xN`-Stil bei 2.26.36.1, was nahelegt, dass sich das Namensschema des Obfuskators selbst zwischen diesen Builds verschoben hat, nicht nur die Zuordnung (**inferred**, nicht unabhängig gegen eine Zwischenversion bestätigt).

---

## 9. Cobalt-(Web)- vs. Android-Abweichungen (geflaggt)

| # | Abweichung | Android (dieser Codec) | Cobalt (Web/Desktop) | Status |
|---|---|---|---|---|
| 1 | JID_INTEROP-Tag-Byte | **244** | 245 | `found` in der APK; `245` taucht nirgends im Android-Encoder-/Decoder-Pfad auf |
| 2 | JID_FB-Tag | Abwesend — kein dediziertes Facebook-/Messenger-JID-Tag | **246** | `found`; `245` und `246` fehlen beide im Android-Codec. Interop-/Hosted-Adressierung auf Android läuft über `244` (Interop) oder `247` (AD_JID mit Hosted-Domain) |
| 3 | Nibble-Alphabet-Slot 12 (Decode-Seite) | Mappt auf `':'` (`0x3A`) | Replacement-Character (`U+FFFD`) | `found`; beide Plattform-**Encoder** emittieren ausschließlich `10`/`11` (`-`/`.`), daher wird das nur relevant, wenn ein server-gesendeter Nibble-String mit `:` dekodiert wird |

Diese drei werden als **inferred** Plattform-/Versions-Divergenzen eingestuft (Cobalt trackt Web/Desktop; andere Drittclients dokumentieren `245`/`246` ebenfalls für ihre eigenen Ziele), nicht als Fehler in einer der beiden Implementierungen — für die Android-Leitung gelten die APK-Werte aus §3/§6. Ein endgültiger Web-vs.-Android-Abgleich würde einen Live-Capture auf jeder Plattform erfordern; keiner wurde durchgeführt (**unknown**, nichts **tested** in diesem Report — alle Analyse hier ist statisch).

---

## 10. Unknowns

| Punkt | Status | Hinweise |
|---|---|---|
| Reverse-Lookup-Token-Map-Klasse bei 2.26.45.10 / 2.26.47.6 | `unknown` | In keinem der beiden Durchgänge neu lokalisiert; nicht erforderlich, um das Wire-Format zu bestätigen |
| Intro-Header-Klasse (Dictionary-Versions-Träger) bei 2.26.45.10 / 2.26.47.6 | `unknown` | Nicht neu lokalisiert; das `0x03`-Dictionary-Versions-Byte ist daher nur bei 2.26.36.1 bestätigt, nicht erneut auf der Leitung bei den beiden späteren Builds bestätigt |
| Dekodierte Node-/Attribut-Typ-Klassen bei 2.26.45.10 / 2.26.47.6 | `unknown` | In diesem Durchgang nicht neu lokalisiert |
| Cobalt-vs.-Android-Divergenzen (§9), Live-Abgleich | `unknown` | Kein Traffic-/Wire-Capture wurde auf einer der beiden Plattformen durchgeführt; alle drei geflaggten Punkte sind rein statische Beobachtungen |
| Verschiebung des Obfuskator-Namensschemas (Kurztoken-Stil vs. langer `C#####xN`-Stil) | `inferred` | Beobachtet zwischen 2.26.36.1 und 2.26.45.10/47.6; nicht gegen einen Zwischenbuild bestätigt, daher ist nicht etabliert, ob die Verschiebung graduell war oder in einem einzigen Release erfolgte |
| Ob das `writeJid`-Fehlerpfad-Suffix (`"frame-tree-node-writer/writeJid/failed to write jid: "`) vor 2.26.47.6 existierte | `unknown` | Der Basisname `"frame-tree-node-writer"` ist bei 2.26.36.1 bestätigt; nur dieses längere Diagnose-Suffix wird bei 2.26.47.6 neu bestätigt, frühere Builds wurden nicht gezielt auf das Suffix gegrept |

---

## Evidenz

**found**: Decoder-, Encoder-, Token-Dictionary-Klassen, Tag-Bytes, Frame-Flags-Byte, Node-Layout, String-Kompressionsleiter, JID-Kodierungsformen und Dictionary-Version 3 — alle per Klassenname pro Build in §1 und §8 zitiert, abgeglichen gegen Cobalts `stanza.binary`-Package. Byte-Werte und Struktur sind über alle drei geprüften Builds identisch (2.26.36.1, 2.26.45.10, 2.26.47.6); nur obfuszierte Klassennamen ändern sich zwischen den Builds (**inferred**: normale Build-zu-Build-ProGuard/R8-Neuzuordnung). **inferred**: die drei Cobalt-vs.-Android-Abweichungen in §9 als Plattform-/Versions-Divergenzen statt als Fehler. **unknown**: Reverse-Lookup-Map- und Intro-Header-Klassen über 2.26.36.1 hinaus (§1.1, §10); Live-Abgleich der Cobalt-Abweichungen (§9, §10). Alle Analyse ist statisch (Jadx-/Smali-Lektüre); kein Traffic wurde auf irgendeinem Build mitgeschnitten oder abgefangen.

Querverweise: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (der Transport, der diese Bytes framt und verschlüsselt; auch die Quelle für Intro-Header/Dictionary-Version), [`WA_USYNC.md`](WA_USYNC.md) (ein Binär-IQ-Konsument dieses Codecs).
