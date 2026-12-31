<!-- src-sha1: 7be10564e9c7215ad9434cc0334684f6dea71da2 -->
# WhatsApp RE-Methodik & Tools — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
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
| 9 | Orchestrierung pro Version + Registrierung | `wa-reconstruct`, `build-ai-index` (§11) | ein wiederaufnehmbarer Lauf pro Build, danach Neuaufbau des maschinenlesbaren Index |

§12 ist der vollständige Katalog des `Tools/`-Verzeichnisses des Research archive (Name, Zweck, Usage-Einzeiler); §11 ist das Runbook pro Build. Die Tiers folgen der `IMPORTANT.md` des Research archive: `found` (direkte Tool-Ausgabe), `tested` (gegen Ground Truth ausgeführt), `inferred`, `unknown`.

---

## 2. APK-Unpack

Standard-`apktool d <apk>`-Dekompilierung — smali, `res/`, `AndroidManifest.xml`, `assets/` und `lib/<abi>/` (native Libs, noch Superpack-komprimiert, siehe §3). Das ist der Ausgangspunkt für jedes Tool weiter unten; nichts hier ist neu, es muss nur vor allem anderen laufen.

**Memory-Safety-Regel (Research archive-Guide, 2.26.45.10 / `found` als operativer Vorfall, kein Tool-Ergebnis):** niemals eine Full-APK-`jadx`-Java-Dekompilierung ausführen. Ein vollständiger Lauf über ~85k Klassen bei einem Build dieser Größe hat die Analysemaschine schon einmal zum Absturz/Reboot gebracht. Die Regel kennt keine Ausnahme:

| Bedarf | Vorgehen | Warum |
|---|---|---|
| Resources, Manifest, gesamtes smali | `apktool d` (volles Decode, nicht `--no-res`) | nicht JVM-lastig; 120k+ smali-Dateien aus einer 170-MB-APK wurden ohne Speicherprobleme dekodiert |
| Java-Semantik über smali hinaus | **eine** `classesN.dex` extrahieren (`unzip -j <apk> classesN.dex`) und den `bin/jadx`-Wrapper nur auf diese Datei laufen lassen | das `Main-Class` im Manifest von `jadx-*-all.jar` ist `jadx.gui.JadxGUI`, daher startet `java -jar` die GUI; den Wrapper nutzen |
| Eine einzelne Klasse | ihr `.smali` in ein Scratch-Verzeichnis ziehen, mit `smali.jar` zu einer eigenständigen Ein-Klassen-dex neu assemblieren, jadx darauf laufen lassen | unter einer Sekunde und speichertrivial; genutzt für die `WamDaily`-Holder-Klasse |
| Jeder Dekompilierschritt | `free -h` davor und danach prüfen | |
| `apktool: command not found` in einer nicht-interaktiven Shell | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | der Wrapper liegt nicht immer im `PATH` |

**Den dekodierten Baum validieren, bevor man der Ausgabe eines Tools traut:** das Ziel muss eine `AndroidManifest.xml` auf oberster Ebene enthalten (`package=` prüfen) plus `smali`, `smali_classes2`, ... ein Verzeichnis pro DEX. Wird ein Tool auf einen Gradle-/Android-Studio-Projektordner (`app/src/main/...`) statt auf eine echte `apktool`-Ausgabe gerichtet, entstehen stillschweigend leere/null-Ergebnisse statt eines Fehlers. Seit dem 2.27.2.2-Refresh hält das Research archive seine Read-only-Bäume unter `WA-APK-BETA/<version>/apktool-base` (Consumer) und `WA-APK-BETA/<version>-business/apktool-base`.

---

## 3. Die nativen Libraries extrahieren (Superpack)

### 3.1 Das Problem

WhatsApps `lib/arm64-v8a/` liefert `libsuperpack.so` + einen `libs.so`-Payload aus, nicht direkt die echten nativen Libraries. `libsuperpack.so` ist ein Dekompressions-**Loader**: Metas „Superpack"-Scheme komprimiert die eigentlichen nativen Libraries in einen Custom-Container (`SUPERPACK_OB`, Magic `0x05ABAF0150C00100`), eingebettet in die `.data`-Section von `libs.so`, zur Laufzeit in den privaten Storage der App dekomprimiert. Ein einfacher `apktool`-Unpack sieht die dekomprimierten Originale nie — nur den Loader-Stub und das noch gepackte Archiv.

### 3.2 Device-basierte Extraktion (der historische Ansatz)

