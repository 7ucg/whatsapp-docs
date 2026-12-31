<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**Version:** 2.26.41.6 | **Datum:** 2026-10-17
**Umfang:** Meta-AI-Internals — JIDs, Routing, Proto-Felder, Hatch-Metadata-Requests, Response-Rendering, warum Baileys scheitert, Fix

---

## 1. Was Meta AI technisch ist

Meta AI ist ein Bot-Kontakt, adressiert über spezielle Bot-JIDs (Server `bot`), mit bot-spezifischen Proto-Feldern auf den normalen Message-Typen und einem separaten JSON-Request-Kanal ("Hatch Metadata"), der in einer `ProtocolMessage` transportiert wird. Alle Aussagen sind statische Analyse der dekompilierten APK. Tier: **found** = im Code gelesen, **inferred** = aus Code abgeleitet, **unknown** = nicht aufgelöst.

Namen in diesem Report, die in 2.26.26.4 obfuskiert waren (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`), wurden anhand stabiler Ankerpunkte neu aufgelöst; sie existieren in 2.26.41.6 nicht unter diesen Namen.

Hinweis 2.27.2.2: obfuskierte IDs sind erneut rotiert. Dieser Report behält seine 2.26.41.6-IDs; jede für 2.27.2.2 neu aufgelöste ID ist in 13.1 gelistet und inline markiert. Die Header-Version wird nicht angehoben: nicht gegen 2.27.2.2 neu geprüfte Abschnitte sind in 13.6 gelistet.

| Entität | Name in 2.26.41.6 | Rolle |
|--------|----------------|------|
| BotJid | `C24770wv` | JID-Klasse, Server `"bot"`, Typ 26, numerischer String 1-20 Zeichen, keine führende 0 |
| Bot-JID-Konstanten | `AbstractC34361Xw` | Hatch-/Fallback-/LID-Konstanten und -Sets |
| JID-Mapping | `AbstractC24760wu` | bot ↔ LID Mapping, Konvertierung des Outgoing-Ziels |
| Gating | `C39311it` | Feature-Flag-Gating pro JID (`A0E(Jid)`) |
| Hatch-Request-Manager | `HF1` (`HatchMetadataRequestManager`) | JSON-Requests, Pending-Map |
| Hatch-Proto-Builder | `Hf6` | baut `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | Proto `Message` |
| WebMessageInfo | `C30626DTu` | Proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | Proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | hält `botMetadata` |
| BotMetadata | `C30615DTj` | Bot-Metadaten pro Nachricht |
| Bot-Profil-Datensatz | `C199348dm` | Name, Beschreibung, Persona-ID-String, Thumb |

---

## 2. Meta-AI-JIDs

### 2.1 Im Code gefundene JIDs

| Konstante | Klasse | Rolle | Tier |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) via `AbstractC34361Xw.A00` | **Hatch**, primär. Default-Profil gebaut in `C223219iv` aus Flag-Payload **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) via `AbstractC34361Xw.A01` | Fallback. Gegated durch Flag 27083 (geändert in 2.27.2.2: kein Flag-Gate, `X/0wi.A0g` gibt dafür true zurück; siehe 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (Server `"lid"`) via `AbstractC34361Xw.A02` | LID-Gegenstück zu `…698` | found |
| `1807055946647696` | keine | Manus (Legacy in 2.26.26.4): **nicht vorhanden** in 2.26.41.6 (weiterhin kein Literal-Treffer in 2.27.2.2 `smali*`/`assets`) | found (abwesend) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), plus `A01` = `DeviceJid` Device 0 | Bot-Server-JID, genutzt als Session-/Device-Ziel für ein "Bot-Envelope" (CoEx-v2-Sync-Request-Handler `C53148Nnt` verschlüsselt den Sync-Payload an sein Primärgerät, Log `coexv2 attached bot envelope`), hinzugefügt zu Recipient-Device-Sets (`C12M`), und im Retry-Receipt-Handling (`C33020EaI`) als Bot-Sender behandelt. Keine Chat-Persona | found (Nutzung); Zweck darüber hinaus inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID des eingebauten Default-"Meta AI"-Profil-Datensatzes (`C9i5.A00`: Name `Meta AI`, Default-Intro-Text). Mitglied des Bot-JID-Tests `AbstractC24760wu.A07` zusammen mit der nächsten Zeile | found |
| `867051314767696555` | `AbstractC24760wu.A01` (Singleton-Set, `C24770wv`) | Zweites Mitglied des `A07`-Bot-JID-Tests (`A07(jid)` = `C24770wv` gleich `…135992` oder in diesem Set); `A07` fließt in `AbstractC199328dk.A00` ein (ein JID-Klassen-Prädikat). Weiterer Zweck nicht aufgelöst | found (Nutzung), Zweck unknown |
| `17015557208` | `AbstractC24760wu.A04` | Phone-User-String. `A04(jid)` ist wahr für die LID `165332417282214` oder für diesen Phone-User; genutzt mit `A03` (jede `C24770wv`-Bot-JID oder PN in den Bereichen 13135550000-13135559999 / 13165550000-13165550099) in `E76.A00` (Klasse 10 vs. 1) und im Eligibility-Prädikat `C736539v.ARO`. Liest sich als die PN-Identität von Meta AI; was diese beiden Consumer damit tun, ist nicht aufgelöst | found (Nutzung), Zweck unknown |

Sets in `AbstractC34361Xw`: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; Map `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: gleiche Form in `X/1w7`, `A05` hält die beiden User-Strings; die 2.27.2.2-IDs der übrigen JID-Zeilen stehen in 13.1, dazu eine neue JID `1273596044787272`, 13.2.)

JID-Typ: Der 2.26.26.4-Report listete alle vier als `@s.whatsapp.net`. In 2.26.41.6 sind die Bot-JIDs `C24770wv` mit `getServer() = "bot"`; das Group-/LID-Pendant ist `C14080dr` mit Server `"lid"`. Nicht `s.whatsapp.net` (found).

Telefonnummer-zu-Bot-FBID-Tabelle: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, ca. 200 Einträge, z. B. `13135550002 → 867051314767696`). Genutzt von `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 Routing-Konvertierung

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

Found: Bot-JID `…698` ↔ LID `165332417282214`; Telefonnummer-Bot-Kontakte mappen auf Bot-JIDs. Die Methode behauptet "needs FBID migration" (found).

### 2.3 Das `$1`-Suffix: geändert

Der 2.26.26.4-Report platzierte `$1` auf der Routing-JID ("Wire-Format", `C1A2.A00()/A01()`). In 2.26.41.6 nicht gefunden:
- Keine Routing-Funktion hängt `$1` an eine JID. Die Konvertierung in 2.2 erzeugt reine Bot-JIDs.
- `$1` wird an den Persona-ID-String im Bot-Profil-Datensatz angehängt: `C24121Ab2` macht `personaIdString = botFbid + "$1"`; `C223219iv` hardcodet `"1807055946647697$1"` für das Hatch-Default-Profil (found).
- Dieser String (`C199348dm.A0A`) ist das, was `C33473Ehf.A0G` in `BotMetadata.personaId` schreibt (found).

`$1` gehört also zur Persona-ID, nicht zur Ziel-JID.

### 2.4 isMetaAI-Erkennung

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

Der Manus-Zweig (Flag 25119) ist weg. Bedeutung von `BRD()` und des Capability-Lookups (`C09L.A04`) nicht aufgelöst (unknown).

