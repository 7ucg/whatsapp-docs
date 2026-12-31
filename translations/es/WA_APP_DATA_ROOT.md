<!-- src-sha1: db1fb0d1893b968bd7bf62d925fdbce2ba888b91 -->
# WhatsApp App Data Root — Full RE Report
**Versión:** 2.26.49.6 | **Fecha:** 2026-12-31
**Alcance:** mapa archivo por archivo del directorio de datos privado de la app Android (`/data/data/com.whatsapp`): disposición multicuenta, familias de `shared_prefs/`, cada base de datos SQLite, `files/`, `cache/`, pequeños directorios `app_*`, con propósito, escritor/lector, ciclo de vida y clase de sensibilidad por entrada. Solo estructura, sin valores

---

## 1. Resumen

### 1.1 Qué es este informe

| Elemento | Detalle | Tier |
|---|---|---|
| Fuente | Relevamiento estructural de una raíz de datos de consumidor 2.26.49.6 (extracción desde un dispositivo con root, 2456 archivos en 15 áreas de nivel superior, unos 346 MB) cruzado con el smali de 2.26.49.6. La extracción en sí es privada y no está en este repo | `found` |
| Método | Estático: listado de archivos, `PRAGMA`/`sqlite_master` sobre copias privadas, bytes de cabecera, nombres de claves y lectura de cadenas/sitios de llamada en smali. Nunca se leyeron filas de bases de datos ni valores de prefs | `found` |
| Regla de privacidad | Solo nombres de archivos, claves, tablas y columnas, formatos, tamaños y roles. Sin valores, JIDs, números, tokens, claves, texto de mensajes ni datos de contactos. Los archivos de clase secret se describen por su rol | n/a |
| Nada `tested` | Sin ejecución en vivo, sin afirmaciones de tráfico. Las afirmaciones de escritor/lector son `found` cuando un literal de archivo/clave/tabla figura en smali; el significado de la función es `inferred` cuando solo lo respaldan los nombres | n/a |
| Alcance de versión | El contenido es 2.26.49.6. Re-verificación para este informe: ~45 literales de nombres de archivos/BD (sección 12.2) están presentes en el smali de consumidor 2.27.2.2, lo que prueba solo continuidad de nombres, no propietarios ni disposición. Business (`com.whatsapp.w4b`) no fue relevado | `found` (nombres) |
| Ids obfuscados | Los ids estilo `X/...` y `X.0le` son localizadores de 49.6 y rotan en cada build; cada uno se empareja con una cadena o comportamiento estable. Las clases con nombre de paquete (`com.whatsapp...`, `androidx...`, `com.facebook...`) son estables | n/a |

### 1.2 Disposición de nivel superior

| Área (relativa a la raíz de datos) | Archivos | Detalle en |
|---|---:|---|
| `shared_prefs/` (nivel superior) | 261 | sección 3 |
| `accounts/<dir_id>/` (shared_prefs 158 archivos, más databases, files, cache, no_backup) | 158 prefs + árboles | secciones 2, 3.6 |
| `databases/` (19 bases de datos + compañeros WAL/SHM/journal) | 19 BDs | sección 4 |
| `files/` (+ `accounts/<id>/files/`) | unos 1200 | sección 5 |
| `cache/` (+ `accounts/<id>/cache/`) | 326 | sección 6 |
| `app_*`, `lib-assets/`, `modules/`, `no_backup/`, `code_cache/`, `app_webview/` | unos 65 | sección 7 |
| `app_account_switching/` | 2 | sección 2.3 |

### 1.3 Relación con otros informes

| Informe | Relación |
|---|---|
| `WA_LOCAL_STORAGE.md` | Vista a nivel de función (tablas y columnas clave de msgstore/wa/axolotl, crypt15, reglas de borrado, 2.26.41.6). Este informe es el inventario por archivo del dispositivo en 2.26.49.6; no repite el detalle de tablas y columnas |
| `WA_AB_PROPS.md` | Semántica del almacén `ab-props` y la capa MobileConfig (`params_map_v4_u*`), ver 5.7 |
| `WA_WAM_ANALYTICS.md` | Semántica de eventos WAM detrás de las prefs de telemetría y de `files/wam/` |
| `WA_NATIVE_LIBS.md` | Los 84 archivos `.so` en `files/decompressed/libs.spo/` |
| `WA_CLIENT_MOD_DETECTION.md` | Huella de mods dentro de una raíz de datos (sección 10 aquí) |
| `WA_APPSTATE_SYNC.md`, `WA_ACCOUNT_SECURITY.md`, `WA_LINKED_DEVICE_PAIRING.md` | Semántica de `sync.db`, archivos de claves de autenticación/contraseña, `companion_devices.db` |

### 1.4 Clases de sensibilidad utilizadas

| Clase | Significado |
|---|---|
| `secret` | Material de credenciales o claves, tickets, tokens |
| `identifier` | Id por instalación o por usuario, que contiene JID/LID/número |
| `content` | Texto derivado de mensajes, medios, URLs |
| `config` | Ajustes y cachés impulsados por el servidor o por AB |
| `telemetry` | Contadores y marcas de tiempo que alimentan analítica |
| `none` | Assets públicos, contabilidad genérica |

---

## 2. Disposición multicuenta

### 2.1 Raíces

| Elemento | Hallazgo | Tier |
|---|---|---|
| Cuenta primaria | Usa los `databases/ files/ shared_prefs/ cache/ no_backup/ code_cache/` simples de nivel superior. Su `dir_id` en el registro es la cadena vacía | `found` (registro), `inferred` (lectura) |
| Cuenta secundaria | Vive bajo `accounts/<dir_id>/{databases,files,cache,no_backup,code_cache,shared_prefs}`. Esta extracción tiene `1013` con datos; `1008` y `1009` son esqueletos vacíos (nunca registrados, los ids no se reutilizan) | `found` |
| Envoltorio de contexto | La base de la aplicación envuelve el contexto base en un `ContextWrapper` cuya etiqueta de log es `FileSystemInterceptingContextWrapper` (`X/00B`); redirige `getFilesDir`, `getCacheDir`, `getCodeCacheDir`, `getNoBackupFilesDir`, `getDir`, `getDatabasePath`, `openOrCreateDatabase` y afines a un proveedor con alcance de cuenta (`X/06y`) una vez activado el flag "ultralight ready" | `found` |
| Constructores de rutas | `X/06y` construye `<dataDir>/accounts/<dirId>/<cache\|files\|databases>`; `X/59Y` es un resolvedor de solo lectura usado para abrir los archivos de una cuenta inactiva; `X/06A` construye el prefijo `accounts/` y valida `<dir_id>` (solo dígitos, como máximo 10 bytes) | `found` |
| Excepción de BD global | `account_switcher.db` (+ `-wal`/`-shm`) queda excluida del alcance por cuenta y permanece en el nivel superior; sobrevive a los borrados por cuenta (`deleteDefaultAccountDirectories` la excluye) | `found` |
| Modelo de procesos | Una cuenta por proceso; `AccountSwitchingActivity` corre en su propio proceso `:account_switching`; un cambio reescribe `active_account` y luego mata el proceso | `found` |
| Lecturas de cuentas inactivas | `X/59h` (`AccountSwitchingFileManager`) abre en solo lectura `msgstore.db`, `wa.db`, `chatsettings.db` de otra cuenta para notificaciones; `X/55R` recorre `/proc/self` en busca de archivos borrados bajo `accounts/<id>/` (diagnóstico, rol `inferred`) | `found` / `inferred` |

### 2.2 Resolución de la cuenta al arrancar

| Paso | Comportamiento | Tier |
|---|---|---|
| 1 | Leer `app_account_switching/active_account` (dígitos, el directorio debe existir) | `found` |
| 2 | Ausente o inválido: parsear `app_account_switching/accounts`, elegir una cuenta que no haya cerrado sesión | `found` |
| 3 | Registro inutilizable: escanear `accounts/<digits>/` en busca de `files/me` más `shared_prefs/startup_prefs.xml` (o `.bak`) cuyo int `registration_state` marque una cuenta registrada | `found` |
| Operaciones de cambio | Métodos de `AccountSwitchingContentProvider.call()`: `add_account`, `abandon_add_account`, `switch_account`, `remove_account`, `kill_process`; `accounts.bak` es una copia de seguridad transitoria alrededor de una operación de cambio; existe un archivo de punto de control de recuperación ante fallos (nombre sin resolver) | `found` |

### 2.3 `app_account_switching/`

| Archivo | Formato | Rol | Escritor / lector | Clase | Tier |
|---|---|---|---|---|---|
| `accounts` (354 B) | JSON: `allAccounts` (array de cadenas codificadas en JSON), `current_max_multi_account_unique_dir_id` (int, solo crece). Claves de los elementos en disco: `dir_id`, `lid`, `jid`, `name`, `username`, `is_external_media_location_user_scoped`; el código también conoce `is_logged_out`, `logged_out_timestamp_ms`, `logout_reason` (`USER_INITIATED`, `FORCED_REGISTRATION`), `paymentsOnboardedLid` | Registro de todas las cuentas de la instalación | `X/19a` (`AccountsRegistryFile/readJson/writeJson`, `AccountSwitchingDataRepo`) reescribe todo el archivo al agregar, cerrar sesión, iniciar sesión, cambiar nombre/username; `X/06A` lo itera al arrancar | `identifier` | `found`; "dir_id vacío = primaria" `inferred` |
| `active_account` (0 B aquí) | Texto, id de directorio | Qué cuenta abre el próximo arranque de proceso; vacío = primaria | `X/06A` lee al arrancar, escribe al cambiar | none | `found` (rutas), `inferred` (vacío = primaria) |

---

## 3. `shared_prefs/`

### 3.1 Cómo se producen los archivos

| Elemento | Hallazgo | Tier |
|---|---|---|
| Fábrica | `SharedPreferencesFactory` (`X/03h`, `A05(name)`) devuelve el propio `LightSharedPreferences` de WhatsApp (V1 `X/0HQ`, V2 `X/08K`, escritor en segundo plano, hilo planificador `light-prefs-save-scheduler`, copia `.bak`); solo algunos nombres pasan por `Context.getSharedPreferences` de Android | `found` |
| Formato en disco | XML `<map>` estándar de Android (string/int/long/float/boolean/set), por lo que los archivos parecen prefs ordinarias. Un archivo abierto pero vacío es el `<map />` de 65 bytes | `found` (formato), `inferred` (vacío = 65 B) |
| Enrutamiento | Override de `getSharedPreferences` de la aplicación: un proceso aislado o "ultralight not ready" fija el nombre a la ruta del sistema (`shared_prefs/` de nivel superior para toda cuenta); en otro caso la fábrica, que escribe bajo el `shared_prefs/` de la cuenta activa | `found` |
| Prefs globales del dispositivo | 9 nombres están ligados a `files/shared_prefs/`; 2 existen en esta extracción: `account_switching_session_device_prefs.xml` (65 B), `ml_retention_device_prefs.xml` (409 B) | `found` (nombres), `inferred` (pertenencia) |
| Registro de nombres | `X/07n` (`SharedPreferenceGuardrailConstants`) contiene seis conjuntos de nombres, ver 3.2 | `found` |
| Contadores de acceso | `X/07w` mantiene `getterCounter`/`editorCounter` por archivo (instrumentación de acceso a prefs, `inferred`); la lista de exentos incluye `ab-props`, `ab-props-backup`, `ab-prechatd-props`, `keystore`, `dropped_wam_events` | `found` |
| Precarga asíncrona | `X/M1p` (`SharedPrefsAsyncInit`) lee una clave de cada uno de `tos_gating_prefs`, `username_prefs`, `status_prefs`, `stickers`, `wabai_consent_prefs` y otros en un hilo de segundo plano | `found` |
| Plantillas de nombres | `com.whatsapp_preferences` es `com.whatsapp` + `_preferences`; los archivos con sufijo `_light`, `_waffle_client_cache`, `_daily_events` siguen el mismo patrón | `found` |
| Delta de inventario | 87 archivos son nuevos respecto a un relevamiento anterior de 190 archivos, 14 archivos antiguos desaparecieron (según el research archive) | `found` (según el research archive), no recontado |

