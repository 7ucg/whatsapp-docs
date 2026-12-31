<!-- src-sha1: 1820ab6020c0d3ef5f4612afd8373e12b635c8ad -->
# WhatsApp Meta AI — Full RE Report
**Версия:** 2.26.41.6 | **Дата:** 2026-10-17
**Область:** внутреннее устройство Meta AI — JID, маршрутизация, поля proto, запросы Hatch metadata, рендеринг ответов, почему Baileys не работает, исправление

---

## 1. Что такое Meta AI (технически)

Meta AI — это бот-контакт, адресуемый специальными bot JID (server `bot`), с bot-специфичными полями proto на обычных типах сообщений и отдельным JSON-каналом запросов ("Hatch metadata"), переносимым внутри `ProtocolMessage`. Все утверждения — результат статического анализа декомпилированного APK. Уровень достоверности: **found** = прочитано в коде, **inferred** = выведено из кода, **unknown** = не выяснено.

Имена в этом отчёте, обфусцированные в 2.26.26.4 (`C1A2`, `B2Y`, `B2C`, `Azz`, `C26654Bv8`), были повторно определены по устойчивым опорным точкам; под этими именами они не существуют в 2.26.41.6.

Примечание 2.27.2.2: обфусцированные id снова изменились. Этот отчёт сохраняет свои id из 2.26.41.6; все id, повторно определённые для 2.27.2.2, перечислены в 13.1 и помечены inline. Версия в заголовке не повышена: разделы, не перепроверенные для 2.27.2.2, перечислены в 13.6.

| Сущность | Имя в 2.26.41.6 | Роль |
|--------|----------------|------|
| BotJid | `C24770wv` | класс JID, server `"bot"`, type 26, числовая строка 1-20 символов, без ведущего 0 |
| Константы bot JID | `AbstractC34361Xw` | константы и множества Hatch / Fallback / LID |
| Отображение JID | `AbstractC24760wu` | отображение bot ↔ LID, конвертация исходящего целевого адреса |
| Гейтинг | `C39311it` | гейтинг по feature-флагу для каждого JID (`A0E(Jid)`) |
| Менеджер запросов Hatch | `HF1` (`HatchMetadataRequestManager`) | JSON-запросы, карта ожидающих |
| Строитель proto Hatch | `Hf6` | строит `ProtocolMessage.aiMetadataOperation` |
| Message | `C30628DTw` | proto `Message` |
| WebMessageInfo | `C30626DTu` | proto `WebMessageInfo` |
| ProtocolMessage | `BD3` | proto `ProtocolMessage` |
| MessageContextInfo | `C30624DTs` | содержит `botMetadata` |
| BotMetadata | `C30615DTj` | метаданные бота для каждого сообщения |
| Запись профиля бота | `C199348dm` | имя, описание, строка persona ID, миниатюра |

---

## 2. JID Meta AI

### 2.1 JID, найденные в коде

| Константа | Класс | Роль | Уровень |
|----------|-------|------|------|
| `1807055946647697` | `C24770wv` (`bot`) через `AbstractC34361Xw.A00` | **Hatch**, основной. Профиль по умолчанию строится в `C223219iv` из данных флага **26190** | found |
| `1807055946647698` | `C24770wv` (`bot`) через `AbstractC34361Xw.A01` | Fallback. Гейтится флагом 27083 (изменилось в 2.27.2.2: гейта по флагу нет, `X/0wi.A0g` возвращает для него true; см. 2.4, 13.2) | found |
| `165332417282214` | `C14080dr` (server `"lid"`) через `AbstractC34361Xw.A02` | LID-эквивалент `…698` | found |
| `1807055946647696` | нет | Manus (legacy в 2.26.26.4): **отсутствует** в 2.26.41.6 (в `smali*`/`assets` 2.27.2.2 буквального совпадения по-прежнему нет) | found (absent) |
| `1807055946647699` | `AbstractC33210EdN.A00` (`C24770wv`), а также `A01` = `DeviceJid` device 0 | JID bot-сервера, используемый как цель сессии/устройства для "bot envelope" (обработчик запроса синхронизации CoEx v2 `C53148Nnt` шифрует payload синхронизации на своё основное устройство, лог `coexv2 attached bot envelope`), добавляется в наборы устройств-получателей (`C12M`), а также обрабатывается как bot-отправитель в обработке повторных receipt-квитанций (`C33020EaI`). Не является чат-персоной | found (usage); назначение сверх этого — inferred |
| `2942131436135992` | `AbstractC24760wu.A00` (`C24770wv`) | JID встроенной записи профиля "Meta AI" по умолчанию (`C9i5.A00`: имя `Meta AI`, текст вступления по умолчанию). Входит в тест bot-JID `AbstractC24760wu.A07` вместе со следующей строкой | found |
| `867051314767696555` | `AbstractC24760wu.A01` (singleton-набор, `C24770wv`) | Второй элемент теста `A07` bot-JID (`A07(jid)` = `C24770wv` равен `…135992` или входит в этот набор); `A07` используется в `AbstractC199328dk.A00` (предикат класса JID). Дальнейшее назначение не выяснено | found (usage), назначение неизвестно |
| `17015557208` | `AbstractC24760wu.A04` | Строка пользователя-телефона. `A04(jid)` истинно для LID `165332417282214` или для этого пользователя-телефона; используется с `A03` (любой bot JID `C24770wv`, либо PN в диапазонах 13135550000-13135559999 / 13165550000-13165550099) в `E76.A00` (класс 10 против 1) и в предикате отбора `C736539v.ARO`. Читается как идентичность PN Meta AI; что делают с ней эти два потребителя — не выяснено | found (usage), назначение неизвестно |

Наборы в `AbstractC34361Xw`: `A05 = {…697, …698}`; `A03 = {…697, …698, 165332417282214}`; карта `A04`: `…697 → […697]`, `…698 → […698, 165332417282214]`. (2.27.2.2: та же форма в `X/1w7`, `A05` содержит две строки пользователей; id остальных строк JID в 2.27.2.2 — в 13.1, плюс один новый JID `1273596044787272`, 13.2.)

Тип JID: в отчёте по 2.26.26.4 все четыре были перечислены как `@s.whatsapp.net`. В 2.26.41.6 bot JID — это `C24770wv` с `getServer() = "bot"`; групповой/LID-вариант — `C14080dr` с server `"lid"`. Не `s.whatsapp.net` (found).

Таблица номер телефона → bot-FBID: `AbstractC199338dl.A00` (`HashBiMap`, 1313555xxxx → FBID, около 200 записей, например `13135550002 → 867051314767696`). Используется `C0DZ.A08(UserJid)` (`convertPNJidtoBotJidIfExists`) (found).

### 2.2 Конвертация маршрутизации

```java
// AbstractC24760wu.A01  (getRemoteTargetJidForOutgoingMessage)
if (A08(jid))   // LID jid with user 165332417282214
    return new C24770wv("1807055946647698");
else            // phone jid
    return C0DZ.A08((UserJid) jid);   // PN -> bot JID via AbstractC199338dl table

// AbstractC24760wu.A00
if (jid is bot "1807055946647698") return new C14080dr("165332417282214");  // bot -> LID
if (jid is bot)                      return C0DZ.A07(userJid);              // bot -> phone jid
```

Найдено: bot JID `…698` ↔ LID `165332417282214`; bot-контакты с номером телефона отображаются на bot JID. Метод выдаёт утверждение "needs FBID migration" (found).

### 2.3 Суффикс `$1`: изменился

Отчёт по 2.26.26.4 помещал `$1` на маршрутизационный JID ("wire format", `C1A2.A00()/A01()`). В 2.26.41.6 не найдено:
- Ни одна функция маршрутизации не добавляет `$1` к JID. Конвертация из 2.2 даёт обычные bot JID.
- `$1` добавляется к строке persona ID, хранящейся в записи профиля бота: `C24121Ab2` делает `personaIdString = botFbid + "$1"`; `C223219iv` жёстко задаёт `"1807055946647697$1"` для профиля Hatch по умолчанию (found).
- Эта строка (`C199348dm.A0A`) — то, что `C33473Ehf.A0G` записывает в `BotMetadata.personaId` (found).

Таким образом, `$1` принадлежит persona ID, а не целевому JID.

### 2.4 Определение isMetaAI

```java
// C39311it
boolean A02() {                       // Hatch
  if (!BRD() || capability("ai_hatch_integration_enabled")) return flag(26189);
  return false;
}
boolean A0E(Jid jid) {
  if (jid == HATCH_697)                 return A02();
  if (jid == FALLBACK_698 || jid == LID_165332417282214) {
    if (!BRD() || capability("ai_maiba_wass_migration_receiving_enabled")) return flag(27083);
  }
  return false;
}
```

Ветка Manus (флаг 25119) отсутствует. Значение `BRD()` и поиска capability (`C09L.A04`) не выяснено (unknown).

Изменено в 2.27.2.2 (found): гейт для каждого JID — `X/0wi.A0g(Jid)`. Hatch `…697` → `A07()` (сначала проверяется строка capability `ai_hatch_integration_enabled`, затем prop **26189** = `0x664d`, как и раньше). Fallback `…698` и LID `165332417282214` → `true` без поиска флага или capability; условия `ai_maiba_wass_migration_receiving_enabled` / 27083 из 2.26.41.6 в этом методе нет. `ai_maiba_wass_migration_receiving_enabled` добавляется в список feature-строк безусловно (`X/Pef`).

---

## 3. Feature-флаги

| ID флага | Использование в 2.26.41.6 | Уровень |
|---------|------------------|------|
| **25119** | Встречается только в таблицах флагов (`C06510El`, значение по умолчанию `false` в `C08J`). Читатель не найден. Старое имя `ai_bot_integration_enabled` как строка не найдено (2.27.2.2: по-прежнему только в таблицах, совпадений по строке нет) | found |
| **26189** | Гейт Hatch в `C39311it.A02()`. По умолчанию `false` (`C08J`) (2.27.2.2: гейт — `X/0wi.A07()`, тот же prop `0x664d`) | found |
| **27083** | Гейт Fallback / LID в `C39311it.A0E()`. По умолчанию `false` (изменилось в 2.27.2.2: только в таблицах, читателя нет; гейт его больше не использует, см. 2.4) | found |
| **26190** | JSON-конфигурация (`name`, `description`, `profile_thumb`) для профиля Hatch по умолчанию, читается в `C223219iv` (2.27.2.2: читается в `X/389`, который также жёстко задаёт `1807055946647697$1`) | found |
| **37227** | `C39311it.A03()`; `A05() = A02() && A03()`. Когда истинно, capability `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) анонсируется для Hatch (см. 5); `A05` также гейтит телеметрию/UI коннектора (`C28147CLx`, `C1427261o`, `C36186FnU`) (2.27.2.2: имя `ai_hatch_connectors_enabled`, гейт `X/0wi.A0E()`, см. 13.3) | found |
| **37852** | `C39311it.A0A() = A02() && flag`. Анонсирует `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77); также гейтит доступность коннектора (`AbstractC26695Bhv`) (2.27.2.2: имя `ai_hatch_secure_credentials_enabled`, гейт `X/0wi.A0Y()`) | found |
| **37054** | `C39311it.A0B() = A02() && flag`. Анонсирует `HATCH_ARTIFACT_CARD_ENABLED` (79); также читается `HatchSpacesSync` и `C7WL` (2.27.2.2: имя `ai_hatch_space_enabled`, гейт `X/0wi.A0a()`) | found |

