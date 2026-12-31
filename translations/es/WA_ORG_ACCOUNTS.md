<!-- src-sha1: aad0d7efe8c965e2dd25d7d9e47ba1f3708d81df -->
# WhatsApp Cuentas de Organización — Full RE Report
**Versión:** 2.26.45.10 | **Fecha:** 2026-11-15
**Alcance:** modelo de entidad de cuenta-org (org_id, directorio de miembros, taxonomía de member-tag/team), flujo de unión por enlace de invitación, verificación de disponibilidad de nombre visible, onboarding con compuerta de email (OTP), catálogo de operaciones `GraphQlOrgApi`/`OrgEmailCodeClient` (9 ops, `www` + `mex`), distinción respecto a Managed Account y a la delegación de WhatsApp Business API, notas de implementación Baileys/velowa

---

## 1. Qué es una cuenta de organización

Todas las afirmaciones son análisis estático de la APK decompilada. Nivel: **found** = literal de string/campo leído en un call site, **inferred** = deducido de la forma del código sin una llamada end-to-end rastreada, **unknown** = no resuelto.

Un "org" (nomenclatura interna en todo el código, nunca expandido a "organization" en ningún string leído) es una entidad de membresía con identidad propia, un directorio de miembros al que se puede unir, y una ruta de onboarding por enlace de invitación más OTP por email, completamente separada del propio registro por número de teléfono de la cuenta y de los otros dos sistemas con sonido "managed" ya presentes en este repositorio (sección 7).

| Entidad | Nombre interno | Campos (found) | Rol |
|---|---|---|---|
| Identidad de org | `org_id` | `org_id`, `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description` | la propia org, resuelta desde un enlace de invitación |
| Enlace de invitación | `link_token` | transportado de extremo a extremo desde el referrer/deep-link hasta la mutación final de unión | credencial de unión ¿de un solo uso?; duración exacta `unknown` |
| Identidad de miembro dentro de la org | `display_name` (+ opcional `display_last_name`), `member_tag` | nombre visible por miembro sujeto a su propia verificación de disponibilidad/política, independiente del nombre de perfil principal de la cuenta | cómo se muestra un miembro dentro del directorio de la org |
| Taxonomía de equipo/rol | `team`, `team_options`, `selected_team` | encontrados como campos de estado; la semántica de los valores individuales de team no está resuelta | agrupación de miembros dentro de una org |
| Relación de directorio | `relationship` (`OrgDirectory`), único valor observado `"CONTACT"` | — | el único valor de filtro de relación visto; otros mapeos ordinal→string son `unknown` |

Todos estos nombres de campo se leen textualmente como literales `const-string` inmediatamente antes de una llamada setter `GraphQlCallInput`/`LX/0jN` en `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali` y `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali` (2.26.45.10), más la lista de campos del objeto de estado `OrgJoinViewModel` — todo **found**. **Relectura 2.27.2.2 (found):** las mismas clases existen bajo los mismos nombres de paquete (ahora `smali_classes10`); `org_id`, `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description`, `org_directory_complete`, `org_member_tag_options`, `team`/`team_options`/`selected_team`, `display_name`/`display_last_name`, `username_pending_email`/`rejoin_after_username`/`username_screen_open`, `joined`, `failed` siguen siendo claves de estado literales; claves nuevas `join_member_tag`, `last_email` (`OrgJoinViewModel`), `member_tag_name`/`member_tag_options` (`OrgJoinActivity`). `link_token` ya no es una clave de `OrgJoinViewModel` pero se sigue leyendo en `OrgJoinActivity`, `OrgInviteLandingActivity` y `OrgInviteEntry`. El orden de pasos que enlaza estas ops en un flujo (sección 3) es **inferred** a partir de cómo se alinean los campos de estado, no de una única secuencia de llamadas rastreada.

---

## 2. Catálogo de operaciones

9 operaciones en dos transportes en 2.26.45.10, todas en `com.whatsapp.orgs`. 7 en `www` (`GraphQlOrgApi`, GraphQL de persisted-doc_id vía `Lcom/facebook/pando/TreeWithGraphQL`), 2 en `mex` (`OrgEmailCodeClient`). Las variables son **found** desde el call site en cada fila abajo. **Cambiado en 2.27.2.2 (found, `client_persist_ids` + smali):** 10 operaciones — 8 `www` en `GraphQlOrgApi` (`OrgMemberSearch` eliminada, `OrgGet` añadida desde 2.26.47.6), 2 `mex` sin cambios. Dos filas se re-keyearon de nuevo (`OrgGet`, `OrgList`); `OrgDirectory` perdió `first`/`after`. La columna 2.27.2.2 es la autoritativa; las demás columnas son de 2.26.45.10.

