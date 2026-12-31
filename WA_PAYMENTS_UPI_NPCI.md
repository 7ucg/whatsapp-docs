# WhatsApp Payments: UPI, NPCI OTP Rules and Common Library — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** NPCI Common Library (CL) asset set (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), the base64-fragment field templates and their decode, the hard-coded `salt` builder, `credType` enumerations and CL error codes, credential/challenge block formats, the OTP auto-read rule set (`npci_otp_rules.json`, both generations) and its consumers, per-version evolution (2.26.34.4 → 2.26.49.6 → 2.27.2.2), Business build contents

---

## 1. Overview

India UPI PIN entry and bank-credential handling is delegated to an embedded NPCI-owned library under `org.npci.upi.security.*` (the "CL"). This report covers the CL's **data assets** and the **credential/OTP block formats** the CL consumes and produces. The wider payments feature (proto messages, rails, GraphQL ops, AIDL architecture, device-binding crypto, flags) is in `WA_PAYMENTS.md` (sections 3, 6, 10); this report adds only what that report lacks and does not restate it. GraphQL doc_ids for the `Upi*` ops are in `WA_GRAPHQL_MEX_IDS.md`.

| Piece | Where (2.27.2.2) | Role | Tier |
|---|---|---|---|
| Field templates | `assets/version.properties` (14 keys), `assets/version_cl_1.5.properties` (10 keys) | base64 fragments of `{[field]\|[field]\|...}` message templates | `found` (decode), selection logic `unknown` |
| Input validation | `assets/validation.properties` | 3 live regexes + commented richer taxonomy | `found` |
| String bundle | `assets/cl-messages_en_us.properties` (2083 B) | 7 payinfo labels, 3 validation messages, `l05`–`l32` error text | `found` |
| Empty stubs | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 empty keys) | placeholders | `found` |
| OTP rules | `assets/npci/npci_otp_rules.json` (636 B, 7 rules) | SMS sender/trigger/OTP regex set | `found` |
| Legacy generation | `assets/cl18/*` (older copies of all of the above + 5-rule OTP file) | older CL generation, consumer mirror `com.whatsapp.npci.cl18.*` | `found` |
| Loader | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | reads `cl-app`, `validation`, `version` `.properties`, `cl-messages_` + locale | `found` |
| Salt builder | `...pinactivitycomponent.o0000O00` | joins payment fields with `\|` from the `salt` bundle JSON | `found` (structure) |
| Challenge builder | `...pinactivitycomponent.o000000O` | `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` prefixed blobs | `found` (prefixes) |
| PIN/OTP UI | `...pinactivitycomponent.GetCredential` | builds credential JSON, caches OTP type | `found` |
| OTP consumer | `...pinactivitycomponent.o000O0O0` | applies OTP rules | `found` |

Obfuscated class ids are 2.27.2.2 unless tagged. Research archive evidence from older builds is tagged (2.26.34.4 raw assets, 2.26.49.6 re-verification). All analysis is static (asset reads, smali strings); nothing was captured on the wire or run. Whether the payment flow binds the top-level or the `cl18` generation at runtime is `unknown`.

---

## 2. Asset inventory per build

### 2.1 Consumer 2.27.2.2 (`found`)

| File | Top-level | `cl18/` | Notes |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | empty |
| `cl-util.properties` | 11 B (keys `1`–`4`, empty values) | 14 B | no content |
| `validation.properties` | 570 B | 585 B (CRLF) | both content-identical to the 2.26.34.4 research copy (CR-stripped diff empty) |
| `version.properties` | 1014 B, **14 keys** | 624 B, 10 keys | keys 1–10 identical between generations (`cl18` has no trailing newline); keys 11–14 only top-level |
| `version_cl_1.5.properties` | 577 B, 10 keys | absent | differs from `version.properties` only in key `4` |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | only line `l30` differs (6 vs 15 `credType` values) |
| `npci/npci_otp_rules.json` | 636 B, 7 rules | 490 B, 5 rules | section 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Check | Result |
|---|---|
| CL assets in `assets/` | only `version_cl_1.5.properties` (byte-identical to the consumer file) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | absent |
| `org/npci` smali reference | none |
| 2.26.49.6 Business state | not checked (`unknown`) |

