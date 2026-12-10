<!-- src-sha1: 5b13c3f7b36a9c8020c6b30e797517ca2cfae4d1 -->
# WhatsApp Client Integrity — Full RE Report
**Sürüm:** 2.26.41.6 | **Tarih:** 2026-10-17
**Kapsam:** Android client integrity ve attestation — Keystore key attestation ("blacknoise"), Play Integrity (Java standart API ve native klasik API), WASafe native token kütüphanesi, `integrity_payload` / `keystore_attestation` stanza'ları, kayıt (registration) `gpia` parametresi, uygulama imzası self-check, kurulum kaynağı (install-source) bayrağı, root / emulator / modlanmış client telemetrisi (`wam_daily`), nelerin engellendiği vs. sadece raporlandığı, bilinmeyenler

---

## 1. Bu build'de "client integrity" nedir

Tek bir engel (gate) yok. Client, birbirinden bağımsız birkaç kanıt ve sinyal üretir; bunların hepsi cihaz üzerinde oluşturulur ve sunucuya gönderilir. Değiştirilmiş, root'lanmış veya yeniden imzalanmış bir client'ın çalışmasını reddeden hiçbir client-side kod bulunamadı. Tüm ifadeler decompile edilmiş APK'nın (`versionCode 264100600`) statik analizine dayanır. Seviyeler: **found** = kodda okundu, **inferred** = çıkarım yapıldı, **unknown** = statik olarak çözülemiyor.

Obfuscate edilmiş adlar build'e özeldir ve 2.26.41.6'da stabil string'lerden yeniden çözüldü.

| Mekanizma | Ürettiği | Şu şekilde gönderilir | Sunucu kullanımı |
|-----------|----------|---------|-----------|
| Keystore key attestation, internal log tag `blacknoise` (`C25730yT`) | attestation challenge'lı bir `AndroidKeyStore` EC anahtarının DER sertifika zinciri | `<ib><keystore_attestation>` stanza'sı; kayıt anındaki native'e devir; passkey ve companion-pairing yolları | unknown (gözlemlenemiyor) |
| Play Integrity, Java standart API (`C45007Jkc`) | Standart Integrity token (`gpia`) | HTTP kayıt parametresi `gpia`; companion pairing ("md-pairing") token'ı | unknown |
| Play Integrity, native klasik API (`libwhatsapp.so`, `WAJIntegrityGpiaStatusRequest`) | JNI üzerinden klasik Integrity token'ı | `<ib><integrity_payload>` (Java sink found; native üreticiye bağlantı inferred) | unknown |
| WASafe (`libwasafe.so`, `libwasafedeps.so`) | çağıranın sağladığı verinin ECIES benzeri şifreli blob'u, base64 | unknown sink | unknown |
| Uygulama imzası self-check (`AbstractC38241gg`, `C27965CCj`) | 0/1 değeri | WAM common attribute **6251** | unknown |
| Kurulum kaynağı bayrağı (`CHH`) | boolean `com.android.vending` installer | WAM attribute'leri `install_source_official`, **10255** | unknown |
| Cihaz durumu bayrakları (`Cdt` → `C0Fp`) | `is_rooted`, `is_genymotion`, `is_monkeyrunner_running`, `is_using_custom_rom`, `is_whatsapp_plus_user` | WAM event `wam_daily` | unknown |
| Destek diagnostikleri (`C00L.A0F`) | "rted" tag | contact-us / debug report string'leri | yalnızca destek |

Integrity attestation değil, bunlarla karıştırılmamalı (bkz. 11): `com.whatsapp.integrityai` (cihaz üzerinde dolandırıcılık tespiti), `bizintegritysignals`, WFAC ban UI (`com.whatsapp.waffle.wfac`), hesap bağlama (`com.whatsapp.waffle`).

| Varlık | 2.26.41.6 adı | Rol |
|--------|----------------|------|
| Keystore attestation | `C25730yT` | key pair, cert chain, imzalama (`A00`/`A01` alias, `A02` üretim, `A03` chain, `A07` imzalama) |
| Attestation mod enum'u | `C02U` | `C02U.A00` = dynamic, `C02U.A01` = static |
| Stanza gönderici runnable | `RunnableC48591z1` case 3, `C41141ly` üzerinden | `keystore_attestation` gönderir |
| Connected handler | connection handler'daki `A01` (`smali/X/0Yq`) | `sendKeystoreAttestation`'ı zamanlar |
| Kayıt anındaki iş | `C25810yb`, `KZ2` case 39, `K49.A0s` | static attestation'ı native'e, tag `regtime_ka` |
| Companion pre-warm | `H1K` (attestation), `H1J` (Play Integrity) | pairing için chain/token cache'leme |
| Play Integrity wrapper | `C45007Jkc` | standart API prepare + request |
| Kayıt HTTP | `K49` | `gpia`'yı request parametrelerine ekler |
| JNI bridge | `com.whatsapp.wamsys.JniBridge` | `sendAttestationResult`, `jnidispatch*` callback'leri, `wsafeplatform_context` |
| İmza gate'i | `AbstractC38241gg` | versiyon penceresi + imzalama sertifikasının SHA-1'i |
| İmza doğrulayıcı | `C27965CCj` | paket adı + imzalama sertifikasının SHA-256'sı, gömülü değerlere karşı |
| Kurulum kaynağı future'ı | `CHH` | `install_source_official` |
| WAM daily event | `C0Fp` (`getEventNameForFalco()` = `wam_daily`) | cihaz bayrakları |
| WAM bayrak doldurucusu | `Cdt` (smali) | `C0Fp` boolean'larını doldurur |
| Root / emulator yardımcıları | `C00L` | `A0F` root, `A0C` emulator, `A0B` custom ROM, `A0D` test-automation |

