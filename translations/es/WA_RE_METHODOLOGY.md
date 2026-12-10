<!-- src-sha1: ae34c169efbb118439caa717ddad061bb04ba698 -->
# WhatsApp Metodología de RE y Herramientas — Full RE Report
**Versión:** 2.26.49.6 | **Fecha:** 2026-12-10
**Alcance:** El pipeline de análisis estático y las herramientas detrás de cada reporte en este repositorio — desempaquetado de APK, extracción de librerías nativas (Superpack), recuperación de nombres ofuscados, reconstrucción de esquemas protobuf, decompilación nativa masiva, y decodificación de configuración/criptografía binaria

---

## 1. Resumen

Cada reporte en este repositorio se produce con el mismo pipeline subyacente, ejecutado de nuevo en cada versión nueva del APK. Esta página documenta ese pipeline y las herramientas detrás de él, en el orden en que un APK recién obtenido pasa por ellas. Todo esto es **estático**: nada aquí se conecta a un servidor real de WhatsApp, envía un mensaje, o intercepta tráfico — consistente con la nota de "todo el análisis es estático" de cada otro reporte. Las herramientas que requieren un dispositivo/cuenta real (instrumentación con Frida, captura en el dispositivo) deliberadamente **no** se cubren en esta página; son una categoría separada y más acotada, usada para un puñado de hallazgos específicos, y están fuera del alcance de este escrito.

| # | Etapa | Herramienta | Produce |
|---|---|---|---|
| 1 | Desempaquetado de APK | `apktool` | smali, recursos, manifest, librerías nativas (comprimidas) |
| 2 | Extracción de librerías nativas | Emulación de Superpack (§3) | los archivos `.so` reales, byte exactos |
| 3 | Recuperación de nombres ofuscados | `smali-deobfuscator` (§4) | mapa de nombres de clase/método |
| 4 | Reconstrucción de APK deofuscado | `wa-deobfuscate-apk` (§5) | un APK que se abre legible en jadx/Ghidra |
| 5 | Reconstrucción de esquema protobuf | `proto-extractor` (§6) | un único `.proto` para todo el formato de cable |
| 6 | Decompilación nativa masiva | `native-decompile` (§7) | C por función + fuente restaurado para librerías nativas |
| 7 | Decodificación de configuración binaria | `params-map-decoder` (§8) | estructura de tabla AB-props/feature-flag |
| 8 | Esquemas de criptografía/codificación | `wa-decrypt` (§9) | un registro ejecutable de cada esquema de criptografía de cable/dispositivo recuperado |

---

## 2. Desempaquetado del APK

Decompilación estándar `apktool d <apk>` — smali, `res/`, `AndroidManifest.xml`, `assets/`, y `lib/<abi>/` (librerías nativas, aún comprimidas con Superpack, ver §3). Este es el punto de partida para cada herramienta abajo; nada aquí es novedoso, simplemente tiene que correr antes que todo lo demás.

---

## 3. Extracción de las librerías nativas (Superpack)

### 3.1 El problema

`lib/arm64-v8a/` de WhatsApp incluye `libsuperpack.so` + un payload `libs.so`, no las librerías nativas reales directamente. `libsuperpack.so` es un **loader** de descompresión: el esquema "Superpack" de Meta comprime las librerías nativas reales en un contenedor personalizado (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) incrustado en la sección `.data` de `libs.so`, descomprimido en tiempo de ejecución en el almacenamiento privado de la app. Un desempaquetado plano de `apktool` nunca ve los originales descomprimidos — solo el stub del loader y el archivo todavía empaquetado.

### 3.2 Extracción basada en dispositivo (el enfoque histórico)

El enfoque pragmático usado por herramientas de terceros antes de que existiera un método estático: instalar el APK en un emulador o dispositivo rooteado, lanzarlo una vez para que se autodescomprima, y luego `adb pull` los archivos `.so` ya planos desde el directorio de datos privados de la app. Varias herramientas públicas implementan esto (no mantenidas en este repositorio, solo referenciadas): `duperpack` (workflow de GitHub Actions, ~15 min/ejecución, hecho a medida para WhatsApp/Instagram/Messenger) y el enfoque `desuperpacking-meta-superpacked-apks` (emulador reDroid). `SUPERPACK-EXTRACTOR` intenta un parseo estático puro del formato de contenedor `.spo` pero estaba incompleto para arm64 a la fecha de su última revisión.

