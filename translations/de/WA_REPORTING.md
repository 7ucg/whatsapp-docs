<!-- src-sha1: f13082ea0c201e0e199f5f418322286936ce9cbb -->
# WhatsApp Melde-System — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-17
**Umfang:** User/Kontakt-, Gruppen-, Kanal-, Status-, Anruf- und Nachrichten-Reporting — SMAX `spam`-Stanzas, `spam_list`, Report-Typen, `spam_flow`-Einstiegspunkte, Reporting-Tokens, Content-Upload, Report/Block-UI, Report-to-Admin, Block-Stanza und Grund-Listen, Server-Fehler, clientseitige Abuse-Signale, Baileys

---

## 1. Was Reporting technisch ist

Ein Report ist eine IQ `set` an `s.whatsapp.net` im Namespace `spam`. Sie trägt einen `spam_list`-Node (gemeldete Entität, gemeldete Nachrichten, Einstiegspunkt, Business-Discovery-Kontext). Der Client serialisiert die gemeldeten Nachrichten als Plaintext-Protobuf neu und lädt sie zusammen mit einem Reporting-Token und dem Schlüssel, der ihn verifiziert, hoch. Blockieren ist eine eigene Stanza (`blocklist`). Report-to-Admin ist eine dritte, unabhängige Stanza (`w:g2`).

Alle Aussagen sind statische Analyse der dekompilierten APK. Tier: **found** = im Code gelesen, **inferred** = aus Code abgeleitet, **unknown** = nicht aufgelöst. Nichts hier wurde auf der Leitung mitgeschnitten.

| Entität | 2.26.41.6-Name | 2.27.2.2-Name | Rolle |
|--------|----------------|---------------|------|
| IQ-Builder (Mehrzweck, `$t` wählt Form) | `C9EN` | `X/DQd` | baut jede Report-IQ (Typen 0, 18-23; 2.27.2.2: smax-Typen 19-24, Abschnitt 2.1) und viele unabhängige IQs |
| Grund-/Einstiegspunkt-Node | `C9E2` | `X/BHh` | `spam_list` mit `spam_flow`, `wi_trace_id`, `is_known_chat`, ... (`xmlns="spam"`) |
| Gruppen-Einstellungs-Kind | `C9E1` | `X/II7` | `allow_admin_reports` / `not_allow_admin_reports` |
| Content-Wrapper | `C31080DfY` | `X/DQB` | `raw`, `content_validation`, `reporting_token`, `reporting_token_key` |
| Diverse Nodes | `C31084Dfc`, `C31085Dfd` | nicht neu aufgelöst | Flags (`multicast`, `url_text`, ...), `biz_opt_out`, `reporting` |
| Serializer ("ReportRpcUtils") | `C33446EhE` | `X/ETk` | `getMessageMixin` / `getMessageRaw`, Token-Assemblierung |
| SMAX-Manager | `SpamRPCManager` | `SpamRPCManager` (`smali_classes16`) | `A01`-`A06`, einer pro Report-Art (Paketname nicht obfuskiert; Zuordnung A01-A06 zur Art unverändert) |
| Repo | `SpamReportRepo` | `SpamReportRepo` | routet nach JID-Klasse, lokale Seiteneffekte |
| RPC-Wrapper | `IndividualSpamReportRpc`, `GroupSpamReportRpc`, `NewsletterSpamReportRpc`, `StatusSpamReportRpc`, `ChannelStatusSpamReportRpc`, `EventSpamReportRpc` | dieselben sechs plus `CallSpamReportRpc` (sieben; in 2.27.2.2 geändert) | Paket `com.whatsapp.reportinfra.rpc` |
| Origin-Whitelist | `C9ZJ` | `X/Bd3` | validiert den Einstiegspunkt (78 Werte; **93 akzeptierte Eingaben in 2.27.2.2**, Abschnitt 7) |
| UI | `ReportSpamDialogFragment` (+ `reportAsSpam$1`, `triggerExtraAction$2`, `ReportSpamDialogViewModel`) | Report-Dialog, optional Block/Leave |
| Block-Executor | `C227489sZ` → `C34631Yx` | `blocklist`-IQ |
| Report-to-Admin | `RtaXmppClient` | `w:g2`-Report-Queue |
| Token-Store | `C23070uA` | Tabellen `reporting_info`, `reporting_info_content` |

Namen unterscheiden sich pro Build; jeder obfuskierte Name oben wurde in 2.26.41.6 aus stabilen Strings aufgelöst (`spam_list`, `spam_flow`, `reporting_token_key`, `GET_REPORTING_INFO_LIST`, `blocklist`). Die 2.27.2.2-Spalte wurde aus denselben Strings neu aufgelöst (Builder-/Grund-/Content-/Admin-Toggle-Ids aus der Research archive-Re-Verifikation; `X/ETk` aus `ReportRpcUtils/...`-Log-Strings plus `MissingFkAtReport`; `X/Bd3` aus `Invalid BlockSpamReportOrigin value`). Alle anderen obfuskierten Ids unten (`C227489sZ`, `C34631Yx`, `C23070uA`, `H2U`, Response-Klassen, ...) sind 2.26.41.6-Namen und wurden nicht neu aufgelöst.

**Re-verifiziert in 2.26.45.10** (found): `com.whatsapp.reportinfra.rpc.*` (die sechs RPC-Wrapper) und
`com.whatsapp.reportinfra.repo.SpamReportRepo` sind unverändert — gleiche sechs Klassen, gleiches JID-Klassen-Routing, gleiche
`SpamRPCManager.A01`-`A06`-Aufrufe, gleiche Fehler-/Log-Strings (nur Smali-Check, kein jadx in diesem Pass). Dies ist keine
neue Report-Oberfläche; es ist dasselbe oben dokumentierte Paket, nur erneut bestätigt. Der WAM-Perf-Metrik-Hook
(`wam_spam_report_perf`, Abschnitt 11.3) läuft nun sichtbar über einen benannten `ReportSpamPerfMetric$Companion`-
Helper eine Ebene näher an `SpamReportRepo` — gleiche Telemetrie, keine neuen Felder.

**Re-verifiziert in 2.27.2.2** (found, apktool-Smali; Consumer, Business vom Research archive stichprobenartig geprüft; nichts auf einem Live-Server getestet). Wire-Modell unverändert: `spam_list`/`spam_flow`/`wi_trace_id` (genau 24 Zeichen)/`is_known_chat`, `content_validation`-Typen `e2e_proto_message`/`mms_retry`/`plaintext_v3`, `reporting_token`/`reporting_token_key`, `w:g2`-Report-to-Admin mit smax-Id **385**, Admin-Toggle-Nodes, nativer `WCMMessageSecretAPIUsecaseCreateDerived` über `JniBridge`, `ReportingTokenInfo` (`reportingTag` **1**, `reportingTagTimestamp` **2**; `Message.reportingTokenInfo` **62**), 5-Gründe-Fallback für Status-Ads, Block-Grund-Strings, DB-Spalten/Tabellen. In 2.27.2.2 geändert:

| Änderung | Detail |
|--------|--------|
| Obfuskierte Ids rotiert | Tabelle in Abschnitt 1 |
| `$t`-Ordinale der smax-Report-Typen um +1 verschoben | Event 19, Gruppe 20, User 21, Newsletter 22, Status 23, Channel-Status V2 24; Report-to-Admin (Einzelnachricht) ist `$t=1`, `$t=0` ist ein unabhängiger Ctor (Abschnitt 2.1, 4.1) |
| `spam_flow`-Enum 97 → **109** Werte, Whitelist 78 → **93** akzeptierte Eingaben | Abschnitt 7 |
| RPC-Wrapper: sieben Klassen | `CallSpamReportRpc` hinzugefügt (leerer Ctor, zwei Felder, kein `SpamRPCManager`-Aufruf, instanziiert aus `X/Aop`; ob neu in diesem Build, ist unbekannt) |
| Einstiegspunkt-Validator wirft `IllegalStateException` | war `IllegalArgumentException` in 2.26.41.6 (Abschnitt 7) |
| Gemeldete-JID-Klassen | Gruppe `X/1vQ`, Newsletter `X/1wG`, Status `X/2f5` sind das erste Ctor-Argument von A04/A03/A05; alte `C34081Zf`/`C34831as`/`C193388Py` sind 2.26.41.6-Namen |

