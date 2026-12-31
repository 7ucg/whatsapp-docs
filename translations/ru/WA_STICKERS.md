<!-- src-sha1: 75550bd8a1f771ac44f6313b1849987b0207ab42 -->
# WhatsApp Стикеры — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-11-01
**Область:** прото `Message.StickerMessage` (метаданные изображения/Lottie, флаги аватара/AI/премиум, `emojis`, `accessibilityLabel`), встроенные звуковые стикеры (`StickerMessage.audioMessage`), универсальные обёртки `lottieStickerMessage` / `audioStickerMessage`, `stickerPackMessage` (обмен паками стикеров), локальное хранение пака стикеров и формат ZIP `.was`/Lottie, `stickerSyncRmrMessage` (подтверждённо отсутствует), контракт интентов и content-provider сторонних паков стикеров, провайдер `sticker_pack_submission`, AI-генерация стикеров (путь через провайдер и путь через GraphQL), локальный поиск стикеров, флаги функций; криптография медиа не повторяется (см. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md))

---

## 1. Обзор

«Стикер» на Android — это одновременно один из нескольких типов проводных сообщений и большая первая подсистема приложения (магазин, локальные недавние, поиск, AI-генерация), а также публичная поверхность интеграции со сторонними приложениями (интенты + content-провайдеры). Все байты медиа (изображение стикера, ZIP пака, миниатюры) проходят через тот же зашифрованный медиапайплайн, что и любое другое вложение — см. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md), раздел 3, строки `MmsType` (`sticker`, `sticker-pack`, `thumbnail-sticker-pack`, `newsletter-sticker`, `newsletter-sticker-pack`).

| Сущность | Поле `Message` | Тип wire | Роль |
|--------|------------------|-----------|------|
| Одиночный стикер | `stickerMessage` | **26**, `StickerMessage` (`C30611DTf`; 2.27.2.2: `C0249DAn`) | один стикер-изображение/анимация, отправленный в чате |
| Звуковой стикер (встроенный) | `StickerMessage.audioMessage` | **26** внутри `StickerMessage`, `oneof audio` → `AudioMessage` | короткая голосовая запись, прикреплённая к отправке стикера |
| Lottie-обёртка | `lottieStickerMessage` | **74**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | универсальный конверт, название подразумевает Lottie-специфичную нагрузку; вложенное содержимое не разрешено |
| Обёртка audio-стикера | `audioStickerMessage` | **134**, `FutureProofMessage` (`BD2`; 2.27.2.2: `C0243DAf`) | тот же паттерн универсального конверта, новое в 2.26.41.6; всё ещё присутствует, всё ещё обычный `FutureProofMessage{ message }` в 2.27.2.2; вложенное содержимое не разрешено |
| Обёртка audio-пака стикеров | `audioStickerPackMessage` | **142**, `FutureProofMessage` (`C0243DAf`) | (2.27.2.2) родственная обёртка, впервые замечена в извлечении 2.26.48.10 (отсутствует в 2.26.47.6), в 2.27.2.2 без изменений; вложенное содержимое не разрешено, смысл выведен из названия (inferred) |
| Пак стикеров | `stickerPackMessage` | **86**, `StickerPackMessage` (`C30610DTe`; 2.27.2.2: `DAX`) | делится/устанавливает пак (ZIP со стикерами) |
| Запрос синхронизации стикеров | `stickerSyncRmrMessage` | **47** (старые сборки) | **отсутствует** в прото `Message` в 2.26.41.6 и по-прежнему отсутствует в 2.27.2.2 (см. раздел 6) |
| Реакция-стикер статуса | `statusStickerInteractionMessage` | **110**, `StatusStickerInteractionMessage` (`C30560DRg`; 2.27.2.2: `D76`: `key` 1, `stickerKey` 2, `type` 3) | стикер-реакция на пост статуса; вне области этого отчёта, кроме этого упоминания |
| Добавление пака сторонним приложением | Android `Intent` | `com.whatsapp.intent.action.ENABLE_STICKER_PACK` | внешнее приложение просит WhatsApp импортировать пак, который оно хостит |
| Отправка сторонним приложением | Android `Intent` | `com.whatsapp.intent.action.SEND_STICKER` | внешнее приложение передаёт одиночный WebP-стикер в пикер WhatsApp |
| Контракт содержимого пака | `ContentProvider` (собственный, стороннего приложения) | `content://<authority>/metadata`, `/stickers`, `/stickers_asset` | как WhatsApp читает пак стороннего приложения |
| AI-генерация стикеров | `ContentProvider` (собственный, WhatsApp) | `content://com.whatsapp.provider.sticker_command/generate` (2.26.41.6) | встроенное создание GenAI-стикеров в приложении, используется через вызовы content-provider, а не через сообщение чата. **Изменено в 2.27.2.2:** путь `generate` в провайдере удалён; генерация идёт через путь GraphQL (раздел 8) |
| Провайдер отправки паков | `ContentProvider` (собственный, WhatsApp) | `content://com.whatsapp.provider.sticker_pack_submission` (`exported="true"`) | (2.27.2.2) экспорт локально хранимых паков в режиме только чтения доверенному вызывающему, см. раздел 7.7 |

Уровни достоверности следуют `IMPORTANT.md`: **found** = прочитано непосредственно в декомпилированном коде/строках/манифесте, **inferred** = выведено из структуры кода, **unknown** = не разрешено. Все доказательства здесь статические (декомпилированный APK + манифест); ничего не было захвачено на проводе.

**Повторная проверка 2.27.2.2 (статически, потребительское дерево apktool плюс извлечённая схема; Business проверен выборочно только по манифесту):** wire-прото `StickerMessage` и `StickerPackMessage` (внешний) без изменений; новое или исправленное: вложенный `Sticker` пака содержит `audio` (8) и не имеет эмитируемого `premium` (7), БД паков получила аудио-столбцы, звуковые стикеры доходят до паков и сторонних паков (раздел 3.1), `sticker_command` потерял пути `generate`/`availability`/`image`, а AI-поток теперь идёт через GraphQL (разделы 7.6, 8), новый провайдер `sticker_pack_submission` (7.7), шлюзы доверенного вызывающего (7.4, 7.6), у флагов 13081/22198/13711 не осталось точек вызова (7.3, 11), арифметика лимита ресурсов исправлена (7.3). Версия/Дата в заголовке намеренно оставлены 2.26.41.6: разделы 9, 10, 12, 13 не перепроверялись целиком. Id классов без метки версии — это id 2.26.41.6, которые ротировались.

---

## 2. `Message.StickerMessage` (поле 26)

### 2.1 Поля (found, `C30611DTf`; 2.27.2.2: `C0249DAn`, набор полей идентичен)

