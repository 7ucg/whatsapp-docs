<!-- src-sha1: a7ee1f8f6bfd4694f57a15a87eba4eb39ea11454 -->
# WhatsApp WAM Analytics — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-23
**Umfang:** Android WAM ("WhatsApp Metrics") Telemetrie — Event-Modell (Event-IDs, Felder, Kanäle REGULAR / REALTIME / PRIVATE / Kanal 3), Java-Logging-Pipeline, Sampling und Gewichte pro Event, native Laufzeit (`libwhatsapp.so`), gemeinsame Attribute, Buffer auf der Festplatte, WAM-Wire-Format, regulärer Upload (`w:stats` IQ), privater Upload (Credential-IQ + separater Transport), `wam_daily` und der tägliche Cron, Private-Stats-IDs und Rotation, Privacy-Handling, Feature-Flags, bemerkenswerte Event-Familien, Baileys-Vergleich, was unbekannt bleibt

---

## 1. Was WAM in diesem Build ist

WAM ist eine clientseitige Metrik-Pipeline: typisierte Events werden in Java erzeugt (oder aus nativen Call-Stats konvertiert), gesampelt, an eine native Laufzeit übergeben, die sie in binäre Buffer unter `files/wam/` serialisiert, und zum Server hochgeladen. Es handelt sich ausschließlich um ausgehende Telemetrie. Nichts im Chat-Protokoll hängt davon ab. Alle Aussagen beruhen auf statischer Analyse der dekompilierten APK (`versionCode 264100600`) sowie den nativen Strings von `libwhatsapp.so` und dem Layout von Buffer-Dateien, die in einem App-Datenverzeichnis dieses Builds gefunden wurden. Tiers: **found** = im Code oder in einer Buffer-Datei gelesen, **inferred** = abgeleitet, **unknown** = statisch nicht auflösbar. Obfuskierte Namen sind pro Build unterschiedlich und wurden in 2.26.41.6 aus stabilen Strings neu aufgelöst (Log-Strings, `wam_*`-Eventnamen, IQ-Attributwerte).

| Entität | Name in 2.26.41.6 | Rolle |
|--------|----------------|------|
| Event-Basisklasse | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`; abstrakt `getFieldsMap()` (numerische IDs), `getFieldsMapForFalco()` (Namen), `getEventNameForFalco()`, `validate()` |
| Sampling-Tupel | `C036300x` | Gewichtsstufen; `A00` ist das vom Sampler verwendete Gewicht |
| Sampling-Resolver | `C0Fg` + `C06580Fh` | Override des Gewichts pro Event aus Prefs `field-stats-events-sampling` |
| Logger (WAM-Runtime-Fassade) | `C06650Fo` (`InterfaceC06640Fn`); `C40098Hdb` fächert zu ihm und zum Java-Falco-Logger `C40099Hdc` auf | `CNW` Post, `CNI` Post mit Sampling, `CXW` Flush, `CUj` Reset, `CXZ` Flush und Warten (2500 ms); Init in `RunnableC29323CoA` Case 33 |
| JNI-Brücke | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` Java zu Native, `jnidispatch*` Native zu Java |
| Gemeinsame Attribute | `C06590Fi` (`CYl(value, attrId, channel)`), Init in `RunnableC29340CoR` Case 0 | globale Attribute pro Kanal |
| AB-Props-Handler | `C28894Cgv` | parst `<props>` inkl. `event_code` / `sampling_weight` |
| Daily Event | `C0Fp` (`wam_daily`, id 1158) | Geräte- und App-Zustand |
| Daily Cron | `C28643Ccj` (`WamDailyEventDailyCron`), Alarm in `BEL` (`DailyCronAction`) | baut und postet `C0Fp` |
| Call-Event | `com.whatsapp.fieldstats.events.WamCall` (id 462) | aus nativen Call-Stats erzeugt, gepostet von `C24895Anr` |
| Native Laufzeit | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | Buffer, IDs, Uploads |

### 1.1 2.27.2.2-Refresh (2026-12-31, partielle Re-Verifikation)

Der Header bleibt bei 2.26.41.6: Nur die hier genannten Aussagen wurden gegen den apktool-Baum von 2.27.2.2 (consumer, versionCode 270200200) und das Research archive (`Protocols/wam-analytics`, `Protocols/wam-daily`, "2.27.2.2 re-verification") neu geprüft; alles andere ist weiterhin der Stand von 2.26.41.6 und enthält keine 2.27.2.2-Aussage. Nur statisch, nichts live getestet. Die obfuskierten IDs wurden erneut rotiert; Handles in 2.27.2.2, jeweils per String oder Verhalten neu aufgelöst (found):

| Rolle | 2.26.41.6 | 2.27.2.2 | Aufgelöst über |
|------|-----------|----------|-------------|
| Event-Basisklasse | `C0Fc` | `X/0Ef` | abstrakte `getEventNameForFalco` / `getFieldsMap` / `getFieldsMapForFalco` / `getFieldsMapForLogging`, `DEFAULT_SAMPLING_RATE` |
| Sampling-Tupel | `C036300x` | `X/00Y` | Konstruktor `(a,b,c,flag)` delegiert an `(a,b,b,c,flag)`, Felder `A02,A01,A00,A03`; `A00 = b` ist weiterhin das Sampler-Gewicht; `DEFAULT_SAMPLING_RATE` weiterhin `(1,20,20)` |
| Sampling-Resolver | `C0Fg` + `C06580Fh` | `X/0Ek` (`A00(00Y,int,bool)`), Prefs-String in `X/0El` | "(sampled with weight " / "(dropped)" in `X/0RI.A02` |
| Logger / Post-Pfad | `C06650Fo`; Runnable `X.1Fc` | `X/0RI`; Runnable `X/1P6` | "Unsupported channel type: ", `wam-event/`, Channel-3-Allowlist-Test, `0RI.A0I`-Latch |
| Channel-3-Allowlist | `AbstractC38512Gog` | `X/GL3` (`A00` 3 IDs, `A01` 5 IDs) | dieselben 8 IDs wie die 8 Channel-3-Events |
| Runtime-Init-Config | `RunnableC29323CoA` Case 33 | `X/Of3` | Keys `platform_code` ... `enable_ps_upload_v2`, "WAJContextInitWAMRuntime" |
| Gemeinsame Attribute | `C06590Fi` / `RunnableC29340CoR` | `X/OhJ` (`A01(…, attrId)`) | Attr 17 = `"2.27.2.2"`, 21 = `true`, 0x315d-Gate |
| Daily-Event / Cron / Alarm | `C0Fp` / `C28643Ccj` / `BEL` | `X/MpA` / `X/OWS` / `X/Mkp` | id 1158, `WamDailyEventDailyCron`, `com.whatsapp.action.DAILY_CRON` |

Unverändert in 2.27.2.2 (found): `JniBridge` (30 nicht-native `jnidispatch*`-Dispatcher mit Rümpfen, 49 `native jvidispatch*`), `WamCall` und `WamJoinableCall` als einzige verbliebene Klassen in `fieldstats.events`, `serialize`-Stubs, die `NullPointerException("serialize")` gegen ein leeres Sink-Interface (`X/3nl`) werfen, kein `libwamsys.so`. Native Strings von `libwhatsapp.so` weiterhin vorhanden (nur Präsenz, kein Byte-Diff möglich): `WAMBeacon`, `no-enough-storage`, `wamt-o`, "buffer/rotated stream id", `wam-metadata`, `WAMMetadataPSIDProfile`, `WAMMetadataPrivateCredential`, `WAMPSIDProfileRotatePSID`, "invalid rotationInDays", `RTPS`, die Private-Stats-Key-Strings aus 2.3 (`default_ps_id`, `id_pre_metrics`, `id_ttl_daily/weekly/monthly/90_days`, `group_exit_experience_id`, `group_safety_check_id`), "beginning upload v2", `WAGAggregation`, Credential-Strings von privatestats ("renewing", "401, no more endpoints", "Invalid signature received from server").