---

## 2. Keystore key attestation ("blacknoise")

### 2.1 Anahtar üretimi (`C25730yT.A02`)

Tamamı ab-prop **1934** (`A06()`, varsayılan `true`) ile kapılanmış.

| Öğe | Değer | Seviye |
|------|-------|------|
| Keystore | `AndroidKeyStore` | found |
| Key amacı | `4` (`PURPOSE_SIGN`), digest'ler `SHA-256`, `SHA-512`, kullanıcı doğrulaması gerekli değil | found |
| Algoritma | ab-prop **2076**, varsayılan `"EC"`; `"RSA"` `PKCS1` padding ekler | found |
| İmza algoritması | ab-prop **2075**, varsayılan `"SHA256withECDSA"` | found |
| Alias tabanı | ab-prop **2074**, varsayılan `the_well_of_wishes_awaits_in_the_crypt_of_decay`; prop null olduğunda sabit fallback `my_personal_mini_pony` | found |
| Alias | dynamic: `<base>[_<suffix>]`; static: `<base>_static[_<suffix>]`; suffix = prefs `ka_key_store_dynamic_alias_suffix` / `ka_key_store_static_alias_suffix`'te saklanan rastgele UUID, bir yenileme mevcut bir suffix bulduğunda döndürülür | found |
| Sertifika geçerliliği | şimdi + ab-prop **2079** saniye (varsayılan 86400) | found |
| Attestation challenge | yalnızca SDK >= 24'te ayarlanır | found |
| Device-properties attestation | SDK >= 31'de `setDevicePropertiesAttestationIncluded(true)`; `ProviderException`'da bu olmadan yeniden denenir (log `blacknoise/disbabling device ids att`) | found |

Attestation challenge düzeni (found):

```
challenge = BE64(unix_seconds) ‖ 0x1F ‖ nonce
nonce     = caller-supplied bytes, else SecureRandom(ab-prop 2078 bytes, default 32)
```

### 2.2 Yenileme ve throttle

| Pref / prop | Anlamı | Varsayılan | Seviye |
|-------------|---------|---------|------|
| `ka_refresh_ts` + ab-prop **2079** | dynamic key bundan daha eskiyse yeniden üretilir | 86400 s | found |
| `ka_static_refresh_ts` + ab-prop **4878** | static key yenileme | 600 s | found |
| `ka_retried_ts` + ab-prop **2427** | dynamic: yeniden üretim çok erken denendi -> log `regeneration attempted too soon, waiting` | 600 s | found |
| `A04()` | her iki alias'ı siler ve tüm `ka_*` prefs'lerini sıfırlar | – | found |

### 2.3 Sertifika zinciri (`C25730yT.A03`)

`keyStore.getCertificateChain(alias)`, her sertifikanın `getEncoded()`'i (DER), ters sırada (root önce, leaf son) tek bir byte dizisinde birleştirilir. Boş zincir `empty list of certificates found` logunu üretir. Hatalar error reporter'a `attestation-creation`, `attestation-nocertchain`, `attestation-nosign` olarak raporlanır (found). Zamanlama `att-gen` / `att-sign` olarak loglanır (found).

### 2.4 İmzalama (`C25730yT.A07`)

`Signature.getInstance(prop 2075)`, static key ile çağıranın verdiği payload üzerinde. Eksik key entry -> `attestation-nosign` "cannot sign payload, att pair missing". `A07`'nin çağıranları decompile edilmiş kodda bulunamadı (decompile boşlukları olası); bir imzanın nereye gönderileceği unknown.

### 2.5 Zincirin dört tüketicisi

| # | Tetikleyici | Mod | Nonce | Sink | Seviye |
|---|---------|------|-------|------|------|
| 1 | Sunucu bağlandı (connection handler'da `handleConnected`, job adı `sendKeystoreAttestation`) | dynamic (`C02U.A00`) | client static (Noise) public key (`C25710yR.A0H()`) | `<ib><keystore_attestation>chain</keystore_attestation></ib>`, `C10140Tq.A0X(node, 6)` üzerinden | found |
| 2 | Kayıt (`K49.A0s`, job `regtime_ka`, runnable `KZ2` case 39) | static (`C02U.A01`) | client static public key | `JniBridge.jvidispatchIOO(1, ctx, chain)` native'e, retry/backoff ile (ab-prop'lar **2863** 1000 ms, **2864** 5 deneme); `K49.A0s` istendiğinde ab-prop **4696**'ya kadar (1880 ms) bekler | found (native kullanımı unknown) |
| 3 | Companion kayıt başlangıcı (`C0YS` `startcompanionreg` -> `H1K.A00`) | dynamic | client static public key | `H1K`'de cache'lenir (alan `A02`), `KeyAttestationLifetimeManager` benzeri bir yardımcı tarafından yenilenir; ab-prop'larla kapılanmış **6430** (varsayılan `true`), **7217** (bucket), interval **6431** (600000 ms), retry **6433**/**6434** | found (cache); cache'lenen byte'ların tüketicisi çözülemedi: unknown |
| 4 | Passkey server API (`I16` case 18, `PasskeyServerApiImpl`) | dynamic | sunucunun verdiği byte'lar | passkey çağırana döndürülür | found (çağıranın ne yaptığı unknown) |

