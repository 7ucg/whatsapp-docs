<!-- src-sha1: 2946b5c6110653ad155c895f737a90cae696d99c -->
# WhatsApp Seguridad de la Cuenta — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-22
**Alcance:** verificación de número telefónico en una cuenta existente (HTTP de registro `/v2/*`), métodos de segundo factor, PIN de verificación en dos pasos y correo de recuperación, contraseña de cuenta (envoltura `#PWD_WA`, dependencia del usuario canónico), código nativo OPAQUE / VOPRF y lo que realmente sirve, inicio de sesión y gestión de passkeys, dispositivos de confianza, recuperación de cuenta (intercambio de nonce del usuario canónico), cierre de sesión suave / vuelta a iniciar sesión, operaciones w:mex (doc_ids, variables, raíces de respuesta), feature flags, notas de Baileys

---

## 1. Qué es (técnicamente)

La "seguridad de la cuenta" en el cliente Android no es un solo subsistema. Son cinco mecanismos independientes superpuestos al flujo de registro por número telefónico. Todas las afirmaciones son análisis estático del APK decompilado; nada fue capturado en la red. Tier: **found** = leído en código o assets, **inferred** = deducido del código, **unknown** = no resuelto. Los nombres obfuscados son por build y fueron re-resueltos en 2.26.41.6; la re-verificación de 2.27.2.2 (sección 1.1) etiqueta en línea cada afirmación tocada.

| Mecanismo | Dónde se aplica | Credencial | Clases principales del cliente (2.26.41.6) |
|-----------|---------------------|------------|-------------------------------|
| Verificación telefónica (OTP) | HTTP de registro, `/v2/exist` → `/v2/code` → `/v2/register` | SMS / voz / flash / dispositivo antiguo / OTP por correo / autenticación silenciosa | `K49` (`RegistrationHttpManager`), `KotlinRegistrationBridge`, `AbstractC45307Jps` |
| Segundo factor en el registro | `/v2/register` razón `security_code`, luego `VerifyTwoFactorAuth` | PIN de 6 dígitos, contraseña de cuenta, OTP por correo | `VerifyTwoFactorAuth`, `EnumC43759JAu`, `HOZ` |
| Verificación en dos pasos (PIN + correo) | IQ `urn:xmpp:whatsapp:account` `<2fa>` | PIN de 6 dígitos, correo de recuperación opcional | `C1DP` (`TwoFactorAuthManager`), `C1DT` (`TwoFactorXmppMethods`) |
| Contraseña de cuenta | w:mex (`whatsapp-android-mex`, `whatsapp-android-www`) | 8-20 caracteres, letra + dígito | `PasswordRepository`, `PasswordServerApiImpl`, `CanonicalPasswordService` |
| Passkey (WebAuthn) | `/v2/passkey_auth` al iniciar sesión; IQ `passkey` o w:mex para gestión | passkey de la plataforma vía Credential Manager | `PasskeyServerApiImpl`, `PasskeyCreateFlow`, `PasskeyVerifier`, `K15` |
| Dispositivo de confianza | w:mex | registro del lado del servidor indexado por `ANDROID_ID` hasheado | `TrustedDevicesServerApiImpl`, `RegTrustedDeviceGraphQLHelper` |
| Cierre de sesión suave / vuelta a iniciar sesión | w:mex | ninguna (indicador de estado) | `LogoutManager`, `LogoutPushManager` |
| Recuperación de cuenta | w:mex, usuario canónico de Meta | envoltura RSA/AES de un secreto generado por el cliente | `AccountRecoveryManager` |

Dos puntos que definen todo el reporte:

- La máquina de estados OPAQUE en `libwhatsapp.so` está conectada a la contraseña del **respaldo cifrado de extremo a extremo** (manejadores `encb/*`), no a la contraseña de la cuenta (sección 6).
- La contraseña de cuenta en este build se crea y cambia mediante `XfbWaCreatePasswordMutation` / `XfbWaChangePasswordMutation` con una envoltura RSA/AES (`#PWD_WA:11`), y solo si la app posee credenciales de usuario canónico de Meta (sección 5).

### 1.1 Re-verificación de 2.27.2.2 (estática, nada probado)

Encabezado dejado en 2.26.41.6: solo las afirmaciones de abajo fueron re-verificadas contra el consumer 2.27.2.2 (árbol apktool, assets de persisted-id, deltas del research archive); todo lo demás está sin etiquetar y no fue re-verificado. Los ids de clase en este reporte (`K49`, `C1DP`, `HOZ`, ...) son de 2.26.41.6 y rotan por build; las clases con nombre (no obfuscadas) de la tabla de arriba siguen existiendo todas en 2.27.2.2 (found).

| Elemento | Resultado en 2.27.2.2 | Tier |
|------|-----------------|------|
| Cinco doc_ids de queries difieren de los valores de abajo (`HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse`); `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` también difieren | corregidos en el lugar en 2.3 / 2.4. Todos los demás ids de 2.3 / 2.4 / 6.4 no cambian en 2.27.2.2 (comparado con `whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json`) | found |
| Nuevas ops `GetAccountEmailStateQuery`, `GetAccountEmailsOptInQuery` | sección 2.5 | found (ids, forma); propósito inferred |
| La ruta de build `#PWD_WA:11` sigue presente; `#PWD_WAFFLE` lleva la versión `12` | secciones 3.6, 5.3 | found |
| `libvoprf-*.so` no tienen llamador Java de WhatsApp; los tokens ACS pasan por `libohai.so`; OPAQUE tiene un segundo stack de cliente (Vesta) | secciones 6.3-6.5 corregidas | found; vigencia de Vesta unknown |
| Los ids de flag 26215, 25565, 20409, 16591, 21638, 10452 / 10453 / 10461, 28809 siguen controlando las mismas clases por constante; 28755 y 30530 no re-resueltos | sección 11 | found / no re-verificado |
| Mensajes protobuf de seguridad de cuenta | sin entrada en el diff de proto 2.26.49.6 -> 2.27.2.2 (solo búsqueda por nombre) | found (ausencia por nombre) |

---

## 2. Transportes y catálogo de operaciones

### 2.1 Cuatro transportes

| Transporte | Usado para | Evidencia |
|-----------|----------|----------|
| HTTPS `/v2/<name>` (stack de registro) | verificación telefónica, segundo factor al iniciar sesión, aserción de passkey, confirmación de dispositivo | found: constantes de ruta en `AbstractC45307Jps` (sección 3.1) |
| IQ `xmlns="urn:xmpp:whatsapp:account"` | establecer, verificar y obtener PIN / correo; OTP de correo de cuenta; nombre de usuario, etc. | found |
| IQ `xmlns="passkey"` (smax ids 125, 126, 129) | inicio / fin / borrado de passkey heredado | found, controlado por los flags 10452 / 10453 / 10461 |
| IQ `xmlns="w:mex"` | todas las operaciones GraphQL de abajo | found |

### 2.2 Envoltura w:mex y origen del doc_id

Las variables se envían como JSON. Casi toda mutación envuelve sus campos en un objeto: el helper `AbstractC197058a0.A17(obj, vars)` almacena el objeto bajo la clave `input` (found). Excepciones: las dos mutaciones de contraseña `Xfb*` ponen `encrypted_password` bajo `data` (found); `PasskeyDeleteMutation` también usa `input` (vía `c16770ig.A00(obj, "input")`).

Los doc_ids no son literales en el código. El cliente envía el nombre de la operación más un nombre de configuración (`whatsapp-android-mex`, `whatsapp-android-www`, `whatsapp-android-facebook-schema`); el id numérico se lee de `assets/whatsapp-android-{mex,www,facebook-schema}_client_persist_ids.json` (found). Cada doc_id de abajo fue leído de esos assets en 2.26.41.6 y el nombre de la operación fue verificado contra un sitio de llamada. Ninguno es `tested`. Re-comparado con los assets de 2.27.2.2: los ids marcados "2.27.2.2" en las tablas cambiaron, todos los demás son idénticos (found).

### 2.3 Catálogo de operaciones (con sitios de llamada presentes)

Las variables están dentro de `input` salvo que se indique lo contrario. "Root" es el nombre del objeto de respuesta leído por el cliente.

