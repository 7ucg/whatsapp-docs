<!-- src-sha1: 20250c1263de832f47645a977c376c68b42a0615 -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

**WhatsApp Android** iç yapısının tersine mühendislikle çıkarılmış dokümantasyonu. APK'nın statik analizi, trafik dinleme yok.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Ban System](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    WFAC yaşam döngüsü, BizIntegrityQuery, şüpheli işaretleme, spam sinyalleri, önleme.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Spam karşıtı doğrulama token'ları, NctSalt senkronizasyonu, stanza'lar, proto alanları, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    Bot JID'leri, proto alanları, istek/yanıt protokolü, Baileys neden başarısız olur.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Reporting](WA_REPORTING.md)**

    ---

    Şikayet türleri, SMAX spam_list stanza'sı, 97 spam_flow değeri, şikayet token'ları, engelleme akışı.

    `APK 2.26.41.6`

-   :material-fingerprint: **[Client Integrity](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore attestation, Play Integrity, WASafe, telemetri flag'leri, nelerin gönderildiği.

    `APK 2.26.41.6`

-   :material-link-variant: **[Linked-Device Pairing](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    QR ve eşleştirme kodu akışları, ADV imzalı kimlik, cihaz listesi, bağlantıyı kaldırma.

    `APK 2.26.41.6`

-   :material-at: **[Username](WA_USERNAME.md)**

    ---

    Kullanıcı adı işlemleri, kullanıcı adı anahtarı, LID ilişkisi, w:mex doc_id'leri.

    `APK 2.26.41.6`

-   :material-lock-check: **[Hesap güvenliği](WA_ACCOUNT_SECURITY.md)**

    ---

    Parola ile giriş (#PWD_WA zarfı), PIN, kurtarma e-postası, passkey'ler, güvenilen cihazlar, yerel OPAQUE.

    `APK 2.26.41.6`

-   :material-sync: **[Durum eşitleme](WA_APPSTATE_SYNC.md)**

    ---

    syncd koleksiyonları, yamalar ve anlık görüntüler, MAC'ler ve LTHash, anahtar paylaşımı, 96 sync action.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise aktarımı](WA_NOISE_TRANSPORT.md)**

    ---

    TCP üzerinden chatd, Noise XX el sıkışması, ClientPayload, binary node kodlaması, yeniden bağlanma backoff'u, Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[Arama sinyalleşmesi](WA_CALL_SIGNALING.md)**

    ---

    Arama stanza'ları, offer ve call key, rekey, relay ve medya yolu, grup aramaları, bağlantılar, arama geçmişi.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Medya yükleme](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, yükleme ve indirme URL'leri, HKDF medya anahtarları, AES-CBC + HMAC, devam ettirme ve yeniden deneme, sonuç kodları, yerel hardening.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

    ---

    USync stanza'sı, 4 mod, 10 bağlam, 30 sync türü, kişi ve cihaz eşitleme, LID eşlemesi.

    `APK 2.26.41.6`

-   :material-account-group: **[Grup geçmişi](WA_GROUP_HISTORY.md)**

    ---

    Yeni üyeler için geçmiş paketi, companion cihazların history sync'i, adresleme modları, limitler.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Yayın listeleri](WA_BROADCAST_LISTS.md)**

    ---

    w:b liste IQ'ları, fan-out, aylık kota, spam uyarısı yasakları, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM analitiği](WA_WAM_ANALYTICS.md)**

    ---

    WAM olay modeli, 4 kanal, w:stats yüklemesi, özel istatistikler, günlük olaylar, tampon biçimi.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Flag tabloları (21.424 id), MobileConfig, props eşitleme, depolama, override'lar, flag kataloğu.

    `APK 2.26.41.6`

-   :material-database: **[Yerel depolama](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db ve wa.db, ana tablolar, prefs, önbellekler, yedekler, çıkışta silme yolları.

    `APK 2.26.41.6`

-   :material-key-chain-variant: **[Mesaj sırları](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, kullanım durumuna göre HKDF anahtarları, şifreli tepkiler, anketler ve etkinlikler, stanza uzantıları.

    `APK 2.26.41.6`

-   :material-swap-horizontal: **[Birlikte çalışabilirlik](WA_INTEROP.md)**

    ---

    Üçüncü taraf sohbet birlikte çalışabilirliği (kapalı): w:interop IQ'ları, InteropMessage, JID alan adları, onay.

    `APK 2.26.41.6`

-   :material-shield-off: **[Sansür aşma](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, Psiphon SOCKS tüneli, engel kaldırma push'u, kayıt relay'i, bulunmayanlar.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Sunucu tarafından yönetilen arayüz](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flows ve WhatsApp Flows, payload biçimleri, eylemler, güvenlik.

    `APK 2.26.41.6`

-   :material-account-off: **[Hesapsız yüzey](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Kayıt öncesi ekranlar, deep link'ler, host'lar, tanımlayıcılar, 97 dışa açık bileşen.

    `APK 2.26.41.6`

-   :material-credit-card-outline: **[Ödemeler](WA_PAYMENTS.md)**

    ---

    Ödeme mesajı türleri, UPI/NPCI CL kimlik bilgisi katmanı (Hindistan), GraphQL doc_id'leri, ret/hata işleme.

    `APK 2.26.41.6`

-   :material-account-child-outline: **[Yönetilen hesap](WA_MANAGED_ACCOUNT.md)**

    ---

    Ebeveyn denetimi (sponsor/dependent), BSP/Cloud-API iş devrinden farklıdır.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Tek seferlik görüntüleme](WA_VIEW_ONCE.md)**

    ---

    Proto işaretleme, FLAG_SECURE uygulaması, yerel silme işi, unavailable hata durumu.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[İstemci mod tespiti](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Mod/kurcalama tespit yüzeyi, genel ACRA mod sondası, WaEnhancer saldırı yüzeyi.

    `APK 2.26.41.6`

-   :material-bullhorn-variant-outline: **[Kanallar ve bültenler](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Kanal JID'i/takip akışı, yönetici davetleri, newsletter mesaj türleri, xmlns=newsletter IQ protokolü.

    `APK 2.26.41.6`

-   :material-poll: **[Anketler](WA_POLLS.md)**

    ---

    Anket mesajı sürüm geçmişi (v2-v6), oy gizliliği modeli, sonuç anlık görüntüleri, seçenek hashleme.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Çıkartmalar](WA_STICKERS.md)**

    ---

    Sticker/lottie/pack mesaj türleri, üçüncü taraf paket intent ve content provider sözleşmesi.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Etkinlikler](WA_EVENTS.md)**

    ---

    Takvim tarzı etkinlikler, şifreli RSVP yanıtları, yaşam döngüsü, görünürlük modeli.

    `APK 2.26.41.6`

-   :material-link-variant: **[Arama bağlantıları](WA_CALL_LINKS.md)**

    ---

    Misafir arama bağlantıları, link_query/link_join el sıkışması, bekleme odası, misafir JID ataması, relay/anahtar teslimi.

    `APK 2.26.41.6`

-   :material-account-group: **[Gruplar ve Topluluklar](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Grup vs. topluluk yapısı, `w:g2`/`w:gp2`, grup+topluluk için eksiksiz MEX işlem kataloğu, davetler, yönetici ayarları, topluluk katılım onayı.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Organizasyon Hesapları](WA_ORG_ACCOUNTS.md)**

    ---

    Organizasyon hesabı varlık modeli, davet bağlantısı + e-posta OTP katılım akışı, `GraphQlOrgApi`/`OrgEmailCodeClient` işlemleri, Yönetilen Hesap ve Business API devrinden farkı.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse Yapay Zeka Ajanı](WA_HATCH_MUSE.md)**

    ---

    Attested Noise-gateway VM aktarımı, yerel carrier + SEV-SNP attestation, ajan-tarayıcı noVNC akışı, workspace, Vesta OPAQUE kimliği/PIN kurtarma, ücretli katman, erişilebilirlik kararı.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[İşletme Uygulaması](WA_BUSINESS_APP.md)**

    ---

    Business APK'sının tüketici WhatsApp'ına karşı yapısal diff'i — özel paket kökleri, React Native yığını, native-lib diff'i, GraphQL/MEX doc_id asimetrisi.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Genç Hesapları](WA_TEEN_ACCOUNTS.md)**

    ---

    Bir reşit olmayanın hesabı için ebeveyn/veli onay akışı, navigasyon modeli, yaş doğrulama kapısı, onayla/reddet/incelenemiyor sonuçları.

    `APK 2.26.45.10`

-   :material-binary: **[İkili Node Kodlaması](WA_BINARY_NODE_ENCODING.md)**

    ---

    Taşıma katmanının altındaki ikili XMPP stanza kodek'i: frame flag byte'ı, tag-byte tablosu, node düzeni, string sıkıştırması, JID kodlaması, token dictionary v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanza'ları](WA_XML_STANZAS.md)**

    ---

    Web Smax RPC IQ derlemi, server-push stanza dispatch'i, Android `xmlns` namespace kataloğu, `<call>` VoIP protokolü, SyncD, companion eşleştirmesi.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[Message Stanza Extensions](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Mesaj stanza'sı özellik ve child-node kataloğu, `biz`/`meta`/`bot`/`hsm`/`reporting` node'ları, 34 handler'lık dispatch envanteri, Baileys yanlış kullanım tablosu.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

</div>

!!! info "Yakında"
    Yakında daha fazla rapor geliyor: yeni konular ve her yeni APK sürümü için güncellemeler.

## Katkıda bulunun

Bir hata mı fark ettiniz, bir özellik mi istiyorsunuz ya da henüz hiçbir raporun kapsamadığı bir konu mu var? Bir issue açın — en hızlı yol budur.

[:material-bug: Hata bildir](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Özellik öner](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Konu iste](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Bağlantılar

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Repository](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Changelog](CHANGELOG.md){ .md-button }

## Raporlar nasıl okunur

!!! success "found"
    Çözülmüş (decompile edilmiş) APK kodunda doğrudan okundu.

!!! warning "inferred"
    Kod bağlamından veya adlandırmadan çıkarıldı. Çalışma zamanında doğrulanmadı.

!!! failure "(2.26.26.4, not re-verified)"
    Eski bir APK'dan devralındı. Güncelliğini yitirmiş olabileceği göz önünde bulundurulmalı.

Her rapor bir **Changes vs 2.26.26.4** tablosuyla biter. Obfuscate edilmiş sınıf adları (ör. `C51530MtC`) her derlemede değişir.

## Kapsam

- Ban sistemi: WFAC yaşam döngüsü, GraphQL BizIntegrityQuery, güven kademeleri
- Şüpheli işaretleme: ne zaman, neden, sinyaller, önleme
- Şikayet sistemi: SMAX stanza'ları, spam_list, şikayet türleri
- XMPP ayrıntıları: stanza yapıları, binary token sözlüğü
- İstemci tarafı sinyaller: dhash, mesaj hızı, broadcast limitleri, WaFA
- Şikayet, istemci bütünlüğü, bağlı cihaz eşleştirme, kullanıcı adları