Geändert in 2.27.2.2 (Details inline): Anzahl der Event-Klassen 1008 auf 1000 (2.2), `wam_daily`-Populatoren 28 auf 32 (11.2), Runtime-Init-Keys `enable_extra_logging` / `enable_aggregation` / `aggregation_config` nicht mehr von Java gesetzt (4), `wam_daily`-Schema reicht bis Wire-ID 380 und 96 verschiedene `sg_*`-Falco-Keys (11.4).

Nicht WAM, nicht verwechseln (siehe 17): der Java-seitige Falco-Schattenlogger (`C40099Hdc`, `FFLogger`), der Crash- und Log-Uploader mit Tag `wam-event/<name>`, ACS-Tokens für andere Projekte, und das Wort `fieldstats`, das von nativen Call-Stats verwendet wird (`prepare_wa_call_fieldstats`).

Client-Integritätssignale, die innerhalb von WAM transportiert werden (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, Attribute 6251 und 10255), sind in [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) beschrieben und werden hier nur referenziert.

---

## 2. Event-Modell

### 2.1 Event-Klasse (`C0Fc`)

Jedes Event ist eine generierte Klasse; der Konstruktor ist `super(code, samplingTuple, bufferChannel, psId)`, z. B. `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| Member | Bedeutung | Tier |
|--------|---------|------|
| `code` | numerische Event-ID (1158 für `wam_daily`, 460 `wam_login`, 462 `wam_call`, 854 `wam_message_send`) | found |
| `samplingRate` | `C036300x(a, b, c, flag)` wird gespeichert als `A02=a, A01=b, A00=b, A03=c`; der Sampler verwendet `A00 = b`. Standard `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3, siehe 2.2 | found |
| `psId` | `-1` = nicht privat; andernfalls ein Private-Stats-Key-Hash, siehe 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | numerische Feld-ID auf Wert (an Native übergeben) / snake_case-Name auf Wert | found |
| `validate()` | Liste von Verstößen (`.nonnull`-Regeln u. ä.), siehe 3.2 | found |
| `serialize(C3T8)` | Rumpf ist `throw new NullPointerException("serialize")`; Serialisierung erfolgt nativ | found |
| `getFieldsMapForLogging()` / `writeFieldsForFalco(...)` / `getHasFalcoFieldWriter()` | zusätzliche Member der Event-Klassen in 2.27.2.2 (`X/0Ef`, `X/MpA`); ob sie in 2.26.41.6 existierten, ist unknown | found (2.27.2.2) |

Felder verwenden Java-Boxed-Typen (`Boolean`, `Integer`, `Long`, `Double`, `String`). Enums und Timer werden als Integer übertragen (inferred aus dem Attribut-Setter, der nur null / String / Integer / Long / Double / Boolean akzeptiert). `wam_daily` hat 218 numerische Slots und 205 benannte Slots (13 numerische Slots sind null-only), identisch zur früheren Zählung in 2.26.35.8.

### 2.2 Kanäle

| `bufferChannel` | Events (geparst) | Name (Labels inferred; Java verwendet reine Ints) | Tier |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (benötigt eine Private-Stats-ID, siehe 2.3) | found |
| 3 | 8 | anonyme Realtime-Private-Stats, "RTPS" in nativen Log-Strings (Label inferred) | found / inferred |

Insgesamt geparst: 1.008 Event-Klassen mit eindeutigen IDs (2.26.41.6). (Geändert in 2.27.2.2: `rg -l getEventNameForFalco smali*` liefert 1.000 Dateien, 995 davon definieren die Methode; die Aufteilung pro Kanal wurde nicht neu abgeleitet, daher bleiben die Zahlen 824 / 8 / 168 / 8 oben Stand 2.26.41.6 und das Delta 1.008 auf 1.000 ist nur eine Zähländerung, found für die 2.27.2.2-Seite.) Das Mapping wird unverändert an Native weitergegeben (`jvidispatchIIIIIOO` Channel-Argument 0..3). Jeder andere Wert wirft `IllegalArgumentException("Unsupported channel type")`.

REALTIME-Events (IDs): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

Channel-3-Events: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01` verwirft ein Channel-3-Event, sofern dessen Code nicht in zwei hartcodierten Arrays steht (`AbstractC38512Gog.A00` 3 IDs, `A01` 5 IDs). Diese 8 IDs sind genau die 8 Channel-3-Events, sodass die Prüfung in diesem Build nichts verwirft (inferred aus den ID-Mengen). (2.27.2.2: weiterhin gültig, `X/GL3.A00` = 5164, 7312, 7352 und `A01` = 5712, 7956, 6160, 7350, 6158, aus den Event-Klassen aufgelöst; diese acht Events tragen weiterhin Kanal 3; found.)

### 2.3 Private-Stats-IDs (`psId`)

| `psId` (int) | Key-String in der nativen Profildatei | Rotation (Tage) | Events | Tier |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | keiner (nicht privat) | – | 832 (regular + realtime) | found |
| `0` | `none` (globales Buffer-Feld 6005 enthält den String `none`) | – | 94 (86 privat + 8 Channel 3) | found; Mapping "none" inferred |
| `113760892` | `default_ps_id` | nie (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | nie (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

Key-Strings und Rotationstage wurden aus den acht `WAMMetadataPSIDProfile-*`-Dateien gelesen (siehe 6.3), die Event-Zahlen aus den Event-Klassen. (2.27.2.2: alle acht Key-Strings weiterhin in `libwhatsapp.so` vorhanden; psIds 56300709 `wam_ps_app_launch` und 37887164 `wam_clock_skew_difference_t` in den Event-Konstruktoren erneut gelesen; Zahlen pro psId nicht neu abgeleitet. `wam_ps_app_launch` sampelt jetzt `(1,200,1000)`, also Gewicht 200; found.)

### 2.4 Gewichte im Gesamtkatalog

Effektives Schema-Gewicht `A00` pro Event (das Event wird mit Wahrscheinlichkeit 1/Gewicht behalten, und das Gewicht wird mit dem Event gespeichert):

| Gewicht | Events | Typische Vertreter |
|--------|--------|-----------------|
| 1 (immer) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, alle Events mit `DEFAULT_SAMPLING_RATE` (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

Das Gewicht ist kein Feature-Schalter: Der Server kann es pro Event überschreiben (8.2). Ein Event mit build-konstantem Gewicht wurde nicht eingeordnet. (Die Klassen sind der Katalog von 2.26.41.6; Stichproben in 2.27.2.2 stimmen überein: `wam_message_send` 5, `wam_ui_action_real_time` 10, `wam_call_stanza_receive` 1000, `wam_login` auf `DEFAULT_SAMPLING_RATE`, `wam_sign_credential` Gewicht 1; found. Klassengrößen nicht neu gezählt.)

---

## 3. Java-Logging-Pipeline

### 3.1 Post-Pfad

`CNW` = `CNI(event, null, false)`: Gewicht auflösen (8.1), die Channel-3-Allowlist ausführen (`A01`), dann den Runnable `X.1Fc` auf dem WAM-Executor ausführen (`C06600Fj.A01`):

| Schritt | Verhalten | Tier |
|------|-----------|------|
| Runtime-Latch | `C06650Fo.A0K` (`CountDownLatch`) blockiert den Executor, bis die gemeinsamen Attribute initialisiert sind ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| Validierung | `event.validate()` läuft nur für Kanäle 0 und 1 (nicht für die Validierungs-Event-Klasse `C40251kT`). Jeder Verstoß wird zu einem `wam_wam_validation_error_event` (id 5560) mit dem betroffenen Event-Code, einem zufälligen Session-Wert und `;`-verketteten Regelteilen | found |
| Logger-Modi (`A04`) | `3`: schreibt für Codes in einer konfigurierten Menge `traceIdInt` (zufällige 64-Bit-Zahl) per Reflection ins Event; `10`: für Events, die `C06630Fm` passieren (Falco-Migrationsbatch 1..16, nicht auf einer Deny-Liste), schreibt `dedupKey` (zufällige 64-Bit-Zahl); `1` / `3`: postet zusätzlich ein Falco-Event (`_test$<name>` / `<name>_shadow`) | found |
| Dispatch | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)`, nachdem sichergestellt wurde, dass die Library geladen ist | found |
| Log-Upload-Trigger | AB-String-Prop **31314** enthält `"code:N;code:M"`; wenn `Random.nextInt(N)==0` für den geposteten Code, wird der Crash- und Log-Reporter angewiesen, Gerätelogs mit dem Tag `wam-event/<falco name>` hochzuladen. Das lädt Logs hoch, nicht den WAM-Buffer | found |

