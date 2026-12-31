<!-- src-sha1: 5e5c9c8fd177fc07c37ccc204a69f473b142b4ed -->
# WhatsApp نقل Tigon — تقرير RE كامل
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** حزمة شبكة Meta Tigon كما تُشحن في WhatsApp Android (المستهلك والأعمال): عائلات أصناف Java، أقسام `TigonHttpClientConfig`، ربط WhatsApp (المصادقة، الأولوية، الطابور، إعادة المحاولة، البروكسي)، بوابة تدفق الطلبات DistribGW (DGW)، `DGWTigonService` و`libdgw-tigon-service.so`، `libtigon-ue-reporter.so`، قناة Tigon-over-Noise، إعداد مرحّل OHTTP، العلاقة بـ chatd، مستويات الدليل والمجهولات

---

## 1. نظرة عامة

Tigon هو عميل HTTP أصلي متعدد المنصات من Meta. يضمّنه WhatsApp Android بجانب اتصال Noise chatd الخاص به (انظر [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)). تنقسم الحزمة بين مغلّفات Java (أسماء حزم غير مُعتَّمة) ومكتبات JNI اللاصقة والكود الأصلي الثقيل في `libwhatsappmerged.so` (HTTP/2 وQUIC وTLS وMNS) و`libffsingletonmerged.so` (حامل خدمة Tigon وعميل DGW). لا شيء في هذا التقرير `tested`: كل الادعاءات ثابتة (قوائم أصناف smali، و`strings -a`، ورموز ELF، وأدلة الـ research archive). الأدوار `inferred` من الأسماء ما لم يُذكر مسار استدعاء.

| المكوّن | ما هو | أين | المستوى |
|-----------|-----------|-------|------|
| عميل Tigon HTTP | `TigonHttpClient` + `TigonHttpClientConfig` (13 قسم إعداد متداخل)، و`crossapp::tigonhttp::TigonHttpClientBase` الأصلي | `smali_classes13/com/crossapp/tigonhttp/`، `libwhatsappmerged.so` | found |
| نواة Tigon | `com/facebook/tigon/**`: باني الطلبات، حامل الخدمة، المعترضات، جسر HUC، المراقبون، مُبلّغ الأخطاء | classes9 / 13 / 15 / 16 | found |
| ربط WhatsApp | محلّل token المصادقة، حاسب الأولوية، سياسة الطابور، معترض user-agent، عميل HUC، حاملا Pando وMexd | `com/whatsapp/tigon`، `com/whatsapp/infra/tigon`، `com/whatsapp/pando/chatd` | found |
| MNS | حزمة شبكة Meta تحت Tigon (`facebook::tigon::mns::TigonMNSService` وما حولها؛ HTTP/2، HTTP/3 عبر mvfst، مصنع WebSocket) | `libwhatsappmerged.so` | found (symbols); behaviour unknown |
| عميل DGW | عميل بوابة طلبات DistribGW الفورية وبُناته | `com/facebook/distribgw/client/*`، `libffsingletonmerged.so` | found |
| خدمة DGW Tigon | `DGWTigonService` + المكتبة الأصلية `libdgw-tigon-service.so`، جديدة في 2.27.2.2 | `smali_classes15/com/facebook/tigon/dgw/`، مكتبة 45,880 B | found; role inferred |
| قناة Tigon Noise | حزمة Noise ثانية داخل Tigon (قناة بوابة مُصدَّقة) | `com/crossapp/tigonhttp/noise/*` | found; purpose inferred |
| مُبلّغ الأحداث غير المتوقعة | JNI للقياس عن بُعد `libtigon-ue-reporter.so` | `com/facebook/tigon/unexpectedeventreporter/` | found |

نطاقات منفصلة في تقارير أخرى (روابط مرجعية، دون تكرار هنا): مصافحة Noise XX وتأطير chatd في WA_NOISE_TRANSPORT (القسم 13 يسرد Tigon/DGW بجانبها)؛ مستهلكو Psiphon / بروكسي SOCKS في [WA_CENSORSHIP_CIRCUMVENTION.md](./WA_CENSORSHIP_CIRCUMVENTION.md) (القسم 8)؛ قناة VM لبوابة Noise المُصدَّقة في [WA_HATCH_MUSE.md](./WA_HATCH_MUSE.md)؛ تنزيل/رفع الوسائط في [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md)؛ الفهرس لكل مكتبة في [WA_NATIVE_LIBS.md](./WA_NATIVE_LIBS.md).

### 1.1 أساس الدليل والإصدارات

| المصدر | الإصدار | ملاحظات |
|--------|---------|-------|
| Research archive `Protocols/tigon-transport` (الجرد الأصلي) | 2.26.36.1 | جرد الأصناف والسلاسل؛ أُعيد التحقق في 2.26.49.6 و2.27.2.2 |
| إعادة تحقق Research archive وإعادة فحص خصومية | 2.26.49.6 / 2.27.2.2 | فحوص عينية، وليست إعادة تحليل كاملة |
| Research archive `native-libs/libdgw-tigon-service.so` | 2.27.2.2 | وُثّقت أول مرة 2026-12-30؛ فك ترجمة Ghidra جماعي جزئي |
| Research archive `native-libs/libtigon-ue-reporter.so` | رموز 2.26.36.1، دلتا 2.27.2.2 | حكم «إعادة بناء فقط» مقابل 2.26.49.6 |
| إعادة فحص خاصة بهذا التقرير | شجرة apktool للمستهلك 2.27.2.2 + `Libs/` | قوائم الأصناف، وقوائم `.field` لأصناف الإعداد، وثوابت enum، وحجم ELF / sha256 / NEEDED، ومقتطفات `strings -a` |
| Business 2.27.2.2 | 2.27.2.2 | smali لـ `DGWTigonService` موجود (`smali_classes16`)؛ وجود المكتبة مأخوذ من حقائق الـ research archive، دون إعادة سرد |

معرّفات `X/*` المُعتَّمة تتبدّل مع كل build وتُوسَم بالإصدار حيثما ظهرت. أسماء `com/facebook/**` و`com/crossapp/**` و`com/whatsapp/tigon*` غير مُعتَّمة وأُعيد إيجادها في 2.27.2.2.

---

## 2. عميل Tigon HTTP

### 2.1 عائلات الأصناف (found، 2.27.2.2)