| Поле | № | Тип | Использование |
|-------|---|------|-----|
| `url` | 1 | string | устаревший полный URL |
| `fileSha256` | 2 | bytes | хеш открытого текста |
| `fileEncSha256` | 3 | bytes | хеш шифротекста+MAC, также хеш пути загрузки |
| `mediaKey` | 4 | bytes | 32-байтовый ключ, HKDF info `WhatsApp Image Keys` (медиапайплайн, здесь не повторяется) |
| `mimetype` | 5 | string | `image/webp` для обычных стикеров |
| `height` / `width` | 6 / 7 | uint32 | пиксельные размеры |
| `directPath` | 8 | string | путь скачивания |
| `fileLength` | 9 | uint64 | длина шифротекста |
| `mediaKeyTimestamp` | 10 | int64 | секунды |
| `firstFrameLength` / `firstFrameSidecar` | 11 / 12 | uint32 / bytes | sidecar для первого кадра анимации (см. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md), раздел 7) |
| `isAnimated` | 13 | bool | анимированный WebP |
| `pngThumbnail` | 16 | bytes | встроенная миниатюра |
| `contextInfo` | 17 | `ContextInfo` | метаданные цитаты/ответа/рекламы |
| `stickerSentTs` | 18 | int64 | временная метка отправки |
| `isAvatar` | 19 | bool | стикер-аватар |
| `isAiSticker` | 20 | bool | AI-сгенерированный стикер |
| `isLottie` | 21 | bool | нагрузка стикера — Lottie-анимация, а не обычный WebP (см. раздел 4) |
| `accessibilityLabel` | 22 | string | текст для экранного диктора |
| `premium` | 24 | int32 | не разрешено (потребитель не найден в 2.26.41.6; присутствует без изменений в схеме 2.27.2.2, поиск потребителя не повторялся) |
| `emojis` | 25 | string | **найденное использование**: локальный тег поиска, см. раздел 9 |
| `audioMessage` | 26 | `AudioMessage` (`oneof audio`) | встроенный звуковой клип стикера, см. раздел 3 |

Повторно проверено в 2.27.2.2: все 22 поля, номера и типы без изменений (извлечённая схема `Tools/proto-extractor/research/2.27.2.2`, `StickerMessage` не входит в 37 изменённых классов диффа 2.26.49.6 → 2.27.2.2; `audio` по-прежнему `oneof` под номером 26, теперь `DAO`). Пропуски номеров полей 14, 15, 23: нет заданного поля; прежнее использование неизвестно. Это исправляет исходную заметку `Messages/stickerMessage`, которая указывает `emojis` (25) как последнее поле и вовсе не содержит поле 26 (`audioMessage`) — подтверждённо присутствует в `C30611DTf` в 2.26.41.6 (`AUDIO_MESSAGE_FIELD_NUMBER = 26`; 2.27.2.2: та же раскладка) и совпадает с блоком `oneof audio` в текущем прото `baron-baileys-v2`.

### 2.2 Классификация по строке типа сообщения (found)

Наблюдаемые строки типа, привязанные к отправке `StickerMessage`/`StickerPackMessage`, собраны из диспетчера аналитики (`C21880sC`; 2.27.2.2: все шесть строк заново найдены как литералы в `X/0zJ`, `X/BHh`, `X/Cn1`, `X/DQB`, id классов не сопоставлены один к одному) и хелпера типа стикера: `sticker`, `avatar_sticker`, `genai_sticker`, `1p_sticker`, `user_created_sticker`, `sticker_pack`. `avatar_sticker` и `genai_sticker` берутся из `isAvatar`/`isAiSticker`; `1p_sticker` и `user_created_sticker` соответствуют перечислению `StickerPackOrigin` (раздел 5), но точная функция принятия решения, которая выбирает между `sticker`, `1p_sticker` и `user_created_sticker`, в этом проходе не выделена (приоритет неизвестен). Baileys (`messages-send.js`) проверяет `isLottie` перед `isAvatar` при выводе этой строки на стороне клиента; делает ли Android то же самое, не подтверждено.

### 2.3 `emojis` и `accessibilityLabel` (found, расширено по сравнению с исходным материалом)

- `emojis` (25): используется `EmojiGroupMapper`/`StickerSearchManager` как строка тега локального поиска — подтверждает её назначение сверх имени поля (раздел 9). Не запрашивается с сервера.
- `accessibilityLabel` на *отправленном стикере* и `sticker_accessibility_text` на *стикере стороннего пака* (`StickerContentProviderFetcher`, раздел 8) оба ограничены **125** символами для статического стикера и **250** для анимированного (`ThirdPartyStickerFetcher`, литералы 125/250; 2.27.2.2: по-прежнему `0x7d`/`0xfa` в `X/H4U`; JADX неверно отображает ветку 125 как несвязанное поле `C30628DTw.SPLIT_PAYMENT_MESSAGE_FIELD_NUMBER`, потому что это поле также случайно содержит значение 125 — артефакт именования декомпилятора, само числовое значение считывается непосредственно из байт-кода).
- Сторонние паки дополнительно ограничивают количество эмодзи на стикер до **3** (`X/H4U`, `array-length > 3` даёт `emoji count exceed limit, sticker name:`; found в 2.27.2.2, для 2.26.41.6 не зафиксировано).

---

## 3. Звуковые стикеры: `StickerMessage.audioMessage` и `audioStickerMessage` (134)

Два различных, найденных механизма, не путать их:

| Механизм | Поле | Доказательство |
|-----------|-------|----------|
| Встроенный клип | `StickerMessage.audioMessage` (26, `oneof audio`) | присутствует в `C30611DTf`; точно совпадает с `WAProto.proto` из `baron-baileys-v2` (`oneof audio { Message.AudioMessage audioMessage = 26; }`) |
| Отдельная обёртка | `Message.audioStickerMessage` (134, `FutureProofMessage`/`BD2`) | новое поле в `C30628DTw` для 2.26.41.6, отсутствует в исходном материале `Messages/`; тот же паттерн универсального конверта, что у `lottieStickerMessage` (раздел 1), вложенное содержимое неизвестно. 2.27.2.2: всё ещё поле 134 в `Message` (`C0260DAz`), плюс новая родственная `audioStickerPackMessage` (142, с 2.26.48.10) |

Клиентский пакет поддержки `com.whatsapp.stickers.sound` подтверждает функцию авторства «звукового стикера»: `StickerOpusEncoder` (`nativeEncode(short[] pcm, String outPath)`, native-кодирование Opus записанного клипа) и `SoundStickerAudioDownloader` (обеспечивает получение прикреплённого аудио перед воспроизведением, маршрутизирует через обычный медиапайплайн). Это согласуется со встраиванием короткой голосовой заметки через поле 26, а не (или вместе с) более новой обёрткой поля 134.

### 3.1 Звуковые стикеры в паках и сторонних паках (2.27.2.2, found)

