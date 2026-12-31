<!-- src-sha1: ca808c107723ec53fdbf6e82e50578e293d87000 -->
# WhatsApp Справочник по нативным библиотекам — Full RE Report
**Версия:** 2.27.2.2 | **Дата:** 2026-12-31
**Охват:** Каждая нативная библиотека `.so`, которую поставляет WhatsApp для Android, её реверс-инженерная роль, вердикт изменений каждой библиотеки в 2.27.2.2 относительно 2.26.49.6, покрытие декомпиляцией и загружаемый восстановленный исходный код — сгенерировано из каталога `native-libs/` репозитория research archive

---

## 1. Обзор

WhatsApp для Android 2.27.2.2 поставляет **89 нативных библиотек** (распакованных из `superpack` `libs.so` потребительской сборки), по одной на каждый `lib<name>.so`, перечисленный ниже. Относительно 2.26.49.6 (84 библиотеки): **63 изменены, 20 побайтово идентичны, 6 новых, 1 удалена** (`found`, сравнение sha256 из `native-libs/research/2.27.2.2/facts.json`). Источник: `WA-APK-BETA/2.27.2.2/Libs/` (извлечение superpack). **Оригинальные бинарники `.so` не коммитятся в этот репозиторий и не распространяются здесь** — это проприетарные скомпилированные артефакты Meta, и они находятся в gitignore в research archive. То, что *действительно* можно загрузить для каждой библиотеки (через столбец **Загрузка**) — это собственный материал этого проекта: письменный анализ (`info.md`: экспорт/импорт/строки ELF, предполагаемое назначение, заметки Deep-RE там, где они сделаны, раздел `2.27.2.2 delta`), дампы строк, индексы функций Ghidra по версиям (`research/<version>/functions.tsv.gz`) и — там, где проход декомпиляции дошёл до этой библиотеки — восстановленный/переписанный исходный код C и необработанные данные исследования Ghidra.

Факты об ELF (размер, экспорт, NEEDED, sha256, build-id) — `found` (считаны напрямую с бинарника с помощью `nm`/`readelf`/`strings`). Назначение/роль — `inferred` из имени, зависимостей, экспорта и строк, если библиотека не имеет полного описания Deep-RE (крипто/безопасность-библиотеки: `libwhatsapp.so`, `libvoprf-ed25519.so`, `libvoprf-ristretto.so`, `libwasafe.so`, `libwasafedeps.so`, `libcurve25519.so`, `libsodium.so`, ACS JNI bridge, `libtransparency.so`, `libohai.so`). Вердикты изменений 2.27.2.2 взяты из разделов `2.27.2.2 delta` каждой библиотеки в research archive: различия ELF/`nm`/`strings` — `found`; сопоставление на уровне функций основано на отпечатках (размер + вызываемые + строки), поэтому числа добавленных/удалённых функций завышают реальные изменения, и вердикт — `inferred`, если не указано иное. Ничто здесь не является `tested` во время выполнения; весь анализ статический.

| Столбец | Значение |
|---|---|
| Размер | Размер скомпилированного `.so` в байтах в 2.27.2.2 (ELF, `found`) |
| Экспорт | Количество определённых динамических символов в 2.27.2.2 (`found`, `facts.json`) |
| Происхождение | Upstream open-source vs. кастомный код WhatsApp/Meta, где это определено (классификация research archive) |
| Покрытие (2.26.49.6) | % функций Ghidra этой библиотеки, покрытых восстановленным исходным кодом или детерминированным индексом тривиальных функций, **для сборки 2.26.49.6** (см. раздел 4). Восстановленный исходный код не портирован на 2.27.2.2 |
| Назначение | Роль в одну строку, `found` из раздела Deep-RE или `inferred` из имени/экспорта/строк |
| 2.27.2.2 | Вердикт изменений относительно 2.26.49.6 с разницей размера: `identical` (тот же sha256), `rebuild only`, `minor change`, `substantial change` или `new` |
| Загрузка | `.zip` с собственным описанием проекта + индексами функций + восстановленным исходным кодом для этой библиотеки (не оригинальный бинарник) |

---

## 2. Библиотеки

