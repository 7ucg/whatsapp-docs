<!-- src-sha1: 2946b5c6110653ad155c895f737a90cae696d99c -->
# WhatsApp Kontosicherheit — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-22
**Umfang:** Telefonnummer-Verifizierung in ein bestehendes Konto (`/v2/*` Registrierungs-HTTP), Zweitfaktor-Methoden, Zweistufige Verifizierung PIN und Wiederherstellungs-E-Mail, Kontopasswort (`#PWD_WA`-Umschlag, Canonical-User-Abhängigkeit), OPAQUE / VOPRF natives Code und was es tatsächlich bedient, Passkey-Login und -Verwaltung, vertrauenswürdige Geräte, Kontowiederherstellung (Canonical-User-Nonce-Austausch), Soft Logout / Login-Back, w:mex-Operationen (doc_ids, Variablen, Response-Roots), Feature-Flags, Baileys-Hinweise

---

## 1. Was es ist (technisch)

"Kontosicherheit" im Android-Client ist kein einzelnes Subsystem. Es sind fünf unabhängige Mechanismen, die auf dem Telefonnummer-Registrierungsflow aufsetzen. Alle Aussagen sind statische Analyse der dekompilierten APK; nichts wurde auf der Leitung mitgeschnitten. Tier: **found** = im Code oder in Assets gelesen, **inferred** = aus Code abgeleitet, **unknown** = nicht aufgelöst. Obfuskierte Namen sind pro Build und wurden in 2.26.41.6 neu aufgelöst; der 2.27.2.2-Recheck (Abschnitt 1.1) markiert jede berührte Aussage inline.

| Mechanismus | Wo erzwungen | Credential | Hauptklassen im Client (2.26.41.6) |
|-----------|---------------------|------------|-------------------------------|
| Telefon-Verifizierung (OTP) | Registrierungs-HTTP, `/v2/exist` → `/v2/code` → `/v2/register` | SMS / Voice / Flash / altes Gerät / E-Mail-OTP / stille Authentifizierung | `K49` (`RegistrationHttpManager`), `KotlinRegistrationBridge`, `AbstractC45307Jps` |
| Zweitfaktor bei Registrierung | `/v2/register` Grund `security_code`, dann `VerifyTwoFactorAuth` | 6-stellige PIN, Kontopasswort, E-Mail-OTP | `VerifyTwoFactorAuth`, `EnumC43759JAu`, `HOZ` |
| Zweistufige Verifizierung (PIN + E-Mail) | IQ `urn:xmpp:whatsapp:account` `<2fa>` | 6-stellige PIN, optionale Wiederherstellungs-E-Mail | `C1DP` (`TwoFactorAuthManager`), `C1DT` (`TwoFactorXmppMethods`) |
| Kontopasswort | w:mex (`whatsapp-android-mex`, `whatsapp-android-www`) | 8-20 Zeichen, Buchstabe + Ziffer | `PasswordRepository`, `PasswordServerApiImpl`, `CanonicalPasswordService` |
| Passkey (WebAuthn) | `/v2/passkey_auth` beim Login; IQ `passkey` oder w:mex zur Verwaltung | Plattform-Passkey über Credential Manager | `PasskeyServerApiImpl`, `PasskeyCreateFlow`, `PasskeyVerifier`, `K15` |
| Vertrauenswürdiges Gerät | w:mex | serverseitiger Datensatz, indiziert über gehashte `ANDROID_ID` | `TrustedDevicesServerApiImpl`, `RegTrustedDeviceGraphQLHelper` |
| Soft Logout / Login-Back | w:mex | keines (Status-Flag) | `LogoutManager`, `LogoutPushManager` |
| Kontowiederherstellung | w:mex, Meta Canonical User | RSA/AES-Umschlag eines clientseitig erzeugten Secrets | `AccountRecoveryManager` |

Zwei Punkte entscheiden den ganzen Report:

- Die OPAQUE-Zustandsmaschine in `libwhatsapp.so` ist mit dem Passwort des **Ende-zu-Ende-verschlüsselten Backups** verdrahtet (`encb/*`-Handler), nicht mit dem Kontopasswort (Abschnitt 6).
- Das Kontopasswort in diesem Build wird über `XfbWaCreatePasswordMutation` / `XfbWaChangePasswordMutation` mit einem RSA/AES-Umschlag (`#PWD_WA:11`) erzeugt und geändert, und nur, wenn die App Meta-Canonical-User-Credentials besitzt (Abschnitt 5).

### 1.1 2.27.2.2-Recheck (statisch, nichts getestet)

Header bleibt bei 2.26.41.6: nur die Aussagen unten wurden gegen Consumer 2.27.2.2 neu geprüft (apktool-Baum, Persisted-id-Assets, Research archive-Deltas); alles andere ist unmarkiert und wurde nicht neu verifiziert. Klassen-ids in diesem Report (`K49`, `C1DP`, `HOZ`, ...) stammen aus 2.26.41.6 und rotieren pro Build; die benannten (nicht obfuskierten) Klassen in der Tabelle oben existieren alle weiterhin in 2.27.2.2 (found).

| Punkt | Ergebnis in 2.27.2.2 | Tier |
|------|-----------------|------|
| Fünf Query-doc_ids weichen von den Werten unten ab (`HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse`); `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` weichen ebenfalls ab | direkt in 2.3 / 2.4 korrigiert. Alle anderen ids in 2.3 / 2.4 / 6.4 sind in 2.27.2.2 unverändert (verglichen mit `whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json`) | found |
| Neue Ops `GetAccountEmailStateQuery`, `GetAccountEmailsOptInQuery` | Abschnitt 2.5 | found (ids, Form); Zweck inferred |
| Build-Pfad `#PWD_WA:11` weiterhin vorhanden; `#PWD_WAFFLE` trägt Version `12` | Abschnitte 3.6, 5.3 | found |
| `libvoprf-*.so` haben keinen WhatsApp-Java-Aufrufer; ACS-Tokens laufen über `libohai.so`; OPAQUE hat einen zweiten Client-Stack (Vesta) | Abschnitte 6.3-6.5 korrigiert | found; Vesta-Liveness unknown |
| Flag-ids 26215, 25565, 20409, 16591, 21638, 10452 / 10453 / 10461, 28809 steuern per Konstante weiterhin dieselben Klassen; 28755 und 30530 nicht neu aufgelöst | Abschnitt 11 | found / nicht neu verifiziert |
| Account-Security-Protobuf-Nachrichten | kein Eintrag im Proto-Diff 2.26.49.6 -> 2.27.2.2 (nur Namenssuche) | found (Abwesenheit per Name) |

---

## 2. Transporte und Operationskatalog

### 2.1 Vier Transporte

| Transport | Verwendet für | Beleg |
|-----------|----------|----------|
| HTTPS `/v2/<name>` (Registrierungs-Stack) | Telefon-Verifizierung, Zweitfaktor beim Login, Passkey-Assertion, Gerätebestätigung | found: Pfad-Konstanten in `AbstractC45307Jps` (Abschnitt 3.1) |
| IQ `xmlns="urn:xmpp:whatsapp:account"` | PIN / E-Mail setzen, prüfen und abrufen; Konto-E-Mail-OTP; Username etc. | found |
| IQ `xmlns="passkey"` (smax-ids 125, 126, 129) | Legacy Passkey Start / Finish / Clear | found, gegated durch Flags 10452 / 10453 / 10461 |
| IQ `xmlns="w:mex"` | alle GraphQL-Operationen unten | found |

### 2.2 w:mex-Umschlag und doc_id-Quelle

Variablen werden als JSON gesendet. Fast jede Mutation verpackt ihre Felder in ein Objekt: Helper `AbstractC197058a0.A17(obj, vars)` speichert das Objekt unter dem Schlüssel `input` (found). Ausnahmen: Die beiden `Xfb*`-Passwort-Mutationen legen `encrypted_password` unter `data` ab (found); `PasskeyDeleteMutation` verwendet ebenfalls `input` (über `c16770ig.A00(obj, "input")`).

doc_ids sind keine Literale im Code. Der Client sendet den Operationsnamen plus einen Config-Namen (`whatsapp-android-mex`, `whatsapp-android-www`, `whatsapp-android-facebook-schema`); die numerische id wird aus `assets/whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` gelesen (found). Jede doc_id unten wurde in 2.26.41.6 aus diesen Assets gelesen, und der Operationsname wurde gegen eine Call-Site geprüft. Keine ist `tested`. Neu verglichen mit den 2.27.2.2-Assets: die in den Tabellen mit "2.27.2.2" markierten ids haben sich geändert, alle anderen sind identisch (found).

### 2.3 Operationskatalog (Call-Sites vorhanden)

Variablen liegen unter `input`, sofern nicht anders vermerkt. "Root" ist der vom Client gelesene Response-Objektname.

