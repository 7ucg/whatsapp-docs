<!-- src-sha1: 5b13c3f7b36a9c8020c6b30e797517ca2cfae4d1 -->
# WhatsApp Client-Integrität — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-17
**Umfang:** Android-Client-Integrität und Attestation — Keystore Key Attestation ("blacknoise"), Play Integrity (Java-Standard-API und native Classic-API), native WASafe-Token-Library, `integrity_payload` / `keystore_attestation`-Stanzas, Registrierungsparameter `gpia`, App-Signatur-Selbstcheck, Install-Source-Flag, Root-/Emulator-/Modded-Client-Telemetrie (`wam_daily`), was gegated vs. nur gemeldet wird, was unbekannt bleibt

---

## 1. Was "Client-Integrität" in diesem Build ist

Es existiert kein einziges Gate. Der Client erzeugt mehrere unabhängige Proofs und Signale; jedes davon wird auf dem Gerät erzeugt und an den Server gesendet. Es wurde kein clientseitiger Code gefunden, der sich auf einem modifizierten, gerooteten oder neu signierten Client zu laufen verweigert. Alle Aussagen beruhen auf statischer Analyse der dekompilierten APK (`versionCode 264100600`). Tiers: **found** = im Code gelesen, **inferred** = abgeleitet, **unknown** = statisch nicht auflösbar.

Obfuskierte Namen sind pro Build und wurden aus stabilen Strings in 2.26.41.6 neu aufgelöst.

