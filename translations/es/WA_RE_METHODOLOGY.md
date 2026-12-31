<!-- src-sha1: 7be10564e9c7215ad9434cc0334684f6dea71da2 -->
# WhatsApp Metodología de RE y Herramientas — Full RE Report
**Versión:** 2.27.2.2 | **Fecha:** 2026-12-31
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
| 9 | Orquestación + registro por versión | `wa-reconstruct`, `build-ai-index` (§11) | una ejecución reanudable por build, luego se reconstruye el índice legible por máquina |

§12 es el catálogo completo del directorio `Tools/` del research archive (nombre, propósito, one-liner de uso); §11 es el runbook por build. Los tiers siguen el `IMPORTANT.md` del research archive: `found` (salida directa de herramienta), `tested` (ejecutado contra ground truth), `inferred`, `unknown`.

---

## 2. Desempaquetado del APK

Decompilación estándar `apktool d <apk>` — smali, `res/`, `AndroidManifest.xml`, `assets/`, y `lib/<abi>/` (librerías nativas, aún comprimidas con Superpack, ver §3). Este es el punto de partida para cada herramienta abajo; nada aquí es novedoso, simplemente tiene que correr antes que todo lo demás.

**Regla de seguridad de memoria (guía del research archive, 2.26.45.10 / `found` como incidente operativo, no como resultado de herramienta):** nunca ejecutes una decompilación Java completa del APK con `jadx`. Una corrida completa de ~85k clases en una build de este tamaño ya hizo caer/reiniciar la máquina de análisis. La regla no tiene excepciones:

| Necesidad | Hacer | Por qué |
|---|---|---|
| Recursos, manifest, todo el smali | `apktool d` (decodificación completa, no `--no-res`) | no es pesado para la JVM; 120k+ archivos smali de un APK de 170 MB se decodificaron sin problemas de memoria |
| Semántica a nivel Java más allá del smali | extraer **un** `classesN.dex` (`unzip -j <apk> classesN.dex`) y ejecutar el wrapper `bin/jadx` solo sobre ese archivo | el `Main-Class` del manifest de `jadx-*-all.jar` es `jadx.gui.JadxGUI`, así que `java -jar` lanza la GUI; usa el wrapper |
| Una sola clase | llevar su `.smali` a un directorio temporal, reensamblarlo a un dex autónomo de una clase con `smali.jar`, y ejecutar jadx sobre él | sub-segundo y trivial en memoria; usado para la clase contenedora `WamDaily` |
| Cualquier paso de decompilación | revisar `free -h` antes y después | |
| `apktool: command not found` en un shell no interactivo | `java -jar <path>/apktool_3.0.2.jar d -f -o <out> <apk>` | el wrapper no siempre está en el `PATH` |

**Valida el árbol decodificado antes de confiar en la salida de cualquier herramienta:** el destino debe contener un `AndroidManifest.xml` de nivel superior (revisa `package=`) más `smali`, `smali_classes2`, ... un directorio por DEX. Apuntar una herramienta a una carpeta de proyecto estilo Gradle/Android-Studio (`app/src/main/...`) en lugar de una salida real de `apktool` produce en silencio resultados vacíos/nulos en vez de un error. Desde el refresco de 2.27.2.2 el research archive mantiene sus árboles de solo lectura en `WA-APK-BETA/<version>/apktool-base` (consumer) y `WA-APK-BETA/<version>-business/apktool-base`.

---

## 3. Extracción de las librerías nativas (Superpack)

### 3.1 El problema

`lib/arm64-v8a/` de WhatsApp incluye `libsuperpack.so` + un payload `libs.so`, no las librerías nativas reales directamente. `libsuperpack.so` es un **loader** de descompresión: el esquema "Superpack" de Meta comprime las librerías nativas reales en un contenedor personalizado (`SUPERPACK_OB`, magic `0x05ABAF0150C00100`) incrustado en la sección `.data` de `libs.so`, descomprimido en tiempo de ejecución en el almacenamiento privado de la app. Un desempaquetado plano de `apktool` nunca ve los originales descomprimidos — solo el stub del loader y el archivo todavía empaquetado.

### 3.2 Extracción basada en dispositivo (el enfoque histórico)

El enfoque pragmático usado por herramientas de terceros antes de que existiera un método estático: instalar el APK en un emulador o dispositivo rooteado, lanzarlo una vez para que se autodescomprima, y luego `adb pull` los archivos `.so` ya planos desde el directorio de datos privados de la app. Varias herramientas públicas implementan esto (no mantenidas en este repositorio, solo referenciadas): `duperpack` (workflow de GitHub Actions, ~15 min/ejecución, hecho a medida para WhatsApp/Instagram/Messenger) y el enfoque `desuperpacking-meta-superpacked-apks` (emulador reDroid). `SUPERPACK-EXTRACTOR` intenta un parseo estático puro del formato de contenedor `.spo` pero estaba incompleto para arm64 a la fecha de su última revisión.

