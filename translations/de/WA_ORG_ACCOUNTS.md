<!-- src-sha1: aad0d7efe8c965e2dd25d7d9e47ba1f3708d81df -->
# WhatsApp Org-Accounts — Full RE Report
**Version:** 2.26.45.10 | **Datum:** 2026-11-15
**Umfang:** Org-Account-Entitätsmodell (org_id, Mitgliederverzeichnis, Member-Tag/Team-Taxonomie), Invite-Link-Join-Flow, Verfügbarkeitsprüfung des Anzeigenamens, E-Mail-gegatetes Onboarding (OTP), `GraphQlOrgApi`/`OrgEmailCodeClient`-Operationskatalog (9 Ops, `www` + `mex`), Abgrenzung zu Managed Account und zur WhatsApp Business API Delegation, Baileys/velowa-Implementierungshinweise

---

## 1. Was ein Org-Account ist

Alle Aussagen beruhen auf statischer Analyse der dekompilierten APK. Tier: **found** = Literal/Feld wortwörtlich an einer Call-Site gelesen, **inferred** = aus der Codeform abgeleitet ohne durchgehend verfolgten End-to-End-Call, **unknown** = nicht aufgelöst.

Ein "org" (interne Benennung durchgehend, nirgends als "organization" in einem gelesenen String ausgeschrieben) ist eine Mitgliedschafts-Entität mit eigener Identität, einem beitretbaren Mitgliederverzeichnis und einem Onboarding-Pfad über Invite-Link plus E-Mail-OTP, vollständig getrennt von der eigenen Telefonnummern-Registrierung des Accounts und von den beiden anderen "managed"-klingenden Systemen, die bereits in diesem Repo dokumentiert sind (Abschnitt 7).

| Entität | Interner Name | Felder (found) | Rolle |
|---|---|---|---|
| Org-Identität | `org_id` | `org_id`, `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description` | die Org selbst, aufgelöst aus einem Invite-Link |
| Invite-Link | `link_token` | durchgehend von Referrer/Deep-Link bis zur finalen Join-Mutation getragen | Einmal(?)-Join-Credential; genaue Lebensdauer `unknown` |
| Mitgliedsidentität innerhalb der Org | `display_name` (+ optional `display_last_name`), `member_tag` | Anzeigename pro Mitglied mit eigener Verfügbarkeits-/Policy-Prüfung, unabhängig vom Hauptprofilnamen des Accounts | wie ein Mitglied im Verzeichnis der Org angezeigt wird |
| Team/Rollen-Taxonomie | `team`, `team_options`, `selected_team` | als State-Felder gefunden; Semantik der einzelnen Team-Werte nicht aufgelöst | Gruppierung von Mitgliedern innerhalb einer Org |
| Verzeichnis-Beziehung | `relationship` (`OrgDirectory`), nur beobachteter Wert `"CONTACT"` | — | der einzige beobachtete Relationship-Filterwert; weitere Ordinal→String-Mappings sind `unknown` |

Alle diese Feldnamen werden wortwörtlich als `const-string`-Literale unmittelbar vor einem `GraphQlCallInput`/`LX/0jN`-Setter-Call in `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali` und `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali` (2.26.45.10) gelesen, plus die Feldliste des `OrgJoinViewModel`-State-Objekts — alles **found**. **2.27.2.2 Neulesung (found):** dieselben Klassen existieren unter denselben Package-Namen (jetzt `smali_classes10`); `org_id`, `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description`, `org_directory_complete`, `org_member_tag_options`, `team`/`team_options`/`selected_team`, `display_name`/`display_last_name`, `username_pending_email`/`rejoin_after_username`/`username_screen_open`, `joined`, `failed` sind weiterhin wörtliche State-Keys; neue Keys `join_member_tag`, `last_email` (`OrgJoinViewModel`), `member_tag_name`/`member_tag_options` (`OrgJoinActivity`). `link_token` ist kein `OrgJoinViewModel`-Key mehr, wird aber weiterhin in `OrgJoinActivity`, `OrgInviteLandingActivity` und `OrgInviteEntry` gelesen. Die Schrittfolge, die diese Ops zu einem Flow verkettet (Abschnitt 3), ist **inferred** aus der Übereinstimmung der State-Felder, nicht aus einer einzelnen verfolgten Call-Sequenz.

