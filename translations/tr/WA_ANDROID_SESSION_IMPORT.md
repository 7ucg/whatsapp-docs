<!-- src-sha1: 304f436a9863f0d3eb75930acfdc537e40e9cee7 -->
# WhatsApp Android Oturum İçe Aktarma — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** `keystore.xml` Noise statik-anahtar depolaması (iki koruma varyantı), şifre tabanlı çözme algoritması, `axolotl.db` Signal-durum düzeni, Android veri kökünden birincil-cihaz kimlik doğrulama durumuna tam alan eşlemesi, birincil-giriş kimlik doğrulama modeli ve 2.27.2.2'ye kadar neyin değişip neyin değişmediği

---

## 1. Genel Bakış

WhatsApp Android'in kendi hesap-oturum materyali — Noise statik anahtar çifti, Signal kimlik/ön-anahtarları (prekeys), kayıt verisi — tamamen uygulamanın özel veri kökünde (`/data/data/com.whatsapp/`) yaşar, sunucu-tarafı bir sır arkasında değil. Bu rapor, statik analizden yola çıkarak neyin, hangi formatta saklandığını ve bir `found`-seviyeli okuyucunun (o veri köküne erişimi olan biri) her değeri nasıl yeniden oluşturduğunu belgeler; bunu `WA_LOCAL_STORAGE.md` §5.1 gerçek bir cihaza karşı canlı olarak ilk doğrulayan bölümdür. Buradaki kapsam **depolama/kripto mekanizması ve alan eşlemesi**dir, başkasının hesabı üzerinde işlem yapma kılavuzu değildir — tüm kanıtlar cihaz sahibinin kendi veri köküne aittir.

| Entity | Role | Where |
|---|---|---|
| Noise statik anahtar çifti (`noiseKey`) | istemciyi Noise XX el sıkışması sırasında sohbet sunucusuna kimliklendirir ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) | `shared_prefs/keystore.xml` |
| Signal kimlik anahtarı, registration id | libsignal hesap kimliği | `databases/axolotl.db`, `identities` satırı `recipient_id=-1` |
| Signed prekey | libsignal `SignedPreKeyRecordStructure` | `databases/axolotl.db`, `signed_prekeys` |
| Oturumlar / tek kullanımlık prekey'ler / sender key'ler | Eşler ve gruplarla E2E ratchet durumu | `databases/axolotl.db` |
| Kayıt kimliği (numara, LID, yönlendirme) | sunucu tarafı adresleme | `files/me`, `shared_prefs/*light.xml`, prefs `routing_info` |

Bu, **bağlı cihaz eşleştirme**den ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) ayrı bir konudur: eşleştirme, QR/kod ve `account`/`advSecretKey` ADV kimliği üzerinden *yeni* bir companion cihazı donatır. Bu rapor, *mevcut* ana (primary) cihazın zaten kayıtlı olan kendi materyalini doğrudan diskten okumayı kapsar — eşleştirme el sıkışması söz konusu değildir.

