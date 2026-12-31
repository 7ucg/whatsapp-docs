<!-- src-sha1: 75550bd8a1f771ac44f6313b1849987b0207ab42 -->
# WhatsApp ملصقات (Stickers) — تقرير RE كامل
**الإصدار:** 2.26.41.6 | **التاريخ:** 2026-11-01
**النطاق:** بروتوكول `Message.StickerMessage` (بيانات تعريفية للصورة/Lottie، أعلام الصورة الرمزية/الذكاء الاصطناعي/المميّز، `emojis`، `accessibilityLabel`)، ملصقات صوتية مضمَّنة (`StickerMessage.audioMessage`)، أغلفة عامة `lottieStickerMessage` / `audioStickerMessage`، `stickerPackMessage` (مشاركة حِزم الملصقات)، التخزين المحلي لحِزم الملصقات وصيغة `.was`/Lottie ZIP، `stickerSyncRmrMessage` (مؤكَّد غيابه)، نوايا (intents) حِزم الملصقات من جهات خارجية وعقد موفِّر المحتوى، موفِّر `sticker_pack_submission`، توليد ملصقات بالذكاء الاصطناعي (مسار الموفِّر ومسار GraphQL)، بحث الملصقات المحلي، أعلام الميزات؛ تشفير الوسائط لا يُكرَّر هنا (انظر [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md))

---

## 1. نظرة عامة

"الملصق" (sticker) على أندرويد هو أحد عدة أنواع رسائل سلكية (wire message) إضافةً إلى نظام فرعي كبير في التطبيق من الطرف الأول (متجر، عناصر مستخدَمة مؤخرًا محليًا، بحث، توليد بالذكاء الاصطناعي) وسطح تكامل عام لأطراف ثالثة (نوايا + موفِّرو محتوى). كل بايتات الوسائط (صورة الملصق، أرشيف ZIP للحزمة، الصور المصغّرة) تمر عبر خط أنابيب الوسائط المشفَّر نفسه كأي مرفق آخر — انظر [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) القسم 3 لصفوف `MmsType` (`sticker`، `sticker-pack`، `thumbnail-sticker-pack`، `newsletter-sticker`، `newsletter-sticker-pack`).

| الكيان | حقل `Message` | نوع الحقل السلكي | الدور |
|--------|------------------|-----------|------|
| ملصق مفرد | `stickerMessage` | **26**، `StickerMessage` (`C30611DTf`؛ 2.27.2.2: `C0249DAn`) | صورة/رسم متحرك مُرسَل ضمن محادثة |
| ملصق صوتي (مضمَّن) | `StickerMessage.audioMessage` | **26** ضمن `StickerMessage`، `oneof audio` → `AudioMessage` | مقطع صوتي قصير مرفق بإرسال ملصق |
| غلاف Lottie | `lottieStickerMessage` | **74**، `FutureProofMessage` (`BD2`؛ 2.27.2.2: `C0243DAf`) | غلاف عام، يُفهم من الاسم أنه مخصّص لحمولة Lottie؛ المحتوى المتداخل غير محلول |
| غلاف الملصق الصوتي | `audioStickerMessage` | **134**، `FutureProofMessage` (`BD2`؛ 2.27.2.2: `C0243DAf`) | نفس نمط الغلاف العام، جديد في 2.26.41.6؛ ما زال موجودًا، وما زال `FutureProofMessage{ message }` مجرَّدًا في 2.27.2.2؛ المحتوى المتداخل غير محلول |
| غلاف حزمة الملصقات الصوتية | `audioStickerPackMessage` | **142**، `FutureProofMessage` (`C0243DAf`) | (2.27.2.2) غلاف شقيق، ظهر أول مرة في استخراج 2.26.48.10 (غائب في 2.26.47.6)، دون تغيير في 2.27.2.2؛ المحتوى المتداخل غير محلول، والمعنى مُستنتَج من الاسم |
| حزمة ملصقات | `stickerPackMessage` | **86**، `StickerPackMessage` (`C30610DTe`؛ 2.27.2.2: `DAX`) | مشاركة/تثبيت حزمة (أرشيف ZIP من الملصقات) |
| طلب مزامنة الملصقات | `stickerSyncRmrMessage` | **47** (إصدارات أقدم) | **غائب** من بروتوكول `Message` في 2.26.41.6 وما زال غائبًا في 2.27.2.2 (انظر القسم 6) |
| تفاعل ملصق على الحالة | `statusStickerInteractionMessage` | **110**، `StatusStickerInteractionMessage` (`C30560DRg`؛ 2.27.2.2: `D76`: ‏`key` 1، `stickerKey` 2، `type` 3) | ملصق تفاعل على منشور حالة؛ خارج النطاق هنا باستثناء هذه الإشارة |
| إضافة حزمة من طرف ثالث | نية (`Intent`) أندرويد | `com.whatsapp.intent.action.ENABLE_STICKER_PACK` | تطلب تطبيق خارجي من واتساب استيراد حزمة يستضيفها هو |
| إرسال من طرف ثالث | نية (`Intent`) أندرويد | `com.whatsapp.intent.action.SEND_STICKER` | يسلِّم تطبيق خارجي ملصق WebP مفرد إلى منتقي واتساب |
| عقد محتوى الحزمة | `ContentProvider` (موفِّر التطبيق الخارجي نفسه) | `content://<authority>/metadata`، `/stickers`، `/stickers_asset` | كيفية قراءة واتساب لحزمة من طرف ثالث |
| توليد ملصقات بالذكاء الاصطناعي | `ContentProvider` (موفِّر واتساب نفسه) | `content://com.whatsapp.provider.sticker_command/generate` (2.26.41.6) | إنشاء ملصقات بالذكاء الاصطناعي ضمن التطبيق، يُستهلَك عبر استدعاءات موفِّر المحتوى، وليس رسالة محادثة. **تغيّر في 2.27.2.2:** مسار `generate` اختفى من الموفِّر؛ التوليد صار عبر مسار GraphQL (القسم 8) |
| موفِّر تقديم الحزم | `ContentProvider` (موفِّر واتساب نفسه) | `content://com.whatsapp.provider.sticker_pack_submission` (`exported="true"`) | (2.27.2.2) تصدير للقراءة فقط للحزم المحفوظة محليًا إلى مُستدعٍ موثوق، انظر القسم 7.7 |

تتبع المستويات `IMPORTANT.md`: **found** = مقروء مباشرة في الشيفرة المفكوكة/السلاسل النصية/البيان (manifest)، **inferred** = مُستنتَج من بنية الشيفرة، **unknown** = غير محلول. كل الأدلة هنا ثابتة (استاتيكية، تحليل ملف APK المفكوك + البيان)؛ لم يُسجَّل شيء عبر الشبكة.

**إعادة التحقق في 2.27.2.2 (ثابتة، شجرة apktool للتطبيق العادي مع المخطط المستخرَج؛ تطبيق Business فُحص عبر البيان فقط):** بروتوكولات السلك لـ `StickerMessage` و`StickerPackMessage` (الخارجي) دون تغيير؛ الجديد أو المصحَّح: `Sticker` المتداخل في الحزمة فيه `audio` (8) ولا يوجد `premium` (7) مُصدَر، وجداول قاعدة بيانات الحزمة أضافت أعمدة صوتية، والملصقات الصوتية تصل إلى الحزم وحزم الأطراف الثالثة (القسم 3.1)، و`sticker_command` فقد مساراته `generate`/`availability`/`image` وتدفق الذكاء الاصطناعي صار GraphQL (القسمان 7.6، 8)، وموفِّر جديد `sticker_pack_submission` (7.7)، وبوابات المُستدعي الموثوق (7.4، 7.6)، والأعلام 13081/22198/13711 لم يبقَ لها مواضع استدعاء (7.3، 11)، وحساب سقف الأصول صُحِّح (7.3). ترويسة الإصدار/التاريخ تُركت عمدًا على 2.26.41.6: الأقسام 9 و10 و12 و13 لم يُعاد التحقق منها من البداية إلى النهاية. معرِّفات الأصناف المذكورة دون وسم إصدار هي معرِّفات 2.26.41.6 التي تبدَّلت.

---

## 2. `Message.StickerMessage` (الحقل 26)

### 2.1 الحقول (found، `C30611DTf`؛ 2.27.2.2: `C0249DAn`، مجموعة الحقول مطابقة)