Business therefore carries no CL runtime in this build; its India UPI code is the separate `payments.indiaupi.smb.*` package (see `WA_PAYMENTS.md` section 3).

---

## 3. `version.properties`: fragment templates

### 3.1 Header (`found`, 2.26.34.4 and 2.27.2.2 identical)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

The two commented `1.0=` lines describe an older field order (`commonLibraryVersion`, `componentMessage`, `randomNumber`) that no longer matches the encoded payload; the "Changed Number 4" note is consistent with the payload being edited after the comments were written (`inferred`). The expansion "Common Library" is `inferred` from the literal `[commonLibraryVersion]` and the `CLRemoteService`/`cl-` naming; no string spells it out.

### 3.2 Keys 1–10: offset slices of one base64 string (`found`, reproduced in 2.27.2.2)

Keys 1–10 are not sequential pieces. Each is an exact substring of the base64 of the template below, at the offsets shown (10 of 10 match, checked with a script against the 2.27.2.2 file; the same offsets as the 2.26.34.4 research decode):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Key | Offset in base64 | Standalone decode (2.26.34.4 research) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | not valid UTF-8 |
| 3 | 33 | not valid UTF-8 |
| 4 | 85 | not valid UTF-8 (`...[deviceId]\|[credType]}` tail) |
| 5 | 39 | length error |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | length error |
| 9 | 49 | length error |
| 10 | 5 | length error |

Concatenating keys 1→10 does not reconstruct the string (clean text interleaved with binary, `found` negative result). Which slices are picked at runtime, and in what order, is `unknown`: the loader `OooOOOO` was read only as far as the `Properties.getProperty` call, the fragment consumer was not traced.

### 3.3 Keys 11–14 (`found`)

| Key | Content | Decode status |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | slice of the eRupee variant template, offset 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | slice of the same template, offset 118 (starts where key 11 ends) |
| 13 | full base64, padded | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | full base64, unpadded | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

