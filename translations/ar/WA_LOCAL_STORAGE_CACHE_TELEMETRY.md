<!-- src-sha1: 136385074686d1e665ee7b215e968106d3562959 -->
# WhatsApp التخزين المحلي: الذاكرات المؤقتة والقياس عن بُعد — Full RE Report
**الإصدار:** 2.27.2.2 | **التاريخ:** 2026-12-31
**النطاق:** أدلّة الذاكرة المؤقتة على الجهاز (`cache/` و`no_backup/` و`app_webview/` و`app_qpl/` وأدلّة مسك الدفاتر الصغيرة)، وتتبّعات أداء QPL، وسجلات مقاييس VoIP، وذاكرات النقل المؤقتة (Tigon وFizz/mvfst وwatls وBloks وFlows)، وتجهيز الأعطال/ANR، ومخازن القياس عن بُعد في `files/` (‏Falco `FFLogger.sql` وعدّادات الصحة وLacrima و`app_state`): المواقع والصيغ ومدة الاحتفاظ وما يُخزَّن محليًا. البنية فقط دون قيم

---

## 1. نظرة عامة

هذا التقرير هو المكمّل الخاص بالذاكرات المؤقتة والقياس عن بُعد لتقرير [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (قواعد البيانات وprefs والنسخ الاحتياطية وسلوك المسح؛ قسماه 9 و10 يعطيان الصورة المختصرة لما يُفصَّل هنا). خط أنابيب أحداث WAM في [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)، وخصائص AB في [WA_AB_PROPS.md](WA_AB_PROPS.md)، والمكتبات الأصلية المشحونة في [WA_NATIVE_LIBS.md](WA_NATIVE_LIBS.md)، وإشارات المكالمات في [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). لا يُكرَّر هنا: مخططات SQLite الخاصة بـ `msgstore.db` وأخواتها، ومصفوفة المسح/تسجيل الخروج، وجرد مفاتيح SharedPreferences.

تأتي الأدلة من ثلاثة مصادر مختلفة في العمر. يحمل كل ادعاء مصدره إذا لم يكن إصدار الترويسة:

| الوسم | المصدر | ما يمكن أن يثبته |
|-----|--------|-------------------|
| 2.27.2.2 | apktool smali للنسخة consumer + سلاسل `Libs/*.so` (إعادة تحقق الدماغ 2026-12-30، وفحص `rg` موضعي على شجرة 2.27.2.2 لهذا التقرير) | ثوابت أسماء الفئات/الحقول/الملفات، شيفرة تحليل الصيغ |
| 49.6 device | سحب بنية خاص لتثبيت 2.26.49.6 (أسماء الملفات/الجداول/الأعمدة فقط) | التخطيط والأحجام والأعداد في ذلك البناء |
| 34.4 capture | مسح data-root بتاريخ 2026-08-28 لتثبيت اختباري (حقبة 2.26.34.x) | التخطيطات الأصلية وصيغ البايتات للملفات الصغيرة |

لا شيء في هذا التقرير `tested` (لم تُنفَّذ أي مسارات شيفرة). لا يوجد data root لجهاز 2.27.2.2، لذا فإن كل حجم وعدد ومحتوى دليل أدناه هو `unknown` بالنسبة إلى 2.27.2.2 ما لم يُذكر غير ذلك. كل التحليل ساكن.

| المخزن | المسار (تحت data root) | الصيغة | المالك | نسخ احتياطي | القسم |
|-------|------------------------|--------|-------|-----------|---------|
| تتبّعات QPL | `cache/qpl/qpl_<ver>_0.txt` | NDJSON | Meta QPL (`libqpl.so`، كاتب Java) | لا (cache) | 3.1 |
| إعداد أخذ عينات QPL | `app_qpl/qpl_sampling_config_v2.<hash>` | تسلسل Java | Meta QPL / توجيه Falco | `unknown` | 3.2 |
| سجلات مقاييس VoIP | `cache/voip/*.json` | شظية JSON، السطر الأول عدد صحيح مجرد | حزمة المكالمات في `libwhatsapp.so` | لا (cache) | 4 |
| ذاكرات Tigon المؤقتة للنقل | `cache/tigon_http_client/`, `cache/tigon_cache/` | blobs ثنائية | Meta Tigon/Fizz/mvfst | لا (cache) | 5.1 |
| ذاكرة جلسات watls | `cache/watls-sessions` | JSON + PSK مُسلسَل بـ Java | WhatsApp `com.whatsapp.net.tls13` | لا (cache) | 5.2 |
| ذاكرة مكوّنات Bloks | `cache/bloks_entrypoints_shared_templates_session_scoped/` | blob + بيانات وصفية مُسلسَلة بـ Java | مكتبة Bloks المشتقة من Instagram | لا (cache) | 5.3 |
| ذاكرة نقاط دخول Flows | `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/` | ذاكرة قرص محدودة الحجم | WhatsApp Flows | لا (cache) | 5.4 |
| ذاكرات الصور / المصغّرات / الملصقات | `cache/thumb_decoded_cache`, `webp_static_cache`, `stickers_cache`, ... | ثنائيات صور | واجهة WhatsApp | لا (cache) | 6 |
| قاعدة WorkManager | `no_backup/androidx.work.workdb` | SQLite WAL | AndroidX | مستبعدة بالتصميم | 7.1 |
| ملف WebView المضمَّن | `app_webview/` | تخطيط ملف Chromium | المتصفح داخل التطبيق | `unknown` | 7.2 |
| سجل الحسابات، مسك دفاتر الوحدات/DSO | `app_account_switching/`, `modules/`, `lib-assets/`, `app_light_prefs/` | JSON / نص / بايتات أعلام | WhatsApp | `unknown` | 8 |
| تجهيز Crash / ANR | `cache/Crash Reports/`, `crash_upload/`, `minidumps/`, `app_minidumps/` | dumps، قائمة hash | مُبلِّغات الأعطال | لا (cache) / `unknown` | 9 |
| مخزن أحداث Falco | `files/falco/FFLogger.sql` (+ WAL) | SQLite | `libffsingletonmerged.so` | `unknown` | 10 |
| عدّادات صحة Falco | `files/falco/fflogger_health_counters.bin`, `hc_v2/` | سجلات مسبوقة بالطول | `libffsingletonmerged.so` | `unknown` | 10.5 |
| ذاكرة تجارب Lacrima | `files/lacrima/experiments.bin` | ثنائي، ذيل CRC32 | `liblacrimajni.so` + Java | `unknown` | 11 |
| شاهد دورة حياة التطبيق | `files/app_state/<slot>` | نص مبطَّن بالأصفار | `UiNavigationPersistenceManager` | `unknown` | 12 |

### 1.1 فئات النسخ الاحتياطي والإخلاء (found، دلالات إطار Android)

| الفئة | واجهة الدليل | سلوك الإخلاء / النسخ الاحتياطي |
|-------|---------------|-----------------------------|
| Cache | `getCacheDir()` → `cache/` | يجوز للنظام إخلاؤه في أي وقت؛ لا يدخل أبدًا في النسخ التلقائي لـ Android |
| No-backup | `getNoBackupFilesDir()` → `no_backup/` | لا يُنسخ احتياطيًا أبدًا ولا يُخلى |
| ملفات خاصة | `getFilesDir()` → `files/` | يبقى حتى المسح؛ ويحكم إدراجه في النسخ الاحتياطي قواعد المانيفست في [WA_LOCAL_STORAGE.md §7.4](WA_LOCAL_STORAGE.md) |
| أدلّة التطبيق | `getDir(<name>)` → `app_<name>/` | الفئة نفسها كـ `files/` |

---

## 2. تخطيط data-root لأجزاء الذاكرة المؤقتة/القياس

```
<data root>/
├── cache/                      OS-evictable (43 subdirs, 14.9 MB on the 49.6 device; ~35 / 5.2 MB at 34.4)
│   ├── qpl/                    QPL NDJSON traces
│   ├── voip/                   call metric records
│   ├── tigon_http_client/  tigon_cache/   transport caches
│   ├── watls-sessions          TLS 1.3 PSK cache
│   ├── bloks_entrypoints_shared_templates_session_scoped/
│   ├── FLOWS_ENTRYPOINT_METADATA_CACHE/
│   ├── Crash Reports/ANR Variations/
│   └── thumb_decoded_cache/ webp_static_cache/ stickers_cache/ ...
├── no_backup/                  WorkManager DB, GMS marker
├── app_webview/                Chromium profile of the in-app browser
├── app_qpl/                    QPL sampling configs
├── app_account_switching/  modules/  lib-assets/  app_light_prefs/
├── files/
│   ├── falco/                  FFLogger.sql, fflogger_health_counters.bin, hc_v2/
│   ├── lacrima/                experiments.bin (+ .lock)
│   ├── app_state/              lifecycle tombstone
│   └── wam/                    WAM runtime dir (see WA_WAM_ANALYTICS.md)
└── accounts/<dir_id>/          per-account root: cache, databases, files, no_backup, shared_prefs
```

تحتفظ الحسابات الثانوية بـ `cache/` و`files/` و`no_backup/` خاصة بها تحت `accounts/<dir_id>/` (found، جهاز 49.6: الدليل `1013` يحمل نحو 169 MB؛ و`1008`/`1009` هياكل شبه فارغة). أيّ فئات الذاكرة المؤقتة أدناه تُكرَّر لكل حساب فهو `unknown`.

---

## 3. QuickPerformanceLogger (QPL)

QPL هو إطار Meta لقياس الأداء على Android. وهو مستقل عن WAM: يعرّف WAM أحداث التحليلات، بينما يسجّل QPL تتبّعات علامات زمنية ولديه إعداد أخذ عينات خاص به. لا دليل على أن أيًّا منهما يستخدم وسيلة نقل الآخر (found: غياب ذلك في الشيفرة/البيانات المفحوصة، و`inferred` أنهما مستقلان).

### 3.1 `cache/qpl/qpl_<version>_0.txt` (found، ثوابت الكاتب في 2.27.2.2؛ التخطيط من 34.4 / 49.6)

JSON مفصول بأسطر جديدة، ملف واحد لكل إصدار من التطبيق (جهاز 49.6: `qpl_2.26.47.5_0.txt` بحجم 109 KB / 143 سطرًا و`qpl_2.26.49.6_0.txt` بحجم 42 KB / 53 سطرًا؛ 34.4: ملفان بنحو 14 KB و22 KB، و46 سجلًا في الأكبر). الكاتب هو كاتب QPL لنظام الملفات (`X/0C7` في 2.27.2.2؛ و`X/0C3` في 49.6؛ locator فقط). جزءا اسم الملف `qpl` و`qpl_` ثوابت هناك.

السطر 1 (الترويسة): `{"app_version":"<x.y.z.w>","app_build_number":<int>}`.

| المفتاح | النوع | المعنى |
|-----|------|---------|
| `marker_id` | int | معرّف علامة QPL (وهو ثابت أيضًا في `X/1fs`) |
| `instance_id` | int | نسخة تلك العلامة |
| `action_id` | int | الإجراء النهائي للعلامة |
| `method` | string | طريقة أخذ العينات، القيمة الملاحظة `random_sampling` |
| `per_user` | ثابت في الكاتب | موجود كسلسلة مفتاح في 2.27.2.2/49.6؛ هل يُصدَر في كل سجل `unknown` |
| `sample_rate` | number | معدل أخذ العينات المطبَّق |
| `duration_ns` | int | مدة العلامة |
| `wa_ab_key2`, `wa_ab_expo_key` | سلسلة CSV | مفاتيح خصائص AB / مفاتيح exposure الفعّالة للعلامة |
| `points[]` | array | خط زمني `{name, time_since_start_ns}`؛ الأسماء الملاحظة `request_start` و`request_end` و`decoding_start` و`decoding_end` |
| `annotations` | object | الملاحَظ `operation_name` و`data_format` و`doc_id` (سلاسل) |
| `annotations_bool` | object | الملاحَظ `has_data` و`is_pando` |

فئة المحتوى الملاحَظة (34.4): علامات توقيت طلبات GraphQL/MEX، أي تتبّع أداء لطلبات الشبكة من جهة العميل مفهرس بـ `doc_id` ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)). `inferred` من تعليقات `operation_name` / `doc_id` وأسماء `points`. هل تُكتب علامات غير شبكية `unknown`. سياسة تدوير / تقليم ملفات الإصدارات القديمة `unknown` (تعايش إصداران على جهاز 49.6).