---

## 2. Operationskatalog

9 Operationen über zwei Transporte in 2.26.45.10, alle in `com.whatsapp.orgs`. 7 auf `www` (`GraphQlOrgApi`, persisted-doc_id GraphQL via `Lcom/facebook/pando/TreeWithGraphQL`), 2 auf `mex` (`OrgEmailCodeClient`). Variablen sind in jeder Zeile unten **found** aus der Call-Site. **Geändert in 2.27.2.2 (found, `client_persist_ids` + Smali):** 10 Operationen — 8 `www` in `GraphQlOrgApi` (`OrgMemberSearch` entfernt, `OrgGet` seit 2.26.47.6 hinzugefügt), 2 `mex` unverändert. Zwei Zeilen wurden erneut umgeschlüsselt (`OrgGet`, `OrgList`); `OrgDirectory` verlor `first`/`after`. Die 2.27.2.2-Spalte ist maßgeblich; die anderen Spalten gelten für 2.26.45.10.

| Op | Transport | doc_id (2.26.45.10) | doc_id (2.27.2.2) | Typ | Variablen | Zweck |
|---|---|---|---|---|---|---|
| `OrgInvitePreview` | www | `29166886682947630` | unverändert | Query | `link_token` | Vorschau der Org (Name/Icon/Mitgliederanzahl) vor dem Beitritt |
| `OrgCheckDisplayName` | www | `28738875225734024` | unverändert; Response-Root `xwa_org_check_display_name` (found) | Query | `display_name` | Verfügbarkeits-/Policy-Prüfung des Anzeigenamens innerhalb der Org |
| `OrgCheckEmailEligibility` | www | `28705126895811065` | unverändert | Query | `link_token`, `email` | ob diese E-Mail für genau diesen Org-Invite nutzbar ist |
| `OrgSendEmailCode` | mex | `28659396457057459` | unverändert | Mutation | `email` | E-Mail-OTP senden |
| `OrgVerifyEmailCode` | mex | `29096159596657036` | unverändert | Mutation | `email`, `code` | E-Mail-OTP verifizieren |
| `OrgJoin` | www | `29366364109633604` | unverändert | Mutation | `link_token`, `email`, `org_display_name`, `member_tag`, `org_display_last_name` | finale Join-Einreichung |
| `OrgDirectory` | www | `28698253656512395` (rotiert von `28049955604655823` in 2.26.41.6) | `28683672538000804` (rotiert in 2.26.47.6, seitdem unverändert) | Query | `org_id`, `relationship` (nur `"CONTACT"` beobachtet); `first`/`after` in 2.27.2.2 **nicht mehr gesetzt** (found: nur `org_id` + `relationship` werden in die Variablen-Map geschrieben) | paginiertes Mitgliederverzeichnis, nach dem Join |
| `OrgMemberSearch` | www | `39884553687825642` (rotiert von `28199835469697557`) | **entfernt** (seit 2.26.47.6 nicht mehr in `client_persist_ids`; kein `OrgMemberSearch`-Literal im 2.27.2.2-Smali) | Query | `query`, `org_id`, `first`, `after` (2.26.45.10) | Suche innerhalb des Mitgliederverzeichnisses; ob `OrgMemberSearchController` jetzt lokal sucht, ist **inferred**, nicht verfolgt |
| `OrgLeaveMutation` | www | `28491454287217875` | unverändert | Mutation | `org_id` | Org verlassen, jederzeit nach dem Beitritt |
| `OrgList` | www | `28999557569709709` (rotiert von `27920891847589435`) | `29042472852120035` (war `29345578898425062` in 2.26.47.6-2.26.49.6) | Query | keine: Call-Site in 2.27.2.2 (`fetchMyOrgs`) schreibt keine Variablen, leere Map (found); 2.26.45.10 `unknown` | Orgs auflisten, denen der Account angehört |
| `OrgGet` (neu in 2.26.47.6) | www | nicht vorhanden | `30272810935741150` (war `27050759911288116` in 2.26.47.6-2.26.49.6) | Query | `org_id` | einzelne Org per ID abrufen; aufgerufen aus `OrgRepository` (`fetchOrgNow`-Pfad, **inferred** aus dem Log-String) |

