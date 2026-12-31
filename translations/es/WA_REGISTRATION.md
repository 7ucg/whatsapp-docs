<!-- src-sha1: 196900d6827fa0f4127bfc50831389537d809c1a -->
# WhatsApp Registro — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** registro y verificación por número telefónico del cliente primario de Android (consumer `com.whatsapp` y Business `com.whatsapp.w4b`, ambos 2.27.2.2): flujo de extremo a extremo y máquina de estados del cliente, hosts/transporte/cabeceras/codificación del cuerpo, catálogo de 16 rutas `/v2/*`, parámetros de petición y respuestas por endpoint, OTP y métodos de verificación con sus condiciones, criptografía del registro, identidad del dispositivo y entradas de atestación, manejo de errores y límites de tasa, post-registro, diferencias de Business, capa nativa (JNI/WAMSYS), superficie previa al registro y `doc_ids` `w:mex` del área de registro, cambios respecto a 2.26.x, incógnitas

---

## 1. Visión general

El registro de un teléfono primario es un protocolo HTTPS de petición/respuesta contra `v.whatsapp.net`, no un intercambio XMPP/chatd ni Noise. El cliente envía un conjunto de parámetros por paso; el servidor responde JSON con `status` y `reason`. Solo después de que `/v2/register` devuelve `status=ok` el cliente abre la conexión Noise de chatd a `g.whatsapp.net` (sección 11). Todo lo que sigue es análisis estático del APK distribuido (smali, recursos, manifest, volcados de bibliotecas nativas) y evidencia del research archive; nada fue observado en la red.

### 1.1 Entidades
| Parte | Qué | Dónde |
|------|------|-------|
| API REST `/v2/*` | 16 rutas en la tabla de endpoints más 2 superficies GET | secciones 3-6 |
| Métodos de verificación | `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `oauth_email`, `send_sms`, `silent_auth`, `silent_auth_ts_43`, `acc_tr`, `passkey`, `discoverable_credential`, `password`, `recaptcha`, `autoconf`, código entregado por push, PIN 2FA | sección 7 |
| Máquina de estados del cliente | un int persistido `registration_state` (0..57) enrutado por `com.whatsapp.Main` | sección 2 |
| Criptografía del registro | sellado del cuerpo `ENC=`, atestación de Keystore (`H`, `Authorization`), `token`, paquete de claves Signal, cifrado en reposo | sección 8 |
| Valores de atestación (`gpia`, key attestation) | parámetros adicionales de la petición | sección 9, [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md) |
| Payloads de ban / apelación | `violation_type`, `appeal_token`, `custom_block_screen` | [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md) |
| Pantallas previas al registro, deep links | superficie sin cuenta | sección 14, [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md) |
| Variantes del handshake Noise de chatd (XX / IK / híbrido ML-KEM) | transporte tras el registro | [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md) |
| Segundo factor / PIN 2FA / contraseña; vinculación de compañeros | razón `security_code`; los compañeros no usan OTP `/v2/*` | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) secciones 3-5, [WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md) |

### 1.2 Niveles de evidencia

`found` = leído directamente en el smali, manifest, recursos o strings/volcados nativos de 2.27.2.2, o en evidencia del research archive en la versión indicada. `tested` = verificado en un servidor real: **ninguno en este reporte**. `inferred` = derivado de nombres, forma del código o logs. `unknown` = no determinado; la ausencia de evidencia es `unknown`, nunca "falso". `found / inferred` = el hecho está encontrado, su interpretación es inferida.

### 1.3 Límites (vinculantes)

- Solo análisis estático. No se contactó ningún servidor, no se envió ninguna petición, la app no se ejecutó. El comportamiento del servidor (parámetros obligatorios, valores de límite de tasa, escalas de espera, semántica de `status` más allá de los strings que el cliente parsea, efecto de parámetros omitidos o malformados) es `unknown`.
- Los ids de clase ofuscados rotan por build. Cada id aquí es de 2.27.2.2 salvo que se indique otra versión y va emparejado con un string, nombre de campo, etiqueta de log o handle de recurso; se corresponde entre builds por handle, nunca por id. Los nombres no ofuscados (`KotlinRegistrationBridge`, `RetryingHttpClient`, `RegisterPhone`, `VerifyPhoneNumber`, ...) son estables.
- Los ids de AB-prop / config son ids numéricos leídos del código (decimal / hex); sus nombres son `inferred` o `unknown`, los valores por defecto y servidos son del lado del servidor y `unknown`.
- No se registra ningún número real, token, byte de clave, salt, digest, dirección IP ni identificador de dispositivo. Los secretos embebidos se nombran solo por clase y campo (o biblioteca y dirección).
- Solo descriptivo: ninguna parte de este reporte es una guía para eludir la verificación, los límites de tasa, los bans o la atestación.

### 1.4 Hallazgos principales
| # | Hallazgo | Tier |
|---|----------|------|
| 1 | El registro es HTTPS POST a `https://v.whatsapp.net/v2/<name>`, form-urlencoded, respuestas JSON. La query string siempre se sella (`ENC=`, X25519 efímero + AES-256-GCM hacia una clave estática del servidor) y, en todos los endpoints salvo dos, se firma con una clave del Android Keystore (`&H=`) más una cabecera `Authorization` con la cadena de certificados del Keystore | found |
| 2 | 16 rutas `/v2/*` en la tabla de endpoints (`X/Now`, XOR `0x12`); `/v2/acverify*` no existen en este build; la confirmación de account-defence usa `/v2/device_logout_send` / `/v2/device_logout_fetch` | found |
| 3 | El motor HTTP es Meta Tigon; una ruta nativa WAMSYS heredada (`JniBridge`, motor WCR de `libwhatsapp.so`, misma construcción `ENC`) se selecciona con la AB prop `0x60ba` OR la config `0x60bb`; el valor por defecto en producción es `unknown` | found / unknown |
| 4 | El estado del cliente es un único int persistido `registration_state` (0..57) enrutado por `com/whatsapp/Main.A4k`; nombres inferidos, ints y destinos encontrados | found / inferred |
| 5 | Más de 15 tokens de verificación más el código FCM por push y el PIN 2FA; la elección del método la dicta el servidor | found |
| 6 | El parámetro `token` es un HMAC sobre datos específicos del build: un valor de autenticidad del cliente por build | found |
| 7 | Business usa el mismo protocolo de red y la misma tabla de endpoints (solo rotan los ids de clase); diferencias: token de UA `SMBA`, nombre de paquete dentro de `token`, flujo de certificado `vname`, migración directa desde consumer, creación del perfil SMB | found |

Titulares ofuscados de 2.27.2.2: tabla de endpoints `X/Now` (`smali_classes12`), constructor de peticiones `X/Nw7`, constructor del cuerpo `X/NrS`, helper del paquete de claves `X/NrP`, fachada `X/O52`, bridge `com.whatsapp.registration.core.http.KotlinRegistrationBridge` (no ofuscado). [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) nombra los titulares de 2.26.41.6 (`K49`, `AbstractC45307Jps`).

Base de evidencia: investigación de registro del research archive en 2.26.36.1, re-verificada en 2.26.49.6 y en 2.27.2.2 (2026-12-31, 13 archivos de ángulo, cada uno terminado con una pasada de verificación; aquí se usa el valor corregido), más comprobaciones de 2.27.2.2 de la tabla de endpoints, paquete de claves, strings de razones, lecturas de claves de respuesta por parser, strings de push, volcados nativos y presencia en Business.

---

## 2. Flujo de extremo a extremo y máquina de estados

### 2.1 Secuencia

Las acciones del lado del servidor son `inferred` a partir de nombres de parámetros y respuestas; las llamadas del cliente y los parsers son `found`.

```
[Client]                                  [v.whatsapp.net /v2/*]               [OTP channel: SMS / call / FCM / carrier / old phone / mail]
   │ EULA (state 0) ▶ RegisterPhone (state 1)   │                                         │
   │ [pre-chatd] POST /v2/reg_onboard_abprop (ab_hash, rc, entrypoint) ▶│                  │
   │ ◀ ok, ab_key, ab_hash, exp_cfg, sim_check                                            │
   │ [funnel] POST /v2/pre_pn_client_log, /v2/client_log                                  │
   │ user enters cc + number, confirm dialog     │                                         │
   │ POST /v2/exist (cc,in,lg,lc,ids,token,key bundle,extras) ▶│                          │
   │ ◀ ok|fail; *_eligible, *_wait, *_length, method order, second_factor_methods,        │
   │   wipe_*, passkey_*, cli_*, silent_auth_*, email, consent/ban payloads               │
   │ RegisterPhone.A0h picks the first eligible method (2.4)                              │
   │ POST /v2/code (token, method, context, ...) ▶│ ── deliver code ──▶ SMS / voice / flash / FCM / old phone / mail
   │ ◀ sent|attached|ok|fail; length, *_wait, retry_after, cli_*, code_list, uri          │
   │ user types / app auto-reads (SMS Retriever, call log, FCM push_code, link)           │
   │ POST /v2/register (code, method, auth_response, context, key bundle) ▶│              │
   │ ◀ ok + login, lid, cert, flags  ▶ verified                                           │
   │ ◀ fail + reason: mismatch | stale | too_many_guesses | security_code |               │
   │   device_confirm_or_second_code | consent* | challenge | sms_required | ...          │
   │ [2FA]      POST /v2/security (code | reset + wipe_token) or /v2/register security_code=
   │ [consent]  POST /v2/consent (dob | consent_id, consent_decision, consent_version)    │
   │ [challenge] POST /v2/challenge (email_enter / email_verify / oauth_token)            │
   │ [old phone] POST /v2/device_logout_send ▶ poll /v2/device_logout_fetch               │
   │ [silent]   POST /v2/autoconf ▶ /v2/autoconf_verifier ; [passkey] POST /v2/passkey_auth
   │ RegisterName (state 2) ▶ profile ▶ upsells ▶ Home (state 3)                          │
   ▼ chatd Noise login with ClientPayload to g.whatsapp.net (section 11)
```

### 2.2 Máquina de estados del registro

Almacenamiento: int de `SharedPreferences` `registration_state` (por defecto `0`); getter `X/0Fa.A02()`, setter `A03` (`apply()` asíncrono), escritor con efectos secundarios `X/NZS.A00(int,boolean)`, fachada `RegistrationManager.A0J(int)` (unos 60 puntos de llamada). El enrutador de arranque en frío `com/whatsapp/Main.A4k()` contiene un único `packed-switch` de 58 entradas (0..57), idéntico byte a byte en consumer y Business. Ints de estado y destinos de enrutamiento `found`; nombres `inferred`.

| Estado | Nombre (inferido) | `Main` enruta a | Setters / disparadores en Main | Tier |
|-------|-----------------|------------------|-------------------------|------|
| 0 | EULA / inicio | `EULA` | `EULA.A0Y`, rutas de reset | found / inferred |
| 1 | entrada del número de teléfono | reset a 0 y luego `EULA`; `RegisterPhone` cuando `logged_out_phone_fallback_pending` | `RegisterPhone.onCreate`, rutas de retroceso | found / inferred |
| 2 | REGISTER_NAME (perfil pendiente) | `RegisterName` | `RegisterPhone.A5D`, `Nwq.A01` | found / inferred |
| 3 | VERIFIED (completo) | home (fall-through) | fall-through de `Main`, rutas de retroceso de change-number | found / inferred |
| 4 | entrada del código SMS | `NXl` ▶ `VerifyPhoneNumber` (modo 0) | `VerifyPhoneNumber.A1W/A1d/A4s`, `OcH.A04` | found / inferred |
| 5 | entrada del código VOICE | `VerifyPhoneNumber` | `VerifyPhoneNumber.A4p`, `OcH.A01` | found / inferred |
| 6 | DELETE_ACCOUNT pendiente | `DeleteAccountConfirmation` | setter desconocido | found (destino) / unknown (setter) |
| 7 | 2FA requerido tras el código | `VerifyTwoFactorAuth` | `ODX.BsG`, `ODV.BsG`, `Obi.BuH` | found / inferred |
| 8 | llamada FLASH en curso | reset a 4 y luego `VerifyPhoneNumber` | `OcH.A03`, `VerifyPhoneNumber.A1W` | found / inferred |
| 9 / 10 | BANNED / BLOCKED (apelación) | `BanAppealActivity` (`launch_source`=1) | `Mxp.A4r`, `VerifyPhoneNumber.A1f` | found / inferred |
| 11 | exportación de MIGRATION terminada | `ExportMigrationDataExportedActivity` | `Oh9.run` | found / inferred |
| 12 | verificación AUTOCONF | change-number: 4 + `VerifyPhoneNumber`; si no 1 + `RegisterPhone` | `RegisterPhone.A0h` (`pref_server_start_message`) | found / inferred |
| 13 | segundo código de ACCOUNT-DEFENCE (modo 1) | `VerifyPhoneNumber` modo 1 | `RegisterPhone.A5I` (exist status 19) | found / inferred |
| 14 | DEVICE CONFIRMATION | `DeviceConfirmationRegistrationActivity` | `RegisterPhone.A5I` (exist status 20), `VerifyPhoneNumber.A20` | found / inferred |
| 15 | DEVICE SWITCHING (`wa_old`) | `VerifyPhoneNumber` (`wa_old_eligible`=1) | `OcH.A01`, `RegisterPhone.A18(..,0xf)` | found / inferred |
| 17 | entrada del código EMAIL OTP | `VerifyPhoneNumber` | `OcH.A01`, `O4x.A0Q` | found / inferred |
| 18 / 19 | 2FA requerido en exist / PIN verificado | `VerifyTwoFactorAuth` / `VerifyPhoneNumber` | `Mxp.A4r`, `VerifyTwoFactorAuth.A4n` | found / inferred |
| 20 | login con PASSKEY | 1 + `RegisterPhone` | `Obx.CXN` | found / inferred |
| 21 | ban WFAC / menor de edad | `WfacBanActivity` (`launch_source`=59) | `WfacManager`, `Ogz.run` | found / inferred |
| 22 / 42 | SEND-SMS-TO-WA (variantes) | `SendSmsToWa` (`intentType` 0 / 1) | `RegisterPhone.A0a` fija 0x2a, `ManualSmsRequest` | found / inferred |
| 23 | SILENT AUTH | como 12 | `RegisterPhone.A5K`, `OcH.A05` | found / inferred |
| 24 / 38 | BACKUP-RESTORE / segunda verificación de chat-transfer (modos 4 / 5) | `RegistrationManager.A0Q()` y luego `NXl` | `RestoreFromBackupActivity`, `ChatTransferActivity.A4m` | found / inferred |
| 25-30, 32, 34, 35, 41, 48, 49 | familia consentimiento / edad / vinculación primaria | `ConsentFlowActivity` | `StatedAgeCollectionHandler`, `WaConsentRepository`, `Nbt` | found (destino) / inferred (nombres); setters de 27, 28, 30, 35, 48 desconocidos |
| 31 | ACCOUNT TRANSFER | `RegisterPhone` | `RegisterPhone.A5F` | found / inferred |
| 33 | remediación de AUTHENTICITY | `AuthenticityActivity` o reset a 0 | `WaConsentRepository.A0B` | found / inferred |
| 39 / 40 | challenge EMAIL registro / verificación | `RegisterEmail` / `VerifyEmail` | `VerifyPhoneNumber.A4t`, `Ja4.BsG` | found / inferred |
| 45 | onboarding PAA / PMA | `PmaOnboardingActivity` | `WaConsentRepository.A00` | found / inferred |
| 46 | DEEP-LINK AUTO-VERIFY | como 12 | `RegisterPhone.A5O` ▶ `DeepLinkAutoVerifyUseCase` | found / inferred |
| 50 / 51 | LOGGED OUT / verificación de login-back | `PrimaryLoginBackActivity` | `PrimaryLoginBackActivity.A0a` | found / inferred |
| 55 | LOGOUT MESSAGE | `LogoutMessageActivity` | ningún setter encontrado | found (destino) |
| 56 | gestión de USERNAME pendiente | `UsernameManagementFlowActivity` | `0tB.A00` | found / inferred |
| 57 | PASSWORD primer factor | `VerifyPhoneNumber` | `OcH.A07`, `RegisterPhone.A18(..,0x39)` | found / inferred |
| 16, 36, 37, 43, 44, 47, 52-54 | sin uso / transitorios | log `main/invalid/registration state=N; default to EULA` | | found |

Hechos auxiliares (`found`): predicados en `X/0Fa` (`A04` ==12, `A05` ==17, `A06` ==20, `A07` ==8, `A08` ==3, `A09` ==4, `A0A` ==23, `A0B` ==5, `A0C` ==15, `A0D` en {0,1}); `0Fa.A00(method)` mapea `voice`→5, `flash`→8, `email_otp`→17, cualquier otro→4. `NXl.A00` (Business `X/FvV`) convierte el estado en `code_verification_mode`: 13→1, 24→4, 38→5, en otro caso 0 (modo 6 = OTP de fallback de 2FA dinámico desde `ML3.A08`); los modos 4 y 5 omiten la escritura del estado de registro. Existe un `companion_registration_state` separado para dispositivos compañeros.

Escalera "el objeto de cuenta existe" en `Main.A4k`: estados 50/51 ▶ `PrimaryLoginBackActivity`, 56 ▶ flujo de username, 2 ▶ `RegisterName`, 24/38 ▶ OTP de backup, 45 ▶ onboarding PAA, 41 ▶ ban por edad de consentimiento, 21 ▶ ban WFAC, si no `A0J(3)` y home (`found`).

### 2.3 Transiciones de pantalla

Transiciones principales (`found`): `Main.A4k` ▶ `EULA` (estado 0) ▶ `RegisterPhone` (tablet: `RegTabletIntroActivity`) ▶ `/v2/exist` vía `CheckIfReinstalledTask`; manejador de exist `Mxp.A4r` y `RegisterPhone.A0h` ▶ `VerifyPhoneNumber` / `PrimaryFlashCallEducationScreen` / `SendSmsToWa` / `ManualSmsRequest` / `DeviceConfirmationRegistrationActivity`; OTP aceptado (`Nwq.A00/A01`) ▶ siguiente etapa desde `0tB.A00` (56 o 2); "2FA requerido" ▶ `VerifyTwoFactorAuth` (S7 / S18, PIN aceptado: S19 ▶ `RegisterName` o upsell de passkey); "verificar de otra forma" ▶ `RequestServerDrivenOtpCodeBottomSheetFragment` / `Dynamic2faMethodSelectionBottomSheet`; `sms_required`, `next_method(_required)` ▶ S4 o el siguiente token de `fallback_methods`; `blocked` ▶ S10 + `BanAppealActivity`; `custom_block_screen` ▶ `CustomRegistrationBlockActivity`; la reapertura en frío durante flash / autoconf resetea a SMS (estado 4); `RegisterName` terminado ▶ `BackupTokenEducationScreen`, `PasskeyCreateEducationScreen`, primers de permisos, Home.

Puntos de entrada además de una instalación nueva (`found`): re-registro (`RegLinkChoiceActivity`), cambio de número (`ChangeNumberOverview` ▶ `ChangeNumber`), añadir cuenta (extras `add_account_source`, `abandon_add_account_*`), login-back tras logout (estados 50/51/55), restauración desde backup, transferencia de chats (`ChatTransferActivity`), migración directa consumer a Business, OTP por deep link (`DeepLinkAutoVerifyUseCase`), prefill NTA / accounts-center (`NtaPhoneNumberPicker`), cuenta dependiente (`RegisterAsDependentActivity`).

### 2.4 Navegador de métodos del lado del cliente

Orden de decisión de `RegisterPhone.A0h` (`found`): (1) `pref_server_start_message` no vacío ▶ autoconf (S12); (2) `NlX.A01` devuelve email ▶ `A0q(3)`; (3) password ▶ `A0q(13)`; (4) flag de account-defence ▶ `A5I()` (S13 o S14); (5) `silent_auth` ==1 priorizado (datos móviles, AB `0x636d`) ▶ `A5K()` (S23); (6) account transfer elegible ▶ `A5F()` (S31); (7) device switching ▶ `A0q(2)`; (8) flag `silent_auth` != 0 no priorizado (el flag 2 va directo a silent auth); (9) `send_sms` ▶ `A0a()`; (10) primer método elegible de la lista de orden del servidor (`pref_reg_methods_order`).

Ints de método del cliente (`NlX.A01`, `found`): wa_old 2, email_otp 3, flash 4, sms 5 (AUTO_SMS, por defecto), voice 7, silent_auth 9, send_sms 11, password 13. Despacho de `RegisterPhone.A0q`: 2 ▶ estado 15 + `VerifyPhoneNumber`; 3 ▶ email OTP; 4 ▶ flash (en pantallas grandes `X/16s.A00()` omite flash y usa SMS); 5/7 ▶ rama por defecto `NnN.A00`; 9 ▶ `A5K`; 11 ▶ `A0a`; 13 ▶ estado 57. El navegador de fallback `NlX.A00(waOld, silentAuth, flashType)` (etiqueta de log `SIMBIND_DBG`) también puede devolver 9.

---

## 3. Hosts, transporte, cabeceras y codificación

### 3.1 Hosts y direccionamiento
| Elemento | Valor / comportamiento | Handle | Tier |
|------|-------------------|--------|------|
| Base de la API de registro | `https://v.whatsapp.net` (constante XOR `0x12`) + ruta de `X/Now`; campo base de Business `X/0pz.A0b` | `X/0qC.A0Z` | found |
| GET de estado del servidor | `https://www.whatsapp.com/status.php?v=2`, lee `available` | `X/0qC.A0H`, `X/MKX` (`reg_http_get_server_status`) | found |
| Sonda de cobertura del operador | `https://api.ipification.com/auth/realms/ipification/coverage?client_id=<id>` (elegibilidad de silent-auth; id no registrado) | `X/0qC.A0T` | found |
| Patrón de redirección de silent-auth | `Location` comparada con `https://v.whatsapp.net/v2/register.*` | `X/0qC.A0D` | found |
| Hosts de chatd (no usados por el HTTP de registro) | `g.whatsapp.net`, `g-fallback.whatsapp.net` | `X/1UD` | found |
| Tabla de IPs de fallback fijas | 18 hostnames (`e1`..`e16`, `g`, `v`, cada uno también con punto final), 116 arrays IPv4 + 52 IPv6 (no registrados); usada por `DnsCache`/`WuZ`, no se ha demostrado su uso en el POST de registro por Tigon | `X/WCo` | found / unknown (uso en esta ruta) |
| Proveedores de domain-fronting | `res/raw/domain_fronting_providers.tsv` (`0x7f14001a`): proveedores `amazon` y `google`; la plantilla de URL lleva `{PATH}` y `{QS}`; cabeceras `Host: <provider host>`, `X-Forwarded-Host: <original host>`; archivo idéntico en Business | `X/Nqn.A00`, `RetryingHttpClient.A00` | found |
| Estrategias HOST / PROXY | los miembros del enum existen; sus listas están siempre vacías en esta ruta | `X/NV2`, `X/N4V` | found |

Contexto de relay y reintentos: [WA_CENSORSHIP_CIRCUMVENTION.md](WA_CENSORSHIP_CIRCUMVENTION.md) sección 7. Host de fallback nativo: el manejador de reintentos de WAMSYS reescribe `v.whatsapp.net` a `vx.whatsapp.net` tras un fallo reintentable (`found`, sección 13.4).

### 3.2 Motor HTTP, timeouts, reintentos
| Aspecto | Valor | Handle | Tier |
|--------|-------|--------|------|
| Cadena del cliente | repositorio ▶ fachada `X/O52` ▶ `KotlinRegistrationBridge` ▶ `RetryingHttpClient.A00` ▶ `Nz2`/`NrS` ▶ `X/15s.A03` ▶ `WATigonService.A02` | | found |
| Selector Kotlin vs nativo | `X/O52.A0h`: bridge Kotlin cuando la AB prop `0x60ba` (`Nta.A02`) OR el bool de config `0x60bb`; si no WAMSYS (`X/O0D`, `JniBridge`); etiquetas de log `<op>/kotlin` vs `<op>/wamsys` | `O52.A0h` | found; por defecto unknown |
| Timeouts de Tigon | conexión 15000 ms (`0x3a98`), inactividad 30000 ms (`0x7530`); timeout de petición solo si el id de config `0x9625` > 0 (valor desconocido) | `X/15s.A01` | found / unknown |
| Tope de intentos | 4 cuando `NfT.isRetryable`, si no 1 salvo AB `0xa6ad` | `RetryingHttpClient.A00` | found |
| Orden de estrategias | ORIGINAL (directa) ▶ HOST ▶ PROXY ▶ DOMAIN_FRONTING; con 2 proveedores una llamada reintentable hace como máximo 3 intentos reales | `X/NV2` | found / inferred |
| Backoff antes del intento n>1 | `clamp(random() * (n*n - 1) * 4.0 * 1000.0, 0, 60000)` ms; techos n=2 12 s, n=3 32 s, n=4 60 s | `RetryingHttpClient.A00` | found / inferred |
| No reintentable | `failureReason` 2 (HTTP 403 `blocked`) y 12 (HTTP 400 `bad_param`) retornan de inmediato | | found |
| Flags por endpoint (`X/NJz` ▶ `X/NfT`) | `(sendAttestationPayload, isRetryable)`: `/v2/wfs` (true, false); `/v2/client_log`, `/v2/pre_pn_client_log` (false, true); otras 12 filas y valor por defecto (true, true); 15 filas, `/v2/invite_preview` no tiene | `NJz` | found |
| Código HTTP ▶ código de fallo (`Nok.A00(int)`) | 2xx 0; 400 ▶ 12 `bad_param`; 403 ▶ 2 `blocked`; 408 ▶ -2; 429 ▶ 9 `too_many`; 5xx según la misma tabla | `Nok.A00(I)` | found |
| Parseo de la respuesta | HTTP 2xx ▶ JSON vía `0RV.A03(InputStream, 0xa00000)` (tope de 10 MiB); sin comprobación de `Content-Type`; un fallo de parseo registra `RegistrationHttpClient/processResponse/parseError` | `X/Nz2.A00` | found |

### 3.3 TLS y pinning
| Elemento | Hallazgo | Tier |
|------|---------|------|
| Network security config | `android:networkSecurityConfig` del manifest; la config base permite cleartext; trust anchors `system` y `user` (CAs de usuario con `overridePins="true"`) | found |
| Dominios fijados | `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` (includeSubdomains, cleartext false) con 22 pines SPKI SHA-256 (sin expiración); una segunda domain-config sin pines para `jiomart.com`, `facebook.com`, `instagram.com`, `hatch-api.meta.ai`; Business idéntico | found |
| ¿Tigon aplica estos pines al POST de registro? | stack nativo, sin código de pinning en el wrapper Java | unknown |
| Sellado en la capa de aplicación | independiente de TLS (sección 8.1) | found |

### 3.4 Envoltura de la petición y codificación
| Paso | Comportamiento | Handle | Tier |
|------|-----------|--------|------|
| 1 Mapa de parámetros | `LinkedHashMap<String,String>` con orden de inserción (`Nw7.A00`) + conjunto de claves raw (ya codificadas en percent) (`Nw7.A01`) | `X/Nw7` | found |
| 2 Unión | `k=v&k=v`; clave `URLEncoder.encode(.., "UTF-8")`; valor codificado como URL salvo que su clave esté en el conjunto raw | `X/OkJ` case 47 | found |
| 3 Sellado | `isEncrypted` está fijado a true por `RetryingHttpClient.A01` | `X/NrS.A00` | found |
| 4 Envoltura | cuerpo `ENC=<base64url>` (`Now.A05`); con atestación `&H=<sig>` (`Now.A08`) | `NrS` | found |
| 5 Fallback ante fallo de sellado | ante una excepción registra `RegistrationBodyBuilder/buildPostBody/encryption failed, using plain query string` y envía la query en claro (con `&H=` añadido si la atestación está activa); la aceptación por el servidor es desconocida | `NrS.A00` | found / unknown |
| 6 Cabeceras | `Content-Type: application/x-www-form-urlencoded`, `Content-Length`; `15s.A03` añade además primero un content-type JSON (comportamiento de nombre duplicado desconocido); cabeceras gzip desactivadas; sin `Accept` | `RetryingHttpClient.A00`, `15s.A03` | found |
| 7 `Authorization` | Base64 (NO_WRAP) del DER concatenado de la cadena de certificados del Keystore en orden de índice inverso; se omite cuando la atestación está desactivada (AB `0x78e`) o la cadena es null; cadena cacheada por clave estática del cliente | `X/Nqv.A00`, `X/18X.A04` | found |
| 8 `User-Agent` | `WhatsApp/2.27.2.2 Android/<release> Device/<manufacturer>-<model>`; cada token regex `[^,\.\w\-\(\)]` ▶ `_`, fallback `unknown`; el registro usa `0nP.A02()` (sin sufijo `.beta`); Business `0nC` usa el literal `SMBA` en lugar de `Android` | `X/0nP.A00/A02`, `0nC.A00` | found |
| 9 Ausente | las cabeceras `WaMsysRequest` / `request_token` no aparecen en la ruta Kotlin | | found (ausencia) / unknown (ruta WAMSYS) |

Codificadores de valores en `Nw7`: `A00` int 0/1 ▶ `false`/`true` (otros se omiten); `A01` string; `A02` string anulable; `A03` UUID ▶ 16 bytes big-endian ▶ Base64url NO_PADDING|NO_WRAP (UUID inválido descartado, registrado); `A04` bytes ▶ Base64url; `A05`/`A06` bytes ▶ percent-encoding de todo salvo `[A-Za-z0-9-._~]` (`X/NGW.A00`), clave añadida al conjunto raw. Parámetros de bytes: `authkey`, `e_*`, `client_capabilities`, `client_start_message`, `auth_response`, `encrypted_verifier_data` son Base64url; `id`, `backup_token`, `foa_backup_token`, `wipe_token` van en percent-encoding; `expid` es un UUID como 16 bytes ▶ Base64url (`found`).

Tráfico que no es `v.whatsapp.net` en el flujo: GET del operador de silent-auth sobre una `Network` celular enlazada (`HttpURLConnection`, redirecciones no seguidas, connect 15000 ms / read 30000 ms, cabecera `X-FB-Request-Analytics-Tags`); el IQ `verify_pn` sobre la conexión de chat (sección 7.3); operaciones `w:mex` tras el login. `Libs/*.so` no contiene ninguna ruta `/v2/*` en claro porque `libwhatsapp.so` guarda los strings de endpoints en una tabla cifrada con AES (sección 13.5).

---

## 4. Catálogo de endpoints

Base `https://v.whatsapp.net`; toda llamada de registro es `POST` con la envoltura de 3.4 salvo que se indique otra cosa. "Bridge" es el método estático ofuscado de `KotlinRegistrationBridge` (nombre tomado de su etiqueta de log). Los flags son el par `NJz` `(attestation, retryable)`. Las rutas se decodifican desde `X/Now` (XOR `0x12`), alias `X/NKx`; la tabla de Business `X/GB7` es idéntica. Todas las filas `found`; la columna de propósito es `inferred` a partir de nombres.

| Endpoint | Bridge (nombre en log) | Fachada / nombre QPL | Flags | Propósito | Cuándo se llama | Resumen de la petición | Resumen de la respuesta |
|----------|-------------------|-------------------|-------|---------|-------------|-----------------|------------------|
| `/v2/exist` | `A0A` performSameDeviceCheck | `reg_http_check_if_exists`, `O52.A0p`, `CheckIfReinstalledTask` | T/T | comprobación del número, comprobación "mismo dispositivo" / reinstalación, elegibilidad de todos los métodos | tras introducir el número; también `BanAppealExistRequester` (`context=ban_appeal`) | cc, in, lg, lc, ids, token, id, backup_token, foa_backup_token, client_capabilities, advertising_id, key bundle, ~40 extras | status ok/fail + ~90 claves (6.1) |
| `/v2/code` | `A08` generateAuthCode | `reg_http_request_code`, `RequestCodeRepository` | T/T | solicitar un OTP / iniciar un método | tras elegir el método, reenvío | cc, in, lg, ids, token, method, context, flash booleans, client_start_message, extras | status sent/attached/ok/fail, campos wait/length/cli (6.2) |
| `/v2/register` | `A07` registerPhoneNumber | `reg_http_verify_code`, `VerifyCodeRepository`; `O52.A0r`/`A0s` | T/T | enviar OTP / token / aserción; crea la sesión de la cuenta; rutas de security-code | tras introducir el código | cc, in, lg, ids, code, auth_response, context, method, key bundle, extras | status ok/fail + login, lid, flags (6.3) |
| `/v2/security` | `A0B` verifySecurityCode | `reg_http_verify_security_code`, `reg_http_reset_security_code` | T/T | verificación / reset del PIN 2FA | tras la razón `security_code` | cc, in, lg, ids, code, reset, wipe_token | status + guess_wait, wipe_* (6.4) |
| `/v2/challenge` | `A0F` challengeRequest | `reg_http_challenge_request` (`O52.A0n`, `ChallengeRepository`) | T/T | challenge por email (`email_enter`, `email_verify`, `oauth_token`) | tras la razón `challenge` | ids + hasta 4 pares de UI | status sent/fail/ok, challenge, retry_after |
| `/v2/consent` | `A06` makeConsentRequest, `A09` sendConsentResult | `reg_http_consent_request` (`O52.A0o`) | T/T | edad (dob) / decisión de consentimiento / PAA | tras la razón `consent*` | dob, security_code, supports_paa, consent_id, consent_decision, consent_version | status + consent_id, pending, paa_* (6.5) |
| `/v2/autoconf` | `A0E` makeAutoconfRequest | `reg_http_autoconf_request` (`X/MsK`) | T/T | aserción silenciosa iniciada por el servidor (FeO2) | exist devolvió `server_start_message` | consent, client_capabilities (obligatorio) | status sent/fail, register_start_message, attribute_list |
| `/v2/autoconf_verifier` | `A0I` makeAutoconfVerifierRequest | `reg_http_autoconf_verifier_request` | T/T | paso de verificador de autoconf | autoconf | encrypted_verifier_data | status ok/fail |
| `/v2/passkey_auth` | `A0J` passkeyAuth | `reg_http_passkey_auth_result` (`O52.A0q`) | T/T | login con discoverable-credential | inicio de sesión con passkey | lg, context, credential | status ok/fail, credential_create, login, cred_token |
| `/v2/wfs` | `A0H` wfsAuth | `reg_http_wfs_auth` (`X/Ogr`) | T/**F** | auth WFAC / waffle (Meta SSO); machine id | flujo WFAC | ids, id, backup_token | status ok, login, wa_ac_machine_id, lid |
| `/v2/reg_onboard_abprop` | `A0G` performABPropCheck | `reg_http_check_pre_chatd_ab_props` (`O52.A06`) | T/T | AB props pre-chatd / config de experimentos | antes de / al introducir el número | ids, rc, ab_hash, entrypoint | status ok, ab_key, ab_hash, exp_cfg, sim_check |
| `/v2/device_logout_send` | `A0D` sendAccountDefenceDeviceConfirmation | `reg_http_send_acct_defence_device_confirm` (`X/OhH`) | T/T | pedir al dispositivo antiguo que confirme | ante `device_confirm_or_second_code` | token, advertising_id | status sent/ok/fail, reason |
| `/v2/device_logout_fetch` | `A0C` fetchAccountDefenceDeviceConfirmation | `reg_http_fetch_acct_defence_device_confirm` (`X/OhD`) | T/T | consultar el estado de la confirmación | tras send, ante `retry_after` | token, advertising_id, mistyped, reason | status ok/fail, retry_after, login |
| `/v2/client_log` | `A03` sendClientFunnelLog | logger de funnel | **F**/T | telemetría de funnel | transiciones de pantalla | current_screen, previous_screen, action_taken | solo success/failure |
| `/v2/pre_pn_client_log` | `A04` sendPrePNClientFunnelLog | `X/OuD` | **F**/T | telemetría de funnel previa al número | antes de conocer el número | lg, lc, expid, access_session_id, event_name, screens | solo success/failure |
| `/v2/invite_preview` | ninguno (`X/NpY`, `X/OfY`) | vía `Nz2.A03` | sin fila | vista previa de invitación a grupo / org, **GET** | deep link de invitación | query `type` (`public_group` / `org` / `group_creation`), `code`, `expid` opcional | status ok, group_subject, group_profile_pic_url / name, icon_url |
| `https://www.whatsapp.com/status.php?v=2` | ninguno | `X/MKX` | n/a | disponibilidad del servidor, **GET** | al inicio | ninguno | claves JSON iteradas |
| URL del operador desde `/v2/code` (`uri` / `silent_auth_uri`) | ninguno | `X/OvV`, `VerifySilentAuthRepository` | n/a | comprobación del operador para silent-auth, GET sobre celular | silent_auth | ninguno | redirección `Location` comparada con el patrón `/v2/register` |

