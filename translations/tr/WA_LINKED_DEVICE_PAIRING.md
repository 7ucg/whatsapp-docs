<!-- src-sha1: 8b221d390fe20be09f2e70b73a1577e94418343c -->
# WhatsApp Bağlı Cihaz Eşleştirme — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-17
**Kapsam:** companion eşleştirmede primary-device tarafı, QR akışı, telefon numarası / pair-code akışı, `pair-device` ve `pair-success` stanza'ları, anahtar malzemesi, ADV signed device identity ve key-index listesi, cihaz listesi ve limitler, unlink, hatalar, Baileys karşılaştırması

---

## 1. Teknik olarak ne

Bağlı cihaz (companion), aynı hesabın ikinci bir uç noktasıdır. Primary telefon, companion'ın identity key'i üzerinde bir ADV (account device verification) signed identity üreterek onu yetkilendirir. Tüm ifadeler decompile edilmiş APK'nın statik analizine dayanır; hattan hiçbir şey yakalanmamıştır. Seviye: **found** = kodda okundu, **inferred** = koddan çıkarıldı, **unknown** = çözülmedi.

Obfuscated isimler build'e özgüdür ve 2.26.41.6'da kararlı string'lerden yeniden çözülmüştür.

| Entity | 2.26.41.6 ismi | Rol |
|--------|----------------|-----|
| QR/pair orchestrator | `C45850K0w` (log prefix `CompanionDeviceQrHandler`) | QR'ı parse eder, ADV proto'larını kurar, `pair-device` gönderir |
| `pair-device` IQ builder | `RunnableC46606KYf` | IQ'yu oluşturur |
| `pair-device` request/response helper | `KRI` (`devicePairRequest/*`) | gönderir, retry yapar, `device` / `companion-props` / retry ipuçlarını parse eder |
| Hata yönlendirici | `C44661Jem` | server hata kodunu UI callback'ine eşler |
| QR string parser | `C45741Jxy` → `C45423Jrn` | QR payload'ını pairing datasına çevirir |
| Parse edilmiş pairing data | `C44423JaU` | ref, companion keys, adv secret, platform |
| ADV util | `C24270w6` (`CompanionDeviceAdvUtil`) | rawId, key index, timestamp, key-index-list kurma ve imzalama |
| Key-index-list güncelleyici | `C24250w4` (`DeviceKeyIndexListUpdateHandler`) | signed list'i server'a gönderir |
| ADV verifier | `C24230w2` (`DeviceADVInfoHandler`) | hatta görülen identity'leri ve listeleri doğrular |
| Device-list bildirim handler'ı | `C1S0` içindeki anonim sınıf (`DeviceUpdateNotificationHandler`), `RunnableC29334CoL` | `devices` bildirimi |
| Link-code bildirim handler'ı | `C10J` (`LinkCodeCompanionRegNotificationHandler`) | bildirim id 252 |
| Link-code manager (primary) | `KZ3` (kod girişi, `primary_hello`), `KYB` (`companion_finish`), `C10L`, `C77` | pair-code akışı |
| Link-code crypto util | `K1T` (`CompanionRegWithLinkCodeUtil`) | HKDF, PBKDF2, base32 |
| Device manager | `C0XQ` (`companion-device-manager`) | liste, logout |
| Remove helper | `C28905Ch6` (`DeviceRemoveRequestProtocolHelper`) | `remove-companion-device` |
| Signal curve wrapper | `C38851hm` | `org.whispersystems.curve25519` provider "best" |
| ADV proto sınıfları | `C25815BBy`, `C25792BBb`, `C25785BAt`, `C25786BAu`, `BCB` | bkz. bölüm 5 |
| DeviceProps | `C43105IrG` (enum `EnumC25120ArW`) | `pair-device` sonucundaki `companion-props` |
| Client props | `C43107IrI` | `client-props` alt öğesi |
| Account/encryption type | `EnumC32116E1o` | `E2EE` 0, `HOSTED` 1, `NON_E2EE` 2 |

Primary UI'de üç giriş modu bulunur (`EnumC26221BZl`): `QR_CODE`, `PHONE_NUMBER_AND_CODE`, `EXTERNAL_DEEPLINK_QR_CODE` (found).

Aynı APK, companion-role kayıt kodunu da içerir (state machine `C0YS`, `companion/registration/*` logları). Bu kapsam dışıdır; sadece primary'nin aldıklarını açıklamak için gereken kısımlar anlatılır (bölüm 9.6).

---

## 2. Genel bakış: eşleştirme yolları

| Yol | Primary'deki tetikleyici | Primary'nin gönderdiği | Primary ve companion'ı bağlayan sır |
|-----|--------------------------|--------------------------|--------------------------------------|
| QR | `https://wa.me/settings/linked_devices#<payload>` (veya `whatsapp://settings/linked_devices#<payload>`) taraması | `iq xmlns=md` `pair-device` | QR alanı 4'ten `adv secret` |
| Telefon numarası + kod | `notification` `link_code_companion_reg` aşama `companion_hello`, kullanıcı 8 karakterli kodu yazar | `primary_hello`, daha sonra (`companion_finish` sonrası) aynı `pair-device` | iki X25519 sonucu ile bir rastgele değerden türetilen `adv secret` (bölüm 4.4) |

İki yol da tek bir `C44423JaU` nesnesinde ve tek bir `pair-device` IQ'sunda birleşir (found: `KYB`, QR için `C45850K0w.A01`'in kullandığı aynı constructor ile `companion_finish` paketinden `C44423JaU`'yu oluşturur).

---

## 3. QR akışı (primary tarafı)

### 3.1 QR payload

`C45741Jxy.A01`, `https://wa.me/settings/linked_devices#` veya `whatsapp://settings/linked_devices#` önekini kaldırıp kalanı URL-decode eder. `A02` `,` üzerinden böler (found):

| Idx | İçerik | Encoding | Kullanım |
|-----|--------|----------|----------|
| 0 | `ref` | string | pairing referansı; `CAPI_` ile başlayan bir ref reddedilir (`invalid ref`) |
| 1 | companion public key | base64 | `pub-key` olarak gönderilir, nonce key'in salt'ı (3.4). İsim inferred: Noise static key (kod yolundaki `companion_server_auth_key_pub`) |
| 2 | companion identity key | base64, 32 bayt, parser `0x05` (Curve25519 type) ekler | hesap imzasıyla imzalanır |
| 3 | `adv secret` | base64 | ADV wrapper için HMAC key |
| 4 | platform kodu (opsiyonel) | bir karakter | bir platform tipine eşlenir; `j` = hosted device |

