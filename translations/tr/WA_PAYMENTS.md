<!-- src-sha1: 28ce99ebdfd4c7dcb54bf597f6162eb118944777 -->
# WhatsApp Payments — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** sohbet içi ödeme mesaj tipleri (`sendPaymentMessage`, `requestPaymentMessage`, `declinePaymentRequestMessage`, `cancelPaymentRequestMessage`, bölüşmeli ödemeler, ödeme daveti/hatırlatma) ve proto alanları, çok-raylı (multi-rail) istemci mimarisi (Hindistan UPI, Brezilya Pix, Meksika, Endonezya, jenerik "UPR" rayı), VPA/banka hesabı bağlama ve UPI onboarding akışı, gömülü NPCI "Common Library" (CL) kimlik bilgisi/PIN/cihaz bağlama katmanı, işlem durumu senkronizasyonu, şifreleme katmanlaması (sohbet E2E vs NPCI kimlik bilgisi blob'u), GraphQL/MEX ödeme operasyonları (doc_id'ler), NPCI OTP otomatik okuma kuralları, feature flag'ler, red/hata kodu işleme

---

## 1. Ne olduğu (genel bakış)

WhatsApp Android, normal E2E `Message` içinde taşınan tek bir paylaşılan sohbet içi ödeme protokolü (proto mesaj tipleri) ile birlikte, her biri kendi onboarding arayüzüne, GraphQL operasyonlarına ve (Hindistan için) gömülü bir üçüncü taraf kimlik bilgisi kütüphanesine sahip çeşitli ülkeye özgü ödeme *rayları* (rail) gönderir. Tüm bulgular decompile edilmiş APK'nın statik analizine dayanır; hatta hiçbir şey ağ üzerinde yakalanmadı. Seviyeler: **found** = doğrudan kod/asset içinde okundu, **inferred** = koddan çıkarıldı, **unknown** = çözülmedi. Obfuscate edilmiş adlar build'e özeldir ve 2.26.41.6'da sabit string'lerden (`FIELD_NUMBER` sabitleri, AIDL arayüz adları, GraphQL operasyon katalogları, asset dosya adları) yeniden çözüldü. **(2.27.2.2)** Aşağıdaki gövdedeki her obfuscate edilmiş id, aksi etiketlenmedikçe 2.26.41.6 id'sidir; yeniden çözülen 2.27.2.2 id'leri bölüm 1.1'dedir. Wire olguları (alan numaraları, doc_id'ler, flag id'leri, bildirim tipleri, string anahtarları) 2.27.2.2'ye karşı yeniden kontrol edildi ve değiştikleri yerde etiketlendi.

| Katman | 2.26.41.6 adı / yolu | Rol |
|-------|------------------------|------|
| Sohbet mesaj protokolü | `DSJ` SendPaymentMessage, `C30605DSz` RequestPaymentMessage, `C30502DPa` DeclinePaymentRequestMessage, `DPZ` CancelPaymentRequestMessage, `DT0`/`C30535DQh` bölüşmeli ödeme, `C30586DSg` PaymentInviteMessage, `C43112IrN` PaymentReminderMessage, `DTS` PaymentInfo | bölüm 2'deki alanlar |
| Ray paketleri | `com.whatsapp.payments.{common,indiaupi,brazilpay,mexico,indonesia,globalorder,upr,dcp,remittances,split,paymentkey,productinfra,integrity,phoenix}` | pazar/ray başına bir paket, bölüm 3 |
| Hindistan UPI kimlik bilgisi kütüphanesi | `org.npci.upi.security.{services,pinactivitycomponent}` (`CLRemoteService`, `CLRemoteServiceImpl`, `BinderC48420LDc`, `GetCredential`) | gömülü NPCI "Common Library" (CL), bölüm 6 |
| OTP otomatik okuma | `assets/npci/npci_otp_rules.json`, tüketici `org.npci.upi.security.pinactivitycomponent.C0315u` | bölüm 10 |
| GraphQL/MEX katalog | `assets/whatsapp-android-www_client_persist_ids.json` (şema `whatsapp`), `whatsapp-android-mex_client_persist_ids.json` (şema `whatsapp_mex`) | doc_id'ler, bölüm 9 |
| Sunucu push handler'ı | `C24410wL` ("PaymentsMessageHandler", log tag'ı `PaymentsMessageHandler`) | `<notification type="pay\|upi\|fbpay\|transaction\|account-recovery\|alert\|...">`, bölüm 8 |
| İşlem nesnesi | `F7F` (yerel işlem satırı), `DTS` (wire/history-sync PaymentInfo), `EKY.A00` tarafından inşa edilir | bölüm 8 |

Paket/sınıf adlarından (found) tanımlanan raylar: **Hindistan UPI** (`indiaupi`), **Brezilya Pix** (`brazilpay`), **Meksika** (`mexico`), **Endonezya** (`indonesia`), ayrıca raydan bağımsız bir "**UPR**" paketi (`upr` — onboarding, hesap yönetimi, bubble arayüzü) ve enum/bildirim kodunda halen bulunan eski bir Meta Pay/Novi referansı (`FBPAY`, `NOVI`) — bu servisler uzun süredir aktif olmasa da literal string'ler 2.26.41.6'da halen mevcut olduğu için burada tutuldu. Aşağıdaki kanıtlar bölüm başına **Hindistan/UPI'ye özgü** veya **genel** olarak etiketlenmiştir; UPI bulgularının Pix/Meksika/Endonezya için de geçerli olduğunu varsaymayın.

### 1.1 Id eşlemesi 2.26.41.6 → 2.27.2.2 (2.27.2.2, found)

Tüm id'ler rotate edildi. 2.27.2.2 id'leri proto çıkarımından (`Tools/proto-extractor/research/2.27.2.2`, isimden bağımsız alan imzası eşleştirmesi) ve 2.27.2.2 smali ağacı üzerindeki `rg`'den gelir; adlar okunabilir proto adlarıdır, id'ler build'e özeldir.

