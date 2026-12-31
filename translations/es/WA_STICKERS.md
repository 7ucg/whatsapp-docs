<!-- src-sha1: 75550bd8a1f771ac44f6313b1849987b0207ab42 -->
# WhatsApp Stickers — Full RE Report
**Versión:** 2.26.41.6 | **Fecha:** 2026-11-01
**Alcance:** proto `Message.StickerMessage` (metadatos de imagen/Lottie, flags de avatar/AI/premium, `emojis`, `accessibilityLabel`), sound stickers embebidos (`StickerMessage.audioMessage`), wrappers genéricos `lottieStickerMessage` / `audioStickerMessage`, `stickerPackMessage` (compartir pack), almacenamiento local de sticker packs y el formato ZIP `.was`/Lottie, `stickerSyncRmrMessage` (confirmado ausente), intents de terceros para sticker packs y el contrato de content-provider, proveedor `sticker_pack_submission`, generación de stickers con AI (ruta de provider y ruta GraphQL), búsqueda local de stickers, feature flags; la criptografía de media no se repite (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md))

---

## 1. Visión general

Un "sticker" en Android es uno de varios tipos de mensaje de wire más un subsistema de app propio y grande (store, recientes locales, búsqueda, generación con AI) y una superficie de integración pública de terceros (intents + content providers). Todos los bytes de media (imagen del sticker, ZIP del pack, thumbnails) viajan por el mismo pipeline de media cifrada que cualquier otro adjunto — ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) sección 3 para las filas de `MmsType` (`sticker`, `sticker-pack`, `thumbnail-sticker-pack`, `newsletter-sticker`, `newsletter-sticker-pack`).

| Entidad | Campo de `Message` | Tipo de wire | Rol |
|--------|------------------|-----------|------|
| Sticker individual | `stickerMessage` | **26**, `StickerMessage` (`C30611DTf`; 2.27.2.2: `C0249DAn`) | una imagen/animación de sticker enviada en un chat |
| Sound sticker (embebido) | `StickerMessage.audioMessage` | **26** de `StickerMessage`, `oneof audio` → `AudioMessage` | un clip de voz corto adjunto a un envío de sticker |
| Wrapper Lottie | `lottieStickerMessage` | **74**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | envoltorio genérico, el nombre sugiere un payload específico de Lottie; contenido anidado sin resolver |
| Wrapper audio-sticker | `audioStickerMessage` | **134**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | mismo patrón de envoltorio genérico, nuevo en 2.26.41.6; sigue presente, sigue siendo un `FutureProofMessage{ message }` desnudo en 2.27.2.2; contenido anidado sin resolver |
| Wrapper audio-sticker-pack | `audioStickerPackMessage` | **142**, `FutureProofMessage` (`C0243DAf`) | (2.27.2.2) wrapper hermano, visto por primera vez en la extracción de 2.26.48.10 (ausente en 2.26.47.6), sin cambios en 2.27.2.2; contenido anidado sin resolver, significado inferido del nombre |
| Sticker pack | `stickerPackMessage` | **86**, `StickerPackMessage` (`C30610DTe`; 2.27.2.2: `DAX`) | comparte/instala un pack (ZIP de stickers) |
| Solicitud de sync de sticker | `stickerSyncRmrMessage` | **47** (builds antiguos) | **ausente** del proto `Message` en 2.26.41.6 y sigue ausente en 2.27.2.2 (ver sección 6) |
| Reacción de sticker en status | `statusStickerInteractionMessage` | **110**, `StatusStickerInteractionMessage` (`C30560DRg`; 2.27.2.2: `D76`: `key` 1, `stickerKey` 2, `type` 3) | sticker de reacción en una publicación de status; fuera de alcance aquí más allá de esta referencia |
| Añadir pack de terceros | `Intent` de Android | `com.whatsapp.intent.action.ENABLE_STICKER_PACK` | una app externa pide a WhatsApp que importe un pack que ella misma hospeda |
| Envío de terceros | `Intent` de Android | `com.whatsapp.intent.action.SEND_STICKER` | una app externa entrega un único sticker WebP al selector de WhatsApp |
| Contrato de contenido de pack | `ContentProvider` (propio de la app externa) | `content://<authority>/metadata`, `/stickers`, `/stickers_asset` | cómo WhatsApp lee un pack de terceros |
| Generación de stickers con AI | `ContentProvider` (propio de WhatsApp) | `content://com.whatsapp.provider.sticker_command/generate` (2.26.41.6) | creación de stickers con GenAI dentro de la app, consumida vía llamadas a content-provider, no un mensaje de chat. **Cambiado en 2.27.2.2:** la ruta `generate` ya no está en el provider; la generación es una ruta GraphQL (sección 8) |
| Provider de envío de packs | `ContentProvider` (propio de WhatsApp) | `content://com.whatsapp.provider.sticker_pack_submission` (`exported="true"`) | (2.27.2.2) exportación de solo lectura de los packs guardados localmente a un llamador de confianza, ver sección 7.7 |

Los niveles siguen `IMPORTANT.md`: **found** = leído directamente en código/strings/manifest decompilados, **inferred** = deducido de la forma del código, **unknown** = sin resolver. Toda la evidencia aquí es estática (APK decompilado + manifest); nada se capturó en el wire.

**Reverificación 2.27.2.2 (estática, árbol apktool de consumer más schema extraído; Business comprobado solo por manifest):** los protos de wire de `StickerMessage` y `StickerPackMessage` (externo) sin cambios; nuevo o corregido: el `Sticker` anidado del pack tiene `audio` (8) y no emite `premium` (7), la DB de packs ganó columnas de audio, los sound stickers llegan a packs y packs de terceros (sección 3.1), `sticker_command` perdió sus rutas `generate`/`availability`/`image` y el flujo de AI es GraphQL (secciones 7.6, 8), nuevo provider `sticker_pack_submission` (7.7), compuertas de llamador de confianza (7.4, 7.6), los flags 13081/22198/13711 ya no tienen sitios de llamada (7.3, 11), aritmética del tope de assets corregida (7.3). Version/Date de la cabecera se dejan intencionadamente en 2.26.41.6: las secciones 9, 10, 12, 13 no se reverificaron de punta a punta. Los ids de clase mostrados sin etiqueta de versión son ids de 2.26.41.6 que rotaron.

---

## 2. `Message.StickerMessage` (campo 26)

### 2.1 Campos (found, `C30611DTf`; 2.27.2.2: `C0249DAn`, conjunto de campos idéntico)