Звуковая функция теперь доходит и до пути паков; ничего из этого нет в описании 2.26.41.6 (прежнее наличие неизвестно, поэтому не заявляется как новое в 2.27.2.2):

| Где | Факт |
|-------|------|
| `StickerPackMessage.Sticker` (`D9V`) | поле **8** `audio` (`D86`: `fileName` **1** string, `fileSha256` **2** bytes, `mimetype` **3** string, `waveform` **4** bytes). Присутствует начиная с извлечения 2.26.48.10, отсутствует в 2.26.47.6 и в извлечении 2.26.41.6 |
| Локальная БД `message_sticker_pack_stickers` | дополнительные столбцы `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform` (раздел 5.2); запрос чтения выбирает `audio_file_name IS NOT NULL AS has_audio` |
| Извлечение ZIP пака | `X/FVy` (`StickerPackZipEntrySaver/saveSound`) записывает звуковые записи в `pack_sound*.tmp`; один звук читается до 1 000 000 байт (`0xf4240`), бюджет звука составляет `0xf6240` (1 008 192) байт на каждый ожидаемый звуковой файл, лимит записей становится 65 + число ожидаемых звуковых файлов; строки лога `sounds over their budget` / `stickers over their budget` (раздел 4.3) |
| Курсор `/stickers/<id>` стороннего приложения | опциональный столбец `sticker_sound_file_name` (`X/H4U`); `AddThirdPartyStickerPackActivity` возвращает `validation_error=sticker sound rejected` для отклонённого звука; лог `ThirdPartyStickerManager/.../failed to keep third party sticker sounds` |
| Авторство | `StickerOpusEncoder` находится в `com.whatsapp.stickers.sound.creation`; также присутствуют `EditedStickerSound`, `StickerInfoSound` |

Откуда берётся набор ожидаемых имён звуков, передаваемый в `FVy`, не разрешено (inferred: `audio.fileName` каждого стикера в метаданных пака).

---

## 4. Форматы файлов стикеров

### 4.1 Обычный и анимированный WebP (found)

`mimetype = image/webp`; `isAnimated` помечает анимированный WebP. Декодирование проходит через изолированный (sandboxed) libwebp в `libstatic-webp.so` (см. [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md), раздел 15).

### 4.2 Lottie-стикеры — ZIP-контейнер `.was` (found, `LottieStickerZipEntrySaver` / `C161836tL`; 2.27.2.2: строки лога в `X/Fli`, `X/Fm3`, `X/H2u`, все четыре имени записей заново найдены в `X/H2u`)

Когда установлен `isLottie`, медиафайл стикера не WebP: это ZIP-архив, сохраняемый и считываемый через `LottieStickerZipEntrySaver`, который должен содержать:

| Запись | Роль |
|-------|------|
| `animation/animation.json` | JSON-анимация Lottie (bodymovin), основная |
| `animation/animation.json.trust_token` | сопутствующий токен доверия/подписи для JSON |
| `animation/animation_secondary.json` + `.trust_token` | опциональный вторичный вариант анимации |

Общий экстрактор на уровне пака (`C161826tK`; 2.27.2.2: `X/Fm2`, строки расширений `webp`/`png`/`was` заново найдены там; лог-тег `StickerPackZipEntrySaver`, базовый класс `SafeZipEntrySaver`) дополнительно разрешает только расширения извлекаемых файлов `png`, `webp` и `was` — то есть публичное расширение файла `.was` («WhatsApp Animated Sticker») является маркером этого Lottie-контейнера на диске/в ZIP-записи, проверяемым против заявленного MIME (`application/was`) через сниффер содержимого перед принятием.

### 4.3 Лимиты извлечения ZIP пака (found, конструктор `C161826tK`; 2.27.2.2: конструктор `X/Fm2`, значения без изменений)

| Лимит | Значение |
|-------|-------|
| Макс. количество записей в ZIP пака | **65** (жёстко задано; 2.27.2.2: `0x41` в `X/Fm2`, `X/FVy` увеличивает его на число ожидаемых звуковых файлов, раздел 3.1) |
| Макс. байт на запись | токен словаря (ID флага **1900** = `0x76c`, KB) × 1024 (2.27.2.2: скомпилированное значение по умолчанию **1024** KB, найдено в карте умолчаний `X/07U`, то есть ~1 МиБ на запись и ~65 МиБ суммарно по умолчанию; серверное значение неизвестно) |
| Макс. суммарных байт на пак | тот же токен × 1024 × 65 |
| Обход пути (path traversal) | целевой путь каждой записи канонизируется и должен разрешаться внутри собственного каталога пака («Zip entry is attempting to save outside of current directory») до записи любого байта — защита от zip-slip |
| Отклонённая запись | удаляется после неуспешной проверки типа содержимого, логируется `StickerPackZipEntrySaver/file in zip is not valid` |

Это подтверждает и расширяет исходную заметку `Messages/stickerPackMessage` (которая цитировала «ZIP extraction and file validation» и «validates sticker files reside within extracted ZIP boundaries» из 2.26.34.4 только как ссылку на лог, без лимитов).

---

## 5. `Message.StickerPackMessage` (поле 86)

### 5.1 Поля (found, `C30610DTe`; 2.27.2.2: `DAX`) — внешние поля 1–22 совпадают с исходным материалом и `baron-baileys-v2`; вложенный `Sticker` отличается (ниже)

| Поле | № | Тип |
|-------|---|------|
| `stickerPackId` | 1 | string |
| `name` | 2 | string |
| `publisher` | 3 | string |
| `stickers` | 4 | repeated `Sticker` |
| `fileLength` / `fileSha256` / `fileEncSha256` / `mediaKey` / `directPath` / `mediaKeyTimestamp` | 5, 6, 7, 8, 9, 13 | ссылка на медиа ZIP пака (`MmsType` `sticker-pack`, HKDF info `WhatsApp Sticker Pack Keys`) |
| `caption` | 10 | string |
| `contextInfo` | 11 | `ContextInfo` |
| `packDescription` | 12 | string |
| `trayIconFileName` | 14 | string |
| `thumbnailDirectPath` / `thumbnailSha256` / `thumbnailEncSha256` / `thumbnailHeight` / `thumbnailWidth` | 15–19 | миниатюра пака (`MmsType` `thumbnail-sticker-pack`) |
| `imageDataHash` | 20 | string |
| `stickerPackSize` | 21 | uint64 |
| `stickerPackOrigin` | 22 | enum `StickerPackOrigin` |

Вложенный `Sticker` (описание 2.26.41.6): `fileName` (1), `isAnimated` (2), `emojis` (3, repeated), `accessibilityLabel` (4), `isLottie` (5), `mimetype` (6), `premium` (7).