| Mechanismus | Erzeugt | Gesendet als | Serververwendung |
|-----------|----------|---------|-----------|
| Keystore Key Attestation, interner Log-Tag `blacknoise` (`C25730yT`) | DER-Zertifikatskette eines `AndroidKeyStore`-EC-Keys mit Attestation-Challenge | `<ib><keystore_attestation>`-Stanza; Übergabe an Native bei Registrierung; Passkey- und Companion-Pairing-Pfade | unknown (nicht beobachtbar) |
| Play Integrity, Java-Standard-API (`C45007Jkc`) | Standard-Integrity-Token (`gpia`) | HTTP-Registrierungsparameter `gpia`; Companion-Pairing-Token ("md-pairing") | unknown |
| Play Integrity, native Classic-API (`libwhatsapp.so`, `WAJIntegrityGpiaStatusRequest`) | Classic-Integrity-Token via JNI | `<ib><integrity_payload>` (Java-Sink found; Verbindung zum nativen Erzeuger inferred) | unknown |
| WASafe (`libwasafe.so`, `libwasafedeps.so`) | ECIES-artiger verschlüsselter Blob aus caller-übergebenen Daten, base64 | unknown sink | unknown |
| App-Signatur-Selbstcheck (`AbstractC38241gg`, `C27965CCj`) | Wert 0/1 | WAM Common-Attribute **6251** | unknown |
| Install-Source-Flag (`CHH`) | boolescher Wert `com.android.vending`-Installer | WAM-Attribute `install_source_official`, **10255** | unknown |
| Device-State-Flags (`Cdt` → `C0Fp`) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user` | WAM-Event `wam_daily` | unknown |
| Support-Diagnostik (`C00L.A0F`) | Tag "rted" | Contact-us-/Debug-Report-Strings | nur Support |

Keine Integrity-Attestation, nicht verwechseln (siehe 11): `com.whatsapp.integrityai` (Scam-Erkennung auf dem Gerät), `bizintegritysignals`, WFAC-Ban-UI (`com.whatsapp.waffle.wfac`), Account-Linking (`com.whatsapp.waffle`).

| Entität | Name in 2.26.41.6 | Rolle |
|--------|----------------|------|
| Keystore Attestation | `C25730yT` | Key-Paar, Zertifikatskette, Signierung (`A00`/`A01` Alias, `A02` Generierung, `A03` Kette, `A07` Signatur) |
| Attestation-Modus-Enum | `C02U` | `C02U.A00` = dynamisch, `C02U.A01` = statisch |
| Stanza-Sender-Runnable | `RunnableC48591z1` Case 3 via `C41141ly` | sendet `keystore_attestation` |
| Connected-Handler | `A01` im Connection-Handler (`smali/X/0Yq`) | plant `sendKeystoreAttestation` |
| Registrierungszeit-Job | `C25810yb`, `KZ2` Case 39, `K49.A0s` | statische Attestation an Native, Tag `regtime_ka` |
| Companion-Pre-Warm | `H1K` (Attestation), `H1J` (Play Integrity) | cacht Kette/Token für Pairing |
| Play-Integrity-Wrapper | `C45007Jkc` | Standard-API: Prepare + Request |
| Registrierungs-HTTP | `K49` | fügt `gpia` zu Request-Parametern hinzu |
| JNI-Bridge | `com.whatsapp.wamsys.JniBridge` | `sendAttestationResult`, `jnidispatch*`-Callbacks, `wsafeplatform_context` |
| Signatur-Gate | `AbstractC38241gg` | Versionsfenster + SHA-1 des Signing-Zertifikats |
| Signatur-Verifier | `C27965CCj` | Paketname + SHA-256 des Signing-Zertifikats gegen eingebettete Werte |
| Install-Source-Future | `CHH` | `install_source_official` |
| WAM-Daily-Event | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | Device-Flags |
| WAM-Flag-Füller | `Cdt` (smali) | befüllt die Booleans von `C0Fp` |
| Root-/Emulator-Helper | `C00L` | `A0F` Root, `A0C` Emulator, `A0B` Custom-ROM, `A0D` Test-Automation |

---

## 2. Keystore Key Attestation ("blacknoise")

### 2.1 Key-Generierung (`C25730yT.A02`)

Alles gegated durch ab-prop **1934** (`A06()`, Default `true`).

| Item | Wert | Tier |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| Key-Zweck | `4` (`PURPOSE_SIGN`), Digests `SHA-256`, `SHA-512`, keine Benutzerauthentifizierung erforderlich | found |
| Algorithmus | ab-prop **2076**, Default `"EC"`; `"RSA"` fügt `PKCS1`-Padding hinzu | found |
| Signaturalgorithmus | ab-prop **2075**, Default `"SHA256withECDSA"` | found |
| Alias-Basis | ab-prop **2074**, Default `the_well_of_wishes_awaits_in_the_crypt_of_decay`; fest kodierter Fallback `my_personal_mini_pony`, wenn die Prop null ist | found |
| Alias | dynamisch: `<base>[_<suffix>]`; statisch: `<base>_static[_<suffix>]`; Suffix = zufällige UUID, gespeichert in Prefs `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`, rotiert, wenn eine Regenerierung einen vorhandenen Suffix findet | found |
| Zertifikatsgültigkeit | jetzt + ab-prop **2079** Sekunden (Default 86400) | found |
| Attestation-Challenge | nur ab SDK >= 24 gesetzt | found |
| Device-Properties-Attestation | `setDevicePropertiesAttestationIncluded(true)` ab SDK >= 31; bei `ProviderException` erneuter Versuch ohne (Log `blacknoise/disbabling device ids att`) | found |

Layout der Attestation-Challenge (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 Refresh und Throttling

| Pref / Prop | Bedeutung | Default | Tier |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | dynamischer Key wird neu erzeugt, wenn älter als dies | 86400 s | found |
| `ka_static_refresh_ts` + ab-prop **4878** | Refresh des statischen Keys | 600 s | found |
| `ka_retried_ts` + ab-prop **2427** | dynamisch: Regenerierung zu früh versucht -> Log `regeneration attempted too soon, waiting` | 600 s | found |
| `A04()` | löscht beide Aliase und nullt alle `ka_*`-Prefs | – | found |

### 2.3 Zertifikatskette (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`, jedes Zertifikat `getEncoded()` (DER), in umgekehrter Reihenfolge (Root zuerst, Leaf zuletzt) zu einem Byte-Array zusammengefügt. Leere Kette loggt `empty list of certificates found`. Fehler werden an den Error-Reporter als `attestation-creation`, `attestation-nocertchain`, `attestation-nosign` gemeldet (found). Timing wird als `att-gen` / `att-sign` geloggt (found).

### 2.4 Signierung (`C25730yT.A07`)

`Signature.getInstance(prop 2075)` über eine caller-übergebene Payload mit dem statischen Key. Fehlender Key-Eintrag -> `attestation-nosign` "cannot sign payload, att pair missing". Aufrufer von `A07` wurden im dekompilierten Code nicht gefunden (Dekompilierlücken möglich); wohin eine Signatur gesendet würde, ist unknown.

### 2.5 Vier Konsumenten der Kette

