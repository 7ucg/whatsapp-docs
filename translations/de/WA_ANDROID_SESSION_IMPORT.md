<!-- src-sha1: 304f436a9863f0d3eb75930acfdc537e40e9cee7 -->
# WhatsApp Android Session Import — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** `keystore.xml` Noise-Static-Key-Speicherung (zwei Schutzvarianten), der passwortbasierte Entschlüsselungsalgorithmus, das `axolotl.db`-Signal-State-Layout, die vollständige Feld-Zuordnung von einem Android-Datenroot zu einem Primärgerät-Auth-State, das Primary-Login-Authentifizierungsmodell, und was sich durch 2.27.2.2 geändert hat (oder nicht)

---

## 1. Overview

WhatsApp Androids eigenes Account-Session-Material — das Noise-Static-Keypair, die Signal-Identity/Prekeys, Registrierungsdaten — liegt vollständig im privaten Datenroot der App (`/data/data/com.whatsapp/`), nicht hinter einem rein serverseitigen Secret. Dieser Report dokumentiert, aus statischer Analyse, was gespeichert wird, in welchem Format, und wie ein `found`-Tier-Leser (jemand mit Zugriff auf diesen Datenroot) jeden Wert rekonstruiert, so wie `WA_LOCAL_STORAGE.md` §5.1 es zuerst live gegen ein reales Gerät verifiziert hat. Umfang hier ist **der Speicher-/Crypto-Mechanismus und die Feld-Zuordnung**, keine Anleitung zum Handeln mit dem Account eines anderen — alle Evidenz stammt vom eigenen Datenroot eines Geräteinhabers.

| Entität | Rolle | Wo |
|---|---|---|
| Noise-Static-Keypair (`noiseKey`) | authentifiziert den Client beim Chat-Server während des Noise-XX-Handshakes ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) | `shared_prefs/keystore.xml` |
| Signal-Identity-Key, Registration-ID | libsignal Account-Identität | `databases/axolotl.db`, Zeile `identities` `recipient_id=-1` |
| Signed Prekey | libsignal `SignedPreKeyRecordStructure` | `databases/axolotl.db`, `signed_prekeys` |
| Sessions / One-Time-Prekeys / Sender-Keys | E2E-Ratchet-State mit Peers und Gruppen | `databases/axolotl.db` |
| Registrierungsidentität (Nummer, LID, Routing) | serverseitige Adressierung | `files/me`, `shared_prefs/*light.xml`, Pref `routing_info` |

Dies ist ein eigenständiges Thema gegenüber **Linked-Device-Pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)): Pairing provisioniert ein *neues* Companion-Gerät via QR/Code und die `account`/`advSecretKey`-ADV-Identität. Dieser Report behandelt das direkte Lesen des *bereits existierenden* Primärgeräte-eigenen, bereits registrierten Materials von der Disk — kein Pairing-Handshake involviert.

> **Risiko-Hinweis** (übernommen aus dem `tested`-Writeup des Research archive, `found`-Tier-Schlussfolgerung unberührt): dieses Material einem Nicht-Android-Client zu präsentieren, als wäre es ein Primärgerät, ist genau das Muster, das WhatsApps Anti-Abuse-Heuristiken erkennen sollen ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md)); realistische Konsequenz ist ein Ban oder erzwungenes Logout dieser Nummer. Dieser Report beschreibt den Mechanismus wie gefunden, nicht als empfohlenen Workflow.

---

## 2. `keystore.xml`: zwei Noise-Static-Key-Schutzvarianten

`found`, beide Builds analysiert (2.26.36.1-Baseline, re-bestätigt bei 2.27.2.2 — §10).

| Pref-Key | Array-Typ | Backing-Klasse (2.27.2.2) | Backing-Klasse (ältere Builds) | Schutz | Offline lesbar |
|---|---|---|---|---|---|
| `client_static_keypair_enc` | `0` | — (Pfad unverändert) | `C40291k6` | AES/GCM, Key in **AndroidKeyStore** (`aes_auth_key`-Alias, TEE-gebunden) | nein — braucht On-Device-Extraktion (Root + Keystore/Frida-Hook) |
| `client_static_keypair_pwd_enc` | `2` | `X/18W` (parst), `X/18c` (Crypto), `X/18b` (orchestriert) | `C18270m9` / `C18240m6` → `C18260m8` | passwortbasiert (PBKDF2 + AES-OFB, geräteunabhängig) | **ja** |
| `can_user_android_key_store` | boolean | `X/18W` | — | wählt, welche der beiden Varianten aktiv ist | — |