| الحقل | # | النوع | الاستخدام |
|-------|---|------|----------|
| `url` | 1 | string | رابط كامل قديم (legacy) |
| `fileSha256` | 2 | bytes | بصمة النص الصِّرف |
| `fileEncSha256` | 3 | bytes | بصمة النص المشفَّر+MAC، وهي أيضًا بصمة مسار الرفع |
| `mediaKey` | 4 | bytes | مفتاح 32 بايت، معلومة HKDF هي `WhatsApp Image Keys` (خط أنابيب الوسائط، لا يُكرَّر هنا) |
| `mimetype` | 5 | string | `image/webp` للملصقات العادية |
| `height` / `width` | 6 / 7 | uint32 | أبعاد البكسل |
| `directPath` | 8 | string | مسار التنزيل |
| `fileLength` | 9 | uint64 | طول النص المشفَّر |
| `mediaKeyTimestamp` | 10 | int64 | بالثواني |
| `firstFrameLength` / `firstFrameSidecar` | 11 / 12 | uint32 / bytes | بيانات جانبية (sidecar) للإطار الأول من الرسم المتحرك (انظر [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) القسم 7) |
| `isAnimated` | 13 | bool | WebP متحرك |
| `pngThumbnail` | 16 | bytes | صورة مصغّرة مضمَّنة |
| `contextInfo` | 17 | `ContextInfo` | بيانات الاقتباس/الرد/الإعلان |
| `stickerSentTs` | 18 | int64 | وقت الإرسال |
| `isAvatar` | 19 | bool | ملصق صورة رمزية (avatar) |
| `isAiSticker` | 20 | bool | ملصق مولَّد بالذكاء الاصطناعي |
| `isLottie` | 21 | bool | حمولة الملصق هي رسم متحرك Lottie، لا WebP عادي (انظر القسم 4) |
| `accessibilityLabel` | 22 | string | نص قارئ الشاشة |
| `premium` | 24 | int32 | غير محلول (لم يُعثر على مستهلِك في 2.26.41.6؛ موجود دون تغيير في مخطط 2.27.2.2، ولم يُكرَّر البحث عن المستهلِك) |
| `emojis` | 25 | string | **استخدام found**: علامة بحث محلية، انظر القسم 9 |
| `audioMessage` | 26 | `AudioMessage` (`oneof audio`) | مقطع ملصق صوتي مضمَّن، انظر القسم 3 |

أُعيد التحقق في 2.27.2.2: الحقول الاثنان والعشرون كلها وأرقامها وأنواعها دون تغيير (المخطط المستخرَج `Tools/proto-extractor/research/2.27.2.2`، و`StickerMessage` ليس بين الأصناف السبعة والثلاثين المتغيّرة في فرق 2.26.49.6 إلى 2.27.2.2؛ و`audio` ما زال `oneof` عند 26، وهو الآن `DAO`). ثغرات في ترقيم الحقول 14، 15، 23: لا يوجد حقل معرَّف؛ استخدامها السابق غير معروف. هذا يصحِّح ملاحظة المادة المصدرية `Messages/stickerMessage`، التي تسرد `emojis` (25) كآخر حقل ولا تتضمن الحقل 26 (`audioMessage`) على الإطلاق — تأكَّد وجوده في `C30611DTf` في 2.26.41.6 (`AUDIO_MESSAGE_FIELD_NUMBER = 26`؛ 2.27.2.2: التخطيط نفسه) ويطابق كتلة `oneof audio` في بروتوكول `baron-baileys-v2` الحالي.

### 2.2 تصنيف سلسلة نوع الرسالة (found)

سلاسل الأنواع المرصودة المرتبطة بإرسال `StickerMessage`/`StickerPackMessage`، مُجمَّعة من إرسال التحليلات (`C21880sC`؛ 2.27.2.2: السلاسل الست كلها أُعيد العثور عليها كحرفيات في `X/0zJ`، `X/BHh`، `X/Cn1`، `X/DQB`، ومعرِّفات الأصناف غير مُقابَلة واحدًا لواحد) ومُساعد نوع الملصق: `sticker`، `avatar_sticker`، `genai_sticker`، `1p_sticker`، `user_created_sticker`، `sticker_pack`. تأتي `avatar_sticker` و`genai_sticker` من `isAvatar`/`isAiSticker`؛ وتتوافق `1p_sticker` و`user_created_sticker` مع تعداد `StickerPackOrigin` (القسم 5) لكن الدالة الدقيقة التي تحدد الاختيار بين `sticker` و`1p_sticker` و`user_created_sticker` لم تُحدَّد في هذا التمرير (أسبقية غير معروفة). تتحقق Baileys (`messages-send.js`) من `isLottie` قبل `isAvatar` عند استنتاج هذه السلسلة من جانب العميل؛ لم يُؤكَّد إن كان أندرويد يفعل الأمر نفسه.

### 2.3 `emojis` و`accessibilityLabel` (found، تمت ترقيتها من المادة المصدرية الأولية)

- `emojis` (25): يستهلكها `EmojiGroupMapper`/`StickerSearchManager` كسلسلة علامة بحث محلية — يؤكد غرضها بما يتجاوز اسم الحقل (القسم 9). لا يُستعلَم عنها من الخادم.
- يبلغ الحد الأقصى لكل من `accessibilityLabel` على *ملصق مُرسَل* و`sticker_accessibility_text` على *ملصق حزمة من طرف ثالث* (`StickerContentProviderFetcher`، القسم 8) **125** حرفًا للملصق الثابت و**250** حرفًا للمتحرك (`ThirdPartyStickerFetcher`، الأعداد الحرفية 125/250؛ 2.27.2.2: ما زالت `0x7d`/`0xfa` في `X/H4U`؛ يعرض JADX فرع 125 خطأً كحقل غير ذي صلة `C30628DTw.SPLIT_PAYMENT_MESSAGE_FIELD_NUMBER` لأن ذلك الحقل يحمل أيضًا القيمة 125 — وهو أثر ناتج عن فاكّ التفكيك (decompiler)، والقيمة العددية نفسها مقروءة مباشرة من الشيفرة الثنائية (bytecode)).
- تضيف حزم الأطراف الثالثة سقفًا لعدد الإيموجي لكل ملصق هو **3** (`X/H4U`، و`array-length > 3` يعطي `emoji count exceed limit, sticker name:`؛ found في 2.27.2.2، ولم يُسجَّل لـ 2.26.41.6).

---

## 3. الملصقات الصوتية: `StickerMessage.audioMessage` و`audioStickerMessage` (134)

آليتان منفصلتان، كلاهما found، لا يجب الخلط بينهما:

| الآلية | الحقل | الدليل |
|-----------|-------|----------|
| مقطع مضمَّن | `StickerMessage.audioMessage` (26، `oneof audio`) | موجود في `C30611DTf`؛ يطابق `WAProto.proto` في `baron-baileys-v2` تمامًا (`oneof audio { Message.AudioMessage audioMessage = 26; }`) |
| غلاف مستقل | `Message.audioStickerMessage` (134، `FutureProofMessage`/`BD2`) | حقل جديد في `C30628DTw` لإصدار 2.26.41.6، غير موجود في مادة `Messages/` المصدرية الأولية؛ نفس نمط الغلاف العام لـ `lottieStickerMessage` (القسم 1)، المحتوى المتداخل غير معروف. 2.27.2.2: ما زال الحقل 134 في `Message` (‏`C0260DAz`)، إضافةً إلى الشقيق الجديد `audioStickerPackMessage` (142، منذ 2.26.48.10) |

تؤكد حزمة الدعم من جانب العميل `com.whatsapp.stickers.sound` وجود ميزة تأليف "ملصق صوتي": `StickerOpusEncoder` (‏`nativeEncode(short[] pcm, String outPath)‏`، ترميز Opus أصلي (native) لمقطع مسجَّل) و`SoundStickerAudioDownloader` (يضمن جلب الصوت المرفق قبل التشغيل، ويوجِّهه عبر خط أنابيب الوسائط العادي). هذا يتوافق مع تضمين مذكرة صوتية قصيرة عبر الحقل 26 بدلًا من (أو إلى جانب) الغلاف الأحدث في الحقل 134.

### 3.1 الملصقات الصوتية في الحزم وحزم الأطراف الثالثة (2.27.2.2، found)

ميزة الصوت تصل الآن إلى مسار الحزم أيضًا؛ لا شيء من هذا موجود في توثيق 2.26.41.6 (الوجود السابق غير معروف، لذا لا يُدَّعى أنه جديد في 2.27.2.2):