| Библиотека | Размер | Экспорт | Происхождение | Покрытие (2.26.49.6) | Назначение | 2.27.2.2 | Загрузка |
|---|---:|---:|---|---|---|---|---|
| `libDav1dExo.so` | 332,904 | 39 | **Модифицировано Meta** — расширение AV1 для ExoPlayer/HeroPlayer вокруг dav1d (`inferred`). Глубоко не декомпилировалась | 100% (886/886) | Расширение программной AV1-декодировки ExoPlayer/HeroPlayer поверх libdav1d (GLES + презентер ASurfaceControl) | rebuild only (+2,320 B) | [.zip](/downloads/native-libs/libDav1dExo.so.zip) |
| `libSvtAv1Enc.so` | 1,340,456 | 24 | **Открытый исходный код (upstream)** — SVT-AV1 v4.3.1 (AOM/Intel/Netflix). RE не требуется | 100% (1,773/1,773) | Кодировщик AV1 SVT-AV1 v4.3.1 (upstream; без JNI-экспортов, используется через нативные SvtAv1Jni в libwhatsapp) | minor change (+2,640 B) | [.zip](/downloads/native-libs/libSvtAv1Enc.so.zip) |
| `libandroidx.graphics.path.so` | 9,952 | 1 | **Открытый исходный код (upstream)** — AndroidX (OSS). RE не требуется | 100% (14/14) | JNI итератора AndroidX Path (сегменты Path, conic-to-quad) для Android < API 34 | identical | [.zip](/downloads/native-libs/libandroidx.graphics.path.so.zip) |
| `libar-bundle2.so` | 2,953,064 | 166 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (9,166/9,166) | Объединённый через SoLoader пакет Meta AR (Hermes, IGL, Oboe, libogg, аудиограф fba_manager) | minor change (+4,208 B) | [.zip](/downloads/native-libs/libar-bundle2.so.zip) |
| `libar-bundle3.so` | 1,796,904 | 799 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 42% (2,253/5,302) | Объединённый пакет AR со сторонним/инфраструктурным кодом (libyuv, zlib, libpng, libwebp, zstd, Yoga, folly, boost, libevent) | minor change (+104,672 B) | [.zip](/downloads/native-libs/libar-bundle3.so.zip) |
| `libar-bundle4.so` | 1,802,176 | 38 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 16% (968/5,898) | Пакет Meta AR-эффектов / ARD / сегментации | minor change (+5,768 B) | [.zip](/downloads/native-libs/libar-bundle4.so.zip) |
| `libar-bundle5.so` | 7,268,392 | 1218 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 20% (6,556/33,270) | Пакет движка Meta Spark/Arfx AR | substantial change (-2,321,248 B) | [.zip](/downloads/native-libs/libar-bundle5.so.zip) |
| `libar-bundle6.so` | 1,420,120 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (Facebook cameracore/onecamera/IGL), не протокольная логика WhatsApp. Без крипто. Низкий приоритет для deep-RE | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | Объединённый стек фильтров IGLU / медиаконвейера OneCamera (GPU-графы фильтров, IGLU Script, связка GL-контекста) | new | [.zip](/downloads/native-libs/libar-bundle6.so.zip) |
| `libar-bundle7.so` | 1,707,272 | 6 | **Идентифицированный фреймворк/инфраструктура Meta** (не протокольная логика WhatsApp). Низкий приоритет для deep-RE | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | Шард движка Meta Spark AR («arfx») (только C++-экспорты, без JNI_OnLoad) | new | [.zip](/downloads/native-libs/libar-bundle7.so.zip) |
| `libarcore_sdk_c.so` | 68,120 | 343 | **Открытый исходный код (upstream)** — Google ARCore SDK. RE не требуется | 100% (373/373) | C API Google ARCore SDK | identical | [.zip](/downloads/native-libs/libarcore_sdk_c.so.zip) |
| `libavif_utils_wa.so` | 166,040 | 1 | **JNI-обвязка Meta/WhatsApp** над upstream libavif (статически встроена). Без крипто | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | JNI декодирования/кодирования неподвижных изображений AVIF (встроен libavif; декодирует через libdav1d, кодирует через libSvtAv1Enc) | new | [.zip](/downloads/native-libs/libavif_utils_wa.so.zip) |
| `libbloks_gpu_query.so` | 20,672 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (43/43) | JNI GPU-запросов Bloks (`inferred` из имени; только JNI_OnLoad) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libbloks_gpu_query.so.zip) |
| `libc++_shared.so` | 498,736 | 297 | **Открытый исходный код (upstream)** — LLVM libc++. RE не требуется | 100% (1,234/1,234) | Разделяемый C++ runtime LLVM libc++ | rebuild only (+7,064 B) | [.zip](/downloads/native-libs/libc++_shared.so.zip) |
| `libctsmarttrim-frame-based-native.so` | 263,360 | 1 | **Проприетарный код Meta** — обвязка движка CVAT smart-trim (`inferred`). Не протокольная логика WhatsApp | 100% (949/949) | Покадровая умная обрезка видео на устройстве (гибрид fbjni + прослойка ExecuTorch; `inferred`) | minor change (+1,432 B) | [.zip](/downloads/native-libs/libctsmarttrim-frame-based-native.so.zip) |
| `libcurve25519.so` | 98,008 | 14 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (156/156) | Автономный провайдер Curve25519 (API curve25519 из libsignal) | identical | [.zip](/downloads/native-libs/libcurve25519.so.zip) |
| `libdav1d.so` | 632,736 | 16 | **Открытый исходный код (upstream)** — dav1d (VideoLAN AV1). RE не требуется | 100% (948/948) | dav1d — видеодекодер AV1 (VideoLAN) | minor change (+3,688 B) | [.zip](/downloads/native-libs/libdav1d.so.zip) |
| `libdgw-tigon-service.so` | 45,880 | 3 | **Идентифицированный фреймворк Meta** — обвязка сервиса Tigon MNS HTTP/QUIC. Не протокольная логика WhatsApp | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | JNI-обвязка, собирающая сетевой сервис Meta Tigon MNS HTTP/QUIC («DGW») из Java-конфигурации | new | [.zip](/downloads/native-libs/libdgw-tigon-service.so.zip) |
| `libessential.so` | 261,768 | 12 | **Проприетарный код WhatsApp/Meta** — инфраструктура crash/ANR WhatsApp. Выведено заново из декомпиляции (49.6) | 100% (787/787) | JNI инфраструктуры crash/ANR WhatsApp (AbortHooks, детектор ANR по SIGQUIT, Apollo, исправления Fixie) | minor change (+2,744 B) | [.zip](/downloads/native-libs/libessential.so.zip) |
| `libexecutorch.so` | 13,473,504 | 22 | **Открытый исходный код (upstream)** — PyTorch ExecuTorch (OSS). RE не требуется | 100% (10,022/10,022) | ML-runtime PyTorch ExecuTorch на устройстве (используется pyspeech, xplat_psi, transcription, smart-trim) | minor change (+154,176 B) | [.zip](/downloads/native-libs/libexecutorch.so.zip) |
| `libfb.so` | 38,368 | 11 | **Открытый исходный код (upstream)** — fbjni base (Meta OSS). RE не требуется | 100% (93/93) | Базовая библиотека Meta fbjni / поддержка C++ runtime | rebuild only (+824 B) | [.zip](/downloads/native-libs/libfb.so.zip) |
| `libfb_libyuv_jni.so` | 21,696 | 1 | **Открытый исходный код (upstream)** — libyuv (OSS). RE не требуется | 100% (47/47) | JNI libyuv (помощник для изображений/форматов пикселей) | identical | [.zip](/downloads/native-libs/libfb_libyuv_jni.so.zip) |
| `libfb_sqlite_3540100.so` | 906,032 | 65 | **Открытый исходный код (upstream)** — SQLite 3.54.1 (пересборка Meta `fb_sqlite_<ver>`). RE не требуется | 100% (2,694/2,694) | SQLite 3.54.1 (пересборка Meta fb_sqlite); преемник libfb_sqlite_3530200 (3.53.2) | identical | [.zip](/downloads/native-libs/libfb_sqlite_3540100.so.zip) |
| `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so` | 5,824 | 6 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (16/16) | JNI-мост Meta ACS (Anonymous Credential Service), предоставляющий API VOPRF | identical | [.zip](/downloads/native-libs/libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so.zip) |
| `libfbjni.so` | 66,608 | 68 | **Открытый исходный код (upstream)** — fbjni (Meta OSS). RE не требуется | 100% (213/213) | Meta fbjni (слой C++/JNI-помощников) | minor change (-384 B) | [.zip](/downloads/native-libs/libfbjni.so.zip) |
| `libfbjni_kt.so` | 23,872 | 1 | **Открытый исходный код (upstream)** — fbjni (Meta OSS). RE не требуется | 100% (45/45) | Поддержка Kotlin для Meta fbjni | rebuild only (+0 B) | [.zip](/downloads/native-libs/libfbjni_kt.so.zip) |
| `libfbsocketthreadlocalscope.so` | 4,440 | 2 | **Открытый исходный код (upstream)** — Meta OSS. RE не требуется | 100% (8/8) | Поддержка Meta fbjni / C++ runtime | identical | [.zip](/downloads/native-libs/libfbsocketthreadlocalscope.so.zip) |
| `libfbsofterror.so` | 14,896 | 5 | **Открытый исходный код (upstream)** — Meta OSS. RE не требуется | 100% (29/29) | Поддержка Meta fbjni / C++ runtime | rebuild only (-176 B) | [.zip](/downloads/native-libs/libfbsofterror.so.zip) |
| `libfbunwindstack.so` | 330,616 | 19 | **Открытый исходный код (upstream)** — unwindstack (AOSP). RE не требуется | 100% (1,176/1,176) | Разворачивание нативного стека (AOSP unwindstack) | rebuild only (+1,104 B) | [.zip](/downloads/native-libs/libfbunwindstack.so.zip) |
| `libffsingletonmerged.so` | 2,419,144 | 1 | **Идентифицированный фреймворк Meta** — объединённые синглтоны, включая сетевой транспорт Tigon. Описано в info.md | 100% (8,278/8,278) | Объединённые синглтоны Meta: сетевой транспорт Tigon, телеметрия falco/onefabric, связка SQLite | minor change (+39,904 B) | [.zip](/downloads/native-libs/libffsingletonmerged.so.zip) |
| `libflexlayout.so` | 47,496 | 1 | **Открытый исходный код (upstream)** — Yoga/flexbox (OSS). RE не требуется | 100% (107/107) | Движок вёрстки Yoga/flexbox | identical | [.zip](/downloads/native-libs/libflexlayout.so.zip) |
| `libforce_dlopen.so` | 8,432 | 3 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (17/17) | Помощники android_aware_dlopen (`inferred` из экспорта) | rebuild only (+400 B) | [.zip](/downloads/native-libs/libforce_dlopen.so.zip) |
| `libfortify.so` | 5,168 | 3 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (13/13) | Вспомогательная библиотека без экспорта, требуется (NEEDED) для libwhatsapp/librust/libmlock; роль `inferred` только из имени | identical | [.zip](/downloads/native-libs/libfortify.so.zip) |
| `libggml_core_ops_enhanced.so` | 13,224 | 2 | **Открытый исходный код (upstream)** — GGML (OSS). RE не требуется | 100% (9/9) | Тензорные операции GGML (ML-ядра на устройстве) | identical | [.zip](/downloads/native-libs/libggml_core_ops_enhanced.so.zip) |
| `libggml_core_ops_universal.so` | 13,256 | 2 | **Открытый исходный код (upstream)** — GGML (OSS). RE не требуется | 100% (9/9) | Тензорные операции GGML (ML-ядра на устройстве) | identical | [.zip](/downloads/native-libs/libggml_core_ops_universal.so.zip) |
| `libgifimage.so` | 38,144 | 1 | **Открытый исходный код (upstream)** — giflib. RE не требуется | 100% (114/114) | JNI giflib (декодирование GIF) | rebuild only (+688 B) | [.zip](/downloads/native-libs/libgifimage.so.zip) |
| `libglog.so` | 42,912 | 27 | **Открытый исходный код (upstream)** — Google glog. RE не требуется | 100% (110/110) | Логирование Google glog | rebuild only (+896 B) | [.zip](/downloads/native-libs/libglog.so.zip) |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | 1,562,096 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 16% (649/3,935) | Хост сервисов движка Meta AR (подгонка выражений, модель/конфиг; только JNI_OnLoad) | minor change (-52,704 B) | [.zip](/downloads/native-libs/libgraphicsengine-arengineservices-whatsappservicehost-native.so.zip) |
| `libgraphstorecerealutil.so` | 12,896 | 5 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (25/25) | Утилита сериализации graph-store Meta (`inferred` из имени) | identical | [.zip](/downloads/native-libs/libgraphstorecerealutil.so.zip) |
| `libgraphutil.so` | 12,760 | 7 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (32/32) | Graph-утилита Meta (классы EmptyToken/ServiceToken/UpdatingToken/WrappingToken/CompoundToken) | rebuild only (+944 B) | [.zip](/downloads/native-libs/libgraphutil.so.zip) |
| `libhiddenapis2.so` | 22,168 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (45/45) | Помощник, связанный со скрытыми API (`inferred` из имени; только JNI_OnLoad) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libhiddenapis2.so.zip) |
| `liblacrimajni.so` | 163,144 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (488/488) | Lacrima — клиентская телеметрия ошибок Meta | rebuild only (+1,552 B) | [.zip](/downloads/native-libs/liblacrimajni.so.zip) |
| `libmlock.so` | 42,048 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** — блокировка страниц (dextricks) для производительности запуска. Без крипто | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | Помощник mlock/readahead для блокировки страниц dex/odex/oat-маппингов в dextricks (производительность запуска) | new | [.zip](/downloads/native-libs/libmlock.so.zip) |
| `libmobileconfig-jni.so` | 869,112 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (2,959/2,959) | Клиент Meta MobileConfig (AB-props / серверно-управляемая конфигурация) | minor change (+10,648 B) | [.zip](/downloads/native-libs/libmobileconfig-jni.so.zip) |
| `libnative-filters.so` | 20,440 | 1 | **Проприетарный код WhatsApp/Meta** (тривиальный). Реверс-инженерено (см. info.md) | 100% (34/34) | Итеративное box-размытие Android Bitmap (JNI) | rebuild only (+368 B) | [.zip](/downloads/native-libs/libnative-filters.so.zip) |
| `libnative_utils.so` | 13,208 | 9 | **Проприетарный код WhatsApp/Meta** — низкоуровневые утилиты для файлов/сокетов. Реверс-инженерено (см. info.md) | 100% (27/27) | Небольшой JNI-набор утилит WhatsApp для файлов/сокетов | rebuild only (+0 B) | [.zip](/downloads/native-libs/libnative_utils.so.zip) |
| `libohai.so` | 303,496 | 22 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (762/762) | OHAI: Oblivious HTTP (RFC 9458) поверх HPKE (RFC 9180) с проверкой аттестации SEV-SNP (Private Processing) | minor change (+4,512 B) | [.zip](/downloads/native-libs/libohai.so.zip) |
| `libopus_mlow.so` | 816,536 | 48 | **Открытый исходный код (upstream)** — Opus codec. RE не требуется | 100% (460/460) | Opus с низкобитрейтным режимом «mlow» (аудио звонков) | minor change (+528 B) | [.zip](/downloads/native-libs/libopus_mlow.so.zip) |
| `libpando-client-runtimedefaults-jni.so` | 32,968 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (81/81) | JNI значений по умолчанию runtime GraphQL-клиента Pando | minor change (+864 B) | [.zip](/downloads/native-libs/libpando-client-runtimedefaults-jni.so.zip) |
| `libprofilo.so` | 94,976 | 12 | **Открытый исходный код (upstream)** — Profilo (Meta OSS). RE не требуется | 100% (265/265) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | minor change (+1,440 B) | [.zip](/downloads/native-libs/libprofilo.so.zip) |
| `libprofilo_atrace.so` | 66,784 | 2 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (160/160) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+2,096 B) | [.zip](/downloads/native-libs/libprofilo_atrace.so.zip) |
| `libprofilo_counters.so` | 47,136 | 15 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (91/91) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+728 B) | [.zip](/downloads/native-libs/libprofilo_counters.so.zip) |
| `libprofilo_logger.so` | 14,144 | 13 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (35/35) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+440 B) | [.zip](/downloads/native-libs/libprofilo_logger.so.zip) |
| `libprofilo_mmapbuf.so` | 26,664 | 1 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (60/60) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+664 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf.so.zip) |
| `libprofilo_mmapbuf_buffer.so` | 12,664 | 4 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (20/20) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | identical | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer.so.zip) |
| `libprofilo_mmapbuf_buffer_jni.so` | 21,048 | 2 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (58/58) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | minor change (+552 B) | [.zip](/downloads/native-libs/libprofilo_mmapbuf_buffer_jni.so.zip) |
| `libprofilo_multi_buffer_logger.so` | 12,504 | 4 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (29/29) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+496 B) | [.zip](/downloads/native-libs/libprofilo_multi_buffer_logger.so.zip) |
| `libprofilo_stacktrace.so` | 148,560 | 8 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (388/388) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | minor change (+1,544 B) | [.zip](/downloads/native-libs/libprofilo_stacktrace.so.zip) |
| `libprofilo_systemcounters.so` | 49,992 | 1 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (113/113) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+1,096 B) | [.zip](/downloads/native-libs/libprofilo_systemcounters.so.zip) |
| `libprofilo_threadmetadata.so` | 19,168 | 1 | **Открытый исходный код (upstream)** — Profilo (OSS). RE не требуется | 100% (31/31) | Часть Meta Profilo — трассировка/профилирование производительности на устройстве | rebuild only (+720 B) | [.zip](/downloads/native-libs/libprofilo_threadmetadata.so.zip) |
| `libpsi.so` | 80,512 | 1 | **Проприетарный код WhatsApp/Meta** — JNI-обёртка для семантического индекса сообщений на устройстве. Реверс-инженерено (см. info.md) | 100% (280/280) | JNI-фронтенд семантического индекса сообщений на устройстве (libxplat_psi) | rebuild only (+344 B) | [.zip](/downloads/native-libs/libpsi.so.zip) |
| `libpyspeech.so` | 570,320 | 67 | **Проприетарный код Meta** — ML-runtime распознавания речи на устройстве. Реверс-инженерено (см. info.md) | 100% (1,630/1,630) | Runtime речевых моделей на устройстве (Meta xplat/langtech/pyspeech, ExecuTorch) | minor change (+2,920 B) | [.zip](/downloads/native-libs/libpyspeech.so.zip) |
| `libqnn_runtime_paths_jni.so` | 10,680 | 1 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (16/16) | Прокладка пути runtime Qualcomm QNN (ускорение нейросетей на устройстве) | identical | [.zip](/downloads/native-libs/libqnn_runtime_paths_jni.so.zip) |
| `libqpl.so` | 288,072 | 48 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (1,075/1,075) | Библиотека трассировки производительности Meta QuickPerformanceLogger (QPL) | minor change (+1,456 B) | [.zip](/downloads/native-libs/libqpl.so.zip) |
| `librtvip.so` | 6,888 | 1 | **Проприетарный код Meta** — патчер верификации DEX в ART (DexTricks). Реверс-инженерено (см. info.md) | 100% (9/9) | Патчер верификации DEX в ART (DexTricks «RunTime Verification InPainter») | identical | [.zip](/downloads/native-libs/librtvip.so.zip) |
| `librust.so` | 6,350,592 | 498 | **Проприетарный код WhatsApp/Meta** — Rust cdylib (jni, cxxbridge) с вендоренными крейтами; крипто-поведение проверено не полностью | 100% (26,813/26,819) | Rust cdylib (jni, cxxbridge): медиапарсеры, vesta, Shortcake, вендоренные крипто-крейты | substantial change (-135,112 B) | [.zip](/downloads/native-libs/librust.so.zip) |
| `libsigmux.so` | 10,040 | 4 | **Проприетарный код WhatsApp/Meta** — мультиплексор обработчиков сигналов для инфраструктуры crash/ANR. Выведено заново из декомпиляции (49.6) | 100% (22/22) | Мультиплексор обработчиков сигналов для инфраструктуры crash/ANR (libessential) | rebuild only (+440 B) | [.zip](/downloads/native-libs/libsigmux.so.zip) |
| `libsimplejni.so` | 45,488 | 100 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (164/164) | Слой помощников Meta SimpleJNI (facebook::simplejni), используется классами Msys | rebuild only (+392 B) | [.zip](/downloads/native-libs/libsimplejni.so.zip) |
| `libsmartglasses-bundle.so` | 1,785,344 | 191 | **Проприетарный код Meta** — движок звонков для умных очков/носимых устройств (Hera). Реверс-инженерено (см. info.md) | 19% (1,354/7,080) | Движок звонков Meta «Hera» для носимых устройств/умных очков | minor change (+9,248 B) | [.zip](/downloads/native-libs/libsmartglasses-bundle.so.zip) |
| `libsodium.so` | 76,712 | 33 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (126/126) | libsodium — криптографический backend, используемый libvoprf-* | minor change (+80 B) | [.zip](/downloads/native-libs/libsodium.so.zip) |
| `libsqlitejni.so` | 46,488 | 1 | **Открытый исходный код (upstream)** — SQLite JNI. RE не требуется | 100% (135/135) | JNI SQLite | identical | [.zip](/downloads/native-libs/libsqlitejni.so.zip) |
| `libsqlitevec.so` | 86,320 | 1 | **Открытый исходный код (upstream)** — sqlite-vec (OSS). RE не требуется | 100% (177/177) | Векторное расширение поиска sqlite-vec | identical | [.zip](/downloads/native-libs/libsqlitevec.so.zip) |
| `libstatic-webp.so` | 29,072 | 1 | **Открытый исходный код (upstream)** — libwebp. RE не требуется | 100% (83/83) | libwebp (статическое декодирование WebP, JNI) | rebuild only (+608 B) | [.zip](/downloads/native-libs/libstatic-webp.so.zip) |
| `libtigon-ue-reporter.so` | 16,776 | 1 | **Идентифицированный фреймворк Meta** — телеметрия сетевого стека Tigon. Лёгковесная; описана в info.md | 100% (40/40) | JNI-репортёр, пересылающий «unexpected events» сетевого стека Tigon | rebuild only (+184 B) | [.zip](/downloads/native-libs/libtigon-ue-reporter.so.zip) |
| `libtranscription_executorch.so` | 26,040 | 1 | **Проприетарный код WhatsApp/Meta** — JNI-мост для транскрибации голоса на устройстве. Глубоко не декомпилировалась | н/д (нет восстановления для 2.26.49.6; новая в 2.27.2.2) | JNI-мост между транскрибацией голоса на устройстве («SraVaani») и libexecutorch | new | [.zip](/downloads/native-libs/libtranscription_executorch.so.zip) |
| `libtransparency.so` | 50,424 | 1 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (176/176) | Верификатор подписей прозрачности кода/бинарников (использует libsodium) | rebuild only (+704 B) | [.zip](/downloads/native-libs/libtransparency.so.zip) |
| `libunityjni.so` | 233,272 | 9 | **Проприетарный код WhatsApp/Meta** — мультимодальный ИИ «Unity» на устройстве (перевод + транскрипция голоса). Реверс-инженерено (см. info.md) | 100% (619/619) | JNI мультимодального ИИ «Unity» на устройстве (перевод + транскрипция голоса) | rebuild only (+1,424 B) | [.zip](/downloads/native-libs/libunityjni.so.zip) |
| `libvesta_client_jni.so` | 18,320 | 1 | **Проприетарный код WhatsApp/Meta** — тонкая JNI-прослойка в `vesta_client_*` из `librust.so`. Выведено заново из декомпиляции (49.6) | 100% (41/41) | JNI-прослойка VestaClient, пересылающая в `vesta_client_*` из librust (register/login с HSM; `inferred`) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvesta_client_jni.so.zip) |
| `libvlc.so` | 5,240 | 2 | **Открытый исходный код (upstream)** — VLC (OSS). RE не требуется | 100% (9/9) | Крошечный медиапомощник на базе VLC | identical | [.zip](/downloads/native-libs/libvlc.so.zip) |
| `libvoprf-ed25519.so` | 17,280 | 1 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (29/29) | Meta ACS VOPRF через Ed25519 (на базе libsodium) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ed25519.so.zip) |
| `libvoprf-ristretto.so` | 16,632 | 1 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (26/26) | Meta ACS VOPRF через Ristretto255 (на базе libsodium) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libvoprf-ristretto.so.zip) |
| `libwa_log.so` | 13,984 | 36 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 100% (70/70) | Приёмник нативного логирования WhatsApp (API `wa_log*`) | minor change (-1,648 B) | [.zip](/downloads/native-libs/libwa_log.so.zip) |
| `libwasafe.so` | 21,608 | 6 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (15/15) | WASafe — нативный фронтенд integrity-токена WAFFLE | substantial change (+8,648 B) | [.zip](/downloads/native-libs/libwasafe.so.zip) |
| `libwasafedeps.so` | 15,384 | 8 | **Полностью реверс-инженерено** (крипто/безопасность-библиотека). Дальнейший RE не требуется | 100% (27/27) | Крипто-зависимости WASafe (экспорт `WASafeDepsCrypto*`) | identical | [.zip](/downloads/native-libs/libwasafedeps.so.zip) |
| `libwebpencoder-native.so` | 19,088 | 1 | **Открытый исходный код (upstream)** — libwebp. RE не требуется | 100% (39/39) | JNI энкодера libwebp (WebPEncoder) | rebuild only (+0 B) | [.zip](/downloads/native-libs/libwebpencoder-native.so.zip) |
| `libwhatsapp.so` | 8,601,656 | 292 | **Проприетарная** основная библиотека WhatsApp. Deep-RE крипто-/протокольных частей плюс точечное повторное выведение из декомпиляции (49.6); не прочитана функция за функцией | 100% (19,916/19,916) | Основная нативная библиотека WhatsApp: JNI-поверхность, стек VoIP, нативный код libsignal/ML-KEM, OPAQUE (WES) | minor change (-88,976 B) | [.zip](/downloads/native-libs/libwhatsapp.so.zip) |
| `libwhatsappmerged.so` | 7,645,488 | 730 | **Идентифицированный фреймворк/инфраструктура Meta** (не кастомная протокольная логика WhatsApp). Низкий приоритет для deep-RE | 61% (16,397/26,854) | Объединённый нативный код Meta/xplat (mbedtls, liboqs, верификатор key-transparency, Noise, связка pando/mobileconfig) | substantial change (+258,280 B) | [.zip](/downloads/native-libs/libwhatsappmerged.so.zip) |
| `libwzav1.so` | 1,118,216 | 10 | **Проприетарный код Meta** — видеоэнкодер RTC AV1. Реверс-инженерено (см. info.md) | 100% (642/642) | Видеоэнкодер Meta RTC AV1 (`wz_encoder_*`) | identical | [.zip](/downloads/native-libs/libwzav1.so.zip) |
| `libxplat_psi.so` | 189,320 | 28 | **Проприетарный код WhatsApp/Meta** — семантический индекс сообщений на устройстве для GenAI/Meta-AI. Реверс-инженерено (см. info.md) | 100% (346/346) | Семантический индекс сообщений на устройстве для GenAI / Meta AI (C++-ядро libpsi) | minor change (+1,272 B) | [.zip](/downloads/native-libs/libxplat_psi.so.zip) |
| `libyoga.so` | 67,160 | 1 | **Открытый исходный код (upstream)** — Yoga (Meta OSS). RE не требуется | 100% (181/181) | Движок вёрстки Yoga/flexbox (JNI-биндинг) | minor change (+6,272 B) | [.zip](/downloads/native-libs/libyoga.so.zip) |