Der pragmatische Ansatz, den Third-Party-Tools nutzten, bevor es eine statische Methode gab: die APK auf einem Emulator oder gerooteten Gerät installieren, einmal starten, damit sie sich selbst dekomprimiert, und dann die jetzt unverpackten `.so`-Dateien per `adb pull` aus dem privaten Datenverzeichnis der App ziehen. Mehrere öffentliche Tools implementieren das (in diesem Repo nicht gepflegt, nur referenziert): `duperpack` (GitHub-Actions-Workflow, ~15 Min/Lauf, zweckgebaut für WhatsApp/Instagram/Messenger) und der `desuperpacking-meta-superpacked-apks`-Ansatz (reDroid-Emulator). `SUPERPACK-EXTRACTOR` versucht ein rein statisches Parsing des `.spo`-Containerformats, war beim letzten Check für arm64 aber unvollständig.

### 3.3 Device-freie Extraktion durch Emulation des Vendor-Decompressors (die tatsächlich genutzte Methode)

Statt Metas Kompressions-Codec zu reverse-engineeren, lässt dieses Repo Metas eigene `libsuperpack.so` (arm64) unter dem **Unicorn**-CPU-Emulator laufen und das Archiv selbst entpacken — kein Device, kein Frida, kein Android. Ergebnis (2.26.49.6): **84 von 84 Libraries bytegenau** (sha256-verifiziert gegen vom Device gezogene Ground Truth), zweimal unabhängig reproduziert. Auf 2.27.2.2 liefert dasselbe unveränderte `spemu.py` **89 Libraries** (2.27.2.2, siehe 3.4).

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
~2.5 Minuten auf einem CPU-Kern, Peak-Host-RSS ~0.3 GB, Output: 84 Dateien / 66 MB (Zahlen von 2.26.49.6; Zeit und Größe des 2.27.2.2-Laufs wurden nicht festgehalten).

**Funktionsweise, kurz:** ein Host-seitiger ELF-Loader mappt die `LOAD`-Segmente von `libsuperpack.so` und wendet Relocations an; ein kleines Python-libc-Subset deckt die Imports ab (malloc-Familie, mem/str-Funktionen, anonymes `mmap`, TLS für den Stack-Protector-Canary); `pthread_create`/Mutex/Cond sind kooperativ implementiert (keine echten Threads, deterministisches Round-Robin); der Guest-Comparator von `qsort` läuft als winziger, handkompilierter stabiler Merge-Sort auf Guest-Seite (Unicorn kann `emu_start` nicht verschachteln, daher kann ein Guest-Callback nicht auf normalem Weg in Guest-Code zurückrufen). Der Vendor-Code wird dann einfach direkt aufgerufen: ein Driver-Registration-Call (normalerweise von `JNI_OnLoad` ausgeführt), dann `open(archive, "spo", …)`, um den gesamten Stream auf 4 emulierten Worker-Threads zu dekodieren, danach ein `next()`-Call pro Record, um jede Library auszugeben, deren eigener xxhash beim Herauskommen gegen den Index des Containers geprüft wird.

**Grenzen:** gebunden an die `libsuperpack.so` eines Builds (Funktions-Offsets sind pro Version hartcodiert; die hartcodierten Offsets funktionierten auf 2.27.2.2 unverändert weiter, siehe 3.4); nur der `spo`/`so`-Pfad ist verdrahtet (file-backed Pfade sind es nicht); das ist Emulation der Vendor-Binary, kein dokumentierter Codec — es reproduziert den Output, ohne das Format zu erklären. Der Research archive-Guide 2.26.45.10 führte „bytegenaue statische Extraktion des Superpack-Containers“ als offenes Problem (nur ein vom Device erfasstes `.spo` lieferte Größen im `found`-Tier, ein rein statischer Index konnte die Dateigrenzen pro Datei nicht wiederherstellen); die Emulationsroute oben schließt das für die Extraktion selbst (2.26.49.6 `tested` gegen Device-Ground-Truth), während Codec/Header-Layout des Containers selbst weiterhin ungeklärt sind (`unknown`). Der statische Index-Diff (`Tools/superpack-extraction/extract_libs_so_archive.py`, ohne Device) bleibt der günstige Weg, Containergröße und Index zweier Builds vor einem vollen Emulationslauf zu vergleichen.

### 3.4 Erneuter Lauf auf 2.27.2.2 (2.27.2.2)

