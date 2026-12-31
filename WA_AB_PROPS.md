# WhatsApp AB Props — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** AB props / feature flags on Android: numeric flag ids and typed default tables, typed readers and read options, MobileConfig layer (Stable IDs, unit types, `params_map_v4_u*`, `MetaConfigFetchMutation`), props sync IQ (`xmlns="abt"`: hash, refresh, refresh_id, delta, expo keys, sampling weights), group-level props, pre-registration props, on-device (offline) experiments, storage on device, exposure logging, override and debug paths, relation to the flag ids cited in other reports, flag catalog by area, Baileys comparison

---

## 1. What it is (technically)

AB props are the client's server-driven feature flags. Every flag is identified only by a numeric **config code** (e.g. `20548`); no flag name exists in the APK. The client ships a typed default table per code, asks the server for overrides over an IQ, stores the answer in SharedPreferences and reads it through one abstract reader class. A second, Meta-derived layer (MobileConfig) runs next to it and can become the source of truth. All statements come from static analysis of the decompiled APK; nothing was captured on the wire. Tiers: **found** = read in code or data, **inferred** = deduced, **unknown** = not resolved. Obfuscated names are per-build. The 2.26.41.6 ids were re-resolved in 2.27.2.2 by strings, field names and constants where the table shows a 2.27.2.2 id; ids shown only with the 2.26.41.6 label were not re-resolved and are kept as old-build handles. Body text that cites a `C...` id is the 2.26.41.6 id; the id map is in 1 and 15.2.

| Layer | 2.26.41.6 name | 2.27.2.2 name (consumer) | Role |
|-------|----------------|--------------------------|------|
| Reader base | `C00D` (abstract) | `X/07T` (abstract) | typed accessors, caches, exposure, MobileConfig switch |
| Main store | `C08J` (`extends C00D`, prefs `ab-props`) | `X/07U` (`extends X/07T`; Business `X/07H`) | holds the five default maps, reads all normal flags |
| Pre-chatd store | `C0D9` (prefs `ab-prechatd-props`) | `X/0CI` (`extends X/07T`, log `ABPreChatdProps`) | flags fetched over HTTP before the account is connected |
| Private store | `C0ER` (prefs `ab-private-abprop`) | `X/0Dh` (`extends X/07T`) | on-device experiment values |
| Read options | `C00F` (`AbPropsOptions`) | `X/09y` | exposure mode + first-access pinning |
| Typed descriptors | `C054909t` ABPropBoolean, `C055109v` ABPropInt, `C1OT` ABPropFloat, `C055009u` ABPropString, `C055209w` ABPropJson | `X/09d` bool, `X/09f` int, `X/1Ek` float, `X/09e` string, `X/09g` JSON | id + call-site default |
| Sync manager | `C0D2` (`ABPropsManager`) | `X/0CC` | storage, hash, refresh, backup, pre-chatd update |
| Request / response | `C27646BzW` (request), `C28894Cgv` (response + error) | `X/NZx` (request), `X/OYK` (response + error; log `AbPropProtocolHelper/onReceiveABProps`) | `<iq xmlns="abt">` |
| Trigger | `RunnableC48591z1` default branch (log `MessageHandler/maybeGetNewAbProps`), `C1S0` handler of `<... abprops/>` | `X/2Ha` (log `MessageHandler/maybeGetNewAbProps`), `X/18M` (Business `X/17x`, handler of the `abprops` child) | when a fetch is sent |
| Group props | `C41861nA` (`GroupAbPropsManager`), `C502324k` (trigger), `C28900Ch1` (response) | `X/21R` (`GroupAbPropsManager`), `X/3x2` (fetch gate, log `GroupAbProps/fetchSkip`), `X/CdJ` (request/response, `_lastRefreshHash`), `X/CPd` (client errors) | per-group values |
| MobileConfig | `C053409d` (factory), `C054709r` (`InterfaceC054609q`), `C06510El` (Stable-ID table), `C34081Wt` / `C34091Wu` (typed lambdas), `C06460Eg`, `C053809h` (overrides table), `CQN` + `C29448CqB` (fetcher), `C41251mA` (fetch coordinator) | `X/08h` (factory, `mc_overrides.json`), `X/0E0` (Stable-ID table), `X/095` / `X/090` / `X/091` (context, overrides table, overrides-file reader), `X/1qN` (fetcher), `X/1qK` (fetch coordinator `MobileConfigFetchCoordinatorImpl`), `X/2Ha` (`onAbPropsFetch`) | native-backed engine, MEX fetch; the typed lambdas and `C06460Eg` / `C054709r` were not re-resolved |
| Exposure | `C42831om`, `BxP`, `C27952CBv`, WAM event `C44051qo` (5504) | WAM event class `X/28u` (5504); `C42831om`, `BxP`, `C27952CBv` not re-resolved | exposure keys |
| Offline AB | `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `ConfigVariable` | `X/Nta` (log `abprops-offline-assigned-after-registration-verified`), `X/Nwc` (offline exposure strings), `X/NZZ` (user-info map); the other classes not re-resolved | local experiment assignment |
| Observers | `C0NE` (3 callbacks), 46 implementers, e.g. `CY8` | `X/0Hj` (4 callbacks), 76 implementers (grep count), e.g. `X/EfM` | react to changed values |

Decisive points:

- The flag id space is one numeric space (max id **47771** (changed in 2.27.2.2: was 39140), 24,599 ids with a default (was 21,424)). `C05Z.A00(n)`, `C1XG.A0I(n)`, IQ type ints and WAM ids are different number spaces (section 13).
- Names never reach the client. Not in the default tables, not in the sync response (`config_code` only), not in a resource.
- There are three parallel sync paths: the `abt` IQ (user level), the `abt` IQ with `group=` (group level), and the MobileConfig MEX fetch (section 4). 2.27.2.2: the MobileConfig side has more fetch operations than the one named here (3.3).

---

## 2. Flag model

### 2.1 Types and default tables (found, `C08J`; 2.27.2.2: `X/07U`)

Five immutable maps are built in the `C08J` constructor (`buildKeepingLast`, so duplicate puts in the decompile are harmless). Counts are unique ids per map. The 2.26.41.6 columns are the old ids and counts; the 2.27.2.2 columns were re-counted by a register-tracking pass over `X/07U` (bool 19,404, `true` 1,614, code range 15..47771, total 24,599, found; the int / string / JSON / float counts are the research archive's, `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`):

| Type | Map (2.27.2.2) | Accessors on `C00D` / `X/07T` (2.27.2.2) | Ids 2.26.41.6 | Ids 2.27.2.2 | Example |
|------|----------------|------------------------------------------|---------------|--------------|---------|
| bool | `A1A()` / `A1O()` | `A15(id)`, `A18(ABPropBoolean)`, `A0E(...)` / `A1J(id)`, `A1M(09d)`, `A1K(09y, id)` | 16,668 (1,237 default `true`) | 19,404 (1,614 default `true`) | `9667` true |
| int | `A1C()` / `A1Q()` | `A0b(id)`, `A0f(ABPropInt)`, `A02(...)` / `A0n(id)`, `A0r(09f)`, `A0o(09y, id)` | 3,530 | 3,898 | `996` 604800 |
| float | `A1B()` / `A1P()` | `A0Z(id)`, `A0a(ABPropFloat)`, `A00(...)` / `A0l(id)`, `A0m(1Ek)` | 177 | 184 | `31535` 0.0 |
| string | `A1E()` / `A1S()` | `A0j(id)`, `A0n(ABPropString)`, `A08(...)` / `A0v(id)`, `A10(09e)`, `A0y(09y, id)` | 867 | 929 | `34350` regex |
| JSON | `A1D()` / `A1R()` | `A0p(id)`, `A0r(ABPropJson)`, `A09(...)` / `A13(id)`, `A15(09g)`, `A14(09y, id)` | 182 | 184 | `21995` `{}` |

No id sits in two maps (2.27.2.2: re-checked, the five maps of `X/07U` are disjoint). Static literal reads (`A15(n)`, `A0b(n)`, `A0j(n)`, `A0Z(n)`, `A0p(n)`): 16,355 call sites in `p000X` and `com` in 2.26.41.6; descriptor reads come on top (construction sites: 492 ABPropBoolean, 482 of them distinct, 259 ABPropInt, 30 ABPropFloat, 66 ABPropString, 12 ABPropJson). 2.27.2.2 (found, research archive sweep plus own rg): 14,308 constant-code accessor call sites over 6,840 codes; direct constructor sites 907 `09d`, 244 `09f`, 130 `09e`, 21 `09g`, 49 `1Ek`, plus static factory calls (for example 2,100 `09d` via one `(IZ)` factory, 985 via an `(IZZ)` one); the research archive counts 5,418 descriptors over 4,691 distinct codes. The two builds were counted with different passes; the totals are not a like-for-like delta. 13,141 default codes have no constant-code reference or descriptor in this build (absence is `unknown`, not "unused"). Business `X/07H` is value-for-value identical to consumer: same 24,599 codes, 0 differing defaults (research archive, found).

Default resolution (found, `C00D.A0D`, `A01`):

| Step | Rule |
|------|------|
| 1 | value cached in memory for this process |
| 2 | stored server value in prefs `ab-props` under key `String.valueOf(id)` |
| 3 | default from the map of the id's type |
| 4 | call-site default of an ABPropX descriptor (only when the map has no entry) |
| 5 | none: `IllegalArgumentException("Unknown BooleanField: <id>")` (int: `Unknown IntField`) |

For all 482 distinct ABPropBoolean descriptors the id exists in the map and the descriptor's production default equals the map default. `debugDefaultValue` of ABPropBoolean differs from the production default in 182 of them but is read nowhere except in `equals` / `hashCode` / `toString` (smali: the field `A02` is referenced only inside `09t`; the accessors use only id and production default). It has no runtime effect in this build.

2.27.2.2 (found): the same holds. `rg` over all `smali*` finds 0 reads of field `A02` outside the descriptor's own class for all five descriptor classes (`X/09d`, `09f`, `09e`, `09g`, `1Ek`); the accessors (`A1L` / `A1M` / `A1N`) use only the production default (`A01`). The research archive counts 1,108 props whose descriptor debug default differs from the shipped default (1,033 bool false to true, 6 bool true to false, 58 int, 9 string, 2 JSON; 1,106 of them with code >= 25,000); the 2.26.41.6 figure (182) was taken over 482 distinct ABPropBoolean descriptors only, a different base. Still no runtime effect; no build-type switch on this path.

### 2.2 Value parsing on store (found, `C0D2.A00`; 2.27.2.2: `X/0CC.A01`, same five typed branches via `A1O()` / `A1Q()` / `A1P()` / `A1S()` / `A1R()`, same `ABPropsManager/invalid format for config; configCode=` rejection)

| Map of the id | Stored as | Parse |
|---------------|-----------|-------|
| bool | `putBoolean` | `Integer.parseInt(config_value) != 0` (wire form `"1"` / `"0"`) |
| int | `putInt` | `Integer.parseInt` |
| float | `putFloat` | `Float.parseFloat` |
| string | `putString` | as is |
| JSON | `putString` | validated with `new JSONObject(...)`; failure logs `ABPropsManager/invalid format for config; configCode=...` and the prop is not stored |
| id in no map | `putString` | stored as a string; a typed read of such an id has no default and throws (2.1 step 5) |

Unlike the WA Web table (unknown codes dropped), Android keeps unknown codes as strings (found).

### 2.3 Read options (found, `C00F` = `AbPropsOptions`; 2.27.2.2: `X/09y`, constants `A03` / `A02` / `A06` / `A05` / `A04` with the same exposure-mode / first-access pairs, found; the three mode strings `WITHOUT_EXPOSURE_LOGGING`, `WITH_EXPOSURE_LOGGING`, `WITH_URGENT_EXPOSURE_LOGGING` are still in `X/09y.toString`; the pre-chatd store `X/0CI` still returns `A04` when flag **24317** is on, else `A03`)

| Constant | exposureOptions | firstAccessValue | Used as |
|----------|-----------------|------------------|---------|
| `A03` | WITH_EXPOSURE_LOGGING (1) | false | default for all plain reads (`A15`, `A0b`, ...) |
| `A02` | WITH_EXPOSURE_LOGGING | true | `A19(...)`, `A16`, MobileConfig bootstrap reads |
| `A06` / `A05` | WITHOUT_EXPOSURE_LOGGING (0) | false / true | `A00()` derives them |
| `A04` | WITH_URGENT_EXPOSURE_LOGGING (2) | false | pre-chatd store when flag **24317** is on |

`firstAccessValue = true` pins the first value read in the process in `C00D.A07` (ConcurrentHashMap); later reads of that id return the pinned value even after a sync (found, `C00D.A0D`, `A0i`). Plain reads use the cache `A0P`, which `A0s()` clears after every sync.

### 2.4 Read path and source of truth (found, `C00D.A07` smali; names of the switches inferred from use)

```
read(id)
  ├─ A14() true  (A0E && A0b && !A0S)  and A08 set  and MobileConfig context present
  │      └─► MobileConfig value via C34081Wt/C34091Wu  (Stable ID lookup, C054709r.B6F)
  └─ else
         ├─ legacy value: cache A0P ► prefs "ab-props" ► default map
         └─ if A0E && A0G (shadow): also read MobileConfig and compare (A0C)