| Operation | doc_id | Config | Variablen | Root und gelesene Felder |
|-----------|--------|--------|-----------|----------------------|
| `HasPasswordQuery` | `25379221318423478` (2.27.2.2: `25386132944400003`) | mex | keine | `xwa2_has_password`: `has_password`, `upgrade_needed` |
| `DeletePasswordMutation` | `27247058691550586` | mex | keine | `xwa2_delete_password`: `success`, `twofa_auto_disabled`; Fehler 409 bedeutet "E-Mail erforderlich" |
| `GetTwofaQuery` | `27608881388708005` (2.27.2.2: `27607098285573573`) | mex | `device_id` | `xwa2_get_twofa`: `twofa_enabled`, `twofa_methods[]{method,value,state}`, `is_device_trusted`, `latitude`, `longitude` (geändert in der 2.27.2.2-Lesart: das Argo-Wire-Type-Asset listet für diese Op `twofa_methods{method}` und `is_device_trusted`; `twofa_enabled` gehört zu `GetRegMethodsInfoQuery`, also als nicht Teil dieser Response behandeln) |
| `SetTwofaMutation` | `28092515560345874` | mex | `twofa_enabled` (bool), `device_id` | `xwa2_set_twofa`: `success`, `twofa_already_enabled`, `is_device_trusted` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` | www | keine | `wa_password_encryption_key`: `public_key` (PEM), `key_id` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` | www | `data.encrypted_password` (nicht unter `input`) | `xfb_wa_create_password` (Erfolgs-/Fehlerfelder nicht aufgelöst) |
| `XfbWaChangePasswordMutation` | `27534818572826036` | www | `data.encrypted_password` | `xfb_wa_change_password` |
| `AddTrustedDeviceMutation` | `24522952587403287` | mex | `device_id`, `device_name` | `xwa2_add_trusted_device.list_of_trusted_device[]` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | mex | `device_id`, `reason` (`"REREG"` im einzigen Call) | Root nicht aufgelöst |
| `DeleteTrustedDeviceMutation` | `33867503889559538` | mex | `device_id` | `xwa2_delete_trusted_device` (bool) |
| `GetTrustedDevicesQuery` | `27391232653862770` (2.27.2.2: `27153479274308570`) | mex | `device_id` | `xwa2_get_trusted_devices.list_of_trusted_device[]`: `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | facebook-schema | `client_mutation_id`, `payment_type="TRUST_BINDING"`, `platform_trust_token`, null `actor_id` / `logging_id` / `product_id` | Payments-Trust-Binding (`RunnableC53437NtS`), nicht das Login-Trusted-Device |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | mex | keine | `xwa2_passkey_start_register.credential_create` (string) |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | mex | `credential`, `key_attestation` | `xwa2_passkey_finish_register` (bool) |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` | mex | `credential` | `xwa2_passkey_enable` (bool) |
| `RegistrationPasskeyClear` | `25111972538494859` | mex | keine | `xwa2_passkey_clear` (bool) |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | mex | `credential`, `status` (true) | `xwa2_passkey_update_client_encryption_status` (bool) |
| `PasskeyListExistResponseQuery` | `26930537423220681` (2.27.2.2: `29302342196118997`) | mex | keine | `xwa2_passkey_exist_v2`: `result`, `uuid`, `passkeys[]{credential,create_ts_s,used_ts_s,password_manager,aaguid,usecases,is_disabled}` |
| `PasskeyDeleteMutation` | `25225683640428243` | mex | `credential_ids` (Liste) | `xwa2_passkey_delete.credential_ids` |
| `AccountLoginMutation` | `27298465499757127` | mex | `phone_number` (roher JID-String) | nicht gelesen |
| `AccountLogoutMutation` | `26863447609979194` | mex | `enabled_biometric` (bool), `phone_number` | nicht gelesen; 5 s Client-Timeout |
| `WWWTriggerAcountRecovery` | `24896267680055094` | mex | `nonce_encryption_key` (base64 PEM), `use_case`, `registration_trace_id`, `request_id` | Nonce wird per Benachrichtigung zugestellt (Abschnitt 9) |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | mex | `nonce`, `use_case`, `encrypted_password`, `request_id`, `registration_trace_id` | Access Token |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | mex | `fbid`, `nonce_encryption_key`, `encrypted_password`, `request_id`, `registration_trace_id` | Companion Canonical User |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | mex | `token` | Account-Transfer-OTP-Prüfung, 60 s Timeout |
| `ValidateVerifierConfidence` | `25879669248324812` | mex | `authResponse` (base64) | Autoconf-Konfidenz-Ping |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationDynamicUpsellShown` | `24265038133175291` / `32273353145641323` / `25435755019399064` (seit 2.26.41.6 geändert, rotiert in 2.26.45.10 und unverändert in 2.27.2.2: `7568663459923361` / `28809288025418238`; `RegistrationDynamicUpsellShown` unverändert) | mex | shown: `input="PASSKEYS"` (string) | Scheduling für Registrierungs-Upsells |

### 2.4 Operationen in den Assets ohne Call-Site in diesem Build

Per Name in `java_src` und Smali gesucht; keine Referenz (found). Ihre Variablen und Responses sind unknown.

| Operation | doc_id |
|-----------|--------|
| `SetPasswordMutation` | `33855141324134176` |
| `CheckPasswordMutation` | `26881928138061632` |
| `PasskeyExistResponseQuery` | `25188064727509430` (2.27.2.2: `29959071793682838`) |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |

In 2.27.2.2 neu geprüft: keiner dieser sechs Namen (und auch nicht `WaAcsGetConfig` / `WaAcsIssueCredentials`, Abschnitt 6.4) erscheint im Smali-Baum, der Status ohne Call-Site gilt also weiter (found; reflektive oder Argo-gesteuerte Nutzung nicht ausschließbar).

In 2.26.41.6 verwendet ein Passkey-Login nicht die Request-/Verify-Mutations; es verwendet `/v2/passkey_auth` (Abschnitt 7.1). Payments (`PaymentsPasskey*`) und Brasilien (`BrPasskey*`) Passkey-Operationen sind separate Oberflächen und nicht Teil dieses Reports.

### 2.5 Neu in 2.27.2.2

| Operation | doc_id | Config | Form (Argo-Wire-Type-Asset) | Hinweise |
|-----------|--------|--------|------------------------------|-------|
| `GetAccountEmailStateQuery` | `40577184611896434` | mex | Root `xwa2_get_reg_methods_info` -> `email` -> `has_email`; Enum `XWA2EmailVerificationState` | nicht im 2.26.49.6-Katalog (found). Aufrufer ist das Badge in den Konto-E-Mail-Einstellungen ("braucht Aufmerksamkeit"-Fetch, `AccountEmailBadgeManager`, Call-Site-Klasse `X/5OF`, build-spezifisch); der Zweck "Status der Wiederherstellungs-E-Mail" ist inferred; Live-Response unknown |
| `GetAccountEmailsOptInQuery` | `39843909978589355` | mex | Root `xwa2_get_account_emails_opt_in` -> `opted_in` | gleicher Argo-Block; String in `X/Cdg` vorhanden (build-spezifisch); Variablen und Trigger nicht nachverfolgt |

Der Bezug zur PIN-Wiederherstellungs-E-Mail (Abschnitt 4) ist nicht belegt: das sind w:mex-Lesezugriffe, die PIN-E-Mail nutzt das `<2fa>`-IQ.

---

## 3. Telefonnummer-Verifizierung in ein bestehendes Konto

### 3.1 Registrierungs-Stack und Endpunkte

`K49` (`RegistrationHttpManager`) baut Requests und parst Ergebnisse. Es existieren zwei HTTP-Stacks: die Kotlin-Bridge (`KotlinRegistrationBridge`, `RetryingHttpClient`) und ein nativer `wamsys`-Client, erreicht über `AbstractC45509Jtc` und `JniBridge.jvidispatch*`. Selector `K49.A0b` liefert true, wenn Config 24762 oder Flag **24763** gesetzt ist (found); Log-Tags enden auf `/kotlin` oder `/wamsys`.

Pfade sind mit XOR 0x12 in `AbstractC45307Jps` obfuskiert und dekodieren zu (found):

| Pfad | Kotlin-Funktion | Gesendete Felder (neben Geräte-/E2E-Feldern) |
|------|-----------------|------------------------------------------|
| `/v2/exist` | `performSameDeviceCheck` / `checkIfExists` | `lg`, `cc`, `in`, `foa_backup_token`, `client_capabilities`, `advertising_id`, `context`, `id`, `backup_token` |
| `/v2/challenge` | `challengeRequest` | Login-Challenge; Response `login`, `challenge`, `retry_after` |
| `/v2/code` | `generateAuthCode` | `token`, `method`, `context`, `advertising_id`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message` |
| `/v2/register` | `registerPhoneNumber` | `code`, `auth_response` (bytes), `method`, `context`, `advertising_id`, plus Map-Einträge wie `security_code`, `reset`, `wipe_token`, `cred_token` |
| `/v2/security` | `verifySecurityCode` | `code`, `reset`, `wipe_token` (Legacy-Pfad, Flag 26215 aus) |
| `/v2/passkey_auth` | `passkeyAuth` | `lg`, `context`, `credential` (Assertion-Ergebnis) |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation`, `fetchAccountDefenceDeviceConfirmation` | `token` |
| `/v2/wfs` | `wfsAuth` | Meta SSO ("WFS") Auth, Response `login`, `wa_ac_machine_id`, `lid` |
| `/v2/consent`, `/v2/client_log`, `/v2/pre_pn_client_log`, `/v2/autoconf`, `/v2/autoconf_verifier`, `/v2/invite_preview`, `/v2/reg_onboard_abprop` | Consent, Funnel-Logs, stille Verifizierung, AB-Props | nicht sicherheitsspezifisch |

### 3.2 Schritte

| # | Schritt | Beleg |
|---|------|------|
| 1 | `/v2/exist` liefert den Kontostatus: welche OTP-Methoden zulässig sind, Wartezeiten, `second_factor_methods`, `is_device_trusted`, `passkey_auth_challenge`, `password_eligible`, Wipe-Status | found (3.3) |
| 2 | Ist `passkey_auth_challenge` vorhanden und nicht abgelaufen, wird der Passkey-Login angeboten (Abschnitt 7.1) | found |
| 3 | Nutzer wählt eine Methode; `/v2/code` mit `method` | found |
| 4 | Nutzer gibt den OTP ein; `/v2/register` mit `code` und `method` | found |
| 5 | `status=ok` beendet die Registrierung (`login`, `lid`, `ent_access_token`, `ent_canonical_fbid` werden aus dem Ergebnis gelesen). `status=fail` mit einem Grund (3.5) | found |
| 6 | Grund `security_code` bedeutet, das Konto hat einen Zweitfaktor: `VerifyTwoFactorAuth` sammelt PIN, Passwort oder E-Mail-OTP und ruft erneut `/v2/register` auf (3.6) | Grundname found; Navigation inferred |
| 7 | Nach Erfolg: `RegisterName`, Registrierung des vertrauenswürdigen Geräts (Abschnitt 8), Passkey-Upsell (Abschnitt 7.2) | found |

Ein "bestehendes Konto" ist keine separate API: Der Server beantwortet `/v2/exist` und `/v2/register` für eine Nummer, die bereits ein Konto hat, mit dem gleichen Status-/Grund-Vokabular. Felder wie `possible_migration`, `need_chat_restore_pn_verify`, `acc_tr_eligible` (Account-Transfer) und `wa_old_eligible` (Verifizierung über das alte Telefon) zeigen, dass der Server Flows für bestehende Konten über dieselben zwei Calls steuert (Felder found, Bedeutung aus Namen inferred).

### 3.3 Von `/v2/exist` gelesene Response-Felder

| Feld | Typ | Verwendung |
|-------|------|-----|
| `status` (`ok`/`fail`), `reason` | string | Ergebnis |
| `login`, `lid` | string | an den Client zurückgegebene Kontobezeichner (Verwendung nicht nachverfolgt) |
| `is_device_trusted` | bool | gespeichert als `pref_is_device_trusted`; blendet die Trusted-Device-Checkbox aus |
| `second_factor_methods` | string-Array | gespeichert als `pref_second_factor_methods`; Werte sind Wire-Strings von `EnumC43759JAu` |
| `passkey_auth_challenge`, `passkey_credential` | string | Challenge gespeichert als `reg_passkey_auth_challenge` mit Zeitstempel; Credential-id-Hinweis |
| `password_eligible` | int | Passwort-Upsell-Berechtigung |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `retry_after` | string | Cooldowns pro Kanal |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` | int | erwartete Code-Länge |
| `email_otp_eligible`, `wa_old_eligible`, `silent_auth_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible` | int | Berechtigung je Methode |
| `email`, `wa_old_device_name` | string | maskierte E-Mail / Label des alten Geräts (Maskierung nicht verifiziert) |
| `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `server_time` | gemischt | PIN-vergessen-Flow (3.7) |
| `fallback_methods`, `recommended_method`, `num_visible_dbs_methods` | Array / int | UI-Reihenfolge |
| `ent_access_token`, `ent_canonical_fbid` (in `/v2/register`) | string | Meta-Canonical-User-Credentials |
| `violation_type`, `violated_policy`, `appeal_token`, `in_app_ban_appeal`, `version_upgrade`, `custom_block_screen` | gemischt | Ban-/Upgrade-Screens (siehe Ban-Report) |

### 3.4 OTP-Methoden

Das serverseitig gesteuerte Code-Request-Sheet (`RequestServerDrivenOtpCodeBottomSheetFragment`, `C46760Kbq`) bietet diese `method`-Strings an (found): `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`. `silent_auth` und `account transfer` haben eigene Berechtigungsfelder.

### 3.5 `/v2/register`-Fehlergründe (Parser in `KotlinRegistrationBridge`)

| `reason` | Bedeutung (found: Name; Bedeutung inferred) |
|----------|-----------------------------------------|
| `incorrect` | falscher Code oder falsche PIN |
| `security_code` | Zweitfaktor erforderlich |
| `second_code`, `device_confirm_or_second_code` | Zweitfaktor oder Gerätebestätigung erforderlich |
| `too_many_guesses`, `guessed_too_fast` | Rate-Limit bei Rateversuchen; `guess_wait` zurückgegeben |
| `stale`, `mismatch`, `missing`, `format_wrong` | Code abgelaufen / passt nicht / fehlt / fehlerhaft formatiert |
| `sms_required` | muss per SMS verifiziert werden |
| `blocked`, `not_allowed`, `limited_release` | gebannt, nicht erlaubt, Rollout-Gate |
| `temporarily_unavailable` | vorübergehend |
| `challenge` | Challenge-Runde erforderlich (`/v2/challenge`) |
| `reset_too_soon` | PIN-vergessen-Reset zu früh angefordert |
| `consent`, `consent_parent_linking_already_registered` | Consent-Screens |

### 3.6 Zweitfaktor-Methoden

`EnumC43759JAu` (found): `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`. Mit Flag **28755** wird der Screen von `second_factor_methods` gesteuert ("dynamic 2FA", Context-String `twofac_dynamic`), und "andere Methode verifizieren" öffnet `Dynamic2faMethodSelectionBottomSheet`.

`K49.A0o` (`verifySecurityCode`):

| Bedingung | Leitung |
|-----------|------|
| Flag 26215 aus | Legacy: `/v2/security` mit `code` (und `reset`, `wipe_token` bei Reset) |
| Flag 26215 an, Methode nicht `password` | `/v2/register` mit `security_code` = Secret im Klartext in der Request-Map, `method` |
| Flag 26215 an, Methode `password` | das Passwort wird zuerst von `HOZ.A08` zu `#PWD_WA:11:<epoch>:<blob>` verschlüsselt (Abschnitt 5.3; 2.27.2.2: gleicher Build-Pfad, Klassen umbenannt zu `X/H33` / `X/HE6` / `X/Ogr`, Gate 26215 = `0x6667` im Registrierungs-Repository `X/O52` geprüft); der Blob wird an der `code`-Position von `/v2/register` gesendet; schlägt die Verschlüsselung fehl, meldet QPL `PASSWORD_ENCRYPT_FAILED` |