| Op | Transporte | doc_id (2.26.45.10) | doc_id (2.27.2.2) | Tipo | Variables | Propósito |
|---|---|---|---|---|---|---|
| `OrgInvitePreview` | www | `29166886682947630` | sin cambios | Query | `link_token` | vista previa de la org (nombre/ícono/conteo de miembros) antes de comprometerse a unirse |
| `OrgCheckDisplayName` | www | `28738875225734024` | sin cambios; raíz de respuesta `xwa_org_check_display_name` (found) | Query | `display_name` | verificación de disponibilidad/política para el nombre visible del miembro dentro de la org |
| `OrgCheckEmailEligibility` | www | `28705126895811065` | sin cambios | Query | `link_token`, `email` | si este email es usable para esta invitación de org específica |
| `OrgSendEmailCode` | mex | `28659396457057459` | sin cambios | Mutation | `email` | enviar OTP por email |
| `OrgVerifyEmailCode` | mex | `29096159596657036` | sin cambios | Mutation | `email`, `code` | verificar OTP de email |
| `OrgJoin` | www | `29366364109633604` | sin cambios | Mutation | `link_token`, `email`, `org_display_name`, `member_tag`, `org_display_last_name` | envío final de unión |
| `OrgDirectory` | www | `28698253656512395` (rotado desde `28049955604655823` en 2.26.41.6) | `28683672538000804` (rotado en 2.26.47.6, sin cambios desde entonces) | Query | `org_id`, `relationship` (solo se observó `"CONTACT"`); `first`/`after` **ya no se fijan** en 2.27.2.2 (found: solo `org_id` + `relationship` se escriben en el mapa de variables) | directorio de miembros paginado, post-unión |
| `OrgMemberSearch` | www | `39884553687825642` (rotado desde `28199835469697557`) | **eliminada** (ausente de `client_persist_ids` desde 2.26.47.6; sin literal `OrgMemberSearch` en el smali 2.27.2.2) | Query | `query`, `org_id`, `first`, `after` (2.26.45.10) | búsqueda dentro del directorio de miembros; si `OrgMemberSearchController` ahora busca localmente es **inferred**, no rastreado |
| `OrgLeaveMutation` | www | `28491454287217875` | sin cambios | Mutation | `org_id` | salir de la org, en cualquier momento tras unirse |
| `OrgList` | www | `28999557569709709` (rotado desde `27920891847589435`) | `29042472852120035` (era `29345578898425062` en 2.26.47.6-2.26.49.6) | Query | ninguna: el call site 2.27.2.2 (`fetchMyOrgs`) no escribe variables, mapa vacío (found); 2.26.45.10 `unknown` | listar las orgs a las que pertenece la cuenta |
| `OrgGet` (nueva en 2.26.47.6) | www | ausente | `30272810935741150` (era `27050759911288116` en 2.26.47.6-2.26.49.6) | Query | `org_id` | obtener una org por id; llamada desde `OrgRepository` (ruta `fetchOrgNow`, **inferred** a partir de la cadena de log) |

Todas las ops `www` viven en una sola clase, `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali` (7 en 2.26.45.10, 8 en 2.27.2.2; consumer `smali_classes10`, Business 2.27.2.2 `smali_classes15` lleva los mismos 8 nombres de op); las dos ops `mex` en `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali`. El namespace/schema para las ops `www` es `whatsapp-android-www`; para las ops `mex`, `whatsapp-android-mex`. `OrgDirectory`/`OrgList`/`OrgMemberSearch` ya existían antes de 2.26.45.10 (capturadas por primera vez contra 2.26.41.6); sus doc_ids rotaron entre ambos builds (misma clase, mismos nombres de campo) — las otras 7 son nuevas en 2.26.45.10. El doc_id de `OrgDirectory` rotó de nuevo en 2.26.47.6 y el de `OrgList` en 2.26.47.6 y 2.27.2.2 (`Querys/graphql-diff-2.26.45.10-to-2.26.47.6.md`, `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`).