Alle `www`-Ops liegen in einer Klasse, `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali` (7 in 2.26.45.10, 8 in 2.27.2.2; Consumer `smali_classes10`, Business 2.27.2.2 `smali_classes15` trägt dieselben 8 Op-Namen); beide `mex`-Ops in `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali`. Namespace/Schema für die `www`-Ops ist `whatsapp-android-www`; für die `mex`-Ops `whatsapp-android-mex`. `OrgDirectory`/`OrgList`/`OrgMemberSearch` existierten bereits vor 2.26.45.10 (erstmals gegen 2.26.41.6 erfasst); ihre doc_ids rotierten zwischen den beiden Builds (gleiche Klasse, gleiche Feldnamen) — die anderen 7 sind neu in 2.26.45.10. Die doc_id von `OrgDirectory` rotierte in 2.26.47.6 erneut, die von `OrgList` in 2.26.47.6 und 2.27.2.2 (`Querys/graphql-diff-2.26.45.10-to-2.26.47.6.md`, `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`).

Ergänzende Lookup-Ops existieren ein Package weiter, `com/whatsapp/work/publicidentity/` (2.27.2.2: `com/whatsapp/work/interop/publicidentity/graphql/MexWorkIdentityTransport`) — nicht Teil des Join-Flows selbst, sondern der Weg, auf dem der Client eines Kontakts überhaupt erfährt, dass jemand zu einer Org gehört, bevor irgendein Invite im Spiel ist:

| Op | Transport | doc_id | Variablen | Zweck |
|---|---|---|---|---|
| `WorkPublicContactInfoQuery` | www | `29154186964216430` (in 2.27.2.2 unverändert; Response-Root `xwa_whatsapp_for_work_public_work_contact_info`, Enum-Literale `WORK`/`NOT_WORK`/`UNAVAILABLE`, found) | `lids` (Liste) | Work/Business-Account-Status pro Kontakt, gebatcht (`CoalescingBatcher`, debounced, max. 100 Keys/Runde) |
| `WorkPublicOrgInfoQuery` | www | `28899689926378846` (in 2.27.2.2 unverändert; Response-Root `xwa_whatsapp_for_work_public_org_info`, found) | `ids` (Liste, Org-IDs) | öffentliche Org-Info (`id`, `name`, 2 weitere opake String-Felder — `inferred`: Logo/Domain) für Orgs, denen ein Kontakt angehört |

---

## 3. End-to-End-Join-Flow

**Inferred**-Reihenfolge, zusammengesetzt aus den State-Objekt-Feldnamen von `OrgJoinViewModel` (keine einzelne verfolgte Call-Sequenz deckt dies End-to-End ab):

### 3.1 Einstieg

Der Invite kommt als Link-Token an, entweder über Referrer/Deep-Link (`OrgInviteReferrerOpener`, Literal `org_invite_token_from_referrer` → wird zu `link_token`) oder direkt geöffnet (`OrgInviteLandingActivity`, mit Fehlerzuständen `org_invite_landing_failure` / `org_invite_landing_already_in_org`).

**Geändert in 2.27.2.2 (found):** `OrgInviteReferrerOpener` ist nicht mehr vorhanden (bereits in 2.26.47.6 durch `OrgInviteEntry` ersetzt). `OrgInviteEntry` trägt eine Host-Allowlist `whatsapp.com` / `www.whatsapp.com` und liest `link_token`; das Literal `org_invite_token_from_referrer` überlebt in obfuskierten Klassen (z. B. `X/1Ml`). `OrgInviteLandingActivity` erhielt einen dritten Fehlerzustand `org_invite_landing_username_on_phone`. Sowohl `OrgInviteLandingActivity` als auch `OrgJoinActivity` sind `exported="false"`. Der Deep-Link-Sweep des Research archive listet `whatsapp://org` und `https://www.whatsapp.com/org/` als Org-Invite-Link-Routen (`OrgInviteLinkDeepLink`; Gate `unknown`, Pfad/Token-Encoding nach dem Präfix nicht verfolgt).

