<!-- src-sha1: b725620af286d70eb049edd5df31d3e15fe4803c -->
# WhatsApp View-Once — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-11-01
**Область:** обёртка `viewOnceMessage` / `viewOnceMessageV2` / `viewOnceMessageV2Extension` в сравнении с инлайн-полем `viewOnce` на `ImageMessage` / `VideoMessage` / `AudioMessage` / `ExtendedTextMessage`, общий механизм развёртывания обёрток сообщений, разделяемый с disappearing messages, типы сообщений и общий маркерный интерфейс, клиентские ограничения (блокировка скриншотов/записи экрана, запрет forward/share/save, блокировка просмотра собственного сообщения отправителем, зачистка медиа в цитате), локальное хранение и state machine (`message_view_once_media`, задача удаления), жизненный цикл media key (связан, не повторяется), wire-кейс `unavailable[type="view_once"]` и межустройственные токены read/write, feature-флаги, сравнение с Baileys

---

## 1. Что это такое

View-once — это атрибут отдельного сообщения, а не отдельный тип сообщения: любое изображение, видео, голосовое сообщение или (в последних сборках) текст можно помечать так, что клиент получателя удаляет локальную копию после первого открытия, а также блокирует скриншоты/запись экрана и скрывает forward/share/save, пока сообщение открыто. Все утверждения получены статическим анализом декомпилированного APK; на wire ничего не перехватывалось. Уровни: **found** = прочитано в коде, **inferred** = выведено из кода, **unknown** = не разрешено. Имена разрешены в 2.26.41.6 по стабильным строкам и лог-тегам (`AppDataManager/contributeMetaAppData`, `ConversationRowViewOnceMedia/`, `EphemeralUpdateRunnable/`, `ViewOnceMessageStore/`, идентификаторы строк UI).

| Сущность | Имя в 2.26.41.6 | Роль |
|--------|-----------------|------|
| Обёртка сообщения (одно поле, `message` **1**) | `BD2` | тело `viewOnceMessage` **37**, `viewOnceMessageV2` **55**, `viewOnceMessageV2Extension` **59** в `Message` (`C30628DTw`) |
| Инлайн-флаг на каждом типе медиа | `ImageMessage.viewOnce` **25**, `VideoMessage.viewOnce` **20**, `AudioMessage.viewOnce` **21**, `ExtendedTextMessage.viewOnce` **30** | устанавливается прямо на медиа-/текстовом сообщении, без обёртки |
| Переключатель инлайн/обёртка | флаг **8784** | on: только инлайн-поле; off: обёртка + инлайн-поле одновременно (6.3) |
| Обработчик view-once изображения | `C34670F2r` ("FMessageViewOnceImageProtobuf") | строит/читает `DdP`, тип сообщения **42** |
| Обработчик view-once видео | `C34671F2s` ("FMessageViewOnceVideoProtobuf") | строит/читает `C30972DdZ`, тип сообщения **43** |
| Обработчик view-once текста | `F33` ("FMessageViewOnceTextProtobuf") | строит/читает `C31208Dhd`, тип сообщения **78** |
| Обработчик view-once аудио | `C34669F2q` ("FMessageViewOnceAudioProtobuf") | строит/читает `C30963DdH`, тип сообщения **82** |
| Маркерный интерфейс | `InterfaceC24513Ahd` | реализуется всеми четырьмя FMessage-классами выше; используется для общего гейтинга поведения UI/меню |
| Таблица локального состояния | `message_view_once_media` | колонки `message_row_id`, `state` |
| Аксессор состояния | `C199158dT` ("ViewOnceMessageStore") | get/insert/update `state` |
| Задача удаления | `EphemeralUpdateRunnable` (анонимный класс в `C199218dZ`), тип задачи **3** | "`ViewOnceMessageStore/getViewOnceMessagesToDelete`" |
| Хелпер блокировки захвата экрана | `C66572s0` | `window.addFlags(8192)` = `FLAG_SECURE` |
| Гейт view-once для медиа-вьюера | `C1ZB.A0O(i)` | `i == 42 \|\| i == 43` |
| Отдельный вьюер (текст/аудио) | `ViewOnceViewerActivity`, `ViewOnceTextFragment`, `ViewOnceAudioFragment` | отдельная Activity, всегда `FLAG_SECURE` |
| Общий вьюер (изображение/видео) | `MediaViewFragment` / `MediaViewMenu` | обычный медиа-вьюер, `FLAG_SECURE` только когда `C1ZB.A0O` истинно |
| Обучающие шиты | `ViewOnceNuxBottomSheet`, `ViewOnceSecondaryNuxBottomSheet` | одноразовый объяснительный экран, показываемый отправителю/получателю |
| Зачистка медиа в цитате | `F43` ("QuotedMediaCleanupSerializationPostProcessor") | удаляет байты медиа из цитаты view-once сообщения, флаг **25572** |

### 1.1 Карта имён 2.27.2.2 (found; заново разрешено по строкам, частичная повторная проверка)

Id классов меняются от сборки к сборке; id из 2.26.41.6 выше оставлены как написаны и для 2.27.2.2 **не** действительны. Разрешено по лог-тегу / строке / имени поля в consumer-smali-дереве 2.27.2.2 (статически, ничего не тестировалось):

