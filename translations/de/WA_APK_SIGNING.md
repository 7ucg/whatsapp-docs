<!-- src-sha1: f0b63d32ab5cccc47fd2311290a472d7b8c481f4 -->
# WhatsApp APK-Signierung und Release-Kanal — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** APK-Signaturschemata (v1, v2, v3, v3.1, v4), Signer-Anzahl und v3-Zertifikats-Lineage mit öffentlichen Fingerprints, Google-Play-Source-Stamp, Parität Consumer vs. Business, Split-APKs, Historie pro Build, die weiteren Signaturen im Paket (Code-Transparency-JWTs, Signature-Level-Permissions, Client-Selbstcheck), Release-Kanal-Konstanten des Beta-Builds, kompilierte und servergesteuerte Build-Ablauf-Mechanik, Beta-/Testing-Opt-in-Pfade

---

## 1. Überblick

Behandelt werden zwei verschiedene Dinge, beide zur Frage "woher kommt dieser Build und wie lange lebt er":

| Thema | Was es ist | Abschnitt |
|---|---|---|
| APK-Signatur | Android-Paketsignatur (v1 JAR + v2 + v3 + v3.1 + Google-Play-Source-Stamp). Belegt, dass die Dateien die unveränderten, über Play verteilten Artefakte der WhatsApp-Signing-Identität sind | 2-6 |
| Weitere Signaturen im APK | Code-Transparency-JWTs (anderer Schlüssel), Permissions mit `signature`-Level, der eigene Zertifikats-Selbstcheck des Clients | 7 |
| Release-Kanal | Compile-Time-Konstanten des "Beta"-Flavours des Builds 2.27.2.2, Telemetrie-Labels | 8 |
| Build-Ablauf | Kompiliertes Ablaufdatum plus servererzwungener Override (Roadblocks) | 9 |
| Beta-Auslieferungspfade | Meta-Oxygen-Opt-in, Google-Play-Testing-Opt-out-Link | 10 |

Ziele: Consumer `com.whatsapp` und Business `com.whatsapp.w4b`, beide `versionName 2.27.2.2`, `versionCode 270200200`, `minSdkVersion 23`, `targetSdkVersion 37`, `android:debuggable="false"` (`found`, `apktool.yml` + Manifest beider Bäume).

Kernfakten (`found`, für diesen Report mit `apksigner` build-tools 36.0.0 auf dem extrahierten `base.apk` und allen Split-APKs beider Apps erneut ausgeführt):

| Fakt | Wert |
|---|---|
| Verifizierte Schemata | v1, v2, v3, v3.1 = true; v4 = false (kein losgelöstes `.idsig`, erwartet) |
| Source Stamp | verifiziert, signiert von `CN=Android, OU=Android, O=Google Inc.` |
| `apksigner`-Signer-Anzahl | 1 (eine v3-Proof-of-Rotation-Lineage mit zwei Zertifikaten) |
| Aktueller Signer (SDK 33+) | `CN=WhatsApp LLC`, RSA 4096, SHA-256 `fb920d38…a6c2` |
| Legacy-Signer (SDK 24-32 und v1) | `CN=Brian Acton, O=WhatsApp Inc.`, DSA 1024, SHA-256 `3987d043…5d44` |
| Consumer vs. Business | Identische Signer-Lineage und identisches Source-Stamp-Zertifikat |
| Kompiliertes Ablaufdatum | 2027-02-01 06:05:08 UTC (Consumer), 47 Tage nach der kompilierten Build-Zeit |
| Kanal-Label | `Version 2.27.2.2 (Beta)`, `app_build=beta`, `app_distribution=store` |

Verwandte Reports: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) (§5 clientseitiger Signatur-Selbstcheck, Install Source), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) (§2.3 neu aufgelöste IDs), [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) (§6 Beta-Programm und Ablauf, dieselben Ablauf-Fakten in Feature-Katalog-Form), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (signaturgeschützter `MigrationContentProvider`).

---

## 2. Verifikation der Signaturschemata

### 2.1 Ergebnis pro Schema (2.27.2.2, Consumer und Business, Base und alle Splits)

| Schema | Verifiziert | Hinweise | Tier |
|---|---|---|---|
| v1 (JAR-Signierung) | true | Blockdateien `META-INF/BNDLTOOL.SF` und `BNDLTOOL.DSA` (Dateinamen deuten auf bundletool als Signing-Tool hin; `inferred`). `.SF` enthält `Created-By: 1.0 (Android)` und `X-Android-APK-Signed: 2, 3` | found |
| v2 | true | | found |
| v3 | true | Trägt die Rotation-Lineage (§3) | found |
| v3.1 | true | Von `apksigner` verifiziert; die Rotation zielt auf SDK 33+ (§3.2) | found |
| v4 | false | Kein `.idsig` neben den extrahierten Dateien. Nicht ausgewertet | found |
| SourceStamp | true | §4 | found |
| Anzahl Signer | 1 | Die Lineage zählt als ein Signer | found |