### 3.2 Vorschau

`OrgInvitePreview(link_token)` liefert genug, um `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description` zu befüllen, bevor sich der Nutzer auf irgendetwas festlegt.

### 3.3 Prüfung des Anzeigenamens

`OrgJoinActivity`/`OrgJoinViewModel` erfasst `display_name` (+ optional `display_last_name`) und eine Teamauswahl (`team`/`team_options`/`selected_team`). `OrgCheckDisplayName(display_name)` ist das Policy-/Verfügbarkeits-Gate; bei Ablehnung setzt die verschachtelte Continuation `OrgJoinViewModel$checkName$2` `name_refusal` und/oder `last_name_refused` unabhängig voneinander — Vorname und Nachname können jeweils eigenständig abgelehnt werden.

### 3.4 E-Mail-Eligibilität und OTP

`OrgCheckEmailEligibility(link_token, email)` prüft, ob eine gegebene E-Mail für diesen spezifischen Invite verwendet werden darf. `OrgSendEmailCode(email)` (mex) sendet dann den OTP; nachdem der Nutzer ihn eingegeben hat, verifiziert `OrgVerifyEmailCode(email, code)` (mex) ihn. Die Verifizierung kann `username_pending_email` / `rejoin_after_username` / `username_screen_open` zutage bringen — der Join kann hinter dem Setup des eigenen Usernames des Hauptaccounts gegatet sein, eine Abhängigkeit vom System aus `WA_USERNAME.md`, das sonst mit Orgs nichts zu tun hat.

### 3.5 Join

`OrgJoin(link_token, email, org_display_name, member_tag, org_display_last_name)` ist die finale Einreichung. Bei Erfolg wird `joined=true` gesetzt und die Org-Felder (`org_id`, `org_name`, `org_member_count`, `org_icon_*`, `org_description`) werden im lokalen State befüllt.

### 3.6 Nach dem Join

`OrgDirectory(org_id, relationship="CONTACT", first, after)` holt das Mitgliederverzeichnis; `OrgMemberSearch(query, org_id, first, after)` durchsucht es. `OrgLeaveMutation(org_id)` verlässt die Org, zu jedem Zeitpunkt nach dem Beitritt.

**Geändert in 2.27.2.2 (found):** `OrgDirectory` sendet nur `org_id` + `relationship`; `OrgMemberSearch` ist aus dem Op-Katalog verschwunden; `OrgGet(org_id)` und `OrgList()` aktualisieren die Org bzw. die Org-Liste. Der Client persistiert Orgs und Mitglieder lokal (found, String-Literale): Tabellen `wa_orgs` (`org_id`, `name`, `member_count`, `description`, `icon_handle`, `icon_full_url`, `icon_thumb_url`, `cover_photo_handle`, `cover_photo_url`, `org_updated_ts_usec`) und `wa_org_contacts` (`org_id`, `jid`), geschrieben von `OrgRepository` / `OrgMemberSyncRepository`, mit `OrgMemberResyncWorker` (Keys `org_id`, `min_member_ts_usec`, `fetch_org_list`; gibt nach 5 Versuchen auf). Beide Klassen existieren auch in der 2.26.45.10-Name-Map; das Schema ist im `Etc/app-data-root/db-wa.md` des Research archive dokumentiert. Dass die Mitgliedersuche aus dem lokalen Store bedient wird, ist **inferred** (keine Netzwerk-Call-Site gefunden), nicht verfolgt.