### 3.2 Conjuntos guardrail (`X/07n`, 49.6)

| Conjunto | Comportamiento | Miembros de ejemplo presentes en la extracción | Tier |
|---|---|---|---|
| `A02` | `allowAccessDuringAppInit` forzado a activado | `ab-props`, `ab-prechatd-props`, `startup_prefs`, `com.whatsapp_preferences` | `found` |
| `A03` | `allowAccessDuringColdStart` forzado a activado | `com.whatsapp_payment_preferences`, `critical_event_client_prefs`, `companion_mode_prefs`, `anr_shared_prefs`, `accounts_center_registration_prefs`, `scam_detection_prefs` | `found` |
| `A04` | Exento de la aserción blanda "Too many writes in the file" (límite de 50 cambios pendientes, `X/08K`/`X/0HQ`) | `network_resources_pref`, `usernames_prefs`, `com.whatsapp_preferences_light`, `status_engagement_daily_preferences_v1`, `com.whatsapp.psa.qp_surface` | `found` |
| `A05` | `MULTI_ACCOUNT_MANAGED_PREFS`: deben abrirse mediante `MultiAccountSharedPreferencesFactory` (`X/3jn`); la fábrica simple lanza la aserción "Pref not allowed to instantiate using SharedPreferencesFactory" | `meta_saves_prefs`, `hatch_group_agent`, `multi_account_metadata` | `found` |
| `A00`, `A01` | No se localizó ningún lector fuera de `X/07n`; propósito desconocido | n/a | `unknown` |

### 3.3 Inventario por familia (`shared_prefs/` de nivel superior)

Cada archivo siguiente se abrió mediante la fábrica salvo que se indique otra cosa. "empty" = mapa de 65 bytes en el momento de la extracción (conjunto de claves tomado del código, rol `inferred`).

#### Configuración remota, AB props, experimentos, modelos

| Archivo(s) | Propietario (49.6) | Rol | Clase | Tier |
|---|---|---|---|---|
| `ab-props.xml` (422 KB, 8496 claves) | `X/07Q`, `X/0CD`, `X/M4h` | Almacén vivo de AB props. Las filas `ab_table_*` en `wa_props` de `wa.db` NO son AB props (4.4) | `config` | `found` |
| `ab-props-backup.xml` (405 KB, 8150 claves) | `X/M4h`, `X/4ud`, `X/0A2` | Instantánea AB de última versión conocida buena | `config` | `found` |
| `ab-prechatd-props.xml` (empty) | `X/0CI` | AB props obtenidas antes de la conexión de chat | `config` | `found` |
| `ab-private-abprop.xml`, `odml_experiment_integrity.xml` | `PrivateABExpFetcher` (`X/0DX`), `com.whatsapp.infra.privateexp` | Experimentos privados (anónimos); contabilidad de sal/integridad del experimento de scam con ML en el dispositivo | `identifier` | `found`; rol de la sal `inferred` |
| `groupAbProps.xml` (16 KB, 220 claves), `dynamicString.xml`, `default-cask-metadata.xml`, `early_access_shared_prefs.xml`, `embeds_prefs.xml`, `embeds_model_config_prefs.xml`, `extensions_prefs.xml` | varios | AB props por grupo, metadatos de cadenas dinámicas, metadatos del registro de rutas Cask, flag de acceso anticipado, configuración de modelos de embeds | `config` | `found` |
| `mc_fetch_tracker.xml` | `MobileConfigFetchCoordinatorImpl` | Última versión y hora obtenidas del endpoint de configuración por cuenta (endpoints `erlang_ep`, `www_ep`, `igserver_ep`) | `config` | `found` |
| `network_resources_pref.xml` (3.3 KB) | Descargador de recursos de red | Estado de descarga de assets CDN bajo demanda (ver 5.2) | `config` | `found` |
| `critical_event_client_prefs.xml` | `CriticalEventConfigManager` (`X/3jy`) | Tabla de muestreo del cliente para logs de eventos críticos; se borra al actualizar la app (`build_version`) | `config` | `found` |
| `BaseXGBRankerModelManager.xml`, `ml_prefs.xml`, `integrity_ai_model_config.xml`, `integrity_ai_telemetry.xml` | Gestores de modelos ML | Caché del modelo ranker ML de Status; manifiesto del conjunto de modelos on-device de integridad (digests, ubicaciones CDN) | `config` | `found` |
| `ohai_key_config.xml`, `bot_pki_crl_prefs.xml` | `WaOhaiClient`, PKI de bots | Caché de la configuración de claves HPKE de OHTTP; caché de la lista de revocación de certificados de bots/IA (datos públicos) | `config` | `found` |
| `bloks.xml`, `bloks_device_gpu_memory.xml` | Meta Bloks | Índice de la caché en disco de UI dirigida por servidor, estimación de memoria GPU | `config` | `found` |

#### Identidad, registro, autenticación, vinculación

| Archivo(s) | Propietario (49.6) | Rol | Clase | Tier |
|---|---|---|---|---|
| `startup_prefs.xml` (3.5 KB, 56 claves) | `WaStartupSharedPreferences` (`X/08J`), clave de esquema `startup_migrated_version` (versión inicial 21) | Estado de inicialización temprana: última versión de la app iniciada, flags de actualización/verificación forzada (`force_db_check`, `force_backup_check`), `registration_state`; también parseado a mano para otras cuentas (`X/X4V`) | mixed | `found` |
| `reg_prefs.xml` (25 claves), `register_phone_prefs.xml`, `registration.verifyphone.VerifyPhoneNumber.xml`, `registration.app.*` (2, empty) | `RegistrationSharedPreferences` (`X.0DA`), clave de esquema `reg_migrated_version` | Estado del flujo de registro por número telefónico (solicitud de código, OTP, promoción de passkey, token) | `identifier` | `found` |
| `keystore.xml` (2 KB) | `AuthKeyStore`/`ServerStaticKeyStore` (`X.17A`), rotación `X.M4u` | Par de claves estáticas Noise del cliente en dos copias cifradas (alias AES del Android Keystore y derivada de contraseña), claves estáticas del servidor fijadas (clásicas y PQ), estado de rotación | `secret` | `found` |
| `wacrypto.xml` | `X/4nm` | Flag `signed_prekey_id_seed_migration_completed` (ids de signed prekey basados en semilla) | `config` | `found` |
| `consent.xml`, `age_experience_prefs.xml`, `tos_gating_prefs.xml`, `security_prefs.xml` | `WaConsentStore`, destino de migración de `X/08J` | Consentimiento de edad/fecha de nacimiento, flags de experiencia por edad, restricción por ToS, interruptores de privacidad (modo defensa, detección de espionaje) | `identifier`/`config` | `found` |
| `username_prefs.xml`, `usernames_prefs.xml`, `push_name_banner.xml`, `contacts.xml` | funciones de username | Estado del username, banner del push-name, caché del nombre propio | `identifier` | `found` |
| `companion_mode_prefs.xml`, `mft_trusted_device_prefs.xml`, `wa_tethered_epoch1.xml`, `wa_tethered_shortcake_recovery.xml` (empty) | `WhatsappTrustedDeviceRegistrar`, código de companion tethered | Estado del modo companion, caché de registro de dispositivo de confianza, época tethered / recuperación Shortcake | `config` | `found` |
| `multi_account_metadata.xml` | `MultiAccountSharedPreferences` (`X/58J`, `X/44X`) | `badge_count`, `last_active_timestamp_ms`, `unread_messages_count`, `last_buzzed_timestamp_ms`; se lee entre cuentas para la lista del selector | `identifier` | `found` |
| `canonical_ent_credentials.xml`, `canonical_ent_auth_v2_*` (2), `fb_credentials_prefs.xml` (27 KB), `foanative_sharedprefs.xml`, `account_linking_prefs.xml`, `accounts_center_registration_prefs.xml` | `X/17L`, `X/17I` (`FBCredentialsStore`), `X/Lis` | Cachés de vinculación de cuentas Meta/Facebook y de credenciales de entidad canónica; estado del vínculo con Accounts Center; esquema de cifrado `inferred` a partir de cadenas de log | `secret`/`config` | propietario `found` |
| `acs_ohai_single_use_token_pool.xml`, `acs_token_WA_<Name>.xml` (14 archivos, uno por caso de uso) | `AcsTokenRepository` (`X/X37`, `X/XST`) | Tokens ACS de un solo uso y por caso de uso para solicitudes OHAI/private-processing | `secret` | `found` |
| `com.google.android.gms.appid.xml`, `com.google.firebase.messaging.xml`, `FirebaseHeartBeat<b64>+<b64>.xml` | SDKs Firebase/GMS | Almacén de instance-id/token FCM, flag de inicialización de mensajería, heartbeat del SDK | `secret` (appid), `telemetry` | `found` |
| `tee_prefs.xml`, `hatch_*` (ver familia AI) | Cliente TEE | Estado del cliente OHTTP/TEE | `config` | `found` |

#### Estado principal de la app, backup, migración

| Archivo(s) | Propietario (49.6) | Rol | Clase | Tier |
|---|---|---|---|---|
| `com.whatsapp_preferences_light.xml` (38.7 KB, 276 claves) | `WaSharedPreferences` | Almacén principal del estado de la app; también guarda hashes de manifiesto `downloadable_*` y otros secretos por rol | mixed, contiene `secret` | `found` |
| `com.whatsapp_preferences.xml` (14 claves) | prefs predeterminadas de la impl. del sistema | Prefs predeterminadas de la app | mixed | `found` |
| `backup_prefs.xml` (3.1 KB), `backup_ui_prefs.xml` (empty), `vault_backups.xml` | `X/1Se`, `X/Ljb`, `X/M3P` | Estado de backup en Google Drive y local, flags de UI, estado del vault (descarga de medios) | `config` | `found` |
| `chat_transfer_prefs.xml`, `migration_export.xml`, `nc_prefs.xml`, `nc_cannot_restore_prefs.xml` (empty), `contacts_restore_state.xml`, `contact_sync_prefs.xml` | código de transferencia/exportación/backup de contactos | Estado de transferencia entre dispositivos; caché de parámetros de clave de exportación multiplataforma; estado de backup/restauración de contactos nativos; temporizadores de sincronización de contactos | `config` | `found` |
| `route_selector_prefs.xml` (1.2 KB) | `RouteSelector` (`X.0cZ`) | Resultado en caché de `media_conn` para la selección del host de medios | `config` | `found` |