```

| Field | Source | Meaning (inferred) |
|-------|--------|--------------------|
| `A0F` | pref `23048` (bool), `C08J` only | MobileConfig initialised for this account |
| `A0E` | `A0F` or pref `27668` (int) > 0 | MobileConfig active (`C08J` only; false for `C0D9`, `C0ER`) |
| `A0b` | pref `24896` | MobileConfig is source of truth |
| `A0S` | pref `25403`, re-read in `A0s()` | override back to the legacy path |
| `A0G` | pref `22646` | shadow comparison on |
| `A0c` | pref `38895` == 1 | per-read cache `A0d` for MobileConfig values |
| `A08` | AtomicBoolean, set in `C054709r.BN4` (MobileConfig init) | MobileConfig ready; only then is the MobileConfig path taken (found); reset in the constructor to false |

All six are AB props themselves, read straight from the prefs file at construction (found). Shadow mode builds a comparison record `N25` and sends a field-stats event (`C56612Vl`, value `mobile_config_inconsistent_value`) sampled 1 in flag **22647** (default 10) (found). When MobileConfig is the source and an id has no Stable ID, the typed lambda returns `false` / `0` / `""` with value source `INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`, not the default map value (found in `C34081Wt`; effect on the 70 default-only ids inferred).

**2.27.2.2 (found, `X/07T.<init>` and `A1I()`):** the switch logic is unchanged in shape; the fields renamed and some inputs moved.

| 2.26.41.6 field | 2.27.2.2 field | Source in 2.27.2.2 |
|-----------------|----------------|--------------------|
| `A0F` | `A0H` | pref `23048` (bool), only when the store is `X/07U` |
| `A0E` | `A0F` | `A0H` or pref `27668` (int) > 0, only for `X/07U` (false for `X/0CI`, `X/0Dh`) |
| `A0b` | `A0h` | pref `24896` |
| `A0S` | `A0W` (AtomicBoolean) | pref `25403`, re-read in `A16()` |
| `A0G` | `A0I` | pref `22646` (shadow comparison, log tag `WAMCShadowTestingLogger`) |
| `A0c` | `A0i` | pref `38895` == 1 |

`A1I()` = `A0F && A0h && !A0W` (smali read), the same condition as `A14()` above. Also read in the constructor in 2.27.2.2 and not in the 2.26.41.6 text: ints `42418` / `42419` (fields `A01` / `A00`, `X/07U` only), bools `43759` (`A0J`), `46322` (`A0K`, default `true` in the map), `42714` (`A0E`), `46642` (`A0G`); meaning unknown. `A08` of the 2.26.41.6 table (MobileConfig ready) was not re-resolved; the constructor now has two AtomicBooleans `A0A` / `A0B` besides `A0W`.

---

## 3. MobileConfig layer

### 3.1 Stable IDs (found, `C06510El.A0J`; 2.27.2.2: `X/0E0.A00`)

`long[39141]` indexed by config code, 21,380 non-zero entries. `C054709r.B6F(id)` returns the entry (0 = none). 21,354 ids exist in both the default maps and this table; 70 ids are default-only, 26 Stable-ID-only.

**2.27.2.2 (found, parsed from the `aput-wide` fills of `X/0E0`; array allocated with `0xba9c`):** `long[47772]`, 24,609 non-zero entries (identical in Business, research archive). 24,599 ids exist in both the default maps and this table; **0 default-only** (was 70), **10 Stable-ID-only** (was 26): 27792 (string/JSON), 27802 (int), 27957, 29077, 29774, 31360, 33000, 33045, 35211, 38041 (bool; 35211 is a GROUP id with no default entry, 33000 carries the bool-true bit). The field layout below was re-checked on all 24,609 entries and holds: value type 1 bool 19,412, 2 int 3,899, 3 string or JSON 1,114, 4 float 184 (no mismatch against the default maps); unit type 1 SESSIONLESS 671, 2 SESSIONBASED 23,905, 6 GROUP 33; config index `0..23904`, unique (23,905 values); bits 60-63 value `2` on 1,615 entries (all 1,614 true-default ids plus 33000). So the "70 default-only ids" effect (3.1 / 2.4) no longer applies to this build.

| Bits | Field | Evidence |
|------|-------|----------|
| 0-15 | slot index | `C053809h.A00`: `j & 65535`; meaning inferred |
| 32-47 | config index, `0..20780` (2.27.2.2: `0..23904`), one per entry in id order | `C06460Eg.A00`: `(j >>> 32) & 65535`, `C053409d.A08(int)` (names: 2.26.41.6; the bit layout was re-checked on the 2.27.2.2 table, not the readers) |
| 48-53 | value type: 1 bool, 2 int, 3 string or JSON, 4 float | cross-tab against the default maps, no exception (2.27.2.2: re-run, 0 mismatches) |
| 54-59 | unit type: 1 SESSIONLESS (564 ids), 2 SESSIONBASED (20,781), 6 GROUP (35) | cross-tab; section 3.2. 2.27.2.2: 671 / 23,905 / 33 |
| 60-63 | value `2` iff the bool default is `true` | 1,231 of 1,231 ids; 6 true-default ids have no Stable ID. 2.27.2.2: 1,614 of 1,614 true-default ids, plus Stable-ID-only 33000 |

### 3.2 Unit types and `params_map_v4_u*` (found; 2.27.2.2 values in the table and below)

`assets/params_map_v4_u<N>.txt` is loaded by `N3E` with `N` = MobileConfig unit type (`AbstractC24817AmY.A00`): 0 NULL_VALUE, 1 SESSIONLESS, 2 SESSIONBASED, 3 PAGEID, 4 ADMINID, 6 GROUP, 7 FAMILY_DEVICE_ID, 8 FRLID, 9 AD_ACCOUNT_ID, 10 WEARABLE_DEVICE_OWNER_ID (2.27.2.2: the unit-type name switch in `X/08h` adds 12 GUEST_ID; 5 and 11 are not unit types, `%d is not a MobileConfigUnitType`). The suffix is the unit type, not a value width. The native library carries the same format string `params_map_v4_u%d.txt` (`libmobileconfig-jni.so`).

| File | Unit | Entries | Version key | Ids inside the WA code range |
|------|------|---------|-------------|------------------------------|
| `u1` | SESSIONLESS (usable before login) | 575 (2.27.2.2: 684) | 565 (672) | 564 (671) |
| `u2` | SESSIONBASED | 20,844 (23,988) | 20785 (23914) | 20,781 (23,905) |
| `u4` | ADMINID | 72 (79) | 2 (2) | 0 (ids 112607..121623, same range in 2.27.2.2) |
| `u6` | GROUP | 35 (33) | 35 (33) | 35 (33) |
| `u12` (new in 2.27.2.2) | GUEST_ID | 11 | 1 | 0 (all 11 entries carry code 123447) |

Values in brackets are 2.27.2.2, parsed from `assets/params_map_v4_u*.txt` (found). The header is 30 bytes of u16 fields then the 32-char hash; entry count = (file size - header) / 8 and matches header field 5; version key is header field 4.

Entry (8 bytes, two little-endian u32, header layout as in the file: magic `v4`, `0x7fff` check, version key, count, 32-char hash):

| Field | Finding |
|-------|---------|
| `int2 >> 12` | the WA config code: for `u1`/`u2`/`u6` it matches the Stable-ID table (564 / 20,781 / 35 hits; 2.27.2.2: 671 / 23,905 / 33 hits, every in-range code hit) and the default maps; low 12 bits are 0 for all but a few entries (2.27.2.2: 12 in `u1`, 76 in `u2`, 77 of 79 in `u4`, 10 of 11 in `u12`) |
| `int1` low 16 bits | value-type mask: `0x881` bool, `0x1001` int, `0x1801` string/JSON, `0x2001` float (`u2`); bit 15 set exactly for bool defaults `true` (25 + 1,206 = 1,231; 2.27.2.2: 41 in `u1` + 1,574 in-range in `u2` = 1,615 = 1,614 true defaults + Stable-ID-only 33000). 2.27.2.2: `u1` masks carry an extra bit 10 (`0xc81` bool, `0x1401` int, `0x1c01` string/JSON, `0x2401` float, `0x8c81` bool true) |
| `int1 >> 16` | running slot number (inferred) |
| `u4` ids | outside the WA code range; purpose unknown |

The low 9 bits of `int1` are 1 or 129 only; they are not a parameter id.

The 35 GROUP ids (found, 2.26.41.6): 18205, 23245, 23246, 23397, 23398, 24075, 26013, 26269, 26270, 26862, 27009, 27025, 27247, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 33673, 34075, 34277, 34333, 35211, 35227, 35639, 35772, 36156, 36504, 36505, 37523, 37524, 38082, 38083. Changed in 2.27.2.2 (found, `params_map_v4_u6.txt` and `X/0E0`): 33 ids; **23397, 26269 and 26270 are gone** (no default, no Stable ID) and **46220** is new (int, default 1); the other 32 ids are unchanged. 35211 has a GROUP Stable ID but no default entry (Stable-ID-only, bool). Flag **18205** is read per group by `GroupAbPropsManager` (section 4.7).

### 3.3 MobileConfig fetch over MEX (found, `CQN`, `C29448CqB`; 2.27.2.2: `X/1qN`, `X/HB8`, `X/Ok0`)

MEX mutation `MetaConfigFetchMutation`, schema `whatsapp-android-www`, doc_id **28207206725568030** (2.27.2.2: unchanged, same doc_id in the 2.26.49.6 and 2.27.2.2 persisted-id files, research archive), root field `xwa2_mobile_config_fetch` (changed in 2.27.2.2: `X/HB8` builds the request with name `MetaConfigFetchMutation` and root field `xwa_wa_meta_config_fetch`; the string `xwa2_mobile_config_fetch` is not present anywhere in the 2.27.2.2 tree, whether the field was renamed or the 2.26.41.6 name was taken from another source is unknown). Input fields set in `CQN`: `api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`; always null in the paths read: `batch_size`, `bln_li_hashes`, `bool_opt_policy`, `contact_point`. Log: `WAMobileConfigFetcher/fetchWwwConfigs/request unit_type=...`. 2.27.2.2 (found, `X/1qN`): the same input names are set (`api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`) plus a `queries` field; the four always-null names no longer occur as strings in `X/1qN` / `X/HB8`; the request log now also prints `isAuthenticated`, `queriesLen` and `blnQueriesLen`. Response: a config blob handed to the native manager (`onComplete(true, blob)`), plus `ep_refresh_id` and `ab_key`. `ab_key` is stored as `mc_expo:sys:ab_key` (2.27.2.2: string still in `X/0CC` and `X/Oj4`).

2.27.2.2 additions (found; whether each existed in 2.26.41.6 is not recorded in this report): `X/1qN` also contains `GuestMetaConfigFetchMutation` (root field `xwa_wa_guest_meta_config_fetch`, doc_id `29849076458110414`, new in the research archive's 2.26.49.6 to 2.27.2.2 diff, variable `input`; used on the unauthenticated path, as the `isAuthenticated` log flag suggests: inferred), a second fetch path `fetchErlangConfigs` with the MEX query `MobileConfigFetchQuery` (schema `whatsapp-android-mex`, inputs `unit_type` `SESSIONBASED` / `SESSIONLESS`, `fetch_type` e.g. `SYNC_FULL`, `api_version`, `global_value_hash`, `client_config_hash`, `ep_refresh_id`, `mc_debug_id`; log `WAMobileConfigFetcher/fetchErlangConfigs/request`), `MobileConfigConsistencyLoggingQuery` (`sendConsistencyLogging`) and a QE-info fetch `mobileconfig_qe_info` (`fetchQEInfo`). `MetaConfigNameFetchMutation` is also listed in the persisted-id files (purpose not traced here).

`C41251mA` (`MobileConfigFetchCoordinatorImpl`) decides when this fetch runs after an AB-props fetch: ABPropInt **36185** (default 0) selects the option: value 2 waits for offline resume (`waiting for offline resume`), every other value fetches now; value 1 checks a stored per-unit fetch version against the `abprops` version (`C054709r.A01`), a delta request compares the app version of the latest handle with `2.26.41.6`. `C054709r.CpO` calls `updateConfigs`, callback log `WAMobileConfigFetcher/updateConfigs() callback: succeeded=`; success stores `last_full_fetch_ms:<unit>:<key>`.

Changed in 2.27.2.2 (found, `X/2Ha`, `X/1qK`, `X/OE4`): the coordinator is `X/1qK` (log `MobileConfigFetchCoordinatorImpl/runPendingFetch`, `WAMobileConfigFunctions/maybeRunFetch: fetchPlan=`); the option is the ABPropInt descriptor `X/0Bt.A0G` (id **36185**, default 0), read in `X/2Ha` (`MobileConfigFetchCoordinatorImpl/onAbPropsFetch option=... mcEpVersion=... abPropsVersion=... abPropsFetch=...`) and `X/1qK`. In `X/2Ha` the values **2, 3 and 5** take the `waiting for offline resume` branch (then `offline resume already completed` if the offline-resume gate is already done), every other value logs `fetching now`; in `X/1qK` the values 1, 3, 4 and 5 are tested and 4 / 5 additionally branch on the MobileConfig factory `X/08h`. The exact per-value meaning is not resolved. The app-version comparison in `X/1qK` now uses the literal `2.27.2.2`. The `updateConfigs` callback log is `WAMobileConfigFunctions/updateConfigs() callback: succeeded=` (`X/OE4`; `emergencyPushConfigs() callback: succeeded=` in `X/2Ft`), not `WAMobileConfigFetcher/...`; `last_full_fetch_ms:` is still written in `X/1qK`. The init-phase option **35778** is `X/0Bt.A0A`, read in `X/09A`.

The `<success>` stanza of the login also carries `mc_ep_version` (emergency-push version of MobileConfig) next to `props` and `abprops` (found, `HandlerThreadC12340b0`; 2.27.2.2: parsed in `X/0fh`, with `X/2Ha` logging `mcEpVersion`); consumer not traced.

---

## 4. Props sync

### 4.1 Request (found, `C27646BzW.A00(boolean force, boolean delta, int refreshId)`; 2.27.2.2: `X/NZx.A00(ZZI)V`, shape and rules re-read and unchanged)

```xml
<iq to="s.whatsapp.net" type="get" id="..." xmlns="abt">
  <props protocol="1" hash="<stored config_hash | empty>" [refresh_id="<last_version>"]/>
