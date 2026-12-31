<!-- src-sha1: 6d5a694a393f9495d5161e537d7a9c3a77f7c840 -->
# WhatsApp Teen Hesabı Sponsor Onayı — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** `com.whatsapp.vpc.sponsor` paketi — bir reşit olmayanın ("teen") WhatsApp hesabı için bir ebeveyn/vasi ("sponsor") inceleme ekranı, navigasyon modeli, sponsor-tarafı yaş-doğrulama kapısı, üç sonuç ekranı (onaylandı/reddedildi/incelenemiyor), reddetme üzerine `account_deletion_time_ms` sonucu, neyin erişilebilir/wire-ile-izlenebilir olduğu ve olmadığı, 2.26.48.10'dan 2.27.2.2'ye yeniden yazım (native onay istemi, MEX operasyonları, Family Center giriş linki, teen-tarafı paketi; bölüm 12), ve `WA_MANAGED_ACCOUNT.md`'nin ebeveyn-denetimi sisteminden farkı

---

> **Sürüm notları.** Bölüm 1-11, `2.26.45.10`'a karşı yazılmıştır; değişen her iddia satır içinde `(changed in 2.27.2.2: ...)` / `(2.26.48.10: ...)` ile etiketlenmiştir ve birleştirilmiş güncel durum bölüm 12'dedir. Obfuscate edilmiş id'ler (`X/B18`, `X/CaB`, `LX/CvW`, `X/CS*`) `2.26.45.10` id'leridir ve rotasyona uğramıştır; yalnızca o sürüm için gösterildiği gibi tutulmuştur. **2.27.2.2 yeniden doğrulandı (2026-12-31, statik, research archive'in 2.27.2.2 yeniden doğrulamasına ve consumer ile Business ağaçlarında bir smali spot-check'ine karşı):** manifest export durumu, MEX doc_id'leri, başlatma key'leri, paket düzeni, scope literalleri. Yeniden doğrulanmadı: bkz. bölüm 10.

---

## 1. Bu ne

`2.26.45.10`'da yeni (`2.26.41.6` baseline'ında yok): `com.whatsapp.vpc.sponsor` altındaki dört sınıf (changed in 2.27.2.2: paket artık tam bir native akıştır, birkaç dex dosyasına yayılmış dokuz+ sınıf ve bir teen-tarafı paketi, bkz. bölüm 12),
bir ebeveyn/vasinin bir reşit olmayanın WhatsApp hesabı hakkında verdiği tek-seferlik bir inceleme
kararını uygular — onayla, reddet, veya inceleyemediğini bildir. Bu, mevcut `WA_MANAGED_ACCOUNT.md`
ebeveyn-denetimi ürününden yapısal olarak farklıdır (aşağıdaki bölüm 8 farkı ortaya koyar); Meta'nın
Instagram ve Facebook için zaten gönderdiği aynı teen-hesabı-güvenliği desenini WhatsApp'ın benimsemesi
olarak okunuyor: bir vasinin, bir reşit olmayanın hesap sahibi olmasına onay vermesi gerekiyor, reddetme
üzerine bir hesap-silme sonucu ile.

"VPC" istemcinin hiçbir yerinde açılmıyor; "Verified Parent/guardian Consent" (Doğrulanmış
Ebeveyn/Vasi Onayı), özelliğin şekli göz önüne alındığında en makul okumadır — **inferred**, found
bir string açılımı değil.

