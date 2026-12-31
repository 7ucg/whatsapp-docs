# WhatsApp Meta AI — Full RE Report
**Version:** 2.26.41.6 | **Date:** 2026-10-17
**Scope:** Meta AI internals — JIDs, routing, proto fields, Hatch metadata requests, response rendering, why Baileys fails, fix

---

## 1. What Meta AI is (technically)

Meta AI is a bot contact addressed by special bot JIDs (server `bot`), with bot-specific proto fields on the normal message types and a separate JSON request channel ("Hatch metadata") carried in a `ProtocolMessage`. All statements are static analysis of the decompiled APK. Tier: **found** = read in code, **inferred** = deduced from code, **unknown** = not resolved.

Names in this report that were obfuscated in 2.26.26.4 (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`) were re-resolved from stable anchors; they do not exist under those names in 2.26.41.6.

2.27.2.2 note: obfuscated ids rotated again. This report keeps its 2.26.41.6 ids; every id re-resolved for 2.27.2.2 is listed in 13.1 and tagged inline. Header version is not bumped: sections not re-checked against 2.27.2.2 are listed in 13.6.

| Entity | 2.26.41.6 name | Role |
|--------|----------------|------|
| BotJid | `C24770wv` | JID class, server `"bot"`, type 26, numeric string 1-20 chars, no leading 0 |
| Bot JID constants | `AbstractC34361Xw` | Hatch / Fallback / LID constants and sets |
| JID mapping | `AbstractC24760wu` | bot ↔ LID mapping, outgoing target conversion |
| Gating | `C39311it` | feature-flag gating per JID (`A0E(Jid)`) |
| Hatch request manager | `HF1` (`HatchMetadataRequestManager`) | JSON requests, pending map |
| Hatch proto builder | `Hf6` | builds `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | holds `botMetadata` |
| BotMetadata | `C30615DTj` | per-message bot metadata |
| Bot profile record | `C199348dm` | name, description, persona ID string, thumb |

---

## 2. Meta AI JIDs

### 2.1 JIDs found in the code

| Constant | Class | Role | Tier |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) via `AbstractC34361Xw.A00` | **Hatch**, primary. Default profile built in `C223219iv` from flag payload **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) via `AbstractC34361Xw.A01` | Fallback. Gated by flag 27083 (changed in 2.27.2.2: no flag gate, `X/0wi.A0g` returns true for it; see 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (server `"lid"`) via `AbstractC34361Xw.A02` | LID counterpart of `…698` | found |
| `1807055946647696` | none | Manus (legacy in 2.26.26.4): **not present** in 2.26.41.6 (still no literal hit in 2.27.2.2 `smali*`/`assets`) | found (absent) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), plus `A01` = `DeviceJid` device 0 | Bot-server JID used as a session/device target for a "bot envelope" (CoEx v2 sync request handler `C53148Nnt` encrypts the sync payload to its primary device, log `coexv2 attached bot envelope`), added to recipient device sets (`C12M`), and treated as a bot sender in retry-receipt handling (`C33020EaI`). Not a chat persona | found (usage); purpose beyond that inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID of the built-in default "Meta AI" profile record (`C9i5.A00`: name `Meta AI`, default intro text). Member of the bot-JID test `AbstractC24760wu.A07` together with the next row | found |
| `867051314767696555` | `AbstractC24760wu.A01` (singleton set, `C24770wv`) | Second member of the `A07` bot-JID test (`A07(jid)` = `C24770wv` equal to `…135992` or in this set); `A07` feeds `AbstractC199328dk.A00` (a JID-class predicate). Further purpose not resolved | found (usage), purpose unknown |
| `17015557208` | `AbstractC24760wu.A04` | Phone user string. `A04(jid)` is true for the LID `165332417282214` or for this phone user; used with `A03` (any `C24770wv` bot JID, or PN in the 13135550000-13135559999 / 13165550000-13165550099 ranges) in `E76.A00` (class 10 vs 1) and in the eligibility predicate `C736539v.ARO`. Reads as the PN identity of Meta AI; what those two consumers do with it is not resolved | found (usage), purpose unknown |

Sets in `AbstractC34361Xw`: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; map `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: same shape in `X/1w7`, `A05` holds the two user strings; the 2.27.2.2 ids of the other JID rows are in 13.1, plus one new JID `1273596044787272`, 13.2.)

JID type: the 2.26.26.4 report listed all four as `@s.whatsapp.net`. In 2.26.41.6 the bot JIDs are `C24770wv` with `getServer() = "bot"`; the group/LID one is `C14080dr` with server `"lid"`. Not `s.whatsapp.net` (found).

Phone-number to bot-FBID table: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, about 200 entries, e.g. `13135550002 → 867051314767696`). Used by `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 Routing conversion

```java
// AbstractC24760wu.A01  (getRemoteTargetJidForOutgoingMessage)
if (A08(jid))   // LID jid with user 165332417282214
    return new C24770wv("1807055946647698");
else            // phone jid
    return C0DZ.A08((UserJid) jid);   // PN -> bot JID via AbstractC199338dl table

// AbstractC24760wu.A00
if (jid is bot "1807055946647698") return new C14080dr("165332417282214");  // bot -> LID
if (jid is bot)                      return C0DZ.A07(userJid);              // bot -> phone jid
```

Found: bot JID `…698` ↔ LID `165332417282214`; phone-number bot contacts map to bot JIDs. The method asserts "needs FBID migration" (found).

### 2.3 The `$1` suffix: changed

The 2.26.26.4 report placed `$1` on the routing JID ("wire format", `C1A2.A00()/A01()`). Not found in 2.26.41.6:
- No routing function appends `$1` to a JID. The conversion in 2.2 produces plain bot JIDs.
- `$1` is appended to the persona ID string stored in the bot profile record: `C24121Ab2` does `personaIdString = botFbid + "$1"`; `C223219iv` hardcodes `"1807055946647697$1"` for the Hatch default profile (found).
- That string (`C199348dm.A0A`) is what `C33473Ehf.A0G` writes into `BotMetadata.personaId` (found).

So `$1` belongs to the persona ID, not to the destination JID.

### 2.4 isMetaAI detection

```java
// C39311it
boolean A02() {                       // Hatch
  if (!BRD() || capability("ai_hatch_integration_enabled")) return flag(26189);
  return false;
}
boolean A0E(Jid jid) {
  if (jid == HATCH_697)                 return A02();
  if (jid == FALLBACK_698 || jid == LID_165332417282214) {
    if (!BRD() || capability("ai_maiba_wass_migration_receiving_enabled")) return flag(27083);
  }
  return false;
}
```

Manus branch (flag 25119) is gone. Meaning of `BRD()` and the capability lookup (`C09L.A04`) not resolved (unknown).