| Item | 2.26.49.6 | 2.27.2.2 (consumer) | Tier |
|---|---|---|---|
| `libs.so` `.data` (= Archiv) Offset / Größe | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B); `libs.so` hat 15,474,904 B | found (`readelf -S`) |
| Größe `libsuperpack.so` | 220,920 B | 220,920 B (sha256 `fe24d809…`; der Business-Build hat denselben Hash) | found |
| Entpackte Records / Libraries | 84 | **89** (`spemu.py` unverändert, Exit 0, Vendor-xxhash-Check pro Record aktiv) | found |
| Verifikation | sha256 vs. vom Device gezogene Libs | keine Device-Ground-Truth für diesen Build: nur der eigene xxhash-Check des Vendors, kein sha256-Vergleich | found (Methode), nicht `tested` |

Gegenüber 2.26.49.6 verzeichnet das Research archive 63 geänderte, 20 byte-identische, 6 neue (`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`) und 1 entfernte (`libwa_sandboxed_gifimage`). Die ELF-Fakten pro Lib (Größe, sha256, Exports, NEEDED, Build-ID, Status gegenüber alt) stammen aus `Tools/native-decompile/lib_facts.py` in `native-libs/research/2.27.2.2/facts.json`. Ob sich das Header-/Index-Layout von `libs.so` über die Section-Größe hinaus geändert hat, wurde nicht per Diff geprüft.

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

Versionsunabhängig (pro Build erneut ausgeführt); der letzte im Research archive verzeichnete Lauf ist auf 2.26.38.10 (unter `Tools/smali-deobfuscator/research/` existiert keine 2.27.2.2-Namensmap), er mappte 17,328 von 103,064 Klassen und 1,608 Methoden. Nur Klassen/Methoden, die ihren eigenen Namen loggen, sind überhaupt wiederherstellbar — stark geloggte Infrastruktur-Klassen kommen fast vollständig benannt heraus, reine Daten-/Model-Klassen gar nicht. Obfuskierte IDs ändern sich mit jedem Build, daher muss eine gegebene `LX/…;` pro Version frisch nachgeschlagen werden, statt sie aus einem älteren Report wiederzuverwenden.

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
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

Exakt wiederhergestellt: Field Number, Name, Wire Type, Label (optional/repeated), oneof-Gruppierung, Map-Key-/Value-Types, Enum-Werte. Nicht allein aus der APK wiederherstellbar: Message-/Enum-**Typnamen** (die APK ist bis z. B. `C39321ha` obfuskiert) — der Field-Graph selbst ist trotzdem vollständig verlinkt und navigierbar. `deobfuscate.py` bildet einen Teil davon auf echte Namen zurück ab, indem es Fingerprints aus Feldnamen/-nummern gegen Cobalts mitgeliefertes WhatsApp-Web-`.proto` abgleicht (nur gematchte Typen; der Rest behält seine obfuskierte ID; inferred durch strukturellen Match, sofern die Feldnamen-Signatur nicht exakt ist). Das ist die Quelle jeder Proto-Field-Tabelle in den Reports dieses Repos.

**2.27.2.2 (found, statisch):** der `extract_from_smali.sh`-Lauf auf der Consumer-`base.apk` ergibt **1102 Messages / 256 Enums**, `protoc` OK (2.26.49.6: 1087 / 248); Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). `deobfuscate.py` bildete auf dem Consumer-Build 459 Messages + 150 Enums auf echte Namen ab. `diff_versions.py` matcht Klassen über eine namensunabhängige Signatur (Field Number, Type Kind, Label), weil Klassennamen pro Build rotieren: gegenüber 2.26.49.6 1046 identisch, 37 geändert (Ähnlichkeit >= 0.6), 16 ohne Match (neu oder stark verändert); Business 924 / 30 / 15. Ein Map-typisiertes Feld erscheint als „changed“, wenn sich der Key-/Value-Type-Kind der Map in der Normalisierung des Extractors geändert hat — vor dem Urteil „Wire-Änderung“ also die Zeile prüfen. Die Full-jadx-Läufe hinter den Research-Verzeichnissen bis 2.26.48.10 verlieren etwa 390 von ~1075 Protobuf-Klassen und sind unvollständig; die Smali-Route ist seit 2.26.49.6 die Referenz.

---

## 7. Bulk-Native-Dekompilierung

