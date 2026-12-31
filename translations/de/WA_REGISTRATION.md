<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp Registrierung — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Telefonnummer-Registrierung und -Verifizierung des Android-Primärclients (Consumer `com.whatsapp` und Business `com.whatsapp.w4b`, beide 2.27.2.2): End-to-End-Flow und Client-Zustandsautomat, Hosts/Transport/Header/Body-Kodierung, 16-Pfad-Katalog der `/v2/*`-Endpunkte, Request-Parameter und Responses pro Endpunkt, OTP- und Verifizierungsmethoden mit Gating, Registrierungs-Kryptografie, Geräteidentität und Attestierungs-Eingaben, Fehler- und Rate-Limit-Behandlung, Post-Registrierung, Business-Unterschiede, nativer (JNI/WAMSYS-)Layer, Oberfläche vor der Registrierung und `w:mex`-doc_ids im Registrierungsbereich, Änderungen gegenüber 2.26.x, Unbekanntes

---

## 1. Überblick

Die Registrierung eines Primärtelefons ist ein HTTPS-Request/Response-Protokoll zu `v.whatsapp.net`, kein XMPP/chatd-Austausch und kein Noise. Der Client postet pro Schritt einen Parametersatz; der Server antwortet mit JSON mit `status` und `reason`. Erst nachdem `/v2/register` `status=ok` liefert, öffnet der Client die chatd-Noise-Verbindung zu `g.whatsapp.net` (Abschnitt 11). Alles Folgende ist statische Analyse der ausgelieferten APK (smali, Ressourcen, Manifest, Native-Library-Dumps) und research archive-Evidenz; nichts wurde auf der Leitung beobachtet.

### 1.1 Entitäten
| Teil | Was | Wo |
|------|-----|----|
| `/v2/*` REST-API | 16 Pfade in der Endpunkt-Tabelle plus 2 GET-Oberflächen | Abschnitte 3-6 |
| Verifizierungsmethoden | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, per Push zugestellter Code, 2FA-PIN | Abschnitt 7 |
| Client-Zustandsautomat | ein persistierter Int `registration_state` (0..57), geroutet durch `com.whatsapp.Main` | Abschnitt 2 |
| Registrierungs-Krypto | `ENC=`-Body-Versiegelung, Keystore-Attestierung (`H`, `Authorization`), `token`, Signal-Key-Bundle, At-Rest-Wrapping | Abschnitt 8 |
| Attestierungswerte (`gpia`, Key Attestation) | zusätzliche Request-Parameter | Abschnitt 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Ban-/Appeal-Payloads | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Screens vor der Registrierung, Deep Links | kontolose Oberfläche | Abschnitt 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| chatd-Noise-Handshake-Varianten (XX / IK / ML-KEM-Hybrid) | Transport nach der Registrierung | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Zweitfaktor / 2FA-PIN / Passwort; Companion-Pairing | Grund `security_code`; Companions nutzen kein `/v2/*`-OTP | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) Abschnitte 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Evidenz-Tiers

`found` = direkt im 2.27.2.2-smali, Manifest, in Ressourcen oder nativen Strings/Dumps gelesen, oder in research archive-Evidenz mit der angegebenen Version. `tested` = auf einem Live-Server verifiziert: **keines in diesem Report**. `inferred` = aus Namen, Code-Form oder Logs abgeleitet. `unknown` = nicht bestimmt; fehlende Evidenz ist `unknown`, nie "false". `found / inferred` = der Fakt ist gefunden, seine Interpretation abgeleitet.

### 1.3 Grenzen (verbindlich)

- Nur statische Analyse. Es wurde kein Server kontaktiert, kein Request gesendet, die App nicht ausgeführt. Serververhalten (Pflichtparameter, Rate-Limit-Werte, Wartezeit-Leitern, Status-Semantik über die vom Client geparsten Strings hinaus, Wirkung ausgelassener oder fehlerhafter Parameter) ist `unknown`.
- Obfuskierte Klassen-IDs rotieren pro Build. Jede ID hier gilt für 2.27.2.2, sofern nicht getaggt, und ist mit einem String, Feldnamen, Log-Tag oder Ressourcen-Handle gepaart; über Builds hinweg per Handle abgleichen, nie per ID. Unobfuskierte Namen (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) sind stabil.
- AB-Prop-/Config-IDs sind numerische IDs aus dem Code (dezimal / hex); ihre Namen sind `inferred` oder `unknown`, Defaults und ausgelieferte Werte sind serverseitig und `unknown`.
- Es werden keine echte Nummer, kein Token, kein Schlüsselbyte, Salt, Digest, keine IP-Adresse und keine Gerätekennung festgehalten. Eingebettete Secrets werden nur über Klasse und Feld (oder Library und Adresse) benannt.
- Rein beschreibend: kein Teil dieses Reports ist eine Anleitung, Verifizierung, Rate-Limits, Bans oder Attestierung zu umgehen.

### 1.4 Kernbefunde
| # | Befund | Tier |
|---|--------|------|
| 1 | Die Registrierung ist ein HTTPS-POST an `https://v.whatsapp.net/v2/<name>`, form-urlencoded, JSON-Responses. Der Query-String ist immer versiegelt (`ENC=`, ephemeres X25519 + AES-256-GCM an einen statischen Serverschlüssel) und wird, bis auf zwei Endpunkte, mit einem Android-Keystore-Schlüssel signiert (`&H=`) plus einem `Authorization`-Header mit der Keystore-Zertifikatskette | found |
| 2 | 16 `/v2/*`-Pfade in der Endpunkt-Tabelle (`X/Now`, XOR `0x12`); `/v2/acverify*` existieren in diesem Build nicht; die Account-Defence-Bestätigung nutzt `/v2/device_logout_send` / `/v2/device_logout_fetch` | found |
| 3 | Die HTTP-Engine ist Meta Tigon; ein nativer Legacy-WAMSYS-Pfad (`JniBridge`, `libwhatsapp.so`-WCR-Engine, gleiche `ENC`-Konstruktion) wird über AB-Prop `0x60ba` ODER Config `0x60bb` gewählt; der Produktions-Default ist `unknown` | found / unknown |
| 4 | Der Client-Zustand ist ein persistierter Int `registration_state` (0..57), geroutet über `com/whatsapp/Main.A4k`; Namen inferiert, Ints und Ziele gefunden | found / inferred |
| 5 | 15+ Verifizierungs-Tokens plus FCM-Push-Code und 2FA-PIN; die Methodenwahl ist servergesteuert | found |
| 6 | Der Parameter `token` ist ein HMAC über build-spezifische Daten: ein Client-Authentizitätswert pro Build | found |
| 7 | Business nutzt dasselbe Wire-Protokoll und dieselbe Endpunkt-Tabelle (nur Klassen-ID-Rotation); Unterschiede sind das UA-Token `SMBA`, der Paketname im `token`, der `vname`-Zertifikatsflow, die direkte Migration vom Consumer und die SMB-Profilerstellung | found |

Obfuskierte Halter für 2.27.2.2: Endpunkt-Tabelle `X/Now` (`smali_classes12`), Request-Builder `X/Nw7`, Body-Builder `X/NrS`, Key-Bundle-Helfer `X/NrP`, Fassade `X/O52`, Bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (unobfuskiert). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nennt die 2.26.41.6-Halter (`K49`, `AbstractC45307Jps`).

Evidenzbasis: research archive-Recherche zur Registrierung bei 2.26.36.1, erneut verifiziert bei 2.26.49.6 und bei 2.27.2.2 (2026-12-31, 13 Angle-Dateien, jede mit abschließendem Verifikationsdurchlauf; der korrigierte Wert wird hier verwendet), plus 2.27.2.2-Prüfungen von Endpunkt-Tabelle, Key-Bundle, Reason-Strings, Response-Key-Lesungen pro Parser, Push-Strings, Native-Dumps und Business-Präsenz.

---

## 2. End-to-End-Flow und Zustandsautomat

### 2.1 Ablauf

Serverseitige Aktionen sind aus Parameter- und Response-Namen `inferred`; die Client-Aufrufe und Parser sind `found`.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 Registrierungs-Zustandsautomat

Speicher: `SharedPreferences`-Int `registration_state` (Default `0`); Getter `X/0Fa.A02()`, Setter `A03` (asynchrones `apply()`), Side-Effect-Writer `X/NZS.A00(int,boolean)`, Fassade `RegistrationManager.A0J(int)` (etwa 60 Aufrufstellen). Der Cold-Start-Router `com/whatsapp/Main.A4k()` enthält einen `packed-switch` mit 58 Einträgen (0..57), byte-identisch in Consumer und Business. Zustands-Ints und Routing-Ziele `found`; Namen `inferred`.

| Zustand | Name (inferred) | `Main` routet zu | `Main`-Setter / Trigger | Tier |
|---------|-----------------|------------------|-------------------------|------|
| 0 | EULA / Start | `EULA` | `EULA.A0Y`, Reset-Pfade | found / inferred |
| 1 | Telefonnummer-Eingabe | Reset auf 0, dann `EULA`; `RegisterPhone`, wenn `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`, Zurück-Pfade | found / inferred |
| 2 | REGISTER_NAME (Profil ausstehend) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (abgeschlossen) | Home (Fall-through) | `Main`-Fall-through, Zurück-Pfade der Nummernänderung | found / inferred |
| 4 | SMS-Code-Eingabe | `NXl` ▶ `VerifyPhoneNumber` (Modus 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | VOICE-Code-Eingabe | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT ausstehend | `DeleteAccountConfirmation` | Setter unknown | found (Ziel) / unknown (Setter) |
| 7 | 2FA nach dem Code erforderlich | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | FLASH-Anruf läuft | Reset auf 4, dann `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (Appeal) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | MIGRATION EXPORT erledigt | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | AUTOCONF-Verifizierung | Nummernänderung: 4 + `VerifyPhoneNumber`; sonst 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | ACCOUNT-DEFENCE-Zweitcode (Modus 1) | `VerifyPhoneNumber` Modus 1 | `RegisterPhone.A5I` (exist-Status 19) | found / inferred |
| 14 | GERÄTEBESTÄTIGUNG | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (exist-Status 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | GERÄTEWECHSEL (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | EMAIL-OTP-Code-Eingabe | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | 2FA bei exist erforderlich / PIN verifiziert | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | PASSKEY-Login | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | WFAC- / Underage-Ban | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (Varianten) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` setzt 0x2a, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | wie 12 | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / Chat-Transfer-Zweitverifizierung (Modi 4 / 5) | `RegistrationManager.A0Q()`, dann `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | Consent-/Alters-/Primary-Linking-Familie | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (Ziel) / inferred (Namen); Setter von 27, 28, 30, 35, 48 unknown |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | AUTHENTICITY-Remediation | `AuthenticityActivity` oder Reset auf 0 | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | EMAIL-Challenge Registrierung / Verifizierung | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | PAA- / PMA-Onboarding | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK-AUTO-VERIFY | wie 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / Login-Back-Verifizierung | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | kein Setter gefunden | found (Ziel) |
| 56 | USERNAME-Verwaltung ausstehend | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD-Erstfaktor | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | ungenutzt / transient | Log `main/invalid/registration state=N; default to EULA` | | found |

Hilfsfakten (`found`): Prädikate auf `X/0Fa` (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` in {0,1}); `0Fa.A00(method)` bildet `voice`→5, `flash`→8, `email_otp`→17, alles andere→4 ab. `NXl.A00` (Business `X/FvV`) macht aus dem Zustand `code_verification_mode`: 13→1, 24→4, 38→5, sonst 0 (Modus 6 = Dynamic-2FA-Fallback-OTP aus `ML3.A08`); die Modi 4 und 5 überspringen den Schreibzugriff auf den Registrierungszustand. Für Companion-Geräte existiert ein separater `companion_registration_state`.

Die Leiter "Account-Objekt existiert" in `Main.A4k`: Zustände 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ Username-Flow, 2 ▶ `RegisterName`, 24/38 ▶ Backup-OTP, 45 ▶ PAA-Onboarding, 41 ▶ Consent-Age-Ban, 21 ▶ WFAC-Ban, sonst `A0J(3)` und Home (`found`).

### 2.3 Screen-Übergänge

Haupt-Übergänge (`found`): `Main.A4k` ▶ `EULA` (Zustand 0) ▶ `RegisterPhone` (Tablet: `RegTabletIntroActivity`) ▶ `/v2/exist` über `CheckIfReinstalledTask`; exist-Handler `Mxp.A4r` und `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP akzeptiert (`Nwq.A00/A01`) ▶ nächste Stufe aus `0tB.A00` (56 oder 2); "2FA erforderlich" ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN akzeptiert: S19 ▶ `RegisterName` oder Passkey-Upsell); "auf andere Weise verifizieren" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 oder das nächste Token von `fallback_methods`; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; ein Cold-Re-Open während Flash / Autoconf setzt auf SMS zurück (Zustand 4); `RegisterName` fertig ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, Berechtigungs-Primer, Home.

Einstiegspunkte jenseits einer frischen Installation (`found`): Neuregistrierung (`RegLinkChoiceActivity`), Nummernänderung (`ChangeNumberOverview` ▶ `ChangeNumber`), Konto hinzufügen (Extras `add_account_source`, `abandon_add_account_*`), Logged-out-Login-Back (Zustände 50/51/55), Wiederherstellung aus Backup, Chat-Transfer (`ChatTransferActivity`), direkte Migration von Consumer zu Business, Deep-Link-OTP (`DeepLinkAutoVerifyUseCase`), NTA- / Accounts-Center-Vorbelegung (`NtaPhoneNumberPicker`), abhängiges Konto (`RegisterAsDependentActivity`).

### 2.4 Clientseitiger Methoden-Navigator

Entscheidungsreihenfolge von `RegisterPhone.A0h` (`found`): (1) `pref_server_start_message` nicht leer ▶ Autoconf (S12); (2) `NlX.A01` liefert E-Mail ▶ `A0q(3)`; (3) Passwort ▶ `A0q(13)`; (4) Account-Defence-Flag ▶ `A5I()` (S13 oder S14); (5) `silent_auth` ==1 priorisiert (Mobilfunkdaten, AB `0x636d`) ▶ `A5K()` (S23); (6) Account-Transfer berechtigt ▶ `A5F()` (S31); (7) Gerätewechsel ▶ `A0q(2)`; (8) `silent_auth`-Flag != 0 nicht priorisiert (Flag 2 geht direkt zu Silent Auth); (9) `send_sms` ▶ `A0a()`; (10) erste berechtigte Methode der Server-Reihenfolgeliste (`pref_reg_methods_order`).

Client-Methoden-Ints (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, Default), voice 7, silent_auth 9, send_sms 11, password 13. Dispatch von `RegisterPhone.A0q`: 2 ▶ Zustand 15 + `VerifyPhoneNumber`; 3 ▶ E-Mail-OTP; 4 ▶ Flash (große Bildschirme `X/16s.A00()` überspringen Flash und nutzen SMS); 5/7 ▶ Default-Zweig `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ Zustand 57. Der Fallback-Navigator `NlX.A00(waOld, silentAuth, flashType)` (Log-Tag `SIMBIND_DBG`) kann ebenfalls 9 liefern.

---

## 3. Hosts, Transport, Header und Kodierung

