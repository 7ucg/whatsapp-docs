<!-- src-sha1: 7d4c0a0dd8bcb32b5d03a50e46a21d16f761bb50 -->
# WhatsApp XML Stanza'ları — Full RE Report
**Sürüm:** WhatsApp Web `2.3000.1046183720` (wa-spec `xml-stanzas` extraction) + WhatsApp Android `2.26.20.8` node ağaçları, namespace literal'leri `2.26.41.6`'ya kadar yeniden doğrulandı | **Tarih:** 2026-12-03
**Kapsam:** ikili-XMPP wire katmanı (Noise-tünellenmiş stanza protokolü), WhatsApp Web Smax RPC IQ-operasyon korpusu, WhatsApp Web server-push stanza dispatch tablosu, WhatsApp Android `xmlns` namespace kataloğu, Android `<call>` VoIP stanza protokolü, SyncD app-state sync, companion-cihaz eşleme, payments/WAM/encrypt/ToS/bug-report namespace'leri, platformlar arası (Web vs. Android) namespace/sürüm farkları

---

## 1. Genel Bakış

WhatsApp'ın Noise transport'un altındaki wire protokolü, ikili-XMPP benzeri bir "stanza" ağacıdır (tag + attrs + children, her istemci platformunda aynı şekil). Bu rapor, bu katmanı iki farklı istemci platformundan ve iki bağımsız extraction pipeline'ından belgeleyen iki research archive konusunu birleştirir:

| Yüzey | Platform | Extraction | Kanıt sınıfı | Sürüm |
|---|---|---|---|---|
| Smax RPC IQ-operasyon korpusu (194 op) | WhatsApp Web | Okunabilir JS bundle'ının AST walk'u (`wa-spec` `packages/xml/`) | `found in` (asla `tested on` değil) | `2.3000.1046183720` |
| Server-push stanza dispatch tablosu (15 root tag) | WhatsApp Web | Aynı pipeline, imperative handler walk'u | `found in` (asla `tested on` değil) | `2.3000.1046183720` |
| `xmlns` namespace kataloğu + ayrıntılı node ağaçları | WhatsApp Android | JADX/Kotlin statik decompile | `found in` (asla `tested on` değil) | `2.26.20.8` (node ağaçları), namespace literal'leri `2.26.37.6`/`2.26.38.10`/`2.26.41.6`'da yeniden kontrol edildi |

İkisi de **tamamen statik** kanıttır: her iki platformda da hiçbir trafik yakalanmadı, hiçbir stanza canlı bir sunucuya gönderilmedi veya ondan alınmadı. Aşağıdaki her şey, açıkça `inferred` veya `unknown` olarak işaretlenmedikçe kaynakta (JS bundle veya decompile edilmiş APK) `found in`'dir. İki platform **bağımsız olarak numaralandırılmış sürüm şemaları** kullanır — bu raporda hiçbir şey bir Web sürüm numarasını bir Android sürüm numarasıyla karşılaştırmaz; her ikisi de aynı kavramsal yüzeyi belgelediğinde (en doğrudan şekilde `<call>`/`call` stanza'sı), çapraz referans satır içinde belirtilir, tek bir iddiaya birleştirilmez.

---

## 2. WhatsApp Web — Smax RPC IQ-operasyon korpusu

### 2.1 Extraction yöntemi

`wa-spec` paketinin kendi README'sinde `found in`. Extractor, günlük yeniden derlenen WhatsApp Web bundle'ındaki her `WASmax*RPC` modülünü walk eder. Her RPC şunları bağlar:

- Bir `WASmaxOut*Request` builder'ı — tipli öznitelik coercer'larıyla `smax(tag, attrs, ...children)`'ı çağırır (`smax` = `WAWap.wap`): `WAWap.CUSTOM_STRING`, `INT`, `LONG_INT`, `USER_JID`, `DEVICE_JID`, `GROUP_JID`, `NEWSLETTER_JID`, isteğe bağlı olarak `OPTIONAL(coercer, val)` içine sarılmış.
- N adet `WASmaxIn*Response*` parser'ı — sunucu yanıtını decode etmek için `WASmaxParseUtils.*` primitive'lerini kullanır (`assertTag`, `attrString`, `attrInt`, `attrStringEnum`, `optionalChildWithTag`, `mapChildrenWithTag(...,min,max,...)`, `contentBytes`, …).
- Mixin wrapper'ları `*BaseIQ<Type>RequestMixin` — enjekte edilmiş öznitelikleri (`id: generateId()`, `get`/`set` türü) kurtarmak için takip edilir.
- RPC binding, `WAComms.sendSmaxStanza` üzerinden gönderir, `.success`'i true olan ilk parser varyantını döndürür.

Non-IQ (server-push) stanza'lar farklı bir kurtarma yolu kullanır — bkz. §3.

### 2.2 Korpus boyutu