</iq>
```

| Attribute | Rule |
|-----------|------|
| `protocol` | constant `1` |
| `hash` | stored `ab_props:sys:config_hash`; empty string when `force` or `delta` is set, or nothing is stored |
| `refresh_id` | only when `delta` is set and `refreshId > 0`; value = stored `ab_props:sys:last_version` |
| send | `MessageClient.A0W(callback, node, id, 220, 32000L)`: IQ request-type int 220, timeout 32,000 ms |

### 4.2 Response (found, `C28894Cgv.CFS`; 2.27.2.2: `X/OYK`, log `AbPropProtocolHelper/onReceiveABProps`; node and attribute names, `ab-props-backup`, 86,400 s default and 600,000 ms floor re-read and unchanged)

```xml
<iq type="result"><props ab_key="..." hash="..." refresh="86400" refresh_id="N" [delta_update="true"]>
  <prop config_code="20548" config_value="1" config_expo_key="..."/>     <!-- one per changed flag -->
  <prop event_code="1094" sampling_weight="N"/>                         <!-- event sampling, no config_code -->
</props><erid>...</erid></iq>
```

| Item | Handling |
|------|----------|
| `config_code` + `config_value` | typed store per 2.2, keyed `String.valueOf(code)` |
| `config_expo_key` | stored as `<code>_expo_key` when non-empty and the value was stored (exposure key of the experiment / group the account sits in; format of the key unknown) |
| `ab_key` | stored `ab_props:sys:config_key`; set as WAM attribute **4473** (both channels) when MobileConfig is not the source |
| `hash` | content hash of the whole set; stored `ab_props:sys:config_hash`; a response without hash and without `delta_update` changes no values |
| `refresh` | seconds, default 86400; stored x 1000 ms in `ab_props:sys:refresh`, floor 600,000 ms; not updated by a delta |
| `refresh_id` | version of the set; stored `ab_props:sys:last_version` (also after a delta) |
| `delta_update="true"` | merge into the existing prefs; hash, key, refresh and `last_refresh_time` are left alone |
| hash present | previous prefs copied to `ab-props-backup` (cleared first) |
| full update (hash present, not delta) | store cleared (keeping `refresh` and `last_exposure_keys`), all props written |
| `event_code` + `sampling_weight` | rows without `config_code`; rewritten into prefs `field-stats-events-sampling` (key = event code, value = weight); code **1094** also sets `app_launch_event_sampling_weight` |
| `<erid>` | encrypted rid: with flag **3664** on it is cleared, with **6084** on and a changed value it is stored as `encrypted_rid` |

After a successful full update: `last_refresh_time` = now (ms), `fetch_app_version` = `2.26.41.6` (2.27.2.2: the literal in `X/OYK` is `2.27.2.2`), error counters reset, observers notified (4.8). 2.27.2.2: `encrypted_rid` gating re-read in `X/OYK`: flag **3664** (`0xe50`) on clears it, flag **6084** (`0x17c4`) on and a changed value stores it, unchanged.

### 4.3 Triggers (found unless marked)

2.27.2.2 locators: login `<success>` parse `X/0fh` (reads `props`, `abprops`, `mc_ep_version`), version compare and log strings `MessageHandler/maybeGetNewAbProps: AB props fetch: versionMismatch:` / `AB Props too old:` in `X/2Ha`, push child handler `X/18M` (stanza tag id `0xeb` = 235, Business `X/17x`; log `MessagingSendMethods/forceFetchABPropsAndMobileConfig/fetch`, skip log `.../skip: message sending not ready`). The `push-config` child of the same handler (type `gcm`) forces a push-token replace, and a `log` child (with `bug_id`, `is_bug_reporter`) triggers a diagnostics capture on the client (research archive, found; what leaves the device is unknown).

| Trigger | Condition |
|---------|-----------|
| login `<success abprops="N">` (also `props`, `mc_ep_version`) | version `N` > stored `last_version`: request with `force` + `delta` + `refresh_id`; mode DELTA (log `versionMismatch`) |
| same path | `last_refresh_time + refresh < now`, or `now < last_refresh_time` (clock moved back; branch read in smali, the decompile omits the else): normal request with stored hash; mode FULL (log `AB Props too old`) |
| incoming `<... abprops/>` child (routed with the `log` and `push-config` children; parent `ib` inferred) | `forceFetchABPropsAndMobileConfig`: `A00(true, false, 0)` (empty hash, full) when message sending is ready; then MobileConfig `BMu` + `CpO` |
| registration | pre-chatd fetch (4.6); offline assignment (6) |

### 4.4 Refresh interval and errors (found)

| Item | Value |
|------|-------|
| default interval | `ab_props:sys:refresh` default 86,400,000 ms |
| server `refresh` | seconds, x 1000, floor 600,000 ms |
| error codes counted | 207, 304, 400-503 (`C28894Cgv.Brt`); other codes only log `unknown error code` |
| retry accounting | `fetch_attemp_count` +1 per error; at 3 `last_refresh_time` = now and the counter resets, so the next try waits one interval |
| last error | `ab_props:sys:last_error_code`, cleared on success |
| delivery failure (`Bog`) | no-op |

### 4.5 Reads during the fetch window

`<props>` can arrive after the first screens read flags. The first read of an id before data exists uses the default; with `firstAccessValue` pinning (2.3) the pinned default stays for the process (found); registration screens wait with a timeout for online props (log strings `RegisterPhoneViewModel/cancelOnlineAbPropsTimeout`, `OnlineAbpropsAsyncStatus`, found; exact wait unknown).

### 4.6 Pre-chatd props (found, `C44707Jfc`, `C43414Iwr`, `K49`, `C0D2.A08`; 2.27.2.2: request `X/O52` (strings `checkPreChatdABProps`, `reg-onboard-abprop-request`, `pref_pre_chatd_ab_hash`), store `X/0CI` (`pref_expo_keys`, `ABPreChatdProps`), state keys in `X/0CC`; the prefs `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` and the `abprop_exposure` / `ab_prechatd_exposure` funnel strings (`X/Nqh`) are still present)

Before the account is connected the registration HTTP client calls `checkPreChatdABProps` (`reg-onboard-abprop-request`) with `ab_hash` (pref `pref_pre_chatd_ab_hash`). The result carries a new hash, an `expConfigs` JSON array of `{config_code, config_value, config_expo_key}`, an `ab_key` and a next-fetch delay (`pref_pre_chatd_ab_next_fetch_time` = now + delay). `C0D2.A08` clears the pre-chatd store (`A04`) and rewrites it with the same typing rules (2.2) into prefs `ab-prechatd-props`. Exposure is kept in `pref_expo_keys` (JSON array of `<expo_key>,<timestamp>`) and sent through the registration funnel log (`abprop_exposure` / `ab_prechatd_exposure`, with `ab_key` from `pref_pre_chatd_ab_key`), not through WAM 5504. Pre-chatd reads use options `A04` (urgent) when flag **24317** is on, else `A03`.

### 4.7 Group-level props (found, `C41861nA`, `C502324k`, `C28900Ch1`; 2.27.2.2: `X/21R`, `X/3x2`, `X/CdJ`, `X/CPd`)

```xml
<iq to="s.whatsapp.net" type="get" xmlns="abt"><props group="<group jid>" hash="<cached | empty>"/></iq>
```

Same type 220 and 32,000 ms as 4.1. The request attribute array has two entries: `group` and `hash` (smali). Gate: flag **16206** (master) and a group conversation being opened (`COK` / `Bnc`); skipped with `reason=cacheValid` until `_nextRefreshTimeInSeconds`, or `reason=disabled`. Response: `hash`, `refresh` clamped to 600..604,800 s (default 86,400), `refresh_id`, `<prop config_code config_value config_expo_key>`, typed by the same default maps (bool, int, float, otherwise string). The ids are in the shared id space; the GROUP unit type (3.2) marks the 35 ids meant for it, and the flag read for a group is `A04(groupJid, id)`. Reads return `null` when the group has no stored value (caller then falls back, not traced). Keys in the group prefs (`groupAbProps`, name inferred from `C00E`): `<jid>_<id>_value`, `<jid>_<id>_exposureKey`, `<jid>_exposureKeysSet`, `<jid>_nextRefreshTimeInSeconds`, `<jid>_lastRefreshHash`. No JSON type for group values.

2.27.2.2 (found): the gate flag **16206** is read in `X/21R` (const `0x3f4e`), the per-group read of **18205** goes through `X/21R.A04(groupJid, 0x471d)` from `X/3x2`; log strings `GroupAbProps/fetchSkip ... reason=disabled` / `reason=cacheValid nextRefreshTime=`, `GroupAbProps/fetchSend ... cachedHash= isFirstFetch=` and `GroupAbPropsManager/onOfflineResumeCompleted/deferring: group abprops not loaded yet` are present; `GroupAbPropsClient/malformedResponse` with `noPropsChild` / `parseFailed` is in `X/CPd`. One more key appears in `X/21R`: `<jid>_lastExposureKeyUpdateTime` (long; the exposure keys of a group are refreshed when more than 86,400,000 ms passed since it); not recorded in the 2.26.41.6 section, whether it existed then is unknown. `X/3x2` also contains the funnel markers `group_abprops_blocking_load`, `group_abprops_load_start`, `group_abprops_load_end`.

### 4.8 Observers (found)

`C0NE` has three callbacks: `BhX` before the new values are written (event 34), `Bfk` and `C2K` after (events 33, 32). Example `CY8` (`PQKeysUploadABPropsObserver`): remembers flag **21198** in `BhX`; if it went `true` to `false` in `Bfk`, it logs `PQ_KEYS_UPLOAD_CODE changed from true to false, deleting all kyber prekeys` and queues `DeleteKyberPreKeysJob`. 46 classes implement `C0NE` (grep count).

Changed in 2.27.2.2 (found): the interface is `X/0Hj` with **four** callbacks (`Bls`, `Bn2`, `BpC`, `CDM`), dispatched from an event switch in `X/HHn`; 76 classes implement it (grep count). `X/EfM` (`PQKeysUploadABPropsObserver`, still flag **21198** = `0x52ce`) remembers the flag in `BpC` (before the write) and compares in `Bn2` (after), then logs the same string and queues `DeleteKyberPreKeysJob`; its `Bls` is a no-op default. Which events map to `Bls` / `CDM` was not resolved.

---

## 5. Storage on device

| Prefs file / key | Content |
|-----------------|---------|
| `ab-props` (`C08J`, `C0D2.A00`; 2.27.2.2: written by `X/0CC` / `X/OYK`, read by `X/07U`) | `<id>` value, `<id>_expo_key`, and the `ab_props:sys:*` keys below |
| `ab_props:sys:config_hash`, `config_key`, `last_version`, `refresh`, `last_refresh_time`, `fetch_app_version`, `fetch_attemp_count`, `last_error_code` | sync state |
| `ab_props:sys:last_exposure_keys` (string set), `last_daily_expo_key_update` | exposure state |
| `ab_props:sys:private_experimentation_id` | random id for on-device experiments (6) |
| `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` | offline-experiment exposure (in `ab-props`) |
| `ab-props-backup` | copy of the previous store, rewritten on every full update. 2.27.2.2 (found for the strings, research archive for the swap): crash-loop recovery `X/0A6` (strings `ForegroundAppCrashLoop`, `BackgroundAppCrashLoop`, file `crash_counter`, pref `mc_instacrash_recovery_enabled`, default false, `mc_instacrash_recovery_pending`) and `X/NWi` restore this backup over `ab-props` without a server round trip; the source of the `mc_instacrash_recovery_enabled` value is inferred, not traced |
| `ab-prechatd-props` | pre-chatd values plus `pref_expo_keys` |
| `ab-private-abprop` | `last_read_time_ms` (updated at most hourly) and private values |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys`, `mc_expo:sys:last_exposure_keys_without_logging` | MobileConfig-side exposure state |
| `ab_props:hash_v2` (2.27.2.2: `X/19P`, `X/1fy`) | string pref in the `ab-props` family; purpose not traced (new to this report, whether it existed in 2.26.41.6 is unknown) |
| `field-stats-events-sampling` | event code to sampling weight |
| `groupAbProps` | group values (4.7); 2.27.2.2 adds `<jid>_lastExposureKeyUpdateTime` |
| `<dataDir>/mobileconfig/mc_overrides.json`, `id_name_mapping.json` | MobileConfig override table, id-name map (file names found in `C053409d`; absent from the APK; 2.27.2.2: `mc_overrides.json` in `X/08h`, `X/08j`, `X/0DG`, `id_name_mapping` in `X/08h`, files still not shipped) |
| `pref_pre_chatd_ab_hash`, `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` | pre-chatd state (registration prefs) |