| Сущность | 2.26.41.6 | 2.27.2.2 | Использованная зацепка |
|--------|-----------|----------|-------------|
| `Message` / обёртка (`message` **1**) | `C30628DTw` / `BD2` | `DAz` / `DAf` | поля `viewOnceMessage_`, `viewOnceMessageV2_`, `viewOnceMessageV2Extension_` на `DAz`; `DAf.MESSAGE_FIELD_NUMBER = 1` |
| Обработчик изображения / видео / текста / аудио | `C34670F2r` / `C34671F2s` / `F33` / `C34669F2q` | `Enf` / `Eng` / `Ens` / `Ene` | лог-теги `FMessageViewOnce{Image,Video,Text,Audio}Protobuf` |
| FMessage-класс, строимый обработчиком | `DdP` / `C30972DdZ` / `C31208Dhd` / `C30963DdH` | `DMY` / `DMh` / `DMs` / `DMQ` (изображение / видео / текст / аудио) | `new-instance` в каждом обработчике; текст `DMs` несёт тип **78** |
| Маркерный интерфейс | `InterfaceC24513Ahd` | `FOp` (`BKZ()` читает состояние, `Cy3(I)` задаёт состояние) | реализуется четырьмя FMessage-классами, `instanceof` в `MediaViewMenu` |
| Аксессор состояния | `C199158dT` | `ERT` | `message_view_once_media`, `UPDATE_VIEW_ONCE_SQL` / `INSERT_VIEW_ONCE_SQL` |
| Исполнитель задачи удаления | `C199218dZ` (`EphemeralUpdateRunnable`) | `F6Q` | `EphemeralUpdateRunnable/performJobAction`, `ViewOnceMessageStore/getViewOnceMessagesToDelete` |
| Запрос хранилища неоткрытых сообщений | не зафиксирован | `O0l` | `ViewOnceMessageStore/getUnopenedViewOnceMessages` |
| Assertion "отправитель не может просматривать" | `DYM` | `KmS` | `ConversationRowViewOnceMedia/senders can not view their own media` |
| Зачистка медиа в цитате | `F43` | `Ep9` | `QuotedMediaCleanupSerializationPostProcessor`, флаг **25572** (`0x63e4`) |
| Построитель `<meta>` с литералом `view_once` | `F6K` | `Eu6` | лог-тег `AppDataManager/contributeMetaAppData type=` |
| Таблица имён типов сообщений | `AbstractC32316E9h` | `DmB` | `"viewOnceImage"` / `"viewOnceVideo"` / `"viewOnceAudio"` |
| Словарь бинарных токенов | `AbstractC40911lb` | `1o7` (`smali_classes2/X`) | `view_once_read`, `view_once_write` |
| Отдельный вьюер, fragments, NUX-шиты | те же имена | те же имена | пакет `com.whatsapp.viewonce.ui.messaging` (`ViewOnceViewerActivity`, `ViewOnceTextFragment`, `ViewOnceAudioFragment`), `ViewOnceNuxBottomSheet`, `ViewOnceSecondaryNuxBottomSheet` (`com.whatsapp.ephemeral`) |

Не разрешено заново в 2.27.2.2: `C66572s0` (хелпер FLAG_SECURE), `C1ZB.A0O`, `AbstractC33204EdH.A00` (таблица развёртывания на 35 записей), `C34748F5r`, строковые id `str4e..` (см. 4.1, 2.4, 4.5). Business 2.27.2.2 для этого отчёта не сравнивался.

---

## 2. Маркировка в proto

### 2.1 Инлайн-поле (found)

```text
ImageMessage.viewOnce         = 25  (bool)
VideoMessage.viewOnce         = 20  (bool)
AudioMessage.viewOnce         = 21  (bool)
ExtendedTextMessage.viewOnce  = 30  (bool, VIEW_ONCE_FIELD_NUMBER)
```

Каждое поле — обычный булев флаг на соответствующем медиа-/текстовом сообщении; отдельный контейнер для его переноса не требуется. Подтверждено чтением сгенерированных таблиц полей `C30612DTg` (Image), `C30614DTi` (Video), `DTX` (Audio), `C30613DTh` (ExtendedText). (2.27.2.2, found: номера полей 20/21/25/30 и номера обёрток 37/55/59 идентичны в деобфусцированном proto 2.27.2.2 и 2.26.49.6; diff ни одного из них не перечисляет. Id proto-классов отдельных сообщений для 2.27.2.2 не разрешены.)

### 2.2 Обёртка сообщения (found)

`viewOnceMessage` (**37**), `viewOnceMessageV2` (**55**) и `viewOnceMessageV2Extension` (**59**) в `Message` все типизированы как `BD2`, а у `BD2` ровно одно поле — `message` **1**, само являющееся `Message`. Все три имени полей декомпилируются в один и тот же класс — это одна и та же форма обёртки, использованная трижды для трёх поколений протокола:

```java
public final class BD2 extends GeneratedMessageLite {
    public static final int MESSAGE_FIELD_NUMBER = 1;
    public C30628DTw message_;   // a full nested Message
}
```

### 2.3 Инлайн против обёртки: флаг 8784 (found)

Каждый обработчик по типу (`C34670F2r` изображение, `C34671F2s` видео, `F33` текст, `C34669F2q` аудио) строит одно и то же дважды и выбирает вариант по флагу:

```java
boolean zA15 = this.A00.A15(8784);
...
if (zA15) {
    dp5.A0R(c30612DTg);                 // inline viewOnce=true directly on the outer Message
    return;
}
dp5A0f.A0R(c30612DTg);                  // same media message, but inside the BD2 wrapper
BD2 bd2A0Q = ...;
c30628DTwA0j.viewOnceMessageV2_ = bd2A0Q;
```

(2.27.2.2: флаг **8784** по-прежнему читается в каждом из четырёх обработчиков `Enf`/`Eng`/`Ens`/`Ene` (`0x2250`), а путь при выключенном флаге по-прежнему строит обёртку `DAf`. Поле обёртки по типам на пути с выключенным флагом, found в 2.27.2.2: изображение `Enf` и видео `Eng` задают `viewOnceMessageV2` **55**; текст `Ens` и аудио `Ene` задают `viewOnceMessageV2Extension` **59**. Делали ли текст/аудио то же в 2.26.41.6, не проверялось. Значение 8784 по умолчанию клиенту неизвестно.)

