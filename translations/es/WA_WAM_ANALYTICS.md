<!-- src-sha1: a7ee1f8f6bfd4694f57a15a87eba4eb39ea11454 -->
# WhatsApp WAM Analytics — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-23
**Alcance:** telemetría WAM ("WhatsApp Metrics") de Android — modelo de eventos (ids de evento, campos, canales REGULAR / REALTIME / PRIVATE / canal 3), pipeline de logging en Java, muestreo y pesos por evento, runtime nativo (`libwhatsapp.so`), atributos comunes, buffers en disco, formato de cable WAM, subida regular (IQ `w:stats`), subida privada (IQ de credencial + transporte separado), `wam_daily` y el cron diario, ids de private-stats y su rotación, manejo de privacidad, feature flags, familias de eventos notables, comparación con Baileys, qué queda desconocido

---

## 1. Qué es WAM en este build

WAM es un pipeline de métricas del lado cliente: se crean eventos tipados en Java (o se convierten a partir de estadísticas nativas de llamadas), se muestrean, se pasan a un runtime nativo que los serializa en buffers binarios almacenados bajo `files/wam/`, y se suben al servidor. Es telemetría exclusivamente saliente. Nada en el protocolo de chat depende de ella. Todas las afirmaciones son análisis estático del APK decompilado (`versionCode 264100600`) más las cadenas nativas de `libwhatsapp.so` y el formato de los archivos de buffer encontrados en un directorio de datos de app de este build. Niveles: **found** = leído en código o en un archivo de buffer, **inferred** = deducido, **unknown** = no resoluble de forma estática. Los nombres ofuscados son por build y fueron re-resueltos a partir de cadenas estables en 2.26.41.6 (cadenas de log, nombres de evento `wam_*`, valores de atributo IQ).

| Entidad | Nombre en 2.26.41.6 | Rol |
|--------|----------------|------|
| Clase base de evento | `C0Fc` | `code`, `samplingRate`, `bufferChannel`, `psId`; `getFieldsMap()` abstracto (ids numéricos), `getFieldsMapForFalco()` (nombres), `getEventNameForFalco()`, `validate()` |
| Tupla de muestreo | `C036300x` | niveles de peso; `A00` es el peso que usa el sampler |
| Resolutor de muestreo | `C0Fg` + `C06580Fh` | override de peso por evento desde prefs `field-stats-events-sampling` |
| Logger (fachada del runtime WAM) | `C06650Fo` (`InterfaceC06640Fn`); `C40098Hdb` reparte hacia él y hacia el logger Falco en Java `C40099Hdc` | post `CNW`, post con muestreo `CNI`, flush `CXW`, reset `CUj`, flush y espera `CXZ` (2500 ms); init en `RunnableC29323CoA` caso 33 |
| Puente JNI | `com.whatsapp.wamsys.JniBridge` | `jvidispatch*` de Java a nativo, `jnidispatch*` de nativo a Java |
| Atributos comunes | `C06590Fi` (`CYl(value, attrId, channel)`), init en `RunnableC29340CoR` caso 0 | atributos globales por canal |
| Manejador de AB-props | `C28894Cgv` | parsea `<props>` incl. `event_code` / `sampling_weight` |
| Evento diario | `C0Fp` (`wam_daily`, id 1158) | estado del dispositivo y de la app |
| Cron diario | `C28643Ccj` (`WamDailyEventDailyCron`), alarma en `BEL` (`DailyCronAction`) | construye y publica `C0Fp` |
| Evento de llamada | `com.whatsapp.fieldstats.events.WamCall` (id 462) | creado a partir de estadísticas nativas de llamadas, publicado por `C24895Anr` |
| Runtime nativo | `libwhatsapp.so` (`WAMRuntime`, `WAMBufferStore`, `WAMTransportRegular`, `WAMTransportPrivate`, `WAMPSIDProfile`) | buffers, ids, subidas |

### 1.1 Actualización 2.27.2.2 (2026-12-31, re-verificación parcial)

El header se queda en 2.26.41.6: solo las afirmaciones nombradas aquí se re-verificaron contra el árbol apktool de 2.27.2.2 (consumer, versionCode 270200200) y el research archive (`Protocols/wam-analytics`, `Protocols/wam-daily`, "2.27.2.2 re-verification"); todo lo demás sigue siendo la lectura de 2.26.41.6 y no lleva ninguna afirmación de 2.27.2.2. Solo estático, nada probado en vivo. Los ids ofuscados rotaron de nuevo; handles de 2.27.2.2, cada uno re-resuelto por cadena o comportamiento (found):

| Rol | 2.26.41.6 | 2.27.2.2 | Resuelto por |
|------|-----------|----------|-------------|
| Clase base de evento | `C0Fc` | `X/0Ef` | abstract `getEventNameForFalco` / `getFieldsMap` / `getFieldsMapForFalco` / `getFieldsMapForLogging`, `DEFAULT_SAMPLING_RATE` |
| Tupla de muestreo | `C036300x` | `X/00Y` | ctor `(a,b,c,flag)` delega a `(a,b,b,c,flag)`, campos `A02,A01,A00,A03`; `A00 = b` sigue siendo el peso del sampler; `DEFAULT_SAMPLING_RATE` sigue `(1,20,20)` |
| Resolvedor de muestreo | `C0Fg` + `C06580Fh` | `X/0Ek` (`A00(00Y,int,bool)`), string de prefs en `X/0El` | "(sampled with weight " / "(dropped)" en `X/0RI.A02` |
| Logger / ruta de post | `C06650Fo`; runnable `X.1Fc` | `X/0RI`; runnable `X/1P6` | "Unsupported channel type: ", `wam-event/`, test de allowlist del canal 3, latch `0RI.A0I` |
| Allowlist del canal 3 | `AbstractC38512Gog` | `X/GL3` (`A00` 3 ids, `A01` 5 ids) | los mismos 8 ids que los 8 eventos del canal 3 |
| Config de init del runtime | `RunnableC29323CoA` caso 33 | `X/Of3` | claves `platform_code` ... `enable_ps_upload_v2`, "WAJContextInitWAMRuntime" |
| Atributos comunes | `C06590Fi` / `RunnableC29340CoR` | `X/OhJ` (`A01(…, attrId)`) | attr 17 = `"2.27.2.2"`, 21 = `true`, gate 0x315d |
| Evento diario / cron / alarma | `C0Fp` / `C28643Ccj` / `BEL` | `X/MpA` / `X/OWS` / `X/Mkp` | id 1158, `WamDailyEventDailyCron`, `com.whatsapp.action.DAILY_CRON` |

Sin cambios en 2.27.2.2 (found): `JniBridge` (30 despachadores `jnidispatch*` no nativos con cuerpo, 49 `native jvidispatch*`), `WamCall` y `WamJoinableCall` como únicas clases que quedan en `fieldstats.events`, stubs `serialize` que lanzan `NullPointerException("serialize")` contra una interfaz de sink vacía (`X/3nl`), sin `libwamsys.so`. Cadenas nativas de `libwhatsapp.so` aún presentes (solo presencia, no es posible un diff de bytes): `WAMBeacon`, `no-enough-storage`, `wamt-o`, "buffer/rotated stream id", `wam-metadata`, `WAMMetadataPSIDProfile`, `WAMMetadataPrivateCredential`, `WAMPSIDProfileRotatePSID`, "invalid rotationInDays", `RTPS`, las cadenas de clave de private-stats de 2.3 (`default_ps_id`, `id_pre_metrics`, `id_ttl_daily/weekly/monthly/90_days`, `group_exit_experience_id`, `group_safety_check_id`), "beginning upload v2", `WAGAggregation`, cadenas de credencial de privatestats ("renewing", "401, no more endpoints", "Invalid signature received from server").

Cambiado en 2.27.2.2 (detalles en línea): conteo de clases de evento 1008 a 1000 (2.2), pobladores de `wam_daily` 28 a 32 (11.2), las claves de init del runtime `enable_extra_logging` / `enable_aggregation` / `aggregation_config` ya no se fijan desde Java (4), el esquema de `wam_daily` llega al id de cable 380 y 96 claves Falco `sg_*` distintas (11.4).

No es WAM, no confundir (ver 17): el logger Falco sombra del lado Java (`C40099Hdc`, `FFLogger`), el subidor de crashes y logs etiquetado `wam-event/<name>`, los tokens ACS de otros proyectos, y la palabra `fieldstats` usada por las estadísticas nativas de llamadas (`prepare_wa_call_fieldstats`).

Las señales de integridad de cliente que viajan dentro de WAM (`is_rooted`, `is_genymotion`, `is_whatsapp_plus_user`, atributos 6251 y 10255) se describen en [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) y aquí solo se referencian.

---

## 2. Modelo de evento

### 2.1 Clase de evento (`C0Fc`)

Cada evento es una clase generada; el constructor es `super(code, samplingTuple, bufferChannel, psId)`, p. ej. `wam_daily`: `super(1158, new C036300x(1, 1, 1, false), 0, -1)`, `getEventNameForFalco() = "wam_daily"`, `internalFalcoMigrationBatchNumber() = 12`.