Строки `ai_hatch_integration_enabled`, `ai_maiba_wass_migration_receiving_enabled` не являются именами флагов. Это записи списка feature-строк, построенного из флагов 26189 / 27083 в `C25056AqU` (рядом с `username_supported`, `post_status_in_companion`, ...); `ai_fbid_migration_receiving_enabled` добавляется безусловно. Получатель и назначение списка не проверены.

---

## 4. Поля Proto

### 4.1 Message (`C30628DTw`), верхний уровень

| Поле | Номер | Тип | Использование |
|-------|--------|------|-----|
| `botInvokeMessage` | **67** | `BD2` (одно поле `message` = 1) | Исходящее сообщение, обёрнутое для бота; задаётся в `F2K`, `C33284Eea` |
| `botTaskMessage` | **100** | `BD2` | Задача бота |
| `botForwardedMessage` | **104** | `BD2` | Оборачивает сообщение, содержащее `richResponseMessage`; задаётся в `F3E` |
| `richResponseMessage` | **97** | `DSY` | Ответ AI. Поля: `messageType` 1, `submessages` 2, `unifiedResponse` 3, `originalRecipientMetadata` 5 (2.27.2.2: класс `C7wZ`, тот же номер 97; также объявлен `contextInfo` **4**, а `field1` = enum `AIRichResponseMessageType`, значения не восстановлены) |
| `botPlatformRegistrationSuccessMessage` | **131** | `BD2` | Присутствует |
| `botGroupParticipantMessage` | **137** | `BD2` | Присутствует |
| `messageContextInfo` | **35** | `C30624DTs` | Содержит `botMetadata` |
| `protocolMessage` | **12** | `BD3` | Содержит `aiMetadataOperation` (31) |

Поле **77** — это `commentMessage`, а не `richResponseMessage` (в отчёте по 2.26.26.4 было 77; это неверно для данной сборки и согласуется с отдельным исследованием richResponseMessage: 97). 2.27.2.2: 67 / 97 / 100 / 104 / 131 / 137 / 35 / 12 и `ProtocolMessage.aiMetadataOperation` 31 повторно прочитаны в proto 2.27.2.2; `botInvokeMessage` и др. — это `FutureProofMessage` (единственное поле `message` = 1) (found).

### 4.2 WebMessageInfo (`C30626DTu`), а не ContextInfo

Отчёт по 2.26.26.4 перечислял эти поля как поля ContextInfo. В 2.26.41.6 они находятся в `WebMessageInfo`:

| Поле | Номер | Тип | Использование |
|-------|--------|------|-----|
| `botMessageInvokerJid` | **58** | string | Задаётся в `C34385EwW` из `C0DZ.A09(userJid)` (пользователь основного устройства инициатора) |
| `isSupportAiMessage` | **70** | bool | Задаётся в `C34378EwP.C57`, когда у сообщения установлен бит флага `268435456` и проходит проверка; считывается обратно в `C59`. Совместно с `is1PBizBotMessage` (**56**) |
| `supportAiCitations` | **72** | repeated message | Цитирования |
| `botTargetId` | **73** | string | У клиента нет писателя: `botTargetId_` встречается только как значение по умолчанию конструктора и в таблице схемы `C30626DTu`, никогда не присваивается в других местах (грепп по всему исходнику) |
| `agentId` | **47** | string | Присутствует, не анализировалось |

2.27.2.2: те же номера и типы находятся в `DAr` (`WebMessageInfo`: `key` 1, `message` 2) в proto 2.27.2.2; `agentId` 47 и `is1PBizBotMessage` 56 там тоже есть (found). Появляются ли эти поля WebMessageInfo и как именно на проводе — не проверено (unknown). Утверждение "`true` для всех сообщений Meta AI" не подтверждается: поле задаётся в зависимости от флага сообщения, а не безусловно.

### 4.3 MessageContextInfo (`C30624DTs`)

| Поле | Номер | Тип |
|-------|--------|------|
| `botMessageSecret` | **6** | bytes |
| `botMetadata` | **7** | `BotMetadata` (`C30615DTj`) |
| `teeBotMetadata` | **17** | bytes |

### 4.4 BotMetadata (`C30615DTj`)

| Поле | Номер | Тип | Использование |
|-------|--------|------|-----|
| `personaId` | **2** | string | Из записи профиля бота (`C199348dm.A0A`), например `1807055946647697$1`. Не фиксированное `"meta_ai"` |
| `pluginMetadata` | **3** | `DTL` | Конфигурация плагина |
| `invokerJid` | **5** | string | Инициатор |
| `aiConversationContext` | **20** | bytes | Состояние диалога |
| `botResponseId` | **26** | string | ID ответа |

Прочие присутствующие поля (имена взяты из `*_FIELD_NUMBER`, типы не читались): `suggestedPromptMetadata` 4, `searchMetadata` 6, `memuMetadata` 7, `timezone` 8, `modelMetadata` 10, `messageDisclaimerText` 11, `progressIndicatorMetadata` 12, `capabilityMetadata` 13, `imagineMetadata` 14, `memoryMetadata` 15, `renderingMetadata` 16, `botMetricsMetadata` 17, `botLinkedAccountsMetadata` 18, `richResponseSourcesMetadata` 19, `botPromotionMessageMetadata` 21, `botModeSelectionMetadata` 22, `botQuotaMetadata` 23, `botAgeCollectionMetadata` 24, `conversationStarterPromptId` 25, `verificationMetadata` 27, `unifiedResponseMutation` 28, `botMessageOriginMetadata` 29, `inThreadSurveyMetadata` 30, `botThreadInfo` 31, `sessionTransparencyMetadata` 33, `botDocumentMessageMetadata` 34, `botGroupMetadata` 35, `botRenderingConfigMetadata` 36, `botInfrastructureDiagnostics` 37, `aiMediaCollectionMetadata` 38, `commandMetadata` 39, `resolvedToolCallMetadata` 40, `subscriptionUpsellMetadata` 41, `pttPromptMetadata` 42, `botHistoryShareMetadata` 43, `responseStoppedByUser` 44. Добавлено после этого списка (proto 2.27.2.2, `C0257DAw`, found): `interjectionMetadata` 45 (уже в 2.26.49.6; первая версия не проверена), `responsePartMetadata` **46** (`D2J`, `morePartsExpected` bool = 1), `promptTemplateMetadata` **47** (`C7w7`, `promptKey` string = 1), `streamPhase` **48** (enum `DdE`, значения не восстановлены). 46-48 новые относительно 2.26.49.6; сборка Business получила те же три. Значение `streamPhase` и поведение сервера для `morePartsExpected` неизвестны; связь с потоковыми rich response выведена (inferred) только из имён. Поля 2, 3, 5, 20, 26 сохраняют номера и типы в 2.27.2.2.

`personaId` заполняется в `C33473Ehf.A0G`; метод возвращается раньше, если у профиля нет строки persona.

### 4.5 PluginMetadata (`DTL`)

| Поле | Номер | Тип | Значение |
|-------|--------|------|-------|
| `provider` | **1** | int32 | ID провайдера |
| `pluginType` | **2** | enum `C4E0` | См. ниже |
| `profilePhotoCdnUrl` | **4** | string | |
| `referenceIndex` | **6** | | |
| `expectedLinksCount` | **7** | | |
| `pluginVersion` | **8** | | |
| `parentPluginType` | **11** | | |
| `faviconCdnUrl` | **13** | | |