### 3.2 `app_qpl/qpl_sampling_config_v2.<64-hex-hash>` (found)

| الخاصية | القيمة | المصدر |
|----------|-------|--------|
| نمط الاسم | `qpl_sampling_config_v2.%s` (`%s` = hash من 64 hex)؛ ويظهر `qpl_sampling_config_v2_%s` أيضًا في `FFSamplingBridgeJava` (2.27.2.2؛ هل هو جديد مقابل 49.6 `unknown`) | smali 2.27.2.2 (`X/XeS`, `FFSamplingBridgeJava`) |
| الحاوية | `java.io.ObjectInputStream`، السحر `AC ED 00 05` | التقاط 34.4 + smali |
| الحقل الأول | `int` إصدار الإعداد، يُفحص مقابل إصدار مدعوم (`unsupported config version %d`) | smali 2.27.2.2 |
| وسم السجل / الخطأ | `QPLConfig`؛ `Failed to deserialize config - file may be corrupted` | smali 2.27.2.2 |
| التوجيه ذو الصلة | `com.facebook.logginginfra.falco.SetQPLConfigDirective` (توجيه Falco من نوع HyperThrift يُحمَل داخل الإعداد) | smali 2.27.2.2 |
| عدد الملفات / الحجم | 4 ملفات، من 6.5 إلى 7.4 KB (34.4)؛ 5 ملفات، من 6,559 إلى 8,986 B (جهاز 49.6) | captures |
| المفردات المقروءة | `revision_id`, `style_type`, `session_id`, `effect_instance_id`, `min_version`, `model_type`, `product_session_id`, `version` | سلاسل 34.4 |

تُقرأ المفردات كإعداد أخذ عينات للكاميرا/تأثيرات AR (`inferred`: أسماء الحقول `effect_instance_id` و`model_type` و`style_type`). لم تُفكَّ قيم معدل العينات لكل علامة (`unknown`).

**الحساسية (found، التقاط 34.4):** احتوت السلاسل المستخرجة من الإعدادات الأربعة كلها على سلاسل بشكل token حيّة ومعرّف رقمي للجهاز/الجلسة، يبدو أنها من كائن سياق مصادقة سُلسل مع قواعد أخذ العينات (السبب `inferred`). عامِل `app_qpl/` كدليل بيانات اعتماد؛ لا تُعاد هنا أي قيم. هل ما زالت إعدادات 49.6/2.27.2.2 تضمّن سلاسل token لم يُفحص.

---

## 4. `cache/voip/*.json`: سجلات مقاييس المكالمات على الجهاز

مخزن محلي قابل للإخلاء لجودة المكالمات وسجل المكالمات تكتبه حزمة المكالمات الأصلية (`libwhatsapp.so`). سلاسل أنواع السجلات والحقول موجودة في مكتبة 2.27.2.2 (found: `WA_STORAGE_ROOT_NODE` و`WA_STORAGE_TIMESTAMP` و`kCallingHistoryDialRecordType` و`kCallingHistoryCallStateV1RecordType` و`kAudioDeviceRestartRecordType` و`detailed_transport_record` و`call_self_ip_str_hashed` و`uaqc_record` و`wa_voip_history`).

**صيغة الملف (found، التقاط 34.4):** ليست JSON قياسيًا رغم الامتداد. السطر الأول عدد عشري صحيح مجرد (لوحظت قيم من 10 خانات؛ معناه، طول أو checksum، `unknown`)، يليه شظية JSON دون أقواس محيطة:

```
<int>
"WA_STORAGE_ROOT_NODE": { "<RecordType>": { "WA_STORAGE_TIMESTAMP": "<unix-ms>", "<field>": "<string>", ... }, "<RecordType>": { ... } }
```

جميع القيم، بما فيها الأرقام، سلاسل بين علامات اقتباس.