Notas (`found`):

- `/v2/exist` tiene dos llamadores: la ruta de registro (`RetryingHttpClient`, con reintento y fronting) y `BanAppealExistRequester` (`X/15s.A03` directamente, sin reintento ni fronting, envía `ban_appeal_token`).
- El PIN de seguridad se verifica o bien por `/v2/security` o bien por `/v2/register` con `security_code` / `reset` / `wipe_token` (`O52.A0r`/`A0s`); el flag selector involucra la AB `0x6667` más un flag del llamador (el segundo flag es desconocido).
- Las letras de los métodos del bridge cambian por build (2.26.36.1: `verifySecurityCode` = `A0C`; 2.27.2.2: `A0B`); las etiquetas de log `KotlinRegistrationBridge/<name>` son el ancla estable.
- Los nombres QPL por endpoint están repartidos entre `RequestCodeRepository`, `VerifyCodeRepository`, `X/MsK`, `X/Ogr`, `X/OhH`, `X/OhD`, `X/OuD`, `X/O52`, todos condicionados por `O52.A0h`.
- `/v2/acverify_request` y `/v2/acverify` (tabla de 2.26.36.1) están ausentes en 2.26.49.6 y 2.27.2.2; el direccionamiento sucesor es `unknown`.

---

## 5. Parámetros de petición por endpoint

Los valores son strings en la red. Obligatorio significa requerido por el constructor del cliente (`found`); si el servidor rechaza un campo omitido es `unknown`. `*` = condicional.

### 5.1 Bloques de ensamblado (helpers del bridge, `found`)

H-phone `A01(type,cc,in)` añade `cc`, `in` (se omite para el tipo de identidad `WA_TWO_FA_CONTACT_POINT`); H-phone3 `A02(cc,in,lg)` añade `cc`, `in`, `lg`; H-ids `A0R` añade `lc`, `fdid`, `expid`, `access_session_id` (`lg` lo precede); H-tokens `A0S` añade `id`, `backup_token` (bytes en percent-encoding); H-login `A0Q` añade `login`, `type` (solo cuando el enum de identidad no es null); H-keys `NrP.A00` añade el paquete de claves (5.4; el fallo registra `e2e keys not available`, la petición se envía igualmente); H-extras `Nw7.A06` añade cada entrada de extras en percent-encoding, se aplica al final y sobrescribe duplicados.

### 5.2 Orden y extras por endpoint
| Endpoint | Orden a nivel de bridge | Claves de extras (fachada) | Tier |
|----------|--------------------|----------------------|------|
| `/v2/exist` | H-phone, `lg`, H-ids, H-tokens, `foa_backup_token`*, `client_capabilities`*, `advertising_id`*, H-login, H-keys, H-extras | `token`, `context`*, `tmobile_exp`*, `mistyped`, `offline_ab`*, `client_metrics`, `read_phone_permission_granted`*, `sim_state`*, `sim_status`*, `nta_registration`*/`nta_nonce`*, `backup_token_error/source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `push_token`*, `device_name`, `network_operator_name`, `sim_operator_name`, `gpia`*, `recaptcha`*, `cred_token`*, `tos_version`*, `entrypoint`*, `old_phone_number`*, `language_selector_*`, bloque de dispositivo (5.5) | found |
| `/v2/code` | `cc`,`in`,`lg` (directos), H-ids, H-tokens, `token` (obligatorio), `method` (obligatorio), `context`*, para tipo PHONE: `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `reason`, `hasav`*, `client_metrics`, `mcc`,`mnc`,`sim_mcc`,`sim_mnc`, `education_screen_displayed`, `prefer_sms_over_flash`, `push_code`*, `sim_status`*, `old_phone_number`*, `feo2_query_status`, `recaptcha`*, `gpia`*, bloque de dispositivo | found |
| `/v2/register` | H-phone, `lg`, H-ids, H-tokens, `code` (obligatorio), `auth_response`*, `context`*, `method`*, `advertising_id`*, H-login, H-keys, H-extras | `mistyped`*, `vname`*, `client_metrics`, `entered`, bloque mcc/mnc, `network_operator_name`, `sim_operator_name`, `has_play_store`, `passkey_login_status`, `old_phone_number`*, `device_ram`, `first_api_level`, `gpia`*, `recaptcha`*, `tos_version`*, `entrypoint`*, `cred_token`*, `security_code`* (vía `O52.A0s`), `reset` / `wipe_token` (vía `O52.A0r`; `reset` solo si AB `0x6667`) | found |
| `/v2/security` | H-phone3, H-ids, H-tokens, `code`*, `reset`, `wipe_token`*, `advertising_id`*, H-keys, H-extras (sin H-login) | mapa del llamador | found |
| `/v2/consent` (petición) | H-phone, `lg`, H-ids, H-tokens, `dob`* (no vacío), `security_code`*, `advertising_id`*, `context`, `supports_paa`="1"*, H-login, H-keys, H-extras | `tos_version`*, `rc`, `age_lower_bound`*, `entrypoint`*, `cred_token`* | found |
| `/v2/consent` (resultado) | como arriba con `context`, `consent_id`, `consent_decision`, `consent_version` (decimal), `security_code`*, `advertising_id`* | como arriba | found |
| `/v2/autoconf` | H-phone3, H-ids, H-tokens, `consent`, `client_capabilities` (obligatorio), H-keys, H-extras | ninguno | found |
| `/v2/autoconf_verifier` | H-phone3, H-ids, H-tokens, `encrypted_verifier_data`, H-keys | ninguno | found |
| `/v2/challenge` | H-phone3, H-ids (sin H-tokens), H-keys, H-extras | hasta 4 pares nombre/valor (nombres no trazados), `rc`, `entrypoint`* | found / unknown (nombres de los pares) |
| `/v2/passkey_auth` | `lg`, H-ids, `context`, H-keys (sin cc/in/id/backup_token) | `credential` | found |
| `/v2/wfs` | H-phone3, H-ids, H-tokens, H-keys, H-extras | ninguno | found |
| `/v2/reg_onboard_abprop` | H-phone3, H-ids (sin H-tokens), H-keys, H-extras | `rc`, `ab_hash`*, `entrypoint`* | found |
| `/v2/device_logout_send` / `_fetch` | H-phone3, H-ids, H-tokens, `token`, `advertising_id`*, H-keys, H-extras | fetch: `mistyped`, `reason` | found |
| `/v2/client_log` | `cc`*, `in`*, `lg`, H-ids, H-tokens, H-keys, `current_screen`, `previous_screen`, `action_taken` | `action_taken` | found |
| `/v2/pre_pn_client_log` | `lg`, `lc`, `expid`, `access_session_id`, `current_screen`, `previous_screen`, `action_taken`, `event_name`* (sin cc/in, fdid, id, key bundle) | `event_name` | found |
| `/v2/invite_preview` (GET) | query `type`, `code` (pref `invite_code_from_referrer`), `expid`* (UUID en Base64url, solo desde `X/NpY`) | | found |

