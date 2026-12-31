<!-- src-sha1: 7023f792c0ddd3fb87ee94523a4b6f43b40128b1 -->
# WhatsApp Business Uygulaması — Full RE Report
**Sürüm:** 2.27.2.2 (consumer ve Business, aynı build; önceki noktalar satır içinde 2.26.37.6 / 2.26.38.10-39.3 / 2.26.45.7-45.10 / 2.26.49.5-49.6 olarak etiketli) | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Business APK'sının (`com.whatsapp.w4b`) consumer WhatsApp'a (`com.whatsapp`) karşı beş build çifti (2.26.37.6 ile 2.27.2.2 arası) boyunca yapısal diff'i — Business'a özel paket kökleri, React Native stack'i, native-kütüphane diff'i, GraphQL/MEX/`www`/`facebook-schema` doc_id kataloğu asimetrisi, izin/manifest/asset diff'i, wire-seviyesi eşitlik (namespace'ler, `Message` konteyneri), Business'a özel ve consumer'a özel developer/debug/mock yüzeyleri, sunucu-gated varsayılan-kapalı Business özellikleri; WhatsApp Business API/Cloud API'den ve Managed Account'tan farkı

---

## 1. Genel bakış

WhatsApp Business, consumer WhatsApp içinde bir mod değiştirici değil, ayrı bir uygulamadır (`com.whatsapp.w4b`). Signal-protokolü çekirdeğini, Noise transport'unu ve sohbet UI'sinin çoğunu consumer WhatsApp ile paylaşır, ama business-özel özellikler için kendi paket kümesini gönderir ve consumer'ın hiç taşımadığı bir bağımlılık — tam bir React Native runtime'ı — paketler.

Bu rapor sadece **uygulamanın kendisini** consumer WhatsApp'a karşı APK olarak diff'lenmiş şekilde kapsar. Bu, bu repoda zaten belgelenmiş diğer iki "business"-bitişik kavramdan farklı bir eksendir:

| Kavram | Ne olduğu | Rapor |
|---|---|---|
| **WhatsApp Business uygulaması** (bu rapor) | Bir işletmenin bir telefona kurduğu, kataloğu, etiketleri, otomatik yanıtları, reklamları için kendi UI'sine sahip ayrı bir istemci APK'sı (`com.whatsapp.w4b`) | burada |
| **WhatsApp Business API / Cloud API** | Bir işletme numarasının mesajlarını barındıran/relay eden, Business uygulaması yerine ya da onunla birlikte kullanılan sunucu tarafı altyapı; herhangi bir istemcide sadece doğrulanmış-ad sertifika alanları (`host_storage`, `actual_actors`, issuer prefix `smb:`/`ent:`) ve `business_state_id` coexistence banner'ları üzerinden sinyallenir | `WA_MANAGED_ACCOUNT.md` §9 |
| **Managed Account** | Bir ebeveyn/vasi tarafından denetlenen bir reşit olmayanın kendi consumer hesabı (`ManagedAccount*`/PAA/PMA/PMTA); her iki business kavramıyla da ilgisizdir, business durumu için "managed" etiketi yoktur | `WA_MANAGED_ACCOUNT.md` §1-8 |

Tek bir işletme üçünü birleştirebilir: bir cihazda Business uygulamasını çalıştırabilir, trafiğinin bir kısmını bir Cloud API sağlayıcısına devredebilir (coexistence), sohbet ortağının hesabı sıradan bir consumer hesabı olurken. Bunların nasıl etkileştiği için bkz §9.

Kanıt kaynağı: `WA-Business_2.26.45.7.apk` ile `WhatsApp_2.26.45.10.apk` (diff zamanındaki mevcut beta çifti, sürüm-üstü-sürüm bir karşılaştırma değil) arasında statik bir paket/asset/manifest diff'i. Her iki tarafta da tam-APK jadx decompile çalıştırılmadı (sert güvenlik kuralı); aşağıdaki tüm bulgular apktool smali-ağacı, asset-JSON ve reconstruct-manifest seviyesindedir. Kademeler, research archive'in evidence contract'ına göre `found`/`inferred`/`unknown`'dır.

**2.27.2.2 yenilemesi (2026-12-31):** her iki uygulama `2.27.2.2` üzerinde yeniden diff'lendi (her ikisinde versionCode `270200200`, `com.whatsapp` vs `com.whatsapp.w4b`), yalnızca statik (apktool smali/asset/manifest ağaçları, research archive proto çıkarımı); hiçbir şey `tested` değil. Aşağıdaki rakamlar, yeniden ölçülmediği yerde 2.26.45.x değerini korur ve yeniden ölçüldüğü yerde satır içi bir `(2.27.2.2: ...)` etiketi taşır. Yalnızca native-kütüphane diff'i (§4) Business build'i için tekrarlanamadı ve 2.26.45.x değerinde kalır. Bölüm 1.1, 2.4, 4.1, 5.4, 6.1-6.4 ve 10-12, research archive'in sürümler boyunca Business-vs-consumer serisini (2.26.37.6, 2.26.38.10 vs 2.26.39.3, 2.26.45.10 vs 2.26.45.7, 2.26.49.6 vs 2.26.49.5, 2.27.2.2) ve 2.27.2.2 developer/beta/debug taramasını ekler; 2.27.2.2 apktool ağaçlarına karşı örnekleme kontrolü yapıldı (her iki manifest'te `debuggable="false"`, Business manifest'inde `DevSettingsActivity` tanımlı, Business smali'sinde `MOCK Insights data requires a Debug build` ve `sandbox_subdomain`, `StartSimulation`/`CoachSimulationMessage`/`SmbVaultExperimentArm`/`WhatsAppGraphQLLogQEExposure` yalnızca Business `facebook-schema` kataloğunda).

### 1.1 Sürümler boyunca karşılaştırma — found

Beş build çifti research archive tarafından statik olarak karşılaştırıldı (`Etc/wa-vs-business-comparison.md`, `Etc/wa-vs-business-research/`, `Etc/whats-new-2.26.45.10/business-diff.md`, `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md`). Yalnızca 2.26.37.6 ve 2.27.2.2 aynı-build çiftleridir (özdeş `versionCode`); diğerlerinde iki varyant farklı build'lerdir, dolayısıyla bazı farklar varyant ayrışması değil build kaymasıdır.

| Öğe (consumer / Business) | 2.26.37.6 | 2.26.38.10 / 2.26.39.3 | 2.26.45.10 / 2.26.45.7 | 2.26.49.6 / 2.26.49.5 | 2.27.2.2 |
|---|---|---|---|---|---|
| Çift tipi | aynı build, `263700603` | karma, `263801000` / `263900300` | karma | karma, `264900606` / `264900503` | aynı build, `270200200` |
| targetSdk | 36 | 36 | kaydedilmedi | 37 | 37 |
| Smali sınıfları | 101.386 / 110.305 (+%8,8) | 103.081 / 112.850 (+%9,5) | sayılmadı (paket-yolu dizinleri 3.710 / 4.281) | 140.476 / 133.520 (Business daha küçük: build kayması) | 139.079 / 146.984 (+%5,7) |
| `mex` operasyonları | 225 / 225 | 225 / 225 | 242 / 242 | 252 / 252 | 260 / 260 |
| `wamo` operasyonları | 23 / 23 | 22 / 22 (1 paylaşımlı `doc_id` kayması) | 22 / 22 | 22 / 22 | 22 / 22 |
| `_client-persist` girdileri | 52 / 52 | listelenmedi | listelenmedi | 57 / 57 | 57 / 57 |
| `www` operasyonları | 208 / 210 | 213 / 214 | 244 / 237 | 278 / 261 | 288 / 270 |
| `www` Business-sadece / consumer-sadece | 2 / 0 | 2 / 1 | 4 / 11 | 4 / 21 | 4 / 22 |
| `facebook-schema` operasyonları | 15 / 202 | 15 / 211 | 17 / 224 | 17 / 234 | 17 / 241 |
| `facebook-schema` Business-sadece / consumer-sadece | 188 / 1 | 197 / 1 | 215 / 7 | 223 / 6 (türetilmiş) | 230 / 6 |
| `com/whatsapp/*` Business-sadece / consumer-sadece (sayım geçişe göre değişir) | 44 / 10 | 43 / 9 | 45 kök / listelenmedi | 48 / 13 | 53 / 14 |
| `Message` konteyner alanları | her ikisinde 110 | kontrol edilmedi | `unknown` (proto aşaması başarısız) | her ikisinde 119 | her ikisinde 119 |
| `xmlns` literal'leri | 30 / 31 | 30 / 31 | kontrol edilmedi | 29 / 30 | 29 / 30 |
| Business-sadece `<service>` | yok | yok | kontrol edilmedi | `SmbLinkingService` | `SmbLinkingService` |

Okuma: `mex`/`wamo`/`_client-persist` her çiftte özdeş kalır; Business'a özgü yüzey `facebook-schema`'da (seri boyunca Business-sadece operasyonlar 188'den 230'a) ve kod paketlerinde bulunur; wire-seviyesi katman (§10) ayrışmaz. Paylaşımlı operasyon `doc_id` farkları yalnızca karma çiftlerde görünür: 2.26.38.10 / 2.26.39.3'te 3 operasyon (`WamoLeadGenFormQuery`, `GetPixBankList`, `WaAutofillAddPayCreditCard`, build kayması) ve 2.27.2.2'de 0.

---

## 2. Paket-seviyesi diff — found

Her apktool ağacındaki `smali*/` altındaki her dizini karşılaştırarak: Business'ın 4.281 benzersiz paket-yolu dizini var (15 `smali_classesN` ağacı), consumer'ın 3.710 (14 ağaç). 853 yol sadece Business'ta, 282 yol sadece consumer'da bulunuyor. 45 üst-seviye `com/whatsapp/*` paket kökü Business'a özeldir (kök dizinin kendisi consumer'da yok, sadece bir alt-yol değil). (2.27.2.2: Business 4.869 dizin / 16 `smali_classesN` ağacı, consumer 4.178 / 15; 1.022 yol sadece Business'ta, 331 sadece consumer'da; 53 Business'a özel ve 14 consumer'a özel üst-seviye `com/whatsapp/*` kökü; her `smali*` ağacı altındaki ayrık dizinler olarak sayıldı. `maiba` özel kümeden çıktı, bkz §2.2.)

### 2.1 Özellik kümesine göre Business'a özel paket kökleri

