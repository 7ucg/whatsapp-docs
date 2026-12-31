<!-- src-sha1: 3aa0ead75a4702ef1e090330d439be72ed65662d -->
# WhatsApp Message-Stanza-Erweiterungen — Full RE Report
**Version:** 2.26.35.8 | **Datum:** 2026-12-03
**Umfang:** caller-seitige `additionalAttributes`/`additionalNodes`-Oberfläche auf `<message>`-Stanzas, Katalog der Top-Level-Attribute, Katalog der direkten Child-Nodes (`biz`, `meta`, `bot`, `hsm`, `reporting`, Encryption-/Delivery-Nodes), statische Inventur der 34 Handler, Companion-Support-Allowlist, Baileys-Fork-Relay-Helfer, Stabilität des Vokabulars über Versionen hinweg bis 2.26.47.6

---

## 1. Überblick

Baileys exponiert zwei Low-Level-Escape-Hatches auf `relayMessage`: `additionalAttributes` erweitert das Attribut-Set des äußeren `<message>`-Elements, und `additionalNodes` hängt direkte Child-Nodes neben dem verschlüsselten Message-Inhalt an (`enc`, `participants`, etc.). Beide sind Transport-Metadaten. Keines von beiden ist ein zweiter Message-Body, und keines ist ein allgemeiner Mechanismus, um WhatsApp-UI zu erfinden — der tatsächliche Bubble-/Feature-Inhalt kommt weiterhin aus dem verschlüsselten Protobuf-Payload; Daten auf Stanza-Ebene klassifizieren, routen oder authentifizieren ihn nur.

| Entität | Was es ist | Owner |
| --- | --- | --- |
| `additionalAttributes` | Zusätzliche Key/Value-Paare, gemerged auf `<message id to type ...>` | Caller (Baileys-`relayMessage`-Option) |
| `additionalNodes` | Zusätzliche XML-Child-Elemente, angehängt nach Baileys' eigenen generierten Children | Caller (Baileys-`relayMessage`-Option) |
| Android-Handler-Interface | `InterfaceC31216Dkn`, 34 implementierende Klassen, jede liest eine Attribut-/Node-Gruppe von einer eingehenden Stanza | Android-Client (Empfangsseite) |
| Companion-Support-Allowlist | Fester Satz akzeptierter Message-`type`s und Namen direkter Child-Tags | Android-Client (Empfangsseite) |

Ein caller-seitig gesetztes Attribut oder Node hat nur eine Wirkung, wenn ein passender Android-Handler es liest **und** das begleitende verschlüsselte Payload mit der Klassifikation übereinstimmt. Ein Classifier ohne passendes Payload, oder ein Payload ohne passenden Classifier, erzeugt keinen Inhalt, eine Zurückweisung oder einen "unsupported message"-Zustand — niemals beliebig gerenderten Text.

---

## 2. Evidenzbasis und Methode

- **`found` in Android 2.26.35.8**: statische JADX-Analyse aller 34 Klassen, die das Message-Stanza-Handler-Interface `InterfaceC31216Dkn` implementieren, inklusive Methoden, die nur über alternative Decompiler-Modi wiederhergestellt wurden (8 der 34 Klassen hatten mindestens eine Methode, die im primären Modus nicht saubar decompilierte; ihre Felder wurden anhand umgebender Methoden, linearem Bytecode, Buildern oder nachgeschalteten Konsumenten erhärtet — siehe §9).
- **`found` im lokalen Baileys-Fork**: Sender- und Receiver-seitiger Code in einem Fork, basierend auf WhiskeySockets Baileys `7.0.0-rc13`.
- **`found` in öffentlichen Clients**: aktuelle WhiskeySockets-Baileys- und whatsmeow-Quellen, als unabhängiger Protokoll-Cross-Check genutzt.
- **`tested on`**: nur Scanner-Extraktion und deterministische Source-Level-Reads. Für dieses Thema wurde kein Zwei-Account-Send und kein visueller Rendering-Test durchgeführt.
- **Versionsübergreifende Neuverifikation**: die vollständige 34-Handler-Extraktion ist an den obfuskierten Symbolsatz von 2.26.35.8 gepinnt (`InterfaceC31216Dkn` plus feste Accessor-Methodennamen) und überlebt kein ProGuard/R8-Remapping über Builds hinweg. Spätere Durchläufe (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6) haben nur das **String-Literal-Vokabular** — Attribut- und Node-Namen — per erschöpfendem `grep` über den dekodierten Baum neuverifiziert, nicht den Handler-/Klassengraphen selbst. Siehe §11 für das, was diese Neuverifikation ergab und was dabei `unknown` blieb.
- Unbekannte Semantik bleibt unknown statt geraten. Insbesondere akzeptiert Androids `edit`-Dispatcher den Wert `3`; für ihn wurde in keinem Durchlauf eine belastbare Bedeutung wiederhergestellt.

---

## 3. Platzierung in der Stanza

```text
message [id, to, type, ...additionalAttributes]
    enc
    participants
    device-identity
    reporting
    tctoken or cstoken
    ...additionalNodes
```

Der genaue Satz automatisch generierter Children hängt von Chat-Typ, Retry-Zustand, Encryption-Modus und Server-Fähigkeiten ab. Eine Newsletter-Message ist ein Sonderfall: sie trägt `plaintext` und akzeptiert zusätzliche Attribute, aber der untersuchte Baileys-Newsletter-Zweig kehrt zurück, bevor der gemeinsame `additionalNodes`-Append-Schritt erreicht wird, sodass caller-seitig gesetzte Nodes auf diesem Zweig stillschweigend verworfen werden (fork-spezifisch; siehe §10).

Caller-seitig gesetzte Attribute werden **nach** der Generierung von `id`, `to` und `type` durch Baileys gemerged. Ein Caller kann daher versehentlich transport-kritische Werte überschreiben. `id`, `to`, `from`, `t` oder `type` nicht über `additionalAttributes` setzen; die normalen `relayMessage`-Parameter verwenden.

---

## 4. Effekt-Klassen

| Klasse | Bedeutung | Direkt sichtbares Ergebnis |
| --- | --- | --- |
| Routing | Wählt ein Gerät, einen Identity-Namespace oder ein Retry-Ziel | Keines |
| Encryption | Beschreibt Ciphertext oder authentifiziert ein Gerät/Token | Keines |
| Parser-Dispatch | Wählt den Decoder für das verschlüsselte Protobuf | Keines für sich allein |
| Association | Setzt das Payload in Beziehung zu einer anderen Message, einem Thread, Poll oder Event | Nur wenn Payload und Relation gültig sind |
| Presentation-Metadaten | Fügt vertrauenswürdigen Business-, Bot-, Status- oder Newsletter-Kontext hinzu | Manchmal, nach Validierung |
| Reporting | Integrity-, Abuse-, Quality- oder Attribution-Metadaten | Keines |
| Failure-Marker | Teilt dem Receiver mit, dass Inhalt nicht verfügbar ist oder umgangen wurde | Kann einen Placeholder oder eine Zurückweisung erzeugen |

