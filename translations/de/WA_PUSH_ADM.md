<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# WhatsApp Push-Benachrichtigungen und Amazon Device Messaging — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Android-Push-Zustellkanäle (FCM/GCM, Meta-FBNS-Preload, der entfernte Amazon-Device-Messaging-Pfad), Token-Registrierung und -Speicherung, die `urn:xmpp:whatsapp:push`-Config-IQs, Schlüssel zur Push-Payload-Verschlüsselung, Parsing eingehender Pushes (`nt`-Typen), per Push zugestellter Registrierungs-OTP, Logout-Push-Behandlung und was sich in 2.27.2.2 geändert hat

---

## 1. Überblick

WhatsApp Android empfängt Weck- und Inhalts-Pushes über bis zu drei Provider-Kanäle. Der persistente chatd-Socket (siehe `WA_NOISE_TRANSPORT.md`) trägt alle echten Stanzas; Push ist der Out-of-Band-Pfad, der einen gestoppten Client weckt, einen kurzen (optional verschlüsselten) Hinweis zustellt oder einen Registrierungs-OTP transportiert.

| Kanal | Provider | Client-Einstiegspunkt (2.27.2.2) | Vorhanden 2.27.2.2 | Tier |
|-------|----------|----------------------------------|--------------------|------|
| FCM (Log-Label `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | ja, Consumer und Business | `found` |
| FBNS (Log-Label `FBNS`) | Meta Facebook Notification Service, über eine vorinstallierte Meta-System-App | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), Token-Manager `X/20c` | ja, Consumer und Business; nur Client-Seite, der FBNS-Dienst selbst ist nicht in der APK | `found` |
| ADM (Amazon Device Messaging) | Amazon | keiner | **nein**: keine SDK-Klassen, kein Receiver, keine Permission, keine `assets/api_key.txt`; der String `adm` überlebt nur als Plattform-Enum-Wert der Push-Config (Abschnitt 4.3) | `found` (Abwesenheit) |
| HMS / Xiaomi / OPPO / vivo Hersteller-Push | diverse | keiner | nein, kein SDK-Paketpfad in irgendeinem smali-Verzeichnis; die einzigen `huawei`-Manifest-Einträge sind Launcher-Badge-Permissions (Abschnitt 2.3) | `found` (Abwesenheit) |

Push wird für vier Aufgaben genutzt (alle `found`, sofern nicht anders vermerkt):

| Aufgabe | Mechanismus | Abschnitt |
|---------|-------------|-----------|
| Wecken für Nachrichten / Anrufe | FCM-Datennachricht, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| Registrierungs-OTP | stille FCM-Datennachricht mit `registration_code`, zurückgespiegelt als `push_code` | 8 |
| Entsperren (Fallback-IPs, Config, Proxy-Liste) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` Abschnitt 5.3 |
| Logout- / Kontoentfernungs-Housekeeping | `LogoutPushManager` disable/re-enable, `<clear>`-Push-Config | 9 |

Querverweise statt Duplikation: Felder der Unblocking-Payload stehen in `WA_CENSORSHIP_CIRCUMVENTION.md` (gegen 2.26.41.6 geschrieben, Transporte dort als `ADM`, `GCM`, `FBNS` aufgeführt; Abschnitt 7 korrigiert das für 2.27.2.2); der `/v2/*`-Registrierungsablauf und die Platzierung von `push_token` stehen in `WA_ACCOUNT_SECURITY.md`; die Manifest-Export-Oberfläche (inklusive Entfernung des ADM-Receivers) steht in `WA_ACCOUNT_LESS_SURFACE.md`; Stanza-Namespaces in `WA_XML_STANZAS.md` (`urn:xmpp:whatsapp:push`, "Push-notification tokens").

Evidenzbasis: Research archive-Evidenz für 2.26.36.1 (Registrierungs-Push-Schleife, Cobalt-Querverweis), 2.26.38.10/2.26.41.6 (ADM-Key), 2.26.49.6 und 2.27.2.2 (ADM-Abwesenheit). Alles mit dem Tag `2.27.2.2 check` wurde für diesen Report direkt in den 2.27.2.2-apktool-Bäumen (Consumer und Business) erneut gelesen. Die gesamte Analyse ist statisch.

---

## 2. Manifest-Oberfläche (2.27.2.2)

### 2.1 Push-Komponenten

| Komponente | Typ | Exportiert | Gate | Hinweise |
|------------|-----|------------|------|----------|
| `com.whatsapp.infra.push.GcmListenerService` | service | nein | Intent `com.google.firebase.MESSAGING_EVENT` | FCM-Nachrichtensenke; erweitert `FirebaseMessagingService` (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | nein, `directBootAware` | `MESSAGING_EVENT` | Standard-Einstieg der Bibliothek, ebenfalls deklariert |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | nein | `BIND_JOB_SERVICE` | Job zum Token-Abruf / erneuten Senden der Config (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | ja | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, Meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | ja | keine; Kategorie `com.whatsapp` | Action `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | nein | keine | Registrare: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | nein | keine | Authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

Alle `found`, `2.27.2.2 check`. Business `com.whatsapp.w4b` trägt dieselbe Menge (gleiche Klassennamen, gleiches FCM-Projekt, Abschnitt 3.1).

### 2.2 Permissions

| Permission | Verwendung | Vorhanden |
|------------|------------|-----------|
| `com.google.android.c2dm.permission.RECEIVE` | FCM-Empfang (alte c2dm-Permission, weiterhin angefordert) | Consumer, Business |
| `android.permission.POST_NOTIFICATIONS` | Laufzeit-Permission für Benachrichtigungen ab Android 13 | Consumer, Business |
| `android.permission.WAKE_LOCK` | Wakelock für Push-Verarbeitung | Consumer |
| `android.permission.FOREGROUND_SERVICE*` | typisierte Foreground-Services | Consumer |
| `com.amazon.device.messaging.permission.RECEIVE` | ADM-Empfang | **abwesend** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | benutzerdefinierte ADM-Permission | **abwesend** (nicht mehr deklariert, siehe `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | alte benutzerdefinierte GCM-Permission | nicht vorhanden |

### 2.3 Abwesenheits-Prüfungen (2.27.2.2 check, `found`)

| Prüfung | Ergebnis |
|---------|----------|
| `assets/api_key.txt` (Amazon-ADM-JWT) | abwesend, Consumer und Business (kein `api_key*` in `assets/`) |
| smali-grep nach `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` | 0 Treffer, alle Verzeichnisse und Manifest |
| smali-grep nach `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` | 0 Treffer |
| `huawei` im Manifest | 3 Einträge, alle `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (Launcher-Icon-Badge, kein Push) |
| verbleibende Amazon-Strings | `com.amazon.venezia`-Installer-Allowlist (`X/JQo`, bei 2.26.49.6 von `X/J1l` rotiert) und `<queries>`-Eintrag `in.amazon.mShop.android.shopping` (Consumer Zeile 96, Business Zeile 100); beides hat nichts mit Push zu tun |

---

## 3. FCM-Registrierungspfad

### 3.1 Firebase-Identität (`found`, 2.27.2.2 check)

| Wert | Ressource (`res/values/strings.xml`) | Hinweise |
|------|--------------------------------------|----------|
| GCM-Sender-ID / Projektnummer `293955441834` | `gcm_defaultSenderId` | gleicher Wert in Consumer und Business |
| Firebase-App-ID `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | gleicher Wert in Consumer und Business |
| Firebase-Projekt-ID `whatsapp-messenger` | `project_id` | |
| Firebase-API-Key | `google_api_key`, `google_crash_reporting_api_key` | Wert hier nicht wiedergegeben (eingebetteter Key, nur per Adresse) |
| `firebase_analytics_collection_deactivated` = true | Manifest `<meta-data>` | Firebase-Analytics-Erfassung aus |

Dieselbe Projektnummer ist die Play-Integrity-Cloud-Projektnummer (Research archive-Evidenz 2.26.36.1, `setCloudProjectNumber`); siehe `WA_CLIENT_INTEGRITY.md`. Beide Builds liefern dieselbe Firebase-App-ID, daher registriert der Business-Client seinen Token unter der Consumer-Firebase-App (`found` in den Ressourcen; Effekt auf das Server-Routing `unknown`).

### 3.2 Token-Lebenszyklus (2.27.2.2 check, `found`, sofern nicht anders vermerkt)

| Schritt | Klasse (2.27.2.2) | Verhalten |
|---------|-------------------|-----------|
| Auslöser | `RegistrationIntentService` (Basis `X/1zU`, Work-Body `X/1zT`) | Job-Service; loggt `RegistrationIntentService/onHandleWork/finished`; unbekannte Intent-Action loggt `GCM: registration intent action was unknown` |
| Firebase-Init | `X/1zT` | `GCM: Init firebase success:` |
| Token-Abruf | `X/1zT` `blockThreadAndGetToken` | blockiert einen Worker-Thread auf dem Firebase-Task; Watchdog-Tag `gcm-get-token-stuck` (Timeout-Konstante `0x1e` = 30, Einheit nicht aufgelöst) |
| Token-Ergebnis | `X/OHd` | liest `registrationId` aus dem Ergebnis-Intent; loggt `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` |
| Persistieren | `X/OHd` | schreibt `c2dm_reg_id` (Token-String) und `c2dm_app_vers` (int, App-Version zum Registrierungszeitpunkt) |
| Neuer Token erkannt | `X/OHd` | loggt `GCM: sending client config due to new token`, setzt `saved_gcm_token_server_unreg` = true, bis der Server den Token hat, und sendet dann das Push-Config-IQ (Abschnitt 4) |
| Weitere Gründe zum erneuten Senden | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (Config wird erneut gesendet, wenn sich Mute-Zustand oder Call-Push-Payload-Version ändern) |
| Veralteter Token | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Sicherheitsfehler | `RegistrationIntentService.A04` | `SecurityException`, deren Nachricht `com.google.android.c2dm.permission.RECEIVE` oder `process is bad` enthält: loggt `GCM: security exception caught; switching to long-connect` und ruft `X/1e7.A03` auf (löscht GCM-Registrierungs-Prefs); der Client verlässt sich danach statt auf Push auf den persistenten Socket |

### 3.3 Wohin der Token geht (`found`, 2.27.2.2 check)

| Senke | Klasse | Wie |
|-------|--------|-----|
| Push-Config-IQ `<config>` für Plattform `gcm` | `X/E2r` (Consumer), `X/DIF` (Business) | Abschnitt 4 |
| Registrierung `push_token` (attestierte `/v2/*`-Aufrufe) | `X/O52` (RegistrationHttpManager) | liest `c2dm_reg_id`, legt `push_token` in die Request-Map (UTF-8-Bytes längengeprüft) |
| Logout-Push-Deaktivierung | `LogoutPushManager` | liest `c2dm_reg_id`; Log `/no gcm token available, skipping`, wenn leer |
| Multi-Account | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. Push-Config-IQs (`urn:xmpp:whatsapp:push`)

Der Namespace `urn:xmpp:whatsapp:push` ("Push-notification tokens") ist eines von 29 präfigierten Namespace-Literalen (`WA_XML_STANZAS.md`). In 2.27.2.2 wurden drei Builder gefunden (`found`); Stanza-Attributnamen sind Literale in den Buildern, die Response-Formen sind `unknown`.

### 4.1 Config setzen (`X/E2r.A00`, Business `X/DIF`)

Log-Zeile des Builders: `Sending config for platform:`. Knotenform (aus den Literalen des Builders rekonstruiert; Schema-artige Validatoren mit Min/Max-Bereichen):

| Element | Attribut / Kind | Typ / im Code gesehener Bereich | Bedeutung (wie benannt) |
|---------|-----------------|----------------------------------|-------------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | Request |
| Config-Kind (`config`) | `id` | String (der Token / die Registrierungs-ID) | Push-Registrierungs-ID |
| | `platform` | Enum `adm`, `fbns`, `gcm` | Provider-Kanal |
| | `pkey` | String, Bereich `0..` begrenzt | Schlüsselmaterial der Push-Payload (Abschnitt 5) |
| | `num_acc` | Integer bis 2^53-1 | Anzahl der Konten auf dem Gerät |
| | `app_mute` | Integer, Grenzen `0x40` / `0x400` gesehen | App-weites Mute-Einstellungs-Flag |
| | `settings` | Integer | Push-Einstellungs-Bitfeld (Semantik ungeklärt) |
| | `voip_payload_type` | Integer | Call-Push-Payload-Version (vgl. Log `calling push payload version`) |
| (Validator-Konstanten) | Enum aus 4 numerischen Strings und Enum `0`,`1`,`2` | | Bedeutung ungeklärt (Abschnitt 12) |

Welches Feld welchem Validator-Bereich zugeordnet ist, wurde aus den Builder-Konstanten gelesen; die genaue Attribut-/Kind-Verschachtelung wurde nicht Knoten für Knoten verfolgt (`inferred` für das obige Layout, `found` für die Existenz jedes Literals).

### 4.2 Config abrufen (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; Klasse `X/1od extends X/0T1` nimmt einen String (den Wert des Attributs `version`). `found`; der Response-Konsument wurde nicht verfolgt.

### 4.3 Config löschen (`X/Jyh`, Business `X/Buh`)

Log-Zeile `Sending clear config for platform:`; Knoten `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. Die Aufrufstelle liegt im Kontoentfernungs-Ablauf (`RemoveAccountActivity`, mit einem `MultiAccountRevokeAccount`-MEX-Aufruf in derselben Klasse; doc id `25846242091639661`, Research archive `Querys/mex/managed-account.md`). Übergeben wird `gcm`. Der Plattform-Validator für `clear` ist ein sortiertes Enum mit 14 Werten (`gcm` ist Index 6):

| Wert | Lesart (aus Namen `inferred`; im Code nicht dokumentiert) |
|------|------------------------------------------------------------|
| `fbns` | Meta FBNS (dieser Client) |
| `gcm` | Google FCM (dieser Client) |
| `apple`, `apple_dev`, `apple_inhouse` | iOS-APNS-Builds Produktion / Entwicklung / Enterprise |
| `ent` | Enterprise-Build |
| `fb` | App der Facebook-Familie |
| `smbi`, `smbi_dev` | iOS-Business-App Produktion / Entwicklung |
| `web` | Web-Push |
| `wns` | Windows Notification Service |
| `worki`, `worki_dev`, `worki_inhouse` | iOS-Varianten der Workplace-Familie |

`adm` ist **nicht** im `clear`-Enum, aber im Set-Config-Enum (4.1, 4.4). `found` für die Literale, `inferred` für jede Lesart in der rechten Spalte.

### 4.4 ADM-Überbleibsel (2.27.2.2 check)

Das Literal `adm` bleibt im Plattform-Enum der Set-Config (`X/E2r`, Werte `adm`, `fbns`, `gcm`), obwohl kein ADM-Client-Code ausgeliefert wird und das `clear`-Enum (4.3) kein `adm` hat. Status: `found` (das Literal); dass das Enum ein gemeinsames Server-Schema-Enum und kein lebender Client-Pfad ist, ist `inferred`. In den geprüften Bäumen wählt kein Codepfad `adm` aus.

---

## 5. Verschlüsselungsschlüssel der Push-Payload

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, `found` für die folgenden Fakten):

| Fakt | Detail |
|------|--------|
| Schlüssel | 32 Zufallsbytes (`const 0x20`), geloggt `PushEncryptionHelper/created new shared secret` |
| Speicherung | Pref `push:push_pkey_data` (als JSON-Array gespeichert, in `getSavedPKey` geparst; Parse-Fehler loggt `getSavedPKey failed to parse`) |
| Erzeugungszeit | Pref `push:push_pkey_generate_ts` |
| Ablauf | Schlüssel wird neu erzeugt, wenn älter als `0x9a7ec800` ms = 2.592.000.000 ms = **30 Tage** (`isKeyExpired yes`) |
| Server-Sync | `pKey hash mismatch with server` wird geloggt, wenn der vom Server gemeldete Hash abweicht; der Schlüssel wird als `pkey` im Push-Config-IQ gesendet (4.1) |
| Entschlüsselungs-Einstiegspunkte | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (Fehler: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (Multi-Account: probiert den pKey jedes inaktiven Kontos) |
| Wire-Layout | JSON-Objekt mit den Schlüsseln `payload`, `IV`, `tag` (gelesen in `X/O3E`) |

Cipher und KDF werden hier durch kein Literal benannt; AES-GCM ist aus den Feldnamen `IV`/`tag` `inferred` (gleiche Schlussfolgerung wie in `WA_CENSORSHIP_CIRCUMVENTION.md`). Die Beziehung zwischen dem `pkey`-Hash und den FCM-Feldern `enc_p/enc_iv/enc_c/enc_t` (Abschnitt 6.1) wurde nicht aufgelöst.

---

## 6. Eingehender Push

### 6.1 FCM-Datenschlüssel, die `GcmListenerService.onMessageReceived` liest (2.27.2.2 check, `found`)

| Schlüssel | Gruppe | Verwendung |
|-----------|--------|------------|
| `from`, `message_type`, `collapse_key` | FCM-Umschlag | reine FCM-Metadaten |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | FCM-Priorität | geloggt als `originalPriority`, `deliveredPriority`, `providerSentTime`; Guard `Invalid sent time:` |
| `pim` | WhatsApp | JSON `push_infra_metadata`; Schlüssel `pjid` wird gelesen; ungültiges JSON loggt `invalid push_infra_metadata:` |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | Push-ID, `ip`, Client-Session-ID (`sessionId`), Routing-Info (`routingInfo`), `notifyOnFailure` (Vergleich mit `"1"`) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | Batching / Timing; `pushTs` |
| `pn` | WhatsApp | vorhanden in 2.26.36.1 und 2.27.2.2 (Bedeutung ungeklärt) |
| `registration_code` | WhatsApp | Registrierungs-OTP (Abschnitt 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | Felder der verschlüsselten Payload (Flag `has encPayload` in den Logs) |
| `data_payload_title`, `data_payload_body` | WhatsApp | Anzeigetextfelder |
| `pf` | WhatsApp | geloggt als `pf=`; Bedeutung ungeklärt |

Log-Tags der Verarbeitung: `IncomingPushHandler/pushWait type=` mit Typ `group`, `1to1` oder `call` plus `heldMs` / `budgetMs` (ein zeitbudgetiertes Warten pro Push-Klasse); `PushProcessingReturnManager/waitForProcessing interrupted`; für die Push-Verarbeitung wird ein Wakelock gehalten (`acquiring push processing wakelock for`). Numerische Budgets nicht aufgelöst.

### 6.2 Handler- und Transport-Labels (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` loggt `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. Das Label ist `FBNS`, wenn der Push über den FBNS-Pfad kam, sonst `GCM`.

Geändert gegenüber 2.26.41.6 (`WA_CENSORSHIP_CIRCUMVENTION.md`: Transporte `ADM`, `GCM`, `FBNS`): Die Label-Menge in 2.27.2.2 ist **nur `FBNS` / `GCM`**; der String `ADM` ist im Handler nicht vorhanden (`found`, 2.27.2.2 check). Weitere Prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; Metrik-Schlüssel `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 `nt`-Payload-Typen (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Gelesene Payload-Schlüssel | Effekt |
|------|----------------------------|--------|
| `message` | `from_jid`, `display_name`, `sender_pn` | 1:1-Nachrichtenhinweis |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | Gruppennachrichtenhinweis |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | eingehender 1:1-Anruf |
| `voip_call_offer_group` | wie oben plus `group_jid` | eingehender Gruppenanruf |
| `call_terminate` | `call_id` | bricht einen ausstehenden Call-Push ab |
| `wfac_ban` | `decision` | Ban-Entscheidungs-Push (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | siehe `WA_CENSORSHIP_CIRCUMVENTION.md` Abschnitt 5.3 |
| `pre_reg`, `post_reg` | in eine Map mit `registration_code`, `content_title`, `content_text`, `push_payload` gebaut | Pushes der Registrierungsphase |
| `reserved_username_activation` | `version`, `event_id` | **neu in diesem Report**: Aktivierungshinweis für Username-Reservierung (Klasse `X/Mt5`, gebaut aus `nt`, `version`, `event_id`); vor dieser Prüfung weder im Research archive noch in anderen Docs; Vorhandensein in früheren Versionen nicht geprüft |
| alles andere | | geloggt als `PushPayloadParser/fromJSON unknown nt:` |

`reserved_username_activation` passt zum Username-Zustand `RESERVED` (`WA_USERNAME.md`), aber der serverseitige Auslöser und der Client-Konsument von `X/Mt5` wurden nicht verfolgt (`inferred`-Verknüpfung).

---

## 7. FBNS (Meta-Preload-Push)

FBNS ist der Client des Facebook Notification Service, den Meta-Apps über eine vorinstallierte System-App nutzen. WhatsApp enthält nur die Client-Seite (`found`, 2.27.2.2 check, Consumer `X/20c`, Business `X/1zr`).

| Punkt | Detail |
|-------|--------|
| Receiver | `WAFbnsPreloadReceiver`, exportiert, keine Permission; Wakelock-umwickelter Executor (`FBNSPreloadWakefulExecutor/Notification skipped` beim Verwerfen) |
| Register-Intent | `com.facebook.rti.fbns.intent.REGISTER` mit Extras `pkg_name`, `appid` |
| Ziel-Services | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (Meta/Oxygen-Preload), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (Paket `com.oculus.vrshell`; `com.oculus.horizon` wurde ebenfalls gematcht) |
| Token-Manager | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; Trace-Marker `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Fehler | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Server-Plattformwert | `fbns` (Set-Config-Enum und 14-Werte-Clear-Enum, Abschnitt 4) |

Ob irgendein ausgeliefertes Gerät den FBNS-Dienst für WhatsApp vorinstalliert hat und welcher gewinnt, wenn sowohl FCM- als auch FBNS-Token existieren, ist Laufzeit-/Serververhalten und `unknown`.

---

## 8. Registrierungs-OTP über Push

Der `/v2/*`-Registrierungsablauf kann den Verifizierungscode als stillen Push statt per SMS/Anruf zustellen. Die Android-Verknüpfung wurde auf 2.27.2.2 erneut verifiziert (`found`); Transportmechanik unterhalb des Android-Clients (Google Check-in, MCS, APNS) ist aus dem Cobalt-Referenzclient `inferred` und nicht in der APK enthalten.

| Schritt | Research archive-Evidenz 2.26.36.1 | 2.27.2.2 check |
|---------|--------------------------|----------------|
| Token angekündigt | `push_token` aus Pref `c2dm_reg_id` bei `/v2/exist` und attestierten Endpunkten (Klasse `I0R`) | `X/O52` liest `c2dm_reg_id`, legt `push_token` ab |
| OTP-Push | FCM-Datenschlüssel `registration_code` in `GcmListenerService` gelesen | gleicher Schlüssel in `GcmListenerService`; zusätzlich behandelt in `X/O3E` (Map `pre_reg`/`post_reg`), `X/F6r`, `X/0DE`, `X/OYW` |
| Pref-Brücke | `registration_push_notif_code` (Klasse `IP0`) | Pref-Name vorhanden in `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` |
| Übermittlung | `push_code` bei der Code-Anfrage, Pref nach dem Exist-Check geleert | Literal `push_code` in `com.whatsapp.registration.ui.task.RequestCodeRepository` |

Die Request-/Response-Parameteroberfläche und die `/v2/*`-Endpunkttabelle stehen in `WA_ACCOUNT_SECURITY.md`; die Research archive-Re-Verifikation von 2.27.2.2 fand für diese Oberfläche keine Verhaltensänderung gegenüber 2.26.49.6, nur rotierte Klassen-IDs. Ob `enc_p/enc_iv/enc_c/enc_t` den OTP umhüllen oder nur Metadaten, ist `unknown`.

### 8.1 Von Cobalt abgeleitete Mechanik (`inferred`, nicht ausgeführt, Research archive-Recherche 2.26.36.1)

| Stufe | Detail (aus der Cobalt-Java-Reimplementierung, nicht aus der APK) |
|-------|-------------------------------------------------------------------|
| Google Check-in | gzip-komprimiertes `AndroidCheckin`-Protobuf an Googles Check-in-Endpunkt liefert eine Geräte-ID und ein Security-Token |
| Firebase Installations | JSON-Request liefert eine bestätigte FID und ein Auth-Token (FID = 17 Zufallsbytes, führendes Nibble `0111`, URL-sicheres Base64, 22 Zeichen) |
| `c2dm/register3` | Form-POST mit `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` liefert den FCM-Registrierungs-Token |
| MCS-Stream | TLS zu `mtalk.google.com:5228`, Versionsbyte `41`, Frames `[tag][varint len][protobuf]`, Tags `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; Heartbeat alle 10 Minuten; der OTP kommt als `DataMessageStanza`-`app_data`-Eintrag `registration_code` an |
| iOS APNS | Topics `net.whatsapp.WhatsApp(.voip)` und `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP in einem NOTIFICATION-JSON-Feld `regcode`; Geräteaktivierung mit einer geleakten FairPlay-Kette (nur Cobalt, kein iOS-Code in dieser APK) |

Nichts davon ist `tested`; die APK enthält den Google-Check-in-/MCS-Client nicht (er liegt in Google Play Services) und enthält keinen APNS-Code.

---

## 9. Logout- und Multi-Account-Push-Behandlung

| Punkt | Detail | Tier |
|-------|--------|------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | deaktiviert beim Soft-Logout den GCM-Push für das Konto (`disable`), aktiviert ihn beim Revert wieder; wartet auf XMPP-Reconnect (bis zu 5000 ms, `awaitXmppReconnect`); loggt Push-Parameter: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; überspringt, wenn xmpp nicht verbunden oder kein Token (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; 2.26.41.6 Research archive: `WA_ACCOUNT_SECURITY.md` |
| Kontoentfernung | `RemoveAccountActivity` sendet `<clear platform=gcm>` (4.3) | `found` |
| Multi-Account hinzufügen | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Inaktive Konten | `decryptPushPayloadForInactiveAccounts` probiert den pKey jedes inaktiven Kontos | `found` |

Die Push-Config trägt `num_acc`, der Server erfährt also die Anzahl der Konten auf dem Gerät (`inferred` aus dem Attributnamen).

---

## 10. Lokale Speicherung

| Datei / Pref | Schlüssel | Wert | Eigentümer | Tier |
|--------------|-----------|------|------------|------|
| WhatsApp-Prefs (Dateiname nicht aufgelöst; gelesen über `X/0Eo.A02`) | `c2dm_reg_id` | FCM-Registrierungs-Token | WhatsApp | `found` |
| | `c2dm_app_vers` | App-Version zum Token-Zeitpunkt | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | Token vom Server noch nicht bestätigt | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | FBNS-Token und Buchführung | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | Payload-Schlüssel und Erzeugungszeit | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | Zustell-Buchführung | WhatsApp | `found` |
| | `registration_push_notif_code` | empfangener Registrierungs-OTP (nach Verwendung geleert) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | gecachter FCM-Token (Firebase-IID-Store) | Firebase-SDK, nicht WhatsApp-Code | `found` (2.26.47.x-Geräte-Dump) |
| `com.google.firebase.messaging.xml` | Init-Flag | | Firebase-SDK | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | Firebase-Install-ID, Auth-Token-Cache | | Firebase-SDK | `found` (2.26.47.x-Geräte-Dump) |

Werte werden hier nicht festgehalten. Querverweis: `WA_LOCAL_STORAGE.md` (Prefs-Inventar). Löschen: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) entfernt `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg`.

---

## 11. Amazon-Device-Messaging-Historie und Änderungen in 2.27.2.2

### 11.1 ADM-Zeitleiste

| Version | Consumer `com.whatsapp` | Business `com.whatsapp.w4b` | Tier | Quelle |
|---------|-------------------------|-----------------------------|------|--------|
| 2.26.36.1 | kein `api_key.txt` | nicht geprüft | `found` | Research archive |
| 2.26.38.10 | **neu** `assets/api_key.txt` (einziges neues Text-Asset ggü. 36.1); ADM-SDK-Klassen `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; String `com.amazon.venezia` | n/a | `found` | Research archive |
| 2.26.39.3 (Business) | | `api_key.txt` abwesend | `found` | Research archive |
| 2.26.41.6 | `api_key.txt` weiterhin vorhanden (gleiche JWT-Form) | | `found` | Research archive |
| 2.26.49.6 | **weg**: kein `api_key.txt`, keine ADM-Klassen (smali-grep + Klassensuche über 125.173 Klassen), keine ADM-Permission oder -Receiver | 2.26.49.5 sauber | `found` | Research archive-Re-Verifikation 2026-12-10 |
| 2.27.2.2 | weiterhin weg (Prüfung dieses Reports, Abschnitt 2.3) | weiterhin weg | `found` | 2.27.2.2 check |
| 45.10 bis 48.10 | Entfernungsversion zwischen 41.6 und 49.6 | | `unknown` | nicht geprüft |

### 11.2 Was der ADM-Key war (historisch, 38.10 / 41.6)

`assets/api_key.txt` war ein kompaktes JWT (`RSA-SHA256`, Issuer Amazon, Typ `APIKey`), das das ADM-SDK für die Registrierung benötigt (`ADM.startRegister()` liest es). Es ist öffentliche Client-Konfiguration, kein Geheimnis: Paket `com.whatsapp`, eine Amazon-OAuth-Client-ID, App-Familien-/App-/App-Varianten-IDs, Endpunkte `https://www.amazon.com/ap/oa` (Authz) und `https://api.amazon.com/auth/o2/token` (Token-Austausch), plus das SHA-256 des Signaturzertifikats von WhatsApp (`appsigSha256`), das es an die APK bindet. `found` für die dekodierten Felder (Research archive, 38.10 und 41.6); die Signatur und das rohe JWT werden nicht gespeichert.

Zweck: Push auf Amazon-Geräten (Fire-Tablets/-Phones, Amazon-Appstore-Installationen) ohne Google Play Services. Das ist aus der Standard-ADM-Integration (`api_key.txt` + `ADMMessageReceiver`) `inferred` und bleibt `inferred`; es ist nichts mehr übrig, wogegen man es testen könnte. Es war keine "Login with Amazon"- oder Shopping-Integration (`business_has_shopping_flow` / `fab_shopping` sind davon unabhängige Business-Commerce-Flags). In diesem Zyklus wurde nur der Consumer-Build mit dem Key ausgeliefert; die Nur-Consumer-Aussage in `Etc/wa-vs-business-comparison.md` 38.10 gilt nicht mehr (in 2.27.2.2 hat keiner der beiden Builds ADM).

### 11.3 Was sich geändert hat, in einer Tabelle

| Bereich | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Tier |
|---------|-----------|-----------|----------|------|
| ADM-Key-Asset | vorhanden | abwesend | abwesend | `found` |
| ADM-SDK-Klassen / Receiver | vorhanden | abwesend | abwesend | `found` |
| Benutzerdefinierte Permission `RECEIVE_ADM_MESSAGE` | deklariert | nicht erneut gelistet | **nicht deklariert** | `found` |
| Transport-Labels eingehender Pushes | `ADM`, `GCM`, `FBNS` | nicht erneut gelesen | `FBNS`, `GCM` | `found` (41.6 laut `WA_CENSORSHIP_CIRCUMVENTION.md`, 2.27.2.2 laut dieser Prüfung) |
| Plattform-Enum der Push-Config | nicht gelesen | nicht gelesen | `adm`, `fbns`, `gcm` (Literal `adm` bleibt) | `found` |
| FCM-Komponenten | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | nicht erneut gelesen | gleiche Menge, gleiche Namen | `found` |
| FCM-Sender- / App-ID | `293955441834` | bestätigt (`push-registration`) | gleich | `found` |
| `PushPayloadParser`-`nt`-Menge | 9 Werte (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | nicht erneut gelesen | diese 9 plus `reserved_username_activation` | `found` |
| Obfuskierte IDs | Handler für eingehende Pushes `C28912ChD`/`CLl`-Parser (wie in `WA_CENSORSHIP_CIRCUMVENTION.md` benannt) | | `X/O3E` (Business `X/QMF`) | rotiert pro Build |
| Registrierungs-Klassen-IDs | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | rotiert pro Build |

---

## 12. Wichtige Abgrenzungen

| Nicht verwechseln | Mit | Unterschied |
|-------------------|-----|-------------|
| ADM-Plattform-Literal `adm` (weiterhin vorhanden) | funktionierende ADM-Unterstützung | das Literal ist ein Schema-Enum-Wert; kein ADM-Client-Code, kein Key und kein Manifest-Eintrag wird ausgeliefert |
| FCM-Token (`c2dm_reg_id`) | `push:push_pkey_data` | der Token adressiert das Gerät bei Google; pkey ist ein 32-Byte-Payload-Schlüssel auf App-Ebene, der alle 30 Tage rotiert wird |
| Log-Label `GCM` | altes GCM | das Label ist historisch; der Dienst ist Firebase Messaging (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS läuft über einen Meta-Preload-Dienst (`PreloadedFbnsService`, Oculus `VrFbnsService`); FCM über Google Play Services |
| `registration_code` (Push-OTP) | SMS-/Anruf-OTP | der Push-OTP wird über FCM zugestellt und als `push_code` übermittelt; Endpunkte unverändert |
| Push-Feld `fbips` | `<ib><fbip>`-Stanza und `media_conn` `fallback_*` | unterschiedliche Träger, siehe `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Firebase-Dateien `FirebaseHeartBeat`/`PersistedInstallation` | WhatsApp-Prefs | Artefakte eines Drittanbieter-SDK, kein WhatsApp-Code |
| Push-Config-`clear` mit `platform=gcm` | Kontolöschung | clear entfernt die Push-Registrierung für diese Plattform (Kontoentfernungs-Ablauf), nicht das Konto |

---

## 13. Ende-zu-Ende-Ablauf

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. Hinweise / Grenzen

- Nur statische Analyse (smali-/Manifest-/Ressourcen-Reads der 2.27.2.2-apktool-Bäume plus Research archive-Evidenz). Kein Traffic mitgeschnitten, nichts `tested`, kein Live-Push, keine Serverinteraktion.
- Versions-Tags: Research archive-Evidenz wird mit ihrer eigenen Version geführt (2.26.36.1 Registrierung und Cobalt, 2.26.38.10 / 2.26.41.6 ADM-Key, 2.26.49.6 Abwesenheit). Die Header-Version 2.27.2.2 ist die neueste Version, gegen die diese Seite tatsächlich geprüft wurde; die mit `2.27.2.2 check` markierten Aussagen wurden in den Consumer- und Business-Bäumen erneut gelesen. Obfuskierte IDs (`X/O3E`, `X/NtU`, `X/E2r`, ...) gelten nur für 2.27.2.2.
- Es werden keine Schlüssel, Tokens, Credentials, Geräte-IDs oder Kontodaten wiedergegeben; der Firebase-API-Key und das Amazon-JWT werden nur per Adresse referenziert. Firebase-Projektnummer, App-ID und Projekt-ID sind öffentliche Client-Kennungen.
- In diesem Durchlauf nicht erneut verifiziert: die von Cobalt abgeleitete Mechanik für Google Check-in / FIS / MCS / APNS (Abschnitt 8.1); die Serialisierung der Registrierungs-Requests `/v2/*`; die genaue Knotenverschachtelung der Push-Config.
- Serverseitiges Verhalten (Provider-Wahl, Priorität, Batching, wie `pkey` verwendet wird, Push-Timeouts) ist aus der APK nicht beobachtbar.

Unbekannte / unverifizierte Punkte:

| # | Punkt | Warum |
|---|-------|-------|
| 1 | Version, in der ADM-Key, -Klassen und -Receiver entfernt wurden (zwischen 2.26.41.6 und 2.26.49.6) | Zwischen-Builds 45.10 bis 48.10 nicht geprüft |
| 2 | Warum `adm` im Plattform-Enum der Push-Config bleibt (veraltetes Schema vs. lebender Serverwert) | kein Codepfad gefunden, der es auswählt; Lesart ist `inferred` |
| 3 | Cipher, KDF und genaue Verwendung von `pkey` für die Entschlüsselung von `payload`/`IV`/`tag` sowie die Beziehung zu FCM `enc_p/enc_iv/enc_c/enc_t` | Entschlüsselungs-Body in `X/O3E` nicht verfolgt; AES-GCM ist aus Feldnamen `inferred` |
| 4 | Bedeutung der Validator-Enums im Set-Config-Builder (4 numerische Strings, `0`/`1`/`2`) und der Bitlayouts von `settings` und `app_mute` | Konstanten gelesen, Semantik nicht aufgelöst |
| 5 | Semantik der FCM-Schlüssel `pn`, `pf`, `er_ri`, `ip` sowie von `pim`/`pjid` (`push_infra_metadata`) | nur Namen und Reads |
| 6 | Wartebudgets pro Push-Klasse (`group`, `1to1`, `call`) und die Einheit des `0x1e`-Token-Abruf-Watchdogs | numerische Konstanten nicht aufgelöst |
| 7 | Ob irgendein Gerät Pushes tatsächlich über FBNS zustellt (und dessen Vorrang vor FCM) | Laufzeit- / Serververhalten |
| 8 | Serverseitiger Effekt, dass die Business-App unter der Consumer-Firebase-App-ID registriert | gleiches Projekt in beiden Builds, Routing nicht beobachtbar |
| 9 | Client-Konsument und Server-Auslöser von `reserved_username_activation` (`X/Mt5`) und ob das `nt` vor 2.27.2.2 existierte | nur Parser-Literal und Konstruktor gelesen; 2.26.49.6 nicht erneut geprüft |
| 10 | Response-Formen der Push-Config-IQs get/set/clear | nur Builder, kein Response-Parser verfolgt |
| 11 | Google Check-in / FIS / MCS und die gesamte APNS-Seite | von Cobalt abgeleitet (`inferred`), in der APK nicht vorhanden |
| 12 | Plattform-Enum-Lesarten der 14 `clear`-Werte (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | aus Namen abgeleitet, im Code nicht dokumentiert |