| # | Trigger | Modus | Nonce | Sink | Tier |
|---|---------|------|-------|------|------|
| 1 | Server verbunden (`handleConnected` im Connection-Handler, Job-Name `sendKeystoreAttestation`) | dynamisch (`C02U.A00`) | öffentlicher statischer Noise-Client-Key (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>` via `C10140Tq.A0X(node, 6)` | found |
| 2 | Registrierung (`K49.A0s`, Job `regtime_ka`, Runnable `KZ2` Case 39) | statisch (`C02U.A01`) | öffentlicher statischer Client-Key | `JniBridge.jvidispatchIOO(1, ctx, chain)` in Native, mit Retry/Backoff (ab-props **2863** 1000 ms, **2864** 5 Versuche); `K49.A0s` wartet bis zu ab-prop **4696** (1880 ms), wenn dazu aufgefordert | found (native Nutzung unknown) |
| 3 | Start der Companion-Registrierung (`C0YS` `startcompanionreg` -> `H1K.A00`) | dynamisch | öffentlicher statischer Client-Key | gecacht in `H1K` (Feld `A02`), aktualisiert von einem `KeyAttestationLifetimeManager`-artigen Helper; gegated durch ab-props **6430** (Default `true`), **7217** (Bucket), Intervall **6431** (600000 ms), Retries **6433**/**6434** | found (Cache); Konsument der gecachten Bytes nicht aufgelöst: unknown |
| 4 | Passkey-Server-API (`I16` Case 18, `PasskeyServerApiImpl`) | dynamisch | serverseitig vorgegebene Bytes | an den Passkey-Caller zurückgegeben | found (was der Caller damit tut ist unknown) |

Stanza-Gate für #1: `A06()` und ab-prop **1935** (Default `true`), höchstens einmal pro ab-prop **2067** Sekunden (Default 86400), gespeichert in Pref `ka_stanza_sent_ts`. Eine null-Kette loggt `blacknoise: got null attestation chain in custom stanza` und sendet nichts (found).

Stanza-Form (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` ist zugleich ein Dictionary-Token (zweites Dictionary, `AbstractC40911lb.A01[0]`), wird also als Token auf der Leitung kodiert (found).

Bindung: Da die Nonce in #1 bis #3 der öffentliche statische Noise-Key des Clients selbst ist, trägt die Challenge-Extension der Zertifikatskette den Identity-Key und bindet so den Hardware-Key an den statischen Key des Accounts (inferred aus der Nonce-Wahl; Serverprüfung unknown).

---

## 3. Play Integrity

### 3.1 Java-Standard-API (`C45007Jkc`)

| Item | Wert | Tier |
|------|-------|------|
| API | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| Cloud-Projektnummer | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| Prepare (`A00(callback, tag)`) | tag-gekennzeichnet; wird übersprungen, wenn bereits ein Token-Provider existiert; verweigert ohne Netzwerk; max. 5 Prepares pro 60 s (Pref `pref_gpia_prepare_call_count_in_last_interval`) | found |
| Request (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`; schlägt mit 1003 fehl ohne Provider | found |
| Interne Fehlercodes (`JCX`) | 1001 kein Netzwerk, 1002 zu viele Prepare-Aufrufe, 1003 nicht prepared, 1004 Timeout (`C47238Kk7`), 1005 kein statischer Key (`Kmc`) | found |
| Error-Reporter-Events (`GKY`) | `ka_at_md_generate_attestation`, `gpia_at_md_prepare`, `gpia_at_md_generate_attestation` | found |

Prepare-Aufrufstellen (found): `RegisterPhone` (Tag `register_phone`), `VerifyPhoneNumber` (Tag `verify_phone`), Companion-Pairing (Tag `md-pairing`, `H1J`), plus ein Retry-Pfad in `C41354Hz3`.

### 3.2 HTTP-Registrierungsparameter `gpia`

`K49.A0V` fügt der Registrierungs-HTTP-Request-Map ein Feld hinzu:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| Item | Wert | Tier |
|------|-------|------|
| Gate | ab-prop **3753**, Default `false` | found |
| Nonce | base64 (Flags 3) des öffentlichen statischen Client-Keys (`C25710yR.A0H()`); null-Key -> Fehler 1005 | found |
| Hinzugefügt in | `checkIfExists` (zwei Codepfade), `verifySecurityCode` | found |
| Andere Requests (Code-Request, finale Registrierung) | `A0V` wird dort im dekompilierten Code nicht aufgerufen | found (Abwesenheit im Dekompilat) |
| Timing-Metrik | `gpia-param-prepare` | found |

Default `false` bedeutet, der Parameter wird nur gesendet, wenn der Server Prop 3753 aktiviert. Ob der Registrierungsserver ihn verlangt: unknown.

### 3.3 Companion-Pairing-Token

`H1J` (gegated durch `A07(...)`, Prop **7006** Default `false`, Intervall **7007** = 21600000 ms) bereitet vor ("md-pairing"), und `I16` Case 3 fordert ein Token an mit Nonce = base64(statischer Public Key, Flags 3), Timeout Prop **7010** (1000 ms). Fehler werden als `gpia_at_md_prepare` / `gpia_at_md_generate_attestation` geloggt. Der Konsument des Tokens ist nicht aufgelöst (unknown).

### 3.4 Native Classic-API und `integrity_payload`

Strings in `libwhatsapp.so` (found): `WAJIntegrityGpiaStatusRequest`, `WAJIntegrityGpiaStatusRequestAttributes`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, sowie JNI-Signaturen für `IntegrityManagerFactory.create(Context)`, `IntegrityTokenRequest.Builder` (`setNonce`, `setCloudProjectNumber`), `IntegrityManager.requestIntegrityToken`. Der native Code steuert Play Integrity (Classic Request) also selbst via JNI.

Java-Sink (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

Der Metrik-Typ-String `safety-net-attestation` ist ein Legacy-Label; es wird keine SafetyNet-API verwendet (siehe 10). Die Aussage "natives `WAJIntegrityGpiaStatusRequest` erzeugt den `integrity_payload`-String" ist **inferred** aus den Namen; die Aufrufkette im gestripten nativen Code wurde nicht nachvollzogen. Was einen nativen Status-Request auslöst (Client-Zeitplan vs. Server-Anfrage) ist unknown.

Native liest ab-props über `jnidispatchIII(feature, kind)`; gemappte IDs (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` gibt den ab-prop-String **10266** zurück (Default leer). Zweck dieser Props ist unknown.

### 3.5 Weitere Play-Integrity-Nutzer

| Klasse | Nutzung | Tier |
|-------|-----|------|
| `JK4`, `KM0`-Familie | reCAPTCHA Enterprise SDK (`recaptcha.net`) mit eigenem `StandardIntegrityManager`; Ergebnis geht in den HTTP-Parameter `recaptcha` (`K49.A0Z`), wenn vorhanden | found |
| `KLL`, `KLN`, `C42885In8`… | gebündelte Play-Core-Integrity-Implementierung (Library-Code) | found |

---

## 4. Native WASafe-Library

### 4.1 Java-Seite

| Hook | Verhalten | Tier |
|------|-----------|------|
| `jnidispatchI(4)` | lädt `libwasafe.so` (`"wasafe"`), loggt `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` bei `UnsatisfiedLinkError` | found |
| `jnidispatchI(5)` | gibt Pref `runtime_override` aus SharedPreferences `wsafeplatform_context` zurück, sonst Konstante `1090327562` | found |
| WAM-Attribut **15611** | dieselbe Konstante, als String `1090327562` in Common-Attributes geschrieben | found |

Die Bedeutung von `1090327562` ist unknown (Kandidat: WASafe-Runtime-/Detection-Type-Wert, nicht verifiziert).

### 4.2 `libwasafe.so` (14480 Bytes, arm64, gestript)

Exporte: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Importe: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) und `WASafeDepsCrypto*` aus `libwasafedeps.so`.

| Funktion | Dekompiliertes Verhalten | Tier |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | speichert `x` (Detection-Type) in einer globalen Variable, löscht eine zweite globale Variable | found |
| `WASafeSignalsPrepare()` | schreibt die Status-Konstante `0x1092` in eine globale Variable; keine weitere Arbeit | found |
| `WASafeSignalsGetBase64EncodedData()` | leitet die Daten/Länge des Kontexts durch Encrypt+Base64 (`sub_6a00`) und gibt `{ptr, len}` zurück | found |

Dieser Build von `libwasafe.so` enthält keine Signalsammlung: keine Root-, Debugger-, Hook-, Emulator- oder Dateipfad-Strings, und der einzige Filesystem-Import ist `stat`. `libwhatsapp.so` enthält außerdem einen String `WASafeSignalsStub` und `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` mit den Log-Tags `safesignals/prepare` und `safesignals/generate` (found). Woher die verschlüsselten Daten stammen, ist unknown.

### 4.3 `libwasafedeps.so`

Exportiert `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; importiert mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`). Struktur (found aus Importen und Namen): zufälliger ephemerer Key, Shared Secret mit einem öffentlichen Server-Key, AES-GCM, Base64. Die genaue Kurve und KDF wurden für diesen Build nicht neu dekompiliert; eine Curve25519-ECDH + AES-GCM-Konstruktion ist **inferred**. Wert und Rotation des öffentlichen Server-Keys: unknown.