### 3.3 Extracción sin dispositivo emulando el descompresor del vendor (el método realmente usado)

En lugar de hacer ingeniería inversa del codec de compresión de Meta, este repositorio ejecuta el propio `libsuperpack.so` de Meta (arm64) bajo el emulador de CPU **Unicorn** y deja que él mismo desempaquete el archivo — sin dispositivo, sin Frida, sin Android. Resultado: **84 de 84 librerías byte exactas** (verificadas con sha256 contra ground truth extraído de dispositivo), reproducido de forma independiente dos veces.

**Entradas** (nunca commiteadas — los binarios del APK son propietarios y están en gitignore):
```bash
unzip split_config.arm64_v8a.apk 'lib/arm64-v8a/*'   # -> libs.so, libsuperpack.so
# the archive = the ELF .data section of libs.so (readelf -S libs.so to find offset/size)
python3 -c "d=open('libs.so','rb').read(); open('archive.bin','wb').write(d[0x3d0:0x3d0+0xe9e01a])"
```

**Uso:**
```bash
pip install --user unicorn
ulimit -v 8000000
nice -n 19 python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR
python3 verify_emu.py OUT_DIR /path/to/ground-truth-libs
```
~2.5 minutos en un núcleo de CPU, pico de RSS del host ~0.3 GB, salida: 84 archivos / 66 MB.

**Cómo funciona, en breve:** un cargador ELF del lado del host mapea los segmentos `LOAD` de `libsuperpack.so` y aplica las relocalizaciones; un pequeño subconjunto de libc en Python respalda sus imports (familia malloc, funciones mem/str, `mmap` anónimo, TLS para el canario del stack-protector); `pthread_create`/mutex/cond se implementan de forma cooperativa (sin hilos reales, round-robin determinista); el comparador guest de `qsort` corre como un pequeño merge sort estable compilado a mano en el lado guest (Unicorn no puede anidar `emu_start`, así que un callback guest no puede llamar de vuelta a código guest de la forma normal). El código del vendor entonces simplemente se llama directamente: una llamada de registro de driver (normalmente hecha por `JNI_OnLoad`), luego `open(archive, "spo", …)` para decodificar todo el stream en 4 hilos de trabajo emulados, luego una llamada `next()` por registro para producir cada librería, con su propio xxhash verificado contra el índice del contenedor a medida que sale.

**Límites:** atado al `libsuperpack.so` de una build (los offsets de función están hardcodeados por versión); solo la ruta `spo`/`so` está conectada (las rutas respaldadas por archivo no lo están); esto es emulación del binario del vendor, no un codec documentado — reproduce la salida sin explicar el formato.

---

## 4. Recuperación de nombres ofuscados

WhatsApp incluye código ofuscado con Redex: las clases se leen `LX/C66432yA;`, los métodos `A00`, los campos `A0O`, con `.source` y el `@Metadata` de Kotlin eliminados. Lo que sobrevive es el propio logging de la app: muchos métodos registran una etiqueta `"<NombreClaseReal>/<métodoReal> …"`, y ese string se encuentra dentro del mismo método que nombra. `smali-deobfuscator` extrae estas etiquetas.

```bash
# 1) build the map from an extracted APK's smali dirs
python3 deobfuscate_names.py build <project>/smali <project>/smali_classes* -o name-map.json

# 2) look names up (both directions + substring grep)
python3 lookup.py name-map.json 'LX/0Xb;'          # obfuscated -> readable + methods
python3 lookup.py name-map.json ConnectionThread   # readable -> obfuscated class(es)
python3 lookup.py name-map.json --grep Handshake

# 3) annotate smali in place with readable-name comments (still reassembles)
python3 deobfuscate_names.py annotate <smali-dir> --map name-map.json
```

Independiente de la versión (se reejecuta por build); una corrida reciente (2.26.38.10) mapeó 17,328 de 103,064 clases y 1,608 métodos. Solo son recuperables las clases/métodos que registran su propio nombre — las clases de infraestructura con mucho logging salen casi completamente nombradas, las clases puras de datos/modelo no salen en absoluto. Los ids ofuscados cambian en cada build, así que un `LX/…;` dado debe buscarse de nuevo por versión en lugar de reutilizarse de un reporte anterior.

---

## 5. Reconstrucción de un APK deofuscado