| Miembro | Significado | Nivel |
|--------|---------|------|
| `code` | id numérico de evento (1158 para `wam_daily`, 460 `wam_login`, 462 `wam_call`, 854 `wam_message_send`) | found |
| `samplingRate` | `C036300x(a, b, c, flag)` se almacena como `A02=a, A01=b, A00=b, A03=c`; el sampler usa `A00 = b`. Por defecto `C0Fc.DEFAULT_SAMPLING_RATE = (1, 20, 20)` | found |
| `bufferChannel` | 0..3, ver 2.2 | found |
| `psId` | `-1` = no privado; en otro caso un hash de clave de private-stats, ver 2.3 | found |
| `getFieldsMap()` / `getFieldsMapForFalco()` | id numérico de campo a valor (pasado a nativo) / nombre en snake_case a valor | found |
| `validate()` | lista de violaciones (`.nonnull` y reglas similares), ver 3.2 | found |
| `serialize(C3T8)` | el cuerpo es `throw new NullPointerException("serialize")`; la serialización es nativa | found |
| `getFieldsMapForLogging()` / `writeFieldsForFalco(...)` / `getHasFalcoFieldWriter()` | miembros adicionales en las clases de evento de 2.27.2.2 (`X/0Ef`, `X/MpA`); si existían en 2.26.41.6 es desconocido | found (2.27.2.2) |

Los campos usan tipos boxed de Java (`Boolean`, `Integer`, `Long`, `Double`, `String`). Los enums y timers viajan como enteros (inferido del setter de atributo, que solo acepta null / String / Integer / Long / Double / Boolean). `wam_daily` tiene 218 slots numéricos y 205 slots con nombre (13 slots numéricos son solo null), idéntico al conteo anterior de 2.26.35.8.

### 2.2 Canales

| `bufferChannel` | Eventos (parseados) | Nombre (etiquetas inferidas; Java usa enteros planos) | Nivel |
|-----------------|-----------------|------|------|
| 0 | 824 | REGULAR | found |
| 1 | 8 | REALTIME | found |
| 2 | 168 | PRIVATE (necesita un id de private-stats, ver 2.3) | found |
| 3 | 8 | realtime privado anónimo, "RTPS" en cadenas de log nativas (etiqueta inferida) | found / inferred |

Total parseado: 1.008 clases de evento con ids distintos (2.26.41.6). (Cambiado en 2.27.2.2: `rg -l getEventNameForFalco smali*` devuelve 1.000 archivos, 995 de los cuales definen el método; el reparto por canal no se re-derivó, así que los conteos 824 / 8 / 168 / 8 de arriba siguen siendo de 2.26.41.6 y el delta 1.008 a 1.000 es solo un cambio de conteo, found para el lado 2.27.2.2.) El mapeo se pasa sin cambios a nativo (argumento `jvidispatchIIIIIOO` channel 0..3). Cualquier otro valor lanza `IllegalArgumentException("Unsupported channel type")`.

Eventos REALTIME (ids): 2098 `wam_ui_action_real_time`, 5504 `wam_wefr_client_exposure`, 5278 `wam_android_test_realtime`, 6640 `wam_wefr_group_client_exposure`, 6088 `wam_restore_contacts_realtime_event`, 4290 `wam_wa_fs_chat_transfer`, 2872 `wam_xplatform_migration_export`, 6266 `wam_cac_client_event` (found).

Eventos del canal 3: 5164 `wam_wam_test_anonymous_realtime`, 7312 `wam_mm_signal_undisclosed`, 7352 `wam_mm_signal_realtime`, 6160 `wam_wamo_video_event`, 6158 `wam_wamo_ctwa_1pd_conversion`, 7956 `wam_wamo_promo_pog_impression`, 5712 `wam_wamo_promo_reporting_events`, 7350 `wam_wamo_alv2_link_click` (found). `C06650Fo.A01` descarta un evento del canal 3 a menos que su código esté en dos arreglos hard-coded (`AbstractC38512Gog.A00` 3 ids, `A01` 5 ids). Esos 8 ids son exactamente los 8 eventos del canal 3, así que en este build el check no descarta nada (inferido a partir de los conjuntos de ids). (2.27.2.2: sigue siendo cierto, `X/GL3.A00` = 5164, 7312, 7352 y `A01` = 5712, 7956, 6160, 7350, 6158, resueltos desde las clases de evento; esos ocho eventos siguen llevando el canal 3; found.)

### 2.3 Ids de private-stats (`psId`)

| `psId` (int) | Cadena de clave en el archivo de perfil nativo | Rotación (días) | Eventos | Nivel |
|--------------|-----------------------------------|-----------------|--------|------|
| `-1` | ninguna (no privado) | – | 832 (regular + realtime) | found |
| `0` | `none` (el global de buffer 6005 contiene la cadena `none`) | – | 94 (86 privados + 8 canal 3) | found; mapeo "none" inferido |
| `113760892` | `default_ps_id` | nunca (`-1`) | 66 | found |
| `56300709` | `id_pre_metrics` | nunca (`-1`) | 1 (`wam_ps_app_launch`) | found |
| `248614979` | `id_ttl_daily` | 1 | 4 | found |
| `42196056` / `191000728` | `id_ttl_weekly` / `id_ttl_monthly` | 7 / 30 | 0 | found |
| `37887164` | `id_ttl_90_days` | 90 | 1 (`wam_clock_skew_difference_t`) | found |
| `152546501` | `group_exit_experience_id` | 30 | 4 | found |
| `216763284` | `group_safety_check_id` | 30 | 6 | found |

Las cadenas de clave y los días de rotación se leyeron de los ocho archivos `WAMMetadataPSIDProfile-*` (ver 6.3), los conteos de evento de las clases de evento. (2.27.2.2: las ocho cadenas de clave siguen presentes en `libwhatsapp.so`; los psIds 56300709 `wam_ps_app_launch` y 37887164 `wam_clock_skew_difference_t` se re-leyeron en los constructores de evento; los conteos por psId no se re-derivaron. `wam_ps_app_launch` ahora muestrea `(1,200,1000)`, es decir peso 200; found.)

### 2.4 Pesos a través del catálogo

Peso de esquema efectivo `A00` por evento (el evento se conserva con probabilidad 1/peso y el peso se almacena junto con el evento):

| Peso | Eventos | Miembros típicos |
|--------|--------|-----------------|
| 1 (siempre) | 826 | `wam_daily`, `wam_registration_complete`, `wam_blocking_funnel` |
| 5 / 10 | 6 / 12 | `wam_message_send` (5), `wam_message_context_menu_actions` (10), `wam_ui_action_real_time` (10) |
| 20 | 135 | `wam_message_delete_actions`, `wam_message_high_retry_count`, todos los eventos en `DEFAULT_SAMPLING_RATE` (81) |
| 100 / 200 | 4 / 2 | `wam_login_stage_reliability` (100) |
| 1000 | 17 | `wam_message_stanza_receive`, `wam_call_stanza_receive`, `wam_status_stanza_receive`, `wam_iq_send`, `wam_push_latency`, `wam_db_perf` |
| 10000 | 4 | `wam_receipt_stanza_receive`, `wam_android_profilo_usage`, `wam_android_message_target_perf`, `wam_notification_highlight_result` |

El peso no es un feature switch: el servidor puede sobrescribirlo por evento (8.2). Un evento con peso constante de build no quedó agrupado. (Los grupos son el catálogo de 2.26.41.6; las comprobaciones puntuales de 2.27.2.2 coinciden: `wam_message_send` 5, `wam_ui_action_real_time` 10, `wam_call_stanza_receive` 1000, `wam_login` en `DEFAULT_SAMPLING_RATE`, `wam_sign_credential` peso 1; found. Tamaños de grupo no re-contados.)

---

## 3. Pipeline de logging en Java

### 3.1 Ruta de publicación

`CNW` = `CNI(event, null, false)`: resuelve el peso (8.1), ejecuta la lista blanca del canal 3 (`A01`), luego ejecuta el runnable `X.1Fc` en el ejecutor de WAM (`C06600Fj.A01`):

