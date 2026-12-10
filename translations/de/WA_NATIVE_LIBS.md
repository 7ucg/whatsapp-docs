<!-- src-sha1: f9b48c855a03b2322ced0744c437e99c5d16e2f6 -->
# WhatsApp Referenz der nativen Bibliotheken — Full RE Report
**Version:** 2.26.49.6 | **Datum:** 2026-12-10
**Umfang:** Jede native `.so`-Bibliothek, die WhatsApp Android ausliefert, ihre reverse-engineerte Rolle, Decompilation-Abdeckung und herunterladbarer rekonstruierter Source — generiert aus dem Katalog `native-libs/` des Brain-Repos

---

## 1. Übersicht

WhatsApp Android liefert 79 native Bibliotheken aus (entpackt aus dem `superpack`), eine pro `lib<name>.so`, unten aufgeführt. Quelle: `WA-APK/LIBS/libs.spo/` (Superpack-Extrakt). **Keine originalen `.so`-Binaries sind in diesem Repo committet oder werden hier verteilt** — sie sind Metas proprietäre, kompilierte Artefakte und im Brain gitignored. Was über die **Download**-Spalte herunterladbar *ist*, ist das eigene rekonstruierte Material dieses Projekts: die geschriebene Analyse (`info.md`: ELF-Exporte/-Importe/-Strings, abgeleiteter Zweck, Deep-RE-Notizen, wo erfolgt), und — soweit der Decompilation-Durchgang diese Bibliothek erreicht hat — rekonstruierter/neu geschriebener C-Source für ihre Funktionen sowie rohe Ghidra-Forschungsdaten (TSVs). Dies ist eine laufende Arbeit; **Coverage** unten zeigt, welcher Anteil der Funktionen jeder Bibliothek bisher restauriert ist, für die meisten Bibliotheken noch nicht 100%.

ELF-Fakten (Exporte, Importe, Strings, Größe) sind `found` (direkt von der Binary gelesen mit `nm`/`readelf`/`strings`). Zweck/Rolle ist `inferred` aus Name, Abhängigkeiten, Exporten und Strings, sofern eine Bibliothek nicht ein vollständiges Deep-RE-Write-up hat (Crypto-/Security-Libs: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, die ACS-JNI-Bridge, `libtransparency.so`). Nichts hier ist runtime-`tested`.

| Spalte | Bedeutung |
|---|---|
| Size | Kompilierte `.so`-Größe in Bytes (ELF, `found`) |
| Exports | Anzahl exportierter Symbole (`found`) |
| Provenance | Upstream Open-Source vs. WhatsApp/Meta-eigen, soweit bestimmt |
| Coverage | % der Funktionen dieser Bibliothek, bisher zu lesbarem Source restauriert (restauriert + automatisch indizierte triviale, von insgesamt decompilierten Funktionen) |
| Purpose | Rolle in einer Zeile, `found` aus einem Deep-RE-Abschnitt oder `inferred` aus Name/Exports/Strings |
| Download | `.zip` mit dem eigenen Write-up und rekonstruiertem Source dieses Projekts für diese Bibliothek (nicht die originale Binary) |

---

## 2. Bibliotheken

