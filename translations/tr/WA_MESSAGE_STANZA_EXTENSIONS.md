<!-- src-sha1: 3aa0ead75a4702ef1e090330d439be72ed65662d -->
# WhatsApp Mesaj Stanza Uzantıları — Full RE Report
**Sürüm:** 2.26.35.8 | **Tarih:** 2026-12-03
**Kapsam:** `<message>` stanza'ları üzerindeki çağırana açık `additionalAttributes`/`additionalNodes` yüzeyi, üst seviye attribute kataloğu, doğrudan alt-node kataloğu (`biz`, `meta`, `bot`, `hsm`, `reporting`, şifreleme/teslimat node'ları), 34 handler'lık statik envanter, companion-support allowlist'i, Baileys-fork relay yardımcıları, 2.26.47.6'ya kadar sürümler arası kelime dağarcığı kararlılığı

---

## 1. Genel Bakış

Baileys, `relayMessage` üzerinde iki düşük seviyeli kaçış kapısı sunar: `additionalAttributes`, dış `<message>` elemanının attribute kümesini genişletir; `additionalNodes` ise şifrelenmiş mesaj içeriğinin yanına doğrudan alt node'lar ekler (`enc`, `participants` vb.). İkisi de transport metadatasıdır. Hiçbiri ikinci bir mesaj gövdesi değildir ve hiçbiri WhatsApp arayüzünü uydurmak için genel bir mekanizma değildir — gerçek balon/özellik içeriği hâlâ şifrelenmiş protobuf payload'dan gelir; stanza seviyesindeki veri sadece onu sınıflandırır, yönlendirir veya doğrular.

| Varlık | Ne olduğu | Sahip |
| --- | --- | --- |
| `additionalAttributes` | `<message id to type ...>` üzerine birleştirilen ek anahtar/değer çiftleri | Çağıran (Baileys `relayMessage` seçeneği) |
| `additionalNodes` | Baileys'in kendi oluşturduğu alt node'ların ardına eklenen ek XML alt elemanları | Çağıran (Baileys `relayMessage` seçeneği) |
| Android handler arayüzü | `InterfaceC31216Dkn`, 34 uygulayan sınıf, her biri gelen bir stanza üzerindeki bir attribute/node grubunu okur | Android istemci (alım tarafı) |
| Companion-support allowlist'i | Kabul edilen mesaj `type`'larının ve doğrudan alt-tag adlarının sabit kümesi | Android istemci (alım tarafı) |

Çağıran tarafından sağlanan bir attribute veya node'un etkisi, ancak eşleşen bir Android handler'ı onu okuduğunda **ve** eşlik ettiği şifrelenmiş payload sınıflandırmayla uyuştuğunda ortaya çıkar. Eşleşen payload'u olmayan bir sınıflandırıcı, veya eşleşen sınıflandırıcısı olmayan bir payload, içerik üretmez; bir reddediş veya "desteklenmeyen mesaj" durumu üretir — asla keyfi render edilmiş metin üretmez.

---

## 2. Kanıt temeli ve yöntem

