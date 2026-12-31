# WhatsApp Binary Node Encoding — Full RE Report
**Version:** 2.27.2.2 (baseline 2.26.36.1; re-verified at 2.26.45.10, 2.26.47.6, 2.26.48.10, 2.26.49.6; wire format unchanged except where tagged) | **Date:** 2026-12-31
**Scope:** Binary-XMPP stanza codec below the transport: frame flags byte, tag-byte table, node (`LIST`) layout, string compression ladder, JID encoding (JID_INTEROP/AD_JID/JID_PAIR), token dictionary v3, obfuscated class map across builds, Cobalt (Web/Desktop) vs Android discrepancies

---

## 1. Overview

This is the wire layer directly beneath [`chatd` Noise transport](WA_NOISE_TRANSPORT.md): the byte sequence that a transport frame carries as payload, and that [USync](WA_USYNC.md) and every other IQ/stanza namespace is ultimately serialized into and out of. It is not the transport (framing/encryption, see `WA_NOISE_TRANSPORT.md`) and not the protobuf bodies riding inside `<enc>` blobs — this codec only turns a stanza tree (tag name, attribute map, content) into compact bytes and back.

Static RE of WhatsApp Android, cross-referenced against **Cobalt**, a Java reimplementation of the WhatsApp Web/Desktop client (`stanza.binary` package: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt targets Web/Desktop; this report is the Android APK. Tag bytes, the compression ladder, JID shapes, node layout, and the token dictionary are **found** (classes cited below) and re-verified across independent Android builds; the tag bytes, node layout, frame flags and dictionary version are unchanged through 2.27.2.2, but the single-byte token ordinals above index ~42 shifted in 2.26.48.10 and the JID_INTEROP/nibble/outbound-DEFLATE details changed (tagged inline, §2/§5/§6/§7). Re-verified 2.27.2.2 (consumer tree, smali read; Business tree not read, nothing **tested**). No keys, tokens, JIDs, or dictionary contents are reproduced in full (see `info.md` raw spec reference in the research archive for the complete arrays).

### 1.1 Core components

| Role | 2.26.36.1 class | 2.26.45.10 class | 2.26.47.6 class | 2.27.2.2 class | Cobalt counterpart |
|---|---|---|---|---|---|
| Decoder (bytes → tree) | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` (`smali/`) (2.27.2.2) | `StanzaReader` |
| Encoder (tree → bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` (`smali_classes2/`) (2.27.2.2) | `StanzaWriter` |
| Token dictionary tables | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` (`smali_classes2/`) (2.27.2.2) | `StanzaTokens` |
| Reverse-lookup token map | `C41311m3` (entries `C41451mH`) | not re-located (`unknown`) | not re-located (`unknown`) | singleton holder `X/1o6` (static `A00` map, null-guard string `"tokenReverseLookup"`), entry `X/1oh` (2.27.2.2) | `StanzaTokens` hash index |
| Intro/handshake header (carries dictionary version) | `C40361kE` (`.A04`) | not re-located (`unknown`) | not re-located (`unknown`) | `X/1jx` (`.A04()`) (2.27.2.2) | n/a (transport) |
| Decoded node / attribute type | `C0PF` / `C0PD` | not re-located this pass | not re-located this pass | not re-located (`unknown`) | `Stanza` / `StanzaAttribute` |
| Decoder interface | n/a recorded | `LX/14C` | `LX/12s` | not re-located (`unknown`) | n/a |
| Decoder placeholder/field holder | n/a recorded | `LX/14B` | `LX/12q` | not re-located (`unknown`) | n/a |

All roles **found** by smali/jadx read at each listed version except the rows marked `unknown`/"not re-located" (not required to confirm the wire format, left open). Intermediate builds (2.26.48.10: decoder `X/C11H`, encoder `X/C39201o8`, dictionary `X/AbstractC39681ov`; 2.26.49.6: dictionary `X/1mY`, codec `X/14Y`) are not columns here. The reverse-lookup holder and intro-header class were relocated in 2.26.48.10/2.27.2.2 (**found**); the 2.26.48.10 inline holder `C39671ou`/`C39761p5` is not a structural-change claim, R8 renames every build (**inferred**). The entry-field labels `isDouble`/`dictTag`/`index` for `X/1oh` are an **inferred** reading of the field use.

---

## 2. Frame flags byte (`found`)

Every encoded stanza is preceded by a 1-byte flags header, read/written by the decoder/encoder above:

| Bit mask | Meaning | Evidence |
|---|---|---|
| **`& 2`** | Payload is DEFLATE-compressed. Decoder inflates when set (re-prepending the flags byte before inflating via `InflaterInputStream`). | Decoder inflate branch; matches Cobalt `StanzaReader.COMPRESSION_FLAG = 2` |
| **`& 1`** | Fragmentation flag. Decoder throws `"server to client stanza fragmentation not supported"` when set. | Same literal string present verbatim in the decoder class at all versions checked (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`, 2.26.48.10 `C11H`, 2.27.2.2 `X/15j` where it occurs twice; `X/15j.Bko` tests `& 2` then `& 1`) |