- 3'ten az parça: `qrData/processQR/error/invalid_code parts`. Identity key veya adv secret eksik (eski 3 alanlı QR): `invalid qr code, missing companion identity key or adv secret` → local kod **-9**.
- Platform karakter tablosu (`EnumC26221BZl`'den bağımsız, `EnumC26332BbY`): `0` UNKNOWN, `1` CHROME, `2` EDGE, `3` FIREFOX, `4` IE, `5` OPERA, `6` SAFARI, `7` DESKTOP, `8` UWP, `9` OTHER_WEB, `a` IOS_TABLET, `b` IOS_PHONE, `c` IOS_CATALYST, `d` ANDROID_TABLET, `e` ANDROID_PHONE, `f` ANDROID_AMBIGUOUS, `g` WEAR_OS, `i` AR_DEVICE, `j` HOSTED_DEVICE, `k` VR, `l` SMARTGLASSES, `n` WAIL_WAI, `o` WAIL_ALEXA (found). Sadece hosted kontrolü ve loglama için kullanılır (3.2).

### 3.2 Bir şey gönderilmeden önceki yerel kontroller

| Kontrol | Kod | Yerel kod |
|---------|-----|-----------|
| QR'da identity key ve adv secret var | `C45850K0w.A01` | -9 |
| hosted bayrağı tutarlı: `(accountType == HOSTED) == (platform int == 20)` | `A01` | -13 |
| başka bir eşleştirme zaten çalışıyor (`kri.A0N`, veya companion-device manager meşgul) | `A04` | -17 |
| yerel ADV timestamp geçerli (`C24270w6.A00() != -1`) | `A04` | -8 |
| hosted companion | `A04`: `Hosted pairing is not supported` | -10 |
| defense-mode friction gerekli | `RunnableC46606KYf`: `defense mode friction triggered` | -20 (challenges ile retry) |

Hosted pairing bu build'de client tarafında engellenmiştir (`pairing for hosted device is not supported on the consumer build`).

### 3.3 IQ'dan önce: syncd temizliği ve key index

1. Syncd durumu kirliyse (`sync-manager/shouldCleanUpSyncdOnPairing`), uygulama önce syncd'yi temizler, sonra devam eder (`handleSyncdDirty clean syncD before companion dereg`) (found).
2. `incrementCurrentKeyIndex` (`RunnableC46617KYr` içinde):
   - kayıtlı rawId veya index yok: yeni rastgele rawId, index 1;
   - bağlı companion yok: `rawId + 1`, index 1'de kalır;
   - companion'lar mevcut: `currentIndex + 1`; overflow'da rawId + 1 ve tüm cihazlar logout edilir (`C24270w6.A03`).
3. `ts = C24270w6.A00()` (bölüm 5.4).

### 3.4 Kurulan şey

`C45850K0w.A00` içinde, `E` = companion identity key (32 B, raw), `P` = primary identity key pair (Curve25519), `S` = adv secret ile:

| Adım | İşlem | Seviye |
|------|-------|--------|
| 1 | `ADVDeviceIdentity` `{rawId, timestamp=ts, keyIndex=currentIndex, accountType, deviceType}` | found |
| 2 | account signature = `Curve25519 sign(P.priv, prefix ‖ details ‖ E)`; prefix `06 00` (hosted `06 05`) | found |
| 3 | `ADVSignedDeviceIdentity` `{details, accountSignatureKey = P.pub, accountSignature}` (`deviceSignature` boş bırakılır: companion ekler) | found |
| 4 | `ADVSignedDeviceIdentityHMAC` `{details = adım 3'ün serileştirilmiş hali, hmac = HMAC-SHA256(key = S, data = adım 3 bayt), accountType}`; hosted için veri `06 05 ‖ bytes`'tır | found |
| 5 | `C24270w6.A01`'den `BCB` (ADVKeyIndexList), `A02` tarafından imzalanır → `ADVSignedKeyIndexList` (5.3) | found |
| 6 | nonce key `K = HKDF-SHA256(salt = pub-key, IKM = S, info = "Canonical Ent Companion Nonce Encrypt", 32 B)`, `pem` alt öğesi olarak sarmalanır | found (türetme); amaç inferred |
| 7 | opsiyonel `encryption-metadata` (`C38898Gvq`): `encrypted_key`, `nonce`, `encrypted_data`, `auth_tag`, `AuthProofHelper`'dan (hesap şifresi şifrelemesi, `rsa2048` etiketi) | found (yapı); neyi kanıtladığı unknown |
| 8 | opsiyonel `client-props` (`C43107IrI`, bölüm 3.6) | found |

Adım 6 ayrıntısı: `pem` düğümü `version=1`, `algorithm=rsa2048`, `ttl ts_s = 5 gün`, `key_id=1` ile etiketlenir, ama alt öğesi 32 baytlık HKDF çıkışının `key.getEncoded()`'ını taşır (`SecretKeySpec` algoritması `AES-GCM`). Etiket ve içerik eşleşmiyor; nedeni unknown. Server kullanımı inferred (server, companion'a per-device nonce'u şifreler; krş. `companion_meta_nonce` sütunu).

### 3.5 `pair-device` IQ'su (primary → server)

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <pair-device>
    <ref>…</ref>                                    <!-- QR field 0 -->
    <pub-key>…</pub-key>                            <!-- QR field 1 -->
    <device-identity>ADVSignedDeviceIdentityHMAC</device-identity>
    <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
    <client-props>…</client-props>                  <!-- optional -->
    <pem version="1" algorithm="rsa2048"><pem>…</pem><ttl ts_s="432000"/><key_id>1</key_id></pem>
    <encryption-metadata version="1" algorithm="rsa2048">…</encryption-metadata>   <!-- optional -->
    <companion_qr_origin_source>1|2</companion_qr_origin_source>
    <challenges><supported><friction variant="1"/><passkey-create/></supported>
                <completed>…</completed></challenges>                              <!-- optional -->
  </pair-device>
</iq>
```

Found: tüm alt öğe isimleri, `ts` attribute değeri (key-index-list timestamp'i), timeout **32000 ms** (`c10140Tq.A0Q(…, 219, 32000L)`). `companion_qr_origin_source`, entry değeri 3 için `1`, entry değeri 5 için `2`'dir (entry int'lerinin anlamı unknown). Tam alt öğe sırası ve `companion_qr_origin_source` dalı decompiler tarafından kısmen bozulmuştur; sırayı doğrulanmamış kabul edin.

### 3.6 `client-props` (`C43107IrI`)

| Alan | Numara | Tip | Ne zaman set edilir |
|------|--------|-----|----------------------|
| `isChatDbLidMigrated` | **1** | bool | chat DB LID migrasyonu tamamlandığında |
| `isSyncdPureLidSession` | **2** | bool | syncd pure-LID bayrağı mevcutsa |
| `isSyncdSnapshotRecoveryEnabled` | **3** | bool | recovery bayrağı |
| `isHsThumbnailSyncEnabled` | **4** | bool | history-sync thumbnail bayrağı |
| `subscriptionSyncPayload` | **5** | bytes | md sync etkinken kurulur (`buildSubscriptionSyncPayload`) |
| `isBotJidDbMigrated` | **6** | bool | bot JID DB migrate edilmişse |

### 3.7 Sonuç işleme (`KRI.CFS`)

Başarı sonucu alt öğeleri (found):

| Alt öğe | Kullanım |
|---------|----------|
| `device` attr `jid` | yeni companion `DeviceJid`; device id **99**, hosted platform girdisine eşlenir |
| `companion-props` | `DeviceProps` proto'su (`C43105IrG`): `os` **1** (string), `version` **2** (message), `platformType` **3** (enum), `requireFullSync` **4** (bool), `historySyncConfig` **5** (message) |
| `retry-ts` attr `ts` | server daha yeni bir timestamp ister; uygulama retry yapar (`RunnableC46585KXj`) |
| `retry-after-challenges` | alt öğeler `friction` (attr `variant`, `1` olmalı, opsiyonel `location` "lat,lon") veya `passkey-create` (attr `created`) |
| `retry-with-method` | alt öğeler `qr-code` veya `shortcake-with-passkeys`; ikincisi mevcutsa 32 baytlık handoff key (adv secret'ın HKDF'si, info `shortcake-passkey-handoff-v1`) saklanır (`PairingHandoffKeyHolder`), bir abprop ile korunur |

Başarı durumunda uygulama `CJY` cihaz kaydını (rastgele 24 baytlık base64 string, `adv_key_index` = mevcut index, `requireFullSync`) saklar, key-index-list timestamp'ini `adv_timestamp_sec` olarak kaydeder (`C24270w6.A05`) ve history sync state'ini başlatır (`C8N`).

Teslimat başarısızlığı (`Bog`): retry bayrağı açıksa en fazla **3** retry, gecikme `3000 * 3^(n-1)` ms (3 s, 9 s, 27 s) (found); sonra hata callback'i.

---

## 4. Telefon numarası / pair-code akışı (primary tarafı)

### 4.1 Adımlar

| # | Yön | Stanza / işlem | Sınıf |
|---|-----|-----------------|-------|
| 1 | companion → server → primary | `notification` `link_code_companion_reg`, `stage=companion_hello` | `C10J` (id 252) |
| 2 | primary | hello'yu saklar, push bildirimi gösterir → `CompanionHelloConfirmationActivity` / kod girişi ekranı | `C10J`, `C77`, `JYJ` |
| 3 | kullanıcı | 8 karakterli kodu yazar | `LinkedDevicesEnterCodeActivity` |
| 4 | primary → server | `iq xmlns=md type=set` `link_code_companion_reg stage=primary_hello` | `KZ3` (timeout 120000 ms) |
| 5 | server → primary | `notification` `stage=companion_finish` | `C10J` → `KYB` case 0 |
| 6 | primary → server | `pair-device` IQ (bölüm 3.5) | `C45850K0w` |
| 7 | diğer aşamalar | `refresh_code` (primary kod yenilemesi ister, attr `force_manual_refresh`) | `C10J` |

### 4.2 `companion_hello` bildirimi (found)

| Alt öğe | Kullanım |
|---------|----------|
| `link_code_pairing_wrapped_companion_ephemeral_pub` | kodla sarmalanmış companion ephemeral X25519 key (4.3) |
| `companion_server_auth_key_pub` | daha sonra `pair-device`'daki `pub-key` olur |
| `link_code_pairing_ref` | oturum referansı (string) |
| `companion_platform_id` | platform id string'i |
| `companion_platform_display` | görünen ad |
| attr `should_show_push_notification` | `true` → push bildirimi |

Tutulan durum (`C77`/`CE4`, SharedPrefs JSON `companion_reg_with_link_code_companion_hello_info_json`): ref, platform id, wrapped key, server auth key, bitiş süresi `now + min(360000, flag 3816 * 1000)` ms. Süresi dolmuş veya mevcut olmayan hello → "companion hello is null or expired" (UI state 2). Farklı bir ref ile gelen daha yeni bir hello, önceki ref'i iptal eder (`KRJ.A00(oldRef, "true")`).

### 4.3 Kod ve wrap kriptografisi (found)

| Öğe | Değer |
|-----|-------|
| Kod | 5 rastgele bayt → 8 karakter, her biri 5 bit, alfabe `123456789ABCDEFGHJKLMNPQRSTVWXYZ` (32 sembol, `0 I O U` yok) (`K1T.A00`, companion tarafından üretilir) |
| Kod → key | PBKDF2-HMAC-SHA256, **131072** iterasyon, 256 bit, şifre = kod karakterleri, salt = wrapped blob'un ilk 32 baytı (`K1T.A02`) |
| Wrapped ephemeral key | `[salt 32 ‖ IV 16 ‖ AES-256-CTR şifreli metin]`, düz metin = 32 baytlık X25519 public key; uzunluk ≥ 48 olmalı |
| Primary cevabı | primary kendi ephemeral key çiftini oluşturur, public key'ini aynı şekilde sarmalar (taze 32 B salt, 16 B IV, aynı kod) |

### 4.4 `primary_hello` ve `companion_finish`

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md">
  <link_code_companion_reg stage="primary_hello">
    <link_code_pairing_wrapped_primary_ephemeral_pub>salt32‖iv16‖ct</…>
    <primary_identity_pub>32 B primary identity key</primary_identity_pub>
    <link_code_pairing_ref>ref</link_code_pairing_ref>
  </link_code_companion_reg>
</iq>
```

`companion_finish` bildirim alt öğeleri: `link_code_pairing_wrapped_key_bundle`, `companion_identity_public`, `link_code_pairing_ref`. Primary işlemesi `KYB` case 0'da:

1. `eph = X25519(primary eph priv, companion eph pub)` (`primary_hello` anında saklanmış).
2. Bundle düzeni `[salt 32 ‖ nonce 12 ‖ AES-256-GCM şifreli metin+tag]`, minimum 44 bayt.
3. Key = HKDF-SHA256(salt = bundle salt, IKM = `eph`, info = `link_code_pairing_key_bundle_encryption_key`, 32 B).
4. Düz metin = `companion identity pub (32) ‖ primary identity pub (32) ‖ rastgele (32)`.
5. Kontroller: primary identity, kendi identity key'ine eşit olmalı; companion identity, bildirimdeki `companion_identity_public`'e eşit olmalı; aksi halde ref düşürülür ve UI bir hata durumu alır.
6. `adv secret = HKDF-SHA256(salt = 32 sıfır bayt, IKM = eph ‖ X25519(primary identity priv, companion identity pub) ‖ rastgele, info = "adv_secret", 32 B)` (`K1T.A03`).
7. Handoff key = HKDF(adv secret, info `shortcake-passkey-handoff-v1`) (`C44423JaU` içinde de saklanır).
8. `C44423JaU`, `pub-key` = `companion_server_auth_key_pub`, companion identity, adv secret ile kurulur → QR'daki ile aynı `pair-device` IQ'su.

Dış ephemeral ECDH mevcuttur (adım 3'teki HKDF IKM'sidir). Daha eski bir build notu "bu aşamada ECDH yok" diyordu; bu build için bu yanlıştır.

Primary tarafındaki hata işaretçileri: `getCompanionPairingDataOnCompanionFinish ref not exists`, `decryption fail`, `primary identity doesn't match`, `companion identity doesn't match`, `invalid linkCodePairingWrappedKeyBundleDecrypted` (found).

---

## 5. ADV signed device identity

### 5.1 Proto alanları (found, lite-proto layout string'lerinden)

| Mesaj | Sınıf | Alan | Numara | Tip |
|-------|-------|------|--------|-----|
| `ADVDeviceIdentity` | `C25815BBy` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `keyIndex` | **3** | uint32 |
| | | `accountType` | **4** | enum (`EnumC32116E1o`) |
| | | `deviceType` | **5** | enum (`EnumC32116E1o`) |
| `ADVSignedDeviceIdentity` | `C25792BBb` | `details` | **1** | bytes |
| | | `accountSignatureKey` | **2** | bytes |
| | | `accountSignature` | **3** | bytes |
| | | `deviceSignature` | **4** | bytes (companion tarafından set edilir) |
| `ADVSignedDeviceIdentityHMAC` | `C25785BAt` | `details` | **1** | bytes |
| | | `hmac` | **2** | bytes |
| | | `accountType` | **3** | enum |
| `ADVKeyIndexList` | `BCB` | `rawId` | **1** | uint32 |
| | | `timestamp` | **2** | uint64 |
| | | `currentIndex` | **3** | uint32 |
| | | `validIndexes` | **4** | packed uint32 |
| | | `accountType` | **5** | enum |
| `ADVSignedKeyIndexList` | `C25786BAu` | `details` | **1** | bytes |
| | | `accountSignature` | **2** | bytes |
| | | `accountSignatureKey` | **3** | bytes (sadece hosted) |

Alan numaraları ve wire tip'leri üretilen message info'dan okunur; isimler kanonik ADV mesajlarıyla eşleşir. Enum isimleri: `EnumC32116E1o` değerleri E2EE 0, HOSTED 1, NON_E2EE 2.

### 5.2 İmza önekleri ve algoritmalar

| Önek | Sabit | İmzalanan / MAC'lenen veri | İmzalayan | Seviye |
|------|-------|------------------------------|-----------|--------|
| `06 00` | `AbstractC051108f.A0F` | account signature: `‖ details ‖ companion identity pub` | primary identity key | found |
| `06 05` | `A0G` | account signature'ın hosted varyantı; hosted için HMAC verisine de eklenir | primary identity key / adv secret | found |
| `06 01` | `A0H` | device signature: `‖ details ‖ companion identity pub ‖ accountSignatureKey` | companion identity key | found (doğrulama tarafı) |
| `06 06` | `A0I` | device signature'ın hosted varyantı | companion identity key | found (doğrulama tarafı) |
| `06 02` | `A0J` | `ADVSignedKeyIndexList`: `‖ details` | primary identity key | found |
| `06 07` | `A0K` | non-E2EE ("hybrid") attestation (`AeaUtils`), key-index-list öneki değil | primary identity key | found |

- İmza primitifi: `C38851hm.A00("best")`, `org.whispersystems.curve25519.OpportunisticCurve25519Provider`'ı yükler; `A03` = `calculateSignature(rastgele 64 B, priv, msg)`, `A01` = `verifySignature` (64 baytlık imza), `A02` = `calculateAgreement`. Key'ler, tip baytı `5` ile 32 bayttır. Yani Signal curve25519 kütüphanesinin Curve25519 imzalarıdır (XEdDSA tarzı, kütüphaneden inferred, algoritma isminden değil). Native ya da Java provider seçimi runtime'da belirlenir (belirli bir cihazda hangisinin kullanıldığı unknown).
- HMAC: `javax.crypto.Mac` üzerinden `HmacSHA256` (`AbstractC38971i1.A00`).

#### 5.2a İmza algoritması native olarak doğrulandı — `oxidized-curve25519` / XEdDSA (native decompilation, 2.26.36.1 build, found)

§5.2, primitifi sadece Java tarafındaki provider yüklemesinden adlandırır ve "XEdDSA tarzı" ifadesini kütüphane seçiminden inferred olarak işaretler, algoritma isminden değil. `libwhatsapp.so`'nun (2.26.36.1) native decompilation'ı bunu bağımsız olarak çözer ve ADV `accountSignature`/`deviceSignature` ile `ADVSignedKeyIndexList` imza algoritmasını **found** seviyesine yükseltir: bu **Curve25519 üzerinde XEdDSA**'dır.

WhatsApp, daha önce belgelenmemiş ikinci bir native Curve25519 implementasyonu içerir — `oxidized-curve25519`, §5.2'deki `org.whispersystems.curve25519` yığınından (`C38851hm`/`OpportunisticCurve25519Provider`) ve klasik native `libcurve25519.so`'dan farklı bir Rust kütüphanesi. `Java_com_whatsapp_infra_security_sandbox_OxidizedCurve25519_nativeRegister` (`@0x001124fd`) olarak JNI'ye kayıtlıdır. Binary içindeki gömülü Rust kaynak yolu string'leri algoritmayı doğrudan adlandırır:

| Kaynak yolu (found string) | İçerik |
|---|---|
| `xplat/whatsapp/security/oxidized-curve25519/src/xeddsa.rs` | **XEdDSA** — X25519→Ed25519 imza yapısı (Signal'ın şeması) |
| `xplat/whatsapp/security/oxidized-curve25519/src/vrf.rs` | Doğrulanabilir bir rastgele fonksiyon (VRF), aynı kütüphane tarafından da sunulur |
| `xplat/whatsapp/security/oxidized-curve25519/src/elligator.rs` | Elligator2 nokta-kodlama haritası |
| `third-party/rust/vendor/curve25519-dalek-4.1.3/src/{edwards,scalar}.rs` | Altta yatan alan/nokta aritmetiği: **curve25519-dalek 4.1.3** |

Ayrıca doğrulama yolunun string kanıtı (`VerifySignature: …`, `verifySignature`). Yani: ADV account/device imzaları (`06 00`/`06 01`/`06 05`/`06 06`) ve key-index-list imzası (`06 02`), `oxidized-curve25519` / `curve25519-dalek 4.1.3` üzerine kurulu **Curve25519 üzerinde XEdDSA** üzerinde çalışır — found, convention'dan inferred değil.

**Hâlâ unknown** (bu native geçişte çözülmedi): bu native kütüphaneyi ADV signing/verification koduna (`C24270w6`/`C24230w2`) bağlayan tam call site'lar izlenmedi. ADV zincirinin özellikle `oxidized-curve25519`'u çağırdığı, aynı binary'deki başka bir Curve25519/XEdDSA kod yolunu değil, hâlâ `inferred`'dir, `found` değil — `oxidized-curve25519`, `libwhatsapp.so` içindeki string'leri XEdDSA'yı adlandıran tek kütüphanedir, o kadar. §5.2'nin runtime "best"-provider seçiminin (`C38851hm`, native vs Java) bu kütüphaneye mi çözüldüğü, yoksa ilgisiz bir kod yolu mu olduğu da izlenmemiştir. Link-code → IKM türetmesi (§4.3'teki HKDF'yi besleyen sırrın ne olduğu) unknown kalır ve bu bulguyla ilgisizdir.

### 5.3 Key-index listesi

`C24270w6.A01`, `ADVKeyIndexList`'i kurar; `validIndexes`, şunlardan oluşan bir kümedir (found): primary slot için bir giriş (companion modunda değilken değer 0; dal koşulu inferred), saklanan her companion'ın `adv_key_index`'i (`CJY.A07`) ve `currentIndex`. `A02`, `06 02 ‖ details`'i imzalar.

`C24250w4.A00`, bunu şöyle gönderir:

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <key-index-list ts="…">ADVSignedKeyIndexList</key-index-list>
</iq>
```

Timeout 32000 ms. Gate `A02`: bayrak **477** sıfır değil, companion'lar mevcut (veya companion modu), companion modunda değil. Başarısızlıkta `adv_key_index_list_update_retry_count` artırılır; **5**'in üstünde uygulama `adv-key-index-list-update … fails for more than 5 times`'i loglar ve tüm companion'ları logout eder (`C24270w6.A03`). Başarı sayaçları temizler (`A05`).

### 5.4 Timestamp kuralı (`C24270w6.A00`)

`last` = SharedPrefs `adv_timestamp_sec`; `now` = NTP düzeltmeli saat, `srv` = server saati. `ts = max(|srv - now| <= 86400 ise srv aksi halde now, last + 1)`. `last + 1 > now + 86400` ise değer geçersizdir (-1, `getTimestampSec invalid ts` loglanır), bu yerel kod -8 ile eşleştirmeyi engeller. Hesap başına monoton (found).

### 5.5 Hat üzerinde doğrulama (`C24230w2`)

Primary'nin gördüğü herhangi bir device identity için (kendisi ve kişilerin companion'ları) sırasıyla şunlar kontrol edilir (found):

1. primary identity key bilinir (saklanmış, veya listeden `accountSignatureKey`), yoksa `no primary key`;
2. companion identity key parse edilir (`0x05`+32 B), yoksa `invalid companion public key`;
3. `prefix ‖ details ‖ companion identity` üzerinde account signature, yoksa `fail to verify account signature`;
4. `06 01 ‖ details ‖ companion identity ‖ accountSignatureKey` üzerinde device signature (hosted `06 06`), yoksa cihaz reddedilir;
5. key-index-list: primary key ile `06 02 ‖ details` üzerinde imza; listenin `adv timestamp`'i tutarlı olmalı (`advTimestampMismatch`, `advListTimestampInvalid`); gelen bir key index yerel durumla uyuşmazsa yerel durum sıfırlanır (`incoming key-index not matching local state, resetting`); aynı cihaz için zaten mevcut daha büyük bir index, eski girdiyi düşürür (`filterDeviceWithKeyIndexList`).

---

## 6. Cihaz listesi, kayıt ve limitler

### 6.1 `devices` bildirimi (primary'nin aldığı)

Alt öğesi `add` veya `remove` olan `notification` (başka bir şey: `unknown type of device notification`). Attribute'lar ve alt öğeler (found): `device_hash`, opsiyonel `device_lid_hash` ve `lid`, `device` girdileri (jid, key index), opsiyonel `key-index-list` (bytes, attr `ts`, `expected_ts`). Bildirim `offline` attribute'u taşıyorsa kullanıcı daha sonraki senkronizasyon için kuyruğa alınır; aksi halde bir sync job çalışır (`SyncDeviceNotificationRunnable`). Liste, sadece timestamp'i saklanan `adv_timestamp_sec`'ten eski değilse kabul edilir (aksi halde `local ts is larger than notification one`).

### 6.2 Saklanan cihaz kaydı (`devices` tablosu, `C1h8`)

| Grup | Sütunlar (found) |
|------|-------------------|
| Identity | `device_id`, `platform_type`, `device_os`, `adv_key_index`, `companion_meta_nonce`, `instrumentation_device_id`, `nickname`, `place_name` |
| Zaman | `last_active`, `login_time`, `logout_time` |
| Sync | `full_sync_required`, `full_sync_days_limit`, `full_sync_size_mb_limit`, `recent_sync_days_limit`, `storage_quota_mb`, `inline_initial_hist_sync_payload_enabled`, `history_sync_config_protobuf`, `history_sync_access_type`, `on_demand_ready` |
| Capability | `support_hosted_group_msg`, `support_biz_hosted_msg`, `support_group_history`, `support_call_log_history`, `support_message_association`, `support_add_on_history_sync_migration`, `support_guest_chat`, `support_bot_user_agent_chat_history`, `support_fbid_bot_chat_history`, `support_manus_history`, `support_hatch_history`, `support_cag_reactions_and_polls_history`, `support_recent_sync_chunk_message_tuning`, `supported_bot_channel_fbids` |

`platform_type` değerleri `companion-props.platformType`'tan gelir (`EnumC25120ArW`): 0 UNKNOWN, 1 CHROME, 2 FIREFOX, 3 IE, 4 OPERA, 5 SAFARI, 6 EDGE, 7 DESKTOP, 8 IPAD, 9 ANDROID_TABLET, 10 OHANA, 11 ALOHA, 12 CATALINA, 13 TCL_TV, 14 IOS_PHONE, 15 IOS_CATALYST, 16 ANDROID_PHONE, 17 ANDROID_AMBIGUOUS, 18 WEAR_OS, 19 AR_WRIST, 20 AR_DEVICE, 21 UWP, 22 VR, 23 CLOUD_API, 24 SMARTGLASSES, 25 WAIL, 26 WASS, 27 BUSINESS_BACK_OFFICE, 28 WAIL_WAI, 29 WAIL_ALEXA, 30 AUTOMOTIVE (found).

### 6.3 Limitler ve bayraklar

| Bayrak / öğe | Anlamı | Seviye |
|--------------|--------|--------|
| **15550** | integer: maksimum bağlı cihaz sayısı (`LinkedDevicesSharedViewModel.hasMaxDeviceLimitReached`: `loggedInDeviceCount >= max`, "cihaz bağla"yı engeller; QR tarayıcı ek olarak `at_device_limit` alır; `OrbitCompanionLinkActivity`, limite ulaşıldığında reddeder) | found (kullanım); varsayılan değer unknown (server tarafından teslim edilen abprop); metrik alanı `md_linked_devices_max_devices_limit` mevcut |
| **3816** | `companion_hello`'nun geçerli kaldığı saniye, 360 s ile sınırlı | found |
| **477** | key-index-list güncellemeleri için gate (sıfır değil) | found |
| **18193** | reklam edilen `challenges/supported`'a `friction`'ı (variant 1) ekler | found (kullanım); server'daki etkisi unknown |
| **28161** | ikinci reklam edilen challenge'ı ekler (`passkey-create`) | inferred eşleme (decompiler dalı kaybetti) |
| **29500** | defense-mode kontrolünde kullanılan hosted-pairing gate'i | found (okuma), anlamı inferred |
| **31019** | bazı nedenler için remove-all'a attr `exclude_hosted_companion=true` ekler | found |

Server'ın bu limiti client kontrolünden bağımsız olarak uygulayıp uygulamadığı unknown. Burada okunan kodda companion'lar için client tarafında bir inaktivite timeout'u yok; idle companion'ların server tarafı süre dolumu unknown.

---

## 7. Unlink (primary tarafı)

### 7.1 Tek cihaz

```xml
<iq to="s.whatsapp.net" type="set" xmlns="md" id="…">
  <remove-companion-device jid="user:device@…" reason="user_initiated"/>
</iq>
```

`C28905Ch6.A00`, timeout 32000 ms. Sonuç, `coex_token` alt öğesi taşıyabilir (coexistence handler'a geçirilir). Teslimat başarısızlığı veya hata, -1 koduyla başarısızlık callback'ini çağırır (found).

### 7.2 Tüm cihazlar

`C0XQ.A0Y(reason, removeOnError, isEncryptionTypeTransitioning)`:

```xml
<remove-companion-device all="true" reason="…" [exclude_hosted_companion="true"]/>
```

Boş yerel liste, başarı callback'ine kısa devre yapar. Kodda görülen reason string'leri: `user_initiated`, `unknown_companion`, `invalid_adv_status`, `lid_migration_peer_sync_limit_exceeded`, `lid_migration_peer_sync_message_failed`, `lid_migration_missing_mappings_in_peer_sync_message` (found; liste daha uzun olabilir, kaynak ifade kesilmiş).

### 7.3 Otomatik unlink tetikleyicileri (found)

| Tetikleyici | Reason |
|-------------|--------|
| key-index-list güncellemesi 5'ten fazla kez başarısız oldu | `adv-key-index-list-update`, tümünü logout et |
| key index overflow | `A03` reset |
| geçersiz ADV durumu / bilinmeyen companion (`KZD` case 43) | `invalid_adv_status` |
| hosted ↔ E2EE hesap tipi geçişi | tüm cihazları atar (`handleADVMetadata` log) |
| server'ın `devices` bildirimi tipi `remove` gönderdiği durum | yerel kayıt kaldırılır (inferred) |
| bağlı cihazlar ekranında kullanıcı işlemi / `EavesdropMonitor/disconnectDevice` | `user_initiated` (monitor için found; UI yolu inferred) |

Tüm hesabın kaldırılması (`urn:xmpp:whatsapp:account` `remove`) farklı bir IQ'dur ve companion unlink'le ilgisizdir.

---

## 8. Hata durumları

### 8.1 `C44661Jem.A01` tarafından işlenen server kodları

| Kod | Callback | UI | Seviye |
|-----|----------|----|--------|
| **465** | `Blp` → `onCompanionPlatformRestricted` | `CompanionPlatformRestrictedBottomSheet` | found |
| **496** | `Blv` → `onCompanionTooOld` | "companion too old" durumu | found |
| 404 / 405 / 443 / 445 | genel `C2w` | string eşleme `C44648JeY`: 405 ve 443'ün ayrı metinleri var; 404/405/443/445 bir başlığı paylaşır | found (id'ye göre string'ler); 404/443/445'in tam anlamı unknown |
| diğer | genel `C2w` | pair failed | found |

`InstrumentationAuthActivity`, sonuç kodlarını şöyle adlandırır: 1 `CONSUMER_SMB_CROSS_PAIRING`, 2 `UNSUPPORTED_PRIMARY_VERSION`, 3 `INVALID_QR_CODE`, 4 `COMPANION_PLATFORM_RESTRICTED`, 5 `COMPANION_TOO_OLD`, 6 `MAX_DEVICE_LIMIT_REACHED`, aksi halde `PAIRING_FAILED` (found). Server 405'in consumer/SMB case'e eşlenmesi, string id'sinden inferred'dir.

### 8.2 Yerel kodlar

| Kod | Neden | Çözüm |
|-----|-------|-------|
| -8 | yerel ADV timestamp geçersiz (saat vs saklanan son ts + 1) | cihaz saatini düzelt; UI string'i "invalid device time" |
| -9 | QR'da identity key / adv secret eksik | güncel bir QR kullan |
| -10 | consumer build'de hosted pairing | yok |
| -13 | platform vs hosted bayrağı uyuşmazlığı | yok |
| -17 | başka bir eşleştirme çalışıyor | bekle; istek en fazla 32 s yaşar |
| -20 | server challenges istedi (`retry-after-challenges`) | friction / passkey challenge'ını tamamla |
| -1 | remove isteği gönderilmedi veya başarısız oldu | yeniden dene |

### 8.3 Link-code başarısızlıkları

| Belirti (log) | Neden |
|---------------|-------|
| `companion hello is null or expired` | süre dolumundan sonra kod yazıldı (bayrak 3816, maks 360 s) |
| `decryption fail` (hello) | yanlış kod (PBKDF2 key'i farklı; AES-CTR'de tag yok, bu yüzden yanlış kod anlamsız bir key verir, daha sonraki adımlarda yakalanır; inferred) |
| `primary identity doesn't match` | bundle başka bir primary key için oluşturulmuş |
| `companion identity doesn't match` | bildirim ve bundle uyuşmuyor |
| `invalid-primary-adv-key-length` / `adv public key is 0` | primary ephemeral key üzerinde companion-role kontrolleri |

---

## 9. Ayırt edilmesi gerekenler

### 9.1 Karıştırılmaması gerekenler

| A | B |
|---|---|
| **primary** tarafından gönderilen `pair-device` (bu rapor) | companion-role bir uygulama tarafından **alınan** `pair-device` (handler `AbstractC40501kw`, id 242, QR için ref'leri taşır) |
| `ADVSignedDeviceIdentity` (imzalı, HMAC yok) | `ADVSignedDeviceIdentityHMAC` (`device-identity`'de gönderilen wrapper) |
| `pair-device`'ın `device-identity` alt öğesi (HMAC wrapper) | giden mesaj stanza'larındaki `device-identity` alt öğesi (bir companion tarafından eklenen hesap identity'si; `adv_signed_identity` pref'i) |
| account signature (primary key, prefix `06 00`) | device signature (companion key, prefix `06 01`) |
| key-index-list prefix `06 02` | `06 07` (non-E2EE attestation) |
| QR `pub-key` / `companion_server_auth_key_pub` | companion identity key (account signature'ı alan) |
| `rawId` (reset'te değişen hesap genelindeki id) | `keyIndex` (companion başına) |
| QR platform karakteri (`EnumC26332BbY`) | wire `DeviceProps.platformType` (`EnumC25120ArW`), farklı numaralandırma |

### 9.2 Hosted device

JID device id **99** (`device_id should be 99 for hosted device`), kayıt/unpair işaretçisi `hosted_device_pairing`, imza önekleri `06 05` / `06 06`, `exclude_hosted_companion`. Primary, bu build'de hosted device eşleştirmeyi reddeder (yerel -10). Bu string'lerin ötesindeki her şey unknown.

### 9.3 Shortcake

`retry-with-method`, `shortcake-with-passkeys`'i listeleyebilir; uygulama sonra bir handoff key saklar ve UI'ı değiştirir. `ShortcakeJni`, `nativeMlkem768GenerateKeypair/Encapsulate/Decapsulate` ve `nativeResponderStart/Finish`'i sunar (found). Handshake transcript'i native'dir ve burada decompile edilmemiştir: unknown.

#### 9.3a Sessiz bağlama — tethered/peripheral companion eşleştirme + epoch migrasyonu (2.26.45.10'da yeni, found)

Yukarıdaki üçünden (klasik ADV/QR, pair-code/CRSC, hosted device) daha dar, **dördüncü** bir eşleştirme mekanizması: **tethered/peripheral companion'ların** — giyilebilirler ve akıllı gözlükler, `DeviceProps.platformType` `WEAR_OS` / `AR_WRIST` / `AR_DEVICE` / `SMARTGLASSES` — sessiz bağlanması. Paket `com.whatsapp.instrumentation.product.silentlinking` (`SilentLinkingNativeRegistration`, `SilentLinkingSessionManager$Session`).

**"Sessiz" QR taraması olmadığı anlamına gelir, kullanıcı etkileşimi olmadığı değil.** Telemetri string'leri (found), kısa kod onay akışı gösterir: `"code displayed to user"` → `"user confirmed code on primary"` → `"companion registration start"`. Peripheral kısa bir kod gösterir ve kullanıcı bunu telefonda onaylar — pair-code akışıyla (§4) aynı kullanıcı-mevcudiyeti modeli, sadece QR görseli olmadan. Giriş noktası, çağrı sonrası giyilebilir upsell UI'sidir (`PostCallWearableUpsellBottomSheet`, `com.whatsapp.calling.wearableupsell`), bu da `SilentLinkingVerificationActivity`'yi besler (`android:exported="false"`, sadece dahili, deep link yok). Tetikleyici sadece client-UI'dır: her iki sınıfta da `AlarmManager`/`WorkManager`/server-push giriş noktası bulunamamıştır, ve bunlarda hiçbir yerde `unlink`/`unpair`/"var olan cihaz" mantığı görünmez — bu bir bağlantı kurar, var olanı sessizce kaldırmaz.

`SilentLinkingNativeRegistration`, oluşan identity kaydını taşımak için var olan CRSC v2/v3 yan kanalından (`CompanionRegOverSideChannelV2Manager`/`V3Manager`, §4 ile aynı altyapı) bir kayıt slotu kiralar. Gerçek companion key exchange'i, daha önce belgelenmemiş ayrı bir protobuf ailesidir:

**Shortcake RPC zarf ailesi** (found, smali'den alan isimleri/numaraları, bağımsız olarak Java'ya decompile edilmemiş):

| Sınıf | Rol |
|-------|-----|
| `LX/R9f` | Üst seviye `oneof` zarfı: `protocolVersion`(1), `bootstrapAndHello`(2), `finishAndReady`(3), `peripheralAck`(4), `postCommitProofEnvelope`(5), `readinessRequestEnvelope`(6), `readinessResponseEnvelope`(7), `exactCleanupRequest`(8), `exactCleanupReceipt`(9) |
| `LX/RAN` | Bootstrap&Hello: `linkId`(1), `setupAttemptId`(2), `epochId`(3), `purpose`(4), `hnSignPub`(5), `hnEpoch1EphPub`(6, klasik ECDH ephemeral), `hnMlkemPub`(7, ML-KEM-768 pubkey), `protocolVersion`(8), `selectedCapabilities`(9), `migrationContextHash`(10), `hnDeviceSerial`(11) |
| `LX/RA1` | Signal-ciphertext ile sarmalanmış zarf: `signalCiphertext`(1), `signalMessageType`(2), `peripheralHello`(3), `signalRequestId`(4), `companionAdvFingerprint`(5), `primarySignalPeerFingerprint`(6) — handshake'i companion'ın kendi ADV identity fingerprint'ine bağlar (§5) |
| `LX/RAW` | İkinci `oneof` zarfı, epoch-migrasyon tarafı: `rpcRequest`(1), `rpcResponse`(2), `primaryReady`(3), `peripheralAck`(4), `rotationControl`(5), `requestStatus`(6), `migrationPostCommitProof`(7), `migrationStatusRequest`(8), `migrationStatusResponse`(9), `migrationProbeRequest`(10), `migrationProbeResponse`(11) |
| `LX/RUe` | Enum `PERIPHERAL_PROPS_PLATFORM_{UNKNOWN,IOS,ANDROID}` — peripheral'ın kendi OS'u |

`RAN.hnEpoch1EphPub` (klasik), `RAN.hnMlkemPub` (ML-KEM-768) ile birlikte bir **hibrit klasik-ECDH + kuantum-sonrası key exchange** olduğunu doğrular, sadece PQ değil. Bu, **bu raporda belgelenen ilk kuantum-sonrası kripto mekanizmasıdır**: ML-KEM-768 (FIPS 203 / Kyber-768), native `ShortcakeJni` üzerinden çalışır (liboqs `OQS_KEM_ml_kem_768`, libsignal'ın `KEMPublicKey`/`KEMSecretKey`'i tarafından sarmalanır — ayrı bir geçişte native decompilation ile found, bkz. brain `research/2.26.36.1/shortcake-kem-native.md`). Bu Java tarafı şema, sadece native analizin unknown bıraktığı transcript framing'idir. Handshake'in byte seviyesindeki Responder-Start/Finish'i hâlâ sadece native'dir ve unknown'dur.

**HKDF bağlam etiketleri** (found, `LX/SdB`'deki literal string'ler, KDF = HMAC-SHA256 / HKDF-SHA256, §4.3'teki link-code-wrap KDF'siyle aynı primitif): `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_V1`, `WA_TETHERED_EPOCH1_HN_KEY_POP_V1`, `WA_TETHERED_EPOCH1_PERIPHERAL_HELLO_HASH_V1`, `WA_TETHERED_EPOCH1_PRIMARY_FINISH_V1`, `WA_TETHERED_EPOCH1_WA_KEY_POP_V1`, `WA_TETHERED_EPOCH1_HYBRID_KX_V1`, `WA_TETHERED_LINK_IDENTITY_CONTEXT_V1`. ("HN" = primary/telefon tarafı; projede hiçbir yerde açılmamış, muhtemelen "Host/Home Network".)

**Epoch rotasyon/migrasyon (found string'ler, inferred rol).** `LX/TIR`, kapsamlı bir migrasyon-hata sözlüğü taşır (`"Invalid migration frame version"`, `"Migration epoch mismatch"`, `"Migration shadow serial mismatch"`, `migration_shadow`, vb.), `RAN.epochId` ve `RAW`'ın rotasyon/migrasyon-probe/status/post-commit-proof alanlarıyla birleşik. Birlikte okunduğunda bu, **halihazırda kurulmuş bir tethered link için arka planda key-epoch rotasyon protokolüdür** — `SilentLinkingSessionManager$Session`, Shortcake key'lerini yeni bir `epochId` altında döndürmek için periyodik olarak `SilentLinkingNativeRegistration`'ı yeniden çağırır, bir probe/status/promotion/replay ve "shadow"-kayıt geri alma yoluyla. Bu, found string'ler/alanlar üzerine inferred bir anlatıdır; kaybolmuş klasik bir companion oturumu için bir kurtarma mekanizması değildir ve server tarafından gönderilen bir unlink değildir. Bir rotasyon döngüsünün somut tetikleme koşulu ve `R9f`/`RAW` için kesin wire taşıması (CRSC yan kanal payload'ı mı yoksa özel bir stanza/IQ mu) unknown'dur.

**Baileys/velowa için sıfır önem.** Native `ShortcakeJni` kriptosu ve sadece uygulama içi UI'dan erişilebilen dahili (`exported="false"`) bir activity ardına gizlenmiştir, tamamen WhatsApp'ın kendi giyilebilir/akıllı gözlük companion kategorisine kapsamlıdır. Klasik ADV/CRSC companion eşleştirmeye (§2-§4, üçüncü taraf bir multi-device client'ın uyguladığı şey) dokunmaz ve bunun bir Web/Desktop companion'ı unlink edeceği veya sessizce yeniden bağlayacağı bir mekanizma bulunamamıştır.

#### 9.3b ShortcakeJni native implementasyonu — register tablosu, ML-KEM dispatch ve libsignal PQXDH KEM yeniden kullanımı (native decompilation, 2.26.36.1 build, found)

§9.3'ün JNI method listesini `libwhatsapp.so`'yu (2.26.36.1, Ghidra; found, runtime'da test edilmemiş) decompile etmekten gelen native tarafı bulgularla genişletir.

**Register tablosu ve dispatch:**

| Method | JNI signature | Kayıtlı stub → implementasyon |
|---|---|---|
| `nativeResponderStart` | `([B[B)[B` | `FUN_0060c698` → gerçek implementasyon `FUN_0060a3c4` (Rust) |
| `nativeResponderFinish` | `([B[B[B[B)V` | `FUN_0060c6d4` |
| `nativeMlkem768GenerateKeypair` | `([B[B)V` | `FUN_0060c80c` |
| `nativeMlkem768Encapsulate` / `nativeMlkem768Decapsulate` | — | paylaşılan bir helper üzerinden kayıtlı (ayrı adresler çözülmedi) |

Dördü de `FUN_0060c2d4`'teki `JNI_OnLoad`-tarzı `RegisterNatives` çağrısında kayıtlıdır. `ResponderStart`, girişte iki `byte[]` alır (initiator mesajı + yerel key malzemesi) ve bir `byte[]` (responder mesajı) döndürür; `ResponderFinish`, girişte dört `byte[]` alır ve void döndürür — §9.3'te zaten adlandırılmış 3-mesajlı "Missing Shortcake message 1/3" handshake'iyle tutarlı.

**ML-KEM varyant dispatch'i (found, decompile edilmiş):** KEM encapsulation wrapper'ı, ML-KEM parametre setini public-key uzunluğuna göre seçer:

| Pubkey uzunluğu | Varyant | Ciphertext uzunluğu | Paylaşılan sır |
|---:|---|---:|---|
| 800 B (`0x320`) | ML-KEM-512 | 768 B (`0x300`) | 32 B |
| **1184 B (`0x4a0`)** | **ML-KEM-768** (Shortcake'in kullandığı) | **1088 B (`0x440`)** | 32 B |
| 1568 B (`0x620`) | ML-KEM-1024 | 1568 B (`0x620`) | 32 B |

`== 0x20` kontrol edilen ikinci bir 32 baytlık girdi, encapsulation rastgeleliği/coin'leridir — `OQS_KEM_ml_kem_768_keypair_derand`'ın derand tarzıyla eşleşen deterministik (seed'li) bir encapsulation yolu. Bu boyutlar (ek 1184 / ct 1088 / ss 32) tam olarak FIPS 203 ML-KEM-768'dir, §9.3'ün zaten adlandırdığı varyantı doğrular.

**Özel bir Shortcake KEM kodu yok.** ML-KEM backend'i **liboqs**'tır (`OQS_KEM_ml_kem_{512,768,1024}_{encaps,decaps,keypair,keypair_derand}` sembolleri mevcut — Open Quantum Safe'in FIPS 203 referans implementasyonu), ve `ShortcakeJni.nativeMlkem768Encapsulate/Decapsulate`'in çağırdığı fonksiyon Shortcake'e özel bir wrapper değildir: bu **libsignal'ın kendi PQ-KEM JNI yığınıdır** — `Java_org_whispersystems_libsignal_kem_KEMPublicKey_encapsulateNative` (`@0x0076c660`) ve `Java_org_whispersystems_libsignal_kem_KEMSecretKey_decapsulateNative` (`@0x0076c39c`), libsignal'ın kendi **PQXDH**'si (post-quantum X3DH uzantısı) için kullandığı aynı KEM sınıfı. Shortcake'in tethered-linking KEM handshake'i, ayrı bir WhatsApp tarafından yazılmış ML-KEM binding'i yerine libsignal'ın var olan PQ-KEM primitifini olduğu gibi yeniden kullanır.

**Hâlâ unknown** (Frida gerekir; bu native geçişte çözülmedi): byte seviyesindeki handshake transcript'i — `ResponderStart`/`ResponderFinish`'in wire mesajlarını nasıl çevrelediği ve ML-KEM paylaşılan sırrını oturuma nasıl kattığı, kullanılan AEAD/transport — `FUN_0060a3c4` ve altındaki Rust kodudur, monomorphized ve statik olarak transkribe etmek pratik değildir; bunu kapatmak için `ShortcakeJni.nativeResponderStart/Finish`'in canlı bir hook'u ile gerçek `byte[]` wire bayt'larını dökmek gerekir. Handshake'in hibrit klasik+PQ olup olmadığı, bu sadece-native seviyesinde belirlenememiştir — §9.3a'nın daha sonraki Java tarafı şema bulgusu (`RAN.hnEpoch1EphPub`, `RAN.hnMlkemPub` ile birlikte) bunu protokol-framing seviyesinde yanıtlar — `ResponderStart`/`Finish` içindeki raw byte transcript'i hâlâ açıktır.

### 9.4 Friction / defense mode

`pair-device`, desteklenen challenge'ları reklam eder ve retry'de tamamlanmış olanları döndürür. Primary, defense mode açıkken (`C271211x.A0N()`) ve friction challenge'ı henüz tamamlanmamışken yerel olarak friction gerektirmeye karar verir; bu karar ilk IQ'dan önce verilir (`defense mode friction triggered`). `retry-after-challenges` gönderen server tarafı politika görünür değil (unknown).

### 9.5 Companion'ın client attestation'ı yok

Pair-device payload'ında, companion'ın hangi yazılımı çalıştırdığını kanıtlayan hiçbir şey yoktur: `ref`, `pub-key`, identity key, adv secret ve platform karakteri, QR tarafından kendiliğinden beyan edilir. İmzaların kanıtladığı şey, bu primary hesabın o identity key'i yetkilendirdiğidir. Herhangi bir "resmi client" kontrolü server tarafındadır (465 kararı sadece client tarafında işlenir).

### 9.6 Aynı APK'daki companion-role kodu (kısaca)

| Öğe | Bulgu |
|-----|-------|
| `companion_hello` IQ alt öğeleri | `link_code_pairing_wrapped_companion_ephemeral_pub`, `companion_server_auth_key_pub`, `companion_platform_id`, `companion_platform_display`, `link_code_pairing_nonce`; attr `should_show_push_notification` (found, `C0YS`) |
| kod | `K1T.A00`, 5 rastgele baytın base32'si (4.3) |
| QR'ı döndür | attr `stage` 0/1/2 ve opsiyonel `sentinel`, alt öğe `ref` ile IQ `pair-device-rotate-qr` |
| gelen md IQ'ları | `pair-device`, `pair-success`, `ref`, `companion_reg_refresh`, `integrity` (id'ler 242, 243, 266, 278, 279) |
| `pair-success` içeriği ve companion `pair-device-sign` cevabı | bu build'de izlenmedi: unknown |

---

## 10. Baileys (`baron-baileys-v2`)

Yerel kaynakla karşılaştırıldı; sadece her iki tarafta da kontrol edilen eşleşmeler ve bir fark.

| Öğe | APK 2.26.41.6 | `baron-baileys-v2` | Sonuç |
|-----|---------------|---------------------|-------|
| QR payload | `ref,noisePub,identityPub,advSecret[,platform]` | `[ref, noiseKeyB64, identityKeyB64, advB64].join(',')` (`socket.js`) | eşleşiyor (4 alan) |
| Pair-code türetmesi | PBKDF2-SHA256 131072 iterasyon, alfabe `123456789ABCDEFGHJKLMNPQRSTVWXYZ` | `iterations: 2 << 16`, aynı alfabe (`crypto.js`, `generics.js`) | eşleşiyor |
| Key bundle | `[salt32 ‖ nonce12 ‖ GCM]`, info `link_code_pairing_key_bundle_encryption_key`, düz metin identity ‖ identity ‖ rastgele32 | aynı düzen (`messages-recv.js`) | eşleşiyor |
| adv secret | HKDF(sıfır salt, `eph ‖ DH(identity) ‖ rastgele`, info `adv_secret`) | `hkdf(identityPayload, 32, {info:'adv_secret'})` | eşleşiyor |
| HMAC wrapper | HMAC-SHA256(adv secret, [hosted için 06 05 ‖] ADVSignedDeviceIdentity bayt'ları) | aynı (`validate-connection.js`) | eşleşiyor |
| Account / device signature mesajları | `06 00 ‖ details ‖ companionIdentity`; `06 01 ‖ details ‖ companionIdentity ‖ accountSignatureKey` | aynı | eşleşiyor |
| Hosted key-index-list öneki | doğrulayıcı ve imzalayıcı her liste için `06 02` kullanır; `06 07` non-E2EE attestation önekidir | `WA_ADV_HOSTED_KEY_INDEX_LIST_SIG_PREFIX = [6, 7]`, `accountType == HOSTED` olduğunda kullanılır (`chats.js`) | **farklı**; hosted akış bu consumer build tarafından çalıştırılmaz, bu yüzden farkın etkisi unknown |

Hiçbir "neden başarısız olur" iddiası yapılmamaktadır: eşleşen satırları izleyen bir Baileys companion'ı, primary'nin burada parse ettiğiyle tutarlıdır; server tarafından kabul edilmesi statik olarak doğrulanabilir değildir.

---

## 11. Eksiksiz akışlar

### 11.1 QR akışı

```
[Companion]  shows QR  https://wa.me/settings/linked_devices#ref,noisePub,identityPub,advSecret[,platform]
     │
     ▼
[Primary]    scan → C45741Jxy.A02 → C45423Jrn → C44423JaU
     │       checks: -9 / -13 / -17 / -8 / -10 ; defense mode → challenges (-20)
     │       incrementCurrentKeyIndex ; ts = C24270w6.A00()
     │       details  = ADVDeviceIdentity{rawId, ts, keyIndex, accountType, deviceType}
     │       accSig   = Curve25519.sign(P.priv, 06 00 ‖ details ‖ companionIdentity)
     │       signed   = ADVSignedDeviceIdentity{details, P.pub, accSig}
     │       wrapper  = ADVSignedDeviceIdentityHMAC{signed, HMAC-SHA256(advSecret, signed)}
     │       list     = ADVSignedKeyIndexList (sig 06 02)
     │       K        = HKDF(salt = noisePub, IKM = advSecret, "Canonical Ent Companion Nonce Encrypt")
     ▼
iq set xmlns=md  <pair-device> ref, pub-key, device-identity, key-index-list ts, client-props, pem, … </pair-device>
     │
     ▼
[WA Server]   (not observed) validates, creates device jid, sends pair-device / pair-success to the companion
     │
     ▼
Result to primary: <device jid/> <companion-props/>   (or retry-ts / retry-after-challenges / retry-with-method / error 465, 496, …)
     │
     ▼
[Primary]    store CJY record, adv_timestamp_sec = list ts, start history sync
     │
     ▼
[Server → Primary]  notification devices add{device_hash, device…, key-index-list ts}  → SyncDeviceNotificationRunnable → verify (5.5)
```

### 11.2 Pair-code akışı

```
[Companion]  iq link_code_companion_reg stage=companion_hello
     │         wrapped_ephemeral = salt32 ‖ iv16 ‖ AES-CTR(PBKDF2(code, salt), ephPub)
     ▼
[WA Server]  → notification stage=companion_hello  → [Primary] C10J (id 252)
     │                                               store hello (ttl ≤ 360 s), push notification
     │                                               user types 8-char code
     ▼
[Primary]    unwrap companion eph pub ; make own eph pair ; eph = X25519(...)
     │         iq link_code_companion_reg stage=primary_hello
     │             wrapped_primary_ephemeral_pub, primary_identity_pub, link_code_pairing_ref
     ▼
[Companion]  eph = X25519(...) ; bundle = salt32 ‖ nonce12 ‖ GCM(HKDF(eph, salt), companionId ‖ primaryId ‖ random32)
     │         iq stage=companion_finish
     ▼
[WA Server]  → notification stage=companion_finish → [Primary] KYB
     │            decrypt, check both identities, advSecret = HKDF0(eph ‖ DH(id) ‖ random, "adv_secret")
     ▼
[Primary]    pair-device IQ (same as 11.1, pub-key = companion_server_auth_key_pub)
     ▼
(11.1 continues)
```

### 11.3 Unlink

```
[Primary UI / auto trigger]
     │   remove-companion-device jid=… reason=…     (or all="true")
     ▼
iq set xmlns=md  →  [WA Server]  →  result (optional coex_token)
     │
     ▼
[Primary]   remove local record, new key-index-list on next update (iq key-index-list ts)
[Server → other devices]  notification devices remove{…}
```
