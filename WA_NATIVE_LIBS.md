# WhatsApp Native Libraries Reference — Full RE Report
**Version:** 2.26.49.6 | **Date:** 2026-12-10
**Scope:** Every native `.so` library WhatsApp Android ships, its reverse-engineered role, decompilation coverage, and downloadable reconstructed source — generated from the brain repo's `native-libs/` catalog

---

## 1. Overview

WhatsApp Android ships 79 native libraries (decompressed from the `superpack`), one per `lib<name>.so` listed below. Source: `WA-APK/LIBS/libs.spo/` (superpack extract). **No original `.so` binaries are committed to this repo or distributed here** — they are Meta's proprietary, compiled artifacts and are gitignored in the brain. What *is* downloadable per library (via the **Download** column) is this project's own reconstructed material: the written analysis (`info.md`: ELF exports/imports/strings, inferred purpose, Deep-RE notes where done), and — where the decompilation pass reached that library — reconstructed/rewritten C source for its functions and raw Ghidra research data (TSVs). This is an ongoing effort; **Coverage** below shows what fraction of each library's functions are restored so far, not 100% for most libraries yet.

ELF facts (exports, imports, strings, size) are `found` (read directly off the binary with `nm`/`readelf`/`strings`). Purpose/role is `inferred` from name, dependencies, exports and strings unless a library has a full Deep-RE write-up (crypto/security libs: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, the ACS JNI bridge, `libtransparency.so`). Nothing here is runtime-`tested`.

| Column | Meaning |
|---|---|
| Size | Compiled `.so` size in bytes (ELF, `found`) |
| Exports | Count of exported symbols (`found`) |
| Provenance | Upstream open-source vs. WhatsApp/Meta-custom, where determined |
| Coverage | % of this library's functions restored to readable source so far (restored + auto-indexed trivial, of total decompiled functions) |
| Purpose | One-line role, `found` from a Deep-RE section or `inferred` from name/exports/strings |
| Download | `.zip` of this project's own write-up + reconstructed source for that library (not the original binary) |

---

## 2. Libraries

