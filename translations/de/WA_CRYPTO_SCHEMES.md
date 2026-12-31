<!-- src-sha1: 84be631690b1d5d376ba94d15d20121977b2014b -->
# WhatsApp Crypto Constructions Catalog — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Katalog der im Research archive dokumentierten kryptografischen Konstruktionen (`#PWD_WA:11`-Envelope, HKDF-Anwendungsfälle des Message-Secrets, Media-Keys, Noise-Transport, Link-Code-Wrap und `adv_secret`, ADV-Signaturen, Shortcake, OPAQUE / VOPRF, ACS-Tokens, WAFFLE / WASafe, syncd-Keys, Call-Keys, crypt15-Backup), mit Eingaben, KDF-/Cipher-/MAC-Parametern, was `Tools/wa-decrypt` entschlüsseln kann, und dem Evidence-Tier jeder Konstruktion

---

## 1. Überblick

Dieser Report ist ein Index von Konstruktionen, keine Protokoll-Beschreibung: Jede Zeile verweist auf den Report mit der vollständigen Analyse und gibt nur die Primitive, Labels und Größen wieder. Alles ist statische Analyse (smali, Proto-Extraktion, native Strings, Ghidra / `nm` auf ausgelieferten `.so`); nichts davon wurde an Live-Traffic beobachtet. Die Round-Trip-Tests von `Tools/wa-decrypt` sind lokale deterministische Vektoren (Tier `tested` nur für den lokalen Vektor, nie gegen einen Live-Server).

### 1.1 Konstruktionen im Überblick

| # | Konstruktion | Familie | Primitive | Detailreport | `wa-decrypt`-Scheme | Tier |
|---|--------------|--------|------------|---------------|---------------------|------|
| 3 | `#PWD_WA:11` Passwort-Envelope | Wire, Account | RSA-PKCS1-Wrap des AES-256-GCM-Keys | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 5.3 | `pwd_wa11` (implementiert) | `found` |
| 4 | Message-Secret-Anwendungsfälle | Wire, E2EE-Zusätze | HKDF-SHA256 (zero salt) + AES-256-GCM | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 3, 4 | `message_secret` (implementiert, vereinfachter Info-String, siehe 17.2) | `found` |
| 5 | Media-Keys | Wire, Media | HKDF-SHA256 (80 B) + AES-256-CBC + HMAC-SHA256/10 | [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) 3 to 5 | `media_enc` (implementiert) | `found` |
| 6 | Noise-Transport | Wire, chatd | Noise XX / IK (+ ML-KEM-512-Varianten), AES-GCM, SHA-256 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 4 | keines | `found` |
| 7 | Link-Code-Wrap und `adv_secret` | Wire, Pairing | PBKDF2-HMAC-SHA256, AES-256-CTR, X25519, HKDF, AES-GCM | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 4.3, 4.4 | keines | `found` |
| 8 | ADV-Signaturen | Wire, Pairing | Curve25519 signatures (XEdDSA), HMAC-SHA256 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5 | keines | `found` / `inferred` (Verdrahtung) |
| 9 | Shortcake (Tethered Linking, CRSC v3) | Wire, Pairing | ML-KEM-768 + X25519 hybrid, HKDF labels, native Rust | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 9.3 | keines | `found` (API, Labels), `unknown` (Transkript) |
| 10 | OPAQUE (WES) | Wire, verschlüsseltes Backup | VOPRF-06, PBKDF2-HMAC-SHA512 KSF, AKE-Variante unbekannt | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6 | `opaque` (Stub) | `found` (Strings), `unknown` (Layout) |
| 11 | ACS-Anonymous-Credential-VOPRF | Wire, Privacy | Additive-Blinding-VOPRF über Ed25519 / ristretto255, SHA-512, DLEQ | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.4 | `acs_token` (nur Parse der Gerätedatei) | `found` |
| 12 | WAFFLE-/WASafe-Integrity-Token | Wire, Integrity | X25519-ECIES, AES-GCM (mbedtls), base64 | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 4 | `waffle_token` (Stub, nur Framing) | `found` (Envelope), `unknown` (KDF) |
| 13 | syncd-Mutation-Keys | Wire, App-State | HKDF-SHA256 (160 B), AES-256-CBC, HMAC-SHA512 / SHA256, LT-Hash | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6 | keines | `found` |
| 14 | Call-Keys | Wire, Calls | 32-B-Key unter Signal-Session; HKDF-SHA256-Ableitungen | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) 6, 7 | `call_keys` (partial, generischer HKDF) | `found` (Transport), `inferred` (Ketten) |
| 15 | crypt15-Backup | Gerät | HKDF + AES-256-GCM (Tool), Key-Hierarchie im APK | [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md) 7 | `crypt15` (partial) | `inferred` (Cipher-Layout), `found` (Präfix, Key-Dateien) |

Die Nummern in der ersten Spalte sind die Abschnittsnummern dieses Reports. Abschnitt 2 enthält die gemeinsamen Bausteine, 16 das Label-Inventar, 17 das Tooling im Detail, 18 die Grenzen.

### 1.2 Was in diesem Katalog keine Konstruktion ist

| Eintrag | Wo behandelt |
|------|---------------------|
| Signal-Pairwise-Sessions, Sender-Keys, PQ-Session-Upgrade (`<enc session_type="pq">`, `kyber_prekeys`, `fast_ratchet_sender_keys` in `axolotl.db`) | Schema in [WA_LOCAL_STORAGE.md](./WA_LOCAL_STORAGE.md); hier nicht zerlegt (kein `crypto_schemes`-Eintrag im Research archive) |
| Tigon-/DGW-Transport | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 13 |
| Keystore key attestation ("blacknoise"), Play Integrity | [WA_CLIENT_INTEGRITY.md](./WA_CLIENT_INTEGRITY.md) 2, 3 (Signierung, kein Verschlüsselungsschema) |
| Reveal-Key für geplante Nachrichten (`conditionalRevealMessage`) | [WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md) 14: zufälliger Reveal-Key, nicht der Message-Secret-HKDF |
| Private Processing / `libohai.so` | [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) |

### 1.3 Versionsbasis

| Konstruktion | Neueste Version, gegen die die Aussagen geprüft wurden | Wie |
|--------------|-----------------------------------------------|-----|
| `#PWD_WA:11` | 2.27.2.2: nur Literal- und Cipher-Strings; Layout aus 2.26.36.1 / 2.26.41.6 | `rg` on 2.27.2.2 smali (`X/HE6`, `X/H33`, `X/A4l`, `X/ZcH`) |
| Message secret | 2.27.2.2 (Research archive-Neuverifikation, smali + Proto) | research archive `Protocols/message-secret-encryption/info.md` |
| Media-Keys | 2.27.2.2 (Info-Strings, 80-Byte-Guard, `non-e2ee-media-key`) | `rg` + research archive |
| Noise | 2.27.2.2 für die 12 Pattern-Namen und TLV-Größen; Mix-Reihenfolge aus 2.26.41.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) 19 |
| Link code, `adv_secret` | 2.27.2.2 Label-Strings erneut gesehen (`X/RQr`, `X/17f`); Schritte aus 2.26.41.6 | `rg` |
| ADV | 2.27.2.2 Strings; Algorithmus aus nativem 2.26.36.1 | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.2a |
| Shortcake | 2.27.2.2 (Konstanten, Labels `X/ZBi`, Crate-Namen) | `rg` + research archive |
| OPAQUE / VOPRF | 2.27.2.2 Strings; Funktionsadressen 2.26.41.6 | [WA_ACCOUNT_SECURITY.md](./WA_ACCOUNT_SECURITY.md) 6.1 |
| WASafe | 2.27.2.2 (`libwasafe.so` 21.608 B, `libwasafedeps.so` unverändert) | Research archive-native-libs-Delta |
| syncd | 2.27.2.2 Labels (`X/QRv`, `KmpSyncdIncomingAntiTamperingValidator`) | `rg` |
| crypt15 | 2.27.2.2: nur Label-Literal | `rg` (`X/1PF`) |

