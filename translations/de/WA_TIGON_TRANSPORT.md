<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp Tigon Transport — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Meta-Tigon-Netzwerkstack, wie er in WhatsApp Android (Consumer und Business) ausgeliefert wird: Java-Klassenfamilien, `TigonHttpClientConfig`-Sektionen, WhatsApp-Verdrahtung (Auth, Priorität, Queue, Retry, Proxy), DistribGW-(DGW-)Request-Stream-Gateway, `DGWTigonService` und `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, Tigon-über-Noise-Kanal, OHTTP-Relay-Konfiguration, Bezug zu chatd, Evidence-Tiers und Unbekanntes

---

## 1. Überblick

Tigon ist Metas plattformübergreifender nativer HTTP-Client. WhatsApp Android bettet ihn neben die eigene Noise-chatd-Verbindung ein (siehe [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). Der Stack teilt sich auf in Java-Wrapper (nicht obfuskierte Paketnamen), JNI-Glue-Libs und den umfangreichen nativen Code in `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) sowie `libffsingletonmerged.so` (Tigon-Service-Holder, DGW-Client). Nichts in diesem Report ist `tested`: alle Aussagen sind statisch (smali-Klassenlisten, `strings -a`, ELF-Symbole, Research archive-Evidenz). Rollen sind `inferred` aus Namen, sofern kein Aufrufpfad genannt wird.