### 3.1 Hosts und Adressierung
| Punkt | Wert / Verhalten | Handle | Tier |
|-------|------------------|--------|------|
| Registrierungs-API-Basis | `https://v.whatsapp.net` (XOR-`0x12`-Konstante) + Pfad aus `X/Now`; Business-Basisfeld `X/0pz.A0b` | `X/0qC.A0Z` | found |
| Server-Status-GET | `https://www.whatsapp.com/status.php?v=2`, liest `available` | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Carrier-Coverage-Probe | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (Silent-Auth-Berechtigung; ID nicht festgehalten) | `X/0qC.A0T` | found |
| Silent-Auth-Redirect-Muster | `Location` gegen `https://v.whatsapp.net/v2/register.*` abgeglichen | `X/0qC.A0D` | found |
| Chatd-Hosts (von der Registrierungs-HTTP nicht genutzt) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Hartcodierte Fallback-IP-Tabelle | 18 Hostnamen (`e1`..`e16`, `g`, `v`, jeweils auch mit abschließendem Punkt), 116 IPv4- + 52 IPv6-Arrays (nicht festgehalten); von `DnsCache`/`WuZ` genutzt, nicht als vom Tigon-Registrierungs-POST genutzt belegt | `X/WCo` | found / unknown (Nutzung auf diesem Pfad) |
| Domain-Fronting-Anbieter | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): Anbieter `amazon` und `google`; die URL-Vorlage trägt `{PATH}` und `{QS}`; Header `Host: <provider host>`, `X-Forwarded-Host: <original host>`; Datei identisch in Business | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| HOST- / PROXY-Strategien | Enum-Member existieren; ihre Listen sind auf diesem Pfad immer leer | `X/NV2`, `X/N4V` | found |

Relay- und Retry-Hintergrund: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) Abschnitt 7. Nativer Fallback-Host: der WAMSYS-Retry-Handler schreibt `v.whatsapp.net` nach einem retry-fähigen Fehler auf `vx.whatsapp.net` um (`found`, Abschnitt 13.4).