Obfuskierte Klassen-IDs rotieren mit jedem Build; jede ID unten trägt ihre Version.

---

## 2. Gemeinsame Bausteine

| Baustein | Parameter | Verwendung | Tier |
|-------|------------|------------|------|
| HKDF-SHA256, App-Helper | extract = `HMAC-SHA256(salt, ikm)`; Expand = RFC-5869-Schleife mit Ein-Byte-Zähler; Salt sind **32 Nullbytes**, sofern nicht anders angegeben; `info` rohe Bytes | Message-Secret, Media, syncd, Noise (`mixKey`), Pairing, Call-Keys | `found` |
| HKDF-Helper-Klasse | `AbstractC38961i0.A00` (2.26.41.6); `1l8.A00` (2.27.2.2, `EQf.A02` ruft ihn mit Länge 32 auf) | | `found` |
| AES-GCM | natives JNI (`WCIAPIGcmAesCreateEncryptedCiphertext`, `...DecryptedPlaintext`, Tag-Längen-Argument `0x10`) für Message-Secrets; BouncyCastle-artig (`C39061iT`) in Noise; `AES/GCM/NoPadding` in `X/H33` für `#PWD_WA` | 12-Byte-IV, 16-Byte-Tag an das Ciphertext angehängt | `found` |
| Curve25519 | `org.whispersystems.curve25519` Provider, zur Laufzeit gewählt (`C38851hm.A00("best")`): `calculateSignature`, `verifySignature`, `calculateAgreement`; zweiter nativer Stack `oxidized-curve25519` (Rust, `curve25519-dalek 4.1.3`) | Noise DH, ADV-Signaturen, link code | `found` |
| SHA-512 / PBKDF2 | mbedTLS (`mbedtls_pkcs5_pbkdf2_hmac`, md type `0xb`) in OPAQUE; libsodium `crypto_hash_sha512` in den ACS-Libs | OPAQUE, ACS | `found` (Aufrufform), `inferred` (md type = SHA-512) |
| RSA | `RSA/ECB/PKCS1Padding` and `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` (beide in `X/H33`, 2.27.2.2) | `#PWD_WA` | `found` |

---

## 3. `#PWD_WA:11`-Passwort-Envelope

### 3.1 Parameter (`found`, 2.26.36.1 `C5ZX.A02` / 2.26.41.6 `HOZ.A02`; Literal `#PWD_WA:11:` in `X/HE6`, 2.27.2.2)

| Eintrag | Wert |
|------|-------|
| Server-Key-Abruf | `WaPasswordEncryptionKeyQuery`, doc_id **27318258844468227** (2.26.36.1, schema `whatsapp-android-www`), liefert `wa_password_encryption_key { public_key, key_id }`; PEM X.509 SPKI RSA key |
| `epoch` | Sekunden, aus dem App-Clock-Helper (`AbstractC81703e8.A09` = ms / 1000 in 2.26.36.1); Server-Zeit-Anpassung inferred |
| AES key | 32 Zufallsbytes (`KeyGenerator` 256) |
| IV | 12 Zufallsbytes |
| AEAD | `AES/GCM/NoPadding`, **kein AAD** auf diesem Pfad; Ausgabe aufgeteilt in `ct` und 16-Byte-`tag` |
| Key-Wrap | `RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)`; Länge des Wrapped Keys = Modulus-Länge (256 B bei 2048 Bit) |
| `key_id` | 1 Byte, muss 1 bis 255 sein |
| Kodierung | Base64 flags `URL_SAFE`, `NO_WRAP`, `NO_PADDING` (flag 11) |

### 3.2 Blob-Layout

| Offset | Größe | Feld |
|--------|------|-------|
| 0 | 1 | Versionsbyte `0x01` |
| 1 | 1 | `key_id` |
| 2 | 12 | IV |
| 14 | 2 | `len(wrapped)`, uint16 little-endian |
| 16 | `len` | RSA-gewrappter AES-Key |
| 16 + `len` | 16 | GCM tag |
| 32 + `len` | n | Ciphertext |

String-Form: `#PWD_WA:11:<epoch>:<base64url-no-pad(blob)>`. `11` ist die Formatversion; das Versionsbyte im Inneren ist `0x01`.

### 3.3 Varianten und Nutzer

| Variante | Parameter | Tier |
|---------|------------|------|
| PKCS1 (`A02`, via `A08`) | Layout wie oben, für das Passwort verwendet | `found` |
| OAEP (`A03` / `A06` in `HOZ`, 2.26.41.6) | RSA-OAEP-SHA-256-MGF1, fester GCM-IV aus lauter Nullen, AAD erforderlich, Notiz zu 2.26.36.1: RSA-Key >= 4096 Bit wird nur hier geprüft | `found` |
| `A07` | Umkehrung von `A03`: RSA-OAEP-Unwrap + AES-GCM-Decrypt | `found` |
| `#PWD_WAFFLE:12:<ts>:...` | Strings in `X/A4l`, `X/ZcH` (2.27.2.2); „WAFFLE-gebundener Passwort-Blob“ ist inferred, Semantik nicht dekompiliert | `found` (String), `inferred` (Rolle) |

| Nutzer | Hinweise | Tier |
|----------|-------|------|
| Zweiter Faktor bei der Registrierung | gesendet als `security_code` (`/v2/security`); der Server orientiert sich am Präfix `#PWD_WA:`; gesteuert durch AB-Prop 26215 (2.26.36.1) | `found` |
| Canonical Create / Change (`XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation`) | `encrypted_password` -Variable; `device_id` = Base64(SHA-256(ANDROID_ID)) | `found` |
| Recovery `exchangeNonce` | Payload ist vor dem Wrap JSON `{version:1,timestamp,password}` | `found` |

Tooling: `pwd_wa11` baut (`--encrypt`) und parst den String; zum Entschlüsseln wird der **private** RSA-Key des Servers benötigt, daher öffnet es nur Blobs, die das Tool selbst gebaut hat. Der Round-Trip für PKCS1 und OAEP ist durch `test_pwd_wa11_roundtrip_pkcs1_and_oaep` abgedeckt (lokaler Vektor). Eingaben, die der Aufrufer liefern muss: `rsa_public_key` + `key_id` (Verschlüsseln), `rsa_private_key` (Entschlüsseln).

Diskrepanz (ungelöst): Die Research archive-Notiz zu 2.26.36.1 sagt, der Key sei ein 4096-Bit-Key, und zeigt zugleich 256-Byte-Wrapped-Keys „für den Live-2048-Bit-Key“; 256 B entsprechen einem 2048-Bit-Modulus. Die Live-Key-Größe ist `unknown`. Der PKCS1-Pfad prüft die Modulusgröße nicht (2.26.41.6 `HOZ.A06` ist die einzige Größenprüfung).

---

## 4. HKDF-Anwendungsfälle des Message-Secrets

### 4.1 Ableitung (`found`, 2.26.35.8; Struktur in 2.27.2.2 in `EQf.A02` erneut bestätigt)

```
info = UTF8(originalMessageId) ‖ UTF8(originalMessageSender.raw) ‖ UTF8(modifier.raw) ‖ UTF8(useCase)
prk  = HMAC-SHA256(key = 32 x 0x00, data = messageSecret)
key  = HMAC-SHA256(key = prk, data = info ‖ 0x01)        // HKDF-SHA256, L = 32, one block
```

Keine Trennzeichen zwischen den vier Komponenten. JIDs liegen in User-Form (ohne Device) vor; ob der Helper Devices entfernt, entscheiden die Aufrufer (in 2.27.2.2 nicht erneut geprüft). Sender und Modifier können Telefonnummern-JIDs oder LIDs sein; Empfänger ohne Mapping können beide Kandidaten probieren und die GCM-Authentifizierung entscheiden lassen.