При включённом флаге 2.26.41.6 никогда не выпускает обёртку для локально составленного view-once сообщения; обработчики приёма `CM7` (receive) в тех же классах смотрят только на инлайн-флаг (`c30612DTg.bitField0_ & ... && c30612DTg.viewOnce_`), а не на поля обёртки — развёртывание обёртки до инлайн-формы — отдельный, общий шаг (2.4).

### 2.4 Общее развёртывание обёртки (found)

Статическая таблица (`AbstractC33204EdH.A00`, 35 записей) сопоставляет предикат "есть такая обёртка" с экстрактором "получить внутренний `Message`" для каждой forward-compatibility обёртки, известной клиенту, включая `ephemeralMessage` (обёртка disappearing-сообщений), `viewOnceMessage`, `viewOnceMessageV2`, `viewOnceMessageV2Extension`, `editedMessage`, `documentWithCaptionMessage`, `botInvokeMessage`, `groupStatusMessage` и другие. `C34748F5r` (валидация native-flow/`<biz>`, `AbstractC33204EdH.A00`) рекурсивно обходит эту таблицу до глубины 10, чтобы найти классифицируемый контент независимо от того, сколько обёрток его окружает:

```java
for (EQR eqr : AbstractC33204EdH.A00) {
    if (hasWrapper(c30628DTw, eqr) &&
        A00(..., unwrap(c30628DTw, eqr), i + 1) != C02U.A00) {
        return result;
    }
}
```

`ephemeralMessage` и три обёртки view-once — равноправные записи в этой таблице: структурно это один и тот же механизм, поэтому view-once сообщение в принципе может быть вложено внутрь обёртки disappearing-сообщений или находиться рядом с ней (раздел 7). Это отражается в собственном списке `getFutureProofMessage()` Baileys в `message-inspect.js`, который перечисляет тот же набор имён полей обёрток.

---

## 3. Типы сообщений и маркерный интерфейс

| Тип | Класс медиа | Обработчик | Fragment/Activity |
|------|-------------|---------|--------------------|
| **42** | `DdP` (изображение) | `C34670F2r` | `MediaViewFragment` (общий вьюер изображений/видео) |
| **43** | `C30972DdZ` (видео) | `C34671F2s` | `MediaViewFragment` |
| **78** | `C31208Dhd` (текст) | `F33` | `ViewOnceTextFragment` внутри `ViewOnceViewerActivity` |
| **82** | `C30963DdH` (аудио/ptt) | `C34669F2q` | `ViewOnceAudioFragment` внутри `ViewOnceViewerActivity` |

Все четыре класса реализуют `InterfaceC24513Ahd` — единственный маркер, который остальная часть клиента проверяет ("это view-once сообщение") вместо того, чтобы повторять проверку по четырём типам везде. `C1ZB.A0O(i)` (`i==42 || i==43`) — более узкая проверка "только изображение/видео", используемая там, где общему `MediaViewFragment` нужно отличить view-once изображение/видео от всего остального, что он также отображает.

Набор типов `{42,43,78,82}` буквально повторяется в нескольких независимых точках вызова, найденных в этой сборке: производитель `<meta view_once="true">` (раздел 6.1), таблица соответствия имени типа (`AbstractC32316E9h`: `"viewOnceImage"`=42, `"viewOnceVideo"`=43, `"viewOnceAudio"`=82), и вспомогательные методы `C1ZB` для гейтинга сохранения/отображения.

2.27.2.2 (found): набор типов не изменился. Производитель `view_once` `Eu6` проверяет ровно `0x2a`, `0x2b`, `0x52`, `0x4e` (42/43/82/78); таблица имён теперь `DmB` (`viewOnceImage`, `viewOnceVideo`, `viewOnceAudio`; видео `0x2b`, аудио `0x52`); обработчики несут 42 (`Enf`), 43 (`Eng`), 82 (`Ene`), а `DMs` несёт 78. Маркерный интерфейс теперь `FOp`.

---

## 4. Клиентские ограничения

### 4.1 Блокировка скриншота / записи экрана (found)

`C66572s0.A00(Window)` — однострочный хелпер:

```java
public final void A00(Window window) {
    if (window != null) {
        window.addFlags(8192);   // WindowManager.LayoutParams.FLAG_SECURE
    }
}
```

`8192` (`0x2000`) — числовое значение `FLAG_SECURE`; декомпилированные исходники используют числовую константу, а не символическое имя, поэтому текстовый поиск `FLAG_SECURE` ничего не находит — константу нужно сопоставлять по значению. `FLAG_SECURE` затемняет окно на скриншотах, в миниатюре recent-apps и во время записи/трансляции экрана на уровне ОС; это не WhatsApp-специфичное обнаружение, это стандартный Android-флаг secure-window.

Две точки вызова:

| Точка вызова | Условие | Область действия |
|-----------|-----------|-------|
| `MediaViewFragment` (общий медиа-вьюер) | `C1ZB.A0O(i)`, т.е. `i==42 \|\| i==43` | применяется только когда отображаемое сообщение — view-once изображение/видео; иначе обычный медиа-вьюер не защищается |
| `ViewOnceViewerActivity.onCreate` | безусловно | эта Activity запускается только для view-once текста (78) или аудио (82), поэтому каждый её экземпляр защищён |

(2.27.2.2, не перепроверено: хелпер `C66572s0` и его точки вызова заново не разрешались. smali-grep по `com/whatsapp/viewonce` и `com/whatsapp/mediaview` не находит литералов `addFlags`/`setFlags`/`FLAG_SECURE`, и ни одно из мест `Window.addFlags(0x2000)` в дереве (2FA, платежи, шиты secure-credential) не находится в view-once классе, поэтому где именно применяется FLAG_SECURE для view-once в 2.27.2.2, **unknown**; он может находиться в общем базовом классе. Находка 2.26.41.6 остаётся как написана.)