| Operación | doc_id | Config | Variables | Root y campos leídos |
|-----------|--------|--------|-----------|----------------------|
| `HasPasswordQuery` | `25379221318423478` (2.27.2.2: `25386132944400003`) | mex | ninguna | `xwa2_has_password`: `has_password`, `upgrade_needed` |
| `DeletePasswordMutation` | `27247058691550586` | mex | ninguna | `xwa2_delete_password`: `success`, `twofa_auto_disabled`; error 409 significa "necesita correo" |
| `GetTwofaQuery` | `27608881388708005` (2.27.2.2: `27607098285573573`) | mex | `device_id` | `xwa2_get_twofa`: `twofa_enabled`, `twofa_methods[]{method,value,state}`, `is_device_trusted`, `latitude`, `longitude` (cambiado en la lectura de 2.27.2.2: el asset de wire-type Argo lista `twofa_methods{method}` e `is_device_trusted` para esta op; `twofa_enabled` pertenece a `GetRegMethodsInfoQuery`, así que trátese como no parte de esta respuesta) |
| `SetTwofaMutation` | `28092515560345874` | mex | `twofa_enabled` (bool), `device_id` | `xwa2_set_twofa`: `success`, `twofa_already_enabled`, `is_device_trusted` |
| `WaPasswordEncryptionKeyQuery` | `27318258844468227` | www | ninguna | `wa_password_encryption_key`: `public_key` (PEM), `key_id` |
| `XfbWaCreatePasswordMutation` | `36595298760118580` | www | `data.encrypted_password` (no bajo `input`) | `xfb_wa_create_password` (campos de éxito / error no resueltos) |
| `XfbWaChangePasswordMutation` | `27534818572826036` | www | `data.encrypted_password` | `xfb_wa_change_password` |
| `AddTrustedDeviceMutation` | `24522952587403287` | mex | `device_id`, `device_name` | `xwa2_add_trusted_device.list_of_trusted_device[]` |
| `UntrustTrustedDeviceMutation` | `26574930682133620` | mex | `device_id`, `reason` (`"REREG"` en la única llamada) | root no resuelto |
| `DeleteTrustedDeviceMutation` | `33867503889559538` | mex | `device_id` | `xwa2_delete_trusted_device` (bool) |
| `GetTrustedDevicesQuery` | `27391232653862770` (2.27.2.2: `27153479274308570`) | mex | `device_id` | `xwa2_get_trusted_devices.list_of_trusted_device[]`: `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` |
| `WhatsappTrustedDeviceRegistration` | `27335489319457030` | facebook-schema | `client_mutation_id`, `payment_type="TRUST_BINDING"`, `platform_trust_token`, `actor_id` / `logging_id` / `product_id` nulos | enlace de confianza de pagos (`RunnableC53437NtS`), no el dispositivo de confianza de inicio de sesión |
| `RegistrationPasskeyStartRegisterMutation` | `25415371271434748` | mex | ninguna | `xwa2_passkey_start_register.credential_create` (string) |
| `RegistrationPasskeyFinishRegisterMutation` | `24611221275218156` | mex | `credential`, `key_attestation` | `xwa2_passkey_finish_register` (bool) |
| `RegistrationPasskeyEnableMutation` | `25147880151540247` | mex | `credential` | `xwa2_passkey_enable` (bool) |
| `RegistrationPasskeyClear` | `25111972538494859` | mex | ninguna | `xwa2_passkey_clear` (bool) |
| `RegistrationPasskeyUpdateClientEncryptionStatusMutation` | `24866837389649930` | mex | `credential`, `status` (true) | `xwa2_passkey_update_client_encryption_status` (bool) |
| `PasskeyListExistResponseQuery` | `26930537423220681` (2.27.2.2: `29302342196118997`) | mex | ninguna | `xwa2_passkey_exist_v2`: `result`, `uuid`, `passkeys[]{credential,create_ts_s,used_ts_s,password_manager,aaguid,usecases,is_disabled}` |
| `PasskeyDeleteMutation` | `25225683640428243` | mex | `credential_ids` (lista) | `xwa2_passkey_delete.credential_ids` |
| `AccountLoginMutation` | `27298465499757127` | mex | `phone_number` (string de JID crudo) | no leído |
| `AccountLogoutMutation` | `26863447609979194` | mex | `enabled_biometric` (bool), `phone_number` | no leído; timeout del cliente de 5 s |
| `WWWTriggerAcountRecovery` | `24896267680055094` | mex | `nonce_encryption_key` (PEM en base64), `use_case`, `registration_trace_id`, `request_id` | el nonce se entrega por notificación (sección 9) |
| `WWWExchangeNonceForAccessToken` | `25727187160203620` | mex | `nonce`, `use_case`, `encrypted_password`, `request_id`, `registration_trace_id` | token de acceso |
| `WWWGetNonceForCompanionDevice` | `24635485196143064` | mex | `fbid`, `nonce_encryption_key`, `encrypted_password`, `request_id`, `registration_trace_id` | usuario canónico de dispositivo vinculado |
| `RegAccountTransferVerifyTokenMutation` | `7580940708621318` | mex | `token` | verificación de OTP de transferencia de cuenta, timeout de 60 s |
| `ValidateVerifierConfidence` | `25879669248324812` | mex | `authResponse` (base64) | ping de confianza de autoconf |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationDynamicUpsellShown` | `24265038133175291` / `32273353145641323` / `25435755019399064` (cambiados desde 2.26.41.6, rotados en 2.26.45.10 y sin cambios en 2.27.2.2: `7568663459923361` / `28809288025418238`; `RegistrationDynamicUpsellShown` sin cambios) | mex | shown: `input="PASSKEYS"` (string) | programación de upsell de registro |

### 2.4 Operaciones presentes en los assets sin sitio de llamada en este build

Buscadas en `java_src` y smali por nombre; sin referencia (found). Sus variables y respuestas son desconocidas.

| Operación | doc_id |
|-----------|--------|
| `SetPasswordMutation` | `33855141324134176` |
| `CheckPasswordMutation` | `26881928138061632` |
| `PasskeyExistResponseQuery` | `25188064727509430` (2.27.2.2: `29959071793682838`) |
| `PasskeyRequestChallengeMutation` | `26311497405176139` |
| `PasskeyVerifyChallengeMutation` | `26876394218624479` |
| `RegistrationPasskeyDisableMutation` | `27775237998742831` |

Re-verificado en 2.27.2.2: ninguno de estos seis nombres (ni `WaAcsGetConfig` / `WaAcsIssueCredentials`, sección 6.4) aparece en el árbol smali, así que el estado sin sitio de llamada se mantiene (found; uso reflectivo o dirigido por Argo no excluible).

En 2.26.41.6 un inicio de sesión con passkey no usa las mutaciones de solicitud / verificación; usa `/v2/passkey_auth` (sección 7.1). Las operaciones de passkey de Pagos (`PaymentsPasskey*`) y de Brasil (`BrPasskey*`) son superficies separadas y no están cubiertas.

### 2.5 Nuevo en 2.27.2.2

| Operación | doc_id | Config | Forma (asset de wire-type Argo) | Notas |
|-----------|--------|--------|------------------------------|-------|
| `GetAccountEmailStateQuery` | `40577184611896434` | mex | root `xwa2_get_reg_methods_info` -> `email` -> `has_email`; enum `XWA2EmailVerificationState` | no está en el catálogo 2.26.49.6 (found). El llamador es la insignia de ajustes del correo de cuenta (fetch de "requiere atención", `AccountEmailBadgeManager`, clase del sitio de llamada `X/5OF`, específica del build); el propósito "estado del correo de recuperación" es inferred; respuesta en vivo desconocida |
| `GetAccountEmailsOptInQuery` | `39843909978589355` | mex | root `xwa2_get_account_emails_opt_in` -> `opted_in` | mismo bloque Argo; string presente en `X/Cdg` (específica del build); variables y disparador no trazados |

La relación con el correo de recuperación del PIN (sección 4) no está establecida: estas son lecturas w:mex, el correo del PIN usa el IQ `<2fa>`.

---

## 3. Verificación de número telefónico en una cuenta existente

### 3.1 Stack de registro y endpoints

`K49` (`RegistrationHttpManager`) construye solicitudes y analiza resultados. Existen dos stacks HTTP: el puente de Kotlin (`KotlinRegistrationBridge`, `RetryingHttpClient`) y un cliente nativo `wamsys` alcanzado a través de `AbstractC45509Jtc` y `JniBridge.jvidispatch*`. El selector `K49.A0b` devuelve verdadero si la config 24762 o el flag **24763** está activo (found); las etiquetas de log terminan en `/kotlin` o `/wamsys`.

Las rutas están obfuscadas con XOR 0x12 en `AbstractC45307Jps` y se decodifican a (found):

| Ruta | Función de Kotlin | Campos enviados (además de campos de dispositivo / e2e) |
|------|-----------------|------------------------------------------|
| `/v2/exist` | `performSameDeviceCheck` / `checkIfExists` | `lg`, `cc`, `in`, `foa_backup_token`, `client_capabilities`, `advertising_id`, `context`, `id`, `backup_token` |
| `/v2/challenge` | `challengeRequest` | desafío de inicio de sesión; respuesta `login`, `challenge`, `retry_after` |
| `/v2/code` | `generateAuthCode` | `token`, `method`, `context`, `advertising_id`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message` |
| `/v2/register` | `registerPhoneNumber` | `code`, `auth_response` (bytes), `method`, `context`, `advertising_id`, más entradas de mapa como `security_code`, `reset`, `wipe_token`, `cred_token` |
| `/v2/security` | `verifySecurityCode` | `code`, `reset`, `wipe_token` (ruta heredada, flag 26215 desactivado) |
| `/v2/passkey_auth` | `passkeyAuth` | `lg`, `context`, `credential` (resultado de la aserción) |
| `/v2/device_logout_send`, `/v2/device_logout_fetch` | `sendAccountDefenceDeviceConfirmation`, `fetchAccountDefenceDeviceConfirmation` | `token` |
| `/v2/wfs` | `wfsAuth` | autenticación SSO de Meta ("WFS"), respuesta `login`, `wa_ac_machine_id`, `lid` |
| `/v2/consent`, `/v2/client_log`, `/v2/pre_pn_client_log`, `/v2/autoconf`, `/v2/autoconf_verifier`, `/v2/invite_preview`, `/v2/reg_onboard_abprop` | consentimiento, logs de funnel, verificación silenciosa, propiedades AB | no específicos de seguridad |

