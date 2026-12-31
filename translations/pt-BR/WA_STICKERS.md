<!-- src-sha1: 75550bd8a1f771ac44f6313b1849987b0207ab42 -->
# WhatsApp Stickers — Full RE Report
**Versão:** 2.26.41.6 | **Data:** 2026-11-01
**Escopo:** proto `Message.StickerMessage` (metadados de imagem/Lottie, flags de avatar/AI/premium, `emojis`, `accessibilityLabel`), sound stickers embutidos (`StickerMessage.audioMessage`), wrappers genéricos `lottieStickerMessage` / `audioStickerMessage`, `stickerPackMessage` (compartilhamento de pack), armazenamento local de sticker pack e o formato ZIP `.was`/Lottie, `stickerSyncRmrMessage` (confirmado ausente), intents de third-party sticker pack e contrato de content provider, provider `sticker_pack_submission`, geração de sticker por AI (caminho de provider e caminho GraphQL), busca local de stickers, feature flags; a criptografia de mídia não é repetida (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md))

---

## 1. Visão geral

Um "sticker" no Android é um de vários tipos de mensagem de wire mais um grande subsistema de app first-party (loja, recentes locais, busca, geração por AI) e uma superfície pública de integração third-party (intents + content providers). Todos os bytes de mídia (imagem do sticker, ZIP do pack, thumbnails) trafegam pelo mesmo pipeline de mídia criptografada que qualquer outro anexo — ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) seção 3 para as linhas de `MmsType` (`sticker`, `sticker-pack`, `thumbnail-sticker-pack`, `newsletter-sticker`, `newsletter-sticker-pack`).

| Entidade | Campo de `Message` | Wire type | Papel |
|--------|------------------|-----------|------|
| Sticker individual | `stickerMessage` | **26**, `StickerMessage` (`C30611DTf`; 2.27.2.2: `C0249DAn`) | uma imagem/animação de sticker enviada em um chat |
| Sound sticker (embutido) | `StickerMessage.audioMessage` | campo **26** de `StickerMessage`, `oneof audio` → `AudioMessage` | um clipe de voz curto anexado a um envio de sticker |
| Wrapper Lottie | `lottieStickerMessage` | **74**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | envelope genérico, o nome sugere um payload específico de Lottie; conteúdo aninhado não resolvido |
| Wrapper audio-sticker | `audioStickerMessage` | **134**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | mesmo padrão de envelope genérico, novo na 2.26.41.6; ainda presente, ainda um `FutureProofMessage{ message }` puro na 2.27.2.2; conteúdo aninhado não resolvido |
| Wrapper audio-sticker-pack | `audioStickerPackMessage` | **142**, `FutureProofMessage` (`C0243DAf`) | (2.27.2.2) wrapper irmão, visto pela primeira vez na extração da 2.26.48.10 (ausente na 2.26.47.6), inalterado na 2.27.2.2; conteúdo aninhado não resolvido, significado inferred a partir do nome |
| Sticker pack | `stickerPackMessage` | **86**, `StickerPackMessage` (`C30610DTe`; 2.27.2.2: `DAX`) | compartilha/instala um pack (ZIP de stickers) |
| Pedido de sync de sticker | `stickerSyncRmrMessage` | **47** (builds antigas) | **ausente** do proto `Message` na 2.26.41.6 e ainda ausente na 2.27.2.2 (ver seção 6) |
| Reação de sticker em status | `statusStickerInteractionMessage` | **110**, `StatusStickerInteractionMessage` (`C30560DRg`; 2.27.2.2: `D76`: `key` 1, `stickerKey` 2, `type` 3) | sticker de reação em uma postagem de status; fora do escopo aqui além deste apontamento |
| Add-pack third-party | `Intent` Android | `com.whatsapp.intent.action.ENABLE_STICKER_PACK` | app externo pede ao WhatsApp para importar um pack que ele hospeda |
| Envio third-party | `Intent` Android | `com.whatsapp.intent.action.SEND_STICKER` | app externo entrega um sticker WebP único ao seletor do WhatsApp |
| Contrato de conteúdo do pack | `ContentProvider` (próprio do app externo) | `content://<authority>/metadata`, `/stickers`, `/stickers_asset` | como o WhatsApp lê um pack third-party |
| Geração de sticker por AI | `ContentProvider` (próprio do WhatsApp) | `content://com.whatsapp.provider.sticker_command/generate` (2.26.41.6) | criação de sticker por GenAI no app, consumida via chamadas de content provider, não uma mensagem de chat. **Alterado na 2.27.2.2:** o caminho `generate` não existe mais no provider; a geração é um caminho GraphQL (seção 8) |
| Provider de submissão de pack | `ContentProvider` (próprio do WhatsApp) | `content://com.whatsapp.provider.sticker_pack_submission` (`exported="true"`) | (2.27.2.2) exportação somente leitura dos packs mantidos localmente para um chamador confiável, ver seção 7.7 |

Os níveis seguem `IMPORTANT.md`: **found** = lido diretamente no código decompilado/strings/manifest, **inferred** = deduzido pelo formato do código, **unknown** = não resolvido. Toda a evidência aqui é estática (APK decompilado + manifest); nada foi capturado no wire.

**Reverificação da 2.27.2.2 (estática, árvore apktool consumer mais schema extraído; Business conferido apenas via manifest):** os protos de wire de `StickerMessage` e `StickerPackMessage` (externo) estão inalterados; novos ou corrigidos: o `Sticker` aninhado do pack tem `audio` (8) e nenhum `premium` (7) emitido, o BD de packs ganhou colunas de áudio, sound stickers chegam a packs e a packs third-party (seção 3.1), `sticker_command` perdeu os caminhos `generate`/`availability`/`image` e o fluxo de AI é GraphQL (seções 7.6, 8), novo provider `sticker_pack_submission` (7.7), gates de chamador confiável (7.4, 7.6), as flags 13081/22198/13711 não têm mais pontos de chamada (7.3, 11), aritmética do limite de assets corrigida (7.3). Version/Date do cabeçalho intencionalmente mantidos em 2.26.41.6: as seções 9, 10, 12, 13 não foram reverificadas de ponta a ponta. Ids de classe exibidos sem tag de versão são ids da 2.26.41.6 que rotacionaram.

---

## 2. `Message.StickerMessage` (campo 26)

### 2.1 Campos (found, `C30611DTf`; 2.27.2.2: `C0249DAn`, conjunto de campos idêntico)

