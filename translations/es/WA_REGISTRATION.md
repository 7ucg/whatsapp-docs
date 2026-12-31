<!-- src-sha1: 1a63bcfe8512fbafbbfe74a34f57b35cd88a7f6a -->
# WhatsApp Registro — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** registro por número telefónico del cliente primario de Android sobre la API HTTPS `/v2/*` (tabla de endpoints, campos de petición y respuesta por endpoint, métodos de entrega de OTP y selección de método, razones de error, campos de espera y reintento, valores de dispositivo e integridad enviados, paquete de claves Signal), patrones del handshake Noise de registro, entrega del código por push, segundo factor de traslado de cuenta (`wa_old`), compuerta de consentimiento y edad, bootstrap posterior al registro y las operaciones w:mex del área de registro con doc_ids de 2.27.2.2

---

## 1. Visión general

El registro de un teléfono primario es un protocolo HTTPS de petición/respuesta contra `v.whatsapp.net`, no un intercambio XMPP/chatd. El cliente envía un conjunto de parámetros por paso y el servidor responde JSON con `status` y `reason`. Solo después de que `/v2/register` devuelve `status=ok` el cliente abre la conexión Noise de chatd a `g.whatsapp.net` (sección 12). Todo lo que sigue es análisis estático (smali, comprobaciones de strings, evidencia del research archive); nada fue observado en la red.

