<!-- src-sha1: 8ae340d2c370ca8ac37de305e65b42a783c1f775 -->
# WhatsApp Codificación de Nodo Binario — Full RE Report
**Versión:** 2.27.2.2 (base 2.26.36.1; re-verificado en 2.26.45.10, 2.26.47.6, 2.26.48.10, 2.26.49.6; formato de cable sin cambios salvo donde se indica) | **Fecha:** 2026-12-31
**Alcance:** codec de stanza binario-XMPP por debajo del transporte: byte de flags del frame, tabla de tag bytes, layout del nodo (`LIST`), escalera de compresión de strings, codificación de JID (JID_INTEROP/AD_JID/JID_PAIR), diccionario de tokens v3, mapa de clases ofuscadas a través de varios builds, discrepancias Cobalt (Web/Desktop) vs Android

---

## 1. Resumen

Esta es la capa de cable justo debajo del [transporte Noise de `chatd`](WA_NOISE_TRANSPORT.md): la secuencia de bytes que un frame de transporte lleva como payload, y hacia/desde la cual [USync](WA_USYNC.md) y todos los demás namespaces de IQ/stanza se serializan en última instancia. No es el transporte (framing/cifrado, ver `WA_NOISE_TRANSPORT.md`) ni los cuerpos protobuf que viajan dentro de los blobs `<enc>` — este codec solo convierte un árbol de stanza (nombre de tag, mapa de atributos, contenido) en bytes compactos y de vuelta.

RE estático de WhatsApp Android, cotejado contra **Cobalt**, una reimplementación en Java del cliente WhatsApp Web/Desktop (paquete `stanza.binary`: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt apunta a Web/Desktop; este informe es el APK de Android. Los tag bytes, la escalera de compresión, las formas de JID, el layout del nodo y el diccionario de tokens son **found** (clases citadas abajo) y re-verificados en builds independientes de Android; los tag bytes, el layout del nodo, los flags del frame y la versión del diccionario no cambian hasta 2.27.2.2, pero los ordinales de tokens de un solo byte por encima de ~42 se desplazaron en 2.26.48.10 y cambiaron los detalles de JID_INTEROP/nibble/DEFLATE saliente (señalados en línea, §2/§5/§6/§7). Re-verificado 2.27.2.2 (árbol consumer, lectura de smali; árbol Business no leído, nada **tested**). No se reproducen claves, tokens, JIDs ni el contenido del diccionario en su totalidad (ver la referencia de spec cruda `info.md` en el research archive para los arrays completos).

### 1.1 Componentes principales

| Rol | Clase en 2.26.36.1 | Clase en 2.26.45.10 | Clase en 2.26.47.6 | Clase en 2.27.2.2 | Contraparte en Cobalt |
|---|---|---|---|---|---|
| Decoder (bytes → árbol) | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` (`smali/`) (2.27.2.2) | `StanzaReader` |
| Encoder (árbol → bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` (`smali_classes2/`) (2.27.2.2) | `StanzaWriter` |
| Tablas del diccionario de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` (`smali_classes2/`) (2.27.2.2) | `StanzaTokens` |
| Mapa de búsqueda inversa de tokens | `C41311m3` (entradas `C41451mH`) | no relocalizada (`unknown`) | no relocalizada (`unknown`) | holder singleton `X/1o6` (mapa estático `A00`, string de guarda null `"tokenReverseLookup"`), entrada `X/1oh` (2.27.2.2) | índice hash de `StanzaTokens` |
| Cabecera de intro/handshake (lleva la versión del diccionario) | `C40361kE` (`.A04`) | no relocalizada (`unknown`) | no relocalizada (`unknown`) | `X/1jx` (`.A04()`) (2.27.2.2) | n/a (transporte) |
| Tipo de nodo/atributo decodificado | `C0PF` / `C0PD` | no relocalizada en esta pasada | no relocalizada en esta pasada | no relocalizada (`unknown`) | `Stanza` / `StanzaAttribute` |
| Interfaz del decoder | n/a registrada | `LX/14C` | `LX/12s` | no relocalizada (`unknown`) | n/a |
| Contenedor placeholder del decoder | n/a registrada | `LX/14B` | `LX/12q` | no relocalizada (`unknown`) | n/a |

Todos los roles son **found** por lectura de smali/jadx en cada versión listada, salvo las filas marcadas `unknown`/"no relocalizada" (no necesarias para confirmar el formato de cable, se dejan abiertas). Los builds intermedios (2.26.48.10: decoder `X/C11H`, encoder `X/C39201o8`, diccionario `X/AbstractC39681ov`; 2.26.49.6: diccionario `X/1mY`, codec `X/14Y`) no son columnas aquí. El holder de búsqueda inversa y la clase de cabecera de intro fueron relocalizados en 2.26.48.10/2.27.2.2 (**found**); el holder inline `C39671ou`/`C39761p5` de 2.26.48.10 no es una afirmación de cambio estructural, R8 renombra en cada build (**inferred**). Las etiquetas de campo de entrada `isDouble`/`dictTag`/`index` para `X/1oh` son una lectura **inferred** del uso de los campos.

---

## 2. Byte de flags del frame (`found`)

Cada stanza codificada va precedida de una cabecera de flags de 1 byte, leída/escrita por el decoder/encoder de arriba:

| Máscara de bits | Significado | Evidencia |
|---|---|---|
| **`& 2`** | El payload está comprimido con DEFLATE. El decoder infla cuando está activo (re-anteponiendo el byte de flags antes de inflar vía `InflaterInputStream`). | Rama de inflado del decoder; coincide con `StanzaReader.COMPRESSION_FLAG = 2` de Cobalt |
| **`& 1`** | Flag de fragmentación. El decoder lanza `"server to client stanza fragmentation not supported"` cuando está activo. | Mismo literal de string presente textualmente en la clase decoder en todas las versiones revisadas (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`, 2.26.48.10 `C11H`, 2.27.2.2 `X/15j` donde aparece dos veces; `X/15j.Bko` prueba `& 2` y luego `& 1`) |