#1 için stanza gate'i: `A06()` ve ab-prop **1935** (varsayılan `true`), ve en fazla ab-prop **2067** saniyede bir (varsayılan 86400), pref `ka_stanza_sent_ts`'de saklanır. Null bir chain `blacknoise: got null attestation chain in custom stanza` logunu üretir ve hiçbir şey göndermez (found).

Stanza şekli (found):

```
<ib>
  <keystore_attestation>[binary: DER certs, root first]</keystore_attestation>
</ib>
```

`keystore_attestation` aynı zamanda bir dictionary token'ıdır (ikinci dictionary, `AbstractC40911lb.A01[0]`), bu yüzden hatta bir token olarak kodlanır (found).

Bağlama: #1 ile #3 arasındaki nonce client'ın kendi Noise static public key'i olduğu için, sertifika zincirinin challenge extension'ı identity key'i taşır, hardware key'i hesabın static key'ine bağlar (nonce seçiminden inferred; sunucu kontrolü unknown).

---

## 3. Play Integrity

### 3.1 Java standart API (`C45007Jkc`)

| Öğe | Değer | Seviye |
|------|-------|------|
| API | `IntegrityManagerFactory.createStandard` -> `StandardIntegrityManager` | found |
| Cloud project numarası | `293955441834` (`PrepareIntegrityTokenRequest.setCloudProjectNumber`) | found |
| Prepare (`A00(callback, tag)`) | tag'li; bir token provider zaten varsa atlanır; ağ olmadan reddeder; 60 s'de en fazla 5 prepare (pref `pref_gpia_prepare_call_count_in_last_interval`) | found |
| Request (`A01(callback, nonce, tag)`) | `StandardIntegrityTokenRequest.setRequestHash(nonce)`; provider yoksa 1003 ile başarısız olur | found |
| İç hata kodları (`JCX`) | 1001 ağ yok, 1002 çok fazla prepare çağrısı, 1003 hazır değil, 1004 timeout (`C47238Kk7`), 1005 static key yok (`Kmc`) | found |
| Error reporter event'leri (`GKY`) | `ka_at_md_generate_attestation`, `gpia_at_md_prepare`, `gpia_at_md_generate_attestation` | found |

Prepare çağrı noktaları (found): `RegisterPhone` (tag `register_phone`), `VerifyPhoneNumber` (tag `verify_phone`), companion pairing (tag `md-pairing`, `H1J`), ve `C41354Hz3`'te bir retry yolu.

### 3.2 Kayıt HTTP parametresi `gpia`

`K49.A0V` kayıt HTTP request map'ine bir alan ekler:

```java
if (!flag(3753)) return;               // default false
nonce = Base64(static_public_key, NO_PADDING|NO_WRAP);   // C47343Kmc case 48
token = request(nonce, tag="reg");     // timeout ab-prop 4263, default 1800
map.put("gpia", token);
```

| Öğe | Değer | Seviye |
|------|-------|------|
| Gate | ab-prop **3753**, varsayılan `false` | found |
| Nonce | client static public key'in base64'ü (flags 3) (`C25710yR.A0H()`); null key -> hata 1005 | found |
| Eklendiği yer | `checkIfExists` (iki kod yolu), `verifySecurityCode` | found |
| Diğer request'ler (kod isteği, final register) | `A0V` decompile edilmiş kodda orada çağrılmıyor | found (decompile'da yokluk) |
| Zamanlama metriği | `gpia-param-prepare` | found |

Varsayılan `false`, parametrenin yalnızca sunucu prop 3753'ü etkinleştirdiğinde gönderildiği anlamına gelir. Kayıt sunucusunun bunu gerektirip gerektirmediği: unknown.

### 3.3 Companion pairing token'ı

`H1J` (`A07(...)` ile kapılanmış, prop **7006** varsayılan `false`, interval **7007** = 21600000 ms) hazırlar ("md-pairing") ve `I16` case 3, nonce = base64(static public key, flags 3) ile bir token ister, timeout prop **7010** (1000 ms). Hatalar `gpia_at_md_prepare` / `gpia_at_md_generate_attestation` olarak loglanır. Token'ın tüketicisi çözülemedi (unknown).

### 3.4 Native klasik API ve `integrity_payload`

`libwhatsapp.so`'daki string'ler (found): `WAJIntegrityGpiaStatusRequest`, `WAJIntegrityGpiaStatusRequestAttributes`, `_WAJIntegrityTriggerGPIAWithRequestAttributes`, `_WAJIntegritySendResponseOrRetry`, `_WCAAPIGenerateGPIAParamOnMain`, ve `IntegrityManagerFactory.create(Context)`, `IntegrityTokenRequest.Builder` (`setNonce`, `setCloudProjectNumber`), `IntegrityManager.requestIntegrityToken` için JNI imzaları. Yani native kod, Play Integrity'yi (klasik request) JNI üzerinden kendisi yürütüyor.

Java sink (found):

```java
// JniBridge.jnidispatch... case 3  (callback "sendAttestationResult")
node = <ib><integrity_payload>{string}</integrity_payload></ib>   // C10140Tq.A0X(node, 194)
metric type "safety-net-attestation", result "success"/"failed"
```