`can_user_android_key_store=false` ⇒ die PWD-Variante ist aktiv und der Key ist aus einer kalten Kopie des Datenroots allein offline entschlüsselbar; `true` ⇒ der Key verlässt nie das TEE und diese Methode greift nicht.

---

## 3. PWD-Varianten-Entschlüsselungsalgorithmus

`found` (statische Herleitung, beide Builds); der Algorithmus und das Byte-Layout wurden zusätzlich `tested` gegen den eigenen Datenroot eines echten, registrierten Accounts bei 2.26.36.1 bestätigt in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — siehe dort für die vollständige ausgearbeitete Herleitung und den Self-Consistency-Proof (X25519-Round-Trip + Curve25519-Clamp-Check); Werte werden hier nicht reproduziert.

### 3.1 JSON-Array-Format

`client_static_keypair_pwd_enc` enthält ein JSON-Array `[version, ciphertext, iv, salt, suffix]`:

| Index | Feld | Inhalt | Länge |
|---|---|---|---|
| `[0]` | version | literal `2` | — |
| `[1]` | ciphertext | AES-OFB-Output | 64 B |
| `[2]` | iv | OFB-IV | 16 B |
| `[3]` | salt | PBKDF2-Salt | 4 B |
| `[4]` | password suffix | bleibt als roher Base64-String erhalten, **nicht dekodiert** | 22 Zeichen |

### 3.2 KDF und Cipher

```
password      = <app-fixed prefix string> + array[4]      # concatenation, then UTF-8 encode
key           = PBKDF2(HMAC-SHA1, UTF8(password), salt=array[3], iterations=16, dkLen=16 bytes)
plaintext(64) = AES-128/OFB/NoPadding(key, iv=array[2]).decrypt(array[1])
noiseKey      = { private: plaintext[0:32], public: plaintext[32:64] }   # libsignal keypair split
```

Der app-feste Password-Prefix ist selbst in der APK obfuskiert als roher String, pro Zeichen XOR'd mit `0x12` (18). Er muss pro APK-Version neu aus der besitzenden Klasse's rohem String-Constant extrahiert werden — siehe §10 für die besitzende Klasse bei 2.27.2.2.

---

## 4. Feld-Zuordnung: Android-Datenroot → Primärgeräte-Auth-State

`found` sofern nicht anders vermerkt; die Live-Feld-für-Feld-Migration (inklusive der `session`/`pre-key`-Konvertierung) wurde `tested` bei 2.26.36.1 in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state).

| Zielfeld | Android-Quelle | Format / Hinweis |
|---|---|---|
| `noiseKey` `{private, public}` | `keystore.xml` → entschlüsseln gemäß §3 | 32+32 B, private vor-geclampt |
| `signedIdentityKey` `{private, public}` | `axolotl.db` `identities WHERE recipient_id=-1` | `public_key` 33 B (`0x05`-Prefix, auf 32 B kürzen), `private_key` 32 B |
| `registrationId` | `axolotl.db` `identities.registration_id` | integer |
| `signedPreKey` `{keyPair, signature, keyId}` | `axolotl.db` `signed_prekeys.record` | libsignal-Protobuf, §5 |
| Account-ID / LID / Ländercode | `files/me`, `shared_prefs/*light.xml` | serverseitige Adressierungs-Identifikatoren |
| `routingInfo` | Pref `routing_info` (base64) | opaker Blob, ≤256 B ([WA_NOISE_TRANSPORT.md §3.1](WA_NOISE_TRANSPORT.md)) |
| server-static (Handshake-Default) | Pref `server_static_public` | aktueller Server-Static-Noise-Key, wie zuletzt von diesem Gerät gesehen |
| `registered`-Flag | n/a | beim Import auf true gesetzt — selbst kein gespeichertes Feld |
| `account` (ADV Signed Device Identity), `advSecretKey` | n/a | **nicht erforderlich** für Primary-Login — §7 |