Flag-Stichprobe in 2.27.2.2 (Literal vorhanden, Gate-Semantik nicht neu gelesen): **22256** in `X/ETk`, **5718** in `X/ClF`, **20085** in `X/Cdc` (Bereich `handleUserReport`), **36386** in `SpamReportRepo$triggerReportCall$2`, **25218** und **6145** in `ReportSpamDialogFragment$triggerExtraAction$2`. Nicht gefunden: **25818**, **14249**, **12987**/**12990**, **6578** (die Gate-Klasse des Abschluss-Dialogs `X/Bz8` enthält kein Flag-Literal, die Gates wurden also verschoben oder werden übergeben).

Das Research archive-Dokument `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md` enthält keine report-bezogene neue, entfernte oder rotierte Op (Business-P2B-/Katalog-Report-Ops weiterhin vorhanden).

---

## 2. Report-Typen

### 2.1 Routing (found)

`SpamReportRepo.A02(contact, status, entryPoint, wiTraceId, messages, includeCallLogs)` verzweigt nach JID-Klasse:

| Gemeldete JID | RPC-Klasse | `SpamRPCManager` | Builder `$t` (2.26.41.6) | Response-Klasse (2.26.41.6) | Log-Label |
|--------------|-----------|------------------|--------------|----------------|-----------|
| ausgewähltes Status-Objekt (`AbstractC31014DeU` ungleich null) auf einer Newsletter-JID | `ChannelStatusSpamReportRpc` | `A02` | 23 | `C43535Iyq` | StatusReportV2 |
| User (PN, LID, Interop) | `IndividualSpamReportRpc` | `A01` | 20 | `C43534Iyp` | IndividualReport |
| Gruppe | `GroupSpamReportRpc` | `A04` | 19 | `C43538Iyt` | GroupReport |
| ausgewähltes Status-Objekt auf jeder anderen JID, oder Status-JID mit Nachrichtenliste | `StatusSpamReportRpc` | `A05` | 22 | `C43533Iyo` | StatusReport |
| Newsletter/Kanal | `NewsletterSpamReportRpc` | `A03` | 21 | `C43536Iyr` | NewsletterReport |
| Event-Id (String) | `EventSpamReportRpc` | `A06` | 18 | `C43537Iys` | EventReport |
| alles andere | keine | keine | keine | keine | `SpamReportRepo: unrecognized jid` geworfen, als Fehlschlag zurückgegeben |
| Bot-Chat | keine (siehe 3.3) | keine | keine | keine | `C214999If` |

(In 2.27.2.2 geändert: jedes smax-`$t` oben ist +1 — Event **19**, Gruppe **20**, User **21**, Newsletter **22**, Status **23**, Channel-Status V2 **24**; `$t` ist ein R8-Switch-Index, kein Wire-Wert; Zuordnung `A01`-`A06` zur Art und JID-Klassen-Routing unverändert; Response-Klassen-Ids nicht neu aufgelöst. `EventSpamReportRpc` ist wieder eine klar benannte Klasse in `smali_classes7`, Event-Pfad `A06` aufgerufen aus `X/Ccs`/`X/Zub`.)

Andere `C9EN`-Formen, die keine Spam-Reports sind: `$t=0` Report an Admins und `$t=1` Gruppen-Einstellungs-Toggle (Abschnitt 9; in 2.27.2.2 geändert: der Ctor mit `reports`/`report`/`message_id` ist `$t=1`, `$t=0` ist ein `remove`/`linked_groups`-Ctor, neues Ordinal des Einstellungs-Toggles nicht neu zugeordnet), `$t=2` Untergruppen-Vorschläge, `$t=24/25/26` `status`-Nodes. Die Event-RPC wird aus Coroutine-Lambdas aufgerufen (`AYs`, `Aaa`); die auslösende UI ist unbekannt (Event-Einstiegspunkte `event_home_report` / `event_info_report` existieren, Event-Reports sind also inferred).

### 2.2 Anruf-Reports sind User-Reports (found)

`SpamReportRepo.triggerReportCallNonSuspend` (Origin `call_spam_dialog_report`) ruft `IndividualSpamReportRpc.A00` ohne gemeldete `jid`, ohne Nachrichten und mit einem Anruf-Item auf. Das Anruf-Item (`C31082Dfa`):

```xml
<call from="<callerJid>" id="<callId>" to="<ownJid>">
  <call_info duration="<s>" terminator="<jid>" start_time="<ts>" adder="<jid>" creator="<jid>"
             terminate_reason="<enum>" reason="<enum>" mediatype="audio|video"/>
</call>
```

`terminate_reason` umfasst `crash, detect_identity_change, ended_by_peer, ended_by_self, ended_by_user, reconnecting, timeout, unknown` und fatale Codec-Fehler. Flag **36386** wählt die eigene-JID-Form in `to` (`CUC()` vs. `Ask()`, inferred LID vs. PN). Ein UI-User-Report mit `shouldIncludeCallLogsInReport` fügt bis zu 5 Anruf-Log-Items hinzu (`C16430i1.A0B(jid, 5)`).

---

## 3. Client-Ablauf

### 3.1 Dialog

`ReportSpamDialogFragment` (Bottom-Dialog). Fragment-Argumente (found): `flow` (der Einstiegspunkt-String, wird zu `spam_flow`), `shouldDeleteChatOnBlock`, `notifyObservableDialogHost`, `upsellCheckboxActionDefault`, `shouldOpenHomeScreenAction`, `showLeaveCheckbox`. `ReportSpamDialogViewModel.initializeSpamDialog$1` lädt den Dialog-Zustand.

Bei Bestätigung läuft `reportAsSpam$1`:

1. Bot-Chat: RPC überspringen (3.3). Sonst `SpamReportRepo.A02(...)` mit der ausgewählten Nachricht in einer Einelement-Liste (oder keiner).
2. Erfolg trägt eine optionale Report-Id; Fehler zeigt Toast `str3bf8` (oder `C227489sZ.A00`, Log `spamreportmanager/spam/report/no-network-cannot-report`). WAM `wam_spam_report_perf` wird befüllt (11.3).
3. Optionale Zusatzaktion `triggerExtraAction$2` (3.2), Abschluss-Dialog von `H2U` (10.2), lokale Writes (3.3).

### 3.2 Nur Report vs. Report + Zusatzaktion (found)

Die Checkbox mappt auf den String `report` (nicht angehakt) oder `report_block` (angehakt), verwendet für Analytics (`asd.BaC` vs. `BaD`) und den Post-Report-Toast. Die Zusatzaktion unterscheidet sich je Ziel:

| Ziel | Zusatzaktion bei Haken |
|--------|--------------------------|
| User | Block über `C227489sZ.A01` → `C34631Yx` `blocklist`-IQ (Abschnitt 8), Blockgrund `null`, Einstiegspunkt = `flow`, `deleteChat` = Arg `shouldDeleteChatOnBlock` |
| Gruppe | Gruppe-verlassen-Task (`C98C` / `C9CI`, ausgeführt mit der Gruppen-JID; Leave-Semantik inferred) |
| Kanal | gemeldeten Kanal lokal ausblenden (`NewsletterReportCompletionListener`, Flag **25218**), dann Newsletter-Exit/Unfollow-Flow |

Die Report-IQ wird zuerst gesendet; der Block/Leave läuft nach Rückkehr der RPC, unabhängig von deren Ausgang (inferred aus dem Kontrollfluss, kein Erfolgs-Check vor `triggerExtraAction$2`).

### 3.3 Bot-Chats und lokale Effekte (found)

Bot-Chats überspringen `SpamReportRepo`: der Client ruft `BotMessageHelper/reportUgc` (`E1J.GENERIC`, `C27847C7h`) und behandelt es als Erfolg (`C214999If`); die Wire-Form ist unbekannt. Für andere Chats macht `C24120Ab1` Case 4:

| Schritt | Effekt |
|------|--------|
| keine Nachricht ausgewählt | sammelt die letzten **5** Nachrichten des Chats (`C14680f4.A01(..., 5, true)`; System-Typ-Zeilen ausgeschlossen, kein `from_me`-Filter in dieser Variante) als gemeldeten Inhalt |
| User-Chat | lokales Log `S3q.A0C(jid, localCode(flow), ...)`, `OptimisedDeliveryConversionLoggingController/handleUserReport`; Flag **20085** gatet `H0J.A00(jid, ...)` (Zweck unbekannt) |
| nach RPC | `contacts.is_spam_reported = true` (`ContactManagerDatabase/updateIsReportedSpam`), `C31S.A01(...)`, kein Check des RPC-Ergebnisses im sichtbaren Flow |

---

## 4. Stanza-Hülle und Namespace

### 4.1 Der Grund-Node wird in die IQ gemerged (found)

Die RPCs emittieren nicht zwei `spam_list`-Siblings. Die Haupt-`spam_list` (jid, Nachrichten) und der Grund-Node `C9E2` (ein `<iq to="s.whatsapp.net" xmlns="spam"><spam_list .../></iq>`-Fragment) werden mit `C10340Uk.A04` kombiniert, was Attribute und gleichnamige Kinder mergt (abweichende Attributwerte oder Kinderzahlen brechen den Merge ab). Ergebnis:

```xml
<iq type="set" id="<n..>" to="s.whatsapp.net" xmlns="spam">
  <spam_list jid="<reported>" spam_flow="<entry point>" wi_trace_id="<24 chars>">
    ...children...
  </spam_list>
</iq>
```

Belege: `C9EN`-Ctors für 18-23 rufen `C9E2.A00(iq, reasonNode)` = `iq.A04(node)` auf; `C9E2` Case 5 baut `iq{to, xmlns="spam"} > spam_list{wi_trace_id, spam_flow}`; `C19380nJ.A00.getServer() = "s.whatsapp.net"`. Die IQ-`id` kommt von `MessageClientSmaxWrapper.A01()` (`n<hex counter>`, `C10140Tq.A0H`). Sende-Timeout 32000 ms (`A0F(node, id, cont, type, 32000, ...)`); eine Null-Antwort (Timeout/Zustellfehler) wird zu `C216549Uq`.

Typen 0 und 1 setzen `xmlns="w:g2"` und `to=<group>` wörtlich; Typen 18-23 bauen `<iq type="set">` und verlassen sich für `to` und `xmlns` auf den Merge. (In 2.27.2.2 geändert: `w:g2`-Literale stehen in den Ctors `$t=0`-`3` — `$t=1` ist der Report-to-Admin-Ctor, die anderen sind Gruppen-Ops wie `sub_group_suggestions_action` und `remove`/`linked_groups`; die smax-Report-Ctors 19-24, der Gruppen-Report eingeschlossen, tragen kein `xmlns`/`w:g2`-Literal und verlassen sich weiter auf den Merge; das On-Wire-xmlns für smax-Typen bleibt inferred aus dem Merge.) Die an den Sender übergebene Typ-Id ist **98** (Gruppe, Newsletter, Event) und **385** (Report-to-Admin).

### 4.2 Optionale Siblings, gemergt in `spam_list`

| Node/Attr | Quelle | Gate | Tier |
|-----------|--------|------|------|
| `spam_flow` | `flow`-Argument, normalisiert von `C9ZJ` | immer | found |
| `wi_trace_id` (genau 24 Zeichen) | `$wiTraceId` von `reportAsSpam$1` | optional | found; Herkunft des Werts unbekannt |
| `is_known_chat` = `"true"`/`"false"` | `C33446EhE.A09` | Flag **22256**; User: Adressbuch-Check, Gruppe: Gruppenmitgliedschafts-Check | found |
| `biz_opt_out`-Kind | `C33446EhE.A07` | Business-Discovery-Datensatz existiert | found (siehe 8.3) |

---

## 5. Stanzas pro Typ

`from`/`to` eines `<message>`-Items: beim User-Pfad setzt der anonyme Node `C9E4` `to=<jid>`, wenn die Nachricht ausgehend ist (`key.fromMe`), sonst `from=<jid>`. Anzahlen sind Builder-Gates (`AbstractC10350Ul.A07`).

### 5.1 User (Typ 20)

```xml
<iq type="set" id to="s.whatsapp.net" xmlns="spam">
  <spam_list jid="<userJid>" spam_flow="chat" wi_trace_id="...">   <!-- jid: UserJid or interop jid (C99O) -->
    <message from|to="<userJid>" t id deleted_reason>              <!-- 0..210 items -->
      <raw v="2" local_message_type="<int>" mediatype="<enum>"><proto bytes></raw>
      <content_validation type="e2e_proto_message|mms_retry|plaintext_v3">
        <reporting_token v="<n>"><tag, min 6 bytes></reporting_token>
        <reporting_token_key><key, 16-32 bytes></reporting_token_key>
      </content_validation>
    </message>
    <call .../>                                                    <!-- 0..5 items, section 2.2 -->
    <extension_screen extension_id session_id t name entry_point>  <!-- 0..5, business Flows context (A0B), data child -->
    <biz_opt_out business_discovery_timestamp business_discovery_id business_discovery_entry_point/>
  </spam_list>
</iq>
```

Der Builder nimmt drei Item-Listen mit Caps 210 (Nachrichten), 5 (Anruf-Items), 5 (nachrichtenlose Business-Flow-Items, `C33446EhE.A0B`: letzte 5 Einträge des Per-Business-Stores `messageless_flow_ids_per_business_<jid>`, Node `extension_screen`). `jid` wird nur gegen `UserJid` und `C99O` validiert; kein `subject` auf diesem Pfad.

### 5.2 Gruppe (Typ 19)

```xml
<iq type="set" id to="s.whatsapp.net" xmlns="spam">
  <spam_list jid="<groupJid>" source="<adderJid?>" subject="<group name>" spam_flow="group_info_report">
    <message from="<senderJid>" t id>...</message>     <!-- 0..210 -->
  </spam_list>
</iq>
```

- `source` ist **der User, der den Reporter zur Gruppe hinzugefügt hat**, nicht der Reporter. Er wird aus der lokalen Systemnachricht ("me joined") per SQL `GET_GROUP_ADDER_JID_SQL` gelesen (`C16100hT.A01`, `action_type` 12/124/144/127, `is_me_joined = 1`). Optional. (found)
- `subject` ist der Anzeigename der Gruppe aus dem Kontaktdatensatz (`C06290Dn.A07().A00.A0b`; Feldbedeutung inferred), leerer String `""` für Community-Elterngruppen oder wenn kein Datensatz existiert (`Voip.REJECT_REASON_DECLINED` ist `""`). Er ist kein Grund. Längen-Gate 0..65536. (found)
- Eine vierte Liste im Ctor wirft (`getNode`), wenn sie nicht leer ist; die RPC übergibt eine leere Liste.

### 5.3 Newsletter (Typ 21) und Status-Post (Typ 22)

```xml
<spam_list jid="<newsletterJid>" subject="<channel name or ''>" spam_flow="newsletter_info_report">
  <message from="<newsletterJid>">...</message>        <!-- 0..65 -->
</spam_list>
<spam_list jid="<statusPosterJid>" spam_flow="status_post_report">
  <message from="<posterJid>">...</message>           <!-- 1..2 items, only the first selected status is passed -->
  <biz_opt_out .../>                                   <!-- optional -->
</spam_list>
```

Newsletter-`subject` = Kanalname (`C2130898y.A0j`), `""` wenn unbekannt (found). Status-Reports verwenden ihre eigenen Token-Tabellen `status_reporting_info` / `status_reporting_content`.

### 5.4 Channel-Status V2 (Typ 23)

```xml
<spam_list jid="<newsletterJid>" spam_flow="...">
  <status server_id="<99..2147476647>" t="<1577865600..4102473600>">...</status>
</spam_list>
```

Der Status wird über `server_id` + Timestamp identifiziert, kein hochgeladener Inhalt. Der Inhalt des `status`-Kinds (`InterfaceC35700FdB`) ist nicht aufgelöst.

### 5.5 Event (Typ 18)

`<spam_list event_id="<1..64 chars>" spam_flow="..."/>`, kein `wi_trace_id` (Einargument-Pfad `C9E2(String)`). Nachricht an Admins (Typ 0): Abschnitt 9.1.

---

## 6. Gemeldeter Inhalt und Tokens

### 6.1 Was hochgeladen wird (found)

`C33446EhE.A0A(fmsg, entryPoint)` baut ein Nachrichten-Item pro gemeldeter Nachricht:

| Teil | Detail |
|------|--------|
| `<message>`-Attribute | `t` (Nachrichten-Timestamp, 0..2^53), `id` (Stanza-Id), `from`/`to`-JID, `deleted_reason` = `view_once_opened` / `view_once_expired` |
| `<raw v="2" local_message_type mediatype>` | neu serialisiertes `Message`-Protobuf (`C30628DTw` mit `MessageContextInfo` `C30624DTs`); `local_message_type` = interner Nachrichtentyp-Int |
| `<content_validation>` | Token + Schlüssel (6.2) |
| Meta-Flags | `<edit v="1">` (bearbeitet), `<multicast/>` (Broadcast-Flag 64), `<url_number/>` (Flag 4), `<url_text/>` (Flag 2), Template-Id, `hsm`-Tid, `iab reported_link`, `original_sender` / `group_history_sender`, Payment-Varianten `futureproof`/`request`/`send` (`pay`), `reported_push_name` |
| `<reporting>`-Kind | Flag **5718**: aus den `reporting_info`-Zeilen der Nachricht gebaut (`C23070uA.A03`), bis zu 1000 Einträge (`C31085Dfd` Case 28); Schema pro Eintrag nicht vollständig gelesen |
| alternative Carrier | `<plaintext>`, `<enc type=msg|pkmsg|skmsg|media|text>`, `<reporting_content>` (`C31084Dfc`, `C31081DfZ`) |

`mediatype` (33 Werte, found): `audio, avatar_sticker, buttons_response, catalog, cataloglink, collection, contact, contact_array, document, genai_sticker, gif, image, invite, list, list_response, livelocation, location, native_flow_response, order, product, productlink, product_list, ptt, ptv, sticker, sticker_pack, system, unknown, url, user_created_sticker, vcard, video, 1p_sticker`.

OTP-Template-Nachrichten: der Platzhalter `<code>` in Button-Titeln wird vor der Serialisierung durch den echten Code ersetzt (`AbstractC32303E8u.A00`). View-Once: wenn die Nachricht View-Once ist und bereits geöffnet/abgelaufen und der Origin nicht `media_viewer` / `view_once_viewer` ist, ist `A06` true und der Serialisierungsblock wird übersprungen. Ob das Item dann ein leeres oder fehlendes `raw` trägt, ist inferred (Deklaration im Decompile nicht initialisiert).

Mediendateien werden durch diese Stanza nicht erneut hochgeladen; die serialisierte Nachricht trägt die Medienreferenzen (inferred; kein Upload-Call gefunden). Die Stanza hält das Plaintext-Proto und den Schlüssel zusammen, sodass der Server den Inhalt lesen kann: Nodes **found**, Lesbarkeit **inferred**.

### 6.2 Reporting-Token und -Schlüssel (found)

```xml
<content_validation type="e2e_proto_message">          <!-- "mms_retry" when the stored token row has retry mode 1 -->
  <reporting_token v="<int>"><tag, >=6 bytes></reporting_token>
  <reporting_token_key><key, 16..32 bytes></reporting_token_key>
</content_validation>
```

Zusammengesetzt in `C33446EhE.A03` aus der gespeicherten Zeile (`C34539Ez0`): Token-Bytes (`A05`), Version (`A02`), Stanza-Id (`A03`), Schlüssel (`A07`). Fehlt der Schlüssel, wird er neu abgeleitet: `C33364Efs.A06(chat, sender, stanzaId, messageSecret)` → native `WCMMessageSecretAPIUsecaseCreateDerived(secret, stanzaId, sender, receiver, 5)` (Use-Case-Id **5**; Non-User-Chats laufen über `JniBridge`-Varianten). Fehlen Schlüssel und 6-Byte-Token beide/sind sie null, loggt der Client `ReportingToken/MissingFkAtReport` und verwendet einen 32-Byte-Null-Schlüssel. Ein fehlendes Token liefert `null` (`ReportingToken is null`, Item hat keine `content_validation`).

### 6.3 Token-Lebenszyklus (found, sofern nicht anders vermerkt)

| Phase | Detail |
|-------|--------|
| Ausgehende Nachricht | Builder `C35241aW.A00(token16, v)` → `<reporting><reporting_token v="<n>">16 bytes</reporting_token></reporting>`. Token = erste 16 Bytes von `HMAC-SHA256(key, canonicalContent)` (`C35241aW.A04`, `AbstractC38971i1.A00`). `canonicalContent` = Nachrichten-Proto mit versionsabhängiger Feldfilterung (`A07`, streicht ausgewählte Unterfelder von Feld 35; Lesen inferred). Aufrufer des Builders nicht nachverfolgt |
| Gruppenverlauf-Share | `F6C` (`GhsReportingTokenMessageSendStanzaContributor`): für Typ-117-Nachrichten `<reporting>` mit einem Kind pro Eintrag (Attr `id`, Kind `<reporting_token v>`) |
| Eingehende Nachricht | Stanza-Kind `<reporting validation_policy?><reporting_tag>BYTES</reporting_tag><reporting_token v>BYTES</reporting_token></reporting>`, geparst von `C34764F6h` / `C1S0`, Flag **5718**; Tag und Token beide optional, Tag erforderlich |
| Speicherung | Tabellen `reporting_info` (`reporting_tag`, `stanza_id`, `is_message_add_on`, `send_timestamp`, `receive_flow`) und `reporting_info_content` (`reporting_token`, `reporting_token_content`, `reporting_token_version`, `reporting_token_key`); `message_conditional_reveal.reporting_token_info` (Blob); `group_history_share_reporting_info`; `status_reporting_info` |
| Verlauf | `WebMessageInfo.reportingTokenInfo`-Feld **62** = `ReportingTokenInfo` (`DR0`): `reportingTag` **1** Bytes, `reportingTagTimestamp` **2** uint64; Flag **6578** |
| Cleanup | `reporting_info*`-Zeilen werden gelöscht, wenn `receive_timestamp` älter als ein Cutoff ist (`FP7` Case 6); Cutoff-Wert nicht aufgelöst |
| Alt. Validierungs-Node | `<reporting_validation><reporting_tag id ts_s participant>bytes</reporting_tag></reporting_validation>` (`C31081DfZ`) |

Wer `reporting_tag` ausstellt und wie der Server das Token verifiziert: serverseitig, unbekannt. Die Paarung (Tag in der Stanza, Token+Schlüssel im Report) ist inferred.

---

## 7. `spam_flow`-Einstiegspunkte

97 Werte (found, `C9E2` Case 5, Reihenfolge = Array-Reihenfolge). Das `flow`-Argument läuft durch `C9ZJ.A00`, das **78** von ihnen akzeptiert und sonst `IllegalArgumentException("Invalid BlockSpamReportOrigin value")` wirft. Alle sechs RPC-Wrapper rufen es auf, und `SpamReportRepo.A02` fängt die Exception und gibt einen Fehlschlag zurück (clientseitiger Fehler, keine Stanza gesendet). Die 78 sind eine strikte Teilmenge der 97. Die 19 abgelehnten Werte: `account_info, account_info_report_as_guest_user, block_dialog, call_log, call_spam_dialog_block, channel_status_report, chat_fmx_card_report_as_guest_user, chat_list_context_menu_block, chat_list_swipe_delete_block_upsell, chat_list_swipe_delete_report_upsell, ent_client, frx, group_chatlist_swipe_leave_report_upsell, group_info, guest_call_participant_report, guest_call_report, overflow_menu, overflow_menu_community_report, payment_transaction_report`. Diese sind wahrscheinlich Block-only oder andere RPC-Origins (inferred). `channel_status_report` ist im Enum vorhanden, wird aber von `C9ZJ` abgelehnt; welchen Flow der Channel-Status-Caller übergibt, ist unbekannt.

**In 2.27.2.2 geändert** (found; Enum `X/BHh`, `new-array` Größe 0x6d; Validator `X/Bd3`):

| Punkt | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| `spam_flow`-Enum-Größe | 97 | **109**: alle 97 alten Werte behalten, 12 hinzugefügt (unten) |
| Validator akzeptiert | 78 | **93** Eingaben: 91 Enum-Werte + 2 Aliase, die auf einen Wire-Wert umgeschrieben werden (`payments_home_consumer` → `payment_transaction_report`, `chat_fmx_intro_card` → `user_controls_stop_block`; die beiden Alias-Eingaben sind keine Enum-Werte) |
| Abgelehnte Enum-Werte | 19 | **18**: die 19 oben minus `call_spam_dialog_block` (jetzt akzeptiert); `payment_transaction_report` ist nur über den Alias erreichbar |
| Fehlertyp | `IllegalArgumentException` | `IllegalStateException` (gleiche Meldung, gebaut von `X/2JB.A0s`); `SpamReportRepo` fängt weiter `Exception` und gibt einen Fehlschlag zurück |
| Caller | alle sechs Wrapper | `Individual`, `Group`, `Newsletter`, `Status` (zwei Stellen), `ChannelStatus` rufen ihn direkt auf; `X/Ccs` (Event-Pfad-Caller laut Research archive, Verknüpfung inferred) referenziert ihn ebenfalls; `CallSpamReportRpc` hat keinen Aufruf |

Die 12 hinzugefügten Werte, alle von `X/Bd3` akzeptiert: Anrufe `call_history_likely_spam_intervention_block`, `call_info_likely_spam_education_block`, `post_spam_call_feedback_inside_app_block`, `post_spam_call_feedback_outside_app_block`; FMX-Karten `chat_fmx_card_v2_block`, `chat_fmx_card_v2_block_suspicious`; Chat `chat_theme_screen_overflow_menu_report`; On-Device-Scam-Alerts (Gruppen) `odml_scam_alert_group_banner_exit`, `odml_scam_alert_group_banner_trust`, `odml_scam_alert_group_blocker_exit`, `odml_scam_alert_group_card_exit`, `odml_scam_alert_group_card_trust`. Welcher Build welchen Wert hinzugefügt hat, ist unbekannt. Die Oberflächen-Tabelle oben ist die 97-Werte-Liste von 2.26.41.6; die 12 Werte passen in die hier genannten Oberflächen-Zeilen.

| Oberfläche | Werte |
|---------|--------|
| Chat / 1:1 | `chat`, `message_menu`, `overflow_menu`, `overflow_menu_report`, `overflow_menu_block`, `block_dialog`, `block_header_chat`, `chat_list_block`, `chat_list_context_menu_block`, `chat_list_noinsub_block`, `chat_list_swipe_delete_block_upsell`, `chat_list_swipe_delete_report_upsell`, `triggered_block`, `notification_block`, `missed_call_notification_block`, `feedback_not_interested_block`, `user_controls_stop_block`, `media_viewer`, `view_once_viewer`, `account_info`, `account_info_block`, `account_info_report`, `account_info_report_as_guest_user`, `album_media_menu_report`, `iab_menu_report`, `extension_menu_report`, `comment_actions_bottom_sheet`, `payment_transaction_report` |
| Spam-Banner | `1_1_spam_banner_block`, `1_1_spam_banner_report`, `1_1_old_spam_banner_block`, `one_to_one_spam_banner_block_server_flagged_suspicious`, `user_initiated_chat_suspicious_banner_block`, `user_initiated_chat_suspicious_banner_safety_tools_block`, `user_initiated_chat_suspicious_banner_safety_tools_report`, `dependant_chat_request_banner_decline_report_upsell`, `dependant_unknown_conversation_trust_signals_block` |
| FMX-Sicherheitskarten | `chat_fmx_card_block`, `chat_fmx_card_block_suspicious`, `chat_fmx_card_block_server_flagged_suspicious`, `chat_fmx_card_report_as_guest_user`, `chat_fmx_card_safety_tools_block`, `..._block_suspicious`, `..._report`, `..._report_suspicious`, `user_initiated_chat_fmx_card_safety_tools_block`, `..._report`, `trust_question_bottomsheet_block_server_flagged_suspicious` |
| On-Device-Scam-Alerts | `odml_scam_alert_blocked_composer_block`, `odml_scam_alert_bottom_sheet_block`, `odml_scam_alert_bottom_sheet_trust`, `odml_scam_alert_fmx_card_block`, `odml_scam_alert_fmx_card_trust`, `odml_scam_alert_suspicious_banner_block`, `odml_scam_alert_suspicious_banner_trust` |
| Gruppe | `group_info`, `group_info_report`, `group_info_leave_report_upsell`, `group_spam_banner_exit`, `group_spam_banner_exit_group_history`, `group_spam_banner_report`, `left_group_spam_banner_report`, `group_safety_check_bottom_sheet`, `group_fmx_card_leave`, `group_fmx_card_leave_non_suspicious`, `group_chatlist_leave_report_upsell`, `group_chatlist_swipe_leave_report_upsell`, `group_overflow_menu_leave_report_upsell`, `community_home`, `community_announcement_group_suspicious_banner_exit_dialog`, `community_home_suspicious_banner_exit_dialog`, `overflow_menu_community_report` |
| Anrufe | `call_log`, `call_log_block`, `call_detail_overflow_report`, `call_detail_safety_tools_block`, `call_detail_safety_tools_report`, `call_spam_dialog_block`, `call_spam_dialog_report`, `guest_call_report`, `guest_call_participant_report` |
| Kanäle / Status / Events | `newsletter_info_report`, `newsletter_question_response_report`, `channel_status_report`, `status_post_report`, `status_question_answer`, `wamo_channel_report`, `event_home_report`, `event_info_report` |
| Business | `biz_account_info_block`, `biz_block_header_chat`, `biz_block_list`, `biz_call_log_block`, `biz_overflow_menu_block`, `biz_spam_banner_block`, `ent_client`, `frx` |

Die Wahl `*_suspicious` vs. normal für FMX-Karten erfolgt in `C230769yA.A05` aus `A0D(userJid)` (Kontakt bekannt oder nicht); dieses Prädikat ist inferred als Adressbuch-Check. Die `server_flagged`-Varianten werden nach Kartentyp gewählt; woher das Server-Flag kommt, ist unbekannt.

`wi_trace_id`: optionales 24-Zeichen-Attribut, vom Aufrufer durchgereicht; sein Generator wurde nicht gefunden (unknown). Es ist auch ein Feld des WAM `wam_spam_report_perf` (11.3).

---

## 8. Block, Gründe und Business-Kontext

### 8.1 Block-IQ (found, Bereich `C34631Yx.A0M`)

```xml
<iq to="s.whatsapp.net" id="<id>" type="set" xmlns="blocklist">
  <item action="block|unblock" jid="<chat jid>" dhash="<list hash?>" pn_jid|username|display_name|unknown_identifier="...">
    <biz_opt_out first_message="true|false|none" reason="<code>" reason_description="<text>"
                 entry_point="<flow>" business_discovery_entry_point business_discovery_timestamp business_discovery_id/>
  </item>
  <entry_point source="<flow>"/>
</iq>
```

`biz_opt_out` und `entry_point` werden nur für `action="block"` emittiert. `jid` wird per Einstellungs-Check (`zA02`-Verzweigung; exakte Regel nicht vollständig gelesen) zwischen der PN- und der LID-Form gewählt; bei einem Block ist der zusätzliche Identifier eines von `pn_jid` / `username` / `display_name` / `unknown_identifier="true"`. Timeout 20000 ms. Einstiegspunkte, die mit `odml_scam_alert_*` beginnen, werden zu `1_1_spam_banner_block` umgeschrieben (`odml_scam_alert_fmx_card_block` → `chat_fmx_card_block`). PSA-Chats verwenden eine andere IQ (`xmlns="w:comms:chat"`, `<blocking action>`). Fetch: `type="get"`, optionales `<item dhash>`.

### 8.2 Blockgründe (found)

Hardcodierter String → lokaler Int in `AbstractC227579sl.A00`: `no_longer_needed`/`no_longer_interested` = 1, `no_sign_up` = 2, `spam` = 3, `offensive_messages` = 4, `otp_did_not_request` = 5, `scam_or_fraud` = 6, sonstiges = 0. `RunnableC40792Hpk` mappt dieselben Strings auf einen zweiten Code-Satz. Diese Ints fließen in lokale Log-Aufrufe; ob sie einen Server erreichen, ist unbekannt.

Business-Block-Sheet (`C24126Ab7`): Server-Grund-Map, falls nicht leer, sonst `no_longer_needed, no_sign_up, spam, scam_or_fraud, other`; OTP-Template-Chats: `no_longer_interested, otp_did_not_request, other`.

### 8.3 Business-Discovery-Kontext (found)

`C33446EhE.A07` liest den Business-Discovery-Datensatz für die gemeldete JID (Store `LA8`): Timestamp, Id, Einstiegspunkt. Einstiegspunkt-Enum (18 + `unknown`): `biz_profile, broadcast_list_context_menu, catalog_link, click_to_chat_link, contact_card, contact_search, ctwa, global_search_new_chat, group_participant_list, message_short_link, other_qbm, otp_qbm, phone_number_hyperlink, product_link, promotional_qbm, qr_code, status, transactional_qbm`. Er wird sowohl Reports (`biz_opt_out` unter `spam_list`) als auch Blocks angefügt. Dies sind die einzigen im Client gefundenen Signale dafür, wie dieser Chat begonnen hat.

### 8.4 Report-Grund-Listen (found)

Nur Business-Ads haben eine auswählbare Liste. `ReportReasonListFragment` startet leer und wird gefüllt aus `<iq xmlns="w:biz" type="get"><mobile_config name="biz_report_reasons" v="1" report_type="status_ad|business_user"/></iq>` (Antwort `mobile_config` > `list` mit `name`, `v`, `country`). Hardcodiertes Fallback-Enum (`EnumC37888GeT`): `scam_or_fraud`, `pretending_impersonation`, `illegal_dangerous`, `inappropriate_hateful_violent`, `dont_like_ad`. Wann das Fallback verwendet wird: inferred als Server-Liste nicht verfügbar. Es gibt keinen Grund-Picker für gewöhnliche User-/Gruppen-/Nachrichten-Reports; der einzige "Grund" auf der Leitung ist `spam_flow`.

---

## 9. Report an Gruppen-Admins

### 9.1 Senden und Abrufen (found, `RtaXmppClient`)

```xml
<!-- reportMessageToAdmin, type 0, smax 385 -->
<iq to="<groupJid>" type="set" xmlns="w:g2" id><reports><report message_id="<stanza id>"/></reports></iq>

<!-- getReportedMessages, admin side -->
<iq to="<groupJid>" type="get" xmlns="w:g2" id><reports/></iq>
<!-- response: report{message_id} > reporter{jid, timestamp} x1..19999 -->
```

(Re-verifiziert in 2.27.2.2: `RtaXmppClient` `reportMessageToAdmin` / `getReportedMessages`, smax-Id 385 `0x181`, Builder-Ctor `$t=1`.) Es wird kein Inhalt, Token oder `spam_flow` gesendet; nur die Nachrichten-Id. Fehler loggen nur `Rta::<op>/onError: <code>` oder `/onDeliveryFailure: Network Failure`.

### 9.2 Member-Report-Toggle (found)

`$t=1`: `<iq to="<groupJid>" type="set" xmlns="w:g2"><allow_admin_reports/></iq>` (aktivieren) oder `<not_allow_admin_reports/>` (deaktivieren), smax 384. Die Nodes sind direkte Kinder der IQ, nicht in einen `group`-Node eingewickelt. Der Builder akzeptiert bis zu vier Geschwister-Einstellungs-Nodes in einer IQ.

---

## 10. Server-Antwort und Abschluss-Dialoge

### 10.1 Antwort (found)

Erfolg (`type=result`): Kind `report` mit Attribut `id` (max. 20 Zeichen) → `C213959Ch.A01` → an die UI als Report-Id zurückgegeben. Fehler (`<error code text>`), pro Response-Klasse:

| Code | Name | Individual | Group | Newsletter | Status | Status V2 | Event |
|------|------|------------|-------|------------|--------|-----------|-------|
| 400 | `bad-request` | x | x | x | x | x | x |
| 403 | `forbidden` | x | | | x | x | |
| 429 | `rate-overlimit` | x | | | x | x | |
| 500 | `internal-server-error` | x | x | x | x | x | x |
| 501 | `feature-not-implemented` | x | x | | | | x |
| 548 | `report-token-validation-fail` | x | x | | x | | x |

### 10.2 Abschluss-Dialoge

`H2U` entscheidet aus der Report-Id und Gates, dann baut `C5BD` das Fragment (`arg_report_id`, `arg_is_ad_report`):

| Gate | Dialog |
|------|--------|
| Flag **25818**, User-Chat, Nachricht vorhanden | `NciiCompletionDialogFragment` |
| Flag **6145** | `DsaCompletionDialogFragment` (EU) |
| Flag **14249** | `UkOsaCompletionDialogFragment` |
| Flags **12987** / **12990** | `AustraliaOsaCompletionDialogFragment` |

Alle außer NCII brauchen eine nicht-null Report-Id; keine Id bedeutet kein Dialog.

---

## 11. Abuse-Signale auf dem Client

### 11.1 Was der Client über den Inhalt hinaus sendet (found)

Einstiegspunkte mit `*_server_flagged_suspicious` bedeuten, dass die Karte für einen Chat gezeigt wurde, der durch ein anderes Signal als den lokalen Kontakt-Check markiert wurde; wie der Client dieses Flag erfährt, ist unbekannt. In Reports gesendet: `is_known_chat`, `biz_opt_out` (wie der Business-Chat begann), Anruf-Items (Dauer, wer beendet hat, Beendigungsgrund), Business-Flows-`extension_screen`-Kontext, `source` (wer mich zur Gruppe hinzugefügt hat), `reported_push_name`, Forward-/Broadcast-/URL-Flags je Nachricht, Bearbeitet-Flag, View-Once-Zustand, Einstiegspunkt, optionale `wi_trace_id`.

### 11.2 On-Device-Scam-Erkennung (found, eingeschränkt)

`com.whatsapp.integrityai` führt einen heruntergeladenen Modell-Satz (`scam_detection`) on-device per ExecuTorch aus (`ScamDetectorImpl`, `EmbeddingProviderImpl`, `InputFeatureProviderImpl`; Features `mostRecentSenderScore`, `isCountryMismatch`). Ergebnisse steuern Warnbanner/-sheets und die obigen `odml_scam_alert_*`-Einstiegspunkte. Ein lokaler JSON-Scan-Datensatz (`outcome`, `inputs`, `model_info`, `verification`) wird in einen `FileStash` geschrieben, wenn `integrity_warning_report_enabled` (`C57375Pog`). Kein Upload dieses Datensatzes wurde gefunden (unknown). Es ist unabhängig von der `spam`-Report-Stanza.

### 11.3 Telemetrie (found)

WAM `wam_spam_report_perf` (`C97R`, Id 6310): `dedup_key`, `report_attempt_count`, `report_duration_ms`, `report_error_code`, `report_spam_flow`, `report_status`, `wi_trace_id`. Fehlercode-Mapping in `reportAsSpam$1`: Abbruch -4, Timeout/keine Antwort -1, andere Exception -3, Protokollfehler = IQ-Fehlercode.

---

## 12. Baileys

Paket `baron-baileys-v2` hat keine Report-API. Die Formen unten stammen aus den gefundenen Nodes und sind ungetestet.

```ts
// report to group admins (smallest, no token needed)
await sock.query({
  tag: 'iq',
  attrs: { to: groupJid, type: 'set', xmlns: 'w:g2' },
  content: [{ tag: 'reports', attrs: {}, content: [
    { tag: 'report', attrs: { message_id: stanzaId } } ] }]
})
```

Die User-/Gruppen-/Kanal-Report-Formen folgen Abschnitt 5 (eine gemergte `spam_list`, `xmlns: 'spam'`, `to: 's.whatsapp.net'`).

| Warum es fehlschlägt (alles inferred) | Ursache | Fix |
|--------------|-------|-----|
| Fehler 548 oder stiller No-Op | kein gültiges Reporting-Token/-Schlüssel: Baileys verwirft das `<reporting>`-Kind eingehender Nachrichten und leitet den Schlüssel nie ab | `reporting_tag`/`reporting_token` beim Empfang parsen, pro Nachricht speichern, Schlüssel aus `messageSecret` (Use-Case 5) zum Report-Zeitpunkt ableiten |
| 400 | `jid` falscher Klasse (muss für Typ 20 User/Interop sein), Item-Anzahlen über den Caps, falscher `spam_flow`-Typ | `spam_flow`-Strings aus Abschnitt 7 verwenden; unter 210 / 5 Items bleiben |
| abgelehnte IQ | zwei `spam_list`-Siblings (Grund als zweiter Node gesendet) statt einem gemergten Node | einen `spam_list` mit allen Attributen senden |

`wi_trace_id` und `is_known_chat` sind beide im Builder optional; ob der Server Reports mit fabrizierten Tokens akzeptiert, ist unbekannt.

---

## 13. Fehlerfälle

| Symptom | Ursache | Tier |
|---------|-------|------|
| Toast `str3bf8`, nichts gesendet | `C9ZJ` hat den `flow`-Wert abgelehnt (`Invalid BlockSpamReportOrigin value`; 2.27.2.2: `X/Bd3`, `IllegalStateException`) | found |
| Fehlschlag `unrecognized jid` | Chat-JID ist weder User, Gruppe, Status noch Newsletter | found |
| Report "schlägt fehl" ohne Toast | Server-Fehler 548: `C9ZI.A00` gibt dasselbe Nicht-Fehler-Ergebnisobjekt wie der Bot-Pfad zurück | found |
| generischer Fehler-Toast | 400/403/429/500/501, oder Timeout (32 s) → `C216549Uq` | found |
| gemeldeter Inhalt fehlt | View-Once geöffnet/abgelaufen und Origin kein Viewer; Nachricht hat kein gespeichertes Token | found / inferred |
| lokaler Zustand sagt gemeldet, Server hat abgelehnt | `is_spam_reported` wird nach der RPC ohne sichtbaren Ergebnis-Check geschrieben | found (Ablauf), inferred (Konsequenz) |

---

## 14. Wichtige Unterscheidungen

| Nicht verwechseln | Mit |
|----------------|------|
| `spam_list@source` | dem Reporter. Es ist der User, der den Reporter zur Gruppe hinzugefügt hat |
| `spam_list@subject` (Gruppe, Kanal) | einem Grund. Es ist der Gruppen-/Kanalname |
| `spam_flow` | einem Report-Grund. Es ist die UI-Oberfläche, die den Report ausgelöst hat (97 Werte; 109 in 2.27.2.2) |
| Report (xmlns `spam`) | Block (xmlns `blocklist`), Report-to-Admin (xmlns `w:g2`), Marketing-Opt-out (xmlns `optoutlist`, `C31105Dfx`, nicht weiter analysiert) |
| zwei `spam_list`-Nodes | einer gemergten `spam_list` (Attribute und Kinder kombiniert) |
| Anruf-Spam | Event-Spam. Anruf-Reports sind Typ 20 mit einem `call`-Item; Typ 18 ist `event_id` |
| `reporting_tag` (server-ausgestellt, bei Empfang gespeichert) | `reporting_token` (16-Byte-HMAC, mit ausgehenden Nachrichten gesendet und in Reports hochgeladen) und `reporting_token_key` (abgeleitet, hochgeladen) |
| Report-to-Admin | Report an WhatsApp. Der Admin-Report sendet nur `message_id`; kein Inhalt, kein Token |
| `wi_trace_id` (clientseitig gesendete Trace-Id) | die Report-Id, die der Server in `<report id>` zurückgibt |
| `report_block` | einen Wire-Wert. Es ist ein clientseitiger Analytics-/Toast-String; Blockieren ist eine eigene IQ |
| `allow_admin_reports`-Toggle (`$t=1`) | Report-to-Admin-Nachricht (`$t=0`) |

---

## 15. End-to-End-Ablauf

```
[User]                  [Client]                                        [WhatsApp server]
  │ Report / Block+Report    │                                               │
  ├────────────────────────▶│ ReportSpamDialogFragment(flow = spam_flow)     │
  │ confirm (+block/leave)   │ reportAsSpam$1                                │
  │                          │  bot chat ──▶ BotMessageHelper/reportUgc      │
  │                          │ SpamReportRepo.A02: route by JID class        │
  │                          │  C9ZJ(flow) ──✗ IllegalArgumentException      │
  │                          │  no message ──▶ last 5 messages from DB       │
  │                          │ serialize msgs (EhE) + token + key,           │
  │                          │ is_known_chat, biz_opt_out, call items        │
  │                          │ C9EN + C9E2 merged into ONE spam_list         │
  │                          │ ── iq set xmlns=spam to=s.whatsapp.net ─────▶│
  │                          │                                   verify token│
  │                          │◀── result <report id> | error 400/403/429/    │
  │                          │    500/501/548 (548 treated as success)       │
  │                          │ WAM wam_spam_report_perf                      │
  │                          │ contacts.is_spam_reported = 1                 │
  │                          │ extra action:                                 │
  │                          │  user ── iq set xmlns=blocklist (block) ────▶│
  │                          │  group ─ leave   channel ─ hide + exit        │
  │◀─ completion dialog (DSA / UK OSA / AU OSA / NCII; needs report id)      │
  │                                                                          │
  │ member: iq set xmlns=w:g2 to=group reports>report{message_id} ──────────▶│
  │ admin : iq get xmlns=w:g2 to=group <reports/> ◀── report > reporter      │
```

---

## 16. Unbekannt

| Punkt | Grund |
|------|--------|
| Serverseitige Token-Verifikation, `reporting_tag`-Ausstellung, wie `server_flagged` entschieden wird | Server-Logik, nicht in der APK |
| Herkunft von `wi_trace_id` | Generator im Decompile nicht lokalisiert |
| UI-Auslöser für Event-Reports, Wire-Form des Bot-Chat-Reports | nur Lambda-Aufrufer (`AYs`, `Aaa`) / `reportUgc` nicht über `C33437Eh4` hinaus nachverfolgt |
| Flow-String, den der Channel-Status-Report-Caller übergibt | `channel_status_report` wird von `C9ZJ` abgelehnt (in 2.27.2.2 weiterhin von `X/Bd3` abgelehnt) |
| Cutoff des `reporting_info*`-Cleanups | Aufrufer von `FP7` Case 6 nicht nachverfolgt |
| Upload des lokalen Scam-Scan-Datensatzes | kein Consumer gefunden |
| Schema pro Eintrag des Per-Nachricht-`reporting`-Kinds und Zweck des Flag-20085-Aufrufs | aus DB-Zeilen gebaut, Consumer-Logik nicht gelesen |
| Live-Akzeptanz jeder Stanza in Abschnitt 12 | kein Traffic wurde mitgeschnitten |