Metrik tipi string'i `safety-net-attestation` eski (legacy) bir etikettir; hiçbir SafetyNet API'si kullanılmıyor (bkz. 10). "Native `WAJIntegrityGpiaStatusRequest`, `integrity_payload` string'ini üretir" ifadesi isimlerden **inferred**; stripped native kod içindeki çağrı zinciri izlenmedi. Native'de bir status request'ini neyin tetikledği (client zamanlaması vs sunucu isteği) unknown.

Native, `jnidispatchIII(feature, kind)` üzerinden ab-prop'ları okur; eşlenen ID'ler (found): kind 0: 12->13178, 13->13456, 15->22925, 16->24048; kind 1: 13->13455. `jnidispatchO(1)` ab-prop string **10266**'yı döndürür (varsayılan boş). Bu prop'ların amacı unknown.

### 3.5 Diğer Play Integrity kullanıcıları

| Sınıf | Kullanım | Seviye |
|-------|-----|------|
| `JK4`, `KM0` ailesi | kendi `StandardIntegrityManager`'ı ile reCAPTCHA Enterprise SDK (`recaptcha.net`); sonuç mevcutsa HTTP parametresi `recaptcha`'ya (`K49.A0Z`) gider | found |
| `KLL`, `KLN`, `C42885In8`… | gömülü (bundled) Play Core integrity implementasyonu (kütüphane kodu) | found |

---

## 4. WASafe native kütüphanesi

### 4.1 Java tarafı

| Hook | Davranış | Seviye |
|------|-----------|------|
| `jnidispatchI(4)` | `libwasafe.so`'yu (`"wasafe"`) yükler, `UnsatisfiedLinkError`'da `WCAAPIEnsureSafeLibraryLoaded libwasafe.so load failed` logunu üretir | found |
| `jnidispatchI(5)` | `wsafeplatform_context` SharedPreferences'tan `runtime_override` prefini döndürür, yoksa sabit `1090327562` | found |
| WAM attribute **15611** | aynı sabit, common attribute'lerde `1090327562` string'i olarak yazılır | found |

`1090327562`'nin anlamı unknown (aday: WASafe runtime / detection-type değeri, doğrulanmadı).

### 4.2 `libwasafe.so` (14480 byte, arm64, stripped)

Export'lar: `WASafeSignalsCreate`, `WASafeSignalsConfigure`, `WASafeSignalsPrepare`, `WASafeSignalsGetBase64EncodedData`, `WASafeSignalsRelease`, `WASafeStatus`. Import'lar: libc (`stat`, `rand`, `srand`, `gettimeofday`, `malloc`…) ve `libwasafedeps.so`'dan `WASafeDepsCrypto*`.

| Fonksiyon | Decompile edilmiş davranış | Seviye |
|----------|---------------------|------|
| `WASafeSignalsConfigure(x)` | `x`'i (detection type) global bir değişkende saklar, ikinci bir global'i temizler | found |
| `WASafeSignalsPrepare()` | bir global'e status sabiti `0x1092`'yi yazar; başka iş yapmaz | found |
| `WASafeSignalsGetBase64EncodedData()` | context'in data/length'ini encrypt+base64'ten (`sub_6a00`) geçirir ve `{ptr, len}` döndürür | found |

`libwasafe.so`'nun bu build'i hiçbir sinyal toplaması içermiyor: root, debugger, hook, emulator veya dosya yolu string'i yok, ve tek dosya sistemi import'u `stat`. `libwhatsapp.so` ayrıca `safesignals/prepare` ve `safesignals/generate` log tag'leriyle bir `WASafeSignalsStub` string'i ve `WAIntegrityPrepareSafeSignals(WASafeDetectionType)` içeriyor (found). Şifrelenen verinin nereden geldiği unknown.

### 4.3 `libwasafedeps.so`

Export'lar `WASafeDepsCryptoInputCreate`, `...SetServerPublicKey`, `...SetData`, `...EncryptBase64`, `...ResultGetData/GetLength/Release`; mbedtls (`ctr_drbg`, `entropy`, `gcm_setkey`, `gcm_crypt_and_tag`) import ediyor. Yapı (import'lardan ve isimlerden found): rastgele ephemeral key, bir sunucu public key'i ile shared secret, AES-GCM, base64. Tam eğri (curve) ve KDF bu build için yeniden decompile edilmedi; bir Curve25519 ECDH + AES-GCM konstrüksiyonu **inferred**. Sunucu public key değeri ve rotasyonu: unknown.

#### 4.3a `WASafeDepsCryptoEncryptBase64`'ün decompile edilmiş konstrüksiyonu (kanıt: 2.26.36.1, `libwasafe.so`/`libwasafedeps.so`'nun Ghidra decompile'i, found)

`WASafeDepsCryptoEncryptBase64`, bu iki kütüphanenin 2.26.36.1 çekiminde (sadece import/isim çıkarımı değil) decompile edildi. Yukarıdaki 4.3'teki "inferred" cümlesi bu konstrüksiyon için geçersizdir; o konstrüksiyon **found**'dur, statik-RE tamamlanmıştır, hiçbir Frida/runtime adımı kullanılmadı:

| Adım | İşlem | Seviye |
|------|-------|------|
| 1 | `mbedtls_ctr_drbg_random(..., 0x20)` → 32 rastgele byte, ardından Curve25519-clamp'lenir (düşük bitler `0xf8` ile AND-mask'lenir, bit 6 OR-set edilir, en üst bit temizlenir) → X25519 ephemeral private scalar | found |
| 2 | `FUN_0010597c(ephemeralPub, scalar, basepoint@DAT_0010100a)` — scalar·G → ephemeral X25519 public key | found |
| 3 | `FUN_0010597c(shared, scalar, serverPubKey)` — çağıranın verdiği sunucu public key'i (`WASafeDepsCryptoInputSetServerPublicKey`) ile X25519 ECDH → shared secret; ardından ephemeral scalar `mbedtls_platform_zeroize`'lanır | found |
| 4 | `mbedtls_gcm_init` / `_setkey` / `_crypt_and_tag` — shared secret'ten türetilen bir key altında sinyal verisini (`WASafeDepsCryptoInputSetData`) AES-GCM ile şifreler; girdi uzunluğu `< 0x2801` (10241 byte) ile sınırlı | found |
| 5 | Çıktı = `ephemeral_pub ‖ AES-GCM ciphertext+tag`, base64 kodlanmış — `WASafeSignalsGetBase64EncodedData`'nın (4.2) token olarak döndürdüğü değer | found |