| الملف | حقول السجل الملاحَظة (34.4) | على جهاز 49.6 |
|------|-------------------------------|----------------|
| `detailed_transport_record_record.json` | `call_self_ip_str_hashed`, `call_peer_ip_str_hashed` (مجزّأة، وليست عناوين IP خام)، `p2p_enabled`, `video_tx_bitrate`, `video_rx_bitrate`, `call_avg_rtt` / `call_min_rtt` / `call_max_rtt`, `video_tx_pkt_loss_pct` | غائب |
| `kAudioDeviceRestartRecordType_record.json` | `audio_device_preference`, `is_fatal_error` | غائب |
| `kCallingHistoryCallStateV1RecordType_record.json` | `call_participants_identifier`, `call_participants_num`, `call_end_reconnecting`, `call_end_by_user_hangup`, `call_duration_ms` | موجود |
| `kCallingHistoryDialRecordType_record.json` | الغلاف نفسه، سجل مكالمات مسار الاتصال (2.2 KB في 34.4؛ الحقول غير معدَّدة) | موجود |
| `uaqc_record_record.json` | الغلاف نفسه، سجل جودة المكالمة (2.9 KB في 34.4؛ الحقول غير معدَّدة؛ توسيع `uaqc` هو `unknown`) | غائب |
| `wa_voip_history.json` | `call_participants_identifier`, `call_participants_num` | موجود |

ستة ملفات في 34.4 (من 202 B إلى 2.9 KB)، وثلاثة على جهاز 49.6. `call_participants_identifier` قيمة تجميع لكل مكالمة؛ هل يمكن عكسها إلى JID `unknown`. هذا المخزن مقاييس محلية، متميز عن رسائل الإشارة في [WA_CALL_SIGNALING.md](WA_CALL_SIGNALING.md). هل تغذّي هذه السجلات حدث WAM للمكالمات (مثل `WamCall`، [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)) `unknown`.

---

## 5. ذاكرات الشبكة والمكوّنات المؤقتة

### 5.1 Tigon / Fizz / mvfst (`cache/tigon_http_client/`, `cache/tigon_cache/`)

Tigon هو حزمة عميل HTTP/QUIC من Meta. `tigon_http_client` ثابت في smali (`X/1gD`، وأيضًا `tigon_http_client_dgw`)؛ و`tigon_cache` يبنيه `TeeTigonHttpClient` عبر `File(getCacheDir(), "tigon_cache")` (2.27.2.2، found). اسما ملفي الاستئناف `mvfst_resumption_fizz` و`secure_tcp_resumption_fizz` سلسلتان في `libwhatsappmerged.so` فقط، وليستا في `libdgw-tigon-service.so` الجديدة (found، 2.27.2.2).

| الملف | الدور | الحجم 34.4 | الحجم جهاز 49.6 | المستوى |
|------|------|-----------|------------------|------|
| `tigon_http_client/dns` | اسم مضيف + طوابع زمنية + حقول بشكل TTL؛ المضيفات المقروءة أسماء CDN/API لـ WhatsApp (`whatsapp.com`, `static.whatsapp.net`, `scontent.whatsapp.net`, `mmg.whatsapp.*`, `media-*.cdn.whatsapp.net`) | 635 B | 928 B | found (الأسماء)؛ حدود الحقول `unknown` |
| `tigon_http_client/mvfst_resumption_fizz` | ذاكرة استئناف جلسات QUIC (mvfst/Fizz) | 4.9 KB | 7,164 B | found (الاسم)؛ المحتوى `inferred` كتذاكر TLS/QUIC |
| `tigon_http_client/secure_tcp_resumption_fizz` | ذاكرة استئناف جلسات TCP TLS 1.3 (Fizz) | 708 B | 1,408 B | نفسه |
| `tigon_cache/dns` | ذاكرة DNS ثانية | n/a | 302 B | found (49.6) |
| `tigon_cache/secure_tcp_resumption` | ذاكرة استئناف ثانية | n/a | 686 B | found (49.6) |

كتل الاستئناف حساسة افتراضيًا (`inferred`: تحمل أسرار تذاكر الجلسة)؛ لم تُفكَّ ولم تُقتطف. محتويات أي من الدليلين في 2.27.2.2 هي `unknown`.

### 5.2 `cache/watls-sessions`: ذاكرة PSK لـ TLS 1.3 في WhatsApp

الكتابة الكاملة في [WA_LOCAL_STORAGE.md §9.2a](WA_LOCAL_STORAGE.md)؛ الفروق فقط هنا. الشيفرة: `X/0nU` (`WtPersistentSessionCacheImpl`، وسوم السجل `readSession` و`putSession` و`removeSession` و`getCacheDir`) في 2.27.2.2.

| الجانب | التقاط 34.4 | شيفرة 2.27.2.2 (found) |
|--------|--------------|-----------------------|
| الموقع | `cache/watls-sessions` كملف واحد، الاسم = base64 لـ `<sni>#<port>#<cipher>` | الدليل `watls-sessions` تحت `getCacheDir()`؛ وعلى جهاز 49.6 كان **دليلًا فارغًا** |
| JSON | `{sni, port, cipher, psks[]}` | يضيف `certs[]` من `{type, data}` (نوع الشهادة + البايتات المرمَّزة) |
| فئة PSK | `com.whatsapp.net.WatCache$WsPsk` | `com.whatsapp.net.tls13.WtCachedPsk`، `serialVersionUID` 0x5084d15؛ لا تبقى سلسلة `WatCache` |
| حقول PSK | `psk`, `certsIssuer`, `ticketAgeAddend`, `ticketIssueTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` | `pskVal` (byte[])، `ticket` (byte[])، `certsID` (byte)، `ticketAgeAdd`, `ticketIssuedTime`, `ticketLifetime`, `maxEarlyDataSize`, `useTestTime`, `sni`, `cipher` |

التخطيط على القرص في 2.27.2.2 (تسمية الملفات، محتوى JSON) هو `unknown`: الشيفرة تكتب المفاتيح نفسها، لكن لم تُلاحظ أي نسخة مأهولة من 2.27.2.2 أو 49.6. بايتات سر PSK مادة مفاتيح حيّة ولا تُنقل.

### 5.3 ذاكرة استعلامات مكوّنات Bloks (`cache/bloks_entrypoints_shared_templates_session_scoped/`)

| البند | القيمة | المستوى |
|------|-------|------|
| التخطيط | blob واحد باسم hash (24 KB في 34.4) + `__disk_metadata`؛ دليل فرعي `__out_of_scope__/` في 34.4؛ والدليلان الفرعيان `1013/` و`__out_of_scope__/` على 49.6 (ملف البيانات الوصفية فقط) | found (captures) |
| فئة البيانات الوصفية | `com.instagram.common.bloks.componentquery.cache.DiskCacheMetadata` (مُسلسَلة بـ Java؛ `smali_classes6` في 2.27.2.2) | found |
| الحقول | `responseCreatedTimestampMs` (long)، `responseWallClockTimestampMs` (long، جديد منذ 49.6)، `resources` (`BloksComponentQueryResources`)؛ ما زال `toString` يسمّي الأول فقط | found (2.27.2.2) |
| حجم `__disk_metadata` | 332 B في 34.4؛ 26 B على جهاز 49.6 (يبدأ بـ `AC ED 00 05 73 72`، أقصر من أن يحمل الكائن كاملًا) | found؛ سبب انخفاض الحجم `unknown` |

تُظهر أسماء الحزم `com.instagram.*` أن مكتبة Bloks شيفرة مشتركة بين Instagram/Meta وليست خاصة بـ WhatsApp (found). سياق الواجهة المدفوعة بالخادم في [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md).

### 5.4 `cache/FLOWS_ENTRYPOINT_METADATA_CACHE/`

| البند | القيمة | المستوى |
|------|-------|------|
| الشيفرة | `X/EK6` يبني `File(getCacheDir(), "FLOWS_ENTRYPOINT_METADATA_CACHE")` بسقف 1 MiB (`0x100000`) عبر فئة ذاكرة Closeable (`X/HXx`) | found (2.27.2.2) |
| المفاتيح | `FLOW_ENTRY_POINT`, `CLICK_SEQUENCE_NUMBER`, `AD_CONTEXT` | found (2.27.2.2) |
| على القرص (34.4) | مدخلان باسمي hash بحجم 105 بايت لكل منهما + `journal` بصيغة `libcore.io.DiskLruCache` (سطر السحر، الإصدار `1`، `DIRTY`/`CLEAN <key> <size>`) | found (34.4) |
| على القرص (جهاز 49.6) | الدليل غائب | found |
| كون الفئة `DiskLruCache` | بصيغة journal في 34.4؛ وفي 2.27.2.2 `inferred` فقط (الفئة لا تُسمّى بتلك السلسلة) | `inferred` |

تحمل البيانات الوصفية لنقاط دخول WhatsApp Flows (مفاتيح سياق النقر على الإعلان / CTWA بالاسم؛ الدلالات `inferred`).