### 4.2 Parameter

| Eintrag | Wert | Tier |
|------|-------|------|
| Secret | 32 bytes (sonst `invalid message_secret secretSize`, `EPi.A01`, 2.27.2.2) | `found` |
| IV | 12 bytes (`invalid encIv ivSize`) | `found` |
| Tag | 16 Bytes angehängt (Tag-Längen-Arg `0x10` an `JniBridge.WCIAPIGcmAesCreateDecryptedPlaintext`) | `found` |
| Cipher | AES-256-GCM, nativ; native Routine auf Byte-Ebene nicht gelesen | `found` (Aufruf), `unknown` (nativer Body) |
| Output | `(encIv, encPayload, targetMessageKey)` | `found` |

### 4.3 Anwendungsfälle

| Use-Case-String | Träger (Feld in `Message`) | AAD | Gate | Tier |
|-----------------|------------------------------|-----|------|------|
| `Enc Reaction` | `encReactionMessage` **56** | leer | | `found` |
| `Poll Vote` | `pollUpdateMessage` **50** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Event Response` | `encEventResponseMessage` **76** | `targetId ‖ 0x00 ‖ modifier.raw` | | `found` |
| `Enc Comment` | `encCommentMessage` **71** | leer | | `found` |
| `Event Edit` | `secretEncryptedMessage` **82**, Typ **1** | leer | | `found` |
| `Message Edit` | `secretEncryptedMessage`, Typ **2** | leer | A/B flag **17811** (`0x4593`, `EoZ`) | `found` |
| `Poll Edit` | `secretEncryptedMessage`, Typ **4** | leer | Receive-Kill-Switch-Flag **24886** (`0x6136`) | `found` |
| `Poll Add Option` | `secretEncryptedMessage`, Typ **5** | leer | Receive-Kill-Switch-Flag **25758** (`0x649e`) | `found` |
| `Bot Message` (WASA) | Bot-Pfad | `keyId ‖ 0x00 ‖ modifier.raw` (Stanza-ID-Bindung) | | `found` |
| `Report Token` | Reporting-Token, `WCMMessageSecretAPIUsecaseCreateDerived(..., 5)` | nativ | | Literal nur in nativem `libwhatsapp.so` `found`; Rolle `inferred` |

Felder von `secretEncryptedMessage`: `targetMessageKey` **1**, `encPayload` **2**, `encIv` **3**, `secretEncType` **4**; der Typwert 3 existiert nicht (Enum `Ddk` in 2.27.2.2 bildet 0, 1, 2, 4, 5 ab). Ein verschachteltes `secretEncryptedMessage` wird abgelehnt, und der resultierende Message-Key muss dem äußeren Key entsprechen (2.27.2.2 `EoZ`).

### 4.4 WASA-(Bot-)Ableitung in zwei Stufen (`found`, 2.27.2.2 `EQf.A02` WASA-Zweig)

```
k1  = HKDF-SHA256(secret, salt = 32 x 0x00, info = "Bot Message", L = 32)
key = HKDF-SHA256(k1,     salt = 32 x 0x00, info = id ‖ jidA.raw ‖ jidB.raw, L = 32)
```

`jidB` muss eine User-JID sein (`WASA info jid must be a UserJid (hatch_jid)`). Native Gegenstelle `WcmBotMessageSecretAPICreateWithMessageSecret` (Rolle inferred).

### 4.5 Klassen (2.27.2.2, rotieren mit jedem Build)

| Rolle | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Ableitung inkl. WASA | `AbstractC33322EfC.A02` | `EQf` |
| Decrypt-Helper / AAD-Auswahl | `C33285Eeb.A04` | `EPi` |
| Encrypt-Pfad | `C33285Eeb.A03` | `FB2` |
| Edits (`secretEncryptedMessage`) | `F3Y` | `EoZ` |
| `SecretEncType` enum | `E2Q` | `Ddk` |

Tooling: `message_secret` (zur Grenze beim Info-String siehe 17.2). Der Aufrufer liefert das 32-Byte-`message_secret` (aus dem `MessageContextInfo` der Originalnachricht), den IV und die Info-Komponenten; das Tool extrahiert nie Secrets.

---

## 5. Media-Keys

### 5.1 Ableitung (`found`, 2.26.41.6; 2.27.2.2 `X/H2g.A01` prüft weiterhin die Länge `0x50` und schneidet 16 / 32 / 32)

```
mediaKey   = 32 random bytes (SecureRandom)
okm        = HKDF-SHA256(ikm = mediaKey, salt = 32 x 0x00, info = MmsType.info, L = 80)
iv         = okm[0:16]     cipherKey = okm[16:48]     macKey = okm[48:80]
ciphertext = AES-256-CBC/PKCS5(cipherKey, iv, plaintext)
mac        = HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]
file       = ciphertext ‖ mac                       // length = floor(n/16)*16 + 16 + 10
fileSha256 = SHA-256(plaintext)      fileEncSha256 = SHA-256(ciphertext ‖ mac)
```

Key-Reuse-Fenster: `172800000 ms + nextInt(86400000)` (2 bis 3 Tage). Ranged Decrypt: Ist der Range-Start nicht 0, sind die ersten 16 gelesenen Bytes der IV; innere Chunks `AES/CBC/NoPadding`, letzter Chunk PKCS#5 (aus der Cipher-Auswahl inferred).

### 5.2 HKDF-Info-Strings (`found`, `MmsType`; 2.27.2.2 Tabelle in `X/0m9`, 15 `WhatsApp ... Keys`-Kontexte plus `Group History`)

| Info | Verwendet für |
|------|----------|
| `WhatsApp Image Keys` | Image, Sticker, Newsletter-Image, Business-Cover, kyc-id |
| `WhatsApp Video Keys` | video, ptv, gif |
| `WhatsApp Audio Keys` | audio, ptt |
| `WhatsApp Document Keys` | Document, `db`, `maiba-file` |
| `WhatsApp Image Thumbnail Keys` / `Video Thumbnail Keys` / `Document Thumbnail Keys` / `Link Thumbnail Keys` | Thumbnails je Art |
| `WhatsApp Chat Wallpaper Keys` | `chat-wallpaper-image` |
| `WhatsApp App State Keys` | `md-app-state` (externe syncd-Blobs) |
| `WhatsApp History Keys` | `md-msg-hist` |
| `Group History` | `group-history` (einziger Eintrag, der nicht die Form `WhatsApp <X> Keys` hat) |
| `WhatsApp Sticker Pack Keys` / `Sticker Pack Thumbnail Keys` | Sticker-Packs |
| `WhatsApp Payment Background Keys`, `WhatsApp Music Artwork Keys` | Payment-Background, Music-Artwork |
| `waffle_hkdf_info`, `PAYMENT_DOC_UPLOAD`, `ads-image` / `ads-video` | WAFFLE-Media, Payment-Document, Ads (Info-Strings als Literal, wie gespeichert) |

### 5.3 Non-E2EE-Media-Key (`found`, `X/Gs1`, 2.27.2.2)

```
nonE2eeKey = HKDF(e2eeKey, salt = 32 x 0x00, info = "non-e2ee-media-key", L = 32)
```

`ContextInfo.mediaDomainInfo` Feld **74**: `mediaKeyDomain` **1** (0 unknown, 1 E2EE, 2 NON_E2EE), `e2eeMediaKey` **2**. Prüfung durch Flag **24661** gesteuert (Call-Site in 2.27.2.2 nicht gefunden: unknown). Welche Produkte die NON_E2EE-Domain nutzen: unknown.

Tooling: `media_enc` entschlüsselt eine heruntergeladene `.enc` anhand von `media_key` und `media_type` (zu zwei Abweichungen von der App siehe 17.3).

---

## 6. Noise-Transport

### 6.1 Parameter (`found`, 2.26.41.6; die 12 Pattern-Strings in `X/1l2` erneut gesehen, 2.27.2.2)

| Eintrag | Wert |
|------|-------|
| Prologue | `WA 06 03` nach dem Pattern-Namen in den State gehasht |
| Namen, klassisch | `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, `Noise_XXfallback_25519_AESGCM_SHA256` (NUL-aufgefüllt auf 32 Bytes; längere Namen werden mit SHA-256 gehasht) |
| Namen, PQ | `Noise_XXkem_`, `Noise_XXkem-FS_`, `Noise_XXkemEph_` + `25519_MLKEM512_AESGCM_SHA256`; `Noise_IKkem+`, `Noise_IKkem-FS+`, `Noise_IKkem2+` + `X25519+MLKEM512+AESGCM256+SHA256`; passende `...fallback_`-Formen |
| Hash | SHA-256, `mixHash(d): h = SHA256(h ‖ d)` |
| `mixKey(dh)` | `okm = HKDF-SHA256(salt = ck, ikm = dh, info = none, 64)`; `ck = okm[0:32]`, `k = okm[32:64]`, `n = 0` |
| AEAD | AES-256-GCM, 12-Byte-IV = `00000000 ‖ n (Big-Endian, 8 B)`, AAD = `h`, 128-Bit-Tag |
| `split()` | `okm = HKDF-SHA256(salt = ck, ikm = empty, info = none, 64)`; `sendKey = okm[0:32]`, `recvKey = okm[32:64]` |
| DH | Curve25519 `calculateAgreement` |
| KEM | ML-KEM-512 (`MLKEM512`); Server-PQ-Public-Key-TLV Typ `0x02`, Länge 800; TLV-Header Typ `0x01`; FS-Ciphertext-TLV Typ `0x04`, Länge 768 (Strings weiterhin vorhanden in `X/1jx`, `X/1kk`, 2.27.2.2) |
| PQ-Policy | flag **20161** (Modus NONE / ENABLE / ENFORCE), flag **34536** (Variante `IKKEM`, `IKKEM_FS`, `XXKEM_EPH_IKKEM2`, `XXKEM_EPH_ONLY`) |
| Zertifikatskette | `NoiseCertificate` Leaf und Intermediate, Issuer `WhatsAppLongTerm1`, gepinnter Root-Key; Gültigkeitsfenster nicht gelesen (2.27.2.2: nur `serial`, `issuerSerial`, `key` gelesen) |

