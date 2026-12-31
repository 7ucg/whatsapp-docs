<!-- src-sha1: 2e222e1bf32636a06f28d07e5352e7abfa66b8dc -->
# WhatsApp Protobuf Schema Recovery — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
**Alcance:** Cómo se recupera el esquema protobuf completo del APK de WhatsApp para Android a partir de las clases protobuf-lite (layout y constantes de RawMessageInfo, arrays de nombres Object[], pipeline de extracción), los resultados de 2.27.2.2 para consumer y Business, el diff independiente de nombres frente a 2.26.49.6, deltas notables por tema, cómo usar el `name_map` de Cobalt y los archivos `.proto` reconstruidos descargables

---

## 1. Visión general

WhatsApp Android envía cada mensaje de red como una clase protobuf-lite `GeneratedMessageLite`. Cada clase lleva su propio esquema en una sola llamada dentro de `dynamicMethod()`: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", Object[])` (unas pocas clases construyen `new RawMessageInfo(...)` directamente). El info string es el stream `RawMessageInfo` (números de campo, wire types, layout de oneof/has-bit); el `Object[]` contiene los nombres de campo (`"name_"`) y las referencias de clase para campos enum, repeated-message, oneof y map. La herramienta del research archive `Tools/proto-extractor` decodifica ambos y reconstruye un único archivo `proto2` válido para protoc más un `schema.json` legible por máquina. Esta es la fuente de todas las tablas de campos proto de los reportes de este repositorio.

| Artefacto | Qué es | Tier |
|---|---|---|
| `whatsapp.proto` / `schema.json` | Salida del extractor; los nombres de tipos de mensaje y enum son ids de clase ofuscados | `found` |
| `whatsapp-deobfuscated.proto` / `name_map.json` | El mismo esquema con parte de los tipos renombrados a nombres reales mediante comparación con el proto de WhatsApp-Web de Cobalt | `inferred` (renombrados) |
| `diff-from-<old>.md` | Diff estructural independiente de nombres entre dos builds | `found` (estructura), `inferred` (interpretaciones) |
| Descargas (sección 10) | Reconstrucción propia de este proyecto de 2.27.2.2, consumer y Business, con cabecera de aviso legal | `found` / `inferred` como arriba |

Lo que se recupera con exactitud (`found`): número de campo, nombre de campo, wire type, etiqueta (optional / repeated / miembro de oneof / map), agrupación de oneof, tipos de clave y valor de map, enlaces de clase de los campos de mensaje. Lo que **no** se recupera: los nombres reales de tipo (el build está ofuscado), la mayoría de los valores de enum (sección 5.3), los nombres de los miembros de oneof y de 83 campos consumer (sección 3.4).

2.27.2.2 de un vistazo (consumer `com.whatsapp`, Business `com.whatsapp.w4b`, ambos versionCode 270200200, `found`):

| | Consumer | Business | 2.26.49.6 consumer |
|---|---|---|---|
| Clases de mensaje | **1102** | **971** | 1087 |
| Declaraciones de enum | **256** | **256** | 248 |
| Marcadores `fieldN` | 83 | 84 | 82 |
| Diff frente al build anterior, tal como se emite (idénticas / cambiadas / sin pareja) | 1046 / 37 / 16 | 924 / 30 / 15 | |
| Mismo diff, normalizado para map (sección 6.2) | 1067 / 25 / 7 | 945 / 19 / 5 | |

Reportes relacionados: contexto del pipeline y demás pasos de extracción en [WA_RE_METHODOLOGY.md](./WA_RE_METHODOLOGY.md) sección 6; los reportes temáticos citados en la sección 7 para saber qué hace cada campo nuevo.

---

## 2. Dónde está el esquema en el APK

### 2.1 Los dos portadores

| Portador | Contenido | Forma en smali / Java |
|---|---|---|
| Info string | Layout binario: números de campo, bits de tipo, índices de has-bit/oneof | Un `String` Java de caracteres UTF-16 pasado a `newMessageInfo` / `RawMessageInfo` |
| `Object[]` | Nombres de campo con guion bajo final (`"mimetype_"`), nombres de oneof y contenedores de has-bit, referencias de clase (verificador de enum, clase de mensaje, contenedor de map-entry) | Un literal de array, o construido mediante métodos auxiliares (`X.A1b(2)` devuelve el array; `X.A0v(objArr, "name_")` rellena slots; `X.A1F("type_", verifier, objArr)` recibe el array como argumento no inicial) |

Los campos singulares de tipo mensaje **no** llevan referencia en el array; su clase se toma de la declaración del campo Java. Los campos enum llevan una referencia `EnumVerifier`, cuyo destino `forNumber` es la clase enum. Los campos map llevan un contenedor `MapEntryLite(...)` que da los tipos de clave y valor (los valores de mensaje conservan su clase).

### 2.2 Clases sin cuerpo decompilado

Los antiguos directorios de investigación provenían de una ejecución completa de jadx. Una ejecución completa de jadx sobre `base.apk` (tanto 1.5.6 como 1.5.7) escribe solo unas 740 de unas 1075 clases protobuf (`found` en el `NOTE.md` del research archive para 2.26.49.6; el comentario del script dice "about 390 of about 1130", las dos cifras no están conciliadas). La causa es `unknown`. El método de referencia desde 2.26.49.6 alimenta a jadx solo con el smali de las clases protobuf (sección 4).