Удалены в 2.27.2.2 (в таблице выше отсутствуют): см. раздел 3.5.

---

## 3. Изменения 2.27.2.2 относительно 2.26.49.6

### 3.1 Сводка вердиктов

| Вердикт | Библиотек | Значение |
|---|---:|---|
| identical | 20 | тот же sha256, что и в 2.26.49.6; все утверждения для 2.26.49.6 применимы без изменений (`found`) |
| rebuild only | 33 | те же экспорт, импорт, NEEDED и строки; другие байты (build-id, заметка свойств BTI/PAC, PLT/раскладка, outlining); функциональных изменений статически не видно (`inferred`) |
| minor change | 26 | небольшая аддитивная/изменённая логика, дельта экспорта или обновление встроенной библиотеки; роль та же |
| substantial change | 4 | изменена логика, значимая для безопасности или протокола, либо содержимое библиотеки переехало |
| new | 6 | отсутствовали в 2.26.49.6 |

Многие изменённые библиотеки получили AArch64 BTI/PAC `.note.gnu.property` и PLT-заглушки `bti c` (изменение конфигурации тулчейна/харденинга, `found` в дельтах по библиотекам); само по себе это считается rebuild only.

### 3.2 Существенные изменения

| Библиотека | Что изменилось |
|---|---|
| `libar-bundle5.so` | кодовая база примерно на 24% меньше; код камеры/фильтров IGLU и шейдеров Core Image ушёл из этого пакета; libandroid/libfb/libEGL больше не NEEDED; экспорт 293 -> 1,218 |
| `librust.so` | верификатор аттестации hatch удалён; Shortcake получил JNI API инициатора/PQ-v3 с привязкой AAD и новое имя библиотеки; добавлено 3 JNI-крейта, удалено 11 простых экспортов (538 -> 498 экспортов) |
| `libwasafe.so` | заглушка `WASafeSignalsPrepare` стала настоящим зондом VM/эмулятора (системные свойства + проверки файлов; открытые тексты проверяемых токенов `unknown`); два новых декодера строк; +8,648 B |
| `libwhatsappmerged.so` | изменены гибридный PQ-профиль Noise, метки noise-auth hatch (v1 -> v2), верификатор SEV и интерфейс chip-allowlist/JNI; +8 экспортов `_Z`; большая часть изменений функций — шум перелинковки |