### 6.2 XX-Sequenz

| # | Richtung | State-Operationen |
|---|-----------|------------------|
| 1 | C an S: ClientHello (ephemeral) | `mixHash(e_c)` |
| 2 | S an C: ServerHello (ephemeral, static, Payload) | `mixHash(e_s)`, `mixKey(DH(e_c, e_s))`, Static entschlüsseln, `mixKey(DH(e_c, s_s))`, Zertifikatskette entschlüsseln |
| 3 | lokal | Leaf-Key muss `s_s` entsprechen |
| 4 | C an S: ClientFinish (static, Payload) | `s_c` verschlüsseln, `mixKey(DH(s_c, e_s))`, ClientPayload verschlüsseln |
| 5 | lokal | `split()`, beide Zähler 0 |

PQ-Schritte: Das Encapsulation-Ciphertext läuft durch `mixHash`, das Shared Secret durch `mixKey` (Struktur found, Wire-Platzierung der TLVs nicht dekodiert). `static_pq_key` (base64) in `<success>` wird nur für die Variante `IKKEM_FS` gelesen. Resume- (IK) und Fallback-Transkripte sind aus dem Standard-Noise-Fallback-Modifier inferred.

Tooling: keines. Ein passiver Mitschnitt lässt sich mit der Registry nicht entschlüsseln; die Session-Keys existieren nur innerhalb des Handshakes.

---

## 7. Link-Code-Wrap und `adv_secret`

### 7.1 Link-Code und Wrap (`found`, 2.26.41.6 `K1T`; Label-Strings in `X/RQr`, `X/17f`, 2.27.2.2)