### 3.3 Extracción sin dispositivo emulando el descompresor del vendor (el método realmente usado)

En lugar de hacer ingeniería inversa del codec de compresión de Meta, este repositorio ejecuta el propio `libsuperpack.so` de Meta (arm64) bajo el emulador de CPU **Unicorn** y deja que él mismo desempaquete el archivo — sin dispositivo, sin Frida, sin Android. Resultado (2.26.49.6): **84 de 84 librerías byte exactas** (verificadas con sha256 contra ground truth extraído de dispositivo), reproducido de forma independiente dos veces. En 2.27.2.2 el mismo `spemu.py` sin modificar produce **89 librerías** (2.27.2.2, ver 3.4).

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
~2.5 minutos en un núcleo de CPU, pico de RSS del host ~0.3 GB, salida: 84 archivos / 66 MB (cifras de 2.26.49.6; no se registraron el tiempo ni el tamaño de la corrida de 2.27.2.2).

**Cómo funciona, en breve:** un cargador ELF del lado del host mapea los segmentos `LOAD` de `libsuperpack.so` y aplica las relocalizaciones; un pequeño subconjunto de libc en Python respalda sus imports (familia malloc, funciones mem/str, `mmap` anónimo, TLS para el canario del stack-protector); `pthread_create`/mutex/cond se implementan de forma cooperativa (sin hilos reales, round-robin determinista); el comparador guest de `qsort` corre como un pequeño merge sort estable compilado a mano en el lado guest (Unicorn no puede anidar `emu_start`, así que un callback guest no puede llamar de vuelta a código guest de la forma normal). El código del vendor entonces simplemente se llama directamente: una llamada de registro de driver (normalmente hecha por `JNI_OnLoad`), luego `open(archive, "spo", …)` para decodificar todo el stream en 4 hilos de trabajo emulados, luego una llamada `next()` por registro para producir cada librería, con su propio xxhash verificado contra el índice del contenedor a medida que sale.

**Límites:** atado al `libsuperpack.so` de una build (los offsets de función están hardcodeados por versión; los offsets hardcodeados siguieron funcionando sin cambios en 2.27.2.2, ver 3.4); solo la ruta `spo`/`so` está conectada (las rutas respaldadas por archivo no lo están); esto es emulación del binario del vendor, no un codec documentado — reproduce la salida sin explicar el formato. La guía 2.26.45.10 del research archive listaba la "extracción estática byte exacta del contenedor superpack" como problema abierto (solo un `.spo` capturado en dispositivo daba tamaños de tier `found`; un índice estático por sí solo no podía recuperar los límites por archivo); la ruta de emulación de arriba cierra eso para la extracción en sí (2.26.49.6 `tested` contra ground truth de dispositivo), mientras que el codec/layout de header propio del contenedor sigue sin explicarse (`unknown`). El diff estático a nivel de índice (`Tools/superpack-extraction/extract_libs_so_archive.py`, sin dispositivo) sigue siendo la forma barata de comparar el tamaño y el índice del contenedor de dos builds antes de una emulación completa.

### 3.4 Re-ejecución en 2.27.2.2 (2.27.2.2)

| Elemento | 2.26.49.6 | 2.27.2.2 (consumer) | Tier |
|---|---|---|---|
| Offset / tamaño de `.data` de `libs.so` (= archivo) | `0x3d0` / `0xe9e01a` (15,327,258 B) | `0x3d0` / `0xec1870` (15,472,752 B); `libs.so` pesa 15,474,904 B | found (`readelf -S`) |
| Tamaño de `libsuperpack.so` | 220,920 B | 220,920 B (sha256 `fe24d809…`; la build Business tiene el mismo hash) | found |
| Registros / librerías desempaquetadas | 84 | **89** (`spemu.py` sin cambios, exit 0, verificación xxhash por registro del vendor activa) | found |
| Verificación | sha256 vs librerías extraídas de dispositivo | sin ground truth de dispositivo para esta build: solo la verificación xxhash propia del vendor, sin comparar con sha256 | found (método), no `tested` |

Frente a 2.26.49.6 el research archive registra 63 cambiadas, 20 byte-idénticas, 6 nuevas (`libar-bundle6`, `libar-bundle7`, `libavif_utils_wa`, `libdgw-tigon-service`, `libmlock`, `libtranscription_executorch`) y 1 eliminada (`libwa_sandboxed_gifimage`). Los hechos ELF por librería (tamaño, sha256, exports, NEEDED, build-id, estado vs. la anterior) provienen de `Tools/native-decompile/lib_facts.py` hacia `native-libs/research/2.27.2.2/facts.json`. No se hizo diff de si el layout del header/índice de `libs.so` cambió más allá del tamaño de la sección.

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

