<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp Transporte Tigon — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Stack de red Meta Tigon tal como se distribuye en WhatsApp Android (consumer y Business): familias de clases Java, secciones de `TigonHttpClientConfig`, integración de WhatsApp (auth, prioridad, cola, reintento, proxy), gateway de request-stream DistribGW (DGW), `DGWTigonService` y `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, canal Tigon-sobre-Noise, configuración del relay OHTTP, relación con chatd, niveles de evidencia y desconocidos

---

## 1. Visión general

Tigon es el cliente HTTP nativo multiplataforma de Meta. WhatsApp Android lo incorpora junto a su propia conexión Noise chatd (ver [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). El stack se reparte entre wrappers Java (nombres de paquete no ofuscados), libs JNI de enlace y el código nativo pesado en `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) y `libffsingletonmerged.so` (holder del servicio Tigon, cliente DGW). Nada de este informe es `tested`: todas las afirmaciones son estáticas (listas de clases smali, `strings -a`, símbolos ELF, evidencia del research archive). Los roles son `inferred` a partir de los nombres salvo que se indique una ruta de llamadas.

| Componente | Qué es | Dónde | Nivel |
|-----------|-----------|-------|------|
| Cliente HTTP Tigon | `TigonHttpClient` + `TigonHttpClientConfig` (13 secciones de config anidadas), nativo `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Núcleo Tigon | `com/facebook/tigon/**`: request builder, service holder, interceptores, puente HUC, observadores, reportador de errores | classes9 / 13 / 15 / 16 | found |
| Integración WhatsApp | resolvedor de token de auth, calculador de prioridad, política de cola, interceptor de user-agent, cliente HUC, holders de Pando y Mexd | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | stack de red de Meta bajo Tigon (`facebook::tigon::mns::TigonMNSService` y afines; HTTP/2, HTTP/3 vía mvfst, factory de WebSocket) | `libwhatsappmerged.so` | found (símbolos); comportamiento unknown |
| Cliente DGW | cliente del gateway de request-stream en tiempo real DistribGW y sus builders | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| Servicio Tigon DGW | `DGWTigonService` + `libdgw-tigon-service.so` nativa, nuevo en 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`, lib de 45.880 B | found; rol inferred |
| Canal Tigon Noise | segundo stack Noise dentro de Tigon (canal de gateway atestado) | `com/crossapp/tigonhttp/noise/*` | found; propósito inferred |
| Reportador de eventos inesperados | JNI de telemetría `libtigon-ue-reporter.so` | `com/facebook/tigon/unexpectedeventreporter/` | found |

Ámbitos separados en otros informes (enlaces cruzados, no se repiten aquí): handshake Noise XX y framing de chatd en WA_NOISE_TRANSPORT (la sección 13 lista Tigon/DGW a su lado); consumidores de proxy Psiphon / SOCKS en [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (sección 8); el canal atestado de VM Noise-gateway en [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md); descarga/subida de medios en [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md); el catálogo por librería en [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 Base de evidencia y versiones

| Fuente | Versión | Notas |
|--------|---------|-------|
| Research archive `Protocols/tigon-transport` (inventario original) | 2.26.36.1 | inventario de clases y strings; reverificado en 2.26.49.6 y 2.27.2.2 |
| Reverificación del research archive y recheck adversarial | 2.26.49.6 / 2.27.2.2 | comprobaciones puntuales, no un re-análisis completo |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | documentada por primera vez el 2026-12-30; decompilación Ghidra masiva parcial |
| Research archive `native-libs/libtigon-ue-reporter.so` | símbolos 2.26.36.1, delta 2.27.2.2 | veredicto de solo rebuild frente a 2.26.49.6 |
| Re-comprobación propia para este informe | árbol apktool consumer 2.27.2.2 + `Libs/` | listas de clases, listas `.field` de clases de config, constantes enum, tamaño ELF / sha256 / NEEDED, `strings -a` seleccionados |
| Business 2.27.2.2 | 2.27.2.2 | smali de `DGWTigonService` presente (`smali_classes16`); presencia de la lib tomada de los hechos del research archive, no re-listada |

Los ids ofuscados `X/*` rotan por build y llevan la etiqueta de versión dondequiera que aparecen. Los nombres `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` no están ofuscados y se volvieron a encontrar en 2.27.2.2.

---

## 2. Cliente HTTP Tigon

### 2.1 Familias de clases (found, 2.27.2.2)

| Paquete / clase | Rol (por nombre y miembros) | Nivel |
|-----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | fachada Java sobre el cliente nativo; guarda el service holder | found |
| `TigonHttpClientConfig` (+ 13 secciones anidadas, sección 3) | objeto de config leído por el JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | holders de política de cola y reintento, hilo del event loop, cuerpos de request chunked | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: puente `HttpURLConnection` sobre Tigon | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | datos de observable y observer, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | callbacks de cambio de red hacia el registro MNS (classes15; paquete nuevo desde la comprobación de 2.26.49.6) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | lado Java de `libtigon-ue-reporter.so` (sección 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | ejecuciones GraphQL de Pando sobre Tigon; campos de `PandoTigonConfig` `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` lleva `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` y `purpose` (tipos enum ofuscados `X/FRW`, `X/FRX`, 2.27.2.2). Las exportaciones nativas de `libffsingletonmerged.so` coinciden: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Puntos de entrada nativos (found, métodos smali `native`, 2.27.2.2)

| Clase | Nativo | Nota de firma |
|-------|--------|----------------|
| `TigonHttpClientBase` | `initHybrid` | recibe `TigonHttpClientConfig`, dos strings, executors programado + simple, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, una `Function0` |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | preconnect para HTTP y WebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | hooks de proxy (consumer: sección 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | ciclo de vida, event loop, diagnóstico |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | wrapper nativo que pide al resolvedor Java un token por request |
| `WATigonMexdServiceHolder` (extiende `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | servicio Tigon cuyo backend es el cliente GraphQL de chatd (sección 5.2) |

### 2.3 Integración de WhatsApp (found)

| Clase | Rol | Nivel |
|-------|-----|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ anidadas `$WATokenResolver`, `$WATokenResolverResult`) | adjunta el token de auth de WhatsApp a las requests Tigon; el resolvedor es una clase anidada, no existe un `WATokenResolver` de nivel superior | found; contenido del token no leído |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | priorización de requests | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | política de cola | found |
| `com/whatsapp/infra/tigon/WAHucClient` | cliente `HttpURLConnection`-sobre-Tigon | found |
| `WAUserAgentInterceptor` | interceptor de user-agent (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | cliente HTTP para tráfico TEE / OHTTP; consulta una propiedad de host fwdproxy solo dentro del modo E2E (ver [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | GraphQL sobre la conexión chatd expuesto a Tigon como servicio | nombres found; enrutamiento inferred |

---

## 3. Secciones de `TigonHttpClientConfig` (found, 2.27.2.2)

Los nombres de campo provienen de las listas `.field` de las clases smali. Los valores los dirige el servidor / la config y son `unknown` salvo que se indique. Tipos: `Z` bool, `I` int, `J` long, `S` string.

| Sección | Campos |
|---------|--------|
| nivel superior | `cacheDirectory` S, `connectionExpiryTimeoutMs` I, `disableZstd` Z, `enableNoiseGate` Z, `forceHttp2` Z, `forceHttp2HostsRegex` S, `http2ConnectionFlowControlWindow` I, `http2StreamFlowControlWindow` I, `http2MaxInFlightRequestsPerConnection` I, `…ForHosts` I, `…HostsRegex` S, `http3EnableExtendedConnect` Z, `mnsRequestBodyBackpressureMaxBufferSize` J, `mnsZstdDStreamReuseEnabled` Z, `mnsZstdDecoderDrainEnabled` Z, `requestInterceptorsOrder` / `responseInterceptorsOrder` S[], `additionalRedirectHeaders` S[], `tcpDelayMs` I, `transactionReceiveTimeoutMs` I, `transactionReceiveTimeoutMaxExtensions` I, `transactionReceiveTimeoutStartsAtRequestBodyAck` Z |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (carrera con hedging para la ruta de Giphy; propósito inferred por los nombres) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Observaciones:
- `forceHttp2*`, `http3EnableExtendedConnect` y la sección `Quic` muestran que tanto HTTP/2 como HTTP/3 son configurables (found). Cuál de los dos lleva tráfico real es `unknown` (sección 9).
- `Tls.pqcEnabled` y `Tls.fizzMobileEnabled` nombran una opción TLS post-cuántica y el stack TLS Fizz mobile; si alguna está activada en producción es `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` nombra una allowlist de cabeceras de credenciales; el contenido de la lista es config, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` son hooks de prueba; el uso de la propiedad fwdproxy de TEE está documentado en WA_DEV_BETA_FEATURES (solo dentro del modo E2E).

---

## 4. DistribGW (DGW)

### 4.1 Clases Java (found, 2.27.2.2)

| Paquete | Clases | Notas |
|---------|---------|-------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | repartidas entre classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | sección 5 |

### 4.2 Strings nativos en `libffsingletonmerged.so` (found, `strings -a`, 2.27.2.2; más etiquetas solo en smali)

| String | Lectura |
|--------|---------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | contadores por tipo de stream para un request stream etiquetado MQTT |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | etiqueta de un segundo tipo de stream |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | etiquetas de túnel: un stream DGW tunelizado sobre una conexión Tigon |
| `DGW_TUNNEL_MUSE` | etiqueta de túnel nueva desde 2.26.49.6 (delta del research archive); propósito inferred (solo el nombre) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | throttling de conexión |
| `enable_http3` | solo en esta lib (no en `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (solo smali) | ping en segundo plano, contexto de zero-rating |
| `QlogCollector::GetInstance` / `getLogs` | recolección de qlog de QUIC (exports, `facebook::distribgw::client`) |
| `wa_request_stream` | etiqueta de grupo de streams; found en smali (`X/Xdp`, 2.27.2.2), en ninguna tabla de strings de `Libs/*.so` |

DGW no es un cliente de broker MQTT: `mqtt` es marginal en smali y solo aparece como etiquetas de tipo de stream y nombres de eventos de analítica (found, coincide con WA_NOISE_TRANSPORT sección 13). Delta del research archive 2.27.2.2 para `libffsingletonmerged.so` (strings found, propósitos inferred): `JDGWClient.initHybrid` ganó un último argumento `HardcodedIpSuppressionChecker` (`shouldSuppressHardcodedIp`), manejo de `DGWDomainDecider` (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 Quién usa DGW (found / inferred)

| Elemento | Estado | Nivel |
|------|-------|------|
| Registro del lado de la app | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` es el único registro de la app encontrado (streaming de telemetría) | found |
| Construcción del cliente DGW | construido con dominio `gateway.facebook.com`, `DGWFallbackConfig` null (todo desactivado), config de personalización null (clase `AbstractC20460pC`, 2.26.41.6, de WA_CENSORSHIP_CIRCUMVENTION sección 8; el id no se resolvió de nuevo en 2.27.2.2) | found (2.26.41.6) |
| Comportamiento de fallback | `DGWFallbackConfig` tiene `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; el builder Java nunca lo activa, los valores por defecto nativos son unknown | found / unknown |
| DGW como fallback de chatd | no presente; nada vincula DGW con la recuperación de chatd bloqueado | inferred por ausencia |
| DGW como push en tiempo real para suscripciones GraphQL, Meta AI, OHAI Private Processing | propuesto en el research archive; no se trazó ningún flujo | inferred (sin confirmar) |

---

## 5. `DGWTigonService` y `libdgw-tigon-service.so` (nuevo en 2.27.2.2)

### 5.1 Hechos

| Hecho | Valor | Nivel |
|------|-------|------|
| Ausente en 2.26.49.6 | sí; consumer y Business lo distribuyen en 2.27.2.2 (Business: smali presente, lib según el research archive) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45.880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (recalculado, coincide con el research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Exports (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), typeinfo de `DGWTigonService` | found |
| Nativos | sin símbolos `Java_*`; registrados vía fbjni desde `JNI_OnLoad` | found |
| Loader Java | el `<clinit>` de `DGWTigonService` carga `dgw-tigon-service`, luego `mnscertificateverifier` mediante `X/0CD.A08` (2.27.2.2); `X/0EB` lista la lib (índice `0x3d`); `assets/native_deps.txt` tiene `dgw-tigon-service 73` | found; significado de la lista y de la etiqueta unknown |
| Enlazada desde | `libffsingletonmerged.so` la lista en NEEDED e importa `getPreconnectIssuedAt` (timing de preconnect: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Único smali que la referencia | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 Nativos Java de `DGWTigonService` (found)

| Nativo | Firma | Nota |
|--------|-----------|------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | constructor híbrido fbjni; segundo string unknown (user agent o nombre de servicio inferred) |
| `setProxyHostAndPort` | `(String, int, String)V` | wrappers Java: `setSystemProxyHostAndPort` pasa `""` como tercer argumento, `setInAppProxyHostAndPort` pasa un valor del llamador |
| `preconnect` | `(String)V` | el constructor Java lo llama justo después de `initHybrid` |
| `generateBugReport` | `()String` | dirección de implementación unknown |

Si `tigonConnectionMigrationEnabled`, el constructor además crea `AndroidMNSConnectivityCallbacks` y reenvía los eventos de red a un registro nativo (found en smali; ese nativo está en otro lugar).

### 5.3 Comportamiento nativo (inferred)

`initHybrid` lee unos 40 campos de `DGWTigonClientConfig` mediante ids de campo JNI en caché, rellena un `MinimalTigonHttpClientConfig` nativo, obtiene o crea un event loop "MNS" compartido (`getOrCreateSharedEventLoop`; nombres de hilo `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) y construye `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. El código HTTP/2, QUIC (mvfst) y TLS (fizz) no está en esta lib; se resuelve desde `libwhatsappmerged.so` (importa `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, ctor / dtor / `run` de `mns::EventLoop`). La lib no contiene hostnames, URLs, claves ni tokens (found, strings).

Decompilación Ghidra masiva (research archive, 2.27.2.2, nombres restaurados por el autor del research archive, cuerpos leídos en parte):

| Dirección | Nombre restaurado | Nivel |
|---------|---------------|------|
| `00105160` (7.572 B) | `DGWTigonService_initFromConfig` | inferred (callees y strings; mapeo campo-a-struct no verificado) |
| `00107730` (1.484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (lee `mHybridData`, lanza NPE si es null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); cuerpo de la lambda de registro no leído | found (llamada), unknown (cuerpo) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (devuelve un campo de timestamp almacenado; offset unknown) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` y `ro.arch` frente a `exynos9810` para elegir una ruta de atómicas | inferred (por analogía con `libsigmux`) |

### 5.4 Campos de `DGWTigonClientConfig` (found, 2.27.2.2, lista `.field`; builder acompañante `X/YWa`)

| Grupo | Campos |
|-------|--------|
| Toggles de transporte | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Timeouts / límites (segundos salvo `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / hilos | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Migración de conexión | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Ciclo de vida de la conexión | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Telemetría / depuración | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Varios | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

El solapamiento con `TigonHttpClientConfig` (sección 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`) muestra que `DGWTigonService` es un segundo cliente Tigon orientado a DGW con las mismas familias de parámetros. Los campos `*ForTunnel` lo vinculan con las etiquetas de túnel DGW (sección 4.2) solo por nombre (inferred).

Qué componentes Java construyen `DGWTigonService`, con qué valores, y si lleva tráfico de chat de WhatsApp: `unknown`.

---

## 6. Dónde lleva tráfico Tigon

Solo las filas marcadas found tienen una ruta de código detrás. Todo lo demás es un rol inferido a partir de nombres de clase y config.

### 6.1 Mapa de tráfico

| Tráfico | Ruta | Nivel |
|---------|-------|------|
| GraphQL vía Pando | `PandoTigonService` ejecuta ejecuciones Pando sobre Tigon | found (clase); enrutamiento por query inferred |
| GraphQL sobre chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (servicio Tigon respaldado por el cliente chatd), una ruta w:mex | nombres found; enrutamiento inferred (ver WA_NOISE_TRANSPORT sección 13) |
| Descarga de medios | implementación de descarga basada en Tigon (`C43481Ixw` en WA_MEDIA_UPLOAD 2.26.41.6; los ids de propiedad Tigon **37982**, **38437** fijan el timeout de request) | found (2.26.41.6); id no resuelto de nuevo |
| Subida de medios | `HttpsFormPost` es una clase aparte; nombres soloader `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (solo smali / `MergedSoMapping` y `X/0CD`, en ninguna tabla de strings de `Libs/*.so`) | found (nombres); el uso es inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, enum de relays (sección 8) | found |
| Canal VM Noise gateway | `/v1/noise` sobre Tigon con atestación (sección 7) | found (strings); propósito inferred |
| Streams en tiempo real | request streams DGW sobre Tigon (sección 4) | found (nombres); usuarios inferred |
| Stanzas de chat (mensajes E2E, recibos, presencia) | **chatd** (Noise XX en Java sobre TCP crudo), no Tigon | found; ver WA_NOISE_TRANSPORT |

### 6.2 Relación con chatd

Tigon / DGW es un transporte separado de la conexión Noise chatd: stack Java distinto, código de handshake y portador distintos. La separación no es absoluta (sección 7: existe un canal Noise dentro de Tigon, y `WATigonMexdServiceHolder` conecta el GraphQL de chatd con un servicio Tigon). Ni WA_NOISE_TRANSPORT ni el research archive mapean el enrutamiento por funcionalidad de forma exhaustiva: `inferred`.

### 6.3 Gestión de proxy y proxy de sistema (found, ids de 2.26.41.6)

| Elemento | Detalle |
|------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon lee `http.proxyHost` / `https.proxyHost` por sí mismo, con un interruptor de fallback directo (`isSystemProxyDirectFallbackEnabled`); independiente del servicio de proxy in-app |
| Proxy in-app | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) llama a `setInAppProxyHostAndPort`; se omite cuando los flags **26734** / **26735** (Tigon) o **19905** / **19906** (proxy WA) están activos, existe un proxy de usuario, hay un proxy de sistema configurado, o la sonda ya tuvo éxito |
| Psiphon / proxy de usuario | las rutas Tigon se desactivan mientras exista un proxy de usuario; detalles en WA_CENSORSHIP_CIRCUMVENTION secciones 4.6 y 8 |
| Tigon no es un transporte de chatd | el servicio de proxy alimenta a Tigon y a los clientes HTTP; chatd usa su propia secuencia |

Los ids de flag son de 2.26.41.6; no se resolvieron de nuevo en 2.27.2.2 (si cambiaron es `unknown`).

---

## 7. Canal Tigon Noise (`com/crossapp/tigonhttp/noise`)

Un segundo stack Noise vive dentro de Tigon (nativo, strings y nombres de clase). El Noise completo de chatd está en WA_NOISE_TRANSPORT; el uso del canal por VM / agente está en WA_HATCH_MUSE. Esta sección lista solo la superficie del lado Tigon.

### 7.1 Clases (found, 2.27.2.2)

| Paquete | Clases |
|---------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enums y config (found)

| Elemento | Valores / campos |
|------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (coincide con `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | bool de nivel superior, puerta para el cliente con Noise |
| Nativos de `NoiseChannelManagerHolder` | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| Nativos de `TigonNoiseGatewayCarrier` | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (endpoint, listas, bytes de clave, verificador de atestación), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Lado nativo (strings y símbolos found)

| Dónde | Evidencia |
|-------|----------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| Verificador SEV-SNP (research archive, 2.26.49.6 a 2.27.2.2) | la ruta Rust `TigonNoise/rust/sev_verifier` sustituida por C++ `NoiseSevSnpAttestationVerifierCpp` con `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) y `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (nombres found; interpretación inferred) |
| Firma JNI | el `startNative` del Tigon Noise gateway ganó `Integer`, `Boolean` y cuatro parámetros `Integer` antes del verificador; significado unknown |
| `libffsingletonmerged.so` | sin strings de Noise (research archive 2.27.2.2) |

La relación entre este stack Noise y el handshake de chatd (código compartido, patrón, framing) es `unknown`; WA_NOISE_TRANSPORT sección 16 indica que no deben confundirse.

---

## 8. Configuración del relay OHTTP (found, 2.27.2.2)

| Elemento | Valor | Nivel |
|------|-------|------|
| `TigonHttpClientConfig$Ohai` | campos en la sección 3; se rellena en un builder de config (`X/0ql` en 2.27.2.2, `X/0jQ` en 2.26.49.6 según el research archive; ambos ofuscados) | found |
| Enum de relays `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Usuarios del enum | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Entrada Cloudflare nueva frente a 2.26.49.6 | `unknown` (no hay árbol 49.6 para comparar) | unknown |
| Si los streams DGW o Tigon llevan OHAI Private Processing | la mitad Tigon (config + endpoints de relay) es found; la participación de DGW es `inferred`, sin confirmar | found / inferred |

La criptografía OHAI en sí (`libohai.so`) está en WA_NATIVE_LIBS; estos endpoints son constantes de config, no evidencia de tráfico observado.

---

## 9. `libtigon-ue-reporter.so`

Reportador JNI que reenvía los "eventos inesperados" de Tigon (anomalías de la capa de red) a la telemetría Java. No es lógica del protocolo de WhatsApp: sin strings ni imports de cripto o de protocolo (found).

| Hecho | 2.26.49.6 | 2.27.2.2 | Nivel |
|------|-----------|----------|------|
| Tamaño | 16.592 B | 16.776 B (re-comprobado) | found |
| prefijo sha256 | `3a0536d413056e39` | `f52af4242ca6cfce` (recalculado) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| Exports | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | idéntico | found |
| Conjunto de símbolos importados | md5 `164443bb…` | md5 idéntico | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Funciones (Ghidra) | 111 | 99 (96 idénticas, 1 renombrada, 2 añadidas, 14 eliminadas) | found; emparejamiento basado en fingerprints |

API Java: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); el nativo `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` llama a `getEventBuilder` y luego a `annotate` por cada entrada de metadata; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` instala el reportador (importado de `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` está en la clase Java (smali_classes13); `X/0EB` también la referencia.

Veredicto frente a 2.26.49.6: solo rebuild. El código añadido es un helper de fetch-add atómico (LSE `LDADD` frente a LL/SC) en la ruta del refcount de `shared_ptr` y un trampolín PLT; el cuerpo de `report` de 712 B se volvió a dividir por outlining. Sin strings nuevos de relevancia (inferred, research archive). Si `report` se comporta bit a bit igual: unknown.

---

## 10. Componentes nativos

| Librería | Tamaño (2.27.2.2) | Rol Tigon | Cambio frente a 2.26.49.6 | Nivel |
|---------|-----------------|------------|---------------------|------|
| `libwhatsappmerged.so` | 7.645.488 B | núcleo HTTP Tigon (`crossapp::tigonhttp::*`), servicio MNS, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), TLS fizz (exports `fizzy_*`), adaptador de portador Noise | +8 exports `_Z`: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, ctor de `MinimalTigonHttpClient`, otros (research archive) | found |
| `libffsingletonmerged.so` | 2.419.144 B | `TigonServiceHolder`, API `TigonRequest`, cliente DGW, `QlogCollector`, telemetría falco / onefabric; NEEDED ahora incluye `libdgw-tigon-service.so` | cambio menor, +39.904 B | found |
| `libdgw-tigon-service.so` | 45.880 B | glue del servicio Tigon DGW (sección 5) | nuevo | found |
| `libtigon-ue-reporter.so` | 16.776 B | telemetría de eventos inesperados (sección 9) | solo rebuild | found |
| `mnscertificateverifier` | no examinado | cargado junto a `dgw-tigon-service` en `DGWTigonService.<clinit>`; si el código nativo llama a ella es unknown | unknown | found (carga), unknown (uso) |

Las entradas de catálogo de las mismas libs (hashes, cobertura de decompilación, descargas) están en WA_NATIVE_LIBS.

### 10.1 Contadores de huella (found, dependientes de la métrica)

| Recuento (smali, líneas con distinción de mayúsculas) | 2.26.36.1 | 2.27.2.2 |
|-------------------------------------|-----------|----------|
| `tigon` | ~3.982 | 5.167 |
| `Tigon` | ~3.245 | 4.653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1.238 |
| `chatd` | ~155 | 225 |

Recuentos de ocurrencias (no de líneas): `tigon` 6.404 (2.26.49.6) a 7.700 (2.27.2.2); `distribgw` (sin distinguir mayúsculas) 748 a 787; `chatd` 195 a 229. El research archive señala que la métrica (líneas frente a ocurrencias, tratamiento de mayúsculas) difiere entre pasadas, por lo que solo la dirección (huella Tigon mayor) es significativa.

---

## 11. Historial de versiones de esta superficie

| Versión | Cambio | Nivel |
|---------|--------|------|
| 2.26.36.1 | inventario Tigon / DGW documentado por primera vez desde `libffsingletonmerged.so` y smali | found |
| 2.26.49.6 | `com/crossapp/tigonhttp/noise` encontrado (Tigon sobre Noise); `TigonHttpClientConfig$Ohai` encontrado, rellenado por `X/0jQ` con endpoints de relay Fastly; aparecieron clases de factory de transporte Rust y configs de reintento / override de grupos de stream DGW | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` nuevos; paquetes `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter` vistos; entrada de relay Cloudflare presente; verificador SEV-SNP movido de strings de ruta Rust a nombres C++; `JDGWClient.initHybrid` ganó `HardcodedIpSuppressionChecker`; etiqueta `DGW_TUNNEL_MUSE` | found |

---

## 12. Distinciones clave

| No confundir | Detalle |
|----------------|--------|
| Tigon frente a chatd | Tigon es el cliente HTTP/stream de Meta; chatd es la conexión Java Noise XX de WhatsApp para stanzas |
| Canal Tigon Noise frente a Noise de chatd | stacks distintos (nativo, portador WebSocket, atestación) frente a Java, TCP crudo; que el nombre del patrón sea igual no implica nada |
| `DGWTigonService` frente a `DGWClient` | el primero es un service holder HTTP/QUIC de Tigon (Java + `libdgw-tigon-service.so`); el segundo es el cliente de streams DistribGW en `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` frente al stack HTTP | la lib es solo glue; el stack en sí está en `libwhatsappmerged.so` |
| `enable_http3` frente a `quicEnabled` | `enable_http3` está solo en `libffsingletonmerged.so`; `quicEnabled` / `quicKnobs` están en la lib DGW y su config Java |
| Etiqueta de stream DGW `XPLAT_RS_MQTT` frente a un cliente MQTT | solo etiqueta; no existe ningún cliente MQTT en el APK |
| `WATokenResolver` | anidado en `WATigonAsyncAuthServiceHolder`, no es una clase de nivel superior |
| nombres `fftigonuploadimpl` | nombres soloader / smali, no strings nativos |
| Presencia de config frente a uso | cada flag de las secciones 3 y 5.4 es un nombre de campo; no se observó ningún valor ni activación |

---

## 13. Panorama completo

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

Los recuadros muestran relaciones de clases y símbolos (found). Las flechas muestran la dirección de datos implícita en los nombres; no se observó tráfico.

---

## 14. Notas / límites

Solo análisis estático (listas de clases y campos smali, símbolos ELF, `strings -a`, evidencia del research archive). Nada es `tested`; no se capturó ni interceptó tráfico.

Re-comprobado para este informe contra el árbol consumer 2.27.2.2: listas de clases Tigon, noise, dgw y pando, todas las listas de campos de secciones de `TigonHttpClientConfig`, lista de campos de `DGWTigonClientConfig`, constantes de relay `X/G81`, tamaño / sha256 / NEEDED / símbolos clave de `libdgw-tigon-service.so` y `libtigon-ue-reporter.so`, strings seleccionados en `libffsingletonmerged.so` y `libwhatsappmerged.so`. Todo lo demás (recuentos de hits, nombres de funciones Ghidra, comparaciones con 49.6, ids de flag y de clase de 2.26.41.6) se toma del research archive y conserva su propia etiqueta de versión.

| # | Unknown / no verificado | Nivel |
|---|------------------------|------|
| 1 | Protocolo de red del tráfico real: HTTP/2 frente a HTTP/3-QUIC (solo opciones de config) | unknown |
| 2 | Framing de streams DGW y la codificación MQTT-sobre-request-stream | unknown |
| 3 | Enrutamiento por funcionalidad entre chatd, Tigon y DGW | inferred |
| 4 | Si DGW lleva streams de OHAI Private Processing, suscripciones GraphQL o Meta AI | inferred |
| 5 | Qué componentes Java construyen `DGWTigonService` y con qué valores de config | unknown |
| 6 | Si QUIC, PQC, fizz mobile o la migración de conexión están activos en producción (dirigido por el servidor) | unknown |
| 7 | Hostnames y endpoints edge usados por Tigon y DGW (solo se conocen `gateway.facebook.com` y las URLs de relay) | unknown |
| 8 | Cuerpo de la lambda de registro fbjni y de `generateBugReport` en `libdgw-tigon-service.so`; significado del segundo string de `initHybrid` y del campo de `getPreconnectIssuedAt` | unknown |
| 9 | Significado de la etiqueta `73` de `assets/native_deps.txt` y de la lista de librerías de `X/0EB` | unknown |
| 10 | Si `libdgw-tigon-service.so` llama a `mnscertificateverifier` | unknown |
| 11 | Si el canal Tigon Noise comparte código con el handshake de chatd; significado de los nuevos parámetros de `startNative` | unknown |
| 12 | Si la entrada de relay OHTTP de Cloudflare y `AndroidMNSConnectivityCallbacks` son nuevas frente a 2.26.49.6 (no hay árbol 49.6 para comparar) | unknown |
| 13 | Si `report` de `libtigon-ue-reporter.so` es bit a bit igual a 2.26.49.6 | unknown |
| 14 | Business 2.27.2.2: presencia de `libdgw-tigon-service.so` por hechos del research archive, no re-listada aquí | no re-verificado |
| 15 | Los ids ofuscados (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) y los ids de flag (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) son de 2.26.41.6; no se resolvieron de nuevo en 2.27.2.2 | no re-verificado |
| 16 | `X/0jQ` (49.6) frente a `X/0ql` (2.27.2.2) como builder de config `Ohai`: ambos tomados del research archive, no reabiertos | no re-verificado |
| 17 | Propósitos de `DGW_TUNNEL_MUSE` y `XPLAT_RS_STARGATE` (solo nombres) | inferred |
| 18 | Comparabilidad de la métrica de recuentos entre pasadas del research archive | inferred |
