<!-- src-sha1: 7d95484d908a0bcd011ee3c4dcb3359515112207 -->
# WhatsApp WAM Analitik — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-23
**Kapsam:** Android WAM ("WhatsApp Metrics") telemetrisi — olay modeli (event id'leri, alanlar, kanallar REGULAR / REALTIME / PRIVATE / channel 3), Java loglama pipeline'ı, örnekleme ve event başına ağırlıklar, native runtime (`libwhatsapp.so`), ortak öznitelikler, disk üstü buffer'lar, WAM wire formatı, normal yükleme (`w:stats` IQ), private yükleme (credential IQ + ayrı transport), `wam_daily` ve günlük cron, private-stats id'leri ve rotasyonu, gizlilik işleyişi, özellik bayrakları, dikkat çekici event aileleri, Baileys karşılaştırması, bilinmeyenler

---

## 1. Bu build'de WAM nedir

WAM, istemci tarafı bir metrik pipeline'ıdır: tipli event'ler Java'da oluşturulur (veya native call stats'tan dönüştürülür), örneklenir, bir native runtime'a aktarılır; bu runtime onları `files/wam/` altında saklanan binary buffer'lara serileştirir ve sunucuya yükler. Sadece giden telemetridir. Chat protokolünde hiçbir şey buna bağlı değildir. Tüm ifadeler decompile edilmiş APK'nın (`versionCode 264100600`) statik analizine, `libwhatsapp.so`'nun native string'lerine ve bu build'in bir uygulama veri dizininde bulunan buffer dosyalarının layout'una dayanır. Katmanlar: **found** = kodda veya bir buffer dosyasında okundu, **inferred** = çıkarım yapıldı, **unknown** = statik olarak çözülemedi. Obfuscate edilmiş isimler build'e özgüdür ve 2.26.41.6'da sabit string'lerden (log string'leri, `wam_*` event isimleri, IQ attribute değerleri) yeniden çözüldü.

| Entity | 2.26.41.6 ismi | Rol |
|--------|----------------|------|
| Event temel sınıfı | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`; abstract `getFieldsMap()` (sayısal id'ler), `getFieldsMapForFalco()` (isimler), `getEventNameForFalco()`, `validate()` |
| Örnekleme tuple'ı | `C036300x` | ağırlık kademeleri; `A00` sampler'ın kullandığı ağırlıktır |
| Örnekleme çözücü | `C0Fg` + `C06580Fh` | prefs `field-stats-events-sampling`'ten event başına ağırlık override'ı |
| Logger (WAM runtime facade'i) | `C06650Fo` (`InterfaceC06640Fn`); `C40098Hdb` bunu ve Java Falco logger `C40099Hdc`'yi besler | `CNW` post, `CNI` örneklemeli post, `CXW` flush, `CUj` reset, `CXZ` flush and wait (2500 ms); init `RunnableC29323CoA` case 33'te |
| JNI bridge | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` Java'dan native'e, `jnidispatch*` native'den Java'ya |
| Ortak öznitelikler | `C06590Fi` (`CYl(value, attrId, channel)`), init `RunnableC29340CoR` case 0'da | kanal başına global öznitelikler |
| AB-props handler'ı | `C28894Cgv` | `<props>`'u (`event_code` / `sampling_weight` dahil) parse eder |
| Günlük event | `C0Fp` (`wam_daily`, id 1158) | cihaz ve uygulama durumu |
| Günlük cron | `C28643Ccj` (`WamDailyEventDailyCron`), alarm `BEL`'de (`DailyCronAction`) | `C0Fp`'yi oluşturur ve post eder |
| Call event | `com.whatsapp.fieldstats.events.WamCall` (id 462) | native call stats'tan oluşturulur, `C24895Anr` tarafından post edilir |
| Native runtime | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | buffer'lar, id'ler, yüklemeler |

WAM değil, karıştırılmamalı (bkz. 17): Java tarafındaki Falco shadow logger'ı (`C40099Hdc`, `FFLogger`), `wam-event/<name>` etiketli crash ve log yükleyici, diğer projeler için ACS token'ları ve native call stats'ın kullandığı `fieldstats` kelimesi (`prepare_wa_call_fieldstats`).

WAM içinde taşınan istemci bütünlük sinyalleri (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, öznitelik 6251 ve 10255) [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)'de açıklanmıştır ve burada sadece referans verilmiştir.

---

## 2. Olay modeli

### 2.1 Event sınıfı (`C0Fc`)

Her event türetilmiş bir sınıftır; constructor `super(code, samplingTuple, bufferChannel, psId)` şeklindedir, örn. `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| Üye | Anlamı | Katman |
|--------|---------|------|
| `code` | sayısal event id'si (`wam_daily` için 1158, `wam_login` için 460, `wam_call` için 462, `wam_message_send` için 854) | found |
| `samplingRate` | `C036300x(a, b, c, flag)`, `A02=a, A01=b, A00=b, A03=c` olarak saklanır; sampler `A00 = b` kullanır. Varsayılan `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3, bkz. 2.2 | found |
| `psId` | `-1` = private değil; aksi halde bir private-stats key hash'i, bkz. 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | sayısal field id'den değere (native'e aktarılır) / snake_case isimden değere | found |
| `validate()` | ihlal listesi (`.nonnull` ve benzeri kurallar), bkz. 3.2 | found |
| `serialize(C3T8)` | gövde `throw new NullPointerException("serialize")`; serileştirme native'dir | found |

Alanlar Java boxed tiplerini kullanır (`Boolean`, `Integer`, `Long`, `Double`, `String`). Enum'lar ve timer'lar integer olarak taşınır (yalnızca null / String / Integer / Long / Double / Boolean kabul eden attribute setter'dan çıkarıldı). `wam_daily`'nin 218 sayısal slotu ve 205 isimlendirilmiş slotu vardır (13 sayısal slot sadece null olabilir), bu daha önceki 2.26.35.8 sayımıyla aynıdır.

### 2.2 Kanallar

| `bufferChannel` | Event (parse edildi) | İsim (etiketler çıkarım; Java düz int kullanır) | Katman |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (bir private-stats id'si gerektirir, bkz. 2.3) | found |
| 3 | 8 | anonim realtime private-stats, native log string'lerinde "RTPS" (etiket çıkarım) | found / inferred |

Parse edilen toplam: farklı id'lere sahip 1.008 event sınıfı. Eşleştirme değiştirilmeden native'e geçirilir (`jvidispatchIIIIIOO` channel argümanı 0..3). Başka bir değer `IllegalArgumentException("Unsupported channel type")` fırlatır.

REALTIME event'leri (id'ler): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

Channel 3 event'leri: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01`, kodu iki sabit koda gömülü dizide (`AbstractC38512Gog.A00` 3 id, `A01` 5 id) olmayan bir channel-3 event'ini düşürür. Bu 8 id tam olarak 8 channel-3 event'ine karşılık gelir, dolayısıyla bu build'de kontrol hiçbir şeyi düşürmez (id kümelerinden çıkarım).

### 2.3 Private-stats id'leri (`psId`)

| `psId` (int) | Native profile dosyasındaki key string'i | Rotasyon (gün) | Event sayısı | Katman |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | yok (private değil) | – | 832 (regular + realtime) | found |
| `0` | `none` (global buffer 6005 `none` string'ini tutar) | – | 94 (86 private + 8 channel 3) | found; "none" eşlemesi çıkarım |
| `113760892` | `default_ps_id` | hiçbir zaman (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | hiçbir zaman (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

Key string'leri ve rotasyon günleri sekiz `WAMMetadataPSIDProfile-*` dosyasından (bkz. 6.3) okundu, event sayıları event sınıflarından alındı.

### 2.4 Katalog genelinde ağırlıklar

Event başına etkin şema ağırlığı `A00` (event 1/ağırlık olasılıkla tutulur ve ağırlık event ile birlikte saklanır):

| Ağırlık | Event sayısı | Tipik üyeler |
|--------|--------|-----------------|
| 1 (her zaman) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, `DEFAULT_SAMPLING_RATE` üzerindeki tüm event'ler (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

Ağırlık bir özellik anahtarı değildir: sunucu bunu event başına override edebilir (8.2). Build-sabit ağırlığa sahip bir event sınıflandırılmadı.

---

## 3. Java loglama pipeline'ı

### 3.1 Post yolu

`CNW` = `CNI(event, null, false)`: ağırlığı çöz (8.1), channel-3 allowlist'ini çalıştır (`A01`), sonra WAM executor'ında (`C06600Fj.A01`) `X.1Fc` runnable'ını çalıştır:

| Adım | Davranış | Katman |
|------|-----------|------|
| Runtime latch | `C06650Fo.A0K` (`CountDownLatch`), ortak öznitelikler başlatılana kadar executor'ı bloklar ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| Validasyon | `event.validate()` sadece kanal 0 ve 1 için çalışır (validasyon event sınıfı `C40251kT` için değil). Her ihlal bir `wam_wam_validation_error_event` (id 5560) olur; suçlu event kodu, rastgele bir session değeri ve `;` ile birleştirilmiş kural parçaları içerir | found |
| Logger modları (`A04`) | `3`: yapılandırılmış bir kümedeki kodlar için reflection ile `traceIdInt` (rastgele 64-bit) yazar; `10`: `C06630Fm`'den geçen event'ler için (Falco migration batch 1..16, bir deny list'te değil) `dedupKey` (rastgele 64-bit) yazar; `1` / `3`: ayrıca bir Falco event'i (`_test$<name>` / `<name>_shadow`) post eder | found |
| Dispatch | kütüphanenin yüklü olduğundan emin olduktan sonra `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)` | found |
| Log yükleme tetikleyicisi | AB string prop **31314** `"code:N;code:M"` tutar; post edilen kod için `Random.nextInt(N)==0` olursa, crash ve log raportörüne `wam-event/<falco name>` etiketiyle cihaz loglarını yüklemesi istenir. Bu, WAM buffer'ını değil, logları yükler | found |

`dedup_key` ve `trace_id_int`, event şemasının alanlarıdır (`wam_login`, `wam_app_launch`, `wam_message_send`'de mevcuttur); event başına rastgeledir ve kullanıcı tanımlayıcısı değildir (generator'dan çıkarım).

### 3.2 Validasyon kuralları

`C0Fp`'de (`wam_daily`) `ai_widget_installed` alanı her zaman bir ihlal olarak raporlanır çünkü onu destekleyen bir Java üyesi yoktur (kural `daily .nonnull`), üyesi null olduğunda `default_after_read_enabled` de aynı şekilde. Sonuç (çıkarım): kanal 0'daki her günlük event aynı zamanda validasyon event'leri (id 5560) üretir.

### 3.3 Flush ve yaşam döngüsü tetikleyicileri

| Tetikleyici | Çağrı | Native işlem | Katman |
|---------|------|-----------|------|
| Bağlantı handler'ı bağlandı | `C0A4.BvO` -> `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| Bağlanıyor / bağlantı kesildi | `BvP`, `BvQ` -> `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| Offline mesaj işleme tamamlandı (`XmppStateManager/offlineProcessComplete`, ayrıca `C0A2.A07`'yi temizler) | `BvR` -> sadece AB prop **9654** ise `CXW(false)` | `jvidispatchIO(10, ctx)` (aktif buffer'ları flush eder) | found |
| Açık flush | `Bba()` -> `CXW(true)`; `CXZ()` en fazla 2500 ms bekleyip flush eder | `jvidispatchIO(10, ctx)` | found |
| Call sonu | `C24895Anr.A02` `WamCall`'ı post eder, sonra call işaretliyse veya AB prop **16047** ise `Bba()` | flush | found |
| Yeniden kayıt / hesap kaldırma | `C25100xS` ("RegistrationManager/reregister/rm-me") -> `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

State argümanı 0/1, XMPP bağlantı durumunun native transport'lara yansımasıdır (log string "wameta/transport/status - %d"). 0 = bağlı anlamı callback eşlemesinden okunur, native koddan değil (çıkarım). `C0A2.A04` durumları: 1 bağlanıyor, 2 bağlandı, 3 bağlantı kesildi, 4 durduruldu; `A07`, bağlantıdan offline işleme tamamlanana kadar true'dur, dolayısıyla `A0N()` "bağlı ve offline mesajlar henüz boşaltılıyor" anlamına gelir.

### 3.4 JNI yüzeyi

| Yön | İmza | Amaç | Katman |
|-----------|-----------|---------|------|
| Java'dan native'e | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | runtime init (log "WAJContextInitWAMRuntime"), bkz. 4 | found |
| Java'dan native'e | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | event loglama | found |
| Java'dan native'e | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / int, long varyantları | ortak öznitelik ayarı (null, string, boolean, double, integer) | found |
| Java'dan native'e | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | bağlantı durumu / flush / reset | found |
| Java'dan native'e | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | credential IQ'sunun sonucu (başarısızlıkta hepsi null) | found |
| Native'den Java'ya | `jnidispatchIO(6, byte[])` | bir regular buffer'ı `w:stats` IQ olarak gönderir, `result` üzerine 1 döner | found |
| Native'den Java'ya | `jnidispatchIO(7, byte[32])` | `privatestats` credential isteğini gönderir | found |

---

## 4. Runtime başlatma

`RunnableC29323CoA` case 33, bir config map oluşturur ve native init'i bir kez çağırır. Yol `<filesDir>/wam`'dir.

| Config anahtarı | AB prop | Tip | Olası anlam | Katman |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | Android platform id'si | found |
| `beacon_probability` | **6977** | int | event başına native "beaconing" durumu için olasılık (`WAMBeacon`) | found; anlamı çıkarım |
| `storage_size` | **9822** (x 1024) | long | buffer depolama üst sınırı (KiB'den byte'a); native "no-enough-storage" loglar ve event'leri düşürür | found; birim çıkarım |
| `buffer_timeout` | **12399** | int | buffer rotasyon zamanlayıcısı | found; anlamı çıkarım |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | yükleme throttling'i ve muaf liste | found; anlamı çıkarım, format bilinmiyor |
| `enable_extra_logging` | **14310** | bool | ayrıntılı native loglama | found |
| `enable_ps_upload_v2` | **15205** | bool (sadece açıkken) | private transport'ta native "beginning upload v2 logic" | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (sadece açıkken) / string | `WAGAggregation`'ı kuralları ile etkinleştirir | found; format bilinmiyor |

Aynı çağrı `C25810yb` tarafından oluşturulan bir `networkSession` nesnesi alır; native HTTP wrapper'larının bunu kullanımı çıkarımdır. AB prop'ların varsayılanları sunucu tarafından sağlanır ve çözülmedi.

---

## 5. Ortak (global) öznitelikler

Global öznitelikler `RunnableC29340CoR` case 0 tarafından `C06590Fi.CYl(value, attrId, channel)` üzerinden, kanal 0..3 ile yazılır. Bir yardımcı dördünü de tek seferde ayarlar; diğerleri sadece 0 ve 1'i ayarlar. Bu nedenle private kanallar (2, 3) azaltılmış bir küme alır.

| Attr id | Değer kaynağı | Kanallar | Katman |
|---------|--------------|----------|------|
| 3 / 5 | `TelephonyManager.getNetworkOperator()`'dan parse edilen MNC / MCC (5 veya 6 hane, sadece GSM) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | platform kodu `2` / platform kodu `2` / sabit `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (AB prop **12637** ile atlanır) / uygulama sürümü `2.26.41.6` / `true` (beta bayrağı çıkarım; bu beta APK'da sabit kodlanmış) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / bir cihaz string'i (çözülmedi) | 0 1 | found |
| 655 / 689 / 2617 | cihaz bellek ve sınıf metrikleri (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found; isimler çıkarım |
| 4473 | AB config anahtarı (son `<props>` yanıtından `ab_key`, her AB güncellemesinde yeniden ayarlanır) | 0 1 | found |
| 5029 | virgülle birleştirilmiş AB deney exposure id'leri (`BxP`); AB prop **31830** ile `ab-props` ve `ab-private-abprop`'un birleştirilmiş bir haritası | 0 1; ayrıca bir private buffer'da (channel 2) da bulunur | found |
| 6251 / 10255 | uygulama imza kontrolü / Play installer bayrağı | 6251: 0 1 2 3; 10255: 0 1 | found, bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | çeşitli uygulama durumu değerleri (12027 hesap durumu nesnesinden boolean, 707 `primary_platform_name` sadece 12027 true olduğunda, 13293 = AB prop **3664**, 15611 WASafe sabiti (bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)), 7335 init hook'ları çalıştıktan sonra `true`) | çoğunlukla 0 1; 13293 dört kanalda da | found; anlamları çıkarım veya bilinmiyor |
| 47 | commit zamanı, int32 saniye, native olarak eklenir | tümü | found (buffer dosyası) |
| 6005 | private-stats id değeri (UUID string veya `none`), native olarak eklenir | private buffer'lar | found (buffer dosyası) |
| 2795, 105 / 6833 | native eklenir, sadece regular buffer'lar / `C21730rv`'den değer, sadece kanal 2 ve 3 | 0 / 2 3 | found; anlamları bilinmiyor |

Java tarafından yazılan ortak öznitelikler arasında telefon numarası, JID veya hesap id'si yoktur. Regular transport, üzerinden gönderildiği kimlik doğrulamalı bağlantı ile hesaba bağlıdır (çıkarım, bkz. 9).

---

## 6. Native depolama

`libwhatsapp.so`'dan string'ler (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) ve kurulu bir 2.26.41.6 veri dizininin dosyaları birbiriyle örtüşüyor.

### 6.1 Dizin `files/wam/`

| Dosya | İçerik | Katman |
|------|---------|------|
| `wamt-a-<channel>-0-<seq>` | aktif buffer, 65.559 byte (önceden ayrılmış, sıfırla doldurulmuş); native bir string `wamt-o` rotasyona uğramış buffer'ları ima eder (çıkarım) | found |
| `wam-metadata` | kanal başına sayaçlar içeren `MTD` v4 container'ı; kanal 0 için saklanan sonraki sıra numarası, en yüksek dosya sıra numarasına bir eklenmiş değere eşittir | found; layout çıkarım |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | key hash başına bir private-stats profili (8 dosya görüldü) | found |
| `WAMMetadataPrivateCredential-<n>` | private transport için saklanan credential (`signed_credential`, key, config id; v2, ~120 byte) | found; layout çıkarım |

Dosya adındaki üçüncü sayı bir stream id'sidir (log "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"; örnekte her zaman `0`), sonuncusu buffer sıra numarasıdır.

### 6.2 Buffer dosyası layout'u

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

Değeri listelenen her byte için found; "?" işaretli alanlar bilinmiyor.

### 6.3 Private-stats profili

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78 - 90 byte), layout sekiz dosyanın hepsinden okundu:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

Dosyalardan okunan rotasyon günleri: -1 (`default_ps_id`, `id_pre_metrics`), 1, 7, 30, 30, 30, 90 (bkz. 2.3). Native string'ler işlemleri `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" olarak adlandırıyor ve bozulma kontrolleri yapıyor (`invalid rotationInDays`). UUID, private buffer'ların global 6005'ine giren değerdir. Rotasyonun yerel zamana mı yoksa sunucuya mı bağlı olduğu bilinmiyor.

---

## 7. WAM wire formatı

Gerçek buffer'larda doğrulandı: aşağıdaki tag şemasından yazılan bir decoder, iki buffer'ın (regular ve private) global'lerini ve event'lerini artık kalıntı olmadan parse etti.

### 7.1 Giriş kodlaması

Her giriş `[tag][field id][payload]` şeklindedir.

| Parça | Kodlama | Katman |
|------|----------|------|
| Tag düşük nibble | rol: `0` global, `1` event işaretçisi, `2` field; VEYA `0x04` grup içinde son; VEYA `0x08` field id'si `u8` yerine `u16 LE` | found |
| Tag yüksek nibble | değer tipi: `0x00` null, `0x10` int 0, `0x20` int 1, `0x30` int8, `0x40` int16 LE, `0x50` int32 LE, `0x60` int64 LE, `0x70` float64 LE, `0x80` string (u8 uzunluk), `0x90` string (u16 LE uzunluk), `0xA0` string (u32 LE uzunluk) | int 0/1, int8, int16, int32, string u8 ve u16 için found (tümü buffer'lardan decode edildi); diğerleri şemadan ve Baileys encoder'ından çıkarım |
| Integer'lar, string'ler, byte sırası | en küçük integer formu (0 ve 1 tag'de yaşar); UTF-8 string'ler; her yerde little-endian (stanza codec'i big-endian'dır) | found |

### 7.2 Event işaretçisi

Bir event işaretçisi, event id'sini field id olarak taşıyan rol `1`'dir. Değeri örnekleme ağırlığıdır, buffer'larda pozitif saklanır: şema ağırlığı 20 olan event'ler (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) 20 taşır, ağırlığı 1 olan event'ler 1 taşır (found). Alanlar rol `2` ile takip eder (`0x04` son-alan bayrağı kontrol edilmedi). Öznitelikler değiştiğinde bir global blok (rol `0`) yazılır, bu nedenle global'ler event'ler arasında tekrar eder (commit zamanı 47 birçok kez yeniden yazılır, found).

IQ payload'u 4 ile 126.976 byte arasındadır (9). Bunun offset 24'ten (`WAM` header'ından) itibaren buffer'a eşit olduğu kodla gösterilmemiştir; layout'tan ve Baileys'in aynı header'ı göndermesinden (15) çıkarılmıştır.

---

## 8. Örnekleme ve event başına ağırlıklar

### 8.1 Çözümleme (`C0Fg.A00`, basitleştirilmiş)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

| Öğe | Değer | Katman |
|------|-------|------|
| Yerel override'lar | prefs dosyası `field-stats-events-sampling` (key = event kodu) ve `app_launch_event_sampling_weight` (event 1094); ağırlık 1 her zaman tutulur | found |
| Native guard | "wameta/logger event weight exceeds max, dropped"; sınır native'dir | found; değer bilinmiyor |
| Call başına örnekleme | `WamCall`: event'in `logSampleRatio` alanı (id 1120) ağırlığa karar verir, `new C036300x(i, i)` | found |

### 8.2 Sunucu teslimatı (AB props yanıtı)

`C28894Cgv.CFS`, AB-props sonucunu (`<props>` node'u) işler. Her `<prop>` çocuğu ya bir config prop'u ya da bir event örnekleme girişidir:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

`hash` boş değilse örnekleme prefs'leri temizlenir ve tüm `event_code`/`sampling_weight` çiftlerinden yeniden yazılır; girdi 1094 ayrıca `app_launch_event_sampling_weight`'i yazar (ve yokken kaldırır). Yani sunucu event başına ağırlıkları kontrol eder, ve ağırlıklar her event ile birlikte geri gönderilir, böylece sunucu sayıları ölçeklendirebilir (alanın event ile birlikte gitmesinden çıkarım; sunucu kullanımı bilinmiyor).

Sunucu dolayısıyla WAM'ı AB props, örnekleme ağırlıkları ve private credential üzerinden şekillendirir; yükleme IQ'sunun kendisinde hiçbir şey gönderilmez (IQ sadece `result` alır).

---

## 9. Normal yükleme (`w:stats`)

Native, `JniBridge.jnidispatchIO(6, bytes)`'i çağırır. Java şunu oluşturur ve gönderir:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| Öğe | Değer | Katman |
|------|-------|------|
| Transport | normal kimlik doğrulamalı chat stream'i (`C10140Tq`), herhangi bir IQ ile aynı | found |
| `t`, sınırlar, timeout | `t` = geçerli unix saniye (sadece 1.577.865.600..4.102.473.600 aralığında eklenir); payload 4..126.976 byte'a karşı kontrol edilir; IQ timeout'u 32.000 ms (senkron bekleme) | found |
| Başarı | yanıt attribute'u `type == "result"` -> muhasebe `C0VI.A02(len, 32)`, 1 döner | found |
| Başarısızlık | başka bir tip veya kesinti -> log "FieldStatsXmppImpl/error sending fieldstats IQ", 0 döner (yeniden denemelere native karar verir; "_WAMTransportManagerUploadFailedPermanently" mevcuttur) | found |
| Çağrı sırasında ertelendi | AB prop **15507** açık değilse, veya çağrı bir grup çağrısıysa ve AB prop **468** açıksa, aktif bir çağrı varsa log "WamJniBridge/upload postponed" ile 0 döner | found (decompiler akışı, grup bayrağının varsayılanı false kabul edildi) |
| Offline işleme sırasında ertelendi | `C0A2.A0N()` (bağlı ve offline mesajlar henüz boşaltılmamış) ise ve AB prop **9654** açıksa 0 döner; 9654 kapalıyken IQ gönderilir | found |
| Hesap bağlantısı / sıkıştırma | payload'da hesap id'si yok, sunucu kimlik doğrulamalı session'ı görür; Java yolunda sıkıştırma yok | çıkarım / found |

Aynı prop 9654, `offlineProcessComplete`'teki flush'ı da etkinleştirir (3.3). Birlikte: 9654 açıkken, yüklemeler offline mesaj kuyruğu boşalana kadar bekler ve o anda bir flush çalışır (iki çağrı noktasından çıkarım; ertelenen bir denemeden sonraki yeniden deneme zamanlaması native'dir ve bilinmiyor).

---

## 10. Private yükleme

Private kanallar (2 ve 3) `w:stats` olarak gönderilmez. Native `WAMTransportPrivate`, anonim bir credential ile ayrı bir HTTP transport'u (`WCIHTTPImpl`) üzerinden yükleme yapar. Aşağıdakilerin tümü native log string'lerinden ve Java credential handler'ından gelmektedir.

### 10.1 Credential isteği

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| Parça | Detay | Katman |
|------|--------|------|
| Gönderen | `JniBridge.jnidispatchIO(7, byte[32])`; IQ tracker'daki hata kodu 239, timeout 32.000 ms | found |
| Yanıt (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`; üç byte dizisi `jvidispatchIOOOO(4, ctx, ...)` ile native'e aktarılır; hatada veya yanıt yoksa native null alır | found |
| Telemetri | durum 3 = başarısızlık, 1 = başarı ve geçen süreyle event 2242 `wam_sign_credential` (regular kanal) | found |
| Doğrulama ve saklama | native string'ler "Invalid signature received from server", "fails validation" (istemci imzayı doğrular); `WAMMetadataPrivateCredential-<n>`'de saklanır, 401'de yenilenir ("send failed, renew credentials") | found |
| Şema | kör (blinded) istek, imzalı yanıt, ACS public key: anonim bir credential, dolayısıyla credential private yüklemeleri hesaba bağlamaz | çıkarım |

Ayrı, genel bir gönderici `C1N8`, diğer ACS projeleri için aynı namespace'i `<sign_credential version="2">` ve `project_name` ile kullanır (prefs `acs_token_*`); bu WAM yolu değildir.

### 10.2 Yükleme

| Öğe | Detay | Katman |
|------|--------|------|
| Endpoint'ler | native log'lar "url/received", "fetch_endpoints/custom_endpoints - got endpoints: %d", "invalid_ps_endpoint, ignoring"; Java'da veya `libwhatsapp.so`'da URL literal'i yok | found; listenin kaynağı bilinmiyor |
| Hata işleme ve zamanlayıcı | "try next endpoint", "have next credentials", "401, no more endpoints"; transport zamanlayıcısı ("timer/started - interval: %.1f seconds") "connection_ready"'de başlar, "connection_unavailable"'da durur | found; aralık bilinmiyor |
| Realtime private | event başına buffer'lar: "create_buffer/realtime/buffer-created ... event id", "sendsingleeventimpl/realtime" | found |
| Header'lar, body framing, sıkıştırma | görünmüyor | bilinmiyor |

Mod 9'daki Falco logger `C40099Hdc`, kendi yolundan channel 2 veya 3 ya da bir psId'ye sahip event'leri düşürür ve bunları `wa:dropped_private_stats` olarak sayar (found), dolayısıyla private event'ler bu logger'a tekrar kopyalanmaz (çıkarım).

---

## 11. `wam_daily` ve periyodik event'ler

Event id 1158, Falco adı `wam_daily`, kanal 0, ağırlık 1, 218 sayısal / 205 isimlendirilmiş alan. Root, emulator, özel-ROM ve mod-client alanları için bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); burada sadece altyapı kaydedilmiştir.

### 11.1 Zamanlama (found)

| Parça | Detay |
|-------|--------|
| Alarm | `BEL.A01`: bir sonraki yerel gece yarısı + rastgele jitter `nextInt(AB prop 5529)` (birim `C20D.A02` ile dönüştürülür), aksiyon `com.whatsapp.action.DAILY_CRON` |
| Yakalama (catch-up) | aksiyon `com.whatsapp.action.DAILY_CATCHUP_CRON`, "last_daily_cron" bugünden değilken her 15 dakikada bir tekrar denenir |
| Koruma | cron bugün zaten çalıştıysa "too frequent" ile atlanır (pref `last_daily_cron`); bir chat transfer işlemi sürerken tüm cron'lar atlanır; mesaj deposu hazır değilken ona gereksinim duyan cron'lar atlanır |
| Executor | bir DI kümesi `InterfaceC29983D2n` cron'ları üzerinde iterasyon yapar (`Bo5`); `C28643Ccj` (tag `WamDailyEventDailyCron`) sadece `anonymousClass091.BS3()` olduğunda çalışır (hesap durumu, anlamı çözülmedi) |

### 11.2 Doldurma

`C28643Ccj.Bo5`, `new C0Fp()` oluşturur, bir DI kümesindeki her populator üzerinde `C4k(C0Fp)` çağırır (28 dosya bir `C4k(C0Fp)` populator'ü tanımlar), sonra varsayılan şema ağırlığıyla `CNW(c0Fp)` çağırır. Cihaz-bayrağı populator'ü bu build'de sadece smali olarak mevcuttur (`smali_classes7/X/Cdt.smali`; decompiler bunda başarısız olur) ve pref `last_daily_event`'i (duvar saati ms) okur ve yazar, `time_delta_since_last_event`'i atar. Decompile edilmiş dal, delta'yı sadece 0'dan 1'e değiştirir, dolayısıyla bu alan için bir birim veya periyot iddiası yapılmamaktadır. `last_daily_event` zamanlayıcı değildir (11.1'deki alarmdır).

Aynı cron, sadece Falco'ya giden bir `wam_daily_permission` event'ini (örneklenmiş) de üretir: kişiler izin durumu, galeri izni, kamera / ses-kaydı / kaba ve ince konum izinleri, OS bildirim ayarı, adres defteri boyutları, opsiyonel thread sayıları (AB prop **25576**) ve `profile_photo_is_set` (AB prop **34207**), `os_version` (found).

### 11.3 Diğer periyodik event'ler

Diğer uygulama-başlatma ve periyodik event'ler: 1094 `wam_app_launch` (ağırlık `app_launch_event_sampling_weight` ile override edilebilir), 3300 `wam_ps_app_launch` (private, `id_pre_metrics`), 3178 `wam_clock_skew_difference_t` (private, `id_ttl_90_days`), `*_daily` ailesi (5798 `wam_reaction_daily`, 3680 `wam_polls_daily_stats`; tetikleyiciler çıkarım).

### 11.4 Alan sayısı güncellemesi ve `sg_*` keystore-göç bloğu (2.26.45.10'da yeni / 2.26.47.6'da yeniden doğrulandı, found/unknown)

§11'deki 218/205 alan sayısı, `C0BR` sınıfının 2.26.35.8'deki haliydi. Aynı event sınıfının (id 1158, Falco `wam_daily`, örnekleme `(1,1,1,false)`, kanal 0, psId -1 — tümü değişmedi) iki sonraki yeniden çıkarımı, şemayı önemli ölçüde büyüttü:

| APK sürümü | Sınıf | Wire alanları (`getFieldsMap()`) | Falco alanları (`getFieldsMapForFalco()`) | Öncekine göre yeni wire id'leri | Kaldırılan |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, üst sınıf `C0EN`) | 319 | 296 | 1 (365) | 0 |

(found — her bir `research/<version>/field-catalog.json` çifti arasındaki doğrudan id kümesi diff'leri, ve 2.26.47.6'da tam jadx ağacı üzerinde bir `linkedHashMap.put(` grep'i: 319 wire put, 296 Falco put)

**Temiz çözülmüş yeni id'ler:**

| wam_id | Falco adı | Java alanı | Tip | İlk görüldüğü yer |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | 2.26.45.10'dan beri etkisiz (aşağıya bkz.) |

**id 267/268 — `sg_*` bloğunun parçası olmayan ayrı, ölü wire çifti (found).** 100 yeni 2.26.45.10 id'sinden ikisi, "temiz çözülmüş" çift (264-265) ile `sg_*` bloğu (269-364) arasına düşer ve hiçbirine ait değildir: `wam_id` 267 ve 268 sadece wire'da bulunur (`falco_name: null`, Java alanı yok) ve brain'in kendi katalog aracı tarafından, daha önce belgelenmemiş mevcut id'ler **207** ve **208** ile birlikte ayrı bir 4-id/2-isim belirsiz grupta toplanır — aday Falco isimleri `webc_contacts_table_size` ve `webc_filtered_contacts_size` (4 id için 2 isim, `sg_*` bloğunun 97'ye-92 farkıyla aynı giderilemez-belirsizlik şekli, ama keystore-göç alt sistemiyle paylaşılan bir anahtarı olmayan ayrı bir grup). Tablonun "100 yeni id" rakamını uzlaştırmak: 264-265 (2, çözülmüş) + 267-268 (2, bu ölü-wire çifti) + 269-364 (96, aşağıdaki `sg_*` bloğu) = 100.

**`sg_*` keystore-göç bloğu (id 269-364, found):** 2.26.45.10'daki kalan 96 yeni wire id'si, güvenli-credential/Android-Keystore göç alt sistemi için `sg_*` önekli bir telemetri bloğudur: `auth_token`/`package_key`/`request_token`/`sciek` credential'ları için mevcudiyet/göç-durumu sayaçları (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`), aralık başına keystore işlem-hata sayaçları, ertelenmiş-göç dispatch sayaçları ve `sg_credential_*` envanter/snapshot sağlık göstergeleri (örn. `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). 96 id'nin ve 91 `sg_*` Falco isminin hepsi kaynakta tek tek mevcuttur (found); blok, 2.26.45.10 ve 2.26.47.6 arasında byte-byte aynıdır, yani bu aralıkta değişmemiştir (found).

**id 173 / `show_meta_ai_button_setting` ayrı durumu (found, sürümler arası kimlikle):** 2.26.35.8'de bu temiz bir çiftti (`wam_id 173` <-> Java alanı `A0h`). 2.26.45.10'dan itibaren `A0h`, wam_id 172'ye (`secret_code_active`) yeniden atanmıştır, id 173 ve `show_meta_ai_button_setting` ismi yeni `sg_*` bloğuyla aynı kaynak bölgesinde doldurulmamış (etkisiz, kaldırılmamış) halde kalır — sınıf içi bir referansla değil, sürümler arası kimlikle doğrulanmış bir çift olarak geri kazanıldı.

**Çözülmemiş: `sg_*` bloğu içinde 97'ye-92 id/isim eşleştirmesi.** id-173 ayrı durumu çıkarıldıktan sonra, çapa aralık **96 ardışık yeni wire id'si (269-364, bildirim/tahsis sırası) karşısında 91 yeni `sg_*` Falco ismi (katı alfabetik sıra)** — 5'lik bir fark, 2.26.47.6'da temiz bir tam proje jadx decompile'inden bağımsız olarak yeniden türetildi (2.26.45.10 tek-sınıf yeniden birleştirme yöntemini nedeni olmaktan çıkararak). İki sıralama, `LX/0Tk;` veya üst sınıfı `C0EN` içinde ortak bir anahtar paylaşmaz (2.26.47.6'da tamamen okundu: sadece `code`/`samplingRate`/`bufferChannel`/`psId` ve dört abstract map/serialize metodu, bir field-id arama tablosu yok) — pozisyonel eşleştirme burada metodolojik olarak sağlam değildir. Bu, bu sınıfta zaten var olan bir ölü-wire-id örüntüsüyle (id 49, 64 ve 14-id'lik bir aralık, her biri sıfır Falco karşılığıyla sadece wire'da) uyuşur, dolayısıyla en makul okuma, `sg_*` aralığındaki 96 id'den 5'inin sadece wire'da olmasıdır — **ama hangi 5 tanesi bilinmiyor**, bu sınıftan veya üst sınıfından tek başına kurtarılamaz. Bunu çözmek, uygulamada başka bir yerde field-id metadata'sını tutan herhangi bir sınıfın (varsa) daha kapsamlı bir decompile'ini ya da canlı yakalanmış bir `WamDaily` wire payload'unun kendi Falco payload'u ile aynı event örneği için korelasyonunu gerektirir — ikisi de bu statik, tek-event geçişinin kapsamı dışındadır.

Kanıt: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`, `research/2.26.35.8/{analysis.md,field-catalog.json}`, `research/2.26.45.10/{notes.md,field-catalog.json}`, `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. Gizlilik işleyişi

| Yön | Bulgu | Katman |
|--------|---------|------|
| Toplu veride sabit id'ler | Java tarafından yazılan ortak öznitelikler arasında JID veya telefon numarası yok; `dedup_key` ve `trace_id_int` event başına rastgele; regular kanal üzerinden gittiği stream ile kimlik doğrulamalıdır | found / inferred |
| Private-stats id'leri | `WAMMetadataPSIDProfile-*`'te key başına UUID, private buffer'larda global 6005; rotasyon 1, 7, 30, 90 gün veya hiçbir zaman | found |
| Anonim credential | private yüklemeler için sunucu tarafından imzalanmış kör (blinded) token (10.1) | found; bağlantısızlık çıkarım |
| Hashlenmiş ve düz id'ler | hashlenmiş-id alanları mevcut (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`; hash fonksiyonu izlenmedi); JID-tipli string'ler de mevcut (`reported_jid`, `e2e_sender_jid`; loglamadan önce hashleme izlenmedi) | found (isimler), unknown |
| Reset | hesap kaldırma ve yeniden kayıt native reset'i çağırır (`jvidispatchIO(12)`); bununla PSID profillerinin reset edilmesi gösterilmemiştir | found / unknown |
| Kullanıcı opt-out'u | WAM'ı devre dışı bırakan bir ayar, string veya bayrak bulunmadı; kaynaklardaki tek onay-benzeri string destek diagnostiği ile ilgilidir. Aranmayan kod yollarında bir ayar mevcut olabilir | unknown |
| Sunucu kontrolü | event başına ağırlıklar (8.2), AB props (13), `throttling_*` ve `beacon_probability` config'i (4); algoritmalar native'dir | found; unknown |

---

## 13. Özellik bayrakları (yukarıdaki kod yollarında okunan AB props)

| Prop | Tip | Kontrol ettiği |
|------|------|------|
| **9654** | bool | offline-işleme tamamlandığında flush (3.3); offline mesajlar boşaltılırken yükleme ertelenir (9) |
| **15507** / **468** / **16047** | bool | çağrı sırasında yükleme ertelenmez / grup çağrısı sırasında / call event'lerinden sonra flush |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | karışık | runtime init config anahtarları (bölüm 4) |
| **31314** | string | event kodu başına log-yükleme tetikleme oranı `"code:N;..."` |
| **5529** | int | günlük cron jitter'ı |
| **12637** | bool | OS sürümü, üretici ve companion öznitelikleri (15, 287, 21, 12027, 707) atlanır |
| **31830** / **25576** / **34207** | bool | öznitelik 5029'da birleştirilmiş private AB listesi / opsiyonel `wam_daily_permission` alanları |
| **34494..34507, 35169, 35170** | – | `AbstractC38513Goh.A01`'de dizi (16 id, Falco migration batch'leri 1..16 ile aynı sayıda); kullanımı çıkarım |

Tüm değerler sunucu tarafından atanır; varsayılanlar çözülmedi.

---

## 14. Dikkat çekici event aileleri

İsimler Falco isimleridir; id'ler ve kanallar event sınıflarından alınmıştır. Alan listeleri `getFieldsMapForFalco()`'nun isimlendirilmiş alanlarıdır.

### 14.1 Mesajlar

| Event | id | Ch / ağırlık | Dikkat çekici alanlar |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 alan: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`, geçicilik (ephemerality), düzenleme/geri alma, bot ve private-AI alanları |
| `wam_message_receive` | 450 | 0 / 20 | 58 alan: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`, sticker ve kartvizit alanları |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | private (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 Çağrılar

`WamCall` (id 462, kanal 0) native stats'tan oluşturulur (`ConvertFieldStats`, "can not construct com/whatsapp/fieldstats/events/WamCall") ve yaklaşık 1.700 isimlendirilmiş alana sahiptir (Falco map'inde 1.716 `put` noktası). `WamJoinableCall` id 2572'dir. Örnekleme `logSampleRatio` (alan 1120) ile yapılır, event call sonunda flush edilir (3.3). Diğer call event'leri: 2582 `wam_call_stanza_receive` (ağırlık 1000), 3452 `wam_call_critical_events`, 4568 `wam_call_user_journey`. Çağrı sinyalleşmesinin kendisi [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md)'dedir.

### 14.3 Giriş ve kayıt

| Event | id | Alanlar |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 slot); bkz. [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | init zamanlamaları (`contacts_sync_t`, `groups_init_t`, `total_t`); `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`, profil fotoğrafı ve izin alanları dahil 30 alan |
| `wam_account_encryption_attestation` | 8164 | isim attestation sonucunu ima ediyor (çıkarım); bkz. [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 Spam, rapor, engelleme

Akışlar [WA_REPORTING.md](WA_REPORTING.md) ve [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)'de (`wam_wfacp_ban_action`, id 5028); WAM tarafı:

| Event | id | Kanal | Alanlar |
|-------|----|------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | gönderen tarafı varyantları |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | işletme şablonu engelleme nedenleri |

### 14.5 Deneyler

`wam_wefr_client_exposure` (id 5504, realtime), `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily` ile exposure'ı loglar. Bir kullanıcı LID alanı taşır (found; sunucu kullanımı bilinmiyor). `wam_ui_action_real_time` (2098, ağırlık 10) sadece `chatd_internet_connectivity` ve `dedup_key` taşır.

---

## 15. Baileys (`baron-baileys-v2`, kaynağına karşı karşılaştırıldı)

Baileys, WAM buffer'larını Android istemcisiyle aynı IQ ile gönderir.

| Yön | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | Android 2.26.41.6 | Katman |
|--------|--------------------------------------------------------|-------------------|------|
| Yükleme stanza'sı | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | aynı | found her ikisi için |
| Header | `"WAM"`, versiyon byte'ı 5, byte 4 = `1`, pozisyon 5'te `u16 BE` sıra numarası, pozisyon 7'de kanal `0` | `"WAM"`, versiyon 5, byte 4 = `0`, pozisyon 29'da `u16 LE` sıra numarası, pozisyon 31'de kanal (önünde bir `WMT` container'ı olan dosyada) | found her ikisi için |
| Değer kodlaması | tag'de `0/1`, int8, int16/int32 LE, float64 LE, u8/u16 LE/u32 LE uzunluklu string'ler, geniş id bayrağı `0x08` | aynı bit'ler | found her ikisi için |
| Event ağırlığı | `-weight` olarak yazılır | buffer dosyalarında pozitif saklanır | found her ikisi için |
| Kanallar, flush | sadece regular; 30 saniyede bir ve login sonrası flush, başarısızlıklar sadece loglanır | 0..3; native rotasyon ve transport'lar | found |

Sıra byte sırası ve ağırlık işareti farkı bu rapor tarafından kanıtlanmış bir hata değildir: Android disk üstü dosyalarının native transport'un yüklediği byte'lara eşit olması gerekmez ve sunucunun parser'ı gözlemlenmedi. Burada okunan chat kod yollarının hiçbiri WAM durumunu beklemez; sunucunun eksik veya alışılmadık bir yüklemeye tepki verip vermediği bilinmiyor (19).

---

## 16. Hata durumları

| Belirti | Neden | Düzeltme / not |
|---------|-------|------------|
| Event buffer'larda eksik | ağırlık zarı başarısız (1-in-N), channel-3 allowlist'i, depolama üst sınırı, native "weight exceeds max", "have to drop event" | ağırlığı 2.4'te ve AB props'ları 8.2, 4'te kontrol et |
| Günlük event validasyon event'leri üretiyor | her `wam_daily` için `ai_widget_installed` kuralı başarısız (3.2) | bu build'de beklenen davranış |
| "WamJniBridge/upload postponed" | 15507 / 468 olmadan aktif çağrı, veya 9654 ile offline kuyruk hâlâ boşalıyor | geçici; native yeniden dener (çıkarım) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | IQ hatası, timeout (32 s) veya kesinti | native yeniden deneme / kalıcı başarısızlık yolu |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | native yaşam döngüsü sırası | Java `A0K`'yi bekler; terminate bir native durumdur |
| Private yükleme 401 ile başarısız olur | credential reddedildi | `privatestats` IQ ile yenile (10.1) |

---

## 17. Önemli ayrımlar

| Çift | Fark |
|------|------------|
| WAM vs Falco | WAM event'leri native runtime ve buffer'lardan geçer; Java Falco logger'ı (`C40099Hdc`, `FFLogger`), aynı event sınıflarını Falco adıyla yeniden kullanan paralel bir yoldur. Falco migration batch 1..16 event başına belirlenir (`internalFalcoMigrationBatchNumber`) |
| Event ağırlığı vs özellik bayrağı | ağırlık = 1-in-N örnekleme ve event ile gönderilen bir çarpan; bayraklar sadece transport davranışını kapatır/açar |
| Normal vs private yükleme | normal = chat stream'i üzerinde `w:stats` IQ; private = kör credential ile ayrı bir HTTP transport |
| `psId` vs global 6005 | `psId`, event sınıfı üzerinde statik bir key hash'idir; 6005, private buffer'lara native olarak yazılan rotasyonlu bir UUID'dir |
| Field id vs global id | sayısal alanlar çakışır (47 bir global'dir; bir event'in field 47'si farklıdır); tag rolü belirsizliği ortadan kaldırır |
| `wam-event/<name>` vs WAM yüklemesi | ilki crash raportörü üzerinden cihaz loglarını yükler, ikincisi metrik buffer'larını yükler |
| Disk üstü buffer vs wire payload | dosyanın bir `WMT` container'ı ve padding'i vardır; IQ payload layout'u çıkarımdır |

---

## 18. Komple akış

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. Bilinmeyenler

| Soru | Neden bilinmiyor |
|----------|-------------|
| Yükleme payload'unun buffer dosyasına kıyasla tam byte'ları | native transport disassemble edilmedi; sadece IQ sınırları görüldü |
| Private yüklemelerin sıkıştırması ve header framing'i, endpoint listesi kaynağı | Java'da veya string'lerde literal yok; native HTTP yolu izlenmedi |
| Native rotasyon aralığı, yeniden deneme zamanlaması, ağırlık üst sınırı, düşürme kuralları, beaconing algoritması | stripped native kod, burada kullanılan büyük kütüphane için decompiler yok |
| Öznitelik 495, 6833, 2795, 105'in ve birkaç bayrak öznitelğinin anlamı; offset 8, 16, 20'deki `WMT` alanları; `MTD` alanları | kaynaklar çözülmedi, sadece değerler |
| Sunucu davranışının eksik veya alışılmadık WAM'a bağlı olup olmadığı | sunucu tarafı |
| `*_jid` alanlarının hashlenmesi; kullanıcıya görünen bir opt-out'un varlığı | event başına izlenmedi / bulunmadı (yokluk kanıt değildir) |
| Native yeniden deneme zamanlaması, PSID rotasyon tetikleyicisi (istemci zamanı mı sunucu talimatı mı), AB prop varsayılanları | native mantık izlenmedi; varsayılanlar sunucu config'inden gelir |
| `wam_daily` dışındaki günlük cron'ların tetikleyicisi | sadece cron registry'si ve `wam_daily` cron'u okundu |
| `wam_daily`'de 96 yeni keystore-göç id'sinden (269-364) 5'i için hangi wam_id'nin hangi `sg_*` Falco ismine eşlendiği, 2.26.47.6 itibariyle (§11.4) | 96 wire id'ye karşı 91 `sg_*` ismi, `LX/0Tk;` veya üst sınıfı `C0EN`'de ortak bir anahtar olmayan iki bağımsız sıralama; daha kapsamlı bir decompile veya canlı wire-vs-Falco payload korelasyonu gerekir |
| `wam_daily`'de `wam_id` 207, 208, 267, 268'den hangisinin `webc_contacts_table_size` ile `webc_filtered_contacts_size`'a eşlendiği (§11.4) | 4 sadece-wire id, sadece 2 aday Falco ismi, ortak anahtar yok; `sg_*` bloğuyla aynı giderilemez-belirsizlik şekli ama ayrı bir grup |