### 5.3 Parámetros centrales
| Nombre | Tipo / codificación | Obligatorio | Fuente / derivación | Tier |
|------|-----------------|-----------|---------------------|------|
| `cc` | string | sí (no para identidad de punto de contacto) | `Nf2.A00` desde la entrada del teléfono | found |
| `in` | string, número nacional | sí (misma regla) | `Nf2.A01`; también entrada de `token` | found |
| `lg` | string | sí | `O52.A0I` ▶ `0Es.A0C()` idioma de la app, validado por regex | found |
| `lc` | string | sí | `O52.A0J` ▶ `0Es.A0B()` `Locale.getCountry()`, inválido ▶ `ZZ` | found |
| `fdid` | texto UUID | sí (no en el log pre_pn) | pref `phoneid_id` vía `X/1d3` (UUID aleatorio en la primera lectura) | found |
| `fid` (extra) | `phoneyid_id` + `\|` + timestamp | si el objeto existe | `X/Jar.B46()`, prefs `phoneyid_id`, `phoneyid_timestamp` | found |
| `expid` | UUID ▶ 16 B big-endian ▶ Base64url | sí | pref `perf_device_id`: `UUID.nameUUIDFromBytes(ANDROID_ID)` o aleatorio (`X/0x8.A03`); persistido, no por petición | found |
| `access_session_id` | UUID ▶ Base64url | solo si no es null | `X/0v5.A02()` UUID aleatorio, reseteado por `resetSessionId` | found |
| `id` | bytes, percent-encoding | donde H-tokens | token de recuperación de 20 bytes por número en el archivo `rc2` (`getFilesDir()`), envuelto con AES; generado por `00P.A0I()` (`KeyGenerator` 160 bit), `O52.A0x` | found |
| `backup_token` | bytes, percent-encoding | donde H-tokens | prefs `0DE.A0u()`; se generan 20 B si falta, se guarda `0DE.A0p` | found |
| `foa_backup_token` | bytes en percent | exist, si no es null | capa de repositorio; clase de origen desconocida | found / unknown |
| `client_capabilities` | bytes Base64url | exist*, autoconf (obligatorio) | proveedor FeO2 `X/Nv5.A01`; blob opaco | found / unknown (estructura) |
| `client_start_message` | bytes Base64url | code, método `autoconf` | `Nv5.A03(serverStartMessage)`; opaco | found |
| `auth_response` | bytes Base64url | register, verificación de autoconf | `Nv5.A02(authChallenge)`; opaco | found |
| `encrypted_verifier_data` | bytes Base64url | autoconf_verifier | blob `$verifier`; origen desconocido | found / unknown |
| `advertising_id` | string | opcional | `O52.A0t`: proveedor alternativo si `NKR.A00`, si no GAID salvo que la región de `cc` sea `eu` (entonces se omite) | found |
| `login`, `type` | string, int (`N3i`: PHONE 0, WA_TWO_FA_CONTACT_POINT 1) | opcional | `$twoFaLoginKey`, `$userType` | found |
| `token` | Base64 NO_WRAP de un HMAC-SHA1 | code (obligatorio), exist (extras), device_logout_* | sección 8.4 | found |
| `method` | string | obligatorio en code, opcional en register | code: `sms`, `voice`, `flash`, `wa_old`, `autoconf`, `email_otp`, `send_sms`, `acc_tr`; register: `email_otp`, `send_sms`, `password`, `silent_auth`, `recaptcha`, `oauth_email`, `voice`, `flash`, `sms`, `passkey`, `discoverable_credential`, `acc_tr`, `silent_auth_ts_43`, `autoconf` | found |
| `context` | string | condicional | `invite_registration` (pref `server_invite_otp`, AB `0x5100` en register), `unban_registration` (pref `unban_otp`, flag `NKR.A02`), `web_registration` (pref `web_registration_otp`, AB `0x4c20`), `poll_2fa`, `sim_binding` (`O52.A0d`); `ban_appeal` solo desde `BanAppealExistRequester`; consent / passkey pasan el suyo | found |
| `code` | string | obligatorio en register | dígitos del OTP; para `password` la contraseña cifrada (`O52.A0L`; cifrado desconocido); flash: dígitos del número llamante; silent_auth: Base64 del `Location` final | found / unknown (cifrado) |
| `reset`, `wipe_token`, `security_code` | strings / bytes en percent | rutas 2FA | `wipe_token` emitido por el servidor; PIN | found |
| `dob`, `supports_paa`, `consent_id`, `consent_decision`, `consent_version`, `age_lower_bound` | string / decimal | consent | UI; formato de `dob` desconocido | found |
| `clicked_education_link`, `manage_call_permission`, `call_log_permission` | `true` / `false` | code, solo PHONE | UI de flash y estado de permisos (el int 2 se omite) | found |
| `credential` | string de aserción de passkey | passkey_auth | `O52.A0q`; formato desconocido | found / unknown |
| `current_screen`, `previous_screen`, `action_taken`, `event_name` | string | endpoints de log | logger de funnel | found |

### 5.4 Paquete de claves Signal (`NrP.A00`, añadido donde aplica H-keys)

Todos los valores son material público más una firma; no se sube ninguna clave privada ni ningún prekey de un solo uso.

| Param | Codificación | Fuente | Condición | Tier |
|-------|----------|--------|-----------|------|
| `authkey` | Base64url | componente del par de claves estático del cliente de `AuthKeyStore` en `18W.A0E()` (mismos bytes que `18W.A0H()`): la clave pública estática Noise de chatd | siempre (lanza `AuthKeyStore/failed to get client static key pair` si falta) | found / inferred (rol) |
| `e_ident` | Base64url | `0c1.A0q()` clave pública de identidad de libsignal, Curve25519, 32 bytes | siempre | found |
| `e_keytype` | Base64url de `{0x05}` (en la red `BQ`) | constante `EJD` | siempre | found |
| `e_regid` | Base64url | `0c1.A0r()` registration id, 4 bytes | siempre | found |
| `e_skey_id` / `e_skey_val` / `e_skey_sig` | Base64url | `0c1.A0X()` signed prekey (`Dut.A01/A00/A02`): id de 3 bytes, pública de 32 bytes, firma XEdDSA (64 bytes); una firma null aborta el paquete (`signedPreKey signature is null`) | siempre | found; algoritmo `inferred` a partir de los nombres nativos |
| `e_pq_last_resort_id` / `_val` / `_sig` | Base64url | `EJD.A00()` prekey post-cuántico last-resort (`NhT` desde `0fL`) | AB `0x859e` activa y las tres presentes | found / inferred (semántica) |

Almacenamiento local del mismo material: `axolotl.db` (`identities`, `signed_prekeys`, `prekeys`, `kyber_prekeys`, según 2.26.36.1, no re-verificado), ver [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md).

### 5.5 Extras de dispositivo, SIM y entorno (`X/O52`)
| Param | Valor / derivación | Condición | Endpoints | Tier |
|-------|--------------------|------|-----------|------|
| `mistyped` | pref `RegisterPhone.mistyped_state` | no null | exist, code, register, fetch | found |
| `client_metrics` | JSON `{"attempts":N,"app_campaign_download_source":S?}` (`X/NYG.A02`); `was_activated_from_stub` en el JSON de `offline_ab` | siempre | exist, code, register, security | found |
| `mcc`, `mnc`, `sim_mcc`, `sim_mnc` | strings de operador de `TelephonyManager`, mnc `%03d`, por defecto `000` | telefonía | code, register | found |
| `network_operator_name`, `sim_operator_name`, `device_name` (`Build.DEVICE`), `has_play_store` | strings / bool | siempre | exist, register | found |
| `read_phone_permission_granted`, `sim_state` | `"1"`, `getSimState()` | `READ_PHONE_STATE` concedido | exist | found |
| `sim_status` | pref `pref_cached_sim_status`, si no `not sent` | | exist, code, register | found |
| `simnum`, `hasinrc`, `pid`, `rc`, `network_radio_type` | `"1"`/`"0"` según si el número del dispositivo es legible (el número no se envía); si existe el archivo `rc2`; `Process.myPid()`; enum del canal de release; int del tipo de red | siempre | exist, code, register, security | found |
| `sim_type`, `airplane_mode_type`, `cellular_strength`, `roaming_type` | strings int | AB `0x1153` (strength: API >= 28) | exist, code, register | found |
| param `Settings.Global` ofuscado en runtime | decimal de un setting global cuyo nombre se decodifica en runtime | AB `0x1f3f` | exist, code, register | found / unknown (nombre) |
| `device_ram`, `first_api_level` | GiB `DecimalFormat("#.##")`; primer nivel de API | siempre | exist, code, register, security | found |
| `entrypoint`, `tos_version`, `rc` | `create_paa` / `suma`; `"5"` si se aceptaron los ToS; canal de release | condicional | varios | found |
| `push_token`, `push_code` | pref `c2dm_reg_id` (FCM); pref `registration_push_notif_code` | no vacío | exist; code | found |
| `gpia` | token de integridad (`X/NpW`, enum de caso de uso `N4U`) | AB `0xea9` | exist, code, register, security | found / inferred (Play Integrity) |
| `cred_token` | almacén de credenciales `O1n` con clave `cc\|\|in` | AB `0x63dd` | exist, code, register, security, consent | found |
| `recaptcha` | token de `VoipRecaptchaClientHandler` | no vacío | exist, code, register | found |
| `old_phone_number` | `cc\|\|in` anterior (cambio de número) | flag | exist, code, register | found |
| `backup_token_error`, `backup_token_source`, `feo2_query_status`, `is_foa_fdid_app_installed`, `tmobile_exp`, `offline_ab`, `nta_registration`, `nta_nonce`, `language_selector_*` | prefs / JSON | condicional | exist | found |
| `vname` | Base64url del protobuf del certificado de nombre verificado | presente (Business en la práctica; strings en ambos árboles) | register, security | found |
| extras nativos | `Map<String,byte[]>` de `JniBridge.jvidispatchOOO(0x10)` tras `jvidispatchIOO(7)` (`O52.A0W`); claves desconocidas | siempre | exist, code, register, consent, security | found / unknown (claves) |

Otros literales presentes en `KotlinRegistrationBridge` / `X/O52` sin punto de llamada trazado: Business y coexistencia (`coex_products`, `coex_usecase`, `is_eu_smb`, `is_meta_verified`), web e invitación (`web_registration`, `web_registration_otp`, `invite_registration`, `server_invite_otp`, `server_invite_otp_consumed`, `unban_otp`, `unban_registration`), telemetría (`source`, `exist_entrypoint`, `request_source`, `language_selector_time_spent`, `language_selector_clicked_count`) y literales de fraude / reinstalación (`rc2`, `jest_e2e`, `suma`, `eu`) cuyo significado es `unknown`. Un inventario de 2.26.36.1 contó 43 parámetros del constructor más el mapa de telefonía; el conjunto mínimo por endpoint es `unknown` (requiere una captura).

### 5.6 Ejemplos de forma de la petición (solo placeholders)

```
POST https://v.whatsapp.net/v2/exist            (Tigon, traffic label "registration")
User-Agent: WhatsApp/2.27.2.2 Android/<rel> Device/<mfr>-<model>
Content-Type: application/x-www-form-urlencoded
Authorization: <b64 DER cert chain of the Keystore attestation key>
body:  ENC=<b64url( ephPub32 || AES-GCM(key = X25519(ephPriv, serverStaticPub), plaintext = query) )>&H=<b64url sig over the ENC string>
  plaintext query = cc=<cc>&in=<number>&lg=<lang>&lc=<country>&fdid=<uuid>&expid=<b64url16>&access_session_id=<b64url16>
        &id=<%XX>&backup_token=<%XX>&token=<b64>&authkey=<..>&e_ident=<..>&e_keytype=BQ&e_regid=<..>&e_skey_id=<..>
        &e_skey_val=<..>&e_skey_sig=<..>&<extras>

/v2/code      plaintext: cc, in, lg, lc, fdid, expid, [access_session_id], id, backup_token, token=<b64>, method=<sms|voice|flash|...>, [context], <key bundle>, <extras>
/v2/register  plaintext: cc, in, lg, lc, ..., code=<otp>, [method], [auth_response], <key bundle>, <extras>
/v2/security  plaintext: cc, in, lg, ..., code=<pin> | reset=<mode>&wipe_token=<%XX>
```

---

## 6. Respuestas por endpoint

### 6.0 Manejo común
| Aspecto | Comportamiento | Tier |
|--------|-----------|------|
| Contenedor | objeto JSON; `status` y `reason` son strings en cada llamada (`autoconf*` leen `reason` como int vía `optInt`; `reg_onboard_abprop` no tiene reason) | found |
| Valores de `status` | `/v2/exist` ok, fail (otro ▶ log `unknown-exist-status`, int de fallo 17); `/v2/code` sent ▶ YES, attached ▶ YES_WITH_CODE, ok ▶ OK, fail ▶ switch de reason, otro ▶ ERROR_UNSPECIFIED; `/v2/register` ok ▶ 0, fail ▶ switch de reason, si no int 2; `/v2/security` ok ▶ `N56.OK`; `/v2/consent` ok ▶ 0; `/v2/challenge` fail 0, ok 1, sent 2; `/v2/autoconf` sent 1, fail 0; `/v2/autoconf_verifier` ok 1, fail 0; `/v2/passkey_auth` ok 1, fail 0; `/v2/wfs` y `/v2/reg_onboard_abprop` solo ok; `/v2/device_logout_send` sent 1, ok 2, fail+reason 10..14; `/v2/device_logout_fetch` ok 1, fail+reason 10..13; `/v2/invite_preview` ok + `group_subject` no vacío | found |
| Strings ausentes | el status `verified` y la clave `new_jid` no aparecen en el bridge Kotlin (`verified` sí aparece en el parser nativo); el id de cuenta llega como `login` (+ `lid`) | found (ausencia) |
| Unidad de espera | `*_wait` y `retry_after` son strings parseados con `X/O4x.A02(String,default)`; `VerifyPhoneNumber.A0X` multiplica por 1000 (segundos en la red, `inferred`); un fallo de parseo registra `time-not-int` y usa 60000 ms | found / inferred |
| Objetos anidados | `version_upgrade` (válido solo con `btn_primary_text` y `btn_primary_url`; claves `title`, `body`, `hide_date`) ▶ diálogo de actualización forzada (`X/Njw`, `A14`); `custom_block_screen` (`title`, `body`, `btn_primary_text/url`, `btn_secondary_text/url`) ▶ `CustomRegistrationBlockActivity` (`ML3.A07`) | found |
| Info de violación `X/OBf` | `violation_type`, `violated_policy`, `violation_reason`, token de apelación / idv, int de origen, `is_eu_smb`; `appeal_token` se ensambla en `KotlinRegistrationBridge.A0M` a partir de `idv_token`, `violation_type`, `violated_policy`, `is_eu_smb` (formato de salida desconocido) | found / unknown |

### 6.1 `/v2/exist` ▶ `X/Nr5` (ExistResult), parser `A0A`
| Clave (tipo) | Significado (inferido salvo que lo dé un handle de UI) | Reacción del cliente / pref | Tier |
|------------|-----------------------------------------------|------------------------|------|
| `status`, `reason` | ok / fail + razón (6.6) | fail: `Mz4` registra `exist: Failure reason:`, muestra diálogos de bloqueo / versión | found |
| `login` | id de cuenta para la identidad de punto de contacto | | found |
| `cert` (objeto) | certificado de mismo dispositivo | `same-device-check/has-cert/`, almacenado | found / inferred |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform` (bool) | flags de migración de cuenta | `SuccessfulRegistrationStateUtils` | found |
| `is_device_trusted` (bool) | dispositivo de confianza | `pref_is_device_trusted` | found |
| `retry_after`, `sms_wait`, `voice_wait`, `wa_old_wait`, `email_otp_wait`, `send_sms_wait`, `silent_auth_wait`, `flash_wait` | esperas de reenvío por método | prefs de espera `Nvz` (`pref_<m>_wait_time`), temporizadores | found |
| `sms_length`, `voice_length`, `wa_old_length`, `email_otp_length` (int) | longitud esperada del código | `registration_sms_code_length`, `registration_voice_code_length` | found |
| `server_time` (long), `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait` (long), `min_poll` (long) | temporización de reset / wipe de 2FA | prefs `registration_wipe_*` | found |
| `passkey_auth_challenge`, `passkey_credential` | challenge / opciones de credencial WebAuthn | `PasskeyUseCase` | found |
| `first_dbs_eligible` (bool), `link_choice` (int), `num_visible_dbs_methods` (int) | hoja "verificar de otra forma"; elección de enlace de re-registro | `pref_num_visible_dbs_methods`, `RegLinkChoiceActivity` | found / inferred |
| `password_eligible` (int anulable), `need_chat_restore_pn_verify` (int) | método password; verificación de restauración | `pref_password_eligible` | found |
| `flash_type` (int) | versión de flash V1 / V2 | `pref_flash_type` | found |
| `server_start_message`, `autoconf_type`, `autoconf_cf_type` (int) | inicio de autoconf | `pref_server_start_message`, `autoconf_cf_type` | found |
| `email` | email de recuperación enmascarado | pantalla de email-OTP | found |
| `in_app_ban_appeal` (int) | ==1 abre la apelación de ban in-app | flujo `userban` | found / inferred |
| `wa_old_eligible`, `wa_old_device_name`, `email_otp_eligible`, `silent_auth_eligible`, `silent_auth_ts_43_eligible`, `acc_tr_eligible`, `send_sms_eligible` (ints) | elegibilidad por método | prefs `O3d` (`pref_wa_old_eligible`, `pref_email_otp_eligibility`, `pref_silent_auth_eligible`, ...) | found |
| `carrier_silent_auth_eligible` (int), `silent_auth_uri` | silent auth por operador | `pref_silent_auth_uri` | found |
| `cli_cc`, `cli_prefix`, `cli_match_length` | datos de coincidencia del caller-id de la llamada flash | `pref_cli_*` | found |
| `pending`, `consent_id` (int), `consent_version` (int), `appeal_token`, `age_source`, `jurisdiction` | compuerta de consentimiento / edad | manejador `NlO` | found |
| `lid_blocklist` (bool), `lid`, `paa_role` (int), `paa_pending`, `coex_products`, `coex_usecase`, `source_acct` (int) | LID, cuenta gestionada por un padre, coexistencia | | found |
| `second_factor_methods`, `fallback_methods`, `recommended_method` (arrays), `verify_pn_device` (int) | fallback de 2FA, orden de métodos, número vinculado a la SIM | `pref_second_factor_methods`, `pref_recommended_methods`, `pref_verify_pn_device` | found |
| `violation_type`, `violated_policy`, `violation_reason`, `is_eu_smb`, `version_upgrade`, `custom_block_screen` | pantallas de ban / actualización | | found |

Int de status de exist (enum de UI, no `Nok`) manejado en `Mxp.A4r(Nf2, Nr5, int status, long)`, gemelo de Business `X/FOv`; ints `found`, nombres `inferred` a partir de las etiquetas de log de las ramas: 1 reinstalado (verificado, salta a nombre / home); 2 `phoneNumberRefusedMessage` (rama no re-leída); 3, 4 error de conectividad / no especificado; 5 `blocked` (S10 + apelación de ban, o diálogo de ban por menor de edad); 6, 7, 8 número demasiado largo / demasiado corto / formato incorrecto; 9 `temporarily-unavailable` (diálogo + alarma `REGISTRATION_RETRY`); 11 `too-recent` (diálogo con espera + alarma); 12 `old-version` (diálogo de actualización); 14, 15 `bad-token`, `invalid-skey`; 16 `onStatusNeedsTwoFa` (`secondFactorMethodCount=N`, S18 + `VerifyTwoFactorAuth` o 2FA dinámico); 19, 20 flujo `onStatusNeedsAccountDefenceVerification` tipo 2 / 1 (S13 segundo código / S14 confirmación de dispositivo); 22 `wamsys initialization fails`; 23, 25 strings de contacto almacenados y enrutamiento de consentimiento / edad / vinculación primaria (qué razón corresponde a cuál: desconocido); solo Business: diálogo `limited-release`.

### 6.2 `/v2/code` ▶ `X/OBg` (RequestCodeResult), parser `A08`
| Clave (tipo) | Significado | Reacción del cliente | Tier |
|------------|---------|-----------------|------|
| `status`, `reason` | enum `X/N3M` (31 valores) | 6.7a | found |
| `login`, `retry_after`, `length` (int), `code` | id de cuenta; espera; longitud del código; `code` en el status `attached` (autorrelleno, `YES_WITH_CODE`) | | found |
| `sms_wait`, `voice_wait`, `wa_old_wait`, `flash_wait`, `silent_auth_wait`, `send_sms_wait`, `email_otp_wait` | esperas por método; una espera null o `"-1"` elimina ese token de método de la lista local (`RequestCodeRepository.A00`) | temporizadores | found |
| `param`, `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout`, `notify_after` | datos de coincidencia y timeouts de flash; nombre del parámetro erróneo | `X/NnQ.A01`, flash V1/V2 | found |
| `wipe_token`, `wipe_wait`, `reset_method`, `wipe_type`, `auth_challenge`, `passkey_auth_challenge`, `passkey_credential`, `aux_attributes`, `image_blob`, `audio_blob` | wipe de 2FA, material de challenge, blobs multimedia (uso desconocido) | | found / unknown |
| `autoconf_type` (int), `email_otp_eligible` (int), `email`, `send_sms_number`, `uri`, `code_list`, `ts_43_cred`, `ts_43_nonce` | autoconf, email OTP, número de MO-SMS, URI de silent-auth, lista de OTP de account-transfer, entradas TS.43 | | found |
| `first_party_migration_initiated`, `fpm_initiated_cross_platform`, `lid_blocklist`, `lid`, `next_method`, `second_factor_methods`, `fallback_methods`, `recommended_method`, `num_visible_dbs_methods`, `violation_type`, `violated_policy`, `is_eu_smb`, `appeal_token`, `version_upgrade`, `custom_block_screen` | como en 6.1 | | found |

### 6.3 `/v2/register` ▶ `X/NyA` (VerifyCodeResult), parser `A07`
| Clave | Significado | Reacción del cliente | Tier |
|-----|---------|-----------------|------|
| `status`, `reason`; flag `next_method_required` (= fail y reason `next_method_required`) | int de resultado 0..22 (6.7b) | | found |
| `login`, `lid` | identidad de la cuenta (usuario del JID del teléfono y LID) | `Nwq.A00/A01` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| `cert` | certificado de nombre verificado / mismo dispositivo | almacenado | found / inferred |
| `sim_binding_warning` (int) | aviso de vinculación a la SIM | `SimBindingWarningActivity` | found / inferred |
| `retry_after`, `guess_wait`, `server_time`, `min_poll`, `wipe_expiry_time`, `wipe_wait`, `wipe_type`, `wipe_token`, `reset_method` | temporización de bloqueo y reset de 2FA | `registration_wipe_*` | found |
| `security_code_set` (bool), `secure_verifier` (bool), `wa_ac_machine_id`, `password_manager`, `passkey_credential`, `passkey_aaguid` | estado de protección de la cuenta | | found |
| `autoconf_type`, `sms_length`, `voice_length`, `sms_wait`, `voice_wait`, `flash_wait`, `need_chat_restore_pn_verify`, `edge_routing_info`, `ent_access_token`, `ent_canonical_fbid` | esperas, longitudes, edge routing, tokens enterprise (uso de los dos últimos desconocido) | | found / unknown |
| `second_factor_methods`, `fallback_methods`, `is_device_trusted`, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `coex_products`, `coex_usecase`, `paa_role`, `paa_pending`, `lid_blocklist`, `first_party_migration_initiated`, `fpm_initiated_cross_platform`, claves de violación, `version_upgrade`, `custom_block_screen` | como arriba | | found |

### 6.4 `/v2/security` ▶ `X/NVo`, parser `A0B`

Claves: `status`, `reason`, `login`, `guess_wait`, `server_time`, `reset_method`, `wipe_type`, `wipe_token`, `wipe_wait`, `wipe_expiry_time`, `min_poll`, `security_code_set`, flags fpm, `pending`, `consent_id`, `consent_version`, `appeal_token`, `age_source`, `jurisdiction`, `wa_ac_machine_id`, `passkey_credential`, `lid_blocklist`, `paa_*`, `lid`, `coex_*`, claves de violación, `version_upgrade`, `custom_block_screen` (`found`). Enum de resultado `X/N56`: OK (nombre estable `verified`) ▶ PIN aceptado, continuar como register-verified; FAIL_INCORRECT, FAIL_MISMATCH, FAIL_TOO_MANY_GUESSES / FAIL_GUESSED_TOO_FAST (cuenta atrás desde `guess_wait`), FAIL_RESET_TOO_SOON, FAIL_STALE, FAIL_TEMPORARILY_UNAVAILABLE, FAIL_BLOCKED, FAIL_CONSENT_PENDING, FAIL_CONSENT_PRIMARY_LINKING_ALREADY_REGISTERED, otro ▶ ERROR_UNSPECIFIED (`found`).

### 6.5 Endpoints pequeños
| Endpoint | Claves | Reacción del cliente | Tier |
|----------|------|-----------------|------|
| `/v2/consent` (`NVl`) | `status`, `reason`, `login`, flags fpm, `pending` (literal `parent_verification`), `retry_after`, `consent_id`, `consent_version`, `lid`, `appeal_token`, `age_source`, `jurisdiction`, `paa_link_token`, `lid_blocklist`, `paa_role`, `paa_pending`, `url` (prefijo de consentimiento parental `https://whatsapp.com/parent_consent/`) | el status 0 continúa el flujo pendiente | found |
| `/v2/device_logout_fetch` | `status`, `reason` (`not_allowed`, `security_code`, `temporarily_unavailable`, `incorrect`), `login`, flags fpm, `retry_after`, `lid` | ok ▶ dispositivo confirmado, continuar | found / inferred |
| `/v2/device_logout_send` | `status` (`sent`, `ok`, `fail`), `reason` (`too_recent`, `not_allowed`, `security_code`, `too_many`, `temporarily_unavailable`), `login`, `retry_after`, `lid` (sin flags fpm) | sent / ok ▶ el cliente consulta fetch según el calendario de `retry_after` | found |
| `/v2/autoconf` | `status` (`sent`/`fail`), `reason` (int), `register_start_message`, `attribute_list`, `version_upgrade`, `custom_block_screen` | `AutoconfUseCase/onAutoconfCodeSent` | found |
| `/v2/autoconf_verifier` | `status`, `reason` (int), `version_upgrade`, `custom_block_screen` | pref `pref_autoconf_secure_verifier` | found |
| `/v2/challenge` | `status`, `login`, `challenge`, `retry_after` | el challenge de recaptcha / email continúa | found |
| `/v2/reg_onboard_abprop` | `status`, `ab_key`, `ab_hash`, `exp_cfg`, `sim_check` (int), `retry_after` (long) | persiste los datos de AB; `sim_check==1` ▶ comprobación de SIM (`needSimCheck`) | found |
| `/v2/wfs` | `status`, `login`, `wa_ac_machine_id`, `reason`, `lid` | login sin código | found / inferred |
| `/v2/passkey_auth` | `status`, `reason` (`temporarily_unavailable` 0, `disabled` 2, otro -1), `credential_create`, `login`, `cred_token` | login / creación de passkey | found |
| `/v2/client_log`, `/v2/pre_pn_client_log` | claves del cuerpo no leídas; enum de resultado success / failure | ninguna | found |
| `/v2/invite_preview` | `status`=`ok`, `group_subject`, `group_profile_pic_url`; org: `name`, `icon_url` | vista previa de invitación | found |

