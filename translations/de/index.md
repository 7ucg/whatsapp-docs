<!-- src-sha1: d4fa0213e5fe9e344fa5319eb75f8e8d1db3b6df -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Reverse-engineerte Dokumentation der **WhatsApp Android**-Internals. Statische Analyse der APK, keine Traffic-Interception.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    WFAC-Lifecycle, BizIntegrityQuery, Suspicious Marking, Spam-Signale, Prävention.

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

    Report-Typen, SMAX spam_list Stanza, 97 spam_flow-Werte, Reporting-Tokens, Block-Flow.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore-Attestation, Play Integrity, WASafe, Telemetrie-Flags, was gesendet wird.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    QR- und Pair-Code-Flows, ADV Signed Identity, Device-Liste, Unlink.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Username-Operationen, Username-Key, LID-Relation, w:mex doc_ids.

    `APK 2.26.41.6`

-   :material-lock-check: **[Account Security](WA_ACCOUNT_SECURITY.md)**

    ---

    Passwort-Login (#PWD_WA Envelope), PIN, Recovery-E-Mail, Passkeys, Trusted Devices, native OPAQUE.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Registration](WA_REGISTRATION.md)**

    ---

    Android-Telefonnummer-Registrierung über die /v2/*-HTTPS-API: 2.27.2.2-Endpoint-Tabelle, OTP-Methoden und -Auswahl, Request-/Response-Felder je Endpoint, 46 Fehlergründe, Wait-Felder, Geräteprüfungen, Key-Bundle, Push-Zustellung und mex-doc_ids.

    `APK 2.27.2.2`

-   :material-sync: **[App-State Sync](WA_APPSTATE_SYNC.md)**

    ---

    syncd-Collections, Patches und Snapshots, MACs und LTHash, Key-Sharing, 96 Sync-Actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise Transport](WA_NOISE_TRANSPORT.md)**

    ---

    chatd über TCP, Noise-XX-Handshake, ClientPayload, binäre Node-Kodierung, Reconnect-Backoff, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Tigon Transport](WA_TIGON_TRANSPORT.md)**

    ---

    Meta-Tigon-HTTP/MNS-Stack und DistribGW-Gateway in WhatsApp: Klassenfamilien, TigonHttpClientConfig, neuer DGWTigonService und libdgw-tigon-service.so, Tigon-Noise-Kanal, OHTTP-Relays, libtigon-ue-reporter, Routing vs. chatd.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Push Notifications and Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    FCM- und Meta-FBNS-Push-Registrierung, Token- und Payload-Key-Handling, die urn:xmpp:whatsapp:push-Config-IQs, eingehende Push-Typen, per Push zugestelltes Registrierungs-OTP und die Entfernung von Amazon ADM in 2.27.2.2.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Call Signaling](WA_CALL_SIGNALING.md)**

    ---

    Call-Stanzas, Offer und Call-Key, Rekey, Relay- und Media-Pfad, Gruppenanrufe, Links, Call-Log.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Media Upload](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, Upload- und Download-URLs, HKDF-Media-Keys, AES-CBC + HMAC, Resume und Retry, Result-Codes, native Hardening.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    USync-Stanza, 4 Modi, 10 Kontexte, 30 Sync-Typen, Kontakt- und Device-Sync, LID-Mapping.

    `APK 2.26.41.6`

-   :material-account-group: **[Group History](WA_GROUP_HISTORY.md)**

    ---

    History-Bundle für neue Mitglieder, History-Sync von Companion-Devices, Addressing-Modi, Limits.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Broadcast Lists](WA_BROADCAST_LISTS.md)**

    ---

    w:b List-IQs, Fan-out, Monatsquote, Spam-Warning-Bans, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM Analytics](WA_WAM_ANALYTICS.md)**

    ---

    WAM-Event-Modell, 4 Channels, w:stats-Upload, Private Stats, Daily Events, Buffer-Format.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Flag-Tabellen (21.424 IDs), MobileConfig, Props-Sync, Storage, Overrides, Flag-Katalog.

    `APK 2.26.41.6`

-   :material-database: **[Local Storage](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db und wa.db, Key-Tabellen, Prefs, Caches, Backups, Logout-Wipe-Pfade.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[WhatsApp App Data Root](WA_APP_DATA_ROOT.md)**

    ---

    Datei-für-Datei-Karte des privaten App-Datenverzeichnisses: Multi-Account-Layout, shared_prefs-Familien, alle 19 Datenbanken, files/, cache/ und kleine Verzeichnisse mit Writer, Lifecycle und Sensitivität, nur Struktur.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Local Storage: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Vollständiger shared_prefs-Katalog: Factory-Mechanismus, Dateien nach Bereich mit Owner/Herkunft, Key-Familien und Typen, Credential-Prefs (nur Namen), KI-ToS-Flags und Drift von 2.26.34.4 bis 2.27.2.2.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Local Storage: Caches and Telemetry](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    On-Device-Caches (QPL-Traces, VoIP-Metriken, Tigon/watls/Bloks/Flows, Media, WebView) und Falco/Lacrima-Telemetrie-Stores: Orte, Formate, Retention und lokale Datenklassen, nur statisch.

    `APK 2.27.2.2`

-   :material-import: **[Android Session Import](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    keystore.xml-Noise-Key-Speicherung und PBKDF2+AES-OFB-Decrypt, axolotl.db-Feld-Mapping auf einen Primary-Device-Auth-State und Re-Verifikation der Klassen-IDs in 2.27.2.2.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Message Secrets](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, HKDF Use-Case-Keys, verschlüsselte Reactions, Polls und Events, Stanza-Extensions.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Crypto Constructions Catalog](WA_CRYPTO_SCHEMES.md)**

    ---

    Katalog der dokumentierten WhatsApp-Krypto-Konstruktionen (#PWD_WA:11, Message-Secret-HKDF, Media-Keys, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, Call-Keys, crypt15) mit KDF-/Cipher-Parametern, wa-decrypt-Coverage und Evidence-Tiers.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Chat-Interop mit Drittanbietern (deaktiviert): w:interop IQs, InteropMessage, JID-Domains, Consent.

    `APK 2.26.41.6`

-   :material-shield-off: **[Censorship Circumvention](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, Psiphon-SOCKS-Tunnel, Unblocking-Push, Registration-Relay, was fehlt.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Server-Driven UI](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native Flows und WhatsApp Flows, Payload-Formate, Actions, Security.

    `APK 2.26.41.6`

-   :material-account-off: **[Account-less Surface](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Pre-Registration-Screens, Deep Links, Hosts, Identifier, 97 exportierte Komponenten.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Deep Links and Intents](WA_DEEP_LINKS.md)**

    ---

    DeepLinkActivity-Alias, Parser und Dispatcher, Schemes und Hosts für Consumer und Business, Reject-Reason-Gates, Bugbash- und Override-abprops-Links sowie die Intent-Actions exportierter Komponenten.

    `APK 2.27.2.2`

-   :material-web: **[In-App Browser Scripts](WA_IN_APP_BROWSER.md)**

    ---

    Die 16 iabjs_*-Skripte, die in den In-App-WebView von WhatsApp injiziert werden: die Nonce-geschützte einheitliche JS-Bridge, Login/Payment/OTP-Autofill-Hooks, Telemetrie, native Injector-Klassen, Sicherheitseigenschaften und offene Fragen.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Payments](WA_PAYMENTS.md)**

    ---

    Payment-Message-Typen, India-UPI/NPCI-CL-Credential-Layer, GraphQL-doc_ids, Decline-/Error-Handling.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Payments: UPI, NPCI OTP Rules and Common Library](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    NPCI-Common-Library-Asset-Set (Version-Templates, Validierung, CL-Fehlercodes, credType-Werte), Credential-/Challenge-Blockformate und das 7-Regel-OTP-Auto-Read-Regelwerk mit beiden CL-Generationen, 2.26.34.4 bis 2.27.2.2.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Managed Account](WA_MANAGED_ACCOUNT.md)**

    ---

    Elterliche Aufsicht (Sponsor/Dependent), abgegrenzt von BSP-/Cloud-API-Business-Delegation.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[View-Once](WA_VIEW_ONCE.md)**

    ---

    Proto-Markierung, FLAG_SECURE-Enforcement, lokaler Deletion-Job, der Unavailable-Error-Fall.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Client Mod Detection](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Mod-/Tamper-Detection-Surface, die generische ACRA-Mod-Probe, WaEnhancer-Angriffsfläche.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Code Transparency](WA_CODE_TRANSPARENCY.md)**

    ---

    APK-Code-Transparency-JWTs (RS256, Meta-Zertifikat, Digest-Manifeste pro Version) plus der separate libtransparency.so-Ed25519-Artifact-Verifier: Schemas, Profile, Keys nach ID, Result-Codes.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[APK Signing and Release Channel](WA_APK_SIGNING.md)**

    ---

    APK-Signaturschemata v1-v3.1, Ein-Signer-Lineage WhatsApp LLC/Brian Acton mit öffentlichen Fingerprints, Google-Play-Source-Stamp, Consumer/Business-Parität, Beta-Release-Channel-Konstanten und die Mechanik des 47-Tage-Build-Expiry.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Third-Party Clients and Mods](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    Vergleicht zapo-js (Protokoll-Client), WAEnhancer (Xposed-Hook-Modul) und FaWhatsApp (GB-Family-Repack): was jeder ändert, was die Stock-2.27.2.2-Erkennung beobachtet und was unbekannt bleibt.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Channels & Newsletters](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Channel-JID/Follow-Flow, Admin-Invites, Newsletter-Message-Typen, das xmlns=newsletter IQ-Protokoll.

    `APK 2.26.41.6`

-   :material-poll: **[Polls](WA_POLLS.md)**

    ---

    Poll-Message-Versionsgeschichte (v2-v6), Vote-Privacy-Modell, Result-Snapshots, Option-Hashing.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Stickers](WA_STICKERS.md)**

    ---

    Sticker-/Lottie-/Pack-Message-Typen, Third-Party-Pack-Intent & Content-Provider-Contract.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Events](WA_EVENTS.md)**

    ---

    Kalender-artige Events, verschlüsselte RSVP-Antworten, Lifecycle, Visibility-Modell.

    `APK 2.26.41.6`

-   :material-link-variant: **[Call Links](WA_CALL_LINKS.md)**

    ---

    Guest-Call-Links, link_query/link_join-Handshake, Waiting Room, Guest-JID-Allocation, Relay-/Key-Handoff.

    `APK 2.26.41.6`

-   :material-account-group: **[Groups & Communities](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Gruppen- vs. Community-Struktur, `w:g2`/`w:gp2`, vollständiger Gruppen+Community-MEX-Op-Katalog, Invites, Admin-Settings, Community-Join-Approval.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Org Accounts](WA_ORG_ACCOUNTS.md)**

    ---

    Org-Account-Entity-Modell, Invite-Link- + E-Mail-OTP-Join-Flow, `GraphQlOrgApi`/`OrgEmailCodeClient`-Ops, Abgrenzung von Managed Account und Business-API-Delegation.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse AI Agent](WA_HATCH_MUSE.md)**

    ---

    Attestierter Noise-Gateway-VM-Transport, native Carrier- + SEV-SNP-Attestation, Agent-Browser-noVNC-Stream, Workspace, Vesta OPAQUE-Identity/PIN-Recovery, Paid Tier, Reachability-Verdict.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Business App](WA_BUSINESS_APP.md)**

    ---

    Struktureller Diff der Business-APK vs. Consumer-WhatsApp — exklusive Package-Roots, der React-Native-Stack, Native-Lib-Diff, GraphQL-/MEX-doc_id-Asymmetrie.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Teen Accounts](WA_TEEN_ACCOUNTS.md)**

    ---

    Eltern-/Guardian-Sponsor-Review-Flow für den Account eines Minderjährigen, Navigationsmodell, Age-Verification-Gate, Approve-/Decline-/Cannot-Review-Ausgänge.

    `APK 2.26.45.10`

-   :material-numeric: **[Binary Node Encoding](WA_BINARY_NODE_ENCODING.md)**

    ---

    Binary-XMPP-Stanza-Codec unterhalb des Transports: Frame-Flags, Tag-Byte-Tabelle, Node-Layout, String-Kompression, JID-Kodierung, Token-Dictionary v3.

    `APK 2.26.36.1 (re-verifiziert 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanzas](WA_XML_STANZAS.md)**

    ---

    Web-Smax-RPC-IQ-Korpus, Server-Push-Stanza-Dispatch, Android-`xmlns`-Namespace-Katalog, `<call>`-VoIP-Protokoll, SyncD, Companion-Pairing.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[XMPP Namespaces (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Vollständiger Katalog der Android-xmlns/IQ-Namespaces nach Feature gruppiert, mit Richtung, Verben, Attributen, Notification-Tokens, Versions-Deltas bis 2.27.2.2 (29 Consumer, 30 Business mit Präfix) und Evidence-Tiers.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Message-Stanza-Attribut- und Child-Node-Katalog, `biz`/`meta`/`bot`/`hsm`/`reporting`-Nodes, 34-Handler-Dispatch-Inventar, Baileys-Caller-Misuse-Tabelle.

    `APK 2.26.35.8 (re-verifiziert bis 2.26.47.6)`

-   :material-bug-outline: **[Beta, Debug & Dev Features](WA_DEV_BETA_FEATURES.md)**

    ---

    Jedes Beta-, Debug-, Entwickler-, interne und noch nicht aktivierte Feature in den Consumer- und Business-Builds: was es tut, was es gatet (AB-Props, Prefs, Intents, Build-Flags), sein ausgeliefertes Default sowie die Beta-Channel-/Expiry-Mechanik.

    `APK 2.27.2.2`

-   :material-code-braces: **[Protobuf Schema Recovery](WA_PROTO_SCHEMA.md)**

    ---

    Wie das Protobuf-Schema aus protobuf-lite-RawMessageInfo rekonstruiert wird (2.27.2.2: 1102 Consumer- / 971 Business-Messages), namensunabhängiger Diff gegen 2.26.49.6, Deltas nach Thema, name_map-Nutzung, downloadbare .proto-Dateien.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Wire Message Catalog](WA_MESSAGE_CATALOG.md)**

    ---

    Generierter Index der 114 katalogisierten Wire-Messages: Message-Feldnummern und Proto-Typen aus dem 2.27.2.2-Proto neu gelesen, Key-Felder, Gruppe, Evidence-Tier, Usage-Counts, Doc-Links, 8 nicht katalogisierte Felder.

    `APK 2.27.2.2`

-   :material-source-branch: **[Version-to-Version Changes](WA_VERSION_CHANGES.md)**

    ---

    Change-Log der App pro Build von 2.26.41.6 über 2.26.45.10 bis 2.27.2.2: Packages, Features, Proto-Deltas, doc_id-Änderungen, Native Libs, Signing- und Beta-Channel-Fakten, korrigierte Aussagen.

    `APK 2.27.2.2`

-   :material-graphql: **[GraphQL/Mex Query ID Reference](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Jede bekannte `doc_id` über die 6 First-Party-Query-ID-Systeme (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), plus die Android-vs-Web-ID-Divergenz.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Native Libraries Reference](WA_NATIVE_LIBS.md)**

    ---

    Alle 89 native `.so`-Libraries: Größe, Exports, Herkunft, Decompilation-Coverage, inferred/found Zweck — jede mit downloadbarem rekonstruiertem Source-`.zip`.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[RE Methodology & Tools](WA_RE_METHODOLOGY.md)**

    ---

    Die Static-Analysis-Pipeline hinter jedem Report: geräte-freie Superpack-Native-Library-Extraction, Obfuscated-Name-Recovery, Protobuf-Schema-Rekonstruktion, Bulk-Native-Decompilation.

    `APK 2.27.2.2`

</div>

!!! info "Coming soon"
    Weitere Reports folgen in Kürze: neue Themen und Updates für jede neue APK-Version.

## Contribute

Einen Fehler gefunden, einen Wunsch für ein Feature, oder ein Thema, das noch kein Report abdeckt? Ein Issue öffnen — das ist der schnellste Weg.

[:material-bug: Report an error](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Suggest a feature](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Request a topic](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Links

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## How to read the reports

!!! success "found"
    Direkt im dekompilierten APK-Code gelesen.

!!! warning "inferred"
    Aus Code-Kontext oder Namensgebung abgeleitet. Nicht zur Laufzeit bestätigt.

!!! failure "(2.26.26.4, not re-verified)"
    Aus einer älteren APK übernommen. Als möglicherweise veraltet behandeln.

Jeder Report endet mit einer **Changes vs 2.26.26.4**-Tabelle. Obfuscated Class-Namen (z. B. `C51530MtC`) ändern sich mit jedem Build.

## Scope

- Ban-System: WFAC-Lifecycle, GraphQL BizIntegrityQuery, Trust-Tiers
- Suspicious Marking: wann, warum, Signale, Prävention
- Report-System: SMAX-Stanzas, spam_list, Report-Typen
- XMPP-Details: Stanza-Strukturen, binäres Token-Dictionary
- Client-seitige Signale: dhash, Message-Velocity, Broadcast-Limits, WaFA
- Reporting, Client Integrity, Linked-Device Pairing, Usernames
</content>
</invoke>