---

## 5. Top-Level-Attribute

### 5.1 Transport und Lifecycle

| Attribut | Producer oder Consumer | Bedeutung und beobachtete Wirkung | Caller-Guidance |
| --- | --- | --- | --- |
| `id` | Baileys und Android | Stanza-Identifier und Association-Ziel | Reserviert; `messageId` verwenden |
| `to` | Baileys und Server | Ziel-Chat oder Retry-Device | Reserviert |
| `from` | Server und empfangender Client | Source-Chat/Account | Empfangsseitig; nicht fälschen |
| `type` | Baileys und Android | Grobe Stanza-Klasse: `text`, `media`, `reaction`, `poll`, `event` | Von Baileys ableiten lassen; `originalStanzaType` existiert für einen bekannten Retry |
| `t` | Server und empfangender Client | Server-/Message-Timestamp | Empfangsseitig |
| `notify`, `display_name` | Server und empfangender Client | Sender-Display-Metadaten | Kein Message-Body-Rendering; empfangsseitig |
| `count` | Sender/Receiver | Retry- oder Delivery-Counter, abhängig vom Envelope | Library-managed |
| `offline` | Android-Parser | Markiert ein Offline-Envelope | Delivery-Buchhaltung, keine direkte UI |
| `dhash` | Android-Parser | Opaker Delivery-Hash | Keine direkte UI; server-/client-managed |
| `expiration` | Baileys und Android | Ephemere Dauer in Sekunden | Baileys fügt sie aus Gruppen-Metadaten hinzu |
| `eph_setting` | Android-Broadcast-Pfade | Ephemere Einstellung am Broadcast-Routing | Library-managed |
| `device_fanout` | Baileys | `false` bei einem gezielten One-to-One-Retry | Retry-Kontrolle, keine UI |
| `server_id` | Newsletter-Parser | Server-seitiger Newsletter-Identifier | Empfangsseitig |
| `sts` | Android-Parser | Opake Stanza-State/Timestamp-Metadaten | Kein direkter Renderer isoliert |

---

### 5.2 Identity und Addressing

| Attribut | Bedeutung | Empfangswirkung | Caller-Guidance |
| --- | --- | --- | --- |
| `addressing_mode` | Wählt `lid`- oder `pn`-Addressing für ein Gruppen-/Broadcast-Envelope | Steuert, welcher Identifier primär ist und welcher als Alias gespeichert wird | Durch Gruppen-Metadaten wählen lassen |
| `participant` | Primärer Sender oder adressierter Participant | Wird Group-Participant oder Retry-Ziel | Baileys-`participant`-Option für Retries verwenden |
| `participant_pn`, `participant_lid`, `participant_username` | Alternative Identity für den Participant | Befüllt Identity-Aliase wie `participantAlt` | Nicht manuell erfinden |
| `sender_pn`, `sender_lid`, `username` | Alternative Sender-Identity | Löst PN/LID/Username-Migration auf | Empfangsseitig oder vom Identity-Store generiert |
| `peer_recipient_pn`, `peer_recipient_lid`, `peer_recipient_username` | Alternative Identity des Peer-Recipients | Löst die andere Seite eines One-to-One- oder Per-Device-Envelopes auf | Library-/Server-generiert |
| `recipient` | Ursprüngliches logisches Ziel während eigenem Device-Fanout/Retry | Erhält das Chat-Ziel, wenn `to` eine Device-JID ist | Baileys fügt es automatisch hinzu |
| `recipient_pn`, `recipient_lid` | Alternative Recipient-Identity im untersuchten Fork | Lokaler Baileys-Decoder mapped es auf `remoteJidAlt`; whatsmeow nutzt den analogen `peer_recipient_pn`/`peer_recipient_lid`-Pfad | Kein Android-2.26.35.8-Java-Producer wurde nachgewiesen; nicht injizieren. **(geändert in 2.26.49.6/2.27.2.2, `found`):** `recipient_pn` hat sehr wohl einen Android-Producer, ein bedingtes Emit in `SendE2EMessageJob` neben `participant`/`recipient` (ein zweiter Treffer in `X/Eu7` entfernt es nur aus einer Attribut-Map); `recipient_lid` hat weiterhin keinen (das einzige `recipient_lid`-Literal ist ein GraphQL-Call-Input neben `trusted_contact_token`, kein Stanza-Attribut) |
| `recipient_latest_lid` | Android-Identity-Parser | Liefert die neueste bekannte LID für Migration | Identity-Store-/Server-generiert |
| `category` | Message-Route-Kategorie | `peer` wählt den Peer-Message-Pfad; gewöhnliche Sends lassen es weg | Nur über einen nachgewiesenen Peer-Operation-Helper verwenden |
| `is_sender` | Android-Parser | Sender-Richtungs-Marker | Empfangsseitig/library-managed |

Diese Felder beeinflussen Identity-Resolution, Decryption-Routing und Datenbank-Keys. Sie ändern **nicht**, wie eine Message aussieht. Ein falscher Alias kann Fehlzuordnung, doppelte Chats, fehlgeschlagene Decryption oder schlicht Zurückweisung verursachen.

---

### 5.3 Mutation und Klassifikation

| Attribut | Gefundene Werte | Wirkung | Direktes Rendering |
| --- | --- | --- | --- |
| `edit` | leer/`0`, `1`, `2`, `3`, `7`, `8` | Wählt den Mutation-Handler (`C30299DLn`) | Hängt vom zugehörigen Protobuf ab; Metadaten allein tun nichts |
| `verified_name` | Text | Legacy-Verified-Name-Metadaten | Nur vertrauenswürdig nach Business-Validierung |
| `verified_level` | Level-Token | Verifikationslevel, das Verified-Name-Daten begleitet | Kann den Verified-Business-Status beeinflussen, nicht beliebigen Bubble-Text |

**(2.27.2.2, `found`):** der `edit`-Parser des Empfängers (`X/Eua`) liest den Wert mit `parseInt` und verzweigt auf genau `8`, `7`, `3`, `2`, `1`; alles andere loggt `EditInfoMessageStanzaParser/parseAttributes unrecognizededit`. Ein leeres Attribut bedeutet kein Edit; ein eigener `0`-Zweig wurde nicht gesehen, die oben gelistete `0` ist also der Leer-/Kein-Fall, kein separater Wert (`inferred`).

Der untersuchte Baileys-Sender emittiert `edit="1"` für Edits, `2` für Pins, `7` für eigenen Revoke und `8` für Admin-Delete. Android 2.26.35.8 akzeptiert `3`, aber dessen Bedeutung ist **ungeklärt** (`unknown`) — sie darf nicht per Analogie zu einem der anderen fünf Werte zugewiesen werden.

---

## 6. Direkte Child-Nodes

### 6.1 Encryption- und Delivery-Nodes