---

## 6. ذاكرات الوسائط والصور المؤقتة (`cache/`)

البنية والأسماء فقط؛ لم يُفتح محتوى الصور. ثنائيات مسمّاة بـ hash أو معرّف.

| الدليل | فئة المحتوى | الحجم / العدد | المستوى |
|-----------|---------------|--------------|------|
| `thumb_decoded_cache` | مصغّرات مفكوكة، LRU على القرص **52,428,800 B (50 MiB)** (`0x3200000` بجوار الاسم؛ `X/Gtc` في 2.27.2.2) | 27 ملفًا في 34.4 | found |
| `webp_static_cache` | webp ثابتة (ملصقات/إيموجي) | 45 ملفًا في 34.4 | found (الاسم) |
| `stickers_cache`, `stickers_preview_images` | بيانات الملصقات ومعاينتها | `unknown` | found (الاسم) |
| `Profile Pictures/` | `.jpg` مسمّاة بمعرّف رقمي مجرد، مرتبطة بالحساب | 4 ملفات في 34.4؛ المخطط الرقمي `unknown` (الاشتقاق من JID/LID هو `inferred`، غير مؤكد) | found |
| `ProfilePictureTemp/`, `avatar-temporary/` | تجهيز | فارغان في 34.4 | found |
| `interop_image_cache` | ذاكرة صور لمحادثات interop | 4 ملفات في 34.4 | found (الاسم) |
| `music_album_artwork`, `ar_effects_cache`, `mlkit_docscan_ui_client` | أغلفة، أصول تأثيرات AR، أصول واجهة ML لمسح المستندات | `unknown` | found (الاسم) |
| `WebView` | ذاكرة HTTP لـ WebView النظام، متميزة عن `app_webview/` | `unknown` | found (الاسم) |
| `.facebook_cache` (75 ملفًا)، `ai_presets_thumbnails`, `LARGE_ML_MODEL`, `pathfinder`, `events`, `event_cover_images`, `hatch_workspace_thumbs`, `lottie_network_cache` | جديدة على جهاز 49.6 مقابل 34.4 | الأعداد `unknown` عدا `.facebook_cache` | found (جهاز 49.6) |
| `hatch_space_images`, `meta_ai_thread_photo_uploads`, `ML_MODEL` | مسمّاة في [WA_LOCAL_STORAGE.md §9.2](WA_LOCAL_STORAGE.md) من الشيفرة | `unknown` | found (الشيفرة) |
| `account_report`, `crash_upload`, `minidumps`, `SSLSessionCache`, `simple_db_migration`, `export_*` (`export_chats`, `export_gdpr`, `export_personal_dyi`, `export_business_dyi`, `export_business_activity`, `export_chat_folder`), `flows_responses`, `bk_cache_dir` | أدلّة تجهيز، فارغة في 34.4 (`bk_cache_dir` حمل `journal` بحجم 31 بايت)؛ الغرض من الأسماء، `inferred` | فارغة | found (الأسماء) |

ملفات سائبة في 34.4 فقط: ستة ملفات `.tmp` مسمّاة برقم (من 514 إلى 744 B) و`MessageHistory.db.lck` (0 B)؛ كلاهما غائب على جهاز 49.6. `MessageHistory.db.lck` غير موجود في smali/assets الخاصة بـ 2.27.2.2 ويُعامَل على أنه ليس أصليًا (انظر §8.2). الوسائط الدائمة (شجرة `Media/WhatsApp <Category>/`) ليست ذاكرة مؤقتة: [WA_LOCAL_STORAGE.md §9.4](WA_LOCAL_STORAGE.md).

---

## 7. `no_backup/` و`app_webview/`

### 7.1 `no_backup/` (found، 34.4 وجهاز 49.6: هذه المدخلات بالضبط، من 632 إلى 640 KB)

| الملف | المحتوى | سبب وجوده هنا |
|------|---------|----------|
| `androidx.work.workdb` (+ `-shm`, `-wal`) | قاعدة SQLite لـ AndroidX WorkManager (مهام خلفية مؤجلة)، وضع WAL؛ 112 KB + 32 KB + 495 KB في 34.4 | يجب ألا يستأنف جهاز مستعاد مهام تثبيت سابق (المبرر `inferred`) |
| `com.google.android.gms.appid-no-backup` | علامة Play Services بحجم 0 بايت | اصطلاح GMS القياسي (يجب ألا يُستعاد instance-id)؛ ليست شيفرة WhatsApp |

### 7.2 `app_webview/`: ملف Chromium خاص بالتطبيق للمتصفح داخل التطبيق

دليل بيانات Chromium WebView القياسي (ملف `Default/`)، منفصل عن ذاكرة النظام `cache/WebView`. أصل IndexedDB الموجود هو `https_flows.whatsapp.net_0`، فقد حمّل الملف صفحات WhatsApp Flows (found). سياق السكربت المحقون: [WA_SERVER_DRIVEN_UI.md](WA_SERVER_DRIVEN_UI.md) وموضوع الدماغ `in-app-browser-scripts`.

| المسار | المحتوى | الحالة الملاحَظة |
|------|---------|----------------|
| `Default/Cookies` (+ `-journal`) | مخزن كوكيز SQLite (المخطط لم يُفرَّغ) | موجود |
| `Default/IndexedDB/https_flows.whatsapp.net_0.indexeddb.leveldb/` | IndexedDB بـ LevelDB لأصل Flows | صغير جدًا (أكبر ملف 208 B في 34.4) |
| `Default/Local Storage/leveldb/`, `Default/Session Storage/` | LevelDB لتخزين الويب | شبه فارغ |
| `Default/PersistentOriginTrials/`, `Default/Shared Dictionary/`, `Default/shared_proto_db/` (+ `metadata/`), `Default/WebStorage/QuotaManager` | مخازن ميزات Chromium | فارغة / شبه فارغة |
| `Default/Preferences` | JSON؛ في 34.4 بحجم 90 B وفيه فقط `aw_client_hints_cached_per_origin_map` لـ `https://flows.whatsapp.net` (قائمة رموز UA-hint رقمية) | لم يعد 90 B على 49.6 |
| `Default/blob_storage/<uuid>` | مخزن blob في Chromium | جديد على جهاز 49.6 |
| `last-exit-info` | JSON `{"version":2,"dataArray":[{"pid","timeMillis","appState"}]}`؛ مسك دفاتر الخروج النظيف لـ WebView | 81 B في 34.4 |
| `pref_store` | JSON: `android_webview.last_known_app_cache_quota`, `profile.list`, `uninstall_metrics.installation_date2`, `user_experience_metrics.low_entropy_source3` (بذرة UMA منخفضة الإنتروبيا في Chromium، وليست معرّف جهاز ثابتًا بالتصميم) | 196 B في 34.4 |
| `webview_data.lock` | علامة قفل بحجم 18 بايت | موجود |

جهاز 49.6: 45 ملفًا، 240 KB، كل الأجزاء المسمّاة موجودة. هذه حالة Chromium نفسها وليست شيفرة WhatsApp؛ لم تُقرأ محتويات الكوكيز/IndexedDB.

---

## 8. أدلّة مسك الدفاتر الصغيرة

### 8.1 الملفات والصيغ

| المسار | الصيغة | المحتوى (الأسماء فقط) | المستوى |
|------|--------|----------------------|------|
| `app_account_switching/accounts` | JSON، 224 B (34.4)، 354 B (جهاز 49.6) | `allAccounts[]` (كل عنصر سلسلة JSON تحوي JSON مُهرَّبًا)، `current_max_multi_account_unique_dir_id`؛ ولكل حساب `dir_id` و`lid` و`jid` و`name` و`username` و`is_external_media_location_user_scoped`؛ و49.6/2.27.2.2 تضيف `is_logged_out` و`logged_out_timestamp_ms` و`logout_reason` (`USER_INITIATED`، `FORCED_REGISTRATION` كسلاسل) و`paymentsOnboardedLid` (`X/18L` ‏`AccountsRegistryFile` readJson/writeJson في 2.27.2.2) | found |
| `app_account_switching/active_account` | 0 B في 34.4 و49.6 | معرّف الدليل النشط وفق [WA_LOCAL_STORAGE.md §9.3](WA_LOCAL_STORAGE.md) | found |
| `modules/usage_log` | سطر ASCII شبيه بـ CSV لكل وحدة | `<module>,last_fg_ver:<v>,first_entry_time:<unix-ms>,last_fg_result:<result>` (ثابت `usage_log` في `X/0sK` ‏`LoggingMetadataStore`) | found |
| `modules/i18n_<lang>_<64-hex>/lib-compressed` | وحدة موارد لغة مضغوطة | `i18n_de` في 34.4؛ و`i18n_de` و`i18n_en` على جهاز 49.6 | found (الأسماء) |
| `lib-assets/dso_deps` | 220 B، ثنائي/نصي مختلط | مسار تثبيت `base.apk` تحت `/data/app/~~<random>/...` الذي حُسب عليه حل DSO | found |
| `lib-assets/dso_lock` | علامة قفل بحجم 0 B | n/a | found |
| `lib-assets/dso_state` | بايت واحد (`0x01` على جهاز 49.6) | علم الحالة | found |
| `app_light_prefs/com.whatsapp/AppModules::Uninstall` | 5 B ثنائي | ملف علم؛ مفاتيح `AppModules::*` و`last_fg_ver` و`first_request_ver` و`first_entry_time` و`last_fg_result` في `X/0sM` | found (الأسماء)؛ التخطيط `inferred` كـ bitset/boolean خام |

