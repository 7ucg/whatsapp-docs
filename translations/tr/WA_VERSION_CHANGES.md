<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# WhatsApp Sürümden Sürüme Değişiklikler — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android uygulamasının (tüketici `com.whatsapp`, Business `com.whatsapp.w4b`) 2.26.41.6'dan 2.26.45.10 üzerinden 2.27.2.2'ye build başına değişiklik günlüğü, yeni ve kaldırılan paketler, özellik kümeleri, proto farkları, GraphQL/MEX `doc_id` değişiklikleri, native-lib kümesi değişiklikleri, build/imzalama/kanal bilgileri, geçersiz kılınan iddialar, sınırlar

---

## 1. Genel bakış

Bu rapor, analiz edilen build'ler arasında **uygulamada** neyin değiştiğini kaydeder. Bu reponun günlüğü (`CHANGELOG.md`) değildir. Etiketlenmedikçe her satır `found`'dur; eski kanıtlar kendi sürüm etiketini taşır. Tüm analiz statiktir; hiçbir şey canlı bir sunucuya karşı `tested` değildir.

| Build | Paket | versionCode | Bu günlükteki rolü | Kanıt tabanı |
|---|---|---:|---|---|
| 2.26.38.10 | tüketici | `unknown` | 41.6'nın öncülü (APK diskte yok) | yalnızca commit edilmiş 38.10 proto/MEX kanıtı |
| **2.26.41.6** | tüketici | `unknown` (kaydedilmemiş) | bu raporun başlangıç noktası; diskteki 2.26.36.1 ile karşılaştırıldı | apktool/smali ağacı, research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | tüketici | `unknown` (kaydedilmemiş) | ikinci adım | apktool ağacı + hayatta kalan 41.6 smali ağacı |
| 2.26.45.7 | Business | `unknown` (kaydedilmemiş) | 45.10'un Business eşi | apktool ağacı |
| 2.26.47.6 | tüketici | `unknown` (kaydedilmemiş) | köprü (yalnızca MEX, proto, lib'ler) | `client_persist_ids`, superpack dizini |
| 2.26.48.10 | tüketici | 264801000 | köprü | Play beta bundle `.apks` |
| 2.26.49.6 | tüketici | 264900606 | 2.27.2.2'nin önceki başlangıç noktası | Play beta bundle `.apks` |
| 2.26.49.5 | Business | `unknown` (kaydedilmemiş) | 49.6'nın Business eşi | proto + `mex` asset |
| **2.27.2.2** | tüketici + Business | 270200200 (ikisi de) | mevcut hedef | apktool ağaçları; iki `apktool.yml`'de de `minSdkVersion` 23, `targetSdkVersion` 37 (burada kontrol edildi) |

2.26.42.x ile 2.26.44.x ve 2.26.46.x build'leri hiç analiz edilmedi; 41.6'dan 45.10'a ve 45.10'dan 47.6'ya olan atlamaların her biri görülmemiş sürümleri kapsar (`found`, research archive diff notları), dolayısıyla oradaki rotasyon sayıları tek sürümlük bir artışın vereceğinden büyüktür.

### 1.1 Build başına metrikler

| Metrik | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `com.whatsapp.*` paket dizinleri | `unknown` | 1847 | 1945 | n/a | n/a | n/a | diff alınmadı |
| Proto mesaj sınıfları | 1052 | 1061 | 1089 | 849 (artefakt) | 969 (artefakt) | 1087 | 1102 |
| Çıkarılan proto enum'ları | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| `mex` işlemleri | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| `www` işlemleri | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| `facebook-schema` işlemleri | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| `wamo` işlemleri | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| `whatsapp-schema` işlemleri (+3 `_copied` Bloks) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Gönderilen native lib'ler | `unknown` | 81 | 84 | 85 (47.5 paketi) | `unknown` | 84 | 89 |
| WAM günlük sayısal slotlar | n/a | 218 | 318 | n/a | n/a | n/a | diff alınmadı |

- 47.6 ve 48.10'daki proto sayıları, o dönemki jadx hattının decompile boşluğu artefaktlarıdır; gerçek kaldırma veya ekleme değildir, farkları bunlar üzerinden zincirlemeyin (`found`, research archive `NOTE.md`). 49.6 ve 2.27.2.2 smali tabanlı çıkarımlardır (`protoc` OK); bu yüzden 45.10'dan 49.6'ya 1089'dan 1087'ye adım iki yöntemi karşılaştırır ve gürültü olarak `inferred`'dir.
- 47.5'te 85 olan native-lib sayısının 49.6'da 84 olması research archive'de kalem kalem çıkarılmamıştır (U19).
- 2.27.2.2 Business: 971 proto mesajı, 256 enum (Business 49.5: 959 mesaj).

### 1.2 Değişmeyenler

| Alan | Build aralığı | Sonuç | Katman |
|---|---|---|---|
| Binary-node codec etiket tablosu ve sözlüğü | 41.6'dan 45.10'a | bayt bayt aynı; yalnızca sınıf adları kaydı | `found` |
| Superpack konteyneri (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`, header sürümü 129) | 41.6'dan 45.10'a | aynı düzen; kayıt sayısının 81'den 84'e çıkması yalnızca lib kümesi değişikliğinden gelir | `found` |
| Mesaj-stanza-uzantısı kelime dağarcığı | 41.6'dan 45.10'a | çözülmemiş tek bir string (U9) dışında değişmedi | `found` |
| APK imzalama soyu | 48.10'dan 2.27.2.2'ye | aynı sertifika özetleri, aynı Google source stamp (bölüm 6) | `found` |
| Örnekleme ile kontrol edilen mesaj türleri (`requestLocationMessage`, `eventInviteMessage`, newsletter yönetici türleri, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6'dan 45.10'a | değişmedi | `found` |
| `wamo` işlem kümesi | 38.10'dan 2.27.2.2'ye | her build'de 22 işlem; yalnızca `doc_id` rotasyonları | `found` |

---

## 2. 2.26.38.10'dan 2.26.41.6'ya (başlangıç build'i)

Diskteki diff başlangıcı 2.26.36.1'di; 38.10 atfı, commit edilmiş 38.10 kanıtından `inferred`'dir (U3). Kaynak: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Başlık sayıları (36.1'den 41.6'ya, `found`)

| Kalem | Değer |
|---|---|
| Yeni `com.whatsapp.*` smali paket dizinleri | 206 |
| Manifest activity'leri | 813'ten 861'e (+84 yeni ad, 36 kaldırılan; yaklaşık 35 kaldırma ayarlar paketi yeniden yapılandırmasıdır, silme değildir) |
| Manifest diğer | +1 provider, +1 receiver, +3 service (biri taşındı), +3 `uses-permission`, +1 tanımlı `<permission>`, +2 `<meta-data>` |
| Yeni / kaldırılan `strings.xml` anahtarları | 2015 / 582 |
| Yeni `assets/` girdileri | 2 (`vmvnc`, `api_key.txt`; anahtar dosyası okunmadı) |
| AB-prop boolean geçit bankası `u1` | 564'ten 575'e (+11); `u2` 20744'ten 20785'e; `u4` 69'dan 72'ye; `u6` 34'ten 35'e (geçit adları `unknown`, yalnızca sayısal id'ler) |

### 2.2 Yeni özellik kümeleri

| Küme | Paketler / yüzey | Wire ve erişilebilirlik | Katman |
|---|---|---|---|
| Hatch / Muse agent + agent-browser VM | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; Noise-gateway taşıyıcısı, AMD SEV-SNP attestation, `hatch-api.meta.ai` kontrol düzlemi, noVNC akışı | ayrı, attested taşıma; üçüncü taraf istemci erişemez; framework 41.6'dan öncedir (38.10 kanıtında mevcut), taşıma altyapısı burada yenidir | `found` (paketler, manifest), `inferred` (köken build) |
| Kullanıcı adları | `infra.usernames`, `.revocation` | `w:mex` işlemleri: uygunluk, öneri, iptal | `found` |
| Parola / passkey / 2SV / güvenilir-cihaz yenilemesi | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | değişmemiş wire üzerinde UI yeniden yapılandırması (parola = OPAQUE, passkey = FIDO2); OAuth bağlama = WhatsApp'ın ortaklar için IdP olması | `found` (UI), `inferred` (wire değişmedi) |
| Meta Saves | `metasaves.*` | düz MEX değil, WAFFLE köprüsü üzerinden FOA persisted query'ler | `found` |
| Bağlantı istekleri | `connectionrequests.*` | FOA köprüsü üzerinden bağlanma isteği | `found` |
| 3P interop grupları | `interopui.migration`; 7 interop MEX işlemi | `@interop` JID'leri; wire yüzeyi 2.26.26.4 anlık görüntüsünden değişmedi | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (alan 122) 13 alana büyüdü, yeni `status` (13); 16 `www` etkinlik işlemi | `found` |
| Kanal geçişi + zamanlama | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; zamanlanmış mesaj stanza'sı | `found` |
| Limit Sharing (Gelişmiş Sohbet Gizliliği v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (research archive derin notu, yeniden kontrol edilmedi) | `found` (research archive'e göre) |
| Labyrinth yedekleme | `labyrinth`, `labyrinth.sync` | 4 `www` Labyrinth işlemi; crypto native (`labyrinth_wa_jni`) | `found`; köken 38.10'da veya öncesinde `inferred` |
| Codec avatar aramaları | `calling.codecavatar` | `extension` arama eylemlerini 79/81 yeniden kullanır; donanıma bağlı | `found` (paket), `inferred` (mekanizma) |
| Brezilya Pix | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` randevu rezervasyonudur | `found` |
| Amazon Device Messaging push | `infra.push.adm`; receiver `AdmMessageReceiver`; izin `com.amazon.device.messaging.permission.RECEIVE` | yalnızca push taşıması | `found` |
| Canlı dikte / transkripsiyon | `conversation.composer.livedictation.*`, `speechrecognition` | cihaz üstü ML | `found` |
| Öncelikli gelen kutusu, kişiler merkezi, hesap değiştirici | `priorityinbox`, `contactshub`, `switcher.binding` | istemci-yerel | `found` (paketler), `inferred` (kapsam) |
| Ses çıkartmaları, eğlenceli çıkartmalar | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 zaten 38.10'da vardı, 41.6 eklemesi değil | `found` |
| Meta AI editör / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | sunucu GenAI | `found` (paketler) |
| Çeşitli | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (Meta promosyon uygunluğu, WAEnhancer modu değil), `aura.*`, `orbit` companion, kayıtta reCAPTCHA, `FamilyAppsCredentialsProvider` | karışık | `found` |

### 2.3 Proto farkları (38.10'dan 41.6'ya)

Toplam (`found`): mesajlar 1052'den 1061'e (+9), alanlar 4864'ten 4917'ye (+53); 965 mesaj eşleşti, 0 alan kaldırma. Taraf başına ekleme/kaldırma listeleri, çakışan küçük yardımcı türlerin obfuscation karışıklığıdır.

| Host | Yeni alan(lar) | Katman |
|---|---|---|
| `Message` (üst düzey) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (alan), `inferred` (host ve tür adları) |
| CTWA plugin metadata | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (ad kurtarılamadı) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| `SyncActionValue` benzeri | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (alan), `inferred` (host) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| `EventInviteMessage` benzeri | **13** `status` (enum) | `found` (alan), `inferred` (host) |
| Video metadata | **33** `dashManifestUrl` | `found` (alan), `inferred` (host) |
| Diğerleri | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), gradient-boost ağaç alanları 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (alan), `inferred` (host) |

`fileSize` ve `thumbnail`, sohbet medya alanları değil Meta AI agent-bağlam alanlarıdır (research archive derin notu).

### 2.4 `doc_id` değişiklikleri (38.10'dan 41.6'ya)

| Katalog | Sayı | Eklenen | Kaldırılan (belirsiz olarak tutuldu) | Rotasyon |
|---|---|---|---|---|
| `mex` | 225'ten 227'ye | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213'ten 220'ye | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 Labyrinth işlemi (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | yok | yok | 2 / 1 / 3 |

### 2.5 41.6'daki native lib'ler ve imzalama

Superpack dizininde 81 lib (`found`, statik dizin). Bu build için research archive'de imzalama veya kanal kanıtı kaydedilmemiştir (U1).

---

## 3. 2.26.41.6'dan 2.26.45.10'a (Business eşi 2.26.45.7)

Kaynak: research archive `Etc/whats-new-2.26.45.10/`. 41.6 tarafı, orijinal APK'sı kaybolduğu için hayatta kalan smali ağacından yeniden oluşturuldu (U4).

### 3.1 Paket farkı

| Kalem | Değer |
|---|---|
| `com.whatsapp.*` paket dizinleri | 1847'den 1945'e (14 dex shard'ına karşı 13) |
| Yeni / kaldırılan | 142 / 44 (net +98), `found` (dizin varlığı) |
| Kaldırıldı ama silinmedi | örnekleme ile kontrol edilen 4'ten en az 3'ü: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (`dcpiap/iap/consumer` akışına yeniden adlandırıldı), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` ortak obfuscate edilmiş havuzda R8 ile birleştirilmiş sınıflar olarak yaşıyor (`found`, string literal'in hayatta kalması) |
| Kaldırıldı, iki yönde de kanıt yok | 44'ten yaklaşık 39'u (U6) |
| Olası yeniden yapılandırmalar | `hatch/computer`'ın yerini `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions` aldı; `ml` ve `ml/v2/scheduler` yeni `ml/neural`'a (`inferred`) |
| Kaldırıldı, durum bilinmiyor | `infra/push/adm` (ADM push), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 Yeni özellik kümeleri

| # | Küme | Paketler | Somut yüzey | Katman |
|---|---|---|---|---|
| 1 | Hatch/Muse ürün katmanı | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | connector başına izin ver/geri al modeli; veri dışa aktarma, sıfırlama, hafıza içe aktarma; IAP faturalamalı kademeli ücretli planlar; ekran görüntülü browser-task geçmişi; `IdeaExecuteRequestWire` içeren fikir kartları | `found` |
| 1a | CVM PIN | `hatch/cvm`, `hatch/cvm/pin`, yeni `libvesta_client_jni.so` | PIN, CVM cihaz-kimliği kurtarma ve SEV-SNP chip seçimi (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`) için `hatch-api.meta.ai/hatch/vesta-auth/*`'a giden bir OPAQUE PAKE'nin (+ post-quantum sarmalama) parolasıdır; düz HTTPS, attested Noise kanalı değil; **kart kasası değildir** (kart, PAN veya faturalama alanı yok) | `found` |
| 2 | Telefon numarası paylaşım kitleleri | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); listeler `allow_list`, `contact_exclude_list`, `deny_list`, `none`; `dhash` önbellek anahtarı | `found` |
| 3 | Org hesapları | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); referrer ile davet token'ı | `found` |
| 4 | Uygulama içi satın alma / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 yeni `whatsapp-schema` işlemi (`IAC*`, `DCP*`); `com.facebook.payments.dcp.xapp` ile sarmalanmış Google Play Billing; istek alanları yalnızca `DCPFulfillIAPTransactionsMutation` için izlendi | `found` |
| 5 | Private Search UI | `privateai/privatesearch`, `searchui/search/psisearch` | bot-sohbet thread türü `PRIVATE_SEARCH`; sorgu sıradan bir giden bot mesajı olarak gönderilir (`WA_META_AI.md` ile aynı mekanizma); PSI/TEE hesaplaması native kalır (`libpsi.so`) | `found` |
| 6 | Sohbet başına tema gönderimi | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | duvar kağıdı genel upload koordinatörü üzerinden E2EE medya olarak yüklenir; yeni proto mesajı veya MEX işlemi yok | `found` (gönderim), host alanı `unknown` (U11) |
| 7 | Topluluk katılım onayı | `community/product/joinapproval` | topluluklar grup JID'si ile adreslenir; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; yeni `JoinMembershipForm` (gönderme tarafı `inferred`) | `found` / `inferred` |
| 8 | Ban itirazı yenilemesi | `userban/data`, `userban/signals` | `ban_appeal` token gönderiminden önce Play Integrity ön ısıtması (`BanAppealPlayIntegrityPrewarmer`) | `found` |
| 9 | Anket düzenleme UI'ı | `polls/ui/edit` | yeni proto alanı yok; seçenek eklemenin `pollAddOptionMessage` (121) üzerinden gittiği `inferred`; yeniden adlandırma/kaldırma yolu `unknown` (U12) | `found` (UI) |
| 10 | Newsletter yıldız sayısı | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, iş başına en fazla 100 mesaj id'si, WorkManager ile zamanlanmış) | `found` |
| 11 | Bot mesajı PKI | `bot/infra/message/signature` | `FetchBotPKICRL` (alan `crl_name`, `nextUpdate` ve backoff'lu CRL önbelleği); işlem 41.6 kataloğunda zaten vardı (rotasyon), yalnızca istemci paketi yenidir | `found` |
| 12 | Meta Pay cüzdan UI'ı | `payments/mpwwallet` | `WaWallet*` işlemleri için istemci UI'ı; sınıftan işlem adı yakalanmadı | `found` (UI) |
| 13 | Genç ebeveyn sponsor onayı | `vpc/sponsor` | onayla, reddet, inceleyemiyor fragment'leri; reddetme hesap silme geri sayımı başlatır (`account_deletion_time_ms`); "VPC" açılımı `inferred`; ağ yolu izlenmedi | `found` (UI) |
| 14 | Birleştirilmiş spam-rapor RPC'leri | `reportinfra` | `SpamReportRepo` ve yüzey başına bir RPC (bireysel, grup, kanal-durum, etkinlik, newsletter, durum); gönderim yolu literal'i `unknown` | `found` |
| 15 | İstemci-yerel | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | OTP onay sayfası, çift kamera yakalama, paralel transfer şifre çözme, WAFFLE SSO yaşam döngüsü | `found` (okuma), işlem yakalanmayan yerde erişilebilirlik `unknown` |

Yetim taraması: 142 yeni paketten 105'i ilk kümelemede adlandırılmadı; dördü kayda değerdi (satır 11-14), yaklaşık 100'ü UI/altyapıdır (`found` adlar, `inferred` rol).

### 3.3 Asset'ler ve Business

| Kalem | Sonuç |
|---|---|
| `assets/vmvnc/` | WebView içinde noVNC istemcisi; native kod soketin sahibidir (Tigon, `Authorization: Bearer <jwt>`) ve RFB'yi `AndroidVncBridge` JS nesnesi üzerinden aktarır (`found`); mekanizma ayrıntısı ekler, erişilebilirlik değil |
| `assets/versioning/phoenix-features.json` | bir kural motorunun şeması/DSL'i (`pass`, `choice`, `send_fds_iq`, `open_bloks_screen_graphql` gibi `resource` id'leri), bayrak tablosu değil (`found`) |
| `npci_otp_rules.json` | Hindistan UPI OTP regex kuralları (`found`) |
| Business 2.26.45.7 ile tüketici 45.10 | 4281'e karşı 3710 smali paket yolu; 45 yalnızca-Business `com/whatsapp/*` kökü (away/greeting/quick-reply, etiket düzenleme, agent auth, reklam oluşturma, Cloud-API coexistence, metabilling); React Native + Fresco yığını (88 `com/facebook/react` dizini, tüketicide 0); 215 yalnızca-Business `facebook-schema` işlemi; özdeş `mex` ve `wamo` katalogları; 5 yalnızca-Business lib (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); Business proto'su bu build'de diff'lenmedi (U22) |