`dedup_key` und `trace_id_int` sind Felder des Event-Schemas (vorhanden in `wam_login`, `wam_app_launch`, `wam_message_send`); sie sind pro Event zufällig und keine Nutzer-Identifikatoren (inferred aus dem Generator).

### 3.2 Validierungsregeln

In `C0Fp` (`wam_daily`) wird das Feld `ai_widget_installed` immer als Verstoß gemeldet, weil kein Java-Member dahintersteht (Regel `daily .nonnull`), ebenso `default_after_read_enabled`, wenn dessen Member null ist. Konsequenz (inferred): jedes tägliche Event auf Kanal 0 erzeugt zusätzlich Validierungs-Events (id 5560). (2.27.2.2: `X/MpA.validate()` baut den `.nonnull`-Verstoß für `ai_widget_installed` weiterhin bedingungslos und für `default_after_read_enabled`, wenn null; found.)

### 3.3 Flush- und Lifecycle-Trigger

| Trigger | Aufruf | Native Operation | Tier |
|---------|------|-----------|------|
| Connection-Handler verbunden | `C0A4.BvO` -> `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| Verbindung wird aufgebaut / getrennt | `BvP`, `BvQ` -> `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| Offline-Nachrichtenverarbeitung abgeschlossen (`XmppStateManager/offlineProcessComplete`, löscht auch `C0A2.A07`) | `BvR` -> `CXW(false)` nur bei AB-Prop **9654** | `jvidispatchIO(10, ctx)` (aktive Buffer flushen) | found |
| Expliziter Flush | `Bba()` -> `CXW(true)`; `CXZ()` flusht und wartet bis 2500 ms | `jvidispatchIO(10, ctx)` | found |
| Call-Ende | `C24895Anr.A02` postet `WamCall`, dann `Bba()` wenn der Call geflaggt ist oder AB-Prop **16047** | Flush | found |
| Neu-Registrierung / Konto-Entfernung | `C25100xS` ("RegistrationManager/reregister/rm-me") -> `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

Das Zustandsargument 0/1 ist der XMPP-Verbindungszustand, gespiegelt in die nativen Transporte (Log-String "wameta/transport/status - %d"). (2.27.2.2: Flush bei Abschluss der Offline-Verarbeitung weiterhin durch AB-Prop 9654 gesteuert, `X/0RI.C5L`; `CXZ`-Wartezeit 2500 ms weiterhin `0x9c4` in `X/0RI`; found.) Die Bedeutung von 0 = verbunden stammt aus dem Callback-Mapping, nicht aus nativem Code (inferred). `C0A2.A04`-Zustände: 1 verbindet, 2 verbunden, 3 getrennt, 4 gestoppt; `A07` ist wahr vom Connect bis zum Abschluss der Offline-Verarbeitung, sodass `A0N()` bedeutet "verbunden und noch beim Abarbeiten von Offline-Nachrichten".

### 3.4 JNI-Oberfläche

| Richtung | Signatur | Zweck | Tier |
|-----------|-----------|---------|------|
| Java zu Native | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | Runtime initialisieren (Log "WAJContextInitWAMRuntime"), siehe 4 | found |
| Java zu Native | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | Event loggen | found |
| Java zu Native | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / Int-, Long-Varianten | gemeinsames Attribut setzen (null, String, Boolean, Double, Integer) | found |
| Java zu Native | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | Verbindungszustand / Flush / Reset | found |
| Java zu Native | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | Ergebnis der Credential-IQ (bei Fehler alles null) | found |
| Native zu Java | `jnidispatchIO(6, byte[])` | einen regulären Buffer als `w:stats`-IQ senden, gibt 1 zurück bei `result` | found |
| Native zu Java | `jnidispatchIO(7, byte[32])` | die `privatestats`-Credential-Anfrage senden | found |

2.27.2.2: `JniBridge` trägt weiterhin die Strings `privatestats` / `sign_credential` sowie `WamJniBridge/upload postponed` / `FieldStatsXmppImpl/error sending fieldstats IQ`; die Slot-Nummern oben wurden dort nicht erneut gelesen (die Lesart von 2.26.41.6 gilt weiter).

---

## 4. Laufzeitinitialisierung

`RunnableC29323CoA` Case 33 (2.27.2.2: `X/Of3`) baut eine Config-Map und ruft die native Init einmal auf. Pfad ist `<filesDir>/wam`.

| Config-Key | AB-Prop | Typ | Vermutete Bedeutung | Tier |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | Android-Plattform-ID | found |
| `beacon_probability` | **6977** | int | Wahrscheinlichkeit für den nativen "Beaconing"-Status pro Event (`WAMBeacon`) | found; Bedeutung inferred |
| `storage_size` | **9822** (x 1024) | long | Obergrenze für Buffer-Speicher (KiB in Bytes); native Logs "no-enough-storage" und Events werden verworfen | found; Einheit inferred |
| `buffer_timeout` | **12399** | int | Buffer-Rotationstimer | found; Bedeutung inferred |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | Upload-Throttling und Ausnahmeliste | found; Bedeutung inferred, Format unknown |
| `enable_extra_logging` | **14310** | bool | ausführliches natives Logging | found (2.26.41.6); **geändert in 2.27.2.2: der Key wird nicht mehr gesetzt** (String in keiner Smali-Klasse und nicht in `libwhatsapp.so`; found, nur Abwesenheit) |
| `enable_ps_upload_v2` | **15205** | bool (nur wenn aktiv) | native "beginning upload v2 logic" auf dem privaten Transport | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (nur wenn aktiv) / string | aktiviert `WAGAggregation` mit dessen Regeln | found; Format unknown (2.26.41.6); **geändert in 2.27.2.2: keiner der beiden Keys wird mehr von Java gesetzt** (kein String-Treffer in Smali, aber `libwhatsapp.so` enthält weiterhin beide Key-Strings und `WAGAggregation`, Native schlägt die Keys also weiterhin nach und erhält nun keinen Wert von Java; resultierender nativer Default unknown) |

2.27.2.2 (`X/Of3`, found): Die Map enthält jetzt `platform_code`, `beacon_probability` (6977), `storage_size` (9822 x 1024), `buffer_timeout` (12399), `throttling_percentage` (9457), `throttling_exempt` (9456) und, nur wenn 15205 aktiv ist, `enable_ps_upload_v2`; Keys, Props und der Pfad `<filesDir>/wam` sind ansonsten unverändert. 12637 steuert weiterhin Attribut 15 in `X/OhJ`.

Derselbe Aufruf erhält ein `networkSession`-Objekt, erzeugt von `C25810yb`; dessen Verwendung durch die nativen HTTP-Wrapper ist inferred. Defaults der AB-Props sind serverseitig geliefert und wurden nicht aufgelöst.

---

## 5. Gemeinsame (globale) Attribute

Globale Attribute werden von `RunnableC29340CoR` Case 0 über `C06590Fi.CYl(value, attrId, channel)` mit Kanälen 0..3 geschrieben. Ein Helfer setzt alle vier Kanäle gleichzeitig; andere setzen nur 0 und 1. Private Kanäle (2, 3) erhalten dadurch eine reduzierte Menge.

| Attr-ID | Wertquelle | Kanäle | Tier |
|---------|--------------|----------|------|
| 3 / 5 | MNC / MCC geparst aus `TelephonyManager.getNetworkOperator()` (5 oder 6 Ziffern, nur GSM) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | Plattform-Code `2` / Plattform-Code `2` / Konstante `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (übersprungen mit AB-Prop **12637**) / App-Version `2.26.41.6` (`2.27.2.2` in jenem Build, `X/OhJ`) / `true` (Beta-Flag inferred; in dieser Beta-APK hartcodiert; in 2.27.2.2 weiterhin `true`) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / ein Device-String (nicht aufgelöst) | 0 1 | found |
| 655 / 689 / 2617 | Gerätespeicher- und Klassenmetriken (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found; Namen inferred |
| 4473 | AB-Config-Key (`ab_key` aus der letzten `<props>`-Antwort, bei jedem AB-Update neu gesetzt) | 0 1 | found |
| 5029 | kommagetrennte AB-Experiment-Exposure-IDs (`BxP`); mit AB-Prop **31830** eine zusammengeführte Map aus `ab-props` und `ab-private-abprop` | 0 1; auch in einem privaten Buffer vorhanden (Kanal 2) | found |
| 6251 / 10255 | App-Signaturprüfung / Play-Installer-Flag | 6251: 0 1 2 3; 10255: 0 1 | found, siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | diverse App-Zustandswerte (12027 Boolean aus dem Kontozustandsobjekt, 707 `primary_platform_name` nur wenn 12027 wahr ist, 13293 = AB-Prop **3664**, 15611 WASafe-Konstante (siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)), 7335 `true` sobald Init-Hooks gelaufen sind) | meist 0 1; 13293 alle vier | found; Bedeutungen inferred oder unknown |
| 47 | Commit-Zeit, int32 Sekunden, nativ hinzugefügt | alle | found (Buffer-Datei) |
| 6005 | Private-Stats-ID-Wert (UUID-String oder `none`), nativ hinzugefügt | private Buffer | found (Buffer-Datei) |
| 2795, 105 / 6833 | nativ hinzugefügt, nur reguläre Buffer / Wert aus `C21730rv`, nur Kanäle 2 und 3 | 0 / 2 3 | found; Bedeutungen unknown |