`native-decompile` ist die Ghidra-Pipeline hinter dem wiederhergestellten Source und den Coverage-Zahlen von `WA_NATIVE_LIBS.md`. Inputs sind die bytegenauen Libraries aus §3 (84 für 2.26.49.6; 89 für 2.27.2.2 (2.27.2.2), alle 89 Ghidra-gedumpt).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` dekompiliert **jede** Funktion einer Library und schreibt den rohen C-Code plus einen Funktionsindex (Adresse, Name, Größe, Flags, Caller-Count, Callees, referenzierte Strings). `make_plan.py` gruppiert anschließend kleine Libraries als Ganzes und zerlegt große (jede Library über 2.5 MB rohem C wird auf ihre Exports plus eine Callee-Closure der Tiefe 3 reduziert, library-ähnliche Namen ausgeschlossen) in Jobs, die für einen Restoration-Pass passend dimensioniert sind. Roher Decompile-Output ist `found` (direkte Tool-Ausgabe); wiederhergestellte Namen/Kommentare sind `inferred`, außer die Confidence einer Funktion ist als HIGH markiert (begründet durch Strings, einen erkannten Algorithmus oder einen JNI-Namen) — nichts aus dieser Stufe ist runtime-`tested`. Siehe `WA_NATIVE_LIBS.md` §1 für die aktuelle Coverage pro Library.

### 7.1 Ergänzungen in 2.27.2.2 (2.27.2.2)

| Item | Fakt | Tier |
|---|---|---|
| Ghidra / JDK | der 2.27.2.2-Dump lief auf Ghidra 12.2 mit Temurin JDK 25 (laut `ghidra.log` pro Lib); `run_one.sh` nutzt weiterhin standardmäßig Ghidra 12.1.3 / JDK 21, sofern nicht `GHIDRA_INSTALL_DIR` / `JAVA_HOME` gesetzt sind; `maxmem` wird als `GHIDRA_HEADLESS_MAXMEM` (und `MAXMEM`) übergeben | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | ELF-Fakten pro Lib + Status gegenüber den Fakten des alten Builds | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | Funktions-Delta über Builds; `FUN_<addr>`-Namen wandern, daher werden Funktionen über einen namensunabhängigen Fingerprint (Größe, sortierte Callee-Namen, referenzierte Strings) gematcht, exportierte/JNI-Namen über den Namen | found (Tool); das Matching ist heuristisch, winzige hinzugefügte/entfernte Zeilen sind größtenteils PLT-Thunk-Rauschen |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | pro geänderter Lib: Delta-JSON + roher C-Code der hinzugefügten Funktionen (größte/string-haltige zuerst, gedeckelt), sodass ein Reviewer das Delta liest statt die ganze Lib | found |
| Ergebnis vs. 2.26.49.6 | die meisten geänderten Libs sind reine Rebuilds (gleiche Funktionen, andere Bytes: inferred aus Fingerprint-Matching); `libwasafe.so` ist die substanzielle Änderung (12,960 -> 21,608 B; `WASafeSignalsPrepare` ist kein Stub mehr) | found (Größen), inferred (reine Rebuilds) |
| Restored Source | `native-libs/<lib>/src/` ist weiterhin der Stand von 2.26.49.6; nicht auf 2.27.2.2 portiert | found |
| `Tools/native-decompile/workflows/` | Orchestrierungs-Skripte des Refreshs (`native_libs_2_27_2_2.js`, `proto_delta_2_27_2_2.js`, `refresh_docs_2_27_2_2.js`, `restore_full.js`, `dev_beta_features.js`) | found |


---

## 8. Binäre Config-Tabellen decodieren

WhatsApp liefert `assets/params_map_v4_u{1,2,4,6}.txt` aus (geändert in 2.27.2.2: zusätzlich wird ein fünfter Shard `params_map_v4_u12.txt` ausgeliefert, siehe unten) — trotz der `.txt`-Endung sind das **kein Text und nicht verschlüsselt**: eine Little-Endian-Binärmap von Parameter-ID → Storage-Slot, geshardet nach Value-Width. `params-map-decoder` parst und validiert die Struktur.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Gibt den Header aus (Magic-Check, Version, Param-Count, Content-Hash, Metadata-Shorts) und die dekodierten Entries (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). Auf 2.27.2.2 (found) meldet der Decoder `VALID` für alle fünf Dateien (u1 684 Entries, u2 23,988, u4 79, u6 33, u12 11); Consumer- und Business-Assets sind laut Research archive byte-identisch. Das Suffix `u{N}` ist möglicherweise eine MobileConfigUnitType-ID statt einer Value-Width (inferred, Research archive `Etc/params-map-format.md`); ob u12 in 2.26.49.6 existierte, ist unbekannt. Das stellt nur das *Layout* der Tabelle wieder her — die tatsächlichen Default-Werte liegen anderswo im Mobileconfig-Blob, und die genaue Bedeutung der Metadata-Shorts des Headers sowie des Offset-Pair-Lookups ist `unknown`.

---

## 9. Crypto-/Encoding-Scheme-Toolkit

`wa-decrypt` ist eine versionsbewusste Registry jedes von diesem Repo wiederhergestellten WhatsApp-Wire-/Device-Encryption- oder -Encoding-Schemes, jedes verankert in einem spezifischen Evidence-Pfad, mit einem Python-Core (CLI + Library) und einem JS-Port für Client-/Baileys-Nutzung. Ein Scheme wird erst als `implemented` ausgeliefert, sobald es lauffähig und tested ist; Schemes mit ungeklärten Parametern werden als `partial` oder `stub` ausgeliefert, statt ein Ergebnis zu fabrizieren.

| Scheme | Kategorie | Status | Braucht | Was es macht |
|---|---|---|---|---|
| `pwd_wa11` | wire | implemented | den RSA-Public-Key des Servers | `#PWD_WA:11` 2FA-Passwort: RSA-PKCS1/OAEP-umschlossenes AES-256-GCM; baut/entschlüsselt den Blob |
| `message_secret` | wire | implemented | 32 B Message-Secret + ursprüngliche Message-ID + IV, aus einer erfassten Stanza/einem Ciphertext | Edit-/Reaction-/Poll-Vote-Message-Secret-Bind: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | wire | implemented | den 32-B-Media-Key, der mit der Message ausgeliefert wird | Media-`.enc`: mediaKey -> HKDF -> AES-256-CBC + trunkiertes HMAC |
| `acs_token` | device | implemented | die On-Device-Datei `acs_token_WA_*.xml` | **Decodiert** (ein Token, kein Ciphertext) das Account-Switcher-/Companion-Token |
| `crypt15` | device | partial | den 64-stelligen Backup-Key des Nutzers | `.crypt15`-Backup: HKDF(rootKey) -> AES-256-GCM über zlib(sqlite); der Header-Offset variiert pro Datei, vor der Annahme eines festen Offsets prüfen |
| `call_keys` | wire | partial | nichts | Call/SRTP-HKDF-SHA256-Chain; dokumentiert, nicht unabhängig gegen die Android-Natives eines bestimmten Builds neu verifiziert |
| `waffle_token` | wire | stub | native-seitige Beobachtung (Runtime, hier außerhalb des Scopes) | WASafe-Integrity-Token-Envelope; KDF-/Payload-Layout nicht wiederhergestellt |
| `opaque` | wire | stub | native-seitige Beobachtung (Runtime, hier außerhalb des Scopes) | OPAQUE-Passwort-Login; KE1/KE2/KE3-Layouts noch offen |