La ruta saliente por defecto escribe `0x00` en este byte — la compresión es **solo entrante por defecto**. Coincide con la emisión de flags `writeByte(0)` de Cobalt. (cambiado en 2.27.2.2: la afirmación anterior de que el writer nunca ejercita `DeflaterOutputStream` es incorrecta desde 2.26.48.10; el encoder tiene una ruta DEFLATE saliente condicionada por flag: `X/1nE.DEg(node)` llama a `DEh(node, 1)`, y `DEh` prueba `flags & 2`, escribe una cabecera de 1 byte `0x02` más un cuerpo `DeflaterOutputStream` cuando está activo, y si no escribe `0` — **found**; si algún caller pasa el flag activo no está establecido, `unknown`.)

---

## 3. Tag bytes (`found`)

El byte inicial de cada valor codificado selecciona su forma. Los enteros multi-byte son **big-endian**. Valores de byte confirmados idénticos (hex, leídos directamente del smali) en todos los builds revisados (2.26.36.1 a 2.27.2.2): `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, y `0xec` como inicio del rango `DICTIONARY_0..3` (2.27.2.2: `packed-switch` del decoder `0xec..0xef` y `0xfa..0xff` en `X/15j`; ninguna constante `0xf5`/`0xf6` en `X/15j` ni `X/1nE`).

| Byte (dec / hex) | Nombre | Cuerpo | Notas |
|---|---|---|---|
| **0** / `0x00` | LIST_EMPTY / ausente / fin de stream | (ninguno) | El reader devuelve vacío con 0; el writer escribe un `0` desnudo |
| **1..235** | SINGLE_BYTE_TOKEN | — | El byte mismo es el índice en la tabla de tokens de un solo byte; string completo en un byte |
| **236** / `0xec` | DICTIONARY_0 | `index:u8` en la ranura 0 de la tabla del diccionario | Inicio del rango de 4 ranuras de tag de diccionario |
| **237** | DICTIONARY_1 | `index:u8` en la ranura 1 de la tabla del diccionario | |
| **238** | DICTIONARY_2 | `index:u8` en la ranura 2 de la tabla del diccionario | |
| **239** | DICTIONARY_3 | `index:u8` en la ranura 3 de la tabla del diccionario | |
| **244** / `0xf4` | JID_INTEROP | `(user:str, device:u16, integrator:u16, domain:u8=0)` | Ver §6 |
| **247** / `0xf7` | AD_JID (JID multi-dispositivo) | `(domain:u8, device:u8, user:str)` | Ver §6 |
| **248** / `0xf8` | LIST_8 | `count:u8` | |
| **249** / `0xf9` | LIST_16 | `count:u16` (BE) | |
| **250** / `0xfa` | JID_PAIR | `(user:str \| 0x00, server:str)` | Ver §6 |
| **251** / `0xfb` | HEX_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9A-F]` | |
| **252** / `0xfc` | BINARY_8 | `(len:u8, payload)` | |
| **253** / `0xfd` | BINARY_20 | `(len:u20 en 3 bytes, payload)` | |
| **254** / `0xfe` | BINARY_32 | `(len:u32, payload)` | |
| **255** / `0xff` | NIBBLE_8 | `(lenAndOddBit:u8, payload)`, nibbles `[0-9]` + `-`/`.` | |

