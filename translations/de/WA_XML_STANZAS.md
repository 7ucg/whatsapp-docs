<!-- src-sha1: 63d0fdfddd50a3be0e2677a48c4b914185cd8cc2 -->
# WhatsApp XML Stanzas — Full RE Report
**Version:** WhatsApp Web `2.3000.1046183720` (wa-spec `xml-stanzas`-Extraktion) + WhatsApp Android `2.26.20.8`-Node-Bäume, Namespace-Literale erneut verifiziert bis `2.26.41.6` | **Datum:** 2026-12-03
**Umfang:** Binär-XMPP-Wire-Schicht (Noise-getunneltes Stanza-Protokoll), WhatsApp-Web-Smax-RPC-IQ-Operationskorpus, WhatsApp-Web-Server-Push-Stanza-Dispatch-Tabelle, WhatsApp-Android-`xmlns`-Namespace-Katalog, Android-`<call>`-VoIP-Stanza-Protokoll, SyncD-App-State-Sync, Companion-Device-Pairing, Payments-/WAM-/Encrypt-/ToS-/Bug-Report-Namespaces, plattformübergreifende (Web vs. Android) Namespace-/Versions-Deltas

---

## 1. Überblick

WhatsApps Wire-Protokoll unterhalb des Noise-Transports ist ein binär-XMPP-artiger „Stanza"-Baum (Tag + Attrs + Kinder, dieselbe Form über jede Client-Plattform hinweg). Dieser Report vereint zwei Brain-Themen, die diese Schicht aus zwei verschiedenen Client-Plattformen und zwei unabhängigen Extraktions-Pipelines dokumentieren:

| Fläche | Plattform | Extraktion | Evidenz-Klasse | Version |
|---|---|---|---|---|
| Smax-RPC-IQ-Operationskorpus (194 Ops) | WhatsApp Web | AST-Walk des lesbaren JS-Bundles (`wa-spec` `packages/xml/`) | `found in` (nie `tested on`) | `2.3000.1046183720` |
| Server-Push-Stanza-Dispatch-Tabelle (15 Root-Tags) | WhatsApp Web | Dieselbe Pipeline, imperativer Handler-Walk | `found in` (nie `tested on`) | `2.3000.1046183720` |
| `xmlns`-Namespace-Katalog + detaillierte Node-Bäume | WhatsApp Android | JADX-/Kotlin-statischer Dekompile | `found in` (nie `tested on`) | `2.26.20.8` (Node-Bäume), Namespace-Literale erneut geprüft bei `2.26.37.6`/`2.26.38.10`/`2.26.41.6` |

Beides ist **rein statische** Evidenz: Kein Traffic wurde mitgeschnitten, keine Stanza wurde auf einer der beiden Plattformen an einen Live-Server gesendet oder von ihm empfangen. Alles unten ist `found in` der Quelle (JS-Bundle oder dekompilierte APK), sofern nicht explizit als `inferred` oder `unknown` markiert. Die beiden Plattformen nutzen **unabhängig voneinander nummerierte Versionsschemata** — nichts in diesem Report vergleicht eine Web-Versionsnummer mit einer Android-Versionsnummer; wo beide dieselbe konzeptuelle Fläche dokumentieren (am direktesten die `<call>`/`call`-Stanza), wird der Querverweis inline benannt, nicht zu einer gemeinsamen Aussage verschmolzen.

---

## 2. WhatsApp Web — Smax-RPC-IQ-Operationskorpus

### 2.1 Extraktionsmethode

`found in` dem eigenen README des `wa-spec`-Pakets. Der Extraktor durchläuft jedes `WASmax*RPC`-Modul im täglich neu gebauten WhatsApp-Web-Bundle. Jede RPC bindet:

- Einen `WASmaxOut*Request`-Builder — ruft `smax(tag, attrs, ...children)` (`smax` = `WAWap.wap`) mit typisierten Attribut-Coercern auf: `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, optional gewrappt in `OPTIONAL(coercer, val)`.
- N `WASmaxIn*Response*`-Parser — nutzen `WASmaxParseUtils.*`-Primitive (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …), um die Server-Antwort zu dekodieren.
- Mixin-Wrapper `*BaseIQ<Type>RequestMixin` — werden verfolgt, um injizierte Attrs zu ermitteln (`id: generateId()`, Typ `get`/`set`).
- Die RPC-Bindung sendet über `WAComms.sendSmaxStanza` und liefert die erste Parser-Variante zurück, deren `.success` wahr ist.

Nicht-IQ-(Server-Push-)Stanzas nutzen einen anderen Recovery-Pfad — siehe §3.

### 2.2 Korpusgröße

**194 Operationen** in der `index.json` dieses Builds vorhanden (Top-Level-Key `operations`). Das README des Pakets selbst nennt, gezählt pro Modul statt pro benannter Operation: 121 RPC-Registrierungen → 102 Request-Bäume + 285 Response-/Incoming-Bäume, 3541 Attrs, 34 Xmlns, über den gesamten IQ-Korpus. Das sind **derselbe Korpus in unterschiedlicher Granularität**, keine Diskrepanz — `found in`.

### 2.3 Durchgerechnetes Beispiel — `CompanionHello`

`found in`. Modul `WASmaxMdCompanionHelloRPC`, Root-Tag `iq`, Xmlns `md`, Typ `set`. Der QR-/Link-Code-Companion-Pairing-Handshake; gebaut über Mixin `WASmaxOutMdBaseIQSetRequestMixin`.

```
iq[id=<generated stanzaId>, to="s.whatsapp.net", type="set", xmlns="md"]
  link_code_companion_reg[stage="companion_hello", jid=<userJid, arg t>,
                           contact_point_type=<string, arg t>,
                           contact_point_value=<string, arg n>,
                           should_show_push_notification=<bool?, arg a>]   (min=1 max=1)
    link_code_pairing_wrapped_companion_ephemeral_pub   (presence-only, no content typed)
    companion_server_auth_key_pub                       (presence-only)
    companion_platform_id[]content=bytes                (min=1 max=1)
    companion_platform_display                          (presence-only)
    link_code_pairing_nonce                              (OPTIONAL_CHILD, min=0 max=1)
```

Antworten (2 Varianten, passend zum eigenen Beispiel des README): `WASmaxInMdCompanionHelloResponseError` (Attrs `from`: jid, `id`: stanzaId, plus Fehler-Body) und eine `NotifyCompanion`-Erfolgsvariante.

### 2.4 Durchgerechnetes Beispiel — `GetGroupInfo`

`found in`. Modul `WASmaxGroupsGetGroupInfoRPC`, Root-Tag `iq`, Xmlns `w:g2`, Typ `get`; Mixin `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Antworten (3 Varianten): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. Der `Success`-Baum (vollständige Gruppen-Metadaten — Teilnehmer, Subject, Erstellung, Beschreibung, Ephemeral-Einstellungen) existiert in `index.json`, wird aber nicht in der Brain-Datei transkribiert (**unknown** Detail über diesen Verweis hinaus).

---

## 3. WhatsApp Web — Server-Push-Stanza-Dispatch-Tabelle

### 3.1 Root-Tag-Dispatch

`found in`. Alles, was der Client nur *empfängt*, geroutet über den äußeren Switch von `WAWebCommsHandleLoggedInStanza` auf den Root-Tag. Die `index.json` dieses Builds (Key `stanzas`) hat **15 Root-Tag-Einträge**:

| Root-Tag | Diskriminiert? |
|---|---|
| `ack` | nein |
| `call` | `__variants`-Merge (24-fach, siehe §3.4) |
| `chatstate` | `__variants`-Merge |
| `error` | nein |
| `failure` | nein |
| `ib` | nein |
| `iq` | `discriminator` + `variants`-Map |
| `message` | `discriminator` + `variants`-Map |
| `notification` | `discriminator` (`type`) + `variants`-Map (29 Varianten, siehe §3.2) |
| `presence` | `__variants`-Merge |
| `receipt` | `discriminator` (`type`) + `variants`-Map (siehe §3.3) |
| `status` | nein |
| `stream:error` | nein |
| `success` | nein |
| `xmlstreamend` | `noSchema: true` — Stream-Ende-Marker, geloggt/geackt, kein Payload (`found in`) |

Die eigene Schlagzahl des README für diese Fläche, gezählt pro Handler-Modul statt pro Root-Tag: 13 dispatchte Root-Tags / 37 Sub-Varianten / 46 extrahierte Handler-Bäume — derselbe Korpus, andere Granularität (`found in`).

Nicht-IQ-Handler werden rekonstruiert, indem die Dispatch-Tabelle durchlaufen wird und pro `WAWebHandle*`-Modul einer von drei Parsing-Stilen erkannt wird: eine `WADeprecatedWapParser`-Factory, eine inline `ParsableWapNode`-Methodenkette (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), oder Delegation an eine Smax-`receive*RPC` (festgehalten als `delegatesToRPC`, das Schema lebt dann im §2-Korpus statt dupliziert zu werden). Enum-Wertemengen werden in-place aufgelöst, indem `attrStringEnum`-/`attrEnum`-/`contentStringEnum`-Referenzen bis zu ihrer Modul-Level-Tabelle zurückverfolgt werden (`WASmaxIn*Enums`, ein handler-seitiges `Common`-Objekt, oder eine gewrappte `$InternalEnum`-/`$Mirrored`-Factory) — `enumValues` in der IR sind konkret aufgelöste Listen, keine Referenznamen (`found in`).

