<!-- src-sha1: 8b2f10253bd337d3e36fef994f7fffa55697efcf -->
# WhatsApp Codificación de Nodo Binario — Full RE Report
**Versión:** 2.26.36.1 (re-verificado byte a byte idéntico en 2.26.45.10, 2.26.47.6) | **Fecha:** 2026-12-03
**Alcance:** codec de stanza binario-XMPP por debajo del transporte: byte de flags del frame, tabla de tag bytes, layout del nodo (`LIST`), escalera de compresión de strings, codificación de JID (JID_INTEROP/AD_JID/JID_PAIR), diccionario de tokens v3, mapa de clases ofuscadas a través de tres builds, discrepancias Cobalt (Web/Desktop) vs Android

---

## 1. Resumen

Esta es la capa de cable justo debajo del [transporte Noise de `chatd`](WA_NOISE_TRANSPORT.md): la secuencia de bytes que un frame de transporte lleva como payload, y hacia/desde la cual [USync](WA_USYNC.md) y todos los demás namespaces de IQ/stanza se serializan en última instancia. No es el transporte (framing/cifrado, ver `WA_NOISE_TRANSPORT.md`) ni los cuerpos protobuf que viajan dentro de los blobs `<enc>` — este codec solo convierte un árbol de stanza (nombre de tag, mapa de atributos, contenido) en bytes compactos y de vuelta.

RE estático de WhatsApp Android, cotejado contra **Cobalt**, una reimplementación en Java del cliente WhatsApp Web/Desktop (paquete `stanza.binary`: `StanzaTags`/`StanzaTokens`/`StanzaWriter`/`StanzaReader`/`StanzaSizer`/`StanzaPackedFormat`). Cobalt apunta a Web/Desktop; este informe es el APK de Android. Los tag bytes, la escalera de compresión, las formas de JID, el layout del nodo y el diccionario de tokens son **found** (clases citadas abajo) y re-verificados byte a byte idénticos en tres builds independientes de Android. No se reproducen claves, tokens, JIDs ni el contenido del diccionario en su totalidad (ver la referencia de spec cruda `info.md` en el brain para los arrays completos).

### 1.1 Componentes principales

