<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp Referência de Bibliotecas Nativas — Full RE Report
**Versão:** 2.27.2.2 | **Data:** 2026-12-31
**Escopo:** Toda biblioteca nativa `.so` que o WhatsApp Android distribui, seu papel obtido por engenharia reversa, o veredito de mudança da 2.27.2.2 por biblioteca em relação à 2.26.49.6, a cobertura de descompilação e o código-fonte reconstruído para download — gerado a partir do catálogo `native-libs/` do repositório research archive

---

## 1. Visão geral

O WhatsApp Android 2.27.2.2 distribui **89 bibliotecas nativas** (descompactadas do `libs.so` do `superpack` do build consumer), uma por cada `lib<name>.so` listada abaixo. Em relação à 2.26.49.6 (84 libs): **63 alteradas, 20 idênticas byte a byte, 6 novas, 1 removida** (`found`, comparação sha256 a partir de `native-libs/research/2.27.2.2/facts.json`). Fonte: `WA-APK-BETA/2.27.2.2/Libs/` (extração do superpack). **Nenhum binário `.so` original é versionado neste repositório nem distribuído aqui** — são artefatos proprietários e compilados da Meta, e estão no gitignore do research archive. O que é baixável por biblioteca (via a coluna **Download**) é material próprio deste projeto: a análise escrita (`info.md`: exports/imports/strings do ELF, propósito inferido, notas de Deep-RE onde feito, a seção `2.27.2.2 delta`), os dumps de strings, os índices de funções do Ghidra por versão (`research/<version>/functions.tsv.gz`) e — onde a passagem de descompilação alcançou aquela biblioteca — código-fonte C reconstruído/reescrito e dados brutos de pesquisa do Ghidra.

Os fatos do ELF (tamanho, exports, NEEDED, sha256, build-id) são `found` (lidos diretamente do binário com `nm`/`readelf`/`strings`). Propósito/papel é `inferred` a partir do nome, dependências, exports e strings, exceto quando uma biblioteca tem um relatório Deep-RE (bibliotecas de cripto/segurança: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, a ponte JNI do ACS, `libtransparency.so`, `libohai.so`). Os vereditos de mudança da 2.27.2.2 vêm das seções `2.27.2.2 delta` por biblioteca do research archive: os diffs de ELF/`nm`/`strings` são `found`; a correspondência em nível de função é baseada em fingerprint (tamanho + callees + strings), então as contagens de adicionadas/removidas superestimam a mudança real e o veredito é `inferred`, salvo indicação em contrário. Nada aqui é `tested` em runtime; toda a análise é estática.

| Coluna | Significado |
|---|---|
| Size | Tamanho do `.so` compilado em bytes na 2.27.2.2 (ELF, `found`) |
| Exports | Contagem de símbolos dinâmicos definidos na 2.27.2.2 (`found`, `facts.json`) |
| Provenance | Open-source upstream vs. personalizado da WhatsApp/Meta, onde determinado (classificação do research archive) |
| Coverage (2.26.49.6) | % das funções do Ghidra desta biblioteca cobertas por código-fonte restaurado ou pelo índice determinístico de funções triviais, **para o build 2.26.49.6** (ver seção 4). O código-fonte restaurado não foi portado para a 2.27.2.2 |
| Purpose | Papel em uma linha, `found` a partir de uma seção Deep-RE ou `inferred` a partir de nome/exports/strings |
| 2.27.2.2 | Veredito de mudança vs 2.26.49.6 com delta de tamanho: `identical` (mesmo sha256), `rebuild only`, `minor change`, `substantial change` ou `new` (exibidos traduzidos na tabela: idêntica, apenas rebuild, mudança menor, mudança substancial, nova) |
| Download | `.zip` da análise própria deste projeto + índices de funções + código-fonte reconstruído para aquela biblioteca (não o binário original) |

---

## 2. Bibliotecas