| Schritt | Parameter |
|------|------------|
| Code | 5 Zufallsbytes, kodiert als 8 Zeichen zu je 5 Bit, Alphabet `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 Symbole) |
| Code zu Key | PBKDF2-HMAC-SHA256, **131072** Iterationen, 256-Bit-Ausgabe, Passwort = Code-Zeichen, Salt = erste 32 Bytes des Wrapped Blobs |
| Gewrappter Ephemeral-Key | `[salt 32 ‖ IV 16 ‖ AES-256-CTR ciphertext]`, Plaintext = 32-Byte-X25519-Public-Key, Mindestlänge 48 |
| Primary-Antwort | eigener Ephemeral-X25519-Key auf dieselbe Weise gewrappt (neuer Salt und IV, derselbe Code) |

### 7.2 Key-Bundle und `adv_secret` (`found`, `KYB` case 0 / `K1T.A03`, 2.26.41.6)

| Schritt | Parameter |
|------|------------|
| `eph` | `X25519(primary ephemeral priv, companion ephemeral pub)` |
| Bundle | `[salt 32 ‖ nonce 12 ‖ AES-256-GCM ciphertext+tag]`, mindestens 44 Bytes |
| Bundle-Key | `HKDF-SHA256(salt = bundle salt, ikm = eph, info = "link_code_pairing_key_bundle_encryption_key", L = 32)` |
| Bundle-Plaintext | `companion identity pub (32) ‖ primary identity pub (32) ‖ random (32)` |
| `adv_secret` | `HKDF-SHA256(salt = 32 x 0x00, ikm = eph ‖ X25519(primary identity priv, companion identity pub) ‖ random, info = "adv_secret", L = 32)` |
| Handoff-Key | `HKDF(adv_secret, info = "shortcake-passkey-handoff-v1")`, 32 B, gehalten in `PairingHandoffKeyHolder`; als HMAC-Key von `pairing_handoff_proof` verwendet (`X/Qn0`, 2.27.2.2) |

Der QR-Pfad trägt `adv_secret` als Base64-QR-Feld **4** (vom Companion erzeugt; siehe [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 3). Es ist der HMAC-Key des ADV-Wrappers (`ADVSignedDeviceIdentityHMAC`, `HmacSHA256`; found); Hosted-Accounts stellen den MAC-Daten das Präfix `06 05` voran.

Ein separates Label `Canonical Ent Companion Nonce Encrypt` (`QzP`, 2.27.2.2) ist für die Companion-Registrierung kanonischer User vorhanden; seine Konstruktion wurde nicht nachverfolgt (unknown).

Tooling: keines.

---

## 8. ADV-Signaturen

### 8.1 Präfixe (`found`, 2.26.41.6 `AbstractC051108f`)

| Präfix | Signiert | Signierer |
|--------|-------|--------|
| `06 00` | Account-Signatur: `prefix ‖ details ‖ companion identity pub` | Primary-Identity-Key |
| `06 05` | Hosted-Account-Signatur; wird auch den Hosted-HMAC-Daten vorangestellt | Primary-Identity-Key / adv secret |
| `06 01` | Device-Signatur: `prefix ‖ details ‖ companion identity pub ‖ accountSignatureKey` | Companion-Identity-Key |
| `06 06` | Hosted-Device-Signatur | Companion-Identity-Key |
| `06 02` | `ADVSignedKeyIndexList`: `prefix ‖ details` | Primary-Identity-Key |
| `06 07` | non-E2EE ("hybrid") Attestation (`AeaUtils`) | Primary-Identity-Key |

Keys: 32 Bytes mit Typ-Byte `5`; Signaturen 64 Bytes; HMAC `HmacSHA256`. Proto-Messages: `ADVDeviceIdentity` (`rawId` 1, `timestamp` 2, `keyIndex` 3, `accountType` 4, `deviceType` 5), `ADVSignedDeviceIdentity` (`details` 1, `accountSignatureKey` 2, `accountSignature` 3, `deviceSignature` 4), `ADVSignedDeviceIdentityHMAC` (`details` 1, `hmac` 2, `accountType` 3), `ADVKeyIndexList`, `ADVSignedKeyIndexList`. Account-Typen: E2EE 0, HOSTED 1, NON_E2EE 2.

### 8.2 Algorithmus

| Aussage | Beleg | Tier |
|-------|----------|------|
| Java-seitiger Signierer ist der Signal-curve25519-Provider (`calculateSignature(random 64 B, priv, msg)`) | `C38851hm.A00("best")` | `found` |
| Natives `oxidized-curve25519` implementiert XEdDSA (`src/xeddsa.rs`), VRF (`vrf.rs`), Elligator2 (`elligator.rs`) over `curve25519-dalek 4.1.3` | Rust-Quellpfad-Strings, 2.26.36.1 `libwhatsapp.so`; bis 2.26.49.6 nach `librust.so` / `libwhatsappmerged.so` verschoben; 2.27.2.2 `librust.so` enthält `liboxidized_curve25519_jni.so` and `VEdDSA_25519_SHA512_Elligator2` | `found` |
| Die ADV-Kette ruft speziell `oxidized-curve25519` auf | Call-Site nicht nachverfolgt | `inferred` |
| Timestamp-Regel: `ts = max(srv if abs(srv - now) <= 86400 else now, last + 1)`, monoton je Account | `C24270w6.A00` | `found` |

Verifikationsreihenfolge auf dem Wire: Primary-Key bekannt, Companion-Key lässt sich parsen, Account-Signatur, Device-Signatur, Signatur der Key-Index-Liste und Timestamp-Konsistenz ([WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) 5.5). Tooling: keines.

---

## 9. Shortcake (Tethered Linking, CRSC v3)

| Eintrag | Wert | Tier |
|------|-------|------|
| KEM | ML-KEM-768: Public Key 1184 B (`0x4a0`), Ciphertext 1088 B (`0x440`), Shared Secret 32 B; `ShortcakeJni` Konstanten `PRIVATE_KEY_SIZE = 0x40`, `SAS_SIZE = 0x20`, `SESSION_KEY_SIZE = 0x20`, `MESSAGE_TWO_SIZE = 0x482`, `RESPONDER_STATE_SIZE = 0x985` (2.27.2.2) | `found` |
| Hybrid | `hnEpoch1EphPub` (klassisch ephemeral) neben `hnMlkemPub` (ML-KEM-768) im Bootstrap-Envelope: klassisches ECDH plus PQ-KEM | `found` (Felder), `inferred` (Kombination) |
| Suite | `CompanionEphemeralIdentity.offeredSuite` **4** Enum `XWING = 1`; Primary schreibt `XWING` in `selectedSuite` **3**; „X-Wing-Hybrid-KEM“ als Bedeutung ist inferred (2.27.2.2) | `found` (Feld), `inferred` (Bedeutung) |
| CRSC-v3-PQ-Messages | `shortcakeMessage1` größengeprüft `0x4e2` (1250 B); `shortcakeMessage2` `0x482` (1154 B); `ShortcakePqJni` Natives `nativeInitiatorStart/Finish`, `nativeResponderStart/Finish`, `nativeCheckMessageOne/Two`, `nativeFree`; Status `OK 0`, -1 Decode, -2 Länge, -3 leeres AAD, -4 Start, -5 Commitment-Mismatch, -6 Handle, -7 Finish | `found` |
| Natives Crate | 2.26.36.1: `libwhatsapp.so` mit liboqs-ML-KEM über libsignal `KEMPublicKey.encapsulateNative`; 2.26.49.6: `librust.so` Crate `shortcake-tethered-jni`, `shortcake 0.1.0-pre.4`, `ml-kem 0.3.4` (reines Rust, kein `OQS_`); 2.27.2.2: Crate `shortcake-jni`, `libshortcake_jni.so`, `shortcake 0.1.0-pre.5` | `found` (Strings) |
| HKDF-Kontext-Labels (`X/ZBi`, 2.27.2.2; alle sieben erneut gefunden) | `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1` | `found` |
| Handshake-Transkript, AEAD, wie das KEM-Secret eingemischt wird | Rust-Code, nicht transkribiert | `unknown` |
| Epoch-Rotation / Migration („Shadow“-Records) | Strings `Migration epoch mismatch`, `Migration shadow serial mismatch`, `Invalid migration frame version`; Rolle ist inferred | `found` (Strings), `inferred` (Rolle) |

Der libsignal-PQXDH-KEM-Pfad nutzt weiterhin liboqs (2.26.49.6 und später); nur Shortcake hat ihn verlassen. Tooling: keines (benötigt einen Live-Hook auf `nativeResponderStart/Finish`, um das Byte-Transkript zu erfassen).

---

## 10. OPAQUE (WES) und die VOPRF-06-Tags

### 10.1 Was vorhanden ist

| Eintrag | Wert | Tier |
|------|-------|------|
| State-Machine | `WESOpaqueClientRegistration{Start,Finish}Result`, `...State`, `WESOpaqueClientLogin{Start,Finish}Result`, `...State` in `libwhatsapp.so` (in 2.27.2.2 erneut bestätigt) | `found` |
| OPRF tags | `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`: draft-irtf-cfrg-voprf-06; zur Laufzeit angehängte Ciphersuite-ID nicht erfasst | `found` (tags), `unknown` (Suite-ID) |
| Hash | SHA-512 (mbedTLS init / update / finish in den Hash-to-Group- und Finalize-Funktionen) | `found` |
| KSF | `mbedtls_pkcs5_pbkdf2_hmac`: Passwort = 64-Byte-OPRF-Ausgabe, Salt = ASCII `OPAQUE_PBKDF2_SALT` (18 Bytes), abgeleitete Länge 64, md type `0xb` (SHA-512 in der mbedTLS-3.6-Nummerierung, inferred), Iterationszahl ist ein Aufrufer-Argument | `found` (Form), `inferred` (Hash) |
| Post-KSF | `mbedtls_hkdf_extract` + three `mbedtls_hkdf_expand` (md type `0xb`) | `found` |
| Zweiter Stack | `com/facebook/vesta/VestaClient` to `libvesta_client_jni.so`, vendored `opaque-ke` in `librust.so` | `found`; welcher Stack einen Live-Login bedient, ist `unknown` |

### 10.2 Wer es aufruft

| Frage | Befund | Tier |
|----------|---------|------|
| Nutzt das Account-Passwort OPAQUE? | Nein: Der Passwort-Pfad baut `#PWD_WA:11` (Abschnitt 3); `SetPasswordMutation` / `CheckPasswordMutation` haben keine Call-Site | `found` (Abwesenheit in den gelesenen Pfaden) |
| Java-Aufrufer der nativen State-Machine | Encrypted-Backup-Protokoll (Log-Präfix `encb/`): `EncBackupViewModel`, IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `sendDeleteAccountIq`; native Finish-Aufrufe nehmen `100000` | `found` (Java), `inferred` (Bindung an `WESOpaque*`, `100000` = PBKDF2 iterations) |
| Begin-Login-Antwort | Ed25519-Verifikation von `l2` mit `l2_sig` und `ed_pub`; Felder `count`, `backoff`, `max_attempts` | `found` |
| Welche VOPRF-Lib OPAQUE aufruft | libsignal `NativeVOPRFExtension` (VOPRF06 tags) vs Meta-ACS `libvoprf-*.so`: nicht nachverfolgt | `inferred` (VOPRF06) |
| KE1- / KE2- / KE3- und Registration-Record-Layouts, AKE-Variante, Envelope-Inhalt, Export-Key / MAC | nicht dekompiliert | `unknown` |