Der Schlüssel für den Umschlag stammt aus `WaPasswordEncryptionKeyQuery` über `CanonicalPasswordService.A04(..., true)` (aufgerufen von `C47204KjV`, found). Welches Request-Feld den Blob auf der Leitung genau trägt, wurde aus der Reihenfolge der Konstruktor-Argumente gelesen, nicht aus einem mitgeschnittenen Request (inferred).

### 3.7 PIN vergessen, Wipe und E-Mail-Reset

`/v2/exist` oder `/v2/register` können `reset_method`, `wipe_type` (`offline` oder `full`), `wipe_wait` (Sekunden), `wipe_token`, `wipe_expiry_time`, `server_time` zurückgeben (found). `VerifyTwoFactorAuth.A03` mappt diese auf vier Zustände (found): 0 nicht erlaubt, 1 im Cooldown ("0_7 Tage, offline_info"), 2 `offline` ("7_30"), 3 `full` ("über 30"). Der Reset-Call sendet `reset=<mode>` und `wipe_token`; `wipe_full` und `wipe_offline` sind Zweitfaktor-Methoden (3.6). Was der Server bei `offline`- vs. `full`-Wipe löscht, ist unknown.

---

## 4. Zweistufige Verifizierung (PIN) und Wiederherstellungs-E-Mail

### 4.1 Client-Status

`C1DP` (`TwoFactorAuthManager`) hält die PIN lokal (found): Pref `two_factor_auth_code`, optional verschlüsselt (`two_factor_auth_using_encryption`, entschlüsselt von `C1DP.A01` über einen Keystore-Helper). Sie wird für eine periodische "PIN verifizieren"-Aufforderung genutzt: Nag-Intervalle 6 h, 12 h, 1 d, 1 d, 3 d, 7 d (`C1DP.A0I`, Prefs `two_factor_auth_nag_time`, `two_factor_auth_nag_interval`). Weitere Prefs: `two_factor_auth_email_set`, `two_factor_auth_dynamic_validated`, `two_factor_auth_last_code_correctness`, `pref_2fa_{sms,voice,flash,email_otp}_wait_time`.

