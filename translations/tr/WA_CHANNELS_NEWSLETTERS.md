<!-- src-sha1: 60824b3aa07e58262877b53f933e918c3124b1a1 -->
# WhatsApp Kanallar ve Bültenler — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-11-01
**Kapsam:** `@newsletter` JID domain'i ve dahili "newsletter" adlandırması, follow/unfollow, kanal oluşturma, admin rolleri ve devir, altı `newsletterAdmin*`/`newsletterFollower*`/`newsletterScheduledMessage` proto alanı, kanal metadata'sı (ad, açıklama, resim, doğrulama, durum), post'lardaki reaksiyonlar, görüntülenme/takipçi sayıları, admin davet/iptal/kabul akışı, GraphQL/MEX newsletter operasyonları (doc_id'ler), yerel depolama, feature flag'ler, hata durumları

---

## 1. Teknik olarak ne

Bir "kanal", istemcinin dahili olarak **newsletter** dediği şeyin tüketici adıdır: sunucu tarafında (E2E olmayan) depolamaya sahip bire-çok yayın JID'i, küçük bir rol seti (owner/admin/subscriber/guest) ve kontrol düzlemi operasyonlarının çoğu klasik XMPP IQ'ları yerine `w:mex` GraphQL üzerinden taşınır. İçerik dağıtımı (post fetch, status fetch, zamanlanmış mesajlar, canlı güncelleme aboneliği) hâlâ ayrı bir XMPP IQ namespace'i kullanır: `xmlns="newsletter"`. Tüm ifadeler derlenmiş APK'nın statik analizine dayanır; ağ üzerinde hiçbir şey yakalanmadı. Tier'ler: **found** = kodda okundu, **inferred** = koddan çıkarıldı, **unknown** = çözülemedi. Bu repodaki çoğu obfuscated-isim raporunun aksine, istemci tarafında görünen newsletter paketi (`com.whatsapp.newsletter.*`, 122 dosya) 2.26.41.6'da **okunabilir sınıf ve metod adlarıyla** geliyor; yalnızca paylaşılan altyapı (JID, mesaj proto'su, IQ builder'ları) obfuscated ve burada kararlı string'lerden yeniden çözüldü. (2.27.2.2: paket hâlâ okunabilir, `com/whatsapp/newsletter` altında 98 smali sınıfı, ayrıca `newsletterenforcements` altında 46; "122 dosya" rakamı 2.26.41.6 JADX dosya sayısıydı ve karşılaştırılamaz. Aşağıdaki obfuscated id'ler 2.26.41.6 yazımlarını taşır ve rotate oldu; bölüm 1.1, önemli olanları 2.27.2.2 smali'sindeki string'ler/sabitler üzerinden yeniden çözer. Yeniden doğrulama kapsamı: başlık 2.26.41.6 kalır, dokunulan iddialar satır içinde etiketlenmiştir.)

Kapsam dışı: klasik broadcast listeleri ve `status@broadcast` — bkz. [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md). Newsletter'lar tarafından yeniden kullanılan (newsletter'a özgü olmayan) kişi/cihaz lookup mekaniği — bkz. [WA_USYNC.md](WA_USYNC.md).

