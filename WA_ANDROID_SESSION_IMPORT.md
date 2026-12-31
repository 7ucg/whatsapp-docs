# WhatsApp Android Session Import — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** `keystore.xml` Noise static-key storage (two protection variants), the password-based decrypt algorithm, `axolotl.db` Signal-state layout, the full field mapping from an Android data root to a primary-device auth state, the primary-login authentication model, and what changed (or didn't) through 2.27.2.2

---

## 1. Overview

WhatsApp Android's own account-session material — the Noise static keypair, the Signal identity/prekeys, registration data — lives entirely in the app's private data root (`/data/data/com.whatsapp/`), not behind a server-only secret. This report documents, from static analysis, what is stored, in what format, and how a `found`-tier reader (someone with access to that data root) reconstructs each value, as `WA_LOCAL_STORAGE.md` §5.1 first verified live against a real device. Scope here is **the storage/crypto mechanism and the field mapping**, not a guide to acting on someone else's account — all evidence is a device owner's own data root.

| Entity | Role | Where |
|---|---|---|
| Noise static keypair (`noiseKey`) | authenticates the client to the chat server during the Noise XX handshake ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) | `shared_prefs/keystore.xml` |
| Signal identity key, registration id | libsignal account identity | `databases/axolotl.db`, `identities` row `recipient_id=-1` |
| Signed prekey | libsignal `SignedPreKeyRecordStructure` | `databases/axolotl.db`, `signed_prekeys` |
| Sessions / one-time prekeys / sender keys | E2E ratchet state with peers and groups | `databases/axolotl.db` |
| Registration identity (number, LID, routing) | server-side addressing | `files/me`, `shared_prefs/*light.xml`, prefs `routing_info` |

This is a distinct topic from **linked-device pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)): pairing provisions a *new* companion device via QR/code and the `account`/`advSecretKey` ADV identity. This report covers reading the *existing* primary device's own already-registered material directly off disk — no pairing handshake involved.

> **Risk note** (carried from the research archive's `tested` writeup, `found`-tier conclusion unaffected): presenting this material to a non-Android client as if it were a primary device is the pattern WhatsApp's anti-abuse heuristics are built to catch ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md)); realistic consequence is a ban or forced logout of that number. This report describes the mechanism as found, not an endorsed workflow.

---

## 2. `keystore.xml`: two Noise static-key protection variants

`found`, both builds analysed (2.26.36.1 baseline, re-confirmed 2.27.2.2 — §10).

| Pref key | Array type | Backing class (2.27.2.2) | Backing class (older builds) | Protection | Offline-readable |
|---|---|---|---|---|---|
| `client_static_keypair_enc` | `0` | — (unchanged path) | `C40291k6` | AES/GCM, key held in **AndroidKeyStore** (`aes_auth_key` alias, TEE-bound) | no — needs on-device extraction (root + Keystore/Frida hook) |
| `client_static_keypair_pwd_enc` | `2` | `X/18W` (parses), `X/18c` (crypto), `X/18b` (orchestrates) | `C18270m9` / `C18240m6` → `C18260m8` | password-based (PBKDF2 + AES-OFB, device-independent) | **yes** |
| `can_user_android_key_store` | boolean | `X/18W` | — | selects which of the two variants is active | — |

`can_user_android_key_store=false` ⇒ the PWD variant is in use and the key is offline-decryptable from a cold copy of the data root alone; `true` ⇒ the key never leaves the TEE and this method does not apply.

---

## 3. PWD-variant decrypt algorithm

`found` (static derivation, both builds); the algorithm and byte layout were additionally confirmed `tested` against a live, registered account's own data root at 2.26.36.1 in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — see that section for the full worked derivation and the self-consistency proof (X25519 round-trip + Curve25519 clamp check); values are not reproduced here.

### 3.1 JSON array format

`client_static_keypair_pwd_enc` holds a JSON array `[version, ciphertext, iv, salt, suffix]`:

| Index | Field | Content | Length |
|---|---|---|---|
| `[0]` | version | literal `2` | — |
| `[1]` | ciphertext | AES-OFB output | 64 B |
| `[2]` | iv | OFB IV | 16 B |
| `[3]` | salt | PBKDF2 salt | 4 B |
| `[4]` | password suffix | kept as the raw base64 string, **not decoded** | 22 chars |

### 3.2 KDF and cipher

```
password      = <app-fixed prefix string> + array[4]      # concatenation, then UTF-8 encode
key           = PBKDF2(HMAC-SHA1, UTF8(password), salt=array[3], iterations=16, dkLen=16 bytes)
plaintext(64) = AES-128/OFB/NoPadding(key, iv=array[2]).decrypt(array[1])
noiseKey      = { private: plaintext[0:32], public: plaintext[32:64] }   # libsignal keypair split
```

The app-fixed password prefix is itself obfuscated in the APK as a raw string XOR'd per-character with `0x12` (18). It must be re-extracted per APK version from the owning class's raw string constant — see §10 for the 2.27.2.2 owner class.

---

## 4. Field mapping: Android data root → primary-device auth state

`found` unless noted; the live field-by-field migration (including the `session`/`pre-key` conversion) was `tested` at 2.26.36.1 in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state).

| Target field | Android source | Format / note |
|---|---|---|
| `noiseKey` `{private, public}` | `keystore.xml` → decrypt per §3 | 32+32 B, private pre-clamped |
| `signedIdentityKey` `{private, public}` | `axolotl.db` `identities WHERE recipient_id=-1` | `public_key` 33 B (`0x05` prefix, strip to 32 B), `private_key` 32 B |
| `registrationId` | `axolotl.db` `identities.registration_id` | integer |
| `signedPreKey` `{keyPair, signature, keyId}` | `axolotl.db` `signed_prekeys.record` | libsignal protobuf, §5 |
| account id / LID / country code | `files/me`, `shared_prefs/*light.xml` | server-addressing identifiers |
| `routingInfo` | prefs `routing_info` (base64) | opaque blob, ≤256 B ([WA_NOISE_TRANSPORT.md §3.1](WA_NOISE_TRANSPORT.md)) |
| server-static (handshake default) | prefs `server_static_public` | current server static Noise key as last seen by this device |
| `registered` flag | n/a | set true on import — not itself a stored field |
| `account` (ADV signed device identity), `advSecretKey` | n/a | **not required** for primary-login — §7 |

`files/key` (158 B, Java-serialized) is the local backup-encryption key for `msgstore.db`/`wa.db` crypt15 backups ([WA_LOCAL_STORAGE.md §7](WA_LOCAL_STORAGE.md)) — unrelated to login, not part of this mapping.

---

## 5. `signed_prekeys.record`: `SignedPreKeyRecordStructure`

`found` (field numbers/types); byte layout itself is a **libsignal**-owned protobuf, not part of the WA `.proto` extraction pipeline ([WA_RE_METHODOLOGY.md](WA_RE_METHODOLOGY.md)) and not covered by the 2.27.2.2 proto diff — layout re-check at 2.27.2.2 is `unknown` (§13).

| Field | # | Type | Content |
|---|---|---|---|
| id | 1 | uint32 | prekey id |
| publicKey | 2 | bytes(33) | `0x05` prefix + 32 B public key |
| privateKey | 3 | bytes(32) | private key |
| signature | 4 | bytes(64) | signature of the 33-byte public-key form, by the identity key |
| timestamp | 5 | fixed64 (LE) | milliseconds |

---

## 6. Signal E2E state migration (`axolotl.db` → session store)

`tested` at 2.26.36.1 (live migration of 13 sessions + 2405 prekeys, all reloading as open sessions — [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) for the schema these rows come from).