- **Android 2.26.35.8'de `found`**: mesaj-stanza handler arayüzü `InterfaceC31216Dkn`'i uygulayan 34 sınıfın tamamının statik JADX analizi, bu arada sadece alternatif decompiler modlarında kurtarılabilen metotlar da dahil (34 sınıftan 8'inde birincil modda düzgün decompile olmayan en az bir metot vardı; alanları çevredeki metotlardan, doğrusal bytecode'dan, builder'lardan veya alt tüketicilerden doğrulandı — bkz. §9).
- **Yerel Baileys fork'unda `found`**: WhiskeySockets Baileys `7.0.0-rc13` tabanlı bir checkout fork'taki gönderici ve alıcı taraf kodu.
- **Genel istemcilerde `found`**: güncel WhiskeySockets Baileys ve whatsmeow kaynağı, bağımsız bir protokol çapraz kontrolü olarak kullanıldı.
- **`tested on`**: sadece tarayıcı çıkarımı ve deterministik kaynak-seviyesi okumalar. Bu konu için iki hesaplı gönderim testi veya görsel-render testi yapılmadı.
- **Sürümler arası yeniden doğrulama**: 34 handler'lık tam çıkarım, 2.26.35.8'in obfuscate edilmiş sembol kümesine (`InterfaceC31216Dkn` ve sabit erişimci metot adları) sabitlenmiştir ve build'ler arasında ProGuard/R8 yeniden eşlemesine dayanmaz. Sonraki geçişler (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6), handler/sınıf grafiğinin kendisini değil, sadece **string-literal kelime dağarcığını** — attribute ve node adlarını — kod ağacı üzerinde eksiksiz `grep` ile yeniden doğruladı. Bu yeniden doğrulamanın ne bulduğu ve neyi `unknown` olarak bıraktığı için bkz. §11.
- Bilinmeyen anlamlar tahmin edilmek yerine bilinmeyen olarak bırakılır. Özellikle, Android'in `edit` dispatcher'ı `3` değerini kabul eder; hiçbir geçişte bunun güvenilir bir anlamı kurtarılamadı.

---

## 3. Stanza yerleşimi

```text
message [id, to, type, ...additionalAttributes]
    enc
    participants
    device-identity
    reporting
    tctoken or cstoken
    ...additionalNodes
```

Otomatik üretilen alt elemanların tam kümesi sohbet tipine, retry durumuna, şifreleme moduna ve sunucu yeteneklerine bağlıdır. Bir newsletter mesajı özel bir durumdur: `plaintext` taşır ve ek attribute'lar kabul eder, ancak incelenen Baileys newsletter dalı, ortak `additionalNodes` ekleme adımından önce return eder, bu nedenle çağıran tarafından sağlanan node'lar bu dalda sessizce düşürülür (fork'a özgü; bkz. §10).

Çağıran tarafından sağlanan attribute'lar Baileys'in ürettiği `id`, `to` ve `type`'tan **sonra** birleştirilir. Bu nedenle bir çağıran, transport açısından kritik değerleri yanlışlıkla ezebilir. `id`, `to`, `from`, `t` veya `type`'ı `additionalAttributes` üzerinden sağlamayın; normal `relayMessage` parametrelerini kullanın.

---

## 4. Etki sınıfları

| Sınıf | Anlam | Doğrudan görünür sonuç |
| --- | --- | --- |
| Routing | Bir cihaz, identity namespace'i veya retry hedefi seçer | Yok |
| Encryption | Ciphertext'i tanımlar veya bir cihazı/token'ı doğrular | Yok |
| Parser dispatch | Şifrelenmiş protobuf için decoder'ı seçer | Kendi başına yok |
| Association | Payload'u başka bir mesaj, thread, anket veya etkinlikle ilişkilendirir | Sadece payload ve ilişki geçerliyse |
| Presentation metadata | Güvenilir business, bot, status veya newsletter bağlamı ekler | Doğrulama sonrası bazen |
| Reporting | Bütünlük, kötüye kullanım, kalite veya atfetme metadatası | Yok |
| Failure marker | Alıcıya içeriğin kullanılamadığını veya atlandığını bildirir | Bir placeholder veya reddediş üretebilir |

---

## 5. Üst seviye attribute'lar

### 5.1 Transport ve yaşam döngüsü

| Attribute | Üretici veya tüketici | Anlam ve gözlenen etki | Çağıran rehberliği |
| --- | --- | --- | --- |
| `id` | Baileys ve Android | Stanza tanımlayıcısı ve ilişkilendirme hedefi | Rezerve; `messageId` kullanın |
| `to` | Baileys ve sunucu | Hedef sohbet veya retry cihazı | Rezerve |
| `from` | Sunucu ve alıcı istemci | Kaynak sohbet/hesap | Alım tarafı; uydurmayın |
| `type` | Baileys ve Android | Geniş stanza sınıfı: `text`, `media`, `reaction`, `poll`, `event` | Baileys'in türetmesine bırakın; bilinen bir retry için `originalStanzaType` mevcut |
| `t` | Sunucu ve alıcı istemci | Sunucu/mesaj zaman damgası | Alım tarafı |
| `notify`, `display_name` | Sunucu ve alıcı istemci | Gönderici görünen ad metadatası | Mesaj gövdesi render'ı yok; alım tarafı |
| `count` | Gönderici/alıcı | Zarfa bağlı retry veya teslimat sayacı | Kütüphane tarafından yönetilir |
| `offline` | Android parser | Bir offline zarfı işaretler | Teslimat kaydı, doğrudan UI yok |
| `dhash` | Android parser | Opak teslimat hash'i | Doğrudan UI yok; sunucu/istemci tarafından yönetilir |
| `expiration` | Baileys ve Android | Saniye cinsinden ephemeral süre | Baileys bunu grup metadatasından ekler |
| `eph_setting` | Android broadcast yolları | Broadcast routing'ine eklenen ephemeral ayar | Kütüphane tarafından yönetilir |
| `device_fanout` | Baileys | Hedefli birebir bir retry'de `false` | Retry kontrolü, UI yok |
| `server_id` | Newsletter parser | Sunucu tarafı newsletter tanımlayıcısı | Alım tarafı |
| `sts` | Android parser | Opak stanza durumu/zaman damgası metadatası | İzole bir renderer bulunamadı |

---

### 5.2 Kimlik ve adresleme

| Attribute | Anlam | Alım tarafı etkisi | Çağıran rehberliği |
| --- | --- | --- | --- |
| `addressing_mode` | Bir grup/broadcast zarfı için `lid` veya `pn` adreslemesini seçer | Hangi tanımlayıcının birincil olduğunu ve hangisinin takma ad olarak saklandığını kontrol eder | Grup metadatasının bunu seçmesine bırakın |
| `participant` | Birincil gönderici veya hedeflenen katılımcı | Grup katılımcısı veya retry hedefi olur | Retry'ler için Baileys'in `participant` seçeneğini kullanın |
| `participant_pn`, `participant_lid`, `participant_username` | Katılımcı için alternatif kimlik | `participantAlt` gibi kimlik takma adlarını doldurur | El ile uydurmayın |
| `sender_pn`, `sender_lid`, `username` | Alternatif gönderici kimliği | PN/LID/username migrasyonunu çözümler | Alım tarafı veya identity-store tarafından üretilir |
| `peer_recipient_pn`, `peer_recipient_lid`, `peer_recipient_username` | Peer alıcının alternatif kimliği | Birebir veya cihaz başına bir zarfın diğer tarafını çözümler | Kütüphane/sunucu tarafından üretilir |
| `recipient` | Kendi cihazına fanout/retry sırasında orijinal mantıksal hedef | `to` bir cihaz JID'i olduğunda sohbet hedefini korur | Baileys bunu otomatik olarak ekler |
| `recipient_pn`, `recipient_lid` | İncelenen fork'ta alternatif alıcı kimliği | Yerel Baileys decoder bunu `remoteJidAlt`'a eşler; whatsmeow benzer `peer_recipient_pn`/`peer_recipient_lid` yolunu kullanır | Kanıtlanmış bir Android 2.26.35.8 Java üreticisi yok; enjekte etmeyin. **(2.26.49.6/2.27.2.2'de değişti, `found`):** `recipient_pn`'in bir Android üreticisi var: `SendE2EMessageJob` içinde `participant`/`recipient` yanında koşullu bir emit (`X/Eu7`'deki ikinci eşleşme onu yalnızca bir attribute map'ten çıkarır); `recipient_lid`'in hâlâ yok (tek `recipient_lid` literal'i, `trusted_contact_token` yanındaki bir GraphQL çağrı girdisidir, stanza attribute'u değil) |
| `recipient_latest_lid` | Android kimlik parser'ı | Migrasyon için bilinen en yeni LID'i sağlar | Identity-store/sunucu tarafından üretilir |
| `category` | Mesaj rota kategorisi | `peer`, peer-mesaj yolunu seçer; sıradan gönderimler bunu atlar | Sadece kanıtlanmış bir peer-operasyon yardımcısı üzerinden kullanın |
| `is_sender` | Android parser | Gönderici-yönü işaretçisi | Alım tarafı/kütüphane tarafından yönetilir |

Bu alanlar kimlik çözümlemesini, şifre çözme routing'ini ve veritabanı anahtarlarını etkiler. Bir mesajın nasıl göründüğünü **değiştirmezler**. Yanlış bir takma ad, yanlış atfetmeye, çift sohbetlere, başarısız şifre çözmeye veya tamamen reddedilmeye yol açabilir.

---

### 5.3 Mutasyon ve sınıflandırma

| Attribute | Bulunan değerler | Etki | Doğrudan render |
| --- | --- | --- | --- |
| `edit` | boş/`0`, `1`, `2`, `3`, `7`, `8` | Mutasyon handler'ını seçer (`C30299DLn`) | İlişkili protobuf'a bağlıdır; metadata tek başına hiçbir şey yapmaz |
| `verified_name` | Metin | Eski verified-name metadatası | Sadece business doğrulamasından sonra güvenilir |
| `verified_level` | Doğrulama seviyesi token'ı | Verified-name verisine eşlik eden doğrulama seviyesi | Keyfi balon metnini değil, verified-business durumunu etkileyebilir |

**(2.27.2.2, `found`):** alıcının `edit` parser'ı (`X/Eua`) değeri `parseInt` ile okur ve tam olarak `8`, `7`, `3`, `2`, `1` üzerinde dallanır; başka her şey `EditInfoMessageStanzaParser/parseAttributes unrecognizededit` loglar. Boş bir attribute edit yok demektir; ayrı bir `0` dalı görülmedi, yani yukarıda listelenen `0` ayrı bir değer değil, boş/yok durumudur (`inferred`).

İncelenen Baileys göndericisi, düzenlemeler için `edit="1"`, pinler için `2`, kendi geri alma için `7` ve yönetici silmesi için `8` yayar. Android 2.26.35.8, `3`'ü kabul eder ancak anlamı **çözülmemiştir** (`unknown`) — diğer beş değerden herhangi birine benzetilerek atanmamalıdır.

---

## 6. Doğrudan alt node'lar

### 6.1 Şifreleme ve teslimat node'ları

| Node | Şekil veya üretici | Etki | Render |
| --- | --- | --- | --- |
| `enc` | Baileys şifreleme katmanı | Ciphertext ve şifreleme metadatasını taşır | Gerçek protobuf mesajına şifresi çözülür |
| `participants` / `to` | Baileys cihaz fanout'u | Cihaz başına şifrelenmiş payload'lar ve takma adlar | Yok |
| `device-identity` | Baileys imzalı cihaz kimliği | İlk/retry gönderimlerde cihaz materyalini doğrular | Yok; geçersiz veri işlemeyi başarısız kılabilir |
| `registration` | Android parser'da tam olarak dört byte (2.26.35.8) | Cihaz kayıt materyali | Yok; hatalı uzunluk reddedilir. **(2.27.2.2, `inferred`):** `X/Eur` hâlâ `registration`'ı okur ve uzunluğunu kontrol eder, ancak genişlik sabiti çözülmedi; yani yalnızca kontrol yeniden doğrulandı, 4 byte'lık genişlik değil |
| `tctoken` | Sunucu tarafından verilmiş ve saklanmış byte'lar | Güvenilir-kişi kötüye kullanım önleme token'ı | Yok |
| `cstoken` | İncelenen fork'ta client HMAC fallback'i | Soğuk-kişi kötüye kullanım önleme token'ı | Yok |
| `padding` | İkili dolgu | Trafik/retry padding'i | Yok |
| `unavailable` | Boş işaretçi, sadece `enc` olmadan kabul edilir | Kullanılamayan içeriği bildirir | Kullanılamayan bir placeholder'a yol açabilir; `enc` ile `unavailable` birlikte reddedilir |
| `bypassed` | Boş işaretçi | Android'in bypass flag'ini ayarlar | İzole bağımsız bir renderer yok |

Android ve Baileys genelinde bulunan `enc` attribute'ları şunları içerir: `v`, `type`, `count`, `mediatype`, `native_flow_name`, `duration`, `decrypt-fail`, `phash`, `state` ve `session_type`. Bunlar şifrelenmiş zarfı tanımlar ve `additionalAttributes`'a değil, `enc`'e aittir.

---

### 6.2 Sınıflandırma ve parser-dispatch node'ları

| Node | Anlam | Render sonucu |
| --- | --- | --- |
| `biz` | Business/native-flow sınıflandırıcısı ve business metadatası | Bir decoder seçer; gerçek butonları, listeyi, ürünü veya metni hâlâ şifrelenmiş protobuf sağlar |
| `meta` | İlişkilendirme ve özellik metadatası | Eşleşen bir anket, etkinlik, zamanlama, thread, status veya uygulama yolunu etkinleştirir |
| `bot` | Bot-mesaj metadatası | Bot routing/edit durumunu değiştirebilir; kendi başına içerik yok |
| `hsm` | Şablon kategorisi/etiketi sınıflandırması | Şablon işlemesini ve politikasını etkiler, mesaj metnini değil |
| `automated` | Otomasyon işaretçisi | Android bir flag kaydeder; ayrı bir UI renderer'ı bulunamadı |
| `multicast` | Multicast işaretçisi | Android multicast durumunu kaydeder; ayrı bir UI yok |
| `url_text`, `url_number` | Boş URL sınıflandırma işaretçileri | Android flag'leri kaydeder; bağımsız bir link veya önizleme oluşturulmaz |
| `rcat` | Opak ikili kategori verisi | Kodlanmış metadata olarak saklanır; izole edilmiş renderer yok |

---

### 6.3 Güven, raporlama ve sunum node'ları

| Node | Şekil | Etki |
| --- | --- | --- |
| `verified_name` | `v="1"` ve sertifika byte'ları | Sertifika/durum doğrulaması başarılı olduğunda verified-business kimliğini günceller |
| `reporting` | İç içe `message`, reporting token'ı ve etiket | Bütünlük/kötüye kullanım raporlaması; balon UI'si yok |
| `plaintext` | Newsletter payload byte'ları | Newsletter mesaj gövdesi; özel non-E2EE transport dalı |
| `votes`, `vote`, `reaction` | Newsletter'a özgü alt elemanlar | Newsletter oy/reaksiyon işlemesi |

`verified_name`, `device-identity`, `registration`, `reporting`, `tctoken` veya `cstoken`'ı başka bir mesajdan kopyalamayın. Değerleri kimliğe, mesaja veya hesaba bağlıdır.

---

## 7. `biz` node kataloğu

Android 2.26.35.8 şu business şekillerini tanır:

```text
biz [campaign_id, notification_cta, privacy_mode_ts, host_storage, actual_actors,
     native_flow_name, biz_bot]
    interactive [type=native_flow, v=1]
        native_flow [name]
    list [type=product_list]
    buttons
    quality_control [source_type, decision_id]
        decision_source [value]
```

| Payload ailesi | Gerekli sınıflandırıcı şekli | Etki |
| --- | --- | --- |
| Split payment | `biz native_flow_name="split_payment"` | Split-payment native-flow decoding'ini seçer |
| Product list | `biz/list type="product_list"` | Product-list decoding'ini seçer |
| Order details | `biz native_flow_name="order_details"` | Order-details decoding'ini seçer |
| Multi-product message | `biz/interactive type="native_flow" v="1"/native_flow name="mpm"` | MPM native-flow decoder'ını seçer |
| Generic native flow | Payload'un gerçek flow adıyla aynı iç içe `interactive` şekli | Eşleşen decoder'ı doğrular ve seçer |

Stanza'daki flow adı, şifrelenmiş mesajla uyuşmalıdır. İlgisiz protobuf verisi etrafına bir `quick_reply`, `mpm` veya başka bir `biz` node eklemek, o veriyi interaktif bir mesaja dönüştürmez; Android'in native-flow handler'ı (`C30285DLz`) zarf ve payload sınıflandırmasını karşılaştırır ve bir uyumsuzluk desteklenmeyen içerik veya başarısız parsing'e yol açabilir.

Diğer `biz` alanları içerik değil metadatadır:

- `campaign_id` (`C23919Agy`) bir premium/business kampanyasını ilişkilendirir.
- `notification_cta` (`C30280DKu`) bir bildirim call-to-action sınıflandırması seçer.
- `privacy_mode_ts`, `host_storage`, `actual_actors` (`DL1`) business gizlilik/depolama aktörlerini tanımlar.
- `quality_control` (`C30290DLe`) doğrudan bir balon renderer'ı olmayan karar-analizi metadatası sağlar.
- `biz_bot="1"` (`C76953au`), geçerli bot bağlamıyla birlikte, bir bot-business eğitim sistem mesajını tetikleyebilir. Keyfi metin göstermenin genel bir yolu değildir.

Yerel Baileys fork'u şu anda geniş wrapper/özel mesaj şekilleri için bir `quick_reply` business node'u enjekte eder ve `buttons`, `buttons_response`, `interactive_response`, `list` veya `list_response` sınıflandırıcı alt elemanları ekler. **Bu davranış güncel genel Baileys'te bulunmamıştır ve fork'a özgüdür** — bunu evrensel bir WhatsApp gereksinimi olarak ele almayın.

---

## 8. `meta` node kataloğu

| Şekil | Bulunan değerler | Amaç ve etki |
| --- | --- | --- |
| `meta polltype="..."` | `creation`, `vote`, `edit`, `add_option` | Anket operasyonunu seçer (`C30282DKw`); eşleşen anket protobuf'u zorunludur |
| `meta event_type="..."` | `creation`, `edit` | Etkinlik operasyonunu seçer (`C30281DKv`); eşleşen etkinlik protobuf'u zorunludur |
| `meta appdata="..."` | `default`, `group_history`, `member_tag`, diğerleri sunucu tarafından tanımlanabilir | Uygulamaya özgü bir handler'ı yönlendirir (`C30287DLb`) |
| `meta tag_reason="user_update" appdata="member_tag"` | Tam gönderici yardımcı şekli | Üye-etiketi güncelleme sınıflandırması |
| `meta type="scheduled_message" st="seconds"/key rkid="id"` | Zamanlama ve zamanlamayı kaldırma şekilleri | Koşullu-açılım zamanlama metadatasını taşır (`C30293DLh`); key/içerik, zamanlanmış payload ile eşleşmelidir |
| `meta content_type="..."` | Sunucu/istemci sınıflandırma token'ı | İçerik sınıflandırmasını saklar (`C30295DLj`); gövde UI'si yok |
| `meta origin="..."` | `ctwa`, `group_status`, `general` | Mesaj kökenini kaydeder (`C76943at`) |
| `meta capi="true"` | Boolean | CAPI-kökenli işaretçi (`C30286DLa`) |
| `meta target_id`, `target_sender_jid`, `target_chat_jid`, `from` | Mesaj/sohbet tanımlayıcıları | Bot/CoEx ilişkilendirmesi ve routing'i |
| `meta thread_msg_id`, `thread_msg_sender_jid` | Mesaj tanımlayıcıları | Thread/yanıt ilişkilendirme metadatası (`DLY`) |
| `meta is_status_mention="true"` | Boolean | Status mention sınıflandırması (`DL2`) |
| `meta is_group_status_mention="true"` | Boolean | Grup-status mention sınıflandırması |
| `meta status_setting` | `denylist`, `allowlist`, `closefriends`, `contacts`, `customlist` | Status-izleyici sınıflandırması (`DL4`) |
| `meta status_mentioned` | Boolean/token | Status mention durumunu işaretler |
| `meta/mentioned_users/to jid="..."` | JID listesi | Status'ta bahsedilen alıcılar |
| `meta/mention_source/to jid="..."` | JID listesi | Status mention kaynağı |
| `meta sender_country_code`, `sender_account_kind` | Gönderici sınıflandırması | Kimlik/telemetri metadatası |
| `meta is_group_status`, `read` | Boolean/token | Grup-status ve okunma-durumu metadatası |
| `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Ondalık saniye | Müşteri memnuniyeti son kullanma/bekleme süresi (`C30283DKx`) |
| `meta is_wamo_sub="true"`, `original_msg_t`, `msg_edit_t` | Newsletter metadatası | Newsletter abonelik/düzenleme kaydı |
| `meta/admin_profile` | `id`, iç içe `name`, iç içe `direct_path`/`id` ile `picture` | Newsletter yöneticisi sunum metadatası |
| `meta/paid_partnership`, `meta/ai_content` | Boş veya sunucu tanımlı metadata | Newsletter etiketleri/sınıflandırması |
| `meta message_association_type` | İlişkilendirme enum/token'ı | Başka bir mesajla ilişkiyi sınıflandırır |

Zamanlama node'u sade bir zamanlayıcı anahtarı değildir: açılım anahtarı, key tanımlayıcısı, şifrelenmiş `conditionalRevealMessage`, sunucu açılım olayı ve zaman damgaları tek bir protokolü oluşturur. Bu node'u el ile eklemek yerine fork'un zamanlanmış-mesaj yardımcısını kullanın.

**`meta deprecated_lid_session` — kaldırıldı (satır içi sürüm etiketi, 2.26.35.8'de found, 2.26.45.10'da kaldırıldığı doğrulandı, found):** bu eski LID-session uyumluluk flag'i 2.26.35.8'de mevcuttu (`found`) ve 2.26.41.6'da hâlâ mevcuttu. Her iki build'in tüm kod ağacında (`smali*/`, `res/`, `assets/`), her olası varyant dahil (`lid_session`/`lidsession`), eksiksiz büyük/küçük harf duyarsız bir grep ile, sıfır sonuç vererek, Android 2.26.45.10 veya WA Business 2.26.45.7'de tam bir string literal olarak **bulunamadı**. Yakın eşleşmeler sadece ilgisiz bir protobuf alanı (`is_syncd_pure_lid_session`, `LX/L9G;`, alan numarası 2) ve regex yanlış pozitifleridir (`isValidSession` vb.). 2.26.47.6'da iki bağımsız decode ağacı (apktool smali ve tam bir jadx java kaynak ağacı) üzerinde yeniden doğrulandı, smali'ye özgü bir yanlış negatif olasılığı elendi. **`found`**: literal 2.26.45.10, 2.26.45.7 ve 2.26.47.6'da yoktur. **`inferred`**: bu, geçiş dönemi PN→LID migrasyon-uyumluluk flag'inin gerçek bir kullanımdan kaldırılmasıdır, bir yeniden adlandırma değildir — hiçbir geçişte concatenation ile oluşturulmuş bir ardıl kandidat veya yeniden adlandırılmış bitişik bir sınıf bulunamadı. Tam sürümler arası iz için bkz. §11.

---

## 9. `bot`, `hsm` ve `reporting`

Güncel çapraz-istemci bot metadatası `bot` alt elemanı üzerinde `edit`, `edit_target_id` ve `sender_timestamp_ms`'i içerir. Android ayrıca peer-kategorisi ve WASA mesajlarını özel yollar üzerinden yönlendirir (`C30284DKy`) ve `meta target_*` alanlarını kullanabilir. Bu alanlar, geçerli bir bot payload'u ve kabul edilmiş bot kimliği olmadan Meta AI render'ı oluşturmaz.

`hsm`, Android 2.26.35.8'de (`C30289DLd`) şu sınıflandırmaları kabul eder:

- `category`: `OTP`, `TRANSACTIONAL`, `NON_TRANSACTIONAL`, `OTHER`;
- `tag`: `AUTHENTICATION`, `UTILITY`, `MARKETING`.

`reporting`'in gözlenen yapısı şu şekildedir (`C30291DLf` tarafından okunur; `C30298DLm` ayrıca `multicast` flag'ini ve ikinci bir `reporting` yüzeyini okur):

```text
reporting
    message [id]
        reporting_token [v] <binary token>
        reporting_tag <binary tag>
```

Etiket, Android parser'ı tarafından zorunlu kılınır. Baileys, raporlama token'larını uygulanabilir olduğunda gerçek mesaj sırrından ve serileştirilmiş mesajdan türetir — el yazısı placeholder byte'lar eşdeğer değildir.

---

## 10. Handler envanteri (2.26.35.8 statik haritası)

`InterfaceC31216Dkn`'i 34 sınıf uygular. Obfuscate edilmiş adlar sürüme özgüdür ve protokol adları değildir; diğer build'lere taşınmaları beklenmez (§11'de doğrulandı — arayüzün kendisi 2.26.45.10 veya 2.26.47.6'da yeniden bulunamadı).

| Handler | Okunan yüzey | Gözlenen rol | Render sonucu |
| --- | --- | --- | --- |
| `C23918Agx` | `enc duration` | Canlı konum süresi/sonlandırması | Şifre çözme sonrası canlı-konum durumunu etkiler, sadece stanza düzeyinde bir UI değil |
| `C23919Agy` | `biz campaign_id` | Premium/business kampanya ilişkilendirmesi | Doğrudan bir renderer bulunamadı |
| `C23920Agz` | üst seviye `verified_name`, `verified_level`; `verified_name v` sertifikası | Verified-business kimlik işlemesi | Sadece doğrulama sonrası güvenilir business sunumunu etkileyebilir |
| `C23925Ah4` | newsletter `server_id`, `edit`, `plaintext`, votes/reaction ve newsletter `meta` | Newsletter mesajı, düzenleme ve yönetici metadatası | Newsletter gövdesini ve etiketleri etkileyebilir; özel transport yolu |
| `C30280DKu` | `biz notification_cta` | Bildirim CTA sınıflandırması | CTA davranışı eşleşen payload/bağlam gerektirir |
| `C30281DKv` | `meta event_type` | Etkinlik operasyonu sınıflandırıcısı | Eşleşen etkinlik protobuf'u gereklidir |
| `C30282DKw` | `meta polltype` | Anket oluşturma/oy/düzenleme/seçenek-ekleme sınıflandırıcısı | Eşleşen anket protobuf'u gereklidir; geçersiz oy zarfı reddedilir |
| `C30283DKx` | `meta tm_csat_exp_ts`, `tm_csat_cooldown` | Müşteri memnuniyeti son kullanma/bekleme süresi | Mesaj balonu UI'si yok |
| `C30284DKy` | `category=peer`; bot/CoEx hedef metadatası; `enc type=msmsg` kontrolleri | Bot ve peer-mesaj routing'i | Bot render'ı geçerli bot payload'u ve kimliği gerektirir |
| `C30285DKz` | `biz`, iç içe native-flow sınıflandırıcısı, buttons/list ve `hsm` | Native-flow/business decoder seçimi ve uyumluluk doğrulaması | Sınıflandırıcı tek başına UI oluşturmaz; uyumsuzluk başarısız olabilir |
| `C30286DLa` | `meta capi` | CAPI-köken flag'i | Doğrudan UI yok |
| `C30287DLb` | `meta appdata` | Uygulamaya özgü sınıflandırma | Eşleşen uygulama handler'ına bağlıdır |
| `C30288DLc` | Çözümlenmiş alan bulunamadı | Bu build'de no-op handler | Bulunamadı |
| `C30289DLd` | `hsm category`, `tag` | Şablon politikası/kategori sınıflandırması | Gövde içeriği yok |
| `C30290DLe` | `biz/quality_control` ve `decision_source` | Kalite/pazarlama karar metadatası | Doğrudan UI yok |
| `C30291DLf` | `reporting/message/reporting_token/reporting_tag` | Reporting token doğrulaması/saklanması | Doğrudan UI yok |
| `C30292DLg` | mesaj `type`'ı ve doğrudan-alt allowlist'i | Companion-support doğrulaması | Bilinmeyen alt eleman/type desteklenmeyen hale gelebilir |
| `C30293DLh` | zamanlanmış `meta type`, `st`, `key rkid` | Koşullu-açılım zamanlama metadatası | Sadece eşleşen şifrelenmiş zamanlanmış payload ve sunucu açılımıyla çalışır |
| `C30294DLi` | `offline`, `dhash`, `bypassed`, `registration`, `device-identity` | Teslimat, kayıt ve cihaz kimliği | İçerik UI'si yok; hatalı biçimli kayıt reddedilir |
| `C30295DLj` | `meta content_type` | İçerik sınıflandırması | İzole bir doğrudan UI yok |
| `C30296DLk` | `unavailable` vs `enc` | Kullanılamayan-içerik doğrulaması | Placeholder seçebilir; eşzamanlı `enc` ve `unavailable` geçersizdir |
| `C30297DLl` | PN/LID/username kimlik attribute'ları ve gönderici metadatası | Kimlik namespace'i ve takma ad çözümlemesi | UI yok; atfetmeyi, şifre çözmeyi ve saklama anahtarlarını etkiler |
| `C30298DLm` | `multicast`, `reporting` | Multicast flag'i ve reporting parser'ı | Doğrudan UI yok |
| `C30299DLn` | üst seviye `edit` | `0`, `1`, `2`, `3`, `7`, `8` değerleri için mutasyon dispatch'i | Payload'a bağlı; `3` değeri çözülmemiş kalır |
| `C76933as` | üst seviye `expiration` | Ephemeral süre sonu | Mesaj ömrünü etkiler |
| `C76943at` | `meta origin` | CTWA/grup-status/genel köken | Bağımsız UI yok |
| `C76953au` | `biz biz_bot=1`, hedef sohbet | Business-bot eğitim durumu | Bir bot-business eğitim sistem mesajı ekleyebilir |
| `DL0` | broadcast `eph_setting`, `enc count`, alıcı başına takma adlar | Broadcast cihaz fanout'u | Doğrudan UI yok |
| `DL1` | `biz privacy_mode_ts`, `host_storage`, `actual_actors` | Business gizlilik/depolama aktörü metadatası | Doğrudan UI yok |
| `DL2` | status-mention flag'leri | Status/grup-status mention doğrulaması | Geçerli bir status payload'uyla status mention davranışını etkiler |
| `DL3` | ikili `rcat` | Opak kategori saklama | İzole bir renderer yok |
| `DL4` | status izleyicisi, bahsedilen kullanıcılar ve mention kaynağı | Status izleyici/mention routing'i | Status görünürlüğünü ve mention semantiğini etkileyebilir |
| `DLY` | thread mesaj ID'si ve gönderici JID'i | Thread ilişkilendirmesi | Destekleyen yüzeylerde geçerli bir mesajı gruplayabilir/ilişkilendirebilir |
| `DLZ` | `url_text`, `url_number` | URL sınıflandırma flag'leri | URL taşıyan içerik olmadan link veya önizleme oluşturulmaz |

### 10.1 Companion-support allowlist'i

Kurtarılan doğrulayıcı (`C30292DLg`), mesaj type'ları `text`, `media`, `reaction`, `poll` ve `event`'i, ve doğrudan alt elemanlar `enc`, `device-identity`, `verified_name`, `url_text`, `url_number`, `padding`, `biz`, `meta`, `automated`, `multicast`, `rcat`, `reporting`, `bot`, `hsm` ve `registration`'ı kabul eder. `participants` ve `unavailable`, bu düz allowlist yerine özel yollarda işlenir. Newsletter mesajlarının kendi `plaintext`, oy ve reaksiyon yolları vardır.

### 10.2 Decompiler sınırları

Sekiz handler, mevcut JADX modlarında düzgün decompile olmayan en az bir metot içeriyor: `C23919Agy`, `C23925Ah4`, `C30283DKx`, `C30284DKy`, `C30289DLd`, `C30291DLf`, `C30292DLg` ve `C30297DLl`. Belgelenen alanları çevredeki metotlardan, doğrusal bytecode çıktısından, builder'lardan veya alt tüketicilerden doğrulandı — burada hiçbir eksik dal kanıtlanmış olarak yok diye sunulmamıştır.

---

## 11. Sürümler arası kelime dağarcığı kararlılığı (2.26.45.10, WA Business 2.26.45.7, 2.26.47.6, 2.26.49.6, 2.27.2.2)

**Satır içi sürüm etiketi — 2.26.45.10/2.26.45.7/2.26.47.6, found/inferred/unknown karışımı.** Yukarıdaki 34 handler'lık çıkarım, yeniden adlandırılmış bir sembol kümesine karşı extractor'ı yeniden çalıştırmadan türetilemez; bu da bu konunun araçlarının bir geçişte izin verdiğinden daha kapsamlı bir jadx kaynak ağacı gerektirir. Aşağıdaki, **sadece kelime dağarcığına** yönelik bir yeniden doğrulamadır: §5–§10'daki her attribute/node string literal'i, sonraki her build için decode edilmiş smali ağacına (`smali*/` üzerinde `grep -rl`) karşı doğrudan grep'lendi.

| Build | Yöntem | Sonuç |
| --- | --- | --- |
| 2.26.45.10 | smali literal grep, katalogdaki her terim | Hepsi mevcut (`found`), `deprecated_lid_session` dışında kaldırma yok (bkz. §8) |
| 2.26.45.7 (WA Business) | Sadece `deprecated_lid_session` için aynı eksiksiz negatif grep | 2.26.45.10 ile aynı şekilde yok (`found`) |
| 2.26.47.6 | Tekrarlanan smali grep + tam jadx java kaynak ağacı (tam bir jadx ağacının mevcut olduğu ilk sürüm) | Hepsi mevcut (`found`), `deprecated_lid_session`'ın yokluğu her iki ağaçta da yeniden doğrulandı (`found`) |
| 2.26.49.6 | smali `grep -rF`, yalnızca consumer | Kontrol edilen tüm terimler mevcut (`found`); `deprecated_lid_session`/`deprecated_lid` hâlâ yok; `recipient_pn` stanza üreticisi bulundu (bkz. §5.2) |
| 2.27.2.2 (consumer; Business'a bakılmadı) | smali tam-literal `grep -rlF` artı adı geçen parser/üretici metotların okunması | Transport/kimlik attribute'ları, `biz`, `meta`, `status_setting`, `hsm`, `reporting`, `bot` alt-node'u (`edit_target_id`, `sender_timestamp_ms`), teslimat işaretleyicileri hep mevcut (`found`); `deprecated_lid_session` ve `deprecated_lid` yok (`found`, kullanımdan kaldırma yorumu `inferred` kalır) |

Yöntem notu (`found`, uyarı): aynı tırnaklı-literal aramasını sadece bir jadx java ağacına karşı çalıştırmak, katalogdaki terimlerin kabaca yarısı için yanlış "bulunamadı" sonuçları verir (örn. `target_sender_jid`, `thread_msg_id`, `biz_bot`, `padding`) — uzun veya obfuscator tarafından bölünmüş string sabitleri, smali'de olduğu gibi decompile edilmiş Java'da her zaman tek bir tırnaklı literal olarak yeniden oluşmaz. smali `grep -rl` yöntemi bu geçişlerde literal-varlığı kontrolleri için güvenilir olandır; jadx ise sınıf/alan bağlamı için daha iyi kullanılır, nitekim `deprecated_lid_session` yem adayının (`is_syncd_pure_lid_session`, ilgisiz bir protobuf sync-state alanı/pref anahtarı) ilgisiz olduğu bu şekilde doğrulanmıştır.

### 11.1 2.27.2.2 eklemeleri (consumer, statik, hiçbiri `tested` değil)

- **Parser sınıf id'leri yine döndü (`found`).** Stanza parser'ları artık `smali_classes8/X/` içinde. String handle ile yeniden çözüldü, yalnızca bu build için geçerli: `edit` parser'ı `Eua` (log `unrecognizededit`), `hsm` okuyucusu `EuM` (category `OTP`/`TRANSACTIONAL`/`NON_TRANSACTIONAL`/`OTHER`, tag `AUTHENTICATION`/`UTILITY`/`MARKETING`, değişmedi), native-flow `interactive`/`native_flow` okuyucusu `Eu5` (`type=native_flow`, `v`, `name`), `quality_control` `EuN`, `<enc>`+`<unavailable>` reddi `EuW` (log `Received <enc> and <unavailable> in same message stanza`), `notification_cta` `EtQ`, `tm_csat_exp_ts` `EtV`, `user_update` `Eo7`, `registration` `Eur`. §5-§10'daki `C302xxDLx` adları yalnızca 2.26.35.8'e aittir ve bire bir bunlara eşlenmedi.
- **Stanza düzeyinde delta yok.** Bu konuya nominal olarak atanan proto deltası, yeni üst seviye mesaj `V7E` (Business ikizi `KOL`), bir stanza payload'u değildir: zamanlanmış status gönderilerinin yerel diskteki payload'udur (`found` sınıf ve 7 alan: `content` `Message`, `audience` `StatusPrivacyAction`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`; rol `inferred`). `X/TS4` (`ScheduledStatusFileStore`) tarafından, `scheduled_status_send` tablosunda saklanır; yalnızca bu store üzerinden okunur ve yazılır, olduğu gibi asla gönderilmez. Nihai wire gönderisi bu kataloğa değil, status/broadcast yoluna aittir. `V7E.recipientLid`, `recipient_lid` stanza attribute'uyla ilgisizdir. Ona atfedilebilecek yeni bir stanza attribute'u veya alt-node literal'i yoktur (`inferred`).
- Diğer yerlerdeki proto değişiklikleri (2.26.49.6'dan 2.27.2.2'ye diff'te 37 değişen sınıf) sınıf sınıf poll/event/interactive payload'larına eşlenmedi: `unknown`.

**Tüm geçişlerden sonra `unknown`:**
- `InterfaceC31216Dkn`'in ve 34 uygulayıcısının güncel (2.26.35.8 sonrası) adı — 2.26.45.10, 2.26.47.6 veya 2.27.2.2'de yeniden bulunamadı (`InterfaceC31216Dkn` literal'inin 2.27.2.2'de sıfır smali eşleşmesi var); bunu bulmak önce bir jadx decompile'ını kapsamak için arayüz adını gerektirir, hiçbir geçişte çözülmeyen bir tavuk-yumurta sorunu.
- 2.26.35.8'den sonra herhangi *yeni* bir attribute/node kelime dağarcığının tanıtılıp tanıtılmadığı (2.27.2.2'de hâlâ geçerli) — her yeniden doğrulama geçişi sadece mevcut katalogdaki terimlerin varlığının sürdüğünü kontrol etti, yeni eklenen literal'ler için taze bir keşif taraması yapmadı.
- `deprecated_lid_session`'ın değerinin artık tamamen farklı bir mekanizma üzerinden mi taşındığı (örn. bir string anahtar yerine sayısal bir enum kodu) yoksa tamamen düşürülüp düşürülmediği — bu alternatif için pozitif bir kanıt bulunamadı, ancak ekarte de edilmedi.

---

## 12. Otomatik veri ile çağıran tarafından sağlanan veri

| Veri | Normal sahip |
| --- | --- |
| `id`, `to`, `type`, `participant`, `recipient`, `device_fanout` | Baileys relay/retry mantığı |
| `addressing_mode`, `expiration` | Grup metadatası ve Baileys |
| `enc`, `participants`, `device-identity` | Baileys şifreleme/session katmanı |
| `reporting` | Baileys mesaj-sırrı reporting yardımcısı |
| `tctoken`, `cstoken` | Auth-state token store'ları ve token yardımcısı |
| PN/LID takma adları | Kimlik eşlemesi, gönderici/sunucu ve cihaz fanout'u |
| `edit`, anket/etkinlik `meta`'sı | Üst seviye gönderim/mutasyon yardımcısı |
| Business `biz` sınıflandırıcısı | Protobuf payload'una eşleşmiş mesaj üreticisi |
| Keyfi `additionalAttributes` veya `additionalNodes` | Çağıran, sadece belgelenmiş eksik bir üst seviye yol için |

En güvenli kural, mevcut olduğunda üst seviye bir Baileys metodu kullanmaktır. Düşük seviyeli uzantılar, sadece tam payload, sınıflandırma ve alıcı sözleşmesi birlikte izlendiğinde uygundur.

---

## 13. Baileys (yerel fork) uygulaması

Checkout fork'u (WhiskeySockets Baileys `7.0.0-rc13` tabanlı), `relayMessage` etrafında bir guard ile ince wrapper yardımcılarının bir kümesini sunar. Tüm rezerve attribute adları stanza oluşturulmadan önce reddedilir ve her `additionalAttributes` değeri bir string olmalıdır:

```js
const RESERVED_ATTRIBUTES = new Set([
    'id', 'to', 'from', 't', 'type', 'participant', 'participant_pn',
    'participant_lid', 'participant_username', 'sender_pn', 'sender_lid',
    'recipient', 'recipient_pn', 'recipient_lid', 'recipient_latest_lid',
    'peer_recipient_pn', 'peer_recipient_lid', 'peer_recipient_username',
    'addressing_mode', 'device_fanout'
])

const assertCallerAttributes = attributes => {
    for (const [name, value] of Object.entries(attributes || {})) {
        if (RESERVED_ATTRIBUTES.has(name)) {
            throw new TypeError(`Transport attribute is library-managed: ${name}`)
        }
        if (typeof value !== 'string') {
            throw new TypeError(`Stanza attribute must be a string: ${name}`)
        }
    }
}

const relayWithStanzaExtensions = async (
    snowi, jid, message,
    { messageId, additionalAttributes = {}, additionalNodes = [] } = {}
) => {
    assertCallerAttributes(additionalAttributes)
    return snowi.relayMessage(jid, message, { messageId, additionalAttributes, additionalNodes })
}
```

Fork'ta `relayWithStanzaExtensions` üzerine inşa edilmiş tipli wrapper yardımcıları (`relayPollCreation`, `relayEventCreation`, `relayClassifiedMutation`, `relayNativeFlow`, `relayProductList`, `relaySplitPayment`, `relayOrderDetails`, `relayMultiProductMessage`, `relayThreadMessage`, `relayOriginClassifiedMessage`, `relayHsmClassifiedMessage`), §7–§8'deki sınıflandırıcı şekillerinden tam olarak birini oluşturur ve çağırmadan önce enum benzeri argümanları (`edit` kodu, `origin`, `hsm` kategori/etiketi) bilinen değer kümelerine karşı doğrular. Tam kaynak: research archive'in `Protocols/message-stanza-extensions/` dizinindeki `baileys-examples.js` (fork-internal; genel Baileys'e upstream edilmemiştir).

### 13.1 Çağıran rehberliği / yanlış kullanım

| Yanlış kullanım | Sonuç | Düzeltme |
| --- | --- | --- |
| `id`/`to`/`type`/`participant`/takma ad attribute'larını `additionalAttributes` üzerinden geçirmek | Fork'ta `assertCallerAttributes` tarafından reddedilir; bu guard'ı olmayan bir istemcide transport değerlerini sessizce ezer | Normal `relayMessage` parametrelerini kullanın |
| Eşleşen protobuf payload'u olmadan bir `biz` sınıflandırıcısı eklemek | Decoder uyumsuzluğu; desteklenmeyen içerik veya başarısız parsing | Sınıflandırıcıyı ve payload'u birlikte eşleştirin, tipli wrapper yardımcılarının yaptığı gibi |
| Mutasyon protobuf'u olmadan `polltype`/`event_type`/`edit` ayarlamak | Hiçbir UI oluşturulmaz | Çıplak bir `additionalNodes` girdisi değil, fork'un tipli yardımcısını kullanın |
| `device-identity`, `registration`, `reporting`, `tctoken`, `cstoken` veya `verified_name`'i başka bir mesajdan kopyalamak | Kimliğe, mesaja veya hesaba bağlı doğrulama başarısız olur | Mesaj/hesap başına yeniden üretin; asla yeniden kullanmayın |
| Bu fork'ta bir newsletter relay'inde `additionalNodes`'a güvenmek | Node'lar sessizce düşürülür (dal, ekleme adımından önce return eder) | Newsletter gönderimlerini `additionalNodes` ile değil, ayrı bir kod yolu olarak ele alın |
| `edit="3"`'ü `1`/`2`/`7`/`8`'e benzeterek atamak | Bilinmeyen Android davranışı — bilinen hiçbir Baileys/whatsmeow göndericisinden yeniden üretilmemiştir | `edit="3"` göndermeyin; anlamı çözülmemiştir |

---

## 14. Hata modları

| Belirti | Neden | Düzeltme |
| --- | --- | --- |
| Onaylar/retry'lar/ilişkilendirmeler bozulur | Çağıran, `additionalAttributes` üzerinden `id`, `to` veya `type`'ı ezdi | Bunları asla ayarlamayın; `relayMessage`'ın kendi parametrelerini kullanın |
| Yanlış kimlik namespace'i seçilir, çift veya yanlış atfedilmiş sohbet girdileri | Uydurulmuş PN/LID takma ad attribute'ları | Sadece kimlik/sunucu katmanının gerçekten ürettiği takma adları kullanın |
| Mesaj yanlış decoder ile parse edilir | `biz` flow adı şifrelenmiş protobuf ile uyuşmaz | Sınıflandırıcıyı ve payload'u senkronize tutun (tipli yardımcıyı kullanın) |
| `meta`/`biz` sınıflandırıcısına rağmen UI görünmez | `polltype`, `event_type` veya `edit`, gerekli mutasyon protobuf'u olmadan gönderildi | Sadece metadata değil, eşleşen payload'u sağlayın |
| Gönderim imza/sır/kimlik doğrulamasını başarısız olur | Doğrulanmış ikili node (`device-identity`, `reporting`, token node'ları) başka bir mesajdan kopyalandı | Node'u geçerli mesaj/hesap için yeniden üretin |
| Mesaj companion-support mantığı tarafından "unsupported" olarak sınıflandırılır | Allowlist dışında bilinmeyen doğrudan alt eleman veya `type` (§10.1) | Sadece kurtarılan allowlist'teki alt elemanları/type'ları kullanın |
| Newsletter gönderiminde çağıran node'ları uygulanmaz | İncelenen Baileys newsletter dalı, ortak `additionalNodes` ekleme adımından önce return eder | Bu fork'ta newsletter relay'leri için `additionalNodes`'a güvenmeyin |

---

## 15. Kilit ayrımlar

- `additionalAttributes`/`additionalNodes` **transport metadatasıdır**, ikinci bir mesaj gövdesi değildir. `enc` içindeki şifrelenmiş protobuf her zaman gerçek içerik kaynağıdır; stanza seviyesindeki veri sadece onu sınıflandırır, yönlendirir veya doğrular.
- Eşleşen bir payload'u olmayan bir `biz`/`meta`/`hsm` sınıflandırıcısı, "adlandırdığı özelliğe" eşdeğer değildir — en iyi durumda yok sayılır, en kötü durumda bir decoder uyumsuzluğuna veya desteklenmeyen-mesaj durumuna yol açar.
- Çağıran tarafından ayarlanabilen attribute'lar (§5), sadece alım tarafına özgü attribute'lardan (`from`, `t`, `notify`, `display_name` vb.) türce farklıdır — sonrakiler bir gönderici tarafından asla ayarlanmamalıdır.
- Fork'un `quick_reply`/buton-sınıflandırıcı enjeksiyonu davranışı (§7) **fork'a özgüdür**, güncel genel Baileys'te veya Android'in kendi sınıflandırıcı kataloğunda genel bir mekanizma olarak bulunmamıştır — başka mesaj tiplerine genellemeyin.
- Kelime dağarcığı kararlılığı (§11), handler/sınıf kararlılığıyla aynı iddia değildir: build'ler arasında hayatta kalan string literal'ler, sonraki build'lerde aynı 34-sınıf yapısının veya ona benzeyen bir şeyin hâlâ var olup olmadığı hakkında hiçbir şey söylemez.

---

## 16. Baştan sona akış

```text
[Caller]
  │  additionalAttributes, additionalNodes
  ▼
[Baileys relayWithStanzaExtensions]
  │  assertCallerAttributes() rejects reserved names / non-string values
  ▼
[Baileys relayMessage]
  │  generates id/to/type, encrypts payload into enc, builds participants/
  │  device-identity/reporting/token children, merges caller attrs + appends
  │  caller nodes (newsletter branch: appends before this step — caller nodes dropped)
  ▼
[<message> stanza on the wire]
  │
  ▼
[Android companion-support allowlist (C30292DLg)]
  │  type/child-name check — unknown child/type → unsupported
  ▼
[Per-attribute / per-node handler dispatch (34 classes)]
  │  each handler reads its own attribute/node group
  ▼
[Encrypted protobuf decryption + decoder selection]
  │  classifier must agree with payload shape
  ▼
[Effect: routing / identity / UI / rejection / placeholder]
```

---

## Bilinmeyenler

Kanıt seviyeleri, research archive'in kendi `found`/`tested`/`inferred`/`unknown` sözleşmesini (`IMPORTANT.md`) takip eder. Bu raporda hiçbir şey, tarayıcı çıkarımı ve deterministik kaynak okumaları dışında `tested on` değildir — hiçbir geçişte iki hesaplı gönderim testi veya görsel-render testi yapılmamıştır.

**Found (statik JADX/smali analizi, buradaki en güçlü seviye):**
- §5–§10'daki tam attribute/node kataloğu ve 34-handler'lık harita, Android 2.26.35.8 ile sınırlı.
- Companion-support allowlist'i ve decompiler-sınırlı handler listesi (§10.1–§10.2).
- 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 ve 2.27.2.2 consumer'a kadar kelime dağarcığı varlığı (bir kaldırma dışında kaldırma yok) (§11).
- `deprecated_lid_session`'ın 2.26.45.10, 2.26.45.7, 2.26.47.6, 2.26.49.6 ve 2.27.2.2 consumer'dan yokluğu (eksiksiz grep; 2.26.47.6'ya kadar smali ve jadx ağaçları).
- Fork'un rezerve-attribute guard'ı ve tipli relay yardımcıları (§13).

**Inferred (research archive'in kendi yorumu, literal bir kaynak ifadesi değil):**
- `deprecated_lid_session`'ın yokluğunun, bulunan bir migrasyon commit'i veya changelog girdisi değil, eksiksiz bir negatif arama ve attribute'un kendini açıklayan adına dayanarak, bir yeniden adlandırma veya gizleme tekniği değil gerçek bir özellik kullanımdan kaldırması olması (§8, §11).
- §10 boyunca render-sonucu sütunları ("izole renderer yok", "doğrudan UI yok") — bunlar statik analizde *bulunmayanı* tanımlar, dinamik testten kanıtlanmış bir negatifi değil.

**Unknown (yokluğu kanıtlanmış değil, ne doğru ne yanlış kabul edilmiş):**
- `edit="3"`'ün anlamı (§5.3, §13.1) — Android parser'ı tarafından kabul edilir (2.27.2.2'de yeniden doğrulandı), hiçbir geçişte güvenilir bir semantik kurtarılamadı.
- `InterfaceC31216Dkn`'in ve 34 uygulayıcısının güncel (2.26.35.8 sonrası) obfuscate edilmiş adı (§10, §11) — 2.26.45.10 veya 2.26.47.6'da yeniden bulunamadı.
- 2.26.35.8'den sonra herhangi bir attribute/node kelime dağarcığının *eklenip* eklenmediği — tüm yeniden doğrulama geçişleri sadece mevcut terimlerin varlığının sürdüğünü kontrol etti, yeni keşfi değil.
- `deprecated_lid_session`'ın işlevselliğinin düşürülmek yerine farklı bir kodlamaya (örn. sayısal) taşınıp taşınmadığı (§11) — her iki yönde de kanıt bulunamadı.
- `registration`'ın 4 byte'lık genişliği ve bu konu için Business 2.27.2.2 build'i (2.27.2.2'de yeniden kontrol edilmedi).
- Herhangi bir sınıflandırıcı/payload kombinasyonu için canlı sunucu-tarafı davranışı — tüm bulgular statiktir; hiçbir trafik ele geçirilmedi ve hiçbir iki hesaplı gönderim yapılmadı.