Итоговый эффект: открытие любого из четырёх типов view-once устанавливает `FLAG_SECURE` на окне-хосте на всё время, пока оно открыто; закрытие вьюера (разрушение fragment/activity) удаляет окно, а вместе с ним и флаг. Доказательств механизма *обнаружения* скриншота (например, `FileObserver` на `Pictures/Screenshots` или content-observer `MediaStore`) не найдено; защита — это предотвращение на уровне ОС, а не обнаружение постфактум.

### 4.2 Запрет forward / share / save (found)

`ViewOnceViewerActivity.onCreateOptionsMenu` строит ровно четыре пункта меню — info, transcribe (только для аудио), delete, report — и никаких других; в этом меню нет ни forward, ни share, ни save, ни copy. В общем `MediaViewMenu` (используется для view-once изображения/видео через обычный медиа-вьюер) несколько булевых локальных переменных видимости пунктов меню вычисляются с явным исключением `instanceof InterfaceC24513Ahd`, например:

```java
if (i6 == 2 && !c36911dGA1I21.element && ... && !(abstractC34931a2 instanceof InterfaceC24513Ahd)) {
    z14 = !C0DZ.A0X(c0df);     // forward-related menu flag, left false (hidden) for view-once
}
...
z16 = abstractC34931a2 instanceof InterfaceC24513Ahd;
if (!z16) {
    z17 = !AbstractC24760wu.A07(c0df);   // another gated flag, defaults false for view-once
}
```

Поскольку каждый флаг по умолчанию `false` и получает рабочее значение только в не-view-once ветке, соответствующие пункты меню остаются скрытыми для `InterfaceC24513Ahd`-сообщений. Ограничение реализовано на уровне UI (построение меню), а не удалением исходного медиа с диска до открытия вьюером.

2.27.2.2 (found): `ViewOnceViewerActivity.onCreateOptionsMenu` по-прежнему содержит четыре вызова `Menu.add`, а `MediaViewMenu` ссылается на маркерный интерфейс (теперь `FOp`); точная логика по флагам заново не читалась.

### 4.3 Отправитель не может повторно открыть собственное медиа (found)

`DYM` (компонент строки разговора для view-once медиа) содержит утверждение:

```java
C00K.A0C(false, "ConversationRowViewOnceMedia/senders can not view their own media");
```

на пути, которым бы воспользовалась строка собственного отправленного view-once сообщения отправителя для повторного открытия контента — т.е. инвариант "отправитель никогда не получает рабочий обработчик открытия для собственного view-once сообщения" реализован как жёсткое assertion, а не как условное скрытие в UI. (2.27.2.2: та же строка, теперь в `KmS`.)

### 4.4 Цитирование удаляет медиа (found)

`F43` ("QuotedMediaCleanupSerializationPostProcessor", гейтится флагом **25572**) переписывает `imageMessage` / `videoMessage` / `documentMessage` / `audioMessage` цитируемого сообщения перед тем, как оно прикрепляется как `contextInfo.quotedMessage` к *новому* исходящему сообщению: он копирует неконтентные поля (mimetype, caption, размеры, thumbnail, сам бит `viewOnce`), но отбрасывает `mediaKey`, `fileSha256`/`fileEncSha256` и `directPath`. Поэтому цитирование view-once сообщения не может протащить оригинальный media key в ответ; цитата показывает только метаданные. (2.27.2.2: пост-процессор теперь `Ep9`, по-прежнему гейтится флагом **25572** (`0x63e4`); пополевая зачистка в 2.27.2.2 заново не читалась.)

### 4.5 Обучающие шиты (found)

`ViewOnceNuxBottomSheet` показывается один раз на роль (отправитель/получатель — отслеживается ключами UXCam `ephemeral_view_once` / `ephemeral_view_once_receiver`) при первой отправке/получении view-once сообщения каждой стороной, с текстом, взятым напрямую из `res/values/strings.xml`:

| Id строки | Текст |
|-----------|------|
| `str4e56` | "View once messages give you more privacy" |
| `str4e55` | "For added privacy, the recipient can't share, forward, copy, save, or take a screenshot of it." |
| `str4e68` / `str4e5d` / `str4e7b` | варианты по типу: "This is a view once photo/message/video so it's more private" |
| `str4e69` / `str4e6a` / `str4e5c` | "Also, you can't share, forward, copy, save, or take a screenshot of it." |
| `str4e63` / `str4e64` | "View once photo, expired" / "View once photo, opened" (та же схема для видео/аудио/текста) |

Пары строк "expired"/"opened" для каждого типа (изображение, видео, аудио, текст) — видимая пользователю сторона локальной колонки `state` (раздел 5).

---

## 5. Локальное хранение и state machine

### 5.1 Таблица (found, `C199158dT`)

```sql
-- message_view_once_media(message_row_id, state)
SELECT state FROM message_view_once_media WHERE message_row_id = ?     -- GET_VIEW_ONCE_STATE_BY_MESSAGE_ROW_ID_SQL
UPDATE message_view_once_media SET state = ? WHERE message_row_id = ?  -- UPDATE_VIEW_ONCE_SQL
INSERT INTO message_view_once_media (message_row_id, state) VALUES (?, ?)  -- INSERT_VIEW_ONCE_SQL
```

Одна строка на view-once сообщение, независимо от общих таблиц `message` и `message_media` (которые всё так же хранят учёт строки/медиафайла, общий с обычными сообщениями).

### 5.2 Состояния (found значения строк, сопоставление имён частично inferred)

| Переход | Код | Триггер |
|------------|------|---------|
| Строка создана | `A02` (`BDk()` на FMessage, значение при создании) | сообщение отправлено/получено; начальное значение — то, что сообщает FMessage, что согласуется с "0 = не открыто", но именованная константа не найдена |
| Отмечено как открытое | `A03`: `state = 1` | статус сообщения (`B6u()`) достигает **8**, **9** или **10** (коды статуса, связанные с загрузкой/прочтением; точные имена не разрешены) |
| Прочитано без строки | fallback `i = 2` в `A01` | `GET_VIEW_ONCE_STATE...` не возвращает строку; код обрабатывает это как если бы сообщение уже истекло |

