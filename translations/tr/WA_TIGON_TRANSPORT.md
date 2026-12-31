<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp Tigon Transport — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Android'de (tüketici ve Business) gönderilen Meta Tigon ağ yığını: Java sınıf aileleri, `TigonHttpClientConfig` bölümleri, WhatsApp bağlantıları (auth, öncelik, kuyruk, yeniden deneme, proxy), DistribGW (DGW) istek-akışı gateway'i, `DGWTigonService` ve `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, Noise üzerinden Tigon kanalı, OHTTP relay yapılandırması, chatd ile ilişki, kanıt kademeleri ve bilinmeyenler

---

## 1. Genel bakış

Tigon, Meta'nın platformlar arası native HTTP istemcisidir. WhatsApp Android, onu kendi Noise chatd bağlantısının yanında gömülü taşır (bkz. [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). Yığın; Java sarmalayıcıları (gizlenmemiş paket adları), JNI yapıştırıcı kütüphaneleri ve `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) ile `libffsingletonmerged.so` (Tigon servis tutucusu, DGW istemcisi) içindeki ağır native kod arasında bölünmüştür. Bu raporda hiçbir şey `tested` değildir: tüm ifadeler statiktir (smali sınıf listeleri, `strings -a`, ELF sembolleri, research archive kanıtı). Bir çağrı yolu belirtilmedikçe roller adlardan `inferred`'dir.