Tooling: `opaque` ist ein Stub; es gibt keine Off-Device-Operation. Übernommene Korrektur aus dem Research archive: Die Registry-Zusammenfassung „additive-blinding VOPRF-06 over 25519“ vermischt zwei Bibliotheken; das Additive Blinding liegt in den ACS-Libs (Abschnitt 11), die OPAQUE-Tags in `libwhatsapp.so`.

---

## 11. ACS Anonymous-Credential-VOPRF

| Eintrag | Wert | Tier |
|------|-------|------|
| Libraries | `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, JNI-Bridge-Exporte `initVoprfBuffer`, `blind`, `unblind`, `unblindBatched`, `computeSharedSecret`, `verifyEd25519`; byte-identisch in 2.27.2.2 und 2.26.49.6 bis auf die Build-ID-Note | `found` |
| `blind(msg)` (Ed25519) | `r = scalar_random`; `blinded = from_uniform(SHA512(msg)) + r*G` (additiv, nicht multiplikativ wie in RFC 9497) | `found` |
| `blind(msg)` (ristretto) | `blinded = ristretto255_from_hash(SHA-512(msg)) + r*B`; context `"OPRFV1-" 0x01 "-ristretto255-SHA512"` (2.26.49.6) | `found` |
| Unblind / Shared Secret | unblind `Z - bf*Y`; `computeSharedSecret = SHA-512(message ‖ unblindedSignature)` in einen vom Aufrufer gestellten 64-Byte-Puffer (2.26.49.6) | `found` |
| DLEQ | Challenge des Einzelbeweises `SHA-512(G ‖ Y ‖ M ‖ Z ‖ t2 ‖ t3)`; Batched-Kontext `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached` | `found` |
| Java-Nutzer | `ACSToken/` -Code in `X/Z7B`, `X/ZlY`, `X/ZmM` (2.27.2.2) über `com.whatsapp.infra.acs.VoprfEd25519`; libsignal `NativeVOPRFExtension` (`libcurve25519.so`) macht Blind / Unblind; kein WhatsApp-Aufrufer der `com.facebook.privacy.acs.Voprf*`-Wrapper | `found` |
| Operationen | `WaAcsGetConfig` doc_id **27388182297440754**, `WaAcsIssueCredentials` doc_id **26645395115100537** (nur Assets; Transport nicht nachverfolgt) | `found` (IDs), `unknown` (Verwendung) |
| On-Device-State | `shared_prefs/acs_token_WA_*.xml`: Base64-Werte `original_token_string`, `shared_secret_string` | `found` |

Tooling: `acs_token` parst das On-Device-XML in Längen und Hex (keine Entschlüsselung: die Werte liegen als base64 ruhend vor, nicht weiter verschlüsselt); abgedeckt durch `test_acs_token_parse_real_device`. Das Schema berührt das VOPRF nicht.

---

## 12. WAFFLE- / WASafe-Integrity-Token

### 12.1 Envelope (`found`, 2.26.36.1 Dekompilat von `libwasafedeps.so`; Bibliothek in 2.27.2.2 unverändert)

| Schritt | Operation |
|------|-----------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)`: 32 Zufallsbytes, Curve25519-geclampt, X25519-Ephemeral-Private-Scalar |
| 2 | Ephemeral Public = Scalar * Basispunkt |
| 3 | X25519-ECDH mit dem Server-Public-Key (`WASafeDepsCryptoInputSetServerPublicKey`); Scalar genullt |
| 4 | `mbedtls_gcm_setkey` / `crypt_and_tag` über die Signal-Daten (Eingabe begrenzt auf `< 0x2801` = 10241 B) unter einem aus dem Shared Secret abgeleiteten Key |
| 5 | Ausgabe `ephemeral_pub ‖ AES-GCM ciphertext+tag`, Base64: der Wert, den `WASafeSignalsGetBase64EncodedData` zurückgibt |

Lebenszyklus: `WASafeSignalsCreate`, `Configure(detectionType)`, `Prepare`, `GetBase64EncodedData`, `Release`; `libwhatsapp.so` löst `libwasafe.so` per `dlsym` auf und kapselt es als `WAIntegrityPrepareSafeSignals(WASafeDetectionType)`.

### 12.2 Pro Version

| Eintrag | 2.26.36.1 / 2.26.41.6 | 2.27.2.2 | Tier |
|------|----------------------|----------|------|
| `libwasafe.so` `Prepare` | Stub, speichert `0x1092` | 0x444-Byte-Funktion, Bitmask-Argument, 14 Strings dekodiert, 10 Prüfungen (System-Property-Vergleiche `0x564d01` bis `0x564d07`, drei `stat()`-Proben `0x564d08` bis `0x564d0a`); obere Hälfte `0x564d` = ASCII „VM“, gelesen als Emulator-Marker | `found` (Struktur), `inferred` (Bedeutung) |
| `libwasafe.so` size | 12.960 B (2.26.49.6) | 21.608 B | `found` |
| `libwasafedeps.so` | | 15.384 B, gleiches sha256 wie 2.26.49.6 | `found` |
| Server-Public-Key | 32-Byte-Konstante | byte-identisch (sha256-Präfix `eb99a0d5`), Datei-Offset `0xe4b` | `found` |
| KDF Shared Secret zu AES-Key, GCM-Nonce-Ableitung | | | `unknown` |
| Signal-Inhalt, `WASafeDetectionType`-Werte, Property-Namen und Pfade (ruhend verschlüsselt) | | | `unknown` |

Die Java-sichtbare Build-ID-Konstante (`jnidispatchI(5)`, WAM-Attribut 15611) ist die App-Build-ID (`0x441bd5d0` in 2.27.2.2), kein WASafe-Wert (found).

Tooling: `waffle_token` rahmt nur den Base64-Blob (Gesamtlänge, erste 32 Bytes als vermuteter Ephemeral Public Key, Restlänge); ohne den privaten Server-Key (serverseitig gehalten, nicht im Client) und die KDF kann es nicht entschlüsseln.

---

## 13. syncd-(App-State-)Keys

| Eintrag | Wert | Tier |
|------|-------|------|
| Mutation keys | `HKDF-SHA256(ikm = syncKey(32), salt = 32 x 0x00, info = "WhatsApp Mutation Keys", L = 160)` (Label in `X/QRv`, 2.27.2.2) | `found` |
| Split | 0-31 Index-Key (HMAC-SHA256); 32-63 Value-Key (AES-256-CBC); 64-95 Value-MAC-Key (HMAC-SHA512); 96-127 Snapshot-MAC-Key; 128-159 Patch-MAC-Key | `found` |
| Record | `iv(16) ‖ AES-CBC ciphertext ‖ valueMac(32)`; `valueMac = HMAC-SHA512(valueMacKey, op ‖ keyId(6) ‖ iv ‖ ct ‖ len8)[0:32]` (`op` 0x01 SET, 0x02 REMOVE); `indexMac = HMAC-SHA256(indexKey, UTF8(index))` | `found` |
| LT-Hash | 128 Bytes = 64 Little-Endian-u16-Lanes; `expanded = HKDF-SHA256(ikm = valueMac, salt = 32 x 0x00, info = "WhatsApp Patch Integrity", L = 128)`; Lanes addieren oder subtrahieren mod 2^16 | `found` |
| MACs | `snapshotMac = HMAC-SHA256(snapshotKey, ltHash ‖ version8 ‖ collection)`; `patchMac = HMAC-SHA256(patchKey, snapshotMac ‖ valueMacs ‖ version8 ‖ collection)` | `found` |
| Externe Blobs | Media-artiger Key mit Info `WhatsApp App State Keys` (section 5.2) | `found` |
| Sync-Key | zufällig, nicht aus Signal-Keys abgeleitet; verteilt über App-State-Key-Share-Messages | `found` |

Tooling: keines in `wa-decrypt`. Details: [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) 5, 6.

---

## 14. Call-Keys