| Campo | # | Tipo | Uso |
|-------|---|------|-----|
| `url` | 1 | string | URL completa legacy |
| `fileSha256` | 2 | bytes | hash en claro |
| `fileEncSha256` | 3 | bytes | hash de ciphertext+MAC, también el hash de la ruta de subida |
| `mediaKey` | 4 | bytes | clave de 32 bytes, HKDF info `WhatsApp Image Keys` (pipeline de media, no repetido aquí) |
| `mimetype` | 5 | string | `image/webp` para stickers ordinarios |
| `height` / `width` | 6 / 7 | uint32 | dimensiones en píxeles |
| `directPath` | 8 | string | ruta de descarga |
| `fileLength` | 9 | uint64 | longitud del ciphertext |
| `mediaKeyTimestamp` | 10 | int64 | segundos |
| `firstFrameLength` / `firstFrameSidecar` | 11 / 12 | uint32 / bytes | sidecar para el primer frame de la animación (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) sección 7) |
| `isAnimated` | 13 | bool | WebP animado |
| `pngThumbnail` | 16 | bytes | thumbnail inline |
| `contextInfo` | 17 | `ContextInfo` | metadatos de cita/respuesta/ad |
| `stickerSentTs` | 18 | int64 | timestamp de envío |
| `isAvatar` | 19 | bool | sticker de avatar |
| `isAiSticker` | 20 | bool | sticker generado con AI |
| `isLottie` | 21 | bool | el payload del sticker es una animación Lottie, no un WebP plano (ver sección 4) |
| `accessibilityLabel` | 22 | string | texto para lector de pantalla |
| `premium` | 24 | int32 | sin resolver (no se encontró consumidor en 2.26.41.6; presente sin cambios en el schema de 2.27.2.2, búsqueda de consumidores no repetida) |
| `emojis` | 25 | string | **uso found**: tag de búsqueda local, ver sección 9 |
| `audioMessage` | 26 | `AudioMessage` (`oneof audio`) | clip embebido de sound-sticker, ver sección 3 |

Reverificado 2.27.2.2: los 22 campos, números y tipos sin cambios (schema extraído `Tools/proto-extractor/research/2.27.2.2`, `StickerMessage` no figura entre las 37 clases cambiadas del diff 2.26.49.6 a 2.27.2.2; `audio` sigue siendo `oneof` en 26, ahora `DAO`). Huecos de número de campo 14, 15, 23: sin campo definido; uso previo desconocido. Esto corrige la nota inicial de `Messages/stickerMessage`, que lista `emojis` (25) como el último campo y no incluye el campo 26 (`audioMessage`) en absoluto — confirmado presente en `C30611DTf` en 2.26.41.6 (`AUDIO_MESSAGE_FIELD_NUMBER = 26`; 2.27.2.2: mismo layout) y coincide con el bloque `oneof audio` del proto actual de `baron-baileys-v2`.

### 2.2 Clasificación por string de tipo de mensaje (found)

Strings de tipo observados vinculados a un envío de `StickerMessage`/`StickerPackMessage`, recolectados del dispatch de analytics (`C21880sC`; 2.27.2.2: los seis strings se volvieron a encontrar como literales en `X/0zJ`, `X/BHh`, `X/Cn1`, `X/DQB`, ids de clase no mapeados uno a uno) y del helper de tipo de sticker: `sticker`, `avatar_sticker`, `genai_sticker`, `1p_sticker`, `user_created_sticker`, `sticker_pack`. `avatar_sticker` y `genai_sticker` provienen de `isAvatar`/`isAiSticker`; `1p_sticker` y `user_created_sticker` se corresponden con el enum `StickerPackOrigin` (sección 5) pero la función de decisión exacta que elige entre `sticker`, `1p_sticker` y `user_created_sticker` no se aisló en este pase (precedencia desconocida). Baileys (`messages-send.js`) comprueba `isLottie` antes de `isAvatar` al derivar este string en el cliente; no se confirmó si Android hace lo mismo.

### 2.3 `emojis` y `accessibilityLabel` (found, mejorado respecto al material inicial)

- `emojis` (25): consumido por `EmojiGroupMapper`/`StickerSearchManager` como el string de tag de búsqueda local — confirma su propósito más allá del nombre del campo (sección 9). No se consulta al servidor.
- `accessibilityLabel` en un *sticker enviado* y `sticker_accessibility_text` en un *sticker de pack de terceros* (`StickerContentProviderFetcher`, sección 8) ambos tienen un tope de **125** caracteres para un sticker estático y **250** para uno animado (`ThirdPartyStickerFetcher`, literales enteros 125/250; 2.27.2.2: sigue siendo `0x7d`/`0xfa` en `X/H4U`; JADX muestra mal la rama de 125 como un campo no relacionado `C30628DTw.SPLIT_PAYMENT_MESSAGE_FIELD_NUMBER` porque ese campo también tiene por casualidad el valor 125 — un artefacto de nombrado del decompilador, el valor numérico en sí se lee directamente del bytecode).
- Los packs de terceros además limitan los emojis por sticker a **3** (`X/H4U`, `array-length > 3` da `emoji count exceed limit, sticker name:`; found en 2.27.2.2, no registrado para 2.26.41.6).

---

## 3. Sound stickers: `StickerMessage.audioMessage` y `audioStickerMessage` (134)

Dos mecanismos distintos, ambos found, no deben confundirse:

| Mecanismo | Campo | Evidencia |
|-----------|-------|----------|
| Clip embebido | `StickerMessage.audioMessage` (26, `oneof audio`) | presente en `C30611DTf`; coincide exactamente con el `WAProto.proto` de `baron-baileys-v2` (`oneof audio { Message.AudioMessage audioMessage = 26; }`) |
| Wrapper independiente | `Message.audioStickerMessage` (134, `FutureProofMessage`/`BD2`) | campo nuevo en `C30628DTw` para 2.26.41.6, no presente en el material inicial de `Messages/`; mismo patrón de envoltorio genérico que `lottieStickerMessage` (sección 1), contenido anidado desconocido. 2.27.2.2: sigue siendo el campo 134 en `Message` (`C0260DAz`), más el nuevo hermano `audioStickerPackMessage` (142, desde 2.26.48.10) |

El paquete de soporte del cliente `com.whatsapp.stickers.sound` confirma una funcionalidad de autoría de "sound sticker": `StickerOpusEncoder` (`nativeEncode(short[] pcm, String outPath)`, codificación Opus nativa de un clip grabado) y `SoundStickerAudioDownloader` (asegura que el audio adjunto se descargue antes de la reproducción, enrutando por el pipeline de media habitual). Esto es consistente con embeber una nota de voz corta vía el campo 26 en lugar de (o junto con) el wrapper más nuevo del campo 134.

### 3.1 Sound stickers en packs y packs de terceros (2.27.2.2, found)

La funcionalidad de sonido ahora también llega a la ruta de packs; nada de esto está en el write-up de 2.26.41.6 (presencia previa desconocida, por eso no se afirma como nuevo en 2.27.2.2):