| الموضع | الحقيقة |
|-------|------|
| `StickerPackMessage.Sticker` (‏`D9V`) | الحقل **8** `audio` (‏`D86`: ‏`fileName` **1** string، `fileSha256` **2** bytes، `mimetype` **3** string، `waveform` **4** bytes). موجود منذ استخراج 2.26.48.10، وغائب في 2.26.47.6 وفي استخراج 2.26.41.6 |
| قاعدة البيانات المحلية `message_sticker_pack_stickers` | أعمدة إضافية `audio_file_name`، `audio_file_sha256`، `audio_mimetype`، `audio_waveform` (القسم 5.2)؛ استعلام القراءة يختار `audio_file_name IS NOT NULL AS has_audio` |
| استخراج ZIP للحزمة | `X/FVy` (‏`StickerPackZipEntrySaver/saveSound`) يكتب مُدخَلات الصوت إلى `pack_sound*.tmp`؛ يُقرأ صوت مفرد حتى 1,000,000 بايت (`0xf4240`)، وموازنة الصوت هي `0xf6240` (1,008,192) بايت لكل ملف صوت متوقَّع، وسقف المُدخَلات يصبح 65 + عدد ملفات الصوت المتوقَّعة؛ سلاسل السجل `sounds over their budget` / `stickers over their budget` (القسم 4.3) |
| مؤشِّر `/stickers/<id>` لطرف ثالث | عمود اختياري `sticker_sound_file_name` (‏`X/H4U`)؛ يُعيد `AddThirdPartyStickerPackActivity` الرسالة `validation_error=sticker sound rejected` عند رفض صوت؛ سجل `ThirdPartyStickerManager/.../failed to keep third party sticker sounds` |
| التأليف | `StickerOpusEncoder` موجود في `com.whatsapp.stickers.sound.creation`؛ و`EditedStickerSound` و`StickerInfoSound` موجودان أيضًا |

مصدر مجموعة أسماء الصوت المتوقَّعة الممرَّرة إلى `FVy` غير محلول (inferred: ‏`audio.fileName` لكل ملصق من بيانات الحزمة الوصفية).

---

## 4. صيغ ملفات الملصقات

### 4.1 WebP الثابت والمتحرك (found)

`mimetype = image/webp`؛ يُشير `isAnimated` إلى WebP متحرك. يمر فك الترميز عبر libwebp المعزولة (sandboxed) في `libstatic-webp.so` (انظر [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) القسم 15).

### 4.2 ملصقات Lottie — وعاء ZIP بصيغة `.was` (found، `LottieStickerZipEntrySaver` / `C161836tL`؛ 2.27.2.2: سلاسل السجل في `X/Fli`، `X/Fm3`، `X/H2u`، وأسماء المُدخَلات الأربعة كلها أُعيد العثور عليها في `X/H2u`)

عند ضبط `isLottie`، لا يكون ملف الوسائط للملصق WebP: بل هو أرشيف ZIP، يُحفَظ ويُقرَأ عبر `LottieStickerZipEntrySaver`، ويجب أن يحتوي على:

| المُدخَل | الدور |
|-------|------|
| `animation/animation.json` | ملف JSON لرسم Lottie المتحرك (bodymovin)، الأساسي |
| `animation/animation.json.trust_token` | رمز ثقة/توقيع مرافق لملف JSON |
| `animation/animation_secondary.json` + `.trust_token` | متغيّر رسم متحرك ثانوي اختياري |

يضيف مُستخرِج (extractor) عام على مستوى الحزمة (`C161826tK`؛ 2.27.2.2: ‏`X/Fm2`، وسلاسل الامتدادات `webp`/`png`/`was` أُعيد العثور عليها فيه؛ علامة السجل (log tag) `StickerPackZipEntrySaver`، اسم الصنف الأساسي `SafeZipEntrySaver`) قائمة سماح لامتدادات الملفات المُستخرَجة تشمل `png`، `webp`، و`was` — أي أن امتداد الملف العام `.was` (اختصار "WhatsApp Animated Sticker") هو العلامة على القرص/في مُدخَل ZIP لهذا الوعاء الخاص بـ Lottie، ويُفحَص مقابل نوع MIME المُعلَن (`application/was`) عبر مُستكشِف محتوى (content sniffer) قبل القبول.

### 4.3 حدود استخراج أرشيف ZIP للحزمة (found، باني `C161826tK`؛ 2.27.2.2: باني `X/Fm2`، القيم دون تغيير)

| الحد | القيمة |
|-------|-------|
| الحد الأقصى للمُدخَلات لكل حزمة ZIP | **65** (مُبرمَج ثابتًا؛ 2.27.2.2: ‏`0x41` في `X/Fm2`، ويرفعه `X/FVy` بعدد ملفات الصوت المتوقَّعة، القسم 3.1) |
| الحد الأقصى للبايتات لكل مُدخَل | رمز قاموس (معرِّف العلم **1900** = `0x76c`، بالكيلوبايت) × 1024 (2.27.2.2: القيمة الافتراضية المُترجَمة **1024** كيلوبايت، found في خريطة القيم الافتراضية `X/07U`، أي نحو 1 ميبيبايت لكل مُدخَل ونحو 65 ميبيبايت إجمالًا افتراضيًا؛ قيمة الخادم غير معروفة) |
| الحد الأقصى الإجمالي للبايتات لكل حزمة | نفس الرمز × 1024 × 65 |
| عبور المسار (Path traversal) | يُحوَّل كل مسار هدف لمُدخَل إلى صيغته القانونية (canonicalize) ويجب أن يُحلَّ ضمن مجلد الحزمة الخاص بها ("Zip entry is attempting to save outside of current directory") قبل كتابة أي بايت — حماية من نوع zip-slip |
| مُدخَل مرفوض | يُحذَف بعد فشل استكشاف نوع المحتوى، مُسجَّل كـ `StickerPackZipEntrySaver/file in zip is not valid` |

هذا يُثبِّت ويوسِّع ملاحظة مادة `Messages/stickerPackMessage` المصدرية الأولية (التي استشهدت ب‍ "استخراج ZIP وتحقق من الملفات" و"تحقق أن ملفات الملصقات تقع داخل حدود أرشيف ZIP المستخرَج" من 2.26.34.4 فقط عبر إشارة سجل، دون الحدود الفعلية).

---

## 5. `Message.StickerPackMessage` (الحقل 86)

### 5.1 الحقول (found، `C30610DTe`؛ 2.27.2.2: `DAX`) — الحقول الخارجية 1-22 تطابق المادة المصدرية الأولية و`baron-baileys-v2`؛ و`Sticker` المتداخل يختلف (أدناه)

| الحقل | # | النوع |
|-------|---|------|
| `stickerPackId` | 1 | string |
| `name` | 2 | string |
| `publisher` | 3 | string |
| `stickers` | 4 | repeated `Sticker` |
| `fileLength` / `fileSha256` / `fileEncSha256` / `mediaKey` / `directPath` / `mediaKeyTimestamp` | 5، 6، 7، 8، 9، 13 | إشارة وسائط أرشيف ZIP للحزمة (`MmsType` `sticker-pack`، معلومة HKDF هي `WhatsApp Sticker Pack Keys`) |
| `caption` | 10 | string |
| `contextInfo` | 11 | `ContextInfo` |
| `packDescription` | 12 | string |
| `trayIconFileName` | 14 | string |
| `thumbnailDirectPath` / `thumbnailSha256` / `thumbnailEncSha256` / `thumbnailHeight` / `thumbnailWidth` | 15–19 | الصورة المصغّرة للحزمة (`MmsType` `thumbnail-sticker-pack`) |
| `imageDataHash` | 20 | string |
| `stickerPackSize` | 21 | uint64 |
| `stickerPackOrigin` | 22 | تعداد (enum) `StickerPackOrigin` |

`Sticker` المتداخل (توثيق 2.26.41.6): `fileName` (1)، `isAnimated` (2)، `emojis` (3، مكرَّر)، `accessibilityLabel` (4)، `isLottie` (5)، `mimetype` (6)، `premium` (7).

