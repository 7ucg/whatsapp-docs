<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp Registrierung — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Telefonnummer-Registrierung des Android-Primärclients über die `/v2/*` HTTPS-API (Endpunkt-Tabelle, Request- und Response-Felder pro Endpunkt, OTP-Zustellmethoden und Methodenauswahl, Fehlergründe, Warte- und Retry-Felder, gesendete Geräte- und Integritätswerte, Signal-Key-Bundle), Registrierungs-Noise-Handshake-Muster, Push-basierte Code-Zustellung, Zweitfaktor beim Kontoumzug (`wa_old`), Consent- und Altersschranke, Post-Register-Bootstrap und die w:mex-Operationen im Registrierungsbereich mit 2.27.2.2-doc_ids

---

## 1. Überblick

Die Registrierung eines Primärtelefons ist ein HTTPS-Request/Response-Protokoll zu `v.whatsapp.net`, kein XMPP/chatd-Austausch. Der Client postet pro Schritt einen Parametersatz, der Server antwortet mit JSON mit `status` und `reason`. Erst nachdem `/v2/register` `status=ok` liefert, öffnet der Client die chatd-Noise-Verbindung zu `g.whatsapp.net` (Abschnitt 12). Alles Folgende ist statische Analyse (smali-String-Prüfungen, Research archive-Evidenz); nichts wurde auf der Leitung beobachtet.

