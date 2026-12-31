<!-- src-sha1: 17ee6017db300fcb716e98ab1405360449dbd38b -->
# WhatsApp Third-Party Clients and Mods — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp'a stok uygulama olmadan dokunan üç üçüncü taraf artifact'ın analiz düzeyinde karşılaştırması — `zapo-js` (sıfırdan yazılmış protokol istemcisi), WAEnhancer (`com.wmods.wppenhacer`, Xposed/LSPosed hook modülü) ve FaWhatsApp (`com.fawhatsapp`, GBWhatsApp/YoWhatsApp ailesinden repack) — her birinin neyi değiştirdiği veya uyguladığı, tespite neyi açık ettiği ve hangi stok WhatsApp kodunun (2.27.2.2 consumer ve Business) bunları gözlemlediği ya da yok saydığı

---

## 1. Genel bakış

Üç yapısal olarak farklı türde resmi olmayan yazılım ele alınıyor. Nerede çalıştıkları, hangi stok katmanı değiştirdikleri ve dolayısıyla stok istemcinin onlar hakkında neyi gözlemleyebildiği bakımından ayrışıyorlar.

| Artifact | Tür | Çalıştığı yer | Çalışma zamanında bulunan stok WhatsApp kodu | Kanıt temeli |
|----------|------|---------|-----------------------------------------|----------------|
| `zapo-js` (npm) | WhatsApp Web multi-device protokolünün sıfırdan TypeScript uygulaması | Ayrı süreç (Node/tarayıcı); WhatsApp kodunu asla çalıştırmaz | yok | üçüncü taraf dokümantasyon anlık görüntüsü (2026-08-28), WhatsApp kanıtı değil; protokol iddiaları 2.27.2.2'ye karşı örnekleme ile kontrol edildi |
| WAEnhancer / WPPEnhacer (`com.wmods.wppenhacer`) | Xposed/LSPosed modülü | `com.whatsapp` süreci içinde | hepsi (modül onu hook eder) | modlanmış bir kurulumun cihaz üstü artifact'ları (data-root yakalaması 2026-08-28) + stok build'lerde yokluk taramaları |
| FaWhatsApp (`com.fawhatsapp`) | Yeniden paketlenmiş, yeniden markalanmış GB ailesi istemci APK'sı | Kendi paketi, kendi imzası | değiştirilmiş bir kopyası (repack) | tek bir APK dosyasının statik analizi (`WhatsApp_2.26.28.78.apk` adlı), tek-DEX jadx + apktool kaynakları |

Kanıt katmanları research archive'in `IMPORTANT.md` dosyasını izler: `found` (kod, kaynak veya dosyalardan okunan), `inferred` (`found`'dan türetilen), `unknown`. Burada hiçbir şey canlı sunucuda `tested` değildir. Her şey statiktir.

Kapsam sınırı: bu rapor üç artifact'ı karşılaştırır. Stok tespit yığınının mekaniği başka yerlerde bulunur ve tekrarlanmadan bağlantılanır:

| Konu | Rapor |
|-------|--------|
| `is_whatsapp_plus_user` probe'u, hook-framework yokluk taraması, WFAC ban UI, WaEnhancer saldırı yüzeyi | [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) |
| Keystore attestation, Play Integrity, WASafe, imza öz-kontrolü, kurulum kaynağı, §9 Baileys/protokol istemcileri | [`WA_CLIENT_INTEGRITY.md`](WA_CLIENT_INTEGRITY.md) |
| Chatd Noise handshake, `ClientPayload`, `UserAgent`, portlar | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Binary node (stanza) codec'i | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| Primary tarafı eşleştirme, `DeviceProps`, ADV kimliği | [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md) |
| App-state sync kanalı | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| GraphQL/MEX `doc_id` kataloğu | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| Gizlilik token'ları (`tctoken`) | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Ban durum makinesi | [`WA_BAN_SYSTEM_DEEP_EN.md`](WA_BAN_SYSTEM_DEEP_EN.md) |
| Hangi cihaz üstü dosyaların stok değil mod tarafından yazıldığı | [`WA_LOCAL_STORAGE_CACHE_TELEMETRY.md`](WA_LOCAL_STORAGE_CACHE_TELEMETRY.md) §8.2, [`WA_LOCAL_STORAGE.md`](WA_LOCAL_STORAGE.md) |

Mevcut hiçbir rapor zapo-js veya FaWhatsApp'ı kapsamaz. WAEnhancer yalnızca bir saldırı yüzeyi bölümü olarak ele alınır (`WA_CLIENT_MOD_DETECTION.md` §5); bu rapor artifact'lar arası karşılaştırmayı ekler ve o bölümü yeniden türetmez.

### 1.1 Sürümler ve etiketler

| Öğe | Sürüm | Not |
|------|---------|------|
| Kontrol edilen stok build'ler | 2.27.2.2 consumer (`com.whatsapp`) ve Business (`com.whatsapp.w4b`) | `smali*`, `assets`, `res`, manifest üzerinde yokluk/varlık grep'leri (§6) |
| Önceki stok kanıtı | 2.26.49.6, 2.26.41.6 | bir iddia veya sınıf id'si oradan geliyorsa satır içi etiketlenir |
| zapo-js dokümanları | anlık görüntü 2026-08-28, paket sürümü kaydedilmedi | hangi upstream sürümü olduğu `unknown`; dokümanlar "1.0, semver" diyor |
| WAEnhancer artifact'ları | 34.x dönemi bir build çalıştıran cihazda yakalandı (bkz. `WA_LOCAL_STORAGE_CACHE_TELEMETRY.md` §8.2) | modun kendi sürümü kaydedilmedi (`unknown`) |
| FaWhatsApp APK | dosya adı `WhatsApp_2.26.28.78.apk`, kendi credits asset'ine göre mod tabanı "GBWhatsApp V34.00" | tek sürüm işareti dosya adıdır (`found`); stok build eşdeğerliği iddia edilmez |

