# WhatsApp Native Libraries Reference — Full RE Report
**Version:** 2.27.2.2 | **Date:** 2026-12-31
**Scope:** Every native `.so` library WhatsApp Android ships, its reverse-engineered role, per-library 2.27.2.2 change verdict against 2.26.49.6, decompilation coverage, and downloadable reconstructed source — generated from the project's research archive's `native-libs/` catalog

---

## 1. Overview

WhatsApp Android 2.27.2.2 ships **89 native libraries** (decompressed from the `superpack` `libs.so` of the consumer build), one per `lib<name>.so` listed below. Against 2.26.49.6 (84 libs): **63 changed, 20 byte-identical, 6 new, 1 removed** (`found`, sha256 comparison from `native-libs/research/2.27.2.2/facts.json`). Source: `WA-APK-BETA/2.27.2.2/Libs/` (superpack extract). **No original `.so` binaries are committed to this repo or distributed here** — they are Meta's proprietary, compiled artifacts and are gitignored in the research archive. What *is* downloadable per library (via the **Download** column) is this project's own material: the written analysis (`info.md`: ELF exports/imports/strings, inferred purpose, Deep-RE notes where done, the `2.27.2.2 delta` section), the string dumps, per-version Ghidra function indexes (`research/<version>/functions.tsv.gz`) and — where the decompilation pass reached that library — reconstructed/rewritten C source and raw Ghidra research data.

ELF facts (size, exports, NEEDED, sha256, build-id) are `found` (read directly off the binary with `nm`/`readelf`/`strings`). Purpose/role is `inferred` from name, dependencies, exports and strings unless a library has a Deep-RE write-up (crypto/security libs: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, the ACS JNI bridge, `libtransparency.so`, `libohai.so`). The 2.27.2.2 change verdicts come from the research archive's per-library `2.27.2.2 delta` sections: ELF/`nm`/`strings` diffs are `found`; the function-level matching is fingerprint-based (size + callees + strings), so added/removed counts overstate real change and the verdict is `inferred` unless noted. Nothing here is runtime-`tested`; all analysis is static.

| Column | Meaning |
|---|---|
| Size | Compiled `.so` size in bytes in 2.27.2.2 (ELF, `found`) |
| Exports | Count of defined dynamic symbols in 2.27.2.2 (`found`, `facts.json`) |
| Provenance | Upstream open-source vs. WhatsApp/Meta-custom, where determined (research archive classification) |
| Coverage (2.26.49.6) | % of this library's Ghidra functions covered by restored source or the deterministic trivial-function index, **for the 2.26.49.6 build** (see section 4). Restored source was not ported to 2.27.2.2 |
| Purpose | One-line role, `found` from a Deep-RE section or `inferred` from name/exports/strings |
| 2.27.2.2 | Change verdict vs 2.26.49.6 with size delta: `identical` (same sha256), `rebuild only`, `minor change`, `substantial change`, or `new` |
| Download | `.zip` of this project's own write-up + function indexes + reconstructed source for that library (not the original binary) |

---

## 2. Libraries

