<!-- src-sha1: b9d7780cd7566e4458594995bbf42ad900589312 -->
# WhatsApp XMPP Namespaces (Android) — Full RE Report
**Sürüm:** 2.27.2.2 (namespace literal'leri ve builder sınıfları yeniden tarandı; eski bölümlerin node ağaçları 2.26.20.8 ile etiketlidir) | **Tarih:** 2026-12-31
**Kapsam:** Android istemcisinin binary-XMPP stanza'larına eklediği her `xmlns` / IQ namespace'i; özelliğe göre gruplanmış, yön, IQ type, attribute'lar ve evidence tier ile; prefix'li (`w:`/`urn:xmpp:`/`fb:`) ve bare-word namespace'ler; gelen bildirim type token'ları; 2.26.20.8 → 2.27.2.2 sürüm farkları; consumer ile Business farkları

---

## 1. Genel bakış

Android istemcisi binary XMPP konuşur (bkz. `WA_BINARY_NODE_ENCODING.md`, `WA_NOISE_TRANSPORT.md`). Her IQ kökünde `xmlns="<namespace>"` taşır; namespace sunucu tarafı handler'ı seçer, `type` (`get`/`set`/`result`/`error`) fiili belirler. Namespace'ler smali içinde string literal'dir (`const-string "xmlns"` ve ardından değer) ve 2.27.2.2 binary-token sözlüğünde (`X/1o7`, found: `fb:thrift_iq`, `fb:multiway`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:dirty`, `w:*` sözlük girdisi olarak yer alır, yani wire token'larıdır) bulunur.

| Metrik (2.27.2.2) | Değer | Tier |
|---|---|---|
| Prefix'li namespace literal'leri, consumer `com.whatsapp` | **29** | `found` |
| Prefix'li namespace literal'leri, Business `com.whatsapp.w4b` | **30** (`w:biz_utils` ekler) | `found` |
| Doğrudan `xmlns`'e atanan bare-word namespace'ler (consumer, yakınlık taraması, gürültü hariç) | yaklaşık 21 (bölüm 3) | `found` |
| Belgelenmiş node ağacı olan namespace'ler (2.26.20.8 kaynağı) | 13 | `found` (2.26.20.8) |
| Yalnızca literal olarak görülen, ağacı çözülmemiş namespace'ler | bkz. bölüm 7 | `unknown` |

Burada hiçbir şey canlı sunucuya karşı çalıştırılmadı: `inferred` veya `unknown` işaretlenmedikçe her satır `found`'dur (smali'den okunan literal / builder); hiçbir satır `tested` değildir.

### 1.1 İlgili raporlar (çapraz bağlantılı, tekrarlanmaz)

| Rapor | Kapsam |
|---|---|
| `WA_XML_STANZAS.md` | Web Smax corpus'u, sunucu-push tablosu, 2.26.20.8 node ağaçları (status, w:pay, w:stats, encrypt, tos, SyncD, md, call), namespace kümesinin sürüm farkı anlatısı |
| `WA_USYNC.md` | `usync` sorguları |
| `WA_GROUPS_AND_COMMUNITIES.md`, `WA_GROUP_HISTORY.md` | `w:g2`, `w:gp2` |
| `WA_INTEROP.md` | `w:interop` |
| `WA_APPSTATE_SYNC.md` | `w:sync:app:state` |
| `WA_LINKED_DEVICE_PAIRING.md` | `md`, `link_code_companion_reg` |
| `WA_PAYMENTS.md` | `w:pay`, ödemeye komşu bare namespace'ler |
| `WA_WAM_ANALYTICS.md`, `WA_BAN_SYSTEM_DEEP_EN.md` | `w:stats`, `privatestats` |
| `WA_TCTOKEN_CSTOKEN.md` | `privacy` token IQ'su, `w:profile:picture` tctoken |
| `WA_ACCOUNT_SECURITY.md` | `urn:xmpp:whatsapp:account`, passkey, 2FA, `w:auth:*` |
| `WA_CLIENT_INTEGRITY.md` | `waffle` |
| `WA_MEDIA_UPLOAD.md` | `w:m` (media_conn) |
| `WA_BROADCAST_LISTS.md` | `w:b` |
| `WA_AB_PROPS.md` | `abt` |
| `WA_GRAPHQL_MEX_IDS.md` | `w:mex` operasyonları |
| `WA_CALL_SIGNALING.md` | `<call>` stanza'sı |