### 4.2 IQ-Stanzas (`xmlns="urn:xmpp:whatsapp:account"`, 32 s Timeout)

| Aktion | Stanza | Gelesene Response | Klasse |
|--------|--------|---------------|-------|
| Status abrufen (smax 114) | `type=get` `<2fa/>` | `<2fa>`: Kind-Element `code` vorhanden bedeutet PIN gesetzt; Kind-Element `email` vorhanden setzt `two_factor_auth_email_set` | `C1DT.A00`, `C28896Cgx` |
| PIN / E-Mail setzen | `type=set` `<2fa><code>PIN</code><email>addr</email></2fa>` (jedes Kind optional) | Erfolg schreibt Prefs; Fehlercode + Text an Listener | `C1DP.A07`, `C28899Ch0` |
| PIN prüfen | `type=get` `<2fa><code>PIN</code></2fa>` | `<2fa>` mit `code` bedeutet korrekt | Pfad `VerifyTwoFactorAuthCodeDialogFragment`, `HandlerC25225AtN` |

Die PIN ist 6-stellig (`SetCodeFragment`, Längenprüfung `== 6`). Setzen ist Typ 1, Bestätigen ist Typ 2. `Fetch2FAEmailStatusJob` liest den Status erneut (32 s), um zu sehen, ob die E-Mail verifiziert wurde. Ob der Server mehr als die Kind-Elemente `code` / `email` zurückgibt, ist unknown.

### 4.3 Konto-E-Mail-OTP (getrennt von `<2fa><email>`)

`C31107Dfz` baut, `KRB` parst (Log-Präfix `EmailVerificationXmppMethods`):

| Schritt | Stanza | Response |
|------|--------|----------|
| OTP anfordern | `type=set` `<verify_email><lg/><lc/></verify_email>` (Sprache / Locale, 2-3 Zeichen) | `verify_email.wait_time` |
| OTP verifizieren | `type=get` `<verify_email><code>NNNNNN</code></verify_email>` (6 Zeichen) | `verify_email.code_match` (`true`/`false`), `wait_time` |

Die E-Mail-Adresse selbst steht nicht in diesen Stanzas (früher gesetzt, Pfad nicht nachverfolgt). Verwendet von `VerifyEmailActivity` und dem Zweitfaktor `email_otp`.

### 4.4 PIN versus Passwort versus GetTwofa

`GetTwofaQuery` liefert `twofa_methods[]{method,value,state}`. `PasswordUpsellEligibility` prüft diese Liste auf die Strings `password` und `pin` (found). `SetTwofaMutation` wird nur aufgerufen, nachdem ein Passwort erstellt wurde, best effort, mit der gehashten Geräte-id (Abschnitt 5.2); `twofa_auto_enabled` / `twofa_auto_disabled` sind die Ergebnis-Flags. Die PIN selbst wird nie über w:mex gesendet.

---

## 5. Kontopasswort

### 5.1 Entitäten

| Entität | Rolle |
|--------|------|
| `PasswordRepository` | Orchestrierung: `setPassword`, `getTwofa`, Geräte-id (`computeDeviceId`) |
| `PasswordServerApiImpl` | `HasPasswordQuery`, `DeletePasswordMutation`, `GetTwofaQuery`, `SetTwofaMutation` |
| `CanonicalPasswordService` | Key-Abruf, `A03` erstellen, `A02` ändern (`Xfb*`-Mutations, Schema `whatsapp-android-www`) |
| `HOZ` | Umschlag-Verschlüsselung (`A08` → `#PWD_WA:11`) |
| `PasswordCredentialManager` | speichert das Credential im Android Credential Manager (`saveCredential`, übersprungen ohne E.164-Nummer) |
| UI | `CreatePasswordActivity`, `ReplacePinWithPasswordActivity`, `PasswordUpgradeFragment`, `SettingsPassword`, `TrustThisDeviceActivity` |

### 5.2 Setzen / Ändern / Löschen

`PasswordRepository.setPassword` braucht zuerst Canonical-Credentials; ohne sie schlägt es fehl mit "No canonical credentials available to set password" (found). Das Passwort ist also an den Meta-Canonical-User gebunden, nicht nur an die WhatsApp-Nummer.

```
setPassword(pw, isChange, enableTwofa)
  isChange  -> CanonicalPasswordService.A02  XfbWaChangePasswordMutation
  !isChange -> CanonicalPasswordService.A03  XfbWaCreatePasswordMutation
               then, if enableTwofa: GetTwofa/SetTwofa best effort (device_id = base64(SHA-256(ANDROID_ID)))
each: A04 = key fetch (WaPasswordEncryptionKeyQuery) + HOZ.A08 -> data.encrypted_password
```

`device_id` ist `K2M.A01(android_id)` = Base64 (Flag 2, kein Wrap) des SHA-256 von `Settings.Secure.ANDROID_ID` (found). Löschen sendet keine Variablen; HTTP-artiger Code 409 mappt auf ein "gesperrt, E-Mail benötigt"-Ergebnis (found). Lokale Regeln in `CreatePasswordActivity`: Länge 8 bis 20, mindestens ein Buchstabe und eine Ziffer, Bestätigung muss übereinstimmen (found).

### 5.3 `#PWD_WA:11`-Umschlag (`HOZ.A02` / `A08`)

```
epoch   = current time in seconds
aesKey  = random 32 B (AES-256)         iv = random 12 B
ct||tag = AES-GCM(aesKey, iv, utf8(secret))    // no AAD on this path
wrapped = RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)
blob    = 0x01 | key_id(1 B) | iv(12) | len(wrapped) as uint16 LE | wrapped | tag(16) | ct
out     = "#PWD_WA:11:" + epoch + ":" + base64(blob, URL_SAFE | NO_WRAP | NO_PADDING)
```

`key_id` muss zwischen 1 und 255 liegen (`CanonicalPasswordService.A01`). Der RSA-Key wird aus dem PEM als X.509-SPKI geparst; der PKCS1-Pfad prüft die Modulgröße nicht (den ≥ 4096-Bit-Test gibt es nur in `HOZ.A06`, einer anderen OAEP-Variante). Derselbe Umschlag wird an drei Stellen verwendet (found): Zweitfaktor bei der Registrierung (3.6), Canonical-Erstellung/-Änderung (5.2) und Wiederherstellung (`exchangeNonce`, Abschnitt 9, verpackt in JSON `{version:1,timestamp,password}`).

Andere Varianten in `HOZ` (nicht `#PWD_WA:11`): `A03` und `A06` verwenden RSA-OAEP-SHA-256 mit einem Null-IV und AAD (der Waffle-SSO-Pfad schreibt `#PWD_WAFFLE` in `C40069Hd8` / `C40090HdT`). (2.27.2.2: der Waffle-String ist `#PWD_WAFFLE` mit Version `12` (`#PWD_WAFFLE:12:<ts>:...`, in `X/A4l` und `X/ZcH`) und `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` steht in `X/H33`; als Strings found, Semantik nicht dekompiliert, "WAFFLE-gebundener Passwort-Blob" ist inferred.)

---

## 6. OPAQUE, VOPRF und der native Krypto-Code

### 6.1 Was vorhanden ist

| Element | Wo | Tier |
|------|-------|------|
| `WESOpaqueClientRegistrationStartResult` (.rodata `0xaebae`), `...LoginStartResult` (`0xaebd5`), `...RegistrationFinishResult` (`0xaeda9`), `...LoginFinishResult` (`0xaedd1`), `...RegistrationState` (`0x115042`), `...LoginState` (`0x115072`) | Strings in `libwhatsapp.so` | found |
| `OPAQUE_PBKDF2_SALT` (`0x17e129`), `VOPRF06-HashToGroup-` (`0x19465a`), `VOPRF06-Finalize-` (`0x19466f`) | Strings in `libwhatsapp.so` | found |
| `org/whispersystems/curve25519/NativeVOPRFExtension` | gleiche Lib; Java-Klasse hat `nativeBlind`, `nativeUnBlind`, `nativePcdBlind` | found |
| `libvoprf-ed25519.so`, `libvoprf-ristretto.so` | separate Libs, exportieren nur `JNI_OnLoad`; Java-Wrapper `com.facebook.privacy.acs.VoprfEd25519` / `VoprfRistretto` | found |
| (2.27.2.2) alles oben neu bestätigt: `strings` auf der 2.27.2.2-`libwhatsapp.so` (Bytes weichen von 2.26.41.6 ab) listet die sechs `WESOpaque*`-Typen, beide `VOPRF06-*`-Tags und `OPAQUE_PBKDF2_SALT`; `librust.so` trägt ebenfalls Opaque-Strings; `libvoprf-*.so` sind bis auf die Build-id-Note (17280 / 16632 B) byte-identisch zu 2.26.49.6 und enthalten keine `VOPRF06`- / `WESOpaque`-Strings. Ein zweiter OPAQUE-Client-Stack existiert: `com/facebook/vesta/VestaClient` -> `libvesta_client_jni.so` -> vendortes `opaque-ke` in `librust.so` | found; welcher Stack einen Live-Passwort-Login bedient, ist unknown |