Independiente de la versión (se reejecuta por build); la última corrida registrada en el research archive es de 2.26.38.10 (no existe un mapa de nombres de 2.27.2.2 en `Tools/smali-deobfuscator/research/`), que mapeó 17,328 de 103,064 clases y 1,608 métodos. Solo son recuperables las clases/métodos que registran su propio nombre — las clases de infraestructura con mucho logging salen casi completamente nombradas, las clases puras de datos/modelo no salen en absoluto. Los ids ofuscados cambian en cada build, así que un `LX/…;` dado debe buscarse de nuevo por versión en lugar de reutilizarse de un reporte anterior.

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
extract_from_smali.sh <apktool_dir> <out_dir> [jadx]   # 2.26.49.x and later: feed jadx only the protobuf-class smali, then extractor + deobfuscate.py + protoc
python3 diff_versions.py OLD_schema.json NEW_schema.json OUT.md OLD_label NEW_label   # name-independent version diff
```

Recuperado exactamente: número de campo, nombre, tipo de wire, etiqueta (opcional/repetido), agrupación oneof, tipos clave/valor de map, valores de enum. No recuperable solo desde el APK: los **nombres de tipo** de mensaje/enum (el APK está ofuscado hasta p. ej. `C39321ha`) — el grafo de campos en sí está completamente enlazado y es navegable sin importar eso. `deobfuscate.py` recupera parte de ellos con nombres reales comparando huellas de nombre/número de campo contra el `.proto` de WhatsApp-Web vendorizado de Cobalt (solo tipos que coinciden; el resto conserva su id ofuscado; `inferred` por coincidencia estructural salvo que la firma de nombres de campo sea exacta). Esta es la fuente de cada tabla de campos proto en los reportes de este repositorio.

**2.27.2.2 (found, estático):** la ejecución de `extract_from_smali.sh` sobre el `base.apk` consumer da **1102 mensajes / 256 enums**, `protoc` OK (2.26.49.6: 1087 / 248); Business 2.27.2.2: 971 / 256 (Business 2.26.49.5: 959 / 248). `deobfuscate.py` mapeó 459 mensajes + 150 enums a nombres reales en la build consumer. `diff_versions.py` empareja clases por una firma independiente del nombre (número de campo, tipo, etiqueta), porque los nombres de clase rotan por build: 1046 idénticas, 37 cambiadas (similitud >= 0.6), 16 sin emparejar (nuevas o muy cambiadas) vs 2.26.49.6; Business 924 / 30 / 15. Un campo de tipo map aparece como "cambiado" cuando cambió el tipo de clave/valor del map en la normalización del extractor, así que revisa la fila antes de llamarlo un cambio de wire. Las corridas con jadx completo detrás de los directorios de investigación hasta 2.26.48.10 pierden unas 390 de ~1075 clases protobuf y están incompletas; la ruta smali es la referencia desde 2.26.49.6.

---

## 7. Decompilación nativa masiva

`native-decompile` es el pipeline de Ghidra detrás de la fuente reconstruida y los números de cobertura de `WA_NATIVE_LIBS.md`. Las entradas son las librerías byte exactas de §3 (84 para 2.26.49.6; 89 para 2.27.2.2 (2.27.2.2), las 89 volcadas con Ghidra).

```bash
# one lib, into a throwaway Ghidra project (throttle externally, e.g. nice/CPUQuota)
run_one.sh <lib.so> <out_root> [maxmem]   # (GHIDRA_INSTALL_DIR / JAVA_HOME override the defaults) runs ExportAll.java headless -> <lib>.c + <lib>.functions.tsv