`X-Android-APK-Signed: 2, 3` in der v1-`.SF` ist das JAR-seitige Stripping-Schutz-Attribut: Ein Verifier, der nur v1 sieht, kann erkennen, dass v2- und v3-Blöcke entfernt wurden (allgemeines Android-Verhalten, `inferred` als Zweck; der Header-Text selbst ist `found`).

### 2.2 Welches Schema gilt pro Android-Version

| Geräte-SDK | Wirksame Signatur | Tier |
|---|---|---|
| 23 | nur v1 (v2 beginnt bei SDK 24; das Manifest-`minSdkVersion` ist 23, eine Installation auf SDK 23 stützt sich also auf die JAR-Signatur, das ist das Legacy-DSA-Zertifikat) | inferred |
| 24-32 | v3-Signer `minSdkVersion=24..32`, Legacy-Zertifikat (§3.3) | found |
| 33+ | v3-Signer `minSdkVersion=33..2147483647`, aktuelles Zertifikat (§3.2) | found |

### 2.3 Split-APKs

Jedes Bundle liefert `base.apk` plus Config-/Sprach-Splits. Alle wurden in 2.27.2.2 verifiziert (das schließt die frühere Lücke "Splits nicht geprüft").

| Split | Consumer | Business |
|---|---|---|
| `base.apk` | v1-v3.1 true, Stamp true | gleich |
| `split_config.arm64_v8a.apk` | v1-v3.1 true, Stamp true | gleich |
| `split_config.xxhdpi.apk` | v1-v3.1 true, Stamp true | gleich |
| `split_i18n_de.apk` | v1-v3.1 true, Stamp true | im lokalen Business-Bundle nicht vorhanden |

Jeder Split trägt dieselbe Zwei-Zertifikats-Lineage und dasselbe Source-Stamp-Zertifikat wie sein Base. Die Source-Stamp-Zeitstempel eines Bundles liegen innerhalb von 1 s beieinander (Consumer-Base `1797629435`, Splits `1797629434`; Business-Base `1797630364`, Splits `1797630362`/`1797630363`), das Stamping passiert also pro Bundle-Build (`found`).

---

## 3. Lineage der Signing-Zertifikate

### 3.1 Form der Lineage

| Eigenschaft | Wert | Tier |
|---|---|---|
| Container | v3-Signing-Block, Proof-of-Rotation-Kette aus 2 Zertifikaten | found |
| Alt → neu | `CN=Brian Acton` (DSA 1024) → `CN=WhatsApp LLC` (RSA 4096) | found |
| Gate | Das neue Zertifikat gilt ab SDK 33; SDK 24-32 behalten das alte | found |
| v1-Block | Nur vom Legacy-Zertifikat signiert (`BNDLTOOL.DSA`, `SHA1withDSA`) | found |
| Rotationsdatum | Nicht im Paket; die v3-Lineage trägt keines, das `apksigner` ausgibt | unknown |

### 3.2 Aktuelles Zertifikat (SDK 33+)

| Feld | Wert |
|---|---|
| DN | `CN=WhatsApp LLC, O=WhatsApp LLC, L=Menlo Park, ST=California, C=US` |
| Schlüssel | RSA 4096 |
| SHA-256 | `fb920d381bee1b2093f27dc8f13d994da629dc91887d0529b35c9a2dc4f4a6c2` |
| SHA-1 | `8b0debf9516af037c9be2f539584b97fe9781764` |
| MD5 | `0d200010f949baaa30c3764458066452` |
| Public-Key-SHA-256 | `da20616489af7f02458b5e488c3fcf7f51f7cce20360a7b7da978d23666bf660` |
| Public-Key-SHA-1 | `3bb0b191c6eddc01c5de12d53c7d6dd2984900c1` |

### 3.3 Legacy-Zertifikat (SDK 24-32 und der v1-Block)

| Feld | Wert |
|---|---|
| DN | `CN=Brian Acton, OU=Engineering, O=WhatsApp Inc., L=Santa Clara, ST=California, C=US` |
| Schlüssel | DSA 1024 (`keytool` markiert den Algorithmus als deaktiviert; Android akzeptiert ihn hier für v1/v3 weiterhin) |
| Gültigkeit (keytool, lokale Sicht) | 2010-06-26 bis 2044-02-16; Seriennummer `4c2536a4` |
| SHA-256 | `3987d043d10aefaf5a8710b3671418fe57e0e19b653c9df82558feb5ffce5d44` |
| SHA-1 | `38a0f7d505fe18fec64fbf343ecaaaf310dbd799` |
| MD5 | `556c6019249bbc0cab70495178d3a9d1` |
| Public-Key-SHA-256 | `f1de30ca96948e887cf743c792498851ad019a294169d93202b4ce772656540f` |
| Public-Key-SHA-1 | `41688e3470d2c4d31648d4f48d2e629cabc0d97d` |