#### Mensajería, grupos, status, stickers, UI

| Archivo(s) | Rol | Clase | Tier |
|---|---|---|---|
| `block_reasons_prefs`, `report_reasons_prefs`, `broadcast_capping_pref_file`, `disappearing_mode_prefs`, `scheduled_message`, `events_prefs`, `events_unread_prefs`, `group_bulk_add`, `group_preferences`, `group_status_end_card_prefs`, `group_member_tag_companion_device_capabilities`, `regregistration_recovery` | Cachés y contadores por función (lista de motivos de bloqueo, motivos de reporte, PSA de límite de difusión, modo de mensajes temporales, mensajes programados, Events, alta masiva en grupos, tarjeta final de status de grupo, recuperación de etiquetas de miembro de grupo tras re-registro) | `config`/`identifier` | `found` |
| `status_prefs` (17 claves), `status_ranking_prefs` (9 claves), `status_client_prefs`, `status_logged_qp_events`, `updates_tab_prefs`, `chat_theme_save_audience` (empty) | Estado de Status y de la pestaña Novedades, estadísticas del modelo de ranking y marcas de tiempo de ejecución, deduplicación de eventos QP | `config`/`telemetry` | `found` |
| `stickers.xml` (16 claves), `pref_sticker_shared_file`, `music_prefs`, `newsletter_prefs`, `imagine_session`, `ptt_prefs` (empty), `preloads_prefs` (empty) | Contadores y flags de migración del selector de stickers, estado de música, canales y sesión imagine | `telemetry`/`config` | `found` |
| `settings_preference`, `interop_ui`, `interop_badge_prefs`, `badging_pref_file`, `pixel_besties`, `bug_reporting_pref_file`, `conversation_feature_usage_prefs`, `nudge_impressions`, `p2p_pills_thread_entry_point`, `unseen_marketing_message_count`, `not_interacted_marketing_message_count`, `marketing_opt_out` | Estado de UI: ajustes, caché de UI de interop de la UE e insignia, insignia del launcher, superficie de integración exclusiva de Pixel, tooltips, nudges, contadores de marketing | `none`/`config` | `found` |
| `user_notice_prefs`, `user_notice_cms_prefs` (empty), `privacy_disclosure_store.xml` (354 KB, 143 claves), `privacy_disclosure_icon_attempts` (empty), `privacy_highlight` (empty) | Estado de avisos al usuario / divulgación de privacidad; el almacén contiene registros por divulgación y contadores `repeat_last_index_<id>` / `repeat_last_ts_<id>` (archivos en 5.2) | `config` | `found` |

#### Llamadas, medios, red

| Archivo(s) | Rol | Clase | Tier |
|---|---|---|---|
| `voip_prefs.xml` (4.5 KB, 35 claves), `ongoing_call_prefs`, `voip_time_series_pref` (empty), `unacked_call_stanzas` (empty), `voicemail_pref` (empty), `outgoing_offer_tracker` (empty) | Caché de capacidades de cámara/audio/códec (`voip_camera_info_<id>_api_2`, flags de códec), contabilidad de la llamada anterior, pistas de filtrado de llamadas, valoración de llamadas | `config`/`telemetry` | `found` |
| `media_bandwidth_shared_preferences_new` / `_v2` / `_v4` (9.7 KB), `media_daily_usage_preferences_v1` (4.8 KB), `media_experience_id_daily_event_preferences`, `media_engagement_daily_preferences_v1` (empty), `media_user_engagement_daily_preferences` (empty), `offline_resume_metrics` (empty), `delay_handler_shared_preferences_v1` (empty) | Estado del estimador de ancho de banda (`BandwidthManagerV4`, `X.1II`, almacén `X.1LN`; coexisten tres generaciones), acumuladores diarios de uso de medios, estado del gestor de descargas diferidas | `telemetry`/`config` | `found` |
| `ntp-scheduler.xml` | Estado del job de sincronización de reloj NTP | `config` | `found` |

#### Business, comercio, pagos, anuncios

| Archivo(s) | Rol | Clase | Tier |
|---|---|---|---|
| `biz_opt_out`, `biz_integrity_logger`, `biz_integrity_logger_settings`, `biz_integrity_signals_rate_limit_store`, `bizIntegrityTelemetry` (secreto de thread-id), `com.whatsapp.biz.analytics_biz_intent_store`, `com.whatsapp_business_directory`, `pref_business_mm_disclosure` | Contadores de interacción de business, límite de tasa de obtención de señales de integridad, estado de búsqueda en el directorio (texto de ubicación, `PII`), hora de sincronización de opt-out | `telemetry`/`secret` (uno) | `found` |
| `WAMO_PREFERENCES.xml` (9 claves), `wamo_afs_pref`, `wamo_media_expiration_preferences`, `wabai_consent_prefs` (los tres empty) | Prefs de anuncios/monetización Wamo (`X/J2d`) | `config` | `found` |
| `ctwa_deeplink_rendering_content`, `ctwa_user_journey_metadata`, `entry_point_conversions_for_sending` (todos empty) | Almacenes Click-to-WhatsApp indexados por JID de business (base `X/5qg`, `JidKeyedDoubleWriteSharedPreferencesStore`; valor = JSON del conversor) | `identifier` | `found` |
| `com.whatsapp_payment_preferences`, `payment_daily_usage_preferences`, `payment_handle_prefs`, `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `hybrid_payment_methods_used`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | Prefs relacionadas con pagos (todas empty aquí: los pagos no están activos en el dispositivo) | `config` | `found` |
| `com.whatsapp.psa.qp_surface.xml` (19 claves) | Estado de impresiones de la superficie Quick Promotions (payloads en `qp_payload.db`) | `telemetry` | `found` |

#### Meta AI, Hatch, Muse, procesamiento privado

| Archivo(s) | Rol | Clase | Tier |
|---|---|---|---|
| `bonsai_prefs`, `meta_ai_prefs`, `meta_ai_read_only_decision`, `private_ai_prefs`, `ai_subscription_prefs` (`AiSubscriptionUsageRepository`), `nova_promo_eligibility`, `subscription_pref_file`, `subscription_ui_prefs` | ToS de Meta AI y hora de obtención de comandos de bot, decisión de solo lectura de IA, estado de private-AI, caché de suscripción a Meta AI | `config` | `found` |
| `hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_device_node`, `hatch_muse_network_status`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_peer_pairing_card_states`, `hatch_seen_artifacts_prefs`, `hatch_linked_status_prefs`, `hatch_primary_feature_reads`, `hatch_primary_feature_values`, `jarvis_workspace_link_prefs`, `muse_channel_status`, `muse_chat_list_fab`, `muse_default_assistant_primary_feature` | Rastreadores de device-node, emparejamiento, aprobación y artefactos de Hatch (plataforma de agentes Meta AI, `com.whatsapp.hatch.*`); la mayoría están empty y se crean de forma diferida, se borran al desvincular o al cambiar de cuenta. `hatch_abra_token_prefs` contiene un token cifrado ligado a `owner_lid` (`ciphertext`, `iv`) | `secret` (token abra), `none` | `found` (propietarios), conjuntos de claves desde el código |

#### Contadores de telemetría e integridad