| الحزمة / الصنف | الدور (من الاسم والأعضاء) | المستوى |
|-----------------|------------------------------|------|
| `com/crossapp/tigonhttp/TigonHttpClient` (+ `TigonHttpClientBase`، `…ServiceHolder`) | واجهة Java فوق العميل الأصلي؛ تحمل حامل الخدمة | found |
| `TigonHttpClientConfig` (+ 13 قسماً متداخلاً، القسم 3) | كائن الإعداد الذي يقرؤه JNI `initHybrid` | found |
| `TigonQueuePolicyHolder`، `TigonRetryRulesHolder`، `TigonEventLoopThreadHelper`، `TigonChunkedBodyProvider`، `TigonResult` | حاملو سياسة الطابور وإعادة المحاولة، خيط حلقة الأحداث، أجسام الطلب المجزأة | found |
| `com/facebook/tigon/iface/*` | `TigonRequest` (+ builder)، `TigonServiceHolder`، `TigonServiceHolderProvider`، `TigonAuthHandler`، `TigonErrorCode`، `HttpPriorityContext`، `TigonPropertyContainer` | found |
| `com/facebook/tigon/interceptors/*` | `Interceptor`، `RequestInterceptor`، `ResponseInterceptor`، `TigonXplatInterceptorsHolder` | found |
| `com/facebook/tigon/tigonhuc/*` | `HucClient`، `HucBodyStream`، `HucRequestToken`، `TigonHucBodyProvider`: جسر `HttpURLConnection` فوق Tigon | found |
| `com/facebook/tigon/tigonobserver/*`، `…/observers/*` | بيانات الـ observable والـ observer، `QPLIdGenerator` | found |
| `com/facebook/tigon/requestprioritization/calculatorprovider` | `HttpPriorityCalculatorProvider` | found |
| `com/facebook/tigon/connectivity/AndroidMNSConnectivityCallbacks` | استدعاءات تغيّر الشبكة إلى سجل MNS (classes15؛ حزمة جديدة منذ فحص 2.26.49.6) | found |
| `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` | الجانب Java من `libtigon-ue-reporter.so` (القسم 7) | found |
| `com/facebook/pando/primaryexecution/tigon/{PandoTigonService, PandoTigonConfig}` | تنفيذات Pando GraphQL فوق Tigon؛ حقول `PandoTigonConfig`: `disableContentLengthHeader`، `enableParseOnClientExecutor`، `failNetworkOnZeroTimeout`، `headers`، `requestUrl`، `shouldGzipCompressBody` | found |

يحمل `TigonRequest` الحقول `method` (`GET` / `HEAD` / `POST`)، `headers`، `connectionTimeoutMS`، `idleTimeoutMS`، `requestTimeoutMS`، `responseTimeoutMS`، `retryable`، `replaySafe`، `authHandler`، `httpPriorityContext`، `loggingId`، `requestCategory` و`purpose` (أنواع enum مُعتَّمة `X/FRW`، `X/FRX`، 2.27.2.2). الصادرات الأصلية في `libffsingletonmerged.so` تطابقها: `TigonRequest::setRequestTimeout`، `setIdleTimeout`، `setRequestCategory`، `setBackgroundPersistenceMode`، `setRequestZstdCompressionLevel`، `setRequestZstdWindowLog` (found).

### 2.2 نقاط الدخول الأصلية (found، دوال smali `native`، 2.27.2.2)

| الصنف | الدالة الأصلية | ملاحظة التوقيع |
|-------|--------|----------------|
| `TigonHttpClientBase` | `initHybrid` | تأخذ `TigonHttpClientConfig`، وسلسلتين، ومنفّذين (مجدول وعادي)، و`HucClient`، و`XAnalyticsHolder`، و`TigonXplatInterceptorsHolder`، و`HttpPriorityCalculatorProvider`، و`TigonRetryRulesHolder`، و`TigonQueuePolicyHolder`، و`Function0` |
| `TigonHttpClientBase` | `preconnect(String)`، `preconnectWebSocket(String, boolean, boolean)`، `cancelWebSocketPreconnect()` | اتصال مسبق لـ HTTP وWebSocket |
| `TigonHttpClientBase` | `setProxyHostAndPort(String, int, boolean)`، `setProxyClientIPAddress(String, int, String)` | خطافات البروكسي (المستهلك: القسم 6.3) |
| `TigonHttpClientBase` | `onAppStateChange(boolean)`، `runEventLoop()`، `generateBugReport()`، `syncDiskCachesForTest()` | دورة الحياة، حلقة الأحداث، التشخيص |
| `WATigonAsyncAuthServiceHolder` | `initHybrid(TigonServiceHolder, WATokenResolver, boolean, String[])` | غلاف أصلي يطلب token من المحلّل Java لكل طلب |
| `WATigonMexdServiceHolder` (يمدّد `TigonServiceHolder`) | `initHybrid(WAChatdGraphQLClient)` | خدمة Tigon خلفيتها عميل chatd GraphQL (القسم 5.2) |

### 2.3 ربط WhatsApp (found)

| الصنف | الدور | المستوى |
|-------|------|------|
| `com/whatsapp/tigon/WATigonAsyncAuthServiceHolder` (+ المتداخلان `$WATokenResolver`، `$WATokenResolverResult`) | يُلحق token مصادقة WhatsApp بطلبات Tigon؛ المحلّل صنف متداخل، ولا يوجد `WATokenResolver` في المستوى الأعلى | found; token contents not read |
| `com/whatsapp/infra/tigon/WAHttpPriorityCalculatorHolder` | ترتيب أولوية الطلبات | found |
| `com/whatsapp/infra/tigon/WAQueuePolicyHolder` | سياسة الطابور | found |
| `com/whatsapp/infra/tigon/WAHucClient` | عميل `HttpURLConnection`-فوق-Tigon | found |
| `WAUserAgentInterceptor` | معترض user-agent (classes16) | found |
| `com/whatsapp/infra/tee/connection/TeeTigonHttpClient` | عميل HTTP لحركة TEE / OHTTP؛ لا يستشير خاصية مضيف fwdproxy إلا داخل وضع E2E (انظر [WA_DEV_BETA_FEATURES.md](./WA_DEV_BETA_FEATURES.md)) | found |
| `com/whatsapp/pando/chatd/WATigonMexdServiceHolder`، `WAChatdGraphQLClient`، `WAChatdGraphQLCallbacks` | GraphQL فوق اتصال chatd معروض لـ Tigon كخدمة | names found; routing inferred |

---

## 3. أقسام `TigonHttpClientConfig` (found، 2.27.2.2)