### 3.2 Pasos

| # | Paso | Evidencia |
|---|------|----------|
| 1 | `/v2/exist` devuelve el estado de la cuenta: qué métodos de OTP son elegibles, tiempos de espera, `second_factor_methods`, `is_device_trusted`, `passkey_auth_challenge`, `password_eligible`, estado de wipe | found (3.3) |
| 2 | Si `passkey_auth_challenge` está presente y no expiró, se ofrece el inicio de sesión con passkey (sección 7.1) | found |
| 3 | El usuario elige un método; `/v2/code` con `method` | found |
| 4 | El usuario escribe el OTP; `/v2/register` con `code` y `method` | found |
| 5 | `status=ok` termina el registro (se leen `login`, `lid`, `ent_access_token`, `ent_canonical_fbid` del resultado). `status=fail` con una razón (3.5) | found |
| 6 | La razón `security_code` significa que la cuenta tiene un segundo factor: `VerifyTwoFactorAuth` recoge PIN, contraseña u OTP de correo y llama a `/v2/register` otra vez (3.6) | nombre de razón found; navegación inferred |
| 7 | Tras el éxito: `RegisterName`, registro de dispositivo de confianza (sección 8), upsell de passkey (sección 7.2) | found |

Una "cuenta existente" no es una API separada: el servidor responde `/v2/exist` y `/v2/register` para un número que ya tiene una cuenta con el mismo vocabulario de status / reason. Campos como `possible_migration`, `need_chat_restore_pn_verify`, `acc_tr_eligible` (transferencia de cuenta) y `wa_old_eligible` (verificar vía el teléfono antiguo) muestran que el servidor dirige los flujos de cuenta existente a través de las mismas dos llamadas (campos found, significado inferred a partir de los nombres).

### 3.3 Campos de respuesta de `/v2/exist` leídos por el cliente

| Campo | Tipo | Uso |
|-------|------|-----|
| `status` (`ok`/`fail`), `reason` | string | resultado |
| `login`, `lid` | string | identificadores de cuenta devueltos al cliente (consumidor no trazado) |
| `is_device_trusted` | bool | almacenado como `pref_is_device_trusted`; oculta la casilla de dispositivo de confianza |
| `second_factor_methods` | arreglo de strings | almacenado como `pref_second_factor_methods`; los valores son strings de wire de `EnumC43759JAu` |
| `passkey_auth_challenge`, `passkey_credential` | string | el desafío se almacena como `reg_passkey_auth_challenge` con una marca de tiempo; indicio del id de credencial |
| `password_eligible` | int | elegibilidad para upsell de contraseña |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `retry_after` | string | tiempos de espera por canal |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` | int | longitud esperada del código |
| `email_otp_eligible`, `wa_old_eligible`, `silent_auth_eligible`, `carrier_silent_auth_eligible`, `send_sms_eligible`, `acc_tr_eligible` | int | elegibilidad de método |
| `email`, `wa_old_device_name` | string | correo enmascarado / etiqueta de dispositivo antiguo (enmascaramiento no verificado) |
| `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `server_time` | mixto | flujo de PIN olvidado (3.7) |
| `fallback_methods`, `recommended_method`, `num_visible_dbs_methods` | arreglo / int | orden de la UI |
| `ent_access_token`, `ent_canonical_fbid` (en `/v2/register`) | string | credenciales de usuario canónico de Meta |
| `violation_type`, `violated_policy`, `appeal_token`, `in_app_ban_appeal`, `version_upgrade`, `custom_block_screen` | mixto | pantallas de ban / actualización (ver reporte de bans) |

### 3.4 Métodos de OTP

La hoja de solicitud de código impulsada por el servidor (`RequestServerDrivenOtpCodeBottomSheetFragment`, `C46760Kbq`) ofrece estos strings de `method` (found): `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`. `silent_auth` y `account transfer` tienen sus propios campos de elegibilidad.

### 3.5 Razones de fallo de `/v2/register` (parser en `KotlinRegistrationBridge`)

| `reason` | Significado (found: nombre; significado inferred) |
|----------|-----------------------------------------|
| `incorrect` | código o PIN incorrecto |
| `security_code` | se requiere segundo factor |
| `second_code`, `device_confirm_or_second_code` | se requiere segundo factor o confirmación de dispositivo |
| `too_many_guesses`, `guessed_too_fast` | límite de tasa en intentos; se devuelve `guess_wait` |
| `stale`, `mismatch`, `missing`, `format_wrong` | código expirado / no coincide / ausente / malformado |
| `sms_required` | debe verificar vía SMS |
| `blocked`, `not_allowed`, `limited_release` | banneado, no permitido, puerta de lanzamiento |
| `temporarily_unavailable` | transitorio |
| `challenge` | se requiere una ronda de desafío (`/v2/challenge`) |
| `reset_too_soon` | restablecimiento de PIN olvidado solicitado demasiado pronto |
| `consent`, `consent_parent_linking_already_registered` | pantallas de consentimiento |

### 3.6 Métodos de segundo factor

`EnumC43759JAu` (found): `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`. Con el flag **28755** la pantalla se guía por `second_factor_methods` ("2FA dinámico", string de contexto `twofac_dynamic`), y "verificar de otra forma" abre `Dynamic2faMethodSelectionBottomSheet`.

`K49.A0o` (`verifySecurityCode`):

| Condición | Wire |
|-----------|------|
| flag 26215 desactivado | heredado: `/v2/security` con `code` (y `reset`, `wipe_token` al restablecer) |
| flag 26215 activado, método distinto de `password` | `/v2/register` con `security_code` = secreto en claro en el mapa de la solicitud, `method` |
| flag 26215 activado, método `password` | la contraseña se cifra primero mediante `HOZ.A08` en `#PWD_WA:11:<epoch>:<blob>` (sección 5.3; 2.27.2.2: misma ruta de build, clases renombradas a `X/H33` / `X/HE6` / `X/Ogr`, gate 26215 = `0x6667` probado en el repositorio de registro `X/O52`); el blob se envía en la posición `code` de `/v2/register`; si el cifrado falla, el QPL reporta `PASSWORD_ENCRYPT_FAILED` |

La clave para la envoltura proviene de `WaPasswordEncryptionKeyQuery` vía `CanonicalPasswordService.A04(..., true)` (llamado desde `C47204KjV`, found). Qué campo de la solicitud exacto lleva el blob en el wire fue leído del orden de argumentos del constructor, no de una solicitud capturada (inferred).

### 3.7 PIN olvidado, wipe y restablecimiento por correo

`/v2/exist` o `/v2/register` pueden devolver `reset_method`, `wipe_type` (`offline` o `full`), `wipe_wait` (segundos), `wipe_token`, `wipe_expiry_time`, `server_time` (found). `VerifyTwoFactorAuth.A03` mapea esto a cuatro estados (found): 0 no permitido, 1 en cooldown ("0_7 días, offline_info"), 2 `offline` ("7_30"), 3 `full` ("más de 30"). La llamada de restablecimiento envía `reset=<mode>` y `wipe_token`; `wipe_full` y `wipe_offline` son métodos de segundo factor (3.6). Qué borra el servidor en un wipe `offline` vs `full` es desconocido.

---

## 4. Verificación en dos pasos (PIN) y correo de recuperación