مصحَّح لـ 2.27.2.2 (found، المخطط المستخرَج `D9V`): ‏`fileName` (**1**)، `isAnimated` (**2**)، `emojis` (**3**، string مكرَّر)، `accessibilityLabel` (**4**)، `isLottie` (**5**)، `mimetype` (**6**)، **`audio` (8، ‏`D86`)**؛ **لا يوجد الحقل 7 `premium`** مُصدَرًا (وهو غائب أيضًا من استخراجَي 2.26.41.6 و2.26.49.6، فصف `premium` (7) السابق جاء من المادة المصدرية الأولية للدماغ (research archive) لا من الاستخراج؛ وهل الحقل 7 غير مستخدَم فعلًا أم أنه غير مُصدَر من المستخرِج فقط غير معروف). `audio` (‏`D86`): ‏`fileName` **1**، `fileSha256` **2**، `mimetype` **3**، `waveform` **4** (القسم 3.1). حقول `StickerPackMessage` الخارجية 1-22 دون تغيير في 2.27.2.2.

`StickerPackOrigin`: `FIRST_PARTY` = 0، `THIRD_PARTY` = 1، `USER_CREATED` = 2 (قيم التعداد لا يُصدرها استخراج 2.27.2.2، الذي يُركِّب `UNSET` فقط؛ وتبقى القيم من توثيق 2.26.41.6، وأشكال السلاسل `first_party`/`third_party`/`user_created` أُعيد العثور عليها في `X/FVy`).

### 5.2 التخزين المحلي (found، `AbstractC149676Ty.java`، `C1888782f.java`، `C0R5.java`؛ 2.27.2.2: ‏`X/0YA`، `X/0Y9`، القارئ `X/DJL`)

| الجدول | الأعمدة |
|-------|---------|
| `message_sticker_pack` | `message_row_id`، `sticker_pack_id`، `pack_name`، `pack_description`، `publisher`، `tray_icon_file_name`، `image_data_hash`، `sticker_pack_size`، `sticker_pack_origin`؛ مُفهرَس على `pack_name` و`publisher` |
| `message_sticker_pack_stickers` | `_id`، `message_row_id`، `file_name`، `is_animated`، `emojis`، `accessibility_label`، `is_lottie`، `mimetype`؛ **تغيّر في 2.27.2.2:** إضافةً إلى `audio_file_name`، `audio_file_sha256`، `audio_mimetype`، `audio_waveform`؛ الفهرس `sticker_pack_stickers_message_row_id_index` على `message_row_id` |

يطبِّق قارئ 2.27.2.2 (‏`GET_MESSAGE_STICKER_PACK_STICKERS`) الجملة `ORDER BY _id LIMIT ?` ويسجِّل `sticker-pack-stickers-truncated-on-read` عندما تحوي الحزمة صفوفًا أكثر من الحد؛ ومصدر الحد قراءة إعدادات (غير محلول). أعمدة `message_sticker_pack` وفهرساه (`pack_name`، `publisher`) دون تغيير. هذا يحل محل إشارة المادة المصدرية الأولية لإصدار 2.26.34.4 (`StickerPackMessageMapper` / `message_sticker_pack`، المُستشهَد بها فقط عبر سلسلة سجل) بقائمة أعمدة إصدار 2.26.41.6 الملموسة.

---

## 6. `stickerSyncRmrMessage` — مؤكَّد غيابه في 2.26.41.6 و2.27.2.2

الحقل 47 (`StickerSyncRMRMessage`: `filehash` سلسلة مكرَّرة، `rmrSource` سلسلة، `requestTimestamp` int64) **لا** يظهر في `C30628DTw` (حاوية `Message`) لإصدار 2.26.41.6: لا يوجد رقم حقل 47 يرتبط به، ولا يوجد أي صنف أو سلسلة نصية تحتوي `StickerSyncRMR`/`stickerSyncRmr` في أي مكان في الشجرة المفكوكة. هذا يطابق ويوسِّع ملاحظة المادة المصدرية الأولية نفسها التي أشارت إلى أن الحقل كان غائبًا فعليًا منذ 2.26.36.1 — إنه لا يزال غائبًا بعد خمسة إصدارات. وفقًا لعقد الأدلة فهذا **غياب مرصود**، لا إزالة مؤكَّدة: ما إذا كان قد أُعيدت تسميته أو نُقل إلى بروتوكول مختلف أو أُسقط كليًا أمر غير معروف. أُعيد الفحص في 2.27.2.2: ‏`Message` (‏`C0260DAz`) لا يحوي الحقل 47 (الجاران 46/48 على مستوى Message هما `reactionMessage`/`interactiveResponseMessage`)، والأمر `rg -i stickerSyncRmr` على شجرة smali للتطبيق العادي لا يُعيد شيئًا. ما زال غائبًا.

لا يزال يوجد جدول مُفتَرَس بـ `filehash`، لكن لغرض غير ذي صلة: يتابع `RecentStickerDBStorage` (`C6VB`، `C17460jr`، `C6V8`) الملصقات المُرسَلة/المُستقبَلة محليًا بحسب بصمة الملف من أجل درج "المستخدَم مؤخرًا" — هذا تدوين محلي، وليس رسالة المزامنة السلكية، ويجب ألا يُخلَط به.

---

## 7. واجهة برمجية لحزم ملصقات من طرف ثالث

هذا سطح تكامل عام، موثَّق بالعُرف (أسرة الصلاحية `com.whatsapp.sticker.READ`)؛ كل ما يلي found في `AndroidManifest.xml` والأصناف الداعمة. أُعيد التحقق في 2.27.2.2 (البيان وsmali): الصلاحية، ومكوِّنا إضافة الحزمة، ونشاط `SEND_STICKER`، وموفِّر القائمة البيضاء، ومضيف `whatsapp://stickerpack` دون تغيير؛ ومعرِّفات الأصناف الداعمة تبدَّلت (تُحَلّ في كل قسم فرعي).

### 7.1 سطح البيان (Manifest)

| المكوِّن | الإعلان |
|-----------|-------------|
| الصلاحية | `com.whatsapp.sticker.READ` — مطلوبة كـ `android:readPermission` على موفِّر المحتوى الخاص بتطبيق الطرف الثالث نفسه قبل أن يستعلم واتساب عنه |
| نشاط إضافة حزمة | `com.whatsapp.stickers.ui.thirdpartystickers.AddThirdPartyStickerPackActivity`، `exported="true"`، مُرشِّح نية (intent-filter) `action com.whatsapp.intent.action.ENABLE_STICKER_PACK` + `category DEFAULT` |
| اسم مُستعار قديم لإضافة حزمة | `activity-alias` بـ `com.whatsapp.stickers.thirdpartystickers.AddThirdPartyStickerPackActivity` → يشير إلى الهدف نفسه (مُحتفَظ به للتطبيقات المبنيَّة ضد اسم الحزمة قبل إعادة الهيكلة) |
| نشاط إرسال ملصق مفرد | `com.whatsapp.stickers.command.send.SendStickerCommandActivity`، `exported="true"`، مُرشِّح نية `action com.whatsapp.intent.action.SEND_STICKER` + `category DEFAULT` + `data mimeType="image/webp"` |
| موفِّر فحص القائمة البيضاء | `com.whatsapp.provider.sticker_whitelist_check` → `WhitelistPackQueryContentProvider`، `exported="true"` |
| موفِّر تقديم الحزم (2.27.2.2) | `com.whatsapp.provider.sticker_pack_submission` → `com.whatsapp.stickers.submission.StickerPackSubmissionProvider`، `exported="true"`، دون صلاحية في البيان؛ مُقيَّد بالمُستدعي الموثوق في الشيفرة، انظر القسم 7.7 |
| رابط عميق (deep link) | `whatsapp://stickerpack` (`<data android:host="stickerpack" android:scheme="whatsapp"/>`)؛ النشاط الهدف/التوجيه لهذا المضيف المحدَّد لم يُحدَّد في هذا التمرير (unknown) |

### 7.2 عقد نية `ENABLE_STICKER_PACK` (found، `AddThirdPartyStickerPackActivity`)

بيانات الطلب (`String`): `sticker_pack_id`، `sticker_pack_authority`، `sticker_pack_name`.

التحقق قبل جلب أي شيء:
1. يجب أن تكون `getCallingActivity()` غير فارغة (يجب أن تأتي النية من `startActivityForResult`، لا من بث شبيه بالإعلان المفرد).
2. يجب أن تُحلَّ `PackageManager.resolveContentProvider(sticker_pack_authority, …)` إلى موفِّر.
3. يجب أن تطابق حزمة الموفِّر المُحلَّل حزمة النشاط المُستدعي — **لا يمكن لتطبيق أن يضمن سلطات (authorities) لا يملكها هو نفسه**.