| Parte | Qué | Dónde está documentado |
|------|------|------------------|
| API REST `/v2/*` | 16 endpoints en la tabla de 2.27.2.2 (sección 2) | este reporte |
| Métodos de OTP | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `send_sms`, `silent_auth`, `passkey`, código entregado por push (sección 4) | este reporte |
| Segundo factor, PIN 2FA, contraseña, wipe por PIN olvidado | mismos endpoints, razón `security_code` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) secciones 3-5 |
| Valores de atestación (`gpia`, `regtime_ka`, key attestation) | parámetros adicionales de la petición | [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Payloads de ban / apelación en las respuestas | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Proveedores de relay y estrategias de reintento para `v.whatsapp.net` | relay con cloud-function, backoff | [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) sección 7 |
| Pantallas previas al registro, deep links, ids enviados antes del login | superficie sin cuenta | [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Variantes del handshake Noise (XX / IK / ML-KEM-512) | transporte chatd | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Registro de compañero (dispositivo vinculado) | otra ruta, sin OTP `/v2/*` | [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |
| Operaciones w:mex del área de registro (contraseñas, passkeys, upsells, edad, token ACS) | sección 14 | este reporte, ids también en [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) |

Los ids ofuscados rotan por build y llevan una etiqueta de versión. Titulares de 2.27.2.2 re-resueltos por string: tabla de endpoints `X/Now` (`smali_classes12`), gestor HTTP de registro `X/O52`, helper del paquete de claves `X/NrP`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (nombre no ofuscado, 14482 líneas smali en consumer, 14475 en Business). El reporte [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nombra los titulares de 2.26.41.6 (`K49`, `AbstractC45307Jps`).

| Tier | Significado aquí |
|------|--------------|
| `found` | string o cableado leído en el smali de 2.27.2.2, o en evidencia del research archive en la versión indicada |
| `inferred` | derivado de nombres o de la forma del código, no leído como valor |
| `unknown` | no resoluble estáticamente, o no re-leído |

Base de evidencia: research archive `Protocols/mobile-registration/` (investigación en 2.26.36.1, re-verificada el 2026-12-10 contra 2.26.49.6 y el 2026-12-30 contra 2.27.2.2) más comprobaciones propias de 2.27.2.2 de la tabla de endpoints, strings del paquete de claves, strings de razones, claves de respuesta leídas por parser, strings de push y presencia en Business. Nada está `tested` contra un servidor real.

---

## 2. Transporte, hosts y tabla de endpoints

### 2.1 Hosts

| Host | Uso | Tier |
|------|-----|------|
| `v.whatsapp.net:443` | HTTPS REST `/v2/*` | found (literal en `smali_classes15/X/WCo`, `X/WuY`, y en `libwhatsapp.so`) |
| `g.whatsapp.net:443` (+ `g-fallback`) | Gateway Noise (chatd tras el registro) | found (`smali/X/1UD` con el mapa DNS `e1`..`e16.whatsapp.net`, `X/WCo`) |
| `android.clients.google.com`, `mtalk.google.com:5228`, `firebaseinstallations.googleapis.com` | Registro push de Google usado para los códigos entregados por push | inferred (cliente de terceros; código de Play Services, no está en el APK) |

Ambos hosts de WhatsApp están en las listas de hosts fijados (pinned) de 2.26.36.1 (`found` allí; no re-leído en 2.27.2.2).

### 2.2 Envoltura de la petición

| Elemento | Valor | Tier |
|------|-------|------|
| Método | POST, parámetros como pares `name=value` | inferred (serialización exacta no capturada) |
| Protección del cuerpo | la cadena de parámetros codificada se sella con una clave pública del servidor incluida en el cliente (X25519 efímero + AES-256-GCM, cuerpo `ENC=<base64url>`); el literal `ENC` está presente en la clase de endpoints `X/Now` de 2.27.2.2, la construcción proviene de un cliente de terceros funcional | literal found; construcción `inferred` (cliente de terceros), no re-leída |
| Parámetros de bytes | `authkey`, `e_*`: Base64 URL-safe, sin padding; `id`, `backup_token`, `foa_backup_token`, `wipe_token`: percent-encoding; `expid`: UUID como 16 bytes big-endian y luego Base64url | found (constructor de 2.26.36.1 `C40638HrQ`), no re-leído |
| Selección de stack | bridge Kotlin vs cliente nativo `wamsys`, elegido por la config 24762 / flag 24763 | found (2.26.41.6, ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.1) |
| Reintento | `RetryingHttpClient`: como máximo 4 intentos, estrategias `ORIGINAL`, `HOST`, `PROXY`, `DOMAIN_FRONTING` | found (2.26.41.6, ver [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3) |

### 2.3 Tabla de endpoints (decodificada con XOR 0x12, 2.27.2.2)

Las rutas se almacenan como strings con XOR `0x12` y se decodifican en tiempo de ejecución (`found`; mismo esquema que `AbstractC40286Hkc` de 2.26.36.1 y `X/LSC` de 2.26.49.6). La clase `X/Now` de 2.27.2.2 decodifica exactamente 16 rutas más el literal `ENC`:

| Ruta | Método del bridge (nombre ofuscado de 2.27.2.2) | Función | Tier |
|------|------------------------------------------|------|------|
| `/v2/exist` | `performSameDeviceCheck` (`A0A`) | estado de cuenta del número, métodos elegibles, tiempos de espera, métodos de segundo factor | found |
| `/v2/code` | `generateAuthCode` (`A08`) | solicitar un OTP para un `method` | found |
| `/v2/register` | `registerPhoneNumber` (`A07`) | enviar el código (y `security_code`) más el paquete de claves | found |
| `/v2/security` | `verifySecurityCode` (`A0B`) | ruta heredada del PIN 2FA (flag 26215 desactivado) | found (compuerta de 2.26.41.6) |
| `/v2/challenge` | `challengeRequest` (`A0F`) | ronda de challenge adicional | found |
| `/v2/consent` | `makeConsentRequest` (`A06`), `sendConsentResult` (`A09`), parser `A0V` | compuerta de consentimiento y edad | found |
| `/v2/autoconf` | `makeAutoconfRequest` (`A0E`) | autoconfiguración (verificación silenciosa) | found |
| `/v2/autoconf_verifier` | `makeAutoconfVerifierRequest` (`A0I`) | paso de verificador de autoconf | found |
| `/v2/passkey_auth` | `passkeyAuth` (`A0J`) | inicio de sesión con aserción de passkey | found |
| `/v2/wfs` | `wfsAuth` (`A0H`) | autenticación Meta SSO ("WFS") | found |
| `/v2/reg_onboard_abprop` | `performABPropCheck` (`A0G`) | AB props previas a chatd (`ab_key`, `ab_hash`) | found |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation` (`A0D`), `fetchAccountDefenceDeviceConfirmation` (`A0C`) | confirmación en el dispositivo antiguo durante un traslado de cuenta (sección 13) | found para rutas y etiquetas de método; qué ruta llama cada método: inferred |
| `/v2/client_log`, `/v2/pre_pn_client_log` | `sendClientFunnelLog` (`A03`), `sendPrePNClientFunnelLog` (`A04`) | telemetría de funnel; la variante previa al número solo envía el phone id | found |
| `/v2/invite_preview` | no mapeado a un método del bridge | añadido en 2.26.49.6 | found (ruta); función unknown |
| `/v2/acverify_request`, `/v2/acverify` | ninguno | listados en la tabla de 2.26.36.1; ausentes como string plano o XOR en 2.26.49.6 y 2.27.2.2 | eliminados o re-direccionados, unknown |

Las letras de los métodos del bridge cambiaron entre builds (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`). Las etiquetas de log `KotlinRegistrationBridge/<name>` son el ancla estable.

---

## 3. Flujo y máquina de estados

| # | Paso | Endpoint | Evidencia |
|---|------|----------|----------|
| 1 | EULA aceptada, número ingresado (`RegisterPhone`: `cc`, `in`) | ninguno | found (pref `master_tos_accepted` en 2.26.36.1) |
| 2 | Se obtienen las AB props previas a chatd (`ab_key`, `ab_hash`; la respuesta trae además `exp_cfg`, `sim_check`) | `/v2/reg_onboard_abprop` | found |
| 3 | Estado de la cuenta y elegibilidad de métodos para el número | `/v2/exist` | found |
| 4 | Atajos opcionales: login con passkey si `passkey_auth_challenge` está presente; verificación silenciosa vía `/v2/autoconf` | `/v2/passkey_auth`, `/v2/autoconf` | found |
| 5 | El usuario o el servidor elige un `method`; se solicita el código | `/v2/code` | found |
| 6 | Ramas: `/v2/challenge`, `/v2/consent`, confirmación de dispositivo (sección 13) | ver 2.3 | found |
| 7 | Se envía el código; para una cuenta con segundo factor `reason=security_code` y un segundo `/v2/register` con `security_code` | `/v2/register` | found (2.26.41.6 para la segunda ronda) |
| 8 | `status=ok`: se parsean `login`, `lid`, `edge_routing_info`, ...; se abre la conexión Noise de chatd | `/v2/register` y luego `g.whatsapp.net` | found / inferred (sección 12) |

Una cuenta existente no es una API aparte: las mismas llamadas `exist` / `code` / `register` la sirven, con campos de respuesta adicionales (`possible_migration`, `acc_tr_eligible`, `wa_old_eligible`; ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.2). El orden de los pasos 4-6 es `inferred` a partir del conjunto de parsers y pantallas; el servidor decide qué rama aplica.

Orden de pantallas (inferred por nombres de clase, `found` para las clases): introducción de tablet (`RegTabletIntroActivity`) > EULA > ingreso de teléfono (`RegisterPhone`) > verificación (`VerifyPhoneNumber` / flash-call / pantallas de correo) > hoja de método 2FA (`Dynamic2faMethodSelectionBottomSheet`) > PIN (`VerifyTwoFactorAuth`) > nombre y foto (`RegisterName`) > primers de permisos > upsells. El cambio de un número existente usa `ChangeNumber` / `ChangeNumberNotifyContacts` en la misma familia de paquetes (2.26.36.1, `found`).

---

## 4. Métodos de OTP y selección de método

### 4.1 Valores de `method`

| `method` | Entrega | Clases del cliente (2.27.2.2 salvo indicación) | Tier |
|----------|----------|------------------------------------------|------|
| `sms` | mensaje de texto con el código; lectura automática con Play SMS Retriever | `app/verifyphone/*`, `SMSRetrieverAppInactiveReceiver` (exportado, permiso GMS `SEND`), alarma `RegRetryVerificationReceiver` | found |
| `voice` | llamada de voz que lee el código; handler de reCAPTCHA en esta ruta | `recaptcha/VoipRecaptchaClientHandler` (presente en 2.27.2.2) | found; función de reCAPTCHA `inferred` por el nombre de clase (mapa de 2.26.36.1) |
| `flash` | flash call: una llamada entrante cuyo número de origen lleva el código (campos `cli_*`) | `app/flashcall/*`; permisos `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `MANAGE_OWN_CALLS`, `CALL_PHONE` en el manifiesto | found; mecanismo de caller-id `inferred` |
| `wa_old` | código entregado dentro del WhatsApp ya existente del número, en el teléfono antiguo | campos `wa_old_eligible`, `wa_old_wait`, `wa_old_length`, `wa_old_device_name` | found (campos) |
| `email_otp` | código al correo de recuperación, también por enlace `v.whatsapp.com/<code>` o `whatsapp://r?c=<code>` | `verification/email`, campos `email_otp_eligible`, `email_otp_wait`, `email_otp_length`, `email` | found; manejo del enlace en [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) 4.2 |
| `send_sms` | el usuario envía un SMS a un número indicado por el servidor (`send_sms_number`) | `verification/sendsmstowa`, `app/sendsmstowa`; campos `send_sms_eligible`, `send_sms_wait` | found; dirección (usuario a WhatsApp) `inferred` por el nombre de clase `SendSmsToWa` |
| `silent_auth` | verificación silenciosa del lado del operador, sin entrada del usuario | `verification/silentauth/VerifySilentAuthUseCase` (string `ipification` presente); campos `silent_auth_eligible`, `carrier_silent_auth_eligible`, `silent_auth_ts_43_eligible`, `silent_auth_uri`, `ts_43_cred`, `ts_43_nonce` | found (strings); mecánica de credencial digital TS.43 y binding celular del mapa de 2.26.36.1, no re-leída en 2.27.2.2 |
| `passkey` | aserción FIDO2 en `/v2/passkey_auth` | `verification/passkey`; `passkey_auth_challenge`, `passkey_credential` en las respuestas de `exist` / `code`; `credential_create`, `cred_token` en la respuesta de passkey | found |
| `password` | envoltura de contraseña de cuenta en la posición del código | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6 | found allí |
| entregado por push | el OTP llega como push silencioso, no en ninguna respuesta HTTP (sección 11) | `GcmListenerService`, `push_token`, `push_code` | found (lado Android) |

El conjunto de valores `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms` es la lista de 2.26.41.6 de la hoja dirigida por el servidor (`RequestServerDrivenOtpCodeBottomSheetFragment`); no re-leído en 2.27.2.2 (`unknown` si se añadió algún método). `second_factor_methods` lleva además `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6).

### 4.2 Quién elige el método

| Mecanismo | Detalle | Tier |
|-----------|--------|------|
| Elegibilidad del servidor | `/v2/exist` devuelve campos `*_eligible`, `*_wait`, `*_length` por método (sección 8); el cliente solo ofrece los métodos elegibles | found (nombres de campos); lógica de compuerta `inferred` |
| Orden del servidor | `recommended_method`, `fallback_methods`, `num_visible_dbs_methods`, `first_dbs_eligible` (respuesta de `exist` / `code`) | found (claves); uso en la UI `inferred` |
| Hoja dirigida por el servidor | `RequestServerDrivenOtpCodeBottomSheetFragment` muestra la lista del servidor | found (2.26.36.1 / 2.26.41.6) |
| Siguiente paso forzado por el servidor | `next_method`, `next_method_required` (respuestas de code y register); razón `next_method` | found (claves) |
| Fallbacks del cliente | tras un fallo el cliente ofrece otro método; `flash_disabled`, `sms_required` lo orientan | `inferred` por las razones |
| Rutas silenciosas antes de cualquier elección del usuario | `autoconf`, `passkey_auth` | found |

Campos de petición del cliente que condicionan la elección del método: `method`, `context`, `token` (de una respuesta anterior), `clicked_education_link`, `manage_call_permission`, `call_log_permission` (flash), `client_start_message`, `advertising_id`, `prefer_sms_over_flash` (literal en `X/O52`), `education_screen_displayed` (literal en `RequestCodeRepository`), ambos en 2.27.2.2.

---

## 5. Campos de la petición

Literales presentes en `KotlinRegistrationBridge` y `X/O52` en 2.27.2.2 (`found`). No se re-trazó para todos qué petición lleva qué campo por endpoint; la columna de notas indica solo lo que trazó el research archive (2.26.36.1 / 2.26.41.6).

| Grupo | Campos | Notas |
|-------|--------|-------|
| Número y locale | `cc`, `in`, `lg`, `lc` | código de país, número nacional, idioma, país; `lg`/`lc` de `Locale` (2.26.36.1) |
| Identidad del dispositivo | `id`, `fdid`, `expid`, `access_session_id`, `backup_token`, `foa_backup_token`, `advertising_id`, `pid` | `id` y `backup_token` son bytes aleatorios persistidos; `expid` es un UUID; `fdid` un UUID de huella del dispositivo (2.26.36.1, sitio de generación de `fdid` unknown) |
| OTP | `method`, `code`, `context`, `token`, `auth_response`, `reason`, `entered`, `mistyped`, `push_token`, `push_code` | `token` es también una prueba de build (sección 6) |
| Segundo factor | `security_code`, `reset`, `wipe_token`, `credential`, `cred_token`, `wipe`, `poll_2fa` | ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6-3.7 |
| Flash call | `clicked_education_link`, `manage_call_permission`, `call_log_permission` | enviados en `/v2/code` (2.26.41.6) |
| Autoconf | `client_capabilities`, `encrypted_verifier_data`, `feo2_query_status`, `cred_token` | `feo2_query_status` está también en `X/O52` |
| Consentimiento y edad | `consent`, `consent_id`, `consent_version`, `consent_decision`, `consent_entrypoint`, `dob`, `age_lower_bound`, `age_source`, `supports_paa`, `parent_verification`, `create_paa` | sección 9 |
| Telemetría | `action_taken`, `event_name`, `current_screen`, `previous_screen`, `client_metrics`, `source`, `entrypoint`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`, `tos_version` | logs de funnel y atribución |
| Business / coex | `coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified` | flujos SMB y de coexistencia; semántica `inferred` por los nombres |
| Web / invitación | `web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`, `nta_nonce`, `nta_registration` | literales en `X/O52`; flujos no trazados |

Un inventario de 2.26.36.1 cuenta 43 params pasados al constructor de la petición más el conjunto de telefonía pasado como mapa. El conjunto mínimo por endpoint es `unknown` (requiere una captura).

---

## 6. Valores de dispositivo e integridad enviados

| Valor | Param | Fuente | Tier |
|-------|-------|--------|------|
| Phone id | `fdid` (y pref `phoneid_id`) | UUID, primer arranque | found (2.26.36.1) |
| Identidad de registro del dispositivo | `id` | valor de Block Store `perf_device_id`, con fallback al archivo local `backup_token` | found (2.26.36.1) |
| Enlace de recuperación | `backup_token`, `foa_backup_token` | token aleatorio almacenado cifrado en reposo (archivos `backup_token` / `backup_token_v2`); `backup_token_error`, `backup_token_source`, `backup_token_retrieval_error` reportan fallos | literales found; generación 2.26.36.1 |
| Advertising id | `advertising_id` | Google Advertising ID | found |
| Telefonía | `mcc`, `mnc`, `sim_mcc`, `sim_mnc`, `sim_state`, `simnum`, `sim_type`, `network_radio_type`, `network_operator_name`, `sim_operator_name`, `roaming_type`, `cellular_strength`, `hasinrc`, `device_name` | `TelephonyManager` (MCC/MNC por regex sobre el string del operador, 2.26.36.1) | literales found en `X/O52`; uso por endpoint unknown |
| Estado del dispositivo | `device_ram`, `first_api_level`, `airplane_mode_type`, `airplane_mode_on`, `is_foa_fdid_app_installed`, `tmobile_exp`, `preloads_app_manager_id`, `preloads_attribution`, `downloader_stub`, `was_activated_from_stub` | propiedades del sistema y origen de la instalación | literales found; significado `inferred` por los nombres |
| Estado de permisos | `read_phone_permission_granted`, `call_log_permission`, `manage_call_permission` | comprobaciones de permisos en tiempo de ejecución | literales found |
| Prueba de origen del cliente | `token` | MAC sobre el certificado de firma de la app, el digest de `classes.dex` y el número de teléfono, con clave derivada de un recurso incluido en el APK; específico del build | found (2.26.36.1 `C40419Hmz`), no re-leído en 2.27.2.2: `unknown` si no cambió |
| Play Integrity | `gpia` | token de Standard Integrity, controlado por la ab-prop **3753** (por defecto `false`), proyecto cloud `293955441834` | found, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) 3.2; cumplimiento por el servidor unknown |
| Key attestation | `regtime_ka` (etiqueta de job en `X/O52`) | atestación de keystore con alias estático entregada al código nativo | found (etiqueta); consumidor unknown, ver [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| reCAPTCHA | `recaptcha` | resultado de reCAPTCHA Enterprise cuando existe | found (literal también en `BanAppealExistRequester`) |
| SIM binding | `sim_binding`, `sim_check`, `sim_binding_warning`, `sim_status`, `pref_cached_sim_status` | etiqueta de log `SIMBIND` en `performSameDeviceCheck`; `sim_check` leído de la respuesta de AB props; `CheckIfReinstalledTask` | literales found; mecanismo `inferred` |
| Estado AB | `ab_key`, `ab_hash`, `offline_ab`, `pref_pre_chatd_ab_hash`, `exp_cfg` | `/v2/reg_onboard_abprop` | found |
| Clave estática Noise | `authkey` | clave pública estática Noise de chatd del cliente, vincula el registro a la identidad Noise usada después | found (2.26.36.1); mitad pública `inferred` |
| Paquete Signal | `e_*` | sección 7 | found |
| Fraude / reinstalación | `rc`, `rc2`, `pid`, `jest_e2e`, `suma`, `eu` | literales en `X/O52` | found; significado `unknown` |

Cuáles de estos pondera el servidor, rechaza o solo registra es `unknown`. Este reporte no describe cómo producir ni alterar ninguno de ellos.

---

## 7. Paquete de claves de registro Signal

Adjuntado a `/v2/register` por el helper `X/NrP` (2.27.2.2; `X/LVl` en 2.26.49.6, `C40430HnC` en 2.26.36.1). Todos los valores son material público más una firma; no se sube ninguna clave privada.

| Param | Contenido | Tier |
|-------|---------|------|
| `authkey` | clave pública estática Noise de chatd (AuthKeyStore, `client_static_keypair` en `keystore.xml`) | found; mitad pública `inferred` |
| `e_ident` | clave pública de identidad de libsignal, Curve25519, 32 bytes | found |
| `e_keytype` | tipo de curva, valor `{5}` (Curve25519) | found 2.26.36.1; no re-leído en 2.27.2.2 |
| `e_regid` | registration id, 4 bytes | found |
| `e_skey_id` | id del signed prekey, 3 bytes | found (ancho en 2.26.36.1) |
| `e_skey_val` | clave pública del signed prekey, 32 bytes | found |
| `e_skey_sig` | firma del signed prekey (XEdDSA, 64 bytes); mensaje de comprobación de null `signedPreKey signature is null` | found (mensaje en `X/NrP`); algoritmo `inferred` |
| `e_pq_last_resort_id`, `_val`, `_sig` | id, clave pública y firma del prekey post-cuántico de último recurso | found (nuevo en 2.26.49.6, presente en `X/NrP` 2.27.2.2); semántica `inferred` |

Almacenamiento local del mismo material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`), ver [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

---

## 8. Respuestas por endpoint (2.27.2.2)

Claves leídas del resultado JSON dentro de cada parser del bridge (`JSONObject.opt*` con clave literal, `found`). Los tipos y unidades no fueron tabulados; el significado es `inferred` por el nombre de la clave salvo indicación. Todos los parsers comparten `status` y `reason`.

| Endpoint (parser, letra de 2.27.2.2) | Claves leídas |
|------------------------------------|-----------|
| `/v2/exist` (`parseSameDeviceCheckResponse`, `A0A`) | `login`, `lid`, `is_device_trusted`, `retry_after`, `server_time`; esperas `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait`; longitudes `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length`; elegibilidad `wa_old_eligible`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible`, `first_dbs_eligible`; `email`, `wa_old_device_name`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`; `passkey_auth_challenge`, `passkey_credential`; `flash_type`, `cli_cc`, `cli_prefix`, `cli_match_length`; `silent_auth_uri`; `autoconf_type`, `autoconf_cf_type`; `link_choice`, `verify_pn_device`, `source_acct`, `server_start_message`; `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `coex_products`, `coex_usecase`, `lid_blocklist`, `is_eu_smb`; ban y actualización: `in_app_ban_appeal`, `appeal_token`, `violation_type`, `violated_policy`, `violation_reason`, `version_upgrade`, `custom_block_screen` |
| `/v2/code` (`parseGenerateAuthCodeResponse`, `A08`) | `login`, `lid`, `retry_after`, `length`, `code`; esperas `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait`; `param`; flash `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`; `notify_after`; `next_method`; `send_sms_number`; `email`, `email_otp_eligible`; `uri`; `code_list`; `image_blob`, `audio_blob`, `aux_attributes` (medios del challenge); `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`; `ts_43_cred`, `ts_43_nonce`; `wipe_token`, `reset_method`, `wipe_type`; `autoconf_type`; `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`; `lid_blocklist`, `is_eu_smb`; claves de ban y actualización como arriba |
| `/v2/register` (`parseRegisterPhoneResponse`, `A07`) | `login`, `lid`, `retry_after`, `guess_wait`, `min_poll`, `server_time`, `edge_routing_info`; `voice_length`, `sms_length`, `sms_wait`, `voice_wait`, `flash_wait`; `next_method_required`; `security_code_set`; `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`; `wa_ac_machine_id`; `ent_access_token`, `ent_canonical_fbid`; `secure_verifier`; `passkey_credential`, `passkey_aaguid`, `password_manager`; `second_factor_methods`, `fallback_methods`, `is_device_trusted`; `autoconf_type`; `pending`, `consent_id`, `consent_version`; `paa_role`, `paa_pending`; `sim_binding_warning`; `coex_usecase`, `lid_blocklist`, `need_chat_restore_pn_verify`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`; claves de ban y actualización |
| `/v2/security` (`parseSecurityCodeResponse`, `A0B`) | `login`, `lid`, `guess_wait`, `server_time`, `min_poll`, `wipe_*`, `reset_method`, `security_code_set`, `wa_ac_machine_id`, `passkey_credential`, `consent_id`, `consent_version`, `paa_role`, `paa_pending`, `coex_*`, claves de ban y actualización |
| `/v2/challenge` (`parseChallengeResponse`, `A0F`) | `login`, `challenge`, `retry_after` |
| `/v2/consent` (`parseConsentResponse`, `A0V`) | `login`, `lid`, `pending`, `retry_after`, `consent_id`, `consent_version`, `appeal_token`, `paa_link_token`, `paa_role`, `paa_pending`, `age_source`, `parent_verification`, `jurisdiction`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |
| `/v2/autoconf` (`parseAutoconfResponse`, `A0E`) | `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` |
| `/v2/autoconf_verifier` (`parseAutoconfVerifierResponse`, `A0I`) | `version_upgrade`, `custom_block_screen` |
| `/v2/passkey_auth` (`parsePasskeyAuthResponse`, `A0J`) | `login`, `credential_create`, `cred_token` |
| `/v2/wfs` (`parseWfsAuthResponse`, `A0H`) | `login`, `lid`, `wa_ac_machine_id` |
| `/v2/reg_onboard_abprop` (`parseABPropCheckResponse`, `A0G`) | `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` |
| confirmación de dispositivo (`A0C`, `A0D`) | `login`, `lid`, `retry_after`, `first_party_migration_initiated`, `fpm_initiated_cross_platform` |

Valores de status vistos en el código y el research archive: `ok`, `fail`, `sent`, `verified`. `new_jid` (nombrado en textos antiguos del research archive) no tiene ningún hit en las clases de registro de 2.26.49.6 ni de 2.27.2.2; no lo trates como clave de respuesta del registro.

---

## 9. Consentimiento, compuerta de edad y payloads de ban

| Elemento | Detalle | Tier |
|------|--------|------|
| Compuerta de consentimiento | `/v2/consent`; el parser `A0V` lee `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; la petición lleva `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa` | found (claves); semántica `inferred` |
| Razones de edad en el enum de `/v2/register` | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` | found (todas presentes en el smali de 2.27.2.2) |
| Campos de cuenta vinculada a un padre | `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa`; pantalla `RegisterAsDependentActivity` (2.26.36.1) | found (claves); expansión de "PAA" unknown |
| Operaciones mex de edad | `AgeCollection`, `GetAgeExperience`, `SetAgeExperienceMutation`, `SubmitAge`, `GetUNKUAgeCollectionInfoQuery` (sección 14) | found |
| Ban / bloqueo en las respuestas de registro | `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade`; pantalla de bloqueo `app/parole/CustomRegistrationBlockActivity` (2.26.36.1) | found; máquina de estados en [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |

Consentimiento del lado adolescente y del lado tutor tras el registro: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 10. Razones de error, campos de espera y límites de tasa

### 10.1 Enum de razones de `/v2/register` (46 valores)

Enum en 2.26.36.1 (`HJR`, 46 valores, `found`). En 2.27.2.2 cada uno de los 46 strings aparece en el smali de registro (`found`; `old_platform`, `code_checkpoint`, las variantes `consent_*` y `challenge_email_start` cada uno en una sola clase). Los significados son `inferred` por los nombres; las reacciones del cliente (pantalla, reintento) solo se mapearon para las filas marcadas en la sección 3.5 de [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md).

| Grupo | Razones |
|-------|---------|
| Ingreso del código | `incorrect`, `format_wrong`, `length_long`, `length_short`, `mismatch`, `missing`, `stale`, `bad_token`, `invalid_skey`, `bad_param`, `missing_param` |
| Límites de intentos y envíos | `too_many_guesses`, `guessed_too_fast`, `too_many`, `too_many_all_methods`, `too_recent`, `reset_too_soon` |
| Enrutamiento y proveedor | `no_routes`, `provider_timeout`, `provider_unroutable`, `temporarily_unavailable`, `ab_server_error`, `waiting_for_sms` |
| Orientación de método | `next_method`, `send_sms`, `sms_required`, `flash_disabled`, `code_checkpoint` |
| Segundo factor y traslado de cuenta | `security_code`, `second_code`, `device_confirm_or_second_code`, `challenge`, `challenge_email_start` |
| Política y elegibilidad | `blocked`, `not_allowed`, `limited_release`, `biz_not_allowed`, `old_version`, `old_platform` |
| Consentimiento y edad | `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered` |

### 10.2 Señales de límite de tasa y espera encontradas

Los umbrales, ventanas y la contabilidad por número o por dispositivo del servidor son `unknown`. Lo que el cliente recibe y almacena:

| Señal | Dónde | Significado (inferred por los nombres) | Tier |
|--------|-------|-------------------------------|------|
| `retry_after` | `exist`, `code`, `register`, `challenge`, `consent`, confirmación de dispositivo | tiempo antes de otro intento | found (clave); unidad unknown |
| `sms_wait`, `voice_wait`, `flash_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait` | `exist`, `code`, `register` | enfriamiento por canal antes de la siguiente petición | found (claves); unidad unknown |
| `guess_wait` | `register`, `security` | enfriamiento tras intentos erróneos (razones `too_many_guesses`, `guessed_too_fast`) | found |
| `min_poll`, `notify_after` | `register`, `exist`, `code` | intervalo de polling y retardo de notificación para pasos pendientes (confirmación de dispositivo, rutas silenciosas) | inferred |
| `wipe_wait`, `wipe_expiry_time`, `server_time` | `exist`, `register`, `security` | enfriamiento de PIN olvidado; el cliente lo mapea a cuatro estados, ver [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.7 | found |
| `*_length` | `exist` | longitud esperada del código | found |
| Reintento del cliente | `RetryingHttpClient`, backoff `clamp(r * (n*n - 1) * 4 * 1000, 0, 60000)` ms, códigos de resultado 2, 5, 7, 12 no reintentables | reintento de transporte, no un límite del servidor | found 2.26.41.6, ver [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) 7.3 |
| Recordatorios previos al registro | alarmas `RegRetryVerificationReceiver`, `OnboardingIncompleteReceiver`, `EnterPhoneNumberNotificationReceiver` | reenganche local, no límites | found |

---

## 11. Entrega del código por push

El código puede llegar por el canal push de la plataforma en lugar de SMS o voz (`found` para el enlace del lado Android en 2.26.36.1, strings clave re-encontrados en 2.27.2.2).

| Paso | Detalle | Tier |
|------|--------|------|
| 1 | el cliente envía `push_token` (token de registro FCM de la pref `c2dm_reg_id`) en `/v2/exist`; literal `push_token` en `X/O52` | found (2.27.2.2) |
| 2 | el servidor envía un mensaje de datos FCM silencioso; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) lee la clave del mapa `registration_code`; el mismo servicio lee las claves de payload cifrado `enc_p`, `enc_iv`, `enc_c`, `enc_t` | found; si los campos cifrados envuelven el código: unknown |
| 3 | valor almacenado en la pref `registration_push_notif_code` (strings en `X/O52`, `RequestCodeRepository`, `X/OYW`) | found |
| 4 | el cliente lo devuelve como `push_code` en la petición de código (`RequestCodeRepository`); la pref se borra tras la comprobación de exist | found (borrado: 2.26.36.1) |

Identidad Firebase: el sender id y el app id en `res/values/strings.xml` (`gcm_defaultSenderId` = número de proyecto `293955441834`, `google_app_id`) son idénticos en consumer y Business 2.27.2.2 (`found`); el mismo número de proyecto es el proyecto cloud de Play Integrity ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md)). El handshake de check-in / installations / MCS de Google y la variante iOS (APNS `regcode`) provienen de un cliente de referencia de terceros; no están en este APK y son solo `inferred`. No se reproducen aquí.

---

## 12. Después de `/v2/register`

| Paso | Detalle | Tier |
|------|--------|------|
| 1 | `login` pasa a ser el JID propio, más `lid`, `server_time`, `edge_routing_info`, `security_code_set`, `wa_ac_machine_id`; almacenados en las prefs de registro (`registration_jid`, `self_lid`, `registration_state`) | found (claves 2.27.2.2; nombres de prefs 2.26.36.1) |
| 2 | `RegistrationCompletedReceiver` (exportado, permiso de firma `REGISTRATION`) emite la finalización; señal a la app hermana `com.whatsapp.SMBRegistrationCompleted` | found |
| 3 | conexión Noise de chatd a `g.whatsapp.net:443`, enrutada por `edge_routing_info`; el primer login de una cuenta nueva lleva datos de registro en lugar de un login simple | `inferred` (transporte nativo, no el Java de registro) |
| 4 | subida única de prekeys (IQ `xmlns="encrypt"`), comprobaciones de conteo y digest de prekeys, cambio pasivo/activo, IQs md y usync, props, presence | orden `inferred`, de un cliente de terceros funcional |
| 5 | bootstrap del app-state (`syncd_prefs`, `sync.db`), nombre y foto (`RegisterName`), registro de dispositivo de confianza (`AddTrustedDeviceMutation`, sección 14), upsells de passkey y correo | found / inferred |

Patrones Noise para el handshake de chatd (XX, IK, `XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2` y variantes fallback, híbrido ML-KEM-512): tabla de 12 entradas en `X/1l2` (2.27.2.2, `found`); detalle en [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md). Prólogo móvil `WA` + bytes de versión (`[5,2]` / `[5,3]` en conflicto entre fuentes del research archive): escrito en la capa de socket/nativa, `unknown` para 2.27.2.2.

---

## 13. Traslado de cuenta (`wa_old`) y account-defence

Registrar un número que está activo en otro teléfono dispara un requisito de segundo factor (`found` 2.26.36.1, strings re-encontrados en 2.27.2.2).

| Elemento | Detalle | Tier |
|------|--------|------|
| Disparador | `/v2/register` con el primer código `wa_old` responde `reason=device_confirm_or_second_code`, luego `second_code` | found |
| Ruta A: confirmación en el dispositivo antiguo | bridge `sendAccountDefenceDeviceConfirmation` (etiqueta de log `device_confirm_send`, clase `X/OhH` en 2.27.2.2); aparece un aviso de "confirmar el cambio de teléfono" en el teléfono antiguo; el cliente nuevo hace polling; pantalla `app/accountdefence/DeviceConfirmationRegistrationActivity` | found (strings, clases); cuerpo en el wire `inferred` |
| Ruta B: segundo código | un segundo código por otro canal (`/v2/code` `method=sms|voice|flash`), enviado por el mismo campo `code` / `security_code`; sin param dedicado | found (2.26.36.1); wire `inferred` |
| Lado del dispositivo antiguo | `OldDeviceMoveAccountNoticeActivity`, `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found (2.26.36.1) |
| Información previa a la cuenta en `/v2/exist` | `email` (correo de recuperación enmascarado), `wa_old_device_name`, `wa_old_eligible`, `possible_migration`, mostrados solo cuando el servidor los incluye | found (claves en `A0A`: `email`, `wa_old_device_name`, `wa_old_eligible`); regla de elegibilidad en el servidor, unknown; `possible_migration` no encontrado como string exacto en 2.27.2.2 |
| Rutas de transferencia relacionadas | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` controlado por flag), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, requiere keyguard seguro), proveedores de migración directa entre instalaciones consumer y Business | found; `RegAccountTransferRequestCodeMutation` no encontrado en 2.27.2.2 |
| Direccionamiento eliminado | `/v2/acverify_request`, `/v2/acverify` | no están en la tabla de 2.26.49.6 ni de 2.27.2.2; nuevo direccionamiento de la confirmación de account-defence unknown |

---

## 14. Operaciones w:mex del área de registro

Operaciones sobre el transporte IQ `w:mex` que pertenecen a la configuración de la cuenta. Los doc_ids son los valores del catálogo Android para 2.27.2.2 (`Querys/mex/research/2.27.2.2`, `found`), contrastados con el catálogo 49.6. Las variables y las raíces de respuesta provienen del código de un cliente de terceros (`baron-baileys-v2` `REGISTRATION_MEX_IDS`), `found in` solo esa fuente; los campos de respuesta anidados son `unknown`. Nada aquí está `tested`. Las mutaciones conservaron el mismo doc_id desde el valor de la fuente antigua hasta 2.27.2.2; las queries rotaron (patrón, no regla). Catálogo completo e historial de rotación: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

### 14.1 Contraseña, passkey, dispositivo de confianza

| Operación | doc_id (2.27.2.2) | Variables (fuente de terceros) | Raíz de respuesta | Nota |
|-----------|-------------------|--------------------------------|---------------|------|
| `HasPasswordQuery` | `25386132944400003` | ninguna | `xwa2_has_password` | el valor de la fuente `25379221318423478` está obsoleto |
| `SetPasswordMutation` | `33855141324134176` | `input{password, old_password?}` | `xwa2_set_password` | |
| `CheckPasswordMutation` | `26881928138061632` | `input{password}` | `xwa2_check_password` | |
| `DeletePasswordMutation` | `27247058691550586` | `input{password}` | `xwa2_delete_password` | |
| `PasskeyExistResponseQuery` | `29959071793682838` | ninguna | `xwa2_passkey_exist_response` | el valor de la fuente `25188064727509430` obsoleto |
| `PasskeyListExistResponseQuery` | `29302342196118997` | ninguna | `xwa2_passkey_list_exist_response` | el valor de la fuente `26930537423220681` obsoleto |
| `PasskeyRequestChallengeMutation` | `26311497405176139` | ninguna | `xwa2_passkey_request_challenge` | |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` | `credential_id`, `authenticator_data`, `client_data_json`, `signature` | `xwa2_passkey_verify_challenge` | campos de aserción |
| `PasskeyDeleteMutation` | `25225683640428243` | `credential_id` | `xwa2_passkey_delete` | |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | ninguna | `xwa2_reg_passkey_start_register` | |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | `credential_id`, `attestation_object`, `client_data_json` | `xwa2_reg_passkey_finish_register` | campos de atestación |
| `RegistrationPasskeyEnableMutation` / `DisableMutation` / `Clear` | `25147880151540247` / `27775237998742831` / `25111972538494859` | ninguna | `xwa2_reg_passkey_enable` / `_disable` / `_clear` | |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | `encryption_enabled` | `xwa2_reg_passkey_update_encryption_status` | |
| `AddTrustedDeviceMutation` | `24522952587403287` | `device_id`, `device_name` (2.26.36.1) | `xwa2_add_trusted_device` | sitio de llamada `RegTrustedDeviceGraphQLHelper` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | `reason=REREG` (2.26.36.1) | `xwa2_untrust_trusted_device` | |

La ruta anterior `/v2/passkey_auth` es la que usa la pantalla de registro para el login con passkey en 2.26.41.6 ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) sección 7).

### 14.2 Upsells, edad, datos de vinculación, WAMO, token ACS

| Operación | doc_id (2.27.2.2) | Variables | Raíz de respuesta |
|-----------|-------------------|-----------|---------------|
| `GetRegistrationUpsells` | `7568663459923361` | ninguna | `xwa2_dynamic_reg_upsells` |
| `GetDynamicRegistrationUpsells` | `28809288025418238` | ninguna | `xwa2_dynamic_reg_upsells` |
| `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `25896605016620945` / `25435755019399064` | `upsell_id` | `xwa2_reg_dynamic_upsell_shown` |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | `token` | `xwa2_reg_account_transfer_verify_token` |
| `AgeCollection` | `28777969948525048` | ninguna | `xwa2_age_collection` |
| `GetAgeExperience` | `39911998051779941` | ninguna | `xwa2_get_age_experience` |
| `SetAgeExperienceMutation` | `26051006311231325` | `input{birth_year, country?}` | `xwa2_set_age_experience` |
| `SubmitAge` | `26049558371296621` | `input{birth_year, country?}` | `xwa2_submit_age` |
| `GetUNKUAgeCollectionInfoQuery` | `25889467174066434` | ninguna | `xwa2_get_unku_age_info` |
| `GenerateLinkingDataBundle` | `29616293324638717` | ninguna | `xwa2_waffle_generate_linking_data_bundle` |
| `GetCacheableUnlinkedDataBundle` / `GetUnlinkedDataBundle` / `GetDsbInfo` | `28227909353555527` / `27312253971806041` / `24832343819719050` | ninguna | `xwa2_get_cacheable_unlinked_bundle` / `xwa2_get_unlinked_bundle` / `xwa2_get_dsb_info` |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | ninguna / `version` | `xwa2_wamo_user_id_version` / `_set` |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | ninguna | `xwa2_ent_get_canonical_ent_device_nonce` |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | `nonce` | `xwa2_www_exchange_nonce_for_access_token` |
| `WWWTradeNonceForAccessTokens` | `24184092467936760` | `nonces` | `xwa2_www_trade_nonce_for_access_tokens` |
| `WWWCreateAccessToken` / `WWWCreateUser` / `WWWDeleteUser` | `7956082757804344` / `8548056818544135` / `7989555047767245` | `nonce`, `user_id` / `input` / ninguna | `xwa2_www_create_access_token` / `_create_user` / `_delete_user` |
| `WWWGetCertificates` | `26134625216181237` | ninguna | `xwa2_www_get_certificates` |
| `WWWTriggerAcountRecovery` (la ortografía es de WhatsApp) | `24896267680055094` | `phone_number` (fuente); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) sección 9) | `xwa2_www_trigger_account_recovery` |
| `WWWValidateCanonicalUser` | `26336216866031557` | `token` | `xwa2_www_validate_canonical_user` |
| `ValidateVerifierConfidence` / `GetAutoConfConfidenceChallenge` | `25879669248324812` / `25578301865133112` | `verifier_id`, `confidence` / ninguna | `xwa2_autoconf_validate_confidence` / `xwa2_autoconf_request_confidence_challenge` |
| `TosSetResult` | `25225843213776555` | `tos_id`, `result` | `xwa2_tos_set_result` |
| `GetAccountEmailStateQuery` | `40577184611896434` | unknown | unknown |

Notas: `GetAccountEmailStateQuery` es nueva en 2.27.2.2 (ausente del catálogo 49.6; string smali en `X/5OF`); su relación con el registro es `inferred` por el nombre. `GetImagineMeOnboarded` (`25082125671408942`) y `DeleteImagineMeOnboarding` (`7106989772737677`) aparecen solo en la fuente de terceros y en ningún catálogo de primera parte (también ausentes en 2.27.2.2). La misma fuente codifica ids distintos para `SelfContactsQuery`, `SuggestedContactsV2` y `UsyncQuery` que los catálogos de Android; los valores de Android 2.27.2.2 son `29166244983007672`, `29369474772663779`, `29124469490552615` (un tercer valor distinto por build, por lo que la explicación "WA Web vs Android" no tiene sustento). Las operaciones relacionadas con contactos (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`) figuran en [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md) y [WA_USYNC.md](WA_USYNC.md). Uso previo al registro de MEX sin sesión de usuario: [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) sección 8.

---

## 15. Deltas de versión

| Cambio | 2.26.36.1 | 2.26.49.6 | 2.27.2.2 | Tier |
|--------|-----------|-----------|----------|------|
| Clase de la tabla de endpoints | `AbstractC40286Hkc` | `X/LSC` | `X/Now` (`smali_classes12`) | found |
| `/v2/acverify_request`, `/v2/acverify` | presentes | ausentes | ausentes | found |
| `/v2/invite_preview` | ausente | presente | presente | found |
| `/v2/wfs` | método `wfsAuth` | no confirmado en el texto del research archive 49.6 | presente en `X/Now` | found |
| Paquete de claves | 7 params | + `e_pq_last_resort_{id,val,sig}` | mismos 10 params (`X/NrP`) | found |
| Clase helper del paquete de claves | `C40430HnC` | `X/LVl` | `X/NrP` | found |
| Clase de patrones Noise | `C40491kT` | `smali/X/1X5` | `X/1l2` (`smali_classes2`) | found |
| Paquete del repositorio | `p152ui/task` | no re-leído | `com.whatsapp.registration.ui.task` (nombres planos) | found |
| doc_ids mex (esta área) | línea base | 28 coinciden / unas 24 queries rotaron respecto a valores antiguos | solo `SuggestedContactsV2` rotó de nuevo | found |
| Nueva op mex | n/a | n/a | `GetAccountEmailStateQuery` | found |
| App Business | no leída | no leída | mismos strings de bridge, paquete de claves y push presentes (`smali_classes9` / `X/GDH`) | found (solo presencia) |

---

## 16. Distinciones clave

| No confundir | Con | Diferencia |
|----------------|------|------------|
| Este reporte (`/v2/*` HTTPS) | Emparejamiento de compañero | los dispositivos compañeros se conectan a chatd con un JID nulo y datos de emparejamiento; sin OTP ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) |
| Registro `/v2/*` | Operaciones de cuenta `w:mex` | transporte e ids distintos; el conjunto mex es gestión de cuenta alrededor del registro |
| `login` / `lid` en las respuestas | Campos `ent_*` | `login` es el JID del número de teléfono, `ent_access_token` / `ent_canonical_fbid` pertenecen al usuario canónico de Meta |
| `security_code` (PIN de bloqueo de registro) | `code` (OTP) | ambos se envían a `/v2/register`; el PIN es la segunda ronda |
| Param de petición `token` | `gpia` | `token` es una prueba de build; `gpia` es un token de Play Integrity controlado por la prop 3753 |
| Confirmación de dispositivo de account-defence | recuperación de cuenta (`WWWTriggerAcountRecovery`) | la primera traslada un número a un teléfono nuevo, la segunda re-crea las credenciales canónicas de Meta |
| `authkey` | `e_ident` | `authkey` es la clave estática Noise de chatd, `e_ident` la clave de identidad Signal |

