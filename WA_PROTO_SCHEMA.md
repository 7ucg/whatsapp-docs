# WhatsApp Protobuf Schema Recovery — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** How the complete protobuf schema of the WhatsApp Android APK is recovered from protobuf-lite classes (RawMessageInfo layout and constants, Object[] name arrays, extraction pipeline), the 2.27.2.2 results for consumer and Business, the name-independent diff against 2.26.49.6, notable deltas by topic, how to use the Cobalt `name_map`, and the downloadable reconstructed `.proto` files

---

## 1. Overview

WhatsApp Android ships every wire message as a protobuf-lite `GeneratedMessageLite` class. Each class carries its own schema in one call inside `dynamicMethod()`: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (a few classes build `new RawMessageInfo(...)` directly). The info string is the `RawMessageInfo` stream (field numbers, wire types, oneof/has-bit layout); the `Object[]` holds the field names (`"name_"`) and the class references for enum, repeated-message, oneof and map fields. The research archive tool `Tools/proto-extractor` decodes both and rebuilds one protoc-valid `proto2` file plus a machine-readable `schema.json`. This is the source of every proto field table in this repo's reports.

| Artifact | What it is | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Extractor output; message and enum type names are obfuscated class ids | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | Same schema with part of the types renamed to real names by matching against Cobalt's WhatsApp-Web proto | `inferred` (renames) |
| `diff-from-<old>.md` | Name-independent structural diff between two builds | `found` (structure), `inferred` (readings) |
| Downloads (section 10) | This project's own reconstruction of 2.27.2.2, consumer and Business, with a disclaimer header | `found` / `inferred` as above |

What is recovered exactly (`found`): field number, field name, wire type, label (optional / repeated / oneof member / map), oneof grouping, map key and value kinds, message-field class links. What is **not** recovered: real type names (the build is obfuscated), most enum values (section 5.3), the names of oneof members and of 83 consumer fields (section 3.4).

2.27.2.2 at a glance (consumer `com.whatsapp`, Business `com.whatsapp.w4b`, both versionCode 270200200, `found`):