#### 4.3a Dekompilierte Konstruktion von `WASafeDepsCryptoEncryptBase64` (Evidenz: 2.26.36.1 Ghidra-Dekompilat von `libwasafe.so`/`libwasafedeps.so`, found)

`WASafeDepsCryptoEncryptBase64` wurde (nicht nur per Import-/Namens-Inferenz) in einem 2.26.36.1-Extrakt dieser beiden Libraries dekompiliert. Der "inferred"-Satz aus 4.3 oben ist für diese Konstruktion überholt, die **found** und statisch RE-vollständig ist, ohne Frida-/Runtime-Schritt:

| Schritt | Operation | Tier |
|------|-----------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 Zufallsbytes, dann Curve25519-geclampt (AND-Maske der unteren Bits mit `0xf8`, OR-Setzen von Bit 6, Löschen des obersten Bits) → ephemerer X25519-privater Skalar | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → ephemerer öffentlicher X25519-Key | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — X25519-ECDH mit dem caller-übergebenen öffentlichen Server-Key (`WASafeDepsCryptoInputSetServerPublicKey`) → Shared Secret; der ephemere Skalar wird anschließend mit `mbedtls_platform_zeroize` gelöscht | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — AES-GCM verschlüsselt die Signaldaten (`WASafeDepsCryptoInputSetData`) unter einem aus dem Shared Secret abgeleiteten Key; Eingabelänge begrenzt auf `< 0x2801` (10241 Bytes) | found |
| 5 | Ausgabe = `ephemeral_pub ‖ AES-GCM-Ciphertext+Tag`, base64-kodiert — der Wert, den `WASafeSignalsGetBase64EncodedData` (4.2) als Token zurückgibt | found |