Итак, **1** = подтверждённое "открыто" (именованная точка вызова); **2** — fallback-значение для отсутствия записи/истечения срока; начальное значение/"не открыто" существует, но не привязано к литералу в этой сборке.

**2.27.2.2 (found, изменено относительно абзаца выше):** значения теперь закреплены SQL-литералами в `O0l`/`F6Q`/`ERT`:

| Состояние | Значение | Доказательство |
|-------|---------|----------|
| **0** | не открыто | `GET_UNOPENED_VIEW_ONCE_MESSAGES_SQL` (`O0l`, лог `ViewOnceMessageStore/getUnopenedViewOnceMessages`) выбирает `view_once.state = 0 AND message.from_me = 0`; insert (`ERT.A03`) пишет `FOp.BKZ()` от FMessage (обычное int-поле, по умолчанию 0) |
| **1** | открыто | `ERT.A04`: статус `0x8`/`0x9`/`0xa` на сообщении `FOp` вызывает `Cy3(1)` и сохраняет через `UPDATE_VIEW_ONCE_SQL` (`ERT.A01`) |
| **2** | истекло | явная запись, а не только fallback при отсутствии строки: лог `F6Q` `ViewOnceMessageStore/expireMessages/` обходит неоткрытые (`state = 0`) строки, возвращаемые `getExpiredViewOnceMessages` (`timestamp <= ?`, опционально по `sort_id`), и вызывает `Cy3(2)` + `ERT.A01`; строки не-`FOp` тоже получают состояние 2, с логом `updating state of non view-once message`. Значение порога `timestamp` не разрешено. `ERT.A02` по-прежнему откатывается к 2, когда строки нет |

### 5.3 Удаление (found)

Тот же класс `EphemeralUpdateRunnable`, который истекает disappearing-сообщения (тип задачи 0, таблица `message_ephemeral`) и дополнения message-secret (тип задачи 4, таблица `message_add_on`), также запускает задачу типа **3**, логируемую как `ViewOnceMessageStore/getViewOnceMessagesToDelete`:

```sql
SELECT message.* FROM message_view_once_media AS view_once
  JOIN message AS message ON view_once.message_row_id = message._id
  JOIN message_media AS message_media ON message_media.message_row_id = message._id
WHERE message_media.file_size IS NOT NULL
  AND message_media.file_size IS NOT 0
  AND message.from_me = 0
  AND view_once.state IN (1, 2)
LIMIT ?
```
<sub>(упрощённый список колонок; `GET_EXPIRED_VIEW_ONCE_MESSAGES_SQL`)</sub>

Читая буквально: задача целится только на *полученное* view-once медиа (`from_me = 0`), у которого ещё есть файл на диске (`file_size` присутствует и не равно нулю), и чьё состояние — `1` (открыто) или `2` (то же fallback-значение, используемое для "нет строки"/истекло). Задача освобождает локальный медиафайл для строк, подходящих под этот запрос; саму строку сообщения она не удаляет (строка выживает, несёт метку "открыто"/"истекло" из UI, см. 4.5). **Отправленное** view-once медиа (`from_me = 1`) этим запросом не покрывается — это согласуется с тем, что отправитель никогда не может повторно открыть его (4.3), но соответствующая зачистка собственной копии отправителя не найдена; её хранение/удаление — **unknown**.

**Дополнения 2.27.2.2 (found):** класс задачи теперь `F6Q`, и путь удаления содержит больше, чем единственный медиа-запрос выше:

- `getViewOnceMessagesToDelete` запускает два медиа-варианта (один с дополнительным предикатом join `view_once.message_row_id = message._id`) и третий запрос, `GET_VIEW_ONCE_TEXT_TO_CLEAR_SQL`: `state IN (1, 2)`, `from_me = 0`, `message_type = 78` и любое из `text_data`, `translated_text`, строка `mms_thumbnail_metadata` или строка `message_text` всё ещё присутствует. То есть текстовый вариант (тип 78) очищается, а не только медиафайлы. Точное стирание колонок не читалось.
- Постраничный вариант (`ViewOnceMessageStore/getViewOnceMessagesToDeleteInPages`) обходит `message_view_once_media` через `GET_VIEW_ONCE_SCAN_PAGE_LAST_ROW_ID_SQL` (`ERT.A00`); лог-строки `Expiry selection must advance by row ID` / `Expiry continuation requires an account identity` находятся в том же классе.
- Лог задачи `EphemeralUpdateRunnable/deleteViewOnceThumbnails` удаляет из `message_thumbnail` по `message_row_id IN (...)` (`DELETE_VIEW_ONCE_THUMBNAILS_SQL`).
- Переключатель `performJobAction`/`processMessages` явно обрабатывает типы задач **2**, **3** и **4** в прочитанных ветках; тип 3 = view-once, 4 = дополнения message-secret, как раньше. Тип 2 и сопоставление типа 0 в 2.27.2.2 заново не читались.

### 5.4 Жизненный цикл media key / криптографии (связан, не повторяется)

View-once медиа использует обычный медиа-пайплайн от начала до конца — та же таблица `MmsType`, тот же вывод ключей HKDF-80, тот же конверт AES-CBC+HMAC, те же URL загрузки/скачивания; отдельной `MmsType`-строки "view-once" не существует. См. [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) разделы 3-5 по криптографии и раздел 12 этого отчёта по заметкам, специфичным для view-once (assertion "отправитель не может просмотреть", лог-тег удаления миниатюры). Удаляет ли или помечает ли сервер самостоятельно загруженный объект после первого скачивания — **unknown** из этого статического анализа: клиентская гарантия — это удаление локального файла из 5.3, а не наблюдаемый клиентом серверный контракт.