### 3.2 HTTP-Engine, Timeouts, Retries
| Aspekt | Wert | Handle | Tier |
|--------|------|--------|------|
| Client-Kette | Repository ▶ `X/O52`-Fassade ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Selektor Kotlin vs. nativ | `X/O52.A0h`: Kotlin-Bridge bei AB-Prop `0x60ba` (`Nta.A02`) ODER Config-Bool `0x60bb`; sonst WAMSYS (`X/O0D`, `JniBridge`); Log-Tags `<op>/kotlin` vs. `<op>/wamsys` | `O52.A0h` | found; Default unknown |
| Tigon-Timeouts | Verbindung 15000 ms (`0x3a98`), Idle 30000 ms (`0x7530`); Request-Timeout nur, wenn Config-ID `0x9625` > 0 (Wert unknown) | `X/15s.A01` | found / unknown |
| Versuchslimit | 4 bei `NfT.isRetryable`, sonst 1, außer AB `0xa6ad` | `RetryingHttpClient.A00` | found |
| Strategiereihenfolge | ORIGINAL (direkt) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; mit 2 Anbietern macht ein retry-fähiger Aufruf höchstens 3 echte Versuche | `X/NV2` | found / inferred |
| Backoff vor Versuch n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms; Obergrenzen n=2 12 s, n=3 32 s, n=4 60 s | `RetryingHttpClient.A00` | found / inferred |
| Nicht retry-fähig | `failureReason` 2 (HTTP 403 `blocked`) und 12 (HTTP 400 `bad_param`) kehren sofort zurück | | found |
| Flags pro Endpunkt (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); die anderen 12 Zeilen und der Default (true, true); 15 Zeilen, `/v2/invite_preview` hat keine | `NJz` | found |
| HTTP-Code ▶ Fehlercode (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx nach derselben Tabelle | `Nok.A00(I)` | found |
| Response-Parsing | HTTP 2xx ▶ JSON über `0RV.A03(InputStream, 0xa00000)` (10-MiB-Limit); keine `Content-Type`-Prüfung; ein Parse-Fehler loggt `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | found |

### 3.3 TLS und Pinning
| Punkt | Befund | Tier |
|-------|--------|------|
| Network Security Config | Manifest `android:networkSecurityConfig`; die Basis-Config erlaubt Cleartext; Trust Anchors `system` und `user` (User-CAs mit `overridePins="true"`) | found |
| Gepinnte Domains | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, Cleartext false) mit 22 SHA-256-SPKI-Pins (ohne Ablauf); eine ungepinnte zweite Domain-Config für `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai`; Business identisch | found |
| Erzwingt Tigon diese Pins für den Registrierungs-POST? | nativer Stack, kein Pin-Code im Java-Wrapper | unknown |
| Anwendungsschicht-Versiegelung | unabhängig von TLS (Abschnitt 8.1) | found |

### 3.4 Request-Umschlag und Kodierung
| Schritt | Verhalten | Handle | Tier |
|---------|-----------|--------|------|
| 1 Param-Map | einfügungsgeordnete `LinkedHashMap<String,String>` (`Nw7.A00`) + Menge roher (bereits Percent-kodierter) Keys (`Nw7.A01`) | `X/Nw7` | found |
| 2 Join | `k=v&k=v`; Key `URLEncoder.encode(.., "UTF-8")`; Value URL-kodiert, außer sein Key steht in der Raw-Menge | `X/OkJ` case 47 | found |
| 3 Seal | `isEncrypted` ist von `RetryingHttpClient.A01` hartcodiert true | `X/NrS.A00` | found |
| 4 Wrap | Body `ENC=<base64url>` (`Now.A05`); mit Attestierung `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Fallback bei Seal-Fehler | bei einer Exception wird `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` geloggt und der Klartext-Query gesendet (mit angehängtem `&H=`, wenn Attestierung an ist); Serverakzeptanz unknown | `NrS.A00` | found / unknown |
| 6 Header | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` fügt zuerst auch einen JSON-Content-Type hinzu (Verhalten bei doppeltem Namen unknown); gzip-Header aus; kein `Accept` | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Base64 (NO_WRAP) der aneinandergehängten DER des Keystore-Zertifikatsketten in umgekehrter Indexreihenfolge; weggelassen, wenn Attestierung aus ist (AB `0x78e`) oder die Kette null ist; Kette pro statischem Client-Schlüssel gecacht | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; jedes Token per Regex `[^,\.\w\-\(\)]` ▶ `_`, Fallback `unknown`; die Registrierung nutzt `0nP.A02()` (kein `.beta`-Suffix); Business `0nC` nutzt statt `Android` das Literal `SMBA` | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Abwesend | `WaMsysRequest`- / `request_token`-Header kommen im Kotlin-Pfad nicht vor | | found (Abwesenheit) / unknown (WAMSYS-Pfad) |

Wert-Encoder in `Nw7`: `A00` Int 0/1 ▶ `false`/`true` (andere übersprungen); `A01` String; `A02` nullbarer String; `A03` UUID ▶ 16 Bytes Big-Endian ▶ Base64url NO_PADDING|NO_WRAP (ungültige UUID verworfen, geloggt); `A04` Bytes ▶ Base64url; `A05`/`A06` Bytes ▶ Percent-Kodierung von allem außer `[A-Za-z0-9-._~]` (`X/NGW.A00`), Key wird der Raw-Menge hinzugefügt. Byte-Parameter: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` sind Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` sind Percent-kodiert; `expid` ist eine UUID als 16 Bytes ▶ Base64url (`found`).

Nicht-`v.whatsapp.net`-Verkehr im Flow: der Silent-Auth-Carrier-GET über ein gebundenes Mobilfunk-`Network` (`HttpURLConnection`, Redirects nicht verfolgt, connect 15000 ms / read 30000 ms, Header `X-FB-Request-Analytics-Tags`); der `verify_pn`-IQ über die Chat-Verbindung (Abschnitt 7.3); `w:mex`-Operationen nach dem Login. `Libs/*.so` enthält keinen Klartext-`/v2/*`-Pfad, weil `libwhatsapp.so` die Endpunkt-Strings in einer AES-verschlüsselten Tabelle hält (Abschnitt 13.5).

---

## 4. Endpunkt-Katalog

Basis `https://v.whatsapp.net`; jeder Registrierungsaufruf ist ein `POST` mit dem Umschlag aus 3.4, sofern nicht anders angegeben. "Bridge" ist die obfuskierte statische Methode von `KotlinRegistrationBridge` (Name aus ihrem Log-Tag). Flags sind das `NJz`-Paar `(attestation, retryable)`. Pfade werden aus `X/Now` dekodiert (XOR `0x12`), Aliase `X/NKx`; die Business-Tabelle `X/GB7` ist identisch. Alle Zeilen `found`; die Spalte Zweck ist aus Namen `inferred`.

| Endpunkt | Bridge (Log-Name) | Fassade / QPL-Name | Flags | Zweck | Aufgerufen wann | Request-Zusammenfassung | Response-Zusammenfassung |
|----------|-------------------|--------------------|-------|-------|-----------------|-------------------------|--------------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | Nummernprüfung, "Same-Device"- / Neuinstallations-Prüfung, Berechtigung aller Methoden | nach der Nummerneingabe; auch `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, Key-Bundle, ~40 Extras | status ok/fail + ~90 Keys (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | ein OTP anfordern / eine Methode starten | nach der Methodenwahl, beim erneuten Senden | cc, in, lg, ids, token, method, context, Flash-Booleans, client_start_message, Extras | status sent/attached/ok/fail, wait/length/cli-Felder (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | OTP / Token / Assertion einreichen; erzeugt die Account-Session; Security-Code-Pfade | nach der Code-Eingabe | cc, in, lg, ids, code, auth_response, context, method, Key-Bundle, Extras | status ok/fail + login, lid, Flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | 2FA-PIN verifizieren / zurücksetzen | nach dem Grund `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | E-Mail-Challenge (`email_enter`, `email_verify`, `oauth_token`) | nach dem Grund `challenge` | ids + bis zu 4 UI-Paare | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | Alter (dob) / Consent-Entscheidung / PAA | nach dem Grund `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | servergestartete stille Assertion (FeO2) | exist lieferte `server_start_message` | consent, client_capabilities (erforderlich) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | Autoconf-Verifier-Schritt | Autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | Login mit Discoverable Credential | Passkey-Anmeldung | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | WFAC- / Waffle-Auth (Meta SSO); Machine-ID | WFAC-Flow | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | Pre-chatd-AB-Props / Experiment-Config | vor / bei der Nummerneingabe | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | das alte Gerät um Bestätigung bitten | bei `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | Bestätigungszustand pollen | nach send, bei `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | Funnel-Logger | **F**/T | Funnel-Telemetrie | Screen-Übergänge | current_screen, previous_screen, action_taken | nur success/failure |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | Funnel-Telemetrie vor der Telefonnummer | bevor die Nummer bekannt ist | lg, lc, expid, access_session_id, event_name, screens | nur success/failure |
| `/v2/invite_preview` | keine (`X/NpY`, `X/OfY`) | über `Nz2.A03` | keine Zeile | Gruppen- / Org-Einladungsvorschau, **GET** | Einladungs-Deep-Link | Query `type` (`public_group` / `org` / `group_creation`), `code`, optional `expid` | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | keine | `X/MKX` | n/a | Serververfügbarkeit, **GET** | beim Start | keine | JSON-Keys iteriert |
| Carrier-URL aus `/v2/code` (`uri` / `silent_auth_uri`) | keine | `X/OvV`, `VerifySilentAuthRepository` | n/a | Silent-Auth-Carrier-Prüfung, GET über Mobilfunk | silent_auth | keine | `Location`-Redirect gegen das `/v2/register`-Muster abgeglichen |

Hinweise (`found`):

- `/v2/exist` hat zwei Aufrufer: den Registrierungspfad (`RetryingHttpClient`, mit Retry und Fronting) und `BanAppealExistRequester` (`X/15s.A03` direkt, kein Retry oder Fronting, sendet `ban_appeal_token`).
- Die Sicherheits-PIN wird entweder über `/v2/security` oder über `/v2/register` mit `security_code` / `reset` / `wipe_token` verifiziert (`O52.A0r`/`A0s`); das auswählende Flag umfasst AB `0x6667` plus ein Aufrufer-Flag (zweites Flag unknown).
- Die Bridge-Methodenbuchstaben ändern sich pro Build (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); die Log-Tags `KotlinRegistrationBridge/<name>` sind der stabile Anker.
- QPL-Namen pro Endpunkt verteilen sich auf `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52`, alle durch `O52.A0h` gesteuert.
- `/v2/acverify_request` und `/v2/acverify` (2.26.36.1-Tabelle) fehlen in 2.26.49.6 und 2.27.2.2; die Nachfolge-Adressierung ist `unknown`.

---

## 5. Request-Parameter pro Endpunkt

Werte sind auf der Leitung Strings. Pflicht heißt vom Client-Builder verlangt (`found`); ob der Server ein ausgelassenes Feld ablehnt, ist `unknown`. `*` = bedingt.

### 5.1 Assembly-Blöcke (Bridge-Helfer, `found`)

H-phone `A01(type,cc,in)` fügt `cc`, `in` hinzu (übersprungen für den Identitätstyp `WA_TWO_FA_CONTACT_POINT`); H-phone3 `A02(cc,in,lg)` fügt `cc`, `in`, `lg` hinzu; H-ids `A0R` fügt `lc`, `fdid`, `expid`, `access_session_id` hinzu (`lg` geht voran); H-tokens `A0S` fügt `id`, `backup_token` hinzu (Percent-kodierte Bytes); H-login `A0Q` fügt `login`, `type` hinzu (nur wenn das Identitäts-Enum nicht null ist); H-keys `NrP.A00` fügt das Key-Bundle hinzu (5.4; ein Fehler loggt `e2e keys not available`, der Request wird trotzdem gesendet); H-extras `Nw7.A06` fügt jeden Extras-Eintrag Percent-kodiert hinzu, wird zuletzt angewendet und überschreibt Duplikate.

### 5.2 Reihenfolge und Extras pro Endpunkt
| Endpunkt | Reihenfolge auf Bridge-Ebene | Extras-Keys (Fassade) | Tier |
|----------|------------------------------|-----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, Geräteblock (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (direkt), H-ids, H-tokens, `token` (erforderlich), `method` (erforderlich), `context`*, für den PHONE-Typ: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, Geräteblock | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (erforderlich), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, mcc/mnc-Block, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (über `O52.A0s`), `reset` / `wipe_token` (über `O52.A0r`; `reset` nur bei AB `0x6667`) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (kein H-login) | Aufrufer-Map | found |
| `/v2/consent` (Request) | H-phone, `lg`, H-ids, H-tokens, `dob`* (nicht leer), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (Ergebnis) | wie oben mit `context`, `consent_id`, `consent_decision`, `consent_version` (dezimal), `security_code`*, `advertising_id`* | wie oben | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (erforderlich), H-keys, H-extras | keine | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | keine | found |
| `/v2/challenge` | H-phone3, H-ids (kein H-tokens), H-keys, H-extras | bis zu 4 Name/Wert-Paare (Namen nicht verfolgt), `rc`, `entrypoint`* | found / unknown (Paarnamen) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (kein cc/in/id/backup_token) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | keine | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (kein H-tokens), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (kein cc/in, fdid, id, Key-Bundle) | `event_name` | found |
| `/v2/invite_preview` (GET) | Query `type`, `code` (Pref `invite_code_from_referrer`), `expid`* (Base64url-UUID, nur aus `X/NpY`) | | found |

### 5.3 Kernparameter
| Name | Typ / Kodierung | Pflicht | Quelle / Herleitung | Tier |
|------|-----------------|---------|---------------------|------|
| `cc` | String | ja (nicht für Contact-Point-Identität) | `Nf2.A00` aus der Telefon-Eingabe | found |
| `in` | String, nationale Nummer | ja (gleiche Regel) | `Nf2.A01`; auch Eingabe von `token` | found |
| `lg` | String | ja | `O52.A0I` ▶ `0Es.A0C()` App-Sprache, per Regex validiert | found |
| `lc` | String | ja | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, ungültig ▶ `ZZ` | found |
| `fdid` | UUID-Text | ja (nicht pre_pn-Log) | Pref `phoneid_id` über `X/1d3` (zufällige UUID beim ersten Lesen) | found |
| `fid` (Extra) | `phoneyid_id` + `\|` + Timestamp | wenn Objekt vorhanden | `X/Jar.B46()`, Prefs `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B Big-Endian ▶ Base64url | ja | Pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)`, sonst zufällig (`X/0x8.A03`); persistiert, nicht pro Request | found |
| `access_session_id` | UUID ▶ Base64url | nur wenn nicht null | `X/0v5.A02()` zufällige UUID, zurückgesetzt durch `resetSessionId` | found |
| `id` | Bytes, Percent-kodiert | wo H-tokens | 20-Byte-Recovery-Token pro Nummer in der Datei `rc2` (`getFilesDir()`), AES-gewrappt; erzeugt von `00P.A0I()` (`KeyGenerator` 160 Bit), `O52.A0x` | found |
| `backup_token` | Bytes, Percent-kodiert | wo H-tokens | Prefs `0DE.A0u()`; 20 B erzeugt, falls nicht vorhanden, gespeichert `0DE.A0p` | found |
| `foa_backup_token` | Percent-Bytes | exist, wenn nicht null | Repository-Schicht; Quellklasse unknown | found / unknown |
| `client_capabilities` | Base64url-Bytes | exist*, autoconf (erforderlich) | FeO2-Provider `X/Nv5.A01`; opaker Blob | found / unknown (Struktur) |
| `client_start_message` | Base64url-Bytes | code, Methode `autoconf` | `Nv5.A03(serverStartMessage)`; opak | found |
| `auth_response` | Base64url-Bytes | register, autoconf verify | `Nv5.A02(authChallenge)`; opak | found |
| `encrypted_verifier_data` | Base64url-Bytes | autoconf_verifier | `$verifier`-Blob; Herkunft unknown | found / unknown |
| `advertising_id` | String | optional | `O52.A0t`: alternativer Provider, wenn `NKR.A00`, sonst GAID, außer die Region von `cc` ist `eu` (dann weggelassen) | found |
| `login`, `type` | String, Int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | optional | `$twoFaLoginKey`, `$userType` | found |
| `token` | Base64 NO_WRAP eines HMAC-SHA1 | code (erforderlich), exist (Extras), device_logout_* | Abschnitt 8.4 | found |
| `method` | String | code erforderlich, register optional | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | String | bedingt | `invite_registration` (Pref `server_invite_otp`, AB `0x5100` bei register), `unban_registration` (Pref `unban_otp`, Flag `NKR.A02`), `web_registration` (Pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` nur aus `BanAppealExistRequester`; Consent / Passkey übergeben ihren eigenen | found |
| `code` | String | register erforderlich | OTP-Ziffern; bei `password` das verschlüsselte Passwort (`O52.A0L`; Cipher unknown); Flash: Ziffern der Anrufernummer; silent_auth: Base64 der finalen `Location` | found / unknown (Cipher) |
| `reset`, `wipe_token`, `security_code` | Strings / Percent-Bytes | 2FA-Pfade | vom Server ausgestelltes `wipe_token`; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | String / dezimal | consent | UI; `dob`-Format unknown | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, nur PHONE | Flash-UI und Berechtigungszustand (Int 2 weggelassen) | found |
| `credential` | Passkey-Assertion-String | passkey_auth | `O52.A0q`; Format unknown | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | String | Log-Endpunkte | Funnel-Logger | found |

### 5.4 Signal-Key-Bundle (`NrP.A00`, überall angehängt, wo H-keys gilt)

Alle Werte sind öffentliches Material plus eine Signatur; es wird kein privater Schlüssel und kein One-Time-Prekey hochgeladen.

| Param | Kodierung | Quelle | Bedingung | Tier |
|-------|-----------|--------|-----------|------|
| `authkey` | Base64url | `18W.A0E()` Komponente des AuthKeyStore-Client-Static-Key-Paars (gleiche Bytes wie `18W.A0H()`): der chatd-Noise-Static-Public-Key | immer (wirft `AuthKeyStore/failed to get client static key pair`, falls nicht vorhanden) | found / inferred (Rolle) |
| `e_ident` | Base64url | `0c1.A0q()` libsignal-Identity-Public-Key, Curve25519, 32 Bytes | immer | found |
| `e_keytype` | Base64url von `{0x05}` (Wire `BQ`) | Konstante `EJD` | immer | found |
| `e_regid` | Base64url | `0c1.A0r()` Registration-ID, 4 Bytes | immer | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` Signed Prekey (`Dut.A01/A00/A02`): 3-Byte-ID, 32-Byte-Public, XEdDSA-Signatur (64 Bytes); eine null-Signatur bricht das Bundle ab (`signedPreKey signature is null`) | immer | found; Algorithmus `inferred` aus den nativen Namen |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` Post-Quantum-Last-Resort-Prekey (`NhT` aus `0fL`) | AB `0x859e` an und alle drei vorhanden | found / inferred (Semantik) |

Lokale Speicherung desselben Materials: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, laut 2.26.36.1, nicht erneut geprüft), siehe [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Geräte-, SIM- und Umgebungs-Extras (`X/O52`)
| Param | Wert / Herleitung | Gate | Endpunkte | Tier |
|-------|-------------------|------|-----------|------|
| `mistyped` | Pref `RegisterPhone.mistyped_state` | nicht null | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `was_activated_from_stub` im `offline_ab`-JSON | immer | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | `TelephonyManager`-Operator-Strings, mnc `%03d`, Default `000` | Telefonie | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | Strings / Bool | immer | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` erteilt | exist | found |
| `sim_status` | Pref `pref_cached_sim_status`, sonst `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | `"1"`/`"0"`, ob die Gerätenummer lesbar ist (die Nummer wird nicht gesendet); ob die Datei `rc2` existiert; `Process.myPid()`; Release-Channel-Enum; Netzwerktyp-Int | immer | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | Int-Strings | AB `0x1153` (Stärke: API >= 28) | exist, code, register | found |
| zur Laufzeit obfuskierter `Settings.Global`-Param | Dezimalwert einer globalen Einstellung, deren Name zur Laufzeit dekodiert wird | AB `0x1f3f` | exist, code, register | found / unknown (Name) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; erstes API-Level | immer | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; `"5"`, wenn ToS akzeptiert; Release-Channel | bedingt | verschiedene | found |
| `push_token`, `push_code` | Pref `c2dm_reg_id` (FCM); Pref `registration_push_notif_code` | nicht leer | exist; code | found |
| `gpia` | Integritäts-Token (`X/NpW`, Use-Case-Enum `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | Credential-Store `O1n`, geschlüsselt über `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | Token von `VoipRecaptchaClientHandler` | nicht leer | exist, code, register | found |
| `old_phone_number` | vorheriges `cc\|\|in` (Nummernänderung) | Flag | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | Prefs / JSON | bedingt | exist | found |
| `vname` | Base64url des Verified-Name-Zertifikat-Protobuf | vorhanden (praktisch Business; Strings in beiden Bäumen) | register, security | found |
| native Extras | `Map<String,byte[]>` aus `JniBridge.jvidispatchOOO(0x10)` nach `jvidispatchIOO(7)` (`O52.A0W`); Keys unknown | immer | exist, code, register, consent, security | found / unknown (Keys) |

Weitere Literale in `KotlinRegistrationBridge` / `X/O52` ohne verfolgte Aufrufstelle: Business und Koexistenz (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), Web und Einladung (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), Telemetrie (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`) sowie Fraud- / Neuinstallations-Literale (`rc2`, `jest_e2e`, `suma`, `eu`), deren Bedeutung `unknown` ist. Ein Inventar von 2.26.36.1 zählte 43 Builder-Params plus die Telefonie-Map; das Minimalset pro Endpunkt ist `unknown` (braucht einen Mitschnitt).

### 5.6 Beispiel-Request-Formen (nur Platzhalter)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. Responses pro Endpunkt

### 6.0 Gemeinsame Behandlung
| Aspekt | Verhalten | Tier |
|--------|-----------|------|
| Container | JSON-Objekt; `status` und `reason` sind bei jedem Aufruf Strings (`autoconf*` liest `reason` per `optInt` als Int; `reg_onboard_abprop` hat kein reason) | found |
| `status`-Werte | `/v2/exist` ok, fail (anderes ▶ Log `unknown-exist-status`, Fehler-Int 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ Reason-Switch, anderes ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ Reason-Switch, sonst Int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` und `/v2/reg_onboard_abprop` nur ok; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + nicht leeres `group_subject` | found |
| Abwesende Strings | der Status `verified` und der Key `new_jid` kommen in der Kotlin-Bridge nicht vor (`verified` kommt im nativen Parser vor); die Account-ID kommt als `login` (+ `lid`) | found (Abwesenheit) |
| Wartezeit-Einheit | `*_wait` und `retry_after` sind Strings, geparst mit `X/O4x.A02(String,default)`; `VerifyPhoneNumber.A0X` multipliziert mit 1000 (Sekunden auf der Leitung, `inferred`); ein Parse-Fehler loggt `time-not-int` und nutzt 60000 ms | found / inferred |
| Verschachtelte Objekte | `version_upgrade` (nur gültig mit `btn_primary_text` und `btn_primary_url`; Keys `title`, `body`, `hide_date`) ▶ erzwungener Update-Dialog (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| Verstoß-Info `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, Appeal- / IDV-Token, Source-Int, `is_eu_smb`; `appeal_token` wird in `KotlinRegistrationBridge.A0M` aus `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb` zusammengesetzt (Ausgabeformat unknown) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), Parser `A0A`
| Key (Typ) | Bedeutung (inferred, sofern nicht ein UI-Handle sie liefert) | Client-Reaktion / Pref | Tier |
|-----------|--------------------------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + reason (6.6) | fail: `Mz4` loggt `exist: Failure reason:`, zeigt Block- / Versions-Dialoge | found |
| `login` | Account-ID für die Contact-Point-Identität | | found |
| `cert` (Objekt) | Same-Device-Zertifikat | `same-device-check/has-cert/`, gespeichert | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | Konto-Migrations-Flags | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | vertrauenswürdiges Gerät | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | Wartezeiten pro Methode bis zum erneuten Senden | `Nvz`-Wait-Prefs (`pref_<m>_wait_time`), Timer | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | erwartete Code-Länge | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | 2FA-Reset- / Wipe-Timing | `registration_wipe_*`-Prefs | found |
| `passkey_auth_challenge`, `passkey_credential` | WebAuthn-Challenge- / Credential-Optionen | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | "Auf andere Weise verifizieren"-Sheet; Link-Auswahl bei Neuregistrierung | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (nullable int), `need_chat_restore_pn_verify` (int) | Passwort-Methode; Wiederherstellungs-Verifizierung | `pref_password_eligible` | found |
| `flash_type` (int) | Flash-Version V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | Autoconf-Start | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | maskierte Recovery-E-Mail | E-Mail-OTP-Screen | found |
| `in_app_ban_appeal` (int) | ==1 öffnet den In-App-Ban-Appeal | `userban`-Flow | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (ints) | Berechtigung pro Methode | `O3d`-Prefs (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | Carrier-Silent-Auth | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | Caller-ID-Abgleichsdaten des Flash-Calls | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | Consent- / Alters-Gating | `NlO`-Handler | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, elternverwaltetes Konto, Koexistenz | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (Arrays), `verify_pn_device` (int) | 2FA-Fallback, Methodenreihenfolge, SIM-gebundene Nummer | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | Ban- / Update-Screens | | found |

Exist-Status-Int (UI-Enum, nicht `Nok`), behandelt in `Mxp.A4r(Nf2, Nr5, int status, long)`, Business-Zwilling `X/FOv`; Ints `found`, Namen `inferred` aus den Log-Tags der Zweige: 1 reinstalled (verifiziert, weiter zu Name / Home); 2 `phoneNumberRefusedMessage` (Zweig nicht erneut gelesen); 3, 4 Konnektivitäts- / unspezifizierter Fehler; 5 `blocked` (S10 + Ban-Appeal oder Underage-Ban-Dialog); 6, 7, 8 Nummer zu lang / zu kurz / falsches Format; 9 `temporarily-unavailable` (Dialog + `REGISTRATION_RETRY`-Alarm); 11 `too-recent` (Dialog mit Wartezeit + Alarm); 12 `old-version` (Update-Dialog); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` oder Dynamic-2FA); 19, 20 `onStatusNeedsAccountDefenceVerification` Flow-Typ 2 / 1 (S13 Zweitcode / S14 Gerätebestätigung); 22 `wamsys initialization fails`; 23, 25 Kontakt-Strings gespeichert und Consent- / Alters- / Primary-Linking-Routing (welcher Grund auf was abbildet: unknown); nur Business: `limited-release`-Dialog.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), Parser `A08`
| Key (Typ) | Bedeutung | Client-Reaktion | Tier |
|-----------|-----------|-----------------|------|
| `status`, `reason` | Enum `X/N3M` (31 Werte) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | Account-ID; Wartezeit; Code-Länge; `code` im Status `attached` (Auto-Fill, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | Wartezeiten pro Methode; eine null- oder `"-1"`-Wartezeit entfernt dieses Methoden-Token aus der lokalen Liste (`RequestCodeRepository.A00`) | Timer | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | Flash-Abgleichsdaten und Timeouts; Name des fehlerhaften Parameters | `X/NnQ.A01`, Flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | 2FA-Wipe, Challenge-Material, Medien-Blobs (Nutzung unknown) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | Autoconf, E-Mail-OTP, MO-SMS-Nummer, Silent-Auth-URI, OTP-Liste beim Account-Transfer, TS.43-Eingaben | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | wie in 6.1 | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), Parser `A07`
| Key | Bedeutung | Client-Reaktion | Tier |
|-----|-----------|-----------------|------|
| `status`, `reason`; Flag `next_method_required` (= fail und reason `next_method_required`) | Ergebnis-Int 0..22 (6.7b) | | found |
| `login`, `lid` | Account-Identität (Telefon-JID-User und LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | Verified-Name- / Same-Device-Zertifikat | gespeichert | found / inferred |
| `sim_binding_warning` (int) | SIM-Binding-Warnung | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | Lockout- und 2FA-Reset-Timing | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | Kontoschutz-Zustand | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | Wartezeiten, Längen, Edge-Routing, Enterprise-Tokens (Nutzung der letzten beiden unknown) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, Verstoß-Keys, `version_upgrade`, `custom_block_screen` | wie oben | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, Parser `A0B`

Keys: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, fpm-Flags, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, Verstoß-Keys, `version_upgrade`, `custom_block_screen` (`found`). Ergebnis-Enum `X/N56`: OK (stabiler Name `verified`) ▶ PIN akzeptiert, weiter wie bei register-verified; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (Countdown aus `guess_wait`), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, anderes ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Kleine Endpunkte
| Endpunkt | Keys | Client-Reaktion | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, fpm-Flags, `pending` (Literal `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (Eltern-Consent-Präfix `https://whatsapp.com/parent_consent/`) | Status 0 setzt den ausstehenden Flow fort | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, fpm-Flags, `retry_after`, `lid` | ok ▶ Gerät bestätigt, weiter | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (keine fpm-Flags) | sent / ok ▶ der Client pollt fetch nach dem `retry_after`-Zeitplan | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | Pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | Recaptcha- / E-Mail-Challenge läuft weiter | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | persistiert AB-Daten; `sim_check==1` ▶ SIM-Prüfung (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | Login ohne Code | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, sonst -1), `credential_create`, `login`, `cred_token` | Passkey-Login / -Erstellung | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | Body-Keys nicht gelesen; Ergebnis-Enum success / failure | keine | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; Org: `name`, `icon_url` | Einladungsvorschau | found |

### 6.6 `reason`-Vokabular (`X/Nok`, Business `X/GAu`)

46 Einträge (Code 35 ungenutzt) plus eine zweite Map `new`=1 / `existing`=2 für den Response-Key `type`. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Reason-Strings außerhalb der Map: `sms_required`, `next_method_required` (nur `/v2/register`), `disabled` (nur `/v2/passkey_auth`). Codes auf HTTP-Ebene stehen in 3.2. Die UI-Status-Ints von `Mxp.A4r` (6.1) sind ein separates Enum, keine `Nok`-Codes. Bedeutungen sind aus Namen `inferred`.

### 6.7 Ergebnis-Mappings und Client-Reaktionen

**a. `/v2/code`-fail-Gründe ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; anderes ERROR_UNSPECIFIED. Handler `VerifyPhoneNumber.A4t(OBg, method)`:

Client-Reaktionen auf diese Ergebnisse (Dialoge, Countdowns aus `retry_after`, Methoden-Fallbacks, 2FA- / Account-Defence- / Ban-Screens; Handler `VerifyPhoneNumber.A4t(OBg, method)`) sind nach Symptom in 10.1 tabelliert.

**b. `/v2/register`-fail-Gründe ▶ Ergebnis-Int (`X/NnM`, Handler `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

Handler `VerifyPhoneNumber.A4s`: 0 übergibt `login`, `lid`, `type`, fpm-Flags und Verstoß-Info an `A10` (Name- / Username-Stufe routen); 21 wiederholt den Aufruf nach einem Recaptcha-Token; 16, 18 und 10 mit Appeal-Token gehen an den Consent- / Appeal-Handler `NlO.A01`; 22 fordert ein SMS-OTP an; das Flag `next_method_required` wählt das nächste Token von `fallback_methods`; 11 startet 2FA (speichert `second_factor_methods`, `is_device_trusted`); 13 und 14 öffnen `DeviceConfirmationRegistrationActivity`; andere Ergebnisse nutzen Fehler-Handler pro Methode (mismatch Default-Wartezeit 60000 ms). `found`.

**c. `/v2/exist`-fail-Gründe ▶ Int (`KotlinRegistrationBridge.A05`, Domäne `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (Default), 18 consent_parent_linking_already_registered.

**d. `/v2/consent`-reason ▶ Status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (REQUIRES_PAA, wenn `supports_paa` gesetzt ist, sonst 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, anderes 2; 13 (YOUTH_REQUIRED) wird nie erzeugt.

**e. Sonstiges**: `/v2/exist` ok ▶ `processExistResult` Status 1 füllt die Berechtigungs-Prefs; ein `pending`-String ▶ "pendingFor"; register / consent mit nicht leerem Appeal-Token ▶ `NlO`.

### 6.8 Consent-, Altersschranken- und Ban-Payloads

`found` (Semantik inferiert): der `/v2/consent`-Parser `A0V` liest `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; der Request trägt `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa`. Alters-Gründe im `/v2/register`-Enum: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Felder des elterngekoppelten Kontos `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` (Auflösung von "PAA" unknown; Screen `RegisterAsDependentActivity`, 2.26.36.1). `w:mex`-Altersoperationen in 14.2. Ban- / Block-Payloads: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (Block-Screen `CustomRegistrationBlockActivity`; Zustandsautomat in [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). Teen-seitiger und Sponsor-seitiger Consent nach der Registrierung: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. Verifizierungsmethoden

`method` ist das Wire-Token in `/v2/code` und `/v2/register` und der Key der lokalen Wait-Maps. Token-Helfer `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00` filtert die `method` von `/v2/register` durch einen 13-Literal-Switch (`wa_old` steht nicht darin; ob `method` bei `wa_old` weggelassen wird, ist `inferred`). Das serverseitige Zustellverhalten ist aus Parameternamen `inferred`.

### 7.1 Methodeninventar
| Token | Zustellkanal | Request | Verify | Clientseitige Extraktion | Tier |
|-------|--------------|---------|--------|--------------------------|------|
| `sms` | SMS an die SIM-Nummer | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | Play-SMS-Retriever-Receiver (`X/OEK`, `X/NnN`) oder Legacy-`SMS_RECEIVED`-Receiver (`X/MLi`); die Nachricht wird über ein Muster aus App-Name plus zwei 3-stelligen Gruppen abgeglichen, Code = Gruppe1+Gruppe2; `SMSRetrieverAppInactiveReceiver`, wenn die App tot ist | found |
| `voice` | automatisierter Anruf, der den Code vorliest | `/v2/code method=voice` | `/v2/register method=voice code=` | keine; der Nutzer tippt die Ziffern (Längen-Pref `registration_voice_code_length`); optionaler reCAPTCHA-Vorschritt (`VoipRecaptchaClientHandler`) | found |
| `flash` | stiller eingehender Anruf; die Anrufernummer trägt den Code | `/v2/code method=flash` + Flash-Booleans; Antwort `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: `PHONE_STATE`-Receiver `X/OEL` + Call-Log-Observer `X/MLr`, Matcher `X/NnQ.A01(num, filter)`; V2: Play-Missed-Call-Retriever (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, Nutzer-Consent) | found; "Code = nachlaufende Ziffern der Anrufernummer" inferred |
| `wa_old` | Code wird auf dem bereits registrierten alten Telefon angezeigt | `/v2/code method=wa_old`; das alte Gerät holt ihn über MEX `GetWaOldResponse` (`X/K3x`, doc_id `25784374561179853`, in `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (Wire-`method` weggelassen: inferred) | der Nutzer liest den Code auf dem alten Telefon | found / inferred |
| `email_otp` | OTP per Mail an die Recovery-E-Mail (maskierte Adresse aus exist `email`) | `/v2/code method=email_otp` (Antwort `email_otp_wait`) | `/v2/register method=email_otp code=` oder Deep Link in `VerifyEmail` | optionales Auto-Verify mit einem Google-ID-Token (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | Google-ID-Token für die maskierte E-Mail, kein Code | Token clientseitig | `/v2/register method=oauth_email` und/oder `/v2/challenge` Feld `oauth_token` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | mobil-originierte SMS, vom Nutzer an eine WhatsApp-Nummer gesendet | `/v2/code method=send_sms` (Antwort `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (Client pollt) | keine; `SendSmsToWa` verfasst die SMS (`sms_body` = lokalisierter Text + SHA-1-Hex-Digest, Eingaben unknown); Berechtigung `SEND_SMS` ▶ Senden in der App, sonst `ACTION_SENDTO smsto:` | found |
| `silent_auth` | Carrier-Redirect-Prüfung über Mobilfunk, kein Nutzercode | `/v2/code method=silent_auth` (Antwort `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` über ein gebundenes Mobilfunk-`Network`; Strings verweisen auf die `ipification`-Carrier-API | found |
| `silent_auth_ts_43` | TS.43-Digital-Credential vom SIM-Carrier | `/v2/code`-Antwort `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` mit `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (Param-Name inferred) |
| `acc_tr` | Account-Transfer von Telefon zu Telefon | `/v2/code method=acc_tr` (Antwort `code_list`) | `/v2/register method=acc_tr`, alle 5000 ms gepollt; das alte Gerät bestätigt über MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | found (Versuchslimit unknown) |
| `passkey` | WebAuthn-Assertion gegen `passkey_auth_challenge` | exist- / code-Antwort trägt die Challenge | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | residenter Passkey, Login ohne Eintippen der Nummer | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | Konto-Passwort (Neuregistrierungs-Gate) | keiner | `/v2/register method=password code=<encrypted password>` (Server-Key-Abruf `O52.A0L`; Cipher unknown) | `VerifyCodeUseCase` | found / unknown (Cipher) |
| `recaptcha` | Challenge-Signal, kein OTP | | Param `recaptcha` (Token); Ergebnis-Int 21 wiederholt den Aufruf | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | servergestartete stille Assertion (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | `X/Nv5` typisierter Vertrag (Query / Authenticate / Start) | found |
| push-delivered | FCM-Data-Message vom Typ `RegistrationVerification`, Key `registration_code` | exist sendet `push_token` (Pref `c2dm_reg_id`) | als `push_code` bei `/v2/code` zurückgesendet; kein eigenes Methoden-Token | `X/OYW.BMd`, Pref `registration_push_notif_code`, `GcmListenerService` | found |
| 2FA-PIN | vom Nutzer gesetzte sechsstellige PIN | Contact-Point-Modus `type=1` + `login` für die Reset-Mail | `/v2/security code=` oder `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

Das servergesteuerte Sheet von 2.26.41.6 (`RequestServerDrivenOtpCodeBottomSheetFragment`) listet `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`; `second_factor_methods` trägt zusätzlich `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). Ob 2.27.2.2 eine Methode über Abschnitt 7.1 hinaus ergänzt hat, wurde nicht erschöpfend geprüft (`unknown`).

### 7.2 Gating, Berechtigung und Reihenfolge

- Die Berechtigung kommt aus `/v2/exist` (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); Prefs in `X/O3d` und `X/Nvz`. Die Server-Reihenfolge wird in `pref_reg_methods_order` gespeichert und von `NlX.A01` nach dem Prinzip "erste berechtigte" konsumiert; die Liste wird bei Erfolg geleert (`Nwq.A02`). `found`; die serverseitige Gating-Logik ist `inferred`.
- Eine Wartezeit pro Methode, die null oder `"-1"` ist, entfernt dieses Token aus der gespeicherten geordneten Liste (nicht `silent_auth`); es ist kein Disabled-Flag (`RequestCodeRepository.A00`).
- Servererzwungener nächster Schritt: `next_method`, `next_method_required` (Code- und Register-Responses); Client-Fallbacks nach einem Fehler werden durch `flash_disabled`, `sms_required` gesteuert (`inferred` aus den Gründen).
- "Auf andere Weise verifizieren": `RequestServerDrivenOtpCodeBottomSheetFragment` (Extras `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) und `Dynamic2faMethodSelectionBottomSheet` (Methoden `sms`, `voice`, `flash`, `email_otp`).
- Request-Felder, die die Methodenwahl prägen: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- AB-IDs der Methodenauswahl (dezimal / hex; Namen `inferred`, Defaults und ausgelieferte Werte unknown): 21677 `0x54ad` SMS Retriever immer nutzen; 11185 `0x2bb1` / 11186 `0x2bb2` Retriever-Neustart / Beibehalten nach Kill; 21865 `0x5569` Benachrichtigung bei inaktivem Retriever; 18099 `0x46b3` Flash V2; 8940 `0x22ec` Flash-Fortschrittsbalken; 20356 `0x4f84` "Auf andere Weise verifizieren" auf dem Flash-Screen ausblenden; 16081 `0x3ed1` Flash im Chat-Restore-IQ; 41786 `0xa33a` Schwellen für den Fallback Flash ▶ Voice; 17445 `0x4425` MO-SMS-Registrierung; 20250 `0x4f1a` MO-SMS auf dem Sheet; 26036 `0x65b4` Fix der send_sms-Wartezeit; 6320 `0x18b0` Silent Auth erzwingt Mobilfunk; 16295 `0x3fa7` Silent Auth überspringen, wenn Mobilfunk aus; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` Silent Auth auf dem Sheet; 25453 `0x636d` Silent Auth mit hoher Priorität bei der Nummerneingabe; 9810 `0x2652` Silent-Auth-Verifizierungs-Screen entfernen; 11092 `0x2b54` E-Mail-Auto-Verify; 17577 `0x44a9` neuer ID-Token-Flow; 19488 `0x4c20` Web-OTP-Auto-Verify; 20736 `0x5100` Einladungs-OTP-Auto-Verify; 16591 `0x40cf` früher Passkey-Client-Check; 25565 `0x63dd` Discoverable-Credential deaktivieren (auch das `cred_token`-Gate; ob ein Flag oder zwei, ist `unknown`); 5732 `0x1664` Redesign der 2FA vor der Registrierung; 26215 `0x6667` `/v2/register` für den Security-Endpunkt nutzen; 24763 `0x60bb` WAMSYS für die Pre-chatd-Registrierung umgehen; 11505 `0x2cf1` / 23390 `0x5b5e` Account-Transfer; 13141 `0x3355` zweite PN-Verifizierung vor der Wiederherstellung; 18968 `0x4a18` Verifizieren im Hintergrund; 12965 `0x32a5` obfuskierter Hardware-Fingerprint für die Registrierung. Werte werden über `/v2/reg_onboard_abprop` ausgeliefert (`ab_key`, `ab_hash`, `exp_cfg`). Siehe [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Nicht-HTTP-Verifizierungskanal (`verify_pn`-IQ)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` über die Chat-Verbindung (`MessageClient`; Pre-Auth-chatd-Noise-Transport nicht verfolgt), Timeout-Code `0x1bc`; genutzt für `code_verification_mode` 4 / 5 (Backup-Restore, Chat-Transfer-Zweitverifizierung) und bei `useEmailPNOtpIq`. Antwort-Kinder `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; Fehler `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Verify: `type="get"` `<verify_pn><code>..</code>`, Antwort `code_match`, `guess_wait_time`; Fehler `IQErrorPNOTPStale`. Verwandte IQs: `confirm_email` (`context` onboarding / settings), Account-`<2fa>`-get (`TwoFactorXmppMethods`).

### 7.4 2FA, Passkey, Account Defence, Kontoumzug
| Thema | Verhalten | Tier |
|-------|-----------|------|
| 2FA (Registration Lock) | Grund `security_code` bei code / register / exist ▶ `VerifyTwoFactorAuth`; `/v2/security` `code`; der Forgot-PIN-Reset nutzt `reset` + `wipe_token` nach `wipe_wait` (`wipe_type` offline / full, `reset_method`); Prefs `registration_wipe_*`; Prefs der Trusted-Device-Checkbox; Dynamic-2FA über `second_factor_methods` (`N6H`-Werte `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Account Defence (Kontoumzug) | Registrierung einer Nummer, die auf einem anderen Telefon aktiv ist: Gründe `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: Pfad A `/v2/device_logout_send` (`token`; Log-Tag `device_confirm_send`, Klasse `X/OhH`), danach Polling von `/v2/device_logout_fetch`, auf dem alten Telefon erscheint ein Hinweis; Pfad B ein Zweitcode über einen anderen Kanal via `/v2/code`, eingereicht über dasselbe Feld `code` / `security_code` (kein eigener Param, `inferred`); lokale Prefs `AccountDefenceLocalDataRepository_prefs`; Screens des alten Telefons `OldDeviceMoveAccountNoticeActivity` (Extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; Wire-Bodys inferred |
| Informationen vor dem Konto in `/v2/exist` | `email` (maskierte Recovery-E-Mail), `wa_old_device_name`, `wa_old_eligible`; die Berechtigungsregel ist serverseitig; `possible_migration` (in älterer Recherche genannt) hat in 2.27.2.2 keinen Exakt-String-Treffer | found / unknown |
| Verwandte Transferpfade | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, flag-gesteuertes `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, verlangt gesicherten Keyguard), Direktmigrations-Provider zwischen Consumer- und Business-Installationen; `RegAccountTransferRequestCodeMutation` (in den 2.26.36.1-Notizen genannt) in 2.27.2.2 nicht gefunden | found |
| Passkey | Login: exist `passkey_auth_challenge` / `passkey_credential`; Stage-Pref `passkey_login_stage`, von `N5U` auf `passkey_login_status` abgebildet (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); Erstellungs-Upsell nach der Registrierung (11.5) | found |
| E-Mail-Challenge | `/v2/challenge` `challenge_type` `email_enter` / `email_verify`; Screens `RegisterEmail`, `VerifyEmail` (Zustände 39 / 40) | found |

### 7.5 Timer, Limits, Berechtigungen
| Punkt | Wert | Tier |
|-------|------|------|
| Prefs für die Endzeit des erneuten Sendens | Datei `registration.verifyphone.VerifyPhoneNumber` über `X/O1p` (`saveRequestCodeRetryTime`); Wait-Prefs `pref_<method>_wait_time` (`X/Nvz`); Intent-Extras `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Timer-Engine | `VerifyPhoneNumber/updateRequestCodeTimers`; erneuter Tick 5000 ms oder 1500 ms; Refresh-Broadcast `com.whatsapp.verifynumber.timer_refresh`; Alarm `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| Versuchshistorie | `X/NxZ`-JSON `{m,t}` in `pref_code_request_attempts`; Konstanten 172800000 (48 h), 7200000, 900000 ms in `VerifyPhoneNumber.A0W` (Zweck inferred) | found / inferred |
| 2FA-Lockout | `guess_wait` bei `/v2/security`; Prefs `code_retry_time`, `cooldown_message_is_too_many`; Wipe-Prefs | found |
| Serverlimits (Tageslimits, Leitern) | nicht im Client | unknown |
| Berechtigungen (Consumer-Manifest) | `RECEIVE_SMS` (nur für den Legacy-Receiver zur Laufzeit angefordert), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; Receiver `SMSRetrieverAppInactiveReceiver` (exportiert, durch die GMS-`SEND`-Berechtigung geschützt), `RegRetryVerificationReceiver`; Alias `VerifyOtpDeepLink` für App Links `https://v.whatsapp.com` und `https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Push-basierte Code-Zustellung

`found`: der Client sendet `push_token` (FCM-Token, Pref `c2dm_reg_id`) bei `/v2/exist`; der Server sendet eine stille FCM-Data-Message; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) liest den Map-Key `registration_code` (und die Keys der verschlüsselten Payload `enc_p`, `enc_iv`, `enc_c`, `enc_t`, ob diese den Code wrappen, ist unknown) und speichert ihn im Pref `registration_push_notif_code` (`X/O52`, `RequestCodeRepository`, `X/OYW`); der Client gibt ihn als `push_code` im Code-Request zurück und leert das Pref nach dem exist-Check (2.26.36.1). Firebase-Sender-ID (Projektnummer `293955441834`) und `google_app_id` in `res/values/strings.xml` sind in Consumer und Business identisch und entsprechen dem Play-Integrity-Cloud-Projekt (9.2). Der Google-Check-in- / Installations- / MCS-Handshake und die iOS-Variante (APNS `regcode`) gehören zu einem Referenzclient eines Drittanbieters, sind nicht in dieser APK und nur `inferred`.

---

## 8. Kryptografie

Schlüsselbytes, Salts, Digests und der Server-Public-Key werden nicht wiedergegeben; jedes wird über Klasse und Feld (oder Library und Adresse) benannt. Alle Konstruktionen sind statische Lesungen; nichts wurde ausgeführt oder mit einem Mitschnitt verglichen.

### 8.0 Schichten

`found`: L1 `ENC=`-Body-Versiegelung (`X/NrS.A00`: ephemeres X25519, rohes ECDH mit einem statischen Serverschlüssel, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: AndroidKeyStore-Signaturschlüssel, X.509-Attestierungskette); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 Key-Bundle (`X/NrP.A00`: Curve25519-Identität + XEdDSA-Signed-Prekey + optionaler ML-KEM-1024-Last-Resort-Prekey); L5 chatd-Noise (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + ML-KEM-Hybride, HKDF-SHA256; von den REST-Aufrufen nicht genutzt); L6 At-Rest (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: AndroidKeyStore-AES-GCM-Wrap, PBKDF2 + AES-OFB); L7 secret-tragende Params (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: RSA-gewrappte AES-GCM-Umschläge, XEdDSA, opake Blobs); L8 nativer Zwilling (`libwhatsapp.so`-WCR-Modul: gleicher Serverschlüssel und Parameternamen, mbedTLS-AES-GCM; Rolle inferiert).

### 8.1 `ENC=`-Body-Versiegelung (L1)
| Punkt | Wert | Handle | Tier |
|-------|------|--------|------|
| Ephemeres Schlüsselpaar | `EUJ.A01()`, Provider `"best"` (`OpportunisticCurve25519Provider`: natives `libcurve25519.so` oder Java-Fallback), Public-Key-Typbyte 5; Skalar aus `SHA1PRNG` 32 Bytes | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Serverschlüssel | statisches 32-Byte-Array, gewrappt `E8S(const, type 5)`; Wert nicht festgehalten; dieselben 32 Bytes kommen in `libwhatsapp.so` und `libwasafe.so` vor und sonst nirgends unter `Libs/` | `X/NJB.A00` | found |
| Agreement / KDF | rohe X25519-Ausgabe (32 B) direkt als AES-256-Schlüssel genutzt; keine KDF | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Cipher | `AES/GCM/NoPadding`, 128-Bit-Tag, fester All-Zero-12-Byte-IV (nur sicher, weil der Schlüssel pro Request frisch ist), keine AAD gesetzt | `NrS.A00`, `MJY.A11` | found; AAD im nativen Zwilling unknown |
| Klartext / Ausgabe | UTF-8-verbundener Query-String; Ausgabe `eph_pub[1:]` (32 B, Typbyte entfernt) `\|\|` Ciphertext `\|\|` Tag, Base64url-Flags 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Nativer Zwilling | `FUN_00468c18` (VA `0x368c18`, 1636 B) lädt denselben Schlüssel, Typbyte 5, Null-IV, Tag-Länge 16, `eph_pub[1:]` zuerst, über mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | found |
| Klartext-Fallback | bei einer Exception wird der Klartext-Query gesendet (3.4 Schritt 5) | `NrS` | found |
| Rotation / Key-ID | keine Key-ID im Request; Rotationsplan unknown (nur ein Build analysiert) | | unknown |

### 8.2 Key Attestation: `H` und `Authorization` (L2)
| Punkt | Wert | Handle | Tier |
|-------|------|--------|------|
| Schalter pro Pfad | `NfT.sendAttestationPayload`: false nur für `/v2/client_log`, `/v2/pre_pn_client_log` | `NJz.A01` | found |
| Hauptschalter | AB `0x78e` (`18X.A07`): aus ▶ `H` leer gesendet, keine `Authorization` | `18X` | found |
| Signierte Daten | der Base64url-ENC-Blob (ohne `ENC=`), wenn verschlüsselt, sonst der Klartext-Query | `NrS.A00` ▶ `18X.A08` | found |
| Signatur | `Signature.getInstance(<AB string 0x81b>)`, `initSign(AndroidKeyStore private key)`; Default `SHA256withECDSA` in der Config-Default-Map; Base64url-Flags 11 | `18X.A08`, `X/07U` | found (Default) / unknown (Live-Wert) |
| Schlüsselalgorithmus | AB-String `0x81c`, Default `EC` (ein `RSA` + `PKCS1`-Zweig existiert); `KeyGenParameterSpec` Zweck sign, Digests SHA-256 / SHA-512; kein StrongBox-Aufruf gesehen | `18X.A00` | found |
| Alias | AB-String `0x81a` wählt den Keystore-Alias (statischer Alias für die Registrierung, dynamischer Alias-Builder mit Präfix-Fallback anderswo); Namen nicht festgehalten | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = die Bytes des Client-Static-Public-Keys (wie `authkey`); Zufallsbytes (Länge AB `0x81e`) nur, wenn keine Payload übergeben wird | `18X.A00`, `Nqv.A00` | found |
| Kette | `KeyStore.getCertificateChain(alias)`; DER in umgekehrter Indexreihenfolge aneinandergehängt; `Authorization` = Base64-Flags 2; gecacht, bei Lesefehler wiederverwendet | `18X.A04`, `Nqv.A00` | found |
| Refresh / Telemetrie | Prefs `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; Log `blacknoise/disbabling device ids att`; Fehler-Tags `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Serverseitige Validierung | vom Client nicht bestimmbar | | unknown |

### 8.3 Key-Bundle-Erzeugung und -Speicherung (L4)
| Punkt | Algorithmus / Quelle | Handle | Tier |
|-------|----------------------|--------|------|
| Identity-Schlüsselpaar | Curve25519 beim ersten Lauf (`EUJ.A01()`), SQLite-Tabelle `identities`; der private Schlüssel verlässt das Gerät nie | `X/0jC.A02`, `X/0ii` | found |
| Registration-ID | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, als 4 Bytes gesendet | `0jC.A02` | found |
| Signed Prekey | `EUJ.A01()`, gespeichert in `signed_prekeys` (Protobuf `D90`); ID 3 Bytes über `E59.A00()` (`SecureRandom.getInstanceStrong()` ab API >= 26, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| Signed-Prekey-Signatur | XEdDSA über den 33-Byte-Public-Key mit Typpräfix (`EUJ.A0C` ▶ `1ko.A04`, 64 Zufallsbytes); `libcurve25519.so` exportiert X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) und XEdDSA sign / verify | `X/EUJ`, `libcurve25519.so` | found |
| Last-Resort-PQ-Prekey | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), vom Identity-Schlüssel über die rohen `KEMPublicKey`-Bytes signiert; Natives in `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`); PQXDH-Info-String `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| One-Time-Prekeys | keine in irgendeinem Registrierungs-Request | `NrP`-Scan | found (Abwesenheit) |
| `authkey`-Paar | `18W.A04` ▶ `1ix.A00()` Curve25519; 64-Byte-Serialisierung gewrappt in der Prefs-Datei `keystore` gespeichert (`client_static_keypair_enc`, Fallback `_pwd_enc`); nur die öffentliche Hälfte wird gesendet | `X/18W`, `X/1ix` | found |
| Nativer Zwilling | `FUN_0046ae60` (VA `0x36ae60`) baut `e_keytype={5}`, Byte-getauschte 4-Byte-`e_regid`, 3-Byte-`e_skey_id`, PQ-Gate auf drei Pointern | `libwhatsapp.so` | found |
| Läuft der native Zwilling auf Android? | Gate `O52.A0h` (false ▶ `/wamsys`); Default unknown | | found (Richtung) / unknown |

### 8.4 `token` (L3)
| Schritt | Verhalten | Tier |
|---------|-----------|------|
| Eingaben | Paketname (`Context.getPackageName()`), eine in die APK gebündelte Ressource, das Signaturzertifikat, der Digest von `classes.dex` und die nationale Nummer | found |
| Konstruktion | Schlüssel abgeleitet mit `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` aus dem Paketnamen und der gebündelten Ressource mit einem festen Salt (`X/NJ9.A00`, Business `X/Fh6.A00`; Wert nicht festgehalten); `HMACSHA1` über die Zertifikatsbytes, den dex-Digest (Null-Fallback) und die Nummer | found |
| Ausgabe | `Base64.encodeToString(mac, 2)` (Standardalphabet, gepaddet, kein Wrap); einfacher String-Param | found |
| Aufrufer | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Build-Abhängigkeit | hängt von Paketname, Signaturzertifikat, dex-Digest und gebündelter Ressource ab: ein Wert pro Build; Business-Tokens unterscheiden sich, weil der Paketname abweicht | inferred |
| Was der Server verifiziert | | unknown |

Die übrigen Konstanten des Rezepts (Iterationszahl, Schlüsselgröße, Ressourcen-IDs, Salt) werden hier absichtlich nicht veröffentlicht.

### 8.5 Zufall

`found`: Curve25519-Skalare (ENC-ephemeral, Identity, Signed Prekey, Noise static / ephemeral) stammen aus `SHA1PRNG` 32 Bytes ▶ nativem `generatePrivateKey`; XEdDSA-Nonce `getRandom(64)`; Registration-ID und initiale Prekey-IDs `SHA1PRNG.nextInt`; Signed-Prekey-ID `SecureRandom.getInstanceStrong()` (API >= 26); 20-Byte-Secrets (`backup_token`, `id`) `KeyGenerator "AES"` 160 Bit (`00P.A0I`); At-Rest-Salts / IVs `00P.A0J(n)`; `#PWD_WA:11`-GCM-IV 12 Zufallsbytes (`18Y`); `fdid`, `access_session_id` zufällige UUIDs (`X/1d3`, `X/0v5`). ML-KEM-Schlüsselerzeugungs-Entropie innerhalb von JNI: `unknown`.

### 8.6 Secret-tragende Parameter und lokale Token-Formate
| Punkt | Verhalten | Tier |
|-------|-----------|------|
| Passwort-Umschlag `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; Blob = RSA-gewrappte AES-GCM (`RSA/ECB/PKCS1Padding`, 12-Byte-IV, Tag vor dem Ciphertext), Base64url-Flags 11; erzeugt von `H33.A01` / `A4l`; der Server-RSA-Schlüssel wird per GraphQL `WaPasswordEncryptionKeyQuery` geholt (`wa_password_encryption_key`, `CanonicalPasswordService`) und von `O52.A0L` (`encryptRegistrationPassword`) genutzt | found |
| Variante `#PWD_WAFFLE:12` | kein IV-Feld; 16-Byte-Null-IV, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| `/v2/wfs`-Blob | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, RSA-Modulus-Prüfung >= 4096 Bit; das JSON bezeichnet den Algorithmus als `rsa2048`, Diskrepanz ungeklärt); JSON-Keys `foa_authproof`, `wa_ac_ent_enc_pw`; Params `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (XEdDSA durch den Identity-Schlüssel; Verkettungsreihenfolge inferiert), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| FeO2-Autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); Verifier-Inhalt opak | found / unknown |
| `backup_token`-Datei | v1 / v2-LRU von Einträgen pro Telefon `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; speichert `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store | found |

### 8.7 chatd-Noise nach der Registrierung (L5, Kontext)

Die REST-Registrierung ist kein Noise. Der Java-Noise-Socket (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) ist der spätere chatd-Transport und nutzt das `authkey`-Paar als seinen Static Key (`inferred`). Details: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Punkt | Wert | Tier |
|-------|------|------|
| Muster | Tabelle mit 12 Einträgen, darunter `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback und ML-KEM-Hybride (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`); Namen > 32 B mit SHA-256 gehasht, XX/IK auf 32 B nullgepaddet | found |
| Prolog / Intro | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) als Prolog eingemischt und zuerst geschrieben (`X/1jx.A04`); optionaler Edge-Routing-Header `45 44 00 01` + 3-Byte-Länge + Routing-Info (Pref `routing_info`, Base64-Flags 3) | found |
| Symmetrischer Zustand | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AES-GCM mit AAD = aktueller Hash, Nonce = 4 Nullbytes + 8-Byte-BE-Zähler | found |
| Nachrichten | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; `ClientHello`-Felder ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; `pqMode`-Enum 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Serverauthentifizierung | entschlüsselte `ServerHello.payload` als `CertChain` geparst (Leaf, Intermediate); Issuer- / Seriennummern-Prüfungen; gepinnte Root `WhatsAppLongTerm1` (`X/2BZ`); gelernte Server-Static- (und PQ-Static-)Keys in den Prefs `server_static_public`, `server_static_pq_public` | found |
| Byte-genauer Ablauf gegen einen Mitschnitt | nicht durchgeführt | unknown |

---

## 9. Geräteidentität, Attestierung und Integritäts-Eingaben

### 9.1 Identifikatoren und persistenter Zustand ("selbes Gerät" für den Server)
| Zustand | Speicher | Lebensdauer | Tier |
|---------|----------|-------------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | Prefs über `X/08H` | bis die Daten gelöscht werden | found |
| `fid` (`phoneyid_id` + `\|` + Timestamp) | Prefs (`X/Jar.B46`) | gleich | found |
| `expid` (`perf_device_id`) | Prefs (`X/0x8`); Typ-3-UUID der `ANDROID_ID`, daher auf demselben Gerät neu herleitbar | gleich | found |
| `access_session_id` | Prefs (`0DE.A09`), lazy zufällige UUID | Sitzung; `resetSessionId` | found |
| `id`-Recovery-Token | Datei `rc2`, Schlüssel pro Nummer | übersteht eine Wiederherstellung nur, wenn die Datei erhalten bleibt | found |
| `backup_token`, `foa_backup_token` | Prefs + Block Store + `*_v2`-Dateien | der Block Store kann eine Neuinstallation mit demselben Google-Konto überstehen | found |
| `authkey`-Noise-Static-Paar | AndroidKeyStore-gewrappte Prefs | Gerät | found |
| Release-Channel `rc` | Enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; dieser Build sendet BETA (1); Business `1ci/1cj` BETA 1 | Build | found |

### 9.2 Play Integrity (`gpia`) und Verwandtes
| Punkt | Detail | Tier |
|-------|--------|------|
| API | Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request) in `GpiaLowLatencyClient`; Cloud-Projektnummer-Konstante `0x44711c14aa` (dezimal 293955441834); Prefs für Prepare- / Trigger-Buchhaltung `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| Request-Hash / Nonce | Base64 (Flags 3) der `authkey`-Public-Key-Bytes, über `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` | found |
| Param | `gpia` = UTF-8-Bytes eines Strings aus der string-verschlüsselten Klasse `registration/core/integritysignals/F43FA254595FE297CBAE8` über die Coroutine `Cbd`; Gate AB `0xea9`; kein Token ▶ Param weggelassen; Umwandlung Token-zu-Param unknown | found / unknown |
| Use-Case-Enum `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; Aufrufer-Enum `N5n` {REGISTRATION, APPEAL} | found |
| Nur Ban-Appeal-exist | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); das in älteren Notizen genannte Literal `_gp` hat keinen Java-Treffer, existiert aber in der nativen String-Tabelle | found |
| Nativ | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), klassisches Play Integrity über JNI, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), periodische Integrität (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (Namen) / unknown (Layout) |

Details des Integritäts-Stacks: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). Die Durchsetzung auf dem Server ist `unknown`.