Funktionsnamen sind wie dekompiliert (`FUN_0010597c` etc. sind Ghidra-Auto-Namen in diesem Extrakt, nicht auf ein Library-Symbol aufgelöst). In diesem Build weiterhin offen, durch Obiges nicht aufgelöst und nicht als found restatet: die KDF vom X25519-Shared-Secret zum AES-GCM-Key, die Ableitung der GCM-Nonce, sowie Wert/Rotation des öffentlichen Server-Keys (alle unknown, wie in 4.3). Die konkreten Device-Signale, die durch diese Konstruktion verschlüsselt werden, und die Enum-Werte von `WASafeDetectionType` sind ebenfalls unknown — `WASafeSignalsPrepare` ist in diesem Build ein Stub (4.2, "schreibt die Status-Konstante `0x1092` in eine globale Variable; keine weitere Arbeit"), es wurde also keine Signalsammlung beobachtet, die man dekompilieren könnte; ein vollständigerer Build oder caller-übergebene Daten via `...SetData` würden die echten Signalbytes tragen, dieser nicht.

---

## 5. App-Signatur-Selbstcheck und Install-Source

### 5.1 Gate (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

Das Versionsfenster beginnt beim `versionCode` dieses Builds (264100600). Das Ergebnis wird statisch gecacht.

### 5.2 Verifier (`C27965CCj.A00(pkg, certBytes)`)

| Schritt | Verhalten | Tier |
|------|-----------|------|
| 1 | Paketname XOR-maskiert mit einem 5-Byte-Key und mit zwei eingebetteten Byte-Arrays verglichen, die sich zu `com.whatsapp` und `com.whatsapp.w4b` decodieren | found |
| 2 | Ist das Paket keines von beiden: liefert sofort `true` | found |
| 3 | Sonst SHA-256 der Zertifikatsbytes, XOR-maskiert und mit zwei eingebetteten 32-Byte-Werten verglichen; Treffer -> `false`, keine Übereinstimmung -> `true` | found |

Dekompilierung dieser Methode schlug fehl; Schritte aus dem Instruktions-Dump gelesen.

### 5.3 Konsument

Innerhalb von WAM `initializeCommonAttributes` (Runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

Also bedeutet **6251 = 1** "Signing-Zertifikat stimmt mit WhatsApps eingebetteten Werten überein" (found); 0 bedeutet Nichtübereinstimmung oder Build außerhalb des Fensters (found). Der Wert wird nur in der Telemetrie gemeldet. Nichts im Client reagiert darauf (kein Codepfad gefunden, der das Ergebnis liest, um zu blockieren oder herabzustufen). Serververwendung: unknown.

### 5.4 Install-Source

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, sonst `getInstallerPackageName`) verglichen mit `com.android.vending` (`C18970md`, `RunnableC29340CoR`): gespeichert im Future `CHH.A01`. Gemeldet als WAM-Attribut **10255** und als `install_source_official` in Logging-Attribut-Sets (`HO4`, `C08650Nr`, `AbstractC35718FdU`). Außerdem `C0Fp`-Feld `install_source` (`wam_daily`). Separate Verwendungen desselben Vergleichs wählen den Voltron-Modul-Installer aus (`AbstractC12860bs`) (found). Das Ergebnis ist Telemetrie plus Modul-Download-Routing; keine Enforcement gefunden.

---

## 6. Root-, Emulator- und Modded-Client-Signale

### 6.1 `wam_daily`-Device-Flags

`C0Fp` ist das `wam_daily`-Event (`getEventNameForFalco()`); seine unten aufgeführten Felder werden in `Cdt` (smali) befüllt. Gemeldet, nicht enforced (found).

| Feld | Quelle | Tier |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` | found |
| `is_using_custom_rom` | `C00L.A0B()` (Kernel-/Hersteller-/Display-Strings: cyanogen, debug, Darky, XDAndroid, MIUI…) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` erfolgreich (Klasse fehlt in dieser APK; typischerweise von Drittanbieter-Clients gebündelt) | found (Check); "typischerweise gebündelt" inferred |
| `is_genymotion` | Paket-Probe für die `com.genymotion.superuser`-Region in `Cdt`; genaue Bedingung teilweise nachvollzogen | found (Probe), Logik inferred |
| `is_monkeyrunner_running` | Quelle nicht aufgelöst | unknown |
| `google_play_services_available`, `google_play_services_version`, `install_source` | im selben Event enthalten | found |