The default outbound path writes `0x00` for this byte — compression is **inbound-only by default**. Matches Cobalt's `writeByte(0)` flags emission. (changed in 2.27.2.2: the earlier claim that the writer never exercises `DeflaterOutputStream` is wrong from 2.26.48.10 on; the encoder has a flag-gated outbound DEFLATE path: `X/1nE.DEg(node)` calls `DEh(node, 1)`, and `DEh` tests `flags & 2`, writes a 1-byte `0x02` header plus a `DeflaterOutputStream` body when set, else writes `0` — **found**; whether any caller passes the flag set is not established, `unknown`.)

---

## 3. Tag bytes (`found`)

The leading byte of every encoded value selects its shape. Multi-byte integers are **big-endian**. Byte values confirmed identical (hex, as read directly from smali) across all builds checked (2.26.36.1 through 2.27.2.2): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, and `0xec` as the start of the `DICTIONARY_0..3` range (2.27.2.2: decoder `packed-switch` `0xec..0xef` and `0xfa..0xff` in `X/15j`; no `0xf5`/`0xf6` constant in `X/15j` or `X/1nE`).

| Byte (dec / hex) | Name | Body | Notes |
|---|---|---|---|
| **0** / `0x00` | LIST_EMPTY / absent / stream-end | (none) | Reader returns empty on 0; writer writes a bare `0` |
| **1..235** | SINGLE_BYTE_TOKEN | — | The byte itself is the index into the single-byte token table; whole string in one byte |
| **236** / `0xec` | DICTIONARY_0 | `index:u8` into dict table slot 0 | Start of the 4-slot dictionary tag range |
| **237** | DICTIONARY_1 | `index:u8` into dict table slot 1 | |
| **238** | DICTIONARY_2 | `index:u8` into dict table slot 2 | |
| **239** | DICTIONARY_3 | `index:u8` into dict table slot 3 | |
| **244** / `0xf4` | JID_INTEROP | `(user:str, device:u16, integrator:u16, domain:u8=0)` | See §6 |
| **247** / `0xf7` | AD_JID (multi-device JID) | `(domain:u8, device:u8, user:str)` | See §6 |
| **248** / `0xf8` | LIST_8 | `count:u8` | |
| **249** / `0xf9` | LIST_16 | `count:u16` (BE) | |
| **250** / `0xfa` | JID_PAIR | `(user:str \| 0x00, server:str)` | See §6 |
| **251** / `0xfb` | HEX_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9A-F]` | |
| **252** / `0xfc` | BINARY_8 | `(len:u8, payload)` | |
| **253** / `0xfd` | BINARY_20 | `(len:u20 in 3 bytes, payload)` | |
| **254** / `0xfe` | BINARY_32 | `(len:u32, payload)` | |
| **255** / `0xff` | NIBBLE_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9]` + `-`/`.` | |