| Varlık | 2.26.41.6 | 2.27.2.2 |
|---|---|---|
| SendPaymentMessage | `DSJ` | `C0192D8g` |
| RequestPaymentMessage | `C30605DSz` | `D9T` |
| DeclinePaymentRequestMessage | `C30502DPa` | `C0033D2a` |
| CancelPaymentRequestMessage | `DPZ` | `D2Z` |
| PaymentInviteMessage | `C30586DSg` | `C0189D8d` |
| PaymentReminderMessage | `C43112IrN` | `IBb` |
| SplitPaymentMessage / SplitPaymentUpdateMessage / SplitPaymentParticipant | `DT0` / `C30535DQh` / `C30558DRe` | `D9U` / `D5E` / `D75` |
| PaymentInfo | `DTS` | `DA9` |
| Money / MessageKey / PaymentBackground / MediaData | `C30561DRh` / `BD5` / `DTJ` / `C30588DSi` | `D77` / `D8D` / `C0232D9u` / `C0194D8i` |
| Message / WebMessageInfo / ContextInfo | `C30628DTw` / `C30626DTu` / `C30617DTl` | `C0260DAz` / `DAr` / `C0242DAe` |
| PaymentsMessageHandler | `C24410wL` | `X.15C` (`smali/X/15C.smali`, log string'leri `onPaymentTransactionStatusUpdate`, `onPaymentConsumerStatusUpdate`) |
| Ödeme tercihleri erişimcisi (`com.whatsapp_payment_preferences`) | n/a | `X.15R.A03()` (research archive g18) |
| Hata-map yöneticisi | unknown | `X.IFM` + callback `X.Jfi` (bölüm 12.3) |
| NPCI CL tüketicisi (OTP) | `C0315u` | `o000O0O0` (bölüm 10) |
| CL AIDL binder, cl18 aynası | `BinderC48420LDc` | `X.UbX` (bölüm 6.4) |
| `PaymentsMexGraphQlClient$ApiEventCallBuilder` | aynı ad | aynı ad (sınıf hâlâ mevcut, `com.whatsapp.payments.indiaupi.common.graphql`) |

`F7F` (yerel işlem satırı), `EKY.A00` (PaymentInfo builder'ı), `D8X.A00`/`C13G`, bölüm 8.2'deki USync enum id'leri ve bölüm 9.2'deki `C42325Iq9`/`C42327IqB`/`RunnableC42211IoJ` paylaşılan çağıranları 2.27.2.2'de **yeniden çözülmedi**; 2.26.41.6 id'leri olarak kalırlar.

---

## 2. Ödeme mesaj tipleri ve proto alanları

### 2.1 `Message` içindeki yerleşim (found)

Tüm ödeme mesaj tipleri üst seviye `Message` proto'sunun (`C30628DTw`, `WA_MESSAGE_SECRETS.md`'de belgelenen aynı sınıf) doğrudan alanlarıdır. Ödeme alt mesajlarının çoğu `Message`'ın kendisi üzerinde genel `FIELD_NUMBER` sabitleri **sunmaz**; aşağıdaki numaralar, sınıfın paketlenmiş `GeneratedMessageLite` mesaj-bilgi string'i decode edilerek kurtarıldı (tekrarlanabilir, alan başına 2-ya-da-3 karakterlik bir kodlama: alan-numarası karakteri, tip-işareti karakteri, has-bit indeks karakteri; has-bit indeksi, ~150 alanlık mesajın tamamında girdi başına tam olarak bir artar — bu, decode üzerinde güçlü bir iç tutarlılık kontrolüdür).

| Alan (Message) | Numara | Tip |
|---|---|---|
| `sendPaymentMessage` | **16** | `SendPaymentMessage` (`DSJ`) |
| `requestPaymentMessage` | **22** | `RequestPaymentMessage` (`C30605DSz`) |
| `declinePaymentRequestMessage` | **23** | `DeclinePaymentRequestMessage` (`C30502DPa`) |
| `cancelPaymentRequestMessage` | **24** | `CancelPaymentRequestMessage` (`DPZ`) |
| `paymentInviteMessage` | **44** | `PaymentInviteMessage` (`C30586DSg`) |
| `splitPaymentMessage` | **125** (2.27.2.2; 2.26.41.6 çıkarımında aynı numara) | `SplitPaymentMessage` (`DT0`; 2.27.2.2 `D9U`) |
| `splitPaymentUpdateMessage` | **128** (2.27.2.2; 2.26.41.6'da aynı) | `SplitPaymentUpdateMessage` (`C30535DQh`; 2.27.2.2 `D5E`) |
| `paymentReminderMessage` | **124** (2.27.2.2; 2.26.41.6'da aynı) | `PaymentReminderMessage` (`C43112IrN`; 2.27.2.2 `IBb`) |

16/22/23/24/44 numaraları 2.27.2.2 proto çıkarımında yeniden doğrulandı (found). Stanza seviyesindeki `<message type="pay">` sınıflandırıcısı (diğer eklenti tipleriyle paylaşılır) `WA_MESSAGE_SECRETS.md`'de tip seçici (`AbstractC30999De0.A02`) bölümünde belgelenmiştir; burada yeniden türetilmedi.

### 2.2 SendPaymentMessage (`DSJ`, found)

| Alan | Numara | Tip | Kullanım |
|---|---|---|---|
| `noteMessage` | **2** | `Message` (`C30628DTw`) | bir ödemeye eklenen "not" kendisi tam bir `Message`'dır (normalde sadece bir `extendedTextMessage` veya sticker taşır) |
| `requestMessageKey` | **3** | `MessageKey` (`BD5`) | bu gönderim önceki bir `requestPaymentMessage`'a yanıt olduğunda mevcuttur |
| `background` | **4** | `PaymentBackground` (`DTJ`) | bölüm 2.7 |
| `transactionData` | **5** | string | opak; decompile edilmiş kaynaktaki varsayılan değer paylaşılan boş-string sabitidir, gerçek bir varsayılan değer değil |
| `gift` | **6** | `Gift` (2.27.2.2 `C0195D8j`) | **(2.26.41.6'dan sonra eklendi; ilk olarak 2.26.48.10 çıkarımında görüldü, 2.27.2.2'de mevcut, found)** alt alanlar `version` **1** uint32, `look` **2** string, `design` **3** uint32, `seed` **4** int64, `occasion` **5** enum (`DdP`, etiketler silinmiş). Hindistan UPI hediye arayüzü `com.whatsapp.payments.indiaupi.gifting.*` ile ilişkilidir (`IndiaUpiGiftActivity`, `GiftRevealActivity`, `GiftBubbleArtView`; research archive'e göre yalnızca tüketici, found); arayüze bağlantı alanı adlardan `inferred` |

Alan numarası 1 kullanılmıyor/ayrılmış (bunun için bir `FIELD_NUMBER` sabiti yok).

### 2.3 RequestPaymentMessage (`C30605DSz`, found)

| Alan | Numara | Tip | Kullanım |
|---|---|---|---|
| `currencyCodeIso4217` | **1** | string | ISO 4217 kodu |
| `amount1000` | **2** | uint64 (düzeltildi: int64 yazılmıştı; çıkarım 2.26.41.6 ve 2.27.2.2'de `uint64` gösteriyor) | tutar × 1000 (sabit noktalı, wire değerinde ondalık yok) |
| `requestFrom` | **3** | string | talep eden kimliği (çağrı noktalarında gözlenen JID string'i) |
| `noteMessage` | **4** | `Message` | 2.2 ile aynı desen |
| `expiryTimestamp` | **5** | int64 | unix saniye |
| `amount` | **6** | `Money` (`C30561DRh`) | yapılandırılmış tutar, bölüm 2.7 |
| `background` | **7** | `PaymentBackground` (`DTJ`) | bölüm 2.7 |

### 2.4 DeclinePaymentRequestMessage / CancelPaymentRequestMessage (found)

Her iki mesaj da minimaldir — orijinal talebe referans veren tek bir alan:

| Sınıf | Alan | Numara | Tip |
|---|---|---|---|
| `DeclinePaymentRequestMessage` (`C30502DPa`) | `key` | **1** | `MessageKey` (`BD5`) |
| `CancelPaymentRequestMessage` (`DPZ`) | `key` | **1** | `MessageKey` (`BD5`) |

**Hiçbir mesaj bir sebep/hata kodu alanı taşımıyor.** Decline ve cancel, "bu talep (`key` ile tanımlanan) reddedildi/iptal edildi" ötesinde protokol düzeyinde no-op'tur; arayüzde gösterilen herhangi bir sebep metni yerel olup wire payload'ının bir parçası değildir (found: her iki sınıfta da ikinci bir alan yok; bkz. bölüm 12).

### 2.5 Bölüşmeli ödemeler (found)

`SplitPaymentMessage` (`DT0`):

| Alan | Numara | Tip |
|---|---|---|
| `splitId` | **1** | string |
| `totalAmount` | **2** | `Money` |
| `description` | **3** | string |
| `requesterJid` | **4** | string |
| `participants` | **5** | tekrarlı `SplitPaymentParticipant` (`C30558DRe`) |
| `createdAtMs` | **6** | int64 |
| `contextInfo` | **17** | `MessageContextInfo`-benzeri (`C30617DTl`; 2.27.2.2'de alan 17 `C0242DAe`'dir, ilk alanları `stanzaId` 1 / `participant` 2 `ContextInfo` ile eşleşir, dolayısıyla "MessageContextInfo-benzeri" daha doğru biçimde `ContextInfo` olarak okunmalıdır) |

`SplitPaymentParticipant` (`C30558DRe`; 2.27.2.2 `D75`): `jid` (**1**, string), `amount` (**2**, `Money`), `status` (**3**, enum `Dc9`, etiketler silinmiş) (2.27.2.2 çıkarımında found).

`SplitPaymentUpdateMessage` (`C30535DQh`): `splitId` (**1**, string), `participantJid` (**2**, string) — katılımcı başına durum ping'i, kendi tutar/durum payload'ı yok.

### 2.6 PaymentInviteMessage / PaymentReminderMessage (found)

`PaymentInviteMessage` (`C30586DSg`): `serviceType` (**1**, int/enum — bölüm 8'de görülen `UPI`/`PIX`/`NOVI`/`FBPAY` servis kodlarına bağlı), `expiryTimestamp` (**2**, int64), `incentiveEligible` (**3**, bool), `referralId` (**4**, string), `inviteType` (**5**, int/enum).

`PaymentReminderMessage` (`C43112IrN`):

| Alan | Numara | Tip |
|---|---|---|
| `reminderId` | **1** | string |
| `instanceId` | **2** | string |
| `description` | **3** | string |
| `frequency` | **4** | int/enum |
| `status` | **5** | int/enum |
| `payeeVpa` | **6** | string |
| `payeeJid` | **7** | string |
| `payerJid` | **8** | string |
| `amount` | **9** | `Money` |

`payeeVpa` (alan 6), wire protokolünde **literal bir VPA alanıdır** — UPI sanal ödeme adreslerinin sadece GraphQL yan kanalları üzerinden değil, sohbet mesajları içinde de seyahat ettiğinin doğrudan proto-seviyesinde onayıdır.

### 2.7 Destekleyici tipler (found)

| Tip | Sınıf | Alanlar |
|---|---|---|
| `Money` | `C30561DRh` | `value` (**1**, int64), `offset` (**2**, uint32 — ondalık nokta ofseti; int32'den düzeltildi, çıkarım her iki sürümde `uint32` gösteriyor), `currencyCode` (**3**, string) |
| `MessageKey` | `BD5` | `remoteJid` (**1**, string), `fromMe` (**2**, bool), `id` (**3**, string), `participant` (**4**, string) |
| `PaymentBackground` | `DTJ` | `id` (**1**, string), `fileLength` (**2**, uint64), `width` (**3**, uint32), `height` (**4**, uint32), `mimetype` (**5**, string), `placeholderArgb` (**6**, fixed32), `textArgb` (**7**, fixed32), `subtextArgb` (**8**, fixed32) (tipler 2.26.41.6/2.27.2.2 çıkarımına göre düzeltildi; rapor daha önce int64/int32 yazmıştı), `mediaData` (**9**, `MediaData` `C30588DSi`), `type` (**10**, enum) |

### 2.8 PaymentInfo — işlem durumu nesnesi (found)

`DTS` ("PaymentInfo") bir sohbet mesaj tipi **değildir**; `WebMessageInfo`'ya (`C30626DTu`, `WA_MESSAGE_SECRETS.md`'de belgelenen history-sync/companion taşıyıcısı) `paymentInfo_` ve `quotedPaymentInfo_` olarak eklenir. Bir işlemin bilinen güncel durumunu temsil eder, yerel işlem satırından `EKY.A00` tarafından inşa edilir:

| Alan | Numara | Tip | Not |
|---|---|---|---|
| `currencyDeprecated` | **1** | enum | eski (legacy) |
| `amount1000` | **2** | uint64 | (tip int64'ten düzeltildi) |
| `receiverJid` | **3** | string | |
| `status` | **4** | enum | kaba durum |
| `transactionTimestamp` | **5** | uint64 | (tip int64'ten düzeltildi) |
| `requestMessageKey` | **6** | `MessageKey` | |
| `expiryTimestamp` | **7** | uint64 | (tip int64'ten düzeltildi) |
| `futureproofed` | **8** | bool | gönderenin yerel işlem nesnesinde çözümlenebilir bir para birimi/tutar olmadığında ayarlanır (şema-evrimi kaçış kapısı) |
| `currency` | **9** | string | |
| `txnStatus` | **10** | enum | daha ince taneli durum (NPCI seviyesinde), `status`'tan ayrı bir enum |
| `useNoviFiatFormat` | **11** | bool | eski Meta Pay/Novi görüntü-formatı bayrağı |
| `primaryAmount` | **12** | `Money` | |
| `exchangeAmount` | **13** | `Money` | çapraz para birimi görüntüleme |

`status`/`txnStatus` enum sabit **adları** obfuscator tarafından javalite-bytecode seviyesinde silinmiştir (sadece ordinaller + `EnumVerifier` sınıfları kalır); ordinal→etiket eşlemesi bu geçişte `unknown`'dır. `EKY.A00`, yerel işlem nesnesinin para birimi/tutarını okur ve bu mevcut olmadığında tahmin etmek yerine `futureproofed=true` ayarlar — kodda bulundu (`f7fA00.A03 == 5 || !f7fA00.A0N()` guard'ı).

---

## 3. Çok-raylı istemci mimarisi ("payment-common-library")

Ödeme kodu, bir paylaşılan arayüz/altyapı paketi ile her pazar rayı için bir paket şeklinde organize edilmiştir (found, `com.whatsapp.payments` altındaki paket düzeninden):

| Paket | Ray | İçerik (found) |
|---|---|---|
| `common` | paylaşılan | `p144ui` (jenerik ödeme bottom sheet'leri, ayarlar, işlem geçmişi, yöntem seçicileri), `pin` (raylar arasında paylaşılan PIN giriş arayüzü), `paymentkeys`, `compliance`, `care` (CSAT), `qpl` (kalite/performans loglama işaretleri) |
| `indiaupi` | Hindistan UPI | onboarding, banka/VPA bağlama, mandate'ler, fatura ödemeleri, UPI Lite, QR, hesap kurtarma — bölüm 4 |
| `brazilpay` | Brezilya Pix | Pix anahtarı yönetimi, biyometrik/passkey kaydı, CPF |
| `mexico`, `indonesia` | yerel raylar | paket olarak mevcut; bu geçişte varlıklarının dışında araştırılmadı (`unknown` detay) |
| `upr` | raydan bağımsız | `nux` (onboarding), `accountmanagement`, `bubble` (sohbet içi ödeme seçenekleri sheet'i), `shared` (kurum/hesap tipi seçicileri) — `GenUprPaymentConfig`/`GenUprPaymentConfigForViewer` GraphQL operasyonlarına denk gelir (bölüm 9); "UPR" açılımı hiçbir string'de yazılı değildir (`inferred`: "Universal/Unified Payment Rail") |
| `mpwwallet`, `alerts` | karma | **(2.27.2.2, found)** `com.whatsapp.payments` altında paket olarak mevcut: `mpwwallet` = `MpwWalletActivity`/`MpwWalletSectionView` (research archive tarafından ilk kez 2.26.45.10'da belgelendi, `WaWallet*` operasyonlarına bağlanır), `alerts` = `AlertCardListActivity`/`AlertCardListFragment`; yukarıdaki 2.26.41.6 paket listesinde yok |
| `globalorder`, `remittances`, `split`, `paymentkey`, `productinfra`, `integrity`, `dcp`, `phoenix` | karma | paket olarak mevcut (hepsi 2.27.2.2 tüketicisinde hâlâ mevcut); `integrity` bir ödeme "friction" bottom sheet'i (risk/step-up arayüzü) içerir, `dcp` ve `phoenix` için bu geçişte üst iki dizin seviyesinde dosya bulunamadı (`unknown`) |

Raylar arası GraphQL taşıması `PaymentsMexGraphQlClient$ApiEventCallBuilder` (`com.whatsapp.payments.indiaupi.common.graphql`, paket adına rağmen paylaşılan MEX çağrı sarmalayıcısıdır, found) ile sarmalanır — alttaki `InterfaceC17070jD` taşımasına devretmeden önce her ödeme MEX çağrısını QPL/olay-loglama başlangıç/başarı/başarısızlık callback'leriyle (`FDA.BYz`) donatır. Bu build'de, **istemci** seviyesinde bir "payment common library"ye en yakın eşleşme budur: tek bir obfuscate edilmiş çağrı-sarmalayıcı sınıfı, Hindistan UPI'nin GraphQL yöneticileri (`IndiaUpiChangeMpinGraphqlManager`, `IndiaUpiCheckBalanceGraphqlManager`, `IndiaUpiEnrollIncentiveGraphqlManager`, vb. — found, aynı paket) tarafından yeniden kullanılır. **(2.27.2.2)** `PaymentsMexGraphQlClient$ApiEventCallBuilder`, `IndiaUpiChangeMpinGraphqlManager` ve `IndiaUpiEnrollIncentiveGraphqlManager` `indiaupi.common.graphql` içinde hâlâ mevcuttur; `IndiaUpiCheckBalanceGraphqlManager` adlı bir sınıf **bulunamadı** (`CheckUpiBalance` string'i artık obfuscate edilmiş `X.K3A` içindedir; `IndiaUpiCheckBalanceActivity` `indiaupi.ui` içinde mevcuttur). Aynı paket ayrıca `IndiaUpiGetAccountsGraphqlManager`, `IndiaUpiGetBankListGraphqlManager`, `IndiaUpiGetPaymentLinkMetadataGraphqlManager`, `IndiaUpiCheckDeviceRegistrationGraphqlManager`, `IndiaUpiGraphqlQueryExecutor`, `IndiaUpiGraphqlRequestRunner` içerir (found).

Ayrıca Hindistan, NPCI'ye ait `org.npci.upi.security.*` paketi (`com.whatsapp.*` değil) altında gömülü bir **üçüncü taraf** kütüphane gönderir — bu, NPCI'nin kendi `.properties` asset'leri (`version.properties`, `validation.properties`, `cl-*.properties`) tarafından referans verilen "CL" ("Common Library")'dir ve bölüm 6'da ele alınmıştır. **(2.27.2.2)** Business `com.whatsapp.w4b` kendi `payments.indiaupi.smb.*` / `brazilpay.smb.*` kodunu gönderir (research archive, found) ve CL asset'lerinden yalnızca `version_cl_1.5.properties`'i; Business'ta hiçbir `org/npci` smali referansı bulunamadı (research archive yeniden kontrolü, found). Aşağıdaki tüm CL bulguları yalnızca tüketiciye aittir. NPCI asset'lerinin kendi kelime dağarcığı (`salt`, `payInfo`, `controls`, `configuration`, `trust`, `keyXmlPayload`, `keyCode`), bu build'in `CLRemoteService.Acc`/`Acf` implementasyonlarında bulunan tam bundle-key string'leriyle (bölüm 6) eşleşir — bu, önceki sadece-asset'e-dayalı bir analizin doğrudan doğrulamasıdır. "Common Library" ifadesinin literal açılımı hâlâ hiçbir string'de yazılı değildir (`inferred`, şimdi `CLRemoteService`/`CLResultReceiver`/`CLRemoteServiceImpl` sınıf adlarının kendisiyle doğrulandı — bu geçişte yeni kanıt).

---

## 4. VPA / banka hesabı bağlama ve UPI onboarding (Hindistan'a özgü)

`com.whatsapp.payments.indiaupi.*`'den kurtarılan aktivite adları (found, sadece sınıf varlığı ve adlandırma — aralarındaki tam navigasyon sırası adlandırmadan `inferred`'dir ve bu geçişte intent grafikleri üzerinden izlenmedi):

| Adım | Activity/Fragment |
|---|---|
| Giriş / değer önerileri | `IndiaUpiPaymentsValuePropsActivity`, `IndiaUpiPaymentsValuePropsBottomSheetActivity`, `IndiaUpiPaymentsTosActivity` |
| SIM doğrulama | `IndiaUpiSimPickerDialogFragment`, `IndiaUpiSimVerificationActivity` |
| Banka seçimi | `IndiaUpiBankPickerActivity` (`onboarding` paketi), `IndiaUpiBankAccountPickerActivity` |
| Kimlik/kart doğrulama | `IndiaUpiDebitCardVerificationActivity`, `IndiaUpiAadhaarCardVerificationActivity`, `IndiaUpiDobPickerActivity` |
| Cihaz bağlama | `IndiaUpiDeviceBindStepActivity` (bu adımın arkasındaki kriptografi için bkz. bölüm 6) |
| PIN kurulumu | `IndiaUpiPinPrimerDialogFragment` / `...FullSheetActivity`, `IndiaUpiPinHandlerActivity`, `IndiaUpiPinSetUpCompletedActivity`, `IndiaUpiChangePinActivity`, `IndiaUpiForgotPinDialogFragment` (**2.27.2.2: yalnızca bu sınıf adı smali ağacında bulunamadı; bu tablodaki diğer adların hepsi bulundu**) |
| Tamamlanma | `IndiaUpiBankAccountAddedLandingActivity`, `IndiaUpiPaymentsAccountSetupActivity` |
| Numara-VPA eşleyici | `IndiaUpiMapperValuePropsActivity` → `IndiaUpiMapperLinkActivity` → `IndiaUpiMapperPendingActivity` → `IndiaUpiMapperConfirmationActivity`; varsayılan olmayan bir mobil numara için `IndiaUpiCreateCustomNumberActivity` |
| VPA kişi çözümleme | `IndiaUpiVpaContactInfoActivity`, `IndiaUpiSendPaymentToVpaFragment` |

"Mapper" burada NPCI'nin telefon-numarası↔VPA dizin servisi için kullandığı kendi terimidir; dört `mapper.register.*` aktivitesi bu özel kayıt alt-akışını uygular (found: paket yolu `indiaupi.p148ui.mapper.register`).

Çağrı noktası doğrulamalı değişkenlerle bağlama ile ilgili GraphQL operasyonları (2.26.41.6'da found; doc_id'ler 2.27.2.2 asset'ine karşı yeniden kontrol edildi, `com.whatsapp.payments.indiaupi.common.graphql.*` ve ilgili `X/*` sınıflarından; tam katalog için bölüm 9'a bakın):

| Operasyon | doc_id | Değişkenler (found) |
|---|---|---|
| `GetUpiBankList` | `27764018976534565` | `account_type`, `provider_type`, `request` |
| `GetUpiAccounts` | `25691302307224710` | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `GetUpiToken` | `37628063080114238` (**2.26.41.6'dan beri değişti, 2.27.2.2'de yeniden okundu**: 2.26.47.6'da rotate edildi, önceki değer `25639185495767704`) | `challenge`, `device_id`, `token_type`, `provider_type` |
| `GenCreatePaymentKey` | `24662763616751127` | `add_bank`, `account_holder_name`, `display_name`, `payment_method_type`, `payment_account`, … (gürültülü superset, birkaç operasyon arasında paylaşılan çağıran — bkz. bölüm 9 uyarısı) |
| `SetUpiChangeMpin` | `27149786891388216` | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |

---

## 5. Ödeme kurulumu / onboarding (genel, raylar arası)

`upr` paketi raydan bağımsız bir onboarding kabuğu uygular: `UprOnboardingActivity` → `UprOnboardingFragment` → `UprAccountTypePickerBottomSheet` → `AddPaymentMethodFragment` / `UprInstitutionPickerBottomSheet` (found, sadece sınıf adları; akış sırası `inferred`). Kurulum sonrası hesap yönetimi `UprAccountManagementActivity`/`UprAccountManagementListFragment` üzerinden gider, sohbet içi ödeme tetikleyicisi ise `UprPaymentOptionsBottomSheet`/`UprPaymentAccountDetailBottomSheet` ("bubble" paketi — bir sohbetten açılan yüzen ödeme seçenekleri sheet'i) üzerinden görünür.

Bu kabuk için sunucu tarafı yapılandırma `GenUprPaymentConfig` (doc_id `26905963415743456`) ve `GenUprPaymentConfigForViewer` (doc_id `37307071662269517`) üzerinden alınır — doc_id katalogunda found, bu geçişte bağımsız olarak çağrı noktasında doğrulanmadı (`unknown` değişkenler). **(2.27.2.2)** her iki doc_id de değişmedi (2.27.2.2 www asset'inde found).

---

## 6. NPCI "Common Library" (CL): kimlik bilgisi, PIN ve cihaz bağlama (Hindistan/UPI'ye özgü)

### 6.1 Mimari (found)

Hindistan UPI PIN girişi ve banka kimlik bilgisi işlemesi, WhatsApp'ın kendi `com.whatsapp.*` kodundan tamamen ayrı, NPCI'ye ait gömülü bir Android AIDL servisine devredilir:

```
org.npci.upi.security.services.CLRemoteService      <- AIDL interface
org.npci.upi.security.services.CLResultReceiver     <- AIDL callback interface
org.npci.upi.security.pinactivitycomponent.CLRemoteServiceImpl  <- Android Service, binds the AIDL
org.npci.upi.security.pinactivitycomponent.BinderC48420LDc      <- Binder implementation of CLRemoteService
org.npci.upi.security.pinactivitycomponent.GetCredential        <- PIN-entry Activity launched by the binder
org.npci.upi.security.pinactivitycomponent.Keypad               <- on-screen keypad widget
```

`CLRemoteService` metotları (found, arayüz imzaları): `AQR(otpResultJson)`, `AZO(mode, nonce)` (cihaz bağlama challenge/response, bölüm 6.2), `Acc(...)`/`Acf(...)` (bir kimlik bilgisi bundle'ı ile PIN aktivitesini başlatır), `BBj(...)` (bakiye okuma), `BVz/CRh/CRi(...)` (cihaz-sertifikası / durum doğrulama), `BW1()` (cihaz bütünlük kontrolü).

### 6.2 Cihaz bağlama ve kimlik bilgisi alışverişi (found)

`BinderC48420LDc.AZO(mode, nonce)`:
- "initial" modu: `deviceId|randomHex|nonce` oluşturur, bunu gömülü bir NPCI sertifikasına karşı RSA ile şifreler (`MYU.A00`), base64 kodlar, `"2.3-v1.8|" + ciphertext` döndürür. `2.3-v1.8` öneki sabit kodlanmış bir CL protokol-sürüm etiketidir (found literal).
- sonraki modu: saklanan kimlik bilgisi kaydından bir AES anahtarı türetir, aynı `deviceId|randomHex|nonce` üçlüsünü taze rastgele bir IV ile AES/GCM şifreler, aynı sürüm öneki altında `ciphertext|iv` döndürür.

`BinderC48420LDc.Acc`/`Acf`, `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` anahtarlarıyla bir `Bundle` inşa eder ve `GetCredential` aktivitesini bununla başlatır (found, literal string anahtarlar) — bu, `version.properties`/`validation.properties`'in sadece-asset'e-dayalı önceki bir analizinin "CL" şemasının kullanacağını çıkardığı (`salt`, `payInfo`) tam kelime dağarcığıdır; bu build'in kodu, bunların gerçek çalışma zamanı bundle anahtarları olduğunu, sadece asset-dosyası yer tutucuları olmadığını doğrular.

Binder boyunca kullanılan kripto yardımcısı `C51962N8y`:
- `A00`: Android KeyStore içinde bir **RSA-2048 anahtar çifti** oluşturur, `CN=NPCI_CERT`, SHA-512/PSS, güvenli donanım gerektirir (`isInsideSecureHardware()`, aksi halde fırlatır) ve (SDK'ya bağlı olarak) kısa bir geçerlilik penceresinde kullanıcı kimlik doğrulaması gerektirir — bu, cihaz bağlama anahtarıdır.
- `A03`/`A04`: AES/GCM-NoPadding, 128-bit tag, açık çağıran-sağlanan anahtar ve IV — oturum seviyesinde şifreleme/şifre çözme.
- `A02`: SHA-256 özeti (challenge hash'leme).
- `A01`: saklanan bir AES anahtarı kullanarak `ciphertext|iv` şeklindeki bir string'i şifresini çözer — yukarıdaki `AZO` çıkış formatıyla eşleşir.

`BinderC48420LDc.BW1()`, bir root/tamper kontrolü (build tag'leri, yaygın `su` ikili dosya yolları, `which su` probe'u) çalıştırır **ve** az önce oluşturulan RSA anahtarının StrongBox/TEE destekli olduğunu doğrular; başarısız bir kontrol `BW1()`'in `false` döndürmesine neden olur, bu da kimlik bilgisi verilme yolunu yukarıda gatekeeper'lar (found: boolean dönüş değeri `CRh`/`CRi` mantık yollarında tüketilir, bağımsız olarak bir arayüz mesajına kadar izlenmedi).

### 6.3 Bunun mesaj içeriği için anlamı

UPI MPIN'inin kendisi hiçbir zaman bir sohbet mesajında veya bu raporun bölüm 2 proto alanlarında görünmez — tamamen `GetCredential` aktivitesi içinde işlenir ve yukarıdaki RSA/AES katmanı üzerinden ihraç eden banka/NPCI anahtarı ile değiştirilir, sonunda `SetUpiChangeMpin`/`CheckUpiBalance` (bölüm 9) GraphQL değişkenleri `new_mpin`/`old_mpin`/`mpin` gibi alanlara ulaşan opak bir *kimlik bilgisi blob'u* üretir. GraphQL değişkeninin taşıdığı string'in gerçekten zaten NPCI tarafından şifrelenmiş olduğu (yalnızca TLS ile korunan istemci-düz-metni yerine) **inferred**'dir — çağrıyı önceleyen CL akışının amacından çıkarılmıştır, GraphQL çağrı noktasının byte içeriğini okuyarak bağımsız olarak doğrulanmamıştır.

### 6.4 2.27.2.2 yerleşimi: yan yana iki CL nesli (aksi etiketlenmedikçe found)

6.1/6.2 sınıf adları 2.26.41.6'dır. 2.27.2.2'de aynı CL kavramları tüketici uygulamasında iki kez gönderilir (Business: CL kodu yok, bölüm 3):

| Yön | Eski ayna `com.whatsapp.npci.cl18.org.npci.upi.security.*` | Üst seviye `org.npci.upi.security.*` |
|---|---|---|
| Manifest | `CLRemoteServiceImpl` servisi (action `com.whatsapp.npci.cl18.org.npci.upi.security.services.CLRemoteService`), `GetCredential`, `UserAuthInfoActivity` | `GetCredential`, `android:process=":npci"` ile `UserAuthInfoActivity`, ayrıca `:npci` içinde host servisi `com.whatsapp.security.npci.NpciClHostService` |
| AIDL binder | `X.UbX` cl18 `CLRemoteService`'i implemente eder; arayüz metotları `AjX`, `AjY`, `BIi`, `Bb2`, `Bb3`, `Ci5`, `Ci6`, `execute`, `getChallenge`, `registerApp` | okunabilir adlı `CLRemoteService`: `execute`, `getBalance`, `getChallenge`, `getClVersion`, `getConsentData`, `getCredential`, `getCredentialIntent`, `isBound`, `isOfflineSupported`, `offlineTxnFlow`, `registerApp`, `registerState`, `registerVaultOnboarding`, `removeBioAuthData`, `unBindData`, `unBindDevice`; `UPI` ve `ERUPEE` servis tiplerine sahip `org.npci.upi.security.services.CLServices` cephesi |
| Bundle anahtarları | `AjX`/`AjY` içinde `keyCode`, `keyXmlPayload`, `controls`, `configuration`, `salt`, `payInfo`, `trust`, `languagePref` (ayrıca `org.npci.upi.language.pref`) | `o0000O00` / `OooOo` içinde aynı anahtarlar |
| `2.3-v1.8\|` etiketi | `X.UbX.getChallenge` (ayrıca `X.VMx`) | `o000000O`, `Oooo000` |

6.1 metot adlarının cl18 arayüzüne eşlenmesi **inferred**'dir, ortak string literal'lerden çıkarılmıştır, metot metot izlenmemiştir: `Acc`/`Acf` → `AjX`/`AjY` (bundle oluşturma), `AZO` → `getChallenge` (`initial` modu, `\|` birleştirme, `AES/GCM/NoPadding`, `2.3-v1.8\|`), `BW1` → `Bb3` (`test-keys`, `su` yolları, `which su`, AndroidKeyStore, RSA, `demo_key`), `CRh`/`CRi` → `Ci5`/`Ci6` (`STATE`/`DEVICE-CERT`, `ACSTATUS`/`DA`), `BBj` → `BIi` (`BAL`, `PendingTxn`, `ServerRiskParams`), `AQR` → `execute` (`TRIGGERED_OTP_RESPONSE`, `TRIGGERED_AADHAAR_OTP_RESPONSE`). Ödeme akışının çalışma zamanında hangi nesli seçtiği `unknown`'dır (research archive'de de unknown).

Anahtar malzemesi (2.27.2.2): `CN=NPCI_CERT` paylaşılan statik yardımcı `X.UZJ.A0l` içinde ayarlanır; çağıranlar `X.Vsk` (RSA-2048, OAEP şifreleme padding'i, amaçlar encrypt+decrypt), üst seviye `o0ooOOo` ve eski `X.WGu`'dur (SHA-512 digest ve PSS imza padding'i ile RSA, kullanıcı kimlik doğrulaması gerekli; `isInsideSecureHardware` her ikisinde okunur). **6.2'ye göre yeni:** üst seviye `o0ooOOo` ve `Oooo0` `setAttestationChallenge` ayarlar (donanım anahtar attestation'ı); `X.WGu` ayarlamaz (found). 6.2'deki "RSA-2048, SHA-512/PSS, güvenli donanım" iddiası bu nedenle eski yol için doğrulanmıştır, üst seviye yoldaki PSS anahtarının anahtar boyutu için hâlâ doğrulanmamıştır.

---

## 7. Şifreleme katmanlaması: sohbet E2E vs NPCI kimlik bilgisi blob'u

Bir ödemede iki bağımsız şifreleme katmanı yer alır ve bunlar birbirine karıştırılmamalıdır (bölüm 13):

| Katman | Korunan | Mekanizma | Kanıt |
|---|---|---|---|
| Sohbet mesajı E2E | bölüm 2'deki her alan (tutar, not, `payeeVpa` içindeki VPA, JID'ler, `MessageKey` referansları) dahil tüm `Message` proto'su | WhatsApp'ın standart Signal-protokolü/Noise oturum şifrelemesi — bu rapor kapsamı dışında, bu katman için diğer RE raporlarına bakın | burada yeniden türetilmedi |
| NPCI kimlik bilgisi/cihaz bağlama blob'u | MPIN, cihaz bağlama challenge/response, NPCI üzerinden ihraç eden banka ile değiştirilen risk-kontrolü payload'ları | cihaz bağlama için RSA-2048 (KeyStore, TEE-bağlı, `CN=NPCI_CERT`); oturum verisi için açık IV'li AES/GCM-128; challenge hash'leme için SHA-256 | bölüm 6.2, found |

İkinci katman **Hindistan/UPI'ye özgüdür** ve GraphQL çağrısının altında/öncesinde çalışır, hiçbir zaman sohbet `Message` proto'su içinde değil. Bu geçişte Brezilya Pix veya Meksika için ödemeye özgü bir AES/RSA katmanı bulunamadı (`unknown` — araştırılmadı).

---

## 8. İşlem durumu senkronizasyonu

### 8.1 Yerel nesne ve history sync (found)

`F7F`, (jenerik mesaj satırı `C13G`'den `D8X.A00(c13g)` ile alınan) bellek içi/yerel ödeme-işlemi nesnesidir. `EKY.A00`, bunu history-sync/companion export için `WebMessageInfo.paymentInfo_`/`quotedPaymentInfo_`'ya eklenen wire-seviyesinde `PaymentInfo`'ya (`DTS`, bölüm 2.8) dönüştürür.

### 8.2 Sunucudan itilen durum güncellemeleri (found, `C24410wL` "PaymentsMessageHandler"; **2.27.2.2: `X.15C`**)

İstemciye bakan push kanalı, `PaymentsMessageHandler.A0A` tarafından dispatch edilen bir `type` niteliğine sahip `<notification>` stanza'sıdır. Gözlenen `type` değerleri ve işlemleri. **(2.27.2.2)** `X.15C` içinde yeniden doğrulandı: `pay` (+ `hash`), `upi`, `fbpay`, `transaction`, `account-recovery`, `alert`, `step_up`, `merchant_status`, `merchant-update`, `kyc-state`, `alias`, `invite`, `document_verification_status`, `age_verification_update` literal'leri ve `onPaymentTransactionStatusUpdate` / `onPaymentConsumerStatusUpdate` log string'lerinin hepsi mevcuttur; orada görülen ek literal'ler: `account-info`, `account-status`, `card-update`, `onPaymentMerchantStatusUpdate`, `remittance`, `pix_underage_restricted`, `payment_status_update_action_pix_native`, `youth_age_notification` (found, işleme izlenmedi):

| `type` | İşleme |
|---|---|
| `pay` (`hash` ile) | base64 hash decode edilir, yan-liste USync yenilemesi olarak kuyruğa alınır (`EnumC21760rz.A0Q`, `C21820s6.A0N` protokol seti) — durumun kendisini taşımak yerine `WA_USYNC.md`'de belgelenen USync mekanizmasını yeniden kullanır |
| `transaction` | işlemi `C24880x6.A07` ile ayrıştırır, `onPaymentTransactionStatusUpdate`'i loglar, yerel `F7F`'i günceller, bağlı herhangi bir arayüze bir işlem hata string'i gösterir (`InterfaceC35566Fb1.BIp`) ve (flag **1746** + **5049** ile gated) ödeme sonrası eğitim dürtmesi için bir sipariş-özeti "custom item" kartı oluşturabilir |
| `upi` | `consumer_status{value,dhash}` → `onPaymentConsumerStatusUpdate` (Hindistan'a özgü tüketici-uygunluk ping'i, işlem durumundan ayrı) |
| `fbpay` | eski Meta Pay uygunluk ping'i, farklı bir offer-map anahtarıyla `upi` ile aynı handler yolu |
| `account-recovery` | `service=UPI` veya `service=BR`; Hindistan/Brezilya hesap kurtarma akışlarını yönlendirir, flag **1644**/**2000** ile gated |
| `alert`, `step_up`, `merchant_status`, `merchant-update`, `account`, `kyc-state`, `invite`, `alias`, `age_verification_update`, `document_verification_status` | çeşitli arayüz dürtmeleri/uyumluluk güncellemeleri, işlem durumu değil |

### 8.3 Senkronizasyon defteri (found, tercih-anahtarı string'leri)

`payments_all_transactions_last_sync_time`, `payments_block_list_last_sync_time`, `payments_error_map_last_sync_time_millis` — periyodik tam-liste ve hata-map senkronizasyonları mevcuttur (tüketici sınıfları bu geçişte tam olarak izlenmedi; `unknown` periyot). **(2.27.2.2)** üç anahtar da bulundu: işlemler `PaymentSettingsFragment`, `X.Jxj`, `X.15R` içinde; engel listesi `X.15E`, `X.JOM`, `X.IPt` içinde; hata map'i `X.IFM` / `X.Jfi` içinde (bölüm 12.3). Periyot hâlâ `unknown`.

---

## 9. GraphQL / MEX ödeme operasyonları

### 9.1 İki taşıma, iki şema (found)

| Şema | Taşıma | Sayı (bu build) |
|---|---|---|
| `whatsapp` (`www` katalog) | kalıcı-doc_id GraphQL POST, taşıma mekanizmasının kendisi `inferred` (bu geçişte bir HTTP/IQ çağrı noktasına kadar izlenmedi) | 81 ödeme-etiketli operasyon (2.26.41.6 sayısı). **(2.27.2.2)** www asset'inde toplam 288 operasyon vardır (2.26.49.6'da 278); research archive'in `payment` kategorisi artık 119 listeler, bu daha geniş bir gruplamadır (Caravan, Hatch abonelikleri, Wamo, wallet/autofill dahil), dolayısıyla 81 ile 119 eşit-koşullu bir büyüme rakamı değildir; eski sınırla yeniden saymadım |
| `whatsapp_mex` (`mex` katalog) | mevcut stanza bağlantısı üzerinden `w:mex` IQ (`xmlns="w:mex"`) | 1 ödeme-etiketli operasyon: `PaymentsIsAccountRecoverable` (doc_id `28800417202900855`; **2.26.41.6'dan beri değişti**, 2.26.45.10'da rotate edildi, önceki değer `27351347491148282`); mex katalogu 2.27.2.2'de 260 operasyon (found) |

Kaynak: `assets/whatsapp-android-www_client_persist_ids.json` ve `assets/whatsapp-android-mex_client_persist_ids.json`, ikisi de çalışma zamanında okunan first-party deklaratif asset'ler (2.27.2.2'de de found, bir trafik yakalamadan sonraki en güçlü seviye — doc_id değerlerinin kendisi "tested" değildir, yalnızca gönderilen asset içinde mevcut olduğu doğrulanmıştır).

### 9.2 Çağrı noktası doğrulamalı değişkenlerle temsili operasyonlar (found)

| Operasyon | doc_id | Tip | Değişkenler |
|---|---|---|---|
| `GetUpiAccounts` | `25691302307224710` | Query | `bank_code`, `device_id`, `provider_type`, `account_type` |
| `CheckUpiBalance` | `37205951525662520` | Query | `credential_fbid`, `device_id`, `mpin`, `seq_no`, `upi_bank_info`, `vpa`, `cl_version`, `device_ssid`, `request` |
| `SetUpiChangeMpin` | `27149786891388216` | Mutation | `credential_fbid`, `device_id`, `new_mpin`, `old_mpin`, `seq_no`, `upi_bank_info`, `vpa` |
| `GetUpiBankList` | `27764018976534565` | Query | `account_type`, `provider_type`, `request` |
| `GetUpiToken` | `37628063080114238` (**2.26.41.6'dan beri değişti, 2.27.2.2'de yeniden okundu**: 2.26.47.6'da rotate edildi, önceki değer `25639185495767704`) | Query | `challenge`, `device_id`, `token_type`, `provider_type` |
| `UpiCreateMandate` / `UpiAcceptMandate` | `26775212245448044` / `26786867597629452` | Mutation | paylaşılan çağıran (`C42562IuV`): `frequency_rule`, `mandate_no`, `purpose_code`, `recurrence_day`, `recurring_rule`, `ref_id`, `device_id`, `top_up_amount`, `provider_type`, `upi_banks`, `is_revocable`, … |
| `CreateEnrollment` | `27165641776466176` (**2.26.41.6'dan beri değişti, 2.27.2.2'de yeniden okundu**: 2.26.48.10'da rotate edildi, önceki değer `34570903025891763`) | Mutation | `participant_id`, `device_id` |
| `GenRaisePaymentComplaint` | `27569318002686860` | Query | `complaint_type`, `reason`, `transaction_ref_id`, `user_description` |
| `PaymentsIsAccountRecoverable` (MEX) | `28800417202900855` (**2.26.41.6'dan beri değişti, 2.27.2.2'de yeniden okundu**; önceki değer `27351347491148282`) | Query | bulunamadı (muhtemelen `{}`) |

**(2.27.2.2)** `GetUpiAccounts`, `GetUpiBankList`, `GenCreatePaymentKey`, `SetUpiChangeMpin`, `CheckUpiBalance`, `UpiCreateMandate`, `UpiAcceptMandate`, `GenRaisePaymentComplaint` doc_id'leri 2.27.2.2 asset'inden yeniden okundu ve değişmedi. `CheckUpiBalance` çağıran string'i artık `X.K3A` içindedir; bu sınıf `credential_fbid`, `device_id`, `mpin`, `vpa`, `request` değişkenlerini oluşturur; `seq_no`, `upi_bank_info`, `cl_version`, `device_ssid` diğer sınıflarda (`X.Hrr`, `X.IIV`, `X.HwT`, `X.IIR`) geçer, dolayısıyla 2.26.41.6'nın tam değişken listesi tek bir çağrı noktasında yeniden doğrulanmadı.

`CheckUpiBalance`'ın `cl_version` ile birlikte okunan bir `mpin` değişkeninin varlığı, bölüm 6.3 ile tutarlıdır: değişken adının kendisi içeriğin önceden şifrelendiğini kanıtlamaz, ancak açık bir CL protokol-sürümü string'iyle birlikte seyahat etmesi, bu değerin ancak CL alışverişinden geldiğinde mantıklı olduğunu gösterir.

**Uyarı (bir sınırlama olarak found, WhatsApp hakkında bir bulgu değil):** `GenCreatePaymentKey`, `RevokeEnrollment` ve `BrSaveCPF`'nin hepsi kaynak katalogdaki *aynı* paylaşılan çağıran sınıflara (`C42325Iq9`/`C42327IqB`, `RunnableC42211IoJ`) çözümlenir, bu da o çağıranın yakınındaki her string literal'i her üç operasyon için de "değişkenler" olarak döndürür — bu fazla toplar (örn. Pix'e özgü alanlar olan `pix_key`, UPI-adlı bir operasyon altında görünür). Bu üç özel operasyon için uzun değişken listelerini gürültülü bir superset olarak değerlendirin, doğrulanmış operasyon-başına şema olarak değil.

81 girdilik katalogdaki kalan operasyonlar (2.26.41.6; adlar yeniden kontrol edildi: listelenen tüm adlar 2.27.2.2 asset'inde hâlâ mevcuttur, `RevokeEnrollment` ve `BrSaveCPF` dahil) (tam liste: `UpiPauseMandate`, `UpiResumeMandate`, `UpiRevokeMandate`, `UpiRejectMandate`, `UpiExecuteMandate`, `GetUpiLiteDetails`, `GetUpiP2mConfig`, `GetUpiPurposeLimitingKey`, `GetUpiSmsContentAndVmn`, `PaymentReminderCreate/Get/Cancel/Stop`, `GetBillReceipt`, `GetBillerPlans`, Brezilya Pix (`GetPixInfo`, `GetPixBankList`, `GetMerchantPixInfo`, `CompletePixTransaction`, `GenPayWithPixPrecheck`), biyometrik/passkey (`Br*Passkey*`, `BrAuthorizeBiometricPayment`) ve `Wamo*` abonelik/promosyon operasyonları) doc_id'leriyle katalogdadır ama bu geçişte bireysel olarak bir çağrı noktasına karşı yeniden doğrulanmadı — varlıklarını `found` olarak değerlendirin (2.26.41.6 asset'inde literal girdilerdir) ve yukarıda listelenmedikçe tam talep şekillerini `unknown` olarak değerlendirin.

### 9.3 Ödeme operasyonları için 2.27.2.2 katalog deltası (2.26.49.6 → 2.27.2.2 asset diff'inde found)

| Operasyon | Değişiklik | Ayrıntı |
|---|---|---|
| `CreateUpiBillCheckoutSession` | eklendi, doc_id `29495333573459090` | `BillCheckoutGraphqlFlow` (Hindistan UPI fatura ödemeleri, research archive); `input` `amount`, `bill_reference_id`, `biller_payment_account_id`, `payment_type`, `request_id`, `success_url` (bir `wa.me/bill_payments` URL'si), `device_id`, `external_app_name`, `transaction_referral`, `client_tags` taşır; akış tipi `HPP_PAYMENT_LINK` (hosted payment link). Gate eden AB prop bulunamadı (`unknown`), research archive bunu dark feature olarak listeler |
| `GetUpiRecoveryConfiguration` | rotate edildi | `40357066317210847` → `29133187799715030` |

Bu diff'te hiçbir ödeme operasyonu kaldırılmadı. Bu raporda alıntılanan operasyonların önceki rotasyonları (`GetUpiToken` 2.26.47.6, `CreateEnrollment` 2.26.48.10, `PaymentsIsAccountRecoverable` 2.26.45.10) yukarıdaki satırlara katılmıştır.


---

## 10. NPCI OTP otomatik okuma kuralları (Hindistan/UPI'ye özgü)

`assets/npci/npci_otp_rules.json` (found; **2.26.41.6'dan beri değişti, 2.26.49.6 → 2.27.2.2 arasında değişmedi (research archive yeniden doğrulaması): 636 B, 7 kural**, 2.26.34.4/2.26.41.6'da 5 kuraldı), bir UPI akışı sırasında gelen bir banka/NPCI SMS'inden bir OTP'yi otomatik olarak çıkarmak için tüketilir — bu, sadece yazma kolaylığı içindir, OTP'yi üretmez, doğrulamaz veya iletmez. Tüm kurallar `sender: ["[a-zA-Z]+"]`'i (alfabetik kısa kod) ve `otp: "\d{6}"`'yi paylaşır; sadece tetikleyici ifade farklıdır. Dosya sırasıyla tetikleyiciler (2.27.2.2, found): `".*OTP for Aadhaar.*"`, `"is your OTP"`, `"OTP is"`, `"OTP for UPI"`, `"UPI PIN"`, `"one time password is"`, `"is your one time password"` (iki yeni tetikleyici `OTP for UPI` ve `UPI PIN` 2.26.49.6'ya kadar göründü; Aadhaar kuralı ilk sıraya taşındı). `"Aadhaar"`/`"AADHAAR"` içeren bir gövde `otp_type_aadhaar` SharedPreferences anahtarı altında önbelleğe alınır, aksi halde `otp_type_bank` (found, her iki tüketici).

2.27.2.2'de iki kopya ve iki tüketici gönderilir (found): eski 5 kurallı dosya `assets/cl18/npci/npci_otp_rules.json` (490 B, özgün beş tetikleyici) ve eski tüketici `com.whatsapp.npci.cl18.org.npci.upi.security.pinactivitycomponent.u` (+ `s`), ve aktif 7 kurallı dosya ile yeni tüketici `org.npci.upi.security.pinactivitycomponent.o000O0O0` (`C0315u`'nun yerini alır; ikisi de `smali_classes15` içinde, dex bölünmesi build'ler arasında kayar). **Yeni tüketicide davranış değişikliği:** her kuralın `sender` ve `message` alanlarını okur ama kuralın `otp` anahtarını asla okumaz; sabit kodlu bir regex ile çıkarır `\b(\d{4}|\d{6}|\d{8}|\d{10}|\d{12})\b` (`Pattern.compile`, `Matcher.find()`, `group(0)`), dolayısıyla kuralın `\d{6}`'sı orada uygulanmaz. Eski tüketici hane-sayısı regex'ini hâlâ `\d{` + çağıranın uzunluğu + `}` olarak, varsayılan olarak kuralın `otp`'si ile oluşturur. Gönderen ve mesaj eşleştirmesi büyük/küçük harfe duyarsız `find()`'dır (`Pattern.compile(regex, 2)`). Manifest `RECEIVE_SMS` bildirir, `READ_SMS` bildirmez; bu iznin bu akışı besleyip beslemediği `unknown`'dır, iki paketten hangisinin çalışma zamanında seçildiği de öyle (research archive, found/unknown).

---

## 11. Feature flag'ler

`PaymentsMessageHandler`'da (`C24410wL`; **2.27.2.2: `X.15C`, aşağıdaki on id'nin hepsi aynı çağrı-noktası rollerinde `X.07T.A1J`/`A0v`'yi besleyen `const/16` literal'leri olarak yeniden bulundu, found**) doğrudan okunan AB-prop id'leri, aksi belirtilmedikçe. Bölüm 2 proto alanlarının kendisini gate eden hiçbir sayısal flag id bulunamadı (bunlar wire üzerinde şartsızdır); bu geçişte bulunan tüm flag'ler sunucu push'larının veya arayüz dürtmelerinin *işlenmesini* gate eder.

| Flag | Kontrol ettiği |
|---|---|
| **1458** | sunucu bir UPI ödeme takma adını `deregistered` olarak raporladığında yerel olarak önbelleğe alınmış takma adı kaldırır |
| **1644** | UPI hesap kurtarma uygunluğu (`payments-enabled:account-recovery-enabled`) |
| **2000** | Brezilya Pix hesap kurtarma uygunluğu (`service=BR` için eşdeğer geçit) |
| **1746** + **5049** (ikisi de gerekli) | tamamlanan bir ödeme sonrası gösterilen işlem sonrası "custom item"/sipariş-özeti eğitim kartı (BIP eğitim dürtmesi) |
| **12214** | UPI hesap kurtarma sırasında FB-kullanıcı-oluşturma yolu (doğrudan kurtarma çağrısına karşı) |
| **423** | ödemeler davet-kullanıldı takibi, eski yol |
| **544** | ödemeler davet-kullanıldı takibi, ek yol (423 ile OR üzerinden birlikte kontrol edilir) |
| **20869** | hesap-kurtarma bildirimi işlenirken PSP allow-list kontrolü; eşlik eden string tercih `32353` (virgülle ayrılmış opt-in PSP listesi, sayısal bir flag değil, string-değerli bir AB prop üzerinden okunur) |

Bu geçişte Hindistan-UPI onboarding aktivite sırasını (bölüm 4) veya NPCI CL cihaz bağlama yolunu (bölüm 6) özel olarak gate eden hiçbir feature-flag id'si bulunamadı — `unknown`, yukarıdaki handler sınıfının ötesinde izlenmedi. **(2.27.2.2, research archive g18/g20/g26, smali'de spot-check edildi)** ek ödeme ilişkili AB prop'ları ve tercihler, hepsi found, varsayılanlar research archive'e göre:

| Flag / tercih | Kontrol ettiği |
|---|---|
| **1774** `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` | `IndiaUpiSimVerificationActivity` (iki yer): WA numarası SIM numarasıyla eşleşmezse ve prop true ise `Cannot read sim number, allow device binding` loglar ve `allow_undetermined_number_device_binding` ile devam eder; research archive varsayılanı true |
| **17034** (`0x428a`) `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` | fatura-ödeme backend ortam string'ini `dev` vs `prod` seçer (`X.K0L` ve diğerlerinde okunur); debug arayüzü değil; varsayılan kapalı |
| **2945** (`0xb81`) `IS_INTERNAL_TESTER` | ödeme başlatma (`X.Jv5`, iki okuma) sunucu IQ'su `get-country-override`'ı çağırabilir; varsayılan kapalı |
| tercih `psp_test_tool_enabled` | `X.JMY`'de (CL anahtar depolama yöneticisi) okunur: true ise Android KeyStore kurulumu atlanır; yalnızca okuyucu, yazıcı bulunamadı; menü handler'ının hedeflediği `IndiaUpiPspTestToolActivity` sınıfı gönderilmez |
| tercihler `pref_dogfooding_enabled`, `pref_mocking_enabled` (`X.15o`), `payments_sandbox` (`X.15R`/`X.15I`) | ödeme ülke-desteği geçersiz kılma ve `payment_dev_cycle=dev` ekleyen bir sandbox modu (string `X.IEJ`, `X.A9S` içinde mevcut); yazıcı bulunamadı, kapalı. Bunlar test kancalarıdır, kullanıcı özelliği değil |

---

## 12. Hata / red sebebi kodları

### 12.1 Protokol içi red/iptal (found)

Bölüm 2.4'te belirlendiği gibi, `declinePaymentRequestMessage`/`cancelPaymentRequestMessage` **sadece** orijinal taleple ilişkili bir `MessageKey` referansı taşır — sebep enum'u yok, serbest metin alanı yok. "reddedildi: yetersiz bakiye" veya benzeri gösteren bir istemci, bunu decline/cancel mesajının kendisinin ilettiği bir şeyden değil, **yerel** durumdan (gönderenin kendi arayüz kopyası veya ilişkilendirilmiş sonraki bir `transaction`/`PaymentInfo` durumu, bölüm 8) yapıyordur.

### 12.2 PaymentInfo durum alanları (varlık found, eşleme unknown)

`DTS.status_` (alan 4) ve `DTS.txnStatus_` (alan 10) ayrı enum-tipli alanlardır (bölüm 2.8). Ordinal→etiket eşlemeleri sadece javalite bytecode'undan kurtarılamadı (enum sabit adları, build'in `Internal.EnumVerifier` sınıflarının obfuscation'ı tarafından silinmiştir) — `unknown`. `futureproofed` (alan 8, bool), gönderenin yerel nesnesinin çözümlenebilir bir tutar/para birimi olmadığında ayarlanan kasıtlı bir kaçış kapısıdır, daha yeni bir istemcideki bir alıcının aksi halde ayrıştıramayacağı bir durumu render etmesine izin verir.

### 12.3 Sunucudan itilen hata map'i (found tercih anahtarları; tüketici 2.27.2.2'de çözüldü)

Tercih anahtarları `payments_error_code`, `payments_error_text`, `payments_error_title`, `payments_error_map_tag`, `payments_error_map_last_sync_time_millis`, hata kodlarının sabit bir istemci-tarafı enum veya string tablosuna karşı değil, **sunucu-senkronize bir map**'e (kod → başlık/metin) karşı çözüldüğünü gösterir. Bu, bir kullanıcıya gösterilen red/hata *metninin* bir uygulama güncellemesi olmadan zaman/bölgeye göre değişebileceği anlamına gelir. Bu senkronizasyonu yapan sınıf 2.26.41.6'da tanımlanmadı (`unknown`). **(2.27.2.2, found)** bu sınıf `X.IFM`'dir (log tag'ı `PAY:ErrorMapAssetManager`, fetch callback'i `X.Jfi`, `PAY:PaymentErrorMapAssetManager/triggerBackgroundFetch`): `https://static.whatsapp.net/payments/error_map?product_type=payments_p2p_fbpay&country=<c>&lg=<lang>&platform=android&app_type=CONSUMER&api_version=1` adresini indirir, dosyayı `payments_error_map.json` olarak saklar ve tercihlere `payments_error_map_tag`, `payments_error_map_last_sync_time_millis` ve `error_map_key` (`<country>_<lang>_1` tarzı) kaydeder. Taşıma düz bir statik-asset fetch'idir, GraphQL/IQ çağrısı değil; yanıt içeriği ve kod→metin araması okunmadı (`unknown`). Bu URL'nin 2.26.41.6'da zaten kullanılıp kullanılmadığı kontrol edilmedi.

### 12.4 NPCI CL katmanı başarısızlıkları (found, yapılandırılmış kod yok)

`BinderC48420LDc.BW1()` (cihaz bütünlük kontrolü), `CRH`/`CRh`/`CRi` (cihaz-sertifikası/durum doğrulama) (2.27.2.2 cl18 karşılıkları 6.4'te inferred: `X.UbX.Bb3`/`Ci5`/`Ci6`; üst seviye neslin hata yüzeyi yeniden izlenmedi) hepsi **sessizce** başarısız olur — AIDL sınırı boyunca boolean'ın ötesinde hiçbir hata kodu yüzeye çıkarmadan `false` döndürür/fırlatır. Bir CL-katmanı başarısızlığı için kullanıcıya görünen herhangi bir mesaj, bu nedenle tamamen WhatsApp tarafında boolean sonuçtan inşa edilir, NPCI tarafından sağlanan bir koddan değil (`inferred`, bölüm 6.1'deki AIDL arayüz şeklinde hata-kodu-döndüren metot olmamasıyla tutarlı).

---

## 13. Hindistan/UPI'ye özgü vs genel — açık ayrım

| Bulgu | Kapsam |
|---|---|
| `sendPaymentMessage`/`requestPaymentMessage`/`declinePaymentRequestMessage`/`cancelPaymentRequestMessage`/bölüşmeli ödeme/`PaymentInviteMessage`/`PaymentReminderMessage` proto alanları (bölüm 2) | **genel** — raydan bağımsız olarak aynı `Message` proto alanları; `payeeVpa` (bölüm 2.6) UPI-tadında olan tek alan adıdır ama alanın kendisi şemada şartsız olarak mevcuttur |
| `PaymentInfo` (`DTS`) işlem-durumu nesnesi (bölüm 2.8, 8) | **genel** yapı; `useNoviFiatFormat` ve eski `FBPAY`/`NOVI`/`PIX`/`UPI` servis kodları, aynı nesne/bildirim yolunun tüm raylar arasında paylaşıldığını gösterir |
| Ray paketleri `indiaupi`, `brazilpay`, `mexico`, `indonesia`, `upr` (bölüm 3) | paket bazında açıkça bölünmüş; `upr`/`common` raydan bağımsız, geri kalanı tek-ülkelik |
| VPA bağlama, UPI mapper akışı, onboarding aktiviteleri (bölüm 4) | **sadece Hindistan/UPI** |
| NPCI "CL" kimlik bilgisi/cihaz bağlama kütüphanesi, RSA/AES kripto, OTP otomatik okuma (bölüm 6, 7, 10) | **sadece Hindistan/UPI** — bu katmanın tamamı araştırılan kodda Pix/Meksika/Endonezya için yoktur |
| GraphQL doc_id katalogu (bölüm 9) | karma — katalogun kendisi tek bir şema altında UPI, Pix, biyometrik/passkey (Brezilya) ve raydan bağımsız (`Wamo*`, `Gen*`) operasyonları kapsar; her operasyonun kapsamı kendi adını/önekini takip eder (`Br*` = Brezilya, `Upi*`/`GetUpi*`/`SetUpi*` = Hindistan) |
| `PaymentsMessageHandler` bildirim tipleri (bölüm 8.2) | karma — `pay`/`transaction`/`alert`/`step_up`/`account` tarzı tipler jeneriktir; `upi` tipi ve `service=UPI` dalları Hindistan'a özgüdür, `service=BR` dalları Brezilya'ya özgüdür |

---

## 14. Baileys notu

Baileys-tarzı istemciler bölüm 2'deki mesaj tiplerini inşa edebilir ve ayrıştırabilir (standart `Message` üzerinde düz protobuf alanlarıdır) ve prensipte `whatsapp`/`whatsapp_mex` GraphQL doc_id'lerini el yapımı değişkenlerle çağırabilir. Bir UPI ödemesini anlamlı şekilde tamamlaya**mazlar**: bölüm 6'daki MPIN/cihaz bağlama alışverişi, resmi uygulama dışında eşdeğeri olmayan gerçek bir banka/NPCI arka uç güven ilişkisine (TEE destekli RSA anahtarı, `CN=NPCI_CERT`) bağlı, gömülü, NPCI-imzalı bir native Android bileşeni üzerinden çalışır. Bir Baileys `sendPaymentMessage`'ı, bu nedenle gerçek NPCI akışından gerçekten yetkilendirilmiş bir işlemle eşleştirilmedikçe protokol-doğru ama işlevsel olarak etkisiz bir mesajdır.

---

## 15. Hata durumları / dikkat edilmesi gerekenler

| Belirti | Sebep | Düzeltme / not |
|---|---|---|
| Decline/cancel mesajının wire'da görünür bir sebebi yok | protokol tasarımı (bölüm 2.4) — sadece bir `MessageKey` geri-referansı var | mesajın kendisinden bir sebep kodu beklemeyin; sonraki bir `transaction` bildirimi veya yerel durumla ilişkilendirin |
| `BW1()` ile gate edilen kimlik bilgisi operasyonu hata metni olmadan başarısız oluyor | cihazda StrongBox/TEE yok, veya root'lanmış | WhatsApp tarafına sadece boolean bir başarısızlık olarak yüzeye çıkar; ek loglama olmadan diğer CL başarısızlıklarından ayırt edilemez |
| `mpin`/`new_mpin`/`old_mpin` GraphQL değişkenleri decompile edilmiş bir çağrı-noktası dökümünde düz metin gibi görünüyor | bunlar CL alışverişi (bölüm 6.3) tarafından üretilir, GraphQL çağrısına doğrudan yazılmaz | çalışma zamanındaki gerçek byte'ları izlemeden düz-metin PIN iletimi varsaymayın — bu rapor bunu yaptığını iddia etmiyor |
| `GenCreatePaymentKey`/`RevokeEnrollment`/`BrSaveCPF` çok büyük, Pix-tadında değişken listeleri gösteriyor | doc_id katalog çıkarımında paylaşılan çağıran sınıfı fazla toplaması (bölüm 9.2) | gürültülü olarak değerlendirin, güvenmeden önce alan başına doğrulayın |
| `txnStatus`/`status` enum değerleri adlandırılamıyor | obfuscate edilmiş `EnumVerifier` sabit adlarını siler | çalışma zamanı string ilişkilendirmesi gerektirir (ordinallere eşlenen arayüz kaynak string'leri), bu geçişte yapılmadı |

---

## 16. Karıştırılmaması gereken ayrımlar

| Karıştırılmaması gereken | Detay |
|---|---|
| sohbet-mesajı E2E vs NPCI kimlik bilgisi blob'u (bölüm 7) | iki ayrı kripto katmanı; ikincisi sadece Hindistan/UPI'ye özgüdür ve `Message` proto'sunun tamamen dışında oturur |
| `DTS` PaymentInfo vs dört sohbet ödeme mesaj tipi | `DTS` bir history-sync/durum nesnesidir (`WebMessageInfo.paymentInfo_`), hiçbir zaman bağımsız olarak gönderilebilir bir sohbet mesajı değildir |
| `DTS` üzerinde `status` vs `txnStatus` | iki bağımsız enum, farklı taneli (granularity), bu build'de ordinal seviyesinde ikisi de opak |
| `www`/`whatsapp` şema vs `mex`/`whatsapp_mex` şema doc_id'leri | farklı taşıma (kalıcı-doc_id GraphQL POST vs `w:mex` IQ); bu build'de ödeme operasyonlarının neredeyse tamamı `www`/`whatsapp` tarafındadır |
| "UPR" raydan bağımsız onboarding vs Hindistan UPI onboarding | UPR (`com.whatsapp.payments.upr`) daha yeni, jenerik bir kabuktur; Hindistan'a özgü `indiaupi` onboarding aktiviteleri (bölüm 4) 2.26.41.6 ve 2.27.2.2'de hâlâ yan yana bulunan ayrı, daha eski, çok daha büyük bir akıştır (her iki paket de 2.27.2.2'de bulundu) |
| `org.npci.upi.security.*` vs `com.whatsapp.npci.cl18.org.npci.upi.security.*` (2.27.2.2, bölüm 6.4) | tüketici APK'sında iki paralel CL nesli; cl18 aynası daha eskidir ve kendi manifest servisi, asset'leri (`assets/cl18/*`) ve OTP kuralları vardır; sınıf id'lerini birleştirmeyin |
| NPCI "Common Library" (`org.npci.upi.*`) vs WhatsApp'ın kendi `com.whatsapp.payments.*` kodu | ilki kendi AIDL yüzeyine sahip üçüncü taraf gömülü bir bileşendir; WhatsApp kodu sadece onu başlatır ve opak bir string/bundle'ı geri okur |

---

## 17. Tam akış (Hindistan UPI, para gönderme durumu)

(2.27.2.2: diyagramdaki sınıf id'leri ve CL metot adları 2.26.41.6 olanlardır, bkz. bölüm 1.1 ve 6.4; dizilimin kendisi yeniden izlenmedi ve akış kısmen `inferred`'dir.)

```
[Payer chat]                 [WhatsApp client]                    [NPCI CL component]            [NPCI / Issuer bank]
     │ tap "Pay"                    │                                      │                             │
     ▼                              ▼                                      │                             │
 open IndiaUpiSendPaymentActivity → IndiaUpiSendPaymentToVpaFragment       │                             │
     │                              │ amount/VPA/note entered              │                             │
     │                              ▼                                      │                             │
     │                     CLRemoteService.Acc(keyCode, keyXmlPayload,     │                             │
     │                       controls, configuration, salt, payInfo, …) ──►│                             │
     │                              │                                GetCredential activity (PIN pad)    │
     │                              │                                      │ user enters MPIN            │
     │                              │                             AZO(): RSA/AES challenge-response ────►│
     │                              │                                      │◄──── signed/verified ────── │
     │                              │◄──── opaque credential blob ─────────│                             │
     │                              │                                      │                             │
     │                     build RequestPaymentMessage / SendPaymentMessage (section 2)                  │
     │                              │ amount, note, requestMessageKey, background                        │
     │                              ▼                                                                     │
     │                     chat E2E encrypt, send as normal <message>                                    │
     │                              │                                                                     │
     │                     CheckUpiBalance / SetUpiChangeMpin / mandate GraphQL op ─────────────────────► │
     │                              │          (credential_fbid, device_id, mpin blob, vpa, seq_no)       │
     │                              │◄──────────────── result / error (section 12.3 error map) ────────── │
     ▼                              ▼                                                                     │
[Payee chat]            server pushes <notification type="transaction"> ──────────────────────────────── │
     │                              │  PaymentsMessageHandler.A0A updates local F7F,                      │
     │                              │  EKY.A00 builds PaymentInfo (DTS) for history sync                  │
     ▼                              ▼
 status shown in chat        transaction row updated, payments_all_transactions_last_sync_time bumped
```

---

## 18. Bilinmeyenler

| Konu | Sebep |
|---|---|
| ~~`splitPaymentMessage`, `splitPaymentUpdateMessage`, `paymentReminderMessage` için üst seviye `Message` alan numaraları~~ | **çözüldü (2.27.2.2)**: 125 / 128 / 124 (bölüm 2.1, proto çıkarımından; 2.26.41.6 çıkarımında aynı numaralar) |
| `DTS.status_`/`txnStatus_` enum etiket eşlemesi | obfuscate edilmiş `EnumVerifier`, sabit adları silinmiş |
| `whatsapp`-şemalı (`www`) kalıcı-doc_id GraphQL çağrıları için tam taşıma mekanizması | bu geçişte bir HTTP/IQ çağrı noktasına kadar izlenmedi; her yerde `inferred` olarak işaretlendi |
| ~~`payments_error_map_*` sunucu-senkronize hata map'i için tüketici sınıf(lar)ı~~ | **çözüldü (2.27.2.2)**: `X.IFM` / `X.Jfi`, bölüm 12.3; map'in içeriği ve arama kodu `unknown` kalır |
| `mexico`/`indonesia`/`dcp`/`phoenix` paket içeriği | paket varlığı doğrulandı, içeriği araştırılmadı |
| GraphQL `mpin`/`new_mpin`/`old_mpin` değişkenlerinin halihazırda NPCI-şifreli bir blob mu taşıdığı yoksa ek korumanın sadece TLS seviyesinde uygulanıp uygulanmadığı | CL akışının amacından çıkarıldı, gerçek çalışma zamanı byte içeriği incelenerek doğrulanmadı |
| Hindistan-UPI onboarding sırasını veya CL cihaz bağlama yolunun kendisini gate eden feature-flag id'leri (varsa) | araştırılan sınıflarda bulunamadı; **(2.27.2.2)** yalnızca `1774` cihaz-bağlama ön-kontrol gevşetmesi (bölüm 11) bilinir |
| `npci_otp_rules.json` ve `.properties` CL asset'lerinin `2.26.34.4` ile `2.26.41.6` arasındaki byte-byte sürekliliği | yeniden diff edilmedi. **(2.27.2.2)** geçersiz: aktif OTP asset'i artık 5 kurallı dosya değildir (bölüm 10) ve CL asset'leri eski bir `cl18/` seti artı büyümüş bir üst seviye set olarak bulunur (research archive: `version.properties` 14 fragment anahtarı, `cl-messages` `l30` 15 `credType` değeri listeler); 34.4 kopyaları `cl18/*` olarak korunmuştur |
| CL neslinin (üst seviye vs `cl18`) ödeme akışının çalışma zamanında hangisine bağlandığı; üst seviye anahtar boyutları/hata yüzeyi | 2.27.2.2'de izlenmedi (bölüm 6.4) |
| 2.27.2.2'de `status`/`txnStatus`/`Split participant status`/`occasion` enum etiketleri | hâlâ silinmiş (`Dc9`, `DeS`, `DeY`, `DdP` yalnızca sentezlenmiş sıfır değerini taşır) |
| Gerçek trafik / canlı işlem davranışı | sadece statik analiz, trafik yakalama yok, canlı işlem gerçekleştirilmedi |

---

## 19. 2.27.2.2 yeniden doğrulama özeti

2.27.2.2 tüketici apktool ağacına, 2.27.2.2 proto çıkarımına ve persist-id asset'lerine karşı statik spot-check; canlı bir sunucuda test edilen veya wire üzerinde yakalanan hiçbir şey yok. Business 2.27.2.2 yalnızca CL asset'leri ve paket listesi için kontrol edildi.

| Alan | Sonuç | Seviye |
|---|---|---|
| Proto alan numaraları ve adları, bölüm 2.1-2.8 (16/22/23/24/44, 124/125/128, tüm alt mesaj alanları) | değişmedi; 2.26.41.6'dan beri `SendPaymentMessage` üzerine `gift` (6) eklendi; wire tipleri düzeltildi (uint64/uint32/fixed32); obfuscate edilmiş id'lerin hepsi rotate edildi (1.1) | found |
| Bölüm 4, 5, 9'daki doc_id'ler | 13'ün 13'ü yeniden okundu; 3'ü 2.26.41.6 değerlerinden farklı (`GetUpiToken`, `CreateEnrollment`, `PaymentsIsAccountRecoverable`), 10'u değişmedi; `CreateUpiBillCheckoutSession` eklendi, `GetUpiRecoveryConfiguration` rotate edildi | found |
| Push handler tipleri ve AB id'leri 1458/1644/2000/1746/5049/12214/423/544/20869/32353 | hepsi `X.15C` içinde aynı rollerle mevcut | found |
| NPCI CL katmanı | yapısal olarak yeniden düzenlendi: eski `cl18` aynası artı `:npci` içinde üst seviye nesil (6.4); `2.3-v1.8`, bundle anahtarları, `CN=NPCI_CERT` hâlâ mevcut | found; sınıf eşlemesi inferred |
| OTP kuralları | 7 kural, sabit kodlu çok-uzunluklu regex'li yeni tüketici (bölüm 10) | found |
| Hata-map tüketicisi | çözüldü (`X.IFM`) | found |
| Yeniden doğrulanmadı | `F7F`/`EKY.A00` ve USync id'leri (8.1, 8.2), 9.2'deki paylaşılan-çağıran id'leri, bölüm 4'teki aktivite gezinme sırası, Meksika/Endonezya/dcp/phoenix içerikleri, `status`/`txnStatus` etiketleri, bölüm 17 dizilimi | n/a |
