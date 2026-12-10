# whatsapp-docs

Reverse-engineered documentation of WhatsApp Android internals: 43 reports covering the protocol, crypto, GraphQL/Mex query surface, native libraries, and the methodology/tooling behind all of it.
All findings are based on static analysis of the WhatsApp Android APK (apktool smali/resource decode, targeted JADX/Kotlin decompilation of individual classes, bulk native-library decompilation) — never live traffic interception.

> More reports are coming soon: new topics and updates for every new APK version.

## Contents

- [Links](#links)
- [Languages](#languages)
- [Evidence tiers](#evidence-tiers)
- [Reports](#reports)
- [Scope](#scope)
- [Notes](#notes)
- [License](#license)

## Links

- Website: https://docs.baron0.com
- GitHub: https://github.com/7ucg
- Repository: https://github.com/7ucg/whatsapp-docs
- velowa: https://github.com/7ucg/velowa — WhatsApp Web multi-device library (TypeScript + Rust/WASM), the active client project behind these docs
- Discord: https://discord.gg/R77JyK2Fu6
- Telegram: https://t.me/wegschleifen
- [Changelog](./CHANGELOG.md)

## Languages

English is the original. Full translations: Deutsch, Español, Português (BR), Русский, العربية, Türkçe, available on https://docs.baron0.com (language switcher in the header) and in [`translations/`](./translations). Translated files carry the SHA-1 of their English source; the site build warns when a translation is outdated.

## Evidence tiers

Every report marks its claims with one of these tiers — look for the words in backticks inline (e.g. "`found` in `C39321ha`"):

| Tier | Meaning |
|------|---------|
| `found` | Read directly from the APK (decompiled code, a first-party asset, an ELF export/string) — the strongest static tier. |
| `tested` | Verified by actually running something (a decoder, a decrypt, an emulated extraction) against real data, still offline. |
| `inferred` | A reasonable reading of `found`/`tested` evidence (e.g. a purpose guessed from a name, dependencies and strings) — not a direct read. |
| `unknown` | Explicitly not resolved. Recorded as unknown rather than guessed at or silently omitted. |

A tier is never upgraded without new evidence, and `inferred` is never presented as `found`. All analysis in this repo is static — no traffic interception, no live server calls — so nothing here is ever marked beyond `tested`.

## Reports

| Report | Version | Description |
|--------|---------|-------------|
| [WA Ban System](./WA_BAN_SYSTEM_DEEP_EN.md) | 2.26.41.6 | Full ban lifecycle, WFAC, suspicious marking, GraphQL protocol, spam signals, prevention |
| [WA TCToken & CSToken](./WA_TCTOKEN_CSTOKEN.md) | 2.26.41.6 | TCToken and CSToken internals, NctSalt sync, proto fields, Baileys implementation |
| [WA Meta AI](./WA_META_AI.md) | 2.26.41.6 | Meta AI JIDs, proto fields, request/response protocol, why Baileys fails, fix |
| [WA Reporting](./WA_REPORTING.md) | 2.26.41.6 | Report types, SMAX `spam_list`, spam_flow entry points, reporting tokens, block, server errors |
| [WA Client Integrity](./WA_CLIENT_INTEGRITY.md) | 2.26.41.6 | Keystore attestation, Play Integrity, WASafe, root/emulator telemetry, what the client sends |
| [WA Linked-Device Pairing](./WA_LINKED_DEVICE_PAIRING.md) | 2.26.41.6 | QR and pair-code flows, pair-device / pair-success, ADV signed identity, device list, unlink |
| [WA Username](./WA_USERNAME.md) | 2.26.41.6 | Username check/set/delete, username key, LID, w:mex operations and doc_ids, phone-number-sharing audience controls (2.26.45.10) |
| [WA Account Security](./WA_ACCOUNT_SECURITY.md) | 2.26.41.6 | Password login (#PWD_WA envelope), PIN, recovery email, passkeys, trusted devices, native OPAQUE |
| [WA App-State Sync](./WA_APPSTATE_SYNC.md) | 2.26.41.6 | syncd collections, patches/snapshots, MACs and LTHash, key sharing, 96 sync actions |
| [WA Noise Transport](./WA_NOISE_TRANSPORT.md) | 2.26.41.6 | chatd over TCP, Noise XX handshake, ClientPayload, binary node encoding, reconnect, Tigon |
| [WA Call Signaling](./WA_CALL_SIGNALING.md) | 2.26.41.6 | call stanzas, offer and call key, rekey, relay and media path, group calls, links, call log |
| [WA Media Upload](./WA_MEDIA_UPLOAD.md) | 2.26.41.6 | media_conn, upload/download URLs, HKDF media keys, AES-CBC + HMAC, resume/retry, result codes, native hardening |
| [WA USync](./WA_USYNC.md) | 2.26.41.6 | usync, contact and device sync, 4 modes, 10 contexts, 30 sync types, LID mapping |
| [WA Group History](./WA_GROUP_HISTORY.md) | 2.26.41.6 | sending recent group history to new members, history sync of companion devices, addressing modes |
| [WA Broadcast Lists](./WA_BROADCAST_LISTS.md) | 2.26.41.6 | w:b list IQs, fan-out, monthly quota, spam-warning bans, status@broadcast |
| [WA WAM Analytics](./WA_WAM_ANALYTICS.md) | 2.26.41.6 | WAM event model, 4 channels, w:stats upload, private stats, daily events, on-device buffer format |
| [WA AB Props](./WA_AB_PROPS.md) | 2.26.41.6 | flag tables (21,424 ids), MobileConfig, props sync, storage, overrides, flag catalog |
| [WA Local Storage](./WA_LOCAL_STORAGE.md) | 2.26.41.6 | msgstore.db and wa.db, key tables, prefs, caches, backups, logout wipe paths |
| [WA Message Secrets](./WA_MESSAGE_SECRETS.md) | 2.26.41.6 | messageSecret, HKDF use-case keys, encrypted reactions, polls and events, message stanza extensions |
| [WA Interop](./WA_INTEROP.md) | 2.26.41.6 | third-party chat interop (gated off): w:interop IQs, InteropMessage, JID domains, consent |
| [WA Censorship Circumvention](./WA_CENSORSHIP_CIRCUMVENTION.md) | 2.26.41.6 | WhatsApp Proxy, Psiphon SOCKS tunnel, unblocking push, registration relay, what is absent |
| [WA Server-Driven UI](./WA_SERVER_DRIVEN_UI.md) | 2.26.41.6 | Phoenix, Bloks, native flows and WhatsApp Flows, payload formats, actions, security |
| [WA Account-less Surface](./WA_ACCOUNT_LESS_SURFACE.md) | 2.26.41.6 | pre-registration screens, deep links, hosts, identifiers, 97 exported components |
| [WA Payments](./WA_PAYMENTS.md) | 2.26.41.6 | payment message types, India UPI/NPCI CL credential layer, GraphQL doc_ids, decline/error handling |
| [WA Managed Account](./WA_MANAGED_ACCOUNT.md) | 2.26.41.6 | parental supervision (sponsor/dependent), distinct from BSP/Cloud-API business delegation |
| [WA View-Once](./WA_VIEW_ONCE.md) | 2.26.41.6 | proto marking, FLAG_SECURE enforcement, local deletion job, the unavailable error case |
| [WA Client Mod Detection](./WA_CLIENT_MOD_DETECTION.md) | 2.26.41.6 | mod/tamper detection surface, the generic ACRA mod probe, WaEnhancer attack surface |
| [WA Channels & Newsletters](./WA_CHANNELS_NEWSLETTERS.md) | 2.26.41.6 | channel JID/follow flow, admin invites, newsletter message types, the xmlns=newsletter IQ protocol |
| [WA Polls](./WA_POLLS.md) | 2.26.41.6 | poll message version history (v2-v6), vote privacy model, result snapshots, option hashing |
| [WA Stickers](./WA_STICKERS.md) | 2.26.41.6 | sticker/lottie/pack message types, third-party pack intent & content-provider contract |
| [WA Events](./WA_EVENTS.md) | 2.26.41.6 | calendar-style events, encrypted RSVP responses, lifecycle, visibility model |
| [WA Call Links](./WA_CALL_LINKS.md) | 2.26.41.6 | guest call links, link_query/link_join handshake, waiting room, guest JID allocation, relay/key handoff |
| [WA Groups & Communities](./WA_GROUPS_AND_COMMUNITIES.md) | 2.26.41.6 | parent/linked/default sub-groups, addressing, w:g2/w:gp2, group+community MEX ops, invites, admin settings, community join approval |
| [WA Hatch/Muse AI Agent](./WA_HATCH_MUSE.md) | 2.26.41.6 | attested Noise-gateway VM transport, native carrier + SEV-SNP attestation, agent-browser noVNC stream, workspace (spaces, feed, goals, ideas, approvals, connectors), Vesta OPAQUE identity/PIN recovery, paid tier, reachability verdict |
| [WA Org Accounts](./WA_ORG_ACCOUNTS.md) | 2.26.45.10 | org_id/member directory membership model, invite-link + email-OTP join flow, `GraphQlOrgApi`/`OrgEmailCodeClient` ops, distinction from Managed Account and Business API delegation |
| [WA Teen Accounts](./WA_TEEN_ACCOUNTS.md) | 2.26.45.10 | `vpc/sponsor` parental review (approve/decline/cannot-review), sponsor age-verification gate, `account_deletion_time_ms` countdown, distinction from Managed Account |
| [WA Business App](./WA_BUSINESS_APP.md) | 2.26.45.7 (Business) / 2.26.45.10 (consumer) | `com.whatsapp.w4b` vs consumer APK diff: 45 Business-only package roots, exclusive React Native + Fresco stack, `facebook-schema` GraphQL asymmetry (215 ops), permission diff, distinction from Business API/Cloud API and Managed Account |
| [WA XML Stanzas](./WA_XML_STANZAS.md) | WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8 (namespaces re-verified through 2.26.41.6) | Web Smax RPC IQ corpus, Web server-push stanza dispatch, Android `xmlns` namespace catalog, Android `<call>` VoIP stanza protocol, SyncD, companion pairing, cross-platform namespace deltas |
| [WA Message Stanza Extensions](./WA_MESSAGE_STANZA_EXTENSIONS.md) | 2.26.35.8 (vocabulary re-verified through 2.26.45.10 / WA Business 2.26.45.7 / 2.26.47.6) | Message-stanza top-level attribute and child-node catalog, `biz`/`meta`/`bot`/`hsm`/`reporting` nodes, 34-handler static dispatch-map inventory, `deprecated_lid_session` removal, Baileys implementation and caller-misuse table |
| [WA Binary Node Encoding](./WA_BINARY_NODE_ENCODING.md) | 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6) | Binary-XMPP stanza codec below the transport: frame flags byte, tag-byte table, node layout, string compression ladder, JID encoding, token dictionary v3, obfuscated class map across three builds, Cobalt (Web) vs Android discrepancies |
| [WA GraphQL/Mex Query ID Reference](./WA_GRAPHQL_MEX_IDS.md) | 2.26.49.6 | Every known `doc_id` across the 6 first-party query-ID systems (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`), Android-vs-Web ID divergence |
| [WA Native Libraries Reference](./WA_NATIVE_LIBS.md) | 2.26.49.6 | All 79 native `.so` libraries: size, exports, provenance, decompilation coverage, inferred/found purpose, downloadable reconstructed source per library |
| [WA RE Methodology & Tools](./WA_RE_METHODOLOGY.md) | 2.26.49.6 | The static-analysis pipeline behind every report: Superpack native-library extraction (device-free emulation, 84/84 byte-exact), obfuscated-name recovery, protobuf schema reconstruction, bulk native decompilation, binary config/crypto decoding |

## Scope

- **Transport & wire protocol** — Noise XX handshake, binary XMPP/node encoding, XML stanza and namespace catalogs, message stanza extensions, app-state sync, USync
- **Identity, security & trust** — ban system (WFAC lifecycle, trust tiers), reporting, client integrity/attestation (Play Integrity, WASafe), linked-device pairing, account security (password/PIN/passkeys/OPAQUE), usernames, client mod detection
- **Messaging features** — message secrets, polls, stickers, events, view-once, broadcast lists, group history, channels & newsletters, call signaling & call links
- **Groups, communities & accounts** — groups and communities (addressing, membership, join approval), org accounts, managed/teen accounts, business app
- **Payments & commerce** — payment message types, India UPI/NPCI credential layer
- **Meta AI & bots** — Meta AI JIDs and protocol, Hatch/Muse AI agent, Private Search
- **Media & storage** — media upload/download, local storage (msgstore.db, wa.db), WAM analytics, AB Props/feature flags
- **Infrastructure & access** — censorship circumvention, server-driven UI (Bloks/Flows), account-less surface, interop
- **Reference & methodology** — every known GraphQL/Mex `doc_id`, all 79 native `.so` libraries with downloadable reconstructed source, and the static-analysis pipeline/tooling behind all of it

## Notes

- All analysis is static — no traffic interception (see [Evidence tiers](#evidence-tiers))
- Obfuscated class names (e.g. `C39833Hhl`) reflect JADX output and churn between APK versions — don't reuse a name across reports without re-checking it
- Server-side ML logic is inferred from client-collected metrics
- Each report's header states the exact APK version(s) it was verified against; a report not yet re-verified on the latest version still stands until contradicted

## License

Copyright (c) 2026 Baron ([github.com/7ucg](https://github.com/7ucg)).

- **Content** (every report, this README, the changelog, translations) — [CC BY 4.0](./LICENSE-CONTENT.md): share and adapt freely, but credit Baron and link back to this repository.
- **Code** (`build.py`, `build.sh`, `site-extra/`) — [MIT](./LICENSE): keep the copyright notice.

Copying or adapting anything from this repository, in part or in full, requires attribution to Baron ([github.com/7ucg](https://github.com/7ucg)) and a link back to [this repository](https://github.com/7ucg/whatsapp-docs).
