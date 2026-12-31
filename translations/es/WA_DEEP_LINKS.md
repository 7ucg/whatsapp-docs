<!-- src-sha1: 7023a7327efd695a633b68b1d02c2148b6e93442 -->
# WhatsApp Deep Links and Intents — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Esquemas de URL y hosts gestionados por WhatsApp Android (consumer y Business), la estructura de alias / parser / dispatcher de `DeepLinkActivity`, las familias de rutas que hay detrás, el filtrado por reject-reason, los enlaces de bug-bash y de AB-override, y las acciones de intent y extras de los componentes exportados (puentes con apps de Meta, providers, receivers, componentes habilitados en runtime, hooks de prueba)

---

## 1. Resumen

WhatsApp Android canaliza casi todos los enlaces externos a través de una única activity no exportada, `com.whatsapp.deeplink.ui.DeepLinkActivity`, accesible solo mediante entradas `activity-alias` exportadas. El alias `com.whatsapp.TextAndDirectChatDeepLink` lleva los hosts web (`wa.me`, `api.whatsapp.com`, rutas de `whatsapp.com`) y los esquemas personalizados `whatsapp`, `whatsapp-consumer`, `whatsapp-smb`, `whatsapp-sheet`. Un parser (`X/Hsh` en 2.27.2.2) convierte la URI en un código de ruta entero o en un reject reason; un dispatcher (`X/JRS`) construye el `Intent` de destino; un packed-switch heredado de 276 códigos en `DeepLinkActivity` ejecuta el handler, probando antes un resolver "DFA" más nuevo.

Cifras clave (2.27.2.2, `found` por parseo del manifest, ambas apps):

| Dato | Consumer | Business |
|------|----------|----------|
| Intent filters con datos | 44 (149 filters en total, research archive) | 43 |
| Hosts `whatsapp://` | 56 distintos (research archive contó 57) | 54 |
| Hosts `whatsapp-consumer://` | 58 | - |
| Hosts `whatsapp-smb://` | 1 (`r`) | 61 |
| Hosts `whatsapp-sheet://` | 1 (`bizsearch`) | 1 (`bizsearch`) |
| Acción de redirect | `com.whatsapp.DEEP_LINK_REDIRECT` | `com.whatsapp.w4b.DEEP_LINK_REDIRECT` |
| `android:debuggable` | `false` | `false` |
| Componentes exportados del manifest | 103 (32 aliases, 23 activities, 18 services, 18 receivers, 12 providers) | no contados |

Los tiers de evidencia siguen el contrato del research archive: `found` = literal en el manifest o smali de 2.27.2.2, `inferred` = lectura del control flow o coincidencia de nombres entre builds, `unknown` = no determinado. Nada de esto es `tested`; ningún enlace se resolvió en un dispositivo. Los ids de clase ofuscados rotan en cada build y se etiquetan con la versión en la que se leyeron. El catálogo ruta por ruta (sección 5) proviene de un escaneo de 2.26.35.2 y no se volvió a ejecutar.

Informes relacionados: el comportamiento de los enlaces previos al registro (`whatsapp://s/signup`, enlaces de OTP por email, `/dl?wsu=`, el pre-registration gate) está en `WA_ACCOUNT_LESS_SURFACE.md` sección 4; los activadores dev/beta y el resumen de bug-bash están en `WA_DEV_BETA_FEATURES.md` sección 2.3; los enlaces de invitación a grupos, de llamada y de eventos están en `WA_GROUPS_AND_COMMUNITIES.md` y `WA_CALL_LINKS.md`. Este informe cubre en un solo lugar la estructura de dispatch, las tablas de host/esquema y la superficie de componentes exportados, y no repite esos recorridos.

---

## 2. Puntos de entrada del manifest

### 2.1 Componentes que gestionan enlaces (2.27.2.2, consumer)

| Componente | Tipo / destino | Filters (autoVerify marcado) | Tier |
|-----------|---------------|-----------------------------|------|
| `TextAndDirectChatDeepLink` | alias exportado -> `DeepLinkActivity` | ver 2.2 | found |
| `OrgInviteLinkDeepLink` | alias exportado -> `DeepLinkActivity` | `https://www.whatsapp.com/org/` (autoVerify), `whatsapp://org` | found |
| `VerifyOtpDeepLink` | alias exportado -> `DeepLinkActivity` | `http(s)://b.whatsapp.com`, `http(s)://v.whatsapp.com` (autoVerify) | found |
| `FoaDeeplinkActivityAliasUniversalLink`, `FoaDeeplinkActivityAliasAppScheme` | alias -> `DeepLinkActivity` | sin filter en este manifest | found |
| `WhatsAppVpcEntryActivity` | exportada, `noHistory` | `http(s)://familycenter.meta.com/approval/confirm_info_proto/` (autoVerify); meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` | found |
| `TpalOAuthRedirectActivity` | exportada, `noHistory` | `http(s)://www.whatsapp.com/oauth_account_linking/login_redirect`, `whatsapp://third_party_oauth`; la ruta `/oauth_account_linking_mobile/login_redirect` está en el alias principal | found |
| `HomeActivity` | exportada | `whatsapp://chat`, `whatsapp://call`, `http(s)://call.whatsapp.com` (autoVerify), NFC `NDEF_DISCOVERED` `application/com.whatsapp.chat` y `.join` | found |
| `AcceptInviteLinkActivityDeepLink` | alias -> `HomeActivity` | `http(s)://chat.whatsapp.com` (autoVerify) | found |
| `EventDeepLink` | alias -> `HomeActivity` | `http(s)://event.whatsapp.com` (autoVerify), `whatsapp://event` | found |
| `com.whatsapp.cuif.ConsentActivity` | exportada | `whatsapp://consent` (atributo autoVerify puesto sobre un esquema personalizado; sin efecto, inferred) | found |
| `Conversation` | exportada | `sms:` / `smsto:` VIEW y SENDTO; también la acción `com.whatsapp.Conversation` | found |
| `accountsync.ProfileActivity`, `CallContactLandingActivity` | exportadas | `content://com.android.contacts` MIME `vnd.android.cursor.item/vnd.com.whatsapp.profile`, `.voip.call`, `.video.call`; `CallContactLandingActivity` requiere `android.permission.CALL_PHONE` | found |
| `IdentityVerificationActivity` | exportada, permiso `com.whatsapp.permission.IDENTITY_VERIFICATION` | NFC `application/com.whatsapp.identity.ui` | found |
| `IndiaUpiPayIntentReceiverActivity` | exportada pero `enabled=false` | `upi://pay`, `upi://mandate` | found |