(2.27.2.2: `ab_props:sys:last_error_code`, `fetch_app_version`, `last_daily_expo_key_update` (`X/23P`) and `private_experimentation_id` re-found as strings; `fetch_attemp_count`, `last_refresh_time`, `refresh`, `config_hash`, `config_key`, `last_version`, `last_exposure_keys` in `X/OYK` / `X/0CC`.)

All files are opened through `C00S.A05(name)` (a `SharedPreferences` handle in the app-private data directory); whether that factory adds encryption or obfuscation was not checked (unknown).

---

## 6. Exposure, experiments, groups

### 6.1 Exposure logging (found)

| Step | Detail |
|------|--------|
| 1 | a read with exposure logging (2.3) calls `A0B(options, this, "<id>_expo_key")` -> `A12` |
| 2 | non-empty expo key not yet in `last_exposure_keys`: added and persisted |
| 3 | main store: `C42831om.A01` posts WAM event **5504** `WamWefrClientExposure` (`wam_wefr_client_exposure`), debounced to at least 1 s; `BxP` calls the WAM runtime (`C0D6.CYl(value, 5029, ...)`; "attribute" inferred from the call shape) with the comma-joined keys (per-source merge when flag **31830** is on) |
| 4 | after a full sync only keys the new response still carries stay in the set |
| 5 | daily resend: on foreground callback `A0A0.BvR`, when more than 24 h passed since `last_daily_expo_key_update` (`sent_with_daily` = true) |
| 6 | pre-chatd: `C27952CBv` pulse thread sends the funnel log (4.6); URGENT mode triggers it immediately |

