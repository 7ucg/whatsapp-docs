<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp Almacenamiento Local: Cachés y Telemetría — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** directorios de caché del dispositivo (`cache/`, `no_backup/`, `app_webview/`, `app_qpl/`, pequeños directorios de contabilidad), trazas de rendimiento QPL, registros de métricas VoIP, cachés de transporte (Tigon, Fizz/mvfst, watls, Bloks, Flows), staging de fallos/ANR y los almacenes de telemetría en `files/` (Falco `FFLogger.sql`, contadores de salud, Lacrima, `app_state`): ubicaciones, formatos, retención, qué se guarda localmente. Solo estructura, sin valores

---

## 1. Visión general

Este informe es el complemento de cachés y telemetría de [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (bases de datos, prefs, copias de seguridad, comportamiento de borrado; sus §9 y §10 dan la forma breve de lo que aquí se detalla). El pipeline de eventos WAM está en [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md), las AB props en [WA_AB_PROPS.md](WA_AB_PROPS.md), las libs nativas incluidas en [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md), la señalización de llamadas en [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). No se repite aquí: esquemas SQLite de `msgstore.db` y similares, la matriz de borrado/cierre de sesión, el inventario de claves de SharedPreferences.

La evidencia proviene de tres fuentes de distinta antigüedad. Cada afirmación indica su fuente cuando no es la versión de la cabecera:

| Etiqueta | Fuente | Qué puede demostrar |
|-----|--------|-------------------|
| 2.27.2.2 | smali de apktool de consumidor + strings de `Libs/*.so` (reverificación del research archive 2026-12-30, recomprobación puntual con `rg` sobre el árbol 2.27.2.2 para este informe) | literales de clases/campos/nombres de archivo, código de parseo de formatos |
| 49.6 device | extracción privada de estructura de una instalación 2.26.49.6 (solo nombres de archivo/tabla/columna) | disposición, tamaños, recuentos en esa build |
| 34.4 capture | relevamiento del data-root del 2026-08-28 de una instalación de prueba (época 2.26.34.x) | disposiciones originales, formatos de bytes de archivos pequeños |

Nada en este informe es `tested` (no se ejercitó ninguna ruta de código). No existe un data root de dispositivo 2.27.2.2, por lo que todo tamaño, recuento y contenido de directorio a continuación es `unknown` para 2.27.2.2 salvo indicación contraria. Todo el análisis es estático.

| Almacén | Ruta (bajo el data root) | Formato | Propietario | Copia de seguridad | Sección |
|-------|------------------------|--------|-------|-----------|---------|
| Trazas QPL | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`, escritor Java) | no (caché) | 3.1 |
| Configuración de muestreo QPL | `app_qpl/qpl_sampling_config_v2.<hash>` | serialización Java | Meta QPL / directiva Falco | `unknown` | 3.2 |
| Registros de métricas VoIP | `cache/voip/*.json` | fragmento JSON, primera línea entero simple | pila de llamadas de `libwhatsapp.so` | no (caché) | 4 |
| Cachés de transporte Tigon | `cache/tigon_http_client/`, `cache/tigon_cache/` | blobs binarios | Meta Tigon/Fizz/mvfst | no (caché) | 5.1 |
| Caché de sesiones watls | `cache/watls-sessions` | JSON + PSK serializado en Java | WhatsApp `com.whatsapp.net.tls13` | no (caché) | 5.2 |
| Caché de componentes Bloks | `cache/bloks_entrypoints_shared_templates_session_scoped/` | blob + metadatos serializados en Java | biblioteca Bloks derivada de Instagram | no (caché) | 5.3 |
| Caché de puntos de entrada Flows | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | caché en disco con tope de tamaño | WhatsApp Flows | no (caché) | 5.4 |
| Cachés de imágenes / miniaturas / stickers | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | binarios de imagen | UI de WhatsApp | no (caché) | 6 |
| BD de WorkManager | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | excluido por diseño | 7.1 |
| Perfil WebView embebido | `app_webview/` | disposición de perfil Chromium | navegador integrado | `unknown` | 7.2 |
| Registro de cuentas, contabilidad de módulos/DSO | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / texto / bytes de flags | WhatsApp | `unknown` | 8 |
| Staging de fallos / ANR | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | volcados, lista de hashes | reportadores de fallos | no (caché) / `unknown` | 9 |
| Almacén de eventos Falco | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| Contadores de salud Falco | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | registros con prefijo de longitud | `libffsingletonmerged.so` | `unknown` | 10.5 |
| Caché de experimentos Lacrima | `files/lacrima/experiments.bin` | binario, trailer CRC32 | `liblacrimajni.so` + Java | `unknown` | 11 |
| Lápida del ciclo de vida de la app | `files/app_state/<slot>` | texto relleno con nulos | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 Clases de copia de seguridad y expulsión (`found`, semántica del framework Android)

| Clase | API de directorio | Comportamiento de expulsión / copia de seguridad |
|-------|---------------|-----------------------------|
| Caché | `getCacheDir()` → `cache/` | el SO puede expulsarlo en cualquier momento; nunca forma parte de la auto-copia de Android |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | nunca se respalda, no se expulsa |
| Archivos privados | `getFilesDir()` → `files/` | persiste hasta el borrado; la inclusión en copias se rige por las reglas del manifiesto en [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| Directorios de app | `getDir(<name>)` → `app_<name>/` | misma clase que `files/` |

---

## 2. Disposición del data root de las partes de caché/telemetría

```
<data root>/
├── cache/                      OS-evictable (43 subdirs, 14.9 MB on the 49.6 device; ~35 / 5.2 MB at 34.4)
│   ├── qpl/                    QPL NDJSON traces
│   ├── voip/                   call metric records
│   ├── tigon_http_client/  tigon_cache/   transport caches
│   ├── watls-sessions          TLS 1.3 PSK cache
│   ├── bloks_entrypoints_shared_templates_session_scoped/
│   ├── FLOWS_ENTRYPOINT_METADATA_CACHE/
│   ├── Crash Reports/ANR Variations/
│   └── thumb_decoded_cache/ webp_static_cache/ stickers_cache/ ...
├── no_backup/                  WorkManager DB, GMS marker
├── app_webview/                Chromium profile of the in-app browser
├── app_qpl/                    QPL sampling configs
├── app_account_switching/  modules/  lib-assets/  app_light_prefs/
├── files/
│   ├── falco/                  FFLogger.sql, fflogger_health_counters.bin, hc_v2/
│   ├── lacrima/                experiments.bin (+ .lock)
│   ├── app_state/              lifecycle tombstone
│   └── wam/                    WAM runtime dir (see WA_WAM_ANALYTICS.md)
└── accounts/<dir_id>/          per-account root: cache, databases, files, no_backup, shared_prefs
```

Las cuentas secundarias mantienen sus propios `cache/`, `files/` y `no_backup/` bajo `accounts/<dir_id>/` (`found`, dispositivo 49.6: el dir `1013` contenía unos 169 MB; `1008`/`1009` eran esqueletos casi vacíos). Cuáles de las clases de caché siguientes se duplican por cuenta es `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL es el framework de instrumentación de rendimiento de Android de Meta. Es independiente de WAM: WAM define eventos analíticos, QPL registra trazas de marcadores temporizados y tiene su propia configuración de muestreo. No hay evidencia de que uno use el transporte del otro (`found`: ausencia en el código/datos relevados, `inferred` que son independientes).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (`found`, literales del escritor 2.27.2.2; disposición de 34.4 / 49.6)

JSON delimitado por saltos de línea, un archivo por versión de la app (dispositivo 49.6: `qpl_2.26.47.5_0.txt` 109 KB / 143 líneas y `qpl_2.26.49.6_0.txt` 42 KB / 53 líneas; 34.4: dos archivos de unos 14 KB y 22 KB, 46 registros en el mayor). El escritor es el escritor QPL de sistema de archivos (`X/0C7` en 2.27.2.2; `X/0C3` en 49.6; solo localizador). Las partes de nombre de archivo `qpl` y `qpl_` son literales allí.

Línea 1 (cabecera): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| Clave | Tipo | Significado |
|-----|------|---------|
| `marker_id` | int | id de marcador QPL (también literal en `X/1fs`) |
| `instance_id` | int | instancia de ese marcador |
| `action_id` | int | acción terminal del marcador |
| `method` | string | método de muestreo, valor observado `random_sampling` |
| `per_user` | literal en el escritor | presente como string de clave en 2.27.2.2/49.6; si se emite en cada registro es `unknown` |
| `sample_rate` | number | tasa de muestreo aplicada |
| `duration_ns` | int | duración del marcador |
| `wa_ab_key2`, `wa_ab_expo_key` | string CSV | claves de AB props / claves de exposición activas para el marcador |
| `points[]` | array | línea de tiempo `{name, time_since_start_ns}`; nombres observados `request_start`, `request_end`, `decoding_start`, `decoding_end` |
| `annotations` | object | observados `operation_name`, `data_format`, `doc_id` (strings) |
| `annotations_bool` | object | observados `has_data`, `is_pando` |

Clase de contenido observada (34.4): marcadores de temporización de peticiones GraphQL/MEX, es decir, una traza de rendimiento de peticiones de red del lado cliente indexada por `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` a partir de las anotaciones `operation_name` / `doc_id` y los nombres de `points`. Si se escriben marcadores que no son de red es `unknown`. La política de rotación / poda de archivos de versiones antiguas es `unknown` (dos versiones coexistían en el dispositivo 49.6).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (`found`)

| Propiedad | Valor | Fuente |
|----------|-------|--------|
| Patrón de nombre | `qpl_sampling_config_v2.%s` (`%s` = hash de 64 hex); `qpl_sampling_config_v2_%s` también aparece en `FFSamplingBridgeJava` (2.27.2.2; si es nuevo respecto a 49.6 es `unknown`) | smali 2.27.2.2 (`X/XeS`, `FFSamplingBridgeJava`) |
| Contenedor | `java.io.ObjectInputStream`, magic `AC ED 00 05` | captura 34.4 + smali |
| Primer campo | `int` versión de config, comprobado contra una versión soportada (`unsupported config version %d`) | smali 2.27.2.2 |
| Tag de log / error | `QPLConfig`; `Failed to deserialize config - file may be corrupted` | smali 2.27.2.2 |
| Directiva relacionada | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (directiva Falco HyperThrift transportada en la config) | smali 2.27.2.2 |
| Recuento / tamaño de archivos | 4 archivos, 6,5 a 7,4 KB (34.4); 5 archivos, 6.559 a 8.986 B (dispositivo 49.6) | capturas |
| Vocabulario legible | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | strings de 34.4 |

El vocabulario se lee como configuración de muestreo de cámara/efectos AR (`inferred`: los nombres de campo `effect_instance_id`, `model_type`, `style_type`). Los valores de tasa de muestreo por marcador no se deserializaron (`unknown`).

**Sensibilidad (`found`, captura 34.4):** los strings extraídos de las cuatro configs contenían strings con forma de token vigentes y un identificador numérico de dispositivo/sesión, aparentemente de un objeto de contexto de autenticación serializado junto a las reglas de muestreo (causa `inferred`). Trate `app_qpl/` como un directorio de credenciales; aquí no se reproduce ningún valor. Si las configs de 49.6/2.27.2.2 siguen incrustando strings de token no se comprobó.

---

## 4. `cache/voip/*.json`: registros de métricas de llamadas en el dispositivo

Almacén local y expulsable de calidad de llamada e historial de llamadas escrito por la pila de llamadas nativa (`libwhatsapp.so`). Los strings de tipos de registro y campos están presentes en la lib 2.27.2.2 (`found`: `WA_STORAGE_ROOT_NODE`, `WA_STORAGE_TIMESTAMP`, `kCallingHistoryDialRecordType`, `kCallingHistoryCallStateV1RecordType`, `kAudioDeviceRestartRecordType`, `detailed_transport_record`, `call_self_ip_str_hashed`, `uaqc_record`, `wa_voip_history`).

**Formato de archivo (`found`, captura 34.4):** no es JSON estándar pese a la extensión. La primera línea es un entero decimal simple (se observaron valores de 10 dígitos; el significado, longitud o checksum, es `unknown`), seguida de un fragmento JSON sin llaves envolventes:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

Todos los valores, incluidos los números, son strings entrecomillados.

| Archivo | Campos de registro observados (34.4) | En el dispositivo 49.6 |
|------|-------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (con hash, no IPs en bruto), `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | ausente |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | ausente |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | presente |
| `kCallingHistoryDialRecordType_record.json` | mismo envoltorio, historial de llamadas de la ruta de marcado (2,2 KB en 34.4; campos no enumerados) | presente |
| `uaqc_record_record.json` | mismo envoltorio, registro de calidad de llamada (2,9 KB en 34.4; campos no enumerados; la expansión de `uaqc` es `unknown`) | ausente |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | presente |

Seis archivos en 34.4 (202 B a 2,9 KB), tres en el dispositivo 49.6. `call_participants_identifier` es un valor de agrupación por llamada; si es reversible a un JID es `unknown`. Este almacén son métricas locales, distinto de los mensajes de señalización de [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). Si estos registros alimentan un evento WAM de llamada (por ejemplo `WamCall`, [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)) es `unknown`.

---

## 5. Cachés de red y de componentes

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon es la pila cliente HTTP/QUIC de Meta. `tigon_http_client` es un literal en smali (`X/1gD`, también `tigon_http_client_dgw`); `tigon_cache` lo construye `TeeTigonHttpClient` mediante `File(getCacheDir(), "tigon_cache")` (2.27.2.2, `found`). Los nombres de archivo de reanudación `mvfst_resumption_fizz` y `secure_tcp_resumption_fizz` son strings solo en `libwhatsappmerged.so`, no en la nueva `libdgw-tigon-service.so` (`found`, 2.27.2.2).

| Archivo | Función | Tamaño 34.4 | Tamaño dispositivo 49.6 | Tier |
|------|------|-----------|------------------|------|
| `tigon_http_client/dns` | hostname + marcas de tiempo + campos con forma de TTL; los hosts legibles son nombres CDN/API de WhatsApp (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | `found` (nombres); límites de campo `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | caché de reanudación de sesión QUIC (mvfst/Fizz) | 4,9 KB | 7.164 B | `found` (nombre); contenido `inferred` como tickets TLS/QUIC |
| `tigon_http_client/secure_tcp_resumption_fizz` | caché de reanudación de sesión TCP TLS 1.3 (Fizz) | 708 B | 1.408 B | igual |
| `tigon_cache/dns` | segunda caché DNS | n/a | 302 B | `found` (49.6) |
| `tigon_cache/secure_tcp_resumption` | segunda caché de reanudación | n/a | 686 B | `found` (49.6) |

Los blobs de reanudación son sensibles por defecto (`inferred`: contienen secretos de session-ticket); no se decodificaron ni se extractaron. El contenido de cualquiera de los dos directorios en 2.27.2.2 es `unknown`.

### 5.2 `cache/watls-sessions`: caché PSK TLS 1.3 de WhatsApp

Descripción completa en [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md); aquí solo el delta. Código: `X/0nU` (`WtPersistentSessionCacheImpl`, tags de log `readSession`, `putSession`, `removeSession`, `getCacheDir`) en 2.27.2.2.

| Aspecto | Captura 34.4 | Código 2.27.2.2 (`found`) |
|--------|--------------|-----------------------|
| Ubicación | `cache/watls-sessions` como un solo archivo, nombre = base64 de `<sni>#<port>#<cipher>` | directorio `watls-sessions` bajo `getCacheDir()`; en el dispositivo 49.6 era un **directorio vacío** |
| JSON | `{sni, port, cipher, psks[]}` | añade `certs[]` de `{type, data}` (tipo de certificado + bytes codificados) |
| Clase PSK | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`, `serialVersionUID` 0x5084d15; no queda ningún string `WatCache` |
| Campos PSK | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[]), `ticket` (byte[]), `certsID` (byte), `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

La disposición en disco en 2.27.2.2 (nombres de archivo, contenido JSON) es `unknown`: el código escribe las mismas claves, pero no se observó ninguna instancia poblada de 2.27.2.2 ni de 49.6. Los bytes secretos del PSK son material de clave vigente y no se transcriben.

### 5.3 Caché de consultas de componentes Bloks (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| Elemento | Valor | Tier |
|------|-------|------|
| Disposición | un blob con nombre hash (24 KB en 34.4) + `__disk_metadata`; subdir `__out_of_scope__/` en 34.4; subdirs `1013/` y `__out_of_scope__/` en 49.6 (solo archivo de metadatos) | `found` (capturas) |
| Clase de metadatos | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (serializada en Java; `smali_classes6` en 2.27.2.2) | `found` |
| Campos | `responseCreatedTimestampMs` (long), `responseWallClockTimestampMs` (long, nuevo desde 49.6), `resources` (`BloksComponentQueryResources`); `toString` aún nombra solo el primero | `found` (2.27.2.2) |
| Tamaño de `__disk_metadata` | 332 B en 34.4; 26 B en el dispositivo 49.6 (empieza con `AC ED 00 05 73 72`, demasiado corto para el objeto completo) | `found`; motivo de la reducción `unknown` |

Los nombres de paquete `com.instagram.*` muestran que la biblioteca Bloks es código compartido de Instagram/Meta, no específico de WhatsApp (`found`). Contexto de UI dirigida por servidor en [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| Elemento | Valor | Tier |
|------|-------|------|
| Código | `X/EK6` construye `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` con un tope de 1 MiB (`0x100000`) mediante una clase de caché Closeable (`X/HXx`) | `found` (2.27.2.2) |
| Claves | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | `found` (2.27.2.2) |
| En disco (34.4) | dos entradas con nombre hash de 105 bytes + `journal` en formato `libcore.io.DiskLruCache` (línea magic, versión `1`, `DIRTY`/`CLEAN <key> <size>`) | `found` (34.4) |
| En disco (dispositivo 49.6) | directorio ausente | `found` |
| Que la clase sea un `DiskLruCache` | por el formato del journal en 34.4; para 2.27.2.2 solo `inferred` (la clase no se nombra con ese string) | `inferred` |

Guarda metadatos de los puntos de entrada de WhatsApp Flows (claves de contexto de clic en anuncio / CTWA por nombre; semántica `inferred`).

---

## 6. Cachés de medios e imágenes (`cache/`)

Solo estructura y nombres; no se abrió el contenido de las imágenes. Binarios con nombre de hash o id.

| Directorio | Clase de contenido | Tamaño / recuento | Tier |
|-----------|---------------|--------------|------|
| `thumb_decoded_cache` | miniaturas decodificadas, LRU en disco **52.428.800 B (50 MiB)** (`0x3200000` junto al nombre; `X/Gtc` en 2.27.2.2) | 27 archivos en 34.4 | `found` |
| `webp_static_cache` | webp estático (sticker/emoji) | 45 archivos en 34.4 | `found` (nombre) |
| `stickers_cache`, `stickers_preview_images` | datos de stickers y previsualizaciones | `unknown` | `found` (nombre) |
| `Profile Pictures/` | `.jpg` nombrados por un id numérico simple, con alcance de cuenta | 4 archivos en 34.4; esquema numérico `unknown` (derivado de JID/LID es `inferred`, sin confirmar) | `found` |
| `ProfilePictureTemp/`, `avatar-temporary/` | staging | vacíos en 34.4 | `found` |
| `interop_image_cache` | caché de imágenes para chats de interop | 4 archivos en 34.4 | `found` (nombre) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | carátulas, recursos de efectos AR, recursos de UI ML de escaneo de documentos | `unknown` | `found` (nombre) |
| `WebView` | caché HTTP del WebView del sistema, distinta de `app_webview/` | `unknown` | `found` (nombre) |
| `.facebook_cache` (75 archivos), `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | nuevos en el dispositivo 49.6 respecto a 34.4 | recuentos `unknown` salvo `.facebook_cache` | `found` (dispositivo 49.6) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | nombrados en [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) a partir del código | `unknown` | `found` (código) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | directorios de staging, vacíos en 34.4 (`bk_cache_dir` contenía un `journal` de 31 bytes); propósito según los nombres, `inferred` | vacío | `found` (nombres) |

Solo archivos sueltos en 34.4: seis archivos `.tmp` con nombre numérico (514 a 744 B) y `MessageHistory.db.lck` (0 B); ambos ausentes en el dispositivo 49.6. `MessageHistory.db.lck` no está presente en el smali/assets de 2.27.2.2 y se considera no stock (ver §8.2). Los medios persistentes (el árbol `Media/WhatsApp <Category>/`) no son caché: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` y `app_webview/`

### 7.1 `no_backup/` (`found`, 34.4 y dispositivo 49.6: exactamente estas entradas, 632 a 640 KB)

| Archivo | Contenido | Por qué aquí |
|------|---------|----------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | BD SQLite de AndroidX WorkManager (trabajos diferidos en segundo plano), modo WAL; 112 KB + 32 KB + 495 KB en 34.4 | un dispositivo restaurado no debe reanudar trabajos de una instalación anterior (justificación `inferred`) |
| `com.google.android.gms.appid-no-backup` | marcador de Play Services de 0 bytes | convención estándar de GMS (el instance-id no debe restaurarse); no es código de WhatsApp |

### 7.2 `app_webview/`: perfil Chromium privado de la app del navegador integrado

Directorio de datos estándar de Chromium WebView (perfil `Default/`), separado de la caché del sistema `cache/WebView`. El origen IndexedDB presente es `https_flows.whatsapp.net_0`, por lo que el perfil ha cargado páginas de WhatsApp Flows (`found`). Contexto de scripts inyectados: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) y el tema del research archive `in-app-browser-scripts`.

| Ruta | Contenido | Estado observado |
|------|---------|----------------|
| `Default/Cookies` (+ `-journal`) | almacén de cookies SQLite (esquema no volcado) | presente |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | LevelDB de IndexedDB para el origen Flows | minúsculo (archivo mayor 208 B en 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | LevelDB de almacenamiento web | casi vacíos |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | almacenes de funciones de Chromium | vacíos / casi vacíos |
| `Default/Preferences` | JSON; en 34.4 90 B con solo `aw_client_hints_cached_per_origin_map` para `https://flows.whatsapp.net` (lista de códigos numéricos de UA-hint) | ya no son 90 B en 49.6 |
| `Default/blob_storage/<uuid>` | almacén de blobs de Chromium | nuevo en el dispositivo 49.6 |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`; contabilidad de salida limpia de WebView | 81 B en 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (semilla UMA de baja entropía de Chromium, por diseño no es un id de dispositivo estable) | 196 B en 34.4 |
| `webview_data.lock` | marcador de bloqueo de 18 bytes | presente |

Dispositivo 49.6: 45 archivos, 240 KB, todas las partes nombradas presentes. Es estado propio de Chromium, no código de WhatsApp; no se leyó el contenido de cookies/IndexedDB.

---

## 8. Pequeños directorios de contabilidad

### 8.1 Archivos y formatos

| Ruta | Formato | Contenido (solo nombres) | Tier |
|------|--------|----------------------|------|
| `app_account_switching/accounts` | JSON, 224 B (34.4), 354 B (dispositivo 49.6) | `allAccounts[]` (cada uno un string JSON que contiene JSON escapado), `current_max_multi_account_unique_dir_id`; por cuenta `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; 49.6/2.27.2.2 añaden `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION` como strings), `paymentsOnboardedLid` (`X/18L` `AccountsRegistryFile` readJson/writeJson en 2.27.2.2) | `found` |
| `app_account_switching/active_account` | 0 B en 34.4 y 49.6 | id de dir activo según [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | `found` |
| `modules/usage_log` | una línea ASCII tipo CSV por módulo | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (`X/0sK` `LoggingMetadataStore` literal `usage_log`) | `found` |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | módulo comprimido de recursos de idioma | `i18n_de` en 34.4; `i18n_de` e `i18n_en` en el dispositivo 49.6 | `found` (nombres) |
| `lib-assets/dso_deps` | 220 B, binario/texto mezclado | ruta de instalación de `base.apk` bajo `/data/app/~~<random>/...` contra la que se calculó la resolución DSO | `found` |
| `lib-assets/dso_lock` | marcador de bloqueo de 0 B | n/a | `found` |
| `lib-assets/dso_state` | 1 byte (`0x01` en el dispositivo 49.6) | flag de estado | `found` |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 B binario | archivo flag; claves `AppModules::*` y `last_fg_ver`, `first_request_ver`, `first_entry_time`, `last_fg_result` en `X/0sM` | `found` (nombres); disposición `inferred` como bitset/booleano en bruto |

Los nombres DSO (`dso_state`, `dso_lock`, `dso_deps`) son literales en `X/OeX`, `X/OET`, `X/MUK` (2.27.2.2). Es la contabilidad de carga dinámica de librerías nativas del sistema de módulos, no datos del usuario.

### 8.2 Artefactos que no son stock

| Artefacto | Por qué se excluye | Tier |
|----------|--------------|------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`), `wae_stanzas.txt`, `MessageHistory.db.lck` | diagnósticos del módulo Xposed WAEnhancer vistos en la captura 34.4; ninguno de los strings aparece en el smali ni en los assets de 2.27.2.2. Solo evidencia de ausencia: "no está en el APK stock", no es prueba sobre el mod. Ver [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | `found` (ausencia) |

Ninguno de estos existe en el data root del dispositivo 49.6, y allí no se observaron archivos de mod (`found`).

---

## 9. Fallos, ANR y búferes de log

Los archivos de log y el staging de minidumps están listados en [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (`files/Logs/whatsapp.log` con rotación a `.gz` con fecha, `app_minidumps/`, `crash_upload/`, `anr_report_<n>.dmp`). Adiciones de este relevamiento:

| Elemento | Observación | Tier |
|------|-------------|------|
| `cache/Crash Reports/ANR Variations/<hash>` | archivo de texto pequeño: 5 tokens `<hex>-<hex>` separados por comas (34.4); archivo de 92 B aún presente en el dispositivo 49.6; sin texto de pila ni símbolos; la lectura como clave de agrupación (deduplicación de ANR similares antes de subir) es `inferred` | `found` (disposición); propósito `inferred` |
| Origen de `ANR Variations` | el string no está en el smali 2.27.2.2; probablemente framework o nativo, no se afirma | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | vacíos en 34.4; propósito de staging según los nombres | `found` (nombres) |
| WebView `last-exit-info` | registro de salida limpia a nivel WebView (7.2) | `found` |
| Trazas QPL | marcadores de temporización, sin datos de fallos (§3.1) | `found` |

Si los archivos de fallos/ANR contienen JIDs o contenido de mensajes no se examinó (`unknown`). La subida de logs del dispositivo dirigida por WAM (AB string prop 31314, `code:N;code:M`) está en [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco es el sustrato de registro de eventos del cliente de Meta para todos sus productos, incrustado en el APK de WhatsApp en `libffsingletonmerged.so` (2.419.144 B en 2.27.2.2; 2.379.240 B en 49.6; posee los strings `FFLogger.sql`, `/fflogger_health_counters.bin`, `hc_v2`, `PRAGMA user_version`; `found`). El lado Java solo crea el directorio.

### 10.1 Relación con WAM (`found` / `inferred`)

Los eventos WAM se reflejan en Falco como eventos `wam_<name>_shadow` / `_shadow_sampled`; el logger Java `X/1fv` añade `_shadow` o `_shadow_sampled` a un nombre y registra `event.logged` (`found`, 2.27.2.2). Llamar a Falco "el transporte/almacén de Android por el que WAM hace shadow-logging" es un `inferred` arquitectónico a partir de nombres y coocurrencia; no se trazó ninguna ruta de código de extremo a extremo. Falco también contiene eventos no WAM, por lo que no es específico de WhatsApp (`found`: `account_linking_*`, `age_verification_client_events`, `avatars_core_*`, `assistant_latency_federated` entre los nombres configurados). Si la convención `_shadow` en Android está vinculada por código al campo `falcoName` de las clases de evento WAM es `unknown` (ver [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 Esquema de `FFLogger.sql`

Base de datos SQLite viva pese a la extensión `.sql`. 34.4: escritor SQLite 3.53.2, versión de esquema 4, 11 MB incl. WAL. Dispositivo 49.6: SQLite 3.54.1, `user_version` 18, 643 KB + 4,4 MB de WAL. En 2.27.2.2 el conjunto de strings `CREATE`/`ALTER` de la lib nativa es idéntico al de 49.6 (`found`).

| Tabla | Columnas (DDL 34.4) | Función | Filas 34.4 | Filas dispositivo 49.6 |
|-------|--------------------|------|-----------|------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | una fila por contexto de identidad/sesión de logging; lleva todos los identificadores de dispositivo/sesión/cuenta a los que se atribuyen los eventos | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | eventos registrados; payload en `extra`/`extra_binary` (no inspeccionado) | 95 | 3 |
| `buffer_event` | como `event` sin `debug_token`, `lane` | staging previo al flush | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | caché de claims de consentimiento/autorización con TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | lote de subida preparado/enviado (`request_data` = payload serializado, `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | restricciones de recolección/muestreo basadas en expresiones | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | catálogo de configuración por evento | 2.616 | 3.479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | caché de checksums de integridad | 1 | 2 |

Índices: `event_0` sobre `event(requested_latency)`, `collection_constraint_0` sobre `collection_constraint(identities_hash)` (34.4); el dispositivo 49.6 añade `event_1` y `event_2`.

Cambios en el dispositivo 49.6 (`found`): `event` y `buffer_event` ganan `device_timezone`, `device_utc_offset_sec`, `clock_offset_ms`, `clock_offset_error_ms`, `clock_offset_source`; `buffer_event.lane` se declara `DEFAULT 0`; las migraciones se basan en `ALTER`. `amendment_outbox` **no** es una tabla de `FFLogger.sql`: es un conjunto de strings de un almacén outbox separado de request-stream de bladerunner en la misma lib nativa (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp`, `rs_amendment_outbox`, `DELETE FROM amendment_outbox`), ausente de la BD del dispositivo 49.6; si persiste en un archivo es `unknown`. Nuevos strings de 2.27.2.2 cerca de él: "database path already open in this process", `setReduceSQLCacheSize`, `PRAGMA cache_size = -80;` (`found`; significado no trazado).

Que `batch` crezca más rápido que `event` (357 frente a 95 en 34.4) encaja con una fila de `batch` por contexto de sesión/login incluso con pocos eventos (`inferred`; no se trazó ninguna ruta de código). `batch` guarda identificadores de dispositivo, family-device, sesión, cuenta y actor: la atribución de identidad de la telemetría local vive aquí, valores no leídos.

### 10.3 Nombres de evento en la tabla `event`

| Captura | Valores distintos de `event.name` | Tier |
|---------|------------------------------|------|
| 34.4 (11 valores) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | `found` |
| Dispositivo 49.6 (2 valores, 3 filas) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | `found` |

Los 11 nombres de 34.4 son literales en la tabla de nombres shadow de 2.27.2.2 (`X/0uR`); `canonical_ent_recovery_primary` también en `X/FRP`, `X/Fir`; `wa_android_storage_monitoring` en `X/RHz`; `wam_ts_navigation_shadow` en `X/0uR`, `X/Fic`; `wa_pathfinder_android` en `X/1gO` (`found`, 2.27.2.2). Qué nombres contiene un dispositivo 2.27.2.2 es `unknown`.

### 10.4 Catálogo `event_config`

| Medida | 34.4 | Dispositivo 49.6 | Tier |
|---------|------|-------------|------|
| `event_name` distintos | 2.616 | 3.479 (se conservan los 2.616, 863 nuevos) | `found` |
| Que contienen `wam_` | 2.353 (90%) | 2.842 (82%) | `found` |
| Sin `wam_` | 263 (10%) | 637 | `found` |
| Con prefijo `_test$` | 659 | 659 (sin cambios) | `found` |

El catálogo es el conocimiento configurado del cliente sobre eventos registrables, no lo que se registró. `_test$` es un literal en smali (`X/1fv`, `X/1P6`, `X/0yj` en 2.27.2.2; en `X/1fv` concatenado a un nombre de evento; en la clase 49.6 `X/0oq` un elemento de una lista de dos ítems `{"", "_test$"}`): una variante de prefijo de nombre de evento (`inferred`); su semántica (QA, cohorte, espacio de nombres) es `unknown`.

### 10.5 `fflogger_health_counters.bin` y `hc_v2/`

| Propiedad | Valor | Tier |
|----------|-------|------|
| Tamaño | exactamente 2.097.152 B (2 MiB), `file(1)` = `data`, sin magic | `found` (ambas capturas) |
| Ocupación | 7.514 bytes no nulos (0,36%) en 34.4; 3.515 (0,17%) en el dispositivo 49.6 | `found` |
| Registro | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | `found` (disposición); ancho del contador `inferred` |
| Forma de clave | `<event_or_component>$#<stage>` (separador `$#`), algunas claves sin sufijo | `found` |
| Etapas vistas | `event.logged`, `event.persisted`, `event.captured` (nueva en 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | `found` |
| Valores | enteros pequeños (1 a 8 muestreados) | `found` (34.4) |
| `hc_v2/` | directorio nuevo en el dispositivo 49.6 con un archivo de 56 bytes nombrado con el hex del id de paquete | `found`; formato `unknown` |

Se lee como Falco contando las etapas de su propio pipeline (`inferred`): `event.logged` / `event.persisted` / `event.captured` están en la lib nativa; `wa:wa_analytics_captured` es un literal en `X/1fv` y `WAFalcoLoggerImpl`, no en nativo; `$#` es un literal en `X/0qC` (2.27.2.2). Unas 100 claves se parsean secuencialmente en el archivo 49.6. Un búfer fijo de 2 MiB con menos del 1% de ocupación es consistente con una tabla de tamaño prefijado (`inferred`).

### 10.6 Prefs adyacentes a Falco (solo nombres, dispositivo 49.6)

| Archivo | Claves |
|------|------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | por cuenta `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 Sellos de sincronización de reloj en la lib de Falco (2.27.2.2 frente a 49.6, `found` por diff de `strings`)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | todos ausentes |
| n/a | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | añade `_cancelled`, `_network_changed`, `_not_ready`, `_request_refused`, `_retry_refused`, `_timed_out` |

Que los sellos pasaran de una etiqueta tipo HMAC a campos de identidad de arranque es `inferred` por ausencia/presencia de strings; si la etiqueta sigue estando con clave es `unknown`; el código no se desensambló.

---

## 11. Caché de experimentos Lacrima (`files/lacrima/`)

La disposición de bytes, el trailer CRC y la lectura big-endian corregida están en [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). Resumen y adiciones:

| Elemento | Valor | Tier |
|------|-------|------|
| `experiments.bin` | 59 B (34.4 y dispositivo 49.6, ambas cuentas); `experiments.bin.lock` 0 B | `found` |
| Formato (lector 2.27.2.2 `X/07J`) | magic `LEXP` (`0x4c455850`), versión de 1 byte = 1, recuento de entradas u16 BE, por entrada longitud de nombre u16 BE + nombre + valor tipado (byte/short/int/long), trailer CRC32; "CRC mismatch, deleting experiments file" | `found` |
| Flags presentes | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`, valores cero | `found` (34.4 / 49.6) |
| Sidecars | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ variantes `.tmp`); escritura vía `experiments.bin.tmp`, "Atomic rename failed, falling back to direct write" | `found` (literales smali) |
| `libmlock.so` (nueva en 2.27.2.2, 42.048 B) | `MLockedFile.mlockBuffer/munlockBuffer`; el fallback registra "Failed to initialize mlocked file, using fallback" y luego "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | `found`; "fija el búfer en RAM" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4), 163.144 B (2.27.2.2) | `found` |
| Relación con AB props | propósito similar (caché de experimentos del cliente) pero un blob binario de 2 entradas frente a miles de props con código numérico; sin nomenclatura ni formato de cable compartidos | `found` (ausencia) / relación `unknown` |

---

## 12. `files/app_state/<slot>`: lápida de navegación de la UI

| Propiedad | Valor | Tier |
|----------|-------|------|
| Tamaño | exactamente 2.048 B, texto relleno con nulos, sin magic | `found` (34.4, dispositivo 49.6) |
| Nombre de slot | `0` en 34.4, `1` en el dispositivo 49.6; derivación no trazada para 2.27.2.2 | `unknown` |
| Contenido | primera línea numérica (descartada por el lector), luego tokens de etapa separados por saltos de línea | `found` |
| Tokens (34.4) | `AppInit Resume`, `AppInit End` | `found` |
| Tokens (dispositivo 49.6) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (más) | `found` |
| Tokens (código 2.27.2.2, `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | `found` |
| Lector | `UiNavigationPersistenceManager` (log: `uitombstone not initialized`), `BufferedReader`, primer `readLine()` descartado, relleno `\u0000` gestionado (era `X/0Bq` en 49.6) | `found` |
| Significado de la línea 1 (PID, contador de arranque, otro) | no la parsea el lector; descartado que sea una constante fija | `unknown` |

Se lee como una miga de pan de navegación de tamaño fijo para fallo/reinicio (`inferred`).

---

## 13. `files/e2e/`

Relevamiento 34.4: el directorio existía, 0 archivos. Dispositivo 49.6: **no existe** en ninguna de las dos cuentas. Ningún smali construye un directorio llamado `e2e` (los únicos literales `e2e` son tags de tipo de job como `SendE2eStatusJob`, `found`, 49.6). El estado Signal vive en `databases/axolotl.db` (WAL presente en el dispositivo 49.6; [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). Si alguna ruta de 2.27.2.2 crea `files/e2e/` no se volvió a comprobar (`unknown`).

---

## 14. Qué guardan localmente la telemetría y las cachés

| Almacén | Clases de datos guardadas | Identificadores almacenados | Tier |
|-------|-------------------|--------------------|------|
| Trazas QPL | temporización de peticiones, claves AB, `doc_id`, nombre de operación, flags de formato de payload | sin ids de cuenta observados en el conjunto de claves (`found`); los strings de claves AB exponen la pertenencia a experimentos | `found` |
| Config de muestreo QPL | reglas de muestreo, vocabulario de efectos AR, contexto de autenticación serializado | strings con forma de token y un id numérico de dispositivo/sesión (34.4) | `found` (34.4) |
| `cache/voip` | bitrates, RTT, pérdida de paquetes, duración de llamada, motivos de fin, recuento de participantes | IPs propias/del par con hash, id de grupo de participantes por llamada | `found` (34.4) |
| Falco `batch` | contexto de identidad/sesión | device id, family device id, session id, account id, actor id, uid (nombres de columna; valores no leídos) | `found` (esquema) |
| Falco `event` | eventos WAM shadow-logged + eventos nativos de Falco | `trace_id`, `debug_token`, sesión vía `identities_hash` | `found` (esquema) |
| Falco `claim` | claims de consentimiento/autorización | principal con hash | `found` (esquema) |
| Contadores de salud | contadores de etapa por evento | ninguno | `found` |
| Lacrima | flags de experimentos | clave `waxl_user_id` en `lacrima.xml` (solo nombre de pref) | `found` (nombres) |
| `app_state` | migas de pan de etapas de UI | primera línea numérica (significado `unknown`) | `found` |
| Cachés de red | entradas DNS, tickets TLS/QUIC y secretos PSK, payloads de componentes | nombres de host de CDN de WhatsApp; secretos de ticket/PSK | `found` / `inferred` para el contenido de tickets |
| `app_account_switching/accounts` | registro de cuentas | JID, LID, nombre visible, usuario por cuenta | `found` (nombres de clave) |

Retención (lo que el código o el formato realmente acota):

| Almacén | Cota | Tier |
|-------|-------|------|
| `thumb_decoded_cache` | LRU de 50 MiB | `found` |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | tope de 1 MiB | `found` (2.27.2.2) |
| Falco `claim` | TTL `expires_at` | `found` (columna) |
| Contadores de salud | búfer fijo de 2 MiB | `found` |
| `app_state` | fijo 2.048 B | `found` |
| `experiments.bin` | se borra ante discrepancia de CRC | `found` |
| PSK TLS / tickets | `ticketLifetime` por ticket (campo RFC 8446) | `found` (nombre de campo) |
| Cualquier entrada de `cache/` | expulsión por el SO | `found` (semántica del framework) |
| Archivos QPL, `cache/voip`, rotación y limpieza tras subida de Falco `event` / `batch` / `upload` | no determinado | `unknown` |

---

## 15. Resumen de deltas de versión

| Elemento | Captura 34.4 | Dispositivo 49.6 / código 49.6 | 2.27.2.2 |
|------|--------------|-------------------------|----------|
| `cache/` | 5,2 MB, ~35 subdirs | 14,9 MB, 43 subdirs | `unknown` |
| Clase PSK watls | `WatCache$WsPsk` | `WtCachedPsk`, `certs[]` añadido | `WtCachedPsk` confirmado |
| Bloks `DiskCacheMetadata` | 2 campos | + `responseWallClockTimestampMs` | confirmado |
| Configs `app_qpl` | 4 archivos | 5 archivos; int de versión + directiva Falco | `qpl_sampling_config_v2.%s` + literal de variante `_%s` |
| `cache/voip` | 6 archivos | 3 archivos | strings confirmados en `libwhatsapp.so` |
| `tigon_cache/` | ausente | presente (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` lo construye |
| FFLogger | 8 tablas, esquema v4 | + columnas de reloj, `user_version` 18 | strings de tablas/columnas idénticos a 49.6 |
| Sincronización de reloj Falco | n/a | strings de sello tipo HMAC | campos de identidad de arranque |
| Formato Lacrima | leído como u16 LE | CRC32 verificado, BE | confirmado; + `libmlock.so` |
| JSON `accounts` | 6 claves | + campos de logout, `paymentsOnboardedLid` | confirmado |
| `files/e2e/` | dir vacío | ausente | `unknown` |
| Artefactos WAEnhancer | presentes | ausentes | no están en el smali stock |

---

## 16. Distinciones clave

| No confundir | Distinción |
|----------------|-------------|
| Falco vs WAM | WAM define eventos y el formato de cable TLV; Falco es el logger/almacén de todo Meta por el que pasan las copias shadow en Android (`inferred`). Falco también registra eventos no WAM |
| QPL vs WAM | QPL = trazas de marcadores temporizados + su propia config de muestreo; sistemas independientes |
| Lacrima vs AB props | ambas son cachés de experimentos del cliente; distinto formato, escala y procedencia de plataforma |
| `watls-sessions` vs `tigon_http_client/*_resumption_fizz` | dos almacenes de reanudación TLS independientes: ruta CDN de medios específica de WhatsApp frente a la pila Tigon/Fizz compartida de Meta |
| `app_webview/` vs `cache/WebView` | perfil Chromium privado de la app frente a caché HTTP del WebView del sistema |
| `no_backup/` vs `cache/` | ambos excluidos de la copia; `no_backup/` no se expulsa, `cache/` sí |
| `amendment_outbox` vs tablas de FFLogger | el outbox es un almacén bladerunner separado, no está en `FFLogger.sql` |
| Capturas de dispositivo vs 2.27.2.2 | tamaños y contenidos provienen de builds anteriores; la evidencia de 2.27.2.2 son solo strings de código/lib |

---

## 17. Notas / límites

Solo análisis estático; nada de esto se ejercitó en tiempo de ejecución y no se interceptó tráfico. Todas las afirmaciones sobre datos de dispositivo provienen de relevamientos de disposición de archivos de otras builds (instalación de prueba 2.26.34.x, dispositivo 2.26.49.6); solo se leyeron nombres, tamaños y nombres de clave y columna, nunca valores. Los secretos presentes en los datos relevados (tokens incrustados en QPL, bytes PSK de TLS, blobs de reanudación de Tigon, identificadores de Falco, valores del registro de cuentas) se describen solo por ubicación y nombre de campo y no se reproducen. Los ids de clase ofuscados (`X/0nU`, `X/XeS`, `X/0C7`, `X/18L`, `X/07J`, `X/0Bw`, `X/1fv`, `X/EK6` y otros) son localizadores de 2.27.2.2 que rotan por build, no nombres estables.

Recomprobado con `rg` sobre el árbol apktool de 2.27.2.2 para este informe: presencia de `qpl_sampling_config_v2`, `watls-sessions`, `FLOWS_ENTRYPOINT_METADATA_CACHE`, `tigon_cache`, `thumb_decoded_cache`, `uitombstone`, `lacrima_poison_flag`, `DiskCacheMetadata`, `WtCachedPsk`. Todo lo demás se arrastra de la reverificación del 2026-12-30 del research archive, no se releyó.

| # | Elemento desconocido / sin verificar |
|---|---------------------------|
| 1 | Cualquier disposición, tamaño, recuento o contenido de archivo en el dispositivo para 2.27.2.2 (no existe data root 2.27.2.2) |
| 2 | Nombre de archivo y contenido en disco de `cache/watls-sessions` en 2.27.2.2 (el directorio de 49.6 estaba vacío) |
| 3 | Tasas de muestreo por marcador dentro de `qpl_sampling_config_v2.*` (grafo de objetos Java no deserializado) |
| 4 | Si las configs `app_qpl` de 49.6/2.27.2.2 siguen incrustando strings de token |
| 5 | Si la variante `qpl_sampling_config_v2_%s` es nueva respecto a 49.6 |
| 6 | Rotación/poda de archivos de traza QPL; si se escriben marcadores no de red; si `per_user` aparece en cada registro |
| 7 | Significado del entero inicial en `cache/voip/*.json`; expansión de `uaqc`; reversibilidad de `call_participants_identifier`; si los registros voip alimentan un evento WAM de llamada |
| 8 | Límites de campo de `tigon_http_client/dns` y `tigon_cache/dns`; contenido real de ticket de los blobs Fizz/mvfst (solo `inferred`) |
| 9 | Por qué `__disk_metadata` de Bloks se redujo de 332 B a 26 B en 49.6 |
| 10 | Si `FLOWS_ENTRYPOINT_METADATA_CACHE` es un `DiskLruCache` por clase en 2.27.2.2 (por nombre solo `inferred`); su ausencia en el dispositivo 49.6 |
| 11 | Esquema numérico de nombres de archivo de `Profile Pictures/` (derivado de JID/LID sin confirmar) |
| 12 | Origen de `cache/Crash Reports/ANR Variations`; si los archivos de fallos/ANR contienen JIDs o contenido |
| 13 | Semántica del prefijo de nombre de evento `_test$` |
| 14 | Si la convención `_shadow` de Falco está vinculada por código a `falcoName` de WAM; no se trazó ninguna ruta de código Falco-WAM de extremo a extremo |
| 15 | Estado estable de `collection_constraint` / `upload` (vacíos en 34.4) y filas de `buffer_event` |
| 16 | Si `amendment_outbox` persiste en un archivo; significado de los nuevos strings de outbox de 2.27.2.2 |
| 17 | Si la etiqueta del sello de sincronización de reloj de Falco sigue con clave tras los cambios de strings; código no desensamblado |
| 18 | Formato de archivo de `hc_v2/`; ancho exacto del contador de los registros de contadores de salud |
| 19 | Derivación del nombre de slot de `app_state` y significado de la línea 1 |
| 20 | Si algo crea `files/e2e/` en 2.27.2.2 |
| 21 | Inclusión en copia de seguridad de `app_qpl/`, `app_account_switching/`, `modules/`, `lib-assets/`, `files/falco/`, `files/lacrima/`, `files/app_state/` (reglas del manifiesto no releídas para este informe) |
| 22 | Qué directorios de caché se duplican por cuenta secundaria bajo `accounts/<dir_id>/` |
| 23 | Cambios a nivel de función nativa para los archivos de caché/telemetría en las 63 libs cambiadas (solo se comprobó la presencia de strings) |
| 24 | Contenido de las cachés de medios y de los almacenes Chromium de `app_webview/` (contenido nunca abierto) |
| 25 | Ruta de subida, cadencia y manejo en servidor de las filas `upload` de Falco y las trazas QPL (solo almacenamiento del cliente; no se documenta comportamiento de red) |

La Versión de la cabecera es 2.27.2.2 porque las afirmaciones a nivel de código (nombres, listas de campos, parseo de formatos) se comprobaron contra esa build; cada afirmación sobre disposición en dispositivo conserva su propia etiqueta de fuente.