| Archivo(s) | Rol | Clase | Tier |
|---|---|---|---|
| `chatCounts.xml`, `consumer_disclosure_events.xml`, `bizIntegrityTelemetry.xml` | Contadores WAM por chat; cada uno lleva un secreto de thread-id (clave HMAC seudónima) | `telemetry` + `secret` | `found` |
| `chat_display_name_logging`, `chat_message_engagement_pref`, `conversationSketch`, `core_health_event_pref_file`, `app_health`, `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `single_emoji_message_daily_logging_pref`, `soccer_ball_reaction_animation_prefs`, `status_engagement_daily_preferences_v1`, `transcription_daily_logger`, `daily_metrics_prefs`, `epl_alpha_daily_prefs`, `field-stats-events-sampling`, `http_logging_reliability` | Contadores diarios y por sesión que alimentan eventos WAM (varios empty) | `telemetry` | `found` |
| `thread_interaction_<Type>ThreadInteractionData.xml` (7: Ai, Biz, CoreConsumer, Integrity, Notification, PrivateIntegrity, Voip), `thread_interaction_at_creation_store`, `thread_interaction_conf`, `thread_interaction_p2p_read_rate` (22 KB) | Telemetría de engagement por chat, un objeto por chat; las listas de campos se corresponden con eventos `wam_thread_interaction_data_*` | `telemetry` | `found` |
| `receiver_logging_daily_harm` (17 KB), `receiver_logging_harm_config`, `receiver_logging_unprocessed_notifications` (empty), `scam_detection_prefs`, `integrity_ai_*` | Canal de señales de daño del lado del receptor, detección de scam on-device | `telemetry` | `found` |
| `wam_prefs`, `wafalco`, `anr_shared_prefs`, `lacrima`, `notif_flow_orphan_tracker` (empty) | Contadores de inicialización WAM/Falco, estado de subida de ANR/crashes, biblioteca de sesiones de crash Lacrima (`com.facebook.errorreporting.lacrima`) | `telemetry` | `found`; significado de `no_init` en `wafalco` `inferred` |

#### Prefs de SDK de terceros (no es código de WhatsApp)

| Archivo | Propietario | Tier |
|---|---|---|
| `AwOriginVisitLoggerPrefs.xml`, `WebViewChromiumPrefs.xml` | Chromium / proveedor Android System WebView | `inferred` |
| `GeoMonitoringSharedPref.xml`, `com.google.geo_sdk.PREFERENCES_FILE.xml`, `com.google.maps.api.android.lib6.drd.PREFERENCES_FILE.xml` | SDK de Google Maps/geo ejecutado desde GMS (no está en el código del APK) | `inferred` |
| `com.google.mlkit.internal.xml` | Instance id del SDK ML Kit | `found` |
| `FirebaseHeartBeat*`, `com.google.android.gms.appid`, `com.google.firebase.messaging` | Firebase / GMS | `found` |

### 3.4 Archivos de prefs de clase secret (solo rol)

| Archivo | Rol secret |
|---|---|
| `keystore.xml` | Copias del par de claves estáticas Noise del cliente, claves estáticas del servidor fijadas |
| `acs_token_WA_*`, `acs_ohai_single_use_token_pool` | Tokens ACS / de un solo uso |
| `canonical_ent_credentials`, `fb_credentials_prefs` | Cachés de credenciales de cuentas Meta |
| `com.google.android.gms.appid` | Almacén FCM / instance-id |
| `chatCounts`, `consumer_disclosure_events`, `bizIntegrityTelemetry` | Secretos HMAC de thread-id |
| `hatch_abra_token_prefs` | Token Abra cifrado |
| `com.whatsapp_preferences_light` | Contiene secretos entre sus 276 claves |

### 3.5 Particularidades

| Particularidad | Detalle | Tier |
|---|---|---|
| Las A/B props no están en `wa.db` | Viven en `ab-props.xml` (almacén `X/07Q`); las filas `ab_table_*` en `wa_props` son el punto de control de reconstrucción de la libreta de direcciones (`AbTableInitStore`); `ab_table_init_prefs.xml` ya no existe | `found` |
| Tres generaciones de ancho de banda | `media_bandwidth_shared_preferences_new`, `_v2`, `_v4` coexisten; solo `_v4` es la actual (`BandwidthManagerV4`) | `found` (v4), `inferred` (las otras obsoletas) |
| Los mapas vacíos son claves que el código puede escribir | Muchos archivos de 65 bytes son almacenes creados de forma diferida; la ausencia de claves no es ausencia de la función | `inferred` |
| Prefs sin resolver | `force_wadb_check` se lee de un archivo de prefs desconocido; no se rastreó el efecto de los flags de config `A00`/`A02`/`A03` dentro del constructor de light-prefs | `unknown` |

### 3.6 Gemelo por cuenta (`accounts/1013/shared_prefs/`, 158 archivos)

| Hecho | Detalle | Tier |
|---|---|---|
| Solapamiento | 155 nombres existen en ambos alcances, 106 solo en el nivel superior, 3 solo bajo `accounts/1013` | `found` |
| Lectura | La cuenta activa en la captura era la primaria, por lo que el nivel superior es "alcance primario + global + ruta del sistema"; la mayoría de los nombres solo de raíz se explican mejor como "la cuenta 1013 nunca usó la función" | `inferred` |
| Cobertura del gemelo | De los 14 archivos `acs_token_*` solo `acs_token_WA_StatusMusic.xml` tiene gemelo de cuenta; los tamaños de gemelos por archivo están en el research archive | `found` |
| `no_backup` | `accounts/1013/no_backup/` solo contiene `com.google.android.gms.appid-no-backup` (0 B) | `found` |
| Lectores entre cuentas | `multi_account_metadata.xml` y `startup_prefs.xml` (nombres de clave `registration_state`, `push_name`, `self_user_name`) de una cuenta inactiva se leen sin cambiar a ella | `found` |

---

## 4. `databases/`

### 4.1 Inventario

Todas se abren mediante helpers de la app con WAL activado (`X/0h0`, `X/0h1` "SchemaApiSQLiteOpenHelper" llaman a `setWriteAheadLoggingEnabled(true)`) salvo que se indique otra cosa. "acct" = existe una copia en `accounts/<id>/databases/`.

| Base de datos | Alcance | `user_version` | Rol | Helper (49.6) | Clase | Tier |
|---|---|---:|---|---|---|---|
| `msgstore.db` | acct | 1 | Mensajes, chats, grupos, llamadas, pagos, canales (4.2) | `X/0GH` | `content` | `found` |
| `wa.db` | acct | 95 | Contactos, listas de bloqueo, perfiles de business/bots, props (4.3) | `X.0le` | `identifier` | `found` |
| `axolotl.db` | acct | 40 | Estado Signal/PQ: identidades, prekeys, kyber prekeys, sesiones, sender keys, colas de stanzas entrantes | `X/FX8`, `X/0h2` | `secret` | `found` |
| `sync.db` | acct | 54 | Colecciones y mutaciones de app-state sync, mutaciones pendientes, estado de history-sync, mensajes peer, errores de re-subida de medios | `X/26g` | adyacente a `secret` | `found` |
| `status.db` | acct | 2 | Almacén de Status (stories) separado de msgstore | `X/1rX` | `content` | `found` |
| `stickers.db` | acct | 53 | Packs instalados/descargables/de terceros, recientes, búsqueda de stickers de avatar, sonidos de stickers | `X/6IL` | `identifier` | `found` |
| `media.db` | acct | 29 | Estadísticas de jobs de medios, estado de descarga Express Path, flags de notas de voz en borrador, mapa de ids de medios compartidos, historial de búsqueda | `X/0na` | `identifier` | `found` |
| `events.db` | acct | 20 | Caché de Events (estilo calendario, RSVP); se elimina y recrea al subir/bajar de versión | `X/6IK` | `identifier` | `found` |
| `location.db` | acct | 2 | Estado de compartir ubicación en vivo (`location_sharer`, `location_cache`, `location_key_distribution`) | `X/6IJ` | `identifier` | `found` |
| `payments.db` | acct | 5 | Caché de pagos (`methods`, `contacts`, `tmp_transactions`, `receipts`) | `X/6IM` | `identifier` | `found` |
| `qp_payload.db` | acct | 1 | Payloads de Quick Promotions (`quick_promotion_payload`) | `X/6IC` | `config` | `found` |
| `chatsettings.db` | acct | 1 | Ajustes de apariencia/notificación por chat (`settings` y 3 tablas más) | `X/0ha`, almacén `X/0hK` | `identifier` | `found` |
| `commerce.db` | acct | 1 | Carrito de business del lado comprador y promociones aplicadas (5 tablas) | `X/6IA`, `X/LZM` | `identifier` | `found` |
| `companion_devices.db` | acct | const. de código 27 | Lista de dispositivos vinculados, capacidades, límites de history-sync (4 tablas) | `X/1RR`, `X/6IN` | `identifier` | `found` |
| `daily_metrics.db` | acct | 9 | Acumuladores de analítica de una vez al día (13 tablas; 14 en la copia de la cuenta, extra `updates_tab_daily`) | `X/6IE` | `telemetry` | `found` |
| `_jobqueue-WhatsAppJobManager` | acct | 1 | Cola de jobs persistente (`queue(_id, item, encrypted)`), rollback journal, no WAL | `X/Evu`, `X/Exv` | `content` | `found` |
| `backup.db` | global | 0 (cabecera; versión en `backup_props`) | Inventario de backup en la nube y contabilidad de descarga de medios (vault) (`backups`, `local_files`, `remote_files`, `offloaded_media`) | `X/26h` | `config` | `found` |
| `account_switcher.db` | global | 4 | Buzón de notificaciones de cuentas inactivas (`notifications`, `props`) | clases de notificación multicuenta | `identifier` | `found` |
| `emojidictionary.db` | global | 1 | Índice de búsqueda por palabra clave de emojis (`emoji_search_tag`) | `X/6I4`, `X/7RA` | `none` | `found` |
| `com.google.android.datatransport.events` | global | 5 | Búfer offline de eventos del SDK Google Transport (ML Kit, logging de FCM, `GDT_CLIENT_METRICS`), rollback journal | SDK de Google (`X/02Y`, `X/031`) | `telemetry` | `found` |
| `no_backup/androidx.work.workdb` | por acct (particularidad de ruta) | 23 | BD de jobs de WorkManager (`WorkSpec`, `WorkTag`, `WorkName`, `Dependency`...) | AndroidX Room | `config` | `found` |

### 4.2 Contenedor `msgstore.db`

| Hecho | Detalle | Tier |
|---|---|---|
| Formato | SQLite 3 simple sin cifrar, UTF-8, `page_size` 4096, `auto_vacuum` 1 (quién lo fija: `unknown`), `application_id` 0; el código trata un archivo con apariencia de cifrado como un error | `found` |
| Journal | WAL (`-wal`, `-shm`); el modo WAL proviene del valor predeterminado de plataforma de `SQLiteOpenHelper` (sin llamada explícita), `inferred`; el `-journal` heredado solo se maneja para limpieza | `found` / `inferred` |
| Pragmas de apertura | `synchronous=NORMAL`, `cache_size=<n>`, `secure_delete=1` | `found` |
| Versionado de esquema | `user_version` 1, nunca usado para migración; `onUpgrade` registra en log y llama a `onCreate` | `found` |
| Migración | Declarativa e idempotente: 445 clases de módulo de esquema (`X/0LV`: tablas, índices, triggers) se reconcilian en cada apertura; columnas faltantes mediante `ALTER TABLE ADD`, NOT NULL sin default rechazado; la clave de props contiene un hash del esquema | `found` |
| Tamaño del esquema | 333 tablas en `sqlite_master` (332 de usuario + `sqlite_sequence`), 279 índices, 445 triggers, 4 vistas (`available_message_view`, `chat_view`, `deleted_messages_view`, `deleted_messages_ids_view`) | `found` |
| Sin claves foráneas | Limpieza mediante triggers `BEFORE DELETE` llamados `<parent>_bd_for_<child>_trigger` (147 en `message`, 29 en `chat`) | `found` |
| Journal de backup | 36 tablas llevan `<table>_insert\|update\|delete_for_backup_changes_trigger` que añaden (`operation`, `table_name`, `table_row_id`) a `backup_changes`; el backup incremental exporta las filas cambiadas | `found` |
| Integridad/reparación | `X/0Fl` (`msgstore-manager/checkhealth`, cuarentena, `deleted-corrupt-db`), `X/0FE` (`MessageStoreLifecycleManager`) | `found` |
| Sensibilidad | Texto de mensajes en claro, grafo de contactos, claves de medios, `feature_key_store`, copia FTS en claro: todo el archivo es `secret` | `found` |

Familias de tablas (el research archive documenta 166 + 167 = 333 tablas en dos mitades; los conteos por familia de abajo provienen de la segunda mitad; solo nombres, el detalle por tabla está en el research archive):

| Familia | Ejemplos |
|---|---|
| Libreta de direcciones e identidad | `jid`, `jid_map` (PN a LID), `jid_user_metadata`, `lid_display_name`, `lid_chat_state`, `lid_pn_learn_state` |
| Chats, borradores, etiquetas | `chat`, tablas de estado por chat, borradores, etiquetas/listas |
| Business | agentes, mensajes de ausencia, palabras clave, tablas de interop |
| Núcleo de mensajes y tablas satélite | `message` y satélites por mensaje, mensajes de modo temporal y de privacidad, payloads tipados (ubicación, eventos, comercio, invitaciones, llamadas) |
| Medios | `message_media`, miniaturas, metadatos de medios (5 tablas) |
| Add-ons | reacciones, votos, fijados, recibos (8 tablas de recibos/dispositivos) |
| Grupos y estado de sender-key | tablas de grupos, contabilidad de sender-key |
| Llamadas y Meta AI/bots | registros de llamadas, tablas de bots/IA (TEE/Private AI e hilos: 7) |
| Pagos y divisiones | 14 tablas (mensajes de pago, `pay_transaction`, divisiones) |
| Encuestas | 10 tablas |
| Mensajes citados (respuestas) | 18 tablas |
| Mensajes de sistema | 34 tablas (`message_system*`) |
| Extensiones de payload | 31 tablas (texto, plantillas, interactivos, contactos, stickers) |
| Newsletters (canales) | 12 tablas |
| Status | 9 tablas |
| Búsqueda de texto completo | Tablas FTS4 y tablas sombra |
| Journal de backup e infraestructura | `backup_changes`, 2 tablas de infraestructura |

Unas 40 entradas de las listas sin resolver de los documentos de msgstore no tienen clase de almacén encontrada por nombre literal (rol solo a partir de columnas, `inferred`), p. ej. `chat_future_proof_signal`, `broadcast_chat_details`, `agent_chat_assignment`, `agent_devices`, `away_messages`, `keywords`, `message_invoice`, `invoice_transactions`, `call_unknown_caller`, `ai_agentic_metadata`.

### 4.3 Contenedor `wa.db`

| Hecho | Detalle | Tier |
|---|---|---|
| Forma | `user_version` 95, `page_size` 4096, WAL; 108 tablas (94 regulares + 12 internas FTS4 + `android_metadata` + `sqlite_sequence`), 115 índices, 26 triggers; 27 tablas usan AUTOINCREMENT | `found` |
| Apertura | `X.0le` (`WaDatabaseHelper`, "contacts database"), literal de versión 95; `onDowngrade` llama a `onCreate` | `found` |
| Esquema | Declarativo: clases registradoras por tabla (546 en todas las BDs de la app) alimentan un modelo de esquema reconciliado por `X.0e9`. Fila de huella `wa_props.wa_db_schema_version` = `ConsumerBeta-<32 hex>` (constante del APK); una discrepancia dispara una reconciliación completa en una transacción | `found` |
| Verificación forzada | El booleano `force_wadb_check` (archivo de prefs desconocido) fuerza la reconciliación | `found` (clave), `unknown` (archivo) |
| Actualización heredada | El switch de `onUpgrade` (3..94) mayormente elimina tablas derivadas: wa.db se trata como reconstruible | `found` |
| Corrupción | `onCorruption` borra mediante el coordinador de eliminación de BD y recrea; los contactos se reconstruyen por contact sync | `found` |
| Triggers | Claves foráneas blandas por cadena JID (sin FKs declaradas): BEFORE DELETE en `wa_contacts` hace cascada a filas de perfil de business, admin de grupo, señales de confianza y FTS; BEFORE UPDATE en cambio de `jid` re-indexa `wa_biz_profiles`, `wa_coex_properties`, `wa_org_contacts` (ruta PN a LID) | `found` |
| Backup | `WaDatabaseBackupProducer` (`X.KQL`) copia solo `group_membership_approval_requests`, `group_membership_form_submissions`, `wa_trusted_contacts`, `wa_trusted_contacts_send` a un `wa-backup.db` separado (ubicación de staging `unknown`; no presente en la extracción) | `found` / `unknown` |
| `wa_props` | Almacén genérico clave/valor: huella del esquema, punto de control de la libreta de direcciones (`ab_table_*`), flags de migración LID, flags de limpieza única, claves `canonical::` y `tee::` (caché de tokens ACS de TEE, preferencia de relay, JSON de configuración OHTTP firmada), `read_self_watermark_last_sent_sts::<chat jid>`, cachés de uso de almacenamiento y tamaño de backup, claves `media_daily::`, contadores de instantáneas del buzón de integridad | `found` |

Grupos de tablas (solo nombres):

| Grupo | Tablas |
|---|---|
| Núcleo de contactos | `wa_contacts`, `wa_address_book`, `system_contacts_version_table`, `wa_contacts_pending_operations`, `wa_contacts_created_within_wa`, `wa_contact_details`, `wa_contact_server_signals`, `wa_contact_refresh_pending`, `wa_contact_refresh_patch_log`, `wa_contacts_fts`, `wa_vnames`, `wa_vnames_localized` |
| Privacidad y listas de bloqueo | `wa_block_list`, `wa_block_list_interop`, `wa_about_block_list`, `wa_cover_photo_block_list`, `wa_last_seen_block_list`, `wa_pix_block_list`, `wa_profile_links_deny_list`, `wa_profile_photo_block_list`, `wa_group_add_allow_list`, `wa_status_view_allow_list`, `wa_stickers_allow_list`, `wa_pn_sharing_list` |
| Grupos y comunidades | `wa_group_admin_settings`, `wa_group_descriptions`, `group_membership_count`, `group_relationship`, `subgroup_info`, `community_settings`, `member_suggested_groups_v2`, `group_membership_*` (approval, form), `group_non_wa_invites`, `group_suspension_appeal`, `recently_accepted_deeplink_invites` |
| Confianza y puntos de entrada | `wa_trusted_contacts`, `wa_trusted_contacts_send`, `wa_last_entry_point`, `wa_logging_entry_point`, `start_chat_trust_signals`, `wa_coex_properties`, `dismissed_chat`, `mm_notification_impression`, `dismissed_contacts` |
| Solicitudes de conexión (entre apps) | `inbound_connection_requests`, `outbound_connection_requests`, `dismissed_connection_requests`, `foa_crosspost` |
| Business y bots | `wa_biz_profiles` (+ tablas hijas), `wa_biz_brand_id_list`, `wa_biz_integrity_signals`, `wa_biz_integrity_chat_settings`, `wa_bot_profiles`, `wa_bot_commands`, `meta_ai_memory`, `wa_orgs`, `wa_work_public_contact_info`, `wa_subscriptions`, `wa_cover_photos`, `profile_links` |
| Status, ranking, ML | `status_ranking`, `status_ranking_global`, `status_prefetch_info`, `wa_chat_ranking_scores`, `wa_ml_models`, `integrity_inbox_snapshot` |
| Monitoreo de almacenamiento | `wa_storage_monitoring_jobs`, `wa_storage_monitoring_data`, `wa_contact_storage_usage` |
| Config y varios | `wa_props`, `wa_newsletter_props`, `quick_promotion_payload`, `dogfooder_diagnostics_events` |

### 4.4 Mecánicas compartidas de las bases de datos menores

| Mecanismo | Detalle | Tier |
|---|---|---|
| Helper de Schema-API | `X/0h1` ("SchemaApiSQLiteOpenHelper") declara tablas, índices, triggers; la tabla clave/valor `props` por BD contiene un hash del esquema; usado por `account_switcher`, `axolotl`, `commerce`, `daily_metrics`, `companion_devices`, `chatsettings` | `found` |
| Contenido en WAL | Varias BDs muestran un archivo principal de 4096 B y todas las páginas en `-wal` (p. ej. `events.db`, `sync.db`, `payments.db`, `companion_devices.db`); el `.db` crudo por sí solo parece vacío hasta que se aplica el WAL | `found` |
| Regla de tamaño de WAL | Muchos WALs se detienen exactamente en 524,288 B (`journal_size_limit` de Android de 512 KiB); WAL de 0 bytes = totalmente checkpointeado (`commerce`, `stickers`); `-shm` siempre es de 32,768 B | `inferred` (comportamiento de plataforma) |
| BDs sin WAL | `_jobqueue-WhatsAppJobManager` y la BD de datatransport usan rollback journals (resto de `-journal` de 0 bytes) | `found` |
| BDs reconstruibles | `events.db` elimina todas las tablas al cambiar de versión; las actualizaciones de `wa.db` mayormente eliminan y recrean; `stickers.db` elimina y restaura desde backup ante corrupción (`sticker_picker_restore_from_backup`) | `found` |
| Claves foráneas | Emuladas por triggers (`status.db`: 22 `status_bd_for_<child>_trigger` de 51); el helper de `media.db` activa las claves foráneas | `found` |
| Tablas de `axolotl.db` | `identities`, `prekeys`, `signed_prekeys`, `kyber_prekeys`, `prekey_uploads`, `sessions`, `sender_keys`, `fast_ratchet_sender_keys`, `message_base_key`, `pq_session_upgrade_device_state`, `chat_stanza_queue`, `unordered_stanza_queue`, `preacks`, `stanza_sts`, más tablas genéricas; 18 tablas en total; no se encontró cifrado a nivel de archivo | `found` |
| `account_switcher.db` | Única BD global además de backup/emoji/datatransport; tablas `notifications`, `props` | `found` |
| Particularidad de ruta de la BD de WorkManager | La copia de la cuenta 1013 está bajo `accounts/1013/databases/data/user/0/com.whatsapp/accounts/1013/no_backup/androidx.work.workdb`: el resolvedor de rutas consciente de cuentas re-enraizó una ruta absoluta | `found` (ruta), `inferred` (causa) |

### 4.5 Archivos que no son bases de datos en `databases/`

| Archivo | Rol | Tier |
|---|---|---|
| `<db>-wal`, `<db>-shm` para 18 BDs | Compañeros WAL y wal-index | `found` |
| `_jobqueue-WhatsAppJobManager-journal`, `com.google.android.datatransport.events-journal` | Restos de rollback journal de 0 bytes | `found` |
| `companion_device.db` (0 B, singular), `signal.db` (0 B) | Ningún literal de ninguno de los dos nombres en todo el smali, recursos o assets de 49.6; creados en el mismo segundo sin journal/WAL; los almacenes reales son `companion_devices.db` y `axolotl.db`. Mejor lectura: creados por tooling o una sonda, no por WhatsApp | propietario `unknown`; ausencia de literal `found` |

---

## 5. `files/`

Dos raíces: `files/` (nivel de app) y `accounts/<dir_id>/files/` (nivel de cuenta). El mismo código escribe en una u otra según el Context. Las copias por cuenta de directorios de assets pueden ser subconjuntos obsoletos (mtime = creación de la cuenta) mientras que las descargas posteriores van al nivel de app (`inferred`).

### 5.1 Estado de identidad, backup y registro (clase secret)

| Entrada | Raíz / cuenta | Formato | Rol | Escritor / lector (49.6) | Tier |
|---|---|---|---|---|---|
| `me` | ambas, 158 B | `com.whatsapp.Me` serializado en Java (`cc`, `jabber_id`, `lid`, `number`) | El registro de identidad propia de la cuenta; borrado por `removeMe` al cerrar sesión/desregistrar (también borra la pref `self_lid`) | `X/08E` MeManager (`memanager/setMe`), `X/0Bv` MePersistenceStore | `found` |
| `key` | ambas, 158 B | `byte[]` serializado en Java | Archivo de clave de backup local heredado (crypt14); seleccionado por `X/KPm` cuando el backup E2EE está desactivado; escritor no localizado | `X/KPm`, `X/LgA` | lector `found`, escritor `unknown` |
| `rc2` | ambas, 69 B | `byte[]` serializado en Java, AES/OFB con clave derivada por PBKDF2 más HMAC-SHA1 | Blob cifrado de registro/recuperación (`hasinrc` en la solicitud de registro); se borra al completar el registro | `X/00P`, `X/Lso`, `X/MXO`, lector `X/LlC` | `found`; significado de `rc` `inferred` |
| `password_data.key` | raíz, 177 B | `ObjectOutputStream`: int de versión, hash[64], salt[64], int de iteraciones | Verificador local de la contraseña del backup E2EE (`PasswordData`) | `X/1Sc` (`encb/EncBackupLocalStorage`) | `found` |
| `encrypted_backup.key` | raíz, 88 B | `byte[]` serializado en Java que contiene un blob envuelto por Keystore | Clave raíz del backup cifrado; respaldo en claro solo por debajo de API 23; escritura atómica con fsync y relectura; el hermano `vault_backup.key` está ausente | `X/1Sc`, leído por `X/KPm`/`X/LgA` | `found`; composición del blob `inferred` |
| `backup_token`, `foa_backup_token` | ambas, 382 B | Caché serializada en Java (v1, mantenida para rollback); también protobuf en Google BlockStore, prefs y archivos `*_v2` | Tokens para inicio de sesión automático sin SMS tras reinstalar; el token FoA lo entrega un broadcast de una app Meta hermana (`com.facebook.GET_FOA_BACKUP_TOKEN`) | `X/Ll4` BackupTokenUtils, `X/KQN` agente de backup | `found` |
| `login_failed` | raíz, 5 B | `DataOutputStream`: boolean + int | Flag persistido de login fallido y código de motivo; se sobrescribe en cada cambio de estado (todo ceros = no fallido); clase `none` | `X/0FT` LoginManager (`loginmanager/failed/save login_failed`) | `found` |
| `invalid_numbers` | ambas, 73 B | `HashSet` serializado en Java | Números telefónicos que contact sync encontró inutilizables, para no reenviarlos; crece con las sincronizaciones, no se rastreó purga; clase `identifier` | `X/25S`, usuario `X/21g` ContactSyncRequestExecutor | `found` (clase), semántica `inferred` |

### 5.2 Assets descargables y servidos por el servidor (clase `none`)

| Directorio | Contenido | Escritor | Ciclo de vida | Tier |
|---|---|---|---|---|
| `downloadable/` (473 archivos) | `manifest.json` (bundles `categories.doodle_emoji` + `id_hash`, `categories.filter`), `doodle_emoji_<idx>_<hash>/` (100 PNGs cada uno, `e<NNNN>.png`), `filter_<idhash>/` (5 PNGs estilo LUT), `wallpaper-v3-1/`, `wallpaper-v4/` (solo miniaturas JPEG), opcional `bloks_pay/` | `X/X77` ManifestManager (máquina de estados `UP_TO_DATE/READ_NEEDED/NO_MANIFEST/MANIFEST_STALE/LOADING_FAILED/LOADING`), `X/X5M` CategoryManager, wallpaper `X/OIF`/`X/OHm`; URL `https://<host>/wa/static/downloadable` con `category`, `locale`, `existing_id`, `version`, respondida con una cabecera `idhash`; flujo ZIP con verificaciones zip-slip; hashes locales guardados en `com.whatsapp_preferences_light` | En `files/`, por lo que se incluye en el backup y sobrevive a "borrar caché"; no se encontró ninguna ruta de código que borre directorios `doodle_emoji_*`/`filter_*` reemplazados (limpieza `unknown`) | `found` |
| `privacy_disclosure/<id>/` (252 archivos, 52 dirs) | Imágenes (bytes WebP con nombre `.png`) y un JSON Lottie por id de divulgación | `X/57H` `DisclosureIconsFetcher`, renderizador `X/5Xd`; estado en `privacy_disclosure_store.xml` | Borrado total por `X/13m.A06()` al cambiar de login / eliminar la cuenta; sin expulsión por archivo | `found` |
| `NetworkResource/` (45 archivos, subalmacén `Dynamic/`) | Arte de transferencia de chat, muestras de stickers de IA, JSON Lottie de emoji (`v<k>_<name>_<codepoints>_...`), ttf/webp, `.m4a` de filtrado de llamadas en `Dynamic/` | `X/Nyc` (`NetworkResourceDownloadTask`), `X/NKG` (dinámico); 104 ids de recursos enum `X/YJR` | El cron diario borra recursos de un conjunto que está vacío en 49.6 (en la práctica sin expulsión); la re-descarga se limita a una vez al día por id | `found` |
| `Avatars/` (144 archivos) | Miniaturas `<jid>.j` (JPEG, `.j` es la extensión propia de la app), `me.j`; indexadas por `@s.whatsapp.net`, `@newsletter`, `@g.us`, `@lid`, `@bot` | `X/0jY` ContactPhotoHelper (`.tmp`, fsync, rename; caché de bitmaps LRU) | Se sobrescribe al cambiar la foto, se borra al eliminar la foto; los nombres de archivo llevan números telefónicos/LIDs: clase `identifier` alta | `found` |