Changed in 2.27.2.2 (found): the per-JID gate is `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (capability string `ai_hatch_integration_enabled` checked first, then prop **26189** = `0x664d`, as before). Fallback `…698` and the LID `165332417282214` → `true` with no flag or capability lookup; the 2.26.41.6 `ai_maiba_wass_migration_receiving_enabled` / 27083 condition is not in this method. `ai_maiba_wass_migration_receiving_enabled` is added unconditionally to the feature-string list (`X/Pef`).

---

## 3. Feature Flags

| Flag ID | Use in 2.26.41.6 | Tier |
|---------|------------------|------|
| **25119** | Appears only in flag tables (`C06510El`, default `false` in `C08J`). No reader found. Old name `ai_bot_integration_enabled` not found as a string (2.27.2.2: still table-only, no string hit) | found |
| **26189** | Hatch gate in `C39311it.A02()`. Default `false` (`C08J`) (2.27.2.2: gate is `X/0wi.A07()`, same prop `0x664d`) | found |
| **27083** | Fallback / LID gate in `C39311it.A0E()`. Default `false` (changed in 2.27.2.2: table-only, no reader; the gate no longer uses it, see 2.4) | found |
| **26190** | JSON config (`name`, `description`, `profile_thumb`) for the default Hatch profile, read in `C223219iv` (2.27.2.2: read in `X/389`, which also hardcodes `1807055946647697$1`) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. When true, capability `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) is advertised to Hatch (see 5); `A05` also gates connector telemetry/UI (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: name `ai_hatch_connectors_enabled`, gate `X/0wi.A0E()`, see 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. Advertises `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77); also gates connector availability (`AbstractC26695Bhv`) (2.27.2.2: name `ai_hatch_secure_credentials_enabled`, gate `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. Advertises `HATCH_ARTIFACT_CARD_ENABLED` (79); also read by `HatchSpacesSync` and `C7WL` (2.27.2.2: name `ai_hatch_space_enabled`, gate `X/0wi.A0a()`) | found |

Strings `ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` are not flag names. They are entries of a feature-string list built from flags 26189 / 27083 in `C25056AqU` (alongside `username_supported`, `post_status_in_companion`, ...); `ai_fbid_migration_receiving_enabled` is added unconditionally. Recipient and purpose of the list not verified.

---

## 4. Proto Fields

### 4.1 Message (`C30628DTw`) top-level

| Field | Number | Type | Use |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (single field `message` = 1) | Outgoing message wrapped for the bot; set in `F2K`, `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | Bot task |
| `botForwardedMessage` | **104** | `BD2` | Wraps a message holding `richResponseMessage`; set in `F3E` |
| `richResponseMessage` | **97** | `DSY` | AI response. Fields: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: class `C7wZ`, same number 97; `contextInfo` **4** is also declared, and `field1` = enum `AIRichResponseMessageType`, values not recovered) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Present |
| `botGroupParticipantMessage` | **137** | `BD2` | Present |
| `messageContextInfo` | **35** | `C30624DTs` | Carries `botMetadata` |
| `protocolMessage` | **12** | `BD3` | Carries `aiMetadataOperation` (31) |

Field **77** is `commentMessage`, not `richResponseMessage` (the 2.26.26.4 report had 77; wrong for this build, and consistent with the separate richResponseMessage research: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 and `ProtocolMessage.aiMetadataOperation` 31 re-read in the 2.27.2.2 proto; `botInvokeMessage` etc. are `FutureProofMessage` (single field `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), not ContextInfo

The 2.26.26.4 report listed these as ContextInfo fields. In 2.26.41.6 they are on `WebMessageInfo`:

| Field | Number | Type | Use |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | Set in `C34385EwW` from `C0DZ.A09(userJid)` (primary device user of the invoker) |
| `isSupportAiMessage` | **70** | bool | Set in `C34378EwP.C57` when the message has flag bit `268435456` and a check passes; read back in `C59`. Together with `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | repeated message | Citations |
| `botTargetId` | **73** | string | No writer in the client: `botTargetId_` appears only as the constructor default and in the schema table of `C30626DTu`, never assigned elsewhere (full-source grep) |
| `agentId` | **47** | string | Present, not analysed |

2.27.2.2: the same numbers and types sit on `DAr` (`WebMessageInfo`: `key` 1, `message` 2) in the 2.27.2.2 proto; `agentId` 47 and `is1PBizBotMessage` 56 are there too (found). Whether and how these WebMessageInfo fields appear on the wire is not verified (unknown). "`true` for all Meta AI messages" is not supported: it is set per message flag, not unconditionally.

### 4.3 MessageContextInfo (`C30624DTs`)

| Field | Number | Type |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Field | Number | Type | Use |
|-------|--------|------|-----|
| `personaId` | **2** | string | From the bot profile record (`C199348dm.A0A`), e.g. `1807055946647697$1`. Not a fixed `"meta_ai"` |
| `pluginMetadata` | **3** | `DTL` | Plugin config |
| `invokerJid` | **5** | string | Invoker |
| `aiConversationContext` | **20** | bytes | Conversation state |
| `botResponseId` | **26** | string | Response ID |

Other fields present (names from `*_FIELD_NUMBER`, types not read): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Added after this list (2.27.2.2 proto, `C0257DAw`, found): `interjectionMetadata` 45 (already in 2.26.49.6; first version not checked), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (enum `DdE`, values not recovered). 46-48 are new since 2.26.49.6; the Business build gained the same three. Meaning of `streamPhase` and server behaviour of `morePartsExpected` are unknown; a link to streamed rich responses is inferred from the names only. Fields 2, 3, 5, 20, 26 keep numbers and types in 2.27.2.2.

`personaId` is filled in `C33473Ehf.A0G`; it returns early if the profile has no persona string.

### 4.5 PluginMetadata (`DTL`)

| Field | Number | Type | Value |
|-------|--------|------|-------|
| `provider` | **1** | int32 | Provider ID |
| `pluginType` | **2** | enum `C4E0` | See below |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

Changed in 2.27.2.2 (found, smali `X/D9x`, enums `X/Dbp`, `X/2AW`): field 2 `pluginType` (and `parentPluginType` 11) verifies against an enum with only `REELS` = 1 and `SEARCH` = 2; field 1 `provider` is enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}, not a free int32. The message also has `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9. The 18-value list below is therefore not valid for `pluginType`: the link between that list and this field is dropped (the research archive traces those names to a different enum). Kept as the 2.26.41.6 reading:

`C4E0` constants (value = constructor ordinal; equals proto number is inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. The old 8/9/15 values are unchanged; the enum is larger. (Superseded by the 2.27.2.2 paragraph above.)

### 4.6 Action oneof (`C61331Rfl`, case enum `EnumC61601RkN`)

| Number | Case | Tier |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

This is a oneof of action fields, not a plain value enum. Where it is embedded is not traced (unknown). 2.27.2.2: the four names are still present (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` in `X/Xvt` and `X/Y9C`, `ACTION_NOT_SET` in `X/Y9C`); numbers not re-read.

### 4.7 AI metadata operation (Hatch carrier)

| Message | Field | Number | Type |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

Changed shape in 2.27.2.2 (found, proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` is now a oneof `operation` { `C7wA` = 1 }, `C7wA` a oneof `event` { `C8G6` (enum type) = 1, `C7w4` = 2 }; the 2.26.41.6 name `serverEvent` is not recovered (extractor shows `operation__1`/`event__1`/`event__2`).

---

## 5. Request Protocol (Hatch metadata)

Requests are built by `HF1` (`HatchMetadataRequestManager`), coroutine class `HatchMetadataRequestManager$sendRequest$2`. The JSON envelope differs from 2.26.26.4: `method` and `params` are nested under `payload`. 2.27.2.2: the manager is the unobfuscated `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` (smali_classes12); the envelope literals `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` are re-confirmed (builder `X/O4A`).

```json
{
  "version": 1,
  "type": "req",
  "payload": {
    "method": "<method_name>",
    "params": { },
    "accepts_encoding": ["gzip"]
  }
}
```

`params` and `accepts_encoding` are optional (found). The request ID is not in the JSON; it is `BB2.requestId` (a random string from `C20F.A0x()`).

Send path (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Pending requests: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) and `HF1.A03` (requestId → `GuR`). Both cleared in `finally` (changed in 2.27.2.2: two `ConcurrentHashMap`s `A03` (→ `X/NQx` per-request state) and `A04` (→ `X/0P3` pending entry) still exist, but completion sets the `NQx` flag and removes only from `A04`; no `remove` on `A03` was found, removal elsewhere unknown). The 2.26.26.4 report named only one map `A02`.
- Timeout: returns `GDB.A00` and logs `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: that log string is in `X/OvH`).
- The integer `138` passed to `C37393GKy` is not resolved (unknown).
- Carrier is `ProtocolMessage.aiMetadataOperation` (field 31), not a plain chat message (changed).
- The package `com.whatsapp.bot.infra.message.aimetadata` contains `Ideas*Wire` / `Idea*Wire` classes (found). Their relation to the method names is inferred only; method names were not enumerated.
- The receive side that completes `A04` was not traced. Matching a response to `requestId` is inferred from the `A04` map and `BB2.requestId`. 2.27.2.2 adds the decode side (found, `X/OXp`): message type `res` with `status`, `method`, `error`, `error_code`, and type `event` with `name`, `ts_ms`, `seq`; a payload over 60000 bytes is dropped (log `payload over 60000 bytes; dropping`). Event names (enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. Whether the 60000-byte limit and `gzip` are new in 2.27.2.2 is unknown (no 2.26.41.6 comparison).

**No custom XMPP namespace** claim: no `w:ai` / `wa:ai` handling seen in the traced path; absence-based, not re-verified exhaustively.

**Capability advertisement (found, `C33284Eea`; 2.27.2.2: builder `X/DCv.CeM`, enum `X/2Aa`, see 13.3):** when the destination is the Hatch JID `…697` (`AbstractC34361Xw.A00`) and a gate passes, the client builds `DPJ` (single repeated enum field `capabilities` = 1, values `EnumC32144E2q`) and `C33473Ehf.A06` stores it in `BotMetadata.capabilityMetadata` (13) of the outgoing message, together with `BotMetadata.timezone` (8) = the device `TimeZone` ID. Capabilities added by gate:

| Gate | Capability (enum number) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

The numbers are the second constructor argument of the enum; that they equal proto numbers is inferred (all six numbers re-read in 2.27.2.2 `X/2Aa`: 72, 76, 77, 78, 79, 81, unchanged). The enum also lists rich-response capabilities (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**Request examples (found, `params` keys read at the call sites; target is the Hatch JID `…697` unless the call site uses the conversation JID):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (changed in 2.27.2.2: literal `ideas.detail` not found; idea cards are fetched through `HatchIdeasApiImpl`/`HatchIdeasVmClient` with `GET /api/idea-cards?iconPalette=color` and `/api/idea-cards/<id>`; whether that VM transport rides the Hatch metadata channel is unknown) |
| `ideas.execute` | built in `HatchIdeasManager$execute$job$1` (keys not read); `onPart` callback attached (2.27.2.2: literal in `X/QzQ`, keys `selectedItems`, `ideaCardId`, `locale` in the same class; role of each not traced) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire` serialised to JSON; `onPart` callback attached (changed in 2.27.2.2: no `ideas.complete_all` literal and no `IdeasCompleteAllParamsWire` string found) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` only when non-empty) (2.27.2.2: `HatchApprovalDecider$decide$1` also writes `credential_id`; when it is written is not traced) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

Shape of the bytes in `BB2.data` (found shape, example values):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding` is written only when the caller's `acceptsGzipResponse` is true; `params` only when non-null. The `onPart` callback is registered in `A03` only when the caller passes one.

**Chat message to the bot (found parts):**
- The outgoing `Message` is re-wrapped into `Message.botInvokeMessage` (`F2K`, `C33284Eea`), the wrapper `BD2` holding the message in field 1. In `F2K` the wrap is skipped (message set directly) when `C13S.A00()` is false, the message's `A10` is false, or flag **10646** is on (found). 2.27.2.2: the same three-way test is in `X/Emr` (`X/18n.A00()`, message flag `A11`, prop `0x2996` = 10646 must be off) right before `botInvokeMessage_` is set.
- `BotMetadata` is built by `C33473Ehf.A0E` / `A0G`. `A0G` looks up the profile record for the target bot JID (`C199358dn.A06(userJid)`, persona string `C199348dm.A0A`); if that string is empty the method returns without writing bot metadata, otherwise it sets `personaId` (2) and, when present, `suggestedPromptMetadata` (4) and further sub-messages. The persona string is stored when the profile record is created (`C24121Ab2` builds `<id>$1`; `C223219iv` hardcodes `1807055946647697$1` for Hatch; 2.27.2.2: the hardcoded `1807055946647697$1` is in `X/389`, builder `C24121Ab2` not re-resolved). Whether `messageContextInfo` lands on the outer `Message` or on the message inside `botInvokeMessage` was not resolved.
- `botMessageInvokerJid` / `isSupportAiMessage` are set on `WebMessageInfo` by D36 hooks (`C34385EwW`, `C34378EwP`).

---

## 6. Response Protocol

### 6.1 Transport

Not re-verified as stated in 2.26.26.4 ("normal messages with `hatchMetadataSync` bytes", class `Azz`). Found: `hatchMetadataSync` lives in `C25754B9o` inside `ProtocolMessage.aiMetadataOperation`. Hatch responses presumably arrive the same way and match by `requestId` (inferred). Hatch requests are method calls; they are not shown to be the path of normal chat replies.

### 6.2 Streaming / chunks: not supported as described

The 2.26.26.4 table (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) as one Meta AI streaming mechanism is not supported in 2.26.41.6:

| Field | Where it is in 2.26.41.6 |
|-------|--------------------------|
| `chunkOrder` | `C25834BCt` field **7** (history-sync notification, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) and `C25838BCy` field **5** (history sync) |
| `isLastChunk` | `C55285Ou6` field **8** (message with `attestationBundles`, `teeModelConfig`, `violationSignal`; TEE-related) |
| `streamingSidecar` | field **18** on image/video/audio messages (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | not found as proto fields |

2.27.2.2 re-check (found): `chunkOrder` still only on `HistorySyncNotification` (7) and a history-sync payload (`DAY`, 5); `isLastChunk` only on `C0479PYe` (8); `streamingSidecar` 18 on media messages; `clientStreaming`/`serverStreaming` are in no 2.27.2.2 proto message (smali: only `DescriptorProtos$MethodDescriptorProto`). The new `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) are the only response-part fields near this topic; their semantics are unknown (see 4.4).

No chunk reassembly of Meta AI replies found. What exists for Hatch: `GuR(method, onPart)` — an `onPart` callback per request (found); that it carries partial results is inferred from the name.

### 6.3 Rich response (field 97)

`richResponseMessage` (`DSY`) = field **97** on `Message`. Rendering classes exist: `AiRichResponseFooterView` and `UnifiedResponseActionHandlerFactory` (package `com.whatsapp.conversationrow.botrichresponse`) (found). Citations: `WebMessageInfo.supportAiCitations` (72). Content types (images, tables, code) not re-verified here; see the separate richResponseMessage research.

### 6.4 Typing indicator

Outgoing (found, `C199098dN.A01`, log `HandleMeComposing/handleComposing`): standard XMPP chat state, no custom namespace in the code read.
- Plain case (no mentioned bot, or a bot JID resolved to the default one): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Bot mentioned in the chat: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- Sent through `C10140Tq.A0X` with IQ-type int 4. (2.27.2.2: `X/Ar4` / `X/Ar5` carry the `HandleMeComposing/...` log strings and the literals `chatstate`, `composing`, `paused`, `to`, `media` with values `audio` and `sticker`, and `bot` with attribute `jid`; the `sticker` media value is not in the 2.26.41.6 description. The incoming handler `C40511kx` was not re-resolved.)

Incoming (found, `C40511kx` stanza handler): a `<chatstate>` with a `composing` child (optional `media`) calls the generic composing callback with `from`/`participant`; `paused` calls the paused callback. No bot-specific branch was found in this handler, so a bot-JID `composing` goes through the same path as any contact (inferred; a server-side bot typing stanza was not observed). `BotMetadata.progressIndicatorMetadata` (12) and the capability `PROGRESS_INDICATOR` exist as a separate in-message progress mechanism (names only, not traced).

### 6.5 Bot profile sync

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) schedules `BotProfileForChatListWorker` in `A03()`: a WorkManager request tagged `BotProfileSyncManager` with `setBackoffCriteria(policy, 1, MINUTES)` and a constraint (type value not resolved). The 1 minute is a retry **backoff**, not a period (2.27.2.2: the builder call with `MINUTES` and `1` and the tag `BotProfileSyncManager` are in `BotProfileSyncManagerImpl`; the builder method is obfuscated, so "backoff" is read from the call shape, inferred). 2.27.2.2: `BotProfileForChatListWorker` skips a bot whose cached profile is younger than `0x5265c00` ms (24 h; log `bot profile is fresh`) (found). The 2.26.26.4 "every ~1 minute" is not supported (changed). `A02(groupJid, userJid)` requests a single profile (`requestBotProfileResult`). Not part of normal roster sync (unchanged).

Profile record `C199348dm`: bot type (`C1XY`), jid, display name (`A09`), description (`A07`), persona string (`A0A`), thumbs, timestamp.

### 6.6 Bot type strings

`C718732k.A00(String)` maps: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; anything else becomes `AnonymousClass399(str)`. These are bot-type labels (also used in UI filters), not `BotMetadata.personaId` values (found). 2.27.2.2: the mapper (`X/3Kf`) also lists `group_muse`, `warp` and `caravan`; whether they existed in 2.26.41.6 is not checked (the list above was read there).

---

## 7. Storage

- `MetaAiMemoryStore`: no class of that name in 2.26.41.6. The equivalent found is a table `meta_ai_memory` created by schema class `C23621AHm` (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, index `meta_ai_memory_memory_content_index` on `memory_content`. Which database file holds it is not resolved. (2.27.2.2: same table, columns and index, schema class now `X/CNw`; the voice-call disclosure pref `meta_ai_memory_disclosure_seen` is in `X/EXG`; `MemoryDeprecatedActivity` still present.) Related (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; the name says deprecated), SharedPrefs `meta_ai_memory_disclosure_seen` (voice call design screen, `C29434Cpx`), capability enums `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), and `BotMetadata.memoryMetadata` (15).
- SharedPrefs key `"meta_ai_forward_disclosure_seen"`: present, boolean, read in `C230589xr.A03` for `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: key present in `X/4sj` and the bottom sheet (package now `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: present at `com.whatsapp.metaai.incognito.infra` (found; still present in 2.27.2.2).
- Separate storage of Meta AI chats outside `msgstore.db` (2.26.26.4, not re-verified): no chat-store class found; `meta_ai_memory` holds memory facts only, so the claim is neither supported nor refuted.

### 7.1 Private Search as a bot-chat thread kind (new in 2.26.45.10, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` and the literal `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) are all still present. `PsiSearchManager` is not a file name in 2.27.2.2 (it was an obfuscated id, `LX/JjA`, not re-resolved).

New classes (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Class | Role |
|-------|------|
| `PrivateSearchSessionManager` | Tracks the single active/most-recent Private Search thread; refuses to resume a thread superseded by a newer search |
| `PrivateSearchThreadsManager` | Creates a bot thread of kind `PRIVATE_SEARCH`; extends `LX/1gu`, the same `BotThreadsManager` base `IncognitoAiThreadsManager` (above) already uses |
| `PsiSearchManager` (obfuscated `LX/JjA`) | Owns the query send/follow-up ("echo") flow |
| `PsiSearchDialogFragment` | Dialog UI; a `"kind"` arg of `"TURN_ON_PRIVATE_PROCESSING"` surfaces the Private Processing opt-in gate inline |
| `PsiSearchUnifiedResponseRenderer` | Renders the bot's reply |

Private Search is implemented as one more **bot-chat thread kind**, not a new network primitive. `PrivateSearchThreadsManager` calls the shared bot-thread constructor `LX/1gv;->A00(LX/2p4, ...)` with a 5-value enum `LX/2p4`: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (changed in 2.27.2.2: enum is `X/4Ra` and has a sixth value `WARP_STANDALONE_CHAT`; the first five keep their ordinals). `PsiSearchManager` re-validates a thread's kind against this discriminator before sending, rejecting a blank query or a non-`PRIVATE_SEARCH` thread.

**Query send path (found).** `PsiSearchManager.onEchoSelected` builds the outgoing message via the same generic message-creation utility other chat sends use, `LX/D1D;->A05(...)`, then dispatches the result through the ordinary outgoing-message queue (`LX/JjA;->A0H:LX/0JB;->D2A`). No GraphQL/MEX/IQ call appears anywhere in this path — it is the same `botInvokeMessage` (field 67) wrapping-to-bot-JID mechanism documented in §11 ("Chat message to the bot"), reused verbatim and not re-derived here.

**What stays native (cross-ref).** The PSI/TEE retrieval pipeline that actually answers the query — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (`wa_search` client tool), `IplsdHandshakeExecutor`, backed by native `libpsi.so`/`libxplat_psi.so` — is unchanged from 2.26.41.6; none of it is touched by the five classes above, which only build the outgoing message and render the reply. The native `libpsi.so`/`libxplat_psi.so` surface itself is re-derived below (§7.1a), not deferred to the research archive.

#### 7.1a PSI native library surface (libpsi.so / libxplat_psi.so cross-ref, 2.26.36.1, found)

**Terminology correction.** `PSI` here is **not** cryptographic *Private Set Intersection*. The demangled C++ symbols resolve to `meta::gen_ai::psi::PSI` — an **on-device semantic message index**: an embedding model plus a separate ranker model (both run via ExecuTorch) that indexes and retrieves/ranks the user's own messages locally. This is the RAG-style, on-device retrieval layer behind Meta-AI-over-your-chats / Private Search (§7.1 above). Read `psi` as *Personal/Private Semantic Index*, not set intersection.

**`libxplat_psi.so` (found, API-complete from demangled symbols).** 28 exported methods, all on class `meta::gen_ai::psi::PSI`:

| Group | Methods |
|-------|---------|
| Construction/config | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Embeddings | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Index | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Retrieval/rank | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Model metadata | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (the on-device ML runtime), plus `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2` is concurrency-guarded (string: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** A thin JNI wrapper, 101,576 bytes, exporting only `JNI_OnLoad`. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; re-exports the identical `meta::gen_ai::psi::PSI::*` surface above and forwards every call into `libxplat_psi.so`. This is the native entry point the Java/Kotlin `TeeClientToolOrchestrator`/`PsiSearchToolHandler` layer calls into.

**2.27.2.2 update (found, research archive `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` is 80,512 B (the 101,576 B above belongs to the 2.26.36.1 extract; 80,168 B in 2.26.49.6), still one export `JNI_OnLoad`, same 4 NEEDED, same imports: rebuild only. `libxplat_psi.so` is 189,320 B, still 28 exports; NEEDED is 7 entries (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; the list of 4 above is the 2.26.36.1 state). Minor change: a Latin-diacritics folding helper feeds a BERT-style WordPiece vocabulary check (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (purpose inferred). Java loader `com/meta/genai/psi/PSI` loads `libpsi`; `X/0EB` loads `libxplat_psi`.

**Evidence.** `nm -C`/`readelf` static analysis of both `.so` files, 2.26.36.1 extract (gitignored binary) — API/purpose is **found** from demangled symbols + strings; nothing runtime-tested.

**Unknown.** The on-disk index format, the ANN/retrieval algorithm, and the embedding/ranker model architectures are **unknown** — the model is a downloaded asset and per-function bodies were not decompiled (the demangled API is the extent of the documentation). No runtime instrumentation (Frida or otherwise) of either `.so` exists; none of the API above is `tested`, only `found`.

**Reachability verdict: reachable send, unreachable value.** The search-initiation send is reachable by a third-party client in exactly the sense Meta AI chat already is (§8, §11) — nothing new to defeat. What is not reachable is the feature's actual privacy-preserving value: the on-device PSI search over the local chat DB and the attested-enclave round-trip are native, and the outgoing `Message` carries no pre-computed PSI material. A third-party client that sends plain text to the Private Search bot JID would get whatever the server-side bot does with an un-PSI'd plaintext query, not WhatsApp's own private-search semantics (unknown, not verified either way).

### 7.2 Stop-generation moved off the wire-message path (new in 2.26.45.10)

The `promptMessageKey` error string (present since 2.26.35.8, tied to `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, type 26) has **zero hits** across all 14 DEX files in 2.26.45.10 (found, exhaustive string scan). The underlying field `extraJson_` is still declared on `LX/DHC;` (the `ProtocolMessage` host class) but is referenced only inside that class's own field declaration and reflection array — no getter, no other class in the app reads it (found). D8 fully stripped debug info in this build (zero recoverable `DBG_SET_FILE` filenames across 34,255 methods in `classes6.dex`), so the obfuscated class that used to back `FMessageStopGeneration` could not be pinned down from debug metadata; the three `.kt` filename strings for it survive only as orphaned string-pool entries, not as reachable code (found).

Found instead: a new, **unobfuscated** class `com/meta/metaai/stopgeneration/data/StopGenerationRepository` whose `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` fires a Pando GraphQL mutation `MetaAIStopGenerationMutation` (op `xfb_genai_stop_generation`), with fields `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, validated by generic non-string-keyed null-checks (`LX/00m;->A09`) — no `promptMessageKey`-style error text.

2.27.2.2 re-check (found): `StopGenerationRepository` and the op `xfb_genai_stop_generation` are still there (`xfb_genai_stop_generation` literal in `X/9j9`; the mutation name in `X/8iz` and `X/9j9`); `promptMessageKey` has zero hits in `smali*`/`assets`. The persisted id `MetaAIStopGenerationMutation` = `25449755391321783` (schema `whatsapp`) is in `assets/whatsapp-android_client-persist.json` (found in a shipped asset; never tested on a live server). The capability `AI_STOP_GENERATION_ENABLED` (70) exists in the capability enum (13.3).

Best explanation (**inferred**, not proven): stop-generation moved to this GraphQL mutation for this surface, rather than the old wire-message check being renamed in place. Whether the legacy `protocolMessage`/type-26/`extraJson_` path is now dead code, kept for older-client compatibility, or still reachable from some untraced caller is **unknown** — no caller was found in this build, but a single-DEX static scan cannot prove removal.

---

## 8. Why Baileys doesn't get a response

All rows are **inferred**: static comparison of the client's requirements with a third-party send path; no live test.

| Issue | Basis in 2.26.41.6 | Tier |
|-------|--------------------|------|
| Wrong target JID type | Bot JIDs use server `bot` (`C24770wv`), not `s.whatsapp.net`; phone-number bots map through a PN→FBID table | found (JID class), inferred (effect) |
| `$1` on the routing JID | Not present. `$1` is on the persona ID string | found |
| Missing `botInvokeMessage` wrapper | Client wraps the outgoing `Message` in field 67 (`F2K`) | found, requirement inferred |
| Missing `messageContextInfo.botMetadata` | Client writes `personaId`, `invokerJid`, etc. into it | found, requirement inferred |
| `personaId = "meta_ai"` | Not what the client sends; it sends the profile persona string (e.g. `1807055946647697$1`) | found |
| Missing `aiConversationContext` | Field 20 of `BotMetadata`; behaviour on first turn unknown | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | WebMessageInfo fields set by client hooks; server requirement unknown | unknown |
| `botTargetId` | No writer in client code | found |
| Reply not parsed | `richResponseMessage` is `Message` field 97 | found |
| Chunk reassembly | Not supported by 2.26.41.6 evidence (see 6.2) | found |

---

## 9. Bot Signature Verification (content authenticity)

Separate from everything above: a mechanism that lets the **receiving** client verify that `richResponseMessage` content genuinely came from Meta's AI backend, independent of who relayed the message. Static findings below are `found` in 2.26.41.6 code (2.27.2.2 re-check: 13.4); the replay result in 9.4 is `tested` (on a 2.26.41.6-era client, not repeated on 2.27.2.2) (live, on the author's own account — not traffic interception, a legitimate client composing and relaying its own message).

### 9.1 Proto location

`BotMetadata.verificationMetadata` — field **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), type `DPC`/`BotSignatureVerificationMetadata` (toString reveals the real name): `proofs[]`, each a `BotSignatureVerificationUseCaseProof` with `version` (int), `useCase` (enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (repeated bytes, DER X.509).

### 9.2 Verification algorithm

Class `C33259EeB`, internal name `BotSignatureVerificationUtils` (from log strings; 2.27.2.2: `X/EJV` holds the verify/EdDSA strings, `X/EoQ` the orchestration and mode lookup):

1. **Certificate-chain validation** of `certificateChain` against a trust anchor, via `HFg.A01(date, certs, true)`.
2. **Signed-bytes construction**: `"1" + <phone-number string> + <unifiedResponse bytes>` — the signature binds **content and a phone number together**, not content alone.
3. **EdDSA verify** (log: `"EdDSA signature verification result"`) using the raw Ed25519 key extracted from the leaf certificate's SubjectPublicKeyInfo.
4. **Enforcement mode**, read from config **19590** (2.27.2.2: still `0x4c86`, read as a string in `X/EoQ` and mapped by `X/DZp`), enum `EnumC32057Dzg`: `NONE` (`"none"`, disabled, always pass), `LOG_ONLY` (`"log_only"`, verify + log, never block), `ENFORCE_BLOCKING` (`"enforce_blocking"`, a failed check returns `false`). Result stored as `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, persisted in SQLite column `bot_message_info.signature_validation_status` (table also has `bot_client_public_key`).

### 9.3 Row rendering gate

`C30085D6v.A00` (row-type dispatcher) and `EOK`/`C32608EKo` (2.27.2.2: dispatcher `X/7Rs`, rows `X/82W` masked and `X/82X` preview; both log strings unchanged): if signature status is `FAILED` and flag **27635** is on (2.27.2.2: no numeric reader of `0x6bf3` found, only the flag tables; reader may use key objects, unresolved) → masked row `ConversationRowAiUnknownSenderMasked` ("signature verification failed"). Independently, if the sender JID is not present in the locally-synced bot-profile store (`C224899mg`, the same sync as `BotProfileSyncManagerImpl`) and flag **27355** is on (2.27.2.2: read in `X/7Rw` as `0x6adb`) → `ConversationRowAiUnknownSenderPreview` ("unknown sender with unconsented content"), a consent-gated preview rather than a hard block.

### 9.4 Real capture and live replay (tested)

A genuine Meta AI reply, captured client-side in a real conversation (own account, decrypted by the author's own client — not traffic interception), carried:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, a 64-byte (Ed25519-sized) `signature`, a 2-entry `certificateChain`.
- Leaf certificate: `CN=svc:wa-bot-msg-leaf`, Ed25519 key, issued by `Meta WA SS Int CA 2025-09`, chaining to `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`), validity ≈7 months (auto-rotated service cert) — the signing private key exists only in Meta's backend.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — a bot backend name not previously documented (see also "Hatch" in sections 1–6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, a sibling field of `botMetadata`.
- Delivery shape: `protocolMessage` with `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` (the first reply in a thread arrives pre-wrapped as an edit of a placeholder), `key.remoteJid` = the author's own JID.

**Test:** the exact `richResponseMessage` + `messageContextInfo.botMetadata` (signature and certificate chain byte-for-byte unchanged) was relayed via `relayMessage` from the author's own device — not the bot JID `867051314767696@bot` — to the author's own number (the same number already embedded in the signed bytes).

**Result:** the content rendered with full "AI" styling and the real text, labeled "Forwarded". Some deliveries of the identical payload instead showed "WhatsApp can't verify the security of this media. Only download if you trust the sender." with a Download action; tapping Download revealed the identical content, matching the `DOWNLOAD_CONSENT_ACCEPTED` status and the "unknown sender with unconsented content" code path in 9.3. One delivery showed a generic "your version of WhatsApp doesn't support it" fallback instead; cause not established (unknown).

**Conclusion (tested):** the cryptographic check in 9.2 binds to *(content, phone number)*, not to the live sender's identity or JID. A validly-signed `richResponseMessage` can be replayed from a non-bot sender and still pass signature verification, as long as the recipient's number matches the number baked into the signature — the receiving client renders it as genuine AI content (at most gated by a one-tap, cosmetic "unknown sender" consent step, not a hard block). This is a content-authenticity mechanism, not a sender-authenticity one; WhatsApp's own Signal-layer encryption, not this signature, is what authenticates the live sender.

### 9.5 Certificate-revocation-list (CRL) check (new in 2.26.45.10, found)

The chain-validation step in 9.2 (step 1, "certificate-chain validation... via `HFg.A01`") gained a CRL check against both the leaf and intermediate certificates in `certificateChain`, ahead of the Ed25519 signature-over-(phone, content) check (9.2 step 3). Classes: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), called from the 2.26.45.10 chain-validation class `BotSignatureVerificationCertificateManager` (`LX/HEe`; 2.27.2.2: `X/GuR` — renamed successor of `BotSignatureVerificationUtils`/`C33259EeB` from 9.2; same class, confirmed by shared log strings `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **GraphQL op**: `FetchBotPKICRL` on `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 in `assets/whatsapp-android-mex_client_persist_ids.json`, unchanged from 2.26.45.10; found in a shipped asset, never tested live) — request field `crl_name`, response `xwa2FetchFeaturePkiCrl` holding the CRL as a raw DER byte blob (not a pre-parsed revoked-serial list) plus `fetchedAt`/`nextUpdate` timestamps and a revoked-entry count.
- **Two CRLs in use**, by name: `whatsapp_simple_signal` for the **leaf** certificate, `whatsapp_feature` for the **intermediate** certificate (log strings `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, same pair for "Intermediate").
- **Trust anchor**: a 40-year root certificate pinned as a PEM literal inside `LX/HEe` (2.27.2.2: the same PEM, one literal in `X/GuR`; subject `Meta WA Feature Root CA`, validity 2025-09-04 to 2065-09-04 read from its DER) — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, EC key, valid 2025-09-04 to 2065-09-04. Each fetched CRL's own signature is verified against the relevant issuer's public key (`X509CRL.verify(...)`) before its revoked list is trusted — except for `whatsapp_simple_signal`, which is special-cased to skip that self-verification step (`inferred` reason, not resolved).
- **Caching/refresh**: per-`crlName` `SharedPreferences` cache (`crl-data`/`crl-fetched-at`/`crl-next-update`), prefetched once at app init after the user is registered and the DB is ready (log: `"BotPkiCrlManager/...starting CRL prefetch"`), refreshed on a timer keyed to the CRL's own `nextUpdate` (floored at 60s), and fetched on-demand with a backoff window if the cache is missing/stale when a check runs.
- **Effect**: a revoked leaf or intermediate certificate fails chain validation the same way an already-expired one did — this feeds the existing `E05` status (`FAILED`) and `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` gate from 9.2 step 4, not a new, separate enforcement path.
- **Tier**: found — op, namespace, both crlNames, cache/refresh mechanics, call sites, pinned root certificate. Inferred — exact revoked-entry byte layout (serial vs. full cert bytes) and the reason `whatsapp_simple_signal` skips CRL self-verification. All static analysis; no revoked certificate was observed in practice.
- **Client/Baileys surface**: `FetchBotPKICRL` is a concrete, named MEX op reachable the same way other `whatsapp-android-mex` ops are, but it only feeds client-side trust decisions about bot-message certificates — it has no effect on what a non-client sender can relay (9.4's replay result is unaffected: revocation only changes outcomes for an actually-revoked cert, which this never exercises).

---

## 10. Baileys Fix

No working implementation is claimed. What follows is a structural sketch of where fields live per 2.26.41.6, marked **inferred**; it has not been run against a server.

### 9.1 Target

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

Whether the `bot` server string works as a Baileys relay target, and how the server derives the final stanza `to`, is unknown.

### 9.2 Field placement (shape only)

```ts
// inferred shape, field numbers found in 2.26.41.6
const content = {
  botInvokeMessage: {            // Message 67, wrapper with message = 1 (found; wrap is conditional, see 5)
    message: {
      extendedTextMessage: { text }
    }
  },
  // Placement of messageContextInfo (outer Message vs. inner message) is unresolved.
  messageContextInfo: {          // Message 35
    botMetadata: {               // MessageContextInfo 7
      personaId: '1807055946647697$1', // BotMetadata 2: profile persona string (found in C223219iv for Hatch)
      invokerJid: yourJid,             // BotMetadata 5: field exists; writer not read
      timezone: 'Europe/Berlin',       // BotMetadata 8: client sets the TimeZone ID when advertising capabilities (Hatch)
      capabilityMetadata: { capabilities: [/* EnumC32144E2q numbers, Hatch only */] } // BotMetadata 13
      // aiConversationContext (20): field exists; client write not traced, do not invent a value
    }
  }
}
```

- Embedding of `botMetadata` in `messageContextInfo` (field 7) is **found**. `capabilityMetadata` (13) and `timezone` (8) are written by the client only for Hatch destinations (found); their server-side requirement is unknown. Whether the `baron-baileys-v2` proto already has these fields is not checked; if not, the proto must be extended (inferred).
- `isSupportAiMessage` (70) and `botMessageInvokerJid` (58) are `WebMessageInfo` fields. Whether they must be present on the wire is unknown; do not put them in `contextInfo` (that was wrong in 2.26.26.4's report).
- `botTargetId`: no client writer anywhere in the decompiled code (found); do not set it.
- Exact wrapping (`botInvokeMessage.message` containing the real message vs. alongside) follows `F2K` / `C33284Eea` re-wrapping; the exact serialized result was not reproduced (unknown).

### 9.3 Response handling

- Rich replies: `Message.richResponseMessage` is field **97** (found). Parse that, not field 77.
- Remove chunk handling: `chunkOrder` / `isLastChunk` are not Meta AI streaming fields (6.2).
- Hatch `ProtocolMessage.aiMetadataOperation` (31) is the JSON-request channel; plain chat replies are not shown to use it.

### 9.4 Conversation context

`BotMetadata.aiConversationContext` (20) exists. That the server returns updated state in replies and that it must be echoed back is **inferred** (from the field name and the 2.26.26.4 report); not verified.

---

## 11. Flows

### 10.1 Chat message to the bot (found client side, inferred server side)

```
[Client] outgoing Message
    │  F2K / C33284Eea: Message.botInvokeMessage = BD2{ message = original }
    │  C33473Ehf: messageContextInfo.botMetadata{ personaId = profile.A0A, ... }
    │  D36 hooks: WebMessageInfo.botMessageInvokerJid (58), isSupportAiMessage (70)
    ▼
[Routing] AbstractC24760wu.A01: LID 165332417282214 → bot 1807055946647698
    │  phone JID → bot JID via PN→FBID table
    ▼
[WA Server] (not observed; inferred) → Meta AI backend
    ▼
[Client] incoming Message.richResponseMessage (97)  →  AiRichResponseFooterView / UnifiedResponseActionHandlerFactory
```

### 10.2 Hatch metadata request (found client side)

```
[Feature code] HF1.A01(jid, method, params)
    │  requestId = random; A03[requestId] = GuR(method, onPart); A04[requestId] = continuation
    ▼
JSON {"version":1,"type":"req","payload":{"method","params","accepts_encoding"}} → bytes
    ▼
Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
    ▼
[WA Server] (not observed)
    ▼
Response: matched by requestId (inferred) → continuation resumes; timeout → GDB.A00
```

---

## 12. Changes vs 2.26.26.4

| Item | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legacy, flag 25119 | Not present. 25119 only in flag tables, no reader |
| JIDs 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 are `bot` server (`C24770wv`); 165332417282214 is `lid` (`C14080dr`) |
| New JID constants | none listed | `1807055946647699` (CoEx v2 bot-envelope / device-set target), `2942131436135992` (default Meta AI profile JID, bot-JID test `A07`), `867051314767696555` (second `A07` member, purpose unknown), `17015557208` (PN of Meta AI, `A04`) |
| `$1` suffix | On routing JID, `C1A2.A00/A01` | Not on JID; appended to persona ID string (`C24121Ab2`, `C223219iv`) |
| Routing conversion | `$1` append | `AbstractC24760wu.A01`: LID `165332417282214` → bot `…698`, PN → bot via FBID table |
| Flag names 25119/26189/27083 | `ai_*` flag names | Strings are feature-list entries (`C25056AqU`); 26190 = Hatch profile JSON; 37227/37852/37054 gate Hatch capability values 76 / 77 / 79 |
| `richResponseMessage` | Field 77 | Field 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 on "WebMessageInfo" | 67 / 100 / 104 on `Message`; also 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` never written |
| BotMetadata location | "embedded in message" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | Profile persona string, e.g. `1807055946647697$1`; `meta_ai` is a bot type label |
| Plugin types | 8, 9, 15 | Same, enum has 18 values (to 17) |
| Action enum | Value enum 1/2/3 | oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| Hatch JSON envelope | `method`, `params` top-level | Nested under `payload`; adds `accepts_encoding` |
| Hatch carrier | Standard message, class `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; adds `bizAiMetadataSync` (2) |
| Bot signature verification | not documented | New: `BotMetadata.verificationMetadata` (27), EdDSA + X.509 cert chain over (content, phone number); tested live, binds to phone number not live sender (section 9) |
| Pending maps | One (`A02`) | Two: `A04` continuations, `A03` `GuR` part callbacks |
| Streaming fields | One Meta AI chunk table | `chunkOrder` (history sync), `isLastChunk` (TEE message), `streamingSidecar` (media); `clientStreaming`/`serverStreaming` not found |
| Profile sync interval | "every ~1 min" | 1 min is WorkManager backoff, not a period |
| `MetaAiMemoryStore` | Present | Not found by name; table `meta_ai_memory` (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) found |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Present | Present |
| Typing indicator (chatstates) | Found | Found: outgoing `<chatstate><composing/></chatstate>`, with `<bot jid/>` when a bot is mentioned (`C199098dN.A01`); incoming `composing`/`paused` via generic handler `C40511kx`, no bot-specific branch |
| Capability advertisement | not documented | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) for Hatch; flags 37227 / 37852 / 37054 map to enum values 76 / 77 / 79 |
| Hatch request examples | not documented | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |

---

## 13. 2.27.2.2 refresh (2026-12-31)

Scope: WhatsApp 2.27.2.2 (consumer; Business twin where noted), static analysis only (apktool smali tree, 2.27.2.2 proto extract, research archive deltas). Nothing is `tested` on 2.27.2.2; the live replay in 9.4 stays a 2.26.41.6-era result. Sections 1-12 keep their 2.26.41.6 text; changed claims carry an inline `(2.27.2.2 ...)` tag.

### 13.1 Ids re-resolved in 2.27.2.2

| Entity | 2.27.2.2 id | Basis |
|--------|-------------|-------|
| Bot JID type / factory | `X/18j` / `X/18m` (server literal `bot`) | `X/1w7.<clinit>` builds JIDs with `X/18m.A01` |
| Bot JID constants | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; sets `A03`, `A04`, `A05`) | smali |
| JID mapping / tests | `X/18i` (`A00` = `2942131436135992`; `A02` "needs FBID migration" → …698; `A08(jid)` = the old `A07` bot-JID test; `A0D(String)` = user-string set) | smali |
| Gating | `X/0wi` (`A07` Hatch, `A0g(Jid)` per-JID gate, `A04(Jid)` card-type set) | smali |
| Capability builder / enum | `X/DCv` (`CeM`) / `X/2Aa` (98 values, highest number 100) | smali |
| Hatch card-type enum | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | smali |
| Hatch flag-name tables | `X/QHb` | smali |
| Hatch request manager | `HatchMetadataRequestManager` (real name, `smali_classes12`) | file name |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| AI-metadata carrier | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | proto |
| Bot signature utils / cert manager | `X/EJV`, `X/EoQ` / `X/GuR` | log strings |
| Thread-kind enum | `X/4Ra` | smali |
| Bot-type string mapper | `X/3Kf` | smali |

Not re-resolved (old ids kept with their 2.26.41.6 tag): `Hf6` (proto builder), `C199348dm` (bot profile record), `C24121Ab2`, `C33473Ehf`, `D36` hooks (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, `BB2`'s builder path.

### 13.2 JIDs

| Item | 2.27.2.2 | Tier |
|------|----------|------|
| Fallback `…698` and LID `165332417282214` gate | No flag gate in `X/0wi.A0g` (true); flag 27083 is in flag tables only. Hatch `…697` still gated by `A07()` (prop 26189) | found |
| `1273596044787272` (not listed above) | Third member of the string set `X/18i.A07` (with `2942131436135992` and `867051314767696555`, tested by `A0D(String user)`); default business-assistant profile in `X/38A` with persona string `1273596044787272$850249627752703` and an intro text for a business assistant; also compared in `X/EQ4` (log `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). First version carrying it is not checked | found (usage); purpose beyond that unknown |
| `1807055946647699` | Present only in `X/ENX`; the CoEx v2 log `coexv2 attached bot envelope` is in `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | Present in `X/18i` (`A00`, singleton `A03`, PN check in `A05`), same roles as in 2.1 | found |
| `$1` suffix | Hardcoded `1807055946647697$1` in `X/389`; routing helper `X/18i.A02` returns the plain …698 BotJid; no `$1` appended to a JID found | found |

### 13.3 Hatch flag names and capability gating

In 2.27.2.2 the Hatch gates are looked up by name: `X/0wi.A02(name, fallback)` and `X/QHb` tables map `ai_hatch_*` names to prop ids. The pairing below is read from the constant order in `X/QHb.<clinit>` (found); how the lookup resolves a name to its id was not traced.

| Prop ID | Name | Gate | Capability (number) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (name only) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (name only) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (name only) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` builds the card-type set (`X/DYm`), `X/DCv` maps it to capabilities and adds `timezone` to `BotMetadata`. The 5 card types and the mapping of the first four rows match the 2.26.41.6 table in 5 (found; the 76/77/78/79/81 numbers are the second constructor argument of `X/2Aa`). The other `ai_hatch_*` names in `X/QHb`/`X/0wi` (found, names only, roles not traced): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

Capability enum `X/2Aa` also lists (found, names and numbers): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Which of these the client advertises, and for which JID, was not traced for the rows not in the table above (unknown); that numbers equal proto numbers stays inferred.

### 13.4 Bot signature verification: 2.27.2.2 strings

Re-checked and unchanged (found): signed bytes start with the constant `"1"`; proof use cases `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; enforcement string from config 19590 (`none` / `log_only` / `enforce_blocking`); CRL names `whatsapp_simple_signal` (leaf) and `whatsapp_feature` (intermediate); `FetchBotPKICRL` request field `crl_name`; table/column `bot_message_info.signature_validation_status` and `bot_client_public_key`.

New strings seen in `X/EoQ` / `X/GuR` (found; whether they are new vs 2.26.41.6 is not checked, semantics not traced):

| String | Where |
|--------|-------|
| Failure reasons `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Origin tags `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Log "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

Effect on the 9.4 replay result: unknown. The forward-data check suggests forwarded AI messages are handled by a separate branch; the 9.4 test was not repeated, so its conclusion is only established for the build it was run on.

### 13.5 Other 2.27.2.2 deltas (research archive-sourced, found unless marked)

| Item | Fact | Tier |
|------|------|------|
| Welcome-message request | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) gained `activationVariant` **4** (uint32). Sent only when the stored variant is > 0, with trigger `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Variant 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; stored in pref `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`, `X/F99`). Business twin `CRV` has the field | found (field, enum, prefs); purpose inferred |
| TEE / Private Processing request fields (channel behind Private Search, not chat messages) | `agentStateRootKey` 20 on the TEE chat request (`C0477PYc`); `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) and `agentStateRootStatus` 10 (values `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...) on the response header `C0479PYe`; `senderDeviceId` 22 on `C0488PYn` (no writer found); `teeClusterAssignmentAction` 103 carries `clusterId`, `membershipPublicKey`, `tier`. The `configOverrides` map "additions" in the diff are an extractor artefact, not a wire change. Purposes inferred; the client does not read the two new response enums in this build | found (fields); inferred (purpose) |
| `libohai.so` (attested-enclave transport, see 7.1a) | 303,496 B, 22 exports and 209 imports identical to 2.26.49.6; code growth is in the attestation path: a Cluster-Manager (CM) / GA proof layer on top of the cluster-membership check, a trusted-time-vs-device-clock check, and a stricter policy loader. HPKE/OHTTP/BHTTP core unchanged. Minor change | found (strings, sizes); inferred (mechanism) |
| `libtranscription_executorch.so` (new) | 26,040 B JNI bridge between the on-device voice-message transcription engine (`SraVaaniNatives`) and `libexecutorch.so`; encoder / decoder-step / joint-step style natives. Not part of the Meta AI chat path; no link to Meta AI was found | found (ELF, natives); inferred (purpose) |
| Business build | `BotMetadata` twin `C0172CTn` has the same fields 46-48; TEE twins carry the same fields at the same numbers; Business smali was not re-read for this report | found (proto only) |

### 13.6 Not re-verified against 2.27.2.2

Sections kept as 2.26.41.6 text without a 2.27.2.2 check: 4.2 writers (`C34385EwW`, `C34378EwP`) and `botTargetId` "no writer"; 4.3 `teeBotMetadata`; 5 send path details (`GwX`, `C37393GKy`, `138`, `Hf6`), request ids `C20F.A0x()`; 6.1 transport statement; 6.3 content types; 6.4 incoming handler; 7.1 query-send class ids (`LX/D1D`, `LX/JjA`) and the unchanged-pipeline statement for `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (only the class files were confirmed present); 9.1-9.4 beyond the items in 13.4 (the `tested` replay is not repeatable from static analysis); 10 Baileys sketch and 11 flows (inferred, class ids old); 12 comparison table (history to 2.26.41.6). Flag 27635 reader unresolved. No claim here is `tested`; none of the doc_ids was exercised on a live server.
