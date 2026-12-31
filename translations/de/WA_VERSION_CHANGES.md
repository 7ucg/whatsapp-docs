<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# WhatsApp Version-to-Version Changes — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Änderungsprotokoll der Android-App pro Build (Consumer `com.whatsapp`, Business `com.whatsapp.w4b`) von 2.26.41.6 über 2.26.45.10 bis 2.27.2.2, neue und entfernte Packages, Feature-Cluster, Proto-Deltas, GraphQL/MEX-`doc_id`-Änderungen, Änderungen am Satz der nativen Libs, Build-/Signing-/Channel-Fakten, überholte Aussagen, Grenzen

---

## 1. Überblick

Dieser Report protokolliert, was sich **in der App** zwischen den analysierten Builds geändert hat. Er ist nicht das Log dieses Repos (`CHANGELOG.md`). Jede Zeile ist `found`, sofern nicht anders markiert; ältere Evidenz behält ihr eigenes Versions-Tag. Die gesamte Analyse ist statisch; nichts ist gegen einen Live-Server `tested`.

| Build | Package | versionCode | Rolle in diesem Log | Evidenzbasis |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | Vorgänger von 41.6 (APK nicht auf der Platte) | nur committete 38.10-Proto-/MEX-Evidenz |
| **2.26.41.6** | consumer | `unknown` (nicht erfasst) | Baseline dieses Reports; auf der Platte gegen 2.26.36.1 verglichen | apktool-/Smali-Baum, Research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (nicht erfasst) | zweiter Schritt | apktool-Baum + erhaltener 41.6-Smali-Baum |
| 2.26.45.7 | Business | `unknown` (nicht erfasst) | Business-Pendant zu 45.10 | apktool-Baum |
| 2.26.47.6 | consumer | `unknown` (nicht erfasst) | Brücke (nur MEX, Proto, Libs) | `client_persist_ids`, Superpack-Index |
| 2.26.48.10 | consumer | 264801000 | Brücke | Play-Beta-Bundle `.apks` |
| 2.26.49.6 | consumer | 264900606 | vorherige Baseline von 2.27.2.2 | Play-Beta-Bundle `.apks` |
| 2.26.49.5 | Business | `unknown` (nicht erfasst) | Business-Pendant zu 49.6 | Proto + `mex`-Asset |
| **2.27.2.2** | consumer + Business | 270200200 (beide) | aktuelles Ziel | apktool-Bäume; `minSdkVersion` 23, `targetSdkVersion` 37 in beiden `apktool.yml` (hier geprüft) |

Die Builds 2.26.42.x bis 2.26.44.x und 2.26.46.x wurden nie analysiert; die Sprünge 41.6 zu 45.10 und 45.10 zu 47.6 überspannen jeweils ungesehene Releases (`found`, Research archive-Diff-Notizen), daher sind die Rotationszahlen dort größer als bei einem Einzel-Release-Sprung.

### 1.1 Metriken pro Build

| Metrik | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `com.whatsapp.*`-Package-Verzeichnisse | `unknown` | 1847 | 1945 | n/a | n/a | n/a | nicht verglichen |
| Proto-Message-Klassen | 1052 | 1061 | 1089 | 849 (Artefakt) | 969 (Artefakt) | 1087 | 1102 |
| Extrahierte Proto-Enums | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| `mex`-Ops | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| `www`-Ops | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| `facebook-schema`-Ops | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| `wamo`-Ops | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| `whatsapp-schema`-Ops (+3 `_copied` Bloks) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Ausgelieferte native Libs | `unknown` | 81 | 84 | 85 (47.5-Pack) | `unknown` | 84 | 89 |
| WAM-Daily-numerische-Slots | n/a | 218 | 318 | n/a | n/a | n/a | nicht verglichen |

- Die Proto-Zahlen bei 47.6 und 48.10 sind Decompile-Lücken-Artefakte der damaligen jadx-Pipeline, keine echten Entfernungen oder Ergänzungen; Deltas nicht über sie verketten (`found`, Research archive `NOTE.md`). 49.6 und 2.27.2.2 sind Smali-basierte Extraktionen (`protoc` OK), daher vergleicht der Schritt 1089 zu 1087 von 45.10 zu 49.6 zwei Methoden und ist als Rauschen `inferred`.
- Die Native-Lib-Zahl 85 bei 47.5 gegenüber 84 bei 49.6 ist im Research archive nicht aufgeschlüsselt (U19).
- 2.27.2.2 Business: 971 Proto-Messages, 256 Enums (Business 49.5: 959 Messages).

### 1.2 Was sich nicht geändert hat