`DeepLinkActivity` no tiene filters propios; Android Auto, widgets y share targets se cubren en 7.4 y 8.1.

### 2.2 Filters de `TextAndDirectChatDeepLink`

| Grupo de filters | Esquema / host | Rutas | Acciones | Tier |
|--------------|---------------|-------|---------|------|
| Enlaces de chat web | `http(s)://wa.me`, `api.whatsapp.com` (autoVerify) | `/` más 71 entradas `pathPattern` (`/.`, `/..`, `/...` ...), así que cualquier ruta corta coincide | VIEW | found |
| Rutas de whatsapp.com | `https://whatsapp.com`, `www.whatsapp.com` (autoVerify) | `/aimediainput`, `/aivoice`, `/channel`, `/channel_status`, `/updates`; `/download`, `/download/`; `/privacy/disclosure`; `/dl` (http y https); `/oauth_account_linking_mobile/login_redirect` | VIEW | found |
| Vinculación de anuncios in-house | `http(s)://www.whatsapp.com` (autoVerify) | `/wamo/status/link-facebook-in-house-ad`, `/wamo/status/link-instagram-in-house-ad` | VIEW | found |
| Grupo principal de esquemas personalizados | `whatsapp`, `whatsapp-sheet`, `whatsapp-smb` | 43 hosts en este único filter (`archive_settings`, `bizsearch`, `calendar-auth`, `call-phone-number`, `calling`, `calluser`, ...) | VIEW + redirect | found |
| Filters de host único | `whatsapp` | `caravan` (solo VIEW), `chat-theme` (solo VIEW), `bugbash` (solo VIEW), `subscriptions`, `vpc`, `hatch` + `hatch-start-onboarding`, `profile` con ruta `/username` (los cuatro últimos con la acción redirect) | ver a la izquierda | found |
| Grupo business de consumer | `whatsapp-consumer` | 58 hosts, ver 3.2 | VIEW + redirect | found |

El filter de `wa.me` / `api.whatsapp.com` tiene `autoVerify="true"` y cubre solo hosts https. Todos los filters de esquemas personalizados carecen de `autoVerify`, así que cualquier app puede reclamar URIs `whatsapp://` cuando el usuario la elige; por tanto la resolución no es exclusiva (inferred por la semántica de Android, no tested).

---

## 3. Esquemas y hosts

### 3.1 `whatsapp://` (consumer, 56 hosts, found)

| Grupo | Hosts |
|-------|-------|
| Chat / llamada / mensajería | `chat`, `call`, `calling`, `calluser`, `call-phone-number`, `send`, `message`, `ph`, `directory`, `media-picker`, `status`, `updates`, `channel`, `channel_status`, `event` |
| Ajustes / cuenta | `settings`, `privacy`, `archive_settings`, `disappearing_messages`, `favorites`, `new-list`, `set-about`, `profile` (ruta `/username`), `tos`, `help`, `support`, `family`, `guia` |
| Vinculación / auth | `code-linking`, `third_party_oauth`, `qr`, `r`, `s`, `consent`, `vpc`, `man-link`, `calendar-auth` |
| Comercio / pagos | `catalog`, `category`, `collection`, `product`, `pay`, `upi`, `meta_verified`, `subscriptions`, `stickerpack` |
| Funciones / staged | `smartglasses`, `caravan`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `chat-theme`, `org`, `wamo`, `suspicious-link`, `bugbash` |

### 3.2 `whatsapp-consumer://` (consumer, 58 hosts) y `whatsapp-smb://` (Business, 61 hosts)

Ambas listas son el mismo conjunto orientado a negocio; WhatsApp consumer lo usa para pasar enlaces de negocio a la app Business (inferred a partir de los nombres de host y la acción redirect; no se encontró ningún emisor de la acción). Conjunto consumer (found): `ad-details`, `advertise`, `automatic-events`, `billing-hub`, `biz-add-product`, `biz-ai-hub`, `biz-broadcast-home`, `biz-catalog-settings`, `biz-edit-catalog`, `biz-edit-description`, `biz-edit-profile`, `biz-hours`, `biz-link-facebook`, `biz-link-instagram`, `biz-linked-accounts`, `biz-location`, `biz-price-tier`, `biz-profile-completeness`, `biz-username`, `biz-website`, `biztab`, `biztools`, `business-broadcast`, `calendar-auth`, `call-phone-number`, `calluser`, `channel`, `clabe`, `code-linking`, `ctwa-messaging-guide`, `daily-ads-summary`, `event-link`, `fpm`, `hatch`, `hatch-link`, `hatch-start-onboarding`, `help`, `incognito`, `lists`, `man-link`, `manage-ads`, `marketingmessages`, `meta_verified`, `override-abprops`, `pay`, `ph`, `pix`, `premium`, `scale-good-campaign`, `send`, `settings`, `smartglasses`, `subscriptions`, `support`, `upi`, `upi-qr-code`, `upr-payments-home`, `username`.

Los hosts `whatsapp-smb://` de Business son la misma lista más `customer-manager`, `sso` y `r` (found, 61). Entrada exclusiva de Business: `https://b.whatsapp.com/sso/callback` gestionada por `WebLoginResultHandlerActivity` (research archive, no releída).

### 3.3 Otros esquemas y hosts web

| URI | Componente | Notas | Tier |
|-----|-----------|-------|------|
| `https://wa.me/<phone>`, `/send?phone=&text=`, `/message/<token>`, `/ais/<id>`, `/qr/<token>`, `/stickerpack/<id>` | alias vía parser | familias de rutas en la sección 5 (2.26.35.2) | found (35.2) |
| `https://whatsapp.com/dl?wsu=<6 digits>` | código de parser 193 | traspaso de sign-up web | found; ver `WA_ACCOUNT_LESS_SURFACE.md` |
| `whatsapp-sheet://bizsearch` | alias principal | único host que queda en este esquema (la entrada 35.2 `whatsapp-sheet://smartglasses` ya no está desde 2.26.49.6) | found |
| `whatsapp-plus` | solo smali del parser | dos apariciones en `X/Hsh`; sin filter en el manifest | found (string), inferred (significado desconocido) |
| `wajest://` | ninguno | solo strings de builder, sin esquema en ningún manifest, ver 8.4 | found |