`files/key` (158 B, Java-serialisiert) ist der lokale Backup-Encryption-Key für crypt15-Backups von `msgstore.db`/`wa.db` ([WA_LOCAL_STORAGE.md §7](WA_LOCAL_STORAGE.md)) — unabhängig vom Login, nicht Teil dieser Zuordnung.

---

## 5. `signed_prekeys.record`: `SignedPreKeyRecordStructure`

`found` (Feldnummern/Typen); das Byte-Layout selbst ist ein **libsignal**-eigenes Protobuf, nicht Teil der WA-`.proto`-Extraktionspipeline ([WA_RE_METHODOLOGY.md](WA_RE_METHODOLOGY.md)) und nicht von dem 2.27.2.2-Proto-Diff abgedeckt — Layout-Recheck bei 2.27.2.2 ist `unknown` (§13).

| Feld | # | Typ | Inhalt |
|---|---|---|---|
| id | 1 | uint32 | Prekey-ID |
| publicKey | 2 | bytes(33) | `0x05`-Prefix + 32 B Public Key |
| privateKey | 3 | bytes(32) | Private Key |
| signature | 4 | bytes(64) | Signatur der 33-Byte-Public-Key-Form, durch den Identity-Key |
| timestamp | 5 | fixed64 (LE) | Millisekunden |

---

## 6. Signal-E2E-State-Migration (`axolotl.db` → Session-Store)

`tested` bei 2.26.36.1 (Live-Migration von 13 Sessions + 2405 Prekeys, alle laden als offene Sessions neu — [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) für das Schema, aus dem diese Zeilen stammen).

| `axolotl.db`-Tabelle | Ziel-Store-Eintrag | Format | Migrationsstatus |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | byte-identisch zu einem serialisierten libsignal `SessionRecord` | direkte Kopie |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | Protobuf → `{private(32), public(32, strip 0x05)}` | direkt, mit Unwrap |
| `sender_keys` | `sender-key` | Ziel-Stores wollen typischerweise `JSON(SenderKeyRecord.serialize())`, nicht den rohen libsignal-Record, den `axolotl.db` hält | **nicht migriert** im getesteten Lauf — Gruppen-Sessions heilen stattdessen über SKDM-Distribution |
| `identities` (Peer-Zeilen) | — | Trust-on-First-Use; kein explizites „trusted"-Flag zu importieren | nicht benötigt |

Address-Mapping: `recipient_account_type` `0` = PN (`@s.whatsapp.net`, Domain-Typ 0), `1` = LID (`@lid`, Domain-Typ 1); eine Signal-Protocol-Adresse wird als `<user>[_<domainType>]` und `.{device}` gebaut.

---

## 7. Primary-Login braucht weder `account` noch `advSecretKey`

`found` (Android-Seite, per Cross-Reference): der ADV-Signed-Device-Identity-Verifizierungspfad (`configureSuccessfulPairing`-artige Logik) gehört ausschließlich zum **Companion-Linking** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)), ein eigenständiger Codepfad gegenüber der Primary-Authentifizierung. Ein Primärgerät authentifiziert sich rein über den **Noise-XX-Handshake mit `noiseKey`** ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) plus der registrierten Telefonnummer im `ClientPayload`. Jedes Feld, das dieser Handshake braucht, ist gemäß §4 allein aus dem Datenroot herleitbar — kein serverseitiger Companion-State muss rekonstruiert werden.

Die spezifische Behauptung, dass der Login-Payload-Builder eines externen (Nicht-WhatsApp) mobile-artigen Clients kein `account`/`advSecretKey`-Feld sendet, betrifft Code außerhalb der WhatsApp-APK und wird hier **nicht** re-verifiziert — Tier `unknown`, außerhalb des statischen Analyse-Umfangs dieses Repos (§13).

---

## 8. Checkliste vor dem Import (frischer Datenroot-Dump)

Operativ relevant, `found`/prozedural — gilt für einen frischen Dump des eigenen Geräts, nicht den eines Dritten:

1. **Welche Keystore-Variante?** `client_static_keypair_pwd_enc` vorhanden + `can_user_android_key_store=false` → §3 greift. Nur `client_static_keypair_enc` + `can_user_android_key_store=true` → Key ist TEE-gebunden, nicht aus einem kalten Dump lösbar.
2. **APK-Version-Match?** Die Password-Prefix-Konstante (§3.2) gehört zu einer bestimmten Klasse pro Build; neu extrahieren aus der APK, die zur installierten Version des gedumpten Geräts passt, nicht aus einem unverwandten Build.
3. **Jeden Wert live neu lesen** — Ciphertext/IV/Salt/Suffix, Identity, Registration-ID, Prekey, Routing-Info sind alle pro Account/pro Gerät; keiner davon ist eine feste Konstante.

---

## 9. Operative Hinweise

- `w:auth:key` ist der Android-Pref-/Rotations-Tag für den Noise-Static-Key (`AuthKeyRotationManager`-artige Rotation). WhatsApp rotiert diesen Key; ein Import muss immer das **aktuelle** `client_static_keypair_pwd_enc` lesen, nicht eine veraltete Kopie.
- `msgstore.db`/`wa.db` (Chat-Verlauf/Kontakte) sind für Login oder E2E-Session-Kontinuität nicht erforderlich — optional, separater Import.
- `advSecretKey`/`account` sind nur relevant, wenn die importierte Identität selbst **Companions linken** muss, was außerhalb des reinen Primary-Betriebs liegt.

---

## 10. 2.27.2.2-Re-Verifikation

`found` sofern nicht markiert. Gegen die lokalen 2.27.2.2-apktool-Trees per String/Verhalten neu geprüft (Klassennamen rotieren pro Build; die 2.26.36.1-era-IDs `C18240m6`/`C18260m8`/`C18270m9`/`C0UI` existieren in 2.27.2.2 nicht mehr). Kein zugehöriger Eintrag im 2.27.2.2-Proto-Diff (37 geändert / 16 unmatched) oder im GraphQL/MEX-doc_id-Diff — dieses Thema hat keine zugehörigen `doc_id`s (es ist lokale On-Device-Crypto, keine GraphQL/MEX-Oberfläche; im Gegensatz zu [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)).

| Behauptung | Verdikt | Tier | 2.27.2.2-Klasse (alte ID) |
|---|---|---|---|
| Pref-Keys `client_static_keypair_pwd_enc` / `_enc` / `can_user_android_key_store` weiterhin vorhanden | bestätigt | `found` | `X/18W` |
| AndroidKeyStore-Variante weiterhin aliasiert als `aes_auth_key` | bestätigt | `found` | `X/18W` |
| JSON-Array-Format `[version, ct, iv, salt, suffix]`, Dispatch auf `version==2` | bestätigt, gleiche Index-Logik | `found` | `X/1iW` (war `C18260m8`) |
| PBKDF2 `HmacSHA1And8BIT`, 16 Iterationen, 128-Bit-Key | bestätigt | `found` | `X/18c` (war inline in `C18260m8`) |
| Cipher AES/OFB/NoPadding, 16 B IV, 4 B Salt | bestätigt | `found` | `X/18c` |
| Password = fester App-Prefix + array[4] (undekodierter Base64-Suffix) | bestätigt | `found` | `X/18b` → `X/18c` |
| App-Password-Prefix **rohe Bytes unverändert** über 2.26.36.1 → 2.27.2.2 (nur besitzende Klasse umbenannt, `X/0UI.A0X` → `LX/0qC;->A0Y`) | bestätigt; grenzt die allgemeine Annahme „Prefix rotiert pro Version" für diesen spezifischen Prefix ein | `found` | `LX/0qC;->A0Y` (war `X/0UI.A0X`) |
| XOR-18-String-Deobfuskierungs-Helper weiterhin vorhanden | bestätigt | `found` | `X/0qC.A00` |
| PWD-Decrypt-Orchestrierung weiterhin vorhanden, Klasse umbenannt | bestätigt | `found` | `X/18c.A02` (war `C18270m9.A02`) |
| `w:auth:key`-Rotations-Tag weiterhin vorhanden | bestätigt | `found` | `X/1TK` |
| `axolotl.db`-bezogene Strings (`signed_prekeys`, `identities`, `sender_keys`, `routing_info`, `server_static_public`) weiterhin referenziert | bestätigt | `found` | `JniBridge` + mehrere `X/*` |
| `SignedPreKeyRecordStructure`-Feld-Layout (§5) unverändert | nicht unabhängig neu geprüft | `unknown`/`inferred` | — libsignal-eigenes Protobuf, außerhalb des WA-Proto-Diffs |
| Nicht-WhatsApp-Login-Payload-Builder sendet kein `account`/`advSecretKey` (§7) | nicht neu geprüft, außerhalb des Repo-Umfangs | `unknown` | — externer Code, nicht Teil der APK |

