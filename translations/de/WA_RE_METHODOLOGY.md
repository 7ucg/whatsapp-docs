<!-- src-sha1: ae34c169efbb118439caa717ddad061bb04ba698 -->
# WhatsApp RE-Methodik & Tools — Full RE Report
**Version:** 2.26.49.6 | **Datum:** 2026-12-10
**Umfang:** Die Static-Analysis-Pipeline und das Tooling hinter jedem Report in diesem Repo — APK-Unpack, Native-Library-(Superpack)-Extraktion, Wiederherstellung obfuskierter Namen, Protobuf-Schema-Rekonstruktion, Bulk-Native-Dekompilierung und Binary-Config/Crypto-Decoding

---

## 1. Übersicht

Jeder Report in diesem Repo entsteht aus derselben zugrundeliegenden Pipeline, die bei jeder neuen APK-Version erneut durchlaufen wird. Diese Seite dokumentiert diese Pipeline und die dahinterstehenden Tools, in der Reihenfolge, in der eine frische APK sie durchläuft. Alles davon ist **statisch**: nichts hier verbindet sich mit einem laufenden WhatsApp-Server, sendet eine Nachricht oder interceptet Traffic — konsistent mit dem "all analysis is static"-Hinweis jedes anderen Reports. Tools, die ein laufendes Gerät/Account benötigen (Frida-Instrumentierung, On-Device-Capture), werden auf dieser Seite bewusst **nicht** behandelt; sie sind eine separate, engere Kategorie, die für eine Handvoll spezifischer Findings genutzt wird, und liegen außerhalb des Scopes dieses Write-ups.

| # | Stufe | Tool | Ergebnis |
|---|---|---|---|
| 1 | APK-Unpack | `apktool` | smali, Resources, Manifest, native Libs (komprimiert) |
| 2 | Native-Library-Extraktion | Superpack-Emulation (§3) | die echten, bytegenauen `.so`-Dateien |
| 3 | Wiederherstellung obfuskierter Namen | `smali-deobfuscator` (§4) | Klassen-/Methoden-Namensmap |
| 4 | Rebuild der deobfuskierten APK | `wa-deobfuscate-apk` (§5) | eine APK, die in jadx/Ghidra lesbar aufgeht |
| 5 | Protobuf-Schema-Rekonstruktion | `proto-extractor` (§6) | eine einzelne `.proto` für das gesamte Wire-Format |
| 6 | Bulk-Native-Dekompilierung | `native-decompile` (§7) | C pro Funktion + wiederhergestellter Source für native Libs |
| 7 | Binary-Config-Decoding | `params-map-decoder` (§8) | AB-Props-/Feature-Flag-Tabellenstruktur |
| 8 | Crypto-/Encoding-Schemes | `wa-decrypt` (§9) | eine lauffähige Registry jedes wiederhergestellten Wire-/Device-Crypto-Schemes |

---

## 2. APK-Unpack

Standard-`apktool d <apk>`-Dekompilierung — smali, `res/`, `AndroidManifest.xml`, `assets/` und `lib/<abi>/` (native Libs, noch Superpack-komprimiert, siehe §3). Das ist der Ausgangspunkt für jedes Tool weiter unten; nichts hier ist neu, es muss nur vor allem anderen laufen.

---

## 3. Die nativen Libraries extrahieren (Superpack)

### 3.1 Das Problem

WhatsApps `lib/arm64-v8a/` liefert `libsuperpack.so` + einen `libs.so`-Payload aus, nicht direkt die echten nativen Libraries. `libsuperpack.so` ist ein Dekompressions-**Loader**: Metas „Superpack"-Scheme komprimiert die eigentlichen nativen Libraries in einen Custom-Container (`SUPERPACK_OB`, Magic `0x05ABAF0150C00100`), eingebettet in die `.data`-Section von `libs.so`, zur Laufzeit in den privaten Storage der App dekomprimiert. Ein einfacher `apktool`-Unpack sieht die dekomprimierten Originale nie — nur den Loader-Stub und das noch gepackte Archiv.

### 3.2 Device-basierte Extraktion (der historische Ansatz)