Das Legacy-Paar SHA-1/SHA-256 ist der seit langem veröffentlichte WhatsApp-Signing-Fingerprint. Das sind öffentliche Zertifikats-Digests, keine Geheimnisse. Lesart: Ein langlebiger Schlüssel wurde für modernes Android auf eine `WhatsApp LLC`-Identität rotiert (`inferred`; das Paket nennt nur die Kette, nicht den Grund).

### 3.4 Fingerprint-Querverweis für Prüfungen

| Verwendung | Vergleichen mit |
|---|---|
| `adb`-/`apksigner`-Fingerprint eines installierten oder extrahierten Builds auf SDK 33+ | `fb920d38…a6c2` (SHA-256) |
| Dasselbe auf SDK 24-32 oder bei reinem v1-Read (`keytool -printcert -jarfile`) | `3987d043…5d44` (SHA-256) |
| Historisch veröffentlichte Fingerprint-Listen | `38:A0:F7:D5:…:DB:D7:99` (SHA-1) |
| Test auf echten Build | Beide Lineage-Zertifikate plus verifizierter Source Stamp (§4) |

---

## 4. Google-Play-Source-Stamp

| Feld | Wert | Tier |
|---|---|---|
| Verifiziert | `SourceStamp: true` (Consumer, Business, alle Splits) | found |
| Signer-DN | `CN=Android, OU=Android, O=Google Inc., L=Mountain View, ST=California, C=US` | found |
| Schlüssel | RSA 4096 | found |
| Zertifikat-SHA-256 | `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d` | found |
| Zertifikat-SHA-1 | `b1af3a0bf998aeede1a8716a539e5a59da1d86d6` | found |
| Zertifikat-MD5 | `577b8a9fbc7e308321aec6411169d2fb` | found |
| Public-Key-SHA-256 | `4c53c1d28f2ecceadcb1351603f0b702615b3454b6e30070de759359f241b802` | found |
| Public-Key-SHA-1 | `188b067a9ee881bde55dabe0f8f7ecb320b1a091` | found |
| Tool-Hinweis | `SourceStamp: No digests are available in the source stamp for signature scheme: 31` (informativ; der Stamp verifiziert trotzdem) | found |

### 4.1 Was der Stamp belegt

| Aussage | Grundlage | Tier |
|---|---|---|
| Ein Source Stamp wird von Google Play bei der Verteilung eingefügt und mit Googles Schlüssel signiert | allgemeines Android-/Play-Verhalten | inferred |
| Diese Dateien liefen durch Play und wurden nicht von Dritten neu signiert | verifizierter Stamp + die WhatsApp-Lineage zusammen | inferred (stark), jeder Teil found |
| Die analysierten APKs sind Originale, keine Repacks | gleich | inferred; Kontrast: die WAEnhancer-gemoddeten App-Daten, die im Research archive vermerkt sind (nicht WhatsApps eigene Prefs) |

### 4.2 Stamp-Zeitstempel (Unix-Sekunden, apksigner "Source Stamp Timestamp")

| Build | Zeitstempel | UTC | Tier |
|---|---|---|---|
| Consumer-`base.apk` | `1797629435` | 2026-12-18 21:30:35 | found (Wert), inferred (Bedeutung = Zeitpunkt, zu dem Play das Artefakt gestampt hat) |
| Business-`base.apk` | `1797630364` | 2026-12-18 21:46:04 | gleich |

Die Stamps liegen etwa 2 d 15 h nach der kompilierten Build-Zeit, die der Ablauf-Clock-Check nutzt (2026-12-16 06:05:08 UTC, §9.1): reine Arithmetik, der Zusammenhang ist nicht belegt.

---

## 5. Consumer vs. Business

| Item | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier |
|---|---|---|---|
| versionName / versionCode | 2.27.2.2 / 270200200 | 2.27.2.2 / 270200200 | found |
| Signer-Lineage | `fb920d38…a6c2` / `3987d043…5d44` | identisch | found |
| Source-Stamp-Zertifikat | `3257d599…bd6d` | identisch | found |
| Source-Stamp-Zeitstempel | `1797629435` | `1797630364` (+929 s) | found |
| v1-Block | `BNDLTOOL.SF/.DSA` | gleich | found |
| Anzahl `protectionLevel="signature"`-Permissions im Manifest | 7 | 6 | found |
| Signer-Zertifikat der Code-Transparency-JWT (§7.1) | `00:47:44:…:79:76` | laut Research archive identisch (hier nicht neu extrahiert) | found (Consumer), found im Research archive (Business, älterer Build) |
| Kompiliertes Ablaufdatum | 2027-02-01 06:05:08 UTC | 2027-02-01 06:06:54 UTC | found |