`wa-deobfuscate-apk` consume el mapa de nombres de §4 y reconstruye un APK donde cada clase recuperada con confianza se renombra a `Lcom/whatsapp/deob/<NombreLegible>__<leafOriginal>;` (el id del leaf ofuscado original se mantiene en el nombre, así que siempre es trazable hacia atrás) y cada referencia a ella se reescribe de forma consistente. Los métodos se anotan (comentarios `# >> method: <nombre>`) en lugar de renombrarse, ya que renombrar requeriría resolver cada sitio de despacho virtual/heredado, lo cual no es seguro de hacer automáticamente.

```bash
python3 deobfuscate_apk.py --project <apktool-project> --map name-map.json -o out-deob.apk --rebuild
```

El resultado se abre en jadx/JEB/Ghidra con nombres de clase reales en lugar de ids `LX/…;`. `--rebuild` usa `apktool b` + un keystore de desarrollo descartable + `zipalign`/`apksigner`; la capa nativa `lib/` se reempaqueta sin tocar, así que permanece byte idéntica.

---

## 6. Reconstrucción del esquema protobuf

Los mensajes de cable de WhatsApp son protobuf-lite. Cada clase de mensaje codifica su propio esquema en una sola llamada: `GeneratedMessageLite.newMessageInfo(DEFAULT_INSTANCE, "<info-string>", objArr)`. El info string es un stream `RawMessageInfo` de protobuf-lite (números de campo, tipos de wire, layout de oneof/hasbits); el `Object[]` paralelo lleva los nombres de campo y las referencias de clase para campos enum/mensaje-repetido/oneof/map. `proto-extractor` decodifica ambos y reconstruye el esquema completo como un único `.proto` válido para protoc (`proto2`) más un `schema.json` legible por máquina.

```bash
python3 wa_proto_extractor.py <java_src_dir> <out_dir>
python3 wa_proto_extractor.py --test   # self-check: decode + print ClientPayload
```

Recuperado exactamente: número de campo, nombre, tipo de wire, etiqueta (opcional/repetido), agrupación oneof, tipos clave/valor de map, valores de enum. No recuperable: los **nombres de tipo** de mensaje/enum (el APK está ofuscado hasta p. ej. `C39321ha`) — el grafo de campos en sí está completamente enlazado y es navegable sin importar eso. Esta es la fuente de cada tabla de campos proto en los reportes de este repositorio.

---

## 7. Decompilación nativa masiva

