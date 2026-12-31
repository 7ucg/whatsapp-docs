# WhatsApp Tigon Transport — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Meta Tigon network stack as shipped in WhatsApp Android (consumer and Business): Java class families, `TigonHttpClientConfig` sections, WhatsApp wiring (auth, priority, queue, retry, proxy), DistribGW (DGW) request-stream gateway, `DGWTigonService` and `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, Tigon-over-Noise channel, OHTTP relay config, relation to chatd, evidence tiers and unknowns

---

## 1. Overview

Tigon is Meta's cross-platform native HTTP client. WhatsApp Android embeds it next to its own Noise chatd connection (see [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). The stack is split between Java wrappers (non-obfuscated package names), JNI glue libs and the heavy native code in `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) and `libffsingletonmerged.so` (Tigon service holder, DGW client). Nothing in this report is `tested`: all claims are static (smali class lists, `strings -a`, ELF symbols, research archive evidence). Roles are `inferred` from names unless a call path is stated.

| Component | What it is | Where | Tier |
|-----------|-----------|-------|------|
| Tigon HTTP client | `TigonHttpClient` + `TigonHttpClientConfig` (13 nested config sections), native `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Tigon core | `com/facebook/tigon/**`: request builder, service holder, interceptors, HUC bridge, observers, error reporter | classes9 / 13 / 15 / 16 | found |
| WhatsApp wiring | auth token resolver, priority calculator, queue policy, user-agent interceptor, HUC client, Pando and Mexd holders | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | Meta network stack under Tigon (`facebook::tigon::mns::TigonMNSService` and friends; HTTP/2, HTTP/3 via mvfst, WebSocket factory) | `libwhatsappmerged.so` | found (symbols); behaviour unknown |
| DGW client | DistribGW realtime request-stream gateway client and builders | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| DGW Tigon service | `DGWTigonService` + native `libdgw-tigon-service.so`, new in 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`, 45,880 B lib | found; role inferred |
| Tigon Noise channel | second Noise stack inside Tigon (attested gateway channel) | `com/crossapp/tigonhttp/noise/*` | found; purpose inferred |
| Unexpected-event reporter | `libtigon-ue-reporter.so` telemetry JNI | `com/facebook/tigon/unexpectedeventreporter/` | found |

Separate scopes in other reports (cross-links, not repeated here): chatd Noise XX handshake and framing in WA_NOISE_TRANSPORT (section 13 lists Tigon/DGW beside it); Psiphon / SOCKS proxy consumers in [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (section 8); the attested Noise-gateway VM channel in [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md); media download/upload in [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md); the per-library catalog in [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 Evidence basis and versions

| Source | Version | Notes |
|--------|---------|-------|
| Research archive `Protocols/tigon-transport` (original inventory) | 2.26.36.1 | class and string inventory; re-verified at 2.26.49.6 and 2.27.2.2 |
| Research archive re-verification and adversarial recheck | 2.26.49.6 / 2.27.2.2 | spot checks, not a full re-analysis |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | first documented 2026-12-30; partial Ghidra bulk decompile |
| Research archive `native-libs/libtigon-ue-reporter.so` | 2.26.36.1 symbols, 2.27.2.2 delta | rebuild-only verdict vs 2.26.49.6 |
| Own re-check for this report | 2.27.2.2 consumer apktool tree + `Libs/` | class lists, `.field` lists of config classes, enum constants, ELF size / sha256 / NEEDED, selected `strings -a` |
| Business 2.27.2.2 | 2.27.2.2 | `DGWTigonService` smali present (`smali_classes16`); lib presence taken from research archive facts, not re-listed |

Obfuscated `X/*` ids rotate per build and are version-tagged wherever they appear. The `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` names are not obfuscated and were re-found in 2.27.2.2.

---

## 2. Tigon HTTP client

### 2.1 Class families (found, 2.27.2.2)

| Package / class | Role (from name and members) | Tier |
|-----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | Java façade over the native client; holds the service holder | found |
| `TigonHttpClientConfig` (+ 13 nested sections, section 3) | config object read by JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | queue and retry policy holders, event-loop thread, chunked request bodies | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: `HttpURLConnection` bridge over Tigon | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | observable and observer data, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | network-change callbacks into the MNS registry (classes15; new package since the 2.26.49.6 check) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | Java side of `libtigon-ue-reporter.so` (section 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | Pando GraphQL executions over Tigon; `PandoTigonConfig` fields `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` carries `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` and `purpose` (obfuscated enum types `X/FRW`, `X/FRX`, 2.27.2.2). Native exports in `libffsingletonmerged.so` match: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Native entry points (found, smali `native` methods, 2.27.2.2)

| Class | Native | Signature note |
|-------|--------|----------------|
| `TigonHttpClientBase` | `initHybrid` | takes `TigonHttpClientConfig`, two strings, scheduled + plain executors, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, a `Function0` |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | preconnect for HTTP and WebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | proxy hooks (consumer: section 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | lifecycle, event loop, diagnostics |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | native wrapper that asks the Java resolver for a token per request |
| `WATigonMexdServiceHolder` (extends `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | Tigon service whose backend is the chatd GraphQL client (section 5.2) |

### 2.3 WhatsApp wiring (found)

| Class | Role | Tier |
|-------|------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ nested `$WATokenResolver`, `$WATokenResolverResult`) | attaches the WhatsApp auth token to Tigon requests; the resolver is a nested class, there is no top-level `WATokenResolver` | found; token contents not read |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | request prioritization | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | queue policy | found |
| `com/whatsapp/infra/tigon/WAHucClient` | `HttpURLConnection`-over-Tigon client | found |
| `WAUserAgentInterceptor` | user-agent interceptor (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | HTTP client for TEE / OHTTP traffic; consults a fwdproxy host property only inside E2E mode (see [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | GraphQL over the chatd connection exposed to Tigon as a service | names found; routing inferred |

---

## 3. `TigonHttpClientConfig` sections (found, 2.27.2.2)

Field names come from the `.field` lists of the smali classes. Values are server / config driven and `unknown` unless stated. Types: `Z` bool, `I` int, `J` long, `S` string.

| Section | Fields |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (hedged race for the Giphy path; purpose inferred from names) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Observations:
- `forceHttp2*`, `http3EnableExtendedConnect` and the `Quic` section show HTTP/2 and HTTP/3 are both configurable (found). Which one carries real traffic is `unknown` (section 9).
- `Tls.pqcEnabled` and `Tls.fizzMobileEnabled` name a post-quantum TLS option and the Fizz mobile TLS stack; whether either is turned on in production is `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` names a credential-header allowlist; the list contents are config, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` are test hooks; the TEE fwdproxy property use is documented in WA_DEV_BETA_FEATURES (inside E2E mode only).

---

## 4. DistribGW (DGW)

### 4.1 Java classes (found, 2.27.2.2)

| Package | Classes | Notes |
|---------|---------|-------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | spread over classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | section 5 |

### 4.2 Native strings in `libffsingletonmerged.so` (found, `strings -a`, 2.27.2.2; plus smali-only labels)

| String | Reading |
|--------|---------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | per-stream-type counters for an MQTT-labelled request stream |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | second stream type label |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | tunnel tags: a DGW stream tunneled over a Tigon connection |
| `DGW_TUNNEL_MUSE` | new tunnel tag since 2.26.49.6 (research archive delta); purpose inferred (name only) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | connection throttling |
| `enable_http3` | only in this lib (not in `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (smali only) | background ping, zero-rating context |
| `QlogCollector::GetInstance` / `getLogs` | QUIC qlog collection (exports, `facebook::distribgw::client`) |
| `wa_request_stream` | stream group label; found in smali (`X/Xdp`, 2.27.2.2), in no `Libs/*.so` string table |

DGW is not an MQTT broker client: `mqtt` is marginal in smali and only appears as stream-type labels and analytics event names (found, matches WA_NOISE_TRANSPORT section 13). Research archive delta 2.27.2.2 for `libffsingletonmerged.so` (found strings, purposes inferred): `JDGWClient.initHybrid` gained a trailing `HardcodedIpSuppressionChecker` argument (`shouldSuppressHardcodedIp`), `DGWDomainDecider` handling (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 Who uses DGW (found / inferred)

| Item | State | Tier |
|------|-------|------|
| App-side registration | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` is the only app registration found (telemetry streaming) | found |
| DGW client construction | built with domain `gateway.facebook.com`, `DGWFallbackConfig` null (all-off), personalization config null (class `AbstractC20460pC`, 2.26.41.6, from WA_CENSORSHIP_CIRCUMVENTION section 8; the id was not re-resolved in 2.27.2.2) | found (2.26.41.6) |
| Fallback behaviour | `DGWFallbackConfig` has `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; the Java builder never enables it, native defaults unknown | found / unknown |
| DGW as chatd fallback | not present; nothing links DGW to blocked-chatd recovery | inferred from absence |
| DGW as realtime push for GraphQL subscriptions, Meta AI, OHAI Private Processing | proposed in the research archive; no flow traced | inferred (unconfirmed) |

---

## 5. `DGWTigonService` and `libdgw-tigon-service.so` (new in 2.27.2.2)

### 5.1 Facts

| Fact | Value | Tier |
|------|-------|------|
| Absent from 2.26.49.6 | yes; consumer and Business both ship it in 2.27.2.2 (Business: smali present, lib per research archive) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45,880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (re-computed, matches research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Exports (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), typeinfo of `DGWTigonService` | found |
| Natives | no `Java_*` symbols; registered through fbjni from `JNI_OnLoad` | found |
| Java loader | `<clinit>` of `DGWTigonService` loads `dgw-tigon-service`, then `mnscertificateverifier` through `X/0CD.A08` (2.27.2.2); `X/0EB` lists the lib (index `0x3d`); `assets/native_deps.txt` has `dgw-tigon-service 73` | found; list and tag meaning unknown |
| Linked from | `libffsingletonmerged.so` lists it in NEEDED and imports `getPreconnectIssuedAt` (preconnect timing: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Only referencing smali | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 Java natives of `DGWTigonService` (found)

| Native | Signature | Note |
|--------|-----------|------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | fbjni hybrid constructor; second string unknown (user agent or service name inferred) |
| `setProxyHostAndPort` | `(String, int, String)V` | Java wrappers: `setSystemProxyHostAndPort` passes `""` as third arg, `setInAppProxyHostAndPort` passes a caller value |
| `preconnect` | `(String)V` | the Java constructor calls it right after `initHybrid` |
| `generateBugReport` | `()String` | implementation address unknown |

If `tigonConnectionMigrationEnabled`, the constructor also creates `AndroidMNSConnectivityCallbacks` and forwards network events to a native registry (found in smali; that native lives elsewhere).

### 5.3 Native behaviour (inferred)

`initHybrid` reads about 40 fields of `DGWTigonClientConfig` through cached JNI field ids, fills a native `MinimalTigonHttpClientConfig`, gets or creates a shared "MNS" event loop (`getOrCreateSharedEventLoop`; thread names `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) and constructs `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. The HTTP/2, QUIC (mvfst) and TLS (fizz) code is not in this lib; it is resolved from `libwhatsappmerged.so` (imports `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `mns::EventLoop` ctor / dtor / `run`). The lib contains no hostnames, URLs, keys or tokens (found, strings).

Ghidra bulk decompile (research archive, 2.27.2.2, names restored by the research archive author, bodies partly read):

| Address | Restored name | Tier |
|---------|---------------|------|
| `00105160` (7,572 B) | `DGWTigonService_initFromConfig` | inferred (callees and strings; field-to-struct mapping not verified) |
| `00107730` (1,484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (reads `mHybridData`, throws NPE when null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); registration lambda body not read | found (call), unknown (body) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (returns a stored timestamp field; offset unknown) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` and `ro.arch` vs `exynos9810` to pick an atomics path | inferred (by analogy with `libsigmux`) |

### 5.4 `DGWTigonClientConfig` fields (found, 2.27.2.2, `.field` list; builder companion `X/YWa`)

| Group | Fields |
|-------|--------|
| Transport toggles | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Timeouts / limits (seconds unless `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / threads | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Connection migration | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Connection lifecycle | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Telemetry / debug | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Misc | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

Overlap with `TigonHttpClientConfig` (section 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`) shows `DGWTigonService` is a second, DGW-oriented Tigon client with the same knob families. The `*ForTunnel` fields tie it to the DGW tunnel tags (section 4.2) by name only (inferred).

Which Java components construct `DGWTigonService`, with what values, and whether it carries any WhatsApp chat traffic: `unknown`.

---

## 6. Where Tigon carries traffic

Only the rows marked found have a code path behind them. Everything else is a role inferred from class names and config.

### 6.1 Traffic map

| Traffic | Route | Tier |
|---------|-------|------|
| GraphQL via Pando | `PandoTigonService` runs Pando executions over Tigon | found (class); per-query routing inferred |
| GraphQL over chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (Tigon service backed by the chatd client), a w:mex path | names found; routing inferred (see WA_NOISE_TRANSPORT section 13) |
| Media download | Tigon-based download implementation (`C43481Ixw` in 2.26.41.6 WA_MEDIA_UPLOAD; Tigon property ids **37982**, **38437** set request timeout) | found (2.26.41.6); id not re-resolved |
| Media upload | `HttpsFormPost` is a separate class; soloader names `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (smali / `MergedSoMapping` and `X/0CD` only, in no `Libs/*.so` string table) | found (names); the use is inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, relay enum (section 8) | found |
| Noise gateway VM channel | `/v1/noise` over Tigon with attestation (section 7) | found (strings); purpose inferred |
| Realtime streams | DGW request streams over Tigon (section 4) | found (names); users inferred |
| Chat stanzas (E2E messages, receipts, presence) | **chatd** (Java Noise XX over raw TCP), not Tigon | found; see WA_NOISE_TRANSPORT |

### 6.2 Relation to chatd

Tigon / DGW is a transport separate from the chatd Noise connection: different Java stack, different handshake code and carrier. The separation is not absolute (section 7: a Noise channel exists inside Tigon, and `WATigonMexdServiceHolder` bridges chatd GraphQL into a Tigon service). Neither WA_NOISE_TRANSPORT nor the research archive maps per-feature routing exhaustively: `inferred`.

### 6.3 Proxy and system-proxy handling (found, ids from 2.26.41.6)

| Item | Detail |
|------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon reads `http.proxyHost` / `https.proxyHost` itself, with a direct-fallback switch (`isSystemProxyDirectFallbackEnabled`); independent of the in-app proxy service |
| In-app proxy | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) calls `setInAppProxyHostAndPort`; skipped when flags **26734** / **26735** (Tigon) or **19905** / **19906** (WA proxy) are on, a user proxy exists, a system proxy is set, or the probe already succeeded |
| Psiphon / user proxy | Tigon routes are disabled while a user proxy exists; details in WA_CENSORSHIP_CIRCUMVENTION sections 4.6 and 8 |
| Tigon not a chatd transport | the proxy service feeds Tigon and HTTP clients; chatd uses its own sequence |

Flag ids are 2.26.41.6; they were not re-resolved at 2.27.2.2 (`unknown` whether unchanged).

---

## 7. Tigon Noise channel (`com/crossapp/tigonhttp/noise`)

A second Noise stack lives inside Tigon (native, strings and class names). Full chatd Noise is in WA_NOISE_TRANSPORT; the VM / agent use of the channel is in WA_HATCH_MUSE. This section lists only the Tigon-side surface.

### 7.1 Classes (found, 2.27.2.2)

| Package | Classes |
|---------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enums and config (found)

| Item | Values / fields |
|------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (matches `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | top-level bool, gate for the Noise-aware client |
| `NoiseChannelManagerHolder` natives | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| `TigonNoiseGatewayCarrier` natives | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (endpoint, lists, key bytes, attestation verifier), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Native side (found strings and symbols)

| Where | Evidence |
|-------|----------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| SEV-SNP verifier (research archive, 2.26.49.6 to 2.27.2.2) | Rust path `TigonNoise/rust/sev_verifier` replaced by C++ `NoiseSevSnpAttestationVerifierCpp` with `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) and `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (names found; interpretation inferred) |
| JNI signature | Tigon Noise gateway `startNative` gained `Integer`, `Boolean` and four `Integer` parameters before the verifier; meaning unknown |
| `libffsingletonmerged.so` | no Noise strings (research archive 2.27.2.2) |

The relation between this Noise stack and the chatd handshake (shared code, pattern, framing) is `unknown`; WA_NOISE_TRANSPORT section 16 states they are not to be confused.

---

## 8. OHTTP relay configuration (found, 2.27.2.2)

| Item | Value | Tier |
|------|-------|------|
| `TigonHttpClientConfig$Ohai` | fields in section 3; filled in a config builder (`X/0ql` in 2.27.2.2, `X/0jQ` in 2.26.49.6 per research archive; both obfuscated) | found |
| Relay enum `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Users of the enum | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Cloudflare entry new vs 2.26.49.6 | `unknown` (no 49.6 tree to diff) | unknown |
| Whether DGW or Tigon streams carry OHAI Private Processing | Tigon half (config + relay endpoints) is found; DGW involvement is `inferred`, unconfirmed | found / inferred |

OHAI crypto itself (`libohai.so`) is in WA_NATIVE_LIBS; these endpoints are config constants, not evidence of observed traffic.

---

## 9. `libtigon-ue-reporter.so`

JNI reporter that forwards Tigon "unexpected events" (network-layer anomalies) to Java telemetry. Not WhatsApp protocol logic: no crypto or protocol strings or imports (found).

| Fact | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Size | 16,592 B | 16,776 B (re-checked) | found |
| sha256 prefix | `3a0536d413056e39` | `f52af4242ca6cfce` (re-computed) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| Exports | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | identical | found |
| Imported symbol set | md5 `164443bb…` | identical md5 | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Functions (Ghidra) | 111 | 99 (96 identical, 1 renamed, 2 added, 14 removed) | found; matching fingerprint-based |

Java API: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); native `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` calls `getEventBuilder`, then `annotate` per metadata entry; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` installs the reporter (imported from `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` is in the Java class (smali_classes13); `X/0EB` references it too.

Verdict vs 2.26.49.6: rebuild only. Added code is an atomic fetch-add helper (LSE `LDADD` vs LL/SC) in the `shared_ptr` refcount path and a PLT trampoline; the 712 B `report` body was re-split by outlining. No new strings of substance (inferred, research archive). Whether `report` behaves bit-for-bit the same: unknown.

---

## 10. Native components

| Library | Size (2.27.2.2) | Tigon role | Change vs 2.26.49.6 | Tier |
|---------|-----------------|------------|---------------------|------|
| `libwhatsappmerged.so` | 7,645,488 B | Tigon HTTP core (`crossapp::tigonhttp::*`), MNS service, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), fizz TLS (`fizzy_*` exports), Noise carrier adapter | +8 `_Z` exports: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, `MinimalTigonHttpClient` ctor, others (research archive) | found |
| `libffsingletonmerged.so` | 2,419,144 B | `TigonServiceHolder`, `TigonRequest` API, DGW client, `QlogCollector`, falco / onefabric telemetry; NEEDED now includes `libdgw-tigon-service.so` | minor change, +39,904 B | found |
| `libdgw-tigon-service.so` | 45,880 B | DGW Tigon service glue (section 5) | new | found |
| `libtigon-ue-reporter.so` | 16,776 B | unexpected-event telemetry (section 9) | rebuild only | found |
| `mnscertificateverifier` | not examined | loaded next to `dgw-tigon-service` in `DGWTigonService.<clinit>`; whether native code calls into it is unknown | unknown | found (load), unknown (use) |

Catalog entries for the same libs (hashes, decompile coverage, downloads) are in WA_NATIVE_LIBS.

### 10.1 Footprint counters (found, metric-dependent)

| Count (smali, case-sensitive lines) | 2.26.36.1 | 2.27.2.2 |
|-------------------------------------|-----------|----------|
| `tigon` | ~3,982 | 5,167 |
| `Tigon` | ~3,245 | 4,653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1,238 |
| `chatd` | ~155 | 225 |

Occurrence counts (not lines): `tigon` 6,404 (2.26.49.6) to 7,700 (2.27.2.2); `distribgw` (case-insensitive) 748 to 787; `chatd` 195 to 229. The research archive flags the metric (lines vs occurrences, case handling) as different between passes, so only the direction (larger Tigon footprint) is meaningful.

---

## 11. Version history of this surface

| Version | Change | Tier |
|---------|--------|------|
| 2.26.36.1 | Tigon / DGW inventory first documented from `libffsingletonmerged.so` and smali | found |
| 2.26.49.6 | `com/crossapp/tigonhttp/noise` found (Tigon over Noise); `TigonHttpClientConfig$Ohai` found, filled by `X/0jQ` with Fastly relay endpoints; Rust transport factory classes and DGW stream-group retry / override configs appeared | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` new; `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter` packages seen; Cloudflare relay entry present; SEV-SNP verifier moved from Rust path strings to C++ names; `JDGWClient.initHybrid` gained `HardcodedIpSuppressionChecker`; `DGW_TUNNEL_MUSE` tag | found |

---

## 12. Key distinctions

| Do not confuse | Detail |
|----------------|--------|
| Tigon vs chatd | Tigon is Meta's HTTP/stream client; chatd is WhatsApp's Java Noise XX connection for stanzas |
| Tigon Noise channel vs chatd Noise | different stacks (native, WebSocket carrier, attestation) vs Java, raw TCP; equal pattern name implies nothing |
| `DGWTigonService` vs `DGWClient` | the first is a Tigon HTTP/QUIC service holder (Java + `libdgw-tigon-service.so`); the second is the DistribGW stream client in `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` vs HTTP stack | the lib is glue only; the stack itself is in `libwhatsappmerged.so` |
| `enable_http3` vs `quicEnabled` | `enable_http3` is only in `libffsingletonmerged.so`; `quicEnabled` / `quicKnobs` are in the DGW lib and its Java config |
| DGW stream label `XPLAT_RS_MQTT` vs an MQTT client | label only; no MQTT client exists in the APK |
| `WATokenResolver` | nested in `WATigonAsyncAuthServiceHolder`, not a top-level class |
| `fftigonuploadimpl` names | soloader / smali names, not native strings |
| Config presence vs use | every flag in sections 3 and 5.4 is a field name; no value or enablement was observed |

---

## 13. Complete picture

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

Boxes show class and symbol relations (found). Arrows show data direction implied by names; no traffic was observed.

---

## 14. Notes / limits

Static analysis only (smali class and field lists, ELF symbols, `strings -a`, research archive evidence). Nothing is `tested`; no traffic was captured or intercepted.

Re-checked for this report against the 2.27.2.2 consumer tree: Tigon, noise, dgw and pando class lists, all `TigonHttpClientConfig` section field lists, `DGWTigonClientConfig` field list, `X/G81` relay constants, `libdgw-tigon-service.so` and `libtigon-ue-reporter.so` size / sha256 / NEEDED / key symbols, selected strings in `libffsingletonmerged.so` and `libwhatsappmerged.so`. Everything else (hit counts, Ghidra function names, 49.6 comparisons, 2.26.41.6 flag ids and class ids) is taken from the research archive and keeps its own version tag.

| # | Unknown / not verified | Tier |
|---|------------------------|------|
| 1 | Wire protocol for real traffic: HTTP/2 vs HTTP/3-QUIC (config options only) | unknown |
| 2 | DGW stream framing and the MQTT-over-request-stream encoding | unknown |
| 3 | Per-feature routing between chatd, Tigon and DGW | inferred |
| 4 | Whether DGW carries OHAI Private Processing streams, GraphQL subscriptions or Meta AI | inferred |
| 5 | Which Java components construct `DGWTigonService` and with what config values | unknown |
| 6 | Whether QUIC, PQC, fizz mobile or connection migration are enabled in production (server-driven) | unknown |
| 7 | Edge hostnames and endpoints used by Tigon and DGW (only `gateway.facebook.com` and the relay URLs are known) | unknown |
| 8 | Body of the fbjni registration lambda and `generateBugReport` in `libdgw-tigon-service.so`; meaning of the `initHybrid` second string and of the `getPreconnectIssuedAt` field | unknown |
| 9 | Meaning of `assets/native_deps.txt` tag `73` and of the `X/0EB` library list | unknown |
| 10 | Whether `mnscertificateverifier` is called from `libdgw-tigon-service.so` | unknown |
| 11 | Whether the Tigon Noise channel shares code with the chatd handshake; meaning of the new `startNative` knobs | unknown |
| 12 | Whether the Cloudflare OHTTP relay entry and `AndroidMNSConnectivityCallbacks` are new vs 2.26.49.6 (no 49.6 tree to diff) | unknown |
| 13 | Whether `libtigon-ue-reporter.so` `report` is bit-for-bit equal to 2.26.49.6 | unknown |
| 14 | Business 2.27.2.2: `libdgw-tigon-service.so` presence from research archive facts, not re-listed here | not re-verified |
| 15 | Obfuscated ids (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) and flag ids (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) are 2.26.41.6; not re-resolved at 2.27.2.2 | not re-verified |
| 16 | `X/0jQ` (49.6) vs `X/0ql` (2.27.2.2) as the `Ohai` config builder: both taken from research archive, not re-opened | not re-verified |
| 17 | `DGW_TUNNEL_MUSE` and `XPLAT_RS_STARGATE` purposes (names only) | inferred |
| 18 | Hit-count metric comparability between research archive passes | inferred |