### 4.1 Estado del cliente

`C1DP` (`TwoFactorAuthManager`) mantiene el PIN localmente (found): pref `two_factor_auth_code`, opcionalmente cifrado (`two_factor_auth_using_encryption`, descifrado por `C1DP.A01` a través de un helper de keystore). Se usa para un recordatorio periódico de "verifica tu PIN": intervalos de aviso de 6 h, 12 h, 1 d, 1 d, 3 d, 7 d (`C1DP.A0I`, prefs `two_factor_auth_nag_time`, `two_factor_auth_nag_interval`). Otras prefs: `two_factor_auth_email_set`, `two_factor_auth_dynamic_validated`, `two_factor_auth_last_code_correctness`, `pref_2fa_{sms,voice,flash,email_otp}_wait_time`.

### 4.2 Stanzas IQ (`xmlns="urn:xmpp:whatsapp:account"`, timeout de 32 s)

| Acción | Stanza | Respuesta leída | Clase |
|--------|--------|---------------|-------|
| Obtener estado (smax 114) | `type=get` `<2fa/>` | `<2fa>`: el hijo `code` presente significa PIN establecido; el hijo `email` presente establece `two_factor_auth_email_set` | `C1DT.A00`, `C28896Cgx` |
| Establecer PIN / correo | `type=set` `<2fa><code>PIN</code><email>addr</email></2fa>` (cada hijo opcional) | el éxito escribe prefs; código de error + texto a los listeners | `C1DP.A07`, `C28899Ch0` |
| Verificar PIN | `type=get` `<2fa><code>PIN</code></2fa>` | `<2fa>` que contiene `code` significa correcto | ruta de `VerifyTwoFactorAuthCodeDialogFragment`, `HandlerC25225AtN` |

El PIN tiene 6 dígitos (`SetCodeFragment`, verificación de longitud `== 6`). Establecer es tipo 1, confirmar es tipo 2. `Fetch2FAEmailStatusJob` relee el estado (32 s) para ver si el correo fue verificado. Si el servidor devuelve más que los hijos `code` / `email` es desconocido.

### 4.3 OTP de correo de cuenta (separado de `<2fa><email>`)

`C31107Dfz` construye, `KRB` analiza (prefijo de log `EmailVerificationXmppMethods`):

| Paso | Stanza | Respuesta |
|------|--------|---------|
| solicitar OTP | `type=set` `<verify_email><lg/><lc/></verify_email>` (idioma / localización, 2-3 caracteres) | `verify_email.wait_time` |
| verificar OTP | `type=get` `<verify_email><code>NNNNNN</code></verify_email>` (6 caracteres) | `verify_email.code_match` (`true`/`false`), `wait_time` |

La dirección de correo en sí no está en estas stanzas (se establece antes, ruta no trazada). Usado por `VerifyEmailActivity` y el segundo factor `email_otp`.

### 4.4 PIN versus contraseña versus GetTwofa

`GetTwofaQuery` devuelve `twofa_methods[]{method,value,state}`. `PasswordUpsellEligibility` verifica los strings `password` y `pin` en esa lista (found). `SetTwofaMutation` se llama solo después de crear una contraseña, en modo best effort, con el id de dispositivo hasheado (sección 5.2); `twofa_auto_enabled` / `twofa_auto_disabled` son las flags de resultado. El PIN en sí nunca se envía vía w:mex.

---

## 5. Contraseña de cuenta

### 5.1 Entidades

| Entidad | Rol |
|--------|------|
| `PasswordRepository` | orquestación: `setPassword`, `getTwofa`, id de dispositivo (`computeDeviceId`) |
| `PasswordServerApiImpl` | `HasPasswordQuery`, `DeletePasswordMutation`, `GetTwofaQuery`, `SetTwofaMutation` |
| `CanonicalPasswordService` | obtención de clave, `A03` crear, `A02` cambiar (mutaciones `Xfb*`, esquema `whatsapp-android-www`) |
| `HOZ` | cifrado de envoltura (`A08` → `#PWD_WA:11`) |
| `PasswordCredentialManager` | guarda la credencial en el Credential Manager de Android (`saveCredential`, se omite sin un número E.164) |
| UI | `CreatePasswordActivity`, `ReplacePinWithPasswordActivity`, `PasswordUpgradeFragment`, `SettingsPassword`, `TrustThisDeviceActivity` |

### 5.2 Establecer / cambiar / eliminar

`PasswordRepository.setPassword` primero necesita credenciales canónicas; sin ellas falla con "No canonical credentials available to set password" (found). Así, la contraseña se adjunta al usuario canónico de Meta, no solo al número de WhatsApp.

```
setPassword(pw, isChange, enableTwofa)
  isChange  -> CanonicalPasswordService.A02  XfbWaChangePasswordMutation
  !isChange -> CanonicalPasswordService.A03  XfbWaCreatePasswordMutation
               then, if enableTwofa: GetTwofa/SetTwofa best effort (device_id = base64(SHA-256(ANDROID_ID)))
each: A04 = key fetch (WaPasswordEncryptionKeyQuery) + HOZ.A08 -> data.encrypted_password
```

`device_id` es `K2M.A01(android_id)` = Base64 (flag 2, sin wrap) del SHA-256 de `Settings.Secure.ANDROID_ID` (found). Eliminar no envía variables; un código estilo HTTP 409 se mapea a un resultado "bloqueado, necesita correo" (found). Reglas locales en `CreatePasswordActivity`: longitud de 8 a 20, al menos una letra y un dígito, la confirmación debe coincidir (found).

### 5.3 Envoltura `#PWD_WA:11` (`HOZ.A02` / `A08`)

```
epoch   = current time in seconds
aesKey  = random 32 B (AES-256)         iv = random 12 B
ct||tag = AES-GCM(aesKey, iv, utf8(secret))    // no AAD on this path
wrapped = RSA/ECB/PKCS1Padding(serverPublicKey, aesKey)
blob    = 0x01 | key_id(1 B) | iv(12) | len(wrapped) as uint16 LE | wrapped | tag(16) | ct
out     = "#PWD_WA:11:" + epoch + ":" + base64(blob, URL_SAFE | NO_WRAP | NO_PADDING)
```

`key_id` debe ser de 1 a 255 (`CanonicalPasswordService.A01`). La clave RSA se analiza desde el PEM como SPKI X.509; la ruta PKCS1 no verifica el tamaño del módulo (la prueba de ≥ 4096 bits existe solo en `HOZ.A06`, una variante OAEP diferente). La misma envoltura se usa en tres lugares (found): segundo factor de registro (3.6), creación / cambio canónico (5.2), y recuperación (`exchangeNonce`, sección 9, envuelto en JSON `{version:1,timestamp,password}`).

Otras variantes en `HOZ` (no `#PWD_WA:11`): `A03` y `A06` usan RSA-OAEP-SHA-256 con IV cero y AAD (la ruta SSO de Waffle escribe `#PWD_WAFFLE` en `C40069Hd8` / `C40090HdT`). (2.27.2.2: el string de Waffle es `#PWD_WAFFLE` con versión `12` (`#PWD_WAFFLE:12:<ts>:...`, en `X/A4l` y `X/ZcH`) y `RSA/ECB/OAEPWithSHA-256AndMGF1Padding` está en `X/H33`; found como strings, semántica no decompilada, "blob de contraseña ligado a WAFFLE" es inferred.)

---

## 6. OPAQUE, VOPRF y la criptografía nativa

### 6.1 Qué está presente

| Elemento | Dónde | Tier |
|------|-------|------|
| `WESOpaqueClientRegistrationStartResult` (.rodata `0xaebae`), `...LoginStartResult` (`0xaebd5`), `...RegistrationFinishResult` (`0xaeda9`), `...LoginFinishResult` (`0xaedd1`), `...RegistrationState` (`0x115042`), `...LoginState` (`0x115072`) | strings de `libwhatsapp.so` | found |
| `OPAQUE_PBKDF2_SALT` (`0x17e129`), `VOPRF06-HashToGroup-` (`0x19465a`), `VOPRF06-Finalize-` (`0x19466f`) | strings de `libwhatsapp.so` | found |
| `org/whispersystems/curve25519/NativeVOPRFExtension` | misma lib; la clase Java tiene `nativeBlind`, `nativeUnBlind`, `nativePcdBlind` | found |
| `libvoprf-ed25519.so`, `libvoprf-ristretto.so` | libs separadas, exportan solo `JNI_OnLoad`; wrappers Java `com.facebook.privacy.acs.VoprfEd25519` / `VoprfRistretto` | found |
| (2.27.2.2) todo lo anterior re-confirmado: `strings` sobre el `libwhatsapp.so` de 2.27.2.2 (los bytes difieren de 2.26.41.6) lista los seis tipos `WESOpaque*`, ambas etiquetas `VOPRF06-*` y `OPAQUE_PBKDF2_SALT`; `librust.so` también lleva strings opaque; los `libvoprf-*.so` son idénticos byte a byte a 2.26.49.6 salvo la nota build-id (17280 / 16632 B) y no contienen strings `VOPRF06` / `WESOpaque`. Existe un segundo stack de cliente OPAQUE: `com/facebook/vesta/VestaClient` -> `libvesta_client_jni.so` -> `opaque-ke` vendorizado en `librust.so` | found; cuál stack sirve un inicio de sesión real con contraseña es unknown |