# split the raw decompile into agent-sized restoration jobs
make_plan.py <decompiled_root> <plan.json> [max_kb] [restore_list]
```

`ExportAll.java` decompila **cada** función de una librería y escribe el C crudo más un índice de funciones (dirección, nombre, tamaño, flags, cantidad de llamadores, callees, strings referenciados). `make_plan.py` entonces agrupa las librerías pequeñas completas y divide en chunks las grandes (cualquier librería que supere 2.5 MB de C crudo se reduce a sus exports más un cierre de callees de profundidad 3, excluyendo nombres de aspecto bibliotecario) en trabajos dimensionados para una pasada de restauración. La salida de decompile crudo es `found` (salida directa de herramienta); los nombres/comentarios restaurados son `inferred` a menos que la confianza de una función esté marcada como HIGH (justificada por strings, un algoritmo reconocido, o un nombre JNI) — nada de esta etapa está `tested` en tiempo de ejecución. Ver `WA_NATIVE_LIBS.md` §1 para la cobertura actual por librería.

### 7.1 Adiciones de 2.27.2.2 (2.27.2.2)

| Elemento | Hecho | Tier |
|---|---|---|
| Ghidra / JDK | el volcado de 2.27.2.2 corrió en Ghidra 12.2 con Temurin JDK 25 (según el `ghidra.log` por librería); `run_one.sh` sigue usando por defecto Ghidra 12.1.3 / JDK 21 salvo que se definan `GHIDRA_INSTALL_DIR` / `JAVA_HOME`; `maxmem` se pasa como `GHIDRA_HEADLESS_MAXMEM` (y `MAXMEM`) | found |
| `lib_facts.py <libs_dir> <out.json> [old_facts.json]` | hechos ELF por librería + estado vs. los hechos de la build anterior | found |
| `fn_diff.py <old_tsv(.gz)> <new_tsv>` | delta de funciones entre builds; los nombres `FUN_<addr>` se mueven, así que las funciones se emparejan por una huella independiente del nombre (tamaño, nombres de callees ordenados, strings referenciados), los nombres exportados/JNI por nombre | found (herramienta); el emparejamiento es heurístico, las filas diminutas añadidas/eliminadas son en gran parte ruido de thunks PLT |
| `make_lib_deltas.py <repo> <old_ver> <new_decompiled_root> <out_dir> [cap_kb]` | por librería cambiada: JSON de delta + C crudo de las funciones añadidas (primero las más grandes/con strings, con tope) para que el revisor lea el delta y no la librería entera | found |
| Resultado vs 2.26.49.6 | la mayoría de las librerías cambiadas son solo reconstrucción (mismas funciones, bytes distintos: `inferred` por emparejamiento de huellas); `libwasafe.so` es el cambio sustancial (12,960 -> 21,608 B; `WASafeSignalsPrepare` ya no es un stub) | found (tamaños), inferred (solo reconstrucción) |
| Fuente restaurada | `native-libs/<lib>/src/` sigue en el estado de 2.26.49.6; no portada a 2.27.2.2 | found |
| `Tools/native-decompile/workflows/` | scripts de orquestación usados para el refresco (`native_libs_2_27_2_2.js`, `proto_delta_2_27_2_2.js`, `refresh_docs_2_27_2_2.js`, `restore_full.js`, `dev_beta_features.js`) | found |


---

## 8. Decodificación de tablas de configuración binaria

WhatsApp incluye `assets/params_map_v4_u{1,2,4,6}.txt` (cambió en 2.27.2.2: también se incluye un quinto fragmento `params_map_v4_u12.txt`, ver abajo) — a pesar de la extensión `.txt`, esto **no es texto ni está encriptado**: un mapa binario little-endian de id de parámetro → slot de almacenamiento, fragmentado por ancho de valor. `params-map-decoder` parsea y valida la estructura.

```bash
python3 decode.py                             # decodes the four files of the pinned APK
python3 decode.py path/to/params_map_v4_u2.txt # or an arbitrary file
```

Imprime el header (verificación de magic, versión, cantidad de parámetros, hash de contenido, shorts de metadata) y las entradas decodificadas (`param_id`, `value_type_bits`, `offset_a`, `offset_b`). En 2.27.2.2 (found) el decodificador reporta `VALID` para los cinco archivos (u1 684 entradas, u2 23,988, u4 79, u6 33, u12 11); los assets de consumer y Business son byte-idénticos según el research archive. El sufijo `u{N}` podría ser un id de MobileConfigUnitType y no un ancho de valor (inferred, research archive `Etc/params-map-format.md`); si u12 existía en 2.26.49.6 es unknown. Esto recupera solo el *layout* de la tabla — los valores por defecto reales viven en otro lugar del blob de mobileconfig, y el significado exacto de los shorts de metadata del header y de la búsqueda por par de offset es `unknown`.

---

## 9. Kit de esquemas de criptografía/codificación

`wa-decrypt` es un registro consciente de la versión de cada esquema de encriptación o codificación de cable/dispositivo de WhatsApp que este repositorio ha recuperado, cada uno fundamentado en una ruta de evidencia específica, con un núcleo en Python (CLI + librería) y un port a JS para uso en cliente/Baileys. Un esquema se publica como `implemented` solo una vez que es ejecutable y está probado; los esquemas con parámetros sin resolver se publican como `partial` o `stub` en lugar de fabricar un resultado.

| Esquema | Categoría | Estado | Necesita | Qué hace |
|---|---|---|---|---|
| `pwd_wa11` | wire | implemented | la clave pública RSA del servidor | Contraseña 2FA `#PWD_WA:11`: AES-256-GCM envuelto en RSA-PKCS1/OAEP; construye/descifra el blob |
| `message_secret` | wire | implemented | message secret de 32 B + id del mensaje original + IV, de un stanza/ciphertext capturado | Bind de message-secret de edición/reacción/voto de encuesta: HKDF-SHA256 -> AES-256-GCM (`iv(12) \|\| ciphertext \|\| tag(16)`) |
| `media_enc` | wire | implemented | la media key de 32 B enviada con el mensaje | Media `.enc`: mediaKey -> HKDF -> AES-256-CBC + HMAC truncado |
| `acs_token` | device | implemented | el archivo `acs_token_WA_*.xml` del dispositivo | **Decodifica** (un token, no ciphertext) el token de cambio de cuenta/companion |
| `crypt15` | device | partial | la clave de backup de 64 caracteres del usuario | Backup `.crypt15`: HKDF(rootKey) -> AES-256-GCM sobre zlib(sqlite); el offset del header varía por archivo, inspecciónalo antes de asumir uno fijo |
| `call_keys` | wire | partial | ninguna | Cadena HKDF-SHA256 de llamada/SRTP; documentada, no re-verificada de forma independiente contra los nativos Android de una build dada |
| `waffle_token` | wire | stub | observación del lado nativo (runtime, fuera de alcance aquí) | Envoltorio de token de integridad WASafe; layout de KDF/payload no recuperado |
| `opaque` | wire | stub | observación del lado nativo (runtime, fuera de alcance aquí) | Login con contraseña OPAQUE; layouts de KE1/KE2/KE3 aún abiertos |