| Library | Size | Exports | Provenance | Coverage | Purpose | Download |
|---|---:|---:|---|---|---|---|
| `libandroidx.graphics.path.so` | 10.096 | 1 | **Upstream Open-Source** — AndroidX (OSS). Kein RE nötig | 100% (14/14) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 3.381.128 | 157 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 15% (1.347/9.166) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 2.730.544 | 766 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 16% (827/5.302) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 2.202.088 | 38 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 16% (968/5.898) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 12.524.424 | 291 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 20% (6.556/33.270) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libarcore_sdk_c.so` | 68.120 | 343 | **Upstream Open-Source** — Google ARCore SDK. Kein RE nötig | 90% (337/373) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libbloks_gpu_query.so` | 18.240 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (43/43) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 505.712 | 424 | **Upstream Open-Source** — LLVM libc++. Kein RE nötig | 6% (80/1.234) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libcurve25519.so` | 114.008 | 14 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (156/156) | Eigenständige Curve25519-Bibliothek (14 Exporte) | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 584.600 | 13 | **Upstream Open-Source** — dav1d (VideoLAN AV1). Kein RE nötig | 38% (357/948) | dav1d — AV1-Videodecoder (VideoLAN) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libessential.so` | 485.488 | 11 | **WhatsApp/Meta-proprietär** — WhatsApp Crash/ANR-Infra. Deep-RE ausstehend → Root-`TODO.md` §6 | 100% (787/787) | WhatsApp Logging-/Essential-Laufzeit-Support | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 3.362.096 | 25 | **Upstream Open-Source** — PyTorch ExecuTorch (OSS). Kein RE nötig | 28% (2.792/10.022) | PyTorch **ExecuTorch** On-Device-ML-Laufzeit (genutzt von pyspeech, xplat_psi, AR-Bundles) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 48.608 | 11 | **Upstream Open-Source** — fbjni-Basis (Meta OSS). Kein RE nötig | 100% (93/93) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 22.736 | 1 | **Upstream Open-Source** — libyuv (OSS). Kein RE nötig | 100% (47/47) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3530200.so` | 974.768 | 65 | **Upstream Open-Source** — SQLite. Kein RE nötig | 0% (0/0) | SQLite native / JNI | [.zip](/downloads/native-libs/libfb_sqlite_3530200.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 6.256 | 6 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (16/16) | Meta **ACS (Anonymous Credential Service)** JNI-Bridge — stellt die VOPRF-API bereit (`initVoprf | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 79.856 | 60 | **Upstream Open-Source** — fbjni (Meta OSS). Kein RE nötig | 21% (45/213) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 30.016 | 1 | **Upstream Open-Source** — fbjni (Meta OSS). Kein RE nötig | 100% (45/45) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4.472 | 2 | **Upstream Open-Source** — Meta OSS. Kein RE nötig | 100% (8/8) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 12.952 | 3 | **Upstream Open-Source** — Meta OSS. Kein RE nötig | 100% (29/29) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 385.840 | 20 | **Upstream Open-Source** — unwindstack (AOSP). Kein RE nötig | 18% (217/1.176) | Native Stack-Unwinding | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2.660.480 | 1 | **Identifiziertes Meta-Framework** — zusammengeführte Singletons inkl. des Tigon-Netzwerktransports. Unten dokumentiert | 43% (3.544/8.278) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 50.952 | 1 | **Upstream Open-Source** — Yoga/Flexbox (OSS). Kein RE nötig | 17% (18/107) | Yoga/Flexbox-Layout-Engine | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8.392 | 3 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (17/17) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 3.704 | 0 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (13/13) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13.672 | 2 | **Upstream Open-Source** — GGML (OSS). Kein RE nötig | 100% (9/9) | GGML Tensor-Ops (On-Device-ML-Kernel) | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13.704 | 2 | **Upstream Open-Source** — GGML (OSS). Kein RE nötig | 100% (9/9) | GGML Tensor-Ops (On-Device-ML-Kernel) | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 44.512 | 1 | **Upstream Open-Source** — giflib. Kein RE nötig | 15% (17/114) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 49.432 | 28 | **Upstream Open-Source** — Google glog. Kein RE nötig | 13% (14/110) | Meta fbjni / C++-Laufzeit-Support | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1.922.752 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 16% (649/3.935) | AR-/ARCore-Grafik-Engine-Bundle | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 13.496 | 5 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (25/25) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12.496 | 7 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (32/32) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 23.648 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (45/45) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 197.176 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (488/488) | Lacrima — Metas clientseitige Error-/Telemetrie (cf | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libminscompiler-jni.so` | 78.592 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 0% (0/0) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libminscompiler-jni.so.zip) |
| `libmobileconfig-jni.so` | 1.127.032 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 24% (699/2.959) | Meta MobileConfig — der AB-Props-/Server-gesteuerte Config-Client (cf | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20.688 | 1 | **WhatsApp/Meta-proprietär** (trivial). Unten reverse-engineered | 26% (9/34) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 12.296 | 9 | **WhatsApp/Meta-proprietär** — niedrigstufige Datei-/Socket-Utilities. Unten reverse-engineered | 100% (27/27) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 365.056 | 21 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (762/762) | Nutzt libsodium + `libwhatsappmerged | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 736.096 | 47 | **Upstream Open-Source** — Opus-Codec. Kein RE nötig | 2% (11/460) | Opus 'mlow' — der Low-Bitrate-Opus-Audiocodec, genutzt von WhatsApp-Anrufen | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 37.280 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (81/81) | Pando GraphQL-Client-Laufzeit (cf | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 112.056 | 12 | **Upstream Open-Source** — Profilo (Meta OSS). Kein RE nötig | 17% (44/265) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 87.528 | 2 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 14% (23/160) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 48.704 | 15 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 4% (4/91) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 15.008 | 13 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 11% (4/35) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 29.352 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 17% (10/60) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 13.008 | 4 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 30% (6/20) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 23.952 | 2 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 34% (20/58) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12.720 | 4 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 21% (6/29) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 193.232 | 12 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 15% (58/388) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 59.048 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 19% (22/113) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 20.608 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 23% (7/31) | Teil von Meta **Profilo** — On-Device-Performance-Tracing/Profiling | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 101.576 | 1 | **WhatsApp/Meta-proprietär** — JNI-Wrapper für den On-Device-semantischen Nachrichtenindex. Unten reverse-engineered | 100% (280/280) | PSI (Private Set Intersection) — datenschutzfreundliche Mengenoperationen | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 745.832 | 85 | **Meta-proprietär** — On-Device-Speech-ML-Laufzeit. Unten reverse-engineered | 33% (546/1.630) | On-Device-Speech-ML (nutzt ExecuTorch) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10.984 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (16/16) | Qualcomm **QNN** (Neural Network) Runtime-Path-Shim — On-Device-NN-Beschleunigung | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 349.200 | 40 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (1.075/1.075) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6.968 | 1 | **Meta-proprietär** — ART-DEX-Verifikations-Patcher (DexTricks). Unten reverse-engineered | 100% (9/9) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `libsimplejni.so` | 47.152 | 100 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 11% (18/164) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 2.069.472 | 182 | **Meta-proprietär** — Smart-Glasses-/Wearable-Calling-Engine (Hera). Unten reverse-engineered | 19% (1.354/7.080) | Smart-Glasses-(AR-Wearable)-Feature-Bundle | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 84.376 | 30 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 13% (17/126) | libsodium (30 Exporte) — das Crypto-Backend, genutzt von `libvoprf-* | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 48.136 | 1 | **Upstream Open-Source** — SQLite JNI. Kein RE nötig | 27% (37/135) | SQLite native / JNI | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 96.264 | 1 | **Upstream Open-Source** — sqlite-vec (OSS). Kein RE nötig | 34% (61/177) | SQLite-Vektor-Erweiterung (sqlite-vec) — On-Device-Vektorsuche (vermutlich für den integrity_a | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 43.432 | 3 | **Upstream Open-Source** — libwebp. Kein RE nötig | 18% (15/83) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 19.336 | 1 | **Identifiziertes Meta-Framework** — Tigon-Netzwerkstack-Telemetrie. Leichtgewichtig; unten dokumentiert | 100% (40/40) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtransparency.so` | 59.960 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (176/176) | Code-Transparency-/Key-Transparency-Native (nutzt libsodium) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 248.480 | 9 | **WhatsApp/Meta-proprietär** — On-Device-"Unity"-Multimodal-KI (Übersetzung + Sprachtranskription). Unten reverse-engineered | 23% (143/619) | Support-/Laufzeitbibliothek (siehe Exporte & Abhängigkeiten unten); Rolle nur aus Name abgeleitet | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvlc.so` | 5.176 | 2 | **Upstream Open-Source** — VLC (OSS). Kein RE nötig | 44% (4/9) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 18.640 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (29/29) | Meta ACS (Anonymous Credential Service) **VOPRF über Ed25519** — libsodium-gestützt | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 17.896 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (26/26) | Schwester-VOPRF über **Ristretto255** (libsodium-gestützt, ACS-JNI) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 16.736 | 46 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (70/70) | WhatsApp Logging-/Essential-Laufzeit-Support | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwa_sandboxed_gifimage.so` | 84.184 | 5 | **Upstream Open-Source** — giflib (sandboxed). Kein RE nötig | 100% (148/148) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libwa_sandboxed_gifimage.so.zip) |
| `libwasafe.so` | 13.184 | 6 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (15/15) | **WASafe** = die native WAFFLE-Integrity-Token-Schicht | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 17.544 | 8 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (27/27) | WASafe-Crypto-Deps — exportiert `WASafeDepsCrypto{InputCreate,InputSetServerPublicKey,InputSe | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 21.832 | 1 | **Upstream Open-Source** — libwebp. Kein RE nötig | 26% (10/39) | Bild-/Media-Codec oder Media-Helper | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 14.143.768 | 290 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 37% (7.451/19.916) | Die Haupt-native-Bibliothek von WhatsApp (42.561 Funktionen) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7.327.584 | 683 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 28% (7.461/26.854) | Zusammengeführter Meta/xplat-Native-Code (683 Exporte), den `libwhatsapp | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1.117.080 | 10 | **Meta-proprietär** — RTC-AV1-Videoencoder. Unten reverse-engineered | 18% (116/642) | WhatsApp-AV1-Encoder (laut native-media-hardening: ein Encoder, nicht auf dem Remote-0-Click-Pfad) | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 205.400 | 28 | **WhatsApp/Meta-proprietär** — On-Device-semantischer Nachrichtenindex für GenAI/Meta-AI. Unten reverse-engineered | 100% (346/346) | PSI (Private Set Intersection) — datenschutzfreundliche Mengenoperationen | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 62.936 | 1 | **Upstream Open-Source** — Yoga (Meta OSS). Kein RE nötig | 59% (106/181) | Yoga/Flexbox-Layout-Engine | [.zip](/downloads/native-libs/libyoga.so.zip) |

---

## 3. Ladereihenfolge und auffällige Gruppierungen

`assets/native_deps.txt` ist WhatsApps eigenes abhängigkeitsgeordnetes Lade-Manifest für native Bibliotheken (reines ASCII, `found`) — der eigene native Loader `dlopen`t jede Bibliothek nach ihren gelisteten Voraussetzungen. Auffällige Gruppierungen nach Feature (`found`-Namen, `inferred` Zweck):

- **On-Device ML / GenAI-Inferenz:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `minscompiler-jni`, `pyspeech`.
- **Crypto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (Key-/Code-Transparency).
- **Integrity / Privacy:** `wasafe` + `wasafedeps` (WA Safe), `ohai` (Private Processing), `pando-client-runtimedefaults-jni` (Argo/pando), `tigon-ue-reporter`, `hiddenapis2`.
- **AR / Hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle5`, `graphicsengine-arengineservices-whatsappservicehost-native` (Ray-Ban Meta Glasses), `unityjni`.
- **Media:** `dav1d` (AV1), `static-webp`/`webpencoder-native`/`wa_sandboxed_gifimage`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`, `wzav1`.
- **Infra:** `superpack` (der `libs.so`-Packer selbst), `fbjni`, `profilo*` (Perf-Tracing), `mobileconfig-jni`, `fb_sqlite`/`sqlitejni`/`sqlitevec`, `whatsappmerged`.

---

## Maintenance

Diese Seite und ihre `.zip`-Downloads werden aus dem `native-libs/`-Katalog des Brains generiert. Nach einem Decompilation-Batch des Brains neu generieren statt händisch zu editieren.