أسماء الحقول مأخوذة من قوائم `.field` لأصناف smali. القيم يحرّكها الخادم / الإعداد و`unknown` ما لم يُذكر خلاف ذلك. الأنواع: `Z` منطقي، `I` عدد صحيح، `J` long، `S` سلسلة.

| القسم | الحقول |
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
| `Giphy` | `overMns` Z, `raceHedgeDelayMs` J (سباق متحوّط لمسار Giphy؛ الغرض مُستنتج من الأسماء) |
| `Dev` | `e2eProxyHostAndPort` S, `isRunningEndToEndTest` Z, `trustSandboxCertificates` Z |
| `Ohai` | `enabled` Z, `configProviderEnabled` Z, `ohttpTargetNewVip` Z, `proxyUrl` S, `proxyChunkedUrl` S, `allowDevserverProxyUrl` Z, `allowedGraphQLQueries` S |

ملاحظات:
- `forceHttp2*` و`http3EnableExtendedConnect` وقسم `Quic` تُظهر أن HTTP/2 وHTTP/3 كليهما قابل للإعداد (found). أيّهما يحمل الحركة الفعلية `unknown` (القسم 9).
- `Tls.pqcEnabled` و`Tls.fizzMobileEnabled` تسمّيان خياراً لـ TLS ما بعد الكم وحزمة Fizz mobile TLS؛ وهل أيٌّ منهما مُفعَّل في الإنتاج `unknown`.
- `HeaderSanitization.credentialDomainAllowlist` تسمّي قائمة سماح لترويسات الاعتماد؛ محتوى القائمة إعداد، `unknown`.
- `Dev.e2eProxyHostAndPort` / `trustSandboxCertificates` خطافات اختبار؛ استخدام خاصية fwdproxy لـ TEE موثّق في WA_DEV_BETA_FEATURES (داخل وضع E2E فقط).

---

## 4. DistribGW (DGW)

### 4.1 أصناف Java (found، 2.27.2.2)

| الحزمة | الأصناف | ملاحظات |
|---------|---------|-------|
| `com/facebook/distribgw/client/` | `DGWClient`، `DGWClientConfig`، `DGWConnectSchedulerConfig`، `DGWFallbackConfig`، `DGWZeroRatingManager`، `DGWPersonalizationConfig`، `DGWPersonalizationProperty`، `DGWPersonalizationThreshold`، `DgwFreshConfigProvider`، `ConnectivityManagerOptions`، `RequestOptions`، `networkmonitor/JDGWNetworkRevalidatorBridge` | موزّعة على classes5 / 8 / 16 |
| `com/facebook/realtime/requeststream/builder/dgw/` | `RequestStreamDGWBuilder`، `DGWWriterConfig`، `QoSMonitoringClientConfig`، `StreamGroupDecider` (+ `$StreamGroupDecision`) | classes16 |
| `com/facebook/tigon/dgw/` | `DGWTigonService` (classes15)، `DGWTigonClientConfig` (classes16) | القسم 5 |

### 4.2 السلاسل الأصلية في `libffsingletonmerged.so` (found، `strings -a`، 2.27.2.2؛ إضافة إلى تسميات smali فقط)

| السلسلة | القراءة |
|--------|---------|
| `concurrent_streams_XPLAT_RS_MQTT`، `created_streams_XPLAT_RS_MQTT` | عدّادات لكل نوع تدفق لتدفق طلبات موسوم MQTT |
| `concurrent_streams_XPLAT_RS_STARGATE`، `created_streams_XPLAT_RS_STARGATE` | تسمية نوع تدفق ثانٍ |
| `distribgw_tigon_tunnel`، `DGW_MQTTBYPASS` | وسوم نفق: تدفق DGW مُنفَّق فوق اتصال Tigon |
| `DGW_TUNNEL_MUSE` | وسم نفق جديد منذ 2.26.49.6 (دلتا research archive)؛ الغرض مُستنتج (الاسم فقط) |
| "DGW Closing/Not closing Tigon connection based on throttling rate %lldms"، "DGW throttling rate override to %lldms" | خنق الاتصال |
| `enable_http3` | في هذه المكتبة فقط (ليس في `libdgw-tigon-service.so`) |
| `bgPingIntervalMs`، `appStatusOnPingSend` (smali `ConnectivityManagerOptions`)، `is_zero_rated_context` (smali فقط) | ping الخلفية، سياق zero-rating |
| `QlogCollector::GetInstance` / `getLogs` | جمع qlog لـ QUIC (صادرات، `facebook::distribgw::client`) |
| `wa_request_stream` | تسمية مجموعة التدفق؛ موجودة في smali (`X/Xdp`، 2.27.2.2)، وليست في أي جدول سلاسل `Libs/*.so` |

DGW ليس عميل وسيط MQTT: `mqtt` هامشي في smali ويظهر فقط كتسميات أنواع تدفق وأسماء أحداث تحليلات (found، يطابق WA_NOISE_TRANSPORT القسم 13). دلتا research archive 2.27.2.2 لـ `libffsingletonmerged.so` (سلاسل found، الأغراض مُستنتجة): اكتسب `JDGWClient.initHybrid` وسيطة أخيرة `HardcodedIpSuppressionChecker` (`shouldSuppressHardcodedIp`)، ومعالجة `DGWDomainDecider` (`resolveDomainDecider`)، و`enableDGWMCLForegroundStateLogging`، و`TigonRequestTimeoutDomain`.

### 4.3 من يستخدم DGW (found / inferred)

| البند | الحالة | المستوى |
|------|-------|------|
| التسجيل من جانب التطبيق | `WaFalcoStreamingRegistration.nativeRegisterStreaming(DGWClient)` هو التسجيل الوحيد الموجود في التطبيق (بث القياس عن بُعد) | found |
| بناء عميل DGW | يُبنى بالنطاق `gateway.facebook.com`، و`DGWFallbackConfig` null (كله مُعطَّل)، وإعداد التخصيص null (الصنف `AbstractC20460pC`، 2.26.41.6، من WA_CENSORSHIP_CIRCUMVENTION القسم 8؛ لم يُعَد حلّ المعرّف في 2.27.2.2) | found (2.26.41.6) |
| سلوك الاحتياط | `DGWFallbackConfig` فيه `isFallbackEnabled`، `fallbackDomain`، `numFailuresForFallback`، `fallbackReasons`، `isHardcodedIpFallbackEnabled`؛ باني Java لا يفعّله أبداً، والافتراضات الأصلية غير معروفة | found / unknown |
| DGW كاحتياط لـ chatd | غير موجود؛ لا شيء يربط DGW باستعادة chatd المحجوب | inferred from absence |
| DGW كدفع فوري لاشتراكات GraphQL وMeta AI وOHAI Private Processing | مقترح في الـ research archive؛ لم يُتتبَّع أي تدفق | inferred (unconfirmed) |