**Versionsauflösung:** jedes Scheme deklariert den Build, für den es bekannt ist, und löst Parameter nach dem Prinzip neuester-`<=`-angefragter auf, sodass ein neuerer Build mit den zuletzt bekannten Parametern eines Schemes weiterläuft, bis jemand einen Versionseintrag hinzufügt. Findet ein Refresh eine Scheme-relevante Änderung (ein neues KDF-Label, ein geänderter Envelope-Magic), einen neuen Versionseintrag unter `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` anlegen, statt den alten zu überschreiben; die Registry erhält so die Korrektheit alter Versionen. Der Pass 2.26.45.10 fand keine Scheme-relevante Änderung (Binary-Node-Codec und Superpack-Container kamen byte-identisch zurück), und die meisten Schemes sind im Research archive auf 2.26.35.x / 2.26.36.1 gepinnt (`found`, Registry-Pins; nicht pro Build neu hergeleitet). `list --detect <apktool_dir>` meldet, welche Schemes für einen dekodierten Baum gelten.

**Harte Regel:** niemals ein entschlüsseltes Ergebnis für ein `stub`-/`partial`-Scheme fabrizieren, dem die benötigte Eingabe fehlt. Die CLI/Library verweigern das by design; alles darauf Aufgebaute muss das beibehalten. `waffle_token` und `opaque` lassen sich allein aus statischer APK-Analyse nicht entschlüsseln.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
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
| `dav1d-fuzzing` | Coverage-Fuzzing-Harness für den AV1-Decoder auf dem Incoming-Media-Pfad | `WA_MEDIA_UPLOAD.md` §15 |

**Versionsgepinnte Skripte (Research archive-Guide, 2.26.45.10, `found`):** `message-context-info-audit/audit.mjs` hartcodiert Anker-Klassennamen aus der Ära 2.26.35.8 (`MessageContextInfo`, `BotMetadata`) und braucht einen lokalen Baileys-Checkout (`WAProto/WAProto.proto` + `protobufjs`) plus einen vollen jadx-`sources/X`-Baum, der `_FIELD_NUMBER`-Konstanten bereitstellt. `message-stanza-extension-extraction` hartcodiert den Handler-Interface-Namen und eine feste Menge pro Build wechselnder ProGuard-Accessor-Methodennamen, die es im dekompilierten Java (nicht smali) greppt; R8 poolt diese Bezeichner mit jedem Release neu, und das Tool braucht den neuen Namen des Interfaces, bevor es Implementierer finden kann. Beides ist kein Quick-Fix (Konstanten umzubenennen reicht nicht; die fehlenden Inputs sind strukturell), und beide brauchen eine Dekompilierung, die breiter als eine Einzelklasse ist und die die Regel aus §2 pauschal verbietet. Ihre letzten verifizierten Inputs sind 2.26.35.8; nicht annehmen, dass sie auf einem späteren Build laufen.