| Library | Size | Exports | Provenance | Coverage (2.26.49.6) | Purpose | 2.27.2.2 | Download |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **Meta-modified** — ExoPlayer/HeroPlayer AV1 extension around dav1d (`inferred`). Not decompiled in depth | 100% (886/886) | ExoPlayer/HeroPlayer AV1 software-decode extension over libdav1d (GLES + ASurfaceControl presenter) | rebuild only (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **Upstream open-source** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). No RE needed | 100% (1,773/1,773) | SVT-AV1 v4.3.1 AV1 encoder (upstream; no JNI exports, used via the SvtAv1Jni natives of libwhatsapp) | minor change (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **Upstream open-source** — AndroidX (OSS). No RE needed | 100% (14/14) | AndroidX Path iterator JNI (Path segments, conic-to-quad) for Android < API 34 | identical | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (9,166/9,166) | Meta SoLoader-merged AR bundle (Hermes, IGL, Oboe, libogg, fba_manager audio graph) | minor change (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 42% (2,253/5,302) | Merged AR bundle of third-party/infra code (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | minor change (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 16% (968/5,898) | Meta AR-effects / ARD / segmentation bundle | minor change (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 20% (6,556/33,270) | Meta Spark/Arfx AR engine bundle | substantial change (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **Identified Meta framework/infra** (Facebook cameracore/onecamera/IGL), not WhatsApp protocol logic. No crypto. Lower deep-RE priority | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | Merged IGLU filter / OneCamera media-pipeline stack (GPU filter graphs, IGLU Script, GL context glue) | new | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **Identified Meta framework/infra** (not WhatsApp protocol logic). Lower deep-RE priority | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | Meta Spark AR ("arfx") engine shard (C++ exports only, no JNI_OnLoad) | new | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Upstream open-source** — Google ARCore SDK. No RE needed | 100% (373/373) | Google ARCore SDK C API | identical | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **Meta/WhatsApp JNI glue** over upstream libavif (statically embedded). No crypto | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | AVIF still-image decode/encode JNI (embeds libavif; decodes via libdav1d, encodes via libSvtAv1Enc) | new | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (43/43) | Bloks GPU query JNI (`inferred` from name; JNI_OnLoad only) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **Upstream open-source** — LLVM libc++. No RE needed | 100% (1,234/1,234) | LLVM libc++ shared C++ runtime | rebuild only (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **Meta-proprietary** — CVAT smart-trim engine glue (`inferred`). Not WhatsApp protocol logic | 100% (949/949) | On-device frame-based smart video trim (fbjni hybrid + ExecuTorch shim; `inferred`) | minor change (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (156/156) | Standalone Curve25519 provider (libsignal curve25519 API) | identical | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **Upstream open-source** — dav1d (VideoLAN AV1). No RE needed | 100% (948/948) | dav1d AV1 video decoder (VideoLAN) | minor change (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **Identified Meta framework** — Tigon MNS HTTP/QUIC service glue. Not WhatsApp protocol logic | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | JNI glue that builds Meta's Tigon MNS HTTP/QUIC network service ("DGW") from a Java config | new | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **WhatsApp/Meta-proprietary** — WhatsApp crash/ANR infra. Re-derived from decompile (49.6) | 100% (787/787) | WhatsApp crash/ANR infra JNI (AbortHooks, SIGQUIT ANR detector, Apollo, Fixie fixes) | minor change (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **Upstream open-source** — PyTorch ExecuTorch (OSS). No RE needed | 100% (10,022/10,022) | PyTorch ExecuTorch on-device ML runtime (used by pyspeech, xplat_psi, transcription, smart-trim) | minor change (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **Upstream open-source** — fbjni base (Meta OSS). No RE needed | 100% (93/93) | Meta fbjni base / C++ runtime support | rebuild only (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **Upstream open-source** — libyuv (OSS). No RE needed | 100% (47/47) | libyuv JNI (image/pixel-format helper) | identical | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **Upstream open-source** — SQLite 3.54.1 (Meta `fb_sqlite_<ver>` rebuild). No RE needed | 100% (2,694/2,694) | SQLite 3.54.1 (Meta fb_sqlite rebuild); successor of libfb_sqlite_3530200 (3.53.2) | identical | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (16/16) | Meta ACS (Anonymous Credential Service) JNI bridge exposing the VOPRF API | identical | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **Upstream open-source** — fbjni (Meta OSS). No RE needed | 100% (213/213) | Meta fbjni (C++/JNI helper layer) | minor change (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **Upstream open-source** — fbjni (Meta OSS). No RE needed | 100% (45/45) | Meta fbjni Kotlin support | rebuild only (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **Upstream open-source** — Meta OSS. No RE needed | 100% (8/8) | Meta fbjni / C++ runtime support | identical | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **Upstream open-source** — Meta OSS. No RE needed | 100% (29/29) | Meta fbjni / C++ runtime support | rebuild only (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **Upstream open-source** — unwindstack (AOSP). No RE needed | 100% (1,176/1,176) | Native stack unwinding (AOSP unwindstack) | rebuild only (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **Identified Meta framework** — merged singletons incl. the Tigon network transport. Documented in info.md | 100% (8,278/8,278) | Merged Meta singletons: Tigon network transport, falco/onefabric telemetry, SQLite glue | minor change (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **Upstream open-source** — Yoga/flexbox (OSS). No RE needed | 100% (107/107) | Yoga/flexbox layout engine | identical | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (17/17) | android_aware_dlopen helpers (`inferred` from exports) | rebuild only (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (13/13) | Export-less support lib NEEDED by libwhatsapp/librust/libmlock; role `inferred` from name only | identical | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **Upstream open-source** — GGML (OSS). No RE needed | 100% (9/9) | GGML tensor ops (on-device ML kernels) | identical | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **Upstream open-source** — GGML (OSS). No RE needed | 100% (9/9) | GGML tensor ops (on-device ML kernels) | identical | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **Upstream open-source** — giflib. No RE needed | 100% (114/114) | giflib JNI (GIF decode) | rebuild only (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **Upstream open-source** — Google glog. No RE needed | 100% (110/110) | Google glog logging | rebuild only (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 16% (649/3,935) | Meta AR engine services host (expression fitting, model/config; JNI_OnLoad only) | minor change (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (25/25) | Meta graph-store serialization util (`inferred` from name) | identical | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (32/32) | Meta graph util (EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken classes) | rebuild only (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (45/45) | Hidden-API related helper (`inferred` from name; JNI_OnLoad only) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (488/488) | Lacrima — Meta client-side error/telemetry | rebuild only (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **Identified Meta framework/infra** — startup-performance (dextricks) page locking. No crypto | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | mlock/readahead helper for dextricks page-locking of dex/odex/oat mappings (startup performance) | new | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (2,959/2,959) | Meta MobileConfig client (AB props / server-driven config) | minor change (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **WhatsApp/Meta-proprietary** (trivial). Reverse-engineered (see info.md) | 100% (34/34) | Iterative box-blur over an Android Bitmap (JNI) | rebuild only (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **WhatsApp/Meta-proprietary** — low-level file/socket utilities. Reverse-engineered (see info.md) | 100% (27/27) | Small WhatsApp file/socket utility JNI | rebuild only (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) over HPKE (RFC 9180) with SEV-SNP attestation verification (Private Processing) | minor change (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **Upstream open-source** — Opus codec. No RE needed | 100% (460/460) | Opus with the low-bitrate "mlow" mode (calling audio) | minor change (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (81/81) | Pando GraphQL client runtime defaults JNI | minor change (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **Upstream open-source** — Profilo (Meta OSS). No RE needed | 100% (265/265) | Meta Profilo on-device performance tracing/profiling | minor change (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (160/160) | Meta Profilo on-device performance tracing/profiling | rebuild only (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (91/91) | Meta Profilo on-device performance tracing/profiling | rebuild only (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (35/35) | Meta Profilo on-device performance tracing/profiling | rebuild only (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (60/60) | Meta Profilo on-device performance tracing/profiling | rebuild only (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (20/20) | Meta Profilo on-device performance tracing/profiling | identical | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (58/58) | Meta Profilo on-device performance tracing/profiling | minor change (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (29/29) | Meta Profilo on-device performance tracing/profiling | rebuild only (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (388/388) | Meta Profilo on-device performance tracing/profiling | minor change (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (113/113) | Meta Profilo on-device performance tracing/profiling | rebuild only (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 100% (31/31) | Meta Profilo on-device performance tracing/profiling | rebuild only (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **WhatsApp/Meta-proprietary** — JNI wrapper for the on-device semantic message index. Reverse-engineered (see info.md) | 100% (280/280) | JNI front-end for the on-device semantic message index (libxplat_psi) | rebuild only (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **Meta-proprietary** — on-device speech ML runtime. Reverse-engineered (see info.md) | 100% (1,630/1,630) | On-device speech model runtime (Meta xplat/langtech/pyspeech, ExecuTorch) | minor change (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (16/16) | Qualcomm QNN runtime path shim (on-device NN acceleration) | identical | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (1,075/1,075) | Meta QuickPerformanceLogger (QPL) perf-tracing library | minor change (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **Meta-proprietary** — ART DEX-verification patcher (DexTricks). Reverse-engineered (see info.md) | 100% (9/9) | ART DEX-verification patcher (DexTricks "RunTime Verification InPainter") | identical | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **WhatsApp/Meta-proprietary** — Rust cdylib (jni, cxxbridge) with vendored crates; crypto behaviour not fully verified | 100% (26,813/26,819) | Rust cdylib (jni, cxxbridge): media parsers, vesta, Shortcake, vendored crypto crates | substantial change (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **WhatsApp/Meta-proprietary** — signal-handler multiplexer for the crash/ANR infra. Re-derived from decompile (49.6) | 100% (22/22) | Signal-handler multiplexer for the crash/ANR infra (libessential) | rebuild only (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (164/164) | Meta SimpleJNI helper layer (facebook::simplejni), used by Msys classes | rebuild only (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **Meta-proprietary** — smart-glasses/wearable calling engine (Hera). Reverse-engineered (see info.md) | 19% (1,354/7,080) | Meta "Hera" wearable/smart-glasses calling engine | minor change (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (126/126) | libsodium — crypto backend used by libvoprf-* | minor change (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **Upstream open-source** — SQLite JNI. No RE needed | 100% (135/135) | SQLite JNI | identical | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **Upstream open-source** — sqlite-vec (OSS). No RE needed | 100% (177/177) | sqlite-vec vector-search extension | identical | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **Upstream open-source** — libwebp. No RE needed | 100% (83/83) | libwebp (static WebP decode, JNI) | rebuild only (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **Identified Meta framework** — Tigon network-stack telemetry. Lightweight; documented in info.md | 100% (40/40) | JNI reporter forwarding Tigon network-stack "unexpected events" | rebuild only (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **WhatsApp/Meta-proprietary** — JNI bridge for on-device voice transcription. Not decompiled in depth | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | JNI bridge between on-device voice transcription ("SraVaani") and libexecutorch | new | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (176/176) | Code/binary-transparency signature verifier (uses libsodium) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **WhatsApp/Meta-proprietary** — on-device "Unity" multimodal AI (translation + voice transcription). Reverse-engineered (see info.md) | 100% (619/619) | "Unity" on-device multimodal AI JNI (translation + voice transcription) | rebuild only (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **WhatsApp/Meta-proprietary** — thin JNI shim into `librust.so` `vesta_client_*`. Re-derived from decompile (49.6) | 100% (41/41) | JNI shim for VestaClient forwarding into librust `vesta_client_*` (HSM-backed register/login; `inferred`) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **Upstream open-source** — VLC (OSS). No RE needed | 100% (9/9) | Tiny VLC-derived media helper | identical | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (29/29) | Meta ACS VOPRF over Ed25519 (libsodium-backed) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (26/26) | Meta ACS VOPRF over Ristretto255 (libsodium-backed) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (70/70) | WhatsApp native logging sink (`wa_log*` API) | minor change (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (15/15) | WASafe — the WAFFLE integrity-token native front-end | substantial change (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (27/27) | WASafe crypto deps (`WASafeDepsCrypto*` exports) | identical | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **Upstream open-source** — libwebp. No RE needed | 100% (39/39) | libwebp encoder JNI (WebPEncoder) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | **WhatsApp-proprietary** main library. Deep-RE write-up of the crypto/protocol parts plus targeted decompile re-derivation (49.6); not read function by function | 100% (19,916/19,916) | The main WhatsApp native library: JNI surface, VoIP stack, libsignal/ML-KEM natives, OPAQUE (WES) | minor change (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 61% (16,397/26,854) | Merged Meta/xplat native code (mbedtls, liboqs, key-transparency verifier, Noise, pando/mobileconfig glue) | substantial change (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **Meta-proprietary** — RTC AV1 video encoder. Reverse-engineered (see info.md) | 100% (642/642) | Meta RTC AV1 video encoder (`wz_encoder_*`) | identical | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **WhatsApp/Meta-proprietary** — on-device semantic message index for GenAI/Meta-AI. Reverse-engineered (see info.md) | 100% (346/346) | On-device semantic message index for GenAI / Meta AI (C++ core of libpsi) | minor change (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **Upstream open-source** — Yoga (Meta OSS). No RE needed | 100% (181/181) | Yoga/flexbox layout engine (JNI binding) | minor change (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |

Removed in 2.27.2.2 (not in the table above): see section 3.5.

---

## 3. 2.27.2.2 changes vs 2.26.49.6

### 3.1 Verdict summary

| Verdict | Libs | Meaning |
|---|---:|---|
| identical | 20 | same sha256 as 2.26.49.6; every 2.26.49.6 statement applies unchanged (`found`) |
| rebuild only | 33 | same exports, imports, NEEDED and strings; different bytes (build-id, BTI/PAC property note, PLT/layout, outlining); no functional change visible statically (`inferred`) |
| minor change | 26 | small additive/edited logic, an export delta or a bundled-library bump; same role |
| substantial change | 4 | security- or protocol-relevant logic changed, or the library's content moved |
| new | 6 | not in 2.26.49.6 |

Many changed libraries gained an AArch64 BTI/PAC `.note.gnu.property` and `bti c` PLT stubs (toolchain/hardening config change, `found` in the per-library deltas); that alone is counted as rebuild only.

### 3.2 Substantial changes

| Library | What changed |
|---|---|
| `libar-bundle5.so` | code base about 24% smaller; camera/IGLU filter and Core Image shader code left this bundle; libandroid/libfb/libEGL no longer NEEDED; exports 293 -> 1,218 |
| `librust.so` | hatch attestation verifier gone; Shortcake gained initiator/PQ-v3 JNI API with AAD binding and a new library name; 3 JNI crates added, 11 plain exports removed (538 -> 498 exports) |
| `libwasafe.so` | `WASafeSignalsPrepare` stub became a real VM/emulator probe (system properties + file probes; probed token plaintexts `unknown`); two new string decoders; +8,648 B |
| `libwhatsappmerged.so` | Noise PQ hybrid profile, hatch noise-auth labels (v1 -> v2), SEV verifier and chip-allowlist/JNI interface changed; +8 `_Z` exports; most of the function churn is relinking noise |

### 3.3 Minor changes

| Library | What changed |
|---|---|
| `libSvtAv1Enc.so` | about 185 of 2,478 internal encoder functions differ (~7%); API, exports and `v4.3.1` unchanged |
| `libar-bundle2.so` | handful of code tweaks; embedded Hermes polyfill blob now mentions `WeakSet`; BTI/PAC property note added |
| `libar-bundle3.so` | libyuv, Yoga (CSS grid) and {fmt} (v9 -> v12) bumped; +86 exports, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, Brotli decoder abstraction, manifest-driven domain whitelist, new NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | {fmt} v9 -> v12 ABI bump; ExecuTorch shim state wrapper type changed |
| `libdav1d.so` | dav1d 1.5.1 core; one extra export `dav1d_meta_set_image_fast_paths`; +3.2 KB text |
| `libessential.so` | Apollo changes only (framework-dir path set, `NO_PATH` reason, record version 3 -> 4, `(deleted)` handling in `scanM`) |
| `libexecutorch.so` | upstream-style bumps: Vulkan Adreno/SDPA-mask kernels, header length checks, one QNN option, `ftruncate` -> `posix_fallocate`; exact upstream commit unknown |
| `libfbjni.so` | additive `make_jstring(const char*, size_t)` overload; internals relinked |
| `libffsingletonmerged.so` | new ClockSync stamp scheme (Java HMAC-SHA256 stamp dropped), JNI signature changes, one new NEEDED lib |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, internal namespace rename, relink |
| `libmobileconfig-jni.so` | additive exposure-with-metadata logging and a new `MetaConfigSwitchNative` decode entry; export surface and NEEDED unchanged |
| `libohai.so` | +4.5 KB in the attestation/membership verification path (proof layering, clock-skew, policy TCB range check); OHTTP/HPKE core and 22 JNI exports unchanged |
| `libopus_mlow.so` | +512 B `.text` in encode/decode CTL paths; intent unknown |
| `libpando-client-runtimedefaults-jni.so` | parameter-map writes now go through `Parameters::mutableMap()` of libwhatsappmerged |
| `libprofilo.so` | build-config only (BTI/PAC, new PLT layout) plus an outlined integer formatter; no behavioural change found |
| `libprofilo_mmapbuf_buffer_jni.so` | one added header-setter-like JNI native and an atomic helper |
| `libprofilo_stacktrace.so` | BTI/PAC enabled; thread-name trace entry added in the async-unwinder thread start |
| `libpyspeech.so` | `am_fft_context(int, bool)` with a pffft path, small DSP helpers (resampler/RMS/dot product), c10/pthreadpool refresh; ~+600 B |
| `libqpl.so` | new export `QPL::isMarkerOn(int,int)`; {fmt} v12 `vformat` linked |
| `libsmartglasses-bundle.so` | additive logic: secure socket-server allowlist, airshield auth-services JNI surface, camera-cancel and codec-avatar failure handling; ~+3.3 KB |
| `libsodium.so` | 33 exports (+`crypto_sign_ed25519_verify_detached`); one hardening guard in HMAC-SHA-256 init; constants byte-identical |
| `libwa_log.so` | ten `wa_logj_*` exports removed; JNI log path refactored into one helper |
| `libwhatsapp.so` | +2 Muse call-signing exports, 5 `WebpUtils` natives apparently moved to librust (`inferred`), 9 duplicate `com_facebook` Opus exports dropped; VoIP/AV1 edits; code relocated by ~0x23000 |
| `libxplat_psi.so` | accent-stripping text normaliser on the WordPiece vocabulary path; 582 of 602 functions identical |
| `libyoga.so` | CSS-grid and justify-items/justify-self JNI bindings added |

### 3.4 New in 2.27.2.2

| Library | Size | Exports | Role (`inferred` unless noted) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | SoLoader merged-library bundle of six former camera/media-effect JNI libs (IGL context/frame buffer, IGLU filter, OneCamera pipeline, WhatsApp filter factory); `JNI_OnLoad` only, rest via `RegisterNatives` |
| `libar-bundle7.so` | 1,707,272 | 6 | Meta Spark AR ("arfx") engine shard; 6 C++-mangled exports, no `JNI_OnLoad`; imports resolve from libar-bundle2/3/5; NEEDED by libar-bundle4. No crypto |
| `libavif_utils_wa.so` | 166,040 | 1 | JNI for `AvifDecoder`/`AvifEncoder` (libavif embedded, decode through libdav1d, encode through libSvtAv1Enc via dlopen); callers include a pre-decode AVIF safety check (`inferred`). No crypto, no network |
| `libdgw-tigon-service.so` | 45,880 | 3 | native half of `com.facebook.tigon.dgw.DGWTigonService`: reads ~40 Java config fields into a `MinimalTigonHttpClientConfig`, builds the MNS event loop and HTTP/QUIC service (QUIC DSCP/QoS settings among them); consumer and Business ship it |
| `libmlock.so` | 42,048 | 1 | native helper of the "mlock optimization" in the startup stack: `mlock`/`mlock2` of hot dex/odex/oat ranges under `RLIMIT_MEMLOCK`, readahead; 15 natives bound via fbjni; consumer and Business ship it |
| `libtranscription_executorch.so` | 26,040 | 1 | JNI bridge (Rust `jni` + C++) for `SraVaaniNatives` (voice-message transcription): ExecuTorch `.pte` load/run via a runtime-loaded shim; encode / decoder-step / joint-step names suggest a transducer model (`inferred`) |

### 3.5 Removed

| Library | Last size | Status |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | Not shipped in 2.27.2.2; reason unknown, no successor identified (`libgifimage.so` is still shipped, whether it took over is `unknown`). Its download zip and research stay as the 2.26.49.6 state. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | Not shipped since 2.26.49.6; successor `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, same 65-export set). Zip stays. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | Not shipped since 2.26.49.6; Java `MinsCompilerImpl$Helper` gone, no successor found (found-negative). Zip stays. |

### 3.6 Byte-identical to 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Coverage and restoration status

Coverage figures are the research archive's `native-libs/RESTORATION-STATUS.md` (generated 2026-12-14) for the **2.26.49.6** binaries. They were **not re-derived for 2.27.2.2**: restored source (`<lib>/src/`) and the function-index-to-source mapping are still the 2.26.49.6 state. The 2.27.2.2 Ghidra function indexes (`research/2.27.2.2/functions.tsv.gz`) exist for the 69 changed/new libs (the 20 byte-identical libs reuse the 2.26.49.6 index), but no source was ported. Consequences:

- For the 20 byte-identical libs the restored source applies as is (`found`, same sha256).
- For rebuilt/changed libs the source describes the 2.26.49.6 build; addresses and some function boundaries differ (2.27.2.2 bodies unchanged only where the delta says so). Do not map 2.26.49.6 addresses onto 2.27.2.2.
- The 6 new libs have no restored source and no coverage figure; their `info.md` is the ELF surface plus a Deep-RE style write-up.

| Measure (2.26.49.6 build, 84 libs with a function dump) | Functions |
|---|---:|
| Functions in the Ghidra dumps | 180,691 |
| Restored/indexed by agents (rewritten C or upstream mapping) | 93,759 (51.9%) |
| Auto-indexed trivial (empty stubs, thin wrappers; deterministic) | 32,764 (18.1%) |
| Open (no source index row) | 54,168 (30.0%) |
| **Coverage** (restored + trivial) | **70.0%** |

The totals include `libwa_sandboxed_gifimage.so` (148 functions, removed in 2.27.2.2). Open work is concentrated in the Meta AR/graphics bundles (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Denominators are functions in the raw Ghidra dump; the per-lib TSV indexes list more rows (PLT thunks, GOT slots). A row counts as covered when a `src/*.index.md` lists its address; it does not mean the reconstruction is verified: names, purposes and struct layouts are `inferred`, LOW-confidence rows (including all outlined fragments <= 64 B) are kept, and the output is a readable reconstruction, not original source and not recompilable. Open-source engines (dav1d, SQLite, ExecuTorch, ...) are mapped to their upstream function, the upstream source is the readable source. Nothing is runtime-`tested`.

---

## 5. Load order and notable groupings

`assets/native_deps.txt` is WhatsApp's own dependency-ordered native-library load manifest (plain ASCII, `found`); its custom native loader `dlopen`s each library after its listed prerequisites. Notable groupings by feature (`found` names, `inferred` purpose):

- **On-device ML / GenAI inference:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `pyspeech`, `transcription_executorch` (new), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Crypto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (key/code transparency), vendored Rust crypto crates in `rust`, `whatsappmerged` (mbedtls/liboqs).
- **Integrity / privacy:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` is the substantial change in this build), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Network (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (new), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / camera / hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` new), `graphicsengine-arengineservices-whatsappservicehost-native` (Ray-Ban Meta glasses), `smartglasses-bundle`.
- **Media:** `dav1d` (AV1 decode), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (AV1 encode), `avif_utils_wa` (new), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Startup / crash infra:** `mlock` (new), `rtvip`, `essential` + `sigmux` (crash/ANR), `qpl`, `profilo*` (perf tracing), `force_dlopen`, `fortify`.
- **Infra:** `superpack` (the `libs.so` packer itself), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Maintenance

This page and its `.zip` downloads are generated from the research archive's `native-libs/` catalog by `Tools/docs-export/gen_native_libs_page.py` (research archive). Regenerate after a research archive decompilation batch or version refresh instead of hand-editing. Zips of removed libraries are left as they were.