---

## 5. `DGWTigonService` و`libdgw-tigon-service.so` (جديدة في 2.27.2.2)

### 5.1 الحقائق

| الحقيقة | القيمة | المستوى |
|------|-------|------|
| غائبة عن 2.26.49.6 | نعم؛ المستهلك والأعمال كلاهما يشحنها في 2.27.2.2 (Business: smali موجود، المكتبة حسب الـ research archive) | found |
| ELF | aarch64، مجرّد من الرموز، NDK r25c، Android API 23، 45,880 B | found |
| sha256 | `abd6d993df644ebd27eee085899dd335029b7239a5d319e946b8c3f8406be54a` (أُعيد حسابه، يطابق الـ research archive) | found |
| build-id | `b6fc95bfeab91cecb96bf37e1d42df082641e5cd` | found (research archive) |
| NEEDED | `libwhatsappmerged.so`، `libc++_shared.so`، `libfbjni.so`، `libc.so` | found |
| الصادرات (3) | `JNI_OnLoad`، `facebook::tigon::dgw::DGWTigonService::getPreconnectIssuedAt() const` (16 B)، typeinfo لـ `DGWTigonService` | found |
| الدوال الأصلية | لا رموز `Java_*`؛ تُسجَّل عبر fbjni من `JNI_OnLoad` | found |
| محمّل Java | `<clinit>` لـ `DGWTigonService` يحمّل `dgw-tigon-service` ثم `mnscertificateverifier` عبر `X/0CD.A08` (2.27.2.2)؛ `X/0EB` يسرد المكتبة (الفهرس `0x3d`)؛ `assets/native_deps.txt` فيه `dgw-tigon-service 73` | found; list and tag meaning unknown |
| مرتبطة من | `libffsingletonmerged.so` يسردها في NEEDED ويستورد `getPreconnectIssuedAt` (توقيت الاتصال المسبق: `tigon_preconnect_issued`، `_lead_time_ms`) | found |
| smali الوحيد المُشير إليها | `DGWTigonService`، `X/0EB` (2.27.2.2) | found |

### 5.2 دوال Java الأصلية في `DGWTigonService` (found)

| الدالة الأصلية | التوقيع | ملاحظة |
|--------|-----------|------|
| `initHybrid` | `(DGWTigonClientConfig, String)HybridData` | باني fbjni hybrid؛ السلسلة الثانية غير معروفة (user agent أو اسم خدمة مُستنتج) |
| `setProxyHostAndPort` | `(String, int, String)V` | مغلّفات Java: `setSystemProxyHostAndPort` تمرّر `""` كوسيطة ثالثة، و`setInAppProxyHostAndPort` تمرّر قيمة المستدعي |
| `preconnect` | `(String)V` | باني Java يستدعيها مباشرة بعد `initHybrid` |
| `generateBugReport` | `()String` | عنوان التنفيذ غير معروف |

إذا كان `tigonConnectionMigrationEnabled`، ينشئ الباني أيضاً `AndroidMNSConnectivityCallbacks` ويمرّر أحداث الشبكة إلى سجل أصلي (found في smali؛ ذلك الأصلي موجود في مكان آخر).

### 5.3 السلوك الأصلي (inferred)

يقرأ `initHybrid` نحو 40 حقلاً من `DGWTigonClientConfig` عبر معرّفات حقول JNI مخزّنة مؤقتاً، ويملأ `MinimalTigonHttpClientConfig` أصلياً، ويحصل على حلقة أحداث "MNS" مشتركة أو ينشئها (`getOrCreateSharedEventLoop`؛ أسماء الخيوط `dgw_mns_event_loop_thread`، `mns_shared_event_loop_thread`) ويبني `crossapp::tigonhttp::minimal::MinimalTigonHttpClient`. كود HTTP/2 وQUIC (mvfst) وTLS (fizz) ليس في هذه المكتبة؛ يُحلّ من `libwhatsappmerged.so` (يستورد `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`، وبانٍ / هادم / `run` لـ `mns::EventLoop`). لا تحتوي المكتبة على أسماء مضيفين ولا URLs ولا مفاتيح ولا tokens (found، سلاسل).

فك ترجمة Ghidra الجماعي (research archive، 2.27.2.2، أسماء استعادها مؤلف الـ research archive، الأجسام مقروءة جزئياً):

| العنوان | الاسم المستعاد | المستوى |
|---------|---------------|------|
| `00105160` (7,572 B) | `DGWTigonService_initFromConfig` | inferred (المستدعى عليهم والسلاسل؛ ربط الحقل بالبنية لم يُتحقَّق منه) |
| `00107730` (1,484 B) | `makeHybridData_and_threadRunnable` | inferred |
| `001093f4` (444 B) | `getDGWTigonService_native` (يقرأ `mHybridData`، ويرمي NPE عند null) | inferred |
| `001096f4` (144 B) | `JNI_OnLoad_impl` (`facebook::jni::initialize`)؛ جسم lambda التسجيل غير مقروء | found (call), unknown (body) |
| `00109630` (16 B) | `DGWTigonService::getPreconnectIssuedAt` | inferred (يعيد حقل طابع زمني مخزّناً؛ الإزاحة غير معروفة) |
| `001050b0` (116 B) | `_INIT_0`: `getauxval(AT_HWCAP)` و`ro.arch` مقابل `exynos9810` لاختيار مسار الذرّيات | inferred (بالقياس على `libsigmux`) |

### 5.4 حقول `DGWTigonClientConfig` (found، 2.27.2.2، قائمة `.field`؛ رفيق الباني `X/YWa`)