Obfuscate edilmiş sınıf id'leri build başına değişir. Aşağıdaki id'ler okundukları build'i taşır.

---

## 2. Karşılaştırma matrisi

| Eksen | `zapo-js` | WAEnhancer | FaWhatsApp |
|------|-----------|------------|------------|
| Stok kodu değiştirir mi? | tüm istemci; stok APK devrede değil | hayır; stok kodun davranışını çalışma zamanında yamalar | evet; kendi paketi altında değiştirilmiş bir kopya sunar |
| Stok Java/UI katmanı çalışır mı? | hayır | evet, hook'lanmış | evet, değiştirilmiş, artı mod kütüphaneleri |
| Stok native lib'ler çalışır mı? | hayır | evet (dokunulmamış, `inferred`) | evet (paketlenmiş), artı kendi `libsaleh.so` / `libabu9aleh.so` |
| Süreç kimliği | uygulama değil | `com.whatsapp` | `com.fawhatsapp` |
| APK imzası | yok | stok (Play) imzası, modül ayrı bir APK | yeniden imzalanmış (farklı sertifika, repack'ten `inferred`) |
| Mantığın bulunduğu yer | JS/TS kütüphanesi | Xposed modül dex'i, çalışma zamanı sınıf çözümleme | Java mod katmanları (GB/Yo/Abood/`abu9aleh`) + strip edilmiş native lib'ler |
| Neyi değiştirir | WhatsApp'ta hiçbir şeyi; istemci davranışını yeniden uygular | presence, revoke ve okundu bilgisi işleme, stanza görünürlüğü (§4.3) | UI/davranış özellikleri, yeniden markalama, yalnızca yerel sohbet düzenleme (§5.3) |
| Eklediği yerel durum | takılabilir store (SQL, Redis, Mongo, bellek) | stok data dizininde prefs, iki SQLite DB, stanza log'u, hook tanılamaları | kendi uygulama data dizini; incelenmedi |
| Wire protokolü | sıfırdan konuşur (dokümanlarına göre) | stok istemci konuşur; mod, gönderileni değiştirebilir (hook'lanmış yollar) | stok kökenli istemci konuşur |
| Numara kaydı | yok (dokümanlara göre: yalnızca önceden eşleştirilmiş kimlik bilgileri) | stok | stok kökenli |
| Onu gözlemleyebilen stok istemci tarafı tespit | yok (hiçbir stok kod çalışmaz) | yalnızca genel probe'lar (§6) | yalnızca genel probe'lar, artı paket/imza farkları (§6) |
| Stokta adıyla mod tespiti | yok | yok | yok |

---

## 3. `zapo-js` — bağımsız protokol istemcisi

Kaynak: research archive'deki `Etc/zapo-comparison.md`, üçüncü taraf projenin kendi dokümantasyonunun bir özeti. Research archive bunu tersine mühendislik kanıtı olmayan olarak işaretler. Zapo hakkındaki aşağıdaki her ifade "kendi dokümanlarına göre"dir (WhatsApp açısından en fazla `inferred`; nasıl davrandığı açısından `unknown`).

### 3.1 Nedir

| Öğe | İfade (zapo'nun kendi dokümanlarına göre) |
|------|----------------------------------|
| Köken | sıfırdan TypeScript uygulaması; açıkça Baileys'in sarmalayıcısı veya fork'u değil |
| Belirtilen doğruluk kaynağı | deobfuscate edilmiş WhatsApp Web istemcisi; protobuf / app-state / MEX şema artifact'ları harici bir spec projesi tarafından üretilir |
| Hedef | yüksek ölçekli, çok oturumlu bot/otomasyon iş yükleri; 1.0 ve semver iddiası |
| Transport | WebSocket (tarayıcı/Node) veya ham TCP ("mobile mode") -> Noise `XX` tarzı handshake (Curve25519, AES-GCM, SHA-256) -> binary stanza codec'i -> stanza id ile IQ eşleştirme -> Signal E2E |
| Kimlik modeli | multi-device companion; yalnızca önceden eşleştirilmiş kimlik bilgileriyle bağlanır; yeni numara kaydı yok |
| Adresleme | mümkün olduğunda telefon numarası JID'i yerine LID'i tercih eder |
| Yeniden bağlanma | çağırana bırakılmış (Baileys ile aynı) |

### 3.2 Mimari ve Baileys'ten farklar

| Yön | zapo-js | Baileys (karşılaştırma için) |
|--------|---------|------------------------|
| İstemci biçimi | ince `WaClient` (yaşam döngüsü, auth, tipli olaylar) + alan başına koordinatörler (`message`, `group`, `newsletter`, `presence`, `chat`, `privacy`, `profile`, `business`, `bot`, `email`, `status`, `broadcastList`, `auth`, `lowlevel`) | tek nesne üzerinde düz socket metotları |
| Kalıcılık | `createStore({ backends, providers })`; herhangi bir backend var olduğunda her alan (`auth`, `signal`, `preKey`, `session`, `identity`, `senderKey`, `appState`, `privacyToken`, isteğe bağlı `messages`/`threads`/`contacts`) açıkça atanmalıdır; isteğe bağlı LRU `cacheLayer`; `sessionId` başına tek yazıcı | `AuthenticationState` nesnesi (`creds` + key store), çağıran `creds.update`'i bağlar |
| Backend'ler | bellek, SQLite, PostgreSQL, MySQL, Redis, MongoDB, özel `WaStoreBackend` | dosya/JSON veya özel |
| Oturum kapsamı | her store sorgusu ve istemci açık `sessionId` ile kapsamlanır (multi-tenant birinci sınıf) | socket başına tek auth state |
| Olaylar | istemcide her konu için tek tipli olay (`message`, `receipt`, `group`, `auth_qr`, `auth_paired`, ...) | tek `ev` emitter'ı |
| Gönderme API'si | `client.message.send(to, content)`; content ayrık `type` birleşimi veya ham `Proto.IMessage`; stanza `type`/media-type/`polltype`/`event_type` öznitelikleri doldurulmuş proto alanından çözülür | anahtara göre şekil konvansiyonu |
| Migrasyon | ayrı `wa-store-migrate` paketi bir Baileys `{ creds, keys }` anlık görüntüsünü zapo store anlık görüntüsüne dönüştürür; Signal alanları için küçük uyarılarla kayıpsız olarak belgelenmiş (yalnızca en son sender-key durumu tutulur; privacy-token zaman damgaları saniye altı hassasiyeti kaybeder) | yok |
| Numara kaydı | yok | mobile-mode fork'larda destekli |

Tüm satırlar: WhatsApp açısından `unknown` (uygulamayı değil bir kütüphaneyi tanımlarlar). Bu reponun kendi fork'unun Baileys tarafı davranışı `WA_CLIENT_INTEGRITY.md` §9 ve `WA_LINKED_DEVICE_PAIRING.md` §10'da ele alınır.

### 3.3 Stok 2.27.2.2'ye karşı kontrol edilen protokol iddiaları

Yalnızca zapo'nun aktardığı WhatsApp protokolü olguları kontrol edildi (Android build'inde string/proto varlığı). Varlık, sabitin build'le geldiğini gösterir; wire üzerinde nasıl kullanıldığını göstermez.

| zapo iddiası | Stok 2.27.2.2 sonucu | Katman | Ayrıntı raporu |
|------------|-----------------------|------|----------------|
| Noise `XX` (Curve25519, AES-GCM, SHA-256) | literal `Noise_XX_25519_AESGCM_SHA256` consumer'da 1 smali dosyasında ve Business'ta 1 dosyada (kendi kontrolümüz) | `found` | [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) |
| Token sözlüklü binary node codec'i | codec mevcut: `smali/X/15j` içinde koruma string'i `server to client stanza fragmentation not supported` (2.26.49.6'da `X/14Y`'ydi); token tablosu yeniden diff'lenmedi | `found` (codec) / `unknown` (tablo) | [`WA_BINARY_NODE_ENCODING.md`](WA_BINARY_NODE_ENCODING.md) |
| `msg` / `pkmsg` / `skmsg` payload türleri | `"pkmsg"` 10, `"skmsg"` 6 smali dosyasında (research archive sayımı); fanout mantığı yeniden okunmadı | `found` (varlık) | [`WA_MESSAGE_STANZA_EXTENSIONS.md`](WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Kendi diğer cihazlarına `deviceSentMessage` kopyaları | alan 2.27.2.2 deobfuscate proto'sunda mevcut (bir protobuf alanı, smali string'i değil) | `found` | |
| Grup `addressing_mode` (PN ve LID) | `"addressing_mode"` 15 smali dosyasında; grup başına gönderilen değerler yeniden okunmadı | `found` (varlık) / `unknown` (değerler) | [`WA_GROUPS_AND_COMMUNITIES.md`](WA_GROUPS_AND_COMMUNITIES.md) |
| App-state ayrı, şifreli, MAC'li, LT-hash'li bir kanaldır | zapo geçişinde yeniden kontrol edilmedi | burada `unknown`; rapora bakın | [`WA_APPSTATE_SYNC.md`](WA_APPSTATE_SYNC.md) |
| Medya istemci tarafında şifrelenir (AES-CBC + HMAC), bant dışı yüklenir | `AES/CBC/PKCS5Padding` 17 smali dosyasında; medya anahtarı info string'i `WhatsApp Image Keys` 1 dosyada; anahtar çizelgesi ve HMAC yeniden türetilmedi | `found` (primitive) / `unknown` (şema) | [`WA_MEDIA_UPLOAD.md`](WA_MEDIA_UPLOAD.md) |
| Yeni yüzeyler GraphQL-over-IQ (MEX) üzerinden gider | `w:mex` literal'i 1 smali dosyasında; doc_id kataloğu değişti: 2.26.49.6'ya göre 19 yeni op, 1 kaldırılmış, 16 doc_id değişmiş | `found` | [`WA_GRAPHQL_MEX_IDS.md`](WA_GRAPHQL_MEX_IDS.md) |
| `polltype` / `event_type` stanza öznitelikleri | adlar sırasıyla 11 / 29 smali dosyasında; eşleme mantığı yeniden okunmadı | `found` (varlık) | [`WA_POLLS.md`](WA_POLLS.md), [`WA_EVENTS.md`](WA_EVENTS.md) |
| Gönderme taksonomisini destekleyen mesajlar (`pollUpdateMessage`, `eventMessage`, `eventResponseMessage`, `pinInChatMessage`, `keepInChatMessage`, `ptvMessage`, `stickerPackMessage`, `encReactionMessage`) | hepsi 2.27.2.2 deobfuscate proto'sunda mevcut; 2.26.49.6'ya göre proto diff: 1046 aynı, 37 değişmiş, 16 eşleşmeyen sınıf; bu sekizinin değişenler arasında olup olmadığı kontrol edilmedi | `found` (varlık) / `unknown` (delta) | |
| `privacyToken` kalıcılık alanı | wire adı `"privacy_token"` 11 smali dosyasında | `found` | [`WA_TCTOKEN_CSTOKEN.md`](WA_TCTOKEN_CSTOKEN.md) |
| Store düzeni, migrasyon aracı, kayıt yok, yeniden bağlanma tutumu | WhatsApp olguları değil | `unknown` | |

Sonuç: 2.27.2.2 için hiçbir zapo protokol iddiasının düzeltilmesi gerekmedi. Bu, bir üçüncü tarafın açıklamasının build'le gelen sabitlerle tutarlılığıdır; zapo'nun uygulamasının doğrulanması değildir.

### 3.4 Tespite maruz kalma ve WhatsApp tarafı tepkisi

| Soru | Cevap | Katman |
|----------|--------|------|
| Bir zapo oturumuna karşı herhangi bir stok istemci tarafı kontrol çalışır mı? | Hayır. Attestation, imza, kurulum kaynağı, root/emülatör ve WASafe kodu Android uygulamasında çalışır; bir protokol istemcisi bunu asla çalıştırmaz | `found` (yapı gereği, `WA_CLIENT_INTEGRITY.md` §9) |
| Sunucu, stok istemcinin göndereceği ve protokol istemcisinin atladığı neyi görür? | `keystore_attestation` / `integrity_payload` stanza'ları ve WASafe token'ı (flag kapılı yollar açıkken) | `found` (atlamanın istemci tarafı); sunucu tepkisi `unknown` |
| Neyi kendisi beyan eder | `ClientPayload.UserAgent` (platform, sürüm) ve `DeviceProps` (`platformType`, sürüm) istemcinin seçtiği alanlardır; hiçbir istemci tarafı sır bunları bağlamaz | `found` ([`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) §6.2, [`WA_LINKED_DEVICE_PAIRING.md`](WA_LINKED_DEVICE_PAIRING.md)) |
| Zapo ile eşleştirilmiş bir cihaz hesaba nasıl görünür | primary'nin cihaz listesinde kendi beyan ettiği `companion-props` ile bağlı bir cihaz olarak | `inferred` (primary tarafı eşleştirme kodu ADV-geçerli herhangi bir companion'u kabul eder; zapo ile test edilmedi) |
| Üçüncü taraf protokol istemcilerini adlandıran veya engelleyen bir stok kod yolu var mı | bulunamadı | `found` (yokluk; istemci adı allowlist'i yok, `WA_CLIENT_MOD_DETECTION.md` §2.2) |
| Protokol istemcilerine yönelik sunucu tarafı politika | attestation varlığına, davranışa, hesap kıdemine bağlıdır | `unknown` |

---

## 4. WAEnhancer — Xposed/LSPosed hook modülü

Kaynak: `Protocols/waenhancer-mod/info.md` (data-root yakalaması 2026-08-28, yokluk taramalarıyla 2.26.49.6 ve 2.27.2.2 stok build'lerine karşı yeniden doğrulandı). Hiçbir mod binary'si veya kaynağı analiz edilmedi.

### 4.1 Mekanizma

| Öğe | İfade | Katman |
|------|-----------|------|
| Dağıtım | modül, Xposed tarzı bir framework tarafından `com.whatsapp` sürecine yüklenir; uygulamanın kendi `shared_prefs/`, `databases/`, `files/` dizinlerini okur/yazar | `inferred` (`StanzaLogger` sınıfı `com.wmods.wppenhacer.xposed.features.others.StanzaLogger`'a çözülür, sınıf adı `found`; framework kimliği `inferred`) |
| Çalışma zamanı ad çözümleme | "Unobfuscator" ihtiyaç duyduğu obfuscate edilmiş WhatsApp sınıflarını/metotlarını çalışma zamanında çözer ve handle'ları önbelleğe alır | `found` (cache dosyaları ve anahtarlar), mekanizma `inferred` |
| Cache geçersiz kılma | `wae_version_name`'e bağlıdır, böylece WhatsApp veya mod güncellendiğinde cache yeniden oluşturulur | `found` (anahtarlar) |
| Neden Unobfuscator'a ihtiyaç duyar | stok id'ler her build'de değişir; örn. sender-key rollback bileşeni 2.26.49.6'da `X/Gsl`, 2.27.2.2'de `X/EfQ`, `integrity_payload` önce `X/KfA` sonra `X/N4x`'te, `keystore_attestation` `X/1mY`+`X/2FB` sonra `X/2HN`+`X/1o7`'de dururken literal'ler sabit kalır | `found` (rotasyon stokta gözlemlendi) |
| Dokunulan katman | Java/UI katmanı; native kriptoyu veya chatd Noise transport'unu değiştirmiyor görünür | `inferred` (stok bir APK'dan kanıtlanamaz) |

### 4.2 Cihaz üstü ayak izi (hepsi mod tarafından WhatsApp'ın data dizinine yazılır)

| Yol | İçerik | Katman |
|------|---------|------|
| `shared_prefs/WaGlobal.xml` | mod ayarları: `ghostmode` (çevrimiçi/yazıyor gizle), `need_restart`, `pending_changes`, `ignored_version` | `found` |
| `shared_prefs/UnobfuscatorCache.xml` | çözülmüş sınıf cache'i (`wae_version_name`, `loadExpirationClass`, `version`, `updateTime`) | `found` |
| `shared_prefs/UnobfuscatorCacheStrings.xml` | baktığı WhatsApp string-kaynak id'leri (`mystatus`, `messagedeleted`, `online`, `groups`, `lastseensun%s`, ...) | `found` |
| `databases/com_waenhancer_message_history.db` | anti-revoke deposu: tablolar `MessageHistory`, `hide_seen_messages` | `found` |
| `databases/MessageHistory.db` | aynı tabloların Room destekli varyantı (stok WhatsApp mesaj depolaması için Room kullanmaz) | `found` |
| `files/wae_stanzas.txt` | istemcinin gönderdiği/aldığı stanza'ların `StanzaLogger.logStanza(...)` ile yazılan düz metin log'u; mesaj metaverisi ve içeriği barındırır, burada yeniden üretilmedi | `found` |
| `devtrace_logs/*.jsonl` | 21 JSON-line olayı, hepsi `eventType:"hook_config_loaded"`, payload `{hookCount, packageName}` | `found` (şekil); "hook-framework tanılamaları" `inferred` |
| `shared_prefs/sender_key_bucketing_rollback.xml` (`manual_enabled`, `primcomp_enabled`) | atfedilemez: deneyin stok kodu var (`X/EfQ` consumer, `X/DtA` Business, 2.27.2.2) ama ne dosya adı ne de anahtarlar stokta literal olarak geçer; mod tarafından mı stok tarafından mı yazıldığı kanıtsız | `unknown` (`X/EfQ` bağlantısı `inferred`) |

Stok çapraz kontrolü, 2.27.2.2 consumer ve Business: `wppenhacer`, `waenhancer`, `ghostmode`, `Unobfuscator`, `StanzaLogger`, `hide_seen_messages`, `wae_version_name`, `loadExpirationClass`, `wae_stanzas`, `devtrace_logs`, `hook_config_loaded`, `com_waenhancer`, `MessageHistory.db`, `UnobfuscatorCache` hiçbiri smali, assets, res, manifest, `unknown/` veya çıkarılmış 89 lib'de (research archive) geçmez. Bu rapordaki kendi yeniden kontrolümüz: `wppenhacer` ve `waenhancer` hem consumer hem Business ağaçlarında 0 dosya döndürür (`found`, yokluk). Stok olan ve ilgisiz yakın-kaçan string'ler: `DirectMessageHistoryAggregator`, `FMessageHistorySyncNotification`, `deprecatedMessageHistoryBundle_`, `wae_commerce_merge` (`X/JRB`, bir commerce flag'i).

### 4.3 Neyi değiştirir (özellik bazında, betimleyici)

| Özellik | Davranış değişikliği | Kanıt | Katman |
|---------|--------------------|----------|------|
| Ghost mode | çevrimiçi/yazıyor presence'ını bastırır (ayar `ghostmode`) | pref anahtarı | `found` (ayar), hook hedefi `unknown` |
| Anti-revoke | "herkesten sil"in hâlâ gösterilebilmesi için mesajların yerel kopyasını tutar | `MessageHistory` tabloları | `found` (store), yakalama noktası `unknown` |
| Anti-read-receipt | okundu bilgisi geri tutulan mesajları izler (`hide_seen_messages`) | tablo adı | `found` (store), receipt hook'u `unknown` |
| Stanza görünürlüğü | istemcinin E2E çözme sonrası kendi gönder/al yoluna dokunur ve düz metin stanza'ları bir dosyaya yazar | `StanzaLogger`, `wae_stanzas.txt` | `found` |
| Durum/medya indirme ve diğer özellikler | research archive notu tarafından modülün özellik setinin parçası olarak listelenir | yalnızca research archive açıklaması | `inferred` |

Stanza tap'i zaten çözülmüş istemcinin içinde yer alır. Signal'e veya Noise'a saldırmaz.

### 4.4 Tespite maruz kalma ve WhatsApp tarafı tepkisi

| Soru | Cevap | Katman |
|----------|--------|------|
| Stokta WAEnhancer'ın adıyla tespiti | yok; stokta mod paketi veya dosya literal'i yok | `found` (yokluk) |
| Smali'de hook-framework tespiti (`Xposed`, `de.robv`, `LSPosed`, `Frida`, `Substrate`, `TracerPid`, Magisk/Zygisk) | yok; yalnızca ilgisiz isabetler (`Exposed Dropdown Menu`, `isExposedToListExperiments`, `wam_username_exposed`, `frida` içeren bir TLD regex'i) | `found` (yokluk); bkz. [`WA_CLIENT_MOD_DETECTION.md`](WA_CLIENT_MOD_DETECTION.md) §3 |
| Native taraf tespiti | `libwasafe.so` `WASafeSignalsPrepare` artık 10 kontrol çalıştırır (sistem özellikleri, bir değer blocklist'i, 3 dosya probe'u; isabet kodları `0x564d01`..`0x564d0a`), string'ler çalışma zamanında çözülür ve çözülmemiştir; değişen 63 lib yalnızca mod tanımlayıcıları için arandı | `found` (bağlantı) / `unknown` (neyin probe edildiği) |
| Tetiklenebilecek genel sinyal | `is_whatsapp_plus_user` yalnızca `org.acra.ACRA` classpath'teyse tetiklenir; WAEnhancer'ın bunu içerip içermediği | `unknown` |
| Modülün tetikleyeceği bütünlük yığını | WAFFLE/WASafe token, `keystore_attestation`, `integrity_payload`: sunucu tarafında doğrulanan gerçek-cihaz/gerçek-uygulama kanıtları; bir framework altında çalışan uygulama için geçerli, onun için adlandırılmamış | `found` (kod), ilgililik `inferred` |
| Hook'lanmış bir istemcinin sunucu tarafında ayırt edilebilirliği | statik olarak gözlemlenemez | `unknown` |

---

## 5. FaWhatsApp — GB ailesi repack'i (`com.fawhatsapp`)

Kaynak: `Etc/fawhatsapp-fake-chat-mod.md` (tek bir APK dosyasının statik analizi: apktool 3.0.2 kaynakları, yalnızca tek DEX dosyalarında jadx 1.5.6; çalıştırma yok). APK research archivesunda değildir ve bu rapor için yeniden açılmadı.

### 5.1 Artifact

| Alan | Değer | Katman |
|-------|-------|------|
| Dosya | `WhatsApp_2.26.28.78.apk`, 111,163,232 bayt | `found` |
| SHA-256 | `beae62d87055d4fda171e62b3c10d371263f75bc4ab7c58cfadb57fb962f946d` | `found` |
| Paket | `com.fawhatsapp` (manifest) | `found` |
| Mod tabanı | GBWhatsApp V34.00 + YoWhatsApp (`com.whatsapp.yo.*`, `com.whatsapp.youbasha.*`) + "AboodMods" (`com.AboodMods.*`) + kendi yeniden markalama katmanı (`abu9aleh.*`) | `found` (paket ad alanları ve credits asset'i) |
| Dağıtım | `assets/credits.html` içinde Telegram/YouTube/web hesaplarıyla bir bireysel dağıtıcıya atfedilmiş (yeniden üretilmedi) | `found` |
| Native lib'ler | `libsaleh.so` (268,672 B, arm64, NDK r22b) ve `libabu9aleh.so`, artı armeabi-v7a karşılıkları; strip edilmiş, yalnızca `JNI_OnLoad` export edilir, ~80 `SalehMods` metodu dinamik olarak kaydedilir | `found` |
| Decompile kapsamı | `classes12.dex` (1152 sınıf) okundu; `classes.dex` (3434 sınıf, 8'i decompile edilemedi) yalnızca kısmen arandı; tam-APK decompile bilerek yapılmadı | `found` |

### 5.2 Kompozisyon (bir GB ailesi repack'i nedir)

| Katman | Rol | Katman (tier) |
|-------|------|------|
| Stok kökenli çekirdek (`X.*` obfuscate sınıflar, `com.whatsapp.*`) | resmi uygulamanın değiştirilmiş kopyası; `X.30h` gibi resmi obfuscate çekirdek sınıflar mevcut | `found` |
| Mod kütüphaneleri (`com.whatsapp.yo.*`, `com.AboodMods.*`) | özellik kodu, tercih sarmalayıcısı (`shp`), bir mesaj gönderme girişi (`dep.sendAMsg`, bir `native` metot), UI yardımcıları | `found` |
| Yeniden markalama katmanı (`abu9aleh.*`, `SalehMods`) | markalama artı bir native metot tablosu; bir native metot (`getFakeChat`) 12 DEX dosyasının hiçbirinde Java çağıranına sahip değil | `found` |
| Native metotlar | yükleme sırasında sanallaştırılmış/kaydedilmiş (`classes12Init0`, `JNI_OnLoad`), `Java_*` sembolü yok | `found` (yapı), davranış `unknown` |

Bir repack stok kodun değiştirilmiş bir kopyasını taşıdığı için, yamalanmayan her stok telemetri kodunu da taşır (`inferred`; `com.fawhatsapp` içinde hangi probe'ların hayatta kaldığı kontrol edilmedi, `unknown`).

### 5.3 Analiz edilen özellik: "Fake real-time chat" / "Modify Chat"

Research archive'in belgelediği düzeyde tanımlanır; burada uygulama tarifi verilmez.

| Öğe | İfade | Katman |
|------|-----------|------|
| UI string'leri | "Modify Chat" (3 kaynak adı), "Fake real-time chat", gruplarda kullanılmaması uyarısı ("verilerinizi kaybedebilirsiniz") ve yeni kullanıcılar için çalışmadığı bildirimi | `found` (`strings.xml`) |
| Etkinleştirme anahtarı | bir boolean tercih anahtarı `sammods_rtfc`; sohbet başına bir menü öğesi (anlamı "mesajları ters çevir" olan Arapça etiket) onu açıp kapatır ve activity'yi yeniden oluşturur | `found` |
| Kapsam | yalnızca 1:1 sohbetler; grup JID'leri için menü öğesi atlanır | `found` |
| Yüzey | gerçek compose alanını kullanan, yazma alanının üzerine bindirilmiş bir kapsayıcıda iki ek düğme (gönder / "al") | `found` |
| Mekanizma | iki düğme de aynı native gönderme girişini çağırır; tek fark, çağrıdan önce ayarlanan statik bir boolean flag'dir (`X.30h.isFCE`, obfuscate bir stok çekirdek sınıfı) | `found` (çağrı şekli) |
| Etki | yazılan metin saklanır ve yerel geçmişte karşı taraftan gelen bir mesaj olarak gösterilir | `inferred` (flag yazılır ama okuyucu bulunamadı, §5.5) |
| Ağ katılımı | hiçbir kanıt yok; özellik yalnızca yerel olarak tanımlanır | `inferred` (okunan sınıflarda ağ kodu yokluğu) |
| Ölü benzerler | `SalehMods.getFakeChat(int)` (native, Java çağıranı yok), `com.whatsapp.yo.x.rlf` (bir log görüntüleyici), `abu9aleh.mas.extra.g` içinde alternatif bir `abu_saleh_fake_chat` diyaloğu | `found` |

### 5.4 Tespite maruz kalma ve WhatsApp tarafı tepkisi

| Soru | Cevap | Katman |
|----------|--------|------|
| İmza öz-kontrolü | repack farklı bir sertifikayla imzalanmıştır ve farklı bir paket adına sahiptir; stok kapı (`X/1dT`, 2.27.2.2) kurulu imzayı gömülü bir değere karşı hash'ler ve stokta yalnızca telemetridir | `inferred` (sonuç), kapı `found` |
| Paket/kurulum kaynağı | kurulum kaynağı stokta `com.android.vending` ile karşılaştırılır; sideload edilmiş bir repack farklıdır | `inferred` |
| Adlandırılmış mod allowlist'i (`gbwhatsapp`, `yowhatsapp`, `fmwhatsapp`, `ogwhatsapp`, `fawhatsapp`, `abu9aleh`, `AboodMods`) | stok 2.27.2.2 consumer veya Business'ta yok; `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `sammods_rtfc`, `isFCE` smali, assets, res ve manifest üzerinde 0 dosya döndürür | `found` (yokluk, kendi kontrolümüz) |
| Tek adanmış sezgisel | `Class.forName("org.acra.ACRA")` ile `is_whatsapp_plus_user`; GB/Plus ailesini etiketle adlandırır, mod kimliğini değil bir crash-reporter sınıfını test eder; `com.fawhatsapp`'ın `org.acra` paketleyip paketlemediği bilinmiyor | `found` (probe) / `unknown` (isabet) |
| Yalnızca yerel özellikler (sohbet düzenleme) | belgelenmiş wire ayak izi yok; yerel olarak sahte üretilmiş bir kayda tepki veren stok kod incelenmedi | `unknown` |
| Ban ilgisi | sunucu kararı, istemcide opak (`WfacBanActivity` yalnızca sunucu değerlerini işler) | `found`; sunucu politikası `unknown` |

### 5.5 Kaynak analizinde çözülmemiş olanlar

| Açık öğe | Neden |
|-----------|-----|
| Yön flag'ini kimin okuduğu ve saklanan satırın nasıl oluşturulduğu | sahip sınıf jadx'in başarısız olduğu 8 sınıftan biri; smali veya native analiz gerekir |
| Overlay'in kurulum metodunu kimin çağırdığı | tam DEX'ler arası referans araması gerekir |
| Native `sendAMsg` karşılığının flag'i kendisinin mi ayarladığı yoksa stok pipeline'a mı ilettiği | native lib'ler disassemble edilmedi (o oturumda Ghidra bağlı değildi) |

---

## 6. Onları gözlemleyen veya yok sayan WhatsApp tarafı kod (2.27.2.2)

Etiketlenmedikçe id'ler 2.27.2.2'dir. Hepsi istemcide telemetri/tanılamadır; çalışmayı reddeden bir dal bulunmadı (`WA_CLIENT_MOD_DETECTION.md` §1).

| Mekanizma | Consumer (2.27.2.2) | Business (2.27.2.2) | zapo'yu gözlemler mi? | WAEnhancer'ı gözlemler mi? | FaWhatsApp'ı gözlemler mi? |
|-----------|---------------------|----------------------|----------------|-----------------------|-----------------------|
| `is_whatsapp_plus_user` probe'u (`Class.forName("org.acra.ACRA")`) | `X/OXo` (`wam_daily`), `X/Nc7` (contact-us `nw-wap `), `X/18P` (debug report `NW-WAP-1 `); 2.26.41.6 id'leri `Cdt`, `C1Z`, `C10V` | `org.acra.ACRA` `X/180`, `X/WKG`, `X/G06` içinde (kendi kontrolümüz; dosya başına rol çözülmedi) | hayır | yalnızca `org.acra` classpath'teyse (`unknown`) | yalnızca paketlenmişse (`unknown`) |
| İmza öz-kontrol kapısı | `X/1dT` `A00(Context)J` (sürüm penceresi artı imzalama sertifikasının SHA-1'i), çağıranlar `X/1bL`, `X/OhJ`, `X/Of3`, `QplUploadScheduler$QPLUploadWorker`; 2.26.41.6 `AbstractC38241gg` | yeniden çözülmedi | hayır | hayır (stok imza) | muhtemelen (yeniden imzalı), `inferred`; hiçbir kapı dalı davranışı değiştirmez |
| Kurulum kaynağı (`com.android.vending`) | 2.26.41.6'da `CHH`; yeniden çözülmedi | | hayır | hayır | muhtemelen (sideload), `inferred` |
| Root / emülatör / özel ROM flag'leri | `X/00P` (`A0H` root, `A0E` emülatör, `A0D` özel ROM, `A0F` test otomasyonu) | | hayır | dolaylı olarak (rootlu cihaz tipik bir host'tur), `inferred` | dolaylı olarak, `inferred` |
| `libwasafe.so` `WASafeSignalsPrepare` VM/emülatör probe'u | 21,608 B build; token alanı hangi kontrolün tetiklendiğini taşır | aynı lib ailesi | hayır (hiçbir lib çalışmaz) | evet, süreçte bir stok lib olarak; probe'lar çözülmemiş | evet, lib değiştirilmeden paketlenmişse (`unknown`) |
| Keystore attestation / `integrity_payload` | `integrity_payload` `JniBridge`, `X/N4x` içinde; `keystore_attestation` `X/2HN`, `X/1o7` içinde | `JniBridge`, `X/FV6`; `X/2GE`, `X/1nR` | çalıştırılmaz; atlama sunucuya görünür | stok olarak çalışır | çalışır; farklı bir imzalama kimliği attestation'ı etkileyebilir (`unknown`) |
| Hook-framework veya mod paketi string'leri | yok | yok | yok | yok | yok |
| WFAC ban UI | `WfacBanActivity` (`smali_classes10`), `X/Hy9` yardımcısı, üç `ban_violation_*` extra'sı | aynı şekil | yalnızca sunucu değerlerini işler | aynı | aynı |

Bu tabloda görülen sınıf-id rotasyonu (`X/Gsl` -> `X/EfQ`, `X/KfA` -> `X/N4x`, `X/1mY`+`X/2FB` -> `X/2HN`+`X/1o7`, `Cdt`/`X/OXo`) ad tabanlı hook'ların neden bir çözümleyiciye ihtiyaç duyduğunun (WAEnhancer) ve repack'lerin neden her taban sürüm için yeniden derlenmesi gerektiğinin nedenidir (`inferred`).

---

## 7. Temel ayrımlar

| Karıştırmayın | Olgu |
|----------------|------|
| Protokol istemcisi (zapo, Baileys) ve mod (WAEnhancer) ve repack (FaWhatsApp) | farklı katman değiştirilir: stok uygulamanın hiçbiri / ona hook'lanır / değiştirilmiş bir kopyası; stok tarafı gözlemlenebilir küme buna göre değişir (§6) |
| `is_whatsapp_plus_user` ve mod allowlist'i | bir crash-reporter kütüphanesi için tek reflektif sınıf probe'u; mod paket adları listesi yok |
| Bir hook modülünün stanza loglaması ve E2E'yi kırma | modül, istemci çözdükten sonra stanza'ları okur; kriptografiye saldırılmaz |
| zapo'nun protokol açıklaması ve WhatsApp kanıtı | zapo dokümanları bir üçüncü tarafın anlatımıdır; burada yalnızca sabit varlığı kontrol edildi |
| Bir repack'in tespit edilmemesi ve bir repack'in görünmez olması | stok kod hiçbir modu adlandırmaz; telemetri (imza, kurulum kaynağı, ACRA, WASafe) hâlâ mevcuttur ve sunucu kullanımı `unknown`'dır |
| Yalnızca yerel özellikler (sohbet düzenleme, ghost mode depoları) ve wire davranışı | belgelenmiş fake-chat özelliğinin ağ kanıtı yok; ghost mode neyin gönderildiğini (presence) değiştirir, dolayısıyla prensipte protokol düzeyinde gözlemlenebilir (`inferred`) |
| "Bulunamadı" | satırda adı geçen build'de (2.27.2.2 consumer ve Business) yok demektir, sunucu hakkında bir ifade değildir |

---

## 8. Akış: stok kod artifact başına ne görür

```
[zapo-js process]        no stock code ──► WebSocket/TCP ──► Noise ──► stanzas
        │                                                          (self-declared UserAgent / DeviceProps,
        │                                                           no attestation stanzas)
        ▼
[WhatsApp server]  policy on protocol clients: unknown

[com.whatsapp + Xposed module]
   hooks ──► stock Java layer runs (presence, revoke, receipt, stanza tap)
   stock probes run unchanged ──► wam_daily / contact-us / debug text / WASafe token
        │   (org.acra present? unknown;  hook strings: none;  libwasafe checks: undecoded)
        ▼
[WhatsApp server]  server-side use of telemetry: unknown

[com.fawhatsapp repack]
   modified stock core + mod layers + libsaleh/libabu9aleh
   signature / package / install source differ ──► same telemetry paths, if unpatched (unknown)
   local-only features ──► no wire footprint documented
        ▼
[WhatsApp server]  ban decision (if any) arrives as ban_violation_* extras; WfacBanActivity displays it
```

---

## 9. Notlar / sınırlar

Kapsam ve yöntem:

- Yalnızca statik analiz. Hiçbir trafik gözlemlenmedi, hiçbir mod çalıştırılmadı, hiçbir şey `tested` değildir.
- zapo kodu ile değil dokümantasyonla; WAEnhancer modun kodu ile değil cihaz üstü artifact'lar ve stok build yokluk taramalarıyla; FaWhatsApp research archive'de bulunmayan tek bir APK'nın tek bir önceki analiziyle kanıtlanmıştır.
- Research archive'in FaWhatsApp notu, yerel sohbet düzenleme özelliğinin başka bir istemcide yeniden üretilmesi için bir how-to ile biter. Bu kısım bilerek taşınmadı; bu rapor betimleyici kalır.
- Yokluk sonuçları 2.27.2.2 consumer ve Business apktool ağaçlarının smali, assets, res ve manifest'i üzerindedir (kendi kontrolümüz: mod paketi ve özellik literal'leri; research archive: daha geniş tanımlayıcı listesi artı çıkarılmış 89 lib). Bir string'in yokluğu bir kontrolün yokluğunu kanıtlamaz, özellikle `libwasafe.so` string'leri çalışma zamanında çözmeye başladıktan sonra.
- Bu geçişte yeniden doğrulandı: `fawhatsapp`, `abu9aleh`, `AboodMods`, `yowhatsapp`, `youbasha`, `gbwhatsapp`, `wppenhacer`, `waenhancer`, `sammods_rtfc`, `isFCE` yokluğu; `org.acra.ACRA` (her build'de 3 dosya), `is_whatsapp_plus_user` (her build'de 1 dosya), `Noise_XX_25519_AESGCM_SHA256` (her build'de 1 dosya) varlığı. Geri kalan her şey belirtilen sürümüyle research archive'den alınmıştır.

Bilinmeyenler ve doğrulanmamış öğeler:

| # | Öğe | Neden |
|---|------|-----|
| 1 | Doküman anlık görüntüsünün (2026-08-28) hangi upstream `zapo-js` sürümünü tanımladığı ve nasıl davrandığı | yalnızca dokümanlar; kod veya çalışma zamanı yok |
| 2 | Zapo ile eşleştirilmiş bir oturumun sunucu tarafından diğer companion'lardan farklı ele alınıp alınmadığı | statik olarak gözlemlenemez; test edilmedi |
| 3 | zapo store, API ve migrasyon iddiaları | bir kütüphaneyi tanımlar, WhatsApp'ı değil |
| 4 | zapo dokümanlarındaki app-state kanalı iddialarının 2.27.2.2'ye karşı durumu | research archive geçişinde yeniden kontrol edilmedi |
| 5 | Medya anahtar çizelgesi ve HMAC'in zapo'nun tanımına karşı durumu | yalnızca primitive'ler mevcut |
| 6 | Sekiz gönderme-taksonomisi proto mesajının 2.27.2.2'de değişip değişmediği | diff girdileri incelenmedi |
| 7 | WAEnhancer sürümü, hook hedefleri ve kendi anti-tespit davranışı | mod kaynağı/binary'si analiz edilmedi |
| 8 | WAEnhancer'ın veya herhangi bir GB ailesi build'in `org.acra.ACRA` paketleyip paketlemediği (tek sezgisel tetiklenir miydi) | canlı mod build'i kontrol edilmedi |
| 9 | `sender_key_bucketing_rollback.xml`'in mod tarafından mı stok tarafından mı yazıldığı | dosya ve anahtar adları stokta literal değil |
| 10 | 10 `libwasafe.so` kontrolünün ve 39 şifreli string'in neyi probe ettiği | düz metinler kurtarılmadı |
| 11 | Değişen 63 lib'deki native taraf hook/mod tespiti | yalnızca tanımlayıcılar arandı |
| 12 | `com.fawhatsapp` içinde hangi stok probe'ların hayatta kaldığı ve imzasının veya kurulum kaynağının herhangi bir sunucu kararını değiştirip değiştirmediği | APK yeniden açılmadı; sunucu tarafı gözlemlenemez |
| 13 | FaWhatsApp yön flag'inin okuyucusu ve native `sendAMsg` davranışı | sahip sınıf decompile edilemedi; native lib'ler disassemble edilmedi |
| 14 | Stok kodun yerel olarak sahte üretilmiş bir mesaj kaydına tepki verip vermediği | incelenmedi |
| 15 | `is_whatsapp_plus_user`, imza uyumsuzluğu, kurulum kaynağı, root ve WASafe durumunun ban veya güven girdileri olarak sunucu tarafı kullanımı | sunucu tarafı |
| 16 | WAM id'leri 6251 / 10255 ve 2.27.2.2'deki kurulum-kaynağı tutucusu | yeniden çözülmedi |
| 17 | Üç `org.acra.ACRA` dosyasının (`X/180`, `X/WKG`, `X/G06`) Business build rolleri | varlık kontrol edildi, roller çözülmedi |
| 18 | FaWhatsApp'ın stok kökenli çekirdeğinin belirli bir stok build'e karşılık gelip gelmediği | sürüm işareti yalnızca bir dosya adı |