بيانات النتيجة في النية (`Intent`) المُعادة (أحدها): `add_successful=true`، `already_added=true`، `validation_error=<string>`، أو `user_cancelled=true` (رفض المستخدِم مربع حوار الإضافة؛ 2.27.2.2: المفتاح الحرفي هو السلسلة `user_cancelled`، وصيغة `CancelReason.USER_CANCELLED` السابقة كانت تسمية من فاكّ التفكيك). نص `validation_error` جديد في 2.27.2.2: ‏`sticker sound rejected` (القسم 3.1). خطوات التحقق الثلاث أعلاه والسلاسل `cannot find the provider for authority: `، `does not own authority: `، `the calling activity package is null` أُعيد العثور عليها في `AddThirdPartyStickerPackActivity` (2.27.2.2).

### 7.3 عقد موفِّر محتوى الحزمة (found، `StickerContentProviderFetcher`/`C179697lN`، `C175327dG`؛ 2.27.2.2: جلب البيانات الوصفية في `X/H2A`، وجلب الملصقات في `X/H4U`)

يقرأ واتساب حزمة من طرف ثالث باستعلام موفِّر *التطبيق المُستدعي نفسه* عند السلطة (authority) المُعطاة، محميًا بشرط `readPermission == "com.whatsapp.sticker.READ"` على ذلك الموفِّر:

| الرابط (URI) | الأعمدة المُعادة |
|-----|-------------------|
| `content://<authority>/metadata/<identifier>` | `sticker_pack_identifier`، `sticker_pack_name`، `sticker_pack_publisher`، `sticker_pack_icon`، `android_play_store_link`، `ios_app_download_link`، `image_data_version`، `whatsapp_will_not_cache_stickers`، `animated_sticker_pack` |
| `content://<authority>/stickers/<identifier>` | `sticker_file_name`، `sticker_emoji`، `sticker_accessibility_text`؛ 2.27.2.2: إضافةً إلى `sticker_sound_file_name` اختياري (القسم 3.1) |
| `content://<authority>/stickers_asset/<identifier>/<filename>` | تيار (stream) قابل للفتح (أيقونة الدرج أو ملف ملصق مفرد) |

التحقق الموجود في الجالب (fetcher): يُرفَض `authority`/`identifier` عند احتوائهما أحرفًا غير صالحة؛ `identifier` ≤ 128 حرفًا؛ يجب أن يُكرِّر `sticker_pack_identifier` المُعاد المعرِّف المطلوب؛ اسم ملف `sticker_pack_icon` ≤ 128 حرفًا؛ يجب أن يحتوي `android_play_store_link` على `play.google.com`، ويجب أن يحتوي `ios_app_download_link` على `itunes.apple.com` أو `apps.apple.com`؛ `publisher`/`name` غير فارغين و≤ 128 حرفًا؛ معرِّف `tray` غير فارغ؛ يجب أن يقع عدد الملصقات ضمن `[flag 17124, flag 17327]` شاملةً (حدود رمز قاموس، القيم العددية غير مُحلولة؛ 2.27.2.2: ‏`0x42e4`/`0x43af` مقروءتان في `X/H4U`)؛ يُحدَّد كل أصل ملصق مُجلَب عبر `(Math.min(animated ? 500 : 100, 1024) + 1) * 1024` بايت = **103424** (ثابت، ~101 كيلوبايت) أو **513024** (متحرِّك، ~501 كيلوبايت)؛ **صُحِّح في 2.27.2.2:** رقم "512512 (500.5 كيلوبايت)" السابق كان خطأً حسابيًا، ويقارن smali (‏`X/H4U`) طول الملف المخزَّن بتلك القيمة ناقص 1، فأكبر ملف مقبول هو 103423 / 513023 بايت؛ والملف الزائد الحجم يسجِّل `sticker exceeds size limit` ويرمي `Sticker file exceeds size limit`؛ وتُسقَط التيارات غير القابلة للقراءة بضبط الملف إلى null (قراءة 2.26.41.6، لم يُعاد فحصها). مسار مطابق `app may have been deleted` / `third_party_sticker_app_deleted` يُعالِج حالة اختفاء حزمة الموفِّر في منتصف الجلب (أُعيد العثور عليه في 2.27.2.2، وكذلك `third_party_sticker_read_permission_missing` و`third_party_sticker_pack_restricted`). ووُجد أيضًا في 2.27.2.2 (‏`X/H2A`، `X/H4U`؛ لم يُسجَّل لـ 2.26.41.6): يجب أن تُحلَّل أيقونة الدرج (tray) كصورة مع فحص الارتفاع والعرض (الأبعاد غير محلولة)، وحد الحجم **50 كيلوبايت**، وأيقونة الدرج غير PNG تُسجَّل `third_party_sticker_tray_icon_non_png`؛ وعدد الإيموجي لكل ملصق 3 على الأكثر (القسم 2.3).

يتحكم علم بوليني مستقل (**13081**) في ما إذا كانت حزمة مُدرَجة بالفعل في القائمة البيضاء تُعاد جلبها من موفِّر المحتوى أو تُقدَّم من ذاكرة التخزين المؤقت، ويبدِّل العلم **22198** بين تدفق إضافة أقدم تفاعلي عبر مربع حوار متزامن والتوجيه مباشرة إلى شاشة معاينة حزمة الملصقات؛ ويختار العلم **13711** بين متغيِّرين داخليين للتثبيت (`C175327dG.A00` مقابل `A01`) عند التثبيت عبر مسار اختصار موفِّر المحتوى (القسم 7.6) بدلًا من النشاط (قراءات 2.26.41.6). **تغيّر في 2.27.2.2:** لا تبقى أي قراءة حرفية لـ `0x3319` (13081) أو `0x56b6` (22198) أو `0x358f` (13711) في `AddThirdPartyStickerPackActivity` أو `StickerCommandProvider` أو أي صنف ملصقات (المعرِّفات الثلاثة تظهر فقط في خريطة القيم الافتراضية `X/07U` وجداول المعرِّفات `X/08l`/`X/0E0`؛ و`0x358f` يظهر أيضًا في مفاتيح تبديل أحداث QPL غير ذات صلة `X/8Sy`، `X/8UA`). وهل أُزيلت السلوكيات أم نُقلت خلف بوابة أخرى غير معروف. (المؤشِّر السابق إلى "القسم 7.5" لمسار الاختصار كان خاطئًا؛ الصحيح 7.6.)

### 7.4 عقد نية `SEND_STICKER` (found، `SendStickerCommandActivity`؛ 2.27.2.2: انتقلت الفحوص من النشاط إلى `X/HYd`/`X/FVC`)

البيانات: رابط `content://`، من موفِّر التطبيق المُستدعي نفسه، يجب أن تُحلَّ سلطته إلى الحزمة المُستدعية ذاتها. يجب أن يُفكَّك ترميز الملف المُشار إليه كصورة WebP بأبعاد **512×512** تمامًا وبحجم ≤ **500000** بايت؛ يُعيد العميل ختم (restamp) الملف عبر خط أنابيب الملصقات العادي (البصمة، التخزين، الإرفاق) ويُرفِق بيانات النية (`Intent`) التالية كبيانات تعريفية لحزمة `Sticker` إن وُجدت: `sticker_accessibility_text`، `sticker_pack_id`، `sticker_pack_name`، `sticker_pack_publisher`، `sticker_pack_ios_store_link`، `sticker_pack_play_store_link` (يُتحقَّق من رابطَي المتجرين بنفس فحوص المجال في القسم 7.3). إعادة فحص 2.27.2.2: ‏`0x200` (512) و`0x7a120` (500000) والنص `the sticker is not a 512px WebP` موجودة في `X/HYd`؛ وسلاسل النشاط نفسه تؤول إلى `no sticker uri`، `send_started`، `user_cancelled`.

**أُضيف في 2.27.2.2 (found، لم يُسجَّل لـ 2.26.41.6):** قبل فحص الرابط (URI) يستدعي `X/HYd` فحص ثقة بالمُستدعي (`X/MKm.A03(callingPackage)`)؛ والحزمة غير الموثوقة تُرفَض بالرسالة `the calling package is not trusted`. "موثوقة" تعني أن الزوج (اسم الحزمة، بصمة شهادة التوقيع) موجود في كائن قائمة سماح (`X/MKQ`)؛ ولم يُقرأ محتوى قائمة السماح، فالمُرسِلون من أطراف ثالثة الذين يمرّون غير معروفين. بوابة ثانية ترفض بالرسالة `sending from Sticker Store is disabled` عندما يكون كائن إعدادات (`X/GKh`) مُعطَّلًا. أما الفحوص المتبقية فهي فحوص 2.26.41.6 وأُعيد العثور عليها كسلاسل: `the sticker uri is not a content uri`، `the sticker uri has no authority`، `cannot find the provider for the sticker uri`، `the calling activity does not own the sticker uri authority`، `the sticker file could not be hashed`، `the sticker could not be stored`. وهل بوابة الثقة جديدة في 2.27.2.2 أم لوحظت حديثًا فقط غير معروف.