**Resolución de versión:** cada esquema declara la build para la que se conoce y resuelve los parámetros por el más nuevo `<=` al solicitado, de modo que una build más nueva sigue funcionando con los últimos parámetros conocidos de un esquema hasta que alguien agregue una entrada de versión. Si un refresco encuentra un cambio relevante para un esquema (una etiqueta KDF nueva, un magic de envoltorio cambiado), agrega una nueva entrada de versión bajo `Tools/wa-decrypt/wa_decrypt/schemes/<scheme>.py` en lugar de sobrescribir la anterior; el registro conserva la corrección de versiones antiguas. La pasada 2.26.45.10 no encontró cambios relevantes para esquemas (el codec binary-node y el contenedor superpack salieron byte idénticos), y la mayoría de los esquemas están fijados en 2.26.35.x / 2.26.36.1 en el research archive (`found`, pines del registro; no re-derivados por build). `list --detect <apktool_dir>` informa qué esquemas aplican a un árbol decodificado.

**Regla dura:** nunca fabriques un resultado descifrado para un esquema `stub`/`partial` al que le falte su entrada requerida. La CLI/librería se niegan por diseño; todo lo construido encima debe mantener eso. `waffle_token` y `opaque` no se pueden descifrar solo con análisis estático del APK.

```bash
PYTHONPATH=. python3 -m wa_decrypt.cli list [--detect <apktool_dir>]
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
| `dav1d-fuzzing` | Harness de fuzzing de cobertura para el decodificador AV1 en la ruta de media entrante | `WA_MEDIA_UPLOAD.md` §15 |


**Scripts fijados a una versión (guía del research archive, 2.26.45.10, `found`):** `message-context-info-audit/audit.mjs` tiene hardcodeados nombres de clase ancla de la era 2.26.35.8 (`MessageContextInfo`, `BotMetadata`), y necesita un checkout local de Baileys (`WAProto/WAProto.proto` + `protobufjs`) más un árbol completo `sources/X` de jadx que exponga constantes `_FIELD_NUMBER`. `message-stanza-extension-extraction` tiene hardcodeado el nombre de la interfaz manejadora y un conjunto fijo de nombres de método accesor de ProGuard por build que busca con grep en Java decompilado (no smali); R8 reasigna esos identificadores en cada release, y la herramienta necesita el nuevo nombre de la interfaz antes de poder encontrar implementadores. Ninguno tiene un arreglo rápido (renombrar constantes no basta; las entradas que faltan son estructurales), y ambos necesitan una decompilación más amplia que una sola clase, que la regla de §2 prohíbe hacer en bloque. Sus últimas entradas verificadas son 2.26.35.8; no asumas que corren en una build posterior.

---

## 11. Runbook por versión

El orden que sigue el research archive para una build nueva (consumer `com.whatsapp` y Business `com.whatsapp.w4b`). Todos los comandos son relativos al repo en el research archive; las rutas de abajo son ejemplos.

| Paso | Acción | Herramienta / comando | Salida |
|---|---|---|---|
| 1 | Decodificar ambos APK por completo | `apktool d -f -o WA-APK-BETA/<ver>/apktool-base <apk>` (§2) | smali + res + manifest |
| 2 | Reconstrucción estructural, 9 etapas: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py [--apk <apk>] <apktool_dir> <version>` | `Tools/wa-reconstruct/out/<version>/` (en gitignore) |
| 3 | Extracción por dimensión contra el árbol decodificado | ver la lista de abajo | directorios `research/<version>/` junto a cada tema |
| 4 | Verificación de capacidad de descifrado | `wa_decrypt.cli list --detect <apktool_dir>` (§9) | qué esquemas aplican |
| 5 | Registrar los hallazgos | `python3 Tools/build-ai-index/build_index.py`, también con `--check` (debe salir 0) | `INDEX.md`, `AI_INDEX.json` |