أسماء DSO (`dso_state` و`dso_lock` و`dso_deps`) ثوابت في `X/OeX` و`X/OET` و`X/MUK` (2.27.2.2). هذه مسك دفاتر التحميل الديناميكي للمكتبات الأصلية في نظام الوحدات، وليست بيانات مستخدم.

### 8.2 مواد ليست أصلية

| المادة | سبب الاستبعاد | المستوى |
|----------|---------------|------|
| `devtrace_logs/r<N>.jsonl` (`eventType":"hook_config_loaded"`, `payload:{hookCount, packageName}`)، `wae_stanzas.txt`، `MessageHistory.db.lck` | تشخيصات وحدة WAEnhancer Xposed شوهدت في التقاط 34.4؛ لا توجد أي من السلاسل في smali أو assets الخاصة بـ 2.27.2.2. دليل غياب فقط: "ليست في APK الأصلي"، وليس إثباتًا بشأن الوحدة المعدِّلة. انظر [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md) | found (غياب) |

لا شيء من هذه موجود في data root لجهاز 49.6، ولم تُلاحظ هناك أي ملفات تعديل (found).

---

## 9. مخازن Crash وANR والسجلات المؤقتة

ملفات السجل وتجهيز minidump مدرجة في [WA_LOCAL_STORAGE.md §10.1](WA_LOCAL_STORAGE.md) (تدوير `files/Logs/whatsapp.log` إلى `.gz` مؤرَّخة، و`app_minidumps/` و`crash_upload/` و`anr_report_<n>.dmp`). الإضافات من هذا المسح:

| البند | الملاحظة | المستوى |
|------|-------------|------|
| `cache/Crash Reports/ANR Variations/<hash>` | ملف نصي صغير: 5 رموز `<hex>-<hex>` مفصولة بفواصل (34.4)؛ وملف بحجم 92 B ما زال موجودًا على جهاز 49.6؛ لا نص stack ولا رموز؛ قراءة "مفتاح التجميع" (إزالة تكرار ANR المتشابهة قبل الرفع) هي `inferred` | found (التخطيط)؛ الغرض `inferred` |
| أصل `ANR Variations` | السلسلة ليست في smali 2.27.2.2؛ على الأرجح من الإطار أو الأصلي، غير مؤكد | `unknown` |
| `cache/crash_upload`, `cache/minidumps`, `cache/account_report` | فارغة في 34.4؛ غرض التجهيز من الأسماء | found (الأسماء) |
| `last-exit-info` الخاص بـ WebView | سجل خروج نظيف على مستوى WebView (7.2) | found |
| تتبّعات QPL | علامات توقيت، دون بيانات أعطال (§3.1) | found |

هل تحمل ملفات crash/ANR معرّفات JID أو محتوى رسائل لم يُفحص (`unknown`). رفع سجلات الجهاز المدفوع بـ WAM (خاصية AB نصية 31314، `code:N;code:M`) في [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md).

---

## 10. Falco: `files/falco/`

Falco هو طبقة تسجيل أحداث العميل عبر منتجات Meta، مضمَّنة في APK الخاص بـ WhatsApp داخل `libffsingletonmerged.so` (2,419,144 B في 2.27.2.2؛ و2,379,240 B في 49.6؛ تملك السلاسل `FFLogger.sql` و`/fflogger_health_counters.bin` و`hc_v2` و`PRAGMA user_version`؛ found). جانب Java ينشئ الدليل فقط.

### 10.1 العلاقة بـ WAM (found / inferred)

تُعكَس أحداث WAM داخل Falco كأحداث `wam_<name>_shadow` / `_shadow_sampled`؛ المسجِّل Java ‏`X/1fv` يلحق `_shadow` أو `_shadow_sampled` باسم ويسجّل `event.logged` (found، 2.27.2.2). وصف Falco بأنه "وسيلة النقل/المخزن على Android التي يسجّل WAM من خلالها نسخًا ظلية" استنتاج معماري `inferred` من التسمية والتزامن؛ لم يُتتبَّع أي مسار شيفرة كامل. يحمل Falco أيضًا أحداثًا غير WAM، فهو ليس خاصًا بـ WhatsApp (found: `account_linking_*` و`age_verification_client_events` و`avatars_core_*` و`assistant_latency_federated` ضمن الأسماء المُعدَّة). هل اصطلاح `_shadow` على Android مرتبط بالشيفرة بحقل `falcoName` في فئات أحداث WAM `unknown` (انظر [WA_WAM_ANALYTICS.md](WA_WAM_ANALYTICS.md)).

### 10.2 مخطط `FFLogger.sql`

قاعدة SQLite حيّة رغم امتداد `.sql`. 34.4: كاتب SQLite 3.53.2، إصدار المخطط 4، 11 MB مع WAL. جهاز 49.6: SQLite 3.54.1، `user_version` 18، 643 KB + 4.4 MB WAL. في 2.27.2.2 مجموعة سلاسل `CREATE`/`ALTER` في المكتبة الأصلية مطابقة لـ 49.6 (found).

| الجدول | الأعمدة (DDL في 34.4) | الدور | الصفوف 34.4 | الصفوف جهاز 49.6 |
|-------|--------------------|------|-----------|------------------|
| `batch` | `id`, `identities_hash` (UNIQUE), `timestamp`, `device_id`, `family_device_id`, `os_build_number`, `app_id`, `app_version`, `build_num`, `bundle_id`, `session_id`, `sequence_id`, `consent_state`, `user_identity_type`, `claims`, `account_id`, `actor_id`, `uid`, `identifier`, `proxy_app_id`, `proxy_app_version`, `mode_state`, `lane` | صف لكل سياق هوية/جلسة تسجيل؛ يحمل كل معرّفات الجهاز/الجلسة/الحساب التي تُنسب إليها الأحداث | 357 | 6 |
| `event` | `id`, `identities_hash`, `name`, `time_in_ms`, `tags`, `sample_rate`, `requested_latency`, `extra`, `extra_binary`, `compression_method`, `trace_id`, `debug_token`, `lane` | الأحداث المسجَّلة؛ الحمولة في `extra`/`extra_binary` (لم تُفحص) | 95 | 3 |
| `buffer_event` | مثل `event` بدون `debug_token` و`lane` | تجهيز ما قبل التفريغ | 0 | `unknown` |
| `claim` | `id`, `principal_subject_hash`, `claim`, `expires_at` | ذاكرة مطالبات الموافقة/التفويض مع TTL | 2 | 1 |
| `upload` | `id`, `request_data`, `num_events`, `is_compressed`, `compression_method`, `event_names`, `event_timestamps`, `lane` | دفعة رفع مجهّزة/مُرسَلة (`request_data` = حمولة مُسلسَلة، `inferred`) | 0 | `unknown` |
| `collection_constraint` | `id`, `identities_hash`, `node_type`, `value`, `expression_op`, `expression_refs`, `mode_bit` | قيود جمع/أخذ عينات قائمة على التعبيرات | 0 | `unknown` |
| `event_config` | `id`, `event_config_hash` (UNIQUE), `identities_hash`, `event_name`, `sampling_rate`, `collection_constraint_ref`, `is_deidentified` | فهرس إعداد لكل حدث | 2,616 | 3,479 |
| `checksum` | `id`, `checksum_hash` (UNIQUE), `identities_hash`, `type`, `checksum`, `timestamp` | ذاكرة checksum للسلامة | 1 | 2 |