### 3.3 Незначительные изменения

| Библиотека | Что изменилось |
|---|---|
| `libSvtAv1Enc.so` | отличаются около 185 из 2,478 внутренних функций энкодера (~7%); API, экспорт и `v4.3.1` без изменений |
| `libar-bundle2.so` | несколько правок кода; встроенный блоб полифила Hermes теперь упоминает `WeakSet`; добавлена заметка свойств BTI/PAC |
| `libar-bundle3.so` | обновлены libyuv, Yoga (CSS grid) и {fmt} (v9 -> v12); +86 экспортов, +104 KB |
| `libar-bundle4.so` | {fmt} 9 -> 12.2.1, абстракция декодера Brotli, управляемый манифестом белый список доменов, новая NEEDED `libar-bundle7.so` |
| `libctsmarttrim-frame-based-native.so` | обновление ABI {fmt} v9 -> v12; изменён тип обёртки состояния прослойки ExecuTorch |
| `libdav1d.so` | ядро dav1d 1.5.1; один дополнительный экспорт `dav1d_meta_set_image_fast_paths`; +3.2 KB текста |
| `libessential.so` | только изменения Apollo (набор путей framework-dir, причина `NO_PATH`, версия записи 3 -> 4, обработка `(deleted)` в `scanM`) |
| `libexecutorch.so` | обновления в стиле upstream: ядра Vulkan Adreno/SDPA-mask, проверки длины заголовков, одна опция QNN, `ftruncate` -> `posix_fallocate`; точный коммит upstream неизвестен |
| `libfbjni.so` | аддитивная перегрузка `make_jstring(const char*, size_t)`; внутренности перелинкованы |
| `libffsingletonmerged.so` | новая схема штампов ClockSync (Java-штамп HMAC-SHA256 убран), изменения JNI-сигнатур, одна новая NEEDED-библиотека |
| `libgraphicsengine-arengineservices-whatsappservicehost-native.so` | {fmt} v9 -> v12, переименование внутреннего namespace, перелинковка |
| `libmobileconfig-jni.so` | аддитивное логирование exposure с метаданными и новая точка входа декодирования `MetaConfigSwitchNative`; экспортируемая поверхность и NEEDED без изменений |
| `libohai.so` | +4.5 KB в пути проверки аттестации/членства (многослойность доказательств, clock-skew, проверка диапазона политики TCB); ядро OHTTP/HPKE и 22 JNI-экспорта без изменений |
| `libopus_mlow.so` | +512 B `.text` в путях CTL кодирования/декодирования; цель неизвестна |
| `libpando-client-runtimedefaults-jni.so` | записи в карту параметров теперь идут через `Parameters::mutableMap()` из libwhatsappmerged |
| `libprofilo.so` | только конфигурация сборки (BTI/PAC, новая раскладка PLT) плюс вынесенный форматтер целых чисел; изменений поведения не найдено |
| `libprofilo_mmapbuf_buffer_jni.so` | один добавленный JNI-нативный метод вида установки заголовка и атомарный помощник |
| `libprofilo_stacktrace.so` | включены BTI/PAC; запись трассировки с именем потока добавлена при старте потока асинхронного unwinder |
| `libpyspeech.so` | `am_fft_context(int, bool)` с путём pffft, небольшие DSP-помощники (ресемплер/RMS/скалярное произведение), обновление c10/pthreadpool; ~+600 B |
| `libqpl.so` | новый экспорт `QPL::isMarkerOn(int,int)`; прилинкован {fmt} v12 `vformat` |
| `libsmartglasses-bundle.so` | аддитивная логика: защищённый allowlist socket-сервера, JNI-поверхность auth-сервисов airshield, обработка отмены камеры и сбоев codec-avatar; ~+3.3 KB |
| `libsodium.so` | 33 экспорта (+`crypto_sign_ed25519_verify_detached`); одна защитная проверка в инициализации HMAC-SHA-256; константы побайтово идентичны |
| `libwa_log.so` | десять экспортов `wa_logj_*` удалены; JNI-путь логирования переработан в один помощник |
| `libwhatsapp.so` | +2 экспорта подписи звонков Muse, 5 нативных методов `WebpUtils`, по-видимому, переехали в librust (`inferred`), 9 дублирующих экспортов Opus `com_facebook` удалены; правки VoIP/AV1; код смещён примерно на 0x23000 |
| `libxplat_psi.so` | нормализатор текста с удалением диакритики на пути словаря WordPiece; 582 из 602 функций идентичны |
| `libyoga.so` | добавлены JNI-биндинги CSS-grid и justify-items/justify-self |