**`wa-reconstruct`** es el pipeline canónico reanudable por versión. Requiere el directorio decodificado por `apktool`, no el `.apk` crudo ni una carpeta Gradle. Cada etapa escribe un marcador `.STAGE.done` bajo `out/<version>/`; borra todo el directorio de salida (no marcadores sueltos) para forzar una re-ejecución limpia. Flags: `--dry-run`, `--force`, `--java-depth {names,decompile,full}` (por defecto `names`, solo smali y seguro), `--native-depth {exports,functions,full}` (por defecto `exports`). Alcance honesto (`inferred`/`unknown` siguen marcados): "deobfuscate" significa código renombrado legible solo donde hay evidencia (tags de auto-log del smali, el diccionario proto de Cobalt, metadata protobuf, descriptores nunca ofuscados) y el código fuente Kotlin original no hace round-trip; "decrypt everything" significa decodificar los artefactos que en realidad no están cifrados (`libs.so` de superpack, `params_map_v4`, ids persistidos, manifest/recursos) mientras que los datos protegidos por clave (message-secret, backup, OPAQUE, WAFFLE) reciben un plan de captura y nunca texto plano fabricado; el "source" nativo es pseudo-C de Ghidra/Hopper más límites recuperados, strings, xrefs y un mapa de bindings JNI, con los nativos en Rust casi ilegibles (`unknown`). Prerrequisitos: Python >= 3.10, `protoc`, binutils; los motores Ghidra/JADX son opcional (la herramienta degrada a binutils más las herramientas del repo).

**Dimensiones del paso 3** (cada una comparada con la última línea base analizada; una coincidencia `inferred`, p. ej. una clase emparejada solo por cantidad de campos, no se sube a `found` sin un string identificador único):

| Dimensión | Herramienta | Directorio de salida |
|---|---|---|
| Esquema proto | `proto-extractor` + `deobfuscate.py` contra el `.proto` vendorizado de Cobalt (§6) | `Tools/proto-extractor/research/<ver>/` |
| Ops GraphQL/MEX/www | diff de cada catálogo `assets/*_client_persist_ids.json` con clave `operation_name`, `doc_id` viejo vs nuevo | `Querys/graphql-diff-<old>-to-<new>.md` |
| richResponse/GenAI | `search-whatsapp-rich-responses/scripts/dex_rich_scan.py` + `dex_deep_trace.py` sobre DEX extraídos | `Messages/richResponseMessage/research/<ver>/` |
| Codec binary-node (stanza XMPP) | lecturas dirigidas de smali de las clases decoder/encoder/diccionario de tokens, con grep por constantes de tag-byte, no por nombres ofuscados antiguos | `Protocols/binary-node-encoding/research/<ver>/` |
| Librerías nativas / superpack | diff estático de índice de `superpack-extraction`, o la emulación Unicorn (§3.3) | `Tools/superpack-extraction/research/<ver>/` |
| Telemetría WAM | ubicar el contenedor `WamDaily` (`grep -rl "wam_daily" smali*`), decompilación de una sola clase (§2), luego `wam-daily-extraction` | `Protocols/wam-daily/research/<ver>/` |

La guía del research archive se escribió para consumer 2.26.45.10 / Business 2.26.45.7 y es una página de metodología (el cómo), distinta de las páginas por versión de "qué se encontró". El refresco de 2.27.2.2 fue conducido por los scripts de orquestación bajo `Tools/native-decompile/workflows/` (§7.1); `wa-reconstruct` no se re-ejecutó en 2.27.2.2 como parte de este escrito (no verificado).

---

## 12. Catálogo de herramientas (`Tools/`)

El research archive cuenta 28 herramientas deterministas; existen 26 directorios bajo `Tools/` en disco en el árbol revisado (la diferencia de conteo no se reconcilió). El uso detallado de las herramientas del pipeline está en §3-§9; esta tabla es el catálogo completo. La evidencia por herramienta es su propio tier de salida, nunca `tested` contra un servidor real.