---

## 4. Estructura de dispatch

### 4.1 Pipeline

| Etapa | id 2.27.2.2 | id 2.26.49.6 | id 2.26.35.2 | Rol |
|-------|-------------|--------------|--------------|------|
| Entrada por alias | `TextAndDirectChatDeepLink` | igual | igual | exportado, nombre estable |
| Parser (`DeepLinkHelper/parseUri/...`) | `X/Hsh` (smali_classes10, ~13k líneas; Business `X/Eic`) | `X/Jug` | `X/1mM` | URI a código de ruta o reject reason |
| Tabla de rutas / constructor de Intent | `X/JRS` (~27k líneas, `A04`/`A05`/`A06` devuelven `Intent`, 80 constantes `http://wa.me/`) | `X/Ll5` (81 constantes) | `X/FC7.A05` (154 refs directas a URL) | código a `Intent` de destino |
| Switch de handlers | packed-switch de `DeepLinkActivity`, 276 entradas (códigos 1..276) | - | - | handlers por código |
| Resolver más nuevo | "DFA" (`handleByGlobalUriResolver`) probado antes del switch heredado | - | - | flag code `unknown` |
| Consulta de verificación | `WaVerifyDeepLinkQuery` (`xwa_verify_deep_link`) | - | - | envía plataforma `ANDROID`, `release_channel` `BETA` |

Todos los ids son `found` por build; ninguno está vigente fuera de su propia versión. Strings de log escritos por el parser y la activity (estables entre builds): `DeepLinkHelper/parseUri/web signup uri`, `.../ig invite uri`, `.../user invite uri`, `.../server invite uri`, `.../unban uri`, `DeepLinkActivity/onCreate deepLinkType=`, `DEBUG/ DeepLinkActivity DFA enabled - attempting DFA resolution`, `DEBUG/ DeepLinkActivity Continuing to legacy deeplink handling`. Estas líneas `DEBUG/` son logging normal de release, no una UI de debug (found).

### 4.2 Códigos de ruta vistos en el código (2.27.2.2, found)

| Código | Ruta | Gate / nota |
|------|-------|-------------|
| 30 | `whatsapp://support` | requiere conectividad |
| 62 | `whatsapp://help/<segment>` | la rama offline registra `DeepLinkActivity/help/no-connectivity` |
| 77 | `whatsapp://code-linking` | AB 4560, nonce, ver 4.4 |
| 154 (0x9a) | host `override-abprops` | cae en la rama default (rechazado), ver 6.2 |
| 193 | `https://[www.]whatsapp.com/dl?wsu=<6 digits>` | solo regex |
| 216 | `whatsapp://s/signup` | AB 25005 o 25801 |
| 234 (0xea) | segmento de ruta `bugbash` | cuenta en el dispositivo y AB 1777, ver 6.1 |
| 250 (0xfa) | `whatsapp-consumer://incognito` | `IncognitoChatSettingsActivity`, gate `unknown` |
| 257 (0x101), 266 (0x10a) | familia `hatch` | fuera de la tabla de 276 entradas; en la práctica gestionado fuera de ella (path DFA) |
| 277 (0x115) | `whatsapp://caravan` | gate `unknown` |
| 279 (0x117) | `whatsapp://vpc` | gate `unknown` |

Los códigos 0x101/0x10a/0x115/0x117 quedan fuera del packed-switch 1..276; dónde se gestionan realmente es `unknown` (research archive: path DFA u otro dispatcher). Unos 111 códigos del switch apuntan a la rama default (`pswitch_0` -> `goto_4`), es decir, sin handler en el switch heredado (found, recuento del research archive).

### 4.3 Tabla de reject-reason

`DeepLinkActivity.A0Y(Integer)` asigna 81 enteros a etiquetas de analytics. Muchas son nombres de kill-switch de funciones, así que la tabla es lo más parecido a una lista de gates (found). Entradas seleccionadas:

| Int | Etiqueta | Int | Etiqueta |
|-----|-------|-----|-------|
| 1 | `not_supported_on_companion` | 2 | `empty_scheme` |
| 4 | `no_match` | 6 | `edit_profile_photo_disabled` |
| 8 | `community_creation_disabled` | 12 | `chat_theme_gate_disabled` |
| 35 | `event_link_disabled` | 37 | `hatch_disabled` |
| 38 | `abprop_override_not_allowed` | 50 | `meta_verified_not_enabled` |
| 51 | `premium_handling_disabled` | 52 | `premium_not_enabled` |
| 53 | `marketing_message_not_enabled` | 56 | `payment_disabled` |
| 61 | `smb_upi_qr_disabled` | 62 | `smb_br_pix_disabled` |
| 63 | `smb_mx_clabe_disabled` | 65 | `smb_biz_tab_data_sharing_disabled` |
| 70 | `settings_feature_disabled` | 72 | `settings_account_email_disabled` |
| 75 | `settings_verify_email_disabled` | 78 | `settings_coex_https_disabled` |

Otros strings de reject (found): `not_allowed_before_registration`, `caller_not_allowed`, `companion_mode`, `account_mismatch`, `accounts_paused`, `no_accounts_linked`, `invalid_deeplink_params`, `smart_glasses_no_match`, `chat_theme_invalid`, `chat_theme_preset_unavailable`. La ruta de reject envía `release_channel "BETA"` a la consulta de verificación en el build distribuido (found; uso en servidor `unknown`).

### 4.4 Tipos de enlace con gate (found salvo que se indique)