```
[Invite link / referrer]
  │ OrgInviteReferrerOpener: org_invite_token_from_referrer -> link_token
  │ (or OrgInviteLandingActivity: org_invite_landing_failure / _already_in_org)
  ▼
[OrgInvitePreview(link_token)]
  │  org_name, org_member_count, org_icon_*, org_description
  ▼
[OrgJoinActivity / OrgJoinViewModel]
  │  org_join_offline, step, team/team_options/selected_team, display_name, display_last_name
  ▼
[OrgCheckDisplayName(display_name)]
  │  -> name_refusal / last_name_refused on rejection
  ▼
[OrgCheckEmailEligibility(link_token, email)]
  ▼
[OrgSendEmailCode(email)]           -- mex, OTP send
  ▼
[user enters code]
  ▼
[OrgVerifyEmailCode(email, code)]   -- mex, OTP verify
  │  -> username_pending_email / rejoin_after_username / username_screen_open
  ▼
[OrgJoin(link_token, email, org_display_name, member_tag, org_display_last_name)]
  │  -> joined=true, org_id/org_name/org_member_count/org_icon_*/org_description populated
  ▼
[OrgDirectory(org_id, relationship="CONTACT", first, after)]   -- 2.27.2.2: no first/after
[OrgMemberSearch(query, org_id, first, after)]                  -- 2.26.45.10 only; removed in 2.27.2.2
[OrgLeaveMutation(org_id)]
```

---

## 4. Wichtige Abgrenzungen — nicht verwechseln

Drei voneinander unabhängige "Account-Struktur"-Konzepte existieren in/um diesen Client. Sie teilen sich keinen Code, kein Proto, keinen doc_id-Namensraum.

| | Org Accounts (dieser Report) | Managed Account (`WA_MANAGED_ACCOUNT.md`) | Business API Delegation (BSP/Cloud API) |
|---|---|---|---|
| Entitäts-Identität | `org_id`, eigenes Verzeichnis | `ManagedAccountConnection`, verschlüsselt über `connectionLid`/`connectionPnJid` | Verified-Name-Zertifikatsfelder (`host_storage`/`actual_actors`), keine neue Entitäts-ID |
| Beziehung | freiwilliger Beitritt via Invite-Link, N Mitglieder pro Org | ein Sponsor ↔ ein Dependent, ein Supervision-Link | eine Business-Nummer, betrieben von Meta/einem Provider über die Cloud API |
| Onboarding | Invite-Link + E-Mail-OTP + Verfügbarkeitsprüfung des Anzeigenamens | Deep-Link + vom Sponsor initiierte Verknüpfung (`ManagedAccountInitiateLinkingQuery` etc.) | serverseitiges Provisioning auf Metas Business-Plattform; für diesen Client unsichtbar, abgesehen von resultierenden Markern |
| Code-Standort | `com.whatsapp.orgs.*` | `com.whatsapp.managedaccount.*` / `pma.*` / `pmta.*` | kein dediziertes Package; signalisiert über `w:biz`-Zertifikatsfelder und Multi-Device-Accounttyp `HOSTED` |
| Transport | `whatsapp-android-www` GraphQL + `whatsapp-android-mex` (OTP) | nur `whatsapp-android-mex` | `w:biz`-Stanza-Felder, überhaupt kein Join-/Invite-Protokoll |
| Verlassen/Entkoppeln | `OrgLeaveMutation(org_id)` | `ManagedAccountRevokeLinkingMutation` | nicht anwendbar — kein Join/Leave pro Account; die Nummer selbst wird serverseitig provisioniert/deprovisioniert |
| Verzeichniskonzept | ja — `OrgDirectory`/`OrgMemberSearch`, relationship-gescoped | nein | nein |

Keines der drei ist eine Umbenennung oder Weiterentwicklung eines anderen: ein Org-Account hat keine Supervision-Semantik (keinen Alters-/Graduation-State, keine Sponsor-PIN) und keine Business-Zertifikats-Semantik (kein `host_storage`/`actual_actors`, keine Issuer-Prefix-Prüfung); es ist ein schlichtes, freiwilliges Mitgliedschaft-mit-Verzeichnis-Modell, aufgesetzt auf einen bereits registrierten WhatsApp-Account. Die produktbezogene Schlussfolgerung ("WhatsApps eigenes Organizations-Feature für Unternehmen/Institutionen") ist **inferred**, allein aus der Feldform (`org_id` + Mitgliederverzeichnis + Verfügbarkeitsprüfung des Anzeigenamens + E-Mail-Domain-Verifizierung) — es wurde kein Marketing- oder In-Client-Text gelesen, der das Feature benennt.

---

## 5. Fehlerfälle