الفهارس: `event_0` على `event(requested_latency)`، و`collection_constraint_0` على `collection_constraint(identities_hash)` (34.4)؛ وجهاز 49.6 يضيف `event_1` و`event_2`.

التغييرات على جهاز 49.6 (found): يكتسب `event` و`buffer_event` الأعمدة `device_timezone` و`device_utc_offset_sec` و`clock_offset_ms` و`clock_offset_error_ms` و`clock_offset_source`؛ و`buffer_event.lane` معلن بـ `DEFAULT 0`؛ والترحيلات قائمة على `ALTER`. `amendment_outbox` **ليس** جدولًا في `FFLogger.sql`: بل مجموعة سلاسل لمخزن outbox منفصل لتيار طلبات bladerunner في المكتبة الأصلية نفسها (`xplat/bladerunner/requeststream/outbox/SqliteAmendmentOutboxStore.cpp` و`rs_amendment_outbox` و`DELETE FROM amendment_outbox`)، وهو غائب عن قاعدة جهاز 49.6؛ هل يُحفظ في ملف `unknown`. سلاسل جديدة في 2.27.2.2 بقربه: "database path already open in this process" و`setReduceSQLCacheSize` و`PRAGMA cache_size = -80;` (found؛ المعنى لم يُتتبَّع).

نمو `batch` أسرع من `event` (357 مقابل 95 في 34.4) يتسق مع صف `batch` واحد لكل سياق جلسة/تسجيل دخول حتى مع أحداث قليلة (`inferred`؛ لم يُتتبَّع مسار شيفرة). يخزّن `batch` معرّفات الجهاز وجهاز العائلة والجلسة والحساب والممثِّل: إسناد هوية القياس عن بُعد المحلي يعيش هنا، والقيم لم تُقرأ.

### 10.3 أسماء الأحداث في جدول `event`

| الالتقاط | قيم `event.name` المتميزة | المستوى |
|---------|------------------------------|------|
| 34.4 (11 قيمة) | `canonical_ent_recovery_primary`, `wa_android_storage_monitoring`, `wam_e2e_message_recv_shadow`, `wam_iq_send_shadow`, `wam_login_shadow`, `wam_login_shadow_sampled`, `wam_logout_shadow`, `wam_logout_shadow_sampled`, `wam_message_receive_shadow`, `wam_mex_event_v2_shadow`, `wam_notification_delivery_shadow` | found |
| جهاز 49.6 (قيمتان، 3 صفوف) | `wa_pathfinder_android`, `wam_ts_navigation_shadow` | found |

كل أسماء 34.4 الـ 11 ثوابت في جدول أسماء الظل في 2.27.2.2 (`X/0uR`)؛ و`canonical_ent_recovery_primary` أيضًا في `X/FRP` و`X/Fir`؛ و`wa_android_storage_monitoring` في `X/RHz`؛ و`wam_ts_navigation_shadow` في `X/0uR` و`X/Fic`؛ و`wa_pathfinder_android` في `X/1gO` (found، 2.27.2.2). أيّ الأسماء يحملها جهاز 2.27.2.2 هو `unknown`.

### 10.4 فهرس `event_config`

| المقياس | 34.4 | جهاز 49.6 | المستوى |
|---------|------|-------------|------|
| `event_name` المتميزة | 2,616 | 3,479 (بقيت كل 2,616، و863 جديدة) | found |
| تحوي `wam_` | 2,353 (90%) | 2,842 (82%) | found |
| بدون `wam_` | 263 (10%) | 637 | found |
| ببادئة `_test$` | 659 | 659 (دون تغيير) | found |

الفهرس هو معرفة العميل المُعدَّة بالأحداث القابلة للتسجيل، وليس ما سُجِّل فعلًا. `_test$` ثابت في smali (`X/1fv` و`X/1P6` و`X/0yj` في 2.27.2.2؛ في `X/1fv` يُلصق باسم الحدث؛ وفي فئة 49.6 ‏`X/0oq` عنصر في قائمة من اثنين `{"", "_test$"}`): متغيّر بادئة لاسم الحدث (`inferred`)؛ ودلالته (QA أو cohort أو namespace) `unknown`.

### 10.5 `fflogger_health_counters.bin` و`hc_v2/`

| الخاصية | القيمة | المستوى |
|----------|-------|------|
| الحجم | 2,097,152 B بالضبط (2 MiB)، `file(1)` = `data`، بلا سحر | found (كلا الالتقاطين) |
| الإشغال | 7,514 بايتًا غير صفري (0.36%) في 34.4؛ و3,515 (0.17%) على جهاز 49.6 | found |
| السجل | `<uint16 LE length N><N bytes ASCII key><8 bytes, int64 LE counter inferred>` | found (التخطيط)؛ عرض العدّاد `inferred` |
| شكل المفتاح | `<event_or_component>$#<stage>` (الفاصل `$#`)، وبعض المفاتيح بلا لاحقة | found |
| المراحل المشاهَدة | `event.logged`, `event.persisted`, `event.captured` (جديدة في 49.6), `wa:wa_analytics_captured`, `sys_sql_persistence_store_db_dbop_called`, `sys_sql_persistence_store_db_dbop_succeeded` | found |
| القيم | أعداد صحيحة صغيرة (من 1 إلى 8 معاينة) | found (34.4) |
| `hc_v2/` | دليل جديد على جهاز 49.6 بملف واحد حجمه 56 بايت مسمّى بـ hex لمعرّف الحزمة | found؛ الصيغة `unknown` |

يُقرأ على أنه Falco يعدّ مراحل خط أنابيبه الخاص (`inferred`): `event.logged` / `event.persisted` / `event.captured` في المكتبة الأصلية؛ و`wa:wa_analytics_captured` ثابت في `X/1fv` و`WAFalcoLoggerImpl`، وليس في الأصلي؛ و`$#` ثابت في `X/0qC` (2.27.2.2). نحو 100 مفتاح تُحلَّل تسلسليًا في ملف 49.6. مخزن ثابت 2 MiB بإشغال أقل من 1% يتسق مع جدول مسبق الحجم (`inferred`).

### 10.6 prefs المجاورة لـ Falco (الأسماء فقط، جهاز 49.6)

| الملف | المفاتيح |
|------|------|
| `shared_prefs/wafalco.xml` | `no_init` |
| `shared_prefs/wam_prefs.xml` | `wam_migrated_version` |
| `shared_prefs/lacrima.xml` | `last_boot_completed_s`, `waxl_user_id` |
| `shared_prefs/mc_fetch_tracker.xml` | لكل حساب `last_known_ep_version`, `last_full_fetch_ms` |

### 10.7 طوابع مزامنة الساعة في مكتبة Falco (2.27.2.2 مقابل 49.6، found بفرق `strings`)

| 49.6 | 2.27.2.2 |
|------|----------|
| `clocksync.stamp.v2.boot`, `clocksync.stamp.v2.tag`, `stamp_hash_failed`, `javax/crypto/Mac`, `SecretKeySpec` | كلها غائبة |
| n/a | `meta.bootidentity.v1.{boot_id,boot_start,process_id,tag}`, `stamp_boot_identity_mismatch`, `stamp_boot_start_outside_tolerance`, `stamp_taken_near_boot`, `clocksync.net.refused_background`, `setClockSyncInBackground` |
| `edge_transport_failure`, `edge_transport_not_set` | يضيف `_cancelled` و`_network_changed` و`_not_ready` و`_request_refused` و`_retry_refused` و`_timed_out` |

انتقال الطوابع من وسم بأسلوب HMAC إلى حقول هوية الإقلاع هو `inferred` من غياب/وجود السلاسل؛ هل ما زال الوسم مفتاحيًا `unknown`؛ لم تُفكَّك الشيفرة.

---

## 11. ذاكرة تجارب Lacrima (`files/lacrima/`)

التخطيط على مستوى البايت وذيل CRC والقراءة big-endian المصحَّحة في [WA_LOCAL_STORAGE.md §10.2a](WA_LOCAL_STORAGE.md). الملخص والإضافات:

| البند | القيمة | المستوى |
|------|-------|------|
| `experiments.bin` | 59 B (34.4 وجهاز 49.6، كلا الحسابين)؛ `experiments.bin.lock` 0 B | found |
| الصيغة (قارئ 2.27.2.2 ‏`X/07J`) | السحر `LEXP` (`0x4c455850`)، إصدار بايت واحد = 1، عدد المدخلات u16 BE، ولكل مدخل طول الاسم u16 BE + الاسم + قيمة مُنمَّطة (byte/short/int/long)، ذيل CRC32؛ "CRC mismatch, deleting experiments file" | found |
| الأعلام الموجودة | `wa_lacrima_enabled`, `wa_lacrima_keep_legacy`، والقيم صفر | found (34.4 / 49.6) |
| الملفات الجانبية | `lacrima_poison_flag`, `lacrima_boot_count`, `lacrima_divergence_count` (+ متغيرات `.tmp`)؛ الكتابة عبر `experiments.bin.tmp`، "Atomic rename failed, falling back to direct write" | found (ثوابت smali) |
| `libmlock.so` (جديدة في 2.27.2.2، 42,048 B) | `MLockedFile.mlockBuffer/munlockBuffer`؛ وعند الفشل يسجّل "Failed to initialize mlocked file, using fallback" ثم "Failed to initialize mapped file" (`X/WaT`, `X/WaS`) | found؛ "تثبّت المخزن في RAM" `inferred` |
| `liblacrimajni.so` | 191 KB (34.4)، 163,144 B (2.27.2.2) | found |
| العلاقة بخصائص AB | متشابهة الغرض (ذاكرة تجارب العميل) لكنها blob ثنائي من مدخلين مقابل آلاف الخصائص المرمَّزة رقميًا؛ لا تسمية ولا صيغة سلكية مشتركة | found (غياب) / علاقة `unknown` |

---

## 12. `files/app_state/<slot>`: شاهد تنقل الواجهة

| الخاصية | القيمة | المستوى |
|----------|-------|------|
| الحجم | 2,048 B بالضبط، نص مبطَّن بالأصفار، بلا سحر | found (34.4، جهاز 49.6) |
| اسم الـ slot | `0` في 34.4، و`1` على جهاز 49.6؛ الاشتقاق لم يُتتبَّع لـ 2.27.2.2 | `unknown` |
| المحتوى | السطر الأول رقمي (يتجاهله القارئ)، ثم رموز مراحل مفصولة بأسطر جديدة | found |
| الرموز (34.4) | `AppInit Resume`, `AppInit End` | found |
| الرموز (جهاز 49.6) | `AppInit Resume`, `Main Create`, `Main Start`, `Main Resume`, `Main>HomeActivity`, `Main Pause`, `HomeActiv...` (المزيد) | found |
| الرموز (شيفرة 2.27.2.2، `X/0Bw`) | `AppInit`, `AppInit End`, `Calling End`, `Calling Resume`, ` Resume`, ` backgrounded`, ` visible` | found |
| القارئ | `UiNavigationPersistenceManager` (السجل: `uitombstone not initialized`)، `BufferedReader`، أول `readLine()` يُهمَل، ومعالجة الحشو `\u0000` (كان `X/0Bq` في 49.6) | found |
| معنى السطر 1 (PID أو عدّاد إقلاع أو غيره) | لا يحلله القارئ؛ واستُبعد كونه ثابتًا | `unknown` |

يُقرأ على أنه أثر تنقل بحجم ثابت للأعطال/إعادة التشغيل (`inferred`).

---

## 13. `files/e2e/`

مسح 34.4: الدليل موجود، 0 ملفات. جهاز 49.6: **غير موجود** في أي من الحسابين. لا يوجد smali ينشئ دليلًا باسم `e2e` (ثوابت `e2e` الوحيدة وسوم أنواع مهام مثل `SendE2eStatusJob`، found، 49.6). حالة Signal تعيش في `databases/axolotl.db` (WAL موجود على جهاز 49.6؛ [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md)). هل ينشئ أي مسار في 2.27.2.2 `files/e2e/` لم يُعاد فحصه (`unknown`).

---

## 14. ما تحتفظ به القياسات والذاكرات المؤقتة محليًا

| المخزن | فئات البيانات المحفوظة | المعرّفات المخزَّنة | المستوى |
|-------|-------------------|--------------------|------|
| تتبّعات QPL | توقيت الطلبات، مفاتيح AB، `doc_id`، اسم العملية، أعلام صيغة الحمولة | لا معرّفات حساب ملاحَظة في مجموعة المفاتيح (found)؛ وسلاسل مفاتيح AB تكشف عضوية التجارب | found |
| إعداد أخذ عينات QPL | قواعد أخذ العينات، مفردات تأثيرات AR، سياق مصادقة مُسلسَل | سلاسل بشكل token ومعرّف رقمي للجهاز/الجلسة (34.4) | found (34.4) |
| `cache/voip` | معدلات البت، RTT، فقد الحزم، مدة المكالمة، أسباب الإنهاء، أعداد المشاركين | IP مجزّأة للذات/النظير، معرّف مجموعة المشاركين لكل مكالمة | found (34.4) |
| Falco `batch` | سياق الهوية/الجلسة | معرّف الجهاز، معرّف جهاز العائلة، معرّف الجلسة، معرّف الحساب، معرّف الممثِّل، uid (أسماء الأعمدة؛ القيم لم تُقرأ) | found (المخطط) |
| Falco `event` | أحداث WAM المسجَّلة ظلًّا + أحداث Falco الأصلية | `trace_id` و`debug_token`، والجلسة عبر `identities_hash` | found (المخطط) |
| Falco `claim` | مطالبات الموافقة/التفويض | principal مجزّأ | found (المخطط) |
| عدّادات الصحة | عدّادات مراحل لكل حدث | لا شيء | found |
| Lacrima | أعلام التجارب | مفتاح `waxl_user_id` في `lacrima.xml` (اسم pref فقط) | found (الأسماء) |
| `app_state` | آثار مراحل الواجهة | سطر أول رقمي (المعنى `unknown`) | found |
| ذاكرات الشبكة | مدخلات DNS، تذاكر TLS/QUIC وأسرار PSK، حمولات المكوّنات | أسماء مضيفات CDN لـ WhatsApp؛ أسرار التذاكر/PSK | found / `inferred` لمحتوى التذاكر |
| `app_account_switching/accounts` | سجل الحسابات | JID وLID واسم العرض واسم المستخدم لكل حساب | found (أسماء المفاتيح) |

الاحتفاظ (ما تحدّه الشيفرة أو الصيغة فعليًا):

| المخزن | الحد | المستوى |
|-------|-------|------|
| `thumb_decoded_cache` | LRU بحجم 50 MiB | found |
| `FLOWS_ENTRYPOINT_METADATA_CACHE` | سقف 1 MiB | found (2.27.2.2) |
| Falco `claim` | TTL عبر `expires_at` | found (العمود) |
| عدّادات الصحة | مخزن ثابت 2 MiB | found |
| `app_state` | ثابت 2,048 B | found |
| `experiments.bin` | يُحذف عند عدم تطابق CRC | found |
| TLS PSK / التذاكر | `ticketLifetime` لكل تذكرة (حقل RFC 8446) | found (اسم الحقل) |
| أي مدخل في `cache/` | إخلاء النظام | found (دلالات الإطار) |
| ملفات QPL، `cache/voip`، تدوير Falco `event` / `batch` / `upload` ومسح الرفع | غير محدَّد | `unknown` |

---

## 15. ملخص فروق الإصدارات

| البند | التقاط 34.4 | جهاز 49.6 / شيفرة 49.6 | 2.27.2.2 |
|------|--------------|-------------------------|----------|
| `cache/` | 5.2 MB، ~35 دليلًا فرعيًا | 14.9 MB، 43 دليلًا فرعيًا | `unknown` |
| فئة watls PSK | `WatCache$WsPsk` | `WtCachedPsk`، أُضيف `certs[]` | `WtCachedPsk` مؤكَّدة |
| Bloks `DiskCacheMetadata` | حقلان | + `responseWallClockTimestampMs` | مؤكَّد |
| إعدادات `app_qpl` | 4 ملفات | 5 ملفات؛ int الإصدار + توجيه Falco | ثابت `qpl_sampling_config_v2.%s` + المتغيّر `_%s` |
| `cache/voip` | 6 ملفات | 3 ملفات | السلاسل مؤكَّدة في `libwhatsapp.so` |
| `tigon_cache/` | غائب | موجود (`dns`, `secure_tcp_resumption`) | `TeeTigonHttpClient` يبنيه |
| FFLogger | 8 جداول، المخطط v4 | + أعمدة الساعة، `user_version` 18 | سلاسل الجداول/الأعمدة مطابقة لـ 49.6 |
| مزامنة ساعة Falco | n/a | سلاسل طوابع بأسلوب HMAC | حقول هوية الإقلاع |
| صيغة Lacrima | قُرئت كـ u16 LE | CRC32 مُتحقَّق، BE | مؤكَّد؛ + `libmlock.so` |
| JSON الـ `accounts` | 6 مفاتيح | + حقول تسجيل الخروج، `paymentsOnboardedLid` | مؤكَّد |
| `files/e2e/` | دليل فارغ | غائب | `unknown` |
| مواد WAEnhancer | موجودة | غائبة | ليست في smali الأصلي |