---

## 3. Decodificación del stream RawMessageInfo

Todo esto se lee de `Tools/proto-extractor/wa_proto_extractor.py` (`found`) y se validó campo por campo contra `ClientPayload` en el research archive.

### 3.1 Lector

El info string se lee como un stream de enteros. Un carácter por debajo de `0xD800` es el valor; un carácter igual o superior a `0xD800` inicia una continuación: los 13 bits bajos (`& 0x1FFF`) de cada carácter se desplazan de 13 en 13 bits hasta que un carácter por debajo de `0xD800` termina el número.

### 3.2 Cabecera y layout por campo

| Parte | Enteros leídos | Significado |
|---|---|---|
| Cabecera | `flags`, `fieldCount` | `fieldCount == 0` termina el stream (mensaje vacío, 3 en 2.27.2.2: `PUe`, `D1V`, `D1U`) |
| Cabecera, si `fieldCount > 0` | `oneofCount`, `hasBitsCount`, `minFieldNum`, `maxFieldNum`, `numEntries`, `mapCount`, `repeatedCount`, `checkInitialized` | Contadores de layout; `numEntries` es el número de registros de campo que siguen |
| Por campo | `number`, `typeBits` | Número de campo y palabra de tipo |
| Por campo, condicional | tercer entero | Índice de has-bit (campo proto2 singular) o índice de oneof (miembro de oneof); ausente en campos repeated, packed y map |

Cabeceras de ejemplo del `schema.json` de 2.27.2.2: `Any` tiene `fieldCount 2, hasbits 1, minf 1, maxf 2, entries 2` (campos 1 `string`, 2 `bytes`); `EngineState` tiene `entries 2, repc 1` (campo 1 `Any` repeated, campo 2 mensaje singular).

### 3.3 Constantes (palabra de tipo)

| Constante | Valor | Uso | Tier |
|---|---|---|---|
| Máscara de ordinal | `typeBits & 0x3F` | Ordinal de `FieldType` de protobuf-lite | `found` |
| Flag de presencia | `typeBits & 0x1000` | Sigue un tercer entero (índice de has-bit) | `found` |
| Miembro de oneof | `typeBits & 0xFF` en **51..101** | Ordinal = valor − **51**; el tercer entero es el índice de oneof; los miembros comparten el slot de nombre de su oneof | `found` |
| Rango regular | ordinales 0..50 (también 0..50 con flag `0x80` según el comentario del código) | Nunca cae en 51..101, lo que mantiene inequívoco el test de oneof | `found` (comentario); el significado del bit `0x80` no está documentado, sección 11 |

Tabla de ordinales usada por el extractor:

| Ordinal | Tipo | Etiqueta |
|---|---|---|
| 0..17 | `double`, `float`, `int64`, `uint64`, `int32`, `fixed64`, `fixed32`, `bool`, `string`, `message`, `bytes`, `uint32`, `enum`, `sfixed32`, `sfixed64`, `sint32`, `sint64`, `group` | optional |
| 18..34 | los mismos tipos escalares en el mismo orden, sin empaquetar | repeated |
| 35..48 | tipos escalares empaquetados (`double` .. `sint64`) | repeated |
| 49 | lista de `group` | repeated |
| 50 | map | map |

### 3.4 Emparejamiento con el Object[] y reglas de nombrado

| Regla | Detalle | Tier |
|---|---|---|
| Slots iniciales | Se omiten `oneofCount * 2 + hasBitsCount` slots al inicio del array (contenedores de nombre/caso de oneof, nombres de campo de has-bit) | `found` |
| Campo regular | Consume un slot `name_`; los campos enum, repeated-message, oneof message/enum y map consumen además un slot de referencia de clase | `found` |
| Nombre de miembro de oneof | No recuperable: se nombra `<oneofName>__<number>` (p. ej. `request__19`, `result__2`); son marcadores, no nombres de WhatsApp | `found` |
| Slot de nombre ausente | Se nombra `field<number>`, la clase recibe un `warn`: 82 mensajes consumer avisan en el campo #1, uno en el campo #2 (83 en total); causa: una forma de método auxiliar que el inlining del constructor de arrays no resolvió | `found` (recuento), causa `inferred` |
| Nombres de clase Java inválidos | jadx conserva nombres como `1Tb` del smali crudo; el extractor antepone `C` para que protoc los acepte (de ahí ids como `C0258DAx`) | `found` |
| Enums abiertos | Los enums abiertos al estilo proto3 no almacenan verificador, así que la clase no es recuperable: campo tipado `int32 /* open enum, class not recoverable */` (132 campos consumer, 47 Business) | `found` |
| Nombres de valores de enum | Los nombres de valor que colisionan entre enums se prefijan (los valores de enum proto tienen alcance global); los enums sin ningún valor recuperado reciben un `<id>_UNSET = 0` sintetizado | `found` |

### 3.5 Aceptación del parseo

`decode_info` prueba dos estrategias de presencia en orden: (a) un tercer entero solo para ordinales singulares por debajo de 18 con `0x1000`, (b) un tercer entero siempre que `0x1000` esté activo. Un parseo solo se acepta si el lector llega al final de la cadena, se leyeron exactamente `numEntries` campos, los números de campo son ascendentes y están dentro de `[minFieldNum, maxFieldNum]`. Resultado en 2.27.2.2: **0 fallos de parseo** en ambos builds (`found`, `parse_ok` en `schema.json`).