### 6.2 Funktionen, die die Strings referenzieren (arm64, vaddr)

Adressen und Funktionsnamen unten stammen aus der 2.26.41.6-`libwhatsapp.so`; diese Lib hat sich in 2.27.2.2 geändert und die Funktionen wurden nicht neu lokalisiert (nicht neu verifiziert). Der Gegencheck mit dem 2.26.49.6-Dekompilat platziert den OPAQUE-Client in `libwhatsapp.so` mit eigenem VOPRF-06-Hash-to-Group / Finalize und einer PBKDF2-HMAC-SHA512-KSF mit dem Literal `OPAQUE_PBKDF2_SALT` (found); KE1/KE2/KE3-Layout, Ciphersuite-id und AKE-Variante bleiben unknown (für 2.27.2.2 nicht neu dekompiliert).

| Funktion | Größe | Inhalt | Tier |
|----------|------|---------|------|
| `fcn.0075a1c0` | 644 B | referenziert `VOPRF06-HashToGroup-`; mbedTLS SHA-512 init / update ×6 / finish, danach ein zweiter SHA-512-Durchlauf | found |
| `fcn.0075b550` | 712 B | referenziert `VOPRF06-Finalize-` und `OPAQUE_PBKDF2_SALT`; SHA-512 über das Finalize-Transkript, danach `mbedtls_pkcs5_pbkdf2_hmac` | found |
| `fcn.0075a618`, `fcn.0075ad40` | - | beide rufen `fcn.0075b550` auf, danach `mbedtls_hkdf_extract` + drei `mbedtls_hkdf_expand` (md-Typ `0xb`) | found |
| `fcn.0075a0d4` | - | ruft `fcn.0075a1c0` auf | found |

PBKDF2-Call in `fcn.0075b550` (Disassembly): Passwortlänge `0x40` (64 B, der OPRF-Output), Salt-Länge `0x12` = 18 = Länge des Labels `OPAQUE_PBKDF2_SALT`, und der Puffer wird aus diesem Label initialisiert, abgeleitete Länge `0x40`, Iterationszahl vom Aufrufer übergeben (kein konstanter Wert in dieser Funktion), md-Typ `0xb`. Md-Typ `0xb` entspricht SHA-512 in der mbedTLS-3.6-Nummerierung (inferred aus dem Enum-Wert und den 64-Byte-Längen). Der OPRF-Output füttert also PBKDF2-HMAC-SHA-512 mit dem ASCII-Label als Salt (found für die Call-Struktur, inferred für den Hash).

Rollen der Funktionen (Blind, Finalize, Registration-Finish, Login-Finish) sind aus der Call-Struktur inferred. Die Gruppe / Ciphersuite (Kurve, id nach den `VOPRF06-`-Präfixen), die Byte-Layouts von KE1 / KE2 / KE3, die Envelope-Inhalte und die AKE-Variante sind **unknown**; der native Code wurde als Disassembly der zitierten Funktionen gelesen, nicht dekompiliert.

### 6.3 Wer es aufruft: verschlüsseltes Backup, nicht das Kontopasswort

Der Java-Einstiegspunkt für die Zustandsmaschine ist das Encrypted-Backup-Protokoll (Log-Präfix `encb/`):

| Klasse | Rolle (found) |
|-------|--------------|
| `EncBackupViewModel` | erzeugt `C61447Rhg` (Login-Handler) mit dem Backup-Passwort-String des Nutzers |
| `AbstractC62498S8e` | sendet die IQs `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `finishLoginOnSuccess`, `sendDeleteAccountIq` (`EncryptedBackupProtocolHelper`) |
| `C62510S8q` (smali `X/S8q`) | Response-Handler; `jvidispatchOOO(0xb, password, ...)` liefert den Login-State (`Rtz`), `jvidispatchOO(0x20, state)` die nächste Nachricht |
| `C62511S8r` | Begin-Login-Response: verifiziert `l2` mit `l2_sig` und `ed_pub` (Ed25519), liest `count`, `backoff`, `max_attempts`, ruft dann `jvidispatchOIOOO(1, 100000L, state, ...)` |
| `RunnableC29321Co8` | Finish-Login: `jvidispatchOIOO(1, 100000L, state, ...)`, liest die Model-Felder, entschlüsselt den Backup-Key per AES-GCM, baut das Proto `C25803BBm` (`backupKeyData_`, `r3_`, `opaqueChallenge_`, `transcript_`) |

`100000` wird sowohl bei Register als auch bei Login an die nativen Finish-Calls übergeben (found). Es ist vermutlich die PBKDF2-Iterationszahl (inferred: die native Funktion nimmt es als Parameter). Dass diese `jvidispatch`-Indizes im `WESOpaque*`-Code landen, ist inferred aus den Argumenten (Passwort-String eingehend, State-Objekte zwischen den Calls, Felder `l2` / `r3`) und aus dem Fehlen jedes anderen Konsumenten; kein Java-Symbol nennt OPAQUE. Der Code des Kontopassworts (Abschnitt 5) berührt sie nie.

### 6.4 Das andere VOPRF: Meta-ACS-Tokens

`NativeVOPRFExtension` und `libvoprf-ed25519.so` haben Java-Konsumenten `C1N9` (`ACSTokenProviderImpl`, Log-Präfix `ACSToken/`) und `KYL` (geändert in 2.26.49.6 / 2.27.2.2: `libvoprf-ed25519.so` / `libvoprf-ristretto.so` haben keinen WhatsApp-Aufrufer; die einzigen Klassen, die sie laden, sind ihre eigenen `com.facebook.privacy.acs.Voprf*`-Wrapper, die niemand referenziert. Der `ACSToken/`-Code liegt jetzt in `X/Z7B`, `X/ZlY`, `X/ZmM` und nutzt `com.whatsapp.infra.acs.VoprfEd25519`, das `libohai` lädt; libsignal `NativeVOPRFExtension` (`libcurve25519.so`, keine `VOPRF06`-Strings) erledigt das ACS-Blind / -Unblind. Reflektive Nutzung der voprf-Libs nicht ausgeschlossen; found): Blinding-Faktor, signiertes geblindetes Token, DLEQ-Proof, Unblind, Shared Secret (found, Strings `blinding_factor_string`, `shared_secret_string`, `ACSToken/processSignedBlindedToken`). Passende Operationen in den Assets sind `WaAcsGetConfig` (`27388182297440754`) und `WaAcsIssueCredentials` (`26645395115100537`); keiner der Namen erscheint im Code, der Transport des Token-Requests ist also nicht nachverfolgt. Das ist ein anonymes Credential-Token, kein Passwort-Login.

#### 6.4a Native Algebra von `libvoprf-ed25519.so`: additives Blinding-VOPRF über Ed25519 (native Dekompilierung: 2.26.36.1, found)

(2.27.2.2: die Lib ist bis auf die 20-Byte-Build-id-Note byte-identisch zum 2.26.49.6-Build, alles Folgende gilt also per Byte-Identität weiter; found. Die `FUN_`-Adressen stammen aus dem Ghidra-Lauf 2.26.36.1; der 2.26.49.6-Dump nennt die JNI-Einstiegspunkte `FUN_00102004` (blind), `FUN_00102184` (unblind), `FUN_00102388` (computeSharedSecret), `FUN_001024e8` (unblindBatched), `FUN_00102714` (verify).)

§6.4 oben benennt die Library nur über ihre JNI-Export-Strings und den Java-Wrapper. Ghidra-Dekompilierung der ARM64-`.so` (eingebunden über die JNI-Bridge `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, Exports `initVoprfBuffer`, `blind`/`cleanUpBlind`, `unblind`/`cleanUpUnblind`, `unblindBatched`, `computeSharedSecret`/`cleanUpComputeSharedSecret`, `verifyEd25519`) zeigt die Gruppe und Arithmetik, die tatsächlich läuft:

| Primitive | Funktion(en) | Tier |
|-----------|-------------|------|
| Gruppe: Ed25519, noclamp-Variante | `crypto_scalarmult_ed25519_noclamp`, `crypto_scalarmult_ed25519_base_noclamp`, `crypto_core_ed25519_{add,sub,is_valid_point,scalar_random,scalar_reduce,from_uniform}` | found |
| Hash | `crypto_hash_sha512` | found |
| Hash-to-Curve | Elligator2, über `crypto_core_ed25519_from_uniform` auf einem 64-Byte-SHA-512-Digest | found |

`blind(msg)` — `FUN_00106dc8` (found, dekompiliert):
1. `r = crypto_core_ed25519_scalar_random()` — 32-Byte-Blinding-Skalar (Output-Argument).
2. `B = crypto_scalarmult_ed25519_base_noclamp(r)` = `r·G`.
3. `h = crypto_hash_sha512(msg)` (64 B).
4. `H = crypto_core_ed25519_from_uniform(h)` — Elligator2-Mapping von `h` auf einen Ed25519-Punkt.
5. `blinded = crypto_core_ed25519_add(H, B)` → **`blinded = HashToPoint(SHA512(msg)) + r·G`**.

