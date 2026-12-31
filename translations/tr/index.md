<!-- src-sha1: d4fa0213e5fe9e344fa5319eb75f8e8d1db3b6df -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Dokümantasyonu

**WhatsApp Android** dahili yapısının tersine mühendislikle çıkarılmış dokümantasyonu. APK'nin statik analizi, trafik dinlemesi yok.

<div class="grid cards" markdown>

-   :material-shield-lock: **[Yasaklama Sistemi](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    WFAC yaşam döngüsü, BizIntegrityQuery, şüpheli işaretleme, spam sinyalleri, önleme.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken & CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    Anti-spam doğrulama token'ları, NctSalt senkronizasyonu, stanza'lar, proto alanları, Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    Bot JID'leri, proto alanları, istek/yanıt protokolü, Baileys'in neden başarısız olduğu.

    `APK 2.26.41.6`

-   :material-shield-alert: **[Raporlama](WA_REPORTING.md)**

    ---

    Rapor türleri, SMAX spam_list stanza'sı, 97 spam_flow değeri, raporlama token'ları, engelleme akışı.

    `APK 2.26.41.6`

-   :material-fingerprint: **[İstemci Bütünlüğü](WA_CLIENT_INTEGRITY.md)**

    ---

    Keystore doğrulama, Play Integrity, WASafe, telemetri bayrakları, neyin gönderildiği.

    `APK 2.26.41.6`

-   :material-link-variant: **[Bağlı Cihaz Eşleştirme](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    QR ve eşleştirme kodu akışları, ADV imzalı kimlik, cihaz listesi, bağlantı kaldırma.

    `APK 2.26.41.6`

-   :material-at: **[Kullanıcı Adı](WA_USERNAME.md)**

    ---

    Kullanıcı adı işlemleri, kullanıcı adı anahtarı, LID ilişkisi, w:mex doc_id'leri.

    `APK 2.26.41.6`

-   :material-lock-check: **[Hesap Güvenliği](WA_ACCOUNT_SECURITY.md)**

    ---

    Parola ile giriş (#PWD_WA zarfı), PIN, kurtarma e-postası, passkey'ler, güvenilir cihazlar, native OPAQUE.

    `APK 2.26.41.6`

-   :material-account-plus-outline: **[Kayıt](WA_REGISTRATION.md)**

    ---

    /v2/* HTTPS API üzerinden Android telefon numarası kaydı: 2.27.2.2 endpoint tablosu, OTP yöntemleri ve seçimi, endpoint başına istek/yanıt alanları, 46 hata nedeni, bekleme alanları, cihaz kontrolleri, anahtar paketi, push ile teslim ve mex doc_id'leri.

    `APK 2.27.2.2`

-   :material-sync: **[Uygulama Durumu Senkronizasyonu](WA_APPSTATE_SYNC.md)**

    ---

    syncd koleksiyonları, yama'lar ve anlık görüntüler, MAC'ler ve LTHash, anahtar paylaşımı, 96 senkronizasyon eylemi.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Noise Taşıma Katmanı](WA_NOISE_TRANSPORT.md)**

    ---

    TCP üzerinden chatd, Noise XX el sıkışması, ClientPayload, binary node kodlaması, yeniden bağlanma geri çekilmesi, Tigon.

    `APK 2.26.41.6`

-   :material-lan-connect: **[Tigon Taşıma Katmanı](WA_TIGON_TRANSPORT.md)**

    ---

    WhatsApp'taki Meta Tigon HTTP/MNS yığını ve DistribGW ağ geçidi: sınıf aileleri, TigonHttpClientConfig, yeni DGWTigonService ve libdgw-tigon-service.so, Tigon Noise kanalı, OHTTP röleleri, libtigon-ue-reporter, yönlendirme ile chatd karşılaştırması.

    `APK 2.27.2.2`

-   :material-bell-ring-outline: **[Push Bildirimleri ve Amazon Device Messaging](WA_PUSH_ADM.md)**

    ---

    FCM ve Meta FBNS push kaydı, token ve payload anahtarı işleme, urn:xmpp:whatsapp:push yapılandırma IQ'ları, gelen push türleri, push ile teslim edilen kayıt OTP'si ve 2.27.2.2'de Amazon ADM'nin kaldırılması.

    `APK 2.27.2.2`

-   :material-phone-in-talk: **[Çağrı Sinyalleşmesi](WA_CALL_SIGNALING.md)**

    ---

    Çağrı stanza'ları, teklif ve çağrı anahtarı, yeniden anahtarlama, röle ve medya yolu, grup çağrıları, bağlantılar, çağrı kaydı.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[Medya Yükleme](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn, yükleme ve indirme URL'leri, HKDF medya anahtarları, AES-CBC + HMAC, devam ettirme ve yeniden deneme, sonuç kodları, native sağlamlaştırma.

    `APK 2.26.41.6`

-   :material-sync: **[USync](WA_USYNC.md)**

    ---

    USync stanza'sı, 4 mod, 10 bağlam, 30 senkronizasyon türü, kişi ve cihaz senkronizasyonu, LID eşlemesi.

    `APK 2.26.41.6`

-   :material-account-group: **[Grup Geçmişi](WA_GROUP_HISTORY.md)**

    ---

    Yeni üyeler için geçmiş paketi, companion cihazların geçmiş senkronizasyonu, adresleme modları, sınırlar.

    `APK 2.26.41.6`

-   :material-bullhorn: **[Yayın Listeleri](WA_BROADCAST_LISTS.md)**

    ---

    w:b liste IQ'ları, fan-out, aylık kota, spam uyarısı yasakları, status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[WAM Analitiği](WA_WAM_ANALYTICS.md)**

    ---

    WAM olay modeli, 4 kanal, w:stats yüklemesi, özel istatistikler, günlük olaylar, tampon formatı.

    `APK 2.26.41.6`

-   :material-flag: **[AB Props](WA_AB_PROPS.md)**

    ---

    Bayrak tabloları (21.424 id), MobileConfig, props senkronizasyonu, depolama, geçersiz kılmalar, bayrak kataloğu.

    `APK 2.26.41.6`

-   :material-database: **[Yerel Depolama](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db ve wa.db, anahtar tablolar, prefs, önbellekler, yedeklemeler, çıkış yapma silme yolları.

    `APK 2.26.41.6`

-   :material-folder-open-outline: **[WhatsApp Uygulama Veri Kökü](WA_APP_DATA_ROOT.md)**

    ---

    Uygulamanın özel veri dizininin dosya dosya haritası: çoklu hesap düzeni, shared_prefs aileleri, 19 veritabanının tamamı, files/, cache/ ve küçük dizinler; yazıcı, yaşam döngüsü ve hassasiyet bilgisiyle, yalnızca yapı.

    `APK 2.26.49.6`

-   :material-tune-variant: **[Yerel Depolama: Shared Preferences](WA_LOCAL_STORAGE_PREFS.md)**

    ---

    Tam shared_prefs kataloğu: factory mekanizması, alana göre dosyalar ve sahip/köken, anahtar aileleri ve türleri, kimlik bilgisi pref'leri (yalnızca adlar), AI ToS bayrakları ve 2.26.34.4'ten 2.27.2.2'ye sapma.

    `APK 2.27.2.2`

-   :material-database-clock-outline: **[Yerel Depolama: Önbellekler ve Telemetri](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md)**

    ---

    Cihaz üstü önbellekler (QPL izleri, VoIP metrikleri, Tigon/watls/Bloks/Flows, medya, WebView) ve Falco/Lacrima telemetri depoları: konumlar, biçimler, saklama süresi ve yerel veri sınıfları, yalnızca statik.

    `APK 2.27.2.2`

-   :material-import: **[Android Oturum İçe Aktarma](WA_ANDROID_SESSION_IMPORT.md)**

    ---

    keystore.xml Noise anahtarı depolaması ve PBKDF2+AES-OFB şifre çözme, axolotl.db alan eşlemesi ile birincil cihaz auth durumu ve 2.27.2.2 sınıf-id yeniden doğrulaması.

    `APK 2.27.2.2`

-   :material-key-chain-variant: **[Mesaj Sırları](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret, HKDF kullanım senaryosu anahtarları, şifrelenmiş reaksiyonlar, anketler ve etkinlikler, stanza uzantıları.

    `APK 2.26.41.6`

-   :material-lock-outline: **[Kripto Yapıları Kataloğu](WA_CRYPTO_SCHEMES.md)**

    ---

    WhatsApp'ın belgelenmiş kripto yapılarının kataloğu (#PWD_WA:11, message-secret HKDF, medya anahtarları, Noise, ADV, Shortcake, OPAQUE/VOPRF, WAFFLE, syncd, çağrı anahtarları, crypt15): KDF/şifre parametreleri, wa-decrypt kapsamı ve kanıt katmanları.

    `APK 2.27.2.2`

-   :material-swap-horizontal: **[Interop](WA_INTEROP.md)**

    ---

    Üçüncü taraf sohbet interop'u (devre dışı): w:interop IQ'ları, InteropMessage, JID alanları, onay.

    `APK 2.26.41.6`

-   :material-shield-off: **[Sansür Aşımı](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    WhatsApp Proxy, Psiphon SOCKS tüneli, engel kaldırma push'u, kayıt rölesi, eksik olanlar.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[Sunucu Güdümlü Arayüz](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix, Bloks, native flow'lar ve WhatsApp Flows, payload formatları, eylemler, güvenlik.

    `APK 2.26.41.6`

-   :material-account-off: **[Hesapsız Yüzey](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    Kayıt öncesi ekranlar, deep link'ler, host'lar, tanımlayıcılar, 97 dışa aktarılan bileşen.

    `APK 2.26.41.6`

-   :material-link-box-variant-outline: **[Derin Bağlantılar ve Intent'ler](WA_DEEP_LINKS.md)**

    ---

    DeepLinkActivity takma adı, ayrıştırıcı ve dağıtıcı, tüketici ve Business için şemalar ve ana bilgisayarlar, ret nedeni geçitleri, bugbash ve override-abprops bağlantıları ve dışa aktarılan bileşenlerin intent eylemleri.

    `APK 2.27.2.2`

-   :material-web: **[Uygulama İçi Tarayıcı Betikleri](WA_IN_APP_BROWSER.md)**

    ---

    WhatsApp'ın uygulama içi WebView'ına enjekte edilen 16 iabjs_* betiği: nonce korumalı birleşik JS köprüsü, giriş/ödeme/OTP otomatik doldurma kancaları, telemetri, native enjektör sınıfları, güvenlik özellikleri ve açık sorular.

    `APK 2.27.2.2`

-   :material-credit-card-outline: **[Ödemeler](WA_PAYMENTS.md)**

    ---

    Ödeme mesaj türleri, Hindistan UPI/NPCI CL kimlik bilgisi katmanı, GraphQL doc_id'leri, reddetme/hata işleme.

    `APK 2.26.41.6`

-   :material-bank-outline: **[Ödemeler: UPI, NPCI OTP Kuralları ve Ortak Kütüphane](WA_PAYMENTS_UPI_NPCI.md)**

    ---

    NPCI Common Library varlık seti (sürüm şablonları, doğrulama, CL hata kodları, credType değerleri), kimlik bilgisi/challenge blok biçimleri ve her iki CL neslini kapsayan 7 kurallı OTP otomatik okuma kural seti, 2.26.34.4'ten 2.27.2.2'ye.

    `APK 2.27.2.2`

-   :material-account-child-outline: **[Yönetilen Hesap](WA_MANAGED_ACCOUNT.md)**

    ---

    Ebeveyn denetimi (sponsor/bağımlı), BSP/Cloud-API işletme delegasyonundan ayrı.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[Tek Seferlik Görüntüleme](WA_VIEW_ONCE.md)**

    ---

    Proto işaretlemesi, FLAG_SECURE zorlaması, yerel silme işi, kullanılamaz hata durumu.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[İstemci Mod Tespiti](WA_CLIENT_MOD_DETECTION.md)**

    ---

    Mod/kurcalama tespit yüzeyi, genel ACRA mod probu, WaEnhancer saldırı yüzeyi.

    `APK 2.26.41.6`

-   :material-certificate-outline: **[Kod Şeffaflığı](WA_CODE_TRANSPARENCY.md)**

    ---

    APK kod şeffaflığı JWT'leri (RS256, Meta sertifikası, sürüm başına özet manifestleri) ve ayrı libtransparency.so Ed25519 yapıt doğrulayıcısı: şemalar, profiller, id'ye göre anahtarlar, sonuç kodları.

    `APK 2.27.2.2`

-   :material-signature-freehand: **[APK İmzalama ve Sürüm Kanalı](WA_APK_SIGNING.md)**

    ---

    APK imza şemaları v1-v3.1, genel parmak iziyle tek imzacılı WhatsApp LLC/Brian Acton soyu, Google Play kaynak damgası, tüketici/Business eşitliği, beta sürüm kanalı sabitleri ve 47 günlük derlenmiş build son kullanma mekanikleri.

    `APK 2.27.2.2`

-   :material-puzzle-outline: **[Üçüncü Taraf İstemciler ve Modlar](WA_THIRD_PARTY_CLIENTS_AND_MODS.md)**

    ---

    zapo-js (protokol istemcisi), WAEnhancer (Xposed kanca modülü) ve FaWhatsApp'ı (GB ailesi repack) karşılaştırır: her birinin neyi değiştirdiği, stok 2.27.2.2 tespitinin ne gözlemlediği ve nelerin bilinmediği.

    `APK 2.27.2.2`

-   :material-bullhorn-variant-outline: **[Kanallar ve Bültenler](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    Kanal JID/takip akışı, yönetici davetleri, bülten mesaj türleri, xmlns=newsletter IQ protokolü.

    `APK 2.26.41.6`

-   :material-poll: **[Anketler](WA_POLLS.md)**

    ---

    Anket mesaj sürüm geçmişi (v2-v6), oy gizliliği modeli, sonuç anlık görüntüleri, seçenek hash'lemesi.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[Sticker'lar](WA_STICKERS.md)**

    ---

    Sticker/lottie/paket mesaj türleri, üçüncü taraf paket intent'i ve content-provider sözleşmesi.

    `APK 2.26.41.6`

-   :material-calendar-star: **[Etkinlikler](WA_EVENTS.md)**

    ---

    Takvim tarzı etkinlikler, şifrelenmiş RSVP yanıtları, yaşam döngüsü, görünürlük modeli.

    `APK 2.26.41.6`

-   :material-link-variant: **[Çağrı Bağlantıları](WA_CALL_LINKS.md)**

    ---

    Misafir çağrı bağlantıları, link_query/link_join el sıkışması, bekleme odası, misafir JID tahsisi, röle/anahtar devri.

    `APK 2.26.41.6`

-   :material-account-group: **[Gruplar ve Topluluklar](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    Grup ve topluluk yapısı farkı, `w:g2`/`w:gp2`, eksiksiz grup+topluluk MEX işlem kataloğu, davetler, yönetici ayarları, topluluk katılım onayı.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[Kurumsal Hesaplar](WA_ORG_ACCOUNTS.md)**

    ---

    Kurumsal hesap varlık modeli, davet bağlantısı + e-posta OTP katılım akışı, `GraphQlOrgApi`/`OrgEmailCodeClient` işlemleri, Yönetilen Hesap ve Business API delegasyonundan farkı.

    `APK 2.26.45.10`

-   :material-robot-outline: **[Hatch/Muse AI Ajanı](WA_HATCH_MUSE.md)**

    ---

    Doğrulanmış Noise ağ geçidi VM taşıma katmanı, native carrier + SEV-SNP doğrulaması, ajan tarayıcısı noVNC akışı, çalışma alanı, Vesta OPAQUE kimlik/PIN kurtarma, ücretli katman, erişilebilirlik kararı.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[Business Uygulaması](WA_BUSINESS_APP.md)**

    ---

    Business APK'sinin tüketici WhatsApp'a göre yapısal farkı — özel paket kökleri, React Native yığını, native-lib farkı, GraphQL/MEX doc_id asimetrisi.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[Genç Hesapları](WA_TEEN_ACCOUNTS.md)**

    ---

    Reşit olmayan bir hesap için ebeveyn/vasi sponsor inceleme akışı, gezinme modeli, yaş doğrulama kapısı, onaylama/reddetme/incelenemez sonuçları.

    `APK 2.26.45.10`

-   :material-numeric: **[Binary Node Kodlaması](WA_BINARY_NODE_ENCODING.md)**

    ---

    Taşıma katmanının altındaki binary-XMPP stanza kodeki: çerçeve bayrakları, tag-byte tablosu, node düzeni, string sıkıştırması, JID kodlaması, token sözlüğü v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[XML Stanza'ları](WA_XML_STANZAS.md)**

    ---

    Web Smax RPC IQ derlemi, sunucu-push stanza dağıtımı, Android `xmlns` ad alanı kataloğu, `<call>` VoIP protokolü, SyncD, companion eşleştirme.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-tag-multiple-outline: **[XMPP Ad Alanları (Android)](WA_XMPP_NAMESPACES.md)**

    ---

    Özelliğe göre gruplanmış Android xmlns/IQ ad alanlarının eksiksiz kataloğu: yön, fiiller, öznitelikler, bildirim token'ları, 2.27.2.2'ye sürüm farkları (29 tüketici, 30 Business önekli) ve kanıt katmanları.

    `APK 2.27.2.2`

-   :material-message-text-outline: **[Mesaj Stanza Uzantıları](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    Mesaj-stanza özniteliği ve alt-node kataloğu, `biz`/`meta`/`bot`/`hsm`/`reporting` node'ları, 34-handler dağıtım envanteri, Baileys çağıran yanlış kullanım tablosu.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-bug-outline: **[Beta, Debug ve Geliştirici Özellikleri](WA_DEV_BETA_FEATURES.md)**

    ---

    Tüketici ve Business sürümlerindeki her beta, debug, geliştirici, dahili ve henüz etkinleştirilmemiş özellik: ne yaptığı, neyin geçit olduğu (AB prop'ları, pref'ler, intent'ler, derleme bayrakları), gönderilen varsayılanı ve beta kanalı/son kullanma mekanikleri.

    `APK 2.27.2.2`

-   :material-code-braces: **[Protobuf Şema Kurtarma](WA_PROTO_SCHEMA.md)**

    ---

    Protobuf şemasının protobuf-lite RawMessageInfo'dan nasıl yeniden kurulduğu (2.27.2.2: 1102 tüketici / 971 Business mesajı), 2.26.49.6'ya karşı addan bağımsız fark, konuya göre değişiklikler, name_map kullanımı, indirilebilir .proto dosyaları.

    `APK 2.27.2.2`

-   :material-format-list-bulleted: **[Kablo Mesajı Kataloğu](WA_MESSAGE_CATALOG.md)**

    ---

    Kataloglanmış 114 kablo mesajının üretilmiş dizini: 2.27.2.2 proto'dan yeniden okunan Message alan numaraları ve proto türleri, anahtar alanlar, grup, kanıt katmanı, kullanım sayıları, belge bağlantıları, 8 kataloglanmamış alan.

    `APK 2.27.2.2`

-   :material-source-branch: **[Sürümden Sürüme Değişiklikler](WA_VERSION_CHANGES.md)**

    ---

    Uygulamanın 2.26.41.6'dan 2.26.45.10 üzerinden 2.27.2.2'ye build başına değişiklik günlüğü: paketler, özellikler, proto farkları, doc_id değişiklikleri, native kütüphaneler, imzalama ve beta kanalı olguları, düzeltilen iddialar.

    `APK 2.27.2.2`

-   :material-graphql: **[GraphQL/Mex Sorgu ID Referansı](WA_GRAPHQL_MEX_IDS.md)**

    ---

    6 birinci taraf sorgu-ID sisteminin (`mex`, `www`, `facebook-schema`, `wamo`, `whatsapp-schema`, `whatsapp-client-persist`) tüm bilinen `doc_id`'leri, artı Android-Web ID farklılığı.

    `APK 2.27.2.2`

-   :material-cube-outline: **[Native Kütüphaneler Referansı](WA_NATIVE_LIBS.md)**

    ---

    89 native `.so` kütüphanesinin tamamı: boyut, dışa aktarımlar, köken, derleme kapsamı, inferred/found amaç — her biri indirilebilir yeniden yapılandırılmış kaynak `.zip` dosyasıyla birlikte.

    `APK 2.27.2.2`

-   :material-wrench-cog-outline: **[RE Metodolojisi ve Araçları](WA_RE_METHODOLOGY.md)**

    ---

    Her raporun arkasındaki statik analiz hattı: cihazsız Superpack native kütüphane çıkarımı, obfuscated ad kurtarma, protobuf şema yeniden yapılandırması, toplu native derleme.

    `APK 2.27.2.2`

</div>

!!! info "Yakında"
    Daha fazla rapor yakında geliyor: her yeni APK sürümü için yeni konular ve güncellemeler.

## Katkıda bulunun

Bir hata mı buldunuz, bir özellik mi istiyorsunuz, yoksa hiçbir raporun kapsamadığı bir konu mu var? Bir issue açın — en hızlı yol bu.

[:material-bug: Hata bildir](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: Özellik öner](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: Konu talep et](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## Bağlantılar

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: Depo](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: Değişiklik Günlüğü](CHANGELOG.md){ .md-button }

## Raporlar nasıl okunur

!!! success "found"
    Decompile edilmiş APK kodunda doğrudan okunmuştur.

!!! warning "inferred"
    Kod bağlamından veya adlandırmadan çıkarılmıştır. Çalışma zamanında doğrulanmamıştır.

!!! failure "(2.26.26.4, not re-verified)"
    Daha eski bir APK'den aktarılmıştır. Muhtemelen güncelliğini kaybetmiş olarak değerlendirin.

Her rapor bir **Changes vs 2.26.26.4** tablosuyla biter. Obfuscated sınıf adları (örn. `C51530MtC`) her build'de değişir.

## Kapsam

- Yasaklama sistemi: WFAC yaşam döngüsü, GraphQL BizIntegrityQuery, güven katmanları
- Şüpheli işaretleme: ne zaman, neden, sinyaller, önleme
- Raporlama sistemi: SMAX stanza'ları, spam_list, rapor türleri
- XMPP ayrıntıları: stanza yapıları, binary token sözlüğü
- İstemci tarafı sinyaller: dhash, mesaj hızı, yayın sınırları, WaFA
- Raporlama, istemci bütünlüğü, bağlı cihaz eşleştirme, kullanıcı adları
</content>