(2.27.2.2: Attribute 3, 5, 11, 13, 15, 17, 21, 12027, 707 in `X/OhJ` erneut gelesen; der Rest der Tabelle wurde nicht erneut gelesen.) Keine Telefonnummer, JID oder Konto-ID ist unter den von Java geschriebenen gemeinsamen Attributen. Der reguläre Transport ist über die authentifizierte Verbindung, über die er gesendet wird, an das Konto gebunden (inferred, siehe 9).

---

## 6. Native Speicherung

Strings aus `libwhatsapp.so` (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) und die Dateien eines installierten 2.26.41.6-Datenverzeichnisses stimmen überein.

### 6.1 Verzeichnis `files/wam/`

| Datei | Inhalt | Tier |
|------|---------|------|
| `wamt-a-<channel>-0-<seq>` | aktiver Buffer, 65.559 Bytes (vorab allokiert, nullgepolstert); ein nativer String `wamt-o` legt rotierte Buffer nahe (inferred) | found |
| `wam-metadata` | `MTD`-v4-Container mit Zählern pro Kanal; die gespeicherte nächste Sequenz für Kanal 0 entspricht der höchsten Dateisequenz plus eins | found; Layout inferred |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | ein Private-Stats-Profil pro Key-Hash (8 Dateien gesehen) | found |
| `WAMMetadataPrivateCredential-<n>` | gespeicherte Credential für den privaten Transport (`signed_credential`, Key, Config-ID; v2, ~120 Bytes) | found; Layout inferred |

Die dritte Zahl im Dateinamen ist eine Stream-ID (Log "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"; im Sample immer `0`), die letzte ist die Buffer-Sequenz.

### 6.2 Layout der Buffer-Datei

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

Found für jedes aufgeführte Byte mit einem Wert; Felder mit "?" sind unknown.

### 6.3 Private-Stats-Profil

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78 bis 90 Bytes), Layout aus allen acht Dateien gelesen:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

Aus den Dateien gelesene Rotationstage: -1 (`default_ps_id`, `id_pre_metrics`), 1, 7, 30, 30, 30, 90 (siehe 2.3). Native Strings nennen die Operationen `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" und Korruptionsprüfungen (`invalid rotationInDays`). Die UUID ist das, was in globales Feld 6005 privater Buffer einfließt. Ob die Rotation durch lokale Zeit oder durch den Server gesteuert wird, ist unknown.

---

## 7. WAM-Wire-Format

Auf realen Buffern bestätigt: Ein nach dem Tag-Schema unten geschriebener Decoder hat Globals und Events von zwei Buffern (regular und private) ohne Reste geparst.

### 7.1 Eintragscodierung

Jeder Eintrag ist `[tag][field id][payload]`.

| Teil | Codierung | Tier |
|------|------|------|
| Tag Low-Nibble | Rolle: `0` global, `1` Event-Marker, `2` Feld; ODER `0x04` letztes in der Gruppe; ODER `0x08` Feld-ID ist `u16 LE` statt `u8` | found |
| Tag High-Nibble | Werttyp: `0x00` null, `0x10` int 0, `0x20` int 1, `0x30` int8, `0x40` int16 LE, `0x50` int32 LE, `0x60` int64 LE, `0x70` float64 LE, `0x80` string (u8 length), `0x90` string (u16 LE length), `0xA0` string (u32 LE length) | found für int 0/1, int8, int16, int32, string u8 und u16 (alle aus Buffern decodiert); die übrigen sind inferred aus dem Schema und dem Baileys-Encoder |
| Integers, Strings, Byte-Reihenfolge | kleinste Integer-Form (0 und 1 stecken im Tag); UTF-8-Strings; durchgehend Little-Endian (der Stanza-Codec ist Big-Endian) | found |

### 7.2 Event-Marker

Ein Event-Marker ist Rolle `1` mit der Event-ID als Feld-ID. Sein Wert ist das Sampling-Gewicht, in den Buffern positiv gespeichert: Events mit Schema-Gewicht 20 (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) tragen 20, Events mit Gewicht 1 tragen 1 (found). Felder folgen mit Rolle `2` (das Flag `0x04` für das letzte Feld wurde nicht geprüft). Ein Global-Block (Rolle `0`) wird geschrieben, wenn Attribute sich ändern, sodass sich Globals zwischen Events wiederholen (Commit-Zeit 47 wird viele Male neu geschrieben, found).

Die IQ-Payload ist 4 bis 126.976 Bytes groß (9). Dass sie dem Buffer ab Offset 24 (ab dem `WAM`-Header) entspricht, wird nicht durch Code gezeigt; es ist inferred aus dem Layout und daraus, dass Baileys denselben Header sendet (15).

---

## 8. Sampling und Gewichte pro Event

### 8.1 Auflösung (`C0Fg.A00`, vereinfacht; 2.27.2.2: `X/0Ek.A00`, gleiche Form)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

| Punkt | Wert | Tier |
|------|------|------|
| Lokale Overrides | Prefs-Datei `field-stats-events-sampling` (Key = Event-Code) und `app_launch_event_sampling_weight` (Event 1094); Gewicht 1 wird immer behalten | found |
| Native Schutzschranke | "wameta/logger event weight exceeds max, dropped"; das Limit ist native | found; Wert unknown |
| Per-Call-Sampling | `WamCall`: Feld `logSampleRatio` (id 1120) des Events entscheidet über das Gewicht, `new C036300x(i, i)` | found |

### 8.2 Serverseitige Lieferung (AB-Props-Antwort)

`C28894Cgv.CFS` behandelt das Ergebnis der AB-Props (`<props>`-Node). Jedes `<prop>`-Kind ist entweder eine Config-Prop oder ein Sampling-Eintrag für ein Event:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

(2.27.2.2: die Pref-Strings `field-stats-events-sampling` und `app_launch_event_sampling_weight` sowie die Attribut-Strings `event_code` / `sampling_weight` sind alle weiterhin vorhanden, Letztere in `X/1o7`, `X/OYK` und weiteren; der `<props>`-Handler wurde nicht auf eine einzelne Klasse zurückgeführt; found als Strings.)

Wenn `hash` nicht leer ist, werden die Sampling-Prefs gelöscht und aus allen `event_code`/`sampling_weight`-Paaren neu geschrieben; Eintrag 1094 schreibt zusätzlich `app_launch_event_sampling_weight` (und entfernt es, wenn abwesend). Der Server steuert also die Gewichte pro Event, und die Gewichte werden mit jedem Event zurückgesendet, damit der Server die Zählungen hochrechnen kann (inferred daraus, dass das Feld mit dem Event mitreist; serverseitige Nutzung unknown).

Der Server formt WAM also über AB-Props, Sampling-Gewichte und die private Credential; auf der Upload-IQ selbst wird nichts gepusht (die IQ erhält nur `result`).

---

## 9. Regulärer Upload (`w:stats`)

Native ruft `JniBridge.jnidispatchIO(6, bytes)` auf. Java baut und sendet:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| Punkt | Wert | Tier |
|------|------|------|
| Transport | der normale authentifizierte Chat-Stream (`C10140Tq`), wie jede IQ | found |
| `t`, Grenzen, Timeout | `t` = aktuelle Unix-Sekunden (nur innerhalb 1.577.865.600..4.102.473.600 hinzugefügt); Payload gegen 4..126.976 Bytes geprüft; IQ-Timeout 32.000 ms (synchrones Warten) | found |
| Erfolg | Antwort-Attribut `type == "result"` -> Accounting `C0VI.A02(len, 32)`, Rückgabe 1 | found |
| Fehler | anderer Typ oder Interrupt -> Log "FieldStatsXmppImpl/error sending fieldstats IQ", Rückgabe 0 (Native entscheidet über Retries; "_WAMTransportManagerUploadFailedPermanently" existiert) | found |
| Zurückgestellt während eines Calls | Rückgabe 0 mit Log "WamJniBridge/upload postponed", wenn ein Call aktiv ist, außer AB-Prop **15507** ist aktiv, oder der Call ist ein Gruppencall und AB-Prop **468** ist aktiv | found (Decompiler-Flow, Default des Gruppen-Flags als false angenommen) |
| Zurückgestellt während Offline-Verarbeitung | Rückgabe 0, wenn `C0A2.A0N()` (verbunden und Offline-Nachrichten noch nicht abgearbeitet) und AB-Prop **9654** aktiv ist; bei deaktiviertem 9654 wird die IQ gesendet | found |
| Konto-Bindung / Kompression | keine Konto-ID in der Payload, der Server sieht die authentifizierte Session; keine Kompression auf dem Java-Pfad | inferred / found |

(2.27.2.2: `JniBridge` prüft im Postpone-Pfad weiterhin die AB-Props 9654, 15507 und 468; found.) Dasselbe Prop 9654 aktiviert den Flush bei `offlineProcessComplete` (3.3). Zusammen: Mit aktiviertem 9654 warten Uploads, bis die Offline-Nachrichtenwarteschlange abgearbeitet ist, und ein Flush läuft zu diesem Zeitpunkt (inferred aus den zwei Aufrufstellen; das Retry-Timing nach einem zurückgestellten Versuch ist native und unknown).

---

## 10. Privater Upload

Private Kanäle (2 und 3) werden nicht als `w:stats` gesendet. Der native `WAMTransportPrivate` lädt über einen separaten HTTP-Transport (`WCIHTTPImpl`) mit einer anonymen Credential hoch. Alles Folgende stammt aus nativen Log-Strings und dem Java-Credential-Handler.

### 10.1 Credential-Anfrage

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| Teil | Detail | Tier |
|------|--------|------|
| Sender | `JniBridge.jnidispatchIO(7, byte[32])`; Fehlercode im IQ-Tracker ist 239, Timeout 32.000 ms | found |
| Antwort (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`; die drei Byte-Arrays werden mit `jvidispatchIOOOO(4, ctx, ...)` an Native übergeben; bei Fehler oder keiner Antwort erhält Native nulls | found |
| Telemetrie | Event 2242 `wam_sign_credential` (regulärer Kanal) mit Status 3 = Fehler, 1 = Erfolg, und verstrichener Zeit | found |
| Verifikation und Speicherung | native Strings "Invalid signature received from server", "fails validation" (der Client validiert die Signatur); gespeichert in `WAMMetadataPrivateCredential-<n>`, erneuert bei 401 ("send failed, renew credentials") | found |
| Schema | geblindete Anfrage, signierte Antwort, ACS-Public-Key: eine anonyme Credential, sodass die Credential private Uploads nicht mit dem Konto verknüpft | inferred |