### 6.2 Root-Heuristik `C00L.A0F`

Statisch gecacht. Wahr, wenn eines von: `Build.TAGS` enthält `test-keys`; `/system/app/Superuser.apk` existiert; `su`-Executable unter `/system/bin/su` oder `/system/xbin/su` (`canExecute`), mit zusätzlichem Logging `app/dly`; emulator-artiges Produkt/Modell/Hersteller (`sdk`) oder keine SIM/Telephony (das `z`-Flag wird nur für das Log-Suffix verwendet, found). Verwandte Helper: `A0C` Emulator (`generic` Brand/Device, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` Test-Automation (System-Property `fb.running_sapienz`).

### 6.3 Wo `A0F` konsumiert wird

| Konsument | Nutzung | Tier |
|----------|-----|------|
| Debug-Report-Builder `C10V` | fügt `DC-RTED` (Root) und `DC-BACRM` (Custom-ROM) dem Diagnosetext hinzu | found |
| Contact-us-Diagnostik-Map `C1Z` | Key `diagnostic` = `rted ` (und `nw-wap `, wenn `org.acra.ACRA` vorhanden ist) | found |
| `C28049CFz` (Verifizierungs-Flow-State) | Contact-us-Kontext `register-phone-rtd` auf dem Telefonnummer-Screen | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (Crash-Reporter "lacrima") | `ExtraDeviceInfoCollector` schreibt Root-Flag (`test-keys`, `Superuser.apk`, `su` im `PATH`) in Crash-Reports | found |

Keiner davon blockiert Registrierung oder Messaging (found: kein Branch beendet den Flow auf Basis dieser Booleans). Ob der Server `wam_daily`-Flags gewichtet: unknown.

### 6.4 Nicht gefunden

| Check | Ergebnis |
|-------|--------|
| Magisk-, Xposed- (`de.robv`), Substrate-, Frida-Strings in WhatsApp-Code (`libwhatsapp.so`, Java) | nicht gefunden |
| `ro.kernel.qemu`, `FLAG_DEBUGGABLE`-Selbstcheck | nicht gefunden |
| Banned-Package-Liste für benannte Mod-Clients (GB, FM, Plus) | nicht gefunden |
| dex-/Asset-CRC-Selbstcheck | in diesem Durchgang nicht gefunden (nicht erschöpfend durchsucht) |
| Hardware-backed-Key-Check (`KeyInfo.isInsideSecureHardware`) in WhatsApps eigenem Attestation-Code | nicht gefunden (nur in Library-Klassen `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | nirgends in der APK gefunden (Java, smali, Assets, Native) |
| `SafetyNet`-API | nicht gefunden |

`isDebuggerConnected` erscheint nur im ANR-Detektor (`SigquitBasedANRDetector`) und in Crash-Helpern.

---

## 7. Feature-Flags und ab-props

| ID | Wert/Default | Steuert |
|----|-----------------|----------|
| **1934** | `true` | Master-Gate von blacknoise (`C25730yT.A06`) |
| **1935** | `true` | sendet `keystore_attestation`-Stanza nach Connect |
| **2067** | 86400 | min. Sekunden zwischen Stanza-Sendungen |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | Key-Alias-Basis |
| **2075** | `SHA256withECDSA` | Signaturalgorithmus |
| **2076** | `EC` | Key-Algorithmus |
| **2078** | 32 | Länge der zufälligen Nonce |
| **2079** | 86400 | Zertifikatsgültigkeit und dynamisches Refresh in Sekunden |
| **2427** | 600 | min. Sekunden zwischen dynamischen Regenerierungen |
| **4878** | 600 | statisches Refresh in Sekunden |
| **2863** / **2864** | 1000 / 5 | Registrierungszeit-Backoff-Basis (ms) / Versuche |
| **4696** | 1880 | Registrierungswartezeit auf Attestation (ms) |
| **3753** | `false` | Registrierungsparameter `gpia` |
| **4263** | 1800 | `gpia`-Request-Timeout |
| **6430** | `true` | Companion-Attestation-Pre-Warm (`H1K`) |
| **6431** | 600000 | Cache-Alter der Companion-Attestation (ms) |
| **6433** / **6434** | 5 / 1000 | Versuche/Timeout des Companion-Attestation-Lifetime-Managers |
| **7217** | 1 | Modulus des Companion-Attestation-Buckets |
| **7006** | `false` | Companion-Play-Integrity-Pre-Warm (`H1J`) |
| **7007** | 21600000 | Cache-Alter des Companion-Tokens (ms) |
| **7009** / **7010** | 5 / 1000 | Versuche/Timeout der Companion-Play-Integrity |
| **10266** | leerer String | an Native übergebener String via `jnidispatchO(1)` |
| **26215** | `false` | alternativer verifySecurityCode-Pfad in `K49` (nicht integritätsspezifisch) |

Defaults sind die eincompilierten Werte; der Server kann ab-props überschreiben (found: Prop-Tabelle; Serverwerte unknown).

---

## 8. Fehlerfälle

| Symptom | Ursache | Fix/Hinweis |
|---------|-------|-----------|
| Keine `keystore_attestation`-Stanza | Prop 1934 oder 1935 false; innerhalb der letzten 2067 s gesendet; null-Kette | by design |
| Fehlerbericht `attestation-creation` | Key-Generierung fehlgeschlagen (`ProviderException`, kein TEE) | später erneut versucht, gedrosselt durch 2427 |
| `attestation-nocertchain` | `getCertificateChain` fehlgeschlagen oder leer | – |
| `attestation-nosign` | `A07` ohne statischen Key-Eintrag aufgerufen | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts` innerhalb von 600 s | warten |
| `blacknoise: not boostrapped for reg` | `C25810yb.A00` false zum Registrierungszeitpunkt | Attestation für diese Registrierung übersprungen |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | kein Netzwerk / > 5 Prepares pro 60 s / nicht prepared / Timeout / kein statischer Key | interne Codes (`JCX`) |
| `gpia` fehlt im Registrierungsrequest | Prop 3753 false oder Request fehlgeschlagen (null-Ergebnis als leer eingesetzt) | siehe 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | nur geloggt |
| Signatur-Attribut 6251 = 0 | neu signierte APK, anderes Zertifikat, oder Build außerhalb von `264100600..264100608` | nur Telemetrie |

---

## 9. Baileys/Protokoll-Clients

| Item | Aussage | Tier |
|------|-----------|------|
| App-seitige Checks | Ein reiner Protokoll-Client führt keinen der obigen Codes jemals aus | found (per Definition) |
| `keystore_attestation`/`integrity_payload`-Stanzas | Ein Client, der sie auslässt, sendet sie schlicht nicht; ob der Server solche Accounts zurückweist, einschränkt oder markiert: unknown | unknown |
| Registrierungsparameter `gpia` | Standardmäßig optional (Prop 3753 `false`); serverseitige Durchsetzung je Region/Account: unknown | unknown |
| Attestation fälschen | Die Kette muss in Hardware-/Google-Roots verwurzelt sein und die Challenge tragen; kein Client-Secret zum Kopieren, Validierung liegt beim Server | inferred |
| Bekanntes Risiko | Serverseitige Policy hängt von Daten ab, die dieser Report nicht beobachten kann (Verhalten, Account-Alter) | unknown |

Fix: statisch nicht ableitbar. Das Senden fabrizierter Werte wird durch keine hier gefundene Evidenz gestützt.

---

## 10. Wichtige Unterscheidungen

| Nicht verwechseln | Fakt |
|----------------|------|
| Metrik-String `safety-net-attestation` vs. SafetyNet | nur ein Label; die Payload stammt von Play Integrity; im Code existiert keine SafetyNet-API |
| `keystore_attestation` vs. `integrity_payload` | unterschiedliche Stanzas: DER-Zertifikatskette (Bytes) vs. Play-Integrity-Token-String; unterschiedliche Erzeuger (Java/Keystore vs. Native/Play) |
| Java `gpia` (Standard-API, Request-Hash) vs. native Classic-GPIA | unterschiedliche APIs und Sinks (HTTP-Parameter vs. `<ib>`); Nonce-Konstruktion der nativen Variante nicht nachvollzogen |
| Statische vs. dynamische Attestation | statischer Alias `..._static` (Registrierung), dynamischer Alias (nach Connect, Companion, Passkey) |
| Nonce | öffentlicher statischer Client-Key bei drei Konsumenten; serverseitige Bytes beim Passkey-Konsumenten |
| `blacknoise` vs. WASafe | Keystore-Attestation (Java) vs. native verschlüsselte-Blob-Library |
| WASafe vs. "Signale" | `libwasafe.so` sammelt in diesem Build nichts; der Name impliziert Signale, der Code tut es nicht |
| 6251 vs. 10255 | Signaturübereinstimmung vs. Play-Installer |
| `is_whatsapp_plus_user` vs. Mod-Client-Allowlist | eine reflektive Klassen-Probe; es existiert keine Allowlist |
| `integrityai`, `bizintegritysignals` | Content-/Business-Safety-Features (Scam-Erkennung, Business-Signal-UI), keine Client-Attestation |
| WFAC/`waffle` | Ban-UI und Account-Linking, keine Attestation-Komponente |
| Reporting vs. Enforcement | alle gefundenen Root-, Emulator-, Signatur- und Installer-Ergebnisse sind Telemetrie oder Support-Text |

---

## 11. Verwandte Komponenten, die keine Client-Attestation sind

| Komponente | Fakten | Tier |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, Modell-Download (`IntegrityAiModelDownloadCoordinator`, Device-Tier), Opt-in-UI `ScamDetectionSettingsActivity`; Result-Store-Tag `IntegrityAi/ScamDetectionResultStore`; ein nativer Klassifikator namens `kaleidoscope` wurde für diesen Build nicht neu verifiziert | found (Struktur); nativer Teil unknown |
| `com.whatsapp.bizintegritysignals` | GraphQL-Fetcher und -Manager für in der UI angezeigte Business-Integritätssignale | found |
| `com.whatsapp.waffle.wfac` | Ban-Entscheidungs-UI (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` und verwandte | Account-Linking, SSO, Crossposting, Altersprüfung | found |

---

## 12. End-to-End-Flow

```
[Registration screens: RegisterPhone / VerifyPhoneNumber]
    │  C45007Jkc.A00  prepareIntegrityToken (cloud project 293955441834, tag register_phone / verify_phone)
    │  K49.A0s  "regtime_ka": C25730yT.A03(static)  nonce = static pubkey
    │      └── JniBridge.jvidispatchIOO(1, ctx, chain)  ──►  [native wamsys]  (use unknown)
    ▼
[K49 HTTP: exist / verifySecurityCode]
    │  if ab-prop 3753:  gpia = standard-API token, requestHash = b64(static pubkey)
    ▼
[WA registration server]  (validation not observed)

[Connected session]
    │  handleConnected ─► job "sendKeystoreAttestation"
    │  ab-props 1934 && 1935, once per 86400 s
    │  C25730yT.A03(dynamic, nonce = static pubkey) ─ AndroidKeyStore EC key, challenge = ts ‖ 0x1F ‖ nonce
    ▼
<ib><keystore_attestation>DER chain, root first</keystore_attestation></ib>
    ▼
[WA server]  (use unknown)

[Native libwhatsapp]  WAJIntegrityGpiaStatusRequest ─► classic IntegrityManager via JNI   (inferred link)
    │  JniBridge callback sendAttestationResult
    ▼
<ib><integrity_payload>token</integrity_payload></ib>   (node code 194)
    ▼
[WA server]  (use unknown)

[Companion pairing]
    │  C0YS startcompanionreg ─► H1K (chain cache) + H1J (GPIA token, tag md-pairing)
    ▼  consumer of cached bytes/token: unknown

[Telemetry, daily and common attributes]
    │  6251 signature match, 10255 Play installer, 15611 wasafe constant
    │  wam_daily: is_rooted, is_genymotion, is_using_custom_rom, is_whatsapp_plus_user, install_source
    ▼
[WA server]  (use unknown)
```

---

## 13. Unbekannte Punkte

| Frage | Warum unknown |
|----------|-------------|
| Serverseitige Validierung und Enforcement irgendeines Tokens | Serverseite, kein Traffic beobachtet |
| Was den nativen `WAJIntegrityGpiaStatusRequest` auslöst und wie die Nonce aufgebaut wird | gestripter nativer Code nicht nachvollzogen (Dekompiler für die große Library hier nicht verfügbar) |
| Woher die WASafe-Eingabedaten stammen und was `1090327562` bedeutet | kein Erzeuger in den gestripten Natives gefunden |
| WASafe X25519-Shared-Secret → AES-GCM-Key-Ableitung (KDF) und GCM-Nonce-Ableitung (4.3a) | nicht neu dekompiliert; Funktionskörper nach dem ECDH-Schritt nicht nachvollzogen |
| Wert/Rotation des öffentlichen WASafe-Server-Keys (4.3a) | caller-übergeben via `WASafeDepsCryptoInputSetServerPublicKey`, kein Erzeuger gefunden |
| Konkrete WASafe-Device-Signale und Enum-Werte von `WASafeDetectionType` (4.3a) | `WASafeSignalsPrepare` ist in diesem Build ein Stub (4.2); kein Signalsammlungscode zum Dekompilieren |
| Native Nutzung der Registrierungszeit-Attestation-Bytes | nur der JNI-Eintritt (`jvidispatchIOO(1)`) ist sichtbar |
| Konsumenten der gecachten Kette von `H1K` und des Tokens von `H1J` | Aufrufstellen im dekompilierten Code nicht aufgelöst |
| Bedeutung von ab-prop 10266 und der `jnidispatchIII`-Feature-IDs | nur Werte |
| Quelle von `is_monkeyrunner_running`, genaue Bedingung von `is_genymotion` | nicht nachvollzogen |
| Aufrufer von `C25730yT.A07` (Signierung) | keine gefunden; Dekompilierlücken möglich |
| Ob für die Telemetrie-Flags irgendeine Enforcement existiert | kein Client-Branch gefunden; Server unknown |