| Paso | Comportamiento | Nivel |
|------|-----------|------|
| Candado del runtime | `C06650Fo.A0K` (`CountDownLatch`) bloquea el ejecutor hasta que se inicializan los atributos comunes ("wamruntime/initializeCommonAttributes: runtime initialized") | found |
| Validación | `event.validate()` corre solo para los canales 0 y 1 (no para la clase de evento de validación `C40251kT`). Cada violación se convierte en un `wam_wam_validation_error_event` (id 5560) con el código del evento infractor, un valor de sesión aleatorio, y partes de regla unidas por `;` | found |
| Modos del logger (`A04`) | `3`: para códigos en un conjunto configurado escribe `traceIdInt` (aleatorio de 64 bits) en el evento por reflexión; `10`: para eventos que pasan `C06630Fm` (lote de migración Falco 1..16, no en una lista de exclusión) escribe `dedupKey` (aleatorio de 64 bits); `1` / `3`: adicionalmente publica un evento Falco (`_test$<name>` / `<name>_shadow`) | found |
| Despacho | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fieldsMap)` tras asegurar que la biblioteca está cargada | found |
| Disparador de subida de logs | la prop de cadena AB **31314** contiene `"code:N;code:M"`; si `Random.nextInt(N)==0` para el código publicado, se le pide al reportador de crashes y logs que suba logs del dispositivo con la etiqueta `wam-event/<nombre Falco>`. Esto sube logs, no el buffer WAM | found |

`dedup_key` y `trace_id_int` son campos del esquema del evento (presentes en `wam_login`, `wam_app_launch`, `wam_message_send`); son aleatorios por evento y no son identificadores de usuario (inferido del generador).

### 3.2 Reglas de validación

En `C0Fp` (`wam_daily`) el campo `ai_widget_installed` siempre se reporta como violación porque ningún miembro de Java lo respalda (regla `daily .nonnull`), y `default_after_read_enabled` cuando su miembro es null. Consecuencia (inferida): cada evento diario en el canal 0 también produce eventos de validación (id 5560). (2.27.2.2: `X/MpA.validate()` sigue construyendo la violación `.nonnull` de `ai_widget_installed` de forma incondicional y la de `default_after_read_enabled` cuando es null; found.)

### 3.3 Disparadores de flush y ciclo de vida

| Disparador | Llamada | Operación nativa | Nivel |
|---------|------|-----------|------|
| Manejador de conexión conectado | `C0A4.BvO` -> `CKt(0)` | `jvidispatchIIO(4, 0, ctx)` | found |
| Conectando / desconectado | `BvP`, `BvQ` -> `CKt(1)` | `jvidispatchIIO(4, 1, ctx)` | found |
| Procesamiento de mensajes offline completo (`XmppStateManager/offlineProcessComplete`, también limpia `C0A2.A07`) | `BvR` -> `CXW(false)` solo si la prop AB **9654** | `jvidispatchIO(10, ctx)` (flush de buffers activos) | found |
| Flush explícito | `Bba()` -> `CXW(true)`; `CXZ()` hace flush y espera hasta 2500 ms | `jvidispatchIO(10, ctx)` | found |
| Fin de llamada | `C24895Anr.A02` publica `WamCall`, luego `Bba()` si la llamada está marcada o la prop AB **16047** | flush | found |
| Re-registro / eliminación de cuenta | `C25100xS` ("RegistrationManager/reregister/rm-me") -> `CUj()` | `jvidispatchIO(12, ctx)` ("wamruntime/resetruntime") | found |

El argumento de estado 0/1 es el estado de conexión XMPP reflejado en los transportes nativos (cadena de log "wameta/transport/status - %d"). (2.27.2.2: el flush al completar el procesamiento offline sigue condicionado por la prop AB 9654, `X/0RI.C5L`; la espera de `CXZ` de 2500 ms sigue siendo `0x9c4` en `X/0RI`; found.) El significado de 0 = conectado se lee del mapeo de callback, no del código nativo (inferido). Estados de `C0A2.A04`: 1 conectando, 2 conectado, 3 desconectado, 4 detenido; `A07` es verdadero desde la conexión hasta que el procesamiento offline se completa, así que `A0N()` significa "conectado y aún drenando mensajes offline".

### 3.4 Superficie JNI

| Dirección | Firma | Propósito | Nivel |
|-----------|-------|---------|------|
| Java a nativo | `jvidispatchIOOOO(0, path, networkSession, ctx, config)` | inicializa el runtime (log "WAJContextInitWAMRuntime"), ver 4 | found |
| Java a nativo | `jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)` | registra evento | found |
| Java a nativo | `jvidispatchIIIOO(0, channel, attrId, String, ctx)` / `jvidispatchIIIO(4, channel, attrId, ctx)` / `jvidispatchIIIIO(1, channel, attrId, bool, ctx)` / `jvidispatchIIIDO` / variantes int, long | fija atributo común (null, string, boolean, double, integer) | found |
| Java a nativo | `jvidispatchIIO(4, state, ctx)` / `jvidispatchIO(10, ctx)` / `jvidispatchIO(12, ctx)` | estado de conexión / flush / reset | found |
| Java a nativo | `jvidispatchIOOOO(4, ctx, signedCredential, acsPublicKey, configId)` | resultado del IQ de credencial (todo null en caso de fallo) | found |
| Nativo a Java | `jnidispatchIO(6, byte[])` | envía un buffer regular como IQ `w:stats`, retorna 1 en `result` | found |
| Nativo a Java | `jnidispatchIO(7, byte[32])` | envía la solicitud de credencial `privatestats` | found |

2.27.2.2: `JniBridge` sigue llevando las cadenas `privatestats` / `sign_credential` y `WamJniBridge/upload postponed` / `FieldStatsXmppImpl/error sending fieldstats IQ`; los números de slot de arriba no se re-leyeron ahí (la lectura de 2.26.41.6 se mantiene).

---

## 4. Inicialización del runtime

`RunnableC29323CoA` caso 33 (2.27.2.2: `X/Of3`) construye un mapa de configuración y llama a la inicialización nativa una vez. La ruta es `<filesDir>/wam`.

| Clave de config | Prop AB | Tipo | Significado probable | Nivel |
|------------|---------|------|----------------|------|
| `platform_code` | – | int `2` | id de plataforma Android | found |
| `beacon_probability` | **6977** | int | probabilidad para el estado de "beaconing" nativo por evento (`WAMBeacon`) | found; significado inferido |
| `storage_size` | **9822** (x 1024) | long | tope de almacenamiento de buffers (KiB a bytes); nativo registra "no-enough-storage" y descarta eventos | found; unidad inferida |
| `buffer_timeout` | **12399** | int | temporizador de rotación de buffers | found; significado inferido |
| `throttling_percentage` / `throttling_exempt` | **9457** / **9456** | int / string | throttling de subida y lista de exentos | found; significado inferido, formato desconocido |
| `enable_extra_logging` | **14310** | bool | logging nativo detallado | found (2.26.41.6); **cambiado en 2.27.2.2: la clave ya no se fija** (cadena ausente de toda clase smali y de `libwhatsapp.so`; found, solo ausencia) |
| `enable_ps_upload_v2` | **15205** | bool (solo cuando está activo) | "beginning upload v2 logic" nativo en el transporte privado | found |
| `enable_aggregation` / `aggregation_config` | **11981** / **11982** | bool (solo cuando está activo) / string | activa `WAGAggregation` con sus reglas | found; formato desconocido (2.26.41.6); **cambiado en 2.27.2.2: ninguna de las dos claves se fija ya desde Java** (sin hit de cadena en smali, pero `libwhatsapp.so` aún contiene ambas cadenas de clave y `WAGAggregation`, así que nativo sigue buscando las claves y ahora no recibe valor de Java; el default nativo resultante es desconocido) |

2.27.2.2 (`X/Of3`, found): el mapa ahora contiene `platform_code`, `beacon_probability` (6977), `storage_size` (9822 x 1024), `buffer_timeout` (12399), `throttling_percentage` (9457), `throttling_exempt` (9456) y, solo cuando 15205 está activa, `enable_ps_upload_v2`; claves, props y la ruta `<filesDir>/wam` por lo demás sin cambios. 12637 sigue condicionando el atributo 15 en `X/OhJ`.

La misma llamada recibe un objeto `networkSession` creado por `C25810yb`; su uso por los wrappers nativos de HTTP es inferido. Los valores por defecto de las props AB son entregados por el servidor y no se resolvieron.

---

## 5. Atributos comunes (globales)

Los atributos globales se escriben mediante `RunnableC29340CoR` caso 0 a través de `C06590Fi.CYl(value, attrId, channel)` con canales 0..3. Un helper fija los cuatro canales a la vez; otros fijan solo 0 y 1. Los canales privados (2, 3) por tanto obtienen un conjunto reducido.

| Id de attr | Origen del valor | Canales | Nivel |
|---------|--------------|----------|------|
| 3 / 5 | MNC / MCC parseados de `TelephonyManager.getNetworkOperator()` (5 o 6 dígitos, solo GSM) | 0 1 2 3 | found |
| 11 / 1659 / 1657 | código de plataforma `2` / código de plataforma `2` / constante `3` | 0 1 2 3 | found |
| 13 / 15 / 17 / 21 | `Build.MODEL-Build.MANUFACTURER` / `Build.VERSION.RELEASE` (omitido con la prop AB **12637**) / versión de app `2.26.41.6` (`2.27.2.2` en ese build, `X/OhJ`) / `true` (flag beta inferido; hard-coded en este APK beta; sigue `true` en 2.27.2.2) | 0 1 2 3 | found |
| 287 / 289 / 495 | `Build.MANUFACTURER` / `Build.MODEL` / una cadena de dispositivo (no resuelta) | 0 1 | found |
| 655 / 689 / 2617 | métricas de memoria y clase de dispositivo (`C38271gj`, `IJJ.A02/1048576`, `C38261gi`) | 0 1 2 3 | found; nombres inferidos |
| 4473 | clave de config AB (`ab_key` de la última respuesta `<props>`, re-fijada en cada actualización AB) | 0 1 | found |
| 5029 | ids de exposición a experimentos AB unidos por comas (`BxP`); con la prop AB **31830** un mapa combinado de `ab-props` y `ab-private-abprop` | 0 1; también presente en un buffer privado (canal 2) | found |
| 6251 / 10255 | verificación de firma de la app / flag de instalador Play | 6251: 0 1 2 3; 10255: 0 1 | found, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| 12017, 12027, 14507, 15265, 15611, 23, 707, 7335, 13293, 23043 | valores de estado de app variados (12027 booleano del objeto de estado de cuenta, 707 `primary_platform_name` solo cuando 12027 es verdadero, 13293 = prop AB **3664**, 15611 constante WASafe (ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)), 7335 `true` una vez que corrieron los hooks de init) | mayormente 0 1; 13293 los cuatro | found; significados inferidos o desconocidos |
| 47 | hora de commit, int32 segundos, agregado nativamente | todos | found (archivo de buffer) |
| 6005 | valor del id de private-stats (cadena UUID o `none`), agregado nativamente | buffers privados | found (archivo de buffer) |
| 2795, 105 / 6833 | agregado nativamente, solo buffers regulares / valor de `C21730rv`, solo canales 2 y 3 | 0 / 2 3 | found; significados desconocidos |

(2.27.2.2: los atributos 3, 5, 11, 13, 15, 17, 21, 12027, 707 se re-leyeron en `X/OhJ`; el resto de la tabla no se re-leyó.) Ningún número de teléfono, JID o id de cuenta figura entre los atributos comunes escritos por Java. El transporte regular está ligado a la cuenta por la conexión autenticada sobre la que se envía (inferido, ver 9).

---

## 6. Almacenamiento nativo

Las cadenas de `libwhatsapp.so` (`WAMBufferStoreImpl`, `WAMPSIDProfileStoreImpl`, `WAMPrivateCredentialStoreImpl`, `WAMMetadataStoreImpl`) y los archivos de un directorio de datos instalado de 2.26.41.6 coinciden.

### 6.1 Directorio `files/wam/`

| Archivo | Contenido | Nivel |
|------|---------|------|
| `wamt-a-<channel>-0-<seq>` | buffer activo, 65.559 bytes (preasignado, rellenado con ceros); una cadena nativa `wamt-o` sugiere buffers rotados (inferido) | found |
| `wam-metadata` | contenedor `MTD` v4 con contadores por canal; la siguiente secuencia almacenada para el canal 0 es igual a la secuencia de archivo más alta más uno | found; formato inferido |
| `WAMMetadataPSIDProfile-<n>-<keyHash>` | un perfil de private-stats por hash de clave (se observaron 8 archivos) | found |
| `WAMMetadataPrivateCredential-<n>` | credencial almacenada para el transporte privado (`signed_credential`, clave, id de config; v2, ~120 bytes) | found; formato inferido |

El tercer número en el nombre del archivo es un id de stream (log "wameta/buffer/rotated stream id: %d, channel: %d, buffer sequenceNumber: %d"; siempre `0` en la muestra), el último es la secuencia del buffer.

### 6.2 Formato del archivo de buffer

```
off  0   "WMT" 03                      container magic, version 3
off  4   u32 LE  used length           = (end of used data) - 31   (checked in 2 files)
off  8   u32 LE  ?                     counter, meaning unknown
off 12   u32 LE  event count           equals the number of event markers decoded
off 16   u32 LE  ?                     close to the used length (+4, +6, +31 in samples)
off 20   u32     ?                     check value (inferred), algorithm unknown
off 24   "WAM" 05                      WAM header: magic + protocol version 5
off 28   u8  0                         flag byte (0 in all samples)
off 29   u16 LE  buffer sequence       equals the number in the file name
off 31   u8  channel                   0 regular, 2 private in samples
off 32   TLV entries                   globals first, then events
```

Found para cada byte listado con un valor; los campos marcados "?" son desconocidos.

### 6.3 Perfil de private-stats

`WAMMetadataPSIDProfile-<n>-<keyHash>` (78 a 90 bytes), formato leído de los ocho archivos:

```
u8 version(2) │ i32 LE keyHash │ i32 LE rotationDays │ u8 ? │ float64 LE (timestamp, inferred) │ u32 ? (1) │
u32 keyLen │ u32 uuidLen(36) │ key string (e.g. "id_ttl_daily") │ UUID string
```

Días de rotación leídos de los archivos: -1 (`default_ps_id`, `id_pre_metrics`), 1, 7, 30, 30, 30, 90 (ver 2.3). Las cadenas nativas nombran las operaciones `WAMPSIDProfileRotatePSID`, "psid delegated rotation was not persisted" y verificaciones de corrupción (`invalid rotationInDays`). El UUID es lo que va al global 6005 de los buffers privados. Si la rotación está dirigida por hora local o por el servidor es desconocido.

---

## 7. Formato de cable WAM

Confirmado en buffers reales: un decodificador escrito a partir del esquema de etiquetas de abajo parseó globales y eventos de dos buffers (regular y privado) sin sobras.

### 7.1 Codificación de entrada

Cada entrada es `[tag][id de campo][payload]`.

| Parte | Codificación | Nivel |
|------|------|------|
| Nibble bajo del tag | rol: `0` global, `1` marcador de evento, `2` campo; OR `0x04` último del grupo; OR `0x08` el id de campo es `u16 LE` en lugar de `u8` | found |
| Nibble alto del tag | tipo de valor: `0x00` null, `0x10` int 0, `0x20` int 1, `0x30` int8, `0x40` int16 LE, `0x50` int32 LE, `0x60` int64 LE, `0x70` float64 LE, `0x80` string (longitud u8), `0x90` string (longitud u16 LE), `0xA0` string (longitud u32 LE) | found para int 0/1, int8, int16, int32, string u8 y u16 (todos decodificados de buffers); el resto es inferido del esquema y del encoder de Baileys |
| Enteros, strings, orden de bytes | la forma entera más pequeña (0 y 1 viven en el tag); strings UTF-8; little-endian en todas partes (el codec de stanza es big-endian) | found |

### 7.2 Marcador de evento

Un marcador de evento es rol `1` con el id de evento como id de campo. Su valor es el peso de muestreo, almacenado positivo en los buffers: eventos con peso de esquema 20 (`wam_secure_file_usage`, `wam_whatsapp_quick_promotion_client_eligibility_waterfall`) llevan 20, eventos con peso 1 llevan 1 (found). Los campos siguen con rol `2` (el flag `0x04` de último campo no fue verificado). Un bloque global (rol `0`) se escribe cuando los atributos cambian, así que los globales se repiten entre eventos (la hora de commit 47 se reescribe muchas veces, found).

El payload del IQ tiene entre 4 y 126.976 bytes (9). Que sea igual al buffer desde el offset 24 (desde la cabecera `WAM` en adelante) no está mostrado por el código; es inferido del formato y de que Baileys envía la misma cabecera (15).

---

## 8. Muestreo y pesos por evento

### 8.1 Resolución (`C0Fg.A00`, simplificado; 2.27.2.2: `X/0Ek.A00`, misma forma)

```
override = prefs(code == 1094 ? "app_launch_event_sampling_weight" : "field-stats-events-sampling"[code], 0)
weight   = override != 0 ? override : schema.A00         // sampler becomes (|w|,|w|,|w|,|w|) for an override
keep     = random.nextInt(sampler.A00) == 0              // 1-in-N; null return = "(dropped)"
```

| Elemento | Valor | Nivel |
|------|-------|------|
| Overrides locales | archivo de prefs `field-stats-events-sampling` (clave = código de evento) y `app_launch_event_sampling_weight` (evento 1094); el peso 1 siempre se conserva | found |
| Guarda nativa | "wameta/logger event weight exceeds max, dropped"; el límite es nativo | found; valor desconocido |
| Muestreo por llamada | `WamCall`: el campo `logSampleRatio` (id 1120) del evento decide el peso, `new C036300x(i, i)` | found |

### 8.2 Entrega del servidor (respuesta de props AB)

`C28894Cgv.CFS` maneja el resultado de props AB (nodo `<props>`). Cada hijo `<prop>` es o bien una prop de config o bien una entrada de muestreo de evento:

```
<props ab_key hash refresh refresh_id delta_update>
  <prop config_code config_value config_expo_key/>    -> ab-props
  <prop event_code="854" sampling_weight="5"/>        -> field-stats-events-sampling