| Bereich | Build-Spanne | Ergebnis | Tier |
|---|---|---|---|
| Binary-Node-Codec-Tag-Tabelle und Wörterbuch | 41.6 bis 45.10 | byte-identisch; nur Klassennamen verschoben | `found` |
| Superpack-Container (`SUPERPACK_OB`, Magic `0x05ABAF0150C00100`, Header-Version 129) | 41.6 bis 45.10 | identisches Layout; die Record-Zahl 81 zu 84 stammt nur aus der Änderung am Lib-Satz | `found` |
| Message-Stanza-Extension-Vokabular | 41.6 bis 45.10 | unverändert bis auf einen ungelösten String (U9) | `found` |
| APK-Signing-Lineage | 48.10 bis 2.27.2.2 | gleiche Zertifikats-Digests, gleicher Google-Source-Stamp (Abschnitt 6) | `found` |
| Stichproben-geprüfte Message-Typen (`requestLocationMessage`, `eventInviteMessage`, Newsletter-Admin-Typen, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6 bis 45.10 | unverändert | `found` |
| `wamo`-Operationssatz | 38.10 bis 2.27.2.2 | in jedem Build 22 Ops; nur `doc_id`-Rotationen | `found` |

---

## 2. 2.26.38.10 bis 2.26.41.6 (Baseline-Build)

Die Diff-Baseline auf der Platte war 2.26.36.1; die Zuordnung zu 38.10 ist aus committeter 38.10-Evidenz `inferred` (U3). Quelle: Research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Kopfzahlen (36.1 zu 41.6, `found`)

| Posten | Wert |
|---|---|
| Neue `com.whatsapp.*`-Smali-Package-Verzeichnisse | 206 |
| Manifest-Activities | 813 zu 861 (+84 neue Namen, 36 entfernt; etwa 35 Entfernungen sind das Settings-Package-Refactoring, keine Löschungen) |
| Manifest sonstiges | +1 Provider, +1 Receiver, +3 Services (einer verlagert), +3 `uses-permission`, +1 deklarierte `<permission>`, +2 `<meta-data>` |
| Neue / entfernte `strings.xml`-Keys | 2015 / 582 |
| Neue `assets/`-Einträge | 2 (`vmvnc`, `api_key.txt`; die Key-Datei wurde nicht gelesen) |
| AB-Prop-Boolean-Gate-Bank `u1` | 564 zu 575 (+11); `u2` 20744 zu 20785; `u4` 69 zu 72; `u6` 34 zu 35 (Gate-Namen `unknown`, nur numerische IDs) |

### 2.2 Neue Feature-Cluster

| Cluster | Packages / Oberfläche | Wire und Erreichbarkeit | Tier |
|---|---|---|---|
| Hatch / Muse Agent + Agent-Browser-VM | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; Noise-Gateway-Träger, AMD-SEV-SNP-Attestierung, Control-Plane `hatch-api.meta.ai`, noVNC-Stream | separater attestierter Transport, für einen Drittanbieter-Client nicht erreichbar; Framework älter als 41.6 (in 38.10-Evidenz vorhanden), Transport-Ausbau hier neu | `found` (Packages, Manifest), `inferred` (Ursprungs-Build) |
| Usernames | `infra.usernames`, `.revocation` | `w:mex`-Ops: Verfügbarkeit, Vorschlag, Revocation | `found` |
| Überarbeitung Password / Passkey / 2SV / Trust-Device | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | UI-Refactoring über unverändertem Wire (Password = OPAQUE, Passkey = FIDO2); OAuth-Linking = WhatsApp als IdP für Partner | `found` (UI), `inferred` (Wire unverändert) |
| Meta Saves | `metasaves.*` | FOA-Persisted-Queries über die WAFFLE-Bridge, kein einfaches MEX | `found` |
| Connection Requests | `connectionrequests.*` | Request-to-Connect über die FOA-Bridge | `found` |
| 3P-Interop-Gruppen | `interopui.migration`; 7 Interop-MEX-Ops | `@interop`-JIDs; Wire-Oberfläche gegenüber dem Snapshot 2.26.26.4 unverändert | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (Feld 122) wuchs auf 13 Felder, neues `status` (13); 16 `www`-Event-Ops | `found` |
| Channel-Migration + Scheduling | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; Scheduled-Message-Stanza | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | App-State `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (Research archive-Deep-Note, nicht erneut geprüft) | `found` (laut Research archive) |
| Labyrinth-Backup | `labyrinth`, `labyrinth.sync` | 4 `www`-Labyrinth-Ops; Krypto nativ (`labyrinth_wa_jni`) | `found`; Ursprung `inferred` bei oder vor 38.10 |
| Codec-Avatar-Calling | `calling.codecavatar` | nutzt die `extension`-Call-Actions 79/81 wieder; hardwaregebunden | `found` (Package), `inferred` (Mechanismus) |
| Brasilien Pix | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` ist Terminbuchung | `found` |
| Amazon Device Messaging Push | `infra.push.adm`; Receiver `AdmMessageReceiver`; Permission `com.amazon.device.messaging.permission.RECEIVE` | nur Push-Transport | `found` |
| Live-Diktat / Transkription | `conversation.composer.livedictation.*`, `speechrecognition` | On-Device-ML | `found` |
| Priority Inbox, Contacts Hub, Account Switcher | `priorityinbox`, `contactshub`, `switcher.binding` | clientlokal | `found` (Packages), `inferred` (Umfang) |
| Sound-Sticker, Fun-Sticker | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 existierte bereits in 38.10, keine Ergänzung von 41.6 | `found` |
| Meta-AI-Editor / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | serverseitiges GenAI | `found` (Packages) |
| Sonstiges | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (Meta-Promo-Eligibility, nicht die WAEnhancer-Mod), `aura.*`, `orbit`-Companion, reCAPTCHA bei der Registrierung, `FamilyAppsCredentialsProvider` | gemischt | `found` |

### 2.3 Proto-Deltas (38.10 zu 41.6)

Aggregat (`found`): Messages 1052 zu 1061 (+9), Felder 4864 zu 4917 (+53); 965 Messages gematcht, 0 Feldentfernungen. Die Add-/Remove-Listen pro Seite sind Obfuskations-Churn kollidierender kleiner Helper-Typen.

| Host | Neue(s) Feld(er) | Tier |
|---|---|---|
| `Message` (Top-Level) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (Feld), `inferred` (Host- und Typnamen) |
| CTWA-Plugin-Metadaten | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (Name nicht wiederhergestellt) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| `SyncActionValue`-förmig | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (Feld), `inferred` (Host) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| `EventInviteMessage`-förmig | **13** `status` (enum) | `found` (Feld), `inferred` (Host) |
| Video-Metadaten | **33** `dashManifestUrl` | `found` (Feld), `inferred` (Host) |
| Sonstige | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), Gradient-Boost-Tree-Felder 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (Feld), `inferred` (Host) |