| Library | Size | Exports | Provenance | Coverage | Purpose | Download |
|---|---:|---:|---|---|---|---|
| `libandroidx.graphics.path.so` | 10,096 | 1 | **Upstream open-source** — AndroidX (OSS). No RE needed | 100% (14/14) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 3,381,128 | 157 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 15% (1,347/9,166) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 2,730,544 | 766 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 16% (827/5,302) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 2,202,088 | 38 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 16% (968/5,898) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 12,524,424 | 291 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 20% (6,556/33,270) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Upstream open-source** — Google ARCore SDK. No RE needed | 90% (337/373) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libbloks_gpu_query.so` | 18,240 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (43/43) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 505,712 | 424 | **Upstream open-source** — LLVM libc++. No RE needed | 6% (80/1,234) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libcurve25519.so` | 114,008 | 14 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (156/156) | Standalone Curve25519 library (14 exports) | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 584,600 | 13 | **Upstream open-source** — dav1d (VideoLAN AV1). No RE needed | 38% (357/948) | dav1d — AV1 video decoder (VideoLAN) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libessential.so` | 485,488 | 11 | **WhatsApp/Meta-proprietary** — WhatsApp crash/ANR infra. Deep-RE pending → root `TODO.md` §6 | 100% (787/787) | WhatsApp logging/essential runtime support | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 3,362,096 | 25 | **Upstream open-source** — PyTorch ExecuTorch (OSS). No RE needed | 28% (2,792/10,022) | PyTorch **ExecuTorch** on-device ML runtime (used by pyspeech, xplat_psi, AR bundles) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 48,608 | 11 | **Upstream open-source** — fbjni base (Meta OSS). No RE needed | 100% (93/93) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 22,736 | 1 | **Upstream open-source** — libyuv (OSS). No RE needed | 100% (47/47) | Image/media codec or media helper | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3530200.so` | 974,768 | 65 | **Upstream open-source** — SQLite. No RE needed | 0% (0/0) | SQLite native / JNI | [.zip](/downloads/native-libs/libfb_sqlite_3530200.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 6,256 | 6 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (16/16) | Meta **ACS (Anonymous Credential Service)** JNI bridge — exposes the VOPRF API (`initVoprf | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 79,856 | 60 | **Upstream open-source** — fbjni (Meta OSS). No RE needed | 21% (45/213) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 30,016 | 1 | **Upstream open-source** — fbjni (Meta OSS). No RE needed | 100% (45/45) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,472 | 2 | **Upstream open-source** — Meta OSS. No RE needed | 100% (8/8) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 12,952 | 3 | **Upstream open-source** — Meta OSS. No RE needed | 100% (29/29) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 385,840 | 20 | **Upstream open-source** — unwindstack (AOSP). No RE needed | 18% (217/1,176) | Native stack unwinding | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,660,480 | 1 | **Identified Meta framework** — merged singletons incl. the Tigon network transport. Documented below | 43% (3,544/8,278) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 50,952 | 1 | **Upstream open-source** — Yoga/flexbox (OSS). No RE needed | 17% (18/107) | Yoga/flexbox layout engine | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,392 | 3 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (17/17) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 3,704 | 0 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (13/13) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,672 | 2 | **Upstream open-source** — GGML (OSS). No RE needed | 100% (9/9) | GGML tensor ops (on-device ML kernels) | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,704 | 2 | **Upstream open-source** — GGML (OSS). No RE needed | 100% (9/9) | GGML tensor ops (on-device ML kernels) | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 44,512 | 1 | **Upstream open-source** — giflib. No RE needed | 15% (17/114) | Image/media codec or media helper | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 49,432 | 28 | **Upstream open-source** — Google glog. No RE needed | 13% (14/110) | Meta fbjni / C++ runtime support | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,922,752 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 16% (649/3,935) | AR / ARCore graphics engine bundle | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 13,496 | 5 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (25/25) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,496 | 7 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (32/32) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 23,648 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (45/45) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 197,176 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (488/488) | Lacrima — Meta client-side error/telemetry (cf | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libminscompiler-jni.so` | 78,592 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 0% (0/0) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libminscompiler-jni.so.zip) |
| `libmobileconfig-jni.so` | 1,127,032 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 24% (699/2,959) | Meta MobileConfig — the AB-props / server-driven config client (cf | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,688 | 1 | **WhatsApp/Meta-proprietary** (trivial). Reverse-engineered below | 26% (9/34) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 12,296 | 9 | **WhatsApp/Meta-proprietary** — low-level file/socket utilities. Reverse-engineered below | 100% (27/27) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 365,056 | 21 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (762/762) | Uses libsodium + `libwhatsappmerged | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 736,096 | 47 | **Upstream open-source** — Opus codec. No RE needed | 2% (11/460) | Opus 'mlow' — the low-bitrate Opus audio codec used by WhatsApp calling | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 37,280 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (81/81) | Pando GraphQL client runtime (cf | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 112,056 | 12 | **Upstream open-source** — Profilo (Meta OSS). No RE needed | 17% (44/265) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 87,528 | 2 | **Upstream open-source** — Profilo (OSS). No RE needed | 14% (23/160) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 48,704 | 15 | **Upstream open-source** — Profilo (OSS). No RE needed | 4% (4/91) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 15,008 | 13 | **Upstream open-source** — Profilo (OSS). No RE needed | 11% (4/35) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 29,352 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 17% (10/60) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 13,008 | 4 | **Upstream open-source** — Profilo (OSS). No RE needed | 30% (6/20) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 23,952 | 2 | **Upstream open-source** — Profilo (OSS). No RE needed | 34% (20/58) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,720 | 4 | **Upstream open-source** — Profilo (OSS). No RE needed | 21% (6/29) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 193,232 | 12 | **Upstream open-source** — Profilo (OSS). No RE needed | 15% (58/388) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 59,048 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 19% (22/113) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 20,608 | 1 | **Upstream open-source** — Profilo (OSS). No RE needed | 23% (7/31) | Part of Meta **Profilo** — on-device performance tracing/profiling | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 101,576 | 1 | **WhatsApp/Meta-proprietary** — JNI wrapper for the on-device semantic message index. Reverse-engineered below | 100% (280/280) | PSI (Private Set Intersection) — privacy-preserving set ops | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 745,832 | 85 | **Meta-proprietary** — on-device speech ML runtime. Reverse-engineered below | 33% (546/1,630) | On-device speech ML (uses ExecuTorch) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,984 | 1 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (16/16) | Qualcomm **QNN** (Neural Network) runtime path shim — on-device NN acceleration | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 349,200 | 40 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (1,075/1,075) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,968 | 1 | **Meta-proprietary** — ART DEX-verification patcher (DexTricks). Reverse-engineered below | 100% (9/9) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `libsimplejni.so` | 47,152 | 100 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 11% (18/164) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 2,069,472 | 182 | **Meta-proprietary** — smart-glasses/wearable calling engine (Hera). Reverse-engineered below | 19% (1,354/7,080) | Smart-glasses (AR wearable) feature bundle | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 84,376 | 30 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 13% (17/126) | libsodium (30 exports) — the crypto backend used by `libvoprf-* | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 48,136 | 1 | **Upstream open-source** — SQLite JNI. No RE needed | 27% (37/135) | SQLite native / JNI | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 96,264 | 1 | **Upstream open-source** — sqlite-vec (OSS). No RE needed | 34% (61/177) | SQLite vector extension (sqlite-vec) — on-device vector search (likely for the integrity_a | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 43,432 | 3 | **Upstream open-source** — libwebp. No RE needed | 18% (15/83) | Image/media codec or media helper | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 19,336 | 1 | **Identified Meta framework** — Tigon network-stack telemetry. Lightweight; documented below | 100% (40/40) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtransparency.so` | 59,960 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (176/176) | Code-transparency / key-transparency native (uses libsodium) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 248,480 | 9 | **WhatsApp/Meta-proprietary** — on-device "Unity" multimodal AI (translation + voice transcription). Reverse-engineered below | 23% (143/619) | Support/runtime library (see exports & deps below); role inferred from name only | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvlc.so` | 5,176 | 2 | **Upstream open-source** — VLC (OSS). No RE needed | 44% (4/9) | Image/media codec or media helper | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 18,640 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (29/29) | Meta ACS (Anonymous Credential Service) **VOPRF over Ed25519** — libsodium-backed | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 17,896 | 1 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (26/26) | Sibling VOPRF over **Ristretto255** (libsodium-backed, ACS JNI) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 16,736 | 46 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 100% (70/70) | WhatsApp logging/essential runtime support | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwa_sandboxed_gifimage.so` | 84,184 | 5 | **Upstream open-source** — giflib (sandboxed). No RE needed | 100% (148/148) | Image/media codec or media helper | [.zip](/downloads/native-libs/libwa_sandboxed_gifimage.so.zip) |
| `libwasafe.so` | 13,184 | 6 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (15/15) | **WASafe** = the WAFFLE integrity-token native layer | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 17,544 | 8 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 100% (27/27) | WASafe crypto deps — exports `WASafeDepsCrypto{InputCreate,InputSetServerPublicKey,InputSe | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 21,832 | 1 | **Upstream open-source** — libwebp. No RE needed | 26% (10/39) | Image/media codec or media helper | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 14,143,768 | 290 | **Fully reverse-engineered** (crypto/security lib). No further RE needed | 37% (7,451/19,916) | The main WhatsApp native library (42,561 functions) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,327,584 | 683 | **Identified Meta framework/infra** (not custom WhatsApp protocol logic). Lower deep-RE priority | 28% (7,461/26,854) | Merged Meta/xplat native code (683 exports) that `libwhatsapp | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,117,080 | 10 | **Meta-proprietary** — RTC AV1 video encoder. Reverse-engineered below | 18% (116/642) | WhatsApp AV1 encoder (per native-media-hardening: an encoder, off the remote 0-click path) | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 205,400 | 28 | **WhatsApp/Meta-proprietary** — on-device semantic message index for GenAI/Meta-AI. Reverse-engineered below | 100% (346/346) | PSI (Private Set Intersection) — privacy-preserving set ops | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 62,936 | 1 | **Upstream open-source** — Yoga (Meta OSS). No RE needed | 59% (106/181) | Yoga/flexbox layout engine | [.zip](/downloads/native-libs/libyoga.so.zip) |

---

## 3. Load order and notable groupings

`assets/native_deps.txt` is WhatsApp's own dependency-ordered native-library load manifest (plain ASCII, `found`) — its custom native loader `dlopen`s each library after its listed prerequisites. Notable groupings by feature (`found` names, `inferred` purpose):

- **On-device ML / GenAI inference:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `minscompiler-jni`, `pyspeech`.
- **Crypto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (key/code transparency).
- **Integrity / privacy:** `wasafe` + `wasafedeps` (WA Safe), `ohai` (Private Processing), `pando-client-runtimedefaults-jni` (Argo/pando), `tigon-ue-reporter`, `hiddenapis2`.
- **AR / hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle5`, `graphicsengine-arengineservices-whatsappservicehost-native` (Ray-Ban Meta glasses), `unityjni`.
- **Media:** `dav1d` (AV1), `static-webp`/`webpencoder-native`/`wa_sandboxed_gifimage`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`, `wzav1`.
- **Infra:** `superpack` (the `libs.so` packer itself), `fbjni`, `profilo*` (perf tracing), `mobileconfig-jni`, `fb_sqlite`/`sqlitejni`/`sqlitevec`, `whatsappmerged`.

---

## Maintenance

This page and its `.zip` downloads are generated from the brain's `native-libs/` catalog. Regenerate after a brain decompilation batch instead of hand-editing.

