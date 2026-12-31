<!-- src-sha1: 6dda55a1480a1ef38d40b7d1c70b9396be87acfb -->
# WhatsApp Payments: UPI, NPCI OTP Kuralları ve Common Library — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** NPCI Common Library (CL) asset seti (`version*.properties`, `validation.properties`, `cl-messages_en_us.properties`, `cl-app`/`cl-util`), base64 parçalı alan şablonları ve bunların çözümü, sabit kodlu `salt` oluşturucu, `credType` numaralandırmaları ve CL hata kodları, kimlik bilgisi/challenge blok formatları, OTP otomatik okuma kural seti (`npci_otp_rules.json`, her iki nesil) ve tüketicileri, sürüme göre evrim (2.26.34.4 → 2.26.49.6 → 2.27.2.2), Business build içeriği

---

## 1. Genel bakış

Hindistan UPI PIN girişi ve banka kimlik bilgisi işleme, `org.npci.upi.security.*` altındaki gömülü, NPCI'ye ait bir kütüphaneye ("CL") devredilmiştir. Bu rapor CL'nin **veri asset'lerini** ve CL'nin tükettiği ve ürettiği **kimlik bilgisi/OTP blok formatlarını** kapsar. Daha geniş ödeme özelliği (proto mesajları, raylar, GraphQL operasyonları, AIDL mimarisi, cihaz bağlama kriptosu, flag'ler) `WA_PAYMENTS.md` içindedir (bölüm 3, 6, 10); bu rapor yalnızca o raporda olmayanı ekler ve onu tekrarlamaz. `Upi*` operasyonlarının GraphQL doc_id'leri `WA_GRAPHQL_MEX_IDS.md` içindedir.

| Parça | Nerede (2.27.2.2) | Rol | Seviye |
|---|---|---|---|
| Alan şablonları | `assets/version.properties` (14 anahtar), `assets/version_cl_1.5.properties` (10 anahtar) | `{[field]\|[field]\|...}` mesaj şablonlarının base64 parçaları | `found` (çözüm), seçim mantığı `unknown` |
| Girdi doğrulama | `assets/validation.properties` | 3 canlı regex + yorum satırı halinde daha zengin sınıflandırma | `found` |
| String paketi | `assets/cl-messages_en_us.properties` (2083 B) | 7 payinfo etiketi, 3 doğrulama mesajı, `l05`–`l32` hata metni | `found` |
| Boş taslaklar | `assets/cl-app.properties` (0 B), `assets/cl-util.properties` (4 boş anahtar) | yer tutucular | `found` |
| OTP kuralları | `assets/npci/npci_otp_rules.json` (636 B, 7 kural) | SMS gönderen/tetikleyici/OTP regex seti | `found` |
| Eski nesil | `assets/cl18/*` (yukarıdakilerin hepsinin eski kopyaları + 5 kurallı OTP dosyası) | eski CL nesli, tüketici aynası `com.whatsapp.npci.cl18.*` | `found` |
| Yükleyici | `org.npci.upi.security.pinactivitycomponent.OooOOOO` | `cl-app`, `validation`, `version` `.properties` ve `cl-messages_` + locale okur | `found` |
| Salt oluşturucu | `...pinactivitycomponent.o0000O00` | ödeme alanlarını `salt` paket JSON'undan `\|` ile birleştirir | `found` (yapı) |
| Challenge oluşturucu | `...pinactivitycomponent.o000000O` | `2.3-v1.8\|`, `2.3.lite-v1.8\|`, `2.4.token-v1.9_v1\|` önekli blob'lar | `found` (önekler) |
| PIN/OTP arayüzü | `...pinactivitycomponent.GetCredential` | kimlik bilgisi JSON'u oluşturur, OTP tipini önbelleğe alır | `found` |
| OTP tüketicisi | `...pinactivitycomponent.o000O0O0` | OTP kurallarını uygular | `found` |

Obfuscate edilmiş sınıf id'leri, etiketlenmedikçe 2.27.2.2'dir. Eski build'lerden gelen research archive kanıtı etiketlidir (2.26.34.4 ham asset'leri, 2.26.49.6 yeniden doğrulama). Tüm analiz statiktir (asset okumaları, smali string'leri); ağ üzerinde hiçbir şey yakalanmadı veya çalıştırılmadı. Ödeme akışının çalışma zamanında üst düzey nesle mi yoksa `cl18` nesline mi bağlandığı `unknown`.

---

## 2. Build başına asset envanteri

### 2.1 Consumer 2.27.2.2 (`found`)

| Dosya | Üst düzey | `cl18/` | Notlar |
|---|---|---|---|
| `cl-app.properties` | 0 B | 0 B | boş |
| `cl-util.properties` | 11 B (`1`–`4` anahtarları, boş değerler) | 14 B | içerik yok |
| `validation.properties` | 570 B | 585 B (CRLF) | ikisi de 2.26.34.4 araştırma kopyasıyla içerik olarak aynı (CR'ler temizlenmiş diff boş) |
| `version.properties` | 1014 B, **14 anahtar** | 624 B, 10 anahtar | 1–10 anahtarları nesiller arasında aynı (`cl18`'de sondaki satır sonu yok); 11–14 anahtarları yalnızca üst düzeyde |
| `version_cl_1.5.properties` | 577 B, 10 anahtar | yok | `version.properties`'ten yalnızca `4` anahtarında farklı |
| `cl-messages_en_us.properties` | 2083 B | 2041 B | yalnızca `l30` satırı farklı (6 vs 15 `credType` değeri) |
| `npci/npci_otp_rules.json` | 636 B, 7 kural | 490 B, 5 kural | bölüm 8 |

### 2.2 Business 2.27.2.2 (`found`)

| Kontrol | Sonuç |
|---|---|
| `assets/` içindeki CL asset'leri | yalnızca `version_cl_1.5.properties` (consumer dosyasıyla bayt bayt aynı) |
| `validation.properties`, `cl-messages`, `cl18/`, `npci/` | yok |
| `org/npci` smali referansı | yok |
| 2.26.49.6 Business durumu | kontrol edilmedi (`unknown`) |

Dolayısıyla Business bu build'de CL çalışma zamanı taşımaz; Hindistan UPI kodu ayrı `payments.indiaupi.smb.*` paketidir (bkz. `WA_PAYMENTS.md` bölüm 3).

---

## 3. `version.properties`: parça şablonları

### 3.1 Başlık (`found`, 2.26.34.4 ve 2.27.2.2 aynı)

```
# Created By - Abhishek Shaw
# This will add salt to the message vaes on the ordering as per version number
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[txnAmount]|[randomNumber]
#1.0=[txnId]|[commonLibraryVersion]|[componentMessage]|[deviceId]|[appId]
# Changed Number 4
```

Yorum satırı haline getirilmiş iki `1.0=` satırı, kodlanmış payload ile artık uyuşmayan eski bir alan sırasını (`commonLibraryVersion`, `componentMessage`, `randomNumber`) tarif eder; "Changed Number 4" notu, payload'un yorumlar yazıldıktan sonra düzenlendiğiyle tutarlıdır (`inferred`). "Common Library" açılımı, `[commonLibraryVersion]` sabitinden ve `CLRemoteService`/`cl-` adlandırmasından `inferred`'dir; hiçbir string bunu açıkça yazmaz.

### 3.2 1–10 anahtarları: tek bir base64 string'inin offset dilimleri (`found`, 2.27.2.2'de yeniden üretildi)

1–10 anahtarları sıralı parçalar değildir. Her biri, aşağıdaki şablonun base64'ünün belirtilen offset'lerdeki tam bir alt string'idir (10/10 eşleşir, 2.27.2.2 dosyasına karşı bir script ile kontrol edildi; 2.26.34.4 araştırma çözümüyle aynı offset'ler):

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[credType]}
```

| Anahtar | base64 içindeki offset | Tek başına çözüm (2.26.34.4 araştırması) |
|---|---|---|
| 1 | 0 | `{[txnAmount]\|[txnId]\|[payer` |
| 2 | 58 | geçerli UTF-8 değil |
| 3 | 33 | geçerli UTF-8 değil |
| 4 | 85 | geçerli UTF-8 değil (`...[deviceId]\|[credType]}` kuyruğu) |
| 5 | 39 | uzunluk hatası |
| 6 | 76 | `ileNumber]\|[dev` |
| 7 | 36 | `Addr]\|[payeeAddr` |
| 8 | 15 | uzunluk hatası |
| 9 | 49 | uzunluk hatası |
| 10 | 5 | uzunluk hatası |

1→10 anahtarlarını birleştirmek string'i yeniden oluşturmaz (temiz metin ikili veriyle iç içe, `found` negatif sonuç). Çalışma zamanında hangi dilimlerin ve hangi sırayla seçildiği `unknown`: `OooOOOO` yükleyicisi yalnızca `Properties.getProperty` çağrısına kadar okundu, parça tüketicisi izlenmedi.

### 3.3 11–14 anahtarları (`found`)

| Anahtar | İçerik | Çözüm durumu |
|---|---|---|
| 11 | `mVyXXxbZGV2aWNlSWRdfFtlUnVwZWVXYW` | eRupee varyant şablonunun dilimi, offset 85 |
| 12 | `xsZXRBZGRyZXNzXXxbY3JlZFR5cGVdfQ` | aynı şablonun dilimi, offset 118 (11. anahtarın bittiği yerden başlar) |
| 13 | tam base64, dolgulu | `{[txnId]\|[txnAmount]\|[appId]\|[deviceId]\|[mobileNumber]\|[credType]\|[payeeAddr]\|[payerAddr]\|[purposeCode]\|[initiationMode]\|[txnTimestamp]}` |
| 14 | tam base64, dolgusuz | `{[txnAmount]\|[txnId]\|[payerAddr]\|[payeeAddr]\|[appId]\|[mobileNumber]\|[deviceId]\|[credType]\|[txnTimestamp]}` |

11 + 12 anahtarları birleştirildiğinde (4 karakterlik sınıra ulaşmak için başa bir sahte karakterle) `er]|[deviceId]|[eRupeeWalletAddress]|[credType]}` olarak çözülür (`found`). Bunlar, `[credType]`'tan önce `[eRupeeWalletAddress]` eklenmiş 8 alanlı şablonun dilimleridir; offset'ler `{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]|[eRupeeWalletAddress]|[credType]}` ile eşleşir (tam şablon olarak `inferred`; yalnızca kuyruk doğrudan çözüldü).

### 3.4 `version_cl_1.5.properties` (`found`)

`version.properties` ile aynı başlık ve anahtarlar; tek fark `4` anahtarının daha kısa olması (`mVyXXxbZGV2aWNlSWRdfQ==`). On parçanın hepsi, aynı offset'lerde `[credType]` **olmayan** şablonun alt string'leriyle eşleşir:

```
{[txnAmount]|[txnId]|[payerAddr]|[payeeAddr]|[appId]|[mobileNumber]|[deviceId]}
```

Dosya adı CL sürümü `1.5`'i gömer; `cl18` dizin adı CL 1.8'i düşündürür (`inferred`; bölüm 7.2'deki `2.3-v1.8` challenge öneki bunu destekler). `version_cl_1.5`'in bir yedek, geri alma hedefi veya ölü yük olup olmadığı `unknown`. Business'ın gönderdiği tek CL asset'idir.

### 3.5 Alan sözlüğü

| Alan | 8 alanlı şablonda | 13. anahtarda | 14. anahtarda | `o0000O00` salt oluşturucuda (bölüm 4) |
|---|---|---|---|---|
| `txnAmount` | evet | evet | evet | evet |
| `txnId` | evet | evet | evet | hayır (argüman olarak geçer, `inferred`) |
| `payerAddr` / `payeeAddr` | evet | evet | evet | evet |
| `appId`, `mobileNumber`, `deviceId` | evet | evet | evet | evet |
| `credType` | evet | evet | evet | hayır (argüman, `inferred`) |
| `txnTimestamp` | hayır | evet | evet | evet |
| `purposeCode`, `initiationMode` | hayır | evet | hayır | hayır |
| `eRupeeWalletAddress` | yalnızca 11/12 anahtarları | hayır | hayır | evet |
| `accountRef`, `payerLiteAccNumber`, `tokenDetails`, `bioAuthRef`, `random` | hayır | hayır | hayır | evet |

---

## 4. Sabit kodlu `salt` oluşturucu (`o0000O00`, 2.27.2.2, found yapı)

`o0000O00.OooO00o(Context, String, String, String)`, `salt` paket JSON'unu okur (anahtarlar aşağıda) ve `|` ile birleştirilmiş tek bir string oluşturur. Smali'den okundu (decompile yok); bu nedenle register-alan eşlemesi talimat sırasından `inferred`'dir.

| Adım | Ayrıntı |
|---|---|
| `salt` JSON'undan okunan alanlar | `txnAmount`, `appId`, `deviceId`, `mobileNumber`, `payerAddr`, `payeeAddr`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `random` (string'ler, `optString`); `tokenDetails` (JSONObject); `bioAuthRef` (string) |
| Birleştirme | önce iki string argümanlı bir `StringBuilder` (kimlikleri izlenmedi), ardından her null olmayan alan ve ardından `\|` |
| Ekleme sırası (register'lardan çıkarıldı) | `appId`, `mobileNumber`, `deviceId`, `payerAddr`, `payeeAddr`, `txnAmount`, `accountRef`, `payerLiteAccNumber`, `txnTimestamp`, `eRupeeWalletAddress`, `tokenDetails` (boş değilse), `bioAuthRef` |
| Kuyruk | sondaki `\|`, son karakter olduğunda kaldırılır |
| `random` | okunur ama bu yolda eklenmez (`inferred`) |
| Devir | sonuç, uygulama/trust değerleriyle birlikte `o000oOoO.OooO00o(String,String,String,String)` metoduna geçirilir |

Bu sabit kodlu sıra `version.properties` şablonlarından farklıdır (onlar `txnAmount` ile başlar). Şablonlar ile bu oluşturucunun nasıl ilişkili olduğu (şablonun CL sürümüne göre seçilmesi vs bu yolda şablonun kullanılmaması) `unknown`. Asset şablonlarını wire üzerindeki salt sırasıyla eşitlemeyin.

`GetCredential` içindeki ikinci bir kimlik bilgisi başına JSON yolu (`{ "version": "1.0", "credType": "` sabiti etrafındaki `OooO00o`), `txnAmount`, `payerAddr`, `payeeAddr`, `mobileNumber`, `appId`, `deviceId`, `txnTimestamp`, `bioAuthRef` alanlarını `""` varsayılanıyla ve `|` ayırıcısıyla okur (`found` string'ler; birleştirilen sıra izlenmedi).

---

## 5. `validation.properties` (`found`)

| Anahtar | Değer |
|---|---|
| `validation.alpha.regex` | `^[a-zA-Z]+$` |
| `validation.num.regex` | `^[0-9]+$` |
| `validation.alphanum.regex` | `^[a-zA-Z0-9]+$` |

Çalışma zamanında `[min]`/`[max]` ikamesi yapılan yorum satırı (etkin olmayan) sınıflandırma: `a=^[a-zA-Z]{[min],[max]}+$`, `an=^[a-zA-Z0-9]{[min],[max]}+$`, `ans=^[a-zA-Z0-9!@#$%^&*()_-]{[min],[max]}+$`, `ns=^[0-9!@#$%^&*()_-]{[min],[max]}+$`, `n=^[0-9]{[min],[max]}+$`. Başlık yorumu dosyanın "bileşen tarafından okunduğunu ve doğrulamanın buna göre uygulandığını" söyler (`found`). Sınırlı varyantların çalışma zamanında başka yerde kullanımı `unknown`. `cl18/validation.properties` (585 B, CRLF satır sonları), CR temizlendikten sonra üst düzey 570 B dosyayla içerik olarak aynıdır (`found`, diff boş).

---

## 6. `cl-messages_en_us.properties`

### 6.1 Etiketler ve doğrulama mesajları (`found`)

| Anahtar | Metin |
|---|---|
| `payinfo.payeename.label` | Payee Name |
| `payinfo.note.label` | Note |
| `payinfo.refid.label` | Ref Id |
| `payinfo.refurl.label` | Ref Url |
| `payinfo.account.label` | Account No. |
| `payinfo.txnamount.label` | Amount |
| `payinfo.mobilenumber.label` | Registered Mobile No. |
| `validation.alpha.error.message` | Should be alphabets only |
| `validation.num.error.message` | Should be numeric only |
| `validation.alphanum.error.message` | Should be blend of alphabets & numeric only |
| `validation.error.displaymessage` | Technical Issue, please try after some time |

### 6.2 CL hata tablosu `l05`–`l32` (`found`)

`o0000O00` içinde referans verilen `L` kodları (2.27.2.2, const-string sayımı): `L06`–`L17`, `L24`, `L25`, `L27`–`L32`, artı `L40`. `L05`, `L18`–`L23`, `L26` bu sınıfta referans verilmez (diğer sınıflar aranmadı, dolayısıyla kullanım `unknown`).

| Kod | Mesaj | `o0000O00` içinde referans |
|---|---|---|
| l05 | Technical Issue, please try after some time | hayır |
| l06 | Key Code has not been provided in input | evet |
| l07 | Error while parsing Key Code from input | evet |
| l08 | XML Payload has not been provided in input | evet |
| l09 | Error while parsing XML Payload from input | evet |
| l10 | Error while parsing Controls from input | evet |
| l11 | Error while parsing Configuration from input | evet |
| l12 | Salt has not been provided in input | evet |
| l13 | Error while parsing Salt from input | evet |
| l14 | Error while parsing Pay Info from input | evet |
| l15 | Error while parsing Locale from input | evet |
| l16 | Unknown error occurred | yalnızca kod (`L16`, mesaj anahtarı yok) |
| l17 | Trust has not been provided | evet |
| l18 | Mandatory salt values have not been provided | hayır |
| l19 | Error while parsing mandatory salt values | hayır |
| l20 | Trust is not valid | hayır |
| l21 | Need to initialize first | hayır |
| l22 | Valid SecurePinUrl missing from Cred Allowed | hayır |
| l23 | Invalid response received from issuer bank for ATM Pin | hayır |
| l24 | CredType is missing | evet |
| l25 | Invalid credType combination.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | evet |
| l26 | CredType - reqBalChk is missing supporting types.Allowed-[pay,reqBalChk] or [collect,reqBalChk] | hayır |
| l27 | CredType and TransactionId should be an array | evet |
| l28 | TransactionId count is not same as CredType | evet |
| l29 | TransactionId can not be same | evet |
| l30 | Invalid cred type. Supported-[...] (bölüm 6.3) | evet |
| l31 | Transaction Id is missing | evet |
| l32 | Invalid Controls combo received. | evet |
| `L40` | `Lite or Biometric key not found` (kodda sabit, paket anahtarı **yok**) | evet (2.26.34.4 paketine göre yeni) |

Aynı metotta görülen tetikleme koşulları (`String.contains` kontrollerinden `inferred`, kontrol akışı decompile edilmedi): `L32`, controls string'i hem `AADHAAR` hem `ATMPIN` içerdiğinde tetiklenir; `L40`, `BIOAUTH`, `ARQC` veya `IDENTITY` içerdiğinde ve `NPCI-LITE` anahtarı yokken tetiklenir. Kalan tetikleyiciler (`L25`, `L28` vb. neyin tetiklediği) izlenmedi.

### 6.3 Nesle göre `credType` değerleri (`found`)

| `credType` | `cl18` paketi (6 değer) | Üst düzey paket (15 değer) |
|---|---|---|
| `setMpin` | evet | evet |
| `changeMpin` | hayır | evet |
| `pay` | evet | evet |
| `collect` | evet | evet |
| `reqBalChk` | evet | evet |
| `reqBalEnq` | evet | evet |
| `mandate` | hayır | evet |
| `binding` | evet | evet |
| `kyc` | hayır | evet |
| `setTpin` | hayır | evet |
| `changeTpin` | hayır | evet |
| `logs` | hayır | evet |
| `clsync` | hayır | evet |
| `walletsync` | hayır | evet |
| `mandateUpiLite` | hayır | evet |

`l25`/`l26`'dan kombinasyon kuralları (`found` mesaj metni): `pay` veya `collect`, `reqBalChk` ile birlikte gelmelidir; `credType` ve `TransactionId` eşit uzunlukta, birbirinden farklı işlem id'li dizilerdir (`l27`–`l29`). Uygulayan kod izlenmedi. Yeni değerler başka yerde belgelenen özelliklerle eşleşir: `mandate` (UPI mandate'leri), `setTpin`/`changeTpin`/`mandateUpiLite` (UPI Lite, bkz. `WA_PAYMENTS.md` bölüm 4), `walletsync` ve eRupee şablon alanı (CBDC rayı, servis tipi `ERUPEE`, bölüm 7.2). `credType`'ın belirli GraphQL operasyonlarına eşlemesi kurulmamıştır (`unknown`).

---

## 7. Bulunduğu haliyle kimlik bilgisi ve challenge blokları

### 7.1 `GetCredential` girdi paketi (`found`, her iki nesilde aynı anahtarlar)

| Paket anahtarı | İçerik |
|---|---|
| `keyCode` | NPCI anahtar kodu (eksik/ayrıştırılamazsa `l06`/`l07` hatası) |
| `keyXmlPayload` | NPCI açık anahtar XML payload'u (`l08`/`l09`) |
| `controls` | kimlik bilgisi kontrol JSON'u (`l10`; kombinasyonlar kontrol edilir, `L32`/`L40`) |
| `configuration` | arayüz/davranış yapılandırması (`l11`) |
| `salt` | bölüm 4'ün ödeme alanı JSON'u (`l12`/`l13`/`l18`/`l19`) |
| `payInfo` | `payinfo.*.label` string'leri için görüntüleme alanları (`l14`) |
| `trust` | trust token'ı (`l17`/`l20`) |
| `languagePref` | locale (ayrıca pref `org.npci.upi.language.pref`; `l15`) |

`keyCode`/`keyXmlPayload`/`trust` rolleri NPCI sözlüğünü ve hata metnini izler; payload'lar incelenmedi (`inferred`).

### 7.2 `o000000O` içindeki challenge/kimlik bilgisi string önekleri (2.27.2.2, `found` sabitler)

| Sabit önek | Yakınındaki servis/mod sabiti | Anlamı (`inferred`) |
|---|---|---|
| `2.3-v1.8\|` | `initial`, `rotate`, `DS`, `BIOAUTH` | standart UPI CL challenge/kimlik bilgisi, protokol etiketi |
| `2.3.lite-v1.8\|` | `Lite`, `NPCI-LITE` | UPI Lite varyantı |
| `2.4.token-v1.9_v1\|` | `JweToken`, `Token` | token varyantı (CL 1.9 adlandırması) |
| (önek sabiti yok) | `NPCI-ERUPEE` | eRupee servis tipi, `WA_PAYMENTS.md` bölüm 6.4'e göre `CLServices` tipleri `UPI`/`ERUPEE` |

`o000000O` ayrıca `txnId` ve `credential` JSON alan adlarını ve `\{([^}]*)\}` regex'ini içerir. Eski nesil düz `2.3-v1.8|` etiketini taşır (`X.UbX.getChallenge`, `X.VMx`, bkz. `WA_PAYMENTS.md` bölüm 6.4). Her önek arkasındaki şifre/imza adımları burada yeniden izlenmedi (cihaz bağlama kriptosu: `WA_PAYMENTS.md` bölüm 6.2).

### 7.3 Kimlik bilgisi başına ve cihaz anahtarı JSON'u (`GetCredential`, `found` sabitler)

Cihaz anahtarı blok string şablonu (`GetCredential.OooO00o(String,String,String)` içindeki sabitlerden birleştirilir, sonuç bir base64 yardımcısı `X.ClE.A1B` ile dönüştürülür):

```json
{ "version": "1.0", "credType": "<credType>", "ki": "<ki>", "owner": "DEVICE-OS", "keyValue": "<key>", "keyType": "ECwithSPEC256r1", "timestamp": "<ts>" }
```

| Alan | Değer | Seviye |
|---|---|---|
| `version` | `"1.0"` | `found` |
| `owner` | `"DEVICE-OS"` | `found` |
| `keyType` | `"ECwithSPEC256r1"` (bir EC P-256 anahtarı; `WA_PAYMENTS.md` 6.2'nin RSA-2048 cihaz bağlama anahtarı değil) | `found` sabit; `keyValue`'nun hangi anahtarı taşıdığı `inferred` (açık anahtar, base64) |
| `ki`, `timestamp` | çağıranın string'leri | `found` slot'lar, anlamlar `inferred` |

İkinci bir `{ "version": "1.0", "credType": "` sabiti aynı sınıfta ~1000 satır sonra geçer (bölüm 4'ün salt alanlarıyla kimlik bilgisi birleştirme); sonuna kadar okunmadı (tam şekil `unknown`).

Aynı activity'deki diğer sabitler (`found`): kontrol girdisi alanları `type`, `subtype`, `dLength`; `subtype` değerleri `MPIN` (`setMpin` ile) ve `NMPIN` (`changeMpin` ile) cred-type string'lerinin yanında görünür (ilişki `inferred`); `OTP`, `TRIGGER_OTP`, `SMS`; OTP yeniden gönderme yapılandırma anahtarları `resendIssuerOTPFeature`, `issuerResendOTPLimit`, `resendAadhaarOTPFeature`, `aadhaarResendOTPLimit`; `mandateSubType`; `CredAllowed` (`o0000O00` içinde controls JSON'una konur).

---

## 8. NPCI OTP otomatik okuma kuralları

### 8.1 İki dosya, tek şema (`found`)

Kural başına şema: `sender` (regex dizisi), `message` (regex/alt string tetikleyici), `otp` (regex). Her iki dosyadaki her kuralın `sender: ["[a-zA-Z]+"]` ve `otp: "\\d{6}"` değerleri vardır; yalnızca `message` farklıdır. Hiçbir dosyada telefon numarası, banka adı veya kısa kod yoktur.

| # | `message` tetikleyicisi | `cl18/` (490 B, 5 kural) | Üst düzey (636 B, 7 kural) | Üst düzeydeki sıra |
|---|---|---|---|---|
| 1 | `.*OTP for Aadhaar.*` | evet (konum 5) | evet | 1 |
| 2 | `is your OTP` | evet (1) | evet | 2 |
| 3 | `OTP is` | evet (2) | evet | 3 |
| 4 | `OTP for UPI` | hayır | evet (2.26.49.6'ya kadar yeni) | 4 |
| 5 | `UPI PIN` | hayır | evet (2.26.49.6'ya kadar yeni) | 5 |
| 6 | `one time password is` | evet (3) | evet | 6 |
| 7 | `is your one time password` | evet (4) | evet | 7 |

2.26.34.4 dosyası (5 kural), `cl18` kopyasına eşittir (`found`, research archive). Asset 2.26.49.6 → 2.27.2.2 arasında değişmedi. Açık bir regex biçimine sahip tek kurallar 1 ve 4–5'tir (kural 1'de `.*` joker karakterleri); diğerleri regex olarak da ayrıştırılan düz alt string'lerdir.

### 8.2 Tüketiciler (`found`)

| Yön | Eski `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`) | Yeni `org.npci.upi.security.pinactivitycomponent.o000O0O0` |
|---|---|---|
| Asset yolu | `"cl18/npci/"` + `"npci_otp_rules.json"` | `"npci_otp_rules.json"`, `o0000Ooo.OooO00o(String, Context)` metoduna geçirilir; bu metot `"npci/"` ekler ve `AssetManager.open` çağırır |
| Okunan kural anahtarları | `sender`, `message`, `otp`, `\d{` | yalnızca `sender`, `message` (sınıfta `"otp"` sabiti yok) |
| OTP çıkarma | kuralın `otp` regex'i (`\d{6}`); çağıranın verdiği uzunluk `i`, bunun yerine `\d{` + `i` + `}` oluşturur (oluşturucunun kapanışı 2.26.34.4 okumasından çıkarıldı) | sabit kodlu `\b(\d{4}\|\d{6}\|\d{8}\|\d{10}\|\d{12})\b`, `Pattern.compile`, `Matcher.find()`, `group(0)` |
| Gönderen/mesaj eşleşmesi | `Pattern.compile(regex, 2)` (`CASE_INSENSITIVE`), `find()` | aynı, `X.UZI.A1T(regex, input)` üzerinden |
| Sınıflandırma | gövde `Aadhaar`/`AADHAAR` içeriyorsa → pref `otp_type_aadhaar`, aksi halde `otp_type_bank` | aynı anahtarlar; ayrıca `GetCredential`, `o000OO00$OooO0OO` ve eski `s` içinde referans verilir |

Davranışsal sonuç (`found`): yeni tüketicide kural dosyası yalnızca bir SMS'in eşleşip eşleşmediğini **belirler**; hane sayısı esnekliği (4/6/8/10/12) koddan gelir, dolayısıyla dosyaların `\d{6}` değeri orada ölü veridir. Önceki 2.26.49.6 notu alternasyon ayırıcısını `/` olarak yazmıştı; 2.27.2.2 sabiti `|` kullanır (eski notta bir aktarım hatası, build değişikliği değil).

Kurallar tamamen otomatik okuma kolaylığıdır: OTP'yi banka/NPCI üretir, istemci tarafında yalnızca çıkarılır ve PIN/kayıt arayüzü için SharedPreferences'ta önbelleğe alınır. Burada hiçbir şey OTP üretmez veya doğrulamaz (çıkarma yolu için `found`; bankadaki sunucu tarafı doğrulama `inferred`).

### 8.3 Manifest ve geçitleme

| Öğe | Durum | Seviye |
|---|---|---|
| `android.permission.RECEIVE_SMS` | bildirilmiş (manifest satır 156) | `found` |
| `android.permission.READ_SMS` | yok | `found` |
| `RECEIVE_SMS`'in NPCI akışını besleyip beslemediği veya OTP'nin başka bir mekanizmayla (ör. kullanıcı onayı API'si) gelip gelmediği | izlenmedi | `unknown` |
| Çalışma zamanında hangi paketin (üst düzey veya `cl18`) seçildiği | izlenmedi | `unknown` |

`GetCredential` ayrıca `AQR` eşdeğeri OTP sonuç yolunu da barındırır: AIDL `execute` sabitleri `TRIGGERED_OTP_RESPONSE` / `TRIGGERED_AADHAAR_OTP_RESPONSE` (cl18 binder'ı, `WA_PAYMENTS.md` bölüm 6.4'te `inferred` eşleme).

---

## 9. Evrim

| Öğe | 2.26.34.4 (research archive araştırması) | 2.26.49.6 (research archive yeniden kontrolü) | 2.27.2.2 (bu kontrol) |
|---|---|---|---|
| `version.properties` anahtarları | 10 | 14 (11–14 anahtarları yeni) | 14, değişmedi |
| `l30` içindeki `credType` değerleri | 6 | 15 | 15 (değişmedi); `cl18` 6'da kalır |
| `cl18/` dizini | yok (asset'ler üst düzeyde) | var, eski kopyalar | var, `cl18/version.properties` 624 B |
| OTP kuralları | 5 | 7 | 7 |
| OTP tüketicisi | `C0315u` (`smali_classes10`) | `o000O0O0` (`smali_classes11`) + eski `u` | `smali_classes15` içinde `o000O0O0`; `com.whatsapp.npci.cl18` içindeki eski `u`/`s`, `smali_classes6/10/13/14/15` üzerine dağılmış |
| Properties yükleyici | konumu bulunamadı | `OooOOOO` (`smali_classes11`) | `smali_classes15` içinde `OooOOOO`; locale mantığı ve `cl-messages_` öneki `OooOOOO` içindedir, `cl-messages_en_us.properties` açılışı exception tipli `OooOo00` içindeki sabit bir const'tur |
| Yeni nesilde donanım attestation'ı (`setAttestationChallenge`) | yok | yok | mevcut (`WA_PAYMENTS.md` bölüm 6.4) |
| Business CL asset'leri | kontrol edilmedi | kontrol edilmedi | yalnızca `version_cl_1.5.properties` |

Bir sınıfın bulunduğu dex bölünmesi build'e göre değişir; sınıf id'leri kararlı değildir. Yeni bir build'e geçerken string'lerle yeniden çözün (`validation.properties`, `npci_otp_rules.json`, `2.3-v1.8|`, `otp_type_aadhaar`).

---

## 10. Dikkat edilmesi gerekenler ve temel ayrımlar

| Belirti / karışıklık | Neden | Çözüm / not |
|---|---|---|
| `version.properties` şablon sırasının wire salt sırası sanılması | `o0000O00` salt oluşturucusu farklı bir alan sırasını sabit kodlar (bölüm 4) | asset şablonlarını ve oluşturucuyu ayrı ele alın; ilişki `unknown` |
| Yalnızca 6 haneli OTP varsayımı | eski tüketici varsayılan olarak `\d{6}` kullanır, yeni tüketici 4/6/8/10/12 hane kabul eder | 2.27.2.2 için yeni tüketicinin regex'ini kullanın |
| 2.26.34.4 research archive konusundan alıntılanan "5 OTP kuralı" | etkin dosyada 2.26.49.6'dan beri 7 kural var; 5 kurallı dosya `cl18` kopyasıdır | nesil başına alıntılayın |
| `eRupeeWalletAddress`/`purposeCode` şablonlarının tamamen çözüldüğünü varsaymak | 11/12 anahtarları yalnızca kuyruk olarak çözülür; 13/14 tamdır | bölüm 3.3 |
| `ECwithSPEC256r1` cihaz anahtarı JSON'unu RSA bağlama anahtarı sanmak | farklı sabit yolları; RSA-2048 `CN=NPCI_CERT`, `X.UZJ.A0l` çağıranlarındadır | `WA_PAYMENTS.md` bölüm 6.4 |
| CL hata metnini NPCI'nin verdiği kodlarla eşitlemek | `L` kodları kütüphane içi string'lerdir; AIDL sınırından boolean'ların ötesinde kod geçmez (`WA_PAYMENTS.md` bölüm 12.4) | WhatsApp tarafı mesaj boolean'dan gelir |
| `cl-messages` locale'i | yükleyici `cl-messages_` + `Locale.getLanguage()` dener, yedek `en_US`; yalnızca `en_us` gelir (`found`) | diğer locale'ler `unknown` |

---

## 11. Notlar / sınırlar

- Yalnızca statik: 2.27.2.2 consumer ve Business apktool ağaçlarının asset okumaları, smali const-string/kontrol akışı okuması. Alıntılananların ötesinde CL sınıflarının decompile'ı yok, trafik yakalama yok, çalışma zamanı çalıştırması yok. Buradaki hiçbir şey `tested` değildir.
- Bu geçişte 2.27.2.2'ye karşı yeniden doğrulananlar: asset boyutları ve anahtar sayıları, parça offset'leri (script), 11–14 anahtarlarının çözümü, nesiller arası `l` paketi diff'i, OTP kural dosyaları, yükleyici/tüketici string varlığı, `o0000O00` salt oluşturucu, `o000000O` önekleri, `GetCredential` JSON sabitleri, Business asset seti.
- Yeniden doğrulanmayanlar (research archive'den alındı): 2.26.34.4 ham asset kopyaları ve 2.26.34.4/2.26.49.6 sürüm başına sınıf id'leri ile konumları; `CLRemoteService` metot listesi ve cihaz bağlama kriptosu (bkz. `WA_PAYMENTS.md`); 2.26.34.4'te `C0315u` davranışı.
- Asset başlığındaki yazarlık string'leri ("Created By - ...") kaynak sabiti yorumlardır ve başka bir kanıt taşımaz.
- Hiçbir anahtar, token, telefon numarası veya hesap verisi alıntılanmaz; `keyCode`/`keyXmlPayload`/`trust` değerleri okunmadı.

| Bilinmeyen / doğrulanmamış | Neden |
|---|---|
| `version.properties` parçalarının çalışma zamanında nasıl seçilip sıralandığı | tüketici izlenmedi |
| Asset şablonları ile sabit kodlu `o0000O00` salt sırası arasındaki ilişki | izlenmedi |
| Ödeme akışının hangi CL nesline (üst düzey vs `cl18`) bağlandığı | izlenmedi |
| Çalışma zamanında hangi OTP kural dosyasının okunduğu | izlenmedi |
| `RECEIVE_SMS`'in (`READ_SMS` değil) OTP akışını besleyip beslemediği | izlenmedi |
| `L05`, `L18`–`L23`, `L26` kullanımı ve `L25`/`L28`/`L29`'u neyin tetiklediği | yalnızca `o0000O00` arandı |
| Cihaz anahtarı bloğunun ötesinde kimlik bilgisi JSON'unun tam şekli | ikinci `credType` sabiti sonuna kadar okunmadı |
| 11/12 anahtarları için tam base64 şablonu (baş kısım çözülmedi) | yalnızca kuyruk dilimi çözülür |
| `credType`-GraphQL operasyonu eşlemesi | eşleme kanıtlanmadı |
| Business 2.26.49.6 CL asset durumu | 2.26.49.6 Business ağacı kontrol edilmedi |
| UPI kapsamının açık olup olmadığı | properties içinde "UPI" sabiti yok; kapsam sözlüğe dayanır (`inferred`) |