> **Risk notu** (research archive'in `tested` yazısından taşındı, `found`-seviyeli sonuç etkilenmez): bu materyali Android olmayan bir istemciye sanki birincil bir cihazmış gibi sunmak, WhatsApp'ın kötüye-kullanım-karşıtı sezgisellerinin yakalamak üzere kurulduğu örüntüdür ([WA_CLIENT_INTEGRITY.md](WA_CLIENT_INTEGRITY.md), [WA_CLIENT_MOD_DETECTION.md](WA_CLIENT_MOD_DETECTION.md)); gerçekçi sonuç o numaranın banlanması veya zorla çıkış yaptırılmasıdır. Bu rapor mekanizmayı bulunduğu haliyle anlatır, onaylanmış bir iş akışı olarak değil.

---

## 2. `keystore.xml`: iki Noise statik-anahtar koruma varyantı

`found`, her iki build de analiz edildi (2.26.36.1 taban alınarak, 2.27.2.2'de yeniden doğrulandı — §10).

| Pref key | Array type | Backing class (2.27.2.2) | Backing class (older builds) | Protection | Offline-readable |
|---|---|---|---|---|---|
| `client_static_keypair_enc` | `0` | — (değişmeyen yol) | `C40291k6` | AES/GCM, anahtar **AndroidKeyStore**'da tutulur (`aes_auth_key` alias, TEE'ye bağlı) | hayır — cihaz üzerinde çıkarma gerekir (root + Keystore/Frida hook) |
| `client_static_keypair_pwd_enc` | `2` | `X/18W` (ayrıştırır), `X/18c` (kripto), `X/18b` (orkestre eder) | `C18270m9` / `C18240m6` → `C18260m8` | şifre tabanlı (PBKDF2 + AES-OFB, cihazdan bağımsız) | **evet** |
| `can_user_android_key_store` | boolean | `X/18W` | — | iki varyanttan hangisinin aktif olduğunu seçer | — |

`can_user_android_key_store=false` ⇒ PWD varyantı kullanımdadır ve anahtar, veri kökünün soğuk bir kopyasından tek başına çevrimdışı çözülebilir; `true` ⇒ anahtar TEE'den asla çıkmaz ve bu yöntem uygulanmaz.

---

## 3. PWD-varyantı çözme algoritması

`found` (statik çıkarım, her iki build); algoritma ve bayt düzeni ayrıca 2.26.36.1'de canlı, kayıtlı bir hesabın kendi veri köküne karşı [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state)'de `tested` olarak doğrulandı — tam işlenmiş çıkarım ve kendiliğinden-tutarlılık kanıtı (X25519 round-trip + Curve25519 clamp kontrolü) için o bölüme bakın; değerler burada tekrarlanmıyor.

### 3.1 JSON dizi formatı

`client_static_keypair_pwd_enc`, bir JSON dizisi tutar `[version, ciphertext, iv, salt, suffix]`:

| Index | Field | Content | Length |
|---|---|---|---|
| `[0]` | version | literal `2` | — |
| `[1]` | ciphertext | AES-OFB çıktısı | 64 B |
| `[2]` | iv | OFB IV | 16 B |
| `[3]` | salt | PBKDF2 salt | 4 B |
| `[4]` | password suffix | ham base64 dizgisi olarak tutulur, **çözülmez (decode edilmez)** | 22 karakter |

### 3.2 KDF ve şifreleme

```
password      = <app-fixed prefix string> + array[4]      # concatenation, then UTF-8 encode
key           = PBKDF2(HMAC-SHA1, UTF8(password), salt=array[3], iterations=16, dkLen=16 bytes)
plaintext(64) = AES-128/OFB/NoPadding(key, iv=array[2]).decrypt(array[1])
noiseKey      = { private: plaintext[0:32], public: plaintext[32:64] }   # libsignal keypair split
```

Uygulamaya sabit şifre öneki, APK içinde her karakter `0x12` (18) ile XOR'lanmış ham bir dizgi olarak obfuscate edilmiştir. Her APK sürümü için sahip sınıfın ham dizgi sabitinden yeniden çıkarılmalıdır — 2.27.2.2 sahip sınıfı için §10'a bakın.

---

## 4. Alan eşlemesi: Android veri kökü → birincil-cihaz kimlik doğrulama durumu

Aksi belirtilmedikçe `found`; canlı, alan-alan göç (`session`/`pre-key` dönüşümü dahil) 2.26.36.1'de [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state)'de `tested` edildi.

| Target field | Android source | Format / note |
|---|---|---|
| `noiseKey` `{private, public}` | `keystore.xml` → §3'e göre çöz | 32+32 B, private önceden clamp edilmiş |
| `signedIdentityKey` `{private, public}` | `axolotl.db` `identities WHERE recipient_id=-1` | `public_key` 33 B (`0x05` prefix, 32 B'a indirgenir), `private_key` 32 B |
| `registrationId` | `axolotl.db` `identities.registration_id` | tamsayı |
| `signedPreKey` `{keyPair, signature, keyId}` | `axolotl.db` `signed_prekeys.record` | libsignal protobuf, §5 |
| hesap id / LID / ülke kodu | `files/me`, `shared_prefs/*light.xml` | sunucu-adresleme tanımlayıcıları |
| `routingInfo` | prefs `routing_info` (base64) | opak blob, ≤256 B ([WA_NOISE_TRANSPORT.md §3.1](WA_NOISE_TRANSPORT.md)) |
| server-static (el sıkışma varsayılanı) | prefs `server_static_public` | bu cihazın en son gördüğü güncel sunucu statik Noise anahtarı |
| `registered` bayrağı | yok | içe aktarmada true olarak ayarlanır — kendisi saklanan bir alan değildir |
| `account` (ADV imzalı cihaz kimliği), `advSecretKey` | yok | birincil girişte **gerekli değildir** — §7 |

`files/key` (158 B, Java-serileştirilmiş), `msgstore.db`/`wa.db` crypt15 yedekleri için yerel yedek-şifreleme anahtarıdır ([WA_LOCAL_STORAGE.md §7](WA_LOCAL_STORAGE.md)) — girişle ilgisizdir, bu eşlemenin parçası değildir.

---

## 5. `signed_prekeys.record`: `SignedPreKeyRecordStructure`

`found` (alan numaraları/tipleri); bayt düzeninin kendisi **libsignal**'e ait bir protobuf'tur, WA `.proto` çıkarma hattının ([WA_RE_METHODOLOGY.md](WA_RE_METHODOLOGY.md)) parçası değildir ve 2.27.2.2 proto diff'i tarafından kapsanmaz — 2.27.2.2'de düzen yeniden kontrolü `unknown`'dır (§13).

| Field | # | Type | Content |
|---|---|---|---|
| id | 1 | uint32 | prekey id |
| publicKey | 2 | bytes(33) | `0x05` prefix + 32 B public key |
| privateKey | 3 | bytes(32) | private key |
| signature | 4 | bytes(64) | 33 baytlık public-key formunun identity key tarafından imzası |
| timestamp | 5 | fixed64 (LE) | milisaniye |

---

## 6. Signal E2E durum göçü (`axolotl.db` → session store)

2.26.36.1'de `tested` (13 oturum + 2405 prekey'in canlı göçü, tümü açık oturumlar olarak yeniden yüklendi — bu satırların geldiği şema için [WA_LOCAL_STORAGE.md §5](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state)).

| `axolotl.db` table | Target store entry | Format | Migration status |
|---|---|---|---|
| `sessions` | `session`, id = `<user>[_<domainType>].<device>` | serileştirilmiş bir libsignal `SessionRecord` ile bayt-bayt aynı | doğrudan kopya |
| `prekeys` (`key_type=0`) | `pre-key`, id = `keyId` | protobuf → `{private(32), public(32, 0x05 çıkarılır)}` | doğrudan, unwrap ile |
| `sender_keys` | `sender-key` | hedef store'lar tipik olarak `JSON(SenderKeyRecord.serialize())` ister, `axolotl.db`'nin tuttuğu ham libsignal kaydını değil | test edilen çalıştırmada **göçürülmedi** — grup oturumları bunun yerine SKDM dağıtımı üzerinden yeniden iyileşir |
| `identities` (peer rows) | — | trust-on-first-use; içe aktarılması gereken açık bir "trusted" bayrağı yok | gerekli değil |

Adres eşlemesi: `recipient_account_type` `0` = PN (`@s.whatsapp.net`, domain type 0), `1` = LID (`@lid`, domain type 1); bir Signal protokol adresi `<user>[_<domainType>]` ve `.{device}` olarak oluşturulur.

---

## 7. Birincil giriş ne `account` ne de `advSecretKey` gerektirir

`found` (Android tarafı, çapraz referansla): ADV imzalı-cihaz-kimliği doğrulama yolu (`configureSuccessfulPairing`-tarzı mantık) yalnızca **companion eşleştirmeye** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) aittir; bu, birincil kimlik doğrulamadan ayrı bir kod yoludur. Birincil bir cihaz, yalnızca `ClientPayload` içindeki kayıtlı telefon numarasıyla birlikte **`noiseKey` kullanan Noise XX el sıkışması** ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) üzerinden kimlik doğrular. El sıkışmanın ihtiyaç duyduğu her alan, §4'e göre tek başına veri kökünden türetilebilir — sunucu tarafı companion durumunun yeniden oluşturulması gerekmez.