Ein separater generischer Sender `C1N8` verwendet denselben Namespace mit `<sign_credential version="2">` und `project_name` für andere ACS-Projekte (Prefs `acs_token_*`); das ist nicht der WAM-Pfad.

### 10.2 Upload

| Punkt | Detail | Tier |
|------|--------|------|
| Endpunkte | native Logs "url/received", "fetch_endpoints/custom_endpoints - got endpoints: %d", "invalid_ps_endpoint, ignoring"; kein URL-Literal in Java oder `libwhatsapp.so` | found; Quelle der Liste unknown |
| Fehlerbehandlung und Timer | "try next endpoint", "have next credentials", "401, no more endpoints"; Transport-Timer ("timer/started - interval: %.1f seconds") gestartet bei "connection_ready", gestoppt bei "connection_unavailable" | found; Intervall unknown |
| Realtime Private | Buffer pro Event: "create_buffer/realtime/buffer-created ... event id", "sendsingleeventimpl/realtime" | found |
| Header, Body-Framing, Kompression | nicht sichtbar | unknown |

Der Falco-Logger `C40099Hdc` verwirft im Modus 9 Events mit Kanal 2 oder 3 oder einer psId aus seinem eigenen Pfad und zählt sie als `wa:dropped_private_stats` (found), sodass private Events nicht in diesen Logger dupliziert werden (inferred).

---

## 11. `wam_daily` und periodische Events

Event-ID 1158, Falco-Name `wam_daily`, Kanal 0, Gewicht 1, 218 numerische / 205 benannte Felder. Für die Root-, Emulator-, Custom-ROM- und Mod-Client-Felder siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); hier wird nur die Mechanik dokumentiert.

### 11.1 Scheduling (found; in 2.27.2.2 erneut gelesen: Alarm-Klasse `X/Mkp`, Jitter-Prop 5529, Actions `DAILY_CRON` / `DAILY_CATCHUP_CRON` und Pref `last_daily_cron` unverändert)

| Teil | Detail |
|-------|--------|
| Alarm | `BEL.A01`: nächste lokale Mitternacht + zufälliger Jitter `nextInt(AB prop 5529)` (Einheit konvertiert von `C20D.A02`), Action `com.whatsapp.action.DAILY_CRON` |
| Nachholen | Action `com.whatsapp.action.DAILY_CATCHUP_CRON`, Wiederholung alle 15 Minuten, solange "last_daily_cron" nicht von heute ist |
| Schutz | überspringt mit "too frequent", wenn der Cron bereits heute gelaufen ist (Pref `last_daily_cron`); überspringt alle Crons während eines laufenden Chat-Transfers; Crons, die den Message-Store benötigen, werden übersprungen, wenn dieser nicht bereit ist |
| Executor | iteriert über eine DI-Menge von `InterfaceC29983D2n`-Crons (`Bo5`); `C28643Ccj` (Tag `WamDailyEventDailyCron`) läuft nur, wenn `anonymousClass091.BS3()` (Kontozustand, Bedeutung nicht aufgelöst) |

### 11.2 Befüllung

`C28643Ccj.Bo5` erzeugt `new C0Fp()`, ruft `C4k(C0Fp)` auf jedem Populator in einer DI-Menge auf (28 Dateien definieren in 2.26.41.6 einen `C4k(C0Fp)`-Populator; **geändert in 2.27.2.2: 32 Klassen implementieren das Populator-Interface `X/P46` (`CGD(MpA)`), found**; `X/OWS` ruft `CGD` auf jedem auf, postet dann das Event und erzeugt weiterhin auch `wam_daily_permission` mit den AB-Props 25576 / 34207), dann `CNW(c0Fp)` mit dem Standard-Schema-Gewicht. Der Device-Flag-Populator liegt in diesem Build nur als Smali vor (`smali_classes7/X/Cdt.smali`; der Decompiler schlägt daran fehl) und liest und schreibt den Pref `last_daily_event` (2.27.2.2: der Pref wird im Populator `X/OXo` gelesen, der auf dem Event außerdem Root / Custom-ROM / Plus setzt) (Wall-Clock-ms), wobei `time_delta_since_last_event` zugewiesen wird. Der dekompilierte Zweig ändert das Delta nur von 0 auf 1, daher wird für dieses Feld keine Aussage zu Einheit oder Takt getroffen. `last_daily_event` ist nicht der Scheduler (das ist der Alarm in 11.1).