| Campo | # | Tipo | Uso |
|-------|---|------|-----|
| `url` | 1 | string | URL completa legada |
| `fileSha256` | 2 | bytes | hash do texto puro |
| `fileEncSha256` | 3 | bytes | hash do texto cifrado+MAC, também o hash do caminho de upload |
| `mediaKey` | 4 | bytes | chave de 32 bytes, HKDF info `WhatsApp Image Keys` (pipeline de mídia, não repetido aqui) |
| `mimetype` | 5 | string | `image/webp` para stickers comuns |
| `height` / `width` | 6 / 7 | uint32 | dimensões em pixels |
| `directPath` | 8 | string | caminho de download |
| `fileLength` | 9 | uint64 | tamanho do texto cifrado |
| `mediaKeyTimestamp` | 10 | int64 | segundos |
| `firstFrameLength` / `firstFrameSidecar` | 11 / 12 | uint32 / bytes | sidecar para o primeiro quadro da animação (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) seção 7) |
| `isAnimated` | 13 | bool | WebP animado |
| `pngThumbnail` | 16 | bytes | thumbnail inline |
| `contextInfo` | 17 | `ContextInfo` | metadados de citação/resposta/anúncio |
| `stickerSentTs` | 18 | int64 | timestamp de envio |
| `isAvatar` | 19 | bool | sticker de avatar |
| `isAiSticker` | 20 | bool | sticker gerado por AI |
| `isLottie` | 21 | bool | o payload do sticker é uma animação Lottie, não um WebP comum (ver seção 4) |
| `accessibilityLabel` | 22 | string | texto para leitor de tela |
| `premium` | 24 | int32 | não resolvido (nenhum consumidor encontrado na 2.26.41.6; presente inalterado no schema da 2.27.2.2, busca de consumidor não repetida) |
| `emojis` | 25 | string | **uso found**: tag de busca local, ver seção 9 |
| `audioMessage` | 26 | `AudioMessage` (`oneof audio`) | clipe de sound sticker embutido, ver seção 3 |

Reverificado na 2.27.2.2: todos os 22 campos, números e tipos inalterados (schema extraído `Tools/proto-extractor/research/2.27.2.2`, `StickerMessage` não está entre as 37 classes alteradas do diff 2.26.49.6 para 2.27.2.2; `audio` continua `oneof` em 26, agora `DAO`). Lacunas nos números de campo 14, 15, 23: nenhum campo definido; uso anterior desconhecido. Isso corrige a nota inicial de `Messages/stickerMessage`, que lista `emojis` (25) como o último campo e nem inclui o campo 26 (`audioMessage`) — confirmado presente em `C30611DTf` na 2.26.41.6 (`AUDIO_MESSAGE_FIELD_NUMBER = 26`; 2.27.2.2: mesmo layout) e corresponde ao bloco `oneof audio` do proto atual de `baron-baileys-v2`.

### 2.2 Classificação por string de tipo de mensagem (found)

Strings de tipo observadas associadas a um envio de `StickerMessage`/`StickerPackMessage`, coletadas do despacho de analytics (`C21880sC`; 2.27.2.2: as seis strings reencontradas como literais em `X/0zJ`, `X/BHh`, `X/Cn1`, `X/DQB`, ids de classe não mapeados um a um) e do helper de tipo de sticker: `sticker`, `avatar_sticker`, `genai_sticker`, `1p_sticker`, `user_created_sticker`, `sticker_pack`. `avatar_sticker` e `genai_sticker` vêm de `isAvatar`/`isAiSticker`; `1p_sticker` e `user_created_sticker` se alinham com o enum `StickerPackOrigin` (seção 5), mas a função de decisão exata que escolhe entre `sticker`, `1p_sticker` e `user_created_sticker` não foi isolada nesta passagem (precedência unknown). O Baileys (`messages-send.js`) verifica `isLottie` antes de `isAvatar` ao derivar essa string no lado do cliente; se o Android faz o mesmo não foi confirmado.

### 2.3 `emojis` e `accessibilityLabel` (found, aprimorado a partir do material inicial)

- `emojis` (25): consumido por `EmojiGroupMapper`/`StickerSearchManager` como a string de tag de busca local — confirma seu propósito além do nome do campo (seção 9). Não consultado no servidor.
- `accessibilityLabel` em um *sticker enviado* e `sticker_accessibility_text` em um *sticker de pack third-party* (`StickerContentProviderFetcher`, seção 8) são limitados a **125** caracteres para um sticker estático e **250** para um animado (`ThirdPartyStickerFetcher`, inteiros literais 125/250; 2.27.2.2: ainda `0x7d`/`0xfa` em `X/H4U`; o JADX exibe erroneamente o branch de 125 como um campo não relacionado `C30628DTw.SPLIT_PAYMENT_MESSAGE_FIELD_NUMBER` porque esse campo também tem o valor 125 — um artefato de nomenclatura do decompilador, o valor numérico em si é lido diretamente do bytecode).
- Packs third-party limitam adicionalmente os emojis por sticker a **3** (`X/H4U`, `array-length > 3` gera `emoji count exceed limit, sticker name:`; found na 2.27.2.2, não registrado para a 2.26.41.6).

---

## 3. Sound stickers: `StickerMessage.audioMessage` e `audioStickerMessage` (134)

Dois mecanismos distintos, ambos found, não os confunda:

| Mecanismo | Campo | Evidência |
|-----------|-------|----------|
| Clipe embutido | `StickerMessage.audioMessage` (26, `oneof audio`) | presente em `C30611DTf`; corresponde exatamente ao `WAProto.proto` do `baron-baileys-v2` (`oneof audio { Message.AudioMessage audioMessage = 26; }`) |
| Wrapper independente | `Message.audioStickerMessage` (134, `FutureProofMessage`/`BD2`) | campo novo em `C30628DTw` para a 2.26.41.6, não presente no material inicial de `Messages/`; mesmo padrão de envelope genérico de `lottieStickerMessage` (seção 1), conteúdo aninhado unknown. 2.27.2.2: ainda campo 134 em `Message` (`C0260DAz`), mais o novo irmão `audioStickerPackMessage` (142, desde a 2.26.48.10) |

O pacote de suporte do cliente `com.whatsapp.stickers.sound` confirma um recurso de autoria de "sound sticker": `StickerOpusEncoder` (`nativeEncode(short[] pcm, String outPath)`, encode Opus nativo de um clipe gravado) e `SoundStickerAudioDownloader` (garante que o áudio anexado seja buscado antes da reprodução, roteando pelo pipeline de mídia comum). Isso é consistente com embutir uma nota de voz curta via campo 26 em vez de (ou junto com) o wrapper mais novo do campo 134.

### 3.1 Sound stickers em packs e packs third-party (2.27.2.2, found)

O recurso de som agora também alcança o caminho de packs; nada disso está no write-up da 2.26.41.6 (presença anterior unknown, portanto não é afirmado como novo na 2.27.2.2):