---

## 17. Flujo de extremo a extremo

```
[Client]                                   [v.whatsapp.net]                 [g.whatsapp.net]
   │  EULA, phone entry (cc, in)                  │                                │
   │ ── /v2/reg_onboard_abprop (ab_key, ab_hash) ─▶│                                │
   │ ── /v2/exist (ids, telephony, push_token) ───▶│ eligibility, *_wait, methods   │
   │ ◀─ status, second_factor_methods, passkey_auth_challenge                       │
   │        ├─ passkey: /v2/passkey_auth ─────────▶│ login, cred_token              │
   │        ├─ silent:  /v2/autoconf ─────────────▶│ (carrier / TS.43 path)         │
   │ ── /v2/code method=sms|voice|flash|wa_old|email_otp|send_sms ─▶│               │
   │ ◀─ length, *_wait, cli_*, next_method, send_sms_number         │ (code out of band: SMS, call, push, email)
   │        ├─ /v2/challenge, /v2/consent, device confirmation      │               │
   │ ── /v2/register (code, method, authkey, e_* bundle, ids) ─────▶│               │
   │ ◀─ status=fail reason=security_code | device_confirm_or_second_code | ...      │
   │ ── /v2/register (security_code) ─────────────▶│                                │
   │ ◀─ status=ok login, lid, edge_routing_info, security_code_set                  │
   │                                               │                                │
   │ ── Noise handshake (authkey as static) ───────────────────────────────────────▶│
   │ ── prekey upload, app-state bootstrap, RegisterName, trusted device ──────────▶│
   ▼
```