Исправлено для 2.27.2.2 (found, извлечённая схема `D9V`): `fileName` (**1**), `isAnimated` (**2**), `emojis` (**3**, repeated string), `accessibilityLabel` (**4**), `isLottie` (**5**), `mimetype` (**6**), **`audio` (8, `D86`)**; **поле 7 `premium` не эмитируется** (также его нет в извлечениях 2.26.41.6 и 2.26.49.6, так что прежняя строка `premium` (7) пришла из исходного материала research archive, а не из извлечения; действительно ли поле 7 не используется или просто не эмитируется экстрактором, неизвестно). `audio` (`D86`): `fileName` **1**, `fileSha256` **2**, `mimetype` **3**, `waveform` **4** (раздел 3.1). Внешние поля 1–22 `StickerPackMessage` в 2.27.2.2 без изменений.

`StickerPackOrigin`: `FIRST_PARTY` = 0, `THIRD_PARTY` = 1, `USER_CREATED` = 2 (значения перечисления не эмитируются извлечением 2.27.2.2, которое синтезирует только `UNSET`; значения остаются из описания 2.26.41.6, а строковые формы `first_party`/`third_party`/`user_created` заново найдены в `X/FVy`).

### 5.2 Локальное хранение (found, `AbstractC149676Ty.java`, `C1888782f.java`, `C0R5.java`; 2.27.2.2: `X/0YA`, `X/0Y9`, считыватель `X/DJL`)

| Таблица | Столбцы |
|-------|---------|
| `message_sticker_pack` | `message_row_id`, `sticker_pack_id`, `pack_name`, `pack_description`, `publisher`, `tray_icon_file_name`, `image_data_hash`, `sticker_pack_size`, `sticker_pack_origin`; индексирована по `pack_name` и `publisher` |
| `message_sticker_pack_stickers` | `_id`, `message_row_id`, `file_name`, `is_animated`, `emojis`, `accessibility_label`, `is_lottie`, `mimetype`; **изменено в 2.27.2.2:** плюс `audio_file_name`, `audio_file_sha256`, `audio_mimetype`, `audio_waveform`; индекс `sticker_pack_stickers_message_row_id_index` по `message_row_id` |

Считыватель 2.27.2.2 (`GET_MESSAGE_STICKER_PACK_STICKERS`) применяет `ORDER BY _id LIMIT ?` и логирует `sticker-pack-stickers-truncated-on-read`, когда в паке больше строк, чем лимит; источник лимита — чтение конфигурации (не разрешено). Столбцы `message_sticker_pack` и два её индекса (`pack_name`, `publisher`) без изменений. Это заменяет указание исходного материала на версию 2.26.34.4 (`StickerPackMessageMapper` / `message_sticker_pack`, процитировано только по строке лога) конкретным списком столбцов для 2.26.41.6.

---

## 6. `stickerSyncRmrMessage` — подтверждённо отсутствует в 2.26.41.6 и 2.27.2.2

Поле 47 (`StickerSyncRMRMessage`: `filehash` repeated string, `rmrSource` string, `requestTimestamp` int64) **не** появляется в `C30628DTw` (контейнере `Message`) для 2.26.41.6: ни один номер поля 47 не сопоставлен с ним, и ни одного класса или строки, содержащей `StickerSyncRMR`/`stickerSyncRmr`, не существует нигде в декомпилированном дереве. Это совпадает с собственным наблюдением исходного материала о том, что поле уже отсутствовало в 2.26.36.1, и расширяет его — оно остаётся отсутствующим пятью сборками позже. По условиям доказательственного контракта это **наблюдаемое отсутствие**, а не подтверждённое удаление: было ли оно переименовано, перемещено в другой прото или полностью убрано — неизвестно. Перепроверено в 2.27.2.2: у `Message` (`C0260DAz`) нет поля 47 (соседи уровня Message 46/48 — `reactionMessage`/`interactiveResponseMessage`), а `rg -i stickerSyncRmr` по потребительскому дереву smali ничего не возвращает. По-прежнему отсутствует.

Таблица, ключуемая по `filehash`, всё же существует, но для несвязанной цели: `RecentStickerDBStorage` (`C6VB`, `C17460jr`, `C6V8`) отслеживает локально отправленные/полученные стикеры по хешу файла для лотка недавних — это локальный учёт, а не сообщение синхронизации по проводу, и его не следует путать с ним.

---

## 7. API сторонних паков стикеров

Это публичная, документированная по соглашению поверхность интеграции (семейство прав доступа `com.whatsapp.sticker.READ`); всё нижеследующее найдено в `AndroidManifest.xml` и обслуживающих классах. Перепроверено в 2.27.2.2 (манифест и smali): право доступа, оба компонента добавления пака, activity `SEND_STICKER`, провайдер белого списка и хост `whatsapp://stickerpack` без изменений; id обслуживающих классов ротировались (разрешены в подразделах).

### 7.1 Поверхность манифеста

| Компонент | Декларация |
|-----------|-------------|
| Право доступа | `com.whatsapp.sticker.READ` — требуемое `android:readPermission` на собственном content-провайдере стороннего приложения, прежде чем WhatsApp его запросит |
| Activity добавления пака | `com.whatsapp.stickers.ui.thirdpartystickers.AddThirdPartyStickerPackActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.ENABLE_STICKER_PACK` + `category DEFAULT` |
| Устаревший алиас добавления пака | `activity-alias` `com.whatsapp.stickers.thirdpartystickers.AddThirdPartyStickerPackActivity` → та же цель (сохранён для приложений, собранных против имени пакета до рефакторинга) |
| Activity отправки одиночного стикера | `com.whatsapp.stickers.command.send.SendStickerCommandActivity`, `exported="true"`, intent-filter `action com.whatsapp.intent.action.SEND_STICKER` + `category DEFAULT` + `data mimeType="image/webp"` |
| Провайдер проверки белого списка | `com.whatsapp.provider.sticker_whitelist_check` → `WhitelistPackQueryContentProvider`, `exported="true"` |
| Провайдер отправки паков (2.27.2.2) | `com.whatsapp.provider.sticker_pack_submission` → `com.whatsapp.stickers.submission.StickerPackSubmissionProvider`, `exported="true"`, без права доступа в манифесте; доступ ограничен доверенным вызывающим в коде, см. раздел 7.7 |
| Deep link | `whatsapp://stickerpack` (`<data android:host="stickerpack" android:scheme="whatsapp"/>`); целевая activity/маршрутизация для этого конкретного хоста в этом проходе не выделена (неизвестно) |

### 7.2 Контракт интента `ENABLE_STICKER_PACK` (found, `AddThirdPartyStickerPackActivity`)

Extras запроса (`String`): `sticker_pack_id`, `sticker_pack_authority`, `sticker_pack_name`.

Проверка перед тем, как что-либо будет получено:
1. `getCallingActivity()` должен быть не null (интент должен приходить через `startActivityForResult`, а не через запуск в стиле простого broadcast).
2. `PackageManager.resolveContentProvider(sticker_pack_authority, …)` должен разрешиться до провайдера.
3. Пакет разрешённого провайдера должен совпадать с пакетом вызывающей activity — **приложение может ручаться только за принадлежащие ему authority**.