### 9.3 Telefonie-, SIM- und Umgebungssignale

Die Telefonie- und Gerätezustands-Parameter (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) sind in 5.5 tabelliert. SIM-Binding: Log-Tag `SIMBIND` in `performSameDeviceCheck`, `sim_check` aus der AB-Prop-Response, `sim_binding_warning` aus register, Prefs `pref_cached_sim_status`, `CheckIfReinstalledTask`, Funnel `reg_sim_binding_passed` (`found`-Literale; Mechanismus `inferred`).

### 9.4 WASafe- / WAFFLE-Signale und weitere Prüfungen
| Punkt | Detail | Tier |
|-------|--------|------|
| `libwasafe.so` | exportiert `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (1092 B bei `0x103bf4`, dekodiert 14 obfuskierte Namen, setzt Statuscodes `0x564d01..0a`), `WASafeStatus`, `WASafeSignalsCreate` (1848 B bei `0x104058`, 17 dekodierte Pfade, 13 `stat()`-Probes) | found (Struktur) / unknown (Namen, Semantik) |
| `libwasafedeps.so` | 8 `WASafeDepsCrypto*`-Exporte (Server-Public-Key setzen, Base64 verschlüsseln); gleiches Rezept wie L1 (`inferred`) | found / inferred |
| Weg in die Registrierung | `jvidispatchOOO`-Selektor `0x10` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release über dlsym; resultierende Map-Keys unknown | found / unknown |
| Lokaler Eingabefilter | `X/Mxs.A2y()` (AB `0x1f0a`) liest `Settings.Global adb_enabled`; der Wire-Param ist der zur Laufzeit obfuskierte `Settings.Global`-Int (AB `0x1f3f`) | found / inferred |
| Root- / Emulator-Probes | `00P.A0H` (`test-keys`, `su`-Pfade) existiert; kein Root- / Emulator-Key im Parametersatz von exist / code / register; WAM `WamAndroidRootedDeviceCheck` existiert | found (Abwesenheit in den Params) |
| Sonstiges | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), Credential-Manager-Passkey-Attestierung (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), JWT der App-Bundle-Code-Transparenz ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Fehler, Rate-Limits und Anti-Abuse (Client-Sicht)

Dokumentiert wird nur die Sicht des Clients. Schwellen, Fenster, Scoring und die Server-Bedeutung jedes Grundes sind `unknown`. Die Zeilen beschreiben, was der Client anzeigt und persistiert.

### 10.1 Symptom / Ursache / Client-Reaktion
| Symptom (Wire) | Ursache (soweit der Client sie zeigt) | Client-Reaktion | Tier |
|----------------|---------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, Code 12) / 403 (`blocked`, Code 2) | Mapping auf Transportebene `Nok.A00(I)` | nicht wiederholt, als Fehler / Block angezeigt | found |
| HTTP 429 (`too_many`, 9), 5xx, Timeouts, IO-Fehler | Transport | Retry bis zu 4 Versuche bei retry-fähigen Endpunkten, Backoff `rand*(n^2-1)*4 s` bei 60 s gedeckelt, dann Fronting-Anbieter | found |
| `too_recent` (`/v2/code`, exist) | Code für die Methode zu kürzlich angefordert | Dialog, Countdown aus `retry_after`; exist-Status 11 plant zusätzlich den `REGISTRATION_RETRY`-Alarm | found |
| `too_many` | zu viele Requests für eine Methode | Methode gesperrt, bietet eine andere Methode an (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | alle Methoden erschöpft | alle Methoden gesperrt, Funnel `verify-tma`, Pref `pref_fail_too_many_attempts`, Angebot, den Support zu kontaktieren | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | falsche oder zu schnelle Code-Eingaben | Sperre bis `guess_wait` / `retry_after`; Funnel `verify-tmg` | found |
| `mismatch` / `incorrect` | falscher Code | Falsch-Code-Meldung; Cool-down aus `retry_after`, Default 60000 ms, wenn nicht parsebar | found |
| `stale` / `missing` | Code abgelaufen / keiner hinterlegt | "Code vor zu langer Zeit gesendet", erneut anfordern | found |
| `temporarily_unavailable`, `provider_timeout` | Server / Provider vorübergehend | Countdown-Dialog, Retry-Timer | found |
| `provider_unroutable`, `no_routes` | keine Route für die Methode / Nummer | Dialog `noRouteSms` / `noRouteVoice`, Fallback auf Voice oder eine andere Methode | found |
| `flash_disabled` | Flash-Call nicht verfügbar | Fallback auf Voice | found |
| `next_method` / `next_method_required` | Server lenkt auf eine andere Methode | auf das nächste Token von `fallback_methods` wechseln | found |
| `sms_required` (register) | SMS muss genutzt werden | ein SMS-OTP anfordern (Zustand 4) | found |
| `send_sms` / `waiting_for_sms` | mobil-originierte SMS erforderlich / ausstehend | `SendSmsToWa` (Zustände 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | Client zu alt; `token` / Key-Bundle abgelehnt (aus Namen inferiert) | `version_upgrade`-Dialog; Log `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | Nummer oder Gerät gesperrt | S10 + `BanAppealActivity`, wenn ein Appeal-Token und ein numerischer Verstoßtyp vorhanden sind (`VerifyPhoneNumber.A1f`), sonst Ban-Dialog (`O4x.A09/A0A/A0B`) oder `custom_block_screen`; temporär vs. dauerhaft wird auf dieser Ebene nicht unterschieden | found / unknown |
| `security_code` | Registration Lock gesetzt | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | Account Defence | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | Challenge erforderlich | Recaptcha-Replay (Ergebnis 21) oder E-Mail-Challenge (S39 / S40) | found |
| `consent*`, `app_store_age` | Alters- / Consent-Schranke | `ConsentFlowActivity`-Familie, `/v2/consent` | found |