---

## 6. "View once unavailable" / межустройственная сигнализация

### 6.1 Стенза `unavailable[type="view_once"]` (поправка к более ранней заметке исследования)

Более ранняя заметка исследования (2.26.35.2) прослеживала исходящую литеральную пару `view_once`/`true` до метода, логируемого как `AppDataManager/contributeMetaAppData`, и оставляла открытым вопрос, строит ли этот метод полный узел или только дополняет метаданные. В 2.26.41.6 тот же лог-тег (`"AppDataManager/contributeMetaAppData type="`) **не** является производителем `view_once`: он принадлежит другой, не связанной ветке `F6K` (общий построитель узла `<meta>`), которая ставит произвольный атрибут `appdata` для сообщений ботов/дополнений (`FZF.AVN()`). Фактический атрибут `view_once` в этой сборке строится несколькими строками раньше в *том же* методе `F6K`, независимо от этой лог-строки:

```java
if (c08j2.A15(11282) && (i == 42 || i == 43 || i == 82 || i == 78)) {
    EZV.A00(ezv, "view_once", "true");
}
```

**Изменено в 2.27.2.2 (found):** производитель теперь `Eu6` (лог-тег `AppDataManager/contributeMetaAppData type=` в том же методе). Сохранение `view_once`/`true` достигается ровно для четырёх int-типов сообщений `0x2a`, `0x2b`, `0x52`, `0x4e` (42/43/82/78) и **не имеет проверки feature-флага** перед собой; флаг **11282** встречается только в классах таблиц флагов (`smali/X/07U`, `smali/X/0E0`) и не имеет точки вызова в `smali_classes8`. Research archive уже фиксирует то же гейтирование четырьмя int для 2.26.49.6. Соседняя ветка для типа `0x49` сохраняет `share_pn`=`true` вместо этого (не view-once тип). Безусловный гейт — как прочитан в smali; перепроверяет ли 11282 какой-то другой путь, исчерпывающе не искалось, кроме smali-grep по константе.

Приёмная сторона Android (found, 2.27.2.2, из research archive): `X/EuW` читает дочерний `unavailable`, атрибут `type`, и сравнивает его с `sender_drop` (возвращает флаг `0x10000000000000`); литерала `view_once` в нём нет, и он логирует `Received <enc> and <unavailable> in same message stanza` в двух местах. То есть Android-клиент действует по `unavailable[type=sender_drop]`, а не по `unavailable[type=view_once]`; последний остаётся Web-/серверной стензой, как описано ниже. Spot-check Business несёт те же строки (`X/E8M`).

Это выпускает `<meta view_once="true">` как дочерний/атрибут узла `<meta>` исходящей стензы `<message>` (а не дочерний узел `<unavailable type="view_once">`, который описывают заметка исследования и Baileys/whatsmeow). Оба могут быть истинны одновременно: `<meta view_once="true">` — это маркер в собственной стензе отправителя, что это сообщение view-once; `<unavailable type="view_once">` — это *другой* узел, наблюдаемый только на принимающей/Web-стороне, когда шифротекст не был разослан на это устройство. Статический анализ Android APK (у которого здесь нет роли Web/связанного устройства) не может показать, какая сторона собирает этот второй узел; этот отчёт не меняет сделанный ранее вывод средне-высокой уверенности, что он сервер-производный или нормализован сервером из состояния fanout отправителя. Baileys подтверждает приёмную сторону *более специфичным* литералом, чем общий: `src/Socket/messages-recv.js` проверяет `unavailableType === 'view_once_unavailable_fanout'` (наряду с `bot_unavailable_fanout`, `hosted_unavailable_fanout`), чтобы решить, пропускать ли запрос повторной отправки placeholder "по требованию", а `src/Utils/decode-wa-message.js` отдельно сопоставляет простой `attrs.type === 'view_once'` на дочернем узле `<unavailable>`, чтобы установить `isViewOnce`/`StubType.VIEWED_ONCE`. Это два разных пути кода для того, что более ранняя заметка исследования рассматривала как одну строку.

### 6.2 Токены `view_once="read"`/`"write"` (found токен, потребитель не разрешён)

Литералы `view_once_read` и `view_once_write` присутствуют в таблице словаря бинарных стенз Android-клиента (`AbstractC40911lb`, фиксированный список словаря wire-формата, используемый для компактного кодирования токенов) — в той же таблице, что несёт `unavailable`, `enc`, `polltype` и т.д. `decode-wa-message.js` Baileys читает значение `attrs.view_once`, равное `'read'` или `'write'`, на атрибутах уровня `<enc>` и сохраняет его как `fullMessage.viewOnceType`. В совокупности это согласуется с сигналом синхронизации "уже открыто" по собственным устройствам, едущим вместе с конвертом сообщения — предположительно именно так другие связанные устройства пользователя узнают, что view-once контент уже был открыт на одном из устройств — но ни одной точки вызова Android, которая *устанавливает* или *потребляет* этот атрибут, в 2.26.41.6 не найдено; здесь он зафиксирован как найденный wire-токен с неразрешённым потребителем на Android (**unknown**). (2.27.2.2: оба литерала по-прежнему в словаре токенов, теперь `smali_classes2/X/1o7`; `unavailable` по-прежнему однобайтовый токен `0x30` в таблице из 236 записей. Потребитель заново не искался.)

---

## 7. Взаимодействие с disappearing messages

View-once и disappearing messages (TTL сообщения на уровне чата) — независимые, ортогональные флаги, которые могут быть установлены на одном и том же сообщении одновременно:

- Они используют разные локальные таблицы: `message_ephemeral` (disappearing, ключ — `expire_timestamp`) против `message_view_once_media` (view-once, ключ — `state`).
- Оба истекают задачами на *том же* воркере `EphemeralUpdateRunnable` (тип задачи 0 для disappearing, тип задачи 3 для view-once, тип задачи 4 для дополнений message-secret) — общий путь планирования/выполнения, но различное состояние и SQL для каждой функции.
- На уровне proto `ephemeralMessage` — равноправная запись в той же самой общей таблице развёртывания обёрток, что и три обёртки view-once (раздел 2.4): сообщение может быть обёрнуто как `ephemeralMessage{message: viewOnceMessage{message: imageMessage{...}}}` или в обратном порядке вложенности, и рекурсивное развёртывание в `C34748F5r`, и `getFutureProofMessage()` Baileys обходят оба порядка.
- Удаление disappearing-сообщения убирает всё сообщение по истечении TTL чата независимо от того, было ли оно открыто; удаление view-once убирает только *медиафайл* после того, как сообщение было открыто (или попадает в fallback состояния 2), и оставляет строку сообщения (теперь показываемую как "открыто"/"истекло") на месте. Фотография view-once в чате с disappearing messages поэтому дополнительно подчиняется TTL чата сверх собственного правила "одно открытие — затем стирание".

---

## 8. Feature-флаги (id как прочитаны в точках вызова; имена не разрешены)

| ID | Тип | Контролирует |
|----|------|----------|
| **8784** | bool | отправлять view-once медиа только с инлайн-полем (on) против инлайн-поля + legacy-обёртки (off) |
| **11282** | bool | выпускать `<meta view_once="true">` для типов сообщений 42/43/78/82 (2.26.41.6). **Изменено в 2.27.2.2:** больше не упоминается производителем `Eu6`; id сохранился только в таблицах флагов, литерал выпускается безусловно для четырёх типов (6.1) |
| **25572** | bool | удалять поля медиа из цитируемого view-once сообщения (`F43`; 2.27.2.2: `Ep9`, константа `0x63e4` подтверждена) |

2.27.2.2: **8784** (`0x2250`) подтверждён во всех четырёх обработчиках; на него также ссылаются `DjU`, `Emp`, `Emm` (не читались, несвязанное использование не исключено).

(Флаги, управляющие общим медиа-пайплайном — HKDF, загрузка/скачивание, retry — перечислены в [WA_MEDIA_UPLOAD.md](./WA_MEDIA_UPLOAD.md) раздел 16 и не повторяются здесь.)

---

## 9. Baileys (`baron-baileys-v2`, источник прочитан, ничего не тестировалось)

| Тема | Baileys | Android 2.26.41.6 |
|-------|---------|---------------------|
| Маркировка на стороне отправки | всегда оборачивает: `{ viewOnceMessage \| viewOnceMessageV2 \| viewOnceMessageV2Extension: { message } }` в зависимости от опции `viewOnceVersion` (`src/Utils/messages.js`) | оборачивает только когда флаг 8784 выключен; по умолчанию (8784 включён) устанавливает инлайн-поле `viewOnce` прямо на медиа-/текстовом сообщении, без обёртки |
| Обёртка также используется для немедийных сообщений | `viewOnceMessage` дополнительно используется для futureproof-отправки `buttonsMessage`/`templateMessage`/`listMessage`/`interactiveMessage` (`src/Socket/messages-send.js`, `requiresViewOnce`) — не связано с приватностью самоуничтожения | тот же тип обёртки (`BD2`) переиспользуется в общей таблице развёртывания для `botInvokeMessage`, `editedMessage` и др. — та же роль "общего конверта" подтверждена независимо (2.4) |
| Список общего развёртывания | `getFutureProofMessage()` в `message-inspect.js`: `ephemeralMessage`, `viewOnceMessage`, `documentWithCaptionMessage`, `viewOnceMessageV2`, `viewOnceMessageV2Extension`, `editedMessage`, `groupMentionedMessage`, `botInvokeMessage`, ... | `AbstractC33204EdH.A00` (35 записей) — те же имена полей обёрток |
| Обработка приёма `unavailable` | две разные проверки литералов: `attrs.type === 'view_once'` (устанавливает `isViewOnce`) и `unavailableType === 'view_once_unavailable_fanout'` (пропускает повторную отправку placeholder) | только клиентский производитель `<meta view_once>` (6.1); сам узел `<unavailable>` — путь приёма/Web-сторона, здесь не прослежен |
| Токен чтения/записи `view_once` | декодирует `attrs.view_once === 'read' \| 'write'` на атрибутах `<enc>` в `viewOnceType` | токены присутствуют в словаре wire-формата клиента; потребитель на Android не найден (6.2) |
| Аналитика | `WAM/constants.js`: `viewOnceMessagesSent` (16), `viewOnceMessagesReceived` (17), `viewOnceMessagesOpened` (18) | не прослежено в этом отчёте; см. [WA_WAM_ANALYTICS.md](./WA_WAM_ANALYTICS.md) по механизму WAM в целом |
| Блокировка скриншота/forward | не реализовано — Baileys это backend-библиотека без UI, без окна, без меню для ограничения | `FLAG_SECURE` + скрытие пунктов меню (4.1-4.2); невоспроизводимо вне Android UI |
| Локальное удаление после открытия | неприменимо — у Baileys нет постоянной state machine медиа-вьюера; хранение — ответственность вызывающего | `message_view_once_media.state` + задача `EphemeralUpdateRunnable` типа 3 (5.1-5.3) |

---

## 10. Ошибки / подводные камни

