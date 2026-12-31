<!-- src-sha1: aa82bc24ddce8e6fe9a80da3067e603e13526cc3 -->
# WhatsApp Gruplar & Topluluklar — Full RE Report
**Sürüm:** 2.26.41.6 (üyelik onayı/katılma onayı wire yüzeyi ek olarak 2.26.45.10 üzerinde doğrulandı; 2.27.2.2 spot-check'i satır içinde belirtildi, rapor tamamen yeniden doğrulanmadı) | **Tarih:** 2026-11-15
**Kapsam:** Grup ve topluluk yapısal modeli (ana grup, bağlı alt gruplar, varsayılan alt grup, genel sohbet), JID adresleme, eski `w:g2`/`w:gp2` wire yüzeyi, `whatsapp-android-mex` grup/topluluk GraphQL operasyon kataloğu, oluşturma/davet/yönetici-işlemi akışları, davet linkleri ve topluluk katılım onayı (`QueryMembershipApprovalRequests`, `GroupMembershipRequestUpdate`, eski `w:g2` fallback'i ve inferred `JoinMembershipForm` submit operasyonu).

---

## 1. Nedir

Bir WhatsApp **topluluğu** ayrı, adreslenebilir bir varlık değildir. Bir dizi **bağlı alt grup** için **ana grup** rolünü üstlenen bir **gruptur** — aynı JID alanı, aynı `<group>` node parser'ı, aynı `wa_group_admin_settings` tablosu. Bu rapor, başka yerlerde dağınık halde bulunan grup/topluluk modelini bir araya getirir: [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2 (sınıflandırma, adresleme), [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) (DB tabloları), [WA_REPORTING.md](WA_REPORTING.md) (`w:g2` yöneticiye-bildirme yüzeyi) ve [WA_POLLS.md](WA_POLLS.md) (varsayılan-alt-grup anket varyantı), ayrıca grup/topluluk MEX operasyon kataloğunu ve 2.26.45.10 topluluk katılım-onayı bulgusunu ekler.

### 1.1 Varlıklar

| Varlık | Adresleme | İlişki | Kademe |
|--------|-----------|----------|------|
| Grup | kendi `@g.us` JID'i | — | found |
| Topluluk | bir grupla **aynı** `@g.us` JID alanı; sınıflandırılmış, ayrı tiplendirilmemiş | ana rol üstlenen bir gruptur | found |
| Ana grup | `<group>` node tipi **1** (`parent` alt öğesi mevcut) | bir topluluğun tepesi | found |
| Bağlı alt grup | `<group>` node tipi **2** (`linked_parent jid` alt öğesi) | `linked_parent jid` ana grubun JID'ine işaret eder | found |
| Varsayılan alt grup | `<group>` node tipi **3** (`default_sub_group` alt öğesi) | topluluğun otomatik oluşturulan alt grubu; yerel olarak `group_type` **3**, ayrıca `pollCreationMessageV2` için tetikleyici (WA_POLLS §1) | found |
| Genel sohbet | `<group>` node tipi **6** (`general_chat` alt öğesi) | topluluk-çapında duyuru-tarzı sohbet | found |
| Normal grup | `<group>` node tipi **0** | topluluk ilişkisi yok | found |

Sınıflandırma ve ana-JID çıkarımı: `C23201A1a.A01` (yukarıdaki tip 0/1/2/3/6), `C23201A1a.A03` (ana JID'i `linked_parent jid`'den okur) — her ikisi de [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.3'te `found`, burada yeniden türetilmeden tekrar referans verilmiştir (id'ler 2.26.41.6'dakilerdir). Bir alt grup için `membership_approval_mode`, varsayılan olarak ana gruptan gelir: `parent/default_membership_approval_mode="request_required"`.

(2.27.2.2, `found`, smali üzerinde rg) Sınıflandırıcı artık `<group>` node parser'ı `X/JRR` içindeki `X/JRR.A02`'dir (id döndü; string literal'lerinden yeniden çözüldü). Kontrol sırası: `parent` alt öğesi -> **1**; yoksa `default_sub_group` alt öğesi -> **3**; yoksa `general_chat` alt öğesi -> **6**; yoksa `linked_parent` alt öğesi -> **2**; yoksa **0**. Yani hem `parent` hem `default_sub_group` içeren bir node 1 olarak sınıflandırılır. `parent/default_membership_approval_mode` = `request_required` varsayılanı hâlâ aynı sınıfta okunur. Yukarıdaki tip tablosu değişmemiştir.

---

## 2. Adresleme ve katılımcı modeli

[WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1–2.2'den kısaltılmıştır (tam detay orada; grup-geçmişine özel alanlar burada atlanmıştır):

- `<group>` node'u, eski yol `C23201A1a.A0C` (grup bildirimleriyle paylaşılır); bir MEX/SMAX ikizi mevcut (`AbstractC23204A1d`, `AN6`, `C23690AKd`). (2.27.2.2: parser sınıfı `X/JRR`'dir; `creator_pn`, `s_o_pn`, `lid`, `phone_number`, `display_name`, `username`, `join_time`, `group_history_sent` literal'lerinin hepsi hâlâ orada mevcut, `found`. Yukarıdaki sınıf id'leri 2.26.41.6'dakilerdir ve yeniden eşlenmemiştir.)
- Temel attribute'lar: `id`, `creation`, `subject`, `s_t`/`s_o`/`s_o_pn`, `creator`/`creator_pn` (`_pn` ikizleri, bir LID'in yanında telefon JID'ini taşır).
- `addressing_mode` (`lid` / `pn`) — `wa_group_admin_settings.addressing_mode`'da saklanır; `pn` dışındaki her şey `lid` olarak okunur.
- `<participant jid lid phone_number type display_name username join_time group_history_sent>` (`C23201A1a.A05`, `C23205A1e.A0J`). `type`, yönetici statüsünün arkasındaki grup-başına rol attribute'udur; `addressing_mode`'a bağlı olarak `jid`/`lid`/`phone_number` iki adres biçimini taşır.

İstemcinin hiçbir yerinde ayrı bir `community_jid` veya `newsletter_jid` tarzı bir key yoktur — aşağıdaki §11.3'te güncel kod kanıtıyla doğrulanmıştır, §1'deki "topluluk bir gruptur" modeliyle tutarlıdır.

---

## 3. Eski wire protokolü (`w:g2` / `w:gp2`)

MEX öncesi grup operasyonları halen `w:g2` namespace'i altında binary XMPP IQ'ları olarak çalışır; `w:gp2`, `notification` push-stanza varyantlarından biri olarak listelenir (`Protocols/xml-stanzas`, `Protocols/xmpp-namespaces-android` namespace envanterleri, `found`). Somut, yapısal olarak geri kazanılmış örnek (`found`, `WASmaxGroupsGetGroupInfoRPC`):

```
iq[id=<stanzaId>, to=<groupJid>, type="get", xmlns="w:g2"]
  query[request=<string>, phash=<string?>]
    add_request[admin=<userJid>, code=<string>, expiration=<int>]   (optional, min=0 max=1)
```

(2.27.2.2: `code` ve `expiration` literal'li `add_request` alt öğesi hâlâ `X/QzB` içinde parse edilir; yukarıdaki/aşağıdaki RPC sınıf id'leri 2.26.41.6 id'leridir ve IQ şekli yeniden izlenmemiştir.) Yanıt varyantları: `ClientError` / `ServerError` / `Success` (tam grup metadata'sı: katılımcılar, konu, oluşturulma, açıklama, geçicilik ayarları). Aynı namespace, bu repo içinde başka yerlerde belgelenmiş ve burada tekrar edilmeyen ilgisiz grup operasyonları da taşır:

- Yöneticiye-bildirme (`<iq to=groupJid type=set xmlns=w:g2><reports><report message_id=.../></reports></iq>`) ve yönetici-bildirim toggle'ı (`allow_admin_reports`/`not_allow_admin_reports`) — [WA_REPORTING.md](WA_REPORTING.md) §9.
- Üyelik-onay-istekleri eski fallback'i — aşağıda §11.2.

---

## 4. MEX GraphQL yüzeyi

`whatsapp-android-mex` persisted-query kataloğu, gönderilen `whatsapp-android-mex_client_persist_ids.json` asset'inde `found`. `doc_id` değerleri her APK build'inde döner (2.26.41.6 ile 2.26.45.10 arasında 95 rotasyon kaydedildi, research archive'deki `Querys/graphql-diff-2.26.41.6-to-2.26.45.10.md`) — aşağıdaki `doc_id (2.26.41.6)` kolonları orijinal anlık görüntüdür; `doc_id (2.27.2.2)` kolonları 2.27.2.2 `whatsapp-android-mex_client_persist_ids.json` dosyasından okunmuştur (`found`, hiçbiri `tested` değil). 2.26.49.6 ile 2.27.2.2 arasında yalnızca `CreateGroup` döndü (`Querys/graphql-diff-2.26.49.6-to-2.27.2.2.md`); aşağıdaki, 2.26.41.6 kataloğunda bulunan 21 grup operasyonundan 13'ünün `doc_id`'si o zamandan beri değişti, 8'i değişmedi (`=` ile işaretli). Android kataloğu 2.27.2.2'de 260 operasyondur (2.26.49.6'da 252).

### 4.1 Grup operasyonları (21)

| Operasyon | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Tip |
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
| `JoinMembershipForm` | yok (2.26.45.10 kataloğunda yeni) | `28997137096573014` | unknown |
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

Tabloda 22 satır vardır: başlıktaki "21", 2.26.41.6 kataloğunda bulunan operasyonları sayar; `JoinMembershipForm` 22.'dir (o katalogda yoktur).

#### 4.1a 2.26.41.6 tablosunda olmayan grup operasyonları (2.27.2.2)

Research archive'in `group` kovası 2.27.2.2'de 32 operasyon tutar (`Querys/mex/group.md`): yukarıdaki 22 ile aşağıdaki 10; hepsi 2.27.2.2 kataloğunda `found` ve 2.26.41.6 kataloğunda yok. Bunlardan dördü (`GroupJoin`, `GroupRevokeAddRequests`, `GroupUpdateParticipantProperty`, `RemoveGroupParticipants`) 2.26.49.6'ya göre 2.27.2.2'de yenidir; diğer altısı 2.26.49.6'da veya daha önce katalogda zaten vardı (ilk görülme sürümü burada yeniden türetilmedi). Aşağıdaki çağrıcılar 2.27.2.2 smali üzerinde rg ile bulundu (sınıf id'leri döner, bu yüzden okunabilir `com/whatsapp/...` isimleri kararlı tutamaçtır); işlev kolonu, aksi belirtilmedikçe isimlerden ve değişkenlerden `inferred`'dir.

| Operasyon | doc_id (2.27.2.2) | Çağrıcı / değişkenler (`found`) | İşlev |
|---|---|---|---|
| `GroupJoin` | `29530803659920714` | `com/whatsapp/community/mex/MexJoinSubgroupApi.joinSubgroup`; `mode` = `JOIN_LINKED_SUBGROUP`, `parent_group_jid`, `subgroup_jid`, `group_join_metadata` içinde `join_linked_subgroup_metadata`; sonuç tipleri `XWA2ParticipantSuccess` / `XWA2ParticipantError` | bir topluluğun bağlı alt grubuna katılma (`inferred`) |
| `GroupRevokeAddRequests` | `29070987819270580` | çağrıcı bulunamadı: isim string'i smali'de geçmiyor | `unknown` (isim, ekleme isteklerinin iptalini düşündürüyor) |
| `GroupUpdateParticipantProperty` | `40529848596662073` | `com/whatsapp/group/acknowledge/MexAcknowledgeGroupApi.acknowledgeGroup`; değişkenler `group_id`, `acknowledge`. `AcknowledgeGroupHelper` hâlâ eski `w:g2` ack yolunu tutar (pref `group_ack_unsent_gjids`); research archive'e göre varsayılan-kapalı bir AB prop (id 45522) MEX yolunu seçer (`inferred`) | katılımcı-başına bir özellik ayarlama; bulunan tek çağrıcı bir grubu acknowledge eder |
| `RemoveGroupParticipants` | `31077259161862970` | `X/0bn` (grup yöneticisi) ve `com/whatsapp/community/product/CommunityMembersViewModel`; değişkenler `group_id`, `participants_v2`, `input` | bir gruptan veya topluluktan üye kaldırma (`inferred`) |
| `QueryMembershipForm` | `28900677919617443` | `X/P8J` (sınıf id'si döner) | bir grubun üyelik formunu okuma (`inferred`, değişkenler geri kazanılmadı) |
| `QueryMembershipFormRequests` | `29191635107172217` | `X/R04`, log etiketi `MembershipFormAdminApi` | üyelik-formu isteklerinin yönetici tarafı listesi (`inferred`) |
| `QueryGroupRootKey` | `28957279197275836` | `X/Qzf` | grup root-key çekme (isimden `inferred`; bkz. `group_root_key_mapping`, §12) |
| `GroupIntegritySignalsQuery` | `29546466778291252` | `com/whatsapp/integrityfeatures/GroupIntegrityFeaturesFetcher` | grup bütünlük-sinyali çekme (`inferred`) |
| `GetPreRegGroupSetupQuery` | `30376131075307164` | `X/CdW` | ön-kayıt grup kurulumu (`inferred`) |
| `SendPreRegGroupInvitesMutation` | `29245962545093486` | `X/Ccy` | ön-kayıt grup davetleri (`inferred`; `com/whatsapp/invite/delivery/` içinde `PreRegGroupInviteMessageSender` mevcut) |

### 4.2 Topluluk operasyonları (4; 2.27.2.2'de 5)

| Operasyon | doc_id (2.26.41.6) | doc_id (2.27.2.2) | Tip |
|---|---|---|---|
| `QueryCommunityParticipantCount` | `31981537024824321` | `24831282379859022` | Query |
| `QueryCommunityParticipants` | yok (2.27.2.2'de yeni) | `30855910830677640` | Query |
| `QuerySubgroupParticipantCount` | `24784259781196779` | `24822575720735250` | Query |
| `QuerySubgroups` | `25554052094203120` | `25830962826503979` | Query |
| `UpdateCommunityOwner` | `24781435194845316` | `=` | Mutation |

`QueryCommunityParticipants` (2.27.2.2'de yeni, `found`): çağrıcı `com/whatsapp/community/mex/MexGetLinkedGroupsParticipantsApi.getParticipantJids`, değişken `group_id`, topluluğun bağlı gruplarının katılımcı JID'lerini döndürür (işlev sınıf ve log string'lerinden `inferred`). `GroupJoin` (§4.1a), topluluk alt grubuna katılma operasyonudur.

Bu katalogda `CreateCommunity` adlı bir operasyon yoktur — topluluk oluşturmanın, `CreateGroup` + linking çağrılarını zincirleyen bir istemci-yerel sihirbaz mı, yoksa bir grubun ana grup rolüne sunucu tarafı örtük bir yükseltilmesi mi olduğu `unknown`'dır; bu geçişte çözülmemiştir.

### 4.3 APK çağrı noktalarından geri kazanılan değişkenler (`found`)

| Operasyon | Değişkenler | Çağrı noktası |
|---|---|---|
| `CreateGroup` | `participants`, `subject`, `expiration_time_in_sec`, `trigger`, `member_add_mode`, `member_link_mode`, `member_share_group_history_mode`, `username`, `user_lid` | `X/C36500G6k.java` |
| `CreateGroup` (2.27.2.2) | `CreateGroupApiHandler` (`X/RIu`, `found`) içindeki, 2.26.41.6 listesinin ötesindeki string'ler: `properties`, `encryption_keys`, `membership_form_key`, `group_encryption_key` (32 bayt olduğu kontrol edilir), `questions`, `key_id`, `public_key_payload` (1 ila 2048 bayt olduğu kontrol edilir) içeren `membership_form`, ayrıca `create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`, `description_id`, `bot_jid`, `tctoken`, `privacy_token`. Aynı sınıf eski `w:g2` `create` IQ'sunu da kurar ve literal'ler transport'a göre ayrılmamıştır, bu yüzden hangi string'lerin MEX değişkeni olduğu `unknown`'dır. Oluşturan, oluşturma anında şifreli üyelik-formu key'leri ekleyebilir (isimlerden `inferred`). | `X/RIu` (2.27.2.2) |
| `AddParticipantsToGroupV2` | `mode`, `user_lid`, `username`, `group_id`, `participants`, `add_participants_metadata`, `input` | `X/C08600aH.java` |
| `AddParticipantsToGroupsV3` | `mode`, `group_ids`, `participants`, `tctoken`, `privacy_token`, `add_participants_metadata` | `X/RunnableC24380AnV.java` |
| `QueryGroupInfo` | `group_jid`, `query_context`, `input` | `X/C08630aK.java` |
| `QueryGroupInfoByCode` | `invite_code`, `query_context`, `get`, `input` | `X/C08600aH.java` |
| `QueryLinkedGroupInfo` | `group_jid`, `sub_group_jid_hint`, `query_context`, `input` | `X/JOF.java` |
| `QueryBatchGetGroups` | `group_jid`, `query_context`, `groups`, `request_context` | `X/FGG.java` |
| `QueryParticipatingGroups` | `input` | `X/C16710ou.java` |
| `GroupMembershipRequestUpdate` (2.27.2.2) | `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` (`found`; önceden "çağrı noktası izlenmemiş") | `X/Cdo` (2.27.2.2) |
| `JoinMembershipForm` (2.27.2.2) | `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token`, `reporting_token_version`; aynı builder'daki katılma-metadata modları `USE_INVITE_LINK` (`invite_code`), `ACCEPT_ADD_REQUEST` (`add_request_code`, `admin`, `expiration`, `group_jid`), `JOIN_LINKED_SUBGROUP` ve `RETRY_MEMBERSHIP_REQUEST` (`group_jid`)'dir. Bkz. §11.2. | `X/Rgw` (2.27.2.2) |
| `SetGroupProperty` | §9'a bakın | `X/A18.java`, `X/A19.java` |
| `SetGroupResetInviteLink` | `group_id`, `query_context`, `group_input`, `group_jid`, `max_use`, `seconds_for_expiry` | `X/C54392a5.java` (2.27.2.2'de değişti: `X/BH9` builder'ı yalnızca `group_jid` ayarlar; `max_use` ve `seconds_for_expiry` string'leri 2.27.2.2 smali'sinin hiçbir yerinde geçmez, dolayısıyla 2.26.41.6 değişken listesi bu build için doğrulanmamıştır) |
| `AllowNonAdminGroupCreation` | `allow_non_admin_sub_group_creation` (bool) | `com/whatsapp/community/mex/AllowNonAdminSubGroupCreationGraphQlHandler.java` |
| `QuerySuggestedGroups` | `group_input` | `com/whatsapp/community/mex/GetSuggestedGroupsGraphQlHandler.java` |
| `QuerySubgroups` | `group_input` | `com/whatsapp/community/mex/GetSubgroupsGraphQlHandler.java` |
| `UpdateCommunityOwner` | `new_role`, `group_id`, `role_updates`, `user_jid` | `com/whatsapp/community/mex/TransferCommunityOwnershipGraphQlHandler.java` |
| `GroupsStoreAndSendInvitesSMSMutation` | `server_sent_sms`, `participants`, `entry_point`, `is_bundle_invite`, `participant`, `group_jid` | `com/whatsapp/invite/api/ServerSentGroupInviteMutationHelper.java`, `com/whatsapp/invite/ui/SMSPreviewGroupInviteBottomSheetFragment.java` |
| `GroupsStoreInvitesSMSMutation` | `partcipants` (sic), `group_jid` | `X/C67052zD.java` |
| `AddParticipantsToInteropGroup` | `gid`, `participants`, `jid`, `input` | `X/C3ZT.java` |
| `QueryInteropGroupInfo` | `gid`, `group_input` | `X/C3ZT.java` |

Kalanlar (`GetPreRegGroupAddRequestsQuery`, `GroupsCreateInteropGroup`, `LeaveInteropGroup`, `QueryCommunityParticipantCount`, `QuerySubgroupParticipantCount`) için statik bir çağrı noktası geri kazanılmamıştır: `unknown`, büyük olasılıkla `{}` gönderiyorlar.

(2.27.2.2 yeniden kontrolü, `found`: okunabilir isimli `AllowNonAdminSubGroupCreationGraphQlHandler`, `GetSuggestedGroupsGraphQlHandler`, `GetSubgroupsGraphQlHandler`, `TransferCommunityOwnershipGraphQlHandler` handler'ları `com/whatsapp/community/mex/` altında hâlâ yukarıdaki değişken isimleriyle (`new_role`, `role_updates`, `allow_non_admin_sub_group_creation`) mevcut. Tablodaki `X/...` çağrı-noktası id'leri 2.26.41.6 id'leridir ve döndü; `membership_approval_mode_enabled`, `limit_sharing_trigger`, `limit_sharing_enabled`, `previous_id`, `member_share_group_history_mode`, `sub_group_jid_hint`, `add_participants_metadata`, `server_sent_sms`, `is_bundle_invite` ve `partcipants` (sic) string'lerinin hepsi 2.27.2.2 smali'sinde hâlâ mevcut, dolayısıyla bu değişken isimleri geçerlidir.)

---

## 5. Grup oluşturma

`CreateGroup` (§4.3), oluşturma anında `member_add_mode`, `member_link_mode`, `member_share_group_history_mode`'u ayarlar — bunlar `SetGroupProperty`'nin daha sonra düzenlediği aynı üç yönetici özelliğidir (§9). `trigger`, string tipinde bir giriş-noktası etiketidir (`found`, tam değer kümesi bu geçişte sayılmamıştır).

(2.27.2.2, `found`) `CreateGroup` `doc_id`'si `29552849597631736` (2.26.49.6) -> `29845454451756663` olarak döndü. Handler (`CreateGroupApiHandler`, `X/RIu`), hem `<parent/>` hem `<participant/>` alt öğesi olan bir isteği reddeder (string `cannot have both <parent/> and <participant/> tags`), dolayısıyla bir topluluk (ana grup) katılımcısız oluşturulur; ayrıca §4.3'te listelenen üyelik-formu ve grup-şifreleme-key string'lerini taşır. Parent/participant kuralının bu okuması yalnızca hata string'inden gelir (`inferred`).

---

## 6. Davet linkleri ve davetler

| Öğe | Detay | Kademe |
|------|--------|------|
| Davet linki sıfırlama/oluşturma | `SetGroupResetInviteLink`: `group_id`, `group_jid`, `max_use`, `seconds_for_expiry` (2.27.2.2: builder `X/BH9` yalnızca `group_jid` ayarlar; diğer üç isim 2.27.2.2 smali'sinde yok, bkz. §4.3) | found (2.26.41.6); 2.27.2.2'de kısmen doğrulanmamış |
| Davet kodunu çözme | `QueryGroupInfoByCode`: `invite_code` -> grup bilgisi | found |
| SMS daveti (bundle) | `GroupsStoreAndSendInvitesSMSMutation`: `participants`, `entry_point`, `is_bundle_invite`, `server_sent_sms` | found |
| SMS daveti (sadece kayıt) | `GroupsStoreInvitesSMSMutation`: `group_jid`, participants | found |
| İzin ver/engelle listesi | DB `wa_group_add_allow_list`, `wa_group_add_black_list` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |
| WhatsApp dışı davetler | DB `group_non_wa_invites` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) | found |

### 6.1 `groupInviteMessage` wire formu

`Message.groupInviteMessage`, alan **28**, nested tip `Message.GroupInviteMessage` (WAProto.proto'da found):

| Alan | # | Tip |
|-------|---|------|
| `groupJid` | 1 | string |
| `inviteCode` | 2 | string |
| `inviteExpiration` | 3 | int64 |
| `groupName` | 4 | string |
| `jpegThumbnail` | 5 | bytes |
| `caption` | 6 | string |
| `contextInfo` | 7 | ContextInfo |
| `groupType` | 8 | enum `GroupType` |

`GroupType`: `DEFAULT` = 0, `PARENT` = 1 — davet mesajının kendisi, düz bir grup davetini bir topluluk (ana-grup) davetinden ayırt eder, §1'deki "topluluk sınıflandırılmış bir gruptur" modeliyle tutarlıdır. Aynı proto dosyasında, bununla ilgisiz ikinci bir üst-seviye `GroupInviteMessage` tipi mevcuttur; bu tablo sadece alan 28'in kullandığı nested `Message.GroupInviteMessage`'ı kapsar.

(2.27.2.2, `found`) Çıkarılan 2.27.2.2 proto'sunda hâlâ `groupInviteMessage = 28` ve tablodakiyle aynı numara ve tiplere sahip `GroupInviteMessage` alanları 1-8 vardır. Extractor `GroupType`'ı yalnızca tek bir ayarlanmamış stub olarak üretir, dolayısıyla `DEFAULT` = 0 / `PARENT` = 1 değerleri bu build'den yeniden doğrulanmamıştır (yukarıdaki WAProto kaynağından korunmuştur). 2.26.49.6 -> 2.27.2.2 proto diff'inde grup-daveti veya grup/topluluk deltası yoktur.

---

## 7. Katılımcılar: ekleme, önerme, sayma

| Operasyon | Amaç (isim + değişkenlerden inferred) |
|---|---|
| `AddParticipantsToGroupV2` / `V3` | bir veya daha fazla gruba bir veya daha fazla kullanıcı ekleme |
| `QueryParticipatingGroups` | çağıranın içinde olduğu grupları listeleme |
| `QueryBatchGetGroups` | bir grup JID kümesi için toplu metadata çekme |
| `QuerySuggestedGroups` | topluluk/grup önerileri yüzeyi; DB `member_suggested_groups_v2` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)) |
| `QuerySubgroups` / `QuerySubgroupParticipantCount` / `QueryCommunityParticipantCount` | bağlı alt gruplar üzerinden topluluk seviyesi sayımlar |

`<participant type=...>` attribute'u (§2) grup-başına yönetici/rol flag'ini taşır ve `group_participant_user.rank` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §3.6) bunu yerel olarak kalıcı hale getirir — yani yönetici rank'ı bir kavram olarak var, ama bu katalogda açık bir promote/demote veya katılımcı-kaldırma MEX operasyonu 2.26.41.6 kataloğunda bulunmamıştır (yukarıdaki 21/4 grup/topluluk operasyonu 2.26.41.6 için eksiksizdir). **Unknown**: bu yolun halen salt eski bir `w:g2` katılımcı-listesi IQ'su olarak mı çalıştığı (`AddParticipantsToGroupV2`'nin kendi isminin bir V1 öncülü ima etmesiyle tutarlı), yoksa `group`/`community` isim-alt-dizgi gruplamalarının dışında bir operasyon adı altında mı olduğu; bu geçişte çözülmemiştir.

(2.27.2.2'de değişti) Katalogda artık bir katılımcı-kaldırma operasyonu var: `RemoveGroupParticipants` (`31077259161862970`; değişkenler `group_id`, `participants_v2`, `input`; çağrıcılar `X/0bn` ve `CommunityMembersViewModel`, `found`), ayrıca `GroupUpdateParticipantProperty` (`40529848596662073`) ve `QueryCommunityParticipants` (`30855910830677640`), bkz. §4.1a/§4.2. Promote/demote hâlâ çözülmemiştir: bulunan tek `GroupUpdateParticipantProperty` çağrıcısı group-acknowledge yoludur, dolayısıyla rol değişikliklerinin bunu kullanıp kullanmadığı `unknown`'dır. `X/0bn` ayrıca hâlâ eski `w:g2` katılımcı IQ literal'lerini (`add`, `remove`, `revoke`, `admin`, `found`) tutar, yani MEX operasyonları eski yolun yanında durur (`inferred` transport geçişi; acknowledge yolu için research archive MEX dalını bir AB prop arkasında varsayılan-kapalı olarak kaydeder).

---

## 8. Interop grupları (kısaca)

`AddParticipantsToInteropGroup`, `GroupsCreateInteropGroup`, `QueryInteropGroupInfo`, `LeaveInteropGroup` — üçüncü-taraf-köprülenmiş ("interop") gruplar için paralel, küçük bir operasyon kümesi. Burada sadece listelenmekle sınırlı kapsam dışı; bunların bağlandığı interop onay/köprü modeli için [WA_INTEROP.md](WA_INTEROP.md)'a bakın.

---

## 9. Yönetici ayarları — `SetGroupProperty`

**Değişkenler** (`found`, `X/A18.java`, `X/A19.java`; 2.27.2.2: operasyon builder'ı `X/CCk`'dır ve aşağıdaki tablodaki her değişken adı 2.27.2.2 smali'sinde hâlâ bir string olarak mevcuttur, ör. `X/Av4` içinde `membership_approval_mode_enabled`, `com/whatsapp/limitsharing/LimitSharingSettingActivity` içinde `limit_sharing_*`; `doc_id` değişmemiştir, `24688994337458819`):

| Alan | Tip | Anlam | Kademe |
|-------|------|---------|------|
| `group_id` | str | hedef grup | found |
| `subject` | str | grup adı | found |
| `description` | str | grup açıklaması | found |
| `previous_id` | str | optimistic-concurrency / önceki-değer işareti (inferred) | inferred |
| `member_add_mode` | str | üye ekleme yetkisi (`all_member_add` / diğer, eski `<member_add_mode>` alt öğesini yansıtır, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.1) | found |
| `member_link_mode` | str | davet-linki izin modu (isimden inferred) | inferred |
| `member_share_group_history_mode` | str | `ADMIN_SHARE` / `ALL_MEMBER_SHARE`, tam enum ve sistem-mesajı eşlemesi [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4'te — burada tekrarlanmamıştır | found |
| `membership_approval_mode_enabled` | bool | bu grup için katılma-isteği gating'ini açar/kapatır — bkz §11 | found |
| `limit_sharing`, `limit_sharing_enabled`, `limit_sharing_trigger` | str/bool/str | bu grup için iletme-sınırı toggle'ı (inferred: "limit sharing" iletme kısıtlaması) | inferred |
| `input` | str | wrapper/context nesnesi (şekli çözülmemiş) | unknown |

Sunucu tarafı bildirim karşılığı ve tam `wa_group_admin_settings` kolon listesi (`restrict_mode`, `announcement_group`, `no_frequently_forwarded`, `ephemeral_duration`, `require_membership_approval`, `addressing_mode`, `allow_member_labels`, …) [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4'tedir — çapraz referans verilmiş, tekrarlanmamıştır.

---

## 10. Topluluğa özgü yapı

| Öğe | Detay | Kademe |
|------|--------|------|
| Alt grup sayma | `QuerySubgroups` (`group_input`) | found |
| Alt grup/topluluk sayımları | `QuerySubgroupParticipantCount`, `QueryCommunityParticipantCount` | found (operasyonlar var), unknown (değişkenler) |
| Bağlı-grup araması | `QueryLinkedGroupInfo` (`group_jid`, `sub_group_jid_hint`) — bir alt grubu ana grubu üzerinden çözer | found |
| Bağlı-grup katılımcıları (2.27.2.2) | `MexGetLinkedGroupsParticipantsApi` üzerinden `QueryCommunityParticipants` (`group_id`) — topluluğun bağlı gruplarının katılımcı JID'leri | found (operasyon, çağrıcı, değişken); işlev inferred |
| Bağlı bir alt gruba katılma (2.27.2.2) | `MexJoinSubgroupApi` üzerinden `GroupJoin`, mod `JOIN_LINKED_SUBGROUP` (`parent_group_jid`, `subgroup_jid`) | found |
| Sahiplik devri | `UpdateCommunityOwner` (`new_role`, `group_id`, `role_updates`, `user_jid`) | found |
| Yönetici-olmayan alt grup oluşturma toggle'ı | `AllowNonAdminGroupCreation` (`allow_non_admin_sub_group_creation` bool) | found |
| Varsayılan-alt-grup anket varyantı | `pollCreationMessageV2`, sohbet bir varsayılan alt grup olduğunda (`group_type == 3`) kullanılan anket slotudur — [WA_POLLS.md](WA_POLLS.md) §1, §3.3 | found |
| DB tabloları | `subgroup_info`, `community_settings`, `group_relationship` ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4) | found |

---

## 11. Üyelik onayı ve topluluk katılım onayı

### 11.1 Gruplar: katılma-isteği gating

`membership_approval_mode_enabled` (`SetGroupProperty`, §9), bir grup için yönetici-gated katılımı açar; `wa_group_admin_settings.require_membership_approval` kalıcı hale getirilen flag'tir ([WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). Bir topluluğun **alt grubu** için varsayılan değer bunun yerine ana gruptan gelir: `parent/default_membership_approval_mode="request_required"` (§1.1, `C23201A1a`). Bekleyen-istek depolaması kimin onaylayabileceğine göre bölünmüştür: `group_membership_approval_requests` (yönetici-görünür) ve `non_admin_group_membership_approval_requests`; `group_membership_form_questions`, bir katılımcının cevaplaması gereken yönetici-tarafından-yapılandırılmış soruları tutar, `group_membership_count` ise toplam sayıları takip eder (hepsi `found`, [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md) §4). `group_membership_form_questions`, bir üyelik-formu akışının var olduğunun somut istemci-tarafı kanıtıdır — aşağıdaki `JoinMembershipForm` ile doğrudan ilişkilidir.

(2.27.2.2, `found`) Form akışına iki yerel tablo daha aittir: `group_membership_form_submissions` (yönetici tarafı: `request_status`, `membership_form_submission`, `membership_form_submission_ciphertext_hash`, `membership_form_submission_state`, `group_jid` + `requester_jid` ile anahtarlı; research archive'in `Etc/app-data-root/db-wa.md` dosyası bunu `wa-backup.db` içinde yedeklenen olarak listeler) ve `group_membership_form_requester_answers` (istekte bulunan tarafı, `X/Rgw` tarafından yazılır, log etiketleri `group_membership_form_requester_answers/save` ve `/replace`). 2.27.2.2 smali'si bir `GroupRootKeyJoinAnswersCrypto` decrypt yolu tutar (`X/REr`: log `decryptAnswers/cryptoFailed` ve `keyMissing`, `ML-KEM-1024 decapsulated shared secret unexpected size`, 12 baytlık IV ve 32 baytlık key kontrolleriyle AES-GCM). Okuma: form cevapları şifreli saklanır ve onaylayan yönetici tarafından bir grup root key ile çözülür; bu, sınıf isimleri ve string'lerden `inferred`'dir, key schedule izlenmemiştir. Yukarıdaki tüm tablo isimleri 2.27.2.2 smali'sinde mevcuttur (§12'deki her tablo rg ile kontrol edildi).

### 11.2 Wire yüzeyi: MEX ana yolu + eski fallback

`com/whatsapp/group/data/GroupFetchAllMembershipApprovalRequestsJob` (`found`, 2.26.45.10 smali; sınıf ve paket adı 2.27.2.2'de yeniden doğrulandı), bir `groupJidRawString` için "yönetici onayını bekleyen katılma isteklerini çek" işlevini uygular, çalışma zamanında `LX/00E;->A0G(LX/00E;LX/00g;)Z` ile flag id `LX/4WC;->A04`'e karşı gated edilir (`LX/00U;->A03(0x10d4)` üzerinden okunur). Bu gate id'leri 2.26.45.10'dakilerdir; 2.27.2.2'de job içinde `0x10d4` literal'i yoktur, MEX-vs-eski anahtarını `LX/07T;->A1M` ile bir config-flag nesnesi (`LX/BfK;->A08`, yalnızca id etiketi) üzerinden okur, dolayısıyla 2.26.45.10 flag id'si taşınmamıştır:

| Yol | Koşul | Mekanizma |
|------|-----------|-----------|
| MEX | flag açık | `query_context="INTERACTIVE"` ve hedef `GroupJid` ile `GraphQlCallInput`, `whatsapp-android-mex` namespace'inde operasyon **`QueryMembershipApprovalRequests`** |
| Eski binary IQ | flag kapalı (`LX/0RD` fallback) | `<iq type="get" xmlns="w:g2" to="<group_jid>" id="..."><membership_approval_requests/></iq>` |

`QueryMembershipApprovalRequests` için `doc_id`, build'ler arasında normal şekilde döner: `28845604101745223` (2.26.41.6) → `28584744077887639` (2.26.45.10); aynı `28584744077887639` 2.27.2.2 kataloğunda da vardır (2.26.45.10 -> 2.27.2.2 arasında rotasyon yok, `found`). Yönetici onay/reddetme mutation'ı, `GroupMembershipRequestUpdate`, karşılığıdır (`29469157542702726` → `28746221238391491`, aynı normal-rotasyon deseni, `28746221238391491` 2.27.2.2'de de var); çağrı noktası 2.26.45.10 için izlenmemiştir, ama katalogdaki (§4.1) istekleri onaylayan veya reddeden tek yönetici-tarafı grup-üyeliği mutation'ıdır. (2.27.2.2) Çağrı noktası `X/Cdo` içinde bulundu: değişkenler `group_id`, `approve_participants`, `reject_participants`, `group_membership_request_update_metadata` — tek bir mutation hem onay hem ret listelerini taşır.

(2.27.2.2, `found`) Job'ın MEX ve eski yolun yanında **üçüncü bir yolu** vardır: bir dal `X/R04`'ü çağırır (`MembershipFormAdminApi`, MEX operasyonu `QueryMembershipFormRequests`, §4.1a) ve AB prop id `0x73e9` (29673) aynı job içinde `LX/07T;->A1J` ile okunur. Prop'un bu dalı gate ettiği ve "formu olan gruplar için üyelik-formu isteklerini çek" anlamına geldiği `inferred`'dir (dal koşulları tamamen çözülmedi). Job ayrıca fetch-bütçesi ve zaman-aşımı log string'leri taşır (`Membership review fetch budget exhausted`, `Pending membership requests timed out`); yukarıdaki 2.26.45.10 açıklaması bunlardan bahsetmez (2.27.2.2'de yeni olup olmadıkları `unknown`, eski ağaç yok). `INTERACTIVE` query context'i ve `xmlns="w:g2"` altındaki eski `<membership_approval_requests/>` IQ'su hâlâ job içindedir.

`JoinMembershipForm` (doc_id `28997137096573014`, 2.27.2.2'de değişmedi), 2.26.45.10 kataloğuna gerçekten yenidir — 2.26.41.6'da yoktur, mevcut bir operasyonun rotasyonu değildir. İsmi, `group_membership_form_questions` tablosuyla (§11.1) birleştiğinde, bunu "yöneticinin üyelik-formu sorularını cevapla ve katılma talep et" submit-tarafı mutation'ı için en iyi adayı yapar. 2.26.45.10 için çağrı noktası izlenmemişti: **inferred**, found değil.

(2.27.2.2, `found`) Çağrı noktası artık bulundu: `X/Rgw`, `whatsapp-android-mex` üzerinde `membership_form`, `group_join_metadata`, `request_id`, `key_id`, `encrypted_payload`, `reporting_token` ve `reporting_token_version` ile `JoinMembershipForm` adlı bir `GraphQlCallInput` kurar. Aynı builder `group_join_metadata`'yı dört moddan biriyle doldurur (`USE_INVITE_LINK`, `ACCEPT_ADD_REQUEST`, `JOIN_LINKED_SUBGROUP`, `RETRY_MEMBERSHIP_REQUEST`; §4.3) ve aynı sınıf istekte bulunanın cevaplarını `group_membership_form_requester_answers` içinde saklar. Yani katılma isteği, şifreli form cevapları ve reporting token tek bir mutation'da taşınır; operasyonun her katılmada mı yoksa yalnızca bir üyelik formu varken mi gönderildiği `unknown`'dır (builder bir form payload'unun varlığına göre dallanır; diğer dal çözülmedi). "Katılırken şifreli üyelik-formu cevaplarını gönder" rolü değişken isimlerinden `inferred` kalır; yanıt şekli `unknown`; `tested` değil.

### 11.3 Özel olarak topluluk katılım onayı (2.26.45.10, found; 2.27.2.2'de yeniden kontrol edildi)

Yeni paket `com/whatsapp/community/product/joinapproval/`, bir sınıf: `CommunityJoinApprovalNuxBottomSheet` — yerel bir UI açıklama sheet'i ("bu topluluğa katılmak için yönetici onayına ihtiyacınız olacak"), kendisi bir ağ çağrısı noktası değildir.

- `"group_jid"` (topluluğun kendi JID'i, ham bir grup JID string'i olarak okunur) ve `"community_name"` bundle argümanlarıyla `LX/3IN;->C3f` tarafından oluşturulur.
- Birincil-buton handler'ı `LX/3Ge;->C3f`, `pswitch_28`: saklanan `GroupJid`'i okur, `LX/122;->A01(Context, GroupJid, Integer)Intent`'i çağırır, `LX/0KC;->A02` üzerinden başlatır, sheet'i kapatır.
- (2.27.2.2, `found`) `com/whatsapp/community/product/joinapproval/CommunityJoinApprovalNuxBottomSheet` sınıfı hâlâ o paketteki tek sınıftır ve hâlâ `"group_jid"` ve `"community_name"` bundle argümanlarıyla oluşturulur, artık `X/4zE`'den; `X/3P1` alanlarını okur. Yukarıdaki iki handler id'si 2.26.45.10 id'leridir ve yeniden çözülmemiştir.

**Önemli bulgu:** topluluk `group_jid` ile adreslenir, ayrı bir `community_jid`/`newsletter_jid` tarzı key ile değil — bu, sadece isimlendirme kuralının değil, §1/§2'deki "topluluk bir gruptur" modelinin doğrudan kod doğrulamasıdır. Katalogda hiçbir yerde `Community*ApprovalRequests` tarzı bir operasyon yoktur; bir topluluğun bekleyen katılma istekleri, düz bir grubun kullandığı tam olarak aynı `QueryMembershipApprovalRequests` / `GroupMembershipRequestUpdate` MEX çiftinde (ve aynı eski `w:g2` fallback'inde) gezinir, çünkü üyelik-onayı job'ı yalnızca bir `groupJidRawString` görür.

### 11.4 Hüküm

| İddia | Kademe |
|-------|------|
| Topluluk `group_jid` ile adreslenir, gruplarla aynı kod yolu | found |
| Bekleyen istekleri listeleme: MEX `QueryMembershipApprovalRequests` | found |
| Onay/ret: MEX `GroupMembershipRequestUpdate` | found (operasyon kataloglanmış; çağrı noktası `X/Cdo` 2.27.2.2'de bulundu, değişkenler `group_id`, `approve_participants`, `reject_participants`) |
| Eski fallback: `<iq xmlns="w:g2"><membership_approval_requests/></iq>` | found |
| MEX ile eski arasında seçim yapan feature gate | found (flag id `0x10d4`, 2.26.45.10, mevcut rollout durumu değil; 2.27.2.2'ye taşınmadı, bkz. §11.2) |
| Üçüncü yol: `QueryMembershipFormRequests` ile üyelik-formu istekleri (2.27.2.2) | found (operasyon, çağrıcı `X/R04`, job içinde okunan AB prop `0x73e9`); gate rolü inferred |
| `JoinMembershipForm`, §11.2'de listelenen değişkenlerle istemci tarafında kurulur (2.27.2.2) | found |
| Submit tarafı `JoinMembershipForm`'dur (operasyonun rolü) | inferred |
| `JoinMembershipForm` yanıt şekli, sunucu doğrulaması | unknown |
| Sunucu tarafı kabul/doğrulama mantığı | unknown (sadece statik analiz, traffic capture yok) |

---

## 12. Yerel depolama çapraz referansı

Tam kolon listeleri [WA_LOCAL_STORAGE.md](WA_LOCAL_STORAGE.md)'dadır; bu bir pointer tablosudur, kopya değildir:

| Tablo | Rol |
|-------|-------|
| `wa_group_admin_settings` | grup-başına yönetici ayarları (adresleme modu, geçmiş, onay, iletme sınırı, ...) |
| `group_participant_user`, `group_past_participant_user`, `group_participant_device` | mevcut/geçmiş katılımcılar, rank, cihaz-başına sender-key durumu |
| `group_membership_approval_requests`, `non_admin_group_membership_approval_requests` | bekleyen katılma istekleri, onaylayan görünürlüğüne göre bölünmüş |
| `group_membership_form_questions` | yönetici-tarafından-yapılandırılmış üyelik-formu soruları (§11.1, §11.2) |
| `group_membership_form_submissions`, `group_membership_form_requester_answers` (2.27.2.2) | yönetici tarafı saklanan başvurular (şifreli, durum kolonu) ve istekte bulunan tarafının kaydedilmiş cevapları, §11.1 |
| `group_membership_count` | toplam sayılar |
| `subgroup_info`, `community_settings`, `group_relationship` | topluluk/alt-grup yapısı |
| `member_suggested_groups_v2` | önerilen-gruplar yüzeyi |
| `group_suspension_appeal` | grup-seviyesi askıya alma itirazı durumu |
| `group_non_wa_invites` | WhatsApp dışı kişilere davetler |
| `group_root_key_mapping` | sender-key root eşlemesi |

---

## 13. Baileys / velowa uygulama notları

Tüm grup/topluluk MEX operasyonları, bu repodaki diğer her persisted query ile aynı `w:mex` IQ zarfını kullanır (`Protocols/mex-graphql`, `graphql-invocation-guide.md`):

```js
const res = await sock.query({
  tag: 'iq', attrs: { to: 's.whatsapp.net', type: 'get', xmlns: 'w:mex' },
  content: [{ tag: 'query', attrs: { query_id: '<doc_id>' },
    content: Buffer.from(JSON.stringify({ queryId: '<doc_id>', variables })) }],
})
```

Eski grup metadata/katılımcı çekme işlemi `w:g2` üzerinde kalır ve çoğu WA Web kütüphanesi tarafından halihazırda uygulanmıştır (`groupMetadata`, `groupQuery` tarzı çağrılar); üyelik onayı için §11.2'deki IQ'nun açıkça eklenmesi gerekir — çoğu kütüphane bunu sormaz.

| Neden başarısız olur | Düzeltme |
|---------------|-----|
| Herhangi bir grup/topluluk operasyonu için sabitlenmiş `doc_id` | `doc_id` her APK build'inde döner (doğrulandı: sadece 2.26.38.10 ile 2.26.41.6 arasında 4 grup operasyonu döndü; §4.1'deki 21 operasyonun 13'ü 2.26.41.6 ile 2.27.2.2 arasında farklıdır ve `CreateGroup` 2.26.49.6'dan 2.27.2.2'ye tekrar döndü); güncel bir katalog çıkarımından yenileyin, sabitlemeyin |
| Üyelik-onayının her zaman eski `w:g2` olduğunu varsaymak | Feature-flagged'dir; bir hesap için flag sunucu tarafında açıldığında, bekleyen istekler sadece MEX `QueryMembershipApprovalRequests` üzerinden görünür hale gelir — her iki yolu da uygulayın veya ileriye dönük sadece MEX kullanın |
| Bir topluluğun kendi JID tipine sahip olduğunu varsaymak | Sahip değildir — herhangi bir grup operasyonunda olduğu gibi ana grubun kendi `@g.us` JID'i ile adresleyin |
| Gated bir katılma isteğini programatik olarak göndermeye çalışmak | `JoinMembershipForm`'un değişken isimleri `found`'dır (2.27.2.2, §11.2) ama cevaplar bir `key_id` altında `encrypted_payload` olarak ve bir `reporting_token` ile gönderilir; key ve payload oluşturma ile yanıt izlenmemiştir, dolayısıyla henüz güvenle uygulanabilir değil |

---

## 14. Ayırt edilmesi gereken noktalar

- **Topluluk sınıflandırılmış bir gruptur, ayrı bir varlık değildir.** `community_jid` yoktur; topluluğun kendi JID'i, node tipi 1 (`parent`) olan bir grup JID'idir.
- **`member_share_group_history_mode`** (yeni katılanlarla son geçmişi kimin paylaşabileceği, [WA_GROUP_HISTORY.md](WA_GROUP_HISTORY.md) §2.4), **`membership_approval_mode_enabled`** (katılma-isteği gating, §9/§11) ile ilgisizdir — her ikisi de `SetGroupProperty` alanlarıdır ama farklı özellikleri kontrol eder.
- **`w:g2` yöneticiye-bildirme** ([WA_REPORTING.md](WA_REPORTING.md) §9) ile **`w:g2` üyelik-onay-istekleri fallback'i** (§11.2) bir namespace paylaşır ama ilgisiz alt node'lardır (`reports`/`allow_admin_reports` vs. `membership_approval_requests`).
- **`JoinMembershipForm`**: operasyon, çağrı noktası ve değişken isimleri `found`'dır (2.27.2.2); submit-tarafı operasyon olarak rolü hâlâ `inferred`'dir, payload şifrelemesi ve yanıtı `unknown`'dır.
- **Promote/demote** için tanımlanmış bir MEX operasyonu yoktur; çözülmemiş olarak ele alın, "sadece eski `w:g2` üzerinden çalışır" olarak değil (varsayım, kanıt değil). **Katılımcı-kaldırma** için 2.27.2.2 kataloğundan beri `RemoveGroupParticipants` vardır (§7).

---

## 15. Topluluk katılım-onayı akışı (şu an kanıtlandığı haliyle)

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

## 16. Açık noktalar / dikkat edilmesi gerekenler

- `JoinMembershipForm`: değişken isimleri geri kazanıldı (2.27.2.2, `X/Rgw`, §11.2); yanıt şekli, payload şifrelemesi/key schedule'ı ve ne zaman gönderildiği (her katılma mı yoksa yalnızca bir formla mı) `unknown` kalır.
- `GroupMembershipRequestUpdate`: değişkenler 2.27.2.2'de geri kazanıldı (`X/Cdo`, §4.3); yanıt şekli `unknown`.
- `GroupRevokeAddRequests` (2.27.2.2 kataloğunda yeni): smali'de çağrıcı bulunamadı.
- `QueryMembershipForm`, `QueryGroupRootKey`, `GroupIntegritySignalsQuery`, `GetPreRegGroupSetupQuery`, `SendPreRegGroupInvitesMutation`: çağrıcılar bulundu, değişkenler ve yanıtlar geri kazanılmadı (§4.1a).
- Promote/demote: tanımlanmış bir MEX operasyonu yok; sadece-eski mi yoksa katalogda eksik mi olduğu çözülmemiştir (katılımcı-kaldırma: `RemoveGroupParticipants`, 2.27.2.2).
- `CreateCommunity`: böyle bir MEX operasyonu yoktur, 2.27.2.2 kataloğunda da hâlâ geçerli (260 operasyon, `*Community*Create*` adı yok); topluluk oluşturma yolu çözülmemiştir (`CreateGroup` + linking'i zincirleyen istemci sihirbazı çalışan tahmindir, doğrulanmamıştır). `CreateGroup` handler'ı kendi handler'ında `parent` ile ilgili string'ler taşır (`create_general_chat`, `allow_non_admin_sub_group_creation`, `member_approval_mode`) (2.27.2.2, `found`); bu, bir ana grubun ayarlarıyla tek çağrıda oluşturulmasına uyar ama bunu göstermez (`inferred`).
- 2.27.2.2: bu rapor spot-check edildi, tamamen yeniden doğrulanmadı; yeniden izlenmeyen bölümler §3 (eski `GetGroupInfo` IQ şekli) ile §4.3 ve §11.3'teki `X/` çağrı-noktası id'leridir (2.26.41.6 / 2.26.45.10 id'leri, döndü).
- §11'deki DB tablo varlığı dışındaki tüm iddialar statik analizdir; burada hiçbir şey traffic-test edilmemiştir (evidence contract'a göre — bu rapor için canlı sunucu etkileşimi gerçekleştirilmemiştir).
