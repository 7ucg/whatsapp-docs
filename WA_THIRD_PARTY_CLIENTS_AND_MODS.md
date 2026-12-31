# WhatsApp Third-Party Clients and Mods — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Analysis-level comparison of three third-party artifacts that touch WhatsApp without being the stock app — `zapo-js` (from-scratch protocol client), WAEnhancer (`com.wmods.wppenhacer`, Xposed/LSPosed hook module) and FaWhatsApp (`com.fawhatsapp`, GBWhatsApp/YoWhatsApp-family repack) — what each changes or implements, what it exposes to detection, and which stock WhatsApp code (2.27.2.2 consumer and Business) observes or ignores it

---

## 1. Overview

Three structurally different kinds of non-official software are covered. They differ in where they run, which stock layer they replace, and therefore in what the stock client can observe about them.

| Artifact | Kind | Runs as | Stock WhatsApp code present at runtime | Evidence basis |
|----------|------|---------|-----------------------------------------|----------------|
| `zapo-js` (npm) | From-scratch TypeScript implementation of the WhatsApp Web multi-device protocol | Separate process (Node/browser); never executes WhatsApp code | none | third-party documentation snapshot (2026-08-28), not WhatsApp evidence; protocol claims spot-checked against 2.27.2.2 |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | Xposed/LSPosed module | Inside the `com.whatsapp` process | all of it (module hooks it) | on-device artifacts of a modded install (data-root capture 2026-08-28) + absence sweeps on stock builds |
| FaWhatsApp (`com.fawhatsapp`) | Repackaged, rebranded GB-family client APK | Own package, own signature | a modified copy of it (repack) | static analysis of one APK file (named `WhatsApp_2.26.28.78.apk`), single-DEX jadx + apktool resources |

Evidence tiers follow `IMPORTANT.md` of the research archive: `found` (read from code, resources or files), `inferred` (derived from `found`), `unknown`. Nothing here is `tested` on a live server. Everything is static.

Scope boundary: this report compares the three artifacts. Mechanics of the stock detection stack live elsewhere and are linked, not repeated:

| Topic | Report |
|-------|--------|
| `is_whatsapp_plus_user` probe, hook-framework absence sweep, WFAC ban UI, WaEnhancer attack surface | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Keystore attestation, Play Integrity, WASafe, signature self-check, install source, §9 Baileys/protocol clients | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| Chatd Noise handshake, `ClientPayload`, `UserAgent`, ports | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Binary node (stanza) codec | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Primary-side pairing, `DeviceProps`, ADV identity | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| App-state sync channel | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| GraphQL/MEX `doc_id` catalog | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Privacy tokens (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Ban state machine | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| Which on-device files are mod-written, not stock | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2, [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

No existing report covers zapo-js or FaWhatsApp. WAEnhancer is covered only as an attack-surface section (`WA_CLIENT_MOD_DETECTION.md` §5); this report adds the cross-artifact comparison and does not re-derive that section.

### 1.1 Versions and tags

| Item | Version | Note |
|------|---------|------|
| Stock builds checked | 2.27.2.2 consumer (`com.whatsapp`) and Business (`com.whatsapp.w4b`) | absence/presence greps over `smali*`, `assets`, `res`, manifest (§6) |
| Earlier stock evidence | 2.26.49.6, 2.26.41.6 | tagged inline where a claim or class id comes from there |
| zapo-js docs | snapshot 2026-08-28, package version not recorded | `unknown` which upstream version; docs say "1.0, semver" |
| WAEnhancer artifacts | captured on a device running a 34.x-era build (see `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | the mod's own version was not recorded (`unknown`) |
| FaWhatsApp APK | file named `WhatsApp_2.26.28.78.apk`, mod base "GBWhatsApp V34.00" per its own credits asset | file name is the only version marker (`found`); no stock-build equivalence is claimed |

Obfuscated class ids rotate per build. Ids below carry the build they were read in.

---

## 2. Comparison matrix

| Axis | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| Replaces stock code? | entire client; stock APK not involved | no; patches behaviour of stock code at runtime | yes; ships a modified copy under its own package |
| Stock Java/UI layer executes? | no | yes, hooked | yes, modified, plus mod libraries |
| Stock native libs execute? | no | yes (untouched, `inferred`) | yes (bundled), plus its own `libsaleh.so` / `libabu9aleh.so` |
| Process identity | not the app | `com.whatsapp` | `com.fawhatsapp` |
| APK signature | n/a | stock (Play) signature, module is a separate APK | re-signed (different cert, `inferred` from repack) |
| Where logic lives | JS/TS library | Xposed module dex, runtime class resolution | Java mod layers (GB/Yo/Abood/`abu9aleh`) + stripped native libs |
| What it changes | nothing in WhatsApp; re-implements client behaviour | presence, revoke and read-receipt handling, stanza visibility (§4.3) | UI/behaviour features, rebranding, local-only chat editing (§5.3) |
| Local state it adds | pluggable store (SQL, Redis, Mongo, memory) | prefs, two SQLite DBs, stanza log, hook diagnostics in the stock data dir | its own app data dir; not examined |
| Wire protocol | speaks it from scratch (per its docs) | stock client speaks it; mod can alter what is sent (hooked paths) | stock-derived client speaks it |
| Number registration | none (per docs: pre-paired credentials only) | stock | stock-derived |
| Stock client-side detection that can observe it | none (no stock code runs) | generic probes only (§6) | generic probes only, plus package/signature differences (§6) |
| Named-mod detection in stock | none | none | none |

---

## 3. `zapo-js` — independent protocol client

Source: `Etc/zapo-comparison.md` in the research archive, itself a summary of the third-party project's own documentation. The research archive marks it as not reverse-engineering evidence. Every statement below about zapo is "per its own docs" (`inferred` at best regarding WhatsApp; `unknown` regarding how it behaves).

### 3.1 What it is

| Item | Statement (per zapo's own docs) |
|------|----------------------------------|
| Origin | from-scratch TypeScript implementation; explicitly not a wrapper or fork of Baileys |
| Stated source of truth | the deobfuscated WhatsApp Web client; protobuf / app-state / MEX schema artifacts generated by an external spec project |
| Target | high-scale, multi-session bot/automation workloads; claims 1.0 and semver |
| Transport | WebSocket (browser/Node) or raw TCP ("mobile mode") -> Noise `XX`-style handshake (Curve25519, AES-GCM, SHA-256) -> binary stanza codec -> IQ correlation by stanza id -> Signal E2E |
| Identity model | multi-device companion; connects only with already-paired credentials; no new-number registration |
| Addressing | prefers LID over phone-number JID where available |
| Reconnect | left to the caller (same as Baileys) |

### 3.2 Architecture and differences from Baileys

| Aspect | zapo-js | Baileys (for contrast) |
|--------|---------|------------------------|
| Client shape | thin `WaClient` (lifecycle, auth, typed events) + per-domain coordinators (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | flat socket methods on one object |
| Persistence | `createStore({ backends, providers })`; every domain (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`, optional `messages`/`threads`/`contacts`) must be assigned explicitly once any backend exists; optional LRU `cacheLayer`; single writer per `sessionId` | `AuthenticationState` object (`creds` + key store), caller wires `creds.update` |
| Backends | memory, SQLite, PostgreSQL, MySQL, Redis, MongoDB, custom `WaStoreBackend` | file/JSON or custom |
| Session scoping | every store query and the client scoped by explicit `sessionId` (multi-tenant first-class) | single auth state per socket |
| Events | one typed event per concern on the client (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | single `ev` emitter |
| Send API | `client.message.send(to, content)`; content is a discriminated `type` union or raw `Proto.IMessage`; stanza `type`/media-type/`polltype`/`event_type` attributes resolved from the populated proto field | shape-by-key convention |
| Migration | separate `wa-store-migrate` package converts a Baileys `{ creds, keys }` snapshot to a zapo store snapshot; documented as lossless for Signal domains with minor warnings (only latest sender-key state kept; privacy-token timestamps lose sub-second precision) | n/a |
| Number registration | none | supported for mobile-mode forks |

All rows: `unknown` against WhatsApp (they describe a library, not the app). The Baileys-side behaviour of this repo's own fork is covered in `WA_CLIENT_INTEGRITY.md` §9 and `WA_LINKED_DEVICE_PAIRING.md` §10.

### 3.3 Protocol claims checked against stock 2.27.2.2

Only the WhatsApp-protocol facts zapo relays were checked (string/proto presence in the Android build). Presence shows the constant ships, not how it is used on the wire.

| zapo claim | Stock 2.27.2.2 result | Tier | Detail report |
|------------|-----------------------|------|----------------|
| Noise `XX` (Curve25519, AES-GCM, SHA-256) | literal `Noise_XX_25519_AESGCM_SHA256` in 1 smali file (consumer) and 1 in Business (own check) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Binary node codec with token dictionary | codec present: guard string `server to client stanza fragmentation not supported` in `smali/X/15j` (was `X/14Y` in 2.26.49.6); token table not re-diffed | `found` (codec) / `unknown` (table) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| `msg` / `pkmsg` / `skmsg` payload types | `"pkmsg"` in 10 and `"skmsg"` in 6 smali files (research archive count); fanout logic not re-read | `found` (presence) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| `deviceSentMessage` copies to own other devices | field present in the 2.27.2.2 deobfuscated proto (a protobuf field, not a smali string) | `found` | |
| Group `addressing_mode` (PN vs LID) | `"addressing_mode"` in 15 smali files; values sent per group not re-read | `found` (presence) / `unknown` (values) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| App-state is a separate encrypted, MAC'd, LT-hash channel | not re-checked in the zapo pass | `unknown` here; see report | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Media encrypted client-side (AES-CBC + HMAC), uploaded out-of-band | `AES/CBC/PKCS5Padding` in 17 smali files; media key info string `WhatsApp Image Keys` in 1 file; key schedule and HMAC not re-derived | `found` (primitive) / `unknown` (scheme) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| Newer surfaces ride GraphQL-over-IQ (MEX) | `w:mex` literal in 1 smali file; doc_id catalog moved: 19 new ops, 1 removed, 16 rotated doc_ids vs 2.26.49.6 | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| `polltype` / `event_type` stanza attributes | names present in 11 / 29 smali files; mapping logic not re-read | `found` (presence) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| Send taxonomy backing messages (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | all present in the 2.27.2.2 deobfuscated proto; proto diff vs 2.26.49.6: 1046 identical, 37 changed, 16 unmatched classes; whether these eight are among the changed was not checked | `found` (presence) / `unknown` (delta) | |
| `privacyToken` persistence domain | wire name `"privacy_token"` in 11 smali files | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Store layout, migration tool, no registration, reconnect stance | not WhatsApp facts | `unknown` | |

Net: no zapo protocol claim needed correction for 2.27.2.2. This is consistency of a third party's description with constants that ship in the build, not validation of zapo's implementation.

### 3.4 Exposure to detection and WhatsApp-side reaction

| Question | Answer | Tier |
|----------|--------|------|
| Does any stock client-side check run against a zapo session? | No. Attestation, signature, install-source, root/emulator and WASafe code run in the Android app; a protocol client never executes it | `found` (by construction, `WA_CLIENT_INTEGRITY.md` §9) |
| What does the server see that a stock client would send and a protocol client omits? | `keystore_attestation` / `integrity_payload` stanzas and the WASafe token (when the flag-gated paths are on) | `found` (client side of the omission); server reaction `unknown` |
| What is self-declared | `ClientPayload.UserAgent` (platform, version) and `DeviceProps` (`platformType`, version) are client-chosen fields; no client-side secret binds them | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2, [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| How a zapo-paired device appears to the account | as a linked device with its self-declared `companion-props` in the primary's device list | `inferred` (primary-side pairing code accepts any ADV-valid companion; not tested with zapo) |
| Is there a stock code path that names or blocks third-party protocol clients | none found | `found` (absence; no client-name allowlist, `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| Server-side policy on protocol clients | depends on attestation presence, behaviour, account tenure | `unknown` |

---

## 4. WAEnhancer — Xposed/LSPosed hook module

Source: `Protocols/waenhancer-mod/info.md` (data-root capture 2026-08-28, re-verified against 2.26.49.6 and 2.27.2.2 stock builds by absence sweeps). No mod binary or source was analysed.

### 4.1 Mechanism

| Item | Statement | Tier |
|------|-----------|------|
| Delivery | module loaded into the `com.whatsapp` process by an Xposed-style framework; reads/writes the app's own `shared_prefs/`, `databases/`, `files/` | `inferred` (the `StanzaLogger` class resolves to `com.wmods.wppenhacer.xposed.features.others.StanzaLogger`, class name `found`; framework identity `inferred`) |
| Runtime name resolution | "Unobfuscator" resolves the obfuscated WhatsApp classes/methods it needs at runtime and caches the handles | `found` (cache files and keys), mechanism `inferred` |
| Cache invalidation | keyed to `wae_version_name`, so the cache is rebuilt when WhatsApp or the mod updates | `found` (keys) |
| Why it needs the Unobfuscator | stock ids rotate every build; e.g. the sender-key rollback component is `X/Gsl` in 2.26.49.6 and `X/EfQ` in 2.27.2.2, `integrity_payload` sits in `X/KfA` then `X/N4x`, `keystore_attestation` in `X/1mY`+`X/2FB` then `X/2HN`+`X/1o7` while literals stay stable | `found` (rotation observed in stock) |
| Layer touched | Java/UI layer; does not appear to replace native crypto or the chatd Noise transport | `inferred` (cannot be proven from a stock APK) |

### 4.2 On-device footprint (all written by the mod into WhatsApp's data dir)

| Path | Content | Tier |
|------|---------|------|
| `shared_prefs/WaGlobal.xml` | mod settings: `ghostmode` (hide online/typing), `need_restart`, `pending_changes`, `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | resolved-class cache (`wae_version_name`, `loadExpirationClass`, `version`, `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | WhatsApp string-resource ids it looked up (`mystatus`, `messagedeleted`, `online`, `groups`, `lastseensun%s`, ...) | `found` |
| `databases/com_waenhancer_message_history.db` | anti-revoke store: tables `MessageHistory`, `hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | Room-backed variant of the same tables (stock WhatsApp does not use Room for message storage) | `found` |
| `files/wae_stanzas.txt` | plaintext log of stanzas the client sends/receives, written by `StanzaLogger.logStanza(...)`; contains message metadata and content, not reproduced here | `found` |
| `devtrace_logs/*.jsonl` | 21 JSON-line events, all `eventType:"hook_config_loaded"`, payload `{hookCount, packageName}` | `found` (shape); "hook-framework diagnostics" `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`, `primcomp_enabled`) | not attributable: the experiment has stock code (`X/EfQ` consumer, `X/DtA` Business, 2.27.2.2) but neither the file name nor the keys occur as literals in stock; mod-set vs stock-written unproven | `unknown` (link to `X/EfQ` `inferred`) |

Stock cross-check, 2.27.2.2 consumer and Business: none of `wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `hide_seen_messages`, `wae_version_name`, `loadExpirationClass`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache` occurs in smali, assets, res, manifest, `unknown/` or the 89 extracted libs (research archive). Own re-check on this report: `wppenhacer` and `waenhancer` return 0 files in both consumer and Business trees (`found`, absence). Near-miss strings that are stock and unrelated: `DirectMessageHistoryAggregator`, `FMessageHistorySyncNotification`, `deprecatedMessageHistoryBundle_`, `wae_commerce_merge` (`X/JRB`, a commerce flag).

### 4.3 What it changes (by feature, descriptive)

| Feature | Behavioural change | Evidence | Tier |
|---------|--------------------|----------|------|
| Ghost mode | suppresses online/typing presence (setting `ghostmode`) | pref key | `found` (setting), hook target `unknown` |
| Anti-revoke | keeps a local copy of messages so "delete for everyone" can still be shown | `MessageHistory` tables | `found` (store), interception point `unknown` |
| Anti-read-receipt | tracks messages whose read receipt is withheld (`hide_seen_messages`) | table name | `found` (store), receipt hook `unknown` |
| Stanza visibility | taps the client's own send/receive path after E2E decryption and writes plaintext stanzas to a file | `StanzaLogger`, `wae_stanzas.txt` | `found` |
| Status/media download and other features | listed by the research archive note as part of the module's feature set | research archive description only | `inferred` |

The stanza tap sits inside the already-decrypted client. It does not attack Signal or Noise.

### 4.4 Detection exposure and WhatsApp-side reaction

| Question | Answer | Tier |
|----------|--------|------|
| Named detection of WAEnhancer in stock | none; no mod-package or file literal in stock | `found` (absence) |
| Hook-framework detection (`Xposed`, `de.robv`, `LSPosed`, `Frida`, `Substrate`, `TracerPid`, Magisk/Zygisk) in smali | none; only unrelated hits (`Exposed Dropdown Menu`, `isExposedToListExperiments`, `wam_username_exposed`, a TLD regex containing `frida`) | `found` (absence); see [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| Native-side detection | `libwasafe.so` `WASafeSignalsPrepare` now runs 10 checks (system properties, a value blocklist, 3 file probes; hit codes `0x564d01`..`0x564d0a`), strings decoded at runtime and undecoded; the 63 changed libs were searched for mod identifiers only | `found` (wiring) / `unknown` (what is probed) |
| Generic signal that could fire | `is_whatsapp_plus_user` fires only if `org.acra.ACRA` is on the classpath; whether WAEnhancer ships it | `unknown` |
| Integrity stack the module would trip | WAFFLE/WASafe token, `keystore_attestation`, `integrity_payload`: genuine-device/genuine-app proofs validated server-side; relevant to an app running under a framework, not named for it | `found` (code), relevance `inferred` |
| Server-side distinguishability of a hooked client | not observable statically | `unknown` |

---

## 5. FaWhatsApp — GB-family repack (`com.fawhatsapp`)

Source: `Etc/fawhatsapp-fake-chat-mod.md` (static analysis of one APK file: apktool 3.0.2 resources, jadx 1.5.6 on single DEX files only; no execution). The APK is not in the project's research archive and was not re-opened for this report.

### 5.1 Artifact

| Field | Value | Tier |
|-------|-------|------|
| File | `WhatsApp_2.26.28.78.apk`, 111,163,232 bytes | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| Package | `com.fawhatsapp` (manifest) | `found` |
| Mod base | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`, `com.whatsapp.youbasha.*`) + "AboodMods" (`com.AboodMods.*`) + own rebranding layer (`abu9aleh.*`) | `found` (package namespaces and credits asset) |
| Distribution | credited in `assets/credits.html` to an individual distributor with Telegram/YouTube/web handles (not reproduced) | `found` |
| Native libs | `libsaleh.so` (268,672 B, arm64, NDK r22b) and `libabu9aleh.so`, plus armeabi-v7a counterparts; stripped, only `JNI_OnLoad` exported, ~80 `SalehMods` methods registered dynamically | `found` |
| Decompile coverage | `classes12.dex` (1152 classes) read; `classes.dex` (3434 classes, 8 failed to decompile) searched only partially; full-APK decompile deliberately not done | `found` |

### 5.2 Composition (what a GB-family repack is)

| Layer | Role | Tier |
|-------|------|------|
| Stock-derived core (`X.*` obfuscated classes, `com.whatsapp.*`) | modified copy of the official app; official obfuscated core classes such as `X.30h` are present | `found` |
| Mod libraries (`com.whatsapp.yo.*`, `com.AboodMods.*`) | feature code, preference wrapper (`shp`), a message-send entry (`dep.sendAMsg`, a `native` method), UI helpers | `found` |
| Rebranding layer (`abu9aleh.*`, `SalehMods`) | branding plus a native method table; one native method (`getFakeChat`) has no Java caller in any of the 12 DEX files | `found` |
| Native methods | virtualised/registered at load (`classes12Init0`, `JNI_OnLoad`), no `Java_*` symbols | `found` (structure), behaviour `unknown` |

Because a repack carries a modified copy of stock code, it also carries whatever stock telemetry code was not patched out (`inferred`; which probes survive in `com.fawhatsapp` was not checked, `unknown`).

### 5.3 Feature analysed: "Fake real-time chat" / "Modify Chat"

Described at the level the research archive documents it; no implementation recipe is given here.

| Item | Statement | Tier |
|------|-----------|------|
| UI strings | "Modify Chat" (3 resource names), "Fake real-time chat", a warning not to use it in groups ("you may lose your data"), and a notice that it does not work for new users | `found` (`strings.xml`) |
| Enable switch | a boolean preference key `sammods_rtfc`; a per-chat menu item (Arabic label meaning "reverse messages") toggles it and recreates the activity | `found` |
| Scope | 1:1 chats only; the menu item is skipped for group JIDs | `found` |
| Surface | two extra buttons (send / "receive") in a container overlaid on the compose area, using the real compose field | `found` |
| Mechanism | both buttons call the same native send entry; the only difference is a static boolean flag (`X.30h.isFCE`, an obfuscated stock-core class) set before the call | `found` (call shape) |
| Effect | the typed text is stored and rendered as a message from the other party in the local history | `inferred` (the flag is written but no reader was found, §5.5) |
| Network involvement | no evidence of any; feature is described as purely local | `inferred` (absence of network code in the read classes) |
| Dead lookalikes | `SalehMods.getFakeChat(int)` (native, no Java caller), `com.whatsapp.yo.x.rlf` (a log viewer), an alternate `abu_saleh_fake_chat` dialog in `abu9aleh.mas.extra.g` | `found` |

### 5.4 Detection exposure and WhatsApp-side reaction

| Question | Answer | Tier |
|----------|--------|------|
| Signature self-check | the repack is signed with a different certificate and has a different package name; the stock gate (`X/1dT`, 2.27.2.2) hashes the installed signature against an embedded value, and is telemetry only in stock | `inferred` (consequence), gate `found` |
| Package/install-source | install source compared with `com.android.vending` in stock; a sideloaded repack differs | `inferred` |
| Named-mod allowlist (`gbwhatsapp`, `yowhatsapp`, `fmwhatsapp`, `ogwhatsapp`, `fawhatsapp`, `abu9aleh`, `AboodMods`) | none in stock 2.27.2.2 consumer or Business; `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `sammods_rtfc`, `isFCE` return 0 files over smali, assets, res and manifest | `found` (absence, own check) |
| The one dedicated heuristic | `is_whatsapp_plus_user` via `Class.forName("org.acra.ACRA")`; names the GB/Plus family by label, tests a crash-reporter class, not mod identity; whether `com.fawhatsapp` bundles `org.acra` is not known | `found` (probe) / `unknown` (hit) |
| Local-only features (chat editing) | no wire footprint documented; stock code reacting to a locally forged record was not studied | `unknown` |
| Ban relevance | server decision, opaque in the client (`WfacBanActivity` renders server values only) | `found`; server policy `unknown` |

### 5.5 Unresolved in the source analysis

| Open item | Why |
|-----------|-----|
| Who reads the direction flag and how the stored row is built | owning class is one of the 8 classes jadx failed on; would need smali or native analysis |
| Who calls the setup method of the overlay | needs full cross-DEX reference search |
| Whether the native `sendAMsg` counterpart sets the flag itself or forwards into the stock pipeline | native libs not disassembled (Ghidra not connected in that session) |

---

## 6. WhatsApp-side code that observes or ignores them (2.27.2.2)

Ids are 2.27.2.2 unless tagged. All are telemetry/diagnostics in the client; no branch refusing to run was found (`WA_CLIENT_MOD_DETECTION.md` §1).

| Mechanism | Consumer (2.27.2.2) | Business (2.27.2.2) | Observes zapo? | Observes WAEnhancer? | Observes FaWhatsApp? |
|-----------|---------------------|----------------------|----------------|-----------------------|-----------------------|
| `is_whatsapp_plus_user` probe (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`), `X/Nc7` (contact-us `nw-wap `), `X/18P` (debug report `NW-WAP-1 `); 2.26.41.6 ids `Cdt`, `C1Z`, `C10V` | `org.acra.ACRA` in `X/180`, `X/WKG`, `X/G06` (own check; role per file not resolved) | no | only if `org.acra` is on the classpath (`unknown`) | only if bundled (`unknown`) |
| Signature self-check gate | `X/1dT` `A00(Context)J` (version window plus SHA-1 of signing cert), callers `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; 2.26.41.6 `AbstractC38241gg` | not re-resolved | no | no (stock signature) | likely (re-signed), `inferred`; no gate branch changes behaviour |
| Install source (`com.android.vending`) | `CHH` in 2.26.41.6; not re-resolved | | no | no | likely (sideload), `inferred` |
| Root / emulator / custom ROM flags | `X/00P` (`A0H` root, `A0E` emulator, `A0D` custom ROM, `A0F` test automation) | | no | indirectly (rooted device is a typical host), `inferred` | indirectly, `inferred` |
| `libwasafe.so` `WASafeSignalsPrepare` VM/emulator probe | 21,608 B build; token field carries which check fired | same lib family | no (no lib runs) | yes, as a stock lib in the process; probes undecoded | yes, if the lib is bundled unchanged (`unknown`) |
| Keystore attestation / `integrity_payload` | `integrity_payload` in `JniBridge`, `X/N4x`; `keystore_attestation` in `X/2HN`, `X/1o7` | `JniBridge`, `X/FV6`; `X/2GE`, `X/1nR` | not run; omission visible to server | runs as stock | runs; a different signing identity may affect attestation (`unknown`) |
| Hook-framework or mod-package strings | none | none | n/a | none | none |
| WFAC ban UI | `WfacBanActivity` (`smali_classes10`), `X/Hy9` helper, three `ban_violation_*` extras | same shape | renders server values only | same | same |

Class-id rotation seen in this table (`X/Gsl` -> `X/EfQ`, `X/KfA` -> `X/N4x`, `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`, `Cdt`/`X/OXo`) is why name-based hooks need a resolver (WAEnhancer) and why repacks must be rebuilt per base version (`inferred`).

---

## 7. Key distinctions

| Do not confuse | Fact |
|----------------|------|
| Protocol client (zapo, Baileys) vs mod (WAEnhancer) vs repack (FaWhatsApp) | different layer replaced: none of the stock app / hooks into it / a modified copy of it; the stock-side observable set differs accordingly (§6) |
| `is_whatsapp_plus_user` vs a mod allowlist | one reflective class probe for a crash-reporter library; no list of mod package names exists |
| Stanza logging by a hook module vs breaking E2E | the module reads stanzas after the client decrypted them; the cryptography is not attacked |
| zapo's description of the protocol vs WhatsApp evidence | the zapo docs are a third party's account; only constant presence was checked here |
| A repack's absence of detection vs a repack being invisible | stock code names no mod; telemetry (signature, install source, ACRA, WASafe) still exists, and server use is `unknown` |
| Local-only features (chat editing, ghost mode stores) vs wire behaviour | the documented fake-chat feature has no network evidence; ghost mode changes what is sent (presence), so it is observable at the protocol level in principle (`inferred`) |
| "Not found" | means absent from the build named in the row (2.27.2.2 consumer and Business), not a statement about the server |

---

## 8. Flow: what stock code sees per artifact

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. Notes / limits

Scope and method:

- Static analysis only. No traffic was observed, no mod was run, nothing is `tested`.
- zapo is evidenced by documentation, not by its code; WAEnhancer by on-device artifacts and stock-build absence sweeps, not by the mod's code; FaWhatsApp by a single earlier analysis of one APK that is not in the research archive.
- The research archive's FaWhatsApp note ends with a how-to for reproducing the local chat-editing feature in another client. That part is intentionally not carried over; this report stays descriptive.
- Absence results are over smali, assets, res and manifest of the 2.27.2.2 consumer and Business apktool trees (own check: mod-package and feature literals; research archive: the wider identifier list plus the 89 extracted libs). Absence of a string does not prove absence of a check, especially after `libwasafe.so` began decoding strings at runtime.
- Re-verified on this pass: absence of `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `wppenhacer`, `waenhancer`, `sammods_rtfc`, `isFCE`; presence of `org.acra.ACRA` (3 files each build), `is_whatsapp_plus_user` (1 file each build), `Noise_XX_25519_AESGCM_SHA256` (1 file each build). Everything else is taken from the research archive with its stated version.

Unknowns and unverified items:

| # | Item | Why |
|---|------|-----|
| 1 | Which upstream `zapo-js` version the docs snapshot (2026-08-28) describes, and how it behaves | docs only; no code or runtime |
| 2 | Whether a zapo-paired session is treated differently by the server from other companions | not observable statically; not tested |
| 3 | zapo store, API and migration claims | describe a library, not WhatsApp |
| 4 | App-state channel claims in zapo's docs against 2.27.2.2 | not re-checked in the research archive pass |
| 5 | Media key schedule and HMAC against zapo's description | primitives present only |
| 6 | Whether the eight send-taxonomy proto messages changed in 2.27.2.2 | diff entries not inspected |
| 7 | The WAEnhancer version, its hook targets and its own anti-detection behaviour | mod source/binary not analysed |
| 8 | Whether WAEnhancer or any GB-family build ships `org.acra.ACRA` (would the one heuristic fire) | no live mod build checked |
| 9 | Whether `sender_key_bucketing_rollback.xml` is mod-written or stock-written | file and key names are not literals in stock |
| 10 | What the 10 `libwasafe.so` checks and 39 encrypted strings probe | plaintexts not recovered |
| 11 | Native-side hook/mod detection in the 63 changed libs | searched for identifiers only |
| 12 | Which stock probes survive inside `com.fawhatsapp` and whether its signature or install source changes any server decision | APK not re-opened; server side unobservable |
| 13 | Reader of the FaWhatsApp direction flag and the native `sendAMsg` behaviour | owning class failed to decompile; native libs not disassembled |
| 14 | Whether stock code reacts to a locally forged message record | not studied |
| 15 | Server-side use of `is_whatsapp_plus_user`, signature mismatch, install source, root and WASafe state as ban or trust inputs | server-side |
| 16 | WAM ids 6251 / 10255 and the install-source holder in 2.27.2.2 | not re-resolved |
| 17 | Business-build roles of the three `org.acra.ACRA` files (`X/180`, `X/WKG`, `X/G06`) | presence checked, roles not resolved |
| 18 | Whether FaWhatsApp's stock-derived core corresponds to any specific stock build | version marker is a file name only |