Bu build'in `index.json`'ında (`operations` top-level key'i) **194 operasyon** mevcut. Paketin kendi README'si, adlandırılmış-operasyon başına değil modül başına sayarak şunu belirtir: IQ korpusu boyunca 121 RPC kaydı → 102 request ağacı + 285 response/incoming ağacı, 3541 öznitelik, 34 xmlns. Bunlar **farklı granülaritede aynı korpus**tur, bir çelişki değil — `found in`.

### 2.3 İşlenmiş örnek — `CompanionHello`

`found in`. Modül `WASmaxMdCompanionHelloRPC`, root tag `iq`, xmlns `md`, type `set`. QR/link-code companion-eşleme handshake'i; mixin `WASmaxOutMdBaseIQSetRequestMixin` üzerinden inşa edilmiş.

```
iq[id=<generated stanzaId>, to="s.whatsapp.net", type="set", xmlns="md"]
  link_code_companion_reg[stage="companion_hello", jid=<userJid, arg t>,
                           contact_point_type=<string, arg t>,
                           contact_point_value=<string, arg n>,
                           should_show_push_notification=<bool?, arg a>]   (min=1 max=1)
    link_code_pairing_wrapped_companion_ephemeral_pub   (presence-only, no content typed)
    companion_server_auth_key_pub                       (presence-only)
    companion_platform_id[]content=bytes                (min=1 max=1)
    companion_platform_display                          (presence-only)
    link_code_pairing_nonce                              (OPTIONAL_CHILD, min=0 max=1)
```

Yanıtlar (2 varyant, README'nin kendi örneğiyle eşleşir): `WASmaxInMdCompanionHelloResponseError` (öznitelikler `from`: jid, `id`: stanzaId, artı error body) ve bir `NotifyCompanion` success varyantı.

### 2.4 İşlenmiş örnek — `GetGroupInfo`

`found in`. Modül `WASmaxGroupsGetGroupInfoRPC`, root tag `iq`, xmlns `w:g2`, type `get`; mixin `WASmaxOutGroupsBaseGetGroupMixin`.

```
iq[id=<generated stanzaId>, to=<groupJid, arg t>, type="get", xmlns="w:g2"]
  query[request=<string, arg t>, phash=<string?, arg r>]   (min=1 max=1)
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (OPTIONAL_CHILD, min=0 max=1)
```

Yanıtlar (3 varyant): `WASmaxInGroupsGetGroupInfoResponseClientError` / `...ServerError` / `...Success`. `Success` ağacı (tam grup metadata'sı — katılımcılar, subject, creation, description, ephemeral ayarları) `index.json`'da mevcuttur ama research archive dosyasında yazıya geçirilmemiştir (bu işaretçinin ötesinde **unknown** ayrıntı).

---

## 3. WhatsApp Web — server-push stanza dispatch tablosu

### 3.1 Root-tag dispatch'i

`found in`. İstemcinin yalnızca *aldığı* her şey, `WAWebCommsHandleLoggedInStanza`'nın root tag üzerindeki dış switch'i üzerinden yönlendirilir. Bu build'in `index.json`'ı (`stanzas` key'i) **15 root-tag girişi** içerir:

| Root tag | Ayrıştırılmış mı? |
|---|---|
| `ack` | hayır |
| `call` | `__variants` merge (24 yönlü, bkz. §3.4) |
| `chatstate` | `__variants` merge |
| `error` | hayır |
| `failure` | hayır |
| `ib` | hayır |
| `iq` | `discriminator` + `variants` haritası |
| `message` | `discriminator` + `variants` haritası |
| `notification` | `discriminator` (`type`) + `variants` haritası (29 varyant, bkz. §3.2) |
| `presence` | `__variants` merge |
| `receipt` | `discriminator` (`type`) + `variants` haritası (bkz. §3.3) |
| `status` | hayır |
| `stream:error` | hayır |
| `success` | hayır |
| `xmlstreamend` | `noSchema: true` — stream-close marker, logged/acked, payload yok (`found in`) |

README'nin bu yüzey için kendi başlık sayımı, root-tag başına değil handler-modülü başına sayılmış: 13 dispatch edilen root tag / 37 alt-varyant / 46 extract edilen handler ağacı — aynı korpus, farklı granülarite (`found in`).

Non-IQ handler'lar, dispatch tablosu walk edilerek ve her `WAWebHandle*` modülü için üç parsing stilinden birini tanıyarak kurtarılır: bir `WADeprecatedWapParser` factory'si, inline bir `ParsableWapNode` method zinciri (`.attrString`, `.maybeChild`, `.forEachChildWithTag`), veya bir Smax `receive*RPC`'ye delegasyon (`delegatesToRPC` olarak kaydedilir, şema o zaman tekrarlanmak yerine §2 korpusunda yaşar). Enum değer kümeleri, `attrStringEnum`/`attrEnum`/`contentStringEnum` referanslarının modül-seviyesi tablolarına (`WASmaxIn*Enums`, handler tarafı bir `Common` nesnesi, veya sarılmış bir `$InternalEnum`/`$Mirrored` factory'si) geri izlenmesiyle yerinde çözülür — IR'deki `enumValues`, referans adları değil somut çözülmüş listelerdir (`found in`).

**Uyarı, kaynaktan taşındı, yumuşatılmadı:** non-IQ şemaları, katı bir spec değil, en-iyi-çaba alan gözlemidir. Required-vs-optional, accessor varyantından (`attrX` vs `maybeAttrX`) inferred'dir; cardinality, `forEachChildWithTag`/`mapChildrenWithTag` çağrı desenlerinden inferred'dir. §2 IQ korpusunu iki yüzeyin daha katı olanı olarak kabul edin.

### 3.2 `notification` — 29 yönlü dispatch

`found in`. Discriminator `type`, varyantlar: `account_sync`, `business`, `companion_reg_refresh`, `contacts`, `devices`, `digital_commerce_subscription`, `disappearing_mode`, `encrypt` (+ `encrypt/digest`, `encrypt/identity`, `encrypt/pq_count`), `fb:update`, `hosted`, `link_code_companion_reg`, `mediaretry`, `mex`, `newsletter`, `pay`, `picture`, `privacy_token`, `psa` (+ `psa/*`, `psa/reset_smb_last_qp_prefetch_timestamp`, `psa/surfaces`), `registration`, `server`, `server_sync`, `status`, `w:gp2`, `w:growth`, `waffle`.

İşlenmiş örnek — `newsletter` varyantı, hand-parsed olmak yerine delege/graft ettiği için seçildi:

- `delegatesToRPC` / `inlinedFrom`: `WASmaxNewslettersLiveUpdatesNotificationRPC.receiveLiveUpdatesNotificationRPC`
- `handler`: `WAWebHandleNewsletterNotification.default`
- `inlinedOutgoingResponses`: istemci geri bir `ack` gönderir (`class="notification"`, `id`, `to`, `type`) — modül `WASmaxOutNewslettersLiveUpdatesNotificationResponseAck`

```
notification[from=<newsletterJid>, id=<stanzaId>, offline=<int?>, t=<int>, type="newsletter"]
  live_updates                                    (min=1 max=1)
    messages                                      (min=1 max=1)
      message[server_id=<int 99..2147476647>, id=<stanzaId?>, type=<literal "text"?>,
               edit=<literal "3"?>, is_sender=<literal "true"?>, t=<int?>]  (min=0 max=300)
        __variants: NewsletterQuestion, NewsletterEdit, NewsletterQuestionReply,
                     NewsletterRevoke, NewsletterText, NewsletterMedia,
                     NewsletterPollCreation, NewsletterQuizCreation,
                     NewsletterPollResultSnapshot, NewsletterWAMOEmpty,
                     NewsletterViewsCountViews, NewsletterViewsCountDeprecated
        meta[original_msg_t=<int 1577865600..4102473600>]      (min=1 max=1)
        plaintext[]content=bytes(1..1048576)                    (min=1 max=1)
        reactions -> reaction[code=<string>, count=<int, min=1>]   (max=1000)
        votes -> vote[count=<int, min=1>]content=bytes(32..32)     (max=1000)
        responses_count[count=<int, min=0>]
        rcat[]content=bytes
        forwards_count[count=<int, min=0>]
        views_count[count=<int, min=0>, type=<literal "views"?>]  (max=2)
```

12 newsletter-content mesaj türü (edit/reaction/poll-vote/view-count/…), hangi isteğe bağlı öznitelik/child'ların doldurulduğuyla ayırt edilerek bir `message` tag'ini paylaşır — `presence`/`chatstate` için kullanılan aynı "disjunction union" mekanizması.

### 3.3 `receipt` — varyant `is-not-call-receipt`

`found in`. Discriminator `type`, 4 top-level bucket: `enc_rekey_retry`, `is-call-receipt`, `is-not-call-receipt`, `retry`. Sıradan mesaj-teslim receipt'i `is-not-call-receipt`'tir, parser `incomingMsgReceiptParser`'a (modül `WAWebHandleMsgReceiptParser`) delege eder, handler `WAWebHandleMsgReceipt.default`.

| Öznitelik | Yön | Tür / değerler |
|---|---|---|
| `from` | gelen | jid |
| `id` | iki yönlü | stanzaId |
| `t` | iki yönlü | time |
| `to` | iki yönlü | jid |
| `type` | iki yönlü | enum?: `delivery`\|`inactive`\|`peer_msg`\|`played`\|`played-self`\|`read`\|`read-self`\|`sender`\|`server-error`\|`view` |
| `class` | iki yönlü | enum?: `call`\|`message`\|`notification`\|`receipt`\|`status` |
| `participant` | iki yönlü | userJid? |
| `recipient` | iki yönlü | userJid? |
| `is_lid` | gelen | bool? |
| `offline` | gelen | int? |
| `server_id` | giden | int |
| `sts` | giden | string? |
| `client_thread_id` | giden | string? |
| `conversation_thread_id` | giden | string? |
| `privacy_token` | giden | literal `"false"` |
| `participant_pn` | gelen | userJid? |
| `participant_username` | gelen | string? |
| `peer_participant_pn` | iki yönlü | userJid? |
| `category` | iki yönlü | string |

### 3.4 `call` — merge edilmiş node, Web tarafı

`found in`, extractor tarafından best-effort olarak işaretlendi. Tek bir merge edilmiş node, handler `WAWebHandleVoipCall.handleCall`. Root öznitelikleri: `e` (time?), `from` (jid), `id` (stanzaId, iki yönlü), `offline` (int?), `platform` (string?), `sender_lid` (lidUserJid?), `t` (time?), `to` (jid, iki yönlü), `version` (int?), artı `call-creator` (jid), `call-id` (string), `caller_country_code`/`caller_pn` (isteğe bağlı), `group-jid` (isteğe bağlı jid), `notify` (isteğe bağlı).

24 yönlü `__variants` child disjunction'ı: `offer`, `offer_receipt`, `accept`, `reject`, `terminate`, `transport`, `offer_ack`, `offer_nack`, `relay_latency`, `relay_election`, `interruption`, `mute`, `preaccept`, `accept_receipt`, `video_state`, `notify`, `group_info`, `enc_rekey`, `peer_state`, `video_state_ack`, `flow_control`, `web_client`, `accept_ack`, `group_update`, `offer_notice`.

Bu, Android konusunun `<call>` stanza'sı olarak belgelediği aynı wire yüzeyinin Web-tarafı görünümüdür — çapraz referans için §5 ve §8'e bakın; iki şema bağımsız olarak türetilmiştir ve tek bir iddiaya birleştirilmemiştir.

---

## 4. WhatsApp Android — `xmlns` namespace kataloğu

`found in`, WhatsApp Android `2.26.20.8` APK kaynaklarının statik analizi ("WhatsApp 2.26.20.8 APK sources", kaynağın kendi belirttiği sınır). Bu bölümdeki hiçbir iddia `tested on` değildir.

### 4.1 Namespace genel bakışı

| Namespace (`xmlns`) | Ne için kullanılır | Ayrıntı |
|---|---|---|
| `w:g2` | Groups v2, Communities, AI Groups | Groups/Communities konusunda ele alınmıştır, burada değil |
| `w:mex` | MEX sosyal özellikleri (GraphQL-over-WS) | `mex-graphql` konusunda ele alınmıştır (Web-tarafı karşılığı) |
| `usync` | Toplu kullanıcı-verisi sorguları | USync konusunda ele alınmıştır |
| `w:interop` | DMA interoperability (BirdyChat, Haiket) | `interop` konusunda ele alınmıştır |
| `status` | Status gizliliği | §4.2 |
| `w:pay` | Ödemeler UPI / Hindistan | §4.3 |
| `w:stats` | WAM istatistik raporlaması | §4.4 |
| `encrypt` | Signal pre-key alma/değişimi | §4.5 |
| `privatestats` | Gizliliği koruyan kimlik bilgisi değişimi | `ban-system` konusunda ele alınmıştır (ilişkili) |
| `tos` | Terms of Service / CTWA onayı | §4.6 |
| `fb:thrift_iq` | Eski bug raporlama | §4.7 |
| `w:sync:app:state` | SyncD app-state sync | §4.8 |
| `md` | Companion-cihaz (multi-device) kaydı | §4.9 |

### 4.2 Status gizliliği (`xmlns="status"`)

`found in`. `<privacy>` gövdeli IQ stanza'ları. Diğer tüm gizlilik ayarları MEX-tabanlıdır (§4.10).

```xml
→ IQ type="get" xmlns="status"
    <privacy/>
← IQ type="result"
    <privacy>
      <list type="contacts"/>          ← current setting
    </privacy>

→ IQ type="set" xmlns="status"
    <privacy>
      <list type="contacts">           ← "contacts" | "whitelist" | "blacklist"
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="list-id" listname="Close Friends" emoji="⭐" selected="true">
        <user jid="...@s.whatsapp.net"/>
      </list>
      <list type="customlist" id="old-list-id" deleted="true"/>   ← delete a custom list
    </privacy>
← IQ type="result"
```

`statusDistribution` internal enum'u (`found in`):

| Değer | `type` özniteliği |
|---|---|
| 0 | `contacts` |
| 1 | `whitelist` |
| 2 | `blacklist` |
| 4 | `null` (hepsi) |

Custom-list `<list type="customlist">` alanları (`found in`): `id` (UUID), `listname`, `emoji`, `deleted="true"`, `selected="true"`, `<user jid="..."/>` child'ları.

**Timeout:** 32 sn; retry, feature flag **3843** tarafından kapılanır (`found in` — flag ID/fonksiyon; sunulan değer sunucu tarafından kontrol edilir, `unknown`). (2.27.2.2: 32 sn timeout yeniden doğrulandı, `found` — `SendStatusPrivacyListJob` const `0x7d00` geçirir; flag-3843 kapılama noktası bu job sınıfında bulunamadı, dolayısıyla flag bağlantısı 2.27.2.2 için `inferred`'dir. `<list type="customlist">`, `listname`, `emoji`, `isDeleted` alanları hâlâ mevcut; tam wire öznitelik adları ve 0/1/2/4 enum'u yeniden okunmadı.)

### 4.3 Ödemeler UPI (`xmlns="w:pay"`)

`found in`.

```
→ IQ xmlns="w:pay" type="get" id="{stanza_id}"
    <upi action="upi-get-banks" version="2" provider-type="CREDIT">
      <popular-banks>0,1</popular-banks>
      <account-type>CREDIT,CREDIT_LINE,CURRENT,DEFAULT</account-type>
    </upi>
← IQ type="result"
    <upi><banks>...</banks></upi>
```

`provider-type` / `account-type` değerleri: `CREDIT`, `CREDIT_LINE`, `CURRENT`, `DEFAULT`. Diğer ödeme operasyonları (PIX Brezilya, mandate yönetimi, ödeme anahtarları), bu namespace üzerinden değil HTTPS GraphQL üzerinden gider (kaynağa göre burada kapsam dışı; `inferred`). (2.27.2.2: `w:pay` ayrıca `type="set"` bir `upi-batch` IQ'su taşır (action, version `"2"`, provider-type, include-banks, popular-banks, account-type; `IPS`, `found`; tam ağaç `unknown`) ve `IndiaUpiGetBankListGraphqlManager`, `upi-get-banks` kullanan bir GraphQL banka-listesi yoluna sahiptir. `upi-batch` 2.25.20.83'te zaten vardır, dolayısıyla 2.27.2.2'de yeni değildir. `get` request builder'ı ve `upi-get-banks` response parser'ı hâlâ mevcut.)

### 4.4 WAM istatistikleri (`xmlns="w:stats"`)

`found in`. `JniBridge.java`'dan gönderilir (case `w:stats`):

```
→ IQ xmlns="w:stats" type="set"
    <wam>{binary_metrics_payload}</wam>
← IQ type="result"
```

Native olarak `libwhatsapp.so` tarafından işlenir (2.27.2.2'de değişti: `libwa.so` gönderilmiyor; `libwhatsapp.so`, `com/whatsapp/wamsys/JniBridge` sınıf-adı string'ini içerir, native barındırma `inferred`), kaynağın açıklamasına göre uygulama-seviyesinde katılım yok. (2.27.2.2: `JniBridge` hâlâ `w:stats` `type="set"` IQ'sunu inşa eder, `found`.) `<wam>` payload'ı binary bir protobuf telemetri blob'udur (alan düzeni: burada **unknown**). İlişkili Web-tarafı kapsamı: `wam-analytics` konusu.

### 4.5 Şifreleme anahtarı değişimi (`xmlns="encrypt"`)

`found in`. Cihaz kaydı / anahtar yenileme — Signal pre-key'lerini upload etme ve alma.

```xml
→ IQ xmlns="encrypt" type="set"      (upload)
    <registration>{registration_id}</registration>
    <type>{key_type}</type>
    <identity>{identity_key_bytes}</identity>
    <list><key><id>{pre_key_id}</id><value>{pre_key_bytes}</value></key>...</list>
    <skey><id>{signed_pre_key_id}</id><value>{signed_pre_key_bytes}</value>
          <signature>{signature_bytes}</signature></skey>
← IQ type="result"

→ IQ xmlns="encrypt" type="get"      (fetch for a device)
    <user jid="{target_jid}" reason="identity"><key/></user>
← IQ type="result"
    <user jid="{jid}">
      <registration>{id}</registration><type>{key_type}</type><identity>{bytes}</identity>
      <key><id>{id}</id><value>{bytes}</value></key>
      <skey><id>{id}</id><value>{bytes}</value><signature>{bytes}</signature></skey>
    </user>
```

### 4.6 Terms of Service / CTWA bildirimi (`xmlns="tos"`)

`found in`. CTWA (Click-To-WhatsApp Ad) consumer-consent bildirimi:

```
→ IQ xmlns="tos" type="set" smax_id="130"
    <ctwa_consumer_consent version="{version}" value="true" timestamp="{unix_ts}"/>
← IQ type="result"
```

(2.27.2.2, `found`: `ConsumerCtwaDisclosureProtocolHelper` bu IQ'yu bu build'de literal olarak `smax_id="130"`, `value="true"`, `version="1"` ile inşa eder. `DisclosureResultSendJob`, `s.whatsapp.net`'e set edilen `<trackable id result>`'ı inşa eder ve ayrıca bir MEX `TosSetResult` yoluna sahiptir; aşağıdaki `105`/`160` değerleri yeniden okunmadı, `unknown`.)

Ayrıca init sırasında interop ToS kabulü (paylaşılan `<trackable>` id/result çifti, `interop` konusunun init flow'unda belgelenmiştir):

```
→ SET xmlns="tos" <trackable id="20240306" result="105"/>   (TOS shown)
→ SET xmlns="tos" <trackable id="20240306" result="160"/>   (TOS accepted)
```

### 4.7 Bug raporlama (`xmlns="fb:thrift_iq"`)

`found in` (2.26.20.8). Eski bug-report gönderimi (tag `105`). (2.27.2.2'de değişti: tag-105 `type="set"` builder'ı bulunamadı, dolayısıyla aşağıdaki ağaç 2.27.2.2 için `unknown`'dur; bir builder'ın yokluğu, kaybolduğunun kanıtı değildir. Bulunan `xmlns="fb:thrift_iq"` builder'larının hepsi `type="get"`'tir: `GetCTWAContextIQ` (`smax_id` `"4"`; `account_number`/`code`/`expected_source_url`/`support_icebreakers`), bir `smax_id` `"91"` builder'ı ve bir `DeepLinkActivity` `verify_link` request'i; `found`. Business build'i de literal'i içerir.)

```
→ IQ xmlns="fb:thrift_iq" type="set" tag="105"
    {thrift-encoded bug report payload}
← IQ type="result"
```

MEX mutation `RequestPeerLogsUploadForBugMutation` üzerinden modern bir yol mevcuttur (burada kapsam dışı; `mex-graphql` konusu; literal 2.27.2.2'de `ReportBugProtocolHelper` içinde hâlâ mevcut, `found`).

### 4.8 SyncD — app-state sync (`xmlns="w:sync:app:state"`)

`found in`. Multi-device instance'lar arasında sohbetleri/kişileri/ayarları peer mesajları üzerinden senkronize eder (doğrudan IQ değil) — companion cihazlar arasında şifreli protobuf payload'ları.

| Tür string'i | Anlam |
|---|---|
| `syncd-key-share` | Yeni bir cihazla syncd şifreleme anahtarını paylaş |
| `syncd-key-request` | Primary cihazdan syncd anahtarını iste |
| `syncd-fatal-exception-notification` | Primary'yi fatal bir syncd hatasından haberdar et |
| `companion_syncd_snapshot_fatal_recovery` | Snapshot bozulmasından kurtarma |

Collection adları (app-state kategorileri):

| Collection | Ne senkronize eder |
|---|---|
| `critical_block` | Sohbet susturma, pin, arşiv (kritik) |
| `regular_high` | Mesajlar, medya |
| `regular_low` | Daha az kritik durum |
| `regular`, `critical_unblock_low` | Collection enum'unda mevcut (2.27.2.2); roller `unknown` |

(2.26.49.6/2.27.2.2'de değişti: önceki `default` ve `md_msg_hist` satırları collection literal'i değildir (2.27.2.2 smali'de `md_msg_hist` için 0 hit) ve çıkarıldı. Enum `smali_classes13/X/P92` (`A00()` = ordinal+1): `regular`=1, `regular_low`=2, `regular_high`=3, `critical_block`=4, `critical_unblock_low`=5; `X/P9K` aynı beş adın bir kümesidir; `found`. Int'lerin wire'da ne için kullanıldığı `unknown`'dur; yukarıdaki "Ne senkronize eder" açıklamaları kaynağındır ve `inferred`'dir.)

Dirty-sync tetikleyicisi:

```
← IQ/notification  <ib><dirty type="account" t="{ts}"/></ib>
→ IQ xmlns="w:sync:app:state" type="set"
    {collection patches}
← IQ type="result"
```

Ayrıca bkz. `appstate-sync` konusu (ilişkili, aynı alt sistem).

### 4.9 Companion-cihaz eşleme (`xmlns="md"`)

`found in`. Web-tarafı karşılığı, `xmlns="md"` üzerindeki `CompanionHello` IQ operasyonudur, §2.3; bu Android-tarafı görünümdür.

QR-code → companion-link akışı:

1. Primary bir QR code üretir (ref + public key + identity key).
2. Companion okutur, `<iq xmlns="md">` kaydını gönderir.
3. Sunucu cihazın bağlandığını onaylar.
4. Primary, `syncd-key-share` üzerinden companion'a history sync gönderir.

Peer-message teslimi (`<message type="peer">`):

```xml
<message to="{primary_jid}" type="peer">
  <enc v="2" type="pkmsg">{encrypted_protobuf}</enc>
</message>
```

Protobuf `SyncActionMessage`, app-state mutation'ını taşır (alan düzeni: burada **unknown**).

### 4.10 Gizlilik ayarları (namespace bölünmesi)

`found in`. Status gizliliği `xmlns="status"`tir (§4.2). Diğer tüm gizlilik ayarları MEX sorgularıdır (`mex-graphql` konusu), `MexPrivacySettingsHandler` üzerinden yüzeye çıkar:

(2.26.49.6'da değişti, 2.27.2.2'de yeniden kontrol edildi: ilk sütun, `MexPrivacySettingsHandler` içindeki 17 girişli listedeki string literal'idir; bunun tam wire değeri olduğu `inferred`'dir (liste tüketicisi izlenmedi). Önceki uzun adlar `LAST_SEEN`, `PROFILE_PHOTO`, `READ_RECEIPTS`, `GROUPS`, `CALLS` APK'nın taşıdığı şey değildir ve `STATUS`, `SCREENSHOT`, `LIVE_LOCATION` handler'da literal değildir (başka kodun taşıyıp taşımadığı: `unknown`).)

| Wire string'i | Ne kontrol eder (kaynağın açıklaması; addan `inferred`) |
|---|---|
| `LAST` | Son görülmeyi kim görür |
| `ONLINE` | Çevrimiçi olduğunuzu kim görür |
| `PROFILE` | Profil fotoğrafınızı kim görür |
| `ABOUT` | Hakkımda metninizi kim görür |
| `READRECEIPTS` | Okundu bilgisi görünürlüğü |
| `GROUPADD` | Sizi gruplara kim ekleyebilir |
| `CALLADD` | Sizi kim arayabilir |
| `STICKERS`, `PIX`, `DEFENSE`, `CHANNELVIEW`, `CHANNELCREATION` | Literal olarak mevcut; semantik `unknown` |
| `MESSAGES` | Size kim mesaj gönderebilir |
| `LINKED_PROFILES` | FB/IG profil-bağlama görünürlüğü |
| `COVER_PHOTO` | Kapak fotoğrafı görünürlüğü |
| `GROUPCREATION` | Sizinle kim grup oluşturabilir |
| `DEPENDENT_ACCOUNT_MESSAGES` | Managed account'lardaki mesajlar |

---

## 5. Android — `<call>` VoIP stanza protokolü

`found in`. Call'lar, özel bir `<call>` stanza'sı kullanır (bir IQ **değildir**), node'lar `VoipStanzaChildNode` üzerinden inşa edilir, alıcının JID'ine veya `@call`'a bir `<message>` olarak gönderilir. §3.4'ün Web-tarafını belgeledeği aynı yüzeyin Android-tarafı görünümü.

### 5.1 Child tag'leri

| Tag | Yön | Açıklama |
|---|---|---|
| `offer` | giden | Bir call başlat |
| `accept` | giden | Gelen bir call'ı kabul et |
| `reject` | giden | Gelen bir call'ı reddet |
| `terminate` | iki yönlü | Bir call'ı sonlandır |
| `video` | iki yönlü | Video-call metadata'sı |
| `enc_rekey` | iki yönlü | Call anahtarını yeniden şifrele (reconnect'ler için) |
| `lobby` | iki yönlü | Call lobby'si (grup call'ları) |
| `link_join` | giden | Call link üzerinden katıl |
| `link_query` | giden | Call-link bilgisini sorgula |
| `link_create` | giden | Bir call link oluştur |

### 5.2 `offer` node ağacı

`found in`, tam olarak tutuldu:

```xml
<call to="{recipient_jid}" id="{stanza_id}" call-id="{call_id}">
  <offer>
    <destination>
      <device jid="{device_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
      <device jid="{companion_jid}">
        <enc v="2" type="pkmsg">{encrypted_call_key}</enc>
      </device>
    </destination>
    <device-identity>{binary_identity}</device-identity>   ← companion mode only
  </offer>
</call>
```

### 5.3 `<enc>` alanları

| Alan | Değer | Anlam |
|---|---|---|
| `v` | `"2"` | Signal protokol sürümü |
| `type` | `"pkmsg"` | PreKey mesajı (ilk mesaj) |
| `type` | `"msg"` | Normal mesaj (sonraki) |
| data | binary | Şifreli call session anahtarı (protobuf `CallMessage`, alan düzeni burada **unknown**) |

### 5.4 `terminate` / `enc_rekey` davranışı

`found in` (istemciden okunan control-flow dalı):

- Call aktif (`CallState.ACTIVE`) veya bağlı → `terminate` **retry ile** gönderilir.
- Bot call, veya lonely-connected durumu → `terminate` **retry olmadan** gönderilir.
- `preSendTerminate()` önce bekleyen offer stanza'larını temizler.
- `enc_rekey`: mekanizma `found in`; "for reconnects" amacı kaynağın kendi yorumudur (**inferred**, burada bağımsız olarak yeniden türetilmedi). Bir cihaz call ortasında yeniden bağlandığında gönderilir — özellikle yeniden bağlanan cihaza yeni bir şifreli E2E anahtarı. `<enc>` node'u bir retry sayacı içerir, aralık **0–4** (2.27.2.2 için `inferred`: değer, `VoipUtilV2/getRetryCount` içinde byte-parse edilen `count` özniteliğidir ("invalid retry count!"); orada 0–4 sınırı görülmedi). (2.27.2.2, `found`: `CallState.ACTIVE`/`CONNECTED_LONELY`/`isBotCall` üzerindeki `terminate` retry/retry-yok dalı ve `preSendTerminate` hâlâ `OutgoingSignalingHandler` içindedir; `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` tag'leri hâlâ mevcut, yönler yeniden doğrulanmadı.)

### 5.5 Bot call'ları (AI Group call'ları)

`found in`. `callInfo.isBotCall == true` olduğunda, offer payload'ı ekstra alanlar taşır: `adType` (external ad-reply türü), `callEntryPoint` (feature flag **24935** tarafından kapılanır; 2.27.2.2'de yeniden doğrulandı: `OutgoingSignalingHandler` `0x6167`'yi test eder, `found`, sunulan değer `unknown`), `nativeFlowCallButtonPayload`, `deeplinkPayload`.

---

## 6. Android protokol altyapısı

`found in`.

### 6.1 `VoipStanzaChildNode`

Calling alt sistemi, standart binary-stanza node'u (`C12140br`) yerine kendi node türünü kullanır:

```java
VoipStanzaChildNode node = new VoipStanzaChildNode.Builder("enc")
    .addAttribute("v", "2")
    .addAttribute("type", "pkmsg")
    .setData(encryptedBytes)
    .build()
```

`VoipStanzaChildNode.fromProtocolTreeNode(C12140br)`, iki node formatı arasında dönüştürür. (`C12140br`, `2.26.20.8` id'sidir, 2.27.2.2'de yeniden çözümlenmedi. `VoipStanzaChildNode` + `$Builder` ve `ProtocolJniHelper` (`createProtocolTreeNode`/`getAttributes`/`getChildren`/`getData`) 2.27.2.2'de hâlâ mevcut, `found`.)

### 6.2 `ProtocolJniHelper`

Native protocol-tree manipülasyonu için JNI bridge'i; native calling stack'i (`libwhatsapp.so`, `inferred`; 2.27.2.2'de değişti: eski ad `libwa.so` gönderilmiyor) tarafından, Java/Kotlin katmanına vermeden önce C++'tan IQ stanza'ları inşa etmek için kullanılır.

---

## 7. Android namespace envanteri — sürüm farkları

`found in` (smali üzerinde statik `const-string`/`const-string/jumbo` `xmlns` literal extraction'ı). §4–§5'teki node ağaçları `2.26.20.8` kapsamında kalır; bu bölüm yalnızca sonraki build'ler boyunca namespace-literal yüzeyini takip eder.

### 7.1 Önekli (`w:`/`urn:xmpp:`/`fb:`) namespace kümesi — `2.26.37.6` → `2.26.38.10` → `2.26.41.6` boyunca 30'da sabit; `2.26.49.6`/`2.27.2.2`'den itibaren 29 (bkz. §7.5)

`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`.

Üç yeniden kontrolün hiçbirinde önekli bir namespace eklenmedi veya kaldırılmadı (aşağıdaki liste 30 girişli `2.26.41.6` kümesidir; `w:biz:p2b_report`, `2.27.2.2`'de artık literal değildir, §7.5) (`2.26.37.6`→`2.26.38.10`: eklenen yok, kaldırılan yok; `2.26.38.10`→`2.26.41.6`: eklenen yok, kaldırılan yok).

### 7.2 `2.26.20.8` baseline tablosuna karşı fark

| | Namespace'ler |
|---|---|
| Yeni/daha önce listelenmemiş, `2.26.37.6`→`2.26.41.6`'da mevcut | `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` |
| `2.26.20.8`'de listelenmiş, `2.26.37.6`→`2.26.41.6`'da literal olarak yok | `w:biz:merchant_info`, `w:web` |

Her iki satır için uyarılar (`found in` / açık kaynak uyarısı, bir gerçeğe **yükseltilmemiş**):

- "Yeni" girişler `2.26.20.8`'de var olmuş ve o snapshot'ın tablosunda sadece numaralandırılmamış olabilir — "gözlenen" olarak kaydedildi, "eklendiği kanıtlanmış" olarak değil.
- Literal yokluğu kaldırılmayla uyumludur ama alt sistemin gittiğini kanıtlamaz (bir namespace string concatenation ile inşa edilebilir) — sebep **unknown**'dur, asla kaldırma olarak ileri sürülmez.
- Bare-word namespace'ler (`status`, `encrypt`, `usync`, `md`, `passkey`, `notification`, `receipt`, …) her yeniden kontrolde literal olarak hâlâ mevcut olarak doğrulandı; hit sayıları aynı token'ların ilgisiz string yeniden kullanımına hakim olduğundan, kaydedilen varlıktır (çokluk değil).

### 7.3 Business varyantı

`w:biz_utils` Business-only'dir, `2.26.37.6` Business build'inde (`WA-Business_2.26.39.3`, consumer `2.26.38.10`/`2.26.41.6` build'lerinden farklı tam bir build) gözlendi. Business-build `2.26.38.10` veya `2.26.41.6`'da tam olarak hâlâ gönderilip gönderilmediği **unknown**'dur (2.27.2.2: Business `2.27.2.2` build'inin 1 smali dosyasında mevcut, consumer build'de yok, `found`) — bu tam sürümlerde kontrol etmek için yerel olarak hiçbir `com.whatsapp.w4b` paketi mevcut değildi. `2.26.41.6`'da, `w:biz_utils`'in **consumer** smali'sinde yok olduğu (0 hit) doğrulandı, Business-only bir namespace için beklendiği gibi — bu, Business build'inin kendisi hakkında bir şey söylemez.

### 7.4 Yöntem notları (`found in`)

Extraction: build için tüm `smali*` dizinleri üzerinde `grep`/`const-string` taraması (`2.26.38.10`: `smali`..`smali_classes12`; `2.26.41.6`: `smali`..`smali_classes13` — `2.26.38.10`'dan bir dex dizini daha fazla, tamamen tarandı). Narrow-class (`[A-Za-z0-9:_]`) ve widened-class (`[A-Za-z0-9:._-]`) geçişleri her build'de aynı 30-namespace'lik önekli kümeyi verdi — karakter-sınıfı seçimine kaybolan literal yok. Dinamik string concatenation ile inşa edilen namespace'ler literal extraction'ın kapsamı dışındadır (yapı itibariyle **unknown**, yok olarak ileri sürülmez).

### 7.5 2.27.2.2 yeniden kontrolü (consumer `2.27.2.2`, Business spot-check)

`found in` (tüm consumer smali dizinleri üzerinde `const-string`/`const-string/jumbo` taraması; spot-check'ler, tam yeniden analiz değil).

| Öğe | 2.27.2.2 sonucu |
|---|---|
| Önekli namespace literal kümesi | **29** (değişti: 30 → 29). `2.26.49.6` ile aynı |
| §7.1 listesine göre düşen | `w:biz:p2b_report` (0 hit; sebep `unknown`, dinamik inşa dışlanmadı) |
| §7.1 listesine göre eklenen | yok |
| Literal olarak hâlâ yok | `w:biz:merchant_info`, `w:web` (0 hit) |
| Business-only | `w:biz_utils`: consumer'da 0 hit, Business build'inde mevcut |
| Bare namespace'ler / consent string'leri | `status`, `encrypt`, `usync`, `md`, `tos`, `privatestats`, `ctwa_consumer_consent`, `trackable`/`20240306` hâlâ literal olarak mevcut (yalnızca adlar) |

Web-türevi kelime dağarcığı (§2–§3) Android'de yalnızca string varlığı için kontrol edildi; Web şemalarının kendisi (194 op, 15 root tag, 29 bildirim varyantı, ağaçlar, sayılar) APK'dan ne doğrulanabilir ne de çürütülebilir (`unknown`). Smali literal'i olarak mevcut (`found`): `link_code_companion_reg`, `companion_hello`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, bildirim türleri `account_sync`/`companion_reg_refresh`/`digital_commerce_subscription`/`disappearing_mode`/`mediaretry`/`privacy_token`/`psa`/`server_sync`, receipt kelime dağarcığı (`played-self`, `read-self`, `peer_msg`, `server-error`, `inactive`, `enc_rekey_retry`, `participant_pn`, `participant_username`, `is_lid`), call öznitelikleri (`call-creator`, `call-id`, `caller_country_code`, `caller_pn`, `sender_lid`) ve child'lar `offer_notice`/`group_update`/`preaccept`, newsletter `live_updates` tag'leri, `w:g2` `add_request`/`phash`, stream tag'leri. Call child'ları `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` smali'de yoktur ama native lib'lerde string olarak bulunur (`libwhatsapp.so`, ayrıca `flow_control` için `libwhatsappmerged.so`, `relay_latency` için `librust.so`; yalnızca varlık). `w:growth`, `peer_participant_pn`, `web_client` için hiçbir yerde hit yok: büyük olasılıkla yalnızca Web, `inferred` (dinamik inşa edilen bir string dışlanamaz).

---

## 8. Platformlar arası ilişki (Web vs. Android)

Bu repodaki bu konu, belgelenmiş bir Web/Android çiftinin Web-kaynaklı yarısıdır: Android `xmpp-namespaces-android` kanıtı, bu Web-kaynaklı kataloğun "Android/APK-kaynaklı karşılığı" olduğunu açıkça belirtir — aynı kavramsal wire protokolü (bir Noise tüneli üzerinden ikili XMPP stanza'ları), iki farklı istemci codebase'inden iki farklı pipeline tarafından yakalanmış. Doğrudan örtüşme noktaları:

| Yüzey | Web (§3.4) | Android (§5) |
|---|---|---|
| Call sinyalleşme root'u | `call` server-push node'u, 24 yönlü `__variants` | `<call>` stanza'sı, 10 belgelenmiş child tag |
| Paylaşılan sinyalleşme adımları | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, group-call metadata'sı | `offer`, `accept`, `reject`, `terminate`, `enc_rekey`, `lobby`/group call'ları |
| Companion eşleme | `CompanionHello` IQ op'u, `xmlns="md"` (§2.3) | QR→`<iq xmlns="md">` kayıt akışı (§4.9) |

İki şema **bağımsız olarak türetilmiştir, birbirine karşı çapraz doğrulanmamıştır** — bu rapor onların byte-identical olduğunu ileri sürmez, yalnızca aynı alt sistemi iki açıdan belgeledikleri. `call` ve `md`'nin ötesinde, Web operasyon korpusu (§2) ile Android namespace kataloğu (§4) arasındaki 1:1 örtüşmenin kapsamı **unknown**'dur — research archive kanıtında iki korpus arasında sistematik bir cross-walk yoktur.

---

## 9. Pratik sonuç (kendi inference'ı, bir kaynak iddiası değil)

**Bu bölüm, research archive kaynağının kendi değerlendirmesidir, olduğu gibi taşınmıştır — bu raporda bağımsız olarak yeniden türetilmemiştir.** `baron-baileys-v2` (bir istemci uygulama projesi, repo kuralına göre 2026-11-01 itibariyle durduruldu), XMPP-stilinde ikili node encode/decode'unu elle uygular ve stanza şeklinin spot cross-check'leri için ad-hoc capture dump'larına güvenmiştir. Research archive kaynağının kendi görüşü, `wa-spec`'in `index.json`/`index.d.ts`'inin (§2–§3'ün kaynağı) bu ihtiyaç için önemli ölçüde daha iyi bir uyum olduğudur — sistematik, versiyonlanmış, çözülmüş enum kümeleri dahil öznitelik-başına tipli, günlük yenilenen — canlı capture'ın yerini **tutamayacağını** belirtirken: cardinality/optionality, gerçek trafiğin örneklenmiş bir değer dağılımından değil, parser control flow'undan inferred'dir. Bu özellikle WhatsApp Web'in stanza kümesidir; Android'in wire vocabulary'siyle (§8) örtüşme *beklenir*, bağımsız olarak doğrulanmamıştır, çünkü ikisi de aynı multi-device backend'ine aynı Noise-tünellenmiş ikili-XMPP protokolünü konuşur.

---

## 10. Çözülmemiş Android namespace'leri

`2.26.20.8` kaynaklarında mevcut ama kaynak tarafından tam olarak analiz edilmemiş `xmlns` string sabitleri olarak `found in`. "Muhtemel amaç", kaynağın kendi etiketlemesidir (**inferred**); request/response şekilleri **unknown**'dur.

| Namespace | Muhtemel amaç (doğrulanmamış, inferred) |
|---|---|
| `w:auth:backup:token` | Auth backup-token değişimi |
| `w:auth:key` | Auth key operasyonları |
| `w:b` | Internal |
| `w:comms` | İletişim |
| `w:comms:chat` | Chat-blocking toggle'ı (`getChatBlockingStatus`, `updateChatBlockingStatus`) |
| `w:biz` | Business özellikleri |
| `w:biz:catalog` | Business katalogu |
| `w:biz:merchant_info` | Merchant bilgisi |
| `w:qr` | QR-code operasyonları (MEX `qrCodeScan`'dan ayrı) |
| `urn:xmpp:whatsapp:account` | Account operasyonları |
| `urn:xmpp:whatsapp:push` | Push-notification token'ları |
| `urn:xmpp:ping` | XMPP keepalive ping'i |

Tüm 12'si `2.26.41.6`'da hâlâ literal olarak mevcut (§7.1); `2.26.20.8` snapshot'ından bu yana hiçbiri daha fazla çözülmedi. (2.27.2.2'de değişti: 12'nin 11'i literal olarak kalır; `w:biz:merchant_info` yoktur (0 hit, §7.5), sebep `unknown`.)

---

## 11. Bilinmeyenler

Her research archive konusunun kendi `found`/`tested`/`inferred`/`unknown` kontratına (`IMPORTANT.md`) göre kanıt kademeleri. Bu raporda hiçbir şey `tested on` değildir — her iki kaynak konu da yalnızca statiktir.

**Found (doğrudan kaynaktan okundu, buradaki en güçlü kademe):**
- Web: tam §2–§3 yapısal korpusu — 194 IQ operasyonu, 15 server-push root tag, tüm yazıya geçirilmiş node ağaçları, öznitelikler, enum değer listeleri, varyant adları.
- Android: tüm §4–§6 namespace node ağaçları (`2.26.20.8`; yalnızca 2.27.2.2 etiketli öğeler yeniden okundu), call-stanza tag'leri/alanları, protokol altyapısı sınıf adları, feature-flag ID'leri (**3843**, **24935**), ve 5 build boyunca (`2.27.2.2`'ye kadar) §7 namespace-literal envanteri.

**Inferred (research archive'in veya bu raporun kendi yorumu, literal bir kaynak ifadesi değil):**
- `enc_rekey`'nin "for reconnects" amacı (§5.4) — mekanizma found'dur, amaç Android kaynağının kendi yorumudur; 0–4 retry aralığı ve flag-3843 bağlantısı (§4.2) de 2.27.2.2 için `inferred`'dir; SyncD collection açıklamaları (§4.8), MEX gizlilik wire-değeri iddiası (§4.10) ve `libwhatsapp.so` tarafından native barındırma (§4.4, §6.2) `inferred`'dir.
- §10'un çözülmemiş namespace'ler için "muhtemel amaç" sütunu — kaynağın kendi etiketlemesi, ayrıştırılmış bir node ağacından türetilmemiş.
- §8'in platformlar arası örtüşme iddiası ve §9'un bütün pratik-sonuç bölümü — açıkça research archive'in kendi değerlendirmesi, bir `wa-spec`/Android-kaynağı iddiası değil.
- §7.2'deki "Yeni, veya daha önce listelenmemiş" namespace girişleri — önceden var olmuş ve sadece daha önce numaralandırılmamış olabilir; "gözlenen" olarak kaydedildi, "yeni olduğu kanıtlanmış" olarak değil.

**Unknown (kanıt yok, yanlış veya doğru olarak varsayılmaz):**
- `GetGroupInfo` için tam `Success` response ağacı (§2.4) — kaynak `index.json`'da mevcut, research archive dosyasında yazıya geçirilmemiş.
- `<wam>` (§4.4), `CallMessage` (§5.3) ve `SyncActionMessage` (§4.9) için binary protobuf alan düzenleri — payload varlığı found'dur, iç alan numaraları research archive kanıtında yok.
- Feature flag **3843** ve **24935**'in sunulan (vs. tanımlı) değeri — sunucu-kontrollü, statik olarak gözlemlenemez. Flag-3843 kapılama noktası 2.27.2.2'de bulunamadı (§4.2).
- 2.27.2.2'de `fb:thrift_iq` `type="set"` tag-`105` bug-report IQ'su (§4.7), `upi-batch` ağacı (§4.3) ve SyncD collection int'lerinin wire kullanımı (§4.8).
- Tam build'lerde `2.26.38.10` ve `2.26.41.6`'da WhatsApp Business namespace/node-ağacı eşdeğerliği — bu tam sürümlerde research archive'in extraction geçişleri için hiçbir Business APK'sı mevcut değildi (§7.3). Business `2.27.2.2` yalnızca spot-check edildi (`w:biz_utils`, `fb:thrift_iq` literal'i).
- Literal olarak yok olan namespace'lerin (`w:biz:merchant_info`, `w:web` ve `2.26.49.6`'dan beri `w:biz:p2b_report`) gerçekten kaldırılıp mı kaldırılmadığı yoksa dinamik olarak (string concatenation ile) mi inşa edildiği — yokluğun sebebi her yeniden kontrolde açıkça `unknown`'dur (§7.2).
- `call`/`md`'nin ötesinde Web Smax RPC korpusu (§2) ile Android namespace kataloğu (§4) arasındaki sistematik 1:1 eşleme — research archive kanıtında bir cross-walk yok (§8).
- WhatsApp Web `wa-xml` enum değer kümelerinin (§2–§3) tam katalog mu yoksa taban mı olduğu — kaynak açıkça yalnızca gözlenen-karşılaştırma değerlerinin yakalandığını belirtir, dolayısıyla çözülmüş bir `enumValues` listesi bir tabandır, garanti-tam bir küme değil.