---

## 11. Abgrenzungen

| Dieses Thema | Nicht zu verwechseln mit |
|---|---|
| Lesen des *eigenen, bereits ausgestellten* Static-Keys/Signal-States eines Primärgeräts von der Disk | **Linked-Device-Pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) — Provisionierung eines *neuen* Companions via QR/Pair-Code und ADV-Identity-Exchange |
| `noiseKey` = das Noise-**Static**-Keypair, das bei jedem Handshake verwendet wird | die **ephemeren** Noise-XX-Handshake-Keys, pro Verbindung generiert ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) |
| `keystore.xml` passwortbasierter (Typ-2) Local-Crypto-Key-Wrap | serverseitiges **Account-Passwort / OPAQUE**-Login (`#PWD_WA`) in [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) — unabhängiges Credential, gleicher Repo-Bereich |
| `files/key` (lokaler Backup-Encryption-Key für `msgstore.db`/`wa.db`) | der Noise-Static-Key — anderer Zweck, andere Datei, nicht für Login benötigt |

---

## 12. Notizen / Grenzen

- Die gesamte Analyse hier ist statisch (APK/Smali/String-Inspektion); die einzigen Punkte, die dieser Report aus einem **Live**-Test zieht, sind die explizit mit `tested` markierten in §3, §4 und §6, alle beschränkt auf WhatsApp **2.26.36.1** und vollständig dokumentiert (mit dem Live-Proof) in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — hier nicht wiederholt, um diesen Abschnitt nicht zu duplizieren.
- Reale Session-Werte (Keys, Telefonnummer, LID, Registration-ID, Routing-Info-Bytes) aus dem ausgearbeiteten Beispiel des Research archive sind absichtlich **nicht reproduziert** in diesem Report (gemäß Repo-Policy: keine echten Account-Daten).
- `SignedPreKeyRecordStructure`'s exaktes Feld-Layout (§5) ist `unknown`/`inferred` bei 2.27.2.2 — es ist ein libsignal-internes Protobuf außerhalb der WA-`.proto`-Extraktion dieses Repos und außerhalb des 2.27.2.2-Proto-Diffs; diesen Durchgang nicht unabhängig re-verifiziert.
- Die Behauptung in §7 über den Login-Payload-Inhalt eines externen, Nicht-WhatsApp-Clients ist hier `unknown` — sie beschreibt Code außerhalb der WhatsApp-APK und liegt außerhalb des statischen Analyse-Umfangs dieses Repos; nur enthalten, weil die Research archive-Evidenz sie zitiert, um zu erklären, warum `account`/`advSecretKey` den Primary-Login nicht blockieren.
- Die AndroidKeyStore-gebundene Variante (`client_static_keypair_enc`, §2) wird nicht weiter analysiert — die Extraktion eines TEE-gebundenen Keys erfordert On-Device-/Root-Level-Tooling, außerhalb der statischen APK-Analyse.
- Keine GraphQL/MEX-`doc_id`s gelten für dieses Thema (bestätigt gegen den 2.27.2.2-Katalog von [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)) — der Mechanismus ist vollständig lokale On-Device-Crypto und SQLite-Speicherung, keine Wire-/GraphQL-Oberfläche.
- Diesen Durchgang nicht re-verifiziert: ob die *Lage* der App-Password-Prefix-Konstante (im Gegensatz zu ihrem Byte-Wert, bei §10 als unverändert bestätigt) über 2.27.2.2 hinaus bei weiteren Builds stabil bleibt — Research archive-Guidance ist, sie immer pro Zielversion neu zu extrahieren.