| Onde | Fato |
|------|------|
| `StickerPackMessage.Sticker` (`D9V`) | campo **8** `audio` (`D86`: `fileName` **1** string, `fileSha256` **2** bytes, `mimetype` **3** string, `waveform` **4** bytes). Presente desde a extração da 2.26.48.10, ausente na 2.26.47.6 e na extração da 2.26.41.6 |
| BD local `message_sticker_pack_stickers` | colunas extras `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform` (seção 5.2); a query de leitura seleciona `audio_file_name IS NOT NULL AS has_audio` |
| Extração do ZIP do pack | `X/FVy` (`StickerPackZipEntrySaver/saveSound`) grava entradas de som em `pack_sound*.tmp`; um único som é lido até 1.000.000 bytes (`0xf4240`), o orçamento de sons é `0xf6240` (1.008.192) bytes por arquivo de som esperado, o limite de entradas passa a ser 65 + número de arquivos de som esperados; strings de log `sounds over their budget` / `stickers over their budget` (seção 4.3) |
| Cursor third-party `/stickers/<id>` | coluna opcional `sticker_sound_file_name` (`X/H4U`); `AddThirdPartyStickerPackActivity` retorna `validation_error=sticker sound rejected` para um som rejeitado; log `ThirdPartyStickerManager/.../failed to keep third party sticker sounds` |
| Autoria | `StickerOpusEncoder` está em `com.whatsapp.stickers.sound.creation`; `EditedStickerSound`, `StickerInfoSound` também presentes |

De onde vem o conjunto de nomes de som esperados passado a `FVy` não está resolvido (inferred: o `audio.fileName` por sticker dos metadados do pack).

---

## 4. Formatos de arquivo de sticker

### 4.1 WebP simples e animado (found)

`mimetype = image/webp`; `isAnimated` sinaliza um WebP animado. A decodificação passa pelo libwebp sandboxed da `libstatic-webp.so` (ver [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) seção 15).

### 4.2 Stickers Lottie — container ZIP `.was` (found, `LottieStickerZipEntrySaver` / `C161836tL`; 2.27.2.2: strings de log em `X/Fli`, `X/Fm3`, `X/H2u`, os quatro nomes de entrada reencontrados em `X/H2u`)

Quando `isLottie` está definido, o arquivo de mídia do sticker não é um WebP: é um arquivo ZIP, salvo e lido via `LottieStickerZipEntrySaver`, que deve conter:

| Entrada | Papel |
|-------|------|
| `animation/animation.json` | o JSON de animação Lottie (bodymovin), primário |
| `animation/animation.json.trust_token` | token de confiança/assinatura complementar para o JSON |
| `animation/animation_secondary.json` + `.trust_token` | variante secundária de animação opcional |

Um extrator genérico em nível de pack (`C161826tK`; 2.27.2.2: `X/Fm2`, strings de extensão `webp`/`png`/`was` reencontradas ali; log tag `StickerPackZipEntrySaver`, nome da classe base `SafeZipEntrySaver`) também restringe as extensões de arquivo extraídas, via allow-list, a `png`, `webp` e `was` — ou seja, a extensão pública de arquivo `.was` ("WhatsApp Animated Sticker") é o marcador em disco/entrada de ZIP para esse container Lottie, verificado contra o MIME declarado (`application/was`) via um content sniffer antes da aceitação.

### 4.3 Limites de extração do ZIP do pack (found, construtor de `C161826tK`; 2.27.2.2: construtor de `X/Fm2`, valores inalterados)

| Limite | Valor |
|-------|-------|
| Máximo de entradas por ZIP de pack | **65** (hard-coded; 2.27.2.2: `0x41` em `X/Fm2`, `X/FVy` o aumenta pelo número de arquivos de som esperados, seção 3.1) |
| Máximo de bytes por entrada | token de dicionário (flag id **1900** = `0x76c`, KB) × 1024 (2.27.2.2: padrão compilado **1024** KB, found no mapa de defaults `X/07U`, ou seja ~1 MiB por entrada e ~65 MiB agregado por padrão; valor do servidor unknown) |
| Máximo de bytes totais por pack | mesmo token × 1024 × 65 |
| Path traversal | o caminho de destino de cada entrada é canonicalizado e deve resolver dentro do próprio diretório do pack ("Zip entry is attempting to save outside of current directory") antes que qualquer byte seja escrito — proteção zip-slip |
| Entrada rejeitada | excluída após falha na verificação de content-type, registrada como `StickerPackZipEntrySaver/file in zip is not valid` |

Isso corrobora e amplia a nota inicial de `Messages/stickerPackMessage` (que citava "ZIP extraction and file validation" e "validates sticker files reside within extracted ZIP boundaries" da 2.26.34.4 apenas como referência de log, sem os limites).

---

## 5. `Message.StickerPackMessage` (campo 86)

### 5.1 Campos (found, `C30610DTe`; 2.27.2.2: `DAX`) — campos externos 1-22 correspondem ao material inicial e ao `baron-baileys-v2`; o `Sticker` aninhado difere (abaixo)

| Campo | # | Tipo |
|-------|---|------|
| `stickerPackId` | 1 | string |
| `name` | 2 | string |
| `publisher` | 3 | string |
| `stickers` | 4 | `Sticker` repetido |
| `fileLength` / `fileSha256` / `fileEncSha256` / `mediaKey` / `directPath` / `mediaKeyTimestamp` | 5, 6, 7, 8, 9, 13 | referência de mídia do ZIP do pack (`MmsType` `sticker-pack`, HKDF info `WhatsApp Sticker Pack Keys`) |
| `caption` | 10 | string |
| `contextInfo` | 11 | `ContextInfo` |
| `packDescription` | 12 | string |
| `trayIconFileName` | 14 | string |
| `thumbnailDirectPath` / `thumbnailSha256` / `thumbnailEncSha256` / `thumbnailHeight` / `thumbnailWidth` | 15–19 | thumbnail do pack (`MmsType` `thumbnail-sticker-pack`) |
| `imageDataHash` | 20 | string |
| `stickerPackSize` | 21 | uint64 |
| `stickerPackOrigin` | 22 | enum `StickerPackOrigin` |

`Sticker` aninhado (write-up da 2.26.41.6): `fileName` (1), `isAnimated` (2), `emojis` (3, repetido), `accessibilityLabel` (4), `isLottie` (5), `mimetype` (6), `premium` (7).