### 3.4 Proto (41.6'dan 45.10'a)

| Metrik | 41.6 | 45.10 |
|---|---:|---:|
| Mesajlar | 1061 | 1089 (+28) |
| Alanlar | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Ayrıştırma hataları | 0 | 0 |

- Referanslar normalize edildikten sonra yapısal olarak kararlı mesajlar arasında alan eklenmedi veya kaldırılmadı (`found`); büyüme gerçektir ama adlandırılmış türlere atfedilemez (U7).
- Çözülen tek ekleme: `peerDataOperationRequestMessage` üzerinde **13** `recentConversationsOnDemandRequest` (host `DKo`, yeni iç içe sınıf `L8f`), yalnızca birincil cihaz, varsayılan olarak kapalı bir AB prop ile geçitli (`found`). Çıkarıcı `L8f`'yi yanlışlıkla `BwaInfo` olarak etiketlemişti.
- Çözülmemiş yumuşak sinyaller (`inferred`): `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` adları ve `AudienceType` enum'u 45.10 haritalarında yok; eşleştirici gürültü tabanı içinde (U7).
- `FMessageStopGeneration` hata string'i `promptMessageKey` 45.10'da yok (`found`); en iyi açıklama `inferred`: stop-generation GraphQL'e taşındı (yeni obfuscate edilmemiş `com/meta/metaai/stopgeneration/` içinde `MetaAIStopGenerationMutation`) (U10).