| Rol | Clase en 2.26.36.1 | Clase en 2.26.45.10 | Clase en 2.26.47.6 | Contraparte en Cobalt |
|---|---|---|---|---|
| Decoder (bytes → árbol) | `C261810k` | `LX/14D` | `LX/12t` | `StanzaReader` |
| Encoder (árbol → bytes) | `C40841lI` | `LX/1rw` | `LX/1m8` | `StanzaWriter` |
| Tablas del diccionario de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` | `StanzaTokens` |
| Mapa de búsqueda inversa de tokens | `C41311m3` (entradas `C41451mH`) | no relocalizada (`unknown`) | no relocalizada (`unknown`) | índice hash de `StanzaTokens` |
| Cabecera de intro/handshake (lleva la versión del diccionario) | `C40361kE` (`.A04`) | no relocalizada (`unknown`) | no relocalizada (`unknown`) | n/a (transporte) |
| Tipo de nodo/atributo decodificado | `C0PF` / `C0PD` | no relocalizada en esta pasada | no relocalizada en esta pasada | `Stanza` / `StanzaAttribute` |
| Interfaz del decoder | n/a registrada | `LX/14C` | `LX/12s` | n/a |
| Contenedor placeholder del decoder | n/a registrada | `LX/14B` | `LX/12q` | n/a |

Todos los roles son **found** por lectura de smali/jadx en cada versión listada, salvo las dos filas marcadas `unknown` (no relocalizadas en las pasadas de 2.26.45.10/2.26.47.6 — no necesarias para confirmar el formato de cable, se dejan abiertas).

---

## 2. Byte de flags del frame (`found`)

Cada stanza codificada va precedida de una cabecera de flags de 1 byte, leída/escrita por el decoder/encoder de arriba:

| Máscara de bits | Significado | Evidencia |
|---|---|---|
| **`& 2`** | El payload está comprimido con DEFLATE. El decoder infla cuando está activo (re-anteponiendo el byte de flags antes de inflar vía `InflaterInputStream`). | Rama de inflado del decoder; coincide con `StanzaReader.COMPRESSION_FLAG = 2` de Cobalt |
| **`& 1`** | Flag de fragmentación. El decoder lanza `"server to client stanza fragmentation not supported"` cuando está activo. | Mismo literal de string presente textualmente en la clase decoder en las tres versiones revisadas (2.26.36.1 `C261810k`, 2.26.45.10 `LX/14D`, 2.26.47.6 `LX/12t`) |

El encoder siempre escribe `0x00` en este byte en la ruta saliente (`DeflaterOutputStream` existe para la ruta comprimida pero no es ejercitada por el writer en ningún build revisado) — **la compresión es solo entrante** en la práctica. Coincide con la emisión de flags `writeByte(0)` de Cobalt.

---

## 3. Tag bytes (`found`)

El byte inicial de cada valor codificado selecciona su forma. Los enteros multi-byte son **big-endian**. Valores de byte confirmados idénticos (hex, leídos directamente del smali) en los tres builds: `0xf4`/`0xf7`/`0xf8`/`0xf9`/`0xfa`/`0xfb`/`0xfc`/`0xfd`/`0xfe`/`0xff`, y `0xec` como inicio del rango `DICTIONARY_0..3`.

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
listSize    = readListSize(read())          // 0, o 248 -> u8, o 249 -> u16
tag         = read(); if tag == 2 -> null    // marcador de fin de stream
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
| 4 | Longitud UTF-8 `< 128` y empaquetable: cada char `[0-9]`/`-`/`.` | NIBBLE_8 (`255`) |
| 4b | Longitud UTF-8 `< 128`, no empaquetable en nibble, cada char `[0-9A-F]` (mayúscula) | HEX_8 (`251`) |
| 5 | En cualquier otro caso: UTF-8 con prefijo de longitud | BINARY_8 (`252`, `<256`), BINARY_20 (`253`, `<1 MiB`), BINARY_32 (`254`, si no) |

Los strings empaquetados (NIBBLE_8/HEX_8) almacenan dos caracteres por byte, nibble alto primero. El bit alto del byte de longitud (`0x80`) marca un conteo de caracteres impar, de modo que `nibbleCount = byteCount*2 - oddBit`. Alfabeto de nibble (lado de escritura): `0-9`, `- = 10`, `. = 11`. Alfabeto hex: `0-9`, `A-F = 10..15`.

---

## 6. Codificación de JID (`found`)

```
interop JID             -> 244, user(str), device(u16), integrator(u16), 0x00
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

Coincide con las constantes `DOMAIN_WHATSAPP/LID/HOSTED/HOSTED_LID` de Cobalt.

### 6.2 JID_INTEROP (`244`)

Se reconstruye como `"{integrator}-{user}:{device}@interop"`. El byte de dominio final debe ser `0x00` — el decoder lanza `"invalid domain received for JID_INTEROP tuple"` en caso contrario.

---

## 7. Diccionario de tokens — versión 3 (`found`)

Las tablas de tokens (de un solo byte, equivalente a `A00`, 236 entradas con índice 0 reservado; de doble byte, equivalente a `A01`, `String[4][256]`) son el diccionario **v3** en los tres builds revisados. La versión viaja como el 4º byte de la cabecera de intro del transporte:

| Variante | Bytes | Byte de versión de diccionario |
|---|---|---|
| Multi-dispositivo / web | `"WA" 0x06 0x03` | `0x03` |
| Móvil | `"WA" 0x05 0x03` | `0x03` |

Coincide con `StanzaTokens.DICTIONARY_VERSION = 3` de Cobalt. Las tablas del APK se verifican por muestreo byte a byte idénticas, en orden, a los `SINGLE_BYTE_TOKENS` v3 de Cobalt y a los cuatro arrays `DICTIONARY_*_TOKENS` (Cobalt usa `""` donde el APK usa `null` en el índice 0). Tokens de un solo byte representativos (índice = valor): `1=xmlstreamstart`, `2=xmlstreamend`, `3=s.whatsapp.net`, `4=type`, `6=from`, `7=receipt`, `8=id`, `9=notification`, `22=xmlns`, `25=iq`, `29=enc`, `41=get`, `80=pkmsg`, `84=ping`, `85=w:p`, `98=call`, `123=usync`. Los arrays completos de 236 + 4×256 no se reproducen aquí (ver spec cruda en el brain).