| Enlace | Gate | Detalle |
|------|------|--------|
| `whatsapp://code-linking` (y `whatsapp-consumer://`) | AB 4560 (0x11d0, nombre de catálogo `ENABLE_CODE_LINKING_DEEP_LINK`, nombre `inferred` desde 2.26.35.8, default `false`) | log `DeepLinkActivity/maybeStartCodeLinkingFlow ENABLE_CODE_LINKING_DEEP_LINK_CODE not enabled`; prefs de nonce `adl_deep_link_nonce`, `adl_deep_link_nonce_gen_timestamp`; ventana 300000 (unidad inferred ms); el nonce lo crea solo `/altLinkingPrefillRequest` de consumer |
| `whatsapp://hatch`, `hatch-link`, `hatch-start-onboarding` | reject reason 37 `hatch_disabled` | onboarding de agentes de IA; handler fuera de la tabla de 276 |
| `whatsapp://chat-theme` | reasons 12 / `chat_theme_invalid` / `chat_theme_preset_unavailable` | enlace de preset de tema de chat |
| `https://whatsapp.com/aimediainput`, `/aivoice`, `/aimediagallery` | log `handleAi*Link: entry point disabled` | puntos de entrada de Meta AI; ver `WA_META_AI.md` |
| Enlace de chat-transfer con `otpCode` | log `DEEP_LINK_CHAT_TRANSFER: refusing account-transfer deep link; in-app QR scan required` | se rechaza la transferencia de cuenta solo por enlace |
| `whatsapp://upi/pay`, `upi://pay`, `upi://mandate` | componente `enabled=false`, habilitado en runtime (ver 8.1) | UPI de India |
| `whatsapp://smartglasses`, `whatsapp-consumer://smartglasses` | reason `smart_glasses_no_match` | bottom-sheet de conexión |
| `whatsapp://caravan` | ruta 0x115, gate `unknown` | solo consumer; `EsimDownloadReceiver` no exportado |
| `whatsapp://vpc`, `familycenter.meta.com/approval/confirm_info_proto/` | ruta 0x117, gate `unknown` | verificación parental / family-center (según el nombre, inferred) |
| `whatsapp://consent` | `unknown` | `ConsentActivity` exportada |
| `whatsapp://org`, `https://www.whatsapp.com/org/` | `unknown` | invitación de org; ver `WA_ORG_ACCOUNTS.md` |
| `whatsapp://wamo`, `/wamo/status/link-*-in-house-ad` | `unknown` | vinculación de anuncios in-house |
| `whatsapp://s`, `whatsapp://r`, `set-about`, `suspicious-link`, `calendar-auth` | `unknown` | `s` y `r` son los hosts de sign-up y de OTP por email en `WA_ACCOUNT_LESS_SURFACE.md` |

Comportamiento previo al registro: cada handler comprueba por sí mismo el estado de registro; `not_allowed_before_registration` es el reject habitual (ver `WA_ACCOUNT_LESS_SURFACE.md` sección 4.3).

---

## 5. Familias de rutas (catálogo 2.26.35.2)

Fuente: un escaneo de URLs de `WhatsApp_2.26.35.2.apks` (12 archivos dex, 190 registros de URL: 174 directos, 8 filters de manifest, 5 rutas de parser, 3 literales de recursos). Los recuentos **no** se volvieron a ejecutar en 2.27.2.2; el conjunto de rutas es un límite inferior para el build actual, y una ruta presente aquí puede haberse movido, haber cambiado de gate o haberse eliminado. En 2.26.35.2 los 154 strings `http(s)://wa.me/...` estaban en `X/FC7.A05`; se esperan las mismas rutas ahora en `X/JRS` (inferred a partir de las 80 constantes `http://wa.me/` que contiene, sin diff). La lista completa por ruta está en el research archive `Etc/deep-links/info.md`.

| Familia (rutas bajo `https://wa.me/` y `api.whatsapp.com/`) | Ejemplos | Propósito (lectura estática de nombres) |
|---------------------------------------------------------------|----------|-------------------------------|
| Entrada de chat | `<phone>`, `send?phone=&text=`, `message_yourself`, `create/group`, `message/<token>` | chat directo, autochat, creación de grupo, enlace corto de negocio |
| Ajustes | `settings/account/{2fa,account_switcher,delete,email,passkeys,password,request_info}`, `settings/chats/{backup,history}`, `settings/chats?page=`, `settings/chat-themes`, `settings/interop`, `settings/storage-management`, `settings/home-screen-notifications`, `settings/recommended-channels-notifications` | abren una pantalla de ajustes; `?source=` y `?page=` se reenvían |
| Privacidad | `privacy/{calls,checkup,groups,profile}`, `privacy-settings`, `status-privacy`, `disappearing_messages`, `archive_settings` | pantallas de privacidad |
| Permisos | `contacts/permission`, `gallery/permission`, `notifications/permission`, `turn-off-do-not-disturb` | prompts de permisos |
| Perfil | `profile/edit-profile-photo`, `profile/edit-profile-photo-qp`, `profile/username`, `profile/username/key`, `edit-profile-picture`, `profile-photo-sync`, `linked-profiles` | edición de perfil y de username |
| Herramientas de negocio | `advertise`, `advertise/{draft-ad,profile,status}`, `manage-ads`, `manage-ads/edit-ad/{boost_id}`, `biz-*` (add-product, hours, location, website, price-tier, ...), `biztab/{catalog,manage-data-sharing,quick-replies}`, `biztools/accounts`, `business-broadcast`, `new-list` | pantallas de gestión de la app Business |
| Meta AI | `aimediainput`, `aimediagallery`, `aivoice` (también `?s=26` desde el widget), `ais/<id>` | entrada de input de IA y de conversación con IA |
| Calling awareness | `calling/awareness/{calls-tab,group-call}` | avisos de funciones |
| Tutoriales de Chat PSA | `chatpsa/try-it/{message-edit,poll-creation,ptt-send}` | demos de funciones dentro del chat |
| Comunidad / estado / varios | `community/create`, `status/gallery`, `favorites`, `fpm`, `invite/invite-a-friend`, `subscriptions`, `bill_payments`, `pay/remittance`, `stickerpack/%s`, `qr/<token>`, `suspicious-link?phishing-chars=`, `foa_native_playground`, `dl` | variado |
| Smart glasses | `whatsapp[-consumer|-sheet|-smb]://smartglasses/connect-bottomsheet`, `https://wa.me/smartglasses/connect-bottomsheet` | sheet de conexión; `parser route candidate`, confianza media |

`foa_native_playground` es, por el nombre, una superficie de pruebas de la family-of-apps de Meta (inferred); si la ruta es alcanzable en release es `unknown`. Dos resultados de 2.26.35.2 quedan solo como hechos del manifest: no se encontró en el DEX ninguna URL exacta de `wa.me`/`api.whatsapp.com` que contenga `smartglasses`; las entradas de filter `smartglasses` son solo de esquema personalizado.

Referencias directas a URL por llamador en 2.26.35.2 (las tres primeras, found): `X/FC7.A05` 154, `X/Em5.<init>` 20, `X/F3o.A02` 4. Otros llamadores son referencias únicas desde `MetaAiAppWidgetProvider.onReceive`, `ShareCatalogLinkActivity`, `ShareProductLinkActivity`, `StickerStorePackPreviewActivity`, `IndiaBillPaymentsBillSummaryActivity` y la coroutine de remesas de pagos.