WAM 5504 fields (Falco names): `dedup_key`, `device_exp_id`, `exposure_key`, `from_metaconfig`, `sent_with_daily`. 2.27.2.2 (found): the event class is `X/28u` (id `0x1580` = 5504, `wam_wefr_client_exposure`, `WamWefrClientExposure {`); its serialization lists nine fields, the five above plus `canonical_ent_last_validation_ts_ms`, `guest_id`, `is_canonical_ent_present`, `user_lid`; the four extra names are not in the 2.26.41.6 text, whether they existed then is unknown. The exposure-key set manager is `X/23P` (keys comma-joined, daily resend when more than 86,400,000 ms passed since `ab_props:sys:last_daily_expo_key_update`, `mc_expo:sys:last_exposure_keys`); the code that uses WAM attribute 5029 and flag **31830** is in `X/MKh` (both constants present; flag **4473** attribute in `X/OYK`); `device_exp_id` appears in `X/ZBp`. Steps 1, 4 and 6 above were not re-traced in 2.27.2.2. `device_exp_id` is a string derived from the device identity object (`C09E.A0J().A03()`); derivation not traced (unknown).

### 6.2 Experiment and group ids

| Id | Where | Meaning |
|----|-------|---------|
| `config_expo_key` | per `<prop>` | exposure key of the experiment arm; opaque to the client, only compared and logged |
| `ab_key` | `<props>` attribute | key of the whole assigned set; WAM attribute 4473 |
| `refresh_id` | `<props>` attribute | version of the set; compared with `abprops` of the login `<success>` |
| `hash` | `<props>` attribute | content hash used for "no change" |
| `private_experimentation_id` | local | random id used as unit for on-device experiments |
| `device_id`, `unit_id` | MEX fetch | MobileConfig unit identity |

Server-side targeting (country, cohort, percentage) is not visible; the client only sees the resulting values (unknown).

### 6.3 Sampling weights (found)

The `<prop event_code sampling_weight>` rows feed the field-stats logger: per event a 1-in-N sampling weight. Event **1094** (app launch) is mirrored to `app_launch_event_sampling_weight`. The key is a WAM event code, not a flag id.

---

## 7. Local evaluation, overrides, debug paths

### 7.1 Offline AB (found, `C24976ApB`, `C27629BzE`, `C60839RQl`; 2.27.2.2: partly re-resolved, see the end of this section)

Experiments compiled into the APK (`C60839RQl.A00`, list of `ON0` -> `ON1` -> `C53973OMy` -> `ConfigVariable{id, name, value, type}`) are evaluated against a local user-info map and written into the `ab-props` store with the same typing rules. Conditions (`RM2` tree) may only use the properties `platform`, `app_version`, `app_build`, `release_channel`, `os_version` (`C0ER.A0B`). User-info keys: `device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country` (SIM country), `private_experimentation_id`. In this beta `app_build` and `release_channel` are the constant `beta`. On assignment the sync keys (`config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version`) are removed so the next online fetch is full, and a critical log `abprops-offline-assigned-after-registration-verified` fires when assignment happens with `registration_state == 3`. Experiment definitions are not enumerated here (unknown).

2.27.2.2 (found): the user-info map is built in `X/NZZ` with the same keys (`device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country`, `private_experimentation_id` read from `ab_props:sys:private_experimentation_id`); `app_build` and `release_channel` are still the literal `beta` and `app_version` is the literal `2.27.2.2`; when system property `fb.report_source` equals `jest_e2e`, `device_id` is replaced by a fixed test UUID literal. The assignment code `X/Nta` still logs `abprops-offline-assigned-after-registration-verified`, removes `config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version` and writes `ab_offline_props:offline_exposure_strings` / `offline_exposure_hash_strings`; `X/Nwc` builds the funnel offline-AB parameters (`exposure`, `exp_hash`, `metrics`, plus connectivity attributes such as `is_wifi`, `is_vpn`, `client_mcc`). The experiment-definition classes (`C60839RQl` and the `ON0` / `ON1` chain) were not re-resolved.

2.27.2.2, separate path (found, `com.whatsapp.infra.privateexp.PrivateABExpFetcher`; the research archive describes it as a privacy-preserving private-experiment assignment next to the normal props): `fetchAndAssignIfNeeded` syncs private experiment universes only when `last_fetch_time_ms` is older than a server-given interval (an interval <= 0 means "private experiment not enabled") and a private abprop was read within the last 7 days (`last_read_time_ms` in `ab-private-abprop`, window `0x240c8400` ms = 604,800,000); it sends `sync_request_id`, `sync_time_delay_min` and the `encrypted_rid`, records the assigned codes in `ab_private_props:sys:last_assigned_codes`, caps the universe count (`universe_count_exceeded:`) and keeps `pe_integrity_<...>_state` keys; API class `PrivateExperimentConfigApi` (`fetchPrivateUniverses`). Whether this path existed in 2.26.41.6 is unknown; the server side and the experiment content are not visible.

### 7.2 MobileConfig overrides (found, inferred effect)

`C053809h` loads `mc_overrides.json` (`hasOverridesFile`, `boolOverrideForParam`, `intOverrideForParam`, `stringOverrideForParam`, `doubleOverrideForParam`, keyed by the packed 64-bit Stable ID), `C053409d.getOrCreateOverridesTable` returns it to the engine. Overrides apply to the MobileConfig path only, not to the legacy prefs path. Whether the engine consults the table in a release build is unknown; no evidence of a runtime test.

2.27.2.2 (found, `X/08h`, `X/095`, `X/090`, `X/091`): the file is `<dataDir>/mobileconfig/mc_overrides.json` (`X/08h`); `X/091` parses it (UTF-8 JSON object, errors swallowed), and the context `X/095` asks the overrides table (`hasBoolOverrideForParam` and the int / double / string variants) before the MobileConfig value, tagging a hit with value source `OVERRIDE`. So the read side does consult the table in this release build when the file exists (found); no file is shipped and no writer exists in app code: the native `updateOverrideForBool` / `Int` / `Double` / `String` / `QE`, `removeAllOverrides` and `setSandboxURL` have declarations only, with no Java caller (rg, found); who could create the file in a production install stays unknown (the app-private path makes it unreachable for other apps without root, inferred). `X/08h` also registers a callback so a changed file is re-read (`onOverridesFileUpdated`).

### 7.3 `override-abprops` deep link (found)