| المجموعة | الحقول |
|-------|--------|
| مفاتيح النقل | `quicEnabled`, `fizzMobileEnabled`, `pqcEnabled`, `certCompressionEnabled`, `enableSecureTcpEarlyData`, `enableQuicEarlyData`, `enableCertificateRevocation` (+ `certificateRevocationListJSON`), `trustSandboxCertificates`, `quicUseMvfstMobileLibrary`, `mvfstPrioritizeExpiredIdleTimeout`, `mvfstUseHandshakeTimeout`, `mvfstUseUDPSocketConnect`, `enableProtocolFallback`, `enableHttpVersionCache`, `preferIPv6ForBothTCPAndQUIC`, `forceHTTP2ForTunnel`, `enableSeparateHTTPClientForTunnel` |
| المهل / الحدود (بالثواني ما لم يوجد `Ms`) | `tcpConnectTimeoutSec`, `secureTcpReadTimeoutSec`, `secureTcpWriteTimeoutSec`, `quicKeepAliveTimeoutSec`, `quicIdleTimeoutSec`, `quicHandshakeTimeoutSec`, `mvfstKeepAliveTimeoutSeconds`, `mvfstMaximumPTOs`, `transactionReceiveTimeoutSec`, `http2PingIntervalSec`, `http2MaxRequestsPerConnection`, `tcpDelayMs`, `mnsRequestStallRecordMs` |
| QoS / الخيوط | `quicEgressDscp`, `quicEgressSoPriority`, `applyQuicEgressQosToTcp`, `evLoopThreadPriority`, `eventLoopPriority`, `useEventLoopPriority`, `highPriorityEvLoopThread`, `useSharedEventLoop` |
| ترحيل الاتصال | `tigonConnectionMigrationEnabled`, `…AllowPortMigration`, `…AllowNetworkMigration`, `…NumPtosForDegrading`, `…NumPtosForBlackhole`, `…ReportToOS` |
| دورة حياة الاتصال | `closeConnectionThrottlingWindowMs`, `closeWhenNoRequests`, `tigonCloseConnectionThrottleMs`, `tigonCloseWhenNoRequests`, `enableTigonPreconnect` |
| DNS | `dnsCacheDir`, `dnsRefreshHosts`, `dnsRefreshIntervalSeconds`, `dnsUseMultinetworkResolver`, `useSharedDnsResolver` |
| القياس عن بُعد / التنقيح | `enableTelemetryEvents`, `enableMnsInfoLogs`, `enableMnsConnectionQpl`, `enableQlog`, `maxQlogLines`, `bugReportMaxLastTelemetryEvents` |
| متفرقات | `quicKnobs`, `useDiskCacheV2`, `useDiskCacheV2EventLoopExecutor`, `userAgent` |

التداخل مع `TigonHttpClientConfig` (القسم 3: `Quic` و`Tls` و`Tcp` و`Dns` و`DiskCache` و`Telemetry`) يُظهر أن `DGWTigonService` عميل Tigon ثانٍ موجّه لـ DGW بنفس عائلات المفاتيح. حقول `*ForTunnel` تربطه بوسوم نفق DGW (القسم 4.2) بالاسم فقط (inferred).

أي مكوّنات Java تبني `DGWTigonService`، وبأي قيم، وهل يحمل أي حركة دردشة WhatsApp: `unknown`.

---

## 6. أين يحمل Tigon الحركة

الصفوف المعلَّمة found فقط خلفها مسار كود. كل ما عداها دور مُستنتج من أسماء الأصناف والإعداد.

### 6.1 خريطة الحركة

| الحركة | المسار | المستوى |
|---------|-------|------|
| GraphQL عبر Pando | `PandoTigonService` يشغّل تنفيذات Pando فوق Tigon | found (class); per-query routing inferred |
| GraphQL فوق chatd | `WAChatdGraphQLClient` + `WATigonMexdServiceHolder` (خدمة Tigon تسندها عميل chatd)، مسار w:mex | names found; routing inferred (انظر WA_NOISE_TRANSPORT القسم 13) |
| تنزيل الوسائط | تنفيذ تنزيل قائم على Tigon (`C43481Ixw` في 2.26.41.6 WA_MEDIA_UPLOAD؛ معرّفات خصائص Tigon **37982**، **38437** تضبط مهلة الطلب) | found (2.26.41.6); id not re-resolved |
| رفع الوسائط | `HttpsFormPost` صنف منفصل؛ أسماء soloader `libfftigonuploadimpl_so`، `libfftigonuploadconfiguration_androiddefault_so` (smali / `MergedSoMapping` و`X/0CD` فقط، وفي أي جدول سلاسل `Libs/*.so` لا) | found (names); the use is inferred |
| TEE / OHTTP | `TeeTigonHttpClient`، `TigonHttpClientConfig$Ohai`، enum المرحّل (القسم 8) | found |
| قناة VM لبوابة Noise | `/v1/noise` فوق Tigon مع إثبات (القسم 7) | found (strings); purpose inferred |
| تدفقات فورية | تدفقات طلبات DGW فوق Tigon (القسم 4) | found (names); users inferred |
| stanzas الدردشة (رسائل E2E، إيصالات، حضور) | **chatd** (Noise XX في Java عبر TCP خام)، وليس Tigon | found; انظر WA_NOISE_TRANSPORT |

### 6.2 العلاقة بـ chatd

Tigon / DGW نقل منفصل عن اتصال chatd Noise: حزمة Java مختلفة، وكود مصافحة مختلف، وناقل مختلف. الفصل ليس مطلقاً (القسم 7: توجد قناة Noise داخل Tigon، و`WATigonMexdServiceHolder` يجسّر chatd GraphQL إلى خدمة Tigon). لا WA_NOISE_TRANSPORT ولا الـ research archive يرسم خريطة التوجيه لكل ميزة بشكل شامل: `inferred`.

### 6.3 معالجة البروكسي وبروكسي النظام (found، المعرّفات من 2.26.41.6)

| البند | التفصيل |
|------|--------|
| `TigonHttpClientBase.setSystemProxyHostAndPort` | Tigon يقرأ `http.proxyHost` / `https.proxyHost` بنفسه، مع مفتاح احتياط مباشر (`isSystemProxyDirectFallbackEnabled`)؛ مستقل عن خدمة البروكسي داخل التطبيق |
| بروكسي داخل التطبيق | `WATigonProxyObserver` (`C12790bk`، 2.26.41.6) يستدعي `setInAppProxyHostAndPort`؛ يُتخطّى عند تفعيل الأعلام **26734** / **26735** (Tigon) أو **19905** / **19906** (بروكسي WA)، أو وجود بروكسي مستخدم، أو ضبط بروكسي نظام، أو نجاح الفحص مسبقاً |
| Psiphon / بروكسي المستخدم | مسارات Tigon مُعطَّلة ما دام يوجد بروكسي مستخدم؛ التفاصيل في WA_CENSORSHIP_CIRCUMVENTION الأقسام 4.6 و8 |
| Tigon ليس ناقل chatd | خدمة البروكسي تغذّي Tigon وعملاء HTTP؛ chatd يستخدم تسلسله الخاص |