Existen ops de búsqueda auxiliares un paquete más allá, `com/whatsapp/work/publicidentity/` (2.27.2.2: `com/whatsapp/work/interop/publicidentity/graphql/MexWorkIdentityTransport`) — no son parte del flujo de unión en sí, sino la forma en que el cliente de un contacto se entera de que alguien pertenece a una org, incluso antes de que haya una invitación involucrada:

| Op | Transporte | doc_id | Variables | Propósito |
|---|---|---|---|---|
| `WorkPublicContactInfoQuery` | www | `29154186964216430` (sin cambios en 2.27.2.2; raíz de respuesta `xwa_whatsapp_for_work_public_work_contact_info`, literales de enum `WORK`/`NOT_WORK`/`UNAVAILABLE`, found) | `lids` (lista) | estado de work/business-account por contacto, en lote (`CoalescingBatcher`, con debounce, máx. 100 claves por ronda) |
| `WorkPublicOrgInfoQuery` | www | `28899689926378846` (sin cambios en 2.27.2.2; raíz de respuesta `xwa_whatsapp_for_work_public_org_info`, found) | `ids` (lista, ids de org) | información pública de org (`id`, `name`, 2 campos string opacos adicionales — `inferred`: logo/dominio) para las orgs a las que pertenece un contacto |

---

## 3. Flujo de unión de extremo a extremo

Orden **inferred**, ensamblado a partir de los nombres de campos del objeto de estado de `OrgJoinViewModel` (ninguna secuencia de llamadas rastreada única cubre esto de extremo a extremo):

### 3.1 Entrada

La invitación llega como un link token, bien a través de un referrer/deep-link (`OrgInviteReferrerOpener`, literal `org_invite_token_from_referrer` → se convierte en `link_token`) o abierta directamente (`OrgInviteLandingActivity`, con estados de fallo `org_invite_landing_failure` / `org_invite_landing_already_in_org`).

**Cambiado en 2.27.2.2 (found):** `OrgInviteReferrerOpener` ya no está presente (ya reemplazado por `OrgInviteEntry` en 2.26.47.6). `OrgInviteEntry` lleva una allowlist de hosts `whatsapp.com` / `www.whatsapp.com` y lee `link_token`; el literal `org_invite_token_from_referrer` sobrevive en clases ofuscadas (p. ej. `X/1Ml`). `OrgInviteLandingActivity` ganó un tercer estado de fallo `org_invite_landing_username_on_phone`. Tanto `OrgInviteLandingActivity` como `OrgJoinActivity` son `exported="false"`. El barrido de deep links del research archive lista `whatsapp://org` y `https://www.whatsapp.com/org/` como las rutas de enlace de invitación de org (`OrgInviteLinkDeepLink`; compuerta `unknown`, ruta/codificación del token tras el prefijo no rastreadas).

### 3.2 Vista previa

`OrgInvitePreview(link_token)` devuelve lo suficiente para poblar `org_name`, `org_member_count`, `org_icon_url`/`org_icon_handle`/`org_icon_full_url`, `org_description` antes de que el usuario se comprometa a nada.

### 3.3 Verificación de nombre visible

`OrgJoinActivity`/`OrgJoinViewModel` recoge `display_name` (+ opcional `display_last_name`) y una selección de team (`team`/`team_options`/`selected_team`). `OrgCheckDisplayName(display_name)` es la compuerta de política/disponibilidad; ante un rechazo, la continuación anidada `OrgJoinViewModel$checkName$2` fija `name_refusal` y/o `last_name_refused` de forma independiente — el nombre y el apellido pueden ser rechazados cada uno por separado.

### 3.4 Elegibilidad de email y OTP

`OrgCheckEmailEligibility(link_token, email)` verifica si un email dado puede usarse para esta invitación específica. `OrgSendEmailCode(email)` (mex) envía entonces el OTP; tras que el usuario lo ingresa, `OrgVerifyEmailCode(email, code)` (mex) lo verifica. La verificación puede exponer `username_pending_email` / `rejoin_after_username` / `username_screen_open` — la unión puede quedar supeditada a la configuración de username de la cuenta principal, una dependencia del sistema de `WA_USERNAME.md` que por lo demás no está relacionada con las orgs.

### 3.5 Unión

`OrgJoin(link_token, email, org_display_name, member_tag, org_display_last_name)` es el envío final. El éxito fija `joined=true` y pobla los campos de la org (`org_id`, `org_name`, `org_member_count`, `org_icon_*`, `org_description`) en el estado local.

### 3.6 Post-unión