**Vorbehalt, aus der Quelle übernommen, nicht abgeschwächt:** Nicht-IQ-Schemas sind Best-Effort-Feldbeobachtung, kein strikter Spec. Pflicht- vs. optional wird aus der Accessor-Variante abgeleitet (`attrX` vs. `maybeAttrX`); Kardinalität wird aus `forEachChildWithTag`-/`mapChildrenWithTag`-Aufrufmustern abgeleitet. Der §2-IQ-Korpus ist als die strengere der beiden Flächen zu behandeln.

### 3.2 `notification` — 29-facher Dispatch

`found in`. Diskriminator `type`, Varianten: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

Durchgerechnetes Beispiel — Variante `newsletter`, gewählt, weil sie delegiert/graftet statt handgeparst zu werden:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: Client sendet ein `ack` zurück (`class="notification"`, `id`, `to`, `type`) — Modul `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

```
notification[from=<newsletterJid>, id=<stanzaId>, offline=<int?>, t=<int>, type="newsletter"]
  live_updates                                    (min=1 max=1)
    messages                                      (min=1 max=1)
      message[server_id=<int 99..2147476647>, id=<stanzaId?>, type=<literal "text"?>,
               edit=<literal "3"?>, is_sender=<literal "true"?>, t=<int?>]  (min=0 max=300)
        __variants: NewsletterQuestion, NewsletterEdit, NewsletterQuestionReply,
                     NewsletterRevoke, NewsletterText, NewsletterMedia,
                     NewsletterPollCreation, NewsletterQuizCreation,
                     NewsletterPollResultSnapshot, NewsletterWAMOEmpty,
                     NewsletterViewsCountViews, NewsletterViewsCountDeprecated
        meta[original_msg_t=<int 1577865600..4102473600>]      (min=1 max=1)
        plaintext[]content=bytes(1..1048576)                    (min=1 max=1)
        reactions -> reaction[code=<string>, count=<int, min=1>]   (max=1000)
        votes -> vote[count=<int, min=1>]content=bytes(32..32)     (max=1000)
        responses_count[count=<int, min=0>]
        rcat[]content=bytes
        forwards_count[count=<int, min=0>]
        views_count[count=<int, min=0>, type=<literal "views"?>]  (max=2)
```

12 Newsletter-Content-Message-Arten (Edit/Reaktion/Poll-Vote/View-Count/…) teilen sich einen `message`-Tag, unterschieden danach, welche optionalen Attrs/Kinder befüllt sind — derselbe „Disjunktions-Union"-Mechanismus wie bei `presence`/`chatstate`.

### 3.3 `receipt` — Variante `is-not-call-receipt`

`found in`. Diskriminator `type`, 4 Top-Level-Buckets: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. Die gewöhnliche Message-Delivery-Receipt ist `is-not-call-receipt`, delegiert an Parser `incomingMsgReceiptParser` (Modul `WAWebHandleMsgReceiptParser`), Handler `WAWebHandleMsgReceipt.default`.

| Attr | Richtung | Typ / Werte |
|---|---|---|
| `from` | eingehend | jid |
| `id` | beide | stanzaId |
| `t` | beide | time |
| `to` | beide | jid |
| `type` | beide | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | beide | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | beide | userJid? |
| `recipient` | beide | userJid? |
| `is_lid` | eingehend | bool? |
| `offline` | eingehend | int? |
| `server_id` | ausgehend | int |
| `sts` | ausgehend | string? |
| `client_thread_id` | ausgehend | string? |
| `conversation_thread_id` | ausgehend | string? |
| `privacy_token` | ausgehend | Literal `"false"` |
| `participant_pn` | eingehend | userJid? |
| `participant_username` | eingehend | string? |
| `peer_participant_pn` | beide | userJid? |
| `category` | beide | string |

### 3.4 `call` — gemergte Node, Web-Seite

`found in`, vom Extraktor als Best-Effort geflaggt. Einzelne gemergte Node, Handler `WAWebHandleVoipCall.handleCall`. Root-Attrs: `e` (time?), `from` (jid), `id` (stanzaId, beide), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (time?), `to` (jid, beide), `version` (int?), plus `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (optional), `group-jid` (optionale jid), `notify` (optional).

24-fache `__variants`-Kind-Disjunktion: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

Dies ist die Web-seitige Sicht auf dieselbe Wire-Fläche, die das Android-Thema als `<call>`-Stanza dokumentiert — siehe §5 und §8 für den Querverweis; die beiden Schemata sind unabhängig voneinander hergeleitet und nicht zu einer gemeinsamen Aussage verschmolzen.

---

## 4. WhatsApp Android — `xmlns`-Namespace-Katalog