Der pragmatische Ansatz, den Third-Party-Tools nutzten, bevor es eine statische Methode gab: die APK auf einem Emulator oder gerooteten Gerät installieren, einmal starten, damit sie sich selbst dekomprimiert, und dann die jetzt unverpackten `.so`-Dateien per `adb pull` aus dem privaten Datenverzeichnis der App ziehen. Mehrere öffentliche Tools implementieren das (in diesem Repo nicht gepflegt, nur referenziert): `duperpack` (GitHub-Actions-Workflow, ~15 Min/Lauf, zweckgebaut für WhatsApp/Instagram/Messenger) und der `desuperpacking-meta-superpacked-apks`-Ansatz (reDroid-Emulator). `SUPERPACK-EXTRACTOR` versucht ein rein statisches Parsing des `.spo`-Containerformats, war beim letzten Check für arm64 aber unvollständig.

### 3.3 Device-freie Extraktion durch Emulation des Vendor-Decompressors (die tatsächlich genutzte Methode)

Statt Metas Kompressions-Codec zu reverse-engineeren, lässt dieses Repo Metas eigene `libsuperpack.so` (arm64) unter dem **Unicorn**-CPU-Emulator laufen und das Archiv selbst entpacken — kein Device, kein Frida, kein Android. Ergebnis: **84 von 84 Libraries bytegenau** (sha256-verifiziert gegen vom Device gezogene Ground Truth), zweimal unabhängig reproduziert.

**Eingaben** (nie committed — APK-Binaries sind proprietär und gitignored):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**Verwendung:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 Minuten auf einem CPU-Kern, Peak-Host-RSS ~0.3 GB, Output: 84 Dateien / 66 MB.

**Funktionsweise, kurz:** ein Host-seitiger ELF-Loader mappt die `LOAD`-Segmente von `libsuperpack.so` und wendet Relocations an; ein kleines Python-libc-Subset deckt die Imports ab (malloc-Familie, mem/str-Funktionen, anonymes `mmap`, TLS für den Stack-Protector-Canary); `pthread_create`/Mutex/Cond sind kooperativ implementiert (keine echten Threads, deterministisches Round-Robin); der Guest-Comparator von `qsort` läuft als winziger, handkompilierter stabiler Merge-Sort auf Guest-Seite (Unicorn kann `emu_start` nicht verschachteln, daher kann ein Guest-Callback nicht auf normalem Weg in Guest-Code zurückrufen). Der Vendor-Code wird dann einfach direkt aufgerufen: ein Driver-Registration-Call (normalerweise von `JNI_OnLoad` ausgeführt), dann `open(archive, "spo", …)`, um den gesamten Stream auf 4 emulierten Worker-Threads zu dekodieren, danach ein `next()`-Call pro Record, um jede Library auszugeben, deren eigener xxhash beim Herauskommen gegen den Index des Containers geprüft wird.

**Grenzen:** gebunden an die `libsuperpack.so` eines Builds (Funktions-Offsets sind pro Version hartcodiert); nur der `spo`/`so`-Pfad ist verdrahtet (file-backed Pfade sind es nicht); das ist Emulation der Vendor-Binary, kein dokumentierter Codec — es reproduziert den Output, ohne das Format zu erklären.

---

## 4. Obfuskierte Namen wiederherstellen

WhatsApp liefert Redex-obfuskierten Code aus: Klassen lauten `LX/C66432yA;`, Methoden `A00`, Felder `A0O`, mit entferntem `.source` und entferntem Kotlin-`@Metadata`. Was überlebt, ist das eigene Logging der App: viele Methoden loggen einen `"<RealClassName>/<realMethod> …"`-Tag, und dieser String sitzt genau in der Methode, die er benennt. `smali-deobfuscator` schürft diese Tags.

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

Versionsunabhängig (pro Build erneut ausgeführt); ein aktueller Lauf (2.26.38.10) mappte 17,328 von 103,064 Klassen und 1,608 Methoden. Nur Klassen/Methoden, die ihren eigenen Namen loggen, sind überhaupt wiederherstellbar — stark geloggte Infrastruktur-Klassen kommen fast vollständig benannt heraus, reine Daten-/Model-Klassen gar nicht. Obfuskierte IDs ändern sich mit jedem Build, daher muss eine gegebene `LX/…;` pro Version frisch nachgeschlagen werden, statt sie aus einem älteren Report wiederzuverwenden.

---

## 5. Eine deobfuskierte APK neu bauen