Manifest host `whatsapp-consumer://override-abprops` (exported `DeepLinkActivity` alias). `IJB` maps it to destination id 154 (2.27.2.2: `X/Hsh` maps the host to route id `0x9a` = 154; Business `whatsapp-smb://override-abprops`). `DeepLinkActivity.A0w` parses the path segment `bugbash` and query parameters `feature_name`, `feature_id`, `category`, `min_app_version`, `ready_to_test_time`, and `variants` (base64 JSON array of `{label, abprops:[{abprop_key, abprop_value}]}`) into `BugBashSession` / `BugBashVariant`. An error reason `abprop_override_not_allowed` exists. No code that writes `abprop_key` / `abprop_value` into any prop store was found: `BugBashVariant` is referenced only by the parser and its serializer, and `bugbash_session` is only read (`C51723Mxj`). Gate condition and apply path are unknown.

Changed in 2.27.2.2 (found, `DeepLinkActivity`, `X/JLQ`, `X/Jx9`, `X/JMp`): the manifest also declares the plain host `whatsapp://bugbash`. The query parameters are `feature_id`, `feature_name`, `category`, `variants` and a JSON array `min_versions` of `{platform, build_type, min_version}` (replacing `min_app_version`; `ready_to_test_time` is no longer a `DeepLinkActivity` string). The gate compares the entry for platform `android` and build type `beta` (both literals) with the literal app version `2.27.2.2`; the failure reasons are mapped to strings including `abprop_override_not_allowed`, the condition that yields exactly that reason was not traced. Session model `com.whatsapp.bugbash.BugBashSession(featureName, featureId, category, minVersions, variants)`, `BugBashVariant(name, abProps)`, `BugBashMinVersion(platform, buildType, minVersion)`; the store `X/JLQ` keeps `session`, `active`, `selected_variant_index`, `variant_applied`; the apply task name is `bugbash_variant_override` (`X/Jx9`, `X/JMp`). `BugBashVariant.abProps` is read by no code outside the bugbash package and the apply step goes through an injected `Optional` (research archive, found; the missing writer is inferred to be a stripped internal module). The same override is therefore still not shown to reach any prop store. Also present: Meta-internal portal link built in `X/JMp`, in-app bug reporting classes that reference the session.

### 7.4 Other

| Path | Detail |
|------|--------|
| ABPropBoolean `debugDefaultValue` | declared (182 differ; 2.27.2.2: 1,108 over all descriptor types), never read (2.1) |
| Debug UI | `com.whatsapp.backup.debugscreen.BackupAbPropsUiState` (class name only, backup debug screen; 2.27.2.2: string in `X/K1u`) |
| Aura flag simulation (2.27.2.2, found) | `AuraActivity` shows an "Aura Flags" menu only when `X/1Hh.A00` is true, i.e. int flag **25543** equals 16767 (default 0 in the map); `AuraFlagsBottomSheet` writes `flag_override_<benefitId>` booleans into prefs `aura_flags_prefs` that override the real gating when the simulation flag **26086** (bool, default false) is on (research archive, found; read side not re-read here) |
| Internal-tester flags (2.27.2.2, found by the research archive) | flag **12978** (bool false) is read at 26 constant-code sites (`wamo.*`, in-app bug reporting, companion-device onboarding); **2945** (bool false) gates a `get-country-override` IQ and one of three `is_tester` inputs; the names `IS_EMPLOYEE_ACCOUNT` / `IS_INTERNAL_TESTER` come from the 2.26.35.8 legacy catalog (inferred for this build). Full list: `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md` section 5 |
| System-property overrides (2.27.2.2, found by the research archive) | `X/05i` reads `android.os.SystemProperties` reflectively; `debug.wa.parallel_export_override` replaces one AB descriptor value, `fb.report_source=jest_e2e` forces a fixed device id in the AB request map (7.1) |
| Per-read profiler | prefs `31165` (int) and `32010` (bool) feed `C00D.A0H/A0I/A0J` and a counter class (`Pr8`); purpose not resolved |

---

## 8. Flag ids cited in other reports (verified in 2.26.41.6; re-verified in 2.27.2.2)

Every id was looked up in the default maps and the Stable-ID table. Types are the map types. 2.27.2.2 (found): every id below was re-looked-up in the `X/07U` maps and `X/0E0` with the results stated here; all defaults and types are unchanged except where marked, and all ids that existed in 2.26.41.6 still have a default and a Stable ID (units: all SESSIONBASED except 24317 SESSIONLESS and the GROUP ids).

| Report | Result |
|--------|--------|
| `WA_BAN_SYSTEM_DEEP_EN.md` | 11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 present, bool default false; 12840 and 20278 are **JSON** maps (defaults match); 31535 / 31536 are **float**, default 0.0. **34166 is not a flag**: no default, no Stable ID; `ContactInfoActivity.A0K = C1XG.A0I(34166)` is an injection id (neighbours 34165, 34168, 34169 are the same kind). 2923 absent (as reported) |
| `WA_TCTOKEN_CSTOKEN.md` | all 16 ids present; defaults: 996 / 865 / 26897 = 604800, 997 / 909 = 4, 3802 / 22012 = 26, 4063 = 0, 20606 = 2000, all bool ids false. `299` is the IQ request-type int of the privacy-token IQ, not a flag |
| `WA_META_AI.md` | 25119, 26189, 27083, 37227, 37852, 37054 bool false; **26190 is JSON**, default `""` |
| `WA_USERNAME.md` | all 18 present with the documented defaults; **34350 is a string map entry** (regex), **21995 a JSON map entry** |
| `WA_USYNC.md` | all 21 flag ids present with the documented defaults (730 = 35, 471 = 1140, 9667 / 33609 / 20988 = true) |

The same code space appears on WA Web: for 11 prop names known from the public WA Web prop table, the Android entry has the same code, type and default (e.g. 22797 JSON `{}`, 32276 string `info_card, list_card`, 26270 int 1209600, 35639 int -1, 12539 bool true, 25071 / 1133 / 23245 / 28357 / 27009 / 6939 bool false) (found for the Android side, inferred for "same prop"). Web-only ids (3042, 30590, 24037, 25322) have no Android default. 12 of the 16 Web group-level ids are the Android GROUP unit ids (3.2). Changed in 2.27.2.2 (found for Android): **32276** is now `info_card, list_card, choices, confirmation` (the research archive records the 2.26.49.6 default as `info_card, list_card, choices, confirmation, steps`, so `steps` was dropped; the 2.26.41.6 value in this report is carried as written); **26270 no longer exists** (no default, no Stable ID, no longer a GROUP id), as do 23397 and 26269; 22797, 35639, 12539, 25071, 1133, 23245, 28357, 27009, 6939 unchanged; the four Web-only ids still have no Android default. The "12 of 16" count was not recomputed (the Web snapshot was not refreshed; between 9 and 12 of them remain after the GROUP-set change: unknown which).

---

## 9. Naming and categories

| Topic | Finding |
|-------|---------|
| Names | no readable name table found in dex or assets (a search for two known legacy flag names matched only log strings); `id_name_mapping.json` is only a runtime file name in `C053409d` (2.27.2.2: still only a string in `X/08h`, found). The research archive joins the codes to the older 2.26.35.8 legacy name catalog: 10,753 of 24,599 codes (43.7%) get a name, 13,846 stay unnamed, 2,923 of the 13,676 catalog codes are no longer in the maps; those names are inferred for 2.27.2.2, not read from the build |
| Names in logs | a few log strings reuse names: `PQ_KEYS_UPLOAD_CODE` (21198), `abprop_override_not_allowed`; names from older builds or from WA Web are the only route to semantics |
| Categories | no category field. Structure comes from the unit type (SESSIONLESS 564, SESSIONBASED 20,781, GROUP 35) and the value type. 2.27.2.2: SESSIONLESS 671, SESSIONBASED 23,905, GROUP 33 |
| Most read | the most read literal ids: **20548** (bool true, 511 sites), **9970** (false, 312), **1107** (false, 151), **12267** (true, 147), **1600** (string `{"allowed_product_type":"none"}`, 146), **27008** (false, 104), **13989** (int 7, 87). Semantics unresolved. 2.27.2.2 (found, own register-tracking scan, constant-code accessor calls only): these counts are **not reproducible**; 20548 has 2 sites, 9970 5, 1107 7, 12267 5, 1600 2, 27008 11, and the highest count of any code is 29, so the 2.26.41.6 figures are method-dependent and should not be compared. Top codes in 2.27.2.2: **4746** (bool true, 29 sites), **12978** (false, 26), **18970** (false, 26), **22957** (false, 26), **22221** (false, 23), **36827** (false, 23), **13886** (false, 23), **6084** (false, 22); 112 codes have 10 or more sites. Names, where the legacy catalog has one, are inferred (4746 `USERNAME_CONTACT_DISPLAY`, 12978 `IS_EMPLOYEE_ACCOUNT`, 13886 `WAMO_IS_INTERNAL_TESTER`, 6084 `QPL_ENCRYPTED_RID_CONFIG`); 36827 has no legacy name |

---

## 10. Flag catalog by area (defaults found in `C08J`; use read from the other reports and re-checked here; 2.27.2.2: defaults and types of every flag below re-read in `X/07U`, unchanged unless marked)

### 10.1 Sync and MobileConfig infrastructure