---

## 18. Notas / límites

Solo análisis estático. No se capturó ni interceptó tráfico; la serialización de las peticiones, los umbrales del servidor y el comportamiento en caso de éxito no están observados. Este reporte describe la forma del protocolo de registro con fines de documentación y defensa; no contiene ningún procedimiento para evitar la verificación, los límites de tasa o los bans, y omite por diseño las constantes de la receta de la prueba de build, el material de claves, las claves públicas del servidor y las credenciales.

| Elemento | Estado |
|------|-------|
| Alcance de las comprobaciones propias de 2.27.2.2 | tabla de endpoints, strings del paquete de claves, 46 strings de razones, claves de respuesta por parser del bridge, strings de push, presencia en Business, doc_ids mex; todo lo demás conserva su etiqueta de versión anterior |
| Serialización de la petición (construcción de `ENC=`, cabeceras, `WaMsysRequest`) | solo cliente de terceros; literal `ENC` found; construcción unknown para 2.27.2.2 |
| Receta de la prueba de build de `token` | leída en 2.26.36.1; no re-leída en 2.27.2.2; unknown |
| Bytes del prólogo Noise móvil (`[5,2]` vs `[5,3]`) | las fuentes del research archive discrepan; capa nativa; unknown |
| Valor `{5}` de `e_keytype`, ancho de `e_skey_id` | solo 2.26.36.1; no re-leído |
| Campos de petición requeridos por endpoint | unknown (requiere captura); solo se conoce la presencia del literal |
| Unidades y umbrales del servidor de `*_wait`, `retry_after`, `guess_wait`, `min_poll`, `notify_after` | unknown |
| Ponderación en el servidor de `gpia`, `regtime_ka`, `token`, SIM binding, `rc`, `rc2`, `jest_e2e`, `suma` | unknown |
| Significado de `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid` | unknown (solo literales) |
| Direccionamiento sucesor de `/v2/acverify*` | unknown |
| Función de `/v2/invite_preview` | unknown |
| Campos de `/v2/exist` `possible_migration`, `new_jid` | `possible_migration` no encontrado como string exacto en 2.27.2.2; `new_jid` no es una clave de registro |
| `RegAccountTransferRequestCodeMutation` | nombrada en las notas de 2.26.36.1, no encontrada en el smali ni en el catálogo de 2.27.2.2; unknown |
| `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` | nombres inferidos por el research archive, sin etiqueta de log en 2.26.49.6 ni 2.27.2.2; unknown |
| Mecánica de silent-auth (credencial TS.43, binding celular, timeouts) | mapa de 2.26.36.1; strings re-encontrados, mecanismo no re-leído |
| Completitud de la lista de métodos | valores de la hoja dirigida por el servidor de 2.26.41.6; adiciones en 2.27.2.2 no comprobadas |
| Si los campos push `enc_*` envuelven el OTP | unknown |
| Handshake push de Google y lado iOS APNS | cliente de terceros, no está en el APK, `inferred`, no ejercitado |
| Variables y campos de respuesta anidados de las operaciones mex | unknown (tipado Argo; raíces de la fuente de terceros) |
| Variables, respuesta y relación con el registro de `GetAccountEmailStateQuery` | unknown / inferred |
| Expansiones de "PAA" y "UNKU" | unknown |
| Orden de stanzas de chatd tras el registro | inferred de un cliente de terceros funcional, transporte nativo no leído |
| Código nativo de registro de `libwhatsapp.so` (ruta wamsys) | no leído para 2.27.2.2 |
| Business 2.27.2.2 | solo presencia de strings de bridge, paquete de claves y push; sin diff por endpoint contra consumer |
| Literales de claves de petición de `X/O52` por endpoint (agrupación en la sección 5) | agrupación a partir del research archive y de los nombres; no trazada por sitio de llamada |