### 6.6 Vocabulario de `reason` (`X/Nok`, Business `X/GAu`)

46 entradas (código 35 sin uso) más un segundo mapa `new`=1 / `existing`=2 para la clave de respuesta `type`. `string = code` (`found`): incorrect 1, blocked 2, length_long 3, length_short 4, format_wrong 5, temporarily_unavailable 6, old_version 7, too_recent 8, too_many 9, next_method 10, too_many_guesses 11, bad_param 12, missing_param 13, provider_timeout 14, provider_unroutable 15, bad_token 16, too_many_all_methods 17, no_routes 18, mismatch 19, guessed_too_fast 20, missing 21, stale 22, security_code 23, invalid_skey 24, biz_not_allowed 25, limited_release 26, old_platform 27, reset_too_soon 28, flash_disabled 29, device_confirm_or_second_code 30, second_code 31, not_allowed 32, ab_server_error 33, code_checkpoint 34, send_sms 36, waiting_for_sms 37, consent 38, consent_underage_block 39, consent_impossible_age 40, consent_parent_block 41, challenge 42, challenge_email_start 43, consent_minor 44, app_store_age 45, consent_parent_linking_ineligible 46, consent_parent_linking_already_registered 47. Strings de razón fuera del mapa: `sms_required`, `next_method_required` (solo `/v2/register`), `disabled` (solo `/v2/passkey_auth`). Los códigos a nivel HTTP están en 3.2. Los ints de status de UI de `Mxp.A4r` (6.1) son un enum aparte, no códigos `Nok`. Los significados son `inferred` a partir de los nombres.

### 6.7 Mapeos de resultado y reacciones del cliente

**a. Razones de fallo de `/v2/code` ▶ `X/N3M`** (`found`): bad_token ERROR_BAD_TOKEN; bad_param ERROR_BAD_PARAMETER; too_recent ERROR_TOO_RECENT; not_allowed ERROR_NOT_ALLOWED; device_confirm_or_second_code ERROR_DEVICE_CONFIRM_OR_SECOND_OTP; challenge ERROR_CHALLENGE; next_method ERROR_NEXT_METHOD; send_sms ERROR_SEND_SMS_TO_WA; old_version ERROR_OLD_VERSION; no_routes ERROR_NO_ROUTES; invalid_skey ERROR_INVALID_SKEY_SIGNATURE; second_code ERROR_SECOND_OTP; blocked ERROR_BLOCKED; too_many_guesses ERROR_TOO_MANY_GUESSES; security_code SECURITY_CODE; too_many_all_methods ERROR_TOO_MANY_ALL_METHODS; limited_release ERROR_LIMITED_RELEASE; too_many ERROR_TOO_MANY; waiting_for_sms ERROR_WAITING_FOR_SMS; flash_disabled ERROR_FLASH_CALL_DISABLED; missing_param ERROR_MISSING_PARAMETER; temporarily_unavailable ERROR_TEMPORARILY_UNAVAILABLE; provider_unroutable ERROR_PROVIDER_UNROUTABLE; provider_timeout ERROR_PROVIDER_TIMEOUT; format_wrong ERROR_FORMAT_WRONG; otro ERROR_UNSPECIFIED. Manejador `VerifyPhoneNumber.A4t(OBg, method)`:

Las reacciones del cliente a estos resultados (diálogos, cuentas atrás desde `retry_after`, fallbacks de método, pantallas de 2FA / account-defence / ban; manejador `VerifyPhoneNumber.A4t(OBg, method)`) se tabulan por síntoma en 10.1.

**b. Razones de fallo de `/v2/register` ▶ int de resultado (`X/NnM`, manejador `VerifyPhoneNumber.A4s`)** (`found`): 0 OK; 1 init-failed; 2 ERROR_UNSPECIFIED; 3 CONNECTIVITY; 4 mismatch; 5 too_many_guesses; 6 guessed_too_fast; 7 missing; 8 stale; 9 temporarily_unavailable; 10 blocked; 11 security_code; 12 limited_release; 13 device_confirm_or_second_code; 14 second_code; 15 not_allowed; 16 consent; 17 format_wrong; 18 consent_parent_linking_already_registered; 19 incorrect; 20 reset_too_soon; 21 challenge (recaptcha); 22 sms_required.

Manejador `VerifyPhoneNumber.A4s`: 0 entrega `login`, `lid`, `type`, flags fpm e info de violación a `A10` (etapa de nombre de ruta / username); 21 repite la llamada tras un token de recaptcha; 16, 18 y 10 con un token de apelación van al manejador de consentimiento / apelación `NlO.A01`; 22 solicita un OTP por SMS; el flag `next_method_required` elige el siguiente token de `fallback_methods`; 11 inicia 2FA (almacena `second_factor_methods`, `is_device_trusted`); 13 y 14 abren `DeviceConfirmationRegistrationActivity`; los demás resultados usan manejadores de error por método (espera por defecto de mismatch 60000 ms). `found`.

**c. Razones de fallo de `/v2/exist` ▶ int (`KotlinRegistrationBridge.A05`, dominio `X/NGQ`)** (`found`): 1 incorrect, 2 blocked, 3 length_long, 4 length_short, 5 format_wrong, 6 temporarily_unavailable, 7 old_version, 8 bad_token, 9 invalid_skey, 10 security_code, 11 limited_release, 12 biz_not_allowed, 13 not_allowed, 14 device_confirm_or_second_code, 15 second_code, 16 consent, 17 UNKNOWN_REASON (por defecto), 18 consent_parent_linking_already_registered.

**d. Reason de `/v2/consent` ▶ status (`X/NGP`)** (`found`): incorrect 5, blocked 6, mismatch 7, too_many_guesses 8, guessed_too_fast 9, temporarily_unavailable 10, security_code 11, consent 12, consent_underage_block 14, consent_impossible_age 15, consent_parent_block 16, old_version 17, consent_minor 18 (REQUIRES_PAA cuando `supports_paa` está activo, si no 14), consent_parent_linking_ineligible 19, `_already_registered` 20, bad_param / missing_param 4, otro 2; 13 (YOUTH_REQUIRED) nunca se produce.

**e. Otros**: `/v2/exist` ok ▶ `processExistResult` status 1 rellena las prefs de elegibilidad; un string `pending` ▶ "pendingFor"; register / consent con un token de apelación no vacío ▶ `NlO`.

### 6.8 Consentimiento, compuerta de edad y payloads de ban

`found` (semántica inferida): el parser `A0V` de `/v2/consent` lee `consent_id`, `consent_version`, `age_source`, `parent_verification`, `jurisdiction`, `paa_link_token`; la petición lleva `consent`, `consent_decision`, `consent_id`, `consent_version`, `dob`, `supports_paa`. Razones de edad en el enum de `/v2/register`: `consent`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `consent_minor`, `app_store_age`, `consent_parent_linking_ineligible`, `consent_parent_linking_already_registered`. Campos de cuenta vinculada a un padre `paa_role`, `paa_pending`, `paa_link_token`, `create_paa`, `supports_paa` (expansión de "PAA" desconocida; pantalla `RegisterAsDependentActivity`, 2.26.36.1). Operaciones `w:mex` de edad en 14.2. Payloads de ban / bloqueo: `violation_type`, `violated_policy`, `violation_reason`, `appeal_token`, `in_app_ban_appeal`, `custom_block_screen`, `version_upgrade` (pantalla de bloqueo `CustomRegistrationBlockActivity`; máquina de estados en [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md)). Consentimiento del adolescente y del patrocinador tras el registro: [WA_TEEN_ACCOUNTS.md](WA_TEEN_ACCOUNTS.md).

---

## 7. Métodos de verificación

`method` es el token de red en `/v2/code` y `/v2/register` y la clave de los mapas de espera locales. Helpers de tokens `X/MJY.A1V..A1a` (sms, flash, voice, wa_old, send_sms, email_otp); `VerifyCodeRepository.A00` filtra el `method` de `/v2/register` mediante un switch de 13 literales (`wa_old` no está en él; si `method` se omite para `wa_old` es `inferred`). El comportamiento de entrega del lado del servidor es `inferred` a partir de los nombres de parámetros.

### 7.1 Inventario de métodos
| Token | Canal de entrega | Petición | Verificación | Extracción en el cliente | Tier |
|-------|------------------|---------|--------|------------------------|------|
| `sms` | SMS al número de la SIM | `/v2/code method=sms` | `/v2/register method=sms code=<6 digits>` | receptor Play SMS Retriever (`X/OEK`, `X/NnN`) o receptor heredado `SMS_RECEIVED` (`X/MLi`); el mensaje se compara con un patrón de nombre de app más dos grupos de 3 dígitos, code = grupo1+grupo2; `SMSRetrieverAppInactiveReceiver` cuando la app está muerta | found |
| `voice` | llamada automatizada que lee el código | `/v2/code method=voice` | `/v2/register method=voice code=` | ninguna; el usuario escribe los dígitos (pref de longitud `registration_voice_code_length`); paso previo opcional de reCAPTCHA (`VoipRecaptchaClientHandler`) | found |
| `flash` | llamada entrante silenciosa; el número llamante lleva el código | `/v2/code method=flash` + booleanos de flash; respuesta `cli_filter`, `cli_cc`, `cli_prefix`, `cli_match_length`, `flash_timeout` | `/v2/register method=flash code=<digits from caller number>` | V1: receptor `PHONE_STATE` `X/OEL` + observador del registro de llamadas `X/MLr`, comparador `X/NnQ.A01(num, filter)`; V2: retriever de llamadas perdidas de Play (`X/Ns1`, `IncomingCallRetrieverRequest(cli_cc, cli_prefix, digit range x cli_match_length)`, consentimiento del usuario) | found; "code = dígitos finales del número llamante" inferred |
| `wa_old` | código mostrado en el teléfono antiguo ya registrado | `/v2/code method=wa_old`; el dispositivo antiguo lo obtiene vía MEX `GetWaOldResponse` (`X/K3x`, doc_id `25784374561179853`, en `assets/whatsapp-android-mex_client_persist_ids.json`) | `/v2/register code=<typed>` (`method` omitido en la red: inferred) | el usuario lee el código en el teléfono antiguo | found / inferred |
| `email_otp` | OTP enviado por correo al email de recuperación (dirección enmascarada del `email` de exist) | `/v2/code method=email_otp` (respuesta `email_otp_wait`) | `/v2/register method=email_otp code=` o deep link hacia `VerifyEmail` | auto-verificación opcional con un Google ID token (`EmailVerificationUtils`, `GET_ACCOUNTS`) | found |
| `oauth_email` | Google ID token del email enmascarado, sin código | token en el cliente | `/v2/register method=oauth_email` y/o campo `oauth_token` de `/v2/challenge` | `GoogleIdTokenUtils` (Credential Manager) | found |
| `send_sms` | SMS originado en el móvil enviado por el usuario a un número de WhatsApp | `/v2/code method=send_sms` (respuesta `send_sms_number`, `code`, `send_sms_wait`) | `/v2/register method=send_sms code=""` (el cliente consulta) | ninguna; `SendSmsToWa` compone el SMS (`sms_body` = texto localizado + digest SHA-1 hex, entradas desconocidas); permiso `SEND_SMS` ▶ envío in-app, si no `ACTION_SENDTO smsto:` | found |
| `silent_auth` | comprobación de redirección del operador sobre celular, sin código de usuario | `/v2/code method=silent_auth` (respuesta `uri`, `silent_auth_wait`) | `/v2/register method=silent_auth code=<Base64 of final Location>` | `SilentAuthProcessCellularBinding` + `VerifySilentAuthRepository` sobre una `Network` celular enlazada; los strings referencian la API del operador `ipification` | found |
| `silent_auth_ts_43` | credencial digital TS.43 del operador de la SIM | respuesta de `/v2/code` `ts_43_cred`, `ts_43_nonce` | `/v2/register method=silent_auth_ts_43` con `vp_token` | Credential Manager (`requestTs43Credential`, `extractVpToken`) | found (nombre de parámetro inferido) |
| `acc_tr` | transferencia de cuenta de teléfono a teléfono | `/v2/code method=acc_tr` (respuesta `code_list`) | `/v2/register method=acc_tr`, consultado cada 5000 ms; el dispositivo antiguo aprueba vía MEX `RegAccountTransferVerifyTokenMutation` (doc_id `7580940708621318`) | `AccountTransferManager` | found (tope de intentos desconocido) |
| `passkey` | aserción WebAuthn contra `passkey_auth_challenge` | la respuesta de exist / code lleva el challenge | `/v2/register method=passkey` (+ `passkey_login_status`) | Credential Manager, `PasskeyUseCase` / `PasskeyVerifier` | found |
| `discoverable_credential` | passkey residente, login sin escribir el número | `/v2/passkey_auth` (`credential`) | `/v2/register method=discoverable_credential` | `PasskeyUseCase.verifyChallengeDiscoverableCred` | found |
| `password` | contraseña de la cuenta (compuerta de re-registro) | ninguna | `/v2/register method=password code=<encrypted password>` (obtención de clave del servidor `O52.A0L`; cifrado desconocido) | `VerifyCodeUseCase` | found / unknown (cifrado) |
| `recaptcha` | señal de challenge, no un OTP | | param `recaptcha` (token); el int de resultado 21 repite la llamada | `VoipRecaptchaClientHandler.A07` | found |
| `autoconf` | aserción silenciosa iniciada por el servidor (FeO2) | `/v2/autoconf` ▶ `/v2/autoconf_verifier` | `/v2/register method=autoconf auth_response=` | contrato tipado `X/Nv5` (Query / Authenticate / Start) | found |
| entregado por push | mensaje de datos FCM tipo `RegistrationVerification`, clave `registration_code` | exist envía `push_token` (pref `c2dm_reg_id`) | devuelto como `push_code` en `/v2/code`; sin token de método propio | `X/OYW.BMd`, pref `registration_push_notif_code`, `GcmListenerService` | found |
| PIN 2FA | PIN de seis dígitos fijado por el usuario | modo punto de contacto `type=1` + `login` para el correo de reset | `/v2/security code=` o `/v2/register security_code=` | `VerifyTwoFactorAuth` | found |

La hoja dirigida por el servidor de 2.26.41.6 (`RequestServerDrivenOtpCodeBottomSheetFragment`) lista `sms`, `voice`, `flash`, `wa_old`, `email_otp`, `password`, `passkey`, `send_sms`; `second_factor_methods` lleva además `twofac_pin`, `oauth_email`, `wipe_full`, `wipe_offline` ([WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) 3.6). Si 2.27.2.2 añadió un método más allá de la sección 7.1 no se comprobó exhaustivamente (`unknown`).

### 7.2 Condiciones, elegibilidad y orden

- La elegibilidad proviene de `/v2/exist` (`*_eligible`, `*_wait`, `*_length`, `flash_type`, `recommended_method`, `fallback_methods`, `second_factor_methods`, `num_visible_dbs_methods`); prefs en `X/O3d` y `X/Nvz`. El orden del servidor se guarda en `pref_reg_methods_order` y `NlX.A01` lo consume tomando el primero elegible; la lista se borra al tener éxito (`Nwq.A02`). `found`; la lógica de condiciones del lado del servidor es `inferred`.
- Una espera por método null o `"-1"` elimina ese token de la lista ordenada almacenada (no `silent_auth`); no es un flag de desactivación (`RequestCodeRepository.A00`).
- Siguiente paso forzado por el servidor: `next_method`, `next_method_required` (respuestas de code y register); los fallbacks del cliente tras un fallo se dirigen con `flash_disabled`, `sms_required` (`inferred` a partir de las razones).
- "Verificar de otra forma": `RequestServerDrivenOtpCodeBottomSheetFragment` (extras `EXTRA_*_RETRY_TIME`, `EXTRA_SHOULD_ENABLE_PASSKEY_FALLBACK`, ...) y `Dynamic2faMethodSelectionBottomSheet` (métodos `sms`, `voice`, `flash`, `email_otp`).
- Campos de la petición que moldean la elección del método: `method`, `context`, `token`, `clicked_education_link`, `manage_call_permission`, `call_log_permission`, `client_start_message`, `advertising_id`, `prefer_sms_over_flash`, `education_screen_displayed`.
- Ids de AB de selección de método (decimal / hex; nombres `inferred`, valores por defecto y servidos desconocidos): 21677 `0x54ad` usar siempre SMS Retriever; 11185 `0x2bb1` / 11186 `0x2bb2` reinicio del retriever / mantener tras kill; 21865 `0x5569` notificación de retriever inactivo; 18099 `0x46b3` flash V2; 8940 `0x22ec` barra de progreso de flash; 20356 `0x4f84` ocultar verificar-de-otra-forma en la pantalla de flash; 16081 `0x3ed1` flash en el IQ de chat-restore; 41786 `0xa33a` umbrales de fallback flash ▶ voice; 17445 `0x4425` registro por MO-SMS; 20250 `0x4f1a` MO-SMS en la hoja; 26036 `0x65b4` corrección de espera de send_sms; 6320 `0x18b0` silent auth fuerza celular; 16295 `0x3fa7` silent auth se omite si el celular está apagado; 22056 `0x5628` TS.43; 18562 `0x4882` / 22103 `0x5657` silent auth en la hoja; 25453 `0x636d` silent auth de alta prioridad al introducir el número; 9810 `0x2652` eliminar la pantalla de verificación de silent-auth; 11092 `0x2b54` auto-verificar email; 17577 `0x44a9` nuevo flujo de ID-token; 19488 `0x4c20` auto-verificación de OTP web; 20736 `0x5100` auto-verificación de OTP de invitación; 16591 `0x40cf` comprobación temprana del cliente de passkey; 25565 `0x63dd` desactivación de discoverable-credential (también la compuerta de `cred_token`; si es un flag o dos es `unknown`); 5732 `0x1664` rediseño de 2FA previo al registro; 26215 `0x6667` usar `/v2/register` para el endpoint de seguridad; 24763 `0x60bb` omitir WAMSYS para el registro pre-chatd; 11505 `0x2cf1` / 23390 `0x5b5e` account transfer; 13141 `0x3355` segunda verificación de PN antes de restaurar; 18968 `0x4a18` verificar en segundo plano; 12965 `0x32a5` huella de hardware ofuscada para el registro. Los valores se sirven vía `/v2/reg_onboard_abprop` (`ab_key`, `ab_hash`, `exp_cfg`). Ver [WA_AB_PROPS.md](WA_AB_PROPS.md).

### 7.3 Canal de verificación no HTTP (IQ `verify_pn`)

`found`: `<iq xmlns="urn:xmpp:whatsapp:account" type="set"><verify_pn><method>{sms|voice|flash}</method><lg/><lc/></verify_pn></iq>` sobre la conexión de chat (`MessageClient`; transporte Noise de chatd pre-auth no trazado), código de timeout `0x1bc`; usado para `code_verification_mode` 4 / 5 (segunda verificación de backup-restore y chat-transfer) y cuando `useEmailPNOtpIq`. Hijos de la respuesta `sms_wait_time`, `voice_wait_time`, `flash_wait_time`, `cli_filter`, `flash_timeout`; errores `IQErrorPNOTPTooMany`, `IQErrorPNOTPTooRecent`. Verify: `type="get"` `<verify_pn><code>..</code>`, respuesta `code_match`, `guess_wait_time`; errores `IQErrorPNOTPStale`. IQs relacionados: `confirm_email` (`context` onboarding / settings), `<2fa>` get de la cuenta (`TwoFactorXmppMethods`).

