<!-- src-sha1: cb0828677072a707f8afccf9a6ce80d85956eb57 -->
# WhatsApp Uygulama İçi Tarayıcı Betikleri — Tam RE Raporu
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** WhatsApp Android'in gömülü uygulama içi tarayıcısına (WebView) enjekte ettiği `iabjs_*` JavaScript varlıkları: derleme başına envanter, betik başına davranış, birleşik JS köprüsü ve nonce'u, yerel (native) enjektör/tüketici sınıfları, giriş formu ve ödeme alanı tespiti, telemetri, URL/origin işleme, güvenlik özellikleri ve açık sorular

---

## 1. Genel bakış

Bir kullanıcı sohbette bir bağlantıya dokunduğunda WhatsApp, bağlantıyı işletim sistemi tarayıcısı yerine gömülü bir WebView'da açabilir. Normal bir sayfayı barındıran WebView'ın ana uygulamaya giden bir kanalı yoktur; bu yüzden WhatsApp birinci taraf JavaScript'i ham kaynak olarak (`res/raw/iabjs_*`, dosya uzantısı yok) gönderir ve sayfaya enjekte eder. Betikler üç şey ekler: sayfadan yerele mesaj köprüsü, otomatik doldurma / kimlik bilgisi yöneticisi kancaları (giriş formları, ödeme alanları, OTP, dil) ve sayfa yükleme telemetrisi. Aynı aile iOS için de vardır (`window.webkit.messageHandlers`); burada yalnızca Android tarafı analiz edilmiştir.

| Öğe | Değer | Tier |
|------|-------|------|
| Varlıklar | Tüketici 2.27.2.2'de 16, Business 2.27.2.2'de 11 `iabjs_*` ham kaynağı | `found` |
| Business ve tüketici | 11 Business dosyasının tümü tüketici kopyalarıyla bayt bayt aynı (`cmp`); yalnızca tüketicide bulunan 5 otomatik doldurma dosyası | `found` |
| Betik stili | Minify edilmiş, tanımlayıcılar yeniden adlandırılmamış (okunabilir İngilizce adlar); `//# sourceURL=iabjs://<name>` enjeksiyon sırasında yerel kod tarafından eklenir, ham kaynakta yoktur | `found` |
| Taşıma | Tek birleşik köprü nesnesi `iabjs_unified_bridge` (JSON `{method, payload, nonce}`) ve performans günlükleyicisi için bir eski `addJavascriptInterface` nesnesi | `found` |
| Sayfa tarafı giriş noktası | `window.__call_iabjs_unified_bridge(method, nonce, payload)` ve `window.__call_iabjs_unified_bridge_tagged(...)` | `found` |
| Çağrıların kimlik doğrulaması | Yerel tarafta karşılaştırılan sayfa başına nonce; uyuşmazlık `invalid_nonce` olarak kaydedilir ve düşürülür | `found` |
| Barındıran activity'ler | `com.whatsapp.iab.IABWebCoreActivity`, `com.whatsapp.iab.watchandbrowse.WatchAndBrowseActivity`, `com.whatsapp.webview.ui.WaInAppBrowsingActivity` (`exported="false"`), `com.whatsapp.waffle.accountlinking.wfal.FxWaInAppBrowserActivity` (`exported="false"`) | `found` |
| Çalışma zamanı testi | Yok. Hiçbir WebView yüklenmedi ve trafik yakalanmadı; tamamı ham varlıkların ve smali'nin statik okunmasıdır | yok |

Belirleyici noktalar:

- Sayfadan yerele kanal yapısal üst veri ve olay sinyalleri taşır (bulunan alan türleri, odak/gönderme olayları, zamanlamalar). İki istisna veri taşır: `iabjs_autofill_payment_detection`, form gönderildiğinde sınıflandırılmış kart alanlarının değerlerini gönderir (bölüm 6.3) ve `iabjs_autofill_form_detection` alan kimliklerini ve `autocomplete` etiketlerini gönderir (bölüm 6.2).
- Yerelden sayfaya trafik, enjekte edilen koddan (`evaluateJavascript`) ve betiklerin tanımladığı global'lere yapılan çağrılardan (`window.__autofillFillFields`, `window._AutofillCallbackHandler`) oluşur; fonksiyon ifadesi betikleri (`otp_autofill`, `global_privacy_control`) argümanlarını yerel koddan alır.
- smali'deki 35 `sourceURL=iabjs://` adından 19'unun APK'da ham gövdesi yoktur (bölüm 8); davranışları bilinmemektedir ve adlardan çıkarılmamalıdır.

İlgili raporlar: kısa iabjs özeti ve ayrı WhatsApp Flows WebView'ının `SecureWebView` ana makine politikası `WA_SERVER_DRIVEN_UI.md` içindedir (bölüm 5.3 ve Flows köprüsü bölümleri); bu rapor tam incelemedir ve 2.27.2.2 için oradaki iabjs tablosunun yerini alır. Cihaz üzerindeki WebView tercihleri `WA_LOCAL_STORAGE.md` içinde listelenmiştir. Bloks eylemi `bk.fx.action.OpenURLInIAB` (`WA_SERVER_DRIVEN_UI.md` bölüm 3) aynı uygulama içi tarayıcıya sunucu güdümlü bir yoldur.