Keys 11 + 12 joined (with one dummy leading character to reach a 4-char boundary) decode to `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`found`). They are slices of the 8-field template with `[eRupeeWalletAddress]` inserted before `[credType]`, offsets matching `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` (`inferred` as the full template; only the tail is directly decoded).

### 3.4 `version_cl_1.5.properties` (`found`)

Same header and keys as `version.properties`, except key `4` is shorter (`mVyXXxbZGV2aWNlSWRdfQ==`). All ten fragments match substrings of the template **without** `[credType]` at the same offsets:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

The file name embeds CL version `1.5`; the `cl18` directory name suggests CL 1.8 (`inferred`; the `2.3-v1.8` challenge prefix in section 7.2 supports it). Whether `version_cl_1.5` is a fallback, rollback target or dead weight is `unknown`. It is the only CL asset Business ships.

### 3.5 Field vocabulary

| Field | In 8-field template | In key 13 | In key 14 | In `o0000O00` salt builder (section 4) |
|---|---|---|---|---|
| `txnAmount` | yes | yes | yes | yes |
| `txnId` | yes | yes | yes | no (passed as argument, `inferred`) |
| `payerAddr` / `payeeAddr` | yes | yes | yes | yes |
| `appId`, `mobileNumber`, `deviceId` | yes | yes | yes | yes |
| `credType` | yes | yes | yes | no (argument, `inferred`) |
| `txnTimestamp` | no | yes | yes | yes |
| `purposeCode`, `initiationMode` | no | yes | no | no |
| `eRupeeWalletAddress` | keys 11/12 only | no | no | yes |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | no | no | no | yes |

---

## 4. Hard-coded `salt` builder (`o0000O00`, 2.27.2.2, found structure)

`o0000O00.OooO00o(Context, String, String, String)` reads the `salt` bundle JSON (keys listed below) and builds one `|`-joined string. Read from smali (no decompile), so the register-to-field mapping is `inferred` from instruction order.

| Step | Detail |
|---|---|
| Fields read from `salt` JSON | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (strings, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (string) |
| Join | `StringBuilder` of two string arguments first (identity not traced), then each non-null field followed by `\|` |
| Append order (inferred from registers) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (if non-empty), `bioAuthRef` |
| Tail | trailing `\|` removed when it is the last character |
| `random` | read but not appended in this path (`inferred`) |
| Handoff | result passed with the app/trust values to `o000oOoO.OooO00o(String,String,String,String)` |

This hard-coded order differs from the `version.properties` templates (which start with `txnAmount`). How the templates and this builder relate (template selected by CL version vs template unused in this path) is `unknown`. Do not equate the asset templates with the on-the-wire salt order.

A second per-credential JSON path in `GetCredential` (`OooO00o` around the `{ "version": "1.0", "credType": "` literal) reads `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` with default `""` and a `|` separator (`found` strings; assembled order not traced).

---

## 5. `validation.properties` (`found`)

| Key | Value |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Commented (inactive) taxonomy with runtime-substituted `[min]`/`[max]`: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. The header comment says the file "is read by the component and the validation is imposed based on that" (`found`). Use of the bounded variants elsewhere at runtime is `unknown`. `cl18/validation.properties` (585 B, CRLF line endings) is content-identical to the top-level 570 B file after CR stripping (`found`, diff empty).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Labels and validation messages (`found`)

| Key | Text |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 CL error table `l05`–`l32` (`found`)

`L`-codes referenced in `o0000O00` (2.27.2.2, const-string count): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, plus `L40`. `L05`, `L18`–`L23`, `L26` are not referenced in that class (other classes not searched, so usage is `unknown`).

| Code | Message | Referenced in `o0000O00` |
|---|---|---|
| l05 | Technical Issue, please try after some time | no |
| l06 | Key Code has not been provided in input | yes |
| l07 | Error while parsing Key Code from input | yes |
| l08 | XML Payload has not been provided in input | yes |
| l09 | Error while parsing XML Payload from input | yes |
| l10 | Error while parsing Controls from input | yes |
| l11 | Error while parsing Configuration from input | yes |
| l12 | Salt has not been provided in input | yes |
| l13 | Error while parsing Salt from input | yes |
| l14 | Error while parsing Pay Info from input | yes |
| l15 | Error while parsing Locale from input | yes |
| l16 | Unknown error occurred | code only (`L16`, no message key) |
| l17 | Trust has not been provided | yes |
| l18 | Mandatory salt values have not been provided | no |
| l19 | Error while parsing mandatory salt values | no |
| l20 | Trust is not valid | no |
| l21 | Need to initialize first | no |
| l22 | Valid SecurePinUrl missing from Cred Allowed | no |
| l23 | Invalid response received from issuer bank for ATM Pin | no |
| l24 | CredType is missing | yes |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | yes |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | no |
| l27 | CredType and TransactionId should be an array | yes |
| l28 | TransactionId count is not same as CredType | yes |
| l29 | TransactionId can not be same | yes |
| l30 | Invalid cred type. Supported-[...] (section 6.3) | yes |
| l31 | Transaction Id is missing | yes |
| l32 | Invalid Controls combo received. | yes |
| `L40` | `Lite or Biometric key not found` (literal in code, **no** bundle key) | yes (new vs 2.26.34.4 bundle) |

Trigger conditions seen in the same method (`inferred` from `String.contains` checks, control flow not decompiled): `L32` fires when the controls string contains both `AADHAAR` and `ATMPIN`; `L40` fires when it contains `BIOAUTH`, `ARQC` or `IDENTITY` and no `NPCI-LITE` key is present. The remaining triggers (what raises `L25`, `L28`, etc.) were not traced.

### 6.3 `credType` values by generation (`found`)

| `credType` | `cl18` bundle (6 values) | Top-level bundle (15 values) |
|---|---|---|
| `setMpin` | yes | yes |
| `changeMpin` | no | yes |
| `pay` | yes | yes |
| `collect` | yes | yes |
| `reqBalChk` | yes | yes |
| `reqBalEnq` | yes | yes |
| `mandate` | no | yes |
| `binding` | yes | yes |
| `kyc` | no | yes |
| `setTpin` | no | yes |
| `changeTpin` | no | yes |
| `logs` | no | yes |
| `clsync` | no | yes |
| `walletsync` | no | yes |
| `mandateUpiLite` | no | yes |

Combination rules from `l25`/`l26` (`found` message text): `pay` or `collect` must be accompanied by `reqBalChk`; `credType` and `TransactionId` are arrays of equal length with distinct transaction ids (`l27`–`l29`). Enforcement code was not traced. The new values map to features documented elsewhere: `mandate` (UPI mandates), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, see `WA_PAYMENTS.md` section 4), `walletsync` and the eRupee template field (CBDC rail, service type `ERUPEE`, section 7.2). The mapping from `credType` to specific GraphQL ops is not established (`unknown`).