Beide Apps sind mit derselben Identität signiert, daher sind die Signature-Level-Permissions der einen App der anderen gewährbar (allgemeine Android-Regel; der einzige gefundene Konsument im Paket ist die `MigrationContentProvider`-Übergabe aus [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md), Zweck `inferred`).

---

## 6. Historie pro Build

| Build | App | Schemata | Signer | Änderung Lineage / Stamp | Quelle | Tier |
|---|---|---|---|---|---|---|
| 2.26.48.10 | Consumer | v1, v2, v3, v3.1 true; v4 false | 1 | Baseline: dieselben drei Fingerprints wie unten | Research archive `Etc/apk-signing-certificate.md` | found (Research archive) |
| 2.26.49.6 | Consumer | gleich | 1 | keine ggü. 2.26.48.10 | Research archive | found (Research archive) |
| 2.26.49.5 | Business | gleich | 1 | keine; erste Business-Verifikation, identisch zu Consumer | Research archive | found (Research archive) |
| 2.27.2.2 | Consumer + Business | gleich | 1 | keine | Research archive und erneuter Lauf in diesem Report | found |

Fazit über die vier verifizierten Builds: keine Änderung an Zertifikat oder Lineage; die drei SHA-256-Digests (aktuell, Legacy, Source Stamp) sind in jedem Build und in beiden Apps byte-identisch. Builds vor 2.26.48.10 und Business-Builds vor 2.26.49.5 wurden nicht geprüft (`unknown`).

Reproduzieren:

```bash
apksigner verify --verbose --print-certs --print-certs-pem base.apk
unzip -p base.apk META-INF/BNDLTOOL.DSA | keytool -printcert    # legacy v1 certificate
```

---

## 7. Weitere Signaturen im Paket (nicht verwechseln)

### 7.1 Code-Transparency-JWTs

| Item | Wert | Tier |
|---|---|---|
| Dateien | `META-INF/code_transparency_signed.jwt` (21.658 B in 2.27.2.2), `assets/fb_code_transparency_signed.jwt` (28.286 B) | found |
| JWT | `alg RS256`, `x5c` mit 1 Zertifikat | found |
| Zertifikat-DN | `C=US, ST=California, L=Menlo Park, O=Meta Platforms Inc., OU=Meta Mobile, CN=Meta Platforms Inc.`, selbstsigniert | found |
| Gültigkeit | 2026-08-18 19:47:11 GMT bis 2028-08-17 19:47:11 GMT | found |
| SHA-256-Fingerprint | `00:47:44:57:14:90:C7:08:69:EC:18:05:1A:E7:15:D0:C5:81:B8:E1:62:DC:16:58:B4:89:01:6C:A1:25:79:76` | found |
| Beziehung zur APK-Signatur | Anderer Schlüssel. Code-Signing-Identität von Meta Platforms über eine Code-Datei-Hashliste, nicht die Play-Distributions-Identität | found (Schlüssel), inferred (Rolle aus der bundletool-Code-Transparency-Konvention) |
| Signaturgültigkeit der JWT | nicht verifiziert (kein Trust Anchor) | unknown |
| `apksigner`-Warnung | `META-INF/code_transparency_signed.jwt`, `META-INF/androidx.compose.ui_ui.version` und `META-INF/services/kotlinx.coroutines.CoroutineExceptionHandler` sind nicht von der JAR-Signatur abgedeckt (Tool-Warnung zu unsignierten META-INF-Einträgen, kein Verifikationsfehler) | found (Research archive, 2.27.2.2) |

Das Research archive hält den vollständigen Decode in `Etc/code-transparency.md` (Schemata, Dateilisten). Kein Docs-Repo-Report deckt das über eine einzeilige Erwähnung in [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) hinaus ab (`libtransparency`, eine andere Komponente).

### 7.2 Clientseitige Nutzung des Signing-Zertifikats

