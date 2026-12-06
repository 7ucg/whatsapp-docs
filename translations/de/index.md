<!-- src-sha1: 20250c1263de832f47645a977c376c68b42a0615 -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Reverse-engineerte Dokumentation der **WhatsApp-Android**-Interna. Statische Analyse der APK, kein Abfangen von Traffic.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    WFAC-Lebenszyklus, BizIntegrityQuery, Suspicious-Markierung, Spam-Signale, Prävention.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Anti-Spam-Attestation-Tokens, NctSalt-Sync, Stanzas, Proto-Felder, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    Bot-JIDs, Proto-Felder, Request/Response-Protokoll, warum Baileys scheitert.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reporting](WA_REPORTING.md)**

    ---

    Report-Typen, SMAX-spam_list-Stanza, 97 spam_flow-Werte, Reporting-Tokens, Block-Flow.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore-Attestation, Play Integrity, WASafe, Telemetrie-Flags, was gesendet wird.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    QR- und Pair-Code-Flows, ADV-signierte Identität, Geräteliste, Unlink.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Username-Operationen, Username-Key, LID-Bezug, w:mex-doc_ids.

    `APK 2.26.41.6`

-   :material-lock-check: **[Kontosicherheit](WA_ACCOUNT_SECURITY.md)**

    ---

    Passwort-Login (#PWD_WA-Envelope), PIN, Recovery-E-Mail, Passkeys, vertrauenswürdige Geräte, natives OPAQUE.

    `APK 2.26.41.6`

-   :material-sync: **[App-State-Sync](WA_APPSTATE_SYNC.md)**

    ---

    syncd-Collections, Patches und Snapshots, MACs und LTHash, Key-Sharing, 96 Sync-Actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise-Transport](WA_NOISE_TRANSPORT.md)**

    ---

    chatd über TCP, Noise-XX-Handshake, ClientPayload, Binary-Node-Encoding, Reconnect-Backoff, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Anruf-Signalisierung](WA_CALL_SIGNALING.md)**

    ---

    Call-Stanzas, Offer und Call-Key, Rekey, Relay und Medienpfad, Gruppenanrufe, Links, Anrufliste.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Medien-Upload](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, Upload- und Download-URLs, HKDF-Medienschlüssel, AES-CBC + HMAC, Resume und Retry, Ergebniscodes, natives Hardening.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

    ---

    USync-Stanza, 4 Modi, 10 Kontexte, 30 Sync-Typen, Kontakt- und Geräteabgleich, LID-Mapping.

    `APK 2.26.41.6`

-   :material-account-group: **[Gruppen-Historie](WA_GROUP_HISTORY.md)**

    ---

    History-Bundle für neue Mitglieder, History-Sync der Companion-Geräte, Adressierungsmodi, Limits.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Broadcast-Listen](WA_BROADCAST_LISTS.md)**

    ---

    w:b-Listen-IQs, Fan-out, monatliches Kontingent, Spam-Warn-Sperren, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM-Analytics](WA_WAM_ANALYTICS.md)**

    ---

    WAM-Eventmodell, 4 Kanäle, w:stats-Upload, private Statistiken, tägliche Events, Buffer-Format.

    `APK 2.26.41.6`

-   :material-flag: **[AB-Props](WA_AB_PROPS.md)**

    ---

    Flag-Tabellen (21.424 IDs), MobileConfig, Props-Sync, Speicherung, Overrides, Flag-Katalog.

    `APK 2.26.41.6`