Extras результата в возвращённом `Intent` (один из): `add_successful=true`, `already_added=true`, `validation_error=<string>`, или `user_cancelled=true` (пользователь отменил диалог добавления; 2.27.2.2: литеральный ключ — строка `user_cancelled`, прежняя запись `CancelReason.USER_CANCELLED` была меткой декомпилятора). Новый текст `validation_error` в 2.27.2.2: `sticker sound rejected` (раздел 3.1). Три шага проверки выше и строки `cannot find the provider for authority: `, `does not own authority: `, `the calling activity package is null` заново найдены в `AddThirdPartyStickerPackActivity` (2.27.2.2).

### 7.3 Контракт content-провайдера пака (found, `StickerContentProviderFetcher`/`C179697lN`, `C175327dG`; 2.27.2.2: выборка метаданных в `X/H2A`, выборка стикеров в `X/H4U`)

WhatsApp читает пак стороннего приложения, запрашивая *собственный провайдер вызывающего приложения* по заданной authority, с проверкой `readPermission == "com.whatsapp.sticker.READ"` на этом провайдере:

| URI | Возвращаемые столбцы |
|-----|-------------------|
| `content://<authority>/metadata/<identifier>` | `sticker_pack_identifier`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_icon`, `android_play_store_link`, `ios_app_download_link`, `image_data_version`, `whatsapp_will_not_cache_stickers`, `animated_sticker_pack` |
| `content://<authority>/stickers/<identifier>` | `sticker_file_name`, `sticker_emoji`, `sticker_accessibility_text`; 2.27.2.2: плюс опциональный `sticker_sound_file_name` (раздел 3.1) |
| `content://<authority>/stickers_asset/<identifier>/<filename>` | открываемый поток (иконка лотка или отдельный файл стикера) |

Проверки, найденные в fetcher: `authority`/`identifier` отклоняют недопустимые символы; `identifier` ≤ 128 символов; возвращённый `sticker_pack_identifier` должен совпадать с запрошенным identifier; имя файла `sticker_pack_icon` ≤ 128 символов; `android_play_store_link` должен содержать `play.google.com`, `ios_app_download_link` должен содержать `itunes.apple.com` или `apps.apple.com`; `publisher`/`name` непусты и ≤ 128 символов; id `tray` непуст; количество стикеров должно попадать в диапазон `[flag 17124, flag 17327]` включительно (границы токена словаря, числовые значения не разрешены; 2.27.2.2: `0x42e4`/`0x43af` считываются в `X/H4U`); каждый полученный ресурс стикера ограничен через `(Math.min(animated ? 500 : 100, 1024) + 1) * 1024` байт = **103424** (статический, ~101 КБ) или **513024** (анимированный, ~501 КБ); **исправлено в 2.27.2.2:** прежняя цифра «512512 (500.5 КБ)» была арифметической ошибкой, а smali (`X/H4U`) сравнивает сохранённую длину файла с этим значением минус 1, так что наибольший принимаемый файл — 103423 / 513023 байт; слишком большой файл логирует `sticker exceeds size limit` и бросает `Sticker file exceeds size limit`; нечитаемые потоки отбрасываются с файлом, установленным в null (чтение 2.26.41.6, не перепроверялось). Соответствующий путь `app may have been deleted` / `third_party_sticker_app_deleted` обрабатывает исчезновение пакета провайдера в середине выборки (заново найден в 2.27.2.2, также `third_party_sticker_read_permission_missing` и `third_party_sticker_pack_restricted`). Также найдено в 2.27.2.2 (`X/H2A`, `X/H4U`; для 2.26.41.6 не зафиксировано): иконка лотка должна разбираться как изображение с проверяемыми высотой и шириной (размеры не разрешены), лимит размера **50 КБ**, а не-PNG иконка лотка логируется как `third_party_sticker_tray_icon_non_png`; не более 3 эмодзи на стикер (раздел 2.3).

Отдельный булев флаг (**13081**) управляет тем, повторно ли уже внесённый в белый список пак запрашивается у content-провайдера или обслуживается из кеша, а флаг **22198** переключается между старым синхронным диалог-ориентированным потоком добавления и прямой маршрутизацией на экран предпросмотра пака стикеров; флаг **13711** выбирает между двумя внутренними вариантами установки (`C175327dG.A00` против `A01`) при установке через путь ярлыка content-провайдера (раздел 7.6), а не через activity (чтения 2.26.41.6). **Изменено в 2.27.2.2:** литерального чтения `0x3319` (13081), `0x56b6` (22198) или `0x358f` (13711) не осталось ни в `AddThirdPartyStickerPackActivity`, ни в `StickerCommandProvider`, ни в каком-либо классе стикеров (эти три id встречаются только в карте умолчаний `X/07U` и таблицах id `X/08l`/`X/0E0`; `0x358f` также встречается в несвязанных switch событий QPL `X/8Sy`, `X/8UA`). Были ли эти поведения удалены или перенесены за другой шлюз, неизвестно. (Прежняя ссылка на «раздел 7.5» для пути ярлыка была неверной; это 7.6.)

### 7.4 Контракт интента `SEND_STICKER` (found, `SendStickerCommandActivity`; 2.27.2.2: проверки вынесены из activity в `X/HYd`/`X/FVC`)

Данные: URI `content://` из собственного провайдера вызывающего приложения, чья authority должна разрешаться в тот же вызывающий пакет. Указанный файл должен декодироваться ровно как **512×512** WebP и быть ≤ **500000 байт**; клиент пересобирает его через обычный пайплайн стикеров (хеш, хранение, прикрепление) и добавляет следующие extras `Intent` как метаданные пака `Sticker`, если они присутствуют: `sticker_accessibility_text`, `sticker_pack_id`, `sticker_pack_name`, `sticker_pack_publisher`, `sticker_pack_ios_store_link`, `sticker_pack_play_store_link` (обе ссылки на магазины проверяются теми же проверками домена, что в разделе 7.3). Перепроверка 2.27.2.2: `0x200` (512), `0x7a120` (500000) и текст `the sticker is not a 512px WebP` присутствуют в `X/HYd`; собственные строки activity сводятся к `no sticker uri`, `send_started`, `user_cancelled`.