| Node | Form oder Producer | Wirkung | Rendering |
| --- | --- | --- | --- |
| `enc` | Baileys-Encryption-Layer | Trägt Ciphertext und Encryption-Metadaten | Entschlüsselt in die eigentliche Protobuf-Message |
| `participants` / `to` | Baileys-Device-Fanout | Per-Device verschlüsselte Payloads und Aliase | Keines |
| `device-identity` | Baileys signierte Device-Identity | Authentifiziert Device-Material bei First-/Retry-Sends | Keines; ungültige Daten können Processing fehlschlagen lassen |
| `registration` | Exakt vier Bytes im Android-Parser (2.26.35.8) | Device-Registration-Material | Keines; fehlerhafte Länge wird abgewiesen. **(2.27.2.2, `inferred`):** `X/Eur` liest `registration` weiterhin und prüft die Länge, aber die Breitenkonstante wurde nicht aufgelöst, daher ist nur die Prüfung, nicht die 4-Byte-Breite, erneut bestätigt |
| `tctoken` | Gespeicherte server-ausgestellte Bytes | Trusted-Contact-Anti-Abuse-Token | Keines |
| `cstoken` | Client-HMAC-Fallback im untersuchten Fork | Cold-Contact-Anti-Abuse-Token | Keines |
| `padding` | Binäres Padding | Traffic-/Retry-Padding | Keines |
| `unavailable` | Leerer Marker, nur ohne `enc` akzeptiert | Signalisiert nicht verfügbaren Inhalt | Kann zu einem Unavailable-Placeholder führen; `enc` plus `unavailable` wird abgewiesen |
| `bypassed` | Leerer Marker | Setzt Androids Bypass-Flag | Kein eigenständiger Renderer isoliert |

Auf `enc` gefundene Attribute, über Android und Baileys hinweg, umfassen `v`, `type`, `count`, `mediatype`, `native_flow_name`, `duration`, `decrypt-fail`, `phash`, `state` und `session_type`. Diese beschreiben das verschlüsselte Envelope und gehören auf `enc`, nicht in `additionalAttributes`.

---

### 6.2 Klassifikations- und Parser-Dispatch-Nodes

| Node | Bedeutung | Rendering-Konsequenz |
| --- | --- | --- |
| `biz` | Business-/Native-Flow-Classifier und Business-Metadaten | Wählt einen Decoder; das verschlüsselte Protobuf liefert weiterhin die tatsächlichen Buttons, die List, das Produkt oder den Text |
| `meta` | Association- und Feature-Metadaten | Aktiviert einen passenden Poll-, Event-, Schedule-, Thread-, Status- oder Application-Pfad |
| `bot` | Bot-Message-Metadaten | Kann Bot-Routing/Edit-State ändern; kein Inhalt für sich allein |
| `hsm` | Template-Kategorie-/Tag-Klassifikation | Beeinflusst Template-Processing und Policy, nicht den Message-Text |
| `automated` | Automation-Marker | Android speichert ein Flag; kein eigenständiger UI-Renderer gefunden |
| `multicast` | Multicast-Marker | Android speichert Multicast-State; keine eigenständige UI |
| `url_text`, `url_number` | Leere URL-Klassifikationsmarker | Android speichert Flags; kein eigenständiger Link oder Preview wird erzeugt |
| `rcat` | Opake Binär-Kategoriedaten | Als encodierte Metadaten gespeichert; kein Renderer isoliert |

---

### 6.3 Trust-, Reporting- und Presentation-Nodes

| Node | Form | Wirkung |
| --- | --- | --- |
| `verified_name` | `v="1"` plus Zertifikats-Bytes | Aktualisiert Verified-Business-Identity nur, wenn Zertifikat-/State-Validierung erfolgreich ist |
| `reporting` | Verschachtelte `message`, Reporting-Token und Tag | Integrity-/Abuse-Reporting; keine Bubble-UI |
| `plaintext` | Newsletter-Payload-Bytes | Newsletter-Message-Body; spezieller Non-E2EE-Transport-Zweig |
| `votes`, `vote`, `reaction` | Newsletter-spezifische Children | Newsletter-Vote-/Reaction-Handling |

`verified_name`, `device-identity`, `registration`, `reporting`, `tctoken` oder `cstoken` nicht aus einer anderen Message kopieren. Ihre Werte sind identity-, message- oder account-gebunden.

---

## 7. `biz`-Node-Katalog

Android 2.26.35.8 erkennt diese Business-Formen:

```text
biz [campaign_id, notification_cta, privacy_mode_ts, host_storage, actual_actors,
     native_flow_name, biz_bot]
    interactive [type=native_flow, v=1]
        native_flow [name]
    list [type=product_list]
    buttons
    quality_control [source_type, decision_id]
        decision_source [value]
```

| Payload-Familie | Erforderliche Classifier-Form | Wirkung |
| --- | --- | --- |
| Split Payment | `biz native_flow_name="split_payment"` | Wählt Split-Payment-Native-Flow-Decoding |
| Product List | `biz/list type="product_list"` | Wählt Product-List-Decoding |
| Order Details | `biz native_flow_name="order_details"` | Wählt Order-Details-Decoding |
| Multi-Product-Message | `biz/interactive type="native_flow" v="1"/native_flow name="mpm"` | Wählt den MPM-Native-Flow-Decoder |
| Generischer Native Flow | Gleiche verschachtelte `interactive`-Form mit dem tatsächlichen Flow-Namen des Payloads | Validiert und wählt den passenden Decoder |

Der Flow-Name in der Stanza muss mit der verschlüsselten Message übereinstimmen. Einen `quick_reply`-, `mpm`- oder anderen `biz`-Node um unzusammenhängende Protobuf-Daten zu legen, verwandelt diese Daten nicht in eine interaktive Message; Androids Native-Flow-Handler (`C30285DLz`) vergleicht Envelope- und Payload-Klassifikation, und ein Mismatch kann unsupported Content oder fehlgeschlagenes Parsing erzeugen.

Andere `biz`-Felder sind Metadaten statt Inhalt:

- `campaign_id` (`C23919Agy`) assoziiert eine Premium-/Business-Campaign.
- `notification_cta` (`C30280DKu`) wählt eine Notification-Call-to-Action-Klassifikation.
- `privacy_mode_ts`, `host_storage`, `actual_actors` (`DL1`) beschreiben Business-Privacy-/Storage-Actors.
- `quality_control` (`C30290DLe`) liefert Decision-Analysis-Metadaten ohne direkten Bubble-Renderer.
- `biz_bot="1"` (`C76953au`) kann zusammen mit gültigem Bot-Kontext eine Bot-Business-Education-System-Message auslösen. Es ist kein genereller Weg, beliebigen Text anzuzeigen.