Aşağıdaki obfuscate edilmiş sınıf id'leri 2.27.2.2'ye aittir ve build başına döner; başka bir sürüm için yeniden kullanmayın.

---

## 2. Yöntem ve evidence kuralları

| Öğe | Ayrıntı |
|---|---|
| Kaynak ağacı | consumer `WA-APK-BETA/2.27.2.2/apktool-base`, Business `2.27.2.2-business/apktool-base` (smali, tüm `smali*` dizinleri) |
| Prefix'li tarama | tüm dizinlerde `const-string(/jumbo) vN, "w:|urn:xmpp:|fb:..."`; genişletilmiş karakter sınıfı aynı kümeyi verir |
| Bare-word taraması | `const-string "xmlns"` ve 8 satır içinde bir `const-string` değeri; sonuç sınıf adları 20+ builder için çevredeki literal'ler okunarak doğrulandı (`found`) |
| Yön | giden = builder sınıfı bir IQ kurar ve gönderir; gelen = namespace/type bir bildirim/receipt dispatch tablosunda görünür; "ikisi de" yalnızca ikisi de varsa |
| Fiil | `get`/`set`, builder'da `type`'ın yanındaki literal'den okunur; literal yoksa `unknown` |
| Kapsam dışı | string birleştirmeyle kurulan namespace'ler ve native kodda (`libwhatsapp.so`, `libwhatsappmerged.so`) kurulan stanza'lar literal taramasında görünmez (yapısı gereği `unknown`) |
| Sezgisel gürültü | yakınlık taramaları ilgisiz sınıflara da isabet eder (`X/9r0`, `X/RS7`, `X/BHh`, `X/Jwb` düz string olarak `type`/`spam`/`qr` taşır); bu isabetler aşağıda hariç tutulmuştur |

---

## 3. Özelliğe göre katalog

Sütunlar: Namespace | Yön ve fiil | Builder'da görülen attribute'lar / child'lar (`found`) | Evidence (2.27.2.2 sınıfı) | Tier. "Kullanım" metnindeki roller, bir 2.26.20.8 ağacı anılmadıkça literal'lerden `inferred`'dir.