| Varlık | Değer | Tier |
|--------|-------|------|
| JID sunucusu | `newsletter` (örn. `120363000000000000@newsletter`) | found |
| `Jid.getType()` | **21** (2.27.2.2'de yeniden doğrulandı: `X/0Cj.A0a`, `0x15` ile karşılaştırır) | found |
| Şifreleme | `EnumC14260eC.NON_E2EE` — kanal içeriği **uçtan uca şifreli değildir** | found |
| Yerel model sınıfı | `C2130898y` ("NewsletterInfo"), generic chat satırı `C14220e7`'yi extend eder | found |
| JID sınıfı | `C1Y7` (`NewsletterJid`) (2.27.2.2: `X/1wG`, sunucu string'i `"newsletter"`, tip sabiti `0x15` = 21) | found |
| Davet linki | `https://whatsapp.com/channel/<invite_code>` | found |
| Yerel DB tablosu | `newsletter` (sütunlar: `membership`, `invite_code`, indeksli) | found |

| Bileşen | 2.26.41.6 adı | Rol |
|-----------|----------------|------|
| JID parser | `C0DL.A03` (sunucu-string switch), `C1Y7` (JID), `C1Y8` (JID companion/cache) | sayısal id'yi doğrular, baştan sıfır yok, `C1Y7`'yi inşa eder/cache'ler |
| JID predicate'leri | `C0DZ.A0a(jid)` = `getType()==21`; `C0DZ.A0M` tip 21'i, gruplar (18), broadcast list (3), status (5) vb. içeren sete dahil eder | isNewsletter / multi-recipient-capable set |
| Yerel model | `C2130898y` | rol, doğrulama, sessize alma, reaksiyon ayarı, durum, sayaçlar |
| Roller | `C9U5` (yerel enum), `C9U4` (wire string enum) | bölüm 4 |
| Metadata job'u | `BaseMetadataNewsletterGraphqlJob`, `GetNewsletterAdminMetadataJob` | `NewsletterMetadata` / `NewsletterAdminMetadataQuery` |
| Güncelleme job'u | `UpdateNewsletterGraphqlJob` | `NewsletterMetadataUpdate` |
| Oluşturma/silme job'u | `com.whatsapp.newsletter.editcreate`, `com.whatsapp.newsletter.delete` altında | `NewsletterCreate(Verified)` / `NewsletterDelete` |
| Mesaj fetch | `GetNewsletterMessagesJob`, `GetNewsletterMessagesUpdatesJob`, `GetNewsletterMyAddOnMessagesJob`, `SendNewsletterMessageJob`, `SendViewReceiptJob` | `com.whatsapp.newsletter.messages.job` |
| Status (kanal güncellemeleri) fetch | `GetNewsletterStatusesJob`, `GetNewsletterStatusUpdatesJob`, `GetStatusMyAddOnsJob` | `com.whatsapp.newsletter.status.job` |
| IQ builder | `C9EN` (`xmlns="newsletter"` constructor'lar), `C9E2` (view-role / child-node değer setleri) | bölüm 6 |
| Admin davet gönderimi | `C9m6` (`UserActionsNewsletterMessaging`), `C213489Am` | bölüm 5.4 |
| Reaksiyon deposu | `C12H`, `C23768ANd` → tablo `newsletter_message_reaction` | bölüm 7 |

### 1.1 2.27.2.2'de yeniden çözülen obfuscated id'ler (found, smali'deki string'ler/sabitler; id'ler build başına rotate olur)

| 2.26.41.6 id | 2.27.2.2 id | Çözüm yolu |
|--------------|-------------|-------------|
| `C0DL` (JID parser) / `C0DZ` (predicate'ler) | `X/0Cb` / `X/0Cj` | `0Cb`'de `"newsletter"` sunucu switch'i ve `"Identifier must be a valid number starting with non-zero"`; `0Cj.A0a` tip `0x15`'i test eder |
| `C1Y7` (JID) | `X/1wG` | sunucu `"newsletter"`, tip `0x15` |
| `Message` (`C30628DTw`) | `X/DAz` | `NEWSLETTER_*_FIELD_NUMBER` sabitleri (bölüm 5.1, 6) |
| `NewsletterAdminInviteMessage` (`C30596DSq`) | `D9A` | proto extractor `name_map.json` |
| `NewsletterFollowerInviteMessage` (`C30585DSf`) | `C0188D8c` | aynı |
| `FutureProofMessage` (`BD2`) | `C0243DAf` | aynı |
| `C9m6` `UserActionsNewsletterMessaging` (admin daveti gönderimi) | `X/3Aw` | log string'i `userActionSendNewsletterAdminInviteMessages`, mesaj-tipi etiketi `0x5e` = 94 (değişmedi) |
| wire rolü `C9U4` | `X/BXY` | string'ler `ADMIN GUEST OWNER SUBSCRIBER` |
| `state.type` `C9UA` | `X/BXf` | `ACTIVE DELETED GEOSUSPENDED NON_EXISTING SUSPENDED` |
| `verification` `EnumC216369Tx` | `X/BXP` | `UNVERIFIED VERIFIED`; `thread_metadata` parser'ı `X/B06` tarafından referanslanır |
| `verification_source` `EnumC216219Ti` | `X/BX9` | `LEGACY_MANUAL_REVIEW META_VERIFIED_SUBSCRIPTION` |
| `reaction_codes` `C9U3` | `X/BXX` | `ALL BASIC BLOCKLIST NONE` |
| `settings[].type` `EnumC216349Tv` | `X/BXN` | `MUTE_ADMIN_ACTIVITY MUTE_FOLLOWER_ACTIVITY` |
| yerel zorlama durumu `C9T2` / doğrulama kaynağı `C9T1` / reaksiyon ayarı `C9TA` | `X/BWG` / `X/BWF` / `X/BWT` | `NOT_ENFORCED SUSPENDED GEOSUSPENDED` / `UNKNOWN_VERIFICATION_SOURCE ...` / `DEFAULT ALL NONE BLOCKLIST` (aynı ordinal sırası) |
| admin-davet aksiyon enum'u `EnumC215899Sc` | `X/2qZ` | `NOT_SUPPORTED INVITE ACCEPT_INVITE REVOKE DISMISS` |
| `xwa2_newsletter` yanıt zinciri `C208048tR`... | `X/B0B` (node), `X/B06` (`thread_metadata`) | literal `"xwa2_newsletter"`, alan adları `creation_time ... wamo_sub` |

İkinci bir doğrulama enum'u `X/BXJ` (`UNCONFIRMED UNVERIFIED VERIFIED`) mevcut; `thread_metadata` parser'ı `X/BXJ`'yi değil `X/BXP`'yi referanslar, dolayısıyla `UNCONFIRMED` bir newsletter değeri değildir (parser referansı için found; `BXJ`'nin neye hizmet ettiği: unknown). 2.27.2.2'de yeniden çözülmeyenler: `C2130898y`, `C9U5`, `C9EN`, `C9E2`, `X/RunnableC24381AnW`, `C12H`, `C23768ANd` (2.26.41.6 id'lerini korurlar).

---

## 2. JID ve domain

### 2.1 Parsing (found, `C0DL.A03`)

```java
// X.0DL (C0DL)
public C1Y7 A03(String str, String str2) throws C09B {
    String strTrim = str.trim();
    if (strTrim.isEmpty() || "0".equals(strTrim) || strTrim.indexOf("0") == 0)
        throw new C09B("Identifier must be a valid number starting with non-zero");
    if (!"newsletter".equals(str2)) throw new C09B(...);
    // cache lookup/insert, returns C1Y7(str)
}
```

`C1Y7.getServer()` literal `"newsletter"` string'ini döner; `getType()` `21` döner. Diğer multi-party JID tipleriyle aynı baştan-sıfır-yok sayısal-id kuralı (gruplar, broadcast listeleri — bkz. [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §2.1). Generic JID router `C0DZ.A01`, string bilinen bir singleton, bir `UserJid` ya da bir `GroupJid` olmadığında default case olarak `C1Y7.A03.A02(str)`'ye düşer — yani `@newsletter`, bu parser'daki fallback domain'dir (found).

### 2.2 Tip-set üyeliği (found, `C0DZ.java`)

```java
public static boolean A0a(Jid jid) { return jid != null && jid.getType() == 21; }   // isNewsletter
public static boolean A0M(Jid jid) {
    int type = jid.getType();
    return type==0||type==1||type==18||type==22||type==3||type==7||type==21||type==26||type==28;
}
```
`A0a`, dedike newsletter predicate'idir. `A0M`, tip 21'i gruplar (18/22), broadcast list (3), community (7) ve diğerleriyle birlikte daha geniş bir "multi-participant-capable" sete gruplar (tam grupların amacı eksiksiz izlenmedi; paylaşılan participant/session makinesini gate'lediği çıkarsanıyor, inferred).

---

## 3. Follow / unfollow

Follow etmek bir stanza aboneliği **değildir**; bir `w:mex` mutasyonudur, ve yerel rol (`C9U5`) `GUEST` ile `SUBSCRIBED` arasında döner.

| Operasyon | doc_id | Değişkenler (found) |
|-----------|--------|--------------------|
| `NewsletterJoin` | `24658527423838739` | `entry_point`, `record`, `recipient_account_id`, `sessions`, `jid`, `fetch_and_validate_vname`, `call_offer`, `request_bottom_sheet_fragment` |
| `NewsletterLeave` | `25758579043742316` | `NewsletterJoin` ile aynı biçim |

Her iki doc_id de 2.27.2.2'de değişmedi (found, asset `whatsapp-android-mex_client_persist_ids.json`). Her ikisi de aynı sınıf tarafından inşa edilir: `X/RunnableC24381AnW.java` (found, 2.26.41.6 id'si; 2.27.2.2'de yeniden çözülmedi). Paylaşılan değişken seti (`entry_point`, `call_offer`, `request_bottom_sheet_fragment`), join/leave'in uygulamanın başka yerindeki aramalar ve bottom-sheet tetikli aksiyonlar için de kullanılan generic bir "chat action" mutation wrapper'ını yeniden kullandığını düşündürüyor (inferred).

`C2130898y` ("NewsletterInfo") nesnesi üzerindeki yerel rol geçişleri:

| Yardımcı | Koşul | Anlamı |
|--------|-----------|---------|
| `A0p()` | `!muted && role==ADMIN` | admin mi |
| `A0q()` | `!muted && (role==ADMIN \|\| role==OWNER)` | admin veya owner mı |
| `A0r()` | `role==SUBSCRIBED` | follow ediyor mu |
| `A0s()` | `role==GUEST` | follow etmiyor (metadata yenilemesinde `fetch_viewer_metadata=true`'yu zorlamak için kullanılır — `BaseMetadataNewsletterGraphqlJob`'da found) |
| `A0u()` | `!muted && role==OWNER` | owner mı |

Follow başarısızlığında UI hata string'i: `str1c0d` "Kanal takip edilemedi", `str1c0e` "Kanal takip edilemedi. Cihazınızın internet bağlantısını kontrol edip yeniden deneyin." (found, `res/values/strings.xml`). (2.27.2.2: aynı metinler mevcut, kaynak adları apktool ağacında artık `APKTOOL_RENAMED_0x...`, ve eşleşen bir takibi bırakma string'i "Couldn't unfollow channel. Check your device's internet connection and try again." mevcut; 2.26.41.6 geçişinde listelenmemişti.)

---

## 4. Roller

İki paralel rol enum'u var: kalıcı yerel bir enum ve GraphQL değişkenlerinde/yanıtlarında kullanılan bir wire string enum'u.

### 4.1 Yerel rol (found, `C9U5`)

```java
GUEST=0 (A03), SUBSCRIBED=1 (A05), ADMIN=2 (A02), OWNER=3 (A04)
```
`C9U5.A00()`, ordinal'i bir öncelik rütbesine eşler: GUEST→4, SUBSCRIBED→3, ADMIN→2, OWNER→1 (daha düşük = daha ayrıcalıklı; amacı — admin listeleri için sıralama düzeni — inferred).

### 4.2 Wire rolü (found, `C9U4`, `serverValue` = enum adı)

```
UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER
```
Newsletter XMPP IQ'larının `smax:any` alt elemanında `view_role` attribute değeri olarak (bölüm 6) ve GraphQL `viewer_metadata.role` değeri olarak (bölüm 8) kullanılır.

### 4.3 Yetkiler ve devir

| Aksiyon | GraphQL op | doc_id |
|--------|-----------|--------|
| Bir kullanıcıyı admin olarak davet et | `NewsletterAdminInvite` | `26278681041745438` |
| Bekleyen bir admin davetini iptal et | `NewsletterAdminInviteRevoke` | `24369392486051948` |
| Bir admin davetini kabul et | `NewsletterAcceptAdminInvite` | `24934958956134858` |
| Bir admin'i düşür | `NewsletterAdminDemote` | `25054538847517281` |
| Sahipliği devret | `NewsletterChangeOwner` | `24737692515842078` |
| Admin profillerinin toplu fetch'i | `NewsletterAdminProfilesQuery` | `28089989690595314` |
| Admin profili güncelleme (ad/foto) | `NewsletterAdminProfileUpdate` | `25959584293627630` |
| Admin metadata'sı (tam, admin'e özel alanlar) | `NewsletterAdminMetadataQuery` | `26882701001369256` |
| Yetki gate'i | `NewslettersAdminCapabilitiesQuery` | `27579307995002556` |

Admin-davet akışı aksiyon enum'u (found, `EnumC215899Sc`, `AdminInviteErrorDialog` tarafından kullanılır): `NOT_SUPPORTED=0`, `INVITE=1`, `ACCEPT_INVITE=2`, `REVOKE=3`, `DISMISS=4`. (2.27.2.2: `X/2qZ`'de aynı beş ad; ordinal'ler yeniden okunmadı. Yukarıdaki tablodaki dokuz doc_id'nin tümü 2.27.2.2'de değişmedi.)

UI hata string'leri (found): `str0095` "Admin daveti kabul edilemedi. Lütfen tekrar deneyin.", `str106c`/`str2bed` "Sahiplik devredilemedi. Lütfen tekrar deneyin(.)/ sonra.", `str2300`/`str2abd` "Kanal admin daveti", `str22fb` "%s admin olarak davet edilsin mi?", `str2bd8` "Kanal admin'i olarak davet et". (2.27.2.2: altı metnin tümü hâlâ mevcut, kaynak adları `APKTOOL_RENAMED_0x...`.)

---

## 5. Admin daveti — client-to-client mesaj, sadece GraphQL değil

Admin-davet UX'inde birlikte çalışan **iki** ayrı mekanizma var: bir MEX mutasyonu (`NewsletterAdminInvite`, sunucu tarafı verme) ve davet payload'unu davet edilen kişiye taşıyan, MEX'ten bağımsız inşa edilen normal uçtan uca **1:1 mesaj**.

### 5.1 Proto (found, `Messages/newsletterAdminInviteMessage` başlangıç materyalini doğrular ve genişletir)

`Message.newsletterAdminInviteMessage` — `Message`'in **78** numaralı alanı (`C30628DTw`), tip `NewsletterAdminInviteMessage` (2.26.41.6'da obfuscated `C30596DSq`; JADX sabitleri sınıfın kendisinde, `Message` üzerindeki alan numarasında değil, çünkü grep'lenen sette admin-davet alan sabiti yoktu — alan 78, daha önceki bir WAProto.proto referansıyla eşleşiyor ve aşağıdaki diğer her alanın tam olarak belgelendiği şekilde çözülmesiyle bağımsız olarak doğrulanıyor):

| Alan | Numara | Tip |
|-------|--------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `inviteExpiration` | **5** | int64 |
| `contextInfo` | **6** | `ContextInfo` |

Doğrulanmış alan-numarası sabitleri `CAPTION_FIELD_NUMBER=4`, `CONTEXT_INFO_FIELD_NUMBER=6`, `INVITE_EXPIRATION_FIELD_NUMBER=5`, `JPEG_THUMBNAIL_FIELD_NUMBER=3`, `NEWSLETTER_JID_FIELD_NUMBER=1`, `NEWSLETTER_NAME_FIELD_NUMBER=2` doğrudan `C30596DSq`'dan okundu (found) — bu sürüm için daha önceki bir alan haritasıyla tam eşleşiyor.

(2.27.2.2: `Message` = `X/DAz`; `NEWSLETTER_ADMIN_INVITE_MESSAGE_FIELD_NUMBER` = `0x4e` = 78 artık doğrudan sınıftan okunuyor, yukarıdaki "grep'lenen sette yok" çekincesini kapatır; alt-mesaj `D9A`, alanlar 1-6 `whatsapp-deobfuscated.proto`'da aynı, ve 2.26.49.6 → 2.27.2.2 proto diff'i hiçbir newsletter mesaj değişikliği listelemiyor.)

### 5.2 Gönderim yolu (found, `C9m6` = `UserActionsNewsletterMessaging`)

```java
public final void A00(Context context, C1Y7 c1y7, String name, String caption, HashMap userJidToExpiration) {
    byte[] thumbnail = A01(context, c1y7);           // JPEG of the channel picture, quality 80
    for (entry in userJidToExpiration) {
        C213489Am item = new C213489Am(..., 94, ...); // message-type tag 94
        item.A01 = c1y7;          // newsletterJid
        item.A03 = name;          // newsletterName
        item.A00 = entry.value;   // inviteExpiration
        item.A02 = caption;
        item.A0O(thumbnail, false);
        // enqueued as a normal E2E message to the invitee's UserJid
    }
}
```
Log satırı: `"UserActionsNewsletterMessaging/userActionSendNewsletterAdminInviteMessages"`. (2.27.2.2: log string'i `X/3Aw`'de, mesaj-tipi etiketi hâlâ `0x5e` = 94; paralel bir `UserActionsNewsletterMessaging/userActionSendNewsletterFollowerInviteMessages` log string'i `X/3eP`'de var, yani follower-davet mesajının (bölüm 6.1) kendi gönderim yolu var; sadece string olarak found, akış izlenmedi ve 2.26.41.6 geçişinde listelenmemişti.) Her davet edilen kişiye bir mesaj gönderilir, her biri kendi son kullanma zaman damgasını taşır — yani davet **alıcı-başına bir E2E mesajıdır**, MEX `NewsletterAdminInvite` op'u (sunucu tarafı) ise yetkili verme kaydıdır (iki yol arasındaki ilişki inferred; ikisi de kodda mevcut, sıra/bağımlılık izlenmedi).

### 5.3 Kabul

Davet edilen kişinin istemcisi `NewsletterAcceptAdminInvite`'ı (MEX) çağırır. İsteği zaten tam metadata-fetch değişken setini taşır (`fetch_followers_count`, `fetch_state`, `fetch_verification`, `fetch_viewer_metadata`, …) — bir daveti kabul etmek ve kanalın metadata'sını yeniden fetch etmek bir round trip'tir (found, değişkenler `X/AbstractC23610Aaw.java`'dan).

---

## 6. Diğer newsletter mesajları: follower daveti, admin profili, zamanlanmış

### 6.1 `newsletterFollowerInviteMessage` / `newsletterFollowerInviteMessageV2`

2.26.41.6'da başlangıç materyalinin belirttiği şekilde doğrulandı ve burada bağımsız olarak yeniden doğrulandı: her iki `Message` alanı da mevcut (`NEWSLETTER_FOLLOWER_INVITE_MESSAGE_FIELD_NUMBER` = **108**, `NEWSLETTER_FOLLOWER_INVITE_MESSAGE_V2_FIELD_NUMBER` = **113**, ikisi de `C30628DTw` üzerinde isimli sabit olarak found), ve **ikisi de aynı alt-mesaj tipine** eşleniyor, `C30585DSf`:

| Alan | Numara | Tip |
|-------|--------|------|
| `newsletterJid` | **1** | string |
| `newsletterName` | **2** | string |
| `jpegThumbnail` | **3** | bytes |
| `caption` | **4** | string |
| `contextInfo` | **5** | `ContextInfo` |

Bir tip için neden iki alan numarası olduğu hâlâ **unknown** — bu geçişte de Java katmanında davranışsal bir ayrım bulunmadı (daha önceki bir bulguyla uyumlu).

(2.27.2.2: `X/DAz` üzerinde `0x6c` = 108 ve `0x71` = 113 sabitleri, ikisi de hâlâ tek tip, `C0188D8c`, alanlar 1-5 değişmedi.)

### 6.2 `newsletterAdminProfileMessage` / `newsletterAdminProfileStatusMessage` / `newsletterScheduledMessage`

Üçü de `C30628DTw` üzerinde isimli sabit olarak mevcut (`NEWSLETTER_ADMIN_PROFILE_MESSAGE_FIELD_NUMBER` = **116**, `NEWSLETTER_ADMIN_PROFILE_STATUS_MESSAGE_FIELD_NUMBER` = **126**, `NEWSLETTER_SCHEDULED_MESSAGE_FIELD_NUMBER` = **132**), ve üçü de aynı generic tek-alanlı wrapper tipine çözülüyor, `BD2` (= `FutureProofMessage`):

```java
public final class BD2 { public C30628DTw message_; }   // field "message", number 1, type Message (recursive)
```

(2.27.2.2: `X/DAz` üzerinde `0x74` = 116, `0x7e` = 126, `0x84` = 132 sabitleri, üçü de çıkarılan proto'da hâlâ `FutureProofMessage` = `C0243DAf` tipinde.)

Üçü için de alana özel render/validator sınıfı yok (found, `newsletterAdminProfileMessage` ve `newsletterScheduledMessage` için daha önceki bir notla eşleşiyor). `newsletterScheduledMessage`'ın gerçekten dedike, mesaj-olmayan bir yüzeyi var: yerel tablo `newsletter_scheduled_message` (`chat_row_id`, `scheduled_server_id`, unique-indeksli) ve wire IQ alt elemanı `<scheduled_messages/>` (bölüm 6.3) — zamanlama *özelliği* gerçek ve izlendi; sadece `Message.newsletterScheduledMessage` proto alanının kendisi genişletilmemiş bir wrapper olarak kalıyor.

### 6.3 İlgili yerel tablolar

`newsletter_scheduled_message`, `newsletter_admin_profile` (`chat_row_id`, `admin_profile_id`, `timestamp`), sırasıyla `NewsletterAdminProfilesQuery`/`NewsletterAdminProfileUpdate`'i ve zamanlama UI'sını destekler (found, `C0SG.java`, `C0S3.java`).

---

## 7. Kanal post'ları: fetch, gönderim, reaksiyonlar, görüntülenme sayıları

### 7.1 XMPP IQ namespace'i `newsletter` (found, `C9EN`)

İçerik getirme ve birkaç yazma aksiyonu, MEX'ten ayrı dedike bir IQ namespace'i kullanır:

```xml
<iq xmlns="newsletter" type="get" to="<jid>@newsletter" id="…">
  <messages count="N">
    <smax:any type="jid" jid="<jid>@newsletter" view_role="admin|guest|owner|subscriber"/>
    <before count="N"/> <!-- or <after count="N"/> -->
  </messages>
</iq>
```

| Alt eleman | Constructor | Amaç |
|---------------|-------------|---------|
| `<messages count/>` + `<before>`/`<after>` | `C9EN(C9EB, C9E2, id, count)` | kanal post'larını sayfalama |
| `<message_updates count since/>` | `C9EN(C1Y7, C9E8, Long, id, count)` | düzenlenen/silinen post'ların delta senkronizasyonu |
| `<statuses count/>` | `C9EN(C9E9, C9E2, id, count)` | kanal status/güncelleme fetch'i |
| `<status_updates count since/>` | `C9EN(C1Y7, C9EA, Long, id, count)` | status post'larının delta senkronizasyonu |
| `<scheduled_messages count/>` | `C9EN(C1Y7, C31085Dfd, id, count)` | bekleyen zamanlanmış post'lar |
| `<question_responses server_id count/>` (düz ve `type="status"`) | `C9EN(...)` | bir post üzerindeki anket/soru yanıtları |
| `<my_question_responses server_id/>` | `C9EN(C1Y7, String, long)` | çağıranın kendi yanıtları |
| `<my_addons type="status" limit jid/>` | `C9EN(C1Y7, String, int, long)` | çağıranın kendi reaksiyonları/ek-öğeleri |
| `<live_updates/>` (`type="set"`) | `C9EN(C1Y7, String)` | bir kanal için canlı push'a abone ol |

(2.27.2.2: alt-eleman literal'leri `messages`, `message_updates`, `statuses`/`status_updates`, `scheduled_messages`, `question_responses`, `my_question_responses`, `my_addons`, `live_updates` ve `view_role` attribute'unun hepsi smali'de hâlâ geçiyor; constructor id'leri `C9EN`/`C9E2` yeniden çözülmedi, eleman biçimleri yeniden okunmadı.)

`smax:any` üzerindeki `view_role` attribute'u, çağıranın kendi `C9U4` rol string'ini (admin/guest/owner/subscriber) her içerik-fetch IQ'suyla taşır — sunucu, yanıt içeriğini (örn. admin'e özel alanları) saf oturum durumuna göre değil, istek-bazında gate'liyor gibi görünüyor (inferred).

### 7.2 Gönderim (found, `SendNewsletterMessageJob`) ve görüntülenme makbuzları

Bir kanala post göndermek standart gönderim pipeline'ını yeniden kullanır (burada daha fazla detaylandırılmadı; job, normal `<message>` stanza makinesini sarar). Bir post'u görüntülemek, teslimat/okundu makbuzlarından açık ve ayrıdır:

```java
// com.whatsapp.newsletter.messages.job.SendViewReceiptJob
<receipt to="<jid>@newsletter" id="…" type="view">
  <list><item server_id="…"/> …</list>
</receipt>
```
Bir `view` makbuzu birden fazla sunucu mesaj id'sini toplu halde taşır. Kanal UI'sinde gösterilen post-başı **görüntülenme sayısını** besleyen mekanizma bu (found; sayacın kendisi sunucu tarafında toplanıyor — istemci sadece bildiriyor, bu IQ üzerinden bir sayıyı geri okumuyor).

### 7.3 Reaksiyonlar (found)

Kanal post'larındaki reaksiyonlar yerel depolamada **toplanmış, atfedilmemiş** haldedir:

```sql
CREATE UNIQUE INDEX newsletter_message_reaction_index
  ON newsletter_message_reaction (message_row_id, reaction);
-- columns include: reaction, reaction_count
```
yani her `(mesaj, emoji)` çifti için çalışan bir sayaçla bir satır var, reaksiyon veren her kullanıcı için bir satır değil — bu, kanal UI'sinin normal kullanıcılarda olduğu gibi bir reaksiyon veren listesi değil, emoji-başı toplam sayı göstermesiyle örtüşüyor. `newsletter_my_reaction_orphan_message` (`chat_row_id`, `server_message_id`, unique-indeksli), çağıranın hedefledği post'tan önce gelen **kendi** reaksiyonunu, post geldiğinde uzlaştırılmak üzere tutar.

Kimin reaksiyon verdiği sadece admin'lere, dedike bir MEX sorgusuyla görünür:

| Operasyon | doc_id | Değişkenler |
|-----------|--------|-----------|
| `NewsletterReactionSendersList` | `25219734117717032` | `server_id` |

Reaksiyon politikası kanal-başına yapılandırılabilir (bölüm 8.2, `reaction_codes`): `ALL`, `BASIC`, `BLOCKLIST`, `NONE` (wire string'ler, aşağıda `C9U3`/`C9TA`'ya bakın; 2.27.2.2: `X/BXX` / `X/BWT`, aynı değerler).

### 7.4 Metadata'daki follower / görüntülenme sayıları

`thread_metadata.followers_count`, `NewsletterMetadata`'nın (bölüm 8.1) bir parçası olarak döner. Dedike sayfalanmış bir op da var:

| Operasyon | doc_id | Değişkenler |
|-----------|--------|-----------|
| `NewsletterFollowers` | `25646542368289354` | `newsletter_id`, `count` |

Post-başı görüntülenme sayıları bu geçişte belgelenmiş bağımsız bir op tarafından döndürülmüyor; `messages`/`message_updates` IQ'sunun (bölüm 7.1) döndürdüğü mesaj-başı metadata'nın içinde yaşadıkları çıkarsanıyor, burada daha fazla genişletilmedi (tam alan adı unknown).

---

## 8. Kanal metadata'sı (GraphQL yanıt biçimi)

### 8.1 `NewsletterMetadata` yanıtı (found, zincir `C208048tR → C208038tQ → C208028tP`, GraphQL node `xwa2_newsletter`)

```
xwa2_newsletter {
  id
  refresh_after_interval_sec
  state { type }                                    // C9UA
  status_metadata { last_status_sent_time, last_status_server_id }
  thread_metadata {
    creation_time
    description { text, id }
    followers_count
    handle
    invite                                           // invite code / link token
    name { text, id }
    picture { direct_path, type, url, id }
    pinned_messages[]
    preview
    settings { reaction_codes { value } }            // C9U3
    verification                                     // EnumC216369Tx
    verification_source                              // EnumC216219Ti
    wamo_sub { plan_id }
  }
  viewer_metadata {
    role                                             // C9U4
    settings[]                                       // { type, value } = EnumC216349Tv / EnumC216359Tw
    wamo_sub_status                                  // EnumC216229Tj
  }
}
```

Operasyonun Android doc_id'si: `NewsletterMetadata` = `26629010453445271` (found, `whatsapp-android-mex_client_persist_ids.json`; 2.26.41.6, 2.26.45.10, 2.26.49.6 ve 2.27.2.2'de aynı; 2.26.41.6 geçişi bunu kaydetmemişti). 2.27.2.2: `X/B0B`'de node literal'i `xwa2_newsletter`, `X/B06`'da aynı adlarla `thread_metadata` alanları (`creation_time`, `description`, `followers_count`, `handle`, `invite`, `name`, `picture`, `pinned_messages`, `preview`, `settings`, `verification`, `verification_source`, `wamo_sub`); `refresh_after_interval_sec` ve `wamo_sub_status` literal'leri de hâlâ geçiyor.

### 8.2 Enum'lar (found)

| Enum | Değerler (uygulanabilir yerlerde server-value string'leri) |
|------|---|
| `state.type` (`C9UA`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ACTIVE`, `DELETED`, `GEOSUSPENDED`, `NON_EXISTING`, `SUSPENDED` |
| `verification` (`EnumC216369Tx`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `UNVERIFIED`, `VERIFIED` |
| `verification_source` (`EnumC216219Ti`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `LEGACY_MANUAL_REVIEW`, `META_VERIFIED_SUBSCRIPTION` |
| `viewer_metadata.role` (`C9U4`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ADMIN`, `GUEST`, `OWNER`, `SUBSCRIBER` |
| `wamo_sub_status` (`EnumC216229Tj`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ACTIVE`, `INACTIVE` |
| `settings[].type` (`EnumC216349Tv`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `MUTE_ADMIN_ACTIVITY`, `MUTE_FOLLOWER_ACTIVITY` |
| `settings[].value` (`EnumC216359Tw`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `OFF`, `ON` |
| `reaction_codes.value` (`C9U3`) | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE`, `ALL`, `BASIC`, `BLOCKLIST`, `NONE` |

(2.27.2.2: yukarıdaki tüm wire-enum değer setleri `X/BXf`, `X/BXP`, `X/BX9`, `X/BXY`, `X/BXN`, `X/BXX`'te değişmeden yeniden okundu; id'ler bölüm 1.1'de.)

`C2130898y` ("NewsletterInfo") üzerindeki yerel yansımalar: doğrulama durumu `EnumC216079Su` (`NOT_VERIFIED=0`, `VERIFIED=1`), doğrulama kaynağı `C9T1` (`UNKNOWN_VERIFICATION_SOURCE=0`, `META_VERIFIED_SUBSCRIPTION=1`, `LEGACY_MANUAL_REVIEW=2`), uygulama durumu `C9T2` (`NOT_ENFORCED`, `SUSPENDED`, `GEOSUSPENDED` — `A0w`/`A0x`'te okuma için flag **3877** arkasında gate'lenmiş), yerel "aktif" durum `C9T3` (`NOT_SET`, `INACTIVE`, `ACTIVE`), göç/oluşturma ilerlemesi `C9T9` (`NOT_STARTED`, `IN_PROGRESS`, `FAILED`, `COMPLETED`), dizin görünürlüğü `EnumC216039Sq` (`PUBLIC`, `PRIVATE`) ve yerel reaksiyon ayarı `C9TA` (`DEFAULT=0`→wire `"BASIC"`, `ALL=1`→`"ALL"`, `NONE=2`→`"NONE"`, `BLOCKLIST=3`→`"BLOCKLIST"` — eşleme `UpdateNewsletterGraphqlJob.A0M`'den okundu).

### 8.3 Güncelleme (found, `UpdateNewsletterGraphqlJob` → `NewsletterMetadataUpdate`)

```js
// GraphQl input built for doc_id 27150690864552229
updates: {
  description?: string,   // "" clears
  name?: string,
  picture?: base64,        // "" clears
  admin_profiles_enabled?: { settings: { admin_profiles_enabled, reaction_codes: { value: "ALL"|"BASIC"|"NONE"|"BLOCKLIST" } } }
}
newsletter_id: <jid>
fetch_image: true, fetch_preview: true, fetch_name: true,
fetch_viewer_metadata / fetch_state / fetch_verification / fetch_followers_count: <bool, usually mirrors viewer role>
```

### 8.4 Doğrulama UI string'leri (found)

`str136f` "Yeni doğrulanmış kanal", `str2be2`/`str2be3` "Doğrulanmış kanal oluştur"/ikon, `str2c51` "Doğrulanmış kanallar", `str2c78` "Doğrulanmış rozetiniz bu kanaldan kaldırılacak. Meta Verified aboneliğiniz aktif kalacak.", `str2ca9` "Üzgünüz, doğrulanmış bir kanalın adını uygulamadan değiştiremezsiniz. Lütfen yardım için müşteri desteğiyle iletişime geçin." (2.27.2.2'de değişti: metin artık "You can't change the name of a verified channel from the app. Please contact customer support for assistance."; bu paragraftaki diğer string'ler değişmedi) — yani doğrulanmış kanalların sunucu tarafında zorlanan değişmez bir adı var (istemci tarafı sadece UX; zorlama tarafı unknown).

### 8.5 Channels-in-Chats göçü (2.27.2.2; tüketici ve Business; statik, research archive `Etc/dev-beta-features-2.27.2.2`)

`com.whatsapp.newsletter.migration` paketi (repository, auto-migrator, hedefler ve snapshot fetcher'ları, `NewsletterMigrationReviewActivity`, `NewsletterMigrationMovedBottomSheet`, `NewsletterMigrationChannelIdentityView`) takip edilen kanalları Updates sekmesinden Chats içindeki bir Channels klasörüne taşır. 2.27.2.2 için kanıt:

| Öğe | Değer | Tier |
|------|-------|------|
| Backend op `NewsletterMigrationDestinationsQuery` | doc_id `38792056207107698` (www kataloğu, `whatsapp-android-www_client_persist_ids.json`, 2.26.41.6'dan beri, 2.27.2.2'de mevcut); node `xwa_newsletter_migration_destinations`, alanlar `followed_newsletter_ids`, `administered_newsletter_ids`, hedef `ARCHIVE`/inbox | found (doc_id), found (alanlar research archive'e göre) |
| `SyncActionValue` alan **104** `channelsFolderChatPreferenceAction` (`PV2`, Business `Ez5`) | 2.27.2.2'de yeni; tek alt-mesaj, alan 1 `preference` enum'u `CHANNELS_FOLDER_CHAT_PREFERENCE_UNKNOWN`=0, `_FOLDER_ONLY`=1, `_ALL_CHATS`=2; wire adı `channels_folder_chat_preference`, koleksiyon `regular_low`; index `[wire adı, chat JID]` | alan/enum adları found; FOLDER_ONLY ile ALL_CHATS anlamı inferred |
| `newsletterChatsMigration` cihaz-yetenekleri alt-mesajındaki (`SyncActionValue.deviceCapabilities`=54 / `deviceCapabilitiesV2`=92, alt-alan 11) `channelsFolder` bool'u (alan **4**) | companion, primary'nin değerini izler (`NewsletterMigrationCapability/followPrimary` logu); amaç inferred | alan found, amaç inferred |
| İstemci durum makinesi string'leri (`NewsletterMigrationMovedBottomSheet`) | `channels_folder`, `chats_review`, `chats_countdown_final_day`, `countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`; auto-migrator `migrated ... to archive / to inbox` loglar | found |
| Gate | AB **37159** (`0x9127`) true VE AB **37161** (`0x9129`) false, artı bir `Function0` ön koşulu (içeriği unknown); her iki prop varsayılan false, yani özellik varsayılan olarak kapalı; AB **38695** (`0x9727`, varsayılan false) yalnızca "moved" sheet'inin metin varyantını seçer ve ana gate değildir | found (prop'lar, varsayılanlar); ön koşulun etkisi unknown |
| Debug pref | `newsletter_chats_migration_debug_master_forced` (descriptor listesi; semantik unknown) | found (string), unknown (semantik) |

Sunucu tarafı rollout durumu unknown; canlı hiçbir şey çalıştırılmadı.

---

## 9. GraphQL / MEX newsletter operasyonları (doc_id'ler)

Aşağıdaki tüm doc_id'ler, bu build için `WhatsApp_2.26.41.6.apk` içindeki `assets/whatsapp-android-mex_client_persist_ids.json`'a karşı bağımsız olarak yeniden doğrulandı (found — doc_id'ler obfuscated değil statik asset girdileridir, ve burada denenen sürüm karşılaştırmasında kararlı). O asset'te toplamda 46 `Newsletter*` operasyonu var; bu raporun başka yerinde detaylandırılmayanlar. (2.27.2.2'de değişti: 2.27.2.2'deki aynı asset (toplam 260 op) 48 böyle operasyon içerir; 2.26.41.6'dan beri 2.26.45.10'da ikisi eklendi, `NewsletterCounterIncrement` `28362058140139120` ve `NewsletterCounterDecrement` `29649372531322040` (amaç isimlerden inferred), ve üç doc_id 2.26.45.10'da rotate oldu ve o zamandan beri değişmedi: `NewsletterBlockUser` artık `28321960174148005`, `NewsletterQuestionResponseStateUpdate` artık `28955984354029416`, `NewsletterRecommended` artık `29094080403564923`. Bölüm 3, 4.3, 7, 8 ve bu tablodaki diğer her doc_id 2.27.2.2'de byte-byte aynı; üç düzeltilmiş değer aşağıda gösterilmiştir.)

| Operasyon | doc_id | Amaç (ad/değişkenlerden inferred) |
|-----------|--------|------------------------------------------|
| `NewsletterCreate` | `27009199332109318` | bir kanal oluştur |
| `NewsletterCreateVerified` | `27777918425146464` | önceden doğrulanmış bir kanal oluştur (ayrıcalıklı hesaplar) |
| `NewsletterDelete` | `31838460859131915` | bir kanalı sil |
| `NewsletterUpdateVerification` | `27133493439664458` | doğrulama durumunu talep et/güncelle |
| `NewsletterHide` / `NewsletterUnhide` | `25033614912931367` / `24551592861177484` | dizin görünürlüğü anahtarı (yerel `EnumC216039Sq`) |
| `NewsletterFollowing` | `26856957210673444` | hesabın takip ettiği kanal listesi |
| `NewsletterDirectoryList` / `Search` / `CategoryPreview` | `27480627564903390` / `27887355094203575` / `27432651036395658` | genel dizin gezinimi |
| `NewsletterSimilar` / `NewsletterRecommended` | `36410329795280256` / `29094080403564923` (`NewsletterRecommended` 2.26.41.6: `26638880912457992`; 2.26.45.10'da rotate oldu, 2.27.2.2'de aynı) | keşif |
| `NewsletterInsights` | `24672564052397921` | owner/admin analitiği |
| `NewsletterPinMessages` / `NewsletterUnpinMessages` | `28521965914059511` / `37386851567568720` | sabitlenmiş-post yönetimi (`message_ids`) |
| `NewsletterBlockUser` | `28321960174148005` (2.26.41.6: `25106066249006236`; 2.26.45.10'da rotate oldu, 2.27.2.2'de aynı) | bir takipçiyi engelle |
| `NewsletterLogExposures` | `24606408825709914` | dizin impression telemetri'si |
| `NewsletterLinkPreviewCheck` | `24188786150796507` | post'lardaki link önizleme domain'lerini doğrula |
| `NewsletterPollVoterList` | `24803802869271956` | bir post'taki anket oyları (`jid`, `vote_hash`) |
| `NewsletterQuestionResponseStateUpdate` | `28955984354029416` (2.26.41.6: `24896618076668076`; 2.26.45.10'da rotate oldu, 2.27.2.2'de aynı) | Soru-Cevap moderasyon durumu |
| `NewsletterLabelAiContent` / `NewsletterLabelPaidPartnership` | `27470054215955630` / `26221505494211174` | post-başı AI-üretimi / ücretli-ortaklık etiketi |
| `NewsletterChangeWamoSub` / `Enable`/`DisableWamoSub` | `25201342542835866` / `25122474967344830` / `31916794074578680` | WhatsApp monetizasyon aboneliği durumu |
| `NewsletterUserReports` / `NewsletterCreateReportAppeal` | `27149305681394065` / `27792557363683798` | kötüye kullanım bildirimi / itiraz |
| `NewsletterEnforcements` / `NewsletterEnforcementAlertStates` | `27089116857425014` / `27640745535604048` | zorlama/askıya alma durumu (kendi `com.whatsapp.newsletterenforcements` paketi) |
| `NewsletterUpdateUserSetting` | `24935528202764688` | kullanıcı-başı UI tercihi (örn. kişi-seçici tooltip sayısı) |
| `FetchNewsletterRankingFeatures` | `24742757908756088` | sıralama sinyali fetch'i (dizin/öneri) |
| `NewsletterCounterIncrement` / `NewsletterCounterDecrement` (2.26.45.10, 2.27.2.2'de mevcut) | `28362058140139120` / `29649372531322040` | sayaç mutasyon çifti; amaç yalnızca isimlerden inferred (çağrı noktası okunmadı) |
| `NewsletterMetadata` | `26629010453445271` | kanal metadata fetch'i (bölüm 8.1); 2.26.41.6 geçişi bu id'yi kaydetmemişti |

Tümü `w:mex` IQ'ları (`type="get"`), şema `whatsapp_mex`, transport §5–8'de görülen paylaşılan `C16880is`/`TreeWithGraphQL` çağrı deseniyle doğrulandı (found). §8'in `NewsletterMetadata`'sının ötesindeki yanıt biçimleri bu geçişte genişletilmedi (unknown).

### 9.1 `FetchNewsletter` yanıt/istek biçimi — WhatsApp **Web** Mex kanıtı (ek kanıt, found/inferred, Web `waVersion 2.3000.1046183720`; bu raporun aksi takdirde analiz ettiği Android 2.26.41.6/2.26.45.10 hedefinde yeniden türetilmedi)

§15'teki "`NewsletterMetadata`'nın ötesindeki çoğu MEX op'unun tam yanıt biçimi" öğesini kısmen kapatır — bir operasyon için (`FetchNewsletter`), Android'de değil **WhatsApp Web**'de. Kaynak: `wa-spec` (`github.com/vinikjkkj/wa-spec`, `packages/mex/`), canlı WhatsApp Web JS bundle'ının günlük otomatik bir extraction'ı (okunabilir minified kaynak, decompile edilmiş bytecode değil) — bu raporun kalanından farklı bir kanıt sınıfı (bu extraction veya bu rapor tarafından hiçbir APK, hiçbir JADX, hiçbir trafik capture'ı yok). Operasyon adı, `docId` ve ham istek/yanıt biçimi literal kaynak token'ları olarak okunur (found); alan-başına yaprak *tipler*, pipeline'ın kendi katmanlı sürecince inferred'dir (call-site coercion'ları, modüller-arası enum tabloları, adlandırma-kuralı sezgileri ve, mevcut olduğunda, ayrı bir canlı-capture aracı) — yöntem için research archive `Protocols/mex-graphql/info.md` ve `research/2.3000.1046183720/upstream-README.md`'ye bakın.

| Öğe | Değer | Tier |
|---|---|---|
| `originalName` | `WAWebMexFetchNewsletterJobQuery` | found |
| `docId` (Web) | `27456920720571478` | found |
| `operationKind` | `query` | found |
| `clientDocId` | bu ve bu capture'da incelenen tüm 205 operasyonda yok | found (absence) |
| Android'le ilişki | §8.1'in Android `NewsletterMetadata` fetch zincirinin (`C208048tR → C208038tQ → C208028tP`) bu raporda hiçbir doc_id literal'i taşımaması; Android istemcisinin eşdeğer fetch için bu aynı `docId`'yi mi yoksa platform-başına ayrı bir tane mi kullandığı çözülmemiş (2.27.2.2 kanıtında değişti: Android asset'i `NewsletterMetadata` = `26629010453445271` listeler, Web'in `27456920720571478` değerinden farklı bir değer; o değer Android kataloğunda hiç geçmez; ikisinin eşdeğer fetch olduğu isimlerden inferred, istek/yanıt biçimleri karşılaştırılmadı) | found (id'ler farklı), inferred (eşdeğerlik) |

**İstek biçimi (bu raporun başka hiçbir yerinde ele alınmadı, found):**

```
variables: fetch_creation_time, fetch_full_image, fetch_pinned_messages,
           fetch_status_metadata, fetch_viewer_metadata, fetch_wamo_sub, input
input: { key: string, type: enum:INVITE|JID, view_role: enum:ADMIN|GUEST|OWNER|SUBSCRIBER }
```

Yani fetch, bir davet kodu veya bir JID ile anahtarlanır (`type` hangisini seçer), ve `view_role` sadece döndürülen bir alan değil, çağıran tarafından sağlanan bir değişkendir.

**§8.2'nin Android-türevli enum'larına karşı yanıt biçimi çapraz kontrolü:**

| Alan | Android (§8.2, found) | Web `FetchNewsletter` (found/inferred) | Not |
|---|---|---|---|
| `state.type` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, DELETED, GEOSUSPENDED, NON_EXISTING, SUSPENDED` (`C9UA`) | `ACTIVE\|DELETED\|GEOSUSPENDED\|NON_EXISTING\|SUSPENDED` | protobuf default sentinel'i hariç eşleşiyor, bunu karşılaştırma-tabanlı bir extractor yapısal olarak gözlemleyemez (inferred sebep) |
| `verification` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, UNVERIFIED, VERIFIED` (`EnumC216369Tx`) | `UNVERIFIED\|VERIFIED` | eşleşiyor, aynı uyarı |
| `viewer_metadata.role` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ADMIN, GUEST, OWNER, SUBSCRIBER` (`C9U4`) | `ADMIN\|GUEST\|OWNER\|SUBSCRIBER` | eşleşiyor, aynı uyarı — rol enum'unda platformlar arası uyum |
| `wamo_sub_status` | `UNSET_OR_UNRECOGNIZED_ENUM_VALUE, ACTIVE, INACTIVE` (`EnumC216229Tj`) | `ACTIVE\|INACTIVE` | eşleşiyor, aynı uyarı |
| follower-count alan adı | `thread_metadata.followers_count` (§8.1) | `subscribers_count` | muhtemelen aynı sayaç için **platformlar arasında adlandırma farklı** — bunun gerçek bir şema farkı mı yoksa platform-başına bir alan takma adı mı olduğu çözülmedi — aynı-kabul edilmek yerine unknown olarak kaydedildi |

Yukarıdaki her Web-tarafı `enum:...` kümesi açık bir alt sınırdır (bundle'daki bir çağıranın gerçekten karşılaştırdığı değerler; research archive `info.md` "Ambiguous or unresolvable claims" §3) — "gözlenen üyeler", kapalı bir şema değil, bu raporun kendi §8.2 Android enum tablolarına zaten uyguladığı aynı uyarı.

**Kapsam sınırı:** bu, §9'da tablolanan 46 `Newsletter*` doc_id'den birini (`FetchNewsletter`) kapatır; diğer 45'in yanıt biçimleri genişletilmemiş kalır, ve §15 öğesi bunların tümü için geçerliliğini korur. Web capture'ı, enum kümelerinin platformlar arası plausible olduğunu doğrular; Android istemcisinin wire formatının byte-byte eşleştiğini doğrulamaz, ve hiçbir doc_id rotasyon kontrolü yapılmadı (`wa-spec` günlük bir pipeline'dır — yukarıdaki `docId`, sadece capture zamanında found olan tek-günlük bir snapshot'tır). 2.27.2.2 için APK'dan kontrol edilemez ve olduğu gibi bırakıldı (research archive `Protocols/mex-graphql`, 2.27.2.2 yeniden doğrulaması).

---

## 10. Depolama

| Tablo | Anahtar sütunlar (found) |
|-------|----------------------|
| `newsletter` | `membership` (indeksli), `invite_code` (indeksli) |
| `newsletter_message` | `(chat_row_id, server_message_id)` üzerinde unique; `is_autodelete_eligible` (indeksli) |
| `newsletter_message_reaction` | `(message_row_id, reaction)` üzerinde unique; `reaction`, `reaction_count` |
| `newsletter_my_reaction_orphan_message` | `(chat_row_id, server_message_id)` üzerinde unique — çağıranın kendi reaksiyonu, hedefinden önce gelmiş |
| `newsletter_admin_profile` | `(chat_row_id, admin_profile_id)` üzerinde unique; `timestamp` (indeksli) |
| `newsletter_subscribers` | `(chat_row_id, type_of_fetch)` üzerinde indeksli |
| `newsletter_scheduled_message` | `(chat_row_id, scheduled_server_id)` üzerinde unique |
| `newsletter_interaction` | `timestamp_ms` ve `(newsletter_jid_row_id, timestamp_ms)` üzerinde indeksli |
| `newsletter_linked_account` | `chat_row_id` üzerinde indeksli |
| `newsletter_pinned_message` | `(chat_row_id, pin_timestamp_ms)` üzerinde indeksli |
| `newsletter_media_clear` | `(chat_row_id, media_type)` üzerinde unique |
| `message_newsletter_admin_invite` (2.27.2.2) | `newsletter_jid_row_id` üzerinde indeksli; bölüm 5 admin-davet mesajı için mesaj-başı tablo |
| `message_newsletter_follower_invite` (2.27.2.2) | `newsletter_jid_row_id` üzerinde indeksli; bölüm 6.1 follower-davet mesajı için mesaj-başı tablo |
| `message_newsletter_fts` (2.27.2.2) | FTS4 virtual tablo, sütunlar `content`, `fts_jid`, `fts_namespace` |

Yukarıdaki on bir tablo/indeksin tümü 2.27.2.2 smali'sinde `CREATE ... IF NOT EXISTS` literal'leri olarak yeniden bulundu (indeks adları ve anahtar sütunlar değişmedi). Son üç satır 2.26.41.6 geçişinde listelenmemişti; sonraki bir build'de mi yeni olduklarına bakılmadı (string olarak found, amaç isimlerden inferred).

Paylaşılan chat altyapısı (`chat`/`chat_view`, `message` çekirdek sütunları), herhangi bir `Jid`-tipli chat için olduğu gibi, gruplar/broadcast listelerindeki gibi yeniden kullanılır (bkz. [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) §3.5) — burada yeniden detaylandırılmadı.

---

## 11. Feature flag'ler

ID'ler `com.whatsapp.newsletter.*` içindeki çağrı noktalarında okunduğu şekilde; varsayılanların tümü bu geçişte çözülmedi (bilinenler işaretli).

| ID | Kontrol ettiği |
|----|----------|
| **3877** | `C2130898y` üzerindeki yerel zorlama-durumu yardımcılarının (`A0w`/`A0x`) okunmasını gate'ler (`SUSPENDED`/`GEOSUSPENDED` kontrolleri) |
| **1777** | dizin filtrelerinde ülke seçici (2.27.2.2: doğrulanmadı, katalog adıyla çelişiyor, bkz. 11.1) |
| **5276** | newsletter→başka-bir-şey göçü UI'si sırasında kanal-kimliği görünümü |
| **6445** | `ShareNewsletterInviteLinkActivity` |
| **6618** | `ViewNewsletterProfilePhoto` |
| **7237** | `NewsletterStatusView` |
| **9096** | `SendNewsletterMessageJob` |
| **12989** | `NewsletterDirectoryCategoriesActivity` |
| **15754** | `GetNewsletterMessagesJob`'da perf-tracker "messages_fetch_end" marker'ı |
| **17985** | `ForwardCounterAcsRepository` (iletilmiş-post sayacı) |
| **19889** | `ForwardCounterApi` |
| **23797** | `NewsletterDescriptionView` |

Kesin varsayılan değerler ve gate'lenen davranışın tam kapsamı "sınıf sadece flag açıkken erişilebilir" ötesinde izlenmedi (çağrı-noktası biçiminden inferred); bu tabloyu, nereye bakılacağının bir haritası olarak ele alın, onaylanmış açık/kapalı varsayılanlar olarak değil (çoğu satır için unknown).

### 11.1 2.27.2.2'de yeniden kontrol (found çağrı noktaları; adlar 2.26.35.8 legacy kataloğundan inferred)

Prop adları `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`'den gelir (daha eski bir build, yani bir kodun adı 2.27.2.2 için inferred); aşağıdaki kataloglanmış her satır için katalogun hedef varsayılanı `false`; bu on kodun 2.27.2.2 shipped varsayılanı yeniden okunmadı (unknown).

| ID | Legacy ad (inferred) | 2.27.2.2 çağrı noktası (smali'de const `0x...`) |
|----|------------------------|---------------------------------------------|
| **3877** (`0xf25`) | katalogda yok | hâlâ `NewsletterManager`, `RemoteNewsletterPinningManager` ve çeşitli `X/` sınıflarında okunuyor (2.26.41.6'daki zorlama-durumu yardımcıları `A0w`/`A0x` atfı yeniden çözülmedi) |
| **5276** (`0x149c`) | `BLUE_ENABLED` | `NewsletterMigrationChannelIdentityView` |
| **6445** (`0x192d`) | `CHANNELS_STATUS_INVITE_LINKS_PRODUCTION_ENABLED` | `ShareNewsletterInviteLinkActivity` |
| **6618** (`0x19da`) | `META_VERIFIED_NEWSLETTER_ENABLED` | `ViewNewsletterProfilePhoto`, `NewsletterInfoActivity` |
| **7237** (`0x1c45`) | `CHANNELS_ADMIN_REPLY_RECEIVER_ENABLED` | `NewsletterStatusView` |
| **9096** (`0x2388`) | `ANDROID_CHANNEL_VIDEO_SERVER_TRANSCODE_UPLOAD` | `SendNewsletterMessageJob` |
| **12989** (`0x32bd`) | `CHANNELS_CATEGORIES_REPLACE_RECOMMENDED_CHANNELS_ENABLED` | `NewsletterDirectoryCategoriesActivity` |
| **19889** (`0x4db1`) | `NEWSLETTER_FORWARD_COUNTER_INFRA_ENABLED` | `ForwardCounterApi` |
| **15754**, **17985**, **23797** | `CHANNELS_OPEN_QPL_IMPROVEMENTS_ENABLED`, `ACS_LISTENER_STRONG_REF_ENABLED`, `CHANNELS_PHONE_NUMBER_LINK_IN_DESCRIPTION_ENABLED` | kodlar hâlâ varsayılan map'lerde, ancak yukarıdaki tabloda adı geçen `com/whatsapp/newsletter` sınıflarında sabit okuması bulunamadı (`GetNewsletterMessagesJob`, `NewsletterDescriptionView` artık göstermiyor); güncel okuyucular unknown |
| **1777** (`0x6f1`) | `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (varsayılan `false`) | `com/whatsapp/newsletter`'da okuma yok; yukarıdaki tablo satırı (dizin filtrelerinde ülke seçici) 2.27.2.2 için yeniden üretilmedi ve katalog adıyla çelişiyor, doğrulanmamış say |

2.27.2.2'de newsletter kodu içinde okunan yeni prop'lar (found; adlar inferred; varsayılanlar research archive'in 2.27.2.2 varsayılan tablolarından): **38274** (`SendNewsletterMessageJob` ve bir okuyucu daha; shipped `false`, debug descriptor `true`); **41999** (`AiContentLabelsBottomSheet`; shipped `false`, debug `true`); **3604** `MEX_NEWSLETTER_KILLSWITCH` (shipped `false`); **17251** `WAMO_SUB_CHANNEL_SUBSCRIPTION_KILL_SWITCH` (shipped `false`, `NewsletterInfoActivity`'de okunur); **25979** `CHANNELS_ANR_HOLDOUT_FIXES_ENABLED` (shipped `false`). Göç gate'leri: bölüm 8.5.

---

## 12. Hata durumları

| Semptom | Neden | Düzeltme / beklenen davranış |
|---------|-------|--------------------------|
| "Kanal takip edilemedi" (`str1c0d`/`str1c0e`) | `NewsletterJoin` başarısız oldu veya bağlantı yok | yeniden dene; bağlantıyı kontrol et |
| "Admin daveti kabul edilemedi. Lütfen tekrar deneyin." (`str0095`) | `NewsletterAcceptAdminInvite` başarısız oldu | yeniden dene |
| "Sahiplik devredilemedi…" (`str106c`/`str2bed`) | `NewsletterChangeOwner` başarısız oldu | daha sonra yeniden dene |
| "Üzgünüz, doğrulanmış bir kanalın adını uygulamadan değiştiremezsiniz." (`str2ca9`; 2.27.2.2'de değişti: "You can't change the name of a verified channel from the app.") | kanal `VERIFIED`; ad istemci tarafında değişmez | destekle iletişime geç (sunucu tarafı; kesin zorlama unknown) |
| Kendi reaksiyonunun eşleşen bir post'u yok henüz | reaksiyon stanza'sı/olayı post'un kendi teslimatıyla yarıştı | post gelene kadar `newsletter_my_reaction_orphan_message`'da tutulur, sonra uzlaştırılır |
| `state.type` = `SUSPENDED`/`GEOSUSPENDED` | kanala karşı zorlama aksiyonu | içerik fetch'i hâlâ `state`'i döndürür; gönderi/admin aksiyonları muhtemelen sunucu tarafında bloklanır (kesin gate unknown) |
| `state.type` = `DELETED`/`NON_EXISTING` | kanal silindi veya hiç var olmadı | istemci yerel `newsletter` satırını düşürmeli (uygulama yolu izlenmedi) |
| Admin-davet aksiyonu = `NOT_SUPPORTED` (`EnumC215899Sc`) | davet/kabul/iptal desteklenmeyen bir bağlamda denendi (örn. rol, build) | generic hata dialog'u, yeniden deneme butonu yok (`str5735`) |

---

## 13. Karıştırılmayacaklar

| Karıştırma | Fark |
|----------------|------------|
| Newsletter (`@newsletter`, tip 21) vs broadcast list (`@broadcast`, tip 3) | newsletter: sunucu-depolamalı, E2E değil, genel follow modeli, roller; broadcast list: sadece kayıtlı kişilere E2E sender-key fan-out — bkz. [WA_BROADCAST_LISTS.md](WA_BROADCAST_LISTS.md) |
| `xmlns="newsletter"` IQ vs `w:mex` `Newsletter*` GraphQL op'ları | IQ = içerik fetch/sayfalama/abonelik (mesajlar, status'lar, zamanlanmışlar, canlı-güncellemeler); MEX = metadata, roller, dizin, moderasyon, monetizasyon |
| `newsletterAdminInviteMessage` (E2E 1:1 mesaj, alan 78) vs `NewsletterAdminInvite` (MEX mutasyonu) | mesaj, kendi son kullanma süresine sahip alıcı-başı bildirimdir; MEX op'u sunucu tarafı verme kaydıdır — ikisi de mevcut, ilişki inferred |
| `newsletterFollowerInviteMessage` (alan 108) vs `newsletterFollowerInviteMessageV2` (alan 113) | aynı payload tipi (`C30585DSf`); çiftlenme sebebi unknown |
| Yerel rol `C9U5` (GUEST/SUBSCRIBED/ADMIN/OWNER) vs wire rolü `C9U4` (…GUEST/ADMIN/OWNER/SUBSCRIBER) | aynı dört rol, farklı ordinal düzen ve farklı string büyük/küçük harf-sırası — ordinal uyumluluğu varsaymayın |
| `reaction_codes` wire değeri (`ALL`/`BASIC`/`BLOCKLIST`/`NONE`, `C9U3`'ten) vs yerel `C9TA` ordinal-string eşlemesi | yerel ordinal 0 (`DEFAULT`), `"DEFAULT"` değil wire string `"BASIC"`'e serialize olur |
| Post-başı reaksiyon depolaması (`newsletter_message_reaction`, toplam sayı) vs normal mesaj reaksiyonları | kanallar her `(mesaj, emoji)` için bir sayaçla bir satır depolar, reaksiyon veren her kullanıcı için bir satır değil |

---

## 14. Komple akış

```
[Admin]  create channel
    │   NewsletterCreate / NewsletterCreateVerified (MEX) ──► [WA Server] allocates <id>@newsletter
    ▼
[Admin]  set name/description/picture, reaction policy
    │   UpdateNewsletterGraphqlJob ──► NewsletterMetadataUpdate (MEX)
    ▼
[Admin]  invite co-admin
    │   C9m6: per-recipient E2E message (newsletterAdminInviteMessage, field 78, own expiration)
    │   + NewsletterAdminInvite (MEX, server-side grant)
    ▼
[Invitee]  NewsletterAcceptAdminInvite (MEX) ──► role GUEST/SUBSCRIBED → ADMIN (C9U5)

[User]  discover channel (directory / shared link https://whatsapp.com/channel/<code>)
    ▼
[Client]  NewsletterJoin (MEX) ──► role → SUBSCRIBED
    ▼
[Client]  <iq xmlns="newsletter" type="get"><messages count view_role=subscriber/></iq>
    │◄── posts, paginated by before/after server_id
    ▼
[User]  views post ──► <receipt type="view"><list><item server_id/></list></receipt> (view count)
[User]  reacts ──► newsletter_message_reaction (aggregate count, own reaction may be orphaned until post lands)

[Admin]  moderates: NewsletterReactionSendersList (who reacted), NewsletterBlockUser,
         NewsletterPinMessages/Unpin, NewsletterUpdateVerification, NewsletterChangeOwner
    ▼
[Owner]  delete channel ──► NewsletterDelete (MEX)
```

---

## 15. Bilinmeyenler

| Öğe | Sebep |
|------|--------|
| E2E admin-davet mesajı ve MEX `NewsletterAdminInvite` vermesi arasındaki kesin ilişki/sıralama | ikisi de kodda mevcut; hangisinin yetkili olduğu, veya birinin diğerini tetikleyip tetiklemediği izlenmedi |
| `newsletterFollowerInviteMessage` (108) ve `…V2` (113)'ün neden bir proto tipini paylaştığı | Java katmanında davranışsal bir ayrım bulunmadı |
| Mesaj-fetch yanıtındaki post-başı görüntülenme-sayısı alan adı/konumu | `messages`/`message_updates` IQ payload'u içinde var olduğu çıkarsanıyor; genişletilmedi |
| Doğrulanmış kanallarda değişmez adın sunucu tarafı zorlanması | istemci sadece statik bir hata string'i gösteriyor |
| `NewsletterMetadata`'nın ötesindeki çoğu MEX op'unun tam yanıt biçimi (2.27.2.2: değişmedi, hâlâ okunmadı; artık 48 op) | bu geçişte okunmadı |
| §11'deki çoğu feature flag için varsayılan değerler | sadece sınıf-erişilebilirliği, onaylanmış varsayılan durum değil |
| `NewsletterCounterIncrement`/`Decrement`'in, `message_newsletter_*` tablolarının, follower-davet gönderim yolunun (`X/3eP`) amacı | 2.27.2.2'de isim/string olarak found, davranış izlenmedi |
| Channels-in-Chats göçünün sunucu tarafı rollout'u (bölüm 8.5) | yalnızca istemci gate'leri okundu; rollout durumu unknown |
| Trafik / canlı sunucu davranışı | hiçbir şey yakalanmadı; sadece statik analiz |

---

## 16. Baileys

Kapsanmadı: `baron-baileys-v2` (bu repodaki diğer raporlarda karşılaştırma temeli olarak kullanılan Baileys fork'u), yazım anında bu APK'ya karşı doğrulanmış, onaylı bir newsletter/channel implementasyonuna sahip değil. Bu rapor için Baileys tarafı kod incelenmedi. Kontrol edilmiş gerçekler olmadan bir Baileys bölümü eklemek bu reponun kanıt kurallarını ihlal eder. `baron-baileys-v2` newsletter desteği sunduğunda, bu bölüm JID'e (tip 21, sunucu `newsletter`), §7.1'in `xmlns="newsletter"` IQ'larına ve §9'un MEX doc_id'lerine karşı doldurulmalıdır.