`OrgDirectory(org_id, relationship="CONTACT", first, after)` obtiene el directorio de miembros; `OrgMemberSearch(query, org_id, first, after)` lo busca. `OrgLeaveMutation(org_id)` permite salir, en cualquier momento después de unirse.

**Cambiado en 2.27.2.2 (found):** `OrgDirectory` envía solo `org_id` + `relationship`; `OrgMemberSearch` ya no está en el catálogo de ops; `OrgGet(org_id)` y `OrgList()` refrescan la org y la lista de orgs. El cliente persiste orgs y miembros localmente (found, literales de string): tablas `wa_orgs` (`org_id`, `name`, `member_count`, `description`, `icon_handle`, `icon_full_url`, `icon_thumb_url`, `cover_photo_handle`, `cover_photo_url`, `org_updated_ts_usec`) y `wa_org_contacts` (`org_id`, `jid`), escritas por `OrgRepository` / `OrgMemberSyncRepository`, con `OrgMemberResyncWorker` (claves `org_id`, `min_member_ts_usec`, `fetch_org_list`; se rinde tras 5 intentos). Ambas clases también existen en el name-map de 2.26.45.10; el esquema está documentado en `Etc/app-data-root/db-wa.md` del research archive. Que la búsqueda de miembros se sirva desde el almacén local es **inferred** (no se encontró call site de red), no rastreado.

```
[Invite link / referrer]
  │ OrgInviteReferrerOpener: org_invite_token_from_referrer -> link_token
  │ (or OrgInviteLandingActivity: org_invite_landing_failure / _already_in_org)
  ▼
[OrgInvitePreview(link_token)]
  │  org_name, org_member_count, org_icon_*, org_description
  ▼
[OrgJoinActivity / OrgJoinViewModel]
  │  org_join_offline, step, team/team_options/selected_team, display_name, display_last_name
  ▼
[OrgCheckDisplayName(display_name)]
  │  -> name_refusal / last_name_refused on rejection
  ▼
[OrgCheckEmailEligibility(link_token, email)]
  ▼
[OrgSendEmailCode(email)]           -- mex, OTP send
  ▼
[user enters code]
  ▼
[OrgVerifyEmailCode(email, code)]   -- mex, OTP verify
  │  -> username_pending_email / rejoin_after_username / username_screen_open
  ▼
[OrgJoin(link_token, email, org_display_name, member_tag, org_display_last_name)]
  │  -> joined=true, org_id/org_name/org_member_count/org_icon_*/org_description populated
  ▼
[OrgDirectory(org_id, relationship="CONTACT", first, after)]   -- 2.27.2.2: no first/after
[OrgMemberSearch(query, org_id, first, after)]                  -- 2.26.45.10 only; removed in 2.27.2.2
[OrgLeaveMutation(org_id)]
```

---

## 4. Distinciones clave — no confundir

Existen tres conceptos de "estructura de cuenta" no relacionados en/alrededor de este cliente. No comparten código, ni proto, ni espacio de doc_id.

| | Cuentas de Organización (este informe) | Managed Account (`WA_MANAGED_ACCOUNT.md`) | Delegación Business API (BSP/Cloud API) |
|---|---|---|---|
| Identidad de entidad | `org_id`, directorio propio | `ManagedAccountConnection`, indexado por `connectionLid`/`connectionPnJid` | campos del certificado de nombre verificado (`host_storage`/`actual_actors`), sin nuevo id de entidad |
| Relación | unión voluntaria vía enlace de invitación, N miembros por org | un sponsor ↔ un dependiente, un vínculo de supervisión | un número de negocio operado por Meta/un proveedor sobre Cloud API |
| Onboarding | enlace de invitación + OTP de email + verificación de disponibilidad de nombre visible | deep link + vinculación iniciada por el sponsor (`ManagedAccountInitiateLinkingQuery` etc.) | aprovisionamiento del lado servidor en la plataforma de negocio de Meta; invisible para este cliente más allá de los marcadores resultantes |
| Ubicación de código | `com.whatsapp.orgs.*` | `com.whatsapp.managedaccount.*` / `pma.*` / `pmta.*` | sin paquete dedicado; señalizado vía campos de certificado `w:biz` y tipo de cuenta `HOSTED` multi-dispositivo |
| Transporte | GraphQL `whatsapp-android-www` + `whatsapp-android-mex` (OTP) | solo `whatsapp-android-mex` | campos de stanza `w:biz`, no es un protocolo de unión/invitación en absoluto |
| Salir/desvincular | `OrgLeaveMutation(org_id)` | `ManagedAccountRevokeLinkingMutation` | no aplica — sin unión/salida por cuenta; el número en sí se aprovisiona/desaprovisiona del lado servidor |
| Concepto de directorio | sí — `OrgDirectory`/`OrgMemberSearch`, acotado por relación | no | no |