Derselbe Cron erzeugt ein nur-Falco-Event `wam_daily_permission` (gesampelt): Status der Kontakte-Berechtigung, Galerie-Berechtigung, Kamera-/Audioaufnahme-/Grob- und Feinstandort-Freigaben, OS-Benachrichtigungseinstellung, Adressbuchgrößen, optionale Thread-Zahlen (AB-Prop **25576**) und `profile_photo_is_set` (AB-Prop **34207**), `os_version` (found).

### 11.3 Weitere periodische Events

Weitere App-Start- und periodische Events: 1094 `wam_app_launch` (Gewicht überschreibbar durch `app_launch_event_sampling_weight`), 3300 `wam_ps_app_launch` (privat, `id_pre_metrics`), 3178 `wam_clock_skew_difference_t` (privat, `id_ttl_90_days`), die `*_daily`-Familie (5798 `wam_reaction_daily`, 3680 `wam_polls_daily_stats`; Trigger inferred).

### 11.4 Feldzahl-Aktualisierung und `sg_*`-Keystore-Migrationsblock (neu in 2.26.45.10 / re-verifiziert in 2.26.47.6, aktualisiert auf 2.27.2.2, found/unknown)

Die Feldzahl 218/205 aus §11 bezieht sich auf die Klasse `C0BR` im Stand von 2.26.35.8. Zwei spätere Re-Extraktionen derselben Event-Klasse (id 1158, Falco `wam_daily`, Sampling `(1,1,1,false)`, Kanal 0, psId -1 — alles unverändert) zeigen ein deutlich gewachsenes Schema:

| APK-Version | Klasse | Wire-Felder (`getFieldsMap()`) | Falco-Felder (`getFieldsMapForFalco()`) | Neue Wire-IDs ggü. vorher | Entfernt |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, Oberklasse `C0EN`) | 319 | 296 | 1 (365) | 0 |
| 2.26.48.10 / 2.26.49.6 | `X/YIT` (Oberklasse `C0EX`) | nicht neu abgeleitet (jadx verpackt die meisten Wire-puts in Helfer) | 308 in 48.10; 307 literale puts in 49.6 (andere Methode, nicht vergleichbar) | 48.10: 9 (370-378); 49.6: 379 (Null-Wire, inferred) | 0 |
| 2.27.2.2 | `X/MpA` (`smali_classes12`, Oberklasse `X/0Ef`) | nicht aufsummiert; Wire-Literale 264, 265, 267-365, 370-380 (112 IDs in 264-380) | 308 String-Keys in `getFieldsMapForFalco()` | 1 (380, Null-Wire, kein Falco-Name) | 0 |

(found für 2.27.2.2: Smali-Scan von `X/MpA`, 308 `const-string`-Keys in `getFieldsMapForFalco()`, Wire-ID-Literale bis 380; die Zeile 48.10 / 49.6 stammt aus den `wam-daily`-Notizen des Research archive und wurde nicht neu gemessen. Frühere Zeilen: found — direkte ID-Mengen-Diffs zwischen jedem Paar aus `research/<version>/field-catalog.json`, und in 2.26.47.6 ein `linkedHashMap.put(`-Grep über den vollständigen jadx-Baum: 319 Wire-puts, 296 Falco-puts)

**Saubere aufgelöste neue IDs:**

| wam_id | Falco-Name | Java-Feld | Typ | Erstmals gesehen |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | ruhend seit 2.26.45.10 (siehe unten; in 2.27.2.2 weiterhin verwaist: id 173 ist ein Null-Wire-put, der Falco-Name ein Null-put) |
| **378** | `proximity_score_backfill_state` | `A11` | Integer | 2.26.48.10 (bedingter Falco-put, nur wenn nicht null / nicht 0 / nicht (-1); Bindung in 2.27.2.2 als `0x17a` -> `A11` erneut geprüft) |
| **380** | – | – | – | 2.27.2.2: Null-Wire-put über einen Helfer, keine Falco-Entsprechung (found); Bedeutung unknown. 370-377 sind Null-Wire-puts (48.10) und 379 ebenfalls (inferred in 49.6, in 2.27.2.2 erneut gelesen) |

**IDs 267/268 — separates totes Wire-Paar, nicht Teil des `sg_*`-Blocks (found).** Zwei der 100 neuen 2.26.45.10-IDs liegen zwischen dem "sauber aufgelösten" Paar (264-265) und dem `sg_*`-Block (269-364) und gehören zu keinem von beiden: `wam_id` 267 und 268 sind nur im Wire vorhanden (`falco_name: null`, kein Java-Feld) und werden vom eigenen Katalog-Tooling des Research archive zusammen mit den bereits bestehenden, bisher undokumentierten IDs **207** und **208** zu einem separaten mehrdeutigen 4-ID/2-Namen-Block gruppiert — Kandidaten-Falco-Namen `webc_contacts_table_size` und `webc_filtered_contacts_size` (2 Namen für 4 IDs, dieselbe irreduzible Mehrdeutigkeitsform wie die 97-gegen-92-Lücke des `sg_*`-Blocks, aber eine eigenständige Gruppe ohne gemeinsamen Schlüssel zum Keystore-Migrationssubsystem). Abgleich der "100 neue IDs"-Zahl der Tabelle: 264-265 (2, aufgelöst) + 267-268 (2, dieses tote Wire-Paar) + 269-364 (96, der `sg_*`-Block unten) = 100.

**`sg_*`-Keystore-Migrationsblock (IDs 269-364, found):** die restlichen 96 neuen Wire-IDs in 2.26.45.10 bilden einen mit `sg_*` präfixierten Telemetrieblock für ein Subsystem zur Migration sicherer Credentials/Android-Keystore: Präsenz-/Migrationszustandszähler für `auth_token`-/`package_key`-/`request_token`-/`sciek`-Credentials (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`), Fehlerzähler für Keystore-Operationen pro Intervall, Dispatch-Zähler für verzögerte Migrationen, und `sg_credential_*`-Inventar-/Snapshot-Health-Gauges (z. B. `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). Alle 96 IDs und alle 91 `sg_*`-Falco-Namen existieren einzeln im Quelltext (found; die "91" ist die Zahl von 2.26.45.10 / 47.6 — in 2.27.2.2 liefert ein einfacher Scan von `getFieldsMapForFalco()` in `X/MpA` 96 verschiedene `sg_*`-Keys, dieselben 96 wie die Zahl in 48.10, sodass die unten beschriebene Lücke von 5 Namen mit dieser Methode nicht reproduziert wird; found); der Block ist zwischen 2.26.45.10 und 2.26.47.6 byte-für-byte identisch, also über dieses Intervall unverändert (found). In 2.27.2.2 sind die Wire-IDs 269-364 weiterhin alle vorhanden (found).

**id 173 / `show_meta_ai_button_setting`-Sonderfall (found, durch versionsübergreifende Identität):** in 2.26.35.8 war dies ein saubereres Paar (`wam_id 173` <-> Java-Feld `A0h`). Ab 2.26.45.10 ist `A0h` auf wam_id 172 (`secret_code_active`) umgewidmet, wodurch id 173 und der Name `show_meta_ai_button_setting` beide unbesetzt bleiben (ruhend, nicht entfernt) in derselben Quellregion wie der neue `sg_*`-Block — wiederhergestellt als bestätigtes Paar durch versionsübergreifende Identität statt durch irgendeine innerklassliche Referenz.