Harici (WhatsApp olmayan) mobil tarzı bir istemcinin giriş payload oluşturucusunun hiçbir `account`/`advSecretKey` alanı göndermediği yönündeki özel iddia, WhatsApp APK'sının dışındaki kodla ilgilidir ve burada **yeniden doğrulanmamıştır** — seviye `unknown`, bu deponun statik-analiz kapsamının dışında (§13).

---

## 8. İçe aktarma öncesi kontrol listesi (taze veri-kökü dump'ı)

Operasyonel olarak ilgili, `found`/prosedürel — bir cihaz sahibinin kendi taze dump'ına uygulanır, üçüncü bir tarafınkine değil:

1. **Hangi keystore varyantı?** `client_static_keypair_pwd_enc` mevcut + `can_user_android_key_store=false` → §3 uygulanır. Yalnızca `client_static_keypair_enc` + `can_user_android_key_store=true` → anahtar TEE'ye bağlıdır, soğuk bir dump'tan çözülemez.
2. **APK sürümü eşleşiyor mu?** Şifre-öneki sabiti (§3.2) her build'de belirli bir sınıfa aittir; dump'ı alınan cihazın yüklü sürümüyle eşleşen APK'den yeniden çıkarın, alakasız bir build'den değil.
3. **Her değeri canlı olarak yeniden okuyun** — ciphertext/IV/salt/suffix, identity, registration id, prekey, routing info hepsi hesap başına/cihaz başınadır; hiçbiri sabit değer değildir.

