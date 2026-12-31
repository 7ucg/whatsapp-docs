<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-17
**Kapsam:** Meta AI iç yapısı — JID'ler, yönlendirme, proto alanları, Hatch metadata istekleri, yanıt render'ı, Baileys neden başarısız oluyor, düzeltme

---

## 1. Meta AI teknik olarak nedir

Meta AI, özel bot JID'leriyle (server `bot`) adreslenen bir bot kişidir; normal mesaj türlerinde bot'a özel proto alanları ve `ProtocolMessage` içinde taşınan ayrı bir JSON istek kanalı ("Hatch metadata") vardır. Tüm ifadeler decompile edilmiş APK'nın statik analizine dayanır. Seviye: **found** = kodda okundu, **inferred** = koddan çıkarıldı, **unknown** = çözülmedi.

Bu raporda 2.26.26.4'te obfuscate edilmiş olan isimler (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`) kararlı referans noktalarından yeniden çözüldü; bu isimler 2.26.41.6'da aynı adlarla mevcut değil.

2.27.2.2 notu: obfuscate edilmiş id'ler yine döndü. Bu rapor 2.26.41.6 id'lerini korur; 2.27.2.2 için yeniden çözülen her id 13.1'de listelenir ve satır içinde etiketlenir. Başlıktaki sürüm yükseltilmedi: 2.27.2.2'ye karşı yeniden kontrol edilmeyen bölümler 13.6'da listelenir.

| Entity | 2.26.41.6 ismi | Rol |
|--------|----------------|-----|
| BotJid | `C24770wv` | JID sınıfı, server `"bot"`, tip 26, 1-20 karakter uzunluğunda sayısal string, başta 0 yok |
| Bot JID sabitleri | `AbstractC34361Xw` | Hatch / Fallback / LID sabitleri ve kümeleri |
| JID eşleme | `AbstractC24760wu` | bot ↔ LID eşlemesi, giden hedef dönüşümü |
| Gating | `C39311it` | JID başına feature-flag gating (`A0E(Jid)`) |
| Hatch istek yöneticisi | `HF1` (`HatchMetadataRequestManager`) | JSON istekleri, bekleyen istek map'i |
| Hatch proto builder | `Hf6` | `ProtocolMessage.aiMetadataOperation`'ı oluşturur |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | `botMetadata`'yı tutar |
| BotMetadata | `C30615DTj` | mesaj başına bot metadata'sı |
| Bot profil kaydı | `C199348dm` | isim, açıklama, persona ID string'i, thumb |

---

## 2. Meta AI JID'leri

### 2.1 Kodda bulunan JID'ler

| Sabit | Sınıf | Rol | Seviye |
|----------|-------|-----|------|
| `1807055946647697` | `C24770wv` (`bot`), `AbstractC34361Xw.A00` üzerinden | **Hatch**, birincil. Varsayılan profil **26190** flag payload'ından `C223219iv` içinde oluşturulur | found |
| `1807055946647698` | `C24770wv` (`bot`), `AbstractC34361Xw.A01` üzerinden | Fallback. 27083 flag'iyle gate'lenir (2.27.2.2'de değişti: flag gate yok, `X/0wi.A0g` bunun için true döner; bkz. 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (server `"lid"`), `AbstractC34361Xw.A02` üzerinden | `…698`'in LID karşılığı | found |
| `1807055946647696` | yok | Manus (2.26.26.4'te legacy): 2.26.41.6'da **yok** (2.27.2.2 `smali*`/`assets` içinde de hâlâ literal hit yok) | found (absent) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), ayrıca `A01` = `DeviceJid` device 0 | "Bot envelope" için session/device hedefi olarak kullanılan bot-server JID'i (CoEx v2 senkronizasyon istek handler'ı `C53148Nnt` senkron payload'ını birincil cihazına şifreler, log `coexv2 attached bot envelope`), alıcı cihaz kümelerine (`C12M`) eklenir ve retry-receipt işlemesinde (`C33020EaI`) bot gönderici olarak işlenir. Bir chat persona'sı değil | found (kullanım); bunun dışındaki amaç inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | Yerleşik varsayılan "Meta AI" profil kaydının JID'i (`C9i5.A00`: isim `Meta AI`, varsayılan tanıtım metni). Alttaki satırla birlikte bot-JID testi `AbstractC24760wu.A07`'nin üyesi | found |
| `867051314767696555` | `AbstractC24760wu.A01` (singleton küme, `C24770wv`) | `A07` bot-JID testinin ikinci üyesi (`A07(jid)` = `C24770wv`'nin `…135992`'ye eşit olması veya bu kümede olması); `A07`, `AbstractC199328dk.A00`'ı (bir JID-sınıf predikatı) besler. Bunun ötesindeki amaç çözülmedi | found (kullanım), amaç unknown |
| `17015557208` | `AbstractC24760wu.A04` | Telefon kullanıcı string'i. `A04(jid)`, `165332417282214` LID'i için veya bu telefon kullanıcısı için true; `A03` ile (herhangi bir `C24770wv` bot JID'i, veya 13135550000-13135559999 / 13165550000-13165550099 aralıklarındaki PN) birlikte `E76.A00`'da (sınıf 10 vs 1) ve `C736539v.ARO` uygunluk predikatında kullanılır. Meta AI'nin PN kimliği gibi okunur; bu iki tüketicinin bununla ne yaptığı çözülmedi | found (kullanım), amaç unknown |

`AbstractC34361Xw` içindeki kümeler: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; map `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: aynı şekil `X/1w7` içinde, `A05` iki kullanıcı string'ini tutar; diğer JID satırlarının 2.27.2.2 id'leri 13.1'de, ayrıca bir yeni JID `1273596044787272` 13.2'de.)

JID tipi: 2.26.26.4 raporu dördünü de `@s.whatsapp.net` olarak listelemişti. 2.26.41.6'da bot JID'leri `getServer() = "bot"` olan `C24770wv`'dir; grup/LID olanı server `"lid"` olan `C14080dr`'dir. `s.whatsapp.net` değil (found).

Telefon numarasından bot-FBID tablosu: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, ~200 kayıt, örn. `13135550002 → 867051314767696`). `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) tarafından kullanılır (found).

### 2.2 Yönlendirme dönüşümü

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

Found: bot JID `…698` ↔ LID `165332417282214`; telefon numaralı bot kişiler bot JID'lerine eşleşir. Metot "FBID migration'a ihtiyaç var" şeklinde assert ediyor (found).

### 2.3 `$1` eki: değişti

2.26.26.4 raporu `$1`'i yönlendirme JID'ine koymuştu ("wire format", `C1A2.A00()/A01()`). 2.26.41.6'da bulunamadı:
- Hiçbir yönlendirme fonksiyonu JID'e `$1` eklemiyor. 2.2'deki dönüşüm sade bot JID'leri üretiyor.
- `$1`, bot profil kaydında saklanan persona ID string'ine ekleniyor: `C24121Ab2`, `personaIdString = botFbid + "$1"` işlemini yapıyor; `C223219iv`, Hatch varsayılan profili için `"1807055946647697$1"`'i hardcode ediyor (found).
- O string (`C199348dm.A0A`), `C33473Ehf.A0G`'nin `BotMetadata.personaId`'ye yazdığı değer (found).

Yani `$1` hedef JID'e değil, persona ID'ye ait.

### 2.4 isMetaAI tespiti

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

Manus dalı (flag 25119) kaldırılmış. `BRD()`'nin ve capability lookup'ının (`C09L.A04`) anlamı çözülmedi (unknown).

2.27.2.2'de değişti (found): JID başına gate `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (önce capability string'i `ai_hatch_integration_enabled`, ardından önceki gibi prop **26189** = `0x664d` kontrol edilir). Fallback `…698` ve LID `165332417282214` → flag veya capability lookup'ı olmadan `true`; 2.26.41.6'daki `ai_maiba_wass_migration_receiving_enabled` / 27083 koşulu bu metotta yok. `ai_maiba_wass_migration_receiving_enabled`, feature-string listesine (`X/Pef`) koşulsuz eklenir.

---

## 3. Feature Flag'ler

| Flag ID | 2.26.41.6'daki kullanımı | Seviye |
|---------|------------------|------|
| **25119** | Sadece flag tablolarında görünüyor (`C06510El`, varsayılan `false` olan `C08J`). Okuyucu bulunamadı. Eski isim `ai_bot_integration_enabled` string olarak bulunamadı (2.27.2.2: hâlâ sadece tabloda, string hit yok) | found |
| **26189** | `C39311it.A02()` içinde Hatch gate'i. Varsayılan `false` (`C08J`) (2.27.2.2: gate `X/0wi.A07()`, aynı prop `0x664d`) | found |
| **27083** | `C39311it.A0E()` içinde Fallback / LID gate'i. Varsayılan `false` (2.27.2.2'de değişti: sadece tabloda, okuyucu yok; gate artık bunu kullanmıyor, bkz. 2.4) | found |
| **26190** | Varsayılan Hatch profili için JSON config (`name`, `description`, `profile_thumb`), `C223219iv` içinde okunuyor (2.27.2.2: `X/389` içinde okunuyor, orada ayrıca `1807055946647697$1` hardcode edilmiş) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. True olduğunda `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) capability'si Hatch'e bildirilir (bkz. 5); `A05` ayrıca connector telemetri/UI'ını gate'ler (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: isim `ai_hatch_connectors_enabled`, gate `X/0wi.A0E()`, bkz. 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77)'yi bildirir; ayrıca connector kullanılabilirliğini gate'ler (`AbstractC26695Bhv`) (2.27.2.2: isim `ai_hatch_secure_credentials_enabled`, gate `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. `HATCH_ARTIFACT_CARD_ENABLED` (79)'u bildirir; ayrıca `HatchSpacesSync` ve `C7WL` tarafından okunur (2.27.2.2: isim `ai_hatch_space_enabled`, gate `X/0wi.A0a()`) | found |

`ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` string'leri flag ismi değil. Bunlar, 26189 / 27083 flag'lerinden `C25056AqU` içinde oluşturulan bir feature-string listesinin girdileri (`username_supported`, `post_status_in_companion`, ... yanında); `ai_fbid_migration_receiving_enabled` koşulsuz eklenir. Listenin alıcısı ve amacı doğrulanmadı.

---

## 4. Proto Alanları

### 4.1 Message (`C30628DTw`) üst seviye

| Alan | Numara | Tip | Kullanım |
|------|--------|-----|-----|
| `botInvokeMessage` | **67** | `BD2` (tek alan `message` = 1) | Bot için sarmalanmış giden mesaj; `F2K`, `C33284Eea` içinde set edilir |
| `botTaskMessage` | **100** | `BD2` | Bot task |
| `botForwardedMessage` | **104** | `BD2` | `richResponseMessage` içeren bir mesajı sarmalar; `F3E` içinde set edilir |
| `richResponseMessage` | **97** | `DSY` | AI yanıtı. Alanlar: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: sınıf `C7wZ`, aynı numara 97; `contextInfo` **4** de bildirilmiş ve `field1` = enum `AIRichResponseMessageType`, değerler kurtarılamadı) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Mevcut |
| `botGroupParticipantMessage` | **137** | `BD2` | Mevcut |
| `messageContextInfo` | **35** | `C30624DTs` | `botMetadata`'yı taşır |
| `protocolMessage` | **12** | `BD3` | `aiMetadataOperation`'ı (31) taşır |

Alan **77**, `commentMessage`'dir, `richResponseMessage` değil (2.26.26.4 raporunda 77 vardı; bu build için yanlış ve ayrı richResponseMessage araştırmasıyla uyumlu: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 ve `ProtocolMessage.aiMetadataOperation` 31, 2.27.2.2 proto'sunda yeniden okundu; `botInvokeMessage` vb. `FutureProofMessage`'dır (tek alan `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), ContextInfo değil

2.26.26.4 raporu bunları ContextInfo alanları olarak listelemişti. 2.26.41.6'da bunlar `WebMessageInfo` üzerinde:

| Alan | Numara | Tip | Kullanım |
|------|--------|-----|-----|
| `botMessageInvokerJid` | **58** | string | `C34385EwW` içinde `C0DZ.A09(userJid)`'den (invoker'ın birincil cihaz kullanıcısı) set edilir |
| `isSupportAiMessage` | **70** | bool | Mesaj `268435456` flag bitine sahip olduğunda ve bir kontrol geçtiğinde `C34378EwP.C57` içinde set edilir; `C59` içinde geri okunur. `is1PBizBotMessage` (**56**) ile birlikte |
| `supportAiCitations` | **72** | repeated message | Alıntılar |
| `botTargetId` | **73** | string | Client'ta writer yok: `botTargetId_`, sadece constructor varsayılanı ve `C30626DTu` şema tablosunda görünür, başka hiçbir yerde atanmaz (full-source grep) |
| `agentId` | **47** | string | Mevcut, analiz edilmedi |

2.27.2.2: aynı numaralar ve tipler 2.27.2.2 proto'sunda `DAr` üzerinde (`WebMessageInfo`: `key` 1, `message` 2); `agentId` 47 ve `is1PBizBotMessage` 56 da orada (found). Bu WebMessageInfo alanlarının wire üzerinde görünüp görünmediği ve nasıl göründüğü doğrulanmadı (unknown). "Tüm Meta AI mesajları için `true`" iddiası desteklenmiyor: bu, mesaj flag'ine göre set ediliyor, koşulsuz değil.

### 4.3 MessageContextInfo (`C30624DTs`)

| Alan | Numara | Tip |
|------|--------|-----|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Alan | Numara | Tip | Kullanım |
|------|--------|-----|-----|
| `personaId` | **2** | string | Bot profil kaydından (`C199348dm.A0A`), örn. `1807055946647697$1`. Sabit bir `"meta_ai"` değil |
| `pluginMetadata` | **3** | `DTL` | Plugin config |
| `invokerJid` | **5** | string | Invoker |
| `aiConversationContext` | **20** | bytes | Konuşma durumu |
| `botResponseId` | **26** | string | Yanıt ID'si |

Mevcut diğer alanlar (isimler `*_FIELD_NUMBER`'dan, tipler okunmadı): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Bu listeden sonra eklenenler (2.27.2.2 proto, `C0257DAw`, found): `interjectionMetadata` 45 (2.26.49.6'da zaten vardı; ilk sürüm kontrol edilmedi), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (enum `DdE`, değerler kurtarılamadı). 46-48, 2.26.49.6'dan beri yeni; Business build'i aynı üçünü kazandı. `streamPhase`'in anlamı ve `morePartsExpected`'in sunucu davranışı unknown; streaming rich response'larla bağlantı sadece isimlerden inferred. 2, 3, 5, 20, 26 alanları 2.27.2.2'de numara ve tiplerini korur.

`personaId`, `C33473Ehf.A0G` içinde doldurulur; profilin persona string'i yoksa erken döner.

### 4.5 PluginMetadata (`DTL`)

| Alan | Numara | Tip | Değer |
|------|--------|-----|-------|
| `provider` | **1** | int32 | Provider ID |
| `pluginType` | **2** | enum `C4E0` | Aşağıya bakın |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

2.27.2.2'de değişti (found, smali `X/D9x`, enum'lar `X/Dbp`, `X/2AW`): alan 2 `pluginType` (ve `parentPluginType` 11), sadece `REELS` = 1 ve `SEARCH` = 2 içeren bir enum'a karşı doğrulanır; alan 1 `provider`, serbest bir int32 değil, enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}'tür. Mesajda ayrıca `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9 var. Bu nedenle aşağıdaki 18 değerli liste `pluginType` için geçerli değil: o liste ile bu alan arasındaki bağlantı kaldırıldı (araştırma arşivi bu isimleri farklı bir enum'a izliyor). 2.26.41.6 okuması olarak korunuyor:

`C4E0` sabitleri (değer = constructor ordinal; proto numarasına eşit olması inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. Eski 8/9/15 değerleri değişmedi; enum daha büyük. (Yukarıdaki 2.27.2.2 paragrafıyla geçersiz kılındı.)

### 4.6 Action oneof (`C61331Rfl`, case enum `EnumC61601RkN`)

| Numara | Case | Seviye |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

Bu düz bir değer enum'u değil, action alanlarının bir oneof'u. Nereye gömüldüğü izlenmedi (unknown). 2.27.2.2: dört isim hâlâ mevcut (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` `X/Xvt` ve `X/Y9C` içinde, `ACTION_NOT_SET` `X/Y9C` içinde); numaralar yeniden okunmadı.

### 4.7 AI metadata operation (Hatch taşıyıcısı)

| Mesaj | Alan | Numara | Tip |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

2.27.2.2'de şekil değişti (found, proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` artık bir oneof `operation` { `C7wA` = 1 }, `C7wA` bir oneof `event` { `C8G6` (enum tipi) = 1, `C7w4` = 2 }; 2.26.41.6'daki `serverEvent` ismi kurtarılamadı (extractor `operation__1`/`event__1`/`event__2` gösteriyor).

---

## 5. İstek Protokolü (Hatch metadata)

İstekler `HF1` (`HatchMetadataRequestManager`), coroutine sınıfı `HatchMetadataRequestManager$sendRequest$2` tarafından oluşturulur. JSON zarfı 2.26.26.4'ten farklı: `method` ve `params`, `payload` altına yerleştirilmiş. 2.27.2.2: yönetici, obfuscate edilmemiş `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager`'dır (smali_classes12); `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` zarf literal'leri yeniden doğrulandı (builder `X/O4A`).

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