معرّفات الأعلام من 2.26.41.6؛ لم يُعَد حلّها في 2.27.2.2 (هل تغيّرت `unknown`).

---

## 7. قناة Tigon Noise (`com/crossapp/tigonhttp/noise`)

توجد حزمة Noise ثانية داخل Tigon (أصلية، سلاسل وأسماء أصناف). Noise الكامل لـ chatd في WA_NOISE_TRANSPORT؛ واستخدام القناة لـ VM / الوكيل في WA_HATCH_MUSE. يسرد هذا القسم السطح الخاص بجانب Tigon فقط.

### 7.1 الأصناف (found، 2.27.2.2)

| الحزمة | الأصناف |
|---------|---------|
| `smali_classes13/…/noise/` | `TigonHttpClientWithNoise` (+ `…ServiceHolder`)، `TigonHttpClientNoiseContextJni` (`createNoiseContextNative(TigonServiceHolder, TigonNoiseContextConfig)`)، `TigonNoiseContextConfig`، `TigonNoiseGatewayTransportPolicy` |
| `smali_classes16/…/noise/` | `NoiseChannelManagerHolder`، `NoiseConnectionDemandListener`، `NoiseConnectionDemandRejectionReason`، `NoiseHandshakeOutcome`، `NoisePrivateAuthConfig`، `NoisePrivateAuthMode`، `TigonNoiseAttestationVerifier`، `TigonNoiseChipAuthorization`، `TigonNoiseChipPolicy`، `TigonNoiseConnectionIntent` (+ `$Verified`، `$VerifiedKind`)، `TigonNoiseContext`، `TigonNoiseGatewayCarrier`، `TigonNoiseGatewayListener`، `TigonNoiseGatewayStartOptions`، `TigonNoiseGatewayTransport`، `TigonNoiseSnpAttestationVerifierFactory` (+ `$OwnerAuthenticatedCvmIntent`، `$TransparencyPolicy`) |

### 7.2 enum والإعداد (found)

| البند | القيم / الحقول |
|------|-----------------|
| `NoisePrivateAuthMode` | `MIGRATION`، `REQUIRED` |
| `NoiseHandshakeOutcome` | `LEGACY_PEER_VERIFIED`، `PRIVATE_AUTH_PEER_VERIFIED`، `ENROLLMENT_REQUIRED`، `KEY_REQUIRED`، `VERIFICATION_FAILED` |
| `TigonNoiseConnectionIntent.VerifiedKind` | `ANY_START`، `CONFIDENTIAL_DISCOVERY`، `CONFIDENTIAL_VM`، `STANDARD_VM` |
| `TigonNoiseGatewayTransportPolicy` | `EXTENDED_CONNECT`، `HTTP1_UPGRADE` (يطابق `TigonHttpClientConfig.http3EnableExtendedConnect`) |
| `TigonNoiseContextConfig` | `connectTimeoutMs`، `noiseHandshakeTimeoutMs`، `upgradeTimeoutMs`، `pingIntervalMs`، `maxMessageBytes`، `subprotocols`، `transportPolicy`، `transportPolicyNativeCode`، `includeSafeFailureDiagnostics` |
| `TigonHttpClientConfig.enableNoiseGate` | منطقي في المستوى الأعلى، بوابة للعميل الواعي بـ Noise |
| دوال `NoiseChannelManagerHolder` الأصلية | `createNative`، `connectionKeyFromUrlNative`، `registerConnectionDemandListenerNative`، `unregisterConnectionDemandListenerNative`، `rejectConnectionDemandNative`، `setHttpEnabledNative`، `setPriorityEnabledNative`، `setEgressPriorityEnabledNative` |
| دوال `TigonNoiseGatewayCarrier` الأصلية | `initHybrid(TigonNoiseContext, TigonNoiseGatewayTransport)`، `startNative` (نقطة النهاية، قوائم، بايتات المفتاح، مدقّق الإثبات)، `sendWebsocketFrameNative`، `stopNative`، `cancelHandshakeNative` |

### 7.3 الجانب الأصلي (سلاسل ورموز found)

| أين | الدليل |
|-------|----------|
| `libwhatsappmerged.so` | `facebook::tigon::noise::TigonMNSNoiseCarrierAdapter`، `TigonMNSNoiseSupport`، `crossapp::tigonhttp::noise::JTigonNoiseContext`، `TigonMNSWebSocketFactory` |
| مدقّق SEV-SNP (research archive، 2.26.49.6 إلى 2.27.2.2) | مسار Rust `TigonNoise/rust/sev_verifier` استُبدل بـ C++ `NoiseSevSnpAttestationVerifierCpp` مع `MbedtlsAttestationCrypto` (`TigonNoise/core/mbedtls`) و`makeSevOwnerAuthenticatedIntent` / `SevOwnerPolicy` (الأسماء found؛ التفسير inferred) |
| توقيع JNI | `startNative` لبوابة Tigon Noise اكتسب معاملات `Integer` و`Boolean` وأربعة `Integer` قبل المدقّق؛ المعنى unknown |
| `libffsingletonmerged.so` | لا سلاسل Noise (research archive 2.27.2.2) |

العلاقة بين حزمة Noise هذه ومصافحة chatd (كود مشترك، النمط، التأطير) `unknown`؛ WA_NOISE_TRANSPORT القسم 16 ينص على عدم الخلط بينهما.

---

## 8. إعداد مرحّل OHTTP (found، 2.27.2.2)

| البند | القيمة | المستوى |
|------|-------|------|
| `TigonHttpClientConfig$Ohai` | الحقول في القسم 3؛ تُملأ في باني إعداد (`X/0ql` في 2.27.2.2، `X/0jQ` في 2.26.49.6 حسب الـ research archive؛ كلاهما مُعتَّم) | found |
| enum المرحّل `X/G81` (2.27.2.2) | `FASTLY` = `https://meta-ohttp-relay-prod.fastly-edge.com/`؛ `FASTLY_CHUNKED` = `https://meta-ohttp-relay-prod.fastly-edge.com/chunked/`؛ `CLOUDFLARE` = `https://meta.privacy-gateway.cloudflare.com/relay` | found |
| مستخدمو enum | `TeeTigonHttpClient`، `TeePublicKeysRepository$fetchNewConfigs$2` | found |
| إدخال Cloudflare جديد مقابل 2.26.49.6 | `unknown` (لا شجرة 49.6 للمقارنة) | unknown |
| هل تحمل تدفقات DGW أو Tigon OHAI Private Processing | نصف Tigon (الإعداد + نقاط نهاية المرحّل) found؛ تدخّل DGW `inferred`، غير مؤكد | found / inferred |