No re-verificado en 2.26.45.10/2.26.47.6 (`unknown`): la clase de cabecera de intro (`C40361kE` en 2.26.36.1) no fue relocalizada en ninguna de las dos pasadas posteriores, por lo que el byte de versión de diccionario en sí no fue re-confirmado en el cable más allá de 2.26.36.1 — solo se confirmó la estructura y los valores semilla de las *tablas* de tokens.

---

## 8. Verificación entre builds (`found`)

Tres pasadas independientes de RE estático, cada una una lectura directa de smali/jadx contra un decode de apktool (sin ejecución completa de jadx sobre el APK entero, según la regla de seguridad del repo):

| Build | Método | Resultado |
|---|---|---|
| 2.26.36.1 | Lectura completa de `java_src/` con jadx | Derivación base: todo §2–§7 arriba |
| 2.26.45.10 | Lectura directa de smali (decode de apktool presente; sin nueva decompilación completa) | Byte a byte idéntico a la base. Solo cambiaron los nombres ofuscados |
| 2.26.47.6 | Lectura directa de smali (existe un árbol jadx completo para este build en `WA-APK-BETA/sources/`, usado solo para una verificación de vocabulario hermana no relacionada — no para este codec) | Byte a byte idéntico a la base y a 2.26.45.10. Solo cambiaron los nombres ofuscados |

No se encontró ningún cambio de protocolo en ninguno de los tres builds: los mismos tag bytes, la misma tabla de tokens de un solo byte de 236 entradas, el mismo layout de diccionario de doble byte `String[4][256]`, la misma cadena de guarda de fragmentación del decoder, la misma lógica de ramas del encoder para JID_INTEROP/AD_JID/JID_PAIR (el encoder de 2.26.47.6 aún condiciona la rama JID_PAIR a `getAgent()==0 && getDevice()==0 && isProtocolCompliant()`, cayendo a AD_JID en caso contrario).

### 8.1 Rotación de nombres ofuscados (`found`, causa `inferred`)

Solo cambiaron los nombres entre builds, no la estructura ni el comportamiento (la rotación en sí es **found**; atribuirla a un re-mapeo normal de ProGuard/R8 por build, en lugar de a cualquier otra causa, es **inferred**):

| Rol | 2.26.36.1 | 2.26.45.10 | 2.26.47.6 |
|---|---|---|---|
| Decoder | `C261810k` | `LX/14D` | `LX/12t` |
| Encoder | `C40841lI` | `LX/1rw` | `LX/1m8` |
| Diccionario de tokens | `AbstractC41321m4` | `LX/1sj` | `LX/1mv` |
| Interfaz del decoder | — | `LX/14C` | `LX/12s` |
| Contenedor placeholder del decoder | — | `LX/14B` | `LX/12q` |

El nombre interno del encoder, `"frame-tree-node-writer"`, es **found** ya en la base de 2.26.36.1 (no es nuevo). Lo nuevo en 2.26.47.6 es el literal de diagnóstico más largo construido sobre él: `"frame-tree-node-writer/writeJid/failed to write jid: "` (**found**, literal de string; el nombre base más corto es anterior a este build, solo el sufijo de ruta de fallo `writeJid` se confirma por primera vez aquí).

El estilo de nomenclatura de dos letras/token corto (`14D`, `1rw`, `1sj`, `14B`, `14C`, `12t`, `1m8`, `1mv`, `12q`, `12s`) difiere estilísticamente del estilo más largo `C#####xN` de 2.26.36.1, lo que sugiere que el propio esquema de nomenclatura del obfuscador cambió entre esos builds, no solo el mapeo (**inferred**, no confirmado independientemente contra una versión intermedia).

---

## 9. Discrepancias Cobalt (Web) vs Android (señaladas)