### 5.3 Bibliotecas, modelos, medios

| Entrada | Contenido | Escritor / lector | Ciclo de vida / notas | Clase | Tier |
|---|---|---|---|---|---|
| `decompressed/` (solo raíz, 89 archivos, 69.7 MB) | `libs.spo/` con 84 `lib*.so` (aarch64, NDK r25c), token `.superpack_version` `<versionName>:<abi>:<apk mtime s>`; packs `strings_en.spo`, `strings_de.spo` | `X/0Cx` (`whatsappassetdecompressor`, `AssetDecompressor` de libsuperpack); lectores `WhatsAppLibLoader`, `AbstractAppShellDelegate` | Se vuelve a descomprimir cuando el token no coincide; otros idiomas se rellenan de forma diferida (se encontró un pack alemán obsoleto de 37.6); idéntico byte a byte al `Libs/` de verdad terreno usado para el informe de native-libs | `none` | `found` |
| `ML_MODEL/<model>/<model>_<version>` (51 archivos raíz, 49 cuenta) | Modelos ExecuTorch `ET12` (`wa_bwe_pl_classifier_mobile`, `wa_bwe_undershoot_mobile`, `wa_bwe_hd_target_mobile`, `wa_bwe_quickhd_mobile`, `wa_media_vmos_mobile`, `wa_media_ns_mobile`, `wa_transport_mobile`), un blob `DNNw` (`wa_media_mlow_companion_mobile`), rankers XGBoost (`whatsapp_forward_picker_ranker`, `whatsapp_status_ranker`, `whatsapp_status_audience_allow_list_ranker`, `whatsapp_status_prefetch`) | `X/GcW` MLModelManager, caché `X/Gdt`, `X/GgU` LargeMlModelDownloadManager (BWE, solo Wi-Fi); runtime `libexecutorch.so` mediante `WhatsAppDynamicExecuTorchLoader` | Se refresca cuando cambia la versión de la AB-prop; las versiones antiguas permanecen hasta `removeModels` o el cron v2 | `low` | `found`; mapeo a funciones de llamada parcialmente `inferred` |
| `ExoPlayerCacheDir/videocache/` (24 archivos) | Archivos de span `SimpleCache` de ExoPlayer `<id>.null.<stream><a\|v>.-1.<token>.mp4.<pos>.<ts>.v2.exo` | `X/TtA` video CacheManager; registrado en el registro Cask `X/Wq2` | Expulsión por time-to-live en el código (`runTimeToLiveCacheEviction`); función detrás de los videos no rastreada | `medium` | `found` / `inferred` |
| `Stickers/` | `<base64 plain hash>.webp`, `<hash>.was` (zip con JSON Lottie, `application/was`), icono de bandeja del pack integrado | rutas `X/0H4`, almacenes de stickers; hash = `plain_file_hash` en `stickers.db` | los iconos de bandeja se copian a una ubicación excluida del backup | `medium` | `found` |
| `ViewOnce/` | `IMG-<8 base36>.jpg` más `.nomedia` | tabla de directorios de medios `X/8cy`, `X/OII` | Privado de la app (a diferencia de `WhatsApp Images`); clase `high` | `high` | `found` |
| `Wallpapers/` | `received_theme_<theme id>_<message row id>` JPEG sin extensión | `X/OmJ` (`SharedChatThemeSettingManager`), `X/MpY` | Se copia cuando llega un tema de chat compartido; el heredado `files/wallpaper.jpg` está ausente | `medium` | `found` |
| Otros | `StickerAudio/` (`.opus`), `SavedStickerAudio/`, `Gifs/`, `Drafts/`, `Payment Backgrounds/`, `Channels Admin Profile Photos/`, `billpayments/`, `doodle_state/`, `biz_directory/directory_recent_search_history`, `meta_ai_*_list.json.<lang>`, `music_catalog_disk_cache.json`, `me.jpg`, `me_cover_photo.jpg`, marcadores `.nomedia` en `GroupHistory/`, `WhatsApp Images/`, `WhatsApp Video/` | varios | Cachés de contenido y medios; muchos directorios de trabajo vacíos | mixed | `found` (disposición) |