`wa-deobfuscate-apk` verarbeitet die Namensmap aus §4 und baut eine APK neu, in der jede mit Sicherheit wiederhergestellte Klasse in `Lcom/whatsapp/deob/<ReadableName>__<origLeaf>;` umbenannt wird (die ursprüngliche obfuskierte Leaf-ID bleibt im Namen erhalten, sodass es immer zurückverfolgbar ist) und jede Referenz darauf konsistent umgeschrieben wird. Methoden werden annotiert (`# >> method: <name>`-Kommentare), statt umbenannt zu werden, da das Umbenennen das Auflösen jeder virtuellen/vererbten Dispatch-Stelle erfordern würde, was sich nicht sicher automatisieren lässt.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

Das Ergebnis öffnet in jadx/JEB/Ghidra mit echten Klassennamen statt `LX/…;`-IDs. `--rebuild` nutzt `apktool b` + einen Wegwerf-Dev-Keystore + `zipalign`/`apksigner`; die native `lib/`-Schicht wird unverändert neu verpackt, bleibt also bytegleich.

---

## 6. Das Protobuf-Schema rekonstruieren

WhatsApps Wire-Messages sind protobuf-lite. Jede Message-Klasse kodiert ihr eigenes Schema in einem einzigen Call: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. Der Info-String ist ein protobuf-lite-`RawMessageInfo`-Stream (Field-Numbers, Wire-Types, oneof/hasbits-Layout); das parallele `Object[]` trägt die Feldnamen und die Klassenreferenzen für enum-/repeated-message-/oneof-/map-Felder. `proto-extractor` dekodiert beides und baut das vollständige Schema als eine einzige protoc-valide `.proto` (`proto2`) plus ein maschinenlesbares `schema.json` neu.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
```

Exakt wiederhergestellt: Field Number, Name, Wire Type, Label (optional/repeated), oneof-Gruppierung, Map-Key-/Value-Types, Enum-Werte. Nicht wiederherstellbar: Message-/Enum-**Typnamen** (die APK ist bis z. B. `C39321ha` obfuskiert) — der Field-Graph selbst ist trotzdem vollständig verlinkt und navigierbar. Das ist die Quelle jeder Proto-Field-Tabelle in den Reports dieses Repos.

---

## 7. Bulk-Native-Dekompilierung

`native-decompile` ist die Ghidra-Pipeline hinter dem wiederhergestellten Source und den Coverage-Zahlen von `WA_NATIVE_LIBS.md`. Inputs sind die 84 bytegenauen Libraries aus §3.

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` dekompiliert **jede** Funktion einer Library und schreibt den rohen C-Code plus einen Funktionsindex (Adresse, Name, Größe, Flags, Caller-Count, Callees, referenzierte Strings). `make_plan.py` gruppiert anschließend kleine Libraries als Ganzes und zerlegt große (jede Library über 2.5 MB rohem C wird auf ihre Exports plus eine Callee-Closure der Tiefe 3 reduziert, library-ähnliche Namen ausgeschlossen) in Jobs, die für einen Restoration-Pass passend dimensioniert sind. Roher Decompile-Output ist `found` (direkte Tool-Ausgabe); wiederhergestellte Namen/Kommentare sind `inferred`, außer die Confidence einer Funktion ist als HIGH markiert (begründet durch Strings, einen erkannten Algorithmus oder einen JNI-Namen) — nichts aus dieser Stufe ist runtime-`tested`. Siehe `WA_NATIVE_LIBS.md` §1 für die aktuelle Coverage pro Library.

---

## 8. Binäre Config-Tabellen decodieren

WhatsApp liefert `assets/params_map_v4_u{1,2,4,6}.txt` aus — trotz der `.txt`-Endung sind das **kein Text und nicht verschlüsselt**: eine Little-Endian-Binärmap von Parameter-ID → Storage-Slot, geshardet nach Value-Width. `params-map-decoder` parst und validiert die Struktur.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Gibt den Header aus (Magic-Check, Version, Param-Count, Content-Hash, Metadata-Shorts) und die dekodierten Entries (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). Das stellt nur das *Layout* der Tabelle wieder her — die tatsächlichen Default-Werte liegen anderswo im Mobileconfig-Blob, und die genaue Bedeutung der Metadata-Shorts des Headers sowie des Offset-Pair-Lookups ist `unknown`.

---

## 9. Crypto-/Encoding-Scheme-Toolkit