---

## 7. Credential and challenge blocks as found

### 7.1 Input bundle to `GetCredential` (`found`, same keys in both generations)

| Bundle key | Content |
|---|---|
| `keyCode` | NPCI key code (error `l06`/`l07` if missing/unparseable) |
| `keyXmlPayload` | NPCI public-key XML payload (`l08`/`l09`) |
| `controls` | credential-control JSON (`l10`; combos checked, `L32`/`L40`) |
| `configuration` | UI/behaviour config (`l11`) |
| `salt` | payment-field JSON of section 4 (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | display fields for the `payinfo.*.label` strings (`l14`) |
| `trust` | trust token (`l17`/`l20`) |
| `languagePref` | locale (also pref `org.npci.upi.language.pref`; `l15`) |

Roles for `keyCode`/`keyXmlPayload`/`trust` follow NPCI vocabulary and the error text; payloads were not inspected (`inferred`).

### 7.2 Challenge/credential string prefixes in `o000000O` (2.27.2.2, `found` literals)

| Literal prefix | Service/mode literal near it | Meaning (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | standard UPI CL challenge/credential, protocol tag |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | UPI Lite variant |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | token variant (CL 1.9 naming) |
| (no prefix literal) | `NPCI-ERUPEE` | eRupee service type, `CLServices` types `UPI`/`ERUPEE` per `WA_PAYMENTS.md` section 6.4 |

`o000000O` also contains the JSON field names `txnId` and `credential` and the regex `\{([^}]*)\}`. The legacy generation carries the plain `2.3-v1.8|` tag (`X.UbX.getChallenge`, `X.VMx`, see `WA_PAYMENTS.md` section 6.4). The cipher/signature steps behind each prefix are not re-traced here (device-binding crypto: `WA_PAYMENTS.md` section 6.2).

### 7.3 Per-credential and device-key JSON (`GetCredential`, `found` literals)

Device-key block string template (assembled from literals in `GetCredential.OooO00o(String,String,String)`, result converted by a base64 helper `X.ClE.A1B`):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Field | Value | Tier |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (an EC P-256 key, not the RSA-2048 device-binding key of `WA_PAYMENTS.md` 6.2) | `found` literal; what key `keyValue` carries is `inferred` (public key, base64) |
| `ki`, `timestamp` | caller strings | `found` slots, semantics `inferred` |

A second `{ "version": "1.0", "credType": "` literal occurs ~1000 lines later in the same class (credential assembly with the salt fields of section 4); it was not read to the end (`unknown` full shape).

Other literals in the same activity (`found`): control entry fields `type`, `subtype`, `dLength`; `subtype` values `MPIN` (with `setMpin`) and `NMPIN` (with `changeMpin`) appear next to the cred-type strings (association `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; OTP-resend config keys `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (put on the controls JSON in `o0000O00`).

---

## 8. NPCI OTP auto-read rules

### 8.1 Two files, one schema (`found`)

Schema per rule: `sender` (array of regex), `message` (regex/substring trigger), `otp` (regex). Every rule in both files has `sender: ["[a-zA-Z]+"]` and `otp: "\\d{6}"`; only `message` differs. No phone numbers, bank names or short-codes appear in either file.

| # | `message` trigger | `cl18/` (490 B, 5 rules) | Top-level (636 B, 7 rules) | Order in top-level |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | yes (position 5) | yes | 1 |
| 2 | `is your OTP` | yes (1) | yes | 2 |
| 3 | `OTP is` | yes (2) | yes | 3 |
| 4 | `OTP for UPI` | no | yes (new by 2.26.49.6) | 4 |
| 5 | `UPI PIN` | no | yes (new by 2.26.49.6) | 5 |
| 6 | `one time password is` | yes (3) | yes | 6 |
| 7 | `is your one time password` | yes (4) | yes | 7 |

The 2.26.34.4 file (5 rules) equals the `cl18` copy (`found`, research archive). The asset was unchanged 2.26.49.6 → 2.27.2.2. Rules 1 and 4–5 are the only ones with an explicit regex form (`.*` wildcards in rule 1); the others are literal substrings that also parse as regexes.

### 8.2 Consumers (`found`)

| Aspect | Legacy `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | New `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Asset path | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"` passed to `o0000Ooo.OooO00o(String, Context)`, which prepends `"npci/"` and calls `AssetManager.open` |
| Rule keys read | `sender`, `message`, `otp`, `\d{` | `sender`, `message` only (no `"otp"` literal in the class) |
| OTP extraction | rule `otp` regex (`\d{6}`); a caller-supplied length `i` builds `\d{` + `i` + `}` instead (builder closing inferred from 2.26.34.4 reading) | hard-coded `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b`, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Sender/message match | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | same, via `X.UZI.A1T(regex, input)` |
| Classification | body contains `Aadhaar`/`AADHAAR` → pref `otp_type_aadhaar`, else `otp_type_bank` | same keys; also referenced in `GetCredential`, `o000OO00$OooO0OO` and legacy `s` |

Behavioural consequence (`found`): in the new consumer the rule file only gates **whether** an SMS matches; the digit-count flexibility (4/6/8/10/12) comes from the code, so the files' `\d{6}` is dead data there. The earlier 2.26.49.6 note wrote the alternation separator as `/`; the 2.27.2.2 literal uses `|` (transcription slip in the older note, not a build change).

The rules are purely auto-read convenience: the OTP is issued by the bank/NPCI, only extracted client-side and cached in SharedPreferences for the PIN/registration UI. Nothing here generates or validates an OTP (`found` for the extraction path; server-side validation at the bank is `inferred`).

### 8.3 Manifest and gating

| Item | State | Tier |
|---|---|---|
| `android.permission.RECEIVE_SMS` | declared (manifest line 156) | `found` |
| `android.permission.READ_SMS` | absent | `found` |
| Whether `RECEIVE_SMS` feeds the NPCI flow, or the OTP arrives via another mechanism (e.g. a user-consent API) | not traced | `unknown` |
| Which bundle (top-level or `cl18`) is selected at runtime | not traced | `unknown` |

`GetCredential` also holds the `AQR`-equivalent OTP result path: AIDL `execute` literals `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (cl18 binder, `inferred` mapping in `WA_PAYMENTS.md` section 6.4).

---

## 9. Evolution

| Item | 2.26.34.4 (research archive research) | 2.26.49.6 (research archive re-check) | 2.27.2.2 (this check) |
|---|---|---|---|
| `version.properties` keys | 10 | 14 (keys 11–14 new) | 14, unchanged |
| `credType` values in `l30` | 6 | 15 | 15 (unchanged); `cl18` keeps 6 |
| `cl18/` directory | absent (assets top-level) | present, legacy copies | present, `cl18/version.properties` 624 B |
| OTP rules | 5 | 7 | 7 |
| OTP consumer | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + legacy `u` | `o000O0O0` in `smali_classes15`; legacy `u`/`s` in `com.whatsapp.npci.cl18` split over `smali_classes6/10/13/14/15` |
| Properties loader | not located | `OooOOOO` (`smali_classes11`) | `OooOOOO` in `smali_classes15`; locale logic and `cl-messages_` prefix are in `OooOOOO`, the `cl-messages_en_us.properties` open is a fixed const in the exception-typed `OooOo00` |
| Hardware attestation (`setAttestationChallenge`) in the new generation | n/a | n/a | present (`WA_PAYMENTS.md` section 6.4) |
| Business CL assets | not checked | not checked | `version_cl_1.5.properties` only |

The dex split a class sits in changes per build; class ids are not stable. Re-resolve by strings (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`) when moving to a new build.

---

## 10. Gotchas and key distinctions

| Symptom / confusion | Cause | Fix / note |
|---|---|---|
| Template order from `version.properties` assumed to be the wire salt order | the salt builder `o0000O00` hard-codes a different field order (section 4) | treat asset templates and the builder separately; relation `unknown` |
| 6-digit-only OTP assumption | legacy consumer defaults to `\d{6}`, new consumer accepts 4/6/8/10/12 digits | use the new consumer's regex for 2.27.2.2 |
| "5 OTP rules" quoted from the 2.26.34.4 research archive topic | active file has 7 rules since 2.26.49.6; 5-rule file is the `cl18` copy | cite per generation |
| Assuming `eRupeeWalletAddress`/`purposeCode` templates are decoded in full | keys 11/12 only decode as a tail; 13/14 are full | section 3.3 |
| Treating `ECwithSPEC256r1` device-key JSON as the RSA binding key | different literal paths; RSA-2048 `CN=NPCI_CERT` is in `X.UZJ.A0l` callers | `WA_PAYMENTS.md` section 6.4 |
| CL error text equated with NPCI-issued codes | `L`-codes are in-library strings; no code crosses the AIDL boundary beyond booleans (`WA_PAYMENTS.md` section 12.4) | WhatsApp-side message from the boolean |
| `cl-messages` locale | loader tries `cl-messages_` + `Locale.getLanguage()`, fallback `en_US`; only `en_us` ships (`found`) | other locales `unknown` |

---

## 11. Notes / limits

- Static only: asset reads of the 2.27.2.2 consumer and Business apktool trees, smali const-string/control-flow reading. No decompilation of the CL classes beyond what is cited, no traffic capture, no runtime run. Nothing here is `tested`.
- Re-verified against 2.27.2.2 in this pass: asset sizes and key counts, fragment offsets (script), keys 11–14 decode, `l`-bundle diff between generations, OTP rule files, loader/consumer string presence, `o0000O00` salt builder, `o000000O` prefixes, `GetCredential` JSON literals, Business asset set.
- Not re-verified (taken from research archive): 2.26.34.4 raw asset copies and the 2.26.34.4/2.26.49.6 per-version class ids and locations; `CLRemoteService` method list and the device-binding crypto (see `WA_PAYMENTS.md`); `C0315u` behaviour in 2.26.34.4.
- Authorship strings in the asset header ("Created By - ...") are source-literal comments and carry no further evidence.
- No keys, tokens, phone numbers or account data are quoted; the `keyCode`/`keyXmlPayload`/`trust` values were not read.

| Unknown / unverified | Why |
|---|---|
| How fragments of `version.properties` are selected/ordered at runtime | consumer not traced |
| Relation between the asset templates and the hard-coded `o0000O00` salt order | not traced |
| Which CL generation (top-level vs `cl18`) the payment flow binds | not traced |
| Which OTP rule file is read at runtime | not traced |
| Whether `RECEIVE_SMS` (not `READ_SMS`) feeds the OTP flow | not traced |
| Usage of `L05`, `L18`–`L23`, `L26` and what raises `L25`/`L28`/`L29` | only `o0000O00` searched |
| Full shape of the credential JSON beyond the device-key block | second `credType` literal not read to the end |
| Full base64 template for keys 11/12 (head not decoded) | only a tail slice decodes |
| `credType`-to-GraphQL-op mapping | no mapping evidenced |
| Business 2.26.49.6 CL asset state | no 2.26.49.6 Business tree checked |
| Whether UPI-scope is explicit | no literal "UPI" in the properties; scope rests on vocabulary (`inferred`) |