### 6.2 Funciones que referencian los strings (arm64, vaddr)

Las direcciones y nombres de función de abajo son del `libwhatsapp.so` de 2.26.41.6; esa librería cambió en 2.27.2.2 y las funciones no fueron re-ubicadas (no re-verificado). La verificación cruzada de la decompilación 2.26.49.6 sitúa el cliente OPAQUE dentro de `libwhatsapp.so` con su propio hash-to-group / finalize VOPRF-06 y un KSF PBKDF2-HMAC-SHA512 que usa el literal `OPAQUE_PBKDF2_SALT` (found); el diseño de KE1/KE2/KE3, el id del conjunto de cifrado y la variante de AKE siguen unknown (no re-decompilado para 2.27.2.2).

| Función | Tamaño | Contenido | Tier |
|----------|------|---------|------|
| `fcn.0075a1c0` | 644 B | referencia `VOPRF06-HashToGroup-`; init de SHA-512 de mbedTLS / update ×6 / finish, luego una segunda pasada SHA-512 | found |
| `fcn.0075b550` | 712 B | referencia `VOPRF06-Finalize-` y `OPAQUE_PBKDF2_SALT`; SHA-512 sobre la transcripción de finalización, luego `mbedtls_pkcs5_pbkdf2_hmac` | found |
| `fcn.0075a618`, `fcn.0075ad40` | - | ambas llaman a `fcn.0075b550`, luego `mbedtls_hkdf_extract` + tres `mbedtls_hkdf_expand` (tipo md `0xb`) | found |
| `fcn.0075a0d4` | - | llama a `fcn.0075a1c0` | found |

Llamada PBKDF2 en `fcn.0075b550` (desensamblado): longitud de contraseña `0x40` (64 B, la salida del OPRF), longitud de salt `0x12` = 18 = longitud de la etiqueta `OPAQUE_PBKDF2_SALT` y el buffer se inicializa desde esa etiqueta, longitud derivada `0x40`, cuenta de iteraciones pasada por el llamador (no una constante en esta función), tipo md `0xb`. El tipo md `0xb` equivale a SHA-512 en la numeración de mbedTLS 3.6 (inferred a partir del valor del enum y las longitudes de 64 bytes). Entonces la salida del OPRF alimenta PBKDF2-HMAC-SHA-512 con la etiqueta ASCII como salt (found para la forma de la llamada, inferred para el hash).

Los roles de las funciones (blind, finalize, registration-finish, login-finish) son inferred a partir de la forma de la llamada. El grupo / conjunto de cifrado (curva, id añadido a los prefijos `VOPRF06-`), los diseños de bytes de KE1 / KE2 / KE3, los contenidos del envelope y la variante de AKE son **unknown**; el código nativo se leyó como desensamblado de las funciones citadas, no decompilado.

### 6.3 Quién lo llama: el respaldo cifrado, no la contraseña de la cuenta

El punto de entrada Java para la máquina de estados es el protocolo de respaldo cifrado (prefijo de log `encb/`):

| Clase | Rol (found) |
|-------|--------------|
| `EncBackupViewModel` | crea `C61447Rhg` (manejador de login) con el string de contraseña de respaldo del usuario |
| `AbstractC62498S8e` | envía los IQ `sendInitRegIq`, `sendBeginRegIq`, `sendFinishRegIq`, `sendInitLoginIq`, `finishLoginOnSuccess`, `sendDeleteAccountIq` (`EncryptedBackupProtocolHelper`) |
| `C62510S8q` (smali `X/S8q`) | manejador de respuesta; `jvidispatchOOO(0xb, password, ...)` devuelve el estado de login (`Rtz`), `jvidispatchOO(0x20, state)` el siguiente mensaje |
| `C62511S8r` | respuesta de begin-login: verifica `l2` con `l2_sig` y `ed_pub` (Ed25519), lee `count`, `backoff`, `max_attempts`, luego `jvidispatchOIOOO(1, 100000L, state, ...)` |
| `RunnableC29321Co8` | finish-login: `jvidispatchOIOO(1, 100000L, state, ...)`, lee los campos del modelo, descifra con AES-GCM la clave de respaldo, construye el proto `C25803BBm` (`backupKeyData_`, `r3_`, `opaqueChallenge_`, `transcript_`) |

`100000` se pasa a las llamadas nativas de finalización tanto en registro como en login (found). Es el posible contador de iteraciones de PBKDF2 (inferred: la función nativa lo toma como parámetro). Que estos índices de `jvidispatch` caen en el código `WESOpaque*` es inferred a partir de los argumentos (string de contraseña entrante, objetos de estado entre llamadas, campos `l2` / `r3`) y de la ausencia de cualquier otro consumidor; ningún nombre de símbolo Java menciona OPAQUE. El código de contraseña de cuenta (sección 5) nunca los toca.

### 6.4 El otro VOPRF: tokens ACS de Meta

`NativeVOPRFExtension` y `libvoprf-ed25519.so` tienen consumidores Java `C1N9` (`ACSTokenProviderImpl`, prefijo de log `ACSToken/`) y `KYL` (cambiado en 2.26.49.6 / 2.27.2.2: `libvoprf-ed25519.so` / `libvoprf-ristretto.so` no tienen llamador de WhatsApp; las únicas clases que los cargan son sus propios wrappers `com.facebook.privacy.acs.Voprf*`, que nada referencia. El código `ACSToken/` ahora está en `X/Z7B`, `X/ZlY`, `X/ZmM` y usa `com.whatsapp.infra.acs.VoprfEd25519`, que carga `libohai`; `NativeVOPRFExtension` de libsignal (`libcurve25519.so`, sin strings `VOPRF06`) hace el blind / unblind de ACS. Uso reflectivo de las libs voprf no excluido; found): factor de blinding, token blindeado firmado, prueba DLEQ, unblind, secreto compartido (found los strings `blinding_factor_string`, `shared_secret_string`, `ACSToken/processSignedBlindedToken`). Las operaciones correspondientes en los assets son `WaAcsGetConfig` (`27388182297440754`) y `WaAcsIssueCredentials` (`26645395115100537`); ninguno de los nombres aparece en el código, así que el transporte de la solicitud del token no está trazado. Este es un token de credencial anónima y no un inicio de sesión con contraseña.

#### 6.4a Álgebra nativa de `libvoprf-ed25519.so`: VOPRF de blinding aditivo sobre Ed25519 (decompilación nativa: 2.26.36.1, found)

(2.27.2.2: la librería es idéntica byte a byte al build 2.26.49.6 salvo la nota build-id de 20 bytes, así que todo lo de abajo se mantiene por identidad de bytes; found. Las direcciones `FUN_` son de la corrida de Ghidra de 2.26.36.1; el volcado de 2.26.49.6 nombra los puntos de entrada JNI `FUN_00102004` (blind), `FUN_00102184` (unblind), `FUN_00102388` (computeSharedSecret), `FUN_001024e8` (unblindBatched), `FUN_00102714` (verify).)

La §6.4 de arriba nombra la librería solo por sus strings de export JNI y el wrapper Java. La decompilación con Ghidra del `.so` ARM64 (enlazado a través del puente JNI `libfbandroid_java_com_facebook_privacy_acs_jni_jni-bridge-helpers.so`, exportaciones `initVoprfBuffer`, `blind`/`cleanUpBlind`, `unblind`/`cleanUpUnblind`, `unblindBatched`, `computeSharedSecret`/`cleanUpComputeSharedSecret`, `verifyEd25519`) da el grupo y la aritmética que realmente ejecuta:

| Primitiva | Función(es) | Tier |
|-----------|-------------|------|
| Grupo: Ed25519, variante noclamp | `crypto_scalarmult_ed25519_noclamp`, `crypto_scalarmult_ed25519_base_noclamp`, `crypto_core_ed25519_{add,sub,is_valid_point,scalar_random,scalar_reduce,from_uniform}` | found |
| Hash | `crypto_hash_sha512` | found |
| Hash-a-curva | Elligator2, vía `crypto_core_ed25519_from_uniform` sobre un digest SHA-512 de 64 bytes | found |