| Herramienta | Propósito | One-liner de uso | Detalle |
|---|---|---|---|
| `wa-reconstruct` | pipeline reanudable por versión: inventory, config, java, proto, superpack, native, jni, decrypt-plan, report | `python3 Tools/wa-reconstruct/reconstruct.py <apktool_dir> <ver>` | §11 |
| `superpack-extraction` | extracción sin dispositivo de las librerías nativas Superpack: emulación Unicorn del `libsuperpack.so` del vendor (`emu/spemu.py`, `verify_emu.py`) más un extractor estático de índice | `python3 -u spemu.py libsuperpack.so archive.bin OUT_DIR` | §3 |
| `smali-deobfuscator` | mapa de nombres desde tags auto-registrados `"<Class>/<method>"`; búsqueda; anotación de smali in situ | `deobfuscate_names.py build <smali dirs> -o name-map.json` | §4 |
| `wa-deobfuscate-apk` | reconstruir un APK con nombres de clase recuperados (`Lcom/whatsapp/deob/...`) | `deobfuscate_apk.py --project <dir> --map name-map.json -o out.apk --rebuild` | §5 |
| `apk-rebuild` | reconstruir un proyecto apktool 1:1 en un APK firmado e instalable (`apktool b`, keystore de desarrollo, `zipalign`, `apksigner`); no es un port a Gradle, ya que AAPT2 rechaza `res/` decompilado crudo | `Tools/apk-rebuild/rebuild.sh <apktool-dir> [out-name]` | abajo |
| `proto-extractor` | `.proto` de esquema completo + `schema.json` desde clases protobuf-lite; coincidencia de nombres con Cobalt; diff de versiones | `wa_proto_extractor.py <java_src> <out>`; `extract_from_smali.sh <apktool_dir> <out>` | §6 |
| `native-decompile` | exportación masiva con Ghidra, planificador de trabajos, hechos ELF, herramientas de delta de funciones, reportes de cobertura/estado | `run_one.sh <lib.so> <out_root> [maxmem]` | §7 |
| `params-map-decoder` | decodificar tablas binarias `params_map_v4_u*.txt` | `python3 decode.py [file]` | §8 |
| `wa-decrypt` | registro de esquemas de criptografía/codificación consciente de la versión (CLI Python + port JS) | `python3 -m wa_decrypt.cli run <scheme> ...` | §9 |
| `ab-props-android-extraction` | valores por defecto de AB-prop: tabla smali `*_CODE` más antigua con nombres, unida con los mapas de defaults tipados del destino, registro de Stable-ID y sitios de llamada de MobileConfig; sin dependencia de rutas locales | `python3 extract_ab_props.py ...` (ver README de la herramienta) | §10 |
| `wam-daily-extraction` | catálogo de campos id numérico `WamDaily` <-> nombre Falco desde un árbol de fuentes jadx | `python3 extract_wam_daily.py <WamDaily.java> ...` | §10 |
| `message-context-info-audit` | auditoría del esquema `messageContextInfo` / `BotMetadata` / `sessionTransparencyMetadata` / TEEResponse (Node `.mjs`) | `node audit.mjs` (necesita un checkout de Baileys + árbol jadx) | §10, fijado a 2.26.35.8 |
| `protocol-message-audit` | extracción y validación offline de campos/comportamiento de `ProtocolMessage`; también auditorías de llamadas de bot de IA y de temas de chat | `node Tools/protocol-message-audit/extract.mjs <baileys> <jadx X dir> <out>` | §10, fijado a 2.26.35.8 |
| `message-stanza-extension-extraction` | inventario de manejadores de stanza de mensaje desde un árbol jadx: búsquedas directas de nodo hijo y atributo, métodos sin resolver, allowlist del modo companion | `python extract_message_stanza_extensions.py <jadx-sources> <out.json> --version <v> --expected-handlers <n>` | §10, fijado a la build |
| `apk-link-audit` | trazar literales `wa.me` / `api.whatsapp.com` (y intent filters del manifest compilado) hasta clases/métodos DEX en entradas APKS/XAPK/APKM/APK/DEX | `python apk_link_audit.py <artifact> --version <v> [--term <t>]` | §10 |
| `search-whatsapp-rich-responses` | skill + scripts para renderizadores `richResponseMessage`/Unified Response: escaneo DEX, trazado profundo, referencias inversas, extracción de esquema, comparación de escaneos | `scripts/dex_rich_scan.py`, `dex_deep_trace.py`, `compare_rich_scans.py` | §11 |
| `dav1d-fuzzing` | setup determinista de coverage-fuzz para la versión del decodificador AV1 en la ruta de media entrante | ver README de la herramienta | §10 |
| `baileys-group-history` | parche para un checkout de Baileys fijado a versión (`7.0.0-rc14`) que agrega creación/subida de bundles de group-history al estilo Android, reutilizando `media_conn`, el cifrado en streaming y el código de relay de Baileys; la evidencia es WhatsApp 2.26.35.2, un apply limpio no prueba compatibilidad de wire | `git apply Tools/baileys-group-history/baileys-7.0.0-rc14.patch` (tras verificar el commit base) | n/a |
| `build-ai-index` | catálogo determinista de mensajes/docs; valida cada `Messages/<shortName>/` contra sus archivos de uso | `python3 Tools/build-ai-index/build_index.py [--check]` | §10 |
| `docs-export` (adición de 2.27.2.2) | regenerar de forma determinista las páginas del repo de docs desde el research archive: `gen_graphql_page.py` (`WA_GRAPHQL_MEX_IDS.md`), `gen_message_catalog.py` (`WA_MESSAGE_CATALOG.md`), `gen_native_libs_page.py` (`WA_NATIVE_LIBS.md` más zips de descarga por librería) | `gen_graphql_page.py [--out PATH] [--version V] [--prev V] [--date D]` | abajo |
| `whatsbaron` | tooling de interoperabilidad del proyecto cliente WhatsBaron (WhatsApp 2.26.36.1 en un dispositivo de prueba rooteado) | n/a | runtime, §13 |
| `frida`, `frida-feature-flags`, `frida-name-recovery`, `frida-richresponse-capture` | herramientas Frida de runtime: loggers de stanza, toggler de feature-gate, recuperación de nombres de clase en runtime, captura de JSON crudo de rich-response | n/a | runtime, §13 |