Der lokale Baileys-Fork injiziert aktuell einen `quick_reply`-Business-Node für breite Wrapper-/Special-Message-Formen und fügt `buttons`, `buttons_response`, `interactive_response`, `list` oder `list_response` als Classifier-Children hinzu. **Dieses Verhalten wurde in aktuellem öffentlichem Baileys nicht gefunden und ist fork-spezifisch** — nicht als universelle WhatsApp-Anforderung behandeln.

---

## 8. `meta`-Node-Katalog

| Form | Gefundene Werte | Zweck und Wirkung |
| --- | --- | --- |
| `meta polltype="..."` | `creation`, `vote`, `edit`, `add_option` | Wählt Poll-Operation (`C30282DKw`); passendes Poll-Protobuf ist Pflicht |
| `meta event_type="..."` | `creation`, `edit` | Wählt Event-Operation (`C30281DKv`); passendes Event-Protobuf ist Pflicht |
| `meta appdata="..."` | `default`, `group_history`, `member_tag`, weitere können serverdefiniert sein | Routet zu einem Application-spezifischen Handler (`C30287DLb`) |
| `meta tag_reason="user_update" appdata="member_tag"` | Exakte Sender-Helper-Form | Member-Label-Update-Klassifikation |
| `meta type="scheduled_message" st="seconds"/key rkid="id"` | Schedule- und Unschedule-Formen | Trägt Conditional-Reveal-Scheduling-Metadaten (`C30293DLh`); Key/Inhalt müssen zum geplanten Payload passen |
| `meta content_type="..."` | Server-/Client-Klassifikationstoken | Speichert Content-Klassifikation (`C30295DLj`); keine Body-UI |
| `meta origin="..."` | `ctwa`, `group_status`, `general` | Zeichnet Message-Provenance auf (`C76943at`) |
| `meta capi="true"` | Boolean | CAPI-Origin-Marker (`C30286DLa`) |
| `meta target_id`, `target_sender_jid`, `target_chat_jid`, `from` | Message-/Chat-Identifier | Bot-/CoEx-Assoziation und Routing |
| `meta thread_msg_id`, `thread_msg_sender_jid` | Message-Identifier | Thread-/Reply-Association-Metadaten (`DLY`) |
| `meta is_status_mention="true"` | Boolean | Status-Mention-Klassifikation (`DL2`) |
| `meta is_group_status_mention="true"` | Boolean | Group-Status-Mention-Klassifikation |
| `meta status_setting` | `denylist`, `allowlist`, `closefriends`, `contacts`, `customlist` | Status-Audience-Klassifikation (`DL4`) |
| `meta status_mentioned` | Boolean/Token | Markiert Status-Mention-State |
| `meta/mentioned_users/to jid="..."` | JID-Liste | Status-mentioned Recipients |
| `meta/mention_source/to jid="..."` | JID-Liste | Status-Mention-Source |
| `meta sender_country_code`, `sender_account_kind` | Sender-Klassifikation | Identity-/Telemetrie-Metadaten |
| `meta is_group_status`, `read` | Boolean/Token | Group-Status- und Read-State-Metadaten |
| `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Dezimal-Sekunden | Customer-Satisfaction-Expiration/-Cooldown (`C30283DKx`) |
| `meta is_wamo_sub="true"`, `original_msg_t`, `msg_edit_t` | Newsletter-Metadaten | Newsletter-Subscription-/Edit-Buchhaltung |
| `meta/admin_profile` | `id`, verschachtelter `name`, verschachtelte `picture` mit `direct_path`/`id` | Newsletter-Administrator-Presentation-Metadaten |
| `meta/paid_partnership`, `meta/ai_content` | Leer oder serverdefiniert | Newsletter-Labels/-Klassifikation |
| `meta message_association_type` | Association-Enum/-Token | Klassifiziert Beziehung zu einer anderen Message |

Der Schedule-Node ist kein simpler Timer-Switch: sein Reveal-Key, Key-Identifier, verschlüsselte `conditionalRevealMessage`, Server-Reveal-Event und Timestamps bilden ein zusammenhängendes Protokoll. Statt diesen Node manuell anzuhängen, den Scheduled-Message-Helper des Forks verwenden.

**`meta deprecated_lid_session` — entfernt (Inline-Version-Tag, found in 2.26.35.8, als entfernt bestätigt in 2.26.45.10, found):** dieses Legacy-LID-Session-Kompatibilitätsflag war bei 2.26.35.8 vorhanden (`found`) und noch bei 2.26.41.6 vorhanden. Es wurde als exaktes String-Literal in Android 2.26.45.10 oder WA Business 2.26.45.7 **nicht gefunden**, bestätigt durch einen erschöpfenden case-insensitiven Grep (einschließlich jeder plausiblen Variante, `lid_session`/`lidsession`) über den gesamten dekodierten Baum beider Builds (`smali*/`, `res/`, `assets/`), mit null Treffern. Die einzigen Near-Matches sind ein unzusammenhängendes Protobuf-Feld (`is_syncd_pure_lid_session`, `LX/L9G;`, Feldnummer 2) und Regex-False-Positives (`isValidSession` etc.). Erneut bestätigt bei 2.26.47.6 über zwei unabhängige Decode-Bäume (apktool-smali und ein vollständiger jadx-java-Source-Baum), was einen smali-spezifischen False-Negative ausschließt. **`found`**: das Literal fehlt in 2.26.45.10, 2.26.45.7 und 2.26.47.6. **`inferred`**: dies ist eine echte Außerdienststellung des transitionalen PN→LID-Migrations-Kompatibilitätsflags, kein Rename — in keinem Durchlauf wurde ein durch Konkatenation gebauter Nachfolger-Kandidat oder eine umbenannte benachbarte Klasse gefunden. Siehe §11 für die vollständige versionsübergreifende Spur.

---

## 9. `bot`, `hsm` und `reporting`

Aktuelle Cross-Client-Bot-Metadaten umfassen `edit`, `edit_target_id` und `sender_timestamp_ms` auf dem `bot`-Child. Android routet zusätzlich Peer-Category- und WASA-Messages über spezialisierte Pfade (`C30284DKy`) und kann `meta target_*`-Felder nutzen. Diese Felder erzeugen kein Meta-AI-Rendering ohne ein gültiges Bot-Payload und eine akzeptierte Bot-Identity.

`hsm` akzeptiert diese Klassifikationen in Android 2.26.35.8 (`C30289DLd`):

- `category`: `OTP`, `TRANSACTIONAL`, `NON_TRANSACTIONAL`, `OTHER`;
- `tag`: `AUTHENTICATION`, `UTILITY`, `MARKETING`.

`reporting` hat diese beobachtete Struktur (gelesen von `C30291DLf`; `C30298DLm` liest separat das `multicast`-Flag plus eine zweite `reporting`-Oberfläche):

```text
reporting
    message [id]
        reporting_token [v] <binary token>
        reporting_tag <binary tag>
