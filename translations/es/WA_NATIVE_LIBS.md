<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp Referencia de Bibliotecas Nativas — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Cada biblioteca nativa `.so` que WhatsApp Android distribuye, su rol determinado por ingeniería inversa, el veredicto de cambio de 2.27.2.2 frente a 2.26.49.6 por biblioteca, la cobertura de descompilación y el código fuente reconstruido descargable — generado a partir del catálogo `native-libs/` del repositorio research archive

---

## 1. Resumen

WhatsApp Android 2.27.2.2 distribuye **89 bibliotecas nativas** (descomprimidas del `libs.so` del `superpack` de la build consumer), una por cada `lib<name>.so` listada abajo. Frente a 2.26.49.6 (84 bibliotecas): **63 cambiadas, 20 idénticas byte a byte, 6 nuevas, 1 eliminada** (`found`, comparación sha256 de `native-libs/research/2.27.2.2/facts.json`). Fuente: `WA-APK-BETA/2.27.2.2/Libs/` (extracción del superpack). **Ningún binario `.so` original está incluido en este repositorio ni se distribuye aquí** — son artefactos propietarios y compilados de Meta, y están en el gitignore del research archive. Lo que sí es descargable por biblioteca (vía la columna **Descarga**) es material propio de este proyecto: el análisis escrito (`info.md`: exports/imports/strings del ELF, propósito inferido, notas de Deep-RE donde se hizo, la sección `2.27.2.2 delta`), los volcados de strings, los índices de funciones de Ghidra por versión (`research/<version>/functions.tsv.gz`) y — donde la pasada de descompilación alcanzó esa biblioteca — fuente C reconstruido/reescrito y datos de investigación crudos de Ghidra.

Los datos ELF (tamaño, exports, NEEDED, sha256, build-id) son `found` (leídos directamente del binario con `nm`/`readelf`/`strings`). El propósito/rol es `inferred` a partir del nombre, dependencias, exports y strings salvo que una biblioteca tenga un informe Deep-RE completo (bibliotecas de cripto/seguridad: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, el puente JNI de ACS, `libtransparency.so`, `libohai.so`). Los veredictos de cambio de 2.27.2.2 provienen de las secciones `2.27.2.2 delta` por biblioteca del research archive: los diffs de ELF/`nm`/`strings` son `found`; el emparejamiento a nivel de función se basa en huellas (tamaño + callees + strings), por lo que los conteos de añadidas/eliminadas sobrestiman el cambio real y el veredicto es `inferred` salvo que se indique lo contrario. Nada aquí es `tested` en runtime; todo el análisis es estático.

| Columna | Significado |
|---|---|
| Tamaño | Tamaño del `.so` compilado en bytes en 2.27.2.2 (ELF, `found`) |
| Exports | Cantidad de símbolos dinámicos definidos en 2.27.2.2 (`found`, `facts.json`) |
| Procedencia | Open-source upstream vs. personalizado de WhatsApp/Meta, donde se determinó (clasificación del research archive) |
| Cobertura (2.26.49.6) | % de las funciones de Ghidra de esta biblioteca cubiertas por fuente restaurado o por el índice determinista de funciones triviales, **para la build 2.26.49.6** (ver sección 4). El fuente restaurado no se portó a 2.27.2.2 |
| Propósito | Rol en una línea, `found` a partir de una sección Deep-RE o `inferred` a partir de nombre/exports/strings |
| 2.27.2.2 | Veredicto de cambio frente a 2.26.49.6 con delta de tamaño: `idéntica` (mismo sha256), `solo recompilación`, `cambio menor`, `cambio sustancial` o `nueva` |
| Descarga | `.zip` del propio informe de este proyecto + índices de funciones + fuente reconstruido para esa biblioteca (no el binario original) |

---

## 2. Bibliotecas