El decoder rechaza cualquier byte inicial `>= 240` que no sea una de las formas anteriores.

---

## 4. Layout del nodo (stanza) (`found`)

Un nodo es `LIST(size)`, luego `description`, luego atributos, luego contenido opcional.

```
listSize    = readListSize(read())          // 0, or 248 -> u8, or 249 -> u16
tag         = read(); if tag == 2 -> null    // stream-end marker
description = readString(tag)
attrCount   = ((listSize - 2) + (listSize % 2)) / 2
for each attr: key = readString(read()); value = readAttrValue(read())
if listSize % 2 == 1 -> node has no content (odd size)
else content tag = read():
   0 | 248 | 249   -> child-node list
   252 | 253 | 254  -> binary blob (u8 / u20 / u32 length)
   255 | 251        -> packed nibble / hex string
   else              -> readString(tag)   (token / dict / utf8)
```

Contabilidad de la ranura `size`: **1** (description) + **2 por atributo** (clave + valor) + **1** ranura de contenido opcional. Un `size` **impar** significa que el nodo no tiene contenido. El encoder refleja esta estructura de forma idéntica; el orden de inserción de atributos se preserva mediante un `LinkedHashMap`.

---

## 5. Escalera de compresión de strings (`found`)

Cada description, clave de atributo, valor de atributo y contenido de texto pasa, en orden, por:

| Paso | Regla | Resultado |
|---|---|---|
| 1 | Coincidencia exacta en el mapa de tokens inverso de un solo byte | 1 byte (el índice, `1..235`) |
| 2 | Coincidencia exacta en uno de los 4 diccionarios de doble byte | 2 bytes (tag `236..239` + índice) |
| 3 | La ranura admite un JID y el string se parsea como tal | Codificado como tag de JID (§6) |
| 4 | Longitud UTF-8 `< 128` y empaquetable: cada char `[0-9]`/`-`/`.` (cambiado en 2.26.48.10, confirmado en 2.27.2.2: también `:`, empaquetado como nibble `12`) | NIBBLE_8 (`255`) |
| 4b | Longitud UTF-8 `< 128`, no empaquetable en nibble, cada char `[0-9A-F]` (mayúscula) | HEX_8 (`251`) |
| 5 | En cualquier otro caso: UTF-8 con prefijo de longitud | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, si no) |