The decoder rejects any leading byte `>= 240` that is not one of the shapes above.

---

## 4. Node (stanza) layout (`found`)

A node is `LIST(size)`, then `description`, then attributes, then optional content.

```
listSize    = readListSize(read())          // 0, or 248 -> u8, or 249 -> u16
tag         = read(); if tag == 2 -> null    // stream-end marker
description = readString(tag)
attrCount   = ((listSize - 2) + (listSize % 2)) / 2
for each attr: key = readString(read()); value = readAttrValue(read())
if listSize % 2 == 1 -> node has no content (odd size)
else content tag = read():
   0 | 248 | 249   -> child-node list
   252 | 253 | 254  -> binary blob (u8 / u20 / u32 length)
   255 | 251        -> packed nibble / hex string
   else              -> readString(tag)   (token / dict / utf8)
```

`size` slot accounting: **1** (description) + **2 per attribute** (key + value) + **1** optional content slot. An **odd** `size` means the node has no content. The encoder mirrors this structure identically; attribute insertion order is preserved via a `LinkedHashMap`.

---

## 5. String compression ladder (`found`)

Every description, attribute key, attribute value, and text content passes through, in order:

| Step | Rule | Result |
|---|---|---|
| 1 | Exact match in the single-byte reverse token map | 1 byte (the index, `1..235`) |
| 2 | Exact match in one of the 4 double-byte dictionaries | 2 bytes (tag `236..239` + index) |
| 3 | Slot allows a JID and the string parses as one | Encoded as a JID tag (§6) |
| 4 | UTF-8 length `< 128` and packable: every char `[0-9]`/`-`/`.` (changed in 2.26.48.10, confirmed 2.27.2.2: also `:`, packed as nibble `12`) | NIBBLE_8 (`255`) |
| 4b | UTF-8 length `< 128`, not nibble-packable, every char `[0-9A-F]` (uppercase) | HEX_8 (`251`) |
| 5 | Otherwise: length-prefixed UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, else) |

Packed strings (NIBBLE_8/HEX_8) store two characters per byte, high nibble first. The length byte's high bit (`0x80`) flags an odd character count, so `nibbleCount = byteCount*2 - oddBit`. Nibble alphabet (write side): `0-9`, `- = 10`, `. = 11`, `: = 12` (the `:`=12 write case is new in 2.26.48.10, `X/1nE.A06` `packed-switch 0x2d..0x3a` in 2.27.2.2; earlier builds emitted only `10`/`11`). Hex alphabet: `0-9`, `A-F = 10..15` (uppercase only). Odd-count bit: `(len & 1) << 7 | byteCount` (2.27.2.2, `X/1nE.A06`). List sizes: `0` -> `0x00`, `<256` -> `0xf8`, `<65536` -> `0xf9`, else error `"list too long; count="`; binary thresholds `<256` / `<0x100000` / else (**found**, 2.27.2.2 `X/1nE.A04`/`A06`).

---