Изменено в 2.27.2.2 (found, smali `X/D9x`, enum'ы `X/Dbp`, `X/2AW`): поле 2 `pluginType` (и `parentPluginType` 11) проверяется по enum только с `REELS` = 1 и `SEARCH` = 2; поле 1 `provider` — enum `SearchProvider` {`BING` 1, `GOOGLE` 2, `SUPPORT` 3}, а не свободный int32. Также в сообщении есть `thumbnailCdnUrl` 3, `searchProviderUrl` 5, `searchQuery` 9. Поэтому 18-значный список ниже недействителен для `pluginType`: связь между этим списком и данным полем снята (research archive относит эти имена к другому enum). Сохранено как прочтение 2.26.41.6:

Константы `C4E0` (значение = ординал конструктора; равенство номеру proto — inferred): UNSET 0, ANIMATE 1, BACKDROP 2, EDIT 3, EDIT_FLASH 4, FEELS 5, FLASH 6, FLASH_TO_BASE 7, **IMAGINE 8**, **MEMU 9**, REIMAGINE 10, RESTYLE 11, SAM 12, STICKERS 13, VIDEO 14, **MEMU_AND_IMAGINE 15**, MEMU_STICKERS 16, IMAGINE_USER_UPLOADED_IMAGE 17. Старые значения 8/9/15 не изменились; enum стал больше. (Заменено абзацем 2.27.2.2 выше.)

### 4.6 oneof Action (`C61331Rfl`, enum-случай `EnumC61601RkN`)

| Номер | Случай | Уровень |
|--------|------|------|
| 1 | `ASK_META_AI_ACTION` | found |
| 2 | `CREATE_A_TASK_ACTION` | found |
| 3 | `CREATE_A_POLL_ACTION` | found |
| 0 | `ACTION_NOT_SET` | found |

Это oneof из полей действия, а не простой value-enum. Где он встраивается — не отследовано (unknown). 2.27.2.2: четыре имени по-прежнему присутствуют (`ASK_META_AI_ACTION`, `CREATE_A_TASK_ACTION`, `CREATE_A_POLL_ACTION` в `X/Xvt` и `X/Y9C`, `ACTION_NOT_SET` в `X/Y9C`); номера не перечитывались.

### 4.7 AI metadata operation (носитель Hatch)

| Сообщение | Поле | Номер | Тип |
|---------|-------|--------|------|
| `ProtocolMessage` (`BD3`) | `aiMetadataOperation` | **31** | `C25754B9o` |
| `C25754B9o` | `hatchMetadataSync` | **1** | `BB2` |
| `C25754B9o` | `bizAiMetadataSync` | **2** | `C156236jd` (`serverEvent` = 1) |
| `BB2` | `data` | **1** | bytes |
| `BB2` | `timestampMs` | **2** | int64 |
| `BB2` | `requestId` | **3** | string |

Изменённая форма в 2.27.2.2 (found, proto): `ProtocolMessage` (`C0259DAy`) 31 → `D4K` { `hatchMetadataSync` 1 → `HatchMetadataSync` { `data` 1 bytes, `timestampMs` 2 int64, `requestId` 3 string }, `bizAiMetadataSync` 2 → `C7w5` }. `C7w5` теперь oneof `operation` { `C7wA` = 1 }, `C7wA` — oneof `event` { `C8G6` (enum-тип) = 1, `C7w4` = 2 }; имя `serverEvent` из 2.26.41.6 не восстановлено (экстрактор показывает `operation__1`/`event__1`/`event__2`).

---

## 5. Протокол запроса (Hatch metadata)

Запросы строит `HF1` (`HatchMetadataRequestManager`), класс-корутина `HatchMetadataRequestManager$sendRequest$2`. JSON-конверт отличается от 2.26.26.4: `method` и `params` вложены внутрь `payload`. 2.27.2.2: менеджер — необфусцированный `com/whatsapp/bot/infra/message/aimetadata/HatchMetadataRequestManager` (smali_classes12); литералы конверта `version`, `type`, `req`, `payload`, `method`, `params`, `accepts_encoding`, `gzip` подтверждены повторно (строитель `X/O4A`).

```json
{
  "version": 1,
  "type": "req",
  "payload": {
    "method": "<method_name>",
    "params": { },
    "accepts_encoding": ["gzip"]
  }
}
```

`params` и `accepts_encoding` опциональны (found). ID запроса отсутствует в JSON; это `BB2.requestId` (случайная строка из `C20F.A0x()`).

Путь отправки (found):
```
HF1.A01(jid, method, ..., params, viewMode, timeoutMs)
  → sendRequest$2: registers onPart callback in A03[requestId] = GuR(method, onPart)
  → JSON → bytes
  → C02381: A04[requestId] = continuation
  → GwX "HatchMetadataSyncHelper/sendMetadataToHatch" → C37393GKy(jidTo, 138, timestampMs)
       .A02 = payload bytes, .A01 = requestId, .A0M = viewMode
  → Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
```

- Ожидающие запросы: `HF1.A04` (`ConcurrentHashMap`, requestId → continuation) и `HF1.A03` (requestId → `GuR`). Обе очищаются в `finally` (изменилось в 2.27.2.2: по-прежнему два `ConcurrentHashMap` — `A03` (→ состояние запроса `X/NQx`) и `A04` (→ ожидающая запись `X/0P3`), но завершение выставляет флаг `NQx` и удаляет только из `A04`; `remove` для `A03` не найден, удаление в другом месте неизвестно). Отчёт по 2.26.26.4 называл только одну карту `A02`.
- Таймаут: возвращает `GDB.A00` и логирует `HatchMetadataRequestManager/sendRequest timed out method=` (2.27.2.2: эта строка лога находится в `X/OvH`).
- Целое число `138`, передаваемое в `C37393GKy`, не выяснено (unknown).
- Носитель — `ProtocolMessage.aiMetadataOperation` (поле 31), а не обычное чат-сообщение (изменилось).
- Пакет `com.whatsapp.bot.infra.message.aimetadata` содержит классы `Ideas*Wire` / `Idea*Wire` (found). Их связь с именами методов — только inferred; имена методов не были перечислены исчерпывающе.
- Сторона приёма, завершающая `A04`, не отследована. Сопоставление ответа с `requestId` выведено (inferred) из карты `A04` и `BB2.requestId`. 2.27.2.2 добавляет сторону декодирования (found, `X/OXp`): тип сообщения `res` с `status`, `method`, `error`, `error_code` и тип `event` с `name`, `ts_ms`, `seq`; payload размером более 60000 байт отбрасывается (лог `payload over 60000 bytes; dropping`). Имена событий (enum `X/N4Y`): `agent.status`, `hitl.approval_record`, `identity.updated`, `notification`, `activity.updated`, `browser_task.presentation`, `ideas.snapshot`. Новы ли лимит 60000 байт и `gzip` в 2.27.2.2 — неизвестно (сравнения с 2.26.41.6 нет).

Утверждение **"нет собственного XMPP-namespace"**: в отследованном пути не видно обработки `w:ai` / `wa:ai`; вывод по отсутствию, без исчерпывающей повторной проверки.

**Анонс capability (found, `C33284Eea`; 2.27.2.2: строитель `X/DCv.CeM`, enum `X/2Aa`, см. 13.3):** когда цель — JID Hatch `…697` (`AbstractC34361Xw.A00`) и гейт проходит, клиент строит `DPJ` (одно repeated enum-поле `capabilities` = 1, значения `EnumC32144E2q`), и `C33473Ehf.A06` записывает его в `BotMetadata.capabilityMetadata` (13) исходящего сообщения, вместе с `BotMetadata.timezone` (8) = ID `TimeZone` устройства. Capability, добавляемые по гейту:

| Гейт | Capability (номер enum) |
|------|--------------------------|
| `C39311it.A04()` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |
| флаг **37227** | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| флаг **37852** | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| `C39311it.A0D(userJid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| флаг **37054** | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| `C39311it.A09()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |

Номера — это второй аргумент конструктора enum; их равенство номерам proto — inferred (все шесть номеров перечитаны в `X/2Aa` 2.27.2.2: 72, 76, 77, 78, 79, 81, без изменений). В enum также перечислены capability rich-response (`RICH_RESPONSE_TABLE`, `RICH_RESPONSE_CODE`, `AI_MEMORY`, `PROGRESS_INDICATOR`, ...).

**Примеры запросов (found, ключи `params` прочитаны в местах вызова; цель — JID Hatch `…697`, если место вызова не использует JID разговора):**

| `method` | `params` |
|----------|----------|
| `ideas.detail` | `{"ideaCardId": "<id>"}` (изменилось в 2.27.2.2: литерал `ideas.detail` не найден; карточки идей запрашиваются через `HatchIdeasApiImpl`/`HatchIdeasVmClient` с `GET /api/idea-cards?iconPalette=color` и `/api/idea-cards/<id>`; идёт ли этот VM-транспорт по каналу Hatch metadata — неизвестно) |
| `ideas.execute` | строится в `HatchIdeasManager$execute$job$1` (ключи не прочитаны); прикреплён callback `onPart` (2.27.2.2: литерал в `X/QzQ`, в том же классе ключи `selectedItems`, `ideaCardId`, `locale`; роль каждого не отслежена) |
| `ideas.complete_all` | `IdeasCompleteAllParamsWire`, сериализуется в JSON; прикреплён callback `onPart` (изменилось в 2.27.2.2: литерал `ideas.complete_all` и строка `IdeasCompleteAllParamsWire` не найдены) |
| `channel.bootstrap` | `{"sections": [ ... ]}` |
| `hitl.approval.decide` | `{"approval_id": "...", "decision": "...", "always_scope": "..."}` (`always_scope` только когда непусто) (2.27.2.2: `HatchApprovalDecider$decide$1` также пишет `credential_id`; когда именно — не отслежено) |
| `hitl.payment.select` | `{"approval_id": "...", "payment_id": "..."}` |

Форма байтов в `BB2.data` (форма найдена, примеры значений):

```json
{"version":1,"type":"req","payload":{"method":"ideas.detail","params":{"ideaCardId":"<id>"},"accepts_encoding":["gzip"]}}
```

`accepts_encoding` записывается только когда у вызывающего `acceptsGzipResponse` истинно; `params` — только когда не null. Callback `onPart` регистрируется в `A03` только когда вызывающий его передаёт.

**Чат-сообщение боту (найденные части):**
- Исходящий `Message` переоборачивается в `Message.botInvokeMessage` (`F2K`, `C33284Eea`), обёртка `BD2` хранит сообщение в поле 1. В `F2K` обёртывание пропускается (сообщение задаётся напрямую), когда `C13S.A00()` ложно, `A10` сообщения ложно, или включён флаг **10646** (found). 2.27.2.2: та же трёхчастная проверка находится в `X/Emr` (`X/18n.A00()`, флаг сообщения `A11`, prop `0x2996` = 10646 должен быть выключен) непосредственно перед установкой `botInvokeMessage_`.
- `BotMetadata` строится `C33473Ehf.A0E` / `A0G`. `A0G` ищет запись профиля для целевого bot JID (`C199358dn.A06(userJid)`, строка persona `C199348dm.A0A`); если эта строка пуста, метод возвращается без записи bot metadata, иначе задаёт `personaId` (2) и, если присутствует, `suggestedPromptMetadata` (4) и дальнейшие подсообщения. Строка persona сохраняется при создании записи профиля (`C24121Ab2` строит `<id>$1`; `C223219iv` жёстко задаёт `1807055946647697$1` для Hatch; 2.27.2.2: жёстко заданный `1807055946647697$1` находится в `X/389`, строитель `C24121Ab2` не определён повторно). Приходится ли `messageContextInfo` на внешний `Message` или на сообщение внутри `botInvokeMessage` — не выяснено.
- `botMessageInvokerJid` / `isSupportAiMessage` задаются на `WebMessageInfo` хуками D36 (`C34385EwW`, `C34378EwP`).

---

## 6. Протокол ответа

### 6.1 Транспорт

Не перепроверено, как было заявлено в 2.26.26.4 ("обычные сообщения с байтами `hatchMetadataSync`", класс `Azz`). Найдено: `hatchMetadataSync` находится в `C25754B9o` внутри `ProtocolMessage.aiMetadataOperation`. Ответы Hatch, предположительно, приходят тем же путём и сопоставляются по `requestId` (inferred). Запросы Hatch — это вызовы метода; не показано, что это путь обычных чат-ответов.

### 6.2 Потоковая передача / чанки: не поддерживается, как описывалось

Таблица из 2.26.26.4 (`chunkOrder`, `isLastChunk`, `clientStreaming`, `serverStreaming`, `streamingSidecar`) как единый механизм потоковой передачи Meta AI не поддерживается в 2.26.41.6:

| Поле | Где находится в 2.26.41.6 |
|-------|--------------------------|
| `chunkOrder` | `C25834BCt` поле **7** (уведомление синхронизации истории, `syncType`/`progress`/`oldestMsgInChunkTimestampSec`) и `C25838BCy` поле **5** (синхронизация истории) |
| `isLastChunk` | `C55285Ou6` поле **8** (сообщение с `attestationBundles`, `teeModelConfig`, `violationSignal`; относится к TEE) |
| `streamingSidecar` | поле **18** в сообщениях изображение/видео/аудио (`C30607DTb`, `DTR`, `DTX`, `C30614DTi`) |
| `clientStreaming`, `serverStreaming` | как поля proto не найдены |

Перепроверка 2.27.2.2 (found): `chunkOrder` по-прежнему только в `HistorySyncNotification` (7) и payload синхронизации истории (`DAY`, 5); `isLastChunk` только в `C0479PYe` (8); `streamingSidecar` 18 в медиа-сообщениях; `clientStreaming`/`serverStreaming` нет ни в одном сообщении proto 2.27.2.2 (smali: только `DescriptorProtos$MethodDescriptorProto`). Новые `BotMetadata` 46-48 (`morePartsExpected`, `promptKey`, `streamPhase`) — единственные поля частей ответа рядом с этой темой; их семантика неизвестна (см. 4.4).

Пересборка чанков ответов Meta AI не найдена. Что существует для Hatch: `GuR(method, onPart)` — callback `onPart` на каждый запрос (found); что он несёт частичные результаты — выведено (inferred) из имени.

### 6.3 Rich response (поле 97)

`richResponseMessage` (`DSY`) = поле **97** в `Message`. Классы рендеринга существуют: `AiRichResponseFooterView` и `UnifiedResponseActionHandlerFactory` (пакет `com.whatsapp.conversationrow.botrichresponse`) (found). Цитирования: `WebMessageInfo.supportAiCitations` (72). Типы содержимого (изображения, таблицы, код) здесь не перепроверялись; см. отдельное исследование richResponseMessage.

### 6.4 Индикатор набора текста

Исходящий (found, `C199098dN.A01`, лог `HandleMeComposing/handleComposing`): стандартный XMPP chat state, собственного namespace в прочитанном коде нет.
- Обычный случай (бот не упомянут, либо bot JID разрешён в JID по умолчанию): `<chatstate to="[chat]"><composing [media="audio"]/></chatstate>`.
- Бот упомянут в чате: `<chatstate to="[chat]"><bot jid="[botJid]"/><composing [media="audio"]/></chatstate>`.
- Отправляется через `C10140Tq.A0X` с IQ-type int 4. (2.27.2.2: `X/Ar4` / `X/Ar5` содержат строки лога `HandleMeComposing/...` и литералы `chatstate`, `composing`, `paused`, `to`, `media` со значениями `audio` и `sticker`, а также `bot` с атрибутом `jid`; значения `media` `sticker` в описании 2.26.41.6 нет. Входящий обработчик `C40511kx` не определялся повторно.)

Входящий (found, обработчик станзы `C40511kx`): `<chatstate>` с потомком `composing` (опциональный `media`) вызывает общий callback набора текста с `from`/`participant`; `paused` вызывает callback паузы. В этом обработчике не найдена bot-специфичная ветка, так что `composing` от bot-JID идёт тем же путём, что и от любого контакта (inferred; серверная станза "бот набирает текст" не наблюдалась). `BotMetadata.progressIndicatorMetadata` (12) и capability `PROGRESS_INDICATOR` существуют как отдельный внутрисообщенческий механизм прогресса (только имена, не отследовано).

### 6.5 Синхронизация профиля бота

`BotProfileSyncManagerImpl` (`com.whatsapp.bot.home.sync`) планирует `BotProfileForChatListWorker` в `A03()`: запрос WorkManager с тегом `BotProfileSyncManager` и `setBackoffCriteria(policy, 1, MINUTES)` с ограничением (значение типа не выяснено). 1 минута — это **backoff** повторных попыток, а не период (2.27.2.2: вызов строителя с `MINUTES` и `1` и тег `BotProfileSyncManager` находятся в `BotProfileSyncManagerImpl`; метод строителя обфусцирован, поэтому "backoff" читается по форме вызова, inferred). 2.27.2.2: `BotProfileForChatListWorker` пропускает бота, чей кэшированный профиль моложе `0x5265c00` мс (24 ч; лог `bot profile is fresh`) (found). Формулировка 2.26.26.4 "каждую ~1 минуту" не подтверждается (изменилось). `A02(groupJid, userJid)` запрашивает один профиль (`requestBotProfileResult`). Не часть обычной синхронизации списка контактов (не изменилось).

Запись профиля `C199348dm`: тип бота (`C1XY`), jid, отображаемое имя (`A09`), описание (`A07`), строка persona (`A0A`), миниатюры, timestamp.

### 6.6 Строки типа бота

`C718732k.A00(String)` отображает: `meta_ai`, `meta_ai_thread`, `tee_meta_ai_group`, `side_chat`, `manus`, `hatch`, `muse`, `third_party`; всё остальное становится `AnonymousClass399(str)`. Это метки типа бота (также используются в UI-фильтрах), а не значения `BotMetadata.personaId` (found). 2.27.2.2: маппер (`X/3Kf`) также перечисляет `group_muse`, `warp` и `caravan`; существовали ли они в 2.26.41.6 — не проверено (список выше прочитан там).

---

## 7. Хранение

- `MetaAiMemoryStore`: класса с таким именем в 2.26.41.6 нет. Найденный эквивалент — таблица `meta_ai_memory`, создаваемая классом схемы `C23621AHm` (found): `memory_id` TEXT, `memory_content` TEXT, `bot_jid_row_id` INTEGER, индекс `meta_ai_memory_memory_content_index` на `memory_content`. Какой файл базы данных её хранит — не выяснено. (2.27.2.2: та же таблица, столбцы и индекс, класс схемы теперь `X/CNw`; pref раскрытия для голосового звонка `meta_ai_memory_disclosure_seen` находится в `X/EXG`; `MemoryDeprecatedActivity` по-прежнему присутствует.) Связанное (found): `com.whatsapp.bot.botmemory.MemoryDeprecatedActivity` (UI; в названии упоминается deprecated), SharedPrefs `meta_ai_memory_disclosure_seen` (экран дизайна голосового звонка, `C29434Cpx`), capability-enum'ы `AI_MEMORY` 4, `AI_SHARED_MEMORY` 40, `AI_STUDIO_UGC_MEMORY` 23 (`EnumC32144E2q`), и `BotMetadata.memoryMetadata` (15).
- Ключ SharedPrefs `"meta_ai_forward_disclosure_seen"`: присутствует, boolean, читается в `C230589xr.A03` для `ForwardMessageToMetaAiBottomSheet` (`com.whatsapp.bot.product.conversation.p027ui`) (found). 2.27.2.2: ключ присутствует в `X/4sj` и в bottom sheet (пакет теперь `...conversation.ui`).
- `MetaAiIncognitoSessionManager`: присутствует в `com.whatsapp.metaai.incognito.infra` (found; в 2.27.2.2 по-прежнему присутствует).
- Отдельное хранение чатов Meta AI вне `msgstore.db` (2.26.26.4, не перепроверено): класса хранилища чатов не найдено; `meta_ai_memory` хранит только факты памяти, поэтому утверждение ни подтверждается, ни опровергается.

### 7.1 Private Search как вид bot-чат-треда (новое в 2.26.45.10, found)

2.27.2.2: `PrivateSearchSessionManager`, `PrivateSearchThreadsManager`, `PsiSearchDialogFragment`, `PsiSearchUnifiedResponseRenderer` и литерал `TURN_ON_PRIVATE_PROCESSING` (`X/4Q5`) по-прежнему присутствуют. `PsiSearchManager` в 2.27.2.2 не является именем файла (это был обфусцированный id, `LX/JjA`, не определён повторно).

Новые классы (`com.whatsapp.privateai.privatesearch`, `com.whatsapp.searchui.search.psisearch`):

| Класс | Роль |
|-------|------|
| `PrivateSearchSessionManager` | Отслеживает единственный активный/самый недавний тред Private Search; отказывается возобновлять тред, вытесненный более новым поиском |
| `PrivateSearchThreadsManager` | Создаёт bot-тред вида `PRIVATE_SEARCH`; расширяет `LX/1gu`, ту же базу `BotThreadsManager`, что уже использует `IncognitoAiThreadsManager` (выше) |
| `PsiSearchManager` (обфусцировано как `LX/JjA`) | Владеет потоком отправки запроса/дополнения ("echo") |
| `PsiSearchDialogFragment` | UI-диалог; аргумент `"kind"` со значением `"TURN_ON_PRIVATE_PROCESSING"` показывает гейт opt-in Private Processing прямо в диалоге |
| `PsiSearchUnifiedResponseRenderer` | Рендерит ответ бота |

Private Search реализован как ещё один **вид bot-чат-треда**, а не новый сетевой примитив. `PrivateSearchThreadsManager` вызывает общий конструктор bot-треда `LX/1gv;->A00(LX/2p4, ...)` с 5-значным enum `LX/2p4`: `UNKNOWN`(0) / `DEFAULT`(1) / `INCOGNITO`(2) / `SIDE_CHAT`(3) / `PRIVATE_SEARCH`(4) (изменилось в 2.27.2.2: enum — `X/4Ra` и имеет шестое значение `WARP_STANDALONE_CHAT`; первые пять сохраняют ординалы). `PsiSearchManager` перед отправкой повторно проверяет вид треда по этому дискриминатору, отбраковывая пустой запрос или тред, не являющийся `PRIVATE_SEARCH`.

**Путь отправки запроса (found).** `PsiSearchManager.onEchoSelected` строит исходящее сообщение через общую утилиту создания сообщений, которую используют другие чат-отправки, `LX/D1D;->A05(...)`, затем передаёт результат через обычную очередь исходящих сообщений (`LX/JjA;->A0H:LX/0JB;->D2A`). В этом пути нигде не встречается вызов GraphQL/MEX/IQ — это тот же механизм обёртывания `botInvokeMessage` (поле 67) в bot-JID, документированный в §11 ("Чат-сообщение боту"), повторно использован буквально и здесь не выводится заново.

**Что остаётся нативным (перекрёстная ссылка).** Пайплайн PSI/TEE-извлечения, который фактически отвечает на запрос — `TeeClientToolOrchestrator`, `PsiSearchToolHandler` (клиентский инструмент `wa_search`), `IplsdHandshakeExecutor`, на базе нативных `libpsi.so`/`libxplat_psi.so` — не изменился с 2.26.41.6; ничего из этого не затрагивается пятью классами выше, которые только строят исходящее сообщение и рендерят ответ. Сама поверхность нативных `libpsi.so`/`libxplat_psi.so` выводится заново ниже (§7.1a), а не оставлена на research archive.

#### 7.1a Поверхность нативной библиотеки PSI (перекрёстная ссылка libpsi.so / libxplat_psi.so, 2.26.36.1, found)

**Уточнение терминологии.** `PSI` здесь — **не** криптографическое *Private Set Intersection*. Демангленные C++-символы разрешаются в `meta::gen_ai::psi::PSI` — **локальный семантический индекс сообщений на устройстве**: модель эмбеддингов плюс отдельная модель-ранкер (обе работают через ExecuTorch), которая индексирует и извлекает/ранжирует собственные сообщения пользователя локально. Это RAG-подобный слой извлечения на устройстве, стоящий за Meta-AI-over-your-chats / Private Search (§7.1 выше). Читайте `psi` как *Personal/Private Semantic Index*, а не пересечение множеств.

**`libxplat_psi.so` (found, API полностью определён по демангленным символам).** 28 экспортируемых методов, все в классе `meta::gen_ai::psi::PSI`:

| Группа | Методы |
|-------|-------|
| Конструирование/конфигурация | `PSI(PSIConfig)`, `PSI(PSIConfig, PSILoggerInterface)`, `PSI(modelPath, rankerModelPath)`, `~PSI`, `release_resources` |
| Эмбеддинги | `batch_generate_embeddings_v2(vector<string>[, bool])`, `stop_embedding_generation`, `get_embedding_size`, `get_embeddings_type` |
| Индекс | `index_messages(vector<Message>)`, `delete_indexes(vector<long>)`, `delete_all_indexes`, `delete_table`, `get_index_size`, `get_index_size_on_disk` |
| Извлечение/ранжирование | `query(QueryRequest)`, `rank_messages(query, vector<string>)`, `get_ranker_min/max_batch_size` |
| Метаданные модели | `get_model_asset_name`, `get_model_version[_as_int]`, `get_revision`, `get_min/max_batch_size`, `get_thread_count`, `generate_etdump` |

`NEEDED libexecutorch.so` (ML-runtime на устройстве), а также `libc++_shared.so`, `libqpl.so`, `liblog.so`. `batch_generate_embeddings_v2` защищён от конкурентного вызова (строка: "Detected concurrent batch_generate_embeddings_v2 call!").

**`libpsi.so` (found).** Тонкая JNI-обёртка, 101 576 байт, экспортирует только `JNI_OnLoad`. `NEEDED libfbjni.so`, `libxplat_psi.so`, `libc++_shared.so`, `libc.so`; повторно экспортирует идентичную поверхность `meta::gen_ai::psi::PSI::*`, описанную выше, и перенаправляет каждый вызов в `libxplat_psi.so`. Это нативная точка входа, в которую вызывает слой Java/Kotlin `TeeClientToolOrchestrator`/`PsiSearchToolHandler`.

**Обновление 2.27.2.2 (found, research archive `native-libs/libpsi.so`, `libxplat_psi.so`):** `libpsi.so` — 80 512 Б (101 576 Б выше относятся к извлечению 2.26.36.1; 80 168 Б в 2.26.49.6), по-прежнему один экспорт `JNI_OnLoad`, те же 4 NEEDED, те же импорты: только пересборка. `libxplat_psi.so` — 189 320 Б, по-прежнему 28 экспортов; NEEDED — 7 записей (`libexecutorch`, `libc++_shared`, `libqpl`, `liblog`, `libar-bundle3`, `libglog`, `libc`; список из 4 выше — состояние 2.26.36.1). Небольшое изменение: вспомогательная функция свёртки латинских диакритик питает проверку словаря WordPiece в стиле BERT (`[CLS]`/`[SEP]`/`[UNK]`/`[PAD]`) (назначение inferred). Java-загрузчик `com/meta/genai/psi/PSI` загружает `libpsi`; `X/0EB` загружает `libxplat_psi`.

**Доказательства.** Статический анализ `nm -C`/`readelf` обоих файлов `.so`, извлечение 2.26.36.1 (бинарник в gitignore) — API/назначение **found** по демангленным символам + строкам; ничего не проверено в runtime.

**Неизвестно.** Формат индекса на диске, алгоритм ANN/извлечения и архитектуры моделей эмбеддингов/ранкера — **unknown**: модель — скачиваемый ассет, тела отдельных функций не декомпилировались (демангленный API — это весь объём документации). Никакой runtime-инструментации (Frida или иной) ни одного `.so` не существует; ничто из API выше не `tested`, только `found`.

**Вердикт достижимости: достижима отправка, недостижимо значение.** Инициирующая поиск отправка достижима сторонним клиентом ровно в том же смысле, что и чат Meta AI уже достижим (§8, §11) — ничего нового, что нужно было бы преодолевать. Что недостижимо — это фактическая приватность-сохраняющая ценность функции: поиск PSI на устройстве по локальной базе чата и раунд-трип через attested enclave — нативные, а исходящий `Message` не несёт предварительно вычисленного материала PSI. Сторонний клиент, отправляющий обычный текст на bot JID Private Search, получит то, что серверный бот сделает с не-PSI'd текстовым запросом, а не собственную семантику приватного поиска WhatsApp (unknown, не проверено ни в одну сторону).

### 7.2 Остановка генерации вынесена за пределы пути wire-сообщений (новое в 2.26.45.10)

Строка ошибки `promptMessageKey` (присутствует с 2.26.35.8, привязана к `FMessageStopGeneration` / `ProtocolMessage.extraJson_`, type 26) имеет **нулевое число совпадений** во всех 14 DEX-файлах в 2.26.45.10 (found, исчерпывающее сканирование строк). Нижележащее поле `extraJson_` всё ещё объявлено в `LX/DHC;` (класс-хост `ProtocolMessage`), но упоминается только внутри собственного объявления поля этого класса и массива reflection — ни геттера, ни чтения из какого-либо другого класса приложения нет (found). D8 в этой сборке полностью удалил debug-информацию (ноль восстанавливаемых имён файлов `DBG_SET_FILE` среди 34 255 методов в `classes6.dex`), так что обфусцированный класс, стоявший за `FMessageStopGeneration`, по debug-метаданным не определить; три строки имён файлов `.kt` для него сохраняются только как осиротевшие записи в пуле строк, а не как достижимый код (found).

Найдено вместо этого: новый, **необфусцированный** класс `com/meta/metaai/stopgeneration/data/StopGenerationRepository`, чей `A00(threadIdentifier, messageIdentifier, messageIdString, surface, mode, Continuation)` запускает мутацию Pando GraphQL `MetaAIStopGenerationMutation` (op `xfb_genai_stop_generation`) с полями `thread_identifier`, `message_identifier`, `message_id_string`, `surface`, `mode`, валидируемыми общими null-проверками без строковых ключей (`LX/00m;->A09`) — без текста ошибки в стиле `promptMessageKey`.

Перепроверка 2.27.2.2 (found): `StopGenerationRepository` и операция `xfb_genai_stop_generation` по-прежнему на месте (литерал `xfb_genai_stop_generation` в `X/9j9`; имя мутации в `X/8iz` и `X/9j9`); у `promptMessageKey` ноль совпадений в `smali*`/`assets`. Персистентный id `MetaAIStopGenerationMutation` = `25449755391321783` (схема `whatsapp`) находится в `assets/whatsapp-android_client-persist.json` (found в поставляемом ассете; никогда не проверялся на живом сервере). Capability `AI_STOP_GENERATION_ENABLED` (70) есть в enum capability (13.3).

Наиболее вероятное объяснение (**inferred**, не доказано): остановка генерации перенесена на эту мутацию GraphQL для данной поверхности, а не старая проверка wire-сообщения была просто переименована на месте. Является ли устаревший путь `protocolMessage`/type-26/`extraJson_` теперь мёртвым кодом, сохранённым для совместимости со старыми клиентами, или всё ещё достижимым из какого-то неотследованного вызывающего — **unknown**: в этой сборке вызывающий не найден, но статическое сканирование одного DEX не может доказать удаление.

---

## 8. Почему Baileys не получает ответ

Все строки — **inferred**: статическое сравнение требований клиента с путём отправки стороннего клиента; без живого теста.

| Проблема | Основание в 2.26.41.6 | Уровень |
|-------|--------------------|------|
| Неверный тип целевого JID | Bot JID используют server `bot` (`C24770wv`), а не `s.whatsapp.net`; боты с номером телефона отображаются через таблицу PN→FBID | found (класс JID), inferred (эффект) |
| `$1` на маршрутизационном JID | Отсутствует. `$1` находится на строке persona ID | found |
| Отсутствует обёртка `botInvokeMessage` | Клиент оборачивает исходящий `Message` в поле 67 (`F2K`) | found, требование — inferred |
| Отсутствует `messageContextInfo.botMetadata` | Клиент записывает в него `personaId`, `invokerJid` и т.д. | found, требование — inferred |
| `personaId = "meta_ai"` | Не то, что отправляет клиент; он отправляет строку persona профиля (например `1807055946647697$1`) | found |
| Отсутствует `aiConversationContext` | Поле 20 `BotMetadata`; поведение на первом ходе неизвестно | unknown |
| `isSupportAiMessage` / `botMessageInvokerJid` | Поля WebMessageInfo, задаваемые хуками клиента; серверное требование неизвестно | unknown |
| `botTargetId` | У клиента нет писателя в коде | found |
| Ответ не парсится | `richResponseMessage` — это поле 97 `Message` | found |
| Пересборка чанков | Не поддерживается по данным 2.26.41.6 (см. 6.2) | found |

---

## 9. Проверка подписи бота (аутентичность содержимого)

Отдельно от всего вышеперечисленного: механизм, позволяющий **принимающему** клиенту проверить, что содержимое `richResponseMessage` действительно пришло от AI-бэкенда Meta, независимо от того, кто переслал сообщение. Статические находки ниже — `found` в коде 2.26.41.6 (перепроверка 2.27.2.2: 13.4); результат воспроизведения в 9.4 — `tested` (на клиенте эпохи 2.26.41.6, на 2.27.2.2 не повторялось) (живой тест, на собственном аккаунте автора — не перехват трафика, а легитимный клиент, составляющий и ретранслирующий собственное сообщение).

### 9.1 Расположение в proto

`BotMetadata.verificationMetadata` — поле **27** (`messageContextInfo` (35) → `botMetadata` (7) → `verificationMetadata` (27)), тип `DPC`/`BotSignatureVerificationMetadata` (toString раскрывает настоящее имя): `proofs[]`, каждый — `BotSignatureVerificationUseCaseProof` с `version` (int), `useCase` (enum `WA_BOT_MSG` / `WA_TEE_BOT_MSG`), `signature` (bytes), `certificateChain` (repeated bytes, DER X.509).

### 9.2 Алгоритм проверки

Класс `C33259EeB`, внутреннее имя `BotSignatureVerificationUtils` (из строк лога; 2.27.2.2: `X/EJV` содержит строки verify/EdDSA, `X/EoQ` — оркестрацию и поиск режима):

1. **Проверка цепочки сертификатов** `certificateChain` относительно доверенного якоря, через `HFg.A01(date, certs, true)`.
2. **Построение подписываемых байтов**: `"1" + <строка номера телефона> + <байты unifiedResponse>` — подпись связывает **содержимое и номер телефона вместе**, а не только содержимое.
3. **Проверка EdDSA** (лог: `"EdDSA signature verification result"`), используя необработанный ключ Ed25519, извлечённый из SubjectPublicKeyInfo листового сертификата.
4. **Режим применения**, читается из конфигурации **19590** (2.27.2.2: по-прежнему `0x4c86`, читается как строка в `X/EoQ` и отображается `X/DZp`), enum `EnumC32057Dzg`: `NONE` (`"none"`, отключено, всегда проходит), `LOG_ONLY` (`"log_only"`, проверяет + логирует, никогда не блокирует), `ENFORCE_BLOCKING` (`"enforce_blocking"`, неудачная проверка возвращает `false`). Результат хранится как `E05`: `UNKNOWN` / `VALID` / `FAILED` / `DOWNLOAD_CONSENT_ACCEPTED`, сохраняется в столбце SQLite `bot_message_info.signature_validation_status` (в таблице также есть `bot_client_public_key`).

### 9.3 Гейт рендеринга строки

`C30085D6v.A00` (диспетчер типа строки) и `EOK`/`C32608EKo` (2.27.2.2: диспетчер `X/7Rs`, строки `X/82W` masked и `X/82X` preview; обе строки лога без изменений): если статус подписи `FAILED` и включён флаг **27635** (2.27.2.2: числовой читатель `0x6bf3` не найден, только таблицы флагов; читатель может использовать key-объекты, не выяснено) → маскированная строка `ConversationRowAiUnknownSenderMasked` ("проверка подписи не пройдена"). Отдельно, если JID отправителя отсутствует в локально синхронизированном хранилище профилей ботов (`C224899mg`, та же синхронизация, что и `BotProfileSyncManagerImpl`) и включён флаг **27355** (2.27.2.2: читается в `X/7Rw` как `0x6adb`) → `ConversationRowAiUnknownSenderPreview` ("неизвестный отправитель с несогласованным содержимым"), это гейт согласия с предпросмотром, а не жёсткая блокировка.

### 9.4 Реальный захват и живое воспроизведение (tested)

Подлинный ответ Meta AI, перехваченный на стороне клиента в реальном разговоре (собственный аккаунт, расшифрован собственным клиентом автора — не перехват трафика), содержал:

- `botMetadata.verificationMetadata.proofs[0]`: `version: 1`, `useCase: "WA_BOT_MSG"`, 64-байтная (размер Ed25519) `signature`, `certificateChain` из 2 записей.
- Листовой сертификат: `CN=svc:wa-bot-msg-leaf`, ключ Ed25519, выпущен `Meta WA SS Int CA 2025-09`, цепочка к `Meta WA Feature Root CA` (`O=Meta Platforms Inc.`), срок действия ≈7 месяцев (автоматически ротируемый служебный сертификат) — закрытый ключ подписи существует только в бэкенде Meta.
- `botMetadata.botInfrastructureDiagnostics.botBackend: "CLIPPY"` — имя бот-бэкенда, ранее не документированное (см. также "Hatch" в разделах 1-6).
- `messageContextInfo.accountEncryptionAttestation.accountType: "NON_E2EE"`, соседнее поле с `botMetadata`.
- Форма доставки: `protocolMessage` с `type: MESSAGE_EDIT`, `editedMessage.richResponseMessage` (первый ответ в треде приходит заранее обёрнутым как редактирование placeholder-а), `key.remoteJid` = собственный JID автора.

**Тест:** точный `richResponseMessage` + `messageContextInfo.botMetadata` (подпись и цепочка сертификатов побайтово неизменны) был ретранслирован через `relayMessage` с собственного устройства автора — не с bot JID `867051314767696@bot` — на собственный номер автора (тот же номер, что уже встроен в подписанные байты).

**Результат:** содержимое отрендерилось с полным оформлением "AI" и настоящим текстом, с меткой "Forwarded". Некоторые доставки идентичного payload вместо этого показывали "WhatsApp can't verify the security of this media. Only download if you trust the sender." с действием Download; нажатие Download раскрывало идентичное содержимое, что соответствует статусу `DOWNLOAD_CONSENT_ACCEPTED` и пути кода "неизвестный отправитель с несогласованным содержимым" из 9.3. Одна доставка показала общий фолбэк "your version of WhatsApp doesn't support it" вместо этого; причина не установлена (unknown).

**Заключение (tested):** криптографическая проверка в 9.2 связывает *(содержимое, номер телефона)*, а не идентичность или JID живого отправителя. Корректно подписанный `richResponseMessage` можно воспроизвести от отправителя, не являющегося ботом, и он всё равно пройдёт проверку подписи, если номер получателя совпадает с номером, зашитым в подпись — принимающий клиент отрендерит его как подлинный AI-контент (в худшем случае с гейтом в виде одного тапа, косметического шага согласия "неизвестный отправитель", а не жёсткой блокировкой). Это механизм аутентичности содержимого, а не аутентичности отправителя; живого отправителя аутентифицирует собственное шифрование WhatsApp на уровне Signal, а не эта подпись.

### 9.5 Проверка списка отозванных сертификатов (CRL) (новое в 2.26.45.10, found)

Шаг проверки цепочки в 9.2 (шаг 1, "проверка цепочки сертификатов... через `HFg.A01`") получил проверку CRL как для листового, так и для промежуточного сертификата в `certificateChain`, перед проверкой подписи Ed25519 по (телефон, содержимое) (9.2, шаг 3). Классы: `BotPkiCrlGraphQLFetcher`/`BotPkiCrlManager` (`com/whatsapp/bot/infra/message/signature/`), вызываются из класса проверки цепочки 2.26.45.10 `BotSignatureVerificationCertificateManager` (`LX/HEe`; 2.27.2.2: `X/GuR` — переименованный наследник `BotSignatureVerificationUtils`/`C33259EeB` из 9.2; тот же класс, подтверждено общими строками лога `"Certificate chain validation successful"`/`"Parsed <n> certificates from chain"`).

- **Операция GraphQL**: `FetchBotPKICRL` в `whatsapp-android-mex` (2.27.2.2: `doc_id` 34584235367888222 в `assets/whatsapp-android-mex_client_persist_ids.json`, без изменений относительно 2.26.45.10; found в поставляемом ассете, никогда не проверялся вживую) — поле запроса `crl_name`, ответ `xwa2FetchFeaturePkiCrl` содержит CRL как необработанный DER-байт-блоб (а не предварительно разобранный список отозванных серийных номеров), а также метки времени `fetchedAt`/`nextUpdate` и счётчик отозванных записей.
- **Используются два CRL**, по имени: `whatsapp_simple_signal` — для **листового** сертификата, `whatsapp_feature` — для **промежуточного** сертификата (строки лога `"...Leaf certificate CRL validation passed"` / `"...is revoked"` / `"...CRL unavailable..."`, та же пара для "Intermediate").
- **Доверенный якорь**: 40-летний корневой сертификат, зашитый как PEM-литерал внутри `LX/HEe` (2.27.2.2: тот же PEM, один литерал в `X/GuR`; subject `Meta WA Feature Root CA`, срок действия 2025-09-04 — 2065-09-04 прочитан из его DER) — `CN=Meta WA Feature Root CA`, `O=Meta Platforms Inc.`, EC-ключ, действителен с 2025-09-04 по 2065-09-04. Собственная подпись каждого полученного CRL проверяется по публичному ключу соответствующего издателя (`X509CRL.verify(...)`), прежде чем его списку отозванных доверяют — за исключением `whatsapp_simple_signal`, для которого этот шаг самопроверки специально пропускается (причина — `inferred`, не выяснена).
- **Кэширование/обновление**: кэш `SharedPreferences` для каждого `crlName` (`crl-data`/`crl-fetched-at`/`crl-next-update`), предзагружается один раз при инициализации приложения после регистрации пользователя и готовности БД (лог: `"BotPkiCrlManager/...starting CRL prefetch"`), обновляется по таймеру, привязанному к собственному `nextUpdate` CRL (с нижней границей 60 с), и запрашивается по требованию с окном backoff, если кэш отсутствует/устарел при выполнении проверки.
- **Эффект**: отозванный листовой или промежуточный сертификат проваливает проверку цепочки так же, как уже просроченный — это питает существующий статус `E05` (`FAILED`) и гейт `ENFORCE_BLOCKING`/`LOG_ONLY`/`NONE` из 9.2, шаг 4, а не отдельный новый путь применения.
- **Уровень**: found — операция, namespace, оба crlName, механика кэша/обновления, места вызова, зашитый корневой сертификат. Inferred — точная байтовая раскладка отозванной записи (серийный номер против полных байтов сертификата) и причина, по которой `whatsapp_simple_signal` пропускает самопроверку CRL. Весь анализ статический; на практике не наблюдалось ни одного отозванного сертификата.
- **Поверхность клиента/Baileys**: `FetchBotPKICRL` — конкретная, именованная операция MEX, достижимая так же, как другие операции `whatsapp-android-mex`, но она лишь питает клиентские решения о доверии к сертификатам bot-сообщений — она не влияет на то, что сторонний отправитель может ретранслировать (результат воспроизведения из 9.4 не затрагивается: отзыв меняет исход только для действительно отозванного сертификата, а это здесь никогда не задействуется).

---

## 10. Исправление для Baileys

Рабочая реализация не заявляется. Далее приведён структурный набросок того, где расположены поля по данным 2.26.41.6, помеченный **inferred**; он не был прогнан против сервера.

### 9.1 Цель

```ts
// inferred: bot JIDs use server 'bot', not 's.whatsapp.net'
const META_AI_JID = '1807055946647697@bot'   // Hatch (C24770wv server "bot")
// Do NOT append '$1' to the JID; '$1' is part of the persona ID string (found).
```

Работает ли строка server `bot` как цель релея для Baileys, и как сервер выводит итоговый `to` в станзе — неизвестно.

### 9.2 Расположение полей (только форма)

```ts
// inferred shape, field numbers found in 2.26.41.6
const content = {
  botInvokeMessage: {            // Message 67, wrapper with message = 1 (found; wrap is conditional, see 5)
    message: {
      extendedTextMessage: { text }
    }
  },
  // Placement of messageContextInfo (outer Message vs. inner message) is unresolved.
  messageContextInfo: {          // Message 35
    botMetadata: {               // MessageContextInfo 7
      personaId: '1807055946647697$1', // BotMetadata 2: profile persona string (found in C223219iv for Hatch)
      invokerJid: yourJid,             // BotMetadata 5: field exists; writer not read
      timezone: 'Europe/Berlin',       // BotMetadata 8: client sets the TimeZone ID when advertising capabilities (Hatch)
      capabilityMetadata: { capabilities: [/* EnumC32144E2q numbers, Hatch only */] } // BotMetadata 13
      // aiConversationContext (20): field exists; client write not traced, do not invent a value
    }
  }
}
```

- Встраивание `botMetadata` в `messageContextInfo` (поле 7) — **found**. `capabilityMetadata` (13) и `timezone` (8) записываются клиентом только для целей Hatch (found); их серверное требование неизвестно. Не проверено, есть ли эти поля уже в proto `baron-baileys-v2`; если нет, proto нужно расширить (inferred).
- `isSupportAiMessage` (70) и `botMessageInvokerJid` (58) — это поля `WebMessageInfo`. Должны ли они присутствовать на проводе — неизвестно; не помещайте их в `contextInfo` (это было ошибкой в отчёте 2.26.26.4).
- `botTargetId`: у клиента нет писателя нигде в декомпилированном коде (found); не задавайте его.
- Точное обёртывание (`botInvokeMessage.message`, содержащее настоящее сообщение, против соседнего расположения) следует за переоборачиванием в `F2K` / `C33284Eea`; точный сериализованный результат не воспроизведён (unknown).

### 9.3 Обработка ответа

- Rich-ответы: `Message.richResponseMessage` — это поле **97** (found). Парсить его, а не поле 77.
- Удалить обработку чанков: `chunkOrder` / `isLastChunk` не являются полями потоковой передачи Meta AI (6.2).
- `ProtocolMessage.aiMetadataOperation` (31) Hatch — это канал JSON-запросов; не показано, что обычные чат-ответы его используют.

### 9.4 Контекст разговора

`BotMetadata.aiConversationContext` (20) существует. Что сервер возвращает обновлённое состояние в ответах и что его нужно отправлять обратно — это **inferred** (из имени поля и отчёта 2.26.26.4); не проверено.

---

## 11. Потоки

### 10.1 Чат-сообщение боту (найдено на стороне клиента, inferred на стороне сервера)

```
[Client] outgoing Message
    │  F2K / C33284Eea: Message.botInvokeMessage = BD2{ message = original }
    │  C33473Ehf: messageContextInfo.botMetadata{ personaId = profile.A0A, ... }
    │  D36 hooks: WebMessageInfo.botMessageInvokerJid (58), isSupportAiMessage (70)
    ▼
[Routing] AbstractC24760wu.A01: LID 165332417282214 → bot 1807055946647698
    │  phone JID → bot JID via PN→FBID table
    ▼
[WA Server] (not observed; inferred) → Meta AI backend
    ▼
[Client] incoming Message.richResponseMessage (97)  →  AiRichResponseFooterView / UnifiedResponseActionHandlerFactory
```

### 10.2 Запрос Hatch metadata (найдено на стороне клиента)

```
[Feature code] HF1.A01(jid, method, params)
    │  requestId = random; A03[requestId] = GuR(method, onPart); A04[requestId] = continuation
    ▼
JSON {"version":1,"type":"req","payload":{"method","params","accepts_encoding"}} → bytes
    ▼
Hf6: ProtocolMessage.aiMetadataOperation.hatchMetadataSync = BB2{data, timestampMs, requestId}
    ▼
[WA Server] (not observed)
    ▼
Response: matched by requestId (inferred) → continuation resumes; timeout → GDB.A00
```

---

## 12. Изменения относительно 2.26.26.4

| Элемент | 2.26.26.4 | 2.26.41.6 |
|------|-----------|-----------|
| JID `1807055946647696` (Manus) | Legacy, флаг 25119 | Отсутствует. 25119 только в таблицах флагов, читателя нет |
| JID 697 / 698 / 165332417282214 | `@s.whatsapp.net` | 697, 698 — server `bot` (`C24770wv`); 165332417282214 — `lid` (`C14080dr`) |
| Новые константы JID | не перечислены | `1807055946647699` (цель bot-envelope CoEx v2 / набора устройств), `2942131436135992` (JID профиля Meta AI по умолчанию, тест bot-JID `A07`), `867051314767696555` (второй элемент `A07`, назначение неизвестно), `17015557208` (PN Meta AI, `A04`) |
| Суффикс `$1` | На маршрутизационном JID, `C1A2.A00/A01` | Не на JID; добавляется к строке persona ID (`C24121Ab2`, `C223219iv`) |
| Конвертация маршрутизации | добавление `$1` | `AbstractC24760wu.A01`: LID `165332417282214` → bot `…698`, PN → bot через таблицу FBID |
| Имена флагов 25119/26189/27083 | имена флагов `ai_*` | Строки — это записи списка feature (`C25056AqU`); 26190 = JSON-профиль Hatch; 37227/37852/37054 гейтят значения capability Hatch 76 / 77 / 79 |
| `richResponseMessage` | Поле 77 | Поле 97 (77 = `commentMessage`) |
| `botInvokeMessage` / `botTaskMessage` / `botForwardedMessage` | 67 / 100 / 104 в "WebMessageInfo" | 67 / 100 / 104 в `Message`; также 131, 137 |
| `botMessageInvokerJid`, `isSupportAiMessage`, `supportAiCitations`, `botTargetId` | ContextInfo 58/70/72/73 | `WebMessageInfo` 58/70/72/73; `botTargetId` никогда не записывается |
| Расположение BotMetadata | "встроено в сообщение" | `Message.messageContextInfo` (35) → `botMetadata` (7) |
| `personaId` | `"meta_ai"` | Строка persona профиля, например `1807055946647697$1`; `meta_ai` — метка типа бота |
| Типы плагинов | 8, 9, 15 | Те же, у enum 18 значений (до 17) |
| Enum Action | Value-enum 1/2/3 | oneof 1/2/3 + `ACTION_NOT_SET` 0 |
| JSON-конверт Hatch | `method`, `params` на верхнем уровне | Вложены в `payload`; добавляет `accepts_encoding` |
| Носитель Hatch | Обычное сообщение, класс `Azz` | `ProtocolMessage.aiMetadataOperation` (31) → `C25754B9o`; добавляет `bizAiMetadataSync` (2) |
| Проверка подписи бота | не документировано | Новое: `BotMetadata.verificationMetadata` (27), EdDSA + цепочка сертификатов X.509 по (содержимое, номер телефона); проверено живьём, связывает с номером телефона, а не живым отправителем (раздел 9) |
| Карты ожидания | Одна (`A02`) | Две: `A04` continuations, `A03` callback-частей `GuR` |
| Поля потоковой передачи | Одна таблица чанков Meta AI | `chunkOrder` (синхронизация истории), `isLastChunk` (TEE-сообщение), `streamingSidecar` (медиа); `clientStreaming`/`serverStreaming` не найдены |
| Интервал синхронизации профиля | "каждые ~1 мин" | 1 минута — это backoff WorkManager, а не период |
| `MetaAiMemoryStore` | Присутствует | По имени не найден; найдена таблица `meta_ai_memory` (`C23621AHm`: `memory_id`, `memory_content`, `bot_jid_row_id`) |
| `MetaAiIncognitoSessionManager`, `meta_ai_forward_disclosure_seen`, `AiRichResponseFooterView`, `UnifiedResponseActionHandlerFactory`, `BotProfileSyncManagerImpl`, `BotProfileForChatListWorker` | Присутствует | Присутствует |
| Индикатор набора текста (chatstates) | Найдено | Найдено: исходящий `<chatstate><composing/></chatstate>`, с `<bot jid/>`, когда упомянут бот (`C199098dN.A01`); входящий `composing`/`paused` через общий обработчик `C40511kx`, bot-специфичной ветки нет |
| Анонс capability | не документировано | `BotMetadata.capabilityMetadata` (13) + `timezone` (8) для Hatch; флаги 37227 / 37852 / 37054 отображаются на значения enum 76 / 77 / 79 |
| Примеры запросов Hatch | не документировано | `ideas.detail`, `ideas.execute`, `ideas.complete_all`, `channel.bootstrap`, `hitl.approval.decide`, `hitl.payment.select` |

---

## 13. Обновление 2.27.2.2 (2026-12-31)

Охват: WhatsApp 2.27.2.2 (consumer; близнец Business там, где указано), только статический анализ (дерево smali apktool, извлечённый proto 2.27.2.2, дельты research archive). Ничего не `tested` на 2.27.2.2; живое воспроизведение в 9.4 остаётся результатом эпохи 2.26.41.6. Разделы 1-12 сохраняют текст 2.26.41.6; изменённые утверждения несут inline-тег `(2.27.2.2 ...)`.

### 13.1 Id, повторно определённые в 2.27.2.2

| Сущность | Id в 2.27.2.2 | Основание |
|--------|-------------|-------|
| Тип bot JID / фабрика | `X/18j` / `X/18m` (литерал сервера `bot`) | `X/1w7.<clinit>` строит JID через `X/18m.A01` |
| Константы bot JID | `X/1w7` (`A00` = …697, `A01` = …698, `A02` = LID `X/0Cr`; наборы `A03`, `A04`, `A05`) | smali |
| Отображение / тесты JID | `X/18i` (`A00` = `2942131436135992`; `A02` "needs FBID migration" → …698; `A08(jid)` = прежний тест bot-JID `A07`; `A0D(String)` = набор строк пользователей) | smali |
| Гейтинг | `X/0wi` (`A07` Hatch, `A0g(Jid)` гейт для каждого JID, `A04(Jid)` набор типов карточек) | smali |
| Строитель capability / enum | `X/DCv` (`CeM`) / `X/2Aa` (98 значений, наибольший номер 100) | smali |
| Enum типов карточек Hatch | `X/DYm` {`CONNECTOR_ACTION`, `SECURE_CREDENTIAL`, `BROWSER_TASK`, `ARTIFACT`, `JARVIS_SCHEMA`} | smali |
| Таблицы имён флагов Hatch | `X/QHb` | smali |
| Менеджер запросов Hatch | `HatchMetadataRequestManager` (настоящее имя, `smali_classes12`) | имя файла |
| Message / MessageContextInfo / BotMetadata / ProtocolMessage | `C0260DAz` / `C0258DAx` / `C0257DAw` / `C0259DAy` (smali `X/DAz`, `X/DAx`, `X/DAw`, `X/DAy`) | proto + smali |
| WebMessageInfo / PluginMetadata / RichResponse | `DAr` / `C0235D9x` / `C7wZ` | proto |
| Носитель AI-metadata | `D4K` (`hatchMetadataSync` 1, `bizAiMetadataSync` 2) | proto |
| Утилиты подписи бота / менеджер сертификатов | `X/EJV`, `X/EoQ` / `X/GuR` | строки лога |
| Enum вида треда | `X/4Ra` | smali |
| Маппер строк типа бота | `X/3Kf` | smali |

Не определены повторно (старые id сохранены с тегом 2.26.41.6): `Hf6` (строитель proto), `C199348dm` (запись профиля бота), `C24121Ab2`, `C33473Ehf`, хуки `D36` (`C34385EwW`, `C34378EwP`), `C40511kx`, `C230589xr`, `GDB`, путь строителя `BB2`.

### 13.2 JID

| Элемент | 2.27.2.2 | Уровень |
|------|----------|------|
| Гейт Fallback `…698` и LID `165332417282214` | В `X/0wi.A0g` нет гейта по флагу (true); флаг 27083 только в таблицах флагов. Hatch `…697` по-прежнему гейтится `A07()` (prop 26189) | found |
| `1273596044787272` (выше не перечислен) | Третий элемент набора строк `X/18i.A07` (вместе с `2942131436135992` и `867051314767696555`, проверяется `A0D(String user)`); профиль бизнес-ассистента по умолчанию в `X/38A` со строкой persona `1273596044787272$850249627752703` и вступительным текстом бизнес-ассистента; также сравнивается в `X/EQ4` (лог `UserActionsGroups/sendHistoryShareNotice: stamping history share for TEE bot`). Первая версия с ним не проверена | found (usage); назначение сверх этого неизвестно |
| `1807055946647699` | Присутствует только в `X/ENX`; лог CoEx v2 `coexv2 attached bot envelope` находится в `com/whatsapp/consumer/companiondevice/iq/SyncRequestHandler` | found |
| `2942131436135992`, `867051314767696555`, `17015557208` | Присутствуют в `X/18i` (`A00`, singleton `A03`, проверка PN в `A05`), те же роли, что в 2.1 | found |
| Суффикс `$1` | Жёстко заданный `1807055946647697$1` в `X/389`; вспомогательная функция маршрутизации `X/18i.A02` возвращает простой BotJid …698; добавления `$1` к JID не найдено | found |

### 13.3 Имена флагов Hatch и гейтинг capability

В 2.27.2.2 гейты Hatch ищутся по имени: таблицы `X/0wi.A02(name, fallback)` и `X/QHb` отображают имена `ai_hatch_*` на id prop. Сопоставление ниже прочитано по порядку констант в `X/QHb.<clinit>` (found); как поиск преобразует имя в id — не отслежено.

| ID prop | Имя | Гейт | Capability (номер) |
|---------|------|------|---------------------|
| **37227** | `ai_hatch_connectors_enabled` | `X/0wi.A0E()` | `HATCH_CONNECTOR_ACTION_CARD_ENABLED` (76) |
| **37852** | `ai_hatch_secure_credentials_enabled` | `X/0wi.A0Y()` | `HATCH_SECURE_CREDENTIAL_CARD_ENABLED` (77) |
| (только имя) | `ai_hatch_browser_enabled` + JID | `X/0wi.A0f(Jid)` | `HATCH_BROWSER_TASK_CARD_ENABLED` (78) |
| **37054** | `ai_hatch_space_enabled` | `X/0wi.A0a()` | `HATCH_ARTIFACT_CARD_ENABLED` (79) |
| (только имя) | `ai_hatch_response_ux_parity_enabled` | `X/0wi.A0X()` | `AI_MUSE_JARVIS_SCHEMA_ENABLED` (81) |
| (только имя) | `ai_hatch_approval_notification_enabled` | `X/DCv.CeM` | `HATCH_NOTIFICATION_METADATA_EVENT_ENABLED` (72) |

`X/0wi.A04(Jid)` строит набор типов карточек (`X/DYm`), `X/DCv` отображает его на capability и добавляет `timezone` в `BotMetadata`. 5 типов карточек и сопоставление первых четырёх строк совпадают с таблицей 2.26.41.6 в разделе 5 (found; номера 76/77/78/79/81 — второй аргумент конструктора `X/2Aa`). Прочие имена `ai_hatch_*` в `X/QHb`/`X/0wi` (found, только имена, роли не отслежены): `ideas`, `theme`, `vm_capability_sync`, `approval_notification`, `revoke`, `avatar_working_video`, `in_app_activation`, `video_avatars`, `activity`, `identity`, `data_controls`, `scheduled_tasks`, `shopping`, `cvm`, `media`, `manage_subscription`, `in_app_subscriptions`, `in_app_additional_tokens`, `custom_connectors`, `permission_enable`, `approval_history`, `peer_pairing_card`, `peer_connections_send`, `fab_large_size`, `hitl_*_cards`.

Enum capability `X/2Aa` также перечисляет (found, имена и номера): `AI_STOP_GENERATION_ENABLED` 70, `AI_SUGGESTED_REPLIES_ENABLED` 73, `HATCH_CVM_ENABLED` 83, `AI_INTERJECTIONS_ENABLED` 86, `AI_MUSE_JARVIS_ENVELOPE_GZIP_ENABLED` 90, `HATCH_DEVICE_NODE_HOST` 92, `AI_MUSE_JARVIS_PAYLOAD_GZIP_ENABLED` 93, `AI_RICH_RESPONSE_A2UI_CARDS_ENABLED` 94, `AI_MUSE_CONNECTOR_RECONNECT_CARD_ENABLED` 100. Какие из них клиент анонсирует и для какого JID, для строк вне таблицы выше не отслежено (unknown); равенство номеров номерам proto остаётся inferred.

### 13.4 Проверка подписи бота: строки 2.27.2.2

Перепроверено и не изменилось (found): подписываемые байты начинаются с константы `"1"`; use case доказательств `WA_BOT_MSG` / `WA_TEE_BOT_MSG`; строка режима применения из конфигурации 19590 (`none` / `log_only` / `enforce_blocking`); имена CRL `whatsapp_simple_signal` (листовой) и `whatsapp_feature` (промежуточный); поле запроса `FetchBotPKICRL` `crl_name`; таблица/столбцы `bot_message_info.signature_validation_status` и `bot_client_public_key`.

Новые строки, замеченные в `X/EoQ` / `X/GuR` (found; новы ли они относительно 2.26.41.6 — не проверено, семантика не отслежена):

| Строка | Где |
|--------|-------|
| Причины отказа `missing_forwarding_data`, `missing_signature_metadata`, `missing_unified_response`, `missing_verification_metadata`, `missing_wa_bot_msg_proof` | `X/EoQ` |
| Теги происхождения `quote`, `live`, `edit`, `history_sync`, `group_history_bundle`, `forward` | `X/EoQ` |
| Лог "Bot forwarding data missing — no valid ForwardedAiBotMessageInfo" | `X/EoQ` |
| "Leaf certificate not valid at server time", "Root certificate not available", `BotSignatureRootCertificate/Root certificate loaded successfully, version:` | `X/GuR` |

Влияние на результат воспроизведения 9.4: неизвестно. Проверка данных пересылки наводит на мысль, что пересланные AI-сообщения обрабатываются отдельной веткой; тест 9.4 не повторялся, поэтому его вывод установлен только для сборки, на которой он выполнялся.

### 13.5 Прочие дельты 2.27.2.2 (из research archive, found, если не указано иное)

| Элемент | Факт | Уровень |
|------|------|------|
| Запрос приветственного сообщения | `ProtocolMessage.requestWelcomeMessageMetadata` = 20 (`D83`) получил `activationVariant` **4** (uint32). Отправляется только когда сохранённый вариант > 0, с триггером `NON_META_AI_ACTIVATION` (`WelcomeTrigger` 0 `CHAT_OPEN`, 1 `COMPANION_PAIRING`, 2 `NON_META_AI_ACTIVATION`). Вариант 1-4 = `all_non_meta_ai`, `wa_power_users`, `heavy_status_sharers`, `heavy_photo_sharers`; хранится в pref `meta_ai_non_meta_ai_user_activation_variant` (`X/EDo`, `X/F99`). У близнеца Business `CRV` поле есть | found (поле, enum, prefs); назначение inferred |
| Поля запросов TEE / Private Processing (канал за Private Search, не чат-сообщения) | `agentStateRootKey` 20 в TEE-запросе чата (`C0477PYc`); `admissionRefusalReason` 9 (`ROOT_NOT_PROVISIONED`) и `agentStateRootStatus` 10 (значения `STORED`, `INVALID_PROOF`, `NO_CLUSTER`, `CONFLICT`, `RETRY`, ...) в заголовке ответа `C0479PYe`; `senderDeviceId` 22 в `C0488PYn` (писатель не найден); `teeClusterAssignmentAction` 103 несёт `clusterId`, `membershipPublicKey`, `tier`. "Добавления" в карте `configOverrides` в diff — артефакт экстрактора, а не изменение на проводе. Назначения inferred; клиент не читает два новых enum ответа в этой сборке | found (поля); inferred (назначение) |
| `libohai.so` (транспорт attested-enclave, см. 7.1a) | 303 496 Б, 22 экспорта и 209 импортов идентичны 2.26.49.6; рост кода — в пути аттестации: слой доказательств Cluster-Manager (CM) / GA поверх проверки членства в кластере, проверка доверенного времени против часов устройства и более строгий загрузчик политики. Ядро HPKE/OHTTP/BHTTP не изменилось. Небольшое изменение | found (строки, размеры); inferred (механизм) |
| `libtranscription_executorch.so` (новая) | JNI-мост 26 040 Б между движком транскрибации голосовых сообщений на устройстве (`SraVaaniNatives`) и `libexecutorch.so`; нативные функции в стиле encoder / decoder-step / joint-step. Не часть чат-пути Meta AI; связи с Meta AI не найдено | found (ELF, natives); inferred (назначение) |
| Сборка Business | Близнец `BotMetadata` `C0172CTn` имеет те же поля 46-48; TEE-близнецы несут те же поля с теми же номерами; smali Business для этого отчёта не перечитывался | found (только proto) |

### 13.6 Не перепроверено для 2.27.2.2

Разделы сохранены как текст 2.26.41.6 без проверки на 2.27.2.2: 4.2 писатели (`C34385EwW`, `C34378EwP`) и "нет писателя" для `botTargetId`; 4.3 `teeBotMetadata`; 5 детали пути отправки (`GwX`, `C37393GKy`, `138`, `Hf6`), id запросов `C20F.A0x()`; 6.1 утверждение о транспорте; 6.3 типы содержимого; 6.4 входящий обработчик; 7.1 id классов пути отправки запроса (`LX/D1D`, `LX/JjA`) и утверждение о неизменном пайплайне для `TeeClientToolOrchestrator`/`PsiSearchToolHandler`/`IplsdHandshakeExecutor` (подтверждено лишь присутствие файлов классов); 9.1-9.4 сверх пунктов в 13.4 (`tested`-воспроизведение нельзя повторить статическим анализом); 10 набросок Baileys и 11 потоки (inferred, id классов старые); 12 таблица сравнения (история до 2.26.41.6). Читатель флага 27635 не выяснен. Ни одно утверждение здесь не `tested`; ни один из doc_id не проверялся на живом сервере.
