<!-- src-sha1: 5176949bb63572f741aea9c499cc8e25ba1eb9cd -->
# WhatsApp Local Storage: Shared Preferences — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** catálogo XML de `shared_prefs/` en Android: mecanismo de factory y de nombres, inventario de archivos por área con propietario/escritor/lector y origen de los datos, familias de claves y tipos de valor de los archivos estructuralmente importantes, prefs que guardan seguridad/credenciales (solo nombres de claves), catálogo de flags de ToS de IA, deriva por versión de 2.26.34.4 a 2.27.2.2, archivos de terceros y propios de mods, disposición multicuenta

---

## 1. Visión general

`shared_prefs/*.xml` es la pequeña capa clave/valor del almacén en el dispositivo: XML de Android `SharedPreferences` (un `<map>` de entradas `boolean | int | long | float | string | set`), un archivo por propietario de funcionalidad. Las bases de datos SQLite, las copias de seguridad, `files/` y las cachés se tratan en [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (su sección 8 es la tabla breve de factory + claves; este informe es el catálogo completo y lo sustituye para las prefs). Este informe añade el inventario de archivos, los propietarios, el origen de los datos y la deriva por versión.

| Tema | Dónde |
|-------|-------|
| Factory, nombres, conjuntos especiales | sección 2 |
| Base de evidencia por versión | sección 3 |
| Catálogo completo de archivos por área | sección 4 |
| Familias de claves de archivos estructurales (ab-props, light prefs, startup, syncd, media_conn, ...) | sección 5 |
| Prefs con credenciales / claves (solo nombres) | sección 6 |
| Catálogo de flags de ToS de IA | sección 7 |
| Prefs de telemetría / métricas diarias | sección 8 |
| Archivos de terceros y propios de mods | sección 9 |
| Deriva de versión, disposición multicuenta | secciones 10-11 |
| Distinciones clave, notas y límites | secciones 12-13 |

Niveles según el contrato del research archive: `found` = leído en un archivo de prefs en una raíz de datos de un dispositivo, o como literal de cadena / punto de llamada en el APK; `inferred` = deducido de los nombres y del flujo; `unknown` = no resuelto. Nada de esto está `tested` en tiempo de ejecución. Todo el análisis es estático (smali/JADX del APK más lecturas solo de nombres de claves en raíces de datos de dispositivos). **No se reproduce ningún valor**: ni números de teléfono, JIDs, tokens, bytes de claves, nombres visibles, direcciones de correo ni marcas de tiempo por usuario; solo nombres de claves, tipos de valor, nombres de archivo y constantes estructurales no sensibles (ids de enum, centinelas, ids de parámetros de protocolo).

Enlaces cruzados: formato de wire de AB props [WA_AB_PROPS.md](WA_AB_PROPS.md); app-state sync [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md); claves estáticas de Noise [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md); OPAQUE / seguridad de la cuenta [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md); integridad del cliente / WAFFLE [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); sal de tctoken [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md); ruta de medios [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md); username [WA_USERNAME.md](WA_USERNAME.md); Meta AI [WA_META_AI.md](WA_META_AI.md); Hatch/Muse [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md); telemetría WAM [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md); interop [WA_INTEROP.md](WA_INTEROP.md); detección de mods [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 2. Mecanismo

### 2.1 Factory y nombres

| Hecho | Nivel | Versión |
|------|------|---------|
| Las prefs se abren a través de un wrapper, no directamente: `C033100h.A02(ctx, "<name>")` llama a `c00r.A05("<name>")` | `found` | 2.26.36.1 |
| La mayoría de los propietarios abren el archivo de forma perezosa mediante una lambda de factory (`new C34481Ye(this, <caseNo>)`, el caso de `invoke()` devuelve las prefs); la clase que contiene ese campo es el propietario/gestor | `found` | 2.26.36.1 |
| `C00S` (SharedPreferencesFactory, `A04(C00G, name)`) devuelve una implementación propia sobre `<dataDir>/shared_prefs/<name>.xml` (wrapper de archivo `C052308r`), con respaldo en el `getSharedPreferences(name, 0)` del sistema si no se puede crear el directorio | `found` | 2.26.41.6 |
| Los conjuntos de nombres de tratamiento especial residen en `AbstractC051008e` (conjuntos de flags `A02`/`A03`, conjuntos con ámbito `A00`/`A01`/`A04`); semántica de los flags de `C00G(boolean,boolean,boolean)` | `unknown` | 2.26.41.6 |
| El conjunto `A05` no debe crearse con esta factory: `multi_account_metadata`, `group_history_usage`, `hatch_group_agent`, `hatch_group_agent_debug`, `smb_token_lockout_cooldown` (texto del error: `Pref not allowed to instantiate using SharedPreferencesFactory, use MultiAccountSharedPreferencesFactory`). El literal del error en smali (`X/03g`) y los cinco nombres siguen presentes | `found` | 2.26.41.6; literales revisados de nuevo en 2.27.2.2 |
| Los nombres de los archivos principales derivan de `AbstractC051108f`: `com.whatsapp_preferences`, `com.whatsapp_preferences_light` | `found` | 2.26.41.6 |
| `SharedPreferencesUsageRepository` (`C052508t`) registra el tiempo de carga por archivo de prefs (`load`, `load2`), omitiendo `ab-props`, `ab-props-back-up`, `ab-prechatd-props`, `ab-props-backup`, `dropped_wam_events`, `keystore` (telemetría sobre las propias prefs) | `found` | 2.26.41.6 |
| `C09E` (god-class obsoleta "Me"/prefs) envuelve `com.whatsapp_preferences_light` (`C1WL` caso 23); los wrappers `C1DH`, `C56902Wq`, `C0G1` son vistas de ese único archivo | `found` | 2.26.41.6 |
| El `com.whatsapp_preferences` por defecto es el archivo plano de Android; `chatCounts` es un archivo aparte (`RP5`) | `found` | 2.26.41.6 |
| Algunos nombres se construyen en tiempo de ejecución y no tienen un único literal: `acs_token_` + nombre del servicio (`AcsTokenRepository`), `tos_acceptance_state_` / `tos_last_refresh_timestamp_` + sufijo `20210210`, nombres de reconstrucción de `ab_table` | `found` | 2.26.36.1 / 2.27.2.2 |
| El formato en disco de la implementación de la factory (¿XML estándar de Android?) no se deduce del código de la factory (solo la extensión); las raíces de datos de dispositivos muestran XML estándar de Android | código de factory `unknown`; archivos `found` | 2.26.41.6 / dispositivo |

### 2.2 Etiquetas de fuente usadas en el catálogo

| Etiqueta | Significado |
|-----|---------|
| `WA` | el propio código de WhatsApp es dueño del archivo |
| `3P` | biblioteca de terceros (Google/Firebase/WebView), no es código de WhatsApp |
| `Meta` | biblioteca compartida de Meta incluida en WhatsApp (`lacrima`) |
| `MOD` | no es de WhatsApp: artefacto de mod estilo WAEnhancer (sección 9.2) |

Vocabulario de origen de datos usado en la sección 4: **server** (respuesta IQ/GraphQL/MEX, push de config), **user** (ajustes/entrada), **local** (contadores, agregados diarios, flags de migración), **native** (escrito desde un `.so` mediante JNI). El origen es `found` cuando el research archive cita un punto de llamada; en otro caso es `inferred` a partir del papel del propietario.

---

## 3. Base de evidencia

| Fuente | Versión | Contenido | Nivel |
|--------|---------|---------|------|
| Raíz de datos de cuenta de prueba, 190 archivos | 2.26.34.4 | nombres de archivo, nombres de claves, tipos de valor de 25 archivos de muestra | `found` (dispositivo) |
| Raíz de datos de cuenta de prueba, 193 archivos | 2.26.36.1 | los 193 archivos escaneados estructuralmente; traza manual de propietario/escritor/lector de 15 archivos relevantes para la seguridad | `found` (dispositivo + JADX) |
| Literales de nombres de claves en Smali/JADX | 2.26.41.6 | factory, tablas de claves de la sección 8 de [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) | `found` |
| Nueva revisión de literales (smali) | 2.26.49.6 | claves sys de ab-props, syncd, media_conn, enum de ToS, OHAI, keystore | `found` |
| Extracción de estructura del dispositivo (`app-data-root`, actualizado desde 2.26.47.5) | 2.26.49.6 | 261 archivos de nivel superior, 158 archivos por cuenta; solo nombres | `found` |
| Nueva revisión de literales smali, árbol apktool de consumidor | 2.27.2.2 | todas las claves estables de abajo; recuentos de archivos y valores no legibles (sin raíz de datos) | `found` |
| Muestreo, árboles apktool de consumidor + Business | 2.27.2.2 | literales de nombres de archivo presentes en ambas compilaciones (sección 10.3) | `found` |

Los ids de clases ofuscadas de este informe (`C266012a`, `X/0jX`, ...) llevan la etiqueta de versión de la columna o frase en la que aparecen: los ids de las secciones 4 y 6 son de **2.26.36.1**, salvo que se dé un id de 2.27.2.2 con su propia etiqueta. Los ids rotan en cada compilación y no se resolvieron de nuevo para 2.27.2.2; son solo localizadores.

---

## 4. Catálogo de archivos por área

Propietario = clase que abre el archivo (ids de 2.26.36.1). Los recuentos por área proceden del inventario de 2.26.36.1 (193 archivos); el dispositivo 2.26.49.6 tiene 261 archivos de nivel superior (sección 10).

### 4.1 Feature flags / experimentos

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `ab-props` | `C048807t` (ABProps) | server (IQ/GraphQL) + valores por defecto estáticos | caché de valores A/B indexada por config code numérico | WA |
| `ab-props-backup` (y el literal de nombre `ab-props-back-up`) | `C048807t` | instantánea anterior de `ab-props` | caché de respaldo | WA |
| `ab-prechatd-props` | `C05920Cd` | server (pre-chatd) | flags pre-chatd + claves de exposición | WA |
| `ab-private-abprop` | `C0E7` | server (variante privada, `PrivateABExpFetcher`) | contabilidad de experimentos privados | WA |
| `groupAbProps` | `C3YJ` (GroupABPropertiesManager) | IQ del server por JID de grupo | AB props a nivel de grupo | WA |
| `ab_table_init_prefs` | `AbTableInit` | local | versión de init de la reconstrucción de la libreta de direcciones; **eliminado**, el estado ahora está en `wa_props` de `wa.db` (sección 10.2) | WA |
| `early_access_shared_prefs` | `C41893Ic3` | AB props | puerta de acceso anticipado | WA |
| `epl_alpha_daily_prefs` | `C33947Esn` | AB props | puerta de alfa de vista previa anticipada | WA |
| `wafalco` | `C30568DMs` (Kaleidoscope) | A/B del server | caché de flags de Kaleidoscope | WA |
| `field-stats-events-sampling` | `C0BK` | config | filtro de muestreo de telemetría | WA |
| `critical_event_client_prefs` | `C21S` | AB props + versión de compilación | reglas de muestreo de eventos críticos | WA |

### 4.2 Estado central de la app, registro, cuenta

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_preferences` | `C00R` núcleo | IQ del server (pruebas AB) + local | `ab_props:hash_v2`, conjuntos de exposición offline, `file_date`, `file_index`, `perform_sync_manager_version`, `thread_id_start_times` | WA |
| `com.whatsapp_preferences_light` | variante light de `C00R` (`C09E`) | subconjunto de ajustes del usuario, con mucha identidad | ~239 claves: privacidad, registro, ADV, push, nux, cron, emoji, tienda de stickers (sección 5.2) | WA |
| `com.whatsapp_preferences_daily_events` | agrupador de eventos diarios | local | agregados de eventos diarios | WA |
| `com.whatsapp_preferences_waffle_client_cache` | caché WAFFLE | IQ del server + local | estado de integridad/atestación WAFFLE en caché | WA |
| `startup_prefs` | `O77` | usuario + ToS del server + NTP | estado de arranque, flags de ToS, desfase de reloj (sección 5.3) | WA |
| `reg_prefs` | `C06210Dp` (máquina de estados de registro) | entrada del usuario + server | código, elegibilidad de SMS, 2FA, correo, marcas de EULA, estado del dispositivo (reparto por clave `inferred`) | WA |
| `register_phone_prefs` | `RegisterPhone` | entrada del usuario | código de país / entrada del teléfono (lo lee `C40797Hur` para el registro de transferencias) | WA |
| `registration.app.phonenumberentry.RegisterPhone`, `registration.app.verifyphone.VerifyPhoneNumber`, `registration.verifyphone.VerifyPhoneNumber` | prefs de Activity / `C40942HyL` | usuario + OTP del server | estado de registro por Activity | WA |
| `regregistration_recovery` | `C723537o` | flags de acción del usuario | `has_sent_recovery_request_for_group_<jid>` por grupo | WA |
| `accounts_center_registration_prefs` | `AnonymousClass204` | registro del accounts-center | estado de error de vinculación NTA | WA |
| `AccountDefenceLocalDataRepository_prefs` | `C40513Hp2` | flujo de registro | tiempos de espera de SMS/voz (limitación de account-defence) | WA |
| `multi_account_metadata` | `C28817CfO` | contadores/marcas de tiempo | estado de sesión multicuenta; solo factory MultiAccount | WA |
| `switcher_prefs` | `C5Qi` | config del selector de apps | estado de multitarea | WA |
| `activation_sandbox_pref_file` | `C228989yr` | bootstrap | flag de sandbox + recuento de mensajes | WA |
| `connection_requests` | `C55P` | IQ del server + usuario | estado de solicitudes de emparejamiento de dispositivos vinculados | WA |
| `username_prefs`, `username_pin_upsell_banner` | `AbstractC06490Fo`, `C66W` | usuario + pull del server; máquina de estados de upsell | estado del username, impresión/descarte del upsell de pin | WA |
| `user_notice_prefs`, `consent`, `tos_gating_prefs` | `C08E`, `C1177558b`/`IT7`, `AbstractC06490Fo` (ToSGating) | IQ/GraphQL del server + ack local | avisos, flags de consentimiento, limitación de la consulta de ToS | WA |

### 4.3 Criptografía, claves, credenciales (solo nombres de claves; sección 6)

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `keystore` | `C266012a` (AuthKeyStore), `C17V` (AuthKeyRotationManager) | server (claves de handshake, cuota de rotación) + AndroidKeyStore | claves estáticas de Noise, incluida la clave PQ del server | WA |
| `wacrypto` | `CEZ`, migración `CNV` | local | flag de migración de la semilla de id de signed-prekey | WA |
| `nc_prefs` | `C0YP`, `C268012u` | clave de metadatos aportada por el server | claves de cifrado de metadatos de contactos | WA |
| `migration_export` | `C30570DMu`, `C29158Cld` | handshake de exportación del server | material de clave precargado de la exportación cifrada de chats | WA |
| `ohai_key_config` | `C41897Ic7`, `HUF` | server (obtención de la key-config de OHAI) | ciphersuite HPKE + clave del gateway | WA |
| `security_prefs` | `C13700e6` | sincronización de privacidad del server; cron diario | modo de defensa, bloqueo, contabilidad de subida del token de privacidad | WA |
| `bot_pki_crl_prefs` | `DN7` | IQ del server (entrega de certificados) | cadena de certificados de la PKI de bots y blobs de CRL | WA |
| `canonical_ent_credentials` | `C29411Dn` | aprovisionamiento de credenciales de companion (HTTP/JSON) | credencial ENT de Meta | WA |
| `fb_credentials_prefs` | `C18190m1` | misma ruta de aprovisionamiento | credencial FB cifrada + certificados | WA |
| `account_linking_prefs` | `C18080lq` | respuesta IQ XMPP | tokens de integridad de preconsentimiento WAFFLE | WA |
| `nta_bundle_cache` | `NtaBundleCacheManager` | MEX `MexGetCacheableUnlinkedBundleApi` | caché de cliente de vinculación de cuentas WAFFLE | WA |
| `mft_trusted_device_prefs` | `L0X` | respuesta de mutación GraphQL | blob del factor de dispositivo de confianza | WA |
| `chat_lock` | `C13200dG` | acción del usuario | estado de bloqueo por chat | WA |
| `acs_token_WA_StatusMusic`, `acs_token_WA_StatusMusicReporting`, `acs_token_WA_Theia` | `AcsTokenRepository` (nombre = `acs_token_` + servicio) | servicio de tokens ACS | token de autenticación ACS por servicio | WA |

### 4.4 Companion / dispositivos vinculados / sincronización

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `syncd_prefs` | `C0UP` (SyncdPrefsManager) | estado de sincronización multidispositivo | FSM de bootstrap de app-state sync (sección 5.4) | WA |
| `companion_mode_prefs` | `C051408u` | almacén de mutaciones de app-state; evento de cierre de sesión; local | `primary_features`, `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | WA |
| `device_capabilities` | `C721936w`, `C3FP` | ciclo de vida del emparejamiento; protobuf del handshake de capacidades | `registered_devices`, claves de capacidades por dispositivo | WA |
| `group_member_tag_companion_device_capabilities` | `C78193Us` | local + sincronización del server | control de etiquetas de miembro en companions | WA |
| `linked_device_status_badge`, `cross_sell_desktop_app_pref` | `C28032CGg`, `AnonymousClass205` | IQ de dispositivos vinculados / local | insignia de companion, upsell de escritorio | WA |
| `linked_profiles_cache_pref`, `linked_profiles_private_cache_pref` | `C23410vP`, `C34491Yf` | IQ de vinculación de cuentas / companion | resolución de perfiles, multicuenta | WA |
| `contact_sync_prefs` | `C14430fe` (ContactSyncManager) | IQ del server | backoff de sincronización / última sincronización por dominio | WA |
| `contacts`, `contact_suggestions`, `contacts_restore_state` | `C1JX` (ContactStore), `C23129A7e`, `J88` | usuario + local; GraphQL; flujo de copia de seguridad | caché de contactos, sugerencias, orquestación de restauración | WA |
| `ig_source_account_cache`, `invite_source_data_pref`, `invites` | `L49`(KT6), `C36941dF`, `C23190v2` | IQ de vinculación de IG; invitaciones del server | resolución de cuenta de origen, lista de invitaciones | WA |
| `pixel_besties` | `C85463lw` | flujo de emparejamiento de dispositivos | `device_identifier` del companion | WA |

### 4.5 Copia de seguridad, transferencia, almacenamiento

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `backup_prefs` | `D1O` (`C22090sX` en 41.6) | UI de ajustes de copia de seguridad + proveedor | tamaño/estado de copia por BD, proveedor, flags de restauración (sección 5.5) | WA |
| `backup_ui_prefs` | `HXV` | UI de copia de seguridad cifrada | estado efímero de la UI | WA |
| `chat_transfer_prefs` | `C14G` | ajustes del usuario | config de transferencia de chats | WA |
| `vault_backups` | `C30575DMz` | resolutor de nivel de copia de seguridad | metadatos de copia de vault (proveedor/nivel), caché del tamaño de la BD de chats | WA |
| `pref_sticker_shared_file` | `C25659BAf` | usuario / estado de Drive | metadatos de stickers compartidos | WA |

### 4.6 Funciones de mensajería y estado de la UI

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `status_prefs` | `C17540kw` | selección del usuario | audiencia/privacidad/destinatarios del estado | WA |
| `status_client_prefs` | `C24017Acb` | versión de migración | migración del archivo de estados | WA |
| `status_engagement_daily_preferences_v1` | `c0wx.A03` | métricas diarias de syncd | interacción por estado | WA |
| `status_logged_qp_events` | `C171577Zv` | conjunto de ids de eventos QP registrados | eventos de quick-promotion del estado | WA |
| `status_ranking_prefs`, `BaseXGBRankerModelManager` | `C7Y1`, `AbstractC48403Lel` | estado de ranking; descarga de modelo ML del server | versiones de modelos de ranking y de allowlist de estados; blobs JSON por día indexados por fecha de calendario | WA |
| `group_preferences`, `group_bulk_add`, `community_shared_pref` | `C34481Ye`/`AbstractC11500aP`, `C3V4`, `C68702wr` | IQ del server (sincronización de push-name); contador nativo; usuario | ajustes de notificación de grupos, UX de alta masiva, estado de comunidades | WA |
| `newsletter_prefs` | `C34501Yg`/`C3V0` | GraphQL del server | estado de sincronización/migración de newsletters | WA |
| `disappearing_mode_prefs` | `C24775Ap0` | usuario + marca de tiempo | estado del temporizador del modo de mensajes temporales | WA |
| `stickers` | `C11080Zd` (StickerStore) | contadores de uso | recuentos de envío/borrado de stickers, flags de migración | WA |
| `ptt_prefs`, `ptv_prefs`, `conversationSketch`, `soccer_ball_reaction_animation_prefs`, `embeds_prefs`, `extensions_prefs`, `voicemail_pref` | `C65352rH`, `C190258Fx`, `C31023DdJ`, `AbstractC508127v`, `AnonymousClass205`, `C35811FkB` | local / nativo | tasa y estado de notas de voz/vídeo, telemetría de bocetos, animación de reacciones, índice de embeds, sal de flows, buzón de voz | WA |
| `delay_handler_shared_preferences_v1`, `incoming_stanza_processing_cache_msgs`, `msg_attribute_pref_file`, `in_app_msg_source_pref_file` | `C34591Yp`, `AnonymousClass205`, `C48396Lec` | tareas diferidas nativas; stanzas del server; metadatos del server | retraso de envío/cola, caché de deduplicación de stanzas, atributos de mensaje y enrutado de origen | WA |
| `badging_pref_file`, `receiver_logging_unprocessed_notifications`, `updates_tab_prefs`, `privacy_disclosure_*`, `privacy_highlight` | `C14930gU`, `C39638HWf`, `C78153Uo`, `C25910zj`/`C5Bu`, `C1KX` | subsistema de notificaciones; estado de la UI; config del server | recuento de insignias, cola de notificaciones sin procesar, estado de pestañas y avisos | WA |
| `subscription_ui_prefs`, `aura_ringtone_cleanup_prefs`, `aura_upsell_impression_prefs` | `C38831gO`, `C18780n0`, `C33516Ekz` | interacción del usuario | estado de la UI de premium/upsell | WA |
| `bloks`, `com.whatsapp.psa.qp_surface` | `C29016Ciu`, `C39737HaU` | caché de Bloks; GraphQL del server (QP/PSA) | caché de definiciones de componentes, impresiones de la superficie QP | WA |
| `network_resources_pref`, `preloads_prefs`, `default-cask-metadata` | `C23950wS`, `C40322HlE`, `IER` (CaskCache) | estado de obtención de red; init nativo | versionado y expulsión de precarga/caché de recursos | WA |
| `route_selector_prefs` | `C09100Qc` (RouteSelector) | JSON del server (`media_conn`) | caché de rutas de medios (sección 5.6) | WA |
| `block_reasons_prefs`, `report_reasons_prefs` | `C82543fj`, `EvJ` | GraphQL/JSON del server | cadenas localizadas de motivos de bloqueo/denuncia | WA |
| `biz_opt_out` | `C44721rk` | IQ del server + local | exclusión de comercio de Business por jid/marca | WA |

### 4.7 Llamadas

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `voip_prefs` | `C14D` | detección de cámara/códec/relay | JSON de capacidades por cámara, flags de soporte de códecs, `previous_call_peer_id` y `previous_relay_call_uuid` (identificadores; valores no leídos aquí) | WA |
| `voip_time_series_pref` | `C29469CrA` | agregador de analítica VoIP | serie temporal de calidad de llamada | WA |
| `unacked_call_stanzas` | `C78153Uo` | búfer de stanzas XMPP | entrega fiable de eventos de llamada | WA |
| `outgoing_offer_tracker` | `C43561po` | registro de usuario/pagos | máquina de estados de ofertas de pago (no es una oferta de llamada pese al grupo en el que apareció) | WA |

### 4.8 Pagos

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `com.whatsapp_payment_preferences` | `C14380fZ` | IQ del server + usuario | prefs de método de pago, config de UPI | WA |
| `payment_daily_usage_preferences`, `payment_handle_prefs`, `hybrid_payment_methods_used` | `EvT`, `C5KI`, `C262010m` | buckets diarios nativos; estado de formularios; sincronización de uso | métricas de uso, búsqueda de handles, recuentos de métodos por biz | WA |
| `vpa_daily_prefs`, `vpa_payment_handle_prefs`, `vpa_txn_prefs`, `qr_code_daily_prefs`, `qr_code_txn_prefs` | `C5KI` | usuario + server (UPI) | estado de transacciones VPA/QR y topes diarios | WA |
| `p2p_pills_thread_entry_point` | `AnonymousClass389` | interacción del usuario | estado de la UI de pagos P2P | WA |

Véase [WA_PAYMENTS.md](WA_PAYMENTS.md) para la propia superficie de pagos.

### 4.9 IA

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `meta_ai_prefs` | `C16590jJ`/`C24757Aoi` | server (GraphQL/IQ) + AB | modo de selección de modelo, contadores de tooltips, marcas de tiempo de cuota, JSON `serialized_model_selection_modes` | WA |
| `bonsai_prefs` | `C4EV` | entrada del usuario (migrado desde age_experience) | aceptación de ToS por funcionalidad (sección 7) | WA |
| `ai_subscription_prefs` | `C205188rG` | GraphQL del server | nivel/créditos/beneficios | WA |
| `paa_prefs`, `wabai_consent_prefs` | `C5ZK`, `C717634u` | GraphQL/IQ del server + consentimiento | seguimiento del consentimiento de IA (consumidor, Business-AI) | WA |
| `foa_linking_eligibility_prefs_file`, `foanative_sharedprefs` | `C34491Yf`, `ModelSelectionRepository` | server | elegibilidad de vinculación con Meta-AI (FOA), modos de selección de modelo | WA |
| `ml_prefs` | `G59` (ExecutorchModelLoaderImpl) | cargador de modelos | gestión de modelos de IA de integridad | WA |
| `tee_prefs`, `tee_test_prefs` | `C16670jR`, `C38441fk` | override de nivel de config + caducidad; config de prueba | selección de nivel del TEE en el dispositivo (Theia) | WA |
| `music_prefs` | `C8XY` | server/GraphQL | ids de proveedor de música para Theia/estados (con forma de identificador, no leídos) | WA |
| `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` (`wa_tethered_inbox_`, `wa_tethered_inbox_meta`, `wa_tethered_shortcake_recovery`) | n/a (introducido después de 36.1) | n/a | literales de nombre presentes en smali (1, 3, 2, 6 clases); contenidos no leídos | WA |
| archivos de prefs `hatch_*` / `muse_*` | n/a (introducido después de 36.1) | n/a | véase la sección 4.10 | WA |

### 4.10 Prefs de Hatch / Muse (nuevas desde 36.1)

El dispositivo 2.26.49.6 tiene 87 archivos nuevos (`hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` y otros; `found`, solo nombres). Literales de nombres de archivos de prefs en el árbol smali de consumidor 2.27.2.2 (`found`; contenidos no leídos):

`hatch_abra_token_prefs`, `hatch_approval_notification_prefs`, `hatch_artifacts_library_prefs`, `hatch_connectors_cache`, `hatch_contacts_muse_status_prefs`, `hatch_linked_status_prefs`, `hatch_media_prefs`, `hatch_option_selections_prefs`, `hatch_pairing_prefs`, `hatch_peer_pairing_prefs`, `hatch_seen_artifacts_prefs`, `hatch_spaces_prefs`, `hatch_vm_type_hint_prefs`; `hatch_group_agent` y `hatch_group_agent_debug` son exclusivos de la factory MultiAccount (sección 2.1). El propósito de cada uno es `inferred` a partir del nombre; véase [WA_HATCH_MUSE.md](WA_HATCH_MUSE.md).

### 4.11 Telemetría y métricas diarias

| Archivo | Propietario (36.1) | Origen | Contenido / uso | Fuente |
|------|--------------|--------|---------------|-----|
| `wam_prefs`, `wamo_afs_pref`, `WAMO_PREFERENCES` | `C24758Aoj`, `C41889Ibz`, `C08E` | colector WAM; estado AFS; WAMO + AB del server | caché de métricas de analítica, flush asíncrono, muestreo/interruptores | WA |
| `chatCounts` | `L49`/`C13130d9` | contadores locales + WAM | contadores por chat, `thread_user_secret` (sección 5.7) | WA |
| `bizIntegrityTelemetry`, `biz_integrity_logger`, `biz_integrity_logger_settings` | `C38340GoT`, `PTF`, `C51907NLt` | pipeline de envío/recepción | `thread_user_secret` de WAM + hora de inicio; recuentos diarios de mensajes/hilos por biz; hashes de mensajes entregados | WA |
| `integrity_ai_inference_daily` | `E7T` | inferencia de IA nativa | analítica de inferencia de IA de integridad | WA |
| `thread_interaction_{Ai,Biz,CoreConsumer,Integrity,Notification,PrivateIntegrity,Voip}ThreadInteractionData`, `thread_interaction_conf`, `thread_interaction_at_creation_store` | `C48460Lfi` (ThreadInteractionFactory) | puntuación de interacción por dominio; ts de creación + barrido CMC | puntuación de interacción del hilo por dominio | WA |
| `media_bandwidth_shared_preferences_{new,v2,v4}`, `media_daily_usage_preferences_v1`, `media_engagement_daily_preferences_v1`, `media_user_engagement_daily_preferences` | `C173897dq`, `C181387rM`, `C173537dE`, `C8EP`, `C184347wb`, `C7XC` | muestras de ancho de banda; registros diarios | adaptación de bitrate/calidad, analítica de interacción con medios | WA |
| `time_spent_prefs`, `time_spent_logging_prefs`, `thread_switch_counter`, `chat_message_engagement_pref`, `chat_display_name_logging` | `C34521Yi`, `C1D7`, `C0GS`, `C28244CPb`, `DNC` | rastreador de presencia; contadores | métricas de tiempo de interacción y de cambio de hilo | WA |
| `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `about_consumption_daily_logger`, `entry_point_conversions_for_sending`, `daily_metrics_prefs`, `offline_resume_metrics`, `ctwa_user_journey_metadata`, `mc_fetch_tracker` | `C23960wT`, `L49`/`KG3`, logger diario, `C08E`/`C30989Dck`, `AnonymousClass122`, `C38011f2`, `ECD`, `C34461Yc` | contadores nativos/locales | métricas de agregado diario y de embudo | WA |
| `core_health_event_pref_file`, `app_health`, `anr_shared_prefs`, `ntp-scheduler`, `i_infra_prefs`, `instrumentation` | `C25539B5o`, `C66142sf`, `C28299CRn`, `CP6`, `C66212sm`, `C36381cK` | eventos de arranque nativos; ciclo de vida; contadores NTP | arranque en frío/caliente, wakeups, marcas de salida de síntesis de audio-NR, latido de sincronización horaria, empaquetado del dispositivo | WA |

### 4.12 Terceros y compartido de Meta

| Archivo | Fuente | Contenido / uso |
|------|--------|---------------|
| `com.google.android.gms.appid` | `3P` Play Services | id de instancia de la app en Play |
| `com.google.firebase.messaging` | `3P` FCM | estado de token/suscripción de FCM |
| `com.google.mlkit.internal` | `3P` ML Kit | id de instancia del SDK + metadatos de modelos |
| `FirebaseHeartBeat<base64>` | `3P` Firebase | latido; el nombre del archivo incrusta una cadena base64 de proyecto/instalación (no decodificada aquí) |
| `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` | `3P` Android WebView | analítica de WebView, feature flags/versión |
| `lacrima` | `Meta` reportador de fallos Lacrima | eventos de fallo, marca de arranque, id de usuario entre apps (con forma de identificador, no leído); véase [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 10.2a para los archivos de caché de Lacrima |

---

## 5. Familias de claves de los archivos estructurales

### 5.1 Familia `ab-props` (estudio 2.26.34.4, dispositivo 2.26.49.6, literales 2.27.2.2)

| Familia de claves | Tipo | Significado | Versión |
|------------|------|---------|---------|
| `<numeric code>` (cadena numérica simple, p. ej. 5 dígitos) | boolean / int / string / float / long | valor de AB prop en caché por código de wire; los nombres nunca salen del cliente, el código es la clave de caché (coincide con [WA_AB_PROPS.md](WA_AB_PROPS.md)) | 34.4; 6.321 claves numéricas de 6.357 líneas (boolean 5.180, int 891, string 242, float 36, long 3, un set) |
| `<code>_expo_key` | string | token de registro de exposición por prop (subconjunto de códigos); propósito `inferred` | 34.4: ~20 códigos; dispositivo 49.6: 412 entradas |
| `ab_props:sys:last_daily_expo_key_update` | long | marca de refresco diario de la clave de exposición | `found` en literales de 49.6 y 2.27.2.2 |
| `ab_props:sys:refresh`, `:config_key`, `:fetch_attemp_count` (errata conservada), `:last_error_code`, `:last_exposure_keys` (set), `:private_experimentation_id` | long / string / int / set | contabilidad de fetch | `found` literales 2.27.2.2 |
| `ab_props:sys:last_version`, `:last_refresh_time`, `:config_hash`, `:fetch_app_version` | varios | presentes como literales en 2.27.2.2; en el dispositivo 49.6 `last_version` y `fetch_app_version` aparecen solo en `ab-props-backup`, y `last_refresh_time`/`config_hash` en ningún archivo ab-props | literales `found` 2.27.2.2; dispositivo `found` 49.6 |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys` | string / set | segundo espacio de nombres de claves de exposición | `found` dispositivo 49.6 y literales 2.27.2.2 |
| `ab_private_props:sys:last_assigned_codes`, `:last_read_time_ms`, `:last_fetch_time_ms` | string / long | contabilidad de `ab-private-abprop` (7 claves en el dispositivo 49.6) | `found` |
| `ab-prechatd-props` | n/a | 34.4: una clave (`last_daily_expo_key_update`); dispositivo 49.6: mapa vacío de 65 bytes. El literal del nombre de archivo se sigue usando en 2.27.2.2; si está vacío allí es `unknown` | `found` / `unknown` |
| `com.whatsapp_preferences`: `ab_props:hash_v2` (cadena JSON), `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` (sets de etiquetas de cohorte delimitadas por pipe) | string / set | hash de integridad del catálogo y cohortes de exposición offline (valores no reproducidos) | `found` 34.4 / 49.6 |
| `groupAbProps`: `<groupJid>_<code>_value`, `_lastRefreshHash`, `_nextRefreshTimeInSeconds`; añadidos `_<code>_exposureKey`, `_lastExposureKeyUpdateTime`, `_exposureKeysSet` (también aparecen prefijos `N-N@g.us` con guiones) | boolean / string / long / set | props a nivel de grupo, con clave por JID de grupo (JID no reproducido) | 34.4 sufijos base; extras `found` 49.6; los cinco literales `found` 2.27.2.2 |

Comprobación cruzada (`found` 34.4, solo coincidencia de códigos): `groupAbProps` contiene los códigos **27025**, **23245**, **23246**, **28358**, que coinciden con cuatro de las props a nivel de grupo de [WA_AB_PROPS.md](WA_AB_PROPS.md) (`poll_hide_voters_enabled_group_level`, `group_history_send_group_level`, `group_history_settings_toggle_ui_group_level`, `poll_creator_edit_enabled_group_level`). Que sean "la misma prop" entre clientes es `inferred`. Los códigos **31456**, **29275**, **21609** no tenían coincidencia en esa tabla (`inferred`: props de grupo más nuevas que la instantánea de AB props).

### 5.2 `com.whatsapp_preferences_light` (estudio 34.4: 490 líneas, ~239 claves)

Tipos: boolean 62, int 49, long 80, string 291 apariciones, un mapa, 3 sets. Un manifiesto de áreas de funcionalidad rastreadas localmente; solo nombres de claves.

| Tema | Nombres de claves | Tipo |
|-------|-----------|------|
| Ajustes de privacidad | `privacy_linkpreview`, `privacy_status`, `privacy_groupadd`, `privacy_channelcreation`, `privacy_calladd`, `privacy_profile_links`, `privacy_online`, `privacy_last_seen`, `privacy_profile_photo`, `privacy_stickers`, `privacy_cover_photo`, `privacy_channelview`, `privacy_setting_messages_brigading`, `read_receipts_enabled` | enum int (everyone/contacts/nobody) / bool |
| Batching de tctoken | `privacy_token_batch_offset_sec`, `privacy_token_last_batch_time_sec`, `nct_salt` (41.6) | long / sal; ver [WA_TCTOKEN_CSTOKEN.md](WA_TCTOKEN_CSTOKEN.md) |
| Registro / identidad de esta instalación | `registration_jid`, `registration_lid`, `cc`, `ph`, `self_lid`, `new_jid`, `registration_state`, `registration_initialized_time`, `registration_success_time_ms`, `registration_wipe_info_timestamp`, `reg_attempts_check_exist`, `reg_attempts_generate_code`, `reg_attempts_verify_code`, `registration_push_notif_code`, `registration_biz_registered_on_device`, `previous_registration_action`, `previous_registration_screen`, `pref_country_code_of_logged_out_user`, `pref_phone_number_of_logged_out_user` | string / int / long / bool; borrado por `RegistrationManager.A0I` (41.6); valores omitidos |
| ADV / id de teléfono | `adv_raw_id`, `adv_current_key_index`, `adv_timestamp_sec`, `adv_last_device_job_ts`, `phoneid_id`, `phoneid_timestamp`, `phoneid_last_sync_timestamp` | mixto; valores omitidos |
| Push / adyacente a la identidad | `self_user_name`, `push:push_pkey_data`, `push:push_pkey_generate_ts`, `push:most_recent_push_received_ts`, `push:recent_push_ts`, `push:recent_push_transport`, `encrypted_rid`, `c2dm_reg_id`, `c2dm_app_vers` | string / long; valores omitidos |
| Interruptores de funciones | `input_enter_send`, `has_ever_set_color_scheme`, `has_ever_set_wallpaper`, `has_ever_set_chat_theme`, `has_sent_gif`, `md_messaging_enabled`, `archive_v2_enabled`, `notify_new_message_for_archived_chats`, `is_last_video_autoplay_mute`, `signal_protocol_store_is_new`, `underage_account_banned`, `spam_banned` | bool |
| Nux de onboarding | `qr_education`, `ephemeral_nux`, `ephemeral_kic_nux`, `group_status_creation_tooltip_nux`, `show_nux_group_status_v2`, `wac_intro_shown`, `show_account_switching_toast` | bool / int |
| Contabilidad de cron | `last_read_conversation_time`, `last_login_time`, `last_daily_cron`, `last_daily_event`, `last_heartbeat_login`, `last_app_open_timestamp`, `next_daily_cron_catchup`, `next_randomized_daily_cron`, `app_background_time` | long |
| Emoji / teclado | `top_emojis`, `emoji_search_algorithm_version`, `emoji_dictionary_info`, `wa_dictionary_version`, `expressions_keyboard_selected_tab`, `expressions_tray_peek_height_portrait`, `keyboard_height_portrait`, `interface_font_size` | string / int |
| Sync de la tienda de stickers | `sticker_store_last_fetch_time`, `sticker_store_etag`, `sticker_store_backoff_time`, `sticker_store_backoff_attempt`, `sticker_picker_initial_download` | long / string / int |
| Concesiones de permisos en runtime | `android.permission.ACCESS_FINE_LOCATION`, `android.permission.ACCESS_COARSE_LOCATION`, `android.permission.POST_NOTIFICATIONS` | string (marca de concesión, `inferred`) |

Unas 150 claves más (hashing de notificaciones de llamada, tokens de backup, verificación autoconf/FEO2, temporizadores de ubicación en vivo, contadores de sync de unión a grupos, caché de países elegibles para música, ciclo de upsell del pin de username) no se enumeraron (`unknown`, listado en la sección 13).

### 5.3 `startup_prefs` (36 claves en 34.4)

| Clave / familia | Tipo | Significado | Versión |
|--------------|------|---------|---------|
| `registration_state` | enum int | FSM de registro; los predicados de `C06810Gk` prueban 0/1 inicial, 3, 4, 5, 8 (verificación flash), 12, 15, 17 (OTP por e-mail), 20, 23 | `found` 41.6 |
| `startup_migrated_version` | int | objetivo de migración **20** en 2.26.41.6, **21** en 2.27.2.2 (`WaStartupSharedPreferences` compara con `0x15`, registra `upgrade from: N to: 21`, ejecuta la lista de migraciones por debajo del objetivo) | `found` |
| `master_tos_accepted`, `smb_master_tos_accepted`, `ai_open_group_tos_accepted`, `ai_studio_tos_accepted`, `ai_tee_group_tos_accepted`, `ai_world_tos_accepted`, `ai_privacy_tos_accepted`, `ai_group_call_tos_accepted`, `side_chat_tos_accepted`, `incognito_tos_accepted`, `bonsai_agent_tos_accepted`, `bonsai_invoke_tos_accepted`, `bonsai_meta_ai_shortcut_tos_accepted` | bool | espejo local de la aceptación de ToS de IA (sección 7); los flags `*_discover_tos_accepted` existen solo en 34.4 | `found` 34.4; literales 2.27.2.2 en `X/1ec` |
| `app_lock_auth_needed`, `is_following_newsletters`, `privacy_group_creation_enabled`, `paa_from_pma_in_overflow_menu` | bool | estado de funciones/bloqueo | `found` 34.4 |
| `async_tasks_pending_for_version_change`, `run_on_connect_tasks_for_version_change` | bool | compuertas de tareas por cambio de versión | `found` 34.4 |
| `force_db_check`, `force_wadb_check` | bool | fuerzan comprobación de integridad de msgstore / `wa.db` (borrados por `C0HS.BoJ`, `C12650bW.onCreate`) | `found` 41.6 |
| `pending_repair_db_name`, `_db_file_id`, `_corruption_type`, `_attempt_count`, `_request_id`, `_timestamp`, `_gate_suppressed` | string / int / long / bool | cola de reparación de bases de datos | `found` 41.6 |
| `client_server_time_diff`, `client_ntp_time_diff` | long | desfase de reloj (ms) | `found` 34.4 |
| `pref_device_type`, `registration_device_id` (ordinal pequeño), `profile_photo_thumb_id`, `profile_photo_full_id`, `privacy_dependent_account_messages`, `most_recent_navigated_to_home_tab_id`, `year_class_cached_value_pref`, `year_class_cached_value_2016_pref`, `version` (cadena de versión de la app), `privacy_fingerprint_enabled`, `night_mode` | mixto | estructural | `found` 34.4 / 41.6 |
| `push_name` | string | nombre visible propio | solo la clave; valor omitido |

### 5.4 `syncd_prefs`

| Clave | Tipo | Versión / nota |
|-----|------|----------------|
| `syncd_dirty`, `syncd_bootstrap_state`, `mutation_counter`, `is_syncd_pure_lid_session` | int / int / long / bool | 34.4; literales en `X/0jX` / `X/0l8` en 2.27.2.2 |
| `syncd_first_companion_reg_logging_time`, `syncd_last_device_reg_time` | long | 34.4; `syncd_last_device_reg_time` en `X/0eu` en 2.27.2.2 |
| `syncd_bootstrapped_mutations` | set de ~51 nombres de tipos de mutación (p. ej. `setting_chatLock`, `thread_pin`, `mute`, `archive`, `label_edit`, `call_log`, `star`, `interactive_message_action`, `device_capabilities`, `lid_contact`, `waffle_account_link_state`) | 34.4; en el dispositivo 49.6 aparece solo en la copia por cuenta |
| `syncd_dirty_reason`, `syncd_failure`, `syncd_last_companion_dereg_time`, `syncd_last_companion_dereg_logging_time`, `syncd_last_lthash_consistency_check_time`, `syncd_has_logged_snapshot_mac_mismatch_in_patch` | mixto | añadidos después de 34.4 (`found` 49.6; literales sin cambios en 2.27.2.2) |

No se comparó si `syncd_bootstrapped_mutations` equivale a la lista de tipos de acción de [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (`unknown`; los nombres lo sugieren, `inferred`). El `syncd_prefs` de primer nivel tiene solo 3 claves en el dispositivo 49.6, de modo que la mayoría de las claves son por cuenta o dependen del estado.

### 5.5 `backup_prefs` (44 claves en 34.4)

| Familia de claves | Tipo | Significado |
|------------|------|---------|
| `<db>_backup_size`, `<db>_backup_status` para `wa-db`, `stickers-db`, `commerce-db`, `chat-settings`, `status_db`, `chatlock_backup`, `payment-backgrounds-v2`, `offloaded-media.db`, `avatar-token` | long / enum int | contabilidad de backup por base de datos |
| `gdrive_state`, `backup_provider`, `backup_encryption_method`, `encrypted_backup_fleet_migration_state`, `encrypted_backup_num_attempts_remaining`, `google_restore_result`, `msg_restore_timestamp`, `last_seen_app_version`, `device_backup_integration_enabled`, `cloud_api_type` (p. ej. una etiqueta de proveedor), `gdrive_setup_user_prompted_count` | int / string / long / bool | estado de proveedor y restauración (`C22090sX`, 41.6) |
| `blocking_restore_in_progress`, `restore_was_skipped`, `restore_funnel_logging_enabled`, `restore_second_verification_needed`, `is_new_device_backup_user`, `force_base_backup_after_lid_migration` | bool | flags de restauración |

### 5.6 `route_selector_prefs`

Una sola clave, `media_conn` (string, JSON). El JSON también incluye un token de autenticación y un token de IP, por lo que el valor nunca se reproduce. Nombres de campos (`found` 34.4, 49.6, 2.27.2.2; clases `X/26p`, `X/1o7`): `auth_token`, `conn_ttl`, `auth_ttl`, `max_buckets`, `hosts` (array de `{hostname, ip4, ip6, fallback_hostname, fallback_ip4, fallback_ip6, download_buckets, type, force_ip}`), `send_time_abs_ms`, `last_id`, `is_new`, `max_autodownload_retry`, `max_manual_retry`, `ip_token`, `set_ip_token`; 2.27.2.2 muestra además los literales `type`, `upload`, `download`. Contexto de wire: [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md). Lección: un nombre de archivo de aspecto estructural aún puede ocultar un token dentro de un valor de cadena JSON.

### 5.7 Archivos estructurales pequeños

| Archivo | Claves (tipos) | Notas |
|------|--------------|-------|
| `chatCounts` | contadores por chat; `thread_user_secret` (32 bytes aleatorios, base64) | `WamThreadIdManager` aplica HMAC a los ids de hilo con el secreto; `RP5.A0w` lo conserva tras un reset (41.6); literal en 2.27.2.2 |
| `critical_event_client_prefs` | `build_version` (int), `critical_event_client_config` (string: ~50 tripletes `<event>:<sample-rate>:<epoch-ms>` unidos por `;`) | reglas de muestreo, marcas de refresco de config; literales `X/7RO` (2.27.2.2) |
| `security_prefs` | `defense_mode_enabled`, `defense_mode_server_enabled`, `eavesdrop_detection_enabled`, `lockout_*` por categoría (bool), `privtok_reliability_last_upload_msec` (long) | `lockout_*` y defense-mode los escribe `C24420AjD.Bpz(Map)` desde un sync de privacidad del server; la marca de subida, `C24044Ad3` (tag `PrivacyToken`) en el cron diario |
| `tos_gating_prefs` | `tos_acceptance_state_<suffix>` (enum int), `tos_last_refresh_timestamp_<suffix>` (long), `tos_fetch_iteration`, `request_refresh_rate_seconds` | el sufijo es `20210210`, construido como prefijo + sufijo; el campo "seconds" está escalado a milisegundos (1 día), discrepancia de nombre/unidad `inferred` |
| `username_prefs` | `username_reservation_state` (enum string), `username_ever_reserved`, `username_ever_created`, `username_pin`, `is_username_revoked`, `is_teen_account` | `username_fetched` (34.4) no es un literal en 49.6 ni en 2.27.2.2; en el dispositivo 49.6 `username_ever_reserved` y `username_fetched` estaban ausentes y `username_ever_created` presente |
| `interop_ui` | `unified_inbox_option`, `who_can_add_me_to_interop_groups` (enums int), `has_previously_onboarded` (bool), cadenas de nombres de app con clave numérica, set `optedInIntegratorNames` | literal `has_previously_onboarded` en `InteropSettingsMainFragment`, `X/Juj` (2.27.2.2); no presente en el dispositivo 49.6 |
| `interop_badge_prefs` | `pref_interop_badge_{home,setting,account,third_party_chats}_state` (int) | literal 2.27.2.2 `found` |
| `newsletter_prefs` | `newsletter_status_self_reactions_fetched`, `newsletter_message_received`, `newsletter_migrated_version`, `newsletter_multi_admin_nux`, `newsletter_wrong_ref_cleanup_version`, `newsletter_my_reactions_fetched`, `reco_newsletters_are_interest_filtered` + un long | 34.4 |
| `disappearing_mode_prefs` | `disappearing_mode_duration_int` (segundos), `after_read_duration_int`, `disappearing_mode_timestamp` | 34.4 |
| `embeds_prefs` | `pref_key_index_state_version` (int), `pref_key_oldest_to_be_indexed_ts` (long; `Long.MAX_VALUE` es el centinela de "no establecido") | 34.4 |
| `block_reasons_prefs` | `biz_block_reasons` (JSON de etiquetas localizadas), `_language`, `_country`, `_version`, `_api_back_off_days`, `_api_cooling_timestamp` | 34.4 |
| `contact_sync_prefs` | longs de backoff/full-sync por dominio para `text_status`, `reachability`, `delta`, `contact`, `sidelist`, `disappearing_mode`, `business`, `lid`, `devices`, `status`, `payment`, `bot`, `picture`; `contact_version` (int); una clave contiene un valor con forma de e-mail (clave omitida aquí, valor nunca leído) | 34.4 |
| `network_resources_pref` | 76 claves `int downloadstate/<asset-id>`, único valor observado 3 (centinela de completado, `inferred`) | 34.4 |
| `stickers` | contadores de uso int (`sticker_send_count`, `sticker_send_from_favorites_count`, `sticker_pack_delete_count`, ...), flags de migración bool (`third_party_sticker_migration_completed`, `third_party_sticker_cache_cleanup_completed`, `pref_avatar_workers_cancelled`) | 34.4 |
| `meta_ai_prefs` | `meta_ai_selected_mode` (enum int), `ai_default_bot_ftux_state`, `meta_ai_overscroll_tooltip_count`, `meta_ai_threads_tooltip_seen`, `straw_hat_ab_prop_state` (bool; flag reflejado de AB, `inferred`), `meta_ai_premium_model_quota_exceeding_ts`, `serialized_model_selection_modes` (JSON: id/tipo/título/subtítulo/icono del modelo), `model_selection_last_fetch_ts` | 34.4 |

---

## 6. Prefs con credenciales y claves (solo nombres)

Ningún valor de estos archivos se reproduce ni se leyó para este informe más allá de los nombres de claves. Los ids de propietario/escritor/lector son de 2.26.36.1 (`found`) salvo que se indique otra etiqueta.

| Archivo | Claves / estructura | Escritor (origen de datos) | Lector / uso | Tier |
|------|------------------|----------------------|--------------|------|
| `keystore` | `client_static_keypair_enc`, `client_static_keypair_pwd_enc`, `client_static_keypair_enc_success`/`_failed`, `can_user_android_key_store`, `server_static_public` (X25519 de 32 bytes), `server_static_pq_public` (clave pública PQ KEM de ~800 bytes), `remaining_auth_key_rotation_attempts`, `last_failed_/last_succeeded_auth_key_rotation_attempt`, `android_key_store_verified_failures` | `C266012a.A0B()` sella el par de claves estático cliente de Noise con AndroidKeyStore (JNI); `_pwd_enc` es el fallback de KDF de contraseña usado cuando `can_user_android_key_store=false`; rotación `C17V`: cuota de la respuesta IQ de auth-key, backoff de reintento de 30 min, intervalo mínimo de 24 h | claves estáticas del handshake Noise; recuperación al cruzar el umbral de fallos. Mapeo de descifrado/Baileys: [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) 5.1 (`tested` allí, 2.26.36.1) | `found`; literales 2.27.2.2 `X/2H6`, `X/18W`, `X/OYR`, `X/18a` |
| `ohai_key_config` | `id`, `kem`, `kdf`, `aead`, `public_key`, `expiration_date` | fetch de key-config OHAI (`WaOhaiHttpClient`, `X/HcW` en 2.27.2.2); el sitio de escritura real no es visible en Java | `HUF` (gestor OHAI) encapsula las solicitudes de Private Processing. Ids observados en el dispositivo 36.1: `kem=32` (DHKEM X25519 / HKDF-SHA256), `kdf=1` (HKDF-SHA256), `aead=1` (AES-128-GCM), `id=150`; esto corrige una suposición previa de ChaCha20-Poly1305. Los valores vienen del server y no se releyeron en 2.27.2.2 | campos `found`; sitio de escritura `inferred` |
| `nc_prefs` | `encryption_secret_key`, `encryption_secret_key_list` (set de rotación con ids de clave), `Base64(protobuf)` | `C268012u.A05()` a partir de una clave de metadatos proporcionada por el server | `C268012u.A01()/A02()` cifran/descifran ClientContactMetadata; `A04()` borra | `found` |
| `migration_export` | `/export/enc/prefetched/{owner, version, account_hash, server_salt, seed, last_fetch_time}` | `C29158Cld.A02()` a partir de un handshake de exportación del server | `A01()` deriva las claves de cifrado de exportación (`seed` material base, `server_salt` sal KDF); `A08()` borra las claves al terminar | `found` |
| `wacrypto` | `signed_prekey_id_seed_migration_completed` (bool) | `CNV.A00()` migración local | decide entre generación de id de signed-prekey de Signal heredada y basada en semilla | `found` |
| `canonical_ent_credentials` | `fb_id`, `access_token`, `password`, `timestamp_ms`, `ttl_seconds`, `analytics_claim`, `user_lid` | `C29411Dn.A05` vía `CanonicalUserCompanionDeviceManager.onCredentialsReceived(...)` (aprovisionamiento de credenciales de companion HTTP/JSON, shim `C18180m0` = FBCredentialsStore) | `A00()` lee una estructura de credencial, condicionada por `A04()` (el `user_lid` almacenado debe coincidir con el LID de la cuenta actual) y por AB props. Lado cuenta Meta del login; el lado WhatsApp es OPAQUE | `found` |
| `fb_credentials_prefs` | `pref_fb_user_credentials_encrypted` (blob JSON cifrado), `pref_fb_user_certs_encrypted`, `pref_fb_canonical_credential_validation_status_<id>` | `C18190m1.A01()` desde la misma ruta de aprovisionamiento, cifrado vía `C18270m9.A01()` | `C18180m0.A03()` descifra; vínculo WAFFLE/accounts-center | `found` |
| `account_linking_prefs` | `pre_consent_bloks_integrity_{timestamp, disclosure_id, df_token, enc_token, jurisdiction}` (df/enc Base64; vacíos en el volcado) | `C139275yi` (handler `BloksPreConsentGraphqlIntegrityCheck`) a partir de una respuesta IQ XMPP | `C118705Cl.A00()` alimenta la validación del vínculo WAFFLE | `found` |
| `nta_bundle_cache` | `encrypted_bundle`, `eligibility_flags` (proto JSON), `data_checksum`, `wa_rpc_session_id`, `schema_version` (2), `cache_ttl_sec`, `last_refreshed_ts` | `NtaBundleCacheManager.A02` tras MEX `MexGetCacheableUnlinkedBundleApi.A00()` | `A04()` precarga; la validación de TTL `A00()` (`now - last_refreshed >= cache_ttl*1000`) controla el bundle cifrado de cuentas anidadas | `found` |
| `mft_trusted_device_prefs` | `tdf_shared_prefs_key` (JSON: vínculo de dispositivo + `family_device_id`) | `L0X` a partir de la mutación GraphQL `fbpay_create_authentication_ticket_based_factor` | factor de dispositivo de confianza | `found` |
| `bot_pki_crl_prefs` | `whatsapp_feature/crl-data`, `whatsapp_simple_signal/crl-data`, `crl-fetched-at`, `crl-next-update` | `DN7` a partir de un IQ de entrega de certificados del server | cadena de certificados PKI de bots + CRL (material público de CA, blobs omitidos) | nombres de claves `found` |
| `security_prefs` | sección 5.7 | `C24420AjD`, `C24044Ad3` | `C13700e6.A02(id)` controla la aplicación de privacidad, la UI de defense-mode, la detección de escuchas | `found` |
| `device_capabilities` | `registered_devices` (set de JIDs de dispositivos companion), `chat_lock_support_level:<deviceJid>` por dispositivo, `member_tag_{sender,receiver}_enabled`, `contact_refresh_supported` | `C721936w.A03(Set)` en el ciclo de vida del emparejamiento; `C3FP.Bgx(DeviceJid, caps)` a partir del protobuf del handshake de capacidades | `C721936w.A01()`; los ints por dispositivo controlan la aplicación de chat-lock y la UI de capacidades. Contexto de dispositivos vinculados: [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) | `found` |
| `companion_mode_prefs` | `primary_features` (StringSet), `previously_logged_out_from_primary`, `companion_syncd_critical_bootstrap_state` | `C25547B5w` (a partir de flags protobuf `primaryFeature_`), `C0SG` (evento de logout), `C051408u` | flags de sync/bootstrap del companion, identidad firmada | `found` |
| `acs_token_*` | una sola entrada de token por servicio ACS | `AcsTokenRepository` | autenticación ACS por servicio | nombre `found`; contenido no leído |

Otros archivos que contienen valores con forma de identificador (nombres de claves anotados, valores no leídos): `voip_prefs` (`previous_call_peer_id`, `previous_relay_call_uuid`), `pixel_besties` (`device_identifier`), `lacrima`, `music_prefs`, `com.whatsapp_preferences_light` (claves de identidad de arriba).

---

## 7. Catálogo de flags de ToS de IA

Dos espejos: `bonsai_prefs` almacena `ai_entry_point_<NAME>_TOS` (int, marcador de versión de ToS `YYYYMMDD`) o booleanos simples; `startup_prefs` almacena booleanos `*_tos_accepted` (sección 5.3). Propietario `C4EV` (bonsai, 36.1); clase de startup `X/1ec` (2.27.2.2).

| Era | Nombres | Tier |
|-----|-------|------|
| 34.4 (`bonsai_prefs`, 15 claves) | `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AI_OPEN_GROUP_DISCOVER_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_TEE_GROUP_DISCOVER_TOS`; bools `meta_ai_imagine_me_tos_accepted`, `ai_threads_post_compatible_setup_done`, `ai_inline_tos_rendered`, `ai_threads_companion_compatible` | `found` |
| 2.26.49.6 | entradas `*_DISCOVER_TOS` y sus flags de startup eliminadas; añadidas `AI_WORLD`, `IMAGINE_ME`, `GROUP_CALL_*`, `INCOGNITO` y variantes regionales BR/US/EU; el `bonsai_prefs` del dispositivo 49.6 también tiene una clave `bot_command_last_fetch_<jid>` por bot | `found` |
| 2.27.2.2 enum `X/1mU` | aún contiene `MASTER_TOS`, `AI_OPEN_GROUP_TOS`, `AGENT_TOS`, `AI_PRIVACY_TOS`, `INVOKE_TOS`, `SIDE_CHAT_TOS`, `AI_TEE_GROUP_TOS`, `AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `AI_WORLD_TOS`, `IMAGINE_ME_TOS`, `INCOGNITO_TOS`, `AI_GROUP_CALL_*`, `WARP_TOS`, `*_INLINE_*` y variantes BR/EU/UK/US; cero coincidencias de `DISCOVER_TOS` en todo el árbol smali | `found`; nombres regionales/inline no releídos |
| 2.27.2.2 `BotInteractionType` (`com.whatsapp.bot.infra.core.tos`, smali_classes2) | `.enum` con `$VALUES` de tamaño 23 (0x17): 16 constantes simples (`AGENT_TOS`, `AI_GROUP_CALL_{CALLEE,CALLER,START_CALL}_TOS`, `AI_OPEN_GROUP_TOS`, `AI_PRIVACY_TOS`, `AI_TEE_GROUP_TOS`, `AI_VOICE_FAB`, `AI_VOICE_WAVEFORM`, `AI_WORLD_TOS`, `INCOGNITO_TOS`, `MASTER_TOS`, `META_AI_IMAGINE_ME_NUX/TOS`, `SIDE_CHAT_TOS`, `SMB_MASTER_TOS`) + 7 subclases con cuerpo de constante `X/1q5`..`X/1qB` (`AI_STUDIO_TOS`, `META_AI_SHORTCUT_TOS`, `INVOKE_TOS`, `WARP_TOS`, `AI_GROUP_AGENT_NON_INITIATOR_NUX`, `AI_GROUP_MUSE_INITIATOR_NUX`, `AI_HATCH_M2M_CONSENT`); 16 + 7 = 23. Si 49.6 tenía el mismo conjunto es `unknown` | `found` / delta `unknown` |

Nota: una pasada anterior del research archive leyó las clases de valor único `X/1q5`..`X/1qB` como *no* `BotInteractionType`; la revisión lo desmintió (son cuerpos de constantes de enum con `.super BotInteractionType`).

---

## 8. Prefs de telemetría y métricas diarias: forma

El catálogo de 190 archivos es en su mayoría contabilidad. Formas recurrentes (`found` estructuralmente en el escaneo de 193 archivos, 36.1):

| Forma | Ejemplos | Contenido |
|-------|----------|---------|
| Contadores de agregado diario | `*_daily_*`, `single_emoji_message_daily_logging_pref`, `transcription_daily_logger`, `qr_code_daily_prefs`, `vpa_daily_prefs` | contadores `int` + `long` del último agregado |
| Backoff de sync / marcas de último sync | `contact_sync_prefs`, `mc_fetch_tracker`, `sticker_store_*` | `long` por dominio de sync |
| Seguimiento de impresiones / QP | `status_logged_qp_events`, `com.whatsapp.psa.qp_surface`, `aura_upsell_impression_prefs`, `username_pin_upsell_banner` | sets de ids de eventos, marcas de última visualización (límite de frecuencia) |
| Blobs JSON por día | `chat_message_engagement_pref`, `status_ranking_prefs` | JSON con clave de fecha de calendario; nombres de campos `sent`, `received`, `min`/`p50`/`p75`/`p90`/`p95`/`max`; los recuentos son actividad real y no se reproducen |
| Tablas de muestreo / config | `critical_event_client_prefs`, `field-stats-events-sampling`, `WAMO_PREFERENCES` | tablas de tasas de AB props / server |
| Puntuación de interacción de hilos | `thread_interaction_*` (8 archivos, una factory `C48460Lfi`) | puntuaciones de engagement por dominio + marcas de creación + flag de barrido |
| Marcadores `<map/>` vacíos | p. ej. `about_consumption_daily_logger` en el volcado 36.1 | sin claves |

Semántica de eventos WAM: [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 9. Archivos que no son de WhatsApp

### 9.1 Terceros

`com.google.android.gms.appid`, `com.google.firebase.messaging`, `com.google.mlkit.internal`, `FirebaseHeartBeat<base64>`, `AwOriginVisitLoggerPrefs`, `WebViewChromiumPrefs` (6 archivos, `3P`); `lacrima` es `Meta` (sección 4.12).

### 9.2 Archivos propios de mods (estilo WAEnhancer)

| Archivo | Claves | Estado |
|------|------|--------|
| `WaGlobal` | `ghostmode`, `need_restart`, `pending_changes`, `ignored_version` | almacén de ajustes del mod, escrito por un hook de Xposed; los literales `ghostmode`/`WaGlobal` no aparecen en ninguna parte del smali de 2.26.36.1 ni 2.27.2.2 (`found`, solo ausencia) |
| `UnobfuscatorCache`, `UnobfuscatorCacheStrings` | `wae_version_name`, `loadExpirationClass`; ids de recursos de cadenas | caché de desofuscación de clases/cadenas en runtime del mod |
| `sender_key_bucketing_rollback` | `manual_enabled`, `primcomp_enabled` | clasificado como artefacto de mod en la nota de 36.1; **contradicho** en 49.6/2.27.2.2: el smali stock `X/Gsl` / `X/EfQ` registra `SenderKeyBucketingRollback/rollback detected primcomp=... manual=...`. El nombre de archivo y ambos nombres de claves no son string literals en 49.6 ni en 2.27.2.2. El origen del nombre de archivo sigue siendo `unknown`; la lectura como componente stock es `inferred` |

El data root de 36.1 provino de una instalación modificada, por lo que estos archivos no deben atribuirse a WhatsApp. Ninguno de los tres existe en el dispositivo 49.6 (ni de primer nivel ni por cuenta); eso no prueba nada sobre si el mod estuvo instalado allí alguna vez (`unknown`). Relacionado: [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md).

---

## 10. Deriva de versión

### 10.1 Recuentos de archivos y claves

| Versión | Fuente | Archivos de primer nivel | Notas |
|---------|--------|-----------------|-------|
| 2.26.34.4 | dispositivo | 190 | estudio original |
| 2.26.36.1 | dispositivo | 193 | añade notablemente `nta_bundle_cache`, `migration_export`, prefs WAFFLE |
| 2.26.49.6 | dispositivo, actualizado desde 47.5 | 261 (+ 158 por cuenta) | 87 nuevos, 14 archivos documentados desaparecidos |
| 2.27.2.2 | solo smali | `unknown` | sin data root |

`ab-props.xml` de 2.26.49.6: 8.075 claves numéricas, 412 `<code>_expo_key`; tipos boolean 6.618, int 1.097, string 726, float 51, long 2, set 2 (34.4: 6.321 numéricas, boolean 5.180, int 891, string 242, float 36, long 3). `found`.

### 10.2 Cambios (comparados con 2.26.34.4 salvo que se indique)

| Elemento | Cambio | Tier | Versión |
|------|--------|------|---------|
| `ab_table_init_prefs` / `pref_ab_table_last_completed_init_ver` | archivo eliminado; estado movido a las filas `wa_props` de `wa.db` `ab_table_last_completed_init_ver`, `ab_table_checkpoint_init_ver`, `ab_table_last_processed_id` (TEXT). Son el **checkpoint de reconstrucción de la libreta de direcciones** (`AbTableInitStore`), no props de experimentos A/B. El literal `ab_table_last_completed_init_ver` está en `AbTableInit$startRebuild$1` y `X/3Wd`; los literales de prefs no existen ni en el consumidor ni en Business 2.27.2.2 | `found` | 49.6, 2.27.2.2 |
| `ab-prechatd-props` | una clave en 34.4, mapa vacío en 49.6 | `found` | 49.6 |
| `ab-private-abprop` | 1 clave en 34.4, 7 claves en 49.6 | `found` | 49.6 |
| `username_prefs` | `username_ever_reserved`, `username_fetched` ausentes, `username_ever_created` presente | `found` | dispositivo 49.6 |
| `interop_ui` | el conjunto de claves documentado está ausente en el dispositivo | `found` | dispositivo 49.6 |
| `startup_prefs` | cambió el conjunto de flags de ToS de IA (sección 7); `startup_migrated_version` 20 a 21 | `found` | 49.6 / 2.27.2.2 |
| `syncd_prefs` | seis claves añadidas (sección 5.4); literales movidos entre clases en 2.27.2.2, conjunto de claves sin cambios | `found` | 49.6 / 2.27.2.2 |
| Eliminados del dispositivo 49.6 | 14 archivos documentados incl. `ab_table_init_prefs`, `chat_lock`, `device_capabilities`, `instrumentation`, `switcher_prefs`, `ptv_prefs`, `tee_test_prefs` | `found` | dispositivo 49.6 |
| Nuevos en 49.6 | `hatch_*`, `muse_*`, `acs_token_WA_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*` | `found` (nombres) | dispositivo 49.6 |
| Literal aún presente en el smali de 2.27.2.2 | `chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities` (cada uno en 1 a 8 clases, consumidor y Business). La presencia del literal no demuestra que el archivo se cree; el dispositivo 49.6 carecía de ellos. `chat_lock` y `device_capabilities` son cadenas genéricas cortas y pueden usarse con otros fines | literales `found`; instanciación `unknown` | 2.27.2.2 |

### 10.3 Muestreo de literales de 2.27.2.2

Recuento de clases smali que contienen el nombre exacto entre comillas, consumidor `com.whatsapp` / Business `com.whatsapp.w4b` (`found`, comprobación propia, 2026-12-31). Business muestra la misma capa de prefs compartida; los contenidos no se compararon.

| Nombre | Consumidor | Business |
|------|----------|----------|
| `ab-props` | 13 | 13 |
| `keystore` | 8 | 8 |
| `chat_lock` | 8 | 8 |
| `device_capabilities` | 6 | 6 |
| `scam_detection_prefs` | 3 | 3 |
| `nc_prefs`, `voip_prefs` | 2, 2 | 2, 2 |
| `private_ai_prefs`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs` | 1 cada uno | 1 cada uno |
| `groupAbProps`, `security_prefs`, `chatCounts`, `thread_user_secret`, `usernames_prefs`, `fb_credentials_prefs`, `account_linking_prefs` | 2, 4, 5, 2, 2, 2, 2 | no comprobado |
| `wacrypto`, `nta_bundle_cache`, `canonical_ent_credentials`, `mft_trusted_device_prefs` | 1 cada uno | no comprobado |
| `ab_table_init_prefs`, `WaGlobal`, `ghostmode` | 0 | 0 para `ab_table_init_prefs`; los demás no comprobados |

### 10.4 Disposición multicuenta (dispositivo 2.26.49.6, `found`)

Las prefs con ámbito de cuenta viven en `accounts/<dir_id>/shared_prefs/` (158 archivos, dir `1013`); 155 de esos nombres también existen en el primer nivel. `syncd_bootstrapped_mutations` aparece solo en la copia por cuenta. Los archivos cuyos nombres están en el conjunto solo-MultiAccount (sección 2.1) deben crearse a través de `MultiAccountSharedPreferencesFactory`. Qué archivos son por cuenta y cuáles globales en 2.27.2.2 es `unknown`.

---

## 11. Resumen de origen de datos

| Origen | Archivos (representativos) | Tier |
|--------|------------------------|------|
| Config del server / IQ / GraphQL / MEX | `ab-*`, `groupAbProps`, `route_selector_prefs`, `block_reasons_prefs`, `report_reasons_prefs`, `meta_ai_prefs`, `ai_subscription_prefs`, `tos_gating_prefs`, `nta_bundle_cache`, `account_linking_prefs`, `security_prefs` (defense/lockout), `bot_pki_crl_prefs`, `nc_prefs`, `migration_export`, `ohai_key_config` | `found` donde se cita un call site, si no `inferred` |
| Entrada de usuario / ajustes | `com.whatsapp_preferences_light` (privacidad, interruptores), `register_phone_prefs`, `bonsai_prefs`, `status_prefs`, `disappearing_mode_prefs`, `chat_lock` | `found` / `inferred` |
| Contadores locales / agregados diarios | archivos de telemetría (sección 8), `stickers`, `chatCounts` | `inferred` |
| Native (`.so` a través de JNI) | sellado de claves de cliente de `keystore`, `integrity_ai_inference_daily`, `delay_handler_*`, `embeds_prefs`, `ptt_prefs`, `offline_resume_metrics`, `daily_metrics_prefs`; sitio de escritura de `ohai_key_config` inferido native/inline | mixto |
| Aprovisionamiento de companion (HTTP/JSON) | `canonical_ent_credentials`, `fb_credentials_prefs` | `found` |

---

## 12. Distinciones clave

| No confundir | Con |
|----------------|------|
| `ab-props` (SharedPreferences, valores de experimentos A/B por código de wire) | filas `ab_table_*` de `wa.db` `wa_props` (checkpoint de reconstrucción de la libreta de direcciones) |
| claves estáticas Noise de `keystore.xml` | claves de sesión/identidad Signal de `axolotl.db` (otro almacén, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) sección 5) |
| `canonical_ent_credentials` (credencial ENT de Meta, aprovisionada por companion) | login con contraseña OPAQUE (lado WhatsApp, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)) |
| `nta_bundle_cache` (caché de vinculación de cuentas WAFFLE; NTA = caché de cliente de vinculación de cuentas, resuelto en código 36.1) | cualquier significado de análisis de tráfico de "NTA" |
| `WaGlobal` / `Unobfuscator*` (mod) | prefs de WhatsApp |
| `outgoing_offer_tracker` (ofertas de pago) | ofertas de llamada (`unacked_call_stanzas`, `voip_prefs`) |
| `com.whatsapp_preferences` (archivo Android simple, hashes AB) | `com.whatsapp_preferences_light` (ajustes cargados de identidad, `C09E`) |
| `tos_gating_prefs` (control de fetch de ToS del server) | flags de aceptación de ToS de IA de `startup_prefs`/`bonsai_prefs` |
| nombres de prefs solo-MultiAccount | nombres que la factory simple puede crear |

Caso de error: crear un nombre solo-MultiAccount a través de la factory estándar falla con el mensaje `Pref not allowed to instantiate using SharedPreferencesFactory` (sección 2.1).

---

## 13. Notas / límites

Solo análisis estático; no se observó tráfico y nada de esto está `tested` en runtime. Las filas derivadas de dispositivo provienen de lecturas solo de nombres de claves de data roots locales (2.26.34.4, 2.26.36.1, 2.26.49.6); las filas de smali son string literals y estructura de clases. Los ids de clases ofuscadas son específicos de cada versión y no se resolvieron de nuevo para 2.27.2.2 (los ids de las secciones 4 y 6 son de 2.26.36.1 salvo que se indique). El inventario de propietario/escritor/lector de 174 archivos se compiló mediante una traza automatizada multipasada en 2.26.36.1 y no se verificó a mano fila por fila; solo se verificaron así los 15 archivos relevantes para la seguridad y los archivos de mods. La versión de cabecera 2.27.2.2 refleja las comprobaciones de literales de las secciones 5-7 y 10; el catálogo en sí es una imagen de dispositivo de 36.1 a 49.6.

| # | Desconocido / no reverificado | Tier |
|---|---------------------------|------|
| 1 | Recuento de archivos, distribuciones de tipos de valor y disposición por cuenta de una instalación 2.27.2.2 (no se leyó ningún data root) | `unknown` |
| 2 | Ids de clase de propietario/escritor/lector para 2.27.2.2 (rotaron; solo se vieron los ids nombrados en las secciones 5-7) | `unknown` |
| 3 | Si `ab-prechatd-props.xml` está vacío en 2.27.2.2 | `unknown` |
| 4 | Construcción dinámica de `username_fetched` (no es un literal en 49.6/2.27.2.2) | `unknown` |
| 5 | Origen del nombre de archivo `sender_key_bucketing_rollback` y de sus dos claves | `unknown` |
| 6 | Sitio de escritura de `ohai_key_config` (no visible en Java) y los valores suministrados por el server de `kem`/`kdf`/`aead` en 2.27.2.2 | `unknown` |
| 7 | Si el mod nunca se instaló o se eliminó en el dispositivo 49.6 | `unknown` |
| 8 | Si `syncd_bootstrapped_mutations` equivale a la lista de tipos de acción de [WA_APPSTATE_SYNC.md](WA_APPSTATE_SYNC.md) (sin diff) | `unknown` |
| 9 | Si 49.6 tenía los mismos 23 valores de `BotInteractionType`; los nombres regionales BR/EU/UK/US y `*_INLINE_*` de `X/1mU` no se releyeron | `unknown` |
| 10 | Semántica de los flags de factory `C00G(boolean,boolean,boolean)` y de los conjuntos de nombres especiales `A00`-`A04` | `unknown` |
| 11 | Si los archivos cuyos literales siguen en 2.27.2.2 (`chat_lock`, `switcher_prefs`, `instrumentation`, `ptv_prefs`, `tee_test_prefs`, `device_capabilities`) se siguen creando | `unknown` |
| 12 | Contenidos, claves y propósitos de los 87 archivos nuevos en 49.6 (`hatch_*`, `muse_*`, `private_ai_prefs`, `scam_detection_prefs`, `usernames_prefs`, `wa_tethered_*`); solo se conocen los nombres | `unknown` |
| 13 | Unas 150 claves de `com.whatsapp_preferences_light` no enumeradas en el research archive | `unknown` |
| 14 | Diferencias específicas de Business en el contenido de las prefs (solo se compara la presencia de literales; los literales solo de consumidor de la sección 10.3 no se comprobaron en Business) | `unknown` |
| 15 | Exactitud por fila del inventario automatizado de 174 archivos (propietario, origen, lector) | `inferred` |
| 16 | Propósito de las claves de exposición `<code>_expo_key` y `mc_expo:*` más allá de "tokens de registro de exposición" | `inferred` |

No leído para este informe: ningún valor de prefs, contenido de cachés binarias, la capa SQLite (ver [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) ni los archivos de caché de Lacrima/WatLS.
