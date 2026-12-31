<!-- src-sha1: 9ac0aeae0f85e804ff5ab7d0438508b5e39e4fbd -->
# WhatsApp Linked-Device Pairing — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-17
**Umfang:** Primärgerät-Seite des Companion-Pairings, QR-Flow, Telefonnummer-/Pair-Code-Flow, `pair-device`- und `pair-success`-Stanzas, Schlüsselmaterial, ADV Signed Device Identity und Key-Index-Liste, Geräteliste und Limits, Unlink, Fehlerfälle, Baileys-Vergleich

---

## 1. Was es technisch ist

Ein Linked Device (Companion) ist ein zweiter Endpunkt desselben Accounts. Das primäre Telefon autorisiert es, indem es eine ADV- (Account Device Verification) signierte Identität über den Identity-Key des Companions erzeugt. Alle Aussagen beruhen auf statischer Analyse der dekompilierten APK; nichts wurde auf der Leitung mitgeschnitten. Tier: **found** = im Code gelesen, **inferred** = aus Code gefolgert, **unknown** = nicht aufgelöst.

Obfuskierte Namen sind pro Build und wurden in 2.26.41.6 aus stabilen Strings neu aufgelöst. Der Berichtstext ist 2.26.41.6; eine teilweise Re-Verifikation in 2.27.2.2 (Consumer, statisch, 2026-12-31) ist inline markiert und in 1.1 zusammengefasst; der Header wird nicht angehoben, da 5.2, 6.2, 8.x und 9.5-9.6 nicht neu gelesen wurden.

| Entität | Name in 2.26.41.6 | Rolle |
|--------|----------------|------|
| QR/Pair-Orchestrator | `C45850K0w` (Log-Präfix `CompanionDeviceQrHandler`) | parst QR, baut ADV-Protos, sendet `pair-device` |
| `pair-device`-IQ-Builder | `RunnableC46606KYf` | baut die IQ |
| `pair-device` Request/Response-Helper | `KRI` (`devicePairRequest/*`) | sendet, retried, parst `device` / `companion-props` / Retry-Hinweise |
| Error-Router | `C44661Jem` | mappt Server-Fehlercode auf UI-Callback |
| QR-String-Parser | `C45741Jxy` → `C45423Jrn` | QR-Payload zu Pairing-Daten |
| Geparste Pairing-Daten | `C44423JaU` | Ref, Companion-Keys, ADV-Secret, Plattform |
| ADV-Util | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId, Key-Index, Timestamp, Key-Index-Liste bauen und signieren |
| Key-Index-Listen-Updater | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | pusht signierte Liste zum Server |
| ADV-Verifier | `C24230w2` (`DeviceADVInfoHandler`) | verifiziert auf der Leitung gesehene Identities und Listen |
| Geräteliste-Notification-Handler | anonyme Klasse in `C1S0` (`DeviceUpdateNotificationHandler`), `RunnableC29334CoL` | `devices`-Notification |
| Link-Code-Notification-Handler | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | Notification-ID 252 |
| Link-Code-Manager (primär) | `KZ3` (Code-Eingabe, `primary_hello`), `KYB` (`companion_finish`), `C10L`, `C77` | Pair-Code-Flow |
| Link-Code-Crypto-Util | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF, PBKDF2, Base32 |
| Device-Manager | `C0XQ` (`companion-device-manager`) | Liste, Logout |
| Remove-Helper | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| Signal-Curve-Wrapper | `C38851hm` | `org.whispersystems.curve25519`-Provider "best" |
| ADV-Proto-Klassen | `C25815BBy`, `C25792BBb`, `C25785BAt`, `C25786BAu`, `BCB` | siehe Abschnitt 5 |
| DeviceProps | `C43105IrG` (Enum `EnumC25120ArW`) | `companion-props` im `pair-device`-Ergebnis |
| Client-Props | `C43107IrI` | `client-props`-Kindknoten |
| Account-/Verschlüsselungstyp | `EnumC32116E1o` | `E2EE` 0, `HOSTED` 1, `NON_E2EE` 2 |

Drei Entry-Modi existieren in der primären UI (`EnumC26221BZl`): `QR_CODE`, `PHONE_NUMBER_AND_CODE`, `EXTERNAL_DEEPLINK_QR_CODE` (found; 2.27.2.2: alle drei Namen weiterhin in `X/Pv4` vorhanden).

Dieselbe APK enthält auch den Code für die Companion-Rolle bei der Registrierung (State-Machine `C0YS`, `companion/registration/*`-Logs). Das liegt außerhalb des Umfangs; nur die Teile, die nötig sind, um zu erklären, was die primäre Seite empfängt, werden beschrieben (Abschnitt 9.6).

### 1.1 Namenskarte für 2.27.2.2 (Consumer, per Strings neu aufgelöst; found)

Jede obfuskierte ID in diesem Bericht ist eine 2.26.41.6-ID, sofern nicht anders markiert; IDs rotieren pro Build, und mehrere 2.26.41.6-IDs benennen in 2.27.2.2 inzwischen fremde Klassen (z. B. existieren `LX/R9f`, `LX/RAN`, `LX/RA1`, `LX/RUe`, sind aber nicht die Silent-Linking-Messages). Neu aufgelöste IDs, über den zitierten String gematcht, nicht über die Position:

| Rolle (2.26.41.6-ID) | 2.27.2.2-ID | Gematcht über |
|---------------------|-------------|------------|
| QR-/Pair-Orchestrator (`C45850K0w`) | `X/R1N` | `CompanionDeviceQrHandler/handleQrCode/invalid qr code, missing companion identity key or adv secret`, `Hosted pairing is not supported`, `startPairDevice invalid local ts`, 32000-ms-Timeout (`0x7d00`) |
| `pair-device`-IQ-Builder (`RunnableC46606KYf`) | `X/RRi` | `defense mode friction triggered`, `pairing for hosted device is not supported on the consumer build`; Flags **29500** (`0x733c`), **18193** (`0x4711`), **28161** (`0x6e01`) hier gelesen |
| `pair-device`-Request/Result-Helper (`KRI`) | `X/RIx` | `retry-after-challenges`, `retry-with-method`, `shortcake-with-passkeys`, `companion_qr_origin_source`, `retry-ts`, `encryption-metadata`, `client-props`; Result-Code 219 (`0xdb`), `ttl` 432000 s (`0x69780`), Retry-Delay 3000 ms x 3.0 |
| QR-String-Parser (`C45741Jxy`) | `X/QxU` | `linked_devices#`, `invalid ref` |
| ADV-Util / Key-Index-List-Updater / Verifier (`C24270w6` / `C24250w4` / `C24230w2`) | `X/14v` / `X/14u` / `X/14s` | `CompanionDeviceAdvUtil`, `getTimestampSec invalid ts` / Flag **477** (`0x1dd`), `key index list update fails for more than 5 times` / `fail to verify account signature`, `advTimestampMismatch`, `incoming key-index not matching local state` |
| Device-Listen-Notification-Handler (anonyme Klasse in `C1S0`) | `X/14r` (`unknown type of device notification`), `SyncDeviceNotificationRunnable` = `X/F6x` | Strings |
| Link-Code-Notification-Handler (`C10J`) / Hello- und `primary_hello`-Seite (`KZ3`) / `companion_finish`-Verarbeitung (`KYB`) / Link-Code-Util (`K1T`) | `X/17f` / `X/RRw` / `X/RQr` / `X/QzP` | `LinkCodeCompanionRegNotificationHandler`, `companion_finish`; `companion hello is null or expired`; `primary identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted`; `CompanionRegWithLinkCodeUtil`, PBKDF2 bei `QzP.A02` |
| Remove-Helper (`C28905Ch6`) | `X/JgR` | `DeviceRemoveRequestProtocolHelper`, `remove-companion-device`, 32000 ms |
| Fehler-Router (`C44661Jem`) | `X/RMO` / `X/RMN` (Callbacks `onCompanionPlatformRestricted`, `onCompanionTooOld`) | `receive 465 error`; die Routing-Methode selbst nicht neu nachverfolgt |
| Devices-Tabellen-DDL (`C1h8`) | `X/29D` | `history_sync_config_protobuf` |
| DeviceProps / PlatformType (`C43105IrG` / `EnumC25120ArW`) | `X/28X` / `X/Q47` | `*_FIELD_NUMBER`-Konstanten; Ordinale `0x0`..`0x1e` |
| Client-Props (`C43107IrI`) | `X/PXB` | Proto-Felder (3.6) |
| Account-/Verschlüsselungstyp (`EnumC32116E1o`) / Entry-Modi (`EnumC26221BZl`) / QR-Plattform-Zeichen (`EnumC26332BbY`) | `X/DcO` (`A02` = HOSTED) / `X/Pv4` / `X/Pzi` | Hosted-Prüfung `(accountType == HOSTED) == (platform == 0x14)` in `R1N`; Enum-String-Tabellen |

In 2.27.2.2 nicht neu aufgelöst (mit ihren 2.26.41.6-IDs belassen): `C0XQ` Device-Manager, `C38851hm` Curve-Wrapper (die Stock-Klasse `org.whispersystems.curve25519.NativeCurve25519Provider` existiert weiterhin), die ADV-Proto-Klassen `C25815BBy` / `C25792BBb` / `C25785BAt` / `C25786BAu` / `BCB` (Feld-Layouts sind in 5.1 neu verifiziert), `AbstractC051108f`-Präfix-Konstanten.