### 7.4 2FA, passkey, account defence, traslado de cuenta
| Tema | Comportamiento | Tier |
|-------|-----------|------|
| 2FA (registration lock) | razón `security_code` en code / register / exist ▶ `VerifyTwoFactorAuth`; `code` de `/v2/security`; el reset por PIN olvidado usa `reset` + `wipe_token` tras `wipe_wait` (`wipe_type` offline / full, `reset_method`); prefs `registration_wipe_*`; prefs del checkbox de dispositivo de confianza; 2FA dinámico vía `second_factor_methods` (valores `N6H` `twofac_pin`, `password`, `email_otp`, `oauth_email`, `sms`, `voice`, `flash`, `wipe_full`, `wipe_offline`) | found |
| Account defence (traslado de cuenta) | registro de un número activo en otro teléfono: razones `device_confirm_or_second_code` / `second_code` ▶ `DeviceConfirmationRegistrationActivity`: ruta A `/v2/device_logout_send` (`token`; etiqueta de log `device_confirm_send`, clase `X/OhH`) y luego consulta de `/v2/device_logout_fetch`, aparece un aviso en el teléfono antiguo; ruta B un segundo código por otro canal mediante `/v2/code`, enviado por el mismo campo `code` / `security_code` (sin parámetro dedicado, `inferred`); prefs locales `AccountDefenceLocalDataRepository_prefs`; pantallas del teléfono antiguo `OldDeviceMoveAccountNoticeActivity` (extra `server_token`), `OldDeviceMoveAccountConfirmationDialogFragment`, `OldDeviceSecureAccountActivity`, `OldDeviceSecureAccount2FaActivity` | found; cuerpos de red inferidos |
| Información previa a la cuenta en `/v2/exist` | `email` (email de recuperación enmascarado), `wa_old_device_name`, `wa_old_eligible`; la regla de elegibilidad es del lado del servidor; `possible_migration` (nombrado en investigación anterior) no tiene coincidencia de string exacta en 2.27.2.2 | found / unknown |
| Rutas de transferencia relacionadas | `AccountTransferManager` (`RegAccountTransferVerifyTokenMutation`, `acc_tr_eligible` condicionado por flag), `AccountTransferReceiver` (`START_ACCOUNT_EXPORT`, requiere keyguard seguro), proveedores de migración directa entre instalaciones consumer y Business; `RegAccountTransferRequestCodeMutation` (nombrado en notas de 2.26.36.1) no encontrado en 2.27.2.2 | found |
| Passkey | login: `passkey_auth_challenge` / `passkey_credential` de exist; pref de etapa `passkey_login_stage` mapeada por `N5U` a `passkey_login_status` (`not_attempted`, `no_credentials`, `success`, `cancel`, `error`); upsell de creación tras el registro (11.5) | found |
| Challenge por email | `challenge_type` `email_enter` / `email_verify` de `/v2/challenge`; pantallas `RegisterEmail`, `VerifyEmail` (estados 39 / 40) | found |

### 7.5 Temporizadores, límites, permisos
| Elemento | Valor | Tier |
|------|-------|------|
| Prefs de hora de fin de reenvío | archivo `registration.verifyphone.VerifyPhoneNumber` vía `X/O1p` (`saveRequestCodeRetryTime`); prefs de espera `pref_<method>_wait_time` (`X/Nvz`); extras de intent `sms_retry_time`, `voice_retry_time`, `flash_retry_time`, `wa_old_retry_time`, `email_otp_retry_time`, `send_sms_retry_time` | found |
| Motor de temporizadores | `VerifyPhoneNumber/updateRequestCodeTimers`; nuevo tick 5000 ms o 1500 ms; broadcast de refresco `com.whatsapp.verifynumber.timer_refresh`; alarma `com.whatsapp.alarm.REGISTRATION_RETRY` | found |
| Historial de intentos | JSON `X/NxZ` `{m,t}` en `pref_code_request_attempts`; constantes 172800000 (48 h), 7200000, 900000 ms dentro de `VerifyPhoneNumber.A0W` (propósito inferido) | found / inferred |
| Bloqueo de 2FA | `guess_wait` en `/v2/security`; prefs `code_retry_time`, `cooldown_message_is_too_many`; prefs de wipe | found |
| Límites del servidor (topes diarios, escalas) | no están en el cliente | unknown |
| Permisos (manifest consumer) | `RECEIVE_SMS` (solicitado en runtime solo para el receptor heredado), `SEND_SMS`, `READ_PHONE_STATE`, `READ_PHONE_NUMBERS`, `READ_BASIC_PHONE_STATE`, `READ_CALL_LOG`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `MANAGE_OWN_CALLS`, `GET_ACCOUNTS`, `POST_NOTIFICATIONS`; receptores `SMSRetrieverAppInactiveReceiver` (exportado, protegido por el permiso `SEND` de GMS), `RegRetryVerificationReceiver`; alias `VerifyOtpDeepLink` para App Links `https://v.whatsapp.com` y `https://b.whatsapp.com` ▶ `DeepLinkActivity` (autoVerify) | found |

### 7.6 Entrega del código por push

`found`: el cliente envía `push_token` (token FCM, pref `c2dm_reg_id`) en `/v2/exist`; el servidor envía un mensaje de datos FCM silencioso; `GcmListenerService` (`FirebaseMessagingService`, `smali_classes8`) lee la clave del mapa `registration_code` (y las claves de payload cifrado `enc_p`, `enc_iv`, `enc_c`, `enc_t`, si estas envuelven el código es desconocido) y la guarda en la pref `registration_push_notif_code` (`X/O52`, `RequestCodeRepository`, `X/OYW`); el cliente la devuelve como `push_code` en la petición de code y borra la pref tras la comprobación de exist (2.26.36.1). El sender id de Firebase (número de proyecto `293955441834`) y el `google_app_id` en `res/values/strings.xml` son idénticos en consumer y Business e iguales al proyecto cloud de Play Integrity (9.2). El handshake de check-in / installations / MCS de Google y la variante de iOS (APNS `regcode`) pertenecen a un cliente de referencia de terceros, no están en este APK y son solo `inferred`.

---

## 8. Criptografía

Los bytes de clave, salts, digests y la clave pública del servidor no se reproducen; cada uno se nombra por clase y campo (o biblioteca y dirección). Todas las construcciones son lecturas estáticas; nada se ejecutó ni se comparó con una captura.

### 8.0 Capas

`found`: L1 sellado del cuerpo `ENC=` (`X/NrS.A00`: X25519 efímero, ECDH raw con una clave estática del servidor, AES-256-GCM); L2 `H` + `Authorization` (`X/Nqv`, `X/18X`: clave de firma AndroidKeyStore, cadena de atestación X.509); L3 `token` (`X/NVz.A00`: PBKDF2WithHmacSHA1And8BIT ▶ HMAC-SHA1); L4 paquete de claves (`X/NrP.A00`: identidad Curve25519 + signed prekey XEdDSA + prekey last-resort ML-KEM-1024 opcional); L5 Noise de chatd (`X/1jx`, `X/1kk`, `X/1l2`: `Noise_XX_25519_AESGCM_SHA256` + híbridos ML-KEM, HKDF-SHA256; no usado por las llamadas REST); L6 en reposo (`X/18W`, `X/18a`, `X/1iU`, `X/18c`, `X/00P`, `X/O4r`: envoltura AES-GCM de AndroidKeyStore, PBKDF2 + AES-OFB); L7 parámetros con secretos (`X/H33`, `X/Ogr`, `X/O52.A0L`, `X/MsK`: sobres AES-GCM envueltos con RSA, XEdDSA, blobs opacos); L8 gemelo nativo (módulo WCR de `libwhatsapp.so`: misma clave del servidor y mismos nombres de parámetros, AES-GCM de mbedTLS; rol inferido).

### 8.1 Sellado del cuerpo `ENC=` (L1)
| Elemento | Valor | Handle | Tier |
|------|-------|--------|------|
| Par de claves efímero | `EUJ.A01()`, proveedor `"best"` (`OpportunisticCurve25519Provider`: `libcurve25519.so` nativa o fallback Java), byte de tipo de clave pública 5; escalar desde `SHA1PRNG` 32 bytes | `X/EUJ`, `X/1ko`, `X/E8S`, `X/1kr` | found |
| Clave del servidor | array estático de 32 bytes envuelto `E8S(const, type 5)`; valor no registrado; los mismos 32 bytes aparecen en `libwhatsapp.so` y `libwasafe.so` y en ningún otro lugar de `Libs/` | `X/NJB.A00` | found |
| Acuerdo / KDF | salida raw de X25519 (32 B) usada directamente como clave AES-256; sin KDF | `EUJ.A0B`, `1ko.A03`, `NrS.A00` | found |
| Cifrado | `AES/GCM/NoPadding`, tag de 128 bits, IV fijo de 12 bytes todo ceros (seguro solo porque la clave es nueva por petición), sin AAD | `NrS.A00`, `MJY.A11` | found; AAD en el gemelo nativo desconocido |
| Texto plano / salida | query string unida en UTF-8; salida `eph_pub[1:]` (32 B, byte de tipo descartado) `\|\|` texto cifrado `\|\|` tag, flags de Base64url 11 (URL_SAFE, NO_PADDING, NO_WRAP) | `7RG.A1U`, `MJZ.A17` | found |
| Gemelo nativo | `FUN_00468c18` (VA `0x368c18`, 1636 B) carga la misma clave, byte de tipo 5, IV cero, longitud de tag 16, `eph_pub[1:]` primero, vía mbedTLS `WCIGcmAesCreateEncryptedCiphertextWithOutputDataPrefixLength` | `libwhatsapp.so` | found |
| Fallback en claro | ante una excepción se envía la query en claro (3.4 paso 5) | `NrS` | found |
| Rotación / id de clave | sin id de clave en la petición; calendario de rotación desconocido (un solo build analizado) | | unknown |

### 8.2 Key attestation: `H` y `Authorization` (L2)
| Elemento | Valor | Handle | Tier |
|------|-------|--------|------|
| Interruptor por ruta | `NfT.sendAttestationPayload`: false solo para `/v2/client_log`, `/v2/pre_pn_client_log` | `NJz.A01` | found |
| Interruptor maestro | AB `0x78e` (`18X.A07`): apagado ▶ `H` se envía vacío, sin `Authorization` | `18X` | found |
| Datos firmados | el blob ENC en Base64url (sin `ENC=`) cuando está cifrado, si no la query en claro | `NrS.A00` ▶ `18X.A08` | found |
| Firma | `Signature.getInstance(<AB string 0x81b>)`, `initSign(AndroidKeyStore private key)`; por defecto `SHA256withECDSA` en el mapa de config por defecto; flags de Base64url 11 | `18X.A08`, `X/07U` | found (por defecto) / unknown (valor en vivo) |
| Algoritmo de clave | AB string `0x81c`, por defecto `EC` (existe una rama `RSA` + `PKCS1`); `KeyGenParameterSpec` propósito sign, digests SHA-256 / SHA-512; no se vio ninguna llamada a StrongBox | `18X.A00` | found |
| Alias | AB string `0x81a` selecciona el alias del Keystore (alias estático para el registro, constructor de alias dinámico con fallback de prefijo en otros casos); nombres no registrados | `18X`, `07U` | found |
| Challenge | `setAttestationChallenge( BE int64(time/1000) \|\| 0x1f \|\| payload )`; payload = los bytes de la clave pública estática del cliente (igual que `authkey`); bytes aleatorios (longitud AB `0x81e`) solo cuando no se pasa payload | `18X.A00`, `Nqv.A00` | found |
| Cadena | `KeyStore.getCertificateChain(alias)`; DER concatenado en orden de índice inverso; `Authorization` = Base64 flags 2; cacheada, reutilizada ante un fallo de lectura | `18X.A04`, `Nqv.A00` | found |
| Refresco / telemetría | prefs `ka_refresh_ts`, `ka_static_refresh_ts`, `ka_retried_ts`; log `blacknoise/disbabling device ids att`; etiquetas de error `attestation-creation`, `attestation-nosign`, `att-gen`, `att-sign` | `18X` | found |
| Validación del lado del servidor | no determinable desde el cliente | | unknown |

### 8.3 Generación y almacenamiento del paquete de claves (L4)
| Elemento | Algoritmo / fuente | Handle | Tier |
|------|--------------------|--------|------|
| Par de claves de identidad | Curve25519 en la primera ejecución (`EUJ.A01()`), tabla SQLite `identities`; la clave privada nunca sale del dispositivo | `X/0jC.A02`, `X/0ii` | found |
| Registration id | `SecureRandom "SHA1PRNG"` `nextInt(0x7ffffffe) + 1`, enviado como 4 bytes | `0jC.A02` | found |
| Signed prekey | `EUJ.A01()`, almacenada en `signed_prekeys` (protobuf `D90`); id de 3 bytes vía `E59.A00()` (`SecureRandom.getInstanceStrong()` en API >= 26, `nextInt(0xfffffe)`) | `X/E59`, `X/18Y`, `1iy.A04` | found |
| Firma del signed prekey | XEdDSA sobre la clave pública de 33 bytes con prefijo de tipo (`EUJ.A0C` ▶ `1ko.A04`, 64 bytes aleatorios); `libcurve25519.so` exporta X25519 (`generatePublicKey` VA `0x2cc4`, `calculateAgreement` `0x2dd8`) y firma / verificación XEdDSA | `X/EUJ`, `libcurve25519.so` | found |
| Prekey PQ last-resort | `KEMKeyPair.generateNative(ML_KEM_1024)` (`KEMKeyType` ML_KEM_512=6, 768=7, 1024=10), firmado por la clave de identidad sobre los bytes raw de `KEMPublicKey`; nativos en `libwhatsapp.so` (`generateNative` VA `0x2e6e0c`); string info de PQXDH `WhisperText_X25519_SHA-256_CRYSTALS-KYBER-1024` | `X/EG0`, `X/0jN`, `X/0fL`, `X/E3y` | found |
| Prekeys de un solo uso | ninguno en ninguna petición de registro | escaneo de `NrP` | found (ausencia) |
| Par `authkey` | `18W.A04` ▶ `1ix.A00()` Curve25519; serialización de 64 bytes almacenada envuelta en el archivo de prefs `keystore` (`client_static_keypair_enc`, fallback `_pwd_enc`); solo se envía la mitad pública | `X/18W`, `X/1ix` | found |
| Gemelo nativo | `FUN_0046ae60` (VA `0x36ae60`) construye `e_keytype={5}`, `e_regid` de 4 bytes con bytes invertidos, `e_skey_id` de 3 bytes, compuerta PQ sobre tres punteros | `libwhatsapp.so` | found |
| ¿Se ejecuta el gemelo nativo en Android? | compuerta `O52.A0h` (false ▶ `/wamsys`); por defecto desconocido | | found (dirección) / unknown |

### 8.4 `token` (L3)
| Paso | Comportamiento | Tier |
|------|-----------|------|
| Entradas | nombre de paquete (`Context.getPackageName()`), un recurso incluido en el APK, el certificado de firma, el digest de `classes.dex` y el número nacional | found |
| Construcción | clave derivada con `SecretKeyFactory "PBKDF2WithHmacSHA1And8BIT"` a partir del nombre de paquete y el recurso incluido con un salt fijo (`X/NJ9.A00`, Business `X/Fh6.A00`; valor no registrado); `HMACSHA1` sobre los bytes del certificado, el digest del dex (fallback null) y el número | found |
| Salida | `Base64.encodeToString(mac, 2)` (alfabeto estándar, con padding, sin wrap); parámetro string plano | found |
| Llamadores | `RequestCodeRepository`, `CheckIfReinstalledTask`, `X/OhH`, `X/OhD`, `X/MKX`, `BanAppealExistParamsCollector` | found |
| Dependencia del build | depende del nombre de paquete, certificado de firma, digest del dex y recurso incluido: un valor por build; los tokens de Business difieren porque el nombre de paquete difiere | inferred |
| Qué verifica el servidor | | unknown |

Las constantes restantes de la receta (cantidad de iteraciones, tamaño de clave, ids de recurso, salt) no se publican aquí intencionadamente.

### 8.5 Aleatoriedad

`found`: los escalares Curve25519 (efímero de ENC, identidad, signed prekey, estático / efímero de Noise) provienen de `SHA1PRNG` 32 bytes ▶ `generatePrivateKey` nativo; nonce XEdDSA `getRandom(64)`; registration id e ids iniciales de prekeys `SHA1PRNG.nextInt`; id del signed prekey `SecureRandom.getInstanceStrong()` (API >= 26); secretos de 20 bytes (`backup_token`, `id`) `KeyGenerator "AES"` 160 bit (`00P.A0I`); salts / IVs en reposo `00P.A0J(n)`; IV GCM de `#PWD_WA:11` 12 bytes aleatorios (`18Y`); `fdid`, `access_session_id` UUIDs aleatorios (`X/1d3`, `X/0v5`). Entropía de la generación de claves ML-KEM dentro de JNI: `unknown`.

### 8.6 Parámetros con secretos y formatos de token locales
| Elemento | Comportamiento | Tier |
|------|-----------|------|
| Sobre de contraseña `#PWD_WA:11` | `"#PWD_WA:11:<epoch>:<blob>"`; blob = AES-GCM envuelto con RSA (`RSA/ECB/PKCS1Padding`, IV de 12 bytes, tag antes del texto cifrado), Base64url flags 11; producido por `H33.A01` / `A4l`; la clave RSA del servidor se obtiene con el GraphQL `WaPasswordEncryptionKeyQuery` (`wa_password_encryption_key`, `CanonicalPasswordService`) y la usa `O52.A0L` (`encryptRegistrationPassword`) | found |
| Variante `#PWD_WAFFLE:12` | sin campo IV; IV cero de 16 bytes, RSA-OAEP-SHA-256 (`H33.A02`) | found |
| Blob de `/v2/wfs` | `wfs_enc_blob` (`H33.A04(json, X509Certificate)`, comprobación de módulo RSA >= 4096 bits; el JSON etiqueta el algoritmo `rsa2048`, discrepancia sin explicar); claves JSON `foa_authproof`, `wa_ac_ent_enc_pw`; parámetros `foa_authproof`, `wa_ac_ent_id`, `id_ac_sign` (XEdDSA con la clave de identidad; orden de concatenación inferido), `wfs_enc_blob`, `wa_ac_machine_id` | found / inferred |
| FeO2 autoconf | `content://com.facebook.services.identity.feo2.api` `ContentResolver.call` (`X/MsK`, `NHF`, `Nv5`); contenido del verifier opaco | found / unknown |
| Archivo `backup_token` | LRU v1 / v2 de entradas por teléfono `header(2) \|\| salt(4) \|\| IV(16) \|\| AES-OFB(ct)`; `AES/OFB/NoPadding`, PBKDF2WithHmacSHA1And8BIT; guarda `backup_token(_v2)`, `foa_backup_token(_v2)` + Block Store | found |

### 8.7 Noise de chatd tras el registro (L5, contexto)

El registro REST no es Noise. El socket Noise de Java (`NoiseSocket`, `X/1jx`, `X/1kk`, `X/1l2`) es el transporte de chatd posterior y consume el par `authkey` como su clave estática (`inferred`). Detalle: [WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md).

| Elemento | Valor | Tier |
|------|-------|------|
| Patrones | tabla de 12 entradas incl. `Noise_XX_25519_AESGCM_SHA256`, `Noise_IK_25519_AESGCM_SHA256`, XXfallback e híbridos ML-KEM (`XXkem`, `XXkem-FS`, `XXkemEph`, `IKkem`, `IKkem-FS`, `IKkem2`); nombres > 32 B hasheados con SHA-256, XX/IK rellenados con ceros a 32 B | found |
| Prólogo / intro | `0x57 0x41 0x06 0x03` (`"WA"` + 6, 3) mezclado como prólogo y escrito primero (`X/1jx.A04`); cabecera opcional de edge-routing `45 44 00 01` + longitud de 3 bytes + routing info (pref `routing_info`, Base64 flags 3) | found |
| Estado simétrico | `mixHash` SHA-256, HKDF-SHA256 (`1l8`/`1l9`, 64 B ▶ 32 + 32), AES-GCM con AAD = hash actual, nonce = 4 bytes cero + contador BE de 8 bytes | found |
| Mensajes | `HandshakeMessage` { ClientHello=2, ServerHello=3, ClientFinish=4 }; campos de `ClientHello` ephemeral=1, static=2, payload=3, useExtended=4, extendedCiphertext=5, paddedBytes=6; `ServerHello` ephemeral=1, static=2, payload=3, extendedStatic=4, paddingBytes=5, extendedCiphertext=6; `ClientFinish` static=1, payload=2, extendedCiphertext=3, paddedBytes=4, simulateXxkemFs=5; enum `pqMode` 0 UNKNOWN, 1 XXKEM, 2 XXKEM_FS, 3 WA_CLASSICAL, 4 WA_PQ, ... (`XXKEM_EPH` 9) | found |
| Autenticación del servidor | el `ServerHello.payload` descifrado se parsea como `CertChain` (leaf, intermediate); comprobaciones de issuer / serial; raíz fijada `WhatsAppLongTerm1` (`X/2BZ`); claves estáticas del servidor aprendidas (y PQ estática) en prefs `server_static_public`, `server_static_pq_public` | found |
| Calendario byte a byte frente a una captura | no realizado | unknown |

---

## 9. Identidad del dispositivo, atestación y entradas de integridad

### 9.1 Identificadores y estado persistente ("mismo dispositivo" para el servidor)
| Estado | Almacenamiento | Vida útil | Tier |
|-------|---------|----------|------|
| `fdid` (`phoneid_id`, `phoneid_timestamp`) | prefs vía `X/08H` | hasta borrar los datos | found |
| `fid` (`phoneyid_id` + `\|` + timestamp) | prefs (`X/Jar.B46`) | igual | found |
| `expid` (`perf_device_id`) | prefs (`X/0x8`); UUID tipo 3 de `ANDROID_ID`, por lo que es re-derivable en el mismo dispositivo | igual | found |
| `access_session_id` | prefs (`0DE.A09`), UUID aleatorio perezoso | sesión; `resetSessionId` | found |
| token de recuperación `id` | archivo `rc2`, clave por número | sobrevive a una restauración solo si se conserva el archivo | found |
| `backup_token`, `foa_backup_token` | prefs + Block Store + archivos `*_v2` | el Block Store puede sobrevivir a una reinstalación con la misma cuenta de Google | found |
| par estático Noise `authkey` | prefs envueltas con AndroidKeyStore | dispositivo | found |
| Canal de release `rc` | enum `1dH`: RELEASE 0, BETA 1, ALPHA 2, DEBUG 3; este build envía BETA (1); Business `1ci/1cj` BETA 1 | build | found |