El directorio `native-decompile` también contiene, además de §7: `coverage.py <repo> <decompiled_root> [--missing OUT.json]` (porción por librería de funciones decompiladas que aparecen en algún índice `native-libs/<lib>/src/*.md`), `status.py <repo> <decompiled_root> <plan_full.json>` (regenera `native-libs/RESTORATION-STATUS.md`), `plan_full.py <repo> <decompiled_root> <work_dir> [--write-auto]` (planifica la restauración de cada función aún no cubierta: los thunks triviales de una sola llamada reciben un índice automático determinista, el resto se corta en chunks ordenados por dirección; los motores open-source como `libexecutorch.so`, `libdav1d.so` o `libDav1dExo.so` se mapean al upstream en su lugar), `make_source_index.py` (resumen de restauración de fuente/índice de funciones; hardcodeado a los directorios de investigación de 2.26.49.6), más `RESUME.md`. **Salvedades de `apk-rebuild`:** el APK reconstruido conserva el nombre de paquete pero se firma con un certificado nuevo, así que no se instalará sobre la build de Play Store sin desinstalar antes; la capa nativa `lib/` se reempaqueta sin tocar (byte idéntica); la salida (bytes propietarios) está en gitignore; verificado por el research archive en 2.26.41.6 (APK firmado de 175 MB, 13 dex más `libs.so`), no en 2.27.2.2. Los generadores de **`docs-export`** son de solo lectura contra el research archive y deterministas (mismas entradas, página byte idéntica); la entrada Business de `gen_graphql_page.py` es opcional y muestra `unknown` cuando faltan los assets de Business.

---

## 13. Fuera de alcance en esta página

El research archive de este repositorio también mantiene un conjunto más pequeño de herramientas de **runtime** — loggers de stanza basados en Frida, togglers de feature-flag, y una pasada de recuperación de nombres que enganchan una app real en un dispositivo de prueba rooteado — usadas para un puñado de hallazgos específicos en otras partes de estos reportes (siempre declaradas inline como tal, nunca presentadas como estáticas). Deliberadamente no se documentan aquí: esta página cubre el pipeline offline y repetible que produjo la mayor parte de la evidencia de este repositorio, consistente con la nota de "todo el análisis es estático" en cada otro reporte.

---

## Mantenimiento

Esta página resume el tooling documentado en el directorio `Tools/` del research archive. Actualizarla cuando el uso o los resultados de una herramienta cambien materialmente, o cuando se agregue una nueva etapa de pipeline.

Ampliado el 2026-12-31 con la guía de RE y descifrado del research archive (2.26.45.10) y el catálogo de `Tools/` (§11-§12); las afirmaciones específicas de build de la propia guía conservan su etiqueta 2.26.45.10. Re-verificado en 2.27.2.2 (2026-12-31): descripciones y uso de las herramientas revisados contra el árbol `Tools/` del research archive; las cifras específicas de versión llevan etiquetas inline. No se re-ejecutaron en 2.27.2.2: las salidas de `smali-deobfuscator` / `wa-deobfuscate-apk` (§4, §5), los estados del registro de `wa-decrypt` (§9, sin cambios en el README del research archive) y los scripts puntuales de §10.