**Добавлено в 2.27.2.2 (found, для 2.26.41.6 не зафиксировано):** до рассмотрения URI `X/HYd` вызывает проверку доверия вызывающего (`X/MKm.A03(callingPackage)`); недоверенный пакет отклоняется с `the calling package is not trusted`. «Доверенный» означает, что пара (имя пакета, дайджест сертификата подписи) входит в объект-allowlist (`X/MKQ`); содержимое allowlist не читалось, так что какие сторонние отправители проходят, неизвестно. Второй шлюз отклоняет с `sending from Sticker Store is disabled`, когда выключен объект конфигурации (`X/GKh`). Остальные проверки — это проверки 2.26.41.6, заново найденные как строки: `the sticker uri is not a content uri`, `the sticker uri has no authority`, `cannot find the provider for the sticker uri`, `the calling activity does not own the sticker uri authority`, `the sticker file could not be hashed`, `the sticker could not be stored`. Новый ли шлюз доверия в 2.27.2.2 или лишь недавно замечен, неизвестно.

### 7.5 Провайдер проверки белого списка (found, `WhitelistPackQueryContentProvider`; 2.27.2.2: без изменений, строки `the calling package `, ` does not own the queried authority: `, `result`, суффикс MIME `.is_whitelisted` заново найдены, на базе `ThirdPartyWhitelistedPacksStore`)

`content://com.whatsapp.provider.sticker_whitelist_check/<match>?authority=<pkg-authority>&identifier=<pack-id>` — курсор из одной строки и одного столбца (`result`, `0`/`1`), отвечающий на вопрос «этот пак уже добавлен». Проверка вызывающей стороны отражает 7.2: вызывающий пакет должен совпадать с пакетом, владеющим запрошенной `authority`. Тип MIME, возвращаемый `getType()`: `vnd.android.cursor.item/vnd.com.whatsapp.provider.sticker_whitelist_check.is_whitelisted`.

### 7.6 Внутренний провайдер команд стикеров (found, `StickerCommandProvider`, `com.whatsapp.provider.sticker_command`, `exported="true"`; только потребительская версия: в манифесте Business 2.27.2.2 записи `sticker_command` нет)

Не часть контракта сторонних приложений выше — это собственный провайдер WhatsApp, запрашиваемый собственными UI/ассистент-поверхностями WhatsApp, с диспетчеризацией по последнему сегменту пути URI:

| Путь | Поведение |
|------|----------|
| `installPack?authority=&identifier=` | устанавливает пак через тот же путь выборки/проверки `C175327dG`, что в разделе 7.3, минуя UI activity |
| `removePack?authority=&identifier=` | удаляет ранее добавленный пак |
| `generate?prompt=` | 2.26.41.6: AI-генерация стикеров (раздел 8); длина prompt должна быть 3–200 символов после обрезки пробелов. **2.27.2.2: отсутствует** |
| `availability` | 2.26.41.6: возвращает `{available, consent_required}`. **2.27.2.2: отсутствует** |
| `image/<token>` (через `openFile`) | 2.26.41.6: передаёт обратно сгенерированный стикер по непрозрачному токену. **2.27.2.2: отсутствует** (у класса нет `openFile` и нет строк `generate`/`availability`/`consent_required`) |

**Изменено в 2.27.2.2 (found):** `query` провайдера диспетчеризует только по последнему сегменту пути `installPack` и `removePack`; всё остальное получает `Unknown URI path`. Оба принимают параметры запроса `authority` и `identifier` (иначе `Missing authority` / `Missing identifier`) и возвращают столбец `result`; сбои установки логируют `app restricted`, `validation failed`, `fetch failed`, `invalid pack`. Перед диспетчеризацией провайдер применяет проверку доверенного вызывающего (allowlist `X/MKm` из пакета и дайджеста сертификата подписи, см. раздел 7.4); недоверенный вызывающий получает `SecurityException` из `X/Ql3.A00`. `AiStickerCommands` и классы допуска/согласия вида `C174467bs` не найдены ни под старыми именами, ни по старым строкам нигде в дереве 2.27.2.2.

### 7.7 Провайдер отправки паков (found в 2.27.2.2, `StickerPackSubmissionProvider`)

Нет в описании 2.26.41.6; прежнее наличие неизвестно. `com.whatsapp.provider.sticker_pack_submission`, `exported="true"`, без права доступа в манифесте (присутствует и в манифесте потребительской версии, и в манифесте Business). Только чтение (`Read-only surface` при попытках записи, `Unknown URI path` на неизвестных путях):

| Путь | Поведение |
|------|-----------|
| `query` пути `packs` | `MatrixCursor` со столбцами `token`, `name`, `sticker_count`, по одной строке на каждый локально хранимый пак; список пуст, пока шлюз ниже не открыт |
| `openFile` (режим `r`) токена пака с листом `tray` или `pack` | иконка лотка, записанная как PNG (`StickerPackSubmissionWriter/writeTray`), или ZIP пака (`Could not write the pack`); неизвестный токен даёт `Unknown token` |

Шлюзы: та же проверка доверенного вызывающего, что в 7.6 (`X/MKm`, затем `X/Ql3.A00`), плюс AB-проп **41021** (`0xa03d`, скомпилированное значение по умолчанию **false**, найдено в карте умолчаний `X/07U`) и вторая проверка времени выполнения (`X/0qq.A07()`, смысл не разрешён). Поэтому по умолчанию провайдер отвечает пустым списком паков. Назначение выведено из названия (передача локальных паков доверенной поверхности отправки; inferred); потребитель не найден.

---

## 8. AI-сгенерированные стикеры (found, `AiStickerCommands`, `StickerCommandProvider` в 2.26.41.6; путь GraphQL в 2.27.2.2)

`isAiSticker` (поле 20) помечает `StickerMessage` как AI-сгенерированный; строка типа — `genai_sticker` (раздел 2.2; заново найдена как литерал в 2.27.2.2). В 2.26.41.6 генерация запускалась локальным UI через путь провайдера `generate` (7.6): перед любым вызовом генерации проверялись шлюзы допуска (`C174467bs.A00`) и согласия (`A02`); результаты возвращались как список непрозрачных `token`, позже разрешаемых через `image/<token>`. Backend (на устройстве или на сервере) из этого пути кода был неизвестен.

**Изменено в 2.27.2.2 (found):** этого пути провайдера больше нет (раздел 7.6). AI-поток стикеров — это путь GraphQL, который отвечает на вопрос о backend в той мере, в какой это видно клиенту: запрос генерации — серверный вызов (`found`; какая модель работает на сервере, неизвестно).