| Симптом | Причина | Примечание |
|---------|---------|---------|
| View-once медиа отсутствует при повторном открытии вьюера | нормально: `state` достигло 1 (открыто) или строка отсутствовала (fallback 2), и задача удаления уже освободила файл | не баг; это задуманное поведение "одно открытие — затем стирание" |
| Собственное view-once медиа отправителя никогда не открывается из строки разговора | жёсткое assertion `DYM`: `senders can not view their own media` | по дизайну, не путь ошибки |
| Цитируемый view-once ответ не показывает медиа | `F43` удаляет `mediaKey`/хеши/`directPath` из цитаты, сохраняя только caption/размеры/thumbnail/бит `viewOnce` | ожидаемо; цитирование не может использоваться для повторного извлечения медиа |
| Вьюер view-once изображения/видео пропускает скриншоты на одних сборках, но не на других | `FLAG_SECURE` применяется только через `C1ZB.A0O(i)` (типы 42/43); любая регрессия в этом гейте (например, путь кода, открывающий общий вьюер для view-once элемента без прохождения через гейтируемый вызов) бесшумно снимает защиту | место гейта задокументировано в `MediaViewFragment` около строки 3120 (эта сборка) |
| Связанное устройство показывает view-once сообщение как уже открытое без того, чтобы пользователь открыл его там | возможная межустройственная синхронизация через wire-токены `view_once="read"/"write"` (6.2) | механизм не подтверждён на стороне Android; зафиксирован как unknown |

---

## 11. Ключевые различия

| Это | Не это |
|------|----------|
| Булево поле `viewOnce` на `ImageMessage`/`VideoMessage`/`AudioMessage`/`ExtendedTextMessage` | legacy-обёртка `viewOnceMessage`/`viewOnceMessageV2`/`viewOnceMessageV2Extension` вокруг того же сообщения |
| `viewOnceMessage` (`BD2`), используемый для приватности (самоуничтожение) | тот же тип обёртки `BD2`, переиспользуемый как общий конверт futureproofing для отправки buttons/template/list/interactive (Baileys) и для `botInvokeMessage`/`editedMessage` на Android |
| `message_view_once_media.state` (локальное, на сообщение, отслеживание открытия/истечения) | `message_ephemeral.expire_timestamp` (локальное, на сообщение, TTL чата с disappearing) — независимые таблицы, независимые задачи, один исполнитель |
| `<meta view_once="true">` — классификатор на стороне отправителя в исходящей стензе | `<unavailable type="view_once">` — другой узел, наблюдаемый на приёмной/Web-стороне, когда шифротекст не дошёл до этого устройства |
| `FLAG_SECURE` на окне вьюера (*предотвращение* скриншота/записи) | callback *обнаружения* скриншота — такой механизм не найден |
| Удаление локального *файла* медиа после открытия | удаление *строки* сообщения — строка выживает, помечена "открыто"/"истекло" |
| View-once (медиа стирается после одного открытия) | disappearing messages (всё сообщение удаляется после TTL на уровне чата) — ортогонально, может сочетаться |

---

## 12. Полный поток (фото view-once, чат 1:1)

```
[Sender]
   │ pick photo, mark "view once" in composer
   │ ImageMessage.viewOnce = true          (flag 8784 on: inline only)
   │ upload via normal media pipeline (WA_MEDIA_UPLOAD.md)
   │ type==42 → <meta view_once="true">     (2.26.41.6: also gated by flag 11282; no flag check in 2.27.2.2)
   ▼
[Server]  relays the E2E-encrypted stanza; cannot read viewOnce (it's inside the ciphertext)
   │
   ▼
[Receiver]
   │ decrypt → ImageMessage.viewOnce == true, message type 42 (DdP)
   │ INSERT message_view_once_media(message_row_id, state=<initial>)
   │ thumbnail shown in the conversation row; sender-side row asserts "can not view own media"
   │
   ├── user taps to open ──► MediaViewFragment, C1ZB.A0O(42) == true
   │                          → window.addFlags(FLAG_SECURE)
   │                          → forward/share/save menu items hidden (InterfaceC24513Ahd)
   │                          → status reaches 8/9/10 → state = 1 ("opened")
   │                          → window closed, FLAG_SECURE drops with it
   │
   ▼
[EphemeralUpdateRunnable, job type 3]
   │ SELECT ... FROM message_view_once_media JOIN message_media
   │   WHERE from_me=0 AND file_size IS NOT NULL AND state IN (1,2)
   ▼
local media file deleted; row kept, UI shows "View once photo, opened"
```

---

## 13. Неизвестное

| Пункт | Состояние |
|------|----------|
| Именованные константы для `state` 0 (начальное) и точное значение, общее между 2 (fallback без строки) и "истекло" | 2.26.41.6: только у 1 ("открыто") была именованная точка вызова. 2.27.2.2: 0 = не открыто и 2 = истекло закреплены SQL-литералами и задачей `expireMessages` (5.2); символьные имена констант и порог истечения по-прежнему не разрешены |
| Где применяется `FLAG_SECURE` для view-once в 2.27.2.2 | хелпер `C66572s0` заново не разрешён; в пакетах view-once и медиа-вьюера нет литерала `addFlags`/`FLAG_SECURE` (4.1) |
| Коды статуса 8/9/10, потребляемые `C199158dT.A03` для срабатывания "открыто" | не разрешены до именованных констант |
| Хранение/зачистка **собственной** копии отправленного view-once медиа отправителем | задача удаления целится только на `from_me = 0`; соответствующая зачистка на стороне отправителя не найдена |
| Удаление/пометка на стороне сервера загруженного объекта после первого скачивания | невозможно наблюдать из статического клиентского анализа |
| Построение узла `<unavailable type="view_once">` (клиентский placeholder против построенного сервером) | не разрешено; перенесено из более ранней заметки исследования, здесь заново не разрешено |
| Потребитель на Android wire-токенов `view_once="read"/"write"` | присутствие токена в таблице словаря подтверждено; точка вызова не найдена |
| Применяется ли `FLAG_SECURE` на каждом пути кода, который может показать view-once контент (например, превью уведомлений, виджет, Wear) | проверены только пути `MediaViewFragment` и `ViewOnceViewerActivity` |