| Komponente | Was es ist | Wo | Tier |
|------------|-----------|----|------|
| Tigon HTTP client | `TigonHttpClient` + `TigonHttpClientConfig` (13 verschachtelte Konfig-Sektionen), nativ `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Tigon core | `com/facebook/tigon/**`: Request-Builder, Service-Holder, Interceptors, HUC-Bridge, Observer, Error-Reporter | classes9 / 13 / 15 / 16 | found |
| WhatsApp wiring | Auth-Token-Resolver, Prioritätsrechner, Queue-Policy, User-Agent-Interceptor, HUC-Client, Pando- und Mexd-Holder | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | Meta-Netzwerkstack unter Tigon (`facebook::tigon::mns::TigonMNSService` und Verwandte; HTTP/2, HTTP/3 über mvfst, WebSocket-Factory) | `libwhatsappmerged.so` | found (Symbole); Verhalten unknown |
| DGW client | DistribGW-Realtime-Request-Stream-Gateway-Client und Builder | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| DGW Tigon service | `DGWTigonService` + native `libdgw-tigon-service.so`, neu in 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`, 45.880 B Lib | found; Rolle inferred |
| Tigon Noise channel | zweiter Noise-Stack innerhalb von Tigon (attestierter Gateway-Kanal) | `com/crossapp/tigonhttp/noise/*` | found; Zweck inferred |
| Unexpected-event reporter | `libtigon-ue-reporter.so`-Telemetrie-JNI | `com/facebook/tigon/unexpectedeventreporter/` | found |

Eigene Geltungsbereiche in anderen Reports (Querverweise, hier nicht wiederholt): chatd-Noise-XX-Handshake und Framing in WA_NOISE_TRANSPORT (Abschnitt 13 führt Tigon/DGW daneben auf); Psiphon-/SOCKS-Proxy-Konsumenten in [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (Abschnitt 8); der attestierte Noise-Gateway-VM-Kanal in [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md); Medien-Download/-Upload in [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md); der Katalog pro Bibliothek in [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 Evidenzbasis und Versionen

| Quelle | Version | Hinweise |
|--------|---------|----------|
| Research archive `Protocols/tigon-transport` (ursprüngliches Inventar) | 2.26.36.1 | Klassen- und String-Inventar; erneut verifiziert bei 2.26.49.6 und 2.27.2.2 |
| Research archive-Re-Verifikation und adversarialer Recheck | 2.26.49.6 / 2.27.2.2 | Stichproben, keine vollständige Neuanalyse |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | erstmals dokumentiert am 2026-12-30; partieller Ghidra-Bulk-Decompile |
| Research archive `native-libs/libtigon-ue-reporter.so` | 2.26.36.1-Symbole, 2.27.2.2-Delta | Urteil „nur neu gebaut“ gegenüber 2.26.49.6 |
| Eigener Re-Check für diesen Report | 2.27.2.2-Consumer-apktool-Baum + `Libs/` | Klassenlisten, `.field`-Listen der Konfig-Klassen, Enum-Konstanten, ELF-Größe / sha256 / NEEDED, ausgewählte `strings -a` |
| Business 2.27.2.2 | 2.27.2.2 | `DGWTigonService`-smali vorhanden (`smali_classes16`); Lib-Präsenz aus Research archive-Fakten übernommen, nicht erneut aufgelistet |

Obfuskierte `X/*`-IDs rotieren pro Build und sind überall, wo sie auftauchen, mit der Version gekennzeichnet. Die Namen `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` sind nicht obfuskiert und wurden in 2.27.2.2 wiedergefunden.

---

## 2. Tigon HTTP client

### 2.1 Klassenfamilien (found, 2.27.2.2)

| Paket / Klasse | Rolle (aus Name und Membern) | Tier |
|----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | Java-Fassade über dem nativen Client; hält den Service-Holder | found |
| `TigonHttpClientConfig` (+ 13 verschachtelte Sektionen, Abschnitt 3) | Konfig-Objekt, gelesen von JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | Holder für Queue- und Retry-Policy, Event-Loop-Thread, Chunked-Request-Bodies | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ Builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: `HttpURLConnection`-Bridge über Tigon | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | Observable- und Observer-Daten, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | Netzwechsel-Callbacks in die MNS-Registry (classes15; neues Paket seit dem 2.26.49.6-Check) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | Java-Seite von `libtigon-ue-reporter.so` (Abschnitt 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | Pando-GraphQL-Ausführungen über Tigon; `PandoTigonConfig`-Felder `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` trägt `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` und `purpose` (obfuskierte Enum-Typen `X/FRW`, `X/FRX`, 2.27.2.2). Native Exporte in `libffsingletonmerged.so` passen dazu: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Native Einstiegspunkte (found, smali-`native`-Methoden, 2.27.2.2)

| Klasse | Native | Hinweis zur Signatur |
|--------|--------|----------------------|
| `TigonHttpClientBase` | `initHybrid` | nimmt `TigonHttpClientConfig`, zwei Strings, Scheduled- + einfache Executors, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, eine `Function0` |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | Preconnect für HTTP und WebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | Proxy-Hooks (Consumer: Abschnitt 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | Lebenszyklus, Event-Loop, Diagnose |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | nativer Wrapper, der den Java-Resolver pro Request nach einem Token fragt |
| `WATigonMexdServiceHolder` (extends `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | Tigon-Service, dessen Backend der chatd-GraphQL-Client ist (Abschnitt 5.2) |

### 2.3 WhatsApp-Verdrahtung (found)

| Klasse | Rolle | Tier |
|--------|-------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ verschachtelt `$WATokenResolver`, `$WATokenResolverResult`) | hängt das WhatsApp-Auth-Token an Tigon-Requests; der Resolver ist eine verschachtelte Klasse, es gibt kein Top-Level-`WATokenResolver` | found; Token-Inhalt nicht gelesen |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | Request-Priorisierung | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | Queue-Policy | found |
| `com/whatsapp/infra/tigon/WAHucClient` | `HttpURLConnection`-über-Tigon-Client | found |
| `WAUserAgentInterceptor` | User-Agent-Interceptor (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | HTTP-Client für TEE-/OHTTP-Traffic; fragt eine fwdproxy-Host-Property nur im E2E-Modus ab (siehe [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | GraphQL über die chatd-Verbindung, für Tigon als Service exponiert | Namen found; Routing inferred |

---

## 3. `TigonHttpClientConfig`-Sektionen (found, 2.27.2.2)

Feldnamen stammen aus den `.field`-Listen der smali-Klassen. Werte sind server- bzw. konfigurationsgesteuert und `unknown`, sofern nicht anders angegeben. Typen: `Z` bool, `I` int, `J` long, `S` string.

| Sektion | Felder |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (Hedged Race für den Giphy-Pfad; Zweck aus Namen inferred) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Beobachtungen:
- `forceHttp2*`, `http3EnableExtendedConnect` und die `Quic`-Sektion zeigen, dass HTTP/2 und HTTP/3 beide konfigurierbar sind (found). Welches echten Traffic trägt, ist `unknown` (Abschnitt 9).
- `Tls.pqcEnabled` und `Tls.fizzMobileEnabled` benennen eine Post-Quantum-TLS-Option und den Fizz-Mobile-TLS-Stack; ob eines davon in Produktion aktiv ist, ist `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` benennt eine Allowlist für Credential-Header; der Listeninhalt ist Konfiguration, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` sind Test-Hooks; die Nutzung der TEE-fwdproxy-Property ist in WA_DEV_BETA_FEATURES dokumentiert (nur im E2E-Modus).

---

## 4. DistribGW (DGW)

### 4.1 Java-Klassen (found, 2.27.2.2)

| Paket | Klassen | Hinweise |
|-------|---------|----------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | verteilt über classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | Abschnitt 5 |

### 4.2 Native Strings in `libffsingletonmerged.so` (found, `strings -a`, 2.27.2.2; plus Labels nur aus smali)

| String | Lesart |
|--------|--------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | Zähler pro Stream-Typ für einen MQTT-gelabelten Request-Stream |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | Label eines zweiten Stream-Typs |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | Tunnel-Tags: ein DGW-Stream, getunnelt über eine Tigon-Verbindung |
| `DGW_TUNNEL_MUSE` | neuer Tunnel-Tag seit 2.26.49.6 (Research archive-Delta); Zweck inferred (nur Name) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | Connection-Throttling |
| `enable_http3` | nur in dieser Lib (nicht in `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (nur smali) | Hintergrund-Ping, Zero-Rating-Kontext |
| `QlogCollector::GetInstance` / `getLogs` | QUIC-qlog-Sammlung (Exporte, `facebook::distribgw::client`) |
| `wa_request_stream` | Stream-Group-Label; in smali gefunden (`X/Xdp`, 2.27.2.2), in keiner `Libs/*.so`-String-Tabelle |

DGW ist kein MQTT-Broker-Client: `mqtt` ist in smali marginal und kommt nur als Stream-Typ-Label und in Analytics-Eventnamen vor (found, deckt sich mit WA_NOISE_TRANSPORT Abschnitt 13). Research archive-Delta 2.27.2.2 für `libffsingletonmerged.so` (found-Strings, Zwecke inferred): `JDGWClient.initHybrid` bekam ein angehängtes Argument `HardcodedIpSuppressionChecker` (`shouldSuppressHardcodedIp`), `DGWDomainDecider`-Handling (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 Wer DGW nutzt (found / inferred)

| Punkt | Zustand | Tier |
|-------|---------|------|
| App-seitige Registrierung | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` ist die einzige gefundene App-Registrierung (Telemetrie-Streaming) | found |
| DGW-Client-Konstruktion | gebaut mit Domain `gateway.facebook.com`, `DGWFallbackConfig` null (alles aus), Personalization-Config null (Klasse `AbstractC20460pC`, 2.26.41.6, aus WA_CENSORSHIP_CIRCUMVENTION Abschnitt 8; die ID wurde in 2.27.2.2 nicht neu aufgelöst) | found (2.26.41.6) |
| Fallback-Verhalten | `DGWFallbackConfig` hat `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; der Java-Builder aktiviert es nie, native Defaults unbekannt | found / unknown |
| DGW als chatd-Fallback | nicht vorhanden; nichts verbindet DGW mit der Wiederherstellung bei blockiertem chatd | inferred aus Abwesenheit |
| DGW als Realtime-Push für GraphQL-Subscriptions, Meta AI, OHAI Private Processing | im Research archive vorgeschlagen; kein Flow nachverfolgt | inferred (unbestätigt) |

---

## 5. `DGWTigonService` und `libdgw-tigon-service.so` (neu in 2.27.2.2)

### 5.1 Fakten

| Fakt | Wert | Tier |
|------|------|------|
| Fehlt in 2.26.49.6 | ja; Consumer und Business liefern es beide in 2.27.2.2 aus (Business: smali vorhanden, Lib laut Research archive) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45.880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (neu berechnet, deckt sich mit Research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (Research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Exports (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), typeinfo von `DGWTigonService` | found |
| Natives | keine `Java_*`-Symbole; über fbjni aus `JNI_OnLoad` registriert | found |
| Java-Loader | `<clinit>` von `DGWTigonService` lädt `dgw-tigon-service`, danach `mnscertificateverifier` über `X/0CD.A08` (2.27.2.2); `X/0EB` listet die Lib (Index `0x3d`); `assets/native_deps.txt` enthält `dgw-tigon-service 73` | found; Bedeutung von Liste und Tag unknown |
| Verlinkt von | `libffsingletonmerged.so` listet sie in NEEDED und importiert `getPreconnectIssuedAt` (Preconnect-Timing: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Einzige referenzierende smali | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 Java-Natives von `DGWTigonService` (found)

| Native | Signatur | Hinweis |
|--------|----------|---------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | fbjni-Hybrid-Konstruktor; zweiter String unbekannt (User-Agent oder Service-Name inferred) |
| `setProxyHostAndPort` | `(String, int, String)V` | Java-Wrapper: `setSystemProxyHostAndPort` übergibt `""` als drittes Argument, `setInAppProxyHostAndPort` übergibt einen Wert des Aufrufers |
| `preconnect` | `(String)V` | der Java-Konstruktor ruft es direkt nach `initHybrid` auf |
| `generateBugReport` | `()String` | Implementierungsadresse unbekannt |

Ist `tigonConnectionMigrationEnabled` gesetzt, erzeugt der Konstruktor zusätzlich `AndroidMNSConnectivityCallbacks` und leitet Netzwerk-Events an eine native Registry weiter (in smali gefunden; dieses Native liegt anderswo).

### 5.3 Natives Verhalten (inferred)

`initHybrid` liest rund 40 Felder von `DGWTigonClientConfig` über gecachte JNI-Field-IDs, füllt eine native `MinimalTigonHttpClientConfig`, holt oder erzeugt einen gemeinsamen „MNS“-Event-Loop (`getOrCreateSharedEventLoop`; Thread-Namen `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) und konstruiert `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. Der HTTP/2-, QUIC-(mvfst-) und TLS-(fizz-)Code liegt nicht in dieser Lib; er wird aus `libwhatsappmerged.so` aufgelöst (Importe `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `mns::EventLoop`-ctor / -dtor / `run`). Die Lib enthält keine Hostnamen, URLs, Schlüssel oder Tokens (found, Strings).

Ghidra-Bulk-Decompile (Research archive, 2.27.2.2, Namen vom Research archive-Autor wiederhergestellt, Bodies teils gelesen):

| Adresse | Wiederhergestellter Name | Tier |
|---------|--------------------------|------|
| `00105160` (7.572 B) | `DGWTigonService_initFromConfig` | inferred (Callees und Strings; Feld-zu-Struct-Zuordnung nicht verifiziert) |
| `00107730` (1.484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (liest `mHybridData`, wirft NPE bei null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); Body der Registrierungs-Lambda nicht gelesen | found (Aufruf), unknown (Body) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (liefert ein gespeichertes Timestamp-Feld; Offset unbekannt) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` und `ro.arch` gegen `exynos9810`, um einen Atomics-Pfad zu wählen | inferred (per Analogie zu `libsigmux`) |

### 5.4 `DGWTigonClientConfig`-Felder (found, 2.27.2.2, `.field`-Liste; Builder-Begleiter `X/YWa`)

| Gruppe | Felder |
|--------|--------|
| Transport toggles | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Timeouts / limits (Sekunden, außer bei `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / threads | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Connection migration | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Connection lifecycle | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Telemetry / debug | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Misc | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

Die Überschneidung mit `TigonHttpClientConfig` (Abschnitt 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`) zeigt, dass `DGWTigonService` ein zweiter, DGW-orientierter Tigon-Client mit denselben Knob-Familien ist. Die `*ForTunnel`-Felder verbinden ihn nur über den Namen mit den DGW-Tunnel-Tags (Abschnitt 4.2) (inferred).

Welche Java-Komponenten `DGWTigonService` mit welchen Werten konstruieren und ob er irgendeinen WhatsApp-Chat-Traffic trägt: `unknown`.

---

## 6. Wo Tigon Traffic trägt

Nur die mit found markierten Zeilen haben einen Codepfad dahinter. Alles andere ist eine aus Klassennamen und Konfiguration inferred Rolle.

### 6.1 Traffic-Karte

| Traffic | Route | Tier |
|---------|-------|------|
| GraphQL via Pando | `PandoTigonService` führt Pando-Ausführungen über Tigon aus | found (Klasse); Routing pro Query inferred |
| GraphQL über chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (Tigon-Service, gestützt auf den chatd-Client), ein w:mex-Pfad | Namen found; Routing inferred (siehe WA_NOISE_TRANSPORT Abschnitt 13) |
| Media download | Tigon-basierte Download-Implementierung (`C43481Ixw` in 2.26.41.6 WA_MEDIA_UPLOAD; Tigon-Property-IDs **37982**, **38437** setzen den Request-Timeout) | found (2.26.41.6); ID nicht neu aufgelöst |
| Media upload | `HttpsFormPost` ist eine eigene Klasse; Soloader-Namen `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (nur smali / `MergedSoMapping` und `X/0CD`, in keiner `Libs/*.so`-String-Tabelle) | found (Namen); Nutzung inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, Relay-Enum (Abschnitt 8) | found |
| Noise gateway VM channel | `/v1/noise` über Tigon mit Attestierung (Abschnitt 7) | found (Strings); Zweck inferred |
| Realtime streams | DGW-Request-Streams über Tigon (Abschnitt 4) | found (Namen); Nutzer inferred |
| Chat-Stanzas (E2E-Nachrichten, Receipts, Presence) | **chatd** (Java-Noise-XX über rohes TCP), nicht Tigon | found; siehe WA_NOISE_TRANSPORT |

### 6.2 Bezug zu chatd

Tigon / DGW ist ein von der chatd-Noise-Verbindung getrennter Transport: anderer Java-Stack, anderer Handshake-Code und anderer Träger. Die Trennung ist nicht absolut (Abschnitt 7: innerhalb von Tigon existiert ein Noise-Kanal, und `WATigonMexdServiceHolder` überbrückt chatd-GraphQL in einen Tigon-Service). Weder WA_NOISE_TRANSPORT noch das Research archive bilden das Routing pro Feature erschöpfend ab: `inferred`.

### 6.3 Proxy- und System-Proxy-Behandlung (found, IDs aus 2.26.41.6)

| Punkt | Detail |
|-------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon liest `http.proxyHost` / `https.proxyHost` selbst, mit einem Direct-Fallback-Schalter (`isSystemProxyDirectFallbackEnabled`); unabhängig vom In-App-Proxy-Service |
| In-app proxy | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) ruft `setInAppProxyHostAndPort` auf; übersprungen, wenn die Flags **26734** / **26735** (Tigon) oder **19905** / **19906** (WA-Proxy) an sind, ein User-Proxy existiert, ein System-Proxy gesetzt ist oder der Probe bereits erfolgreich war |
| Psiphon / user proxy | Tigon-Routen sind deaktiviert, solange ein User-Proxy existiert; Details in WA_CENSORSHIP_CIRCUMVENTION Abschnitte 4.6 und 8 |
| Tigon kein chatd-Transport | der Proxy-Service speist Tigon und HTTP-Clients; chatd nutzt eine eigene Sequenz |

Flag-IDs stammen aus 2.26.41.6; sie wurden in 2.27.2.2 nicht neu aufgelöst (`unknown`, ob unverändert).

---

## 7. Tigon Noise channel (`com/crossapp/tigonhttp/noise`)

Ein zweiter Noise-Stack liegt innerhalb von Tigon (nativ, Strings und Klassennamen). Das vollständige chatd-Noise steht in WA_NOISE_TRANSPORT; die VM-/Agent-Nutzung des Kanals in WA_HATCH_MUSE. Dieser Abschnitt listet nur die Tigon-seitige Oberfläche.

### 7.1 Klassen (found, 2.27.2.2)

| Paket | Klassen |
|-------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enums und Konfiguration (found)

| Punkt | Werte / Felder |
|-------|----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (passt zu `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | Top-Level-Bool, Gate für den Noise-fähigen Client |
| `NoiseChannelManagerHolder`-Natives | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| `TigonNoiseGatewayCarrier`-Natives | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (Endpoint, Listen, Schlüssel-Bytes, Attestation-Verifier), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Native Seite (found, Strings und Symbole)

| Wo | Evidenz |
|----|---------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| SEV-SNP-Verifier (Research archive, 2.26.49.6 bis 2.27.2.2) | Rust-Pfad `TigonNoise/rust/sev_verifier` ersetzt durch C++ `NoiseSevSnpAttestationVerifierCpp` mit `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) und `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (Namen found; Interpretation inferred) |
| JNI-Signatur | Tigon-Noise-Gateway `startNative` bekam vor dem Verifier `Integer`, `Boolean` und vier `Integer`-Parameter; Bedeutung unknown |
| `libffsingletonmerged.so` | keine Noise-Strings (Research archive 2.27.2.2) |

Das Verhältnis dieses Noise-Stacks zum chatd-Handshake (gemeinsamer Code, Pattern, Framing) ist `unknown`; WA_NOISE_TRANSPORT Abschnitt 16 hält fest, dass sie nicht zu verwechseln sind.

---

## 8. OHTTP-Relay-Konfiguration (found, 2.27.2.2)

| Punkt | Wert | Tier |
|-------|------|------|
| `TigonHttpClientConfig$Ohai` | Felder in Abschnitt 3; gefüllt in einem Konfig-Builder (`X/0ql` in 2.27.2.2, `X/0jQ` in 2.26.49.6 laut Research archive; beide obfuskiert) | found |
| Relay-Enum `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Nutzer des Enums | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Cloudflare-Eintrag neu ggü. 2.26.49.6 | `unknown` (kein 49.6-Baum zum Diffen) | unknown |
| Ob DGW- oder Tigon-Streams OHAI Private Processing tragen | Tigon-Hälfte (Konfig + Relay-Endpunkte) ist found; DGW-Beteiligung ist `inferred`, unbestätigt | found / inferred |

Die OHAI-Krypto selbst (`libohai.so`) steht in WA_NATIVE_LIBS; diese Endpunkte sind Konfigurationskonstanten, kein Beleg für beobachteten Traffic.

---

## 9. `libtigon-ue-reporter.so`

JNI-Reporter, der Tigon-„Unexpected Events“ (Anomalien auf Netzwerkebene) an Java-Telemetrie weiterreicht. Keine WhatsApp-Protokolllogik: keine Krypto- oder Protokoll-Strings oder -Importe (found).

| Fakt | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Größe | 16.592 B | 16.776 B (erneut geprüft) | found |
| sha256-Präfix | `3a0536d413056e39` | `f52af4242ca6cfce` (neu berechnet) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (Research archive) |
| Exports | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | identisch | found |
| Imported symbol set | md5 `164443bb…` | identischer md5 | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Funktionen (Ghidra) | 111 | 99 (96 identisch, 1 umbenannt, 2 neu, 14 entfernt) | found; Zuordnung per Fingerprint |

Java-API: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); nativ ruft `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` `getEventBuilder` auf, dann `annotate` pro Metadaten-Eintrag; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` installiert den Reporter (importiert aus `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` steht in der Java-Klasse (smali_classes13); `X/0EB` referenziert sie ebenfalls.

Urteil ggü. 2.26.49.6: nur neu gebaut. Hinzugekommen sind ein atomarer Fetch-Add-Helper (LSE `LDADD` vs. LL/SC) im `shared_ptr`-Refcount-Pfad und ein PLT-Trampolin; der 712 B große `report`-Body wurde durch Outlining neu aufgeteilt. Keine neuen Strings von Substanz (inferred, Research archive). Ob `report` bitgenau gleich funktioniert: unknown.

---

## 10. Native Komponenten

| Bibliothek | Größe (2.27.2.2) | Tigon-Rolle | Änderung ggü. 2.26.49.6 | Tier |
|------------|------------------|-------------|--------------------------|------|
| `libwhatsappmerged.so` | 7.645.488 B | Tigon-HTTP-Core (`crossapp::tigonhttp::*`), MNS-Service, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), fizz-TLS (`fizzy_*`-Exporte), Noise-Carrier-Adapter | +8 `_Z`-Exporte: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, `MinimalTigonHttpClient`-ctor, weitere (Research archive) | found |
| `libffsingletonmerged.so` | 2.419.144 B | `TigonServiceHolder`, `TigonRequest`-API, DGW-Client, `QlogCollector`, falco-/onefabric-Telemetrie; NEEDED enthält jetzt `libdgw-tigon-service.so` | kleine Änderung, +39.904 B | found |
| `libdgw-tigon-service.so` | 45.880 B | DGW-Tigon-Service-Glue (Abschnitt 5) | neu | found |
| `libtigon-ue-reporter.so` | 16.776 B | Unexpected-Event-Telemetrie (Abschnitt 9) | nur neu gebaut | found |
| `mnscertificateverifier` | nicht untersucht | geladen neben `dgw-tigon-service` in `DGWTigonService.<clinit>`; ob nativer Code hineinruft, ist unbekannt | unknown | found (Laden), unknown (Nutzung) |

Katalogeinträge zu denselben Libs (Hashes, Decompile-Abdeckung, Downloads) stehen in WA_NATIVE_LIBS.

### 10.1 Footprint-Zähler (found, metrikabhängig)

| Anzahl (smali, Zeilen mit Groß-/Kleinschreibung) | 2.26.36.1 | 2.27.2.2 |
|--------------------------------------------------|-----------|----------|
| `tigon` | ~3.982 | 5.167 |
| `Tigon` | ~3.245 | 4.653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1.238 |
| `chatd` | ~155 | 225 |

Vorkommenszahlen (nicht Zeilen): `tigon` 6.404 (2.26.49.6) bis 7.700 (2.27.2.2); `distribgw` (Groß-/Kleinschreibung ignoriert) 748 bis 787; `chatd` 195 bis 229. Das Research archive markiert die Metrik (Zeilen vs. Vorkommen, Behandlung der Schreibweise) als zwischen den Durchläufen verschieden, daher ist nur die Richtung (größerer Tigon-Footprint) aussagekräftig.

---

## 11. Versionshistorie dieser Oberfläche

| Version | Änderung | Tier |
|---------|----------|------|
| 2.26.36.1 | Tigon-/DGW-Inventar erstmals dokumentiert aus `libffsingletonmerged.so` und smali | found |
| 2.26.49.6 | `com/crossapp/tigonhttp/noise` gefunden (Tigon über Noise); `TigonHttpClientConfig$Ohai` gefunden, gefüllt von `X/0jQ` mit Fastly-Relay-Endpunkten; Rust-Transport-Factory-Klassen und DGW-Stream-Group-Retry-/Override-Konfigs tauchten auf | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` neu; Pakete `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter` gesehen; Cloudflare-Relay-Eintrag vorhanden; SEV-SNP-Verifier von Rust-Pfad-Strings auf C++-Namen umgestellt; `JDGWClient.initHybrid` bekam `HardcodedIpSuppressionChecker`; Tag `DGW_TUNNEL_MUSE` | found |

---

## 12. Wichtige Unterscheidungen

| Nicht verwechseln | Detail |
|-------------------|--------|
| Tigon vs chatd | Tigon ist Metas HTTP-/Stream-Client; chatd ist WhatsApps Java-Noise-XX-Verbindung für Stanzas |
| Tigon Noise channel vs chatd Noise | verschiedene Stacks (nativ, WebSocket-Träger, Attestierung) vs. Java, rohes TCP; gleicher Pattern-Name besagt nichts |
| `DGWTigonService` vs `DGWClient` | Ersteres ist ein Tigon-HTTP/QUIC-Service-Holder (Java + `libdgw-tigon-service.so`); Letzteres ist der DistribGW-Stream-Client in `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` vs HTTP stack | die Lib ist reiner Glue; der Stack selbst liegt in `libwhatsappmerged.so` |
| `enable_http3` vs `quicEnabled` | `enable_http3` steht nur in `libffsingletonmerged.so`; `quicEnabled` / `quicKnobs` stehen in der DGW-Lib und ihrer Java-Konfig |
| DGW-Stream-Label `XPLAT_RS_MQTT` vs ein MQTT-Client | nur ein Label; im APK existiert kein MQTT-Client |
| `WATokenResolver` | verschachtelt in `WATigonAsyncAuthServiceHolder`, keine Top-Level-Klasse |
| `fftigonuploadimpl`-Namen | Soloader-/smali-Namen, keine nativen Strings |
| Config presence vs use | jedes Flag in Abschnitt 3 und 5.4 ist ein Feldname; kein Wert und keine Aktivierung wurde beobachtet |

---

## 13. Gesamtbild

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

Kästen zeigen Klassen- und Symbolbeziehungen (found). Pfeile zeigen die aus Namen implizierte Datenrichtung; es wurde kein Traffic beobachtet.

---

## 14. Hinweise / Grenzen

Nur statische Analyse (smali-Klassen- und Feldlisten, ELF-Symbole, `strings -a`, Research archive-Evidenz). Nichts ist `tested`; es wurde kein Traffic mitgeschnitten oder abgefangen.

Für diesen Report gegen den 2.27.2.2-Consumer-Baum erneut geprüft: Tigon-, noise-, dgw- und pando-Klassenlisten, alle Feldlisten der `TigonHttpClientConfig`-Sektionen, die `DGWTigonClientConfig`-Feldliste, die `X/G81`-Relay-Konstanten, `libdgw-tigon-service.so` und `libtigon-ue-reporter.so` (Größe / sha256 / NEEDED / Schlüsselsymbole), ausgewählte Strings in `libffsingletonmerged.so` und `libwhatsappmerged.so`. Alles Übrige (Trefferzahlen, Ghidra-Funktionsnamen, 49.6-Vergleiche, 2.26.41.6-Flag-IDs und Klassen-IDs) stammt aus dem Research archive und behält sein eigenes Versions-Tag.

| # | Unbekannt / nicht verifiziert | Tier |
|---|-------------------------------|------|
| 1 | Wire-Protokoll für echten Traffic: HTTP/2 vs. HTTP/3-QUIC (nur Konfigurationsoptionen) | unknown |
| 2 | DGW-Stream-Framing und die MQTT-über-Request-Stream-Kodierung | unknown |
| 3 | Routing pro Feature zwischen chatd, Tigon und DGW | inferred |
| 4 | Ob DGW OHAI-Private-Processing-Streams, GraphQL-Subscriptions oder Meta AI trägt | inferred |
| 5 | Welche Java-Komponenten `DGWTigonService` konstruieren und mit welchen Konfigurationswerten | unknown |
| 6 | Ob QUIC, PQC, fizz mobile oder Connection Migration in Produktion aktiv sind (servergesteuert) | unknown |
| 7 | Edge-Hostnamen und Endpunkte, die Tigon und DGW nutzen (bekannt sind nur `gateway.facebook.com` und die Relay-URLs) | unknown |
| 8 | Body der fbjni-Registrierungs-Lambda und `generateBugReport` in `libdgw-tigon-service.so`; Bedeutung des zweiten `initHybrid`-Strings und des `getPreconnectIssuedAt`-Feldes | unknown |
| 9 | Bedeutung des `assets/native_deps.txt`-Tags `73` und der `X/0EB`-Lib-Liste | unknown |
| 10 | Ob `mnscertificateverifier` aus `libdgw-tigon-service.so` aufgerufen wird | unknown |
| 11 | Ob der Tigon-Noise-Kanal Code mit dem chatd-Handshake teilt; Bedeutung der neuen `startNative`-Knobs | unknown |
| 12 | Ob der Cloudflare-OHTTP-Relay-Eintrag und `AndroidMNSConnectivityCallbacks` ggü. 2.26.49.6 neu sind (kein 49.6-Baum zum Diffen) | unknown |
| 13 | Ob `report` in `libtigon-ue-reporter.so` bitgenau gleich 2.26.49.6 ist | unknown |
| 14 | Business 2.27.2.2: Präsenz von `libdgw-tigon-service.so` aus Research archive-Fakten, hier nicht erneut aufgelistet | not re-verified |
| 15 | Obfuskierte IDs (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) und Flag-IDs (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) stammen aus 2.26.41.6; in 2.27.2.2 nicht neu aufgelöst | not re-verified |
| 16 | `X/0jQ` (49.6) vs. `X/0ql` (2.27.2.2) als `Ohai`-Konfig-Builder: beide aus dem Research archive, nicht erneut geöffnet | not re-verified |
| 17 | Zwecke von `DGW_TUNNEL_MUSE` und `XPLAT_RS_STARGATE` (nur Namen) | inferred |
| 18 | Vergleichbarkeit der Trefferzahl-Metrik zwischen Research archive-Durchläufen | inferred |
