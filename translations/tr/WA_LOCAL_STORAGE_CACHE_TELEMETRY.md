<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp Yerel Depolama: Cache'ler ve Telemetri — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Cihaz üzerindeki cache dizinleri (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, küçük bookkeeping dizinleri), QPL performans trace'leri, VoIP metrik kayıtları, transport cache'leri (Tigon, Fizz/mvfst, watls, Bloks, Flows), crash/ANR staging'i ve `files/` altındaki telemetri depoları (Falco `FFLogger.sql`, health counter'lar, Lacrima, `app_state`): konumlar, formatlar, saklama süresi, yerelde nelerin tutulduğu. Yalnızca yapı, değer yok

---

## 1. Genel bakış

Bu rapor, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) için cache ve telemetri tamamlayıcısıdır (veritabanları, pref'ler, yedekler, wipe davranışı; oradaki §9 ve §10, burada ayrıntılandırılanların kısa halini verir). WAM event pipeline'ı [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md) içinde, AB prop'ları [WA_AB_PROPS.md](WA_AB_PROPS.md) içinde, birlikte gelen native lib'ler [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md) içinde, çağrı signaling'i [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md) içindedir. Burada tekrarlanmayanlar: `msgstore.db` ve benzerlerinin SQLite şemaları, wipe/logout matrisi, SharedPreferences anahtar envanteri.

Kanıt, farklı yaşta üç kaynaktan gelir. Başlıktaki sürüm olmadığında her iddia kaynağını taşır:

| Etiket | Kaynak | Neyi kanıtlayabilir |
|--------|--------|---------------------|
| 2.27.2.2 | consumer apktool smali + `Libs/*.so` string'leri (research archive yeniden doğrulaması 2026-12-30, bu rapor için 2.27.2.2 ağacında `rg` ile nokta atışı kontrol) | sınıf/alan/dosya adı literal'leri, format ayrıştırma kodu |
| 49.6 device | 2.26.49.6 kurulumunun özel yapı dökümü (yalnızca dosya/tablo/kolon adları) | o build'deki düzen, boyutlar, sayılar |
| 34.4 capture | bir test kurulumunun 2026-08-28 data-root taraması (2.26.34.x dönemi) | özgün düzenler, küçük dosyaların bayt formatları |

Bu raporda hiçbir şey `tested` değildir (hiçbir kod yolu çalıştırılmadı). 2.27.2.2 için cihaz data root'u yoktur; bu yüzden aşağıdaki her boyut, sayı ve dizin içeriği, aksi belirtilmedikçe 2.27.2.2 için `unknown`'dır. Tüm analiz statiktir.

| Depo | Yol (data root altında) | Format | Sahibi | Yedeklenir mi | Bölüm |
|------|-------------------------|--------|--------|---------------|-------|
| QPL trace'leri | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, Java writer) | hayır (cache) | 3.1 |
| QPL sampling config | `app_qpl/qpl_sampling_config_v2.<hash>` | Java serialization | Meta QPL / Falco directive | `unknown` | 3.2 |
| VoIP metrik kayıtları | `cache/voip/*.json` | JSON parçası, ilk satırı çıplak int | `libwhatsapp.so` call stack | hayır (cache) | 4 |
| Tigon transport cache'leri | `cache/tigon_http_client/`, `cache/tigon_cache/` | binary blob'lar | Meta Tigon/Fizz/mvfst | hayır (cache) | 5.1 |
| watls session cache | `cache/watls-sessions` | JSON + Java-serialized PSK | WhatsApp `com.whatsapp.net.tls13` | hayır (cache) | 5.2 |
| Bloks component cache | `cache/bloks_entrypoints_shared_templates_session_scoped/` | blob + Java-serialized metadata | Instagram kaynaklı Bloks kütüphanesi | hayır (cache) | 5.3 |
| Flows entrypoint cache | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | boyut sınırlı disk cache | WhatsApp Flows | hayır (cache) | 5.4 |
| Görsel / thumbnail / sticker cache'leri | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | görsel binary'leri | WhatsApp UI | hayır (cache) | 6 |
| WorkManager DB | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | tasarım gereği hariç | 7.1 |
| Gömülü WebView profili | `app_webview/` | Chromium profil düzeni | uygulama içi tarayıcı | `unknown` | 7.2 |
| Hesap kaydı, modül/DSO bookkeeping | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / metin / flag baytları | WhatsApp | `unknown` | 8 |
| Crash / ANR staging | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | dump'lar, hash listesi | crash reporter'lar | hayır (cache) / `unknown` | 9 |
| Falco event deposu | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Falco health counter'lar | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | uzunluk önekli kayıtlar | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Lacrima deney cache'i | `files/lacrima/experiments.bin` | binary, CRC32 trailer | `liblacrimajni.so` + Java | `unknown` | 11 |
| Uygulama yaşam döngüsü tombstone'u | `files/app_state/<slot>` | null dolgulu metin | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Yedekleme ve eviction sınıfları (found, Android framework semantiği)

| Sınıf | Dizin API'si | Eviction / yedekleme davranışı |
|-------|--------------|--------------------------------|
| Cache | `getCacheDir()` → `cache/` | OS her an silebilir; Android auto-backup'a asla dahil değildir |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | asla yedeklenmez, silinmez |
| Özel dosyalar | `getFilesDir()` → `files/` | wipe'a kadar kalır; yedek dahiliyeti [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) içindeki manifest kurallarıyla belirlenir |
| Uygulama dizinleri | `getDir(<name>)` → `app_<name>/` | `files/` ile aynı sınıf |

---

## 2. Cache/telemetri bölümlerinin data-root düzeni

```
<data root>/
├── cache/                      OS-evictable (43 subdirs, 14.9 MB on the 49.6 device; ~35 / 5.2 MB at 34.4)
│   ├── qpl/                    QPL NDJSON traces
│   ├── voip/                   call metric records
│   ├── tigon_http_client/  tigon_cache/   transport caches
│   ├── watls-sessions          TLS 1.3 PSK cache
│   ├── bloks_entrypoints_shared_templates_session_scoped/
│   ├── FLOWS_ENTRYPOINT_METADATA_CACHE/
│   ├── Crash Reports/ANR Variations/
│   └── thumb_decoded_cache/ webp_static_cache/ stickers_cache/ ...
├── no_backup/                  WorkManager DB, GMS marker
├── app_webview/                Chromium profile of the in-app browser
├── app_qpl/                    QPL sampling configs
├── app_account_switching/  modules/  lib-assets/  app_light_prefs/
├── files/
│   ├── falco/                  FFLogger.sql, fflogger_health_counters.bin, hc_v2/
│   ├── lacrima/                experiments.bin (+ .lock)
│   ├── app_state/              lifecycle tombstone
│   └── wam/                    WAM runtime dir (see WA_WAM_ANALYTICS.md)
└── accounts/<dir_id>/          per-account root: cache, databases, files, no_backup, shared_prefs
```

İkincil hesaplar kendi `cache/`, `files/` ve `no_backup/` dizinlerini `accounts/<dir_id>/` altında tutar (found, 49.6 device: `1013` dizini yaklaşık 169 MB tuttu; `1008`/`1009` neredeyse boş iskeletlerdi). Aşağıdaki cache sınıflarından hangilerinin hesap başına çoğaltıldığı `unknown`'dır.

---

## 3. QuickPerformanceLogger (QPL)

QPL, Meta'nın Android performans enstrümantasyon framework'üdür. WAM'dan bağımsızdır: WAM analitik event'lerini tanımlar, QPL zamanlanmış marker trace'lerini kaydeder ve kendi sampling config'ine sahiptir. İkisinden birinin diğerinin transport'unu kullandığına dair kanıt yok (found: taranan kod/veride yokluk, bağımsız olmaları `inferred`).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (found, 2.27.2.2 writer literal'leri; düzen 34.4 / 49.6'dan)

Satır sonuyla ayrılmış JSON, uygulama sürümü başına bir dosya (49.6 device: `qpl_2.26.47.5_0.txt` 109 KB / 143 satır ve `qpl_2.26.49.6_0.txt` 42 KB / 53 satır; 34.4: yaklaşık 14 KB ve 22 KB'lik iki dosya, büyüğünde 46 kayıt). Writer, QPL dosya sistemi writer'ıdır (2.27.2.2'de `X/0C7`; 49.6'da `X/0C3`; yalnızca locator). Dosya adı parçaları `qpl` ve `qpl_` orada literal'dir.

1. satır (header): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Anahtar | Tür | Anlam |
|---------|-----|-------|
| `marker_id` | int | QPL marker id'si (`X/1fs` içinde de literal) |
| `instance_id` | int | o marker'ın instance'ı |
| `action_id` | int | marker'ın terminal action'ı |
| `method` | string | sampling yöntemi, gözlenen değer `random_sampling` |
| `per_user` | writer'da literal | 2.27.2.2/49.6'da anahtar string olarak mevcut; her kayıtta yazılıp yazılmadığı `unknown` |
| `sample_rate` | number | uygulanan sampling oranı |
| `duration_ns` | int | marker süresi |
| `wa_ab_key2`, `wa_ab_expo_key` | CSV string | marker için aktif AB-prop anahtarları / exposure anahtarları |
| `points[]` | array | `{name, time_since_start_ns}` zaman çizelgesi; gözlenen adlar `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | gözlenen `operation_name`, `data_format`, `doc_id` (string'ler) |
| `annotations_bool` | object | gözlenen `has_data`, `is_pando` |

Gözlenen içerik sınıfı (34.4): GraphQL/MEX istek zamanlama marker'ları, yani `doc_id` ile anahtarlanmış istemci tarafı ağ isteği performans trace'i ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `operation_name` / `doc_id` annotation'larından ve `points` adlarından `inferred`. Ağ dışı marker'ların yazılıp yazılmadığı `unknown`. Eski sürüm dosyalarının rotation / pruning politikası `unknown` (49.6 device'ta iki sürüm bir arada duruyordu).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (found)

| Özellik | Değer | Kaynak |
|---------|-------|--------|
| Ad kalıbı | `qpl_sampling_config_v2.%s` (`%s` = 64-hex hash); `qpl_sampling_config_v2_%s` de `FFSamplingBridgeJava` içinde görünür (2.27.2.2; 49.6'ya göre yeni olup olmadığı `unknown`) | 2.27.2.2 smali (`X/XeS`, `FFSamplingBridgeJava`) |
| Container | `java.io.ObjectInputStream`, magic `AC ED 00 05` | 34.4 capture + smali |
| İlk alan | `int` config sürümü, desteklenen sürümle karşılaştırılır (`unsupported config version %d`) | 2.27.2.2 smali |
| Log tag / hata | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | 2.27.2.2 smali |
| İlgili directive | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (config içinde taşınan HyperThrift Falco directive'i) | 2.27.2.2 smali |
| Dosya sayısı / boyut | 4 dosya, 6.5 ila 7.4 KB (34.4); 5 dosya, 6,559 ila 8,986 B (49.6 device) | capture'lar |
| Okunabilir kelime dağarcığı | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | 34.4 string'leri |

Kelime dağarcığı kamera/AR-efekt sampling yapılandırması gibi okunur (`inferred`: `effect_instance_id`, `model_type`, `style_type` alan adları). Marker başına sample-rate değerleri deserialize edilmedi (`unknown`).

**Hassasiyet (found, 34.4 capture):** dört config'in tamamından çıkarılan string'ler, canlı token biçiminde string'ler ve sayısal bir cihaz/session tanımlayıcısı içeriyordu; görünüşe göre sampling kurallarıyla birlikte serialize edilmiş bir auth-context nesnesinden (neden `inferred`). `app_qpl/` dizinini kimlik bilgisi dizini gibi ele alın; burada hiçbir değer yeniden üretilmez. 49.6/2.27.2.2 config'lerinin hâlâ token string'i gömüp gömmediği kontrol edilmedi.

---

## 4. `cache/voip/*.json`: cihaz üzerindeki çağrı metrik kayıtları

Native call stack (`libwhatsapp.so`) tarafından yazılan, yerel ve evict edilebilir çağrı kalitesi ve çağrı geçmişi kayıt deposu. Kayıt türü ve alan string'leri 2.27.2.2 lib'inde mevcut (found: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**Dosya formatı (found, 34.4 capture):** uzantıya rağmen standart JSON değil. İlk satır çıplak bir ondalık tam sayı (10 haneli değerler gözlendi; anlamı, uzunluk mu checksum mı, `unknown`), ardından çevreleyen süslü parantezi olmayan bir JSON parçası gelir:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

Sayılar dahil tüm değerler tırnaklı string'lerdir.

| Dosya | Gözlenen kayıt alanları (34.4) | 49.6 device'ta |
|-------|--------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (hash'li, ham IP değil), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | yok |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | yok |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | var |
| `kCallingHistoryDialRecordType_record.json` | aynı wrapper, dial yolu çağrı geçmişi (34.4'te 2.2 KB; alanlar sayılmadı) | var |
| `uaqc_record_record.json` | aynı wrapper, çağrı kalitesi kaydı (34.4'te 2.9 KB; alanlar sayılmadı; `uaqc` açılımı `unknown`) | yok |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | var |

34.4'te altı dosya (202 B ila 2.9 KB), 49.6 device'ta üç. `call_participants_identifier` çağrı başına bir gruplama değeridir; bir JID'ye geri çevrilebilir olup olmadığı `unknown`. Bu depo yerel metriklerdir, [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md) içindeki signaling mesajlarından ayrıdır. Bu kayıtların bir WAM call event'ini (örneğin `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)) besleyip beslemediği `unknown`.

---

## 5. Ağ ve component cache'leri

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon, Meta'nın HTTP/QUIC istemci stack'idir. `tigon_http_client` smali'de literal'dir (`X/1gD`, ayrıca `tigon_http_client_dgw`); `tigon_cache`, `TeeTigonHttpClient` tarafından `File(getCacheDir(), "tigon_cache")` ile oluşturulur (2.27.2.2, found). Resumption dosya adları `mvfst_resumption_fizz` ve `secure_tcp_resumption_fizz` yalnızca `libwhatsappmerged.so` içinde string'dir, yeni `libdgw-tigon-service.so` içinde değil (found, 2.27.2.2).

| Dosya | Rol | Boyut 34.4 | Boyut 49.6 device | Seviye |
|-------|-----|------------|-------------------|--------|
| `tigon_http_client/dns` | hostname + zaman damgaları + TTL biçimli alanlar; okunabilir host'lar WhatsApp CDN/API adlarıdır (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | found (adlar); alan sınırları `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | QUIC session-resumption cache'i (mvfst/Fizz) | 4.9 KB | 7,164 B | found (ad); içerik TLS/QUIC ticket'ları olarak `inferred` |
| `tigon_http_client/secure_tcp_resumption_fizz` | TCP TLS 1.3 session-resumption cache'i (Fizz) | 708 B | 1,408 B | aynı |
| `tigon_cache/dns` | ikinci DNS cache'i | n/a | 302 B | found (49.6) |
| `tigon_cache/secure_tcp_resumption` | ikinci resumption cache'i | n/a | 686 B | found (49.6) |

Resumption blob'ları varsayılan olarak hassastır (`inferred`: session-ticket sır'ları içerirler); decode edilmedi ve alıntılanmadı. Her iki dizinin 2.27.2.2'deki içeriği `unknown`.

### 5.2 `cache/watls-sessions`: WhatsApp TLS 1.3 PSK cache'i

Tam anlatım [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md) içinde; burada yalnızca delta. Kod: 2.27.2.2'de `X/0nU` (`WtPersistentSessionCacheImpl`, log tag'leri `readSession`, `putSession`, `removeSession`, `getCacheDir`).

| Yön | 34.4 capture | 2.27.2.2 kodu (found) |
|-----|--------------|-----------------------|
| Konum | `cache/watls-sessions` tek dosya olarak, ad = `<sni>#<port>#<cipher>` değerinin base64'ü | `getCacheDir()` altında `watls-sessions` dizini; 49.6 device'ta **boş bir dizindi** |
| JSON | `{sni, port, cipher, psks[]}` | `{type, data}` (sertifika türü + encode edilmiş baytlar) içeren `certs[]` ekler |
| PSK sınıfı | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; hiç `WatCache` string'i kalmadı |
| PSK alanları | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

2.27.2.2'deki disk düzeni (dosya adlandırması, JSON içeriği) `unknown`: kod aynı anahtarları yazıyor, ancak dolu bir 2.27.2.2 ya da 49.6 örneği gözlenmedi. PSK sır baytları canlı anahtar materyalidir ve aktarılmadı.

### 5.3 Bloks component-query cache'i (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Öğe | Değer | Seviye |
|-----|-------|--------|
| Düzen | hash adlı bir blob (34.4'te 24 KB) + `__disk_metadata`; 34.4'te `__out_of_scope__/` alt dizini; 49.6'da `1013/` ve `__out_of_scope__/` alt dizinleri (yalnızca metadata dosyası) | found (capture'lar) |
| Metadata sınıfı | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (Java-serialized; 2.27.2.2'de `smali_classes6`) | found |
| Alanlar | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, 49.6'dan beri yeni), `resources` (`BloksComponentQueryResources`); `toString` hâlâ yalnızca ilkini adlandırır | found (2.27.2.2) |
| `__disk_metadata` boyutu | 34.4'te 332 B; 49.6 device'ta 26 B (`AC ED 00 05 73 72` ile başlar, tam nesne için çok kısa) | found; boyut düşüşünün nedeni `unknown` |

`com.instagram.*` paket adları, Bloks kütüphanesinin WhatsApp'a özgü değil, Instagram/Meta ortak kodu olduğunu gösterir (found). Server-driven UI bağlamı [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) içinde.

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Öğe | Değer | Seviye |
|-----|-------|--------|
| Kod | `X/EK6`, Closeable bir cache sınıfı (`X/HXx`) üzerinden 1 MiB sınırıyla (`0x100000`) `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` oluşturur | found (2.27.2.2) |
| Anahtarlar | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | found (2.27.2.2) |
| Diskte (34.4) | `libcore.io.DiskLruCache` formatında iki adet 105 baytlık hash adlı giriş + `journal` (magic satırı, sürüm `1`, `DIRTY`/`CLEAN <key> <size>`) | found (34.4) |
| Diskte (49.6 device) | dizin yok | found |
| Sınıfın bir `DiskLruCache` olması | 34.4'te journal formatından; 2.27.2.2 için yalnızca `inferred` (sınıf o string'le adlandırılmıyor) | `inferred` |

WhatsApp Flows giriş noktalarının metadata'sını tutar (ad-click / CTWA bağlam anahtarları adıyla; semantik `inferred`).

---

## 6. Medya ve görsel cache'leri (`cache/`)

Yalnızca yapı ve adlar; görsel içerik açılmadı. Hash ya da id adlı binary'ler.

| Dizin | İçerik sınıfı | Boyut / sayı | Seviye |
|-------|---------------|--------------|--------|
| `thumb_decoded_cache` | decode edilmiş thumbnail'lar, disk LRU **52,428,800 B (50 MiB)** (adın yanında `0x3200000`; 2.27.2.2'de `X/Gtc`) | 34.4'te 27 dosya | found |
| `webp_static_cache` | statik webp (sticker/emoji) | 34.4'te 45 dosya | found (ad) |
| `stickers_cache`, `stickers_preview_images` | sticker verisi ve önizlemeler | `unknown` | found (ad) |
| `Profile Pictures/` | çıplak sayısal id ile adlandırılmış `.jpg`, hesap kapsamlı | 34.4'te 4 dosya; sayısal şema `unknown` (JID/LID türevi `inferred`, doğrulanmadı) | found |
| `ProfilePictureTemp/`, `avatar-temporary/` | staging | 34.4'te boş | found |
| `interop_image_cache` | interop sohbetleri için görsel cache | 34.4'te 4 dosya | found (ad) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | artwork, AR efekt varlıkları, belge tarama ML UI varlıkları | `unknown` | found (ad) |
| `WebView` | sistem WebView HTTP cache'i, `app_webview/`'dan ayrı | `unknown` | found (ad) |
| `.facebook_cache` (75 dosya), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | 34.4'e göre 49.6 device'ta yeni | `.facebook_cache` dışında sayılar `unknown` | found (49.6 device) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | koddan [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) içinde adlandırılmış | `unknown` | found (kod) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | staging dizinleri, 34.4'te boş (`bk_cache_dir` 31 baytlık bir `journal` tuttu); amaç adlardan, `inferred` | boş | found (adlar) |

Yalnızca 34.4'te gevşek dosyalar: sayısal adlı altı `.tmp` dosyası (514 ila 744 B) ve `MessageHistory.db.lck` (0 B); ikisi de 49.6 device'ta yok. `MessageHistory.db.lck` 2.27.2.2 smali/assets içinde bulunmaz ve stok değil sayılır (bkz. §8.2). Kalıcı medya (`Media/WhatsApp <Category>/` ağacı) cache değildir: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` ve `app_webview/`

### 7.1 `no_backup/` (found, 34.4 ve 49.6 device: tam olarak bu girişler, 632 ila 640 KB)

| Dosya | İçerik | Neden burada |
|-------|--------|--------------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | AndroidX WorkManager SQLite DB'si (ertelenmiş arka plan işleri), WAL modu; 34.4'te 112 KB + 32 KB + 495 KB | geri yüklenen bir cihaz önceki kurulumun işlerine devam etmemeli (`inferred` gerekçe) |
| `com.google.android.gms.appid-no-backup` | 0 baytlık Play Services marker'ı | standart GMS konvansiyonu (instance-id geri yüklenmemeli); WhatsApp kodu değil |

### 7.2 `app_webview/`: uygulama içi tarayıcının uygulamaya özel Chromium profili

Standart Chromium WebView veri dizini (`Default/` profili), sistem cache'i `cache/WebView`'dan ayrı. Mevcut IndexedDB origin'i `https_flows.whatsapp.net_0`'dır; yani profil WhatsApp Flows sayfalarını yüklemiştir (found). Enjekte edilen script bağlamı: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) ve research archive topic'i `in-app-browser-scripts`.

| Yol | İçerik | Gözlenen durum |
|-----|--------|----------------|
| `Default/Cookies` (+ `-journal`) | SQLite cookie deposu (şema dökülmedi) | var |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | Flows origin'i için LevelDB IndexedDB | minik (34.4'te en büyük dosya 208 B) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | web storage LevelDB'leri | neredeyse boş |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | Chromium özellik depoları | boş / neredeyse boş |
| `Default/Preferences` | JSON; 34.4'te 90 B, yalnızca `https://flows.whatsapp.net` için `aw_client_hints_cached_per_origin_map` (sayısal UA-hint kodları listesi) | 49.6'da artık 90 B değil |
| `Default/blob_storage/<uuid>` | Chromium blob deposu | 49.6 device'ta yeni |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; WebView temiz-çıkış bookkeeping'i | 34.4'te 81 B |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (Chromium düşük-entropi UMA tohumu, tasarım gereği kalıcı bir cihaz id'si değil) | 34.4'te 196 B |
| `webview_data.lock` | 18 baytlık lock marker'ı | var |

49.6 device: 45 dosya, 240 KB, adı geçen tüm parçalar mevcut. Bu Chromium'un kendi durumudur, WhatsApp kodu değil; cookie/IndexedDB içerikleri okunmadı.

---

## 8. Küçük bookkeeping dizinleri

### 8.1 Dosyalar ve formatlar

| Yol | Format | İçerik (yalnızca adlar) | Seviye |
|-----|--------|-------------------------|--------|
| `app_account_switching/accounts` | JSON, 224 B (34.4), 354 B (49.6 device) | `allAccounts[]` (her biri escape edilmiş JSON içeren bir JSON string'i), `current_max_multi_account_unique_dir_id`; hesap başına `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 ekler: `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` string olarak), `paymentsOnboardedLid` (2.27.2.2'de `X/18L` `AccountsRegistryFile` readJson/writeJson) | found |
| `app_account_switching/active_account` | 34.4 ve 49.6'da 0 B | [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) uyarınca aktif dir id'si | found |
| `modules/usage_log` | modül başına CSV benzeri bir ASCII satırı | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore` literal'i `usage_log`) | found |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | sıkıştırılmış yerel ayar kaynak modülü | 34.4'te `i18n_de`; 49.6 device'ta `i18n_de` ve `i18n_en` | found (adlar) |
| `lib-assets/dso_deps` | 220 B, karışık binary/metin | DSO çözümlemesinin hesaplandığı `/data/app/~~<random>/...` altındaki `base.apk` kurulum yolu | found |
| `lib-assets/dso_lock` | 0 B lock marker'ı | n/a | found |
| `lib-assets/dso_state` | 1 bayt (49.6 device'ta `0x01`) | durum flag'i | found |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 B binary | flag dosyası; `AppModules::*` anahtarları ve `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` `X/0sM` içinde | found (adlar); düzen ham bitset/boolean olarak `inferred` |

DSO adları (`dso_state`, `dso_lock`, `dso_deps`) `X/OeX`, `X/OET`, `X/MUK` içinde literal'dir (2.27.2.2). Bunlar modül sisteminin native-kütüphane dinamik yükleme bookkeeping'idir, kullanıcı verisi değil.

### 8.2 Stok olmayan artifact'lar

| Artifact | Neden hariç | Seviye |
|----------|-------------|--------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | 34.4 capture'ında görülen WAEnhancer Xposed modülü tanılamaları; string'lerin hiçbiri 2.27.2.2 smali veya assets içinde geçmez. Yalnızca yokluk kanıtı: "stok APK'da yok", modla ilgili bir kanıt değil. Bkz. [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | found (yokluk) |

Bunların hiçbiri 49.6 device data root'unda yok ve orada hiçbir mod dosyası gözlenmedi (found).

---

## 9. Crash, ANR ve log buffer'ları

Log dosyaları ve minidump staging'i [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) içinde listelenir (`files/Logs/whatsapp.log` rotation'ı tarihli `.gz`'ye, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Bu taramadan eklemeler:

| Öğe | Gözlem | Seviye |
|-----|--------|--------|
| `cache/Crash Reports/ANR Variations/<hash>` | küçük metin dosyası: 5 virgülle ayrılmış `<hex>-<hex>` token'ı (34.4); 49.6 device'ta hâlâ 92 B'lık dosya mevcut; stack metni veya sembol yok; gruplama anahtarı okuması (yüklemeden önce benzer ANR'lerin tekilleştirilmesi) `inferred` | found (düzen); amaç `inferred` |
| `ANR Variations` kökeni | string 2.27.2.2 smali içinde yok; muhtemelen framework veya native, iddia edilmiyor | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | 34.4'te boş; staging amacı adlardan | found (adlar) |
| WebView `last-exit-info` | WebView düzeyinde temiz-çıkış kaydı (7.2) | found |
| QPL trace'leri | zamanlama marker'ları, crash verisi yok (§3.1) | found |

Crash/ANR dosyalarının JID veya mesaj içeriği taşıyıp taşımadığı incelenmedi (`unknown`). Cihaz log'larının WAM tetiklemeli yüklenmesi (AB string prop 31314, `code:N;code:M`) [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md) içinde.

---

## 10. Falco: `files/falco/`

Falco, Meta'nın ürünler arası istemci event-logging altyapısıdır; WhatsApp APK'sına `libffsingletonmerged.so` içinde gömülüdür (2.27.2.2'de 2,419,144 B; 49.6'da 2,379,240 B; `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version` string'lerine sahiptir; found). Java tarafı yalnızca dizini oluşturur.

### 10.1 WAM ile ilişki (found / inferred)

WAM event'leri Falco'ya `wam_<name>_shadow` / `_shadow_sampled` event'leri olarak yansıtılır; Java logger'ı `X/1fv` bir ada `_shadow` veya `_shadow_sampled` ekler ve `event.logged` loglar (found, 2.27.2.2). Falco'yu "WAM shadow-log'larının geçtiği Android transport/deposu" olarak adlandırmak, adlandırma ve birlikte görülmeden gelen mimari bir `inferred`'dır; uçtan uca kod yolu izlenmedi. Falco WAM dışı event'leri de tutar, dolayısıyla WhatsApp'a özgü değildir (found: yapılandırılmış adlar arasında `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated`). Android'deki `_shadow` konvansiyonunun WAM event sınıflarının `falcoName` alanına kodla bağlı olup olmadığı `unknown` (bkz. [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 `FFLogger.sql` şeması

`.sql` uzantısına rağmen canlı bir SQLite veritabanı. 34.4: SQLite 3.53.2 writer, şema sürümü 4, WAL dahil 11 MB. 49.6 device: SQLite 3.54.1, `user_version` 18, 643 KB + 4.4 MB WAL. 2.27.2.2'de native lib'in `CREATE`/`ALTER` string kümesi 49.6 ile aynıdır (found).

| Tablo | Kolonlar (34.4 DDL) | Rol | Satır 34.4 | Satır 49.6 device |
|-------|---------------------|-----|------------|-------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | logging kimliği/session bağlamı başına bir satır; event'lerin atfedildiği tüm cihaz/session/hesap tanımlayıcılarını taşır | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | loglanan event'ler; payload `extra`/`extra_binary` içinde (incelenmedi) | 95 | 3 |
| `buffer_event` | `event` ile aynı, `debug_token` ve `lane` olmadan | flush öncesi staging | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | TTL'li consent/yetkilendirme claim cache'i | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | hazırlanmış/gönderilmiş upload batch'i (`request_data` = serialize edilmiş payload, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | ifade tabanlı toplama/sampling kısıtları | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | event başına yapılandırma kataloğu | 2,616 | 3,479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | bütünlük checksum cache'i | 1 | 2 |

İndeksler: `event_0` `event(requested_latency)` üzerinde, `collection_constraint_0` `collection_constraint(identities_hash)` üzerinde (34.4); 49.6 device `event_1` ve `event_2` ekler.

49.6 device'taki değişiklikler (found): `event` ve `buffer_event` şu kolonları kazanır: `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` `DEFAULT 0` olarak bildirilir; migration'lar `ALTER` tabanlıdır. `amendment_outbox` bir `FFLogger.sql` tablosu **değildir**: aynı native lib içindeki ayrı bir bladerunner request-stream outbox deposunun string kümesidir (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), 49.6 device DB'sinde yok; bir dosyaya persist edip etmediği `unknown`. Yakınındaki yeni 2.27.2.2 string'leri: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (found; anlamı izlenmedi).

`batch`'in `event`'ten daha hızlı büyümesi (34.4'te 357'ye karşı 95), az event olsa bile session/login bağlamı başına bir `batch` satırıyla uyumludur (`inferred`; kod yolu izlenmedi). `batch` cihaz, family-device, session, hesap ve actor tanımlayıcılarını saklar: yerel telemetrinin kimlik atfı burada yaşar, değerler okunmadı.

### 10.3 `event` tablosundaki event adları

| Capture | Ayrık `event.name` değerleri | Seviye |
|---------|------------------------------|--------|
| 34.4 (11 değer) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | found |
| 49.6 device (2 değer, 3 satır) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | found |

34.4'ün 11 adının tamamı 2.27.2.2 shadow-ad tablosunda (`X/0uR`) literal'dir; `canonical_ent_recovery_primary` ayrıca `X/FRP`, `X/Fir` içinde; `wa_android_storage_monitoring` `X/RHz` içinde; `wam_ts_navigation_shadow` `X/0uR`, `X/Fic` içinde; `wa_pathfinder_android` `X/1gO` içinde (found, 2.27.2.2). Bir 2.27.2.2 cihazının hangi adları tuttuğu `unknown`.

### 10.4 `event_config` kataloğu

| Ölçüt | 34.4 | 49.6 device | Seviye |
|-------|------|-------------|--------|
| Ayrık `event_name` | 2,616 | 3,479 (2,616'nın hepsi korundu, 863 yeni) | found |
| `wam_` içeren | 2,353 (%90) | 2,842 (%82) | found |
| `wam_` içermeyen | 263 (%10) | 637 | found |
| `_test$` önekli | 659 | 659 (değişmedi) | found |

Katalog, istemcinin loglanabilir event'lere dair yapılandırılmış bilgisidir, loglananlar değildir. `_test$` smali'de literal'dir (2.27.2.2'de `X/1fv`, `X/1P6`, `X/0yj`; `X/1fv` içinde bir event adına eklenir; 49.6 sınıfı `X/0oq` içinde `{"", "_test$"}` iki öğeli listenin bir elemanı): bir event-adı öneki varyantı (`inferred`); semantiği (QA, cohort, namespace) `unknown`.

### 10.5 `fflogger_health_counters.bin` ve `hc_v2/`

| Özellik | Değer | Seviye |
|---------|-------|--------|
| Boyut | tam olarak 2,097,152 B (2 MiB), `file(1)` = `data`, magic yok | found (her iki capture) |
| Doluluk | 34.4'te 7,514 sıfır olmayan bayt (%0.36); 49.6 device'ta 3,515 (%0.17) | found |
| Kayıt | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | found (düzen); counter genişliği `inferred` |
| Anahtar biçimi | `<event_or_component>$#<stage>` (ayırıcı `$#`), bazı anahtarlar sonekisiz | found |
| Görülen stage'ler | `event.logged`, `event.persisted`, `event.captured` (49.6'da yeni), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | found |
| Değerler | küçük tam sayılar (örneklenen 1 ila 8) | found (34.4) |
| `hc_v2/` | 49.6 device'ta yeni dizin; paket id'sinin hex'iyle adlandırılmış 56 baytlık bir dosya içerir | found; format `unknown` |

Falco'nun kendi pipeline stage'lerini saymasına benzer okunur (`inferred`): `event.logged` / `event.persisted` / `event.captured` native lib içindedir; `wa:wa_analytics_captured` `X/1fv` ve `WAFalcoLoggerImpl` içinde literal'dir, native içinde değil; `$#` `X/0qC` içinde literal'dir (2.27.2.2). 49.6 dosyasında yaklaşık 100 anahtar sıralı ayrışır. %1'in altında doluluğa sahip sabit 2 MiB'lık buffer, önceden boyutlandırılmış bir tabloyla uyumludur (`inferred`).

### 10.6 Falco'ya komşu pref'ler (yalnızca adlar, 49.6 device)

| Dosya | Anahtarlar |
|-------|------------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | hesap başına `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Falco lib'inde clock-sync damgaları (2.27.2.2 ve 49.6, `strings` diff ile found)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | hepsi yok |
| n/a | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` ekler |

Damgaların HMAC tarzı bir tag'den boot-identity alanlarına geçtiği string yokluğu/varlığından `inferred`; tag'in hâlâ anahtarlı olup olmadığı `unknown`; kod disassemble edilmedi.

---

## 11. Lacrima deney cache'i (`files/lacrima/`)

Bayt düzeni, CRC trailer'ı ve düzeltilmiş big-endian okuması [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md) içinde. Özet ve eklemeler:

| Öğe | Değer | Seviye |
|-----|-------|--------|
| `experiments.bin` | 59 B (34.4 ve 49.6 device, her iki hesap); `experiments.bin.lock` 0 B | found |
| Format (2.27.2.2 reader'ı `X/07J`) | magic `LEXP` (`0x4c455850`), 1 baytlık sürüm = 1, u16 BE giriş sayısı, giriş başına u16 BE ad uzunluğu + ad + tipli değer (byte/short/int/long), CRC32 trailer; "CRC mismatch, deleting experiments file" | found |
| Mevcut flag'ler | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, değerler sıfır | found (34.4 / 49.6) |
| Yan dosyalar | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ `.tmp` varyantları); `experiments.bin.tmp` üzerinden yazım, "Atomic rename failed, falling back to direct write" | found (smali literal'leri) |
| `libmlock.so` (2.27.2.2'de yeni, 42,048 B) | `MLockedFile.mlockBuffer/munlockBuffer`; fallback "Failed to initialize mlocked file, using fallback" ardından "Failed to initialize mapped file" loglar (`X/WaT`, `X/WaS`) | found; "buffer'ı RAM'e sabitler" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4), 163,144 B (2.27.2.2) | found |
| AB prop'larıyla ilişki | amaç benzer (istemci deney cache'i) ama 2 girişli binary blob'a karşı binlerce sayısal kodlu prop; ortak adlandırma veya wire format yok | found (yokluk) / ilişki `unknown` |

---

## 12. `files/app_state/<slot>`: UI navigasyon tombstone'u

| Özellik | Değer | Seviye |
|---------|-------|--------|
| Boyut | tam olarak 2,048 B, null dolgulu metin, magic yok | found (34.4, 49.6 device) |
| Slot adı | 34.4'te `0`, 49.6 device'ta `1`; türetme 2.27.2.2 için izlenmedi | `unknown` |
| İçerik | ilk satır sayısal (reader tarafından atılır), ardından satır sonuyla ayrılmış stage token'ları | found |
| Token'lar (34.4) | `AppInit Resume`, `AppInit End` | found |
| Token'lar (49.6 device) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (devamı) | found |
| Token'lar (2.27.2.2 kodu, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | found |
| Reader | `UiNavigationPersistenceManager` (log: `uitombstone not initialized`), `BufferedReader`, ilk `readLine()` atılır, `\u0000` dolgusu işlenir (49.6'da `X/0Bq` idi) | found |
| 1. satırın anlamı (PID, boot sayacı, diğer) | reader tarafından ayrıştırılmaz; sabit bir sabit olması elendi | `unknown` |

Sabit boyutlu bir crash/yeniden başlatma navigasyon izi gibi okunur (`inferred`).

---

## 13. `files/e2e/`

34.4 taraması: dizin vardı, 0 dosya. 49.6 device: her iki hesapta da **yok**. Hiçbir smali `e2e` adlı bir dizin oluşturmaz (tek `e2e` literal'leri `SendE2eStatusJob` gibi job-türü etiketleridir, found, 49.6). Signal durumu `databases/axolotl.db` içinde yaşar (49.6 device'ta WAL mevcut; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Herhangi bir 2.27.2.2 yolunun `files/e2e/` oluşturup oluşturmadığı yeniden kontrol edilmedi (`unknown`).

---

## 14. Telemetri ve cache'lerin yerelde tuttukları

| Depo | Tutulan veri sınıfları | Saklanan tanımlayıcılar | Seviye |
|------|------------------------|-------------------------|--------|
| QPL trace'leri | istek zamanlaması, AB anahtarları, `doc_id`, operation adı, payload format flag'leri | anahtar kümesinde hesap id'si gözlenmedi (found); AB-anahtar string'leri deney üyeliğini açığa çıkarır | found |
| QPL sampling config | sampling kuralları, AR-efekt kelime dağarcığı, serialize edilmiş auth context | token biçiminde string'ler ve sayısal cihaz/session id'si (34.4) | found (34.4) |
| `cache/voip` | bitrate'ler, RTT, paket kaybı, çağrı süresi, bitiş nedenleri, katılımcı sayıları | hash'li self/peer IP'leri, çağrı başına katılımcı grup id'si | found (34.4) |
| Falco `batch` | kimlik/session bağlamı | device id, family device id, session id, account id, actor id, uid (kolon adları; değerler okunmadı) | found (şema) |
| Falco `event` | shadow-loglanan WAM event'leri + Falco-native event'ler | `trace_id`, `debug_token`, `identities_hash` üzerinden session | found (şema) |
| Falco `claim` | consent/yetkilendirme claim'leri | hash'li principal | found (şema) |
| Health counter'lar | event başına stage sayaçları | yok | found |
| Lacrima | deney flag'leri | `lacrima.xml` içinde `waxl_user_id` anahtarı (yalnızca pref adı) | found (adlar) |
| `app_state` | UI stage izleri | sayısal ilk satır (anlamı `unknown`) | found |
| Ağ cache'leri | DNS girişleri, TLS/QUIC ticket'ları ve PSK sır'ları, component payload'ları | WhatsApp CDN host adları; ticket/PSK sır'ları | found / ticket içeriği için `inferred` |
| `app_account_switching/accounts` | hesap kaydı | hesap başına JID, LID, görünen ad, kullanıcı adı | found (anahtar adları) |

Saklama süresi (kodun veya formatın fiilen sınırladığı şeyler):

| Depo | Sınır | Seviye |
|------|-------|--------|
| `thumb_decoded_cache` | 50 MiB LRU | found |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | 1 MiB sınır | found (2.27.2.2) |
| Falco `claim` | `expires_at` TTL | found (kolon) |
| Health counter'lar | sabit 2 MiB buffer | found |
| `app_state` | sabit 2,048 B | found |
| `experiments.bin` | CRC uyuşmazlığında silinir | found |
| TLS PSK / ticket'lar | ticket başına `ticketLifetime` (RFC 8446 alanı) | found (alan adı) |
| Herhangi bir `cache/` girişi | OS eviction | found (framework semantiği) |
| QPL dosyaları, `cache/voip`, Falco `event` / `batch` / `upload` rotation'ı ve upload sonrası temizleme | belirlenmedi | `unknown` |

---

## 15. Sürüm delta özeti

| Öğe | 34.4 capture | 49.6 device / 49.6 kodu | 2.27.2.2 |
|-----|--------------|-------------------------|----------|
| `cache/` | 5.2 MB, ~35 alt dizin | 14.9 MB, 43 alt dizin | `unknown` |
| watls PSK sınıfı | `WatCache$WsPsk` | `WtCachedPsk`, `certs[]` eklendi | `WtCachedPsk` doğrulandı |
| Bloks `DiskCacheMetadata` | 2 alan | + `responseWallClockTimestampMs` | doğrulandı |
| `app_qpl` config'leri | 4 dosya | 5 dosya; sürüm int'i + Falco directive'i | `qpl_sampling_config_v2.%s` + `_%s` varyant literal'i |
| `cache/voip` | 6 dosya | 3 dosya | string'ler `libwhatsapp.so` içinde doğrulandı |
| `tigon_cache/` | yok | var (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` oluşturur |
| FFLogger | 8 tablo, şema v4 | + clock kolonları, `user_version` 18 | tablo/kolon string'leri 49.6 ile aynı |
| Falco clock-sync | n/a | HMAC tarzı damga string'leri | boot-identity alanları |
| Lacrima formatı | u16 LE olarak okundu | CRC32 doğrulanır, BE | doğrulandı; + `libmlock.so` |
| `accounts` JSON | 6 anahtar | + logout alanları, `paymentsOnboardedLid` | doğrulandı |
| `files/e2e/` | boş dizin | yok | `unknown` |
| WAEnhancer artifact'ları | var | yok | stok smali'de yok |

---

## 16. Temel ayrımlar

| Karıştırmayın | Ayrım |
|---------------|-------|
| Falco ve WAM | WAM event'leri ve TLV wire format'ını tanımlar; Falco, Android'de shadow kopyaların geçtiği Meta çapında logger/depodur (`inferred`). Falco WAM dışı event'leri de loglar |
| QPL ve WAM | QPL = zamanlanmış marker trace'leri + kendi sampling config'i; bağımsız sistemler |
| Lacrima ve AB prop'ları | ikisi de istemci deney cache'i; format, ölçek ve platform kökeni farklı |
| `watls-sessions` ve `tigon_http_client/*_resumption_fizz` | iki bağımsız TLS resumption deposu: WhatsApp'a özgü media-CDN yolu ve ortak Meta Tigon/Fizz stack'i |
| `app_webview/` ve `cache/WebView` | uygulamaya özel Chromium profili ve sistem WebView HTTP cache'i |
| `no_backup/` ve `cache/` | ikisi de yedekten hariç; `no_backup/` evict edilmez, `cache/` edilir |
| `amendment_outbox` ve FFLogger tabloları | outbox ayrı bir bladerunner deposudur, `FFLogger.sql` içinde değil |
| Cihaz capture'ları ve 2.27.2.2 | boyutlar ve içerikler eski build'lerden gelir; 2.27.2.2 kanıtı yalnızca kod/lib string'leridir |

---

## 17. Notlar / sınırlar

Yalnızca statik analiz; burada hiçbir şey çalışma zamanında çalıştırılmadı ve hiçbir trafik yakalanmadı. Tüm cihaz verisi ifadeleri diğer build'lerin (2.26.34.x test kurulumu, 2.26.49.6 device) dosya düzeni taramalarından gelir; yalnızca adlar, boyutlar, anahtar ve kolon adları okundu, hiçbir zaman değerler okunmadı. Taranan verilerde bulunan sır'lar (QPL'e gömülü token'lar, TLS PSK baytları, Tigon resumption blob'ları, Falco tanımlayıcıları, hesap kaydı değerleri) yalnızca konum ve alan adıyla anlatılır, yeniden üretilmez. Obfuscate edilmiş sınıf id'leri (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` ve diğerleri) build başına değişen 2.27.2.2 locator'larıdır, kararlı adlar değildir.

Bu rapor için 2.27.2.2 apktool ağacında `rg` ile yeniden kontrol edilenler: `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk` varlığı. Geri kalan her şey research archive'in 2026-12-30 yeniden doğrulamasından taşınmıştır, yeniden okunmadı.

| # | Bilinmeyen / doğrulanmamış öğe |
|---|--------------------------------|
| 1 | Herhangi bir 2.27.2.2 cihaz düzeni, boyutu, sayısı veya dosya içeriği (2.27.2.2 data root'u yok) |
| 2 | 2.27.2.2'de `cache/watls-sessions` dosya adı ve içeriği (49.6 dizini boştu) |
| 3 | `qpl_sampling_config_v2.*` içindeki marker başına sample rate'ler (Java nesne grafı deserialize edilmedi) |
| 4 | 49.6/2.27.2.2 `app_qpl` config'lerinin hâlâ token string'i gömüp gömmediği |
| 5 | `qpl_sampling_config_v2_%s` varyantının 49.6'ya göre yeni olup olmadığı |
| 6 | QPL trace dosyası rotation/pruning'i; ağ dışı marker'ların yazılıp yazılmadığı; `per_user`'ın her kayıtta görünüp görünmediği |
| 7 | `cache/voip/*.json` içindeki baştaki tam sayının anlamı; `uaqc` açılımı; `call_participants_identifier`'ın geri çevrilebilirliği; voip kayıtlarının bir WAM call event'ini besleyip beslemediği |
| 8 | `tigon_http_client/dns` ve `tigon_cache/dns` alan sınırları; Fizz/mvfst blob'larının gerçek ticket içeriği (yalnızca `inferred`) |
| 9 | Bloks `__disk_metadata`'nın 49.6'da neden 332 B'dan 26 B'a küçüldüğü |
| 10 | `FLOWS_ENTRYPOINT_METADATA_CACHE`'in 2.27.2.2'de sınıf olarak bir `DiskLruCache` olup olmadığı (yalnızca adıyla `inferred`); 49.6 device'ta yokluğu |
| 11 | Sayısal `Profile Pictures/` dosya adı şeması (JID/LID türevi doğrulanmadı) |
| 12 | `cache/Crash Reports/ANR Variations` kökeni; crash/ANR dosyalarının JID veya içerik taşıyıp taşımadığı |
| 13 | `_test$` event-adı önekinin semantiği |
| 14 | Falco `_shadow` konvansiyonunun WAM `falcoName`'e kodla bağlı olup olmadığı; uçtan uca Falco-WAM kod yolu izlenmedi |
| 15 | `collection_constraint` / `upload` kararlı durumu (34.4'te boş) ve `buffer_event` satırları |
| 16 | `amendment_outbox`'ın bir dosyaya persist edip etmediği; yeni 2.27.2.2 outbox string'lerinin anlamı |
| 17 | Falco clock-sync damga tag'inin string değişikliklerinden sonra hâlâ anahtarlı olup olmadığı; kod disassemble edilmedi |
| 18 | `hc_v2/` dosya formatı; health-counter kayıtlarının tam counter genişliği |
| 19 | `app_state` slot adı türetmesi ve 1. satırın anlamı |
| 20 | 2.27.2.2'de herhangi bir şeyin `files/e2e/` oluşturup oluşturmadığı |
| 21 | `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` yedek dahiliyeti (manifest kuralları bu rapor için yeniden okunmadı) |
| 22 | `accounts/<dir_id>/` altında ikincil hesap başına hangi cache dizinlerinin çoğaltıldığı |
| 23 | Değişen 63 lib genelinde cache/telemetri dosyaları için native-lib fonksiyon düzeyi değişiklikler (yalnızca string varlığı kontrol edildi) |
| 24 | Medya cache'lerinin ve `app_webview/` Chromium depolarının içerikleri (içerik hiç açılmadı) |
| 25 | Falco `upload` satırlarının ve QPL trace'lerinin upload yolu, sıklığı ve sunucu tarafı işlenişi (yalnızca istemci depolaması; ağ davranışı belgelenmedi) |

Başlıktaki sürüm 2.27.2.2'dir, çünkü kod düzeyindeki iddialar (adlar, alan listeleri, format ayrıştırma) o build'e karşı kontrol edildi; her cihaz-düzeni iddiası kendi kaynak etiketini korur.