### 7.5 موفِّر فحص القائمة البيضاء (found، `WhitelistPackQueryContentProvider`؛ 2.27.2.2: دون تغيير، السلاسل `the calling package `، ` does not own the queried authority: `، `result`، ولاحقة MIME ‏`.is_whitelisted` أُعيد العثور عليها، ومدعوم بـ `ThirdPartyWhitelistedPacksStore`)

`content://com.whatsapp.provider.sticker_whitelist_check/<match>?authority=<pkg-authority>&identifier=<pack-id>` — مؤشِّر (cursor) من صف واحد وعمود واحد (`result`، `0`/`1`) يجيب عن سؤال "هل هذه الحزمة مُضافة بالفعل". التحقق من المُستدعي يُطابق 7.2: يجب أن تساوي الحزمة المُستدعية الحزمة التي تملك `authority` المُستعلَم عنها. نوع MIME المُعاد عبر `getType()`: `vnd.android.cursor.item/vnd.com.whatsapp.provider.sticker_whitelist_check.is_whitelisted`.

### 7.6 موفِّر أمر الملصقات الداخلي (found، `StickerCommandProvider`، `com.whatsapp.provider.sticker_command`، `exported="true"`؛ للتطبيق العادي فقط: بيان Business في 2.27.2.2 لا يحوي مُدخَل `sticker_command`)

ليس جزءًا من عقد الطرف الثالث أعلاه — هذا موفِّر واتساب نفسه، تستعلم عنه أسطح واجهة المستخدم/المساعِد الخاصة بواتساب، بتوجيه حسب آخر جزء من مسار الرابط (URI):

| المسار | السلوك |
|------|--------|
| `installPack?authority=&identifier=` | يثبِّت حزمة عبر مسار الجلب/التحقق نفسه `C175327dG` من القسم 7.3، متجاوزًا واجهة النشاط |
| `removePack?authority=&identifier=` | يلغي تثبيت حزمة مُضافة سابقًا |
| `generate?prompt=` | 2.26.41.6: توليد ملصق بالذكاء الاصطناعي (القسم 8)؛ يجب أن يكون طول `prompt` بين 3 و200 حرفًا بعد الاقتصاص (trim). **2.27.2.2: غائب** |
| `availability` | 2.26.41.6: يُعيد `{available, consent_required}`. **2.27.2.2: غائب** |
| `image/<token>` (عبر `openFile`) | 2.26.41.6: يبثّ ملصقًا مولَّدًا برمز (token) معتم. **2.27.2.2: غائب** (الصنف لا يحوي `openFile` ولا سلاسل `generate`/`availability`/`consent_required`) |

**تغيّر في 2.27.2.2 (found):** يوجِّه `query` في الموفِّر بحسب آخر جزء من المسار `installPack` و`removePack` فقط؛ وأي شيء آخر يحصل على `Unknown URI path`. كلاهما يأخذ معاملَي الاستعلام `authority` و`identifier` (وإلا `Missing authority` / `Missing identifier`) ويُعيدان عمود `result`؛ وإخفاقات التثبيت تسجِّل `app restricted`، `validation failed`، `fetch failed`، `invalid pack`. قبل التوجيه يفرض الموفِّر فحص المُستدعي الموثوق (قائمة سماح `X/MKm` لحزمة + بصمة شهادة التوقيع، انظر القسم 7.4)؛ والمُستدعي غير الموثوق يتلقى `SecurityException` من `X/Ql3.A00`. أما `AiStickerCommands` وأصناف الأهلية/الموافقة بنمط `C174467bs` فلا توجد تحت أسمائها أو سلاسلها القديمة في أي مكان من شجرة 2.27.2.2.

### 7.7 موفِّر تقديم الحزم (found في 2.27.2.2، `StickerPackSubmissionProvider`)

غير موجود في توثيق 2.26.41.6؛ الوجود السابق غير معروف. `com.whatsapp.provider.sticker_pack_submission`، `exported="true"`، دون صلاحية في البيان (موجود في بياني التطبيق العادي وBusiness). للقراءة فقط (`Read-only surface` عند محاولات الكتابة، و`Unknown URI path` للمسارات غير المعروفة):

| المسار | السلوك |
|------|--------|
| `query` للمسار `packs` | `MatrixCursor` بالأعمدة `token`، `name`، `sticker_count`، صف لكل حزمة محفوظة محليًا؛ والقائمة فارغة ما لم تكن البوابة أدناه مفتوحة |
| `openFile` (الوضع `r`) لرمز حزمة ذي ورقة `tray` أو `pack` | أيقونة الدرج مكتوبة بصيغة PNG (`StickerPackSubmissionWriter/writeTray`)، أو أرشيف ZIP للحزمة (`Could not write the pack`)؛ والرمز غير المعروف يعطي `Unknown token` |

البوابات: فحص المُستدعي الموثوق نفسه كما في 7.6 (‏`X/MKm` ثم `X/Ql3.A00`)، إضافةً إلى خاصية AB ‏**41021** (‏`0xa03d`، الافتراضي المُترجَم **false**، found في خريطة القيم الافتراضية `X/07U`) وفحص ثانٍ وقت التشغيل (`X/0qq.A07()`، المعنى غير محلول). لذا يجيب الموفِّر افتراضيًا بقائمة حزم فارغة. الغرض مُستنتَج من الاسم (تسليم الحزم المحلية إلى سطح تقديم موثوق)؛ ولم يُعثر على مستهلِك.

---

## 8. الملصقات المولَّدة بالذكاء الاصطناعي (found، `AiStickerCommands`، `StickerCommandProvider` في 2.26.41.6؛ مسار GraphQL في 2.27.2.2)

يُشير `isAiSticker` (الحقل 20) إلى أن `StickerMessage` مولَّد بالذكاء الاصطناعي؛ سلسلة النوع هي `genai_sticker` (القسم 2.2؛ أُعيد العثور عليها كحرفية في 2.27.2.2). في 2.26.41.6 كان التوليد بإشعال محلي من واجهة المستخدم عبر مسار الموفِّر `generate` (7.6): يُفحَص مانِحَا الأهلية (`C174467bs.A00`) والموافقة (`A02`) قبل أي استدعاء توليد؛ وتعود النتائج كقائمة من `token`s معتمة تُحَلّ لاحقًا عبر `image/<token>`. كان المحرِّك الخلفي (نموذج على الجهاز أم من جانب الخادم) غير معروف من مسار الشيفرة ذاك.

**تغيّر في 2.27.2.2 (found):** مسار الموفِّر ذاك لم يعد موجودًا (القسم 7.6). تدفق ملصقات الذكاء الاصطناعي هو مسار GraphQL يجيب عن سؤال المحرِّك الخلفي بقدر ما يخص العميل: طلب التوليد استدعاء إلى الخادم (`found`؛ أما أي نموذج يعمل على الخادم فغير معروف).

| العنصر | القيمة |
|------|-------|
| البوابة | خاصية AB ‏**41928** (‏`0xa3c8`)، الافتراضي المُترجَم **false** في `X/07U` (التطبيق العادي) و`X/07H` في Business؛ بوابة الدخول `X/6cN`؛ وتقرؤها أيضًا `StickerFileCreator` و`X/H1t` (‏`sendComposedSticker`) ومخزن فن ملصقات الذكاء الاصطناعي، فهي العلم الجامع، لا زر الدخول فقط |
| موافقة المستخدِم | يجب قبول تفاعل شروط خدمة بوت Meta AI ‏`INVOKE_TOS` |
| الأهلية | استعلام GraphQL ‏`AiStickersEntryEligibilityQuery`، ‏doc_id ‏`30042812505336437` (معرِّف العميل `whatsapp-android-www`)؛ والجواب البولي المخزَّن مؤقتًا جزء من البوابة |
| الإنشاء | طفرة (mutation) ‏`AiStickerImagineCreateMutation`، ‏doc_id ‏`29246551025006770` (جديدة في 2.27.2.2 بحسب `Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`)؛ المتغيّرات تشمل `prompt`، `sticker_mode`، `sticker_style`، `intents_surface = "WHATSAPP_AI_STICKERS"` |
| التحرير | طفرة (mutation) ‏`AiStickerImagineEditMutation`، ‏doc_id ‏`28485789394428525` (جديدة في 2.27.2.2) |