| Dónde | Hecho |
|-------|-------|
| `StickerPackMessage.Sticker` (`D9V`) | campo **8** `audio` (`D86`: `fileName` **1** string, `fileSha256` **2** bytes, `mimetype` **3** string, `waveform` **4** bytes). Presente desde la extracción de 2.26.48.10, ausente en 2.26.47.6 y en la extracción de 2.26.41.6 |
| DB local `message_sticker_pack_stickers` | columnas extra `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform` (sección 5.2); la query de lectura selecciona `audio_file_name IS NOT NULL AS has_audio` |
| Extracción del ZIP del pack | `X/FVy` (`StickerPackZipEntrySaver/saveSound`) escribe las entradas de sonido en `pack_sound*.tmp`; un sonido individual se lee hasta 1,000,000 bytes (`0xf4240`), el presupuesto de sonido es `0xf6240` (1,008,192) bytes por archivo de sonido esperado, el tope de entradas pasa a ser 65 + número de archivos de sonido esperados; strings de log `sounds over their budget` / `stickers over their budget` (sección 4.3) |
| Cursor `/stickers/<id>` de terceros | columna opcional `sticker_sound_file_name` (`X/H4U`); `AddThirdPartyStickerPackActivity` devuelve `validation_error=sticker sound rejected` para un sonido rechazado; log `ThirdPartyStickerManager/.../failed to keep third party sticker sounds` |
| Autoría | `StickerOpusEncoder` está en `com.whatsapp.stickers.sound.creation`; también están presentes `EditedStickerSound`, `StickerInfoSound` |

De dónde sale el conjunto de nombres de sonido esperados que se pasa a `FVy` no está resuelto (inferred: el `audio.fileName` por sticker de los metadatos del pack).

---

## 4. Formatos de archivo de sticker

### 4.1 WebP plano y animado (found)

`mimetype = image/webp`; `isAnimated` marca un WebP animado. La decodificación pasa por el libwebp en sandbox de `libstatic-webp.so` (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) sección 15).

### 4.2 Stickers Lottie — contenedor ZIP `.was` (found, `LottieStickerZipEntrySaver` / `C161836tL`; 2.27.2.2: strings de log en `X/Fli`, `X/Fm3`, `X/H2u`, los cuatro nombres de entrada se volvieron a encontrar en `X/H2u`)

Cuando `isLottie` está activo, el archivo de media del sticker no es un WebP: es un archivo ZIP, guardado y leído mediante un `LottieStickerZipEntrySaver`, que debe contener:

| Entrada | Rol |
|-------|------|
| `animation/animation.json` | la animación Lottie (bodymovin) JSON, primaria |
| `animation/animation.json.trust_token` | token de confianza/firma acompañante para el JSON |
| `animation/animation_secondary.json` + `.trust_token` | variante de animación secundaria opcional |

Un extractor genérico a nivel de pack (`C161826tK`; 2.27.2.2: `X/Fm2`, strings de extensión `webp`/`png`/`was` vueltos a encontrar allí; log tag `StickerPackZipEntrySaver`, clase base `SafeZipEntrySaver`) además restringe las extensiones de archivo extraídas mediante allow-list a `png`, `webp` y `was` — es decir, la extensión pública de archivo `.was` ("WhatsApp Animated Sticker") es el marcador en disco/entrada de ZIP de este contenedor Lottie, verificado contra el MIME declarado (`application/was`) mediante un sniffer de contenido antes de aceptarse.

### 4.3 Límites de extracción del ZIP del pack (found, constructor de `C161826tK`; 2.27.2.2: constructor de `X/Fm2`, valores sin cambios)

| Límite | Valor |
|-------|-------|
| Máximo de entradas por ZIP de pack | **65** (hard-coded; 2.27.2.2: `0x41` en `X/Fm2`, `X/FVy` lo aumenta según el número de archivos de sonido esperados, sección 3.1) |
| Máximo de bytes por entrada | token de diccionario (flag id **1900** = `0x76c`, KB) × 1024 (2.27.2.2: valor por defecto compilado **1024** KB, encontrado en el mapa de defaults `X/07U`, es decir ~1 MiB por entrada y ~65 MiB agregado por defecto; valor del servidor desconocido) |
| Máximo de bytes totales por pack | mismo token × 1024 × 65 |
| Path traversal | la ruta destino de cada entrada se canonicaliza y debe resolver dentro del directorio propio del pack ("Zip entry is attempting to save outside of current directory") antes de escribir ningún byte — guard zip-slip |
| Entrada rechazada | eliminada tras fallar el sniff de tipo de contenido, se registra `StickerPackZipEntrySaver/file in zip is not valid` |

Esto corrobora y amplía la nota inicial de `Messages/stickerPackMessage` (que citaba "ZIP extraction and file validation" y "validates sticker files reside within extracted ZIP boundaries" de 2.26.34.4 solo como una referencia de log, sin los límites).

---

## 5. `Message.StickerPackMessage` (campo 86)

### 5.1 Campos (found, `C30610DTe`; 2.27.2.2: `DAX`) — los campos externos 1-22 coinciden con el material inicial y con `baron-baileys-v2`; el `Sticker` anidado difiere (abajo)

| Campo | # | Tipo |
|-------|---|------|
| `stickerPackId` | 1 | string |
| `name` | 2 | string |
| `publisher` | 3 | string |
| `stickers` | 4 | repeated `Sticker` |
| `fileLength` / `fileSha256` / `fileEncSha256` / `mediaKey` / `directPath` / `mediaKeyTimestamp` | 5, 6, 7, 8, 9, 13 | referencia de media del ZIP del pack (`MmsType` `sticker-pack`, HKDF info `WhatsApp Sticker Pack Keys`) |
| `caption` | 10 | string |
| `contextInfo` | 11 | `ContextInfo` |
| `packDescription` | 12 | string |
| `trayIconFileName` | 14 | string |
| `thumbnailDirectPath` / `thumbnailSha256` / `thumbnailEncSha256` / `thumbnailHeight` / `thumbnailWidth` | 15–19 | thumbnail del pack (`MmsType` `thumbnail-sticker-pack`) |
| `imageDataHash` | 20 | string |
| `stickerPackSize` | 21 | uint64 |
| `stickerPackOrigin` | 22 | enum `StickerPackOrigin` |

`Sticker` anidado (write-up de 2.26.41.6): `fileName` (1), `isAnimated` (2), `emojis` (3, repeated), `accessibilityLabel` (4), `isLottie` (5), `mimetype` (6), `premium` (7).

Corregido para 2.27.2.2 (found, schema extraído `D9V`): `fileName` (**1**), `isAnimated` (**2**), `emojis` (**3**, string repeated), `accessibilityLabel` (**4**), `isLottie` (**5**), `mimetype` (**6**), **`audio` (8, `D86`)**; **no se emite el campo 7 `premium`** (tampoco en las extracciones de 2.26.41.6 y 2.26.49.6, por lo que la fila `premium` (7) anterior venía del material inicial del research archive, no de la extracción; si el campo 7 está realmente sin uso o simplemente no lo emite el extractor es desconocido). `audio` (`D86`): `fileName` **1**, `fileSha256` **2**, `mimetype` **3**, `waveform` **4** (sección 3.1). Los campos externos 1-22 de `StickerPackMessage` no cambian en 2.27.2.2.