| | Consumer | Business | 2.26.49.6 consumer |
|---|---|---|---|
| Message classes | **1102** | **971** | 1087 |
| Enum declarations | **256** | **256** | 248 |
| `fieldN` placeholders | 83 | 84 | 82 |
| Diff vs previous build, as emitted (identical / changed / unmatched) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Same diff, map-normalised (section 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

Related reports: pipeline context and the other extraction steps in [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) section 6; the topic reports named in section 7 for what each new field does.

---

## 2. Where the schema sits in the APK

### 2.1 The two carriers

| Carrier | Content | Form in smali / Java |
|---|---|---|
| Info string | Binary layout: field numbers, type bits, has-bit/oneof indexes | A Java `String` of UTF-16 chars passed to `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | Field names with trailing underscore (`"mimetype_"`), oneof names and has-bit holders, class refs (enum verifier, message class, map-entry holder) | An array literal, or built by helper methods (`X.A1b(2)` returns the array; `X.A0v(objArr, "name_")` fills slots; `X.A1F("type_", verifier, objArr)` takes the array as a non-first argument) |

Singular message-typed fields carry **no** ref in the array; their class comes from the Java field declaration. Enum fields carry an `EnumVerifier` ref, whose `forNumber` target is the enum class. Map fields carry a `MapEntryLite(...)` holder that gives the key and value kinds (message values keep their class).

### 2.2 Classes without a decompiled body

Old research dirs came from a full-jadx run. A full jadx run over `base.apk` (1.5.6 and 1.5.7 alike) writes only about 740 of about 1075 protobuf classes (`found` in the research archive `NOTE.md` for 2.26.49.6; the script comment says "about 390 of about 1130", the two figures are not reconciled). The cause is `unknown`. The reference method since 2.26.49.6 feeds jadx only the smali of the protobuf classes (section 4).

---

## 3. Decoding the RawMessageInfo stream

All of this is read from `Tools/proto-extractor/wa_proto_extractor.py` (`found`) and was validated field by field against `ClientPayload` in the research archive.

### 3.1 Reader

The info string is read as a stream of integers. A char below `0xD800` is the value; a char at or above `0xD800` starts a continuation: low 13 bits (`& 0x1FFF`) of each char are shifted in 13 bits at a time until a char below `0xD800` ends the number.

### 3.2 Header and per-field layout

| Part | Ints read | Meaning |
|---|---|---|
| Header | `flags`, `fieldCount` | `fieldCount == 0` ends the stream (empty message, 3 in 2.27.2.2: `PUe`, `D1V`, `D1U`) |
| Header, if `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Layout counts; `numEntries` is the number of field records that follow |
| Per field | `number`, `typeBits` | Field number and type word |
| Per field, conditional | third int | Has-bit index (singular proto2 field) or oneof index (oneof member); absent for repeated, packed and map fields |

Worked headers from the 2.27.2.2 `schema.json`: `Any` has `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (fields 1 `string`, 2 `bytes`); `EngineState` has `entries 2, repc 1` (field 1 repeated `Any`, field 2 singular message).

### 3.3 Constants (type word)

| Constant | Value | Use | Tier |
|---|---|---|---|
| Ordinal mask | `typeBits & 0x3F` | protobuf-lite `FieldType` ordinal | `found` |
| Presence flag | `typeBits & 0x1000` | A third int (has-bit index) follows | `found` |
| Oneof member | `typeBits & 0xFF` in **51..101** | Ordinal = value − **51**; the third int is the oneof index; members share their oneof's name slot | `found` |
| Regular range | ordinals 0..50 (also `0x80`-flagged 0..50 per the code comment) | Never lands in 51..101, which keeps the oneof test unambiguous | `found` (comment); meaning of the `0x80` bit not documented, section 11 |

Ordinal table used by the extractor:

| Ordinal | Kind | Label |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | same scalar kinds in the same order, unpacked | repeated |
| 35..48 | packed scalar kinds (`double` .. `sint64`) | repeated |
| 49 | `group` list | repeated |
| 50 | map | map |

### 3.4 Pairing with the Object[] and naming rules

| Rule | Detail | Tier |
|---|---|---|
| Leading slots | `oneofCount * 2 + hasBitsCount` slots at the start of the array are skipped (oneof name/case holders, has-bit field names) | `found` |
| Regular field | Consumes one `name_` slot; enum, repeated-message, oneof message/enum and map fields additionally consume one class-ref slot | `found` |
| Oneof member name | Not recoverable: named `<oneofName>__<number>` (e.g. `request__19`, `result__2`); these are placeholders, not WhatsApp names | `found` |
| Missing name slot | Named `field<number>`, class gets a `warn`: 82 consumer messages warn at field #1, one at field #2 (83 total); cause: a helper form the array builder inlining did not resolve | `found` (count), cause `inferred` |
| Invalid Java class names | jadx keeps names like `1Tb` from raw smali; the extractor prefixes `C` so protoc accepts them (hence ids such as `C0258DAx`) | `found` |
| Open enums | proto3-style open enums store no verifier, so the class is not recoverable: field typed `int32 /* open enum, class not recoverable */` (132 consumer fields, 47 Business) | `found` |
| Enum value names | Value names that collide across enums are prefixed (proto enum values are globally scoped); enums with no recovered value get a synthesised `<id>_UNSET = 0` | `found` |

### 3.5 Parse acceptance

`decode_info` tries two presence strategies in order: (a) a third int only for singular ordinals below 18 with `0x1000`, (b) a third int whenever `0x1000` is set. A parse is accepted only if the reader reaches the end of the string, exactly `numEntries` fields were read, field numbers are ascending and inside `[minFieldNum, maxFieldNum]`. 2.27.2.2 result: **0 parse failures** in both builds (`found`, `parse_ok` in `schema.json`).

---

## 4. Extraction pipeline

| Step | Command / tool | Detail |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | Select smali files that mention `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` or `forNumber`, minus `com/google`, `org`, `androidx`, `kotlin` |
| 2 | same script | Add the helper classes that fill the `Object[]` arrays (`invoke-static` targets returning `Object[]` or taking `[Ljava/lang/Object;`) |
| 3 | `jadx -j 2` (`-Xmx4g`) over only those files | Output in `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | Writes `whatsapp.proto` and `schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | Writes `name_map.json` and `whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | Validity check (`protoc OK` for both 2.27.2.2 outputs, re-run on the downloads in section 10) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Structural diff, section 6 |

Pitfalls found in 2.26.49.6 and kept as rules (research archive `NOTE.md`, `found`):

| Symptom | Cause | Fix |
|---|---|---|
| Field names shifted against numbers (AudioMessage field 2 named `seconds`) | Helper classes missing from the jadx input | Include the helper smali (step 2) |
| Enum fields lose their class (15 enums instead of 248) | Local verifier alias (`Internal.EnumVerifier v = X.A00;`) not inlined | Inline the alias in the extractor |
| `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` and others missing | Those classes call `new RawMessageInfo(...)` directly | `RawMessageInfo` must be in the selection |
| `protoc` rejects an id | Class name starts with a digit | `C` prefix (section 3.4) |
| Counts and name-based diffs for 2.26.47.6 / 2.26.48.10 and older are not evidence | Full-jadx runs are incomplete and their names can be shifted | Use the name-independent diff; re-extract with the smali route |

Re-check against the 2.27.2.2 trees (this report, `found`): smali files outside library packages that mention `newMessageInfo` or `RawMessageInfo` number **1102** (consumer) and **971** (Business), equal to the extracted message counts. Direct `new-instance ... RawMessageInfo` sites: 4 (consumer) and 8 (Business), against 12 direct-constructor classes named for 2.26.49.6; not reconciled (section 11).

---

## 5. 2.27.2.2 results

### 5.1 Counts

Counted from the `schema.json` and `.proto` files in `Tools/proto-extractor/research/` (`found`):

| Metric | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| Message classes | 1102 | 971 | 1087 |
| Classes with at least one field | 1099 | 969 | 1084 |
| Fields | 5255 | 4728 | 5156 |
| optional / repeated / oneof member / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Messages containing a oneof | 45 | not counted | not counted |
| Largest class | `C0260DAz`, 119 fields (the top-level `Message` container, see 5.4) | `C0175CTq`, 119 fields | not counted |
| Enum declarations | 256 | 256 | 248 |
| Enum-typed fields (with class / open) | 432 (300 / 132) | 346 (299 / 47) | not counted |
| Parse failures | 0 | 0 | 0 |
| `.proto` size (deobfuscated file) | 9,899 lines | 8,968 lines | not counted |

Earlier build sizes for context (research archive README, `found`): 2.26.36.1 1035 messages / 4778 fields, 2.26.38.10 1052 / 4864; both from full-jadx runs and incomplete by the section 2.2 finding.

### 5.2 Consumer versus Business

| Finding | Value | Tier |
|---|---|---|
| Message classes only in consumer (count difference) | 131 | `found` |
| Consumer classes whose structural signature (field number, kind, label) occurs in no Business class | 61 | `found` (own re-run) |
| Business classes with no consumer equivalent | 3 | `found` (own re-run) |
| Content of the 61 | Almost all one cluster: wearable / smart-glasses host protocol (call-engine state, camera and codec-avatar control, thread / message / contact / file-transfer records, device and battery state); examples `Call`, `CallIntent`, `CameraHardware`, `D91` (calls, checklists, hold states), `DAD` (glasses hinge, mount, thermal), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (field names); role `inferred` |
| The 3 Business-only | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); onboarding-provider and task-list shapes | `found` (fields); role `inferred` |

The consumer-only wearable cluster matches the Hera call-engine note in [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) and the tethered/peripheral pairing in [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 Enum values are mostly not recovered

| Fact (2.27.2.2) | Consumer | Business | Tier |
|---|---|---|---|
| Enum declarations in the generated `.proto` | 256 | 256 | `found` |
| Declarations that are only a synthesised `<id>_UNSET = 0` stub | 240 | 241 | `found` |
| Declarations with real values | 16 (389 values in the file) | 15 | `found` |
| Same in 2.26.49.6 | 15 with values, 233 stubs of 248 | | `found` |

The "256 enums resolved" figures in the research archive `NOTE.md` therefore count enum **declarations and links**, not enums with values. Worked example: field 4 of `C0170D7k` (`CompanionEphemeralIdentity`, pairing) is typed `enum Q32` and the proto shows `Q32_UNSET = 0`; the smali of `X/Q32` carries the constant name `XWING`, and [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) records `XWING = 1`. To get values for a stub enum, read the enum class in the apktool smali (constant strings plus the constructor ordinal/value arguments). The cause of the stubs matches the decompiler-coupling note in the research archive README (jadx 1.5.6 renders protobuf enums as `new Enum("NAME", ord, number)` initialisers that the extractor's `NAME(value)` / `forNumber` parser does not read), but I did not re-verify that mechanism here: `inferred`.

The 16 enums with values in the consumer file include `ConnectType` (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` and so on).

### 5.4 Which classes carry real names

`deobfuscate.py` renames only classes it can match to Cobalt's WhatsApp-Web proto, and none of the large Android-side containers is among them:

| Class (2.27.2.2) | Role | In `name_map`? |
|---|---|---|
| `C0260DAz` (119 fields) | top-level `Message` | no |
| `PXV` (96 fields) | `SyncActionValue` (app-state, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | no |
| `C0241DAd` (66 fields) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | no |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | no |
| `C0257DAw` (45 fields) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | no |
| `C1lg`, `C28Z` | Noise `ClientHello`, certificate-chain details ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | no |

The roles in the middle column come from the topic reports (identification by field set and call sites, `inferred` where those reports say so), not from `name_map.json`.

---

## 6. Diff between builds

### 6.1 Method

`diff_versions.py` identifies a class by its set of `(field number, normalised type, label)`. The type is normalised by `re.sub(r'^(msg|enum):.*', r'\1', type)`, so message and enum refs lose their (rotating) class id. Match order per new class: identical set; else the old class with the highest Jaccard similarity if at least 0.6 ("changed"); else unmatched. Names prove nothing, because class ids rotate per build. Evidence is `found` (static), never `tested`.

### 6.2 Map-holder artefact

The normalisation does **not** cover map fields: a map field's type is `map:<holder class id>`, and the holder id rotates like every other id (example: `configOverrides` is `map:Ptf` on `POb` in 2.26.49.6 and `map:QGR` on `PY5` in 2.27.2.2, with identical field numbers, names and kinds). Any class with a map field therefore falls out of "identical". I re-ran the same algorithm with `map` added to the normalised kinds (own check on the research archive `schema.json` files, `found`):

| | Consumer as emitted | Consumer map-normalised | Business as emitted | Business map-normalised |
|---|---|---|---|---|
| Identical | 1046 | **1067** | 924 | **945** |
| Changed (similarity >= 0.6) | 37 | **25** | 30 | **19** |
| Unmatched (new or heavily changed) | 16 | **7** | 15 | **5** |
| Old classes without partner | 12 | 2 | 11 | 1 |

12 of the 37 changed rows and 9 of the 16 unmatched rows are map-holder artefacts (all `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` and similar). The research archive `NOTE.md` words this as the map's key/value kind changing in the extractor's normalisation; the cause visible in `diff_versions.py` is the holder class id. [WA_META_AI.md](./WA_META_AI.md) already states that the `configOverrides` additions are an extractor artefact.

Of the remaining 25 changed rows, 23 add fields (section 7). Two (`D6Y`, `D7G`) add nothing: they are 3-field classes whose signature is a subset of an unrelated 4-field old class (similarity 0.75), so the "changed" row is a coincidence, not a removed field.

### 6.3 What the diff cannot see

| Blind spot | Effect |
|---|---|
| Field renames with unchanged number and kind | Reported as identical |
| Type change inside a kind (`int32` to `int64`, one enum class to another) | Reported as identical |
| Enum value changes | Not diffed by this tool; only 16 enums have values at all (5.3) |
| Message class swapped for another class of the same shape | Reported as identical |
| Removed fields in a matched class | Listed in the "removed" column only when the class still matches at 0.6 or more |

---

## 7. Notable deltas by topic (2.26.49.6 to 2.27.2.2)

Consumer ids first, Business twin in brackets where the diff gives one. Ids are 2.27.2.2 ids and rotate. Field numbers, names and kinds are `found`; purpose is `inferred` unless the linked report says otherwise. Obfuscated message ids below carry no real name in `name_map` unless stated.

| Topic | Class id (Business) | Delta | Report |
|---|---|---|---|
| App-state sync | `PXV` (`C0375F1n`), `SyncActionValue` | New fields **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| TEE cluster tier | `PWE` (`a28`) | Field **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Label schedule | `D9D` (`F1J`), unmatched as new | 6 fields: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Channels migration | `C0171D7l` (`C0354F0s`) | Field **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Pairing, post-quantum | `C0170D7k` (`C0351F0p`) companion identity | Field **4** `offeredSuite` (enum `Q32`, value `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, post-quantum | `PWQ` (`C0352F0q`) primary identity | Field **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Pairing, post-quantum | `D6Y` first message; `C0400PVd` (`Ui9`) unmatched | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: fields **16** `primaryEphemeralIdentity` and **17** `shortcakeMessage2` (bytes), referenced by no other schema class | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Noise handshake | `C1lg` (`C1l6`) `ClientHello` | Field **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Noise certificate chain | `C28Z` (`C27j`) | Fields **6** `altKey` (bytes), **8** `certificateProfile` (enum, 7 values with `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65` names, values recovered) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / bot | `C0257DAw` (`C0172CTn`) `BotMetadata` | Fields **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / bot | `D83` (`CRV`), reached through `C0259DAy` field 20 `requestWelcomeMessageMetadata` | Field **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing request | `C0477PYc` (`C0461Ujp`) TEE chat request | Field **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing response | `C0479PYe` (`C0463Ujr`) common response metadata | Fields **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (enums) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `C0488PYn` (`C0471Ujz`) | Field **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `PYU` (`C0453Ujh`), request member 19 of the envelope `C0489PYo` | Grew from 3 fields (`userJid`, `labyrinthReadBundle`, `userRootKey`, old `SaG`) to 6: new **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | not covered elsewhere; field names only |
| TEE / private processing | `C0557Xvz` (`a31`), referenced as `indexStatus` by `PY4` | 20-field index status: `status` enum, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (the Business copy names field 1 `field1`) | not covered elsewhere; field names only |
| Messages / history | `C0241DAd` (`C0374F1m`) `Conversation` | Field **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Messages | `PXT` (`C0440Uiu`) 36-field message record | Fields **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | not covered elsewhere |
| Scheduled status | `V7E` (`KOL`), unmatched as new | 7 fields (`content` is the `Message` container, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); local on-disk payload of scheduled status posts, not a stanza payload | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Tethered peripheral replies | `PXH` (`C0480a2i`) | Field **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Wearable host (consumer only) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** and `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Wearable / peripheral host | `PWM` unmatched; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` unmatched | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` field **3** `sortOrder` (enum); `C0448PWz` field **7** `isGroup`; `C0415PVs`: `threadId`, oneof result (`PXL` or enum) | not covered elsewhere |
| Coexistence / agent edit | `C28Y` (`C27i`) | Field **6** `sentByAgentPairingId` (string) | not covered elsewhere |
| Enum additions (value sets) | 25-value `AssociationType` (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | not covered elsewhere |
| Enum additions (value sets) | 45-value platform enum (`C1bP`, shaped like companion `PlatformType`) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Enum additions (value sets) | 7-value `C1lo` (certificate profile) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; no 2.26.49.6 counterpart with values | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

The enum rows come from my own value-name-set comparison of the 16 value-bearing enums (Jaccard 0.96, 0.93 and 0.00 against the best old enum); all other enum changes are invisible (5.3). Business shows the same non-map deltas in the classes whose Business id is given; rows without one (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) have no changed Business twin, matching the consumer-only wearable block of section 5.2 (`D6Y` and `D7G` have Business twins that the diff lists without a name pairing, not assigned here).

---

## 8. Using name_map.json

### 8.1 Structure

`name_map.json` has three keys: `message_map` (`{obfuscatedId: realName}`), `enum_map` (same for enums) and `detail` (`{obfuscatedId: {real, qualified, method}}`). The key is whatever id the extractor shows, including ids that jadx left readable (`EngineState`, `Device`, `Call`).

| Statistic (2.27.2.2) | Consumer | Business |
|---|---|---|
| Message entries / distinct real names | 459 / 399 | 449 / 398 |
| Enum entries / distinct real names | 150 / 139 | 150 / 139 |
| Match method (messages) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Real names assigned to more than one class (names / classes) | 38 / 98 | 35 / 86 |
| Fields in mapped message classes | 1583 of 5255 (30%) | 1559 of 4728 (33%) |

Method meaning (research archive README): `field-names` is an exact field-name signature match against Cobalt's real-named proto; `combined` adds the structural fingerprint; `structural` is `(number, type category, label)` only (messages) or a value-name Jaccard of at least 0.6 (enums).

### 8.2 Recipes

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Resolve an id in a new build by shape instead of by name: take the field set `(number, name, type kind)` of the old class from the old `schema.json` and search the new `schema.json` for the class with the same set; `diff_versions.py` does exactly this at scale. Class names never carry over.

### 8.3 Pitfalls

| Pitfall | Evidence | Rule |
|---|---|---|
| One real name on several classes | `URLMetadata` on 7 consumer classes (all 1-field, mostly `structural`); `ADVSignedDeviceIdentity` on 4 (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` on `C0411PVo`, `V7C`, `C0469PXu` (field sets `musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields`, clearly different roles) | At most one class per real name is right. Treat names on tiny classes as `unknown`, not as a match, unless `method` is `field-names` and the class has several distinctive names |
| Spurious structural match | `EngineState` maps to `UnCountedAssociatedMessageListWithMessageBytes` though jadx kept the readable name `EngineState` | Prefer the readable class name when the extractor kept one |
| Cobalt vintage | The reference is a WhatsApp-Web proto vendored from Cobalt (MIT); Android carries about 40% more internal messages than Web (README, 2.26.36.1), and the biggest Android containers are unmapped (5.4) | A missing name means "not in the reference", not "does not exist" |
| Names are not versions | Real names are stable across builds, ids are not | Quote ids with their version tag, never an old id as current |

---

## 9. Reproducing and re-checking

| Task | How |
|---|---|
| Re-extract a build | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (needs `jadx` and `protoc`); 2.27.2.2 inputs: `WA-APK-BETA/2.27.2.2/apktool-base` and `2.27.2.2-business/apktool-base` |
| Diff two builds | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; add `map` to the normalising regex for the map-holder fix (6.2) |
| Check a class count | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` minus library paths (5.4 of this report: 1102 and 971) |
| Read an enum's values | Open the enum smali named by the field's `enum:<id>` and read the constant strings and ordinals (5.3) |
| Validate | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

Research archive research directories for 2.27.2.2 are `Tools/proto-extractor/research/2.27.2.2/` (consumer) and `.../2.27.2.2-business/` (Business). `NOTE.md` and `diff-from-2.26.49.6.md` sit in the consumer directory, `diff-from-2.26.49.5-business.md` in the Business one. Directories up to 2.26.48.10 come from full-jadx runs and are incomplete (2.2).

---

## 10. Downloads

Both files are this project's own reconstruction, **not Meta files and not an official schema**. Each starts with a header comment that says so. They are the research archive's `whatsapp-deobfuscated.proto` for 2.27.2.2 with that header prepended; `protoc` accepts both.

| File | Build | Messages / enums | Lines |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | consumer `com.whatsapp` | 1102 / 256 | 9,910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8,979 |

What to expect when reading them:

| Item | Reading rule |
|---|---|
| Type ids such as `C0260DAz` | Obfuscated 2.27.2.2 class ids, valid for this build only |
| Renamed types | `inferred` (section 8); verify duplicates |
| `fieldN` and `<group>__<number>` names | Placeholders, not WhatsApp names (3.4) |
| `<id>_UNSET = 0` enums | Value-less stubs (5.3) |
| `int32 /* open enum */` | Open enum, class unknown (3.4) |
| `syntax = "proto2"` | Presence and labels as read from the build |

---

## 11. Notes / limits

All analysis is static (apktool smali, jadx on selected smali, the research archive's extractor output). Nothing is tested against a live server, no traffic was intercepted, and no field in this report is `tested`; whether the client reads or writes a given new field is outside this page and is stated, where known, in the linked topic reports.

Not re-verified here: the extraction itself (I did not re-run `extract_from_smali.sh`); I re-counted classes, fields, labels, enums and name-map statistics from the research archive output files, re-grepped the smali class counts (5.4), re-ran the diff algorithm with map normalisation (6.2), and recomputed the enum value-set and consumer-versus-Business comparisons.

| # | Unknown or unverified item | Tier |
|---|---|---|
| 1 | Why a full jadx run drops about 390 of about 1075 protobuf classes (and why the script comment says about 1130) | `unknown` |
| 2 | Mechanism behind the 240 value-less enum stubs; the jadx enum-rendering explanation is from the research archive README and was not re-verified | `inferred` |
| 3 | Concrete enum classes of 132 consumer / 47 Business open-enum fields | `unknown` |
| 4 | Real names of the 83 / 84 `fieldN` slots and of all oneof members (`<group>__<number>`) | `unknown` |
| 5 | Which class owns a real name that `name_map` gives to several classes (38 names in consumer) | `unknown` |
| 6 | Real names of the unmapped large containers (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`): taken from the topic reports, not from `name_map` | `inferred` |
| 7 | Vintage of the vendored Cobalt reference proto | `unknown` |
| 8 | The 2 old consumer and 1 old Business classes left without partner by the map-normalised diff were not inspected | `unknown` |
| 9 | Direct `RawMessageInfo` constructors: 4 and 8 sites found, 12 classes named for 2.26.49.6; not reconciled | `unknown` |
| 10 | Meaning of the `0x80` bit and of the other type-word flags the extractor ignores (only `0x3F`, `0x1000` and the 51..101 oneof range are decoded) | `unknown` |
| 11 | Purpose of the unmatched or new classes `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, `PXT` album fields, `C28Y` agent pairing id (field names `found`, roles inferred or open) | `inferred` / `unknown` |
| 12 | Whether `D6Y` is new or restructured: no 2.26.49.6 class with that shape exists, the old shape is not known | `unknown` |
| 13 | Field renames, same-kind type changes and enum value changes between builds (invisible to the diff, 6.3) | `unknown` |
| 14 | Research dirs 2.26.38.10 to 2.26.48.10: would they change if re-extracted by the smali route; no old APKs or decompiles local | `unknown` |
| 15 | Business-specific deltas beyond the three Business-only classes (5.2): the Business diff shows the same non-map changes as consumer, other differences not examined | `unknown` |

Version rules: counts and deltas are 2.27.2.2 against 2.26.49.6 (consumer) and 2.26.49.5 (Business); obfuscated ids in section 7 are 2.27.2.2 ids and the "old" ids in the research archive diff files are 2.26.49.6 / 2.26.49.5 ids. `Q32` and `XWING` are the pairing enum cross-checked in [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) at 2.27.2.2.