Ninguno de los tres es un cambio de nombre o evolución de otro: una cuenta de organización no tiene semántica de supervisión (sin estado de edad/graduación, sin PIN de sponsor) ni semántica de certificado de negocio (sin `host_storage`/`actual_actors`, sin verificación de prefijo de emisor); es un modelo simple y voluntario de membresía-con-directorio superpuesto a una cuenta de WhatsApp ya registrada. La conclusión de nomenclatura de producto ("la función propia de WhatsApp de organizaciones para empresas/instituciones") es **inferred** solo a partir de la forma de los campos (`org_id` + directorio de miembros + verificación de disponibilidad de nombre visible + verificación de dominio de email) — no se leyó ningún texto de marketing ni copy en el cliente que nombrara la función.

---

## 5. Casos de error

No se pudo construir ninguna tabla de códigos de error a partir de los call sites de este build — no se encontraron literales de forma de respuesta (nombres de campo de éxito/fallo, códigos de error numéricos) para ninguna de las 9 ops en esta pasada. **2.27.2.2 (found):** literal de raíz de respuesta `xwa_org_check_display_name` para `OrgCheckDisplayName`; las cadenas de log de `GraphQlOrgApi` nombran `checkEmailEligibility refused`, `joinOrg refused` y `leaveOrg rejected: status=<..> reason=<..>`, es decir, el cliente parsea un rechazo y un par status+reason (sus conjuntos de valores son `unknown`). Sigue sin haber códigos de error numéricos. Las únicas señales de rechazo leídas son los dos campos de estado booleanos en `OrgJoinViewModel$checkName$2`:

| Síntoma | Causa | Evidencia |
|---|---|---|
| Nombre visible rechazado | fallo de política/disponibilidad de `OrgCheckDisplayName` | `name_refusal` fijado (found, campo de estado) |
| Apellido rechazado independientemente del nombre | mismo chequeo, rama específica de apellido | `last_name_refused` fijado (found, campo de estado) |
| Unión bloqueada pendiente de configuración de username | el éxito de `OrgVerifyEmailCode` depende del estado de username propio de la cuenta | `username_pending_email`/`rejoin_after_username`/`username_screen_open` (found, campos de estado; condición exacta del servidor `unknown`) |
| Invitación abierta ya siendo miembro | corte en seco de la landing page | `org_invite_landing_already_in_org` (found, literal de string) |
| Enlace de invitación inválido/expirado | fallo genérico de landing | `org_invite_landing_failure` (found, literal de string; no se encontró sub-razón distinta) |

---

## 6. Notas de implementación Baileys / velowa

Las 9 ops (10 en 2.27.2.2) son llamadas GraphQL/MEX estándar de persisted-doc_id sobre los mismos namespaces `whatsapp-android-www`/`whatsapp-android-mex` que velowa ya implementa para otras funciones (username, groups) — no se encontró ningún transporte novedoso ni ninguna capa de cripto nativa específica de orgs.

| Listo para cable | No listo para cable |
|---|---|
| Todos los nombres de op + doc_ids + claves de variable (sección 2; usar la columna 2.27.2.2 para el build actual) — suficiente para dar forma a una solicitud | Los nombres de campo de respuesta son unknown para todas las ops excepto las cuatro leídas explícitamente al estado de `OrgJoinViewModel` (sección 1); un cliente debe tratar todas las respuestas como JSON opaco hasta que una captura en vivo confirme las formas |
| Ruta de propagación de `link_token` (referrer → preview → join) | La compuerta exacta de pasos — si el servidor exige el orden de la sección 3, o si p. ej. `OrgCheckDisplayName`/`OrgCheckEmailEligibility` se pueden omitir — es `inferred`, no confirmado |
| Forma de paginación de `OrgDirectory` (`first`/`after`, patrón de cursor estándar) en 2.26.45.10; **2.27.2.2: `OrgDirectory` no tiene `first`/`after`, `OrgMemberSearch` fue eliminada** | Enum `relationship`: solo se confirma `"CONTACT"`; otros valores posibles son `unknown`, así que un cliente no debe asumir que es el único filtro válido |
| `OrgLeaveMutation(org_id)` — mutación de un solo campo, trivial de implementar | Forma de respuesta de `OrgList` (2.27.2.2: las variables son un mapa vacío, found) |
| `WorkPublicContactInfoQuery`/`WorkPublicOrgInfoQuery` para búsquedas de solo lectura "¿este contacto está en una org?", independientes del flujo de unión | Formato de URL de invitación/deep-link: se conocen la allowlist de hosts y el prefijo `https://www.whatsapp.com/org/` (2.27.2.2, sección 3.1); ruta y codificación del token no capturadas |