In 2.27.2.2 neu verifiziert (statisch, `found`): QR-Parsing-Strings, `Canonical Ent Companion Nonce Encrypt` (`QzP`), `shortcake-passkey-handoff-v1` (`X/Qn0`), die Lokal-Check-Strings aus 3.2, das 5-Fehler-Limit und die Timeouts aus 5.3/7.1 (32000 ms), `pair-device`-Retry-Delay-Konstanten (3000 ms, Faktor 3.0; die Retry-Anzahl 3 wurde nicht neu gelesen), `ttl` 432000, Flags 477 / 3816 (`0xee8`, `X/17f`) / 15550 (`0x3cbe`) / 18193 / 28161 / 29500, `md_linked_devices_max_devices_limit`, `at_device_limit`, die ADV-Verifikations-Log-Strings aus 5.5, `device_id should be 99 for hosted device`, Link-Code-Alphabet, `invalid-primary-adv-key-length`, `pairing_handoff_proof`. Gefundene Änderungen sind inline mit (2.27.2.2) in 3.1, 3.6, 3.7, 5.2a, 6.3, 7.2, 9.3, 9.3a, 9.3b und 9.3c markiert.

---

## 2. Pairing-Pfade im Überblick

| Pfad | Trigger auf dem Primärgerät | Primärgerät sendet | Secret, das Primärgerät und Companion verbindet |
|------|--------------------|---------------|----------------------------------------|
| QR | Scan von `https://wa.me/settings/linked_devices#<payload>` (oder `whatsapp://settings/linked_devices#<payload>`) | `iq xmlns=md` `pair-device` | `adv secret` aus QR-Feld 4 |
| Telefonnummer + Code | `notification` `link_code_companion_reg` Stage `companion_hello`, Nutzer tippt 8-stelligen Code | `primary_hello`, später (nach `companion_finish`) dieselbe `pair-device` | `adv secret`, abgeleitet aus zwei X25519-Ergebnissen plus einem Zufallswert (Abschnitt 4.4) |

Beide Pfade konvergieren auf ein `C44423JaU`-Objekt und eine `pair-device`-IQ (found: `KYB` baut `C44423JaU` aus dem `companion_finish`-Bundle mit demselben Konstruktor `C45850K0w.A01`, den auch der QR-Pfad nutzt).

---

## 3. QR-Flow (primäre Seite)

### 3.1 QR-Payload

`C45741Jxy.A01` entfernt das Präfix `https://wa.me/settings/linked_devices#` bzw. `whatsapp://settings/linked_devices#` und URL-dekodiert den Rest. `A02` splittet bei `,` (found):

| Idx | Inhalt | Encoding | Verwendung |
|-----|---------|----------|-----|
| 0 | `ref` | string | Pairing-Referenz; ein Ref mit Präfix `CAPI_` wird abgelehnt (`invalid ref`) |
| 1 | Public Key des Companions | base64 | wird als `pub-key` gesendet, Salt für den Nonce-Key (3.4). Name inferred: Noise-Static-Key (`companion_server_auth_key_pub` im Code-Pfad) |
| 2 | Identity-Key des Companions | base64, 32 Byte, Parser hängt `0x05` voran (Curve25519-Typ) | wird von der Account-Signatur signiert |
| 3 | `adv secret` | base64 | HMAC-Key für den ADV-Wrapper |
| 4 | Plattform-Code (optional) | ein Zeichen | mappt auf einen Plattformtyp; `j` = Hosted Device |

- Weniger als 3 Teile: `qrData/processQR/error/invalid_code parts`. Fehlender Identity-Key oder adv secret (altes 3-Feld-QR): `invalid qr code, missing companion identity key or adv secret` → lokaler Code **-9**.
- Plattform-Zeichen-Tabelle (unabhängig von `EnumC26221BZl`, `EnumC26332BbY`): `0` UNKNOWN, `1` CHROME, `2` EDGE, `3` FIREFOX, `4` IE, `5` OPERA, `6` SAFARI, `7` DESKTOP, `8` UWP, `9` OTHER_WEB, `a` IOS_TABLET, `b` IOS_PHONE, `c` IOS_CATALYST, `d` ANDROID_TABLET, `e` ANDROID_PHONE, `f` ANDROID_AMBIGUOUS, `g` WEAR_OS, `i` AR_DEVICE, `j` HOSTED_DEVICE, `k` VR, `l` SMARTGLASSES, `n` WAIL_WAI, `o` WAIL_ALEXA (found). (2.27.2.2: die Tabelle in `X/Pzi` hat zusätzlich `h` AR_WRIST (zwischen `g` und `i`; in der obigen Liste nicht enthalten) und `p` AUTOMOTIVE nach `o`; `m` ist unbenutzt; die 2.26.41.6-Liste oben ist ansonsten unverändert, found.) Es wird nur für die Hosted-Prüfung und Logging genutzt (3.2).

### 3.2 Lokale Checks, bevor irgendetwas gesendet wird

| Check | Code | Lokaler Code |
|-------|------|------------|
| QR hat Identity-Key und adv secret | `C45850K0w.A01` | -9 |
| Hosted-Flag konsistent: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| anderes Pairing läuft bereits (`kri.A0N`, oder Companion-Device-Manager beschäftigt) | `A04` | -17 |
| lokaler ADV-Timestamp gültig (`C24270w6.A00() != -1`) | `A04` | -8 |
| Hosted-Companion | `A04`: `Hosted pairing is not supported` | -10 |
| Defense-Mode-Friction nötig | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (Retry mit Challenges) |

Hosted Pairing ist client-seitig in diesem Build blockiert (`pairing for hosted device is not supported on the consumer build`).

### 3.3 Vor der IQ: Syncd-Cleanup und Key-Index