```

Der Tag wird vom Android-Parser verlangt. Baileys leitet Reporting-Token aus dem echten Message-Secret und der serialisierten Message ab, wo anwendbar — handgeschriebene Platzhalter-Bytes sind nicht äquivalent.

---

## 10. Handler-Inventur (statische Map für 2.26.35.8)

34 Klassen implementieren `InterfaceC31216Dkn`. Obfuskierte Namen sind versionsspezifisch und keine Protokollnamen; es wird nicht erwartet, dass sie in andere Builds überleben (bestätigt in §11 — das Interface selbst konnte bei 2.26.45.10 oder 2.26.47.6 nicht wiedergefunden werden).

| Handler | Gelesene Oberfläche | Beobachtete Rolle | Rendering-Schlussfolgerung |
| --- | --- | --- | --- |
| `C23918Agx` | `enc duration` | Live-Location-Dauer/-Beendigung | Beeinflusst Live-Location-State nach Decryption, keine reine Stanza-UI |
| `C23919Agy` | `biz campaign_id` | Premium-/Business-Campaign-Assoziation | Kein direkter Renderer gefunden |
| `C23920Agz` | Top-Level `verified_name`, `verified_level`; `verified_name v`-Zertifikat | Verified-Business-Identity-Processing | Kann nur nach Validierung die Trusted-Business-Darstellung beeinflussen |
| `C23925Ah4` | Newsletter `server_id`, `edit`, `plaintext`, Votes/Reaction und Newsletter-`meta` | Newsletter-Message-, Edit- und Administrator-Metadaten | Kann Newsletter-Body und Labels beeinflussen; spezieller Transportpfad |
| `C30280DKu` | `biz notification_cta` | Notification-CTA-Klassifikation | CTA-Verhalten benötigt passendes Payload/Kontext |
| `C30281DKv` | `meta event_type` | Event-Operation-Classifier | Passendes Event-Protobuf erforderlich |
| `C30282DKw` | `meta polltype` | Poll-Creation-/Vote-/Edit-/Add-Option-Classifier | Passendes Poll-Protobuf erforderlich; ungültiges Vote-Envelope wird abgewiesen |
| `C30283DKx` | `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Customer-Satisfaction-Expiration/-Cooldown | Keine Message-Bubble-UI |
| `C30284DKy` | `category=peer`; Bot-/CoEx-Ziel-Metadaten; `enc type=msmsg`-Checks | Bot- und Peer-Message-Routing | Bot-Rendering erfordert gültiges Bot-Payload und Identity |
| `C30285DKz` | `biz`, verschachtelter Native-Flow-Classifier, Buttons/List und `hsm` | Native-Flow-/Business-Decoder-Auswahl und Konsistenzvalidierung | Classifier allein erzeugt keine UI; Mismatch kann fehlschlagen |
| `C30286DLa` | `meta capi` | CAPI-Origin-Flag | Keine direkte UI |
| `C30287DLb` | `meta appdata` | Application-spezifische Klassifikation | Hängt vom passenden Application-Handler ab |
| `C30288DLc` | Keine geparsten Felder wiederhergestellt | No-op-Handler in diesem Build | Keines gefunden |
| `C30289DLd` | `hsm category`, `tag` | Template-Policy-/Kategorie-Klassifikation | Kein Body-Inhalt |
| `C30290DLe` | `biz/quality_control` und `decision_source` | Quality-/Marketing-Decision-Metadaten | Keine direkte UI |
| `C30291DLf` | `reporting/message/reporting_token/reporting_tag` | Reporting-Token-Validierung/-Speicherung | Keine direkte UI |
| `C30292DLg` | Message-`type` und Direct-Child-Allowlist | Companion-Support-Verifikation | Unbekanntes Child/Type kann unsupported werden |
| `C30293DLh` | Scheduled `meta type`, `st`, `key rkid` | Conditional-Reveal-Schedule-Metadaten | Funktioniert nur mit passendem verschlüsseltem Scheduled-Payload und Server-Reveal |
| `C30294DLi` | `offline`, `dhash`, `bypassed`, `registration`, `device-identity` | Delivery, Registration und Device-Identity | Keine Content-UI; fehlerhafte Registration wird abgewiesen |
| `C30295DLj` | `meta content_type` | Content-Klassifikation | Kein direkter Renderer isoliert |
| `C30296DLk` | `unavailable` versus `enc` | Unavailable-Content-Validierung | Kann Placeholder wählen; gleichzeitiges `enc` und `unavailable` ist ungültig |
| `C30297DLl` | PN/LID/Username-Identity-Attribute und Sender-Metadaten | Identity-Namespace und Alias-Resolution | Keine UI; beeinflusst Attribution, Decryption und Storage-Keys |
| `C30298DLm` | `multicast`, `reporting` | Multicast-Flag und Reporting-Parser | Keine direkte UI |
| `C30299DLn` | Top-Level `edit` | Mutation-Dispatch für Werte `0`, `1`, `2`, `3`, `7`, `8` | Payload-abhängig; Wert `3` bleibt ungeklärt |
| `C76933as` | Top-Level `expiration` | Ephemere Expiration | Beeinflusst Message-Lebensdauer |
| `C76943at` | `meta origin` | CTWA-/Group-Status-/General-Provenance | Keine eigenständige UI |
| `C76953au` | `biz biz_bot=1`, Ziel-Chat | Business-Bot-Education-State | Kann eine Bot-Business-Education-System-Message einfügen |
| `DL0` | Broadcast `eph_setting`, `enc count`, Per-Recipient-Aliase | Broadcast-Device-Fanout | Keine direkte UI |
| `DL1` | `biz privacy_mode_ts`, `host_storage`, `actual_actors` | Business-Privacy-/Storage-Actor-Metadaten | Keine direkte UI |
| `DL2` | Status-Mention-Flags | Status-/Group-Status-Mention-Validierung | Beeinflusst Status-Mention-Verhalten mit gültigem Status-Payload |
| `DL3` | Binäres `rcat` | Opake Kategorie-Speicherung | Kein Renderer isoliert |
| `DL4` | Status-Audience, Mentioned Users und Mention-Source | Status-Audience-/Mention-Routing | Kann Status-Sichtbarkeit und Mention-Semantik beeinflussen |
| `DLY` | Thread-Message-ID und Sender-JID | Thread-Association | Kann eine gültige Message in unterstützenden Oberflächen gruppieren/assoziieren |
| `DLZ` | `url_text`, `url_number` | URL-Klassifikationsflags | Kein Link oder Preview wird ohne URL-tragenden Inhalt erzeugt |

### 10.1 Companion-Support-Allowlist

Der wiederhergestellte Verifier (`C30292DLg`) akzeptiert die Message-Types `text`, `media`, `reaction`, `poll` und `event`, sowie die direkten Children `enc`, `device-identity`, `verified_name`, `url_text`, `url_number`, `padding`, `biz`, `meta`, `automated`, `multicast`, `rcat`, `reporting`, `bot`, `hsm` und `registration`. `participants` und `unavailable` werden in dedizierten Pfaden statt dieser flachen Allowlist verarbeitet. Newsletter-Messages haben ihre eigenen `plaintext`-, Vote- und Reaction-Pfade.