---

## 2. Envanter ve sürüm geçmişi

Boyutlar ham kaynağın bayt cinsinden değeridir. Kanıt sürümleri: 2.26.34.4 (özgün research archive çalışması), 2.26.49.6 (yeniden doğrulama), 2.27.2.2 (tüketici + Business apktool ağaçları, dosyalar burada okundu).

| Betik (`iabjs_` öneki) | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 tüketici | 2.27.2.2 Business | Tier |
|--------------------------|-----------|-----------|-------------------|-------------------|------|
| `iabjs_bridge_init` (dosya `iabjs_iabjs_bridge_init`) | 433 | değişti | 1349 | mevcut | `found` |
| `iabjs_register_proxy` | 201 | mevcut | 208 | mevcut | `found` |
| `iabjs_request_idle_callback` | 219 | mevcut | 377 | mevcut | `found` |
| `detect_login_forms` | 14862 | değişti | 17267 | mevcut | `found` |
| `navigation_performance_logger_android` | 18893 | değişti | 21828 | mevcut | `found` |
| `navigation_timing_logger_new` | 2089 | değişti | 2646 | mevcut | `found` |
| `contentful_paint_logger` | 2529 | değişti | 3437 | mevcut | `found` |
| `web_vital_reporter` | 561 | değişti | 1427 | mevcut | `found` |
| `theme_color` | 569 | değişti | 1652 | mevcut | `found` |
| `autofill_form_detection` | 1087 | değişti | 1107 | yok | `found` |
| `autofill_form_fill` | 453 | değişti | 473 | yok | `found` |
| `autofill_execute_callback` | yok | yeni | 89 | yok | `found` |
| `autofill_language_detect` | yok | yeni | 778 | yok | `found` |
| `autofill_payment_detection` | yok | yeni | 2328 | yok | `found` |
| `otp_autofill` | yok | yeni | 282 | mevcut | `found` |
| `global_privacy_control` | yok | yok | 236 | mevcut | `found` |

- 2.26.34.4: 11 betik, tüketici 2.26.34.4 ile Business 2.26.33.74 arasında bayt bayt aynı (`found`, `diff`).
- 2.26.49.6: 15 tüketici / 10 Business; ortak 10 betik aynıydı; tüketiciye 4 yeni betik (`found`, research archive yeniden doğrulaması, burada yeniden okunmadı).
- 2.27.2.2: 16 tüketici / 11 Business. Tek ekleme `global_privacy_control`; Business bunu ve `otp_autofill`'i taşır, dolayısıyla yalnızca tüketicide bulunan küme beş otomatik doldurma betiğidir (`found`, `ls` + `cmp`).
- 34.4'ten 2.27.2.2'ye sütun başına boyut değişiklikleri, eski her betiğin en az bir kez yeniden yazıldığı anlamına gelir; research archive'deki özgün 34.4 kopyaları (`research/2.26.34.4/`) bu nedenle güncel kod değildir.

---

## 3. Birleşik köprü

### 3.1 Sayfa tarafı (`iabjs_bridge_init`, 2.27.2.2, `found`)

| Öğe | Davranış |
|---------|-----------|
| `window.__iabjs_unified_bridge_nonce` | Ham kaynakta `"%s"` değişmezi atanır; yerel kod enjeksiyondan önce sayfa başına nonce'u yerine koyar |
| `window.__iabjs.documentId` | Yoksa oluşturulan ad alanı nesnesi; `documentId`, varsa `crypto.randomUUID()`, yoksa `Math.random()` tabanlı v4 biçimli bir yedektir |
| `window.__call_iabjs_unified_bridge(method, nonce, payload)` | `window.iabjs_unified_bridge` varsa: `postMessage(JSON.stringify({method, payload, nonce}))`, true döndürür. Yoksa `window.webkit.messageHandlers[method].postMessage(payload)` yoluna düşer (iOS yolu, nonce yok) |
| `window.__call_iabjs_unified_bridge_tagged(...)` | Aynısı, ancak önce dizi olmayan nesne yüklerine `documentId` ekler |

Etiketli çağrıyı kullanan betikler (2.27.2.2, `found`): `contentful_paint_logger`, `navigation_timing_logger_new` (`DCL`), `iabjs_register_proxy`. Etiketsiz: `request_idle_callback`, `autofill_language_detect`, `autofill_payment_detection`, `autofill_form_detection`, `detect_login_forms`.

### 3.2 Kanal kataloğu (sayfadan yerele)

