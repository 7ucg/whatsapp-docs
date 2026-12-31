<!-- src-sha1: 908eea6f9cbfcd70ce434d99159de9a0529e402a -->
# WhatsApp Push Bildirimleri ve Amazon Device Messaging — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android push teslim kanalları (FCM/GCM, Meta FBNS preload, kaldırılmış Amazon Device Messaging yolu), token kaydı ve saklama, `urn:xmpp:whatsapp:push` config IQ'ları, push payload şifreleme anahtarı, gelen push ayrıştırma (`nt` türleri), push ile teslim edilen kayıt OTP'si, logout push işleme ve 2.27.2.2'de nelerin değiştiği

---

## 1. Genel Bakış

WhatsApp Android, en fazla üç sağlayıcı kanalı üzerinden uyandırma ve içerik push'ları alır. Kalıcı chatd soket (bkz. `WA_NOISE_TRANSPORT.md`) tüm gerçek stanza'ları taşır; push ise durdurulmuş bir istemciyi uyandıran, kısa (isteğe bağlı şifreli) bir ipucu ileten veya kayıt OTP'si taşıyan bant dışı yoldur.

| Kanal | Sağlayıcı | İstemci giriş noktası (2.27.2.2) | 2.27.2.2'de mevcut | Sınıf |
|-------|-----------|----------------------------------|--------------------|-------|
| FCM (log etiketi `GCM`) | Google Firebase Cloud Messaging | `com.whatsapp.infra.push.GcmListenerService extends FirebaseMessagingService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver` | evet, tüketici ve Business | `found` |
| FBNS (log etiketi `FBNS`) | Meta Facebook Notification Service, önceden yüklenmiş bir Meta sistem uygulaması üzerinden | `com.whatsapp.infra.push.WAFbnsPreloadReceiver` (`com.facebook.rti.fbns.intent.RECEIVE`), token yöneticisi `X/20c` | evet, tüketici ve Business; yalnızca istemci tarafı, FBNS servisi APK'da yok | `found` |
| ADM (Amazon Device Messaging) | Amazon | yok | **hayır**: SDK sınıfı, receiver, izin, `assets/api_key.txt` yok; `adm` dizesi yalnızca push-config platform enum değeri olarak kalıyor (bölüm 4.3) | `found` (yokluk) |
| HMS / Xiaomi / OPPO / vivo vendor push | çeşitli | yok | hayır: hiçbir smali dizininde SDK paket yolu yok; manifestteki tek `huawei` girdileri launcher rozet izinleri (bölüm 2.3) | `found` (yokluk) |

Push dört iş için kullanılır (aksi belirtilmedikçe hepsi `found`):