| Varlık | Sınıf | Rol |
|---|---|---|
| Host ekranı | `VpcSponsorActivity` | export edilmemiş, intent-filter yok (2.27.2.2'de yeniden doğrulandı, found); başlatma mekanizması 2.26.45.10'da çözülmemiş (§6), (changed in 2.27.2.2: `Intent` kodda inşa edilir ve export edilmiş bir Family Center link activity'si vardır, §12.3) |
| View model | `X/B18` | gerekli başlatma argümanlarını tutar, yaş-kapısını çalıştırır, navigasyonu sürer (2.26.45.10 id'si; changed in 2.27.2.2: okunabilir `VpcSponsorNavigationViewModel` + `VpcSponsorConsentViewModel`, §12.1) |
| Nav/sonuç dispatcher'ı | `X/CaB` | (2.26.45.10; 2.26.48.10'dan beri bu özelliğin yolunda değil) paylaşımlı sınıf (ilgisiz yaş-doğrulama `ConsentFlowActivity`'si ve `WamoSubActivity`'yi de besler); `VpcSponsorActivity` olaylarını ele alan dal bu raporun izlediği şeydir |
| Onaylandı sonucu | `VpcSponsorApprovedFragment` | onay üzerine gösterilir |
| Reddedildi sonucu | `VpcSponsorDeclinedFragment` | reddetme üzerine gösterilir; silme geri sayımını gösterir |
| İncelenemiyor sonucu | `VpcSponsorCannotReviewFragment` | sponsor incelemek için doğrulanamadığında gösterilir |

Tüm bulgular decompile edilmiş APK'nın statik analizidir (`apktool` smali decode; büyük build'ler için
bu reponun güvenlik uygulamasına göre tam-APK JADX çalışması yok). Buradaki hiçbir şey wire üzerinde
yakalanmamış veya çalışma zamanında çalıştırılmamıştır. Kanıt kademeleri: **found** = smali'de doğrudan
okundu (bir literal string, alan veya sınıf); **inferred** = onu adlandıran bir literal olmadan kod
yapısından çıkarıldı; **unknown** = bu geçişte çözülmedi.

Aynı dört sınıf, alan/string düzeninde byte-byte değişmeden, `com.whatsapp.w4b`'de (WhatsApp Business)
`2.26.45.7`'de mevcuttur — sınıf varlığıyla **found**; bağımsız olarak yeniden izlenmemiştir, aşağıdaki
consumer-build izinin geçerli olduğu varsayılmıştır. (2.27.2.2: Business `2.27.2.2` aynı sponsor sınıflarını taşır — Activity, Navigation/Consent ViewModel'leri, `VpcRequestResolverImpl`, Consent/ConfirmAge/Loading/CannotReview/Approved/Declined/NotSaved fragment'leri, Policies sheet, Unavailable dialog — artı `vpc/teen` ve `vpc/mex`, ve export edilmiş `WhatsAppVpcEntryActivity`; yalnızca sınıf ve manifest varlığıyla **found**, izlenmedi.)

---

## 2. Navigasyon modeli

(Changed in 2.27.2.2: bu bölüm `2.26.45.10` modelini anlatır. Sealed tip `2.26.48.10`'da `VpcSponsorNavigation` (`LX/5XO`, 9 durum) ile değiştirildi; 2.27.2.2'de durum sınıfları yeniden rotasyona uğradı (2.26.49.6 itibarıyla `X/5V2`, `X/5V6`, `X/5VB`...) ve `ConsentNoticeScreen` artık `ConsentScreen`'dir. Bkz. §12.2.)

Ekran, kendi `toString()` literalleriyle (found, 2.26.45.10) tanımlanan yedi uygulamaya sahip, sealed bir
destinasyon tipi tarafından (`LX/CvW`, sınıf varlığıyla found; arayüzün kendisi kendini-adlandıran
hiçbir string taşımıyor) sürülür:

| Sınıf | `toString()` | Ne yapar |
|---|---|---|
| `X/CSM` | `"AgeCollectionScreen"` | Meta'nın paylaşımlı çapraz-uygulama yaş-doğrulama akışına yönlendirir |
| `X/CSO` | `"ConsentNoticeScreen"` | gerçek onayla/reddet istemi — **bu paketin hiçbir yerinde render edilmiyor** (2.26.45.10'da), bkz §4 (changed in 2.26.48.10/2.27.2.2: `VpcSponsorConsentFragment` tarafından native olarak render edilen `ConsentScreen` ile değiştirildi) |
| `X/CSN` | `"ApprovedScreen"` | `VpcSponsorApprovedFragment`'i gösterir |
| `X/CSS` | `"DeclinedScreen(accountDeletionTimeMs=...)"` | `VpcSponsorDeclinedFragment`'i gösterir; bir `long` silme zaman damgası taşır |
| `X/CSR` | `"CannotReviewScreen(teenName=...)"` | `VpcSponsorCannotReviewFragment`'i gösterir; reşit olmayanın görünen adını taşır |
| `X/CSP` | `"ErrorExit"` | `vpc_sponsor_error_exit_dialog` dialog tag'ini gösterir, kapatıldığında activity'yi sonlandırır |
| `X/CSQ` | `"Exit"` | activity'yi hemen sonlandırır |

---

## 3. Gerekli başlatma argümanları ve sponsor yaş-kapısı

(Changed in 2.27.2.2: `vpc_teen_name` ve `vpc_account_deletion_time_ms` artık smali ağacında, res'te, assets'te veya manifest'te hiçbir yerde geçmiyor (found, negatif). Güncel başlatma key'leri `vpc_request_id` (gerekli), `vpc_chat_jid` ve `navigation`'dır; reşit olmayanın adı ve silme bilgisi fragment argümanlarına taşındı. Aşağıdaki `ContextualAgeCollectionRepository.A06()` üç-yönlü kapısına artık `com.whatsapp.vpc.*` içinden referans verilmiyor (found, negatif); durum makinesi artık `ResolvingRequest`'te açılıyor. §12.1-12.2.)

`X/B18`'in constructor'ı (found, 2.26.45.10), activity'nin saved-state/navigasyon argümanlarından üç key okur,
ikisi gereklidir — eksik bir değer `IllegalStateException("Required value was null.")` fırlatır:

| Key | Tip | Notlar |
|---|---|---|
| `vpc_teen_name` | `String` | gerekli; reşit olmayanın görünen adı, daha sonra cannot-review ekranının bundle'ına düz `teen_name` olarak kopyalanır |
| `vpc_account_deletion_time_ms` | boxed sayı (`.longValue()`) | gerekli-mevcut, ama buradan okunan değer **atılır** — constructor bytecode'u okunarak doğrulandı, local hiçbir zaman bir alana saklanmıyor. Reddetme ekranının gerçekte gösterdiği sayı, incelemenin sonucu bir `DeclinedScreen` destinasyonu ürettiğinde daha sonra ayarlanan ayrı bir `X/CSS.A00` alanından gelir |
| `navigation` | nullable, `X/CSM.A00`'a karşı karşılaştırılır | eğer mevcut ve `AgeCollectionScreen` değilse, başlangıç destinasyonunu doğrudan tohumlar (örn. devam ettirilmiş/yeniden başlatılmış bir akış) |

Eğer bir başlangıç destinasyonu tohumlanmamışsa, `B18`,
`Lcom/whatsapp/dobverification/ContextualAgeCollectionRepository;->A06()Ljava/lang/Boolean;`'ı çağırır —
**nullable** bir boolean (found):

- **`null`** → `AgeCollectionScreen`'e navigasyon. Paylaşımlı `X/CaB` dispatcher'ı, bu durum için bir
  **Bloks yaş-doğrulama ekranı** başlatır — ilgisiz `ConsentFlowActivity`'nin kayıt-zamanı yaş
  kontrolleri için kullandığı aynı kod yolu (log satırı `"ConsentFlowActivity/navigate/launch Bloks age
  verification screen"`, paylaşımlı sınıfta found, vpc-özgü değil, ama vpc-sponsor'ın `AgeCollectionScreen`
  durumunun eriştiği dal).
- **`true`** → `ConsentNoticeScreen`'e navigasyon.
- **`false`** → `CannotReviewScreen(teenName)`'e navigasyon.

Bloks ekranı geri `VpcSponsorActivity.onAgeCollectionResult(ContextualAgeCollectionUsecaseApi$CACResult)`
üzerinden rapor eder (found, tam imza; 2.27.2.2'de `X/RhQ` method-reference descriptor'ı ve `...age collected` / `collected without an age` / `dismissed` log'ları üzerinden yeniden doğrulandı; aşağıdaki `CACResult` alt-tipi başına yönlendirme yeni durum makinesine karşı yeniden izlenmedi), aynı üç-yönlü kararı düz bir boolean yerine `CACResult`
alt-tipinden yeniden çalıştırır: bir boolean taşıyan bir sonuç yukarıdaki `true`/`false` dallarına
yeniden girer; kapatılmış/bloklanmış bir sonuç `Exit`'e yönlendirir; yaş-mevcut-değil veya başarısız
bir sonuç `ErrorExit`'e yönlendirir.

**Yorum (inferred, istemci-içinde adlandırılmamış):** *sponsor* — reşit olmayan değil — onayla/reddet
istemini görmeden önce Meta'nın paylaşımlı çapraz-uygulama yaş-doğrulama kontrolünü geçmelidir.
Bunu tamamlayamayan veya tamamlamak istemeyen bir sponsor hiçbir zaman gerçek onay kararına
ulaşmaz; yaş kontrolünün nasıl sonuçlandığına bağlı olarak `CannotReviewScreen`, `Exit` veya
`ErrorExit`'e yönlendirilir.

---

## 4. Onayla/reddet istemi bu paket tarafından render edilmiyor (yalnızca 2.26.45.10)

(Changed in 2.27.2.2: **tersine döndü.** `2.26.48.10`'dan beri istem bu paketteki native bir `VpcSponsorConsentFragment`'tır (found, consumer ve Business 2.27.2.2'de mevcut) ve `2.26.49.6`'dan beri akış adlandırılmış MEX operasyonlarına bağlanmıştır (§12.4). Aşağıdaki sonuç yalnızca `2.26.45.10` için geçerlidir.)

`X/CaB`'nin `ConsentNoticeScreen` dalını okuyarak (found, tam bytecode): bu duruma ulaşıldığında, kod
navigasyon `StateFlow`'unun *mevcut* değerini `ConsentNoticeScreen`'e karşı yeniden kontrol eder —
ve hâlâ eşleşiyorsa, hiçbir şey render etmeden hemen `ErrorExit`'e yönlendirir. `com.whatsapp.vpc.sponsor`
veya izlenen `X/CaB` dalının hiçbir yerinde bu duruma hiçbir fragment, activity veya Bloks başlatması
bağlanmamıştır.

**Sonuç (inferred):** sponsorun üzerinde işlem yaptığı gerçek onayla/reddet UI'si bu paketten erişilebilir
native kod değildir. Yaş-kapısının da Bloks-güdümlü olması göz önüne alındığında, en tutarlı açıklama,
`VpcSponsorActivity` başlamadan *önce* başlatılan sunucu-render'lı bir Bloks ekranıdır, bu activity
sadece **sonucu** — onaylandı, reddedildi veya incelenemiyor — alıp eşleşen terminal fragment'i
göstermektedir. Bu geçişte onayla/reddet gönderiminin kendisi için hiçbir GraphQL/MEX operasyon adı
veya Bloks ekran id'si bulunamadı. **Unknown** (2.26.45.10; karar operasyonu artık adlandırılmış, §12.4).

---

## 5. Terminal sonuç ekranları

(Changed in 2.27.2.2: üç fragment hâlâ mevcut. `account_deletion_time_ms` tüm ağaçtan kalktı; Declined/Consent fragment argümanları artık `teen_name`, `shows_account_deletion` (boolean), `request_scope`, `requester_app`, `requester_account_id`'dir (found, `X/RTg`, `X/RWz`, `X/OjO` içinde), dolayısıyla aşağıdaki "silme geri sayımı" okuması **2.27.2.2 için doğrulanmadı**. `VpcSponsorCannotReviewFragment` `2.26.48.10`'dan beri artık `teen_name` almıyor. Approved/Declined fragment'leri ince (her biri 227 smali satırı, `const-string` literali yok, inflate id'si bir interface çağrısıyla). Aşağıdaki tablo ve metin `2.26.45.10`'u anlatır.)

| Ekran | Okuduğu | Gösterdiği | Fragment'in kendi içindeki ağ çağrısı |
|---|---|---|---|
| `VpcSponsorApprovedFragment` | kendi argümanlarından hiçbir şey | başlık görseli, başlık/gövde metni, gövde içinde tıklanabilir bir `"manage"`-etiketli span, bir `"Done"` butonu | bulunamadı |
| `VpcSponsorDeclinedFragment` | `account_deletion_time_ms` (long, Fragment-arg bundle, `CSS.A00`'dan ayarlanır) | başlık görseli, başlık, silme zamanı **bir göreceli/süre string'i olarak biçimlendirilmiş** gövde metni (`LX/0Fg;->A05(LX/0Fc;J)Ljava/lang/String;` ile, çıplak bir zaman damgası değil), bir `"Done"` butonu | bulunamadı |
| `VpcSponsorCannotReviewFragment` | `teen_name` (String, Fragment-arg bundle, `CSR.A00`'dan ayarlanır) | başlık görseli, reşit olmayanın adını interpole eden başlık, gövde metni, kapatan bir `"OK"` butonu | bulunamadı |

**`account_deletion_time_ms`'in pratikte ne anlama geldiği:** reddetme ekranı bu değeri bir
göreceli-süre formatlayıcısı üzerinden biçimlendirir ve onu "kalan zaman" olarak gösterir, yani bu,
görüntüleyene silmenin zaten gerçekleştiğine dair bir bildirim değil **bir geri sayım** olarak
sunulur — formatlayıcı çağrısından found. Reddetmenin sunucu tarafında silmeyi gerçekten
*zamanladığı* mı, yoksa bu ekran render edildiğinde silmenin zaten hareket halinde olduğu mu
**unknown**'dır: bu paketteki hiçbir fragment kendi ağ çağrısını yapmaz; değer sadece ekranın
gösterdiği bir başlatma/navigasyon argümanı olarak gelir.

Bu üç ekranın tüm gövde metni (bu build'in `res/values/strings.xml`'inde `str5e24`-`str5e2c`)
literal yer-tutucu Lorem-ipsum metnidir — bu bir beta build'dir; düzen ve veri-bağlama found'dur,
nihai gönderilen metin **unknown**'dır. (2.27.2.2: CannotReview, NotSaved ve Policies ekranları hâlâ Lorem-ipsum string'leri kullanıyor, found.)

---

## 6. Giriş noktası — çözülmemiş (2.26.45.10)

(Changed in 2.27.2.2: kısmen çözüldü. `X/Z1h` ve `X/Qrp`, başlatma `Intent`'ini `setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` ile inşa eder — string sınıf adıyla, aşağıdaki negatif grep'in bunu kaçırmasının nedeni budur — ve `vpc_request_id`'yi koyar (`Qrp` ayrıca `vpc_chat_jid`). Export edilmiş `WhatsAppVpcEntryActivity`, `Z1h`'ye referans verir. §12.3. `Qrp` çağıranları izlenmedi.)

`VpcSponsorActivity`, manifest'te `<intent-filter>` olmadan `android:exported="false"` olarak
deklare edilmiştir (found). Literal navigasyon-argümanı key'leri için (`vpc_teen_name`,
`vpc_account_deletion_time_ms`) ve `VpcSponsorActivity`'nin kendi dört sınıfı ile paylaşımlı
`X/CaB`/nav-altyapı yardımcı sınıfları dışında herhangi bir inşası için repo-çapında bir arama,
**decode edilmiş smali ağacının hiçbir yerinde hiçbir sonuç** vermiyor — negatif, found bir sonuç.

**Inferred:** bu istemcide hiçbir şey başlatma `Intent`'ini statik olarak inşa etmiyor. Bu
uygulamada başka yerlerde push-güdümlü navigasyonun nasıl çalıştığıyla tutarlı, en makul açıklama,
hedef activity'yi ve ekstralarını hardcoded bir çağrı noktasından değil çalışma zamanında push
payload verisinden çözen sunucu-güdümlü bir bildirim eylemidir — ama bu geçişte böyle bir dispatcher
tanımlanmamıştır. Bir sponsorun gerçekte nasıl bildirildiği ve bu ekrana yönlendirildiği **unknown**'dır.

---

## 7. Ağ yüzeyi

(Changed in 2.27.2.2: akış artık üç adlandırılmış MEX operasyonuna referans veriyor, §12.4. Aşağıdaki ifade `2.26.45.10` için geçerlidir.)

Akışın herhangi bir adımı için bu pakette hiçbir yerde hiçbir GraphQL/MEX operasyon adı, Bloks ekran
id'si veya binary-stanza `xmlns`'i bulunamadı: bir sponsoru bekleyen bir inceleme olduğu konusunda
bildirmek için değil, yaş-kapısı için değil (inferred Bloks, yakalanmış ekran id'si yok),
onayla/reddet gönderiminin kendisi için değil (§4), reddetme üzerine hesap-silme geri sayımını
gerçekte tetikleyen şey için değil. Bu akıştaki ağ-şekilli her şeyin, adlandırılmış, persisted bir
GraphQL/MEX query'si yerine Bloks'a binmesi inferred'dir — bu istemcide Meta'nın çapraz-uygulama
yaş-doğrulama araçlarının kalanının çalışma şekliyle tutarlı — ama bunların hiçbiri için bir
operasyon veya ekran tanımlayıcısı yakalanmadı.

---

## 8. Ayırt edilmesi gereken noktalar

### 8.1 vs. `WA_MANAGED_ACCOUNT.md` ("Managed account")

| `vpc.sponsor` (bu rapor) | `managedaccount.*` / PAA / PMA / PMTA (`WA_MANAGED_ACCOUNT.md` §2-8) |
|---|---|
| **Tek-seferlik bir inceleme kararı**: belirli bir reşit olmayanın hesabını onaylama, reddetme veya inceleyememeyi bildirme | Bağımsız olarak kayıtlı iki hesap arasında **devam eden bir denetim ilişkisi** |
| 2.26.45.10'da hiçbir `w:mex` operasyonu bulunamadı (changed in 2.27.2.2: `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent`, §12.4); inferred Bloks, yakalanmış operasyon/ekran id'si yok | doc_id'lere sahip, `whatsapp-android-mex` schema'lı dokuz adlandırılmış `w:mex` `ManagedAccount*` operasyonu |
| Bu pakette hiçbir yerel ilişki kaydı bulunamadı | Yerel `ManagedAccountConnection` satırı (`connectionLid`, `role`, `linkTs`, `connectionPnJid`, ...) |
| Reddetme, **reşit olmayanın hesabının kendisi** için bir `account_deletion_time_ms` sonucu üretir | Bağlantıyı kaldırma (`ManagedAccountRevokeLinkingMutation`) denetimi sona erdirir; hiçbir hesap silinmez |
| Rol enum'u yok; sponsor basitçe "incelemecidir" | `EnumC08540Ng`: `NONE`/`DEPENDENT`/`SPONSOR`/`SPONSOR_ADMIN` |
| Giriş noktası 2.26.45.10'da çözülmemiş; activity export edilmemiş, deep link yok (changed in 2.27.2.2: `familycenter.meta.com` üzerinde export edilmiş `WhatsAppVpcEntryActivity`, §12.3) | Giriş noktası uygulama-içi bir deep link'tir (`ManagedAccountSponsorOnboardingViewModel`) |
| `managedaccount.*`/`pma.*`/`pmta.*` ile hiçbir sınıf, paket veya string paylaşmıyor | — |

Her iki paketteki hiçbir kod diğerine sınıf veya string ile referans vermiyor (2.27.2.2'de yeniden doğrulandı: tüm `com/whatsapp/vpc` dizinleri üzerinde grep hiçbir `managedaccount` referansı bulmuyor; yeni `ManagedAccountAcknowledgeTransitionMutation`/graduation operasyonları sponsor paketi tarafından kullanılmıyor, found negatif). Bir `vpc.sponsor`
onayının daha sonra bir `managedaccount.*` ilişkisi oluşturup oluşturmadığı veya onunla etkileşip
etkileşmediği izlenmedi; **unknown**.

### 8.2 vs. normal hesap oluşturma

Normal WhatsApp kaydı (`WA_ACCOUNT_LESS_SURFACE.md` / standart SMS/email OTP akışı), hiçbir vasi-inceleme
adımına sahip değildir; bir hesap, kendi sahibi kaydı tamamladığında aktif hale gelir. `vpc.sponsor`,
bazı bir tetikleyici (çözülmemiş, §6) ile hesabın devam eden varlığı arasına — farklı bir kişi
tarafından, farklı bir cihazda tutulan — harici bir onay kapısı sokar, reddetmenin bir silme sonucu
taşımasıyla. Bir hesabın en baştan bu vasi-inceleme durumuna neyin yönlendirdiği (kayıt sırasındaki
yaş, cihaz-üzerinde bir yaş sinyali, daha sonraki bir yeniden-sınıflandırma) bu pakette bulunamadı
ve **unknown**'dır.

---

## 9. Baileys / velowa erişilebilirlik notu

(Changed in 2.27.2.2: üç `VpcXxxConsent` MEX doc_id'si ve bir `vpcRequestMessage = 139` mesaj alanı mevcut, §12.4-12.5; istek/yanıt şekilleri `unknown` ve burada hiçbir şey canlı çalıştırılmadı. Aşağıdaki paragraf 2.26.45.10 ifadesidir.)

Bu akıştaki hiçbir şey, sadece-wire bir üçüncü-taraf istemci için erişilebilir değildir. Onayla/reddet
kararının kendisi, sponsorun kendi first-party istemcisinin render ettiği sunucu-render'lı bir Bloks
ekranı olarak inferred'dir (§4) — velowa'nın gönderebileceği veya gözlemleyebileceği bir mesaj, IQ veya
adlandırılmış GraphQL/MEX mutation'ı değildir. Sponsor-tarafı yaş-doğrulama kapısı (§3) da aynı şekilde
Bloks-güdümlüdür. Bu akışın herhangi bir parçası için bu build'in kataloglarında hiçbir doc_id, MEX
operasyon adı veya binary-node `xmlns`'i mevcut değildir. Burada uygulanacak hiçbir şey yoktur; bu
bölüm bunu ima edilmiş bırakmak yerine açıkça kaydetmek için var.

---

## 10. Bilinmeyenler

2.27.2.2'deki durum satır başına sağ sütundaki notlardadır; "not re-verified 2.27.2.2" işaretli satırlar yeniden izlenmedi. Eklenen satırlar sondadır.

| Konu | Neden |
|---|---|
| "VPC"'nin açılımı | istemci-içinde hiçbir zaman açılmamış; Verified Parent/guardian Consent olarak inferred |
| `VpcSponsorActivity`'yi neyin başlattığı ve navigasyon argümanlarını ayarladığı | decode edilmiş ağacın hiçbir yerinde statik bir çağrı noktası bulunamadı; export edilmemiş, intent-filter yok |
| Onayla/reddet gönderiminin kendisi (ağ operasyonu, ekran id'si) | bu pakette uygulanmamış; inferred Bloks, yakalanmış tanımlayıcı yok |
| Reddetmenin sunucu tarafında silmeyi zamanlayıp zamanlamadığı, yoksa geri sayımın salt bilgilendirici mi olduğu | `VpcSponsorDeclinedFragment`'te ağ çağrısı yok; silmenin bu ekran render edildiğinde zaten sunucu tarafında başlatılmış olduğu varsayılıyor |
| Bir reşit olmayanın hesabını en baştan vasi incelemesine neyin yönlendirdiği | izlenmedi; bu pakette hiçbir tetikleyici koşul bulunamadı |
| Varsa, `managedaccount.*` ile ilişki | her iki yönde de çapraz referans bulunamadı |
| Tüm `vpc.sponsor` string'lerinin nihai gönderilen metni | bu beta build, Lorem-ipsum yer-tutucu metni gönderiyor |
| `ContextualAgeCollectionRepository.A06()`'nın null/true/false durumlarının "unknown/yeterli/yetersiz" ötesindeki tam semantiği | sadece kontrol akışından inferred; hiçbir alan veya enum adı bulunamadı |
| Gerçek trafik | sadece statik analiz; hiçbir şey çalışma zamanında yakalanmadı veya çalıştırılmadı |
| (2.27.2.2) `VpcRedeemConsent` / `VpcDecideConsent` / `VpcRequestConsent`'in istek/yanıt şekilleri ve değişkenleri | statik olarak belirlenemez; operasyon semantiği adlardan ve literallerden inferred |
| (2.27.2.2) Family Center link path token'ının `vpc_request_id` olup olmadığı; `X/Qrp`'nin tüm çağıranları | regex ve `setClassName` found, eşleme `inferred`, çağıranlar izlenmedi |
| (2.27.2.2) `ContextualAgeCollectionRepository.A06()` kapısının neyle değiştirildiği; `CACResult` alt-tipi başına yönlendirme | 2.27.2.2'de yeniden doğrulanmadı; repository artık `vpc/` içinden referans verilmiyor |
| (2.27.2.2) Konuşma-tarafı `VpcSponsorActionCoordinatorImpl` rolünün nereye taşındığı | sınıf yok; log string'i `VpcSponsorActionCoordinator/launchApproval sponsor flow not launched` `X/RgG`'de duruyor, rol `inferred` |
| (2.27.2.2) Reddetmenin hâlâ bir geri sayım gösterip göstermediği | zaman damgası argümanı gitti, yerini boolean `shows_account_deletion` aldı; Declined fragment kodu daha ileri izlenmedi |
| (2.27.2.2) `vpc.teen`, `VpcSponsorNotSavedDialogFragment` ve Family Center girişinin 2.27.2.2'de yeni olup olmadığı | bu sınıfların diff'i için 2.26.49.6 ağacı mevcut değil |

---

## 11. Akış (kanıtın ulaştığı kadarıyla, 2.26.45.10 durumu; güncel durum bölüm 12'de)

```
[Server / push — mechanism unresolved]
   │
   ▼
[VpcSponsorActivity starts] (launch args: vpc_teen_name, vpc_account_deletion_time_ms, navigation)
   │
   ▼
ContextualAgeCollectionRepository.A06() : Boolean?
   │
   ├─ null  ──► [Bloks age-verification screen] ──► onAgeCollectionResult(CACResult)
   │                                                     │
   │                                     ┌───────────────┼───────────────────┐
   │                                     ▼               ▼                   ▼
   │                             boolean payload   dismissed/blocked   no-age / failed
   │                             (re-enter below)      Exit               ErrorExit
   │
   ├─ true  ──► ConsentNoticeScreen
   │                 │
   │                 ▼
   │      [approve/decline prompt — not native to this package; inferred Bloks, unknown op]
   │                 │
   │      ┌──────────┼──────────────────┐
   │      ▼          ▼                  ▼
   │  ApprovedScreen  DeclinedScreen      (re-check of current state == ConsentNoticeScreen
   │      │          (accountDeletionTimeMs)   with no result yet falls to ErrorExit)
   │      ▼                 ▼
   │  VpcSponsorApproved  VpcSponsorDeclined
   │  Fragment ("Done")   Fragment (countdown text, "Done")
   │
   └─ false ──► CannotReviewScreen(teenName) ──► VpcSponsorCannotReviewFragment ("OK")
```

---

## 12. 2.27.2.2'deki durum (consumer ve Business, statik)

Kanıt, research archive'in `Protocols/teen-account-sponsor-consent` için `2.27.2.2` yeniden doğrulamasından artı her iki ağacın bir smali spot-check'inden gelir. Paket iki adımda büyüdü: `2.26.48.10` (native onay istemi, yeni nav tipi) ve `2.26.49.6` (okunabilir sınıf adları, MEX bağlantısı). Çalışma zamanında hiçbir şey test edilmedi.

### 12.1 Paket düzeni (found)

| Sınıf (okunabilir, yeniden adlandırılmamış) | Rol |
|---|---|
| `VpcSponsorActivity` | host; `android:exported="false"`, intent-filter yok (yeniden doğrulandı, manifest satır 1767) |
| `VpcSponsorNavigationViewModel`, `VpcSponsorConsentViewModel` | başlatma key'leri `vpc_request_id` (gerekli), `vpc_chat_jid`, `navigation`; scope literalleri `META`, `WHATSAPP`, `WHATSAPP_META_AI` (changed in 2.27.2.2 vs 2.26.49.6: çıplak `META_AI` literali yok); `APPROVE`, `REJECT` |
| `VpcRequestResolverImpl` | bekleyen incelemeyi çözer: MEX `VpcRedeemConsent`, literal `REDEEM`, log'lar `VpcRequestResolver/resolve redeem failed reason=`, `...not actionable consents=`, `dpdpConsents` |
| `VpcSponsorConsentFragment`, `VpcSponsorConfirmAgeFragment`, `VpcSponsorLoadingFragment` | native onay istemi, yaş onayı, yükleniyor |
| `VpcSponsorApprovedFragment`, `VpcSponsorDeclinedFragment`, `VpcSponsorCannotReviewFragment` | terminal ekranlar |
| `VpcSponsorPoliciesBottomSheet`, `VpcSponsorNotSavedDialogFragment` (tag'ler `vpc_sponsor_not_saved_dialog_close` / `_try_again`), `VpcSponsorUnavailableDialogFragment` (extra `reason`, artık `com.whatsapp.vpc.sponsor` içinde) | politika sheet'i ve dialog'lar |
| `vpc/mex/*` (`VpcConsentMexKt`, `VpcConsentDecisionClient`), `vpc/teen/*` | MEX istemcileri; teen-tarafı paketi (bölüm 12.6) |

Sponsor sınıfları 2.27.2.2'de birkaç dex dosyasına yayılmıştır (consumer `smali_classes{3,4,12,13}`; Business `smali_classes{4,5,13}`).

### 12.2 Navigasyon durumları (found; id'ler her build'de rotasyona uğrar)

Durumlar: `ResolvingRequest`, `AgeCollectionScreen`, `ConfirmAgeScreen`, `ConsentScreen`, `ApprovedScreen`, `DeclinedScreen`, `CannotReviewScreen`, `ErrorExit`, `Exit`. Payload'lar (2.26.49.6, found; 2.27.2.2 sınıf id'lerine yeniden çözümlenmedi): `ConsentScreen(teenName, showsAccountDeletion, scope)`, `ApprovedScreen(scope)`, `DeclinedScreen(showsAccountDeletion)`, `CannotReviewScreen` alansız. 2.27.2.2 fragment argümanları (found, `X/RTg`, `X/RWz`, `X/OjO`): `teen_name`, `shows_account_deletion` (boolean), `request_scope`, `requester_app`, `requester_account_id`. Silme zaman damgasının yerini bir boolean alır.

### 12.3 Giriş yolu (found; token eşlemesi inferred)

| Öğe | Değer |
|---|---|
| Export edilmiş giriş | `com.whatsapp.deeplink.ui.WhatsAppVpcEntryActivity`: VIEW/BROWSABLE, `autoVerify`, `https://familycenter.meta.com/approval/confirm_info_proto/`, meta-data `com.meta.familycenter.vpcrouting.PROTOCOL_VERSION=1` |
| Path doğrulama | regex `^/approval/confirm_info_proto/([A-Za-z0-9_-]{1,1024})/?$` (`X/VWw`) |
| Okunan yönlendirme extra'ları | `ATTEMPTED_APP_IDS`, `CANDIDATE_ORDER`, `CORRELATION_ID`, `HAND_OFF_COUNT`, `INCOMPLETE_FALLBACK_APP_ID`, `vpc_order`, `vpc_routed`; semantiği unknown |
| Başlatma `Intent` | `X/Z1h`, `X/Qrp`: `setClassName("com.whatsapp.vpc.sponsor.VpcSponsorActivity")` + `vpc_request_id` (`Qrp`: + `vpc_chat_jid`) |
| Kaldırıldı | 2.26.49.6 `whatsapp://dpdp_vpc` filtresi: manifest, smali veya res'te `dpdp_vpc` yok |

URL path token'ının `vpc_request_id` olması **inferred**'dir. DPDP (Hindistan) çerçevesi `INDIA_DPDP` ve `dpdpConsents` literallerinden **inferred**'dir.

### 12.4 MEX operasyonları (found; semantik inferred)

Schema `whatsapp-android-mex`, id'ler `assets/whatsapp-android-mex_client_persist_ids.json`'dan (2.26.49.6'dan beri değişmedi, 2.26.49.6 ile 2.27.2.2 doc_id diff'inde Vpc operasyonu yok; 2.27.2.2'de spot-check edildi):

| Operasyon | doc_id | Kullanan | Semantik |
|---|---|---|---|
| `VpcRedeemConsent` | `30279632131623655` | `vpc/sponsor/VpcRequestResolverImpl` | bir istek token'ını redeem etmek (inferred, literal `REDEEM`) |
| `VpcDecideConsent` | `27431173896580682` | `vpc/mex/VpcConsentDecisionClient` | onayla/reddet (inferred, literaller `APPROVE`, `REJECT`) |
| `VpcRequestConsent` | `29459387233691016` | yalnızca `vpc/teen/VpcTeenConsentRequester` (literaller `INDIA_DPDP`, `REQUEST`, `program`, `recipient`), sponsor paketi değil | teen-tarafı istek (inferred) |

Değişkenler ve yanıtlar: **unknown**.

### 12.5 Mesaj proto'su

Deobfuscate edilmiş mesaj proto'sunda `vpcRequestMessage = 139` (`PW9`: `payloadSchemaVersion`, `scopeHint`, `token`); `2.26.48.10`'dan beri mevcut, 2.26.49.6 ile 2.27.2.2 diff'inde değişiklik yok (found). Sponsorun bunu nasıl aldığı ve `vpc_request_id` ile bağlantısı **unknown**'dır.

### 12.6 Teen-tarafı paketi `com.whatsapp.vpc.teen` (found, izlenmedi)

`VpcTeenAskParent`, `VpcTeenConsentRequester`, `VpcTeenRecipientRepository`, `VpcTeenActivity` (`.../teen/ui`), `VpcTeenQrCodeActivity` (`.../teen/qr`); her iki activity de `exported="false"`. Consumer ve Business'ta mevcut. 2.26.49.6'dan beri yeni olup olmadığı unknown'dır.