Los strings empaquetados (NIBBLE_8/HEX_8) almacenan dos caracteres por byte, nibble alto primero. El bit alto del byte de longitud (`0x80`) marca un conteo de caracteres impar, de modo que `nibbleCount = byteCount*2 - oddBit`. Alfabeto de nibble (lado de escritura): `0-9`, `- = 10`, `. = 11`, `: = 12` (el caso de escritura `:`=12 es nuevo en 2.26.48.10, `X/1nE.A06` `packed-switch 0x2d..0x3a` en 2.27.2.2; los builds anteriores emitían solo `10`/`11`). Alfabeto hex: `0-9`, `A-F = 10..15` (solo mayúsculas). Bit de conteo impar: `(len & 1) << 7 | byteCount` (2.27.2.2, `X/1nE.A06`). Tamaños de lista: `0` -> `0x00`, `<256` -> `0xf8`, `<65536` -> `0xf9`, si no error `"list too long; count="`; umbrales binarios `<256` / `<0x100000` / si no (**found**, 2.27.2.2 `X/1nE.A04`/`A06`).

---

## 6. Codificación de JID (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
interop group JID       -> 244, user(str), 0x0000, 0x0000, 0x02         (new in 2.26.48.10, confirmed 2.27.2.2)
agent>0 || device>0      -> 247, domainByte(u8), device(u8), user(str)     (AD_JID)
otherwise                 -> 250, (user(str) | 0x00 if empty), server(str)   (JID_PAIR)
```

### 6.1 Byte de dominio de AD_JID (máscara)

| Bit / valor | Significado |
|---|---|
| `& 1` | Selecciona el espacio de direcciones LID |
| `& 128` | Selecciona el espacio de direcciones de negocio hospedado |
| `0` | `s.whatsapp.net` |
| `1` | `lid` |
| `128` | `hosted` |
| `129` | `hosted.lid` |

Coincide con las constantes `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` de Cobalt. 2.27.2.2: el decoder `X/15j.A02` prueba `& 1` y `& 0x80`; el encoder escribe `0x80` para hospedado (`X/1nE.A00`) (**found**). Nueva observación en 2.27.2.2 (**found**; si es nueva respecto a 49.6 es `unknown`): `X/15j.A02` compara el id de dispositivo `0x63` (99) con el flag de hospedado y, si no coincide, registra `"Hosted flag mismatch on jid; user="` / `"invalid-hosted-flag"` y continúa.

### 6.2 JID_INTEROP (`244`)

Se reconstruye como `"{integrator}-{user}:{device}@interop"`. (cambiado en 2.26.48.10, confirmado en 2.27.2.2: el byte de dominio final es `0x00` para un JID interop normal **o** `0x02` para un JID de grupo interop, que se decodifica como `interop.g.us` y requiere dispositivo 0 e integrator 0, si no `"invalid interop group jid, invalid device or integrator ID, device="`; cualquier otro byte lanza `"invalid domain received for JID_INTEROP tuple: "` (`X/15j.A03`, **found**). El texto anterior permitía solo `0x00`.)

---

## 7. Diccionario de tokens — versión 3 (`found`)

Las tablas de tokens (de un solo byte, equivalente a `A00`, 236 entradas con índice 0 reservado; de doble byte, equivalente a `A01`, `String[4][256]`) son el diccionario **v3** en todos los builds revisados (2.27.2.2: `X/1o7.<clinit>` reserva `0xec` = 236 ranuras de un solo byte, índice 0 null, `A01` = 4 × 256, 0 nulls; **found**). La versión viaja como el 4º byte de la cabecera de intro del transporte:

| Variante | Bytes | Byte de versión de diccionario |
|---|---|---|
| Multi-dispositivo / web | `"WA" 0x06 0x03` | `0x03` (2.27.2.2: `X/1jx.A04()` construye `0x57,0x41,0x06,0x03`, **found**) |
| Móvil | `"WA" 0x05 0x03` | `0x03` (no localizado en ningún build posterior a 2.26.36.1, `unknown`) |

Coincide con `StanzaTokens.DICTIONARY_VERSION = 3` de Cobalt; "4º byte = versión de diccionario" es una nomenclatura **inferred** a partir del valor. Las tablas del APK se verificaron por muestreo byte a byte idénticas, en orden, a los arrays v3 de Cobalt en 2.26.36.1 (Cobalt usa `""` donde el APK usa `null` en el índice 0). (cambiado en 2.26.48.10, mismos ordinales en 2.27.2.2: esa paridad ya no se cumple para toda la tabla: los índices `<=41` son estables, pero los tokens por encima de ~índice 42 se desplazaron; la paridad con Cobalt v3 y con 49.6/48.10 más allá de los tokens de sonda es **unknown**, código fuente de Cobalt no re-revisado.) Tokens de un solo byte representativos (índice = valor), 2.27.2.2 (calculados con un simulador de const-string/aput de `<clinit>`, **found**): estables: `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `5=participant`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `42=read`; desplazados respecto a 2.26.36.1: `50=skmsg`, `83=pkmsg` (antes 80), `86=ping` (antes 84), `87=w:p` (antes 85), `100=call` (antes 98), `121=usync` (antes 123); `118=lid` (no listado antes aquí). Los arrays completos de 236 + 4×256 no se reproducen aquí (ver spec cruda en el research archive).

