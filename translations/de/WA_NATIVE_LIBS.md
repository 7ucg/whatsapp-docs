<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp Referenz der nativen Bibliotheken — Full RE Report
**Version:** 2.27.2.2 | **Datum:** 2026-12-31
**Umfang:** Jede native `.so`-Bibliothek, die WhatsApp Android ausliefert, ihre reverse-engineerte Rolle, das Änderungsurteil je Bibliothek für 2.27.2.2 gegenüber 2.26.49.6, Decompilation-Abdeckung und herunterladbarer rekonstruierter Source — generiert aus dem Katalog `native-libs/` des Research archive-Repos

---

## 1. Übersicht

WhatsApp Android 2.27.2.2 liefert **89 native Bibliotheken** aus (entpackt aus dem `superpack` `libs.so` des Consumer-Builds), eine pro unten aufgeführter `lib<name>.so`. Gegenüber 2.26.49.6 (84 Libs): **63 geändert, 20 byte-identisch, 6 neu, 1 entfernt** (`found`, sha256-Vergleich aus `native-libs/research/2.27.2.2/facts.json`). Quelle: `WA-APK-BETA/2.27.2.2/Libs/` (Superpack-Extrakt). **Keine originalen `.so`-Binaries sind in diesem Repo committet oder werden hier verteilt** — sie sind Metas proprietäre, kompilierte Artefakte und im Research archive gitignored. Was über die **Download**-Spalte je Bibliothek herunterladbar *ist*, ist das eigene Material dieses Projekts: die geschriebene Analyse (`info.md`: ELF-Exporte/-Importe/-Strings, abgeleiteter Zweck, Deep-RE-Notizen, wo erfolgt, der Abschnitt `2.27.2.2 delta`), die String-Dumps, Ghidra-Funktionsindizes je Version (`research/<version>/functions.tsv.gz`) und — soweit der Decompilation-Durchgang diese Bibliothek erreicht hat — rekonstruierter/neu geschriebener C-Source sowie rohe Ghidra-Forschungsdaten.

ELF-Fakten (Größe, Exporte, NEEDED, sha256, build-id) sind `found` (direkt von der Binary gelesen mit `nm`/`readelf`/`strings`). Zweck/Rolle ist `inferred` aus Name, Abhängigkeiten, Exporten und Strings, sofern eine Bibliothek nicht ein vollständiges Deep-RE-Write-up hat (Crypto-/Security-Libs: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, die ACS-JNI-Bridge, `libtransparency.so`, `libohai.so`). Die Änderungsurteile für 2.27.2.2 stammen aus den Abschnitten `2.27.2.2 delta` des Forschungsarchivs je Bibliothek: ELF-/`nm`-/`strings`-Diffs sind `found`; das Matching auf Funktionsebene ist fingerprint-basiert (Größe + Callees + Strings), daher überzeichnen hinzugefügte/entfernte Zahlen die tatsächliche Änderung, und das Urteil ist `inferred`, sofern nicht anders vermerkt. Nichts hier ist runtime-`tested`; die gesamte Analyse ist statisch.

| Spalte | Bedeutung |
|---|---|
| Size | Kompilierte `.so`-Größe in Bytes in 2.27.2.2 (ELF, `found`) |
| Exports | Anzahl definierter dynamischer Symbole in 2.27.2.2 (`found`, `facts.json`) |
| Provenance | Upstream Open-Source vs. WhatsApp/Meta-eigen, soweit bestimmt (Research archive-Klassifikation) |
| Coverage (2.26.49.6) | % der Ghidra-Funktionen dieser Bibliothek, die durch restaurierten Source oder den deterministischen Trivial-Funktionsindex abgedeckt sind, **für den 2.26.49.6-Build** (siehe Abschnitt 4). Restaurierter Source wurde nicht auf 2.27.2.2 portiert |
| Purpose | Rolle in einer Zeile, `found` aus einem Deep-RE-Abschnitt oder `inferred` aus Name/Exports/Strings |
| 2.27.2.2 | Änderungsurteil gegenüber 2.26.49.6 mit Größendelta: `identical` (gleiche sha256), `rebuild only`, `minor change`, `substantial change` oder `new` |
| Download | `.zip` mit dem eigenen Write-up + Funktionsindizes + rekonstruiertem Source dieses Projekts für diese Bibliothek (nicht die originale Binary) |

---

## 2. Bibliotheken