Corrigido para a 2.27.2.2 (found, schema extraído `D9V`): `fileName` (**1**), `isAnimated` (**2**), `emojis` (**3**, string repetida), `accessibilityLabel` (**4**), `isLottie` (**5**), `mimetype` (**6**), **`audio` (8, `D86`)**; **nenhum campo 7 `premium`** é emitido (também ausente nas extrações da 2.26.41.6 e 2.26.49.6, portanto a linha anterior `premium` (7) veio do material inicial do research archive, não da extração; se o campo 7 é genuinamente não usado ou apenas não emitido pelo extrator é unknown). `audio` (`D86`): `fileName` **1**, `fileSha256` **2**, `mimetype` **3**, `waveform` **4** (seção 3.1). Os campos externos 1-22 de `StickerPackMessage` estão inalterados na 2.27.2.2.

`StickerPackOrigin`: `FIRST_PARTY` = 0, `THIRD_PARTY` = 1, `USER_CREATED` = 2 (os valores do enum não são emitidos pela extração da 2.27.2.2, que sintetiza apenas `UNSET`; os valores permanecem do write-up da 2.26.41.6 e as formas em string `first_party`/`third_party`/`user_created` são reencontradas em `X/FVy`).

### 5.2 Armazenamento local (found, `AbstractC149676Ty.java`, `C1888782f.java`, `C0R5.java`; 2.27.2.2: `X/0YA`, `X/0Y9`, leitor `X/DJL`)

| Tabela | Colunas |
|-------|---------|
| `message_sticker_pack` | `message_row_id`, `sticker_pack_id`, `pack_name`, `pack_description`, `publisher`, `tray_icon_file_name`, `image_data_hash`, `sticker_pack_size`, `sticker_pack_origin`; indexada em `pack_name` e `publisher` |
| `message_sticker_pack_stickers` | `_id`, `message_row_id`, `file_name`, `is_animated`, `emojis`, `accessibility_label`, `is_lottie`, `mimetype`; **alterado na 2.27.2.2:** mais `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform`; índice `sticker_pack_stickers_message_row_id_index` em `message_row_id` |

O leitor da 2.27.2.2 (`GET_MESSAGE_STICKER_PACK_STICKERS`) aplica `ORDER BY _id LIMIT ?` e registra `sticker-pack-stickers-truncated-on-read` quando o pack contém mais linhas que o limite; a origem do limite é uma leitura de config (não resolvida). As colunas de `message_sticker_pack` e seus dois índices (`pack_name`, `publisher`) estão inalterados. Isso substitui o apontamento do material inicial para a versão 2.26.34.4 (`StickerPackMessageMapper` / `message_sticker_pack`, citado apenas por log string) pela lista concreta de colunas da 2.26.41.6.

---

## 6. `stickerSyncRmrMessage` — confirmado ausente na 2.26.41.6 e na 2.27.2.2

O campo 47 (`StickerSyncRMRMessage`: `filehash` string repetida, `rmrSource` string, `requestTimestamp` int64) **não** aparece em `C30628DTw` (o container `Message`) na 2.26.41.6: nenhum número de campo 47 mapeia para ele, e nenhuma classe ou string contendo `StickerSyncRMR`/`stickerSyncRmr` existe em nenhum lugar da árvore decompilada. Isso corresponde e amplia a própria observação do material inicial de que o campo já estava ausente na 2.26.36.1 — ele permanece ausente cinco builds depois. Pelo contrato de evidência, isso é uma **ausência observada**, não uma remoção confirmada: se foi renomeado, movido para outro proto, ou removido completamente é unknown. Reverificado na 2.27.2.2: `Message` (`C0260DAz`) não tem campo 47 (os vizinhos de nível `Message` 46/48 são `reactionMessage`/`interactiveResponseMessage`), e `rg -i stickerSyncRmr` sobre a árvore smali consumer não retorna nada. Continua ausente.

Uma tabela indexada por `filehash` ainda existe, mas para um propósito não relacionado: `RecentStickerDBStorage` (`C6VB`, `C17460jr`, `C6V8`) rastreia stickers enviados/recebidos localmente por hash de arquivo para a bandeja de recentes — isso é escrituração local, não a mensagem de sync do wire, e não deve ser confundido com ela.

---

## 7. API de sticker pack third-party

Essa é uma superfície de integração pública, documentada por convenção (família de permissão `com.whatsapp.sticker.READ`); tudo a seguir é found no `AndroidManifest.xml` e nas classes que a sustentam. Reverificado na 2.27.2.2 (manifest e smali): permissão, ambos os componentes de add-pack, activity `SEND_STICKER`, provider de whitelist e o host `whatsapp://stickerpack` estão inalterados; ids das classes de suporte rotacionaram (resolvidos por subseção).

### 7.1 Superfície do manifest

| Componente | Declaração |
|-----------|-------------|
| Permissão | `com.whatsapp.sticker.READ` — `android:readPermission` obrigatório no próprio content provider de um app third-party antes que o WhatsApp o consulte |
| Activity de add-pack | `com.whatsapp.stickers.ui.thirdpartystickers.AddThirdPartyStickerPackActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.ENABLE_STICKER_PACK` + `category DEFAULT` |
| Alias legado de add-pack | `activity-alias` `com.whatsapp.stickers.thirdpartystickers.AddThirdPartyStickerPackActivity` → mesmo destino (mantido para apps construídos contra o nome de pacote pré-refatoração) |
| Activity de envio de sticker único | `com.whatsapp.stickers.command.send.SendStickerCommandActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.SEND_STICKER` + `category DEFAULT` + `data mimeType="image/webp"` |
| Provider de verificação de whitelist | `com.whatsapp.provider.sticker_whitelist_check` → `WhitelistPackQueryContentProvider`, `exported="true"` |
| Provider de submissão de pack (2.27.2.2) | `com.whatsapp.provider.sticker_pack_submission` → `com.whatsapp.stickers.submission.StickerPackSubmissionProvider`, `exported="true"`, sem permissão no manifest; condicionado a chamador confiável no código, ver seção 7.7 |
| Deep link | `whatsapp://stickerpack` (`<data android:host="stickerpack" android:scheme="whatsapp"/>`); a activity/roteamento de destino para esse host específico não foi isolado nesta passagem (unknown) |

### 7.2 Contrato do intent `ENABLE_STICKER_PACK` (found, `AddThirdPartyStickerPackActivity`)

Extras do pedido (`String`): `sticker_pack_id`, `sticker_pack_authority`, `sticker_pack_name`.

Validação antes de qualquer busca:
1. `getCallingActivity()` deve ser não nulo (o intent deve vir de `startActivityForResult`, não de um lançamento tipo broadcast puro).
2. `PackageManager.resolveContentProvider(sticker_pack_authority, …)` deve resolver para um provider.
3. O pacote do provider resolvido deve ser igual ao pacote da activity chamadora — **um app só pode se responsabilizar por authorities que ele mesmo possui**.