## 6. JID encoding (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
interop group JID       -> 244, user(str), 0x0000, 0x0000, 0x02         (new in 2.26.48.10, confirmed 2.27.2.2)
agent>0 || device>0      -> 247, domainByte(u8), device(u8), user(str)     (AD_JID)
otherwise                 -> 250, (user(str) | 0x00 if empty), server(str)   (JID_PAIR)
```

### 6.1 AD_JID domain byte (mask)

| Bit / value | Meaning |
|---|---|
| `& 1` | Selects the LID address space |
| `& 128` | Selects the hosted-business address space |
| `0` | `s.whatsapp.net` |
| `1` | `lid` |
| `128` | `hosted` |
| `129` | `hosted.lid` |

Matches Cobalt's `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` constants. 2.27.2.2: decoder `X/15j.A02` tests `& 1` and `& 0x80`; encoder writes `0x80` for hosted (`X/1nE.A00`) (**found**). New observation in 2.27.2.2 (**found**; whether new vs 49.6 is `unknown`): `X/15j.A02` compares device id `0x63` (99) against the hosted flag and on mismatch logs `"Hosted flag mismatch on jid; user="` / `"invalid-hosted-flag"`, then proceeds.

### 6.2 JID_INTEROP (`244`)

Reassembles to `"{integrator}-{user}:{device}@interop"`. (changed in 2.26.48.10, confirmed 2.27.2.2: the trailing domain byte is `0x00` for a plain interop JID **or** `0x02` for an interop-group JID, which decodes to `interop.g.us` and requires device 0 and integrator 0, else `"invalid interop group jid, invalid device or integrator ID, device="`; any other byte throws `"invalid domain received for JID_INTEROP tuple: "` (`X/15j.A03`, **found**). Earlier text allowed only `0x00`.)

---

## 7. Token dictionary — version 3 (`found`)

The token tables (single-byte `A00`-equivalent, 236 entries index-0-reserved; double-byte `A01`-equivalent, `String[4][256]`) are the **v3** dictionary across all builds checked (2.27.2.2: `X/1o7.<clinit>` allocates `0xec` = 236 single-byte slots, index 0 null, `A01` = 4 × 256, 0 nulls; **found**). The version travels as the 4th byte of the transport intro header:

| Variant | Bytes | Dictionary-version byte |
|---|---|---|
| Multi-device / web | `"WA" 0x06 0x03` | `0x03` (2.27.2.2: `X/1jx.A04()` builds `0x57,0x41,0x06,0x03`, **found**) |
| Mobile | `"WA" 0x05 0x03` | `0x03` (not located in any build after 2.26.36.1, `unknown`) |

Matches Cobalt `StanzaTokens.DICTIONARY_VERSION = 3`; "4th byte = dictionary version" is a naming **inferred** from the value. The APK tables were spot-checked byte-identical, in order, to Cobalt's v3 arrays at 2.26.36.1 (Cobalt uses `""` where the APK uses `null` at index 0). (changed in 2.26.48.10, same ordinals in 2.27.2.2: that parity no longer holds for the whole table: indices `<=41` are stable, but tokens above ~index 42 shifted; parity with Cobalt v3 and with 49.6/48.10 beyond the probe tokens is **unknown**, Cobalt source not re-checked.) Representative single-byte tokens (index = value), 2.27.2.2 (computed by a `<clinit>` const-string/aput simulator, **found**): stable: `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `5=participant`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `42=read`; shifted vs 2.26.36.1: `50=skmsg`, `83=pkmsg` (was 80), `86=ping` (was 84), `87=w:p` (was 85), `100=call` (was 98), `121=usync` (was 123); `118=lid` (not previously listed here). Full 236 + 4×256 arrays are not reproduced here (see research archive raw spec).

Dictionary-version byte at 2.26.45.10/2.26.47.6 was not re-confirmed (intro-header class not re-located then); relocated in 2.26.48.10 (`C38691mt.A04()` returning `{87,65,6,3}`) and 2.27.2.2 (`X/1jx`).

---

## 8. Cross-build verification (`found`)