### 9.2 Play Integrity (`gpia`) y relacionados
| Elemento | Detalle | Tier |
|------|--------|------|
| API | Play Integrity Standard (`IntegrityManagerFactory.createStandard` ▶ prepare / request) en `GpiaLowLatencyClient`; constante del número de proyecto cloud `0x44711c14aa` (decimal 293955441834); prefs de contabilidad de prepare / trigger `pref_last_gpia_prepare_call_timestamp`, `pref_gpia_prepare_call_count_in_last_inter...` | found |
| Hash / nonce de la petición | Base64 (flags 3) de los bytes de la clave pública `authkey`, vía `Ovi`, `Ouq`, `OmA`, `GpiaLowLatencyClient.A02` | found |
| Param | `gpia` = bytes UTF-8 de un string de la clase con strings cifrados `registration/core/integritysignals/F43FA254595FE297CBAE8` vía la corrutina `Cbd`; compuerta AB `0xea9`; sin token ▶ param omitido; transformación token-a-param desconocida | found / unknown |
| Enum de caso de uso `X/N4U` | `registration_exist`, `registration_request_code`, `registration_register`, `registration_verify_security_code`, `ban_appeal_exist`; enum de llamador `N5n` {REGISTRATION, APPEAL} | found |
| Solo exist de apelación de ban | `gpia`, `_gg` (`gpia_native`), `_gi` (`integrity_payload`); el literal `_gp` nombrado en notas anteriores no tiene coincidencia en Java pero existe en la tabla de strings nativa | found |
| Nativo | `_WCAAPIGenerateGPIAParamOnMain` (`FUN_004642d0`), Play Integrity clásico vía JNI, `WCAAPISha256Create`, `WAJIntegrityCreateEncryptedStringUsingKey` (`FUN_004634b0`), integridad periódica (`_WCAAPIInitiatePeriodicIntegrityRequest`, `_WCAAPISendNonce`) | found (nombres) / unknown (layout) |

Detalles de la pila de integridad: [WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md). La aplicación en el servidor es `unknown`.

### 9.3 Señales de telefonía, SIM y entorno

Los parámetros de telefonía y estado del dispositivo (`mcc`, `mnc`, `sim_*`, `network_*`, `roaming_type`, `cellular_strength`, `airplane_mode_*`, `device_ram`, `first_api_level`, `hasinrc`, `simnum`) están tabulados en 5.5. Vinculación a la SIM: etiqueta de log `SIMBIND` en `performSameDeviceCheck`, `sim_check` de la respuesta de AB-prop, `sim_binding_warning` de register, prefs `pref_cached_sim_status`, `CheckIfReinstalledTask`, funnel `reg_sim_binding_passed` (literales `found`; mecanismo `inferred`).

### 9.4 Señales WASafe / WAFFLE y otras comprobaciones
| Elemento | Detalle | Tier |
|------|--------|------|
| `libwasafe.so` | exporta `WASafeSignalsConfigure`, `WASafeSignalsPrepare` (1092 B en `0x103bf4`, decodifica 14 nombres ofuscados, fija códigos de estado `0x564d01..0a`), `WASafeStatus`, `WASafeSignalsCreate` (1848 B en `0x104058`, 17 rutas decodificadas, 13 sondas `stat()`) | found (estructura) / unknown (nombres, semántica) |
| `libwasafedeps.so` | 8 exports `WASafeDepsCrypto*` (fijar clave pública del servidor, cifrar Base64); misma receta que L1 (`inferred`) | found / inferred |
| Llegada al registro | selector `jvidispatchOOO` `0x10` ▶ `FUN_004579f4` ▶ `WASafeSignalsCreate` / base64 / release vía dlsym; claves del mapa resultante desconocidas | found / unknown |
| Filtro de entrada local | `X/Mxs.A2y()` (AB `0x1f0a`) lee `Settings.Global adb_enabled`; el param de red es el int `Settings.Global` ofuscado en runtime (AB `0x1f3f`) | found / inferred |
| Sondas de root / emulador | `00P.A0H` (`test-keys`, rutas `su`) existe; ninguna clave de root / emulador en el conjunto de parámetros exist / code / register; existe WAM `WamAndroidRootedDeviceCheck` | found (ausencia en params) |
| Otros | reCAPTCHA Enterprise (`VoipRecaptchaClientHandler`, `X/NCF`), Play Age Signals (`AgeSignalsService`, `X/Npx`, `X/Nnx`), atestación de passkey de Credential Manager (`RegistrationPasskeyFinishRegisterMutation` `credential_create`, `key_attestation`), JWT de code transparency de App Bundle ([WA_CODE_TRANSPARENCY.md](WA_CODE_TRANSPARENCY.md)) | found |

---

## 10. Errores, límites de tasa y anti-abuso (vista del cliente)

Solo se documenta la vista del cliente. Los umbrales, ventanas, puntuaciones y el significado en el servidor de cualquier razón son `unknown`. Las filas describen lo que el cliente muestra y persiste.

### 10.1 Síntoma / causa / reacción del cliente
| Síntoma (red) | Causa (hasta donde lo muestra el cliente) | Reacción del cliente | Tier |
|----------------|------------------------------------|-----------------|------|
| HTTP 400 (`bad_param`, código 12) / 403 (`blocked`, código 2) | mapeo a nivel de transporte `Nok.A00(I)` | no se reintenta, se muestra como error / bloqueo | found |
| HTTP 429 (`too_many`, 9), 5xx, timeouts, errores de IO | transporte | reintento hasta 4 intentos en endpoints reintentables, backoff `rand*(n^2-1)*4 s` con tope de 60 s, luego proveedores de fronting | found |
| `too_recent` (`/v2/code`, exist) | código solicitado demasiado recientemente para el método | diálogo, cuenta atrás desde `retry_after`; el exist status 11 además programa la alarma `REGISTRATION_RETRY` | found |
| `too_many` | demasiadas peticiones para un método | método bloqueado, ofrece otro método (`showErrorOrOfferAnotherWay`) | found |
| `too_many_all_methods` | todos los métodos agotados | todos los métodos bloqueados, funnel `verify-tma`, pref `pref_fail_too_many_attempts`, oferta de contactar con soporte | found |
| `too_many_guesses` / `guessed_too_fast` (register, security) | entradas de código erróneas o demasiado rápidas | bloqueo hasta `guess_wait` / `retry_after`; funnel `verify-tmg` | found |
| `mismatch` / `incorrect` | código erróneo | mensaje de código erróneo; enfriamiento desde `retry_after`, 60000 ms por defecto si no se puede parsear | found |
| `stale` / `missing` | código expirado / ninguno registrado | "código enviado hace demasiado tiempo", volver a solicitar | found |
| `temporarily_unavailable`, `provider_timeout` | transitorio de servidor / proveedor | diálogo con cuenta atrás, temporizador de reintento | found |
| `provider_unroutable`, `no_routes` | sin ruta para el método / número | diálogo `noRouteSms` / `noRouteVoice`, fallback a voz u otro método | found |
| `flash_disabled` | llamada flash no disponible | fallback a voz | found |
| `next_method` / `next_method_required` | el servidor dirige a otro método | cambiar al siguiente token de `fallback_methods` | found |
| `sms_required` (register) | hay que usar SMS | solicitar un OTP por SMS (estado 4) | found |
| `send_sms` / `waiting_for_sms` | SMS originado en el móvil requerido / pendiente | `SendSmsToWa` (estados 22 / 42) | found |
| `old_version`, `bad_token`, `invalid_skey` | cliente demasiado antiguo; `token` / paquete de claves rechazado (inferido de los nombres) | diálogo `version_upgrade`; log `/bad-token`, `/invalid-skey` | found / inferred |
| `blocked` (+ `violation_*`, `appeal_token`) | número o dispositivo bloqueado | S10 + `BanAppealActivity` cuando hay token de apelación y tipo de violación numérico (`VerifyPhoneNumber.A1f`), si no diálogo de ban (`O4x.A09/A0A/A0B`) o `custom_block_screen`; temporal vs permanente no se distingue en esta capa | found / unknown |
| `security_code` | registration lock activado | `VerifyTwoFactorAuth` (S7 / S18) | found |
| `device_confirm_or_second_code`, `second_code` | account defence | `DeviceConfirmationRegistrationActivity` (S13 / S14) | found |
| `challenge`, `challenge_email_start` | challenge requerido | repetición con recaptcha (resultado 21) o challenge por email (S39 / S40) | found |
| `consent*`, `app_store_age` | compuerta de edad / consentimiento | familia `ConsentFlowActivity`, `/v2/consent` | found |

### 10.2 Persistencia de límites en el cliente
| Elemento | Detalle | Tier |
|------|--------|------|
| Flags de fallo | `pref_fail_too_many`, `pref_fail_too_many_attempts`, `pref_fail_too_many_guesses` (`X/NvK.A00`) | found |
| Registro de intentos | `pref_code_request_attempts` (`{m,t}`, ventana de 48 h) | found / inferred |
| Alarma de reintento | `com.whatsapp.alarm.REGISTRATION_RETRY` + `RegRetryVerificationReceiver`; pref `reg_retry_verification_timer_scheduled`; reenganche `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver` | found |
| Bloqueo 2FA | `VerifyTwoFactorAuth.A09` clasifica el estado de reset (etiquetas `NOT_ALLOWED`, 0-7 días, 7-30 días, más de 30 días; umbrales inferidos de las etiquetas) a partir de `registration_wipe_type`, `_wait`, `_expiry`, `_server_time` | found / inferred |
| Señales de espera en la red | `retry_after`, `*_wait`, `guess_wait`, `min_poll`, `notify_after`, `wipe_wait`, `wipe_expiry_time`, `server_time`; unidades inferidas como segundos, umbrales del servidor desconocidos | found / unknown |

### 10.3 Primeros fallos del login de chatd tras `/v2/register` (`X/0fh` ▶ `X/1pO` ▶ `X/0dw`)

`<failure reason=N>` se convierte en `LoginFailureException(type, serverCode)`; los campos de `X/1pO` incluyen `ageCollection`, `ageSource`, `ageTimelockJurisdiction`, `banAppealToken`, `banMessage`, `code`, `expiration_time`, `faqUrl`, `isEu`, `logout*`, `regInfo`, `violationReason`, `violationSourceAcct`, `violationType`.

Mapeo (`found`): 402 ▶ intermedio 13 (subcódigo 106), 14 (107), 15 (109), si no 2, reescrito a 17 / 18 para la jurisdicción `ID` (`0fh.A0M`), atributos `code`, `expire`, `message`, `url`, `appeal_token`, `age_collection`, `age_source`; 403 ▶ 7 (`vt`, `violation_reason`, `appeal_token`, `is_eu`, `reg_info`); 405 ▶ 3 (`expiration_time`); 406 ▶ 5 (`code`); 416 ▶ 11 (`vt`, `violation_reason`, `source_acct`, `appeal_token`); 500..599 ▶ 4.

Ramas del manejador (`X/0dw`): `perm-banned`, `U13Banned`, `U13Banned from OS age`, `U13 Banned PAA Pending`, `underage-account`, `wf-underage-account`, `VPC required timelock`, `age unknown timelock`, `not authorized`, `missing self LID`, `exception-password`, `login-back in progress` (strings `found`; significado en el servidor inferido).

### 10.4 Apelación de ban y reutilización de exist

`BanAppealExistRequester` envía `/v2/exist` con `context=ban_appeal`, `ban_appeal_token`, `token`, cc/in/lg/lc, `id`, `backup_token`, `gpia`, `_gg`, `_gi`, `recaptcha`, `fdid`, key bundle; precondiciones registradas (`no key bundle`, `attestation preparation failed`); señales de `BanAppealSignalsAggregator`, `BanAppealExistParamsCollector`, `FirstApiLevelSignalCollector`; UI `BanAppealActivity` (extras `is_eu_smb`, `appeal_request_token`, `ban_violation_*`), estados de `BanAppealRepository` `IN_REVIEW`, `UNKNOWN_IN_CLIENT`; MEX `CreateEnforcementAppeal` (no re-verificado en 2.27.2.2). `found`; ver [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md).

### 10.5 Otros ids de AB y telemetría

Ids de AB vistos en el código de registro con nombres o efectos desconocidos: 42669 `0xa6ad` presupuesto de reintentos en endpoints no reintentables; 26242 `0x6682` QPL para endpoints de registro; 24686 `0x606e` icono de soporte; 17577 `0x44a9`; 16644 `0x4104` config int (reintentos de discoverable-credential, inferido); 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641; 26278 `0x66a6` (`SHOULD_ATTEMPT_DC_RECOVERY_IN_REGISTRATION`, lector no localizado). El id `0xddc` (3548) en el parser de `/v2/code` es `"ok".hashCode()`, no una AB prop (`found`).

Eventos WAM (`found`): `wam_reg_init` 2046 (`X/MoT`), `wam_registration_complete` 1342 (`X/Mou`), `wam_login` 460 (`X/1pm`), `login_dns_resolver` 4562 (`X/1Ta`), `wam_otp_retriever` 3468 (`X/KnR`), `wam_automatic_identity_verification` 3966 (`X/IDQ`), `wam_wa_old_code` 3940 (`X/IDK`), `wam_android_rooted_device_check` 3580 (`X/IDP`), `wam_wa_fs_backup_token_event` 6790 (`X/IDh`), `wam_email_event` 5236 (`X/IDk`), `wam_passkey_event` 4696 (`X/IDn`), `wam_android_reg_direct_migration_flow` 2054 (`X/IDl`), `wam_android_direct_migration_improvement` 6406 (`X/Mom`), `wam_reg_contact_sync` 7512 (`X/MoX`), `wam_post_reg_permissions_dialog` 7746 (`X/IDs`).

Funnels: `/v2/client_log`, `/v2/pre_pn_client_log`, logger de funnel in-app `X/ORn`, marcadores QPL `reg_http_*`, `cac_age_*`, `cac_under13_*`, `cac_impossible_age_*`. Ver [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 11. Post-registro

### 11.1 Cronología del cliente (orden según aristas de llamada y strings de log; adyacencia `inferred`)
| Paso | Disparador | Acción del cliente | Handle | Tier |
|------|---------|---------------|--------|------|
| 1 | `/v2/register` OK | `VerifyPhoneNumber.A10` `updateStateOnVerificationComplete`; los modos 4 / 5 omiten la escritura del estado | `X/Nwq` (`SuccessfulRegistrationStateUtils/lid-lifecycle source=verify`) | found |
| 2 | `Nwq.A00` | actualiza el backup token para la nueva cuenta (`BackupTokenUtils/updateBackupTokenOnSuccessfullRegistration`), crea el autoconf verifier si el método es conocido | `X/Nwq`, `X/OgX`, `X/Jxx` | found |
| 3 | `Nwq.A01` | requiere tanto el JID `login` como `lid` (si no `IllegalStateException`); guarda `registration_jid`, `registration_lid` (eventos de anomalía `registration_jid_set_without_lid`) | `RegistrationManager.A0M/A06/A07` | found |
| 4 | `Nwq.A01` | inicia el modo pasivo (`RegistrationManager.A0H`, pref `passive_connection_started`), cancela la alarma `REGISTRATION_RETRY`, borra el archivo `login_failed`; `Nwq.A02` borra los temporizadores por método y `pref_reg_methods_order` | `RegistrationManager`, `X/0Fc.A0X` | found |
| 5 | `Nwq.A01` | siguiente etapa a partir de la lista `pending` del servidor vía `0tB.A00(list)`: si contiene `username` ▶ estado 56, si no 2; `passkey` se difiere | `X/0tB` | found |
| 6 | termina el diálogo (`VerifyPhoneNumber.A17`) | obtiene los upsells de quick-promotion (pref `pref_has_fetched_qp_upsell`), comprobación temprana del upsell de passkey, espera las AB props online con timeout (`startAbPropsTimeout`) | `VerifyPhoneNumber.A17/A0j/A1A` | found |
| 7 | etapa 56 / 2 | `UsernameManagementFlowActivity` (`extra_from_registration`) o `RegisterName` | `ML3.A04/A0K` | found |
| 8 | `RegisterName` | marca `reg_sim_binding_passed`; busca backups de Google / locales; valida el push name (`NX2.A00` ▶ enum `N2M`: `EMPTY_NAME`, `CONTAINS_BLACKLISTED_EMOJI`, ...); foto opcional (fuentes emoji / meta_ai / ig / fb / gallery / camera); `onProfileInfoSubmissionComplete` | `RegisterName`, `X/NX2` | found |
| 9 | `showNextScreen` | upsells (11.4), primers de permisos, Home | `RegisterNameManager.A03/A04` | found |
| 10 | initializer | `RegistrationInitializer.runInternal` (11.2), fija `registration_state` 3 | `X/OhN` (Business `X/Gtx`) | found |

`RegistrationCompletedReceiver` (exportado, permiso de firma `REGISTRATION`) no es el disparador del onboarding; sus strings se relacionan con el caso de co-instalación SMB (`com.whatsapp.SMBRegistrationCompleted`).

### 11.2 `RegistrationInitializer` (consumer `X/OhN`)

Sincronización de contactos (`contact_sync_start`, `last_contact_full_sync`); comprobación de DB lista y restauración de mensajes; pasar a activo (`setconnection/active`, IQ `<iq xmlns="passive" type="set"><active/>`); refresco de listas de difusión y pagos; prefetch de fotos; sincronización de email (`sync_email_address_reg` ▶ `EmailVerificationXmppMethods.A04`); AB-props `fetch_app_version`; reporte pendiente de registro completado (prefs `pending_registration_completion_session_id`, `..._time`); `A0J(3)` = verified; `registration_initialized_time`; opt-in multi-dispositivo (`MDOptInInitializer/forceOptIn`); datos WFS / NTA de las prefs `pref_wfs_user`, `pref_wfs_pw`, `pref_wfs_id_sign`, `pref_nta_disclosure_id`; compuertas PAA / PMTA. `found`; significados en parte inferidos.

### 11.3 Estado de auth y cuenta persistido (solo nombres)
| Elemento | Almacén | Tier |
|------|-------|------|
| JID / LID / cc / número nacional | prefs `registration_jid`, `registration_lid`, `cc`, `ph` (`X/08H.A0m..A0p`) | found |
| `registration_state`, timestamps | prefs de arranque; `registration_success_time_ms`, `registration_initialized_time` | found |
| Edge routing | pref `routing_info` (Base64) desde `edge_routing_info`, reenviada antes de la intro de Noise, tope de 256 bytes (`X/1jz`) | found |
| Par estático de Noise ("authkey") | archivo de prefs `keystore` (envuelto con AndroidKeyStore), rotación `X/OYR` (`AuthkeyRotationManager`, forma de SetAuthkeyIq desconocida) | found |
| PIN 2FA | prefs `two_factor_auth_code`, `two_factor_auth_using_encryption` (cifrado desconocido), prefs de recordatorio | found |
| Dispositivo de confianza, info de wipe | `pref_is_device_trusted`, `registration_wipe_*` | found |
| Cachés de passkey | prefs `reg_passkey_exists`, `reg_passkey_credential_id`, `reg_passkey_created_ts`; archivo de clave raíz PRF `prf_derived_root_key.key` envuelto con una clave de Android KeyStore | found |

Disposición de preferencias de la raíz de datos de la app: [WA_LOCAL_STORAGE_PREFS.md](WA_LOCAL_STORAGE_PREFS.md).

### 11.4 Primer login de chatd y upsells

Ensamblado de `ClientPayload` (proveedores de `X/1ae`; parámetros de conexión `1ac` desde `X/1Tr.A07` / `X/0fh`); los números de campo son campos de `ClientPayload`, los valores solo por fuente:

| Proveedor | Fija | Fuente | Tier |
|----------|------|--------|------|
| `X/1hz` IdentityInfoProvider (Business `X/1ec`) | `username`=1 (uint64 de la parte de usuario del JID; puede ser el LID: log "using lid for login", `product`=20 `WHATSAPP_LID`=4) | JID de login en `1ac.A04` | found |
| `X/1e6` SessionInfoProvider | `passive`=3, `sessionId`=9, `shortConnect`=10, `lc`=24 | estado de la conexión | found |
| `X/1hy` CompanionRegInfoProvider | `device`=18 solo si `registration_device_id` > 0; `devicePairingData`=19 solo en la ruta de compañero | vinculación de compañero | found / inferred (primario) |
| `X/1bL` | `userAgent`=5, `memClass`=37, `yearClass`=36, `oc`=23 (fallback mcc / mnc `000`) | info del dispositivo | found |
| `X/1dt`, `X/1dx`, `X/1e9`, `X/1eA` | `trafficAnonymization`=40, `connectAttemptCount`=16, `connectionSequenceInfo`=43, `paaLink`=44, `pairedPeripherals`=47 | estado de conexión / app | found |
| sin setter Java | `pull`=33, `lidDbMigrated`=41, `accountType`=42, `integrationAttestation`=50 | población nativa desconocida | found (ausencia) / unknown |

Transporte: cabecera edge `45 44 00 01` + longitud de 3 bytes + blob de routing, luego `57 41 06 03`; Noise XX con híbrido ML-KEM-512 opcional (longitud TLV de clave pública 800); el `CertChain` del servidor se verifica contra `WhatsAppLongTerm1` (8.7). Gestor de modo pasivo `X/1TM`, `X/F6n` (estadísticas de abandono / atasco). `found`.

Upsells de primera ejecución (orden según el cableado, `found`): upsell temprano de passkey justo tras la verificación (`passkey_reg_early_upsell_shown`; razones de inelegibilidad `gms_too_old`, `device_not_secured`, `play_services_disabled`, `android_too_old`, ...); upsell de email (`EmailEducationScreen`, `RegisterEmail`, `VerifyEmail`, se omite si se mostró el upsell de passkey); upsell de backup-token (`BackupTokenEducationScreen`; plantillas QP `whatsapp_reg_upsell_add_email`, `wa_reg_upsell_backup_token`); upsell tardío de passkey (`passkey_reg_late_upsell_shown_with_education`); upsell de contraseña (`PasswordUpsellEligibility`); primers de permisos y notificaciones (`RegPermissionsExplainerActivity`, `RegNotificationPermissionPrimerActivity`).

### 11.5 Superficie IQ y MEX tras el registro

Todos los IQs van por chatd. Nombre del transporte MEX `whatsapp-android-mex`; doc_ids del catálogo de ids persistidos de 2.27.2.2; las formas de respuesta más allá de los nombres de campo registrados en logs son `unknown`; ningún doc_id es `tested`. Vocabulario de stanzas: [WA_XML_STANZAS.md](WA_XML_STANZAS.md).

| Op / IQ | Propósito | Notas / doc_id | Tier |
|---------|---------|----------------|------|
| `<iq xmlns="passive" type="set">` `<passive/>` / `<active/>` | salir de / entrar en el modo pasivo | `X/2B3` | found |
| `<iq xmlns="encrypt" type="set">` | subida de prekeys: `registration`, `type`, `identity`, `list{key{id,value}}`, `skey{id,value,signature}`, lote PQ (`pq_list`, `pq_last_resort_key`; log `uploadPqKeys=`, `pqBatchSize=`) | `X/0c1` `MyPreKeysManager` | found |
| `<iq xmlns="urn:xmpp:whatsapp:account">` `<2fa/>` get / set `code`, `email` | leer / fijar el PIN 2FA y el email de recuperación | `X/1Nt`, `X/1Nr.A07` | found |
| `confirm_email` (`context` onboarding / settings) | confirmar el email de la cuenta | `EmailVerificationXmppMethods.A03` | found |
| `<iq xmlns="w:auth:backup:token" type="set">` `token` `type="foa"` | subir el backup token | `X/JNS` | found |
| `<iq xmlns="passkey">` get / set | `credential_create`, `credential`, `key_attestation`, `smax_id` | `PasskeyServerApiImpl` | found |
| `w:biz` business_profile | solo Business | `X/Gtx` | found |
| MEX `GetTwofaQuery` `27607098285573573`, `SetTwofaMutation` `28092515560345874`, `GetRegMethodsInfoQuery` `28676776871949577` | estado de 2FA / métodos | | found |
| MEX `AccountLogoutMutation` `26863447609979194`, `AccountLoginMutation` `27298465499757127` | logout / login-back primario (estados 50 / 51) | `LogoutManager` | found |
| MEX `UsernameSet` `27108705368767936`, `UsernamePinSet` `25529696019976770`, `UsernameCheck` `28847520141576154`, `UsernameGet` `39273761942272284` | username (estado 56; flujo inferido); ver [WA_USERNAME.md](WA_USERNAME.md) | | found |

Otras operaciones del área de registro (password, passkey, dispositivo de confianza, upsell, edad, WAMO, token ACS) están en 14.2.

### 11.6 Verificación en dos pasos, contraseña, multi-dispositivo, backup

El PIN 2FA (`two_factor_auth_code`) se fija tras el registro en los ajustes (`SettingsTwoFactorAuthActivity`); durante el registro el PIN se verifica mediante `/v2/security` o `/v2/register`. Contraseña: (a) sobre `#PWD_WA:11` con una clave RSA del servidor (8.6), (b) contraseña canónica de Meta vía `WaPasswordEncryptionKeyQuery` + `XfbWa*PasswordMutation`, (c) máquinas de estado OPAQUE aPAKE en `libwhatsapp.so` / `librust.so` (`WESOpaqueClient{Registration,Login}`; vínculo con las mutaciones de contraseña no demostrado). Mejora de PIN a contraseña vía `GetRegMethodsInfoQuery.eligibleForPinToPasswordUpgrade`. Dispositivo de confianza: prefs del checkbox; desconfiar con `REREG` en el re-registro.

`RestoreFromBackupActivity` (segunda verificación estado 24 ▶ `code_verification_mode` 4 vía el IQ `verify_pn`), prompts de clave de backup cifrado, `RestoreFromConsumerDatabaseActivity`, `MigrationStartTransferActivity` (migración de app hermana), transferencia de chats (`ChatTransferActivity` ▶ estados 38 / 25 / 49 / 7), restauración de backup de contactos (`ContactsBackupRestoreManager`). Un registro primario no envía `devicePairingData`; la vinculación de dispositivos es un flujo aparte ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)). `found` / `inferred` según se marca.