تشفير OHAI نفسه (`libohai.so`) في WA_NATIVE_LIBS؛ هذه النقاط ثوابت إعداد، وليست دليلاً على حركة مرصودة.

---

## 9. `libtigon-ue-reporter.so`

مُبلّغ JNI يمرّر "الأحداث غير المتوقعة" في Tigon (شذوذات طبقة الشبكة) إلى قياس Java عن بُعد. ليس منطق بروتوكول WhatsApp: لا سلاسل ولا استيرادات تشفير أو بروتوكول (found).

| الحقيقة | 2.26.49.6 | 2.27.2.2 | المستوى |
|------|-----------|----------|------|
| الحجم | 16,592 B | 16,776 B (أُعيد الفحص) | found |
| بادئة sha256 | `3a0536d413056e39` | `f52af4242ca6cfce` (أُعيد حسابها) | found |
| build-id | `00f46fbcd360ff4bc46612352c3a740c32877e0b` | `10635a3e9b9e9c5dd86afa35c4b52da479868b41` | found (research archive) |
| الصادرات | `JNI_OnLoad` | `JNI_OnLoad` | found |
| NEEDED | `libwhatsappmerged.so`، `libc++_shared.so`، `libfbjni.so`، `libc.so` | مطابقة | found |
| مجموعة الرموز المستوردة | md5 `164443bb…` | md5 مطابق | found |
| `.text` / `.plt` | `0xdcc` / `0x230` | `0xcf8` / `0x338` | found |
| الدوال (Ghidra) | 111 | 99 (96 مطابقة، 1 أُعيد تسميتها، 2 مضافة، 14 محذوفة) | found; matching fingerprint-based |

واجهة Java: `com/facebook/tigon/unexpectedeventreporter/TigonUnexpectedEventReporter` (+ `$Builder`)؛ الدالة الأصلية `facebook::tigon::JTigonUnexpectedEventReporter::report(int code, const string& msg, const map<string,string>& metadata)` تستدعي `getEventBuilder` ثم `annotate` لكل مدخل بيانات وصفية؛ `initializeTigonUnexpectedEventReporter(shared_ptr<TigonUnexpectedEventReporter>)` يركّب المُبلّغ (مستورد من `libwhatsappmerged.so`). `System.loadLibrary("tigon-ue-reporter")` موجود في صنف Java (smali_classes13)؛ و`X/0EB` يُشير إليه أيضاً.

الحكم مقابل 2.26.49.6: إعادة بناء فقط. الكود المضاف مساعد fetch-add ذرّي (LSE `LDADD` مقابل LL/SC) في مسار عدّ مراجع `shared_ptr` وقفّاز PLT؛ جسم `report` ذو 712 B أُعيد تقسيمه بالاستخراج. لا سلاسل جديدة ذات شأن (inferred، research archive). هل يسلك `report` سلوكاً مطابقاً بت ببت: unknown.

---

## 10. المكوّنات الأصلية

| المكتبة | الحجم (2.27.2.2) | دور Tigon | التغيير مقابل 2.26.49.6 | المستوى |
|---------|-----------------|------------|---------------------|------|
| `libwhatsappmerged.so` | 7,645,488 B | نواة Tigon HTTP (`crossapp::tigonhttp::*`)، خدمة MNS، HTTP/2، HTTP/3 (`MNS/mvfst-mobile`، `MNS/ngtcp2`، `h3-alias-02`)، fizz TLS (صادرات `fizzy_*`)، محوّل ناقل Noise | +8 صادرات `_Z`: `TigonHttpClientBase::{preconnect, setProxyHostAndPort, setProxyClientIPAddress}`، `getOrCreateSharedEventLoop`، باني `MinimalTigonHttpClient`، وغيرها (research archive) | found |
| `libffsingletonmerged.so` | 2,419,144 B | `TigonServiceHolder`، واجهة `TigonRequest`، عميل DGW، `QlogCollector`، قياس falco / onefabric؛ NEEDED يشمل الآن `libdgw-tigon-service.so` | تغيير طفيف، +39,904 B | found |
| `libdgw-tigon-service.so` | 45,880 B | غراء خدمة DGW Tigon (القسم 5) | جديدة | found |
| `libtigon-ue-reporter.so` | 16,776 B | قياس الأحداث غير المتوقعة عن بُعد (القسم 9) | إعادة بناء فقط | found |
| `mnscertificateverifier` | لم تُفحص | تُحمَّل بجانب `dgw-tigon-service` في `DGWTigonService.<clinit>`؛ هل يستدعيها كود أصلي غير معروف | unknown | found (load), unknown (use) |

مدخلات الفهرس لنفس المكتبات (الهاشات، تغطية فك الترجمة، التنزيلات) في WA_NATIVE_LIBS.

### 10.1 عدّادات البصمة (found، تعتمد على المقياس)

| العدد (smali، أسطر حساسة لحالة الأحرف) | 2.26.36.1 | 2.27.2.2 |
|-------------------------------------|-----------|----------|
| `tigon` | ~3,982 | 5,167 |
| `Tigon` | ~3,245 | 4,653 |
| `distribgw` | ~630 | 613 |
| `DGW` | ~630 | 1,238 |
| `chatd` | ~155 | 225 |

عدد مرات الورود (وليس الأسطر): `tigon` 6,404 (2.26.49.6) إلى 7,700 (2.27.2.2)؛ `distribgw` (غير حساس للحالة) 748 إلى 787؛ `chatd` 195 إلى 229. يشير الـ research archive إلى أن المقياس (أسطر مقابل مرات ورود، التعامل مع الحالة) مختلف بين المرور، لذا الاتجاه فقط (بصمة Tigon أكبر) ذو معنى.

---

## 11. تاريخ إصدارات هذا السطح

| الإصدار | التغيير | المستوى |
|---------|--------|------|
| 2.26.36.1 | وُثّق جرد Tigon / DGW أول مرة من `libffsingletonmerged.so` وsmali | found |
| 2.26.49.6 | وُجد `com/crossapp/tigonhttp/noise` (Tigon فوق Noise)؛ وُجد `TigonHttpClientConfig$Ohai`، يملؤه `X/0jQ` بنقاط نهاية مرحّل Fastly؛ ظهرت أصناف مصنع النقل Rust وإعدادات إعادة المحاولة / التجاوز لمجموعة تدفق DGW | found |
| 2.27.2.2 | `DGWTigonService` + `libdgw-tigon-service.so` جديدان؛ ظهرت حزمتا `AndroidMNSConnectivityCallbacks` / `unexpectedeventreporter`؛ إدخال مرحّل Cloudflare موجود؛ مدقّق SEV-SNP انتقل من سلاسل مسار Rust إلى أسماء C++؛ اكتسب `JDGWClient.initHybrid` المعامل `HardcodedIpSuppressionChecker`؛ وسم `DGW_TUNNEL_MUSE` | found |