Extras de resultado no `Intent` retornado (um destes): `add_successful=true`, `already_added=true`, `validation_error=<string>`, ou `user_cancelled=true` (usuário dispensou o diálogo de adição; 2.27.2.2: a chave literal é a string `user_cancelled`, a grafia anterior `CancelReason.USER_CANCELLED` era um rótulo do decompilador). Novo texto de `validation_error` na 2.27.2.2: `sticker sound rejected` (seção 3.1). Os três passos de validação acima e as strings `cannot find the provider for authority: `, `does not own authority: `, `the calling activity package is null` são reencontrados em `AddThirdPartyStickerPackActivity` (2.27.2.2).

### 7.3 Contrato do content provider de conteúdo do pack (found, `StickerContentProviderFetcher`/`C179697lN`, `C175327dG`; 2.27.2.2: busca de metadata em `X/H2A`, busca de stickers em `X/H4U`)

O WhatsApp lê um pack third-party consultando o *próprio provider do app chamador* na authority informada, condicionado a `readPermission == "com.whatsapp.sticker.READ"` nesse provider:

| URI | Colunas retornadas |
|-----|-------------------|
| `content://<authority>/metadata/<identifier>` | `sticker_pack_identifier`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_icon`, `android_play_store_link`, `ios_app_download_link`, `image_data_version`, `whatsapp_will_not_cache_stickers`, `animated_sticker_pack` |
| `content://<authority>/stickers/<identifier>` | `sticker_file_name`, `sticker_emoji`, `sticker_accessibility_text`; 2.27.2.2: mais `sticker_sound_file_name` opcional (seção 3.1) |
| `content://<authority>/stickers_asset/<identifier>/<filename>` | stream aberta (ícone de bandeja ou arquivo de sticker individual) |

Validação encontrada no fetcher: `authority`/`identifier` rejeitam caracteres inválidos; `identifier` ≤ 128 caracteres; `sticker_pack_identifier` retornado deve corresponder ao identifier solicitado; nome de arquivo de `sticker_pack_icon` ≤ 128 caracteres; `android_play_store_link` deve conter `play.google.com`, `ios_app_download_link` deve conter `itunes.apple.com` ou `apps.apple.com`; `publisher`/`name` não vazios e ≤ 128 caracteres; id de `tray` não vazio; a contagem de stickers deve ficar dentro de `[flag 17124, flag 17327]` inclusive (limites de token de dicionário, valores numéricos não resolvidos; 2.27.2.2: `0x42e4`/`0x43af` lidos em `X/H4U`); cada asset de sticker buscado é limitado via `(Math.min(animated ? 500 : 100, 1024) + 1) * 1024` bytes = **103424** (estático, ~101 KB) ou **513024** (animado, ~501 KB); **corrigido na 2.27.2.2:** a cifra anterior "512512 (500,5 KB)" era um deslize aritmético, e o smali (`X/H4U`) compara o tamanho do arquivo armazenado com esse valor menos 1, portanto o maior arquivo aceito é 103423 / 513023 bytes; um arquivo grande demais registra `sticker exceeds size limit` e lança `Sticker file exceeds size limit`; streams ilegíveis são descartadas com o arquivo definido como nulo (leitura da 2.26.41.6, não reverificada). Um caminho correspondente `app may have been deleted` / `third_party_sticker_app_deleted` trata o desaparecimento do pacote do provider em meio à busca (reencontrado na 2.27.2.2, também `third_party_sticker_read_permission_missing` e `third_party_sticker_pack_restricted`). Também found na 2.27.2.2 (`X/H2A`, `X/H4U`; não registrado para a 2.26.41.6): o ícone de bandeja deve ser interpretável como imagem com altura e largura verificadas (dimensões não resolvidas), limite de tamanho **50 KB**, e um ícone de bandeja não PNG é registrado como `third_party_sticker_tray_icon_non_png`; no máximo 3 emojis por sticker (seção 2.3).

Uma flag booleana separada (**13081**) controla se um pack já whitelisted ainda é buscado novamente no content provider ou servido a partir do cache, e a flag **22198** alterna entre um fluxo mais antigo de adição guiado por diálogo síncrono e o roteamento direto para a tela de preview do sticker pack; a flag **13711** seleciona entre duas variantes internas de instalação (`C175327dG.A00` vs `A01`) ao instalar via o caminho de atalho do content provider (seção 7.6) em vez da activity (leituras da 2.26.41.6). **Alterado na 2.27.2.2:** nenhuma leitura literal de `0x3319` (13081), `0x56b6` (22198) ou `0x358f` (13711) permanece em `AddThirdPartyStickerPackActivity`, `StickerCommandProvider` ou qualquer classe de sticker (os três ids ocorrem apenas no mapa de defaults `X/07U` e nas tabelas de ids `X/08l`/`X/0E0`; `0x358f` também aparece em switches de eventos QPL não relacionados `X/8Sy`, `X/8UA`). Se os comportamentos foram removidos ou movidos para outro gate é unknown. (O apontamento anterior para a "seção 7.5" do caminho de atalho estava errado; é a 7.6.)

### 7.4 Contrato do intent `SEND_STICKER` (found, `SendStickerCommandActivity`; 2.27.2.2: as verificações saíram da activity para `X/HYd`/`X/FVC`)

Dados: uma URI `content://`, do próprio provider do app chamador, cuja authority deve resolver para o mesmo pacote chamador. O arquivo referenciado deve decodificar como exatamente **512×512** WebP e ser ≤ **500000 bytes**; o cliente o re-timbra pelo pipeline normal de sticker (hash, armazenamento, anexo) e anexa estes extras de `Intent` como metadados de pack `Sticker`, se presentes: `sticker_accessibility_text`, `sticker_pack_id`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_ios_store_link`, `sticker_pack_play_store_link` (os dois links de loja são validados com as mesmas verificações de domínio da seção 7.3). Reverificação da 2.27.2.2: `0x200` (512), `0x7a120` (500000) e o texto `the sticker is not a 512px WebP` estão presentes em `X/HYd`; as strings da própria activity se reduzem a `no sticker uri`, `send_started`, `user_cancelled`.

**Adicionado na 2.27.2.2 (found, não registrado para a 2.26.41.6):** antes de a URI ser examinada, `X/HYd` chama uma verificação de confiança do chamador (`X/MKm.A03(callingPackage)`); um pacote não confiável é rejeitado com `the calling package is not trusted`. "Confiável" significa que o par (nome do pacote, digest do certificado de assinatura) está em um objeto allowlist (`X/MKQ`); o conteúdo da allowlist não foi lido, portanto quais remetentes third-party passam é unknown. Um segundo gate rejeita com `sending from Sticker Store is disabled` quando um objeto de config (`X/GKh`) está desligado. As demais verificações são as da 2.26.41.6, reencontradas como strings: `the sticker uri is not a content uri`, `the sticker uri has no authority`, `cannot find the provider for the sticker uri`, `the calling activity does not own the sticker uri authority`, `the sticker file could not be hashed`, `the sticker could not be stored`. Se o gate de confiança é novo na 2.27.2.2 ou apenas recém-notado é unknown.

### 7.5 Provider de verificação de whitelist (found, `WhitelistPackQueryContentProvider`; 2.27.2.2: inalterado, strings `the calling package `, ` does not own the queried authority: `, `result`, sufixo MIME `.is_whitelisted` reencontrados, sustentado por `ThirdPartyWhitelistedPacksStore`)

`content://com.whatsapp.provider.sticker_whitelist_check/<match>?authority=<pkg-authority>&identifier=<pack-id>` — cursor de linha única, coluna única (`result`, `0`/`1`) respondendo "este pack já foi adicionado". A validação do chamador espelha a seção 7.2: o pacote chamador deve ser igual ao pacote que possui a `authority` consultada. Tipo MIME retornado por `getType()`: `vnd.android.cursor.item/vnd.com.whatsapp.provider.sticker_whitelist_check.is_whitelisted`.