Das ist **additives** Blinding (`H + r·G`), nicht das multiplikative `r·HashToPoint(msg)`, das RFC-9497-artige VOPRF-Ciphersuites verwenden. 32-Byte-Längenchecks sichern Skalar/Punkt ab; die Fehler-Strings `"Blinded message doesn't represent a point on Ed25519 curve"` und `"Failed to add hashedMessagePoint to blindingFactor"` bestätigen den Add-Point-Schritt.

`computeSharedSecret(...)` — `FUN_0010689c` (found, teilweise): nimmt die ausgewertete Server-Response plus das gespeicherte Blinding-Skalar/Key-Material, allokiert einen 0x40-Byte-(64-Byte-)Output-Puffer und leitet das Shared Secret per SHA-512 ab, nach Entfernung des Blinding-Terms `r·G`. Das 64-Byte-SHA-512-basierte Shared Secret ist found; die genaue Unblind-Algebra und ein etwaiges KDF-/Domain-Separation-Label im Finalize-Schritt wurden nicht vollständig aus dem Dekompilat übertragen (unknown). (Korrigiert durch die Neuableitung in 2.26.49.6, unverändert in 2.27.2.2: `computeSharedSecret` = `SHA-512(message || unblindedSignature)`, geschrieben in einen vom Aufrufer gestellten 64-Byte-Puffer, nicht malloc'd; Unblind ist `Z - bf*Y`; die Single-Proof-DLEQ-Challenge ist `SHA-512(G||Y||M||Z||t2||t3)` ohne Labels; der Batched-DLEQ-Kontext ist `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached`; found.)

Das vertieft nur die ACS-Beschreibung aus §6.4, nicht die OPAQUE-Kontopasswort-Frage: die Schwester-Lib `libvoprf-ristretto.so` wurde in 2.26.36.1 nicht dekompiliert, ob sie dieselbe additive Ed25519-Konstruktion oder eine andere (z. B. standardmäßig multiplikative) Suite ausführt, war also unknown (geändert in 2.26.49.6, byte-identisch in 2.27.2.2: `blind = ristretto255_from_hash(SHA-512(msg)) + r*B`, ebenfalls additiv, mit ctx `"OPRFV1-" 0x01 "-ristretto255-SHA512"`; found); welche VOPRF-Library die OPAQUE-Zustandsmaschine aus §6.1-§6.3 tatsächlich aufruft — dieser Ed25519-ACS-Pfad vs. der durch die `VOPRF06-*`-String-Tags in §6.2 implizierte libsignal-VOPRF06-Pfad — bleibt ungeklärt, wie §6.5 und §16 bereits festhalten. Nichts hier stammt aus Traffic-Capture oder Frida; es ist statische Dekompilierung der ausgelieferten `.so` allein.

### 6.5 Was das für "Passwort-Login" bedeutet

| Behauptung | Status in 2.26.41.6 (2.27.2.2-Recheck inline vermerkt) |
|-------|---------------------|
| Login mit Kontopasswort verwendet OPAQUE | vom Code nicht unterstützt: das Passwort wird als RSA/AES-Umschlag (`#PWD_WA:11`) gesendet, in den gelesenen Pfaden wird keine OPAQUE-Nachricht gebaut; `SetPasswordMutation` und `CheckPasswordMutation` haben keine Call-Site |
| Ein nativer OPAQUE-Client existiert | found (in 2.27.2.2 weiterhin vorhanden; plus der Vesta- / `opaque-ke`-Stack, Abschnitt 6.1) |
| Er bedient das Passwort des verschlüsselten Backups | found (Java-Aufrufer), Bindung an die nativen Symbole inferred. 2.27.2.2: die `encb/`-Handler (`EncBackupViewModel`, `sendBeginRegIq`) und `jvidispatchOOO`-Aufrufer existieren weiterhin (Klassen-ids rotiert: z. B. `X/Hrs`, `X/IZ2`, `X/Zez`); Bindung per Argumentform unverändert |
| Server speichert für das Kontopasswort einen Verifier statt des Passworts | unknown |

Java-Strings, die wie OPAQUE-Belege aussehen, aber unzusammenhängend sind (found): `opaqueChallenge_` (obiges Backup-Bootstrap-Proto), `opaquePayload_` (`C61318RfY`, Tethered-Migration-Frame), `OpaqueConfig` / `prefersOpaqueConfig` (Bitmap-Config in `EnumC167127Ba`), `OpaqueKey(` (`C44715Jfl`, ein String-Wrapper), `KE1` (`X.KE1` ist eine Android-Compose-Klasse), `opaque_client_data` (History-Sync-Spalte).

---

## 7. Passkeys (WebAuthn)

### 7.1 Login zur Registrierungszeit

| Schritt | Beleg |
|------|----------|
| `/v2/exist` liefert `passkey_auth_challenge`; `K15.A03` akzeptiert sie, solange sie jünger ist als `SignalCredentialStateController.MAX_RETRY_TIME` | found |
| `PasskeyVerifier.onPasskeyChallengeReceived` führt eine Discoverable-Credential-Assertion über `androidx.credentials` aus (`PasskeyLowLevelAndroidApiImpl.loginWithPasskey`); Stage gehalten in Pref `passkey_login_stage` | found |
| `K49.A0l` postet das Ergebnis als `credential` an `/v2/passkey_auth` | found |
| Response: `status` (`ok`/`fail`), `reason` (`temporarily_unavailable`, `disabled`), `credential_create` (string), `login`, `cred_token` | found |
| `cred_token` wird pro Telefonnummer in `passkey_disabled_cred_token_map` gespeichert und bei späteren Requests als `cred_token` zurückgesendet, wenn Flag **25565** an ist | found; Zweck (Beweis, dass ein Passkey deaktiviert wurde) inferred |

Client-seitige Ergebnisse werden als `passkey_client_login_{cancelled,nopasskey,ineligible,error,success}` geloggt. `prepareGetCredential` wird nur ab Android 14+ (SDK 34) und Flag **21638** verwendet (found).

### 7.2 Erstellen und verwalten

Upsell nach dem 2FA-Schritt: `VerifyTwoFactorAuth.onCheckPasskeyUpsellAfter2FA` verwendet `PasskeyCreateEducationScreen` oder ein Bottom Sheet; Flag **20409** schaltet zwischen dem Control-Flow und dem Quick-Promotion-(QP)-Pfad um, Flag **16591** fügt eine Berechtigungsprüfung hinzu (found).

| Operation | MEX-Gate | IQ-Fallback (`xmlns="passkey"`) |
|-----------|----------|---------------------------------|
| Start Register | Flag **10453** | smax 125, `type=get` |
| Finish Register | Flag **10452** | smax 126, `type=set` |
| Clear | Flag **10461** | smax 129, `type=set` |
| Liste / Exists, Delete, Enable, Update Encryption Status | immer MEX | keines |

`credential_create` aus Start-Register wird in `passkey_create_challenge` zwischengespeichert. Finish-Register sendet `credential` und `key_attestation`; die Attestation-Payload wird nur gebaut, wenn Flag **28809** an ist (base64 der Key-Attestation, `getKeyAttestationPayload`). Flag **8877** umhüllt Start / Finish mit einem Retry-/Timeout-Helper (`C29707Cw7`, Rolle inferred). `PasskeyRandomizedDailyCronJob` und `PasskeyExistsCache` aktualisieren die Exists-Liste; die Exists-Response speichert `uuid` in `reg_passkey_exists_uuid`.

### 7.3 PRF und clientseitige Verschlüsselung

`PasskeyPrfSecrets` verwendet den statischen PRF-Input `WhatsAppPasskeyStaticPrfInputV1` und speichert einen PRF-abgeleiteten Root-Key in `prf_derived_root_key.key` (Encapsulation-Key-Label `prf_derived_root_key_file_encapsulation_key`). `RegistrationPasskeyUpdateClientEncryptionStatusMutation` teilt dem Server mit, dass der Passkey für clientseitige Verschlüsselung genutzt wird. Der Konsument ist der Encrypted-Backup-Flow (`VerifyPasskeyFragment`, inferred aus der Klassenlage).

---

## 8. Vertrauenswürdige Geräte

| Element | Wert |
|------|-------|
| `device_id` | `Base64(SHA-256(ANDROID_ID))` (kein Wrap), `K2M.A01` |
| `device_name` | `<MANUFACTURER>-<MODEL>` (`HO4.A00`) |
| Checkbox | angezeigt auf `VerifyPhoneNumber` und `VerifyTwoFactorAuth`, wenn Flag **30530** an ist und `pref_is_device_trusted` false ist; Prefs `pref_trusted_device_checkbox_shown` / `_checked` |
| Abschluss der Registrierung (`RegisterName`) | zugestimmt: `AddTrustedDeviceMutation`; nicht zugestimmt: `UntrustTrustedDeviceMutation` mit `reason="REREG"` (`C29652Cu9`, found) |
| Einstellungen | `TrustedDevicesRepository` listet (`GetTrustedDevicesQuery`) und entfernt (`DeleteTrustedDeviceMutation`); `TrustThisDeviceActivity` |
| Effekt | `is_device_trusted` wird von `/v2/exist`, `/v2/register`, `GetTwofa` und `SetTwofa` zurückgegeben; der Client nutzt es, um die Checkbox zu überspringen. Dass ein vertrauenswürdiges Gerät die PIN-/Passwort-Abfrage überspringt, ist inferred; kein Client-Code überspringt den Zweitfaktor |

Einträge in `list_of_trusted_device[]` tragen `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` (der Ort der letzten Nutzung wird serverseitig geliefert; wie er abgeleitet wird, ist unknown).

---

## 9. Kontowiederherstellung (Meta Canonical User)

`AccountRecoveryManager` stellt weder WhatsApp-Chats noch das Telefonnummer-Konto wieder her. Es erzeugt die Meta-Canonical-User-Credentials eines mit Facebook verknüpften Kontos neu (found).

| Schritt | Detail |
|------|------|
| Auslöser | `maybeRecoverAccount`: kein Canonical User, oder Credentials ungültig; deferred-Variante gegated durch Flag **16017** |
| Client-Key | erzeugt ein Schlüsselpaar, sendet den Public Key (PEM, base64) als `nonce_encryption_key` in `WWWTriggerAcountRecovery` mit `use_case`, `registration_trace_id`, `request_id` |
| Nonce | kommt per Benachrichtigung; Timeout erzeugt "Account Recovery Failed due to Nonce notification timeout" |
| Austausch | `WWWExchangeNonceForAccessToken` mit `nonce`, `use_case`, `request_id`, `registration_trace_id`, `encrypted_password` = `#PWD_WA:11`-Umschlag eines zufälligen Client-Secrets innerhalb von JSON `{version:1,timestamp,password}` |
| Companion | `WWWGetNonceForCompanionDevice`, `WWWTradeNonceForAccessTokens` tun dasselbe für verknüpfte Geräte (`CompanionCanonicalUserNonceManager`, `CompanionCanonicalUserAccessTokenJob`) |
| Verwandt | `WWWValidateCanonicalUser`, `WWWCanonicalUserValid`, `WWWAppGenerateCanonicalNonce` (Call-Sites vorhanden; Felder nicht gelesen) |

Die Schreibweise `Acount` ist WhatsApps eigene. Welcher Algorithmus hinter dem Nonce-Encryption-Key steckt (das Paar stammt aus `N6T.A02`), ist nicht aufgelöst.

---

## 10. Login und Logout

`LogoutManager` implementiert einen Soft Logout (Multi-Account) und den Login-Back-Pfad (found).

| Aktion | Leitung | Hinweise |
|--------|------|-------|
| Logout | `AccountLogoutMutation` `{phone_number, enabled_biometric}` | `enabled_biometric` aus einer biometrischen Einstellung; 5 s Timeout, danach läuft der Logout lokal weiter ("timed out, proceeding with logout") |
| Push | `LogoutPushManager` deaktiviert / reaktiviert GCM-Push (`"re-enable"` beim Zurücknehmen) | found |
| Lokal | `markCurrentAccountLoggedOut`, `removeLoggedOutAccountWithCleanup`, `deleteGmsBackupState`, optionale Chat-Löschung in der UI (`DeleteChatsOnLogoutDialog`, `LoggedOutChatsFragmentDialog`) | found |
| Login Back | `AccountLoginMutation` `{phone_number}`, dann `loginBack` → `actionReconnect`; wartet bis zu 7 s auf die Verbindung | `PrimaryLoginBackActivity` |

Es handelt sich um ein serverseitiges Status-Flag eines Multi-Account-Setups, nicht um den Telefonnummer-Login aus Abschnitt 3 und nicht um das Entfernen eines verknüpften Geräts. Flag **28385** wird in `LogoutManager` gelesen (Rolle nicht aufgelöst).

---

## 11. Feature-Flags

IDs sind fett. Typen: B = boolescher AB-Prop, C = Config. Die Namen stehen nicht im Client; die Rolle ergibt sich daraus, was der Code mit dem Flag macht.

2.27.2.2-Recheck (found, per Hex-Konstante im Smali): 26215 (`0x6667`, `X/O52`), 25565 (`0x63dd`, `X/O52` und `PasskeyUseCase`), 20409 (`0x4fb9`) und 16591 (`0x40cf`) in `VerifyTwoFactorAuth`, 21638 (`0x5486`) in `PasskeyAndroidApi`, 10452 / 10453 / 10461 (`0x28d4` / `0x28d5` / `0x28dd`) und 28809 (`0x7089`) in `PasskeyServerApiImpl`. Nicht neu aufgelöst: 28755 (`0x7053` steht nicht mehr in `VerifyTwoFactorAuth`; der String `twofac_dynamic` und ein Dynamic-2FA-Bottom-Sheet existieren weiterhin), 30530 (`0x7742` erscheint in `X/NL3`, Gate-Klasse unbestätigt), 24762 / 24763, 5156, 5711, 8877, 31281, 16017, 28385.

| ID | Wo | Steuert |
|----|-------|----------|
| **24762** (C) / **24763** (B) | `K49.A0b` | Kotlin-Registrierungs-Stack statt natives `wamsys` |
| **26215** | `K49` Verify/Reset Security Code | Zweitfaktor der Registrierung über `/v2/register`, aktiviert den Passwort-Umschlag; aus = Legacy `/v2/security` |
| **25565** | `K49.A0M` | gespeichertes `cred_token` senden |
| **28755** | `VerifyTwoFactorAuth` | dynamische 2FA-Methodenauswahl aus `second_factor_methods` |
| **30530** | `VerifyPhoneNumber`, `VerifyTwoFactorAuth` | Trusted-Device-Checkbox |
| **20409** | `VerifyTwoFactorAuth` | Post-2FA-QP-Passkey-Upsell vs. Control |
| **16591** | `VerifyTwoFactorAuth` | Passkey-Berechtigungsprüfung vor Upsell |
| **21638** | `PasskeyAndroidApi` | `prepareGetCredential` (Android 14+) |
| **10452** / **10453** / **10461** | `PasskeyServerApiImpl` | MEX statt IQ für Finish / Start / Clear |
| **28809** | `PasskeyServerApiImpl` | Key-Attestation-Payload |
| **8877**, **31281** | `PasskeyCreateFlow` | Retry-Wrapper; alternativer Payments-Passkey-Pfad (Rollen inferred) |
| **5156** | `SetCodeFragment` | "E-Mail hinzufügen" nach PIN-Setzen anbieten |
| **5711** | `TwoFactorAuthActivity`, `SetCodeFragment` | nur Layout (blendet Seitenindikator aus) |
| **16017** | `AccountRecoveryManager` | deferred Nonce-Verarbeitung |
| **28385** | `LogoutManager` | nicht aufgelöst |

---

## 12. Fehlerfälle

| Symptom | Ursache | Fix / Hinweis |
|---------|-------|------------|
| `/v2/register` Grund `security_code` oder `second_code` | Konto hat einen Zweitfaktor | PIN / Passwort / E-Mail-OTP über `/v2/register` senden (3.6) |
| `PASSWORD_ENCRYPT_FAILED` (QPL) | Key-Abruf fehlgeschlagen, `key_id` außerhalb 1-255, oder Krypto-Exception (Logs `encryptRegistrationPassword/*`) | erneut versuchen; der Client bricht den Versuch ab |
| `reset_too_soon` | PIN-vergessen-Reset vor Ablauf von `wipe_wait` | warten; UI-Zustand 1 |
| `too_many_guesses` / `guessed_too_fast` | Limit für PIN- oder OTP-Rateversuche | `guess_wait` abwarten |
| `No canonical credentials available to set password` | kein Meta-Canonical-User auf dem Gerät | zuerst das Canonical-User-Setup abschließen |
| Passwort-Erstellung/-Änderung fehlgeschlagen | `xfb_wa_*`-Payload nicht erfolgreich; Fehlercode gemappt von `CanonicalPasswordService.A00` | UI-Fehler-Enum `EnumC49982M3j` |
| `DeletePassword` 409 | Konto-E-Mail vor Entfernung erforderlich | zuerst E-Mail hinzufügen |
| `Account Recovery Failed due to Nonce notification timeout` | Benachrichtigung nicht empfangen | Auslöser erneut versuchen |
| `...passwordPublicKeyStr is null` / `passwordKeyIdStr is null` | Verschlüsselungszertifikat im Wiederherstellungs-Austausch fehlt | erneut versuchen |
| `LogoutManager/callLogoutApi/timed out` | keine Antwort in 5 s | Logout läuft lokal weiter |
| Passkey: `NoCredentialException`, `NotAllowedError`, GMS zu alt, Play Services fehlen | Fehler im Credential Manager | fällt auf andere Methoden zurück |

---

## 13. Wichtige Unterscheidungen

| A | B |
|---|---|
| Nativer OPAQUE-Code (Passwort des verschlüsselten Backups, HSM-`encb/*`-IQs) | Kontopasswort (`XfbWa*` + `#PWD_WA:11`) |
| `libvoprf-*.so` + `NativeVOPRFExtension` (anonyme ACS-Tokens) | OPAQUE-Zustandsmaschine (`WESOpaque*`) |
| PIN (IQ `<2fa>`, 6-stellig) | Passwort (w:mex, 8-20 Zeichen) |
| `<2fa><email>` (Wiederherstellungs-E-Mail für PIN-Reset) | `<verify_email>`-OTP-Flow und Zweitfaktor `email_otp` |
| `SetTwofaMutation` (Flag pro Geräte-id nach Passwort) | PIN-Setzen-IQ |
| Vertrauenswürdiges Gerät (Login, `AddTrustedDeviceMutation`) | `WhatsappTrustedDeviceRegistration` (Payments-Trust-Binding) |
| `AccountLogoutMutation` (Soft Logout) | Entfernen eines Companion-Geräts (`remove-companion-device`) und Ban-Logout |
| `WWWTriggerAcountRecovery` (Canonical-User-Credentials) | PIN-vergessen-Wipe (`wipe_*`, `/v2/security`) |
| `#PWD_WA:11` (WhatsApp) | `#PWD_WAFFLE` (Waffle SSO) |
| `PasskeyServerApiImpl`-Operationen (Konto-Passkeys) | `PaymentsPasskey*`, `BrPasskey*` |
| `/v2/passkey_auth` (Login-Assertion) | `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` (keine Call-Site) |

---

## 14. Baileys (`baron-baileys-v2`)

Verglichen mit `src/Socket/privacy.js` und `src/Socket/registration.js`.

| Element | APK 2.26.41.6 | Baileys | Ergebnis |
|------|---------------|---------|--------|
| doc_ids für vertrauenswürdige Geräte, Login, Logout, Passwörter, Passkeys | Assets | gleiche Nummern | Übereinstimmung in 2.26.41.6; in 2.27.2.2 weichen die Assets für `HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse` ab (Abschnitt 2.3), Baileys nicht neu verglichen |
| `accountLogin` / `accountLogout` | `input{phone_number}` / `input{phone_number, enabled_biometric}` | gleich | Übereinstimmung |
| `getTrustedDevices` | `input{device_id}` immer gesendet | `{}` | abweichend; Serververhalten ohne `device_id` unknown |
| `untrustTrustedDevice` Default-Grund | `"REREG"` im einzigen Call | `'USER_INITIATED'` | abweichend, andere Gründe unknown |
| Passkey-Operationen | Variablen `credential`, `key_attestation`, `credential_ids`; Roots `xwa2_passkey_*` | nicht implementiert in den gelesenen Dateien | APK-Formen verwenden |
| `SetPassword` / `CheckPassword` | keine Call-Site | nur doc_ids | unverifiziert, nicht verlassen |
| `#PWD_WA:11`-Verschlüsselung | Abschnitt 5.3 | nicht vorhanden im gelesenen `src`-Baum | nach Abschnitt 5.3 implementieren |

Warum ein eigenständiger Client auf diesen Pfaden scheitert (inferred, nichts getestet): Die Registrierungs-Endpunkte erwarten die E2E-geschützten Request-Felder, die die App baut (`C45446JsB`); Passwort- und Wiederherstellungs-Calls brauchen Canonical-User-Credentials; die Passkey-Assertion braucht einen Plattform-Authenticator.

---

## 15. Vollständige Flows

### 15.1 Eine Nummer verifizieren, die bereits ein Konto hat

```
[User]            [Client]                                   [Server]
  │ enter number    │                                           │
  ▼                 ▼                                           │
            POST /v2/exist ───────────────────────────────────►│
                    │◄── methods, waits, second_factor_methods, │
                    │    passkey_auth_challenge, is_device_trusted
  passkey? ─yes──►  Credential Manager assertion                │
                    POST /v2/passkey_auth {credential} ────────►│
                    │◄── status, login, cred_token              │
  no                ▼                                           │
            POST /v2/code {method} ─────────────────────────────►│  OTP sent (sms/voice/flash/wa_old/email_otp)
  type OTP ──►  POST /v2/register {code, method} ───────────────►│
                    │◄── ok | fail(reason)                      │
   reason=security_code / second_code                           │
  PIN / password ─► POST /v2/register {security_code | #PWD_WA blob, method}
                    │◄── ok (login, lid, ent_access_token)      │
                    ▼                                           │
        optional: AddTrustedDeviceMutation | UntrustTrustedDeviceMutation(REREG)
        optional: passkey upsell -> StartRegister -> Credential Manager -> FinishRegister
  forgot PIN ─────► reset=<mode>, wipe_token (after wipe_wait) ─►│
```

### 15.2 Eine PIN und Wiederherstellungs-E-Mail setzen

```
[Client]  IQ get <2fa/> ───────────────► [Server]  <2fa>[<code/>][<email/>]
[Client]  IQ set <2fa><code>NNNNNN</code><email>x</email></2fa> ──► ok | error(code,text)
[Client]  Fetch2FAEmailStatusJob: IQ get <2fa/> until <email> present
[Client]  IQ get <2fa><code>NNNNNN</code></2fa> ──► <2fa><code/></2fa> = correct   (periodic reminder)
```

### 15.3 Ein Kontopasswort erstellen

```
[Client]  canonical credentials present? ── no ─► fail
[Client]  WaPasswordEncryptionKeyQuery ──► public_key (PEM), key_id (1..255)
[Client]  HOZ.A08: AES-GCM + RSA-PKCS1 wrap -> "#PWD_WA:11:<epoch>:<blob>"
[Client]  XfbWaCreatePasswordMutation {data:{encrypted_password}} ──► success
[Client]  (best effort) GetTwofaQuery / SetTwofaMutation {input:{twofa_enabled:true, device_id}}
```

---

## 16. Unknowns

| Thema | Grund |
|-------|--------|
| OPAQUE-Ciphersuite (Gruppe, id nach `VOPRF06-`), Byte-Layouts von KE1 / KE2 / KE3 und Envelope, AKE-Variante | nativ, nur als Disassembly von 4 Funktionen gelesen |
| Ob `libvoprf-ristretto.so` dieselbe additive Ed25519-Konstruktion ausführt wie `libvoprf-ed25519.so` (§6.4a) | in 2.26.36.1 nicht dekompiliert; im 2.26.49.6-Dekompilat als additiv aufgelöst (byte-identisch in 2.27.2.2), siehe §6.4a |
| Die genaue Unblind-Algebra von `computeSharedSecret` und ein etwaiges KDF-/Domain-Separation-Label in dessen Finalize-Schritt (§6.4a) | nicht vollständig aus dem `FUN_0010689c`-Dekompilat übertragen; später aufgelöst als `SHA-512(message \|\| unblindedSignature)` (2.26.49.6, unverändert in 2.27.2.2) |
| Bindung der `jvidispatch`-Indizes des verschlüsselten Backups an den `WESOpaque*`-Code | über Argumentform, nicht über Symbol |
| PBKDF2-Iterationszahl für die OPAQUE-KSF | als Parameter übergeben; `100000` ist der von den Java-Aufrufern übergebene Literalwert |
| Ob irgendein Pfad ein Passwort über OPAQUE für das Kontopasswort sendet | kein solcher Pfad gefunden; Wrapper hinter numerischem Dispatch können nicht ausgeschlossen werden |
| Responses von `XfbWa*`, `AccountLogin`, `AccountLogout`, `UntrustTrustedDevice` | Root und Felder nicht gelesen |
| Operationen ohne Call-Site (2.4) | Variablen und Responses unknown |
| Genaues Feld, das den `#PWD_WA`-Blob in `/v2/register` trägt | aus der Konstruktor-Reihenfolge abgeleitet |
| Bedeutung der von `/v2/exist` und `/v2/passkey_auth` zurückgegebenen Felder `login`, `lid` | Konsumenten nicht nachverfolgt |
| Effekt von `wipe_full` / `wipe_offline` auf dem Server | Client zeigt nur Text |
| Ob ein vertrauenswürdiges Gerät den Zweitfaktor überspringt | serverseitig; keine Client-Skip-Logik |
| Algorithmus des Wiederherstellungs-Schlüsselpaars (`N6T.A02`) | nicht gelesen |
| Rollen der Flags 8877, 31281, 28385 | nur Gates |
| Welcher OPAQUE-Stack (`libwhatsapp.so` vs. Vesta / `opaque-ke`) einen Live-Passwort-Login bedient (2.27.2.2) | beide im statischen Code vorhanden |
| Zweck und Live-Response von `GetAccountEmailStateQuery` / `GetAccountEmailsOptInQuery` (2.27.2.2) | nur Argo-Form |
| Tatsächlicher Traffic | nur statische Analyse |