---

## 12. فروق أساسية

| لا تخلط بين | التفصيل |
|----------------|--------|
| Tigon مقابل chatd | Tigon عميل HTTP/تدفق من Meta؛ chatd اتصال Noise XX في Java خاص بـ WhatsApp للـ stanzas |
| قناة Tigon Noise مقابل chatd Noise | حزم مختلفة (أصلية، ناقل WebSocket، إثبات) مقابل Java، TCP خام؛ تطابق اسم النمط لا يعني شيئاً |
| `DGWTigonService` مقابل `DGWClient` | الأول حامل خدمة Tigon HTTP/QUIC (Java + `libdgw-tigon-service.so`)؛ الثاني عميل تدفق DistribGW في `libffsingletonmerged.so` |
| `libdgw-tigon-service.so` مقابل حزمة HTTP | المكتبة غراء فقط؛ الحزمة نفسها في `libwhatsappmerged.so` |
| `enable_http3` مقابل `quicEnabled` | `enable_http3` في `libffsingletonmerged.so` فقط؛ `quicEnabled` / `quicKnobs` في مكتبة DGW وإعدادها Java |
| تسمية تدفق DGW `XPLAT_RS_MQTT` مقابل عميل MQTT | تسمية فقط؛ لا يوجد عميل MQTT في الـ APK |
| `WATokenResolver` | متداخل في `WATigonAsyncAuthServiceHolder`، وليس صنفاً في المستوى الأعلى |
| أسماء `fftigonuploadimpl` | أسماء soloader / smali، وليست سلاسل أصلية |
| وجود الإعداد مقابل استخدامه | كل علم في القسمين 3 و5.4 اسم حقل؛ لم تُرصد قيمة ولا تفعيل |

---

## 13. الصورة الكاملة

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

تُظهر الصناديق علاقات الأصناف والرموز (found). تُظهر الأسهم اتجاه البيانات الذي تدل عليه الأسماء؛ لم تُرصد أي حركة.

---

## 14. ملاحظات / حدود

تحليل ثابت فقط (قوائم أصناف وحقول smali، ورموز ELF، و`strings -a`، وأدلة الـ research archive). لا شيء `tested`؛ لم تُلتقط أو تُعترض أي حركة.

أُعيد الفحص لهذا التقرير مقابل شجرة المستهلك 2.27.2.2: قوائم أصناف Tigon وnoise وdgw وpando، وكل قوائم حقول أقسام `TigonHttpClientConfig`، وقائمة حقول `DGWTigonClientConfig`، وثوابت المرحّل `X/G81`، وحجم / sha256 / NEEDED / الرموز الرئيسية لـ `libdgw-tigon-service.so` و`libtigon-ue-reporter.so`، ومقتطفات سلاسل في `libffsingletonmerged.so` و`libwhatsappmerged.so`. كل ما عداه (أعداد الإصابات، أسماء دوال Ghidra، مقارنات 49.6، معرّفات أعلام وأصناف 2.26.41.6) مأخوذ من الـ research archive ويحتفظ بوسم إصداره الخاص.

| # | مجهول / غير متحقَّق منه | المستوى |
|---|------------------------|------|
| 1 | بروتوكول السلك للحركة الفعلية: HTTP/2 مقابل HTTP/3-QUIC (خيارات إعداد فقط) | unknown |
| 2 | تأطير تدفق DGW وترميز MQTT-فوق-تدفق-الطلبات | unknown |
| 3 | التوجيه لكل ميزة بين chatd وTigon وDGW | inferred |
| 4 | هل يحمل DGW تدفقات OHAI Private Processing أو اشتراكات GraphQL أو Meta AI | inferred |
| 5 | أي مكوّنات Java تبني `DGWTigonService` وبأي قيم إعداد | unknown |
| 6 | هل QUIC أو PQC أو fizz mobile أو ترحيل الاتصال مُفعَّلة في الإنتاج (يحرّكها الخادم) | unknown |
| 7 | أسماء مضيفي الحافة ونقاط النهاية التي يستخدمها Tigon وDGW (المعروف فقط `gateway.facebook.com` وعناوين المرحّل) | unknown |
| 8 | جسم lambda تسجيل fbjni و`generateBugReport` في `libdgw-tigon-service.so`؛ معنى السلسلة الثانية في `initHybrid` وحقل `getPreconnectIssuedAt` | unknown |
| 9 | معنى وسم `assets/native_deps.txt` القيمة `73` وقائمة مكتبات `X/0EB` | unknown |
| 10 | هل يُستدعى `mnscertificateverifier` من `libdgw-tigon-service.so` | unknown |
| 11 | هل تشارك قناة Tigon Noise الكود مع مصافحة chatd؛ معنى مفاتيح `startNative` الجديدة | unknown |
| 12 | هل إدخال مرحّل Cloudflare OHTTP و`AndroidMNSConnectivityCallbacks` جديدان مقابل 2.26.49.6 (لا شجرة 49.6 للمقارنة) | unknown |
| 13 | هل `report` في `libtigon-ue-reporter.so` مطابق بت ببت لـ 2.26.49.6 | unknown |
| 14 | Business 2.27.2.2: وجود `libdgw-tigon-service.so` من حقائق الـ research archive، دون إعادة سرد هنا | not re-verified |
| 15 | المعرّفات المُعتَّمة (`AbstractC20460pC`، `C12790bk`، `C43481Ixw`) ومعرّفات الأعلام (**26734**، **26735**، **19905**، **19906**، **37982**، **38437**) من 2.26.41.6؛ لم يُعَد حلّها في 2.27.2.2 | not re-verified |
| 16 | `X/0jQ` (49.6) مقابل `X/0ql` (2.27.2.2) كباني إعداد `Ohai`: كلاهما من الـ research archive، لم يُعَد فتحهما | not re-verified |
| 17 | أغراض `DGW_TUNNEL_MUSE` و`XPLAT_RS_STARGATE` (الأسماء فقط) | inferred |
| 18 | قابلية مقارنة مقياس أعداد الإصابات بين مرورات الـ research archive | inferred |