---

## 4. Pipeline de extracción

| Paso | Comando / herramienta | Detalle |
|---|---|---|
| 1 | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` | Selecciona los archivos smali que mencionan `newMessageInfo`, `RawMessageInfo`, `EnumVerifier`, `EnumLiteMap` o `forNumber`, menos `com/google`, `org`, `androidx`, `kotlin` |
| 2 | mismo script | Añade las clases auxiliares que rellenan los arrays `Object[]` (destinos de `invoke-static` que devuelven `Object[]` o reciben `[Ljava/lang/Object;`) |
| 3 | `jadx -j 2` (`-Xmx4g`) solo sobre esos archivos | Salida en `<out>/jadx/sources` |
| 4 | `wa_proto_extractor.py` | Escribe `whatsapp.proto` y `schema.json` |
| 5 | `deobfuscate.py <schema.json> reference/cobalt-web-whatsapp.proto <out> <sources>` | Escribe `name_map.json` y `whatsapp-deobfuscated.proto` |
| 6 | `protoc --descriptor_set_out=/dev/null` | Comprobación de validez (`protoc OK` para ambas salidas de 2.27.2.2, repetido sobre las descargas de la sección 10) |
| 7 | `diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD NEW` | Diff estructural, sección 6 |

Trampas encontradas en 2.26.49.6 y mantenidas como reglas (`NOTE.md` del research archive, `found`):

| Síntoma | Causa | Solución |
|---|---|---|
| Nombres de campo desplazados respecto a los números (el campo 2 de AudioMessage llamado `seconds`) | Faltan clases auxiliares en la entrada de jadx | Incluir el smali auxiliar (paso 2) |
| Los campos enum pierden su clase (15 enums en lugar de 248) | Alias local del verificador (`Internal.EnumVerifier v = X.A00;`) sin inlinear | Inlinear el alias en el extractor |
| Faltan `HandshakeMessage`, `ClientHello`, `ServerHello`, `ClientFinish`, `ClientPayload`, `UserAgent`, `DevicePairingRegistrationData` y otros | Esas clases llaman a `new RawMessageInfo(...)` directamente | `RawMessageInfo` debe estar en la selección |
| `protoc` rechaza un id | El nombre de clase empieza por un dígito | Prefijo `C` (sección 3.4) |
| Los recuentos y diffs basados en nombres de 2.26.47.6 / 2.26.48.10 y anteriores no son evidencia | Las ejecuciones completas de jadx están incompletas y sus nombres pueden estar desplazados | Usar el diff independiente de nombres; re-extraer por la ruta smali |

Re-comprobación contra los árboles de 2.27.2.2 (este reporte, `found`): los archivos smali fuera de paquetes de librerías que mencionan `newMessageInfo` o `RawMessageInfo` suman **1102** (consumer) y **971** (Business), iguales a los recuentos de mensajes extraídos. Sitios directos `new-instance ... RawMessageInfo`: 4 (consumer) y 8 (Business), frente a las 12 clases de constructor directo nombradas para 2.26.49.6; no conciliado (sección 11).

---

## 5. Resultados de 2.27.2.2

### 5.1 Recuentos

Contados a partir de los archivos `schema.json` y `.proto` en `Tools/proto-extractor/research/` (`found`):

| Métrica | Consumer 2.27.2.2 | Business 2.27.2.2 | Consumer 2.26.49.6 |
|---|---|---|---|
| Clases de mensaje | 1102 | 971 | 1087 |
| Clases con al menos un campo | 1099 | 969 | 1084 |
| Campos | 5255 | 4728 | 5156 |
| optional / repeated / miembro de oneof / map | 4722 / 344 / 165 / 24 | 4235 / 317 / 152 / 24 | 4631 / 338 / 163 / 24 |
| Mensajes que contienen un oneof | 45 | no contado | no contado |
| Clase más grande | `C0260DAz`, 119 campos (el contenedor `Message` de nivel superior, ver 5.4) | `C0175CTq`, 119 campos | no contado |
| Declaraciones de enum | 256 | 256 | 248 |
| Campos de tipo enum (con clase / abierto) | 432 (300 / 132) | 346 (299 / 47) | no contado |
| Fallos de parseo | 0 | 0 | 0 |
| Tamaño del `.proto` (archivo desofuscado) | 9,899 líneas | 8,968 líneas | no contado |

Tamaños de builds anteriores como contexto (README del research archive, `found`): 2.26.36.1 1035 mensajes / 4778 campos, 2.26.38.10 1052 / 4864; ambos de ejecuciones completas de jadx e incompletos según el hallazgo de la sección 2.2.

### 5.2 Consumer frente a Business

| Hallazgo | Valor | Tier |
|---|---|---|
| Clases de mensaje solo en consumer (diferencia de recuento) | 131 | `found` |
| Clases consumer cuya firma estructural (número de campo, tipo, etiqueta) no aparece en ninguna clase Business | 61 | `found` (re-ejecución propia) |
| Clases Business sin equivalente consumer | 3 | `found` (re-ejecución propia) |
| Contenido de las 61 | Casi todo un único clúster: protocolo host de wearables / gafas inteligentes (estado del motor de llamadas, control de cámara y avatar de códec, registros de hilo / mensaje / contacto / transferencia de archivos, estado de dispositivo y batería); ejemplos `Call`, `CallIntent`, `CameraHardware`, `D91` (llamadas, checklists, estados de espera), `DAD` (bisagra, montura, térmico de las gafas), `PWM`, `PW4`, `PXM`, `PX5`, `PX1` | `found` (nombres de campo); rol `inferred` |
| Los 3 solo Business | `F12` (`nonce`, `serverSignedData`, `supportedOnboardingSurface`, `loggingContext`, `providerContext`), `P1w` (`tasksPicked`, `tasks`, `entries`, `cardCollapsed`), `P20` (`task`, `state`, `completedAt`, `completionSeenAt`, `hiddenAt`); formas de proveedor de onboarding y lista de tareas | `found` (campos); rol `inferred` |

El clúster de wearables exclusivo de consumer coincide con la nota del motor de llamadas Hera en [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) y con el emparejamiento tethered/periférico en [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md).

### 5.3 Los valores de enum en su mayoría no se recuperan

| Hecho (2.27.2.2) | Consumer | Business | Tier |
|---|---|---|---|
| Declaraciones de enum en el `.proto` generado | 256 | 256 | `found` |
| Declaraciones que son solo un stub sintetizado `<id>_UNSET = 0` | 240 | 241 | `found` |
| Declaraciones con valores reales | 16 (389 valores en el archivo) | 15 | `found` |
| Lo mismo en 2.26.49.6 | 15 con valores, 233 stubs de 248 | | `found` |

Por tanto, las cifras de "256 enums resueltos" del `NOTE.md` del research archive cuentan **declaraciones y enlaces** de enum, no enums con valores. Ejemplo trabajado: el campo 4 de `C0170D7k` (`CompanionEphemeralIdentity`, emparejamiento) está tipado `enum Q32` y el proto muestra `Q32_UNSET = 0`; el smali de `X/Q32` lleva el nombre de constante `XWING`, y [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) registra `XWING = 1`. Para obtener valores de un enum stub, lee la clase enum en el smali de apktool (cadenas de constantes más los argumentos ordinal/valor del constructor). La causa de los stubs coincide con la nota de acoplamiento al decompilador del README del research archive (jadx 1.5.6 renderiza los enums protobuf como inicializadores `new Enum("NAME", ord, number)` que el parser `NAME(value)` / `forNumber` del extractor no lee), pero no re-verifiqué aquí ese mecanismo: `inferred`.

Los 16 enums con valores en el archivo consumer incluyen `ConnectType` (`CELLULAR_UNKNOWN = 0`, `WIFI_UNKNOWN = 1`, `CELLULAR_EDGE = 100` y así sucesivamente).

### 5.4 Qué clases llevan nombres reales

`deobfuscate.py` solo renombra las clases que puede emparejar con el proto de WhatsApp-Web de Cobalt, y ninguno de los grandes contenedores del lado Android está entre ellas:

| Clase (2.27.2.2) | Rol | ¿En `name_map`? |
|---|---|---|
| `C0260DAz` (119 campos) | `Message` de nivel superior | no |
| `PXV` (96 campos) | `SyncActionValue` (app-state, [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md)) | no |
| `C0241DAd` (66 campos) | `Conversation` ([WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md)) | no |
| `C0258DAx` | `MessageContextInfo` ([WA_MESSAGE_SECRETS.md](./WA_MESSAGE_SECRETS.md)) | no |
| `C0257DAw` (45 campos) | `BotMetadata` ([WA_META_AI.md](./WA_META_AI.md)) | no |
| `C1lg`, `C28Z` | `ClientHello` de Noise, detalles de la cadena de certificados ([WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md)) | no |

Los roles de la columna central provienen de los reportes temáticos (identificación por conjunto de campos y sitios de llamada, `inferred` donde esos reportes lo indican), no de `name_map.json`.

---

## 6. Diff entre builds

### 6.1 Método

`diff_versions.py` identifica una clase por su conjunto de `(número de campo, tipo normalizado, etiqueta)`. El tipo se normaliza con `re.sub(r'^(msg|enum):.*', r'\1', type)`, de modo que las referencias de mensaje y enum pierden su id de clase (rotatorio). Orden de emparejamiento por clase nueva: conjunto idéntico; si no, la clase antigua con mayor similitud de Jaccard si es al menos 0.6 ("changed"); si no, sin pareja. Los nombres no prueban nada, porque los ids de clase rotan en cada build. La evidencia es `found` (estática), nunca `tested`.

### 6.2 Artefacto del contenedor de map

La normalización **no** cubre los campos map: el tipo de un campo map es `map:<holder class id>`, y el id del contenedor rota como cualquier otro id (ejemplo: `configOverrides` es `map:Ptf` en `POb` en 2.26.49.6 y `map:QGR` en `PY5` en 2.27.2.2, con números de campo, nombres y tipos idénticos). Por tanto, cualquier clase con un campo map deja de ser "identical". Re-ejecuté el mismo algoritmo con `map` añadido a los tipos normalizados (comprobación propia sobre los `schema.json` del research archive, `found`):

| | Consumer tal como se emite | Consumer normalizado para map | Business tal como se emite | Business normalizado para map |
|---|---|---|---|---|
| Idénticas | 1046 | **1067** | 924 | **945** |
| Cambiadas (similitud >= 0.6) | 37 | **25** | 30 | **19** |
| Sin pareja (nuevas o muy cambiadas) | 16 | **7** | 15 | **5** |
| Clases antiguas sin pareja | 12 | 2 | 11 | 1 |

12 de las 37 filas cambiadas y 9 de las 16 filas sin pareja son artefactos del contenedor de map (todas `configOverrides`, `messageKeys`, `parameters`, `subfield`, `localSettings`, `threads`/`guestThreads`, `extraFields`, `valueToCode`, `clientSecretMap` y similares). El `NOTE.md` del research archive lo formula como un cambio del tipo de clave/valor del map en la normalización del extractor; la causa visible en `diff_versions.py` es el id de clase del contenedor. [WA_META_AI.md](./WA_META_AI.md) ya indica que las adiciones de `configOverrides` son un artefacto del extractor.

De las 25 filas cambiadas restantes, 23 añaden campos (sección 7). Dos (`D6Y`, `D7G`) no añaden nada: son clases de 3 campos cuya firma es un subconjunto de una clase antigua de 4 campos sin relación (similitud 0.75), así que la fila "changed" es una coincidencia, no un campo eliminado.

### 6.3 Lo que el diff no puede ver

| Punto ciego | Efecto |
|---|---|
| Renombrados de campo con número y tipo sin cambios | Se reportan como idénticos |
| Cambio de tipo dentro de un mismo tipo base (`int32` a `int64`, una clase enum por otra) | Se reporta como idéntico |
| Cambios de valores de enum | Esta herramienta no los diffea; solo 16 enums tienen valores (5.3) |
| Clase de mensaje sustituida por otra clase de la misma forma | Se reporta como idéntica |
| Campos eliminados en una clase emparejada | Se listan en la columna "removed" solo cuando la clase aún empareja con 0.6 o más |

---

## 7. Deltas notables por tema (2.26.49.6 a 2.27.2.2)

Primero los ids consumer, con el gemelo Business entre paréntesis donde el diff lo da. Los ids son ids de 2.27.2.2 y rotan. Los números de campo, nombres y tipos son `found`; el propósito es `inferred` salvo que el reporte enlazado diga otra cosa. Los ids de mensaje ofuscados siguientes no llevan nombre real en `name_map` salvo que se indique.

| Tema | Id de clase (Business) | Delta | Reporte |
|---|---|---|---|
| App-state sync | `PXV` (`C0375F1n`), `SyncActionValue` | Nuevos campos **103** `teeClusterAssignmentAction` (`PWE`), **104** `channelsFolderChatPreferenceAction`, **105** `labelScheduleAction` (`D9D`) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md), [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Nivel de clúster TEE | `PWE` (`a28`) | Campo **3** `tier` (string) | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Programación de etiquetas | `D9D` (`F1J`), sin pareja como nueva | 6 campos: `notificationScheduleEnabled` 1, `windows` 2 (`D7G`: `days`, `startMinutes`, `endMinutes`), `muteOutside` 3, `hideOutside` 4, `unmutedUntilMs` 5, `unhiddenUntilMs` 6 | [WA_APPSTATE_SYNC.md](./WA_APPSTATE_SYNC.md) |
| Migración de canales | `C0171D7l` (`C0354F0s`) | Campo **4** `channelsFolder` (bool) | [WA_CHANNELS_NEWSLETTERS.md](./WA_CHANNELS_NEWSLETTERS.md) |
| Emparejamiento, post-cuántico | `C0170D7k` (`C0351F0p`) identidad del companion | Campo **4** `offeredSuite` (enum `Q32`, valor `XWING`) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Emparejamiento, post-cuántico | `PWQ` (`C0352F0q`) identidad primaria | Campo **4** `handoffSkip` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Emparejamiento, post-cuántico | `D6Y` primer mensaje; `C0400PVd` (`Ui9`) sin pareja | `D6Y`: `companionEphemeralIdentity` 1, `commitment` 2, `shortcakeMessage1` 3; `C0400PVd`: campos **16** `primaryEphemeralIdentity` y **17** `shortcakeMessage2` (bytes), no referenciados por ninguna otra clase del esquema | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Handshake Noise | `C1lg` (`C1l6`) `ClientHello` | Campo **12** `serverAuthProfile` (enum) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Cadena de certificados Noise | `C28Z` (`C27j`) | Campos **6** `altKey` (bytes), **8** `certificateProfile` (enum, 7 valores con nombres `ML_KEM_512` / `ML_DSA_44` / `ML_DSA_65`, valores recuperados) | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |
| Meta AI / bot | `C0257DAw` (`C0172CTn`) `BotMetadata` | Campos **46** `responsePartMetadata`, **47** `promptTemplateMetadata`, **48** `streamPhase` (enum) | [WA_META_AI.md](./WA_META_AI.md) |
| Meta AI / bot | `D83` (`CRV`), alcanzado a través del campo 20 `requestWelcomeMessageMetadata` de `C0259DAy` | Campo **4** `activationVariant` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| Petición TEE / private processing | `C0477PYc` (`C0461Ujp`) petición de chat TEE | Campo **20** `agentStateRootKey` (bytes) | [WA_META_AI.md](./WA_META_AI.md) |
| Respuesta TEE / private processing | `C0479PYe` (`C0463Ujr`) metadatos comunes de respuesta | Campos **9** `admissionRefusalReason`, **10** `agentStateRootStatus` (enums) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `C0488PYn` (`C0471Ujz`) | Campo **22** `senderDeviceId` (uint32) | [WA_META_AI.md](./WA_META_AI.md) |
| TEE / private processing | `PYU` (`C0453Ujh`), miembro de petición 19 del envelope `C0489PYo` | Pasó de 3 campos (`userJid`, `labyrinthReadBundle`, `userRootKey`, antiguo `SaG`) a 6: nuevos **4** `identityToken`, **5** `agentStateRootEnrollment`, **7** `indexStatus` | no cubierto en otro sitio; solo nombres de campo |
| TEE / private processing | `C0557Xvz` (`a31`), referenciado como `indexStatus` por `PY4` | Estado de índice de 20 campos: enum `status`, `nowMs`, `indexExists`, `indexStartedMs`, `messagesIndexed`, `newestMessageMs`, `oldestMessageMs`, `chatsTotal`, `chatsComplete`, `chatsAtOldest`, `chatsBackfilling`, `chatsNotStarted`, `chatsStopped`, `chatsWithGap`, ... (la copia Business nombra el campo 1 `field1`) | no cubierto en otro sitio; solo nombres de campo |
| Mensajes / historial | `C0241DAd` (`C0374F1m`) `Conversation` | Campo **70** `unreadReplyToMyMessageCount` (uint32) | [WA_GROUP_HISTORY.md](./WA_GROUP_HISTORY.md) |
| Mensajes | `PXT` (`C0440Uiu`) registro de mensaje de 36 campos | Campos **35** `albumId` (bytes), **36** `albumIndex`, **37** `albumCount` (uint32) | no cubierto en otro sitio |
| Estado programado | `V7E` (`KOL`), sin pareja como nueva | 7 campos (`content` es el contenedor `Message`, `audience`, `recipientLid`, `payloadVersion`, `statusMentions`, `pairedContent`, `linkPreviewFavicon`); payload local en disco de las publicaciones de estado programadas, no un payload de stanza | [WA_MESSAGE_STANZA_EXTENSIONS.md](./WA_MESSAGE_STANZA_EXTENSIONS.md) |
| Respuestas del periférico tethered | `PXH` (`C0480a2i`) | Campo **12** `phoneOffline` (bool) | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Host de wearables (solo consumer) | `Call`, `DAM`, `DAB`, `D6I`, `D9N` | `Call` **19** / **20** y `DAM` **16** / **17** `hfpGatewayMac` / `hfpCompanionMac` (bytes); `DAB` **14** `calleeIdType` (enum); `D6I` **3** `predefinedCallId`; `D9N` **7** `hostRestoresCamera` | [WA_CALL_SIGNALING.md](./WA_CALL_SIGNALING.md) |
| Host de wearables / periféricos | `PWM` sin pareja; `PW4`; `C0448PWz` (`C0429Uij`); `C0415PVs` sin pareja | `PWM`: `contacts`, `hasMore`, `appliedSortOrder`, `contactIdFormat`; `PW4` campo **3** `sortOrder` (enum); `C0448PWz` campo **7** `isGroup`; `C0415PVs`: `threadId`, oneof result (`PXL` o enum) | no cubierto en otro sitio |
| Coexistencia / edición por agente | `C28Y` (`C27i`) | Campo **6** `sentByAgentPairingId` (string) | no cubierto en otro sitio |
| Adiciones de enum (conjuntos de valores) | `AssociationType` de 25 valores (`C1Dg`) | + `AVIF_IMAGE_DUAL_UPLOAD = 26` | no cubierto en otro sitio |
| Adiciones de enum (conjuntos de valores) | enum de plataforma de 45 valores (`C1bP`, con la forma del `PlatformType` del companion) | + `WAIL_ALEXA = 42`, `WAIL_WAI = 43`, `WAIL_WINDOWS = 44` | [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) |
| Adiciones de enum (conjuntos de valores) | `C1lo` de 7 valores (perfil de certificado) | `CERTIFICATE_PROFILE_UNSPECIFIED`, `XED25519_X25519`, `P_384_X25519_ML_KEM_512`, `RSA_3072_X25519_ML_KEM_512`, `XED25519_ML_DSA_44_X25519_ML_KEM_512`, `XED25519_ML_DSA_65_X25519_ML_KEM_512`, `XED25519_X25519_ML_KEM_512`; sin contraparte con valores en 2.26.49.6 | [WA_NOISE_TRANSPORT.md](./WA_NOISE_TRANSPORT.md) |

Las filas de enum provienen de mi propia comparación de conjuntos de nombres de valor de los 16 enums con valores (Jaccard 0.96, 0.93 y 0.00 frente al mejor enum antiguo); todos los demás cambios de enum son invisibles (5.3). Business muestra los mismos deltas no-map en las clases cuyo id Business se indica; las filas sin él (`Call`, `DAM`, `DAB`, `D6I`, `D9N`, `PWM`, `PW4`, `C0415PVs`) no tienen gemelo Business cambiado, en línea con el bloque de wearables exclusivo de consumer de la sección 5.2 (`D6Y` y `D7G` tienen gemelos Business que el diff lista sin emparejamiento de nombre, no asignados aquí).

---

## 8. Uso de name_map.json

### 8.1 Estructura

`name_map.json` tiene tres claves: `message_map` (`{obfuscatedId: realName}`), `enum_map` (igual para enums) y `detail` (`{obfuscatedId: {real, qualified, method}}`). La clave es el id que muestre el extractor, incluidos ids que jadx dejó legibles (`EngineState`, `Device`, `Call`).

| Estadística (2.27.2.2) | Consumer | Business |
|---|---|---|
| Entradas de mensaje / nombres reales distintos | 459 / 399 | 449 / 398 |
| Entradas de enum / nombres reales distintos | 150 / 139 | 150 / 139 |
| Método de emparejamiento (mensajes) `field-names` / `structural` / `combined` | 349 / 102 / 8 | 349 / 92 / 8 |
| Nombres reales asignados a más de una clase (nombres / clases) | 38 / 98 | 35 / 86 |
| Campos en clases de mensaje mapeadas | 1583 de 5255 (30%) | 1559 de 4728 (33%) |

Significado del método (README del research archive): `field-names` es una coincidencia exacta de firma de nombres de campo contra el proto con nombres reales de Cobalt; `combined` añade la huella estructural; `structural` es solo `(number, type category, label)` (mensajes) o un Jaccard de nombres de valor de al menos 0.6 (enums).

### 8.2 Recetas

```bash
# real name of an obfuscated message id
jq -r '.message_map["C0170D7k"]' Tools/proto-extractor/research/2.27.2.2/name_map.json
# how it was matched
jq '.detail["PWR"]' .../name_map.json
# every id that claims a given real name (check for ambiguity)
jq -r '.message_map | to_entries[] | select(.value=="ADVSignedDeviceIdentity") | .key' .../name_map.json
```

Resuelve un id en un build nuevo por forma y no por nombre: toma el conjunto de campos `(number, name, type kind)` de la clase antigua del `schema.json` antiguo y busca en el `schema.json` nuevo la clase con el mismo conjunto; `diff_versions.py` hace exactamente esto a gran escala. Los nombres de clase nunca se arrastran entre builds.

### 8.3 Trampas

| Trampa | Evidencia | Regla |
|---|---|---|
| Un mismo nombre real en varias clases | `URLMetadata` en 7 clases consumer (todas de 1 campo, en su mayoría `structural`); `ADVSignedDeviceIdentity` en 4 (`PWR`, `PWO`, `XvX`, `PWF`); `MusicUserIdAction` en `C0411PVo`, `V7C`, `C0469PXu` (conjuntos de campos `musicUserId/musicUserIdMap`, `featureName/valueToCode`, `name/extraFields`, roles claramente distintos) | Como mucho una clase por nombre real es correcta. Trata los nombres en clases diminutas como `unknown`, no como coincidencia, salvo que `method` sea `field-names` y la clase tenga varios nombres distintivos |
| Coincidencia estructural espuria | `EngineState` se mapea a `UnCountedAssociatedMessageListWithMessageBytes` aunque jadx conservó el nombre legible `EngineState` | Preferir el nombre de clase legible cuando el extractor lo conservó |
| Antigüedad de Cobalt | La referencia es un proto de WhatsApp-Web importado de Cobalt (MIT); Android lleva cerca de un 40% más de mensajes internos que Web (README, 2.26.36.1), y los mayores contenedores de Android no están mapeados (5.4) | Un nombre ausente significa "no está en la referencia", no "no existe" |
| Los nombres no son versiones | Los nombres reales son estables entre builds, los ids no | Cita los ids con su etiqueta de versión, nunca un id antiguo como actual |

---

## 9. Reproducir y re-comprobar

| Tarea | Cómo |
|---|---|
| Re-extraer un build | `extract_from_smali.sh <apktool_dir> <out_dir> [jadx]` (necesita `jadx` y `protoc`); entradas de 2.27.2.2: `WA-APK-BETA/2.27.2.2/apktool-base` y `2.27.2.2-business/apktool-base` |
| Diff de dos builds | `python3 diff_versions.py OLD/schema.json NEW/schema.json out.md OLD NEW`; añade `map` a la regex de normalización para la corrección del contenedor de map (6.2) |
| Comprobar un recuento de clases | `grep -rlE 'newMessageInfo\|RawMessageInfo' <apktool_dir> --include=*.smali` menos rutas de librerías (5.4 de este reporte: 1102 y 971) |
| Leer los valores de un enum | Abre el smali del enum nombrado por el `enum:<id>` del campo y lee las cadenas de constantes y los ordinales (5.3) |
| Validar | `protoc --proto_path=<dir> --descriptor_set_out=/dev/null <file>` |

Los directorios de investigación del research archive para 2.27.2.2 son `Tools/proto-extractor/research/2.27.2.2/` (consumer) y `.../2.27.2.2-business/` (Business). `NOTE.md` y `diff-from-2.26.49.6.md` están en el directorio consumer, `diff-from-2.26.49.5-business.md` en el de Business. Los directorios hasta 2.26.48.10 provienen de ejecuciones completas de jadx y están incompletos (2.2).

---

## 10. Descargas

Ambos archivos son reconstrucción propia de este proyecto, **no archivos de Meta ni un esquema oficial**. Cada uno empieza con un comentario de cabecera que lo dice. Son el `whatsapp-deobfuscated.proto` del research archive para 2.27.2.2 con esa cabecera antepuesta; `protoc` acepta ambos.

| Archivo | Build | Mensajes / enums | Líneas |
|---|---|---|---|
| [whatsapp-2.27.2.2.proto](/downloads/proto/whatsapp-2.27.2.2.proto) | consumer `com.whatsapp` | 1102 / 256 | 9,910 |
| [whatsapp-2.27.2.2-business.proto](/downloads/proto/whatsapp-2.27.2.2-business.proto) | Business `com.whatsapp.w4b` | 971 / 256 | 8,979 |

Qué esperar al leerlos:

| Elemento | Regla de lectura |
|---|---|
| Ids de tipo como `C0260DAz` | Ids de clase ofuscados de 2.27.2.2, válidos solo para este build |
| Tipos renombrados | `inferred` (sección 8); verificar duplicados |
| Nombres `fieldN` y `<group>__<number>` | Marcadores, no nombres de WhatsApp (3.4) |
| Enums `<id>_UNSET = 0` | Stubs sin valores (5.3) |
| `int32 /* open enum */` | Enum abierto, clase desconocida (3.4) |
| `syntax = "proto2"` | Presencia y etiquetas tal como se leen del build |

---

## 11. Notas / límites

Todo el análisis es estático (smali de apktool, jadx sobre smali seleccionado, la salida del extractor del research archive). Nada se ha probado contra un servidor en vivo, no se interceptó tráfico y ningún campo de este reporte es `tested`; si el cliente lee o escribe un campo nuevo concreto queda fuera de esta página y se indica, donde se sabe, en los reportes temáticos enlazados.

No re-verificado aquí: la extracción en sí (no re-ejecuté `extract_from_smali.sh`); re-conté clases, campos, etiquetas, enums y estadísticas de name-map a partir de los archivos de salida del research archive, volví a hacer grep de los recuentos de clases smali (5.4), re-ejecuté el algoritmo de diff con normalización de map (6.2) y recalculé las comparaciones de conjuntos de valores de enum y de consumer frente a Business.

| # | Elemento desconocido o no verificado | Tier |
|---|---|---|
| 1 | Por qué una ejecución completa de jadx descarta unas 390 de unas 1075 clases protobuf (y por qué el comentario del script dice unas 1130) | `unknown` |
| 2 | Mecanismo detrás de los 240 stubs de enum sin valores; la explicación del renderizado de enums de jadx viene del README del research archive y no se re-verificó | `inferred` |
| 3 | Clases enum concretas de los 132 campos de enum abierto consumer / 47 Business | `unknown` |
| 4 | Nombres reales de los 83 / 84 slots `fieldN` y de todos los miembros de oneof (`<group>__<number>`) | `unknown` |
| 5 | Qué clase es la dueña de un nombre real que `name_map` da a varias clases (38 nombres en consumer) | `unknown` |
| 6 | Nombres reales de los grandes contenedores sin mapear (`C0260DAz`, `PXV`, `C0241DAd`, `C0258DAx`, `C0257DAw`): tomados de los reportes temáticos, no de `name_map` | `inferred` |
| 7 | Antigüedad del proto de referencia de Cobalt importado | `unknown` |
| 8 | Las 2 clases antiguas consumer y 1 Business que quedaron sin pareja en el diff normalizado para map no se inspeccionaron | `unknown` |
| 9 | Constructores directos de `RawMessageInfo`: 4 y 8 sitios encontrados, 12 clases nombradas para 2.26.49.6; no conciliado | `unknown` |
| 10 | Significado del bit `0x80` y de los demás flags de la palabra de tipo que el extractor ignora (solo se decodifican `0x3F`, `0x1000` y el rango de oneof 51..101) | `unknown` |
| 11 | Propósito de las clases sin pareja o nuevas `PYU`, `C0557Xvz`, `PWM`, `C0415PVs`, `C0400PVd`, los campos de álbum de `PXT`, el id de emparejamiento de agente de `C28Y` (nombres de campo `found`, roles inferidos o abiertos) | `inferred` / `unknown` |
| 12 | Si `D6Y` es nueva o reestructurada: no existe ninguna clase de 2.26.49.6 con esa forma, la forma antigua no se conoce | `unknown` |
| 13 | Renombrados de campo, cambios de tipo del mismo tipo base y cambios de valores de enum entre builds (invisibles para el diff, 6.3) | `unknown` |
| 14 | Directorios de investigación 2.26.38.10 a 2.26.48.10: ¿cambiarían si se re-extrajeran por la ruta smali?; no hay APK antiguos ni decompilaciones locales | `unknown` |
| 15 | Deltas específicos de Business más allá de las tres clases solo Business (5.2): el diff de Business muestra los mismos cambios no-map que consumer, otras diferencias no examinadas | `unknown` |

Reglas de versión: los recuentos y deltas son 2.27.2.2 frente a 2.26.49.6 (consumer) y 2.26.49.5 (Business); los ids ofuscados de la sección 7 son ids de 2.27.2.2 y los ids "antiguos" de los archivos diff del research archive son ids de 2.26.49.6 / 2.26.49.5. `Q32` y `XWING` son el enum de emparejamiento contrastado en [WA_LINKED_DEVICE_PAIRING.md](./WA_LINKED_DEVICE_PAIRING.md) en 2.27.2.2.