| Mechanismus | Detail | Report |
|---|---|---|
| Signatur-Selbstcheck | Gate (`X/1dT.A00` in 2.27.2.2) akzeptiert nur Versionscodes `270200200..270200208`, hasht die installierte Signatur mit SHA-1; Verifier (`X/MKi.A00` + `X/JQL.A00`, Rolle nach Aufrufform) vergleicht Paketnamen und ein XOR-maskiertes SHA-256 mit eingebetteten Werten. Ergebnis geht an WAM-Common-Attribut 6251 (nur Telemetrie, keine Durchsetzung gefunden) | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) §5, [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) §2.3 |
| Install Source | `getInstallSourceInfo` / `getInstallerPackageName` verglichen mit `com.android.vending`, WAM-Attribut 10255 | WA_CLIENT_INTEGRITY.md §5.4 |
| Eingebettete erwartete Zertifikatswerte | in diesem Report nicht erneut gegen die Fingerprints aus §3 verglichen | unknown |
| Dev-Signature-AB-Props | `ENABLE_INTEGRITY_ALL_DEV_SIGNATURES_IN_DIP` 13455 (0x348f), `..._IN_REGISTRATION` 13456 (0x3490), `ANDROID_DCC_CERT_CHECK_ON_DEBUG_ENABLED` 23916 (0x5d6c): in 2.27.2.2 keine Aufrufstelle gefunden (Namen aus dem 2.26.35.8-Katalog, für diesen Build `inferred`; das Fehlen eines Literal-Code-Readers ist kein Beweis für Abwesenheit) | WA_DEV_BETA_FEATURES.md |

### 7.3 Signature-Level-Manifest-Permissions (2.27.2.2)

