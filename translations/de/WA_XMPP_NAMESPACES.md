<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# WhatsApp XMPP Namespaces (Android) — Full RE Report
**Version:** 2.27.2.2 (Namespace-Literale und Builder-Klassen neu gescannt; Node-Bäume der älteren Abschnitte sind mit 2.26.20.8 markiert) | **Datum:** 2026-12-31
**Umfang:** Jeder `xmlns`-/IQ-Namespace, den der Android-Client an Binär-XMPP-Stanzas hängt, gruppiert nach Feature mit Richtung, IQ-Typ, Attributen und Evidence-Tier; präfixierte (`w:`/`urn:xmpp:`/`fb:`) und Bare-Word-Namespaces; eingehende Notification-Type-Tokens; Versions-Deltas 2.26.20.8 → 2.27.2.2; Unterschiede Consumer vs. Business

---

## 1. Überblick

Der Android-Client spricht Binär-XMPP (siehe `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Jeder IQ trägt `xmlns="<namespace>"` an seiner Wurzel; der Namespace wählt den serverseitigen Handler, `type` (`get`/`set`/`result`/`error`) das Verb. Namespaces sind String-Literale im Smali (`const-string "xmlns"` gefolgt vom Wert) und im Binär-Token-Dictionary von 2.27.2.2 (`X/1o7`, found: enthält `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` als Dictionary-Einträge, d. h. Wire-Tokens).

| Metrik (2.27.2.2) | Wert | Tier |
|---|---|---|
| Präfixierte Namespace-Literale, Consumer `com.whatsapp` | **29** | `found` |
| Präfixierte Namespace-Literale, Business `com.whatsapp.w4b` | **30** (ergänzt `w:biz_utils`) | `found` |
| Bare-Word-Namespaces, direkt `xmlns` zugewiesen (Consumer, Adjazenz-Scan, Rauschen ausgeschlossen) | etwa 21 (Abschnitt 3) | `found` |
| Namespaces mit dokumentiertem Node-Baum (Quelle 2.26.20.8) | 13 | `found` (2.26.20.8) |
| Namespaces, die nur als Literal gesehen wurden, Baum nicht reversed | siehe Abschnitt 7 | `unknown` |

Nichts davon wurde gegen einen Live-Server ausgeführt: jede Zeile ist `found` (Literal / Builder aus Smali gelesen), sofern nicht als `inferred` oder `unknown` markiert; keine Zeile ist `tested`.

### 1.1 Verwandte Reports (querverlinkt, nicht dupliziert)

| Report | Deckt ab |
|---|---|
| `WA_XML_STANZAS.md` | Web-Smax-Korpus, Server-Push-Tabelle, die Node-Bäume von 2.26.20.8 (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), Versions-Delta-Erzählung des Namespace-Sets |
| `WA_USYNC.md` | `usync`-Abfragen |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, zahlungsnahe Bare-Namespaces |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | `privacy`-Token-IQ, `w:profile:picture`-tctoken |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, Passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | `w:mex`-Operationen |
| `WA_CALL_SIGNALING.md` | `<call>`-Stanza |

Die untenstehenden obfuszierten Klassen-IDs gelten für 2.27.2.2 und rotieren pro Build; nicht für eine andere Version wiederverwenden.

---

## 2. Methode und Evidence-Regeln

| Punkt | Detail |
|---|---|
| Quellbaum | Consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (Smali, alle `smali*`-Verzeichnisse) |
| Präfix-Scan | `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."` über alle Verzeichnisse; erweiterte Zeichenklasse liefert dasselbe Set |
| Bare-Word-Scan | `const-string "xmlns"` gefolgt innerhalb von 8 Zeilen von einem `const-string`-Wert; Ergebnis-Klassennamen bestätigt durch Lesen der umgebenden Literale bei 20+ Buildern (`found`) |
| Richtung | out = Builder-Klasse konstruiert einen IQ und sendet ihn; in = Namespace/Type taucht in einer Notification-/Receipt-Dispatch-Tabelle auf; „both" nur, wo beides existiert |
| Verb | `get`/`set` aus dem Literal neben `type` im Builder gelesen; fehlendes Literal = `unknown` |
| Nicht abgedeckt | per String-Konkatenation gebaute Namespaces und in nativem Code gebaute Stanzas (`libwhatsapp.so`, `libwhatsappmerged.so`) sind für einen Literal-Scan unsichtbar (`unknown` per Konstruktion) |
| Heuristisches Rauschen | Adjazenz-Scans treffen auch unverwandte Klassen (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` tragen `type`/`spam`/`qr` als einfache Strings); diese Treffer sind unten ausgeschlossen |

---

## 3. Katalog nach Feature

Spalten: Namespace | Richtung und Verb | im Builder gesehene Attribute / Kinder (`found`) | Evidence (Klasse 2.27.2.2) | Tier. Rollen im „Use"-Fließtext sind aus den Literalen `inferred`, sofern kein 2.26.20.8-Baum zitiert wird.

### 3.1 Transport, Keepalive, Push, Konfiguration

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | nur Literal (Token-Dictionary und Stanza-Dispatch) | — | `X/1nO`, `X/1o7` | `found` (Literal); Builder `unknown` |
| `urn:xmpp:whatsapp:push` | out, `set` (Register) und `get` (Config) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; Semantik `inferred` (Push-Token-Registrierung) |
| `urn:xmpp:whatsapp:dirty` | in (Dirty-Bit) / out (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (Literal); Ablauf `<ib><dirty type="account"/>` `inferred` (2.26.20.8) |
| `fb:update` | in (Notification-Type-Token) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | out, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; siehe `WA_MEDIA_UPLOAD.md` |
| `abt` | out, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (AB-Props-Refresh); `X/CdJ` (Gruppen-AB-Props, `hash`) | `found`; siehe `WA_AB_PROPS.md` |
| `w:mex` | out, `get` | `query` (`query_id`) | `X/0T2` | `found`; GraphQL-over-IQ, Ops in `WA_GRAPHQL_MEX_IDS.md` |
| `fb:graphql` | out, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ `X/FhI`, `X/FhJ` Konstanten) | `found`; Payload-Rolle `inferred` |
| `fb:multiway` | nur Literal | — | `X/1o7` (Token-Dictionary) | `found` (Literal); Verwendung `unknown` |
| `fb:thrift_iq` | out, `get` (3 Builder, kein `set` gefunden) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (CTWA-Kontext, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | Consumer; Business hat mehr Literal-Treffer (16 vs. 4) | `found`; der Bug-Report-`set`-Tag `105` aus 2.26.20.8 hier `unknown` |

### 3.2 Account, Authentifizierung, Sicherheit

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | out, `get` und `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; Cipher-Key des verschlüsselten Backups: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; Account-Management-Literale | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (GDPR-Report-Anfrage), `BackupSendMethods`, `X/0zM`; insgesamt 11 Klassen | `found`; siehe `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | out, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; Rolle „Schutz gegen Account-Übernahme" `inferred` |
| `w:auth:key` | out, `set` | `key`, `keystore`; Client-Zähler `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; gepaart mit Notification-Type `authkey_rotation` (`inferred`) |
| `w:auth:backup:token` | out, `set` | `token`, `to`=`s.whatsapp.net`; Token-Store `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; Rolle `inferred` |
| `passkey` | out, `get`/`set` (auch MEX) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; siehe `WA_ACCOUNT_SECURITY.md` |
| `waffle` | out, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; weitere Treffer `X/IIT`, `X/IIV` | `found`; Integritäts-Rolle `inferred`, siehe `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | out, `get` | ACS-Token: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; auch in `JniBridge` | `X/2H3` (ACSSender/ACSToken), `JniBridge` | `found` Literale; Blind-Signature-Schema `inferred`, siehe `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | out, `set` / `get` | Token-Job: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; Listen-Job: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; siehe `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | out, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (Blocklist-v2-dhash) | `X/1xX` (enthält auch `w:comms:chat`, `w:biz`) | `found`; Rollen pro Attribut `inferred` |
| `w:comms:chat` | out, `get`/`set` | Umschalter für Chat-Blocking-Status (`getChatBlockingStatus`, `updateChatBlockingStatus`, Notiz 2.26.20.8) | `X/1xX` | `found` Literal; Baum `unknown` |
| `w:comms` | out | Literal in zwei Buildern | `X/DQd`, `X/IIT` | `found` Literal; Baum `unknown` |
| `w:qr` | out, `get` (Kontakt-QR) und `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Verschlüsselungs-Keys

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `encrypt` | out, `set` (Pre-Keys hochladen) und `get` (für Gerät abrufen); auch in Notification-Type-Tokens | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; PQ-Pre-Keys (`fetchPqPrekey`, „ein PQ-Session-Upgrade muss PQ-Prekeys abrufen") | 6 Builder (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (Bäume: 2.26.20.8; PQ-Literale 2.27.2.2) |
| `key_transparency` | out, `get` | Literal neben `xmlns` in `X/IIT` | `X/IIT` | `found` Literal; Baum `unknown` |

### 3.4 Multi-Device, Companion-Pairing, App-State

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `md` | out, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), `key-index-list`-Update (`ts`, ADV-Key-Index) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; insgesamt 9 Klassen | `found`; siehe `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | out, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; siehe `WA_APPSTATE_SYNC.md` |

### 3.5 Kontakte, Profil, Presence

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `usync` | out, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, Fehlercodes `401`/`403`/`404` | `X/0on` und 4 weitere | `found`; siehe `WA_USYNC.md` |
| `w:profile:picture` | out, `get` und `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | out, `get` | nur `to` | `X/Bpj` | `found`; auch ein Notification-Type-Token |
| `location` | out, Subscribe vom Typ `set` | `subscribe`, `participants`, `target`, `jid`, `message_id` (Live-Location-Abo) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; auch Notification-Token `location` |
| `status` | out, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; Baum 2.26.20.8, Builder-Felder 2.27.2.2 erneut gelesen; Timeout 32000 ms (`found`) |
| `newsletter` | out | drei Builder; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (Kinder) | `X/DQd` | `found`; siehe `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | out, `get`/`set` | `lists`, `list`, `delete` (Broadcast-Listen), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; siehe `WA_BROADCAST_LISTS.md` |
| `w:p` | out, `get` | Literal nur in `X/DQd` | `X/DQd` | `found` Literal; Rolle `unknown` |

### 3.6 Gruppen, Communities, Interop

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `w:g2` | out, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 Klassen | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; siehe `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | in (Gruppen-Notification-/Receipt-Vokabular) | Teilnehmerliste: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (Receipt-Types `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; Richtung in = `inferred` (keine `xmlns`-Zuweisung in einem Builder) |
| `w:interop` | out | Interop-Gruppeninfo (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; siehe `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `w:biz` | out, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; Block-Reason-Config | `X/JgQ` (Profil), `X/EOm` (VName-Cert), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | out, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; Rolle `inferred` |
| `w:biz:msg_feedback` | out, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | nur Literal | — | `X/1o7` (Business: 2 Treffer) | `found` Literal; Verwendung `unknown` |
| `w:biz_utils` | nur Business | — | Business `X/PCY` | `found` Literal; Verwendung `unknown` |

### 3.8 Zahlungen (angrenzende Bare-Namespaces, `inferred` aus der Lage in Payment-Buildern)

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `w:pay` | out, `get` und `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), Brasilien-Actions `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 Klassen | `found`; `upi-batch` ist auch in 2.25.20.83 (nicht neu) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | out | in Payment-/Support-Builder-Klassen `xmlns` zugewiesen | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | `found` Literal; die Rolle ist `unknown` (Payments-Kontext `inferred`) |

### 3.9 Anrufe

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `<call>`-Wurzel (kein IQ-Namespace) | out und in | Kinder `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; Richtungen aus der 2.26.20.8-Tabelle, `terminate`-Retry-Zweig 2.27.2.2 erneut gelesen |
| nur-native Call-Kinder | in | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` sind Strings in `libwhatsapp.so` (`flow_control` auch `libwhatsappmerged.so`, `relay_latency` `librust.so`), nicht im Smali | native Strings | `found` (nur Vorhandensein); Handler `unknown` |

Siehe `WA_CALL_SIGNALING.md` und `WA_XML_STANZAS.md` Abschnitt 5 für die Stanza-Bäume.

### 3.10 Telemetrie, Consent, Disclosure

| Namespace | Dir / verb | Attribute / Kinder | Evidence | Tier |
|---|---|---|---|---|
| `w:stats` | out, `set` | `wam` (Binär-Payload), `to` | `JniBridge` (`com/whatsapp/wamsys`), `libwhatsapp.so` hostet die native Seite | `found`; natives Hosting `inferred`, siehe `WA_WAM_ANALYTICS.md` |
| `tos` | out, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); Notice-Abruf: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 für 2.27.2.2 `unknown` |

---

## 4. Namespace-Präsenz nach Version

Nur das präfixierte Set; Bare-Word-Namespaces wurden in jedem Build als vorhanden erneut verifiziert (`found`, nur Namen).

| Namespace | 2.26.20.8 | 2.26.37.6 bis 2.26.41.6 | 2.26.49.6 | 2.27.2.2 Consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 stabile (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | teilweise gelistet | vorhanden | vorhanden | vorhanden | vorhanden |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | nicht in der 2.26.20.8-Tabelle | vorhanden | vorhanden | vorhanden | vorhanden |
| `w:biz:p2b_report` | nicht gelistet | vorhanden | **als Literal abwesend** | abwesend | abwesend (`found`, 0 Treffer; dynamischer Aufbau nicht ausgeschlossen) |
| `w:biz:merchant_info`, `w:web` | gelistet | abwesend | abwesend | abwesend | abwesend |
| `w:biz_utils` | — | nur Business (2.26.37.6 Business) | — | abwesend | **vorhanden** (`X/PCY`) |
| Präfixiert gesamt | — | 30 | 29 | **29** | **30** |

Hinweise: „nicht in der 2.26.20.8-Tabelle" heißt ungelistet, nicht als hinzugefügt bewiesen (`inferred`); Literal-Abwesenheit beweist keine Entfernung (Ursache `unknown`).

---

## 5. Eingehende Notification-Type-Tokens (kein `xmlns`)

`found`: String-Tokens im Notification-Dispatch-Enum (`X/DbD`) und dessen Parent (`X/DmW`, 2.27.2.2). Das sind `type=`-Werte server-gepushter `<notification>`-Stanzas; die Zuordnung Type zu Semantik ist aus den Namen `inferred`.

| Token | Zugehöriger Namespace / Report |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | Gruppen, Channels, Profil |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | Zahlungen, Business, Caravan |

Das in `X/Dnp` gesehene Receipt-Vokabular (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) wird mit dem `w:gp2`-Dispatch geteilt (`found`).

---

## 6. Stanza-Formen nach Namespace (2.26.20.8-Bäume, verdichtet)

Volle Bäume: `WA_XML_STANZAS.md` Abschnitt 4. Hier zum Nachschlagen verdichtet; alles `found` (2.26.20.8), sofern nicht anders markiert.

| Namespace | Request | Response / Follow-up |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binary) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | pro User `registration`/`identity`/`key`/`skey` |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` Collection-Patches | `result`; ausgelöst durch `<ib><dirty type="account"/>` (`inferred`) |
| `md` | `set` Registrierung / `remove-companion-device` / `key-index-list` | `result`; Companion-Nachrichten über `<message type="peer">` |

Evidence-Tier-Hinweise für 2.27.2.2: Status-Timeout-Konstante `0x7d00` (32 s) `found`; Feature-Flag `3843`, der den Retry steuert, nicht lokalisiert (`unknown`); Flag `24935`, der `callEntryPoint` steuert, `found` (`0x6167` getestet in `OutgoingSignalingHandler`); ausgelieferte Flag-Werte `unknown`.

---

## 7. Ungelöste Namespaces

Literal vorhanden (`found`), Node-Baum hier nicht reversed (`unknown`).

| Namespace | Gesehen in | Hinweis (alles `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | XMPP-Keepalive; Builder nicht lokalisiert |
| `fb:multiway` | nur `X/1o7` | Token-Dictionary-Eintrag, kein Builder gefunden |
| `w:p` | `X/DQd` | `DQd` ist ein Mehrzweck-IQ-Builder (Newsletter, Status, Reports, Spam-Liste) |
| `w:comms` | `X/DQd`, `X/IIT` | Kommunikation |
| `w:biz:directory` | `X/1o7`; Business 2 Treffer | Business-Verzeichnis |
| `w:biz_utils` | Business `X/PCY` | Business-Utility-IQs; die Klasse enthält Payment-Literale (`br-*`), Rolle unklar |
| `key_transparency` | `X/IIT` | Key-Transparency-Abfrage (siehe `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | payment-/supportnah |
| `w:b`-Unteroperationen jenseits von list get/delete | `X/0oX`, `X/3dt` | Broadcast-Listen-Verwaltung |
| `spam` | `X/DQd` hat `spam_list`; ein direktes `xmlns`-Literal sitzt in `X/BHh` (große String-Tabelle) | unklar, ob es ein IQ-Namespace ist |
| `fb:thrift_iq` `set` Bug-Report (Tag `105`, 2.26.20.8) | in 2.27.2.2 nicht gefunden | MEX-Pfad `RequestPeerLogsUploadForBugMutation` vorhanden (`found`, `ReportBugProtocolHelper`) |

---

## 8. Hinweise / Grenzen

- Nur statische Analyse (Smali-String- und Logik-Lektüre, ein Build pro Variante). Keine Stanza wurde mitgeschnitten oder wiedergegeben; Richtung und Verb stammen aus Builder-Klassen, nicht aus Wire-Beobachtung.
- Node-Bäume in den Abschnitten 3.3 (encrypt), 3.10, 6 und die Call-Tabelle sind Rekonstruktionen aus der Quelle 2.26.20.8; nur die mit 2.27.2.2 markierten Punkte wurden erneut gelesen. Enum-Wertemengen sind Untergrenzen, keine vollständigen Kataloge.
- Das Namespace-Set ist Literal-basiert: per String-Konkatenation oder in nativem Code (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) gebaute Stanzas werden nicht erfasst (`unknown`); abwesende Literale (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) sind kein Beweis für eine Entfernung.
- Bare-Word-Namespace-Zahlen stammen aus einem Adjazenz-Scan (`xmlns` gefolgt von einem Literal innerhalb von 8 Zeilen), und die Klassenmenge pro Namespace ist eine Stichprobe, nicht erschöpfend; Treffer in `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` wurden als unverwandte String-Wiederverwendung ausgeschlossen (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- Verben der 2.27.2.2-Zeilen, die nicht als `get`/`set` angegeben sind, wurden nicht gelesen; Rollen in „Use"- oder „Hint"-Text sind aus Literalnamen `inferred`.
- Richtung von `w:gp2` und `w:interop` sowie der Ablauf `<ib><dirty>` sind `inferred` (Dispatch-Tabellen, kein Builder gelesen).
- Klassen-IDs (`X/…`) gelten nur für 2.27.2.2 und rotieren pro Build; die ID `C12140br` aus der 2.26.20.8-Ära ist nicht erneut aufgelöst.
- Nicht erneut verifiziert: ausgelieferte Feature-Flag-Werte (`3843`, `24935`), Payload-Feldlayouts von `<wam>`, `CallMessage`, `SyncActionMessage`, die `trackable`-Result-Werte 105/160, der `w:pay`-`upi-batch`-Baum, Wire-Verwendung der SyncD-Collection-Ints (`regular`=1 … `critical_unblock_low`=5, Enum `X/P92`), ob die MEX-Privacy-Namen (17 Literale in `MexPrivacySettingsHandler`) die exakten Wire-Werte sind.
- Reine Web-Vokabeln (`w:growth`, `peer_participant_pn`, `web_client`) haben keine Android-Literal-Treffer (`found`, nur Abwesenheit; dynamischer Aufbau nicht ausgeschlossen).