مستوى الدليل: أسماء العمليات وسلسلة السطح found في smali، ومعرِّفات doc_id الثلاثة found في جدول الاستعلامات المحفوظة المشحون (`assets/whatsapp-android-www_client_persist_ids.json`)، ولم تُختبر على خادم قط؛ وأشكال الاستجابة فيما وراء أسماء أنواع النتيجة (`XFBGenAIImagineResultSuccess`، `...GenericError`، `GenAIImagineResultRateLimitForNewAppError`) غير معروفة. المصدر: الدماغ (research archive) ‏`Etc/dev-beta-features-2.27.2.2/deep/g39.md`.

---

## 9. بحث الملصقات (found، `StickerSearchManager`، `EmojiGroupMapper`، حزمة الاقتراحات السياقية)

محلي بالكامل، وليس استعلامًا من الخادم. تأخذ `StickerSearchManager.A00` استعلامًا نصيًا حرًا، وتحلِّله إلى مجموعة من رموز الإيموجي عبر `EmojiGroupMapper`، وتضمها في سلسلة مفصولة بفراغات، وتطابق تلك السلسلة مقابل حقل `emojis` **المخزَّن محليًا** لكل `StickerMessage`/`Sticker` من حزمة (القسم 2.3) إضافة إلى المرشَّحين المستخدَمين مؤخرًا/المميَّزين، وتقسِّم النتائج إلى حاويتين: "تطابق إيموجي دقيق" و"أخرى"، وتقتصر على حد نتائج برمز قاموس (العلم **22573**؛ 2.27.2.2: ما زال `0x582d` مقروءًا في `StickerSearchManager$performSearch$2` و`X/5AQ`). علم `includeAvatarResults` مستقل يتحكم في مشاركة ملصقات الصور الرمزية (avatar)، محمي بفحص أهلية خاص به. هذا يؤكد — ويرقي من "قد يحتوي… غير معروف" إلى found — أن حقل `emojis` في البروتوكول هو مفتاح فهرس البحث من جانب العميل، لا مجرد علامة عرض.

---

## 10. تشفير الوسائط (ربط، لا تكرار)

تمر كل إشارة وسائط تحمل ملصقًا (`stickerMessage`، `stickerPackMessage`، وصورهما المصغّرة) عبر خط أنابيب الوسائط ذاته المُوثَّق في [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md): مفتاح وسائط عشوائي بطول 32 بايت، HKDF-80 (‏`WhatsApp Image Keys` لـ `sticker`، `WhatsApp Sticker Pack Keys` لـ `sticker-pack`، `WhatsApp Sticker Pack Thumbnail Keys` للصورة المصغّرة للحزمة، ومعالجة بنمط `WhatsApp Image Thumbnail Keys` غير مستخدَمة هنا — لكل من الملصق والصورة المصغّرة للحزمة سلسلة معلومات (info) مخصَّصة له)، AES-CBC + HMAC-SHA256 مُقتصَر إلى 10 بايت، `fileSha256`/`fileEncSha256`، مضيفون صادرون عن `media_conn`، وشكل رابط الرفع `/mms/<type>/<hash>`. لا شيء خاص بالملصقات يُغيِّر أي من ذلك؛ انظر أقسام 2–9 من ذلك التقرير لجدول الاستخلاص والمحاولة والرموز الخطأ الكامل.

---

## 11. أعلام الميزات (المعرِّفات كما تُقرَأ عند نقاط الاستدعاء؛ الأسماء غير محلولة؛ أُعيد فحصها مقابل smali 2.27.2.2، والفروق مضمَّنة)

| العلم | المكان | ما يتحكم به |
|------|-------|----------|
| **1900** | باني `C161826tK` (2.27.2.2: ‏`X/Fm2`، وأيضًا `X/Fm3`، `X/GnP`، `X/HaM`) | موازنة حجم استخراج أرشيف ZIP للحزمة لكل مُدخَل وإجماليًا (بالكيلوبايت)؛ القيمة الافتراضية المُترجَمة في 2.27.2.2 هي 1024 |
| **13081** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | إعادة الجلب مقابل التخزين المؤقت لحزمة طرف ثالث مُدرَجة في القائمة البيضاء بالفعل؛ **2.27.2.2: لم يُعثر على موضع استدعاء**، والمعرِّف فقط في `X/07U`/`X/08l`/`X/0E0` |
| **13711** | `StickerCommandProvider`، `AddThirdPartyStickerPackActivity` (2.26.41.6) | يختار متغيِّر مسار التثبيت (`C175327dG.A00` مقابل `A01`)؛ **2.27.2.2: لم يُعثر على موضع استدعاء للملصقات** |
| **17124** / **17327** | `StickerContentProviderFetcher` (2.27.2.2: ‏`X/H4U`، و17327 أيضًا `X/HIL`) | الحد الأدنى / الأقصى لعدد الملصقات المقبول من حزمة طرف ثالث |
| **22198** | `AddThirdPartyStickerPackActivity` (2.26.41.6) | تدفق إضافة غير متزامن عبر مربع حوار مقابل التوجيه المباشر إلى شاشة المعاينة؛ **2.27.2.2: لم يُعثر على موضع استدعاء** |
| **22573** | `StickerSearchManager` (2.27.2.2: أُعيد العثور عليه) | حد نتائج البحث المحلي |
| **41928** | `X/6cN` وغيره (2.27.2.2) | البوابة الجامعة لملصقات الذكاء الاصطناعي، الافتراضي false (القسم 8)؛ معرِّف خاصية AB حقيقي دون اسم في الفهرس |
| **41021** | `StickerPackSubmissionProvider` (2.27.2.2) | بوابة قائمة `packs`، الافتراضي false (القسم 7.7) |

---

## 12. Baileys (`baron-baileys-v2`، شيفرة مصدرية مقروءة، لم يُختبَر شيء)

| الجانب | Baileys | أندرويد 2.26.41.6 |
|--------|---------|-------------------|
| حقول `Message.StickerMessage` | نفس مجموعة الحقول بما فيها `audioMessage` (26، `oneof audio`) — مصدر البروتوكول يطابق بنية 2.26.41.6 المفكوكة حقلًا بحقل | نفسه (القسم 2.1) |
| حقول `Message.StickerPackMessage` | نفس مجموعة الحقول (1–22) | نفسه (القسم 5.1) |
| إرسال ملصق | تبني `prepareWAMessageMedia({ sticker })` حقل `stickerMessage` عبر مسار تحضير الوسائط العام (‏`MmsType` `sticker`، معلومة HKDF للصورة)؛ خيار `stickerAudio` يُرفِق `audioMessage` مُحضَّرًا إلى `m.stickerMessage.audioMessage` | نفس خط أنابيب الوسائط حسب [WA_MEDIA_UPLOAD.md](WA_MEDIA_UPLOAD.md) القسم 17 |
| إرسال حزمة | تُمرَّر مُدخَلات `stickerPackMessage`/`stickerPack` عبر `StickerPackMessage.fromObject` دون تحقق إضافي | يتحقق العميل إضافةً عبر مُستخرِج ZIP وقيود قاعدة البيانات (القسمان 5، 6) قبل قبول حزمة يبنيها هو نفسه |
| فك الترميز | يربط `decode-wa-message.js` بين `isAvatar`→`avatar_sticker`، `isAiSticker`/`isGenAI`→`genai_sticker`؛ يربط `messages-send.js` بين `isLottie`→`1p_sticker` قبل `isAvatar`/`sticker` العادي عند استنتاج سلسلة النوع الصادرة | نفس ثلاث سلاسل أنواع رسائل موجودة في إرسال تحليلات أندرويد (`avatar_sticker`، `genai_sticker`، إضافة إلى `1p_sticker`/`user_created_sticker`)؛ ترتيب الأسبقية الدقيق لأندرويد غير مؤكَّد (القسم 2.2) |
| نوايا/موفِّرو حزم الطرف الثالث | غير مُنفَّذة — لا يملك Baileys أي سطح `Intent`/`ContentProvider` لأندرويد | سطح كامل، القسم 7 (2.27.2.2: إضافةً إلى `sticker_pack_submission`، القسم 7.7) |
| أغلفة `lottieStickerMessage` / `audioStickerMessage` / `audioStickerPackMessage` | موجودة كحقل `FutureProofMessage` بسيط في البروتوكول فقط (لم يُعاد قراءة 142 في مصدر Baileys لـ 2.27.2.2)؛ لا يوجد مسار تشفير/فك تشفير مخصَّص | نفس الغلاف البسيط، لا توجد معالجة خاصة بالحقل هنا أيضًا (القسم 3) |