### 10.2 Decompiler-Grenzen

Acht Handler enthalten mindestens eine Methode, die in den verfügbaren JADX-Modi nicht saubar decompilierte: `C23919Agy`, `C23925Ah4`, `C30283DKx`, `C30284DKy`, `C30289DLd`, `C30291DLf`, `C30292DLg` und `C30297DLl`. Ihre dokumentierten Felder wurden anhand umgebender Methoden, linearem Bytecode-Output, Buildern oder nachgeschalteten Konsumenten erhärtet — kein fehlender Zweig wird hier als nachweislich abwesend dargestellt.

---

## 11. Versionsübergreifende Vokabularstabilität (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6, 2.26.49.6, 2.27.2.2)

**Inline-Version-Tag — 2.26.45.10/2.26.45.7/2.26.47.6, found/inferred/unknown-Mix.** Die obige 34-Handler-Extraktion ist ohne erneutes Laufen des Extraktors gegen einen umbenannten Symbolsatz nicht neu ableitbar, was einen vollständigeren jadx-Source-Baum erfordert, als das Tooling dieses Themas in einem Durchlauf erlaubt. Das Folgende ist eine **nur Vokabular**-Neuverifikation: jedes Attribut-/Node-String-Literal aus §5–§10 wurde direkt gegen den dekodierten smali-Baum gegrept (`grep -rl` über `smali*/`) für jeden späteren Build.

| Build | Methode | Ergebnis |
| --- | --- | --- |
| 2.26.45.10 | smali-Literal-Grep, jeder Katalogbegriff | Alle vorhanden (`found`), keine Entfernungen außer `deprecated_lid_session` (siehe §8) |
| 2.26.45.7 (WA Business) | Gleicher erschöpfender Negativ-Grep nur für `deprecated_lid_session` | Abwesend, wie bei 2.26.45.10 (`found`) |
| 2.26.47.6 | Wiederholter smali-Grep + vollständiger jadx-java-Source-Baum (erste Version, bei der ein vollständiger jadx-Baum verfügbar war) | Alle vorhanden (`found`), Abwesenheit von `deprecated_lid_session` in beiden Bäumen erneut bestätigt (`found`) |
| 2.26.49.6 | smali-`grep -rF`, nur Consumer | Alle geprüften Begriffe vorhanden (`found`); `deprecated_lid_session`/`deprecated_lid` weiterhin abwesend; `recipient_pn`-Stanza-Producer lokalisiert (siehe §5.2) |
| 2.27.2.2 (Consumer; Business nicht konsultiert) | smali-Exact-Literal-`grep -rlF` plus Lesen der benannten Parser-/Producer-Methoden | Transport-/Identity-Attribute, `biz`, `meta`, `status_setting`, `hsm`, `reporting`, `bot`-Child (`edit_target_id`, `sender_timestamp_ms`), Delivery-Marker alle vorhanden (`found`); `deprecated_lid_session` und `deprecated_lid` abwesend (`found`, die Lesart als Außerdienststellung bleibt `inferred`) |

Methodologie-Hinweis (`found`, mit Vorbehalt): die gleiche Quoted-Literal-Suche allein gegen einen jadx-java-Baum zu laufen liefert für etwa die Hälfte der Katalogbegriffe falsche "nicht gefunden"-Ergebnisse (z. B. `target_sender_jid`, `thread_msg_id`, `biz_bot`, `padding`) — lange oder vom Obfuscator aufgeteilte String-Konstanten rekonstruieren sich im decompilierten Java nicht immer als ein einzelnes Quoted-Literal, so wie sie es in smali tun. Die smali-`grep -rl`-Methode ist die verlässliche für Literal-Presence-Checks über diese Durchläufe; jadx wird besser für Klassen-/Feld-Kontext genutzt, womit der `deprecated_lid_session`-Decoy (`is_syncd_pure_lid_session`, ein unzusammenhängendes Protobuf-Sync-State-Feld/Pref-Key) als unzusammenhängend bestätigt wurde.

### 11.1 Ergänzungen in 2.27.2.2 (Consumer, statisch, nichts `tested`)