| Library | Size | Exports | Provenance | Coverage (2.26.49.6) | Purpose | 2.27.2.2 | Download |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332.904 | 39 | **Meta-modifiziert** — ExoPlayer/HeroPlayer-AV1-Erweiterung um dav1d (`inferred`). Nicht in der Tiefe decompiliert | 100% (886/886) | ExoPlayer/HeroPlayer-AV1-Software-Decode-Erweiterung über libdav1d (GLES + ASurfaceControl-Presenter) | nur Rebuild (+2.320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1.340.456 | 24 | **Upstream Open-Source** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). Kein RE nötig | 100% (1.773/1.773) | SVT-AV1-v4.3.1-AV1-Encoder (Upstream; keine JNI-Exporte, genutzt über die SvtAv1Jni-Natives von libwhatsapp) | kleine Änderung (+2.640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9.952 | 1 | **Upstream Open-Source** — AndroidX (OSS). Kein RE nötig | 100% (14/14) | AndroidX-Path-Iterator-JNI (Path-Segmente, Conic-zu-Quad) für Android < API 34 | identisch | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2.953.064 | 166 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (9.166/9.166) | Meta-SoLoader-zusammengeführtes AR-Bundle (Hermes, IGL, Oboe, libogg, fba_manager-Audiograph) | kleine Änderung (+4.208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1.796.904 | 799 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 42% (2.253/5.302) | Zusammengeführtes AR-Bundle aus Drittanbieter-/Infra-Code (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | kleine Änderung (+104.672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1.802.176 | 38 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 16% (968/5.898) | Meta-AR-Effekte-/ARD-/Segmentierungs-Bundle | kleine Änderung (+5.768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7.268.392 | 1218 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 20% (6.556/33.270) | Meta-Spark/Arfx-AR-Engine-Bundle | wesentliche Änderung (-2.321.248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1.420.120 | 1 | **Identifizierte Meta-Framework/Infra** (Facebook cameracore/onecamera/IGL), keine WhatsApp-Protokolllogik. Kein Crypto. Niedrigere Deep-RE-Priorität | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | Zusammengeführter IGLU-Filter-/OneCamera-Media-Pipeline-Stack (GPU-Filtergraphen, IGLU Script, GL-Kontext-Glue) | neu | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1.707.272 | 6 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-Protokolllogik). Niedrigere Deep-RE-Priorität | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | Meta-Spark-AR-("arfx")-Engine-Shard (nur C++-Exporte, kein JNI_OnLoad) | neu | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68.120 | 343 | **Upstream Open-Source** — Google ARCore SDK. Kein RE nötig | 100% (373/373) | Google-ARCore-SDK-C-API | identisch | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166.040 | 1 | **Meta/WhatsApp-JNI-Glue** über Upstream-libavif (statisch eingebettet). Kein Crypto | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | AVIF-Standbild-Decode/Encode-JNI (bettet libavif ein; decodiert über libdav1d, encodiert über libSvtAv1Enc) | neu | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20.672 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (43/43) | Bloks-GPU-Query-JNI (`inferred` aus dem Namen; nur JNI_OnLoad) | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498.736 | 297 | **Upstream Open-Source** — LLVM libc++. Kein RE nötig | 100% (1.234/1.234) | Geteilte LLVM-libc++-C++-Laufzeit | nur Rebuild (+7.064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263.360 | 1 | **Meta-proprietär** — CVAT-Smart-Trim-Engine-Glue (`inferred`). Keine WhatsApp-Protokolllogik | 100% (949/949) | On-Device-framebasierter Smart-Video-Trim (fbjni-Hybrid + ExecuTorch-Shim; `inferred`) | kleine Änderung (+1.432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98.008 | 14 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (156/156) | Eigenständiger Curve25519-Provider (libsignal-curve25519-API) | identisch | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632.736 | 16 | **Upstream Open-Source** — dav1d (VideoLAN AV1). Kein RE nötig | 100% (948/948) | dav1d-AV1-Videodecoder (VideoLAN) | kleine Änderung (+3.688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45.880 | 3 | **Identifiziertes Meta-Framework** — Tigon-MNS-HTTP/QUIC-Service-Glue. Keine WhatsApp-Protokolllogik | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | JNI-Glue, der Metas Tigon-MNS-HTTP/QUIC-Netzwerkdienst ("DGW") aus einer Java-Konfiguration aufbaut | neu | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261.768 | 12 | **WhatsApp/Meta-proprietär** — WhatsApp Crash/ANR-Infra. Aus Decompile neu abgeleitet (49.6) | 100% (787/787) | WhatsApp-Crash/ANR-Infra-JNI (AbortHooks, SIGQUIT-ANR-Detektor, Apollo, Fixie-Fixes) | kleine Änderung (+2.744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13.473.504 | 22 | **Upstream Open-Source** — PyTorch ExecuTorch (OSS). Kein RE nötig | 100% (10.022/10.022) | PyTorch-ExecuTorch-On-Device-ML-Laufzeit (genutzt von pyspeech, xplat_psi, Transkription, Smart-Trim) | kleine Änderung (+154.176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38.368 | 11 | **Upstream Open-Source** — fbjni base (Meta OSS). Kein RE nötig | 100% (93/93) | Meta-fbjni-Basis / C++-Laufzeit-Support | nur Rebuild (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21.696 | 1 | **Upstream Open-Source** — libyuv (OSS). Kein RE nötig | 100% (47/47) | libyuv-JNI (Bild-/Pixelformat-Helfer) | identisch | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906.032 | 65 | **Upstream Open-Source** — SQLite 3.54.1 (Meta `fb_sqlite_<ver>` rebuild). Kein RE nötig | 100% (2.694/2.694) | SQLite 3.54.1 (Meta-fb_sqlite-Rebuild); Nachfolger von libfb_sqlite_3530200 (3.53.2) | identisch | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5.824 | 6 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (16/16) | Meta-ACS-(Anonymous-Credential-Service)-JNI-Bridge, stellt die VOPRF-API bereit | identisch | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66.608 | 68 | **Upstream Open-Source** — fbjni (Meta OSS). Kein RE nötig | 100% (213/213) | Meta fbjni (C++/JNI-Hilfsschicht) | kleine Änderung (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23.872 | 1 | **Upstream Open-Source** — fbjni (Meta OSS). Kein RE nötig | 100% (45/45) | Meta-fbjni-Kotlin-Support | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4.440 | 2 | **Upstream Open-Source** — Meta OSS. Kein RE nötig | 100% (8/8) | Meta-fbjni-/C++-Laufzeit-Support | identisch | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14.896 | 5 | **Upstream Open-Source** — Meta OSS. Kein RE nötig | 100% (29/29) | Meta-fbjni-/C++-Laufzeit-Support | nur Rebuild (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330.616 | 19 | **Upstream Open-Source** — unwindstack (AOSP). Kein RE nötig | 100% (1.176/1.176) | Natives Stack-Unwinding (AOSP unwindstack) | nur Rebuild (+1.104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2.419.144 | 1 | **Identifiziertes Meta-Framework** — zusammengeführte Singletons inkl. des Tigon-Netzwerktransports. In info.md dokumentiert | 100% (8.278/8.278) | Zusammengeführte Meta-Singletons: Tigon-Netzwerktransport, falco/onefabric-Telemetrie, SQLite-Glue | kleine Änderung (+39.904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47.496 | 1 | **Upstream Open-Source** — Yoga/flexbox (OSS). Kein RE nötig | 100% (107/107) | Yoga/Flexbox-Layout-Engine | identisch | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8.432 | 3 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (17/17) | android_aware_dlopen-Helfer (`inferred` aus Exporten) | nur Rebuild (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5.168 | 3 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (13/13) | Export-lose Support-Lib, von libwhatsapp/librust/libmlock NEEDED; Rolle nur aus dem Namen `inferred` | identisch | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13.224 | 2 | **Upstream Open-Source** — GGML (OSS). Kein RE nötig | 100% (9/9) | GGML-Tensor-Ops (On-Device-ML-Kernel) | identisch | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13.256 | 2 | **Upstream Open-Source** — GGML (OSS). Kein RE nötig | 100% (9/9) | GGML-Tensor-Ops (On-Device-ML-Kernel) | identisch | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38.144 | 1 | **Upstream Open-Source** — giflib. Kein RE nötig | 100% (114/114) | giflib-JNI (GIF-Decode) | nur Rebuild (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42.912 | 27 | **Upstream Open-Source** — Google glog. Kein RE nötig | 100% (110/110) | Google-glog-Logging | nur Rebuild (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1.562.096 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 16% (649/3.935) | Meta-AR-Engine-Services-Host (Expression-Fitting, Modell/Config; nur JNI_OnLoad) | kleine Änderung (-52.704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12.896 | 5 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (25/25) | Meta-Graph-Store-Serialisierungs-Util (`inferred` aus dem Namen) | identisch | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12.760 | 7 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (32/32) | Meta-Graph-Util (Klassen EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken) | nur Rebuild (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22.168 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (45/45) | Hidden-API-bezogener Helfer (`inferred` aus dem Namen; nur JNI_OnLoad) | nur Rebuild (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163.144 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (488/488) | Lacrima — Metas clientseitige Error-/Telemetrie | nur Rebuild (+1.552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42.048 | 1 | **Identifizierte Meta-Framework/Infra** — Startup-Performance-(dextricks)-Page-Locking. Kein Crypto | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | mlock/readahead-Helfer für dextricks-Page-Locking von dex/odex/oat-Mappings (Startup-Performance) | neu | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869.112 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (2.959/2.959) | Meta-MobileConfig-Client (AB-Props / servergesteuerte Config) | kleine Änderung (+10.648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20.440 | 1 | **WhatsApp/Meta-proprietär** (trivial). Reverse-engineered (siehe info.md) | 100% (34/34) | Iterativer Box-Blur über eine Android-Bitmap (JNI) | nur Rebuild (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13.208 | 9 | **WhatsApp/Meta-proprietär** — niedrigstufige Datei-/Socket-Utilities. Reverse-engineered (siehe info.md) | 100% (27/27) | Kleines WhatsApp-Datei-/Socket-Utility-JNI | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303.496 | 22 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) über HPKE (RFC 9180) mit SEV-SNP-Attestierungsverifikation (Private Processing) | kleine Änderung (+4.512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816.536 | 48 | **Upstream Open-Source** — Opus codec. Kein RE nötig | 100% (460/460) | Opus mit dem Low-Bitrate-"mlow"-Modus (Anruf-Audio) | kleine Änderung (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32.968 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (81/81) | Pando-GraphQL-Client-Laufzeit-Defaults-JNI | kleine Änderung (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94.976 | 12 | **Upstream Open-Source** — Profilo (Meta OSS). Kein RE nötig | 100% (265/265) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | kleine Änderung (+1.440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66.784 | 2 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (160/160) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+2.096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47.136 | 15 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (91/91) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14.144 | 13 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (35/35) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26.664 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (60/60) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12.664 | 4 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (20/20) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | identisch | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21.048 | 2 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (58/58) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | kleine Änderung (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12.504 | 4 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (29/29) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148.560 | 8 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (388/388) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | kleine Änderung (+1.544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49.992 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (113/113) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+1.096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19.168 | 1 | **Upstream Open-Source** — Profilo (OSS). Kein RE nötig | 100% (31/31) | Meta-Profilo-On-Device-Performance-Tracing/Profiling | nur Rebuild (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80.512 | 1 | **WhatsApp/Meta-proprietär** — JNI-Wrapper für den On-Device-semantischen Nachrichtenindex. Reverse-engineered (siehe info.md) | 100% (280/280) | JNI-Front-End für den On-Device-semantischen Nachrichtenindex (libxplat_psi) | nur Rebuild (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570.320 | 67 | **Meta-proprietär** — On-Device-Speech-ML-Laufzeit. Reverse-engineered (siehe info.md) | 100% (1.630/1.630) | On-Device-Speech-Modell-Laufzeit (Meta xplat/langtech/pyspeech, ExecuTorch) | kleine Änderung (+2.920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10.680 | 1 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (16/16) | Qualcomm-QNN-Runtime-Path-Shim (On-Device-NN-Beschleunigung) | identisch | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288.072 | 48 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (1.075/1.075) | Meta-QuickPerformanceLogger-(QPL)-Perf-Tracing-Bibliothek | kleine Änderung (+1.456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6.888 | 1 | **Meta-proprietär** — ART-DEX-Verifikations-Patcher (DexTricks). Reverse-engineered (siehe info.md) | 100% (9/9) | ART-DEX-Verifikations-Patcher (DexTricks "RunTime Verification InPainter") | identisch | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6.350.592 | 498 | **WhatsApp/Meta-proprietär** — Rust-cdylib (jni, cxxbridge) mit vendored Crates; Crypto-Verhalten nicht vollständig verifiziert | 100% (26.813/26.819) | Rust-cdylib (jni, cxxbridge): Media-Parser, vesta, Shortcake, vendored Crypto-Crates | wesentliche Änderung (-135.112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10.040 | 4 | **WhatsApp/Meta-proprietär** — Signal-Handler-Multiplexer für die Crash/ANR-Infra. Aus Decompile neu abgeleitet (49.6) | 100% (22/22) | Signal-Handler-Multiplexer für die Crash/ANR-Infra (libessential) | nur Rebuild (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45.488 | 100 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (164/164) | Meta-SimpleJNI-Hilfsschicht (facebook::simplejni), genutzt von Msys-Klassen | nur Rebuild (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1.785.344 | 191 | **Meta-proprietär** — Smart-Glasses-/Wearable-Calling-Engine (Hera). Reverse-engineered (siehe info.md) | 19% (1.354/7.080) | Meta-"Hera"-Wearable-/Smart-Glasses-Calling-Engine | kleine Änderung (+9.248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76.712 | 33 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (126/126) | libsodium — Crypto-Backend, genutzt von libvoprf-* | kleine Änderung (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46.488 | 1 | **Upstream Open-Source** — SQLite JNI. Kein RE nötig | 100% (135/135) | SQLite-JNI | identisch | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86.320 | 1 | **Upstream Open-Source** — sqlite-vec (OSS). Kein RE nötig | 100% (177/177) | sqlite-vec-Vektorsuche-Erweiterung | identisch | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29.072 | 1 | **Upstream Open-Source** — libwebp. Kein RE nötig | 100% (83/83) | libwebp (statischer WebP-Decode, JNI) | nur Rebuild (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16.776 | 1 | **Identifiziertes Meta-Framework** — Tigon-Netzwerkstack-Telemetrie. Leichtgewichtig; in info.md dokumentiert | 100% (40/40) | JNI-Reporter, der "unexpected events" des Tigon-Netzwerkstacks weiterleitet | nur Rebuild (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26.040 | 1 | **WhatsApp/Meta-proprietär** — JNI-Bridge für On-Device-Sprachtranskription. Nicht in der Tiefe decompiliert | n/a (no 2.26.49.6 restoration; new in 2.27.2.2) | JNI-Bridge zwischen On-Device-Sprachtranskription ("SraVaani") und libexecutorch | neu | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50.424 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (176/176) | Code-/Binary-Transparency-Signaturverifizierer (nutzt libsodium) | nur Rebuild (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233.272 | 9 | **WhatsApp/Meta-proprietär** — On-Device-"Unity"-Multimodal-KI (Übersetzung + Sprachtranskription). Reverse-engineered (siehe info.md) | 100% (619/619) | "Unity"-On-Device-Multimodal-KI-JNI (Übersetzung + Sprachtranskription) | nur Rebuild (+1.424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18.320 | 1 | **WhatsApp/Meta-proprietär** — dünner JNI-Shim in `librust.so` `vesta_client_*`. Aus Decompile neu abgeleitet (49.6) | 100% (41/41) | JNI-Shim für VestaClient, leitet in librust `vesta_client_*` weiter (HSM-gestützte Registrierung/Login; `inferred`) | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5.240 | 2 | **Upstream Open-Source** — VLC (OSS). Kein RE nötig | 100% (9/9) | Winziger VLC-abgeleiteter Media-Helfer | identisch | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17.280 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (29/29) | Meta-ACS-VOPRF über Ed25519 (libsodium-gestützt) | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16.632 | 1 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (26/26) | Meta-ACS-VOPRF über Ristretto255 (libsodium-gestützt) | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13.984 | 36 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 100% (70/70) | WhatsApp-nativer Logging-Sink (`wa_log*`-API) | kleine Änderung (-1.648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21.608 | 6 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (15/15) | WASafe — das native Front-End des WAFFLE-Integrity-Tokens | wesentliche Änderung (+8.648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15.384 | 8 | **Vollständig reverse-engineered** (Crypto-/Security-Lib). Kein weiteres RE nötig | 100% (27/27) | WASafe-Crypto-Deps (`WASafeDepsCrypto*`-Exporte) | identisch | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19.088 | 1 | **Upstream Open-Source** — libwebp. Kein RE nötig | 100% (39/39) | libwebp-Encoder-JNI (WebPEncoder) | nur Rebuild (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8.601.656 | 292 | **WhatsApp-proprietär** Hauptbibliothek. Deep-RE-Write-up der Crypto-/Protokollteile plus gezielte Decompile-Neuableitung (49.6); nicht Funktion für Funktion gelesen | 100% (19.916/19.916) | Die native Hauptbibliothek von WhatsApp: JNI-Oberfläche, VoIP-Stack, libsignal-/ML-KEM-Natives, OPAQUE (WES) | kleine Änderung (-88.976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7.645.488 | 730 | **Identifizierte Meta-Framework/Infra** (keine WhatsApp-eigene Protokolllogik). Niedrigere Deep-RE-Priorität | 61% (16.397/26.854) | Zusammengeführter Meta/xplat-Native-Code (mbedtls, liboqs, Key-Transparency-Verifier, Noise, pando/mobileconfig-Glue) | wesentliche Änderung (+258.280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1.118.216 | 10 | **Meta-proprietär** — RTC-AV1-Videoencoder. Reverse-engineered (siehe info.md) | 100% (642/642) | Meta-RTC-AV1-Videoencoder (`wz_encoder_*`) | identisch | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189.320 | 28 | **WhatsApp/Meta-proprietär** — On-Device-semantischer Nachrichtenindex für GenAI/Meta-AI. Reverse-engineered (siehe info.md) | 100% (346/346) | On-Device-semantischer Nachrichtenindex für GenAI / Meta AI (C++-Kern von libpsi) | kleine Änderung (+1.272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67.160 | 1 | **Upstream Open-Source** — Yoga (Meta OSS). Kein RE nötig | 100% (181/181) | Yoga/Flexbox-Layout-Engine (JNI-Binding) | kleine Änderung (+6.272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |

Entfernt in 2.27.2.2 (nicht in der Tabelle oben): siehe Abschnitt 3.5.

---

## 3. 2.27.2.2-Änderungen gegenüber 2.26.49.6

### 3.1 Urteilsübersicht

| Verdict | Libs | Bedeutung |
|---|---:|---|
| identical | 20 | gleiche sha256 wie 2.26.49.6; jede Aussage zu 2.26.49.6 gilt unverändert (`found`) |
| rebuild only | 33 | gleiche Exporte, Importe, NEEDED und Strings; andere Bytes (build-id, BTI/PAC-Property-Note, PLT/Layout, Outlining); statisch keine funktionale Änderung sichtbar (`inferred`) |
| minor change | 26 | kleine additive/geänderte Logik, ein Export-Delta oder ein Bump einer gebündelten Bibliothek; gleiche Rolle |
| substantial change | 4 | sicherheits- oder protokollrelevante Logik geändert oder Inhalt der Bibliothek verschoben |
| new | 6 | nicht in 2.26.49.6 |

Viele geänderte Bibliotheken haben eine AArch64-BTI/PAC-`.note.gnu.property` und `bti c`-PLT-Stubs erhalten (Toolchain-/Hardening-Konfigurationsänderung, `found` in den Deltas je Bibliothek); das allein wird als rebuild only gezählt.

### 3.2 Wesentliche Änderungen

| Library | Was sich geändert hat |
|---|---|
| `libar-bundle5.so` | Codebasis etwa 24% kleiner; Kamera-/IGLU-Filter- und Core-Image-Shader-Code haben dieses Bundle verlassen; libandroid/libfb/libEGL nicht mehr NEEDED; Exporte 293 -> 1.218 |
| `librust.so` | Hatch-Attestation-Verifier verschwunden; Shortcake hat eine Initiator-/PQ-v3-JNI-API mit AAD-Binding und einen neuen Bibliotheksnamen erhalten; 3 JNI-Crates hinzugefügt, 11 einfache Exporte entfernt (538 -> 498 Exporte) |
| `libwasafe.so` | `WASafeSignalsPrepare`-Stub wurde zu einer echten VM-/Emulator-Probe (Systemproperties + Datei-Probes; Klartexte der geprobten Tokens `unknown`); zwei neue String-Decoder; +8.648 B |
| `libwhatsappmerged.so` | Noise-PQ-Hybridprofil, Hatch-Noise-Auth-Labels (v1 -> v2), SEV-Verifier und Chip-Allowlist-/JNI-Interface geändert; +8 `_Z`-Exporte; der Großteil der Funktionsänderungen ist Relinking-Rauschen |

### 3.3 Kleine Änderungen

| Library | Was sich geändert hat |
|---|---|
| `libSvtAv1Enc.so` | etwa 185 von 2.478 internen Encoder-Funktionen unterscheiden sich (~7%); API, Exporte und `v4.3.1` unverändert |
| `libar-bundle2.so` | eine Handvoll Code-Tweaks; eingebetteter Hermes-Polyfill-Blob erwähnt jetzt `WeakSet`; BTI/PAC-Property-Note hinzugefügt |
| `libar-bundle3.so` | libyuv, Yoga (CSS-Grid) und {fmt} (v9 -> v12) gebumpt; +86 Exporte, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, Brotli-Decoder-Abstraktion, manifestgetriebene Domain-Whitelist, neues NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | {fmt}-v9 -> v12-ABI-Bump; Wrapper-Typ des ExecuTorch-Shim-Status geändert |
| `libdav1d.so` | dav1d-1.5.1-Kern; ein zusätzlicher Export `dav1d_meta_set_image_fast_paths`; +3,2 KB Text |
| `libessential.so` | nur Apollo-Änderungen (Framework-Verzeichnis-Pfadmenge, `NO_PATH`-Grund, Record-Version 3 -> 4, `(deleted)`-Behandlung in `scanM`) |
| `libexecutorch.so` | Upstream-artige Bumps: Vulkan-Adreno-/SDPA-Mask-Kernel, Header-Längenprüfungen, eine QNN-Option, `ftruncate` -> `posix_fallocate`; exakter Upstream-Commit unbekannt |
| `libfbjni.so` | additive Überladung `make_jstring(const char*, size_t)`; Interna neu gelinkt |
| `libffsingletonmerged.so` | neues ClockSync-Stamp-Schema (Java-HMAC-SHA256-Stamp entfallen), JNI-Signaturänderungen, eine neue NEEDED-Lib |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, Umbenennung des internen Namespace, Relink |
| `libmobileconfig-jni.so` | additives Exposure-with-Metadata-Logging und ein neuer `MetaConfigSwitchNative`-Decode-Eintrag; Export-Oberfläche und NEEDED unverändert |
| `libohai.so` | +4,5 KB im Attestierungs-/Membership-Verifikationspfad (Proof-Layering, Clock-Skew, Policy-TCB-Bereichsprüfung); OHTTP/HPKE-Kern und 22 JNI-Exporte unverändert |
| `libopus_mlow.so` | +512 B `.text` in den Encode-/Decode-CTL-Pfaden; Absicht unbekannt |
| `libpando-client-runtimedefaults-jni.so` | Parameter-Map-Schreibzugriffe laufen jetzt über `Parameters::mutableMap()` von libwhatsappmerged |
| `libprofilo.so` | nur Build-Config (BTI/PAC, neues PLT-Layout) plus ein ausgelagerter Integer-Formatter; keine Verhaltensänderung gefunden |
| `libprofilo_mmapbuf_buffer_jni.so` | ein hinzugefügtes Header-Setter-artiges JNI-Native und ein atomarer Helfer |
| `libprofilo_stacktrace.so` | BTI/PAC aktiviert; Thread-Name-Trace-Eintrag im Thread-Start des Async-Unwinders hinzugefügt |
| `libpyspeech.so` | `am_fft_context(int, bool)` mit pffft-Pfad, kleine DSP-Helfer (Resampler/RMS/Skalarprodukt), c10/pthreadpool-Refresh; ~+600 B |
| `libqpl.so` | neuer Export `QPL::isMarkerOn(int,int)`; {fmt}-v12-`vformat` gelinkt |
| `libsmartglasses-bundle.so` | additive Logik: sichere Socket-Server-Allowlist, airshield-Auth-Services-JNI-Oberfläche, Camera-Cancel- und Codec-Avatar-Fehlerbehandlung; ~+3,3 KB |
| `libsodium.so` | 33 Exporte (+`crypto_sign_ed25519_verify_detached`); ein Hardening-Guard in der HMAC-SHA-256-Init; Konstanten byte-identisch |
| `libwa_log.so` | zehn `wa_logj_*`-Exporte entfernt; JNI-Log-Pfad in einen Helfer refaktoriert |
| `libwhatsapp.so` | +2 Muse-Call-Signing-Exporte, 5 `WebpUtils`-Natives offenbar nach librust verschoben (`inferred`), 9 doppelte `com_facebook`-Opus-Exporte entfernt; VoIP-/AV1-Änderungen; Code um ~0x23000 verschoben |
| `libxplat_psi.so` | akzententfernender Text-Normalisierer im WordPiece-Vokabularpfad; 582 von 602 Funktionen identisch |
| `libyoga.so` | CSS-Grid- und justify-items/justify-self-JNI-Bindings hinzugefügt |

### 3.4 Neu in 2.27.2.2

| Library | Size | Exports | Rolle (`inferred`, sofern nicht anders vermerkt) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1.420.120 | 1 | SoLoader-Merged-Library-Bundle aus sechs früheren Kamera-/Media-Effect-JNI-Libs (IGL-Kontext/Framebuffer, IGLU-Filter, OneCamera-Pipeline, WhatsApp-Filter-Factory); nur `JNI_OnLoad`, der Rest über `RegisterNatives` |
| `libar-bundle7.so` | 1.707.272 | 6 | Meta-Spark-AR-("arfx")-Engine-Shard; 6 C++-gemanglte Exporte, kein `JNI_OnLoad`; Importe werden aus libar-bundle2/3/5 aufgelöst; von libar-bundle4 NEEDED. Kein Crypto |
| `libavif_utils_wa.so` | 166.040 | 1 | JNI für `AvifDecoder`/`AvifEncoder` (libavif eingebettet, Decode über libdav1d, Encode über libSvtAv1Enc via dlopen); Aufrufer enthalten eine AVIF-Safety-Prüfung vor dem Decode (`inferred`). Kein Crypto, kein Netzwerk |
| `libdgw-tigon-service.so` | 45.880 | 3 | native Hälfte von `com.facebook.tigon.dgw.DGWTigonService`: liest ~40 Java-Config-Felder in eine `MinimalTigonHttpClientConfig`, baut die MNS-Event-Loop und den HTTP/QUIC-Dienst (u. a. QUIC-DSCP/QoS-Einstellungen); Consumer und Business liefern sie aus |
| `libmlock.so` | 42.048 | 1 | nativer Helfer der "mlock optimization" im Startup-Stack: `mlock`/`mlock2` heißer dex/odex/oat-Bereiche unter `RLIMIT_MEMLOCK`, Readahead; 15 Natives via fbjni gebunden; Consumer und Business liefern sie aus |
| `libtranscription_executorch.so` | 26.040 | 1 | JNI-Bridge (Rust-`jni` + C++) für `SraVaaniNatives` (Sprachnachrichten-Transkription): ExecuTorch-`.pte`-Load/Run über einen zur Laufzeit geladenen Shim; Namen encode / decoder-step / joint-step deuten auf ein Transducer-Modell hin (`inferred`) |

### 3.5 Entfernt

| Library | Last size | Status |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82.056 (2.26.49.6) | In 2.27.2.2 nicht ausgeliefert; Grund unbekannt, kein Nachfolger identifiziert (`libgifimage.so` wird weiterhin ausgeliefert, ob sie übernommen hat, ist `unknown`). Ihr Download-Zip und die Forschung bleiben im Stand von 2.26.49.6. |
| `libfb_sqlite_3530200.so` | 974.768 (2.26.36.1) | Seit 2.26.49.6 nicht mehr ausgeliefert; Nachfolger `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, gleiche 65-Export-Menge). Zip bleibt. |
| `libminscompiler-jni.so` | 78.592 (2.26.36.1) | Seit 2.26.49.6 nicht mehr ausgeliefert; Java-`MinsCompilerImpl$Helper` verschwunden, kein Nachfolger gefunden (found-negative). Zip bleibt. |

### 3.6 Byte-identisch zu 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Coverage und Restaurierungsstatus

Die Coverage-Zahlen stammen aus `native-libs/RESTORATION-STATUS.md` des Forschungsarchivs (generiert 2026-12-14) für die **2.26.49.6**-Binaries. Sie wurden **nicht für 2.27.2.2 neu abgeleitet**: restaurierter Source (`<lib>/src/`) und die Zuordnung Funktionsindex-zu-Source sind weiterhin der Stand von 2.26.49.6. Die Ghidra-Funktionsindizes für 2.27.2.2 (`research/2.27.2.2/functions.tsv.gz`) existieren für die 69 geänderten/neuen Libs (die 20 byte-identischen Libs nutzen den Index von 2.26.49.6 weiter), aber es wurde kein Source portiert. Folgen:

- Für die 20 byte-identischen Libs gilt der restaurierte Source unverändert (`found`, gleiche sha256).
- Für neu gebaute/geänderte Libs beschreibt der Source den 2.26.49.6-Build; Adressen und einige Funktionsgrenzen unterscheiden sich (2.27.2.2-Bodies nur dort unverändert, wo das Delta es sagt). 2.26.49.6-Adressen nicht auf 2.27.2.2 abbilden.
- Die 6 neuen Libs haben keinen restaurierten Source und keine Coverage-Zahl; ihre `info.md` ist die ELF-Oberfläche plus ein Write-up im Deep-RE-Stil.

| Measure (2.26.49.6 build, 84 libs with a function dump) | Functions |
|---|---:|
| Functions in the Ghidra dumps | 180.691 |
| Restored/indexed by agents (rewritten C or upstream mapping) | 93.759 (51,9%) |
| Auto-indexed trivial (empty stubs, thin wrappers; deterministic) | 32.764 (18,1%) |
| Open (no source index row) | 54.168 (30,0%) |
| **Coverage** (restored + trivial) | **70,0%** |

Die Summen enthalten `libwa_sandboxed_gifimage.so` (148 Funktionen, in 2.27.2.2 entfernt). Offene Arbeit konzentriert sich auf die Meta-AR-/Grafik-Bundles (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Nenner sind Funktionen im rohen Ghidra-Dump; die TSV-Indizes je Lib listen mehr Zeilen (PLT-Thunks, GOT-Slots). Eine Zeile zählt als abgedeckt, wenn ein `src/*.index.md` ihre Adresse listet; das bedeutet nicht, dass die Rekonstruktion verifiziert ist: Namen, Zwecke und Struct-Layouts sind `inferred`, LOW-Confidence-Zeilen (einschließlich aller ausgelagerten Fragmente <= 64 B) bleiben erhalten, und die Ausgabe ist eine lesbare Rekonstruktion, nicht der Originalsource und nicht rekompilierbar. Open-Source-Engines (dav1d, SQLite, ExecuTorch, ...) sind auf ihre Upstream-Funktion abgebildet, der Upstream-Source ist der lesbare Source. Nichts ist runtime-`tested`.

---

## 5. Ladereihenfolge und auffällige Gruppierungen

`assets/native_deps.txt` ist WhatsApps eigenes abhängigkeitsgeordnetes Lade-Manifest für native Bibliotheken (reines ASCII, `found`); der eigene native Loader `dlopen`t jede Bibliothek nach ihren gelisteten Voraussetzungen. Auffällige Gruppierungen nach Feature (`found`-Namen, `inferred` Zweck):

- **On-Device ML / GenAI-Inferenz:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `pyspeech`, `transcription_executorch` (neu), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Crypto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (Key-/Code-Transparency), vendored Rust-Crypto-Crates in `rust`, `whatsappmerged` (mbedtls/liboqs).
- **Integrity / Privacy:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` ist die wesentliche Änderung in diesem Build), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Netzwerk (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (neu), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / Kamera / Hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` neu), `graphicsengine-arengineservices-whatsappservicehost-native` (Ray-Ban Meta Glasses), `smartglasses-bundle`.
- **Media:** `dav1d` (AV1-Decode), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (AV1-Encode), `avif_utils_wa` (neu), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Startup-/Crash-Infra:** `mlock` (neu), `rtvip`, `essential` + `sigmux` (Crash/ANR), `qpl`, `profilo*` (Perf-Tracing), `force_dlopen`, `fortify`.
- **Infra:** `superpack` (der `libs.so`-Packer selbst), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Maintenance

Diese Seite und ihre `.zip`-Downloads werden aus dem `native-libs/`-Katalog des Forschungsarchivs von `Tools/docs-export/gen_native_libs_page.py` (Research archive-Repo) generiert. Nach einem Decompilation-Batch des Forschungsarchivs oder einem Versions-Refresh neu generieren statt händisch zu editieren. Zips entfernter Bibliotheken bleiben unverändert.