`StickerPackOrigin`: `FIRST_PARTY` = 0, `THIRD_PARTY` = 1, `USER_CREATED` = 2 (los valores del enum no los emite la extracción de 2.27.2.2, que solo sintetiza `UNSET`; los valores se mantienen del write-up de 2.26.41.6 y las formas string `first_party`/`third_party`/`user_created` se volvieron a encontrar en `X/FVy`).

### 5.2 Almacenamiento local (found, `AbstractC149676Ty.java`, `C1888782f.java`, `C0R5.java`; 2.27.2.2: `X/0YA`, `X/0Y9`, lector `X/DJL`)

| Tabla | Columnas |
|-------|---------|
| `message_sticker_pack` | `message_row_id`, `sticker_pack_id`, `pack_name`, `pack_description`, `publisher`, `tray_icon_file_name`, `image_data_hash`, `sticker_pack_size`, `sticker_pack_origin`; indexada por `pack_name` y `publisher` |
| `message_sticker_pack_stickers` | `_id`, `message_row_id`, `file_name`, `is_animated`, `emojis`, `accessibility_label`, `is_lottie`, `mimetype`; **cambiado en 2.27.2.2:** más `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform`; índice `sticker_pack_stickers_message_row_id_index` sobre `message_row_id` |

El lector de 2.27.2.2 (`GET_MESSAGE_STICKER_PACK_STICKERS`) aplica `ORDER BY _id LIMIT ?` y registra `sticker-pack-stickers-truncated-on-read` cuando el pack tiene más filas que el límite; el origen del límite es una lectura de config (no resuelto). Las columnas de `message_sticker_pack` y sus dos índices (`pack_name`, `publisher`) no cambian. Esto sustituye el puntero del material inicial a la versión 2.26.34.4 (`StickerPackMessageMapper` / `message_sticker_pack`, citado solo por string de log) con la lista concreta de columnas de 2.26.41.6.

---

## 6. `stickerSyncRmrMessage` — confirmado ausente en 2.26.41.6 y 2.27.2.2

El campo 47 (`StickerSyncRMRMessage`: `filehash` repeated string, `rmrSource` string, `requestTimestamp` int64) **no** aparece en `C30628DTw` (el contenedor `Message`) para 2.26.41.6: ningún número de campo 47 lo mapea, y no existe ninguna clase o string que contenga `StickerSyncRMR`/`stickerSyncRmr` en ningún lugar del árbol decompilado. Esto coincide y amplía la propia observación del material inicial de que el campo ya estaba ausente en 2.26.36.1 — sigue ausente cinco builds después. Según el contrato de evidencia, esto es una **ausencia observada**, no una eliminación confirmada: si fue renombrado, movido a otro proto, o eliminado del todo es desconocido. Recomprobado en 2.27.2.2: `Message` (`C0260DAz`) no tiene campo 47 (los vecinos 46/48 a nivel de Message son `reactionMessage`/`interactiveResponseMessage`), y `rg -i stickerSyncRmr` sobre el árbol smali de consumer no devuelve nada. Sigue ausente.

Todavía existe una tabla con clave por `filehash`, pero con un propósito no relacionado: `RecentStickerDBStorage` (`C6VB`, `C17460jr`, `C6V8`) rastrea stickers enviados/recibidos localmente por hash de archivo para la bandeja de recientes — esto es contabilidad local, no el mensaje de sync del wire, y no debe confundirse con él.

---

## 7. API de sticker packs de terceros

Esta es una superficie de integración pública, documentada por convención (familia de permisos `com.whatsapp.sticker.READ`); todo lo siguiente es found en `AndroidManifest.xml` y las clases que lo respaldan. Reverificado 2.27.2.2 (manifest y smali): permiso, ambos componentes de añadir pack, activity `SEND_STICKER`, provider de whitelist y el host `whatsapp://stickerpack` sin cambios; los ids de clase de respaldo rotaron (resueltos por subsección).

### 7.1 Superficie del manifest

| Componente | Declaración |
|-----------|-------------|
| Permiso | `com.whatsapp.sticker.READ` — requerido como `android:readPermission` en el content provider propio de una app de terceros antes de que WhatsApp lo consulte |
| Activity de añadir pack | `com.whatsapp.stickers.ui.thirdpartystickers.AddThirdPartyStickerPackActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.ENABLE_STICKER_PACK` + `category DEFAULT` |
| Alias legacy de añadir pack | `activity-alias` `com.whatsapp.stickers.thirdpartystickers.AddThirdPartyStickerPackActivity` → mismo destino (mantenido para apps compiladas contra el nombre de paquete pre-refactor) |
| Activity de enviar un único sticker | `com.whatsapp.stickers.command.send.SendStickerCommandActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.SEND_STICKER` + `category DEFAULT` + `data mimeType="image/webp"` |
| Provider de verificación de whitelist | `com.whatsapp.provider.sticker_whitelist_check` → `WhitelistPackQueryContentProvider`, `exported="true"` |
| Provider de envío de packs (2.27.2.2) | `com.whatsapp.provider.sticker_pack_submission` → `com.whatsapp.stickers.submission.StickerPackSubmissionProvider`, `exported="true"`, sin permiso de manifest; condicionado en código a llamador de confianza, ver sección 7.7 |
| Deep link | `whatsapp://stickerpack` (`<data android:host="stickerpack" android:scheme="whatsapp"/>`); la activity/ruteo de destino para este host específico no se aisló en este pase (unknown) |

### 7.2 Contrato del intent `ENABLE_STICKER_PACK` (found, `AddThirdPartyStickerPackActivity`)

Extras de la solicitud (`String`): `sticker_pack_id`, `sticker_pack_authority`, `sticker_pack_name`.

Validación antes de buscar nada:
1. `getCallingActivity()` debe ser no nulo (el intent debe venir de `startActivityForResult`, no de un lanzamiento tipo broadcast).
2. `PackageManager.resolveContentProvider(sticker_pack_authority, …)` debe resolver a un provider.
3. El paquete del provider resuelto debe ser igual al paquete de la activity que llama — **una app solo puede responder por authorities que ella misma posee**.

Extras del resultado en el `Intent` devuelto (uno de): `add_successful=true`, `already_added=true`, `validation_error=<string>`, o `user_cancelled=true` (el usuario cerró el diálogo de añadir; 2.27.2.2: la clave literal es el string `user_cancelled`, la grafía anterior `CancelReason.USER_CANCELLED` era una etiqueta del decompilador). Nuevo texto de `validation_error` en 2.27.2.2: `sticker sound rejected` (sección 3.1). Los tres pasos de validación anteriores y los strings `cannot find the provider for authority: `, `does not own authority: `, `the calling activity package is null` se volvieron a encontrar en `AddThirdPartyStickerPackActivity` (2.27.2.2).

### 7.3 Contrato del content-provider de contenido de pack (found, `StickerContentProviderFetcher`/`C179697lN`, `C175327dG`; 2.27.2.2: fetch de metadata en `X/H2A`, fetch de stickers en `X/H4U`)