1. Ist der Syncd-State dirty (`sync-manager/shouldCleanUpSyncdOnPairing`), räumt die App zuerst Syncd auf und macht dann weiter (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (in `RunnableC46617KYr`):
   - keine gespeicherte rawId oder Index: neue zufällige rawId, Index 1;
   - keine Companions verbunden: `rawId + 1`, Index bleibt 1;
   - Companions existieren: `currentIndex + 1`; bei Overflow rawId + 1 und alle Geräte werden ausgeloggt (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (Abschnitt 5.4).

### 3.4 Was gebaut wird

In `C45850K0w.A00`, mit `E` = Identity-Key des Companions (32 B, roh), `P` = primäres Identity-Key-Paar (Curve25519), `S` = adv secret:

| Schritt | Operation | Tier |
|------|-----------|------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | Account-Signatur = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`; Präfix `06 00` (hosted `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` bleibt leer: der Companion fügt sie hinzu) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = serialisierter Schritt 3, hmac = HMAC-SHA256(key = S, data = Bytes von Schritt 3), accountType}`; bei Hosted sind die Daten `06 05 ‖ bytes` | found |
| 5 | `BCB` (ADVKeyIndexList) aus `C24270w6.A01`, signiert von `A02` → `ADVSignedKeyIndexList` (5.3) | found |
| 6 | Nonce-Key `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 B)`, als `pem`-Kindknoten verpackt | found (Herleitung); Zweck inferred |
| 7 | optional `encryption-metadata` (`C38898Gvq`): `encrypted_key`, `nonce`, `encrypted_data`, `auth_tag`, von `AuthProofHelper` (Account-Passwort-Verschlüsselung, Label `rsa2048`) | found (Struktur); was damit bewiesen wird ist unknown |
| 8 | optional `client-props` (`C43107IrI`, Abschnitt 3.6) | found |

Detail zu Schritt 6: Der `pem`-Knoten trägt die Label `version=1`, `algorithm=rsa2048`, `ttl ts_s = 5 Tage`, `key_id=1`, aber sein Kindknoten enthält `key.getEncoded()` der 32-Byte-HKDF-Ausgabe (`SecretKeySpec`-Algorithmus `AES-GCM`). Label und Inhalt passen nicht zusammen; warum ist unknown. Server-Nutzung ist inferred (Server verschlüsselt eine Pro-Device-Nonce für den Companion; vgl. Spalte `companion_meta_nonce`).

### 3.5 Die `pair-device`-IQ (primär → Server)

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <pair-device>
    <ref>…</ref>                                    <!-- QR field 0 -->
    <pub-key>…</pub-key>                            <!-- QR field 1 -->
    <device-identity>ADVSignedDeviceIdentityHMAC</device-identity>
    <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
    <client-props>…</client-props>                  <!-- optional -->
    <pem version="1" algorithm="rsa2048"><pem>…</pem><ttl ts_s="432000"/><key_id>1</key_id></pem>
    <encryption-metadata version="1" algorithm="rsa2048">…</encryption-metadata>   <!-- optional -->
    <companion_qr_origin_source>1|2</companion_qr_origin_source>
    <challenges><supported><friction variant="1"/><passkey-create/></supported>
                <completed>…</completed></challenges>                              <!-- optional -->
  </pair-device>
</iq>
```

Found: alle Kindknoten-Namen, Wert des `ts`-Attributs (der Timestamp der Key-Index-Liste), Timeout **32000 ms** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source` ist `1` für Entry-Value 3 und `2` für Entry-Value 5 (Bedeutung der Entry-Ints unknown). Exakte Reihenfolge der Kindknoten und der `companion_qr_origin_source`-Zweig sind durch den Decompiler teilweise verstümmelt; Reihenfolge als unverifiziert behandeln.

### 3.6 `client-props` (`C43107IrI`)

| Feld | Nummer | Typ | Gesetzt wenn |
|-------|--------|------|----------|
| `isChatDbLidMigrated` | **1** | bool | Chat-DB-LID-Migration abgeschlossen |
| `isSyncdPureLidSession` | **2** | bool | Syncd-Pure-LID-Flag gesetzt |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | Recovery-Flag |
| `isHsThumbnailSyncEnabled` | **4** | bool | History-Sync-Thumbnail-Flag |
| `subscriptionSyncPayload` | **5** | bytes | gebaut wenn md-Sync aktiviert (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | Bot-JID-DB migriert |
| `companionAddPeerPayload` | **7** | bytes | (2.27.2.2, found: Feld in `X/PXB`; im 2.26.45.10-Proto vorhanden, in 2.26.41.6 nicht; was es füllt, ist nicht nachverfolgt) |
| `isCompanionRegistrationFgsEnabled` | **8** | bool | (2.27.2.2, found: Feld existiert, seit 2.26.45.10; der Name deutet auf ein Foreground-Service-Flag für die Companion-Registrierung hin, inferred) |
| `isCompanionPairingProgressUiEnabled` | **10** | bool | (2.27.2.2, found: Feld existiert, seit 2.26.47.6; der Name deutet auf ein Pairing-Fortschritts-UI-Flag hin, inferred; Feld 9 ist nicht definiert) |

### 3.7 Ergebnisverarbeitung (`KRI.CFS`)

Kindknoten des Erfolgsergebnisses (found):

| Kindknoten | Verwendung |
|-------|-----|
| `device` Attr `jid` | die neue Companion-`DeviceJid`; Device-ID **99** wird auf den Hosted-Plattform-Eintrag gemappt |
| `companion-props` | `DeviceProps`-Proto (`C43105IrG`): `os` **1** (string), `version` **2** (message), `platformType` **3** (enum), `requireFullSync` **4** (bool), `historySyncConfig` **5** (message); (2.27.2.2: zusätzlich `deviceName` **6**, string; Felder 1-6 in `X/28X` neu verifiziert, found) |
| `retry-ts` Attr `ts` | Server fordert einen neueren Timestamp; App wiederholt (`RunnableC46585KXj`) |
| `retry-after-challenges` | Kindknoten `friction` (Attr `variant`, muss `1` sein, optional `location` "lat,lon") oder `passkey-create` (Attr `created`) |
| `retry-with-method` | Kindknoten `qr-code` oder `shortcake-with-passkeys`; ist letzterer vorhanden, wird der 32-Byte-Handoff-Key (HKDF aus adv secret, info `shortcake-passkey-handoff-v1`) gespeichert (`PairingHandoffKeyHolder`), gegated über ein Abprop (2.27.2.2: String und Key-Holder neu verifiziert; der Key gated später das Flag `handoffSkip`, 9.3c) |

Bei Erfolg speichert die App den `CJY`-Device-Record (zufälliger 24-Byte-Base64-String, `adv_key_index` = aktueller Index, `requireFullSync`), speichert den Timestamp der Key-Index-Liste als `adv_timestamp_sec` (`C24270w6.A05`) und startet den History-Sync-State (`C8N`).

Zustellungsfehler (`Bog`): bis zu **3** Retries, Delay `3000 * 3^(n-1)` ms (3 s, 9 s, 27 s), falls das Retry-Flag gesetzt ist (found); danach Error-Callback.

---

## 4. Telefonnummer-/Pair-Code-Flow (primäre Seite)

### 4.1 Schritte

| # | Richtung | Stanza / Aktion | Klasse |
|---|-----------|-----------------|-------|
| 1 | Companion → Server → Primär | `notification` `link_code_companion_reg`, `stage=companion_hello` | `C10J` (ID 252) |
| 2 | Primär | speichert Hello, zeigt Push-Notification → `CompanionHelloConfirmationActivity` / Code-Eingabe-Screen | `C10J`, `C77`, `JYJ` |
| 3 | Nutzer | tippt den 8-stelligen Code | `LinkedDevicesEnterCodeActivity` |
| 4 | Primär → Server | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (Timeout 120000 ms) |
| 5 | Server → Primär | `notification` `stage=companion_finish` | `C10J` → `KYB` Fall 0 |
| 6 | Primär → Server | `pair-device`-IQ (Abschnitt 3.5) | `C45850K0w` |
| 7 | andere Stages | `refresh_code` (Primär fragt nach Code-Refresh, Attr `force_manual_refresh`) | `C10J` |

### 4.2 `companion_hello`-Notification (found)

| Kindknoten | Verwendung |
|-------|-----|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | ephemerer X25519-Key des Companions, mit dem Code verpackt (4.3) |
| `companion_server_auth_key_pub` | wird später zum `pub-key` in `pair-device` |
| `link_code_pairing_ref` | Session-Ref (String) |
| `companion_platform_id` | Plattform-ID-String |
| `companion_platform_display` | Anzeigename |
| Attr `should_show_push_notification` | `true` → Push-Notification |

Gespeicherter State (`C77`/`CE4`, SharedPrefs-JSON `companion_reg_with_link_code_companion_hello_info_json`): Ref, Plattform-ID, verpackter Key, Server-Auth-Key, Ablauf `now + min(360000, flag 3816 * 1000)` ms. Abgelaufenes oder fehlendes Hello → "companion hello is null or expired" (UI-State 2). Ein neueres Hello mit anderer Ref stornieren die vorherige Ref (`KRJ.A00(oldRef, "true")`).

### 4.3 Code- und Wrap-Crypto (found)

| Item | Wert |
|------|-------|
| Code | 5 Zufallsbytes → 8 Zeichen, 5 Bit jeweils, Alphabet `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 Symbole, kein `0 I O U`) (`K1T.A00`, generiert vom Companion) |
| Code → Key | PBKDF2-HMAC-SHA256, **131072** Iterationen, 256 Bit, Passwort = Code-Zeichen, Salt = erste 32 Bytes des verpackten Blobs (`K1T.A02`) |
| Verpackter ephemerer Key | `[salt 32 ‖ IV 16 ‖ AES-256-CTR-Ciphertext]`, Plaintext = 32-Byte-X25519-Public-Key; Länge muss ≥ 48 sein |
| Antwort des Primärgeräts | das Primärgerät erzeugt sein eigenes ephemeres Key-Paar, verpackt dessen Public Key auf dieselbe Weise (frisches 32-B-Salt, 16-B-IV, derselbe Code) |

### 4.4 `primary_hello` und `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

Kindknoten der `companion_finish`-Notification: `link_code_pairing_wrapped_key_bundle`, `companion_identity_public`, `link_code_pairing_ref`. Verarbeitung auf dem Primärgerät in `KYB` Fall 0:

1. `eph = X25519(primary eph priv, companion eph pub)` (gespeichert zum Zeitpunkt von `primary_hello`).
2. Bundle-Layout `[salt 32 ‖ nonce 12 ‖ AES-256-GCM-Ciphertext+Tag]`, mindestens 44 Bytes.
3. Key = HKDF-SHA256(salt = Bundle-Salt, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 B).
4. Plaintext = `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)`.
5. Checks: der primäre Identity-Key muss dem eigenen Identity-Key entsprechen; der Companion-Identity-Key muss `companion_identity_public` aus der Notification entsprechen; sonst wird die Ref verworfen und die UI erhält einen Error-State.
6. `adv secret = HKDF-SHA256(salt = 32 Null-Bytes, IKM = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", 32 B)` (`K1T.A03`).
7. Handoff-Key = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (auch in `C44423JaU` gespeichert).
8. `C44423JaU` wird gebaut mit `pub-key` = `companion_server_auth_key_pub`, Companion-Identity, adv secret → dieselbe `pair-device`-IQ wie beim QR-Flow.

Die äußere ephemere ECDH existiert (sie ist der HKDF-IKM von Schritt 3). Eine Notiz aus einem früheren Build sagte "no ECDH in this stage"; das ist für diesen Build falsch.

Fehlermarker auf der primären Seite: `getCompanionPairingDataOnCompanionFinish ref not exists`, `decryption fail`, `primary identity doesn't match`, `companion identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. ADV Signed Device Identity

### 5.1 Proto-Felder (found, aus den Lite-Proto-Layout-Strings)

| Message | Klasse | Feld | Nummer | Typ |
|---------|-------|-------|--------|------|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (vom Companion gesetzt) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | packed uint32 |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (nur hosted) |

Feldnummern und Wire-Types stammen aus den generierten Message-Infos; Namen stimmen mit den kanonischen ADV-Messages überein. Enum-Namen: `EnumC32116E1o`-Werte E2EE 0, HOSTED 1, NON_E2EE 2.

### 5.2 Signatur-Präfixe und Algorithmen

| Präfix | Konstante | Signierte/MAC-geschützte Daten | Signierer | Tier |
|--------|----------|---------------------|--------|------|
| `06 00` | `AbstractC051108f.A0F` | Account-Signatur: `‖ details ‖ companion identity pub` | primärer Identity-Key | found |
| `06 05` | `A0G` | Hosted-Variante der Account-Signatur; wird auch den HMAC-Daten für Hosted vorangestellt | primärer Identity-Key / adv secret | found |
| `06 01` | `A0H` | Device-Signatur: `‖ details ‖ companion identity pub ‖ accountSignatureKey` | Identity-Key des Companions | found (Verify-Seite) |
| `06 06` | `A0I` | Hosted-Variante der Device-Signatur | Identity-Key des Companions | found (Verify-Seite) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | primärer Identity-Key | found |
| `06 07` | `A0K` | Non-E2EE-("Hybrid")-Attestation (`AeaUtils`), kein Key-Index-Listen-Präfix | primärer Identity-Key | found |

- Signatur-Primitive: `C38851hm.A00("best")` lädt `org.whispersystems.curve25519.OpportunisticCurve25519Provider`; `A03` = `calculateSignature(random 64 B, priv, msg)`, `A01` = `verifySignature` (64-Byte-Signatur), `A02` = `calculateAgreement`. Keys sind 32 Bytes mit Typ-Byte `5`. Also Curve25519-Signaturen der Signal-curve25519-Library (XEdDSA-artig, inferred aus der Library, nicht aus dem Algorithmusnamen). Die Wahl des Providers (native vs. Java) wird zur Laufzeit entschieden (unknown, welcher auf einem gegebenen Gerät genutzt wird).
- HMAC: `HmacSHA256` über `javax.crypto.Mac` (`AbstractC38971i1.A00`).

#### 5.2a Signaturalgorithmus native bestätigt — `oxidized-curve25519` / XEdDSA (native Dekompilierung, Build 2.26.36.1, found)

§5.2 benennt die Primitive nur aus dem Laden des Providers auf Java-Seite und markiert "XEdDSA-artig" als inferred aus der Library-Wahl, nicht aus dem Algorithmusnamen. Native Dekompilierung von `libwhatsapp.so` (2.26.36.1) löst dies unabhängig auf und hebt den Signaturalgorithmus von ADV `accountSignature`/`deviceSignature` und `ADVSignedKeyIndexList` auf **found-Tier**: es ist **XEdDSA über Curve25519**.

WhatsApp liefert eine zweite, bisher nicht dokumentierte native Curve25519-Implementierung — `oxidized-curve25519`, eine Rust-Library, getrennt vom `org.whispersystems.curve25519`-Stack in §5.2 (`C38851hm`/`OpportunisticCurve25519Provider`) und vom klassischen nativen `libcurve25519.so`. Sie ist JNI-registriert als `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`). Eingebettete Rust-Source-Path-Strings im Binary benennen den Algorithmus direkt:

| Source-Path (found String) | Inhalt |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — die X25519→Ed25519-Signaturkonstruktion (Signals Schema) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | Eine Verifiable Random Function (VRF), ebenfalls von derselben Lib exponiert |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | Elligator2-Punkt-Encoding-Map |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | Zugrundeliegende Field/Point-Arithmetik: **curve25519-dalek 4.1.3** |

(Geändert seit 2.26.36.1, Native-Lib-Delta, found per `nm -D`/Strings, ohne Dekompilierung: In 2.26.49.6 ist der Export `OxidizedCurve25519_nativeRegister` aus `libwhatsapp.so` verschwunden, und der `oxidized-curve25519`-Crate (`xeddsa_sign`/`xeddsa_verify`, `curve25519-dalek 4.1.3`) liegt in `librust.so` und `libwhatsappmerged.so`; die 2.27.2.2-`librust.so` hat weiterhin `liboxidized_curve25519_jni.so` und `VEdDSA_25519_SHA512_Elligator2`, `ed25519-dalek 2.2.0` entfällt. Die Adresse `@0x001124fd` oben gilt nur für 2.26.36.1. Die Sign/Verify-Verdrahtung wurde in 2.27.2.2 nicht neu geprüft.)

Plus String-Evidenz des Verify-Pfads (`VerifySignature: …`, `verifySignature`). Also: die ADV-Account-/Device-Signaturen (`06 00`/`06 01`/`06 05`/`06 06`) und die Key-Index-Listen-Signatur (`06 02`) laufen über **XEdDSA über Curve25519**, aufgebaut auf `oxidized-curve25519` / `curve25519-dalek 4.1.3` — found, nicht inferred-aus-Konvention.

**Weiterhin unknown** (durch diesen nativen Pass nicht aufgelöst): die exakten Call-Sites, die diese native Lib mit dem ADV-Signing/-Verification-Code (`C24270w6`/`C24230w2`) verbinden, wurden nicht nachverfolgt. Es bleibt `inferred`, nicht `found`, dass die ADV-Kette gerade `oxidized-curve25519` aufruft und nicht einen anderen Curve25519/XEdDSA-Codepfad im selben Binary — `oxidized-curve25519` ist einfach die einzige Lib in `libwhatsapp.so`, deren Strings XEdDSA benennen. Ob sich die Laufzeit-"best"-Provider-Wahl aus §5.2 (`C38851hm`, native vs. Java) je zu dieser Lib hin auflöst oder ein unverbundener Codepfad ist, ist ebenfalls nicht nachverfolgt. Die Link-Code → IKM-Ableitung (welches Secret den HKDF in §4.3 füttert) bleibt unknown und ist von diesem Befund unabhängig.

### 5.3 Key-Index-Liste

`C24270w6.A01` baut `ADVKeyIndexList`; `validIndexes` ist eine Menge aus (found): einem Eintrag für den primären Slot (Wert 0, wenn nicht im Companion-Modus; Branch-Bedingung inferred), dem `adv_key_index` jedes gespeicherten Companions (`CJY.A07`) und `currentIndex`. `A02` signiert `06 02 ‖ details`.

`C24250w4.A00` pusht sie als:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

Timeout 32000 ms. Gate `A02`: Flag **477** ungleich null, Companions vorhanden (oder Companion-Modus), nicht im Companion-Modus. Bei Fehlschlag wird `adv_key_index_list_update_retry_count` erhöht; über **5** loggt die App `adv-key-index-list-update … fails for more than 5 times` und loggt alle Companions aus (`C24270w6.A03`). Erfolg löscht die Zähler (`A05`).

### 5.4 Timestamp-Regel (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`; `now` = NTP-korrigierte Uhr, `srv` = Serverzeit. `ts = max(srv falls |srv - now| <= 86400 sonst now, last + 1)`. Ist `last + 1 > now + 86400`, ist der Wert ungültig (-1, geloggt `getTimestampSec invalid ts`), was Pairing mit lokalem Code -8 blockiert. Monoton pro Account (found).

### 5.5 Verifikation auf der Leitung (`C24230w2`)

Für jede Device-Identity, die das Primärgerät sieht (eigene und die von Kontakten), prüft es in dieser Reihenfolge (found):

1. primärer Identity-Key bekannt (gespeichert, oder `accountSignatureKey` aus der Liste), sonst `no primary key`;
2. Companion-Identity-Key parst (`0x05`+32 B), sonst `invalid companion public key`;
3. Account-Signatur über `prefix ‖ details ‖ companion identity`, sonst `fail to verify account signature`;
4. Device-Signatur über `06 01 ‖ details ‖ companion identity ‖ accountSignatureKey` (hosted `06 06`), sonst wird das Gerät abgelehnt;
5. Key-Index-Liste: Signatur über `06 02 ‖ details` mit dem primären Key; der `adv timestamp` der Liste muss konsistent sein (`advTimestampMismatch`, `advListTimestampInvalid`); ein nicht passender eingehender Key-Index setzt den lokalen State zurück (`incoming key-index not matching local state, resetting`); ein größerer Index für dasselbe bereits vorhandene Gerät entfernt den älteren Eintrag (`filterDeviceWithKeyIndexList`).

---

## 6. Geräteliste, Record und Limits

### 6.1 `devices`-Notification (Primärgerät empfängt)

`notification` mit Kindknoten `add` oder `remove` (alles andere: `unknown type of device notification`). Attribute und Kindknoten (found): `device_hash`, optional `device_lid_hash` plus `lid`, `device`-Einträge (JID, Key-Index), optional `key-index-list` (bytes, Attr `ts`, `expected_ts`). Trägt die Notification das Attr `offline`, wird der Nutzer für späteren Sync eingereiht; sonst läuft ein Sync-Job (`SyncDeviceNotificationRunnable`). Die Liste wird nur akzeptiert, wenn ihr Timestamp nicht älter ist als das gespeicherte `adv_timestamp_sec` (sonst `local ts is larger than notification one`).

### 6.2 Gespeicherter Device-Record (`devices`-Tabelle, `C1h8`)

| Gruppe | Spalten (found) |
|-------|-----------------|
| Identität | `device_id`, `platform_type`, `device_os`, `adv_key_index`, `companion_meta_nonce`, `instrumentation_device_id`, `nickname`, `place_name` |
| Zeit | `last_active`, `login_time`, `logout_time` |
| Sync | `full_sync_required`, `full_sync_days_limit`, `full_sync_size_mb_limit`, `recent_sync_days_limit`, `storage_quota_mb`, `inline_initial_hist_sync_payload_enabled`, `history_sync_config_protobuf`, `history_sync_access_type`, `on_demand_ready` |
| Fähigkeit | `support_hosted_group_msg`, `support_biz_hosted_msg`, `support_group_history`, `support_call_log_history`, `support_message_association`, `support_add_on_history_sync_migration`, `support_guest_chat`, `support_bot_user_agent_chat_history`, `support_fbid_bot_chat_history`, `support_manus_history`, `support_hatch_history`, `support_cag_reactions_and_polls_history`, `support_recent_sync_chunk_message_tuning`, `supported_bot_channel_fbids` |

`platform_type`-Werte stammen aus `companion-props.platformType` (`EnumC25120ArW`): 0 UNKNOWN, 1 CHROME, 2 FIREFOX, 3 IE, 4 OPERA, 5 SAFARI, 6 EDGE, 7 DESKTOP, 8 IPAD, 9 ANDROID_TABLET, 10 OHANA, 11 ALOHA, 12 CATALINA, 13 TCL_TV, 14 IOS_PHONE, 15 IOS_CATALYST, 16 ANDROID_PHONE, 17 ANDROID_AMBIGUOUS, 18 WEAR_OS, 19 AR_WRIST, 20 AR_DEVICE, 21 UWP, 22 VR, 23 CLOUD_API, 24 SMARTGLASSES, 25 WAIL, 26 WASS, 27 BUSINESS_BACK_OFFICE, 28 WAIL_WAI, 29 WAIL_ALEXA, 30 AUTOMOTIVE (found).

### 6.3 Limits und Flags

| Flag / Item | Bedeutung | Tier |
|-------------|---------|------|
| **15550** | Integer: maximale Anzahl Linked Devices (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max` blockiert "Gerät verknüpfen"; der QR-Scanner erhält zusätzlich `at_device_limit`; `OrbitCompanionLinkActivity` verweigert bei Erreichen) | found (Verwendung); Standardwert unknown (server-ausgeliefertes Abprop); Metrik-Feld `md_linked_devices_max_devices_limit` existiert |
| **3816** | Sekunden, die `companion_hello` gültig bleibt, gekappt bei 360 s | found |
| **477** | Gate (ungleich null) für Key-Index-Listen-Updates | found |
| **18193** | fügt `friction` (variant 1) zu den beworbenen `challenges/supported` hinzu | found (Verwendung); Wirkung auf den Server unknown |
| **28161** | fügt die zweite beworbene Challenge hinzu (`passkey-create`) | inferred-Mapping (Decompiler verlor den Branch) |
| **29500** | Hosted-Pairing-Gate im Defense-Mode-Check genutzt | found (gelesen), Bedeutung inferred |
| **31019** | fügt Attr `exclude_hosted_companion=true` zu Remove-All für manche Gründe hinzu | found (2.26.41.6); geändert in 2.27.2.2: der String `exclude_hosted_companion` fehlt im gesamten 2.27.2.2-Baum, und der Remove-All-Builder (`X/JgR`) sendet nur `all` und `reason` (found). Prop `0x792b` (31019) wird weiterhin an anderer Stelle gelesen (`X/0E0`, `X/07U`); seine aktuelle Verwendung ist unknown |

Ob der Server das Limit unabhängig vom Client-Check durchsetzt, ist unknown. Das Primärgerät hat im hier gelesenen Code kein client-seitiges Inactivity-Timeout für Companions; server-seitiges Expiry inaktiver Companions ist unknown.

---

## 7. Unlink (primäre Seite)

### 7.1 Einzelnes Gerät

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`, Timeout 32000 ms. Das Ergebnis kann den Kindknoten `coex_token` tragen (an den Coexistence-Handler übergeben). Zustellungsfehler oder Error rufen den Failure-Callback mit Code -1 auf (found).

### 7.2 Alle Geräte

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

(Geändert in 2.27.2.2: das Attribut `exclude_hosted_companion` ist weg, der IQ lautet `<remove-companion-device all="true" reason="…"/>`, found in `X/JgR`.)

Eine leere lokale Liste führt direkt zum Success-Callback. Im Code gesehene Reason-Strings: `user_initiated`, `unknown_companion`, `invalid_adv_status`, `lid_migration_peer_sync_limit_exceeded`, `lid_migration_peer_sync_message_failed`, `lid_migration_missing_mappings_in_peer_sync_message` (found; Liste kann länger sein, der Source-Ausdruck ist abgeschnitten). (2.27.2.2: `user_initiated`, `unknown_companion`, `invalid_adv_status` erneut gefunden; die drei `lid_migration_*`-Strings sind im 2.27.2.2-Baum nicht vorhanden, found per rg über Smali, Assets und res.)

### 7.3 Automatische Unlink-Trigger (found)

| Trigger | Grund |
|---------|--------|
| Key-Index-Listen-Update mehr als 5-mal fehlgeschlagen | `adv-key-index-list-update`, logout all |
| Key-Index-Overflow | `A03`-Reset |
| ungültiger ADV-Status / unbekannter Companion (`KZD` Fall 43) | `invalid_adv_status` |
| Hosted ↔ E2EE Account-Typ-Übergang | wirft alle Geräte raus (`handleADVMetadata`-Log) |
| Server sendet `devices`-Notification Typ `remove` | lokaler Record entfernt (inferred) |
| Nutzeraktion im Linked-Devices-Screen / `EavesdropMonitor/disconnectDevice` | `user_initiated` (found für den Monitor; UI-Pfad inferred) |

Account-Entfernung als Ganzes (`urn:xmpp:whatsapp:account` `remove`) ist eine andere IQ und steht in keinem Zusammenhang mit Companion-Unlink.

---

## 8. Fehlerfälle

### 8.1 Von `C44661Jem.A01` behandelte Server-Codes

| Code | Callback | UI | Tier |
|------|----------|----|------|
| **465** | `Blp` → `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` → `onCompanionTooOld` | "companion too old"-State | found |
| 404 / 405 / 443 / 445 | generisch `C2w` | String-Mapping `C44648JeY`: 405 und 443 haben eigene Texte; 404/405/443/445 teilen sich einen Titel | found (Strings nach ID); exakte Bedeutung von 404/443/445 unknown |
| andere | generisch `C2w` | pair failed | found |

`InstrumentationAuthActivity` benennt Result-Codes 1 `CONSUMER_SMB_CROSS_PAIRING`, 2 `UNSUPPORTED_PRIMARY_VERSION`, 3 `INVALID_QR_CODE`, 4 `COMPANION_PLATFORM_RESTRICTED`, 5 `COMPANION_TOO_OLD`, 6 `MAX_DEVICE_LIMIT_REACHED`, sonst `PAIRING_FAILED` (found). Das Mapping von Server-405 auf den Consumer/SMB-Fall ist inferred aus der String-ID.

### 8.2 Lokale Codes

| Code | Ursache | Fix |
|------|-------|-----|
| -8 | lokaler ADV-Timestamp ungültig (Uhr vs. letzter gespeicherter ts + 1) | Geräteuhr korrigieren; UI-String "invalid device time" |
| -9 | QR fehlt Identity-Key / adv secret | aktuellen QR verwenden |
| -10 | Hosted Pairing auf Consumer-Build | n/a |
| -13 | Plattform- vs. Hosted-Flag-Mismatch | n/a |
| -17 | anderes Pairing läuft | warten; Request lebt bis zu 32 s |
| -20 | Server fordert Challenges (`retry-after-challenges`) | Friction-/Passkey-Challenge abschließen |
| -1 | Remove-Request nicht gesendet oder fehlgeschlagen | wiederholen |

### 8.3 Link-Code-Fehlschläge

| Symptom (Log) | Ursache |
|---------------|-------|
| `companion hello is null or expired` | Code nach Ablauf eingetippt (Flag 3816, max. 360 s) |
| `decryption fail` (hello) | falscher Code (PBKDF2-Key unterscheidet sich; AES-CTR hat kein Tag, ein falscher Code liefert also Garbage-Key, erst bei späteren Schritten erkannt; inferred) |
| `primary identity doesn't match` | Bundle wurde für einen anderen primären Key gebaut |
| `companion identity doesn't match` | Notification und Bundle widersprechen sich |
| `invalid-primary-adv-key-length` / `adv public key is 0` | Companion-Rollen-Checks am ephemeren Key des Primärgeräts |

---

## 9. Wichtige Unterscheidungen

### 9.1 Nicht verwechseln

| A | B |
|---|---|
| `pair-device`, gesendet vom **Primärgerät** (dieser Report) | `pair-device`, **empfangen** von einer App in Companion-Rolle (Handler `AbstractC40501kw`, ID 242, trägt Refs für den QR) |
| `ADVSignedDeviceIdentity` (signiert, kein HMAC) | `ADVSignedDeviceIdentityHMAC` (der in `device-identity` gesendete Wrapper) |
| `device-identity`-Kindknoten von `pair-device` (HMAC-Wrapper) | `device-identity`-Kindknoten in ausgehenden Message-Stanzas (Account-Identity, von einem Companion angehängt; Pref `adv_signed_identity`) |
| Account-Signatur (primärer Key, Präfix `06 00`) | Device-Signatur (Companion-Key, Präfix `06 01`) |
| Key-Index-Listen-Präfix `06 02` | `06 07` (Non-E2EE-Attestation) |
| QR `pub-key` / `companion_server_auth_key_pub` | Identity-Key des Companions (der, der die Account-Signatur erhält) |
| `rawId` (accountweite ID, die bei Reset wechselt) | `keyIndex` (pro Companion) |
| QR-Plattform-Zeichen (`EnumC26332BbY`) | Wire-`DeviceProps.platformType` (`EnumC25120ArW`), andere Nummerierung |

### 9.2 Hosted Device

JID-Device-ID **99** (`device_id should be 99 for hosted device`), Registrierungs-/Unpair-Marker `hosted_device_pairing`, Signatur-Präfixe `06 05` / `06 06`, `exclude_hosted_companion`. Das Primärgerät verweigert in diesem Build das Pairing eines Hosted Device (lokal -10). Alles über diese Strings hinaus ist unknown.

### 9.3 Shortcake

`retry-with-method` kann `shortcake-with-passkeys` listen; die App speichert dann einen Handoff-Key und wechselt die UI. `ShortcakeJni` exponiert `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` und `nativeResponderStart/Finish` (found). Das Handshake-Transkript ist native und wurde hier nicht dekompiliert: unknown. (2.27.2.2: `ShortcakeJni`-Konstanten neu verifiziert, `MLKEM768_PUBLIC_KEY_SIZE=0x4a0`, `CIPHERTEXT=0x440`, `SHARED_SECRET=0x20`, `PRIVATE_KEY=0x40`, `SAS_SIZE=0x20`, `SESSION_KEY_SIZE=0x20`, `MESSAGE_TWO_SIZE=0x482`, `RESPONDER_STATE_SIZE=0x985`; eine zweite Klasse `ShortcakePqJni` trägt den CRSC-v3-PQ-Flow, siehe 9.3c; die Natives sind aus `libwhatsapp.so` ausgezogen, siehe 9.3b.)

#### 9.3a Silent Linking — Tethered-/Peripheral-Companion-Pairing + Epochen-Migration (neu in 2.26.45.10, found)

Ein **vierter** Pairing-Mechanismus, enger als die drei oben (klassisches ADV/QR, Pair-Code/CRSC, Hosted Device): Silent Linking von **Tethered-/Peripheral-Companions** — Wearables und Smart Glasses, `DeviceProps.platformType` `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES`. Package `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`, `SilentLinkingSessionManager$Session`).

**"Silent" bedeutet kein QR-Scan, nicht keine Nutzerinteraktion.** Telemetrie-Strings (found) zeigen einen Short-Code-Bestätigungsflow: `"code displayed to user"` → `"user confirmed code on primary"` → `"companion registration start"`. Das Peripheral zeigt einen Short Code an, und der Nutzer bestätigt ihn auf dem Telefon — dasselbe User-Presence-Modell wie beim Pair-Code-Flow (§4), nur ohne das QR-Bild. Einstiegspunkt ist die Post-Call-Wearable-Upsell-UI (`PostCallWearableUpsellBottomSheet`, `com.whatsapp.calling.wearableupsell`), die in `SilentLinkingVerificationActivity` führt (`android:exported="false"`, nur intern, kein Deep Link). (Geändert in 2.27.2.2: im Consumer-Baum existiert weder eine Klasse noch ein Manifest-Eintrag namens `SilentLinkingVerificationActivity`, found per rg; das Package `silentlinking` enthält weiterhin `SilentLinkingNativeRegistration` und `SilentLinkingSessionManager$Session`, das Upsell-Sheet referenziert weiterhin die Session, und die Telemetrie-Strings lauten jetzt `LinkingFlowTelemetryLogger/code displayed to user`, `…/user confirmed code on primary`, `…/companion registration start` in `X/R2G`. Was die Activity ersetzt hat, ist unknown. Separat ist `InstrumentationAuthActivity` `exported="true"` mit Trusted-Caller-Prüfung und behandelt die Modi `PERIPHERAL`, `VERIFICATION_CODE` und `REVERSE_QR_CODE`, der ältere Modus `SILENT_QR_CODE` wird als eingestellt abgelehnt; Research archive `Etc/dev-beta-features-2.27.2.2` g13, found.) Der Trigger ist reiner Client-UI-Vorgang: weder `AlarmManager`/`WorkManager` noch ein Server-Push-Einstiegspunkt wurde in einer der beiden Klassen gefunden, und keine `unlink`-/`unpair`-/"existing device"-Logik taucht irgendwo in ihnen auf — das baut eine Verbindung auf, es entfernt keine im Stillen.

`SilentLinkingNativeRegistration` least einen Registrierungs-Slot vom bestehenden CRSC-v2/v3-Seitenkanal (`CompanionRegOverSideChannelV2Manager`/`V3Manager`, dieselbe Infrastruktur wie §4; 2.27.2.2: nur `CompanionRegOverSideChannelV3Manager` und `CRSCManager` existieren als Klassen, die Klasse `V2Manager` fehlt, und nur die Marker-Strings `CRSCV2_SET_ENCRYPTED_PAIRING_REQUEST`/`CRSCV2_GET_REF` bleiben in `X/1z5`; ob sie in diesem Build entfernt wurde, ist unknown), um die resultierende Identity-Registrierung zu transportieren. Der eigentliche Companion-Key-Exchange ist eine separate, bisher nicht dokumentierte Protobuf-Familie:

**Shortcake-RPC-Envelope-Familie** (found, Feldnamen/-nummern aus Smali, nicht unabhängig zu Java dekompiliert). Die Klassen-IDs unten sind 2.26.45.10-IDs. 2.27.2.2: IDs rotiert, die alten IDs sind fremde Klassen; per Feld-Layout im extrahierten Proto neu aufgelöst: `LX/RAN` ist jetzt `X/Xvo` (Felder 1-11 identisch, found), `LX/RA1` ist jetzt `X/PWk` (Felder 1-6 identisch, found), `LX/RUe` ist jetzt `X/Q3h` (`PERIPHERAL_PROPS_PLATFORM_UNKNOWN`/`_IOS`; `_ANDROID` nicht neu gelesen), HKDF-Labels `LX/SdB` ist jetzt `X/ZBi` (alle sieben Labels erneut gefunden), Migrationsfehler `LX/TIR` ist jetzt `X/ZnE`/`X/ZnT` (`Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`). Die beiden `oneof`-Envelopes `LX/R9f` und `LX/RAW` konnten nicht neu aufgelöst werden (die Extraktion benennt ihre Felder nicht; ihre Feldlisten unten gelten nur für 2.26.45.10, für 2.27.2.2 unverifiziert).

| Klasse | Rolle |
|-------|------|
| `LX/R9f` | Top-Level-`oneof`-Envelope: `protocolVersion`(1), `bootstrapAndHello`(2), `finishAndReady`(3), `peripheralAck`(4), `postCommitProofEnvelope`(5), `readinessRequestEnvelope`(6), `readinessResponseEnvelope`(7), `exactCleanupRequest`(8), `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1), `setupAttemptId`(2), `epochId`(3), `purpose`(4), `hnSignPub`(5), `hnEpoch1EphPub`(6, klassisches ECDH-Ephemeral), `hnMlkemPub`(7, ML-KEM-768-Public-Key), `protocolVersion`(8), `selectedCapabilities`(9), `migrationContextHash`(10), `hnDeviceSerial`(11) |
| `LX/RA1` | Signal-Ciphertext-verpacktes Envelope: `signalCiphertext`(1), `signalMessageType`(2), `peripheralHello`(3), `signalRequestId`(4), `companionAdvFingerprint`(5), `primarySignalPeerFingerprint`(6) — bindet den Handshake an den eigenen ADV-Identity-Fingerprint des Companions (§5) |
| `LX/RAW` | Zweites `oneof`-Envelope, Epochen-Migrations-Seite: `rpcRequest`(1), `rpcResponse`(2), `primaryReady`(3), `peripheralAck`(4), `rotationControl`(5), `requestStatus`(6), `migrationPostCommitProof`(7), `migrationStatusRequest`(8), `migrationStatusResponse`(9), `migrationProbeRequest`(10), `migrationProbeResponse`(11) |
| `LX/RUe` | Enum `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — das eigene OS des Peripherals |

`RAN.hnEpoch1EphPub` (klassisch) neben `RAN.hnMlkemPub` (ML-KEM-768) bestätigt einen **hybriden klassischen-ECDH + Post-Quantum-Key-Exchange**, nicht PQ-only. Das ist der **erste in diesem Report dokumentierte Post-Quantum-Crypto-Mechanismus**: ML-KEM-768 (FIPS 203 / Kyber-768), ausgeführt über das native `ShortcakeJni` (liboqs `OQS_KEM_ml_kem_768`, gewrapped von libsignals `KEMPublicKey`/`KEMSecretKey` — found durch native Dekompilierung in einem separaten Pass, siehe Research archive `research/2.26.36.1/shortcake-kem-native.md`). Dieses Java-seitige Schema ist das Transkript-Framing, das native Analyse allein offen gelassen hatte; der Byte-Level-Responder-Start/Finish-Handshake selbst bleibt native-only und unknown.

**HKDF-Context-Labels** (found, wörtliche Strings in `LX/SdB`, KDF = HMAC-SHA256 / HKDF-SHA256, dieselbe Primitive wie die Link-Code-Wrap-KDF in §4.3): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = die primäre/Telefon-Seite; im Tree nirgends ausgeschrieben, wahrscheinlich "Host/Home Network".)

**Epochen-Rotation/-Migration (found Strings, inferred Rolle).** `LX/TIR` trägt ein umfangreiches Migrations-Fehlervokabular (`"Invalid migration frame version"`, `"Migration epoch mismatch"`, `"Migration shadow serial mismatch"`, `migration_shadow`, etc.), kombiniert mit `RAN.epochId` und den Rotation-/Migration-Probe-/Status-/Post-Commit-Proof-Feldern von `RAW`. Zusammen gelesen ist das ein Hintergrund-**Key-Epochen-Rotationsprotokoll für einen bereits etablierten Tethered-Link** — `SilentLinkingSessionManager$Session` ruft periodisch erneut `SilentLinkingNativeRegistration` auf, um die Shortcake-Keys unter einer neuen `epochId` zu rollen, mit Probe-/Status-/Promotion-/Replay- und einem "Shadow"-Record-Rollback-Pfad. Das ist inferred Narrativ über found Strings/Felder; es ist kein Recovery-Mechanismus für eine verlorene klassische Companion-Session und kein server-gepushter Unlink. Die konkrete Auslösebedingung für einen Rotationszyklus und der exakte Wire-Transport für `R9f`/`RAW` (CRSC-Seitenkanal-Payload vs. eine dedizierte Stanza/IQ) sind unknown.

**Keine Baileys-/velowa-Relevanz.** Abgesichert hinter nativer `ShortcakeJni`-Crypto und einer internen (`exported="false"`) Activity, nur aus der In-App-UI erreichbar, vollständig auf WhatsApps eigene Wearable-/Smart-Glasses-Companion-Kategorie beschränkt. Es rührt klassisches ADV/CRSC-Companion-Pairing nicht an (§2-§4, das, was ein Drittanbieter-Multi-Device-Client implementiert), und es wurde kein Mechanismus gefunden, über den es einen Web-/Desktop-Companion unlinken oder im Stillen neu verlinken würde.

#### 9.3b ShortcakeJni native Implementierung — Register-Tabelle, ML-KEM-Dispatch und Wiederverwendung des libsignal-PQXDH-KEM (native Dekompilierung, Build 2.26.36.1, found)

Erweitert die JNI-Methodenliste aus §9.3 um native Befunde aus der Dekompilierung von `libwhatsapp.so` (2.26.36.1, Ghidra; found, nicht laufzeitgetestet).

**Geändert seit 2.26.36.1 (Native-Lib-Delta, found per Strings/`nm -D`, nicht dekompiliert):** alles Folgende ist an 2.26.36.1 gebunden. In 2.26.49.6 hat `libwhatsapp.so` keinen `ShortcakeJni`-/`nativeResponder`-String; die Shortcake-Natives liegen in `librust.so` (Crate `shortcake-tethered-jni`, vendored `shortcake 0.1.0-pre.4`, X-Wing, reines Rust-`ml-kem 0.3.4`, null `OQS_`-Strings). In 2.27.2.2 heißt der Crate `shortcake-jni`, die Bibliothek `libshortcake_jni.so` (vorher `libshortcake_tethered.so`), `shortcake 0.1.0-pre.5`. Die 36.1-Aussagen, das ML-KEM-Backend sei liboqs und werde über libsignals `KEMPublicKey.encapsulateNative` erreicht, gelten daher für 2.26.49.6 und später nicht (der libsignal-PQXDH-KEM-Pfad nutzt weiterhin liboqs, Shortcake aber nicht mehr; seine Rolle ist aus Vendor-Pfaden inferred). Die Ghidra-Adressen (`FUN_0060c2d4`, `FUN_0060c698`, `FUN_0060a3c4`, `@0x0076c660`, `@0x0076c39c`) gelten nur für 2.26.36.1. Die ML-KEM-768-Größen (ek 1184 / ct 1088 / ss 32) und die `ShortcakeJni`-Konstanten sind in 2.27.2.2-Smali neu verifiziert (9.3).

**Register-Tabelle und Dispatch:**

| Methode | JNI-Signatur | Registrierter Stub → Implementierung |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` → eigentliche Implementierung `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | registriert über einen gemeinsamen Helper (einzelne Adressen nicht aufgelöst) |

Alle vier werden im `JNI_OnLoad`-artigen `RegisterNatives`-Call bei `FUN_0060c2d4` registriert. `ResponderStart` nimmt zwei `byte[]` entgegen (Initiator-Message + lokales Schlüsselmaterial) und liefert ein `byte[]` zurück (die Responder-Message); `ResponderFinish` nimmt vier `byte[]` entgegen und liefert void — konsistent mit dem bereits in §9.3 benannten 3-Message-"Missing Shortcake message 1/3"-Handshake.

**ML-KEM-Varianten-Dispatch (found, dekompiliert):** der KEM-Encapsulation-Wrapper wählt sein ML-KEM-Parameterset nach der Public-Key-Länge:

| Public-Key-Länge | Variante | Ciphertext-Länge | Shared Secret |
|---:|---|---:|---|
| 800 B (`0x320`) | ML-KEM-512 | 768 B (`0x300`) | 32 B |
| **1184 B (`0x4a0`)** | **ML-KEM-768** (Shortcakes) | **1088 B (`0x440`)** | 32 B |
| 1568 B (`0x620`) | ML-KEM-1024 | 1568 B (`0x620`) | 32 B |

Ein zweiter 32-Byte-Input, geprüft mit `== 0x20`, ist die Encapsulation-Randomness/Coins — ein deterministischer (seeded) Encapsulation-Pfad passend zum Derand-Stil von `OQS_KEM_ml_kem_768_keypair_derand`. Diese Größen (ek 1184 / ct 1088 / ss 32) entsprechen exakt FIPS 203 ML-KEM-768 und bestätigen die von §9.3 bereits benannte Variante.

**Kein eigener Shortcake-KEM-Code.** Das ML-KEM-Backend ist **liboqs** (Symbole `OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` vorhanden — Open Quantum Safes FIPS-203-Referenzimplementierung), und die Funktion, in die `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate` ruft, ist kein Shortcake-spezifischer Wrapper: es ist **libsignals eigener PQ-KEM-JNI-Stack** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) und `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`), dieselbe KEM-Klasse, die libsignal für sein eigenes **PQXDH** (Post-Quantum-X3DH-Erweiterung) nutzt. Shortcakes Tethered-Linking-KEM-Handshake nutzt libsignals bestehende PQ-KEM-Primitive vollständig wieder, statt ein separates WhatsApp-eigenes ML-KEM-Binding zu haben.

