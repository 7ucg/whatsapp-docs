<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-10-17
**Alcance:** Internals de Meta AI — JIDs, enrutamiento, campos proto, solicitudes de metadatos Hatch, renderizado de respuestas, por qué falla Baileys, fix

---

## 1. Qué es Meta AI (técnicamente)

Meta AI es un contacto bot direccionado por JIDs de bot especiales (servidor `bot`), con campos proto específicos de bot en los tipos de mensaje normales y un canal de solicitud JSON separado ("metadatos Hatch") transportado en un `ProtocolMessage`. Todas las afirmaciones son análisis estático del APK decompilado. Tier: **found** = leído en código, **inferred** = deducido del código, **unknown** = no resuelto.

Los nombres en este reporte que estaban obfuscados en 2.26.26.4 (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`) fueron re-resueltos a partir de anclas estables; no existen bajo esos nombres en 2.26.41.6.

Nota de 2.27.2.2: los ids obfuscados rotaron de nuevo. Este reporte conserva sus ids de 2.26.41.6; cada id re-resuelto para 2.27.2.2 está listado en 13.1 y etiquetado en línea. La versión del encabezado no se sube: las secciones no re-verificadas contra 2.27.2.2 están listadas en 13.6.

| Entidad | Nombre en 2.26.41.6 | Rol |
|--------|----------------|------|
| BotJid | `C24770wv` | Clase JID, servidor `"bot"`, tipo 26, cadena numérica de 1-20 caracteres, sin cero inicial |
| Constantes de JID de bot | `AbstractC34361Xw` | Constantes y conjuntos de Hatch / Fallback / LID |
| Mapeo de JID | `AbstractC24760wu` | Mapeo bot ↔ LID, conversión del destino saliente |
| Gating | `C39311it` | Gating de feature-flag por JID (`A0E(Jid)`) |
| Gestor de solicitudes Hatch | `HF1` (`HatchMetadataRequestManager`) | Solicitudes JSON, mapa de pendientes |
| Constructor proto Hatch | `Hf6` | Construye `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | contiene `botMetadata` |
| BotMetadata | `C30615DTj` | metadatos de bot por mensaje |
| Registro de perfil de bot | `C199348dm` | nombre, descripción, cadena de ID de persona, thumb |

---

## 2. JIDs de Meta AI

### 2.1 JIDs encontrados en el código

| Constante | Clase | Rol | Tier |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) vía `AbstractC34361Xw.A00` | **Hatch**, primario. Perfil por defecto construido en `C223219iv` a partir del payload del flag **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) vía `AbstractC34361Xw.A01` | Fallback. Gateado por el flag 27083 (cambiado en 2.27.2.2: sin gate de flag, `X/0wi.A0g` devuelve true para él; ver 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (servidor `"lid"`) vía `AbstractC34361Xw.A02` | Contraparte LID de `…698` | found |
| `1807055946647696` | ninguna | Manus (legacy en 2.26.26.4): **no presente** en 2.26.41.6 (sigue sin coincidencia literal en `smali*`/`assets` de 2.27.2.2) | found (ausente) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), más `A01` = `DeviceJid` dispositivo 0 | JID de servidor de bot usado como destino de sesión/dispositivo para un "envelope de bot" (el handler de sincronización CoEx v2 `C53148Nnt` encripta el payload de sincronización a su dispositivo primario, log `coexv2 attached bot envelope`), añadido a los conjuntos de dispositivos destinatarios (`C12M`), y tratado como remitente bot en el manejo de recibos de reintento (`C33020EaI`). No es una persona de chat | found (uso); propósito más allá de eso inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID del registro de perfil "Meta AI" por defecto incorporado (`C9i5.A00`: nombre `Meta AI`, texto de introducción por defecto). Miembro de la prueba de JID de bot `AbstractC24760wu.A07` junto con la fila siguiente | found |
| `867051314767696555` | `AbstractC24760wu.A01` (conjunto singleton, `C24770wv`) | Segundo miembro de la prueba `A07` de JID de bot (`A07(jid)` = `C24770wv` igual a `…135992` o en este conjunto); `A07` alimenta `AbstractC199328dk.A00` (un predicado de clase JID). El propósito adicional no está resuelto | found (uso), propósito desconocido |
| `17015557208` | `AbstractC24760wu.A04` | Cadena de usuario telefónico. `A04(jid)` es verdadero para el LID `165332417282214` o para este usuario telefónico; usado junto con `A03` (cualquier JID de bot `C24770wv`, o PN en los rangos 13135550000-13135559999 / 13165550000-13165550099) en `E76.A00` (clase 10 vs 1) y en el predicado de elegibilidad `C736539v.ARO`. Se lee como la identidad PN de Meta AI; qué hacen con eso esos dos consumidores no está resuelto | found (uso), propósito desconocido |

Conjuntos en `AbstractC34361Xw`: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; mapa `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: misma forma en `X/1w7`, `A05` contiene las dos cadenas de usuario; los ids de 2.27.2.2 de las otras filas de JID están en 13.1, más un JID nuevo `1273596044787272`, 13.2.)

Tipo de JID: el reporte de 2.26.26.4 listaba los cuatro como `@s.whatsapp.net`. En 2.26.41.6 los JIDs de bot son `C24770wv` con `getServer() = "bot"`; el de grupo/LID es `C14080dr` con servidor `"lid"`. No `s.whatsapp.net` (found).

Tabla de número de teléfono a FBID de bot: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, alrededor de 200 entradas, p. ej. `13135550002 → 867051314767696`). Usada por `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 Conversión de enrutamiento

```java
// AbstractC24760wu.A01  (getRemoteTargetJidForOutgoingMessage)
if (A08(jid))   // LID jid with user 165332417282214
    return new C24770wv("1807055946647698");
else            // phone jid
    return C0DZ.A08((UserJid) jid);   // PN -> bot JID via AbstractC199338dl table

// AbstractC24760wu.A00
if (jid is bot "1807055946647698") return new C14080dr("165332417282214");  // bot -> LID
if (jid is bot)                      return C0DZ.A07(userJid);              // bot -> phone jid
```

Found: el JID de bot `…698` ↔ LID `165332417282214`; los contactos bot con número de teléfono se mapean a JIDs de bot. El método afirma "needs FBID migration" (found).

### 2.3 El sufijo `$1`: cambiado

El reporte de 2.26.26.4 ubicaba el `$1` en el JID de enrutamiento ("formato de cable", `C1A2.A00()/A01()`). No encontrado en 2.26.41.6:
- Ninguna función de enrutamiento añade `$1` a un JID. La conversión de 2.2 produce JIDs de bot planos.
- `$1` se añade a la cadena de ID de persona almacenada en el registro de perfil de bot: `C24121Ab2` hace `personaIdString = botFbid + "$1"`; `C223219iv` codifica directamente `"1807055946647697$1"` para el perfil por defecto de Hatch (found).
- Esa cadena (`C199348dm.A0A`) es lo que `C33473Ehf.A0G` escribe en `BotMetadata.personaId` (found).

Así que `$1` pertenece al ID de persona, no al JID de destino.

### 2.4 Detección isMetaAI

```java
// C39311it
boolean A02() {                       // Hatch
  if (!BRD() || capability("ai_hatch_integration_enabled")) return flag(26189);
  return false;
}
boolean A0E(Jid jid) {
  if (jid == HATCH_697)                 return A02();
  if (jid == FALLBACK_698 || jid == LID_165332417282214) {
    if (!BRD() || capability("ai_maiba_wass_migration_receiving_enabled")) return flag(27083);
  }
  return false;
}
```

La rama de Manus (flag 25119) desapareció. El significado de `BRD()` y de la búsqueda de capability (`C09L.A04`) no está resuelto (unknown).