---

## 11. Runbook pro Version

Die Reihenfolge, der das Research archive für einen neuen Build folgt (Consumer `com.whatsapp` und Business `com.whatsapp.w4b`). Alle Befehle sind im Research archive repo-relativ; die Pfade unten sind Beispiele.

| Schritt | Aktion | Tool / Befehl | Output |
|---|---|---|---|
| 1 | Beide APKs vollständig dekodieren | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + Manifest |
| 2 | Strukturelle Rekonstruktion, 9 Stufen: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (gitignored) |
| 3 | Extraktion pro Dimension gegen den dekodierten Baum | siehe Liste unten | `research/<version>/`-Verzeichnisse neben jedem Topic |
| 4 | Decrypt-Capability-Check | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | welche Schemes gelten |
| 5 | Die Findings registrieren | `python3 Tools/build-ai-index/build_index.py`, auch mit `--check` (muss mit 0 enden) | `INDEX.md`, `AI_INDEX.json` |

**`wa-reconstruct`** ist die kanonische, wiederaufnehmbare Pipeline pro Version. Sie verlangt das `apktool`-dekodierte Verzeichnis, nicht die rohe `.apk` oder einen Gradle-Ordner. Jede Stufe schreibt einen `.STAGE.done`-Marker unter `out/<version>/`; für einen sauberen Neulauf das gesamte Output-Verzeichnis löschen (nicht einzelne Marker). Flags: `--dry-run`, `--force`, `--java-depth {names,decompile,full}` (Default `names`, nur smali und sicher), `--native-depth {exports,functions,full}` (Default `exports`). Ehrlicher Scope (`inferred`/`unknown` bleiben markiert): „deobfuscate“ heißt lesbar umbenannter Code nur dort, wo Evidence existiert (smali-Self-Log-Tags, das Cobalt-Proto-Wörterbuch, Protobuf-Metadaten, nie obfuskierte Deskriptoren), und originaler Kotlin-Source round-trippt nicht; „decrypt everything“ heißt das Decodieren der Artefakte, die gar nicht verschlüsselt sind (Superpack-`libs.so`, `params_map_v4`, persistierte IDs, Manifest/Resources), während key-gesicherte Daten (Message-Secret, Backup, OPAQUE, WAFFLE) einen Capture-Plan bekommen und nie fabrizierten Klartext; nativer „Source“ ist Ghidra-/Hopper-Pseudo-C plus wiederhergestellte Grenzen, Strings, Xrefs und eine JNI-Binding-Map, wobei Rust-Natives kaum lesbar sind (`unknown`). Voraussetzungen: Python >= 3.10, `protoc`, binutils; die Ghidra-/JADX-Engines sind optional (das Tool fällt auf binutils plus die Repo-Tools zurück).

**Dimensionen von Schritt 3** (jeweils gegen die zuletzt analysierte Baseline gediffed; ein `inferred`-Match, z. B. eine nur über die Feldanzahl gematchte Klasse, wird ohne eindeutigen identifizierenden String nicht zu `found` hochgestuft):

| Dimension | Tool | Output-Verzeichnis |
|---|---|---|
| Proto-Schema | `proto-extractor` + `deobfuscate.py` gegen das mitgelieferte Cobalt-`.proto` (§6) | `Tools/proto-extractor/research/<ver>/` |
| GraphQL/MEX/www-Ops | jeden Katalog `assets/*_client_persist_ids.json` diffen, geschlüsselt auf `operation_name`, alte vs. neue `doc_id` | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` über extrahierte DEX | `Messages/richResponseMessage/research/<ver>/` |
| Binary-Node-(XMPP-Stanza)-Codec | gezielte smali-Reads der Decoder-/Encoder-/Token-Dictionary-Klassen, per Tag-Byte-Konstanten gegreppt, nicht über alte obfuskierte Namen | `Protocols/binary-node-encoding/research/<ver>/` |
| Native Libs / Superpack | statischer Index-Diff von `superpack-extraction` oder die Unicorn-Emulation (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| WAM-Telemetrie | den `WamDaily`-Holder finden (`grep -rl "wam_daily" smali*`), Einzelklassen-Dekompilierung (§2), dann `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