`blind(msg)` — `FUN_00106dc8` (found, decompilado):
1. `r = crypto_core_ed25519_scalar_random()` — escalar de blinding de 32 bytes (argumento de salida).
2. `B = crypto_scalarmult_ed25519_base_noclamp(r)` = `r·G`.
3. `h = crypto_hash_sha512(msg)` (64 B).
4. `H = crypto_core_ed25519_from_uniform(h)` — mapa Elligator2 de `h` a un punto Ed25519.
5. `blinded = crypto_core_ed25519_add(H, B)` → **`blinded = HashToPoint(SHA512(msg)) + r·G`**.

Este es un blinding **aditivo** (`H + r·G`), no el `r·HashToPoint(msg)` multiplicativo que usan los conjuntos de cifrado VOPRF estilo RFC 9497. Verificaciones de longitud de 32 bytes protegen el escalar/punto; los strings de fallo `"Blinded message doesn't represent a point on Ed25519 curve"` y `"Failed to add hashedMessagePoint to blindingFactor"` confirman el paso de suma de puntos.

`computeSharedSecret(...)` — `FUN_0010689c` (found, parcial): toma la respuesta evaluada del servidor más el escalar de blinding/material de clave almacenado, asigna un buffer de salida de 0x40 (64 bytes), y deriva el secreto compartido con SHA-512 tras remover el término de blinding `r·G`. El secreto compartido basado en SHA-512 de 64 bytes es found; el álgebra exacta de unblind y cualquier etiqueta de KDF/separación de dominio en el paso de finalización no se transcribieron completamente de la decompilación (unknown). (Corregido por la re-derivación de 2.26.49.6, sin cambios en 2.27.2.2: `computeSharedSecret` = `SHA-512(message || unblindedSignature)` escrito en un buffer de 64 bytes provisto por el llamador, no asignado con malloc; unblind es `Z - bf*Y`; el desafío DLEQ de prueba única es `SHA-512(G||Y||M||Z||t2||t3)` sin etiquetas; el contexto DLEQ por lotes es `"OPRFV1-" 0x01 "-ed25519-SHA512"`; `verify` = `crypto_sign_verify_detached`; found.)

Esto profundiza solo la descripción de ACS de la §6.4, no la cuestión de OPAQUE de la contraseña de cuenta: la librería hermana `libvoprf-ristretto.so` no fue decompilada en 2.26.36.1, así que si ejecuta la misma construcción aditiva sobre Ed25519 o un conjunto diferente (p. ej. multiplicativo estándar) era desconocido (cambiado en 2.26.49.6, idéntica byte a byte en 2.27.2.2: `blind = ristretto255_from_hash(SHA-512(msg)) + r*B`, también aditivo, con ctx `"OPRFV1-" 0x01 "-ristretto255-SHA512"`; found); qué librería VOPRF llama realmente la máquina de estados OPAQUE de §6.1-§6.3 — esta ruta ACS de Ed25519 vs. la ruta VOPRF06 de libsignal implicada por las etiquetas de string `VOPRF06-*` en §6.2 — sigue sin resolverse, como ya indican §6.5 y §16. Nada aquí proviene de captura de tráfico ni de Frida; es decompilación estática únicamente del `.so` distribuido.

### 6.5 Qué significa esto para el "inicio de sesión con contraseña"

| Afirmación | Estado en 2.26.41.6 (re-verificación 2.27.2.2 anotada en línea) |
|-------|---------------------|
| El inicio de sesión con contraseña de cuenta usa OPAQUE | no respaldado por el código: la contraseña se envía como una envoltura RSA/AES (`#PWD_WA:11`), no se construye ningún mensaje OPAQUE en las rutas leídas; `SetPasswordMutation` y `CheckPasswordMutation` no tienen sitio de llamada |
| Existe un cliente OPAQUE nativo | found (sigue presente en 2.27.2.2; más el stack Vesta / `opaque-ke`, sección 6.1) |
| Sirve a la contraseña del respaldo cifrado | found (llamador Java), el enlace a los símbolos nativos es inferred. 2.27.2.2: los manejadores `encb/` (`EncBackupViewModel`, `sendBeginRegIq`) y los llamadores `jvidispatchOOO` siguen existiendo (ids de clase rotados: p. ej. `X/Hrs`, `X/IZ2`, `X/Zez`); enlace sin cambios por forma de argumentos |
| El servidor almacena un verificador en lugar de la contraseña para la contraseña de cuenta | unknown |

Strings Java que parecen evidencia de OPAQUE pero no están relacionados (found): `opaqueChallenge_` (proto de bootstrap de respaldo arriba), `opaquePayload_` (`C61318RfY`, trama de migración tethered), `OpaqueConfig` / `prefersOpaqueConfig` (config de bitmap en `EnumC167127Ba`), `OpaqueKey(` (`C44715Jfl`, un wrapper de string), `KE1` (`X.KE1` es una clase de Android Compose), `opaque_client_data` (columna de history-sync).

---

## 7. Passkeys (WebAuthn)

### 7.1 Inicio de sesión en el momento del registro

| Paso | Evidencia |
|------|----------|
| `/v2/exist` devuelve `passkey_auth_challenge`; `K15.A03` lo acepta mientras sea más joven que `SignalCredentialStateController.MAX_RETRY_TIME` | found |
| `PasskeyVerifier.onPasskeyChallengeReceived` ejecuta una aserción de credencial descubrible a través de `androidx.credentials` (`PasskeyLowLevelAndroidApiImpl.loginWithPasskey`); la etapa se guarda en la pref `passkey_login_stage` | found |
| `K49.A0l` envía el resultado como `credential` a `/v2/passkey_auth` | found |
| Respuesta: `status` (`ok`/`fail`), `reason` (`temporarily_unavailable`, `disabled`), `credential_create` (string), `login`, `cred_token` | found |
| `cred_token` se almacena por número de teléfono en `passkey_disabled_cred_token_map` y se devuelve como `cred_token` en solicitudes posteriores cuando el flag **25565** está activo | found; el propósito (probar que una passkey fue deshabilitada) es inferred |

Los resultados del lado del cliente se registran como `passkey_client_login_{cancelled,nopasskey,ineligible,error,success}`. `prepareGetCredential` se usa solo en Android 14+ (SDK 34) y con el flag **21638** (found).

### 7.2 Crear y gestionar

Upsell tras el paso de 2FA: `VerifyTwoFactorAuth.onCheckPasskeyUpsellAfter2FA` usa `PasskeyCreateEducationScreen` o una bottom sheet; el flag **20409** cambia entre el flujo de control y la ruta de promoción rápida (QP), el flag **16591** añade una verificación de elegibilidad (found).

| Operación | Control MEX | Alternativa IQ (`xmlns="passkey"`) |
|-----------|----------|---------------------------------|
| iniciar registro | flag **10453** | smax 125, `type=get` |
| finalizar registro | flag **10452** | smax 126, `type=set` |
| borrar | flag **10461** | smax 129, `type=set` |
| listar / existir, eliminar, habilitar, actualizar estado de cifrado | siempre MEX | ninguna |

`credential_create` de start-register se guarda en caché en `passkey_create_challenge`. Finish register envía `credential` y `key_attestation`; el payload de atestación se construye solo si el flag **28809** está activo (base64 de la atestación de clave, `getKeyAttestationPayload`). El flag **8877** envuelve inicio / fin en un helper de reintento / timeout (`C29707Cw7`, rol inferred). `PasskeyRandomizedDailyCronJob` y `PasskeyExistsCache` refrescan la lista de existencia; la respuesta de existencia almacena `uuid` en `reg_passkey_exists_uuid`.

### 7.3 PRF y cifrado del lado del cliente

`PasskeyPrfSecrets` usa la entrada PRF estática `WhatsAppPasskeyStaticPrfInputV1` y almacena una clave raíz derivada de PRF en `prf_derived_root_key.key` (etiqueta de clave de encapsulación `prf_derived_root_key_file_encapsulation_key`). `RegistrationPasskeyUpdateClientEncryptionStatusMutation` le indica al servidor que la passkey se usa para cifrado del lado del cliente. El consumidor es el flujo de respaldo cifrado (`VerifyPasskeyFragment`, inferred a partir de la ubicación de la clase).

---

## 8. Dispositivos de confianza