| Küme | Paket kökleri | Notlar |
|---|---|---|
| Otomatik-yanıt / karşılama / hızlı-yanıt mesajlaşması | `businessaway`, `businessgreeting`, `businessquickreply`, `businessmissedcallfollowup` | temel SMB otomatik-yanıt özellikleri |
| Etiketler / temsilciler / sohbet atama | `chatassignment`, `authagent`, `authagentfeaturecontrol`, `smbmultideviceagents`, `businesscontactmanager`, artı `lists/smb/labels` (alt-yol; `lists` kökü paylaşımlıdır) | temsilci koltukları ve etiket düzenleme |
| Profil kurulumu / doğrulama | `businessregistration`, `protectedbusinessaccounts`, `metaverified` | |
| Katalog/siparişler (yönetim tarafı) | `ordermanagement` | kataloğun kendisine göz atma/düzenleme (`catalog`, `businessproduct`, `businesscollection`) **paylaşımlıdır** — bkz §2.2 |
| Reklamlar / Meta Ads entegrasyonu | `ads4ads`, `adscreation`, `adcreationinterfaces` | React Native bağlantısı için bkz §3 |
| Faturalama / abonelikler (API katmanları) | `metabilling`, `metabillingui`, `subscription`, `billingui` | |
| Uygulama-API coexistence | `coexistence`, `connectedaccounts`, `linkedaccounts`, `dynamicaudience` | Cloud API tarafına köprüler, §9 |
| Meta AI business agent | `bizai`, `genai`, `maiba` | `maiba` 2.27.2.2'de artık özel bir kök değil: consumer onu tek bir sınıfla taşır (`maiba/smb/onboarding/api/MaibaSmbAgentOnboardingCache`), Business'ta 384 sınıfa karşı (§2.2) |
| Business araçları / compliance | `businesstools`, `businessinsights`, `rapidfeedbacksurvey`, `reportblocksharing`, `statistics`, `integrityenforcementsinfra`, `eligibilitychecker`, `googleeligibilityapi`, `smb`, `smbauth`, `waloginmbs`, `marketingmessage`, `marketingmessagemanagement`, `mediatemplates`, `bizdatasharing`, `bizgallerypicker`, `bizmedia` | |
| 2.27.2.2'de Business'a özel olup yukarıdaki tabloda bulunmayan kökler (2.27.2.2) | `appointments` (46 sınıf; §5.3'teki `*SmbBooking*`/`*AppointmentService*` operasyonlarıyla eşleşir), `businesshomenotes` (5), `linkedmedia` (2), `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `businesscallingreasons`, `ctwaqualitysurvey`, `messagedelete` (her biri 1 sınıf) | `found`; her birinin 2.27.2.2'de yeni mi olduğu yoksa 2.26.45.7 tablosunda kaçırılmış mı olduğu `unknown` (o ağaç tutulmuyor) |

### 2.2 Business'a özel alt-paketleri olan paylaşımlı kökler

Bazı kökler her iki uygulamada da bulunur çünkü consumer, business-tarafı veriyi görüntüleyebilir/tüketebilir, ama düzenleme/yönetim alt-paketleri sadece Business'tadır:

- `com/whatsapp/businessprofile/` — paylaşımlı kök; `businessprofileaddress`, `businessprofilecategory`, `businessprofileedit` (+ `boostmedia`, `businessprofilecompleteness`), `businessvertical`, `businesscompliance/smb/...` sadece Business'tadır. Consumer sadece okuma-tarafı profil-görüntüleme alt-paketlerini tutar.
- `com/whatsapp/lists/` — paylaşımlı kök (etiket veri modeli/UI'si, her ikisinde de `labelitem`); etiket-**düzenleme** alt-paketi `lists/smb/labels` sadece Business'tadır.
- `catalog`, `businessproduct` (+ `businessproductlist`), `businesscollection` — paylaşımlı kökler, consumer'ın smali ağacında, bir business sohbeti görüntülerken gösterilen katalog/ürün **göz atma** UI'si olarak mevcut olduğu doğrulanmıştır.
- `com/whatsapp/maiba/` (2.27.2.2) — paylaşımlı kök, ancak consumer tek bir sınıf tutar (`MaibaSmbAgentOnboardingCache`, `maiba/smb/onboarding/api`); diğer 383 Business sınıfı (konuşma/composer, demo modu, `common/ui`, ...) sadece Business'tadır. `found`; consumer'daki bu stub'ın nedeni `unknown`.
- 2.27.2.2'de yeniden kontrol edildi: `businessprofile` ve `lists` hâlâ aynı şekilde bölünmüştür (Business-sadece `businessprofileaddress`/`businessprofilecategory`/`businessprofileedit`/`businesscompliance/smb`, `lists/smb/...`; ek Business-sadece alt-dizinler `businessprofile/ui` ve `lists/smb/ui`, `lists/smb/labels/detectedoutcomes`).

Net şekil: katalog/ürün görüntüleme, business-profil görüntüleme ve etiket görüntüleme paylaşımlıdır; katalog/profil düzenleme, otomatik-yanıt/karşılama/hızlı-yanıt mesajlaşması, etiket düzenleme, temsilci/multi-device auth, reklam oluşturma ve Cloud-API coexistence Business'a özeldir.

### 2.3 Consumer'a özel paketler — found, kümelenmemiş

282 yol sadece consumer'da bulunur. Hızlı bir kontrol, Business'a-özel kümeyle boyut olarak karşılaştırılabilir tematik bir küme ortaya çıkarmadı; büyük kısmı daha küçük sayıda consumer-sadece kökün iç içe çocuklarıdır. Derinlemesine incelenmedi — §8'de açık bir boşluk olarak listelenmiştir.

(2.27.2.2: 331 sadece-consumer yol, 14 consumer'a özel üst-seviye kök: `bloksconsumer`, `caravan` (eSIM/planlar, 46 sınıf, §5.2'deki 11 `Caravan*` operasyonuyla eşleşir), `chatrestrictions`, `continuity`, `hera` (10), `labyrinth` (23, `WaLabyrinth*` operasyonlarıyla eşleşir), `metasaves`, `npci`, `orbit` (15), `orbitmessages`, `orbitsso`, `pixel`, `searchuserjourney`, `whatsappplus` (2). Paket-adı seviyesinde `found`; her kökün işlevi isimlerden ve operasyon adlarından `inferred`.)

### 2.4 Sürümler boyunca paket-kümesi hareketi — found

Sayımlar, farklı normalleştirmeye sahip geçiş-başına dizin listelerinden gelir (bu tablo: `com/whatsapp/*` alt-paket adları; yukarıdaki §2.1: üst-seviye kökler), bu yüzden mutlak sayıları değil hareketleri karşılaştırın.

| Çift | Business-sadece | Consumer-sadece | Hareket |
|---|---|---|---|
| 2.26.37.6 | 44 | 10: `aichathistory`, `car`, `chatrestrictions`, `continuity`, `hera`, `orbit`, `orbitmessages`, `orbitsso`, `pixel`, `teetransparency` | taban çizgisi; Business-sadece `bizalerts`, `invitelink`, `billingui` içerir |
| 2.26.38.10 / 2.26.39.3 | 43 | 9 | `invitelink` her ikisinde de var (consumer kazandı); `orbitsso` her iki ağaçta da yok (neden `unknown`) |
| 2.26.49.6 / 2.26.49.5 | 48 | 13 | 2.26.37.6'ya göre yeni Business-sadece: `appointments`, `bizmedia`, `businesscallingreasons`, `businesshomenotes`, `integrityenforcementsinfra`, `linkedmedia`; `bizalerts` artık Business-sadece değil; `orbitsso` consumer'a geri döndü; `car` paylaşımlı; `invitelink` ve `teetransparency` gitti; toplamlar 298 consumer / 333 Business `com/whatsapp/*` dizini |
| 2.27.2.2 | 53 | 14 | 2.26.37.6 listesine göre ek Business-sadece: `adsdatasharing`, `bizaccountinfo`, `bizchatfooterqp`, `blokssmb`, `ctwaqualitysurvey`, `messagedelete` (artı 49.5 eklemeleri); `maiba`, `car`, `bizalerts` her iki ağaçta; `invitelink`, `teetransparency`, `aichathistory` için her ikisinde de dizin yok; `smbmultideviceagents` Business-sadece; toplamlar 306 consumer / 345 Business ayrık dizin adı |

2.26.37.6'dan sonra ilk görülen köklerden `bizmedia` ve `integrityenforcementsinfra` zaten 2.26.45.7 kök listesindedir (§2.1); `appointments`, `businesshomenotes`, `linkedmedia`, `businesscallingreasons` o listede yoktur ama 2.26.49.5'te vardır (45.7 listesi eksik olabilir: `unknown`). Her 2.27.2.2 eklemesinin 2.26.49.5'e göre yeni olup olmadığı kontrol edilmedi: `unknown`.

---

## 3. React Native stack'i — found, Business'a özel

Beklenmedik bulgu: Business, sadece ekstra bir özellik modülü değil, paket seviyesinde consumer'da bulunmayan tam bir React Native stack'i paketler.

| Paket | Business | Consumer |
|---|---|---|
| `com/facebook/react/*` (bridge, fabric, animated, devsupport, turbomodule, …) | 88 dizin (2.27.2.2: 81) | 0 |
| `com/facebook/catalyst/*`, `com/facebook/fbreact/*` (RN bridge modülleri, i18n, safe-area) | mevcut (2.27.2.2: 9 + 9 dizin) | yok |
| `com/facebook/hermes/*` | 3 dizin (2.27.2.2: 4, `reactexecutor`, `instrumentation` dahil) | 1 dizin (2.27.2.2: 2, `hermes` + `hermes/unicode`, tek sınıf `AndroidUnicodeUtils`) — sadece başıboş bir referans, onunla eşleşecek `com/facebook/react` yok, yani çalışan bir RN runtime'ı değil |
| `com/caverock/androidsvg`, `com/crossapp/graphql/facebook/*` | mevcut | yok |
| (2.27.2.2) `com/crossapp/*` | `graphql/cxp_and_master_account`, `graphql/subs`, `tigonhttp/noise` | sadece `graphql/cxp_and_master_account`, `tigonhttp/noise`; her iki 2.27.2.2 ağacında da `com/crossapp/graphql/facebook` yok, dolayısıyla yukarıdaki satır yazıldığı gibi artık geçerli değil; `androidsvg` hâlâ Business-sadece |

Native-kütüphane seviyesinde doğrulandı (§4): `libreactnative.so` (RN runtime'ı), `libappmodules.so` (RN JS bundle'ının native yükleyicisi) ve `libimagepipeline.so` (Fresco, RN'nin görüntü hattı), Business'a özel `.so` dosyalarıdır.

**Inferred**, doğrulanmamış: bazı Business-sadece yüzeyler — en olası reklam oluşturma (`adscreation/lwi/react/*`, `lwi`'nin doğrudan içinde bir `react` alt-paketine sahiptir), Meta-billing veya coexistence onboarding'i — native Android UI'si yerine gömülü React Native ekranları olarak uygulanmıştır. Hangi belirli özellik(ler)in RN stack'ini kullandığı sadece paket adlarından doğrulanmamıştır; `adscreation/lwi/react/activity` sınıflarının kapsamlı bir decompile'ı gerekir. Bu, kalan en açık "şaşırtıcı bağımlılık"tır: bir business mesajlaşma uygulaması, görünüşe göre sadece bir veya birkaç ekran için, çapraz-platform bir JS UI runtime'ı gömüyor (reklam oluşturma en güçlü isimlendirme eşleşmesidir).

### 3.1 RN rota tablosu ve bundle — found (2.27.2.2)

- Business, `com/whatsapp/adscreation/lwi/react/ReactInstanceHolder` tarafından `assets://` üzerinden yüklenen `assets/WhatsAppSMBAndroidBundle.js.hbc` Hermes bytecode bundle'ını (2.178.485 bayt) ve **19** RN rotası içeren `assets/rctnavigation.json`'u gönderir.
- 19 rotanın tamamı faturalama rotalarıdır: `/business_payments/*` altında 17 (`ADD_FUNDS`, `ADD_PM`, `MANAGE_AUTO_RELOAD`, `DISABLE_AUTO_RELOAD`, `CANCEL_ADD_FUNDS_POST_SCREENING`, `COUNTRY_CURRENCY_TIMEZONE`, `CREATE_NEW_FROM_OLD`, `GUIDED_EXPERIENCE_NUX_INIT`, `INIT_3DS`, `MANAGE_PAYMENT_THRESHOLD`, `PAY_NOW`, `RISK_VERIFY_SDC`, `RISK_VERIFY_3DS`, `TAX_INFO_FORM`, `VERIFY_COUNTRY`, `VERIFY_CREDENTIAL`, `VERIFY_CREDIT_CARD_CVV`) artı `/billing_hub_buat` ve `/billing_wizard_buat`.
- Manifest'teki host activity'ler: `WaReactActivity`, `WaReactWizardActivity`, `WaReactRouteActivity`, `WaBillingHubActivity`, `WbBillingFlowReactActivity` (hepsi `adscreation/lwi/react/activity` altında), `.../react/fragment` içinde `WaReactBillingHubFragment`/`WaReactWizardFragment`/`WbBillingFlowReactFragment` ile.
- Sonuç: yönlendirilen RN yüzeyi **reklam/Meta-faturalama ödeme akışıdır** (reklam-oluşturma paketi içinde barındırılır), reklam-oluşturma ekranlarının kendisi değil. Bu, yukarıdaki "reklam oluşturma / Meta-billing / coexistence" tahminini faturalamaya daraltır; 2,1 MB'lık bundle'ın yönlendirilmeyen başka ekranlar içerip içermediği `unknown` kalır (Hermes bytecode'u disassemble edilmedi).
- Research archive: `Etc/dev-beta-features-2.27.2.2/research/business-vs-consumer.md` §1.1, §1.13 ve `deep/g29.md`.

---

## 4. Native kütüphane diff'i — found

İki uygulamanın reconstruct çıktıları arasında `superpack_index.csv`'yi (SUPERPACK_OB konteynerinin kendi kütüphane manifestosu) karşılaştırıldı:

| | Sayı |
|---|---|
| Kataloglanmış consumer kütüphaneleri | 84 |
| Kataloglanmış Business kütüphaneleri | 89 |

**Business'a özel (5):** `libappmodules.so`, `libimagepipeline.so`, `libreactnative.so`, `libwacomponents.so` (isim, stock RN değil, WhatsApp-yazımı bir RN bridge-bileşen kütüphanesi olduğunu ima ediyor), `libzstddecoder.so` (muhtemelen RN bundle/asset sıkıştırma açma).

**Consumer'a özel:** yok — her consumer kütüphane adı Business indeksinde de görünüyor.

(2.27.2.2: tekrarlanmadı. Consumer build'inin artık 89 çıkarılmış kütüphanesi var (research archive, hepsi Ghidra-dump'lı); Business `libs.so` superpack'i çıkarılmadı, dolayısıyla 2.27.2.2 için Business kütüphane listesi, beş Business'a özel isim ve altı paylaşımlı kütüphanenin kimliği `unknown`. Her iki `libs.so` konteynerinin `strings` taraması, `libimagepipeline.so` ve `libwacomponents.so`'nun yalnızca Business'ta olduğunu gösterir, yukarıdaki listeyle tutarlı; diğer üç isim bu yolla görünmez. `libs.so` Business'ta 15.409.264 bayt, consumer'da 15.474.904 bayt, yani konteynerler farklıdır.)

Her iki uygulama tarafından paylaşılan 6 cihaz-oracle-decompile edilmiş kütüphane (`libwhatsapp.so`, `libwhatsappmerged.so`, `libwasafe.so`, `libvoprf-ed25519.so`, `libohai.so`, `libcurve25519.so`), iki uygulama arasında aynıdır (aynı boyutlar, aynı sembol/export sayıları) — Signal-protokolü/attestation/client-integrity çekirdeği Business build'i tarafından değiştirilmemiştir. React Native + Fresco stack'i, hem Java/Kotlin paket seviyesinde hem de native-kütüphane seviyesinde Business'a özeldir — tutarlı, iki-katmanlı bir bulgu.

### 4.1 Seri boyunca native küme — found

| Çift | Bulgu |
|---|---|
| 2.26.37.6, 2.26.38.10 / 2.26.39.3 | `lib/arm64-v8a` her ikisinde de aynı üç dosyayı tutar (`libs.so`, `libsuperpack.so`, `libunwindstack_binary.so`), "özdeş küme" olarak adlandırılır; bu, superpack payload'ını değil dosya adlarını karşılaştırdı, dolayısıyla §4'teki 5 Business'a özel kütüphaneyle çelişmez |
| 2.26.49.6 / 2.26.49.5 | imzalı code-transparency manifest'leri (`META-INF`): consumer, QNN HTP kümesi (`npu_sr_qnn*`) ve `libSecureComponent.so` dahil 55 native kütüphane listeler; Business 16 listeler (`libgojni`, `libs`, `libsuperpack`, `libunwindstack_binary`) |
| 2.27.2.2 | `libsuperpack.so` ve `libunwindstack_binary.so` bayt-özdeş; `libs.so` farklı (consumer 15.474.904 B vs Business 15.409.264 B); consumer ek olarak `libSecureComponent.so` gönderir; code-transparency JWT: consumer 71 kod dosyası / 55 `.so` girdisi, Business 33 / 16 (yukarıdaki 4 kütüphane x 4 ABI); superpack payload içeriği diff'lenmedi: `unknown` |

---

## 5. GraphQL / MEX / `www` / `facebook-schema` doc_id kataloğu diff'i — found

Her uygulama kendi `assets/whatsapp-android-<schema>_client_persist_ids.json` doc_id kataloğunu gönderir, apktool-decode edilmiş asset ağacından doğrudan okunur (decompile'a gerek yok).

| Schema | Business operasyonları | Consumer operasyonları | Business-sadece | Consumer-sadece |
|---|---|---|---|---|
| `mex` | 242 (2.27.2.2: 260) | 242 (2.27.2.2: 260) | 0 | 0 — özdeş küme |
| `wamo` | 22 (2.27.2.2: 22) | 22 (2.27.2.2: 22) | 0 | 0 — özdeş küme |
| `www` | 237 (2.27.2.2: 270) | 244 (2.27.2.2: 288) | 4 (2.27.2.2: 4) | 11 (2.27.2.2: 22) |
| `facebook-schema` | 224 (2.27.2.2: 241) | 17 (2.27.2.2: 17) | 215 (2.27.2.2: 230) | 7 (2.27.2.2: 6) |

(2.27.2.2: her iki 2.27.2.2 ağacındaki `assets/whatsapp-android-<schema>_client_persist_ids.json` dosyalarından yeniden sayıldı; `found`. Her iki uygulamada da bulunan her operasyon adı için `doc_id` dört schema'nın hepsinde özdeştir.)

### 5.1 `mex` ve `wamo` — uygulamalar arasında özdeş

Her iki katalog da her iki APK'da tam olarak aynı operasyon adlarına sahip (küme farkı sıfırdır, sadece sayıca eşit değildir). Business, bu schema seviyesinde Business'a-özgü hiçbir MEX/GraphQL yüzeyi taşımıyor — consumer kataloğunu bütünüyle paylaşıyor.

### 5.2 `www` — küçük bir asimetri

- Business-sadece (4; 2.27.2.2'de değişmedi): `BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`, `WACreateEnforcementAppeal`, `WAGetEnforcementAppealStatus`.
- Consumer-sadece (11; 2.27.2.2: 22, aynı 11 artı 11 `Caravan*` operasyonu: `CaravanAcceptTermsMutation`, `CaravanCancelPlanMutation`, `CaravanCheckoutMutation`, `CaravanContractQuery`, `CaravanDestinationsQuery`, `CaravanEligibilityQuery`, `CaravanInstallInfoQuery`, `CaravanMyPlansQuery`, `CaravanOrderQuery`, `CaravanPlanDetailsQuery`, `CaravanPlansQuery`): `WaAutofillAcknowledgeWalletTerms`, `WaAutofillFetchContactData`, `WaAutofillFetchSettings`, `WaAutofillSaveContactData`, `WaAutofillUpdateNegativeInteraction`, `WaAutofillUpdateSaveCvv`, `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`.

Consumer, Business'ın sahip olmadığı kendi kişisel-ödemeler/autofill (`WaAutofill*`) ve E2E sohbet-yedekleme (`WaCreateLabyrinthBackupMutation` vb. — WhatsApp'ın sohbet-yedekleme sistemi, dahili olarak "Labyrinth") operasyonlarını taşır; Business, consumer'ın gerek duymadığı birkaç hesap-enforcement-itirazı ve oturum/typeahead operasyonu taşır.

### 5.3 `facebook-schema` — manşet bulgu: 215 Business-sadece operasyon (2.27.2.2: 230)

Gerçek Business-özgü GraphQL yüzeyi burada yaşar — iki uygulama arasında byte-özdeş olan `mex`/`wamo`'da değil. Business bu schema'da 224 operasyon taşıyor, consumer'ın 17'sine karşı; consumer'ın 17'si Business'ın taşımadığı ilgisiz kişisel-ödeme/ticaret-nonce operasyonlarıdır (`AcDcCreateCanonicalDigitalCommerceNonce`, `WaAutofillAddPayCreditCard`, `WaGetServerEncryptionKey`, vb.). (2.27.2.2: Business 241, bunların 230'u Business-sadece; consumer hâlâ 17, bunların 6'sı consumer-sadece: `AcDcCreateDigitalCommerceNonse` (her iki 2.27.2.2 kataloğunda da bulunmayan `AcDcCreateCanonicalDigitalCommerceNonce`'un yerini alır), `WaAutofillAddPayCreditCard`, `WaAutofillBindCard`, `WaAutofillFetchPaymentData`, `WaAutofillGetEncryptedPan`, `WaGetServerEncryptionKey`; diğer 11 consumer operasyonu Business'ta da vardır.)

215 Business-sadece operasyon (2.27.2.2: 230; tablodaki her örnek operasyon adının 2.27.2.2'de mevcut ve Business-sadece olduğu yeniden kontrol edildi), isme göre kümelenmiş (açıklayıcı gruplama, statik-analiz-türevli, doğrulanmış bir işlevsel taksonomi değil):

| Küme | Örnek operasyonlar |
|---|---|
| Bilgi tabanı / AI-yanıt / simülasyon ("coach") | `FetchAIAbilities`, `KnowledgeRepoFetchV2`, `UpdateAIKnowledge`, `DeleteAIKnowledge`, `CoachSimulationMessage`, `CoachSuggestedReply`, `StartSimulation`, `SubmitSimulationFeedback`, `FetchSuggestedReply`, `MarkSuggestedReplyUsed` |
| Meta AI biz agent / MAIBA | `MAIBAOnboarding`, `MAIBACompleteParallelOnboarding`, `Maiba1pCalendarEvents`, `MaibaGetCurrentCatalog`, `MaibaDownloadLeadGenFlow`, `MetaAIBizAgentWAAIHome`, `MetaAIBizAgentWACoachingMutation` |
| Lead-gen / randevular | `CreateLeadGenFlow`, `GetLeadGenFlowLeads`, `UpdateLeadStages`, `CreateAppointmentFlow`, `GetAppointmentPrefill`, `GetDefaultAvailability`; (2.27.2.2) rezervasyon operasyonları `CreateSmbBooking`, `AcceptSmbBooking`, `DeclineSmbBooking`, `CancelSmbBooking`, `SmbBookingsSync`, `SmbBookingFreeTimes`, `SmbAppointmentServices`, `CreateSmbAppointmentService`, `UpdateSmbAppointmentService`, `ArchiveSmbAppointmentService` (`appointments` köküyle eşleşir, §2.1) |
| Auth agent / SMB multi-agent / login | `AuthAgentCompanyInfoQuery`, `AuthAgentFeaturePolicyQuery`, `AddSmbAgentAndCoexQr`, `SmbRegistrationInit`, `WALoginClaimAuthChallenge`, `WALoginConfirmAuthChallenge` |
| Uygulama-Cloud-API coexistence | `CoexUnifiedOnboarding`, `CoexMultiAppEligiblity`, `CoexAppsAndServicesOffboardProduct`, `CoexCompanionPairingStatusCallback`, `CoexistenceQRCodeFetch` |
| Click-to-WhatsApp reklamları (CTWA) | `CTWACreateLookAlikeAudienceMutation`, `CTWAPreviousAdsRecommendationQuery`, `CtwaLinkedMediaQuery`, `CtwaNativeUploadAdMediaMutation` |
| Reklam hesabı / uygunluk | `AdAccountEligibilityCheckerQuery`, `OnboardToWhatsAppAdAccount`, `WhatsAppBizFetchAdDefaults`, `WhatsAppBizGetEstimatedAdReach` |
| Katalog yönetimi (yazma tarafı) | `WhatsAppCatalogAddProduct`, `WhatsAppCatalogEditProduct`, `WhatsAppCatalogDeleteProduct`, `WhatsAppCatalogCreateCollections`, `WhatsAppCatalogProductVisibilityUpdate` |
| Pazarlama-mesajı yayını ("Pro") | `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomAudiencesQuery`, `BusinessBroadcastProInsights`, `WAMarketingMessagesCustomAudienceCreateMutation` |
| Kişi yöneticisi / müşteri profilleri | `BizContactManagerProfiles`, `ContactManagerAccessState`, `WACustomerProfiles`, `UpsertWACustomerProfiles`, `DeleteWACustomerProfile` |
| Faturalama / abonelik (Meta-faturalı katmanlar) | `FetchSubscriptionState`, `FetchSubscriptionStateV2`, `WaSmbMetaOneTierPaymentPrefetchTargetQuery`, `AcceptBizAiPaymentTerms` |
| Sohbet-geçmişi dışa aktarma / 3P (GDrive) entegrasyonu | `FetchChatHistoryExportStatus`, `GDriveGetFiles`, `UploadHistoricalMetadata`, `Disconnect3PPartners` |
| Bağlı IG/FB hesabı | `SetIGDisplayContactInfoMutation`, `WAFBPageProfileImportGet`, `WhatsAppBusinessLinkedAccountsQuery` |
| QE/feature-flag altyapısı (business-tarafı) | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE` |

Tam 215-isimlik liste, yukarıda alıntılanan iki uygulamanın asset dosyalarından yeniden üretilebilir; burada kelimesi kelimesine yeniden üretilmemiştir (2.27.2.2: 230). `www`/`facebook-schema` doc_id **değerleri** (sadece operasyon adları değil) 2.26.45.x için diff'lenmemiştir; 2.27.2.2'de diff'lendi: uygulamalar arasında hiçbir paylaşımlı operasyonun `doc_id`'si farklı değildir (`found`). 15 ek Business-sadece operasyondan hangilerinin 2.27.2.2'de yeni olduğu `unknown`'dır (2.26.45.7 asset listesi tutulmadı).


### 5.4 Sürümler boyunca Business-sadece operasyon büyümesi ve tema sayıları — found

Geçişe göre Business-sadece `facebook-schema` operasyonları: 188 (2.26.37.6), 197 (2.26.39.3), 215 (2.26.45.7), 223 (2.26.49.5, türetilmiş), 230 (2.27.2.2). Aşağıdaki tema sayıları isim anahtar sözcüğüne göredir ve kovalar arasında örtüşür; 2.26.37.6 kovaları ayrıktır ve toplamı 188'dir, 2.26.39.3 değerleri yaklaşıktır ve gruplar 2.27.2.2'de **yeniden hesaplanmadı** (`unknown`).

| Tema | 2.26.37.6 | 2.26.39.3 (yaklaşık) |
|---|---|---|
| AI / agent (Maiba, coach, AI yanıtları, bilgi deposu, simülasyon, GenAI görseli) | 29 | ~60 (daha geniş sayıldı: monetizasyon GenAI görseli, `MetaAIBizAgentWA*` dahil) |
| Katalog / ticaret (lead-gen, randevu akışları, müşteri profilleri dahil) | 29 | ~39 |
| Onboarding / auth (39.3'te coexistence dahil) | 17 | ~42 (coexistence / onboarding / auth) |
| Reklamlar / CTWA | 16 | ~11 |
| Business Broadcast / pazarlama | 11 | ~24 |
| Coexistence (`Coex*`) | 11 | onboarding/auth kovasına birleşti |
| Kurallar / akışlar / randevu | 10 | ~16 |
| Faturalama / abonelik / uygunluk / QE | 2 | ~16 |
| Diğer | 63 | bölünmedi |

Kovalar geçişler arasında farklı çizildi, bu yüzden yalnızca yön kullanılabilir: büyüme AI/agent, Broadcast Pro ve CTWA'da yoğunlaşır.

**2.26.37.6'dan 2.26.39.3'e operasyon değişimi (`found`):** +10 yeni Business-sadece operasyon: `BbProSendingRestrictionQuery`, `BusinessBroadcastProCampaignContent`, `BusinessBroadcastProCustomerBaseNameQuery`, `BusinessBroadcastProDataSharingConsentMutation`, `BusinessBroadcastProDataSharingQuery`, `BusinessBroadcastProSetupSubscriberPoolMutation`, `CoexAppsAndServicesUnifiedOnboarding`, `CTWAPreviousAdsRecommendationQuery`, `WABBProUpdateCampaignMutation`, `WAMarketingMessagesCustomAudienceDeleteMutation`; -1 kayboldu: `BusinessBroadcastProPostCoexOnboardMutation`. Consumer-sadece `www`, `WaAutofillDeleteContactData` kazandı (2.26.38.10'da yeni). 2 Business-sadece `www` operasyonu (`BPAccessTokenAndSessionCookiesMutation`, `CatkitTypeaheadProxy`) 2.26.37.6'dan beri sabittir; 2 enforcement-appeal operasyonu 2.26.45.7'ye kadar katıldı.

**Consumer-sadece `facebook-schema` operasyonları (isim geçmişi):** 2.26.37.6 ve 2.26.38.10'da `AcDcCreateDigitalCommerceNonse`, 2.26.45.10'da `AcDcCreateCanonicalDigitalCommerceNonce` (§5.3), 2.27.2.2'de yine `AcDcCreateDigitalCommerceNonse`; bunun bir yeniden adlandırma mı yoksa iki ayrı operasyon mu olduğu `unknown`.

**2.27.2.2'de kalıcı-operasyon toplamları (`assets/*persist*ids.json` içindeki tüm schema'lar):** consumer 587, Business 793; Business-sadece 234 (230 `facebook-schema` + 4 `www`), consumer-sadece 28 (22 `www` + 6 `facebook-schema`). `found`.

**2.27.2.2'de küme eklemeleri (`found`, yalnızca Business `facebook-schema` kataloğunda bulunan operasyonlar):**

| Küme | Operasyonlar |
|---|---|
| Maiba simülasyonu ("Test your AI", §11.1) | `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (research archive notu bunları `www` altına koyar; 2.27.2.2 katalog kontrolü bunları `facebook-schema` içine yerleştirir) |
| Quick-Experiment kontrolleri ve maruz kalma loglaması | `CheckQEBool`, `WaFetchQEBool`, `WaFetchQEString`, `WhatsAppGraphQLCheckQE`, `WhatsAppGraphQLLogQEExposure` (string `/isAllowedCheckAsync/EXPERIMENT QE status=`) |
| Business "Vault" bulut depolaması için sunucu-tarafı A/B kolu | `SmbVaultExperimentArm`: `SmbVaultExperimentFetcher` (`X/H1e`), `in_test`, `fetched_at_ms`, `is_override` değerlerini `smb_vault_experiment` SharedPreferences dosyasında (`X/GvE`) saklar; veri sınıfı `SmbVaultExperimentCheck` (`X/G4n`); `is_override` bir sunucu/test-kullanıcısı override'ı düşündürür (`inferred`); alınana kadar kol yok (`unknown`) |
| Maiba / BizAi / bilgi / simülasyon / lead-gen / randevu | isim eşleşmesiyle yaklaşık 46 operasyon (`FetchAIAbilities`, `UpdateResponseSettingsV2`, `GenWhatsAppRules`, `KnowledgeRepoFetch`, `Maiba*`); 53 `maiba.smb.*` manifest bileşeniyle eşleşir (§12) |
| Instagram native auth | `SetIGWALinkNativeAuthMutation` (§11.1) |

Bu alt bölümdeki sınıf id'leri (`X/H1e`, `X/GvE`, `X/G4n`) yalnızca 2.27.2.2 konum belirleyicileridir.

---

## 6. İzin, manifest-bileşeni, asset ve build-bayrağı diff'i — found

### 6.1 İzinler

Her uygulamanın manifest envanterinden:

| | Business'a özel | Consumer'a özel |
|---|---|---|
| İzin | `com.whatsapp.permission.MIGRATION_CONTENT_PROVIDER` | `android.permission.RECEIVE_SMS` (2.27.2.2: artı `READ_CALENDAR`, `WRITE_CALENDAR`, `com.android.alarm.permission.SET_ALARM`) |

Her iki uygulama ek olarak kendi paket adları altında (`com.whatsapp.w4b.*` vs `com.whatsapp.*`) kendi-paket self-broadcast/maps izinleri talep ediyor — bunlar birbirinin paket-adı-değiştirilmiş eşdeğerleridir, işlevsel olarak yeni değildir ve yukarıda sayılmamıştır.

(2.27.2.2: consumer'da 94, Business'ta 91 `uses-permission` girdisi; `MIGRATION_CONTENT_PROVIDER` Business tarafından talep edilir, consumer ise onu bildirir (`protectionLevel=signature`) ve migration provider'larının `readPermission`'ı olarak kullanır. Sadece-consumer takvim/alarm izinleri bu tabloya göre yenidir; kullanımları `unknown`.)

Business, SMS-alma talep etmiyor. **Inferred**, koddan doğrulanmamış: Business hesaplarının OTP için cihaz-üzerinde SMS otomatik-okumaya güvenmek yerine daha çok bir Cloud/Business API yolundan kayıt olmasıyla tutarlı — ama bu mantık bu geçişte hiçbir kayıt-akışı koduna karşı doğrulanmamıştır.

Seri boyunca izin hareketi (`found`):

| Çift | Consumer-sadece | Business-sadece |
|---|---|---|
| 2.26.37.6 | `RECEIVE_SMS` | `MIGRATION_CONTENT_PROVIDER` (consumer'dan Business'a migration) |
| 2.26.38.10 / 2.26.39.3 | `RECEIVE_SMS`, `com.amazon.device.messaging.permission.RECEIVE`, `PKG.permission.RECEIVE_ADM_MESSAGE` (Amazon Device Messaging push) | `MIGRATION_CONTENT_PROVIDER`, `android.permission.ACCESS_LOCAL_NETWORK` |
| 2.26.49.6 / 2.26.49.5 | `RECEIVE_SMS`, `READ_CALENDAR`, `WRITE_CALENDAR`, `SET_ALARM`; `ACCESS_LOCAL_NETWORK` artık her ikisinde; ADM gitti | `MIGRATION_CONTENT_PROVIDER` |
| 2.27.2.2 | 2.26.49.6 ile aynı | 2.26.49.6 ile aynı |

### 6.2 Manifest bileşenleri

| Çift | Business-sadece | Consumer-sadece |
|---|---|---|
| 2.26.38.10 / 2.26.39.3 | 276 (273 activity, 3 receiver): `maiba.smb.*` ~50, `adscreation.lwi.*` ~36, `businessprofile.*` ~24, `marketingmessage.*` ~12, `coexistence.ui.*` ~8, artı `ordermanagement`, `order.smb`, `lists.smb`, `subscriptionui.smb`, `smbmultideviceagents.view` | 109 (92 activity, 9 service, 6 provider, 2 receiver); activity'lerin ~78'i `payments.*` (Hindistan UPI vb.), muhtemelen build kayması artı varyant paketleme, neden `unknown` |
| 2.27.2.2 (toplam 1.123 consumer vs 1.305 Business) | 306: ads `lwi`, `maiba`, `marketingmessage*`, `coexistence`, `metaverified`, `businessprofile*`, `flexiblecheckout`, `waloginmbs`, `wamosub`, `smbmultideviceagents`, `reachouttimelock.smb`, `facebook.react.devsupport.DevSettingsActivity` | 124: `caravan`, consumer `payments.indiaupi.*`, `pma.product`, `orbit*`, `pixel.besties`, Garmin/WearOS/ACDC, `metasaves`, `migration.export`, `subscriptionui.consumer`, `npci` |

- Business-sadece `<service>`: 2.26.37.6 ve 2.26.39.3'te yok; 2.26.49.5'ten itibaren `PKG.accountlinking.ipc.service.SmbLinkingService` (exported, action `com.whatsapp.w4b.wfl.OPERATION`). Consumer karşılığı: `WaAccountsCenterService` (`com.whatsapp.wfl.OPERATION`) artı exported `QuickSendsContactsProvider` (`com.whatsapp.qs.contacts`). 2.27.2.2'de consumer-sadece: 6 service (`WaAccountsCenterService`, Garmin/WearOS service'leri, `ACDCRegistrationService`, `CLRemoteServiceImpl` dahil) ve 9 provider (`OrbitSsoProvider`, `OrbitMessagesProvider`, `FamilyAppsCredentialsProvider`, `QuickSendsContactsProvider`, `StickerCommandProvider`, ...); Business-sadece provider'lar: 0.
- Business-sadece `<receiver>` (2.27.2.2'de 6): zamanlanmış pazarlama/premium alarm receiver'ları, `CreditExpiryReminderClockReceiver`, `BusinessBroadcastNotificationDismissedReceiver`, `BusinessPlatformSetupReminderBroadcastReceiver`, `ContentHubShareTargetReceiver`. 2.26.37.6/39.3'te yalnızca alarm receiver'ları ve bir coexistence kurulum-hatırlatıcı receiver'ı görüldü.
- Diğer Business-sadece exported bileşenler (2.27.2.2): `coexistence.bizapplink.CoexBizAppLinkActivity`, `fbusers.smb.weblogin.WebLoginResultHandlerActivity`.
- Reklam-yöneticisi giriş noktaları (yalnızca isimler; 2.26.37.6'da ve yine 2.27.2.2'de Business manifest'inde mevcut, consumer'da 0 isabet): `adscreation.lwi.` `HubV2Activity`, `ManageAdsRootActivity`, `NativeAdEditHubActivity`, `BkAdPerformanceActivity`, `WaBillingHubActivity`, `AdAccountSettingsActivity`, `AudienceInterestSearchActivity`, `CtwaResolvePaymentIntermediateLoadingScreenActivity`; `bizalerts.ui.BizAlertsActivity`; `bizdatasharing` activity'leri `SmbDataSharingActivity`, `PerCustomerSmbDataSharingActivity`. Sınıf gövdeleri kontrol edilmedi.
- Deep link'ler: Business `whatsapp-smb://` 61 host'a, consumer `whatsapp-consumer://` 58'e sahip; 58 paylaşımlı host aynıdır; Business-sadece: `customer-manager`, `r`, `sso`; consumer'da fazladan yok. Her iki manifest de `override-abprops` ve `whatsapp://bugbash` girdileri taşır (§11.3). Tam olarak bir `whatsapp-smb://biz-ai-hub` data girdisi.
- Orbit izinleri `PKG.orbit.permission.{MESSAGES,SSO}` (2.26.37.6): 2.27.2.2'de consumer manifest'i `OrbitMessagesProvider`, `OrbitSsoProvider` ve bir `permission.SSO` token'ı bildirir; `MESSAGES` token'ı bulunamadı (`unknown`). Meta wearable izinleri `com.facebook.wearable.companion.fbpermission.APP_LINKS` ve `com.meta.wearable.acdc.service.fbpermission.ACDC_SERVICE` consumer manifest'indedir.

Amazon Device Messaging (ADM): 2.26.38.10'da consumer-sadece (`assets/api_key.txt`, manifest bileşenleri `infra.push.adm.AdmMessageReceiver`, `AdmJobMessageHandler`, `AdmLegacyMessageHandler`, 6.1'deki iki ADM izni; `com/whatsapp/infra/push/adm` altındaki 5 wrapper sınıfı `ADMMessageHandlerBase`'i genişletir ve her iki varyanta da derlendi, yani gating sınıf varlığı değil asset + manifest + izindi). 2.26.49.6 ve 2.27.2.2'de her iki manifest'ten de yok, her ikisinde de `api_key.txt` yok (tek "amazon" isabeti her ikisinde de bulunan bir `in.amazon.mShop.android.shopping` `<queries>` girdisidir).

### 6.3 Asset'ler

| Taraf | 2.26.37.6 / 2.26.38.10 | 2.27.2.2 |
|---|---|---|
| Business-sadece | `WhatsAppSMBAndroidBundle.js.hbc`, `rctnavigation.json`, `mediatemplate`, `vec_anim_SMBProfile_{BusinessProfile,Hours,Location,Sign}.data` | değişmedi; `mediatemplate/` 14 dosya tutar (`template_list.json` artı SVG'ler) |
| Consumer-sadece | `app_modules(.json)`, `cl-{app,messages_en_us,util}.properties`, `validation.properties`, `version.properties`, `npci`, `i18n_de`, `api_key.txt` (yalnızca 38.10) | `app_modules/contents` her ikisinde var; consumer-sadece olan `i18n_*.json` kümesi (`i18n_de.json` dahil) artı `npu_sr_qnn*` config'leri (v68'den v81'e); `cl18/` (cl-app, cl-messages_en_us, cl-util, validation, version properties, `cl18/npci/npci_otp_rules.json`), üst-seviye `cl-*.properties`, `validation.properties`, `version.properties`, `npci/npci_otp_rules.json`, `compressed/strings/strings_{am,ha,om}.spo` |

2.27.2.2'deki split APK'lar (yalnızca `base.apk`: consumer 175.199.550 B, Business 194.612.605 B; arm64 split 17 MB / 16 MB, xxhdpi 2,6 / 2,9 MB, consumer `i18n_de` 0,4 MB). 2.26.37.6 boyutları (~148 MB / ~167 MB) muhtemelen tüm-kurulum boyutlarıydı ve karşılaştırılamaz (`unknown`).

### 6.4 Build-seviyesi bayraklar (2.27.2.2, her iki build) — found

- `android:debuggable="false"`, `allowBackup="true"`, `testOnly` yok, her iki ağaçta da `BuildConfig` sınıfı yok; build-tipi gate'leri ya derleme dışı bırakılmış ya da runtime'da kontrol edilir (ör. `MOCK Insights data requires a Debug build`, `Release app; not trying debug servers`, §11).
- `networkSecurityConfig` her ikisinde bayt-özdeş: sistem trust anchor'larıyla `base-config cleartextTrafficPermitted="true"` artı `certificates src="user" overridePins="true"` (`overridePins="true"` her iki ağaçta yeniden kontrol edildi); `facebook.com`, `instagram.com`, `jiomart.com`, `hatch-api.meta.ai` için clear-text kapalı; `whatsapp.com`, `whatsapp.net`, `wa.me`, `wl.co` için clear-text kapalı ve bir SHA-256 pin-set'i var. Kullanıcı anchor'larındaki `overridePins`'in pinlenmiş domain'leri zayıflatıp zayıflatmadığı: XML'den `inferred`, test edilmedi.
- `<queries>` her ikisinde de `com.google.android.apps.play.billingtestcompanion.BillingOverrideService.BIND` listeler (Play Billing test companion); release'de billing override'ı etkinleştiren bir kod yolu bulunamadı (`unknown`).

---

## 7. Baileys / velowa notu

Bu raporun yüzeyinin neredeyse hiçbiri sıradan bir WhatsApp Web istemcisinden (velowa veya herhangi bir Noise/multi-device-protokolü uygulaması) erişilebilir değildir:

- `mex`/`wamo` katalogları consumer'ınkiyle **özdeştir** (2.27.2.2: hâlâ özdeş) — orada Business'a özgü eklenecek hiçbir şey yok; herhangi bir WA Web istemcisi zaten aynı doc_id'lere sahiptir.
- 215 (2.27.2.2: 230) `facebook-schema` operasyonu (§5.3) gerçek Business-özgü GraphQL yüzeyidir, ama bunlar Business-**uygulama**-UI-güdümlü akışlardır (katalog düzenleme, reklam oluşturma, coaching/MAIBA, coexistence onboarding'i, agent auth), Business uygulamasının kendi hesap durumunun ardına ve birkaç kümede tamamen WhatsApp Business API/Cloud API sunucu tarafının ardına gated edilmiştir (coexistence, faturalama, reklam hesapları). Sıradan multi-device protokolünü konuşan bir WA Web istemcisinin bunların çoğuna ulaşacak bir yolu yoktur — bunlar hiç wire-protokolü özellikleri değildir, Business uygulamasının kendi UI'sinin Meta'nın business-platform backend'ine karşı yaptığı REST/GraphQL çağrılarıdır.
- Reklam-oluşturma / faturalama React Native yüzeyi (§3, §3.1) sadece Android-uygulama-UI'sidir (`libreactnative.so` tarafından render edilen gömülü JS ekranları); bununla ilgili hiçbir şey sohbet wire protokolüne binmez.
- Herhangi bir multi-device-protokolü ilgisi olan tek alan coexistence'tır (`coexistence`/`connectedaccounts`/`linkedaccounts`), cihaz/oturum temsili `WA_MANAGED_ACCOUNT.md` §9.3 ve `WA_LINKED_DEVICE_PAIRING.md`'deki (hesap tipi `HOSTED`, cihaz id'si 99, `platformType` 23/25-27) mevcut belgelemede kapsanmıştır — bu kısım, sadece-istemci-tarafı bir görünümün gidebileceği kadar ileridedir zaten.

Sonuç: bu rapor, Business APK'sının *ne içerdiğini* anlamak için kullanışlıdır, velowa için yeni bir wire-protokolü yüzeyi kaynağı olarak değil.

---

## 8. Bu rapor NEYİ doğrulamadı

| Boşluk | Neden | İzlenecek adım |
|---|---|---|
| İki uygulama arasında proto/wire-schema diff'i | **2.27.2.2: kısmen kapatıldı, bkz §8.1.** 2.26.45.x: `unknown`, inferred-same değil. Reconstruct pipeline'ının proto aşaması her iki build için de çalışmadı (her iki tarafta da `protoc_ok=False`); bu sürüm-yenileme geçişinde başka yerde kullanılan daha derin proto çıkarımı (1089 mesaj, `protoc` exit 0) sadece consumer'ın önceden var olan jadx decompile'ına karşı çalıştı — bu çalışma alanında `com.whatsapp.w4b` için eşdeğer bir decompile mevcut değil. Bir tane üretmek, bu oturumun sert güvenlik kuralı tarafından yasaklanan (daha önce analiz makinesini çökertti) tam-APK bir jadx çalışması gerektirir. Kanıtın yokluğu, yokluğun kanıtı değildir. | Sadece mesaj/proto sınıflarına kapsamlı tek-sınıf veya tek-DEX jadx çıkarımı (tam-APK decompile değil) |
| Hangi özellik(ler)in Business'a-özel React Native stack'i üzerinden render edildiği | Sadece paket/kütüphane-adı korelasyonu (`adscreation/lwi/react/*` en güçlü isimlendirme eşleşmesi, ama doğrulanmamış). 2.27.2.2: 19-rotalı tablonun tamamı faturalama (§3.1); yönlendirilmeyen bundle içeriği hâlâ bilinmiyor | `com/whatsapp/adscreation/lwi/react/*` sınıflarının kapsamlı decompile'ı |
| Consumer-sadece paket kümesi (282 yol) | 2.27.2.2: 14 kök §2.3'te listelendi. 2.26.45.x: bu geçişte tematik olarak kümelenmedi — görevin Business'a-özel yüzey çerçevelemesi göz önüne alındığında daha düşük öncelikli | 282-yol diff'i üzerinde özel bir geçiş |
| `www`/`facebook-schema` doc_id **değerleri** | 2.26.45.x: sadece operasyon **adları** diff'lendi. 2.27.2.2: yapıldı, hiçbir paylaşımlı operasyon farklı değil (§5) | 2.27.2.2 için yok |
| 2.27.2.2 için Business native-kütüphane listesi | Business build'i için `libs.so` superpack'i çıkarılmadı (§4) | Business `libs.so`'nun Device-oracle/Frida çıkarımı |
| Tam 215-operasyonluk `facebook-schema` listesi / değişkenler / yanıt şekilleri | Kümeleme sadece isim anahtar sözcüğüne göredir; hiçbir çağrı-noktası veya yanıt-alanı geri kazanımı denenmedi | Diğer raporların MEX operasyonları için yapıldığı gibi küme-başına hedefli çağrı-noktası izleme |
| Tema-başına `facebook-schema` sayıları ve hangi Business-sadece operasyonların 2.26.49.5'ten beri yeni olduğu | 2.27.2.2: sayılar yeniden hesaplanmadı (§5.4); 2.26.45.7 / 2.26.49.5 asset listeleri tutulmadı | 2.27.2.2 asset'ini yeniden kümele; her build'in kataloğunu research archive'de tut |
| Business native string'leri ve superpack payload'ları | Business native kütüphaneleri `libs.so` (superpack) içindedir ve çıkarılmadı; yalnızca consumer `Libs/` (§4.1) | Device-oracle/Frida çıkarımı |
| Hermes bundle içeriği (`WhatsAppSMBAndroidBundle.js.hbc`) | yalnızca `strings` ile göz gezdirildi (RN/Relay/Billing/Comet UI modül adları); bytecode disassemble edilmedi; framework'ünkinin ötesinde bir `__DEV__` anahtarı değerlendirilmedi | Hermes disassembly |
| `override-abprops` rotasının (`0x9a`) handler'ı, `menuitem_debug_new` DI bağlaması ve `Email Debug logs` | izlenmedi (§11.3, §11.1) | Rota handler'ını ve DI grafiğini izle |
| 115 Business-sadece ve 90 consumer-sadece kod için AB-prop adları; integer/string/JSON prop'lar | 2.26.35.8 legacy kataloğunda yok; yalnızca boolean reader numaralandırıldı; reader etrafındaki wrapper'lar taranmadı (kullanım sayıları alt sınırdır) (§12) | İsimleri 2.27.2.2 kataloğundan yeniden türet |
| 2.27.2.2'de node/stanza kodlaması ve ID şeması eşitliği | yalnızca `doc_id` eşitliği yeniden kontrol edildi (§10) | Binary-node token sözlüğünü ve `w:biz_utils` handler'larını karşılaştır |
| Gated bir özelliğin herhangi bir varsayılan veya sunucu-tarafı değeri | yalnızca statik; cihaz veya sunucu çalıştırması yok | Runtime testi (yapılmadı) |

### 8.1 Proto diff, consumer vs Business 2.27.2.2 — yapı found, anlam inferred (2.27.2.2)

- Research archive çıkarımı (`Tools/proto-extractor/research/2.27.2.2*`): consumer 1.102 mesaj / 256 enum, Business 971 mesaj / 256 enum, ikisi de `protoc` OK. `found`.
- İsimden bağımsız imza eşleştirmesi (`diff_versions.py`: alan numarası, tip türü, label), consumer → Business yönünde 969 Business alan-taşıyan sınıf (1.099 consumer) üzerinde çalıştırıldı: **944 özdeş**, 14 değişmiş (benzerlik >= 0,6), 11 eşleşmemiş; 70 consumer sınıfının Business karşılığı yok. Ters yön: 1.016 özdeş, 28 değişmiş, 55 consumer sınıfı eşleşmemiş, 13 Business sınıfı consumer'da eşleşmemiş.
- 14 değişmiş satır çoğunlukla çıkarıcı tarafından yeniden normalleştirilen `configOverrides`/map-tipli alanlardır (research archive NOTE'u, bu tür satırları wire değişikliği saymadan önce kontrol etmeyi söyler) artı `F12` (`loggingContext`, `providerContext`). 11 eşleşmemiş Business sınıfı Business-adlı alan taşımaz (`configOverrides` içeren AI-agent istek/yanıt zarfları, `UiM` iptal listesi, `F0K` müzik kullanıcı id'si, `P1w`/`P20` görev kartları ve birkaç 1-2 alanlı map). Sınıf id'leri yalnızca 2.27.2.2 konum belirleyicileridir.
- `Message` wrapper'ı (üst-seviye konteyner mesaj) alan sayısı: 2.26.37.6'da her iki varyantta 110 (Business proto'su kendi decompile'ından çıkarıldı), 2.26.49.6 / 2.26.49.5'te ve 2.27.2.2'de her ikisinde 119 (maks alan numarası 142; alan-numarası ve ad listeleri varyantlar arasında özdeş; wrapper sınıf id'leri 2.26.49'da `NEH`/`FHH`, 2.27.2.2'de consumer `C0260DAz` / Business `C0175CTq`). 2.27.2.2 toplamları: consumer 1.102 mesaj + 256 enum, Business 971 + 256. Hiçbir çiftte `Message` seviyesinde Business-sadece wire mesaj tipi yok (`found`).
- Okuma: Business wire schema'sı consumer schema'sının yakın-alt-kümesidir; Business-sadece hiçbir proto mesajı tespit edilmedi. Bu, yapısal eşleştirmeden **inferred**'dır (genel birkaç-alanlı bir imza tesadüfen eşleşebilir); alan-alan semantik bir diff değildir ve hiçbir şey canlı çalıştırılmadı.

---

## 9. Ayırt edilmesi gereken noktalar

| A | B |
|---|---|
| WhatsApp Business **uygulaması** (`com.whatsapp.w4b`) — kendi paket kümesine sahip ayrı bir APK, bu rapor | WhatsApp Business **API / Cloud API** — bir işletme numarasının mesajlarının sunucu tarafı barındırması/relay'i; özel bir istemci APK'sı yok, herhangi bir istemcide doğrulanmış-ad sertifika alanları üzerinden sinyallenir (`WA_MANAGED_ACCOUNT.md` §9) |
| Business uygulamasının `coexistence`/`connectedaccounts`/`linkedaccounts` paketleri — uygulamanın bir Cloud API sağlayıcısına köprülenmesi için kendi UI'si | Bir işletme numarası uygulamayı ve API'yi aynı anda çalıştırdığında bir **eş**in istemcisi (consumer veya Business) tarafından görülen `business_state_id` coexistence banner'ları (`WA_MANAGED_ACCOUNT.md` §9.2) |
| Managed Account (`ManagedAccount*`, PAA/PMA/PMTA) — ebeveyn denetimi altındaki bir reşit olmayanın kendi **consumer** hesabı | Business uygulaması — bir işletmenin hesabı, tamamen ilgisiz bir kavram, kod/schema örtüşmesi yok |
| `mex`/`wamo` doc_id katalogları — her iki uygulamada byte-özdeş operasyon-adı kümeleri | `facebook-schema` doc_id kataloğu — 215 operasyon sadece Business'ta var; Business-özgü GraphQL yüzeyi gerçekte burada yaşar |
| Katalog/profil/etiket **görüntüleme** — consumer'da da bulunan paylaşımlı paket kökleri (böylece bir consumer kullanıcısı bir işletmenin kataloğuna göz atabilir) | Katalog/profil/etiket **düzenleme** — Business'a özel paket kökleri (sadece işletmenin kendisinin erişebildiği yazma tarafı) |

---

## 10. Sürümler boyunca wire-seviyesi eşitlik — found

Binary-XMPP katmanında varyantlar her çiftte neredeyse özdeştir; ayrışma GraphQL/`doc_id` katmanında ve uygulama kodundadır (§5), stanza yüzeyinde değil.

| Yön | Bulgu | Sürüm |
|---|---|---|
| Business-sadece namespace | tam olarak bir tane: `w:biz_utils`; consumer-sadece namespace yok | 2.26.37.6, 2.26.38.10 / 2.26.39.3, 2.26.49.6 / 2.26.49.5, 2.27.2.2 |
| Namespace literal sayısı (smali'nin `const-string` taraması, alt sınır) | consumer 30 / Business 31 (2.26.37.6, 2.26.39.3); consumer 29 / Business 30 (2.26.49.6, 2.27.2.2: `w:biz:p2b_report` artık her iki uygulamada da literal değil) | çift başına |
| `w:biz_utils` taşıyıcı sınıfı | `X/GMN` (2.26.37.6), `X/PCY` (2.27.2.2, `smali_classes13`); sınıf id'leri döner | çift başına |
| `w:biz_utils` öznitelikleri | 2.26.37.6: `accept_pay`, `amount`, `auth_token`, `cpf` / `cpf_value` (Brezilya vergi id'si), `credential_id`, `email`, `device_locale`, `fetch`, `action_id`. 2.27.2.2: `accept_pay`, `credential_id`, `device_locale`, `payment_config_id`, `success_url` ve `w:pay` action'ları `br-get-merchant-config`, `br-get-p2m-checkout-session`, `remove-custom-payment-method`, `recover-account`; `cpf`/`cpf_value`/`auth_token`/`email`/`amount` orada yeniden grep'lenmedi (`unknown`) | çift başına |
| `w:biz_utils` amacı | Business ödeme/onboarding yardımcı IQ'su; öznitelik adlarından `inferred`, runtime'da doğrulanmadı | hepsi |
| Paylaşımlı business IQ namespace'leri | `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback` (ve 2.26.39.3'e kadar `w:biz:p2b_report`): consumer bunları business hesaplarıyla etkileşmek için gönderir; Business özel bir katalog/sipariş stanza protokolü kazanmaz, katalog/sipariş akışları bunlar artı GraphQL üzerinden çalışır | 2.26.37.6, 2.26.39.3; `directory`/`msg_feedback` 2.27.2.2'de yeniden doğrulandı |
| `Message` konteyneri | her ikisinde 110 alan (2.26.37.6), her ikisinde 119 (2.26.49.x, 2.27.2.2); ticaret tipleri (`orderMessage`, `productMessage`, `interactiveMessage`, `buttonsMessage`, `listMessage`, `templateMessage`, `paymentInviteMessage`) consumer proto'sunda zaten mevcuttur | bkz §8.1 |
| Binary-node framing, token sözlüğü | paylaşımlı kod ve paylaşımlı superpack-paketli native'ler, dolayısıyla node-katmanı ayrışması gözlenmedi; 2.27.2.2'de yeniden kontrol edilmedi (`unknown`) | 2.26.37.6, 2.26.38.10 / 2.26.39.3 |
| ID'ler | `mex`/`wamo`/`_client-persist` bayt-özdeş (§1.1); paylaşımlı `www`/`facebook-schema` operasyonlarının 2.27.2.2'de 0 `doc_id` farkı var; stanza id/JID şeması: 2.26.37.6'da fark görülmedi | çift başına |

2.26.37.6'da consumer `xmlns` kümesi (30): `fb:graphql`, `fb:multiway`, `fb:thrift_iq`, `fb:update`, `urn:xmpp:ping`, `urn:xmpp:whatsapp:account`, `urn:xmpp:whatsapp:dirty`, `urn:xmpp:whatsapp:push`, `w:account_defence`, `w:auth:backup:token`, `w:auth:key`, `w:b`, `w:biz`, `w:biz:catalog`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, `w:comms`, `w:comms:chat`, `w:g2`, `w:gp2`, `w:interop`, `w:m`, `w:mex`, `w:p`, `w:pay`, `w:profile:picture`, `w:qr`, `w:stats`, `w:sync:app:state`. `fb:graphql`, `fb:multiway`, `fb:update`, `urn:xmpp:whatsapp:dirty`, `w:account_defence`, `w:biz:directory`, `w:biz:msg_feedback`, `w:biz:p2b_report`, research archive'in daha eski `2.26.20.8` namespace konusunda listelenmemişti; yeni mi yoksa sadece daha önce listelenmemiş mi olduğu `unknown`.

---

## 11. Developer, debug, mock ve beta yüzeyleri — found (2.27.2.2)

Her iki 2.27.2.2 build'inin statik smali/res/manifest/asset diff'i (consumer 310.408 vs Business 321.946 benzersiz `const-string` değeri, diff'lendi ve `debug|internal|dogfood|mock|demo|beta|sandbox|staging|fake|override|simulat|force_|experiment|bypass|killswitch` ile filtrelendi; `res/values/strings.xml` ve `public.xml` id diff'i). Etiketlenmedikçe her şey `found`; hiçbir şey cihazda veya sunucuda çalıştırılmadı, dolayısıyla her "varsayılan" gözlenen bir değer değil, kod varsayılanıdır. Sınıf id'leri (`X/...`) 2.27.2.2 konum belirleyicileridir; Business ve consumer `X/` id'leri birbiriyle ilgisizdir.

### 11.1 Business-sadece yüzeyler

| Yüzey | Kanıt (2.27.2.2) | Varsayılan / erişilebilirlik |
|---|---|---|
| React Native `DevSettingsActivity` ("Debug Settings") | manifest `com.facebook.react.devsupport.DevSettingsActivity`, `exported="false"`, intent filter yok, manifest dışında referans yok; `js_dev_mode_debug` (varsayılan true), `js_minify_debug` (false), `animations_debug` (false), `debug_http_host` içeren `PreferenceActivity`; RN dev-support yöneticisi stub'lanmış (`ReactHostImpl` `X/YpI` yalnızca `DevSupportManager.onNewReactContextCreated()` loglar); pref'lerin etkisi `inferred` | erişilemez; ölü kod |
| RN sandbox modülü `RelayAPIConfigModule` | `com/facebook/catalyst/modules/fbauth/`; JS'ten çağrılabilir `getSandbox(Callback)` / `setSandbox(String)`, `sandbox_subdomain` saklar (regex `[A-Za-z0-9]+([._-][A-Za-z0-9]+)*`, maks 253 karakter), constructor varsayılanları `facebook.com` / `graph`; amaç (Graph API'yi bir Meta dev sandbox host'una yönlendirmek) `inferred`; ağ katmanının bunu okuyup okumadığı: `unknown` | kapalı (boş); JS çağrısı veya pref düzenlemesiyle etkinleşir |
| RN framework debug kancaları | `ReactWebViewManager` prop'u `webviewDebuggingEnabled`, `I18nUtil` `FORCE_RTL_FOR_TESTING`, `unstable_devToolsRequestId`, `ReactNative__DevToolsSettings`, `okhttp3.mockwebserver.MockWebServer` string'i | etkisiz, UI'ye bağlı değil |
| Insights mock verisi | `com.whatsapp.businesstools.insights.v2` (`InsightsOverviewActivity`, `InsightsDetailActivity`, `exported="false"`); enum `X/N2J` `LIVE`/`MOCK`; intent extra'ları `initial_data_mode` (null = LIVE), `metric_ids`; MOCK, `IllegalArgumentException("MOCK Insights data requires a Debug build")` ile biter (`DefaultInsightsMetricsProvider.A00`, `X/OGM`, `X/Mkj`); `X/OSk` içindeki veri-kaynağı seçici string'leri `Choose data source` / `Live data` / `Mock data`, `InsightsOverviewActivity.A09` false olduğunda gösterilir (`A09`, `X/NRi.A00()`'dan); seçicinin release'de gösterilme koşulu: `unknown`; id'ler `insight_in_development`, `mock_locations_button`, `action_add_mock_data`, `new_test_button` Business-sadece | LIVE; MOCK release'de kullanılamaz |
| Business Home "Organize your day" mock senaryoları | `X/Nzq` sabit kodlu kartlar `mock_organize_day_{no_chats_ad,no_chats_broadcast,chats_down_ad,chats_down_broadcast,no_status_post,no_status_link,waiting_up_ai,waiting_up_quick_replies}` ve deep link'ler (`whatsapp-smb://advertise`, `business-broadcast?destination=create`, `status?gallery=1`, `biz-linked-accounts`, `biz-agents-onboarding`, `biztab/quick-replies`); `X/NB6` yüzeyi `MOCK_WHATSAPP_FOR_SMBA_BUSINESS_HOME_ORGANIZE_DAY_QP`; `X/5Uj` GraphQL isteğine bir `mock_scenario` değişkeni ekler (log `section filters recognized, mock scenario requested: `); setter `unknown` (UI çağıranı yok) | kapalı; gerçek QP yolu kullanılır |
| Maiba "Test your AI" / demo modu | `maiba.smb.demomode.ui.MaibaDemoModeActivity` (+ `CustomPrompt`, `Feedback` fragment'ları, `SimulationStatePollingManager`); giriş enum'u `TEST_YOUR_AI` (`X/4Vy`); id'ler `test_ai_button`, `test_ai_entrypoint_viewstub`, `demo_mode_composer_banner*`; destekleyen operasyonlar `StartSimulation`, `SimulationState`, `FetchSimulationPrompts`, `SubmitSimulationFeedback`, `CoachSimulationMessage` (§5.4); yerel fixture'lar `maiba_simulation_id_mock_consumer_` / `maiba_simulation_id_mock_ai_` ve sabit kodlu örnek sohbet | sunucu-gated; AB/QE gate'i çözülmedi; ilgili legacy-adlı prop'lar `BIZ_AI_COACHING_ENTRYPOINT_IMPROVEMENTS` (24466), `BIZ_AI_HOME_SETTINGS_SEARCH` (14854), varsayılan false |
| Maiba deep-link mock rotaları | `whatsapp-smb://biz-ai-hub...` için rota enum'u `X/4UO` (handler'lar `X/5H*`): `/appointments/mock`, `/appointments/mock-disconnected`, `/appointments/mock-empty`, `/demo-mode-conversation` üretim rotalarının yanında (`/ai-checklist`, `/review-knowledge`, `/knowledge-center`, `/ai-replies`, `/chat-history`, `/finish-setup`, `/ads-upsell`, `/lead-gen-collect-info`, `/select-catalog`, `/review-chats`, `/ai-handoffs`, `/oauth/biz_ai_redirect`, `/appointments`, `/customer-appointments`, `/retry-onboarding`, `/gdrive-connect`, `/connections`, `/setup-payment`, `/verbatim-review`); `MaibaReviewChatsActivity` URI sorgusu `mock_scenario`, `section_ids` okur | göz atılabilir bir `biz-ai-hub` girdisi; release'in mock rotalarını kabul edip etmediği: `unknown` (handler izlenmedi) |
| Google Business Profile demo akışı | string'ler `Demo flow - production will use Google OAuth to verify business ownership`, `Mock multiple locations`, `Google Place ID`, `Enter a Google Place ID to link your business profile`; Compose ekranı `X/OIq` (`google_place_id_field`, `mock_locations_button`); activity'ler `ConnectGoogleAccountActivity`, `GoogleAccountSettingsActivity`, `GoogleEligibilityApiOptOutActivity`; bitmemiş bir yer-tutucu akış olarak okunması `inferred`; en yakın adlandırılmış prop `WA_GOOGLE_ELIGIBILITY_API_OPT_OUT_ENABLED` (varsayılan false) | gate `unknown` |
| Gizli "Debug IG Native Auth" menüsü | `ConnectedAccountsActivity` menüsünde `action_debug_ig_native_auth` (`0x7f0b0306`, `visible="false"`); hiçbir smali bu id'ye referans vermez; Instagram native auth `connectedaccounts.ig.nativeauth.*`, `IgNativeAuthLauncherImpl`; `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (26751 = `0x687f`, varsayılan false) `IgNativeAuthViewModel$loadAccounts$1` ve `IgNativeAuthLauncherImpl` içinde okunur (doğrulandı); `SetIGWALinkNativeAuthMutation`, extra `force_linked_account_refresh` | ölü menü öğesi |
| "Email Debug logs" menüsü | `X/8D7`, bir Guava `Optional` alanı (`A0B`) mevcut olduğunda menü öğesi id 3'ü ekler; string consumer'da yok; DI varlığı bilinmiyor (yok varsayıldı) | `unknown` |
| Debug SharedPreferences (yalnızca okumalar, yazıcı bulunamadı) | `debug_skip_first_send_delay` (Broadcast "For you" carousel'i, `X/A61`, `X/A5j`); `pref_should_show_quality_survey`, `pref_is_debug_quality_survey` (varsayılan true; CTWA kalite anketi `CtwaQualitySurveyViewModel$loadQualitySurvey$1` bir `[Debug]` yer-tutucu anket oluşturur; AB `CTWA_CONVERSATION_QUALITY_SURVEY_ENABLED` varsayılan false); `ae_precheck_debug_override_ineligible` (`AeEligibilityPrecheckManagerImpl`, detected-outcomes ön kontrolünü uygun değil olmaya zorlar); `maiba_suggestions_education_banner_{cooldown_override_ms,impressions_per_cycle_override,max_cycles_override}` (`X/5UV`); `smb_qp_emergency_force_fetch_last_handled_nonce` (`X/O4C`, sunucu güdümlü: `inferred`) | yalnızca bir debug build, root/dosya düzenlemesi veya sunucu-pushlu pref'lerle ayarlanabilir |
| Billing BUAT rotaları | `assets/rctnavigation.json`: `BillingHubBUATRoute`, `BillingWizardBUATRoute` test rotalarına benziyor; "BUAT"ın "business user acceptance test" olarak okunması `inferred` (§3.1) | yönlendirilen RN kümesinde |
| Business-sadece exported giriş noktaları | `SmbLinkingService` (action `com.whatsapp.w4b.wfl.OPERATION`), `CoexBizAppLinkActivity`, `WebLoginResultHandlerActivity` (§6.2) | exported |

### 11.2 Consumer-sadece yüzeyler

| Yüzey | Kanıt (2.27.2.2) | Varsayılan |
|---|---|---|
| Labyrinth yedekleme/senkron debug deposu | paket `com.whatsapp.labyrinth` (`LabyrinthJniBridge`, `LabyrinthSyncJob`, `CompanionTestMessage`, `Backup`, `Epoch`, `Device`); operasyonlar `WaCreateLabyrinthBackupMutation`, `WaDeleteLabyrinthAccountMutation`, `WaDeleteLabyrinthThreadsMutation`, `WaRotateLabyrinthEpochMutation`, `WaUploadLabyrinthMessagesMutation`, `WaGetServerEncryptionKey`; SharedPreferences dosyası `labyrinth_debug` (`X/R0l`), yalnızca anahtar adları kaydedildi: `backup_id`, `device_id`, `epoch_id`, `orf_client_state`, `mailbox_root_*`, `epoch_*`, `recovery_code`, `global_sync_backup_id`, `created_backup_state`, `enabled_feature`, `debug_toasts_enabled`; `enabled_feature` enum'u `X/Pvj` = `INTERNAL_INDEXING`, `SIDECHAT`, `COMPANION_TEST_BACKUP`; `QZy` `LabyrinthSidechatConfig/isUploadEligible result=false reason=privateProcessingDisabled/uploadDisabled` loglar; `debug_toasts_enabled`, `LabyrinthSyncJob`'un toast göstermesini sağlar | hepsi kapalı; UI yazıcısı bulunamadı |
| Caravan (eSIM / planlar) | `CaravanActivity`, `CaravanEntryActivity` (`exported="false"`), receiver `caravan.esim.EsimDownloadReceiver` (action'lar `...DOWNLOAD_RESULT`, `...SWITCH_RESULT`), `whatsapp://` altında deep-link host'u `caravan`, 11 `Caravan*` operasyonu | gate `unknown` (sunucu/AB-gated görünüyor) |
| Hera / ARCI wearable (akıllı gözlük) | legacy-adlı prop'lar: `ARCI_DEBUG_VIEW_ENABLED` (9245, `HeraPluginImpl`), `ARCI_TCP_SERVER_ENABLED` (9241, kod `X/F6u` içinde, bağlantı `inferred`), `ENABLE_ARCI_LOGGING` (12267, true), `ARCI_RELAY_ALWAYS_ON_ENABLED` (18855, true), `WA_ON_GARMIN` (17317), `CRSC_ENABLED_WEAROS` (13282), `SATELLITE_NETWORK_ENABLED` (18095), `HN_ENABLE_WA_GROUP_VIDEO_CALL` (22283), `DISABLE_META_AI_FOR_GARMIN` (true); string'ler `MockRawAudioSink`, `MockRawAudioSource`, `[codec-bypass]` (`HeraEncodeBypass`), `Simulating BLE, sleeping `, `Simulator connected`, `Waiting for simulator connection.` (`X/RQS`), `Simulated IMU sample ready`; `SocketClientTransport` `com.facebook.stella`'ya bağlanır, yalnızca uygulama debug-imzalıysa `com.facebook.stella_debug`'a düşer (`Release app; not trying debug servers`) | release imzası debug sunucusunu asla denemez |
| Hindistan UPI / ödeme test araçları | `psp_test_tool_enabled` (`X/JMY`), menü `menuitem_psp_test_tool`, `menuitem_debug_fetch_bill_details`; `PAYMENTS_INDIA_BILL_PAY_UAT_ENV_ENABLED` (17034, varsayılan false, `X/K0L`, `X/Jyo`); `PAYMENT_SKIP_DEVICE_BINDING_PRECHECKS` (1774, varsayılan **true**, `IndiaUpiSimVerificationActivity`); `IndiaUpiMpinDebugActivity` string'i (her iki build); `FBPAY_DEBUG_PIN` yalnızca bir sunucu enum değeri; Business'ın kendi `payments.indiaupi.smb.*`, `brazilpay.smb.*`, `PAYMENTS_BR_*` var, UAT prop'u bulunamadı | UAT kapalı |
| Ürün kodundaki test kancaları | `PmaGraduationNuxActivity` extra'sı `extra_debug_skip_server_call` (varsayılan false, `exported="false"`); `ContextualAgeCollectionRepository$verifyParentalControlsDob$2$2`, `nbac_mock_appeal_token` literal'iyle bir istek oluşturur (etkisi doğrulanmadı); `USE_TEST_AGE_SIGNAL` paylaşımlı | kapalı |
| Varsayılan durumu bilinmeyen bileşenler | Orbit (`OrbitMessagesProvider`, `OrbitSsoProvider`, `companiondevice.orbit`), Pixel Besties (`pixel.besties.*`, action'lar `...ACTION_CHAT/INVITE`), `MetaSavesPreviewActivity`, iOS migration export (`migration.export.*`, action `com.whatsapp.intent.action.migrate.ios.START`), Hindistan hediyelemesi (`payments.indiaupi.gifting.*`), `UnlinkedYouthAfsSubscriptionCancellationActivity`, `WearOsCtaActionReceiver`, Garmin ConnectIQ bağlaması | `unknown` |

### 11.3 Her iki build'de bulunan mekanizmalar

| Mekanizma | Kanıt | Not |
|---|---|---|
| İsmen referans verilen ama **gönderilmeyen** debug-tools activity'leri | string'ler `com.whatsapp.debug.core.library.DebugToolsActivity`, `...debug.core.tools.wamo.WamoAfsDogfoodingHubActivity`, `...debug.wamo.WamoStatusDebugActivity`, `...payments.indiaupi.debug.ui.IndiaUpiPspTestToolActivity`, `...calling.debug.bcall.BCallSubscriberActivity`; smali sınıfı yok, manifest girdisi yok | yalnızca dahili build'lerde bulunur; `HomeActivity` ve AI fragment'ları (`X/4yO`, `X/55o`) `menuitem_debug_new` menü id'sini (`0x7f0b2add` consumer / `0x7f0b3400` Business) `Intent.setClassName(..., DebugToolsActivity)` ile işler; menü öğesi kodda eklenir, hangi build tipinin eklediği `unknown` |
| Debug-tools string kayıt defteri | `X/Wu5` (consumer) / `X/WG8` (Business) `DEBUG_TOOLS_*` anahtarlarını eşler: About, Accessibility, Contacts, Conversation logging, Cron, Data Generator, Database Subsystem, Desktop Cross Sell, Gestures Education, Group Appeal, Logs, Privacy Disclosure, Privacy Tip, Reactions, Stickers, Threads logging, User Notice Framework, User Session, config kaydet/kopyala/sıfırla/override edilmiş; uyarı "Make sure to disable flows_ssl_pinning_enabled abprop, if you are pointing to OD" (on-demand sunucu) | araç UI'si yok |
| `OsmosisImporterActivity` | int extra `com.whatsapp.migration.extra.OSMOSIS_DEBUG_INITIAL_SCREEN` (varsayılan 3) | sohbet-migration importer başlangıç ekranı |
| `BackupDebugActivity` | `com.whatsapp.backup.debugscreen`, etiket "Backup debug", `exported="false"`, view'lar `backup_debug_abprops_*`, `backup_debug_estimate_*`, `backup_debug_storage_banner_*`; yalnızca Kotlin fonksiyon referansları `X/K1u` / `X/Gxf` tarafından referans verilir | |
| Dogfooder tanılamaları | `DogfooderDiagnosticsActivity`, `DogfooderDiagnosticsDetailReportActivity` (pref'ler `dogfooder_diagnostics_preferences`, olaylar `dogfooder_diagnostics_events`, etiket `[DogfooderDiagnostics]`); koddan başlatılır; `ANDROID_DOGFOODER_DIAGNOSTICS_ENABLED` (7814, varsayılan false), doğrudan reader kullanımı bulunamadı, dolayısıyla gate `inferred` | |
| Managed-account ve diğer debug ekranları | `ManagedAccountDebugConnectionActivity`, `ManagedAccountDebugPinAuthActivity` (intent filter yok); `DebugAccountInfoBottomSheetFragment`, `DebugBotProfileBottomSheetFragment`, `WDSListItemDebugPanel` (`ENABLE_WDS_LIST_ITEM_DEBUG_CONTROL_PANEL` 7852, varsayılan false) | |
| Meta AI incognito / TEE debug | pref'ler `pref_tee_debug_config_overrides`, `pref_tee_debug_config_overrides_enable`, `pref_tee_incognito_use_case_override`, `tee_debug_request_overrides`; Compose satırı "Incognito use case" (`Default (gtm1/ABProp)` veya özel; `X/5O0` consumer, `X/5UJ` Business); `metaai.incognito.internal.IncognitoChatSettingsActivity` | |
| VoIP debug kaydı | `JNIUtils.getDebugVoipRecord{Decoder,Encoder,PreprocessedCapture,RawCapture,RawRender}Video()` `waDebugBuildSharedPreferences`'a dokunduktan sonra sabit kodlu `return false` | release stub'ı, derleme-gated |
| Debug pref'leri / argümanları | `debug_force_smb_intro` (`ListsEducationalBottomSheetFragment`), `debug_shared_device_prototype` (`LinkedDevicesActivity`), `debug_afi_bypass_server_eligibility` (`WamoStatusPlaybackFragment`), `debug_simulate_new_years_day`, `debug_key_validity_ms`, `debug_chat_host`, `debugGraduationScreenShownInRelease`, `pending_invite_reminder_debug_prefs`, `subscription_debug_pref_file`, `args_is_debug_flow`, `extra_unknown_age_debug_*`, `debug.wa.osmosis_override`, `debug.wa.parallel_export_override` | |
| Beta programı UI'si | string'ler "Join the beta program", "Early access to features", "Leave the beta program?"; id'ler `beta_optout_button`, `beta_optout_text`, `beta_text` (consumer `X/IWu`, `X/Mvi`; Business `X/FKY`, `X/89A`); Business-sadece ekstralar: bekleme listesi metni "the beta is full right now ... allow more businesses" ve destek konusu "Question about WhatsApp Business (Beta) for Android" | |
| Dogfood dürtmesi ve dahili-test prop'ları | `SettingsTabActivity`, `DOGFOODING_NUDGE_SETTINGS_ENTRYPOINT_ENABLED` (22822 = `0x5926`, varsayılan false; her ikisinde doğrulandı) olduğunda `settings_dogfooding_nudge`'ı (`0x7f0b4025` consumer / `0x7f0b4b60` Business, "Join Beta" / "Become a dogfooder") inflate eder; `IS_INTERNAL_TESTER` (2945), `IS_META_EMPLOYEE_OR_INTERNAL_TESTER` (1777, `WaFaConfigFetcher`), `INTERNAL_IN_APP_BUG_REPORTING_ENABLE` (2090), `PUBLIC_BUG_REPORTING_ANDROID` (10127), `INTERNAL_RAGE_SHAKE_ENABLED` (4392, `feature_in_development_switch` ile `InAppBugReportingActivity`), hepsi varsayılan false | |
| Bug bash | her iki manifest'te deep-link host'u `whatsapp://bugbash`; string'ler `BugBashSession`, `BugBashMinVersion`, `bugbash_variant_override`, `bugbash_uri`; metin "You joined the bug bash", "Start bug bash", "This test requires version %1$s or newer. Install the latest beta, alpha or debug build."; parser `X/Hsh` (consumer) / `X/Eic` (Business) | |
| `override-abprops` deep link'i | `whatsapp-consumer://override-abprops` ve `whatsapp-smb://override-abprops`; her iki parser da host'u bir giriş-noktası tamsayısıyla rota koduna `0x9a` eşler; `0x9a`'yı tüketen handler bulunamadı | kullanılabilirlik ve yalnızca-dahili durumu `unknown` |

Paylaşımlı dev-benzeri AB prop'ları (her iki build'de okunur, aksi belirtilmedikçe legacy katalog varsayılanı false; canlı hesap-başına değer sunucu tarafında, `unknown`): `BLOKS_IS_EMPLOYEE_ANDROID` (549), `IS_EMPLOYEE_ACCOUNT` (12978), `WAMO_IS_INTERNAL_TESTER` (13886), `BIZ_SEARCH_INTERNAL_DOGFOODING_ENABLED` (6743), `ANDROID_ENABLE_VIDEO_DEBUG_OVERLAY` (20031), `INTERNAL_GROUP_INDICATOR`, `ENABLE_SYNCD_DEBUG_DATA_IN_PATCH`, `USE_TEST_AGE_SIGNAL`, `AURA_SUBSCRIPTION_SIMULATION_ENABLED`, `AI_INFRA_TEE_TEST_REQUEST_ENABLED`, `HN_DOGFOODING`, `MALIBU_DOGFOODING`, `BLOKS_ENABLE_DEBUG_ERROR_NOTIFICATION` (varsayılan true), `OVERRIDE_INTERACTIVE_MESSAGE_TYPE_STRING_ENABLED` (varsayılan true), `NATIVE_LIB_SANDBOXING_ENABLE_{OPUSFILE,MOZJPEG,OXIDIZED_CURVE25519}`, `ANIMATED_EMOJIS_{TEST_ASSET,DOGFOOD_TEST_ASSETS}_ENABLED`.

---

## 12. Business-sadece sunucu-gated özellikler, varsayılan kapalı — found (2.27.2.2)

Kod mevcut (`found`); "varsayılan kapalı", 2.26.35.8 legacy AB kataloğu `target_default`'undan okunan kod varsayılanıdır (2.27.2.2'de kademe `inferred`); gerçek hesap-başına durum `unknown`.

Yöntem: boolean'lar MobileConfig reader'ında (`LX/07T` consumer, `LX/07G` Business) `->A1J(I)Z` ile okunur; ona geçirilen her integer sabiti çıkarıldı: consumer 4.548 kod, Business 4.796, Business-sadece 546, consumer-sadece 298, paylaşımlı 4.250; isimler `Protocols/ab-props/research/2.26.35.8/android-legacy-code-catalog.csv`'den, 115 Business-sadece ve 90 consumer-sadece kodun orada adı yok. Integer, string ve JSON prop'lar numaralandırılmadı; wrapper'lar (`A0I`/`A0F`) taranmadı, dolayısıyla sayılar alt sınırdır.

| Özellik | Kanıt | AB prop'ları (legacy adlar, varsayılan) |
|---|---|---|
| AI agent (Maiba / Meta Business Agent) | `maiba.smb.*` 53 manifest bileşeni (gdrive bağlantısı, bilgi deposu, partner hub'ı, ödemeler ana sayfası, 1p takvim, kurallar, coaching, sohbet-geçmişi dışa aktarma, sohbet incelemesi, muse bağlantısı); ~46 eşleşen operasyon (§5.4) | `BIZ_AI_CHAT_HISTORY_EXPLICIT_OPT_IN_ENABLED` (29017), `BIZ_AI_PAYMENT_METHOD_LINKING_ENABLED`, `BIZ_AI_THREAD_STATUS_SYNC_ENABLED`, `BIZ_AI_HIDE_MAIBA_ENTRY_POINT_WHEN_DETECTED_OUTCOME_ENABLED`: hepsi false |
| Business Broadcast / Premium Messages | `marketingmessage*`, `marketingmessagemanagement` activity'leri (`BbPro*` bütçe, mesajlaşma limitleri, doğrulama, özel hedef kitleler) | `SMB_MARKETING_MESSAGES_ENABLED`, `SMBA_BUSINESS_BROADCAST_GENAI_MASTER_ABPROP` (22384), `..._GENAI_TEXT`, `..._GENAI_TEXT_TO_IMAGE`, `..._GENAI_PHOTO_TO_IMAGE`, `BUSINESS_BROADCAST_CATALOG_MESSAGE_SEND_ENABLED`, `BUSINESS_BROADCAST_DOCUMENT_MESSAGE_SEND_ENABLED`: false; varsayılan true: `PREMIUM_BROADCAST_SMB_PREVIEW_ENABLED`, `SMBA_PREMIUM_MESSAGES_*` etkileşimi, `BUSINESS_BROADCAST_CAMPAIGN_SYNCD_ENABLED`, `BUSINESS_BROADCAST_ACCOUNT_RECOVERY_ENABLED` |
| Meta Verified | `metaverified.*`, `MetaVerified*Activity`, `subscriptionui.smb.metaone` | `SMB_META_VERIFIED_PHASE_1B_ELIGIBILITY`, `SMB_META_VERIFIED_ADDITIONAL_ENTRY_POINTS_ENABLED`, `SMB_META_VERIFIED_MD_EXTENSION_TIERING_ENABLED`, `WA_META_VERIFIED_LOCKED_PROFILE_*`: false; `META_VERIFIED_QPL_ENABLED` true |
| Reklamlar (CTWA, `adscreation.lwi.*`, RN + Bloks) | §3.1, §6.2 | `CTWA_*`, `SMBA_CTWA_*`, `NAC_VALUE_PROP_*`, `SMBA_CTWA_REACT_NATIVE_BILLING_HUB_SUPPORT_ENABLED`, `..._MSITE_SUPPORT_ENABLED` (false), `SMBA_CTWA_BLOKS_STEPPER_FLOW_ENABLED`, `SMBA_ADS4ADS_M1/M2/M3_*` |
| Coexistence (Business uygulaması + Cloud API/BSP) | `coexistence.*`, `Coex*` operasyonları, `CoexDummyQuery` | `COEX_ONBOARDING_ENABLED` (4705), `COEX_ONE_CLICK_REONBOARDING_CHANGE_NUMBER_ENABLED`, `COEX_ON_DEMAND_MULTI_1P_HISTORY_SYNC_M1`, `COEX_WA_LOGIN_M2_ENABLED`, `COEX_REVOKE_MESSAGE_ENABLED`: false; `COEX_INFRA_PAIRING_MUTEX_KILLSWITCH` true; consumer-tarafı `COEX_REVOKE_MESSAGE_ENABLED_FOR_MAIBA_CONSUMER` (consumer-sadece kod, false) |
| Multi-device agent'lar | `smbmultideviceagents.*` | `SMB_MULTI_DEVICE_AGENTS_ENABLED` (1438), sohbet-atama prop'ları: false |
| Katalog / siparişler / checkout / randevular / sayfalar | `flexiblecheckout`, `order*` | `ORDER_MANAGEMENT_ENABLED`, `DRAFT_ORDERS_ENABLED`, `FLEXIBLE_CHECKOUT_SMB_ENABLED`, `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (26260), `SMB_WA_PAGES_ONBOARDING_ENABLED`, `SMB_MV_CUSTOM_URL_SCALING_ENABLED`: false |
| "Project Waldo" business dizini | `nativediscovery.businessdirectory.smb` | `SMB_PROJECT_WALDO_*`, `SMB_DIRECTORY_*_GRAPHQL_REQUEST_ENABLED`: false |
| Windows/XDR devri | Business-sadece kod | `ENABLE_WINDOWS_XDR_CHAT_HANDOFF` (24783), `ENABLE_WINDOWS_XDR_CALL_TRANSFER` (29120): false |
| Reach-out timelock UI'si, korumalı business hesapları, bizalerts | `reachouttimelock.smb.*`, `protectedbusinessaccounts`, `bizalerts` | `WABIE_*REACHOUT_TIMELOCK*`: false |
| Business-sadece dev-tadında prop'lar | 2.27.2.2'de doğrulanmış reader'lar: `BIZ_ALERTS_ENBALE_UI_DEBUGGING_MODE` (20022 = `0x4e36`, `X/5kd` bizalerts deposu), `COEX_REONBOARD_JEST_TEST_REREG_FAILURE_ENABLE` (22984 = `0x59c8`, `CoexAutomaticReonboardingManager`), `SMBA_IG_LINKING_NATIVE_AUTH_ENABLED` (`0x687f`), `FLEX_CHECKOUT_AI_FORM_GENERATION_ENABLED` (`0x6694`, `flexiblecheckout.view.CreateFormActivity`), `ENABLE_BIZ_ALERTS` (18418 = `0x47f2`, `OrdersDeprecationAlertTrigger`); ayrıca `SMB_AUTH_AGENTS_FEATURE_CONTROL_ENABLED` (27585), `KA_AT_MD_ENABLED` (true), çok sayıda kill-switch | belirtilenler dışında varsayılan false |

Koddan-davranışa doğrulama: 2.27.2.2'de yedi kod örnekle kontrol edildi, `0x4e36`, `0x59c8`, `0x687f`, `0x6694`, `0x47f2` (Business) ve `0x5926`, `0x1128` (her iki build; `0x278f` ve `0x82a` de `SettingsTabActivity` içinde okunur), hepsi legacy adlarıyla eşleşti; tek bir kod yine de yeniden kullanılmış olabilir (`inferred`).

---

## 13. Özet

Baştan beklenen şekli doğrular — katalog, business-profil/doğrulama, etiketler, hızlı-yanıtlar/karşılama/otomatik-yanıt mesajlaşması, temsilci/multi-device auth kümesi Business-sadece kodda, her birinin görüntüleme/gösterim yarısı consumer ile paylaşımlı — ve beklenmeyen iki bulgu ekler:

1. **Gerçek Business-özgü GraphQL yüzeyi `facebook-schema`'da yaşar** (215 Business-sadece operasyon: AI-coach/bilgi-tabanı, MAIBA, lead-gen, auth-agent, coexistence, CTWA reklamları, katalog yazma operasyonları, pazarlama yayını, faturalama), iki uygulama arasında byte-özdeş operasyon-adı kümeleri olan ana `mex`/`wamo` katalogları değil.
2. **Business, tamamen consumer'da bulunmayan, tam bir React Native + Fresco stack'i paketler** (`com.facebook.react.*`, `libreactnative.so`, `libimagepipeline.so`, `libwacomponents.so`), hem paket hem native-kütüphane seviyesinde — en olası reklam-oluşturma ekranlarının arkasında, ama kesin özellik sınırı kapsamlı bir decompile olmadan doğrulanmamıştır.

Proto/wire-schema diff'i bu geçişte yapılamadı (§8) ve unknown olarak kaydedildi, inferred-same değil.

**2.27.2.2 güncellemesi:** aynı şekil geçerlidir. Business-sadece yüzey büyüdü (53 özel paket kökü, 230 `facebook-schema` operasyonu; `maiba` artık bir consumer sınıfı olan paylaşımlı bir kök), `mex`/`wamo` hâlâ özdeş (260/22 operasyon) ve hiçbir paylaşımlı operasyonun `doc_id`'si farklı değil. RN rota tablosunun tamamı faturalama (19 rota, §3.1). İsimden bağımsız bir proto karşılaştırması 969 Business sınıfından 944'ünü consumer'dakilerle yapısal olarak özdeş bulur (§8.1, inferred yakın-alt-küme). Business native kütüphaneleri yeniden diff'lenmedi (§4). §4 dışında 2.27.2.2 üzerinde yeniden doğrulandı.

**Sürümler-boyunca güncelleme (2.26.37.6'dan 2.27.2.2'ye):** beş build çifti boyunca `mex`/`wamo`/`_client-persist` asla ayrışmaz, Business-sadece `facebook-schema` yüzeyi monoton büyür (188, 197, 215, 223, 230 operasyon) ve büyüme AI/agent, Broadcast Pro ve CTWA operasyonlarındadır (§5.4), Business-sadece paket kökleri 44, 43, 48, 53 olarak büyürken consumer-sadece kökler 9-14 arasında dolaşır ve `orbitsso`, `invitelink`, `car`, `bizalerts`, `maiba` özel kümelere girip çıkar (§2.4), `Message` konteyneri her iki varyantta 110 (2.26.37.6) ve 119 (2.26.49.x, 2.27.2.2) alanla özdeştir ve `w:biz_utils` tek Business-sadece namespace olarak kalır (§10), manifest 2.26.49.5'ten itibaren bir Business-sadece exported service (`SmbLinkingService`) kazandı (§6.2). Developer/debug yüzeyleri her iki build'de çoğunlukla ölü veya release-stub'lıdır (her ikisinde `debuggable="false"`; Business RN `DevSettingsActivity` referanssız, Insights MOCK release'de fırlatır, `DebugToolsActivity` referanslı ama gönderilmez, §11); Business-sadece sunucu-gated özellikler (Maiba, Broadcast Pro, Meta Verified, CTWA, coexistence) kod varsayılanı kapalı ve bilinmeyen canlı durumla gelir (§12). Her şey statiktir (`found`/`inferred`); hiçbir şey `tested` değildir.