Una implementación de velowa que intente este flujo debe esperar descubrir las formas de respuesta empíricamente contra una cuenta en vivo, la misma advertencia que ya llevan los otros informes de transporte `inferred` de este repositorio (p. ej. `WA_USERNAME.md`).

---

## 7. Incógnitas

| Tema | Razón |
|---|---|
| Variables de `OrgList` | resuelto en 2.27.2.2: ninguna (mapa de variables vacío en el call site, found); 2.26.45.10 no tenía lectura de call site |
| Valores del enum `relationship` distintos de `"CONTACT"` | solo se observó un mapeo ordinal→string (ordinal 0 → `"CONTACT"`); otras ramas no cubiertas en esta pasada |
| Formas de campo de respuesta para todas las ops | solo se conocen las raíces `xwa_org_check_display_name` y las dos raíces `WorkPublic*` (2.27.2.2); todo más allá de los campos de estado de `OrgJoinViewModel` es opaco |
| Duración/semántica de un solo uso de `link_token` | no rastreado; se asume de un solo uso solo por convención de nombres |
| Cumplimiento del lado servidor del orden de pasos de la sección 3 | ensamblado a partir de la forma de los campos de estado, no de una cadena de llamadas secuencial rastreada — un cliente podría poder reordenar u omitir pasos; no probado |
| Conjuntos de valores de `member_tag`/`team` | los campos existen (`team_options`, `member_tag`) pero no se encontraron valores enumerados |
| Formato de URL del enlace de invitación | prefijo `https://www.whatsapp.com/org/` / `whatsapp://org` del research archive (2.27.2.2); ruta y codificación del token no capturadas |
| Reemplazo de `OrgMemberSearch` | op eliminada en 2.26.47.6; la búsqueda en almacén local es solo inferred |

---

## 8. Evidencia

Análisis estático del smali de WhatsApp Android 2.26.45.10, todos los literales y claves de variable leídos como `const-string` inmediatamente antes de su llamada setter `GraphQlCallInput`/`LX/0jN`. No se interceptó ningún tráfico; todas las afirmaciones de transporte/forma de respuesta son `inferred`. Fuente: `com/whatsapp/orgs/data/graphql/GraphQlOrgApi.smali`, `com/whatsapp/orgs/data/graphql/mex/OrgEmailCodeClient.smali`, `com/whatsapp/orgs/ui/join/OrgJoinActivity.smali`, `OrgJoinViewModel.smali`, `OrgJoinViewModel$checkName$2.smali`, `com/whatsapp/orgs/ui/invite/OrgInviteReferrerOpener.smali`, `com/whatsapp/orgs/ui/invite/OrgInviteLandingActivity.smali`, `com/whatsapp/work/publicidentity/graphql/MexWorkIdentityTransport.smali`.

**Re-verificación 2.27.2.2 (2026-12-31):** doc_ids y presencia a partir de `Querys/www/research/2.27.2.2/whatsapp-android-www_client_persist_ids.json` y `Querys/mex/research/2.27.2.2/whatsapp-android-mex_client_persist_ids.json` (research archive); nombres de op/claves de variable/tablas releídos del smali consumer 2.27.2.2 (`GraphQlOrgApi`, `OrgEmailCodeClient`, `OrgInviteEntry`, `OrgInviteLandingActivity`, `OrgJoinActivity`, `OrgJoinViewModel`, `OrgRepository`, `OrgMemberSyncRepository`, `OrgMemberResyncWorker`, `work/interop/publicidentity/graphql/MexWorkIdentityTransport`) y de los nombres de op de `GraphQlOrgApi` de Business 2.27.2.2. No re-verificado en 2.27.2.2: la semántica del servidor de `OrgCheckDisplayName`/`OrgCheckEmailEligibility`, los conjuntos de valores de `member_tag`/`team`, `OrgEmailCodeClient` de Business, las columnas de comparación de la sección 4. Solo análisis estático, nada probado en vivo.