| # | Discrepancia | Android (este codec) | Cobalt (Web/Desktop) | Estado |
|---|---|---|---|---|
| 1 | Tag byte de JID_INTEROP | **244** | 245 | `found` en el APK; `245` no aparece en ninguna parte de la ruta encoder/decoder de Android |
| 2 | Tag de JID_FB | Ausente — sin tag de JID dedicado para Facebook/Messenger | **246** | `found`; `245` y `246` están ambos ausentes del codec de Android. El direccionamiento interop/hospedado en Android pasa por `244` (interop) o `247` (AD_JID con dominio hospedado) |
| 3 | Ranura 12 del alfabeto de nibble (lado de decodificación) | Mapea a `':'` (`0x3A`) | Carácter de reemplazo (`U+FFFD`) | `found`; los **encoders** de ambas plataformas solo emiten `10`/`11` (`-`/`.`), así que esto solo importa al decodificar un string de nibble enviado por el servidor que contenga `:` |

Estas tres son **inferred** como divergencias de plataforma/versión (Cobalt sigue a Web/Desktop; otros clientes de terceros también documentan `245`/`246` para sus propios objetivos), no errores en ninguna de las dos implementaciones — para el cable de Android, los valores del APK en §3/§6 rigen. Una reconciliación definitiva Web-vs-Android requeriría una captura en vivo en cada plataforma; no se tomó ninguna (**unknown**, nada **tested** en este informe — todo el análisis aquí es estático).

---

## 10. Incógnitas

| Elemento | Estado | Notas |
|---|---|---|
| Clase del mapa de búsqueda inversa de tokens en 2.26.45.10 / 2.26.47.6 | `unknown` | No relocalizada en ninguna de las dos pasadas; no necesaria para confirmar el formato de cable |
| Clase de cabecera de intro (portadora de la versión de diccionario) en 2.26.45.10 / 2.26.47.6 | `unknown` | No relocalizada; el byte de versión de diccionario `0x03` por lo tanto solo está confirmado en 2.26.36.1, no re-confirmado en el cable en los dos builds posteriores |
| Clases de tipo de nodo/atributo decodificado en 2.26.45.10 / 2.26.47.6 | `unknown` | No relocalizadas en esta pasada |
| Divergencias Cobalt-vs-Android (§9), reconciliación en vivo | `unknown` | No se tomó ninguna captura de cable/tráfico en ninguna plataforma; los tres elementos señalados son observaciones solo estáticas |
| Cambio de esquema de nomenclatura del obfuscador (estilo de token corto vs. estilo largo `C#####xN`) | `inferred` | Observado entre 2.26.36.1 y 2.26.45.10/47.6; no confirmado contra un build intermedio, así que si el cambio fue gradual o un único release no está establecido |
| Si el sufijo de ruta de fallo `writeJid` (`"frame-tree-node-writer/writeJid/failed to write jid: "`) existía antes de 2.26.47.6 | `unknown` | El nombre base `"frame-tree-node-writer"` está confirmado en 2.26.36.1; solo este sufijo de diagnóstico más largo se confirma por primera vez en 2.26.47.6, los builds anteriores no fueron específicamente revisados con grep para el sufijo |

---

## Evidencia

**found**: clases del decoder, del encoder y del diccionario de tokens, tag bytes, byte de flags del frame, layout del nodo, escalera de compresión de strings, formas de codificación de JID, y versión de diccionario 3 — todas citadas por nombre de clase y por build en §1 y §8, cotejadas contra el paquete `stanza.binary` de Cobalt. Los valores de byte y la estructura son idénticos en los tres builds revisados (2.26.36.1, 2.26.45.10, 2.26.47.6); solo rotan los nombres de clase ofuscados entre builds (**inferred**: re-mapeo normal de ProGuard/R8 por build). **inferred**: las tres discrepancias Cobalt-vs-Android en §9 como divergencias de plataforma/versión en lugar de errores. **unknown**: el mapa de búsqueda inversa y las clases de cabecera de intro más allá de 2.26.36.1 (§1.1, §10); la reconciliación en vivo de las discrepancias de Cobalt (§9, §10). Todo el análisis es estático (lectura jadx/smali); no se capturó ni interceptó ningún tráfico en ningún build.

Referencias cruzadas: [`WA_NOISE_TRANSPORT.md`](WA_NOISE_TRANSPORT.md) (el transporte que enmarca y cifra estos bytes; también la fuente de la cabecera de intro/versión de diccionario), [`WA_USYNC.md`](WA_USYNC.md) (un consumidor de IQ binario de este codec).