### 3.5 `doc_id` değişiklikleri (41.6'dan 45.10'a, dört sürüm)

| Katalog | Sayı | Eklenen | Kaldırılan | Rotasyon |
|---|---|---|---|---|
| `mex` | 227'den 242'ye | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (%42) |
| `www` | 220'den 244'e | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 cüzdan (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (GenAI Imagine video: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15'ten 17'ye | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52'den 57'ye | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

Rotasyon payı dört sürümlük aralıkla açıklanır (`inferred`). Yeni işlemlerin işlev okumaları, bölüm 3.2'de izlenmedikçe `inferred`'dir.

### 3.6 Native lib'ler ve telemetri

| Kalem | Değer | Katman |
|---|---|---|
| Lib kümesi | 81'den 84'e; eklenenler `librust.so` (5,178,480 B), `libsigmux.so` (10,008 B), `libvesta_client_jni.so` (15,888 B); hiçbiri kaldırılmadı | `found` (statik dizin) |
| İçerik | 81 ortak lib'in 80'inin içerik hash'i yeni; hiçbiri bayt bayt aynı değil | `found` |
| Boyut değişimleri (dizinin bildirdiği) | `libwhatsapp.so` 13,921,640'tan 8,588,696 B'a; `libwhatsappmerged.so` 8,467,304'ten 6,987,832 B'a; `libar-bundle5.so` -2.0 MB; `libctsmarttrim-frame-based-native.so` 1,906,360'tan 263,896 B'a; `libexecutorch.so` +430 KB | `inferred` (dizin boyutları `libwhatsapp.so` için device-oracle boyutlarıyla uyuşmuyor) |
| WAM günlük | 218'den 318 sayısal slota (+100 id, 0 kaldırıldı); olay kimliği (id 1158) değişmedi; 96 yeni id (269-364) keystore / kimlik-bilgisi-geçişi sayaçları olarak okunuyor, id-ad eşleştirmesi belirsiz | `found` (sayı), `inferred` (`sg_*` bloğu) (U8) |
| Stanza kelime dağarcığı | `deprecated_lid_session` artık kelimesi kelimesine bulunmuyor | `unknown` (U9) |

---

## 4. 2.26.45.10'dan 2.26.49.6'ya (köprü build'leri)

Bu build'ler için yalnızca MEX katalogları, proto sayıları ve superpack dizini diff'lendi; research archive'de paket, manifest veya özellik taraması yok (U5).

### 4.1 Atlama başına `doc_id` farkları

| Atlama | `mex` | `www` | Diğer | Kayda değer eklemeler (`found`) |
|---|---|---|---|---|
| 45.10'dan 47.6'ya | 242'den 247'ye (+5, 7 rot) | 244'ten 256'ya (+13, -1, 7 rot) | `facebook-schema` 17'den 16'ya | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; kaldırılan `OrgMemberSearch` |
| 47.6'dan 48.10'a | 247'den 249'a (+3, -1, 4 rot) | 256'dan 275'e (+19, 11 rot) | `facebook-schema` 16'dan 17'ye | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (genç onayı); 10 `Caravan*` işlemi (planlar, ödeme, kurulum bilgisi); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; kaldırılan `GetSuggestedContacts` |
| 48.10'dan 49.6'ya | 249'dan 252'ye (+3, 2 rot) | 275'ten 278'e (+3, 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (yaş mezuniyeti, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; rotasyonlar Caravan planlarında ve Events'te yoğunlaşıyor |

### 4.2 Diğer bilgiler

| Kalem | Sonuç | Katman |
|---|---|---|
| 47.x'te superpack | 85 lib'lik cihazda açılmış paket (paket işareti `2.26.47.5:arm64-v8a`), bayt-bayt çıkarımı test etmek için kullanıldı | `found` |
| 48.10'da imzalama | v1, v2, v3, v3.1 true, v4 false (`.idsig` yok), SourceStamp true | `found` |
| versionCode'lar | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| 49.6'da proto | 1087 mesaj, 248 enum, 82 `fieldN` yer tutucusu | `found` |

---

## 5. 2.26.49.6'dan 2.27.2.2'ye (mevcut)

Kaynaklar: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, proto diff'leri, `native-libs/info.md` bölümü "2.27.2.2 update", `Etc/dev-beta-features-2.27.2.2/`. İşlem ve lib başına tablolar bağlantılı raporlarda durur; burada yalnızca farklar özetlenir.

### 5.1 `doc_id` değişiklikleri (işlem sayıları gönderilen asset'lerde yeniden kontrol edildi: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Katalog | 49.6 | 2.27.2.2 | Eklenen | Kaldırılan | Rotasyon |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

Toplam 17 rotasyon. Eski/yeni `doc_id` tabloları: `WA_GRAPHQL_MEX_IDS.md` bölüm 4.

| Grup | Eklenen işlemler | Geçit veya okuma (geçit/varsayılan `found`, okuma `inferred`) |
|---|---|---|
| Grup / topluluk MEX | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` rotasyona girdi) | IQ grup işlemlerinin kademeli MEX ile değiştirilmesi; `GroupUpdateParticipantProperty` AB 45522 ile geçitli (varsayılan false); `GroupRevokeAddRequests` çağrı yeri bulunamadı (U17) |
| AI çıkartmaları | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | geçit AB 41928, varsayılan false; `ImagineSpotlightMutation` kaldırıldı (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | üye-tarayıcı yolu geçidi AB 33864, prod varsayılanı false |
| Muse katılımı | `HatchMuseInviteCodeGetMutation` | geçit tanımlayıcısı 46337, false |
| Ödemeler | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | UPI fatura ödemesi yalnızca tüketicide; Caravan geçidi AB 39622, varsayılan false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | FMX business holdout kolu; geçit AB 36764, varsayılan false |
| Hesap / yapılandırma | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | ayarlar rozeti; kayıt öncesi MobileConfig (`inferred`); uygulama içi tarayıcı gizlilik listesi |

### 5.2 2.27.2.2'de özellik durumu (hepsi varsayılan olarak kapalı; hesap başına sunucu değeri `unknown`, U18)

| Özellik | APK | Bu build'de yeni | Kanıt |
|---|---|---|---|
| AI Stickers (`com.whatsapp.aistickers.creation`) | C + B | 3 işlem; UI paketinin 49.6'ya göre yeniliği `unknown` (U23) | paket iki APK'da da var, geçit AB 41928 |
| Caravan = "Travel eSIM" (`com.whatsapp.caravan`, 46 smali dosyası) | yalnızca C | `CaravanContractQuery`, 2 rotasyon; 10 `Caravan*` işlemi ilk kez 48.10'da göründü | geçit AB 39622 artı reşit olma artı sunucu uygunluğu |
| Group Muse agent (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 işlem; `WassCreateGroupMuseMutation` ilk kez 47.6'da göründü | geçitler 33864, 37866 |
| Muse davet kodu ve upsell | C + B | `HatchMuseInviteCodeGetMutation`; `under_18`, `business_app`, `companion_device`, `cvm_disabled` gibi ret nedenleri | tanımlayıcı 46337 |
| Kanallar Sohbetler'e taşınıyor | C + B | istemci durum makinesi belgelendi (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); işlemler 41.6'dan | geçit AB 38695 |
| Meta AI ile gizli sohbet | C + B | durum belgelendi | tanımlayıcı 29865 |
| Business holdout'ları | C + B | 2 işlem | `BizIntegritySignalsManager` |
| Akıllı gözlük aramaları | C | giyilebilir `Call` mesajında proto alanları | deep link `whatsapp://smartglasses` |

### 5.3 Proto farkları

Yöntem: addan bağımsız imza eşleştirme. Tüketici: 1046 özdeş, 37 değişmiş, 16 eşleşmemiş yeni, 12 eşleşmemiş eski. Business: 924 / 30 / 15 / 11. Map türlü satırlar (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`), çıkarıcıda map tutucu türü değiştiğinde değişmiş görünür; satır satır kontrol edilmedikçe wire değişikliği değildir (`found`, yöntem notu).

| Alan(lar) | Host (2.27.2.2 id) | Okuma | Katman |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | TEE küme ataması (eylemde yeni string `tier`, istemci enum'u yalnızca `DEBUG` ve `RC`), kanallar klasörü tercihi, liste zamanlamaları (mesai dışı sessize alma/gizleme) | `found` (alanlar), `inferred` (semantik) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | albüm gruplama id'leri; albüm UI'ı öncesinde de vardı | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | GenAI yanıt akışı metadata'sı (`inferred`) | `found` (alanlar), host `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | host çözülemedi | `found`, host `unknown` (U24) |
| Agent / Hatch durumu: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | agent durum kökü ve kabul mesajları (`inferred`) | `found` (alanlar) |
| Handshake / auth profili: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | yalnızca adlar | `found` (alanlar), rol `unknown` |
| Akıllı gözlük aramaları: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; `DAM` üzerinde aynı MAC'ler **16/17**; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | listelendiği gibi | giyilebilir arama motoru | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | listelendiği gibi | sayaçlar ve bayraklar; sayaç için karanlık UI bulunamadı | `found` |

Obfuscate edilmiş id'ler build başına döner: yukarıdaki id'ler yalnızca 2.27.2.2 için geçerlidir ve imza diff'i dışında 49.6 id'leriyle eşleştirilmemelidir.

### 5.4 Native lib'ler (84'ten 89'a: 63 değişen, 20 özdeş, 6 yeni, 1 kaldırılan)

Kararlar: 20 özdeş, 33 yalnızca yeniden derleme, 26 küçük, 4 kayda değer, 6 yeni (ELF, `nm` ve `strings` diff'leri için `found`, işlev düzeyinde eşleştirme için `inferred`). Lib başına ayrıntı: `WA_NATIVE_LIBS.md` bölüm 3.

| Değişiklik | Kütüphaneler |
|---|---|
| Kayda değer | `libar-bundle5.so` (yaklaşık %24 küçüldü, kamera/IGLU kodu dışarı taşındı), `librust.so` (hatch attestation doğrulayıcısı gitti, AAD bağlamalı Shortcake initiator/PQ-v3 JNI API'si, 538'den 498 export'a), `libwasafe.so` (12,960'tan 21,608 B'a; `WASafeSignalsPrepare` stub'ı VM/emülatör sondasına dönüştü), `libwhatsappmerged.so` (Noise PQ hibrit profili, hatch noise-auth etiketleri v1'den v2'ye, SEV doğrulayıcı ve chip-allowlist arayüzü) |
| Yeni | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Kaldırılan | `libwa_sandboxed_gifimage.so` (neden bilinmiyor, U15); `libfb_sqlite_3530200.so` ve `libminscompiler-jni.so` 49.6'da zaten yoktu |
| Toolchain | birçok lib AArch64 BTI/PAC `.note.gnu.property` ve `bti c` PLT stub'ları kazandı (yalnızca yeniden derleme sayıldı) |
| Gömülü kütüphane yükseltmeleri | {fmt} v9'dan v12'ye (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), dav1d 1.5.1 çekirdeği, Yoga CSS grid |

2.27.2.2'deki Business native lib'leri superpack içinde paketlidir ve açılmadı (U13).

### 5.5 2.27.2.2'de Business

| Kalem | Değer | Katman |
|---|---|---|
| Manifest bileşenleri | tüketici 1123, Business 1305; yalnızca-Business 306, yalnızca-tüketici 124 | `found` |
| Persisted GraphQL işlemleri (tüm asset'ler) | tüketici 587, Business 793; yalnızca-Business 234, yalnızca-tüketici 28 | `found` |
| `A1J` ile okunan AB kodları | tüketici 4548, Business 4796; ortak 4250, yalnızca-Business 546, yalnızca-tüketici 298 | `found` (kodlar), `inferred` (adlar 2.26.35.8 kataloğundan) |
| Derlenmiş AB varsayılan tabloları | 45720 dışındaki her kod için özdeş (yalnızca-tüketici, int 20, okuyucu bulunamadı) | `found` |
| Yalnızca-Business geliştirici yüzeyi | React Native `DevSettingsActivity` (`exported=false`, launcher yok, bundle asset'lerden yükleniyor) | `found` |
| Business `mex` asset'i ile tüketici | 49.5'te bayt bayt aynı; 2.27.2.2'de yeniden karşılaştırılmadı (U14) | `found` / `unknown` |

---

## 6. Sürümler arası build, imzalama ve kanal bilgileri

`apksigner verify` burada 2.27.2.2 tüketici ve Business `base.apk` üzerinde yeniden çalıştırıldı; 48.10 sütunu research archive'in önceki doğrulamasıdır.

| Bilgi | 2.26.48.10 tüketici | 2.27.2.2 tüketici | 2.27.2.2 Business | Katman |
|---|---|---|---|---|
| Doğrulanan şemalar | v1, v2, v3, v3.1 true; v4 false | aynı | aynı | `found` |
| İmzalayan, SDK 33+ | `CN=WhatsApp LLC`, sertifika SHA-256 `fb920d38...f4a6c2` | aynı | aynı | `found` |
| İmzalayan, SDK 24-32 (v3 soyu) | `CN=Brian Acton`, sertifika SHA-256 `3987d043...5d44` | aynı | aynı | `found` |
| Google source stamp | sertifika SHA-256 `3257d599...bd6d` | aynı | aynı | `found` |
| Debuggable / `testOnly` / gizli çevirici kodları | n/a | false / yok / yok | false / yok / yok | `found` |
| Yayın kanalı | n/a | `release_channel=beta`, `app_build=beta`, Hakkında "Version 2.27.2.2 (Beta)" gösterir | aynı | `found` |
| Derlenmiş build zamanı / sona erme | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 gün) | sona erme 06:06:54 UTC (+106 s) | `found` |
| Sona erme önceliği | n/a | pref `software_forced_expiration`, sonra `client_expiration_time`, sonra derlenmiş sabit; sunucu giriş nedeni 405 ile zorlayabilir | aynı | `found` |
| Erken erişim katılımı | n/a | AB 22039 ile geçitli Ayarlar satırı (varsayılan false); Oxygen grubu `wa_public_beta` | stub'lanmış | `found` |

- 48.10 ile 2.27.2.2 arasında imzalama değişikliği yok (`found`). 41.6, 45.10, 47.6 ve 49.6 sertifikaları kontrol edilmedi (U21).
- Sona ermesi taban + (90 + k) gün olan (k telefon numarası jitter'ı) 2.25.20.83 (`app_build=release`) ile karşılaştırıldığında, 2.27.2.2'nin build zamanından 47 gün sonrasına tek bir sabiti vardır (`found`, aritmetik); beta-kanal okuması `inferred`'dir.
- Süresi dolmuş build iletişim kutusu her zaman bir "Leave Testing Program" düğmesi taşır (`https://play.google.com/apps/testing/<package>`); kod 2.25.20.83 ile ortaktır, bu yüzden bir Play beta kanalının kanıtı değildir (`found`).
- Play yükleyici kontrolü (`getInstallerPackageName` değeri `com.android.vending`'e eşit), isteğe bağlı modül yükleyiciyi besler; sideload edilmiş build'lerin davranışı `inferred`'dir.

---

## 7. Geçersiz kılınan ve düzeltilen iddialar

| Önceki iddia | Sürüm etiketi | Düzeltme | Nerede |
|---|---|---|---|
| `hatch/cvm` PIN korumalı sanal kart kasasıdır | 45.10 `features.md` özeti | CVM, bir OPAQUE PAKE ile cihaz-kimliği / chip-attestation kurtarmasıdır; kart alanı yok | research archive `deep-hatch-cvm.md` |
| Yeni proto mesajı `BwaInfo` | 45.10 proto diff'i | eşleştirici yanlış etiketlemesi; `peerDataOperationRequestMessage`'ın 13. alanıdır | elle doğrulandı, `found` |
| Sohbet teması `BwaInfo`'ya bağlı | 45.10 `features.md` | çapraz referans kaldırıldı; ilgisiz | research archive `features.md` bölüm 6 |
| Meta Saves ve bağlantı istekleri düz MEX'tir | 41.6 ilk geçiş | WAFFLE köprüsü üzerinden altı FOA persisted query | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` ve `thumbnail` sohbet medya alanlarıdır | 41.6 proto diff'i | Meta AI agent-bağlam alanları | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` bir 41.6 eklemesidir | 41.6 | oneof 38.10'da zaten vardı | research archive `deep/media-and-creation.md` |
| `p2ppills` ödemelere aittir | 41.6 ilk geçiş | randevu rezervasyonu | research archive `deep/payments.md` |
| Private Search yalnızca native/TEE'dir | 45.10 `features.md` | sorgu gönderimi düz bir bot-sohbet mesajıdır; yalnızca PSI hesaplaması native'dir | research archive `deep/private-search-ui.md` |
| Kaldırılan 44 paketin hepsi silmedir | 45.10 | en az 3'ü R8 birleştirmesidir | research archive `features.md` kaldırılanlar bölümü |
| 47.6 ve 48.10'daki proto mesaj sayıları gerçek değişikliği yansıtır | 47.6, 48.10 | decompile boşluğu artefaktları | build başına research archive `NOTE.md` |

---

## 8. Çapraz bağlantılar

| Konu | Rapor |
|---|---|
| Tüm `doc_id`'ler ve 49.6'dan 2.27.2.2'ye tablolar | `WA_GRAPHQL_MEX_IDS.md` |
| Lib başına roller ve 2.27.2.2 farkları | `WA_NATIVE_LIBS.md` |
| 2.27.2.2'nin beta, debug, geliştirici ve karanlık özellikleri | `WA_DEV_BETA_FEATURES.md` |
| Hatch/Muse agent, CVM/Vesta, VM taşıması | `WA_HATCH_MUSE.md` |
| Business uygulama yüzeyi | `WA_BUSINESS_APP.md` |
| Kullanıcı adları ve telefon numarası gizliliği | `WA_USERNAME.md` |
| Kanallar (geçiş, zamanlama, yıldız sayısı) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| Grup geçmişi, topluluklar, katılım onayı | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Org hesapları | `WA_ORG_ACCOUNTS.md` |
| Genç onayı | `WA_TEEN_ACCOUNTS.md` |
| Ban itirazı ve spam-rapor RPC'leri | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Meta AI bot-sohbet wire'ı, Private Search gönderimi | `WA_META_AI.md` |
| App-state eylemleri (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| İstemci bütünlüğü, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Ödemeler, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| WAM telemetrisi | `WA_WAM_ANALYTICS.md` |
| Interop grupları | `WA_INTEROP.md` |
| Çıkartmalar | `WA_STICKERS.md` |
| Anketler | `WA_POLLS.md` |
| Sohbet teması medya yüklemesi | `WA_MEDIA_UPLOAD.md` |

---

## 9. Notlar / sınırlar

- Yalnızca statik analiz (apktool smali, asset'ler, `apksigner`, `nm`, `strings`). Hiçbir satır `tested` değildir; burada hiçbir şey trafik gözlemi değildir.
- Obfuscate edilmiş id'ler (`PXV`, `DKo`, `L8f`) build başına döner ve yalnızca yanlarında etiketlenen sürüm için geçerlidir.
- Başlık sürümü 2.27.2.2, burada yeniden kontrol edilen kısımları (imzalama, `apktool.yml`, asset işlem sayıları) yansıtır. Eski bölümler build etiketlerini taşır ve yeniden türetilmeden research archive kanıtından alınmıştır; `acp2Setting` = 64 gibi derin notlar bir APK'ya karşı yeniden açılmadı.
- İşlev düzeyindeki native-lib kararları parmak izi eşleştirmesinden (boyut, callee'ler, string'ler) gelir ve gerçek değişikliği olduğundan fazla gösterir; ELF düzeyindeki bilgiler `found`'dur.
- 2.27.2.2 özellik satırları kodu ve derlenmiş varsayılanları tanımlar, kullanıma sunumu değil. Her AB prop'unun hesap başına sunucu değeri `unknown`'dır.
- Research archive kaynaklı sayılar için `found` katmanı, research archive'in bunu found olarak kaydettiği anlamına gelir; bu rapor bunu yeniden türetmedi.

### 9.1 Bilinmeyen / doğrulanmamış kalemler

| # | Kalem | Neden açık |
|---|---|---|
| U1 | 41.6, 45.10, 47.6'nın versionCode'u, imzalaması ve yayın kanalı | research archive'de kayıtlı değil; APK'lar geçersiz kılındı |
| U2 | 2.26.42.x ile 2.26.44.x ve 2.26.46.x build'leri | hiç analiz edilmedi; 41.6'dan 45.10'a ve 45.10'dan 47.6'ya diff'ler bunları kapsar |
| U3 | 38.10'dan 41.6'ya build atfı | 38.10 APK'sı diskte yok; commit edilmiş kanıttan `inferred` |
| U4 | 41.6'dan 45.10'a manifest-bileşeni ve `strings.xml` diff'i | 41.6 manifest'i veya kaynakları kalmadı |
| U5 | 45.10'dan 49.6'ya ve 49.6'dan 2.27.2.2'ye paket/manifest/string diff'i | çalıştırılmadı; 2.27.2.2 özellik satırları paket diff'inden değil dev/beta taramasından gelir |
| U6 | Kaldırılan 44 paketin yaklaşık 39'u için kaldırıldı-mı-taşındı-mı (`infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*` dahil) | halef korelasyonu yapılmadı |
| U7 | +28 mesaj ve +164 alanın atfı (41.6'dan 45.10'a); dört eksik ad; `AudienceType` | obfuscation karışıklığı, çıkarıcı sınırları |
| U8 | `sg_*` WAM id-ad eşleştirmesi (96 id) | 97 ile 92 sayı uyuşmazlığı |
| U9 | 45.10'da `deprecated_lid_session` yokluğu | stanza-uzantısı işleyicisi decompile edilmedi |
| U10 | Eski `FMessageStopGeneration` wire yolunun ölü kod olup olmadığı | sınıfa debug bilgisinden erişilemiyor |
| U11 | Sohbet-teması duvar kağıdını taşıyan host `Message` alanı | sabitlenmedi |
| U12 | Anket yeniden adlandırma ve seçenek kaldırma için wire ilkeli | tıklama dağıtıcısı çözülemedi |
| U13 | Business 2.27.2.2 native lib'leri | superpack açılmadı |
| U14 | 2.27.2.2'de Business `mex` asset'i ile tüketici | yalnızca 49.5'te karşılaştırıldı; diğer Business asset'leri karşılaştırılmadı |
| U15 | `libwa_sandboxed_gifimage.so` neden gitti | halef belirlenemedi |
| U16 | `ImagineSpotlightMutation` neden gitti | yeniden adlandırma, birleştirme veya sunucuya taşıma belirlenemedi |
| U17 | `GroupRevokeAddRequests` çağrı yeri | `const-string` isabeti yok |
| U18 | Tüm 2.27.2.2 karanlık özelliklerinin sunucu kullanıma sunum durumu | yalnızca statik |
| U19 | 47.5 (85 lib) ile 49.6 (84 lib) arası lib farkı | kalem kalem çıkarılmadı |
| U20 | 45.10'dan 49.6'ya doğrudan proto diff'i | 47.6 ve 48.10 sayıları artefakt; zincirleme fark iddia edilmedi |
| U21 | 41.6, 45.10, 47.6, 49.6 imzalama sertifikası | yalnızca 48.10 (research archive) ve 2.27.2.2 (bu rapor) doğrulandı |
| U22 | 2.26.45.7'de Business proto'su | o dönemde Business şeması oluşturulmadı |
| U23 | AI Stickers ve Group Muse'un UI-paketi yeniliği (49.6'ya göre) | yalnızca işlemler diff'lendi |
| U24 | 2.27.2.2 proto alanları 46-48 ve 22 için host sınıf adları | smali'de çözülemedi |