### 5.4 Directorios de logs y telemetría

| Entrada | Contenido | Escritor | Notas | Clase | Tier |
|---|---|---|---|---|---|
| `Logs/` (raíz, 3 archivos, 30 MB) | `whatsapp.log` (texto, formato de línea `<ts> LL_<V\|D\|I\|W\|E\|A> <tag> [<tid>:<thread>] <msg>`), archivos diarios `whatsapp-<date>.<N>.log.gz` | `com.whatsapp.infra.logging.Log` (`X/005`); `.tmp` borrador de rotación | Rotación diaria + gzip; la cola del log puede llevar identificadores, tratar como sensible | `high` | `found` |
| `falco/` | `FFLogger.sql` (SQLite, WAL, `user_version` 18; tablas `batch`, `event`, `buffer_event`, `event_config`, `collection_constraint`, `checksum`, `claim`, `upload`), `fflogger_health_counters.bin` (heredado de 2 MiB), `hc_v2/<hex of package name>/fflogger_health_counters.bin` | `libffsingletonmerged.so` nativa; `WAFalcoLoggerImpl` en Java crea el directorio | las filas `claim` son adyacentes a secret; `event_config` lleva miles de filas de muestreo por evento (2869 nombres `wam_` en la raíz); borrado de filas tras la subida `inferred` | `medium` | `found` |
| `wam/` (11 archivos) | `wam-metadata` (magic `MTD`), `WAMMetadataPrivateCredential-0`, `WAMMetadataPSIDProfile-0-<n>` (8 ids de perfil), `wamt-a-0-0-<n>` (búfer de transporte de 64 KiB, magic `WMT`, `<n>` crece) | runtime WAM de `libwhatsapp.so` mediante `com.whatsapp.wamsys.JniBridge` | La credencial privada autentica el canal WAM privado; significado de los campos `unknown` | `medium` | `found` |
| `mobileconfig/` (10 raíz, 14 cuenta) | `<short id>@s.whatsapp.net.data/` con `<k>.mctable` (tabla de valores, cabecera `3c f1 01 08`, luego u32 de longitud de archivo) y `<k>.meta` (ids de parámetros, tipos, defaults), más archivos de índice/limitador de tasa | `libmobileconfig-jni.so`; fetcher `X/1ov` | Tablas de parámetros dirigidas por servidor por usuario; internos `unknown` | `medium` | estructura `found` |

### 5.5 Bootstrap de configuración y estado de bibliotecas

| Entrada | Rol | Tier |
|---|---|---|
| `lacrima/experiments.bin` (magic `LEXP`, versión 1, entradas tipadas, CRC final), `experiments.bin.lock`, `lacrima_boot_count` | Instantánea de experimentos a prueba de fallos leída antes de la pila AB-prop/MobileConfig, más un contador de arranques que detecta bucles de crash; escritura atómica mediante `.tmp` (`X/07G`, `X/07E`) | `found` |
| `GkBootstrap/mc_ratelimit_api2` (4 B), `MNSResolverCache/dns` (magic `MNSD`), `http/historical/vps_network_info_store`, `app_state/1` (2048 B) | Marcador de límite de tasa de obtención de mobile-config (intervalo de 30 días con jitter, `X/Tvx`, `X/083`); caché DNS de Meta Network Stack (escritor nativo, disposición de registros `unknown`); historial de calidad de red por líneas para el reproductor de video (`id=,bw=,ttfb=,ts=,bwt=`); anillo de tombstones de navegación de UI con eventos recientes del ciclo de vida, leído por el siguiente informe de crash/ANR (`X/0Bq`) | `found` |
| `cldr_strings_<N>.pack`, `strings_de_<N>.pack` (un pack nuevo por mtime del APK, los viejos no se borran), `dynamic_string_bundle.langpack`, `dynamic_string_bundle.adopted.langpack`, `statistics.json` (contadores de mensajes/medios), `network_statistics.json` (`rx_data`, `tx_data`) | Packs de localización, bundles de cadenas dinámicas, los contadores de uso de red de Ajustes (reiniciados por el usuario) | `found` |
| `PersistedInstallation.<b64>+<b64>.json`, `generatefid.lock`, `DATA_ServerControlledParametersManager.data.v1.com.whatsapp`, `SavedClientParameters.data.cs`, `_m_t`, `phenotype_storage_info/shared/storage-info.pb`, `ShortcutInfoCompatSaver_share_targets/` | Firebase Installations, estado de GMS/Phenotype y de accesos directos de AndroidX (no es lógica de WhatsApp) | `found` |
| `accounts/1013/files/.Shared/<b64>.tmp.chck` (2 x 0 B), `.trash/<uuid>/` (2 dirs vacíos), `uj_files/`, `hatch_device_node_sync/`, `wa_canary/`, `migration/export/` | Archivos temporales/de bloqueo y directorios de trabajo vacíos creados de forma diferida | `inferred` (roles) |
| `files/shared_prefs/` | Prefs globales del dispositivo (3.1) | `found` |