Der Guide des Research archive wurde für Consumer 2.26.45.10 / Business 2.26.45.7 geschrieben und ist eine Methodik-Seite (das Wie), getrennt von den Seiten „was wurde gefunden“ pro Version. Der Refresh 2.27.2.2 wurde von den Orchestrierungs-Skripten unter `Tools/native-decompile/workflows/` getrieben (§7.1); `wa-reconstruct` wurde im Rahmen dieses Write-ups nicht auf 2.27.2.2 erneut ausgeführt (nicht verifiziert).

---

## 12. Tool-Katalog (`Tools/`)

Das Research archive zählt 28 deterministische Tools; im geprüften Baum existieren 26 Verzeichnisse unter `Tools/` auf der Platte (die Differenz wurde nicht aufgelöst). Detaillierte Nutzung der Pipeline-Tools steht in §3-§9; diese Tabelle ist der gesamte Katalog. Die Evidence pro Tool ist sein eigenes Output-Tier, nie gegen einen Live-Server `tested`.

| Tool | Zweck | Usage-Einzeiler | Detail |
|---|---|---|---|
| `wa-reconstruct` | wiederaufnehmbare Pipeline pro Version: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | device-freie Extraktion der Superpack-Native-Libs: Unicorn-Emulation der Vendor-`libsuperpack.so` (`emu/spemu.py`, `verify_emu.py`) plus ein statischer Index-Extractor | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | Namensmap aus selbstgeloggten `"<Class>/<method>"`-Tags; Lookup; smali-Annotation in place | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | eine APK mit wiederhergestellten Klassennamen (`Lcom/whatsapp/deob/...`) neu bauen | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | ein apktool-Projekt 1:1 in eine signierte, installierbare APK neu bauen (`apktool b`, Dev-Keystore, `zipalign`, `apksigner`); kein Gradle-Port, da AAPT2 rohes dekompiliertes `res/` ablehnt | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | unten |
| `proto-extractor` | Gesamtschema-`.proto` + `schema.json` aus protobuf-lite-Klassen; Cobalt-Namensabgleich; Versions-Diff | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | Ghidra-Bulk-Export, Job-Planner, ELF-Fakten, Funktions-Delta-Tools, Coverage-/Status-Reports | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | `params_map_v4_u*.txt`-Binärtabellen decodieren | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | versionsbewusste Crypto-/Encoding-Scheme-Registry (Python-CLI + JS-Port) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | AB-Prop-Defaults: ältere benannte `*_CODE`-smali-Tabelle, verknüpft mit den typisierten Default-Maps des Ziels, Stable-ID-Registry und MobileConfig-Call-Sites; keine lokale Pfadabhängigkeit | `python3 extract_ab_props.py ...` (siehe Tool-README) | §10 |
| `wam-daily-extraction` | `WamDaily`-Numeric-ID <-> Falco-Name-Field-Katalog aus einem jadx-Source-Baum | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | Schema-Audit von `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse (Node `.mjs`) | `node audit.mjs` (braucht einen Baileys-Checkout + jadx-Baum) | §10, auf 2.26.35.8 gepinnt |
| `protocol-message-audit` | `ProtocolMessage`-Field-/Behavior-Extraktion und Offline-Validierung; außerdem AI-Bot-Call- und Chat-Theme-Audits | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10, auf 2.26.35.8 gepinnt |
| `message-stanza-extension-extraction` | Message-Stanza-Handler-Inventar aus einem jadx-Baum: direkte Child-Node- und Attribut-Lookups, unaufgelöste Methoden, Companion-Mode-Allowlist | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10, build-gepinnt |
| `apk-link-audit` | `wa.me`-/`api.whatsapp.com`-Literale (und kompilierte Manifest-Intent-Filter) bis zu DEX-Klassen/-Methoden tracen, über APKS-/XAPK-/APKM-/APK-/DEX-Inputs | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | Skill + Skripte für `richResponseMessage`-/Unified-Response-Renderer: DEX-Scan, Deep Trace, Reverse Refs, Schema-Extraktion, Scan-Vergleich | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | deterministisches Coverage-Fuzz-Setup für die AV1-Decoder-Version auf dem Incoming-Media-Pfad | siehe Tool-README | §10 |
| `baileys-group-history` | Patch für einen versionsgepinnten Baileys-Checkout (`7.0.0-rc14`), der die Android-artige Erstellung/den Upload von Group-History-Bundles ergänzt und dabei `media_conn`, Streaming-Encryption und Relay-Code von Baileys wiederverwendet; Evidence ist WhatsApp 2.26.35.2, ein sauberes Apply beweist keine Wire-Kompatibilität | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (nach Prüfung des Base-Commits) | n/a |
| `build-ai-index` | deterministischer Message-/Doc-Katalog; validiert jedes `Messages/<shortName>/` gegen seine Usage-Dateien | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (Ergänzung 2.27.2.2) | Seiten des Docs-Repos deterministisch aus dem Research archive regenerieren: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`), `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`), `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` plus Download-Zips pro Lib) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | unten |
| `whatsbaron` | Interop-Tooling aus dem WhatsBaron-Client-Projekt (WhatsApp 2.26.36.1 auf einem gerooteten Testgerät) | n/a | Runtime, §13 |
| `frida`, `frida-feature-flags`, `frida-name-recovery`, `frida-richresponse-capture` | Runtime-Frida-Tools: Stanza-Logger, Feature-Gate-Toggler, Runtime-Klassennamen-Recovery, Raw-Rich-Response-JSON-Capture | n/a | Runtime, §13 |