Cambiado en 2.27.2.2 (found): el gate por JID es `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (primero se comprueba la cadena de capability `ai_hatch_integration_enabled`, luego la prop **26189** = `0x664d`, como antes). Fallback `…698` y el LID `165332417282214` → `true` sin búsqueda de flag ni de capability; la condición de 2.26.41.6 `ai_maiba_wass_migration_receiving_enabled` / 27083 no está en este método. `ai_maiba_wass_migration_receiving_enabled` se añade incondicionalmente a la lista de cadenas de features (`X/Pef`).

---

## 3. Feature Flags

| ID de Flag | Uso en 2.26.41.6 | Tier |
|---------|------------------|------|
| **25119** | Aparece solo en tablas de flags (`C06510El`, por defecto `false` en `C08J`). No se encontró lector. El nombre antiguo `ai_bot_integration_enabled` no se encontró como cadena (2.27.2.2: sigue solo en tablas, sin coincidencia de cadena) | found |
| **26189** | Gate de Hatch en `C39311it.A02()`. Por defecto `false` (`C08J`) (2.27.2.2: el gate es `X/0wi.A07()`, misma prop `0x664d`) | found |
| **27083** | Gate de Fallback / LID en `C39311it.A0E()`. Por defecto `false` (cambiado en 2.27.2.2: solo en tablas, sin lector; el gate ya no lo usa, ver 2.4) | found |
| **26190** | Configuración JSON (`name`, `description`, `profile_thumb`) para el perfil Hatch por defecto, leída en `C223219iv` (2.27.2.2: leída en `X/389`, que también codifica directamente `1807055946647697$1`) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. Cuando es verdadero, se anuncia a Hatch la capability `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) (ver 5); `A05` también gatea la telemetría/UI de conectores (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: nombre `ai_hatch_connectors_enabled`, gate `X/0wi.A0E()`, ver 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. Anuncia `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77); también gatea la disponibilidad de conectores (`AbstractC26695Bhv`) (2.27.2.2: nombre `ai_hatch_secure_credentials_enabled`, gate `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. Anuncia `HATCH_ARTIFACT_CARD_ENABLED` (79); también leído por `HatchSpacesSync` y `C7WL` (2.27.2.2: nombre `ai_hatch_space_enabled`, gate `X/0wi.A0a()`) | found |

Las cadenas `ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` no son nombres de flags. Son entradas de una lista de cadenas de features construida a partir de los flags 26189 / 27083 en `C25056AqU` (junto con `username_supported`, `post_status_in_companion`, ...); `ai_fbid_migration_receiving_enabled` se añade incondicionalmente. El destinatario y el propósito de la lista no fueron verificados.

---

## 4. Campos Proto

### 4.1 Message (`C30628DTw`) de nivel superior

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (campo único `message` = 1) | Mensaje saliente envuelto para el bot; establecido en `F2K`, `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | Tarea de bot |
| `botForwardedMessage` | **104** | `BD2` | Envuelve un mensaje que contiene `richResponseMessage`; establecido en `F3E` |
| `richResponseMessage` | **97** | `DSY` | Respuesta de AI. Campos: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: clase `C7wZ`, mismo número 97; también se declara `contextInfo` **4**, y `field1` = enum `AIRichResponseMessageType`, valores no recuperados) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Presente |
| `botGroupParticipantMessage` | **137** | `BD2` | Presente |
| `messageContextInfo` | **35** | `C30624DTs` | Lleva `botMetadata` |
| `protocolMessage` | **12** | `BD3` | Lleva `aiMetadataOperation` (31) |

El campo **77** es `commentMessage`, no `richResponseMessage` (el reporte de 2.26.26.4 tenía 77; incorrecto para esta build, y consistente con la investigación separada sobre richResponseMessage: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 y `ProtocolMessage.aiMetadataOperation` 31 re-leídos en el proto de 2.27.2.2; `botInvokeMessage` etc. son `FutureProofMessage` (campo único `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), no ContextInfo

El reporte de 2.26.26.4 listaba estos como campos de ContextInfo. En 2.26.41.6 están en `WebMessageInfo`:

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | Establecido en `C34385EwW` a partir de `C0DZ.A09(userJid)` (usuario del dispositivo primario del invocador) |
| `isSupportAiMessage` | **70** | bool | Establecido en `C34378EwP.C57` cuando el mensaje tiene el bit de flag `268435456` y pasa una comprobación; leído de vuelta en `C59`. Junto con `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | repeated message | Citaciones |
| `botTargetId` | **73** | string | Sin escritor en el cliente: `botTargetId_` solo aparece como el valor por defecto del constructor y en la tabla de esquema de `C30626DTu`, nunca asignado en ningún otro lugar (grep del código fuente completo) |
| `agentId` | **47** | string | Presente, no analizado |

2.27.2.2: los mismos números y tipos están en `DAr` (`WebMessageInfo`: `key` 1, `message` 2) en el proto de 2.27.2.2; `agentId` 47 y `is1PBizBotMessage` 56 también están ahí (found). Si y cómo estos campos de WebMessageInfo aparecen en el wire no está verificado (unknown). La afirmación de "`true` para todos los mensajes de Meta AI" no está respaldada: se establece por flag de mensaje, no incondicionalmente.

### 4.3 MessageContextInfo (`C30624DTs`)

| Campo | Número | Tipo |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Campo | Número | Tipo | Uso |
|-------|--------|------|-----|
| `personaId` | **2** | string | Del registro de perfil de bot (`C199348dm.A0A`), p. ej. `1807055946647697$1`. No un `"meta_ai"` fijo |
| `pluginMetadata` | **3** | `DTL` | Configuración de plugin |
| `invokerJid` | **5** | string | Invocador |
| `aiConversationContext` | **20** | bytes | Estado de la conversación |
| `botResponseId` | **26** | string | ID de respuesta |

Otros campos presentes (nombres de `*_FIELD_NUMBER`, tipos no leídos): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Añadidos después de esta lista (proto de 2.27.2.2, `C0257DAw`, found): `interjectionMetadata` 45 (ya en 2.26.49.6; primera versión no comprobada), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (enum `DdE`, valores no recuperados). 46-48 son nuevos desde 2.26.49.6; el build Business ganó los mismos tres. El significado de `streamPhase` y el comportamiento del servidor de `morePartsExpected` son unknown; un vínculo con respuestas enriquecidas en streaming es inferred solo a partir de los nombres. Los campos 2, 3, 5, 20, 26 conservan números y tipos en 2.27.2.2.

`personaId` se rellena en `C33473Ehf.A0G`; retorna temprano si el perfil no tiene cadena de persona.

### 4.5 PluginMetadata (`DTL`)

| Campo | Número | Tipo | Valor |
|-------|--------|------|-------|
| `provider` | **1** | int32 | ID del proveedor |
| `pluginType` | **2** | enum `C4E0` | Ver abajo |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

Cambiado en 2.27.2.2 (found, smali `X/D9x`, enums `X/Dbp`, `X/2AW`): el campo 2 `pluginType` (y `parentPluginType` 11) se verifica contra un enum con solo `REELS` = 1 y `SEARCH` = 2; el campo 1 `provider` es el enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}, no un int32 libre. El mensaje también tiene `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9. La lista de 18 valores de abajo por tanto no es válida para `pluginType`: se descarta el vínculo entre esa lista y este campo (el research archive traza esos nombres a un enum distinto). Se conserva como la lectura de 2.26.41.6:

Constantes de `C4E0` (valor = ordinal del constructor; que sea igual al número proto es inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. Los valores antiguos 8/9/15 no cambiaron; el enum es más grande. (Superado por el párrafo de 2.27.2.2 de arriba.)

### 4.6 Oneof de acción (`C61331Rfl`, enum de caso `EnumC61601RkN`)

| Número | Caso | Tier |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

Esto es un oneof de campos de acción, no un enum de valor plano. Dónde está embebido no fue trazado (unknown). 2.27.2.2: los cuatro nombres siguen presentes (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` en `X/Xvt` y `X/Y9C`, `ACTION_NOT_SET` en `X/Y9C`); números no re-leídos.

### 4.7 Operación de metadatos de AI (transporte Hatch)

| Mensaje | Campo | Número | Tipo |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

Forma cambiada en 2.27.2.2 (found, proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` es ahora un oneof `operation` { `C7wA` = 1 }, `C7wA` un oneof `event` { `C8G6` (enum de tipo) = 1, `C7w4` = 2 }; el nombre de 2.26.41.6 `serverEvent` no se recupera (el extractor muestra `operation__1`/`event__1`/`event__2`).

---

## 5. Protocolo de solicitud (metadatos Hatch)

Las solicitudes son construidas por `HF1` (`HatchMetadataRequestManager`), clase corrutina `HatchMetadataRequestManager$sendRequest$2`. El envelope JSON difiere de 2.26.26.4: `method` y `params` están anidados bajo `payload`. 2.27.2.2: el gestor es el `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` no obfuscado (smali_classes12); los literales del envelope `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` se reconfirman (constructor `X/O4A`).

```json
{
  "version": 1,
  "type": "req",
  "payload": {
    "method": "<method_name>",
    "params": { },
    "accepts_encoding": ["gzip"]
  }
}
```

`params` y `accepts_encoding` son opcionales (found). El ID de solicitud no está en el JSON; es `BB2.requestId` (una cadena aleatoria de `C20F.A0x()`).

Ruta de envío (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Solicitudes pendientes: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) y `HF1.A03` (requestId → `GuR`). Ambas se limpian en `finally` (cambiado en 2.27.2.2: siguen existiendo dos `ConcurrentHashMap` `A03` (→ estado por solicitud `X/NQx`) y `A04` (→ entrada pendiente `X/0P3`), pero la compleción establece el flag de `NQx` y elimina solo de `A04`; no se encontró `remove` sobre `A03`, la eliminación en otro lugar es desconocida). El reporte de 2.26.26.4 nombraba solo un mapa `A02`.
- Timeout: retorna `GDB.A00` y registra `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: esa cadena de log está en `X/OvH`).
- El entero `138` pasado a `C37393GKy` no está resuelto (unknown).
- El transporte es `ProtocolMessage.aiMetadataOperation` (campo 31), no un mensaje de chat plano (cambiado).
- El paquete `com.whatsapp.bot.infra.message.aimetadata` contiene clases `Ideas*Wire` / `Idea*Wire` (found). Su relación con los nombres de método es solo inferred; los nombres de método no fueron enumerados.
- El lado de recepción que completa `A04` no fue trazado. Hacer coincidir una respuesta con `requestId` es inferred a partir del mapa `A04` y `BB2.requestId`. 2.27.2.2 añade el lado de decodificación (found, `X/OXp`): tipo de mensaje `res` con `status`, `method`, `error`, `error_code`, y tipo `event` con `name`, `ts_ms`, `seq`; un payload de más de 60000 bytes se descarta (log `payload over 60000 bytes; dropping`). Nombres de evento (enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. Si el límite de 60000 bytes y `gzip` son nuevos en 2.27.2.2 es unknown (sin comparación con 2.26.41.6).

**Afirmación de "sin namespace XMPP personalizado"**: no se vio manejo de `w:ai` / `wa:ai` en la ruta trazada; basado en ausencia, no re-verificado exhaustivamente.

**Anuncio de capabilities (found, `C33284Eea`; 2.27.2.2: constructor `X/DCv.CeM`, enum `X/2Aa`, ver 13.3):** cuando el destino es el JID Hatch `…697` (`AbstractC34361Xw.A00`) y un gate pasa, el cliente construye `DPJ` (campo enum repetido único `capabilities` = 1, valores `EnumC32144E2q`) y `C33473Ehf.A06` almacena eso en `BotMetadata.capabilityMetadata` (13) del mensaje saliente, junto con `BotMetadata.timezone` (8) = el ID de `TimeZone` del dispositivo. Capabilities añadidas por gate:

| Gate | Capability (número de enum) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| flag **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| flag **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| flag **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

Los números son el segundo argumento del constructor del enum; que sean iguales a números proto es inferred (los seis números re-leídos en `X/2Aa` de 2.27.2.2: 72, 76, 77, 78, 79, 81, sin cambios). El enum también lista capabilities de respuesta enriquecida (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**Ejemplos de solicitud (found, claves de `params` leídas en los call sites; el destino es el JID Hatch `…697` salvo que el call site use el JID de la conversación):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (cambiado en 2.27.2.2: literal `ideas.detail` no encontrado; las tarjetas de ideas se obtienen mediante `HatchIdeasApiImpl`/`HatchIdeasVmClient` con `GET /api/idea-cards?iconPalette=color` y `/api/idea-cards/<id>`; si ese transporte VM va por el canal de metadatos Hatch es unknown) |
| `ideas.execute` | construido en `HatchIdeasManager$execute$job$1` (claves no leídas); se adjunta un callback `onPart` (2.27.2.2: literal en `X/QzQ`, claves `selectedItems`, `ideaCardId`, `locale` en la misma clase; el rol de cada una no fue trazado) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire` serializado a JSON; se adjunta un callback `onPart` (cambiado en 2.27.2.2: no se encontró literal `ideas.complete_all` ni cadena `IdeasCompleteAllParamsWire`) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` solo cuando no está vacío) (2.27.2.2: `HatchApprovalDecider$decide$1` también escribe `credential_id`; cuándo se escribe no fue trazado) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

Forma de los bytes en `BB2.data` (forma found, valores de ejemplo):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding` se escribe solo cuando el `acceptsGzipResponse` del llamador es verdadero; `params` solo cuando no es nulo. El callback `onPart` se registra en `A03` solo cuando el llamador pasa uno.

**Mensaje de chat al bot (partes found):**
- El `Message` saliente se re-envuelve en `Message.botInvokeMessage` (`F2K`, `C33284Eea`), con el wrapper `BD2` conteniendo el mensaje en el campo 1. En `F2K` el envoltorio se omite (el mensaje se establece directamente) cuando `C13S.A00()` es falso, el `A10` del mensaje es falso, o el flag **10646** está activo (found). 2.27.2.2: la misma prueba triple está en `X/Emr` (`X/18n.A00()`, flag de mensaje `A11`, la prop `0x2996` = 10646 debe estar desactivada) justo antes de establecer `botInvokeMessage_`.
- `BotMetadata` es construido por `C33473Ehf.A0E` / `A0G`. `A0G` busca el registro de perfil para el JID de bot destino (`C199358dn.A06(userJid)`, cadena de persona `C199348dm.A0A`); si esa cadena está vacía el método retorna sin escribir metadatos de bot, de otro modo establece `personaId` (2) y, cuando está presente, `suggestedPromptMetadata` (4) y otros submensajes. La cadena de persona se almacena cuando se crea el registro de perfil (`C24121Ab2` construye `<id>$1`; `C223219iv` codifica directamente `1807055946647697$1` para Hatch; 2.27.2.2: el `1807055946647697$1` codificado directamente está en `X/389`, el constructor `C24121Ab2` no fue re-resuelto). Si `messageContextInfo` cae en el `Message` externo o en el mensaje dentro de `botInvokeMessage` no fue resuelto.
- `botMessageInvokerJid` / `isSupportAiMessage` se establecen en `WebMessageInfo` por hooks D36 (`C34385EwW`, `C34378EwP`).

---

## 6. Protocolo de respuesta

### 6.1 Transporte

No re-verificado como se afirmaba en 2.26.26.4 ("mensajes normales con bytes de `hatchMetadataSync`", clase `Azz`). Found: `hatchMetadataSync` vive en `C25754B9o` dentro de `ProtocolMessage.aiMetadataOperation`. Las respuestas de Hatch presumiblemente llegan de la misma manera y coinciden por `requestId` (inferred). Las solicitudes de Hatch son llamadas a métodos; no se muestra que sean la ruta de las respuestas de chat normales.

### 6.2 Streaming / chunks: no soportado como se describía

La tabla de 2.26.26.4 (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) como un único mecanismo de streaming de Meta AI no está soportada en 2.26.41.6:

| Campo | Dónde está en 2.26.41.6 |
|-------|--------------------------|
| `chunkOrder` | `C25834BCt` campo **7** (notificación de sincronización de historial, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) y `C25838BCy` campo **5** (sincronización de historial) |
| `isLastChunk` | `C55285Ou6` campo **8** (mensaje con `attestationBundles`, `teeModelConfig`, `violationSignal`; relacionado con TEE) |
| `streamingSidecar` | campo **18** en mensajes de imagen/video/audio (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | no encontrados como campos proto |

Re-verificación de 2.27.2.2 (found): `chunkOrder` sigue solo en `HistorySyncNotification` (7) y en un payload de sincronización de historial (`DAY`, 5); `isLastChunk` solo en `C0479PYe` (8); `streamingSidecar` 18 en mensajes de media; `clientStreaming`/`serverStreaming` no están en ningún mensaje proto de 2.27.2.2 (smali: solo `DescriptorProtos$MethodDescriptorProto`). Los nuevos `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) son los únicos campos de partes de respuesta cerca de este tema; su semántica es unknown (ver 4.4).

No se encontró reensamblaje de chunks de respuestas de Meta AI. Lo que existe para Hatch: `GuR(method, onPart)` — un callback `onPart` por solicitud (found); que transporte resultados parciales es inferred a partir del nombre.

### 6.3 Respuesta enriquecida (campo 97)

`richResponseMessage` (`DSY`) = campo **97** en `Message`. Existen clases de renderizado: `AiRichResponseFooterView` y `UnifiedResponseActionHandlerFactory` (paquete `com.whatsapp.conversationrow.botrichresponse`) (found). Citaciones: `WebMessageInfo.supportAiCitations` (72). Los tipos de contenido (imágenes, tablas, código) no fueron re-verificados aquí; ver la investigación separada sobre richResponseMessage.

### 6.4 Indicador de escritura

Saliente (found, `C199098dN.A01`, log `HandleMeComposing/handleComposing`): chat state XMPP estándar, sin namespace personalizado en el código leído.
- Caso plano (sin bot mencionado, o un JID de bot resuelto al por defecto): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Bot mencionado en el chat: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- Enviado a través de `C10140Tq.A0X` con tipo IQ int 4. (2.27.2.2: `X/Ar4` / `X/Ar5` llevan las cadenas de log `HandleMeComposing/...` y los literales `chatstate`, `composing`, `paused`, `to`, `media` con valores `audio` y `sticker`, y `bot` con atributo `jid`; el valor de media `sticker` no está en la descripción de 2.26.41.6. El handler entrante `C40511kx` no fue re-resuelto.)

Entrante (found, handler de stanza `C40511kx`): un `<chatstate>` con un hijo `composing` (opcional `media`) llama al callback de composing genérico con `from`/`participant`; `paused` llama al callback de paused. No se encontró ninguna rama específica de bot en este handler, así que un `composing` de JID de bot pasa por la misma ruta que cualquier contacto (inferred; no se observó un stanza de "escribiendo" de bot del lado del servidor). `BotMetadata.progressIndicatorMetadata` (12) y la capability `PROGRESS_INDICATOR` existen como un mecanismo de progreso dentro del mensaje separado (solo nombres, no trazado).

### 6.5 Sincronización de perfil de bot

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) programa `BotProfileForChatListWorker` en `A03()`: una solicitud de WorkManager etiquetada `BotProfileSyncManager` con `setBackoffCriteria(policy, 1, MINUTES)` y una restricción (tipo de valor no resuelto). El 1 minuto es un **backoff** de reintento, no un período (2.27.2.2: la llamada al constructor con `MINUTES` y `1` y la etiqueta `BotProfileSyncManager` están en `BotProfileSyncManagerImpl`; el método constructor está obfuscado, así que "backoff" se lee de la forma de la llamada, inferred). 2.27.2.2: `BotProfileForChatListWorker` omite un bot cuyo perfil en caché tiene menos de `0x5265c00` ms (24 h; log `bot profile is fresh`) (found). El "cada ~1 minuto" de 2.26.26.4 no está respaldado (cambiado). `A02(groupJid, userJid)` solicita un único perfil (`requestBotProfileResult`). No es parte de la sincronización normal del roster (sin cambios).

Registro de perfil `C199348dm`: tipo de bot (`C1XY`), jid, nombre de visualización (`A09`), descripción (`A07`), cadena de persona (`A0A`), thumbs, timestamp.

### 6.6 Cadenas de tipo de bot

`C718732k.A00(String)` mapea: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; cualquier otra cosa se convierte en `AnonymousClass399(str)`. Estas son etiquetas de tipo de bot (también usadas en filtros de UI), no valores de `BotMetadata.personaId` (found). 2.27.2.2: el mapeador (`X/3Kf`) también lista `group_muse`, `warp` y `caravan`; si existían en 2.26.41.6 no se comprobó (la lista de arriba se leyó allí).

---

## 7. Almacenamiento

- `MetaAiMemoryStore`: no hay clase con ese nombre en 2.26.41.6. El equivalente encontrado es una tabla `meta_ai_memory` creada por la clase de esquema `C23621AHm` (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, índice `meta_ai_memory_memory_content_index` en `memory_content`. Qué archivo de base de datos la contiene no está resuelto. (2.27.2.2: misma tabla, columnas e índice, clase de esquema ahora `X/CNw`; la pref de divulgación de llamada de voz `meta_ai_memory_disclosure_seen` está en `X/EXG`; `MemoryDeprecatedActivity` sigue presente.) Relacionado (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; el nombre dice deprecated), SharedPrefs `meta_ai_memory_disclosure_seen` (pantalla de diseño de llamada de voz, `C29434Cpx`), enums de capability `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), y `BotMetadata.memoryMetadata` (15).
- Clave de SharedPrefs `"meta_ai_forward_disclosure_seen"`: presente, booleana, leída en `C230589xr.A03` para `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: clave presente en `X/4sj` y en el bottom sheet (paquete ahora `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: presente en `com.whatsapp.metaai.incognito.infra` (found; sigue presente en 2.27.2.2).
- Almacenamiento separado de chats de Meta AI fuera de `msgstore.db` (2.26.26.4, no re-verificado): no se encontró clase de almacén de chat; `meta_ai_memory` solo contiene hechos de memoria, así que la afirmación no está ni respaldada ni refutada.

### 7.1 Private Search como un tipo de hilo de chat de bot (nuevo en 2.26.45.10, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` y el literal `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) siguen todos presentes. `PsiSearchManager` no es un nombre de archivo en 2.27.2.2 (era un id obfuscado, `LX/JjA`, no re-resuelto).

Clases nuevas (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Clase | Rol |
|-------|------|
| `PrivateSearchSessionManager` | Rastrea el único hilo de Private Search activo/más reciente; se niega a reanudar un hilo reemplazado por una búsqueda más nueva |
| `PrivateSearchThreadsManager` | Crea un hilo de bot de tipo `PRIVATE_SEARCH`; extiende `LX/1gu`, la misma base `BotThreadsManager` que `IncognitoAiThreadsManager` (arriba) ya usa |
| `PsiSearchManager` (obfuscado `LX/JjA`) | Posee el flujo de envío de consulta/seguimiento ("echo") |
| `PsiSearchDialogFragment` | UI de diálogo; un argumento `"kind"` de `"TURN_ON_PRIVATE_PROCESSING"` muestra el gate de opt-in de Private Processing en línea |
| `PsiSearchUnifiedResponseRenderer` | Renderiza la respuesta del bot |

Private Search está implementado como un tipo más de **hilo de chat de bot**, no una nueva primitiva de red. `PrivateSearchThreadsManager` llama al constructor de hilo de bot compartido `LX/1gv;->A00(LX/2p4, ...)` con un enum de 5 valores `LX/2p4`: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (cambiado en 2.27.2.2: el enum es `X/4Ra` y tiene un sexto valor `WARP_STANDALONE_CHAT`; los primeros cinco conservan sus ordinales). `PsiSearchManager` re-valida el tipo de un hilo contra este discriminador antes de enviar, rechazando una consulta en blanco o un hilo que no sea `PRIVATE_SEARCH`.

**Ruta de envío de consulta (found).** `PsiSearchManager.onEchoSelected` construye el mensaje saliente mediante la misma utilidad genérica de creación de mensajes que usan otros envíos de chat, `LX/D1D;->A05(...)`, y luego despacha el resultado a través de la cola ordinaria de mensajes salientes (`LX/JjA;->A0H:LX/0JB;->D2A`). No aparece ninguna llamada GraphQL/MEX/IQ en ninguna parte de esta ruta — es el mismo mecanismo de envoltura `botInvokeMessage` (campo 67) hacia el JID de bot documentado en §11 ("Mensaje de chat al bot"), reutilizado literalmente y no re-derivado aquí.

**Qué permanece nativo (referencia cruzada).** El pipeline de recuperación PSI/TEE que realmente responde la consulta — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (herramienta de cliente `wa_search`), `IplsdHandshakeExecutor`, respaldado por `libpsi.so`/`libxplat_psi.so` nativos — no cambia desde 2.26.41.6; nada de esto es tocado por las cinco clases arriba, que solo construyen el mensaje saliente y renderizan la respuesta. La superficie nativa `libpsi.so`/`libxplat_psi.so` en sí se re-deriva más abajo (§7.1a), no se deja a cargo del research archive.

#### 7.1a Superficie de biblioteca nativa PSI (referencia cruzada libpsi.so / libxplat_psi.so, 2.26.36.1, found)

**Corrección de terminología.** `PSI` aquí **no** es *Private Set Intersection* criptográfico. Los símbolos C++ desmangled se resuelven a `meta::gen_ai::psi::PSI` — un **índice semántico de mensajes en el dispositivo**: un modelo de embeddings más un modelo ranker separado (ambos ejecutados vía ExecuTorch) que indexa y recupera/rankea los propios mensajes del usuario localmente. Esta es la capa de recuperación en el dispositivo, estilo RAG, detrás de Meta-AI-sobre-tus-chats / Private Search (§7.1 arriba). Léase `psi` como *Personal/Private Semantic Index*, no intersección de conjuntos.

**`libxplat_psi.so` (found, API completa a partir de símbolos desmangled).** 28 métodos exportados, todos en la clase `meta::gen_ai::psi::PSI`:

| Grupo | Métodos |
|-------|---------|
| Construcción/config | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Embeddings | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Índice | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Recuperación/rank | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Metadatos del modelo | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (el runtime de ML en el dispositivo), más `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2` está protegido por concurrencia (cadena: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** Un wrapper JNI delgado, 101.576 bytes, que exporta solo `JNI_OnLoad`. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; reexporta la superficie idéntica `meta::gen_ai::psi::PSI::*` de arriba y reenvía cada llamada a `libxplat_psi.so`. Este es el punto de entrada nativo al que llama la capa Java/Kotlin `TeeClientToolOrchestrator`/`PsiSearchToolHandler`.

**Actualización de 2.27.2.2 (found, research archive `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` pesa 80.512 B (los 101.576 B de arriba pertenecen al extracto de 2.26.36.1; 80.168 B en 2.26.49.6), sigue con un único export `JNI_OnLoad`, los mismos 4 NEEDED, los mismos imports: solo recompilación. `libxplat_psi.so` pesa 189.320 B, sigue con 28 exports; NEEDED son 7 entradas (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; la lista de 4 de arriba es el estado de 2.26.36.1). Cambio menor: un helper de plegado de diacríticos latinos alimenta una comprobación de vocabulario WordPiece estilo BERT (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (propósito inferred). El cargador Java `com/meta/genai/psi/PSI` carga `libpsi`; `X/0EB` carga `libxplat_psi`.

**Evidencia.** Análisis estático con `nm -C`/`readelf` de ambos archivos `.so`, extracto de 2.26.36.1 (binario gitignored) — la API/propósito está **found** a partir de símbolos desmangled + cadenas; nada probado en runtime.

**Desconocido.** El formato del índice en disco, el algoritmo de ANN/recuperación, y las arquitecturas de los modelos de embedding/ranker son **unknown** — el modelo es un asset descargado y los cuerpos de función individuales no fueron decompilados (la API desmangled es la extensión de la documentación). No existe instrumentación en runtime (Frida u otra) de ninguno de los dos `.so`; nada de la API de arriba es `tested`, solo `found`.

**Veredicto de alcanzabilidad: envío alcanzable, valor inalcanzable.** El envío de inicio de búsqueda es alcanzable por un cliente de terceros exactamente en el mismo sentido en que ya lo es el chat de Meta AI (§8, §11) — nada nuevo que vencer. Lo que no es alcanzable es el valor real de preservación de privacidad de la función: la búsqueda PSI en el dispositivo sobre la base de datos de chat local y el round-trip del enclave atestado son nativos, y el `Message` saliente no lleva material PSI precomputado. Un cliente de terceros que envíe texto plano al JID de bot de Private Search obtendría lo que sea que el bot del lado del servidor hace con una consulta en texto plano sin PSI, no la semántica de búsqueda privada propia de WhatsApp (unknown, no verificado en ningún sentido).

### 7.2 Detención de generación movida fuera de la ruta de mensaje de cable (nuevo en 2.26.45.10)

La cadena de error `promptMessageKey` (presente desde 2.26.35.8, ligada a `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, tipo 26) tiene **cero coincidencias** en los 14 archivos DEX de 2.26.45.10 (found, escaneo exhaustivo de cadenas). El campo subyacente `extraJson_` todavía está declarado en `LX/DHC;` (la clase anfitriona de `ProtocolMessage`) pero solo se referencia dentro de la propia declaración de campo de esa clase y el array de reflexión — ningún getter, ninguna otra clase de la app lo lee (found). D8 eliminó por completo la información de depuración en esta build (cero nombres de archivo `DBG_SET_FILE` recuperables entre 34.255 métodos en `classes6.dex`), así que la clase obfuscada que antes respaldaba `FMessageStopGeneration` no pudo precisarse a partir de metadatos de depuración; las tres cadenas de nombre de archivo `.kt` para ella sobreviven solo como entradas huérfanas en el pool de cadenas, no como código alcanzable (found).

Encontrado en su lugar: una clase nueva, **no obfuscada**, `com/meta/metaai/stopgeneration/data/StopGenerationRepository` cuyo `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` dispara una mutación GraphQL Pando `MetaAIStopGenerationMutation` (op `xfb_genai_stop_generation`), con campos `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, validados por comprobaciones de nulidad genéricas sin clave de cadena (`LX/00m;->A09`) — sin texto de error estilo `promptMessageKey`.

Re-verificación de 2.27.2.2 (found): `StopGenerationRepository` y la op `xfb_genai_stop_generation` siguen ahí (literal `xfb_genai_stop_generation` en `X/9j9`; el nombre de la mutación en `X/8iz` y `X/9j9`); `promptMessageKey` tiene cero coincidencias en `smali*`/`assets`. El id persistido de `MetaAIStopGenerationMutation` = `25449755391321783` (schema `whatsapp`) está en `assets/whatsapp-android_client-persist.json` (found en un asset distribuido; nunca probado en un servidor en vivo). La capability `AI_STOP_GENERATION_ENABLED` (70) existe en el enum de capabilities (13.3).

Mejor explicación (**inferred**, no probada): la detención de generación se movió a esta mutación GraphQL para esta superficie, en lugar de que la antigua comprobación de mensaje de cable fuera renombrada en el sitio. Si la ruta legacy `protocolMessage`/tipo-26/`extraJson_` está ahora muerta, se mantiene por compatibilidad con clientes antiguos, o todavía es alcanzable desde algún llamador no trazado, es **unknown** — no se encontró ningún llamador en esta build, pero un escaneo estático de un solo DEX no puede probar su eliminación.

---

## 8. Por qué Baileys no obtiene respuesta

Todas las filas son **inferred**: comparación estática de los requisitos del cliente con una ruta de envío de terceros; sin prueba en vivo.

| Problema | Base en 2.26.41.6 | Tier |
|-------|--------------------|------|
| Tipo de JID destino incorrecto | Los JIDs de bot usan servidor `bot` (`C24770wv`), no `s.whatsapp.net`; los bots con número de teléfono se mapean mediante una tabla PN→FBID | found (clase JID), inferred (efecto) |
| `$1` en el JID de enrutamiento | No presente. `$1` está en la cadena de ID de persona | found |
| Falta el wrapper `botInvokeMessage` | El cliente envuelve el `Message` saliente en el campo 67 (`F2K`) | found, requisito inferred |
| Falta `messageContextInfo.botMetadata` | El cliente escribe `personaId`, `invokerJid`, etc. en él | found, requisito inferred |
| `personaId = "meta_ai"` | No es lo que envía el cliente; envía la cadena de persona del perfil (p. ej. `1807055946647697$1`) | found |
| Falta `aiConversationContext` | Campo 20 de `BotMetadata`; comportamiento en el primer turno desconocido | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | Campos de WebMessageInfo establecidos por hooks del cliente; requisito del servidor desconocido | unknown |
| `botTargetId` | Ningún escritor en el código del cliente | found |
| Respuesta no parseada | `richResponseMessage` es el campo 97 de `Message` | found |
| Reensamblaje de chunks | No soportado por la evidencia de 2.26.41.6 (ver 6.2) | found |

---

## 9. Verificación de firma de bot (autenticidad de contenido)

Separado de todo lo anterior: un mecanismo que permite al cliente **receptor** verificar que el contenido de `richResponseMessage` provino genuinamente del backend de AI de Meta, independientemente de quién relevó el mensaje. Los hallazgos estáticos abajo son `found` en el código de 2.26.41.6 (re-verificación de 2.27.2.2: 13.4); el resultado del replay en 9.4 es `tested` (en un cliente de la era 2.26.41.6, no repetido en 2.27.2.2) (en vivo, en la propia cuenta del autor — no interceptación de tráfico, un cliente legítimo componiendo y relevando su propio mensaje).

### 9.1 Ubicación en proto

`BotMetadata.verificationMetadata` — campo **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), tipo `DPC`/`BotSignatureVerificationMetadata` (el toString revela el nombre real): `proofs[]`, cada uno un `BotSignatureVerificationUseCaseProof` con `version` (int), `useCase` (enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (bytes repetidos, DER X.509).

### 9.2 Algoritmo de verificación

Clase `C33259EeB`, nombre interno `BotSignatureVerificationUtils` (a partir de cadenas de log; 2.27.2.2: `X/EJV` contiene las cadenas de verify/EdDSA, `X/EoQ` la orquestación y la búsqueda de modo):

1. **Validación de la cadena de certificados** de `certificateChain` contra un ancla de confianza, vía `HFg.A01(date, certs, true)`.
2. **Construcción de los bytes firmados**: `"1" + <cadena de número de teléfono> + <bytes de unifiedResponse>` — la firma vincula **contenido y número de teléfono juntos**, no solo contenido.
3. **Verificación EdDSA** (log: `"EdDSA signature verification result"`) usando la clave Ed25519 en bruto extraída del SubjectPublicKeyInfo del certificado hoja.
4. **Modo de aplicación**, leído del config **19590** (2.27.2.2: sigue siendo `0x4c86`, leído como cadena en `X/EoQ` y mapeado por `X/DZp`), enum `EnumC32057Dzg`: `NONE` (`"none"`, deshabilitado, siempre pasa), `LOG_ONLY` (`"log_only"`, verifica + registra, nunca bloquea), `ENFORCE_BLOCKING` (`"enforce_blocking"`, una comprobación fallida retorna `false`). Resultado almacenado como `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, persistido en la columna SQLite `bot_message_info.signature_validation_status` (la tabla también tiene `bot_client_public_key`).

### 9.3 Gate de renderizado de fila

`C30085D6v.A00` (despachador de tipo de fila) y `EOK`/`C32608EKo` (2.27.2.2: despachador `X/7Rs`, filas `X/82W` enmascarada y `X/82X` vista previa; ambas cadenas de log sin cambios): si el estado de la firma es `FAILED` y el flag **27635** está activo (2.27.2.2: no se encontró lector numérico de `0x6bf3`, solo las tablas de flags; el lector puede usar objetos clave, sin resolver) → fila enmascarada `ConversationRowAiUnknownSenderMasked` ("signature verification failed"). Independientemente, si el JID del remitente no está presente en el almacén de perfiles de bot sincronizado localmente (`C224899mg`, la misma sincronización que `BotProfileSyncManagerImpl`) y el flag **27355** está activo (2.27.2.2: leído en `X/7Rw` como `0x6adb`) → `ConversationRowAiUnknownSenderPreview` ("unknown sender with unconsented content"), una vista previa gateada por consentimiento en lugar de un bloqueo duro.

### 9.4 Captura real y replay en vivo (tested)

Una respuesta genuina de Meta AI, capturada del lado del cliente en una conversación real (cuenta propia, desencriptada por el propio cliente del autor — no interceptación de tráfico), llevaba:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, una `signature` de 64 bytes (tamaño Ed25519), una `certificateChain` de 2 entradas.
- Certificado hoja: `CN=svc:wa-bot-msg-leaf`, clave Ed25519, emitido por `Meta WA SS Int CA 2025-09`, encadenando a `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`), validez ≈7 meses (certificado de servicio auto-rotado) — la clave privada de firma solo existe en el backend de Meta.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — un nombre de backend de bot no documentado previamente (ver también "Hatch" en las secciones 1–6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, un campo hermano de `botMetadata`.
- Forma de entrega: `protocolMessage` con `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` (la primera respuesta en un hilo llega pre-envuelta como una edición de un placeholder), `key.remoteJid` = el propio JID del autor.

**Prueba:** el `richResponseMessage` + `messageContextInfo.botMetadata` exacto (firma y cadena de certificados sin cambios byte a byte) fue relevado vía `relayMessage` desde el propio dispositivo del autor — no el JID de bot `867051314767696@bot` — hacia el propio número del autor (el mismo número ya embebido en los bytes firmados).

**Resultado:** el contenido se renderizó con el estilo completo de "AI" y el texto real, etiquetado como "Forwarded". Algunas entregas del payload idéntico mostraron en su lugar "WhatsApp can't verify the security of this media. Only download if you trust the sender." con una acción de descarga; al tocar Download se revelaba el contenido idéntico, coincidiendo con el estado `DOWNLOAD_CONSENT_ACCEPTED` y la ruta de código de "unknown sender with unconsented content" en 9.3. Una entrega mostró en su lugar un fallback genérico de "tu versión de WhatsApp no lo soporta"; causa no establecida (unknown).

**Conclusión (tested):** la comprobación criptográfica en 9.2 vincula *(contenido, número de teléfono)*, no la identidad o JID del remitente en vivo. Un `richResponseMessage` válidamente firmado puede ser relevado desde un remitente que no es bot y aun así pasar la verificación de firma, siempre que el número del destinatario coincida con el número horneado en la firma — el cliente receptor lo renderiza como contenido de AI genuino (como máximo gateado por un paso de consentimiento cosmético de un toque de "remitente desconocido", no un bloqueo duro). Este es un mecanismo de autenticidad de contenido, no de autenticidad de remitente; es la propia encriptación de la capa Signal de WhatsApp, no esta firma, la que autentica al remitente en vivo.

### 9.5 Comprobación de lista de revocación de certificados (CRL) (nuevo en 2.26.45.10, found)

El paso de validación de cadena en 9.2 (paso 1, "validación de la cadena de certificados... vía `HFg.A01`") adquirió una comprobación CRL contra tanto el certificado hoja como el intermedio en `certificateChain`, antes de la comprobación de firma Ed25519 sobre (teléfono, contenido) (9.2 paso 3). Clases: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), llamadas desde la clase de validación de cadena de 2.26.45.10 `BotSignatureVerificationCertificateManager` (`LX/HEe`; 2.27.2.2: `X/GuR` — sucesora renombrada de `BotSignatureVerificationUtils`/`C33259EeB` de 9.2; la misma clase, confirmado por cadenas de log compartidas `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **Op GraphQL**: `FetchBotPKICRL` en `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 en `assets/whatsapp-android-mex_client_persist_ids.json`, sin cambios desde 2.26.45.10; found en un asset distribuido, nunca probado en vivo) — campo de solicitud `crl_name`, respuesta `xwa2FetchFeaturePkiCrl` que contiene la CRL como un blob de bytes DER en bruto (no una lista pre-parseada de seriales revocados) más timestamps `fetchedAt`/`nextUpdate` y un conteo de entradas revocadas.
- **Dos CRLs en uso**, por nombre: `whatsapp_simple_signal` para el certificado **hoja**, `whatsapp_feature` para el certificado **intermedio** (cadenas de log `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, el mismo par para "Intermediate").
- **Ancla de confianza**: un certificado raíz de 40 años fijado como un literal PEM dentro de `LX/HEe` (2.27.2.2: el mismo PEM, un literal en `X/GuR`; subject `Meta WA Feature Root CA`, validez 2025-09-04 a 2065-09-04 leída de su DER) — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, clave EC, válido de 2025-09-04 a 2065-09-04. La firma de cada CRL obtenida se verifica contra la clave pública del emisor correspondiente (`X509CRL.verify(...)`) antes de confiar en su lista de revocados — excepto para `whatsapp_simple_signal`, que está excepcionado para omitir ese paso de auto-verificación (razón `inferred`, no resuelta).
- **Caché/actualización**: caché de `SharedPreferences` por `crlName` (`crl-data`/`crl-fetched-at`/`crl-next-update`), precargada una vez al iniciar la app después de que el usuario está registrado y la BD está lista (log: `"BotPkiCrlManager/...starting CRL prefetch"`), actualizada en un temporizador ligado al propio `nextUpdate` de la CRL (con un suelo de 60s), y obtenida on-demand con una ventana de backoff si la caché falta/está obsoleta cuando se ejecuta una comprobación.
- **Efecto**: un certificado hoja o intermedio revocado falla la validación de cadena de la misma manera que lo hacía uno ya expirado — esto alimenta el estado `E05` existente (`FAILED`) y el gate `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` de 9.2 paso 4, no una ruta de aplicación nueva y separada.
- **Tier**: found — op, namespace, ambos crlNames, mecánica de caché/actualización, call sites, certificado raíz fijado. Inferred — el layout exacto de bytes de la entrada revocada (serial vs. bytes completos del cert) y la razón por la que `whatsapp_simple_signal` omite la auto-verificación CRL. Todo análisis estático; no se observó ningún certificado revocado en la práctica.
- **Superficie para cliente/Baileys**: `FetchBotPKICRL` es una op MEX concreta y nombrada, alcanzable de la misma manera que otras ops de `whatsapp-android-mex`, pero solo alimenta decisiones de confianza del lado del cliente sobre certificados de mensajes de bot — no tiene efecto sobre lo que un remitente que no es cliente puede relevar (el resultado del replay de 9.4 no se ve afectado: la revocación solo cambia resultados para un certificado realmente revocado, lo cual esto nunca ejercita).

---

## 10. Fix para Baileys

No se afirma ninguna implementación funcional. Lo que sigue es un boceto estructural de dónde viven los campos según 2.26.41.6, marcado **inferred**; no ha sido ejecutado contra un servidor.

### 9.1 Destino

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

Si la cadena de servidor `bot` funciona como destino de relay de Baileys, y cómo el servidor deriva el `to` final del stanza, es unknown.

### 9.2 Ubicación de campos (solo forma)

```ts
// inferred shape, field numbers found in 2.26.41.6
const content = {
  botInvokeMessage: {            // Message 67, wrapper with message = 1 (found; wrap is conditional, see 5)
    message: {
      extendedTextMessage: { text }
    }
  },
  // Placement of messageContextInfo (outer Message vs. inner message) is unresolved.
  messageContextInfo: {          // Message 35
    botMetadata: {               // MessageContextInfo 7
      personaId: '1807055946647697$1', // BotMetadata 2: profile persona string (found in C223219iv for Hatch)
      invokerJid: yourJid,             // BotMetadata 5: field exists; writer not read
      timezone: 'Europe/Berlin',       // BotMetadata 8: client sets the TimeZone ID when advertising capabilities (Hatch)
      capabilityMetadata: { capabilities: [/* EnumC32144E2q numbers, Hatch only */] } // BotMetadata 13
      // aiConversationContext (20): field exists; client write not traced, do not invent a value
    }
  }
}
```

- La incrustación de `botMetadata` en `messageContextInfo` (campo 7) es **found**. `capabilityMetadata` (13) y `timezone` (8) son escritos por el cliente solo para destinos Hatch (found); su requisito del lado del servidor es unknown. Si el proto de `baron-baileys-v2` ya tiene estos campos no fue comprobado; si no, el proto debe extenderse (inferred).
- `isSupportAiMessage` (70) y `botMessageInvokerJid` (58) son campos de `WebMessageInfo`. Si deben estar presentes en el wire es unknown; no los pongas en `contextInfo` (eso era incorrecto en el reporte de 2.26.26.4).
- `botTargetId`: ningún escritor de cliente en ninguna parte del código decompilado (found); no lo establezcas.
- El envoltorio exacto (`botInvokeMessage.message` conteniendo el mensaje real vs. junto a él) sigue el re-envoltorio de `F2K` / `C33284Eea`; el resultado serializado exacto no fue reproducido (unknown).

### 9.3 Manejo de la respuesta

- Respuestas enriquecidas: `Message.richResponseMessage` es el campo **97** (found). Parsea eso, no el campo 77.
- Elimina el manejo de chunks: `chunkOrder` / `isLastChunk` no son campos de streaming de Meta AI (6.2).
- `ProtocolMessage.aiMetadataOperation` (31) de Hatch es el canal de solicitud JSON; no se muestra que las respuestas de chat planas lo usen.

### 9.4 Contexto de conversación

`BotMetadata.aiConversationContext` (20) existe. Que el servidor devuelva estado actualizado en las respuestas y que deba ser reflejado de vuelta es **inferred** (a partir del nombre del campo y del reporte de 2.26.26.4); no verificado.

---

## 11. Flujos

### 10.1 Mensaje de chat al bot (found del lado del cliente, inferred del lado del servidor)

```
[Client] outgoing Message
    │  F2K / C33284Eea: Message.botInvokeMessage = BD2{ message = original }
    │  C33473Ehf: messageContextInfo.botMetadata{ personaId = profile.A0A, ... }
    │  D36 hooks: WebMessageInfo.botMessageInvokerJid (58), isSupportAiMessage (70)
    ▼
[Routing] AbstractC24760wu.A01: LID 165332417282214 → bot 1807055946647698
    │  phone JID → bot JID via PN→FBID table
    ▼
[WA Server] (not observed; inferred) → Meta AI backend
    ▼
[Client] incoming Message.richResponseMessage (97)  →  AiRichResponseFooterView / UnifiedResponseActionHandlerFactory
```

### 10.2 Solicitud de metadatos Hatch (found del lado del cliente)

```
[Feature code] HF1.A01(jid, method, params)
    │  requestId = random; A03[requestId] = GuR(method, onPart); A04[requestId] = continuation
    ▼
JSON {"version":1,"type":"req","payload":{"method","params","accepts_encoding"}} → bytes
    ▼
Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
    ▼
[WA Server] (not observed)
    ▼
Response: matched by requestId (inferred) → continuation resumes; timeout → GDB.A00
```

---

## 12. Cambios respecto a 2.26.26.4

| Elemento | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legacy, flag 25119 | No presente. 25119 solo en tablas de flags, sin lector |
| JIDs 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 son servidor `bot` (`C24770wv`); 165332417282214 es `lid` (`C14080dr`) |
| Nuevas constantes de JID | ninguna listada | `1807055946647699` (envelope de bot CoEx v2 / destino de conjunto de dispositivos), `2942131436135992` (JID de perfil Meta AI por defecto, prueba de JID bot `A07`), `867051314767696555` (segundo miembro de `A07`, propósito desconocido), `17015557208` (PN de Meta AI, `A04`) |
| Sufijo `$1` | En el JID de enrutamiento, `C1A2.A00/A01` | No en el JID; añadido a la cadena de ID de persona (`C24121Ab2`, `C223219iv`) |
| Conversión de enrutamiento | Anexión de `$1` | `AbstractC24760wu.A01`: LID `165332417282214` → bot `…698`, PN → bot vía tabla FBID |
| Nombres de flag 25119/26189/27083 | Nombres de flag `ai_*` | Las cadenas son entradas de lista de features (`C25056AqU`); 26190 = JSON de perfil Hatch; 37227/37852/37054 gatean valores de capability Hatch 76 / 77 / 79 |
| `richResponseMessage` | Campo 77 | Campo 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 en "WebMessageInfo" | 67 / 100 / 104 en `Message`; también 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` nunca escrito |
| Ubicación de BotMetadata | "embebido en el mensaje" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | Cadena de persona del perfil, p. ej. `1807055946647697$1`; `meta_ai` es una etiqueta de tipo de bot |
| Tipos de plugin | 8, 9, 15 | Iguales, el enum tiene 18 valores (hasta 17) |
| Enum de acción | Enum de valor 1/2/3 | Oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| Envelope JSON de Hatch | `method`, `params` en nivel superior | Anidado bajo `payload`; añade `accepts_encoding` |
| Transporte de Hatch | Mensaje estándar, clase `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; añade `bizAiMetadataSync` (2) |
| Verificación de firma de bot | no documentado | Nuevo: `BotMetadata.verificationMetadata` (27), EdDSA + cadena de certificados X.509 sobre (contenido, número de teléfono); probado en vivo, vincula al número de teléfono, no al remitente en vivo (sección 9) |
| Mapas de pendientes | Uno (`A02`) | Dos: continuaciones `A04`, callbacks de parte `GuR` `A03` |
| Campos de streaming | Una tabla de chunks de Meta AI | `chunkOrder` (sincronización de historial), `isLastChunk` (mensaje TEE), `streamingSidecar` (media); `clientStreaming`/`serverStreaming` no encontrados |
| Intervalo de sincronización de perfil | "cada ~1 min" | 1 min es el backoff de WorkManager, no un período |
| `MetaAiMemoryStore` | Presente | No encontrado por ese nombre; tabla `meta_ai_memory` encontrada (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Presente | Presente |
| Indicador de escritura (chatstates) | Found | Found: saliente `<chatstate><composing/></chatstate>`, con `<bot jid/>` cuando se menciona un bot (`C199098dN.A01`); entrante `composing`/`paused` vía handler genérico `C40511kx`, sin rama específica de bot |
| Anuncio de capabilities | no documentado | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) para Hatch; flags 37227 / 37852 / 37054 mapean a valores de enum 76 / 77 / 79 |
| Ejemplos de solicitud Hatch | no documentado | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |
</content>

---

## 13. Actualización 2.27.2.2 (2026-12-31)

Alcance: WhatsApp 2.27.2.2 (consumer; gemelo Business donde se indica), solo análisis estático (árbol smali de apktool, extracto de proto de 2.27.2.2, deltas del research archive). Nada es `tested` en 2.27.2.2; el replay en vivo de 9.4 sigue siendo un resultado de la era 2.26.41.6. Las secciones 1-12 conservan su texto de 2.26.41.6; las afirmaciones cambiadas llevan una etiqueta en línea `(2.27.2.2 ...)`.

### 13.1 Ids re-resueltos en 2.27.2.2

| Entidad | Id en 2.27.2.2 | Base |
|--------|-------------|-------|
| Tipo / fábrica de JID de bot | `X/18j` / `X/18m` (literal de servidor `bot`) | `X/1w7.<clinit>` construye JIDs con `X/18m.A01` |
| Constantes de JID de bot | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; conjuntos `A03`, `A04`, `A05`) | smali |
| Mapeo de JID / pruebas | `X/18i` (`A00` = `2942131436135992`; `A02` "needs FBID migration" → …698; `A08(jid)` = la antigua prueba de JID de bot `A07`; `A0D(String)` = conjunto de cadenas de usuario) | smali |
| Gating | `X/0wi` (`A07` Hatch, `A0g(Jid)` gate por JID, `A04(Jid)` conjunto de tipos de tarjeta) | smali |
| Constructor de capabilities / enum | `X/DCv` (`CeM`) / `X/2Aa` (98 valores, número más alto 100) | smali |
| Enum de tipos de tarjeta Hatch | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | smali |
| Tablas de nombres de flags Hatch | `X/QHb` | smali |
| Gestor de solicitudes Hatch | `HatchMetadataRequestManager` (nombre real, `smali_classes12`) | nombre de archivo |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| Portador de metadatos de AI | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | proto |
| Utils de firma de bot / gestor de certificados | `X/EJV`, `X/EoQ` / `X/GuR` | cadenas de log |
| Enum de tipo de hilo | `X/4Ra` | smali |
| Mapeador de cadenas de tipo de bot | `X/3Kf` | smali |

No re-resueltos (se conservan los ids antiguos con su etiqueta de 2.26.41.6): `Hf6` (constructor proto), `C199348dm` (registro de perfil de bot), `C24121Ab2`, `C33473Ehf`, hooks `D36` (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, la ruta del constructor de `BB2`.

### 13.2 JIDs

| Ítem | 2.27.2.2 | Tier |
|------|----------|------|
| Gate de Fallback `…698` y LID `165332417282214` | Sin gate de flag en `X/0wi.A0g` (true); el flag 27083 está solo en tablas de flags. Hatch `…697` sigue gateado por `A07()` (prop 26189) | found |
| `1273596044787272` (no listado arriba) | Tercer miembro del conjunto de cadenas `X/18i.A07` (con `2942131436135992` y `867051314767696555`, probado por `A0D(String user)`); perfil por defecto de asistente de negocio en `X/38A` con cadena de persona `1273596044787272$850249627752703` y un texto de introducción para un asistente de negocio; también comparado en `X/EQ4` (log `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). La primera versión que lo lleva no se comprobó | found (uso); propósito más allá de eso unknown |
| `1807055946647699` | Presente solo en `X/ENX`; el log CoEx v2 `coexv2 attached bot envelope` está en `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | Presentes en `X/18i` (`A00`, singleton `A03`, comprobación PN en `A05`), mismos roles que en 2.1 | found |
| Sufijo `$1` | `1807055946647697$1` codificado directamente en `X/389`; el helper de enrutamiento `X/18i.A02` devuelve el BotJid plano …698; no se encontró `$1` añadido a ningún JID | found |

### 13.3 Nombres de flags Hatch y gating de capabilities

En 2.27.2.2 los gates de Hatch se buscan por nombre: `X/0wi.A02(name, fallback)` y las tablas `X/QHb` mapean nombres `ai_hatch_*` a ids de prop. El emparejamiento de abajo se lee del orden de constantes en `X/QHb.<clinit>` (found); cómo la búsqueda resuelve un nombre a su id no fue trazado.

| ID de prop | Nombre | Gate | Capability (número) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (solo nombre) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (solo nombre) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (solo nombre) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` construye el conjunto de tipos de tarjeta (`X/DYm`), `X/DCv` lo mapea a capabilities y añade `timezone` a `BotMetadata`. Los 5 tipos de tarjeta y el mapeo de las primeras cuatro filas coinciden con la tabla de 2.26.41.6 en 5 (found; los números 76/77/78/79/81 son el segundo argumento del constructor de `X/2Aa`). Los otros nombres `ai_hatch_*` en `X/QHb`/`X/0wi` (found, solo nombres, roles no trazados): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

El enum de capabilities `X/2Aa` también lista (found, nombres y números): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Cuáles de estas anuncia el cliente, y para qué JID, no fue trazado para las filas que no están en la tabla de arriba (unknown); que los números sean iguales a números proto sigue siendo inferred.

### 13.4 Verificación de firma de bot: cadenas de 2.27.2.2

Re-verificado y sin cambios (found): los bytes firmados empiezan con la constante `"1"`; casos de uso de prueba `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; cadena de enforcement del config 19590 (`none` / `log_only` / `enforce_blocking`); nombres de CRL `whatsapp_simple_signal` (hoja) y `whatsapp_feature` (intermedio); campo de solicitud `crl_name` de `FetchBotPKICRL`; tabla/columna `bot_message_info.signature_validation_status` y `bot_client_public_key`.

Cadenas nuevas vistas en `X/EoQ` / `X/GuR` (found; si son nuevas respecto a 2.26.41.6 no se comprobó, semántica no trazada):

| Cadena | Dónde |
|--------|-------|
| Razones de fallo `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Etiquetas de origen `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Log "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

Efecto sobre el resultado del replay de 9.4: unknown. La comprobación de datos de reenvío sugiere que los mensajes de AI reenviados se manejan en una rama separada; la prueba de 9.4 no se repitió, así que su conclusión solo está establecida para el build en el que se ejecutó.

### 13.5 Otros deltas de 2.27.2.2 (de origen research archive, found salvo que se marque)

| Ítem | Hecho | Tier |
|------|-------|------|
| Solicitud de mensaje de bienvenida | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) ganó `activationVariant` **4** (uint32). Se envía solo cuando la variante almacenada es > 0, con trigger `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Variante 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; almacenada en la pref `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`, `X/F99`). El gemelo Business `CRV` tiene el campo | found (campo, enum, prefs); propósito inferred |
| Campos de solicitud TEE / Private Processing (canal detrás de Private Search, no mensajes de chat) | `agentStateRootKey` 20 en la solicitud de chat TEE (`C0477PYc`); `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) y `agentStateRootStatus` 10 (valores `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...) en el encabezado de respuesta `C0479PYe`; `senderDeviceId` 22 en `C0488PYn` (sin escritor encontrado); `teeClusterAssignmentAction` 103 lleva `clusterId`, `membershipPublicKey`, `tier`. Las "adiciones" del mapa `configOverrides` en el diff son un artefacto del extractor, no un cambio de wire. Propósitos inferred; el cliente no lee los dos nuevos enums de respuesta en este build | found (campos); inferred (propósito) |
| `libohai.so` (transporte de enclave atestado, ver 7.1a) | 303.496 B, 22 exports y 209 imports idénticos a 2.26.49.6; el crecimiento de código está en la ruta de atestación: una capa de prueba Cluster-Manager (CM) / GA sobre la comprobación de membresía de clúster, una comprobación de tiempo confiable vs. reloj del dispositivo, y un cargador de políticas más estricto. El núcleo HPKE/OHTTP/BHTTP no cambió. Cambio menor | found (cadenas, tamaños); inferred (mecanismo) |
| `libtranscription_executorch.so` (nuevo) | Puente JNI de 26.040 B entre el motor de transcripción de mensajes de voz en el dispositivo (`SraVaaniNatives`) y `libexecutorch.so`; natives de estilo encoder / decoder-step / joint-step. No es parte de la ruta de chat de Meta AI; no se encontró vínculo con Meta AI | found (ELF, natives); inferred (propósito) |
| Build Business | El gemelo de `BotMetadata` `C0172CTn` tiene los mismos campos 46-48; los gemelos TEE llevan los mismos campos en los mismos números; el smali de Business no fue re-leído para este reporte | found (solo proto) |

### 13.6 No re-verificado contra 2.27.2.2

Secciones conservadas como texto de 2.26.41.6 sin comprobación de 2.27.2.2: 4.2 escritores (`C34385EwW`, `C34378EwP`) y `botTargetId` "sin escritor"; 4.3 `teeBotMetadata`; 5 detalles de la ruta de envío (`GwX`, `C37393GKy`, `138`, `Hf6`), ids de solicitud `C20F.A0x()`; 6.1 afirmación de transporte; 6.3 tipos de contenido; 6.4 handler entrante; 7.1 ids de clase de envío de consulta (`LX/D1D`, `LX/JjA`) y la afirmación de pipeline sin cambios para `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (solo se confirmó la presencia de los archivos de clase); 9.1-9.4 más allá de los ítems de 13.4 (el replay `tested` no es repetible desde análisis estático); 10 boceto de Baileys y 11 flujos (inferred, ids de clase antiguos); 12 tabla de comparación (historia hasta 2.26.41.6). El lector del flag 27635 sigue sin resolver. Ninguna afirmación aquí es `tested`; ninguno de los doc_ids se ejercitó en un servidor en vivo.