---

## 12. Diferencias de Business (w4b)

Business `com.whatsapp.w4b` 2.27.2.2 (versionCode 270200200) usa el mismo protocolo, la misma tabla de endpoints y el mismo switch de estados de `Main` con ids de clase distintos (`found`; correspondencia por handle).

| Rol | Consumer | Business |
|------|----------|----------|
| Tabla de endpoints / constructor de peticiones / constructor del cuerpo / paquete de claves | `X/Now` / `X/Nw7` / `X/NrS` / `X/NrP` | `X/GB7` (mismas 16 rutas, `ENC`, `H`) / `X/GHU` / `X/GDI` / `X/GDH` |
| Fachada / cliente HTTP / config de endpoints | `X/O52` / `X/Nz2` / `X/NJz` + `X/NfT` | `X/GOi` / `X/GJl` / `X/Fhx` + `X/G3E` (tabla de alias `X/Fiz`) |
| Atestación / almacén de claves / mapa de razones / clase de token | `X/Nqv`, `X/18X`, `X/18W` / `X/Nok` / `X/NVz` | `X/GCo`, `X/188`, `X/187` / `X/GAu` / `X/Ftd` |
| Tabla de URLs / wrapper de Tigon / silent auth / lanzador del estado del router | `X/0qC` / `X/15s` / `X/OvV` / `X/NXl` | `X/0pz` / `X/15W` / `X/H1K` / `X/FvV` |
| `VerifyPhoneNumber`, cliente Gpia | `smali_classes12` | `smali_classes9` (44389 líneas), `smali_classes17` |

| Tema | Comportamiento de Business | Tier |
|-------|--------------------|------|
| Hosts, pines, archivo de fronting | ninguna diferencia; `Fhx` tiene las mismas 15 filas; `domain_fronting_providers.tsv` y la network security config son idénticos | found |
| User-Agent | `WhatsApp/<ver> SMBA/<release> Device/<mfr>-<model>` (`X/0nC.A00`) | found |
| `token` | el nombre de paquete `com.whatsapp.w4b` y su propio recurso incluido entran en la entrada del HMAC, por lo que los tokens difieren de los de consumer | found |
| `vname` | protobuf del certificado de nombre verificado como parámetro Base64url en `/v2/register`; logs `verifyCode/vname-attached` / `vname-absent` | found |
| Razones | `limited_release` (26) tiene manejadores dedicados en Business (`onVerifyGenericCodeErrorLimitedRelease`, exist status "limited-release"); `biz_not_allowed` (25) en ambos mapas; un literal extra `send_sms` en el lado del parseo | found |
| Diferencias de fachada | sin strings `preloads_app_manager_id`, `preloads_attribution`, `jest_e2e`, sin `verifySecurityCodeViaRegister` independiente (ubicación en otro lugar desconocida) | found / inferred |
| Activities adicionales | `businessregistration.OnboardingActivity`, `MigrateFromConsumerDirectlyActivity`, `MigrationConfirmTransferActivity`, `RequestPermissionFromSisterAppActivity`, creación del perfil SMB bajo `registration/smb/profilecreation/*` | found |
| `RegisterName` / EULA | pasos del perfil SMB (nombre del negocio, categoría, dirección, descripción), `ProfilePhotoReminderManager`; enlaces de ToS y privacidad de Business | found |
| Migración directa desde consumer | Business la solicita vía IPC de la app hermana (`MigrationRequesterBroadcastReceiver`, content providers; el manifest de consumer tiene `MigrationContentProvider`, Business no); extra `is_from_direct_migration_flow` | found |
| Post-registro | `RegistrationInitializer` `X/Gtx` fija el perfil de negocio `w:biz` (v=3) y emite el broadcast `com.whatsapp.SMBRegistrationCompleted` (extra `jid`); coexistencia (`coex_products`, `coex_usecase`, `CoexReregReonboardingInitializerImpl`) | found |
| Comportamiento del servidor para Business | no observable estáticamente | unknown |

Ver también [WA_BUSINESS_APP.md](WA_BUSINESS_APP.md).

---

## 13. Capa nativa (JNI, bibliotecas, funciones clave)

Las direcciones son direcciones virtuales de Ghidra en `libwhatsapp.so` 2.27.2.2 (8,601,656 bytes).

```
UI ▶ Repository ▶ X.O52 (RegistrationHttpManager)       params assembled in Java (key bundle NrP, native signal map A0W)
        O52.A0h(): Kotlin = AB 24762 (0x60ba) OR 24763 (0x60bb)          [log tags "<op>/kotlin" vs "<op>/wamsys"]
        ├─ Kotlin: KotlinRegistrationBridge ▶ RetryingHttpClient ▶ Nz2 ▶ NrS (ENC)                 (0 native methods in the bridge)
        └─ WAMSYS: X.NyW subclasses Mz5..MzI ▶ JniBridge.jvidispatch<sig>(sel,..) ▶ libwhatsapp.so WCR C engine
                   builds the ENC body, URL = https://v.whatsapp.net + path ▶ MCI session ▶ Java DataTask ▶ Tigon ("WaMsysRequest: 1")
                   result via JniBridge.jnidispatch<sig> ▶ X.NAr ▶ X.Mz4 "WamsysRegistrationWrapper" callbacks A00..A0E
```

Incluso en la ruta Kotlin se entra en la biblioteca nativa: `O52.A0v` arranca `WaMsysSetup/bootstrapForReg` (`X/1W1.A04`) y `O52.A0W` fusiona el mapa de señales nativo. El valor por defecto de los flags selectores es `unknown`.

| Biblioteca | Rol en el registro | Tier |
|---------|----------------------|------|
| `libwhatsapp.so` (24,944 funciones volcadas) | tabla JNI (49 nativos), motor WCR (WhatsAppCoreRegistration), GPIA, sondas de integridad, tabla de strings, AES-GCM de mbedTLS, `curve25519_scalarmult` | found |
| `libwhatsappmerged.so` | contenedores MCF / MCI, APIs de base64 y strings; strings de ML-KEM / Noise; sin lógica de registro | found / inferred |
| `libcurve25519.so` | nativos `NativeCurve25519Provider` X25519 / XEdDSA / VOPRF | found |
| `libwasafe.so`, `libwasafedeps.so` | señales WASafe, ECIES de WAFFLE (`WASafeDepsCrypto*`), invocadas vía dlsym desde `libwhatsapp.so` | found |
| `librust.so` | strings de cliente OPAQUE / vesta, `jni_registration` (crate JNI no relacionado); sin código de endpoints de registro | found / inferred |
| `libohai.so`, `libsodium.so`, `libvoprf-*.so`, `libtransparency.so`, `libvesta_client_jni.so` | no se encontró uso en el registro | found (ausencia) |
| `libSecureComponent.so` (split de consumer), `libdgw-tigon-service.so` | no examinadas / rol basado en el nombre | unknown |

`JniBridge` (`com/whatsapp/wamsys/JniBridge`) tiene 97 métodos: 49 `static native jvidispatch<sig>` (Java ▶ C, el primer argumento int/long es un selector; registrados vía `RegisterNatives`, VAs de stub `0x444080..0x44ed20`) y 48 estáticos Java, 30 de ellos upcalls `jnidispatch<sig>` buscados por nombre. `X/0fP` (callbacks de AndroidRegistration) está vacío; los resultados llegan por `X/NAr` / `X/Mz4`. La clase de tarea Java se bloquea en `CountDownLatch.await(60000 ms)` (`found`).

| Familia JNI / selector (VA del stub) | Tarea Java / llamador | Petición nativa | Tier |
|---------------------------------|--------------------|----------------|------|
| `IOOOOO` 0 (`0x44be40`) / 1 | `Mz7` / `O52.A06`, `O52.A0n` | `/v2/reg_onboard_abprop` / `/v2/challenge` | found |
| `IOOOOOOOOOO` 0 (`0x44c1b4`) / 1 | `MzC` (`O52.A0p`) / `MzB` | `/v2/exist` / `/v2/client_log` | found |
| `IIIIOOOOOOOOOOOO` (`0x44c758`) | `MzI` / `RequestCodeRepository` | `/v2/code` | found |
| `IOOOOOOOOOOOOO` (`0x44ce7c`) | `MzG` / `VerifyCodeRepository`, `O52.A0r/A0s` | `/v2/register` | found |
| `IIOOOOOOOOOO` (`0x44d204`) | `MzF` / `O52.A08` | `/v2/security` | found |
| `IOOOOOOO` 0..3 (`0x44d56c`) | `MzA`, `Mz8`, `MzH`/`MzE`, `Mz9` | `/v2/autoconf`, `/v2/wfs`, `/v2/consent`, `/v2/pre_pn_client_log` | found |
| `IOOOOOO` (`0x44de08`) / `IOOOOOOOOO` 0, 1 (`0x44e018`) | `Mz6` / `MzD` | `/v2/autoconf_verifier` / `/v2/device_logout_send`, `_fetch` | found |
| `IOOOO` 2 (`0x445ed0`) | `Mz5` / `O52.A0q` | `/v2/passkey_auth` | found |
| `IOO` 0, `IOOO` 0, `OOO` 0x10, `IIDOOOO` | `X/1W1.A04`, `O52.A0v`, `O52.A0W`, clase de señales de integridad | init del gestor WCR (`0x4710d8`, `0x451a74`); almacenar la tripleta del prekey PQ last-resort; mapa nativo de señales de dispositivo / integridad (`FUN_004579f4`); generación del parámetro GPIA (`0x4642d0`) | found |

Upcalls de resultado: `NAr.A00` log pre_pn, `A01` client log, `A02` passkey_auth, `A03` fetch, `A04` send, `A05` challenge, `A06` wfs, `A07` abprop, `A08` consent, `A09` exist (el mayor), `A0A` code, `A0B` register (incl. `coexProducts`), `A0C` security, `A0D` autoconf, `A0E` autoconf_verifier (`found`; roles de selector 1 y 8-0xb inferidos).

| VA | Nombre (restaurado) | Función | Tier |
|----|-----------------|----------|------|
| `0x451a74` | `WCRManager_create` | carga el registration id, el identity / signed prekey, la auth key | found |
| `0x467e3c`, `0x467fd8`, `0x467b08`, `0x4689ec` | `WCRBuildURL`, `_WCRRegistrationDoExecuteRequest`, `WCRCreateURLRequest`, `WCRBuildQueryString` | host + ruta de la tabla de strings; encola en la cola MCI; POST con cuerpo `ENC=<enc>` y `&H=` cuando el bit 0 del flag está activo (flag 0 para abprop, client_log, pre_pn log); uniones en percent-encoding | found |
| `0x468c18` | `WCREncryptQuery` | X25519 efímero, ECDH con la clave embebida de 32 bytes, AES-GCM (`0x489f44`), Base64 URL-safe | found |
| `0x46aaa0`, `0x46ac0c`, `0x46ae60`, `0x46b0cc` | `WCRAddCommonParams`, `WCRAddIdAndBackupToken`, `WCRAddKeyBundleParams`, `WCRAddTokenAndAdId` | `cc`, `in`, `lg`, `lc`, `fdid`, `expid`, `access_session_id`; `id`, `backup_token`; paquete de claves; `token`, `advertising_id` | found |
| `0x46b16c`..`0x46ec24` | parsers de status / tipo de login / respuesta / razón / campos de ban / nombre de método / `second_factor_methods` | conjunto de status {`ok`, `sent`, `fail`, `attached`, `verified`}; tipo de login {`new`, `existing`}; 14 nombres de método (`any`, `sms`, `voice`, `flash`, `autoconf`, `wa_old`, `captcha`, `email_otp`, `passkey`, ...); el parser de razones tiene 49 valores | found |
| `0x48cb78`, `0x48d154` | `_WCIRetryingHTTPCreateMCIURLRequest`, `_WCIRetryingHTTPDataCompletionHandler` | reescritura de fronting de `{PATH}` / `{QS}`; reintento ante HTTP >= 500 / error, host de fallback `vx.whatsapp.net`; máximo de intentos y backoff no decodificados | found / unknown |
| `0x488578`, `0x89e1bc` | `WCIDecryptString(idx)`, `curve25519_scalarmult` | descifrado de la tabla de strings; primitiva X25519 | found (nombre inferido) |

Vocabulario de status y razones solo nativo más allá del bridge Kotlin: status `verified`, método `captcha`, razones `app_store_age`, `consent_underage_block`, `consent_impossible_age`, `consent_parent_block`, `challenge_email_start`, `disabled`, `flash_disabled`, `old_platform`, `biz_not_allowed`, `code_checkpoint`, y claves `icdc_*`, `wa_device_id`, `devices`, `ent_access_token`, `ent_canonical_fbid`, `invited_user_hash`, `idv_token` (una forma de lista de dispositivos ICDC, aparentemente para una ruta sin referencia; `found` como pertenencia a un conjunto, interpretación inferida).