| Flag | Type | Default | Controls |
|------|------|---------|----------|
| **23048** | bool | false | MobileConfig initialised (`A0F`; 2.27.2.2: field `A0H`) |
| **27668** | int | 0 | `AbstractC06100Cm.A0E`; > 0 activates MobileConfig (`A0E`; 2.27.2.2: field `A0F`) |
| **24896** | bool | false | MobileConfig is source of truth (inferred) |
| **25403** | bool | false | back to legacy source (inferred) |
| **22646** | bool | false | shadow comparison |
| **22647** | int | 10 | shadow-log sampling |
| **38895** | int | 0 | `== 1`: per-read MobileConfig cache |
| **26524**, **28443**, **30441**, **30556** | bool | false | MobileConfig factory options (`CbW`, `BMu`). 2.27.2.2: 26524, 28443, 30441 and 26640 are read in `X/07T.A19()` (also new reads there: ids 44597 and 44598); 28443 and 30441 also in `X/09A`; 30556 not re-located |
| **26525** | int | 600 | MobileConfig factory option (`CbW`), unit unresolved (2.27.2.2: read in `X/07T.A19()` and `X/09A`) |
| **26640** | bool | false | MobileConfig init parameter (`BN4`) |
| **35778** / **36185** | int | 0 | init phase / fetch-timing option (`C054709r.APn`, `C41251mA.A00`; 2.27.2.2: `X/0Bt.A0A` read in `X/09A`, `X/0Bt.A0G` read in `X/2Ha` and `X/1qK`) |
| **24317** | bool (SESSIONLESS) | false | pre-chatd reads use urgent exposure |
| **31830** | bool | false | per-source merge of exposure attribute 5029 |
| **16206** | bool | false | master gate of group props |
| **18205** | bool (GROUP) | false | per-group read in `GroupAbPropsManager` |
| **3664** / **6084** | bool | false | clear / set `encrypted_rid` |
| **21198** | bool | false | `PQ_KEYS_UPLOAD`: Kyber prekey upload; `true` to `false` deletes them |
| **42418** / **42419** | int | 0 | read in the `X/07T` constructor (`X/07U` only), meaning unknown (2.27.2.2) |
| **43759**, **42714**, **46642**, **46322** | bool | false (46322: true) | read in the `X/07T` constructor, meaning unknown (2.27.2.2) |

### 10.2 Ban and integrity (`WA_BAN_SYSTEM_DEEP_EN.md`)

11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 (bool false); 12840 (JSON `{"automation_bulk_messaging":{"max_dismiss_count":7,"max_display_days":7}}`); 20278 (JSON `{"max_messages": 10000, "farthest_time_days": 30}`); 31535 / 31536 (float 0.0).

### 10.3 Privacy token and cstoken (`WA_TCTOKEN_CSTOKEN.md`)

| Flag | Type | Default |
|------|------|---------|
| **996** / **997** | int | 604800 / 4 |
| **865** / **909** | int | 604800 / 4 |
| **4063** | int | 0 |
| **3802** / **22012** | int | 26 / 26 |
| **20605** / **14303** / **15491** | bool | false |
| **20606** | int | 2000 |
| **24915** / **24941** / **18639** / **25253** | bool | false |
| **26897** | int | 604800 |

### 10.4 Meta AI, username, USync

| Report | Flags (default) |
|--------|-----------------|
| `WA_META_AI.md` | **26189**, **27083**, **25119** (no reader), **37227**, **37852**, **37054**: bool false; **26190** JSON `""` |
| `WA_USERNAME.md` | **4745**, **20189**, **23817**, **21199**, **16033**, **8421**, **12402**, **28678**: bool false; **21995** JSON `{}`; **20494** 3, **20459** 35, **34347** 4, **34348** 6, **28127** 30, **29327** 60; **34350** string `^([0-9]{4}\|[A-Z0-9]{6})$` |
| `WA_USYNC.md` | **5751**, **5839**, **20798**, **29769**-**29771**, **9732**, **33432**, **14565**, **26739**, **31261**: bool false; **9667**, **33609**, **20988**: true; **730** 35, **471** 1140, **37780** 0 |

### 10.5 Group level (unit GROUP, 35 ids in 2.26.41.6; 33 in 2.27.2.2, list below is 2.26.41.6)

Bool false: 18205, 23245, 23246, 26013, 26269, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35211, 35772, 36156, 36504, 36505, 38082, 38083. Int: 26270 (1209600 s = 14 days), 27247 (0), 23397 / 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1). String: 33673 (`none`). Names for 26270, 23245, 23246, 26269, 30905, 30906, 28357, 28358, 27009, 27025, 35639, 35772 come from WA Web (group history and poll settings; inferred).

2.27.2.2 (found, defaults from `X/07U`, unit from `X/0E0` and `params_map_v4_u6.txt`): 33 ids. Bool false: 18205, 23245, 23246, 26013, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35772, 36156, 36504, 36505, 38082, 38083 (21). Int: 27247 (0), 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1), **46220 (1, new)**. String: 33673 (`none`). **35211** has a GROUP Stable ID and no default entry (Stable-ID-only bool). **Gone:** 26269 (bool), 26270 (int 1209600) and 23397 (int -1) have neither a default nor a Stable ID in 2.27.2.2. The WA Web names listed above for 26270 and 26269 therefore have no Android counterpart in this build.

---

## 11. Baileys (`baron-baileys-v2`, `src/Socket/chats.js`)

| Topic | Baileys | Android 2.26.41.6 (2.27.2.2: user request, response keys and refresh re-read, unchanged; the stanza token dictionary class is `X/1o7`) |
|-------|---------|-------------------|
| user request | `fetchABProps(protocol='1', hash, refreshId)`: `<props protocol hash? refresh_id?>` in `xmlns="abt"` | same shape; `hash` always present (empty when forced), `refresh_id` only with delta |
| group request | `{ group }` only | `group` + `hash` (smali array of 2) |
| response keys | `reduceBinaryNodeToDictionary(props, 'prop')`: dictionary `config_code` -> `config_value` | typed store; `config_expo_key`, `event_code` rows, `hash`, `refresh`, `refresh_id`, `delta_update` all used |
| lookup | by flag name (`abProps['stella_interop_enabled']`) | by numeric code only |
| legacy props | `fetchProps`: `xmlns="w"` `<props protocol="2" hash>` named props | no builder found; names appear only in the stanza token dictionary (`AbstractC40911lb`) |
| refresh | none (once per connection) | interval + version check + push |

| Symptom | Cause | Fix |
|---------|-------|-----|
| `abProps['<name>']` is `undefined` | the `abt` response carries only `config_code` | key by code; the code space is the one in section 8 |
| a key `undefined` appears in the dictionary | `event_code` / `sampling_weight` rows have no `config_code` | skip rows without `config_code` |
| stale values | no hash / refresh / `refresh_id` handling, no delta | store `hash`, `refresh`, `refresh_id`; send `hash` and `refresh_id` on the next request |
| bool read as truthy string | `config_value` is `"1"` / `"0"` | parse per type (`!= 0`) |

---

## 12. Error cases

| Symptom | Cause | Fix |
|---------|-------|-----|
| `ABPropsManager/onABPropError; unknown error code: N` | error outside 207 / 304 / 400-503 | none; counter not advanced |
| 3 failed fetches, no retry for a day | `fetch_attemp_count` reached 3, `last_refresh_time` = now | wait one interval or a login `abprops` version bump |
| `AbPropProtocolHelper/onReceiveABProps failed to parse response` (`C49828Lvo`; 2.27.2.2: `X/OYK`, the log is built from the strings `AbPropProtocolHelper/onReceiveABProps` and `failed to parse response`) | malformed `<props>` | exception rethrown, store untouched |
| `ABPropsManager/invalid format for config; configCode=N; value=V` | non-numeric int/float or invalid JSON | that prop is skipped |
| `IllegalArgumentException: Unknown BooleanField: N` | typed read of an id with no map default and no descriptor default | add default; `N` is a config code |
| MobileConfig read returns `false` / `0` / `""` | id has no Stable ID (`INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`; 2.27.2.2: string still in `X/07T`, `X/1gm`, `X/Okf`; no default-map id lacks a Stable ID any more, so only codes outside the maps can hit it) | read through the legacy path |
| `WAMCEvaluation/invalid json format; key=N` | JSON flag value not parseable on the MobileConfig path | empty `JSONObject` returned |
| `GroupAbPropsClient/malformedResponse ... noPropsChild` / `parseFailed` | group response without `<props>` or bad parse | no group value stored |
| `GroupAbProps/fetchSkip reason=cacheValid` / `disabled` | before `_nextRefreshTimeInSeconds` / flag 16206 off | none |
| `ABPreChatdProps/exception ... error add expo key` | corrupt `pref_expo_keys` JSON | key not added |

---

## 13. Key distinctions

| Do not confuse | Detail |
|----------------|--------|
| config code vs injection id | `A15(20548)` is a flag; `C05Z.A00(66)`, `C1XG.A0I(34166)`, `C00C.A02(61)` are dependency ids |
| config code vs IQ request type | `A0W(..., 220, 32000L)` (220 here, 299 in the privacy-token IQ) is a request-type int |
| config code vs WAM ids | 5504 is an event, 5029 and 4473 are WAM attributes, 1094 is an event code in the sampling rows |
| config code vs Stable ID | the code (<= 39140) indexes the table; the Stable ID is a 64-bit MobileConfig specifier |
| `abt` IQ vs `w` props vs DB `props` table | `abt` = numeric AB props; legacy `w` props = named server props; the SQL table `props` = local key-value store |
| user props vs group props | same id space, same maps; group values live in `groupAbProps`, keyed by group jid, unit GROUP |
| `ab_key` vs `config_expo_key` vs `hash` vs `refresh_id` | set key / per-prop experiment key / content hash / version |
| login `abprops` vs `<props refresh_id>` | server's current version vs the version stored from the last answer |
| MEX `MetaConfigFetchMutation` vs `abt` | MobileConfig blob vs legacy numeric props; both run when MobileConfig is active |
| production default vs debug default | only the production default is read |
| first-access pinning vs normal cache | pinned values survive syncs until process end |
| offline assignment vs online | offline experiments write the same store, then force a full online fetch |

---

## 14. Complete flow