---

## 13. حالات الخطأ

| العرض | السبب | الإصلاح |
|---------|-------|-----|
| تُعيد `ENABLE_STICKER_PACK` خطأ `validation_error` "cannot find the provider for authority" | سلسلة `authority` لتطبيق الطرف الثالث لا تُحلَّ إلى أي موفِّر مُثبَّت | يجب أن يعلن تطبيق نشر حزمة الملصقات موفِّره ويصدِّره تحت سلطة (authority) تلك بالضبط |
| تُعيد `ENABLE_STICKER_PACK` رسالة "does not own authority" | حزمة المُستدعي تختلف عن حزمة الموفِّر المُحلَّل | لا يمكن لتطبيق أن يضمن إلا السلطات داخل حزمته هو نفسه |
| تفشل إضافة الحزمة بصمتًا برسالة "sticker count should be between X and Y" | أعاد استعلام `stickers` للحزمة عدد صفوف خارج `[flag 17124, flag 17327]` | حافظ على مؤشِّر `/stickers/<id>` للطرف الثالث ضمن الحدود المُهيَّأة من الخادم |
| `SafeZipEntrySaver: File being unzipped is too big` / "Too many files to unzip" | تتجاوز حزمة ZIP موازنة البايتات لكل مُدخَل/إجماليًا أو سقف 65 مُدخَلًا | قلِّص الحزمة أو قسِّم الملصقات على حزم |
| خطأ `tray image name invalid` / طول الاسم | يحتوي `sticker_pack_icon` للطرف الثالث على أحرف غير صالحة أو يتجاوز 128 حرفًا | طهِّر وقصِّر اسم ملف الدرج |
| `StickerPackZipEntrySaver/file in zip is not valid` | نوع المحتوى المُستكشَف لمُدخَل مُستخرَج لا يطابق امتداده/نوع MIME المُعلَن | أرسل مُدخَلات تطابق بايتاتها فعليًا `png`/`webp`/`was` |
| `the sticker is not a 512px WebP` (`SEND_STICKER`) | صورة نية الملصق المفرد ليست بأبعاد 512×512 تمامًا | غيِّر الحجم قبل إرسال النية |
| `the calling package is not trusted` (`SEND_STICKER`، 2.27.2.2) | زوج الحزمة المُستدعية/شهادة التوقيع ليس في قائمة سماح المُستدعين الموثوقين لدى العميل | لا شيء من جهة المُستدعي؛ محتوى قائمة السماح غير معروف |
| `sticker sound rejected` (`ENABLE_STICKER_PACK`، 2.27.2.2) | مُدخَل `sticker_sound_file_name` في حزمة فشل في فحوص الصوت | احذف مُدخَل الصوت أو أصلِحه (الحدود في القسم 3.1؛ التحقق الدقيق من الصوت لم يُتتبَّع) |
| `emoji count exceed limit, sticker name:` (2.27.2.2) | أكثر من 3 مُدخَلات `sticker_emoji` على ملصق واحد | 3 إيموجي على الأكثر لكل ملصق |

---

## 14. تمييزات أساسية

| لا تخلط بين | الحقيقة |
|----------------|------|
| `StickerMessage.audioMessage` (الحقل 26) و`Message.audioStickerMessage` (الحقل 134) | الأول `AudioMessage` مضمَّن مؤكَّد داخل إرسال ملصق؛ الثاني حقل غلاف مستقل على مستوى الأعلى لا يزال معتمًا، جديد في هذا الإصدار |
| `isLottie` (علم خاص بالملصق) و`Message.lottieStickerMessage` (الحقل 74، غلاف) | العلم مرتبط بصيغة ملف ملموسة found (أرشيف ZIP بصيغة `.was` يحتوي `animation/animation.json`)؛ حمولة الحقل الغلاف المتداخلة لا تزال غير محلولة — لم يظهر أنهما الآلية نفسها |
| `stickerSyncRmrMessage` (رسالة سلكية، غائبة) و`RecentStickerDBStorage` (جدول محلي مُفتَرَس بـ `filehash`) | الأولى لم تعد موجودة على السلك في هذا الإصدار؛ الثانية تدوين محلي غير ذي صلة يُفترَس أيضًا بصمة الملف بالمصادفة |
| عقد حزمة الطرف الثالث (الأقسام 7.2–7.5، موفِّر التطبيق الخارجي) و`StickerCommandProvider` (القسم 7.6، موفِّر واتساب نفسه) | يستطيع كلاهما "تثبيت حزمة بسلطة+معرِّف"، لكن الأول هو واتساب *يقرأ موفِّر تطبيق آخر*، والثاني اختصار واتساب الداخلي حول واجهة نشاطه الخاص |
| توليد ملصقات بالذكاء الاصطناعي (`isAiSticker`، تدفق GenAI محلي) وتطبيقات الذكاء الاصطناعي/الملصقات من أطراف ثالثة | الأول ميزة واتساب الخاصة ضمن التطبيق (2.26.41.6: خلف `StickerCommandProvider`؛ 2.27.2.2: خلف عمليات GraphQL ‏`AiStickerImagine*`)؛ لا علاقة له بعقد موفِّر المحتوى للطرف الثالث |

---

## 15. التدفق: إضافة حزمة ملصقات من طرف ثالث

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

## 16. مجاهيل

| العنصر | الحالة |
|------|--------|
| حمولة `lottieStickerMessage` (74) و`audioStickerMessage` (134) و`audioStickerPackMessage` (142) المتداخلة | الحقول موجودة، غلاف `FutureProofMessage` عام، المحتويات غير محلولة (2.27.2.2) |
| أسبقية أندرويد الدقيقة لسلاسل الأنواع `sticker` مقابل `1p_sticker` مقابل `user_created_sticker` | تم العثور فقط على ربط شيفرة التحليلات الثنائية، وليس دالة الاختيار |
| حقل `premium` (24) على `StickerMessage`/`Sticker` | لم يُعثَر على مستهلِك له |
| القيم العددية خلف أعلام رمز القاموس 17124، 17327، 22573 | معرِّفات الرموز موجودة، القيم الحية غير محلولة استاتيكيًا؛ للرمز 1900 قيمة افتراضية مُترجَمة 1024 (2.27.2.2)، وقيمة الخادم غير معروفة |
| هدف الرابط العميق `whatsapp://stickerpack` | المضيف مُعلَن في مُرشِّح النية العام للروابط العميقة في البيان؛ الشاشة الداخلية التي تستهلكه لم تُحدَّد |
| المحرِّك الخلفي لتوليد الملصقات بالذكاء الاصطناعي | 2.27.2.2: عمليات GraphQL على الخادم (القسم 8)؛ النموذج وشكل الاستجابة وقواعد الأهلية غير معروفة |
| قائمة سماح المُستدعين الموثوقين خلف `SEND_STICKER` و`sticker_command` و`sticker_pack_submission` (2.27.2.2) | قائمة السماح (الحزمة، بصمة الشهادة) `X/MKQ` لم تُقرأ؛ والمُستدعون الذين يمرّون غير معروفين |
| المستهلِكون ومعنى خاصية AB ‏41021 / `X/0qq.A07()`؛ ومن يستدعي `sticker_pack_submission` | لم يُحدَّدوا |
| هل يحمل `premium` (7) على `Sticker` المتداخل و`premium` (24) على `StickerMessage` أي سلوك على السلك | الحقل 24 موجود في مخطط 2.27.2.2 (لم يُكرَّر البحث عن المستهلِك)؛ الحقل 7 غير مُصدَر من الاستخراج |
| هل يفرض الخادم حدوده الخاصة لحجم/عدد الحزمة بما يتجاوز حدود العميل | من جانب الخادم، غير معروف |
| مصير `stickerSyncRmrMessage` (أُعيدت تسميته، نُقلت، أو أُسقطت) | مؤكَّد غيابه من بروتوكول السلك من 2.26.36.1 حتى 2.26.41.6 ومجددًا في 2.27.2.2؛ الإزالة غير مؤكَّدة |
| حركة الشبكة (Traffic) | لم يُسجَّل شيء؛ لا اختبار ديناميكي |