---

## 16. فروق أساسية

| لا تخلط بين | الفرق |
|----------------|--------------|
| Falco مقابل WAM | يعرّف WAM الأحداث وصيغة TLV السلكية؛ وFalco هو المسجِّل/المخزن على مستوى Meta الذي تمر عبره النسخ الظلية على Android (`inferred`). يسجّل Falco أيضًا أحداثًا غير WAM |
| QPL مقابل WAM | QPL = تتبّعات علامات زمنية + إعداد أخذ عينات خاص؛ نظامان مستقلان |
| Lacrima مقابل خصائص AB | كلاهما ذاكرة تجارب للعميل؛ صيغة وحجم ومنشأ منصة مختلفة |
| `watls-sessions` مقابل `tigon_http_client/*_resumption_fizz` | مخزنا استئناف TLS مستقلان: مسار CDN الوسائط الخاص بـ WhatsApp مقابل حزمة Tigon/Fizz المشتركة من Meta |
| `app_webview/` مقابل `cache/WebView` | ملف Chromium خاص بالتطبيق مقابل ذاكرة HTTP لـ WebView النظام |
| `no_backup/` مقابل `cache/` | كلاهما مستبعد من النسخ الاحتياطي؛ `no_backup/` لا يُخلى، و`cache/` يُخلى |
| `amendment_outbox` مقابل جداول FFLogger | الـ outbox مخزن bladerunner منفصل، وليس في `FFLogger.sql` |
| التقاطات الجهاز مقابل 2.27.2.2 | الأحجام والمحتويات من بناءات أقدم؛ أدلة 2.27.2.2 هي شيفرة/سلاسل مكتبات فقط |

---

## 17. ملاحظات / حدود

تحليل ساكن فقط؛ لم يُنفَّذ شيء هنا وقت التشغيل ولم تُعترَض أي حركة مرور. كل عبارات بيانات الجهاز مصدرها مسوح تخطيط ملفات لبناءات أخرى (تثبيت اختباري 2.26.34.x، وجهاز 2.26.49.6)؛ قُرئت الأسماء والأحجام وأسماء المفاتيح والأعمدة فقط، لا القيم أبدًا. الأسرار الموجودة في البيانات المفحوصة (tokens مضمَّنة في QPL، بايتات TLS PSK، كتل استئناف Tigon، معرّفات Falco، قيم سجل الحسابات) تُوصَف بالموقع واسم الحقل فقط ولا تُعاد. معرّفات الفئات المشوَّشة (`X/0nU` و`X/XeS` و`X/0C7` و`X/18L` و`X/07J` و`X/0Bw` و`X/1fv` و`X/EK6` وغيرها) هي locators لـ 2.27.2.2 تتبدّل مع كل بناء، وليست أسماء ثابتة.

أُعيد فحصها بـ `rg` على شجرة apktool الخاصة بـ 2.27.2.2 لهذا التقرير: وجود `qpl_sampling_config_v2` و`watls-sessions` و`FLOWS_ENTRYPOINT_METADATA_CACHE` و`tigon_cache` و`thumb_decoded_cache` و`uitombstone` و`lacrima_poison_flag` و`DiskCacheMetadata` و`WtCachedPsk`. وكل ما عدا ذلك منقول من إعادة تحقق الدماغ بتاريخ 2026-12-30، ولم يُعاد قراءته.

| # | بند مجهول / غير متحقَّق منه |
|---|---------------------------|
| 1 | أي تخطيط أو حجم أو عدد أو محتوى ملف على الجهاز في 2.27.2.2 (لا يوجد data root لـ 2.27.2.2) |
| 2 | اسم الملف على القرص ومحتوى `cache/watls-sessions` في 2.27.2.2 (دليل 49.6 كان فارغًا) |
| 3 | معدلات العينات لكل علامة داخل `qpl_sampling_config_v2.*` (لم يُفكَّ مخطط كائنات Java) |
| 4 | هل ما زالت إعدادات `app_qpl` في 49.6/2.27.2.2 تضمّن سلاسل token |
| 5 | هل المتغيّر `qpl_sampling_config_v2_%s` جديد مقابل 49.6 |
| 6 | تدوير/تقليم ملفات تتبّع QPL؛ هل تُكتب علامات غير شبكية؛ هل يظهر `per_user` في كل سجل |
| 7 | معنى العدد الصحيح الأول في `cache/voip/*.json`؛ توسيع `uaqc`؛ قابلية عكس `call_participants_identifier`؛ هل تغذّي سجلات voip حدث WAM للمكالمات |
| 8 | حدود حقول `tigon_http_client/dns` و`tigon_cache/dns`؛ محتوى التذاكر الفعلي في كتل Fizz/mvfst (`inferred` فقط) |
| 9 | سبب انكماش `__disk_metadata` الخاص بـ Bloks من 332 B إلى 26 B على 49.6 |
| 10 | هل `FLOWS_ENTRYPOINT_METADATA_CACHE` هي `DiskLruCache` بحسب الفئة في 2.27.2.2 (بالاسم فقط `inferred`)؛ وغيابها على جهاز 49.6 |
| 11 | مخطط تسمية ملفات `Profile Pictures/` الرقمي (الاشتقاق من JID/LID غير مؤكد) |
| 12 | أصل `cache/Crash Reports/ANR Variations`؛ هل تحمل ملفات crash/ANR معرّفات JID أو محتوى |
| 13 | دلالة بادئة اسم الحدث `_test$` |
| 14 | هل اصطلاح Falco `_shadow` مرتبط بالشيفرة بـ `falcoName` في WAM؛ لم يُتتبَّع مسار شيفرة Falco-WAM كامل |
| 15 | الحالة المستقرة لـ `collection_constraint` / `upload` (فارغان في 34.4) وصفوف `buffer_event` |
| 16 | هل يُحفظ `amendment_outbox` في ملف؛ ومعنى سلاسل outbox الجديدة في 2.27.2.2 |
| 17 | هل ما زال وسم طابع مزامنة ساعة Falco مفتاحيًا بعد تغيّر السلاسل؛ الشيفرة لم تُفكَّك |
| 18 | صيغة ملف `hc_v2/`؛ العرض الدقيق لعدّاد سجلات عدّادات الصحة |
| 19 | اشتقاق اسم slot في `app_state` ومعنى السطر 1 |
| 20 | هل ينشئ أي شيء `files/e2e/` في 2.27.2.2 |
| 21 | إدراج `app_qpl/` و`app_account_switching/` و`modules/` و`lib-assets/` و`files/falco/` و`files/lacrima/` و`files/app_state/` في النسخ الاحتياطي (لم تُعاد قراءة قواعد المانيفست لهذا التقرير) |
| 22 | أيّ أدلّة الذاكرة المؤقتة تُكرَّر لكل حساب ثانوي تحت `accounts/<dir_id>/` |
| 23 | تغييرات المكتبات الأصلية على مستوى الدوال لملفات الذاكرة المؤقتة/القياس عبر المكتبات الـ 63 المتغيّرة (فُحص وجود السلاسل فقط) |
| 24 | محتويات ذاكرات الوسائط ومخازن Chromium في `app_webview/` (لم يُفتح المحتوى أبدًا) |
| 25 | مسار رفع صفوف Falco `upload` وتتبّعات QPL ووتيرته ومعالجته على الخادم (تخزين العميل فقط؛ لا يُوثَّق أي سلوك شبكي) |

ترويسة الإصدار هي 2.27.2.2 لأن الادعاءات على مستوى الشيفرة (الأسماء، قوائم الحقول، تحليل الصيغ) فُحصت مقابل ذلك البناء؛ ويحتفظ كل ادعاء يخص تخطيط الجهاز بوسم مصدره.