| Item | Detail | Tier |
|---|---|---|
| Consumer-Permissions mit `protectionLevel="signature"` | 7, darunter `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | found |
| `sharedUserId` | im Consumer-Manifest nicht deklariert | found |
| Bedeutung | Eine mit derselben Lineage signierte App kann diese Permissions halten; ein neu signierter Repack nicht (Android-Plattformregel) | inferred |

---

## 8. Release-Kanal-Konstanten

Die ausgelieferten 2.27.2.2-APKs sind als **Beta-Flavour** kompiliert, ohne Laufzeit-Schalter (`found`). WhatsApps eigenes `BuildConfig` wird von R8 gefaltet; die Marker unten sind Literale und Konstanten, verteilt über mehrere Klassen.

| Marker | Wert | Wo | Tier |
|---|---|---|---|
| About-Screen | Literal `"2.27.2.2"` in `Version %s (Beta)` (Business hat denselben Text) | `com.whatsapp.settings.ui.help.About` | found |
| Telemetrie-Attribut `app_build` | `"beta"` | `X/0XD` (Business `X/0X3`) und etwa 20 weitere Emitter | found |
| Telemetrie-Attribut `app_distribution` | `"store"` | gleiche Emitter | found |
| Telemetrie-Attribut `app_is_beta_release` | `true` (String kommt 21x im Consumer, 23x im Business vor) | gleich | found |
| Experimentation-User-Info-Map | `app_build=beta`, `release_channel=beta`, `app_version=2.27.2.2` | siehe [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.1 | found |
| Bug-Bash-`min_versions`-Match | Plattform `android`, Build-Typ `beta`, Versionsliteral `2.27.2.2` | `DeepLinkActivity.A0W` | found |
| Reject-Pfad | sendet `release_channel "BETA"` | Deep-Link-Reject | found |
| Build-Typ-Nachbarn | Dialog-Strings nennen `beta`, `alpha`, `debug` als getrennte interne Build-Typen; dieses APK ist das `beta`-APK | `DeepLinkActivity`-Strings | found |
| Companion-Capability-Liste | unbedingt `is_primary_beta_build`, `external_web_beta_opt_in` | `X/Pef.A0f` | found |
| DB-Schema-Marker | Zeilen `wa_db_schema_version` / `schema_version` enthalten `ConsumerBeta-<md5>` (drei Werte in `X/0kr`, `X/29E`, `X/1uS`); Bedeutung (Upgrade-/Downgrade-Schutz pro Kanal) | | found (Strings), inferred (Bedeutung) |
| Beta-only-Extras | `DLL.loadAll betaBuild:%s flags:0x%08x` (`DexLibLoader`), `DownloadableUtils/reportCriticalEventIfBeta` (`X/O3i`), `SoftError ... mOnlyIfEmployeeOrBetaBuild` (`X/1sZ`, nur in `toString` gesehen) | | found (Strings), unknown (Wirkung) |
| Support-Mail | Betreff `Question about WhatsApp (Beta) for Android` (Business `...WhatsApp Business (Beta)...`) an `android@support.whatsapp.com` | `X/IF0` | found |
| Server-Universes | MobileConfig-Universe-Namen `*_android_beta_universe` in der Tabelle `X/ZBp` mit ~390 Einträgen (serverseitige A/B-Gruppen für die Beta-Population, `inferred` aus den Namen) | | found (Namen), inferred (Bedeutung) |

### 8.1 Build-Typ-Konstanten, die alle `false` sind

| Item | Wert | Tier |
|---|---|---|
| `android:debuggable` (beide Manifeste) | `false` | found |
| `EndToEnd`-Flags `isDebugBuild`, `isPerfTestBuild`, `isE2EBuild`, `isInternalBuild`, `isSapienzBuild`, `isLionheadBuild` | alle zu `false` gefaltet (`com/facebook/endtoend/EndToEnd.smali`) | found |
| Telemetrie `is_debug_build` | Konstante `false` | found |
| `BuildConfig` von Drittanbieter-Bibliotheken | `crossdevicesdk` `DEBUG=false`, `BUILD_TYPE="release"` | found |

### 8.2 Änderung ggü. der Baseline 2.25.20.83

| Item | 2.25.20.83 | 2.27.2.2 | Tier |
|---|---|---|---|
| `app_build` | `release` | `beta` | found (laut [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4) |
| Ablauf-Basis | Basis + (90 + k) Tage, Jitter aus einem von der Telefonnummer abgeleiteten Wert | einzelne Konstante 47 Tage nach der kompilierten Build-Zeit | found |

---

## 9. Build-Ablauf-Mechanik (Roadblocks)

### 9.1 Kompilierte Konstanten (2.27.2.2)

| Wert | Consumer (`X/0A7`) | Business (`X/09v`) | Tier |
|---|---|---|---|
| Ablauf (`const-wide`) | `0x1a36f7f4220` ms = 2027-02-01 06:05:08 UTC | `0x1a36f80e030` ms = 2027-02-01 06:06:54 UTC | found (in Smali erneut verifiziert) |
| Kompilierte Build-Zeit (Clock-Check) | `0x1a27d745e20` ms = 2026-12-16 06:05:08 UTC | `0x1a27d75fc30` ms = 2026-12-16 06:06:54 UTC | found |
| Lebensdauer | 47 Tage (2026-12-16 bis 2027-02-01) | 47 Tage | found (Arithmetik) |
| Verbleibend am 2026-12-31 | 32 Tage | 32 Tage | found (Arithmetik) |
| Fenster "weit nach Ablauf" | `0x757b12c00` ms = 365 Tage | gleich | found |

Die Ablauf-Methode des Consumers liest außerdem einen von der Telefonnummer abgeleiteten Wert und loggt `Roadblocks/regularExpirationDate: phone number format not valid`, wenn dieser nicht geparst werden kann, aber das zurückgegebene Datum ist in beiden Zweigen die kompilierte Konstante (`found`, Smali gelesen; der abgeleitete Wert fließt nicht in das zurückgegebene Datum ein). Der per-Account-Jitter aus 2.25.20.83 steckt daher nicht in der Datumslogik von 2.27.2.2 (`found`).

### 9.2 Auflösung des effektiven Ablaufs (`X/0A7.A00()`)

| Priorität | Quelle | Tier |
|---|---|---|
| 1 | Pref `software_forced_expiration` (long ms), wenn > 0 | found |
| 2 | Pref `client_expiration_time` (long ms), wenn > 0 | found |
| 3 | kompilierte Konstante (§9.1) | found |

| Methode | Verhalten | Tier |
|---|---|---|
| `A01()` | `now.after(A00())`, in einem Feld gecacht | found |
| `A02()` Clock falsch | true, wenn ein gespeichertes `clockWrongDate` existiert, oder `now` vor der kompilierten Build-Zeit liegt (Log `roadblocks/isclockwrong build time in future`), oder `now` mehr als 365 Tage nach dem Ablauf liegt (Log `roadblocks/isclockwrong expiration date in the past`) | found |

### 9.3 Servergesteuerter Ablauf

| Pfad | Wirkung | Tier |
|---|---|---|
| Login-Fehler mit `expiration_time` (`X/0dw`, loggt `MessageHandler/onSoftwareHasExpired/send` und `.../recv/software-expired`) | schreibt Pref `software_forced_expiration` (Fallback now), dann übernimmt `X/1Q3.A02` mit dem Roadblock-Screen | found |
| Fehlergrund-Code `405` mit Attribut `t` (Sekunden) | laut [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4; im Research archive-Durchlauf, der diesen Report schrieb, nicht neu isoliert (dieser Durchlauf: Code `unknown`) | found (Docs-Report), unknown (Research archive-Blickwinkel) |
| `ib`-Kind `client_expiration` mit `t` | schreibt `client_expiration_time` über `X/0cX.A02(long)` (loggt `wa-shared-prefs/set-client-expiration-time/`, `.../clear-client-expiration-time`) | found (Docs-Report) |
| App-Update (`X/5BC`, `Roadblocks/onAppUpdated`) | löscht beide Prefs | found |
| Reason-String | `WA_VERSION_EXPIRED`: "This version of WhatsApp is no longer supported. Please download the latest version" (`X/Q0z`) | found |
| Telemetrie | WAM-`client_expiry_*`-Felder; Event wird im Expired-Dialog gebaut | found |

### 9.4 UI und Taktung

| Element | Detail | Tier |
|---|---|---|
| Warn-Taktung | `X/0cX.A01()` liefert die verbleibenden Tage; 24 h unterdrückt über Pref `software_expiration_last_warned` (loggt `software/expiration/suppress/24h`, `software/expiration/days`) | found |
| Expired-Dialog | `X/IWu`, Layout `0x7f0e1686` (IDs `software_too_old*`): Titel "Update WhatsApp", "This version of %1$s became out of date on <date>…", "Download" öffnet Google Play | found |
| Variante falsche Uhr | "Your device's date is <date>. If this is incorrect, please correct your device's date settings then restart" (Link `date-settings`) | found |
| Beta-Opt-out-Button | `beta_optout_text` / `beta_optout_button` ("Leave Testing Program"), in XML `visibility=gone`, aber in `X/IWu` bedingungslos auf VISIBLE gesetzt; Klick (`X/JYH` case `0x20`) öffnet `X/07p.A05` = `https://play.google.com/apps/testing/<package>` (Business `X/07c`) | found |