- **Parser-Klassen-IDs erneut rotiert (`found`).** Die Stanza-Parser liegen jetzt in `smali_classes8/X/`. Per String-Handle neu aufgelöst, nur für diesen Build gültig: `edit`-Parser `Eua` (Log `unrecognizededit`), `hsm`-Reader `EuM` (Kategorie `OTP`/`TRANSACTIONAL`/`NON_TRANSACTIONAL`/`OTHER`, Tag `AUTHENTICATION`/`UTILITY`/`MARKETING`, unverändert), Native-Flow-`interactive`/`native_flow`-Reader `Eu5` (`type=native_flow`, `v`, `name`), `quality_control` `EuN`, `<enc>`+`<unavailable>`-Ablehnung `EuW` (Log `Received <enc> and <unavailable> in same message stanza`), `notification_cta` `EtQ`, `tm_csat_exp_ts` `EtV`, `user_update` `Eo7`, `registration` `Eur`. Die `C302xxDLx`-Namen in §5-§10 gelten nur für 2.26.35.8 und wurden nicht eins zu eins auf diese abgebildet.
- **Kein Stanza-Delta.** Das diesem Topic nominell zugewiesene Proto-Delta, die neue Top-Level-Message `V7E` (Business-Zwilling `KOL`), ist kein Stanza-Payload: es ist der lokale On-Disk-Payload geplanter Status-Posts (`found` Klasse und 7 Felder: `content` `Message`, `audience` `StatusPrivacyAction`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`; Rolle `inferred`). Persistiert von `X/TS4` (`ScheduledStatusFileStore`), Tabelle `scheduled_status_send`; es wird nur über diesen Store gelesen und geschrieben und nie unverändert gesendet. Sein späterer Wire-Post gehört zum Status-/Broadcast-Pfad, nicht zu diesem Katalog. `V7E.recipientLid` hat nichts mit dem Stanza-Attribut `recipient_lid` zu tun. Kein neues Stanza-Attribut oder Child-Node-Literal ist ihm zuzuordnen (`inferred`).
- Proto-Änderungen andernorts (37 geänderte Klassen im Diff 2.26.49.6 zu 2.27.2.2) wurden nicht pro Klasse auf Poll-/Event-/Interactive-Payloads abgebildet: `unknown`.

**`unknown` nach allen Durchläufen:**
- Der exakte aktuelle (post-2.26.35.8) Name von `InterfaceC31216Dkn` und seinen 34 Implementoren — bei 2.26.45.10, 2.26.47.6 oder 2.27.2.2 nicht wiedergefunden (das Literal `InterfaceC31216Dkn` hat in 2.27.2.2 null smali-Treffer); ihn zu finden benötigt zuerst den Interface-Namen, um einen jadx-Decompile einzugrenzen — ein Henne-Ei-Problem, das kein Durchlauf gelöst hat.
- Ob nach 2.26.35.8 *neues* Attribut-/Node-Vokabular eingeführt wurde (bei 2.27.2.2 weiterhin so) — jeder Neuverifikations-Durchlauf prüfte nur die bestehenden Katalogbegriffe auf fortgesetzte Präsenz, keinen frischen Discovery-Scan auf neu hinzugefügte Literale.
- Ob `deprecated_lid_session`s Wert nun unter einem völlig anderen Mechanismus reist (z. B. ein numerischer Enum-Code statt eines String-Keys), statt gänzlich entfernt worden zu sein — für diese Alternative wurde keine positive Evidenz gefunden, sie wurde aber auch nicht ausgeschlossen.

---

## 12. Automatisch versus caller-seitig gesetzt

| Daten | Normaler Owner |
| --- | --- |
| `id`, `to`, `type`, `participant`, `recipient`, `device_fanout` | Baileys-Relay-/Retry-Logik |
| `addressing_mode`, `expiration` | Gruppen-Metadaten und Baileys |
| `enc`, `participants`, `device-identity` | Baileys-Encryption-/Session-Layer |
| `reporting` | Baileys-Message-Secret-Reporting-Helper |
| `tctoken`, `cstoken` | Auth-State-Token-Stores und Token-Helper |
| PN/LID-Aliase | Identity-Mapping, Sender/Server und Device-Fanout |
| `edit`, Poll-/Event-`meta` | High-Level-Send-/Mutation-Helper |
| Business-`biz`-Classifier | Message-Generator, gepaart mit seinem Protobuf-Payload |
| Beliebige `additionalAttributes` oder `additionalNodes` | Caller, nur für einen dokumentiert fehlenden High-Level-Pfad |

Die sicherste Regel ist, eine High-Level-Baileys-Methode zu verwenden, wo eine existiert. Low-Level-Erweiterungen sind nur angebracht, wenn Payload, Klassifikation und Receiver-Contract vollständig zusammen nachvollzogen wurden.

---

## 13. Baileys-(lokaler-Fork)-Implementierung

Der ausgecheckte Fork (basierend auf WhiskeySockets Baileys `7.0.0-rc13`) exponiert einen Guard plus einen Satz dünner Wrapper-Helfer um `relayMessage`. Alle reservierten Attributnamen werden abgewiesen, bevor die Stanza gebaut wird, und jeder `additionalAttributes`-Wert muss ein String sein:

```js
const RESERVED_ATTRIBUTES = new Set([
    'id', 'to', 'from', 't', 'type', 'participant', 'participant_pn',
    'participant_lid', 'participant_username', 'sender_pn', 'sender_lid',
    'recipient', 'recipient_pn', 'recipient_lid', 'recipient_latest_lid',
    'peer_recipient_pn', 'peer_recipient_lid', 'peer_recipient_username',
    'addressing_mode', 'device_fanout'
])

const assertCallerAttributes = attributes => {
    for (const [name, value] of Object.entries(attributes || {})) {
        if (RESERVED_ATTRIBUTES.has(name)) {
            throw new TypeError(`Transport attribute is library-managed: ${name}`)
        }
        if (typeof value !== 'string') {
            throw new TypeError(`Stanza attribute must be a string: ${name}`)
        }
    }
}

const relayWithStanzaExtensions = async (
    snowi, jid, message,
    { messageId, additionalAttributes = {}, additionalNodes = [] } = {}
) => {
    assertCallerAttributes(additionalAttributes)
    return snowi.relayMessage(jid, message, { messageId, additionalAttributes, additionalNodes })
}
```

Typisierte Wrapper-Helfer, die im Fork auf `relayWithStanzaExtensions` aufbauen (`relayPollCreation`, `relayEventCreation`, `relayClassifiedMutation`, `relayNativeFlow`, `relayProductList`, `relaySplitPayment`, `relayOrderDetails`, `relayMultiProductMessage`, `relayThreadMessage`, `relayOriginClassifiedMessage`, `relayHsmClassifiedMessage`), bauen jeweils genau eine der Classifier-Formen aus §7–§8 und validieren enum-artige Argumente (`edit`-Code, `origin`, `hsm`-Category/Tag) gegen die bekannten Wertesätze, bevor sie durchreichen. Vollständiger Source: `baileys-examples.js` im `Protocols/message-stanza-extensions/`-Verzeichnis des Forschungsarchivs (fork-intern; nicht in öffentliches Baileys upstreamed).

### 13.1 Caller-Guidance / Missbrauch

| Missbrauch | Konsequenz | Fix |
| --- | --- | --- |
| `id`/`to`/`type`/`participant`/Alias-Attrs über `additionalAttributes` durchreichen | Vom `assertCallerAttributes` im Fork abgewiesen; auf einem Client ohne diesen Guard stillschweigende Überschreibung der Transportwerte | Die normalen `relayMessage`-Parameter verwenden |
| Einen `biz`-Classifier ohne passendes Protobuf-Payload anhängen | Decoder-Mismatch; unsupported Content oder fehlgeschlagenes Parsing | Classifier und Payload gemeinsam pairen, wie es die typisierten Wrapper-Helfer tun |
| `polltype`/`event_type`/`edit` ohne Mutation-Protobuf setzen | Keine UI wird erzeugt | Den typisierten Helper des Forks verwenden, niemals einen bloßen `additionalNodes`-Eintrag |
| `device-identity`, `registration`, `reporting`, `tctoken`, `cstoken` oder `verified_name` aus einer anderen Message kopieren | Identity-, Message- oder Account-gebundene Validierung schlägt fehl | Pro Message/Account neu generieren; niemals wiederverwenden |
| Sich auf `additionalNodes` bei einem Newsletter-Relay in diesem Fork verlassen | Nodes stillschweigend verworfen (Zweig kehrt vor dem Append-Schritt zurück) | Newsletter-Sends als separaten Code-Pfad behandeln, nicht mit `additionalNodes` |
| `edit="3"` per Analogie zu `1`/`2`/`7`/`8` zuweisen | Unbekanntes Android-Verhalten — bei keinem bekannten Baileys-/whatsmeow-Sender reproduziert | `edit="3"` nicht senden; seine Bedeutung ist ungeklärt |

---

## 14. Failure-Modes

| Symptom | Ursache | Fix |
| --- | --- | --- |
| Acknowledgements/Retries/Associations brechen | Caller hat `id`, `to` oder `type` via `additionalAttributes` überschrieben | Diese niemals setzen; die eigenen Parameter von `relayMessage` verwenden |
| Falscher Identity-Namespace gewählt, doppelter oder fehlzugeordneter Chat-Eintrag | Erfundene PN/LID-Alias-Attribute | Nur Aliase verwenden, die der Identity-/Server-Layer tatsächlich produziert hat |
| Message mit dem falschen Decoder geparst | `biz`-Flow-Name stimmt nicht mit dem verschlüsselten Protobuf überein | Classifier und Payload synchron halten (den typisierten Helper verwenden) |
| Keine UI erscheint trotz `meta`-/`biz`-Classifier | `polltype`, `event_type` oder `edit` ohne das erforderliche Mutation-Protobuf gesendet | Das passende Payload liefern, nicht nur Metadaten |
| Send scheitert an Signature-/Secret-/Identity-Validierung | Authentifizierter Binär-Node (`device-identity`, `reporting`, Token-Nodes) aus einer anderen Message kopiert | Den Node für die aktuelle Message/Account neu generieren |
| Message von der Companion-Support-Logik als "unsupported" klassifiziert | Unbekannter direkter Child oder `type` außerhalb der Allowlist (§10.1) | Nur Children/Types aus der wiederhergestellten Allowlist verwenden |
| Newsletter-Send hat keine caller-seitigen Nodes angewendet | Untersuchter Baileys-Newsletter-Zweig kehrt vor dem gemeinsamen `additionalNodes`-Append-Schritt zurück | Bei Newsletter-Relays in diesem Fork nicht auf `additionalNodes` verlassen |

---

## 15. Wichtige Unterscheidungen

- `additionalAttributes`/`additionalNodes` sind **Transport-Metadaten**, kein zweiter Message-Body. Das verschlüsselte Protobuf innerhalb von `enc` ist immer die tatsächliche Inhaltsquelle; Daten auf Stanza-Ebene klassifizieren, routen oder authentifizieren es nur.
- Ein `biz`-/`meta`-/`hsm`-Classifier ohne passendes Payload ist nicht äquivalent zu "dem Feature, das er benennt" — bestenfalls wird er ignoriert, schlimmstenfalls verursacht er einen Decoder-Mismatch oder einen Unsupported-Message-State.
- Caller-setzbare Attribute (§5) unterscheiden sich kategorisch von nur-empfangsseitigen Attributen (`from`, `t`, `notify`, `display_name`, etc.) — letztere sollten niemals von einem Sender gesetzt werden.
- Das `quick_reply`-/Button-Classifier-Injection-Verhalten des Forks (§7) ist **fork-spezifisch**, nicht in aktuellem öffentlichem Baileys oder in Androids eigenem Classifier-Katalog als generischer Mechanismus gefunden — nicht auf andere Message-Types verallgemeinern.
- Vokabularstabilität (§11) ist nicht die gleiche Aussage wie Handler-/Klassenstabilität: dass String-Literale über Builds hinweg überleben, sagt nichts darüber aus, ob die gleiche 34-Klassen-Struktur, oder irgendetwas Ähnliches, in späteren Builds noch existiert.

---

## 16. End-to-End-Flow

```text
[Caller]
  │  additionalAttributes, additionalNodes
  ▼
[Baileys relayWithStanzaExtensions]
  │  assertCallerAttributes() rejects reserved names / non-string values
  ▼
[Baileys relayMessage]
  │  generates id/to/type, encrypts payload into enc, builds participants/
  │  device-identity/reporting/token children, merges caller attrs + appends
  │  caller nodes (newsletter branch: appends before this step — caller nodes dropped)
  ▼
[<message> stanza on the wire]
  │
  ▼
[Android companion-support allowlist (C30292DLg)]
  │  type/child-name check — unknown child/type → unsupported
  ▼
[Per-attribute / per-node handler dispatch (34 classes)]
  │  each handler reads its own attribute/node group
  ▼
[Encrypted protobuf decryption + decoder selection]
  │  classifier must agree with payload shape
  ▼
[Effect: routing / identity / UI / rejection / placeholder]
```

---

## Unknowns

Evidenz-Tiers folgen dem eigenen `found`/`tested`/`inferred`/`unknown`-Contract des Forschungsarchivs (`IMPORTANT.md`). Nichts in diesem Report ist `tested on` über Scanner-Extraktion und deterministische Source-Reads hinaus — kein Zwei-Account-Send, kein visueller Rendering-Test, in keinem Durchlauf.

**Found (statische JADX-/smali-Analyse, stärkste Stufe hier):**
- Der vollständige Attribut-/Node-Katalog aus §5–§10 und die 34-Handler-Map, gescoped auf Android 2.26.35.8.
- Die Companion-Support-Allowlist und die decompiler-limitierte Handler-Liste (§10.1–§10.2).
- Vokabular-Präsenz (keine Entfernungen außer einer) bis 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 und 2.27.2.2-Consumer (§11).
- Die Abwesenheit von `deprecated_lid_session` in 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 und 2.27.2.2-Consumer (erschöpfender Grep; smali- und jadx-Bäume bis 2.26.47.6).
- Der Reserved-Attribute-Guard und die typisierten Relay-Helfer des Forks (§13).

**Inferred (die eigene Lesart des Forschungsarchivs, keine wörtliche Quellenaussage):**
- Dass die Abwesenheit von `deprecated_lid_session` eine echte Feature-Außerdienststellung ist statt eines Renames oder einer Verschleierungstechnik (§8, §11) — basierend auf einer erschöpfenden Negativsuche und dem selbstbeschreibenden Namen des Attributs, nicht auf einem gefundenen Migrations-Commit oder Changelog-Eintrag.
- Die Rendering-Conclusion-Spalten durchgehend in §10 ("no renderer isolated", "no direct UI") — diese beschreiben, was in der statischen Analyse *nicht gefunden* wurde, kein nachgewiesenes Negativ aus dynamischem Testen.

**Unknown (fehlende Evidenz, weder als falsch noch als wahr angenommen):**
- Die Bedeutung von `edit="3"` (§5.3, §13.1) — vom Android-Parser akzeptiert (in 2.27.2.2 erneut bestätigt), in keinem Durchlauf wurde eine belastbare Semantik wiederhergestellt.
- Der aktuelle (post-2.26.35.8) obfuskierte Name von `InterfaceC31216Dkn` und seinen 34 Implementoren (§10, §11) — bei 2.26.45.10 oder 2.26.47.6 nicht wiedergefunden.
- Ob nach 2.26.35.8 irgendein Attribut-/Node-Vokabular *hinzugefügt* wurde — alle Neuverifikations-Durchläufe prüften nur die fortgesetzte Präsenz bestehender Begriffe, keine neue Discovery.
- Ob die Funktionalität von `deprecated_lid_session` zu einer anderen Kodierung umgezogen ist (z. B. numerisch) statt entfernt worden zu sein (§11) — für keine der beiden Möglichkeiten wurde Evidenz gefunden.
- Die 4-Byte-Breite von `registration` und der Business-Build 2.27.2.2 für dieses Topic (bei 2.27.2.2 nicht erneut geprüft).
- Live-Server-seitiges Verhalten für irgendeine Classifier-/Payload-Kombination — alle Befunde sind statisch; es wurde kein Traffic abgefangen und kein Zwei-Account-Send durchgeführt.