### 7.6 Provider interno de comando de sticker (found, `StickerCommandProvider`, `com.whatsapp.provider.sticker_command`, `exported="true"`; apenas consumer: o manifest Business da 2.27.2.2 não tem entrada `sticker_command`)

Não é parte do contrato third-party acima — este é o próprio provider do WhatsApp, consultado pelas próprias superfícies de UI/assistente do WhatsApp, com despacho por último segmento de caminho da URI:

| Caminho | Comportamento |
|------|-----------|
| `installPack?authority=&identifier=` | instala um pack pelo mesmo caminho de busca/validação `C175327dG` da seção 7.3, contornando a UI da activity |
| `removePack?authority=&identifier=` | desinstala um pack previamente adicionado |
| `generate?prompt=` | 2.26.41.6: geração de sticker por AI (seção 8); o tamanho do prompt deve ser 3–200 caracteres após o trim. **2.27.2.2: ausente** |
| `availability` | 2.26.41.6: retorna `{available, consent_required}`. **2.27.2.2: ausente** |
| `image/<token>` (via `openFile`) | 2.26.41.6: transmite de volta um sticker gerado por token opaco. **2.27.2.2: ausente** (a classe não tem `openFile` nem strings `generate`/`availability`/`consent_required`) |

**Alterado na 2.27.2.2 (found):** o `query` do provider despacha apenas pelos últimos segmentos de caminho `installPack` e `removePack`; qualquer outro recebe `Unknown URI path`. Ambos recebem os parâmetros de query `authority` e `identifier` (`Missing authority` / `Missing identifier` caso contrário) e retornam uma coluna `result`; falhas de instalação registram `app restricted`, `validation failed`, `fetch failed`, `invalid pack`. Antes do despacho o provider impõe a verificação de chamador confiável (allowlist `X/MKm` de pacote mais digest do certificado de assinatura, ver seção 7.4); um chamador não confiável recebe uma `SecurityException` de `X/Ql3.A00`. `AiStickerCommands` e as classes de elegibilidade/consentimento no estilo `C174467bs` não são encontradas sob seus nomes ou strings antigos em lugar nenhum da árvore da 2.27.2.2.

### 7.7 Provider de submissão de pack (found na 2.27.2.2, `StickerPackSubmissionProvider`)

Não está no write-up da 2.26.41.6; presença anterior unknown. `com.whatsapp.provider.sticker_pack_submission`, `exported="true"`, sem permissão no manifest (presente nos manifests consumer e Business). Somente leitura (`Read-only surface` em tentativas de escrita, `Unknown URI path` em caminhos desconhecidos):

| Caminho | Comportamento |
|------|-----------|
| `query` do caminho `packs` | `MatrixCursor` com colunas `token`, `name`, `sticker_count`, uma linha por pack mantido localmente; a lista fica vazia a menos que o gate abaixo esteja aberto |
| `openFile` (modo `r`) de um token de pack com folha `tray` ou `pack` | ícone de bandeja gravado como PNG (`StickerPackSubmissionWriter/writeTray`), ou o ZIP do pack (`Could not write the pack`); um token desconhecido gera `Unknown token` |

Gates: a mesma verificação de chamador confiável de 7.6 (`X/MKm` e depois `X/Ql3.A00`), mais a AB prop **41021** (`0xa03d`, padrão compilado **false**, found no mapa de defaults `X/07U`) e uma segunda verificação em runtime (`X/0qq.A07()`, significado não resolvido). Portanto, por padrão o provider responde com uma lista de packs vazia. O propósito é inferred pelo nome (entregar packs locais a uma superfície de submissão confiável); nenhum consumidor foi localizado.

---

## 8. Stickers gerados por AI (found, `AiStickerCommands`, `StickerCommandProvider` na 2.26.41.6; caminho GraphQL na 2.27.2.2)

`isAiSticker` (campo 20) marca um `StickerMessage` como gerado por AI; a string de tipo é `genai_sticker` (seção 2.2; reencontrada como literal na 2.27.2.2). Na 2.26.41.6, a geração era disparada localmente pela UI através do caminho do provider `generate` (7.6): os critérios de elegibilidade (`C174467bs.A00`) e consentimento (`A02`) eram verificados antes de qualquer chamada de geração; os resultados voltavam como uma lista de `token`s opacos resolvidos posteriormente via `image/<token>`. O backend (no dispositivo vs. servidor) era unknown a partir desse caminho de código.

**Alterado na 2.27.2.2 (found):** esse caminho de provider não existe mais (seção 7.6). O fluxo de sticker por AI é um caminho GraphQL que responde à pergunta do backend até onde o cliente alcança: o pedido de geração é uma chamada ao servidor (`found`; qual modelo roda no servidor é unknown).