`fileSize` und `thumbnail` sind Meta-AI-Agent-Context-Felder, keine Chat-Media-Felder (Research archive-Deep-Note).

### 2.4 `doc_id`-Änderungen (38.10 zu 41.6)

| Katalog | Anzahl | Hinzugefügt | Entfernt (als unsicher beibehalten) | Rotiert |
|---|---|---|---|---|
| `mex` | 225 zu 227 | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 zu 220 | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 Labyrinth-Ops (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | keine | keine | 2 / 1 / 3 |

### 2.5 Native Libs und Signing bei 41.6

81 Libs im Superpack-Index (`found`, statischer Index). Für diesen Build ist im Research archive keine Signing- oder Channel-Evidenz erfasst (U1).

---

## 3. 2.26.41.6 bis 2.26.45.10 (Business-Pendant 2.26.45.7)

Quelle: Research archive `Etc/whats-new-2.26.45.10/`. Die 41.6-Seite wurde aus ihrem erhaltenen Smali-Baum neu aufgebaut, da die Original-APK nicht mehr existiert (U4).

### 3.1 Package-Diff

| Posten | Wert |
|---|---|
| `com.whatsapp.*`-Package-Verzeichnisse | 1847 zu 1945 (14 Dex-Shards gegenüber 13) |
| Neu / entfernt | 142 / 44 (netto +98), `found` (Verzeichnis vorhanden) |
| Entfernt, aber nicht gelöscht | mindestens 3 von 4 stichprobengeprüften: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (umbenannt in den `dcpiap/iap/consumer`-Flow), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` überleben als R8-gemergte Klassen im gemeinsamen obfuskierten Pool (`found`, String-Literal bleibt erhalten) |
| Entfernt, keine Evidenz in eine der beiden Richtungen | etwa 39 von 44 (U6) |
| Wahrscheinliche Restrukturierungen | `hatch/computer` abgelöst durch `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions`; `ml` und `ml/v2/scheduler` zu neuem `ml/neural` (`inferred`) |
| Entfernt, Status unbekannt | `infra/push/adm` (ADM-Push), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 Neue Feature-Cluster

| # | Cluster | Packages | Konkrete Oberfläche | Tier |
|---|---|---|---|---|
| 1 | Hatch/Muse-Produktschicht | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | Grant/Revoke-Modell pro Connector; Datenexport, Reset, Import-Memory; gestaffelte Bezahlpläne mit IAP-Billing; Browser-Task-Verlauf mit Screenshots; Ideen-Karten mit `IdeaExecuteRequestWire` | `found` |
| 1a | CVM-PIN | `hatch/cvm`, `hatch/cvm/pin`, neue `libvesta_client_jni.so` | PIN ist das Passwort eines OPAQUE-PAKE (+ Post-Quantum-Wrap) an `hatch-api.meta.ai/hatch/vesta-auth/*` für die CVM-Device-Identity-Wiederherstellung und die SEV-SNP-Chip-Auswahl (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`); reines HTTPS, nicht der attestierte Noise-Kanal; **kein Karten-Tresor** (kein Karten-, PAN- oder Billing-Feld) | `found` |
| 2 | Zielgruppen für Telefonnummern-Sharing | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); Listen `allow_list`, `contact_exclude_list`, `deny_list`, `none`; `dhash`-Cache-Key | `found` |
| 3 | Org-Accounts | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); Einladungs-Token über Referrer | `found` |
| 4 | In-App-Kauf / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 neue `whatsapp-schema`-Ops (`IAC*`, `DCP*`); Google Play Billing eingepackt von `com.facebook.payments.dcp.xapp`; Request-Felder nur für `DCPFulfillIAPTransactionsMutation` nachverfolgt | `found` |
| 5 | Private-Search-UI | `privateai/privatesearch`, `searchui/search/psisearch` | Bot-Chat-Thread-Art `PRIVATE_SEARCH`; Query wird als gewöhnliche ausgehende Bot-Nachricht gesendet (gleicher Mechanismus wie in `WA_META_AI.md`); PSI/TEE-Berechnung bleibt nativ (`libpsi.so`) | `found` |
| 6 | Senden eines Themes pro Chat | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | Wallpaper wird als E2EE-Media über den generischen Upload-Coordinator hochgeladen; keine neue Proto-Message, keine neue MEX-Op | `found` (Senden), Host-Feld `unknown` (U11) |
| 7 | Community-Join-Approval | `community/product/joinapproval` | Communities per Gruppen-JID adressiert; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; neues `JoinMembershipForm` (Submit-Seite `inferred`) | `found` / `inferred` |
| 8 | Überarbeitung Ban-Appeal | `userban/data`, `userban/signals` | Play-Integrity-Prewarm (`BanAppealPlayIntegrityPrewarmer`) vor dem Submit des `ban_appeal`-Tokens | `found` |
| 9 | Poll-Editing-UI | `polls/ui/edit` | kein neues Proto-Feld; Option hinzufügen `inferred` über `pollAddOptionMessage` (121); Umbenennen/Entfernen-Pfad `unknown` (U12) | `found` (UI) |
| 10 | Newsletter-Star-Count | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, bis zu 100 Message-IDs pro Job, per WorkManager geplant) | `found` |
| 11 | Bot-Message-PKI | `bot/infra/message/signature` | `FetchBotPKICRL` (Feld `crl_name`, CRL-Cache mit `nextUpdate` und Backoff); die Op existierte bereits im 41.6-Katalog (rotiert), nur das Client-Package ist neu | `found` |
| 12 | Meta-Pay-Wallet-UI | `payments/mpwwallet` | Client-UI für die `WaWallet*`-Ops; aus der Klasse wurde kein Op-Name erfasst | `found` (UI) |
| 13 | Zustimmung des Sponsors bei Teen-Elternfreigabe | `vpc/sponsor` | Fragmente für Genehmigen, Ablehnen, Nicht-prüfen-können; Ablehnen startet einen Account-Löschungs-Countdown (`account_deletion_time_ms`); Auflösung von „VPC“ `inferred`; Netzwerkpfad nicht nachverfolgt | `found` (UI) |
| 14 | Konsolidierte Spam-Report-RPCs | `reportinfra` | `SpamReportRepo` plus ein RPC pro Oberfläche (individual, group, channel-status, event, newsletter, status); Literal des Send-Pfads `unknown` | `found` |
| 15 | Clientlokal | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | OTP-Bestätigungs-Sheet, Dual-Camera-Aufnahme, paralleles Transfer-Decrypt, WAFFLE-SSO-Lifecycle | `found` (gelesen), Erreichbarkeit `unknown`, wo keine Op erfasst wurde |

Orphan-Sweep: 105 von 142 neuen Packages wurden vom ersten Clustering nicht benannt; vier waren substanziell (Zeilen 11-14), etwa 100 sind UI/Infra (`found` Namen, `inferred` Rolle).

### 3.3 Assets und Business

| Posten | Ergebnis |
|---|---|
| `assets/vmvnc/` | noVNC-Client in einer WebView; nativer Code besitzt den Socket (Tigon, `Authorization: Bearer <jwt>`) und relayt RFB über das JS-Objekt `AndroidVncBridge` (`found`); liefert Mechanismus-Details, keine Erreichbarkeit |
| `assets/versioning/phoenix-features.json` | Schema/DSL einer Rules-Engine (`pass`, `choice`, `resource`-IDs wie `send_fds_iq`, `open_bloks_screen_graphql`), keine Flag-Tabelle (`found`) |
| `npci_otp_rules.json` | indische UPI-OTP-Regex-Regeln (`found`) |
| Business 2.26.45.7 vs. Consumer 45.10 | 4281 vs. 3710 Smali-Package-Pfade; 45 Business-only-`com/whatsapp/*`-Roots (Away/Greeting/Quick-Reply, Labels-Editing, Agent-Auth, Ads-Creation, Cloud-API-Coexistence, Metabilling); React-Native- + Fresco-Stack (88 `com/facebook/react`-Verzeichnisse vs. 0 im Consumer); 215 Business-only-`facebook-schema`-Ops; identische `mex`- und `wamo`-Kataloge; 5 Business-only-Libs (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); Business-Proto bei diesem Build nicht verglichen (U22) |

### 3.4 Proto (41.6 zu 45.10)

| Metrik | 41.6 | 45.10 |
|---|---:|---:|
| Messages | 1061 | 1089 (+28) |
| Felder | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Parse-Fehler | 0 | 0 |

- Bei strukturell stabilen Messages wurde nach Normalisierung der Referenzen kein Feld hinzugefügt oder entfernt (`found`); das Wachstum ist real, aber nicht benannten Typen zuordenbar (U7).
- Eine aufgelöste Ergänzung: **13** `recentConversationsOnDemandRequest` an `peerDataOperationRequestMessage` (Host `DKo`, neue verschachtelte Klasse `L8f`), nur Primary-Device, gesteuert über eine AB-Prop, die standardmäßig aus ist (`found`). Der Extractor hatte `L8f` fälschlich als `BwaInfo` etikettiert.
- Ungelöste weiche Signale (`inferred`): Namen `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` und Enum `AudienceType` fehlen in den 45.10-Maps; innerhalb der Rauschgrenze des Matchers (U7).
- Der `FMessageStopGeneration`-Fehlerstring `promptMessageKey` fehlt in 45.10 (`found`); beste Erklärung `inferred`: Stop-Generation ist nach GraphQL gewandert (`MetaAIStopGenerationMutation` im neuen unobfuskierten `com/meta/metaai/stopgeneration/`) (U10).

### 3.5 `doc_id`-Änderungen (41.6 zu 45.10, vier Releases)

| Katalog | Anzahl | Hinzugefügt | Entfernt | Rotiert |
|---|---|---|---|---|
| `mex` | 227 zu 242 | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 zu 244 | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 Wallet (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (GenAI Imagine Video: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 zu 17 | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 zu 57 | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

Der Rotationsanteil erklärt sich durch die Lücke von vier Releases (`inferred`). Funktionsdeutungen neuer Ops sind `inferred`, sofern sie nicht in Abschnitt 3.2 nachverfolgt wurden.

### 3.6 Native Libs und Telemetrie

| Posten | Wert | Tier |
|---|---|---|
| Lib-Satz | 81 zu 84; hinzugekommen `librust.so` (5.178.480 B), `libsigmux.so` (10.008 B), `libvesta_client_jni.so` (15.888 B); keine entfernt | `found` (statischer Index) |
| Inhalt | 80 von 81 gemeinsamen Libs haben einen neuen Content-Hash; keine ist byte-identisch | `found` |
| Größenänderungen (laut Index) | `libwhatsapp.so` 13.921.640 zu 8.588.696 B; `libwhatsappmerged.so` 8.467.304 zu 6.987.832 B; `libar-bundle5.so` -2,0 MB; `libctsmarttrim-frame-based-native.so` 1.906.360 zu 263.896 B; `libexecutorch.so` +430 KB | `inferred` (Index-Größen weichen bei `libwhatsapp.so` von Device-Oracle-Größen ab) |
| WAM Daily | 218 zu 318 numerische Slots (+100 IDs, 0 entfernt); Event-Identität (ID 1158) unverändert; 96 neue IDs (269-364) lesen sich als Keystore-/Credential-Migration-Zähler, ID-zu-Name-Zuordnung mehrdeutig | `found` (Anzahl), `inferred` (`sg_*`-Block) (U8) |
| Stanza-Vokabular | `deprecated_lid_session` nicht mehr wörtlich gefunden | `unknown` (U9) |

---

## 4. 2.26.45.10 bis 2.26.49.6 (Brücken-Builds)

Für diese Builds wurden nur die MEX-Kataloge, Proto-Zahlen und der Superpack-Index verglichen; im Research archive existiert kein Package-, Manifest- oder Feature-Sweep (U5).

### 4.1 `doc_id`-Deltas pro Sprung

| Sprung | `mex` | `www` | Sonstiges | Bemerkenswerte Ergänzungen (`found`) |
|---|---|---|---|---|
| 45.10 zu 47.6 | 242 zu 247 (+5, 7 rot) | 244 zu 256 (+13, -1, 7 rot) | `facebook-schema` 17 zu 16 | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; entfernt `OrgMemberSearch` |
| 47.6 zu 48.10 | 247 zu 249 (+3, -1, 4 rot) | 256 zu 275 (+19, 11 rot) | `facebook-schema` 16 zu 17 | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (Teen-Consent); 10 `Caravan*`-Ops (Pläne, Checkout, Install-Info); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; entfernt `GetSuggestedContacts` |
| 48.10 zu 49.6 | 249 zu 252 (+3, 2 rot) | 275 zu 278 (+3, 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (Alters-Graduation, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; Rotationen konzentrieren sich auf Caravan-Pläne und Events |

### 4.2 Weitere Fakten

| Posten | Ergebnis | Tier |
|---|---|---|
| Superpack bei 47.x | auf dem Gerät dekomprimierter Pack mit 85 Libs (Pack-Marker `2.26.47.5:arm64-v8a`), genutzt zum Testen der byte-exakten Extraktion | `found` |
| Signing bei 48.10 | v1, v2, v3, v3.1 true, v4 false (keine `.idsig`), SourceStamp true | `found` |
| versionCodes | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| Proto bei 49.6 | 1087 Messages, 248 Enums, 82 `fieldN`-Platzhalter | `found` |

---

## 5. 2.26.49.6 bis 2.27.2.2 (aktuell)

Quellen: Research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, die Proto-Diffs, `native-libs/info.md` Abschnitt „2.27.2.2 update“, `Etc/dev-beta-features-2.27.2.2/`. Tabellen pro Op und pro Lib stehen in den verlinkten Reports; hier sind nur Deltas zusammengefasst.

### 5.1 `doc_id`-Änderungen (Op-Zahlen in den ausgelieferten Assets erneut geprüft: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Katalog | 49.6 | 2.27.2.2 | Hinzugefügt | Entfernt | Rotiert |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

Insgesamt 17 Rotationen. Alt-/Neu-`doc_id`-Tabellen: `WA_GRAPHQL_MEX_IDS.md` Abschnitt 4.

| Gruppe | Hinzugefügte Ops | Gate oder Deutung (Gate/Default `found`, Deutung `inferred`) |
|---|---|---|
| Gruppen- / Community-MEX | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` rotiert) | gestufter MEX-Ersatz für IQ-Gruppen-Ops; `GroupUpdateParticipantProperty` gesteuert über AB 45522 (Default false); Call-Site von `GroupRevokeAddRequests` nicht gefunden (U17) |
| AI-Sticker | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | Gate AB 41928, Default false; `ImagineSpotlightMutation` entfernt (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | Gate für den Member-Browser-Pfad AB 33864, Prod-Default false |
| Muse-Onboarding | `HatchMuseInviteCodeGetMutation` | Gate-Deskriptor 46337, false |
| Payments | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | UPI-Bill-Checkout nur Consumer; Caravan-Gate AB 39622, Default false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | FMX-Business-Holdout-Arm; Gate AB 36764, Default false |
| Account / Config | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | Settings-Badge; MobileConfig vor der Registrierung (`inferred`); Privacy-Liste des In-App-Browsers |

### 5.2 Feature-Zustand in 2.27.2.2 (alle standardmäßig aus; Server-Wert pro Account `unknown`, U18)

| Feature | APK | Neu in diesem Build | Evidenz |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 Ops; Neuheit des UI-Packages gegenüber 49.6 `unknown` (U23) | Package in beiden APKs, Gate AB 41928 |
| Caravan = „Travel eSIM“ (`com.whatsapp.caravan`, 46 Smali-Dateien) | nur C | `CaravanContractQuery`, 2 Rotationen; die 10 `Caravan*`-Ops erschienen erstmals bei 48.10 | Gate AB 39622 plus Non-Minor plus Server-Eligibility |
| Group-Muse-Agent (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 Ops; `WassCreateGroupMuseMutation` erschien erstmals bei 47.6 | Gates 33864, 37866 |
| Muse-Invite-Code und Upsell | C + B | `HatchMuseInviteCodeGetMutation`; Ablehnungsgründe wie `under_18`, `business_app`, `companion_device`, `cvm_disabled` | Deskriptor 46337 |
| Channels wandern in Chats | C + B | Client-State-Machine dokumentiert (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); Ops stammen aus 41.6 | Gate AB 38695 |
| Inkognito-Chat mit Meta AI | C + B | Zustand dokumentiert | Deskriptor 29865 |
| Business Holdouts | C + B | 2 Ops | `BizIntegritySignalsManager` |
| Smart-Glasses-Calling | C | Proto-Felder an der Wearable-`Call`-Message | Deep-Link `whatsapp://smartglasses` |

### 5.3 Proto-Deltas

Methode: namensunabhängiger Signatur-Match. Consumer: 1046 identisch, 37 geändert, 16 ungematchte neue, 12 ungematchte alte. Business: 924 / 30 / 15 / 11. Zeilen mit Map-Typ (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`) erscheinen als geändert, wenn sich die Art des Map-Holders im Extractor geändert hat; sie sind keine Wire-Änderungen, solange nicht Zeile für Zeile geprüft (`found`, Methodennotiz).

| Feld(er) | Host (2.27.2.2-ID) | Deutung | Tier |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | TEE-Cluster-Zuweisung (neuer String `tier` an der Action, Client-Enum nur `DEBUG` und `RC`), Channels-Folder-Präferenz, Listen-Zeitpläne (Mute/Hide außerhalb der Zeiten) | `found` (Felder), `inferred` (Semantik) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | Album-Gruppierungs-IDs; die Album-UI existierte bereits | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | GenAI-Response-Streaming-Metadaten (`inferred`) | `found` (Felder), Host `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | Host nicht aufgelöst | `found`, Host `unknown` (U24) |
| Agent- / Hatch-Zustand: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | Agent-State-Root- und Admission-Messages (`inferred`) | `found` (Felder) |
| Handshake- / Auth-Profil: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | nur Namen | `found` (Felder), Rolle `unknown` |
| Smart-Glasses-Calling: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; **16/17** dieselben MACs an `DAM`; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | wie aufgeführt | Wearable-Call-Engine | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | wie aufgeführt | Zähler und Flags; keine Dark-UI für den Zähler gefunden | `found` |

Obfuskierte IDs rotieren pro Build: Die obigen IDs gelten nur für 2.27.2.2 und dürfen nur über den Signatur-Diff mit 49.6-IDs verknüpft werden.

### 5.4 Native Libs (84 zu 89: 63 geändert, 20 identisch, 6 neu, 1 entfernt)

Verdikte: 20 identisch, 33 nur Rebuild, 26 minor, 4 substanziell, 6 neu (`found` für ELF-, `nm`- und `strings`-Diffs, `inferred` für Matching auf Funktionsebene). Details pro Bibliothek: `WA_NATIVE_LIBS.md` Abschnitt 3.

| Änderung | Libraries |
|---|---|
| Substanziell | `libar-bundle5.so` (etwa 24 % kleiner, Camera/IGLU-Code ausgelagert), `librust.so` (Hatch-Attestation-Verifier weg, Shortcake-Initiator/PQ-v3-JNI-API mit AAD-Binding, 538 zu 498 Exports), `libwasafe.so` (12.960 zu 21.608 B; Stub `WASafeSignalsPrepare` wurde zur VM/Emulator-Probe), `libwhatsappmerged.so` (Noise-PQ-Hybridprofil, Hatch-Noise-Auth-Labels v1 zu v2, SEV-Verifier- und Chip-Allowlist-Interface) |
| Neu | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Entfernt | `libwa_sandboxed_gifimage.so` (Grund unbekannt, U15); `libfb_sqlite_3530200.so` und `libminscompiler-jni.so` waren bei 49.6 bereits weg |
| Toolchain | viele Libs erhielten ein AArch64-BTI/PAC-`.note.gnu.property` und `bti c`-PLT-Stubs (als nur Rebuild gezählt) |
| Versions-Bumps gebündelter Bibliotheken | {fmt} v9 zu v12 (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), dav1d 1.5.1 Core, Yoga CSS Grid |

Die nativen Business-Libs bei 2.27.2.2 sind im Superpack gepackt und wurden nicht entpackt (U13).

### 5.5 Business bei 2.27.2.2

| Posten | Wert | Tier |
|---|---|---|
| Manifest-Komponenten | Consumer 1123, Business 1305; nur Business 306, nur Consumer 124 | `found` |
| Persisted-GraphQL-Ops (alle Assets) | Consumer 587, Business 793; nur Business 234, nur Consumer 28 | `found` |
| Über `A1J` gelesene AB-Codes | Consumer 4548, Business 4796; gemeinsam 4250, nur Business 546, nur Consumer 298 | `found` (Codes), `inferred` (Namen aus dem 2.26.35.8-Katalog) |
| Kompilierte AB-Default-Tabellen | identisch für jeden Code außer 45720 (nur Consumer, int 20, kein Reader gefunden) | `found` |
| Business-only-Dev-Oberfläche | React-Native-`DevSettingsActivity` (`exported=false`, kein Launcher, Bundle aus Assets geladen) | `found` |
| Business-`mex`-Asset vs. Consumer | byte-identisch bei 49.5; bei 2.27.2.2 nicht erneut verglichen (U14) | `found` / `unknown` |

---

## 6. Build-, Signing- und Channel-Fakten über die Versionen

`apksigner verify` wurde hier erneut auf der 2.27.2.2-`base.apk` von Consumer und Business ausgeführt; die 48.10-Spalte ist die frühere Verifikation des Research archive.

| Fakt | 2.26.48.10 Consumer | 2.27.2.2 Consumer | 2.27.2.2 Business | Tier |
|---|---|---|---|---|
| Verifizierte Schemes | v1, v2, v3, v3.1 true; v4 false | gleich | gleich | `found` |
| Signer, SDK 33+ | `CN=WhatsApp LLC`, Cert-SHA-256 `fb920d38...f4a6c2` | gleich | gleich | `found` |
| Signer, SDK 24-32 (v3-Lineage) | `CN=Brian Acton`, Cert-SHA-256 `3987d043...5d44` | gleich | gleich | `found` |
| Google-Source-Stamp | Cert-SHA-256 `3257d599...bd6d` | gleich | gleich | `found` |
| Debuggable / `testOnly` / geheime Dialer-Codes | n/a | false / none / none | false / none / none | `found` |
| Release-Channel | n/a | `release_channel=beta`, `app_build=beta`, About zeigt „Version 2.27.2.2 (Beta)“ | gleich | `found` |
| Kompilierte Build-Zeit / Ablauf | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 Tage) | Ablauf 06:06:54 UTC (+106 s) | `found` |
| Ablauf-Priorität | n/a | Pref `software_forced_expiration`, dann `client_expiration_time`, dann kompilierte Konstante; Server kann über Login-Reason 405 erzwingen | gleich | `found` |
| Early-Access-Opt-in | n/a | Settings-Zeile gesteuert über AB 22039 (Default false); Oxygen-Gruppe `wa_public_beta` | gestubbt | `found` |

- Kein Signing-Wechsel zwischen 48.10 und 2.27.2.2 (`found`). Zertifikate von 41.6, 45.10, 47.6 und 49.6 wurden nicht geprüft (U21).
- Gegenüber 2.25.20.83 (`app_build=release`), dessen Ablauf Basis + (90 + k) Tage mit Telefonnummern-Jitter war, hat 2.27.2.2 eine einzige Konstante 47 Tage nach der Build-Zeit (`found`, Arithmetik); die Deutung als Beta-Channel ist `inferred`.
- Der Dialog für abgelaufene Builds trägt immer einen „Leave Testing Program“-Button (`https://play.google.com/apps/testing/<package>`); der Code ist mit 2.25.20.83 gemeinsam, daher kein Beleg für einen Play-Beta-Track (`found`).
- Die Play-Installer-Prüfung (`getInstallerPackageName` gleich `com.android.vending`) speist den On-Demand-Modul-Installer; das Verhalten von Sideload-Builds ist `inferred`.

---

## 7. Überholte und korrigierte Aussagen

| Frühere Aussage | Versions-Tag | Korrektur | Wo |
|---|---|---|---|
| `hatch/cvm` ist ein PIN-geschützter virtueller Karten-Tresor | 45.10 `features.md`-Zusammenfassung | CVM ist Device-Identity-/Chip-Attestation-Recovery mit einem OPAQUE-PAKE; kein Kartenfeld | Research archive `deep-hatch-cvm.md` |
| Neue Proto-Message `BwaInfo` | 45.10-Proto-Diff | Matcher-Fehletikett; es ist Feld 13 von `peerDataOperationRequestMessage` | von Hand verifiziert, `found` |
| Chat-Theme an `BwaInfo` gebunden | 45.10 `features.md` | Querverweis entfernt; unzusammenhängend | Research archive `features.md` Abschnitt 6 |
| Meta Saves und Connection Requests sind einfaches MEX | 41.6 erster Durchgang | sechs FOA-Persisted-Queries über die WAFFLE-Bridge | Research archive `deep/meta-saves-and-connections.md` |
| `fileSize` und `thumbnail` sind Chat-Media-Felder | 41.6-Proto-Diff | Meta-AI-Agent-Context-Felder | Research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` ist eine Ergänzung von 41.6 | 41.6 | das Oneof existierte bereits in 38.10 | Research archive `deep/media-and-creation.md` |
| `p2ppills` gehört zu Payments | 41.6 erster Durchgang | Terminbuchung | Research archive `deep/payments.md` |
| Private Search ist nur nativ/TEE | 45.10 `features.md` | das Senden der Query ist eine einfache Bot-Chat-Nachricht; nur die PSI-Berechnung ist nativ | Research archive `deep/private-search-ui.md` |
| Alle 44 entfernten Packages sind Löschungen | 45.10 | mindestens 3 sind R8-Merges | Research archive `features.md` Abschnitt „removed“ |
| Proto-Message-Zahlen bei 47.6 und 48.10 spiegeln echte Änderung | 47.6, 48.10 | Decompile-Lücken-Artefakte | Research archive `NOTE.md` pro Build |

---

## 8. Querverweise

| Thema | Report |
|---|---|
| Alle `doc_id`s und die Tabellen 49.6 zu 2.27.2.2 | `WA_GRAPHQL_MEX_IDS.md` |
| Rollen pro Bibliothek und 2.27.2.2-Deltas | `WA_NATIVE_LIBS.md` |
| Beta-, Debug-, Developer- und Dark-Features von 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| Hatch/Muse-Agent, CVM/Vesta, VM-Transport | `WA_HATCH_MUSE.md` |
| Business-App-Oberfläche | `WA_BUSINESS_APP.md` |
| Usernames und Telefonnummern-Privacy | `WA_USERNAME.md` |
| Channels (Migration, Scheduling, Star Count) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| Group History, Communities, Join Approval | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Org-Accounts | `WA_ORG_ACCOUNTS.md` |
| Teen-Consent | `WA_TEEN_ACCOUNTS.md` |
| Ban-Appeal und Spam-Report-RPCs | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Meta-AI-Bot-Chat-Wire, Private-Search-Senden | `WA_META_AI.md` |
| App-State-Actions (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| Client-Integrität, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Payments, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| WAM-Telemetrie | `WA_WAM_ANALYTICS.md` |
| Interop-Gruppen | `WA_INTEROP.md` |
| Sticker | `WA_STICKERS.md` |
| Polls | `WA_POLLS.md` |
| Chat-Theme-Media-Upload | `WA_MEDIA_UPLOAD.md` |

---

## 9. Hinweise / Grenzen

- Nur statische Analyse (apktool-Smali, Assets, `apksigner`, `nm`, `strings`). Keine Zeile ist `tested`; nichts hier ist Traffic-Beobachtung.
- Obfuskierte IDs (`PXV`, `DKo`, `L8f`) rotieren pro Build und gelten nur für die daneben genannte Version.
- Die Header-Version 2.27.2.2 spiegelt die hier erneut geprüften Teile (Signing, `apktool.yml`, Asset-Op-Zahlen). Ältere Abschnitte tragen ihr Build-Tag und wurden aus Research archive-Evidenz ohne erneute Herleitung übernommen; Deep-Notes wie `acp2Setting` = 64 wurden nicht erneut gegen eine APK geöffnet.
- Verdikte zu nativen Libs auf Funktionsebene stammen aus Fingerprint-Matching (Größe, Callees, Strings) und überzeichnen die echte Änderung; ELF-Fakten sind `found`.
- 2.27.2.2-Feature-Zeilen beschreiben Code und kompilierte Defaults, nicht den Rollout. Der Server-Wert jeder AB-Prop pro Account ist `unknown`.
- Tier `found` bei aus dem Research archive stammenden Zahlen heißt, dass das Research archive es als found erfasst hat; dieser Report hat es nicht neu hergeleitet.

### 9.1 Unbekannte / nicht verifizierte Punkte

| # | Punkt | Warum offen |
|---|---|---|
| U1 | versionCode, Signing und Release-Channel von 41.6, 45.10, 47.6 | im Research archive nicht erfasst; APKs überholt |
| U2 | Builds 2.26.42.x bis 2.26.44.x und 2.26.46.x | nie analysiert; die Diffs 41.6 zu 45.10 und 45.10 zu 47.6 überspannen sie |
| U3 | Build-Zuordnung 38.10 zu 41.6 | 38.10-APK nicht auf der Platte; `inferred` aus committeter Evidenz |
| U4 | Manifest-Komponenten- und `strings.xml`-Diff 41.6 zu 45.10 | kein 41.6-Manifest und keine Ressourcen erhalten |
| U5 | Package-/Manifest-/String-Diff 45.10 zu 49.6 und 49.6 zu 2.27.2.2 | nicht ausgeführt; 2.27.2.2-Feature-Zeilen stammen aus dem Dev/Beta-Sweep, nicht aus einem Package-Diff |
| U6 | Entfernt-vs-verschoben für etwa 39 von 44 entfernten Packages (inkl. `infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*`) | keine Nachfolger-Korrelation durchgeführt |
| U7 | Zuordnung von +28 Messages und +164 Feldern (41.6 zu 45.10); vier fehlende Namen; `AudienceType` | Obfuskations-Churn, Extractor-Grenzen |
| U8 | `sg_*`-WAM-ID-zu-Name-Zuordnung (96 IDs) | Zählabweichung 97 vs. 92 |
| U9 | Fehlen von `deprecated_lid_session` bei 45.10 | Stanza-Extension-Handler nicht dekompiliert |
| U10 | Ob der Legacy-Wire-Pfad `FMessageStopGeneration` toter Code ist | Klasse aus Debug-Info nicht erreichbar |
| U11 | Host-`Message`-Feld, das das Chat-Theme-Wallpaper trägt | nicht festgenagelt |
| U12 | Wire-Primitive für Poll-Umbenennen und Option-Entfernen | Click-Dispatcher ungelöst |
| U13 | Native Libs von Business 2.27.2.2 | Superpack nicht entpackt |
| U14 | Business-`mex`-Asset bei 2.27.2.2 vs. Consumer | nur bei 49.5 verglichen; andere Business-Assets nicht verglichen |
| U15 | Warum `libwa_sandboxed_gifimage.so` verschwand | kein Nachfolger identifiziert |
| U16 | Warum `ImagineSpotlightMutation` verschwand | Umbenennung, Merge oder Server-Umzug unbestimmt |
| U17 | Call-Site von `GroupRevokeAddRequests` | kein `const-string`-Treffer |
| U18 | Server-Rollout-Zustand aller 2.27.2.2-Dark-Features | nur statisch |
| U19 | Lib-Delta 47.5 (85 Libs) zu 49.6 (84 Libs) | nicht aufgeschlüsselt |
| U20 | Direkter Proto-Diff 45.10 zu 49.6 | die Zahlen von 47.6 und 48.10 sind Artefakte; kein verketteter Delta behauptet |
| U21 | Signing-Zertifikat von 41.6, 45.10, 47.6, 49.6 | nur 48.10 (Research archive) und 2.27.2.2 (dieser Report) verifiziert |
| U22 | Business-Proto bei 2.26.45.7 | damals kein Business-Schema gebaut |
| U23 | Neuheit der UI-Packages von AI Stickers und Group Muse vs. 49.6 | nur die Ops wurden verglichen |
| U24 | Host-Klassennamen für 2.27.2.2-Proto-Felder 46-48 und 22 | in Smali nicht aufgelöst |