Die Dialog-Reihenfolge auf dem Home-Screen (Uhr falsch, dann abgelaufen, dann Warnung für die letzten 3 Tage) ist in [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6.4 dokumentiert und wird hier nicht wiederholt.

---

## 10. Beta-Auslieferung und Opt-in-Pfade

| Pfad | Mechanismus | Evidenz | Tier |
|---|---|---|---|
| Meta Oxygen "Early access to features" | Settings-Zeile, gegated durch AB `0x5617` (22039, Name `ANDROID_EARLY_ACCESS_SETTINGS_ENABLED` aus dem 2.26.35.8-Katalog) und not-companion. Pando/GraphQL `OxygenChannelOptInMutation` / `OxygenChannelOptOutMutation` auf Surface `whatsapp-android-www`, Variablen `device_id`, `group_identifier`, `package_name`; der Consumer-Log-String trägt `packageName=com.whatsapp`, `groupIdentifier=wa_public_beta`. Die Berechtigung setzt eine Meta-AppManager-Device-ID voraus (Content Provider `content://com.facebook.appmanager.attribution`, Pref `preloads_app_manager_id`); ohne sie zeigt der Screen "unavailable" | `SettingsEarlyAccessActivity`, `X/Hwv`, `X/K3f`, `X/K3L` | found |
| Wer sich anmelden kann | Nur Geräte mit Metas AppManager-/Oxygen-Preload (`inferred`: ein normales Play-Telefon hat keine ID) | | inferred |
| Business-Oxygen-Werte | `group_identifier` / `package_name` im Business-Smali nicht im Klartext gefunden | | unknown |
| Google-Play-Testing | Link `https://play.google.com/apps/testing/<package>`, geöffnet aus dem Expired-Dialog; keine In-App-"Join"-UI | `X/07p.A05` | found (Link), inferred (ein Play-Beta-Track existiert; derselbe Link existiert auch im gemeinsamen Code von 2.25.20.83) |
| Play-Installer-Check | `getInstallerPackageName(self) == "com.android.vending"` wählt das Verhalten des On-Demand-Modul-Installers (`X/1eV`, `X/0sH`) | | found; Sideload-Verhalten inferred |
| Web-Beta-Sync | App-State-Aktion `external_web_beta` (`ExternalWebBetaAction{isOptIn=1}`) von einem verknüpften Web-Client; das Telefon spiegelt sie nur | | found |

Details zu jedem Programm (Oxygen-Mutation-IDs, Dogfooder-Zeile, Bug Bash) stehen in [WA_DEV_BETA_FEATURES.md](WA_DEV_BETA_FEATURES.md) §6 und in der Research archive-Notiz `Etc/dev-beta-features-2.27.2.2/research/beta-programs-optin.md`.

Kette, die Signatur und Kanal verbindet (als Ganzes `inferred`, jeder Knoten `found`):

```
 [Meta build pipeline] beta flavour, compiled expiry = build + 47 d
        │
        ▼
 [Google Play / Oxygen] distribution; Play adds source stamp (§4)
        │
        ▼
 [Device] v3 lineage checked by the OS (SDK 33+: WhatsApp LLC cert)
        │
        ▼
 [App start] Roadblocks: forced pref > client pref > compiled date (§9)
        │      client self-check: cert hash -> WAM 6251 (telemetry)
        ▼
 [Expired] dialog -> Google Play / "Leave Testing Program" link
```

---

## 11. Stolperfallen und wichtige Unterscheidungen

| Verwechslung | Realität |
|---|---|
| "Das APK hat 2 Signer" | Für `apksigner` ein Signer; die zwei Zertifikate sind eine Rotation-Lineage |
| "Das Brian-Acton-Zertifikat ist das aktuelle Zertifikat" | Nur für SDK 24-32 und den v1-Block; SDK 33+ nutzt `WhatsApp LLC` |
| "Source Stamp = WhatsApps Signatur" | Es ist Googles Stamp über das Play-verteilte Artefakt |
| "Code-Transparency-Zertifikat = APK-Signing-Zertifikat" | Anderer Schlüssel (`00:47:44…`, Meta Platforms Inc.), anderer Zweck |
| "6251 = 1 erzwingt irgendetwas" | Nur Telemetrie-Attribut; keine Durchsetzung gefunden |
| "Der Ablauf ist pro Account (Telefonnummer-Jitter)" | Nicht in 2.27.2.2; ein kompiliertes Datum, plus Server-Override-Prefs |
| "`build-channel-gates` sagt, es gibt kein im Build verankertes Datum" | Dieser frühere Research archive-Durchlauf fand nur die Prefs; die kompilierte Konstante in `X/0A7` fand der spätere Beta-Programs-Durchlauf und sie wurde hier erneut verifiziert |
| `X/*`-IDs in diesem Report | An 2.27.2.2 gebunden; sie rotieren pro Build |

---

## 12. Hinweise / Grenzen

Nur statische Analyse. Nichts wurde auf einem Gerät oder Server getestet; kein Traffic wurde abgefangen. Signaturfakten stammen aus `apksigner`-, `keytool`- und `openssl`-Ausgaben der ausgelieferten Dateien; Code-Fakten aus Smali der apktool-Bäume von 2.27.2.2.

| Item | Stand |
|---|---|
| Chain-to-Root-Validierung des Source-Stamp-Zertifikats | nicht durchgeführt (kein gepinnter Trust Anchor); `SourceStamp: true` von `apksigner` für bare Münze genommen (darüber hinaus `unknown`) |
| v4-Schema | nicht ausgewertet (kein `.idsig`) (`unknown`) |
| Rotationsdatum und Rotationsgrund der Lineage | nicht im Paket (`unknown`) |
| Builds vor 2.26.48.10, Business vor 2.26.49.5 | nicht geprüft (`unknown`) |
| Eingebettete erwartete Zertifikatswerte des Client-Selbstchecks vs. Fingerprints aus §3 | nicht erneut verglichen (`unknown`) |
| Business-Code-Transparency-Zertifikat | laut Research archive identisch (älterer Build); für 2.27.2.2 nicht neu extrahiert (`unknown` für diesen Build) |
| Signaturgültigkeit der Code-Transparency-JWTs | nicht verifiziert (`unknown`) |
| Welcher Fehlercode `expiration_time` / `client_expiration` trägt | im Docs-Beta-Report festgehalten (405 + `t`); der Research archive-Beta-Programs-Durchlauf ließ ihn `unknown`; hier nicht neu getraced |
| Wirkung der übrigen `X/0A7`-Aufrufer (Registrierung, `PopupNotification`, `ProfilePhotoReminder`, `InstrumentationAuthActivity`, `WaAccountsCenterServiceBinder`, `FamilyAppsCredentialsProvider`) im abgelaufenen Zustand | nicht getraced (`unknown`) |
| Kompilierte AB-Defaults für 0x5617 und die Dev-Signature-Props in 2.27.2.2 | nur die Katalog-Defaults (false) aus 2.26.35.8 sind bekannt; der Live-Wert wird serverseitig pro Account vergeben (`unknown`) |
| Ob ein Play-Beta-Track existiert | nur ein Opt-out-Link gefunden (`inferred`) |
| Business-Oxygen `group_identifier` / `package_name` | `unknown` |
| Bedeutung des Source-Stamp-Zeitstempels | `inferred` (Zeitpunkt, zu dem Play das Artefakt gestampt hat) |
| In diesem Report nicht erneut verifiziert | Oxygen-/App-Manager-Interna, Bug Bash, Zahlen der Telemetrie-Attribute, `X/ZBp`-Universe-Namen, Vergleich mit der Baseline 2.25.20.83 (übernommen aus Research archive und Docs-Beta-Report) |
| In diesem Report erneut verifiziert | `apksigner` auf Consumer- und Business-`base.apk` und allen lokalen Splits; v1-Zertifikat via `keytool`; Code-Transparency-Zertifikat via `openssl`; Ablauf-Konstanten und Prioritätsreihenfolge in `X/0A7` / `X/09v`-Smali; Manifest-Permission-Zahlen; SDK-Level aus `apktool.yml` |
| Lokales Business-Bundle | enthält nur `base`, `split_config.arm64_v8a`, `split_config.xxhdpi` (kein `split_i18n_de`) |