| `axolotl.db` table | Target store entry | Format | Migration status |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | byte-identical to a serialized libsignal `SessionRecord` | direct copy |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf → `{private(32), public(32, strip 0x05)}` | direct, with unwrap |
| `sender_keys` | `sender-key` | target stores typically want `JSON(SenderKeyRecord.serialize())`, not the raw libsignal record `axolotl.db` keeps | **not migrated** in the tested run — group sessions re-heal via SKDM distribution instead |
| `identities` (peer rows) | — | trust-on-first-use; no explicit "trusted" flag needs importing | not needed |

Address mapping: `recipient_account_type` `0` = PN (`@s.whatsapp.net`, domain type 0), `1` = LID (`@lid`, domain type 1); a Signal protocol address is built as `<user>[_<domainType>]` and `.{device}`.

---

## 7. Primary login needs neither `account` nor `advSecretKey`

`found` (Android side, by cross-reference): the ADV signed-device-identity verification path (`configureSuccessfulPairing`-style logic) belongs exclusively to **companion linking** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)), a separate code path from primary authentication. A primary device authenticates purely through the **Noise XX handshake using `noiseKey`** ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) plus the registered phone number in the `ClientPayload`. Every field that handshake needs is derivable from the data root alone per §4 — no server-side companion state has to be reconstructed.

The specific claim that an external (non-WhatsApp) mobile-style client's login payload builder sends no `account`/`advSecretKey` field is about code outside the WhatsApp APK and is **not** re-verified here — tier `unknown`, out of this repo's static-analysis scope (§13).

---

## 8. Pre-import checklist (fresh data-root dump)

Operationally relevant, `found`/procedural — applies to a device owner's own fresh dump, not a third party's:

1. **Which keystore variant?** `client_static_keypair_pwd_enc` present + `can_user_android_key_store=false` → §3 applies. Only `client_static_keypair_enc` + `can_user_android_key_store=true` → key is TEE-bound, not solvable from a cold dump.
2. **APK version match?** The password-prefix constant (§3.2) is owned by a specific class per build; re-extract it from the APK matching the dumped device's installed version, not an unrelated build.
3. **Re-read every value live** — ciphertext/IV/salt/suffix, identity, registration id, prekey, routing info are all per-account/per-device; none of them are fixed constants.

---

## 9. Operational notes

- `w:auth:key` is the Android pref/rotation tag for the Noise static key (`AuthKeyRotationManager`-style rotation). WhatsApp rotates this key; an import must always read the **current** `client_static_keypair_pwd_enc`, not a stale copy.
- `msgstore.db`/`wa.db` (chat history/contacts) are not required for login or E2E-session continuity — optional, separate import.
- `advSecretKey`/`account` only matter if the imported identity itself needs to **link companions**, which is outside plain primary operation.

---

## 10. 2.27.2.2 re-verification

`found` unless marked. Re-checked against the local 2.27.2.2 apktool trees by string/behavior (class names rotate every build; the 2.26.36.1-era ids `C18240m6`/`C18260m8`/`C18270m9`/`C0UI` no longer exist in 2.27.2.2). No related entry in the 2.27.2.2 proto diff (37 changed / 16 unmatched) or the GraphQL/MEX doc_id diff — this topic has no associated `doc_id`s (it is local on-device crypto, not a GraphQL/MEX surface; contrast [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)).