Fonksiyon adları decompile edildiği gibidir (`FUN_0010597c` vb. o çekimde Ghidra'nın otomatik verdiği adlardır, bir kütüphane sembolüne çözülmemiştir). Bu build'de hâlâ açık olan, yukarıdakilerle çözülmeyen ve found olarak yeniden ifade edilmeyen: X25519 shared secret'ten AES-GCM key'ine KDF, GCM nonce türetimi, ve sunucu public key'inin değeri/rotasyonu (hepsi unknown, 4.3 ile aynı). Bu konstrüksiyonun şifrelediği somut cihaz sinyalleri ve `WASafeDetectionType` enum değerleri de unknown — bu build'in `WASafeSignalsPrepare`'i bir stub'dır (4.2, "bir global'e status sabiti `0x1092`'yi yazar; başka iş yapmaz"), yani decompile edilecek hiçbir sinyal-toplama kodu gözlemlenmedi; daha dolu bir build veya `...SetData` üzerinden çağıranın verdiği veri, gerçek sinyal byte'larını taşıyabilir, bu değil.

---

## 5. Uygulama imzası self-check ve kurulum kaynağı

### 5.1 Gate (`AbstractC38241gg.A00`)

```java
long vc = versionCode;
if (vc < 264100600 || vc > 264100608) return 0;          // outside window
sha1 = Base64(SHA-1(signatures[0]), 11);
return "OKD31QX-GP7GT780Psqq8xDb15k".equals(sha1) ? 1 : 0;
```

Versiyon penceresi bu build'in `versionCode`'unda (264100600) başlar. Sonuç statik bir değişkende cache'lenir.

### 5.2 Doğrulayıcı (`C27965CCj.A00(pkg, certBytes)`)

| Adım | Davranış | Seviye |
|------|-----------|------|
| 1 | Paket adı 5 byte'lık bir key ile XOR-maskelenir ve `com.whatsapp` ile `com.whatsapp.w4b`'ye decode olan iki gömülü byte dizisiyle karşılaştırılır | found |
| 2 | Paket bunlardan hiçbiri değilse: hemen `true` döner | found |
| 3 | Aksi halde cert byte'larının SHA-256'sı XOR-maskelenir ve iki gömülü 32-byte değerle karşılaştırılır; eşleşme -> `false`, uyuşmazlık -> `true` | found |

Bu metodun decompile'i başarısız oldu; adımlar instruction dump'ından okundu.

### 5.3 Tüketici

WAM `initializeCommonAttributes` içinde (runnable `RunnableC29340CoR`):

```java
long r = AbstractC38241gg.A00(ctx);          // 1 only when version window + SHA-1 match
if (r == 1) r = verifier(pkg, cert) ? 0 : 1;
common attribute 6251 = r;                   // 1 = both checks passed, 0 = otherwise
```

Yani **6251 = 1**, "imzalama sertifikası WhatsApp'ın gömülü değerleriyle eşleşiyor" anlamına gelir (found); 0, uyuşmazlık veya pencere dışı build anlamına gelir (found). Değer sadece telemetride raporlanır. Client'ta ona tepki veren hiçbir şey yok (sonucu akışı engellemek veya düşürmek için okuyan bir kod yolu bulunamadı). Sunucu kullanımı: unknown.

### 5.4 Kurulum kaynağı

`getInstallSourceInfo().getInstallingPackageName()` (SDK >= 30, aksi halde `getInstallerPackageName`), `com.android.vending` (`C18970md`, `RunnableC29340CoR`) ile karşılaştırılır: `CHH.A01` future'ında saklanır. WAM attribute **10255** olarak ve logging attribute set'lerinde (`HO4`, `C08650Nr`, `AbstractC35718FdU`) `install_source_official` olarak raporlanır. Ayrıca `C0Fp` alanı `install_source` (`wam_daily`). Aynı karşılaştırmanın ayrı kullanımları Voltron modül yükleyicisini (`AbstractC12860bs`) seçer (found). Sonuç telemetri ve modül-indirme yönlendirmesidir; hiçbir enforcement bulunamadı.

---

## 6. Root, emulator ve modlanmış-client sinyalleri

### 6.1 `wam_daily` cihaz bayrakları

`C0Fp`, `wam_daily` event'idir (`getEventNameForFalco()`); aşağıdaki alanları `Cdt`'de (smali) doldurulur. Raporlanır, enforce edilmez (found).

| Alan | Kaynak | Seviye |
|-------|--------|------|
| `is_rooted` | `C00L.A0F(telephony helper)` | found |
| `is_using_custom_rom` | `C00L.A0B()` (kernel/üretici/display string'leri: cyanogen, debug, Darky, XDAndroid, MIUI…) | found |
| `is_whatsapp_plus_user` | `Class.forName("org.acra.ACRA")` başarılı olur (sınıf bu APK'da mevcut değil; tipik olarak üçüncü taraf client'larda gömülü olur) | found (kontrol); "typically bundled" inferred |
| `is_genymotion` | `Cdt`'de `com.genymotion.superuser` için paket probe'u; tam koşul kısmen izlendi | found (probe), mantık inferred |
| `is_monkeyrunner_running` | kaynak çözülemedi | unknown |
| `google_play_services_available`, `google_play_services_version`, `install_source` | aynı event'te mevcut | found |

### 6.2 `C00L.A0F` root heuristiği

Cache'lenmiş statik. Şunlardan herhangi biri doğru olduğunda true: `Build.TAGS`, `test-keys` içerir; `/system/app/Superuser.apk` mevcut; `/system/bin/su` veya `/system/xbin/su`'da `su` executable'ı (`canExecute`), ekstra log `app/dly` ile; emulator benzeri ürün/model/üretici (`sdk`) veya SIM/telephony yok (`z` bayrağı sadece log suffix'i için kullanılır, found). İlgili yardımcılar: `A0C` emulator (`generic` marka/cihaz, `goldfish`, `ranchu`, `google_sdk`, `Emulator`, `Android SDK built for x86`, `Genymotion`), `A0D` test automation (`fb.running_sapienz` system property).

### 6.3 `A0F`'nin nerede tüketildiği

| Tüketici | Kullanım | Seviye |
|----------|-----|------|
| `C10V` debug-report builder | diagnostik metnine `DC-RTED` (root) ve `DC-BACRM` (custom ROM) ekler | found |
| `C1Z` contact-us diagnostik map'i | key `diagnostic` = `rted ` (ve `org.acra.ACRA` mevcutsa `nw-wap `) | found |
| `C28049CFz` (doğrulama akışı durumu) | telefon numarası ekranında contact-us context'i `register-phone-rtd` | found |
| `Cdt` | `wam_daily.is_rooted` | found |
| `KH2` (crash reporter `lacrima`) | `ExtraDeviceInfoCollector`, root bayrağını (`test-keys`, `Superuser.apk`, `PATH`'te `su`) crash report'lara yazar | found |

Bunların hiçbiri kaydı veya mesajlaşmayı engellemiyor (found: akışı bu boolean'lara göre sonlandıran hiçbir branch yok). Sunucunun `wam_daily` bayraklarını tartıp tartmadığı: unknown.

### 6.4 Bulunamayanlar

| Kontrol | Sonuç |
|-------|--------|
| WhatsApp kodunda (`libwhatsapp.so`, Java) Magisk, Xposed (`de.robv`), Substrate, Frida string'leri | bulunamadı |
| `ro.kernel.qemu`, `FLAG_DEBUGGABLE` self-check | bulunamadı |
| Adlandırılmış mod client'lar için (GB, FM, Plus) banlı-paket listesi | bulunamadı |
| dex / asset CRC self-check | bu geçişte bulunamadı (kapsamlı aranmadı) |
| WhatsApp'ın kendi attestation kodunda hardware-backed key check'i (`KeyInfo.isInsideSecureHardware`) | bulunamadı (sadece kütüphane sınıflarında `BinderC48420LDc`, `C51962N8y`) |
| `FetchIntegritySignals`, `IntegrityChallengeResponse`, `relax_integrity_constraints_for_bb_wa_tenured_accounts` | APK'nın hiçbir yerinde bulunamadı (Java, smali, assets, native) |
| `SafetyNet` API | bulunamadı |

`isDebuggerConnected` yalnızca ANR detector'da (`SigquitBasedANRDetector`) ve crash yardımcılarında görünür.

---

## 7. Feature flag'ler ve ab-prop'lar

| ID | Değer / varsayılan | Kontrol ettiği |
|----|-----------------|----------|
| **1934** | `true` | blacknoise'ın master gate'i (`C25730yT.A06`) |
| **1935** | `true` | bağlandıktan sonra `keystore_attestation` stanza'sını gönder |
| **2067** | 86400 | stanza gönderimleri arasındaki min saniye |
| **2074** | `the_well_of_wishes_awaits_in_the_crypt_of_decay` | key alias tabanı |
| **2075** | `SHA256withECDSA` | imza algoritması |
| **2076** | `EC` | key algoritması |
| **2078** | 32 | rastgele nonce uzunluğu |
| **2079** | 86400 | cert geçerliliği ve dynamic yenileme saniyeleri |
| **2427** | 600 | dynamic yeniden üretimler arasındaki min saniye |
| **4878** | 600 | static yenileme saniyeleri |
| **2863** / **2864** | 1000 / 5 | kayıt anındaki backoff tabanı (ms) / deneme sayısı |
| **4696** | 1880 | kayıt attestation beklemesi (ms) |
| **3753** | `false` | kayıt `gpia` parametresi |
| **4263** | 1800 | `gpia` request timeout'u |
| **6430** | `true` | companion attestation pre-warm (`H1K`) |
| **6431** | 600000 | companion attestation cache yaşı (ms) |
| **6433** / **6434** | 5 / 1000 | companion attestation lifetime-manager deneme / timeout |
| **7217** | 1 | companion attestation bucket modülü |
| **7006** | `false` | companion Play Integrity pre-warm (`H1J`) |
| **7007** | 21600000 | companion token cache yaşı (ms) |
| **7009** / **7010** | 5 / 1000 | companion Play Integrity deneme / timeout |
| **10266** | boş string | `jnidispatchO(1)` üzerinden native'e verilen string |
| **26215** | `false` | `K49`'da alternatif verifySecurityCode yolu (integrity'ye özel değil) |

Varsayılanlar derlenmiş (compiled-in) değerlerdir; sunucu ab-prop'ları override edebilir (found: prop tablosu; sunucu değerleri unknown).

---

## 8. Hata durumları

| Belirti | Sebep | Çözüm / not |
|---------|-------|-----------|
| `keystore_attestation` stanza'sı yok | prop 1934 veya 1935 false; son 2067 s içinde gönderildi; null chain | tasarım gereği |
| `attestation-creation` error report'u | key üretimi başarısız (`ProviderException`, TEE yok) | daha sonra yeniden denenir, 2427 ile throttle'lanır |
| `attestation-nocertchain` | `getCertificateChain` başarısız veya boş | – |
| `attestation-nosign` | `A07`, static key entry olmadan çağrıldı | – |
| `blacknoise/regeneration attempted too soon, waiting` | `ka_retried_ts`, 600 s içinde | bekle |
| `blacknoise: not boostrapped for reg` | kayıt anında `C25810yb.A00` false | o kayıt için attestation atlanır |
| Play Integrity 1001 / 1002 / 1003 / 1004 / 1005 | ağ yok / 60 s'de 5'ten fazla prepare / hazır değil / timeout / static key yok | iç kodlar (`JCX`) |
| Kayıt request'inde `gpia` eksik | prop 3753 false veya request başarısız (null sonuç boş olarak konur) | bkz. 3.2 |
| `libwasafe.so load failed` | `UnsatisfiedLinkError` | sadece loglanır |
| İmza attribute'u 6251 = 0 | yeniden imzalanmış APK, farklı sertifika, veya `264100600..264100608` dışında build | sadece telemetri |

---

## 9. Baileys / protokol client'ları

| Öğe | İfade | Seviye |
|------|-----------|------|
| App-side kontroller | Saf bir protokol client'ı yukarıdaki kodun hiçbirini çalıştırmaz | found (tanım gereği) |
| `keystore_attestation` / `integrity_payload` stanza'ları | Bunları atlayan bir client sadece onları göndermez; sunucunun böyle hesapları reddedip reddetmediği, sınırlayıp sınırlamadığı veya işaretleyip işaretlemediği: unknown | unknown |
| `gpia` kayıt parametresi | Varsayılan olarak opsiyonel (prop 3753 `false`); bölge/hesap bazında sunucu-side enforcement: unknown | unknown |
| Attestation'ı sahteleme | Chain hardware/Google root'larında köklenmiş olmalı ve challenge'ı taşımalı; kopyalanacak bir client secret'ı yok, doğrulama sunucuda yaşıyor | inferred |
| Bilinen risk | Sunucu-side politika bu raporun gözlemleyemediği veriye (davranış, hesap yaşı) bağlı | unknown |

Çözüm: statik olarak türetilebilir bir şey yok. Sahte değerler göndermek, burada bulunan hiçbir kanıt tarafından desteklenmiyor.

---

## 10. Önemli ayrımlar

| Karıştırılmamalı | Gerçek |
|----------------|------|
| `safety-net-attestation` metrik string'i vs SafetyNet | sadece etiket; payload Play Integrity'den gelir; kodda hiçbir SafetyNet API'si yok |
| `keystore_attestation` vs `integrity_payload` | farklı stanza'lar: DER cert chain (byte'lar) vs Play Integrity token string'i; farklı üreticiler (Java/Keystore vs native/Play) |
| Java `gpia` (standart API, request hash) vs native klasik GPIA | farklı API'ler ve sink'ler (HTTP param vs `<ib>`); native varyantın nonce konstrüksiyonu izlenmedi |
| Static vs dynamic attestation | static alias `..._static` (kayıt), dynamic alias (bağlantı sonrası, companion, passkey) |
| Nonce | üç tüketicide client static public key; passkey tüketicisinde sunucu byte'ları |
| `blacknoise` vs WASafe | Keystore attestation (Java) vs native şifreli-blob kütüphanesi |
| WASafe vs "sinyaller" | bu build'in `libwasafe.so`'su hiçbir şey toplamıyor; isim sinyal ima ediyor, kod etmiyor |
| 6251 vs 10255 | imza eşleşmesi vs Play installer |
| `is_whatsapp_plus_user` vs bir mod-client allowlist'i | tek bir reflective sınıf probe'u; hiçbir allowlist yok |
| `integrityai`, `bizintegritysignals` | içerik / işletme güvenliği özellikleri (dolandırıcılık tespiti, işletme sinyalleri UI'ı), client attestation değil |
| WFAC / `waffle` | ban UI'ı ve hesap bağlama, bir attestation bileşeni değil |
| Raporlama vs enforcement | bulunan tüm root, emulator, imza ve installer sonuçları telemetri veya destek metnidir |

---

## 11. Client attestation olmayan ilgili bileşenler

| Bileşen | Gerçekler | Seviye |
|-----------|-------|------|
| `com.whatsapp.integrityai` | `IntegrityAiOrchestrator`, `ScamDetectorImpl`, model indirme (`IntegrityAiModelDownloadCoordinator`, cihaz tier'i), opt-in UI `ScamDetectionSettingsActivity`; sonuç store tag'i `IntegrityAi/ScamDetectionResultStore`; `kaleidoscope` adlı bir native sınıflandırıcı bu build'de yeniden doğrulanmadı | found (yapı); native kısım unknown |
| `com.whatsapp.bizintegritysignals` | UI'da gösterilen işletme integrity sinyalleri için GraphQL fetcher ve manager | found |
| `com.whatsapp.waffle.wfac` | ban karar UI'ı (`WfacBanActivity`, `WfacBanDecisionFragment`, `WfacUnbanDecisionFragment`) | found |
| `com.whatsapp.waffle.accountlinking` ve kardeşleri | hesap bağlama, SSO, crossposting, yaş kontrolü | found |

---

## 12. Uçtan uca akış

```
[Registration screens: RegisterPhone / VerifyPhoneNumber]
    │  C45007Jkc.A00  prepareIntegrityToken (cloud project 293955441834, tag register_phone / verify_phone)
    │  K49.A0s  "regtime_ka": C25730yT.A03(static)  nonce = static pubkey
    │      └── JniBridge.jvidispatchIOO(1, ctx, chain)  ──►  [native wamsys]  (use unknown)
    ▼
[K49 HTTP: exist / verifySecurityCode]
    │  if ab-prop 3753:  gpia = standard-API token, requestHash = b64(static pubkey)
    ▼
[WA registration server]  (validation not observed)

[Connected session]
    │  handleConnected ─► job "sendKeystoreAttestation"
    │  ab-props 1934 && 1935, once per 86400 s
    │  C25730yT.A03(dynamic, nonce = static pubkey) ─ AndroidKeyStore EC key, challenge = ts ‖ 0x1F ‖ nonce
    ▼
<ib><keystore_attestation>DER chain, root first</keystore_attestation></ib>
    ▼
[WA server]  (use unknown)

[Native libwhatsapp]  WAJIntegrityGpiaStatusRequest ─► classic IntegrityManager via JNI   (inferred link)
    │  JniBridge callback sendAttestationResult
    ▼
<ib><integrity_payload>token</integrity_payload></ib>   (node code 194)
    ▼
[WA server]  (use unknown)

[Companion pairing]
    │  C0YS startcompanionreg ─► H1K (chain cache) + H1J (GPIA token, tag md-pairing)
    ▼  consumer of cached bytes/token: unknown

[Telemetry, daily and common attributes]
    │  6251 signature match, 10255 Play installer, 15611 wasafe constant
    │  wam_daily: is_rooted, is_genymotion, is_using_custom_rom, is_whatsapp_plus_user, install_source
    ▼
[WA server]  (use unknown)
```

---

## 13. Bilinmeyenler

| Soru | Neden unknown |
|----------|-------------|
| Herhangi bir token'ın sunucu-side doğrulaması ve enforcement'ı | sunucu tarafı, hiçbir trafik gözlemlenmedi |
| Native `WAJIntegrityGpiaStatusRequest`'i neyin tetiklediği ve nonce'un nasıl oluşturulduğu | stripped native kod izlenmedi (büyük kütüphane için decompiler burada mevcut değil) |
| WASafe girdi verisinin kaynağı ve `1090327562`'nin anlamı | stripped native'lerde hiçbir üretici bulunamadı |
| WASafe X25519 shared-secret → AES-GCM key türetimi (KDF) ve GCM nonce türetimi (4.3a) | yeniden decompile edilmedi; ECDH adımından sonraki fonksiyon gövdeleri izlenmedi |
| WASafe sunucu public key değeri/rotasyonu (4.3a) | `WASafeDepsCryptoInputSetServerPublicKey` üzerinden çağıranın verdiği, hiçbir üretici bulunamadı |
| WASafe'in somut cihaz sinyalleri ve `WASafeDetectionType` enum değerleri (4.3a) | bu build'in `WASafeSignalsPrepare`'i bir stub (4.2); decompile edilecek sinyal-toplama kodu yok |
| Kayıt anındaki attestation byte'larının native kullanımı | sadece JNI girişi (`jvidispatchIOO(1)`) görünür |
| `H1K` cache'lenmiş chain'in ve `H1J` token'ının tüketicileri | decompile edilmiş kodda çağrı noktaları çözülemedi |
| ab-prop 10266'nın ve `jnidispatchIII` feature ID'lerinin anlamı | sadece değerler |
| `is_monkeyrunner_running` kaynağı, tam `is_genymotion` koşulu | izlenmedi |
| `C25730yT.A07`'nin (imzalama) çağıranları | hiçbiri bulunamadı; decompile boşlukları olası |
| Telemetri bayrakları için herhangi bir enforcement olup olmadığı | hiçbir client branch'i bulunamadı; sunucu unknown |