| Пункт | Значение |
|------|-------|
| Шлюз | AB-проп **41928** (`0xa3c8`), скомпилированное значение по умолчанию **false** в `X/07U` (потребительская версия) и Business `X/07H`; шлюз входа `X/6cN`; также считывается `StickerFileCreator`, `X/H1t` (`sendComposedSticker`) и хранилищем AI-арта стикеров, то есть это зонтичный флаг, а не только кнопка входа |
| Согласие пользователя | должно быть принято взаимодействие Meta AI Bot-TOS `INVOKE_TOS` |
| Допуск | запрос GraphQL `AiStickersEntryEligibilityQuery`, doc_id `30042812505336437` (client id `whatsapp-android-www`); кешированный булев ответ — часть шлюза |
| Создание | мутация `AiStickerImagineCreateMutation`, doc_id `29246551025006770` (новая в 2.27.2.2 согласно `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); переменные включают `prompt`, `sticker_mode`, `sticker_style`, `intents_surface = "WHATSAPP_AI_STICKERS"` |
| Правка | мутация `AiStickerImagineEditMutation`, doc_id `28485789394428525` (новая в 2.27.2.2) |

Уровень достоверности: имена операций и строка поверхности found в smali, три doc_id found в поставляемой таблице persisted-запросов (`assets/whatsapp-android-www_client_persist_ids.json`), на сервере никогда не тестировались (tested нет); формы ответов за пределами имён типов результата (`XFBGenAIImagineResultSuccess`, `...GenericError`, `GenAIImagineResultRateLimitForNewAppError`) неизвестны. Источник: research archive `Etc/dev-beta-features-2.27.2.2/deep/g39.md`.

---

## 9. Поиск стикеров (found, `StickerSearchManager`, `EmojiGroupMapper`, пакет контекстных предложений)

Полностью локальный, не серверный запрос. `StickerSearchManager.A00` берёт свободнотекстовый запрос, разрешает его в набор символов эмодзи через `EmojiGroupMapper`, объединяет их в строку через пробел и сопоставляет эту строку с **локально хранимым** полем `emojis` каждого `StickerMessage`/пакового `Sticker` (раздел 2.3) плюс недавно использованными/избранными кандидатами, разбивая результаты на корзины «точное совпадение эмодзи» и «прочее» и урезая до лимита результатов из токена словаря (флаг **22573**; 2.27.2.2: `0x582d` по-прежнему считывается в `StickerSearchManager$performSearch$2` и `X/5AQ`). Флаг `includeAvatarResults` отдельно управляет тем, участвуют ли стикеры-аватары, за собственной проверкой доступности. Это подтверждает — и повышает с «может содержать… неизвестно» до found — что строковое поле `emojis` прото является клиентским индексным ключом поиска, а не тегом только для отображения.

---

## 10. Шифрование медиа (ссылка, не повторяется)

Каждая медиа-ссылка со стикером (`stickerMessage`, `stickerPackMessage`, их миниатюры) проходит через тот же идентичный медиапайплайн, документированный в [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md): 32-байтовый случайный медиа-ключ, HKDF-80 (`WhatsApp Image Keys` для `sticker`, `WhatsApp Sticker Pack Keys` для `sticker-pack`, `WhatsApp Sticker Pack Thumbnail Keys` для миниатюры пака, обработка в стиле `WhatsApp Image Thumbnail Keys` здесь не используется — у миниатюр стикера и пака свои собственные выделенные info-строки), AES-CBC + усечённый до 10 байт HMAC-SHA256, `fileSha256`/`fileEncSha256`, хосты, выдаваемые `media_conn`, и форма URL загрузки `/mms/<type>/<hash>`. Ничего специфичного для стикеров не меняет что-либо из этого; см. разделы 2–9 того отчёта для полных таблиц вывода, повторов и кодов ошибок.

---

## 11. Флаги функций (id как считаны в точках вызова; имена не разрешены; перепроверено по smali 2.27.2.2, дельты указаны в строках)

| Флаг | Где | Управляет |
|------|-------|----------|
| **1900** | конструктор `C161826tK` (2.27.2.2: `X/Fm2`, также `X/Fm3`, `X/GnP`, `X/HaM`) | бюджет размера извлечения ZIP пака на запись и суммарный (KB); скомпилированное значение по умолчанию в 2.27.2.2 — 1024 |
| **13081** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | повторная выборка против кеша для уже внесённого в белый список пака стороннего приложения; **2.27.2.2: точка вызова не найдена**, id только в `X/07U`/`X/08l`/`X/0E0` |
| **13711** | `StickerCommandProvider`, `AddThirdPartyStickerPackActivity` (2.26.41.6) | выбирает вариант пути установки (`C175327dG.A00` против `A01`); **2.27.2.2: точка вызова в стикерах не найдена** |
| **17124** / **17327** | `StickerContentProviderFetcher` (2.27.2.2: `X/H4U`, 17327 также `X/HIL`) | мин. / макс. количество стикеров, принимаемое от стороннего пака |
| **22198** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | асинхронный диалог-ориентированный поток добавления против прямой маршрутизации на экран предпросмотра; **2.27.2.2: точка вызова не найдена** |
| **22573** | `StickerSearchManager` (2.27.2.2: заново найден) | лимит результатов локального поиска |
| **41928** | `X/6cN` и другие (2.27.2.2) | зонтичный шлюз AI-стикеров, по умолчанию false (раздел 8); реальный id AB-пропа без имени в каталоге |
| **41021** | `StickerPackSubmissionProvider` (2.27.2.2) | шлюз листинга `packs`, по умолчанию false (раздел 7.7) |

---

## 12. Baileys (`baron-baileys-v2`, исходный код прочитан, ничего не тестировалось)

| Аспект | Baileys | Android 2.26.41.6 |
|--------|---------|-------------------|
| Поля `Message.StickerMessage` | идентичный набор полей, включая `audioMessage` (26, `oneof audio`) — исходный код прото точно совпадает с декомпилированной раскладкой 2.26.41.6 поле за полем | то же (раздел 2.1) |
| Поля `Message.StickerPackMessage` | идентичный набор полей (1–22) | то же (раздел 5.1) |
| Отправка стикера | `prepareWAMessageMedia({ sticker })` строит `stickerMessage` через общий путь подготовки медиа (`MmsType` `sticker`, HKDF info Image); опция `stickerAudio` прикрепляет подготовленный `audioMessage` к `m.stickerMessage.audioMessage` | тот же медиапайплайн согласно [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md), раздел 17 |
| Отправка пака | ввод `stickerPackMessage`/`stickerPack` пропускается через `StickerPackMessage.fromObject` без дополнительной проверки | клиент дополнительно проверяет через ZIP-экстрактор и ограничения БД (разделы 5, 6), прежде чем принять пак, который строит сам |
| Декодирование | `decode-wa-message.js` сопоставляет `isAvatar`→`avatar_sticker`, `isAiSticker`/`isGenAI`→`genai_sticker`; `messages-send.js` сопоставляет `isLottie`→`1p_sticker` перед `isAvatar`/обычным `sticker` при выводе исходящей строки типа | те же три строки типа сообщения найдены в диспетчере аналитики Android (`avatar_sticker`, `genai_sticker`, плюс `1p_sticker`/`user_created_sticker`); точный порядок приоритета Android не подтверждён (раздел 2.2) |
| Интенты/провайдеры сторонних паков | не реализовано — у Baileys нет поверхности Android `Intent`/`ContentProvider` | полная поверхность, раздел 7 (2.27.2.2: плюс `sticker_pack_submission`, раздел 7.7) |
| Обёртки `lottieStickerMessage` / `audioStickerMessage` / `audioStickerPackMessage` | присутствуют только как обычное поле `FutureProofMessage` в прото (142 в исходном коде Baileys для 2.27.2.2 не перечитывалось); выделенный путь кодирования/декодирования не найден | тот же обычный конверт, обработка, специфичная для поля, тоже не найдена (раздел 3) |

---

## 13. Случаи ошибок

| Симптом | Причина | Исправление |
|---------|---------|-----|
| `ENABLE_STICKER_PACK` возвращает `validation_error` «cannot find the provider for authority» | строка `authority` стороннего приложения не разрешается ни к одному установленному провайдеру | приложение-издатель пака стикеров должно объявить и экспортировать свой провайдер под этой точной authority |
| `ENABLE_STICKER_PACK` возвращает «does not own authority» | вызывающий пакет отличается от пакета разрешённого провайдера | приложение может ручаться только за authority внутри собственного пакета |
| Добавление пака тихо завершается с «sticker count should be between X and Y» | запрос `stickers` пака вернул количество строк вне `[flag 17124, flag 17327]` | держать курсор `/stickers/<id>` стороннего приложения в пределах, заданных сервером |
| `SafeZipEntrySaver: File being unzipped is too big` / «Too many files to unzip» | ZIP пака превышает бюджет байт на запись/суммарный или лимит 65 записей | уменьшить пак или разделить стикеры на несколько паков |
| `tray image name invalid` / ошибка длины имени | `sticker_pack_icon` стороннего приложения содержит недопустимые символы или превышает 128 символов | санитизировать и сократить имя файла лотка |
| `StickerPackZipEntrySaver/file in zip is not valid` | тип содержимого, определённый сниффером у извлечённой записи, не совпадает с заявленным расширением/MIME | поставлять записи, чьи байты действительно соответствуют `png`/`webp`/`was` |
| `the sticker is not a 512px WebP` (`SEND_STICKER`) | изображение интента одиночного стикера не ровно 512×512 | изменить размер перед отправкой интента |
| `the calling package is not trusted` (`SEND_STICKER`, 2.27.2.2) | пара вызывающий пакет/сертификат подписи отсутствует в allowlist доверенных вызывающих клиента | со стороны вызывающего ничего; содержимое allowlist неизвестно |
| `sticker sound rejected` (`ENABLE_STICKER_PACK`, 2.27.2.2) | запись `sticker_sound_file_name` пака не прошла проверки звука | убрать или исправить запись звука (лимиты в разделе 3.1; точная проверка звука не прослежена) |
| `emoji count exceed limit, sticker name:` (2.27.2.2) | более 3 записей `sticker_emoji` у одного стикера | не более 3 эмодзи на стикер |

---

## 14. Ключевые различия

| Не путать | Факт |
|----------------|------|
| `StickerMessage.audioMessage` (поле 26) против `Message.audioStickerMessage` (поле 134) | первое — подтверждённый встроенный `AudioMessage` внутри отправки стикера; второе — отдельное, пока непрозрачное верхнеуровневое поле-обёртка, новое в этой сборке |
| `isLottie` (флаг на стикер) против `Message.lottieStickerMessage` (поле 74, обёртка) | флаг привязан к конкретному найденному формату файла (ZIP `.was` с `animation/animation.json`); вложенная нагрузка поля-обёртки ещё не разрешена — не показано, что это один и тот же механизм |
| `stickerSyncRmrMessage` (сообщение по проводу, отсутствует) против `RecentStickerDBStorage` (локальная таблица, ключуемая по `filehash`) | первое больше не существует на проводе в этой сборке; второе — несвязанный локальный учёт, который случайно также ключуется по хешу файла |
| Контракт стороннего пака (разделы 7.2–7.5, провайдер внешнего приложения) против `StickerCommandProvider` (раздел 7.6, собственный провайдер WhatsApp) | оба умеют «устанавливать пак по authority+identifier», но первое — это WhatsApp, *читающий провайдер другого приложения*, второе — внутренний ярлык WhatsApp вокруг собственного UI activity |
| AI-генерация стикеров (`isAiSticker`, поток GenAI) против сторонних AI/приложений стикеров | первое — собственная встроенная функция WhatsApp (2.26.41.6: за `StickerCommandProvider`; 2.27.2.2: за операциями GraphQL `AiStickerImagine*`); она не имеет ничего общего с контрактом content-провайдера сторонних приложений |

---

## 15. Поток: добавление стороннего пака стикеров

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

## 16. Неизвестные

| Пункт | Статус |
|------|--------|
| Вложенная нагрузка `lottieStickerMessage` (74), `audioStickerMessage` (134) и `audioStickerPackMessage` (142) | поля существуют, обычная обёртка `FutureProofMessage`, содержимое не разрешено (2.27.2.2) |
| Точный приоритет Android для строк типа `sticker` против `1p_sticker` против `user_created_sticker` | найдено только сопоставление байт-кода аналитики, не функция выбора |
| Поле `premium` (24) на `StickerMessage`/`Sticker` | потребитель не найден |
| Числовые значения за флагами-токенами словаря 17124, 17327, 22573 | id токенов найдены, актуальные значения статически не разрешены; у 1900 скомпилированное значение по умолчанию 1024 (2.27.2.2), серверное значение неизвестно |
| Целевая activity deep-link `whatsapp://stickerpack` | хост объявлен в общем deep-link intent-filter манифеста; какой внутренний экран его потребляет, не выделено |
| Backend AI-генерации стикеров | 2.27.2.2: серверные операции GraphQL (раздел 8); модель, форма ответа и правила допуска неизвестны |
| Allowlist доверенных вызывающих за `SEND_STICKER`, `sticker_command`, `sticker_pack_submission` (2.27.2.2) | allowlist (пакет, дайджест сертификата) `X/MKQ` не прочитан; какие вызывающие проходят, неизвестно |
| Потребители и смысл AB-пропа 41021 / `X/0qq.A07()`; кто вызывает `sticker_pack_submission` | не найдены |
| Несут ли `premium` (7) во вложенном `Sticker` и `premium` (24) в `StickerMessage` какое-либо поведение на проводе | поле 24 присутствует в схеме 2.27.2.2 (поиск потребителя не повторялся); поле 7 не эмитируется извлечением |
| Применяет ли сервер собственные лимиты размера/количества пака сверх клиентских | на стороне сервера, неизвестно |
| Судьба `stickerSyncRmrMessage` (переименовано, перемещено или убрано) | подтверждённо отсутствует в прото по проводу с 2.26.36.1 по 2.26.41.6 и снова в 2.27.2.2; удаление не подтверждено |
| Трафик | ничего не захвачено; динамического теста не было |