WhatsApp lee un pack de terceros consultando el provider *propio de la app que llama* en la authority dada, condicionado a `readPermission == "com.whatsapp.sticker.READ"` en ese provider:

| URI | Columnas devueltas |
|-----|-------------------|
| `content://<authority>/metadata/<identifier>` | `sticker_pack_identifier`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_icon`, `android_play_store_link`, `ios_app_download_link`, `image_data_version`, `whatsapp_will_not_cache_stickers`, `animated_sticker_pack` |
| `content://<authority>/stickers/<identifier>` | `sticker_file_name`, `sticker_emoji`, `sticker_accessibility_text`; 2.27.2.2: más `sticker_sound_file_name` opcional (sección 3.1) |
| `content://<authority>/stickers_asset/<identifier>/<filename>` | stream abrible (icono de bandeja o archivo de sticker individual) |

Validación encontrada en el fetcher: `authority`/`identifier` rechazan caracteres inválidos; `identifier` ≤ 128 caracteres; el `sticker_pack_identifier` devuelto debe reflejar el identifier solicitado; el nombre de archivo de `sticker_pack_icon` ≤ 128 caracteres; `android_play_store_link` debe contener `play.google.com`, `ios_app_download_link` debe contener `itunes.apple.com` o `apps.apple.com`; `publisher`/`name` no vacíos y ≤ 128 caracteres; el id de `tray` no vacío; el conteo de stickers debe estar dentro de `[flag 17124, flag 17327]` inclusive (límites de token de diccionario, valores numéricos no resueltos; 2.27.2.2: `0x42e4`/`0x43af` leídos en `X/H4U`); cada asset de sticker obtenido tiene un tope vía `(Math.min(animated ? 500 : 100, 1024) + 1) * 1024` bytes = **103424** (estático, ~101 KB) o **513024** (animado, ~501 KB); **corregido en 2.27.2.2:** la cifra anterior "512512 (500,5 KB)" fue un desliz aritmético, y el smali (`X/H4U`) compara la longitud del archivo guardado contra ese valor menos 1, por lo que el archivo más grande aceptado es de 103423 / 513023 bytes; un archivo sobredimensionado registra `sticker exceeds size limit` y lanza `Sticker file exceeds size limit`; los streams no legibles se descartan con el archivo puesto a null (lectura de 2.26.41.6, no recomprobada). Una ruta relacionada `app may have been deleted` / `third_party_sticker_app_deleted` maneja la desaparición del paquete del provider a mitad del fetch (vuelta a encontrar en 2.27.2.2, también `third_party_sticker_read_permission_missing` y `third_party_sticker_pack_restricted`). También found en 2.27.2.2 (`X/H2A`, `X/H4U`; no registrado para 2.26.41.6): el icono de bandeja debe parsear como imagen con alto y ancho comprobados (dimensiones no resueltas), límite de tamaño **50 KB**, y un icono de bandeja que no sea PNG se registra como `third_party_sticker_tray_icon_non_png`; como máximo 3 emojis por sticker (sección 2.3).

Un flag booleano separado (**13081**) controla si un pack ya en whitelist se vuelve a buscar en el content provider o se sirve desde cache, y el flag **22198** alterna entre un flujo de añadir antiguo con diálogo síncrono y el ruteo directo a la pantalla de previsualización del sticker pack; el flag **13711** selecciona entre dos variantes internas de instalación (`C175327dG.A00` vs `A01`) al instalar vía la ruta de shortcut del content-provider (sección 7.6) en lugar de la activity (lecturas de 2.26.41.6). **Cambiado en 2.27.2.2:** ya no queda ninguna lectura literal de `0x3319` (13081), `0x56b6` (22198) ni `0x358f` (13711) en `AddThirdPartyStickerPackActivity`, `StickerCommandProvider` ni en ninguna clase de sticker (los tres ids aparecen solo en el mapa de defaults `X/07U` y en las tablas de ids `X/08l`/`X/0E0`; `0x358f` también aparece en switches de eventos QPL no relacionados `X/8Sy`, `X/8UA`). Si los comportamientos fueron eliminados o movidos detrás de otra compuerta es desconocido. (La referencia anterior a la "sección 7.5" para la ruta de shortcut era errónea; es la 7.6.)

### 7.4 Contrato del intent `SEND_STICKER` (found, `SendStickerCommandActivity`; 2.27.2.2: las comprobaciones salieron de la activity a `X/HYd`/`X/FVC`)

Datos: una URI `content://`, del provider propio de la app que llama, cuya authority debe resolver a ese mismo paquete que llama. El archivo referenciado debe decodificar como exactamente **512×512** WebP y pesar ≤ **500000 bytes**; el cliente lo re-estampa a través del pipeline normal de sticker (hash, almacenar, adjuntar) y adjunta estos extras de `Intent` como metadatos de pack `Sticker` si están presentes: `sticker_accessibility_text`, `sticker_pack_id`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_ios_store_link`, `sticker_pack_play_store_link` (los dos enlaces de tienda se validan con las mismas comprobaciones de dominio de la sección 7.3). Recomprobación 2.27.2.2: `0x200` (512), `0x7a120` (500000) y el texto `the sticker is not a 512px WebP` están presentes en `X/HYd`; los strings propios de la activity se reducen a `no sticker uri`, `send_started`, `user_cancelled`.

**Añadido en 2.27.2.2 (found, no registrado para 2.26.41.6):** antes de examinar la URI, `X/HYd` llama a una comprobación de confianza del llamador (`X/MKm.A03(callingPackage)`); un paquete no confiable se rechaza con `the calling package is not trusted`. "De confianza" significa que el par (nombre de paquete, digest del certificado de firma) está en un objeto allowlist (`X/MKQ`); el contenido de la allowlist no se leyó, por lo que qué remitentes de terceros pasan es desconocido. Una segunda compuerta rechaza con `sending from Sticker Store is disabled` cuando un objeto de config (`X/GKh`) está desactivado. El resto de comprobaciones son las de 2.26.41.6, vueltas a encontrar como strings: `the sticker uri is not a content uri`, `the sticker uri has no authority`, `cannot find the provider for the sticker uri`, `the calling activity does not own the sticker uri authority`, `the sticker file could not be hashed`, `the sticker could not be stored`. Si la compuerta de confianza es nueva en 2.27.2.2 o solo se notó ahora es desconocido.

### 7.5 Provider de verificación de whitelist (found, `WhitelistPackQueryContentProvider`; 2.27.2.2: sin cambios, strings `the calling package `, ` does not own the queried authority: `, `result`, sufijo MIME `.is_whitelisted` vueltos a encontrar, respaldado por `ThirdPartyWhitelistedPacksStore`)

`content://com.whatsapp.provider.sticker_whitelist_check/<match>?authority=<pkg-authority>&identifier=<pack-id>` — cursor de una sola fila, una sola columna (`result`, `0`/`1`) que responde "¿este pack ya está añadido?". La validación de quien llama refleja la 7.2: el paquete que llama debe ser igual al paquete que posee la `authority` consultada. Tipo MIME devuelto por `getType()`: `vnd.android.cursor.item/vnd.com.whatsapp.provider.sticker_whitelist_check.is_whitelisted`.