| Library | Size | Exports | Provenance | Coverage (2.26.49.6) | Purpose | 2.27.2.2 | Download |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **Modificada pela Meta** — extensão AV1 do ExoPlayer/HeroPlayer em torno do dav1d (`inferred`). Não descompilada em profundidade | 100% (886/886) | Extensão de decodificação AV1 por software do ExoPlayer/HeroPlayer sobre a libdav1d (apresentador GLES + ASurfaceControl) | apenas rebuild (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **Open-source upstream** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). Não precisa de RE | 100% (1,773/1,773) | Codificador AV1 SVT-AV1 v4.3.1 (upstream; sem exports JNI, usado via os natives SvtAv1Jni da libwhatsapp) | mudança menor (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **Open-source upstream** — AndroidX (OSS). Não precisa de RE | 100% (14/14) | JNI do iterador de Path do AndroidX (segmentos de Path, cônica-para-quadrática) para Android < API 34 | idêntica | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (9,166/9,166) | Pacote AR mesclado pelo SoLoader da Meta (Hermes, IGL, Oboe, libogg, grafo de áudio fba_manager) | mudança menor (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 42% (2,253/5,302) | Pacote AR mesclado de código de terceiros/infra (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | mudança menor (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 16% (968/5,898) | Pacote de efeitos AR / ARD / segmentação da Meta | mudança menor (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 20% (6,556/33,270) | Pacote do motor AR Meta Spark/Arfx | mudança substancial (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **Framework/infra da Meta identificado** (Facebook cameracore/onecamera/IGL), não é lógica de protocolo do WhatsApp. Sem cripto. Prioridade de deep-RE menor | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | Pilha mesclada de filtros IGLU / pipeline de mídia OneCamera (grafos de filtros em GPU, IGLU Script, cola de contexto GL) | nova | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **Framework/infra da Meta identificado** (não é lógica de protocolo do WhatsApp). Prioridade de deep-RE menor | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | Shard do motor Meta Spark AR ("arfx") (apenas exports C++, sem JNI_OnLoad) | nova | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Open-source upstream** — Google ARCore SDK. Não precisa de RE | 100% (373/373) | API C do SDK Google ARCore | idêntica | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **Cola JNI Meta/WhatsApp** sobre a libavif upstream (embutida estaticamente). Sem cripto | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | JNI de decodificação/codificação de imagem estática AVIF (embute a libavif; decodifica via libdav1d, codifica via libSvtAv1Enc) | nova | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (43/43) | JNI de consulta de GPU do Bloks (`inferred` pelo nome; apenas JNI_OnLoad) | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **Open-source upstream** — LLVM libc++. Não precisa de RE | 100% (1,234/1,234) | Runtime C++ compartilhado LLVM libc++ | apenas rebuild (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **Proprietária da Meta** — cola do motor de smart-trim CVAT (`inferred`). Não é lógica de protocolo do WhatsApp | 100% (949/949) | Smart trim de vídeo on-device baseado em frames (híbrido fbjni + shim ExecuTorch; `inferred`) | mudança menor (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (156/156) | Provedor Curve25519 autônomo (API curve25519 do libsignal) | idêntica | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **Open-source upstream** — dav1d (VideoLAN AV1). Não precisa de RE | 100% (948/948) | Decodificador de vídeo AV1 dav1d (VideoLAN) | mudança menor (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **Framework da Meta identificado** — cola do serviço HTTP/QUIC Tigon MNS. Não é lógica de protocolo do WhatsApp | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | Cola JNI que constrói o serviço de rede HTTP/QUIC Tigon MNS ("DGW") da Meta a partir de uma config Java | nova | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **Proprietária WhatsApp/Meta** — infra de crash/ANR do WhatsApp. Rederivada da descompilação (49.6) | 100% (787/787) | JNI da infra de crash/ANR do WhatsApp (AbortHooks, detector de ANR via SIGQUIT, Apollo, correções Fixie) | mudança menor (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **Open-source upstream** — PyTorch ExecuTorch (OSS). Não precisa de RE | 100% (10,022/10,022) | Runtime de ML on-device ExecuTorch do PyTorch (usado por pyspeech, xplat_psi, transcrição, smart-trim) | mudança menor (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **Open-source upstream** — fbjni base (Meta OSS). Não precisa de RE | 100% (93/93) | Base fbjni da Meta / suporte de runtime C++ | apenas rebuild (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **Open-source upstream** — libyuv (OSS). Não precisa de RE | 100% (47/47) | JNI da libyuv (helper de imagem/formato de pixel) | idêntica | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **Open-source upstream** — SQLite 3.54.1 (rebuild `fb_sqlite_<ver>` da Meta). Não precisa de RE | 100% (2,694/2,694) | SQLite 3.54.1 (rebuild fb_sqlite da Meta); sucessora de libfb_sqlite_3530200 (3.53.2) | idêntica | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (16/16) | Ponte JNI do ACS (Anonymous Credential Service) da Meta — expõe a API VOPRF | idêntica | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **Open-source upstream** — fbjni (Meta OSS). Não precisa de RE | 100% (213/213) | fbjni da Meta (camada auxiliar C++/JNI) | mudança menor (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **Open-source upstream** — fbjni (Meta OSS). Não precisa de RE | 100% (45/45) | Suporte Kotlin do fbjni da Meta | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **Open-source upstream** — Meta OSS. Não precisa de RE | 100% (8/8) | fbjni da Meta / suporte de runtime C++ | idêntica | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **Open-source upstream** — Meta OSS. Não precisa de RE | 100% (29/29) | fbjni da Meta / suporte de runtime C++ | apenas rebuild (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **Open-source upstream** — unwindstack (AOSP). Não precisa de RE | 100% (1,176/1,176) | Desenrolamento (unwinding) de pilha nativa (AOSP unwindstack) | apenas rebuild (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **Framework da Meta identificado** — singletons mesclados incl. o transporte de rede Tigon. Documentado no info.md | 100% (8,278/8,278) | Singletons mesclados da Meta: transporte de rede Tigon, telemetria falco/onefabric, cola SQLite | mudança menor (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **Open-source upstream** — Yoga/flexbox (OSS). Não precisa de RE | 100% (107/107) | Motor de layout Yoga/flexbox | idêntica | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (17/17) | Helpers de android_aware_dlopen (`inferred` pelos exports) | apenas rebuild (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (13/13) | Biblioteca de suporte sem exports, NEEDED por libwhatsapp/librust/libmlock; papel `inferred` apenas pelo nome | idêntica | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **Open-source upstream** — GGML (OSS). Não precisa de RE | 100% (9/9) | Operações de tensor GGML (kernels de ML on-device) | idêntica | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **Open-source upstream** — GGML (OSS). Não precisa de RE | 100% (9/9) | Operações de tensor GGML (kernels de ML on-device) | idêntica | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **Open-source upstream** — giflib. Não precisa de RE | 100% (114/114) | JNI da giflib (decodificação GIF) | apenas rebuild (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **Open-source upstream** — Google glog. Não precisa de RE | 100% (110/110) | Logging Google glog | apenas rebuild (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 16% (649/3,935) | Host de serviços do motor AR da Meta (expression fitting, modelo/config; apenas JNI_OnLoad) | mudança menor (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (25/25) | Utilitário de serialização do graph-store da Meta (`inferred` pelo nome) | idêntica | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (32/32) | Utilitário de grafo da Meta (classes EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken) | apenas rebuild (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (45/45) | Helper relacionado a Hidden-API (`inferred` pelo nome; apenas JNI_OnLoad) | apenas rebuild (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (488/488) | Lacrima — telemetria/erro do lado cliente da Meta | apenas rebuild (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **Framework/infra da Meta identificado** — bloqueio de páginas (dextricks) para desempenho de inicialização. Sem cripto | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | Helper de mlock/readahead para o bloqueio de páginas dextricks de mapeamentos dex/odex/oat (desempenho de inicialização) | nova | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (2,959/2,959) | Cliente MobileConfig da Meta (AB props / config server-driven) | mudança menor (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **Proprietária WhatsApp/Meta** (trivial). Reconstruída por engenharia reversa (ver info.md) | 100% (34/34) | Box-blur iterativo sobre um Bitmap Android (JNI) | apenas rebuild (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **Proprietária WhatsApp/Meta** — utilitários de arquivo/socket de baixo nível. Reconstruída por engenharia reversa (ver info.md) | 100% (27/27) | Pequeno JNI utilitário de arquivo/socket do WhatsApp | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) sobre HPKE (RFC 9180) com verificação de atestação SEV-SNP (Private Processing) | mudança menor (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **Open-source upstream** — Opus codec. Não precisa de RE | 100% (460/460) | Opus com o modo de baixo bitrate "mlow" (áudio de chamadas) | mudança menor (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (81/81) | JNI dos padrões de runtime do cliente GraphQL Pando | mudança menor (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **Open-source upstream** — Profilo (Meta OSS). Não precisa de RE | 100% (265/265) | Rastreamento/profiling de desempenho on-device Profilo da Meta | mudança menor (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (160/160) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (91/91) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (35/35) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (60/60) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (20/20) | Rastreamento/profiling de desempenho on-device Profilo da Meta | idêntica | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (58/58) | Rastreamento/profiling de desempenho on-device Profilo da Meta | mudança menor (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (29/29) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (388/388) | Rastreamento/profiling de desempenho on-device Profilo da Meta | mudança menor (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (113/113) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **Open-source upstream** — Profilo (OSS). Não precisa de RE | 100% (31/31) | Rastreamento/profiling de desempenho on-device Profilo da Meta | apenas rebuild (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **Proprietária WhatsApp/Meta** — wrapper JNI para o índice semântico de mensagens on-device. Reconstruída por engenharia reversa (ver info.md) | 100% (280/280) | Front-end JNI para o índice semântico de mensagens on-device (libxplat_psi) | apenas rebuild (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **Proprietária da Meta** — runtime de ML de fala on-device. Reconstruída por engenharia reversa (ver info.md) | 100% (1,630/1,630) | Runtime de modelo de fala on-device (Meta xplat/langtech/pyspeech, ExecuTorch) | mudança menor (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (16/16) | Shim de caminho de runtime QNN da Qualcomm (aceleração de NN on-device) | idêntica | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (1,075/1,075) | Biblioteca de rastreamento de desempenho QuickPerformanceLogger (QPL) da Meta | mudança menor (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **Proprietária da Meta** — patcher de verificação DEX do ART (DexTricks). Reconstruída por engenharia reversa (ver info.md) | 100% (9/9) | Patcher de verificação DEX do ART (DexTricks "RunTime Verification InPainter") | idêntica | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **Proprietária WhatsApp/Meta** — cdylib Rust (jni, cxxbridge) com crates vendorizados; comportamento de cripto não totalmente verificado | 100% (26,813/26,819) | cdylib Rust (jni, cxxbridge): parsers de mídia, vesta, Shortcake, crates de cripto vendorizados | mudança substancial (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **Proprietária WhatsApp/Meta** — multiplexador de signal handlers da infra de crash/ANR. Rederivada da descompilação (49.6) | 100% (22/22) | Multiplexador de signal handlers da infra de crash/ANR (libessential) | apenas rebuild (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (164/164) | Camada auxiliar SimpleJNI da Meta (facebook::simplejni), usada por classes Msys | apenas rebuild (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **Proprietária da Meta** — motor de chamadas para óculos inteligentes/wearables (Hera). Reconstruída por engenharia reversa (ver info.md) | 19% (1,354/7,080) | Motor de chamadas "Hera" da Meta para wearables/óculos inteligentes | mudança menor (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (126/126) | libsodium — backend de cripto usado por libvoprf-* | mudança menor (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **Open-source upstream** — SQLite JNI. Não precisa de RE | 100% (135/135) | SQLite JNI | idêntica | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **Open-source upstream** — sqlite-vec (OSS). Não precisa de RE | 100% (177/177) | Extensão de busca vetorial sqlite-vec | idêntica | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **Open-source upstream** — libwebp. Não precisa de RE | 100% (83/83) | libwebp (decodificação WebP estática, JNI) | apenas rebuild (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **Framework da Meta identificado** — telemetria da pilha de rede Tigon. Leve; documentado no info.md | 100% (40/40) | Reporter JNI que encaminha os "unexpected events" da pilha de rede Tigon | apenas rebuild (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **Proprietária WhatsApp/Meta** — ponte JNI para transcrição de voz on-device. Não descompilada em profundidade | n/d (sem restauração da 2.26.49.6; nova na 2.27.2.2) | Ponte JNI entre a transcrição de voz on-device ("SraVaani") e a libexecutorch | nova | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (176/176) | Verificador de assinatura de transparência de código/binário (usa libsodium) | apenas rebuild (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **Proprietária WhatsApp/Meta** — IA multimodal "Unity" on-device (tradução + transcrição de voz). Reconstruída por engenharia reversa (ver info.md) | 100% (619/619) | JNI da IA multimodal "Unity" on-device (tradução + transcrição de voz) | apenas rebuild (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **Proprietária WhatsApp/Meta** — shim JNI fino para `vesta_client_*` da `librust.so`. Rederivada da descompilação (49.6) | 100% (41/41) | Shim JNI do VestaClient que encaminha para `vesta_client_*` da librust (register/login com HSM; `inferred`) | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **Open-source upstream** — VLC (OSS). Não precisa de RE | 100% (9/9) | Pequeno helper de mídia derivado do VLC | idêntica | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (29/29) | VOPRF do ACS da Meta sobre Ed25519 (com backend libsodium) | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (26/26) | VOPRF do ACS da Meta sobre Ristretto255 (com backend libsodium) | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 100% (70/70) | Sink de logging nativo do WhatsApp (API `wa_log*`) | mudança menor (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (15/15) | WASafe — o front-end nativo do token de integridade WAFFLE | mudança substancial (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **Totalmente reconstruída por engenharia reversa** (biblioteca de cripto/segurança). Sem necessidade de mais RE | 100% (27/27) | Dependências de cripto do WASafe (exports `WASafeDepsCrypto*`) | idêntica | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **Open-source upstream** — libwebp. Não precisa de RE | 100% (39/39) | JNI do codificador libwebp (WebPEncoder) | apenas rebuild (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | **Proprietária do WhatsApp** — biblioteca principal. Write-up Deep-RE das partes de cripto/protocolo mais rederivação direcionada da descompilação (49.6); não lida função por função | 100% (19,916/19,916) | A principal biblioteca nativa do WhatsApp: superfície JNI, pilha VoIP, natives de libsignal/ML-KEM, OPAQUE (WES) | mudança menor (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **Framework/infra da Meta identificado** (não é lógica de protocolo própria do WhatsApp). Prioridade de deep-RE menor | 61% (16,397/26,854) | Código nativo mesclado Meta/xplat (mbedtls, liboqs, verificador de key-transparency, Noise, cola pando/mobileconfig) | mudança substancial (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **Proprietária da Meta** — codificador de vídeo AV1 do RTC. Reconstruída por engenharia reversa (ver info.md) | 100% (642/642) | Codificador de vídeo AV1 do RTC da Meta (`wz_encoder_*`) | idêntica | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **Proprietária WhatsApp/Meta** — índice semântico de mensagens on-device para GenAI/Meta-AI. Reconstruída por engenharia reversa (ver info.md) | 100% (346/346) | Índice semântico de mensagens on-device para GenAI / Meta AI (núcleo C++ da libpsi) | mudança menor (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **Open-source upstream** — Yoga (Meta OSS). Não precisa de RE | 100% (181/181) | Motor de layout Yoga/flexbox (binding JNI) | mudança menor (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |

Removida na 2.27.2.2 (não está na tabela acima): ver seção 3.5.

---

## 3. Mudanças da 2.27.2.2 vs 2.26.49.6

### 3.1 Resumo dos vereditos

| Veredito | Libs | Significado |
|---|---:|---|
| idêntica | 20 | mesmo sha256 da 2.26.49.6; toda afirmação sobre a 2.26.49.6 vale sem alteração (`found`) |
| apenas rebuild | 33 | mesmos exports, imports, NEEDED e strings; bytes diferentes (build-id, nota de propriedade BTI/PAC, PLT/layout, outlining); nenhuma mudança funcional visível estaticamente (`inferred`) |
| mudança menor | 26 | lógica pequena adicionada/editada, delta de export ou atualização de biblioteca embutida; mesmo papel |
| mudança substancial | 4 | lógica relevante para segurança ou protocolo mudou, ou o conteúdo da biblioteca foi movido |
| nova | 6 | não existia na 2.26.49.6 |

Muitas bibliotecas alteradas ganharam uma `.note.gnu.property` AArch64 BTI/PAC e stubs PLT `bti c` (mudança de toolchain/configuração de hardening, `found` nos deltas por biblioteca); isso por si só conta como apenas rebuild.

### 3.2 Mudanças substanciais

| Library | O que mudou |
|---|---|
| `libar-bundle5.so` | base de código cerca de 24% menor; código de filtros de câmera/IGLU e shaders Core Image saiu deste pacote; libandroid/libfb/libEGL não são mais NEEDED; exports 293 -> 1,218 |
| `librust.so` | verificador de atestação hatch removido; Shortcake ganhou API JNI de initiator/PQ-v3 com binding de AAD e um novo nome de biblioteca; 3 crates JNI adicionados, 11 exports simples removidos (538 -> 498 exports) |
| `libwasafe.so` | o stub `WASafeSignalsPrepare` virou um probe real de VM/emulador (propriedades de sistema + probes de arquivo; plaintexts de token sondados `unknown`); dois novos decodificadores de string; +8,648 B |
| `libwhatsappmerged.so` | perfil híbrido Noise PQ, labels noise-auth do hatch (v1 -> v2), verificador SEV e allowlist de chips/interface JNI mudaram; +8 exports `_Z`; a maior parte da rotatividade de funções é ruído de relink |

### 3.3 Mudanças menores

| Library | O que mudou |
|---|---|
| `libSvtAv1Enc.so` | cerca de 185 de 2,478 funções internas do codificador diferem (~7%); API, exports e `v4.3.1` inalterados |
| `libar-bundle2.so` | punhado de ajustes de código; o blob de polyfill Hermes embutido agora menciona `WeakSet`; nota de propriedade BTI/PAC adicionada |
| `libar-bundle3.so` | libyuv, Yoga (CSS grid) e {fmt} (v9 -> v12) atualizados; +86 exports, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, abstração do decodificador Brotli, whitelist de domínios orientada por manifesto, novo NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | bump de ABI do {fmt} v9 -> v12; tipo wrapper de estado do shim ExecuTorch mudou |
| `libdav1d.so` | núcleo dav1d 1.5.1; um export extra `dav1d_meta_set_image_fast_paths`; +3.2 KB de texto |
| `libessential.so` | apenas mudanças no Apollo (conjunto de caminhos do framework-dir, motivo `NO_PATH`, versão de registro 3 -> 4, tratamento de `(deleted)` em `scanM`) |
| `libexecutorch.so` | atualizações no estilo upstream: kernels Vulkan Adreno/SDPA-mask, checagens de tamanho de header, uma opção QNN, `ftruncate` -> `posix_fallocate`; commit upstream exato desconhecido |
| `libfbjni.so` | overload aditivo `make_jstring(const char*, size_t)`; internals relinkados |
| `libffsingletonmerged.so` | novo esquema de stamp do ClockSync (stamp HMAC-SHA256 em Java removido), mudanças de assinatura JNI, uma nova lib NEEDED |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, renomeação de namespace interno, relink |
| `libmobileconfig-jni.so` | logging aditivo de exposure-with-metadata e uma nova entrada de decodificação `MetaConfigSwitchNative`; superfície de exports e NEEDED inalterados |
| `libohai.so` | +4.5 KB no caminho de verificação de atestação/membership (camadas de prova, clock-skew, checagem de faixa TCB da policy); núcleo OHTTP/HPKE e os 22 exports JNI inalterados |
| `libopus_mlow.so` | +512 B de `.text` nos caminhos CTL de encode/decode; intenção desconhecida |
| `libpando-client-runtimedefaults-jni.so` | escritas no parameter-map agora passam por `Parameters::mutableMap()` da libwhatsappmerged |
| `libprofilo.so` | apenas configuração de build (BTI/PAC, novo layout de PLT) mais um formatador de inteiros outlined; nenhuma mudança de comportamento encontrada |
| `libprofilo_mmapbuf_buffer_jni.so` | um native JNI adicionado semelhante a setter de header e um helper atômico |
| `libprofilo_stacktrace.so` | BTI/PAC habilitado; entrada de trace com nome de thread adicionada no início da thread do async-unwinder |
| `libpyspeech.so` | `am_fft_context(int, bool)` com caminho pffft, pequenos helpers de DSP (resampler/RMS/produto escalar), atualização de c10/pthreadpool; ~+600 B |
| `libqpl.so` | novo export `QPL::isMarkerOn(int,int)`; `vformat` do {fmt} v12 linkado |
| `libsmartglasses-bundle.so` | lógica aditiva: allowlist de socket-server seguro, superfície JNI de auth-services do airshield, tratamento de falhas de camera-cancel e codec-avatar; ~+3.3 KB |
| `libsodium.so` | 33 exports (+`crypto_sign_ed25519_verify_detached`); uma guarda de hardening no init do HMAC-SHA-256; constantes idênticas byte a byte |
| `libwa_log.so` | dez exports `wa_logj_*` removidos; caminho de log JNI refatorado em um único helper |
| `libwhatsapp.so` | +2 exports de assinatura de chamada Muse, 5 natives de `WebpUtils` aparentemente movidos para a librust (`inferred`), 9 exports Opus `com_facebook` duplicados removidos; edições de VoIP/AV1; código realocado em ~0x23000 |
| `libxplat_psi.so` | normalizador de texto que remove acentos no caminho do vocabulário WordPiece; 582 de 602 funções idênticas |
| `libyoga.so` | bindings JNI de CSS-grid e justify-items/justify-self adicionados |

### 3.4 Novas na 2.27.2.2

| Library | Size | Exports | Papel (`inferred` salvo indicação) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | Pacote mesclado pelo SoLoader de seis antigas libs JNI de câmera/efeitos de mídia (contexto/frame buffer IGL, filtro IGLU, pipeline OneCamera, fábrica de filtros do WhatsApp); apenas `JNI_OnLoad`, o resto via `RegisterNatives` |
| `libar-bundle7.so` | 1,707,272 | 6 | Shard do motor Meta Spark AR ("arfx"); 6 exports com mangling C++, sem `JNI_OnLoad`; imports resolvidos a partir de libar-bundle2/3/5; NEEDED pela libar-bundle4. Sem cripto |
| `libavif_utils_wa.so` | 166,040 | 1 | JNI para `AvifDecoder`/`AvifEncoder` (libavif embutida, decodificação via libdav1d, codificação via libSvtAv1Enc por dlopen); os chamadores incluem uma checagem de segurança AVIF pré-decodificação (`inferred`). Sem cripto, sem rede |
| `libdgw-tigon-service.so` | 45,880 | 3 | metade nativa de `com.facebook.tigon.dgw.DGWTigonService`: lê ~40 campos de config Java para um `MinimalTigonHttpClientConfig`, constrói o event loop MNS e o serviço HTTP/QUIC (incluindo configurações QUIC DSCP/QoS); distribuída no consumer e no Business |
| `libmlock.so` | 42,048 | 1 | helper nativo da "mlock optimization" na pilha de inicialização: `mlock`/`mlock2` de faixas quentes de dex/odex/oat sob `RLIMIT_MEMLOCK`, readahead; 15 natives vinculados via fbjni; distribuída no consumer e no Business |
| `libtranscription_executorch.so` | 26,040 | 1 | ponte JNI (Rust `jni` + C++) para `SraVaaniNatives` (transcrição de mensagens de voz): carga/execução de `.pte` do ExecuTorch via um shim carregado em runtime; os nomes encode / decoder-step / joint-step sugerem um modelo transducer (`inferred`) |

### 3.5 Removidas

| Library | Último tamanho | Status |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | Não distribuída na 2.27.2.2; motivo desconhecido, nenhuma sucessora identificada (`libgifimage.so` continua distribuída, se ela assumiu o papel é `unknown`). Seu zip de download e a pesquisa permanecem como o estado da 2.26.49.6. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | Não distribuída desde a 2.26.49.6; sucessora `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, mesmo conjunto de 65 exports). O zip permanece. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | Não distribuída desde a 2.26.49.6; `MinsCompilerImpl$Helper` em Java removido, nenhuma sucessora encontrada (found-negative). O zip permanece. |

### 3.6 Idênticas byte a byte à 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Cobertura e status da restauração

Os números de cobertura vêm do `native-libs/RESTORATION-STATUS.md` do research archive (gerado em 2026-12-14) para os binários da **2.26.49.6**. Eles **não foram rederivados para a 2.27.2.2**: o código-fonte restaurado (`<lib>/src/`) e o mapeamento índice-de-função-para-código-fonte continuam sendo o estado da 2.26.49.6. Os índices de funções do Ghidra da 2.27.2.2 (`research/2.27.2.2/functions.tsv.gz`) existem para as 69 libs alteradas/novas (as 20 libs idênticas byte a byte reutilizam o índice da 2.26.49.6), mas nenhum código-fonte foi portado. Consequências:

- Para as 20 libs idênticas byte a byte, o código-fonte restaurado se aplica como está (`found`, mesmo sha256).
- Para libs reconstruídas/alteradas, o código-fonte descreve o build 2.26.49.6; endereços e alguns limites de função diferem (corpos da 2.27.2.2 inalterados apenas onde o delta diz). Não mapeie endereços da 2.26.49.6 para a 2.27.2.2.
- As 6 libs novas não têm código-fonte restaurado nem número de cobertura; seu `info.md` é a superfície ELF mais um write-up no estilo Deep-RE.

| Medida (build 2.26.49.6, 84 libs com dump de funções) | Funções |
|---|---:|
| Funções nos dumps do Ghidra | 180,691 |
| Restauradas/indexadas por agentes (C reescrito ou mapeamento upstream) | 93,759 (51.9%) |
| Triviais auto-indexadas (stubs vazios, wrappers finos; determinístico) | 32,764 (18.1%) |
| Abertas (sem linha de índice de código-fonte) | 54,168 (30.0%) |
| **Cobertura** (restauradas + triviais) | **70.0%** |

Os totais incluem `libwa_sandboxed_gifimage.so` (148 funções, removida na 2.27.2.2). O trabalho em aberto se concentra nos pacotes AR/gráficos da Meta (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Os denominadores são funções no dump bruto do Ghidra; os índices TSV por lib listam mais linhas (thunks PLT, slots GOT). Uma linha conta como coberta quando um `src/*.index.md` lista seu endereço; isso não significa que a reconstrução esteja verificada: nomes, propósitos e layouts de struct são `inferred`, linhas de confiança LOW (incluindo todos os fragmentos outlined <= 64 B) são mantidas, e a saída é uma reconstrução legível, não o código-fonte original e não recompilável. Engines open-source (dav1d, SQLite, ExecuTorch, ...) são mapeados para sua função upstream, o código-fonte upstream é o código-fonte legível. Nada é `tested` em runtime.

---

## 5. Ordem de carregamento e agrupamentos notáveis

`assets/native_deps.txt` é o próprio manifesto de carregamento de bibliotecas nativas do WhatsApp, ordenado por dependência (ASCII puro, `found`); seu carregador nativo customizado faz `dlopen` de cada biblioteca após seus pré-requisitos listados. Agrupamentos notáveis por recurso (nomes `found`, propósito `inferred`):

- **Inferência de ML on-device / GenAI:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (NN da Qualcomm), `pyspeech`, `transcription_executorch` (nova), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Cripto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (transparência de chave/código), crates de cripto Rust vendorizados em `rust`, `whatsappmerged` (mbedtls/liboqs).
- **Integridade / privacidade:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` é a mudança substancial neste build), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Rede (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (nova), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / câmera / hardware:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` novas), `graphicsengine-arengineservices-whatsappservicehost-native` (óculos Ray-Ban Meta), `smartglasses-bundle`.
- **Mídia:** `dav1d` (decodificação AV1), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (codificação AV1), `avif_utils_wa` (nova), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Inicialização / infra de crash:** `mlock` (nova), `rtvip`, `essential` + `sigmux` (crash/ANR), `qpl`, `profilo*` (rastreamento de desempenho), `force_dlopen`, `fortify`.
- **Infra:** `superpack` (o próprio empacotador `libs.so`), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Manutenção

Esta página e seus downloads `.zip` são gerados a partir do catálogo `native-libs/` do research archive por `Tools/docs-export/gen_native_libs_page.py` (repositório research archive). Regenere após um lote de descompilação do research archive ou atualização de versão em vez de editar manualmente. Os zips de bibliotecas removidas são mantidos como estavam.