| İş | Mekanizma | Bölüm |
|----|-----------|-------|
| Mesaj / arama için uyandırma | FCM data mesajı, `nt` = `message`, `group_message`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate` | 6 |
| Kayıt OTP'si | `registration_code` içeren sessiz FCM data mesajı, `push_code` olarak geri yansıtılır | 8 |
| Engel kaldırma (yedek IP'ler, config, proxy listesi) | `nt` = `unblocking` | 6.3, `WA_CENSORSHIP_CIRCUMVENTION.md` bölüm 5.3 |
| Logout / hesap kaldırma düzenlemesi | `LogoutPushManager` disable/re-enable, `<clear>` push config | 9 |

Tekrar yerine çapraz bağlantılar: engel kaldırma payload alanları `WA_CENSORSHIP_CIRCUMVENTION.md` içinde (2.26.41.6'ya karşı yazıldı, taşıyıcılar orada `ADM`, `GCM`, `FBNS` olarak listelenir; bölüm 7 bunu 2.27.2.2 için düzeltir); `/v2/*` kayıt akışı ve `push_token` yerleşimi `WA_ACCOUNT_SECURITY.md` içinde; manifest dışa açık yüzeyi (ADM receiver'ının kaldırılması dahil) `WA_ACCOUNT_LESS_SURFACE.md` içinde; stanza namespace'leri `WA_XML_STANZAS.md` içinde (`urn:xmpp:whatsapp:push`, "Push-notification tokens").

Kanıt temeli: 2.26.36.1 için research archive kanıtı (kayıt push döngüsü, Cobalt çapraz referansı), 2.26.38.10/2.26.41.6 (ADM anahtarı), 2.26.49.6 ve 2.27.2.2 (ADM yokluğu). `2.27.2.2 check` etiketli her şey bu rapor için 2.27.2.2 apktool ağaçlarında (tüketici ve Business) doğrudan yeniden okundu. Tüm analiz statiktir.

---

## 2. Manifest yüzeyi (2.27.2.2)

### 2.1 Push bileşenleri

| Bileşen | Tür | Exported | Kapı | Notlar |
|---------|-----|----------|------|--------|
| `com.whatsapp.infra.push.GcmListenerService` | service | hayır | intent `com.google.firebase.MESSAGING_EVENT` | FCM mesaj alıcısı; `FirebaseMessagingService`'i genişletir (smali_classes8) |
| `com.google.firebase.messaging.FirebaseMessagingService` | service | hayır, `directBootAware` | `MESSAGING_EVENT` | kütüphane varsayılan giriş noktası, o da bildirilmiş |
| `com.whatsapp.infra.push.RegistrationIntentService` | service | hayır | `BIND_JOB_SERVICE` | token alma / config yeniden gönderme job'ı (smali_classes2) |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | receiver | evet | `com.google.android.c2dm.permission.SEND` | `com.google.android.c2dm.intent.RECEIVE`, meta `FINISHED_AFTER_HANDLED` = true |
| `com.whatsapp.infra.push.WAFbnsPreloadReceiver` | receiver | evet | yok; kategori `com.whatsapp` | action `com.facebook.rti.fbns.intent.RECEIVE` |
| `com.google.firebase.components.ComponentDiscoveryService` | service | hayır | yok | registrar'lar: FirebaseMessaging(+Ktx), FirebaseInstallations(+Ktx), datatransport |
| `com.google.firebase.provider.FirebaseInitProvider` | provider | hayır | yok | authority `com.whatsapp.firebaseinitprovider` (Business: `com.whatsapp.w4b.firebaseinitprovider`) |

Hepsi `found`, `2.27.2.2 check`. Business `com.whatsapp.w4b` aynı kümeyi taşır (aynı sınıf adları, aynı FCM projesi, bölüm 3.1).

### 2.2 İzinler

| İzin | Kullanım | Mevcut |
|------|----------|--------|
| `com.google.android.c2dm.permission.RECEIVE` | FCM alımı (eski c2dm izni, hâlâ isteniyor) | tüketici, Business |
| `android.permission.POST_NOTIFICATIONS` | Android 13+ bildirim çalışma zamanı izni | tüketici, Business |
| `android.permission.WAKE_LOCK` | push işleme wakelock'u | tüketici |
| `android.permission.FOREGROUND_SERVICE*` | tipli foreground servisler | tüketici |
| `com.amazon.device.messaging.permission.RECEIVE` | ADM alımı | **yok** |
| `com.whatsapp.permission.RECEIVE_ADM_MESSAGE` (`PKG.permission.RECEIVE_ADM_MESSAGE`) | ADM özel izni | **yok** (artık bildirilmiyor, bkz. `WA_ACCOUNT_LESS_SURFACE.md`) |
| `PKG.permission.C2D_MESSAGE` | eski GCM özel izni | mevcut değil |

### 2.3 Yokluk kontrolleri (2.27.2.2 check, `found`)

| Kontrol | Sonuç |
|---------|-------|
| `assets/api_key.txt` (Amazon ADM JWT) | yok, tüketici ve Business (`assets/` içinde `api_key*` yok) |
| `com/amazon/device/messaging`, `ADMMessageReceiver`, `RECEIVE_ADM` için smali grep | 0 isabet, tüm dizinler ve manifest |
| `com/huawei/hms`, `com/xiaomi/mipush`, `com/heytap/msp`, `com/vivo/push` için smali grep | 0 isabet |
| manifestte `huawei` | 3 girdi, hepsi `com.huawei.android.launcher.permission.{READ_SETTINGS,WRITE_SETTINGS,CHANGE_BADGE}` (launcher ikon rozeti, push değil) |
| kalan Amazon dizeleri | `com.amazon.venezia` installer allowlist'i (`X/JQo`, 2.26.49.6'da `X/J1l`'den döndü) ve `in.amazon.mShop.android.shopping` `<queries>` girdisi (tüketici satır 96, Business satır 100); hiçbiri push ile ilgili değil |

---

## 3. FCM kayıt yolu

### 3.1 Firebase kimliği (`found`, 2.27.2.2 check)

| Değer | Kaynak (`res/values/strings.xml`) | Notlar |
|-------|-----------------------------------|--------|
| GCM sender id / proje numarası `293955441834` | `gcm_defaultSenderId` | tüketici ve Business'ta aynı değer |
| Firebase app id `1:293955441834:android:7373a2d0bdfa3228` | `google_app_id` | tüketici ve Business'ta aynı değer |
| Firebase proje id'si `whatsapp-messenger` | `project_id` | |
| Firebase API anahtarı | `google_api_key`, `google_crash_reporting_api_key` | değer burada çoğaltılmadı (gömülü anahtar, yalnızca adresle) |
| `firebase_analytics_collection_deactivated` = true | manifest `<meta-data>` | Firebase Analytics toplama kapalı |

Aynı proje numarası Play Integrity cloud proje numarasıdır (2.26.36.1 research archive kanıtı, `setCloudProjectNumber`); bkz. `WA_CLIENT_INTEGRITY.md`. İki derleme de aynı Firebase app id'yi taşır, dolayısıyla Business istemcisi token'ını tüketici Firebase uygulaması altında kaydeder (kaynaklarda `found`; sunucu yönlendirmesine etkisi `unknown`).

### 3.2 Token yaşam döngüsü (2.27.2.2 check, aksi belirtilmedikçe `found`)

| Adım | Sınıf (2.27.2.2) | Davranış |
|------|------------------|----------|
| Tetikleyici | `RegistrationIntentService` (taban `X/1zU`, iş gövdesi `X/1zT`) | job servisi; `RegistrationIntentService/onHandleWork/finished` loglar; bilinmeyen intent action'ı `GCM: registration intent action was unknown` loglar |
| Firebase başlatma | `X/1zT` | `GCM: Init firebase success:` |
| Token alma | `X/1zT` `blockThreadAndGetToken` | bir worker thread'i Firebase task'ında bloklar; watchdog etiketi `gcm-get-token-stuck` (zaman aşımı sabiti `0x1e` = 30, birim çözülmedi) |
| Token sonucu | `X/OHd` | sonuç intent'inden `registrationId` okur; `GCM: token retrieved successfully`, `GCM: successful token fetch returned null`, `RegistrationIntentService/token updated` loglar |
| Kalıcılaştırma | `X/OHd` | `c2dm_reg_id` (token dizesi) ve `c2dm_app_vers` (int, kayıt anındaki uygulama sürümü) yazar |
| Yeni token algılandı | `X/OHd` | `GCM: sending client config due to new token` loglar, sunucu token'ı alana kadar `saved_gcm_token_server_unreg` = true yapar, ardından push config IQ'sunu gönderir (bölüm 4) |
| Diğer yeniden gönderme nedenleri | `X/OHd` | `GCM: sending client config due to new muted chats`, `... due to calling push payload version` (mute durumu veya arama push payload sürümü değişince config yeniden gönderilir) |
| Bayat token | `X/1zT` | `GCM: verifying tokenUnregisteredOnServer deleting savedToken` |
| Güvenlik hatası | `RegistrationIntentService.A04` | mesajı `com.google.android.c2dm.permission.RECEIVE` veya `process is bad` içeren `SecurityException`: `GCM: security exception caught; switching to long-connect` loglar ve `X/1e7.A03` çağırır (GCM kayıt prefs'lerini temizler); istemci bundan sonra push yerine kalıcı sokete güvenir |

### 3.3 Token nereye gider (`found`, 2.27.2.2 check)

| Hedef | Sınıf | Nasıl |
|-------|-------|-------|
| `gcm` platformu için push config IQ `<config>` | `X/E2r` (tüketici), `X/DIF` (Business) | bölüm 4 |
| Kayıt `push_token` (attested `/v2/*` çağrıları) | `X/O52` (RegistrationHttpManager) | `c2dm_reg_id` okur, `push_token`'ı istek map'ine koyar (UTF-8 bayt uzunluğu denetlenir) |
| Logout push devre dışı bırakma | `LogoutPushManager` | `c2dm_reg_id` okur; boşken `/no gcm token available, skipping` loglar |
| Çoklu hesap | `X/9YP` (`AddAccountNavigator`) | `executeAddAccountFlow/pushId is null` / `is not null`, `updatePushConfigForCurrentAccount` |

---

## 4. Push config IQ'ları (`urn:xmpp:whatsapp:push`)

`urn:xmpp:whatsapp:push` namespace'i ("Push-notification tokens"), 29 önekli namespace literal'inden biridir (`WA_XML_STANZAS.md`). 2.27.2.2'de üç builder bulundu (`found`); stanza öznitelik adları builder'larda literal'dir, yanıt şekilleri `unknown`.

### 4.1 Config ayarlama (`X/E2r.A00`, Business `X/DIF`)

Builder log satırı: `Sending config for platform:`. Düğüm şekli (builder'ın literal'lerinden yeniden kurulmuş; min/max aralıklı şema tarzı doğrulayıcılar):

| Öğe | Öznitelik / çocuk | Kodda görülen tür / aralık | Anlam (adlandırıldığı gibi) |
|-----|-------------------|----------------------------|------------------------------|
| `<iq type="set" xmlns="urn:xmpp:whatsapp:push">` | | | istek |
| config çocuğu (`config`) | `id` | string (token / kayıt id'si) | push kayıt id'si |
| | `platform` | enum `adm`, `fbns`, `gcm` | sağlayıcı kanalı |
| | `pkey` | string, aralık `0..` sınırlı | push payload anahtar materyali (bölüm 5) |
| | `num_acc` | 2^53-1'e kadar integer | cihazdaki hesap sayısı |
| | `app_mute` | integer, `0x40` / `0x400` sınırları görüldü | uygulama genelinde mute ayarları bayrağı |
| | `settings` | integer | push ayarları bit alanı (semantik çözülmedi) |
| | `voip_payload_type` | integer | arama push payload sürümü (bkz. log `calling push payload version`) |
| (doğrulayıcı sabitleri) | 4 sayısal dizeli enum ve enum `0`,`1`,`2` | | anlamı çözülmedi (bölüm 12) |

Hangi alanın hangi doğrulayıcı aralığına eşlendiği builder sabitlerinden okundu; tam öznitelik/çocuk yuvalanması düğüm düğüm izlenmedi (yukarıdaki yerleşim için `inferred`, her literal'in varlığı için `found`).

### 4.2 Config alma (`X/1od`)

`<iq type="get" xmlns="urn:xmpp:whatsapp:push"><config version=...></iq>`; `X/0T1`'i genişleten `X/1od` sınıfı tek bir string alır (`version` öznitelik değeri). `found`; yanıtı tüketen kod izlenmedi.

### 4.3 Config temizleme (`X/Jyh`, Business `X/Buh`)

Log satırı `Sending clear config for platform:`; düğüm `<iq type="set" xmlns="urn:xmpp:whatsapp:push"><clear platform=...>`. Çağrı noktası hesap kaldırma akışının içindedir (`RemoveAccountActivity`, aynı sınıfta bir `MultiAccountRevokeAccount` MEX çağrısı ile; doc id `25846242091639661`, research archive `Querys/mex/managed-account.md`). `gcm` verilir. `clear` için platform doğrulayıcısı sıralı 14 değerli bir enum'dur (`gcm` bunun 6. indeksidir):

| Değer | Okuma (adlardan çıkarım; kodda belgelenmemiş) |
|-------|-----------------------------------------------|
| `fbns` | Meta FBNS (bu istemci) |
| `gcm` | Google FCM (bu istemci) |
| `apple`, `apple_dev`, `apple_inhouse` | iOS APNS production / development / enterprise derlemeleri |
| `ent` | enterprise derleme |
| `fb` | Facebook ailesi uygulaması |
| `smbi`, `smbi_dev` | iOS Business uygulaması production / development |
| `web` | web push |
| `wns` | Windows notification service |
| `worki`, `worki_dev`, `worki_inhouse` | Workplace ailesi iOS varyantları |

`adm`, `clear` enum'unda **yoktur**, set-config enum'unda ise vardır (4.1, 4.4). Literal'ler için `found`, sağ sütundaki her okuma için `inferred`.

### 4.4 ADM kalıntısı (2.27.2.2 check)

`adm` literal'i, hiçbir ADM istemci kodu gelmediği ve `clear` enum'unda (4.3) `adm` bulunmadığı hâlde set-config platform enum'unda (`X/E2r`, değerler `adm`, `fbns`, `gcm`) kalmıştır. Durum: `found` (literal); enum'un canlı bir istemci yolu değil, paylaşılan bir sunucu-şema enum'u olması `inferred`. Kontrol edilen ağaçlarda `adm` seçen bir kod yolu yok.

---

## 5. Push payload şifreleme anahtarı

`PushEncryptionHelper` (`X/NtU`, 2.27.2.2 check, aşağıdaki olgular için `found`):

| Olgu | Ayrıntı |
|------|---------|
| Anahtar | 32 rastgele bayt (`const 0x20`), `PushEncryptionHelper/created new shared secret` loglanır |
| Saklama | pref `push:push_pkey_data` (JSON dizisi olarak saklanır, `getSavedPKey` içinde ayrıştırılır; ayrıştırma hatası `getSavedPKey failed to parse` loglar) |
| Üretim zamanı | pref `push:push_pkey_generate_ts` |
| Sona erme | anahtar `0x9a7ec800` ms = 2.592.000.000 ms = **30 gün**'den eskiyse yeniden üretilir (`isKeyExpired yes`) |
| Sunucu senkronu | sunucunun bildirdiği hash farklıysa `pKey hash mismatch with server` loglanır; anahtar push config IQ'sunda `pkey` olarak gönderilir (4.1) |
| Decrypt giriş noktaları | `decryptPushPayloadInternal`, `decryptPushPayloadToJSON` (hatalar: `bad JSON`, `bad payload attributes`, `missing payload attributes`), `decryptPushPayloadForInactiveAccounts` (çoklu hesap: her etkin olmayan hesabın pKey'ini dener) |
| Wire düzeni | `payload`, `IV`, `tag` anahtarlı JSON nesnesi (`X/O3E` içinde okunur) |

Şifre ve KDF burada bir literal ile adlandırılmaz; AES-GCM, `IV`/`tag` alan adlarından `inferred` (`WA_CENSORSHIP_CIRCUMVENTION.md` ile aynı çıkarım). `pkey` hash'i ile FCM `enc_p/enc_iv/enc_c/enc_t` alanları (bölüm 6.1) arasındaki ilişki çözülmedi.

---

## 6. Gelen push

### 6.1 `GcmListenerService.onMessageReceived` tarafından okunan FCM data anahtarları (2.27.2.2 check, `found`)

| Anahtar | Grup | Kullanım |
|---------|------|----------|
| `from`, `message_type`, `collapse_key` | FCM zarfı | düz FCM metadata'sı |
| `google.sent_time`, `google.priority`, `google.original_priority`, `google.delivered_priority`, `google.priority_reduced` | FCM önceliği | `originalPriority`, `deliveredPriority`, `providerSentTime` olarak loglanır; `Invalid sent time:` koruması |
| `pim` | WhatsApp | JSON `push_infra_metadata`; `pjid` anahtarı okunur; geçersiz JSON `invalid push_infra_metadata:` loglar |
| `id`, `ip`, `cl_sess`, `er_ri`, `notify` | WhatsApp | push id'si, `ip`, istemci oturum id'si (`sessionId`), yönlendirme bilgisi (`routingInfo`), `notifyOnFailure` (`"1"` ile karşılaştırılır) |
| `push_batch_id`, `push_event_id`, `push_ts`, `push_server_timestamp` | WhatsApp | gruplama / zamanlama; `pushTs` |
| `pn` | WhatsApp | 2.26.36.1 ve 2.27.2.2'de mevcut (anlamı çözülmedi) |
| `registration_code` | WhatsApp | kayıt OTP'si (bölüm 8) |
| `enc_p`, `enc_iv`, `enc_c`, `enc_t` | WhatsApp | şifreli payload alanları (loglarda `has encPayload` bayrağı) |
| `data_payload_title`, `data_payload_body` | WhatsApp | görüntülenen metin alanları |
| `pf` | WhatsApp | `pf=` olarak loglanır; anlamı çözülmedi |

İşleme log etiketleri: `IncomingPushHandler/pushWait type=` ile `group`, `1to1` veya `call` türü artı `heldMs` / `budgetMs` (push sınıfı başına zaman bütçeli bekleme); `PushProcessingReturnManager/waitForProcessing interrupted`; push işleme için wakelock alınır (`acquiring push processing wakelock for`). Sayısal bütçeler çözülmedi.

### 6.2 Handler ve taşıyıcı etiketleri (`X/O3E`, Business `X/QMF`)

`IncomingPushHandler` şunu loglar: `<label> push received; id=...; pushTransport=<int>; pushNonce is empty=...; has encPayload=...; pushProvider=<int>; providerSentTime=...; pf=...`. Push FBNS yolundan geldiyse etiket `FBNS`, aksi hâlde `GCM`'dir.

2.26.41.6'ya göre değişiklik (`WA_CENSORSHIP_CIRCUMVENTION.md`: taşıyıcılar `ADM`, `GCM`, `FBNS`): 2.27.2.2'de etiket kümesi **yalnızca `FBNS` / `GCM`**'dir; `ADM` dizesi handler'da yoktur (`found`, 2.27.2.2 check). Diğer prefs: `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`; metrik anahtarları `is_duplicate_push_dropped`, `unread_messages_count`, `logins_with_messages`.

### 6.3 `nt` payload türleri (`PushPayloadParser/fromJSON`, 2.27.2.2 check, `found`)

| `nt` | Okunan payload anahtarları | Etki |
|------|----------------------------|------|
| `message` | `from_jid`, `display_name`, `sender_pn` | 1:1 mesaj ipucu |
| `group_message` | `group_jid`, `participant_jid`, `from_jid`, `participant_pn`, `display_name` | grup mesajı ipucu |
| `voip_call_offer_1on1` | `call_id`, `from_device_jid`, `from_username`, `video_call`, `offer_ts_sec`, `offer_push_timeout_sec`, `from_pn` | gelen 1:1 arama |
| `voip_call_offer_group` | yukarıdakiyle aynı artı `group_jid` | gelen grup araması |
| `call_terminate` | `call_id` | bekleyen bir arama push'unu iptal eder |
| `wfac_ban` | `decision` | ban kararı push'u (`WA_BAN_SYSTEM_DEEP_EN.md`) |
| `unblocking` | `fbips`, `unblocking_props`, `psl` | bkz. `WA_CENSORSHIP_CIRCUMVENTION.md` bölüm 5.3 |
| `pre_reg`, `post_reg` | `registration_code`, `content_title`, `content_text`, `push_payload` ile bir map'e kurulur | kayıt aşaması push'ları |
| `reserved_username_activation` | `version`, `event_id` | **bu raporda yeni**: kullanıcı adı rezervasyonu etkinleştirme ipucu (`nt`, `version`, `event_id`'den kurulan `X/Mt5` sınıfı); bu kontrolden önce research archive'de veya diğer dokümanlarda yoktu; önceki sürümlerdeki varlığı kontrol edilmedi |
| diğer her şey | | `PushPayloadParser/fromJSON unknown nt:` loglanır |

`reserved_username_activation`, `RESERVED` kullanıcı adı durumuna uyar (`WA_USERNAME.md`) ancak sunucu tarafı tetikleyici ve `X/Mt5`'in istemci tüketicisi izlenmedi (`inferred` bağlantı).

---

## 7. FBNS (Meta preload push)

FBNS, Meta uygulamalarının önceden yüklenmiş bir sistem uygulaması üzerinden kullandığı Facebook Notification Service istemcisidir. WhatsApp yalnızca istemci tarafını içerir (`found`, 2.27.2.2 check, tüketici `X/20c`, Business `X/1zr`).

| Öğe | Ayrıntı |
|-----|---------|
| Receiver | `WAFbnsPreloadReceiver`, exported, izin yok; wakelock sarmalı executor (düşürmede `FBNSPreloadWakefulExecutor/Notification skipped`) |
| Register intent | `com.facebook.rti.fbns.intent.REGISTER`, extras `pkg_name`, `appid` |
| Hedef servisler | `com.facebook.oxygen.services.fbns.PreloadedFbnsService` (Meta/Oxygen preload), `com.oculus.vrshell.notifications.fbns.VrFbnsService` (paket `com.oculus.vrshell`; `com.oculus.horizon` da eşleşti) |
| Token yöneticisi | `FbnsTokenManager/requestFbnsToken fbns-enabled:`; trace işaretleri `on_request_fbns_token_<...>_start/_end`, `on_verify_fbns_token_<...>` |
| Prefs | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` |
| Hata | `FBNSPreloadClient/register failed`, `FBNSPreloadIPC/Unknown package` |
| Sunucu platform değeri | `fbns` (set-config enum'u ve 14 değerli clear enum'u, bölüm 4) |

Herhangi bir cihazın WhatsApp için FBNS servisini önceden yükleyip yüklemediği ve hem FCM hem FBNS token'ı varken hangisinin kazandığı çalışma zamanı/sunucu davranışıdır ve `unknown`.

---

## 8. Push üzerinden kayıt OTP'si

`/v2/*` kayıt akışı doğrulama kodunu SMS/sesli arama yerine sessiz bir push olarak teslim edebilir. Android bağlantısı 2.27.2.2'de yeniden doğrulandı (`found`); Android istemcisinin altındaki taşıma mekaniği (Google check-in, MCS, APNS) Cobalt referans istemcisinden `inferred` olup APK'da yoktur.

| Adım | Research archive kanıtı 2.26.36.1 | 2.27.2.2 check |
|------|------------------------|----------------|
| Token duyurulur | `/v2/exist` ve attested uç noktalarda pref `c2dm_reg_id`'den `push_token` (sınıf `I0R`) | `X/O52` `c2dm_reg_id` okur, `push_token`'ı koyar |
| OTP push | `GcmListenerService` içinde okunan FCM data anahtarı `registration_code` | `GcmListenerService` içinde aynı anahtar; ayrıca `X/O3E` (`pre_reg`/`post_reg` map'i), `X/F6r`, `X/0DE`, `X/OYW` içinde işlenir |
| Pref köprüsü | `registration_push_notif_code` (sınıf `IP0`) | pref adı `X/NDM`, `X/O52`, `X/OYW`, `RequestCodeRepository` içinde mevcut |
| Gönderim | kod isteğinde `push_code`, exist kontrolünden sonra pref temizlenir | literal `push_code`, `com.whatsapp.registration.ui.task.RequestCodeRepository` içinde |

İstek/yanıt parametre yüzeyi ve `/v2/*` uç nokta tablosu `WA_ACCOUNT_SECURITY.md` içindedir; 2.27.2.2'nin research archive yeniden doğrulaması bu yüzey için 2.26.49.6'ya göre davranışsal bir değişiklik bulmadı, yalnızca dönen sınıf id'leri. `enc_p/enc_iv/enc_c/enc_t` alanlarının OTP'yi mi yoksa yalnızca metadata'yı mı sardığı `unknown`.

### 8.1 Cobalt kaynaklı mekanikler (`inferred`, denenmedi, 2.26.36.1 research archive araştırması)

| Aşama | Ayrıntı (APK'dan değil, Cobalt Java yeniden uygulamasından) |
|-------|-------------------------------------------------------------|
| Google check-in | Google'ın check-in uç noktasına gzip'li `AndroidCheckin` protobuf'u, cihaz başına bir id ve güvenlik token'ı döndürür |
| Firebase Installations | JSON isteği onaylı bir FID ve auth token döndürür (FID = 17 rastgele bayt, baştaki nibble `0111`, URL-safe base64, 22 karakter) |
| `c2dm/register3` | `app`, `sender`, `device`, `cert`, `X-scope=*`, `X-appid=<fid>` ile form POST'u FCM kayıt token'ını döndürür |
| MCS akışı | `mtalk.google.com:5228`'e TLS, sürüm baytı `41`, çerçeveler `[tag][varint len][protobuf]`, tag'ler `HeartbeatPing=0`, `HeartbeatAck=1`, `LoginRequest=2`, `LoginResponse=3`, `Close=4`, `IqStanza=7`, `DataMessageStanza=8`; her 10 dakikada heartbeat; OTP, `DataMessageStanza` `app_data` girdisi `registration_code` olarak gelir |
| iOS APNS | topic'ler `net.whatsapp.WhatsApp(.voip)` ve `net.whatsapp.WhatsAppSMB(.voip)` (Business); OTP bir NOTIFICATION JSON alanı `regcode` içinde; sızdırılmış bir FairPlay zinciriyle cihaz etkinleştirme (yalnızca Cobalt, bu APK'da iOS kodu yok) |

Bunların hiçbiri `tested` değildir; APK Google check-in/MCS istemcisini içermez (Google Play Services içinde yaşar) ve APNS kodu da içermez.

---

## 9. Logout ve çoklu hesap push işleme

| Öğe | Ayrıntı | Sınıf |
|-----|---------|-------|
| `LogoutPushManager` (`com.whatsapp.logout.core`) | soft logout'ta hesap için GCM push'unu devre dışı bırakır (`disable`), geri alınınca yeniden etkinleştirir; XMPP yeniden bağlanmasını bekler (en fazla 5000 ms, `awaitXmppReconnect`); push parametrelerini loglar: `numberOfAccounts`, `muteConfigPresent`, `muteConfigMutedChatsCount`, `muteConfigAppMuteSettingFlag`, `pKeyPresent`, `pKeyLength`; xmpp bağlı değilse veya token yoksa atlar (`/no gcm token available, skipping`), `/gcm/timed out` | `found`, 2.27.2.2 check; 2.26.41.6 research archive: `WA_ACCOUNT_SECURITY.md` |
| Hesap kaldırma | `RemoveAccountActivity` `<clear platform=gcm>` gönderir (4.3) | `found` |
| Çoklu hesap ekleme | `AddAccountNavigator/updatePushConfigForCurrentAccount` | `found` |
| Etkin olmayan hesaplar | `decryptPushPayloadForInactiveAccounts` her etkin olmayan hesabın pKey'ini dener | `found` |

Push config `num_acc` taşır, dolayısıyla sunucu cihazdaki hesap sayısını öğrenir (öznitelik adından `inferred`).

---

## 10. Yerel depolama

| Dosya / pref | Anahtar | Değer | Sahip | Sınıf |
|--------------|---------|-------|-------|-------|
| WhatsApp prefs (dosya adı çözülmedi; `X/0Eo.A02` üzerinden okunur) | `c2dm_reg_id` | FCM kayıt token'ı | WhatsApp | `found` |
| | `c2dm_app_vers` | token anındaki uygulama sürümü | WhatsApp | `found` |
| | `saved_gcm_token_server_unreg` | sunucu tarafından henüz onaylanmamış token | WhatsApp | `found` |
| | `fbns_token`, `fbns_app_vers`, `last_server_fbns_token` | FBNS token'ı ve kayıt tutma | WhatsApp | `found` |
| | `push:push_pkey_data`, `push:push_pkey_generate_ts` | payload anahtarı ve oluşturma zamanı | WhatsApp | `found` |
| | `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport` | teslim kayıt tutma | WhatsApp | `found` |
| | `registration_push_notif_code` | alınan kayıt OTP'si (kullanımdan sonra temizlenir) | WhatsApp | `found` |
| `com.google.android.gms.appid.xml` | `\|T\|<sender-id>\|*` | önbelleğe alınmış FCM token'ı (Firebase IID deposu) | Firebase SDK, WhatsApp kodu değil | `found` (2.26.47.x cihaz dökümü) |
| `com.google.firebase.messaging.xml` | init bayrağı | | Firebase SDK | `found` |
| `FirebaseHeartBeat<b64 id>.xml`, `PersistedInstallation.<id>.json`, `generatefid.lock` | Firebase install id'si, auth token önbelleği | | Firebase SDK | `found` (2.26.47.x cihaz dökümü) |

Değerler burada kaydedilmez. Çapraz bağlantı: `WA_LOCAL_STORAGE.md` (prefs envanteri). Temizleme: `X/1e7` (`wa-shared-preferences/cleangcmregsettings`) `c2dm_reg_id`, `c2dm_app_vers`, `saved_gcm_token_server_unreg` anahtarlarını kaldırır.

---

## 11. Amazon Device Messaging geçmişi ve 2.27.2.2 değişiklikleri

### 11.1 ADM zaman çizelgesi

| Sürüm | Tüketici `com.whatsapp` | Business `com.whatsapp.w4b` | Sınıf | Kaynak |
|-------|-------------------------|-----------------------------|-------|--------|
| 2.26.36.1 | `api_key.txt` yok | kontrol edilmedi | `found` | research archive |
| 2.26.38.10 | **yeni** `assets/api_key.txt` (36.1'e göre tek yeni metin asset'i); ADM SDK sınıfları `ADMMessageHandlerBase`, `ADMMessageHandlerJobBase`, `ADMMessageReceiver`; `com.amazon.venezia` dizesi | yok | `found` | research archive |
| 2.26.39.3 (Business) | | `api_key.txt` yok | `found` | research archive |
| 2.26.41.6 | `api_key.txt` hâlâ mevcut (aynı JWT şekli) | | `found` | research archive |
| 2.26.49.6 | **gitmiş**: `api_key.txt` yok, ADM sınıfı yok (125.173 sınıf üzerinde smali grep + sınıf araması), ADM izni veya receiver yok | 2.26.49.5 temiz | `found` | research archive yeniden doğrulaması 2026-12-10 |
| 2.27.2.2 | hâlâ yok (bu raporun kontrolü, bölüm 2.3) | hâlâ yok | `found` | 2.27.2.2 check |
| 45.10 - 48.10 | kaldırma sürümü 41.6 ile 49.6 arasında | | `unknown` | kontrol edilmedi |

### 11.2 ADM anahtarı neydi (tarihsel, 38.10 / 41.6)

`assets/api_key.txt`, ADM SDK'nın kayıt için gerektirdiği kompakt bir JWT'ydi (`RSA-SHA256`, issuer Amazon, tür `APIKey`; `ADM.startRegister()` onu okur). Sır değil, herkese açık istemci yapılandırmasıdır: paket `com.whatsapp`, bir Amazon OAuth client id'si, app-family/app/app-variant id'leri, uç noktalar `https://www.amazon.com/ap/oa` (authz) ve `https://api.amazon.com/auth/o2/token` (token değişimi), ayrıca anahtarı APK'ya bağlayan WhatsApp imzalama sertifikasının SHA-256'sı (`appsigSha256`). Çözülen alanlar için `found` (research archive, 38.10 ve 41.6); imza ve ham JWT saklanmaz.

Amaç: Google Play Services olmadan Amazon cihazlarda (Fire tablet/telefonlar, Amazon Appstore kurulumları) push. Bu, standart ADM entegrasyonundan (`api_key.txt` + `ADMMessageReceiver`) `inferred` olup `inferred` kalır; karşısında test edecek bir şey kalmadı. "Login with Amazon" veya alışveriş entegrasyonu değildi (`business_has_shopping_flow` / `fab_shopping` ilgisiz Business ticaret bayraklarıdır). O döngüde anahtar yalnızca tüketici derlemesinde geldi; `Etc/wa-vs-business-comparison.md` 38.10'daki yalnızca-tüketici iddiası artık geçerli değil (2.27.2.2'de hiçbir derlemede ADM yok).

### 11.3 Ne değişti, tek tabloda

| Alan | 2.26.41.6 | 2.26.49.6 | 2.27.2.2 | Sınıf |
|------|-----------|-----------|----------|-------|
| ADM anahtar asset'i | var | yok | yok | `found` |
| ADM SDK sınıfları / receiver | var | yok | yok | `found` |
| `RECEIVE_ADM_MESSAGE` özel izni | bildirilmiş | yeniden listelenmedi | **bildirilmemiş** | `found` |
| Gelen-push taşıyıcı etiketleri | `ADM`, `GCM`, `FBNS` | yeniden okunmadı | `FBNS`, `GCM` | `found` (41.6 `WA_CENSORSHIP_CIRCUMVENTION.md`'ye göre, 2.27.2.2 bu kontrole göre) |
| Push-config platform enum'u | okunmadı | okunmadı | `adm`, `fbns`, `gcm` (`adm` literal'i kalıyor) | `found` |
| FCM bileşenleri | `GcmListenerService`, `RegistrationIntentService`, `FirebaseInstanceIdReceiver`, `WAFbnsPreloadReceiver` | yeniden okunmadı | aynı küme, aynı adlar | `found` |
| FCM sender / app id | `293955441834` | doğrulandı (`push-registration`) | aynı | `found` |
| `PushPayloadParser` `nt` kümesi | 9 değer (`pre_reg`, `post_reg`, `voip_call_offer_1on1`, `voip_call_offer_group`, `call_terminate`, `message`, `group_message`, `wfac_ban`, `unblocking`) | yeniden okunmadı | bu 9 artı `reserved_username_activation` | `found` |
| Gizlenmiş id'ler | gelen push handler'ı `C28912ChD`/`CLl` parser (`WA_CENSORSHIP_CIRCUMVENTION.md`'de adlandırıldığı gibi) | | `X/O3E` (Business `X/QMF`) | her derlemede döner |
| Kayıt sınıf id'leri | `I0R`, `IP0`, `C21L` (2.26.36.1) | | `X/O52`, `RequestCodeRepository`, `X/NDM`, `X/OYW` | her derlemede döner |

---

## 12. Önemli ayrımlar

| Karıştırmayın | Şununla | Fark |
|---------------|---------|------|
| ADM `adm` platform literal'i (hâlâ mevcut) | çalışan ADM desteği | literal bir şema enum değeridir; ADM istemci kodu, anahtarı veya manifest girdisi gelmez |
| FCM token'ı (`c2dm_reg_id`) | `push:push_pkey_data` | token cihazı Google'da adresler; pkey her 30 günde döndürülen 32 baytlık uygulama düzeyi payload anahtarıdır |
| `GCM` log etiketi | eski GCM | etiket tarihseldir; servis Firebase Messaging'dir (`FirebaseMessagingService`) |
| FBNS | FCM | FBNS bir Meta preload servisinden (`PreloadedFbnsService`, Oculus `VrFbnsService`) geçer; FCM Google Play Services üzerinden |
| `registration_code` (push OTP) | SMS/sesli OTP | push OTP FCM üzerinden teslim edilir ve `push_code` olarak gönderilir; uç noktalar değişmez |
| `fbips` push alanı | `<ib><fbip>` stanza'sı ve `media_conn` `fallback_*` | farklı taşıyıcılar, bkz. `WA_CENSORSHIP_CIRCUMVENTION.md` |
| Firebase `FirebaseHeartBeat`/`PersistedInstallation` dosyaları | WhatsApp prefs | üçüncü taraf SDK artefaktları, WhatsApp kodu değil |
| Push config `platform=gcm` clear | hesap silme | clear o platform için push kaydını kaldırır (hesap kaldırma akışı), hesabı değil |

---

## 13. Uçtan uca akış

```
[App start / token refresh]
        │
        ▼
RegistrationIntentService ── Firebase getToken ──► c2dm_reg_id, c2dm_app_vers
        │ new token / mute change / call push payload version
        ▼
<iq set urn:xmpp:whatsapp:push><config id=token platform=gcm pkey=... num_acc=... app_mute=... settings=... voip_payload_type=.../>
        │                                     (X/E2r, over chatd)
        ▼
[WhatsApp server] ── stores token + pkey, chooses provider (FCM or FBNS)
        │
        ▼ push (nt = message | group_message | voip_call_offer_* | call_terminate | wfac_ban | unblocking | pre_reg | post_reg | reserved_username_activation)
[Google FCM] ──► FirebaseInstanceIdReceiver ──► GcmListenerService.onMessageReceived
[Meta FBNS ] ──► WAFbnsPreloadReceiver
        │
        ▼
IncomingPushHandler (X/O3E): wakelock, dedupe (is_duplicate_push_dropped), PushEncryptionHelper decrypt (payload/IV/tag with pkey)
        │
        ├─ message / call ─► reconnect chatd, fetch real stanzas
        ├─ unblocking ─────► fallback IPs / props / Psiphon PSL
        └─ registration_code ─► registration_push_notif_code ─► push_code on /v2 code request
```

---

## 14. Notlar / sınırlar

- Yalnızca statik analiz (2.27.2.2 apktool ağaçlarının smali/manifest/kaynak okumaları artı research archive kanıtı). Trafik yakalanmadı, hiçbir şey `tested` değil, canlı push yok, sunucu etkileşimi yok.
- Sürüm etiketleri: research archive kanıtı kendi sürümünde taşınır (2.26.36.1 kayıt ve Cobalt, 2.26.38.10 / 2.26.41.6 ADM anahtarı, 2.26.49.6 yokluk). Başlık sürümü 2.27.2.2, bu sayfanın fiilen kontrol edildiği en yeni sürümdür; `2.27.2.2 check` işaretli iddialar hem tüketici hem Business ağaçlarında yeniden okundu. Gizlenmiş id'ler (`X/O3E`, `X/NtU`, `X/E2r`, ...) yalnızca 2.27.2.2 için geçerlidir.
- Hiçbir anahtar, token, kimlik bilgisi, cihaz id'si veya hesap verisi çoğaltılmaz; Firebase API anahtarı ve Amazon JWT yalnızca adresle anılır. Firebase proje numarası, app id ve proje id'si herkese açık istemci tanımlayıcılarıdır.
- Bu geçişte yeniden doğrulanmadı: Cobalt kaynaklı Google check-in / FIS / MCS / APNS mekaniği (bölüm 8.1); kayıt `/v2/*` istek serileştirmesi; push config düğümünün tam yuvalanması.
- Sunucu tarafı davranış (sağlayıcı seçimi, öncelik, gruplama, `pkey`'in nasıl kullanıldığı, push zaman aşımları) APK'dan gözlemlenemez.

Bilinmeyen / doğrulanmamış öğeler:

| # | Öğe | Neden |
|---|-----|-------|
| 1 | ADM anahtarının, sınıflarının ve receiver'ının kaldırıldığı sürüm (2.26.41.6 ile 2.26.49.6 arasında) | ara derlemeler 45.10 - 48.10 kontrol edilmedi |
| 2 | `adm`'nin neden push-config platform enum'unda kaldığı (bayat şema mı canlı sunucu değeri mi) | onu seçen kod yolu bulunamadı; okuma `inferred` |
| 3 | `payload`/`IV`/`tag` decrypt'i için şifre, KDF ve `pkey`'in tam kullanımı ve FCM `enc_p/enc_iv/enc_c/enc_t` ile ilişkisi | `X/O3E` içindeki decrypt gövdesi izlenmedi; AES-GCM alan adlarından `inferred` |
| 4 | set-config builder'ındaki doğrulayıcı enum'larının (4 sayısal dize, `0`/`1`/`2`) ve `settings` ile `app_mute` bit düzenlerinin anlamı | sabitler okundu, semantik çözülmedi |
| 5 | FCM anahtarları `pn`, `pf`, `er_ri`, `ip` ve `pim`/`pjid` (`push_infra_metadata`) semantiği | yalnızca adlar ve okumalar |
| 6 | Sınıf başına push bekleme bütçeleri (`group`, `1to1`, `call`) ve `0x1e` token-alma watchdog birimi | sayısal sabitler çözülmedi |
| 7 | Herhangi bir cihazın push'ları gerçekten FBNS üzerinden teslim edip etmediği (ve FCM'e göre önceliği) | çalışma zamanı / sunucu davranışı |
| 8 | Business uygulamasının tüketici Firebase app id'si altında kaydolmasının sunucu tarafı etkisi | iki derlemede aynı proje, yönlendirme gözlemlenemez |
| 9 | `reserved_username_activation`'ın (`X/Mt5`) istemci tüketicisi ve sunucu tetikleyicisi ile `nt`'nin 2.27.2.2'den önce var olup olmadığı | yalnızca parser literal'i ve constructor okundu; 2.26.49.6 yeniden kontrol edilmedi |
| 10 | Push config get/set/clear IQ'larının yanıt şekilleri | yalnızca builder'lar, yanıt parser'ı izlenmedi |
| 11 | Google check-in / FIS / MCS ve APNS tarafının tamamı | Cobalt kaynaklı (`inferred`), APK'da yok |
| 12 | 14 `clear` değeri için platform enum okumaları (`apple_*`, `ent`, `fb`, `smbi*`, `web`, `wns`, `worki*`) | adlardan çıkarıldı, kodda belgelenmedi |