### 3.4 Новое в 2.27.2.2

| Библиотека | Размер | Экспорт | Роль (`inferred`, если не указано иное) |
|---|---:|---:|---|
| `libar-bundle6.so` | 1,420,120 | 1 | Пакет SoLoader-объединённых библиотек из шести бывших JNI-библиотек камеры/медиаэффектов (контекст/фреймбуфер IGL, фильтр IGLU, конвейер OneCamera, фабрика фильтров WhatsApp); только `JNI_OnLoad`, остальное через `RegisterNatives` |
| `libar-bundle7.so` | 1,707,272 | 6 | Шард движка Meta Spark AR («arfx»); 6 экспортов с C++-манглингом, без `JNI_OnLoad`; импорты разрешаются из libar-bundle2/3/5; NEEDED для libar-bundle4. Без крипто |
| `libavif_utils_wa.so` | 166,040 | 1 | JNI для `AvifDecoder`/`AvifEncoder` (встроен libavif, декодирование через libdav1d, кодирование через libSvtAv1Enc через dlopen); среди вызывающих — проверка безопасности AVIF перед декодированием (`inferred`). Без крипто, без сети |
| `libdgw-tigon-service.so` | 45,880 | 3 | нативная половина `com.facebook.tigon.dgw.DGWTigonService`: читает ~40 Java-полей конфигурации в `MinimalTigonHttpClientConfig`, строит цикл событий MNS и сервис HTTP/QUIC (в том числе настройки QUIC DSCP/QoS); поставляется в consumer и Business |
| `libmlock.so` | 42,048 | 1 | нативный помощник «mlock optimization» в стартовом стеке: `mlock`/`mlock2` горячих диапазонов dex/odex/oat под `RLIMIT_MEMLOCK`, readahead; 15 нативных методов привязаны через fbjni; поставляется в consumer и Business |
| `libtranscription_executorch.so` | 26,040 | 1 | JNI-мост (Rust `jni` + C++) для `SraVaaniNatives` (транскрибация голосовых сообщений): загрузка/запуск ExecuTorch `.pte` через загружаемую во время выполнения прослойку; имена encode / decoder-step / joint-step указывают на transducer-модель (`inferred`) |