El byte de versión de diccionario en 2.26.45.10/2.26.47.6 no fue re-confirmado (clase de cabecera de intro no relocalizada entonces); relocalizada en 2.26.48.10 (`C38691mt.A04()` que devuelve `{87,65,6,3}`) y 2.27.2.2 (`X/1jx`).

---

## 8. Verificación entre builds (`found`)

Cinco pasadas de RE estático (2.26.36.1, 2.26.45.10, 2.26.47.6 abajo; 2.26.48.10, 2.26.49.6, 2.27.2.2 añadidas después, ver las tres últimas filas), cada una una lectura directa de smali/jadx contra un decode de apktool (sin ejecución completa de jadx sobre el APK entero, según la regla de seguridad del repo):

| Build | Método | Resultado |
|---|---|---|
| 2.26.36.1 | Lectura completa de `java_src/` con jadx | Derivación base: todo §2–§7 arriba |
| 2.26.45.10 | Lectura directa de smali (decode de apktool presente; sin nueva decompilación completa) | Byte a byte idéntico a la base. Solo cambiaron los nombres ofuscados |
| 2.26.47.6 | Lectura directa de smali (existe un árbol jadx completo para este build en `WA-APK-BETA/sources/`, usado solo para una verificación de vocabulario hermana no relacionada — no para este codec) | Byte a byte idéntico a la base y a 2.26.45.10. Solo cambiaron los nombres ofuscados |
| 2.26.48.10 | Lectura directa de jadx de ese árbol | Tags/flags/layout sin cambios; **cambios de contenido vs la base**: los tokens de un solo byte por encima de ~42 se desplazaron, byte final de interop-group `2`, el encoder empaqueta `:` como nibble 12, DEFLATE saliente condicionado por flag; holder de búsqueda inversa y cabecera de intro relocalizados |
| 2.26.49.6 | Re-revisión de smali | Los ordinales de tokens de sonda coinciden con 48.10 (`pkmsg=83`, `ping=86`, `w:p=87`, `call=100`, `usync=121`); cabecera de intro, rama `:`=12 y DEFLATE saliente no re-leídos allí |
| 2.27.2.2 | Re-revisión de smali, árbol consumer (Business no leído) | Codec sin cambios vs 48.10/49.6; solo se movieron los nombres de clase y el layout del holder de búsqueda inversa; los elementos no re-leídos en 49.6 quedan confirmados (cabecera de intro, `:`=12, DEFLATE saliente) |