| Elemento | Valor |
|------|-------|
| `device_id` | `Base64(SHA-256(ANDROID_ID))` (sin wrap), `K2M.A01` |
| `device_name` | `<MANUFACTURER>-<MODEL>` (`HO4.A00`) |
| Casilla | se muestra en `VerifyPhoneNumber` y `VerifyTwoFactorAuth` cuando el flag **30530** está activo y `pref_is_device_trusted` es falso; prefs `pref_trusted_device_checkbox_shown` / `_checked` |
| Finalización del registro (`RegisterName`) | si se aceptó: `AddTrustedDeviceMutation`; si no se aceptó: `UntrustTrustedDeviceMutation` con `reason="REREG"` (`C29652Cu9`, found) |
| Configuración | `TrustedDevicesRepository` lista (`GetTrustedDevicesQuery`) y elimina (`DeleteTrustedDeviceMutation`); `TrustThisDeviceActivity` |
| Efecto | `is_device_trusted` es devuelto por `/v2/exist`, `/v2/register`, `GetTwofa` y `SetTwofa`; el cliente lo usa para omitir la casilla. Que un dispositivo de confianza omita el PIN / solicitud de contraseña es inferred; ningún código del cliente omite el segundo factor |

Las entradas de `list_of_trusted_device[]` llevan `device_id`, `device_name`, `latitude`, `longitude`, `last_ts` (la ubicación del último uso es provista por el servidor; cómo se deriva es desconocido).

---

## 9. Recuperación de cuenta (usuario canónico de Meta)

`AccountRecoveryManager` no recupera los chats de WhatsApp ni la cuenta por número de teléfono. Recrea las credenciales de usuario canónico de Meta de una cuenta vinculada a FB (found).

| Paso | Detalle |
|------|--------|
| Disparador | `maybeRecoverAccount`: sin usuario canónico, o credenciales inválidas; variante diferida controlada por el flag **16017** |
| Clave del cliente | genera un par de claves, envía la clave pública (PEM, base64) como `nonce_encryption_key` en `WWWTriggerAcountRecovery` con `use_case`, `registration_trace_id`, `request_id` |
| Nonce | llega por notificación; el timeout produce "Account Recovery Failed due to Nonce notification timeout" |
| Intercambio | `WWWExchangeNonceForAccessToken` con `nonce`, `use_case`, `request_id`, `registration_trace_id`, `encrypted_password` = envoltura `#PWD_WA:11` de un secreto de cliente aleatorio dentro del JSON `{version:1,timestamp,password}` |
| Dispositivo vinculado | `WWWGetNonceForCompanionDevice`, `WWWTradeNonceForAccessTokens` hacen lo mismo para dispositivos vinculados (`CompanionCanonicalUserNonceManager`, `CompanionCanonicalUserAccessTokenJob`) |
| Relacionado | `WWWValidateCanonicalUser`, `WWWCanonicalUserValid`, `WWWAppGenerateCanonicalNonce` (existen sitios de llamada; campos no leídos) |

La ortografía `Acount` es propia de WhatsApp. Cuál es el algoritmo de la clave de cifrado del nonce (el par proviene de `N6T.A02`) no está resuelto.

---

## 10. Inicio y cierre de sesión

`LogoutManager` implementa un cierre de sesión suave (multi-cuenta) y la ruta de vuelta a iniciar sesión (found).

| Acción | Wire | Notas |
|--------|------|-------|
| Cierre de sesión | `AccountLogoutMutation` `{phone_number, enabled_biometric}` | `enabled_biometric` proviene de una configuración biométrica; timeout de 5 s, luego el cierre de sesión continúa localmente ("timed out, proceeding with logout") |
| Push | `LogoutPushManager` deshabilita / rehabilita push de GCM (`"re-enable"` al revertir) | found |
| Local | `markCurrentAccountLoggedOut`, `removeLoggedOutAccountWithCleanup`, `deleteGmsBackupState`, UI opcional de eliminación de chats (`DeleteChatsOnLogoutDialog`, `LoggedOutChatsFragmentDialog`) | found |
| Vuelta a iniciar sesión | `AccountLoginMutation` `{phone_number}`, luego `loginBack` → `actionReconnect`; espera hasta 7 s por la conexión | `PrimaryLoginBackActivity` |

Es un indicador de estado del lado del servidor de una configuración multi-cuenta, no el inicio de sesión por número telefónico de la sección 3 ni la eliminación de un dispositivo vinculado. El flag **28385** se lee en `LogoutManager` (rol no resuelto).

---

## 11. Feature flags

Los IDs están en negrita. Tipos: B = propiedad AB booleana, C = config. Los nombres no están en el cliente; el rol es lo que el código hace con el flag.

Re-verificación de 2.27.2.2 (found, por constante hex en smali): 26215 (`0x6667`, `X/O52`), 25565 (`0x63dd`, `X/O52` y `PasskeyUseCase`), 20409 (`0x4fb9`) y 16591 (`0x40cf`) en `VerifyTwoFactorAuth`, 21638 (`0x5486`) en `PasskeyAndroidApi`, 10452 / 10453 / 10461 (`0x28d4` / `0x28d5` / `0x28dd`) y 28809 (`0x7089`) en `PasskeyServerApiImpl`. No re-resueltos: 28755 (`0x7053` ya no está en `VerifyTwoFactorAuth`; el string `twofac_dynamic` y un bottom sheet de 2FA dinámico siguen existiendo), 30530 (`0x7742` aparece en `X/NL3`, clase de gate sin confirmar), 24762 / 24763, 5156, 5711, 8877, 31281, 16017, 28385.

| ID | Dónde | Controla |
|----|-------|----------|
| **24762** (C) / **24763** (B) | `K49.A0b` | stack de registro Kotlin en lugar del `wamsys` nativo |
| **26215** | verificación / restablecimiento de código de seguridad de `K49` | segundo factor de registro vía `/v2/register`, habilita la envoltura de contraseña; desactivado = `/v2/security` heredado |
| **25565** | `K49.A0M` | envía el `cred_token` almacenado |
| **28755** | `VerifyTwoFactorAuth` | selección dinámica de método 2FA a partir de `second_factor_methods` |
| **30530** | `VerifyPhoneNumber`, `VerifyTwoFactorAuth` | casilla de dispositivo de confianza |
| **20409** | `VerifyTwoFactorAuth` | upsell de passkey QP post-2FA vs control |
| **16591** | `VerifyTwoFactorAuth` | verificación de elegibilidad de passkey antes del upsell |
| **21638** | `PasskeyAndroidApi` | `prepareGetCredential` (Android 14+) |
| **10452** / **10453** / **10461** | `PasskeyServerApiImpl` | MEX en lugar de IQ para finalizar / iniciar / borrar |
| **28809** | `PasskeyServerApiImpl` | payload de atestación de clave |
| **8877**, **31281** | `PasskeyCreateFlow` | helper de reintento; ruta alternativa de passkey de pagos (roles inferred) |
| **5156** | `SetCodeFragment` | ofrecer "añadir correo" tras establecer el PIN |
| **5711** | `TwoFactorAuthActivity`, `SetCodeFragment` | solo diseño (oculta el indicador de página) |
| **16017** | `AccountRecoveryManager` | procesamiento diferido de nonce |
| **28385** | `LogoutManager` | no resuelto |

---

## 12. Casos de error

| Síntoma | Causa | Solución / nota |
|---------|-------|------------|
| `/v2/register` razón `security_code` o `second_code` | la cuenta tiene un segundo factor | enviar PIN / contraseña / OTP de correo vía `/v2/register` (3.6) |
| `PASSWORD_ENCRYPT_FAILED` (QPL) | falló la obtención de la clave, `key_id` fuera de 1-255, o excepción de criptografía (logs `encryptRegistrationPassword/*`) | reintentar; el cliente aborta el intento |
| `reset_too_soon` | restablecimiento de PIN olvidado antes de que transcurra `wipe_wait` | esperar; estado de UI 1 |
| `too_many_guesses` / `guessed_too_fast` | límite de intentos de PIN u OTP | esperar `guess_wait` |
| `No canonical credentials available to set password` | no hay usuario canónico de Meta en el dispositivo | completar primero la configuración del usuario canónico |
| Falla crear / cambiar contraseña | payload de `xfb_wa_*` sin éxito; código de error mapeado por `CanonicalPasswordService.A00` | enum de error de UI `EnumC49982M3j` |
| `DeletePassword` 409 | se requiere correo de cuenta antes de eliminar | añadir correo primero |
| `Account Recovery Failed due to Nonce notification timeout` | notificación no recibida | reintentar el disparador |
| `...passwordPublicKeyStr is null` / `passwordKeyIdStr is null` | falta el certificado de cifrado en el intercambio de recuperación | reintentar |
| `LogoutManager/callLogoutApi/timed out` | sin respuesta en 5 s | el cierre de sesión continúa localmente |
| Passkey: `NoCredentialException`, `NotAllowedError`, GMS demasiado antiguo, faltan servicios de Play | fallos del Credential Manager | recurre a otros métodos |