Das Verzeichnis `native-decompile` enthält über §7 hinaus außerdem: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (Anteil der dekompilierten Funktionen pro Lib, die in einem `native-libs/<lib>/src/*.md`-Index vorkommen), `status.py <repo> <decompiled_root> <plan_full.json>` (regeneriert `native-libs/RESTORATION-STATUS.md`), `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (plant die Restoration jeder noch nicht abgedeckten Funktion: triviale Single-Call-Thunks bekommen einen deterministischen Auto-Index, der Rest wird in adressgeordnete Chunks zerlegt; Open-Source-Engines wie `libexecutorch.so`, `libdav1d.so` oder `libDav1dExo.so` werden stattdessen auf Upstream gemappt), `make_source_index.py` (Übersicht über Source-Restoration/Funktionsindex; auf die 2.26.49.6-Research-Verzeichnisse hartcodiert), plus `RESUME.md`. **`apk-rebuild`-Vorbehalte:** die neu gebaute APK behält den Paketnamen, ist aber mit einem neuen Zertifikat signiert, lässt sich also nicht ohne Deinstallation über den Play-Store-Build installieren; die native `lib/`-Schicht wird unverändert neu verpackt (byte-identisch); der Output (proprietäre Bytes) ist gitignored; vom Research archive auf 2.26.41.6 verifiziert (175-MB-signierte-APK, 13 dex plus `libs.so`), nicht auf 2.27.2.2. Die **`docs-export`**-Generatoren sind gegenüber dem Research archive read-only und deterministisch (gleiche Inputs, byte-identische Seite); der Business-Input von `gen_graphql_page.py` ist optional und zeigt `unknown`, wenn die Business-Assets fehlen.

---

## 13. Außerhalb des Scopes dieser Seite

Das Research archive dieses Repos hält außerdem eine kleinere Menge **Runtime**-Tools — Frida-basierte Stanza-Logger, Feature-Flag-Toggler und einen Name-Recovery-Pass, der sich in eine laufende App auf einem gerooteten Testgerät hookt — genutzt für eine Handvoll spezifischer Findings an anderer Stelle in diesen Reports (immer inline als solche offengelegt, nie als statisch dargestellt). Sie werden hier bewusst nicht dokumentiert: diese Seite deckt die offline, wiederholbare Pipeline ab, die den Großteil der Evidence dieses Repos erzeugt hat, konsistent mit dem "all analysis is static"-Hinweis auf jedem anderen Report.

---

## Wartung

Diese Seite fasst das im `Tools/`-Verzeichnis des Research archive dokumentierte Tooling zusammen. Aktualisieren, wenn sich Nutzung oder Ergebnisse eines Tools wesentlich ändern, oder wenn eine neue Pipeline-Stufe hinzukommt.

Erweitert 2026-12-31 um den RE-und-Decrypt-Guide des Research archive (2.26.45.10) und den `Tools/`-Katalog (§11-§12); die buildspezifischen Aussagen des Guides behalten ihren Tag 2.26.45.10. Neu verifiziert 2.27.2.2 (2026-12-31): Tool-Beschreibungen und Nutzung gegen den `Tools/`-Baum des Research archive neu geprüft; versionsspezifische Zahlen tragen Inline-Tags. Auf 2.27.2.2 nicht erneut ausgeführt: die Outputs von `smali-deobfuscator` / `wa-deobfuscate-apk` (§4, §5), die `wa-decrypt`-Registry-Status (§9, im Research archive-README unverändert) und die einmaligen Skripte aus §10.