### 5.6 `mobileconfig` y mapas de parámetros estáticos

| Elemento | Detalle | Tier |
|---|---|---|
| `assets/params_map_v4_u1/u2/u4/u6.txt` | No es texto, no está cifrado: tablas binarias little-endian, cabecera de 30 bytes (magic `v4`, verificación magic `0x7fff`, clave de versión, conteo N, longitud del hash + hash ASCII) y luego N entradas de 8 bytes (`param_id` 9 bits, bits de tipo de valor, offsets). Sufijo = shard de ancho de valor (1, 2, 4, 6 bytes). Índice de disposición estático consumido por `libmobileconfig-jni`; contienen disposición, no valores por defecto | `found` (disposición), `inferred` (semántica de campos) |
| Conteos en 2.26.41.6 | `u1` 575, `u2` 20,844, `u4` 72, `u6` 35 entradas | `found` |
| Relación con la raíz de datos | Las tablas `mobileconfig/` por usuario de arriba contienen los valores asignados por el servidor; los mapas del APK contienen la disposición de slots | `inferred` |

(Semántica completa de AB-props y MobileConfig: `WA_AB_PROPS.md`.)

---

## 6. `cache/` y `accounts/<id>/cache/`

El `cache/` global (284 archivos, 43 entradas de nivel superior) es `getCacheDir()`; la caché de cuenta es `accounts/<id>/cache` (31 entradas). Cuál usa un escritor lo decide el Context que recibió; consciente de cuentas por diseño: Pathfinder (log "refusing shared-cache fallback to preserve account isolation") y el stash de Bloks.

| Directorio | Raíz | Escritor / rol (49.6) | Clase | Tier |
|---|---|---|---|---|
| `.facebook_cache` | G | DiskLruCache de tiles del SDK Facebook Maps (`X/K2d`) | `identifier` (ubicación aproximada) | `found` |
| `qpl/` (`qpl_<version>_<i>.txt`) | G, A | `X/0C3` `QplFSWriter`; trazas QPL en JSON-lines con una cabecera (`app_version`, `app_build_number`); un conjunto por build instalada; las familias de claves de anotación incluyen tiempos de GraphQL/MEX (`operation_name`, `doc_id`, `client_doc_id`, `cache_hit`, `status_code`) | `identifier` | `found` |
| `voip/` | G | Almacén nativo de historial VoIP: primera línea = CRC-32 decimal del resto, luego JSON `WA_STORAGE_ROOT_NODE` (`kCallingHistory*RecordType`, `wa_voip_history.json`) | `identifier` | `found` |
| `LARGE_ML_MODEL/`, `ML_MODEL/` | G, A | Modelos ML de ancho de banda de llamadas (ExecuTorch `ET12`), directorio temporal de descarga | `none` | `found` |
| `tigon_http_client/`, `tigon_cache/` | G (A para el primero) | Estado persistente de Tigon (cliente HTTP/QUIC de Meta en `libwhatsappmerged.so`): `dns`, `mvfst_resumption_fizz`, `secure_tcp_resumption` (magic `MNSD`); `tigon_cache` pertenece a `TeeTigonHttpClient` (relays TEE/OHTTP) | `secret` (tickets de reanudación) | `found` |
| `thumb_decoded_cache` | G, A | `ThumbDiskCache` (`X/QVS`, 50 MiB) | `identifier` | `found` |
| `Profile Pictures` | G, A | helper de fotos de perfil `X/0jY` | `identifier` | `found` |
| `event_cover_images`, `events` | G | Imágenes de portada de Events (DiskLruCache de 16 MiB), JSON de portadas predefinidas | `none` | `found` |
| `interop_image_cache`, `privacy_disclosure_image_cache` | A | DiskLruCaches del cargador de imágenes (8 MiB) | `identifier` / `none` | `found` |
| `bk_cache_dir`, `bloks_entrypoints_shared_templates_session_scoped` | G, A | Cachés en disco de Bloks (`X/BWc`, `X/Wfy`) | `none` | `found` |
| `crash_upload`, `minidumps`, `account_report`, `export_*` (6), `flows_responses`, `avatar-temporary`, `mlkit_docscan_ui_client`, `hatch_workspace_thumbs`, `Places` | G, A | Directorios de staging (informes de crash, minidumps vía Lacrima, GDPR/exportación, respuestas de Flows, resultados de escaneo de documentos); mayormente vacíos en reposo | `identifier` | `found` / `inferred` |
| `SSLSessionCache` | G, A | directorio de `android.net.SSLSessionCache` | `secret` cuando está poblado | `found` |
| `ai_presets_thumbnails`, `lottie_network_cache`, `sticker_outlines`, `sticker_sound`, `stickers_cache`, `music_album_artwork`, `music_media`, `ar_effects_cache`, `pathfinder`, `simple_db_migration`, `com.google.android.gms.maps.volley` | G / A | Cachés de presets/Lottie/stickers/música/AR, configuración de unsampling de Pathfinder, almacenamiento de archivos de SimpleDbMigration, caché de tiles de GMS Maps | `none`/`identifier` | `found` / `inferred` (escritor de presets de IA no localizado) |
| `data/user/0/com.whatsapp/...` | G, A | Archivo `ProcessLock` de Room para la BD de WorkManager | `none` | `found` |
| `Crash Reports/ANR Variations`, `WebView/` | G | Artefactos de Chromium WebView (lista de variaciones, caché HTTP) | `identifier` | `inferred` |

Lista de permitidos para compartir archivos: el proveedor de rutas `X/0H4` devuelve un `HashSet<File>` de directorios (cache: `export_chats`, `export_chat_folder`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `flows_responses`, `account_report`, `avatar-temporary`, `stickers_cache`, `music_album_artwork`, `mlkit_docscan_ui_client`; files: `Gifs` y otros); `X/1gq` construye una lista de permitidos por prefijo de ruta canónica (`externalfilevalidator/initializing allowlist lazily`). Controla qué directorios privados de la app pueden exponerse vía FileProvider/intents, no la expulsión (`found`).

Expulsión en general: el SO puede borrar cualquier directorio de caché; las cachés de la app son instancias de `libcore.io.DiskLruCache` con un tope de tamaño estricto o código de purga explícito (`inferred` a partir del comportamiento de plataforma más el código de cada caché).

---

## 7. Pequeños directorios de nivel superior

| Directorio | Archivos | Contenido y rol | Propietario (49.6) | Clase | Tier |
|---|---:|---|---|---|---|
| `app_account_switching/` | 2 | Ver 2.3 | WhatsApp (`X/19a`, `X/06A`) | `identifier` | `found` |
| `app_light_prefs/com.whatsapp/` | 4 | Almacén binario Meta LightSharedPreferences (no XML): byte de versión `01`, conteo de entradas de 4 bytes BE, por entrada un byte de tipo (`02` long, `00` boolean), clave con prefijo de longitud. Archivos `AppModules::InitialInstallRequestTs-1`, `AppModules::InstallLatency-1`, `AppModules::PrevDownload`, `AppModules::Uninstall`; las claves hermanas `InitialPrefetchTime`/`LastPrefetchTime` existen en el código pero no en disco | Instalador de módulos Voltron (`X/0mU`, `OxygenScheduledInstallerJobService`) | `low` | nombres/escritor `found`, disposición `inferred` |
| `app_qpl/` | 5 | `qpl_sampling_config_v2.<sha256 hex>`: flujo de serialización Java que contiene un `SetQPLConfigDirective` de HyperThrift con un int de versión; configuración de muestreo para QPL/Falco | Infra Meta (`X/X02`) | `low`-`medium` | `found`; contenidos no decodificados |
| `app_webview/` | unos 40 | Perfil Chromium del Android System WebView: `last-exit-info`, `pref_store`, `webview_data.lock`, `Default/` (`Preferences` con `aw_client_hints_cached_per_origin_map` para el origen de Flows, SQLite `Cookies`, `IndexedDB`, `Local Storage`, `Session Storage`, `Shared Dictionary`, `WebStorage/QuotaManager`, `shared_proto_db`, `blob_storage`) | Android WebView, impulsado por las activities WebView de WhatsApp (sin Chromium embebido) | `medium` | disposición `found`, roles `inferred` |
| `lib-assets/` | 3 | Contabilidad del almacén de desempaquetado de SoLoader: `dso_lock` (0 B), `dso_state` (1 byte, `01` = limpio), `dso_deps` (220 B huella de la ruta del `base.apk` instalado más el nombre de origen `lib-assets`) | `X/PLO`, `X/PLN` (`fb-UnpackingSoSource`) | `low` | `found`; campos de `dso_deps` `inferred` |
| `modules/` | 1 + 2 dirs | Almacén de funciones dinámicas Voltron: `usage_log` (CSV por módulo: `first_request_ver`, `last_fg_ver`, `first_entry_time`, `last_fg_result`), splits de paquetes de idioma `i18n_<locale>_<64 hex>/lib-compressed/arm64-v8a/1/` (el código también lista `npu_sr_qnn*` y módulos proxy) | `X/0mR`, `X/Pni`, `X/0FN` | `low` | `found` |
| `no_backup/` | 4 | `androidx.work.workdb` (+ `-wal`, `-shm`), `com.google.android.gms.appid-no-backup` (marcador de 0 B: detección de restauración desde backup del almacén de instance-id) | AndroidX WorkManager, Firebase/GMS (`X/05C`) | `medium` | `found` |
| `code_cache/` | 0 | Caché de código del framework Android | SO Android | `none` | `found` |
| `app_textures/` | 0 | Directorio de miniaturas/texturas de Chromium creado cuando WebView corre por primera vez | Chromium (fuera del APK) | `none` | `inferred` |
| `app_/testdata/map_cache.key` | 1 (48 B) | Binario opaco con nombre de clave; ninguna clase en el smali, assets o libs de 49.6 lo nombra | propietario `unknown` (ver 10) | tratar como `secret` | `unknown` |

---

## 8. Resumen del ciclo de vida