`wa-decrypt` ist eine versionsbewusste Registry jedes von diesem Repo wiederhergestellten WhatsApp-Wire-/Device-Encryption- oder -Encoding-Schemes, jedes verankert in einem spezifischen Evidence-Pfad, mit einem Python-Core (CLI + Library) und einem JS-Port für Client-/Baileys-Nutzung. Ein Scheme wird erst als `implemented` ausgeliefert, sobald es lauffähig und tested ist; Schemes mit ungeklärten Parametern werden als `partial` oder `stub` ausgeliefert, statt ein Ergebnis zu fabrizieren.

| Scheme | Kategorie | Status | Was es macht |
|---|---|---|---|
| `pwd_wa11` | wire | implemented | `#PWD_WA:11` 2FA-Passwort: RSA-PKCS1/OAEP-umschlossenes AES-256-GCM |
| `message_secret` | wire | implemented | Edit-/Reaction-/Poll-Message-Secret-Bind: HKDF-SHA256 → AES-256-GCM |
| `media_enc` | wire | implemented | Media-`.enc`: mediaKey → HKDF → AES-256-CBC + trunkiertes HMAC |
| `acs_token` | device | implemented | On-Device `acs_token_WA_*.xml` decodieren |
| `crypt15` | device | partial | `.crypt15`-Backup: HKDF(rootKey) → AES-256-GCM über zlib(sqlite); braucht den Backup-Key |
| `call_keys` | wire | partial | Call/SRTP-HKDF-SHA256-Chain |
| `waffle_token` | wire | stub | WASafe-Integrity-Token-Envelope; KDF/Payload noch unknown |
| `opaque` | wire | stub | OPAQUE-Passwort-Login; KE1/KE2/KE3-Layouts noch offen |

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

Im Toolkit sind keine echten WhatsApp-Keys, Tokens oder Passwörter gespeichert — nur die Scheme-Logik. Siehe den jeweiligen Baileys-Abschnitt jedes Reports für dieselben Konstruktionen, angewendet auf einen spezifischen Message-Typ.

---

## 10. Engere, themenspezifische Extraktionsskripte

Einmalige Skripte, die einen einzelnen Report oder Audit gespeist haben, statt die allgemeine Pipeline oben:

| Script | Extrahiert | Speist |
|---|---|---|
| `ab-props-android-extraction` | Feature-Flag/AB-Prop-Defaults aus smali-Tabellen + Stable-ID-Registry + MobileConfig-Call-Sites | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | `WamDaily`-Numeric-ID ↔ Falco-Name-Field-Katalog | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse-Schema | `WA_META_AI.md` |
| `protocol-message-audit` | `ProtocolMessage`-Field-/Behavior-Validierung | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | Message-Stanza-Child-Node-/Attribute-Handler-Inventar | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | `wa.me`/`api.whatsapp.com`-Literal-zu-Call-Site-Tracing | Deep-Link-Coverage-Checks über alle Reports |
| `build-ai-index` | Der eigene Machine-Index dieses Repos (keine WhatsApp-Daten) | `AI_INDEX.json`/`INDEX.md` für das Brain selbst |
| `dav1d-fuzzing` | Coverage-Fuzzing-Harness für den AV1-Decoder auf dem Incoming-Media-Pfad | `WA_MEDIA_UPLOAD.md` §15 |

---

## 11. Außerhalb des Scopes dieser Seite

Das Brain dieses Repos hält außerdem eine kleinere Menge **Runtime**-Tools — Frida-basierte Stanza-Logger, Feature-Flag-Toggler und einen Name-Recovery-Pass, der sich in eine laufende App auf einem gerooteten Testgerät hookt — genutzt für eine Handvoll spezifischer Findings an anderer Stelle in diesen Reports (immer inline als solche offengelegt, nie als statisch dargestellt). Sie werden hier bewusst nicht dokumentiert: diese Seite deckt die offline, wiederholbare Pipeline ab, die den Großteil der Evidence dieses Repos erzeugt hat, konsistent mit dem "all analysis is static"-Hinweis auf jedem anderen Report.

---

## Wartung

Diese Seite fasst das im `Tools/`-Verzeichnis des Brains dokumentierte Tooling zusammen. Aktualisieren, wenn sich Nutzung oder Ergebnisse eines Tools wesentlich ändern, oder wenn eine neue Pipeline-Stufe hinzukommt.
</content>
</invoke>