| Eintrag | Wert | Tier |
|------|-------|------|
| Call-Key | 32 Zufallsbytes, je Device in einer Signal-verschlüsselten `Message` (`call.callKey` Feld **1**) zugestellt in `<enc v type="msg" or "pkmsg">`; `session_type="pq"` kennzeichnet eine PQ-Signal-Session | `found` |
| `generateE2EKeysV2` | `HKDF-SHA256(salt = 32 x 0x00, ikm = callKey, info = engine string, L = 46)` (`E2E_EXTENDED_V2_KEY_LENGTH`) | `found` |
| `getSecureSsrc` | HKDF-SHA256 auf 4 Bytes | `found` |
| Engine-Labels | `e2e sframe key`, `hbh srtp key`, `uplink hbh srtcp key`, `downlink hbh srtcp key`, `warp auth key`; 2.27.2.2 ergänzt `e2e sframe key hbh dc`, `warp auth salt` (`derive_and_update_warp_mi_keys` nicht mehr gefunden) | `found` (Strings), `inferred` (Rollen) |
| Rekey | `enc_rekey` v2 Unicast / Fanout verschlüsselt den Raw-Key je Device neu; v3-Payload wiederholt `RekeyKeyEntry`, Keygen **3** | `found` (Form), `inferred` (v3-Auswahl) |
| SFrame-Base-Key (Web / Desktop, Cobalt-Reimplementierung, Research archive-Notiz) | `HKDF-SHA256(ikm = rawKey[16:32], salt = rawKey[0:16], info = "e2e sframe key" + device-qualifizierte JID, L = 32)`; Keygen muss 2 sein | `inferred` (Android-Native nicht gelesen) |
| SRTP-Master (gleiche Quelle) | `HKDF-SHA256(ikm = rawKey, salt = 32 x 0x00, info = deviceJid, L = 30)` = 16-B-Key + 14-B-Salt | `inferred` |
| Hop-by-Hop-Keys (gleiche Quelle) | aus dem Relay-`<hbh_key>` (30 B): `chainSalt = HKDF(ikm = key[0:14], salt = 32 x 0x00, info = "<label> salt", 32)`, `master = HKDF(ikm = key[14:30], salt = chainSalt, info = "<label> key", L)` | `inferred` |
| 46-Byte-Layout, exakte Android-`info`-Strings, SFrame- / Hop-by-Hop-Ketten | nativ, nicht dekompiliert | `unknown` |

Tooling: `call_keys` ist ein generischer HKDF-SHA256-Expander (`derive(shared_secret, info, length, salt)`); er liefert keine Labels und keine Entschlüsselung. Nie behaupten, er entschlüssele einen Call.

---

## 15. crypt15-Backup

| Eintrag | Wert | Tier |
|------|-------|------|
| File prefix | Delimited-Protobuf `BackupPrefix`: `key_type_deprecated` 1, `wa_provided_key_data` 2, `e2ee_key_data` 3, `backup_metadata` 4, `passkey_encryption_metadata` 5, `key_type_new` 6; Key-Typen `WA_PROVIDED` 0, `E2EE_DEPRECATED` 1, `E2EE_PASSWORD` 2, `E2EE_ENCRYPTION_KEY` 3, `E2EE_PASSKEY` 4 | `found` (2.26.41.6) |
| Key-Dateien | `encrypted_backup.key` (32 B root key), `encrypted_backup.key_id`, `password_data.key`, `passkey_data.key`, `vault_backup.key` (32 B), `prf_derived_root_key.key`, `secret_code.key` | `found` (Namen, Größen), `unknown` (Inhalt der letzten beiden) |
| Label | ASCII `backup encryption` als statische Bytes (`X/1PF`, 2.27.2.2) | `found` |
| Tool-Scheme | `key = HKDF-SHA256(rootKey, 32, salt = 32 x 0x00, info = "backup encryption\x01")`; AES-256-GCM über zlib(sqlite); 16-Byte-IV vom Ende des längenpräfigierten Headers | `inferred` (öffentliches Scheme, wie im Tool kodiert) |
| Cipher- / KDF- / MAC-Layout des Ciphertexts in diesem APK | nicht gelesen | `unknown` |
| Passwortgeschützte Backups | Key-Typ `E2EE_PASSWORD` existiert; der `encb/`-OPAQUE-Flow (Abschnitt 10) liefert einen Backup-Key über die Proto-Felder `backupKeyData_` / `opaqueChallenge_`; wie dieser Key zum crypt15-Root-Key steht, ist nicht nachverfolgt | `found` (Key-Typ, Felder), `unknown` (Beziehung) |

Möglicher Tool-Defekt (`inferred`, aus dem Lesen von `crypto.hkdf_expand`): Das Tool übergibt das Label mit angehängtem `\x01` als HKDF-`info`, und das generische Expand hängt das Counter-Byte `0x01` erneut an. Das Literal in 2.27.2.2 hat kein `\x01`, was zur Lesart passt, dass `\x01` der Expand-Counter eines handgestrickten Ein-Block-HKDF ist. Nicht gegen ein echtes Backup getestet; `crypt15` ist aus diesem Grund `partial`.

Tooling: `crypt15` benötigt den 32-Byte-Root-Key des Aufrufers und je Datei `iv` / `header_len`.

---

## 16. Label-Inventar

| Label / Info / Salt | Konstruktion | Länge | Abschnitt |
|---------------------|--------------|--------|---------|
| `WhatsApp <Type> Keys`, `Group History` | Media-HKDF | 80 | 5.2 |
| `non-e2ee-media-key` | Non-E2EE-Media-Key | 32 | 5.3 |
| `<id><senderJid><modifierJid><useCase>` | Message-Secret-Key | 32 | 4.1 |
| `Bot Message` | WASA stage 1 | 32 | 4.4 |
| `WhatsApp Mutation Keys` | syncd-Keys | 160 | 13 |
| `WhatsApp Patch Integrity` | LT-Hash-Lane-Expansion | 128 | 13 |
| `link_code_pairing_key_bundle_encryption_key` | Pairing-Bundle-Key | 32 | 7.2 |
| `adv_secret` | Pairing-Secret | 32 | 7.2 |
| `shortcake-passkey-handoff-v1` | Handoff-HMAC-Key | 32 | 7.2 |
| `WA_TETHERED_*_V1` (7 Labels) | Shortcake | n/a | 9 |
| `VOPRF06-HashToGroup-`, `VOPRF06-Finalize-`, `OPAQUE_PBKDF2_SALT` | OPAQUE | 64 | 10 |
| `OPRFV1-<ver>-<suite>` Kontexte | ACS DLEQ | n/a | 11 |
| `backup encryption` (+ `\x01` im Tool) | crypt15 | 32 | 15 |
| `e2e sframe key`, `hbh srtp key`, `warp auth key` | Call-Engine | n/a | 14 |
| `Canonical Ent Companion Nonce Encrypt` | Canonical-Companion-Nonce | unknown | 7.2 |
| Noise-Pattern-Namen | Noise-State-Init | 32 | 6.1 |

---

## 17. Tooling: `Tools/wa-decrypt`

### 17.1 Registry (Research archive, 8 Schemata)

| Scheme | Status | Richtung | Eingaben, die der Aufrufer halten muss | Entschlüsselt echte Mitschnitte? |
|--------|--------|-----------|-----------------------------|------------------------------|
| `pwd_wa11` | implementiert | Encrypt, Decrypt | Server-RSA-Public-Key + `key_id` / Private Key | Decrypt nur für selbstgebaute Blobs (Server-Private-Key) |
| `message_secret` | implementiert | Encrypt, Decrypt | `message_secret`, `original_message_id`, `iv`, optional `aad` | nur mit dem Workaround aus 17.2 |
| `media_enc` | implementiert | Decrypt | `media_key`, `media_type` | ja, mit den Einschränkungen aus 17.3 |
| `acs_token` | implementiert | Parse | `acs_token_*.xml` | nur Parse |
| `crypt15` | partial | Decrypt | 32-Byte-Root-Key, optional `iv`, `header_len` | an einer echten Datei ungetestet |
| `call_keys` | partial | HKDF-Helper | Secret, `info`, `length` | nein |
| `waffle_token` | stub | Framing | Token-Base64 | nein |
| `opaque` | stub | keines | keines | nein |