### 7.6 Provider interno de comandos de sticker (found, `StickerCommandProvider`, `com.whatsapp.provider.sticker_command`, `exported="true"`; solo consumer: el manifest de Business de 2.27.2.2 no tiene entrada `sticker_command`)

No forma parte del contrato de terceros anterior — este es el provider propio de WhatsApp, consultado por las propias superficies de UI/asistente de WhatsApp, con dispatch por último segmento de ruta de la URI:

| Ruta | Comportamiento |
|------|-----------|
| `installPack?authority=&identifier=` | instala un pack vía la misma ruta de fetch/validación `C175327dG` de la sección 7.3, saltándose la UI de la activity |
| `removePack?authority=&identifier=` | desinstala un pack previamente añadido |
| `generate?prompt=` | 2.26.41.6: generación de sticker con AI (sección 8); la longitud del prompt debe ser de 3–200 caracteres tras el trim. **2.27.2.2: ausente** |
| `availability` | 2.26.41.6: devuelve `{available, consent_required}`. **2.27.2.2: ausente** |
| `image/<token>` (vía `openFile`) | 2.26.41.6: transmite de vuelta un sticker generado por token opaco. **2.27.2.2: ausente** (la clase no tiene `openFile` ni strings `generate`/`availability`/`consent_required`) |

**Cambiado en 2.27.2.2 (found):** el `query` del provider despacha solo por el último segmento de ruta `installPack` y `removePack`; cualquier otro obtiene `Unknown URI path`. Ambos toman los parámetros de query `authority` y `identifier` (`Missing authority` / `Missing identifier` en caso contrario) y devuelven una columna `result`; los fallos de instalación registran `app restricted`, `validation failed`, `fetch failed`, `invalid pack`. Antes del dispatch el provider aplica la comprobación de llamador de confianza (allowlist `X/MKm` de paquete más digest del certificado de firma, ver sección 7.4); un llamador no confiable recibe una `SecurityException` de `X/Ql3.A00`. `AiStickerCommands` y las clases de elegibilidad/consentimiento al estilo `C174467bs` no se encuentran bajo sus nombres o strings antiguos en ningún lugar del árbol de 2.27.2.2.

### 7.7 Provider de envío de packs (found en 2.27.2.2, `StickerPackSubmissionProvider`)

No está en el write-up de 2.26.41.6; presencia previa desconocida. `com.whatsapp.provider.sticker_pack_submission`, `exported="true"`, sin permiso de manifest (presente en los manifests de consumer y Business). Solo lectura (`Read-only surface` ante intentos de escritura, `Unknown URI path` en rutas desconocidas):

| Ruta | Comportamiento |
|------|-----------|
| `query` de la ruta `packs` | `MatrixCursor` con columnas `token`, `name`, `sticker_count`, una fila por pack guardado localmente; la lista está vacía a menos que la compuerta de abajo esté abierta |
| `openFile` (modo `r`) de un token de pack con hoja `tray` o `pack` | icono de bandeja escrito como PNG (`StickerPackSubmissionWriter/writeTray`), o el ZIP del pack (`Could not write the pack`); un token desconocido da `Unknown token` |

Compuertas: la misma comprobación de llamador de confianza que en 7.6 (`X/MKm` y luego `X/Ql3.A00`), más la AB prop **41021** (`0xa03d`, valor por defecto compilado **false**, encontrado en el mapa de defaults `X/07U`) y una segunda comprobación en runtime (`X/0qq.A07()`, significado no resuelto). Así, por defecto el provider responde con una lista de packs vacía. El propósito se infiere del nombre (entregar packs locales a una superficie de envío de confianza); no se localizó ningún consumidor.

---

## 8. Stickers generados con AI (found, `AiStickerCommands`, `StickerCommandProvider` en 2.26.41.6; ruta GraphQL en 2.27.2.2)

`isAiSticker` (campo 20) marca un `StickerMessage` como generado con AI; el string de tipo es `genai_sticker` (sección 2.2; vuelto a encontrar como literal en 2.27.2.2). En 2.26.41.6 la generación se disparaba desde la UI local a través de la ruta del provider `generate` (7.6): las compuertas de elegibilidad (`C174467bs.A00`) y consentimiento (`A02`) se comprobaban antes de cualquier llamada de generación; los resultados volvían como una lista de `token`s opacos resueltos más tarde mediante `image/<token>`. El backend (en el dispositivo vs. del lado del servidor) era desconocido desde esa ruta de código.

**Cambiado en 2.27.2.2 (found):** esa ruta de provider ya no existe (sección 7.6). El flujo de stickers con AI es una ruta GraphQL que responde la pregunta del backend hasta donde llega el cliente: la solicitud de generación es una llamada al servidor (`found`; qué modelo corre en el servidor es desconocido).