| Item | Valor |
|------|-------|
| Gate | AB prop **41928** (`0xa3c8`), padrão compilado **false** em `X/07U` (consumer) e `X/07H` do Business; gate de entrada `X/6cN`; também lida por `StickerFileCreator`, `X/H1t` (`sendComposedSticker`) e pelo armazenamento de arte de sticker AI, portanto é a flag guarda-chuva, não apenas o botão de entrada |
| Consentimento do usuário | a interação Meta AI Bot-TOS `INVOKE_TOS` deve ser aceita |
| Elegibilidade | query GraphQL `AiStickersEntryEligibilityQuery`, doc_id `30042812505336437` (client id `whatsapp-android-www`); a resposta booleana em cache faz parte do gate |
| Criar | mutation `AiStickerImagineCreateMutation`, doc_id `29246551025006770` (nova na 2.27.2.2 segundo `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); as variáveis incluem `prompt`, `sticker_mode`, `sticker_style`, `intents_surface = "WHATSAPP_AI_STICKERS"` |
| Editar | mutation `AiStickerImagineEditMutation`, doc_id `28485789394428525` (nova na 2.27.2.2) |

Nível de evidência: os nomes das operações e a string de surface são found em smali, os três doc_ids são found na tabela de persisted queries distribuída (`assets/whatsapp-android-www_client_persist_ids.json`), nunca tested em um servidor; os formatos de resposta além dos nomes dos tipos de resultado (`XFBGenAIImagineResultSuccess`, `...GenericError`, `GenAIImagineResultRateLimitForNewAppError`) são unknown. Fonte: research archive `Etc/dev-beta-features-2.27.2.2/deep/g39.md`.

---

## 9. Busca de stickers (found, `StickerSearchManager`, `EmojiGroupMapper`, pacote de sugestão contextual)

Totalmente local, não é uma consulta ao servidor. `StickerSearchManager.A00` recebe uma consulta em texto livre, a resolve para um conjunto de caracteres de emoji via `EmojiGroupMapper`, os junta em uma string separada por espaços, e compara essa string com o campo `emojis` **armazenado localmente** de cada `StickerMessage`/pack `Sticker` (seção 2.3) mais candidatos recém-usados/destacados, dividindo os resultados em buckets de "correspondência exata de emoji" vs. "outros" e truncando para um limite de resultados de token de dicionário (flag **22573**; 2.27.2.2: `0x582d` ainda lido em `StickerSearchManager$performSearch$2` e `X/5AQ`). Uma flag `includeAvatarResults` separadamente controla se stickers de avatar participam, condicionada a sua própria verificação de elegibilidade. Isso confirma — e eleva de "pode conter… unknown" para found — que o campo string `emojis` do proto é a chave do índice de busca do lado do cliente, não apenas uma tag de exibição.

---

## 10. Criptografia de mídia (link, não repetido)

Toda referência de mídia que carrega sticker (`stickerMessage`, `stickerPackMessage`, seus thumbnails) passa pelo pipeline de mídia idêntico documentado em [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md): chave de mídia aleatória de 32 bytes, HKDF-80 (`WhatsApp Image Keys` para `sticker`, `WhatsApp Sticker Pack Keys` para `sticker-pack`, `WhatsApp Sticker Pack Thumbnail Keys` para o thumbnail do pack, o tratamento estilo `WhatsApp Image Thumbnail Keys` não é usado aqui — thumbnails de sticker e de pack têm suas próprias strings de info dedicadas), AES-CBC + HMAC-SHA256 truncado em 10 bytes, `fileSha256`/`fileEncSha256`, hosts emitidos por `media_conn`, e o formato de URL de upload `/mms/<type>/<hash>`. Nada específico de sticker muda isso; ver seções 2–9 daquele relatório para as tabelas completas de derivação, retry e código de erro.

---

## 11. Feature flags (ids como lidos nos pontos de chamada; nomes não resolvidos; reverificadas contra o smali da 2.27.2.2, deltas inline)

| Flag | Onde | Controla |
|------|-------|----------|
| **1900** | construtor de `C161826tK` (2.27.2.2: `X/Fm2`, também `X/Fm3`, `X/GnP`, `X/HaM`) | orçamento de tamanho de extração do ZIP do pack por entrada e agregado (KB); padrão compilado da 2.27.2.2: 1024 |
| **13081** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | re-busca vs. cache para um pack third-party já whitelisted; **2.27.2.2: nenhum ponto de chamada encontrado**, id apenas em `X/07U`/`X/08l`/`X/0E0` |
| **13711** | `StickerCommandProvider`, `AddThirdPartyStickerPackActivity` (2.26.41.6) | seleciona a variante do caminho de instalação (`C175327dG.A00` vs `A01`); **2.27.2.2: nenhum ponto de chamada de sticker encontrado** |
| **17124** / **17327** | `StickerContentProviderFetcher` (2.27.2.2: `X/H4U`, 17327 também `X/HIL`) | contagem mín. / máx. de stickers aceita de um pack third-party |
| **22198** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | fluxo de adição assíncrono guiado por diálogo vs. roteamento direto para tela de preview; **2.27.2.2: nenhum ponto de chamada encontrado** |
| **22573** | `StickerSearchManager` (2.27.2.2: reencontrado) | limite de resultado da busca local |
| **41928** | `X/6cN` e outros (2.27.2.2) | gate guarda-chuva de sticker por AI, padrão false (seção 8); um id real de AB prop sem nome no catálogo |
| **41021** | `StickerPackSubmissionProvider` (2.27.2.2) | gate da listagem `packs`, padrão false (seção 7.7) |

---

## 12. Baileys (`baron-baileys-v2`, código lido, nada testado)

| Aspecto | Baileys | Android 2.26.41.6 |
|--------|---------|-------------------|
| Campos de `Message.StickerMessage` | mesmo conjunto de campos incluindo `audioMessage` (26, `oneof audio`) — o código-fonte do proto corresponde campo a campo ao layout decompilado da 2.26.41.6 | mesmo (seção 2.1) |
| Campos de `Message.StickerPackMessage` | mesmo conjunto de campos (1–22) | mesmo (seção 5.1) |
| Enviando um sticker | `prepareWAMessageMedia({ sticker })` constrói `stickerMessage` pelo caminho genérico de preparação de mídia (`MmsType` `sticker`, Image HKDF info); a opção `stickerAudio` anexa um `audioMessage` preparado em `m.stickerMessage.audioMessage` | mesmo pipeline de mídia conforme [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) seção 17 |
| Enviando um pack | a entrada `stickerPackMessage`/`stickerPack` é passada por `StickerPackMessage.fromObject` sem validação extra | o cliente também valida via o extrator de ZIP e as restrições de BD (seções 5, 6) antes de aceitar um pack que ele mesmo constrói |
| Decodificação | `decode-wa-message.js` mapeia `isAvatar`→`avatar_sticker`, `isAiSticker`/`isGenAI`→`genai_sticker`; `messages-send.js` mapeia `isLottie`→`1p_sticker` antes de `isAvatar`/`sticker` simples ao derivar a string de tipo de saída | mesmas três strings de tipo de mensagem encontradas no despacho de analytics do Android (`avatar_sticker`, `genai_sticker`, mais `1p_sticker`/`user_created_sticker`); ordem de precedência exata do Android não confirmada (seção 2.2) |
| Intents/providers de pack third-party | não implementado — o Baileys não tem superfície de `Intent`/`ContentProvider` do Android | superfície completa, seção 7 (2.27.2.2: mais `sticker_pack_submission`, seção 7.7) |
| Wrappers `lottieStickerMessage` / `audioStickerMessage` / `audioStickerPackMessage` | presentes apenas como um campo `FutureProofMessage` puro no proto (142 não relido no código-fonte do Baileys para a 2.27.2.2); nenhum caminho de encoder/decoder dedicado encontrado | mesmo envelope puro, também sem tratamento específico de campo encontrado (seção 3) |

---

## 13. Casos de erro

| Sintoma | Causa | Correção |
|---------|-------|-----|
| `ENABLE_STICKER_PACK` retorna `validation_error` "cannot find the provider for authority" | a string `authority` do app third-party não resolve para nenhum provider instalado | o app que publica o sticker pack deve declarar e exportar seu provider sob exatamente essa authority |
| `ENABLE_STICKER_PACK` retorna "does not own authority" | o pacote chamador difere do pacote do provider resolvido | um app só pode se responsabilizar por authorities dentro do próprio pacote |
| Adição de pack falha silenciosamente com "sticker count should be between X and Y" | a consulta `stickers` do pack retornou uma contagem de linhas fora de `[flag 17124, flag 17327]` | mantenha o cursor `/stickers/<id>` third-party dentro dos limites configurados pelo servidor |
| `SafeZipEntrySaver: File being unzipped is too big` / "Too many files to unzip" | o ZIP do pack excede o orçamento de bytes por entrada/agregado ou o limite de 65 entradas | reduza o pack ou divida os stickers entre vários packs |
| `tray image name invalid` / erro de tamanho de nome | `sticker_pack_icon` third-party contém caracteres inválidos ou excede 128 caracteres | sanitize e reduza o nome do arquivo da bandeja |
| `StickerPackZipEntrySaver/file in zip is not valid` | o tipo de conteúdo detectado de uma entrada extraída não corresponde à sua extensão/MIME declarada | envie entradas cujos bytes correspondam de fato a `png`/`webp`/`was` |
| `the sticker is not a 512px WebP` (`SEND_STICKER`) | a imagem do intent de sticker único não é exatamente 512×512 | redimensione antes de enviar o intent |
| `the calling package is not trusted` (`SEND_STICKER`, 2.27.2.2) | o par pacote chamador/certificado de assinatura não está na allowlist de chamadores confiáveis do cliente | nada do lado do chamador; conteúdo da allowlist unknown |
| `sticker sound rejected` (`ENABLE_STICKER_PACK`, 2.27.2.2) | uma entrada `sticker_sound_file_name` de um pack falhou nas verificações de som | remova ou corrija a entrada de som (limites na seção 3.1; validação exata do som não percorrida) |
| `emoji count exceed limit, sticker name:` (2.27.2.2) | mais de 3 entradas `sticker_emoji` em um sticker | no máximo 3 emojis por sticker |

---

## 14. Distinções importantes

| Não confundir | Fato |
|----------------|------|
| `StickerMessage.audioMessage` (campo 26) vs. `Message.audioStickerMessage` (campo 134) | o primeiro é um `AudioMessage` embutido confirmado dentro de um envio de sticker; o segundo é um campo wrapper de nível superior separado, ainda opaco, novo nesta build |
| `isLottie` (flag por sticker) vs. `Message.lottieStickerMessage` (campo 74 wrapper) | a flag está ligada a um formato de arquivo concreto found (ZIP `.was` com `animation/animation.json`); o payload aninhado do campo wrapper ainda não foi resolvido — não há evidência de que sejam o mesmo mecanismo |
| `stickerSyncRmrMessage` (mensagem de wire, ausente) vs. `RecentStickerDBStorage` (tabela local indexada por `filehash`) | o primeiro não existe mais no wire nesta build; o segundo é escrituração local não relacionada que coincidentemente também indexa por hash de arquivo |
| Contrato de pack third-party (seções 7.2–7.5, provider do app externo) vs. `StickerCommandProvider` (seção 7.6, próprio provider do WhatsApp) | ambos podem "instalar um pack por authority+identifier", mas o primeiro é o WhatsApp *lendo o provider de outro app*, o segundo é o atalho interno do WhatsApp em torno de sua própria UI de activity |
| Geração de sticker por AI (`isAiSticker`, fluxo GenAI) vs. apps third-party de AI/sticker | o primeiro é o próprio recurso in-app do WhatsApp (2.26.41.6: atrás do `StickerCommandProvider`; 2.27.2.2: atrás das operações GraphQL `AiStickerImagine*`); não tem relação com o contrato de content provider third-party |

---

## 15. Fluxo: adicionando um sticker pack third-party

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

## 16. Pontos não resolvidos

| Item | Status |
|------|--------|
| Payload aninhado de `lottieStickerMessage` (74), `audioStickerMessage` (134) e `audioStickerPackMessage` (142) | os campos existem, wrapper genérico `FutureProofMessage`, conteúdo não resolvido (2.27.2.2) |
| Precedência exata do Android para as strings de tipo `sticker` vs. `1p_sticker` vs. `user_created_sticker` | apenas o mapeamento em bytecode de analytics foi encontrado, não a função seletora |
| Campo `premium` (24) em `StickerMessage`/`Sticker` | nenhum consumidor localizado |
| Valores numéricos atrás das flags de token de dicionário 17124, 17327, 22573 | ids de token encontrados, valores em uso não resolvidos estaticamente; 1900 tem padrão compilado 1024 (2.27.2.2), valor do servidor unknown |
| Activity de destino do deep link `whatsapp://stickerpack` | host declarado no intent-filter de deep link genérico do manifest; qual tela interna o consome não foi isolado |
| Backend de geração de sticker por AI | 2.27.2.2: operações GraphQL no servidor (seção 8); modelo, formato de resposta e regras de elegibilidade unknown |
| Allowlist de chamadores confiáveis por trás de `SEND_STICKER`, `sticker_command`, `sticker_pack_submission` (2.27.2.2) | a allowlist (pacote, digest do certificado) `X/MKQ` não foi lida; quais chamadores passam é unknown |
| Consumidores e significado da AB prop 41021 / de `X/0qq.A07()`; quem chama `sticker_pack_submission` | não localizados |
| Se `premium` (7) no `Sticker` aninhado e `premium` (24) em `StickerMessage` carregam algum comportamento de wire | campo 24 presente no schema da 2.27.2.2 (busca de consumidor não repetida); campo 7 não emitido pela extração |
| Se o servidor impõe seus próprios limites de tamanho/contagem de pack além dos do cliente | lado do servidor, unknown |
| O destino de `stickerSyncRmrMessage` (renomeado, movido, ou removido) | confirmado ausente do proto de wire da 2.26.36.1 até a 2.26.41.6 e novamente na 2.27.2.2; remoção não confirmada |
| Tráfego | nada capturado; nenhum teste dinâmico |