| Claim | Verdict | Tier | 2.27.2.2 class (old id) |
|---|---|---|---|
| Pref keys `client_static_keypair_pwd_enc` / `_enc` / `can_user_android_key_store` still present | confirmed | `found` | `X/18W` |
| AndroidKeyStore variant still aliased `aes_auth_key` | confirmed | `found` | `X/18W` |
| JSON array format `[version, ct, iv, salt, suffix]`, dispatch on `version==2` | confirmed, same index logic | `found` | `X/1iW` (was `C18260m8`) |
| PBKDF2 `HmacSHA1And8BIT`, 16 iterations, 128-bit key | confirmed | `found` | `X/18c` (was inline in `C18260m8`) |
| Cipher AES/OFB/NoPadding, 16 B IV, 4 B salt | confirmed | `found` | `X/18c` |
| Password = fixed app prefix + array[4] (undecoded base64 suffix) | confirmed | `found` | `X/18b` → `X/18c` |
| App password-prefix **raw bytes unchanged** across 2.26.36.1 → 2.27.2.2 (only owning class renamed, `X/0UI.A0X` → `LX/0qC;->A0Y`) | confirmed; narrows the general "prefix rotates per version" assumption for this specific prefix | `found` | `LX/0qC;->A0Y` (was `X/0UI.A0X`) |
| XOR-18 string deobfuscation helper retained | confirmed | `found` | `X/0qC.A00` |
| PWD-decrypt orchestration retained, class renamed | confirmed | `found` | `X/18c.A02` (was `C18270m9.A02`) |
| `w:auth:key` rotation tag still present | confirmed | `found` | `X/1TK` |
| `axolotl.db`-related strings (`signed_prekeys`, `identities`, `sender_keys`, `routing_info`, `server_static_public`) still referenced | confirmed | `found` | `JniBridge` + several `X/*` |
| `SignedPreKeyRecordStructure` field layout (§5) unchanged | not independently re-checked | `unknown`/`inferred` | — libsignal-owned protobuf, outside the WA proto diff |
| Non-WhatsApp login-payload builder sends no `account`/`advSecretKey` (§7) | not re-checked, out of repo scope | `unknown` | — external code, not part of the APK |

---

## 11. Key distinctions

| This topic | Not to be confused with |
|---|---|
| Reading a primary device's *own already-issued* static key/Signal state off disk | **Linked-device pairing** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) — provisioning a *new* companion via QR/pair-code and the ADV identity exchange |
| `noiseKey` = the Noise **static** keypair used for every handshake | the **ephemeral** Noise XX handshake keys, generated per connection ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) |
| `keystore.xml` password-based (type-2) local-crypto key wrap | server-side **account password / OPAQUE** login (`#PWD_WA`) in [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) — unrelated credential, same repo area |
| `files/key` (local backup-encryption key for `msgstore.db`/`wa.db`) | the Noise static key — different purpose, different file, not needed for login |

---

## 12. Notes / limits

- All analysis here is static (APK/smali/string inspection); the only items this report draws from a **live** test are the ones explicitly marked `tested` in §3, §4 and §6, all of them scoped to WhatsApp **2.26.36.1** and documented in full (with the live proof) in [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state) — not repeated here to avoid duplicating that section.
- Real session values (keys, phone number, LID, registration id, routing-info bytes) from the research archive's worked example are intentionally **not reproduced** in this report (per repo policy: no real account data).
- `SignedPreKeyRecordStructure`'s exact field layout (§5) is `unknown`/`inferred` at 2.27.2.2 — it is a libsignal-internal protobuf outside this repo's WA `.proto` extraction and outside the 2.27.2.2 proto diff; not independently re-verified this pass.
- The claim in §7 about an external, non-WhatsApp client's login-payload content is `unknown` here — it describes code outside the WhatsApp APK and is out of this repo's static-analysis scope; included only because the research archive evidence cites it to explain why `account`/`advSecretKey` aren't blocking primary login.
- The AndroidKeyStore-bound variant (`client_static_keypair_enc`, §2) is not analysed further — extracting a TEE-bound key needs on-device/root-level tooling, outside static APK analysis.
- No GraphQL/MEX `doc_id`s apply to this topic (confirmed against [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)'s 2.27.2.2 catalog) — the mechanism is entirely local on-device crypto and SQLite storage, not a wire/GraphQL surface.
- Not re-verified this pass: whether the app password-prefix constant's *location* (as opposed to its byte value, confirmed unchanged in §10) is stable across further builds beyond 2.27.2.2 — research archive guidance is to always re-extract it per target version.
