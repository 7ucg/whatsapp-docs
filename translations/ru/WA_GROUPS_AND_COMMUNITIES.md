<!-- src-sha1: aa82bc24ddce8e6fe9a80da3067e603e13526cc3 -->
# WhatsApp Группы и сообщества — Full RE Report
**Версия:** 2.26.41.6 (поверхность протокола membership-approval/join-approval дополнительно проверена на 2.26.45.10, отмечено в тексте; точечная проверка 2.27.2.2 отмечена в тексте, отчёт не перепроверен полностью) | **Дата:** 2026-11-15
**Область:** структурная модель группы и сообщества (родительская группа, связанные подгруппы, подгруппа по умолчанию, общий чат), адресация JID, устаревшая поверхность протокола `w:g2`/`w:gp2`, каталог GraphQL-операций группы/сообщества `whatsapp-android-mex`, потоки создания/приглашения/административных действий, ссылки-приглашения и одобрение вступления в сообщество (`QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`, устаревший резервный путь `w:g2` и предполагаемая операция отправки `JoinMembershipForm`).

---

## 1. Что это

WhatsApp **сообщество** (community) не является отдельной адресуемой сущностью. Это **группа** — то же пространство JID, тот же парсер узла `<group>`, та же таблица `wa_group_admin_settings` — которая играет роль **родительской группы** для набора **связанных подгрупп**. Этот отчёт сводит вместе модель группы/сообщества, разбросанную по [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2 (классификация, адресация), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (таблицы БД), [WA_REPORTING.md](WA_REPORTING.md) (поверхность report-to-admin `w:g2`) и [WA_POLLS.md](WA_POLLS.md) (вариант опроса для подгруппы по умолчанию), и добавляет каталог MEX-операций группы/сообщества и находку про одобрение вступления в сообщество на 2.26.45.10.

### 1.1 Сущности

| Сущность | Адресация | Отношение | Уровень |
|--------|-----------|----------|------|
| Группа | собственный JID `@g.us` | — | found |
| Сообщество | **то же** пространство JID `@g.us`, что и у группы; классифицируется, но не типизируется отдельно | группа, выступающая родителем | found |
| Родительская группа | тип узла `<group>` **1** (присутствует дочерний элемент `parent`) | верхний уровень сообщества | found |
| Связанная подгруппа | тип узла `<group>` **2** (дочерний элемент `linked_parent jid`) | `linked_parent jid` указывает на JID родителя | found |
| Подгруппа по умолчанию | тип узла `<group>` **3** (дочерний элемент `default_sub_group`) | автоматически создаваемая подгруппа сообщества; локально `group_type` **3**, также триггер для `pollCreationMessageV2` (WA_POLLS §1) | found |
| Общий чат | тип узла `<group>` **6** (дочерний элемент `general_chat`) | чат сообщества в стиле объявлений | found |
| Обычная группа | тип узла `<group>` **0** | не связана с сообществом | found |

Классификация и извлечение JID родителя: `C23201A1a.A01` (типы 0/1/2/3/6 выше), `C23201A1a.A03` (читает JID родителя из `linked_parent jid`) — оба `found` в [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.3, здесь приводятся по ссылке, а не выводятся заново (id относятся к 2.26.41.6). `membership_approval_mode` для подгруппы по умолчанию наследуется от родителя: `parent/default_membership_approval_mode="request_required"`.

(2.27.2.2, `found`, rg по smali) Классификатор теперь `X/JRR.A02` в парсере узла группы `X/JRR` (id ротирован; найден заново по строковым литералам). Порядок проверки: дочерний элемент `parent` -> **1**; иначе `default_sub_group` -> **3**; иначе `general_chat` -> **6**; иначе `linked_parent` -> **2**; иначе **0**. Узел, у которого есть и `parent`, и `default_sub_group`, классифицируется как 1. Значение по умолчанию `parent/default_membership_approval_mode` = `request_required` по-прежнему читается в том же классе. Таблица типов выше не изменилась.

---

## 2. Модель адресации и участников

Сжато из [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1–2.2 (полные детали там; специфичные для group-history поля здесь опущены):

- узел `<group>`, устаревший путь `C23201A1a.A0C` (общий с уведомлениями группы); существует двойник MEX/SMAX (`AbstractC23204A1d`, `AN6`, `C23690AKd`). (2.27.2.2: класс парсера — `X/JRR`; литералы `creator_pn`, `s_o_pn`, `lid`, `phone_number`, `display_name`, `username`, `join_time`, `group_history_sent` по-прежнему все присутствуют в нём, `found`. Приведённые выше id классов относятся к 2.26.41.6 и заново не сопоставлялись.)
- Основные атрибуты: `id`, `creation`, `subject`, `s_t`/`s_o`/`s_o_pn`, `creator`/`creator_pn` (двойники `_pn` несут телефонный JID рядом с LID).
- `addressing_mode` (`lid` / `pn`) — хранится в `wa_group_admin_settings.addressing_mode`; всё, что не `pn`, читается как `lid`.
- `<participant jid lid phone_number type display_name username join_time group_history_sent>` (`C23201A1a.A05`, `C23205A1e.A0J`). `type` — атрибут роли участника в рамках группы, определяющий административный статус; `jid`/`lid`/`phone_number` несут две формы адреса в зависимости от `addressing_mode`.

Отдельного ключа вида `community_jid` или `newsletter_jid` нигде в клиенте не существует — подтверждено свежим кодовым доказательством в §11.3 ниже, что согласуется с моделью §1 "сообщество — это группа".

---

## 3. Устаревший протокол (`w:g2` / `w:gp2`)

Операции с группами до появления MEX всё ещё выполняются как бинарные XMPP IQ в пространстве имён `w:g2`; `w:gp2` фигурирует как один из вариантов push-стансы `notification` (инвентаризация в `Protocols/xml-stanzas`, `Protocols/xmpp-namespaces-android`, `found`). Конкретный, структурно восстановленный пример (`found`, `WASmaxGroupsGetGroupInfoRPC`):

```
iq[id=<stanzaId>, to=<groupJid>, type="get", xmlns="w:g2"]
  query[request=<string>, phash=<string?>]
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (optional, min=0 max=1)
```

(2.27.2.2: дочерний элемент `add_request` с литералами `code` и `expiration` по-прежнему разбирается в `X/QzB`; id классов RPC выше/ниже — это id 2.26.41.6, форма IQ заново не трассировалась.) Варианты ответа: `ClientError` / `ServerError` / `Success` (полные метаданные группы: участники, тема, дата создания, описание, настройки эфемерности). То же пространство имён несёт не связанные с этим операции над группами, документированные в другом месте репозитория и здесь не повторяемые:

- Report-to-admin (`<iq to=groupJid type=set xmlns=w:g2><reports><report message_id=.../></reports></iq>`) и переключатель admin-report (`allow_admin_reports`/`not_allow_admin_reports`) — [WA_REPORTING.md](WA_REPORTING.md) §9.
- Устаревший резервный путь для запросов на одобрение вступления — §11.2 ниже.

---

## 4. Поверхность MEX GraphQL

Каталог persisted-query `whatsapp-android-mex`, `found in` в поставляемом ассете `whatsapp-android-mex_client_persist_ids.json`. Значения `doc_id` меняются при каждой сборке APK (зафиксировано 95 ротаций между 2.26.41.6 и 2.26.45.10, `Querys/graphql-diff-2.26.41.6-to-2.26.45.10.md` в research archive) — столбцы `doc_id (2.26.41.6)` ниже — исходный снапшот; столбцы `doc_id (2.27.2.2)` прочитаны из `whatsapp-android-mex_client_persist_ids.json` версии 2.27.2.2 (`found`, ничего не `tested`). Между 2.26.49.6 и 2.27.2.2 ротировался только `CreateGroup` (`Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); из 21 операции группы ниже, бывших в каталоге 2.26.41.6, у 13 с тех пор изменился `doc_id`, у 8 — нет (помечены `=`). Каталог Android в 2.27.2.2 содержит 260 операций (252 в 2.26.49.6).

### 4.1 Операции группы (21)

| Операция | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Тип |
|---|---|---|---|
| `AddParticipantsToGroupV2` | `28425601030437902` | `29208808405467271` | Mutation |
| `AddParticipantsToGroupsV3` | `26857242513977310` | `29552535667666170` | Mutation |
| `AddParticipantsToInteropGroup` | `25732168276369451` | = | Mutation |
| `AllowNonAdminGroupCreation` | `32024438593867697` | = | Query |
| `CreateGroup` | `38588807217433890` | `29845454451756663` | Mutation |
| `GetPreRegGroupAddRequestsQuery` | `25018599251091282` | `24289956657350147` | Query |
| `GroupMembershipRequestUpdate` | `29469157542702726` | `28746221238391491` | Mutation |
| `GroupsCreateInteropGroup` | `25726817620301611` | = | Mutation |
| `GroupsStoreAndSendInvitesSMSMutation` | `27018112604523582` | = | Mutation |
| `GroupsStoreInvitesSMSMutation` | `25508574885415377` | = | Mutation |
| `JoinMembershipForm` | отсутствует (новое в каталоге 2.26.45.10) | `28997137096573014` | unknown |
| `LeaveInteropGroup` | `25346167795013271` | = | Query |
| `QueryBatchGetGroups` | `28340966318889583` | `40195257903454045` | Query |
| `QueryGroupInfo` | `38342717635376065` | `29285896334373480` | Query |
| `QueryGroupInfoByCode` | `27616410928049563` | `29181721814794962` | Query |
| `QueryInteropGroupInfo` | `32734144032867938` | `39533770812933291` | Query |
| `QueryLinkedGroupInfo` | `28221051120830416` | `29322349470692183` | Query |
| `QueryMembershipApprovalRequests` | `28845604101745223` | `28584744077887639` | Query |
| `QueryParticipatingGroups` | `28394594513526802` | `41042376402019827` | Query |
| `QuerySuggestedGroups` | `26012055225051917` | `24787010514300288` | Query |
| `SetGroupProperty` | `24688994337458819` | = | Mutation |
| `SetGroupResetInviteLink` | `24812851838367451` | = | Mutation |

В таблице 22 строки: «21» в заголовке считает операции, присутствовавшие в каталоге 2.26.41.6; `JoinMembershipForm` — 22-я (в нём отсутствовала).

#### 4.1a Операции группы, которых нет в таблице 2.26.41.6 (2.27.2.2)

Корзина `group` в research archive содержит в 2.27.2.2 32 операции (`Querys/mex/group.md`): 22 выше плюс 10 ниже, все `found` в каталоге 2.27.2.2 и отсутствуют в каталоге 2.26.41.6. Четыре из них (`GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `RemoveGroupParticipants`) новые в 2.27.2.2 относительно 2.26.49.6; остальные шесть были в каталоге уже в 2.26.49.6 или раньше (точная версия первого появления здесь заново не выводилась). Вызывающие классы ниже найдены через rg по smali 2.27.2.2 (id классов ротируются, поэтому стабильный ориентир — читаемые имена `com/whatsapp/...`); столбец «Функция» — `inferred` по именам и переменным, если не указано иное.

| Операция | doc_id (2.27.2.2) | Вызывающий / переменные (`found`) | Функция |
|---|---|---|---|
| `GroupJoin` | `29530803659920714` | `com/whatsapp/community/mex/MexJoinSubgroupApi.joinSubgroup`; `mode` = `JOIN_LINKED_SUBGROUP`, `parent_group_jid`, `subgroup_jid`, `join_linked_subgroup_metadata` внутри `group_join_metadata`; типы результата `XWA2ParticipantSuccess` / `XWA2ParticipantError` | вступление в связанную подгруппу сообщества (`inferred`) |
| `GroupRevokeAddRequests` | `29070987819270580` | вызывающий не найден: строка с именем в smali не встречается | `unknown` (имя намекает на отзыв запросов на добавление) |
| `GroupUpdateParticipantProperty` | `40529848596662073` | `com/whatsapp/group/acknowledge/MexAcknowledgeGroupApi.acknowledgeGroup`; переменные `group_id`, `acknowledge`. `AcknowledgeGroupHelper` по-прежнему содержит устаревший путь подтверждения `w:g2` (pref `group_ack_unsent_gjids`); по данным research archive, выключенная по умолчанию AB-проп (id 45522) выбирает путь MEX (`inferred`) | установка свойства отдельного участника; единственный найденный вызывающий подтверждает группу |
| `RemoveGroupParticipants` | `31077259161862970` | `X/0bn` (менеджер групп) и `com/whatsapp/community/product/CommunityMembersViewModel`; переменные `group_id`, `participants_v2`, `input` | удаление участников из группы или сообщества (`inferred`) |
| `QueryMembershipForm` | `28900677919617443` | `X/P8J` (id класса ротируется) | чтение формы вступления группы (`inferred`, переменные не восстановлены) |
| `QueryMembershipFormRequests` | `29191635107172217` | `X/R04`, лог-тег `MembershipFormAdminApi` | список запросов формы вступления на стороне администратора (`inferred`) |
| `QueryGroupRootKey` | `28957279197275836` | `X/Qzf` | получение корневого ключа группы (`inferred` по имени; см. `group_root_key_mapping`, §12) |
| `GroupIntegritySignalsQuery` | `29546466778291252` | `com/whatsapp/integrityfeatures/GroupIntegrityFeaturesFetcher` | получение сигналов целостности группы (`inferred`) |
| `GetPreRegGroupSetupQuery` | `30376131075307164` | `X/CdW` | настройка группы до регистрации (`inferred`) |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` | `X/Ccy` | приглашения в группу до регистрации (`inferred`; `PreRegGroupInviteMessageSender` существует в `com/whatsapp/invite/delivery/`) |

### 4.2 Операции сообщества (4; 5 в 2.27.2.2)

| Операция | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Тип |
|---|---|---|---|
| `QueryCommunityParticipantCount` | `31981537024824321` | `24831282379859022` | Query |
| `QueryCommunityParticipants` | отсутствует (новое в 2.27.2.2) | `30855910830677640` | Query |
| `QuerySubgroupParticipantCount` | `24784259781196779` | `24822575720735250` | Query |
| `QuerySubgroups` | `25554052094203120` | `25830962826503979` | Query |
| `UpdateCommunityOwner` | `24781435194845316` | `=` | Mutation |

`QueryCommunityParticipants` (новое в 2.27.2.2, `found`): вызывающий `com/whatsapp/community/mex/MexGetLinkedGroupsParticipantsApi.getParticipantJids`, переменная `group_id`, возвращает JID участников связанных групп сообщества (функция `inferred` по классу и лог-строкам). `GroupJoin` (§4.1a) — операция вступления в подгруппу сообщества.

В этом каталоге не существует операции с именем `CreateCommunity` — `unknown`, является ли создание сообщества локальным клиентским мастером, который сцепляет `CreateGroup` + вызовы связывания, или серверным неявным повышением группы до родительской; в этом проходе не разрешено.

### 4.3 Переменные, восстановленные из точек вызова в APK (`found`)

| Операция | Переменные | Точка вызова |
|---|---|---|
| `CreateGroup` | `participants`, `subject`, `expiration_time_in_sec`, `trigger`, `member_add_mode`, `member_link_mode`, `member_share_group_history_mode`, `username`, `user_lid` | `X/C36500G6k.java` |
| `CreateGroup` (2.27.2.2) | строки в `CreateGroupApiHandler` (`X/RIu`, `found`) сверх списка 2.26.41.6: `properties`, `encryption_keys`, `membership_form_key`, `group_encryption_key` (проверяется на 32 байта), `membership_form` с `questions`, `key_id`, `public_key_payload` (проверяется на 1–2048 байт), а также `create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`, `description_id`, `bot_jid`, `tctoken`, `privacy_token`. Тот же класс строит и устаревший IQ `create` в `w:g2`, литералы по транспортам не разделены, поэтому какие строки являются переменными MEX — `unknown`. Создатель может прикладывать ключи зашифрованной формы вступления при создании (`inferred` по именам). | `X/RIu` (2.27.2.2) |
| `AddParticipantsToGroupV2` | `mode`, `user_lid`, `username`, `group_id`, `participants`, `add_participants_metadata`, `input` | `X/C08600aH.java` |
| `AddParticipantsToGroupsV3` | `mode`, `group_ids`, `participants`, `tctoken`, `privacy_token`, `add_participants_metadata` | `X/RunnableC24380AnV.java` |
| `QueryGroupInfo` | `group_jid`, `query_context`, `input` | `X/C08630aK.java` |
| `QueryGroupInfoByCode` | `invite_code`, `query_context`, `get`, `input` | `X/C08600aH.java` |
| `QueryLinkedGroupInfo` | `group_jid`, `sub_group_jid_hint`, `query_context`, `input` | `X/JOF.java` |
| `QueryBatchGetGroups` | `group_jid`, `query_context`, `groups`, `request_context` | `X/FGG.java` |
| `QueryParticipatingGroups` | `input` | `X/C16710ou.java` |
| `GroupMembershipRequestUpdate` (2.27.2.2) | `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` (`found`; ранее «точка вызова не трассирована») | `X/Cdo` (2.27.2.2) |
| `JoinMembershipForm` (2.27.2.2) | `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token`, `reporting_token_version`; режимы join-метаданных в том же билдере: `USE_INVITE_LINK` (`invite_code`), `ACCEPT_ADD_REQUEST` (`add_request_code`, `admin`, `expiration`, `group_jid`), `JOIN_LINKED_SUBGROUP` и `RETRY_MEMBERSHIP_REQUEST` (`group_jid`). См. §11.2. | `X/Rgw` (2.27.2.2) |
| `SetGroupProperty` | см. §9 | `X/A18.java`, `X/A19.java` |
| `SetGroupResetInviteLink` | `group_id`, `query_context`, `group_input`, `group_jid`, `max_use`, `seconds_for_expiry` | `X/C54392a5.java` (изменено в 2.27.2.2: билдер `X/BH9` задаёт только `group_jid`; строки `max_use` и `seconds_for_expiry` нигде не встречаются в smali 2.27.2.2, поэтому список переменных 2.26.41.6 для этой сборки не подтверждён) |
| `AllowNonAdminGroupCreation` | `allow_non_admin_sub_group_creation` (bool) | `com/whatsapp/community/mex/AllowNonAdminSubGroupCreationGraphQlHandler.java` |
| `QuerySuggestedGroups` | `group_input` | `com/whatsapp/community/mex/GetSuggestedGroupsGraphQlHandler.java` |
| `QuerySubgroups` | `group_input` | `com/whatsapp/community/mex/GetSubgroupsGraphQlHandler.java` |
| `UpdateCommunityOwner` | `new_role`, `group_id`, `role_updates`, `user_jid` | `com/whatsapp/community/mex/TransferCommunityOwnershipGraphQlHandler.java` |
| `GroupsStoreAndSendInvitesSMSMutation` | `server_sent_sms`, `participants`, `entry_point`, `is_bundle_invite`, `participant`, `group_jid` | `com/whatsapp/invite/api/ServerSentGroupInviteMutationHelper.java`, `com/whatsapp/invite/ui/SMSPreviewGroupInviteBottomSheetFragment.java` |
| `GroupsStoreInvitesSMSMutation` | `partcipants` (sic), `group_jid` | `X/C67052zD.java` |
| `AddParticipantsToInteropGroup` | `gid`, `participants`, `jid`, `input` | `X/C3ZT.java` |
| `QueryInteropGroupInfo` | `gid`, `group_input` | `X/C3ZT.java` |

Для остальных (`GetPreRegGroupAddRequestsQuery`, `GroupsCreateInteropGroup`, `LeaveInteropGroup`, `QueryCommunityParticipantCount`, `QuerySubgroupParticipantCount`) точка вызова статически не восстановлена: `unknown`, вероятно отправляют `{}`.

(Повторная проверка 2.27.2.2, `found`: читаемо названные обработчики `AllowNonAdminSubGroupCreationGraphQlHandler`, `GetSuggestedGroupsGraphQlHandler`, `GetSubgroupsGraphQlHandler`, `TransferCommunityOwnershipGraphQlHandler` по-прежнему существуют в `com/whatsapp/community/mex/` с указанными выше именами переменных (`new_role`, `role_updates`, `allow_non_admin_sub_group_creation`). Id точек вызова `X/...` в таблице — это id 2.26.41.6, они ротировались; строки `membership_approval_mode_enabled`, `limit_sharing_trigger`, `limit_sharing_enabled`, `previous_id`, `member_share_group_history_mode`, `sub_group_jid_hint`, `add_participants_metadata`, `server_sent_sms`, `is_bundle_invite` и `partcipants` (sic) все по-прежнему присутствуют в smali 2.27.2.2, так что эти имена переменных остаются в силе.)

---

## 5. Создание группы

`CreateGroup` (§4.3) задаёт `member_add_mode`, `member_link_mode`, `member_share_group_history_mode` в момент создания — те же три административных свойства, которые позже редактирует `SetGroupProperty` (§9). `trigger` — строковый тег точки входа (`found`, точный набор значений в этом проходе не перечислен).

(2.27.2.2, `found`) `doc_id` `CreateGroup` ротировался: `29552849597631736` (2.26.49.6) -> `29845454451756663`. Обработчик (`CreateGroupApiHandler`, `X/RIu`) отклоняет запрос, в котором есть одновременно дочерние `<parent/>` и `<participant/>` (строка `cannot have both <parent/> and <participant/> tags`), так что сообщество (родитель) создаётся без участников; он же несёт строки формы вступления и группового ключа шифрования, перечисленные в §4.3. Это прочтение правила parent/participant основано только на строке ошибки (`inferred`).

---

## 6. Ссылки-приглашения и инвайты

| Элемент | Детали | Уровень |
|------|--------|------|
| Сброс/создание ссылки-приглашения | `SetGroupResetInviteLink`: `group_id`, `group_jid`, `max_use`, `seconds_for_expiry` (2.27.2.2: билдер `X/BH9` задаёт только `group_jid`; остальных трёх имён нет в smali 2.27.2.2, см. §4.3) | found (2.26.41.6); частично не подтверждено в 2.27.2.2 |
| Разрешение кода приглашения | `QueryGroupInfoByCode`: `invite_code` -> информация о группе | found |
| SMS-приглашение (пакетное) | `GroupsStoreAndSendInvitesSMSMutation`: `participants`, `entry_point`, `is_bundle_invite`, `server_sent_sms` | found |
| SMS-приглашение (только сохранение) | `GroupsStoreInvitesSMSMutation`: `group_jid`, participants | found |
| Список разрешений/запретов | БД `wa_group_add_allow_list`, `wa_group_add_black_list` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |
| Приглашения не-пользователям WhatsApp | БД `group_non_wa_invites` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |

### 6.1 Форма сообщения `groupInviteMessage`

`Message.groupInviteMessage`, поле **28**, вложенный тип `Message.GroupInviteMessage` (найдено в WAProto.proto):

| Поле | # | Тип |
|-------|---|------|
| `groupJid` | 1 | string |
| `inviteCode` | 2 | string |
| `inviteExpiration` | 3 | int64 |
| `groupName` | 4 | string |
| `jpegThumbnail` | 5 | bytes |
| `caption` | 6 | string |
| `contextInfo` | 7 | ContextInfo |
| `groupType` | 8 | enum `GroupType` |

`GroupType`: `DEFAULT` = 0, `PARENT` = 1 — само сообщение-приглашение различает обычное приглашение в группу от приглашения в сообщество (родительскую группу), что согласуется с моделью §1 "сообщество — это классифицированная группа". В том же proto-файле существует отдельный, не связанный с этим верхнеуровневый тип `GroupInviteMessage`; эта таблица охватывает только вложенный `Message.GroupInviteMessage`, используемый в поле 28.

(2.27.2.2, `found`) Извлечённый proto 2.27.2.2 по-прежнему содержит `groupInviteMessage = 28` и поля `GroupInviteMessage` 1-8 с теми же номерами и типами, что в таблице. Экстрактор выдаёт `GroupType` лишь как единичную незаполненную заглушку, поэтому значения `DEFAULT` = 0 / `PARENT` = 1 в этой сборке заново не подтверждены (оставлены из источника WAProto выше). В diff proto 2.26.49.6 -> 2.27.2.2 нет изменений приглашений в группу и группы/сообщества.

---

## 7. Участники: добавление, предложение, перечисление

| Операция | Назначение (предположение по имени + переменным) |
|---|---|
| `AddParticipantsToGroupV2` / `V3` | добавить одного или нескольких пользователей в одну или несколько групп |
| `QueryParticipatingGroups` | перечислить группы, в которых состоит вызывающий |
| `QueryBatchGetGroups` | пакетное получение метаданных для набора JID групп |
| `QuerySuggestedGroups` | поверхность предложений сообществ/групп; БД `member_suggested_groups_v2` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) |
| `QuerySubgroups` / `QuerySubgroupParticipantCount` / `QueryCommunityParticipantCount` | счётчики уровня сообщества по связанным подгруппам |

Атрибут `<participant type=...>` (§2) несёт флаг admin/роли в рамках группы, а `group_participant_user.rank` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §3.6) сохраняет его локально — таким образом ранг администратора существует как понятие, но в этом каталоге не найдено явной MEX-операции повышения/понижения или удаления участника в каталоге 2.26.41.6 (21/4 операций группы/сообщества выше являются исчерпывающими для 2.26.41.6). **Unknown**: идёт ли этот путь по-прежнему чисто через устаревший IQ со списком участников `w:g2` (согласуется с тем, что само имя `AddParticipantsToGroupV2` подразумевает существование предшественника V1) или под каким-то именем операции вне подстрок-корзин `group`/`community`; в этом проходе не разрешено.

(изменено в 2.27.2.2) В каталоге теперь есть операция удаления участников: `RemoveGroupParticipants` (`31077259161862970`; переменные `group_id`, `participants_v2`, `input`; вызывающие `X/0bn` и `CommunityMembersViewModel`, `found`), а также `GroupUpdateParticipantProperty` (`40529848596662073`) и `QueryCommunityParticipants` (`30855910830677640`), см. §4.1a/§4.2. Повышение/понижение по-прежнему не разрешено: единственный найденный вызывающий `GroupUpdateParticipantProperty` — путь подтверждения группы, поэтому `unknown`, используется ли он для смены ролей. `X/0bn` также по-прежнему содержит литералы устаревшего IQ участников `w:g2` (`add`, `remove`, `revoke`, `admin`, `found`), то есть операции MEX соседствуют с устаревшим путём (`inferred` миграция транспорта; для пути подтверждения research archive фиксирует ветку MEX как выключенную по умолчанию за AB-пропом).

---

## 8. Interop-группы (кратко)

`AddParticipantsToInteropGroup`, `GroupsCreateInteropGroup`, `QueryInteropGroupInfo`, `LeaveInteropGroup` — параллельный небольшой набор операций над группами для групп, связанных мостом со сторонними сервисами ("interop"). Здесь вне области, за исключением их перечисления; модель согласия/моста interop, в которую они встроены, см. [WA_INTEROP.md](WA_INTEROP.md).

---

## 9. Административные настройки — `SetGroupProperty`

**Переменные** (`found`, `X/A18.java`, `X/A19.java`; 2.27.2.2: билдер операции — `X/CCk`, и каждое имя переменной в таблице ниже по-прежнему присутствует как строка в smali 2.27.2.2, например `membership_approval_mode_enabled` в `X/Av4`, `limit_sharing_*` в `com/whatsapp/limitsharing/LimitSharingSettingActivity`; `doc_id` не изменился, `24688994337458819`):

| Поле | Тип | Значение | Уровень |
|-------|------|---------|------|
| `group_id` | str | целевая группа | found |
| `subject` | str | название группы | found |
| `description` | str | описание группы | found |
| `previous_id` | str | маркер оптимистичной конкурентности / предыдущего значения (предположение) | inferred |
| `member_add_mode` | str | кто может добавлять участников (`all_member_add` / другое, зеркалирует устаревший дочерний элемент `<member_add_mode>`, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1) | found |
| `member_link_mode` | str | режим разрешения на ссылку-приглашение (предположение по имени) | inferred |
| `member_share_group_history_mode` | str | `ADMIN_SHARE` / `ALL_MEMBER_SHARE`, полный enum и маппинг системных сообщений в [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4 — здесь не повторяется | found |
| `membership_approval_mode_enabled` | bool | включает/выключает фильтрацию запросов на вступление для этой группы — см. §11 | found |
| `limit_sharing`, `limit_sharing_enabled`, `limit_sharing_trigger` | str/bool/str | переключатель ограничения пересылки для этой группы (предположение: ограничение "limit sharing" на пересылку) | inferred |
| `input` | str | объект-обёртка/контекст (структура не раскрыта) | unknown |

Серверный аналог уведомления и полный список колонок `wa_group_admin_settings` (`restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `require_membership_approval`, `addressing_mode`, `allow_member_labels`, …) находятся в [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4 — перекрёстная ссылка, не дублируется.

---

## 10. Структура, специфичная для сообщества

| Элемент | Детали | Уровень |
|------|--------|------|
| Перечисление подгрупп | `QuerySubgroups` (`group_input`) | found |
| Счётчики подгрупп/сообщества | `QuerySubgroupParticipantCount`, `QueryCommunityParticipantCount` | found (операции существуют), unknown (переменные) |
| Поиск связанной группы | `QueryLinkedGroupInfo` (`group_jid`, `sub_group_jid_hint`) — разрешает подгруппу по её родителю | found |
| Участники связанных групп (2.27.2.2) | `QueryCommunityParticipants` (`group_id`) через `MexGetLinkedGroupsParticipantsApi` — JID участников связанных групп сообщества | found (операция, вызывающий, переменная); функция inferred |
| Вступление в связанную подгруппу (2.27.2.2) | `GroupJoin`, режим `JOIN_LINKED_SUBGROUP` (`parent_group_jid`, `subgroup_jid`) через `MexJoinSubgroupApi` | found |
| Передача владения | `UpdateCommunityOwner` (`new_role`, `group_id`, `role_updates`, `user_jid`) | found |
| Переключатель создания подгрупп не-администраторами | `AllowNonAdminGroupCreation` (`allow_non_admin_sub_group_creation` bool) | found |
| Вариант опроса для подгруппы по умолчанию | `pollCreationMessageV2` — слот опроса, используемый когда чат является подгруппой по умолчанию (`group_type == 3`) — [WA_POLLS.md](WA_POLLS.md) §1, §3.3 | found |
| Таблицы БД | `subgroup_info`, `community_settings`, `group_relationship` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4) | found |

---

## 11. Одобрение вступления и одобрение вступления в сообщество

### 11.1 Группы: фильтрация запросов на вступление

`membership_approval_mode_enabled` (`SetGroupProperty`, §9) включает фильтрацию вступления с одобрением админа для группы; `wa_group_admin_settings.require_membership_approval` — сохраняемый флаг ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). Для **подгруппы** сообщества значение по умолчанию наследуется от родителя: `parent/default_membership_approval_mode="request_required"` (§1.1, `C23201A1a`). Хранение ожидающих запросов разделено по тому, кто может их одобрять: `group_membership_approval_requests` (видно администратору) и `non_admin_group_membership_approval_requests`; `group_membership_form_questions` содержит настроенные администратором вопросы, на которые должен ответить вступающий, а `group_membership_count` отслеживает агрегированные счётчики (все `found`, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). `group_membership_form_questions` — конкретное клиентское доказательство существования потока формы вступления — напрямую относящееся к `JoinMembershipForm` ниже.

(2.27.2.2, `found`) К потоку формы относятся ещё две локальные таблицы: `group_membership_form_submissions` (сторона администратора: `request_status`, `membership_form_submission`, `membership_form_submission_ciphertext_hash`, `membership_form_submission_state`, ключ — `group_jid` + `requester_jid`; `Etc/app-data-root/db-wa.md` в research archive указывает её как попадающую в резервную копию `wa-backup.db`) и `group_membership_form_requester_answers` (сторона вступающего, пишется из `X/Rgw`, лог-теги `group_membership_form_requester_answers/save` и `/replace`). В smali 2.27.2.2 есть путь расшифровки `GroupRootKeyJoinAnswersCrypto` (`X/REr`: логи `decryptAnswers/cryptoFailed` и `keyMissing`, `ML-KEM-1024 decapsulated shared secret unexpected size`, проверки AES-GCM с 12-байтовым IV и 32-байтовым ключом). Прочтение: ответы формы хранятся зашифрованными и расшифровываются одобряющим администратором с помощью корневого ключа группы; это `inferred` по именам классов и строкам, схема ключей не трассировалась. Все перечисленные выше имена таблиц присутствуют в smali 2.27.2.2 (проверено rg по каждой таблице из §12).

### 11.2 Поверхность протокола: основной путь MEX + устаревший резервный путь

`com/whatsapp/group/data/GroupFetchAllMembershipApprovalRequestsJob` (`found`, smali 2.26.45.10; имя класса и пакета подтверждено заново в 2.27.2.2) реализует "получить ожидающие одобрения администратора запросы на вступление" для `groupJidRawString`, с runtime-переключением через `LX/00E;->A0G(LX/00E;LX/00g;)Z` по идентификатору флага `LX/4WC;->A04` (читается через `LX/00U;->A03(0x10d4)`). Эти id шлюза относятся к 2.26.45.10; в 2.27.2.2 литерала `0x10d4` в задании нет, переключатель MEX-против-устаревшего читается через объект config-flag (`LX/BfK;->A08`, только метка id) с `LX/07T;->A1M`, так что id флага 2.26.45.10 не переносится:

| Путь | Условие | Механизм |
|------|-----------|----------|
| MEX | флаг включён | `GraphQlCallInput` с `query_context="INTERACTIVE"` и целевым `GroupJid`, операция **`QueryMembershipApprovalRequests`** в пространстве имён `whatsapp-android-mex` |
| Устаревший бинарный IQ | флаг выключен (резерв `LX/0RD`) | `<iq type="get" xmlns="w:g2" to="<group_jid>" id="..."><membership_approval_requests/></iq>` |

`doc_id` для `QueryMembershipApprovalRequests` меняется обычным образом между сборками: `28845604101745223` (2.26.41.6) → `28584744077887639` (2.26.45.10); тот же `28584744077887639` есть в каталоге 2.27.2.2 (ротации между 2.26.45.10 и 2.27.2.2 нет, `found`). Административная мутация одобрения/отказа `GroupMembershipRequestUpdate` — её аналог (`29469157542702726` → `28746221238391491`, тот же паттерн обычной ротации, `28746221238391491` также в 2.27.2.2); её точка вызова для 2.26.45.10 не трассирована, но это единственная административная мутация в каталоге, одобряющая или отклоняющая запросы (§4.1). (2.27.2.2) Точка вызова найдена в `X/Cdo`: переменные `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` — одна мутация несёт и списки одобрения, и списки отказа.

(2.27.2.2, `found`) У задания есть **третий путь** рядом с MEX и устаревшим: ветка вызывает `X/R04` (`MembershipFormAdminApi`, операция MEX `QueryMembershipFormRequests`, §4.1a), а AB-проп с id `0x73e9` (29673) читается в том же задании через `LX/07T;->A1J`. Что проп управляет этой веткой и означает «получать запросы формы вступления для групп, у которых есть форма», — `inferred` (условия ветки не декодированы полностью). Задание также содержит лог-строки бюджета выборки и таймаута (`Membership review fetch budget exhausted`, `Pending membership requests timed out`), которых нет в описании 2.26.45.10 выше (новые ли они в 2.27.2.2 — `unknown`, старого дерева нет). Контекст запроса `INTERACTIVE` и устаревший IQ `<membership_approval_requests/>` под `xmlns="w:g2"` по-прежнему в задании.

`JoinMembershipForm` (doc_id `28997137096573014`, без изменений в 2.27.2.2) — действительно новая операция в каталоге 2.26.45.10 — отсутствует в 2.26.41.6, не ротация существующей операции. Её имя в сочетании с таблицей `group_membership_form_questions` (§11.1) делает её наилучшим кандидатом на мутацию отправки со стороны вступающего "ответить на вопросы формы вступления администратора и запросить вступление". Для 2.26.45.10 её точка вызова не трассирована: **inferred**, а не found.

(2.27.2.2, `found`) Точка вызова теперь найдена: `X/Rgw` строит `GraphQlCallInput` с именем `JoinMembershipForm` в `whatsapp-android-mex` с переменными `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token` и `reporting_token_version`. Тот же билдер заполняет `group_join_metadata` одним из четырёх режимов (`USE_INVITE_LINK`, `ACCEPT_ADD_REQUEST`, `JOIN_LINKED_SUBGROUP`, `RETRY_MEMBERSHIP_REQUEST`; §4.3), а тот же класс сохраняет ответы вступающего в `group_membership_form_requester_answers`. То есть запрос на вступление, зашифрованные ответы формы и токен отчётности идут одной мутацией; отправляется ли операция при каждом вступлении или только при наличии формы — `unknown` (билдер ветвится по наличию payload формы; другая ветка не декодирована). Роль «отправка зашифрованных ответов формы вступления при вступлении» остаётся `inferred` по именам переменных; форма ответа `unknown`; не `tested`.

### 11.3 Одобрение вступления в сообщество конкретно (2.26.45.10, found; перепроверено на 2.27.2.2)

Новый пакет `com/whatsapp/community/product/joinapproval/`, один класс: `CommunityJoinApprovalNuxBottomSheet` — локальный пояснительный лист UI ("для вступления в это сообщество потребуется одобрение администратора"), сам не является точкой сетевого вызова.

- Конструируется `LX/3IN;->C3f` с аргументами bundle `"group_jid"` (собственный JID сообщества, читается как строка raw-JID группы) и `"community_name"`.
- Обработчик основной кнопки `LX/3Ge;->C3f`, `pswitch_28`: читает сохранённый `GroupJid`, вызывает `LX/122;->A01(Context, GroupJid, Integer)Intent`, запускает через `LX/0KC;->A02`, закрывает лист.
- (2.27.2.2, `found`) Класс `com/whatsapp/community/product/joinapproval/CommunityJoinApprovalNuxBottomSheet` по-прежнему единственный в этом пакете и по-прежнему конструируется с bundle-аргументами `"group_jid"` и `"community_name"`, теперь из `X/4zE`; `X/3P1` читает его поля. Два id обработчиков выше — id 2.26.45.10, заново они не разрешались.

**Ключевая находка:** сообщество адресуется через `group_jid`, а не через отдельный ключ вида `community_jid`/`newsletter_jid` — это прямое подтверждение кодом, а не просто соглашение об именовании, модели §1/§2 "сообщество — это группа". В каталоге нигде не существует операции вида `Community*ApprovalRequests`; ожидающие запросы на вступление в сообщество идут по той же самой паре MEX `QueryMembershipApprovalRequests` / `GroupMembershipRequestUpdate` (и тому же устаревшему резервному пути `w:g2`), что использует обычная группа, потому что задача одобрения вступления видит только `groupJidRawString`.

### 11.4 Вердикт

| Утверждение | Уровень |
|-------|------|
| Сообщество адресуется через `group_jid`, тот же путь кода, что у групп | found |
| Список ожидающих запросов: MEX `QueryMembershipApprovalRequests` | found |
| Одобрение/отказ: MEX `GroupMembershipRequestUpdate` | found (операция каталогизирована; точка вызова `X/Cdo` найдена в 2.27.2.2, переменные `group_id`, `approve_participants`, `reject_participants`) |
| Устаревший резервный путь: `<iq xmlns="w:g2"><membership_approval_requests/></iq>` | found |
| Переключатель фичи, выбирающий MEX vs. устаревший путь | found (id флага `0x10d4`, 2.26.45.10, не его текущее состояние раскатки; не перенесён в 2.27.2.2, см. §11.2) |
| Третий путь: запросы формы вступления через `QueryMembershipFormRequests` (2.27.2.2) | found (операция, вызывающий `X/R04`, AB-проп `0x73e9` читается в задании); роль шлюза inferred |
| `JoinMembershipForm` строится на клиенте с переменными из §11.2 (2.27.2.2) | found |
| Сторона отправки — `JoinMembershipForm` (роль операции) | inferred |
| Форма ответа `JoinMembershipForm`, серверная валидация | unknown |
| Серверная логика принятия/валидации | unknown (только статический анализ, перехвата трафика не было) |

---

## 12. Перекрёстная ссылка на локальное хранилище

Полные списки колонок находятся в [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md); это таблица-указатель, а не дубликат:

| Таблица | Роль |
|-------|------|
| `wa_group_admin_settings` | административные настройки группы (режим адресации, история, одобрение, ограничение пересылки, ...) |
| `group_participant_user`, `group_past_participant_user`, `group_participant_device` | текущие/прошлые участники, ранг, состояние sender-key на уровне устройства |
| `group_membership_approval_requests`, `non_admin_group_membership_approval_requests` | ожидающие запросы на вступление, разделённые по видимости для одобряющего |
| `group_membership_form_submissions`, `group_membership_form_requester_answers` (2.27.2.2) | сохранённые отправки на стороне администратора (зашифрованы, колонка состояния) и сохранённые ответы на стороне вступающего, §11.1 |
| `group_membership_form_questions` | настроенные администратором вопросы формы вступления (§11.1, §11.2) |
| `group_membership_count` | агрегированные счётчики |
| `subgroup_info`, `community_settings`, `group_relationship` | структура сообщества/подгруппы |
| `member_suggested_groups_v2` | поверхность предложенных групп |
| `group_suspension_appeal` | состояние апелляции на приостановку группы |
| `group_non_wa_invites` | приглашения контактам, не являющимся пользователями WhatsApp |
| `group_root_key_mapping` | маппинг корневого sender-key |

---

## 13. Примечания по реализации Baileys / velowa

Все MEX-операции группы/сообщества используют тот же конверт IQ `w:mex`, что и любой другой persisted query в этом репозитории (`Protocols/mex-graphql`, `graphql-invocation-guide.md`):

```js
const res = await sock.query({
  tag: 'iq', attrs: { to: 's.whatsapp.net', type: 'get', xmlns: 'w:mex' },
  content: [{ tag: 'query', attrs: { query_id: '<doc_id>' },
    content: Buffer.from(JSON.stringify({ queryId: '<doc_id>', variables })) }],
})
```

Устаревшее получение метаданных группы/участников остаётся на `w:g2` и уже реализовано в большинстве библиотек WA Web (вызовы вида `groupMetadata`, `groupQuery`); одобрение вступления требует явного добавления IQ из §11.2 — большинство библиотек его не запрашивают.

| Почему это не работает | Исправление |
|---------------|-----|
| Захардкоженный `doc_id` для любой операции группы/сообщества | `doc_id` меняется при каждой сборке APK (подтверждено: только между 2.26.38.10 и 2.26.41.6 поменялось 4 операции группы; 13 из 21 операции в §4.1 различаются между 2.26.41.6 и 2.27.2.2, а `CreateGroup` ротировался снова с 2.26.49.6 на 2.27.2.2); обновлять из актуального извлечения каталога, не фиксировать |
| Предположение, что одобрение вступления всегда идёт через устаревший `w:g2` | Это управляется флагом; как только флаг включён на сервере для аккаунта, ожидающие запросы отображаются только через MEX `QueryMembershipApprovalRequests` — реализуйте оба пути или только MEX на будущее |
| Предположение, что у сообщества свой тип JID | Это не так — адресуйте его собственным JID `@g.us` родительской группы, как любую операцию с группой |
| Попытка программно отправить запрос на вступление с фильтрацией | Имена переменных `JoinMembershipForm` `found` (2.27.2.2, §11.2), но ответы отправляются как `encrypted_payload` под `key_id` плюс `reporting_token`; построение ключа и payload и ответ не трассировались, так что пока нельзя реализовать с уверенностью |

---

## 14. Ключевые различия

- **Сообщество — это классифицированная группа, а не отдельная сущность.** Нет `community_jid`; собственный JID сообщества — это JID группы с типом узла 1 (`parent`).
- **`member_share_group_history_mode`** (кто может делиться недавней историей с новыми участниками, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4) не связано с **`membership_approval_mode_enabled`** (фильтрация запросов на вступление, §9/§11) — оба являются полями `SetGroupProperty`, но управляют разными функциями.
- **Report-to-admin в `w:g2`** ([WA_REPORTING.md](WA_REPORTING.md) §9) и **резервный путь membership-approval-requests в `w:g2`** (§11.2) используют общее пространство имён, но это не связанные между собой дочерние узлы (`reports`/`allow_admin_reports` против `membership_approval_requests`).
- **`JoinMembershipForm`**: операция, точка вызова и имена переменных `found` (2.27.2.2); её роль как операции отправки по-прежнему `inferred`, шифрование payload и ответ `unknown`.
- **Повышение/понижение** — MEX-операции не выявлено; считать нерешённым, а не "идёт только через устаревший `w:g2`" (предположение, а не доказательство). У **удаления участника** есть `RemoveGroupParticipants` начиная с каталога 2.27.2.2 (§7).

---

## 15. Поток одобрения вступления в сообщество (по текущим доказательствам)

```
[Member]                         [Client]                              [Server / whatsapp-android-mex]
   │ taps "Request to join"         │                                        │
   ├────────────────────────────────▶ CommunityJoinApprovalNuxBottomSheet    │
   │                                 │  (local explainer, group_jid+name)    │
   │ taps primary button             │                                        │
   ├────────────────────────────────▶ LX/3Ge;->C3f pswitch_28                │
   │                                 │  -> LX/122;->A01(ctx, GroupJid, int)  │
   │                                 │     Intent into group/community flow  │
   │                                 │  (submit side, role inferred)         │
   │                                 ├───────────────────────────────────────▶ JoinMembershipForm (call site X/Rgw, 2.27.2.2)
   │                                 │                                        │
[Admin]                           [Client]                                 │
   │ opens pending-requests screen   │                                        │
   ├────────────────────────────────▶ GroupFetchAllMembershipApprovalRequestsJob
   │                                 │  flag on  ─▶ QueryMembershipApprovalRequests (MEX)
   │                                 │  flag off ─▶ <iq xmlns="w:g2"><membership_approval_requests/></iq>
   │                                 │  form path (2.27.2.2) ─▶ QueryMembershipFormRequests (MEX)
   │                                 │                                        │
   │ approves / denies               │                                        │
   ├────────────────────────────────▶ GroupMembershipRequestUpdate (MEX) ────▶ server
```

---

## 16. Открытые вопросы / подводные камни

- `JoinMembershipForm`: имена переменных восстановлены (2.27.2.2, `X/Rgw`, §11.2); форма ответа, шифрование payload/схема ключей и когда он отправляется (при каждом вступлении или только с формой) остаются `unknown`.
- `GroupMembershipRequestUpdate`: переменные восстановлены в 2.27.2.2 (`X/Cdo`, §4.3); форма ответа `unknown`.
- `GroupRevokeAddRequests` (новое в каталоге 2.27.2.2): вызывающий в smali не найден.
- `QueryMembershipForm`, `QueryGroupRootKey`, `GroupIntegritySignalsQuery`, `GetPreRegGroupSetupQuery`, `SendPreRegGroupInvitesMutation`: вызывающие найдены, переменные и ответы не восстановлены (§4.1a).
- Повышение/понижение: MEX-операция не выявлена; "только устаревший путь" vs. "отсутствует в каталоге" не разрешено (удаление участника: `RemoveGroupParticipants`, 2.27.2.2).
- `CreateCommunity`: такой MEX-операции не существует, по-прежнему верно для каталога 2.27.2.2 (260 операций, нет имени `*Community*Create*`); путь создания сообщества не разрешён (рабочая гипотеза — клиентский мастер, сцепляющий `CreateGroup` + вызовы связывания, не подтверждена). Обработчик `CreateGroup` несёт строки, связанные с `parent` (`create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`) (2.27.2.2, `found`), что согласуется с созданием родительской группы с её настройками одним вызовом, но этого не доказывает (`inferred`).
- 2.27.2.2: этот отчёт проверен выборочно, а не перепроверен полностью; не перетрассированы §3 (форма устаревшего IQ `GetGroupInfo`) и id точек вызова `X/` в §4.3 и §11.3 (id 2.26.41.6 / 2.26.45.10, ротировались).
- Все утверждения в §11, кроме существования таблиц БД, — это статический анализ; ничто здесь не проверено трафиком (согласно контракту доказательств — для этого отчёта не выполнялось живое взаимодействие с сервером).
