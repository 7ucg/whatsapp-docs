<!-- src-sha1: 17ee6017db300fcb716e98ab1405360449dbd38b -->
# WhatsApp Third-Party Clients and Mods — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Vergleich auf Analyseebene von drei Drittanbieter-Artefakten, die WhatsApp berühren, ohne die Stock-App zu sein — `zapo-js` (Protokoll-Client von Grund auf), WAEnhancer (`com.wmods.wppenhacer`, Xposed/LSPosed-Hook-Modul) und FaWhatsApp (`com.fawhatsapp`, Repack der GBWhatsApp/YoWhatsApp-Familie) — was jedes davon ändert oder implementiert, was es der Erkennung preisgibt und welcher Stock-WhatsApp-Code (2.27.2.2 Consumer und Business) es beobachtet oder ignoriert

---

## 1. Überblick

Behandelt werden drei strukturell verschiedene Arten inoffizieller Software. Sie unterscheiden sich darin, wo sie laufen, welche Stock-Schicht sie ersetzen und damit auch darin, was der Stock-Client über sie beobachten kann.

| Artifact | Kind | Runs as | Stock WhatsApp code present at runtime | Evidence basis |
|----------|------|---------|-----------------------------------------|----------------|
| `zapo-js` (npm) | Von-Grund-auf-TypeScript-Implementierung des WhatsApp-Web-Multi-Device-Protokolls | Separater Prozess (Node/Browser); führt nie WhatsApp-Code aus | keiner | Snapshot der Drittanbieter-Dokumentation (2026-08-28), keine WhatsApp-Evidenz; Protokoll-Aussagen stichprobenartig gegen 2.27.2.2 geprüft |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | Xposed/LSPosed-Modul | Innerhalb des `com.whatsapp`-Prozesses | alles (das Modul hookt es) | On-Device-Artefakte einer gemoddeten Installation (Data-Root-Capture 2026-08-28) + Absence-Sweeps über Stock-Builds |
| FaWhatsApp (`com.fawhatsapp`) | Repackaged, umbenannter Client-APK der GB-Familie | Eigenes Paket, eigene Signatur | eine modifizierte Kopie davon (Repack) | statische Analyse einer APK-Datei (benannt `WhatsApp_2.26.28.78.apk`), Single-DEX-jadx + apktool-Ressourcen |

Die Evidenz-Tiers folgen der `IMPORTANT.md` des Research archive: `found` (aus Code, Ressourcen oder Dateien gelesen), `inferred` (aus `found` abgeleitet), `unknown`. Nichts hier ist auf einem Live-Server `tested`. Alles ist statisch.

Scope-Grenze: Dieser Report vergleicht die drei Artefakte. Die Mechanik des Stock-Erkennungs-Stacks steht anderswo und wird verlinkt, nicht wiederholt:

| Topic | Report |
|-------|--------|
| `is_whatsapp_plus_user`-Probe, Hook-Framework-Absence-Sweep, WFAC-Ban-UI, WaEnhancer-Angriffsfläche | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Keystore-Attestation, Play Integrity, WASafe, Signatur-Selbstcheck, Install-Quelle, §9 Baileys-/Protokoll-Clients | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| Chatd-Noise-Handshake, `ClientPayload`, `UserAgent`, Ports | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Binary-Node-(Stanza-)Codec | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Primary-seitiges Pairing, `DeviceProps`, ADV-Identität | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| App-State-Sync-Kanal | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| GraphQL/MEX-`doc_id`-Katalog | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Privacy-Tokens (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Ban-Zustandsmaschine | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| Welche On-Device-Dateien vom Mod geschrieben sind, nicht Stock | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2, [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

Kein bestehender Report behandelt zapo-js oder FaWhatsApp. WAEnhancer ist nur als Angriffsflächen-Abschnitt abgedeckt (`WA_CLIENT_MOD_DETECTION.md` §5); dieser Report ergänzt den Vergleich über alle Artefakte und leitet diesen Abschnitt nicht neu her.

### 1.1 Versionen und Tags

| Item | Version | Note |
|------|---------|------|
| Geprüfte Stock-Builds | 2.27.2.2 Consumer (`com.whatsapp`) und Business (`com.whatsapp.w4b`) | Absence-/Presence-Greps über `smali*`, `assets`, `res`, Manifest (§6) |
| Frühere Stock-Evidenz | 2.26.49.6, 2.26.41.6 | inline getaggt, wo eine Aussage oder Klassen-ID von dort stammt |
| zapo-js-Docs | Snapshot 2026-08-28, Paketversion nicht erfasst | `unknown`, welche Upstream-Version; Docs sagen „1.0, semver“ |
| WAEnhancer-Artefakte | auf einem Gerät mit Build der 34.x-Ära erfasst (siehe `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | die Version des Mods selbst wurde nicht erfasst (`unknown`) |
| FaWhatsApp-APK | Datei namens `WhatsApp_2.26.28.78.apk`, Mod-Basis „GBWhatsApp V34.00“ laut eigenem Credits-Asset | der Dateiname ist der einzige Versionsmarker (`found`); keine Gleichheit mit einem Stock-Build behauptet |

Obfuskierte Klassen-IDs rotieren pro Build. Die unten genannten IDs tragen den Build, in dem sie gelesen wurden.

---

## 2. Vergleichsmatrix

| Axis | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| Ersetzt Stock-Code? | gesamter Client; Stock-APK nicht beteiligt | nein; patcht das Verhalten des Stock-Codes zur Laufzeit | ja; liefert eine modifizierte Kopie unter eigenem Paket |
| Läuft die Stock-Java/UI-Schicht? | nein | ja, gehookt | ja, modifiziert, plus Mod-Bibliotheken |
| Laufen Stock-Native-Libs? | nein | ja (unangetastet, `inferred`) | ja (gebündelt), plus eigene `libsaleh.so` / `libabu9aleh.so` |
| Prozess-Identität | nicht die App | `com.whatsapp` | `com.fawhatsapp` |
| APK-Signatur | n/a | Stock-(Play-)Signatur, Modul ist ein separates APK | neu signiert (anderes Zertifikat, `inferred` aus dem Repack) |
| Wo die Logik liegt | JS/TS-Bibliothek | Xposed-Modul-Dex, Klassenauflösung zur Laufzeit | Java-Mod-Schichten (GB/Yo/Abood/`abu9aleh`) + gestrippte Native-Libs |
| Was es ändert | nichts an WhatsApp; implementiert Client-Verhalten neu | Presence-, Revoke- und Read-Receipt-Behandlung, Stanza-Sichtbarkeit (§4.3) | UI-/Verhaltens-Features, Rebranding, rein lokales Chat-Editing (§5.3) |
| Lokaler State, den es hinzufügt | steckbarer Store (SQL, Redis, Mongo, Memory) | Prefs, zwei SQLite-DBs, Stanza-Log, Hook-Diagnostik im Stock-Datenverzeichnis | eigenes App-Datenverzeichnis; nicht untersucht |
| Wire-Protokoll | spricht es von Grund auf (laut Docs) | der Stock-Client spricht es; der Mod kann ändern, was gesendet wird (gehookte Pfade) | stock-abgeleiteter Client spricht es |
| Nummern-Registrierung | keine (laut Docs: nur vorab gepairte Credentials) | Stock | stock-abgeleitet |
| Stock-seitige Erkennung, die es beobachten kann | keine (kein Stock-Code läuft) | nur generische Probes (§6) | nur generische Probes, plus Paket-/Signatur-Unterschiede (§6) |
| Named-Mod-Erkennung im Stock | keine | keine | keine |

---

## 3. `zapo-js` — unabhängiger Protokoll-Client

Quelle: `Etc/zapo-comparison.md` im Research archive, selbst eine Zusammenfassung der Dokumentation des Drittanbieter-Projekts. Das Research archive markiert sie nicht als Reverse-Engineering-Evidenz. Jede Aussage unten über zapo gilt „laut eigenen Docs“ (`inferred` bestenfalls bezüglich WhatsApp; `unknown` bezüglich seines Verhaltens).

### 3.1 Was es ist

| Item | Statement (per zapo's own docs) |
|------|----------------------------------|
| Herkunft | Von-Grund-auf-TypeScript-Implementierung; ausdrücklich kein Wrapper und kein Fork von Baileys |
| Genannte Source of Truth | der deobfuskierte WhatsApp-Web-Client; Protobuf-/App-State-/MEX-Schema-Artefakte, generiert von einem externen Spec-Projekt |
| Ziel | hochskalierte Multi-Session-Bot-/Automatisierungs-Workloads; beansprucht 1.0 und semver |
| Transport | WebSocket (Browser/Node) oder rohes TCP („Mobile-Modus“) -> Noise-`XX`-artiger Handshake (Curve25519, AES-GCM, SHA-256) -> binärer Stanza-Codec -> IQ-Korrelation per Stanza-ID -> Signal-E2E |
| Identitätsmodell | Multi-Device-Companion; verbindet sich nur mit bereits gepairten Credentials; keine Registrierung neuer Nummern |
| Adressierung | bevorzugt LID gegenüber Telefonnummer-JID, wo verfügbar |
| Reconnect | dem Aufrufer überlassen (wie bei Baileys) |

### 3.2 Architektur und Unterschiede zu Baileys

| Aspect | zapo-js | Baileys (for contrast) |
|--------|---------|------------------------|
| Client-Form | dünner `WaClient` (Lifecycle, Auth, typisierte Events) + Koordinatoren pro Domäne (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | flache Socket-Methoden auf einem Objekt |
| Persistenz | `createStore({ backends, providers })`; jede Domäne (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`, optional `messages`/`threads`/`contacts`) muss einmal explizit zugewiesen werden, sobald ein Backend existiert; optionaler LRU-`cacheLayer`; ein einziger Writer pro `sessionId` | `AuthenticationState`-Objekt (`creds` + Key-Store), Aufrufer verdrahtet `creds.update` |
| Backends | Memory, SQLite, PostgreSQL, MySQL, Redis, MongoDB, eigenes `WaStoreBackend` | Datei/JSON oder eigenes |
| Session-Scoping | jede Store-Abfrage und der Client sind per explizitem `sessionId` gescopt (Multi-Tenant erstklassig) | ein Auth-State pro Socket |
| Events | ein typisiertes Event pro Belang am Client (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | einzelner `ev`-Emitter |
| Send-API | `client.message.send(to, content)`; content ist eine diskriminierte `type`-Union oder rohes `Proto.IMessage`; Stanza-Attribute `type`/media-type/`polltype`/`event_type` werden aus dem befüllten Proto-Feld aufgelöst | Shape-by-Key-Konvention |
| Migration | separates Paket `wa-store-migrate` wandelt einen Baileys-`{ creds, keys }`-Snapshot in einen zapo-Store-Snapshot um; für Signal-Domänen als verlustfrei mit kleinen Warnungen dokumentiert (nur der neueste Sender-Key-State bleibt; Privacy-Token-Zeitstempel verlieren Sub-Sekunden-Präzision) | n/a |
| Nummern-Registrierung | keine | für Mobile-Mode-Forks unterstützt |

Alle Zeilen: `unknown` gegenüber WhatsApp (sie beschreiben eine Bibliothek, nicht die App). Das Baileys-seitige Verhalten des Forks dieses Repos steht in `WA_CLIENT_INTEGRITY.md` §9 und `WA_LINKED_DEVICE_PAIRING.md` §10.

### 3.3 Protokoll-Aussagen, geprüft gegen Stock 2.27.2.2

Geprüft wurden nur die WhatsApp-Protokoll-Fakten, die zapo wiedergibt (String-/Proto-Präsenz im Android-Build). Präsenz zeigt, dass die Konstante ausgeliefert wird, nicht wie sie auf der Leitung verwendet wird.

| zapo claim | Stock 2.27.2.2 result | Tier | Detail report |
|------------|-----------------------|------|----------------|
| Noise `XX` (Curve25519, AES-GCM, SHA-256) | Literal `Noise_XX_25519_AESGCM_SHA256` in 1 Smali-Datei (Consumer) und 1 in Business (eigener Check) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Binary-Node-Codec mit Token-Wörterbuch | Codec vorhanden: Guard-String `server to client stanza fragmentation not supported` in `smali/X/15j` (war `X/14Y` in 2.26.49.6); Token-Tabelle nicht neu gediffed | `found` (Codec) / `unknown` (Tabelle) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Payload-Typen `msg` / `pkmsg` / `skmsg` | `"pkmsg"` in 10 und `"skmsg"` in 6 Smali-Dateien (Research archive-Zählung); Fanout-Logik nicht neu gelesen | `found` (Präsenz) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| `deviceSentMessage`-Kopien an eigene andere Geräte | Feld im deobfuskierten Proto von 2.27.2.2 vorhanden (ein Protobuf-Feld, kein Smali-String) | `found` | |
| Gruppen-`addressing_mode` (PN vs LID) | `"addressing_mode"` in 15 Smali-Dateien; pro Gruppe gesendete Werte nicht neu gelesen | `found` (Präsenz) / `unknown` (Werte) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| App-State ist ein separater verschlüsselter, MAC-geschützter LT-Hash-Kanal | im zapo-Durchlauf nicht neu geprüft | hier `unknown`; siehe Report | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Medien clientseitig verschlüsselt (AES-CBC + HMAC), out-of-band hochgeladen | `AES/CBC/PKCS5Padding` in 17 Smali-Dateien; Media-Key-Info-String `WhatsApp Image Keys` in 1 Datei; Key-Schedule und HMAC nicht neu hergeleitet | `found` (Primitiv) / `unknown` (Schema) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| Neuere Oberflächen laufen über GraphQL-over-IQ (MEX) | Literal `w:mex` in 1 Smali-Datei; doc_id-Katalog verschoben: 19 neue Ops, 1 entfernt, 16 rotierte doc_ids gegenüber 2.26.49.6 | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Stanza-Attribute `polltype` / `event_type` | Namen in 11 / 29 Smali-Dateien vorhanden; Mapping-Logik nicht neu gelesen | `found` (Präsenz) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| Send-Taxonomie hinterlegende Nachrichten (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | alle im deobfuskierten Proto von 2.27.2.2 vorhanden; Proto-Diff gegenüber 2.26.49.6: 1046 identisch, 37 geändert, 16 ohne Zuordnung; ob diese acht zu den geänderten gehören, wurde nicht geprüft | `found` (Präsenz) / `unknown` (Delta) | |
| Persistenz-Domäne `privacyToken` | Wire-Name `"privacy_token"` in 11 Smali-Dateien | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Store-Layout, Migrationstool, keine Registrierung, Reconnect-Haltung | keine WhatsApp-Fakten | `unknown` | |

Fazit: Keine zapo-Protokoll-Aussage musste für 2.27.2.2 korrigiert werden. Das ist die Konsistenz der Beschreibung eines Drittanbieters mit Konstanten, die im Build ausgeliefert werden, keine Validierung der zapo-Implementierung.

### 3.4 Exposition gegenüber Erkennung und WhatsApp-seitige Reaktion

| Question | Answer | Tier |
|----------|--------|------|
| Läuft ein Stock-Client-Check gegen eine zapo-Session? | Nein. Attestation-, Signatur-, Install-Quelle-, Root-/Emulator- und WASafe-Code laufen in der Android-App; ein Protokoll-Client führt ihn nie aus | `found` (per Konstruktion, `WA_CLIENT_INTEGRITY.md` §9) |
| Was sieht der Server, das ein Stock-Client senden würde und ein Protokoll-Client auslässt? | `keystore_attestation`-/`integrity_payload`-Stanzas und das WASafe-Token (wenn die Flag-gesteuerten Pfade aktiv sind) | `found` (Client-Seite der Auslassung); Server-Reaktion `unknown` |
| Was ist selbst deklariert | `ClientPayload.UserAgent` (Plattform, Version) und `DeviceProps` (`platformType`, Version) sind vom Client gewählte Felder; kein Client-Secret bindet sie | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2, [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| Wie ein mit zapo gepairtes Gerät dem Account erscheint | als verknüpftes Gerät mit seinen selbst deklarierten `companion-props` in der Geräteliste des Primary | `inferred` (Primary-seitiger Pairing-Code akzeptiert jeden ADV-gültigen Companion; nicht mit zapo getestet) |
| Gibt es einen Stock-Codepfad, der Drittanbieter-Protokoll-Clients benennt oder blockt | keiner gefunden | `found` (Absence; keine Client-Namen-Allowlist, `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| Serverseitige Policy gegenüber Protokoll-Clients | hängt von Attestation-Präsenz, Verhalten, Account-Alter ab | `unknown` |

---

## 4. WAEnhancer — Xposed/LSPosed-Hook-Modul

Quelle: `Protocols/waenhancer-mod/info.md` (Data-Root-Capture 2026-08-28, per Absence-Sweeps erneut gegen die Stock-Builds 2.26.49.6 und 2.27.2.2 verifiziert). Weder Mod-Binary noch Quellcode wurden analysiert.

### 4.1 Mechanismus

| Item | Statement | Tier |
|------|-----------|------|
| Auslieferung | Modul wird von einem Xposed-artigen Framework in den `com.whatsapp`-Prozess geladen; liest/schreibt die eigenen `shared_prefs/`, `databases/`, `files/` der App | `inferred` (die Klasse `StanzaLogger` löst zu `com.wmods.wppenhacer.xposed.features.others.StanzaLogger` auf, Klassenname `found`; Framework-Identität `inferred`) |
| Namensauflösung zur Laufzeit | „Unobfuscator“ löst die benötigten obfuskierten WhatsApp-Klassen/-Methoden zur Laufzeit auf und cacht die Handles | `found` (Cache-Dateien und Keys), Mechanismus `inferred` |
| Cache-Invalidierung | an `wae_version_name` gebunden, daher wird der Cache bei einem Update von WhatsApp oder Mod neu aufgebaut | `found` (Keys) |
| Warum der Unobfuscator nötig ist | Stock-IDs rotieren in jedem Build; z. B. ist die Sender-Key-Rollback-Komponente `X/Gsl` in 2.26.49.6 und `X/EfQ` in 2.27.2.2, `integrity_payload` liegt in `X/KfA`, dann `X/N4x`, `keystore_attestation` in `X/1mY`+`X/2FB`, dann `X/2HN`+`X/1o7`, während die Literale stabil bleiben | `found` (Rotation im Stock beobachtet) |
| Berührte Schicht | Java/UI-Schicht; ersetzt offenbar weder Native-Krypto noch den chatd-Noise-Transport | `inferred` (aus einem Stock-APK nicht beweisbar) |

### 4.2 On-Device-Fußabdruck (alles vom Mod ins Datenverzeichnis von WhatsApp geschrieben)

| Path | Content | Tier |
|------|---------|------|
| `shared_prefs/WaGlobal.xml` | Mod-Einstellungen: `ghostmode` (Online/Tippen verbergen), `need_restart`, `pending_changes`, `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | Cache aufgelöster Klassen (`wae_version_name`, `loadExpirationClass`, `version`, `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | WhatsApp-String-Ressourcen-IDs, die nachgeschlagen wurden (`mystatus`, `messagedeleted`, `online`, `groups`, `lastseensun%s`, ...) | `found` |
| `databases/com_waenhancer_message_history.db` | Anti-Revoke-Store: Tabellen `MessageHistory`, `hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | Room-gestützte Variante derselben Tabellen (Stock-WhatsApp nutzt Room nicht für die Nachrichtenspeicherung) | `found` |
| `files/wae_stanzas.txt` | Klartext-Log der Stanzas, die der Client sendet/empfängt, geschrieben von `StanzaLogger.logStanza(...)`; enthält Nachrichten-Metadaten und -Inhalt, hier nicht wiedergegeben | `found` |
| `devtrace_logs/*.jsonl` | 21 JSON-Line-Events, alle `eventType:"hook_config_loaded"`, Payload `{hookCount, packageName}` | `found` (Form); „Hook-Framework-Diagnostik“ `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`, `primcomp_enabled`) | nicht zuordenbar: das Experiment hat Stock-Code (`X/EfQ` Consumer, `X/DtA` Business, 2.27.2.2), aber weder Dateiname noch Keys kommen als Literale im Stock vor; vom Mod gesetzt vs. vom Stock geschrieben unbewiesen | `unknown` (Verbindung zu `X/EfQ` `inferred`) |

Stock-Gegenprüfung, 2.27.2.2 Consumer und Business: keines von `wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `hide_seen_messages`, `wae_version_name`, `loadExpirationClass`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache` kommt in Smali, Assets, res, Manifest, `unknown/` oder den 89 extrahierten Libs (Research archive) vor. Eigener Re-Check in diesem Report: `wppenhacer` und `waenhancer` liefern 0 Dateien in beiden Bäumen, Consumer und Business (`found`, Absence). Beinahe-Treffer-Strings, die Stock und unverwandt sind: `DirectMessageHistoryAggregator`, `FMessageHistorySyncNotification`, `deprecatedMessageHistoryBundle_`, `wae_commerce_merge` (`X/JRB`, ein Commerce-Flag).

### 4.3 Was es ändert (nach Feature, beschreibend)

| Feature | Behavioural change | Evidence | Tier |
|---------|--------------------|----------|------|
| Ghost-Modus | unterdrückt Online-/Tipp-Presence (Setting `ghostmode`) | Pref-Key | `found` (Setting), Hook-Ziel `unknown` |
| Anti-Revoke | hält eine lokale Kopie der Nachrichten, damit „Für alle löschen“ trotzdem angezeigt werden kann | `MessageHistory`-Tabellen | `found` (Store), Abfangpunkt `unknown` |
| Anti-Read-Receipt | verfolgt Nachrichten, deren Lesebestätigung zurückgehalten wird (`hide_seen_messages`) | Tabellenname | `found` (Store), Receipt-Hook `unknown` |
| Stanza-Sichtbarkeit | greift den eigenen Send-/Receive-Pfad des Clients nach der E2E-Entschlüsselung ab und schreibt Klartext-Stanzas in eine Datei | `StanzaLogger`, `wae_stanzas.txt` | `found` |
| Status-/Medien-Download und andere Features | von der Research archive-Notiz als Teil des Funktionsumfangs des Moduls aufgeführt | nur Research archive-Beschreibung | `inferred` |

Der Stanza-Tap sitzt im bereits entschlüsselten Client. Er greift weder Signal noch Noise an.

### 4.4 Erkennungs-Exposition und WhatsApp-seitige Reaktion

| Question | Answer | Tier |
|----------|--------|------|
| Benannte Erkennung von WAEnhancer im Stock | keine; kein Mod-Paket- oder Datei-Literal im Stock | `found` (Absence) |
| Hook-Framework-Erkennung (`Xposed`, `de.robv`, `LSPosed`, `Frida`, `Substrate`, `TracerPid`, Magisk/Zygisk) in Smali | keine; nur unverwandte Treffer (`Exposed Dropdown Menu`, `isExposedToListExperiments`, `wam_username_exposed`, ein TLD-Regex mit `frida`) | `found` (Absence); siehe [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| Native-seitige Erkennung | `libwasafe.so` `WASafeSignalsPrepare` führt jetzt 10 Checks aus (Systemeigenschaften, eine Wert-Blockliste, 3 Datei-Probes; Treffercodes `0x564d01`..`0x564d0a`), Strings zur Laufzeit dekodiert und undekodiert; die 63 geänderten Libs wurden nur nach Mod-Identifiern durchsucht | `found` (Verdrahtung) / `unknown` (was geprobt wird) |
| Generisches Signal, das auslösen könnte | `is_whatsapp_plus_user` löst nur aus, wenn `org.acra.ACRA` im Classpath liegt; ob WAEnhancer es mitliefert | `unknown` |
| Integritäts-Stack, den das Modul auslösen würde | WAFFLE-/WASafe-Token, `keystore_attestation`, `integrity_payload`: Genuine-Device-/Genuine-App-Nachweise, serverseitig validiert; relevant für eine App unter einem Framework, nicht dafür benannt | `found` (Code), Relevanz `inferred` |
| Serverseitige Unterscheidbarkeit eines gehookten Clients | statisch nicht beobachtbar | `unknown` |

---

## 5. FaWhatsApp — GB-Familien-Repack (`com.fawhatsapp`)

Quelle: `Etc/fawhatsapp-fake-chat-mod.md` (statische Analyse einer APK-Datei: apktool-3.0.2-Ressourcen, jadx 1.5.6 nur auf einzelnen DEX-Dateien; keine Ausführung). Das APK liegt nicht im Research archive-Repo und wurde für diesen Report nicht erneut geöffnet.

### 5.1 Artefakt

| Field | Value | Tier |
|-------|-------|------|
| Datei | `WhatsApp_2.26.28.78.apk`, 111.163.232 Bytes | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| Paket | `com.fawhatsapp` (Manifest) | `found` |
| Mod-Basis | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`, `com.whatsapp.youbasha.*`) + „AboodMods“ (`com.AboodMods.*`) + eigene Rebranding-Schicht (`abu9aleh.*`) | `found` (Paket-Namensräume und Credits-Asset) |
| Distribution | in `assets/credits.html` einem individuellen Distributor mit Telegram-/YouTube-/Web-Handles zugeschrieben (nicht wiedergegeben) | `found` |
| Native-Libs | `libsaleh.so` (268.672 B, arm64, NDK r22b) und `libabu9aleh.so`, plus armeabi-v7a-Gegenstücke; gestrippt, nur `JNI_OnLoad` exportiert, ~80 `SalehMods`-Methoden dynamisch registriert | `found` |
| Dekompilier-Abdeckung | `classes12.dex` (1152 Klassen) gelesen; `classes.dex` (3434 Klassen, 8 ließen sich nicht dekompilieren) nur teilweise durchsucht; Voll-APK-Dekompilierung bewusst nicht durchgeführt | `found` |

### 5.2 Aufbau (was ein GB-Familien-Repack ist)

| Layer | Role | Tier |
|-------|------|------|
| Stock-abgeleiteter Kern (`X.*` obfuskierte Klassen, `com.whatsapp.*`) | modifizierte Kopie der offiziellen App; offizielle obfuskierte Kernklassen wie `X.30h` sind vorhanden | `found` |
| Mod-Bibliotheken (`com.whatsapp.yo.*`, `com.AboodMods.*`) | Feature-Code, Preference-Wrapper (`shp`), ein Message-Send-Einstieg (`dep.sendAMsg`, eine `native`-Methode), UI-Helfer | `found` |
| Rebranding-Schicht (`abu9aleh.*`, `SalehMods`) | Branding plus eine Native-Methodentabelle; eine Native-Methode (`getFakeChat`) hat in keiner der 12 DEX-Dateien einen Java-Aufrufer | `found` |
| Native-Methoden | virtualisiert/beim Laden registriert (`classes12Init0`, `JNI_OnLoad`), keine `Java_*`-Symbole | `found` (Struktur), Verhalten `unknown` |

Weil ein Repack eine modifizierte Kopie des Stock-Codes trägt, trägt es auch jeden Stock-Telemetrie-Code, der nicht herausgepatcht wurde (`inferred`; welche Probes in `com.fawhatsapp` überleben, wurde nicht geprüft, `unknown`).

### 5.3 Analysiertes Feature: „Fake real-time chat“ / „Modify Chat“

Beschrieben auf dem Niveau, auf dem das Research archive es dokumentiert; hier wird kein Implementierungs-Rezept gegeben.

| Item | Statement | Tier |
|------|-----------|------|
| UI-Strings | „Modify Chat“ (3 Ressourcennamen), „Fake real-time chat“, eine Warnung, es nicht in Gruppen zu nutzen („you may lose your data“), und ein Hinweis, dass es für neue Nutzer nicht funktioniert | `found` (`strings.xml`) |
| Enable-Schalter | ein boolescher Preference-Key `sammods_rtfc`; ein Menüpunkt pro Chat (arabisches Label mit der Bedeutung „Nachrichten umkehren“) schaltet ihn um und erzeugt die Activity neu | `found` |
| Scope | nur 1:1-Chats; der Menüpunkt wird für Gruppen-JIDs übersprungen | `found` |
| Oberfläche | zwei zusätzliche Buttons (Senden / „Empfangen“) in einem Container über dem Compose-Bereich, der das echte Compose-Feld nutzt | `found` |
| Mechanismus | beide Buttons rufen denselben Native-Send-Einstieg auf; der einzige Unterschied ist ein statisches Boolean-Flag (`X.30h.isFCE`, eine obfuskierte Stock-Kernklasse), das vor dem Aufruf gesetzt wird | `found` (Aufrufform) |
| Wirkung | der getippte Text wird gespeichert und als Nachricht der Gegenseite im lokalen Verlauf dargestellt | `inferred` (das Flag wird geschrieben, aber es wurde kein Leser gefunden, §5.5) |
| Netzwerk-Beteiligung | kein Hinweis darauf; das Feature wird als rein lokal beschrieben | `inferred` (Absence von Netzwerk-Code in den gelesenen Klassen) |
| Tote Doppelgänger | `SalehMods.getFakeChat(int)` (native, kein Java-Aufrufer), `com.whatsapp.yo.x.rlf` (ein Log-Viewer), ein alternativer Dialog `abu_saleh_fake_chat` in `abu9aleh.mas.extra.g` | `found` |

### 5.4 Erkennungs-Exposition und WhatsApp-seitige Reaktion

| Question | Answer | Tier |
|----------|--------|------|
| Signatur-Selbstcheck | das Repack ist mit einem anderen Zertifikat signiert und hat einen anderen Paketnamen; das Stock-Gate (`X/1dT`, 2.27.2.2) hasht die installierte Signatur gegen einen eingebetteten Wert und ist im Stock nur Telemetrie | `inferred` (Konsequenz), Gate `found` |
| Paket/Install-Quelle | die Install-Quelle wird im Stock mit `com.android.vending` verglichen; ein gesideloadetes Repack weicht ab | `inferred` |
| Named-Mod-Allowlist (`gbwhatsapp`, `yowhatsapp`, `fmwhatsapp`, `ogwhatsapp`, `fawhatsapp`, `abu9aleh`, `AboodMods`) | keine im Stock 2.27.2.2 Consumer oder Business; `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `sammods_rtfc`, `isFCE` liefern 0 Dateien über Smali, Assets, res und Manifest | `found` (Absence, eigener Check) |
| Die eine dedizierte Heuristik | `is_whatsapp_plus_user` via `Class.forName("org.acra.ACRA")`; benennt die GB/Plus-Familie per Label, testet eine Crash-Reporter-Klasse, nicht die Mod-Identität; ob `com.fawhatsapp` `org.acra` bündelt, ist nicht bekannt | `found` (Probe) / `unknown` (Treffer) |
| Rein lokale Features (Chat-Editing) | kein Wire-Fußabdruck dokumentiert; Stock-Code, der auf einen lokal gefälschten Datensatz reagiert, wurde nicht untersucht | `unknown` |
| Ban-Relevanz | Server-Entscheidung, im Client opak (`WfacBanActivity` rendert nur Server-Werte) | `found`; Server-Policy `unknown` |

### 5.5 In der Quell-Analyse ungeklärt

| Open item | Why |
|-----------|-----|
| Wer das Richtungs-Flag liest und wie die gespeicherte Zeile aufgebaut wird | die besitzende Klasse ist eine der 8 Klassen, an denen jadx scheiterte; bräuchte Smali- oder Native-Analyse |
| Wer die Setup-Methode des Overlays aufruft | bräuchte eine vollständige DEX-übergreifende Referenzsuche |
| Ob das native `sendAMsg`-Gegenstück das Flag selbst setzt oder in die Stock-Pipeline weiterleitet | Native-Libs nicht disassembliert (Ghidra in dieser Session nicht verbunden) |

---

## 6. WhatsApp-seitiger Code, der sie beobachtet oder ignoriert (2.27.2.2)

IDs sind 2.27.2.2, sofern nicht getaggt. Alles ist Telemetrie/Diagnostik im Client; es wurde kein Zweig gefunden, der die Ausführung verweigert (`WA_CLIENT_MOD_DETECTION.md` §1).

| Mechanism | Consumer (2.27.2.2) | Business (2.27.2.2) | Observes zapo? | Observes WAEnhancer? | Observes FaWhatsApp? |
|-----------|---------------------|----------------------|----------------|-----------------------|-----------------------|
| `is_whatsapp_plus_user`-Probe (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`), `X/Nc7` (Contact-us `nw-wap `), `X/18P` (Debug-Report `NW-WAP-1 `); 2.26.41.6-IDs `Cdt`, `C1Z`, `C10V` | `org.acra.ACRA` in `X/180`, `X/WKG`, `X/G06` (eigener Check; Rolle pro Datei nicht aufgelöst) | nein | nur wenn `org.acra` im Classpath liegt (`unknown`) | nur wenn gebündelt (`unknown`) |
| Signatur-Selbstcheck-Gate | `X/1dT` `A00(Context)J` (Versionsfenster plus SHA-1 des Signing-Zertifikats), Aufrufer `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; 2.26.41.6 `AbstractC38241gg` | nicht neu aufgelöst | nein | nein (Stock-Signatur) | wahrscheinlich (neu signiert), `inferred`; kein Gate-Zweig ändert das Verhalten |
| Install-Quelle (`com.android.vending`) | `CHH` in 2.26.41.6; nicht neu aufgelöst | | nein | nein | wahrscheinlich (Sideload), `inferred` |
| Root-/Emulator-/Custom-ROM-Flags | `X/00P` (`A0H` Root, `A0E` Emulator, `A0D` Custom ROM, `A0F` Test-Automation) | | nein | indirekt (ein gerooteter Host ist typisch), `inferred` | indirekt, `inferred` |
| `libwasafe.so` `WASafeSignalsPrepare` VM-/Emulator-Probe | Build mit 21.608 B; das Token-Feld trägt, welcher Check ausgelöst hat | gleiche Lib-Familie | nein (keine Lib läuft) | ja, als Stock-Lib im Prozess; Probes undekodiert | ja, wenn die Lib unverändert gebündelt ist (`unknown`) |
| Keystore-Attestation / `integrity_payload` | `integrity_payload` in `JniBridge`, `X/N4x`; `keystore_attestation` in `X/2HN`, `X/1o7` | `JniBridge`, `X/FV6`; `X/2GE`, `X/1nR` | nicht ausgeführt; Auslassung für den Server sichtbar | läuft wie Stock | läuft; eine andere Signing-Identität kann die Attestation beeinflussen (`unknown`) |
| Hook-Framework- oder Mod-Paket-Strings | keine | keine | n/a | keine | keine |
| WFAC-Ban-UI | `WfacBanActivity` (`smali_classes10`), `X/Hy9`-Helper, drei `ban_violation_*`-Extras | gleiche Form | rendert nur Server-Werte | gleich | gleich |

Die in dieser Tabelle gesehene Klassen-ID-Rotation (`X/Gsl` -> `X/EfQ`, `X/KfA` -> `X/N4x`, `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`, `Cdt`/`X/OXo`) ist der Grund, warum namensbasierte Hooks einen Resolver brauchen (WAEnhancer) und warum Repacks pro Basisversion neu gebaut werden müssen (`inferred`).

---

## 7. Wichtige Unterscheidungen

| Do not confuse | Fact |
|----------------|------|
| Protokoll-Client (zapo, Baileys) vs Mod (WAEnhancer) vs Repack (FaWhatsApp) | andere Schicht ersetzt: nichts von der Stock-App / hookt sich hinein / eine modifizierte Kopie davon; die Menge dessen, was die Stock-Seite beobachten kann, unterscheidet sich entsprechend (§6) |
| `is_whatsapp_plus_user` vs eine Mod-Allowlist | eine reflektive Klassen-Probe auf eine Crash-Reporter-Bibliothek; eine Liste von Mod-Paketnamen existiert nicht |
| Stanza-Logging durch ein Hook-Modul vs Brechen von E2E | das Modul liest Stanzas, nachdem der Client sie entschlüsselt hat; die Kryptografie wird nicht angegriffen |
| zapos Beschreibung des Protokolls vs WhatsApp-Evidenz | die zapo-Docs sind der Bericht eines Drittanbieters; hier wurde nur die Präsenz von Konstanten geprüft |
| Fehlende Erkennung eines Repacks vs ein unsichtbares Repack | Stock-Code benennt keinen Mod; Telemetrie (Signatur, Install-Quelle, ACRA, WASafe) existiert weiterhin, und die serverseitige Verwendung ist `unknown` |
| Rein lokale Features (Chat-Editing, Ghost-Mode-Stores) vs Wire-Verhalten | das dokumentierte Fake-Chat-Feature hat keine Netzwerk-Evidenz; der Ghost-Modus ändert, was gesendet wird (Presence), ist also prinzipiell auf Protokollebene beobachtbar (`inferred`) |
| „Not found“ | bedeutet abwesend im in der Zeile genannten Build (2.27.2.2 Consumer und Business), keine Aussage über den Server |

---

## 8. Flow: was Stock-Code pro Artefakt sieht

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. Hinweise / Grenzen

Scope und Methode:

- Nur statische Analyse. Es wurde kein Traffic beobachtet, kein Mod ausgeführt, nichts ist `tested`.
- zapo ist durch Dokumentation belegt, nicht durch seinen Code; WAEnhancer durch On-Device-Artefakte und Stock-Build-Absence-Sweeps, nicht durch den Code des Mods; FaWhatsApp durch eine einzelne frühere Analyse eines APK, das nicht im Research archive liegt.
- Die FaWhatsApp-Notiz des Research archive endet mit einer Anleitung, das lokale Chat-Editing-Feature in einem anderen Client nachzubauen. Dieser Teil wird absichtlich nicht übernommen; dieser Report bleibt beschreibend.
- Absence-Ergebnisse beziehen sich auf Smali, Assets, res und Manifest der apktool-Bäume von 2.27.2.2 Consumer und Business (eigener Check: Mod-Paket- und Feature-Literale; Research archive: die breitere Identifier-Liste plus die 89 extrahierten Libs). Die Absence eines Strings beweist nicht die Absence eines Checks, insbesondere nachdem `libwasafe.so` begonnen hat, Strings zur Laufzeit zu dekodieren.
- In diesem Durchlauf erneut verifiziert: Absence von `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `wppenhacer`, `waenhancer`, `sammods_rtfc`, `isFCE`; Präsenz von `org.acra.ACRA` (3 Dateien je Build), `is_whatsapp_plus_user` (1 Datei je Build), `Noise_XX_25519_AESGCM_SHA256` (1 Datei je Build). Alles andere stammt aus dem Research archive mit der dort genannten Version.

Unbekannte und unverifizierte Punkte:

| # | Item | Why |
|---|------|-----|
| 1 | Welche Upstream-`zapo-js`-Version der Docs-Snapshot (2026-08-28) beschreibt, und wie sie sich verhält | nur Docs; kein Code oder Laufzeit |
| 2 | Ob eine mit zapo gepairte Session vom Server anders behandelt wird als andere Companions | statisch nicht beobachtbar; nicht getestet |
| 3 | zapo-Store-, API- und Migrations-Aussagen | beschreiben eine Bibliothek, nicht WhatsApp |
| 4 | App-State-Kanal-Aussagen in zapos Docs gegenüber 2.27.2.2 | im Research archive-Durchlauf nicht neu geprüft |
| 5 | Media-Key-Schedule und HMAC gegenüber zapos Beschreibung | nur Primitive vorhanden |
| 6 | Ob sich die acht Send-Taxonomie-Proto-Nachrichten in 2.27.2.2 geändert haben | Diff-Einträge nicht inspiziert |
| 7 | Die WAEnhancer-Version, seine Hook-Ziele und sein eigenes Anti-Detection-Verhalten | Mod-Quellcode/-Binary nicht analysiert |
| 8 | Ob WAEnhancer oder ein GB-Familien-Build `org.acra.ACRA` mitliefert (würde die eine Heuristik auslösen) | kein Live-Mod-Build geprüft |
| 9 | Ob `sender_key_bucketing_rollback.xml` vom Mod oder vom Stock geschrieben wird | Datei- und Key-Namen sind keine Literale im Stock |
| 10 | Was die 10 `libwasafe.so`-Checks und 39 verschlüsselten Strings prüfen | Klartexte nicht wiederhergestellt |
| 11 | Native-seitige Hook-/Mod-Erkennung in den 63 geänderten Libs | nur nach Identifiern durchsucht |
| 12 | Welche Stock-Probes in `com.fawhatsapp` überleben und ob seine Signatur oder Install-Quelle eine Server-Entscheidung ändert | APK nicht erneut geöffnet; Server-Seite nicht beobachtbar |
| 13 | Leser des FaWhatsApp-Richtungs-Flags und das Verhalten von nativem `sendAMsg` | besitzende Klasse ließ sich nicht dekompilieren; Native-Libs nicht disassembliert |
| 14 | Ob Stock-Code auf einen lokal gefälschten Nachrichten-Datensatz reagiert | nicht untersucht |
| 15 | Serverseitige Verwendung von `is_whatsapp_plus_user`, Signatur-Mismatch, Install-Quelle, Root und WASafe-Zustand als Ban- oder Trust-Inputs | serverseitig |
| 16 | WAM-IDs 6251 / 10255 und der Install-Quelle-Halter in 2.27.2.2 | nicht neu aufgelöst |
| 17 | Business-Build-Rollen der drei `org.acra.ACRA`-Dateien (`X/180`, `X/WKG`, `X/G06`) | Präsenz geprüft, Rollen nicht aufgelöst |
| 18 | Ob der Stock-abgeleitete Kern von FaWhatsApp einem bestimmten Stock-Build entspricht | Versionsmarker ist nur ein Dateiname |