| Evento | Efecto en la raíz de datos | Tier |
|---|---|---|
| Instalación / actualización | `files/decompressed/` se rellena cuando `.superpack_version` no coincide; `startup_prefs` ejecuta la migración de esquema y fija `run_on_connect_tasks_for_version_change`; los helpers de BD reconcilian esquemas en cada apertura; `critical_event_client_prefs` se borra al actualizar | `found` |
| Android "Borrar caché" | Elimina `cache/`; `files/` (incluidos `downloadable`, `Avatars`, `Logs`) sobrevive | `found` (disposición), `inferred` (comportamiento del SO) |
| Android "Borrar datos" / desinstalar | Elimina todo, incl. `files/downloadable`, perfil WebView, `no_backup/` | `inferred` (plataforma) |
| Backup / transferencia de dispositivo | `no_backup/` excluido; `files/` incluido salvo exclusión; los iconos de bandeja se copian a una ubicación excluida del backup; `wa.db` solo se respalda parcialmente (4 tablas, 4.3) | `found` / `inferred` |
| Cierre de sesión / desregistro | `removeMe` borra `me` y la pref `self_lid`; `rc2` se borra al completar el registro; borrar los directorios de la cuenta predeterminada respeta `account_switcher.db`, las cuentas secundarias se borran bajo `accounts/`; reglas de borrado total: `WA_LOCAL_STORAGE.md` sección 11 | `found` |
| Alta de cuenta | Nuevo árbol `accounts/<dir_id>/` con sus propios `databases/ files/ cache/ no_backup/ shared_prefs/`; `current_max_multi_account_unique_dir_id` se incrementa y nunca se reutiliza | `found` |

---

## 9. Distinciones clave

| No confundir | Distinción |
|---|---|
| `ab-props.xml` vs filas `ab_table_*` de `wa_props` | Las AB props viven en el archivo de prefs; `ab_table_*` es el punto de control de reconstrucción de la libreta de direcciones |
| `companion_devices.db` vs `companion_device.db` | El archivo en plural es el almacén real de dispositivos vinculados; el archivo singular de 0 bytes no es referenciado por ningún código de WhatsApp en 49.6 |
| `axolotl.db` vs `signal.db` | `axolotl.db` es el almacén Signal/PQ; `signal.db` (0 B) no tiene referencia en el código |
| `app_light_prefs/` vs `shared_prefs/` | El primero es un almacén binario clave/valor de Meta para la contabilidad de Voltron; el segundo es XML en formato Android incluso cuando lo escribe `LightSharedPreferences` |
| `files/Avatars/*.j` vs stickers de avatar | `Avatars/` es una caché de miniaturas de fotos de contactos/grupos/canales, no la función de avatar 3D |
| `msgstore.db` vs `status.db` | Las publicaciones de Status tienen su propia base de datos y helper |
| `downloadable/` vs "downloadable" de `app_modules.json` | El directorio es el descargador de assets estáticos; la otra palabra son metadatos de módulos de funciones de Play |
| `files/` vs `cache/` | `files/` sobrevive a "Borrar caché" y forma parte del backup salvo exclusión |
| Prefs de WhatsApp vs prefs de mods | Los archivos escritos por un mod Xposed en la raíz de datos no son estado de WhatsApp (sección 10) |

---

## 10. Artefactos ajenos e inexplicados

| Artefacto | Hallazgo | Tier |
|---|---|---|
| Archivos de huella de WAEnhancer / WPPEnhacer (Xposed/LSPosed, `com.wmods.wppenhacer`) | No son parte de WhatsApp. Según la nota de mods del research archive: `shared_prefs/WaGlobal.xml` (ajustes del mod), `UnobfuscatorCache.xml`, `UnobfuscatorCacheStrings.xml`, `files/wae_stanzas.txt` (log de stanzas), `databases/com_waenhancer_message_history.db`, `databases/MessageHistory.db` (almacenes anti-revocación). Aparecen solo en una captura de prueba `wa-data-root` anterior y separada | `found` allí |
| `shared_prefs/sender_key_bucketing_rollback.xml` | Listado en la huella de mod de esa captura, pero corregido en el research archive: el experimento tiene código stock (`SenderKeyBucketingRollback`) y los nombres de archivo/clave no son referenciados por literal, por lo que no está probado si lo escribió el mod o el stock | `unknown` |
| Extracción actual (2.26.49.6) | Ninguno de `WaGlobal`, `Unobfuscator*`, `sender_key_bucketing_rollback`, `wae_stanzas` existe. La ausencia en un solo volcado no demuestra que el mod nunca estuvo instalado | `found` (ausencia) |
| `app_/testdata/map_cache.key` (48 B) | Ninguna clase de WhatsApp lo nombra; la mejor inferencia es una herramienta de prueba o de modding en el dispositivo; tratar como secret | propietario `unknown`, origen de mod `inferred` |
| `databases/companion_device.db`, `databases/signal.db` (0 B cada uno) | Creación en el mismo segundo, sin literal en el APK: tooling o sonda, no WhatsApp | `inferred` |
| Contexto de detección de mods | Ver `WA_CLIENT_MOD_DETECTION.md` para saber qué intercepta un mod así y qué identificadores no aparecen en 2.27.2.2 stock | n/a |

---

## 11. Mapa de sensibilidad

| Clase | Dónde |
|---|---|
| `secret` | `axolotl.db`, `msgstore.db` (como un todo), `keystore.xml`, `acs_*`, `canonical_ent_credentials`, `fb_credentials_prefs`, `com.google.android.gms.appid`, `files/key`, `rc2`, `password_data.key`, `encrypted_backup.key`, `backup_token`, `foa_backup_token`, `cache/tigon_*` y `SSLSessionCache`, `wam/WAMMetadataPrivateCredential-0`, `app_/testdata/map_cache.key` |
| `identifier` | `app_account_switching/accounts`, `files/me`, `files/Avatars/`, `wa.db`, `companion_devices.db`, `chatsettings.db`, prefs CTWA por JID, secretos de thread-id, trazas `qpl/` |
| `content` | `msgstore.db`, `status.db`, `files/ViewOnce/`, `Logs/`, `_jobqueue-WhatsAppJobManager` |
| `config` / `telemetry` / `none` | Almacenes AB y MobileConfig, contadores, assets descargables y de recursos de red, libs descomprimidas, modelos ML |

---

## 12. Notas / límites

### 12.1 Límites

| Límite | Detalle |
|---|---|
| Solo estático y estructural | Sin ejecución en vivo, sin interceptación de tráfico, nada `tested`. No se leyeron filas, valores de prefs ni secretos |
| Un dispositivo, un momento | Actualizado desde 2.26.47.5 (según `cache/qpl`); una instalación limpia u otro estado de cuenta tiene conjuntos de archivos distintos. No se examinó el significado de los valores del lado del servidor |
| Solo consumidor | La raíz de datos de Business (`com.whatsapp.w4b`) no fue relevada; los conjuntos de archivos y familias de prefs pueden diferir |
| Ids obfuscados | Cada id `X/...` es un localizador de 49.6; los ids no se re-resolvieron para 2.27.2.2 |
| Conteos | Los conteos y tamaños de archivos provienen de una sola extracción; los conteos de filas de msgstore se omiten deliberadamente |

### 12.2 Re-verificación contra 2.27.2.2 (smali de consumidor, verificación propia)

Solo presencia de cadenas (rg sobre `apktool-base/smali*`): `active_account`, `account_switching`, `ExoPlayerCacheDir`, `privacy_disclosure`, `NetworkResource`, `msgstore.db`, `axolotl.db`, `account_switcher.db`, `decompressed`, `ML_MODEL`, `Avatars`, `backup_token`, `encrypted_backup.key`, `password_data.key`, `ab-props`, `app_light_prefs`, `qpl_sampling_config_v2`, `_jobqueue-`, `startup_prefs`, `com.whatsapp_preferences`, `keystore.xml`, `ViewOnce`, `mobileconfig`, `wa_bwe_pl_classifier`, `params_map_v4`, `chatsettings.db`, `companion_devices.db`, `daily_metrics.db`, `status.db`, `qp_payload.db`, `stickers.db`, `emojidictionary.db`, `sync.db`, `wa.db`, `backup.db`, `commerce.db`, `payments.db`, `events.db`, `location.db`, `media.db` aparecen todos. `FFLogger.sql` es una cadena de lib nativa (no está en smali; las cadenas nativas son idénticas según `WA_LOCAL_STORAGE.md` sección 17). Esto muestra solo continuidad de nombres.

### 12.3 Elementos desconocidos / no verificados

| # | Elemento | Estado |
|---|---|---|
| 1 | Propietario y origen de `app_/testdata/map_cache.key` | `unknown` |
| 2 | Propietario de `companion_device.db` y `signal.db` (0 B) | `unknown` (tooling inferido) |
| 3 | Escritor de `files/key` (clave crypt14) | `unknown` |
| 4 | Qué archivo de prefs contiene `force_wadb_check` | `unknown` |
| 5 | Efecto de los conjuntos `A00`/`A01` de `X/07n` y de los flags `A02`/`A03` en el constructor de light-prefs | `unknown` |
| 6 | Quién fija `auto_vacuum` 1 en `msgstore.db`; la fuente del modo WAL es `inferred` | `unknown` |
| 7 | Ubicación de staging de `wa-backup.db` | `unknown` |
| 8 | Limpieza de los directorios `downloadable/doodle_emoji_*` y `filter_*` reemplazados | `unknown` |
| 9 | Significado de los ids de 8 dígitos de `privacy_disclosure/<id>` y del sufijo de 64 hex de `modules/i18n_*` | `unknown` |
| 10 | Disposición de campos de los valores de `app_light_prefs` (bytes de tipo más allá de long/boolean), `lib-assets/dso_deps`, contenidos de la directiva HyperThrift de `app_qpl` | `unknown` / `inferred` |
| 11 | Internos de `mobileconfig/*.mctable` y `.meta`, archivos `wam/` y expansión de PSID | `unknown` |
| 12 | Qué contexto (app vs cuenta) escribe cada directorio de `files/`; lectura de copias obsoletas por cuenta | `inferred` |
| 13 | Número de prefs vacías de 65 bytes: el titular del research archive dice 16 pero solo el chunk 3 lista 20 | no verificado, no recontado |
| 14 | Mapeo de funciones de llamada `*_bwe_*` de los modelos ML más allá de los nombres | `inferred` |
| 15 | Propietario de `cache/ai_presets_thumbnails` y de las cachés `Crash Reports`/`WebView` | `inferred` |
| 16 | Semántica de los archivos `login_failed`, `invalid_numbers` y nombre del archivo de punto de control de recuperación ante fallos en el cambio de cuentas | `inferred` / `unknown` |
| 17 | Unas 40 tablas/entradas de msgstore sin clase de almacén encontrada por nombre (rol solo a partir de columnas) | `inferred` |
| 18 | Si las prefs/BDs de huella de mods (sección 10) aún coinciden con las builds actuales de WAEnhancer | no verificado |
| 19 | Diferencias de la raíz de datos de Business (`w4b`) | no verificado |
| 20 | Detalle de propietario/claves por archivo para chunks de prefs listados solo por familia aquí (las listas completas por clave permanecen en el research archive, unas 180 entradas sin resolver entre documentos) | no re-verificado |
