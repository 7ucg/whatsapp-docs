<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp Tigon Transport — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** сетевой стек Meta Tigon в WhatsApp Android (consumer и Business): семейства Java-классов, секции `TigonHttpClientConfig`, интеграция в WhatsApp (auth, приоритет, очередь, retry, прокси), шлюз потоков запросов DistribGW (DGW), `DGWTigonService` и `libdgw-tigon-service.so`, `libtigon-ue-reporter.so`, канал Tigon-over-Noise, конфигурация релея OHTTP, связь с chatd, уровни доказательности и unknown

---

## 1. Обзор

Tigon — кроссплатформенный нативный HTTP-клиент Meta. WhatsApp Android встраивает его рядом со своим собственным Noise-соединением chatd (см. [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). Стек разделён между Java-обёртками (необфусцированные имена пакетов), JNI-клеевыми библиотеками и основным нативным кодом в `libwhatsappmerged.so` (HTTP/2, QUIC, TLS, MNS) и `libffsingletonmerged.so` (держатель сервиса Tigon, клиент DGW). Ничто в этом отчёте не `tested`: все утверждения статические (списки smali-классов, `strings -a`, ELF-символы, доказательства research archive). Роли `inferred` по именам, если не указан путь вызова.

| Компонент | Что это | Где | Tier |
|-----------|---------|-----|------|
| Tigon HTTP client | `TigonHttpClient` + `TigonHttpClientConfig` (13 вложенных секций конфигурации), нативный `crossapp::tigonhttp::TigonHttpClientBase` | `smali_classes13/com/crossapp/tigonhttp/`, `libwhatsappmerged.so` | found |
| Ядро Tigon | `com/facebook/tigon/**`: построитель запросов, держатель сервиса, перехватчики, мост HUC, наблюдатели, репортёр ошибок | classes9 / 13 / 15 / 16 | found |
| Интеграция в WhatsApp | резолвер auth-токена, калькулятор приоритета, политика очереди, перехватчик user-agent, клиент HUC, держатели Pando и Mexd | `com/whatsapp/tigon`, `com/whatsapp/infra/tigon`, `com/whatsapp/pando/chatd` | found |
| MNS | сетевой стек Meta под Tigon (`facebook::tigon::mns::TigonMNSService` и родственные; HTTP/2, HTTP/3 через mvfst, фабрика WebSocket) | `libwhatsappmerged.so` | found (символы); поведение unknown |
| Клиент DGW | клиент realtime-шлюза потоков запросов DistribGW и его построители | `com/facebook/distribgw/client/*`, `libffsingletonmerged.so` | found |
| Сервис DGW Tigon | `DGWTigonService` + нативная `libdgw-tigon-service.so`, новое в 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`, библиотека 45,880 B | found; роль inferred |
| Канал Tigon Noise | второй стек Noise внутри Tigon (канал аттестованного шлюза) | `com/crossapp/tigonhttp/noise/*` | found; назначение inferred |
| Репортёр неожиданных событий | JNI-телеметрия `libtigon-ue-reporter.so` | `com/facebook/tigon/unexpectedeventreporter/` | found |

Отдельные области в других отчётах (перекрёстные ссылки, здесь не повторяются): рукопожатие Noise XX chatd и фрейминг в WA_NOISE_TRANSPORT (раздел 13 перечисляет Tigon/DGW рядом с ним); потребители Psiphon / SOCKS-прокси в [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (раздел 8); канал VM аттестованного шлюза Noise в [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md); скачивание/загрузка медиа в [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md); каталог по библиотекам в [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 Основа доказательств и версии

| Источник | Версия | Примечания |
|----------|--------|------------|
| Research archive `Protocols/tigon-transport` (исходная инвентаризация) | 2.26.36.1 | инвентаризация классов и строк; перепроверено в 2.26.49.6 и 2.27.2.2 |
| Повторная верификация research archive и состязательная перепроверка | 2.26.49.6 / 2.27.2.2 | выборочные проверки, не полный повторный анализ |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | впервые задокументировано 2026-12-30; частичная массовая декомпиляция Ghidra |
| Research archive `native-libs/libtigon-ue-reporter.so` | символы 2.26.36.1, дельта 2.27.2.2 | вердикт «только пересборка» относительно 2.26.49.6 |
| Собственная перепроверка для этого отчёта | дерево apktool consumer 2.27.2.2 + `Libs/` | списки классов, списки `.field` классов конфигурации, константы enum, размер ELF / sha256 / NEEDED, выборочные `strings -a` |
| Business 2.27.2.2 | 2.27.2.2 | smali `DGWTigonService` присутствует (`smali_classes16`); наличие библиотеки взято из фактов research archive, повторно не перечислялось |

Обфусцированные id `X/*` меняются от сборки к сборке и помечаются версией везде, где встречаются. Имена `com/facebook/**`, `com/crossapp/**`, `com/whatsapp/tigon*` не обфусцированы и были повторно найдены в 2.27.2.2.

---

## 2. Tigon HTTP client

### 2.1 Семейства классов (found, 2.27.2.2)

| Пакет / класс | Роль (по имени и членам) | Tier |
|---------------|--------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`, `…ServiceHolder`) | Java-фасад над нативным клиентом; держит держатель сервиса | found |
| `TigonHttpClientConfig` (+ 13 вложенных секций, раздел 3) | объект конфигурации, читаемый JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`, `TigonRetryRulesHolder`, `TigonEventLoopThreadHelper`, `TigonChunkedBodyProvider`, `TigonResult` | держатели политик очереди и retry, поток event-loop, тела запросов chunked | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder), `TigonServiceHolder`, `TigonServiceHolderProvider`, `TigonAuthHandler`, `TigonErrorCode`, `HttpPriorityContext`, `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`, `RequestInterceptor`, `ResponseInterceptor`, `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`, `HucBodyStream`, `HucRequestToken`, `TigonHucBodyProvider`: мост `HttpURLConnection` поверх Tigon | found |
| `com/facebook/tigon/tigonobserver/*`, `…/observers/*` | observable- и observer-данные, `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | колбэки смены сети в реестр MNS (classes15; новый пакет со времени проверки 2.26.49.6) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | Java-сторона `libtigon-ue-reporter.so` (раздел 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | выполнения Pando GraphQL поверх Tigon; поля `PandoTigonConfig`: `disableContentLengthHeader`, `enableParseOnClientExecutor`, `failNetworkOnZeroTimeout`, `headers`, `requestUrl`, `shouldGzipCompressBody` | found |

`TigonRequest` несёт `method` (`GET` / `HEAD` / `POST`), `headers`, `connectionTimeoutMS`, `idleTimeoutMS`, `requestTimeoutMS`, `responseTimeoutMS`, `retryable`, `replaySafe`, `authHandler`, `httpPriorityContext`, `loggingId`, `requestCategory` и `purpose` (обфусцированные типы enum `X/FRW`, `X/FRX`, 2.27.2.2). Нативные экспорты в `libffsingletonmerged.so` соответствуют: `TigonRequest::setRequestTimeout`, `setIdleTimeout`, `setRequestCategory`, `setBackgroundPersistenceMode`, `setRequestZstdCompressionLevel`, `setRequestZstdWindowLog` (found).

### 2.2 Нативные точки входа (found, `native`-методы smali, 2.27.2.2)

| Класс | Native | Примечание к сигнатуре |
|-------|--------|------------------------|
| `TigonHttpClientBase` | `initHybrid` | принимает `TigonHttpClientConfig`, две строки, плановый + обычный executor, `HucClient`, `XAnalyticsHolder`, `TigonXplatInterceptorsHolder`, `HttpPriorityCalculatorProvider`, `TigonRetryRulesHolder`, `TigonQueuePolicyHolder`, `Function0` |
| `TigonHttpClientBase` | `preconnect(String)`, `preconnectWebSocket(String, boolean, boolean)`, `cancelWebSocketPreconnect()` | preconnect для HTTP и WebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`, `setProxyClientIPAddress(String, int, String)` | хуки прокси (consumer: раздел 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`, `runEventLoop()`, `generateBugReport()`, `syncDiskCachesForTest()` | жизненный цикл, event loop, диагностика |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | нативная обёртка, запрашивающая у Java-резолвера токен для каждого запроса |
| `WATigonMexdServiceHolder` (extends `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | сервис Tigon, бэкенд которого — GraphQL-клиент chatd (раздел 5.2) |

### 2.3 Интеграция в WhatsApp (found)

| Класс | Роль | Tier |
|-------|------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ вложенные `$WATokenResolver`, `$WATokenResolverResult`) | прикрепляет auth-токен WhatsApp к запросам Tigon; резолвер — вложенный класс, класса `WATokenResolver` верхнего уровня нет | found; содержимое токена не читалось |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | приоритизация запросов | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | политика очереди | found |
| `com/whatsapp/infra/tigon/WAHucClient` | клиент `HttpURLConnection` поверх Tigon | found |
| `WAUserAgentInterceptor` | перехватчик user-agent (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | HTTP-клиент для трафика TEE / OHTTP; обращается к свойству хоста fwdproxy только в режиме E2E (см. [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`, `WAChatdGraphQLClient`, `WAChatdGraphQLCallbacks` | GraphQL поверх соединения chatd, предоставляемый Tigon как сервис | имена found; маршрутизация inferred |

---

## 3. Секции `TigonHttpClientConfig` (found, 2.27.2.2)

Имена полей взяты из списков `.field` smali-классов. Значения определяются сервером / конфигурацией и `unknown`, если не указано иное. Типы: `Z` bool, `I` int, `J` long, `S` string.

| Секция | Поля |
|--------|------|
| верхний уровень | `cacheDirectory` S, `connectionExpiryTimeoutMs` I, `disableZstd` Z, `enableNoiseGate` Z, `forceHttp2` Z, `forceHttp2HostsRegex` S, `http2ConnectionFlowControlWindow` I, `http2StreamFlowControlWindow` I, `http2MaxInFlightRequestsPerConnection` I, `…ForHosts` I, `…HostsRegex` S, `http3EnableExtendedConnect` Z, `mnsRequestBodyBackpressureMaxBufferSize` J, `mnsZstdDStreamReuseEnabled` Z, `mnsZstdDecoderDrainEnabled` Z, `requestInterceptorsOrder` / `responseInterceptorsOrder` S[], `additionalRedirectHeaders` S[], `tcpDelayMs` I, `transactionReceiveTimeoutMs` I, `transactionReceiveTimeoutMaxExtensions` I, `transactionReceiveTimeoutStartsAtRequestBodyAck` Z |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (hedged race для пути Giphy; назначение inferred по именам) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

Наблюдения:
- `forceHttp2*`, `http3EnableExtendedConnect` и секция `Quic` показывают, что HTTP/2 и HTTP/3 настраиваются оба (found). Какой из них несёт реальный трафик — `unknown` (раздел 9).
- `Tls.pqcEnabled` и `Tls.fizzMobileEnabled` называют постквантовую опцию TLS и мобильный стек TLS Fizz; включена ли какая-либо из них в production — `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` называет allowlist заголовков с учётными данными; содержимое списка — конфигурация, `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` — тестовые хуки; использование свойства fwdproxy TEE описано в WA_DEV_BETA_FEATURES (только внутри режима E2E).

---

## 4. DistribGW (DGW)

### 4.1 Java-классы (found, 2.27.2.2)

| Пакет | Классы | Примечания |
|-------|--------|------------|
| `com/facebook/distribgw/client/` | `DGWClient`, `DGWClientConfig`, `DGWConnectSchedulerConfig`, `DGWFallbackConfig`, `DGWZeroRatingManager`, `DGWPersonalizationConfig`, `DGWPersonalizationProperty`, `DGWPersonalizationThreshold`, `DgwFreshConfigProvider`, `ConnectivityManagerOptions`, `RequestOptions`, `networkmonitor/JDGWNetworkRevalidatorBridge` | разбросаны по classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`, `DGWWriterConfig`, `QoSMonitoringClientConfig`, `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15), `DGWTigonClientConfig` (classes16) | раздел 5 |

### 4.2 Нативные строки в `libffsingletonmerged.so` (found, `strings -a`, 2.27.2.2; плюс метки только из smali)

| Строка | Прочтение |
|--------|-----------|
| `concurrent_streams_XPLAT_RS_MQTT`, `created_streams_XPLAT_RS_MQTT` | счётчики по типу потока для потока запросов с меткой MQTT |
| `concurrent_streams_XPLAT_RS_STARGATE`, `created_streams_XPLAT_RS_STARGATE` | метка второго типа потока |
| `distribgw_tigon_tunnel`, `DGW_MQTTBYPASS` | теги туннеля: поток DGW, туннелируемый через соединение Tigon |
| `DGW_TUNNEL_MUSE` | новый тег туннеля со времени 2.26.49.6 (дельта research archive); назначение inferred (только имя) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms", "DGW throttling rate override to %lldms" | троттлинг соединений |
| `enable_http3` | только в этой библиотеке (нет в `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`, `appStatusOnPingSend` (smali `ConnectivityManagerOptions`), `is_zero_rated_context` (только smali) | фоновый ping, контекст zero-rating |
| `QlogCollector::GetInstance` / `getLogs` | сбор qlog QUIC (экспорты, `facebook::distribgw::client`) |
| `wa_request_stream` | метка группы потоков; найдена в smali (`X/Xdp`, 2.27.2.2), ни в одной таблице строк `Libs/*.so` |

DGW не является клиентом брокера MQTT: `mqtt` в smali встречается лишь незначительно и только как метки типов потоков и имена событий аналитики (found, совпадает с WA_NOISE_TRANSPORT раздел 13). Дельта research archive 2.27.2.2 для `libffsingletonmerged.so` (строки found, назначение inferred): `JDGWClient.initHybrid` получил завершающий аргумент `HardcodedIpSuppressionChecker` (`shouldSuppressHardcodedIp`), обработку `DGWDomainDecider` (`resolveDomainDecider`), `enableDGWMCLForegroundStateLogging`, `TigonRequestTimeoutDomain`.

### 4.3 Кто использует DGW (found / inferred)

| Пункт | Состояние | Tier |
|-------|-----------|------|
| Регистрация на стороне приложения | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` — единственная найденная регистрация в приложении (стриминг телеметрии) | found |
| Конструирование клиента DGW | строится с доменом `gateway.facebook.com`, `DGWFallbackConfig` равен null (всё выключено), конфигурация персонализации null (класс `AbstractC20460pC`, 2.26.41.6, из WA_CENSORSHIP_CIRCUMVENTION раздел 8; id не резолвился повторно в 2.27.2.2) | found (2.26.41.6) |
| Поведение fallback | `DGWFallbackConfig` имеет `isFallbackEnabled`, `fallbackDomain`, `numFailuresForFallback`, `fallbackReasons`, `isHardcodedIpFallbackEnabled`; Java-построитель его никогда не включает, нативные значения по умолчанию unknown | found / unknown |
| DGW как fallback chatd | отсутствует; ничто не связывает DGW с восстановлением при блокировке chatd | inferred по отсутствию |
| DGW как realtime-push для подписок GraphQL, Meta AI, OHAI Private Processing | предложено в research archive; ни один поток не прослежен | inferred (не подтверждено) |

---

## 5. `DGWTigonService` и `libdgw-tigon-service.so` (новое в 2.27.2.2)

### 5.1 Факты

| Факт | Значение | Tier |
|------|----------|------|
| Отсутствует в 2.26.49.6 | да; consumer и Business оба поставляют его в 2.27.2.2 (Business: smali присутствует, библиотека по research archive) | found |
| ELF | aarch64, stripped, NDK r25c, Android API 23, 45,880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (пересчитано, совпадает с research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | found |
| Экспорты (3) | `JNI_OnLoad`, `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B), typeinfo `DGWTigonService` | found |
| Natives | нет символов `Java_*`; регистрируются через fbjni из `JNI_OnLoad` | found |
| Java-загрузчик | `<clinit>` класса `DGWTigonService` загружает `dgw-tigon-service`, затем `mnscertificateverifier` через `X/0CD.A08` (2.27.2.2); `X/0EB` перечисляет библиотеку (индекс `0x3d`); `assets/native_deps.txt` содержит `dgw-tigon-service 73` | found; значение списка и тега unknown |
| Связана с | `libffsingletonmerged.so` перечисляет её в NEEDED и импортирует `getPreconnectIssuedAt` (тайминг preconnect: `tigon_preconnect_issued`, `_lead_time_ms`) | found |
| Единственный ссылающийся smali | `DGWTigonService`, `X/0EB` (2.27.2.2) | found |

### 5.2 Java-natives `DGWTigonService` (found)

| Native | Сигнатура | Примечание |
|--------|-----------|------------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | гибридный конструктор fbjni; вторая строка unknown (inferred: user agent или имя сервиса) |
| `setProxyHostAndPort` | `(String, int, String)V` | Java-обёртки: `setSystemProxyHostAndPort` передаёт `""` третьим аргументом, `setInAppProxyHostAndPort` передаёт значение вызывающего |
| `preconnect` | `(String)V` | Java-конструктор вызывает его сразу после `initHybrid` |
| `generateBugReport` | `()String` | адрес реализации unknown |

Если `tigonConnectionMigrationEnabled`, конструктор также создаёт `AndroidMNSConnectivityCallbacks` и пересылает сетевые события в нативный реестр (found в smali; этот native находится в другом месте).

### 5.3 Нативное поведение (inferred)

`initHybrid` читает около 40 полей `DGWTigonClientConfig` через кэшированные JNI field id, заполняет нативный `MinimalTigonHttpClientConfig`, получает или создаёт общий event loop «MNS» (`getOrCreateSharedEventLoop`; имена потоков `dgw_mns_event_loop_thread`, `mns_shared_event_loop_thread`) и конструирует `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. Код HTTP/2, QUIC (mvfst) и TLS (fizz) не находится в этой библиотеке; он резолвится из `libwhatsappmerged.so` (импорты `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, ctor / dtor / `run` класса `mns::EventLoop`). Библиотека не содержит имён хостов, URL, ключей или токенов (found, strings).

Массовая декомпиляция Ghidra (research archive, 2.27.2.2, имена восстановлены автором research archive, тела прочитаны частично):

| Адрес | Восстановленное имя | Tier |
|-------|---------------------|------|
| `00105160` (7,572 B) | `DGWTigonService_initFromConfig` | inferred (callee и строки; отображение полей на структуру не проверено) |
| `00107730` (1,484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (читает `mHybridData`, бросает NPE при null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`); тело лямбды регистрации не читалось | found (вызов), unknown (тело) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (возвращает сохранённое поле timestamp; смещение unknown) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` и `ro.arch` против `exynos9810` для выбора пути атомарных операций | inferred (по аналогии с `libsigmux`) |

### 5.4 Поля `DGWTigonClientConfig` (found, 2.27.2.2, список `.field`; companion-построитель `X/YWa`)

| Группа | Поля |
|--------|------|
| Переключатели транспорта | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| Таймауты / лимиты (секунды, если не `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / потоки | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| Миграция соединения | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| Жизненный цикл соединения | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| Телеметрия / отладка | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| Прочее | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

Пересечение с `TigonHttpClientConfig` (раздел 3: `Quic`, `Tls`, `Tcp`, `Dns`, `DiskCache`, `Telemetry`) показывает, что `DGWTigonService` — второй, ориентированный на DGW клиент Tigon с теми же семействами параметров. Поля `*ForTunnel` связывают его с тегами туннеля DGW (раздел 4.2) только по имени (inferred).

Какие Java-компоненты конструируют `DGWTigonService`, с какими значениями и несёт ли он какой-либо чат-трафик WhatsApp: `unknown`.

---

## 6. Где Tigon несёт трафик

Кодовый путь есть только у строк с пометкой found. Всё остальное — роль, выведенная (inferred) из имён классов и конфигурации.

### 6.1 Карта трафика

| Трафик | Маршрут | Tier |
|--------|---------|------|
| GraphQL через Pando | `PandoTigonService` выполняет Pando-выполнения поверх Tigon | found (класс); маршрутизация по запросам inferred |
| GraphQL поверх chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (сервис Tigon на базе клиента chatd), путь w:mex | имена found; маршрутизация inferred (см. WA_NOISE_TRANSPORT раздел 13) |
| Скачивание медиа | реализация скачивания на базе Tigon (`C43481Ixw` в 2.26.41.6 WA_MEDIA_UPLOAD; id свойств Tigon **37982**, **38437** задают таймаут запроса) | found (2.26.41.6); id не резолвился повторно |
| Загрузка медиа | `HttpsFormPost` — отдельный класс; имена soloader `libfftigonuploadimpl_so`, `libfftigonuploadconfiguration_androiddefault_so` (только smali / `MergedSoMapping` и `X/0CD`, ни в одной таблице строк `Libs/*.so`) | found (имена); использование inferred |
| TEE / OHTTP | `TeeTigonHttpClient`, `TigonHttpClientConfig$Ohai`, enum релеев (раздел 8) | found |
| Канал VM шлюза Noise | `/v1/noise` поверх Tigon с аттестацией (раздел 7) | found (строки); назначение inferred |
| Realtime-потоки | потоки запросов DGW поверх Tigon (раздел 4) | found (имена); пользователи inferred |
| Stanza чата (E2E-сообщения, квитанции, presence) | **chatd** (Java Noise XX поверх raw TCP), не Tigon | found; см. WA_NOISE_TRANSPORT |

### 6.2 Связь с chatd

Tigon / DGW — транспорт, отдельный от Noise-соединения chatd: другой Java-стек, другой код рукопожатия и другой носитель. Разделение не абсолютно (раздел 7: внутри Tigon существует канал Noise, а `WATigonMexdServiceHolder` соединяет GraphQL chatd с сервисом Tigon). Ни WA_NOISE_TRANSPORT, ни research archive не картируют маршрутизацию по функциям исчерпывающе: `inferred`.

### 6.3 Обработка прокси и системного прокси (found, id из 2.26.41.6)

| Пункт | Деталь |
|-------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon сам читает `http.proxyHost` / `https.proxyHost`, с переключателем прямого fallback (`isSystemProxyDirectFallbackEnabled`); не зависит от внутреннего сервиса прокси приложения |
| Внутренний прокси приложения | `WATigonProxyObserver` (`C12790bk`, 2.26.41.6) вызывает `setInAppProxyHostAndPort`; пропускается, если включены флаги **26734** / **26735** (Tigon) или **19905** / **19906** (прокси WA), есть пользовательский прокси, задан системный прокси или проба уже удалась |
| Psiphon / пользовательский прокси | маршруты Tigon отключаются, пока существует пользовательский прокси; подробности в WA_CENSORSHIP_CIRCUMVENTION разделы 4.6 и 8 |
| Tigon не транспорт chatd | сервис прокси питает Tigon и HTTP-клиенты; chatd использует собственную последовательность |

Id флагов относятся к 2.26.41.6; в 2.27.2.2 они не резолвились повторно (`unknown`, не изменились ли).

---

## 7. Канал Tigon Noise (`com/crossapp/tigonhttp/noise`)

Второй стек Noise живёт внутри Tigon (нативный, строки и имена классов). Полный Noise chatd описан в WA_NOISE_TRANSPORT; использование канала VM / агентом — в WA_HATCH_MUSE. Этот раздел перечисляет только поверхность со стороны Tigon.

### 7.1 Классы (found, 2.27.2.2)

| Пакет | Классы |
|-------|--------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`), `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`), `TigonNoiseContextConfig`, `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`, `NoiseConnectionDemandListener`, `NoiseConnectionDemandRejectionReason`, `NoiseHandshakeOutcome`, `NoisePrivateAuthConfig`, `NoisePrivateAuthMode`, `TigonNoiseAttestationVerifier`, `TigonNoiseChipAuthorization`, `TigonNoiseChipPolicy`, `TigonNoiseConnectionIntent` (+ `$Verified`, `$VerifiedKind`), `TigonNoiseContext`, `TigonNoiseGatewayCarrier`, `TigonNoiseGatewayListener`, `TigonNoiseGatewayStartOptions`, `TigonNoiseGatewayTransport`, `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`, `$TransparencyPolicy`) |

### 7.2 Enum и конфигурация (found)

| Пункт | Значения / поля |
|-------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`, `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`, `PRIVATE_AUTH_PEER_VERIFIED`, `ENROLLMENT_REQUIRED`, `KEY_REQUIRED`, `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`, `CONFIDENTIAL_DISCOVERY`, `CONFIDENTIAL_VM`, `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`, `HTTP1_UPGRADE` (соответствует `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`, `noiseHandshakeTimeoutMs`, `upgradeTimeoutMs`, `pingIntervalMs`, `maxMessageBytes`, `subprotocols`, `transportPolicy`, `transportPolicyNativeCode`, `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | bool верхнего уровня, шлюз для клиента с поддержкой Noise |
| natives `NoiseChannelManagerHolder` | `createNative`, `connectionKeyFromUrlNative`, `registerConnectionDemandListenerNative`, `unregisterConnectionDemandListenerNative`, `rejectConnectionDemandNative`, `setHttpEnabledNative`, `setPriorityEnabledNative`, `setEgressPriorityEnabledNative` |
| natives `TigonNoiseGatewayCarrier` | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`, `startNative` (endpoint, списки, байты ключа, верификатор аттестации), `sendWebsocketFrameNative`, `stopNative`, `cancelHandshakeNative` |

### 7.3 Нативная сторона (found, строки и символы)

| Где | Доказательство |
|-----|----------------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`, `TigonMNSNoiseSupport`, `crossapp::tigonhttp::noise::JTigonNoiseContext`, `TigonMNSWebSocketFactory` |
| Верификатор SEV-SNP (research archive, с 2.26.49.6 по 2.27.2.2) | путь Rust `TigonNoise/rust/sev_verifier` заменён на C++ `NoiseSevSnpAttestationVerifierCpp` с `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) и `makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (имена found; интерпретация inferred) |
| Сигнатура JNI | `startNative` шлюза Tigon Noise получил `Integer`, `Boolean` и четыре параметра `Integer` перед верификатором; значение unknown |
| `libffsingletonmerged.so` | строк Noise нет (research archive 2.27.2.2) |

Связь этого стека Noise с рукопожатием chatd (общий код, паттерн, фрейминг) — `unknown`; WA_NOISE_TRANSPORT раздел 16 указывает, что их нельзя путать.

---

## 8. Конфигурация релея OHTTP (found, 2.27.2.2)

| Пункт | Значение | Tier |
|-------|----------|------|
| `TigonHttpClientConfig$Ohai` | поля в разделе 3; заполняются в построителе конфигурации (`X/0ql` в 2.27.2.2, `X/0jQ` в 2.26.49.6 по research archive; оба обфусцированы) | found |
| Enum релеев `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`; `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`; `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| Пользователи enum | `TeeTigonHttpClient`, `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| Запись Cloudflare: новая ли относительно 2.26.49.6 | `unknown` (нет дерева 49.6 для сравнения) | unknown |
| Несут ли потоки DGW или Tigon OHAI Private Processing | половина Tigon (конфигурация + эндпоинты релеев) found; участие DGW `inferred`, не подтверждено | found / inferred |

Сама криптография OHAI (`libohai.so`) описана в WA_NATIVE_LIBS; эти эндпоинты — константы конфигурации, а не свидетельство наблюдаемого трафика.

---

## 9. `libtigon-ue-reporter.so`

JNI-репортёр, пересылающий «неожиданные события» Tigon (аномалии сетевого уровня) в Java-телеметрию. Не логика протокола WhatsApp: ни строк, ни импортов криптографии или протокола (found).

| Факт | 2.26.49.6 | 2.27.2.2 | Tier |
|------|-----------|----------|------|
| Размер | 16,592 B | 16,776 B (перепроверено) | found |
| префикс sha256 | `3a0536d413056e39` | `f52af4242ca6cfce` (пересчитано) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| Экспорты | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`, `libc++_shared.so`, `libfbjni.so`, `libc.so` | идентично | found |
| Набор импортируемых символов | md5 `164443bb…` | идентичный md5 | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| Функции (Ghidra) | 111 | 99 (96 идентичных, 1 переименована, 2 добавлено, 14 удалено) | found; сопоставление по отпечаткам |

Java API: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`); нативный `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` вызывает `getEventBuilder`, затем `annotate` для каждой записи metadata; `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` устанавливает репортёр (импортируется из `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` находится в Java-классе (smali_classes13); `X/0EB` тоже ссылается на неё.

Вердикт относительно 2.26.49.6: только пересборка. Добавленный код — вспомогательная атомарная операция fetch-add (LSE `LDADD` против LL/SC) в пути счётчика ссылок `shared_ptr` и PLT-трамплин; тело `report` в 712 B было заново разбито выносом (outlining). Новых содержательных строк нет (inferred, research archive). Ведёт ли себя `report` бит-в-бит так же: unknown.

---

## 10. Нативные компоненты

| Библиотека | Размер (2.27.2.2) | Роль в Tigon | Изменение относительно 2.26.49.6 | Tier |
|------------|-------------------|--------------|----------------------------------|------|
| `libwhatsappmerged.so` | 7,645,488 B | ядро Tigon HTTP (`crossapp::tigonhttp::*`), сервис MNS, HTTP/2, HTTP/3 (`MNS/mvfst-mobile`, `MNS/ngtcp2`, `h3-alias-02`), TLS fizz (экспорты `fizzy_*`), адаптер носителя Noise | +8 экспортов `_Z`: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`, `getOrCreateSharedEventLoop`, ctor `MinimalTigonHttpClient`, прочие (research archive) | found |
| `libffsingletonmerged.so` | 2,419,144 B | `TigonServiceHolder`, API `TigonRequest`, клиент DGW, `QlogCollector`, телеметрия falco / onefabric; NEEDED теперь включает `libdgw-tigon-service.so` | небольшое изменение, +39,904 B | found |
| `libdgw-tigon-service.so` | 45,880 B | клей сервиса DGW Tigon (раздел 5) | новая | found |
| `libtigon-ue-reporter.so` | 16,776 B | телеметрия неожиданных событий (раздел 9) | только пересборка | found |
| `mnscertificateverifier` | не исследовалась | загружается рядом с `dgw-tigon-service` в `DGWTigonService.<clinit>`; вызывает ли нативный код в неё — unknown | unknown | found (загрузка), unknown (использование) |

Записи каталога для тех же библиотек (хеши, покрытие декомпиляции, скачивания) находятся в WA_NATIVE_LIBS.

### 10.1 Счётчики footprint (found, зависят от метрики)

| Количество (smali, строки с учётом регистра) | 2.26.36.1 | 2.27.2.2 |
|----------------------------------------------|-----------|----------|
| `tigon` | ~3,982 | 5,167 |
| `Tigon` | ~3,245 | 4,653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1,238 |
| `chatd` | ~155 | 225 |

Количество вхождений (не строк): `tigon` 6,404 (2.26.49.6) до 7,700 (2.27.2.2); `distribgw` (без учёта регистра) 748 до 787; `chatd` 195 до 229. Research archive отмечает, что метрика (строки против вхождений, обработка регистра) различалась между проходами, поэтому значимо только направление (больший footprint Tigon).

---

## 11. История версий этой поверхности

| Версия | Изменение | Tier |
|--------|-----------|------|
| 2.26.36.1 | Инвентаризация Tigon / DGW впервые задокументирована по `libffsingletonmerged.so` и smali | found |
| 2.26.49.6 | найден `com/crossapp/tigonhttp/noise` (Tigon поверх Noise); найден `TigonHttpClientConfig$Ohai`, заполняется `X/0jQ` эндпоинтами релея Fastly; появились классы фабрики транспорта на Rust и конфигурации retry / override групп потоков DGW | found |
| 2.27.2.2 | новые `DGWTigonService` + `libdgw-tigon-service.so`; замечены пакеты `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter`; присутствует запись релея Cloudflare; верификатор SEV-SNP перешёл со строк пути Rust на имена C++; `JDGWClient.initHybrid` получил `HardcodedIpSuppressionChecker`; тег `DGW_TUNNEL_MUSE` | found |

---

## 12. Ключевые различия

| Не путать | Деталь |
|-----------|--------|
| Tigon и chatd | Tigon — HTTP/потоковый клиент Meta; chatd — Java-соединение Noise XX WhatsApp для stanza |
| Канал Tigon Noise и Noise chatd | разные стеки (нативный, носитель WebSocket, аттестация) против Java, raw TCP; одинаковое имя паттерна ничего не означает |
| `DGWTigonService` и `DGWClient` | первый — держатель сервиса Tigon HTTP/QUIC (Java + `libdgw-tigon-service.so`); второй — клиент потоков DistribGW в `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` и HTTP-стек | библиотека — только клей; сам стек находится в `libwhatsappmerged.so` |
| `enable_http3` и `quicEnabled` | `enable_http3` есть только в `libffsingletonmerged.so`; `quicEnabled` / `quicKnobs` — в библиотеке DGW и её Java-конфигурации |
| Метка потока DGW `XPLAT_RS_MQTT` и клиент MQTT | только метка; клиента MQTT в APK нет |
| `WATokenResolver` | вложен в `WATigonAsyncAuthServiceHolder`, не класс верхнего уровня |
| имена `fftigonuploadimpl` | имена soloader / smali, не нативные строки |
| Наличие конфигурации и использование | каждый флаг в разделах 3 и 5.4 — имя поля; ни значение, ни включение не наблюдались |

---

## 13. Полная картина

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

Блоки показывают отношения классов и символов (found). Стрелки показывают направление данных, подразумеваемое именами; трафик не наблюдался.

---

## 14. Примечания / ограничения

Только статический анализ (списки классов и полей smali, ELF-символы, `strings -a`, доказательства research archive). Ничто не `tested`; трафик не захватывался и не перехватывался.

Перепроверено для этого отчёта по дереву consumer 2.27.2.2: списки классов Tigon, noise, dgw и pando, все списки полей секций `TigonHttpClientConfig`, список полей `DGWTigonClientConfig`, константы релеев `X/G81`, размер / sha256 / NEEDED / ключевые символы `libdgw-tigon-service.so` и `libtigon-ue-reporter.so`, выборочные строки в `libffsingletonmerged.so` и `libwhatsappmerged.so`. Всё остальное (счётчики попаданий, имена функций Ghidra, сравнения с 49.6, id флагов и id классов 2.26.41.6) взято из research archive и сохраняет собственный тег версии.

| # | Unknown / не проверено | Tier |
|---|------------------------|------|
| 1 | Протокол на проводе для реального трафика: HTTP/2 против HTTP/3-QUIC (только опции конфигурации) | unknown |
| 2 | Фрейминг потоков DGW и кодирование MQTT-over-request-stream | unknown |
| 3 | Маршрутизация по функциям между chatd, Tigon и DGW | inferred |
| 4 | Несёт ли DGW потоки OHAI Private Processing, подписки GraphQL или Meta AI | inferred |
| 5 | Какие Java-компоненты конструируют `DGWTigonService` и с какими значениями конфигурации | unknown |
| 6 | Включены ли QUIC, PQC, fizz mobile или миграция соединений в production (определяется сервером) | unknown |
| 7 | Edge-хосты и эндпоинты, используемые Tigon и DGW (известны только `gateway.facebook.com` и URL релеев) | unknown |
| 8 | Тело лямбды регистрации fbjni и `generateBugReport` в `libdgw-tigon-service.so`; значение второй строки `initHybrid` и поля `getPreconnectIssuedAt` | unknown |
| 9 | Значение тега `73` в `assets/native_deps.txt` и списка библиотек `X/0EB` | unknown |
| 10 | Вызывается ли `mnscertificateverifier` из `libdgw-tigon-service.so` | unknown |
| 11 | Делит ли канал Tigon Noise код с рукопожатием chatd; значение новых параметров `startNative` | unknown |
| 12 | Новы ли запись релея Cloudflare OHTTP и `AndroidMNSConnectivityCallbacks` относительно 2.26.49.6 (нет дерева 49.6 для сравнения) | unknown |
| 13 | Равен ли `report` в `libtigon-ue-reporter.so` бит-в-бит версии 2.26.49.6 | unknown |
| 14 | Business 2.27.2.2: наличие `libdgw-tigon-service.so` взято из фактов research archive, здесь повторно не перечислялось | not re-verified |
| 15 | Обфусцированные id (`AbstractC20460pC`, `C12790bk`, `C43481Ixw`) и id флагов (**26734**, **26735**, **19905**, **19906**, **37982**, **38437**) относятся к 2.26.41.6; в 2.27.2.2 не резолвились повторно | not re-verified |
| 16 | `X/0jQ` (49.6) против `X/0ql` (2.27.2.2) как построитель конфигурации `Ohai`: оба взяты из research archive, повторно не открывались | not re-verified |
| 17 | Назначение `DGW_TUNNEL_MUSE` и `XPLAT_RS_STARGATE` (только имена) | inferred |
| 18 | Сопоставимость метрики счётчиков попаданий между проходами research archive | inferred |