`native-decompile` es el pipeline de Ghidra detrás de la fuente reconstruida y los números de cobertura de `WA_NATIVE_LIBS.md`. Las entradas son las 84 librerías byte exactas de §3.

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` decompila **cada** función de una librería y escribe el C crudo más un índice de funciones (dirección, nombre, tamaño, flags, cantidad de llamadores, callees, strings referenciados). `make_plan.py` entonces agrupa las librerías pequeñas completas y divide en chunks las grandes (cualquier librería que supere 2.5 MB de C crudo se reduce a sus exports más un cierre de callees de profundidad 3, excluyendo nombres de aspecto bibliotecario) en trabajos dimensionados para una pasada de restauración. La salida de decompile crudo es `found` (salida directa de herramienta); los nombres/comentarios restaurados son `inferred` a menos que la confianza de una función esté marcada como HIGH (justificada por strings, un algoritmo reconocido, o un nombre JNI) — nada de esta etapa está `tested` en tiempo de ejecución. Ver `WA_NATIVE_LIBS.md` §1 para la cobertura actual por librería.

---

## 8. Decodificación de tablas de configuración binaria

WhatsApp incluye `assets/params_map_v4_u{1,2,4,6}.txt` — a pesar de la extensión `.txt`, esto **no es texto ni está encriptado**: un mapa binario little-endian de id de parámetro → slot de almacenamiento, fragmentado por ancho de valor. `params-map-decoder` parsea y valida la estructura.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Imprime el header (verificación de magic, versión, cantidad de parámetros, hash de contenido, shorts de metadata) y las entradas decodificadas (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). Esto recupera solo el *layout* de la tabla — los valores por defecto reales viven en otro lugar del blob de mobileconfig, y el significado exacto de los shorts de metadata del header y de la búsqueda por par de offset es `unknown`.

---

## 9. Kit de esquemas de criptografía/codificación

`wa-decrypt` es un registro consciente de la versión de cada esquema de encriptación o codificación de cable/dispositivo de WhatsApp que este repositorio ha recuperado, cada uno fundamentado en una ruta de evidencia específica, con un núcleo en Python (CLI + librería) y un port a JS para uso en cliente/Baileys. Un esquema se publica como `implemented` solo una vez que es ejecutable y está probado; los esquemas con parámetros sin resolver se publican como `partial` o `stub` en lugar de fabricar un resultado.

| Esquema | Categoría | Estado | Qué hace |
|---|---|---|---|
| `pwd_wa11` | wire | implemented | Contraseña 2FA `#PWD_WA:11`: AES-256-GCM envuelto en RSA-PKCS1/OAEP |
| `message_secret` | wire | implemented | Bind de message-secret de edición/reacción/encuesta: HKDF-SHA256 → AES-256-GCM |
| `media_enc` | wire | implemented | Media `.enc`: mediaKey → HKDF → AES-256-CBC + HMAC truncado |
| `acs_token` | device | implemented | Decodificar `acs_token_WA_*.xml` en el dispositivo |
| `crypt15` | device | partial | Backup `.crypt15`: HKDF(rootKey) → AES-256-GCM sobre zlib(sqlite); necesita la clave de backup |
| `call_keys` | wire | partial | Cadena HKDF-SHA256 de llamada/SRTP |
| `waffle_token` | wire | stub | Envoltorio de token de integridad WASafe; KDF/payload aún unknown |
| `opaque` | wire | stub | Login con contraseña OPAQUE; layouts de KE1/KE2/KE3 aún abiertos |

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list
PYTHONPATH=. python3 -m wa_decrypt.cli info pwd_wa11
PYTHONPATH=. python3 -m wa_decrypt.cli run media_enc --in image.enc media_key=hex:<32B> media_type=str:image
```

No se almacenan claves, tokens ni contraseñas reales de WhatsApp en el kit — solo la lógica del esquema. Ver la propia sección Baileys de cada reporte para las mismas construcciones aplicadas a un tipo de mensaje específico.

---

## 10. Scripts de extracción más acotados, específicos por tema

Scripts puntuales que alimentaron un solo reporte o auditoría en lugar del pipeline general de arriba:

| Script | Extrae | Alimenta |
|---|---|---|
| `ab-props-android-extraction` | Valores por defecto de feature-flag/AB-prop de tablas smali + registro de Stable-ID + sitios de llamada de MobileConfig | `WA_AB_PROPS.md` |
| `wam-daily-extraction` | Catálogo de campos id numérico `WamDaily` ↔ nombre Falco | `WA_WAM_ANALYTICS.md` |
| `message-context-info-audit` | Esquema de `messageContextInfo`/`BotMetadata`/`sessionTransparencyMetadata`/TEEResponse | `WA_META_AI.md` |
| `protocol-message-audit` | Validación de campo/comportamiento de `ProtocolMessage` | `WA_MESSAGE_SECRETS.md` |
| `message-stanza-extension-extraction` | Inventario de manejadores de nodo hijo/atributo de stanza de mensaje | `WA_MESSAGE_STANZA_EXTENSIONS.md` |
| `apk-link-audit` | Trazado de literal a sitio de llamada de `wa.me`/`api.whatsapp.com` | Verificaciones de cobertura de deep-link en varios reportes |
| `build-ai-index` | El índice de máquina propio de este repositorio (no datos de WhatsApp) | `AI_INDEX.json`/`INDEX.md` para el brain mismo |
| `dav1d-fuzzing` | Harness de fuzzing de cobertura para el decodificador AV1 en la ruta de media entrante | `WA_MEDIA_UPLOAD.md` §15 |

---

## 11. Fuera de alcance en esta página

El brain de este repositorio también mantiene un conjunto más pequeño de herramientas de **runtime** — loggers de stanza basados en Frida, togglers de feature-flag, y una pasada de recuperación de nombres que enganchan una app real en un dispositivo de prueba rooteado — usadas para un puñado de hallazgos específicos en otras partes de estos reportes (siempre declaradas inline como tal, nunca presentadas como estáticas). Deliberadamente no se documentan aquí: esta página cubre el pipeline offline y repetible que produjo la mayor parte de la evidencia de este repositorio, consistente con la nota de "todo el análisis es estático" en cada otro reporte.

---

## Mantenimiento

Esta página resume el tooling documentado en el directorio `Tools/` del brain. Actualizarla cuando el uso o los resultados de una herramienta cambien materialmente, o cuando se agregue una nueva etapa de pipeline.