**Weiterhin unknown** (benötigt Frida; durch diesen nativen Pass nicht aufgelöst): das Byte-Level-Handshake-Transkript — wie `ResponderStart`/`ResponderFinish` die Wire-Messages framen und das ML-KEM-Shared-Secret in die Session einmischen, sowie das genutzte AEAD/Transport — ist Rust-Code bei `FUN_0060a3c4` und darunter, monomorphisiert und statisch praktisch nicht transkribierbar; das zu klären erfordert ein Live-Hook von `ShortcakeJni.nativeResponderStart/Finish`, um die echten `byte[]`-Wire-Bytes zu dumpen. Ob der Handshake hybrid klassisch+PQ ist, war auf dieser rein nativen Tier-Ebene unbestimmt; der spätere Java-seitige Schema-Fund aus §9.3a (`RAN.hnEpoch1EphPub` neben `RAN.hnMlkemPub`) beantwortet das auf Protokoll-Framing-Ebene — das rohe Byte-Transkript innerhalb von `ResponderStart`/`Finish` selbst bleibt offen.

#### 9.3c CRSC-v3-Post-Quantum-Suite-Aushandlung und Handoff-Skip (2.27.2.2, found sofern nicht anders markiert)

Statische Prüfung des Consumer-Baums (`WA-APK-BETA/2.27.2.2`) und des extrahierten 2.27.2.2-Protos gegen 2.26.49.6; nichts live getestet. Klassen-IDs sind 2.27.2.2-IDs.