</props>
```

(2.27.2.2: las cadenas de pref `field-stats-events-sampling` y `app_launch_event_sampling_weight` y las cadenas de atributo `event_code` / `sampling_weight` siguen presentes, estas últimas en `X/1o7`, `X/OYK` y otras; el manejador de `<props>` no se re-resolvió a una sola clase; found como cadenas.)

Cuando `hash` no está vacío, las prefs de muestreo se limpian y se reescriben a partir de todos los pares `event_code`/`sampling_weight`; la entrada 1094 también escribe `app_launch_event_sampling_weight` (y la elimina cuando está ausente). Así que el servidor controla los pesos por evento, y los pesos se envían de vuelta con cada evento para que el servidor pueda escalar los conteos (inferido del campo que viaja con el evento; el uso del servidor es desconocido).

El servidor por tanto moldea WAM a través de props AB, pesos de muestreo y la credencial privada; nada se empuja en el IQ de subida mismo (el IQ solo recibe `result`).

---

## 9. Subida regular (`w:stats`)

Nativo llama a `JniBridge.jnidispatchIO(6, bytes)`. Java construye y envía:

```
<iq xmlns="w:stats" to="s.whatsapp.net" type="set" id="..">
  <add t="<unix seconds>">[binary: WAM buffer]</add>