---

## 9. Operasyonel notlar

- `w:auth:key`, Noise statik anahtarı için Android pref/rotasyon etiketidir (`AuthKeyRotationManager`-tarzı rotasyon). WhatsApp bu anahtarı döndürür; bir içe aktarma her zaman **güncel** `client_static_keypair_pwd_enc`'i okumalıdır, eskimiş bir kopyayı değil.
- `msgstore.db`/`wa.db` (sohbet geçmişi/kişiler) giriş veya E2E-oturum sürekliliği için gerekli değildir — opsiyonel, ayrı bir içe aktarma.
- `advSecretKey`/`account` yalnızca içe aktarılan kimliğin kendisinin **companion eşlemesi** yapması gerekiyorsa önemlidir; bu, sade birincil işlemin dışındadır.

---

## 10. 2.27.2.2 yeniden doğrulaması

İşaretlenmedikçe `found`. Yerel 2.27.2.2 apktool ağaçlarına karşı dizgi/davranışla yeniden kontrol edildi (sınıf adları her build'de döner; 2.26.36.1-dönemi id'leri `C18240m6`/`C18260m8`/`C18270m9`/`C0UI` artık 2.27.2.2'de mevcut değil). 2.27.2.2 proto diff'inde (37 değişen / 16 eşleşmeyen) veya GraphQL/MEX doc_id diff'inde ilgili bir giriş yok — bu konunun ilişkili `doc_id`'leri yoktur (bu, yerel cihaz-üstü kriptodur, bir GraphQL/MEX yüzeyi değil; karşılaştırma için [WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)).

| Claim | Verdict | Tier | 2.27.2.2 class (old id) |
|---|---|---|---|
| Pref anahtarları `client_static_keypair_pwd_enc` / `_enc` / `can_user_android_key_store` hâlâ mevcut | doğrulandı | `found` | `X/18W` |
| AndroidKeyStore varyantı hâlâ `aes_auth_key` olarak alias'lı | doğrulandı | `found` | `X/18W` |
| JSON dizi formatı `[version, ct, iv, salt, suffix]`, `version==2` üzerinden dispatch | doğrulandı, aynı indeks mantığı | `found` | `X/1iW` (eski: `C18260m8`) |
| PBKDF2 `HmacSHA1And8BIT`, 16 iterasyon, 128-bit anahtar | doğrulandı | `found` | `X/18c` (eski: `C18260m8` içinde satır içi) |
| Şifreleme AES/OFB/NoPadding, 16 B IV, 4 B salt | doğrulandı | `found` | `X/18c` |
| Şifre = sabit uygulama öneki + array[4] (çözülmemiş base64 suffix) | doğrulandı | `found` | `X/18b` → `X/18c` |
| Uygulama şifre-öneki **ham baytları değişmedi** 2.26.36.1 → 2.27.2.2 arasında (yalnızca sahip sınıf yeniden adlandırıldı, `X/0UI.A0X` → `LX/0qC;->A0Y`) | doğrulandı; bu özel önek için genel "önek sürüm başına döner" varsayımını daraltır | `found` | `LX/0qC;->A0Y` (eski: `X/0UI.A0X`) |
| XOR-18 dizgi deobfuscation yardımcı fonksiyonu korundu | doğrulandı | `found` | `X/0qC.A00` |
| PWD-çözme orkestrasyonu korundu, sınıf yeniden adlandırıldı | doğrulandı | `found` | `X/18c.A02` (eski: `C18270m9.A02`) |
| `w:auth:key` rotasyon etiketi hâlâ mevcut | doğrulandı | `found` | `X/1TK` |
| `axolotl.db`'yle ilgili dizgiler (`signed_prekeys`, `identities`, `sender_keys`, `routing_info`, `server_static_public`) hâlâ referans ediliyor | doğrulandı | `found` | `JniBridge` + birkaç `X/*` |
| `SignedPreKeyRecordStructure` alan düzeni (§5) değişmedi | bağımsız olarak yeniden kontrol edilmedi | `unknown`/`inferred` | — libsignal'e ait protobuf, WA proto diff'inin dışında |
| WhatsApp olmayan giriş-payload oluşturucusu `account`/`advSecretKey` göndermiyor (§7) | yeniden kontrol edilmedi, depo kapsamı dışında | `unknown` | — harici kod, APK'nin parçası değil |

---

## 11. Temel ayrımlar

| This topic | Not to be confused with |
|---|---|
| Birincil bir cihazın *zaten verilmiş kendi* statik anahtar/Signal durumunu diskten okumak | **Bağlı cihaz eşleştirme** ([WA_LINKED_DEVICE_PAIRING.md](WA_LINKED_DEVICE_PAIRING.md)) — QR/eşleştirme-kodu ve ADV kimlik alışverişi üzerinden *yeni* bir companion donatmak |
| `noiseKey` = her el sıkışmada kullanılan Noise **statik** anahtar çifti | bağlantı başına üretilen **ephemeral** Noise XX el sıkışma anahtarları ([WA_NOISE_TRANSPORT.md](WA_NOISE_TRANSPORT.md)) |
| `keystore.xml` şifre tabanlı (type-2) yerel-kripto anahtar sarmalaması | [WA_ACCOUNT_SECURITY.md](WA_ACCOUNT_SECURITY.md)'deki sunucu tarafı **hesap şifresi / OPAQUE** girişi (`#PWD_WA`) — ilgisiz kimlik bilgisi, aynı depo alanı |
| `files/key` (`msgstore.db`/`wa.db` için yerel yedek-şifreleme anahtarı) | Noise statik anahtarı — farklı amaç, farklı dosya, giriş için gerekli değil |

---

## 12. Notlar / sınırlar

- Buradaki tüm analiz statiktir (APK/smali/dizgi incelemesi); bu raporun **canlı** bir testten aldığı tek öğeler §3, §4 ve §6'da açıkça `tested` olarak işaretlenenlerdir, hepsi WhatsApp **2.26.36.1** kapsamındadır ve [WA_LOCAL_STORAGE.md §5.1](WA_LOCAL_STORAGE.md#5-axolotldb-signal-state)'de (canlı kanıtla birlikte) tam olarak belgelenmiştir — o bölümü tekrarlamamak için burada yinelenmemiştir.
- Research archive'in işlenmiş örneğindeki gerçek oturum değerleri (anahtarlar, telefon numarası, LID, registration id, routing-info baytları) bu raporda kasıtlı olarak **tekrarlanmamıştır** (depo politikası gereği: gerçek hesap verisi yok).
- `SignedPreKeyRecordStructure`'ın tam alan düzeni (§5) 2.27.2.2'de `unknown`/`inferred`dir — bu, bu deponun WA `.proto` çıkarmasının ve 2.27.2.2 proto diff'inin dışında, libsignal-dahili bir protobuf'tur; bu geçişte bağımsız olarak yeniden doğrulanmamıştır.
- §7'deki, harici, WhatsApp olmayan bir istemcinin giriş-payload içeriğiyle ilgili iddia burada `unknown`dur — WhatsApp APK'sinin dışındaki kodu tanımlar ve bu deponun statik-analiz kapsamının dışındadır; yalnızca research archive kanıtının `account`/`advSecretKey`'in neden birincil girişi engellemediğini açıklamak için buna atıfta bulunması nedeniyle dahil edilmiştir.
- AndroidKeyStore'a bağlı varyant (`client_static_keypair_enc`, §2) daha fazla analiz edilmemiştir — TEE'ye bağlı bir anahtarı çıkarmak, statik APK analizinin dışında, cihaz üzerinde/root seviyesinde araçlar gerektirir.
- Bu konuya hiçbir GraphQL/MEX `doc_id`'si uygulanmaz ([WA_GRAPHQL_MEX_IDS.md](WA_GRAPHQL_MEX_IDS.md)'nin 2.27.2.2 kataloğuna karşı doğrulandı) — mekanizma tamamen yerel cihaz-üstü kripto ve SQLite depolamadır, bir wire/GraphQL yüzeyi değil.
- Bu geçişte yeniden doğrulanmadı: uygulama şifre-öneki sabitinin *konumunun* (§10'da değişmediği doğrulanan bayt değerinin aksine) 2.27.2.2'nin ötesindeki sonraki build'lerde kararlı kalıp kalmadığı — research archive yönlendirmesi, onu her zaman hedef sürüme göre yeniden çıkarmaktır.