Aus den Call-Sites dieses Builds konnte keine Fehlercode-Tabelle erstellt werden — für keine der 9 Ops wurden in diesem Durchgang response-seitige Literale (Success-/Failure-Feldnamen, numerische Fehlercodes) gefunden. **2.27.2.2 (found):** Response-Root-Literal `xwa_org_check_display_name` für `OrgCheckDisplayName`; die Log-Strings von `GraphQlOrgApi` nennen `checkEmailEligibility refused`, `joinOrg refused` und `leaveOrg rejected: status=<..> reason=<..>`, d. h. der Client parst eine Ablehnung und ein Status+Reason-Paar (deren Wertemengen sind `unknown`). Weiterhin keine numerischen Fehlercodes. Die einzigen gelesenen Ablehnungssignale sind die beiden booleschen State-Felder in `OrgJoinViewModel$checkName$2`:

| Symptom | Ursache | Evidenz |
|---|---|---|
| Anzeigename abgelehnt | `OrgCheckDisplayName`-Policy-/Verfügbarkeits-Fehlschlag | `name_refusal` gesetzt (found, State-Feld) |
| Nachname unabhängig vom Vornamen abgelehnt | gleiche Prüfung, nachname-spezifischer Branch | `last_name_refused` gesetzt (found, State-Feld) |
| Join blockiert bis zum Username-Setup | `OrgVerifyEmailCode`-Erfolg gatet auf dem eigenen Username-State des Accounts | `username_pending_email`/`rejoin_after_username`/`username_screen_open` (found, State-Felder; genaue Serverbedingung `unknown`) |
| Invite geöffnet, während bereits Mitglied | Landing-Page-Shortcircuit | `org_invite_landing_already_in_org` (found, String-Literal) |
| Invite-Link ungültig/abgelaufen | generischer Landing-Fehlschlag | `org_invite_landing_failure` (found, String-Literal; kein eigener Teil-Grund gefunden) |

---

## 6. Baileys/velowa-Implementierungshinweise

Alle 9 Ops (10 in 2.27.2.2) sind Standard-persisted-doc_id-GraphQL/MEX-Calls auf denselben `whatsapp-android-www`/`whatsapp-android-mex`-Namespaces, die velowa für andere Features (Username, Gruppen) bereits implementiert — kein neuartiger Transport, keine native, orgs-spezifische Krypto-Schicht gefunden.

| Wire-ready | Nicht wire-ready |
|---|---|
| Alle Op-Namen + doc_ids + Variablen-Keys (Abschnitt 2; für den aktuellen Build die 2.27.2.2-Spalte nutzen) — genug, um einen Request zu formen | Response-Feldnamen sind für jede Op außer den vier, die explizit in den `OrgJoinViewModel`-State gelesen werden (Abschnitt 1), unknown; ein Client muss alle Responses bis zu einer Live-Capture-Bestätigung als opakes JSON behandeln |
| `link_token`-Propagationspfad (Referrer → Vorschau → Join) | Exakte Step-Gatierung — ob der Server die Reihenfolge aus Abschnitt 3 erzwingt, oder ob z. B. `OrgCheckDisplayName`/`OrgCheckEmailEligibility` übersprungen werden können — ist `inferred`, nicht bestätigt |
| `OrgDirectory`-Paginierungsform (`first`/`after`, Standard-Cursor-Pattern) in 2.26.45.10; **2.27.2.2: `OrgDirectory` hat kein `first`/`after`, `OrgMemberSearch` ist entfernt** | `relationship`-Enum: nur `"CONTACT"` ist bestätigt; andere mögliche Werte sind `unknown`, ein Client sollte also nicht annehmen, dass dies der einzig gültige Filter ist |
| `OrgLeaveMutation(org_id)` — Single-Field-Mutation, trivial zu implementieren | `OrgList`-Response-Form (2.27.2.2: Variablen sind eine leere Map, found) |
| `WorkPublicContactInfoQuery`/`WorkPublicOrgInfoQuery` für read-only "ist dieser Kontakt in einer Org"-Lookups, unabhängig vom Join-Flow | Invite-Link-URL-/Deep-Link-Format: Host-Allowlist und Präfix `https://www.whatsapp.com/org/` bekannt (2.27.2.2, Abschnitt 3.1); Pfad und Token-Encoding nicht erfasst |