| Bileşen | Nedir | Nerede | Kademe |
|-----------|-----------|-------|------|
| Tigon HTTP client | `TigonHttpClient` + `TigonHttpClientConfig` (13 iç içe yapılandırma bölümü), native `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Tigon core | `com/facebook/tigon/**`: istek oluşturucu, servis tutucusu, interceptor'lar, HUC köprüsü, observer'lar, hata raporlayıcı | classes9 / 13 / 15 / 16 | found |
| WhatsApp bağlantıları | auth token çözücü, öncelik hesaplayıcı, kuyruk politikası, user-agent interceptor'ı, HUC istemcisi, Pando ve Mexd tutucuları | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | Tigon altındaki Meta ağ yığını (`facebook::tigon::mns::TigonMNSService` ve yakınları; HTTP/2, mvfst üzerinden HTTP/3, WebSocket factory) | `libwhatsappmerged.so` | found (semboller); davranış unknown |
| DGW client | DistribGW gerçek zamanlı istek-akışı gateway istemcisi ve builder'lar | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| DGW Tigon service | `DGWTigonService` + native `libdgw-tigon-service.so`, 2.27.2.2'de yeni | `smali_classes15/com/facebook/tigon/dgw/`, 45,880 B kütüphane | found; rol inferred |
| Tigon Noise channel | Tigon içinde ikinci bir Noise yığını (attested gateway kanalı) | `com/crossapp/tigonhttp/noise/*` | found; amaç inferred |
| Unexpected-event reporter | `libtigon-ue-reporter.so` telemetri JNI'ı | `com/facebook/tigon/unexpectedeventreporter/` | found |

Diğer raporlardaki ayrı kapsamlar (çapraz bağlantılar, burada tekrarlanmaz): chatd Noise XX handshake'i ve çerçeveleme WA_NOISE_TRANSPORT içinde (bölüm 13, Tigon/DGW'yi yanında listeler); Psiphon / SOCKS proxy tüketicileri [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) içinde (bölüm 8); attested Noise-gateway VM kanalı [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md) içinde; medya indirme/yükleme [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) içinde; kütüphane başına katalog [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md) içinde.

### 1.1 Kanıt temeli ve sürümler

| Kaynak | Sürüm | Notlar |
|--------|---------|-------|
| Research archive `Protocols/tigon-transport` (özgün envanter) | 2.26.36.1 | sınıf ve string envanteri; 2.26.49.6 ve 2.27.2.2'de yeniden doğrulandı |
| Research archive yeniden doğrulama ve adversarial yeniden kontrol | 2.26.49.6 / 2.27.2.2 | örnekleme kontrolleri, tam yeniden analiz değil |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | ilk kez 2026-12-30'da belgelendi; kısmi Ghidra toplu decompile |
| Research archive `native-libs/libtigon-ue-reporter.so` | 2.26.36.1 sembolleri, 2.27.2.2 delta | 2.26.49.6'ya göre yalnızca-yeniden-derleme kararı |
| Bu rapor için kendi yeniden kontrolümüz | 2.27.2.2 tüketici apktool ağacı + `Libs/` | sınıf listeleri, yapılandırma sınıflarının `.field` listeleri, enum sabitleri, ELF boyutu / sha256 / NEEDED, seçili `strings -a` |
| Business 2.27.2.2 | 2.27.2.2 | `DGWTigonService` smali mevcut (`smali_classes16`); kütüphanenin varlığı research archive olgularından alındı, yeniden listelenmedi |

Gizlenmiş `X/*` id'leri her build'de döner ve göründükleri her yerde sürüm etiketlidir. `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` adları gizlenmemiştir ve 2.27.2.2'de yeniden bulundu.

---

## 2. Tigon HTTP client

### 2.1 Sınıf aileleri (found, 2.27.2.2)

| Paket / sınıf | Rol (addan ve üyelerden) | Kademe |
|-----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | Native istemcinin üzerindeki Java cephesi; servis tutucusunu tutar | found |
| `TigonHttpClientConfig` (+ 13 iç içe bölüm, bölüm 3) | JNI `initHybrid` tarafından okunan yapılandırma nesnesi | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | kuyruk ve yeniden deneme politikası tutucuları, event-loop thread'i, chunked istek gövdeleri | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: Tigon üzerinde `HttpURLConnection` köprüsü | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | gözlemlenebilir ve observer verisi, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | MNS kayıt defterine ağ değişikliği callback'leri (classes15; 2.26.49.6 kontrolünden bu yana yeni paket) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | `libtigon-ue-reporter.so`'nun Java tarafı (bölüm 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | Tigon üzerinden Pando GraphQL çalıştırmaları; `PandoTigonConfig` alanları `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` şunları taşır: `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` ve `purpose` (gizlenmiş enum türleri `X/FRW`, `X/FRX`, 2.27.2.2). `libffsingletonmerged.so` içindeki native export'lar eşleşir: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Native giriş noktaları (found, smali `native` metotları, 2.27.2.2)

| Sınıf | Native | İmza notu |
|-------|--------|----------------|
| `TigonHttpClientBase` | `initHybrid` | `TigonHttpClientConfig`, iki string, zamanlanmış + düz executor'lar, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, bir `Function0` alır |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | HTTP ve WebSocket için preconnect |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | proxy kancaları (tüketici: bölüm 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | yaşam döngüsü, event loop, tanılama |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | istek başına Java çözücüden token isteyen native sarmalayıcı |
| `WATigonMexdServiceHolder` (`TigonServiceHolder`'ı genişletir) | `initHybrid(WAChatdGraphQLClient)` | arka ucu chatd GraphQL istemcisi olan Tigon servisi (bölüm 5.2) |

### 2.3 WhatsApp bağlantıları (found)

| Sınıf | Rol | Kademe |
|-------|------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ iç içe `$WATokenResolver`, `$WATokenResolverResult`) | WhatsApp auth token'ını Tigon isteklerine ekler; çözücü iç içe bir sınıftır, üst düzey `WATokenResolver` yoktur | found; token içeriği okunmadı |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | istek önceliklendirme | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | kuyruk politikası | found |
| `com/whatsapp/infra/tigon/WAHucClient` | Tigon üzerinde `HttpURLConnection` istemcisi | found |
| `WAUserAgentInterceptor` | user-agent interceptor'ı (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | TEE / OHTTP trafiği için HTTP istemcisi; bir fwdproxy host özelliğine yalnızca E2E modunda başvurur (bkz. [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | chatd bağlantısı üzerinden GraphQL, Tigon'a servis olarak sunulur | adlar found; yönlendirme inferred |

---

## 3. `TigonHttpClientConfig` bölümleri (found, 2.27.2.2)

Alan adları smali sınıflarının `.field` listelerinden gelir. Değerler sunucu / yapılandırma güdümlüdür ve belirtilmedikçe `unknown`'dır. Türler: `Z` bool, `I` int, `J` long, `S` string.

| Bölüm | Alanlar |
|---------|--------|
| top level | `cacheDirectory` S, `connectionExpiryTimeoutMs` I, `disableZstd` Z, `enableNoiseGate` Z, `forceHttp2` Z, `forceHttp2HostsRegex` S, `http2ConnectionFlowControlWindow` I, `http2StreamFlowControlWindow` I, `http2MaxInFlightRequestsPerConnection` I, `…ForHosts` I, `…HostsRegex` S, `http3EnableExtendedConnect` Z, `mnsRequestBodyBackpressureMaxBufferSize` J, `mnsZstdDStreamReuseEnabled` Z, `mnsZstdDecoderDrainEnabled` Z, `requestInterceptorsOrder` / `responseInterceptorsOrder` S[], `additionalRedirectHeaders` S[], `tcpDelayMs` I, `transactionReceiveTimeoutMs` I, `transactionReceiveTimeoutMaxExtensions` I, `transactionReceiveTimeoutStartsAtRequestBodyAck` Z |
| `Quic` | `congestionControlAlgorithm` S, `egressDscp` I, `egressSoPriority` I, `experimentId` I, `handshakeTimeoutMs` I, `idleTimeoutMs` I, `initialMaxStreamDataBidiLocal` J, `keepAliveTimeoutMs` I, `knobsJson` S, `prioritizeExpiredIdleTimeout` Z |
| `Tcp` | `egressDscp` I, `egressSoPriority` I, `secureEstablishTimeoutMs` I |
| `Tls` | `certCompressionEnabled` Z, `enableCertificateVerificationWithProofOfPossession` Z, `fizzMobileEnabled` Z, `pqcEnabled` Z |
| `Dns` | `ensureAddressFamilyFallback` Z, `ipv4FallbackAfterTwoIPv6` Z, `preferIPv6` Z |
| `LongLivedHosts` | `regex` S, `establishTimeoutMs` I, `http2PingIntervalMs` I, `http2PingTimeoutMs` I, `http2PingTimeoutRestartsOnAnyFrame` Z, `http2StreamOpenPingRttMultiplier` I, `http2StreamOpenPingTimeoutMs` I, `http2ClientCancelRetiresConnection` Z, `http2StreamCloseRetiresQuietConnection` Z, `http3PingIntervalMs` I, `tcpKeepAliveIdleTimeSeconds` I, `tcpKeepAliveIntervalSeconds` I, `tcpKeepAliveRetryCount` I, `tcpNotsentLowatBytes` I |
| `Retry` | `delayMinMs` I, `delayMaxMs` I, `onTimeout` Z, `statusCodes` Integer[], `statusCodeLimit` I, `transientErrorLimit` I, `nonTransientErrorLimit` I |
| `HeaderSanitization` | `enforce` Z, `additionalPlaintextAllowlist` S[], `additionalThirdPartyAllowlist` S[], `credentialDomainAllowlist` S[] |
| `Telemetry` | `bugReportEnabled` Z, `bugReportAnalyticsRequestSampleWeight` I, `bugReportMaxLastTelemetryEvents` I, `mhrSampleWeight` I, `mnsQplEnabled` Z, `mnsQplFilteredUrlSubstrings` S[], `omitClientIpAddresses` Z, `redactWebSocketQpl` Z, `webSocketConnectionQplEnabled` Z |
| `DiskCache` | `useV2` Z, `useEventLoopExecutorInV2` Z |
| `EventLoop` | `threadName` S, `threadPriority` I |
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (Giphy yolu için hedged yarış; amaç adlardan inferred) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Gözlemler:
- `forceHttp2*`, `http3EnableExtendedConnect` ve `Quic` bölümü, HTTP/2 ve HTTP/3'ün ikisinin de yapılandırılabilir olduğunu gösterir (found). Gerçek trafiği hangisinin taşıdığı `unknown`'dır (bölüm 9).
- `Tls.pqcEnabled` ve `Tls.fizzMobileEnabled`, bir post-kuantum TLS seçeneğini ve Fizz mobil TLS yığınını adlandırır; ikisinden birinin üretimde açık olup olmadığı `unknown`'dır.
- `HeaderSanitization.credentialDomainAllowlist` bir kimlik bilgisi header allowlist'ini adlandırır; liste içeriği yapılandırmadır, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` test kancalarıdır; TEE fwdproxy özelliğinin kullanımı WA_DEV_BETA_FEATURES içinde belgelenmiştir (yalnızca E2E modunda).

---

## 4. DistribGW (DGW)

### 4.1 Java sınıfları (found, 2.27.2.2)

| Paket | Sınıflar | Notlar |
|---------|---------|-------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | classes5 / 8 / 16 üzerine dağılmış |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | bölüm 5 |

### 4.2 `libffsingletonmerged.so` içindeki native string'ler (found, `strings -a`, 2.27.2.2; artı yalnızca-smali etiketler)

| String | Okuma |
|--------|---------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | MQTT etiketli bir istek akışı için akış türü başına sayaçlar |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | ikinci akış türü etiketi |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | tünel etiketleri: bir Tigon bağlantısı üzerinden tünellenen DGW akışı |
| `DGW_TUNNEL_MUSE` | 2.26.49.6'dan bu yana yeni tünel etiketi (research archive delta); amaç inferred (yalnızca ad) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | bağlantı kısıtlama (throttling) |
| `enable_http3` | yalnızca bu kütüphanede (`libdgw-tigon-service.so` içinde değil) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (yalnızca smali) | arka plan ping'i, zero-rating bağlamı |
| `QlogCollector::GetInstance` / `getLogs` | QUIC qlog toplama (export'lar, `facebook::distribgw::client`) |
| `wa_request_stream` | akış grubu etiketi; smali'de bulundu (`X/Xdp`, 2.27.2.2), hiçbir `Libs/*.so` string tablosunda yok |

DGW bir MQTT broker istemcisi değildir: `mqtt` smali'de marjinaldir ve yalnızca akış türü etiketleri ile analitik olay adları olarak görünür (found, WA_NOISE_TRANSPORT bölüm 13 ile eşleşir). `libffsingletonmerged.so` için research archive delta 2.27.2.2 (found string'ler, amaçlar inferred): `JDGWClient.initHybrid` sonuna bir `HardcodedIpSuppressionChecker` argümanı kazandı (`shouldSuppressHardcodedIp`), `DGWDomainDecider` işleme (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 DGW'yi kim kullanıyor (found / inferred)

| Öğe | Durum | Kademe |
|------|-------|------|
| Uygulama tarafı kaydı | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` bulunan tek uygulama kaydıdır (telemetri akışı) | found |
| DGW client oluşturma | `gateway.facebook.com` domain'i ile, `DGWFallbackConfig` null (hepsi kapalı), personalization config null (sınıf `AbstractC20460pC`, 2.26.41.6, WA_CENSORSHIP_CIRCUMVENTION bölüm 8'den; id 2.27.2.2'de yeniden çözümlenmedi) | found (2.26.41.6) |
| Fallback davranışı | `DGWFallbackConfig` şunlara sahiptir: `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; Java builder bunu hiç etkinleştirmez, native varsayılanlar bilinmiyor | found / unknown |
| chatd fallback'i olarak DGW | yok; hiçbir şey DGW'yi engellenmiş-chatd kurtarmasına bağlamıyor | yokluktan inferred |
| GraphQL abonelikleri, Meta AI, OHAI Private Processing için gerçek zamanlı push olarak DGW | research archive'de öne sürüldü; hiçbir akış izlenmedi | inferred (doğrulanmadı) |

---

## 5. `DGWTigonService` ve `libdgw-tigon-service.so` (2.27.2.2'de yeni)

### 5.1 Olgular

| Olgu | Değer | Kademe |
|------|-------|------|
| 2.26.49.6'da yok | evet; tüketici ve Business ikisi de 2.27.2.2'de gönderir (Business: smali mevcut, kütüphane research archive'e göre) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45,880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (yeniden hesaplandı, research archive ile eşleşir) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Export'lar (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), `DGWTigonService` typeinfo'su | found |
| Native'ler | `Java_*` sembolü yok; `JNI_OnLoad` içinden fbjni ile kaydedilir | found |
| Java yükleyici | `DGWTigonService`'in `<clinit>`'i `dgw-tigon-service`'i, ardından `X/0CD.A08` üzerinden `mnscertificateverifier`'ı yükler (2.27.2.2); `X/0EB` kütüphaneyi listeler (indeks `0x3d`); `assets/native_deps.txt` içinde `dgw-tigon-service 73` var | found; liste ve etiket anlamı unknown |
| Bağlandığı yer | `libffsingletonmerged.so` onu NEEDED'da listeler ve `getPreconnectIssuedAt`'i import eder (preconnect zamanlaması: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Tek referans veren smali | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 `DGWTigonService`'in Java native'leri (found)

| Native | İmza | Not |
|--------|-----------|------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | fbjni hybrid constructor'ı; ikinci string bilinmiyor (user agent veya servis adı inferred) |
| `setProxyHostAndPort` | `(String, int, String)V` | Java sarmalayıcıları: `setSystemProxyHostAndPort` üçüncü argüman olarak `""` geçirir, `setInAppProxyHostAndPort` bir çağıran değeri geçirir |
| `preconnect` | `(String)V` | Java constructor'ı bunu `initHybrid`'den hemen sonra çağırır |
| `generateBugReport` | `()String` | uygulama adresi bilinmiyor |

`tigonConnectionMigrationEnabled` ise constructor ayrıca `AndroidMNSConnectivityCallbacks` oluşturur ve ağ olaylarını bir native kayıt defterine iletir (smali'de found; o native başka yerde yaşar).

### 5.3 Native davranış (inferred)

`initHybrid`, `DGWTigonClientConfig`'in yaklaşık 40 alanını önbelleğe alınmış JNI alan id'leri üzerinden okur, bir native `MinimalTigonHttpClientConfig` doldurur, paylaşılan bir "MNS" event loop'unu alır veya oluşturur (`getOrCreateSharedEventLoop`; thread adları `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) ve `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`'ı kurar. HTTP/2, QUIC (mvfst) ve TLS (fizz) kodu bu kütüphanede değildir; `libwhatsappmerged.so`'dan çözülür (`TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `mns::EventLoop` ctor / dtor / `run` import eder). Kütüphane hiçbir host adı, URL, anahtar veya token içermez (found, string'ler).

Ghidra toplu decompile (research archive, 2.27.2.2, adlar research archive yazarınca geri yüklendi, gövdeler kısmen okundu):

| Adres | Geri yüklenen ad | Kademe |
|---------|---------------|------|
| `00105160` (7,572 B) | `DGWTigonService_initFromConfig` | inferred (callee'ler ve string'ler; alan-struct eşlemesi doğrulanmadı) |
| `00107730` (1,484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (`mHybridData`'yı okur, null ise NPE fırlatır) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); kayıt lambda gövdesi okunmadı | found (çağrı), unknown (gövde) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (saklanan bir zaman damgası alanı döndürür; offset bilinmiyor) |
| `001050b0` (116 B) | `_INIT_0`: atomik yol seçmek için `getauxval(AT_HWCAP)` ve `ro.arch` ile `exynos9810` karşılaştırması | inferred (`libsigmux` ile benzetme) |

### 5.4 `DGWTigonClientConfig` alanları (found, 2.27.2.2, `.field` listesi; builder companion'ı `X/YWa`)

| Grup | Alanlar |
|-------|--------|
| Taşıma anahtarları | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Zaman aşımları / sınırlar (`Ms` yoksa saniye) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / thread'ler | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Bağlantı geçişi (migration) | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Bağlantı yaşam döngüsü | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Telemetri / hata ayıklama | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Çeşitli | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

`TigonHttpClientConfig` ile örtüşme (bölüm 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`), `DGWTigonService`'in aynı ayar aileleriyle ikinci, DGW odaklı bir Tigon istemcisi olduğunu gösterir. `*ForTunnel` alanları onu DGW tünel etiketlerine (bölüm 4.2) yalnızca adla bağlar (inferred).

`DGWTigonService`'i hangi Java bileşenlerinin hangi değerlerle oluşturduğu ve herhangi bir WhatsApp sohbet trafiği taşıyıp taşımadığı: `unknown`.

---

## 6. Tigon trafiği nerede taşır

Yalnızca found işaretli satırların arkasında bir kod yolu vardır. Geri kalan her şey sınıf adlarından ve yapılandırmadan çıkarılmış roldür.

### 6.1 Trafik haritası

| Trafik | Rota | Kademe |
|---------|-------|------|
| Pando üzerinden GraphQL | `PandoTigonService` Pando çalıştırmalarını Tigon üzerinde yürütür | found (sınıf); sorgu başına yönlendirme inferred |
| chatd üzerinden GraphQL | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (chatd istemcisinin desteklediği Tigon servisi), bir w:mex yolu | adlar found; yönlendirme inferred (bkz. WA_NOISE_TRANSPORT bölüm 13) |
| Medya indirme | Tigon tabanlı indirme uygulaması (2.26.41.6 WA_MEDIA_UPLOAD'da `C43481Ixw`; istek zaman aşımını Tigon özellik id'leri **37982**, **38437** ayarlar) | found (2.26.41.6); id yeniden çözümlenmedi |
| Medya yükleme | `HttpsFormPost` ayrı bir sınıftır; soloader adları `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (yalnızca smali / `MergedSoMapping` ve `X/0CD`, hiçbir `Libs/*.so` string tablosunda yok) | found (adlar); kullanım inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, relay enum'u (bölüm 8) | found |
| Noise gateway VM kanalı | attestation ile Tigon üzerinden `/v1/noise` (bölüm 7) | found (string'ler); amaç inferred |
| Gerçek zamanlı akışlar | Tigon üzerinden DGW istek akışları (bölüm 4) | found (adlar); kullanıcılar inferred |
| Sohbet stanza'ları (E2E mesajlar, receipt'ler, presence) | **chatd** (ham TCP üzerinde Java Noise XX), Tigon değil | found; bkz. WA_NOISE_TRANSPORT |

### 6.2 chatd ile ilişki

Tigon / DGW, chatd Noise bağlantısından ayrı bir taşımadır: farklı Java yığını, farklı handshake kodu ve taşıyıcı. Ayrım mutlak değildir (bölüm 7: Tigon içinde bir Noise kanalı vardır ve `WATigonMexdServiceHolder` chatd GraphQL'ini bir Tigon servisine köprüler). Ne WA_NOISE_TRANSPORT ne de research archive, özellik başına yönlendirmeyi kapsamlı biçimde haritalar: `inferred`.

### 6.3 Proxy ve sistem-proxy işleme (found, id'ler 2.26.41.6'dan)

| Öğe | Ayrıntı |
|------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon `http.proxyHost` / `https.proxyHost`'u kendisi okur, doğrudan-fallback anahtarıyla (`isSystemProxyDirectFallbackEnabled`); uygulama içi proxy servisinden bağımsız |
| Uygulama içi proxy | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) `setInAppProxyHostAndPort`'u çağırır; flag **26734** / **26735** (Tigon) veya **19905** / **19906** (WA proxy) açıkken, bir kullanıcı proxy'si varken, bir sistem proxy'si ayarlıyken veya probe zaten başarılı olmuşken atlanır |
| Psiphon / kullanıcı proxy'si | Bir kullanıcı proxy'si varken Tigon rotaları devre dışıdır; ayrıntılar WA_CENSORSHIP_CIRCUMVENTION bölüm 4.6 ve 8'de |
| Tigon bir chatd taşıması değil | proxy servisi Tigon'u ve HTTP istemcilerini besler; chatd kendi sırasını kullanır |

Flag id'leri 2.26.41.6'dır; 2.27.2.2'de yeniden çözümlenmedi (değişip değişmediği `unknown`).

---

## 7. Tigon Noise kanalı (`com/crossapp/tigonhttp/noise`)

Tigon içinde ikinci bir Noise yığını yaşar (native, string'ler ve sınıf adları). Tam chatd Noise WA_NOISE_TRANSPORT'tadır; kanalın VM / agent kullanımı WA_HATCH_MUSE'dadır. Bu bölüm yalnızca Tigon tarafı yüzeyi listeler.

### 7.1 Sınıflar (found, 2.27.2.2)

| Paket | Sınıflar |
|---------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enum'lar ve yapılandırma (found)

| Öğe | Değerler / alanlar |
|------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (`TigonHttpClientConfig.http3EnableExtendedConnect` ile eşleşir) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | üst düzey bool, Noise-farkında istemci için geçit |
| `NoiseChannelManagerHolder` native'leri | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| `TigonNoiseGatewayCarrier` native'leri | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (endpoint, listeler, anahtar baytları, attestation verifier), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Native taraf (found string'ler ve semboller)

| Nerede | Kanıt |
|-------|----------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| SEV-SNP verifier (research archive, 2.26.49.6'dan 2.27.2.2'ye) | Rust yolu `TigonNoise/rust/sev_verifier`, `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) ve `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` ile C++ `NoiseSevSnpAttestationVerifierCpp` ile değiştirildi (adlar found; yorum inferred) |
| JNI imzası | Tigon Noise gateway `startNative`, verifier'dan önce bir `Integer`, bir `Boolean` ve dört `Integer` parametre kazandı; anlamı unknown |
| `libffsingletonmerged.so` | Noise string'i yok (research archive 2.27.2.2) |

Bu Noise yığını ile chatd handshake'i arasındaki ilişki (ortak kod, desen, çerçeveleme) `unknown`'dır; WA_NOISE_TRANSPORT bölüm 16 ikisinin karıştırılmaması gerektiğini belirtir.

---

## 8. OHTTP relay yapılandırması (found, 2.27.2.2)

| Öğe | Değer | Kademe |
|------|-------|------|
| `TigonHttpClientConfig$Ohai` | alanlar bölüm 3'te; bir config builder'da doldurulur (2.27.2.2'de `X/0ql`, research archive'e göre 2.26.49.6'da `X/0jQ`; ikisi de gizlenmiş) | found |
| Relay enum'u `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Enum'un kullanıcıları | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Cloudflare girdisi 2.26.49.6'ya göre yeni mi | `unknown` (karşılaştıracak 49.6 ağacı yok) | unknown |
| DGW veya Tigon akışlarının OHAI Private Processing'i taşıyıp taşımadığı | Tigon yarısı (yapılandırma + relay endpoint'leri) found; DGW katılımı `inferred`, doğrulanmadı | found / inferred |

OHAI kriptosunun kendisi (`libohai.so`) WA_NATIVE_LIBS'tedir; bu endpoint'ler yapılandırma sabitleridir, gözlemlenmiş trafiğin kanıtı değildir.

---

## 9. `libtigon-ue-reporter.so`

Tigon "beklenmeyen olaylarını" (ağ katmanı anomalileri) Java telemetrisine ileten JNI raporlayıcısı. WhatsApp protokol mantığı değil: kripto veya protokol string'i ya da import'u yok (found).

| Olgu | 2.26.49.6 | 2.27.2.2 | Kademe |
|------|-----------|----------|------|
| Boyut | 16,592 B | 16,776 B (yeniden kontrol edildi) | found |
| sha256 öneki | `3a0536d413056e39` | `f52af4242ca6cfce` (yeniden hesaplandı) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| Export'lar | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | aynı | found |
| Import edilen sembol kümesi | md5 `164443bb…` | aynı md5 | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Fonksiyonlar (Ghidra) | 111 | 99 (96 aynı, 1 yeniden adlandırılmış, 2 eklenmiş, 14 kaldırılmış) | found; eşleme parmak izi tabanlı |

Java API: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); native `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` `getEventBuilder`'ı çağırır, ardından her metadata girdisi için `annotate`; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` raporlayıcıyı kurar (`libwhatsappmerged.so`'dan import edilir). `System.loadLibrary("tigon-ue-reporter")` Java sınıfındadır (smali_classes13); `X/0EB` de ona başvurur.

2.26.49.6'ya göre karar: yalnızca yeniden derleme. Eklenen kod, `shared_ptr` refcount yolunda atomik bir fetch-add yardımcısı (LSE `LDADD` ve LL/SC) ve bir PLT trampolinidir; 712 B'lık `report` gövdesi outlining ile yeniden bölündü. Kayda değer yeni string yok (inferred, research archive). `report`'un bit bit aynı davranıp davranmadığı: unknown.

---

## 10. Native bileşenler

| Kütüphane | Boyut (2.27.2.2) | Tigon rolü | 2.26.49.6'ya göre değişim | Kademe |
|---------|-----------------|------------|---------------------|------|
| `libwhatsappmerged.so` | 7,645,488 B | Tigon HTTP çekirdeği (`crossapp::tigonhttp::*`), MNS servisi, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), fizz TLS (`fizzy_*` export'ları), Noise carrier adapter'ı | +8 `_Z` export: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, `MinimalTigonHttpClient` ctor, diğerleri (research archive) | found |
| `libffsingletonmerged.so` | 2,419,144 B | `TigonServiceHolder`, `TigonRequest` API'si, DGW client, `QlogCollector`, falco / onefabric telemetrisi; NEEDED artık `libdgw-tigon-service.so`'yu içerir | küçük değişiklik, +39,904 B | found |
| `libdgw-tigon-service.so` | 45,880 B | DGW Tigon servis yapıştırıcısı (bölüm 5) | yeni | found |
| `libtigon-ue-reporter.so` | 16,776 B | beklenmeyen-olay telemetrisi (bölüm 9) | yalnızca yeniden derleme | found |
| `mnscertificateverifier` | incelenmedi | `DGWTigonService.<clinit>` içinde `dgw-tigon-service`'in yanında yüklenir; native kodun ona çağrı yapıp yapmadığı bilinmiyor | unknown | found (yükleme), unknown (kullanım) |

Aynı kütüphaneler için katalog girdileri (hash'ler, decompile kapsamı, indirmeler) WA_NATIVE_LIBS'tedir.

### 10.1 Ayak izi sayaçları (found, metriğe bağlı)

| Sayım (smali, büyük/küçük harf duyarlı satırlar) | 2.26.36.1 | 2.27.2.2 |
|-------------------------------------|-----------|----------|
| `tigon` | ~3,982 | 5,167 |
| `Tigon` | ~3,245 | 4,653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1,238 |
| `chatd` | ~155 | 225 |

Geçiş sayıları (satır değil): `tigon` 6,404 (2.26.49.6) ile 7,700 (2.27.2.2); `distribgw` (büyük/küçük harf duyarsız) 748 ile 787; `chatd` 195 ile 229. Research archive, metriğin (satır ve geçiş, harf duyarlılığı) geçişler arasında farklı olduğunu belirtir; bu yüzden yalnızca yön (daha büyük Tigon ayak izi) anlamlıdır.

---

## 11. Bu yüzeyin sürüm geçmişi

| Sürüm | Değişiklik | Kademe |
|---------|--------|------|
| 2.26.36.1 | Tigon / DGW envanteri ilk kez `libffsingletonmerged.so` ve smali'den belgelendi | found |
| 2.26.49.6 | `com/crossapp/tigonhttp/noise` bulundu (Noise üzerinden Tigon); `TigonHttpClientConfig$Ohai` bulundu, Fastly relay endpoint'leriyle `X/0jQ` tarafından dolduruluyor; Rust taşıma factory sınıfları ve DGW akış-grubu yeniden deneme / override yapılandırmaları göründü | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` yeni; `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter` paketleri görüldü; Cloudflare relay girdisi mevcut; SEV-SNP verifier Rust yolu string'lerinden C++ adlarına taşındı; `JDGWClient.initHybrid` `HardcodedIpSuppressionChecker` kazandı; `DGW_TUNNEL_MUSE` etiketi | found |

---

## 12. Temel ayrımlar

| Karıştırma | Ayrıntı |
|----------------|--------|
| Tigon ve chatd | Tigon Meta'nın HTTP/akış istemcisidir; chatd stanza'lar için WhatsApp'ın Java Noise XX bağlantısıdır |
| Tigon Noise kanalı ve chatd Noise | farklı yığınlar (native, WebSocket taşıyıcısı, attestation) ve Java, ham TCP; eşit desen adı hiçbir şey ima etmez |
| `DGWTigonService` ve `DGWClient` | birincisi bir Tigon HTTP/QUIC servis tutucusudur (Java + `libdgw-tigon-service.so`); ikincisi `libffsingletonmerged.so` içindeki DistribGW akış istemcisidir |
| `libdgw-tigon-service.so` ve HTTP yığını | kütüphane yalnızca yapıştırıcıdır; yığının kendisi `libwhatsappmerged.so`'dadır |
| `enable_http3` ve `quicEnabled` | `enable_http3` yalnızca `libffsingletonmerged.so`'dadır; `quicEnabled` / `quicKnobs` DGW kütüphanesinde ve onun Java yapılandırmasındadır |
| DGW akış etiketi `XPLAT_RS_MQTT` ve bir MQTT istemcisi | yalnızca etiket; APK'da MQTT istemcisi yok |
| `WATokenResolver` | `WATigonAsyncAuthServiceHolder` içinde iç içe, üst düzey sınıf değil |
| `fftigonuploadimpl` adları | soloader / smali adları, native string'ler değil |
| Yapılandırma varlığı ve kullanım | bölüm 3 ve 5.4'teki her flag bir alan adıdır; hiçbir değer veya etkinleştirme gözlemlenmedi |

---

## 13. Bütün resim

```
[WhatsApp Java layer]
     │ Pando GraphQL ─► PandoTigonService      media / HUC ─► WAHucClient      TEE ─► TeeTigonHttpClient
     │ auth: WATigonAsyncAuthServiceHolder.WATokenResolver   priority / queue / UA / retry holders
     ▼
[TigonHttpClient]  JNI initHybrid(TigonHttpClientConfig, executors, interceptors, ...)
     │                                        │
     │ proxy: setSystemProxy / setInAppProxy  │ Noise-aware path: TigonHttpClientWithNoise
     ▼                                        ▼
[libwhatsappmerged.so]  TigonMNSService ── HTTP/2 · HTTP/3 (mvfst) · fizz TLS · WebSocket ── Noise carrier adapter
     ▲                                        │
     │ shared MNS event loop                  ▼
[libdgw-tigon-service.so]              [Noise gateway channel /v1/noise, SEV-SNP attestation]   (inferred use: VM / agent)
     ▲  DGWTigonService (2.27.2.2)
     │
[libffsingletonmerged.so]  DGWClient · StreamGroup · XPLAT_RS_MQTT / STARGATE tunnels ── WaFalcoStreamingRegistration
[libtigon-ue-reporter.so]  unexpected events ─► Java telemetry

[Separate]  chatd: Java Noise XX over raw TCP ─► stanzas (WA_NOISE_TRANSPORT)
```

Kutular sınıf ve sembol ilişkilerini gösterir (found). Oklar adların ima ettiği veri yönünü gösterir; hiçbir trafik gözlemlenmedi.

---

## 14. Notlar / sınırlar

Yalnızca statik analiz (smali sınıf ve alan listeleri, ELF sembolleri, `strings -a`, research archive kanıtı). Hiçbir şey `tested` değildir; hiçbir trafik yakalanmadı veya araya girilmedi.

Bu rapor için 2.27.2.2 tüketici ağacına karşı yeniden kontrol edilenler: Tigon, noise, dgw ve pando sınıf listeleri, tüm `TigonHttpClientConfig` bölüm alan listeleri, `DGWTigonClientConfig` alan listesi, `X/G81` relay sabitleri, `libdgw-tigon-service.so` ve `libtigon-ue-reporter.so` boyut / sha256 / NEEDED / anahtar semboller, `libffsingletonmerged.so` ve `libwhatsappmerged.so` içindeki seçili string'ler. Geri kalan her şey (isabet sayıları, Ghidra fonksiyon adları, 49.6 karşılaştırmaları, 2.26.41.6 flag id'leri ve sınıf id'leri) research archive'den alınmıştır ve kendi sürüm etiketini korur.

| # | Unknown / doğrulanmadı | Kademe |
|---|------------------------|------|
| 1 | Gerçek trafik için tel protokolü: HTTP/2 ve HTTP/3-QUIC (yalnızca yapılandırma seçenekleri) | unknown |
| 2 | DGW akış çerçevelemesi ve istek-akışı üzerinden MQTT kodlaması | unknown |
| 3 | chatd, Tigon ve DGW arasında özellik başına yönlendirme | inferred |
| 4 | DGW'nin OHAI Private Processing akışlarını, GraphQL aboneliklerini veya Meta AI'ı taşıyıp taşımadığı | inferred |
| 5 | `DGWTigonService`'i hangi Java bileşenlerinin hangi yapılandırma değerleriyle oluşturduğu | unknown |
| 6 | QUIC, PQC, fizz mobile veya bağlantı geçişinin üretimde etkin olup olmadığı (sunucu güdümlü) | unknown |
| 7 | Tigon ve DGW'nin kullandığı edge host adları ve endpoint'ler (yalnızca `gateway.facebook.com` ve relay URL'leri biliniyor) | unknown |
| 8 | `libdgw-tigon-service.so` içinde fbjni kayıt lambdasının ve `generateBugReport`'un gövdesi; `initHybrid` ikinci string'inin ve `getPreconnectIssuedAt` alanının anlamı | unknown |
| 9 | `assets/native_deps.txt` etiketi `73`'ün ve `X/0EB` kütüphane listesinin anlamı | unknown |
| 10 | `mnscertificateverifier`'ın `libdgw-tigon-service.so` içinden çağrılıp çağrılmadığı | unknown |
| 11 | Tigon Noise kanalının chatd handshake'iyle kod paylaşıp paylaşmadığı; yeni `startNative` ayarlarının anlamı | unknown |
| 12 | Cloudflare OHTTP relay girdisi ve `AndroidMNSConnectivityCallbacks`'in 2.26.49.6'ya göre yeni olup olmadığı (karşılaştıracak 49.6 ağacı yok) | unknown |
| 13 | `libtigon-ue-reporter.so` `report`'un 2.26.49.6 ile bit bit eşit olup olmadığı | unknown |
| 14 | Business 2.27.2.2: `libdgw-tigon-service.so` varlığı research archive olgularından, burada yeniden listelenmedi | not re-verified |
| 15 | Gizlenmiş id'ler (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) ve flag id'leri (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) 2.26.41.6'dır; 2.27.2.2'de yeniden çözümlenmedi | not re-verified |
| 16 | `Ohai` config builder'ı olarak `X/0jQ` (49.6) ve `X/0ql` (2.27.2.2): ikisi de research archive'den alındı, yeniden açılmadı | not re-verified |
| 17 | `DGW_TUNNEL_MUSE` ve `XPLAT_RS_STARGATE` amaçları (yalnızca adlar) | inferred |
| 18 | Research archive geçişleri arasında isabet-sayısı metriğinin karşılaştırılabilirliği | inferred |