### 3.5 Удалённые

| Библиотека | Последний размер | Статус |
|---|---:|---|
| `libwa_sandboxed_gifimage.so` | 82,056 (2.26.49.6) | Не поставляется в 2.27.2.2; причина неизвестна, преемник не выявлен (`libgifimage.so` по-прежнему поставляется, взяла ли она на себя его роль — `unknown`). Его zip для загрузки и исследования остаются в состоянии 2.26.49.6. |
| `libfb_sqlite_3530200.so` | 974,768 (2.26.36.1) | Не поставляется с 2.26.49.6; преемник `libfb_sqlite_3540100.so` (SQLite 3.53.2 -> 3.54.1, тот же набор из 65 экспортов). Zip остаётся. |
| `libminscompiler-jni.so` | 78,592 (2.26.36.1) | Не поставляется с 2.26.49.6; Java-класс `MinsCompilerImpl$Helper` исчез, преемник не найден (found-negative). Zip остаётся. |

### 3.6 Побайтово идентичные 2.26.49.6

`libandroidx.graphics.path.so`, `libarcore_sdk_c.so`, `libcurve25519.so`, `libfb_libyuv_jni.so`, `libfb_sqlite_3540100.so`, `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, `libfbsocketthreadlocalscope.so`, `libflexlayout.so`, `libfortify.so`, `libggml_core_ops_enhanced.so`, `libggml_core_ops_universal.so`, `libgraphstorecerealutil.so`, `libprofilo_mmapbuf_buffer.so`, `libqnn_runtime_paths_jni.so`, `librtvip.so`, `libsqlitejni.so`, `libsqlitevec.so`, `libvlc.so`, `libwasafedeps.so`, `libwzav1.so`.

---

## 4. Покрытие и статус восстановления

Цифры покрытия взяты из `native-libs/RESTORATION-STATUS.md` research archive (сгенерировано 2026-12-14) для бинарников **2.26.49.6**. Они **не пересчитывались для 2.27.2.2**: восстановленный исходный код (`<lib>/src/`) и сопоставление индекса функций с исходным кодом по-прежнему соответствуют состоянию 2.26.49.6. Индексы функций Ghidra 2.27.2.2 (`research/2.27.2.2/functions.tsv.gz`) существуют для 69 изменённых/новых библиотек (20 побайтово идентичных используют индекс 2.26.49.6), но исходный код не портировался. Следствия:

- Для 20 побайтово идентичных библиотек восстановленный исходный код применим как есть (`found`, тот же sha256).
- Для пересобранных/изменённых библиотек исходный код описывает сборку 2.26.49.6; адреса и некоторые границы функций отличаются (тела функций 2.27.2.2 не изменены только там, где это сказано в дельте). Не переносите адреса 2.26.49.6 на 2.27.2.2.
- У 6 новых библиотек нет восстановленного исходного кода и цифры покрытия; их `info.md` — это поверхность ELF плюс описание в стиле Deep-RE.

| Показатель (сборка 2.26.49.6, 84 библиотеки с дампом функций) | Функций |
|---|---:|
| Функций в дампах Ghidra | 180,691 |
| Восстановлено/проиндексировано агентами (переписанный C или сопоставление с upstream) | 93,759 (51.9%) |
| Автоиндексированные тривиальные (пустые заглушки, тонкие обёртки; детерминированно) | 32,764 (18.1%) |
| Открыто (нет строки индекса исходного кода) | 54,168 (30.0%) |
| **Покрытие** (восстановлено + тривиальные) | **70.0%** |

Итоги включают `libwa_sandboxed_gifimage.so` (148 функций, удалена в 2.27.2.2). Открытая работа сосредоточена в AR/графических пакетах Meta (`libar-bundle3`/`4`/`5`, `libsmartglasses-bundle`, `libgraphicsengine-...`, `libwhatsappmerged`). Знаменатели — функции в необработанном дампе Ghidra; TSV-индексы по библиотекам содержат больше строк (PLT-thunk'и, слоты GOT). Строка считается покрытой, когда `src/*.index.md` перечисляет её адрес; это не означает, что реконструкция проверена: имена, назначения и раскладки структур — `inferred`, строки с низкой уверенностью (LOW) (включая все вынесенные фрагменты <= 64 B) сохранены, а результат — читаемая реконструкция, а не оригинальный исходный код и не перекомпилируется. Движки с открытым исходным кодом (dav1d, SQLite, ExecuTorch, ...) сопоставлены с их функцией в upstream, читаемый исходный код — это upstream. Ничто не является `tested` во время выполнения.

---

## 5. Порядок загрузки и примечательные группы

`assets/native_deps.txt` — собственный манифест WhatsApp для загрузки нативных библиотек с учётом порядка зависимостей (обычный ASCII, `found`) — его кастомный нативный загрузчик вызывает `dlopen` для каждой библиотеки после указанных для неё обязательных предшественников. Примечательные группы по функциям (имена `found`, назначение `inferred`):

- **ML на устройстве / инференс GenAI:** `executorch`, `ggml_core_ops_enhanced`/`ggml_core_ops_universal`, `qnn_runtime_paths_jni` (Qualcomm NN), `pyspeech`, `transcription_executorch` (новая), `ctsmarttrim-frame-based-native`, `xplat_psi`/`psi`, `unityjni`.
- **Crypto:** `curve25519`, `sodium`, `voprf-ed25519`, `voprf-ristretto` (OPAQUE/VOPRF), `transparency` (key/code transparency), вендоренные Rust-крипто-крейты в `rust`, `whatsappmerged` (mbedtls/liboqs).
- **Целостность / приватность:** `wasafe` + `wasafedeps` (WA Safe; `wasafe` — существенное изменение в этой сборке), `ohai` (Private Processing), `pando-client-runtimedefaults-jni`, `tigon-ue-reporter`, `hiddenapis2`.
- **Сеть (Tigon):** `ffsingletonmerged`, `dgw-tigon-service` (новая), `tigon-ue-reporter`, `whatsappmerged`.
- **AR / камера / оборудование:** `arcore_sdk_c`, `ar-bundle2`..`ar-bundle7` (`ar-bundle6`, `ar-bundle7` новые), `graphicsengine-arengineservices-whatsappservicehost-native` (очки Ray-Ban Meta), `smartglasses-bundle`.
- **Медиа:** `dav1d` (декодирование AV1), `Dav1dExo`, `SvtAv1Enc`, `wzav1` (кодирование AV1), `avif_utils_wa` (новая), `static-webp`/`webpencoder-native`/`gifimage`, `opus_mlow`, `fb_libyuv_jni`, `vlc`.
- **Запуск / crash-инфраструктура:** `mlock` (новая), `rtvip`, `essential` + `sigmux` (crash/ANR), `qpl`, `profilo*` (трассировка производительности), `force_dlopen`, `fortify`.
- **Инфраструктура:** `superpack` (сам упаковщик `libs.so`), `fbjni`, `mobileconfig-jni`, `fb_sqlite_3540100`/`sqlitejni`/`sqlitevec`, `whatsappmerged`, `rust`.

---

## Обслуживание

Эта страница и её загрузки `.zip` сгенерированы из каталога `native-libs/` research archive скриптом `Tools/docs-export/gen_native_libs_page.py` (репозиторий research archive). Перегенерируйте после очередного пакета декомпиляции в research archive или обновления версии, вместо ручного редактирования. Zip-файлы удалённых библиотек оставлены как были.