| Yöntem / işleyici adı | Mekanizma | Betik | Yük | Tier |
|-----------------------|-----------|--------|---------|------|
| `iabjs_register_proxy` | birleşik köprü (etiketli) | `iabjs_register_proxy` | `{}` (+ `documentId`); `__call_iabjs_unified_bridge` ve nonce'un mevcut olmasına bağlı | `found` |
| `iabjs_idle_callback` | birleşik köprü | `iabjs_request_idle_callback` | `{}`; iframe'lerde atlanır; `requestIdleCallback` (zaman aşımı 2000 ms) veya `setTimeout(0)` | `found` |
| `IABAPMJSHandler` | birleşik köprü | `detect_login_forms` (Android) | `{type: login_form_detected \| login_form_field_detected \| login_form_field_focused \| login_submit_button_clicked, fieldType?}` | `found` |
| `ucmLoginFormsLogger` | iOS `messageHandlers` | `detect_login_forms` (iOS) | aynı olaylar | `found` (betik), Android tüketicisi yok |
| `requestAutoFill` | birleşik köprü | `autofill_form_detection`, `autofill_payment_detection` | `{selectedAutoCompleteTag, fieldId, eventType}` | `found` |
| `notifyAutofillFocusoutEventV2` | birleşik köprü | `autofill_form_detection` | `{fieldId}` | `found` |
| `formSubmitted` | birleşik köprü | `autofill_form_detection` (`{}`), `autofill_payment_detection` (`{fields:[{autocomplete,value}]}`) | bkz. bölüm 6.2, 6.3 | `found` |
| `languageDetermined` | birleşik köprü veya aynı adlı iOS işleyicisi | `autofill_language_detect` | `{languageCode}` | `found` |
| `DCL` | birleşik köprü (etiketli) | `navigation_timing_logger_new` | `{type:"FBNavDomContentLoaded", value, documentId}` | `found` |
| `ContentfulPaintLogger` | birleşik köprü (etiketli), `window.webkit` koşuluna bağlı | `contentful_paint_logger` | `{fcp}` / `{lcp}` / `{inp}` | `found` |
| `navigationPerformanceLoggerJavascriptInterface` | `addJavascriptInterface` nesnesi, `.postMessage(encodedObject)` | `navigation_performance_logger_android` | JSON telemetri (bölüm 7) | `found` |
| yok (yalnızca konsol) | `console.log` öneki `FBNav...` | `web_vital_reporter`, `navigation_timing_logger_new`'in geri kalanı | yok | `found` |

### 3.3 Yerelden sayfaya