### 10.2 Clientseitige Persistenz von Limits
| Punkt | Detail | Tier |
|-------|--------|------|
| Fail-Flags | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Versuchslog | `pref_code_request_attempts` (`{m,t}`, 48-h-Fenster) | found / inferred |
| Retry-Alarm | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; Pref `reg_retry_verification_timer_scheduled`; Re-Engagement `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| 2FA-Sperre | `VerifyTwoFactorAuth.A09` klassifiziert den Reset-Zustand (Labels `NOT_ALLOWED`, 0-7 Tage, 7-30 Tage, über 30 Tage; Schwellen aus Labels inferiert) aus `registration_wipe_type`, `_wait`, `_expiry`, `_server_time` | found / inferred |
| Wartesignale auf der Leitung | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; Einheiten als Sekunden inferiert, Serverschwellen unknown | found / unknown |

### 10.3 Erste chatd-Login-Fehler nach `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` wird zu `LoginFailureException(type, serverCode)`; Felder auf `X/1pO` umfassen `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType`.

Mapping (`found`): 402 ▶ Zwischenwert 13 (Sub-Code 106), 14 (107), 15 (109), sonst 2, für die Jurisdiktion `ID` auf 17 / 18 umgeschrieben (`0fh.A0M`), Attribute `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

Handler-Zweige (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (Strings `found`; Server-Bedeutung inferiert).

### 10.4 Ban-Appeal und Wiederverwendung von exist

`BanAppealExistRequester` postet `/v2/exist` mit `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, Key-Bundle; Vorbedingungen werden geloggt (`no key bundle`, `attestation preparation failed`); Signale von `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`; UI `BanAppealActivity` (Extras `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), `BanAppealRepository`-Status `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (bei 2.27.2.2 nicht erneut verifiziert). `found`; siehe [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Weitere AB-IDs und Telemetrie

AB-IDs, die im Registrierungscode mit unbekannten Namen oder Wirkungen gesehen wurden: 42669 `0xa6ad` Retry-Budget bei nicht retry-fähigen Endpunkten; 26242 `0x6682` QPL für reg-Endpunkte; 24686 `0x606e` Support-Icon; 17577 `0x44a9`; 16644 `0x4104` Int-Config (Discoverable-Credential-Retries, inferiert); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, Leser nicht lokalisiert). Die ID `0xddc` (3548) im `/v2/code`-Parser ist `"ok".hashCode()`, keine AB-Prop (`found`).

WAM-Events (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Funnels: `/v2/client_log`, `/v2/pre_pn_client_log`, In-App-Funnel-Logger `X/ORn`, QPL-Marker `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. Siehe [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. Post-Registrierung

### 11.1 Client-Zeitleiste (Reihenfolge aus Call-Edges und Log-Strings; Adjazenz `inferred`)
| Schritt | Trigger | Client-Aktion | Handle | Tier |
|---------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; die Modi 4 / 5 überspringen das Schreiben des Zustands | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | Backup-Token für das neue Konto aktualisieren (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), den Autoconf-Verifier erzeugen, wenn die Methode bekannt ist | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | verlangt sowohl `login`-JID als auch `lid` (sonst `IllegalStateException`); speichert `registration_jid`, `registration_lid` (Anomalie-Events `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | Passive Mode starten (`RegistrationManager.A0H`, Pref `passive_connection_started`), den `REGISTRATION_RETRY`-Alarm abbrechen, die Datei `login_failed` leeren; `Nwq.A02` leert die Timer pro Methode und `pref_reg_methods_order` | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | nächste Stufe aus der Server-Liste `pending` über `0tB.A00(list)`: enthält `username` ▶ Zustand 56, sonst 2; `passkey` wird zurückgestellt | `X/0tB` | found |
| 6 | Dialog endet (`VerifyPhoneNumber.A17`) | Quick-Promotion-Upsells holen (Pref `pref_has_fetched_qp_upsell`), Passkey-Early-Upsell-Check, mit Timeout auf Online-AB-Props warten (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | Stufe 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) oder `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | `reg_sim_binding_passed` markieren; nach Google- / lokalen Backups suchen; Push-Namen validieren (`NX2.A00` ▶ Enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); optionales Foto (Quellen emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | Upsells (11.4), Berechtigungs-Primer, Home | `RegisterNameManager.A03/A04` | found |
| 10 | Initializer | `RegistrationInitializer.runInternal` (11.2), setzt `registration_state` 3 | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exportiert, `REGISTRATION`-Signaturberechtigung) ist nicht der Onboarding-Trigger; seine Strings beziehen sich auf den SMB- / Co-Install-Fall (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (Consumer `X/OhN`)

Kontakt-Sync (`contact_sync_start`, `last_contact_full_sync`); DB-Ready-Check und Nachrichten-Restore; Aktivwerden (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/>`); Broadcast-Listen und Zahlungen aktualisieren; Fotos vorab laden; E-Mail-Sync (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-Props `fetch_app_version`; ausstehender Bericht zum Registrierungsabschluss (Prefs `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verifiziert; `registration_initialized_time`; Multi-Device-Opt-in (`MDOptInInitializer/forceOptIn`); WFS- / NTA-Daten aus den Prefs `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id`; PAA- / PMTA-Gates. `found`; Bedeutungen teils inferiert.

### 11.3 Persistierter Auth- und Kontozustand (nur Namen)
| Punkt | Speicher | Tier |
|-------|----------|------|
| JID / LID / cc / nationale Nummer | Prefs `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, Timestamps | Startup-Prefs; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge-Routing | Pref `routing_info` (Base64) aus `edge_routing_info`, vor dem Noise-Intro wiedergegeben, Limit 256 Bytes (`X/1jz`) | found |
| Noise-Static-Paar ("authkey") | Prefs-Datei `keystore` (AndroidKeyStore-gewrappt), Rotation `X/OYR` (`AuthkeyRotationManager`, Form von SetAuthkeyIq unknown) | found |
| 2FA-PIN | Prefs `two_factor_auth_code`, `two_factor_auth_using_encryption` (Cipher unknown), Nag-Prefs | found |
| Trusted Device, Wipe-Info | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Passkey-Caches | Prefs `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; PRF-Root-Key-Datei `prf_derived_root_key.key`, gewrappt durch einen Android-KeyStore-Schlüssel | found |

Prefs-Layout des App-Data-Roots: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 Erster chatd-Login und Upsells

`ClientPayload`-Aufbau (Provider von `X/1ae`; Connect-Parameter `1ac` aus `X/1Tr.A07` / `X/0fh`); Feldnummern sind `ClientPayload`-Felder, Werte nur nach Quelle:

| Provider | Setzt | Quelle | Tier |
|----------|-------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (uint64 des JID-User-Teils; kann die LID sein: Log "using lid for login", `product`=20 `WHATSAPP_LID`=4) | Login-JID in `1ac.A04` | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | Verbindungszustand | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 nur wenn `registration_device_id` > 0; `devicePairingData`=19 nur auf dem Companion-Pfad | Companion-Pairing | found / inferred (Primary) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (mcc / mnc-Fallback `000`) | Geräteinfo | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | Verbindungs- / App-Zustand | found |
| kein Java-Setter | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | native Befüllung unknown | found (Abwesenheit) / unknown |

Transport: Edge-Header `45 44 00 01` + 3-Byte-Länge + Routing-Blob, dann `57 41 06 03`; Noise XX mit optionalem ML-KEM-512-Hybrid (TLV-Public-Key-Länge 800); der Server-`CertChain` wird gegen `WhatsAppLongTerm1` verifiziert (8.7). Passive-Mode-Manager `X/1TM`, `X/F6n` (Give-up- / Stuck-Statistiken). `found`.

Upsells beim ersten Start (Reihenfolge wie verdrahtet, `found`): früher Passkey-Upsell direkt nach der Verifizierung (`passkey_reg_early_upsell_shown`; Nichtberechtigungsgründe `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); E-Mail-Upsell (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, übersprungen, wenn der Passkey-Upsell gezeigt wurde); Backup-Token-Upsell (`BackupTokenEducationScreen`; QP-Templates `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); später Passkey-Upsell (`passkey_reg_late_upsell_shown_with_education`); Passwort-Upsell (`PasswordUpsellEligibility`); Berechtigungs- und Benachrichtigungs-Primer (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 IQ- und MEX-Oberfläche nach der Registrierung

Alle IQs laufen über chatd. MEX-Transportname `whatsapp-android-mex`; doc_ids aus dem persistierten ID-Katalog von 2.27.2.2; Response-Formen über geloggte Feldnamen hinaus `unknown`; keine doc_id `tested`. Stanza-Vokabular: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Op / IQ | Zweck | Notizen / doc_id | Tier |
|---------|-------|------------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | Passive Mode verlassen / betreten | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | Prekey-Upload: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, PQ-Batch (`pq_list`, `pq_last_resort_key`; Log `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | 2FA-PIN und Recovery-E-Mail lesen / setzen | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | Konto-E-Mail bestätigen | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | Backup-Token hochladen | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | nur Business | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | 2FA- / Methodenzustand | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | Primary-Logout / Login-Back (Zustände 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | Username (Zustand 56; Flow inferiert); siehe [WA_USERNAME.md](WA_USERNAME.md) | | found |

Weitere Operationen im Registrierungsbereich (Passwort, Passkey, Trusted Device, Upsell, Alter, WAMO, ACS-Token) stehen in 14.2.

### 11.6 Zwei-Schritt-Verifizierung, Passwort, Multi-Device, Backup

Die 2FA-PIN (`two_factor_auth_code`) wird nach der Registrierung in den Einstellungen gesetzt (`SettingsTwoFactorAuthActivity`); während der Registrierung wird die PIN über `/v2/security` oder `/v2/register` verifiziert. Passwort: (a) `#PWD_WA:11`-Umschlag mit einem Server-RSA-Schlüssel (8.6), (b) kanonisches Meta-Passwort über `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`, (c) OPAQUE-aPAKE-Zustandsautomaten in `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`; Verbindung zu den Passwort-Mutationen unbewiesen). PIN-zu-Passwort-Upgrade über `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. Trusted Device: Checkbox-Prefs; Untrust mit `REREG` bei der Neuregistrierung.

`RestoreFromBackupActivity` (Zweitverifizierung Zustand 24 ▶ `code_verification_mode` 4 über den `verify_pn`-IQ), Schlüssel-Abfragen für verschlüsselte Backups, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (Schwester-App-Migration), Chat-Transfer (`ChatTransferActivity` ▶ Zustände 38 / 25 / 49 / 7), Kontakte-Backup-Restore (`ContactsBackupRestoreManager`). Eine Primary-Registrierung sendet kein `devicePairingData`; das Linked-Device-Pairing ist ein separater Flow ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` wie markiert.

---

## 12. Business-Unterschiede (w4b)

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) nutzt dasselbe Protokoll, dieselbe Endpunkt-Tabelle und denselben `Main`-Zustands-Switch mit anderen Klassen-IDs (`found`; per Handle abgleichen).

| Rolle | Consumer | Business |
|-------|----------|----------|
| Endpunkt-Tabelle / Request-Builder / Body-Builder / Key-Bundle | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (gleiche 16 Pfade, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Fassade / HTTP-Client / Endpunkt-Config | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (Alias-Tabelle `X/Fiz`) |
| Attestierung / Key Store / Reason-Map / Token-Klasse | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| URL-Tabelle / Tigon-Wrapper / Silent Auth / Router-State-Launcher | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, Gpia-Client | `smali_classes12` | `smali_classes9` (44389 Zeilen), `smali_classes17` |

| Thema | Business-Verhalten | Tier |
|-------|--------------------|------|
| Hosts, Pins, Fronting-Datei | keine Unterschiede; `Fhx` hat dieselben 15 Zeilen; `domain_fronting_providers.tsv` und Network Security Config identisch | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | der Paketname `com.whatsapp.w4b` und seine eigene gebündelte Ressource gehen in die HMAC-Eingabe ein, daher unterscheiden sich die Tokens vom Consumer | found |
| `vname` | Verified-Name-Zertifikat-Protobuf als Base64url-Param bei `/v2/register`; Logs `verifyCode/vname-attached` / `vname-absent` | found |
| Gründe | `limited_release` (26) hat eigene Business-Handler (`onVerifyGenericCodeErrorLimitedRelease`, exist-Status "limited-release"); `biz_not_allowed` (25) in beiden Maps; ein zusätzliches Literal `send_sms` auf der Parse-Seite | found |
| Fassaden-Unterschiede | keine Strings `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e`, kein eigenständiges `verifySecurityCodeViaRegister` (Platzierung anderswo unknown) | found / inferred |
| Zusätzliche Activities | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, SMB-Profilerstellung unter `registration/smb/profilecreation/*` | found |
| `RegisterName` / EULA | SMB-Profilschritte (Firmenname, Kategorie, Adresse, Beschreibung), `ProfilePhotoReminderManager`; Business-ToS- und Datenschutz-Links | found |
| Direktmigration vom Consumer | Business fragt über Schwester-App-IPC an (`MigrationRequesterBroadcastReceiver`, Content Provider; das Consumer-Manifest hat `MigrationContentProvider`, Business nicht); Extra `is_from_direct_migration_flow` | found |
| Post-Registrierung | `RegistrationInitializer` `X/Gtx` setzt das `w:biz`-Business-Profil (v=3) und sendet den Broadcast `com.whatsapp.SMBRegistrationCompleted` (Extra `jid`); Koexistenz (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Serververhalten für Business | statisch nicht beobachtbar | unknown |

Siehe auch [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Nativer Layer (JNI, Libraries, Schlüsselfunktionen)

Adressen sind Ghidra-virtuelle Adressen in `libwhatsapp.so` 2.27.2.2 (8.601.656 Bytes).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Auch auf dem Kotlin-Pfad wird die native Library betreten: `O52.A0v` bootstrappt `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`) und `O52.A0W` führt die native Signal-Map zusammen. Der Default der Selektor-Flags ist `unknown`.

| Library | Rolle bei der Registrierung | Tier |
|---------|-----------------------------|------|
| `libwhatsapp.so` (24.944 gedumpte Funktionen) | JNI-Tabelle (49 Natives), WCR-Engine (WhatsAppCoreRegistration), GPIA, Integritäts-Probes, String-Tabelle, mbedTLS-AES-GCM, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | MCF- / MCI-Container, Base64- und String-APIs; ML-KEM- / Noise-Strings; keine Registrierungslogik | found / inferred |
| `libcurve25519.so` | `NativeCurve25519Provider`-X25519- / XEdDSA- / VOPRF-Natives | found |
| `libwasafe.so`, `libwasafedeps.so` | WASafe-Signale, WAFFLE-ECIES (`WASafeDepsCrypto*`), per dlsym aus `libwhatsapp.so` aufgerufen | found |
| `librust.so` | OPAQUE- / vesta-Client-Strings, `jni_registration` (nicht zugehörige JNI-Crate); kein Registrierungs-Endpunkt-Code | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | keine Registrierungsnutzung gefunden | found (Abwesenheit) |
| `libSecureComponent.so` (Consumer-Split), `libdgw-tigon-service.so` | nicht untersucht / Rolle namensbasiert | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) hat 97 Methoden: 49 `static native jvidispatch<sig>` (Java ▶ C, das erste Int-/Long-Argument ist ein Selektor; per `RegisterNatives` registriert, Stub-VAs `0x444080..0x44ed20`) und 48 Java-Statics, davon 30 `jnidispatch<sig>`-Upcalls, die per Namen nachgeschlagen werden. `X/0fP` (AndroidRegistration-Callbacks) ist leer; Ergebnisse kommen über `X/NAr` / `X/Mz4`. Die Java-Task-Klasse blockiert auf `CountDownLatch.await(60000 ms)` (`found`).

| JNI-Familie / Selektor (Stub-VA) | Java-Task / Aufrufer | Nativer Request | Tier |
|----------------------------------|----------------------|-----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, Integritätssignal-Klasse | WCR-Manager-Init (`0x4710d8`, `0x451a74`); das PQ-Last-Resort-Prekey-Tripel speichern; native Geräte- / Integritätssignal-Map (`FUN_004579f4`); GPIA-Parametererzeugung (`0x4642d0`) | found |

Ergebnis-Upcalls: `NAr.A00` pre_pn-Log, `A01` Client-Log, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (größter), `A0A` code, `A0B` register (inkl. `coexProducts`), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; Selektor-Rollen 1 und 8-0xb inferiert).

| VA | Name (restauriert) | Funktion | Tier |
|----|--------------------|----------|------|
| `0x451a74` | `WCRManager_create` | lädt Registration-ID, Identity- / Signed-Prekey, Auth-Key | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | String-Tabellen-Host + Pfad; Einreihen in die MCI-Queue; POST mit Body `ENC=<enc>` und `&H=`, wenn Flag-Bit 0 gesetzt ist (Flag 0 für abprop, client_log, pre_pn-Log); Percent-kodierte Joins | found |
| `0x468c18` | `WCREncryptQuery` | ephemeres X25519, ECDH mit dem eingebetteten 32-Byte-Schlüssel, AES-GCM (`0x489f44`), URL-sicheres Base64 | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; Key-Bundle; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | Parser für Status / Login-Typ / Response / Reason / Ban-Felder / Methodennamen / `second_factor_methods` | Status-Menge {`ok`, `sent`, `fail`, `attached`, `verified`}; Login-Typ {`new`, `existing`}; 14 Methodennamen (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); der Reason-Parser hat 49 Werte | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | Fronting-Rewrite von `{PATH}` / `{QS}`; Retry bei HTTP >= 500 / Fehler, Fallback-Host `vx.whatsapp.net`; maximale Versuche und Backoff nicht dekodiert | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | Entschlüsselung der String-Tabelle; X25519-Primitive | found (Name inferred) |

Nur-native Status- und Reason-Vokabeln über die Kotlin-Bridge hinaus: Status `verified`, Methode `captcha`, Gründe `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint`, und Keys `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (eine ICDC-Geräteliste-Form, offenbar für einen nicht referenzierten Pfad; `found` als Mengenzugehörigkeit, Interpretation inferiert).

Verschlüsselte native String-Tabelle: `FUN_00488578(idx)` entschlüsselt den Eintrag `idx` einer Tabelle mit 104 Einträgen (AES-128-ECB über mbedTLS, der Schlüssel liegt neben jedem Eintrag; Obfuskierung, keine Geheimhaltung, `inferred`). Dekodierte Klassen (`found`): die Endpunkt-Pfade (alle 16 Java-Pfade außer `/v2/invite_preview`; `/v2/acverify*` in keinem von beiden), `https://v.whatsapp.net`, `ENC`, `H`; Einträge ohne gefundenen Loader im Dump (Erreichbarkeit `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, drei `reg-e2ee`-Hosts der Meta-Familie; WAM-Telemetrie-Transport (nicht Registrierung); Pfade der Root- / Emulator- / Monkey-Probes; APK-Hash-Probe; Integritätssignal-Keys (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

Die native Signal-Map (`OOO` sel 0x10, `FUN_004579f4`) sammelt Kopien von Google-Signalen (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), Automatisierungs- / Boot-ID, `su`- / Emulator-Probes, Library- und App-Hashes, Hashes geladener Libraries und `em` von WASafe (gesteuert durch WAJ-Config-Booleans). Werte werden nicht interpretiert; welche Keys in `/v2/*`-Requests gelangen, ist `unknown`. GPIA-Request-Attribute: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Native Krypto: gleicher gepinnter Serverschlüssel und gleiches Layout wie 8.1; Curve25519 / XEdDSA über `libcurve25519.so` und mbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`); ML-KEM-1024-Prekey durch `KEMKeyPair.generateNative` (`0x2e6e0c`); OPAQUE-Zustandsautomaten (`WESOpaqueClient*`) in `libwhatsapp.so` / `librust.so`. Für die REST-Aufrufe existiert nativ kein Registrierungs-Noise-Handshake. Library-Befunde: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Oberfläche vor der Registrierung

### 14.1 Oberflächen und Deep Links
| Oberfläche | Läuft wann / Netzwerk | Handle | Tier |
|------------|-----------------------|--------|------|
| Install-Referrer-Parsing | erster Start nach der Play-Installation; keines | `X/JyD` (Business `X/GtI`) | found |
| Deep Links in die Registrierung | Browser- / SMS- / Instagram-Link; keines bis `/v2/exist` | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / Datenschutz | Zustand 0; keines beim Akzeptieren (`tos_version` wird späteren Requests hinzugefügt) | `EULA`, `X/Nlw` | found |
| Telefon-Eingabe und -Validierung | Zustand 1; `/v2/exist` nach der Validierung | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| Pre-chatd-AB-Props | rund um exist, täglich; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Gruppen-Einladungsvorschau | Einladungslink bei frischer Installation; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Consent / Alter | exist oder code liefert den Consent-Zustand; `/v2/consent` + MEX-Alters-Ops | Bridge `A06/A09/A0V`, `dobverification/*` | found |
| Netzwerk-Fallback | HTTP- / Verbindungsfehler; Fronting-Hosts, `g-fallback`, Nutzer-Proxy | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep Links (`found`): App-Links-Alias `com.whatsapp.VerifyOtpDeepLink` für `https://v.whatsapp.com` und `https://b.whatsapp.com` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (6-stelliger Code ▶ Pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (Query `sc`, 10 alphanumerische Zeichen ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (Query `ubc`, 6 Ziffern ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); Proxy-Setup-, Chat-Transfer-Code-, Code-Linking- und Download-Attributions-Links. Install-Referrer-Keys umfassen `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (Backup-Token), Username-Claim-Keys. Weitere Filter: `WhatsAppVpcEntryActivity` (Eltern-Consent), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; Re-Engagement-Receiver `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Details: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Länder-Erkennung und -Validierung: `res/raw/countries.tsv` (243 Zeilen x 24 Spalten; ISO-Code, Vorwahl, MCC-Liste, erlaubte Längen, Trunk-Präfixe, Format-Gruppen, ToS-Regionsspalte `row` / `eu`, genutzt für die Advertising-ID-Entscheidung); Validatoren `X/JRK.A00(cc, number)` (Business `X/GOM`) mit einer In-DEX-libphonenumber-Kopie; Default-Land aus der SIM; Dialog zur Nummernbestätigung vor `/v2/exist` (`found`). EULA: Datenschutz- / Nutzungsbedingungs-Links, Regionstext, Uhrzeit-Check (`EULA/clock-wrong`). Nummernänderung: `ChangeNumberOverview` ▶ `ChangeNumber`, `old_phone_number` bei späteren Aufrufen, Notify-Contacts-Screens, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, Notify-Stanza unknown). Konto löschen: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; Response-Format unknown), Cold-Start-Zustand 6. Forgot PIN: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, Wartezeit aus `wipe_wait`, `/v2/security`-Reset mit `wipe_token`. Build-Ablauf: statisches `Roadblocks/regularExpirationDate` (`X/0A7`) 2027-02-01 Consumer, vom Server gepushtes `software_forced_expiration` überschreibt; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 `w:mex`-Operationen rund um die Registrierung (doc_ids wie im research archive)

Pando-Persisted-Queries über `WaMexCallBuilder`; Schema `whatsapp-android-mex` (www-Operationen: `whatsapp-android-www`); doc_ids sind die Werte des Android-Katalogs für 2.27.2.2 (`found`, gegen den 2.26.49.6-Katalog geprüft). Mit "(source)" markierte Variablen stammen nur aus einer Drittanbieter-Client-Quelle; verschachtelte Response-Felder sind `unknown`; nichts ist `tested`. Mutationen behielten ihre doc_id von älteren Quellwerten bis 2.27.2.2; Queries rotierten. Vollständiger Katalog und Rotationshistorie: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Operation | doc_id (2.27.2.2) | Variablen / Response-Root | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | keine; `xwa2_has_password` (Quellwert `25379221318423478` veraltet) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | keine; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 eines lokalen Strings), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | keine; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (ältere Quellwerte veraltet) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (plus `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); Aufrufstelle `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (Legacy-Namen fehlen im smali: inferiert) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; keine (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | unknown (nur die letzte hat eine Aufrufstelle) | found (1 von 3) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | keine (NTA-Berechtigungsfelder) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | keine / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (ACS-Token-Familie) | found |
| `WWWTriggerAcountRecovery` (die Schreibweise ist die von WhatsApp) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (App, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) Abschnitt 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; Aufrufstelle `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown; neu in 2.27.2.2 (fehlt im 49.6-Katalog), smali-String in `X/5OF`; Registrierungsbezug aus dem Namen inferiert | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | unknown | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | Einladungscode aus dem Referrer | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + SIM-Slot-Telemetrie (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lids); `platform`, `release_channel`, `url`; keine (kein Verweis aus Registrierungsklassen) | found |

IDs, die nur in der Drittanbieter-Quelle stehen (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`), tauchen in keinem First-Party-Katalog und nicht in 2.27.2.2 auf; dieselbe Quelle hartcodiert für `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` andere IDs als die Android-Werte `29166244983007672`, `29369474772663779`, `29124469490552615` (pro Build ein dritter, eigener Wert, die Erklärung "WA Web vs. Android" ist also nicht gestützt). `CreateEnforcementAppeal` und Kontakt-Operationen (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Änderungen gegenüber 2.26.36.1 / 2.26.49.6
| # | Delta | Richtung | Tier |
|---|-------|----------|------|
| 1 | 16 `/v2/*`-Pfade + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` fehlen (auch in 49.6); die Account-Defence-Bestätigung läuft über `/v2/device_logout_send` / `_fetch`; `reg_onboard_abprop` ist der AB-Prefetch (war falsch zugeordnet); `/v2/wfs` und `/v2/invite_preview` vorhanden (`invite_preview` in 49.6 hinzugekommen) | korrigiert | found |
| 2 | Body `ENC=` (+ `&H=` + `Authorization`); Policy-Map pro Endpunkt `NJz` / `NfT`; Kotlin-Retry-Client mit Fronting-Strategien und quadratischem Backoff (36.1 sagte "exponentiell") | neue Dokumentation | found |
| 3 | Key-Bundle bei jedem Bridge-Request außer `pre_pn_client_log` (36.1: nur register); `e_pq_last_resort_{id,val,sig}` nur, wenn alle drei vorhanden sind (in 49.6 hinzugekommen); `e_keytype` `{5}` erneut gelesen | korrigiert | found |
| 4 | `token`-Passwort-Eingabe = Paketname + gebündelte Ressource (36.1: nur Ressource) | korrigiert | found |
| 5 | `expid` = persistiertes `perf_device_id` (36.1: zufällig pro Request); `fdid` = zufällige UUID `phoneid_id`; `fid` = `phoneyid_id\|ts` | korrigiert | found |
| 6 | Response-`type`: `new` / `existing`; `login` statt `new_jid`; Status `verified` nur im nativen Parser | korrigiert | found |
| 8 | Neue Params seit der Baseline: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, SIM- / Gerätetelemetrie-Block, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | neu | found |
| 9 | UI-Paket unter `app/`, `verification/`, `core/`, `ui/task/` umstrukturiert (`com.whatsapp.registration.ui.task`, Klartextnamen; 36.1: `p152ui/task`); neu `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, Passkey- / Passwort- / QP-Upsell-Klassen | strukturell | found |
| 10 | Die Methodenwahl ist servergesteuert (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); 15+ Tokens vs. sms / voice / flash / wa_old | erweitert | found |
| 11 | Bridge-Buchstaben gegenüber 36.1 umsortiert; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` fehlen | veraltete 36.1-Tabelle | found |
| 12 | LID-Lifecycle (`RegistrationManager/lid-lifecycle/*`): `login` und `lid` sind nach register beide erforderlich; der chatd-Username kann die LID sein | neu | found |
| 13 | Die Noise-12-Muster-Tabelle ist unverändert; Prolog `57 41 06 03` in `X/1jx.A04` gelesen (frühere research archive-Quellen widersprachen sich bei `[5,2]` vs. `[5,3]`); Edge-Header `45 44 00 01` | geklärt | found |
| 15 | Neue `w:mex`-Op `GetAccountEmailStateQuery`; von den doc_ids im Registrierungsbereich rotierte nur `SuggestedContactsV2` erneut | neu | found |
| 16 | Business 2.27.2.2 für Bridge, Key-Bundle, Push-Strings und Verhalten gelesen (Abschnitt 12); statischer Build-Ablauf 2027-02-01 | neu | found |

Hosts unverändert (`v.whatsapp.net`); frühere Bäume 2.20 / 2.23 hielten vollständige XOR-URLs von 4 Endpunkten, 2.24+ Basis + relative Pfade, 2.25 ergänzte `rupload.facebook.com` (Historie). Klassenzahlen des Registrierungspakets: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Klassen-ID-Map über Builds (per Handle): Endpunkt-Tabelle `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); Key-Bundle-Helfer `X/NrP` / `X/LVl` / `C40430HnC`; Noise-Tabelle `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); URL-Tabelle `X/0qC` (`X/0pz`); DNS-Map `X/WCo`; Token `X/NVz` (`X/Ftd`); Ablauf `X/0A7` (`X/09v`). Versionshistorie über Builds hinweg: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Unbekanntes und offene Fragen
| # | Punkt | Warum unknown |
|---|-------|---------------|
| U1 | Serververhalten jedes Endpunkts: Pflicht- vs. optionale Params, Wirkung einer Auslassung, Status- / Reason-Semantik über die Client-Strings hinaus, Rate-Limit-Werte, Wartezeit-Leitern, Limits; serverseitige Nutzung von `H`, `Authorization`, `token`, `gpia`, `cert`, Key-Bundle, Telemetriefeldern; Akzeptanz des Klartext-Query-Fallbacks nach einer ENC-Exception | nichts gesendet, kein Mitschnitt |
| U2 | Live-Werte und Defaults der AB- / Config-IDs `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` (daher ob Kotlin oder WAMSYS der Produktions-Default ist, und die `H`-Signatur / der Schlüsselalgorithmus zur Laufzeit); Namen der AB-IDs 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644; ob `0x63dd` ein Flag oder zwei ist | zur Laufzeit ausgeliefert / kein Katalogeintrag |
| U3 | Ob Tigon das Pin-Set für den Registrierungs-POST erzwingt; ob der POST `v.whatsapp.net` über `X/1TI` + `X/WCo`-Fallback-IPs auflöst; Tigon-Request-Timeout; ob `WAUserAgentInterceptor` den UA umschreibt; Verhalten bei doppelten Headern; native WAMSYS-Retry-Policy | nativer Stack, nicht dekodiert |
| U4 | Zweites Flag, das `/v2/security` vs. Verifizierung via register wählt (neben AB `0x6667`); Paarnamen, die `O52.A0n` (challenge) und `O52.A0s` (Zweitfaktor) hinzufügen | Argumente nicht verfolgt |
| U5 | Keys der nativen Extras-Map (`jvidispatchOOO` sel 0x10) und welche in `/v2/*` gelangen; Selektoren 7 / 0xa; Erreichbarkeit der nur nativen `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, `reg-e2ee*`-Hosts | `RegisterNatives`-Dispatch, kein Loader im Dump |
| U6 | Layout der Ausgabe von `WAJIntegrityCreateEncryptedStringUsingKey`; von `libwasafe.so` geprobte Namen; Statuscodes `0x564d01..0a`; Umwandlung `gpia`-Token-zu-Param; AAD des nativen AES-GCM-Aufrufs; ML-KEM-Schlüsselerzeugungs-Entropie in JNI; Serialisierung des signierten `e_pq_last_resort_val` | obfuskiert / nicht gelesen |
| U7 | Cipher des Passwort-Umschlags `O52.A0L`, der 2FA-PIN-Speicherung (`18c.A02`); Quellklasse von `foa_backup_token`; Format von `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid`; Blob-Struktur von `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | Teillesungen, opak oder UI-gesetzt |
| U8 | Zustandsnamen von 6 (Setter), 16, 27, 28, 30, 35, 48; Setter von 55; Status-2-Zweig von `Mxp.A4r`; Reason-Mapping auf exist-Status 23 vs. 25; Semantik von `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type`; Reihenfolge von `second_factor_methods`; wie `reset_method` gewählt wird | keine eindeutige Evidenz, unbeschriftete Ints / Arrays |
| U9 | Ob der `verify_pn`-IQ in Produktion aktiv ist (Gate `useEmailPNOtpIq`); Form von `SetAuthkeyIq`; Change-Number-Notify-Stanza; Response von delete-account `remove`; genaue URL-Form von `wsu`- / Download-Links | Gate nicht aufgelöst, nicht extrahiert |
| U10 | Ob `/v2/acverify*` dieselben Aufrufe unter anderen Namen waren; `possible_migration` (kein Exakt-String in 2.27.2.2); `RegAccountTransferRequestCodeMutation` (nicht gefunden); Rolle von `/v2/invite_preview` über die Vorschau hinaus; ob der Nutzer-Proxy für `/v2/*`-HTTP gilt; ob irgendein Registrierungs-Relay-Pfad existiert | kein älteres Java, nur Abwesenheit |
| U11 | Bedeutung von `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`; Auflösung von "PAA" und "UNKU"; Silent-Auth-Mechanik (TS.43, Cellular Binding, Timeouts); Neustart-Limit des SMS Retriever; Poll-Limit des Account-Transfers; ob 2.27.2.2 eine Methode über 7.1 hinaus ergänzt hat; ob `enc_*`-Push-Felder das OTP wrappen | nur Literale / nicht erneut gelesen |
| U12 | Flash-Code = nachlaufende Ziffern der Anrufernummer und seine Länge; was `type=1` (`WA_TWO_FA_CONTACT_POINT`, entfernt `cc` / `in` aus code und register) adressiert; Variablen, Response und Registrierungsbezug von `GetAccountEmailStateQuery`; Variablen und verschachtelte Response-Felder aller mex-Operationen (Argo-typisiert) | nur Struktur / nicht extrahiert |
| U13 | Business-Serververhalten und `ClientPayload`-Unterschiede; natives `libwhatsapp.so`-WCR-Verhalten auf einem aktuellen Android-Build; Layout der Primary-Signal-DB in 2.27.2.2 | nur statischer Diff |

Gelöste Restkonflikte zwischen research archive-Angle-Dateien: Default des Attestierungs-Alias (die Config-Default-Map und der dynamische Alias-Builder halten verschiedene Werte, siehe 8.2); Herkunft von `fdid` (zufällige UUID, `X/1d3`); Noise-Prolog (gefunden in `X/1jx.A04`); `_gp` (in Java abwesend, in der nativen String-Tabelle vorhanden); `0x60bb` (Config-Bool, der zusammen mit `0x60ba` in `O52.A0h` einfließt); die Silent-Auth-Timeouts nutzen die Tigon-Konstanten `0x3a98` / `0x7530` wieder (Rolle von `0x1388` unknown). Für ein `tested`-Upgrade wäre ein Live-Mitschnitt-Vergleich von ENC-Layout, Noise-Ablauf und `token` nötig.

---

## 17. Hinweise und Grenzen

Nur statische Analyse. Es wurde kein Verkehr mitgeschnitten oder abgefangen; Details der Request-Serialisierung, Serverschwellen und das Erfolgsverhalten sind nicht beobachtet. Dieser Report beschreibt die Form des Registrierungsprotokolls zu Dokumentations- und Verteidigungszwecken. Er enthält kein Verfahren, Verifizierung, Rate-Limits, Bans oder Attestierung zu umgehen, und lässt bewusst die Rezeptkonstanten von `token`, Schlüsselmaterial, Server-Public-Keys, Keystore-Aliase und Zugangsdaten weg. Eigene 2.27.2.2-Prüfungen decken Endpunkt-Tabelle, Key-Bundle, 46 Reason-Strings, Response-Keys pro Bridge-Parser, Push-Strings, Native-Dumps, Business-Präsenz und mex-doc_ids ab; alles andere trägt sein älteres Versions-Tag.

Wichtige Abgrenzungen:

| Nicht verwechseln | Mit | Unterschied |
|-------------------|-----|-------------|
| Dieser Report (`/v2/*`-HTTPS) | Companion-Pairing | Companion-Geräte verbinden sich mit einer Null-JID und Pairing-Daten mit chatd; kein OTP |
| `/v2/*`-Registrierung | `w:mex`-Kontooperationen | anderer Transport und andere IDs; das mex-Set ist die Kontoverwaltung rund um die Registrierung |
| `login` / `lid` in Responses | `ent_*`-Felder | `login` ist die Telefonnummern-JID; `ent_access_token` / `ent_canonical_fbid` gehören zum kanonischen Meta-User |
| `security_code` (Registration-Lock-PIN) | `code` (OTP) | beide werden an `/v2/register` gepostet; die PIN ist die zweite Runde |
| Request-Param `token` | `gpia` | `token` ist ein Build-Nachweis; `gpia` ist ein Play-Integrity-Token, gesteuert durch AB `0xea9` |
| `H` + `Authorization` | `token` | hardwaregestützte Request-Signatur und Kette vs. HMAC pro Build |
| Account-Defence-Gerätebestätigung | Account-Recovery (`WWWTriggerAcountRecovery`) | die erste verlegt eine Nummer auf ein neues Telefon, die zweite erstellt kanonische Meta-Zugangsdaten neu |
| `authkey` | `e_ident` | `authkey` ist der chatd-Noise-Static-Key, `e_ident` der Signal-Identity-Key |
| Nur-native Strings `/v2/captcha_verify`, `/3p/interop_*` | die 16-Pfad-Java-Tabelle | nur in der verschlüsselten nativen String-Tabelle vorhanden; Erreichbarkeit unknown |