---

## 13. Distinciones clave

| A | B |
|---|---|
| Código nativo OPAQUE (contraseña del respaldo cifrado, IQ HSM `encb/*`) | contraseña de cuenta (`XfbWa*` + `#PWD_WA:11`) |
| `libvoprf-*.so` + `NativeVOPRFExtension` (tokens anónimos ACS) | máquina de estados OPAQUE (`WESOpaque*`) |
| PIN (IQ `<2fa>`, 6 dígitos) | contraseña (w:mex, 8-20 caracteres) |
| `<2fa><email>` (correo de recuperación para restablecer el PIN) | flujo de OTP de `<verify_email>` y segundo factor `email_otp` |
| `SetTwofaMutation` (flag por id de dispositivo tras la contraseña) | IQ de establecer PIN |
| Dispositivo de confianza (inicio de sesión, `AddTrustedDeviceMutation`) | `WhatsappTrustedDeviceRegistration` (enlace de confianza de pagos) |
| `AccountLogoutMutation` (cierre de sesión suave) | desvincular un dispositivo vinculado (`remove-companion-device`) y cierre de sesión por ban |
| `WWWTriggerAcountRecovery` (credenciales de usuario canónico) | wipe de PIN olvidado (`wipe_*`, `/v2/security`) |
| `#PWD_WA:11` (WhatsApp) | `#PWD_WAFFLE` (SSO de Waffle) |
| Operaciones de `PasskeyServerApiImpl` (passkeys de cuenta) | `PaymentsPasskey*`, `BrPasskey*` |
| `/v2/passkey_auth` (aserción de inicio de sesión) | `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` (sin sitio de llamada) |

---

## 14. Baileys (`baron-baileys-v2`)

Comparado contra `src/Socket/privacy.js` y `src/Socket/registration.js`.

| Elemento | APK 2.26.41.6 | Baileys | Resultado |
|------|---------------|---------|--------|
| doc_ids para dispositivos de confianza, login, logout, contraseñas, passkeys | assets | mismos números | coincide en 2.26.41.6; en 2.27.2.2 los assets difieren para `HasPassword`, `GetTwofa`, `GetTrustedDevices`, `PasskeyListExistResponse`, `PasskeyExistResponse` (sección 2.3), Baileys no re-comparado |
| `accountLogin` / `accountLogout` | `input{phone_number}` / `input{phone_number, enabled_biometric}` | igual | coincide |
| `getTrustedDevices` | `input{device_id}` siempre enviado | `{}` | difiere; comportamiento del servidor sin `device_id` desconocido |
| razón por defecto de `untrustTrustedDevice` | `"REREG"` en la única llamada | `'USER_INITIATED'` | difiere, otras razones desconocidas |
| operaciones de passkey | variables `credential`, `key_attestation`, `credential_ids`; raíces `xwa2_passkey_*` | ninguna implementada en los archivos leídos | usar las formas del APK |
| `SetPassword` / `CheckPassword` | sin sitio de llamada | solo doc_ids | no verificado, no confiar |
| cifrado `#PWD_WA:11` | sección 5.3 | no presente en el árbol `src` leído | implementar a partir de la sección 5.3 |

Por qué un cliente independiente falla en estas rutas (inferred, nada probado): los endpoints de registro esperan los campos de solicitud protegidos e2e que construye la app (`C45446JsB`); las llamadas de contraseña y recuperación necesitan credenciales de usuario canónico; la aserción de passkey necesita un autenticador de plataforma.

---

## 15. Flujos completos

### 15.1 Verificar un número que ya tiene una cuenta

```
[User]            [Client]                                   [Server]
  │ enter number    │                                           │
  ▼                 ▼                                           │
            POST /v2/exist ───────────────────────────────────►│
                    │◄── methods, waits, second_factor_methods, │
                    │    passkey_auth_challenge, is_device_trusted
  passkey? ─yes──►  Credential Manager assertion                │
                    POST /v2/passkey_auth {credential} ────────►│
                    │◄── status, login, cred_token              │
  no                ▼                                           │
            POST /v2/code {method} ─────────────────────────────►│  OTP sent (sms/voice/flash/wa_old/email_otp)
  type OTP ──►  POST /v2/register {code, method} ───────────────►│
                    │◄── ok | fail(reason)                      │
   reason=security_code / second_code                           │
  PIN / password ─► POST /v2/register {security_code | #PWD_WA blob, method}
                    │◄── ok (login, lid, ent_access_token)      │
                    ▼                                           │
        optional: AddTrustedDeviceMutation | UntrustTrustedDeviceMutation(REREG)
        optional: passkey upsell -> StartRegister -> Credential Manager -> FinishRegister
  forgot PIN ─────► reset=<mode>, wipe_token (after wipe_wait) ─►│
```

### 15.2 Establecer un PIN y correo de recuperación

```
[Client]  IQ get <2fa/> ───────────────► [Server]  <2fa>[<code/>][<email/>]
[Client]  IQ set <2fa><code>NNNNNN</code><email>x</email></2fa> ──► ok | error(code,text)
[Client]  Fetch2FAEmailStatusJob: IQ get <2fa/> until <email> present
[Client]  IQ get <2fa><code>NNNNNN</code></2fa> ──► <2fa><code/></2fa> = correct   (periodic reminder)
```

### 15.3 Crear una contraseña de cuenta

```
[Client]  canonical credentials present? ── no ─► fail
[Client]  WaPasswordEncryptionKeyQuery ──► public_key (PEM), key_id (1..255)
[Client]  HOZ.A08: AES-GCM + RSA-PKCS1 wrap -> "#PWD_WA:11:<epoch>:<blob>"
[Client]  XfbWaCreatePasswordMutation {data:{encrypted_password}} ──► success
[Client]  (best effort) GetTwofaQuery / SetTwofaMutation {input:{twofa_enabled:true, device_id}}
```

---

## 16. Desconocidos

| Tema | Razón |
|-------|--------|
| Conjunto de cifrado OPAQUE (grupo, id tras `VOPRF06-`), diseños de KE1 / KE2 / KE3 y del envelope, variante de AKE | nativo, leído como desensamblado de solo 4 funciones |
| Si `libvoprf-ristretto.so` ejecuta la misma construcción aditiva sobre Ed25519 que `libvoprf-ed25519.so` (§6.4a) | no decompilado en 2.26.36.1; resuelto como aditivo en la decompilación 2.26.49.6 (idéntico byte a byte en 2.27.2.2), ver §6.4a |
| El álgebra exacta de unblind de `computeSharedSecret` y cualquier etiqueta de KDF/separación de dominio en su paso de finalización (§6.4a) | no transcrito completamente de la decompilación de `FUN_0010689c`; resuelto después como `SHA-512(message \|\| unblindedSignature)` (2.26.49.6, sin cambios en 2.27.2.2) |
| Enlace de los índices `jvidispatch` del respaldo cifrado al código `WESOpaque*` | por forma de argumentos, no por símbolo |
| Contador de iteraciones de PBKDF2 para el KSF de OPAQUE | pasado como parámetro; `100000` es el literal pasado por los llamadores Java |
| Si alguna ruta envía una contraseña vía OPAQUE para la contraseña de cuenta | no se encontró tal ruta; no se pueden excluir wrappers escondidos tras despacho numérico |
| Respuestas de `XfbWa*`, `AccountLogin`, `AccountLogout`, `UntrustTrustedDevice` | root y campos no leídos |
| Operaciones sin sitio de llamada (2.4) | variables y respuestas desconocidas |
| Campo exacto que lleva el blob `#PWD_WA` en `/v2/register` | derivado del orden del constructor |
| Significado de los campos `login`, `lid` devueltos por `/v2/exist` y `/v2/passkey_auth` | consumidores no trazados |
| Efecto de `wipe_full` / `wipe_offline` en el servidor | el cliente solo muestra texto |
| Si un dispositivo de confianza omite el segundo factor | del lado del servidor; sin lógica de omisión en el cliente |
| Algoritmo del par de claves de recuperación (`N6T.A02`) | no leído |
| Roles de los flags 8877, 31281, 28385 | solo controles |
| Qué stack OPAQUE (`libwhatsapp.so` vs Vesta / `opaque-ke`) sirve un inicio de sesión real con contraseña (2.27.2.2) | ambos presentes en el código estático |
| Propósito y respuesta en vivo de `GetAccountEmailStateQuery` / `GetAccountEmailsOptInQuery` (2.27.2.2) | solo forma Argo |
| Tráfico real | solo análisis estático |