| Betik | Biçim | Yerel kod nasıl yönlendirir | Tier |
|--------|------|----------------------|------|
| `theme_color` | Bir değere değerlendirilir | `evaluateJavascript(source, callback)` `#RRGGBB` değerini geri okur (varsayılan `#FFFFFF`; rgba alfa aralığı doğrulanır) | `found` (2.26.34.4 enjektörü `C43851K1q`; betik 2.27.2.2'de yeniden okundu) |
| `autofill_form_fill` | `window.__autofillFillFields(fields)` fonksiyonunu bir kez tanımlar | Yerel kod bunu `[{k,v}]` ile çağırır; her `v`, ilk `[autocomplete*="<k>"]` öğesine yazılır, ardından sentetik `input` ve `change` olayları gönderilir | `found` |
| `otp_autofill` | Fonksiyon ifadesi `(function(otp){...})` | Yerel kod bunu bir OTP dizesine uygular; `input[autocomplete="one-time-code"]` öğesine odaklanır, değeri atar, `input` ve `change` gönderir | `found` |
| `autofill_execute_callback` | İşleyici tanımlıysa `window._AutofillCallbackHandler(!0,"%s","%s","%s")` | Üç şablon yuvası yerel kod tarafından yerine konur; yuvaların anlamı izlenmedi | `found` (betik), yuvalar `unknown` |
| `global_privacy_control` | Fonksiyon ifadesi `(function(enabled){...})` | Zaten `true` veya zaten `enabled`'a eşit değilse, yazılamaz ve yapılandırılamaz bir `navigator.globalPrivacyControl = enabled` tanımlar; hatalar yutulur | `found` |

`autofill_form_fill` ve `otp_autofill` kendi başlarına bir origin denetimi yapmaz: sayfanın kendi DOM'unun içerdiği her şey geçerli bir hedeftir (`found`, betik metni).

---

## 4. Yerel taraf (2.27.2.2 sınıf kimlikleri)

Kimlikler her derlemede değişir; yalnızca dizeler ve davranış sürümler arasında geçerlidir. Aşağıdaki 2.27.2.2 kimlikleri `smali_classes14/X`, `smali_classes15/X`, `smali_classes16/X` ve `com/whatsapp/iab/` içinde bulunmuştur.

| Rol | Sınıf (2.27.2.2) | Kanıt | Tier |
|------|------------------|----------|------|
| Köprü dinleyicisini kaydeder | `X/TKL` | destek kütüphanesi sınırı üzerinden `addWebMessageListener("iabjs_unified_bridge", origins, listener, ...)` ve `removeWebMessageListener` | `found` |
| Eski arayüzü kaldırır | `X/UEc` | `removeJavascriptInterface("iabjs_unified_bridge")` | `found` |
| Eski kayıt, bridge-init ve register-proxy enjeksiyonu, nonce oluşturma | `X/Txm` | `addJavascriptInterface`, `sourceURL=iabjs://iabjs_bridge_init` ve `iabjs_register_proxy`; nonce `W09.A00()` (StrictMode disk okuma izni içinde `UUID.randomUUID()`) `.toString()` ile oluşturulur; hata yolu `nonceScriptString_is_null` | `found` |
| Köprü mesaj dağıtıcısı | `X/TRM` | JSON ayrıştırır, `nonce` değerini `optString` ile okur, saklanan `A07` alanıyla null-güvenli eşitlik denetimi yapar; `A07` null değilken eşleşmede `method` (`getString`) ve `payload` (`getJSONObject`); aksi halde `invalid_nonce` notu düşer | `found` |
| Boşta geri çağrı tüketicisi | `X/TI0` | değişmez `iabjs_idle_callback` | `found` |
| Performans arayüz nesnesi | `X/TIq` (`X/UGB` case `0x14` tarafından oluşturulur, `X/Sy7` alanı `A06` üzerinden `X/Rxm`'e iletilir) | `@JavascriptInterface` yöntemleri `enableLoafReporting()` ve `enableSubresourceLogging()` sabit 0 döndürür | `found` |
| Performans arayüzü kaydı | `X/Rxm` | `addJavascriptInterface(obj, "navigationPerformanceLoggerJavascriptInterface")` | `found` |
| `IABAPMJSHandler` kaydı | `com/whatsapp/iab/IABWebCoreActivity` | işleyici dizesi mevcut | `found` |
| `global_privacy_control` enjektörü | `X/UGF` | ham kaynağı okur, `(` + arg + `)` olarak sarar, `sourceURL=iabjs://global_privacy_control` ekler, origin kümesi `{"*"}` (`Collections.singleton`) ile `X/TKL.A01` üzerinden kaydeder | `found` |
| `otp_autofill` kaynak referansı | `X/LmI` | ham kimlik referanslanır | `found` |
| `autofill_execute_callback` referansı; `requestAutoFill` / `formSubmitted` dizeleri | `X/TRh`; `X/TRh`, `X/Tkf`, `X/UIe` | dizeler mevcut; işleme okunmadı | `found` (dizeler), işleme `unknown` |

Önceki derlemeler (sınıf kimlikleri, 2.26.34.4, `found`): enjektör `C43125Jkh` (ham kaynağı okur, `sourceURL` ekler, `addJavascriptInterface`), `L34` (`addWebMessageListener`/`removeJavascriptInterface`), `L8J` (`iabjs_register_proxy` üzerinde dize karşılaştırması), `C46260L4s` (boşta geri çağrı), `C43851K1q` (tema rengi). 2.26.49.6'da köprü kodu `smali_classes11/X/Lbb`, `MFB`, `Ma9` içine taşındı (`found`, research archive). 2.26.41.6 tüketici derlemesinde dağıtıcı karşılıkları `HJY.A05`, `RunnableC40709HoJ`, `C39590HNn` idi (`found`, `WA_SERVER_DRIVEN_UI.md`; orada ayrıca destek kütüphanesi izin verdiğinde yalıtılmış `iab_js` JS dünyasına kayıt olduğu anlatılır; bu dünya adı 2.27.2.2'de yeniden okunmadı, bu yüzden yalnızca 2.26.41.6 için `found` olarak taşınır).

`smali*` içinde hiçbir yerde yerel isabeti olmayan dizeler (2.27.2.2): `ucmLoginFormsLogger` (iOS işleyicisi, beklenen), `ContentfulPaintLogger` (betik de iOS koşuluna bağlı). `found` (`rg`, yokluk yalnızca değişmezin olmadığı anlamına gelir).

### 4.1 Enjeksiyon akışı (2.27.2.2)

| Adım | Ne olur | Tier |
|------|--------------|------|
| 1 | Yerel kod nonce'u (rastgele UUID dizesi) oluşturur ve `iabjs_bridge_init`'in `"%s"` yerine koyar (yerine koyma noktası izlenmedi) | oluşturma `found`, yerine koyma `unknown` |
| 2 | `bridge_init`, `sourceURL=iabjs://iabjs_bridge_init` ile enjekte edilir; `__call_iabjs_unified_bridge[_tagged]`, `__iabjs.documentId` tanımlanır | `found` |
| 3 | Köprü nesnesi `iabjs_unified_bridge`, `addWebMessageListener` (tercih edilen) veya `addJavascriptInterface` (yedek) ile kaydedilir | `found` |
| 4 | `iabjs_register_proxy`, `iabjs_register_proxy` olayını tetikler (etiketli, `{}`); `X/TRM` yöntem adını karşılaştırır | `found` |
| 5 | Özellik betikleri kendi `sourceURL`'leriyle enjekte edilir; sayfa JS'i ve yerel kod olayları bölüm 3'teki gibi değiş tokuş eder | `found` |

---

## 5. Güvenlik özellikleri

| Özellik | Gözlem | Tier |
|----------|-------------|------|
| Sayfadan yerele kimlik doğrulama | Her birleşik köprü zarfında nonce, `X/TRM` içinde karşılaştırılır; geçersiz nonce düşürülür ve `invalid_nonce` olarak not edilir | `found` |
| Nonce kaynağı | Sayfa enjeksiyonu başına rastgele UUID (`X/W09` içinde `UUID.randomUUID()`) | `found` (oluşturma), tahmin edilemez sır olarak gücü `inferred` |
| Nonce'un açığa çıkması | Nonce bir JS global'idir (`window.__iabjs_unified_bridge_nonce`), aynı JS dünyasında çalışan her betik tarafından okunabilir; 2.27.2.2'de köprü dünyasının sayfanın kendi betiklerinden yalıtılıp yalıtılmadığı yeniden okunmadı | `inferred` / `unknown` |
| iOS yolu | `messageHandlers[method].postMessage(payload)`: kablo üzerinde nonce yok | `found` (betik) |
| `addWebMessageListener` üzerinde origin filtresi | Yerel kod, çağıranın verdiği bir origin kümesini geçirir; `global_privacy_control` için `{"*"}`; köprünün kendisi için küme izlenmedi | `found` (GPC), `unknown` (köprü) |
| Eski yedek | `addJavascriptInterface` nesnesi WebView'ın her çerçevesine açılır; origin başına filtre yoktur (platform davranışı) | `inferred` |
| Yöntem dağıtımı | Yönteme göre anahtarlanan düz dize karşılaştırması / dinleyici araması; imzalı veya türlü bir tablo değil | `found` (2.26.34.4 `L8J`, 2.27.2.2 `X/TRM`) |
| Barındıran activity dışa aktarımı | `WaInAppBrowsingActivity` ve `FxWaInAppBrowserActivity` `exported="false"` ayarlar; `IABWebCoreActivity` ve `WatchAndBrowseActivity` ne `exported` ne de intent filtresi bildirir (manifest `targetSdkVersion` 36 dönemindendir, dolayısıyla varsayılan olarak dışa aktarılmaz) | `found` (manifest), varsayılan davranış `inferred` |
| Çerçeveler arası kapsam | `iabjs_request_idle_callback`, `window.self !== window.top` olduğunda erken döner; `detect_login_forms` enjekte edildiği belgede çalışır | `found` |
| `iabjs_*` işaretleyicileri | Betikler kendilerini `//# sourceURL=iabjs://...` ile işaretler; performans günlükleyicisi uzun animasyon karesi sorumluluğunu `IABJS_TSS_PATTERN` (`^iabjs://` veya `^https?://connect.facebook.(net\|com)/[locale/]promo.v2.js(\?\|$)`) ile `iab` olarak sınıflandırır | `found` |
| Gizlilik sinyali | `global_privacy_control`, tarayıcıdaki sayfalar için `navigator.globalPrivacyControl` ayarlar; yerel kodun hangi değeri geçirdiği (`X/UGF` içinde `"true"` değişmezi var) ve hangi ayara bağlı olduğu izlenmedi | `found` (mekanizma), `unknown` (seçim) |
| WebView sertleştirmesi | `SecureWebView` URL politikası (yalnızca https, başlatma URL'sinin ana makinesi veya alt alan adı, dosya ve içerik erişimi kapalı) iab ailesine değil, WhatsApp Flows WebView'ına aittir; iab activity'lerinin kendi WebView ayarları burada okunmadı | bkz. `WA_SERVER_DRIVEN_UI.md`; iab ayarları `unknown` |

---

## 6. Otomatik doldurma ve kimlik bilgisi betikleri

### 6.1 Giriş formu tespiti (`iabjs_detect_login_forms`, 17267 B)

| Yön | Davranış (2.27.2.2 dizeleri yeniden denetlendi; sezgiler 2.26.34.4'te okunduğu gibi) | Tier |
|--------|---------------------------------------------------------------------------|------|
| Platform anahtarı | `ON_IOS`, `ucmLoginFormsLogger` messageHandler'ını seçer; `ON_ANDROID = !ON_IOS`, birleşik köprü `IABAPMJSHandler`'ı seçer | `found` |
| Tarama döngüsü | `document.body` üzerinde `MutationObserver`, kısıtlama 1000 ms (`THROTTLE_MS`), ilerleme olmadan 30 taramadan sonra vazgeçer (`MAX_SCANS_WITHOUT_PROGRESS`) | `found` |
| E-posta / kullanıcı adı alanları | `input[type=email]`, `name`, `id`, `autocomplete`, `aria-label`, `placeholder` değerleri `email`, `user`, `login` içeren (alt dize seçicileri) metin / türsüz girdiler, `autocomplete="username"`, `input[type=tel][autocomplete=username]` | `found` |
| Parolaya denk alanlar | `input[type=password]`, `autocomplete` değeri `current-password`, `new-password`, `one-time-code` | `found` |
| Yanlış pozitif filtresi | `isLikelyNewsletterOrSubscription`: giriş ifadesi olmadan bülten / kupon / promosyon ifadesi alanı reddeder; parolasız ve giriş bağlamsız tek girdili form reddedilir | `found` |
| Gönder düğmesi | `isValidLoginSubmitButton`: seçici listesi (`submit`, `login`, `signin`, `signup`, `register`, `continue`, `next`), atlıkarınca / sepet / kip kapatma belirteçleri veya mağaza metni görünürse hariç tutulur; `type=submit` olmayan düğmeler giriş ifadesi veya tespit edilen alanla aynı form gerektirir | `found` |
| Görünürlük | Sıfır boyutlu alan, kendisi veya bir atası (10 düzey) `display:none` veya `visibility:hidden` ise reddedilir | `found` |
| Shop Pay iframe | `iframe[id*='shop-pay-login-iframe']` (`detectShopPayLoginIframe`, yalnızca Android) doğrudan `login_form_detected` tetikler | `found` |
| Olaylar | `login_form_field_detected {fieldType: "email_or_userid" \| "password"}`, `login_form_detected {}`, `login_form_field_focused {fieldType}`, `login_submit_button_clicked {}` (form `submit` olayında) | `found` |
| Gönderilen veri | Yalnızca alan türleri ve olay sinyalleri; yazılan değerler ve sayfa içeriği yok | `found` |
| Yerel tüketici / UI | Yalnızca `IABWebCoreActivity` içindeki `IABAPMJSHandler` kaydı bulundu; olayların bir kimlik bilgisi yöneticisi UI'sını tetikleyip tetiklemediği izlenmedi | `unknown` |

### 6.2 Genel otomatik doldurma kancaları (`iabjs_autofill_form_detection`, `iabjs_autofill_form_fill`)

| Öğe | Davranış | Tier |
|------|-----------|------|
| Dinleyiciler | Yakalama aşamasında `focusin`, `focusout`, `click`, `submit`; `window.__autofillListenersAttached` ile korunur | `found` |
| Uygun öğeler | `INPUT`, `TEXTAREA`, `SELECT`, türü `hidden`/`submit`/`button` değil | `found` |
| `requestAutoFill` | Yalnızca alan boşken `focusin` / `click` üzerinde gönderilir: `{selectedAutoCompleteTag, fieldId, eventType}` (`fieldId` = id, yoksa name) | `found` |
| `notifyAutofillFocusoutEventV2` | `{fieldId}` | `found` |
| `formSubmitted` | Herhangi bir form gönderiminde `{}` | `found` |
| Doldurma | `autofill_form_fill`: ilk `[autocomplete*="<k>"]` eşleşmesinin `value` değerini ayarlar, `input` ve `change` gönderir | `found` |
| Yerel işleme | `X/TRh`, `X/Tkf`, `X/UIe` içinde `requestAutoFill` / `formSubmitted` dizeleri; davranış izlenmedi; 2.26.34.4'te `requestAutoFill`, `L2M` / `C46100Kyw` içinde görünüyordu | `found` (dizeler), işleme `unknown` |

### 6.3 Ödeme alanları (`iabjs_autofill_payment_detection`, 2328 B, 2.26.49.6'da yeni)

| Öğe | Davranış | Tier |
|------|-----------|------|
| Etiketler | `cc-csc`, `cc-exp-month`, `cc-exp-year`, `cc-exp`, `cc-name`, `cc-number`; açık `autocomplete` belirteciyle (herhangi bir `cc-*` belirteci, `on`/`off` yok sayılır) veya `name` + `id` + `placeholder` + `aria-label` üzerinde regex ile sınıflandırılır | `found` |
| Uygun girdiler | Türü `text`, `tel`, `number` veya boş olan `INPUT`; ya da `SELECT` | `found` |
| Alan düzeyi sinyal | `focusin` ve `click` üzerinde `requestAutoFill {selectedAutoCompleteTag: <cc-tag>, fieldId, eventType}` | `found` |
| Gönderimde | Gönderilen formun sınıflandırılmış her boş olmayan alanı için `formSubmitted {fields: [{autocomplete: <cc-tag>, value: <field value>}]}` | `found` |
| Sonuç | Uygulama içi tarayıcıda bir form gönderildiğinde kart numarası, son kullanma tarihi, CVC ve ad değerleri sayfadan yerel koda gider. Bu davranışı taşıyan ilk sürüm bilinmiyor (2.26.49.6 yeniden diff'lenmedi) | `found` (2.27.2.2), `unknown` (49.6) |
| Yerel kullanım | `fields` içeren `formSubmitted`'ın nereye gittiği (depolama, UI, ağ): izlenmedi | `unknown` |

### 6.4 Küçük betikler

| Betik | Davranış | Tier |
|--------|-----------|------|
| `autofill_language_detect` | Sayfa dili sırasıyla `document.documentElement.lang`, `meta[http-equiv=Content-Language]`, `html[lang]` kaynaklarından; iOS işleyicisi veya birleşik köprü üzerinden `languageDetermined {languageCode}` olarak gönderilir | `found` |
| `otp_autofill` | Yerelden sayfaya OTP doldurma, ilk `input[autocomplete=one-time-code]` öğesine; origin denetimi yok | `found` |

---

## 7. Telemetri betikleri

| Betik | Ne ölçer | Hedef | Tier |
|--------|------------------|------|------|
| `navigation_performance_logger_android` (21828 B) | Gezinme zamanlaması, FCP, LCP (`largestContentfulPaintData`), INP/olay zamanlaması (`event`, `firstEventMessage`), uzun görevler (`longtask`), boyama (`paint`, `paintData`), betik başına sorumluluklu uzun animasyon karesi (LoAF) (`iab` / `publisher` / `third_party`), SHA-256 karmalı alt kaynak zamanlaması (`crypto.subtle.digest`), kaydırma derinliği, tıklama sayısı, page-show / before-unload | `navigationPerformanceLoggerJavascriptInterface.postMessage(encodedObject)` | `found` (dizeler, 2.27.2.2); metrik ayrıntısı 2.26.34.4'te `found` |
| `navigation_timing_logger_new` | `FBNavDomContentLoaded`, `FBNavResponseStart`, `FBNavResponseEnd`, `FBNavLoadEventEnd`, `FBNavAmpDetect`, `FBNavStatusCode` | Yalnızca `FBNavDomContentLoaded` gönderilir (`DCL`, etiketli); geri kalanı `console.log`, sonek `:<documentId>` | `found` |
| `contentful_paint_logger` | FCP, LCP, INP | Üç köprü çağrısının tümü `window.webkit` gerektirir; Android yolu yalnızca `FBNavFirstContentfulPaint` / `FBNavLargestContentfulPaint` için `console.log` yapar | `found` |
| `web_vital_reporter` | INP | `console.log("FBNav" + "INP:" + value + ":" + documentId)`, köprü yok | `found` |

2.27.2.2'de koşullandırma (`found`): performans betiği önce `iface.enableLoafReporting()` ve `iface.enableSubresourceLogging()` çağrılarının doğru (truthy) olmasını gerektirir. `navigationPerformanceLoggerJavascriptInterface` adı altında kaydedilen nesne (`X/TIq`) ikisi için de sabit false döndürür; yani LoAF ve alt kaynak karma günlüğü bu kayıt yolunda statik olarak kapalıdır. Arayüzün diğer uygulamaları ve bu koşulun 2.26.49.6'da var olup olmadığı bilinmiyor. Diğer herhangi bir metrik bloğunun (gezinme zamanlaması, kaydırma, tıklama sayıları) koşullandırılıp koşullandırılmadığı okunmadı.

`detect_login_forms` ve otomatik doldurma betikleri DOM durumunu okur; telemetri betikleri `performance` / `PerformanceObserver` girdilerini okur. Betiklerin kendilerine ait bir `fetch`, `XMLHttpRequest`, `sendBeacon` veya WebSocket çağrısı içermediği 2.27.2.2'de grep ile aranmadı (`unknown`, açık madde 14).

---

## 8. Gövdesi olmayan betikler

2.27.2.2'de smali 35 ayrı `sourceURL=iabjs://<name>` dizesi verir; 16'sı ham dosyalara karşılık gelir (`bridge_init`, `register_proxy`, `request_idle_callback`, `iabjs_iabjs_*` dosyalarına karşılık gelir), 19'u gelmez (`found`, `smali*` üzerinde `rg -o`). Gövdesiz 19 ad sayısı 2.26.49.6 için de bildirilmişti (research archive, yeniden türetilmedi).

| Gövdesiz ad grubu | Görünen adlar | Tier |
|----------------------|---------------|------|
| Over-the-air tarzı betikler | `readability`, `reader mode`, `info hub`, `bookmark`, `AI-agent context`, `form_selector_extraction_ota` (`_ota` kümesi) | adlar `found`; gövdeler ve dağıtım `unknown` |
| Kaydediciler / günlükleme | `session_replay_recorder`, `qr_code_logging` | adlar `found`; gövdeler `unknown` |
| Promosyon | `promo_v2` (ayrıca `IABJS_TSS_PATTERN` ile eşleşir) | ad `found`; gövde `unknown` |

Bu betiklerin davranışı adlardan çıkarılmamalıdır. İndirilip indirilmedikleri, başka yerde (`res/raw` dışı varlıklar, dex dizeleri, bir sunucu) paketlenip paketlenmedikleri veya ölü kod olup olmadıkları çözülmedi. `_ota` soneki yalnızca bir adlandırma ipucudur (`inferred`).

---

## 9. Sürümler arası farklar (özet)

| Konu | 2.26.34.4 | 2.26.49.6 | 2.27.2.2 |
|-------|-----------|-----------|----------|
| Betik sayısı (tüketici / Business) | 11 / 11 | 15 / 10 | 16 / 11 |
| Köprü | nonce, `__call_iabjs_unified_bridge` | + `documentId`, `_tagged` | aynı, `bridge_init` 1349 B |
| Yalnızca tüketici betikleri | yok | 5 otomatik doldurma betiği | aynı 5 |
| Ödeme değeri yükleme | yok | betik yeni (değer davranışı diff'lenmedi) | değerler `formSubmitted` ile gönderilir |
| Perf günlükleyici koşullandırması | notlarda yok | bilinmiyor | `enableLoafReporting` / `enableSubresourceLogging` koşulları, sabit false |
| Yerel sınıf kimlikleri | `C43125Jkh`, `L34`, `L8J`, ... | `smali_classes11` (`X/Lbb`, `MFB`, `Ma9`, `LXe`, `MIF`) | `X/TKL`, `X/Txm`, `X/TRM`, `X/TI0`, `X/TIq`, `X/Rxm`, `X/UGF` |
| Global privacy control | yok | yok | `global_privacy_control` |

Üç sütunun tümü kendi sürümlerinde `found`'dır (34.4 ve 49.6 için research archive kanıtı; 2.27.2.2 için dosyalar okundu).

---

## 10. Notlar / sınırlar

- Yalnızca statik. Hiçbir uygulama içi tarayıcı sayfası yüklenmedi, hiçbir köprü çağrısı gözlenmedi, hiçbir şey `tested` değildir. Burada `found`, ham kaynaklarda, manifestte veya smali'de okunmuş demektir; davranışın çalıştırıldığı anlamına gelmez.
- Gizlenmiş sınıf kimlikleri (`X/TKL`, `X/Txm`, `X/TRM`, ...) 2.27.2.2 kimlikleridir ve her derlemede değişir; 2.26.34.4 ve 2.26.49.6 kimlikleri sürümleriyle etiketli kalır.
- 2.26.34.4'teki research archive kanıtı (`research/2.26.34.4/` altında 11 saklı betik kopyası) ve 2.26.49.6'daki kanıt (yeniden doğrulama, yerel ağaç yok), 2.27.2.2'de yeniden denetlendiği belirtilmeyen tüm sezgiler (giriş formu sezgileri, performans metrik listesi) için yeniden okunmadan yeniden kullanıldı.
- 2.27.2.2'de dosyalar burada okunarak yeniden denetlenenler: ham kaynak envanteri ve boyutları (tüketici ve Business), Business-tüketici dosya kümesi farkı, `bridge_init`, `register_proxy`, `request_idle_callback`, `autofill_*`, `otp_autofill`, `global_privacy_control`, manifest activity bildirimleri, smali'de `iabjs_unified_bridge` isabet listesi, `detect_login_forms` ve performans günlükleyicisindeki anahtar dize varlığı. `X/TKL`, `X/Txm`, `X/TRM`, `X/TIq`, `X/UGF`, `X/W09` smali ayrıntıları research archive'in 2.27.2.2 yeniden denetiminden gelir (bu turda yeniden okunmadı).
- Bu rapor iOS istemcisini, WhatsApp Flows WebView'ını veya Bloks `WebView` bileşenlerini kapsamaz (bunlar `WA_SERVER_DRIVEN_UI.md` içindedir).

Açık maddeler (`unknown`):

| # | Madde |
|---|------|
| 1 | Nonce'un `%s` şablonuna nerede yerine konduğu ve nonce ömrü (sayfa başına, gezinme başına, oturum başına) |
| 2 | `iabjs_unified_bridge` için `addWebMessageListener`'a geçirilen izinli origin kümesi (yalnızca `global_privacy_control` için `{"*"}` biliniyor) |
| 3 | Köprü dinleyicisinin 2.27.2.2'de yalıtılmış bir JS dünyasında çalışıp çalışmadığı (yalıtılmış `iab_js` dünyası 2.26.41.6'da bulundu) ve dolayısıyla sayfa betiklerinin nonce'u okuyup okuyamadığı |
| 4 | `requestAutoFill`, `formSubmitted` (`X/TRh`, `X/Tkf`, `X/UIe`) ve `IABAPMJSHandler` giriş formu olaylarının yerel işlenmesi; bir kimlik bilgisi yöneticisi veya otomatik doldurma UI'sının ortaya çıkıp çıkmadığı |
| 5 | `autofill_payment_detection` kart alanı değerlerinin `formSubmitted` sonrasında nereye gittiği |
| 6 | `iabjs_autofill_payment_detection`'ın 2.26.49.6'da alan değerlerini gönderip göndermediği |
| 7 | `X/UGF` içinde `global_privacy_control` için `"true"` değerini neyin seçtiği ve hangi kullanıcı ayarının bunu yönlendirdiği |
| 8 | `X/TIq`'nun performans arayüzünün tek uygulaması olup olmadığı ve LoAF / alt kaynak koşulunun 2.26.49.6'da var olup olmadığı |
| 9 | Gövdesiz 19 `sourceURL=iabjs://` adının gövdeleri ve dağıtımı (bölüm 8) |
| 10 | `autofill_execute_callback`'in üç şablon yuvasının anlamı |
| 11 | iab activity'lerinin WebView ayarları (JavaScript, dosya erişimi, URL izin listesi, `shouldOverrideUrlLoading`, safe-browsing); burada okunmadı, dolayısıyla uygulama içi tarayıcı için belgelenmiş bir URL izin listesi yok |
| 12 | `X/R3A` ve `X/HZA` da `invalid_nonce` içerir; `X/TRM` ile ilişkileri |
| 13 | `messageHandlers` adlarının iOS yerel bağlantısı |
| 14 | Betiklerin kendilerine ait herhangi bir ağ ilkeli içerip içermediği (2.27.2.2 için grep ile aranmadı) |

Bu raporda bilinmeyen veya doğrulanmamış sayısı: 14.
