<!-- src-sha1: fc8a72cc6a0b2175778aea2e6a4ee1fbf38be47c -->
---
hide:
  - navigation
  - toc
---

# WhatsApp Docs

توثيق بالهندسة العكسية لداخليات **WhatsApp Android**. تحليل ساكن للـ APK فقط، بلا اعتراض لحركة الشبكة.

<div class="grid cards" markdown>

-   :material-shield-lock: **[نظام الحظر](WA_BAN_SYSTEM_DEEP_EN.md)**

    ---

    دورة حياة WFAC، استعلام BizIntegrityQuery، وضع علامة الاشتباه، إشارات السبام، الوقاية.

    `APK 2.26.41.6`

-   :material-key-chain: **[TCToken و CSToken](WA_TCTOKEN_CSTOKEN.md)**

    ---

    رموز إثبات مكافحة السبام، مزامنة NctSalt، الـ stanzas، حقول الـ proto، Baileys.

    `APK 2.26.41.6`

-   :material-robot-outline: **[Meta AI](WA_META_AI.md)**

    ---

    معرّفات JID للبوتات، حقول الـ proto، بروتوكول الطلب/الاستجابة، لماذا تفشل Baileys.

    `APK 2.26.41.6`

-   :material-shield-alert: **[الإبلاغ](WA_REPORTING.md)**

    ---

    أنواع التقارير، stanza الـ SMAX spam_list، 97 قيمة لـ spam_flow، رموز الإبلاغ، تدفق الحظر.

    `APK 2.26.41.6`

-   :material-fingerprint: **[سلامة العميل](WA_CLIENT_INTEGRITY.md)**

    ---

    إثبات Keystore، Play Integrity، WASafe، أعلام القياس عن بُعد، ما الذي يُرسَل.

    `APK 2.26.41.6`

-   :material-link-variant: **[ربط الأجهزة](WA_LINKED_DEVICE_PAIRING.md)**

    ---

    تدفقات رمز الـ QR وكود الإقران، الهوية الموقّعة ADV، قائمة الأجهزة، فك الربط.

    `APK 2.26.41.6`

-   :material-at: **[اسم المستخدم](WA_USERNAME.md)**

    ---

    عمليات اسم المستخدم، مفتاح اسم المستخدم، علاقة LID، معرّفات w:mex doc_id.

    `APK 2.26.41.6`

