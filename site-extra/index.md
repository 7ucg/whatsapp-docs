---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

Reverse-engineered documentation of **WhatsApp Android** internals. Static analysis of the APK, no traffic interception.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    WFAC lifecycle, BizIntegrityQuery, suspicious marking, spam signals, prevention.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Anti-spam attestation tokens, NctSalt sync, stanzas, proto fields, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    Bot JIDs, proto fields, request/response protocol, why Baileys fails.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reporting](WA_REPORTING.md)**

    ---

    Report types, SMAX spam_list stanza, 97 spam_flow values, reporting tokens, block flow.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore attestation, Play Integrity, WASafe, telemetry flags, what is sent.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    QR and pair-code flows, ADV signed identity, device list, unlink.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Username operations, username key, LID relation, w:mex doc_ids.

    `APK 2.26.41.6`

-   :material-lock-check: **[Account Security](WA_ACCOUNT_SECURITY.md)**

    ---

    Password login (#PWD_WA envelope), PIN, recovery email, passkeys, trusted devices, native OPAQUE.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Registration](WA_REGISTRATION.md)**

    ---

    Android phone-number registration over the /v2/* HTTPS API: 2.27.2.2 endpoint table, OTP methods and selection, request/response fields per endpoint, 46 error reasons, wait fields, device checks, key bundle, push delivery and mex doc_ids.

    `APK 2.27.2.2`

-   :material-sync: **[App-State Sync](WA_APPSTATE_SYNC.md)**

    ---

    syncd collections, patches and snapshots, MACs and LTHash, key sharing, 96 sync actions.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise Transport](WA_NOISE_TRANSPORT.md)**

    ---

    chatd over TCP, Noise XX handshake, ClientPayload, binary node encoding, reconnect backoff, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Tigon Transport](WA_TIGON_TRANSPORT.md)**

    ---

    Meta Tigon HTTP/MNS stack and DistribGW gateway in WhatsApp: class families, TigonHttpClientConfig, new DGWTigonService and libdgw-tigon-service.so, Tigon Noise channel, OHTTP relays, libtigon-ue-reporter, routing vs chatd.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Push Notifications and Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    FCM and Meta FBNS push registration, token and payload-key handling, the urn:xmpp:whatsapp:push config IQs, incoming push types, push-delivered registration OTP, and the removal of Amazon ADM in 2.27.2.2.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Call Signaling](WA_CALL_SIGNALING.md)**

    ---

    Call stanzas, offer and call key, rekey, relay and media path, group calls, links, call log.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Media Upload](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, upload and download URLs, HKDF media keys, AES-CBC + HMAC, resume and retry, result codes, native hardening.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    USync stanza, 4 modes, 10 contexts, 30 sync types, contact and device sync, LID mapping.

    `APK 2.26.41.6`

-   :material-account-group: **[Group History](WA_GROUP_HISTORY.md)**

    ---

    History bundle for new members, history sync of companion devices, addressing modes, limits.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Broadcast Lists](WA_BROADCAST_LISTS.md)**

    ---

    w:b list IQs, fan-out, monthly quota, spam-warning bans, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM Analytics](WA_WAM_ANALYTICS.md)**

    ---

    WAM event model, 4 channels, w:stats upload, private stats, daily events, buffer format.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Flag tables (21,424 ids), MobileConfig, props sync, storage, overrides, flag catalog.

    `APK 2.26.41.6`

-   :material-database: **[Local Storage](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db and wa.db, key tables, prefs, caches, backups, logout wipe paths.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[WhatsApp App Data Root](WA_APP_DATA_ROOT.md)**

    ---

    File-by-file map of the app private data directory: multi-account layout, shared_prefs families, all 19 databases, files/, cache/ and small dirs with writer, lifecycle and sensitivity, structure only.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Local Storage: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Full shared_prefs catalog: factory mechanism, files by area with owner/origin, key families and types, credential prefs (names only), AI ToS flags, and 2.26.34.4 to 2.27.2.2 drift.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Local Storage: Caches and Telemetry](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    On-device caches (QPL traces, VoIP metrics, Tigon/watls/Bloks/Flows, media, WebView) and Falco/Lacrima telemetry stores: locations, formats, retention and local data classes, static only.

    `APK 2.27.2.2`

-   :material-import: **[Android Session Import](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    keystore.xml Noise-key storage and PBKDF2+AES-OFB decrypt, axolotl.db field mapping to a primary-device auth state, and 2.27.2.2 class-id re-verification.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Message Secrets](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, HKDF use-case keys, encrypted reactions, polls and events, stanza extensions.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Crypto Constructions Catalog](WA_CRYPTO_SCHEMES.md)**

    ---

    Catalog of WhatsApp's documented crypto constructions (#PWD_WA:11, message-secret HKDF, media keys, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, call keys, crypt15) with KDF/cipher parameters, wa-decrypt coverage and evidence tiers.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Third-party chat interop (gated off): w:interop IQs, InteropMessage, JID domains, consent.

    `APK 2.26.41.6`

-   :material-shield-off: **[Censorship Circumvention](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, Psiphon SOCKS tunnel, unblocking push, registration relay, what is absent.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Server-Driven UI](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows and WhatsApp Flows, payload formats, actions, security.

    `APK 2.26.41.6`

-   :material-account-off: **[Account-less Surface](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Pre-registration screens, deep links, hosts, identifiers, 97 exported components.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Deep Links and Intents](WA_DEEP_LINKS.md)**

    ---

    DeepLinkActivity alias, parser and dispatcher, schemes and hosts for consumer and Business, reject-reason gates, bugbash and override-abprops links, and the intent actions of exported components.

    `APK 2.27.2.2`

-   :material-web: **[In-App Browser Scripts](WA_IN_APP_BROWSER.md)**

    ---

    The 16 iabjs_* scripts injected into WhatsApp's in-app WebView: the nonce-guarded unified JS bridge, login/payment/OTP autofill hooks, telemetry, native injector classes, security properties and open questions.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Payments](WA_PAYMENTS.md)**

    ---

    Payment message types, India UPI/NPCI CL credential layer, GraphQL doc_ids, decline/error handling.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Payments: UPI, NPCI OTP Rules and Common Library](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    NPCI Common Library asset set (version templates, validation, CL error codes, credType values), credential/challenge block formats, and the 7-rule OTP auto-read ruleset with both CL generations, 2.26.34.4 to 2.27.2.2.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Managed Account](WA_MANAGED_ACCOUNT.md)**

    ---

    Parental supervision (sponsor/dependent), distinct from BSP/Cloud-API business delegation.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[View-Once](WA_VIEW_ONCE.md)**

    ---

    Proto marking, FLAG_SECURE enforcement, local deletion job, the unavailable error case.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[Client Mod Detection](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Mod/tamper detection surface, the generic ACRA mod probe, WaEnhancer attack surface.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Code Transparency](WA_CODE_TRANSPARENCY.md)**

    ---

    APK code-transparency JWTs (RS256, Meta cert, per-version digest manifests) plus the separate libtransparency.so Ed25519 artifact verifier: schemas, profiles, keys by id, result codes.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[APK Signing and Release Channel](WA_APK_SIGNING.md)**

    ---

    APK signature schemes v1-v3.1, one-signer WhatsApp LLC/Brian Acton lineage with public fingerprints, Google Play source stamp, consumer/Business parity, beta release-channel constants and the 47-day compiled build-expiry mechanics.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Third-Party Clients and Mods](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    Compares zapo-js (protocol client), WAEnhancer (Xposed hook module) and FaWhatsApp (GB-family repack): what each changes, what stock 2.27.2.2 detection observes, and what remains unknown.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Channels & Newsletters](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Channel JID/follow flow, admin invites, newsletter message types, the xmlns=newsletter IQ protocol.

    `APK 2.26.41.6`

-   :material-poll: **[Polls](WA_POLLS.md)**

    ---

    Poll message version history (v2-v6), vote privacy model, result snapshots, option hashing.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Stickers](WA_STICKERS.md)**

    ---

    Sticker/lottie/pack message types, third-party pack intent & content-provider contract.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Events](WA_EVENTS.md)**

    ---

    Calendar-style events, encrypted RSVP responses, lifecycle, visibility model.

    `APK 2.26.41.6`

-   :material-link-variant: **[Call Links](WA_CALL_LINKS.md)**

    ---

    Guest call links, link_query/link_join handshake, waiting room, guest JID allocation, relay/key handoff.

    `APK 2.26.41.6`

-   :material-account-group: **[Groups & Communities](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Group vs. community structure, `w:g2`/`w:gp2`, full group+community MEX op catalog, invites, admin settings, community join approval.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Org Accounts](WA_ORG_ACCOUNTS.md)**

    ---

    Org-account entity model, invite-link + email-OTP join flow, `GraphQlOrgApi`/`OrgEmailCodeClient` ops, distinction from Managed Account and Business API delegation.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse AI Agent](WA_HATCH_MUSE.md)**

    ---

    Attested Noise-gateway VM transport, native carrier + SEV-SNP attestation, agent-browser noVNC stream, workspace, Vesta OPAQUE identity/PIN recovery, paid tier, reachability verdict.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Business App](WA_BUSINESS_APP.md)**

    ---

    Structural diff of the Business APK vs. consumer WhatsApp — exclusive package roots, the React Native stack, native-lib diff, GraphQL/MEX doc_id asymmetry.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Teen Accounts](WA_TEEN_ACCOUNTS.md)**

    ---

    Parent/guardian sponsor-review flow for a minor's account, navigation model, age-verification gate, approve/decline/cannot-review outcomes.

    `APK 2.26.45.10`

-   :material-numeric: **[Binary Node Encoding](WA_BINARY_NODE_ENCODING.md)**

    ---

    Binary-XMPP stanza codec below the transport: frame flags, tag-byte table, node layout, string compression, JID encoding, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanzas](WA_XML_STANZAS.md)**

    ---

    Web Smax RPC IQ corpus, server-push stanza dispatch, Android `xmlns` namespace catalog, `<call>` VoIP protocol, SyncD, companion pairing.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[XMPP Namespaces (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Complete catalog of Android xmlns/IQ namespaces grouped by feature, with direction, verbs, attributes, notification tokens, version deltas to 2.27.2.2 (29 consumer, 30 Business prefixed) and evidence tiers.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Message-stanza attribute and child-node catalog, `biz`/`meta`/`bot`/`hsm`/`reporting` nodes, 34-handler dispatch inventory, Baileys caller-misuse table.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-bug-outline: **[Beta, Debug & Dev Features](WA_DEV_BETA_FEATURES.md)**

    ---

    Every beta, debug, developer, internal and not-yet-enabled feature in the consumer and Business builds: what it does, what gates it (AB props, prefs, intents, build flags), its shipped default, and the beta channel/expiry mechanics.

    `APK 2.27.2.2`

-   :material-code-braces: **[Protobuf Schema Recovery](WA_PROTO_SCHEMA.md)**

    ---

    How the protobuf schema is rebuilt from protobuf-lite RawMessageInfo (2.27.2.2: 1102 consumer / 971 Business messages), name-independent diff vs 2.26.49.6, deltas by topic, name_map use, downloadable .proto files.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Wire Message Catalog](WA_MESSAGE_CATALOG.md)**

    ---

    Generated index of the 114 catalogued wire messages: Message field numbers and proto types re-read from the 2.27.2.2 proto, key fields, group, evidence tier, usage counts, doc links, 8 uncatalogued fields.

    `APK 2.27.2.2`

-   :material-source-branch: **[Version-to-Version Changes](WA_VERSION_CHANGES.md)**

    ---

    Per-build change log of the app from 2.26.41.6 via 2.26.45.10 to 2.27.2.2: packages, features, proto deltas, doc_id changes, native libs, signing and beta-channel facts, corrected claims.

    `APK 2.27.2.2`

-   :material-graphql: **[GraphQL/Mex Query ID Reference](WA_GRAPHQL_MEX_IDS.md)**

    ---

    Every known `doc_id` across the 6 first-party query-ID systems (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), plus the Android-vs-Web ID divergence.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Native Libraries Reference](WA_NATIVE_LIBS.md)**

    ---

    All 89 native `.so` libraries: size, exports, provenance, decompilation coverage, inferred/found purpose — each with a downloadable reconstructed-source `.zip`.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[RE Methodology & Tools](WA_RE_METHODOLOGY.md)**

    ---

    The static-analysis pipeline behind every report: device-free Superpack native-library extraction, obfuscated-name recovery, protobuf schema reconstruction, bulk native decompilation.

    `APK 2.27.2.2`

</div>

!!! info "Coming soon"
    More reports are coming soon: new topics and updates for every new APK version.

## Contribute

Spotted a mistake, want a feature, or a topic no report covers yet? Open an issue — it's the fastest way in.

[:material-bug: Report an error](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Suggest a feature](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Request a topic](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Links

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## How to read the reports

!!! success "found"
    Read directly in decompiled APK code.

!!! warning "inferred"
    Derived from code context or naming. Not confirmed at runtime.

!!! failure "(2.26.26.4, not re-verified)"
    Carried over from an older APK. Treat as possibly outdated.

Every report ends with a **Changes vs 2.26.26.4** table. Obfuscated class names (e.g. `C51530MtC`) change with every build.

## Scope

- Ban system: WFAC lifecycle, GraphQL BizIntegrityQuery, trust tiers
- Suspicious marking: when, why, signals, prevention
- Report system: SMAX stanzas, spam_list, report types
- XMPP details: stanza structures, binary token dictionary
- Client-side signals: dhash, message velocity, broadcast limits, WaFA
- Reporting, client integrity, linked-device pairing, usernames