---

## 6. Activadores ocultos y enlaces internos

### 6.1 Enlace `bugbash` (found, ambas apps)

Propósito: pone un dispositivo en una sesión de bug-bash para una función: opcionalmente aplica una variante nombrada de AB-prop, registra la sesión y vincula los bug reports posteriores dentro de la app a un feature id. Función de tester interno de Meta.

| Elemento | Detalle |
|------|--------|
| Manifest | filter VIEW `whatsapp://bugbash` (consumer y Business) |
| Gate del parser (`X/Hsh` consumer, `X/Eic` Business) | el segmento de ruta `bugbash` requiere una cuenta en el dispositivo (`hasMe`) Y la AB prop 1777 (0x6f1); produce el código 0xea |
| Nombre de AB 1777 | nombre de catálogo `IS_META_EMPLOYEE_OR_INTERNAL_TESTER`, booleano, default `false` (`inferred` para 2.27.2.2: mismo código, catálogo 2.26.35.8); la misma prop controla la vista dev de `InAppBugReportingActivity` |
| Handler | descarta el enlace cuando el esquema es `whatsapp`; si no, necesita exactamente un segmento de ruta `bugbash` |
| Parámetros de query | `feature_id`, `feature_name` (ambos obligatorios, no vacíos), `variants`, `min_versions`, `category` |
| `variants` | array JSON de `{label, abprops:[{abprop_key, abprop_value}]}` -> `BugBashVariant` |
| `min_versions` | array JSON de `{platform, build_type, min_version}`; solo las entradas con plataforma `android` y build type `beta` se comparan con el `2.27.2.2` en ejecución |
| Almacenamiento de sesión | claves SharedPreferences de `X/JLQ`: `session` (JSON), `active`, `selected_variant_index`, `variant_applied`; runnable tag `bugbash_variant_override` |
| URL interna de Meta | `https://www.internalfb.com/whatsapp-bug-bash-portal/feature/<id>` (helper de diálogo `X/JMp`) |
| UI | diálogos "Start bug bash" / "Leave session"; el texto de versión demasiado baja pide el último build beta, alpha o debug |

Forma alcanzable: el filter de manifest `whatsapp://bugbash` está en la práctica muerto, porque la rama del esquema `whatsapp` devuelve el reason 4 `no_match` y el handler descarta el esquema `whatsapp` (found, 4.3). La forma alcanzable es un enlace web de un segmento en `wa.me` o `api.whatsapp.com`, ya que las 71 entradas `pathPattern` coinciden con cualquier ruta corta (inferred; no resuelto en un dispositivo). Dónde consume el lector de AB-props el mapa de variantes de `JLQ` es `unknown`; entre los usuarios de `JLQ` están `X/H8t`, `X/58f`, `X/Jzv`, `X/Hru`, `X/JyW`. Estado por defecto en una cuenta normal: desactivado por la prop de tester interno (`inferred`); override del servidor `unknown`.

### 6.2 Enlace `override-abprops` (found; efecto `inferred` deshabilitado)

| Elemento | Detalle |
|------|--------|
| Manifest | `whatsapp-consumer://override-abprops` (consumer), `whatsapp-smb://override-abprops` (Business); VIEW + acción redirect; no bajo `whatsapp://` |
| Parser | `X/Hsh` asigna el host al reject reason 38 `abprop_override_not_allowed`, código 0x9a (154) |
| Dispatch | el código 154 cae en la rama default del switch de 276 entradas, igual que unos 111 códigos más |
| Handler | no se encontró ninguno que lea una query `abprop` o `value` para esta ruta |
| Lectura | el tipo de enlace AB-override existe como stub de reject; el filter del manifest es un resto (`inferred`) |

### 6.3 Otros enlaces de orientación interna

| Enlace | Observación | Tier |
|------|-------------|------|
| `whatsapp://caravan` | ruta 0x115, solo consumer, eSIM/caravan (según el nombre) | found; significado inferred |
| `whatsapp-consumer://incognito` | ajustes de chat incógnito de Meta AI (`IncognitoChatSettingsActivity`, no exportada) | found; gate `unknown` |
| `whatsapp://hatch*` | onboarding de Hatch (agentes de IA), reject `hatch_disabled` | found |
| `whatsapp://consent` | `com.whatsapp.cuif.ConsentActivity` | found; gate `unknown` |
| `whatsapp://s/signup` | AB 25005 o 25801, `handleInAppSignupDeepLink` | found |
| `whatsapp://third_party_oauth` | `TpalOAuthRedirectActivity` | found |

El estado de los enlaces staged por función (off / con gate) se tabula en `WA_DEV_BETA_FEATURES.md` sección 2.3.

---

## 7. Componentes exportados distintos de enlaces

`exp` = `android:exported="true"`. "Sin permiso" significa que no hay ninguno declarado en el manifest; las comprobaciones de llamador a nivel de código se nombran donde se encontraron. Recuentos: 32 aliases, 23 activities, 18 services, 18 receivers, 12 providers exportados en el manifest consumer (found).

### 7.1 Puentes con apps de Meta y comprobaciones de llamador

| Componente | Acciones / extras | Protección | Tier |
|-----------|------------------|------------|------|
| `instrumentation.product.ui.WhatsAppBugReportingBridgeActivity` | ninguna (inicio explícito) | exp, sin permiso; comprobación de llamador `X/JNg.A03(context, intent)`, log `Failed caller check` -> `setResult(0)`; si tiene éxito sube logs (`X/5NU`, "Uploading WhatsApp Logs...") | found |
| `instrumentation.product.ui.InstrumentationAuthActivity` + alias `instrumentation.ui.InstrumentationAuthActivity` | extras `companion_registration_only`, `consent_only`, `companion_ephemeral_identity`, `content_variant`, `display_llama4_disclaimer`, `enable_message_recall_indexing`, `device_display_name`, `device_id`, `device_type`, `device_product_line` | exp, sin permiso; comprobación de llamador; log `rejected retired Silent QR linking mode` | found; propósito (vinculación de smart-glasses / companion de Meta) inferred |
| `instrumentation.product.api.InstrumentationService` | acción `com.whatsapp.instrumentation.REQUEST` | exp, sin permiso; el provider `InstrumentationProvider` no está exportado (grantUri) | found |
| `companiondevice.orbit.OrbitCompanionLinkActivity` | extras `qr_data`, `return_result_only`, `companion_platform_display` | exp, sin permiso; comprobación `getCallingPackage()` ("untrusted caller"); AB 38033 (0x9491), nombre tomado del log `enable_orbit_companion_link is off, linking nothing` | found (nombre en el log); código ausente del catálogo 2.26.35.8 |