Tabla de strings nativa cifrada: `FUN_00488578(idx)` descifra la entrada `idx` de una tabla de 104 entradas (AES-128-ECB vía mbedTLS, clave almacenada junto a cada entrada; ofuscación, no secreto, `inferred`). Clases decodificadas (`found`): las rutas de endpoints (las 16 rutas Java excepto `/v2/invite_preview`; `/v2/acverify*` en ninguna), `https://v.whatsapp.net`, `ENC`, `H`; entradas sin cargador hallado en el volcado (alcanzabilidad `unknown`): `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_reg`, `/3p/interop_msgr_reg`, tres hosts `reg-e2ee` de la familia Meta; transporte de telemetría WAM (no es registro); rutas de sondas de root / emulador / monkey; sonda de hash del APK; claves de señales de integridad (`_dh`, `_lh`, `_ln`, `_iln`, `_isb`, `_is`, `_icr`, `_das`, `hwfp`, `_p`, `_ip`, `_n`, `_gg`, `_acg`, `_acj`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`, `em`, `ai`, `ap`, `ae`, `mu`, `mp`, `bi`, `sv`, `sb`, `su`, `aid`, `did`).

El mapa nativo de señales (`OOO` sel 0x10, `FUN_004579f4`) recopila copias de señales de Google (`_gg`, `_gi`, `_gp`, `_ga`, `_ge`, `_gs`), automatización / boot id, sondas `su` / emulador, hashes de bibliotecas y de la app, hashes de bibliotecas cargadas y `em` de WASafe (condicionado por booleanos de config WAJ). Los valores no se interpretan; qué claves llegan a las peticiones `/v2/*` es `unknown`. Atributos de la petición GPIA: `token`, `sha256`, `packageName`, `code`, `retries` (`0x465220`). Criptografía nativa: misma clave fijada del servidor y mismo layout que 8.1; Curve25519 / XEdDSA a través de `libcurve25519.so` y mbedTLS (`WESCryptoProviderGcmEncrypt` `0x489f44`); prekey ML-KEM-1024 por `KEMKeyPair.generateNative` (`0x2e6e0c`); máquinas de estado OPAQUE (`WESOpaqueClient*`) en `libwhatsapp.so` / `librust.so`. No existe ningún handshake Noise de registro nativo para las llamadas REST. Hallazgos de bibliotecas: [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md).

---

## 14. Superficie previa al registro

### 14.1 Superficies y deep links
| Superficie | Se ejecuta cuando / red | Handle | Tier |
|---------|---------------------|--------|------|
| Parseo del install-referrer | primer arranque tras la instalación desde Play; ninguna | `X/JyD` (Business `X/GtI`) | found |
| Deep links hacia el registro | enlace desde navegador / SMS / Instagram; ninguna hasta `/v2/exist` | `DeepLinkActivity`, `X/Hsh` | found |
| EULA / ToS / privacidad | estado 0; ninguna al aceptar (`tos_version` se añade a las peticiones posteriores) | `EULA`, `X/Nlw` | found |
| Entrada y validación del teléfono | estado 1; `/v2/exist` tras la validación | `RegisterPhone`, `X/JRK`, `X/18d` | found |
| AB props pre-chatd | alrededor de exist, a diario; `/v2/reg_onboard_abprop` | `O52.A06`, `PreChatdABPropsUseCase`, `X/OWi` | found |
| Vista previa de invitación a grupo | enlace de invitación en una instalación nueva; `GET /v2/invite_preview` | `X/NpY`, `X/OfY` | found |
| Consentimiento / edad | exist o code devuelve el estado de consentimiento; `/v2/consent` + ops MEX de edad | bridge `A06/A09/A0V`, `dobverification/*` | found |
| Fallback de red | fallo HTTP / de conexión; hosts de fronting, `g-fallback`, proxy del usuario | `RetryingHttpClient`, `X/1UD`, `X/0h5` | found |

Deep links (`found`): alias de App Links `com.whatsapp.VerifyOtpDeepLink` para `https://v.whatsapp.com` y `https://b.whatsapp.com` ▶ `DeepLinkActivity`; `DEEP_LINK_WEB_SIGNUP` (código de 6 dígitos ▶ pref `web_registration_otp`, `context=web_registration`); `DEEP_LINK_SERVER_INVITE` (query `sc`, 10 alfanuméricos ▶ `server_invite_otp`, `context=invite_registration`); `DEEP_LINK_UNBAN_OTP_AUTO_VERIFY` (query `ubc`, 6 dígitos ▶ `unban_otp`, `context=unban_registration`); `DEEP_LINK_USER_INVITE` (`/dl/code=<10 chars>`); enlaces de configuración de proxy, de código de chat-transfer, de code-linking y de atribución de descargas. Las claves del install-referrer incluyen `utm_source`, `wame_code`, `1on1_invite_code`, `invite_code` (▶ `GET /v2/invite_preview type=public_group`), `event_code`, `org_invite_token` (▶ `type=org`), `qr_code`, `pre_reg_gc` (▶ `type=group_creation`), `wsu` (▶ `web_registration_otp`), `server_invite_code`, `unban_code`, `wa_web_visit_id`, `bct` (backup token), claves de reclamo de username. Otros filtros: `WhatsAppVpcEntryActivity` (consentimiento parental), `TpalOAuthRedirectActivity`, `cuif.ConsentActivity`; receptores de reenganche `EnterPhoneNumberNotificationReceiver`, `OnboardingIncompleteReceiver`, `RegRetryVerificationReceiver`, `PreRegNotificationLearnMoreReceiver`. Detalle: [WA_DEEP_LINKS.md](WA_DEEP_LINKS.md), [WA_ACCOUNT_LESS_SURFACE.md](WA_ACCOUNT_LESS_SURFACE.md).

Detección y validación de país: `res/raw/countries.tsv` (243 filas x 24 columnas; código ISO, código de llamada, lista MCC, longitudes permitidas, prefijos troncales, grupos de formato, columna de región de ToS `row` / `eu` usada por la decisión del advertising-id); validadores `X/JRK.A00(cc, number)` (Business `X/GOM`) con una copia de libphonenumber dentro del DEX; país por defecto desde la SIM; diálogo de confirmación del número antes de `/v2/exist` (`found`). EULA: enlaces de privacidad / términos, texto por región, comprobación del reloj (`EULA/clock-wrong`). Cambio de número: `ChangeNumberOverview` ▶ `ChangeNumber`, `old_phone_number` en llamadas posteriores, pantallas de notificar a los contactos, `ChangeNumberManager.sendChangeNumber` (`X/1E4.A05`, stanza de notificación desconocida). Eliminar cuenta: `DeleteAccountActivity` / `DeleteAccountV2Activity`, IQ `urn:xmpp:whatsapp:account` `<remove>` (`X/0zM.A01`; formato de respuesta desconocido), estado de arranque en frío 6. PIN olvidado: `VerifyTwoFactorAuth.ForgotPinDialog`, `wipe_type` offline / full, espera desde `wipe_wait`, reset de `/v2/security` con `wipe_token`. Caducidad del build: estática `Roadblocks/regularExpirationDate` (`X/0A7`) 2027-02-01 consumer, la `software_forced_expiration` enviada por el servidor la sobrescribe; `minSdkVersion 23`, `targetSdkVersion 37` (`found`).

### 14.2 Operaciones `w:mex` alrededor del registro (doc_ids como en el research archive)

Persisted queries de Pando vía `WaMexCallBuilder`; esquema `whatsapp-android-mex` (operaciones www: `whatsapp-android-www`); los doc_ids son los valores del catálogo Android de 2.27.2.2 (`found`, contrastados con el catálogo de 2.26.49.6). Las variables marcadas "(source)" provienen solo del código fuente de un cliente de terceros; los campos de respuesta anidados son `unknown`; nada es `tested`. Las mutaciones conservaron su doc_id desde valores de fuentes antiguas hasta 2.27.2.2; las queries rotaron. Catálogo completo e historial de rotación: [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md).

| Operación | doc_id (2.27.2.2) | Variables / raíz de respuesta | Tier |
|-----------|-------------------|---------------------------|------|
| `HasPasswordQuery` | `25386132944400003` | ninguna; `xwa2_has_password` (valor de la fuente `25379221318423478` obsoleto) | found |
| `SetPasswordMutation` / `CheckPasswordMutation` / `DeletePasswordMutation` | `33855141324134176` / `26881928138061632` / `27247058691550586` | `input{password, old_password?}` (source); `xwa2_set_password`, `xwa2_check_password`, `xwa2_delete_password` | found |
| `GetRegMethodsInfoQuery` | `28676776871949577` | ninguna; `xwa2_get_reg_methods_info`: `has_pin`, `password.has_password`, `eligibleForPinToPasswordUpgrade` | found |
| `GetTwofaQuery` / `SetTwofaMutation` | `27607098285573573` / `28092515560345874` | `device_id` (SHA-256 de un string local), `twofa_enabled` | found |
| `WaPasswordEncryptionKeyQuery`, `XfbWaCreatePasswordMutation`, `XfbWaChangePasswordMutation` (www) | `27318258844468227` / `36595298760118580` / `27534818572826036` | `encrypted_password` | found |
| `PasskeyExistResponseQuery` / `PasskeyListExistResponseQuery` | `29959071793682838` / `29302342196118997` | ninguna; `xwa2_passkey_exist_response`, `xwa2_passkey_list_exist_response` (valores antiguos de la fuente obsoletos) | found |
| `PasskeyRequestChallengeMutation` / `PasskeyVerifyChallengeMutation` / `PasskeyDeleteMutation` | `26311497405176139` / `26876394218624479` / `25225683640428243` | verify: `credential_id`, `authenticator_data`, `client_data_json`, `signature` (source); delete: `credential_id` | found |
| `RegistrationPasskeyStartRegisterMutation` / `FinishRegisterMutation` | `25415371271434748` / `24611221275218156` (más `Enable` / `Disable` / `Clear` / `UpdateClientEncryptionStatus` `25147880151540247` / `27775237998742831` / `25111972538494859` / `24866837389649930`) | finish: `credential_id`, `attestation_object`, `client_data_json` (source) | found |
| `AddTrustedDeviceMutation` / `GetTrustedDevicesQuery` / `DeleteTrustedDeviceMutation` / `UntrustTrustedDeviceMutation` | `24522952587403287` / `27153479274308570` / `33867503889559538` / `26574930682133620` | `device_id`, `device_name`, `last_ts`, `latitude`, `longitude`; untrust `reason=REREG` (2.26.36.1); punto de llamada `RegTrustedDeviceGraphQLHelper` | found |
| `GetRegistrationUpsells` / `GetDynamicRegistrationUpsells` / `RegistrationUpsellShown` / `RegistrationDynamicUpsellShown` | `7568663459923361` / `28809288025418238` / `25896605016620945` / `25435755019399064` | `upsell_id`; `xwa2_dynamic_reg_upsells` (nombres heredados ausentes del smali: inferred) | found |
| `RegAccountTransferVerifyTokenMutation`, `GetWaOldResponse` | `7580940708621318`, `25784374561179853` | `token`; ninguna (`expiry_tts`) | found |
| `GetAutoConfConfidenceChallenge` / `ValidateVerifierConfidence` | `25578301865133112` / `25879669248324812` | `autoconf_cf_last_ping`; `verifier_id`, `confidence`, `auth_challenge` | found |
| `AgeCollection` / `SubmitAge` / `GetAgeExperience` / `SetAgeExperienceMutation` | `28777969948525048` / `26049558371296621` / `39911998051779941` / `26051006311231325` | `input{birth_year, country?}` (source) | found |
| `GetUNKUAgeCollectionInfoQuery` / `WamoAfsAgeCollection` / `WaffleUserAgeCheckQuery` | `25889467174066434` / `26154657254175071` / `26764575806469446` | desconocidas (solo la última tiene punto de llamada) | found (1 de 3) |
| `TosSetResult`, `FetchUserNoticesByID`, `WamoFetchAdhocNoticeById` | `25225843213776555`, `24915568951426291`, `24836056786043942` | `tos_id`, `result`, `notice_stage`, `dependent_id`; `notice_ids` | found |
| `VpcRequestConsent` / `VpcDecideConsent` / `VpcRedeemConsent` | `29459387233691016` / `27431173896580682` / `30279632131623655` | `action`, `token`, `scopes` | found |
| `GenerateLinkingDataBundle`, `GetCacheableUnlinkedDataBundle`, `GetUnlinkedDataBundle`, `GetDsbInfo`, `GetUnpauseWithoutFoaNonce` | `29616293324638717`, `28227909353555527`, `27312253971806041`, `24832343819719050`, `29267872862838654` | ninguna (campos de elegibilidad NTA) | found |
| `WamoUserIdVersion` / `SetWamoUserIdVersion` | `7832084743535023` / `8148672891859281` | ninguna / `version` | found |
| `WWWGetNonceForCompanionDevice`, `WWWExchangeNonceForAccessToken`, `WWWTradeNonceForAccessTokens`, `WWWCreateAccessToken`, `WWWCreateUser`, `WWWDeleteUser`, `WWWGetCertificates`, `WWWValidateCanonicalUser` | `24635485196143064`, `25727187160203620`, `24184092467936760`, `7956082757804344`, `8548056818544135`, `7989555047767245`, `26134625216181237`, `26336216866031557` | `nonce`, `nonces`, `user_id`, `input`, `token` (familia de tokens ACS) | found |
| `WWWTriggerAcountRecovery` (la ortografía es la de WhatsApp) | `24896267680055094` | `phone_number` (source); `nonce_encryption_key`, `use_case`, `registration_trace_id`, `request_id` (app, [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md) sección 9) | found |
| `AccountLogoutMutation` / `AccountLoginMutation` | `26863447609979194` / `27298465499757127` | `enabled_biometric`; punto de llamada `LogoutManager` | found |
| `GetAccountEmailStateQuery` | `40577184611896434` | desconocidas; nueva en 2.27.2.2 (ausente del catálogo de 49.6), string smali en `X/5OF`; relación con el registro inferida del nombre | found |
| `FetchReachoutTimelockQuery` / `RemoveAccountReachoutTimelock` | `28799938419666228` / `25040013452293167` | desconocidas | found |
| `GetPreRegGroupSetupQuery` / `GetPreRegGroupAddRequestsQuery` / `SendPreRegGroupInvitesMutation` | `30376131075307164` / `24289956657350147` / `29245962545093486` | `preRegGroupCreationCode`; `groupJid`, `phoneNumbers`, `emails` | found |
| `GetInviteInfo` / `GetWaMeLinkQuery` / `QRCodeScan` | `28739831402335149` / `28524705720558348` / `28094661400207385` | código de invitación del referrer | found |
| `GuestMetaConfigFetchMutation` (www) / `MobileConfigFetchQuery` / `MobileConfigConsistencyLoggingQuery` | `29849076458110414` / `38808546565425547` / `40810973575156506` | `unit_type` | found |
| `ReportSimStatus` | `36650869897861120` | `sim_status`, `force_logout`, `device_network_state`, `source` + telemetría de la ranura SIM (`SimStatusMexReporter`) | found |
| `UserCountryCodeGet`, `WaVerifyDeepLinkQuery` (www), `OhaiKeyConfigQuery` | `28521691434198653`, `29667450026226787`, `24125252010416736` | `input` (lids); `platform`, `release_channel`, `url`; ninguna (sin referencia desde clases de registro) | found |

Los ids que solo figuran en el código fuente de terceros (`GetImagineMeOnboarded` `25082125671408942`, `DeleteImagineMeOnboarding` `7106989772737677`) no aparecen en ningún catálogo de primera parte ni en 2.27.2.2; la misma fuente codifica ids distintos para `SelfContactsQuery`, `SuggestedContactsV2`, `UsyncQuery` que los valores de Android `29166244983007672`, `29369474772663779`, `29124469490552615` (un tercer valor distinto por build, de modo que la explicación "WA Web vs Android" no está respaldada). `CreateEnforcementAppeal` y las operaciones de contactos (`ContactsUploadMutation`, `ContactsBackupMutation`, `ContactsBackupQuery`, `UserCountryCodeGet`): [WA_BAN_SYSTEM_DEEP_EN.md](WA_BAN_SYSTEM_DEEP_EN.md), [WA_USYNC.md](WA_USYNC.md).

---

## 15. Cambios respecto a 2.26.36.1 / 2.26.49.6
| # | Delta | Dirección | Tier |
|---|-------|-----------|------|
| 1 | 16 rutas `/v2/*` + `ENC` + `H` (XOR `0x12`); `/v2/acverify*` ausentes (también en 49.6); confirmación de account-defence vía `/v2/device_logout_send` / `_fetch`; `reg_onboard_abprop` es el prefetch de AB (estaba mal mapeado); `/v2/wfs` y `/v2/invite_preview` presentes (`invite_preview` añadido en 49.6) | corregido | found |
| 2 | Cuerpo `ENC=` (+ `&H=` + `Authorization`); mapa de política por endpoint `NJz` / `NfT`; cliente de reintentos Kotlin con estrategias de fronting y backoff cuadrático (36.1 decía "exponencial") | documentación nueva | found |
| 3 | Paquete de claves en cada petición del bridge salvo `pre_pn_client_log` (36.1: solo register); `e_pq_last_resort_{id,val,sig}` solo cuando las tres están presentes (añadido en 49.6); `e_keytype` `{5}` releído | corregido | found |
| 4 | La entrada de contraseña de `token` = nombre de paquete + recurso incluido (36.1: solo el recurso) | corregido | found |
| 5 | `expid` = `perf_device_id` persistido (36.1: aleatorio por petición); `fdid` = UUID aleatorio `phoneid_id`; `fid` = `phoneyid_id\|ts` | corregido | found |
| 6 | `type` de la respuesta: `new` / `existing`; `login` en lugar de `new_jid`; status `verified` solo en el parser nativo | corregido | found |
| 8 | Parámetros nuevos desde la línea base: `client_metrics`, `gpia`, `cred_token`, `tos_version`, `entrypoint`, `old_phone_number`, bloque de telemetría de SIM / dispositivo, `recaptcha`, `vname`, `passkey_login_status`, `coex_*`, `lid_blocklist`, `sim_binding_warning`, `next_method_required` | nuevo | found |
| 9 | Paquete de UI reestructurado bajo `app/`, `verification/`, `core/`, `ui/task/` (`com.whatsapp.registration.ui.task`, nombres claros; 36.1: `p152ui/task`); nuevos `simbinding/*`, `RegLinkChoiceActivity`, `NtaPhoneNumberPicker`, `DeepLinkAutoVerifyUseCase`, `RequestServerDrivenOtpCodeBottomSheetFragment`, `PreChatdABPropsUseCase`, clases de upsell de passkey / password / QP | estructural | found |
| 10 | La elección del método la dicta el servidor (`fallback_methods`, `recommended_method`, `num_visible_dbs_methods`); más de 15 tokens frente a sms / voice / flash / wa_old | ampliado | found |
| 11 | Letras del bridge reordenadas respecto a 36.1; `generateAuthCodeStandalone` / `verifyAuthCodeStandalone` ausentes | tabla de 36.1 obsoleta | found |
| 12 | Ciclo de vida del LID (`RegistrationManager/lid-lifecycle/*`): `login` y `lid` ambos requeridos tras register; el username de chatd puede ser el LID | nuevo | found |
| 13 | La tabla de 12 patrones de Noise sin cambios; prólogo `57 41 06 03` leído en `X/1jx.A04` (fuentes anteriores del research archive discrepaban entre `[5,2]` y `[5,3]`); cabecera edge `45 44 00 01` | aclarado | found |
| 15 | Nueva op `w:mex` `GetAccountEmailStateQuery`; de los doc_ids del área de registro solo `SuggestedContactsV2` rotó de nuevo | nuevo | found |
| 16 | Business 2.27.2.2 leído para bridge, paquete de claves, strings de push y comportamiento (sección 12); caducidad estática del build 2027-02-01 | nuevo | found |

Hosts sin cambios (`v.whatsapp.net`); los árboles anteriores 2.20 / 2.23 contenían URLs XOR completas de 4 endpoints, 2.24+ base + rutas relativas, 2.25 añadió `rupload.facebook.com` (historial). Conteo de clases del paquete de registro: 2.20.13 21, 2.23.10.74 45, 2.24.1.71 67, 2.25.20.83 146, 2.27.2.2 131. Mapa de ids de clase entre builds (por handle): tabla de endpoints `X/Now` (2.27) / `X/LSC` (49.6) / `AbstractC40286Hkc` (36.1); helper del paquete de claves `X/NrP` / `X/LVl` / `C40430HnC`; tabla Noise `X/1l2` / `smali/X/1X5` / `C40491kT`; AuthKeyStore `X/18W` (Business `X/187`); tabla de URLs `X/0qC` (`X/0pz`); mapa DNS `X/WCo`; token `X/NVz` (`X/Ftd`); caducidad `X/0A7` (`X/09v`). Historial de versiones entre builds: [WA_VERSION_CHANGES.md](WA_VERSION_CHANGES.md).

---

## 16. Incógnitas y preguntas abiertas
| # | Elemento | Por qué es desconocido |
|---|------|-------------|
| U1 | Comportamiento del servidor de cada endpoint: parámetros obligatorios vs opcionales, efecto de omitirlos, semántica de status / razones más allá de los strings del cliente, valores de límite de tasa, escalas de espera, topes; uso en el servidor de `H`, `Authorization`, `token`, `gpia`, `cert`, paquete de claves, campos de telemetría; aceptación del fallback de query en claro tras una excepción de ENC | no se envió nada, sin captura |
| U2 | Valores en vivo y por defecto de los ids de AB / config `0x60ba`, `0x60bb`, `0xa6ad`, `0xea9`, `0x859e`, `0x78e`, `0x81a..0x81f`, `0x9625`, `0x69ab`, `0x945e`, `0x9f31` (por tanto si Kotlin o WAMSYS es el valor por defecto en producción, y la firma `H` / el algoritmo de clave en runtime); nombres de los ids de AB 41786, 47286, 35178, 30037, 30038, 30589, 32520, 39149, 36568, 38641, 14434, 42669, 16644; si `0x63dd` es un flag o dos | servidos en runtime / sin entrada de catálogo |
| U3 | Si Tigon aplica el conjunto de pines al POST de registro; si el POST resuelve `v.whatsapp.net` a través de `X/1TI` + las IPs de fallback de `X/WCo`; timeout de petición de Tigon; si `WAUserAgentInterceptor` reescribe el UA; comportamiento de cabeceras duplicadas; política de reintentos nativa de WAMSYS | stack nativo, no decodificado |
| U4 | Segundo flag que selecciona `/v2/security` vs verificación vía register (además de la AB `0x6667`); nombres de pares añadidos por `O52.A0n` (challenge) y `O52.A0s` (segundo factor) | argumentos no trazados |
| U5 | Claves del mapa de extras nativo (`jvidispatchOOO` sel 0x10) y cuáles llegan a `/v2/*`; selectores 7 / 0xa; alcanzabilidad de `/v2/captcha_verify`, `/v2/fb_icdc_fetch`, `/v2/fb_register_v2`, `/3p/interop_*`, hosts `reg-e2ee*` solo nativos | despacho por `RegisterNatives`, sin cargador en el volcado |
| U6 | Layout de la salida de `WAJIntegrityCreateEncryptedStringUsingKey`; nombres sondeados por `libwasafe.so`; códigos de estado `0x564d01..0a`; transformación token-a-param de `gpia`; AAD de la llamada AES-GCM nativa; entropía de la generación de claves ML-KEM en JNI; serialización del `e_pq_last_resort_val` firmado | ofuscado / no leído |
| U7 | Cifrado del sobre de contraseña `O52.A0L`, del almacenamiento del PIN 2FA (`18c.A02`); clase de origen de `foa_backup_token`; formato de `appeal_token`, `dob`, `hasav`, `entered`, `image_blob`, `audio_blob`, `aux_attributes`, `param`, `ent_access_token`, `ent_canonical_fbid`, `passkey_aaguid`; estructura de blob de `client_capabilities` / `client_start_message` / `auth_response` / `encrypted_verifier_data` | lecturas parciales, opaco o fijado por la UI |
| U8 | Nombres de estado de 6 (setter), 16, 27, 28, 30, 35, 48; setters de 55; rama de status 2 de `Mxp.A4r`; mapeo de razones al exist status 23 vs 25; semántica de `link_choice`, `first_dbs_eligible`, `verify_pn_device`, `flash_type`; orden de `second_factor_methods`; cómo se elige `reset_method` | sin evidencia inequívoca, ints / arrays sin etiqueta |
| U9 | Si el IQ `verify_pn` está activo en producción (compuerta `useEmailPNOtpIq`); forma de `SetAuthkeyIq`; stanza de notificación de change-number; respuesta `remove` de delete-account; forma exacta de la URL de los enlaces `wsu` / de descarga | compuerta no resuelta, no extraído |
| U10 | Si `/v2/acverify*` eran las mismas llamadas con otros nombres; `possible_migration` (no es un string exacto en 2.27.2.2); `RegAccountTransferRequestCodeMutation` (no encontrada); rol de `/v2/invite_preview` más allá de la vista previa; si el proxy del usuario se aplica al HTTP `/v2/*`; si existe alguna ruta de relay de registro | sin Java anterior, solo ausencia |
| U11 | Significado de `rc`, `rc2`, `jest_e2e`, `suma`, `eu`, `pid`; expansiones de "PAA" y "UNKU"; mecánica de silent-auth (TS.43, vinculación celular, timeouts); tope de reinicios de SMS Retriever; tope de consulta de account-transfer; si 2.27.2.2 añadió un método más allá de 7.1; si los campos `enc_*` del push envuelven el OTP | solo literales / no releído |
| U12 | Código flash = dígitos finales del número llamante y su longitud; a qué se dirige `type=1` (`WA_TWO_FA_CONTACT_POINT`, quita `cc` / `in` de code y register); variables, respuesta y relación con el registro de `GetAccountEmailStateQuery`; variables y campos de respuesta anidados de todas las operaciones mex (tipadas con Argo) | solo estructura / no extraído |
| U13 | Comportamiento del servidor para Business y diferencias de `ClientPayload`; comportamiento WCR nativo de `libwhatsapp.so` en un build actual de Android; layout de la DB Signal primaria en 2.27.2.2 | solo diff estático |


Conflictos residuales entre archivos de ángulo del research archive, resueltos: valor por defecto del alias de atestación (el mapa de config por defecto y el constructor de alias dinámico tienen valores distintos, ver 8.2); origen de `fdid` (UUID aleatorio, `X/1d3`); prólogo de Noise (encontrado en `X/1jx.A04`); `_gp` (ausente en Java, presente en la tabla de strings nativa); `0x60bb` (bool de config que alimenta `O52.A0h` junto con `0x60ba`); los timeouts de silent-auth reutilizan las constantes de Tigon `0x3a98` / `0x7530` (rol de `0x1388` desconocido). Para cualquier mejora a `tested` se requeriría una comparación con captura en vivo del layout de ENC, el calendario de Noise y `token`.

---

## 17. Notas y límites

Solo análisis estático. No se capturó ni interceptó tráfico; los detalles de serialización de las peticiones, los umbrales del servidor y el comportamiento de éxito no se observaron. Este reporte describe la forma del protocolo de registro con fines de documentación y defensa. No contiene ningún procedimiento para evitar la verificación, los límites de tasa, los bans o la atestación, y omite por diseño las constantes de la receta de `token`, el material de claves, las claves públicas del servidor, los alias del keystore y las credenciales. Las comprobaciones propias de 2.27.2.2 cubren la tabla de endpoints, el paquete de claves, 46 strings de razones, las claves de respuesta por parser del bridge, los strings de push, los volcados nativos, la presencia en Business y los doc_ids de mex; todo lo demás lleva su etiqueta de versión anterior.

Distinciones clave:

| No confundir | Con | Diferencia |
|----------------|------|------------|
| Este reporte (HTTPS `/v2/*`) | vinculación de compañeros | los dispositivos compañeros se conectan a chatd con un JID null y datos de vinculación; sin OTP |
| Registro `/v2/*` | operaciones de cuenta `w:mex` | transporte e ids distintos; el conjunto mex es gestión de cuenta alrededor del registro |
| `login` / `lid` en las respuestas | campos `ent_*` | `login` es el JID del número de teléfono; `ent_access_token` / `ent_canonical_fbid` pertenecen al usuario canónico de Meta |
| `security_code` (PIN del registration lock) | `code` (OTP) | ambos se envían a `/v2/register`; el PIN es la segunda ronda |
| parámetro de petición `token` | `gpia` | `token` es una prueba del build; `gpia` es un token de Play Integrity condicionado por la AB `0xea9` |
| `H` + `Authorization` | `token` | firma de petición y cadena respaldadas por hardware vs HMAC por build |
| Confirmación de dispositivo de account-defence | recuperación de cuenta (`WWWTriggerAcountRecovery`) | la primera traslada un número a un teléfono nuevo, la segunda recrea las credenciales canónicas de Meta |
| `authkey` | `e_ident` | `authkey` es la clave estática Noise de chatd, `e_ident` la clave de identidad de Signal |
| Strings solo nativos `/v2/captcha_verify`, `/3p/interop_*` | la tabla Java de 16 rutas | presentes solo en la tabla de strings nativa cifrada; alcanzabilidad desconocida |