</iq>
```

| Elemento | Valor | Nivel |
|------|-------|------|
| Transporte | el stream de chat autenticado normal (`C10140Tq`), igual que cualquier IQ | found |
| `t`, límites, timeout | `t` = segundos unix actuales (agregado solo dentro de 1.577.865.600..4.102.473.600); payload verificado contra 4..126.976 bytes; timeout de IQ 32.000 ms (espera sincrónica) | found |
| Éxito | atributo de respuesta `type == "result"` -> contabilidad `C0VI.A02(len, 32)`, retorna 1 | found |
| Fallo | otro tipo o interrupción -> log "FieldStatsXmppImpl/error sending fieldstats IQ", retorna 0 (nativo decide los reintentos; existe "_WAMTransportManagerUploadFailedPermanently") | found |
| Postergado durante una llamada | retorna 0 con log "WamJniBridge/upload postponed" si hay una llamada activa, a menos que la prop AB **15507** esté activa, o la llamada sea de grupo y la prop AB **468** esté activa | found (flujo del decompilador, se asume por defecto falso el flag de grupo) |
| Postergado durante el procesamiento offline | retorna 0 si `C0A2.A0N()` (conectado y mensajes offline aún no drenados) y la prop AB **9654** está activa; con 9654 inactiva el IQ se envía | found |
| Vínculo de cuenta / compresión | sin id de cuenta en el payload, el servidor ve la sesión autenticada; sin compresión en la ruta Java | inferred / found |

(2.27.2.2: `JniBridge` sigue probando las props AB 9654, 15507 y 468 en la ruta de postergación; found.) La misma prop 9654 activa el flush en `offlineProcessComplete` (3.3). En conjunto: con 9654 activa, las subidas esperan hasta que la cola de mensajes offline se drena y un flush corre en ese momento (inferido de los dos puntos de llamada; el timing de reintento tras un intento postergado es nativo y desconocido).

---

## 10. Subida privada

Los canales privados (2 y 3) no se envían como `w:stats`. El `WAMTransportPrivate` nativo sube sobre un transporte HTTP separado (`WCIHTTPImpl`) con una credencial anónima. Todo lo siguiente proviene de cadenas de log nativas y del manejador de credenciales en Java.

### 10.1 Solicitud de credencial

```
<iq xmlns="privatestats" to="s.whatsapp.net" type="get" id="..">
  <sign_credential version="1">
    <blinded_credential>[32 bytes]</blinded_credential>
  </sign_credential>