Five static-RE passes (2.26.36.1, 2.26.45.10, 2.26.47.6 below; 2.26.48.10, 2.26.49.6, 2.27.2.2 added later, see the last three rows), each a direct smali/jadx read against an apktool decode (no full-APK jadx run, per the repo's safety rule):

| Build | Method | Result |
|---|---|---|
| 2.26.36.1 | jadx `java_src/` full read | Baseline derivation: all of §2–§7 above |
| 2.26.45.10 | Direct smali read (apktool decode present; no new full decompile) | Byte-identical to baseline. Only obfuscated names changed |
| 2.26.47.6 | Direct smali read (a full jadx tree exists for this build at `WA-APK-BETA/sources/`, used only for an unrelated sibling vocabulary check — not for this codec) | Byte-identical to baseline and to 2.26.45.10. Only obfuscated names changed |
| 2.26.48.10 | Direct jadx read of that tree | Tags/flags/layout unchanged; **content changes vs baseline**: single-byte tokens above ~42 shifted, interop-group trailing byte `2`, encoder packs `:` as nibble 12, flag-gated outbound DEFLATE; reverse-lookup holder and intro header relocated |
| 2.26.49.6 | Smali re-check | Probe-token ordinals match 48.10 (`pkmsg=83`, `ping=86`, `w:p=87`, `call=100`, `usync=121`); intro header, `:`=12 branch and outbound DEFLATE not re-read there |
| 2.27.2.2 | Smali re-check, consumer tree (Business not read) | Codec unchanged vs 48.10/49.6; only class names and the reverse-lookup holder layout moved; the 49.6 not-re-read items confirmed (intro header, `:`=12, outbound DEFLATE) |

(changed in 2.27.2.2: the earlier "no protocol change across three builds / same 236-entry token table" statement holds only for 2.26.36.1 to 2.26.47.6. Unchanged across all builds: tag bytes, 236-entry table size and `String[4][256]` layout, the fragmentation-guard string, and the JID_PAIR gate. 2.26.47.6's encoder gates the JID_PAIR branch on `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, falling back to AD_JID otherwise; the 2.27.2.2 gate was read as `agent>0 || device>0` -> AD_JID, else JID_PAIR, `X/1nE.A00`.)

### 8.1 Obfuscated name churn (`found`, `inferred` cause)

Only the names changed between builds, not structure or behavior (the churn itself is **found**; attributing it to normal per-build ProGuard/R8 re-mapping, rather than any other cause, is **inferred**):

| Role | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 | 2.27.2.2 |
|---|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` |
| Token dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` |
| Decoder interface | — | `LX/14C` | `LX/12s` | not re-located |
| Decoder placeholder holder | — | `LX/14B` | `LX/12q` | not re-located |

The encoder's internal name, `"frame-tree-node-writer"`, is **found** already at the 2.26.36.1 baseline (not new). What is new at 2.26.47.6 is the longer diagnostic literal built on top of it: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, string literal; the shorter base name predates this build, only the `writeJid` failure-path suffix is newly confirmed here). Still present in 2.27.2.2 (`X/1nE.smali` line 337, **found**).

The two-letter/short-token naming style (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) differs stylistically from the longer `C#####xN` style at 2.26.36.1, suggesting the obfuscator's naming scheme itself shifted between those builds, not just the mapping (**inferred**, not independently confirmed against an intermediate version).

---

## 9. Cobalt (Web) vs Android discrepancies (flagged)

| # | Discrepancy | Android (this codec) | Cobalt (Web/Desktop) | Status |
|---|---|---|---|---|
| 1 | JID_INTEROP tag byte | **244** | 245 | `found` in APK; `245` appears nowhere in the Android encoder/decoder path |
| 2 | JID_FB tag | Absent — no dedicated Facebook/Messenger JID tag | **246** | `found`; `245` and `246` are both absent from the Android codec. Interop/hosted addressing on Android goes through `244` (interop) or `247` (AD_JID with a hosted domain) |
| 3 | Nibble alphabet slot 12 | Maps to `':'` (`0x3A`) on decode | Replacement character (`U+FFFD`) | `found`; (changed in 2.26.48.10, confirmed 2.27.2.2: the Android **encoder** now also emits `12` for `:` (`X/1nE.A06`); at 2.26.36.1 it emitted only `10`/`11` (`-`/`.`). Cobalt's encoder side was not re-checked: `unknown`) |

These three are **inferred** to be platform/version divergences (Cobalt tracks Web/Desktop; other third-party clients also document `245`/`246` for their own targets), not errors in either implementation — for the Android wire, the APK values in §3/§6 govern. A definitive Web-vs-Android reconciliation would require a live capture on each platform; none was taken (**unknown**, nothing **tested** in this report — all analysis here is static).

---

## 10. Unknowns

| Item | Status | Notes |
|---|---|---|
| Reverse-lookup token map class at 2.26.45.10 / 2.26.47.6 | `unknown` | Not re-located in either pass; relocated at 2.26.48.10 and 2.27.2.2 (`X/1o6` / `X/1oh`, **found**) |
| Intro-header class (dictionary-version carrier) at 2.26.45.10 / 2.26.47.6 | `unknown` | Not re-located then; relocated at 2.26.48.10 and 2.27.2.2 (`X/1jx.A04()`, `0x03`, **found**). The mobile `"WA" 05 03` variant is not located in any build after 2.26.36.1 (`unknown`) |
| Decoded node/attribute type classes at 2.26.45.10 / 2.26.47.6 / 2.27.2.2 | `unknown` | Not re-located; also decoder interface/placeholder classes at 2.27.2.2 |
| Whole token table identical to 2.26.49.6/48.10 and to Cobalt v3 | `unknown` | Only probe tokens compared (2.27.2.2); rest `inferred` unchanged. The 2.26.36.1-era Cobalt byte-identity does not hold above ~index 42 |
| Whether any outbound caller sets the DEFLATE flag (`X/1nE.DEh(node, flags & 2)`) | `unknown` | Default send path passes `1` (flag `0`); no wire capture |
| Business (`com.whatsapp.w4b`) 2.27.2.2 codec | `unknown` | Business tree not read in this refresh |
| Cobalt-vs-Android divergences (§9), live reconciliation | `unknown` | No wire/traffic capture was taken on either platform; all three flagged items are static-only observations |
| Obfuscator naming-scheme shift (short-token style vs. long `C#####xN` style) | `inferred` | Observed between 2.26.36.1 and 2.26.45.10/47.6; not confirmed against an intermediate build, so whether the shift was gradual or a single release is not established |
| Whether the `writeJid` failure-path suffix (`"frame-tree-node-writer/writeJid/failed to write jid: "`) existed before 2.26.47.6 | `unknown` | The base name `"frame-tree-node-writer"` is confirmed at 2.26.36.1; only this longer diagnostic suffix is newly confirmed at 2.26.47.6, earlier builds were not specifically grepped for the suffix |

---

## Evidence

**found**: decoder, encoder, token-dictionary classes, tag bytes, frame flags byte, node layout, string compression ladder, JID encoding shapes, and dictionary version 3 — all cited by class name per build in §1 and §8, cross-checked against Cobalt's `stanza.binary` package. Byte values and structure of the tags, frame flags, node layout and dictionary layout are identical across all builds checked (2.26.36.1 through 2.27.2.2); the single-byte token ordinals above ~42, the interop-group JID byte, encoder `:`=12 and the flag-gated outbound DEFLATE changed at 2.26.48.10 and are unchanged in 2.27.2.2 (**found**); obfuscated class names churn every build (**inferred**: normal per-build ProGuard/R8 remapping). **inferred**: the three Cobalt-vs-Android discrepancies in §9 as platform/version divergences rather than errors. **unknown**: decoded node/attribute type classes, full-table parity with Cobalt v3, the mobile `05 03` header, Business 2.27.2.2, live reconciliation of the Cobalt discrepancies (§9, §10). All analysis is static (jadx/smali read); no traffic was captured or intercepted on any build.

Cross-refs: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (the transport that frames and encrypts these bytes; also the intro-header/dictionary-version source), [`WA_USYNC.md`](WA_USYNC.md) (a binary-IQ consumer of this codec).
