# WhatsApp Binary Node Encoding — Full RE Report
**Version:** 2.26.36.1 (re-verified byte-identical at 2.26.45.10, 2.26.47.6) | **Date:** 2026-12-03
**Scope:** Binary-XMPP stanza codec below the transport: frame flags byte, tag-byte table, node (`LIST`) layout, string compression ladder, JID encoding (JID_INTEROP/AD_JID/JID_PAIR), token dictionary v3, obfuscated class map across three builds, Cobalt (Web/Desktop) vs Android discrepancies

---

## 1. Overview

This is the wire layer directly beneath [`chatd` Noise transport](WA_NOISE_TRANSPORT.md): the byte sequence that a transport frame carries as payload, and that [USync](WA_USYNC.md) and every other IQ/stanza namespace is ultimately serialized into and out of. It is not the transport (framing/encryption, see `WA_NOISE_TRANSPORT.md`) and not the protobuf bodies riding inside `<enc>` blobs — this codec only turns a stanza tree (tag name, attribute map, content) into compact bytes and back.

Static RE of WhatsApp Android, cross-referenced against **Cobalt**, a Java reimplementation of the WhatsApp Web/Desktop client (`stanza.binary` package: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt targets Web/Desktop; this report is the Android APK. Tag bytes, the compression ladder, JID shapes, node layout, and the token dictionary are **found** (classes cited below) and re-verified byte-identical across three independent Android builds. No keys, tokens, JIDs, or dictionary contents are reproduced in full (see `info.md` raw spec reference in the brain for the complete arrays).

### 1.1 Core components

| Role | 2.26.36.1 class | 2.26.45.10 class | 2.26.47.6 class | Cobalt counterpart |
|---|---|---|---|---|
| Decoder (bytes → tree) | `C261810k` | `LX/14D` | `LX/12t` | `StanzaReader` |
| Encoder (tree → bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `StanzaWriter` |
| Token dictionary tables | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `StanzaTokens` |
| Reverse-lookup token map | `C41311m3` (entries `C41451mH`) | not re-located (`unknown`) | not re-located (`unknown`) | `StanzaTokens` hash index |
| Intro/handshake header (carries dictionary version) | `C40361kE` (`.A04`) | not re-located (`unknown`) | not re-located (`unknown`) | n/a (transport) |
| Decoded node / attribute type | `C0PF` / `C0PD` | not re-located this pass | not re-located this pass | `Stanza` / `StanzaAttribute` |
| Decoder interface | n/a recorded | `LX/14C` | `LX/12s` | n/a |
| Decoder placeholder/field holder | n/a recorded | `LX/14B` | `LX/12q` | n/a |

All roles **found** by smali/jadx read at each listed version except the two rows marked `unknown` (not re-located in the 2.26.45.10/2.26.47.6 passes — not required to confirm the wire format, left open).

---

## 2. Frame flags byte (`found`)

Every encoded stanza is preceded by a 1-byte flags header, read/written by the decoder/encoder above:

| Bit mask | Meaning | Evidence |
|---|---|---|
| **`& 2`** | Payload is DEFLATE-compressed. Decoder inflates when set (re-prepending the flags byte before inflating via `InflaterInputStream`). | Decoder inflate branch; matches Cobalt `StanzaReader.COMPRESSION_FLAG = 2` |
| **`& 1`** | Fragmentation flag. Decoder throws `"server to client stanza fragmentation not supported"` when set. | Same literal string present verbatim in the decoder class at all three versions checked (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`) |

The encoder always writes `0x00` for this byte on the outbound path (`DeflaterOutputStream` exists for the compressed path but is not exercised by the writer in any checked build) — **compression is inbound-only** in practice. Matches Cobalt's `writeByte(0)` flags emission.

---

## 3. Tag bytes (`found`)

The leading byte of every encoded value selects its shape. Multi-byte integers are **big-endian**. Byte values confirmed identical (hex, as read directly from smali) across all three builds: `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, and `0xec` as the start of the `DICTIONARY_0..3` range.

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
| 4 | UTF-8 length `< 128` and packable: every char `[0-9]`/`-`/`.` | NIBBLE_8 (`255`) |
| 4b | UTF-8 length `< 128`, not nibble-packable, every char `[0-9A-F]` (uppercase) | HEX_8 (`251`) |
| 5 | Otherwise: length-prefixed UTF-8 | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, else) |

Packed strings (NIBBLE_8/HEX_8) store two characters per byte, high nibble first. The length byte's high bit (`0x80`) flags an odd character count, so `nibbleCount = byteCount*2 - oddBit`. Nibble alphabet (write side): `0-9`, `- = 10`, `. = 11`. Hex alphabet: `0-9`, `A-F = 10..15`.

---

## 6. JID encoding (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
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

Matches Cobalt's `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` constants.

### 6.2 JID_INTEROP (`244`)

Reassembles to `"{integrator}-{user}:{device}@interop"`. The trailing domain byte must be `0x00` — the decoder throws `"invalid domain received for JID_INTEROP tuple"` otherwise.

---

## 7. Token dictionary — version 3 (`found`)

The token tables (single-byte `A00`-equivalent, 236 entries index-0-reserved; double-byte `A01`-equivalent, `String[4][256]`) are the **v3** dictionary across all three builds checked. The version travels as the 4th byte of the transport intro header:

| Variant | Bytes | Dictionary-version byte |
|---|---|---|
| Multi-device / web | `"WA" 0x06 0x03` | `0x03` |
| Mobile | `"WA" 0x05 0x03` | `0x03` |

Matches Cobalt `StanzaTokens.DICTIONARY_VERSION = 3`. The APK tables are spot-checked byte-identical, in order, to Cobalt's v3 `SINGLE_BYTE_TOKENS` and the four `DICTIONARY_*_TOKENS` arrays (Cobalt uses `""` where the APK uses `null` at index 0). Representative single-byte tokens (index = value): `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `80=pkmsg`, `84=ping`, `85=w:p`, `98=call`, `123=usync`. Full 236 + 4×256 arrays are not reproduced here (see brain raw spec).

Not re-verified at 2.26.45.10/2.26.47.6 (`unknown`): the intro-header class (`C40361kE` at 2.26.36.1) was not re-located in either later pass, so the dictionary-version byte itself was not re-confirmed on the wire past 2.26.36.1 — only the token *tables'* structure and seed values were.

---

## 8. Cross-build verification (`found`)

Three independent static-RE passes, each a direct smali/jadx read against an apktool decode (no full-APK jadx run, per the repo's safety rule):

| Build | Method | Result |
|---|---|---|
| 2.26.36.1 | jadx `java_src/` full read | Baseline derivation: all of §2–§7 above |
| 2.26.45.10 | Direct smali read (apktool decode present; no new full decompile) | Byte-identical to baseline. Only obfuscated names changed |
| 2.26.47.6 | Direct smali read (a full jadx tree exists for this build at `WA-APK-BETA/sources/`, used only for an unrelated sibling vocabulary check — not for this codec) | Byte-identical to baseline and to 2.26.45.10. Only obfuscated names changed |

No protocol change was found across any of the three builds: same tag bytes, same 236-entry single-byte token table, same `String[4][256]` double-byte dictionary layout, same decoder fragmentation-guard string, same encoder branch logic for JID_INTEROP/AD_JID/JID_PAIR (2.26.47.6's encoder still gates the JID_PAIR branch on `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, falling back to AD_JID otherwise).

### 8.1 Obfuscated name churn (`found`, `inferred` cause)

Only the names changed between builds, not structure or behavior (the churn itself is **found**; attributing it to normal per-build ProGuard/R8 re-mapping, rather than any other cause, is **inferred**):

| Role | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 |
|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` |
| Token dictionary | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` |
| Decoder interface | — | `LX/14C` | `LX/12s` |
| Decoder placeholder holder | — | `LX/14B` | `LX/12q` |

The encoder's internal name, `"frame-tree-node-writer"`, is **found** already at the 2.26.36.1 baseline (not new). What is new at 2.26.47.6 is the longer diagnostic literal built on top of it: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, string literal; the shorter base name predates this build, only the `writeJid` failure-path suffix is newly confirmed here).

The two-letter/short-token naming style (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) differs stylistically from the longer `C#####xN` style at 2.26.36.1, suggesting the obfuscator's naming scheme itself shifted between those builds, not just the mapping (**inferred**, not independently confirmed against an intermediate version).

---

## 9. Cobalt (Web) vs Android discrepancies (flagged)

| # | Discrepancy | Android (this codec) | Cobalt (Web/Desktop) | Status |
|---|---|---|---|---|
| 1 | JID_INTEROP tag byte | **244** | 245 | `found` in APK; `245` appears nowhere in the Android encoder/decoder path |
| 2 | JID_FB tag | Absent — no dedicated Facebook/Messenger JID tag | **246** | `found`; `245` and `246` are both absent from the Android codec. Interop/hosted addressing on Android goes through `244` (interop) or `247` (AD_JID with a hosted domain) |
| 3 | Nibble alphabet slot 12 (decode side) | Maps to `':'` (`0x3A`) | Replacement character (`U+FFFD`) | `found`; both platforms' **encoders** only ever emit `10`/`11` (`-`/`.`), so this only matters when decoding a server-sent nibble string that contains `:` |

These three are **inferred** to be platform/version divergences (Cobalt tracks Web/Desktop; other third-party clients also document `245`/`246` for their own targets), not errors in either implementation — for the Android wire, the APK values in §3/§6 govern. A definitive Web-vs-Android reconciliation would require a live capture on each platform; none was taken (**unknown**, nothing **tested** in this report — all analysis here is static).

---

## 10. Unknowns

| Item | Status | Notes |
|---|---|---|
| Reverse-lookup token map class at 2.26.45.10 / 2.26.47.6 | `unknown` | Not re-located in either pass; not required to confirm the wire format |
| Intro-header class (dictionary-version carrier) at 2.26.45.10 / 2.26.47.6 | `unknown` | Not re-located; the `0x03` dictionary-version byte is therefore confirmed only at 2.26.36.1, not re-confirmed on the wire at the two later builds |
| Decoded node/attribute type classes at 2.26.45.10 / 2.26.47.6 | `unknown` | Not re-located this pass |
| Cobalt-vs-Android divergences (§9), live reconciliation | `unknown` | No wire/traffic capture was taken on either platform; all three flagged items are static-only observations |
| Obfuscator naming-scheme shift (short-token style vs. long `C#####xN` style) | `inferred` | Observed between 2.26.36.1 and 2.26.45.10/47.6; not confirmed against an intermediate build, so whether the shift was gradual or a single release is not established |
| Whether the `writeJid` failure-path suffix (`"frame-tree-node-writer/writeJid/failed to write jid: "`) existed before 2.26.47.6 | `unknown` | The base name `"frame-tree-node-writer"` is confirmed at 2.26.36.1; only this longer diagnostic suffix is newly confirmed at 2.26.47.6, earlier builds were not specifically grepped for the suffix |

---

## Evidence

**found**: decoder, encoder, token-dictionary classes, tag bytes, frame flags byte, node layout, string compression ladder, JID encoding shapes, and dictionary version 3 — all cited by class name per build in §1 and §8, cross-checked against Cobalt's `stanza.binary` package. Byte values and structure are identical across all three builds checked (2.26.36.1, 2.26.45.10, 2.26.47.6); only obfuscated class names churn between builds (**inferred**: normal per-build ProGuard/R8 remapping). **inferred**: the three Cobalt-vs-Android discrepancies in §9 as platform/version divergences rather than errors. **unknown**: reverse-lookup map and intro-header classes past 2.26.36.1 (§1.1, §10); live reconciliation of the Cobalt discrepancies (§9, §10). All analysis is static (jadx/smali read); no traffic was captured or intercepted on any build.

Cross-refs: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (the transport that frames and encrypts these bytes; also the intro-header/dictionary-version source), [`WA_USYNC.md`](WA_USYNC.md) (a binary-IQ consumer of this codec).