**Ungelöst: 97-gegen-92-ID/Namen-Zuordnung innerhalb des `sg_*`-Blocks.** Nach Entfernung des id-173-Sonderfalls lautet der Ankerlauf **96 neue sequenzielle Wire-IDs (269-364, Deklarations-/Allokationsreihenfolge) gegen 91 neue `sg_*`-Falco-Namen (strikt alphabetische Reihenfolge)** — eine Lücke von 5, unabhängig re-abgeleitet in 2.26.47.6 aus einer sauberen vollständigen jadx-Dekompilierung des Gesamtprojekts (womit die Einzelklassen-Reassemblierungsmethode von 2.26.45.10 als Ursache ausgeschlossen wird). Die beiden Reihenfolgen teilen keinen gemeinsamen Schlüssel innerhalb von `LX/0Tk;` oder dessen Oberklasse `C0EN` (in 2.26.47.6 vollständig gelesen: nur `code`/`samplingRate`/`bufferChannel`/`psId` und vier abstrakte Map-/Serialize-Methoden, keine Feld-ID-Lookup-Tabelle) — positionelles Zippen ist hier methodisch unzulässig. Das entspricht einem bereits vorher in dieser Klasse bestehenden Muster toter Wire-IDs (IDs 49, 64, und ein Lauf von 14 IDs sind jeweils nur im Wire ohne Falco-Gegenstück), sodass die plausibelste Lesart ist, dass 5 der 96 IDs im `sg_*`-Bereich nur im Wire vorhanden sind — **welche 5 ist jedoch unknown**, aus dieser Klasse oder ihrer Oberklasse allein nicht rekonstruierbar. Die Auflösung erfordert entweder eine breitere Dekompilierung derjenigen Klasse (falls vorhanden), die anderswo in der App Feld-ID-Metadaten besitzt, oder eine live erfasste `WamDaily`-Wire-Payload, korreliert mit ihrer eigenen Falco-Payload für dieselbe Event-Instanz — beides außerhalb des Umfangs dieses statischen Single-Event-Durchlaufs. (2.27.2.2: weiterhin ungelöst; `X/MpA` hat keine ID/Namen-Tabelle, und die Oberklasse `X/0Ef` trägt nur die vier Metadatenfelder und abstrakte Map-Methoden. Welche Wire-ID welchen `sg_*`-Namen trägt, bleibt unknown, und bei 96 `sg_*`-Keys gegen 96 Wire-IDs wird die obige Wire-only-Vermutung auch von der Zahl nicht gestützt (inferred); unknown.)

2.27.2.2-Bindungen erneut gelesen (found): 60 / 61 / 38 -> `A0V` / `A0W` / `A0X` (`is_rooted`, `is_using_custom_rom`, `is_whatsapp_plus_user`), 264 -> `A1b`, 265 -> `A0a`, 365 -> `A0Q`, 172 -> `A0i`, 378 -> `A11`; Root-Detektor `X/00P.A0H`, Custom-ROM-Detektor `X/00P.A0D`, Populator `X/OXo`. Sampling `(1,1,1,false)`, Kanal 0, psId -1 unverändert. Die Reihenfolge der Detektorregeln wurde nicht erneut diffed.

Evidenz: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`, `research/2.26.35.8/{analysis.md,field-catalog.json}`, `research/2.26.45.10/{notes.md,field-catalog.json}`, `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. Privacy-Handling