### 3.1 Transport, keepalive, push, yapılandırma

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:ping` | yalnızca literal (token sözlüğü ve stanza dispatch) | — | `X/1nO`, `X/1o7` | `found` (literal); builder `unknown` |
| `urn:xmpp:whatsapp:push` | giden, `set` (kayıt) ve `get` (config) | `config`, `version`, `platform` (`gcm`, `fbns`, `apple`, `apple_dev`, `apple_inhouse`, `smbi`, `smbi_dev`, `worki*`, `web`, `wns`, `sms`, `voice`), `pkey`, `num_acc`, `voip_payload_type`, `app_mute`, `adm`, `settings` | `X/E2r` (set), `X/1od` (get), `X/Jyh` | `found`; semantik `inferred` (push-token kaydı) |
| `urn:xmpp:whatsapp:dirty` | gelen (dirty-bit) / giden (clean) | `ib` > `dirty` (`type`, `t`); `clean` | `X/0zM`, `X/1o7` | `found` (literal); `<ib><dirty type="account"/>` akışı `inferred` (2.26.20.8) |
| `fb:update` | gelen (bildirim type token'ı) | — | `X/DbD`, `X/DmW` | `found` |
| `w:m` | giden, `get` | `media_conn` > `auth_token`, `auth_ttl`, `conn_ttl`, `hosts`, `hostname`, `ip4`, `ip6`, `class`, `fallback_*`, `download_buckets`, `max_buckets`, `max_autodownload_retry`, `max_manual_retry`, `is_new`, `force_ip` | `X/0c9` (RouteSelector) | `found`; bkz. `WA_MEDIA_UPLOAD.md` |
| `abt` | giden, `get` | `props`, `protocol`, `hash`, `refresh_id`, `ab_props:sys:config_hash` | `X/NZx` (AB props yenileme); `X/CdJ` (grup AB props, `hash`) | `found`; bkz. `WA_AB_PROPS.md` |
| `w:mex` | giden, `get` | `query` (`query_id`) | `X/0T2` | `found`; IQ üzerinden GraphQL, op'lar `WA_GRAPHQL_MEX_IDS.md` içinde |
| `fb:graphql` | giden, `get` | `smax_id`, `version`, `algorithm` `rsa2048`, `encryption_metadata` (`nonce`, `auth_tag`, `encrypted_key`, `encrypted_data`, `auth_metadata`), `timestamp` | `X/FhF`, `X/FhG` (+ `X/FhI`, `X/FhJ` sabitleri) | `found`; payload rolü `inferred` |
| `fb:multiway` | yalnızca literal | — | `X/1o7` (token sözlüğü) | `found` (literal); kullanım `unknown` |
| `fb:thrift_iq` | giden, `get` (3 builder, `set` bulunmadı) | `smax_id` `4` + `account_number`/`code`/`expected_source_url` (CTWA bağlamı, `X/RIv`); `smax_id` `91` (`X/Gx7`); `verify_link` (`DeepLinkActivity`) | consumer; Business'ta daha çok literal isabeti var (16'ya karşı 4) | `found`; 2.26.20.8 bug-report `set` tag'i `105` burada `unknown` |

### 3.2 Hesap, kimlik doğrulama, güvenlik

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `urn:xmpp:whatsapp:account` | giden, `get` ve `set` | 2FA: `2fa` > `code`, `email`; GDPR: `gdpr` `action="request"` `report_type`; şifreli yedek cipher key'i: `crypto`, `version`, `password`, `google`, `action` `create`/`get`; hesap yönetimi literal'leri | `X/1Nr` (set 2FA), `X/1Nt` (get 2FA), `Gsi` (GDPR rapor isteği), `BackupSendMethods`, `X/0zM`; toplam 11 sınıf | `found`; bkz. `WA_ACCOUNT_SECURITY.md` |
| `w:account_defence` | giden, `set` | `smax_id`, `approve` (`true`), `device_logout`, `code`, `id` | `X/JgO` | `found`; "hesap ele geçirmeye karşı savunma" rolü `inferred` |
| `w:auth:key` | giden, `set` | `key`, `keystore`; istemci sayaçları `remaining_auth_key_rotation_attempts`, `last_succeeded_/last_failed_auth_key_rotation_attempt` | `X/1TK` | `found`; `authkey_rotation` bildirim type'ı ile eşli (`inferred`) |
| `w:auth:backup:token` | giden, `set` | `token`, `to`=`s.whatsapp.net`; token deposu `blockstore`, `com.google`, `foa` | `X/JNS` (`BackupTokenProtocolHelper`) | `found`; rol `inferred` |
| `passkey` | giden, `get`/`set` (MEX de) | `credential`, `credential_create`, `credential_ids`, `key_attestation`, `passkey_create_challenge`; MEX `PasskeyDeleteMutation`, `PasskeyListExistResponseQuery` | `PasskeyServerApiImpl` | `found`; bkz. `WA_ACCOUNT_SECURITY.md` |
| `waffle` | giden, `get` | `smax_id`, `only_if_suspended`, `timestamp` | `X/EfG`, `X/GyX`; diğer isabetler `X/IIT`, `X/IIV` | `found`; integrity rolü `inferred`, bkz. `WA_CLIENT_INTEGRITY.md` |
| `privatestats` | giden, `get` | ACS token: `sign_credential`, `blinded_credential`, `signed_credential`, `dleq_proof`, `acs_public_key`, `config_id`, `project_name`, `version`; `JniBridge` içinde de | `X/2H3` (ACSSender/ACSToken), `JniBridge` | `found` literal'ler; kör-imza şeması `inferred`, bkz. `WA_BAN_SYSTEM_DEEP_EN.md` |
| `privacy` | giden, `set` / `get` | token işi: `generate-tc-token`, `tokens`, `token`, `trusted_contact`, `jid`; liste işi: `contact_allowlist`, `contact_blacklist`, `dhash`, `org`, `orgs_list`, `add`, `remove`, `value` | `GeneratePrivacyTokenJob`, `X/C1L` | `found`; bkz. `WA_TCTOKEN_CSTOKEN.md` |
| `blocklist` | giden, `get`/`set` | `blocking`, `blocking_status`, `dhash`, `item`, `jid`, `action` `add`/`remove` (block-list v2 dhash) | `X/1xX` (`w:comms:chat`, `w:biz` de burada) | `found`; attribute başına roller `inferred` |
| `w:comms:chat` | giden, `get`/`set` | sohbet engelleme durumu anahtarı (`getChatBlockingStatus`, `updateChatBlockingStatus`, 2.26.20.8 notu) | `X/1xX` | `found` literal; ağaç `unknown` |
| `w:comms` | giden | iki builder'da literal | `X/DQd`, `X/IIT` | `found` literal; ağaç `unknown` |
| `w:qr` | giden, `get` (kişi QR'ı) ve `set` (`revoke`) | `action`, `code`, `contact`, `qr`, `revoke` | `X/JgP` (`sendGetContactQrCode`) | `found` |

### 3.3 Şifreleme key'leri

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `encrypt` | giden, `set` (pre-key yükleme) ve `get` (cihaz için getirme); bildirim type token'larında da | `registration`, `type`, `identity`, `list`/`key` (`id`, `value`), `skey` (`id`, `value`, `signature`), `user` `jid` `reason="identity"`; PQ pre-key'ler (`fetchPqPrekey`, "bir PQ session yükseltmesi PQ prekey'leri getirmelidir") | 6 builder (`X/0c1`, `X/0zM`, `X/EF4`, `X/EJl`, `X/Euv`, ...) | `found` (ağaçlar: 2.26.20.8; PQ literal'leri 2.27.2.2) |
| `key_transparency` | giden, `get` | `X/IIT` içinde `xmlns`'in yanındaki literal | `X/IIT` | `found` literal; ağaç `unknown` |

### 3.4 Multi-device, companion eşleştirme, app state

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `md` | giden, `set` | `link_code_companion_reg` (`stage`, `link_code_pairing_nonce`, `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`), `remove-companion-device` (`jid`, `reason`, `all`), `key-index-list` güncellemesi (`ts`, adv key index) | `X/0d8`, `X/JgR`, `X/14u`, `X/17f`; toplam 9 sınıf | `found`; bkz. `WA_LINKED_DEVICE_PAIRING.md` |
| `w:sync:app:state` | giden, `set` | `sync` > `collection` (`name`, `version`, `return_snapshot`), `patch`, `data_namespace` | `X/QYk`, `X/DQd` | `found`; bkz. `WA_APPSTATE_SYNC.md` |

### 3.5 Kişiler, profil, presence

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `usync` | giden, `get` | `device`, `device-list`, `device_hash`, `contact`, `business`, `devices`, `backoff`, hata kodları `401`/`403`/`404` | `X/0on` ve 4 tane daha | `found`; bkz. `WA_USYNC.md` |
| `w:profile:picture` | giden, `get` ve `set` | get: `target`, `query`, `picture`, `preview`, `tctoken`, `common_gid`, `direct_path`; set: `encryption_metadata`, `reupload`, `fbid` | `X/ApE` (get), `X/HLt` (set), `X/0bn` | `found` |
| `disappearing_mode` | giden, `get` | yalnızca `to` | `X/Bpj` | `found`; aynı zamanda bir bildirim type token'ı |
| `location` | giden, `set` türünde subscribe | `subscribe`, `participants`, `target`, `jid`, `message_id` (canlı konum aboneliği) | `X/RRy` (`LocationSubscriptionSendMethods`) | `found`; ayrıca `location` bildirim token'ı |
| `status` | giden, `get`/`set` | `privacy` > `list` (`type` `contacts`/`whitelist`/`blacklist`), `customlist` (`id`, `listname`, `emoji`, `selected`, `deleted`), `user` `jid` | `GetStatusPrivacyJob`, `SendStatusPrivacyListJob` | `found`; ağaç 2.26.20.8, builder alanları 2.27.2.2'de yeniden okundu; timeout 32000 ms (`found`) |
| `newsletter` | giden | üç builder; `live_updates`, `message_updates`, `status_updates`, `messages`, `my_addons`, `question_responses`, `reports` (child'lar) | `X/DQd` | `found`; bkz. `WA_CHANNELS_NEWSLETTERS.md` |
| `w:b` | giden, `get`/`set` | `lists`, `list`, `delete` (broadcast listeleri), `badge`, `route` | `X/0oX`, `X/3dt`, `X/DQd` | `found`; bkz. `WA_BROADCAST_LISTS.md` |
| `w:p` | giden, `get` | yalnızca `X/DQd` içinde literal | `X/DQd` | `found` literal; rol `unknown` |

### 3.6 Gruplar, topluluklar, interop

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `w:g2` | giden, `get`/`set` | `create`, `add`, `leave`, `accept`, `invite`, `invite_code`, `participant`, `description`, `mode`, `add_request`, `include_membership_form`, `linked_groups`, `sub_group_suggestions_action`, `group_join`, `membership_approval_mode`, `member_add_mode`; 22 sınıf | `X/0bn` (`GroupXmppMethods`), `X/0cA`, `II9`, `DeactivateCommunityIQProtocolHelper` | `found`; bkz. `WA_GROUPS_AND_COMMUNITIES.md` |
| `w:gp2` | gelen (grup bildirimi / receipt sözlüğü) | katılımcı listesi: `participant`, `participant_pn`, `participant_username`, `lid`, `join_time`, `group_history_sent`, `parent_group_jid`, `participant_label` | `X/JRX`, `X/Dnp` (receipt type'ları `delivery`, `read`, `played`, `read-self`, `played-self`, `inactive`, `psa`), `X/Dac`, `X/DmW` | `found`; yön gelen = `inferred` (builder'da `xmlns` ataması yok) |
| `w:interop` | giden | interop grup bilgisi (`sendGetInteropGroupInfo`) | `X/IIT`, `X/IIU` | `found`; bkz. `WA_INTEROP.md` |

### 3.7 Business

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `w:biz` | giden, `get` | `business_profile` > `profile` (`jid`, `tag`); `verified_name` `fetch_cert`; engelleme-nedeni config'i | `X/JgQ` (profil), `X/EOm` (VName cert), `X/1xX`, `X/IIT`, `X/IIU` | `found` |
| `w:biz:catalog` | giden, `get` | `biz_jid`, `signed_user_info` | `X/LeB` | `found`; rol `inferred` |
| `w:biz:msg_feedback` | giden, `set` | `action` `set_preference`/`unset_preference`; `feedback` `interested`/`not_interested`/`no_preference`; `jid`; `user_feedback` | `X/FEv` | `found` |
| `w:biz:directory` | yalnızca literal | — | `X/1o7` (Business: 2 isabet) | `found` literal; kullanım `unknown` |
| `w:biz_utils` | yalnızca Business | — | Business `X/PCY` | `found` literal; kullanım `unknown` |

### 3.8 Ödemeler (ödeme builder'larında durdukları için `inferred` olan komşu bare namespace'ler)

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `w:pay` | giden, `get` ve `set` | `upi` `action` `upi-get-banks` / `upi-batch` (`version` `2`, `provider-type`, `popular-banks`, `account-type` `CREDIT`/`CREDIT_LINE`/`CURRENT`/`DEFAULT`, `include-banks`), `upi-log-p2m-event` (`reference_id`, `payment_config_id`, `receiver`), Brezilya action'ları `br-get-merchant-config`, `br-get-p2m-checkout-session`, `br-save-cpf`, `get-pix-info`, `complete-pix-transaction` | `IndiaUpiBankPickerActivity`, `X/IPS` (`upi-batch`), `X/IPM`, `X/IIU`, `X/Hrs`; 8 sınıf | `found`; `upi-batch` 2.25.20.83'te de var (yeni değil) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | giden | ödeme/destek builder sınıflarında `xmlns`'e atanır | `X/IIU` (`phoenix`, `ar`), `X/IIT` (`vesta`, `optoutlist`), `X/IIV` (`cover`) | `found` literal; rol `unknown` (ödeme bağlamı `inferred`) |

### 3.9 Aramalar

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `<call>` kökü (IQ namespace'i yok) | giden ve gelen | child'lar `offer`, `accept`, `reject`, `terminate`, `video`, `enc_rekey`, `lobby`, `link_join`, `link_query`, `link_create` | `OutgoingSignalingHandler`, `VoipStanzaChildNode(+$Builder)`, `ProtocolJniHelper` | `found`; yönler 2.26.20.8 tablosundan, `terminate` retry dalı 2.27.2.2'de yeniden okundu |
| yalnızca native çağrı child'ları | gelen | `accept_ack`, `flow_control`, `offer_nack`, `relay_election`, `relay_latency`, `video_state_ack` `libwhatsapp.so` içinde string'dir (`flow_control` ayrıca `libwhatsappmerged.so`, `relay_latency` `librust.so`), smali'de değil | native string'ler | `found` (yalnızca varlık); handler'lar `unknown` |

Stanza ağaçları için bkz. `WA_CALL_SIGNALING.md` ve `WA_XML_STANZAS.md` bölüm 5.

### 3.10 Telemetri, onay, ifşa

| Namespace | Yön / fiil | Attribute'lar / child'lar | Evidence | Tier |
|---|---|---|---|---|
| `w:stats` | giden, `set` | `wam` (binary payload), `to` | `JniBridge` (`com/whatsapp/wamsys`), native taraf `libwhatsapp.so` içinde barındırılır | `found`; native barındırma `inferred`, bkz. `WA_WAM_ANALYTICS.md` |
| `tos` | giden, `set` / `get` | CTWA: `smax_id` `130`, `ctwa_consumer_consent` (`version` `"1"`, `value`, `timestamp`); `trackable` (`id` `20240306`, `result`); bildirim getirme: `notice`, `disclosure_id(s)`, `stage` | `ConsumerCtwaDisclosureProtocolHelper`, `DisclosureResultSendJob`, `X/OCx`, `X/2HM`, `X/IIV` | `found`; `result` 105/160 2.27.2.2 için `unknown` |

---

## 4. Sürüme göre namespace varlığı

Yalnızca prefix'li küme; bare-word namespace'lerin her build'de var olduğu yeniden doğrulandı (`found`, yalnızca adlar).

| Namespace | 2.26.20.8 | 2.26.37.6 - 2.26.41.6 | 2.26.49.6 | 2.27.2.2 consumer | 2.27.2.2 Business |
|---|---|---|---|---|---|
| 23 kararlı (`fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account/dirty/push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:comms`, `w:comms:chat`, `w:g2`, `w:interop`, `w:mex`, `w:pay`, `w:qr`, `w:stats`, `w:sync:app:state`) | kısmen listeli | mevcut | mevcut | mevcut | mevcut |
| `w:biz:directory`, `w:biz:msg_feedback`, `w:gp2`, `w:m`, `w:p`, `w:profile:picture` | 2.26.20.8 tablosunda yok | mevcut | mevcut | mevcut | mevcut |
| `w:biz:p2b_report` | listede yok | mevcut | **literal olarak yok** | yok | yok (`found`, 0 isabet; dinamik kurulum dışlanmadı) |
| `w:biz:merchant_info`, `w:web` | listeli | yok | yok | yok | yok |
| `w:biz_utils` | — | yalnızca Business (2.26.37.6 Business) | — | yok | **mevcut** (`X/PCY`) |
| Toplam prefix'li | — | 30 | 29 | **29** | **30** |

Notlar: "2.26.20.8 tablosunda yok" listelenmemiş demektir, eklendiği kanıtlanmış değil (`inferred`); literal'in yokluğu kaldırıldığını kanıtlamaz (neden `unknown`).

---

## 5. Gelen bildirim type token'ları (`xmlns` değil)

`found`: bildirim dispatch enum'undaki (`X/DbD`) ve üst sınıfındaki (`X/DmW`, 2.27.2.2) string token'lar. Bunlar sunucunun push ettiği `<notification>` stanza'larının `type=` değerleridir; type'tan semantiğe eşleme adlardan `inferred`'dir.

| Token | İlgili namespace / rapor |
|---|---|
| `account_sync`, `server_sync`, `devices`, `link_code_companion_reg`, `companion_reg_refresh`, `registration` | `md`, `w:sync:app:state`; `WA_LINKED_DEVICE_PAIRING.md` |
| `authkey_rotation`, `encrypt`, `integrity`, `waffle`, `privacy_token`, `encrypted_backup`, `passkey_prologue`, `ent:first_party_otp`, `ent:silent_nonce` | `w:auth:key`, `encrypt`, `waffle`; `WA_ACCOUNT_SECURITY.md` |
| `w:gp2`, `newsletter`, `picture`, `status`, `scheduled_status`, `contacts`, `username`, `location`, `disappearing_mode`, `cover`, `psa`, `mediaretry`, `hosted`, `gdpr`, `mex`, `server`, `fb:update` | gruplar, kanallar, profil |
| `pay`, `payment_notification`, `payment_reminder`, `digital_commerce_subscription`, `business`, `biz_thread_data`, `biz_thread_data_bulk`, `caravan`, `crsc_continuation` | ödemeler, Business, Caravan |

`X/Dnp` içinde görülen receipt sözlüğü (`delivery`, `read`, `played`, `read-self`, `played-self`, `sender`, `inactive`, `psa`) `w:gp2` dispatch'i ile ortaktır (`found`).

---

## 6. Namespace'e göre stanza şekilleri (2.26.20.8 ağaçları, yoğunlaştırılmış)

Tam ağaçlar: `WA_XML_STANZAS.md` bölüm 4. Burada arama kolaylığı için yoğunlaştırıldı; etiketlenmedikçe hepsi `found` (2.26.20.8).

| Namespace | İstek | Yanıt / devam |
|---|---|---|
| `status` | `get` `<privacy/>`; `set` `<privacy><list type=…>` + `customlist` | `<privacy><list type="contacts"/>` (2.26.20.8) |
| `w:pay` | `get` `<upi action="upi-get-banks" version="2" provider-type=… >` | `<upi><banks/>` |
| `w:stats` | `set` `<wam>`(binary) | `result` |
| `encrypt` | `set` `registration`/`type`/`identity`/`list`/`skey`; `get` `<user jid reason="identity"><key/>` | kullanıcı başına `registration`/`identity`/`key`/`skey` |
| `tos` | `set` `smax_id=130` `ctwa_consumer_consent`; `set` `trackable` | `result` |
| `w:sync:app:state` | `set` collection patch'leri | `result`; `<ib><dirty type="account"/>` ile tetiklenir (`inferred`) |
| `md` | `set` kayıt / `remove-companion-device` / `key-index-list` | `result`; companion mesajları `<message type="peer">` üzerinden |

2.27.2.2 için evidence-tier notları: status timeout sabiti `0x7d00` (32 s) `found`; retry'ı kapılayan feature flag `3843` bulunamadı (`unknown`); `callEntryPoint`'i kapılayan flag `24935` `found` (`0x6167`, `OutgoingSignalingHandler` içinde `tested`); sunulan flag değerleri `unknown`.

---

## 7. Çözülmemiş namespace'ler

Literal mevcut (`found`), node ağacı burada çözülmedi (`unknown`).

| Namespace | Görüldüğü yer | İpucu (hepsi `inferred`) |
|---|---|---|
| `urn:xmpp:ping` | `X/1nO`, `X/1o7` | XMPP keepalive; builder bulunamadı |
| `fb:multiway` | yalnızca `X/1o7` | token sözlüğü girdisi, builder bulunamadı |
| `w:p` | `X/DQd` | `DQd` çok amaçlı bir IQ builder'ıdır (newsletter, status, raporlar, spam listesi) |
| `w:comms` | `X/DQd`, `X/IIT` | iletişim |
| `w:biz:directory` | `X/1o7`; Business 2 isabet | business dizini |
| `w:biz_utils` | Business `X/PCY` | Business yardımcı IQ'ları; sınıf ödeme (`br-*`) literal'leri tutar, rol belirsiz |
| `key_transparency` | `X/IIT` | key-transparency sorgusu (bkz. `native-libs` `libtransparency.so`) |
| `phoenix`, `ar`, `vesta`, `cover`, `optoutlist` | `X/IIT`, `X/IIU`, `X/IIV` | ödeme/destek komşusu |
| liste get/delete ötesindeki `w:b` alt operasyonları | `X/0oX`, `X/3dt` | broadcast-list yönetimi |
| `spam` | `X/DQd` içinde `spam_list` var; doğrudan bir `xmlns` literal'i `X/BHh` içinde (büyük bir string tablosu) | bir IQ namespace'i olup olmadığı belirsiz |
| `fb:thrift_iq` `set` bug-report (tag `105`, 2.26.20.8) | 2.27.2.2'de bulunamadı | MEX yolu `RequestPeerLogsUploadForBugMutation` mevcut (`found`, `ReportBugProtocolHelper`) |

---

## 8. Notlar / sınırlar

- Yalnızca statik analiz (smali string ve mantık okumaları, varyant başına tek build). Hiçbir stanza yakalanmadı veya tekrar oynatılmadı; yön ve fiil wire gözleminden değil, builder sınıflarından gelir.
- Bölüm 3.3 (encrypt), 3.10, 6 ve call tablosundaki node ağaçları 2.26.20.8 kaynak rekonstrüksiyonlarıdır; yalnızca 2.27.2.2 etiketli öğeler yeniden okundu. Enum değer kümeleri tam katalog değil, alt sınırdır.
- Namespace kümesi literal tabanlıdır: string birleştirmeyle veya native kodda (`libwhatsapp.so`, `libwhatsappmerged.so`, `librust.so`) kurulan stanza'lar yakalanmaz (`unknown`); olmayan literal'ler (`w:biz:merchant_info`, `w:web`, `w:biz:p2b_report`) kaldırıldığının kanıtı değildir.
- Bare-word namespace sayıları bir yakınlık taramasından (8 satır içinde literal ile devam eden `xmlns`) gelir ve namespace başına sınıf kümesi kapsamlı değil, örnektir; `X/9r0`, `X/CWM`, `X/RS7`, `X/BHh`, `X/Jwb` içindeki isabetler ilgisiz string yeniden kullanımı olarak hariç tutuldu (`type`, `spam`, `qr`, `duration`, `http://www.w3.org/2000/xmlns/`).
- `get`/`set` olarak gösterilmeyen 2.27.2.2 satırlarının fiilleri okunmadı; "kullanım" veya "ipucu" metnindeki roller literal adlarından `inferred`'dir.
- `w:gp2` ve `w:interop` yönü ile `<ib><dirty>` akışı `inferred`'dir (dispatch tabloları, builder okunmadı).
- Sınıf id'leri (`X/…`) yalnızca 2.27.2.2 için geçerlidir ve build başına döner; 2.26.20.8 dönemi id'si `C12140br` yeniden çözülmedi.
- Yeniden doğrulanmadı: feature-flag sunulan değerleri (`3843`, `24935`), `<wam>`, `CallMessage`, `SyncActionMessage` payload alan düzenleri, `trackable` result değerleri 105/160, `w:pay` `upi-batch` ağacı, SyncD collection int'lerinin wire kullanımı (`regular`=1 … `critical_unblock_low`=5, enum `X/P92`), MEX gizlilik adlarının (`MexPrivacySettingsHandler` içinde 17 literal) tam wire değerleri olup olmadığı.
- Yalnızca web sözlüğünün (`w:growth`, `peer_participant_pn`, `web_client`) Android'de literal isabeti yoktur (`found`, yalnızca yokluk; dinamik kurulum dışlanmadı).