| Punkt | Detail | Tier |
|------|--------|------|
| `CompanionEphemeralIdentity` (`X/D7k`) | `publicKey` **1**, `deviceType` **2**, `ref` **3**, **`offeredSuite` 4** (Enum `X/Q32`, einziger Wert `XWING=1`); Feld 4 ist neu gegenüber dem 2.26.49.6-Proto (geändert in 2.27.2.2) | found |
| Primary Ephemeral Identity (`X/PWQ`) | `publicKey` **1**, `nonce` **2**, `selectedSuite` **3** (`Q32`), **`handoffSkip` 4** (bool, neu in 2.27.2.2). Der Primary schreibt immer `XWING` in `selectedSuite`; in dieser APK wurde kein Leser von `selectedSuite` gefunden, die Companion-seitige Verwendung ist daher unknown | found (Felder, Writer); Zweck inferred |
| Suite-Wahl auf dem Primary | `CompanionRegOverSideChannelV3Manager` nimmt den Post-Quantum-Pfad, wenn `offeredSuite == XWING` und der `ShortcakePqJni`-Handler vorhanden ist; ein fehlender oder unbekannter Wert fällt nach `forNumber` auf `XWING` zurück. "X-Wing-Hybrid-KEM" als Bedeutung des Labels ist inferred | found (Branch); Deutung inferred |
| Erste Message (`X/D6Y`) | `companionEphemeralIdentity` **1**, `commitment` **2**, `shortcakeMessage1` **3** (größengeprüft `0x4e2` = 1250 B, übergeben an `ShortcakePqJni.checkMessageOne`; der PQ-Kontext wird nur angelegt, wenn es 0 zurückgibt). Die Antwort des Primary trägt `primaryEphemeralIdentity` **16** und `shortcakeMessage2` **17** in einer separaten Message (`MESSAGE_TWO_SIZE=0x482` = 1154 B) | found |
| `ShortcakePqJni` | Package `crsc/crscv3/crypto`; Natives `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; Statuscodes `OK=0`, -1 Decode fehlgeschlagen, -2 falsche Länge, -3 leere AAD, -4 Start fehlgeschlagen, -5 Commitment-Mismatch, -6 ungültiges Handle, -7 Finish fehlgeschlagen; lädt `shortcake_jni`. Neuheit gegenüber 2.26.49.6 unbekannt; Transkript-Framing unbekannt | found (API); Neuheit unknown |
| `handoffSkip`-Writer | nur auf `true` gesetzt, wenn ein Pairing-Handoff-Proof akzeptiert wurde (`validateHandoffProof` in `CompanionRegOverSideChannelV3Manager.A02`): Feature-Flag an, App nicht im Hintergrund, 32-Byte-HMAC-Key in `PairingHandoffKeyHolder` (der Key aus 3.7 / 4.4 Schritt 7), Proof als `pairing_handoff_proof` in der Passkey-Prologue-Notification (`X/17n`) vorhanden; `completeRegistration` bricht ab, wenn "companion keys differ from the handoff attempt"; Scanner- und Enter-Code-Activities speichern `muse_handoff_pairing_ref`. Was der Companion überspringt (SAS-Vergleich vs. Nutzerbestätigung), ist nicht gezeigt; die konsumierende Seite ist unknown | found (Writer, Gate); Zweck inferred |

Kein Pairing: die Phone-API-/Wearable-Antwort `PXH.phoneOffline` **12** und die Kontaktlisten-Angabe `PW4.sortOrder` **3** haben sich in 2.27.2.2 ebenfalls geändert; sie gehören zum Wearable-Phone-API-Kanal (`PXH.phoneMessageType` hat `PAIRING_DATA`, `UNPAIR`, ...), die App liest sie nie (found).

### 9.4 Friction / Defense Mode

`pair-device` bewirbt unterstützte Challenges und liefert beim Retry abgeschlossene zurück. Das Primärgerät entscheidet lokal, Friction zu fordern, wenn Defense Mode an ist (`C271211x.A0N()`) und die Friction-Challenge noch nicht abgeschlossen ist; diese Entscheidung fällt vor der ersten IQ (`defense mode friction triggered`). Server-seitige Policy, die `retry-after-challenges` sendet, ist nicht sichtbar (unknown).

### 9.5 Keine Client-Attestation des Companions

Nichts im Pair-Device-Payload beweist, welche Software der Companion läuft: `ref`, `pub-key`, Identity-Key, adv secret und Plattform-Zeichen sind selbstdeklariert aus dem QR. Was die Signaturen beweisen, ist, dass dieses Primärgerät-Konto diesen Identity-Key autorisiert hat. Jede "offizieller Client"-Prüfung liegt server-seitig (das 465-Urteil wird nur client-seitig behandelt).

### 9.6 Companion-Rollen-Code in derselben APK (kurz)

| Item | Befund |
|------|------|
| Kindknoten von `companion_hello`-IQ | `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, `companion_platform_id`, `companion_platform_display`, `link_code_pairing_nonce`; Attr `should_show_push_notification` (found, `C0YS`) |
| Code | `K1T.A00` Base32 aus 5 Zufallsbytes (4.3) |
| QR rotieren | IQ `pair-device-rotate-qr` mit Attrs `stage` 0/1/2 und optional `sentinel`, Kindknoten `ref` |
| eingehende md-IQs | `pair-device`, `pair-success`, `ref`, `companion_reg_refresh`, `integrity` (IDs 242, 243, 266, 278, 279) |
| Inhalt von `pair-success` und Companion-`pair-device-sign`-Antwort | in diesem Build nicht nachverfolgt: unknown |