Geändert in 2.27.2.2 (found): das Gate pro JID ist `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (Capability-String `ai_hatch_integration_enabled` zuerst geprüft, dann Prop **26189** = `0x664d`, wie zuvor). Fallback `…698` und die LID `165332417282214` → `true` ohne Flag- oder Capability-Lookup; die Bedingung `ai_maiba_wass_migration_receiving_enabled` / 27083 aus 2.26.41.6 steht nicht in dieser Methode. `ai_maiba_wass_migration_receiving_enabled` wird unbedingt zur Feature-String-Liste hinzugefügt (`X/Pef`).

---

## 3. Feature-Flags

| Flag-ID | Nutzung in 2.26.41.6 | Tier |
|---------|------------------|------|
| **25119** | Erscheint nur in Flag-Tabellen (`C06510El`, Default `false` in `C08J`). Kein Reader gefunden. Alter Name `ai_bot_integration_enabled` als String nicht gefunden (2.27.2.2: weiterhin nur in Tabellen, kein String-Treffer) | found |
| **26189** | Hatch-Gate in `C39311it.A02()`. Default `false` (`C08J`) (2.27.2.2: Gate ist `X/0wi.A07()`, dieselbe Prop `0x664d`) | found |
| **27083** | Fallback-/LID-Gate in `C39311it.A0E()`. Default `false` (geändert in 2.27.2.2: nur in Tabellen, kein Reader; das Gate nutzt es nicht mehr, siehe 2.4) | found |
| **26190** | JSON-Konfig (`name`, `description`, `profile_thumb`) für das Default-Hatch-Profil, gelesen in `C223219iv` (2.27.2.2: gelesen in `X/389`, das auch `1807055946647697$1` hardcodet) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. Wenn wahr, wird Capability `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) gegenüber Hatch angekündigt (siehe 5); `A05` gated auch Connector-Telemetrie/UI (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: Name `ai_hatch_connectors_enabled`, Gate `X/0wi.A0E()`, siehe 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. Kündigt `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) an; gated auch Connector-Verfügbarkeit (`AbstractC26695Bhv`) (2.27.2.2: Name `ai_hatch_secure_credentials_enabled`, Gate `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. Kündigt `HATCH_ARTIFACT_CARD_ENABLED` (79) an; auch gelesen von `HatchSpacesSync` und `C7WL` (2.27.2.2: Name `ai_hatch_space_enabled`, Gate `X/0wi.A0a()`) | found |

Strings `ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` sind keine Flag-Namen. Sie sind Einträge einer Feature-String-Liste, aufgebaut aus den Flags 26189 / 27083 in `C25056AqU` (neben `username_supported`, `post_status_in_companion`, ...); `ai_fbid_migration_receiving_enabled` wird unbedingt hinzugefügt. Empfänger und Zweck der Liste nicht verifiziert.

---

## 4. Proto-Felder

### 4.1 Message (`C30628DTw`) Top-Level

| Feld | Nummer | Typ | Nutzung |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (einzelnes Feld `message` = 1) | Outgoing Message, gewrappt für den Bot; gesetzt in `F2K`, `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | Bot-Task |
| `botForwardedMessage` | **104** | `BD2` | Wrappt eine Message, die `richResponseMessage` enthält; gesetzt in `F3E` |
| `richResponseMessage` | **97** | `DSY` | AI-Response. Felder: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: Klasse `C7wZ`, gleiche Nummer 97; `contextInfo` **4** ist ebenfalls deklariert, und `field1` = Enum `AIRichResponseMessageType`, Werte nicht wiederhergestellt) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Vorhanden |
| `botGroupParticipantMessage` | **137** | `BD2` | Vorhanden |
| `messageContextInfo` | **35** | `C30624DTs` | Trägt `botMetadata` |
| `protocolMessage` | **12** | `BD3` | Trägt `aiMetadataOperation` (31) |

Feld **77** ist `commentMessage`, nicht `richResponseMessage` (der 2.26.26.4-Report hatte 77; für diesen Build falsch, konsistent mit der separaten richResponseMessage-Recherche: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 und `ProtocolMessage.aiMetadataOperation` 31 im 2.27.2.2-Proto erneut gelesen; `botInvokeMessage` usw. sind `FutureProofMessage` (einzelnes Feld `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), nicht ContextInfo

Der 2.26.26.4-Report listete diese als ContextInfo-Felder. In 2.26.41.6 sitzen sie auf `WebMessageInfo`:

| Feld | Nummer | Typ | Nutzung |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | Gesetzt in `C34385EwW` aus `C0DZ.A09(userJid)` (Primärgerät-User des Invokers) |
| `isSupportAiMessage` | **70** | bool | Gesetzt in `C34378EwP.C57`, wenn die Message das Flag-Bit `268435456` hat und eine Prüfung besteht; zurückgelesen in `C59`. Zusammen mit `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | repeated message | Zitate |
| `botTargetId` | **73** | string | Kein Writer im Client: `botTargetId_` erscheint nur als Konstruktor-Default und in der Schema-Tabelle von `C30626DTu`, nirgends sonst zugewiesen (Full-Source-Grep) |
| `agentId` | **47** | string | Vorhanden, nicht analysiert |

2.27.2.2: dieselben Nummern und Typen sitzen im 2.27.2.2-Proto auf `DAr` (`WebMessageInfo`: `key` 1, `message` 2); `agentId` 47 und `is1PBizBotMessage` 56 sind ebenfalls dort (found). Ob und wie diese WebMessageInfo-Felder auf dem Wire erscheinen, ist nicht verifiziert (unknown). "`true` für alle Meta-AI-Nachrichten" ist nicht belegt: es wird pro Message-Flag gesetzt, nicht unbedingt.

### 4.3 MessageContextInfo (`C30624DTs`)

| Feld | Nummer | Typ |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Feld | Nummer | Typ | Nutzung |
|-------|--------|------|-----|
| `personaId` | **2** | string | Aus dem Bot-Profil-Datensatz (`C199348dm.A0A`), z. B. `1807055946647697$1`. Kein festes `"meta_ai"` |
| `pluginMetadata` | **3** | `DTL` | Plugin-Konfig |
| `invokerJid` | **5** | string | Invoker |
| `aiConversationContext` | **20** | bytes | Konversationszustand |
| `botResponseId` | **26** | string | Response-ID |

Weitere vorhandene Felder (Namen aus `*_FIELD_NUMBER`, Typen nicht gelesen): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Nach dieser Liste hinzugekommen (2.27.2.2-Proto, `C0257DAw`, found): `interjectionMetadata` 45 (schon in 2.26.49.6; erste Version nicht geprüft), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (Enum `DdE`, Werte nicht wiederhergestellt). 46-48 sind neu seit 2.26.49.6; der Business-Build hat dieselben drei erhalten. Bedeutung von `streamPhase` und Server-Verhalten von `morePartsExpected` sind unknown; ein Bezug zu gestreamten Rich Responses ist nur aus den Namen inferred. Felder 2, 3, 5, 20, 26 behalten in 2.27.2.2 Nummern und Typen.

`personaId` wird in `C33473Ehf.A0G` befüllt; die Methode kehrt früh zurück, wenn das Profil keinen Persona-String hat.

### 4.5 PluginMetadata (`DTL`)

| Feld | Nummer | Typ | Wert |
|-------|--------|------|-------|
| `provider` | **1** | int32 | Provider-ID |
| `pluginType` | **2** | enum `C4E0` | Siehe unten |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

Geändert in 2.27.2.2 (found, Smali `X/D9x`, Enums `X/Dbp`, `X/2AW`): Feld 2 `pluginType` (und `parentPluginType` 11) verifiziert gegen ein Enum mit nur `REELS` = 1 und `SEARCH` = 2; Feld 1 `provider` ist das Enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}, kein freies int32. Die Message hat außerdem `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9. Die 18-Werte-Liste unten gilt daher nicht für `pluginType`: die Verknüpfung dieser Liste mit diesem Feld entfällt (die Research archive führt diese Namen auf ein anderes Enum zurück). Beibehalten als 2.26.41.6-Lesart:

`C4E0`-Konstanten (Wert = Konstruktor-Ordinal; Gleichheit mit Proto-Nummer ist inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. Die alten Werte 8/9/15 sind unverändert; das Enum ist größer. (Überholt durch den 2.27.2.2-Absatz oben.)

### 4.6 Action-Oneof (`C61331Rfl`, Case-Enum `EnumC61601RkN`)

| Nummer | Case | Tier |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

Dies ist ein Oneof von Action-Feldern, kein reines Value-Enum. Wo es eingebettet ist, wurde nicht nachverfolgt (unknown). 2.27.2.2: die vier Namen sind weiterhin vorhanden (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` in `X/Xvt` und `X/Y9C`, `ACTION_NOT_SET` in `X/Y9C`); Nummern nicht erneut gelesen.

### 4.7 AI-Metadata-Operation (Hatch-Carrier)

| Message | Feld | Nummer | Typ |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

Geänderte Form in 2.27.2.2 (found, Proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` ist jetzt ein Oneof `operation` { `C7wA` = 1 }, `C7wA` ein Oneof `event` { `C8G6` (Enum-Typ) = 1, `C7w4` = 2 }; der 2.26.41.6-Name `serverEvent` ist nicht wiederhergestellt (der Extractor zeigt `operation__1`/`event__1`/`event__2`).

---

## 5. Request-Protokoll (Hatch Metadata)

Requests werden von `HF1` (`HatchMetadataRequestManager`) gebaut, Coroutine-Klasse `HatchMetadataRequestManager$sendRequest$2`. Das JSON-Envelope unterscheidet sich von 2.26.26.4: `method` und `params` liegen jetzt verschachtelt unter `payload`. 2.27.2.2: der Manager ist das nicht obfuskierte `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` (smali_classes12); die Envelope-Literale `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` sind erneut bestätigt (Builder `X/O4A`).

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

`params` und `accepts_encoding` sind optional (found). Die Request-ID steht nicht im JSON; sie ist `BB2.requestId` (ein Zufallsstring aus `C20F.A0x()`).

Send-Pfad (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Pending Requests: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) und `HF1.A03` (requestId → `GuR`). Beide werden in `finally` gelöscht (geändert in 2.27.2.2: zwei `ConcurrentHashMap`s `A03` (→ `X/NQx` Zustand pro Request) und `A04` (→ `X/0P3` Pending-Eintrag) existieren weiterhin, aber der Abschluss setzt das `NQx`-Flag und entfernt nur aus `A04`; kein `remove` auf `A03` gefunden, Entfernung anderswo unbekannt). Der 2.26.26.4-Report nannte nur eine Map `A02`.
- Timeout: gibt `GDB.A00` zurück und loggt `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: dieser Log-String steht in `X/OvH`).
- Die Integer-Konstante `138`, übergeben an `C37393GKy`, ist nicht aufgelöst (unknown).
- Carrier ist `ProtocolMessage.aiMetadataOperation` (Feld 31), keine normale Chat-Message (geändert).
- Das Package `com.whatsapp.bot.infra.message.aimetadata` enthält `Ideas*Wire`-/`Idea*Wire`-Klassen (found). Ihr Bezug zu den Methodennamen ist nur inferred; Methodennamen wurden nicht vollständig enumeriert.
- Die Receive-Seite, die `A04` abschließt, wurde nicht nachverfolgt. Das Matchen einer Response zur `requestId` ist aus der `A04`-Map und `BB2.requestId` inferred. 2.27.2.2 ergänzt die Decode-Seite (found, `X/OXp`): Message-Typ `res` mit `status`, `method`, `error`, `error_code`, und Typ `event` mit `name`, `ts_ms`, `seq`; ein Payload über 60000 Bytes wird verworfen (Log `payload over 60000 bytes; dropping`). Event-Namen (Enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. Ob das 60000-Byte-Limit und `gzip` in 2.27.2.2 neu sind, ist unknown (kein Vergleich mit 2.26.41.6).

**Behauptung "kein eigener XMPP-Namespace":** keine `w:ai`-/`wa:ai`-Behandlung im nachverfolgten Pfad gesehen; auf Abwesenheit basierend, nicht erschöpfend reverifiziert.

**Capability-Ankündigung (found, `C33284Eea`; 2.27.2.2: Builder `X/DCv.CeM`, Enum `X/2Aa`, siehe 13.3):** Wenn das Ziel die Hatch-JID `…697` ist (`AbstractC34361Xw.A00`) und ein Gate passiert, baut der Client `DPJ` (einzelnes repeated Enum-Feld `capabilities` = 1, Werte `EnumC32144E2q`) und `C33473Ehf.A06` speichert es in `BotMetadata.capabilityMetadata` (13) der Outgoing-Message, zusammen mit `BotMetadata.timezone` (8) = der Device-`TimeZone`-ID. Von Gates hinzugefügte Capabilities:

| Gate | Capability (Enum-Nummer) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| Flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| Flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| Flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

Die Zahlen sind das zweite Konstruktor-Argument des Enums; dass sie Proto-Nummern entsprechen, ist inferred (alle sechs Nummern in 2.27.2.2 `X/2Aa` erneut gelesen: 72, 76, 77, 78, 79, 81, unverändert). Das Enum listet außerdem Rich-Response-Capabilities (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**Request-Beispiele (found, `params`-Keys an den Call-Sites gelesen; Ziel ist die Hatch-JID `…697`, sofern die Call-Site nicht die Konversations-JID nutzt):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (geändert in 2.27.2.2: Literal `ideas.detail` nicht gefunden; Idea-Cards werden über `HatchIdeasApiImpl`/`HatchIdeasVmClient` mit `GET /api/idea-cards?iconPalette=color` und `/api/idea-cards/<id>` geholt; ob dieser VM-Transport über den Hatch-Metadata-Kanal läuft, ist unknown) |
| `ideas.execute` | gebaut in `HatchIdeasManager$execute$job$1` (Keys nicht gelesen); `onPart`-Callback angehängt (2.27.2.2: Literal in `X/QzQ`, Keys `selectedItems`, `ideaCardId`, `locale` in derselben Klasse; Rolle der einzelnen nicht nachverfolgt) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire` zu JSON serialisiert; `onPart`-Callback angehängt (geändert in 2.27.2.2: kein Literal `ideas.complete_all` und kein String `IdeasCompleteAllParamsWire` gefunden) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` nur wenn nicht leer) (2.27.2.2: `HatchApprovalDecider$decide$1` schreibt zusätzlich `credential_id`; wann es geschrieben wird, ist nicht nachverfolgt) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

Form der Bytes in `BB2.data` (found shape, Beispielwerte):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding` wird nur geschrieben, wenn das `acceptsGzipResponse` des Callers wahr ist; `params` nur, wenn nicht null. Der `onPart`-Callback wird in `A03` nur registriert, wenn der Caller einen übergibt.

**Chat-Message an den Bot (found Teile):**
- Die Outgoing-`Message` wird in `Message.botInvokeMessage` neu gewrappt (`F2K`, `C33284Eea`), der Wrapper `BD2` hält die Message in Feld 1. In `F2K` wird das Wrapping übersprungen (Message wird direkt gesetzt), wenn `C13S.A00()` falsch ist, `A10` der Message falsch ist, oder Flag **10646** an ist (found). 2.27.2.2: derselbe Dreifach-Test steht in `X/Emr` (`X/18n.A00()`, Message-Flag `A11`, Prop `0x2996` = 10646 muss aus sein) direkt vor dem Setzen von `botInvokeMessage_`.
- `BotMetadata` wird von `C33473Ehf.A0E` / `A0G` gebaut. `A0G` schlägt den Profil-Datensatz für die Ziel-Bot-JID nach (`C199358dn.A06(userJid)`, Persona-String `C199348dm.A0A`); ist dieser String leer, kehrt die Methode zurück, ohne Bot-Metadata zu schreiben, ansonsten setzt sie `personaId` (2) und, falls vorhanden, `suggestedPromptMetadata` (4) und weitere Submessages. Der Persona-String wird gespeichert, wenn der Profil-Datensatz angelegt wird (`C24121Ab2` baut `<id>$1`; `C223219iv` hardcodet `1807055946647697$1` für Hatch; 2.27.2.2: das hardcodete `1807055946647697$1` steht in `X/389`, der Builder `C24121Ab2` wurde nicht neu aufgelöst). Ob `messageContextInfo` auf der äußeren `Message` oder der Message innerhalb von `botInvokeMessage` landet, wurde nicht aufgelöst.
- `botMessageInvokerJid` / `isSupportAiMessage` werden auf `WebMessageInfo` von D36-Hooks gesetzt (`C34385EwW`, `C34378EwP`).

---

## 6. Response-Protokoll

### 6.1 Transport

Nicht reverifiziert wie in 2.26.26.4 behauptet ("normale Nachrichten mit `hatchMetadataSync`-Bytes", Klasse `Azz`). Found: `hatchMetadataSync` liegt in `C25754B9o` innerhalb von `ProtocolMessage.aiMetadataOperation`. Hatch-Responses treffen vermutlich auf demselben Weg ein und matchen per `requestId` (inferred). Hatch-Requests sind Methodenaufrufe; dass sie der Pfad für normale Chat-Antworten sind, ist nicht gezeigt.

### 6.2 Streaming/Chunks: nicht wie beschrieben unterstützt

Die 2.26.26.4-Tabelle (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) als ein einziger Meta-AI-Streaming-Mechanismus wird in 2.26.41.6 nicht unterstützt:

| Feld | Wo es in 2.26.41.6 liegt |
|-------|--------------------------|
| `chunkOrder` | `C25834BCt` Feld **7** (History-Sync-Notification, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) und `C25838BCy` Feld **5** (History Sync) |
| `isLastChunk` | `C55285Ou6` Feld **8** (Message mit `attestationBundles`, `teeModelConfig`, `violationSignal`; TEE-bezogen) |
| `streamingSidecar` | Feld **18** auf Bild-/Video-/Audio-Messages (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | nicht als Proto-Felder gefunden |

Re-Check 2.27.2.2 (found): `chunkOrder` weiterhin nur auf `HistorySyncNotification` (7) und einem History-Sync-Payload (`DAY`, 5); `isLastChunk` nur auf `C0479PYe` (8); `streamingSidecar` 18 auf Media-Messages; `clientStreaming`/`serverStreaming` stehen in keiner 2.27.2.2-Proto-Message (Smali: nur `DescriptorProtos$MethodDescriptorProto`). Die neuen `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) sind die einzigen Response-Part-Felder in der Nähe dieses Themas; ihre Semantik ist unknown (siehe 4.4).

Keine Chunk-Reassemblierung von Meta-AI-Antworten gefunden. Was für Hatch existiert: `GuR(method, onPart)` — ein `onPart`-Callback pro Request (found); dass er Teilergebnisse trägt, ist aus dem Namen inferred.

### 6.3 Rich Response (Feld 97)

`richResponseMessage` (`DSY`) = Feld **97** auf `Message`. Rendering-Klassen existieren: `AiRichResponseFooterView` und `UnifiedResponseActionHandlerFactory` (Package `com.whatsapp.conversationrow.botrichresponse`) (found). Zitate: `WebMessageInfo.supportAiCitations` (72). Content-Typen (Bilder, Tabellen, Code) hier nicht reverifiziert; siehe separate richResponseMessage-Recherche.

### 6.4 Typing-Indikator

Outgoing (found, `C199098dN.A01`, Log `HandleMeComposing/handleComposing`): Standard-XMPP-Chatstate, kein eigener Namespace im gelesenen Code.
- Normalfall (kein erwähnter Bot, oder eine auf das Default aufgelöste Bot-JID): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Bot im Chat erwähnt: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- Gesendet über `C10140Tq.A0X` mit IQ-Typ-Int 4. (2.27.2.2: `X/Ar4` / `X/Ar5` tragen die `HandleMeComposing/...`-Log-Strings und die Literale `chatstate`, `composing`, `paused`, `to`, `media` mit den Werten `audio` und `sticker`, sowie `bot` mit Attribut `jid`; der Media-Wert `sticker` steht nicht in der 2.26.41.6-Beschreibung. Der Incoming-Handler `C40511kx` wurde nicht neu aufgelöst.)

Incoming (found, Stanza-Handler `C40511kx`): ein `<chatstate>` mit `composing`-Child (optional `media`) ruft den generischen Composing-Callback mit `from`/`participant` auf; `paused` ruft den Paused-Callback. Kein bot-spezifischer Zweig in diesem Handler gefunden, ein `composing` von einer Bot-JID läuft also über denselben Pfad wie bei jedem Kontakt (inferred; eine serverseitige Bot-Typing-Stanza wurde nicht beobachtet). `BotMetadata.progressIndicatorMetadata` (12) und die Capability `PROGRESS_INDICATOR` existieren als separater In-Message-Progress-Mechanismus (nur Namen, nicht nachverfolgt).

### 6.5 Bot-Profil-Sync

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) plant `BotProfileForChatListWorker` in `A03()`: ein WorkManager-Request, getaggt `BotProfileSyncManager`, mit `setBackoffCriteria(policy, 1, MINUTES)` und einem Constraint (Typ-Wert nicht aufgelöst). Die 1 Minute ist ein Retry-**Backoff**, keine Periode (2.27.2.2: der Builder-Aufruf mit `MINUTES` und `1` und der Tag `BotProfileSyncManager` stehen in `BotProfileSyncManagerImpl`; die Builder-Methode ist obfuskiert, "Backoff" ist also aus der Aufrufform gelesen, inferred). 2.27.2.2: `BotProfileForChatListWorker` überspringt einen Bot, dessen gecachtes Profil jünger als `0x5265c00` ms (24 h; Log `bot profile is fresh`) ist (found). Das "etwa alle 1 Minute" aus 2.26.26.4 ist nicht belegt (geändert). `A02(groupJid, userJid)` fordert ein einzelnes Profil an (`requestBotProfileResult`). Kein Teil des normalen Roster-Syncs (unverändert).

Profil-Datensatz `C199348dm`: Bot-Typ (`C1XY`), JID, Anzeigename (`A09`), Beschreibung (`A07`), Persona-String (`A0A`), Thumbs, Timestamp.

### 6.6 Bot-Typ-Strings

`C718732k.A00(String)` mapt: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; alles andere wird `AnonymousClass399(str)`. Das sind Bot-Typ-Labels (auch für UI-Filter genutzt), keine Werte von `BotMetadata.personaId` (found). 2.27.2.2: der Mapper (`X/3Kf`) listet außerdem `group_muse`, `warp` und `caravan`; ob sie in 2.26.41.6 existierten, ist nicht geprüft (die Liste oben wurde dort gelesen).

---

## 7. Storage

- `MetaAiMemoryStore`: keine Klasse dieses Namens in 2.26.41.6. Das Äquivalent gefunden ist eine Tabelle `meta_ai_memory`, angelegt von Schema-Klasse `C23621AHm` (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, Index `meta_ai_memory_memory_content_index` auf `memory_content`. Welche Datenbankdatei sie hält, ist nicht aufgelöst. (2.27.2.2: gleiche Tabelle, Spalten und Index, Schema-Klasse jetzt `X/CNw`; die Voice-Call-Disclosure-Pref `meta_ai_memory_disclosure_seen` steht in `X/EXG`; `MemoryDeprecatedActivity` weiterhin vorhanden.) Verwandt (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; der Name sagt deprecated), SharedPrefs `meta_ai_memory_disclosure_seen` (Voice-Call-Design-Screen, `C29434Cpx`), Capability-Enums `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), und `BotMetadata.memoryMetadata` (15).
- SharedPrefs-Key `"meta_ai_forward_disclosure_seen"`: vorhanden, boolean, gelesen in `C230589xr.A03` für `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: Key vorhanden in `X/4sj` und im Bottom Sheet (Package jetzt `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: vorhanden unter `com.whatsapp.metaai.incognito.infra` (found; in 2.27.2.2 weiterhin vorhanden).
- Separate Speicherung von Meta-AI-Chats außerhalb von `msgstore.db` (2.26.26.4, nicht reverifiziert): keine Chat-Store-Klasse gefunden; `meta_ai_memory` hält nur Memory-Fakten, die Behauptung ist also weder belegt noch widerlegt.

### 7.1 Private Search als Bot-Chat-Thread-Art (neu in 2.26.45.10, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` und das Literal `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) sind alle weiterhin vorhanden. `PsiSearchManager` ist in 2.27.2.2 kein Dateiname (es war eine obfuskierte ID, `LX/JjA`, nicht neu aufgelöst).

Neue Klassen (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Klasse | Rolle |
|-------|------|
| `PrivateSearchSessionManager` | Verfolgt den einzigen aktiven/jüngsten Private-Search-Thread; verweigert das Fortsetzen eines Threads, der von einer neueren Suche abgelöst wurde |
| `PrivateSearchThreadsManager` | Erzeugt einen Bot-Thread der Art `PRIVATE_SEARCH`; erweitert `LX/1gu`, dieselbe `BotThreadsManager`-Basis, die `IncognitoAiThreadsManager` (oben) bereits nutzt |
| `PsiSearchManager` (obfuskiert `LX/JjA`) | Besitzt den Query-Send-/Follow-up-("Echo")-Flow |
| `PsiSearchDialogFragment` | Dialog-UI; ein `"kind"`-Argument `"TURN_ON_PRIVATE_PROCESSING"` zeigt das Private-Processing-Opt-in-Gate inline an |
| `PsiSearchUnifiedResponseRenderer` | Rendert die Antwort des Bots |

Private Search ist als eine weitere **Bot-Chat-Thread-Art** implementiert, kein neues Netzwerk-Primitiv. `PrivateSearchThreadsManager` ruft den gemeinsamen Bot-Thread-Konstruktor `LX/1gv;->A00(LX/2p4, ...)` mit einem 5-wertigen Enum `LX/2p4` auf: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (geändert in 2.27.2.2: das Enum ist `X/4Ra` und hat einen sechsten Wert `WARP_STANDALONE_CHAT`; die ersten fünf behalten ihre Ordinale). `PsiSearchManager` validiert die Art eines Threads vor dem Senden erneut gegen diesen Discriminator und lehnt eine leere Query oder einen Nicht-`PRIVATE_SEARCH`-Thread ab.

**Query-Send-Pfad (found).** `PsiSearchManager.onEchoSelected` baut die Outgoing-Message über dieselbe generische Message-Erzeugungs-Utility, die auch andere Chat-Sends nutzen, `LX/D1D;->A05(...)`, und schickt das Ergebnis dann über die normale Outgoing-Message-Queue (`LX/JjA;->A0H:LX/0JB;->D2A`) ab. Kein GraphQL-/MEX-/IQ-Aufruf erscheint irgendwo in diesem Pfad — es ist derselbe `botInvokeMessage`-Wrapping-zur-Bot-JID-Mechanismus (Feld 67), dokumentiert in §11 ("Chat-Message an den Bot"), hier wortgleich wiederverwendet und nicht neu abgeleitet.

**Was native bleibt (Querverweis).** Die PSI/TEE-Retrieval-Pipeline, die die Query tatsächlich beantwortet — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (`wa_search`-Client-Tool), `IplsdHandshakeExecutor`, abgestützt auf natives `libpsi.so`/`libxplat_psi.so` — ist gegenüber 2.26.41.6 unverändert; nichts davon wird von den fünf obigen Klassen berührt, die nur die Outgoing-Message bauen und die Antwort rendern. Die native `libpsi.so`/`libxplat_psi.so`-Oberfläche selbst wird unten (§7.1a) neu abgeleitet, nicht an die Research archive delegiert.

#### 7.1a Native PSI-Library-Oberfläche (libpsi.so / libxplat_psi.so Querverweis, 2.26.36.1, found)

**Begriffsklärung.** `PSI` ist hier **nicht** kryptografische *Private Set Intersection*. Die demanglten C++-Symbole lösen zu `meta::gen_ai::psi::PSI` auf — ein **On-Device Semantic Message Index**: ein Embedding-Modell plus ein separates Ranker-Modell (beide laufen via ExecuTorch), das die eigenen Nachrichten des Nutzers lokal indiziert und abruft/rankt. Das ist die RAG-artige, On-Device-Retrieval-Schicht hinter Meta-AI-over-your-chats / Private Search (§7.1 oben). `psi` ist als *Personal/Private Semantic Index* zu lesen, nicht als Set Intersection.

**`libxplat_psi.so` (found, API-vollständig aus demanglten Symbolen).** 28 exportierte Methoden, alle auf Klasse `meta::gen_ai::psi::PSI`:

| Gruppe | Methoden |
|-------|---------|
| Konstruktion/Konfig | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Embeddings | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Index | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Retrieval/Rank | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Modell-Metadaten | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (die On-Device-ML-Runtime), plus `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2` ist nebenläufigkeitsgesichert (String: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** Ein dünner JNI-Wrapper, 101.576 Bytes, exportiert nur `JNI_OnLoad`. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; exportiert dieselbe `meta::gen_ai::psi::PSI::*`-Oberfläche wie oben erneut und leitet jeden Aufruf an `libxplat_psi.so` weiter. Das ist der native Einstiegspunkt, den die Java-/Kotlin-Schicht `TeeClientToolOrchestrator`/`PsiSearchToolHandler` aufruft.

**Update 2.27.2.2 (found, Research archive `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` ist 80.512 B (die 101.576 B oben gehören zum 2.26.36.1-Extrakt; 80.168 B in 2.26.49.6), weiterhin ein Export `JNI_OnLoad`, dieselben 4 NEEDED, dieselben Imports: nur Rebuild. `libxplat_psi.so` ist 189.320 B, weiterhin 28 Exports; NEEDED sind 7 Einträge (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; die Liste mit 4 oben ist der 2.26.36.1-Stand). Kleine Änderung: ein Latin-Diakritika-Folding-Helper speist eine BERT-artige WordPiece-Vokabular-Prüfung (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (Zweck inferred). Java-Loader `com/meta/genai/psi/PSI` lädt `libpsi`; `X/0EB` lädt `libxplat_psi`.

**Beleglage.** `nm -C`/`readelf`-statische Analyse beider `.so`-Dateien, 2.26.36.1-Extrakt (gitignorte Binärdatei) — API/Zweck ist **found** aus demanglten Symbolen + Strings; nichts Runtime-getestet.

**Unbekannt.** Das On-Disk-Indexformat, der ANN-/Retrieval-Algorithmus und die Embedding-/Ranker-Modellarchitekturen sind **unknown** — das Modell ist ein heruntergeladenes Asset, und Funktionskörper wurden nicht dekompiliert (die demanglte API ist der Umfang der Dokumentation). Keine Runtime-Instrumentierung (Frida oder sonst) einer der beiden `.so`-Dateien existiert; nichts von der obigen API ist `tested`, nur `found`.

**Reachability-Verdikt: erreichbares Senden, unerreichbarer Wert.** Das Search-Initiation-Send ist für einen Drittanbieter-Client genauso erreichbar wie der Meta-AI-Chat bereits ist (§8, §11) — nichts Neues zu überwinden. Nicht erreichbar ist der tatsächliche Privacy-Mehrwert des Features: die On-Device-PSI-Suche über die lokale Chat-DB und der Attested-Enclave-Roundtrip sind native, und die Outgoing-`Message` trägt kein vorberechnetes PSI-Material. Ein Drittanbieter-Client, der Klartext an die Private-Search-Bot-JID sendet, erhielte das, was der serverseitige Bot mit einer nicht-PSI'd Klartext-Query macht, nicht WhatsApps eigene Private-Search-Semantik (unknown, in keiner Richtung verifiziert).

### 7.2 Stop-Generation vom Wire-Message-Pfad entfernt (neu in 2.26.45.10)

Der `promptMessageKey`-Fehlerstring (seit 2.26.35.8 vorhanden, gebunden an `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, Typ 26) hat **null Treffer** über alle 14 DEX-Dateien in 2.26.45.10 (found, erschöpfender String-Scan). Das zugrunde liegende Feld `extraJson_` ist weiterhin auf `LX/DHC;` (der `ProtocolMessage`-Host-Klasse) deklariert, wird aber nur innerhalb der eigenen Feld-Deklaration und des Reflection-Arrays dieser Klasse referenziert — kein Getter, keine andere Klasse in der App liest es (found). D8 hat Debug-Info in diesem Build vollständig entfernt (null wiederherstellbare `DBG_SET_FILE`-Dateinamen über 34.255 Methoden in `classes6.dex`), weshalb die obfuskierte Klasse, die früher `FMessageStopGeneration` zugrunde lag, nicht aus Debug-Metadaten festgenagelt werden konnte; die drei `.kt`-Dateinamen-Strings dafür überleben nur als verwaiste String-Pool-Einträge, nicht als erreichbarer Code (found).

Statt dessen gefunden: eine neue, **nicht obfuskierte** Klasse `com/meta/metaai/stopgeneration/data/StopGenerationRepository`, deren `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` eine Pando-GraphQL-Mutation `MetaAIStopGenerationMutation` (Op `xfb_genai_stop_generation`) abfeuert, mit den Feldern `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, validiert durch generische, nicht string-keyed Null-Checks (`LX/00m;->A09`) — kein Fehlertext im `promptMessageKey`-Stil.

Re-Check 2.27.2.2 (found): `StopGenerationRepository` und die Op `xfb_genai_stop_generation` sind weiterhin da (Literal `xfb_genai_stop_generation` in `X/9j9`; der Mutationsname in `X/8iz` und `X/9j9`); `promptMessageKey` hat null Treffer in `smali*`/`assets`. Die persistierte ID `MetaAIStopGenerationMutation` = `25449755391321783` (Schema `whatsapp`) steht in `assets/whatsapp-android_client-persist.json` (in einem ausgelieferten Asset gefunden; nie gegen einen Live-Server getestet). Die Capability `AI_STOP_GENERATION_ENABLED` (70) existiert im Capability-Enum (13.3).

Beste Erklärung (**inferred**, nicht belegt): Stop-Generation ist für diese Surface auf diese GraphQL-Mutation umgezogen, statt dass der alte Wire-Message-Check an Ort und Stelle umbenannt wurde. Ob der Legacy-Pfad `protocolMessage`/Typ-26/`extraJson_` nun Dead Code ist, für ältere Clients kompatibilitätshalber erhalten bleibt, oder noch von irgendeinem nicht nachverfolgten Caller erreichbar ist, ist **unknown** — in diesem Build wurde kein Caller gefunden, aber ein Single-DEX-statischer Scan kann Entfernung nicht beweisen.

---

## 8. Warum Baileys keine Antwort erhält

Alle Zeilen sind **inferred**: statischer Vergleich der Client-Anforderungen mit einem Drittanbieter-Send-Pfad; kein Live-Test.

| Problem | Basis in 2.26.41.6 | Tier |
|-------|--------------------|------|
| Falscher Ziel-JID-Typ | Bot-JIDs nutzen Server `bot` (`C24770wv`), nicht `s.whatsapp.net`; Telefonnummer-Bots mappen über eine PN→FBID-Tabelle | found (JID-Klasse), inferred (Effekt) |
| `$1` auf der Routing-JID | Nicht vorhanden. `$1` liegt auf dem Persona-ID-String | found |
| Fehlender `botInvokeMessage`-Wrapper | Client wrappt die Outgoing-`Message` in Feld 67 (`F2K`) | found, Anforderung inferred |
| Fehlendes `messageContextInfo.botMetadata` | Client schreibt `personaId`, `invokerJid`, etc. hinein | found, Anforderung inferred |
| `personaId = "meta_ai"` | Nicht das, was der Client sendet; er sendet den Profil-Persona-String (z. B. `1807055946647697$1`) | found |
| Fehlendes `aiConversationContext` | Feld 20 von `BotMetadata`; Verhalten beim ersten Turn unknown | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | WebMessageInfo-Felder, gesetzt von Client-Hooks; Server-Anforderung unknown | unknown |
| `botTargetId` | Kein Writer im Client-Code | found |
| Antwort nicht geparst | `richResponseMessage` ist `Message`-Feld 97 | found |
| Chunk-Reassemblierung | Nicht belegt durch die Evidenz aus 2.26.41.6 (siehe 6.2) | found |

---

## 9. Bot-Signaturverifizierung (Content-Authentizität)

Getrennt von allem Obigen: ein Mechanismus, der dem **empfangenden** Client erlaubt zu verifizieren, dass der Inhalt von `richResponseMessage` tatsächlich vom Meta-AI-Backend stammt, unabhängig davon, wer die Nachricht weitergeleitet hat. Die statischen Befunde unten sind `found` im Code von 2.26.41.6 (Re-Check 2.27.2.2: 13.4); das Replay-Ergebnis in 9.4 ist `tested` (auf einem Client der 2.26.41.6-Ära, nicht auf 2.27.2.2 wiederholt) (live, auf dem eigenen Account des Autors — keine Traffic-Interception, ein legitimer Client, der seine eigene Nachricht komponiert und relayt).

### 9.1 Proto-Ort

`BotMetadata.verificationMetadata` — Feld **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), Typ `DPC`/`BotSignatureVerificationMetadata` (toString verrät den echten Namen): `proofs[]`, jedes ein `BotSignatureVerificationUseCaseProof` mit `version` (int), `useCase` (Enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (repeated bytes, DER X.509).

### 9.2 Verifizierungsalgorithmus

Klasse `C33259EeB`, interner Name `BotSignatureVerificationUtils` (aus Log-Strings; 2.27.2.2: `X/EJV` hält die Verify-/EdDSA-Strings, `X/EoQ` die Orchestrierung und den Modus-Lookup):

1. **Zertifikatsketten-Validierung** von `certificateChain` gegen einen Trust Anchor, via `HFg.A01(date, certs, true)`.
2. **Konstruktion der signierten Bytes**: `"1" + <Telefonnummer-String> + <unifiedResponse bytes>` — die Signatur bindet **Content und Telefonnummer zusammen**, nicht Content allein.
3. **EdDSA-Verify** (Log: `"EdDSA signature verification result"`) mit dem rohen Ed25519-Key, extrahiert aus dem SubjectPublicKeyInfo des Leaf-Zertifikats.
4. **Enforcement-Modus**, gelesen aus Config **19590** (2.27.2.2: weiterhin `0x4c86`, als String in `X/EoQ` gelesen und von `X/DZp` gemappt), Enum `EnumC32057Dzg`: `NONE` (`"none"`, deaktiviert, immer bestanden), `LOG_ONLY` (`"log_only"`, verifiziert + loggt, blockiert nie), `ENFORCE_BLOCKING` (`"enforce_blocking"`, ein fehlgeschlagener Check gibt `false` zurück). Ergebnis gespeichert als `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, persistiert in der SQLite-Spalte `bot_message_info.signature_validation_status` (Tabelle hat auch `bot_client_public_key`).

### 9.3 Row-Rendering-Gate

`C30085D6v.A00` (Row-Typ-Dispatcher) und `EOK`/`C32608EKo` (2.27.2.2: Dispatcher `X/7Rs`, Rows `X/82W` maskiert und `X/82X` Vorschau; beide Log-Strings unverändert): Wenn der Signaturstatus `FAILED` ist und Flag **27635** an ist (2.27.2.2: kein numerischer Reader von `0x6bf3` gefunden, nur die Flag-Tabellen; der Reader nutzt womöglich Key-Objekte, nicht aufgelöst) → maskierte Row `ConversationRowAiUnknownSenderMasked` ("signature verification failed"). Unabhängig davon, wenn die Sender-JID nicht im lokal synchronisierten Bot-Profil-Store (`C224899mg`, derselbe Sync wie `BotProfileSyncManagerImpl`) vorhanden ist und Flag **27355** an ist (2.27.2.2: gelesen in `X/7Rw` als `0x6adb`) → `ConversationRowAiUnknownSenderPreview` ("unknown sender with unconsented content"), eine consent-gegatete Vorschau statt eines Hard-Blocks.

### 9.4 Reale Aufzeichnung und Live-Replay (tested)

Eine echte Meta-AI-Antwort, clientseitig in einer echten Konversation aufgezeichnet (eigener Account, vom eigenen Client des Autors entschlüsselt — keine Traffic-Interception), trug:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, eine 64 Byte große (Ed25519-typische) `signature`, eine 2-teilige `certificateChain`.
- Leaf-Zertifikat: `CN=svc:wa-bot-msg-leaf`, Ed25519-Key, ausgestellt von `Meta WA SS Int CA 2025-09`, verkettet zu `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`), Gültigkeit ≈7 Monate (auto-rotiertes Service-Zertifikat) — der signierende Private Key existiert nur im Backend von Meta.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — ein bisher nicht dokumentierter Bot-Backend-Name (siehe auch "Hatch" in Abschnitt 1–6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, ein Sibling-Feld von `botMetadata`.
- Zustellform: `protocolMessage` mit `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` (die erste Antwort in einem Thread kommt vorab als Edit eines Placeholders gewrappt an), `key.remoteJid` = die eigene JID des Autors.

**Test:** die exakte `richResponseMessage` + `messageContextInfo.botMetadata` (Signatur und Zertifikatskette byte-für-byte unverändert) wurde via `relayMessage` vom eigenen Gerät des Autors relayt — nicht der Bot-JID `867051314767696@bot` — an die eigene Nummer des Autors (dieselbe Nummer, die bereits in die signierten Bytes eingebettet ist).

**Ergebnis:** der Content wurde mit vollem "AI"-Styling und dem echten Text gerendert, gelabelt als "Forwarded". Manche Zustellungen desselben Payloads zeigten statt dessen "WhatsApp can't verify the security of this media. Only download if you trust the sender." mit einer Download-Aktion; ein Tap auf Download offenbarte denselben Content, passend zum Status `DOWNLOAD_CONSENT_ACCEPTED` und dem Code-Pfad "unknown sender with unconsented content" aus 9.3. Eine Zustellung zeigte stattdessen einen generischen "your version of WhatsApp doesn't support it"-Fallback; Ursache nicht geklärt (unknown).

**Fazit (tested):** die kryptografische Prüfung in 9.2 bindet an *(Content, Telefonnummer)*, nicht an die Identität oder JID des Live-Senders. Eine gültig signierte `richResponseMessage` kann von einem Nicht-Bot-Sender neu relayt werden und besteht trotzdem die Signaturverifizierung, solange die Nummer des Empfängers mit der in die Signatur eingebackenen Nummer übereinstimmt — der empfangende Client rendert es als echten AI-Content (höchstens gegated durch einen One-Tap-kosmetischen "unknown sender"-Consent-Schritt, keinen Hard-Block). Das ist ein Content-Authentizitäts-, kein Sender-Authentizitäts-Mechanismus; WhatsApps eigene Signal-Layer-Verschlüsselung, nicht diese Signatur, authentifiziert den Live-Sender.

### 9.5 Certificate-Revocation-List-(CRL-)Check (neu in 2.26.45.10, found)

Der Chain-Validierungsschritt in 9.2 (Schritt 1, "Zertifikatsketten-Validierung... via `HFg.A01`") hat einen CRL-Check gegen sowohl das Leaf- als auch das Intermediate-Zertifikat in `certificateChain` erhalten, vor dem Ed25519-Signatur-über-(Telefonnummer, Content)-Check (9.2 Schritt 3). Klassen: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), aufgerufen von der 2.26.45.10-Chain-Validierungsklasse `BotSignatureVerificationCertificateManager` (`LX/HEe`; 2.27.2.2: `X/GuR` — umbenannter Nachfolger von `BotSignatureVerificationUtils`/`C33259EeB` aus 9.2; dieselbe Klasse, bestätigt durch gemeinsame Log-Strings `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **GraphQL-Op**: `FetchBotPKICRL` auf `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 in `assets/whatsapp-android-mex_client_persist_ids.json`, unverändert seit 2.26.45.10; in einem ausgelieferten Asset gefunden, nie live getestet) — Request-Feld `crl_name`, Response `xwa2FetchFeaturePkiCrl` hält die CRL als rohen DER-Byte-Blob (keine vorab geparste Liste widerrufener Seriennummern) plus `fetchedAt`/`nextUpdate`-Timestamps und eine Zahl widerrufener Einträge.
- **Zwei CRLs im Einsatz**, namentlich: `whatsapp_simple_signal` für das **Leaf**-Zertifikat, `whatsapp_feature` für das **Intermediate**-Zertifikat (Log-Strings `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, dasselbe Paar für "Intermediate").
- **Trust Anchor**: ein 40 Jahre gültiges Root-Zertifikat, als PEM-Literal in `LX/HEe` gepinnt (2.27.2.2: dasselbe PEM, ein Literal in `X/GuR`; Subject `Meta WA Feature Root CA`, Gültigkeit 2025-09-04 bis 2065-09-04 aus seinem DER gelesen) — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, EC-Key, gültig 2025-09-04 bis 2065-09-04. Die Signatur jeder abgerufenen CRL selbst wird gegen den öffentlichen Schlüssel des jeweiligen Ausstellers verifiziert (`X509CRL.verify(...)`), bevor ihre Widerrufsliste als vertrauenswürdig gilt — außer bei `whatsapp_simple_signal`, das als Sonderfall diesen Selbstverifizierungsschritt überspringt (Grund `inferred`, nicht aufgelöst).
- **Caching/Refresh**: pro-`crlName`-`SharedPreferences`-Cache (`crl-data`/`crl-fetched-at`/`crl-next-update`), einmalig beim App-Init vorab geladen, nachdem der Nutzer registriert und die DB bereit ist (Log: `"BotPkiCrlManager/...starting CRL prefetch"`), per Timer aktualisiert, gebunden an das eigene `nextUpdate` der CRL (floored bei 60s), und bedarfsweise mit Backoff-Fenster abgerufen, wenn der Cache bei einem laufenden Check fehlt/veraltet ist.
- **Effekt**: ein widerrufenes Leaf- oder Intermediate-Zertifikat lässt die Chain-Validierung auf demselben Weg scheitern wie ein bereits abgelaufenes — das fließt in den bestehenden `E05`-Status (`FAILED`) und das Gate `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` aus 9.2 Schritt 4, kein neuer, separater Enforcement-Pfad.
- **Tier**: found — Op, Namespace, beide crlNames, Cache-/Refresh-Mechanik, Call-Sites, gepinntes Root-Zertifikat. Inferred — exaktes Byte-Layout widerrufener Einträge (Seriennummer vs. volles Zertifikat) und der Grund, warum `whatsapp_simple_signal` die CRL-Selbstverifizierung überspringt. Alles statische Analyse; kein widerrufenes Zertifikat wurde in der Praxis beobachtet.
- **Client-/Baileys-Oberfläche**: `FetchBotPKICRL` ist eine konkrete, benannte MEX-Op, erreichbar auf demselben Weg wie andere `whatsapp-android-mex`-Ops, sie fließt aber nur in clientseitige Trust-Entscheidungen über Bot-Message-Zertifikate ein — sie hat keinen Effekt darauf, was ein Nicht-Client-Sender relayen kann (das Replay-Ergebnis aus 9.4 bleibt unberührt: Revocation ändert Ergebnisse nur für ein tatsächlich widerrufenes Zertifikat, das hier nie zum Einsatz kommt).

---

## 10. Baileys-Fix

Keine funktionierende Implementierung wird behauptet. Das Folgende ist eine strukturelle Skizze, wo Felder gemäß 2.26.41.6 liegen, markiert als **inferred**; nicht gegen einen Server getestet.

### 9.1 Ziel

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

Ob der `bot`-Serverstring als Baileys-Relay-Ziel funktioniert, und wie der Server das endgültige Stanza-`to` ableitet, ist unknown.

### 9.2 Feldplatzierung (nur Form)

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

- Einbettung von `botMetadata` in `messageContextInfo` (Feld 7) ist **found**. `capabilityMetadata` (13) und `timezone` (8) werden vom Client nur für Hatch-Ziele geschrieben (found); ihre Server-seitige Anforderung ist unknown. Ob das `baron-baileys-v2`-Proto diese Felder schon hat, wurde nicht geprüft; falls nicht, muss das Proto erweitert werden (inferred).
- `isSupportAiMessage` (70) und `botMessageInvokerJid` (58) sind `WebMessageInfo`-Felder. Ob sie auf dem Wire vorhanden sein müssen, ist unknown; nicht in `contextInfo` packen (das war in 2.26.26.4s Report falsch).
- `botTargetId`: kein Client-Writer irgendwo im dekompilierten Code (found); nicht setzen.
- Exaktes Wrapping (`botInvokeMessage.message`, enthält die echte Message vs. daneben) folgt `F2K` / `C33284Eea`-Rewrapping; das exakte serialisierte Ergebnis wurde nicht reproduziert (unknown).

### 9.3 Response-Handling

- Rich Replies: `Message.richResponseMessage` ist Feld **97** (found). Das parsen, nicht Feld 77.
- Chunk-Handling entfernen: `chunkOrder` / `isLastChunk` sind keine Meta-AI-Streaming-Felder (6.2).
- Hatch `ProtocolMessage.aiMetadataOperation` (31) ist der JSON-Request-Kanal; dass normale Chat-Antworten ihn nutzen, ist nicht gezeigt.

### 9.4 Konversationskontext

`BotMetadata.aiConversationContext` (20) existiert. Dass der Server aktualisierten Zustand in Antworten zurückgibt und dieser zurückgespiegelt werden muss, ist **inferred** (aus dem Feldnamen und dem 2.26.26.4-Report); nicht verifiziert.

---

## 11. Flows

### 10.1 Chat-Message an den Bot (found clientseitig, inferred serverseitig)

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

### 10.2 Hatch-Metadata-Request (found clientseitig)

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

## 12. Änderungen gegenüber 2.26.26.4

| Punkt | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legacy, Flag 25119 | Nicht vorhanden. 25119 nur in Flag-Tabellen, kein Reader |
| JIDs 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 sind Server `bot` (`C24770wv`); 165332417282214 ist `lid` (`C14080dr`) |
| Neue JID-Konstanten | keine gelistet | `1807055946647699` (CoEx-v2-Bot-Envelope/Device-Set-Ziel), `2942131436135992` (Default-Meta-AI-Profil-JID, Bot-JID-Test `A07`), `867051314767696555` (zweites `A07`-Mitglied, Zweck unknown), `17015557208` (PN von Meta AI, `A04`) |
| `$1`-Suffix | Auf Routing-JID, `C1A2.A00/A01` | Nicht auf JID; an Persona-ID-String angehängt (`C24121Ab2`, `C223219iv`) |
| Routing-Konvertierung | `$1`-Anhang | `AbstractC24760wu.A01`: LID `165332417282214` → Bot `…698`, PN → Bot via FBID-Tabelle |
| Flag-Namen 25119/26189/27083 | `ai_*`-Flag-Namen | Strings sind Feature-Listen-Einträge (`C25056AqU`); 26190 = Hatch-Profil-JSON; 37227/37852/37054 gaten Hatch-Capability-Werte 76 / 77 / 79 |
| `richResponseMessage` | Feld 77 | Feld 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 auf "WebMessageInfo" | 67 / 100 / 104 auf `Message`; außerdem 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` nie geschrieben |
| BotMetadata-Ort | "eingebettet in Message" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | Profil-Persona-String, z. B. `1807055946647697$1`; `meta_ai` ist ein Bot-Typ-Label |
| Plugin-Typen | 8, 9, 15 | Gleich, Enum hat 18 Werte (bis 17) |
| Action-Enum | Value-Enum 1/2/3 | Oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| Hatch-JSON-Envelope | `method`, `params` auf Top-Level | Verschachtelt unter `payload`; fügt `accepts_encoding` hinzu |
| Hatch-Carrier | Standard-Message, Klasse `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; fügt `bizAiMetadataSync` (2) hinzu |
| Bot-Signaturverifizierung | nicht dokumentiert | Neu: `BotMetadata.verificationMetadata` (27), EdDSA + X.509-Zertifikatskette über (Content, Telefonnummer); live getestet, bindet an Telefonnummer statt Live-Sender (Abschnitt 9) |
| Pending-Maps | Eine (`A02`) | Zwei: `A04` Continuations, `A03` `GuR`-Part-Callbacks |
| Streaming-Felder | Eine Meta-AI-Chunk-Tabelle | `chunkOrder` (History Sync), `isLastChunk` (TEE-Message), `streamingSidecar` (Media); `clientStreaming`/`serverStreaming` nicht gefunden |
| Profil-Sync-Intervall | "etwa alle ~1 min" | 1 min ist WorkManager-Backoff, keine Periode |
| `MetaAiMemoryStore` | Vorhanden | Nicht unter diesem Namen gefunden; Tabelle `meta_ai_memory` (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) gefunden |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Vorhanden | Vorhanden |
| Typing-Indikator (Chatstates) | Found | Found: outgoing `<chatstate><composing/></chatstate>`, mit `<bot jid/>`, wenn ein Bot erwähnt wird (`C199098dN.A01`); incoming `composing`/`paused` via generischem Handler `C40511kx`, kein bot-spezifischer Zweig |
| Capability-Ankündigung | nicht dokumentiert | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) für Hatch; Flags 37227 / 37852 / 37054 mappen auf Enum-Werte 76 / 77 / 79 |
| Hatch-Request-Beispiele | nicht dokumentiert | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |

---

## 13. 2.27.2.2 refresh (2026-12-31)

Umfang: WhatsApp 2.27.2.2 (Consumer; Business-Twin wo angegeben), nur statische Analyse (apktool-Smali-Baum, 2.27.2.2-Proto-Extrakt, Research archive-Deltas). Nichts ist auf 2.27.2.2 `tested`; das Live-Replay in 9.4 bleibt ein Ergebnis der 2.26.41.6-Ära. Die Abschnitte 1-12 behalten ihren 2.26.41.6-Text; geänderte Aussagen tragen ein Inline-Tag `(2.27.2.2 ...)`.

### 13.1 In 2.27.2.2 neu aufgelöste IDs

| Entität | ID in 2.27.2.2 | Basis |
|--------|-------------|-------|
| Bot-JID-Typ / Factory | `X/18j` / `X/18m` (Server-Literal `bot`) | `X/1w7.<clinit>` baut JIDs mit `X/18m.A01` |
| Bot-JID-Konstanten | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; Sets `A03`, `A04`, `A05`) | Smali |
| JID-Mapping / Tests | `X/18i` (`A00` = `2942131436135992`; `A02` "needs FBID migration" → …698; `A08(jid)` = der alte Bot-JID-Test `A07`; `A0D(String)` = User-String-Set) | Smali |
| Gating | `X/0wi` (`A07` Hatch, `A0g(Jid)` Gate pro JID, `A04(Jid)` Card-Type-Set) | Smali |
| Capability-Builder / Enum | `X/DCv` (`CeM`) / `X/2Aa` (98 Werte, höchste Nummer 100) | Smali |
| Hatch-Card-Type-Enum | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | Smali |
| Hatch-Flag-Namenstabellen | `X/QHb` | Smali |
| Hatch-Request-Manager | `HatchMetadataRequestManager` (echter Name, `smali_classes12`) | Dateiname |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (Smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | Proto + Smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | Proto |
| AI-Metadata-Carrier | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | Proto |
| Bot-Signatur-Utils / Cert-Manager | `X/EJV`, `X/EoQ` / `X/GuR` | Log-Strings |
| Thread-Art-Enum | `X/4Ra` | Smali |
| Bot-Typ-String-Mapper | `X/3Kf` | Smali |

Nicht neu aufgelöst (alte IDs behalten ihr 2.26.41.6-Tag): `Hf6` (Proto-Builder), `C199348dm` (Bot-Profil-Datensatz), `C24121Ab2`, `C33473Ehf`, `D36`-Hooks (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, Builder-Pfad von `BB2`.

### 13.2 JIDs

| Punkt | 2.27.2.2 | Tier |
|------|----------|------|
| Gate für Fallback `…698` und LID `165332417282214` | Kein Flag-Gate in `X/0wi.A0g` (true); Flag 27083 steht nur in Flag-Tabellen. Hatch `…697` weiterhin gegated durch `A07()` (Prop 26189) | found |
| `1273596044787272` (oben nicht gelistet) | Drittes Mitglied des String-Sets `X/18i.A07` (mit `2942131436135992` und `867051314767696555`, getestet von `A0D(String user)`); Default-Business-Assistant-Profil in `X/38A` mit Persona-String `1273596044787272$850249627752703` und einem Intro-Text für einen Business-Assistant; außerdem verglichen in `X/EQ4` (Log `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). Erste Version mit dieser JID nicht geprüft | found (Nutzung); Zweck darüber hinaus unknown |
| `1807055946647699` | Nur in `X/ENX` vorhanden; das CoEx-v2-Log `coexv2 attached bot envelope` steht in `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | Vorhanden in `X/18i` (`A00`, Singleton `A03`, PN-Check in `A05`), gleiche Rollen wie in 2.1 | found |
| `$1`-Suffix | Hardcodet `1807055946647697$1` in `X/389`; Routing-Helper `X/18i.A02` gibt die reine …698-BotJid zurück; kein an eine JID angehängtes `$1` gefunden | found |

### 13.3 Hatch-Flag-Namen und Capability-Gating

In 2.27.2.2 werden die Hatch-Gates über Namen nachgeschlagen: `X/0wi.A02(name, fallback)` und die `X/QHb`-Tabellen mappen `ai_hatch_*`-Namen auf Prop-IDs. Die Zuordnung unten ist aus der Konstantenreihenfolge in `X/QHb.<clinit>` gelesen (found); wie der Lookup einen Namen zu seiner ID auflöst, wurde nicht nachverfolgt.

| Prop-ID | Name | Gate | Capability (Nummer) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (nur Name) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (nur Name) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (nur Name) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` baut das Card-Type-Set (`X/DYm`), `X/DCv` mappt es auf Capabilities und fügt `timezone` zu `BotMetadata` hinzu. Die 5 Card-Types und das Mapping der ersten vier Zeilen entsprechen der 2.26.41.6-Tabelle in 5 (found; die Nummern 76/77/78/79/81 sind das zweite Konstruktor-Argument von `X/2Aa`). Die übrigen `ai_hatch_*`-Namen in `X/QHb`/`X/0wi` (found, nur Namen, Rollen nicht nachverfolgt): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

Das Capability-Enum `X/2Aa` listet außerdem (found, Namen und Nummern): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Welche davon der Client ankündigt, und für welche JID, wurde für die Zeilen außerhalb der Tabelle oben nicht nachverfolgt (unknown); dass Nummern gleich Proto-Nummern sind, bleibt inferred.

### 13.4 Bot-Signaturverifizierung: Strings in 2.27.2.2

Erneut geprüft und unverändert (found): signierte Bytes beginnen mit der Konstante `"1"`; Proof-Use-Cases `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; Enforcement-String aus Config 19590 (`none` / `log_only` / `enforce_blocking`); CRL-Namen `whatsapp_simple_signal` (Leaf) und `whatsapp_feature` (Intermediate); `FetchBotPKICRL`-Request-Feld `crl_name`; Tabelle/Spalte `bot_message_info.signature_validation_status` und `bot_client_public_key`.

Neue Strings in `X/EoQ` / `X/GuR` (found; ob sie gegenüber 2.26.41.6 neu sind, ist nicht geprüft, Semantik nicht nachverfolgt):

| String | Wo |
|--------|-------|
| Fehlergründe `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Origin-Tags `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Log "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

Wirkung auf das 9.4-Replay-Ergebnis: unknown. Der Forward-Data-Check legt nahe, dass weitergeleitete AI-Messages über einen separaten Zweig behandelt werden; der 9.4-Test wurde nicht wiederholt, seine Schlussfolgerung ist also nur für den Build belegt, auf dem er lief.

### 13.5 Weitere 2.27.2.2-Deltas (Research archive-basiert, found sofern nicht anders markiert)

| Punkt | Fakt | Tier |
|------|------|------|
| Welcome-Message-Request | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) hat `activationVariant` **4** (uint32) erhalten. Wird nur gesendet, wenn die gespeicherte Variante > 0 ist, mit Trigger `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Variante 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; gespeichert in Pref `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`, `X/F99`). Der Business-Twin `CRV` hat das Feld | found (Feld, Enum, Prefs); Zweck inferred |
| TEE-/Private-Processing-Request-Felder (Kanal hinter Private Search, keine Chat-Messages) | `agentStateRootKey` 20 auf dem TEE-Chat-Request (`C0477PYc`); `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) und `agentStateRootStatus` 10 (Werte `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...) auf dem Response-Header `C0479PYe`; `senderDeviceId` 22 auf `C0488PYn` (kein Writer gefunden); `teeClusterAssignmentAction` 103 trägt `clusterId`, `membershipPublicKey`, `tier`. Die "Additions" der `configOverrides`-Map im Diff sind ein Extractor-Artefakt, keine Wire-Änderung. Zwecke inferred; der Client liest die beiden neuen Response-Enums in diesem Build nicht | found (Felder); inferred (Zweck) |
| `libohai.so` (Attested-Enclave-Transport, siehe 7.1a) | 303.496 B, 22 Exports und 209 Imports identisch zu 2.26.49.6; das Code-Wachstum liegt im Attestation-Pfad: eine Cluster-Manager-(CM-)/GA-Proof-Schicht über der Cluster-Membership-Prüfung, eine Trusted-Time-vs-Device-Clock-Prüfung und ein strengerer Policy-Loader. HPKE/OHTTP/BHTTP-Kern unverändert. Kleine Änderung | found (Strings, Größen); inferred (Mechanismus) |
| `libtranscription_executorch.so` (neu) | 26.040 B JNI-Bridge zwischen der On-Device-Sprachnachrichten-Transkriptions-Engine (`SraVaaniNatives`) und `libexecutorch.so`; Natives im Stil Encoder / Decoder-Step / Joint-Step. Nicht Teil des Meta-AI-Chat-Pfads; kein Bezug zu Meta AI gefunden | found (ELF, Natives); inferred (Zweck) |
| Business-Build | Der `BotMetadata`-Twin `C0172CTn` hat dieselben Felder 46-48; TEE-Twins tragen dieselben Felder mit denselben Nummern; das Business-Smali wurde für diesen Report nicht erneut gelesen | found (nur Proto) |

### 13.6 Nicht gegen 2.27.2.2 neu verifiziert

Abschnitte, die als 2.26.41.6-Text ohne 2.27.2.2-Check bleiben: 4.2-Writer (`C34385EwW`, `C34378EwP`) und `botTargetId` "kein Writer"; 4.3 `teeBotMetadata`; 5 Details des Send-Pfads (`GwX`, `C37393GKy`, `138`, `Hf6`), Request-IDs `C20F.A0x()`; 6.1 Transport-Aussage; 6.3 Content-Typen; 6.4 Incoming-Handler; 7.1 Query-Send-Klassen-IDs (`LX/D1D`, `LX/JjA`) und die Unverändert-Pipeline-Aussage für `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (nur die Klassendateien wurden als vorhanden bestätigt); 9.1-9.4 über die Punkte in 13.4 hinaus (das `tested`-Replay ist aus statischer Analyse nicht wiederholbar); 10 Baileys-Skizze und 11 Flows (inferred, Klassen-IDs alt); 12 Vergleichstabelle (Historie bis 2.26.41.6). Flag-27635-Reader ungelöst. Keine Aussage hier ist `tested`; keine der doc_ids wurde gegen einen Live-Server ausgeführt.
