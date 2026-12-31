<!-- src-sha1: 5605d1b9c19b1635ceb28146a3508b077f9b56ed -->
# WhatsApp Cambios entre Versiones — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Registro de cambios por build de la app Android (consumer `com.whatsapp`, Business `com.whatsapp.w4b`) de 2.26.41.6 pasando por 2.26.45.10 hasta 2.27.2.2, paquetes nuevos y eliminados, clústeres de funcionalidades, deltas de proto, cambios de `doc_id` de GraphQL/MEX, cambios en el conjunto de bibliotecas nativas, hechos de build/firma/canal, afirmaciones reemplazadas, límites

---

## 1. Resumen

Este informe registra qué cambió **en la app** entre las builds analizadas. No es el registro de este repositorio (`CHANGELOG.md`). Cada fila es `found` salvo que esté etiquetada; la evidencia más antigua conserva su propia etiqueta de versión. Todo el análisis es estático; nada está `tested` contra un servidor real.

| Build | Paquete | versionCode | Rol en este registro | Base de evidencia |
|---|---|---:|---|---|
| 2.26.38.10 | consumer | `unknown` | predecesora de 41.6 (APK no está en disco) | solo evidencia proto/MEX de 38.10 ya commiteada |
| **2.26.41.6** | consumer | `unknown` (no registrado) | línea base de este informe; comparada con 2.26.36.1 en disco | árbol apktool/smali, research archive `whats-new-2.26.41.6` |
| **2.26.45.10** | consumer | `unknown` (no registrado) | segundo paso | árbol apktool + árbol smali superviviente de 41.6 |
| 2.26.45.7 | Business | `unknown` (no registrado) | par Business de 45.10 | árbol apktool |
| 2.26.47.6 | consumer | `unknown` (no registrado) | puente (solo MEX, proto, bibliotecas) | `client_persist_ids`, índice del superpack |
| 2.26.48.10 | consumer | 264801000 | puente | bundle beta de Play `.apks` |
| 2.26.49.6 | consumer | 264900606 | línea base previa de 2.27.2.2 | bundle beta de Play `.apks` |
| 2.26.49.5 | Business | `unknown` (no registrado) | par Business de 49.6 | proto + asset `mex` |
| **2.27.2.2** | consumer + Business | 270200200 (ambos) | objetivo actual | árboles apktool; `minSdkVersion` 23, `targetSdkVersion` 37 en ambos `apktool.yml` (verificado aquí) |

Las builds 2.26.42.x a 2.26.44.x y 2.26.46.x nunca se analizaron; los saltos 41.6 a 45.10 y 45.10 a 47.6 abarcan cada uno versiones no vistas (`found`, notas de diff del research archive), por lo que los conteos de rotación ahí son mayores que los de un salto de una sola versión.

### 1.1 Métricas por build

| Métrica | 38.10 | 41.6 | 45.10 | 47.6 | 48.10 | 49.6 | 2.27.2.2 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Directorios de paquete `com.whatsapp.*` | `unknown` | 1847 | 1945 | n/a | n/a | n/a | no comparado |
| Clases de mensaje proto | 1052 | 1061 | 1089 | 849 (artefacto) | 969 (artefacto) | 1087 | 1102 |
| Enums proto extraídos | n/a | n/a | n/a | n/a | n/a | 248 | 256 |
| Ops `mex` | 225 | 227 | 242 | 247 | 249 | 252 | 260 |
| Ops `www` | 213 | 220 | 244 | 256 | 275 | 278 | 288 |
| Ops `facebook-schema` | 15 | 15 | 17 | 16 | 17 | 17 | 17 |
| Ops `wamo` | 22 | 22 | 22 | 22 | 22 | 22 | 22 |
| Ops `whatsapp-schema` (+3 Bloks `_copied`) | 52 | 52 | 57 | 57 | 57 | 57 | 57 |
| Bibliotecas nativas distribuidas | `unknown` | 81 | 84 | 85 (pack 47.5) | `unknown` | 84 | 89 |
| Slots numéricos diarios de WAM | n/a | 218 | 318 | n/a | n/a | n/a | no comparado |

- Los conteos de proto en 47.6 y 48.10 son artefactos de huecos de descompilación del pipeline jadx de entonces, no eliminaciones ni adiciones reales; no encadenes deltas a través de ellos (`found`, `NOTE.md` del research archive). 49.6 y 2.27.2.2 son extracciones basadas en smali (`protoc` OK), así que el paso 1089 a 1087 de 45.10 a 49.6 compara dos métodos y se considera ruido (`inferred`).
- El conteo de bibliotecas nativas 85 en 47.5 frente a 84 en 49.6 no está desglosado en el research archive (U19).
- 2.27.2.2 Business: 971 mensajes proto, 256 enums (Business 49.5: 959 mensajes).

### 1.2 Qué no cambió