Clase de allowlist de llamadores `X/JNg` (2.27.2.2): incorpora la cadena pública de CA de firma de código de Android de Meta y una allowlist de paquetes que incluye `com.facebook.stella_debug`. Las entradas `<meta-data>` del manifest usan el modelo `fbpermission` (`com.facebook.katana.fbpermission.SSO_ACCESS`, `LITE_PROVIDER_ACCESS`, `com.facebook.services.fbpermission.FEO2*`, `com.facebook.wearable.companion.fbpermission.APP_LINKS`, `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE`) (found). El bloque `<queries>` lista `com.facebook.stella_debug` y `com.meta.testing` (companions de prueba de Meta; propósito inferred).

### 7.2 Providers sin permiso en el manifest (comprobaciones a nivel de código)

| Provider | Authority / string de permiso | Notas |
|----------|-------------------------------|-------|
| `OrbitMessagesProvider` | `com.whatsapp.orbitmessages`, `com.whatsapp.fbpermission.ORBIT_MESSAGES_ACCESS` | AES-GCM / HMAC, contratos de paginación |
| `OrbitSsoProvider` | `com.whatsapp.orbit.v2.sso`, `...fbpermission.ORBIT_SSO` | `get_accounts`, `get_nonce`, emisión de tokens de auth; rechaza cuentas companion y no activas |
| `FamilyAppsUserValuesProvider`, `FamilyAppsCredentialsProvider` | `...ACCESS_LIBRARY_PROVIDER_ACCESS` | family-of-apps; rutas URI no enumeradas |
| `QuickSendsContactsProvider` | `com.whatsapp.qs.contacts`, `...fbpermission.WFL_OPERATIONS` | devuelve `FEATURE_DISABLED` cuando está apagado |
| `PixelBestiesApiContentProvider` | permiso de manifest `com.google.permission.besties.API` | integración con Google Pixel |
| `ExportMigrationContentProvider` | permiso de manifest `com.apple.movetoios.ACCESS` | transferencia de iOS a Android |
| `MigrationContentProvider`, `DirectMigrationContentProvider` | permiso de lectura `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | migración |
| `StickerCommandProvider`, `WhitelistPackQueryContentProvider`, `StickerPackSubmissionProvider` | ninguno | API de stickers de terceros; ver `WA_STICKERS.md` |

Todo found (research archive, 2.27.2.2). Son interfaces entre apps, no funciones de debug.

### 7.3 Services y receivers

| Componente | Acción | Notas | Tier |
|-----------|--------|-------|------|
| `WaAccountsCenterService` | `com.whatsapp.wfl.OPERATION` | Business: `SmbLinkingService`, `com.whatsapp.w4b.wfl.OPERATION` | found |
| `TetheredService`, `BackupNowService`, `BackupStateService`, `WearOsListenerService`, shim de binding de Garmin | - | llamadores desconocidos más allá de los nombres | found |
| `OtpRequestedReceiver` | `com.whatsapp.otp.OTP_REQUESTED` | handshake de autorrelleno de OTP; comprueba "OTP intent has no caller info"; PendingIntent `com.whatsapp.otp.OTP_HANDSHAKE_CONFIRMATION` | found |
| `OtpIdentityHashRequestedReceiver` | `com.whatsapp.otp.ID_HASH_REQUESTED` | misma familia de handshake | found |
| `WAFbnsPreloadReceiver` | `com.facebook.rti.fbns.intent.RECEIVE` | canal push | found |
| `PhoneIdRequestReceiver` | `com.facebook.GET_PHONE_ID` | petición de phone-id de la family | found |
| `AccountTransferReceiver` | `com.google.android.gms.auth.START_ACCOUNT_EXPORT` | transferencia de cuenta de Google | found |
| `BootReceiver`, `AppUpdatedReceiver`, `WidgetProvider`, `ExternalMediaStateReceiver` | - | ciclo de vida | found |
| `androidx.profileinstaller.ProfileInstallReceiver` | `INSTALL_PROFILE`, `SKIP_FILE`, `SAVE_PROFILE`, `BENCHMARK_OPERATION` | protegido por `android.permission.DUMP` | found |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | `androidx.work.diagnostics.REQUEST_DIAGNOSTICS` | protegido por `android.permission.DUMP` | found |

Los receivers de notificaciones no exportados (por ejemplo `DeclineIntentReceiver` con `com.whatsapp.calling.hangup_call`, `reject_call`; `AlarmBroadcastReceiver` con `com.whatsapp.action.DAILY_CRON`) no llevan ninguna acción de debug (found). Las llamadas dinámicas a `registerReceiver` no se enumeraron.

### 7.4 Hooks de compartir, stickers, voz y sistema

| Componente | Acción | Notas |
|-----------|--------|-------|
| `stickers.command.send.SendStickerCommandActivity` | `SEND_STICKER`, `image/webp` | exp |
| `voicemessaging.productinfra.VoiceMessagingActivity` | `SEND_MESSAGE_TO_CONTACTS`, `audio/wav`, `text/plain` | exp |
| alias `SetAsProfilePhoto` -> `ProfileInfoActivity` | `ATTACH_DATA`, `image/*` | exp |
| `contact.ui.picker.ExternalShareAlias` | `SEND`, `SEND_MULTIPLE`, `*/*` | exp |
| `metaai.engagementboost.AskMetaAiTextAction` | `PROCESS_TEXT`, `text/plain` | alias deshabilitado en el manifest, habilitado en runtime (8.1) |
| `Conversation` | `com.whatsapp.Conversation`, `SENDTO` / `VIEW` sobre `sms`, `smsto` | exp |

Permisos personalizados declarados por ambas apps (todos de nivel signature, found): `com.whatsapp.permission.BROADCAST`, `MAPS_RECEIVE`, `IDENTITY_VERIFICATION`, `REGISTRATION`, `MIGRATION_CONTENT_PROVIDER`, `com.whatsapp.sticker.READ`, `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.

---

## 8. Componentes habilitados en runtime y superficie de debug