| Biblioteca | Tamaño | Exports | Procedencia | Cobertura (2.26.49.6) | Propósito | 2.27.2.2 | Descarga |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **Modificado por Meta** — extensión AV1 de ExoPlayer/HeroPlayer alrededor de dav1d (`inferred`). No descompilado en profundidad | 100% (886/886) | Extensión de decodificación AV1 por software de ExoPlayer/HeroPlayer sobre libdav1d (GLES + presentador ASurfaceControl) | solo recompilación (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **Open-source upstream** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). No requiere RE | 100% (1,773/1,773) | Codificador AV1 SVT-AV1 v4.3.1 (upstream; sin exports JNI, usado vía los natives SvtAv1Jni de libwhatsapp) | cambio menor (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **Open-source upstream** — AndroidX (OSS). No requiere RE | 100% (14/14) | JNI del iterador de Path de AndroidX (segmentos de Path, cónica a cuadrática) para Android < API 34 | idéntica | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (9,166/9,166) | Paquete AR fusionado por SoLoader de Meta (Hermes, IGL, Oboe, libogg, grafo de audio fba_manager) | cambio menor (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 42% (2,253/5,302) | Paquete AR fusionado de código de terceros/infra (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | cambio menor (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 16% (968/5,898) | Paquete de efectos AR / ARD / segmentación de Meta | cambio menor (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 20% (6,556/33,270) | Paquete del motor AR Spark/Arfx de Meta | cambio sustancial (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **Framework/infra de Meta identificado** (Facebook cameracore/onecamera/IGL), no es lógica de protocolo de WhatsApp. Sin cripto. Prioridad de deep-RE menor | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | Pila fusionada de filtros IGLU / pipeline de medios OneCamera (grafos de filtros GPU, IGLU Script, enlace de contexto GL) | nueva | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **Framework/infra de Meta identificado** (no es lógica de protocolo de WhatsApp). Prioridad de deep-RE menor | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | Fragmento del motor Meta Spark AR ("arfx") (solo exports C++, sin JNI_OnLoad) | nueva | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Open-source upstream** — SDK ARCore de Google. No requiere RE | 100% (373/373) | API C del SDK ARCore de Google | idéntica | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **Código de enlace JNI de Meta/WhatsApp** sobre libavif upstream (embebida estáticamente). Sin cripto | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | JNI de decodificación/codificación de imágenes fijas AVIF (embebe libavif; decodifica vía libdav1d, codifica vía libSvtAv1Enc) | nueva | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (43/43) | JNI de consulta GPU de Bloks (`inferred` por el nombre; solo JNI_OnLoad) | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **Open-source upstream** — LLVM libc++. No requiere RE | 100% (1,234/1,234) | Runtime C++ compartido LLVM libc++ | solo recompilación (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **Propietario de Meta** — código de enlace del motor de smart-trim CVAT (`inferred`). No es lógica de protocolo de WhatsApp | 100% (949/949) | Recorte inteligente de video por fotogramas en el dispositivo (híbrido fbjni + shim de ExecuTorch; `inferred`) | cambio menor (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (156/156) | Proveedor Curve25519 independiente (API curve25519 de libsignal) | idéntica | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **Open-source upstream** — dav1d (VideoLAN AV1). No requiere RE | 100% (948/948) | dav1d — decodificador de video AV1 (VideoLAN) | cambio menor (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **Framework de Meta identificado** — código de enlace del servicio HTTP/QUIC Tigon MNS. No es lógica de protocolo de WhatsApp | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | Código de enlace JNI que construye el servicio de red HTTP/QUIC Tigon MNS de Meta ("DGW") a partir de una config Java | nueva | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **Propietario de WhatsApp/Meta** — infra de crash/ANR de WhatsApp. Re-derivado de la descompilación (49.6) | 100% (787/787) | JNI de la infra de crash/ANR de WhatsApp (AbortHooks, detector de ANR por SIGQUIT, Apollo, fixes de Fixie) | cambio menor (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **Open-source upstream** — PyTorch ExecuTorch (OSS). No requiere RE | 100% (10,022/10,022) | Runtime de ML en el dispositivo PyTorch ExecuTorch (usado por pyspeech, xplat_psi, transcription, smart-trim) | cambio menor (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **Open-source upstream** — base de fbjni (OSS de Meta). No requiere RE | 100% (93/93) | Base fbjni de Meta / soporte de runtime C++ | solo recompilación (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **Open-source upstream** — libyuv (OSS). No requiere RE | 100% (47/47) | JNI de libyuv (helper de imagen/formato de píxel) | idéntica | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **Open-source upstream** — SQLite 3.54.1 (recompilación `fb_sqlite_<ver>` de Meta). No requiere RE | 100% (2,694/2,694) | SQLite 3.54.1 (recompilación fb_sqlite de Meta); sucesora de libfb_sqlite_3530200 (3.53.2) | idéntica | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (16/16) | Puente JNI de Meta ACS (Anonymous Credential Service) que expone la API VOPRF | idéntica | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **Open-source upstream** — fbjni (OSS de Meta). No requiere RE | 100% (213/213) | fbjni de Meta (capa auxiliar C++/JNI) | cambio menor (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **Open-source upstream** — fbjni (OSS de Meta). No requiere RE | 100% (45/45) | Soporte Kotlin de fbjni de Meta | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **Open-source upstream** — OSS de Meta. No requiere RE | 100% (8/8) | Soporte de runtime de Meta fbjni / C++ | idéntica | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **Open-source upstream** — OSS de Meta. No requiere RE | 100% (29/29) | Soporte de runtime de Meta fbjni / C++ | solo recompilación (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **Open-source upstream** — unwindstack (AOSP). No requiere RE | 100% (1,176/1,176) | Desenrollado de pila (stack unwinding) nativo (unwindstack de AOSP) | solo recompilación (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **Framework de Meta identificado** — singletons fusionados incl. el transporte de red Tigon. Documentado en info.md | 100% (8,278/8,278) | Singletons fusionados de Meta: transporte de red Tigon, telemetría falco/onefabric, enlace SQLite | cambio menor (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **Open-source upstream** — Yoga/flexbox (OSS). No requiere RE | 100% (107/107) | Motor de layout Yoga/flexbox | idéntica | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (17/17) | Helpers de android_aware_dlopen (`inferred` por los exports) | solo recompilación (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (13/13) | Biblioteca de soporte sin exports, NEEDED por libwhatsapp/librust/libmlock; rol `inferred` solo del nombre | idéntica | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **Open-source upstream** — GGML (OSS). No requiere RE | 100% (9/9) | Operaciones de tensores GGML (kernels de ML en el dispositivo) | idéntica | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **Open-source upstream** — GGML (OSS). No requiere RE | 100% (9/9) | Operaciones de tensores GGML (kernels de ML en el dispositivo) | idéntica | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **Open-source upstream** — giflib. No requiere RE | 100% (114/114) | JNI de giflib (decodificación GIF) | solo recompilación (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **Open-source upstream** — Google glog. No requiere RE | 100% (110/110) | Logging Google glog | solo recompilación (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 16% (649/3,935) | Host de servicios del motor AR de Meta (ajuste de expresiones, modelo/config; solo JNI_OnLoad) | cambio menor (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (25/25) | Utilidad de serialización de graph-store de Meta (`inferred` por el nombre) | idéntica | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (32/32) | Utilidad de grafos de Meta (clases EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken) | solo recompilación (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (45/45) | Helper relacionado con Hidden-API (`inferred` por el nombre; solo JNI_OnLoad) | solo recompilación (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (488/488) | Lacrima — errores/telemetría del lado cliente de Meta | solo recompilación (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **Framework/infra de Meta identificado** — bloqueo de páginas (dextricks) para rendimiento de arranque. Sin cripto | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | Helper de mlock/readahead para el bloqueo de páginas dextricks de mapeos dex/odex/oat (rendimiento de arranque) | nueva | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (2,959/2,959) | Cliente Meta MobileConfig (AB props / config dirigida por servidor) | cambio menor (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **Propietario de WhatsApp/Meta** (trivial). Analizado por ingeniería inversa (ver info.md) | 100% (34/34) | Box-blur iterativo sobre un Bitmap de Android (JNI) | solo recompilación (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **Propietario de WhatsApp/Meta** — utilidades de bajo nivel de archivo/socket. Analizado por ingeniería inversa (ver info.md) | 100% (27/27) | Pequeño JNI de utilidades de archivo/socket de WhatsApp | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) sobre HPKE (RFC 9180) con verificación de atestación SEV-SNP (Private Processing) | cambio menor (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **Open-source upstream** — codec Opus. No requiere RE | 100% (460/460) | Opus con el modo de bajo bitrate "mlow" (audio de llamadas) | cambio menor (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (81/81) | JNI de valores por defecto del runtime del cliente GraphQL Pando | cambio menor (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **Open-source upstream** — Profilo (OSS de Meta). No requiere RE | 100% (265/265) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | cambio menor (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (160/160) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (91/91) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (35/35) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (60/60) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (20/20) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | idéntica | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (58/58) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | cambio menor (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (29/29) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (388/388) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | cambio menor (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (113/113) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **Open-source upstream** — Profilo (OSS). No requiere RE | 100% (31/31) | Trazado/perfilado de rendimiento en el dispositivo Profilo de Meta | solo recompilación (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **Propietario de WhatsApp/Meta** — wrapper JNI para el índice semántico de mensajes en el dispositivo. Analizado por ingeniería inversa (ver info.md) | 100% (280/280) | Front-end JNI del índice semántico de mensajes en el dispositivo (libxplat_psi) | solo recompilación (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **Propietario de Meta** — runtime de ML de voz en el dispositivo. Analizado por ingeniería inversa (ver info.md) | 100% (1,630/1,630) | Runtime de modelos de voz en el dispositivo (Meta xplat/langtech/pyspeech, ExecuTorch) | cambio menor (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (16/16) | Shim de rutas de runtime QNN de Qualcomm (aceleración de NN en el dispositivo) | idéntica | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (1,075/1,075) | Biblioteca de trazado de rendimiento QuickPerformanceLogger (QPL) de Meta | cambio menor (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **Propietario de Meta** — parcheador de verificación DEX de ART (DexTricks). Analizado por ingeniería inversa (ver info.md) | 100% (9/9) | Parcheador de verificación DEX de ART (DexTricks "RunTime Verification InPainter") | idéntica | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **Propietario de WhatsApp/Meta** — cdylib de Rust (jni, cxxbridge) con crates vendorizados; comportamiento criptográfico no verificado por completo | 100% (26,813/26,819) | cdylib de Rust (jni, cxxbridge): parsers de medios, vesta, Shortcake, crates criptográficos vendorizados | cambio sustancial (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **Propietario de WhatsApp/Meta** — multiplexor de manejadores de señales para la infra de crash/ANR. Re-derivado de la descompilación (49.6) | 100% (22/22) | Multiplexor de manejadores de señales para la infra de crash/ANR (libessential) | solo recompilación (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (164/164) | Capa auxiliar SimpleJNI de Meta (facebook::simplejni), usada por clases Msys | solo recompilación (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **Propietario de Meta** — motor de llamadas para gafas inteligentes/wearables (Hera). Analizado por ingeniería inversa (ver info.md) | 19% (1,354/7,080) | Motor de llamadas "Hera" de Meta para wearables/gafas inteligentes | cambio menor (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (126/126) | libsodium — backend criptográfico usado por libvoprf-* | cambio menor (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **Open-source upstream** — SQLite JNI. No requiere RE | 100% (135/135) | SQLite JNI | idéntica | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **Open-source upstream** — sqlite-vec (OSS). No requiere RE | 100% (177/177) | Extensión de búsqueda vectorial sqlite-vec | idéntica | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **Open-source upstream** — libwebp. No requiere RE | 100% (83/83) | libwebp (decodificación WebP estática, JNI) | solo recompilación (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **Framework de Meta identificado** — telemetría de la pila de red Tigon. Ligera; documentado en info.md | 100% (40/40) | Reporter JNI que reenvía "eventos inesperados" de la pila de red Tigon | solo recompilación (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **Propietario de WhatsApp/Meta** — puente JNI para transcripción de voz en el dispositivo. No descompilado en profundidad | n/d (sin restauración en 2.26.49.6; nueva en 2.27.2.2) | Puente JNI entre la transcripción de voz en el dispositivo ("SraVaani") y libexecutorch | nueva | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (176/176) | Verificador de firmas de transparencia de código/binario (usa libsodium) | solo recompilación (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **Propietario de WhatsApp/Meta** — IA multimodal "Unity" en el dispositivo (traducción + transcripción de voz). Analizado por ingeniería inversa (ver info.md) | 100% (619/619) | JNI de la IA multimodal "Unity" en el dispositivo (traducción + transcripción de voz) | solo recompilación (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **Propietario de WhatsApp/Meta** — shim JNI delgado hacia `vesta_client_*` de `librust.so`. Re-derivado de la descompilación (49.6) | 100% (41/41) | Shim JNI de VestaClient que reenvía a `vesta_client_*` de librust (registro/login respaldado por HSM; `inferred`) | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **Open-source upstream** — VLC (OSS). No requiere RE | 100% (9/9) | Pequeño helper de medios derivado de VLC | idéntica | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (29/29) | VOPRF de Meta ACS sobre Ed25519 (respaldado por libsodium) | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (26/26) | VOPRF de Meta ACS sobre Ristretto255 (respaldado por libsodium) | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 100% (70/70) | Sink de logging nativo de WhatsApp (API `wa_log*`) | cambio menor (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (15/15) | WASafe — el front-end nativo de los tokens de integridad WAFFLE | cambio sustancial (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **Totalmente analizado por ingeniería inversa** (biblioteca de cripto/seguridad). No requiere más RE | 100% (27/27) | Dependencias criptográficas de WASafe (exports `WASafeDepsCrypto*`) | idéntica | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **Open-source upstream** — libwebp. No requiere RE | 100% (39/39) | JNI del codificador libwebp (WebPEncoder) | solo recompilación (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | **Propietario de WhatsApp** — biblioteca principal. Informe Deep-RE de las partes de cripto/protocolo más re-derivación dirigida de la descompilación (49.6); no leída función por función | 100% (19,916/19,916) | La biblioteca nativa principal de WhatsApp: superficie JNI, pila VoIP, natives de libsignal/ML-KEM, OPAQUE (WES) | cambio menor (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **Framework/infra de Meta identificado** (no es lógica de protocolo propia de WhatsApp). Prioridad de deep-RE menor | 61% (16,397/26,854) | Código nativo fusionado de Meta/xplat (mbedtls, liboqs, verificador de key-transparency, Noise, enlace pando/mobileconfig) | cambio sustancial (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **Propietario de Meta** — codificador de video AV1 de RTC. Analizado por ingeniería inversa (ver info.md) | 100% (642/642) | Codificador de video AV1 de RTC de Meta (`wz_encoder_*`) | idéntica | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **Propietario de WhatsApp/Meta** — índice semántico de mensajes en el dispositivo para GenAI/Meta-AI. Analizado por ingeniería inversa (ver info.md) | 100% (346/346) | Índice semántico de mensajes en el dispositivo para GenAI / Meta AI (núcleo C++ de libpsi) | cambio menor (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **Open-source upstream** — Yoga (OSS de Meta). No requiere RE | 100% (181/181) | Motor de layout Yoga/flexbox (binding JNI) | cambio menor (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |

Eliminadas en 2.27.2.2 (no están en la tabla de arriba): ver sección 3.5.

---

## 3. Cambios de 2.27.2.2 frente a 2.26.49.6

### 3.1 Resumen de veredictos

| Veredicto | Bibliotecas | Significado |
|---|---:|---|
| idéntica | 20 | mismo sha256 que 2.26.49.6; toda afirmación sobre 2.26.49.6 se aplica sin cambios (`found`) |
| solo recompilación | 33 | mismos exports, imports, NEEDED y strings; bytes distintos (build-id, nota de propiedad BTI/PAC, PLT/layout, outlining); sin cambio funcional visible estáticamente (`inferred`) |
| cambio menor | 26 | lógica pequeña añadida/editada, un delta de exports o una actualización de biblioteca embebida; mismo rol |
| cambio sustancial | 4 | cambió lógica relevante para seguridad o protocolo, o se movió el contenido de la biblioteca |
| nueva | 6 | no estaba en 2.26.49.6 |

Muchas bibliotecas cambiadas ganaron una nota `.note.gnu.property` AArch64 BTI/PAC y stubs PLT `bti c` (cambio de toolchain/config de hardening, `found` en los deltas por biblioteca); eso por sí solo se cuenta como solo recompilación.

### 3.2 Cambios sustanciales

| Biblioteca | Qué cambió |
|---|---|
| `libar-bundle5.so` | base de código aproximadamente 24% menor; el código de filtros de cámara/IGLU y de shaders Core Image salió de este paquete; libandroid/libfb/libEGL ya no son NEEDED; exports 293 -> 1,218 |
| `librust.so` | desapareció el verificador de atestación hatch; Shortcake ganó una API JNI de iniciador/PQ-v3 con vinculación AAD y un nuevo nombre de biblioteca; se añadieron 3 crates JNI, se quitaron 11 exports simples (538 -> 498 exports) |
| `libwasafe.so` | el stub `WASafeSignalsPrepare` pasó a ser una sonda real de VM/emulador (propiedades del sistema + sondas de archivos; textos planos de los tokens sondeados `unknown`); dos nuevos decodificadores de strings; +8,648 B |
| `libwhatsappmerged.so` | cambiaron el perfil híbrido PQ de Noise, las etiquetas noise-auth de hatch (v1 -> v2), el verificador SEV y la interfaz de allowlist de chips/JNI; +8 exports `_Z`; la mayor parte del churn de funciones es ruido de relinking |

### 3.3 Cambios menores

| Biblioteca | Qué cambió |
|---|---|
| `libSvtAv1Enc.so` | difieren unas 185 de 2,478 funciones internas del codificador (~7%); API, exports y `v4.3.1` sin cambios |
| `libar-bundle2.so` | un puñado de retoques de código; el blob de polyfill de Hermes embebido ahora menciona `WeakSet`; se añadió la nota de propiedad BTI/PAC |
| `libar-bundle3.so` | actualizados libyuv, Yoga (CSS grid) y {fmt} (v9 -> v12); +86 exports, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, abstracción del decodificador Brotli, whitelist de dominios dirigida por manifiesto, nuevo NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | actualización de ABI {fmt} v9 -> v12; cambió el tipo wrapper de estado del shim de ExecuTorch |
| `libdav1d.so` | núcleo dav1d 1.5.1; un export extra `dav1d_meta_set_image_fast_paths`; +3.2 KB de texto |
| `libessential.so` | solo cambios de Apollo (conjunto de rutas del directorio de framework, razón `NO_PATH`, versión de registro 3 -> 4, manejo de `(deleted)` en `scanM`) |
| `libexecutorch.so` | actualizaciones al estilo upstream: kernels Vulkan Adreno/SDPA-mask, comprobaciones de longitud de cabecera, una opción QNN, `ftruncate` -> `posix_fallocate`; el commit upstream exacto es desconocido |
| `libfbjni.so` | sobrecarga aditiva `make_jstring(const char*, size_t)`; internos relinkeados |
| `libffsingletonmerged.so` | nuevo esquema de sello ClockSync (se eliminó el sello HMAC-SHA256 de Java), cambios de firma JNI, una nueva biblioteca NEEDED |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, renombrado de namespace interno, relink |
| `libmobileconfig-jni.so` | logging aditivo de exposición con metadatos y una nueva entrada de decodificación `MetaConfigSwitchNative`; superficie de exports y NEEDED sin cambios |
| `libohai.so` | +4.5 KB en la ruta de verificación de atestación/membresía (capas de pruebas, desfase de reloj, comprobación de rango TCB de política); el núcleo OHTTP/HPKE y los 22 exports JNI sin cambios |
| `libopus_mlow.so` | +512 B de `.text` en las rutas CTL de codificación/decodificación; intención desconocida |
| `libpando-client-runtimedefaults-jni.so` | las escrituras al mapa de parámetros ahora pasan por `Parameters::mutableMap()` de libwhatsappmerged |
| `libprofilo.so` | solo config de build (BTI/PAC, nuevo layout PLT) más un formateador de enteros outlined; no se encontró cambio de comportamiento |
| `libprofilo_mmapbuf_buffer_jni.so` | un native JNI añadido tipo setter de cabecera y un helper atómico |
| `libprofilo_stacktrace.so` | BTI/PAC habilitado; entrada de traza con nombre de hilo añadida en el inicio del hilo del async-unwinder |
| `libpyspeech.so` | `am_fft_context(int, bool)` con ruta pffft, pequeños helpers DSP (resampler/RMS/producto punto), actualización de c10/pthreadpool; ~+600 B |
| `libqpl.so` | nuevo export `QPL::isMarkerOn(int,int)`; `vformat` de {fmt} v12 enlazado |
| `libsmartglasses-bundle.so` | lógica aditiva: allowlist del servidor de sockets seguro, superficie JNI de servicios de autenticación airshield, manejo de cancelación de cámara y de fallos de codec-avatar; ~+3.3 KB |
| `libsodium.so` | 33 exports (+`crypto_sign_ed25519_verify_detached`); una guarda de hardening en la inicialización de HMAC-SHA-256; constantes idénticas byte a byte |
| `libwa_log.so` | eliminados diez exports `wa_logj_*`; la ruta de log JNI se refactorizó en un único helper |
| `libwhatsapp.so` | +2 exports de firma de llamadas Muse, 5 natives de `WebpUtils` aparentemente movidos a librust (`inferred`), 9 exports Opus `com_facebook` duplicados eliminados; ediciones de VoIP/AV1; código reubicado ~0x23000 |
| `libxplat_psi.so` | normalizador de texto que elimina acentos en la ruta del vocabulario WordPiece; 582 de 602 funciones idénticas |
| `libyoga.so` | añadidos bindings JNI de CSS-grid y justify-items/justify-self |

### 3.4 Nuevas en 2.27.2.2

| Biblioteca | Tamaño | Exports | Rol (`inferred` salvo que se indique) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | Paquete fusionado por SoLoader de seis antiguas bibliotecas JNI de cámara/efectos de medios (contexto/frame buffer IGL, filtro IGLU, pipeline OneCamera, fábrica de filtros de WhatsApp); solo `JNI_OnLoad`, el resto vía `RegisterNatives` |
| `libar-bundle7.so` | 1,707,272 | 6 | Fragmento del motor Meta Spark AR ("arfx"); 6 exports con nombres C++ mangled, sin `JNI_OnLoad`; los imports se resuelven desde libar-bundle2/3/5; NEEDED por libar-bundle4. Sin cripto |
| `libavif_utils_wa.so` | 166,040 | 1 | JNI para `AvifDecoder`/`AvifEncoder` (libavif embebida, decodifica con libdav1d, codifica con libSvtAv1Enc vía dlopen); entre los llamadores hay una comprobación de seguridad AVIF previa a la decodificación (`inferred`). Sin cripto, sin red |
| `libdgw-tigon-service.so` | 45,880 | 3 | mitad nativa de `com.facebook.tigon.dgw.DGWTigonService`: lee ~40 campos de config Java en un `MinimalTigonHttpClientConfig`, construye el event loop MNS y el servicio HTTP/QUIC (con ajustes QUIC DSCP/QoS entre ellos); consumer y Business la distribuyen |
| `libmlock.so` | 42,048 | 1 | helper nativo de la "optimización mlock" de la pila de arranque: `mlock`/`mlock2` de rangos dex/odex/oat calientes bajo `RLIMIT_MEMLOCK`, readahead; 15 natives enlazados vía fbjni; consumer y Business la distribuyen |
| `libtranscription_executorch.so` | 26,040 | 1 | Puente JNI (Rust `jni` + C++) para `SraVaaniNatives` (transcripción de mensajes de voz): carga/ejecución de `.pte` de ExecuTorch vía un shim cargado en runtime; los nombres encode / decoder-step / joint-step sugieren un modelo transducer (`inferred`) |

### 3.5 Eliminadas

| Biblioteca | Último tamaño | Estado |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | No se distribuye en 2.27.2.2; motivo desconocido, sin sucesora identificada (`libgifimage.so` sigue distribuyéndose, si asumió su función es `unknown`). Su zip de descarga y su investigación quedan como el estado de 2.26.49.6. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | No se distribuye desde 2.26.49.6; sucesora `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, mismo conjunto de 65 exports). El zip se conserva. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | No se distribuye desde 2.26.49.6; la clase Java `MinsCompilerImpl$Helper` desapareció, sin sucesora (found-negative). El zip se conserva. |

### 3.6 Idénticas byte a byte a 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Cobertura y estado de restauración

Las cifras de cobertura provienen de `native-libs/RESTORATION-STATUS.md` del research archive (generado el 2026-12-14) para los binarios de **2.26.49.6**. **No se re-derivaron para 2.27.2.2**: el fuente restaurado (`<lib>/src/`) y el mapeo de índice de funciones a fuente siguen siendo el estado de 2.26.49.6. Los índices de funciones de Ghidra de 2.27.2.2 (`research/2.27.2.2/functions.tsv.gz`) existen para las 69 bibliotecas cambiadas/nuevas (las 20 idénticas reutilizan el índice de 2.26.49.6), pero no se portó ningún fuente. Consecuencias:

- Para las 20 bibliotecas idénticas el fuente restaurado se aplica tal cual (`found`, mismo sha256).
- Para las bibliotecas recompiladas/cambiadas el fuente describe la build 2.26.49.6; las direcciones y algunos límites de función difieren (los cuerpos de 2.27.2.2 son idénticos solo donde el delta lo indica). No se deben mapear direcciones de 2.26.49.6 sobre 2.27.2.2.
- Las 6 bibliotecas nuevas no tienen fuente restaurado ni cifra de cobertura; su `info.md` es la superficie ELF más un informe estilo Deep-RE.

| Medida (build 2.26.49.6, 84 bibliotecas con volcado de funciones) | Funciones |
|---|---:|
| Funciones en los volcados de Ghidra | 180,691 |
| Restauradas/indexadas por agentes (C reescrito o mapeo upstream) | 93,759 (51.9%) |
| Auto-indexadas triviales (stubs vacíos, wrappers delgados; determinista) | 32,764 (18.1%) |
| Abiertas (sin fila de índice de fuente) | 54,168 (30.0%) |
| **Cobertura** (restauradas + triviales) | **70.0%** |

Los totales incluyen `libwa_sandboxed_gifimage.so` (148 funciones, eliminada en 2.27.2.2). El trabajo abierto se concentra en los paquetes AR/gráficos de Meta (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Los denominadores son funciones del volcado crudo de Ghidra; los índices TSV por biblioteca listan más filas (thunks PLT, slots GOT). Una fila cuenta como cubierta cuando un `src/*.index.md` lista su dirección; no significa que la reconstrucción esté verificada: nombres, propósitos y layouts de structs son `inferred`, las filas de confianza LOW (incluidos todos los fragmentos outlined <= 64 B) se conservan, y el resultado es una reconstrucción legible, no el fuente original ni recompilable. Los motores open-source (dav1d, SQLite, ExecuTorch, ...) se mapean a su función upstream, el fuente upstream es el fuente legible. Nada es `tested` en runtime.

---

## 5. Orden de carga y agrupaciones notables

`assets/native_deps.txt` es el propio manifiesto de carga de bibliotecas nativas de WhatsApp, ordenado por dependencias (ASCII plano, `found`) — su cargador nativo personalizado hace `dlopen` de cada biblioteca después de sus prerrequisitos listados. Agrupaciones notables por función (nombres `found`, propósito `inferred`):

- **ML en el dispositivo / inferencia GenAI:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (NN de Qualcomm), `pyspeech`, `transcription_executorch` (nueva), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Criptografía:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (transparencia de clave/código), crates criptográficos de Rust vendorizados en `rust`, `whatsappmerged` (mbedtls/liboqs).
- **Integridad / privacidad:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` es el cambio sustancial de esta build), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Red (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (nueva), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / cámara / hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` nuevas), `graphicsengine-arengineservices-whatsappservicehost-native` (gafas Ray-Ban Meta), `smartglasses-bundle`.
- **Media:** `dav1d` (decodificación AV1), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (codificación AV1), `avif_utils_wa` (nueva), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Arranque / infra de crash:** `mlock` (nueva), `rtvip`, `essential` + `sigmux` (crash/ANR), `qpl`, `profilo*` (trazado de rendimiento), `force_dlopen`, `fortify`.
- **Infra:** `superpack` (el empaquetador de `libs.so` mismo), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Mantenimiento

Esta página y sus descargas `.zip` se generan a partir del catálogo `native-libs/` del research archive mediante `Tools/docs-export/gen_native_libs_page.py` (repositorio research archive). Regenerar después de un lote de descompilación del research archive o una actualización de versión en lugar de editar a mano. Los zips de bibliotecas eliminadas se dejan tal como estaban.