Eine velowa-Implementierung, die diesen Flow umsetzt, sollte erwarten, Response-Formen empirisch gegen einen Live-Account zu entdecken — derselbe Caveat, der bereits in anderen `inferred`-Transport-Reports dieses Repos getragen wird (z. B. `WA_USERNAME.md`).

---

## 7. Unknowns

| Thema | Grund |
|---|---|
| `OrgList`s Variablen | in 2.27.2.2 aufgelöst: keine (leere Variablen-Map an der Call-Site, found); 2.26.45.10 hatte kein Call-Site-Lesen |
| `relationship`-Enum-Werte außer `"CONTACT"` | nur ein Ordinal→String-Mapping beobachtet (Ordinal 0 → `"CONTACT"`); andere Branches in diesem Durchgang nicht abgedeckt |
| Response-Feldformen für alle Ops | nur die Roots `xwa_org_check_display_name` und die beiden `WorkPublic*`-Roots sind bekannt (2.27.2.2); alles jenseits der `OrgJoinViewModel`-State-Felder ist opak |
| `link_token`-Lebensdauer/Einmal-Semantik | nicht verfolgt; Einmaligkeit nur aus der Namenskonvention angenommen |
| Serverseitige Erzwingung der Schrittfolge aus Abschnitt 3 | aus der State-Feldform zusammengesetzt, nicht aus einer verfolgten sequenziellen Call-Chain — ein Client könnte Schritte umordnen oder überspringen können; ungetestet |
| `member_tag`/`team`-Wertemengen | Felder existieren (`team_options`, `member_tag`), aber keine enumerierten Werte gefunden |
| Invite-Link-URL-Format | Präfix `https://www.whatsapp.com/org/` / `whatsapp://org` aus dem Research archive (2.27.2.2); Pfad und Token-Encoding nicht erfasst |
| `OrgMemberSearch`-Ersatz | Op in 2.26.47.6 entfernt; Suche im lokalen Store nur inferred |

---

## 8. Evidenz

Statische Analyse von WhatsApp Android 2.26.45.10 Smali, alle Literale und Variablen-Keys gelesen als `const-string` unmittelbar vor ihrem `GraphQlCallInput`/`LX/0jN`-Setter-Call. Kein Traffic wurde abgefangen; alle Transport-/Response-Form-Aussagen sind `inferred`. Quelle: `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali`, `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali`, `com/whatsapp/orgs/ui/join/OrgJoinActivity.smali`, `OrgJoinViewModel.smali`, `OrgJoinViewModel$checkName$2.smali`, `com/whatsapp/orgs/ui/invite/OrgInviteReferrerOpener.smali`, `com/whatsapp/orgs/ui/invite/OrgInviteLandingActivity.smali`, `com/whatsapp/work/publicidentity/graphql/MexWorkIdentityTransport.smali`.

**2.27.2.2 Re-Verifikation (2026-12-31):** doc_ids und Präsenz aus `Querys/www/research/2.27.2.2/whatsapp-android-www_client_persist_ids.json` und `Querys/mex/research/2.27.2.2/whatsapp-android-mex_client_persist_ids.json` (Research archive), Op-Namen/Variablen-Keys/Tabellen neu gelesen aus dem 2.27.2.2-Consumer-Smali (`GraphQlOrgApi`, `OrgEmailCodeClient`, `OrgInviteEntry`, `OrgInviteLandingActivity`, `OrgJoinActivity`, `OrgJoinViewModel`, `OrgRepository`, `OrgMemberSyncRepository`, `OrgMemberResyncWorker`, `work/interop/publicidentity/graphql/MexWorkIdentityTransport`) und den Op-Namen von `GraphQlOrgApi` in Business 2.27.2.2. In 2.27.2.2 nicht neu geprüft: Server-Semantik von `OrgCheckDisplayName`/`OrgCheckEmailEligibility`, `member_tag`-/`team`-Wertemengen, Business-`OrgEmailCodeClient`, die Vergleichsspalten in Abschnitt 4. Nur statische Analyse, nichts live getestet.