-   :material-lock-check: **[أمان الحساب](WA_ACCOUNT_SECURITY.md)**

    ---

    تسجيل الدخول بكلمة المرور (مغلّف #PWD_WA)، رمز PIN، البريد الإلكتروني للاستعادة، مفاتيح المرور، الأجهزة الموثوقة، OPAQUE الأصلي.

    `APK 2.26.41.6`

-   :material-sync: **[مزامنة حالة التطبيق](WA_APPSTATE_SYNC.md)**

    ---

    مجموعات syncd، التصحيحات واللقطات، رموز MAC وLTHash، تقاسم المفاتيح، 96 إجراء مزامنة.

    `APK 2.26.41.6`

-   :material-lan-connect: **[نقل Noise](WA_NOISE_TRANSPORT.md)**

    ---

    chatd عبر TCP، مصافحة Noise XX، ClientPayload، ترميز العُقد الثنائية، التراجع عند إعادة الاتصال، Tigon.

    `APK 2.26.41.6`

-   :material-phone-in-talk: **[تنسيق المكالمات](WA_CALL_SIGNALING.md)**

    ---

    stanzas المكالمات، العرض ومفتاح المكالمة، إعادة المفتاح، مسار الترحيل والوسائط، المكالمات الجماعية، الروابط، سجل المكالمات.

    `APK 2.26.41.6`

-   :material-cloud-upload: **[رفع الوسائط](WA_MEDIA_UPLOAD.md)**

    ---

    media_conn، روابط الرفع والتنزيل، مفاتيح الوسائط HKDF، AES-CBC + HMAC، الاستكمال والمحاولة المتكررة، رموز النتائج، التصليب الأصلي.

    `APK 2.26.41.6`

-   :material-sync-multiple: **[USync](WA_USYNC.md)**

    ---

    stanza USync، 4 أوضاع، 10 سياقات، 30 نوع مزامنة، مزامنة جهات الاتصال والأجهزة، ربط LID.

    `APK 2.26.41.6`

-   :material-account-group: **[سجل المجموعة](WA_GROUP_HISTORY.md)**

    ---

    حزمة السجل للأعضاء الجدد، مزامنة السجل لأجهزة الرفيق، أنماط العنونة، الحدود.

    `APK 2.26.41.6`

-   :material-bullhorn: **[قوائم البث](WA_BROADCAST_LISTS.md)**

    ---

    استعلامات w:b list IQ، التوزيع المتفرّع، الحصة الشهرية، حظر تحذير السبام، status@broadcast.

    `APK 2.26.41.6`

-   :material-chart-line: **[تحليلات WAM](WA_WAM_ANALYTICS.md)**

    ---

    نموذج أحداث WAM، 4 قنوات، رفع w:stats، الإحصاءات الخاصة، الأحداث اليومية، صيغة المخزن المؤقت.

    `APK 2.26.41.6`

-   :material-flag: **[أعلام AB](WA_AB_PROPS.md)**

    ---

    جداول الأعلام (21,424 معرّفًا)، MobileConfig، مزامنة الخصائص، التخزين، التجاوزات، كتالوج الأعلام.

    `APK 2.26.41.6`

-   :material-database: **[التخزين المحلي](WA_LOCAL_STORAGE.md)**

    ---

    msgstore.db وwa.db، الجداول الرئيسية، التفضيلات، ذاكرات التخزين المؤقت، النسخ الاحتياطية، مسارات المحو عند تسجيل الخروج.

    `APK 2.26.41.6`

-   :material-key-chain-variant: **[أسرار الرسائل](WA_MESSAGE_SECRETS.md)**

    ---

    messageSecret، مفاتيح حالات الاستخدام عبر HKDF، التفاعلات المشفَّرة، الاستفتاءات والأحداث، امتدادات الـ stanza.

    `APK 2.26.41.6`

-   :material-swap-horizontal: **[التشغيل المتبادل](WA_INTEROP.md)**

    ---

    التشغيل المتبادل للمحادثات مع أطراف ثالثة (معطّل حاليًا): استعلامات w:interop IQ، InteropMessage، نطاقات JID، الموافقة.

    `APK 2.26.41.6`

-   :material-shield-off: **[تجاوز الرقابة](WA_CENSORSHIP_CIRCUMVENTION.md)**

    ---

    وكيل WhatsApp Proxy، نفق Psiphon SOCKS، إشعار إلغاء الحظر، ترحيل التسجيل، ما هو غائب.

    `APK 2.26.41.6`

-   :material-view-dashboard: **[واجهة المستخدم المُدارة من الخادم](WA_SERVER_DRIVEN_UI.md)**

    ---

    Phoenix، Bloks، التدفقات الأصلية وWhatsApp Flows، صيغ الحمولة، الإجراءات، الأمان.

    `APK 2.26.41.6`

-   :material-account-off: **[السطح بلا حساب](WA_ACCOUNT_LESS_SURFACE.md)**

    ---

    شاشات ما قبل التسجيل، الروابط العميقة، المضيفات، المعرّفات، 97 مكوّنًا مُصدَّرًا.

    `APK 2.26.41.6`

-   :material-credit-card-outline: **[الدفعات](WA_PAYMENTS.md)**

    ---

    أنواع رسائل الدفع، طبقة بيانات اعتماد UPI/NPCI CL الهندية، معرّفات GraphQL doc_id، معالجة الرفض/الخطأ.

    `APK 2.26.41.6`

-   :material-account-child-outline: **[الحساب المُدار](WA_MANAGED_ACCOUNT.md)**

    ---

    الإشراف الأبوي (الراعي/المعال)، يختلف عن تفويض الأعمال BSP/Cloud-API.

    `APK 2.26.41.6`

-   :material-eye-off-outline: **[عرض لمرة واحدة](WA_VIEW_ONCE.md)**

    ---

    وضع علامة في الـ proto، تطبيق FLAG_SECURE، مهمة الحذف المحلي، حالة خطأ عدم التوفر.

    `APK 2.26.41.6`

-   :material-shield-bug-outline: **[اكتشاف تعديل العميل](WA_CLIENT_MOD_DETECTION.md)**

    ---

    سطح اكتشاف التعديل/العبث، مسبار ACRA العام للتعديلات، سطح هجوم WaEnhancer.

    `APK 2.26.41.6`

-   :material-bullhorn-variant-outline: **[القنوات والنشرات الإخبارية](WA_CHANNELS_NEWSLETTERS.md)**

    ---

    تدفق JID/متابعة القناة، دعوات المسؤولين، أنواع رسائل النشرة الإخبارية، بروتوكول IQ لـ xmlns=newsletter.

    `APK 2.26.41.6`

-   :material-poll: **[الاستفتاءات](WA_POLLS.md)**

    ---

    تاريخ إصدارات رسائل الاستفتاء (v2-v6)، نموذج خصوصية التصويت، لقطات النتائج، تجزيء الخيارات.

    `APK 2.26.41.6`

-   :material-sticker-emoji: **[الملصقات](WA_STICKERS.md)**

    ---

    أنواع رسائل الملصق/lottie/الحزمة، نية حزمة الطرف الثالث وعقد مزوّد المحتوى.

    `APK 2.26.41.6`

-   :material-calendar-star: **[الأحداث](WA_EVENTS.md)**

    ---

    أحداث على نمط التقويم، ردود RSVP المشفَّرة، دورة الحياة، نموذج الظهور.

    `APK 2.26.41.6`

-   :material-link-variant: **[روابط المكالمات](WA_CALL_LINKS.md)**

    ---

    روابط مكالمات الضيوف، مصافحة link_query/link_join، غرفة الانتظار، تخصيص JID للضيف، تسليم الترحيل/المفتاح.

    `APK 2.26.41.6`

-   :material-account-group: **[المجموعات والمجتمعات](WA_GROUPS_AND_COMMUNITIES.md)**

    ---

    بنية المجموعة مقابل المجتمع، `w:g2`/`w:gp2`، كتالوج كامل لعمليات MEX للمجموعات والمجتمعات، الدعوات، إعدادات المسؤول، موافقة الانضمام للمجتمع.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-domain: **[حسابات المؤسسات](WA_ORG_ACCOUNTS.md)**

    ---

    نموذج كيان حساب المؤسسة، تدفق الانضمام برابط دعوة + رمز OTP بالبريد الإلكتروني، عمليات `GraphQlOrgApi`/`OrgEmailCodeClient`، التمييز عن الحساب المُدار وتفويض Business API.

    `APK 2.26.45.10`

-   :material-robot-outline: **[وكيل Hatch/Muse AI](WA_HATCH_MUSE.md)**

    ---

    نقل VM لبوّابة Noise المُصادَق عليها، الحامل الأصلي + مصادقة SEV-SNP، بث noVNC لمتصفح الوكيل، مساحة العمل، هوية Vesta OPAQUE/استعادة PIN، الفئة المدفوعة، حكم إمكانية الوصول.

    `APK 2.26.41.6 / 2.26.45.10`

-   :material-briefcase-outline: **[تطبيق الأعمال](WA_BUSINESS_APP.md)**

    ---

    الفرق البنيوي بين APK الأعمال وWhatsApp الاستهلاكي — جذور حزم خاصة به، مكدس React Native، فرق المكتبات الأصلية، عدم تماثل معرّفات GraphQL/MEX doc_id.

    `APK 2.26.45.7 / 2.26.45.10`

-   :material-account-child-outline: **[حسابات المراهقين](WA_TEEN_ACCOUNTS.md)**

    ---

    تدفق مراجعة الراعي/الوصي لحساب القاصر، نموذج التنقل، بوابة التحقق من العمر، نتائج الموافقة/الرفض/تعذّر المراجعة.

    `APK 2.26.45.10`

-   :material-binary: **[ترميز العُقد الثنائية](WA_BINARY_NODE_ENCODING.md)**

    ---

    مُرمِّز stanza Binary-XMPP تحت طبقة النقل: أعلام الإطار، جدول بايت الوسم، تخطيط العقدة، ضغط النصوص، ترميز JID، قاموس الرموز v3.

    `APK 2.26.36.1 (re-verified 2.26.45.10, 2.26.47.6)`

-   :material-xml: **[Stanzas الـXML](WA_XML_STANZAS.md)**

    ---

    مجموعة استعلامات Smax RPC IQ للويب، توزيع stanza المدفوع من الخادم، كتالوج مساحات أسماء `xmlns` لأندرويد، بروتوكول `<call>` للمكالمات الصوتية، SyncD، إقران الرفيق.

    `WhatsApp Web 2.3000.1046183720 + Android 2.26.20.8`

-   :material-message-text-outline: **[امتدادات stanza الرسائل](WA_MESSAGE_STANZA_EXTENSIONS.md)**

    ---

    كتالوج سمات وعُقد فرعية لـ stanza الرسائل، عُقد `biz`/`meta`/`bot`/`hsm`/`reporting`، حصر توزيع يضم 34 معالجًا، جدول سوء استخدام المستدعي في Baileys.

    `APK 2.26.35.8 (re-verified through 2.26.47.6)`

-   :material-graphql: **[مرجع معرّفات استعلام GraphQL/Mex](WA_GRAPHQL_MEX_IDS.md)**

    ---

    كل `doc_id` معروف عبر أنظمة معرّفات الاستعلام الست الأصلية (`mex`، `www`، `facebook-schema`، `wamo`، `whatsapp-schema`، `whatsapp-client-persist`)، بالإضافة إلى تباين المعرّفات بين أندرويد والويب.

    `APK 2.26.49.6`

-   :material-cube-outline: **[مرجع المكتبات الأصلية](WA_NATIVE_LIBS.md)**

    ---

    جميع مكتبات `.so` الأصلية الـ79: الحجم، التصديرات، المصدر، تغطية فك التصريف، الغرض found/inferred — كل واحدة مع ملف `.zip` قابل للتنزيل للمصدر المُعاد بناؤه.

    `APK 2.26.49.6`

-   :material-wrench-cog-outline: **[منهجية وأدوات الهندسة العكسية](WA_RE_METHODOLOGY.md)**

    ---

    خط أنابيب التحليل الساكن وراء كل تقرير: استخراج مكتبات Superpack الأصلية دون جهاز، استرجاع الأسماء المُعتَّمة، إعادة بناء مخطط بروتوبف، فك التصريف الأصلي بالجملة.

    `APK 2.26.49.6`

</div>

!!! info "قريبًا"
    مزيد من التقارير قريبًا: مواضيع جديدة وتحديثات مع كل إصدار APK جديد.

## ساهِم

هل وجدت خطأً، تريد ميزة، أو موضوعًا لا يغطيه أي تقرير حتى الآن؟ افتح issue — إنها أسرع طريقة للمساهمة.

[:material-bug: الإبلاغ عن خطأ](https://github.com/7ucg/whatsapp-docs/issues/new?template=report_error.yml){ .md-button } [:material-lightbulb-on: اقترح ميزة](https://github.com/7ucg/whatsapp-docs/issues/new?template=feature_request.yml){ .md-button } [:material-plus-box: اطلب موضوعًا](https://github.com/7ucg/whatsapp-docs/issues/new?template=new_topic.yml){ .md-button }

## روابط

[:fontawesome-brands-github: GitHub](https://github.com/7ucg){ .md-button } [:material-source-repository: المستودع](https://github.com/7ucg/whatsapp-docs){ .md-button } [:material-package-variant-closed: velowa](https://github.com/7ucg/velowa){ .md-button } [:fontawesome-brands-discord: Discord](https://discord.gg/R77JyK2Fu6){ .md-button } [:fontawesome-brands-telegram: Telegram](https://t.me/wegschleifen){ .md-button } [:material-history: سجل التغييرات](CHANGELOG.md){ .md-button }

## كيفية قراءة التقارير

!!! success "found"
    مقروء مباشرة في كود APK المُفكَّك.

!!! warning "inferred"
    مُستنتج من سياق الكود أو التسمية. غير مؤكَّد وقت التشغيل.

!!! failure "(2.26.26.4, not re-verified)"
    منقول من إصدار APK أقدم. يُعامَل كمعلومة قد تكون قديمة.

ينتهي كل تقرير بجدول **التغييرات مقابل 2.26.26.4**. أسماء الفئات المُعتَّمة (مثل `C51530MtC`) تتغير مع كل إصدار.

## النطاق

- نظام الحظر: دورة حياة WFAC، استعلام GraphQL BizIntegrityQuery، درجات الثقة
- وضع علامة الاشتباه: متى، لماذا، الإشارات، الوقاية
- نظام الإبلاغ: stanzas الـSMAX، spam_list، أنواع التقارير
- تفاصيل XMPP: بنى الـstanza، قاموس الرموز الثنائي
- إشارات من جهة العميل: dhash، سرعة الرسائل، حدود البث، WaFA
- الإبلاغ، سلامة العميل، ربط الأجهزة، أسماء المستخدمين