### 8.1 Componentes distribuidos con `enabled="false"`, activados con `setComponentEnabledSetting`

| Componente | Habilitador (2.27.2.2) | Gate | Tier |
|-----------|--------------------|------|------|
| `car.androidauto.WhatsAppCarAppService`, `ValidatingWhatsAppCarAppService` (exp) | `X/Egl.Bnt()`, log `CarServiceEnabler/syncServiceState enabled= validateHosts=` | AB 26387 (0x6713, nombre de catálogo `ENABLE_ANDROID_AUTO_UI_UPGRADE`, default `false`, nombre inferred) más comprobación de instalación de Android Auto; el habilitador también está en Business | found |
| `metaai.engagementboost.AskMetaAiTextAction`, `AskMetaAiTileService` | `X/ORj.A02`, log `MetaAiEngagementBoostReconciler/setEnabled` | config 45252 (0xb0c4) / 45268 (0xb0d4); nombres `unknown` | found |
| `metaai.FbQpImageDraftCapability` (acción `com.whatsapp.metaai.action.IMAGE_DRAFT_V1`) | `X/Jeb.A00`, log `MetaAiQpDraftCapabilityReconciler/reconcile` | config 42608 (0xa670); nombre `unknown` | found |
| `MetaAiAppWidgetProvider`, `StatusOnlyWidgetProvider` | `X/HaM`, `X/HZx`, `HomeActivity` | `unknown` | found |
| `IndiaUpiPayIntentReceiverActivity` (+alias) | `X/JRy`, `X/IQF`, `X/IMN` | `unknown`; solo India | found |
| `migration.export.ui.ExportMigrationActivity` (acción `com.whatsapp.intent.action.migrate.ios.START`, permiso `com.apple.movetoios.ACCESS`) | `X/MMm`, `X/Oh9` | `unknown` | found |
| aliases de launcher `AppIcon01` .. `AppIcon14` | `X/0qa`..`X/0qe`, `X/13u`, `LauncherIconUpdateReceiver` | iconos alternativos; selección no trazada | found |

### 8.2 Activities de debug y dev declaradas en el manifest

| Componente | Exportada | Notas |
|-----------|----------|-------|
| `backup.debugscreen.BackupDebugActivity` | no | ítem "Backup Info" en `SettingsGoogleDrive` solo cuando AB 35525 (0x8ac5) está activa y no se ejecuta bajo Sapienz |
| `dogfood.DogfooderDiagnosticsActivity`, `DetailReportActivity` | no | clases lanzadoras `X/CZa`, `X/Cch`, `X/CAm`; gate `unknown` |
| `managedaccount.product.ManagedAccountDebugPinAuthActivity`, `DebugConnectionActivity` | no | llamadores `X/K3K`, `X/K1v`, `X/Hrn`; gate `unknown` |
| `inappbugreporting.InAppBugReportingActivity`, `BugReportingCategoriesActivity` | no | extras `extra_bug_reporting_category`, `extra_bug_reporting_endpoint`, `extra_bug_reporting_entrypoint_name`, `extra_prefill_title`, `extra_prefill_description`, `extra_screenshot_uri`, `extra_message_id`, `extra_chat_jid`, `extra_call_log_key`, `extra_is_calling_bug`, `extra_is_private_ai_bug`, `extra_custom_bloks_*`, `extra_redirected_from_rage_shake_toggle`; AB 1777 controla la vista dev; pref `seen_bug_reporting_education_with_rage_shake` |
| `waaibugreporting.WAAIBugReportingActivity` | no | extras `com.whatsapp.waaibugreporting.extra.FEATURE_NAME`, `...MESSAGE_KEY_IDS` |
| `OsmosisImporterActivity` | no | el extra int `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (default 3) elige la pantalla inicial del importador multiplataforma |
| `debug.core.library.DebugToolsActivity` | clase ausente | `setClassName` desde `HomeActivity` (id de menú `menuitem_debug_new` 0x7f0b2add, en `public.xml` pero en ningún `res/menu`), `X/4yO`, `X/TZ9` y cuatro clases de registro/consentimiento; la activity está eliminada (inferred: el menú de debug existe solo en builds internos); los nombres hermanos (`WamoStatusDebugActivity`, `WamoAfsDogfoodingHubActivity`, `BCallSubscriberActivity`, `IndiaUpiPspTestToolActivity`) también están ausentes |

Ningún componente exportado acepta un extra `debug` o `test` a nivel de manifest (found para los strings buscados). Los extras con nombre de debug localizados son el extra `OSMOSIS_DEBUG_INITIAL_SCREEN` de arriba, `sagaEmailDebugInfo`, `ContactUsActivity.debug_info`, `com.whatsapp.conversation.extra.FORCE_DARK_MODE` (5 usos, override de apariencia) y `com.whatsapp.action.FORCE_REPLACE` (re-registro de FCM en `RegistrationIntentService`).

### 8.3 Hooks de test-harness (found; requieren adb o root para fijarse)

| Propiedad | Lector | Efecto |
|----------|--------|--------|
| `fb.running_sapienz` = `true` | `X/00P.A0F()` (en caché vía `/system/bin/getprop`) | detector de Meta Sapienz; oculta "Backup Info" |
| `fb.running_e2e`, `persist.fb.running_e2e`, `fb.running_mobilelab`, `fb.running_e2e_locally` | `com.facebook.endtoend.EndToEnd.isRunningEndToEndTest()`, `X/08m`, `X/NnQ`, `X/1gE` | modo E2E; `AbstractAppShellDelegate.onCreate` registra `WAJestBuildGuard: fb.running_e2e is set, but this APK was not built debug/SMOKE. Jest E2E deep links will be ignored.` |
| `fb.e2e.webdriver_config`, `fb.testing.build_target`, `fb.maui_command_id`, `fb.test_sandcastle_alias(.count)`, `fb.test_name`, `fb.test_run_purpose`, `fb.test_execution_uuid`, `fb.test_diff_number` | `X/Rke`, `X/83o`, `X/Pkc`, `X/Ui4`, `X/WbU`, `X/Vya` | metadatos de CI de Meta para logging y config; el header `X-FB-E2E-Config` aparece en 3 clases |
| propiedad JVM `wa.e2e.isAgeCollectionE2ETest` = `true` | `X/NGX.A00` (log `RegistrationE2ETestUtils`) | ruta de prueba de recogida de edad en `X/OhH`, `X/Ofy`, `X/O52` |
| `wa.e2e.injectSyntheticPcm` (default true cuando es legible) | `JNIUtils.getE2eInjectSyntheticPcm()` | inyección de PCM sintético en VoIP; efecto nativo `unknown` |

Los mismos strings existen en el build Business (contados en smali).

### 8.4 Enlaces `wajest://` de Jest E2E (strings found; muertos en release, inferred)