| Ítem | Valor |
|------|-------|
| Compuerta | AB prop **41928** (`0xa3c8`), valor por defecto compilado **false** en `X/07U` (consumer) y en Business `X/07H`; compuerta de entrada `X/6cN`; también leída por `StickerFileCreator`, `X/H1t` (`sendComposedSticker`) y el almacén de arte de stickers con AI, por lo que es el flag paraguas, no solo el botón de entrada |
| Consentimiento del usuario | debe aceptarse la interacción Bot-TOS de Meta AI `INVOKE_TOS` |
| Elegibilidad | query GraphQL `AiStickersEntryEligibilityQuery`, doc_id `30042812505336437` (client id `whatsapp-android-www`); la respuesta booleana en cache forma parte de la compuerta |
| Create | mutation `AiStickerImagineCreateMutation`, doc_id `29246551025006770` (nuevo en 2.27.2.2 según `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); las variables incluyen `prompt`, `sticker_mode`, `sticker_style`, `intents_surface = "WHATSAPP_AI_STICKERS"` |
| Edit | mutation `AiStickerImagineEditMutation`, doc_id `28485789394428525` (nuevo en 2.27.2.2) |

Nivel de evidencia: los nombres de operación y el string de superficie son found en smali, los tres doc_ids son found en la tabla de persisted-query distribuida (`assets/whatsapp-android-www_client_persist_ids.json`), nunca probados en un servidor; las formas de respuesta más allá de los nombres de tipo de resultado (`XFBGenAIImagineResultSuccess`, `...GenericError`, `GenAIImagineResultRateLimitForNewAppError`) son desconocidas. Fuente: research archive `Etc/dev-beta-features-2.27.2.2/deep/g39.md`.

---

## 9. Búsqueda de stickers (found, `StickerSearchManager`, `EmojiGroupMapper`, paquete de sugerencias contextuales)

Completamente local, no es una consulta al servidor. `StickerSearchManager.A00` toma una consulta en texto libre, la resuelve a un conjunto de caracteres emoji vía `EmojiGroupMapper`, los une en un string separado por espacios, y hace coincidir ese string contra el campo `emojis` **almacenado localmente** de cada `StickerMessage`/`Sticker` de pack (sección 2.3) más candidatos usados recientemente/destacados, dividiendo los resultados en los grupos "coincidencia exacta de emoji" vs. "otros" y truncando a un límite de token de diccionario (flag **22573**; 2.27.2.2: `0x582d` sigue leyéndose en `StickerSearchManager$performSearch$2` y `X/5AQ`). Un flag `includeAvatarResults` separado condiciona si los stickers de avatar participan, protegido detrás de su propia comprobación de elegibilidad. Esto confirma — y eleva de "puede contener… desconocido" a found — que el campo string `emojis` del proto es la clave de índice de búsqueda del lado del cliente, no solo una etiqueta de visualización.

---

## 10. Cifrado de media (enlace, no repetido)

Toda referencia de media que lleva un sticker (`stickerMessage`, `stickerPackMessage`, sus thumbnails) pasa por el pipeline de media idéntico documentado en [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md): clave de media aleatoria de 32 bytes, HKDF-80 (`WhatsApp Image Keys` para `sticker`, `WhatsApp Sticker Pack Keys` para `sticker-pack`, `WhatsApp Sticker Pack Thumbnail Keys` para el thumbnail del pack, el manejo tipo `WhatsApp Image Thumbnail Keys` no se usa aquí — los thumbnails de sticker y de pack tienen sus propios strings info dedicados), AES-CBC + HMAC-SHA256 truncado a 10 bytes, `fileSha256`/`fileEncSha256`, hosts emitidos por `media_conn`, y la forma de URL de subida `/mms/<type>/<hash>`. Nada específico de stickers cambia nada de eso; ver las secciones 2–9 de ese informe para las tablas completas de derivación, reintento y códigos de error.

---

## 11. Feature flags (ids como se leen en los sitios de llamada; nombres sin resolver; recomprobado contra el smali de 2.27.2.2, deltas en línea)

| Flag | Dónde | Controla |
|------|-------|----------|
| **1900** | constructor de `C161826tK` (2.27.2.2: `X/Fm2`, también `X/Fm3`, `X/GnP`, `X/HaM`) | presupuesto de tamaño (KB) de extracción del ZIP de pack, por entrada y agregado; valor por defecto compilado 2.27.2.2: 1024 |
| **13081** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | re-fetch vs. cache para un pack de terceros ya en whitelist; **2.27.2.2: no se encontró sitio de llamada**, id solo en `X/07U`/`X/08l`/`X/0E0` |
| **13711** | `StickerCommandProvider`, `AddThirdPartyStickerPackActivity` (2.26.41.6) | selecciona la variante de ruta de instalación (`C175327dG.A00` vs `A01`); **2.27.2.2: no se encontró sitio de llamada en stickers** |
| **17124** / **17327** | `StickerContentProviderFetcher` (2.27.2.2: `X/H4U`, 17327 también `X/HIL`) | conteo mínimo / máximo de stickers aceptado de un pack de terceros |
| **22198** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | flujo de añadir con diálogo asíncrono vs. ruteo directo a pantalla de previsualización; **2.27.2.2: no se encontró sitio de llamada** |
| **22573** | `StickerSearchManager` (2.27.2.2: vuelto a encontrar) | límite de resultados de búsqueda local |
| **41928** | `X/6cN` y otros (2.27.2.2) | compuerta paraguas de stickers con AI, por defecto false (sección 8); un id real de AB prop sin nombre en el catálogo |
| **41021** | `StickerPackSubmissionProvider` (2.27.2.2) | compuerta del listado `packs`, por defecto false (sección 7.7) |

---

## 12. Baileys (`baron-baileys-v2`, lectura de código fuente, nada probado)

| Aspecto | Baileys | Android 2.26.41.6 |
|--------|---------|-------------------|
| Campos de `Message.StickerMessage` | conjunto de campos idéntico incluyendo `audioMessage` (26, `oneof audio`) — el código fuente del proto coincide campo a campo con el layout decompilado de 2.26.41.6 | igual (sección 2.1) |
| Campos de `Message.StickerPackMessage` | conjunto de campos idéntico (1–22) | igual (sección 5.1) |
| Enviar un sticker | `prepareWAMessageMedia({ sticker })` construye `stickerMessage` a través de la ruta genérica de preparación de media (`MmsType` `sticker`, Image HKDF info); la opción `stickerAudio` adjunta un `audioMessage` preparado sobre `m.stickerMessage.audioMessage` | mismo pipeline de media según [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) sección 17 |
| Enviar un pack | la entrada `stickerPackMessage`/`stickerPack` se pasa a través de `StickerPackMessage.fromObject` sin validación adicional | el cliente además valida vía el extractor de ZIP y las restricciones de la DB (secciones 5, 6) antes de aceptar un pack que él mismo construye |
| Decodificación | `decode-wa-message.js` mapea `isAvatar`→`avatar_sticker`, `isAiSticker`/`isGenAI`→`genai_sticker`; `messages-send.js` mapea `isLottie`→`1p_sticker` antes de `isAvatar`/`sticker` plano al derivar el string de tipo saliente | mismos tres strings de tipo de mensaje encontrados en el dispatch de analytics de Android (`avatar_sticker`, `genai_sticker`, más `1p_sticker`/`user_created_sticker`); orden de precedencia exacto de Android sin confirmar (sección 2.2) |
| Intents/providers de pack de terceros | no implementado — Baileys no tiene superficie de `Intent`/`ContentProvider` de Android | superficie completa, sección 7 (2.27.2.2: más `sticker_pack_submission`, sección 7.7) |
| Wrappers `lottieStickerMessage` / `audioStickerMessage` / `audioStickerPackMessage` | presentes como un campo `FutureProofMessage` desnudo solo en el proto (142 no se releyó en el código fuente de Baileys para 2.27.2.2); no se encontró encoder/decoder dedicado | mismo envoltorio desnudo, tampoco se encontró manejo específico del campo (sección 3) |

---

## 13. Casos de error

| Síntoma | Causa | Solución |
|---------|-------|-----|
| `ENABLE_STICKER_PACK` devuelve `validation_error` "cannot find the provider for authority" | el string `authority` de la app de terceros no resuelve a ningún provider instalado | la app que publica el sticker pack debe declarar y exportar su provider bajo esa authority exacta |
| `ENABLE_STICKER_PACK` devuelve "does not own authority" | el paquete que llama difiere del paquete del provider resuelto | una app solo puede responder por authorities dentro de su propio paquete |
| Añadir pack falla silenciosamente con "sticker count should be between X and Y" | la consulta `stickers` del pack devolvió un conteo de filas fuera de `[flag 17124, flag 17327]` | mantener el cursor de terceros `/stickers/<id>` dentro de los límites configurados por el servidor |
| `SafeZipEntrySaver: File being unzipped is too big` / "Too many files to unzip" | el ZIP del pack excede el presupuesto de bytes por entrada/agregado o el tope de 65 entradas | reducir el pack o dividir los stickers entre varios packs |
| `tray image name invalid` / error de longitud de nombre | el `sticker_pack_icon` de terceros contiene caracteres inválidos o excede 128 caracteres | sanear y acortar el nombre de archivo de la bandeja |
| `StickerPackZipEntrySaver/file in zip is not valid` | el tipo de contenido detectado de una entrada extraída no coincide con su extensión/MIME declarado | enviar entradas cuyos bytes realmente coincidan con `png`/`webp`/`was` |
| `the sticker is not a 512px WebP` (`SEND_STICKER`) | la imagen del intent de sticker individual no es exactamente 512×512 | redimensionar antes de enviar el intent |
| `the calling package is not trusted` (`SEND_STICKER`, 2.27.2.2) | el par paquete que llama/certificado de firma no está en la allowlist de llamadores de confianza del cliente | nada desde el lado del llamador; contenido de la allowlist desconocido |
| `sticker sound rejected` (`ENABLE_STICKER_PACK`, 2.27.2.2) | la entrada `sticker_sound_file_name` de un pack falló las comprobaciones de sonido | eliminar o corregir la entrada de sonido (límites en la sección 3.1; validación exacta del sonido no recorrida) |
| `emoji count exceed limit, sticker name:` (2.27.2.2) | más de 3 entradas `sticker_emoji` en un mismo sticker | como máximo 3 emojis por sticker |

---

## 14. Distinciones clave

| No confundir | Hecho |
|----------------|------|
| `StickerMessage.audioMessage` (campo 26) vs. `Message.audioStickerMessage` (campo 134) | el primero es un `AudioMessage` embebido confirmado dentro de un envío de sticker; el segundo es un campo wrapper de nivel superior separado, aún opaco, nuevo en este build |
| `isLottie` (flag por sticker) vs. `Message.lottieStickerMessage` (wrapper del campo 74) | el flag está vinculado a un formato de archivo concreto y found (ZIP `.was` con `animation/animation.json`); el payload anidado del campo wrapper aún está sin resolver — no se ha demostrado que sean el mismo mecanismo |
| `stickerSyncRmrMessage` (mensaje de wire, ausente) vs. `RecentStickerDBStorage` (tabla local con clave `filehash`) | el primero ya no existe en el wire en este build; el segundo es contabilidad local no relacionada que da la casualidad de que también tiene clave por hash de archivo |
| Contrato de pack de terceros (secciones 7.2–7.5, provider de la app externa) vs. `StickerCommandProvider` (sección 7.6, provider propio de WhatsApp) | ambos pueden "instalar un pack por authority+identifier", pero el primero es WhatsApp *leyendo el provider de otra app*, el segundo es el shortcut interno de WhatsApp alrededor de su propia UI de activity |
| Generación de stickers con AI (`isAiSticker`, flujo GenAI) vs. apps de terceros de AI/sticker | el primero es la propia funcionalidad in-app de WhatsApp (2.26.41.6: detrás de `StickerCommandProvider`; 2.27.2.2: detrás de las operaciones GraphQL `AiStickerImagine*`); no tiene nada que ver con el contrato de content-provider de terceros |

---

## 15. Flujo: añadir un sticker pack de terceros

```
[Third-party app]  exports ContentProvider at authority X, readPermission=com.whatsapp.sticker.READ
     │  startActivityForResult(ACTION_ENABLE_STICKER_PACK, extras: sticker_pack_id, sticker_pack_authority=X, sticker_pack_name)
     ▼
[AddThirdPartyStickerPackActivity]  getCallingActivity() != null?
     │  resolveContentProvider(X) exists?  calling package == provider's package?
     ▼  (all pass)
[StickerContentProviderFetcher]  query content://X/metadata/<id>
     │  validate identifier echo, name/publisher length, tray icon name, store links
     ▼
[StickerContentProviderFetcher]  query content://X/stickers/<id>  (sticker_file_name, sticker_emoji, sticker_accessibility_text)
     │  validate count in [flag 17124, flag 17327], accessibility text ≤ 125/250 chars
     ▼
[StickerContentProviderFetcher]  openInputStream content://X/stickers_asset/<id>/<file>  per sticker + tray icon
     │  cap ~101 KB (static) / ~501 KB (animated) per asset (2.27.2.2 correction, section 7.3)
     ▼
[Client]  store pack + stickers, mark whitelisted (ThirdPartyWhitelistedPacksStore)
     │
     ▼
[AddThirdPartyStickerPackActivity]  result Intent: add_successful=true | already_added=true | validation_error=<reason>
     │
     ▼
[Third-party app]  onActivityResult()
```

---

## 16. Incógnitas

| Ítem | Estado |
|------|--------|
| Payload anidado de `lottieStickerMessage` (74), `audioStickerMessage` (134) y `audioStickerPackMessage` (142) | los campos existen, wrapper genérico `FutureProofMessage`, contenido sin resolver (2.27.2.2) |
| Precedencia exacta en Android para los strings de tipo `sticker` vs. `1p_sticker` vs. `user_created_sticker` | solo se encontró el mapeo en el bytecode de analytics, no la función que selecciona |
| Campo `premium` (24) en `StickerMessage`/`Sticker` | no se localizó consumidor |
| Valores numéricos detrás de los flags de token de diccionario 17124, 17327, 22573 | ids de token encontrados, valores en vivo no resueltos estáticamente; 1900 tiene valor por defecto compilado 1024 (2.27.2.2), valor del servidor desconocido |
| Activity de destino del deep link `whatsapp://stickerpack` | el host está declarado en el intent-filter de deep-link genérico del manifest; qué pantalla interna lo consume no se aisló |
| Backend de generación de stickers con AI | 2.27.2.2: operaciones GraphQL del servidor (sección 8); modelo, forma de respuesta y reglas de elegibilidad desconocidos |
| Allowlist de llamadores de confianza detrás de `SEND_STICKER`, `sticker_command`, `sticker_pack_submission` (2.27.2.2) | la allowlist (paquete, digest de certificado) `X/MKQ` no se leyó; qué llamadores pasan es desconocido |
| Consumidores y significado de la AB prop 41021 / de `X/0qq.A07()`; quién llama a `sticker_pack_submission` | no localizados |
| Si `premium` (7) en el `Sticker` anidado y `premium` (24) en `StickerMessage` tienen algún comportamiento de wire | campo 24 presente en el schema de 2.27.2.2 (búsqueda de consumidores no repetida); campo 7 no emitido por la extracción |
| Si el servidor aplica sus propios límites de tamaño/conteo de pack más allá de los del cliente | del lado del servidor, desconocido |
| El destino de `stickerSyncRmrMessage` (renombrado, movido o eliminado) | confirmado ausente del proto de wire desde 2.26.36.1 hasta 2.26.41.6 y de nuevo en 2.27.2.2; eliminación no confirmada |
| Tráfico | nada capturado; sin prueba dinámica |