| Aspekt | Befund | Tier |
|--------|---------|------|
| Stabile IDs in Batches | keine JID oder Telefonnummer in von Java geschriebenen gemeinsamen Attributen; `dedup_key` und `trace_id_int` sind pro Event zufällig; der reguläre Kanal ist über den Stream, auf dem er läuft, authentifiziert | found / inferred |
| Private-Stats-IDs | UUID pro Key in `WAMMetadataPSIDProfile-*`, globales Feld 6005 in privaten Buffern; Rotation 1, 7, 30, 90 Tage oder nie | found |
| Anonyme Credential | geblindetes, vom Server signiertes Token für private Uploads (10.1) | found; Unverknüpfbarkeit inferred |
| Hash- und Klartext-IDs | gehashte ID-Felder existieren (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`; Hashfunktion nicht nachverfolgt); JID-typisierte Strings existieren ebenfalls (`reported_jid`, `e2e_sender_jid`; Hashing vor dem Loggen nicht nachverfolgt) | found (Namen), unknown |
| Reset | Kontoentfernung und Neu-Registrierung rufen den nativen Reset auf (`jvidispatchIO(12)`); ein Zurücksetzen der PSID-Profile dadurch wird nicht gezeigt | found / unknown |
| Nutzer-Opt-out | keine Einstellung, kein String und kein Flag gefunden, das WAM deaktiviert; der einzige zustimmungsähnliche String in den Ressourcen betrifft Support-Diagnostik. Eine Einstellung könnte in nicht durchsuchten Codepfaden existieren | unknown |
| Serverkontrolle | Gewichte pro Event (8.2), AB-Props (13), `throttling_*`- und `beacon_probability`-Konfiguration (4); Algorithmen sind native | found; unknown |

---

## 13. Feature-Flags (AB-Props wie in den obigen Codepfaden gelesen)

| Prop | Typ | Steuert |
|------|------|------|
| **9654** | bool | Flush bei Abschluss der Offline-Verarbeitung (3.3); Upload zurückgestellt, während Offline-Nachrichten abgearbeitet werden (9) |
| **15507** / **468** / **16047** | bool | Upload während eines Calls nicht zurückgestellt / während eines Gruppencalls / Flush nach Call-Events |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | gemischt | Konfigurationsschlüssel der Runtime-Init (Abschnitt 4); in 2.27.2.2 werden vom Init-Code (`X/Of3`) nur noch 6977, 9822, 12399, 9457, 9456 und 15205 gelesen; 14310, 11981 und 11982 speisen keinen Config-Key mehr (found) |
| **31314** | string | `"code:N;..."` Log-Upload-Triggerrate pro Event-Code |
| **5529** | int | Jitter des täglichen Crons |
| **12637** | bool | überspringt OS-Version, Hersteller und Begleit-Attribute (15, 287, 21, 12027, 707) |
| **31830** / **25576** / **34207** | bool | zusammengeführte private AB-Liste in Attribut 5029 / optionale `wam_daily_permission`-Felder |
| **34494..34507, 35169, 35170** | – | Array in `AbstractC38513Goh.A01` (16 IDs, gleiche Anzahl wie die Falco-Migrationsbatches 1..16); Verwendung inferred |

2.27.2.2-Re-Check (found als Konstanten in den genannten Klassen): 9654 (`X/0RI`, `JniBridge`), 15507 und 468 (`JniBridge`), 5529 (`X/Mkp`), 12637 (`X/OhJ`), 31830 (`X/MKh`), 25576 und 34207 (`X/OWS`), 16047 und 31314 sind registrierte AB-Props (`X/09c` hält 31314); ihre Lesestellen (Flush am Call-Ende, Log-Upload-Trigger) wurden nicht erneut lokalisiert, und das 16-ID-Array `34494..35170` wurde nicht erneut geprüft. Alle Werte werden serverseitig zugewiesen; Defaults wurden nicht aufgelöst.

---

## 14. Bemerkenswerte Event-Familien

Namen sind Falco-Namen; IDs und Kanäle stammen aus den Event-Klassen. Feldlisten sind die benannten Felder von `getFieldsMapForFalco()`. (2.27.2.2: ID, Kanal und Gewicht in den Konstruktoren für 854, 460, 2242, 5504, 2098, 2582 erneut gelesen (alle unverändert); die Feldlisten unten sind die Lesart von 2.26.41.6 und wurden nicht neu extrahiert.)

### 14.1 Nachrichten

| Event | id | Kanal / Gewicht | Bemerkenswerte Felder |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 Felder: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`, Felder zu Ephemeralität, Edit/Revoke, Bot und privater KI |
| `wam_message_receive` | 450 | 0 / 20 | 58 Felder: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`, Felder zu Sticker und Kontaktkarte |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | privat (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 Calls

`WamCall` (id 462, Kanal 0) wird aus nativen Stats erzeugt (`ConvertFieldStats`, "can not construct com/whatsapp/fieldstats/events/WamCall") und hat etwa 1.700 benannte Felder (1.716 `put`-Stellen in der Falco-Map). `WamJoinableCall` ist id 2572. Sampling erfolgt über `logSampleRatio` (Feld 1120), und das Event wird am Call-Ende geflusht (3.3). Weitere Call-Events: 2582 `wam_call_stanza_receive` (Gewicht 1000), 3452 `wam_call_critical_events`, 4568 `wam_call_user_journey`. Das Call-Signaling selbst steht in [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md).

### 14.3 Login und Registrierung

| Event | id | Felder |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 Slots); siehe [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | Init-Timings (`contacts_sync_t`, `groups_init_t`, `total_t`); 30 Felder inkl. `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`, Felder zu Profilbild und Berechtigungen |
| `wam_account_encryption_attestation` | 8164 | der Name legt ein Attestierungsergebnis nahe (inferred); siehe [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 Spam, Report, Block

Abläufe stehen in [WA_REPORTING.md](WA_REPORTING.md) und [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) (`wam_wfacp_ban_action`, id 5028); die WAM-Seite:

| Event | id | Kanal | Felder |
|-------|----|------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | senderseitige Varianten |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | Blockierungsgründe für Business-Templates |

### 14.5 Experimente

`wam_wefr_client_exposure` (id 5504, realtime) loggt Exposure mit `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily`. Es trägt ein Nutzer-LID-Feld (found; serverseitige Nutzung unknown). `wam_ui_action_real_time` (2098, Gewicht 10) trägt nur `chatd_internet_connectivity` und `dedup_key`.

---

## 15. Baileys (`baron-baileys-v2`, mit dessen Quelltext verglichen)

Baileys sendet WAM-Buffer mit derselben IQ wie der Android-Client.

| Aspekt | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | Android 2.26.41.6 | Tier |
|--------|--------------------------------------------------------|-------------------|------|
| Upload-Stanza | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | identisch | found beide |
| Header | `"WAM"`, Versionsbyte 5, Byte 4 = `1`, `u16 BE` Sequenz bei 5, Kanal `0` bei 7 | `"WAM"`, Version 5, Byte 4 = `0`, `u16 LE` Sequenz bei 29, Kanal bei 31 (in der Datei mit einem `WMT`-Container davor) | found beide |
| Wertcodierung | `0/1` im Tag, int8, int16/int32 LE, float64 LE, Strings mit u8/u16 LE/u32 LE Länge, Wide-ID-Flag `0x08` | gleiche Bits | found beide |
| Event-Gewicht | geschrieben als `-weight` | in Buffer-Dateien positiv gespeichert | found beide |
| Kanäle, Flush | nur regular; Flush alle 30 s und nach dem Login, Fehler werden nur geloggt | 0..3; native Rotation und Transporte | found |

Der Unterschied in Byte-Reihenfolge der Sequenz und im Vorzeichen des Gewichts ist durch diesen Report nicht als Fehler nachgewiesen: Die auf der Festplatte liegenden Android-Dateien müssen nicht den Bytes entsprechen, die der native Transport hochlädt, und der Parser des Servers wurde nicht beobachtet. Nichts in den hier gelesenen Chat-Codepfaden wartet auf WAM-Zustand; ob der Server auf einen fehlenden oder ungewöhnlichen Upload reagiert, ist unknown (19).

---

## 16. Fehlerfälle

| Symptom | Ursache | Fix / Hinweis |
|---------|-------|------------|
| Event fehlt in den Buffern | Gewichtswurf fehlgeschlagen (1-von-N), Channel-3-Allowlist, Speichergrenze, native "weight exceeds max", "have to drop event" | Gewicht in 2.4 und AB-Props in 8.2, 4 prüfen |
| Tägliches Event erzeugt Validierungs-Events | Regel `ai_widget_installed` schlägt bei jedem `wam_daily` fehl (3.2) | in diesem Build erwartet |
| "WamJniBridge/upload postponed" | Call aktiv ohne 15507 / 468, oder Offline-Warteschlange wird noch abgearbeitet mit 9654 | vorübergehend; Native retried (inferred) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | IQ-Fehler, Timeout (32 s) oder Interrupt | nativer Retry- / permanenter Fehlerpfad |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | native Lifecycle-Reihenfolge | Java wartet auf `A0K`; Terminate ist ein nativer Zustand |
| Privater Upload scheitert mit 401 | Credential abgelehnt | Erneuerung über `privatestats`-IQ (10.1) |

---

## 17. Wichtige Unterscheidungen

| Paar | Unterschied |
|------|------------|
| WAM vs. Falco | WAM-Events laufen über die native Laufzeit und Buffer; der Java-Falco-Logger (`C40099Hdc`, `FFLogger`) ist ein paralleler Pfad, der dieselben Event-Klassen über den Falco-Namen wiederverwendet. Falco-Migrationsbatch 1..16 ist pro Event (`internalFalcoMigrationBatchNumber`) |
| Event-Gewicht vs. Feature-Flag | Gewicht = 1-von-N-Sampling und ein mit dem Event mitgesendeter Multiplikator; Flags steuern nur Transportverhalten |
| Regulärer vs. privater Upload | regular = `w:stats`-IQ auf dem Chat-Stream; privat = separater HTTP-Transport mit geblindeter Credential |
| `psId` vs. globales Feld 6005 | `psId` ist ein statischer Key-Hash auf der Event-Klasse; 6005 ist eine rotierende UUID, nativ in private Buffer geschrieben |
| Feld-ID vs. globale ID | die numerischen Räume überlappen (47 ist ein Global; Feld 47 eines Events ist etwas anderes); die Tag-Rolle löst die Mehrdeutigkeit auf |
| `wam-event/<name>` vs. WAM-Upload | Ersteres lädt Gerätelogs über den Crash-Reporter hoch, Letzteres lädt Metrik-Buffer hoch |
| Buffer auf der Platte vs. Wire-Payload | die Datei hat einen `WMT`-Container und Padding; das Layout der IQ-Payload ist inferred |

---

## 18. Vollständiger Ablauf

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. Unbekannte Punkte

| Frage | Warum unknown |
|----------|-------------|
| Exakte Bytes der Upload-Payload im Vergleich zur Buffer-Datei | nativer Transport nicht disassembliert; nur IQ-Grenzen gesehen |
| Kompression und Header-Framing privater Uploads, Quelle der Endpunktliste | kein Literal in Java oder Strings; nativer HTTP-Pfad nicht nachverfolgt |
| Natives Rotationsintervall, Retry-Zeitplan, Gewichtsmaximum, Drop-Regeln, Beaconing-Algorithmus | stripped nativer Code, kein Decompiler für die hier verwendete große Library |
| Bedeutung der Attribute 495, 6833, 2795, 105 und mehrerer Flag-Attribute; `WMT`-Felder bei Offsets 8, 16, 20; `MTD`-Felder | Quellen nicht aufgelöst, nur Werte |
| Ob irgendein Serververhalten von fehlendem oder ungewöhnlichem WAM abhängt | Serverseite |
| Hashing von `*_jid`-Feldern; Vorhandensein eines nutzerseitigen Opt-outs | nicht pro Event nachverfolgt / nicht gefunden (Abwesenheit ist kein Beweis) |
| Natives Retry-Timing, Trigger der PSID-Rotation (Client-Zeit oder Server-Anweisung), Defaults der AB-Props | native Logik nicht nachverfolgt; Defaults stammen aus der Server-Konfiguration |
| Trigger anderer täglicher Crons als `wam_daily` | nur die Cron-Registry und der `wam_daily`-Cron wurden gelesen |
| Welche wam_id auf welchen `sg_*`-Falco-Namen abbildet, für 5 der 96 neuen Keystore-Migrations-IDs (269-364) in `wam_daily`, Stand 2.26.47.6 (§11.4; in 2.27.2.2 ist die Zuordnung weiterhin unknown, und die ID- und Namenszahlen betragen beide 96) | 96 Wire-IDs gegen 91 `sg_*`-Namen, zwei unabhängige Reihenfolgen ohne gemeinsamen Schlüssel in `LX/0Tk;` oder dessen Oberklasse `C0EN`; benötigt eine breitere Dekompilierung oder eine live korrelierte Wire-gegen-Falco-Payload |
| Welche von `wam_id` 207, 208, 267, 268 auf `webc_contacts_table_size` vs. `webc_filtered_contacts_size` in `wam_daily` abbildet (§11.4) | 4 nur im Wire vorhandene IDs, nur 2 Kandidaten-Falco-Namen, kein gemeinsamer Schlüssel; dieselbe irreduzible Mehrdeutigkeitsform wie der `sg_*`-Block, aber eine separate Gruppe |
</content>