Schnittstellen: Python-CLI (`wa_decrypt.cli list | info | run`), Bibliothek (`load_schemes()`), JS-Port `js/wa-decrypt.mjs` für `messageSecret`, `media`, `pwdWa11`, `hkdf`. `--version` / `--detect` wählen `params_by_version`; unbekannte künftige Versionen fallen auf die neuesten bekannten Parameter zurück. Tests: 6 bestanden (HKDF-RFC-5869-Vektor, Message-Secret, `pwd_wa11` PKCS1 + OAEP, Media-Round-Trips, echter `acs_token`-Parse, Versionsauflösung), ausgeführt am 2026-12-31. Alle sind Selbstkonsistenz-Tests; keiner nutzt einen mitgeschnittenen WhatsApp-Blob.

### 17.2 `message_secret`: Info-String ist vereinfacht

Die App leitet mit einem Info aus vier Komponenten ab (Abschnitt 4.1). Das `derive_key` des Tools nimmt `info = original_message_id` (+ ein optionales `info_extra`, das `decrypt` und `encrypt` nicht übergeben). Ein Blob eines echten Clients lässt sich daher nur entschlüsseln, wenn der Aufrufer den **gesamten verketteten Info-String** als `original_message_id` übergibt (inferred aus dem Lesen von `message_secret.py`: Der Wert wird UTF-8-kodiert und unverändert als Info verwendet; ungetestet). Poll Vote und Event Response brauchen zusätzlich `aad` = `targetId ‖ 0x00 ‖ modifier`. Die README-Zeile „info=originalMessageId“ ist die Vereinfachung, nicht das App-Verhalten. Der eigene Tier des Forschungsarchivs für die vollständige Struktur ist `found` (2.26.35.8, 2.27.2.2); der Tool-Round-Trip ist Tier `tested` nur für den lokalen Vektor.

### 17.3 `media_enc`: Abweichungen von der App

| Eintrag | App (`found`) | Tool |
|------|---------------|------|
| HKDF-Länge | 80 Bytes (`iv` 16, Cipher 32, MAC 32) | 112 Bytes; der zusätzliche `ref_key` (80 bis 112) wird von der App nicht genutzt; die ersten 80 Bytes sind identisch |
| Thumbnail-Info | `thumbnail-image` nutzt `WhatsApp Image Thumbnail Keys` | `APP_INFO["thumbnail-image"]` = `WhatsApp Image Keys` (Mismatch; falscher Key für Thumbnails) |
| Typen | 19 Info-Gruppen (Abschnitt 5.2) | nur 6 Media-Typen |
| MAC | `HMAC-SHA256(macKey, iv ‖ ciphertext)[0:10]` | gleich |

---

## 18. Hinweise / Grenzen

### 18.1 Umfang

| Eintrag | Hinweis |
|------|------|
| Methode | nur statisch (smali, extrahierte Protos, `strings` / `nm`, Ghidra-Dekompilate aus dem Research archive); kein Traffic-Abfangen, nichts gegen einen Live-Server ausgeführt |
| Secrets | keine wiedergegeben; der gepinnte Noise-Root und der WASafe-Server-Key sind nur über Eigenschaften referenziert, eingebettete Werte über Identität (sha256-Präfix) |
| Build | Consumer `com.whatsapp` 2.27.2.2; Business `com.whatsapp.w4b` wurde für keine Konstruktion hier geprüft |
| Obfuskation | alle Klassen-IDs sind build-spezifisch; per String oder Verhalten auflösen |
| Research archive-Tiers | wo das Research archive `inferred` sagt, sagt dieser Report `inferred`; die Registry-Zusammenfassungen des Forschungsarchivs wurden anhand der Detailreports korrigiert (Abschnitte 10, 17) |
| In diesem Durchgang nicht neu verifiziert | Algorithmus-Bodies aus 2.26.36.1 / 2.26.41.6 übernommen (PKCS1-Layout, Noise-Mix-Reihenfolge, Link-Code-Schritte, syncd-Record-Layout, WASafe-Envelope); nur die in 1.3 aufgeführten Literale wurden in 2.27.2.2 erneut geprüft |
| Nicht abgedeckt | Baileys-/whatsmeow-Vergleich und Status von Baileys-PR 2690 (extern, nicht geprüft) |

### 18.2 Unbekannt / unverifiziert

| # | Eintrag | Warum offen |
|---|------|----------|
| U1 | OPAQUE-Ciphersuite-ID, KE1- / KE2- / KE3- und Registration-Record-Layouts, AKE-Variante, Envelope-Inhalt | native State-Machine nicht dekompiliert |
| U2 | Welche VOPRF-Bibliothek OPAQUE aufruft (libsignal VOPRF06 vs ACS-Libs) | keine Call-Site nachverfolgt; VOPRF06-Bindung ist inferred |
| U3 | Welcher OPAQUE-Stack einen Live-Login bedient (`libwhatsapp.so` vs Vesta / `opaque-ke`) | beide vorhanden |
| U4 | PBKDF2-Iterationszahl (`100000` ist aus einem Java-Argument inferred) | Aufrufer-Argument, keine Konstante in der nativen Funktion |
| U5 | WAFFLE-KDF vom X25519-Shared-Secret zum AES-Key, GCM-Nonce-Ableitung | aus dem Dekompilat nicht rekonstruiert |
| U6 | WASafe-Server-Public-Key-Rotation, Signal-Inhalte, `WASafeDetectionType`-Werte, Property- und Dateinamen (ruhend verschlüsselt) | Strings geschützt, keine Laufzeit |
| U7 | Shortcake-Transkript, AEAD, KEM-Secret-Mixing | monomorphisiertes Rust, braucht einen Live-Hook |
| U8 | Shortcake-`selectedSuite`-Konsument und die Bedeutung von `XWING` | kein Leser gefunden; Deutung inferred |
| U9 | Call-Key-Layouts (46 B), Android-`info`-Strings, SFrame- und Hop-by-Hop-Ketten | nativ, undekompiliert; Cobalt-Ketten sind für Android unverifiziert |
| U10 | crypt15-Ciphertext-Layout im APK, Header-Offsets, die `\x01`-Behandlung im Tool | Cipher-Layout nicht gelesen; Tool nie an einer echten Datei ausgeführt |
| U11 | `Report Token`-Ableitung (nativ) und die GCM-Routine auf Byte-Ebene | nativer Body nicht gelesen |
| U12 | Media-HKDF-Call-Site und Längen-Argument in 2.27.2.2; `non-e2ee-media-key`-Konsumenten und Call-Site von Flag **24661** | nicht erneut lokalisiert |
| U13 | Ob die ADV-Kette `oxidized-curve25519` oder den Java-Provider aufruft | Call-Site nicht nachverfolgt |
| U14 | Live-Key-Größe des `#PWD_WA`-RSA-Keys (2048 vs 4096) | Research archive-Notiz ist in sich widersprüchlich; kein Live-Abruf |
| U15 | Noise: PQ-Key-Ableitung, IK-Resume-Transkript, TLV-Platzierung innerhalb von `ServerHello.payload` in 2.27.2.2 | nicht erneut verifiziert |
| U16 | `Canonical Ent Companion Nonce Encrypt` Konstruktion | nur Label |
| U17 | `#PWD_WAFFLE:12` Blob-Layout und Rolle | nur Strings |
| U18 | `message_secret` Workaround aus 17.2 und das `thumbnail-image`-Mismatch aus 17.3 | aus dem Lesen des Tools abgeleitet, kein Test mit mitgeschnittenen Daten |