(cambiado en 2.27.2.2: la afirmación anterior de "ningún cambio de protocolo en tres builds / misma tabla de 236 entradas" vale solo de 2.26.36.1 a 2.26.47.6. Sin cambios en todos los builds: tag bytes, tamaño de tabla de 236 entradas y layout `String[4][256]`, la cadena de guarda de fragmentación y la compuerta de JID_PAIR. El encoder de 2.26.47.6 condiciona la rama JID_PAIR a `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, cayendo a AD_JID en caso contrario; la compuerta de 2.27.2.2 se leyó como `agent>0 || device>0` -> AD_JID, si no JID_PAIR, `X/1nE.A00`.)

### 8.1 Rotación de nombres ofuscados (`found`, causa `inferred`)

Solo cambiaron los nombres entre builds, no la estructura ni el comportamiento (la rotación en sí es **found**; atribuirla a un re-mapeo normal de ProGuard/R8 por build, en lugar de a cualquier otra causa, es **inferred**):

| Rol | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 | 2.27.2.2 |
|---|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` | `X/15j` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` | `X/1nE` |
| Diccionario de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `X/1o7` |
| Interfaz del decoder | — | `LX/14C` | `LX/12s` | no relocalizada |
| Contenedor placeholder del decoder | — | `LX/14B` | `LX/12q` | no relocalizada |

El nombre interno del encoder, `"frame-tree-node-writer"`, es **found** ya en la base de 2.26.36.1 (no es nuevo). Lo nuevo en 2.26.47.6 es el literal de diagnóstico más largo construido sobre él: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, literal de string; el nombre base más corto es anterior a este build, solo el sufijo de ruta de fallo `writeJid` se confirma por primera vez aquí). Aún presente en 2.27.2.2 (`X/1nE.smali` línea 337, **found**).

El estilo de nomenclatura de dos letras/token corto (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) difiere estilísticamente del estilo más largo `C#####xN` de 2.26.36.1, lo que sugiere que el propio esquema de nomenclatura del obfuscador cambió entre esos builds, no solo el mapeo (**inferred**, no confirmado independientemente contra una versión intermedia).

---

## 9. Discrepancias Cobalt (Web) vs Android (señaladas)

| # | Discrepancia | Android (este codec) | Cobalt (Web/Desktop) | Estado |
|---|---|---|---|---|
| 1 | Tag byte de JID_INTEROP | **244** | 245 | `found` en el APK; `245` no aparece en ninguna parte de la ruta encoder/decoder de Android |
| 2 | Tag de JID_FB | Ausente — sin tag de JID dedicado para Facebook/Messenger | **246** | `found`; `245` y `246` están ambos ausentes del codec de Android. El direccionamiento interop/hospedado en Android pasa por `244` (interop) o `247` (AD_JID con dominio hospedado) |
| 3 | Ranura 12 del alfabeto de nibble | Mapea a `':'` (`0x3A`) al decodificar | Carácter de reemplazo (`U+FFFD`) | `found`; (cambiado en 2.26.48.10, confirmado en 2.27.2.2: el **encoder** de Android ahora también emite `12` para `:` (`X/1nE.A06`); en 2.26.36.1 emitía solo `10`/`11` (`-`/`.`). El lado encoder de Cobalt no fue re-revisado: `unknown`) |

Estas tres son **inferred** como divergencias de plataforma/versión (Cobalt sigue a Web/Desktop; otros clientes de terceros también documentan `245`/`246` para sus propios objetivos), no errores en ninguna de las dos implementaciones — para el cable de Android, los valores del APK en §3/§6 rigen. Una reconciliación definitiva Web-vs-Android requeriría una captura en vivo en cada plataforma; no se tomó ninguna (**unknown**, nada **tested** en este informe — todo el análisis aquí es estático).

---

## 10. Incógnitas

| Elemento | Estado | Notas |
|---|---|---|
| Clase del mapa de búsqueda inversa de tokens en 2.26.45.10 / 2.26.47.6 | `unknown` | No relocalizada en ninguna de las dos pasadas; relocalizada en 2.26.48.10 y 2.27.2.2 (`X/1o6` / `X/1oh`, **found**) |
| Clase de cabecera de intro (portadora de la versión de diccionario) en 2.26.45.10 / 2.26.47.6 | `unknown` | No relocalizada entonces; relocalizada en 2.26.48.10 y 2.27.2.2 (`X/1jx.A04()`, `0x03`, **found**). La variante móvil `"WA" 05 03` no está localizada en ningún build posterior a 2.26.36.1 (`unknown`) |
| Clases de tipo de nodo/atributo decodificado en 2.26.45.10 / 2.26.47.6 / 2.27.2.2 | `unknown` | No relocalizadas; también las clases de interfaz/placeholder del decoder en 2.27.2.2 |
| Tabla de tokens completa idéntica a 2.26.49.6/48.10 y a Cobalt v3 | `unknown` | Solo se compararon tokens de sonda (2.27.2.2); el resto `inferred` sin cambios. La identidad byte a byte con Cobalt de la era 2.26.36.1 no se cumple por encima de ~índice 42 |
| Si algún caller saliente activa el flag DEFLATE (`X/1nE.DEh(node, flags & 2)`) | `unknown` | La ruta de envío por defecto pasa `1` (flag `0`); sin captura de cable |
| Codec de Business (`com.whatsapp.w4b`) 2.27.2.2 | `unknown` | Árbol Business no leído en este refresh |
| Divergencias Cobalt-vs-Android (§9), reconciliación en vivo | `unknown` | No se tomó ninguna captura de cable/tráfico en ninguna plataforma; los tres elementos señalados son observaciones solo estáticas |
| Cambio de esquema de nomenclatura del obfuscador (estilo de token corto vs. estilo largo `C#####xN`) | `inferred` | Observado entre 2.26.36.1 y 2.26.45.10/47.6; no confirmado contra un build intermedio, así que si el cambio fue gradual o un único release no está establecido |
| Si el sufijo de ruta de fallo `writeJid` (`"frame-tree-node-writer/writeJid/failed to write jid: "`) existía antes de 2.26.47.6 | `unknown` | El nombre base `"frame-tree-node-writer"` está confirmado en 2.26.36.1; solo este sufijo de diagnóstico más largo se confirma por primera vez en 2.26.47.6, los builds anteriores no fueron específicamente revisados con grep para el sufijo |

---

## Evidencia

**found**: clases del decoder, del encoder y del diccionario de tokens, tag bytes, byte de flags del frame, layout del nodo, escalera de compresión de strings, formas de codificación de JID, y versión de diccionario 3 — todas citadas por nombre de clase y por build en §1 y §8, cotejadas contra el paquete `stanza.binary` de Cobalt. Los valores de byte y la estructura de los tags, los flags del frame, el layout del nodo y el layout del diccionario son idénticos en todos los builds revisados (2.26.36.1 a 2.27.2.2); los ordinales de tokens de un solo byte por encima de ~42, el byte de JID de grupo interop, `:`=12 del encoder y el DEFLATE saliente condicionado por flag cambiaron en 2.26.48.10 y no cambian en 2.27.2.2 (**found**); los nombres de clase ofuscados rotan en cada build (**inferred**: re-mapeo normal de ProGuard/R8 por build). **inferred**: las tres discrepancias Cobalt-vs-Android en §9 como divergencias de plataforma/versión en lugar de errores. **unknown**: clases de tipo de nodo/atributo decodificado, paridad de tabla completa con Cobalt v3, la cabecera móvil `05 03`, Business 2.27.2.2, reconciliación en vivo de las discrepancias de Cobalt (§9, §10). Todo el análisis es estático (lectura jadx/smali); no se capturó ni interceptó ningún tráfico en ningún build.

Referencias cruzadas: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (el transporte que enmarca y cifra estos bytes; también la fuente de la cabecera de intro/versión de diccionario), [`WA_USYNC.md`](WA_USYNC.md) (un consumidor de IQ binario de este codec).