---

## 10. Baileys (`baron-baileys-v2`)

Verglichen mit dem lokalen Source; nur Übereinstimmungen und ein Unterschied, die auf beiden Seiten geprüft wurden.

| Item | APK 2.26.41.6 | `baron-baileys-v2` | Ergebnis |
|------|---------------|--------------------|--------|
| QR-Payload | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | Übereinstimmung (4 Felder) |
| Pair-Code-Ableitung | PBKDF2-SHA256 131072 It., Alphabet `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`, dasselbe Alphabet (`crypto.js`, `generics.js`) | Übereinstimmung |
| Key Bundle | `[salt32 ‖ nonce12 ‖ GCM]`, info `link_code_pairing_key_bundle_encryption_key`, Plaintext identity ‖ identity ‖ random32 | gleiches Layout (`messages-recv.js`) | Übereinstimmung |
| adv secret | HKDF(zero salt, `eph ‖ DH(identity) ‖ random`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | Übereinstimmung |
| HMAC-Wrapper | HMAC-SHA256(adv secret, [06 05 für hosted ‖] ADVSignedDeviceIdentity Bytes) | dasselbe (`validate-connection.js`) | Übereinstimmung |
| Account-/Device-Signatur-Messages | `06 00 ‖ details ‖ companionIdentity`; `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | dasselbe | Übereinstimmung |
| Hosted-Key-Index-Listen-Präfix | Verifier und Signer nutzen `06 02` für jede Liste; `06 07` ist das Non-E2EE-Attestation-Präfix | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]` genutzt wenn `accountType == HOSTED` (`chats.js`) | **unterschiedlich**; Hosted-Flow wird von diesem Consumer-Build nicht ausgeübt, Wirkung des Unterschieds also unknown |

Keine "warum es fehlschlägt"-Aussage wird getroffen: ein Baileys-Companion, der die übereinstimmenden Zeilen befolgt, ist konsistent mit dem, was das Primärgerät hier parst; Akzeptanz durch den Server ist statisch nicht verifizierbar.

---

## 11. Vollständige Flows

### 11.1 QR-Flow

```
[Companion]  shows QR  https://wa.me/settings/linked_devices#ref,noisePub,identityPub,advSecret[,platform]
     │
     ▼
[Primary]    scan → C45741Jxy.A02 → C45423Jrn → C44423JaU
     │       checks: -9 / -13 / -17 / -8 / -10 ; defense mode → challenges (-20)
     │       incrementCurrentKeyIndex ; ts = C24270w6.A00()
     │       details  = ADVDeviceIdentity{rawId, ts, keyIndex, accountType, deviceType}
     │       accSig   = Curve25519.sign(P.priv, 06 00 ‖ details ‖ companionIdentity)
     │       signed   = ADVSignedDeviceIdentity{details, P.pub, accSig}
     │       wrapper  = ADVSignedDeviceIdentityHMAC{signed, HMAC-SHA256(advSecret, signed)}
     │       list     = ADVSignedKeyIndexList (sig 06 02)
     │       K        = HKDF(salt = noisePub, IKM = advSecret, "Canonical Ent Companion Nonce Encrypt")
     ▼
iq set xmlns=md  <pair-device> ref, pub-key, device-identity, key-index-list ts, client-props, pem, … </pair-device>
     │
     ▼
[WA Server]   (not observed) validates, creates device jid, sends pair-device / pair-success to the companion
     │
     ▼
Result to primary: <device jid/> <companion-props/>   (or retry-ts / retry-after-challenges / retry-with-method / error 465, 496, …)
     │
     ▼
[Primary]    store CJY record, adv_timestamp_sec = list ts, start history sync
     │
     ▼
[Server → Primary]  notification devices add{device_hash, device…, key-index-list ts}  → SyncDeviceNotificationRunnable → verify (5.5)
```

### 11.2 Pair-Code-Flow

```
[Companion]  iq link_code_companion_reg stage=companion_hello
     │         wrapped_ephemeral = salt32 ‖ iv16 ‖ AES-CTR(PBKDF2(code, salt), ephPub)
     ▼
[WA Server]  → notification stage=companion_hello  → [Primary] C10J (id 252)
     │                                               store hello (ttl ≤ 360 s), push notification
     │                                               user types 8-char code
     ▼
[Primary]    unwrap companion eph pub ; make own eph pair ; eph = X25519(...)
     │         iq link_code_companion_reg stage=primary_hello
     │             wrapped_primary_ephemeral_pub, primary_identity_pub, link_code_pairing_ref
     ▼
[Companion]  eph = X25519(...) ; bundle = salt32 ‖ nonce12 ‖ GCM(HKDF(eph, salt), companionId ‖ primaryId ‖ random32)
     │         iq stage=companion_finish
     ▼
[WA Server]  → notification stage=companion_finish → [Primary] KYB
     │            decrypt, check both identities, advSecret = HKDF0(eph ‖ DH(id) ‖ random, "adv_secret")
     ▼
[Primary]    pair-device IQ (same as 11.1, pub-key = companion_server_auth_key_pub)
     ▼
(11.1 continues)
```

### 11.3 Unlink

```
[Primary UI / auto trigger]
     │   remove-companion-device jid=… reason=…     (or all="true")
     ▼
iq set xmlns=md  →  [WA Server]  →  result (optional coex_token)
     │
     ▼
[Primary]   remove local record, new key-index-list on next update (iq key-index-list ts)
[Server → other devices]  notification devices remove{…}
```