```
[Server]            [Login]                 [C0D2 / C27646BzW]               [C08J reads]         [WAM]
   │ <success abprops=N props mc_ep_version>   │                                   │                 │
   ├──────────────────►│ N > last_version? or  │                                   │                 │
   │                   │ last_refresh+refresh<now                                  │                 │
   │                   ├──────────────────────►│ <iq xmlns=abt>                    │                 │
   │◄───────────────────────────────────────── │  <props protocol=1 hash [refresh_id]>             │
   │ <props ab_key hash refresh refresh_id [delta_update]>                          │                 │
   │   <prop config_code config_value config_expo_key/> ... <prop event_code sampling_weight/>      │
   ├──────────────────────────────────────────►│ typed store per id (bool/int/float/string/JSON)   │
   │                                           │ backup, hash, refresh, last_version, ab_key       │
   │                                           ├─ observers BhX ► write ► Bfk / C2K ──────────────►│
   │                                           │ A0s(): clear read cache                           │
   │                                           │                                   │                 │
   │ <ib><abprops/>  (force, empty hash) ─────►│                                   │                 │
   │                                           │                                   │                 │
   │                                      A15(id) / A0b(id) / A0j(id)...           │                 │
   │                                           │          cache ► prefs ► default map ► (descriptor)│
   │                                           │          MobileConfig path if A0E && A0b && !A0S   │
   │                                           │                                   ├ first read ────►│ 5504 exposure
   │                                           │                                   │ + 24 h resend   │ 5029, 4473
   │                                           │                                   │                 │
   │ MEX MetaConfigFetchMutation ◄─────────────┼── C41251mA (option 36185) ────────┤                 │
   │ xwa2_mobile_config_fetch {blob, ep_refresh_id, ab_key} ───► native MobileConfig, Stable IDs    │
   │                                           │                                   │                 │
   │ <iq xmlns=abt><props group hash> (group opened, flag 16206) ► groupAbProps ► A04(groupJid,id)   │
```

(2.27.2.2: the diagram's ids are the 2.26.41.6 ones, map in 15.2; the flow was re-read for the login trigger, the request, the response store, the push child, the coordinator option and the group fetch, and the shape holds. In the MEX step the root field is `xwa_wa_meta_config_fetch`, 3.3.)

---

## 15. Changes 2.26.41.6 to 2.27.2.2

Checked by smali / string / constant rg over the consumer apktool tree (`WA-APK-BETA/2.27.2.2/apktool-base`), table parsing of `X/07U`, `X/0E0` and `assets/params_map_v4_u*.txt`, and the research archive's 2.27.2.2 sweeps (`Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`, `override-mechanisms.md`). Business 2.27.2.2 has the same 24,599 codes, defaults and 24,609 Stable-ID entries (research archive, found). Nothing was tested live. No 2.26.41.6 tree is available here, so "was" values come from this report's own 2.26.41.6 text.

### 15.1 Facts that changed

| Item | 2.26.41.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Max flag id | 39140 | 47771 | found |
| Ids with a default | 21,424 | 24,599 (bool 19,404 / int 3,898 / string 929 / JSON 184 / float 184) | found |
| Bool defaults `true` | 1,237 | 1,614 | found |
| Stable-ID table | `long[39141]`, 21,380 entries | `long[47772]`, 24,609 entries | found |
| Default-only / Stable-ID-only ids | 70 / 26 | 0 / 10 | found |
| Unit split (SESSIONLESS / SESSIONBASED / GROUP) | 564 / 20,781 / 35 | 671 / 23,905 / 33 | found |
| `params_map_v4_u*` files | `u1`, `u2`, `u4`, `u6` | + `u12` (GUEST_ID, 11 entries); entry counts 684 / 23,988 / 79 / 33 | found |
| GROUP ids | incl. 23397, 26269, 26270 | those three gone; 46220 added; 35211 has no default | found |
| Android default of 32276 | `info_card, list_card` (this report) | `info_card, list_card, choices, confirmation` | found |
| Debug-default differing descriptors | 182 of 482 bool descriptors | 1,108 over all descriptor types (still never read) | found |
| `MetaConfigFetchMutation` root field | `xwa2_mobile_config_fetch` | `xwa_wa_meta_config_fetch` in `X/HB8` (doc_id unchanged); old string absent | found |
| MobileConfig fetch paths | `MetaConfigFetchMutation` only (this report) | + `GuestMetaConfigFetchMutation`, `MobileConfigFetchQuery` (`fetchErlangConfigs`), `MobileConfigConsistencyLoggingQuery`, QE-info fetch | found |
| Coordinator option 36185 | value 2 waits for offline resume | values 2, 3, 5 wait | found |
| Observer interface | 3 callbacks, 46 implementers | 4 callbacks, 76 implementers | found |
| `bugbash` deep link | `min_app_version`, `ready_to_test_time` | `min_versions` JSON; plain `whatsapp://bugbash` host | found |
| Most-read ids | 20548 (511 sites) | counts not reproducible; top count 29 | found |

### 15.2 Id map (consumer)

| Role | 2.26.41.6 | 2.27.2.2 |
|------|-----------|----------|
| Reader base / main store / pre-chatd / private | `C00D` / `C08J` / `C0D9` / `C0ER` | `X/07T` / `X/07U` (Business `X/07H`) / `X/0CI` / `X/0Dh` |
| Read options | `C00F` | `X/09y` |
| Descriptors bool / int / string / JSON / float | `C054909t` / `C055109v` / `C055009u` / `C055209w` / `C1OT` | `X/09d` / `X/09f` / `X/09e` / `X/09g` / `X/1Ek` |
| Sync manager, request, response | `C0D2`, `C27646BzW`, `C28894Cgv` | `X/0CC`, `X/NZx`, `X/OYK` |
| Fetch trigger, push handler | `RunnableC48591z1`, `C1S0` | `X/2Ha`, `X/18M` (Business `X/17x`) |
| Group manager, gate | `C41861nA`, `C502324k` | `X/21R`, `X/3x2` |
| Stable-ID table, MobileConfig factory | `C06510El`, `C053409d` | `X/0E0`, `X/08h` |
| MEX fetcher, coordinator | `CQN` + `C29448CqB`, `C41251mA` | `X/1qN` (+ `X/HB8`, `X/Ok0`), `X/1qK` |
| Exposure WAM event, exposure manager | `C44051qo`, `C42831om` | `X/28u`, `X/23P` |
| Observer interface, PQ observer | `C0NE`, `CY8` | `X/0Hj`, `X/EfM` |
| Offline-AB assignment, user-info map | not named in 7.1 | `X/Nta`, `X/NZZ` |

Not re-resolved: `C054709r`, `C34081Wt` / `C34091Wu`, `C06460Eg`, `C053809h` (partly: overrides are in `X/08h` / `X/095` / `X/091`), `BxP`, `C27952CBv`, `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `C44707Jfc` / `C43414Iwr` / `K49` (pre-chatd; request is `X/O52`), `HandlerThreadC12340b0` (login parse is `X/0fh`), `N3E` / `AbstractC24817AmY` (params-map loader; unit names are in `X/08h`, the asset path in `X/WIR`).

### 15.3 Unchanged on re-read (found)

Request shape (`protocol`, `hash`, `refresh_id`, type 220, 32,000 ms), response attribute names, 86,400 s default and 600,000 ms floor, error codes 207 / 304 / 400-503, `ab-props-backup` on hashed refresh, `ab_props:sys:*` keys, `abprops` push child (stanza tag `0xeb`), typed-store parsing, the first-access pinning options, the debug-default-is-dead-data result, doc_id **28207206725568030**, WAM event 5504 and attribute 4473, flags 3664 / 6084 / 16206 / 18205 / 24317 / 31830 / 21198, all ids cited in section 8 (defaults and types).

---

## 16. Unknowns

| Topic | Reason |
|-------|--------|
| Flag semantics | no names; semantics only where a call site or another report resolves them |
| Server-side assignment | targeting, rollout percentages, experiment definitions are not in the client |
| Parent stanza of the `abprops` push child | handler registered under message code 235 (2.27.2.2: stanza tag `0xeb` in `X/18M`); `ib` inferred |
| Link between login `abprops` and the version argument of the trigger | trigger takes an `Integer`; the login parse sets an `AtomicReference`; connection inferred |
| MobileConfig `mc_overrides.json` in release builds | table code exists and the read side consults it first (2.27.2.2, 7.2); no file is shipped and no Java writer exists; who could create it is unknown |
| `override-abprops` gate and apply path | `abprop_override_not_allowed` reason exists; no writer into a prop store found |
| `device_exp_id` derivation, `config_expo_key` format | not traced |
| Stable-ID bits 0-15, `u4` unit entries, `int1 >> 16` | meaning not resolved |
| Prefs `31165`, `32010`, flag `35778`, `36185` per-value meaning (2.27.2.2: values 1-5 branch in `X/2Ha` / `X/1qK`), constructor ids 42418 / 42419 / 43759 / 42714 / 46322 / 46642 | partly read (coordinator, `X/07T` constructor) |
| Behaviour of the 70 default-only ids under MobileConfig | typed lambda returns zero values (found); effect on features not traced. 2.27.2.2: moot, 0 default-only ids; the 10 Stable-ID-only ids have no default and were not traced |
| Delta semantics server-side | which props a delta carries |
| Whether the MetaConfigFetchMutation root field was renamed or the 2.26.41.6 name was wrong | `xwa2_mobile_config_fetch` is absent in 2.27.2.2; no older tree to compare |
| Purpose of `GuestMetaConfigFetchMutation`, `MetaConfigNameFetchMutation`, `PrivateABExpFetcher` universes, `ab_props:hash_v2` | strings and fields read, behaviour not traced |
| Actual traffic and live served values | static analysis only |