| Teil | Was | Wo dokumentiert |
|------|-----|-----------------|
| `/v2/*` REST-API | 16 Endpunkte in der 2.27.2.2-Tabelle (Abschnitt 2) | dieser Report |
| OTP-Methoden | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, per Push zugestellter Code (Abschnitt 4) | dieser Report |
| Zweitfaktor, 2FA-PIN, Passwort, Forgot-PIN-Wipe | gleiche Endpunkte, Grund `security_code` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) Abschnitte 3-5 |
| Attestierungswerte (`gpia`, `regtime_ka`, Key Attestation) | zusätzliche Request-Parameter | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Ban-/Appeal-Payloads in Responses | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Relay-Anbieter und Retry-Strategien für `v.whatsapp.net` | Cloud-Function-Relay, Backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) Abschnitt 7 |
| Screens vor der Registrierung, Deep Links, vor dem Login gesendete IDs | kontolose Oberfläche | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Noise-Handshake-Varianten (XX / IK / ML-KEM-512) | chatd-Transport | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Companion-Registrierung (verknüpftes Gerät) | anderer Pfad, kein `/v2/*`-OTP | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| w:mex-Operationen im Registrierungsbereich (Passwörter, Passkeys, Upsells, Alter, ACS-Token) | Abschnitt 14 | dieser Report, IDs auch in [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

Obfuskierte IDs rotieren pro Build und tragen ein Versions-Tag. In 2.27.2.2 per String neu aufgelöste Halter: Endpunkt-Tabelle `X/Now` (`smali_classes12`), Registrierungs-HTTP-Manager `X/O52`, Key-Bundle-Helfer `X/NrP`, Bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (unobfuskierter Name, 14482 smali-Zeilen Consumer, 14475 Business). Der Report [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nennt die 2.26.41.6-Halter (`K49`, `AbstractC45307Jps`).

| Tier | Bedeutung hier |
|------|----------------|
| `found` | String oder Verdrahtung im 2.27.2.2-smali gelesen, oder in Research archive-Evidenz mit der angegebenen Version |
| `inferred` | aus Namen oder Code-Form abgeleitet, nicht als Wert gelesen |
| `unknown` | statisch nicht auflösbar, oder nicht neu gelesen |

Evidenzbasis: Research archive `Protocols/mobile-registration/` (Recherche bei 2.26.36.1, am 2026-12-10 gegen 2.26.49.6 und am 2026-12-30 gegen 2.27.2.2 erneut verifiziert) plus eigene 2.27.2.2-Prüfungen von Endpunkt-Tabelle, Key-Bundle-Strings, Reason-Strings, Response-Key-Lesungen pro Parser, Push-Strings und Business-Präsenz. Nichts ist gegen einen Live-Server `tested`.

---

## 2. Transport, Hosts und Endpunkt-Tabelle

### 2.1 Hosts

| Host | Verwendung | Tier |
|------|------------|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (Literal in `smali_classes15/X/WCo`, `X/WuY` und in `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | Noise-Gateway (chatd nach der Registrierung) | found (`smali/X/1UD` mit der DNS-Map `e1`..`e16.whatsapp.net`, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | Google-Push-Registrierung für per Push zugestellte Codes | inferred (Drittanbieter-Client; Play-Services-Code, nicht in der APK) |

Beide WhatsApp-Hosts stehen in den Pinned-Host-Listen von 2.26.36.1 (dort `found`; in 2.27.2.2 nicht neu gelesen).

### 2.2 Request-Umschlag

| Punkt | Wert | Tier |
|-------|------|------|
| Methode | POST, Parameter als `name=value`-Paare | inferred (genaue Serialisierung nicht mitgeschnitten) |
| Body-Schutz | der kodierte Parameterstring wird an einen im Client mitgelieferten Server-Public-Key versiegelt (ephemeres X25519 + AES-256-GCM, Body `ENC=<base64url>`); das Literal `ENC` steht in der 2.27.2.2-Endpunktklasse `X/Now`, die Konstruktion stammt aus einem funktionierenden Drittanbieter-Client | Literal found; Konstruktion `inferred` (Drittanbieter-Client), nicht neu gelesen |
| Byte-Parameter | `authkey`, `e_*`: Base64 URL-safe, ohne Padding; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: Percent-Encoding; `expid`: UUID als 16 Bytes Big-Endian, dann Base64url | found (2.26.36.1-Builder `C40638HrQ`), nicht neu gelesen |
| Stack-Auswahl | Kotlin-Bridge vs. nativer `wamsys`-Client, gewählt über Config 24762 / Flag 24763 | found (2.26.41.6, siehe [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Retry | `RetryingHttpClient`: höchstens 4 Versuche, Strategien `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, siehe [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Endpunkt-Tabelle (XOR 0x12 dekodiert, 2.27.2.2)

Die Pfade liegen als mit `0x12` XOR-verknüpfte Strings vor und werden zur Laufzeit dekodiert (`found`; gleiches Schema wie 2.26.36.1 `AbstractC40286Hkc`, 2.26.49.6 `X/LSC`). Die 2.27.2.2-Klasse `X/Now` dekodiert zu genau 16 Pfaden plus dem Literal `ENC`:

| Pfad | Bridge-Methode (obfuskierter Name 2.27.2.2) | Rolle | Tier |
|------|---------------------------------------------|-------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | Kontozustand der Nummer, zulässige Methoden, Wartezeiten, Zweitfaktor-Methoden | found |
| `/v2/code` | `generateAuthCode` (`A08`) | OTP für eine `method` anfordern | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | Code (und `security_code`) plus Key-Bundle einreichen | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | Legacy-2FA-PIN-Pfad (Flag 26215 aus) | found (2.26.41.6-Gate) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | zusätzliche Challenge-Runde | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), Parser `A0V` | Consent- und Altersschranke | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | Auto-Konfiguration (stille Verifizierung) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | Verifier-Schritt von autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | Passkey-Assertion-Login | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | Meta-SSO-("WFS")-Auth | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | AB-Props vor chatd (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | Altgerät-Bestätigung bei einem Kontoumzug (Abschnitt 13) | found für Pfade und Methoden-Tags; welchen Pfad welche Methode aufruft: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | Funnel-Telemetrie, die Pre-Number-Variante sendet nur die Phone-ID | found |
| `/v2/invite_preview` | keiner Bridge-Methode zugeordnet | neu in 2.26.49.6 | found (Pfad); Rolle unknown |
| `/v2/acverify_request`, `/v2/acverify` | keine | in der 2.26.36.1-Tabelle gelistet; in 2.26.49.6 und 2.27.2.2 weder als Klartext- noch als XOR-String vorhanden | entfernt oder neu adressiert, unknown |

Die Bridge-Methodenbuchstaben änderten sich zwischen Builds (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). Die Log-Tags `KotlinRegistrationBridge/<name>` sind der stabile Anker.

---

## 3. Flow und Zustandsautomat

| # | Schritt | Endpunkt | Evidenz |
|---|---------|----------|---------|
| 1 | EULA akzeptiert, Telefonnummer eingegeben (`RegisterPhone`: `cc`, `in`) | keiner | found (Pref `master_tos_accepted` in 2.26.36.1) |
| 2 | AB-Props vor chatd geholt (`ab_key`, `ab_hash`; Response auch `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Kontozustand und Methoden-Eignung für die Nummer | `/v2/exist` | found |
| 4 | Optionale Abkürzungen: Passkey-Login, wenn `passkey_auth_challenge` vorhanden ist; stille Verifizierung über `/v2/autoconf` | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | Nutzer oder Server wählt eine `method`; Code angefordert | `/v2/code` | found |
| 6 | Verzweigungen: `/v2/challenge`, `/v2/consent`, Gerätebestätigung (Abschnitt 13) | siehe 2.3 | found |
| 7 | Code eingereicht; bei einem Konto mit Zweitfaktor `reason=security_code` und ein zweites `/v2/register` mit `security_code` | `/v2/register` | found (2.26.41.6 für die zweite Runde) |
| 8 | `status=ok`: `login`, `lid`, `edge_routing_info`, ... geparst; chatd-Noise-Verbindung öffnet sich | `/v2/register` dann `g.whatsapp.net` | found / inferred (Abschnitt 12) |

Ein bestehendes Konto ist keine eigene API: dieselben Aufrufe `exist` / `code` / `register` bedienen es, mit zusätzlichen Response-Feldern (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; siehe [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). Die Reihenfolge der Schritte 4-6 ist aus Parser-Menge und Screens `inferred`; der Server entscheidet, welcher Zweig gilt.

Screen-Reihenfolge (aus Klassennamen abgeleitet, für die Klassen `found`): Tablet-Intro (`RegTabletIntroActivity`) > EULA > Telefon-Eingabe (`RegisterPhone`) > Verifizierung (`VerifyPhoneNumber` / Flash-Call- / E-Mail-Screens) > 2FA-Methoden-Sheet (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > Name und Foto (`RegisterName`) > Berechtigungs-Primer > Upsells. Das Ändern einer bestehenden Nummer nutzt `ChangeNumber` / `ChangeNumberNotifyContacts` in derselben Paketfamilie (2.26.36.1, `found`).

---

## 4. OTP-Methoden und Methodenauswahl

### 4.1 `method`-Werte

| `method` | Zustellung | Client-Klassen (2.27.2.2, sofern nicht anders getaggt) | Tier |
|----------|------------|--------------------------------------------------------|------|
| `sms` | Textnachricht mit Code; Auto-Auslesen per Play SMS Retriever | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exportiert, GMS-`SEND`-Berechtigung), Alarm `RegRetryVerificationReceiver` | found |
| `voice` | Sprachanruf, der den Code vorliest; reCAPTCHA-Handler auf diesem Pfad | `recaptcha/VoipRecaptchaClientHandler` (in 2.27.2.2 vorhanden) | found; reCAPTCHA-Rolle `inferred` aus dem Klassennamen (2.26.36.1-Map) |
| `flash` | Flash-Call: ein eingehender Anruf, dessen Anrufernummer den Code trägt (`cli_*`-Felder) | `app/flashcall/*`; Berechtigungen `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` im Manifest | found; Caller-ID-Mechanismus `inferred` |
| `wa_old` | Code wird innerhalb des bestehenden WhatsApp der Nummer auf dem alten Telefon zugestellt | Felder `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (Felder) |
| `email_otp` | Code an die Wiederherstellungs-E-Mail, auch über Link `v.whatsapp.com/<code>` oder `whatsapp://r?c=<code>` | `verification/email`, Felder `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; Link-Behandlung in [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | Nutzer sendet eine SMS an eine vom Server genannte Nummer (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; Felder `send_sms_eligible`, `send_sms_wait` | found; Richtung (Nutzer an WhatsApp) `inferred` aus dem Klassennamen `SendSmsToWa` |
| `silent_auth` | trägerseitige stille Verifizierung, keine Nutzereingabe | `verification/silentauth/VerifySilentAuthUseCase` (String `ipification` vorhanden); Felder `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (Strings); TS.43-Digital-Credential- und Cellular-Binding-Mechanik aus der 2.26.36.1-Map, in 2.27.2.2 nicht neu gelesen |
| `passkey` | FIDO2-Assertion an `/v2/passkey_auth` | `verification/passkey`; `passkey_auth_challenge`, `passkey_credential` in `exist`- / `code`-Responses; `credential_create`, `cred_token` in der Passkey-Response | found |
| `password` | Konto-Passwort-Umschlag an der Code-Position | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | dort found |
| push-delivered | OTP kommt als stiller Push an, nicht in einer HTTP-Response (Abschnitt 11) | `GcmListenerService`, `push_token`, `push_code` | found (Android-Seite) |

Die Wertemenge `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` ist die 2.26.41.6-Liste des Server-gesteuerten Sheets (`RequestServerDrivenOtpCodeBottomSheetFragment`); in 2.27.2.2 nicht neu gelesen (`unknown`, ob eine Methode hinzukam). `second_factor_methods` führt zusätzlich `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Wer wählt die Methode

| Mechanismus | Detail | Tier |
|-------------|--------|------|
| Server-Eignung | `/v2/exist` liefert pro Methode `*_eligible`-, `*_wait`-, `*_length`-Felder (Abschnitt 8); der Client bietet nur zulässige Methoden an | found (Feldnamen); Gating-Logik `inferred` |
| Server-Reihenfolge | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (Response von `exist` / `code`) | found (Keys); UI-Nutzung `inferred` |
| Server-gesteuertes Sheet | `RequestServerDrivenOtpCodeBottomSheetFragment` rendert die Liste des Servers | found (2.26.36.1 / 2.26.41.6) |
| Vom Server erzwungener nächster Schritt | `next_method`, `next_method_required` (Code- und Register-Responses); Grund `next_method` | found (Keys) |
| Client-Fallbacks | nach einem Fehlschlag bietet der Client eine andere Methode an; `flash_disabled`, `sms_required` steuern das | `inferred` aus Gründen |
| Stille Pfade vor jeder Nutzerwahl | `autoconf`, `passkey_auth` | found |

Client-Request-Felder, die die Methodenwahl prägen: `method`, `context`, `token` (aus einer vorherigen Response), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (Literal in `X/O52`), `education_screen_displayed` (Literal in `RequestCodeRepository`), beide 2.27.2.2.

---

## 5. Request-Felder

Literale in `KotlinRegistrationBridge` und `X/O52` in 2.27.2.2 (`found`). Welcher Request welches Feld trägt, wurde nicht für alle pro Endpunkt neu nachverfolgt; die Endpunkt-Spalte nennt nur, was das Research archive nachverfolgt hat (2.26.36.1 / 2.26.41.6).

| Gruppe | Felder | Hinweise |
|--------|--------|----------|
| Nummer und Locale | `cc`, `in`, `lg`, `lc` | Ländervorwahl, nationale Nummer, Sprache, Land; `lg`/`lc` aus `Locale` (2.26.36.1) |
| Geräteidentität | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` und `backup_token` sind persistierte Zufallsbytes; `expid` ist eine UUID; `fdid` eine Geräte-Fingerprint-UUID (2.26.36.1, Erzeugungsstelle von `fdid` unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` ist zugleich ein Build-Nachweis (Abschnitt 6) |
| Zweitfaktor | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | siehe [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash-Call | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | gesendet auf `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` steht auch in `X/O52` |
| Consent und Alter | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | Abschnitt 9 |
| Telemetrie | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | Funnel-Logs und Attribution |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | SMB- und Co-Existence-Flows; Semantik `inferred` aus Namen |
| Web / Einladung | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | Literale in `X/O52`; Flows nicht nachverfolgt |

Ein 2.26.36.1-Inventar zählt 43 Parameter, die an den Request-Builder gehen, plus den Telefonie-Satz als Map. Der Minimalsatz pro Endpunkt ist `unknown` (braucht einen Mitschnitt).

---

## 6. Gesendete Geräte- und Integritätswerte

| Wert | Param | Quelle | Tier |
|------|-------|--------|------|
| Phone-ID | `fdid` (und Pref `phoneid_id`) | UUID, erster Start | found (2.26.36.1) |
| Geräte-Registrierungsidentität | `id` | Block-Store-Wert `perf_device_id`, Fallback lokale `backup_token`-Datei | found (2.26.36.1) |
| Wiederherstellungs-Link | `backup_token`, `foa_backup_token` | zufälliges Token, im Ruhezustand verschlüsselt gespeichert (Dateien `backup_token` / `backup_token_v2`); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` melden Fehler | found (Literale); Erzeugung 2.26.36.1 |
| Werbe-ID | `advertising_id` | Google Advertising ID | found |
| Telefonie | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (MCC/MNC per Regex auf dem Operator-String, 2.26.36.1) | found (Literale in `X/O52`); Nutzung pro Endpunkt unknown |
| Gerätezustand | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | Systemeigenschaften und Installationsquelle | found (Literale); Bedeutung `inferred` aus Namen |
| Berechtigungszustand | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | Laufzeit-Berechtigungsprüfungen | found (Literale) |
| Client-Herkunftsnachweis | `token` | MAC über das App-Signaturzertifikat, den `classes.dex`-Digest und die Telefonnummer, geschlüsselt aus einer in der APK gebündelten Ressource; build-spezifisch | found (2.26.36.1 `C40419Hmz`), in 2.27.2.2 nicht neu gelesen: `unknown`, ob unverändert |
| Play Integrity | `gpia` | Standard-Integrity-Token, gesteuert durch ab-prop **3753** (Default `false`), Cloud-Projekt `293955441834` | found, siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; Server-Durchsetzung unknown |
| Key Attestation | `regtime_ka` (Job-Tag in `X/O52`) | Keystore-Attestierung mit statischem Alias, an nativen Code übergeben | found (Tag); Konsument unknown, siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | reCAPTCHA-Enterprise-Ergebnis, falls vorhanden | found (Literal auch in `BanAppealExistRequester`) |
| SIM-Bindung | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | `SIMBIND`-Log-Tag in `performSameDeviceCheck`; `sim_check` aus der AB-Prop-Response gelesen; `CheckIfReinstalledTask` | found (Literale); Mechanismus `inferred` |
| AB-Zustand | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Noise-Static-Key | `authkey` | öffentlicher Noise-Static-Key des Clients für chatd, bindet die Registrierung an die später genutzte Noise-Identität | found (2.26.36.1); öffentliche Hälfte `inferred` |
| Signal-Bundle | `e_*` | Abschnitt 7 | found |
| Fraud / Neuinstallation | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | Literale in `X/O52` | found; Bedeutung `unknown` |

Welche davon der Server gewichtet, ablehnt oder nur loggt, ist `unknown`. Dieser Report beschreibt nicht, wie man einen davon erzeugt oder verändert.

---

## 7. Signal-Registrierungs-Key-Bundle

An `/v2/register` angehängt vom Helfer `X/NrP` (2.27.2.2; `X/LVl` in 2.26.49.6, `C40430HnC` in 2.26.36.1). Alle Werte sind öffentliches Material plus eine Signatur; es wird kein privater Schlüssel hochgeladen.

| Param | Inhalt | Tier |
|-------|--------|------|
| `authkey` | öffentlicher Noise-Static-Key für chatd (AuthKeyStore, `client_static_keypair` in `keystore.xml`) | found; öffentliche Hälfte `inferred` |
| `e_ident` | libsignal-Identity-Public-Key, Curve25519, 32 Bytes | found |
| `e_keytype` | Kurventyp, Wert `{5}` (Curve25519) | found 2.26.36.1; in 2.27.2.2 nicht neu gelesen |
| `e_regid` | Registrierungs-ID, 4 Bytes | found |
| `e_skey_id` | Signed-Prekey-ID, 3 Bytes | found (Breite 2.26.36.1) |
| `e_skey_val` | Signed-Prekey öffentlich, 32 Bytes | found |
| `e_skey_sig` | Signatur des Signed Prekeys (XEdDSA, 64 Bytes); Null-Check-Meldung `signedPreKey signature is null` | found (Meldung in `X/NrP`); Algorithmus `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | Post-Quantum-Last-Resort-Prekey-ID, öffentlich, Signatur | found (neu in 2.26.49.6, in `X/NrP` 2.27.2.2 vorhanden); Semantik `inferred` |

Lokale Speicherung desselben Materials: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), siehe [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Responses pro Endpunkt (2.27.2.2)

Keys, die in jedem Bridge-Parser aus dem JSON-Ergebnis gelesen werden (`JSONObject.opt*` mit Literal-Key, `found`). Typen und Einheiten wurden nicht tabelliert; die Bedeutung ist aus dem Key-Namen `inferred`, sofern nicht anders vermerkt. Alle Parser teilen sich `status` und `reason`.

| Endpunkt (Parser, 2.27.2.2-Buchstabe) | Gelesene Keys |
|---------------------------------------|---------------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; waits `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; lengths `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; eligibility `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; ban and upgrade: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; waits `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (challenge media); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; ban and upgrade keys as above |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; ban and upgrade keys |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, ban and upgrade keys |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| Gerätebestätigung (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

In Code und Research archive gesehene Status-Werte: `ok`, `fail`, `sent`, `verified`. `new_jid` (in älterem Research archive-Text genannt) hat in den Registrierungsklassen in 2.26.49.6 oder 2.27.2.2 keinen Treffer; nicht als Registrierungs-Response-Key behandeln.

---

## 9. Consent, Altersschranke und Ban-Payloads

| Punkt | Detail | Tier |
|-------|--------|------|
| Consent-Schranke | `/v2/consent`; Parser `A0V` liest `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; der Request trägt `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` | found (Keys); Semantik `inferred` |
| Alters-Gründe im `/v2/register`-Enum | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (alle im 2.27.2.2-smali vorhanden) |
| Felder für Eltern-verknüpfte Konten | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; Screen `RegisterAsDependentActivity` (2.26.36.1) | found (Keys); Ausschreibung von "PAA" unknown |
| Age-mex-Operationen | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (Abschnitt 14) | found |
| Ban / Block in Registrierungs-Responses | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; Block-Screen `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; Zustandsautomat in [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

Teen-seitiger und Sponsor-seitiger Consent nach der Registrierung: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Fehlergründe, Wartefelder und Rate Limits

### 10.1 `/v2/register`-Reason-Enum (46 Werte)

Enum in 2.26.36.1 (`HJR`, 46 Werte, `found`). In 2.27.2.2 kommt jeder der 46 Strings im Registrierungs-smali vor (`found`; `old_platform`, `code_checkpoint`, `consent_*`-Varianten und `challenge_email_start` jeweils in einer Klasse). Die Bedeutungen sind aus Namen `inferred`; die Reaktionen des Clients (Screen, Retry) wurden nur für die in Abschnitt 3.5 von [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) markierten Zeilen abgebildet.

| Gruppe | Gründe |
|--------|--------|
| Code-Eingabe | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Raten- und Sendelimits | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Routing und Provider | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Methodensteuerung | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| Zweitfaktor und Kontoumzug | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Richtlinie und Zulässigkeit | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Consent und Alter | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Gefundene Rate-Limit- und Warte-Signale

Schwellwerte, Fenster und Accounting des Servers pro Nummer oder Gerät sind `unknown`. Was der Client empfängt und speichert:

| Signal | Wo | Bedeutung (aus Namen abgeleitet) | Tier |
|--------|----|----------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, Gerätebestätigung | Zeit bis zum nächsten Versuch | found (Key); Einheit unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | Cooldown pro Kanal vor dem nächsten Request | found (Keys); Einheit unknown |
| `guess_wait` | `register`, `security` | Cooldown nach falschen Eingaben (Gründe `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | Polling-Intervall und Benachrichtigungsverzögerung für ausstehende Schritte (Gerätebestätigung, stille Pfade) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | Forgot-PIN-Cooldown; der Client bildet ihn auf vier Zustände ab, siehe [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | erwartete Code-Länge | found |
| Client-Retry | `RetryingHttpClient`, Backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` ms, Result-Codes 2, 5, 7, 12 nicht wiederholbar | Transport-Retry, kein Server-Limit | found 2.26.41.6, siehe [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Erinnerungen vor der Registrierung | Alarme `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | lokale Re-Engagement-Mechanik, keine Limits | found |

---

## 11. Push-basierte Code-Zustellung

Der Code kann statt per SMS oder Sprachanruf über den Plattform-Push-Kanal ankommen (`found` für die Android-Verknüpfung in 2.26.36.1, Schlüssel-Strings in 2.27.2.2 wiedergefunden).

| Schritt | Detail | Tier |
|---------|--------|------|
| 1 | der Client sendet `push_token` (FCM-Registrierungstoken aus Pref `c2dm_reg_id`) auf `/v2/exist`; Literal `push_token` in `X/O52` | found (2.27.2.2) |
| 2 | der Server sendet eine stille FCM-Datennachricht; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) liest den Map-Key `registration_code`; derselbe Service liest die Keys der verschlüsselten Payload `enc_p`, `enc_iv`, `enc_c`, `enc_t` | found; ob die verschlüsselten Felder den Code umhüllen: unknown |
| 3 | Wert gespeichert in Pref `registration_push_notif_code` (Strings in `X/O52`, `RequestCodeRepository`, `X/OYW`) | found |
| 4 | der Client gibt ihn als `push_code` im Code-Request zurück (`RequestCodeRepository`); die Pref wird nach der Exist-Prüfung geleert | found (Leeren: 2.26.36.1) |

Firebase-Identität: Sender-ID und App-ID in `res/values/strings.xml` (`gcm_defaultSenderId` = Projektnummer `293955441834`, `google_app_id`) sind in Consumer und Business 2.27.2.2 identisch (`found`); dieselbe Projektnummer ist das Play-Integrity-Cloud-Projekt ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). Der Google-Check-in- / Installations- / MCS-Handshake und die iOS-Variante (APNS `regcode`) stammen aus einem Drittanbieter-Referenzclient; sie sind nicht in dieser APK und nur `inferred`. Sie werden hier nicht reproduziert.

---

## 12. Nach `/v2/register`

| Schritt | Detail | Tier |
|---------|--------|------|
| 1 | `login` wird zur eigenen JID, plus `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; gespeichert in Registrierungs-Prefs (`registration_jid`, `self_lid`, `registration_state`) | found (Keys 2.27.2.2; Pref-Namen 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exportiert, `REGISTRATION`-Signaturberechtigung) broadcastet den Abschluss; Schwester-App-Signal `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | chatd-Noise-Verbindung zu `g.whatsapp.net:443`, geroutet über `edge_routing_info`; der erste Login eines frischen Kontos trägt Registrierungsdaten statt eines einfachen Logins | `inferred` (nativer Transport, nicht das Registrierungs-Java) |
| 4 | einmaliger Prekey-Upload (IQ `xmlns="encrypt"`), Prüfungen von Prekey-Anzahl und Digest, Passiv-/Aktiv-Umschaltung, md- und usync-IQs, Props, Presence | `inferred` Reihenfolge, aus einem funktionierenden Drittanbieter-Client |
| 5 | App-State-Bootstrap (`syncd_prefs`, `sync.db`), Name und Foto (`RegisterName`), Registrierung vertrauenswürdiger Geräte (`AddTrustedDeviceMutation`, Abschnitt 14), Passkey- und E-Mail-Upsells | found / inferred |

Noise-Muster für den chatd-Handshake (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` und Fallback-Varianten, ML-KEM-512-Hybrid): Tabelle mit 12 Einträgen in `X/1l2` (2.27.2.2, `found`); Detail in [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). Mobiler Prolog `WA` + Versionsbytes (`[5,2]` / `[5,3]` widersprechen sich zwischen Research archive-Quellen): wird in der Socket-/Native-Schicht geschrieben, für 2.27.2.2 `unknown`.

---

## 13. Kontoumzug (`wa_old`) und Account-Defence

Das Registrieren einer Nummer, die auf einem anderen Telefon aktiv ist, löst eine Zweitfaktor-Anforderung aus (`found` 2.26.36.1, Strings in 2.27.2.2 wiedergefunden).

| Punkt | Detail | Tier |
|-------|--------|------|
| Auslöser | `/v2/register` mit dem ersten `wa_old`-Code antwortet `reason=device_confirm_or_second_code`, danach `second_code` | found |
| Pfad A: Altgerät-Bestätigung | Bridge `sendAccountDefenceDeviceConfirmation` (Log-Tag `device_confirm_send`, Klasse `X/OhH` in 2.27.2.2); auf dem alten Telefon erscheint ein Hinweis "Telefonwechsel bestätigen"; der neue Client pollt; Screen `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (Strings, Klassen); Wire-Body `inferred` |
| Pfad B: zweiter Code | ein zweiter Code über einen anderen Kanal (`/v2/code` `method=sms|voice|flash`), eingereicht über dasselbe Feld `code` / `security_code`; kein dedizierter Param | found (2.26.36.1); Wire `inferred` |
| Altgerät-Seite | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| Informationen vor dem Konto in `/v2/exist` | `email` (maskierte Wiederherstellungs-E-Mail), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, nur angezeigt, wenn der Server sie mitliefert | found (Keys in `A0A`: `email`, `wa_old_device_name`, `wa_old_eligible`); Eignungsregel serverseitig, unknown; `possible_migration` in 2.27.2.2 nicht als exakter String gefunden |
| Verwandte Transferpfade | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, flag-gesteuertes `acc_tr_eligible`), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, erfordert sicheren Keyguard), direkte Migrations-Provider zwischen Consumer- und Business-Installationen | found; `RegAccountTransferRequestCodeMutation` in 2.27.2.2 nicht gefunden |
| Entfernte Adressierung | `/v2/acverify_request`, `/v2/acverify` | nicht in der Tabelle von 2.26.49.6 oder 2.27.2.2; neue Adressierung der Account-Defence-Bestätigung unknown |

---

## 14. w:mex-Operationen im Registrierungsbereich

Operationen auf dem `w:mex`-IQ-Transport, die zur Konto-Einrichtung gehören. Die doc_ids sind die Android-Katalogwerte für 2.27.2.2 (`Querys/mex/research/2.27.2.2`, `found`), gegen den 49.6-Katalog geprüft. Variablen und Response-Roots stammen aus dem Quellcode eines Drittanbieter-Clients (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), nur in dieser Quelle `found in`; verschachtelte Response-Felder sind `unknown`. Nichts hier ist `tested`. Mutationen behielten dieselbe doc_id vom älteren Quellwert bis 2.27.2.2; Queries rotierten (Muster, keine Regel). Vollständiger Katalog und Rotationshistorie: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Passwort, Passkey, vertrauenswürdiges Gerät

| Operation | doc_id (2.27.2.2) | Variablen (Drittanbieter-Quelle) | Response-Root | Hinweis |
|-----------|-------------------|----------------------------------|---------------|---------|
| `HasPasswordQuery` | `25386132944400003` | none | `xwa2_has_password` | Quellwert `25379221318423478` ist veraltet |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | none | `xwa2_passkey_exist_response` | Quellwert `25188064727509430` veraltet |
| `PasskeyListExistResponseQuery` | `29302342196118997` | none | `xwa2_passkey_list_exist_response` | Quellwert `26930537423220681` veraltet |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | none | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | Assertion-Felder |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | none | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | Attestation-Felder |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | none | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | Aufrufstelle `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

Der ältere Pfad `/v2/passkey_auth` ist der, den der Registrierungs-Screen in 2.26.41.6 für den Passkey-Login nutzt ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) Abschnitt 7).

### 14.2 Upsells, Alter, Linking-Daten, WAMO, ACS-Token

| Operation | doc_id (2.27.2.2) | Variablen | Response-Root |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | none | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | none | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | none | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | none | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | none | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | none | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | none | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | none / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | none | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / none | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | none | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (Schreibweise stammt von WhatsApp) | `24896267680055094` | `phone_number` (Quelle); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (App, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) Abschnitt 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / none | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Hinweise: `GetAccountEmailStateQuery` ist neu in 2.27.2.2 (fehlt im 49.6-Katalog; smali-String in `X/5OF`); der Bezug zur Registrierung ist aus dem Namen `inferred`. `GetImagineMeOnboarded` (`25082125671408942`) und `DeleteImagineMeOnboarding` (`7106989772737677`) erscheinen nur in der Drittanbieter-Quelle und in keinem First-Party-Katalog (auch in 2.27.2.2 nicht vorhanden). Dieselbe Quelle hartkodiert für `SelfContactsQuery`, `SuggestedContactsV2` und `UsyncQuery` andere IDs als die Android-Kataloge; die Android-2.27.2.2-Werte sind `29166244983007672`, `29369474772663779`, `29124469490552615` (ein dritter, jeweils eigener Wert pro Build, daher ist die Erklärung "WA Web vs. Android" nicht gestützt). Kontaktbezogene Operationen (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`) sind in [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) und [WA_USYNC.md](WA_USYNC.md) gelistet. MEX-Nutzung vor der Registrierung ohne Nutzersitzung: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) Abschnitt 8.

---

## 15. Versions-Deltas

| Änderung | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Tier |
|----------|-----------|-----------|----------|------|
| Endpunkt-Tabellenklasse | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | vorhanden | fehlt | fehlt | found |
| `/v2/invite_preview` | fehlt | vorhanden | vorhanden | found |
| `/v2/wfs` | Methode `wfsAuth` | im Research archive-Text zu 49.6 nicht bestätigt | in `X/Now` vorhanden | found |
| Key-Bundle | 7 Params | + `e_pq_last_resort_{id,val,sig}` | gleiche 10 Params (`X/NrP`) | found |
| Key-Bundle-Helferklasse | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Noise-Muster-Klasse | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Repository-Paket | `p152ui/task` | nicht neu gelesen | `com.whatsapp.registration.ui.task` (Klartextnamen) | found |
| Mex-doc_ids (dieser Bereich) | Baseline | 28 stimmen überein / etwa 24 Queries gegenüber älteren Werten rotiert | nur `SuggestedContactsV2` erneut rotiert | found |
| Neue Mex-Op | n/a | n/a | `GetAccountEmailStateQuery` | found |
| Business-App | nicht gelesen | nicht gelesen | gleiche Bridge-, Key-Bundle- und Push-Strings vorhanden (`smali_classes9` / `X/GDH`) | found (nur Präsenz) |

---

## 16. Wichtige Unterscheidungen

| Nicht verwechseln | Mit | Unterschied |
|-------------------|-----|-------------|
| Dieser Report (`/v2/*` HTTPS) | Companion-Pairing | Companion-Geräte verbinden sich mit einer Null-JID und Pairing-Daten mit chatd; kein OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| `/v2/*`-Registrierung | `w:mex`-Kontooperationen | anderer Transport und andere IDs; die Mex-Menge ist Kontoverwaltung rund um die Registrierung |
| `login` / `lid` in Responses | `ent_*`-Felder | `login` ist die Telefonnummer-JID, `ent_access_token` / `ent_canonical_fbid` gehören zum Meta-Canonical-User |
| `security_code` (Registration-Lock-PIN) | `code` (OTP) | beide werden an `/v2/register` gepostet; die PIN ist die zweite Runde |
| Request-Param `token` | `gpia` | `token` ist ein Build-Nachweis; `gpia` ist ein Play-Integrity-Token, gesteuert durch Prop 3753 |
| Account-Defence-Gerätebestätigung | Kontowiederherstellung (`WWWTriggerAcountRecovery`) | die erste verlegt eine Nummer auf ein neues Telefon, die zweite erzeugt Meta-Canonical-Credentials neu |
| `authkey` | `e_ident` | `authkey` ist der chatd-Noise-Static-Key, `e_ident` der Signal-Identity-Key |

---

## 17. End-to-End-Flow

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. Hinweise / Grenzen

Nur statische Analyse. Es wurde kein Traffic mitgeschnitten oder abgefangen; Request-Serialisierung, Server-Schwellwerte und Erfolgsverhalten sind nicht beobachtet. Dieser Report beschreibt die Form des Registrierungsprotokolls zu Dokumentations- und Verteidigungszwecken; er enthält keine Anleitung zum Umgehen von Verifizierung, Rate Limits oder Bans und lässt die Konstanten des Build-Nachweis-Rezepts, Schlüsselmaterial, Server-Public-Keys und Credentials bewusst weg.

| Punkt | Stand |
|-------|-------|
| Umfang der eigenen 2.27.2.2-Prüfungen | Endpunkt-Tabelle, Key-Bundle-Strings, 46 Reason-Strings, Response-Keys pro Bridge-Parser, Push-Strings, Business-Präsenz, Mex-doc_ids; alles Übrige trägt sein älteres Versions-Tag |
| Request-Serialisierung (`ENC=`-Konstruktion, Header, `WaMsysRequest`) | nur Drittanbieter-Client; Literal `ENC` found; Konstruktion für 2.27.2.2 unknown |
| `token`-Build-Nachweis-Rezept | in 2.26.36.1 gelesen; in 2.27.2.2 nicht neu gelesen; unknown |
| Mobile Noise-Prolog-Bytes (`[5,2]` vs `[5,3]`) | Research archive-Quellen widersprechen sich; Native-Schicht; unknown |
| `e_keytype`-Wert `{5}`, Breite von `e_skey_id` | nur 2.26.36.1; nicht neu gelesen |
| Erforderliche Request-Felder pro Endpunkt | unknown (braucht Mitschnitt); nur die Literal-Präsenz ist bekannt |
| Einheiten und Server-Schwellwerte von `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` | unknown |
| Serverseitige Gewichtung von `gpia`, `regtime_ka`, `token`, SIM-Bindung, `rc`, `rc2`, `jest_e2e`, `suma` | unknown |
| Bedeutung von `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` | unknown (nur Literale) |
| Nachfolge-Adressierung von `/v2/acverify*` | unknown |
| Rolle von `/v2/invite_preview` | unknown |
| `/v2/exist`-Felder `possible_migration`, `new_jid` | `possible_migration` in 2.27.2.2 nicht als exakter String gefunden; `new_jid` ist kein Registrierungs-Key |
| `RegAccountTransferRequestCodeMutation` | in 2.26.36.1-Notizen genannt, in 2.27.2.2-smali oder -Katalog nicht gefunden; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | Namen sind Research archive-Inferenz, kein Log-Tag in 2.26.49.6 oder 2.27.2.2; unknown |
| Silent-Auth-Mechanik (TS.43-Credential, Cellular Binding, Timeouts) | 2.26.36.1-Map; Strings wiedergefunden, Mechanismus nicht neu gelesen |
| Vollständigkeit der Methodenliste | Werte des Server-gesteuerten Sheets aus 2.26.41.6; Ergänzungen in 2.27.2.2 nicht geprüft |
| Ob `enc_*`-Push-Felder das OTP umhüllen | unknown |
| Google-Push-Handshake und iOS-APNS-Seite | Drittanbieter-Client, nicht in der APK, `inferred`, nicht ausgeführt |
| Variablen und verschachtelte Response-Felder der Mex-Operationen | unknown (Argo-typisiert; Roots aus Drittanbieter-Quelle) |
| `GetAccountEmailStateQuery`-Variablen, Response und Registrierungsbezug | unknown / inferred |
| Ausschreibungen von "PAA" und "UNKU" | unknown |
| Reihenfolge der chatd-Stanzas nach der Registrierung | aus einem funktionierenden Drittanbieter-Client abgeleitet, nativer Transport nicht gelesen |
| Nativer `libwhatsapp.so`-Registrierungscode (wamsys-Pfad) | für 2.27.2.2 nicht gelesen |
| Business 2.27.2.2 | nur Präsenz von Bridge-, Key-Bundle- und Push-Strings; kein Diff pro Endpunkt gegenüber Consumer |
| `X/O52`-Request-Key-Literale pro Endpunkt (Gruppierung in Abschnitt 5) | Gruppierung aus Research archive und Namen; nicht pro Aufrufstelle nachverfolgt |