-   :material-database: **[Lokaler Speicher](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db und wa.db, wichtige Tabellen, Prefs, Caches, Backups, Löschpfade beim Logout.

    `APK 2.26.41.6`

-   :material-key-chain-variant: **[Nachrichten-Secrets](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, HKDF-Use-Case-Schlüssel, verschlüsselte Reaktionen, Umfragen und Events, Stanza-Erweiterungen.

    `APK 2.26.41.6`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Chat-Interop mit Drittanbietern (abgeschaltet): w:interop-IQs, InteropMessage, JID-Domains, Einwilligung.

    `APK 2.26.41.6`

-   :material-shield-off: **[Zensurumgehung](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp-Proxy, Psiphon-SOCKS-Tunnel, Unblocking-Push, Registrierungs-Relay, was fehlt.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Server-gesteuerte UI](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, Native Flows und WhatsApp Flows, Payload-Formate, Aktionen, Sicherheit.

    `APK 2.26.41.6`

-   :material-account-off: **[Oberfläche ohne Konto](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Bildschirme vor der Registrierung, Deep-Links, Hosts, Kennungen, 97 exportierte Komponenten.

    `APK 2.26.41.6`

-   :material-credit-card-outline: **[Zahlungen](WA_PAYMENTS.md)**

    ---

    Zahlungsnachrichtentypen, UPI/NPCI-CL-Credential-Schicht (Indien), GraphQL-doc_ids, Ablehnungen/Fehler.

    `APK 2.26.41.6`

-   :material-account-child-outline: **[Verwaltetes Konto](WA_MANAGED_ACCOUNT.md)**

    ---

    Elterliche Aufsicht (Sponsor/Dependent), abgegrenzt von BSP/Cloud-API-Business-Delegation.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[View-Once](WA_VIEW_ONCE.md)**

    ---

    Proto-Markierung, FLAG_SECURE-Durchsetzung, lokaler Löschjob, der unavailable-Fehlerfall.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Client-Mod-Erkennung](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Mod-/Tamper-Erkennungsfläche, generische ACRA-Mod-Sonde, WaEnhancer-Angriffsfläche.

    `APK 2.26.41.6`

-   :material-bullhorn-variant-outline: **[Channels & Newsletter](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Channel-JID/Follow-Flow, Admin-Einladungen, Newsletter-Nachrichtentypen, das xmlns=newsletter-IQ-Protokoll.

    `APK 2.26.41.6`

-   :material-poll: **[Umfragen](WA_POLLS.md)**

    ---

    Versionshistorie der Umfrage-Nachrichten (v2-v6), Abstimmungs-Privacy-Modell, Ergebnis-Snapshots, Options-Hashing.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Sticker](WA_STICKERS.md)**

    ---

    Sticker-/Lottie-/Paket-Nachrichtentypen, Intent- und Content-Provider-Vertrag für Drittanbieter-Pakete.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Events](WA_EVENTS.md)**

    ---

    Kalender-artige Events, verschlüsselte RSVP-Antworten, Lebenszyklus, Sichtbarkeitsmodell.

    `APK 2.26.41.6`

-   :material-link-variant: **[Anruf-Links](WA_CALL_LINKS.md)**

    ---

    Gast-Anruf-Links, link_query/link_join-Handshake, Warteraum, Gast-JID-Zuteilung, Relay-/Schlüssel-Übergabe.

    `APK 2.26.41.6`

-   :material-account-group: **[Gruppen & Communities](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Gruppen- vs. Community-Struktur, `w:g2`/`w:gp2`, vollständiger Group+Community-MEX-Op-Katalog, Einladungen, Admin-Einstellungen, Community-Join-Approval.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Org-Accounts](WA_ORG_ACCOUNTS.md)**

    ---

    Org-Account-Entitätsmodell, Invite-Link- + E-Mail-OTP-Join-Flow, `GraphQlOrgApi`/`OrgEmailCodeClient`-Ops, Abgrenzung von Managed Account und Business-API-Delegation.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse-KI-Agent](WA_HATCH_MUSE.md)**

    ---

    Attestiertes Noise-Gateway-VM-Transport, native Carrier- + SEV-SNP-Attestation, Agent-Browser-noVNC-Stream, Workspace, Vesta-OPAQUE-Identität/PIN-Recovery, Paid-Tier, Reachability-Verdict.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Business-App](WA_BUSINESS_APP.md)**

    ---

    Struktureller Diff der Business-APK vs. Consumer-WhatsApp — exklusive Package-Roots, der React-Native-Stack, Native-Lib-Diff, GraphQL/MEX-doc_id-Asymmetrie.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Teenager-Accounts](WA_TEEN_ACCOUNTS.md)**

    ---

    Eltern/Sponsor-Review-Flow für das Konto eines Minderjährigen, Navigationsmodell, Age-Verification-Gate, Approve/Decline/Cannot-Review-Outcomes.

    `APK 2.26.45.10`

-   :material-binary: **[Binary Node Encoding](WA_BINARY_NODE_ENCODING.md)**

    ---

    Binär-XMPP-Stanza-Codec unterhalb des Transports: Frame-Flags, Tag-Byte-Tabelle, Node-Layout, String-Kompression, JID-Encoding, Token-Dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanzas](WA_XML_STANZAS.md)**

    ---

    Web-Smax-RPC-IQ-Korpus, Server-Push-Stanza-Dispatch, Android-`xmlns`-Namespace-Katalog, `<call>`-VoIP-Protokoll, SyncD, Companion-Pairing.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Katalog der Message-Stanza-Attribute und Child-Nodes, `biz`/`meta`/`bot`/`hsm`/`reporting`-Nodes, 34-Handler-Dispatch-Inventar, Baileys-Caller-Misuse-Tabelle.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

</div>

!!! info "Bald mehr"
    Bald kommen weitere Reports: neue Themen und Aktualisierungen für jede neue APK-Version.

## Mitwirken

Fehler entdeckt, ein Feature gewünscht oder ein Thema, das noch kein Report abdeckt? Erstelle ein Issue — das ist der schnellste Weg.

[:material-bug: Fehler melden](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Feature vorschlagen](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Thema anfragen](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Links

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## So werden die Reports gelesen

!!! success "found"
    Direkt im dekompilierten APK-Code gelesen.

!!! warning "inferred"
    Aus Code-Kontext oder Benennung abgeleitet. Nicht zur Laufzeit bestätigt.

!!! failure "(2.26.26.4, not re-verified)"
    Aus einer älteren APK übernommen. Kann veraltet sein.

Jeder Report endet mit einer Tabelle **Changes vs 2.26.26.4**. Obfuskierte Klassennamen (z. B. `C51530MtC`) ändern sich mit jedem Build.

## Umfang

- Ban System: WFAC-Lebenszyklus, GraphQL BizIntegrityQuery, Trust-Tiers
- Suspicious-Markierung: wann, warum, Signale, Prävention
- Report-System: SMAX-Stanzas, spam_list, Report-Typen
- XMPP-Details: Stanza-Strukturen, binäres Token-Wörterbuch
- Client-seitige Signale: dhash, Message Velocity, Broadcast-Limits, WaFA
- Reporting, Client Integrity, Linked-Device Pairing, Usernames