</iq>
```

| Parte | Detalle | Nivel |
|------|--------|------|
| Emisor | `JniBridge.jnidispatchIO(7, byte[32])`; el código de error en el rastreador de IQ es 239, timeout 32.000 ms | found |
| Respuesta (`KRL.CFS`) | `<sign_credential t=..><signed_credential/><acs_public_key/><config_id/></sign_credential>`; los tres arreglos de bytes se pasan a nativo con `jvidispatchIOOOO(4, ctx, ...)`; en caso de error o sin respuesta, nativo recibe nulls | found |
| Telemetría | evento 2242 `wam_sign_credential` (canal regular) con estado 3 = fallo, 1 = éxito, y tiempo transcurrido | found |
| Verificación y almacenamiento | cadenas nativas "Invalid signature received from server", "fails validation" (el cliente valida la firma); almacenado en `WAMMetadataPrivateCredential-<n>`, renovado en 401 ("send failed, renew credentials") | found |
| Esquema | solicitud cegada (blinded), respuesta firmada, clave pública ACS: una credencial anónima, de modo que la credencial no vincula las subidas privadas a la cuenta | inferred |

Un emisor genérico separado `C1N8` usa el mismo namespace con `<sign_credential version="2">` y `project_name` para otros proyectos ACS (prefs `acs_token_*`); no es la ruta de WAM.

### 10.2 Subida

| Elemento | Detalle | Nivel |
|------|--------|------|
| Endpoints | logs nativos "url/received", "fetch_endpoints/custom_endpoints - got endpoints: %d", "invalid_ps_endpoint, ignoring"; sin literal de URL en Java o en `libwhatsapp.so` | found; origen de la lista desconocido |
| Manejo de fallos y temporizador | "try next endpoint", "have next credentials", "401, no more endpoints"; el temporizador de transporte ("timer/started - interval: %.1f seconds") se inicia en "connection_ready", se detiene en "connection_unavailable" | found; intervalo desconocido |
| Privado en tiempo real | buffers por evento: "create_buffer/realtime/buffer-created ... event id", "sendsingleeventimpl/realtime" | found |
| Cabeceras, formato del cuerpo, compresión | no visible | unknown |

El logger Falco `C40099Hdc` con modo 9 descarta eventos con canal 2 o 3 o un psId de su propia ruta y los cuenta como `wa:dropped_private_stats` (found), así que los eventos privados no se duplican en ese logger (inferido).

---

## 11. `wam_daily` y eventos periódicos

Id de evento 1158, nombre Falco `wam_daily`, canal 0, peso 1, 218 campos numéricos / 205 con nombre. Para los campos de root, emulador, ROM personalizada y cliente modificado, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md); aquí solo se registra el fontanería (plumbing).

### 11.1 Programación (found; re-lectura 2.27.2.2: clase de alarma `X/Mkp`, prop de jitter 5529, acciones `DAILY_CRON` / `DAILY_CATCHUP_CRON` y pref `last_daily_cron` sin cambios)

| Pieza | Detalle |
|-------|--------|
| Alarma | `BEL.A01`: próxima medianoche local + jitter aleatorio `nextInt(prop AB 5529)` (unidad convertida por `C20D.A02`), acción `com.whatsapp.action.DAILY_CRON` |
| Recuperación (catch-up) | acción `com.whatsapp.action.DAILY_CATCHUP_CRON`, reintentada cada 15 minutos mientras "last_daily_cron" no sea de hoy |
| Guarda | se omite con "too frequent" si el cron ya corrió hoy (pref `last_daily_cron`); omite todos los crons mientras una transferencia de chat está en curso; los crons que necesitan el almacén de mensajes se omiten cuando este no está listo |
| Ejecutor | itera un conjunto DI de crons `InterfaceC29983D2n` (`Bo5`); `C28643Ccj` (etiqueta `WamDailyEventDailyCron`) corre solo cuando `anonymousClass091.BS3()` (estado de cuenta, significado no resuelto) |

### 11.2 Población

`C28643Ccj.Bo5` crea `new C0Fp()`, llama a `C4k(C0Fp)` en cada poblador de un conjunto DI (28 archivos definen un poblador `C4k(C0Fp)` en 2.26.41.6; **cambiado en 2.27.2.2: 32 clases implementan la interfaz de poblador `X/P46` (`CGD(MpA)`), found**; `X/OWS` llama a `CGD` en cada una, luego publica el evento, y también emite `wam_daily_permission` con las props AB 25576 / 34207 como antes), luego `CNW(c0Fp)` con el peso de esquema por defecto. El poblador de flags de dispositivo es solo smali en este build (`smali_classes7/X/Cdt.smali`; el decompilador falla en él) y lee y escribe la pref `last_daily_event` (2.27.2.2: la pref se lee en el poblador `X/OXo`, que también fija root / custom-ROM / Plus en el evento) (ms de reloj de pared), asignando `time_delta_since_last_event`. La rama decompilada solo cambia el delta de 0 a 1, así que no se hace ninguna afirmación de unidad o cadencia para ese campo. `last_daily_event` no es el programador (la alarma en 11.1 lo es).

El mismo cron emite un evento solo-Falco `wam_daily_permission` (muestreado): estado de permiso de contactos, permiso de galería, concesiones de cámara / grabación de audio / ubicación gruesa y fina, configuración de notificación del SO, tamaños de la libreta de direcciones, conteos de hilos opcionales (prop AB **25576**) y `profile_photo_is_set` (prop AB **34207**), `os_version` (found).

### 11.3 Otros eventos periódicos

Otros eventos de inicio de app y periódicos: 1094 `wam_app_launch` (peso sobreescribible por `app_launch_event_sampling_weight`), 3300 `wam_ps_app_launch` (privado, `id_pre_metrics`), 3178 `wam_clock_skew_difference_t` (privado, `id_ttl_90_days`), la familia `*_daily` (5798 `wam_reaction_daily`, 3680 `wam_polls_daily_stats`; disparadores inferidos).

### 11.4 Actualización de conteo de campos y bloque `sg_*` de migración de keystore (nuevo en 2.26.45.10 / re-confirmado en 2.26.47.6, actualizado a 2.27.2.2, found/unknown)

El conteo de campos 218/205 de la §11 corresponde a la clase `C0BR` tal como estaba en 2.26.35.8. Dos re-extracciones posteriores de la misma clase de evento (id 1158, Falco `wam_daily`, muestreo `(1,1,1,false)`, canal 0, psId -1 — todo sin cambios) hicieron crecer el esquema sustancialmente:

| Versión del APK | Clase | Campos de cable (`getFieldsMap()`) | Campos Falco (`getFieldsMapForFalco()`) | Nuevos ids de cable vs. anterior | Removidos |
| --- | --- | --- | --- | --- | --- |
| 2.26.35.8 | `C0BR` | 218 | 205 | – | – |
| 2.26.45.10 | `LX/0S6;` | 318 | 295 | 100 (264-265, 267-364) | 0 |
| 2.26.47.6 | `LX/0Tk;` (`C06770Tk.java`, superclase `C0EN`) | 319 | 296 | 1 (365) | 0 |
| 2.26.48.10 / 2.26.49.6 | `X/YIT` (superclase `C0EX`) | no re-derivado (jadx envuelve la mayoría de los puts de cable en helpers) | 308 en 48.10; 307 puts literales en 49.6 (método distinto, no comparable) | 48.10: 9 (370-378); 49.6: 379 (cable null, inferido) | 0 |
| 2.27.2.2 | `X/MpA` (`smali_classes12`, superclase `X/0Ef`) | no totalizado; literales de cable 264, 265, 267-365, 370-380 (112 ids en 264-380) | 308 claves string en `getFieldsMapForFalco()` | 1 (380, cable null, sin nombre Falco) | 0 |

(found para 2.27.2.2: escaneo smali de `X/MpA`, 308 claves `const-string` en `getFieldsMapForFalco()`, literales de id de cable hasta 380; la fila 48.10 / 49.6 se toma de las notas `wam-daily` del research archive, no se re-midió. Filas anteriores: found — diffs directos de conjuntos de ids entre cada par de `research/<version>/field-catalog.json`, y en 2.26.47.6 un grep `linkedHashMap.put(` sobre el árbol jadx completo: 319 puts de cable, 296 puts Falco)

**Nuevos ids claramente resueltos:**

| wam_id | Nombre Falco | Campo Java | Tipo | Visto por primera vez en |
| ---: | --- | --- | --- | --- |
| **264** | `in_network_unique_lid_contacts_size` | – | Long | 2.26.45.10 |
| **265** | `magic_cue_whatsapp_enabled` | – | Boolean | 2.26.45.10 |
| **365** | `is_cover_photo_set` | `A0Q` | Boolean | 2.26.47.6 |
| **173** | `show_meta_ai_button_setting` | `A0h` | – | inactivo desde 2.26.45.10 (ver abajo; sigue huérfano en 2.27.2.2: el id 173 es un put de cable null, el nombre Falco un put null) |
| **378** | `proximity_score_backfill_state` | `A11` | Integer | 2.26.48.10 (put Falco condicional, solo cuando no es null / no es 0 / no es -1; vínculo re-verificado en 2.27.2.2 como `0x17a` -> `A11`) |
| **380** | – | – | – | 2.27.2.2: put de cable null vía helper, sin contraparte Falco (found); significado desconocido. 370-377 son puts de cable null (48.10) y 379 también (inferido en 49.6, re-leído en 2.27.2.2) |

**ids 267/268 — par de cable muerto separado, no parte del bloque `sg_*` (found).** Dos de los 100 nuevos ids de 2.26.45.10 caen entre el par "claramente resuelto" (264-265) y el bloque `sg_*` (269-364) y no pertenecen a ninguno de los dos: los `wam_id` 267 y 268 son solo de cable (`falco_name: null`, sin campo Java) y la propia herramienta de catálogo del research archive los agrupa en una tanda ambigua separada de 4 ids/2 nombres junto con los ids preexistentes y antes no documentados **207** y **208** — nombres Falco candidatos `webc_contacts_table_size` y `webc_filtered_contacts_size` (2 nombres para 4 ids, la misma forma de ambigüedad irreducible que la brecha de 97-vs-92 del bloque `sg_*`, pero un grupo distinto sin clave compartida con el subsistema de migración de keystore). Reconciliando la cifra de "100 nuevos ids" de la tabla: 264-265 (2, resueltos) + 267-268 (2, este par de cable muerto) + 269-364 (96, el bloque `sg_*` abajo) = 100.

**Bloque `sg_*` de migración de keystore (ids 269-364, found):** los 96 nuevos ids de cable restantes en 2.26.45.10 son un bloque de telemetría con prefijo `sg_*` para un subsistema de migración de credenciales seguras/Android Keystore: contadores de presencia/estado de migración para credenciales `auth_token`/`package_key`/`request_token`/`sciek` (`sg_<credential>_present_count`, `_migrated_secure_only_count`, `_migrated_with_backup_count`, `_migration_unknown_count`, `_unknown_presence_count`, `_durability_uncertain_count`, `_prepared_unverified_count`, `_legacy_count`), contadores de fallo de operación de keystore por intervalo, contadores de despacho de migración diferida, y medidores de inventario/salud de snapshot `sg_credential_*` (p. ej. `sg_credential_days_since_progress`, `sg_credential_interval_duration_ms`). Los 96 ids y los 91 nombres Falco `sg_*` existen individualmente en el código fuente (found; el "91" es el conteo de 2.26.45.10 / 47.6 — en 2.27.2.2 un escaneo simple de `getFieldsMapForFalco()` en `X/MpA` da 96 claves `sg_*` distintas, las mismas 96 que el conteo de 48.10, así que la brecha de 5 nombres de abajo no se reproduce con ese método; found); el bloque es idéntico byte a byte entre 2.26.45.10 y 2.26.47.6, es decir, sin cambios en ese intervalo (found). En 2.27.2.2 los ids de cable 269-364 siguen todos presentes (found).

**Caso aparte del id 173 / `show_meta_ai_button_setting` (found, por identidad entre versiones):** en 2.26.35.8 esto era un par limpio (`wam_id 173` <-> campo Java `A0h`). Desde 2.26.45.10 en adelante, `A0h` se reasigna al wam_id 172 (`secret_code_active`), dejando tanto el id 173 como el nombre `show_meta_ai_button_setting` sin poblar (inactivo, no removido) en la misma región fuente que el nuevo bloque `sg_*` — restaurado como un par confirmado por identidad entre versiones en lugar de por alguna referencia dentro de la clase.

**Sin resolver: emparejamiento de 97-vs-92 ids/nombres dentro del bloque `sg_*`.** Tras eliminar el caso aparte del id 173, la tanda ancla es de **96 nuevos ids de cable secuenciales (269-364, orden de declaración/asignación) vs. 91 nuevos nombres Falco `sg_*` (orden alfabético estricto)** — una brecha de 5, re-derivada de forma independiente en 2.26.47.6 a partir de una decompilación jadx limpia de proyecto completo (descartando el método de reensamblaje de clase única de 2.26.45.10 como causa). Los dos ordenamientos no comparten ninguna clave común dentro de `LX/0Tk;` o su superclase `C0EN` (leída por completo en 2.26.47.6: solo `code`/`samplingRate`/`bufferChannel`/`psId` y cuatro métodos abstractos map/serialize, sin tabla de búsqueda de id de campo) — el emparejamiento posicional no es metodológicamente sólido aquí. Esto coincide con un patrón de id de cable muerto preexistente ya en esta clase (los ids 49, 64, y una tanda de 14 ids son cada uno solo de cable sin contraparte Falco), así que la lectura más plausible es que 5 de los 96 ids del rango `sg_*` son solo de cable — **pero cuáles 5 es desconocido**, no recuperable de esta clase o su superclase por sí solas. Resolverlo requiere o bien una decompilación más amplia de cualquier clase (si existe) que posea metadatos de id de campo en algún otro lugar de la app, o un payload de cable `WamDaily` capturado en vivo correlacionado con su propio payload Falco para la misma instancia de evento — ambos fuera del alcance de este pase estático de un solo evento. (2.27.2.2: sigue sin resolver; `X/MpA` no tiene tabla id/nombre y la superclase `X/0Ef` lleva solo los cuatro campos de metadatos y métodos map abstractos. Qué id de cable lleva qué nombre `sg_*` sigue siendo desconocido, y con 96 claves `sg_*` contra 96 ids de cable la conjetura de solo-cable de arriba tampoco la respalda el conteo (inferido); desconocido.)

Vínculos de 2.27.2.2 re-leídos (found): 60 / 61 / 38 -> `A0V` / `A0W` / `A0X` (`is_rooted`, `is_using_custom_rom`, `is_whatsapp_plus_user`), 264 -> `A1b`, 265 -> `A0a`, 365 -> `A0Q`, 172 -> `A0i`, 378 -> `A11`; detector de root `X/00P.A0H`, detector de custom-ROM `X/00P.A0D`, poblador `X/OXo`. Muestreo `(1,1,1,false)`, canal 0, psId -1 sin cambios. El orden de las reglas de los detectores no se re-diffeó.

Evidencia: `/home/baron/Dokumente/GitHub/Whatsapp/Protocols/wam-daily/info.md`, `research/2.26.35.8/{analysis.md,field-catalog.json}`, `research/2.26.45.10/{notes.md,field-catalog.json}`, `research/2.26.47.6/{notes.md,field-catalog.json}`.

---

## 12. Manejo de privacidad

| Aspecto | Hallazgo | Nivel |
|--------|---------|------|
| Ids estables en lotes | ningún JID ni número de teléfono en los atributos comunes escritos por Java; `dedup_key` y `trace_id_int` son aleatorios por evento; el canal regular está autenticado por el stream sobre el que viaja | found / inferred |
| Ids de private-stats | UUID por clave en `WAMMetadataPSIDProfile-*`, global 6005 en buffers privados; rotación de 1, 7, 30, 90 días o nunca | found |
| Credencial anónima | token cegado firmado por el servidor para subidas privadas (10.1) | found; no-vinculabilidad inferida |
| Ids hasheados y planos | existen campos de id hasheado (`hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids`, `message_key_hash`, `invited_user_hash`; función de hash no rastreada); también existen strings tipo JID (`reported_jid`, `e2e_sender_jid`; no se rastreó si se hashean antes de registrarse) | found (nombres), unknown |
| Reset | la eliminación de cuenta y el re-registro llaman al reset nativo (`jvidispatchIO(12)`); un reset de los perfiles PSID por esto no está mostrado | found / unknown |
| Opción de exclusión del usuario | no se encontró ninguna opción, cadena o flag que deshabilite WAM; la única cadena parecida a consentimiento en los recursos concierne a diagnósticos de soporte. Podría existir una opción en rutas de código no buscadas | unknown |
| Control del servidor | pesos por evento (8.2), props AB (13), config de `throttling_*` y `beacon_probability` (4); los algoritmos son nativos | found; unknown |

---

## 13. Feature flags (props AB leídas en las rutas de código anteriores)

| Prop | Tipo | Controla |
|------|------|----------|
| **9654** | bool | flush al completarse el procesamiento offline (3.3); subida postergada mientras se drenan los mensajes offline (9) |
| **15507** / **468** / **16047** | bool | subida no postergada durante una llamada / durante una llamada de grupo / flush tras eventos de llamada |
| **6977**, **9822**, **12399**, **9457**, **9456**, **14310**, **15205**, **11981**, **11982** | mixto | claves de config de inicialización del runtime (sección 4); en 2.27.2.2 solo 6977, 9822, 12399, 9457, 9456 y 15205 siguen siendo leídas por el código de init (`X/Of3`); 14310, 11981 y 11982 ya no alimentan ninguna clave de config (found) |
| **31314** | string | `"code:N;..."` tasa de disparo de subida de logs por código de evento |
| **5529** | int | jitter del cron diario |
| **12637** | bool | omite versión de SO, fabricante y atributos de compañía (15, 287, 21, 12027, 707) |
| **31830** / **25576** / **34207** | bool | lista AB privada combinada en el atributo 5029 / campos opcionales de `wam_daily_permission` |
| **34494..34507, 35169, 35170** | – | arreglo en `AbstractC38513Goh.A01` (16 ids, mismo conteo que los lotes de migración Falco 1..16); uso inferido |

Re-verificación 2.27.2.2 (found como constantes en las clases nombradas): 9654 (`X/0RI`, `JniBridge`), 15507 y 468 (`JniBridge`), 5529 (`X/Mkp`), 12637 (`X/OhJ`), 31830 (`X/MKh`), 25576 y 34207 (`X/OWS`), 16047 y 31314 son props AB registradas (`X/09c` contiene 31314); sus sitios de lectura (flush al fin de llamada, disparador de subida de logs) no se re-localizaron, y el arreglo de 16 ids `34494..35170` no se re-verificó. Todos los valores son asignados por el servidor; los valores por defecto no se resolvieron.

---

## 14. Familias de eventos notables

Los nombres son nombres Falco; los ids y canales provienen de las clases de evento. Las listas de campos son los campos con nombre de `getFieldsMapForFalco()`. (2.27.2.2: ids, canal y peso re-leídos en los constructores para 854, 460, 2242, 5504, 2098, 2582 (todos sin cambios); las listas de campos de abajo son la lectura de 2.26.41.6 y no se re-extrajeron.)

### 14.1 Mensajes

| Evento | id | Canal / peso | Campos notables |
|-------|----|-------------|----------------|
| `wam_message_send` | 854 | 0 / 5 | 89 campos: `message_send_result`, `message_send_t`, `message_type_str`, `e2e_ciphertext_type`, `e2e_ciphertext_version`, `is_pq`, `is_lid`, `retry_count`, `resend_count`, `message_is_forward`, `message_is_fanout`, `message_distribution_type`, `participant_count`, `device_count`, `message_key_hash`, `is_view_once`, campos de efimeridad, edición/revocación, bot y private-AI |
| `wam_message_receive` | 450 | 0 / 20 | 58 campos: `message_receive_t0..t2`, `message_queue_time`, `message_is_offline`, `offline_count`, `stanza_process_count`, `padding_bytes_size`, `message_addressing_mode`, `server_addressing_mode`, `session_scope`, campos de sticker y tarjeta de contacto |
| `wam_e2e_message_send` / `_recv` | 476 / 478 | 0 / 20 | `e2e_successful`, `e2e_failure_reason`, `e2e_destination`, `group_encryption_state`, `enc_retry_count`, `pq_receive_gate_state` |
| `wam_e2e_message_decrypt_fail_sender` | 3524 | privado (ps `none`) | `e2e_sender_jid`, `e2e_failure_reason`, `retry_count` |

### 14.2 Llamadas

`WamCall` (id 462, canal 0) se crea a partir de estadísticas nativas (`ConvertFieldStats`, "can not construct com/whatsapp/fieldstats/events/WamCall") y tiene aproximadamente 1.700 campos con nombre (1.716 sitios `put` en el mapa Falco). `WamJoinableCall` es id 2572. El muestreo es `logSampleRatio` (campo 1120), y el evento se vacía (flush) al fin de la llamada (3.3). Otros eventos de llamada: 2582 `wam_call_stanza_receive` (peso 1000), 3452 `wam_call_critical_events`, 4568 `wam_call_user_journey`. La señalización de llamadas en sí está en [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md).

### 14.3 Login y registro

| Evento | id | Campos |
|-------|----|--------|
| `wam_login` | 460 | `login_result`, `login_t`, `connection_origin`, `connection_t`, `login_dns_resolver`, `login_ip_source`, `login_port`, `login_resolved_pop`, `login_socket_provider`, `noise_protocol_version`, `retry_count`, `server_error_code`, `passive`, `long_connect`, `network_is_vpn`, `android_keystore_state`, `pending_acks_count`, `unprocessed_message_count` (30 slots); ver [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| `wam_reg_init` / `wam_registration_complete` | 2046 / 1342 | tiempos de inicialización (`contacts_sync_t`, `groups_init_t`, `total_t`); 30 campos incl. `registration_t`, `addressbook_size`, `contacts_permission_authorization_status`, `device_identifier`, `google_account_list_hashed_reg`, `invited_user_hash`, `is_new_jid`, campos de foto de perfil y permisos |
| `wam_account_encryption_attestation` | 8164 | el nombre sugiere resultado de atestación (inferido); ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |

### 14.4 Spam, reporte, bloqueo

Los flujos están en [WA_REPORTING.md](WA_REPORTING.md) y [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) (`wam_wfacp_ban_action`, id 5028); lado WAM:

| Evento | id | Canal | Campos |
|-------|----|-------|--------|
| `wam_spam_report_perf` | 6310 | 0 | `report_spam_flow`, `report_status`, `report_attempt_count`, `report_duration_ms`, `report_error_code` |
| `wam_report_conversation_context` | 4608 | 0 | `reported_jid`, `spam_flow`, `estimated_num_messages_sent/received`, `is_chat_maybe_suspicious`, `is_in_addressbook`, `first_entry_point`, `num_call_msgs_to_report` |
| `wam_blocking_funnel` / `wam_reporting_funnel` | 4920 / 4924 | 0 | `block_flow_action`, `hashed_blocked_conversation_jids`, `hashed_reported_conversation_jids` |
| `wam_reporting_token_validation_failure` | 5466 | 0 | `reporting_token_validation_failure_reason`, `reporting_token_version`, `is_part_of_group_history` |
| `wam_reporting_token_validation_failure_sender`, `wam_reporting_token_additional_client_validation` | 6094, 6702 | 2 (`default_ps_id`) | variantes del lado remitente |
| `wam_message_template_blocks` | 3002 | 2 (`default_ps_id`) | razones de bloqueo de plantilla de negocio |

### 14.5 Experimentos

`wam_wefr_client_exposure` (id 5504, realtime) registra exposición con `exposure_key`, `device_exp_id`, `user_lid`, `guest_id`, `is_canonical_ent_present`, `sent_with_daily`. Lleva un campo LID de usuario (found; uso del servidor desconocido). `wam_ui_action_real_time` (2098, peso 10) lleva solo `chatd_internet_connectivity` y `dedup_key`.

---

## 15. Baileys (`baron-baileys-v2`, comparado contra su código fuente)

Baileys envía buffers WAM con el mismo IQ que el cliente de Android.

| Aspecto | Baileys (`src/Socket/socket.js`, `src/WAM/encode.js`) | Android 2.26.41.6 | Nivel |
|--------|--------------------------------------------------------|-------------------|------|
| Stanza de subida | `<iq to=s.whatsapp.net xmlns="w:stats" type="set"><add t=…>buffer</add></iq>` | igual | found en ambos |
| Cabecera | `"WAM"`, byte de versión 5, byte 4 = `1`, secuencia `u16 BE` en el offset 5, canal `0` en el offset 7 | `"WAM"`, versión 5, byte 4 = `0`, secuencia `u16 LE` en el offset 29, canal en el offset 31 (en el archivo con un contenedor `WMT` por delante) | found en ambos |
| Codificación de valores | `0/1` en el tag, int8, int16/int32 LE, float64 LE, strings con longitud u8/u16 LE/u32 LE, flag de id ancho `0x08` | mismos bits | found en ambos |
| Peso de evento | escrito como `-weight` | almacenado positivo en los archivos de buffer | found en ambos |
| Canales, flush | solo regular; flush cada 30 s y tras el login, los fallos solo se registran | 0..3; rotación y transportes nativos | found |

La diferencia en el orden de bytes de la secuencia y el signo del peso no es un error demostrado por este reporte: los archivos en disco de Android no necesitan ser iguales a los bytes que sube el transporte nativo, y el parser del servidor no fue observado. Nada en las rutas de código de chat leídas aquí espera por el estado de WAM; si el servidor reacciona ante una subida faltante o inusual es desconocido (19).

---

## 16. Casos de error

| Síntoma | Causa | Arreglo / nota |
|---------|-------|------------|
| Evento ausente en los buffers | falló el sorteo de peso (1 de cada N), lista blanca del canal 3, tope de almacenamiento, "weight exceeds max" nativo, "have to drop event" | verificar peso 2.4 y props AB 8.2, 4 |
| El evento diario produce eventos de validación | la regla `ai_widget_installed` falla para cada `wam_daily` (3.2) | esperado en este build |
| "WamJniBridge/upload postponed" | llamada activa sin 15507 / 468, o cola offline aún drenando con 9654 | transitorio; nativo reintenta (inferido) |
| "FieldStatsXmppImpl/error sending fieldstats IQ" | error de IQ, timeout (32 s) o interrupción | ruta de reintento nativo / fallo permanente |
| "Cannot log before WAM runtime is initialized" / "after ... terminated" | orden de ciclo de vida nativo | Java espera en `A0K`; terminate es un estado nativo |
| La subida privada falla con 401 | credencial rechazada | renovar vía IQ `privatestats` (10.1) |

---

## 17. Distinciones clave

| Par | Diferencia |
|------|------------|
| WAM vs Falco | los eventos WAM pasan por el runtime y buffers nativos; el logger Falco en Java (`C40099Hdc`, `FFLogger`) es una ruta paralela que reutiliza las mismas clases de evento por nombre Falco. El lote de migración Falco 1..16 es por evento (`internalFalcoMigrationBatchNumber`) |
| Peso de evento vs feature flag | el peso = muestreo 1-de-N y un multiplicador enviado con el evento; los flags solo controlan el comportamiento del transporte |
| Subida regular vs privada | regular = IQ `w:stats` en el stream de chat; privada = transporte HTTP separado con una credencial cegada |
| `psId` vs global 6005 | `psId` es un hash de clave estático en la clase de evento; 6005 es un UUID rotatorio escrito nativamente en los buffers privados |
| Id de campo vs id global | los espacios numéricos se superponen (47 es un global; el campo 47 de un evento es diferente); el rol del tag desambigua |
| `wam-event/<name>` vs subida WAM | el primero sube logs del dispositivo a través del reportador de crashes, el segundo sube buffers de métricas |
| Buffer en disco vs payload de cable | el archivo tiene un contenedor `WMT` y relleno; el formato del payload del IQ es inferido |

---

## 18. Flujo completo

```
[App code / native call stats]  new Event(...) / ConvertFieldStats -> WamCall
    ▼
[C06650Fo.CNW / CNI]  weight = override (prefs) or schema A00, keep 1-in-N ; validate (ch 0,1) -> event 5560
    ▼
[WAM executor]  jvidispatchIIIIIOO(code, weight, psId, channel, ctx, fields)
    ▼
[libwhatsapp.so WAMRuntime]  encode TLV (LE), add globals (47 commit time, 6005 psId UUID, common attrs)
    ▼
[files/wam/wamt-a-<channel>-0-<seq>]  "WMT" container + "WAM" 5 header, 64 KiB
    │  rotate (buffer_timeout) / flush (offline-complete with 9654, Bba, call end, CXZ)
    ├── channel 0, 1 ─────────────────────────────┬── channel 2, 3 ───────────────────────────────┐
    ▼                                             ▼                                              
jnidispatchIO(6, bytes)                       jnidispatchIO(7, 32 bytes blinded token)
    │  postponed in calls / offline drain          │  <iq xmlns="privatestats" type="get">
    ▼                                             ▼
<iq xmlns="w:stats" type="set"><add t=..>     [WA server] signed_credential, acs_public_key, config_id
  bytes</add></iq>  on the chat stream              │  stored, renewed on 401
    ▼                                             ▼
[WA server] type="result" -> return 1         HTTP upload, endpoint list source unknown -> [private-stats backend]

[WA server] <props> response: event_code -> sampling_weight, config_code -> AB props  ──►  prefs (8.2)
[DailyCronAction alarm: next local midnight + jitter(5529)] -> C28643Ccj populates C0Fp (wam_daily 1158) -> CNW (same path, channel 0)
```

---

## 19. Desconocidos

| Pregunta | Por qué es desconocido |
|----------|-------------|
| Bytes exactos del payload de subida versus el archivo de buffer | el transporte nativo no fue desensamblado; solo se vieron los límites del IQ |
| Compresión y formato de cabecera de las subidas privadas, origen de la lista de endpoints | sin literal en Java o en strings; ruta HTTP nativa no rastreada |
| Intervalo de rotación nativo, calendario de reintentos, peso máximo, reglas de descarte, algoritmo de beaconing | código nativo despojado (stripped), sin decompilador para la biblioteca grande usada aquí |
| Significado de los atributos 495, 6833, 2795, 105 y varios atributos de flag; campos `WMT` en los offsets 8, 16, 20; campos `MTD` | fuentes no resueltas, solo valores |
| Si algún comportamiento del servidor depende de un WAM faltante o inusual | lado del servidor |
| Hasheo de los campos `*_jid`; presencia de una opción de exclusión orientada al usuario | no rastreado por evento / no encontrado (la ausencia no es prueba) |
| Timing de reintento nativo, disparador de rotación de PSID (hora de cliente o instrucción del servidor), valores por defecto de props AB | lógica nativa no rastreada; los valores por defecto provienen de la configuración del servidor |
| Disparador de crons diarios distintos de `wam_daily` | solo se leyeron el registro de crons y el cron de `wam_daily` |
| Qué wam_id corresponde a qué nombre Falco `sg_*` para 5 de los 96 nuevos ids de migración de keystore (269-364) en `wam_daily`, a partir de 2.26.47.6 (§11.4; en 2.27.2.2 el emparejamiento sigue siendo desconocido, y los conteos de ids y de nombres son ambos 96) | 96 ids de cable vs. 91 nombres `sg_*`, dos ordenamientos independientes sin clave compartida en `LX/0Tk;` o su superclase `C0EN`; requiere una decompilación más amplia o una correlación de payload en vivo cable-vs-Falco |
| Cuál de los `wam_id` 207, 208, 267, 268 corresponde a `webc_contacts_table_size` vs. `webc_filtered_contacts_size` en `wam_daily` (§11.4) | 4 ids solo de cable, solo 2 nombres Falco candidatos, sin clave compartida; misma forma de ambigüedad irreducible que el bloque `sg_*` pero un grupo separado |