`found in`, statische Analyse der WhatsApp-Android-`2.26.20.8`-APK-Sourcen („WhatsApp 2.26.20.8 APK sources", die eigene genannte Grenze der Quelle). Keine Aussage in diesem Abschnitt ist `tested on`.

### 4.1 Namespace-Überblick

| Namespace (`xmlns`) | Genutzt für | Detail |
|---|---|---|
| `w:g2` | Groups v2, Communities, AI Groups | In Groups/Communities-Thema abgedeckt, nicht hier |
| `w:mex` | MEX-Social-Features (GraphQL-over-WS) | In `mex-graphql`-Thema abgedeckt (Web-seitiges Gegenstück) |
| `usync` | Bulk-User-Data-Queries | In USync-Thema abgedeckt |
| `w:interop` | DMA-Interoperabilität (BirdyChat, Haiket) | In `interop`-Thema abgedeckt |
| `status` | Status-Privacy | §4.2 |
| `w:pay` | Payments UPI / Indien | §4.3 |
| `w:stats` | WAM-Statistik-Reporting | §4.4 |
| `encrypt` | Signal-Pre-Key-Abruf/-Austausch | §4.5 |
| `privatestats` | Privacy-preserving Credential-Austausch | In `ban-system`-Thema abgedeckt (angrenzend) |
| `tos` | Terms of Service / CTWA-Consent | §4.6 |
| `fb:thrift_iq` | Legacy-Bug-Reporting | §4.7 |
| `w:sync:app:state` | SyncD-App-State-Sync | §4.8 |
| `md` | Companion-Device-(Multi-Device-)Registrierung | §4.9 |

### 4.2 Status-Privacy (`xmlns="status"`)

`found in`. IQ-Stanzas mit einem `<privacy>`-Body. Alle anderen Privacy-Einstellungen sind MEX-basiert (§4.10).

```
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← aktuelle Einstellung
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← eine eigene Liste löschen
    </privacy>
← IQ type="result"
```

Interner Enum `statusDistribution` (`found in`):

| Wert | `type`-Attr |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (alle) |

Felder der eigenen Liste `<list type="customlist">` (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, Kinder `<user jid="..."/>`.

**Timeout:** 32 s; Retry gated durch Feature-Flag **3843** (`found in` — Flag-ID/Funktion; ausgelieferter Wert ist serverseitig gesteuert, `unknown`).

### 4.3 Payments UPI (`xmlns="w:pay"`)

`found in`.

```
→ IQ xmlns="w:pay" type="get" id="{stanza_id}"
    <upi action="upi-get-banks" version="2" provider-type="CREDIT">
      <popular-banks>0,1</popular-banks>
      <account-type>CREDIT,CREDIT_LINE,CURRENT,DEFAULT</account-type>
    </upi>
← IQ type="result"
    <upi><banks>...</banks></upi>
```

Werte von `provider-type` / `account-type`: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Andere Payment-Operationen (PIX Brasilien, Mandate-Management, Payment-Keys) laufen über HTTPS-GraphQL, nicht über diesen Namespace (laut Quelle hier außerhalb des Umfangs).

### 4.4 WAM-Statistik (`xmlns="w:stats"`)

`found in`. Gesendet von `JniBridge.java` (Case `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Laut Beschreibung der Quelle nativ von `libwa.so` behandelt, ohne Beteiligung auf Applikationsebene. `<wam>`-Payload ist ein binärer Protobuf-Telemetrie-Blob (Feld-Layout: **unknown** hier). Angrenzende Web-seitige Abdeckung: `wam-analytics`-Thema.

### 4.5 Verschlüsselungs-Schlüsselaustausch (`xmlns="encrypt"`)

`found in`. Device-Registrierung / Key-Refresh — Hochladen und Abruf von Signal-Pre-Keys.

```
→ IQ xmlns="encrypt" type="set"      (Upload)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (Abruf für ein Device)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 Terms of Service / CTWA-Offenlegung (`xmlns="tos"`)

`found in`. CTWA-(Click-To-WhatsApp-Ad-)Consumer-Consent-Offenlegung:

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

Auch Interop-ToS-Annahme während der Init (gemeinsames `<trackable>`-Id-/Result-Paar, dokumentiert im Init-Flow des `interop`-Themas):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS gezeigt)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS akzeptiert)
```

### 4.7 Bug-Reporting (`xmlns="fb:thrift_iq"`)

`found in`. Legacy-Bug-Report-Einreichung (Tag `105`):

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

Ein moderner Pfad existiert über MEX-Mutation `RequestPeerLogsUploadForBugMutation` (hier außerhalb des Umfangs; `mex-graphql`-Thema).

### 4.8 SyncD — App-State-Sync (`xmlns="w:sync:app:state"`)

`found in`. Synchronisiert Chats/Kontakte/Einstellungen zwischen Multi-Device-Instanzen über Peer-Messages (nicht direkt IQ) — verschlüsselte Protobuf-Payloads zwischen Companion-Devices.

Peer-Message-Typen (Signal-verschlüsselt, zwischen Devices):

| Type-String | Bedeutung |
|---|---|
| `syncd-key-share` | Syncd-Verschlüsselungskey mit einem neuen Device teilen |
| `syncd-key-request` | Syncd-Key vom primären Device anfordern |
| `syncd-fatal-exception-notification` | Primäres Device über einen fatalen Syncd-Fehler benachrichtigen |
| `companion_syncd_snapshot_fatal_recovery` | Recovery von Snapshot-Korruption |

Collection-Namen (App-State-Kategorien):

| Collection | Was sie synchronisiert |
|---|---|
| `critical_block` | Chat-Mutes, Pin, Archiv (kritisch) |
| `default` | Allgemeine Chat-Einstellungen |
| `regular_high` | Nachrichten, Medien |
| `regular_low` | Weniger kritischer State |
| `md_msg_hist` | Multi-Device-Nachrichten-History |

Dirty-Sync-Trigger:

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

Siehe auch das `appstate-sync`-Thema (angrenzend, dasselbe Subsystem).

### 4.9 Companion-Device-Pairing (`xmlns="md"`)

`found in`. Das Web-seitige Gegenstück ist die `CompanionHello`-IQ-Operation auf `xmlns="md"`, §2.3; dies ist die Android-seitige Sicht.

QR-Code-→-Companion-Link-Flow:

1. Primäres Device generiert einen QR-Code (Ref + Public Key + Identity Key).
2. Companion scannt, sendet eine `<iq xmlns="md">`-Registrierung.
3. Server bestätigt, dass das Device verlinkt ist.
4. Primäres Device sendet History-Sync an den Companion via `syncd-key-share`.

Peer-Message-Zustellung (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

Protobuf `SyncActionMessage` trägt die App-State-Mutation (Feld-Layout: **unknown** hier).

### 4.10 Privacy-Einstellungen (Namespace-Aufteilung)

`found in`. Status-Privacy ist `xmlns="status"` (§4.2). Alle anderen Privacy-Einstellungen sind MEX-Queries (`mex-graphql`-Thema), ausgespielt über `MexPrivacySettingsHandler`:

| Feature-Name | Was es kontrolliert |
|---|---|
| `LAST_SEEN` | Wer dein Last-Seen sieht |
| `ONLINE` | Wer sieht, wenn du online bist |
| `PROFILE_PHOTO` | Wer dein Profilbild sieht |
| `STATUS` | Wer deinen Status sieht |
| `READ_RECEIPTS` | Sichtbarkeit von Lesebestätigungen |
| `GROUPS` | Wer dich zu Gruppen hinzufügen kann |
| `CALLS` | Wer dich anrufen kann |
| `SCREENSHOT` | Screenshot-Blockierung |
| `LIVE_LOCATION` | Teilen des Live-Standorts |
| `MESSAGES` | Wer dir schreiben kann |
| `LINKED_PROFILES` | Sichtbarkeit von FB-/IG-Profil-Verlinkung |
| `COVER_PHOTO` | Sichtbarkeit des Titelbilds |
| `GROUPCREATION` | Wer mit dir Gruppen erstellen kann |
| `DEPENDENT_ACCOUNT_MESSAGES` | Nachrichten in Managed Accounts |

---

## 5. Android — `<call>`-VoIP-Stanza-Protokoll

`found in`. Calls nutzen eine eigene `<call>`-Stanza (**keine** IQ), Nodes gebaut über `VoipStanzaChildNode`, gesendet als `<message>` an die JID des Empfängers oder an `@call`. Android-seitige Sicht auf dieselbe Fläche, die §3.4 Web-seitig dokumentiert.

### 5.1 Kind-Tags

| Tag | Richtung | Beschreibung |
|---|---|---|
| `offer` | ausgehend | Einen Call initiieren |
| `accept` | ausgehend | Einen eingehenden Call annehmen |
| `reject` | ausgehend | Einen Call ablehnen |
| `terminate` | beide | Einen Call beenden |
| `video` | beide | Video-Call-Metadaten |
| `enc_rekey` | beide | Call-Key neu verschlüsseln (für Reconnects) |
| `lobby` | beide | Call-Lobby (Gruppen-Calls) |
| `link_join` | ausgehend | Über einen Call-Link beitreten |
| `link_query` | ausgehend | Call-Link-Info abfragen |
| `link_create` | ausgehend | Einen Call-Link erstellen |

### 5.2 `offer`-Node-Baum

`found in`, vollständig übernommen:

```xml
<call to="{recipient_jid}" id="{stanza_id}" call-id="{call_id}">
  <offer>
    <destination>
      <device jid="{device_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
      <device jid="{companion_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
    </destination>
    <device-identity>{binary_identity}</device-identity>   ← nur im Companion-Modus
  </offer>
</call>
```

### 5.3 `<enc>`-Felder

| Feld | Wert | Bedeutung |
|---|---|---|
| `v` | `"2"` | Signal-Protokoll-Version |
| `type` | `"pkmsg"` | PreKey-Message (erste Nachricht) |
| `type` | `"msg"` | Normale Nachricht (nachfolgend) |
| Daten | binär | Verschlüsselter Call-Session-Key (Protobuf `CallMessage`, Feld-Layout **unknown** hier) |

### 5.4 Verhalten von `terminate` / `enc_rekey`

`found in` (Control-Flow-Branch, aus dem Client gelesen):

- Call aktiv (`CallState.ACTIVE`) oder verbunden → `terminate` wird **mit Retry** gesendet.
- Bot-Call, oder einsam-verbundener State → `terminate` wird **ohne Retry** gesendet.
- `preSendTerminate()` räumt zuerst ausstehende Offer-Stanzas auf.
- `enc_rekey`: Mechanismus `found in`; der Zweck „für Reconnects" ist die eigene Lesart der Quelle (**inferred**, hier nicht unabhängig neu hergeleitet). Gesendet, wenn ein Device mitten im Call neu verbindet — neuer verschlüsselter E2E-Key speziell an das reconnectete Device. Die `<enc>`-Node enthält einen Retry-Zähler, Bereich **0–4**.

### 5.5 Bot-Calls (AI-Group-Calls)

`found in`. Wenn `callInfo.isBotCall == true`, trägt der Offer-Payload zusätzliche Felder: `adType` (External-Ad-Reply-Typ), `callEntryPoint` (gated durch Feature-Flag **24935**), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Android-Protokoll-Infrastruktur

`found in`.

### 6.1 `VoipStanzaChildNode`

Das Calling-Subsystem nutzt einen eigenen Node-Typ statt der Standard-Binär-Stanza-Node (`C12140br`):

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)` konvertiert zwischen den beiden Node-Formaten.

### 6.2 `ProtocolJniHelper`

JNI-Bridge für native Protocol-Tree-Manipulation; genutzt vom nativen Calling-Stack (`libwa.so`), um IQ-Stanzas aus C++ zu bauen, bevor sie an die Java-/Kotlin-Schicht übergeben werden.

---

## 7. Android-Namespace-Inventar — Versions-Deltas

`found in` (statische `const-string`-/`const-string/jumbo`-`xmlns`-Literal-Extraktion über Smali). Node-Bäume in §4–§5 bleiben auf `2.26.20.8` begrenzt; dieser Abschnitt trackt nur die Namespace-Literal-Fläche über spätere Builds.

### 7.1 Präfixierte (`w:`/`urn:xmpp:`/`fb:`) Namespace-Menge — stabil bei 30 über `2.26.37.6` → `2.26.38.10` → `2.26.41.6`

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

Kein präfixierter Namespace wurde über alle drei erneuten Prüfungen hinweg hinzugefügt oder entfernt (`2.26.37.6`→`2.26.38.10`: keiner hinzugefügt, keiner entfernt; `2.26.38.10`→`2.26.41.6`: keiner hinzugefügt, keiner entfernt).

### 7.2 Delta gegenüber der `2.26.20.8`-Baseline-Tabelle

| | Namespaces |
|---|---|
| Neu/zuvor nicht gelistet, vorhanden `2.26.37.6`→`2.26.41.6` | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| Gelistet bei `2.26.20.8`, als Literal abwesend `2.26.37.6`→`2.26.41.6` | `w:biz:merchant_info`, `w:web` |

Vorbehalte zu beiden Zeilen (`found in` / explizite Vorsicht der Quelle, **nicht** zu Fakt hochgestuft):

- „Neue" Einträge könnten bereits in `2.26.20.8` existiert haben und schlicht nicht in der Tabelle jenes Snapshots erfasst worden sein — festgehalten als „beobachtet", nicht als „nachweislich hinzugefügt".
- Literale Abwesenheit ist mit Entfernung konsistent, beweist aber nicht, dass das Subsystem weg ist (ein Namespace kann per String-Konkatenation gebaut werden) — Ursache ist **unknown**, nie als Entfernung behauptet.
- Bare-Word-Namespaces (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) bei jeder erneuten Prüfung weiterhin als Literale vorhanden verifiziert; ihre Trefferzahlen werden von unabhängiger Wiederverwendung derselben Tokens dominiert, daher wird Präsenz (nicht Häufigkeit) festgehalten.

### 7.3 Business-Variante

`w:biz_utils` ist Business-exklusiv, beobachtet im `2.26.37.6`-Business-Build (`WA-Business_2.26.39.3`, ein anderer exakter Build als die Consumer-Builds `2.26.38.10`/`2.26.41.6`). Ob es bei Business-Build `2.26.38.10` oder `2.26.41.6` exakt weiterhin ausgeliefert wird, ist **unknown** — kein `com.whatsapp.w4b`-Paket bei diesen exakten Versionen war lokal zur Prüfung verfügbar. Bei `2.26.41.6` ist `w:biz_utils` im **Consumer**-Smali bestätigt abwesend (0 Treffer), wie für einen Business-exklusiven Namespace erwartet — das sagt nichts über den Business-Build selbst aus.

### 7.4 Methodennotizen (`found in`)

Extraktion: `grep`-/`const-string`-Scan über alle `smali*`-Verzeichnisse des Builds (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — ein Dex-Verzeichnis mehr als `2.26.38.10`, vollständig durchgefegt). Durchgänge mit engem (`[A-Za-z0-9:_]`) und erweitertem (`[A-Za-z0-9:._-]`) Zeichenklassen-Filter lieferten bei jedem Build dieselbe 30-Namespace-präfixierte Menge — kein Literal ging an der Zeichenklassen-Wahl verloren. Per dynamischer String-Konkatenation gebaute Namespaces sind für Literal-Extraktion außerhalb des Umfangs (**unknown** von Konstruktion her, nicht als abwesend behauptet).

---

## 8. Plattformübergreifende Beziehung (Web vs. Android)

Dieses Thema in diesem Repository ist die Web-stammende Hälfte eines dokumentierten Web-/Android-Paars: Die Android-Evidenz `xmpp-namespaces-android` besagt explizit, dass sie „das Android-/APK-stammende Gegenstück" zu diesem Web-stammenden Katalog ist — dasselbe konzeptuelle Wire-Protokoll (binäre XMPP-Stanzas über einen Noise-Tunnel), erfasst aus zwei verschiedenen Client-Codebasen von zwei verschiedenen Pipelines. Punkte direkter Überlappung:

| Fläche | Web (§3.4) | Android (§5) |
|---|---|---|
| Call-Signaling-Root | `call`-Server-Push-Node, 24-fache `__variants` | `<call>`-Stanza, 10 dokumentierte Kind-Tags |
| Gemeinsame Signaling-Schritte | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, Group-Call-Metadaten | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/Group-Calls |
| Companion-Pairing | `CompanionHello`-IQ-Op, `xmlns="md"` (§2.3) | QR→`<iq xmlns="md">`-Registrierungs-Flow (§4.9) |

Die beiden Schemata sind **unabhängig voneinander hergeleitet, nicht gegeneinander kreuzvalidiert** — dieser Report behauptet nicht, dass sie byte-identisch sind, nur dass sie dasselbe Subsystem aus zwei Blickwinkeln dokumentieren. Über `call` und `md` hinaus ist das Ausmaß der 1:1-Überlappung zwischen dem Web-Operationskorpus (§2) und dem Android-Namespace-Katalog (§4) **unknown** — es existiert keine systematische Gegenüberstellung der beiden Korpora in der Brain-Evidenz.

---

## 9. Praktische Implikation (eigene Schlussfolgerung, keine Quellenaussage)

**Dieser Abschnitt ist die eigene Einschätzung der Brain-Quelle, unverändert übernommen — in diesem Report nicht unabhängig neu hergeleitet.** `baron-baileys-v2` (ein Client-Implementierungsprojekt, pausiert seit 2026-11-01 laut Repo-Konvention) implementiert XMPP-artiges Binär-Node-Encode/Decode handgebaut und hat sich für punktuelle Cross-Checks der Stanza-Form auf Ad-hoc-Capture-Dumps verlassen. Die eigene Sicht der Brain-Quelle ist, dass `wa-spec`s `index.json`/`index.d.ts` (Ursprung von §2–§3) für diesen Bedarf deutlich besser passt — systematisch, versioniert, pro Attribut typisiert inklusive aufgelöster Enum-Mengen, täglich aktualisiert — während festgehalten wird, dass es Live-Capture **nicht** ersetzen **kann**: Kardinalität/Optionalität werden aus dem Parser-Kontrollfluss abgeleitet, nicht aus einer gesampelten Wertverteilung echten Traffics. Dies ist speziell der Stanza-Satz von WhatsApp Web; Überlappung mit Androids Wire-Vokabular (§8) ist *erwartet*, nicht unabhängig verifiziert, da beide dasselbe Noise-getunnelte Binär-XMPP-Protokoll zum selben Multi-Device-Backend sprechen.

---

## 10. Ungelöste Android-Namespaces

`found in` als `xmlns`-String-Konstanten, vorhanden in `2.26.20.8`-Sourcen, aber von der Quelle nicht vollständig analysiert. „Wahrscheinlicher Zweck" ist die eigene Benennung der Quelle (**inferred**); Request-/Response-Formen sind **unknown**.

| Namespace | Wahrscheinlicher Zweck (unverifiziert, inferred) |
|---|---|
| `w:auth:backup:token` | Auth-Backup-Token-Austausch |
| `w:auth:key` | Auth-Key-Operationen |
| `w:b` | Intern |
| `w:comms` | Kommunikation |
| `w:comms:chat` | Chat-Blocking-Toggle (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Business-Features |
| `w:biz:catalog` | Business-Katalog |
| `w:biz:merchant_info` | Merchant-Info |
| `w:qr` | QR-Code-Operationen (getrennt von MEX `qrCodeScan`) |
| `urn:xmpp:whatsapp:account` | Account-Operationen |
| `urn:xmpp:whatsapp:push` | Push-Notification-Tokens |
| `urn:xmpp:ping` | XMPP-Keepalive-Ping |

Alle 12 sind bei `2.26.41.6` weiterhin als Literale vorhanden (§7.1); keine wurde seit dem `2.26.20.8`-Snapshot weiter aufgelöst.

---

## 11. Unknowns

Evidenz-Tiers gemäß dem eigenen `found`-/`tested`-/`inferred`-/`unknown`-Vertrag jedes Brain-Themas (`IMPORTANT.md`). Nichts in diesem Report ist `tested on` — beide Quellen-Themen sind rein statisch.

**Found (direkt aus der Quelle gelesen, hier stärkste Stufe):**
- Web: vollständiger struktureller §2–§3-Korpus — 194 IQ-Operationen, 15 Server-Push-Root-Tags, alle transkribierten Node-Bäume, Attrs, Enum-Wertelisten, Variantennamen.
- Android: alle §4–§6-Namespace-Node-Bäume, Call-Stanza-Tags/-Felder, Protokoll-Infrastruktur-Klassennamen, Feature-Flag-IDs (**3843**, **24935**), und das §7-Namespace-Literal-Inventar über 4 Builds.

**Inferred (die eigene Lesart des Brains oder dieses Reports, keine wortwörtliche Quellenaussage):**
- Zweck „für Reconnects" von `enc_rekey` (§5.4) — Mechanismus ist found, Zweck ist die eigene Lesart der Android-Quelle.
- Spalte „wahrscheinlicher Zweck" in §10 für ungelöste Namespaces — die eigene Benennung der Quelle, nicht aus einem geparsten Node-Baum abgeleitet.
- Die plattformübergreifende Überlappungs-Behauptung aus §8 und der gesamte praktische-Implikations-Abschnitt aus §9 — explizit die eigene Einschätzung des Brains, keine `wa-spec`-/Android-Quellenaussage.
- „Neue, oder zuvor nicht gelistete" Namespace-Einträge in §7.2 — könnten bereits vorhanden und früher lediglich nicht erfasst gewesen sein; festgehalten als „beobachtet", nicht als „nachweislich neu".

**Unknown (fehlende Evidenz, nicht als falsch oder wahr angenommen):**
- Vollständiger `Success`-Response-Baum für `GetGroupInfo` (§2.4) — in der Quellen-`index.json` vorhanden, in der Brain-Datei nicht transkribiert.
- Binäre Protobuf-Feld-Layouts für `<wam>` (§4.4), `CallMessage` (§5.3) und `SyncActionMessage` (§4.9) — Existenz des Payloads ist found, interne Feldnummern sind nicht in der Brain-Evidenz.
- Ausgelieferter (vs. definierter) Wert der Feature-Flags **3843** und **24935** — serverseitig gesteuert, statisch nicht beobachtbar.
- Namespace-/Node-Baum-Parität von WhatsApp Business an den exakten Builds `2.26.38.10` und `2.26.41.6` — keine Business-APK an diesen exakten Versionen war für die Extraktions-Durchgänge des Brains verfügbar (§7.3).
- Ob literal-abwesende Namespaces (`w:biz:merchant_info`, `w:web`) tatsächlich entfernt sind vs. dynamisch gebaut (String-Konkatenation) — Ursache der Abwesenheit ist bei jeder erneuten Prüfung explizit `unknown` (§7.2).
- Systematisches 1:1-Mapping zwischen dem Web-Smax-RPC-Korpus (§2) und dem Android-Namespace-Katalog (§4) über `call`/`md` hinaus — es existiert keine Gegenüberstellung in der Brain-Evidenz (§8).
- Ob die Enum-Wertemengen des WhatsApp-Web-`wa-xml` (§2–§3) vollständige Kataloge oder Untergrenzen sind — die Quelle besagt explizit, dass nur beobachtet-verglichene Werte erfasst werden, daher ist eine aufgelöste `enumValues`-Liste eine Untergrenze, keine garantiert vollständige Menge.