| Área | Tramo de builds | Resultado | Nivel |
|---|---|---|---|
| Tabla de tags y diccionario del códec binary-node | 41.6 a 45.10 | idénticos byte a byte; solo cambiaron los nombres de clase | `found` |
| Contenedor superpack (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`, versión de cabecera 129) | 41.6 a 45.10 | layout idéntico; el conteo de registros 81 a 84 proviene solo del cambio en el conjunto de bibliotecas | `found` |
| Vocabulario de message-stanza-extension | 41.6 a 45.10 | sin cambios salvo una cadena sin resolver (U9) | `found` |
| Linaje de firma del APK | 48.10 a 2.27.2.2 | mismos digests de certificado, mismo source stamp de Google (sección 6) | `found` |
| Tipos de mensaje verificados por muestreo (`requestLocationMessage`, `eventInviteMessage`, tipos de admin de newsletter, `fastRatchetKeySenderKeyDistributionMessage`, `newsletterFollowerInviteMessageV2`) | 41.6 a 45.10 | sin cambios | `found` |
| Conjunto de operaciones `wamo` | 38.10 a 2.27.2.2 | 22 ops en cada build; solo rotaciones de `doc_id` | `found` |

---

## 2. 2.26.38.10 a 2.26.41.6 (build línea base)

La línea base de diff en disco era 2.26.36.1; la atribución a 38.10 es `inferred` a partir de la evidencia de 38.10 ya commiteada (U3). Fuente: research archive `Etc/whats-new-2.26.41.6/`.

### 2.1 Conteos principales (36.1 a 41.6, `found`)

| Elemento | Valor |
|---|---|
| Directorios de paquete smali `com.whatsapp.*` nuevos | 206 |
| Activities del manifest | 813 a 861 (+84 nombres nuevos, 36 eliminados; unos 35 eliminados son el refactor del paquete de settings, no borrados) |
| Otros del manifest | +1 provider, +1 receiver, +3 services (uno reubicado), +3 `uses-permission`, +1 `<permission>` declarado, +2 `<meta-data>` |
| Claves de `strings.xml` nuevas / eliminadas | 2015 / 582 |
| Entradas nuevas de `assets/` | 2 (`vmvnc`, `api_key.txt`; el archivo de clave no se leyó) |
| Banco de gates booleanos de AB-prop `u1` | 564 a 575 (+11); `u2` 20744 a 20785; `u4` 69 a 72; `u6` 34 a 35 (nombres de gate `unknown`, solo ids numéricos) |

### 2.2 Clústeres de funcionalidades nuevos

| Clúster | Paquetes / superficie | Wire y alcanzabilidad | Nivel |
|---|---|---|---|
| Agente Hatch / Muse + VM de agent-browser | `hatch.*`, `bot.agentspaces.*`, `bot.agentbrowser.*`, `bot.securecredentials.*`; portadora Noise-gateway, atestación AMD SEV-SNP, plano de control `hatch-api.meta.ai`, stream noVNC | transporte atestado separado, no alcanzable por un cliente de terceros; el framework es anterior a 41.6 (presente en la evidencia de 38.10), el despliegue del transporte es nuevo aquí | `found` (paquetes, manifest), `inferred` (build de origen) |
| Usernames | `infra.usernames`, `.revocation` | ops `w:mex`: disponibilidad, sugerencia, revocación | `found` |
| Renovación de password / passkey / 2SV / dispositivo de confianza | `settings.ui.password`, `.passkeys`, `.trusteddevices`; `oauthaccountlinking.WaOAuthAccountLinkingActivity` | refactor de UI sobre un wire sin cambios (password = OPAQUE, passkey = FIDO2); vinculación OAuth = WhatsApp como IdP para socios | `found` (UI), `inferred` (wire sin cambios) |
| Meta Saves | `metasaves.*` | consultas persistidas de FOA sobre el puente WAFFLE, no MEX simple | `found` |
| Solicitudes de conexión | `connectionrequests.*` | solicitud de conexión sobre el puente FOA | `found` |
| Grupos de interop 3P | `interopui.migration`; 7 ops MEX de interop | JIDs `@interop`; superficie wire sin cambios respecto al snapshot 2.26.26.4 | `found` |
| Events v2 | `eventsv2.*`, `chatinfo.event.*` | `eventInviteMessage` (campo 122) creció a 13 campos, nuevo `status` (13); 16 ops `www` de eventos | `found` |
| Migración + programación de canales | `newsletter.migration`, `.scheduling`, `.status.interactions` | `NewsletterMigrationDestinationsQuery` = `38792056207107698`; stanza de mensaje programado | `found` |
| Limit Sharing (Advanced Chat Privacy v2) | `limitsharing.acp2` | app-state `SyncActionValue.acp2Setting` = 64; `Message.acp2SettingMessage` = 133 (nota profunda del research archive, no re-verificado) | `found` (según research archive) |
| Backup Labyrinth | `labyrinth`, `labyrinth.sync` | 4 ops `www` de Labyrinth; cripto nativa (`labyrinth_wa_jni`) | `found`; origen `inferred` en o antes de 38.10 |
| Llamadas con avatar de códec | `calling.codecavatar` | reutiliza las acciones de llamada `extension` 79/81; limitado por hardware | `found` (paquete), `inferred` (mecanismo) |
| Pix de Brasil | `payments.brazilpay.*` | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`; `p2ppills` es reserva de citas | `found` |
| Push Amazon Device Messaging | `infra.push.adm`; receiver `AdmMessageReceiver`; permiso `com.amazon.device.messaging.permission.RECEIVE` | solo transporte push | `found` |
| Dictado / transcripción en vivo | `conversation.composer.livedictation.*`, `speechrecognition` | ML en el dispositivo | `found` |
| Bandeja prioritaria, hub de contactos, selector de cuentas | `priorityinbox`, `contactshub`, `switcher.binding` | local del cliente | `found` (paquetes), `inferred` (alcance) |
| Stickers de sonido, fun stickers | `stickers.sound.*`, `media.funstickers` | `StickerMessage.audio` = 26 ya existía en 38.10, no es una adición de 41.6 | `found` |
| Editor Meta AI / Restyle | `metaai.ui.mediaeditor`, `PresetsFlowActivity` | GenAI en servidor | `found` (paquetes) |
| Varios | `group.history`, `group.product.grouppermissions`, `ctwa.*`, `wamo.*`, `whatsappplus` (elegibilidad de promociones de Meta, no el mod WAEnhancer), `aura.*`, companion `orbit`, reCAPTCHA en el registro, `FamilyAppsCredentialsProvider` | mixto | `found` |

### 2.3 Deltas de proto (38.10 a 41.6)

Agregado (`found`): mensajes 1052 a 1061 (+9), campos 4864 a 4917 (+53); 965 mensajes emparejados, 0 campos eliminados. Las listas de añadidos/eliminados por lado son ruido de ofuscación de tipos auxiliares pequeños que colisionan.

| Host | Campo(s) nuevo(s) | Nivel |
|---|---|---|
| `Message` (nivel superior) | **136** `requestLocationMessage`, **137** `botGroupParticipantMessage` | `found` (campo), `inferred` (nombres de host y tipo) |
| Metadatos del plugin CTWA | **35-41** `ctwaPromoResponseId` (bool), `ctwaPromoOfferId`, `ctwaPromoAdEntryId`, `ctwaPromoResponseExpiresAtSeconds`, `ctwaPromoSchemaVersion` (uint64), `ctwaPromoAdgroupId` (uint32), 41 (nombre no recuperado) | `found` |
| `HistorySync` | **23** `omittedConversations` (repeated msg), **24** `omittedConversationsProvided` | `found` |
| `HistorySyncConfig` | **26** `supportUniversalReachChat`, **27** `supportOmittedConversationIndex` | `found` |
| Forma `SyncActionValue` | **98** `bbProPendingCustomerBaseAction`, **99** `communityNestingStateAction` | `found` (campo), `inferred` (host) |
| `ContactAction` / `LidContactAction` | **7** / **4** `birthday` (string) | `found` |
| `PollAdditionalMetadata` | **3** `originalOptions` (repeated msg) | `found` |
| Forma `EventInviteMessage` | **13** `status` (enum) | `found` (campo), `inferred` (host) |
| Metadatos de video | **33** `dashManifestUrl` | `found` (campo), `inferred` (host) |
| Otros | `supportsCompanionErrorTts` (13), `companionErrorTts` (4), campos de árbol gradient-boost 6-8, `fileSize` (17), `thumbnail` (5), `resolvedSessionScopeForWam` (3), `iosTrimmedPathsCount` (8) | `found` (campo), `inferred` (host) |

`fileSize` y `thumbnail` son campos de contexto de agente de Meta AI, no campos de media de chat (nota profunda del research archive).

### 2.4 Cambios de `doc_id` (38.10 a 41.6)

| Catálogo | Cantidad | Añadidas | Eliminadas (retenidas como inciertas) | Rotadas |
|---|---|---|---|---|
| `mex` | 225 a 227 | `GetUnpauseWithoutFoaNonce`, `GroupMembershipRequestUpdate` = `29469157542702726`, `QueryMembershipApprovalRequests` = `28845604101745223` | `AddMultiAccountLink` | 4 |
| `www` | 213 a 220 | `BrGetMethods`, `BrSetDefaultCustomPaymentMethod`, `HatchCreateAbraLinkMutation`, `HatchGenAbraAccessTokenMutation`, `NewsletterMigrationDestinationsQuery`, 4 ops Labyrinth (`WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`) | `WAGizmoPostMetadataQuery`, `WaAutofillDeleteContactData` | 13 |
| `facebook-schema` / `wamo` / `whatsapp-schema` | 15 / 22 / 52 | ninguna | ninguna | 2 / 1 / 3 |

### 2.5 Bibliotecas nativas y firma en 41.6

81 bibliotecas en el índice del superpack (`found`, índice estático). No hay evidencia de firma ni de canal para esta build registrada en el research archive (U1).

---

## 3. 2.26.41.6 a 2.26.45.10 (par Business 2.26.45.7)

Fuente: research archive `Etc/whats-new-2.26.45.10/`. El lado de 41.6 se reconstruyó a partir de su árbol smali superviviente porque su APK original ya no existe (U4).

### 3.1 Diff de paquetes

| Elemento | Valor |
|---|---|
| Directorios de paquete `com.whatsapp.*` | 1847 a 1945 (14 shards dex vs 13) |
| Nuevos / eliminados | 142 / 44 (neto +98), `found` (presencia de directorio) |
| Eliminados pero no borrados | al menos 3 de 4 verificados por muestreo: `TransparencyReportsManager`, `DigitalCommerceEntityOperationHelper` (renombrado al flujo `dcpiap/iap/consumer`), `AccountsCenterErrorHandlerImpl`, `RichOrderImagesManager` sobreviven como clases fusionadas por R8 en el pool ofuscado compartido (`found`, supervivencia de literales de cadena) |
| Eliminados, sin evidencia en ningún sentido | unos 39 de 44 (U6) |
| Reestructuraciones probables | `hatch/computer` reemplazado por `hatch/browsertasks`, `hatch/chatlist`, `hatch/cvm*`, `hatch/permissions`, `hatch/subscriptions`; `ml` y `ml/v2/scheduler` a nuevo `ml/neural` (`inferred`) |
| Eliminados, estado desconocido | `infra/push/adm` (push ADM), `metaai/threads`, `aihub/metaai/product/*` (U6) |

### 3.2 Clústeres de funcionalidades nuevos

| # | Clúster | Paquetes | Superficie concreta | Nivel |
|---|---|---|---|---|
| 1 | Capa de producto Hatch/Muse | `hatch/permissions`, `hatch/datacontrols`, `hatch/subscriptions`, `hatch/subscription/iap`, `hatch/browsertasks`, `hatch/chatlist`, `hatch/ideas/data` | modelo de grant/revoke por conector; exportar, restablecer e importar memoria de datos; planes de pago escalonados con facturación IAP; historial de tareas de navegador con capturas; tarjetas de ideas con `IdeaExecuteRequestWire` | `found` |
| 1a | PIN de CVM | `hatch/cvm`, `hatch/cvm/pin`, nueva `libvesta_client_jni.so` | el PIN es la contraseña de un PAKE OPAQUE (+ envoltura post-cuántica) hacia `hatch-api.meta.ai/hatch/vesta-auth/*` para recuperar la identidad de dispositivo de CVM y seleccionar chip SEV-SNP (`/hatch/cvm-chip-allowlist`, `/hatch/cvm-chip-selection`); HTTPS simple, no el canal Noise atestado; **no es una bóveda de tarjetas** (sin campo de tarjeta, PAN ni facturación) | `found` |
| 2 | Audiencias de compartir número de teléfono | `pnsharing`, `pnsharing/settings` | `UsernamePhoneNumberPrivacyUpdateMutation` (`whatsapp-android-mex`); listas `allow_list`, `contact_exclude_list`, `deny_list`, `none`; clave de caché `dhash` | `found` |
| 3 | Cuentas de organización | `orgs/ui/join`, `orgs/ui/invite`, `orgs/data/graphql/mex` | `OrgCheckDisplayName` (`www`), `OrgVerifyEmailCode` (`mex`); token de invitación vía referrer | `found` |
| 4 | Compra in-app / DCP | `dcpiap/iap/consumer` | `WamoSubGetComplianceInfo`; 5 ops nuevas de `whatsapp-schema` (`IAC*`, `DCP*`); Google Play Billing envuelto por `com.facebook.payments.dcp.xapp`; campos de la petición trazados solo para `DCPFulfillIAPTransactionsMutation` | `found` |
| 5 | UI de Private Search | `privateai/privatesearch`, `searchui/search/psisearch` | tipo de hilo de bot-chat `PRIVATE_SEARCH`; la consulta se envía como un mensaje de bot saliente normal (mismo mecanismo que `WA_META_AI.md`); el cómputo PSI/TEE sigue siendo nativo (`libpsi.so`) | `found` |
| 6 | Envío de tema por chat | `chattheme/send`, `conversationrow/chattheme`, `media/upload/newinfra/plugin/chatwallpaper` | el wallpaper se sube como media E2EE mediante el coordinador de subida genérico; sin mensaje proto ni op MEX nuevos | `found` (envío), campo host `unknown` (U11) |
| 7 | Aprobación de ingreso a comunidades | `community/product/joinapproval` | comunidades direccionadas por JID de grupo; `QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`; nuevo `JoinMembershipForm` (lado de envío `inferred`) | `found` / `inferred` |
| 8 | Rediseño de apelación de ban | `userban/data`, `userban/signals` | precalentamiento de Play Integrity (`BanAppealPlayIntegrityPrewarmer`) antes del envío del token `ban_appeal` | `found` |
| 9 | UI de edición de encuestas | `polls/ui/edit` | sin campo proto nuevo; añadir opción se considera `inferred` sobre `pollAddOptionMessage` (121); ruta de renombrar/eliminar `unknown` (U12) | `found` (UI) |
| 10 | Conteo de estrellas de newsletter | `newsletter/starcount` | `NewsletterCounterIncrement`, `NewsletterCounterDecrement` (`counter_type` = `STARS`, hasta 100 ids de mensaje por job, programado con WorkManager) | `found` |
| 11 | PKI de mensajes de bot | `bot/infra/message/signature` | `FetchBotPKICRL` (campo `crl_name`, caché de CRL con `nextUpdate` y backoff); la op ya existía en el catálogo de 41.6 (rotada), solo el paquete cliente es nuevo | `found` |
| 12 | UI de wallet Meta Pay | `payments/mpwwallet` | UI cliente para las ops `WaWallet*`; no se capturó nombre de op desde la clase | `found` (UI) |
| 13 | Consentimiento de patrocinador parental para adolescentes | `vpc/sponsor` | fragments de aprobar, rechazar, no puedo revisar; rechazar inicia una cuenta regresiva de eliminación de cuenta (`account_deletion_time_ms`); la expansión de "VPC" es `inferred`; ruta de red no trazada | `found` (UI) |
| 14 | RPCs consolidados de reporte de spam | `reportinfra` | `SpamReportRepo` más un RPC por superficie (individual, grupo, estado de canal, evento, newsletter, estado); literal de la ruta de envío `unknown` | `found` |
| 15 | Local del cliente | `firstpartyotp`, `camera/dual`, `migration/transfer/*`, `fbusers/canonical/*`, `waffle/sso/graphql/ntaprofileinfo`, `work/publicidentity` | hoja de confirmación de OTP, captura de cámara dual, descifrado paralelo de transferencia, ciclo de vida de SSO WAFFLE | `found` (lectura), alcanzabilidad `unknown` donde no se capturó op |

Barrido de huérfanos: 105 de 142 paquetes nuevos no fueron nombrados por el primer agrupamiento; cuatro eran sustanciales (filas 11-14), unos 100 son UI/infra (nombres `found`, rol `inferred`).

### 3.3 Assets y Business

| Elemento | Resultado |
|---|---|
| `assets/vmvnc/` | cliente noVNC en un WebView; el código nativo posee el socket (Tigon, `Authorization: Bearer <jwt>`) y retransmite RFB sobre el objeto JS `AndroidVncBridge` (`found`); añade detalle del mecanismo, no alcanzabilidad |
| `assets/versioning/phoenix-features.json` | esquema/DSL de un motor de reglas (`pass`, `choice`, ids de `resource` como `send_fds_iq`, `open_bloks_screen_graphql`), no una tabla de flags (`found`) |
| `npci_otp_rules.json` | reglas regex de OTP de UPI India (`found`) |
| Business 2.26.45.7 vs consumer 45.10 | 4281 vs 3710 rutas de paquete smali; 45 raíces `com/whatsapp/*` exclusivas de Business (away/greeting/quick-reply, edición de etiquetas, autenticación de agente, creación de anuncios, coexistencia con Cloud-API, metabilling); stack React Native + Fresco (88 directorios `com/facebook/react` vs 0 en consumer); 215 ops `facebook-schema` exclusivas de Business; catálogos `mex` y `wamo` idénticos; 5 bibliotecas exclusivas de Business (`libreactnative.so`, `libappmodules.so`, `libimagepipeline.so`, `libwacomponents.so`, `libzstddecoder.so`); proto de Business no comparado en esta build (U22) |

### 3.4 Proto (41.6 a 45.10)

| Métrica | 41.6 | 45.10 |
|---|---:|---:|
| Mensajes | 1061 | 1089 (+28) |
| Campos | 4917 | 5081 (+164): optional +144, repeated +17, oneof +2, map +1 |
| Fallos de parseo | 0 | 0 |

- Ningún campo añadido ni eliminado entre mensajes estructuralmente estables una vez normalizadas las referencias (`found`); el crecimiento es real pero no atribuible a tipos con nombre (U7).
- Una adición resuelta: **13** `recentConversationsOnDemandRequest` en `peerDataOperationRequestMessage` (host `DKo`, nueva clase anidada `L8f`), solo dispositivo primario, controlada por una AB prop desactivada por defecto (`found`). El extractor había etiquetado mal `L8f` como `BwaInfo`.
- Señales débiles sin resolver (`inferred`): los nombres `Config`, `MessageHistoryMetadata`, `StatusAttribution`, `StatusAudienceMetadata` y el enum `AudienceType` faltan en los mapas de 45.10; dentro del piso de ruido del matcher (U7).
- La cadena de error `promptMessageKey` de `FMessageStopGeneration` está ausente en 45.10 (`found`); mejor explicación `inferred`: stop-generation pasó a GraphQL (`MetaAIStopGenerationMutation` en el nuevo `com/meta/metaai/stopgeneration/` sin ofuscar) (U10).

### 3.5 Cambios de `doc_id` (41.6 a 45.10, cuatro versiones)

| Catálogo | Cantidad | Añadidas | Eliminadas | Rotadas |
|---|---|---|---|---|
| `mex` | 227 a 242 | 15: `GetPreRegGroupSetupQuery`, `GetRegMethodsInfoQuery`, `GroupIntegritySignalsQuery`, `JoinMembershipForm`, `NewsletterCounterDecrement`, `NewsletterCounterIncrement`, `OrgSendEmailCode`, `OrgVerifyEmailCode`, `PnSharingPhoneNumberFetch`, `QueryGroupRootKey`, `QueryMembershipForm`, `SendPreRegGroupInvitesMutation`, `SuggestedInviteContacts`, `UsernamePhoneNumberPrivacyGetQuery`, `UsernamePhoneNumberPrivacyUpdateMutation` | 0 | 95 (42%) |
| `www` | 220 a 244 | 27: 5 `Org*` (`OrgCheckDisplayName`, `OrgCheckEmailEligibility`, `OrgInvitePreview`, `OrgJoin`, `OrgLeaveMutation`); 3 de wallet (`WaWalletExperienceGateQuery`, `WaWalletServiceQuery`, `WaAutofillAcknowledgeWalletTerms`); 4 `HatchSubscription*` + `HatchGenFrlPaymentsAccessTokenMutation` + `HatchRemoveAbraLinkMutation`; `CreateEventGroupChat`, `NotifyEventHostPushName`; `CreateScheduledStatus`, `ResolveScheduledStatus`; `WorkPublicContactInfoQuery`, `WorkPublicOrgInfoQuery`; `WaDeleteLabyrinthThreadsMutation`, `MaibaAssistanceEligibility`, `MetaConfigNameFetchMutation`, `AiProactiveCampaignSend`, `BackfillStorageBenefitMutation`, `BrResolvePaymentAccountLink`, `GetUpiP2mPaymentLinkMetadata` | 3 (video GenAI Imagine: `AIImagineEditVideoStylesQuery`, `ImagineEditVideoMutation`, `ImagineVideoStatusQuery`) | 19 |
| `facebook-schema` | 15 a 17 | `AcDcCreateCanonicalDigitalCommerceNonce`, `BizAlertsOrdersDeprecationAlertMutation` | 0 | 1 |
| `wamo` | 22 | 0 | 0 | 2 |
| `whatsapp-schema` | 52 a 57 | `DCPFulfillIAPTransactionsMutation`, `DCPInternalSandboxCreateSessionMutation`, `IACQueryProductInfo`, `IACQuoteDisplay`, `IACSandboxPlatformMode` | 0 | 7 |

La proporción de rotación se explica por el salto de cuatro versiones (`inferred`). Las lecturas de función de las ops nuevas son `inferred` salvo que se hayan trazado en la sección 3.2.

### 3.6 Bibliotecas nativas y telemetría

| Elemento | Valor | Nivel |
|---|---|---|
| Conjunto de bibliotecas | 81 a 84; añadidas `librust.so` (5,178,480 B), `libsigmux.so` (10,008 B), `libvesta_client_jni.so` (15,888 B); ninguna eliminada | `found` (índice estático) |
| Contenido | 80 de 81 bibliotecas comunes tienen un hash de contenido nuevo; ninguna idéntica byte a byte | `found` |
| Cambios de tamaño (según el índice) | `libwhatsapp.so` 13,921,640 a 8,588,696 B; `libwhatsappmerged.so` 8,467,304 a 6,987,832 B; `libar-bundle5.so` -2.0 MB; `libctsmarttrim-frame-based-native.so` 1,906,360 a 263,896 B; `libexecutorch.so` +430 KB | `inferred` (los tamaños del índice no coinciden con los del device-oracle para `libwhatsapp.so`) |
| WAM diario | 218 a 318 slots numéricos (+100 ids, 0 eliminados); identidad del evento (id 1158) sin cambios; 96 ids nuevos (269-364) se leen como contadores de keystore / migración de credenciales, emparejamiento id-nombre ambiguo | `found` (conteo), `inferred` (bloque `sg_*`) (U8) |
| Vocabulario de stanza | `deprecated_lid_session` ya no se encuentra textualmente | `unknown` (U9) |

---

## 4. 2.26.45.10 a 2.26.49.6 (builds puente)

Para estas builds solo se compararon los catálogos MEX, los conteos de proto y el índice del superpack; no existe en el research archive un barrido de paquetes, manifest ni funcionalidades (U5).

### 4.1 Deltas de `doc_id` por salto

| Salto | `mex` | `www` | Otros | Adiciones notables (`found`) |
|---|---|---|---|---|
| 45.10 a 47.6 | 242 a 247 (+5, 7 rot) | 244 a 256 (+13, -1, 7 rot) | `facebook-schema` 17 a 16 | `GetAccountEmailsOptInQuery`, `SetAccountEmailsOptInMutation`, `IplsLidVaultClientHello`, `IplsLidVaultHandshakeInit`, `QueryMembershipFormRequests`; `WassCreateGroupMuseMutation`, `OrgGet`, `HatchSubscriptionNativePurchaseStartMutation`, `HatchSubscriptionNativeTerminalMutation`, `HatchSubscriptionNameSaveMutation`, `GetCanonicalSubscriptionsAndFeatureFlags`, `GetUpiRecoveryConfiguration`, `WAMetaAiFetchReelQuery`, `WaReadAloudAudioStreamQuery`, `SupportChatAuthRefreshMutation`, `BrGeneratePaymentsDYIReport`, `BrDeletePaymentsDYIReport`; eliminada `OrgMemberSearch` |
| 47.6 a 48.10 | 247 a 249 (+3, -1, 4 rot) | 256 a 275 (+19, 11 rot) | `facebook-schema` 16 a 17 | `VpcRequestConsent`, `VpcDecideConsent`, `VpcRedeemConsent` (consentimiento de adolescentes); 10 ops `Caravan*` (planes, checkout, info de instalación); `HatchCvmWaitlistGetMutation`, `SendEventInviteSms`, `UpiRegister`, `NativeMLModelBatchedQuery`, `WAStatusTemplatesCatalogueQuery`, `WALiveEditingEffectQuery`, `AREffectCollectionMetadataQuery`, `CommerceMetadataTranslations`, `WdsAdoptionFetcherQuery`; eliminada `GetSuggestedContacts` |
| 48.10 a 49.6 | 249 a 252 (+3, 2 rot) | 275 a 278 (+3, 9 rot) | `whatsapp-schema` 1 rot (`FetchMetaAiModes`) | `ManagedAccountAcknowledgeTransitionMutation`, `ManagedAccountGraduationLinkingQuery`, `ManagedAccountGraduationSetAgeExperienceMutation` (graduación por edad, `inferred`); `HatchContactsMuseStatusQuery`, `WABloksGetLayoutQuery`, `WaVerifyDeepLinkQuery`; las rotaciones se concentran en planes Caravan y Events |

### 4.2 Otros hechos

| Elemento | Resultado | Nivel |
|---|---|---|
| Superpack en 47.x | pack de 85 bibliotecas descomprimido en el dispositivo (marcador de pack `2.26.47.5:arm64-v8a`) usado para probar la extracción byte-exacta | `found` |
| Firma en 48.10 | v1, v2, v3, v3.1 true, v4 false (sin `.idsig`), SourceStamp true | `found` |
| versionCodes | 48.10 = 264801000, 49.6 = 264900606 | `found` |
| Proto en 49.6 | 1087 mensajes, 248 enums, 82 placeholders `fieldN` | `found` |

---

## 5. 2.26.49.6 a 2.27.2.2 (actual)

Fuentes: research archive `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`, los diffs de proto, `native-libs/info.md` sección "2.27.2.2 update", `Etc/dev-beta-features-2.27.2.2/`. Las tablas por op y por biblioteca viven en los informes enlazados; aquí solo se resumen los deltas.

### 5.1 Cambios de `doc_id` (conteos de ops re-verificados en los assets distribuidos: `mex` 260, `www` 288, `wamo` 22, `facebook-schema` 17)

| Catálogo | 49.6 | 2.27.2.2 | Añadidas | Eliminadas | Rotadas |
|---|---:|---:|---:|---:|---:|
| `mex` | 252 | 260 | 8 | 0 | 3 |
| `www` | 278 | 288 | 11 | 1 | 11 |
| `wamo` | 22 | 22 | 0 | 0 | 1 |
| `facebook-schema` | 17 | 17 | 0 | 0 | 1 |
| `whatsapp-schema` | 57 | 57 | 0 | 0 | 1 (`IACQuoteDisplay`) |

17 rotaciones en total. Tablas de `doc_id` antiguo/nuevo: `WA_GRAPHQL_MEX_IDS.md` sección 4.

| Grupo | Ops añadidas | Gate o lectura (gate/valor por defecto `found`, lectura `inferred`) |
|---|---|---|
| MEX de grupos / comunidades | `GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `QueryCommunityParticipants`, `RemoveGroupParticipants` (`CreateGroup` rotada) | reemplazo MEX escalonado de las ops IQ de grupo; `GroupUpdateParticipantProperty` controlada por AB 45522 (por defecto false); no se encontró el call site de `GroupRevokeAddRequests` (U17) |
| Stickers de IA | `AiStickerImagineCreateMutation`, `AiStickerImagineEditMutation`, `AiStickersEntryEligibilityQuery` | gate AB 41928, por defecto false; `ImagineSpotlightMutation` eliminada (U16) |
| Group Muse | `WassCreateGroupMuseMemberTicketMutation`, `WassGetGroupMuseTrainingQuery`, `WassSetGroupMuseTrainingMutation` | gate de la ruta del navegador de miembros AB 33864, por defecto en prod false |
| Onboarding de Muse | `HatchMuseInviteCodeGetMutation` | descriptor de gate 46337, false |
| Pagos | `CaravanContractQuery`, `CreateUpiBillCheckoutSession` | checkout de facturas UPI solo consumer; gate de Caravan AB 39622, por defecto false |
| Business | `BusinessHoldoutsQuery`, `BusinessHoldoutsExposeQuery` | brazo de holdout de negocio FMX; gate AB 36764, por defecto false |
| Cuenta / config | `GetAccountEmailStateQuery`, `GuestMetaConfigFetchMutation`, `WaBrowserPrivacyJurisdictions` | insignia de settings; MobileConfig de pre-registro (`inferred`); lista de privacidad del navegador in-app |

### 5.2 Estado de funcionalidades en 2.27.2.2 (todas desactivadas por defecto; valor por cuenta en el servidor `unknown`, U18)

| Funcionalidad | APK | Nuevo en esta build | Evidencia |
|---|---|---|---|
| Stickers de IA (`com.whatsapp.aistickers.creation`) | C + B | 3 ops; novedad del paquete de UI frente a 49.6 `unknown` (U23) | paquete en ambos APK, gate AB 41928 |
| Caravan = "Travel eSIM" (`com.whatsapp.caravan`, 46 archivos smali) | solo C | `CaravanContractQuery`, 2 rotaciones; las 10 ops `Caravan*` aparecieron por primera vez en 48.10 | gate AB 39622 más no-menor más elegibilidad del servidor |
| Agente Group Muse (`bot.group.groupmuse`, `bot.wass.*`) | C + B | 3 ops; `WassCreateGroupMuseMutation` apareció por primera vez en 47.6 | gates 33864, 37866 |
| Código de invitación y upsell de Muse | C + B | `HatchMuseInviteCodeGetMutation`; motivos de rechazo como `under_18`, `business_app`, `companion_device`, `cvm_disabled` | descriptor 46337 |
| Los canales pasan a Chats | C + B | máquina de estados del cliente documentada (`channels_folder`, `chats_review`, `chats_countdown_final_day`, `migration_complete`, `chats_rollback`, `rolled_back`); las ops datan de 41.6 | gate AB 38695 |
| Chat incógnito con Meta AI | C + B | estado documentado | descriptor 29865 |
| Holdouts de Business | C + B | 2 ops | `BizIntegritySignalsManager` |
| Llamadas con gafas inteligentes | C | campos proto en el mensaje `Call` de wearable | deep link `whatsapp://smartglasses` |

### 5.3 Deltas de proto

Método: emparejamiento de firmas independiente del nombre. Consumer: 1046 idénticos, 37 cambiados, 16 nuevos sin emparejar, 12 antiguos sin emparejar. Business: 924 / 30 / 15 / 11. Las filas de tipo map (`configOverrides`, `threads`, `guestThreads`, `localSettings`, `subfield`, `parameters`, `messageKeys`) aparecen como cambiadas cuando cambió el tipo de contenedor del map en el extractor; no son cambios de wire salvo que se verifiquen fila por fila (`found`, nota de método).

| Campo(s) | Host (id de 2.27.2.2) | Lectura | Nivel |
|---|---|---|---|
| `SyncActionValue` **103** `teeClusterAssignmentAction`, **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` | `PXV` (Business `C0375F1n`) | asignación de clúster TEE (nuevo string `tier` en la acción, enum del cliente solo `DEBUG` y `RC`), preferencia de carpeta de canales, horarios de listas (silenciar/ocultar fuera de horario) | `found` (campos), `inferred` (semántica) |
| `Message` **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` | `PXT` | ids de agrupación de álbum; la UI de álbum existía antes | `found` |
| **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | `C0257DAw` | metadatos de streaming de respuesta GenAI (`inferred`) | `found` (campos), host `unknown` (U24) |
| **22** `senderDeviceId` (uint32) | `C0488PYn` | host no resuelto | `found`, host `unknown` (U24) |
| Estado de Agent / Hatch: **20** `agentStateRootKey` (bytes), **9** `admissionRefusalReason`, **10** `agentStateRootStatus`, **4** `activationVariant`, **4** `handoffSkip`, **6** `sentByAgentPairingId` | `C0477PYc`, `C0479PYe`, `D83`, `PWQ`, `C28Y` | raíz de estado del agente y mensajes de admisión (`inferred`) | `found` (campos) |
| Perfil de handshake / autenticación: **12** `serverAuthProfile`, **6** `altKey`, **8** `certificateProfile`, **4** `offeredSuite` | `C1lg`, `C28Z`, `C0170D7k` | solo nombres | `found` (campos), rol `unknown` |
| Llamadas con gafas inteligentes: `Call` **19** `hfpGatewayMac`, **20** `hfpCompanionMac`; **16/17** las mismas MAC en `DAM`; **7** `hostRestoresCamera` (`D9N`); **14** `calleeIdType` (`DAB`); **3** `predefinedCallId` (`D6I`); **12** `phoneOffline` (`PXH`) | según lo listado | motor de llamadas de wearable | `found` |
| **70** `unreadReplyToMyMessageCount` (`C0241DAd`), **7** `isGroup` (`C0448PWz`), **4** `channelsFolder` (`C0171D7l`), **3** `sortOrder` (`PW4`) | según lo listado | contadores y flags; no se halló UI oculta para el contador | `found` |

Los ids ofuscados rotan por build: los ids anteriores solo son válidos para 2.27.2.2 y no deben emparejarse con ids de 49.6 salvo mediante el diff de firmas.

### 5.4 Bibliotecas nativas (84 a 89: 63 cambiadas, 20 idénticas, 6 nuevas, 1 eliminada)

Veredictos: 20 idénticas, 33 solo recompilación, 26 cambio menor, 4 sustancial, 6 nuevas (`found` para diffs de ELF, `nm` y `strings`, `inferred` para el emparejamiento a nivel de función). Detalle por biblioteca: `WA_NATIVE_LIBS.md` sección 3.

| Cambio | Bibliotecas |
|---|---|
| Sustancial | `libar-bundle5.so` (cerca de 24% más pequeña, código de cámara/IGLU movido fuera), `librust.so` (verificador de atestación hatch eliminado, API JNI Shortcake initiator/PQ-v3 con AAD binding, 538 a 498 exports), `libwasafe.so` (12,960 a 21,608 B; el stub `WASafeSignalsPrepare` pasó a ser un sondeo de VM/emulador), `libwhatsappmerged.so` (perfil híbrido Noise PQ, etiquetas noise-auth de hatch v1 a v2, verificador SEV e interfaz de chip-allowlist) |
| Nuevas | `libar-bundle6.so`, `libar-bundle7.so`, `libavif_utils_wa.so`, `libdgw-tigon-service.so`, `libmlock.so`, `libtranscription_executorch.so` |
| Eliminada | `libwa_sandboxed_gifimage.so` (motivo desconocido, U15); `libfb_sqlite_3530200.so` y `libminscompiler-jni.so` ya no estaban en 49.6 |
| Toolchain | muchas bibliotecas ganaron un `.note.gnu.property` AArch64 BTI/PAC y stubs PLT `bti c` (contadas como solo recompilación) |
| Actualizaciones de bibliotecas incluidas | {fmt} v9 a v12 (`libar-bundle3`, `libar-bundle4`, `libctsmarttrim-frame-based-native`, `libgraphicsengine-arengineservices-whatsappservicehost-native`), núcleo dav1d 1.5.1, Yoga CSS grid |

Las bibliotecas nativas de Business en 2.27.2.2 están empaquetadas en el superpack y no se descomprimieron (U13).

### 5.5 Business en 2.27.2.2

| Elemento | Valor | Nivel |
|---|---|---|
| Componentes del manifest | consumer 1123, Business 1305; solo Business 306, solo consumer 124 | `found` |
| Ops GraphQL persistidas (todos los assets) | consumer 587, Business 793; solo Business 234, solo consumer 28 | `found` |
| Códigos AB leídos vía `A1J` | consumer 4548, Business 4796; compartidos 4250, solo Business 546, solo consumer 298 | `found` (códigos), `inferred` (nombres del catálogo 2.26.35.8) |
| Tablas de defaults AB compiladas | idénticas para cada código salvo 45720 (solo consumer, int 20, sin lector encontrado) | `found` |
| Superficie de desarrollo solo Business | `DevSettingsActivity` de React Native (`exported=false`, sin launcher, bundle cargado desde assets) | `found` |
| Asset `mex` de Business vs consumer | idénticos byte a byte en 49.5; no re-comparados en 2.27.2.2 (U14) | `found` / `unknown` |

---

## 6. Hechos de build, firma y canal entre versiones

`apksigner verify` se volvió a ejecutar aquí sobre el `base.apk` consumer y Business de 2.27.2.2; la columna de 48.10 es la verificación anterior del research archive.

| Hecho | 2.26.48.10 consumer | 2.27.2.2 consumer | 2.27.2.2 Business | Nivel |
|---|---|---|---|---|
| Esquemas verificados | v1, v2, v3, v3.1 true; v4 false | igual | igual | `found` |
| Firmante, SDK 33+ | `CN=WhatsApp LLC`, cert SHA-256 `fb920d38...f4a6c2` | igual | igual | `found` |
| Firmante, SDK 24-32 (linaje v3) | `CN=Brian Acton`, cert SHA-256 `3987d043...5d44` | igual | igual | `found` |
| Source stamp de Google | cert SHA-256 `3257d599...bd6d` | igual | igual | `found` |
| Debuggable / `testOnly` / códigos secretos del marcador | n/a | false / ninguno / ninguno | false / ninguno / ninguno | `found` |
| Canal de release | n/a | `release_channel=beta`, `app_build=beta`, Acerca de muestra "Version 2.27.2.2 (Beta)" | igual | `found` |
| Hora de build compilada / expiración | n/a | 2026-12-16 06:05:08 UTC / 2027-02-01 06:05:08 UTC (47 días) | expiración 06:06:54 UTC (+106 s) | `found` |
| Prioridad de expiración | n/a | pref `software_forced_expiration`, luego `client_expiration_time`, luego constante compilada; el servidor puede forzarla vía razón de login 405 | igual | `found` |
| Opt-in de acceso anticipado | n/a | fila de Settings controlada por AB 22039 (por defecto false); grupo Oxygen `wa_public_beta` | stubbed | `found` |

- Sin cambio de firma entre 48.10 y 2.27.2.2 (`found`). Los certificados de 41.6, 45.10, 47.6 y 49.6 no se verificaron (U21).
- Frente a 2.25.20.83 (`app_build=release`), cuya expiración era base + (90 + k) días con jitter por número de teléfono, 2.27.2.2 tiene una única constante de 47 días tras la hora de build (`found`, aritmética); la lectura de canal beta es `inferred`.
- El diálogo de build expirada siempre incluye un botón "Leave Testing Program" (`https://play.google.com/apps/testing/<package>`); el código es compartido con 2.25.20.83, por lo que no prueba un track beta de Play (`found`).
- La verificación del instalador de Play (`getInstallerPackageName` igual a `com.android.vending`) alimenta el instalador de módulos on-demand; el comportamiento de builds sideloaded es `inferred`.

---

## 7. Afirmaciones reemplazadas y corregidas

| Afirmación anterior | Etiqueta de versión | Corrección | Dónde |
|---|---|---|---|
| `hatch/cvm` es una bóveda de tarjeta virtual protegida por PIN | resumen `features.md` de 45.10 | CVM es recuperación de identidad de dispositivo / atestación de chip con un PAKE OPAQUE; sin campo de tarjeta | research archive `deep-hatch-cvm.md` |
| Nuevo mensaje proto `BwaInfo` | diff de proto de 45.10 | etiqueta errónea del matcher; es el campo 13 de `peerDataOperationRequestMessage` | verificado a mano, `found` |
| Tema de chat vinculado a `BwaInfo` | `features.md` de 45.10 | referencia cruzada eliminada; no relacionado | research archive `features.md` sección 6 |
| Meta Saves y las solicitudes de conexión son MEX simple | primera pasada de 41.6 | seis consultas persistidas de FOA sobre el puente WAFFLE | research archive `deep/meta-saves-and-connections.md` |
| `fileSize` y `thumbnail` son campos de media de chat | diff de proto de 41.6 | campos de contexto de agente de Meta AI | research archive `deep/media-and-creation.md` |
| `StickerMessage.audio` es una adición de 41.6 | 41.6 | el oneof ya existía en 38.10 | research archive `deep/media-and-creation.md` |
| `p2ppills` pertenece a pagos | primera pasada de 41.6 | reserva de citas | research archive `deep/payments.md` |
| Private Search es solo nativo/TEE | `features.md` de 45.10 | el envío de la consulta es un mensaje simple de bot-chat; solo el cómputo PSI es nativo | research archive `deep/private-search-ui.md` |
| Los 44 paquetes eliminados son borrados | 45.10 | al menos 3 son fusiones R8 | research archive `features.md` sección de eliminados |
| Los conteos de mensajes proto en 47.6 y 48.10 reflejan cambio real | 47.6, 48.10 | artefactos de huecos de descompilación | research archive `NOTE.md` por build |

---

## 8. Enlaces cruzados

| Tema | Informe |
|---|---|
| Todos los `doc_id` y las tablas 49.6 a 2.27.2.2 | `WA_GRAPHQL_MEX_IDS.md` |
| Roles por biblioteca y deltas de 2.27.2.2 | `WA_NATIVE_LIBS.md` |
| Funcionalidades beta, debug, de desarrollador y ocultas de 2.27.2.2 | `WA_DEV_BETA_FEATURES.md` |
| Agente Hatch/Muse, CVM/Vesta, transporte de VM | `WA_HATCH_MUSE.md` |
| Superficie de la app Business | `WA_BUSINESS_APP.md` |
| Usernames y privacidad del número de teléfono | `WA_USERNAME.md` |
| Canales (migración, programación, conteo de estrellas) | `WA_CHANNELS_NEWSLETTERS.md` |
| Events v2 | `WA_EVENTS.md` |
| Historial de grupo, comunidades, aprobación de ingreso | `WA_GROUP_HISTORY.md`, `WA_GROUPS_AND_COMMUNITIES.md` |
| Cuentas de organización | `WA_ORG_ACCOUNTS.md` |
| Consentimiento de adolescentes | `WA_TEEN_ACCOUNTS.md` |
| Apelación de ban y RPCs de reporte de spam | `WA_BAN_SYSTEM_DEEP_EN.md`, `WA_REPORTING.md` |
| Wire de bot-chat de Meta AI, envío de Private Search | `WA_META_AI.md` |
| Acciones de app-state (`SyncActionValue` 98-105) | `WA_APPSTATE_SYNC.md` |
| Integridad del cliente, WAFFLE, `libwasafe` | `WA_CLIENT_INTEGRITY.md` |
| Pagos, Pix, UPI, IAP | `WA_PAYMENTS.md` |
| Telemetría WAM | `WA_WAM_ANALYTICS.md` |
| Grupos de interop | `WA_INTEROP.md` |
| Stickers | `WA_STICKERS.md` |
| Encuestas | `WA_POLLS.md` |
| Subida de media del tema de chat | `WA_MEDIA_UPLOAD.md` |

---

## 9. Notas / límites

- Solo análisis estático (smali de apktool, assets, `apksigner`, `nm`, `strings`). Ninguna fila es `tested`; nada aquí es observación de tráfico.
- Los ids ofuscados (`PXV`, `DKo`, `L8f`) rotan por build y solo son válidos para la versión etiquetada junto a ellos.
- La versión de cabecera 2.27.2.2 refleja las partes re-verificadas aquí (firma, `apktool.yml`, conteos de ops de assets). Las secciones más antiguas llevan su etiqueta de build y se tomaron de la evidencia del research archive sin re-derivarlas; notas profundas como `acp2Setting` = 64 no se reabrieron contra un APK.
- Los veredictos a nivel de función de las bibliotecas nativas provienen de emparejamiento por huellas (tamaño, callees, strings) y sobrestiman el cambio real; los hechos a nivel de ELF son `found`.
- Las filas de funcionalidades de 2.27.2.2 describen código y defaults compilados, no el despliegue. El valor en servidor de cada AB prop por cuenta es `unknown`.
- El nivel `found` para números provenientes del research archive significa que el research archive lo registró como found; este informe no lo re-derivó.

### 9.1 Elementos desconocidos / no verificados

| # | Elemento | Por qué sigue abierto |
|---|---|---|
| U1 | versionCode, firma y canal de release de 41.6, 45.10, 47.6 | no registrados en el research archive; APKs reemplazados |
| U2 | Builds 2.26.42.x a 2.26.44.x y 2.26.46.x | nunca analizadas; los diffs 41.6 a 45.10 y 45.10 a 47.6 las abarcan |
| U3 | Atribución de build 38.10 a 41.6 | APK de 38.10 no está en disco; `inferred` a partir de evidencia commiteada |
| U4 | Diff de componentes del manifest y `strings.xml` 41.6 a 45.10 | no sobrevive manifest ni recursos de 41.6 |
| U5 | Diff de paquetes/manifest/strings 45.10 a 49.6 y 49.6 a 2.27.2.2 | no ejecutado; las filas de funcionalidades de 2.27.2.2 provienen del barrido dev/beta, no de un diff de paquetes |
| U6 | Eliminado-vs-movido para unos 39 de 44 paquetes eliminados (incl. `infra/push/adm`, `metaai/threads`, `aihub/metaai/product/*`) | no se hizo correlación con sucesores |
| U7 | Atribución de +28 mensajes y +164 campos (41.6 a 45.10); cuatro nombres faltantes; `AudienceType` | ruido de ofuscación, límites del extractor |
| U8 | Emparejamiento id-nombre de WAM `sg_*` (96 ids) | discrepancia de conteo 97 vs 92 |
| U9 | Ausencia de `deprecated_lid_session` en 45.10 | handler de stanza-extension no descompilado |
| U10 | Si el path wire legado `FMessageStopGeneration` es código muerto | clase inalcanzable según la info de debug |
| U11 | Campo host de `Message` que lleva el wallpaper del tema de chat | no fijado |
| U12 | Primitiva wire para renombrar encuestas y eliminar opciones | dispatcher de clics sin resolver |
| U13 | Bibliotecas nativas de Business 2.27.2.2 | superpack no descomprimido |
| U14 | Asset `mex` de Business en 2.27.2.2 vs consumer | comparado solo en 49.5; otros assets de Business no comparados |
| U15 | Por qué salió `libwa_sandboxed_gifimage.so` | no se identificó sucesor |
| U16 | Por qué salió `ImagineSpotlightMutation` | renombre, fusión o traslado al servidor sin determinar |
| U17 | Call site de `GroupRevokeAddRequests` | ningún hit de `const-string` |
| U18 | Estado de despliegue en servidor de todas las funcionalidades ocultas de 2.27.2.2 | solo estático |
| U19 | Delta de bibliotecas 47.5 (85 bibliotecas) a 49.6 (84 bibliotecas) | no desglosado |
| U20 | Diff directo de proto 45.10 a 49.6 | los conteos de 47.6 y 48.10 son artefactos; no se afirma delta encadenado |
| U21 | Certificado de firma de 41.6, 45.10, 47.6, 49.6 | solo 48.10 (research archive) y 2.27.2.2 (este informe) verificados |
| U22 | Proto de Business en 2.26.45.7 | no se construyó esquema de Business en ese momento |
| U23 | Novedad del paquete de UI de AI Stickers y Group Muse frente a 49.6 | solo se compararon las ops |
| U24 | Nombres de clase host de los campos proto 46-48 y 22 de 2.27.2.2 | no resueltos en smali |