Strings: `wajest://test?action=jest_auto_login` (`LogoutMessageActivity.onOptionsItemSelected` ítem 0x66, `RegisterPhone`), `wajest://test?action=jest_launch_bloks&appId=com.bloks.www.bloks.error.detail&params=` (`X/9em`), `JestE2E/screen: ` (`X/7S8`), `/isJestE2ETest: ` (`X/OhF`), `JestE2EDeepLinkActivity` (`X/NHu`), `JestE2ETestLeakDetectorImpl`, `ObjectCountJestE2EBridge`, `MobileConfigJestE2EPanelUtils`. No hay esquema `wajest` en ningún manifest, ninguna clase `JestE2EDeepLinkActivity` en smali, y el ítem de menú 0x66 nunca se añade en `onCreateOptionsMenu`. El mensaje del guard dice que los enlaces se ignoran salvo que el build sea debug o SMOKE, así que la automatización Jest está compilada fuera de este release (`inferred`).

### 8.5 Otros hechos del manifest

- `android:debuggable="false"` en ambos manifests, sin `testOnly`, `allowBackup="true"` (found).
- No se encontró ningún intent filter `SECRET_CODE` / `android_secret_code` ni gestión de dialer `*#*#`; `rg SECRET_CODE` solo da resultados en clases de UI de código secreto de ChatLock no relacionadas (found para los strings buscados, no para las libs nativas).

---

## 9. Enlaces cruzados

| Tema | Informe |
|-------|--------|
| Sign-up, OTP y enlaces con gate de registro, lista completa de exportados del manifest | `WA_ACCOUNT_LESS_SURFACE.md` |
| Activadores de enlaces staged y dev/beta con su estado por defecto | `WA_DEV_BETA_FEATURES.md` |
| Broadcast `br_verify_card_deeplink` de Phoenix (restringido por paquete) y acciones `OpenUniversalLink` de Bloks | `WA_SERVER_DRIVEN_UI.md` |
| Enlace de code-linking y nonce | `WA_LINKED_DEVICE_PAIRING.md` |
| `chat.whatsapp.com`, `call.whatsapp.com`, `event.whatsapp.com` | `WA_GROUPS_AND_COMMUNITIES.md`, `WA_CALL_LINKS.md`, `WA_EVENTS.md` |
| `profile/username`, `/username` | `WA_USERNAME.md` |
| `aimediainput`, `aivoice`, `ais/`, incognito | `WA_META_AI.md` |
| Enlace de invitación de org | `WA_ORG_ACCOUNTS.md` |
| `stickerpack/` y providers de stickers | `WA_STICKERS.md` |

---

## 10. Notas / límites

Solo análisis estático (manifest apktool y smali de los árboles consumer y Business 2.27.2.2, más investigación del research archive de 2.26.35.2, 2.26.35.8 y 2.26.49.6). Ningún enlace se resolvió en un dispositivo y no se interceptó tráfico; toda afirmación de "alcanzable" es `inferred` a partir de la forma de los filters y del control flow. Reverificado para este informe en 2.27.2.2 (parseo del manifest): recuentos de filters, conjuntos de esquema/host, filters de alias y activities, recuentos de componentes exportados, flag debuggable, acciones de redirect, presencia de los componentes de puente y Orbit. Todo lo demás en las secciones 4, 6, 7 y 8 procede de la investigación smali del research archive en 2.27.2.2 y no se releyó.

Desconocido o sin verificar:

| # | Elemento |
|---|------|
| 1 | El research archive dice 57 hosts `whatsapp://` distintos; el parseo del manifest aquí da 56. No se determinó la causa de la diferencia de uno |
| 2 | El catálogo por ruta (sección 5) es de 2.26.35.2; 174 directas / 5 rutas de parser no se volvieron a ejecutar en 2.27.2.2 ni en Business, así que se desconocen altas, bajas y cambios de gate |
| 3 | Flag code y nombre que controlan el resolver "DFA" |
| 4 | Handler y gate para códigos más allá de 276 (hatch, caravan, vpc, incognito, subscriptions) |
| 5 | Gates de `caravan`, `vpc`, `consent`, `org`, `wamo`, `incognito`, hosts `s`/`r` más allá de los nombres de reject reason |
| 6 | Emisor de `com.whatsapp.DEEP_LINK_REDIRECT` / `com.whatsapp.w4b.DEEP_LINK_REDIRECT` (el string no es una constante smali) |
| 7 | Consumidor del mapa de variantes de bug-bash en el lector de AB-props (usuarios de `X/JLQ` no trazados) |
| 8 | Si `https://wa.me/bugbash` se resuelve como se describe (inferred a partir de la lista `pathPattern`, no ejecutado) |
| 9 | Significado de `whatsapp-plus` en `X/Hsh` y si `wa.me/qr/` sigue existiendo en el parser (no se encontró ningún string `wa.me/qr` en `X/Hsh`; presente en 2.26.49.6) |
| 10 | Nombres de AB-prop para 38033, 45252, 45268, 42608 (no están en el catálogo 2.26.35.8); 1777, 4560, 26387 son nombres heredados de un build anterior |
| 11 | Gates de lanzamiento de diagnósticos de dogfooder, activities de debug de managed-account, widgets habilitados en runtime, receiver de UPI, activity de exportación a iOS |
| 12 | Rutas URI de los providers de family-apps y nombres de métodos parciales del provider Orbit no enumerados |
| 13 | Componentes dinámicos `registerReceiver` no enumerados; gestión de códigos de dialer en libs nativas no buscada |
| 14 | Handlers de Business comprobados solo por presencia de strings y diff de manifest, no leídos handler a handler |
| 15 | Si el atributo autoVerify de `whatsapp://consent` tiene algún efecto en un esquema personalizado (inferred ninguno) |

Los ids ofuscados de este informe (`X/Hsh`, `X/JRS`, `X/Eic`, `X/JNg`, `X/JLQ`, ...) son válidos solo para 2.27.2.2; los ids antiguos están etiquetados con su versión y deben re-resolverse por string para cualquier otro build.
