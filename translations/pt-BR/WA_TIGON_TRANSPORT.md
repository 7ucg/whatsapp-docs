<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp Tigon Transport — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** stack de rede Meta Tigon como distribuída no WhatsApp Android (consumer e Business): famílias de classes Java, seções de `TigonHttpClientConfig`, integração do WhatsApp (auth, prioridade, fila, retry, proxy), gateway de request-stream DistribGW (DGW), `DGWTigonService` e `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, canal Tigon-over-Noise, configuração do relay OHTTP, relação com o chatd, níveis de evidência e incógnitas

---

## 1. Visão geral

Tigon é o cliente HTTP nativo multiplataforma da Meta. O WhatsApp Android o embute ao lado da sua própria conexão Noise chatd (ver [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). A stack se divide entre wrappers Java (nomes de pacote não ofuscados), libs JNI de ligação e o código nativo pesado em `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) e `libffsingletonmerged.so` (holder do serviço Tigon, cliente DGW). Nada neste relatório é `tested`: todas as afirmações são estáticas (listas de classes smali, `strings -a`, símbolos ELF, evidência do research archive). Os papéis são `inferred` a partir dos nomes, salvo quando um caminho de chamada é indicado.

| Componente | O que é | Onde | Tier |
|-----------|-----------|-------|------|
| Tigon HTTP client | `TigonHttpClient` + `TigonHttpClientConfig` (13 seções de config aninhadas), nativo `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Tigon core | `com/facebook/tigon/**`: request builder, service holder, interceptors, ponte HUC, observers, error reporter | classes9 / 13 / 15 / 16 | found |
| Integração WhatsApp | resolvedor de token de auth, calculador de prioridade, política de fila, interceptor de user-agent, cliente HUC, holders de Pando e Mexd | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | stack de rede da Meta sob o Tigon (`facebook::tigon::mns::TigonMNSService` e afins; HTTP/2, HTTP/3 via mvfst, fábrica de WebSocket) | `libwhatsappmerged.so` | found (símbolos); comportamento unknown |
| Cliente DGW | cliente e builders do gateway realtime de request-stream DistribGW | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| Serviço DGW Tigon | `DGWTigonService` + nativo `libdgw-tigon-service.so`, novo na 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`, lib de 45.880 B | found; papel inferred |
| Canal Tigon Noise | segunda stack Noise dentro do Tigon (canal de gateway atestado) | `com/crossapp/tigonhttp/noise/*` | found; finalidade inferred |
| Unexpected-event reporter | JNI de telemetria `libtigon-ue-reporter.so` | `com/facebook/tigon/unexpectedeventreporter/` | found |

Escopos separados em outros relatórios (links cruzados, não repetidos aqui): handshake Noise XX e framing do chatd em WA_NOISE_TRANSPORT (a seção 13 lista Tigon/DGW ao lado dele); consumidores de proxy Psiphon / SOCKS em [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (seção 8); o canal de VM do gateway Noise atestado em [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md); download/upload de mídia em [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md); o catálogo por biblioteca em [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 Base de evidência e versões

| Fonte | Versão | Notas |
|--------|---------|-------|
| Research archive `Protocols/tigon-transport` (inventário original) | 2.26.36.1 | inventário de classes e strings; reverificado na 2.26.49.6 e 2.27.2.2 |
| Reverificação do research archive e recheck adversarial | 2.26.49.6 / 2.27.2.2 | verificações pontuais, não uma reanálise completa |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | documentado pela primeira vez em 2026-12-30; decompilação Ghidra em lote parcial |
| Research archive `native-libs/libtigon-ue-reporter.so` | símbolos 2.26.36.1, delta 2.27.2.2 | veredito rebuild-only vs 2.26.49.6 |
| Reverificação própria para este relatório | árvore apktool consumer 2.27.2.2 + `Libs/` | listas de classes, listas `.field` das classes de config, constantes de enum, tamanho ELF / sha256 / NEEDED, `strings -a` selecionados |
| Business 2.27.2.2 | 2.27.2.2 | smali de `DGWTigonService` presente (`smali_classes16`); presença da lib tomada dos fatos do research archive, não listada de novo |

Os ids ofuscados `X/*` mudam a cada build e levam tag de versão onde quer que apareçam. Os nomes `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` não são ofuscados e foram reencontrados na 2.27.2.2.

---

## 2. Tigon HTTP client

### 2.1 Famílias de classes (found, 2.27.2.2)

| Pacote / classe | Papel (pelo nome e membros) | Tier |
|-----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | fachada Java sobre o cliente nativo; mantém o service holder | found |
| `TigonHttpClientConfig` (+ 13 seções aninhadas, seção 3) | objeto de config lido pelo JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | holders de política de fila e retry, thread do event loop, corpos de requisição chunked | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: ponte `HttpURLConnection` sobre o Tigon | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | dados observable e observer, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | callbacks de mudança de rede para o registro MNS (classes15; pacote novo desde a verificação da 2.26.49.6) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | lado Java de `libtigon-ue-reporter.so` (seção 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | execuções GraphQL do Pando sobre o Tigon; campos de `PandoTigonConfig`: `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` carrega `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` e `purpose` (tipos enum ofuscados `X/FRW`, `X/FRX`, 2.27.2.2). Os exports nativos em `libffsingletonmerged.so` correspondem: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Pontos de entrada nativos (found, métodos `native` do smali, 2.27.2.2)

| Classe | Native | Nota de assinatura |
|-------|--------|----------------|
| `TigonHttpClientBase` | `initHybrid` | recebe `TigonHttpClientConfig`, duas strings, executors agendado + simples, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, um `Function0` |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | preconnect para HTTP e WebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | hooks de proxy (consumer: seção 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | ciclo de vida, event loop, diagnóstico |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | wrapper nativo que pede ao resolvedor Java um token por requisição |
| `WATigonMexdServiceHolder` (estende `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | serviço Tigon cujo backend é o cliente GraphQL do chatd (seção 5.2) |

### 2.3 Integração do WhatsApp (found)

| Classe | Papel | Tier |
|-------|------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ aninhados `$WATokenResolver`, `$WATokenResolverResult`) | anexa o token de auth do WhatsApp às requisições Tigon; o resolvedor é uma classe aninhada, não existe `WATokenResolver` de nível superior | found; conteúdo do token não lido |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | priorização de requisições | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | política de fila | found |
| `com/whatsapp/infra/tigon/WAHucClient` | cliente `HttpURLConnection`-sobre-Tigon | found |
| `WAUserAgentInterceptor` | interceptor de user-agent (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | cliente HTTP para tráfego TEE / OHTTP; consulta uma propriedade de host fwdproxy somente dentro do modo E2E (ver [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | GraphQL sobre a conexão chatd exposto ao Tigon como serviço | nomes found; roteamento inferred |

---

## 3. Seções de `TigonHttpClientConfig` (found, 2.27.2.2)

Os nomes dos campos vêm das listas `.field` das classes smali. Os valores são dirigidos por servidor / config e `unknown`, salvo indicação. Tipos: `Z` bool, `I` int, `J` long, `S` string.

| Seção | Campos |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (corrida com hedge para o caminho do Giphy; finalidade inferred pelos nomes) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Observações:
- `forceHttp2*`, `http3EnableExtendedConnect` e a seção `Quic` mostram que HTTP/2 e HTTP/3 são ambos configuráveis (found). Qual dos dois carrega tráfego real é `unknown` (seção 9).
- `Tls.pqcEnabled` e `Tls.fizzMobileEnabled` nomeiam uma opção de TLS pós-quântico e a stack TLS Fizz mobile; se qualquer uma está ativa em produção é `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` nomeia uma allowlist de headers de credencial; o conteúdo da lista é config, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` são hooks de teste; o uso da propriedade fwdproxy do TEE está documentado em WA_DEV_BETA_FEATURES (somente dentro do modo E2E).

---

## 4. DistribGW (DGW)

### 4.1 Classes Java (found, 2.27.2.2)

| Pacote | Classes | Notas |
|---------|---------|-------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | distribuídas em classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | seção 5 |

### 4.2 Strings nativas em `libffsingletonmerged.so` (found, `strings -a`, 2.27.2.2; mais rótulos só do smali)

| String | Leitura |
|--------|---------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | contadores por tipo de stream para um request stream rotulado MQTT |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | rótulo de um segundo tipo de stream |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | tags de túnel: um stream DGW tunelado sobre uma conexão Tigon |
| `DGW_TUNNEL_MUSE` | tag de túnel nova desde a 2.26.49.6 (delta do research archive); finalidade inferred (só o nome) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | throttling de conexão |
| `enable_http3` | somente nesta lib (não em `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (só smali) | ping em background, contexto de zero-rating |
| `QlogCollector::GetInstance` / `getLogs` | coleta de qlog QUIC (exports, `facebook::distribgw::client`) |
| `wa_request_stream` | rótulo de grupo de stream; encontrado no smali (`X/Xdp`, 2.27.2.2), em nenhuma tabela de strings de `Libs/*.so` |

DGW não é um cliente de broker MQTT: `mqtt` é marginal no smali e aparece apenas como rótulos de tipo de stream e nomes de eventos de analytics (found, coincide com WA_NOISE_TRANSPORT seção 13). Delta do research archive 2.27.2.2 para `libffsingletonmerged.so` (strings found, finalidades inferred): `JDGWClient.initHybrid` ganhou um argumento final `HardcodedIpSuppressionChecker` (`shouldSuppressHardcodedIp`), tratamento de `DGWDomainDecider` (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 Quem usa o DGW (found / inferred)

| Item | Estado | Tier |
|------|-------|------|
| Registro do lado do app | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` é o único registro de app encontrado (streaming de telemetria) | found |
| Construção do cliente DGW | construído com o domínio `gateway.facebook.com`, `DGWFallbackConfig` null (tudo desligado), config de personalização null (classe `AbstractC20460pC`, 2.26.41.6, de WA_CENSORSHIP_CIRCUMVENTION seção 8; o id não foi re-resolvido na 2.27.2.2) | found (2.26.41.6) |
| Comportamento de fallback | `DGWFallbackConfig` tem `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; o builder Java nunca o habilita, defaults nativos unknown | found / unknown |
| DGW como fallback do chatd | ausente; nada liga o DGW à recuperação de chatd bloqueado | inferred from absence |
| DGW como push realtime para subscriptions GraphQL, Meta AI, OHAI Private Processing | proposto no research archive; nenhum fluxo rastreado | inferred (unconfirmed) |

---

## 5. `DGWTigonService` e `libdgw-tigon-service.so` (novo na 2.27.2.2)

### 5.1 Fatos

| Fato | Valor | Tier |
|------|-------|------|
| Ausente na 2.26.49.6 | sim; consumer e Business ambos o distribuem na 2.27.2.2 (Business: smali presente, lib segundo o research archive) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45.880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (recalculado, coincide com o research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Exports (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), typeinfo de `DGWTigonService` | found |
| Natives | sem símbolos `Java_*`; registrados via fbjni a partir de `JNI_OnLoad` | found |
| Loader Java | o `<clinit>` de `DGWTigonService` carrega `dgw-tigon-service`, depois `mnscertificateverifier` via `X/0CD.A08` (2.27.2.2); `X/0EB` lista a lib (índice `0x3d`); `assets/native_deps.txt` tem `dgw-tigon-service 73` | found; significado da lista e da tag unknown |
| Vinculada a partir de | `libffsingletonmerged.so` a lista em NEEDED e importa `getPreconnectIssuedAt` (timing de preconnect: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Único smali que a referencia | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 Natives Java de `DGWTigonService` (found)

| Native | Assinatura | Nota |
|--------|-----------|------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | construtor híbrido fbjni; segunda string unknown (user agent ou nome do serviço inferred) |
| `setProxyHostAndPort` | `(String, int, String)V` | wrappers Java: `setSystemProxyHostAndPort` passa `""` como terceiro argumento, `setInAppProxyHostAndPort` passa um valor do chamador |
| `preconnect` | `(String)V` | o construtor Java o chama logo após `initHybrid` |
| `generateBugReport` | `()String` | endereço da implementação unknown |

Se `tigonConnectionMigrationEnabled`, o construtor também cria `AndroidMNSConnectivityCallbacks` e encaminha eventos de rede para um registro nativo (found no smali; esse nativo vive em outro lugar).

### 5.3 Comportamento nativo (inferred)

`initHybrid` lê cerca de 40 campos de `DGWTigonClientConfig` por ids de campo JNI em cache, preenche um `MinimalTigonHttpClientConfig` nativo, obtém ou cria um event loop "MNS" compartilhado (`getOrCreateSharedEventLoop`; nomes de thread `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) e constrói `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. O código HTTP/2, QUIC (mvfst) e TLS (fizz) não está nesta lib; é resolvido a partir de `libwhatsappmerged.so` (importa `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, ctor / dtor / `run` de `mns::EventLoop`). A lib não contém hostnames, URLs, chaves nem tokens (found, strings).

Decompilação Ghidra em lote (research archive, 2.27.2.2, nomes restaurados pelo autor do research archive, corpos parcialmente lidos):

| Endereço | Nome restaurado | Tier |
|---------|---------------|------|
| `00105160` (7.572 B) | `DGWTigonService_initFromConfig` | inferred (callees e strings; mapeamento campo-para-struct não verificado) |
| `00107730` (1.484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (lê `mHybridData`, lança NPE quando null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); corpo da lambda de registro não lido | found (call), unknown (body) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (retorna um campo de timestamp armazenado; offset unknown) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` e `ro.arch` vs `exynos9810` para escolher um caminho de atômicos | inferred (por analogia com `libsigmux`) |

### 5.4 Campos de `DGWTigonClientConfig` (found, 2.27.2.2, lista `.field`; builder companheiro `X/YWa`)

| Grupo | Campos |
|-------|--------|
| Toggles de transporte | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Timeouts / limites (segundos, salvo `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / threads | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Migração de conexão | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Ciclo de vida da conexão | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Telemetria / debug | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Misc | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

A sobreposição com `TigonHttpClientConfig` (seção 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`) mostra que `DGWTigonService` é um segundo cliente Tigon, orientado a DGW, com as mesmas famílias de knobs. Os campos `*ForTunnel` o ligam às tags de túnel DGW (seção 4.2) apenas pelo nome (inferred).

Quais componentes Java constroem `DGWTigonService`, com quais valores, e se ele carrega algum tráfego de chat do WhatsApp: `unknown`.

---

## 6. Onde o Tigon carrega tráfego

Somente as linhas marcadas found têm um caminho de código por trás. Todo o resto é um papel inferido a partir de nomes de classes e config.

### 6.1 Mapa de tráfego

| Tráfego | Rota | Tier |
|---------|-------|------|
| GraphQL via Pando | `PandoTigonService` executa execuções Pando sobre o Tigon | found (classe); roteamento por query inferred |
| GraphQL sobre chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (serviço Tigon apoiado pelo cliente chatd), um caminho w:mex | nomes found; roteamento inferred (ver WA_NOISE_TRANSPORT seção 13) |
| Download de mídia | implementação de download baseada em Tigon (`C43481Ixw` em WA_MEDIA_UPLOAD 2.26.41.6; ids de propriedade Tigon **37982**, **38437** definem o timeout da requisição) | found (2.26.41.6); id não re-resolvido |
| Upload de mídia | `HttpsFormPost` é uma classe separada; nomes soloader `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (somente smali / `MergedSoMapping` e `X/0CD`, em nenhuma tabela de strings de `Libs/*.so`) | found (nomes); o uso é inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, enum de relay (seção 8) | found |
| Canal de VM do gateway Noise | `/v1/noise` sobre o Tigon com atestação (seção 7) | found (strings); finalidade inferred |
| Streams realtime | request streams DGW sobre o Tigon (seção 4) | found (nomes); usuários inferred |
| Stanzas de chat (mensagens E2E, recibos, presença) | **chatd** (Noise XX em Java sobre TCP cru), não Tigon | found; ver WA_NOISE_TRANSPORT |

### 6.2 Relação com o chatd

Tigon / DGW é um transporte separado da conexão Noise do chatd: stack Java diferente, código de handshake e portadora diferentes. A separação não é absoluta (seção 7: existe um canal Noise dentro do Tigon, e `WATigonMexdServiceHolder` faz a ponte do GraphQL do chatd para um serviço Tigon). Nem WA_NOISE_TRANSPORT nem o research archive mapeiam exaustivamente o roteamento por feature: `inferred`.

### 6.3 Tratamento de proxy e proxy de sistema (found, ids da 2.26.41.6)

| Item | Detalhe |
|------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | o Tigon lê `http.proxyHost` / `https.proxyHost` por conta própria, com uma chave de fallback direto (`isSystemProxyDirectFallbackEnabled`); independente do serviço de proxy in-app |
| Proxy in-app | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) chama `setInAppProxyHostAndPort`; ignorado quando as flags **26734** / **26735** (Tigon) ou **19905** / **19906** (proxy WA) estão ativas, existe um proxy de usuário, há um proxy de sistema definido, ou o probe já teve sucesso |
| Psiphon / proxy de usuário | as rotas Tigon ficam desativadas enquanto existir um proxy de usuário; detalhes em WA_CENSORSHIP_CIRCUMVENTION seções 4.6 e 8 |
| Tigon não é transporte do chatd | o serviço de proxy alimenta o Tigon e os clientes HTTP; o chatd usa sua própria sequência |

Os ids de flag são da 2.26.41.6; não foram re-resolvidos na 2.27.2.2 (`unknown` se inalterados).

---

## 7. Canal Tigon Noise (`com/crossapp/tigonhttp/noise`)

Uma segunda stack Noise vive dentro do Tigon (nativa, strings e nomes de classes). O Noise completo do chatd está em WA_NOISE_TRANSPORT; o uso do canal por VM / agente está em WA_HATCH_MUSE. Esta seção lista apenas a superfície do lado Tigon.

### 7.1 Classes (found, 2.27.2.2)

| Pacote | Classes |
|---------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enums e config (found)

| Item | Valores / campos |
|------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (corresponde a `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | bool de nível superior, gate para o cliente com suporte a Noise |
| Natives de `NoiseChannelManagerHolder` | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| Natives de `TigonNoiseGatewayCarrier` | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (endpoint, listas, bytes de chave, verificador de atestação), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Lado nativo (strings e símbolos found)

| Onde | Evidência |
|-------|----------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| Verificador SEV-SNP (research archive, 2.26.49.6 a 2.27.2.2) | caminho Rust `TigonNoise/rust/sev_verifier` substituído por C++ `NoiseSevSnpAttestationVerifierCpp` com `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) e `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (nomes found; interpretação inferred) |
| Assinatura JNI | `startNative` do gateway Tigon Noise ganhou parâmetros `Integer`, `Boolean` e quatro `Integer` antes do verificador; significado unknown |
| `libffsingletonmerged.so` | sem strings de Noise (research archive 2.27.2.2) |

A relação entre esta stack Noise e o handshake do chatd (código compartilhado, pattern, framing) é `unknown`; WA_NOISE_TRANSPORT seção 16 afirma que não devem ser confundidos.

---

## 8. Configuração do relay OHTTP (found, 2.27.2.2)

| Item | Valor | Tier |
|------|-------|------|
| `TigonHttpClientConfig$Ohai` | campos na seção 3; preenchido em um config builder (`X/0ql` na 2.27.2.2, `X/0jQ` na 2.26.49.6 segundo o research archive; ambos ofuscados) | found |
| Enum de relay `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Usuários do enum | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Entrada Cloudflare nova vs 2.26.49.6 | `unknown` (sem árvore 49.6 para comparar) | unknown |
| Se streams DGW ou Tigon carregam OHAI Private Processing | a metade Tigon (config + endpoints de relay) é found; o envolvimento do DGW é `inferred`, não confirmado | found / inferred |

A criptografia OHAI em si (`libohai.so`) está em WA_NATIVE_LIBS; estes endpoints são constantes de config, não evidência de tráfego observado.

---

## 9. `libtigon-ue-reporter.so`

Reporter JNI que encaminha "eventos inesperados" do Tigon (anomalias da camada de rede) para a telemetria Java. Não é lógica de protocolo do WhatsApp: sem strings nem imports de cripto ou protocolo (found).

| Fato | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Tamanho | 16.592 B | 16.776 B (reverificado) | found |
| Prefixo sha256 | `3a0536d413056e39` | `f52af4242ca6cfce` (recalculado) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| Exports | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | idêntico | found |
| Conjunto de símbolos importados | md5 `164443bb…` | md5 idêntico | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Funções (Ghidra) | 111 | 99 (96 idênticas, 1 renomeada, 2 adicionadas, 14 removidas) | found; correspondência baseada em fingerprint |

API Java: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); o nativo `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` chama `getEventBuilder` e depois `annotate` por entrada de metadata; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` instala o reporter (importado de `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` está na classe Java (smali_classes13); `X/0EB` também a referencia.

Veredito vs 2.26.49.6: apenas rebuild. O código adicionado é um helper de fetch-add atômico (LSE `LDADD` vs LL/SC) no caminho de refcount do `shared_ptr` e um trampolim PLT; o corpo de 712 B de `report` foi re-dividido por outlining. Nenhuma string nova de relevância (inferred, research archive). Se `report` se comporta bit a bit igual: unknown.

---

## 10. Componentes nativos

| Biblioteca | Tamanho (2.27.2.2) | Papel no Tigon | Mudança vs 2.26.49.6 | Tier |
|---------|-----------------|------------|---------------------|------|
| `libwhatsappmerged.so` | 7.645.488 B | núcleo HTTP do Tigon (`crossapp::tigonhttp::*`), serviço MNS, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), TLS fizz (exports `fizzy_*`), adaptador de portadora Noise | +8 exports `_Z`: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, ctor de `MinimalTigonHttpClient`, outros (research archive) | found |
| `libffsingletonmerged.so` | 2.419.144 B | `TigonServiceHolder`, API `TigonRequest`, cliente DGW, `QlogCollector`, telemetria falco / onefabric; NEEDED agora inclui `libdgw-tigon-service.so` | mudança menor, +39.904 B | found |
| `libdgw-tigon-service.so` | 45.880 B | cola do serviço DGW Tigon (seção 5) | novo | found |
| `libtigon-ue-reporter.so` | 16.776 B | telemetria de eventos inesperados (seção 9) | apenas rebuild | found |
| `mnscertificateverifier` | não examinado | carregado junto de `dgw-tigon-service` em `DGWTigonService.<clinit>`; se código nativo o chama é unknown | unknown | found (load), unknown (use) |

As entradas de catálogo das mesmas libs (hashes, cobertura de decompilação, downloads) estão em WA_NATIVE_LIBS.

### 10.1 Contadores de footprint (found, dependem da métrica)

| Contagem (smali, linhas com distinção de maiúsculas) | 2.26.36.1 | 2.27.2.2 |
|-------------------------------------|-----------|----------|
| `tigon` | ~3.982 | 5.167 |
| `Tigon` | ~3.245 | 4.653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1.238 |
| `chatd` | ~155 | 225 |

Contagens de ocorrências (não de linhas): `tigon` 6.404 (2.26.49.6) a 7.700 (2.27.2.2); `distribgw` (sem distinção de maiúsculas) 748 a 787; `chatd` 195 a 229. O research archive sinaliza que a métrica (linhas vs ocorrências, tratamento de maiúsculas) diferiu entre as passagens, então só a direção (footprint maior do Tigon) é significativa.

---

## 11. Histórico de versões desta superfície

| Versão | Mudança | Tier |
|---------|--------|------|
| 2.26.36.1 | inventário Tigon / DGW documentado pela primeira vez a partir de `libffsingletonmerged.so` e smali | found |
| 2.26.49.6 | `com/crossapp/tigonhttp/noise` encontrado (Tigon sobre Noise); `TigonHttpClientConfig$Ohai` encontrado, preenchido por `X/0jQ` com endpoints de relay Fastly; classes de fábrica de transporte Rust e configs de retry / override de stream-group do DGW apareceram | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` novos; pacotes `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter` vistos; entrada de relay Cloudflare presente; verificador SEV-SNP passou de strings de caminho Rust para nomes C++; `JDGWClient.initHybrid` ganhou `HardcodedIpSuppressionChecker`; tag `DGW_TUNNEL_MUSE` | found |

---

## 12. Distinções importantes

| Não confundir | Detalhe |
|----------------|--------|
| Tigon vs chatd | Tigon é o cliente HTTP/stream da Meta; chatd é a conexão Noise XX em Java do WhatsApp para stanzas |
| Canal Tigon Noise vs Noise do chatd | stacks diferentes (nativa, portadora WebSocket, atestação) vs Java, TCP cru; o mesmo nome de pattern não implica nada |
| `DGWTigonService` vs `DGWClient` | o primeiro é um service holder Tigon HTTP/QUIC (Java + `libdgw-tigon-service.so`); o segundo é o cliente de streams DistribGW em `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` vs stack HTTP | a lib é só cola; a stack em si está em `libwhatsappmerged.so` |
| `enable_http3` vs `quicEnabled` | `enable_http3` está só em `libffsingletonmerged.so`; `quicEnabled` / `quicKnobs` estão na lib DGW e na sua config Java |
| Rótulo de stream DGW `XPLAT_RS_MQTT` vs um cliente MQTT | apenas rótulo; não existe cliente MQTT no APK |
| `WATokenResolver` | aninhado em `WATigonAsyncAuthServiceHolder`, não é uma classe de nível superior |
| nomes `fftigonuploadimpl` | nomes de soloader / smali, não strings nativas |
| Presença em config vs uso | cada flag nas seções 3 e 5.4 é um nome de campo; nenhum valor ou habilitação foi observado |

---

## 13. Quadro completo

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

As caixas mostram relações de classes e símbolos (found). As setas mostram a direção dos dados implícita nos nomes; nenhum tráfego foi observado.

---

## 14. Notas / limites

Somente análise estática (listas de classes e campos smali, símbolos ELF, `strings -a`, evidência do research archive). Nada é `tested`; nenhum tráfego foi capturado nem interceptado.

Reverificado para este relatório contra a árvore consumer 2.27.2.2: listas de classes de Tigon, noise, dgw e pando, todas as listas de campos das seções de `TigonHttpClientConfig`, lista de campos de `DGWTigonClientConfig`, constantes de relay `X/G81`, tamanho / sha256 / NEEDED / símbolos-chave de `libdgw-tigon-service.so` e `libtigon-ue-reporter.so`, strings selecionadas em `libffsingletonmerged.so` e `libwhatsappmerged.so`. Todo o resto (contagens de hits, nomes de funções Ghidra, comparações com 49.6, ids de flag e ids de classe da 2.26.41.6) vem do research archive e mantém sua própria tag de versão.

| # | Incógnita / não verificado | Tier |
|---|------------------------|------|
| 1 | Protocolo de rede para tráfego real: HTTP/2 vs HTTP/3-QUIC (apenas opções de config) | unknown |
| 2 | Framing de stream do DGW e a codificação MQTT-sobre-request-stream | unknown |
| 3 | Roteamento por feature entre chatd, Tigon e DGW | inferred |
| 4 | Se o DGW carrega streams OHAI Private Processing, subscriptions GraphQL ou Meta AI | inferred |
| 5 | Quais componentes Java constroem `DGWTigonService` e com quais valores de config | unknown |
| 6 | Se QUIC, PQC, fizz mobile ou migração de conexão estão habilitados em produção (dirigido por servidor) | unknown |
| 7 | Hostnames e endpoints de edge usados por Tigon e DGW (só `gateway.facebook.com` e as URLs de relay são conhecidos) | unknown |
| 8 | Corpo da lambda de registro fbjni e de `generateBugReport` em `libdgw-tigon-service.so`; significado da segunda string de `initHybrid` e do campo de `getPreconnectIssuedAt` | unknown |
| 9 | Significado da tag `73` de `assets/native_deps.txt` e da lista de bibliotecas `X/0EB` | unknown |
| 10 | Se `mnscertificateverifier` é chamado a partir de `libdgw-tigon-service.so` | unknown |
| 11 | Se o canal Tigon Noise compartilha código com o handshake do chatd; significado dos novos knobs de `startNative` | unknown |
| 12 | Se a entrada de relay OHTTP Cloudflare e `AndroidMNSConnectivityCallbacks` são novos vs 2.26.49.6 (sem árvore 49.6 para comparar) | unknown |
| 13 | Se `report` de `libtigon-ue-reporter.so` é bit a bit igual ao da 2.26.49.6 | unknown |
| 14 | Business 2.27.2.2: presença de `libdgw-tigon-service.so` a partir de fatos do research archive, não listada de novo aqui | not re-verified |
| 15 | Ids ofuscados (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) e ids de flag (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) são da 2.26.41.6; não re-resolvidos na 2.27.2.2 | not re-verified |
| 16 | `X/0jQ` (49.6) vs `X/0ql` (2.27.2.2) como config builder de `Ohai`: ambos tomados do research archive, não reabertos | not re-verified |
| 17 | Finalidades de `DGW_TUNNEL_MUSE` e `XPLAT_RS_STARGATE` (só nomes) | inferred |
| 18 | Comparabilidade da métrica de contagem de hits entre passagens do research archive | inferred |