`params` ve `accepts_encoding` opsiyonel (found). İstek ID'si JSON içinde değil; `BB2.requestId`'dir (`C20F.A0x()`'ten rastgele bir string).

Gönderim yolu (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Bekleyen istekler: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) ve `HF1.A03` (requestId → `GuR`). İkisi de `finally` içinde temizlenir (2.27.2.2'de değişti: iki `ConcurrentHashMap` hâlâ var, `A03` (→ `X/NQx` istek başına durum) ve `A04` (→ `X/0P3` bekleyen girdi), ama tamamlanma `NQx` flag'ini set eder ve sadece `A04`'ten siler; `A03` üzerinde `remove` bulunmadı, silmenin başka yerde olup olmadığı unknown). 2.26.26.4 raporu sadece bir map'i `A02` olarak adlandırmıştı.
- Timeout: `GDB.A00` döner ve `HatchMetadataRequestManager/sendRequest timed out method=` log'unu yazar (2.27.2.2: o log string'i `X/OvH` içinde).
- `C37393GKy`'ye geçirilen `138` tamsayısı çözülmedi (unknown).
- Taşıyıcı, düz bir chat mesajı değil, `ProtocolMessage.aiMetadataOperation`'dır (alan 31) (değişti).
- `com.whatsapp.bot.infra.message.aimetadata` paketi `Ideas*Wire` / `Idea*Wire` sınıflarını içeriyor (found). Bunların metot isimleriyle ilişkisi sadece inferred; metot isimleri enumere edilmedi.
- `A04`'ü tamamlayan alım tarafı izlenmedi. Bir yanıtın `requestId`'ye eşleştirilmesi, `A04` map'inden ve `BB2.requestId`'den inferred. 2.27.2.2 alım tarafını ekler (found, `X/OXp`): `status`, `method`, `error`, `error_code` içeren mesaj tipi `res` ve `name`, `ts_ms`, `seq` içeren tip `event`; 60000 byte'ı aşan bir payload atılır (log `payload over 60000 bytes; dropping`). Event isimleri (enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. 60000 byte sınırının ve `gzip`'in 2.27.2.2'de yeni olup olmadığı unknown (2.26.41.6 karşılaştırması yok).

**Özel XMPP namespace yok** iddiası: izlenen yolda `w:ai` / `wa:ai` işlemesi görülmedi; mutlak olarak tüketici bir inceleme yapılmadı, yokluğa dayalı.

**Capability bildirimi (found, `C33284Eea`; 2.27.2.2: builder `X/DCv.CeM`, enum `X/2Aa`, bkz. 13.3):** hedef Hatch JID'i `…697` (`AbstractC34361Xw.A00`) olduğunda ve bir gate geçtiğinde client, `DPJ`'yi (tek repeated enum alanı `capabilities` = 1, değerler `EnumC32144E2q`) oluşturur ve `C33473Ehf.A06`, giden mesajın `BotMetadata.capabilityMetadata` (13) alanına, cihazın `TimeZone` ID'siyle birlikte `BotMetadata.timezone` (8) = değerini kaydeder. Gate'e göre eklenen capability'ler:

| Gate | Capability (enum numarası) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

Numaralar, enum'un ikinci constructor argümanıdır; bunların proto numaralarına eşit olması inferred (altı numaranın hepsi 2.27.2.2 `X/2Aa` içinde yeniden okundu: 72, 76, 77, 78, 79, 81, değişmedi). Enum ayrıca rich-response capability'lerini listeler (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**İstek örnekleri (found, `params` anahtarları çağrı noktalarında okundu; hedef, çağrı noktası konuşma JID'ini kullanmıyorsa Hatch JID'i `…697`'dir):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (2.27.2.2'de değişti: `ideas.detail` literal'i bulunamadı; idea kartları `HatchIdeasApiImpl`/`HatchIdeasVmClient` üzerinden `GET /api/idea-cards?iconPalette=color` ve `/api/idea-cards/<id>` ile alınıyor; bu VM taşımasının Hatch metadata kanalı üzerinden gidip gitmediği unknown) |
| `ideas.execute` | `HatchIdeasManager$execute$job$1` içinde oluşturulur (anahtarlar okunmadı); `onPart` callback'i eklenir (2.27.2.2: literal `X/QzQ` içinde, aynı sınıfta anahtarlar `selectedItems`, `ideaCardId`, `locale`; her birinin rolü izlenmedi) |
| `ideas.complete_all` | JSON'a serialize edilen `IdeasCompleteAllParamsWire`; `onPart` callback'i eklenir (2.27.2.2'de değişti: `ideas.complete_all` literal'i ve `IdeasCompleteAllParamsWire` string'i bulunamadı) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` sadece boş değilse) (2.27.2.2: `HatchApprovalDecider$decide$1` ayrıca `credential_id` yazar; ne zaman yazıldığı izlenmedi) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

`BB2.data` içindeki byte'ların şekli (found şekil, örnek değerler):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding`, sadece çağıranın `acceptsGzipResponse`'u true olduğunda yazılır; `params` sadece null değilken. `onPart` callback'i, sadece çağıran bir callback geçirdiğinde `A03`'e kaydedilir.

**Bota chat mesajı (found parçalar):**
- Giden `Message`, `Message.botInvokeMessage` içinde yeniden sarmalanır (`F2K`, `C33284Eea`), sarmalayıcı `BD2`, mesajı 1 numaralı alanda tutar. `F2K` içinde sarmalama, `C13S.A00()` false olduğunda, mesajın `A10`'u false olduğunda veya flag **10646** açık olduğunda atlanır (mesaj doğrudan set edilir) (found). 2.27.2.2: aynı üçlü test `X/Emr` içinde (`X/18n.A00()`, mesaj flag'i `A11`, prop `0x2996` = 10646 kapalı olmalı), hemen `botInvokeMessage_` set edilmeden önce.
- `BotMetadata`, `C33473Ehf.A0E` / `A0G` tarafından oluşturulur. `A0G`, hedef bot JID'i için profil kaydını bulur (`C199358dn.A06(userJid)`, persona string'i `C199348dm.A0A`); o string boşsa metot bot metadata'sını yazmadan döner, aksi halde `personaId`'yi (2) ve, varsa, `suggestedPromptMetadata`'yı (4) ve diğer alt mesajları set eder. Persona string'i, profil kaydı oluşturulduğunda saklanır (`C24121Ab2`, `<id>$1` oluşturur; `C223219iv`, Hatch için `1807055946647697$1`'i hardcode eder; 2.27.2.2: hardcode edilmiş `1807055946647697$1` `X/389` içinde, builder `C24121Ab2` yeniden çözülmedi). `messageContextInfo`'nun dış `Message`'a mı yoksa `botInvokeMessage` içindeki mesaja mı yerleştiği çözülmedi.
- `botMessageInvokerJid` / `isSupportAiMessage`, D36 hook'ları (`C34385EwW`, `C34378EwP`) tarafından `WebMessageInfo` üzerinde set edilir.

---

## 6. Yanıt Protokolü

### 6.1 Taşıma

2.26.26.4'te belirtildiği şekliyle doğrulanmadı ("normal messages with `hatchMetadataSync` bytes", sınıf `Azz`). Found: `hatchMetadataSync`, `ProtocolMessage.aiMetadataOperation` içindeki `C25754B9o`'da yaşıyor. Hatch yanıtları muhtemelen aynı yoldan gelir ve `requestId` ile eşleşir (inferred). Hatch istekleri metot çağrılarıdır; normal chat yanıtlarının yolu olduğu gösterilmedi.

### 6.2 Streaming / chunk'lar: açıklanan şekilde desteklenmiyor

2.26.26.4 tablosu (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) tek bir Meta AI streaming mekanizması olarak 2.26.41.6'da desteklenmiyor:

| Alan | 2.26.41.6'da nerede |
|------|--------------------------|
| `chunkOrder` | `C25834BCt` alan **7** (history-sync bildirimi, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) ve `C25838BCy` alan **5** (history sync) |
| `isLastChunk` | `C55285Ou6` alan **8** (`attestationBundles`, `teeModelConfig`, `violationSignal` içeren mesaj; TEE ile ilgili) |
| `streamingSidecar` | görüntü/video/ses mesajlarında alan **18** (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | proto alanı olarak bulunamadı |

2.27.2.2 yeniden kontrolü (found): `chunkOrder` hâlâ sadece `HistorySyncNotification` (7) ve bir history-sync payload'ında (`DAY`, 5); `isLastChunk` sadece `C0479PYe` (8) üzerinde; `streamingSidecar` 18 medya mesajlarında; `clientStreaming`/`serverStreaming` hiçbir 2.27.2.2 proto mesajında yok (smali: sadece `DescriptorProtos$MethodDescriptorProto`). Yeni `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) bu konuya yakın tek response-part alanlarıdır; anlamları unknown (bkz. 4.4).

Meta AI yanıtlarının chunk reassembly'si bulunamadı. Hatch için var olan: `GuR(method, onPart)` — istek başına bir `onPart` callback'i (found); bunun kısmi sonuçlar taşıdığı isimden inferred.

### 6.3 Rich response (alan 97)

`richResponseMessage` (`DSY`) = `Message` üzerinde alan **97**. Render sınıfları mevcut: `AiRichResponseFooterView` ve `UnifiedResponseActionHandlerFactory` (paket `com.whatsapp.conversationrow.botrichresponse`) (found). Alıntılar: `WebMessageInfo.supportAiCitations` (72). İçerik tipleri (görseller, tablolar, kod) burada yeniden doğrulanmadı; ayrı richResponseMessage araştırmasına bakın.

### 6.4 Yazıyor göstergesi

Giden (found, `C199098dN.A01`, log `HandleMeComposing/handleComposing`): standart XMPP chat state, kodda okunan özel bir namespace yok.
- Düz durum (bahsedilen bot yok, veya varsayılan olana çözülen bir bot JID'i): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Chat'te bahsedilen bot: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- IQ-tipi int 4 ile `C10140Tq.A0X` üzerinden gönderilir. (2.27.2.2: `X/Ar4` / `X/Ar5`, `HandleMeComposing/...` log string'lerini ve `chatstate`, `composing`, `paused`, `to`, `media` (değerler `audio` ve `sticker`) ve `jid` özniteliğiyle `bot` literal'lerini taşır; `sticker` media değeri 2.26.41.6 açıklamasında yok. Gelen handler `C40511kx` yeniden çözülmedi.)

Gelen (found, `C40511kx` stanza handler'ı): bir `composing` alt öğesine sahip `<chatstate>` (opsiyonel `media`), `from`/`participant` ile genel composing callback'ini çağırır; `paused`, paused callback'ini çağırır. Bu handler'da bota özel bir dal bulunamadı, bu nedenle bir bot-JID `composing`'i herhangi bir kişiyle aynı yoldan geçer (inferred; sunucu tarafı bir bot typing stanza'sı gözlenmedi). `BotMetadata.progressIndicatorMetadata` (12) ve `PROGRESS_INDICATOR` capability'si ayrı bir mesaj içi progress mekanizması olarak mevcut (sadece isimler, izlenmedi).

### 6.5 Bot profil senkronizasyonu

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`), `A03()` içinde `BotProfileForChatListWorker`'ı planlar: `BotProfileSyncManager` etiketli, `setBackoffCriteria(policy, 1, MINUTES)` ve bir kısıt (tip değeri çözülmedi) içeren bir WorkManager isteği. 1 dakika bir retry **backoff**'udur, bir periyot değil (2.27.2.2: `MINUTES` ve `1` ile builder çağrısı ve `BotProfileSyncManager` etiketi `BotProfileSyncManagerImpl` içinde; builder metodu obfuscate edilmiş olduğundan "backoff" çağrı şeklinden okunur, inferred). 2.27.2.2: `BotProfileForChatListWorker`, önbelleğe alınmış profili `0x5265c00` ms'den (24 sa; log `bot profile is fresh`) genç olan bir bot'u atlar (found). 2.26.26.4'teki "her ~1 dakikada bir" desteklenmiyor (değişti). `A02(groupJid, userJid)`, tek bir profil ister (`requestBotProfileResult`). Normal roster senkronizasyonunun bir parçası değil (değişmedi).

Profil kaydı `C199348dm`: bot tipi (`C1XY`), jid, görünen ad (`A09`), açıklama (`A07`), persona string'i (`A0A`), thumb'lar, zaman damgası.

### 6.6 Bot tipi string'leri

`C718732k.A00(String)` eşlemesi: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; başka herhangi bir şey `AnonymousClass399(str)` olur. Bunlar bot-tipi etiketleridir (UI filtrelerinde de kullanılır), `BotMetadata.personaId` değerleri değil (found). 2.27.2.2: eşleyici (`X/3Kf`) ayrıca `group_muse`, `warp` ve `caravan`'ı listeler; 2.26.41.6'da var olup olmadıkları kontrol edilmedi (yukarıdaki liste orada okundu).

---

## 7. Depolama

- `MetaAiMemoryStore`: 2.26.41.6'da bu isimde sınıf yok. Bulunan karşılığı, `C23621AHm` şema sınıfı tarafından oluşturulan `meta_ai_memory` tablosudur (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, `memory_content` üzerinde `meta_ai_memory_memory_content_index` indeksi. Hangi veritabanı dosyasının bunu tuttuğu çözülmedi. (2.27.2.2: aynı tablo, sütunlar ve indeks, şema sınıfı artık `X/CNw`; sesli arama disclosure pref'i `meta_ai_memory_disclosure_seen` `X/EXG` içinde; `MemoryDeprecatedActivity` hâlâ mevcut.) İlgili (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; isim "deprecated" diyor), SharedPrefs `meta_ai_memory_disclosure_seen` (sesli arama tasarım ekranı, `C29434Cpx`), capability enum'ları `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), ve `BotMetadata.memoryMetadata` (15).
- SharedPrefs anahtarı `"meta_ai_forward_disclosure_seen"`: mevcut, boolean, `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) için `C230589xr.A03` içinde okunuyor (found). 2.27.2.2: anahtar `X/4sj` içinde ve bottom sheet'te mevcut (paket artık `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: `com.whatsapp.metaai.incognito.infra`'da mevcut (found; 2.27.2.2'de hâlâ mevcut).
- `msgstore.db` dışında ayrı Meta AI chat depolaması (2.26.26.4, yeniden doğrulanmadı): chat-store sınıfı bulunamadı; `meta_ai_memory` sadece hafıza bilgilerini tutuyor, bu yüzden iddia ne destekleniyor ne de çürütülüyor.

### 7.1 Private Search, bir bot-chat thread türü olarak (2.26.45.10'da yeni, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` ve `TURN_ON_PRIVATE_PROCESSING` literal'i (`X/4Q5`) hâlâ mevcut. `PsiSearchManager`, 2.27.2.2'de bir dosya adı değil (obfuscate edilmiş bir id'ydi, `LX/JjA`, yeniden çözülmedi).

Yeni sınıflar (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Sınıf | Rol |
|-------|-----|
| `PrivateSearchSessionManager` | Tek aktif/en son Private Search thread'ini takip eder; daha yeni bir aramanın üzerine yazdığı bir thread'i devam ettirmeyi reddeder |
| `PrivateSearchThreadsManager` | `PRIVATE_SEARCH` türünde bir bot thread'i oluşturur; `LX/1gu`'yu extend eder, yukarıdaki `IncognitoAiThreadsManager`'ın zaten kullandığı aynı `BotThreadsManager` base'i |
| `PsiSearchManager` (obfuscated `LX/JjA`) | Sorgu gönderme/takip ("echo") akışını yönetir |
| `PsiSearchDialogFragment` | Dialog UI; `"TURN_ON_PRIVATE_PROCESSING"` değerinde bir `"kind"` argümanı, Private Processing opt-in gate'ini inline olarak gösterir |
| `PsiSearchUnifiedResponseRenderer` | Bot'un yanıtını render eder |

Private Search, yeni bir ağ ilkeli değil, bir **bot-chat thread türü** daha olarak uygulanıyor. `PrivateSearchThreadsManager`, paylaşılan bot-thread constructor'ını `LX/1gv;->A00(LX/2p4, ...)`'i, 5 değerli bir enum olan `LX/2p4` ile çağırır: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (2.27.2.2'de değişti: enum `X/4Ra` ve altıncı bir değeri `WARP_STANDALONE_CHAT` var; ilk beşi ordinal'lerini korur). `PsiSearchManager`, göndermeden önce bir thread'in türünü bu ayırt ediciye karşı yeniden doğrular; boş bir sorguyu veya `PRIVATE_SEARCH` olmayan bir thread'i reddeder.

**Sorgu gönderme yolu (found).** `PsiSearchManager.onEchoSelected`, giden mesajı diğer chat gönderimlerinin kullandığı aynı genel mesaj-oluşturma yardımcısı `LX/D1D;->A05(...)` üzerinden oluşturur, ardından sonucu sıradan giden-mesaj kuyruğu (`LX/JjA;->A0H:LX/0JB;->D2A`) üzerinden gönderir. Bu yolda hiçbir yerde GraphQL/MEX/IQ çağrısı görünmüyor — bu, §11'de ("Bota chat mesajı") belgelenen aynı `botInvokeMessage` (alan 67) sarmalama-ve-bot-JID'ine-gönderme mekanizmasıdır, burada yeniden türetilmeden aynen yeniden kullanılmıştır.

**Native kalan kısım (çapraz referans).** Sorguya gerçekten yanıt veren PSI/TEE alım hattı — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (`wa_search` client tool'u), `IplsdHandshakeExecutor`, native `libpsi.so`/`libxplat_psi.so` destekli — 2.26.41.6'dan değişmemiştir; bunların hiçbiri, sadece giden mesajı oluşturan ve yanıtı render eden yukarıdaki beş sınıf tarafından dokunulmaz. Native `libpsi.so`/`libxplat_psi.so` yüzeyinin kendisi araştırma arşivina havale edilmeden aşağıda (§7.1a) yeniden türetilmiştir.

#### 7.1a PSI native kütüphane yüzeyi (libpsi.so / libxplat_psi.so çapraz referans, 2.26.36.1, found)

**Terminoloji düzeltmesi.** Buradaki `PSI`, kriptografik *Private Set Intersection* **değildir**. Demangled C++ sembolleri `meta::gen_ai::psi::PSI`'ye çözülür — kullanıcının kendi mesajlarını yerel olarak indeksleyen ve getiren/sıralayan, (her ikisi de ExecuTorch üzerinden çalışan) bir embedding modeli ve ayrı bir ranker modelinden oluşan **cihaz üzerinde semantik mesaj indeksi**. Bu, Meta-AI-over-your-chats / Private Search'ün (yukarıdaki §7.1) ardındaki RAG tarzı, cihaz üzerinde alım katmanıdır. `psi`'yi set intersection değil, *Personal/Private Semantic Index* olarak okuyun.

**`libxplat_psi.so` (found, demangled sembollerden API-complete).** `meta::gen_ai::psi::PSI` sınıfında 28 export edilmiş metot:

| Grup | Metotlar |
|------|----------|
| Construction/config | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Embeddings | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Index | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Retrieval/rank | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Model metadata | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (cihaz üzerinde ML runtime'ı), ayrıca `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2`, eşzamanlılığa karşı korunuyor (string: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** İnce bir JNI sarmalayıcı, 101.576 byte, sadece `JNI_OnLoad`'u export ediyor. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; yukarıdaki aynı `meta::gen_ai::psi::PSI::*` yüzeyini yeniden export eder ve her çağrıyı `libxplat_psi.so`'ya iletir. Bu, Java/Kotlin `TeeClientToolOrchestrator`/`PsiSearchToolHandler` katmanının çağırdığı native giriş noktasıdır.

**2.27.2.2 güncellemesi (found, araştırma arşivi `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` 80.512 B (yukarıdaki 101.576 B, 2.26.36.1 çıkarımına aittir; 2.26.49.6'da 80.168 B), hâlâ tek export `JNI_OnLoad`, aynı 4 NEEDED, aynı import'lar: sadece yeniden derleme. `libxplat_psi.so` 189.320 B, hâlâ 28 export; NEEDED 7 girdi (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; yukarıdaki 4'lü liste 2.26.36.1 durumudur). Küçük değişiklik: bir Latin-aksan katlama yardımcısı, BERT tarzı bir WordPiece sözlük kontrolünü (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) besler (amaç inferred). Java yükleyici `com/meta/genai/psi/PSI` `libpsi`'yi yükler; `X/0EB`, `libxplat_psi`'yi yükler.

**Kanıt.** Her iki `.so` dosyasının `nm -C`/`readelf` statik analizi, 2.26.36.1 çıkarımı (gitignore'lanmış binary) — API/amaç, demangled semboller + string'lerden **found**'dır; hiçbir şey runtime'da test edilmedi.

**Unknown.** Diskteki indeks formatı, ANN/alım algoritması ve embedding/ranker model mimarileri **unknown** — model indirilen bir asset ve fonksiyon gövdeleri decompile edilmedi (demangled API, belgelemenin kapsamını oluşturuyor). Her iki `.so`'nun da runtime enstrümantasyonu (Frida veya başka bir yöntemle) yok; yukarıdaki API'nin hiçbiri `tested` değil, sadece `found`.

**Erişilebilirlik hükmü: erişilebilir gönderim, erişilemez değer.** Arama başlatma gönderimi, Meta AI chat'in zaten (§8, §11) erişilebilir olduğu tam anlamda erişilebilirdir — yenilmesi gereken bir şey yok. Erişilemez olan şey, özelliğin gerçek gizlilik koruyucu değeridir: yerel chat veritabanı üzerindeki cihaz-üstü PSI araması ve attested-enclave gidiş-dönüşü native'dir ve giden `Message`, önceden hesaplanmış hiçbir PSI materyali taşımaz. Private Search bot JID'ine düz metin gönderen bir üçüncü taraf client, WhatsApp'ın kendi private-search semantiği değil, sunucu tarafı bot'un PSI'lenmemiş bir düz metin sorguyla ne yaptığını alır (unknown, her iki yönde de doğrulanmadı).

### 7.2 Durdurma-üretimi wire-message yolundan taşındı (2.26.45.10'da yeni)

`promptMessageKey` hata string'i (2.26.35.8'den beri mevcut, `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, tip 26'ya bağlı), 2.26.45.10'daki tüm 14 DEX dosyası boyunca **sıfır hit** veriyor (found, kapsamlı string taraması). Altta yatan alan `extraJson_`, `LX/DHC;` (`ProtocolMessage` barındıran sınıf) üzerinde hâlâ bildiriliyor ama sadece o sınıfın kendi alan bildiriminde ve reflection dizisinde referans alınıyor — ne getter var, ne de uygulamada başka bir sınıf bunu okuyor (found). D8, bu build'de debug bilgisini tamamen sıyırdı (`classes6.dex`'teki 34.255 metotta sıfır kurtarılabilir `DBG_SET_FILE` dosya adı), bu nedenle `FMessageStopGeneration`'ı eskiden destekleyen obfuscate edilmiş sınıf debug metadata'sından sabitlenemedi; onun için üç `.kt` dosya adı string'i, erişilebilir kod olarak değil, sadece yetim string-pool girdileri olarak hayatta kalıyor (found).

Bunun yerine bulunan: `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)`'ı bir Pando GraphQL mutation'ı `MetaAIStopGenerationMutation`'ı (op `xfb_genai_stop_generation`) tetikleyen, **obfuscate edilmemiş** yeni bir sınıf `com/meta/metaai/stopgeneration/data/StopGenerationRepository`, alanları `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, generic string-anahtarlı olmayan null-kontrolleriyle (`LX/00m;->A09`) doğrulanıyor — `promptMessageKey` tarzı hata metni yok.

2.27.2.2 yeniden kontrolü (found): `StopGenerationRepository` ve `xfb_genai_stop_generation` op'u hâlâ orada (`xfb_genai_stop_generation` literal'i `X/9j9` içinde; mutation adı `X/8iz` ve `X/9j9` içinde); `promptMessageKey`, `smali*`/`assets` içinde sıfır hit veriyor. Kalıcı id `MetaAIStopGenerationMutation` = `25449755391321783` (şema `whatsapp`), `assets/whatsapp-android_client-persist.json` içinde (shipped asset içinde found; canlı sunucuda hiç test edilmedi). `AI_STOP_GENERATION_ENABLED` (70) capability'si capability enum'unda mevcut (13.3).

En iyi açıklama (**inferred**, kanıtlanmadı): durdurma-üretimi, eski wire-message kontrolünün yerinde yeniden adlandırılması yerine, bu surface için bu GraphQL mutation'ına taşındı. Eski `protocolMessage`/tip-26/`extraJson_` yolunun artık dead code mu olduğu, eski client uyumluluğu için mi tutulduğu, yoksa izlenmeyen bir çağıran tarafından hâlâ erişilebilir mi olduğu **unknown** — bu build'de hiçbir çağıran bulunamadı, ama tek-DEX statik bir tarama kaldırıldığını kanıtlayamaz.

---

## 8. Baileys neden yanıt almıyor

Tüm satırlar **inferred**: client'ın gereksinimlerinin bir üçüncü taraf gönderme yoluyla statik karşılaştırması; canlı test yok.

| Sorun | 2.26.41.6'daki temel | Seviye |
|-------|--------------------|------|
| Yanlış hedef JID tipi | Bot JID'leri `s.whatsapp.net` değil, server `bot`'u (`C24770wv`) kullanır; telefon-numarası bot'ları bir PN→FBID tablosu üzerinden eşlenir | found (JID sınıfı), inferred (etki) |
| Yönlendirme JID'inde `$1` | Mevcut değil. `$1`, persona ID string'inde | found |
| Eksik `botInvokeMessage` sarmalayıcısı | Client, giden `Message`'ı alan 67'de sarmalıyor (`F2K`) | found, gereksinim inferred |
| Eksik `messageContextInfo.botMetadata` | Client, `personaId`, `invokerJid` vb.'yi buraya yazıyor | found, gereksinim inferred |
| `personaId = "meta_ai"` | Client'ın gönderdiği bu değil; profil persona string'ini gönderiyor (örn. `1807055946647697$1`) | found |
| Eksik `aiConversationContext` | `BotMetadata`'nın alan 20'si; ilk turdaki davranış unknown | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | Client hook'ları tarafından set edilen WebMessageInfo alanları; sunucu gereksinimi unknown | unknown |
| `botTargetId` | Client kodunda writer yok | found |
| Yanıt parse edilmiyor | `richResponseMessage`, `Message` alan 97'dir | found |
| Chunk reassembly | 2.26.41.6 kanıtı tarafından desteklenmiyor (bkz. 6.2) | found |

---

## 9. Bot İmza Doğrulaması (içerik doğruluğu)

Yukarıdakilerin tamamından ayrı: **alıcı** client'ın, mesajı kimin ilettiğinden bağımsız olarak `richResponseMessage` içeriğinin gerçekten Meta'nın AI backend'inden geldiğini doğrulamasını sağlayan bir mekanizma. Aşağıdaki statik bulgular 2.26.41.6 kodunda `found`'dur (2.27.2.2 yeniden kontrolü: 13.4); 9.4'teki replay sonucu `tested`'dir (2.26.41.6 dönemi bir client'ta, 2.27.2.2'de tekrarlanmadı) (canlı, yazarın kendi hesabında — trafik dinlemesi değil, kendi mesajını oluşturan ve ileten meşru bir client).

### 9.1 Proto konumu

`BotMetadata.verificationMetadata` — alan **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), tip `DPC`/`BotSignatureVerificationMetadata` (toString gerçek ismi ortaya çıkarıyor): `proofs[]`, her biri bir `BotSignatureVerificationUseCaseProof`, `version` (int), `useCase` (enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (repeated bytes, DER X.509).

### 9.2 Doğrulama algoritması

Sınıf `C33259EeB`, dahili ismi `BotSignatureVerificationUtils` (log string'lerinden; 2.27.2.2: `X/EJV` verify/EdDSA string'lerini, `X/EoQ` orkestrasyonu ve mod lookup'ını tutar):

1. `certificateChain`'in bir trust anchor'a karşı **sertifika-zinciri doğrulaması**, `HFg.A01(date, certs, true)` üzerinden.
2. **İmzalanan byte'ların oluşturulması**: `"1" + <telefon-numarası string'i> + <unifiedResponse byte'ları>` — imza, sadece içeriği değil, **içerik ve bir telefon numarasını birlikte** bağlıyor.
3. Leaf sertifikanın SubjectPublicKeyInfo'sundan çıkarılan ham Ed25519 anahtarı kullanan **EdDSA doğrulaması** (log: `"EdDSA signature verification result"`).
4. **Enforcement modu**, config **19590**'dan okunur (2.27.2.2: hâlâ `0x4c86`, `X/EoQ` içinde string olarak okunur ve `X/DZp` ile eşlenir), enum `EnumC32057Dzg`: `NONE` (`"none"`, devre dışı, her zaman geçer), `LOG_ONLY` (`"log_only"`, doğrula + log, asla engelleme), `ENFORCE_BLOCKING` (`"enforce_blocking"`, başarısız bir kontrol `false` döner). Sonuç `E05`'te saklanır: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, SQLite sütunu `bot_message_info.signature_validation_status`'ta kalıcı hale getirilir (tabloda `bot_client_public_key` de var).

### 9.3 Satır render gate'i

`C30085D6v.A00` (satır-tipi dispatcher) ve `EOK`/`C32608EKo` (2.27.2.2: dispatcher `X/7Rs`, satırlar `X/82W` maskeli ve `X/82X` önizleme; iki log string'i de değişmedi): imza durumu `FAILED` ise ve flag **27635** açıksa (2.27.2.2: `0x6bf3` için sayısal okuyucu bulunamadı, sadece flag tabloları; okuyucu key nesneleri kullanıyor olabilir, çözülmedi) → maskeli satır `ConversationRowAiUnknownSenderMasked` ("imza doğrulaması başarısız"). Bağımsız olarak, gönderici JID'i yerel olarak senkronize edilmiş bot-profil deposunda (`C224899mg`, `BotProfileSyncManagerImpl` ile aynı senkronizasyon) yoksa ve flag **27355** açıksa (2.27.2.2: `X/7Rw` içinde `0x6adb` olarak okunur) → `ConversationRowAiUnknownSenderPreview` ("onaylanmamış içerikle bilinmeyen gönderici"), sert bir engelleme değil, onay-gate'li bir önizleme.

### 9.4 Gerçek yakalama ve canlı replay (tested)

Gerçek bir Meta AI yanıtı, gerçek bir konuşmada client tarafında yakalandı (kendi hesabı, yazarın kendi client'ı tarafından şifresi çözüldü — trafik dinlemesi değil), şunları taşıyordu:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, 64 byte'lık (Ed25519 boyutunda) bir `signature`, 2 girdili bir `certificateChain`.
- Leaf sertifika: `CN=svc:wa-bot-msg-leaf`, Ed25519 anahtarı, `Meta WA SS Int CA 2025-09` tarafından verilmiş, `Meta WA Feature Root CA`'ya (`O=Meta Platforms Inc.`) zincirleniyor, geçerlilik ≈7 ay (otomatik döndürülen servis sertifikası) — imzalama özel anahtarı sadece Meta'nın backend'inde var.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — daha önce belgelenmemiş bir bot backend ismi (bkz. ayrıca bölüm 1-6'daki "Hatch").
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, `botMetadata`'nın bir sibling alanı.
- Teslimat şekli: `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` olan `protocolMessage` (bir thread'teki ilk yanıt, bir placeholder'ın edit'i olarak önceden sarmalanmış gelir), `key.remoteJid` = yazarın kendi JID'i.

**Test:** tam `richResponseMessage` + `messageContextInfo.botMetadata` (imza ve sertifika zinciri byte-byte değişmemiş), bot JID'i `867051314767696@bot` üzerinden değil, yazarın kendi cihazından `relayMessage` üzerinden yazarın kendi numarasına (zaten imzalanmış byte'ların içine gömülü aynı numara) iletildi.

**Sonuç:** içerik, tam "AI" stiliyle ve gerçek metinle, "İletildi" etiketiyle render edildi. Aynı payload'ın bazı teslimatları bunun yerine "WhatsApp bu medyanın güvenliğini doğrulayamıyor. Sadece göndericiye güveniyorsanız indirin." mesajını bir İndir eylemiyle gösterdi; İndir'e dokunmak, `DOWNLOAD_CONSENT_ACCEPTED` durumu ve 9.3'teki "onaylanmamış içerikle bilinmeyen gönderici" kod yoluyla eşleşen, aynı içeriği ortaya çıkardı. Bir teslimat, bunun yerine genel bir "WhatsApp sürümünüz bunu desteklemiyor" fallback'i gösterdi; sebep belirlenemedi (unknown).

**Sonuç (tested):** 9.2'deki kriptografik kontrol, *(içerik, telefon numarası)*'na bağlanıyor, canlı göndericinin kimliğine veya JID'ine değil. Geçerli şekilde imzalanmış bir `richResponseMessage`, alıcının numarası imzaya pişirilmiş numarayla eşleştiği sürece bot olmayan bir göndericiden yeniden iletilebilir ve hâlâ imza doğrulamasından geçer — alıcı client, bunu gerçek AI içeriği olarak render eder (en fazla tek dokunuşlu, kozmetik bir "bilinmeyen gönderici" onay adımıyla gate'lenmiş olarak, sert bir engelleme değil). Bu bir içerik-doğruluğu mekanizmasıdır, gönderici-doğruluğu mekanizması değil; canlı göndericiyi doğrulayan şey bu imza değil, WhatsApp'ın kendi Signal katmanı şifrelemesidir.

### 9.5 Sertifika iptal listesi (CRL) kontrolü (2.26.45.10'da yeni, found)

9.2'deki zincir-doğrulama adımı (adım 1, "sertifika-zinciri doğrulaması... `HFg.A01` üzerinden"), Ed25519 imza-(telefon, içerik) kontrolünden (9.2 adım 3) önce, `certificateChain`'deki hem leaf hem de ara sertifikalara karşı bir CRL kontrolü kazandı. Sınıflar: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), 2.26.45.10'daki zincir-doğrulama sınıfı `BotSignatureVerificationCertificateManager`'dan (`LX/HEe`; 2.27.2.2: `X/GuR` — 9.2'deki `BotSignatureVerificationUtils`/`C33259EeB`'nin yeniden adlandırılmış devamı; aynı sınıf, paylaşılan log string'leriyle doğrulandı: `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`) çağrılıyor.

- **GraphQL op**: `whatsapp-android-mex` üzerinde `FetchBotPKICRL` (2.27.2.2: `doc_id` 34584235367888222, `assets/whatsapp-android-mex_client_persist_ids.json` içinde, 2.26.45.10'dan değişmedi; shipped asset içinde found, canlı hiç test edilmedi) — istek alanı `crl_name`, yanıt `xwa2FetchFeaturePkiCrl`, CRL'yi ham bir DER byte blob'u olarak tutuyor (önceden parse edilmiş bir iptal edilmiş-seri listesi değil), ayrıca `fetchedAt`/`nextUpdate` zaman damgaları ve iptal edilmiş girdi sayısı.
- **Kullanımda iki CRL var**, isimle: leaf sertifika için `whatsapp_simple_signal`, ara sertifika için `whatsapp_feature` (log string'leri `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, "Intermediate" için aynı çift).
- **Trust anchor**: `LX/HEe` içinde PEM literal olarak sabitlenmiş (2.27.2.2: aynı PEM, `X/GuR` içinde tek bir literal; subject `Meta WA Feature Root CA`, geçerlilik 2025-09-04 – 2065-09-04, DER'inden okundu) 40 yıllık bir root sertifika — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, EC anahtarı, 2025-09-04'ten 2065-09-04'e geçerli. Her alınan CRL'nin kendi imzası, iptal listesi güvenilmeden önce ilgili verenin açık anahtarına karşı doğrulanıyor (`X509CRL.verify(...)`) — `whatsapp_simple_signal` hariç, bu kendi-doğrulama adımını atlamak için özel olarak işaretlenmiş (`inferred` sebep, çözülmedi).
- **Cache/yenileme**: crlName başına `SharedPreferences` cache'i (`crl-data`/`crl-fetched-at`/`crl-next-update`), kullanıcı kayıtlı olduktan ve veritabanı hazır olduktan sonra uygulama başlangıcında bir kez önceden alınır (log: `"BotPkiCrlManager/...starting CRL prefetch"`), CRL'nin kendi `nextUpdate`'ine bağlı bir zamanlayıcıda yenilenir (en az 60 sn'ye sabitlenir) ve bir kontrol çalıştığında cache eksik/bayatsa talep üzerine bir backoff penceresiyle alınır.
- **Etki**: iptal edilmiş bir leaf veya ara sertifika, zincir doğrulamasını zaten süresi dolmuş bir sertifikanın başarısız olduğu şekilde başarısız kılar — bu, yeni, ayrı bir enforcement yolu değil, 9.2 adım 4'teki mevcut `E05` durumunu (`FAILED`) ve `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` gate'ini besler.
- **Seviye**: found — op, namespace, her iki crlName, cache/yenileme mekanikleri, çağrı noktaları, sabitlenmiş root sertifika. Inferred — tam iptal edilmiş-girdi byte düzeni (seri vs. tam sertifika byte'ları) ve `whatsapp_simple_signal`'in CRL kendi-doğrulamasını atlama sebebi. Tamamı statik analiz; pratikte iptal edilmiş bir sertifika gözlenmedi.
- **Client/Baileys yüzeyi**: `FetchBotPKICRL`, diğer `whatsapp-android-mex` op'larıyla aynı şekilde erişilebilen, somut, adlandırılmış bir MEX op'udur, ama sadece bot-mesaj sertifikaları hakkındaki client-tarafı güven kararlarını besler — bir client olmayan göndericinin iletebileceği şey üzerinde hiçbir etkisi yok (9.4'ün replay sonucu etkilenmez: iptal, bunun hiç test etmediği, gerçekten iptal edilmiş bir sertifika için sonuçları değiştirir).

---

## 10. Baileys Düzeltmesi

Çalışan bir uygulama iddia edilmiyor. Aşağıda, alanların 2.26.41.6'ya göre nerede bulunduğunun **inferred** olarak işaretlenmiş yapısal bir taslağı var; bir sunucuya karşı çalıştırılmadı.

### 9.1 Hedef

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

`bot` server string'inin bir Baileys relay hedefi olarak çalışıp çalışmadığı ve sunucunun nihai stanza `to`'sunu nasıl türettiği unknown.

### 9.2 Alan yerleşimi (sadece şekil)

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

- `botMetadata`'nın `messageContextInfo` (alan 7) içine gömülmesi **found**'dur. `capabilityMetadata` (13) ve `timezone` (8), client tarafından sadece Hatch hedefleri için yazılır (found); sunucu-tarafı gereksinimleri unknown. `baron-baileys-v2` proto'sunun bu alanlara zaten sahip olup olmadığı kontrol edilmedi; değilse, proto'nun genişletilmesi gerekir (inferred).
- `isSupportAiMessage` (70) ve `botMessageInvokerJid` (58), `WebMessageInfo` alanlarıdır. Bunların wire üzerinde mevcut olması gerekip gerekmediği unknown; bunları `contextInfo`'ya koymayın (bu, 2.26.26.4'ün raporunda yanlıştı).
- `botTargetId`: decompile edilmiş kodda hiçbir yerde client writer'ı yok (found); bunu set etmeyin.
- Tam sarmalama (`botInvokeMessage.message`'ın gerçek mesajı tutması vs. yanında olması), `F2K` / `C33284Eea` yeniden-sarmalamasını izler; tam serialize edilmiş sonuç yeniden üretilmedi (unknown).

### 9.3 Yanıt işleme

- Rich yanıtlar: `Message.richResponseMessage`, alan **97**'dir (found). Bunu parse edin, alan 77'yi değil.
- Chunk işlemeyi kaldırın: `chunkOrder` / `isLastChunk`, Meta AI streaming alanları değil (6.2).
- Hatch `ProtocolMessage.aiMetadataOperation` (31), JSON-istek kanalıdır; düz chat yanıtlarının bunu kullandığı gösterilmedi.

### 9.4 Konuşma bağlamı

`BotMetadata.aiConversationContext` (20) mevcut. Sunucunun yanıtlarda güncellenmiş durumu döndürdüğü ve bunun geri yankılanması gerektiği **inferred**'dir (alan isminden ve 2.26.26.4 raporundan); doğrulanmadı.

---

## 11. Akışlar

### 10.1 Bota chat mesajı (client tarafı found, sunucu tarafı inferred)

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

### 10.2 Hatch metadata isteği (client tarafı found)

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

## 12. 2.26.26.4'e Göre Değişiklikler

| Öğe | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legacy, flag 25119 | Mevcut değil. 25119 sadece flag tablolarında, okuyucu yok |
| JID'ler 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 `bot` server'ı (`C24770wv`); 165332417282214 `lid`'dir (`C14080dr`) |
| Yeni JID sabitleri | listelenmemiş | `1807055946647699` (CoEx v2 bot-envelope / device-set hedefi), `2942131436135992` (varsayılan Meta AI profil JID'i, bot-JID testi `A07`), `867051314767696555` (ikinci `A07` üyesi, amaç unknown), `17015557208` (Meta AI'nin PN'i, `A04`) |
| `$1` eki | Yönlendirme JID'inde, `C1A2.A00/A01` | JID'de değil; persona ID string'ine eklenir (`C24121Ab2`, `C223219iv`) |
| Yönlendirme dönüşümü | `$1` ekleme | `AbstractC24760wu.A01`: LID `165332417282214` → bot `…698`, PN → FBID tablosu üzerinden bot |
| Flag isimleri 25119/26189/27083 | `ai_*` flag isimleri | String'ler feature-list girdileri (`C25056AqU`); 26190 = Hatch profil JSON'u; 37227/37852/37054, Hatch capability değerlerini 76 / 77 / 79'u gate'ler |
| `richResponseMessage` | Alan 77 | Alan 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | "WebMessageInfo" üzerinde 67 / 100 / 104 | `Message` üzerinde 67 / 100 / 104; ayrıca 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` asla yazılmıyor |
| BotMetadata konumu | "mesaj içine gömülü" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | Profil persona string'i, örn. `1807055946647697$1`; `meta_ai` bir bot tipi etiketi |
| Plugin tipleri | 8, 9, 15 | Aynı, enum 18 değere sahip (17'ye kadar) |
| Action enum | Değer enum'u 1/2/3 | oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| Hatch JSON zarfı | `method`, `params` üst seviyede | `payload` altına yerleştirilmiş; `accepts_encoding` eklenir |
| Hatch taşıyıcısı | Standart mesaj, sınıf `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; `bizAiMetadataSync` (2) eklenir |
| Bot imza doğrulaması | belgelenmemiş | Yeni: `BotMetadata.verificationMetadata` (27), (içerik, telefon numarası) üzerinde EdDSA + X.509 sertifika zinciri; canlı test edildi, canlı göndericiye değil telefon numarasına bağlanıyor (bölüm 9) |
| Bekleyen map'ler | Bir (`A02`) | İki: `A04` continuation'lar, `A03` `GuR` part callback'leri |
| Streaming alanları | Bir Meta AI chunk tablosu | `chunkOrder` (history sync), `isLastChunk` (TEE mesajı), `streamingSidecar` (medya); `clientStreaming`/`serverStreaming` bulunamadı |
| Profil senkronizasyon aralığı | "her ~1 dakikada bir" | 1 dakika bir WorkManager backoff'u, bir periyot değil |
| `MetaAiMemoryStore` | Mevcut | İsimle bulunamadı; tablo `meta_ai_memory` (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) bulundu |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Mevcut | Mevcut |
| Yazıyor göstergesi (chatstate'ler) | Found | Found: giden `<chatstate><composing/></chatstate>`, bir bot bahsedildiğinde `<bot jid/>` ile (`C199098dN.A01`); gelen `composing`/`paused`, genel handler `C40511kx` üzerinden, bota özel bir dal yok |
| Capability bildirimi | belgelenmemiş | Hatch için `BotMetadata.capabilityMetadata` (13) + `timezone` (8); flag'ler 37227 / 37852 / 37054, enum değerlerine 76 / 77 / 79'a eşleniyor |
| Hatch istek örnekleri | belgelenmemiş | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |

---

## 13. 2.27.2.2 yenilemesi (2026-12-31)

Kapsam: WhatsApp 2.27.2.2 (consumer; belirtilen yerlerde Business ikizi), sadece statik analiz (apktool smali ağacı, 2.27.2.2 proto çıkarımı, araştırma arşivi delta'ları). 2.27.2.2'de hiçbir şey `tested` değil; 9.4'teki canlı replay 2.26.41.6 dönemi bir sonuç olarak kalır. 1-12. bölümler 2.26.41.6 metnini korur; değişen iddialar satır içi `(2.27.2.2 ...)` etiketi taşır.

### 13.1 2.27.2.2'de yeniden çözülen id'ler

| Entity | 2.27.2.2 id'si | Dayanak |
|--------|-------------|---------|
| Bot JID tipi / factory | `X/18j` / `X/18m` (server literal'i `bot`) | `X/1w7.<clinit>`, JID'leri `X/18m.A01` ile oluşturur |
| Bot JID sabitleri | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; kümeler `A03`, `A04`, `A05`) | smali |
| JID eşleme / testler | `X/18i` (`A00` = `2942131436135992`; `A02` "FBID migration'a ihtiyaç var" → …698; `A08(jid)` = eski `A07` bot-JID testi; `A0D(String)` = kullanıcı-string kümesi) | smali |
| Gating | `X/0wi` (`A07` Hatch, `A0g(Jid)` JID başına gate, `A04(Jid)` kart-tipi kümesi) | smali |
| Capability builder / enum | `X/DCv` (`CeM`) / `X/2Aa` (98 değer, en yüksek numara 100) | smali |
| Hatch kart-tipi enum'u | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | smali |
| Hatch flag-isim tabloları | `X/QHb` | smali |
| Hatch istek yöneticisi | `HatchMetadataRequestManager` (gerçek isim, `smali_classes12`) | dosya adı |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| AI-metadata taşıyıcısı | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | proto |
| Bot imza yardımcıları / sertifika yöneticisi | `X/EJV`, `X/EoQ` / `X/GuR` | log string'leri |
| Thread-türü enum'u | `X/4Ra` | smali |
| Bot-tipi string eşleyicisi | `X/3Kf` | smali |

Yeniden çözülmedi (eski id'ler 2.26.41.6 etiketiyle korundu): `Hf6` (proto builder), `C199348dm` (bot profil kaydı), `C24121Ab2`, `C33473Ehf`, `D36` hook'ları (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, `BB2`'nin builder yolu.

### 13.2 JID'ler

| Öğe | 2.27.2.2 | Seviye |
|------|----------|------|
| Fallback `…698` ve LID `165332417282214` gate'i | `X/0wi.A0g` içinde flag gate yok (true); flag 27083 sadece flag tablolarında. Hatch `…697` hâlâ `A07()` ile gate'li (prop 26189) | found |
| `1273596044787272` (yukarıda listelenmemiş) | `X/18i.A07` string kümesinin üçüncü üyesi (`2942131436135992` ve `867051314767696555` ile birlikte, `A0D(String user)` ile test edilir); `X/38A` içinde persona string'i `1273596044787272$850249627752703` ve bir business assistant tanıtım metni olan varsayılan business-assistant profili; ayrıca `X/EQ4` içinde karşılaştırılır (log `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). Onu taşıyan ilk sürüm kontrol edilmedi | found (kullanım); bunun ötesindeki amaç unknown |
| `1807055946647699` | Sadece `X/ENX` içinde; CoEx v2 log'u `coexv2 attached bot envelope`, `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` içinde | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | `X/18i` içinde mevcut (`A00`, singleton `A03`, `A05` içinde PN kontrolü), roller 2.1'deki gibi | found |
| `$1` eki | `X/389` içinde hardcode edilmiş `1807055946647697$1`; yönlendirme yardımcısı `X/18i.A02` sade …698 BotJid'ini döner; bir JID'e `$1` eklendiği bulunamadı | found |

### 13.3 Hatch flag isimleri ve capability gating

2.27.2.2'de Hatch gate'leri isimle aranır: `X/0wi.A02(name, fallback)` ve `X/QHb` tabloları `ai_hatch_*` isimlerini prop id'lerine eşler. Aşağıdaki eşleme `X/QHb.<clinit>` içindeki sabit sırasından okunur (found); lookup'ın bir ismi id'sine nasıl çözdüğü izlenmedi.

| Prop ID | İsim | Gate | Capability (numara) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (sadece isim) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (sadece isim) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (sadece isim) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` kart-tipi kümesini (`X/DYm`) oluşturur, `X/DCv` bunu capability'lere eşler ve `BotMetadata`'ya `timezone` ekler. 5 kart tipi ve ilk dört satırın eşlemesi, 5'teki 2.26.41.6 tablosuyla eşleşir (found; 76/77/78/79/81 numaraları `X/2Aa`'nın ikinci constructor argümanıdır). `X/QHb`/`X/0wi` içindeki diğer `ai_hatch_*` isimleri (found, sadece isimler, roller izlenmedi): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

Capability enum'u `X/2Aa` ayrıca şunları listeler (found, isimler ve numaralar): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Bunlardan hangilerinin client tarafından, hangi JID için bildirildiği, yukarıdaki tabloda olmayan satırlar için izlenmedi (unknown); numaraların proto numaralarına eşit olması inferred olarak kalır.

### 13.4 Bot imza doğrulaması: 2.27.2.2 string'leri

Yeniden kontrol edildi ve değişmedi (found): imzalanan byte'lar `"1"` sabitiyle başlar; kanıt kullanım durumları `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; config 19590'dan enforcement string'i (`none` / `log_only` / `enforce_blocking`); CRL isimleri `whatsapp_simple_signal` (leaf) ve `whatsapp_feature` (ara); `FetchBotPKICRL` istek alanı `crl_name`; tablo/sütun `bot_message_info.signature_validation_status` ve `bot_client_public_key`.

`X/EoQ` / `X/GuR` içinde görülen yeni string'ler (found; 2.26.41.6'ya göre yeni olup olmadıkları kontrol edilmedi, anlamları izlenmedi):

| String | Nerede |
|--------|--------|
| Hata sebepleri `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Köken etiketleri `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Log "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

9.4 replay sonucuna etkisi: unknown. Forward-data kontrolü, iletilen AI mesajlarının ayrı bir dalda işlendiğini düşündürür; 9.4 testi tekrarlanmadı, bu yüzden sonucu sadece çalıştırıldığı build için kesindir.

### 13.5 Diğer 2.27.2.2 delta'ları (araştırma arşivinden, aksi belirtilmedikçe found)

| Öğe | Olgu | Seviye |
|------|------|------|
| Welcome-message isteği | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`), `activationVariant` **4** (uint32) kazandı. Sadece saklanan variant > 0 olduğunda, `NON_META_AI_ACTIVATION` tetikleyicisiyle gönderilir (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Variant 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; `meta_ai_non_meta_ai_user_activation_variant` pref'inde saklanır (`X/EDo`, `X/F99`). Business ikizi `CRV` alana sahip | found (alan, enum, pref'ler); amaç inferred |
| TEE / Private Processing istek alanları (Private Search'ün arkasındaki kanal, chat mesajları değil) | TEE chat isteğinde (`C0477PYc`) `agentStateRootKey` 20; yanıt başlığı `C0479PYe` üzerinde `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) ve `agentStateRootStatus` 10 (değerler `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...); `C0488PYn` üzerinde `senderDeviceId` 22 (writer bulunamadı); `teeClusterAssignmentAction` 103, `clusterId`, `membershipPublicKey`, `tier` taşır. Diff'teki `configOverrides` map "eklemeleri" bir extractor artefaktıdır, wire değişikliği değil. Amaçlar inferred; client bu build'de iki yeni yanıt enum'unu okumuyor | found (alanlar); inferred (amaç) |
| `libohai.so` (attested-enclave taşıması, bkz. 7.1a) | 303.496 B, 22 export ve 209 import 2.26.49.6 ile aynı; kod büyümesi attestation yolunda: cluster-membership kontrolünün üstünde bir Cluster-Manager (CM) / GA kanıt katmanı, güvenilir-zaman-vs-cihaz-saati kontrolü ve daha katı bir policy loader. HPKE/OHTTP/BHTTP çekirdeği değişmedi. Küçük değişiklik | found (string'ler, boyutlar); inferred (mekanizma) |
| `libtranscription_executorch.so` (yeni) | Cihaz üzerindeki sesli-mesaj transkripsiyon motoru (`SraVaaniNatives`) ile `libexecutorch.so` arasında 26.040 B JNI köprüsü; encoder / decoder-step / joint-step tarzı native'ler. Meta AI chat yolunun parçası değil; Meta AI ile bağlantı bulunamadı | found (ELF, native'ler); inferred (amaç) |
| Business build'i | `BotMetadata` ikizi `C0172CTn` aynı 46-48 alanlarına sahip; TEE ikizleri aynı alanları aynı numaralarda taşır; Business smali bu rapor için yeniden okunmadı | found (sadece proto) |

### 13.6 2.27.2.2'ye karşı yeniden doğrulanmadı

2.27.2.2 kontrolü olmadan 2.26.41.6 metni olarak korunan bölümler: 4.2 writer'ları (`C34385EwW`, `C34378EwP`) ve `botTargetId` "writer yok"; 4.3 `teeBotMetadata`; 5 gönderim yolu ayrıntıları (`GwX`, `C37393GKy`, `138`, `Hf6`), istek id'leri `C20F.A0x()`; 6.1 taşıma ifadesi; 6.3 içerik tipleri; 6.4 gelen handler; 7.1 sorgu-gönderme sınıf id'leri (`LX/D1D`, `LX/JjA`) ve `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` için değişmemiş-hat ifadesi (sadece sınıf dosyalarının var olduğu doğrulandı); 13.4'teki öğelerin ötesinde 9.1-9.4 (`tested` replay statik analizle tekrarlanamaz); 10 Baileys taslağı ve 11 akışlar (inferred, sınıf id'leri eski); 12 karşılaştırma tablosu (2.26.41.6'ya kadar geçmiş). Flag 27635 okuyucusu çözülmedi. Buradaki hiçbir iddia `tested` değil; doc_id'lerin hiçbiri canlı bir sunucuda denenmedi.
