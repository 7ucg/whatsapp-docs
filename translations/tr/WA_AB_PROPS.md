<!-- src-sha1: ad99ee8b8b8867ef5b5eff9fa1432369bea49056 -->
# WhatsApp AB Props — Full RE Report
**Sürüm:** 2.27.2.2 | **Tarih:** 2026-12-31
**Kapsam:** Android'de AB props / feature flag'ler: sayısal flag id'leri ve tipli varsayılan tablolar, tipli okuyucular ve okuma seçenekleri, MobileConfig katmanı (Stable ID'ler, unit tipleri, `params_map_v4_u*`, `MetaConfigFetchMutation`), props sync IQ (`xmlns="abt"`: hash, refresh, refresh_id, delta, expo key'leri, sampling weight'ler), grup düzeyi props, kayıt öncesi (pre-registration) props, cihaz üstü (offline) deneyler, cihazda depolama, exposure loglama, override ve debug yolları, diğer raporlarda anılan flag id'leriyle ilişki, alana göre flag kataloğu, Baileys karşılaştırması

---

## 1. Nedir (teknik olarak)

AB props, istemcinin sunucu tarafından yönetilen feature flag'leridir. Her flag yalnızca sayısal bir **config code** ile tanımlanır (örn. `20548`); APK içinde hiçbir flag adı yoktur. İstemci her kod için tipli bir varsayılan tablo taşır, sunucudan override'ları bir IQ üzerinden ister, yanıtı SharedPreferences'ta saklar ve tek bir soyut okuyucu sınıf üzerinden okur. Yanında ikinci, Meta kökenli bir katman (MobileConfig) çalışır ve doğruluk kaynağı haline gelebilir. Tüm ifadeler decompile edilmiş APK'nın statik analizinden gelir; ağ üzerinde hiçbir şey yakalanmadı. Tier'lar: **found** = kodda veya veride okundu, **inferred** = çıkarım, **unknown** = çözülmedi. Obfuscate edilmiş adlar build'e özgüdür. 2.26.41.6 id'leri, tabloda bir 2.27.2.2 id'si gösterilen yerlerde string'ler, alan adları ve sabitler üzerinden 2.27.2.2'de yeniden çözüldü; yalnızca 2.26.41.6 etiketiyle gösterilen id'ler yeniden çözülmedi ve eski build tanıtıcıları olarak tutuldu. Bir `C...` id'sine başvuran gövde metni 2.26.41.6 id'sidir; id eşlemesi 1 ve 15.2'dedir.

| Katman | 2.26.41.6 adı | 2.27.2.2 adı (consumer) | Rol |
|--------|----------------|--------------------------|-----|
| Okuyucu taban sınıf | `C00D` (abstract) | `X/07T` (abstract) | tipli erişimciler, cache'ler, exposure, MobileConfig anahtarı |
| Ana store | `C08J` (`extends C00D`, prefs `ab-props`) | `X/07U` (`extends X/07T`; Business `X/07H`) | beş varsayılan map'i tutar, tüm normal flag'leri okur |
| Pre-chatd store | `C0D9` (prefs `ab-prechatd-props`) | `X/0CI` (`extends X/07T`, log `ABPreChatdProps`) | hesap bağlanmadan önce HTTP ile çekilen flag'ler |
| Özel store | `C0ER` (prefs `ab-private-abprop`) | `X/0Dh` (`extends X/07T`) | cihaz üstü deney değerleri |
| Okuma seçenekleri | `C00F` (`AbPropsOptions`) | `X/09y` | exposure modu + ilk erişimde sabitleme |
| Tipli descriptor'lar | `C054909t` ABPropBoolean, `C055109v` ABPropInt, `C1OT` ABPropFloat, `C055009u` ABPropString, `C055209w` ABPropJson | `X/09d` bool, `X/09f` int, `X/1Ek` float, `X/09e` string, `X/09g` JSON | id + çağrı noktası varsayılanı |
| Sync yöneticisi | `C0D2` (`ABPropsManager`) | `X/0CC` | depolama, hash, refresh, yedek, pre-chatd güncelleme |
| İstek / yanıt | `C27646BzW` (istek), `C28894Cgv` (yanıt + hata) | `X/NZx` (istek), `X/OYK` (yanıt + hata; log `AbPropProtocolHelper/onReceiveABProps`) | `<iq xmlns="abt">` |
| Tetikleyici | `RunnableC48591z1` default dalı (log `MessageHandler/maybeGetNewAbProps`), `<... abprops/>` için `C1S0` handler'ı | `X/2Ha` (log `MessageHandler/maybeGetNewAbProps`), `X/18M` (Business `X/17x`, `abprops` child'ının handler'ı) | bir fetch'in ne zaman gönderildiği |
| Grup props | `C41861nA` (`GroupAbPropsManager`), `C502324k` (tetikleyici), `C28900Ch1` (yanıt) | `X/21R` (`GroupAbPropsManager`), `X/3x2` (fetch geçidi, log `GroupAbProps/fetchSkip`), `X/CdJ` (istek/yanıt, `_lastRefreshHash`), `X/CPd` (istemci hataları) | grup başına değerler |
| MobileConfig | `C053409d` (factory), `C054709r` (`InterfaceC054609q`), `C06510El` (Stable-ID tablosu), `C34081Wt` / `C34091Wu` (tipli lambda'lar), `C06460Eg`, `C053809h` (override tablosu), `CQN` + `C29448CqB` (fetcher), `C41251mA` (fetch koordinatörü) | `X/08h` (factory, `mc_overrides.json`), `X/0E0` (Stable-ID tablosu), `X/095` / `X/090` / `X/091` (context, override tablosu, override dosyası okuyucusu), `X/1qN` (fetcher), `X/1qK` (fetch koordinatörü `MobileConfigFetchCoordinatorImpl`), `X/2Ha` (`onAbPropsFetch`) | native destekli motor, MEX fetch; tipli lambda'lar ile `C06460Eg` / `C054709r` yeniden çözülmedi |
| Exposure | `C42831om`, `BxP`, `C27952CBv`, WAM event `C44051qo` (5504) | WAM event sınıfı `X/28u` (5504); `C42831om`, `BxP`, `C27952CBv` yeniden çözülmedi | exposure key'leri |
| Offline AB | `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `ConfigVariable` | `X/Nta` (log `abprops-offline-assigned-after-registration-verified`), `X/Nwc` (offline exposure string'leri), `X/NZZ` (user-info map'i); diğer sınıflar yeniden çözülmedi | yerel deney ataması |
| Gözlemciler | `C0NE` (3 callback), 46 implementer, örn. `CY8` | `X/0Hj` (4 callback), 76 implementer (grep sayısı), örn. `X/EfM` | değişen değerlere tepki verir |

Belirleyici noktalar:

- Flag id uzayı tek bir sayısal uzaydır (en yüksek id **47771** (2.27.2.2'de değişti: 39140 idi), varsayılanı olan 24.599 id (21.424 idi)). `C05Z.A00(n)`, `C1XG.A0I(n)`, IQ tip int'leri ve WAM id'leri farklı sayı uzaylarıdır (bölüm 13).
- Adlar istemciye hiç ulaşmaz. Ne varsayılan tablolarda, ne sync yanıtında (yalnızca `config_code`), ne de bir resource içinde yer alır.
- Üç paralel sync yolu vardır: `abt` IQ (kullanıcı düzeyi), `group=` ile `abt` IQ (grup düzeyi) ve MobileConfig MEX fetch (bölüm 4). 2.27.2.2: MobileConfig tarafında burada adı geçenden daha fazla fetch işlemi vardır (3.3).

---

## 2. Flag modeli

### 2.1 Tipler ve varsayılan tablolar (found, `C08J`; 2.27.2.2: `X/07U`)

`C08J` constructor'ında beş değişmez map kurulur (`buildKeepingLast`, dolayısıyla decompile'daki tekrarlı put'lar zararsızdır). Sayılar map başına benzersiz id'lerdir. 2.26.41.6 sütunları eski id'ler ve sayılardır; 2.27.2.2 sütunları `X/07U` üzerinde bir register-tracking geçişiyle yeniden sayıldı (bool 19.404, `true` 1.614, kod aralığı 15..47771, toplam 24.599, found; int / string / JSON / float sayıları research archive'e aittir, `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`):

| Tip | Map (2.27.2.2) | `C00D` / `X/07T` üzerindeki erişimciler (2.27.2.2) | Id'ler 2.26.41.6 | Id'ler 2.27.2.2 | Örnek |
|-----|----------------|----------------------------------------------------|------------------|---------------|-------|
| bool | `A1A()` / `A1O()` | `A15(id)`, `A18(ABPropBoolean)`, `A0E(...)` / `A1J(id)`, `A1M(09d)`, `A1K(09y, id)` | 16.668 (1.237 varsayılan `true`) | 19.404 (1.614 varsayılan `true`) | `9667` true |
| int | `A1C()` / `A1Q()` | `A0b(id)`, `A0f(ABPropInt)`, `A02(...)` / `A0n(id)`, `A0r(09f)`, `A0o(09y, id)` | 3.530 | 3.898 | `996` 604800 |
| float | `A1B()` / `A1P()` | `A0Z(id)`, `A0a(ABPropFloat)`, `A00(...)` / `A0l(id)`, `A0m(1Ek)` | 177 | 184 | `31535` 0.0 |
| string | `A1E()` / `A1S()` | `A0j(id)`, `A0n(ABPropString)`, `A08(...)` / `A0v(id)`, `A10(09e)`, `A0y(09y, id)` | 867 | 929 | `34350` regex |
| JSON | `A1D()` / `A1R()` | `A0p(id)`, `A0r(ABPropJson)`, `A09(...)` / `A13(id)`, `A15(09g)`, `A14(09y, id)` | 182 | 184 | `21995` `{}` |

Hiçbir id iki map'te birden yer almaz (2.27.2.2: yeniden kontrol edildi, `X/07U`'nun beş map'i ayrıktır). Statik literal okumalar (`A15(n)`, `A0b(n)`, `A0j(n)`, `A0Z(n)`, `A0p(n)`): 2.26.41.6'da `p000X` ve `com` içinde 16.355 çağrı noktası; descriptor okumaları bunlara ek olarak gelir (oluşturma noktaları: 492 ABPropBoolean, 482'si benzersiz, 259 ABPropInt, 30 ABPropFloat, 66 ABPropString, 12 ABPropJson). 2.27.2.2 (found, research archive taraması artı kendi rg'miz): 6.840 kod üzerinde 14.308 sabit-kodlu erişimci çağrı noktası; doğrudan constructor noktaları 907 `09d`, 244 `09f`, 130 `09e`, 21 `09g`, 49 `1Ek`, ayrıca statik factory çağrıları (örneğin tek bir `(IZ)` factory üzerinden 2.100 `09d`, bir `(IZZ)` factory üzerinden 985); research archive 4.691 benzersiz kod üzerinde 5.418 descriptor sayar. İki build farklı geçişlerle sayıldı; toplamlar birebir karşılaştırılabilir bir delta değildir. 13.141 varsayılan kodun bu build'de sabit-kodlu bir başvurusu veya descriptor'ı yoktur (yokluk `unknown`'dır, "kullanılmıyor" değil). Business `X/07H`, consumer ile değer değer aynıdır: aynı 24.599 kod, 0 farklı varsayılan (research archive, found).

Varsayılan çözümleme (found, `C00D.A0D`, `A01`):

| Adım | Kural |
|------|-------|
| 1 | değer bu process için bellekte cache'lenmiş |
| 2 | prefs `ab-props` içinde `String.valueOf(id)` anahtarı altında saklanan sunucu değeri |
| 3 | id'nin tipine ait map'teki varsayılan |
| 4 | bir ABPropX descriptor'ının çağrı noktası varsayılanı (yalnızca map'te giriş yoksa) |
| 5 | yok: `IllegalArgumentException("Unknown BooleanField: <id>")` (int: `Unknown IntField`) |

482 benzersiz ABPropBoolean descriptor'ının tamamı için id map'te mevcuttur ve descriptor'ın production varsayılanı map varsayılanına eşittir. ABPropBoolean'ın `debugDefaultValue` değeri 182 tanesinde production varsayılanından farklıdır, ancak `equals` / `hashCode` / `toString` dışında hiçbir yerde okunmaz (smali: `A02` alanına yalnızca `09t` içinde başvurulur; erişimciler yalnızca id ve production varsayılanını kullanır). Bu build'de çalışma zamanı etkisi yoktur.

2.27.2.2 (found): aynısı geçerlidir. Tüm `smali*` üzerinde `rg`, beş descriptor sınıfının (`X/09d`, `09f`, `09e`, `09g`, `1Ek`) tamamı için kendi sınıfları dışında `A02` alanına 0 okuma bulur; erişimciler (`A1L` / `A1M` / `A1N`) yalnızca production varsayılanını (`A01`) kullanır. Research archive, descriptor debug varsayılanının gönderilen varsayılandan farklı olduğu 1.108 prop sayar (1.033 bool false'tan true'ya, 6 bool true'dan false'a, 58 int, 9 string, 2 JSON; bunların 1.106'sı kod >= 25.000); 2.26.41.6 rakamı (182) yalnızca 482 benzersiz ABPropBoolean descriptor'ı üzerinden alındı, farklı bir taban. Hâlâ çalışma zamanı etkisi yok; bu yolda build-tipi anahtarı yok.

### 2.2 Saklarken değer ayrıştırma (found, `C0D2.A00`; 2.27.2.2: `X/0CC.A01`, `A1O()` / `A1Q()` / `A1P()` / `A1S()` / `A1R()` üzerinden aynı beş tipli dal, aynı `ABPropsManager/invalid format for config; configCode=` reddi)

| Id'nin map'i | Saklanış | Ayrıştırma |
|--------------|----------|------------|
| bool | `putBoolean` | `Integer.parseInt(config_value) != 0` (wire biçimi `"1"` / `"0"`) |
| int | `putInt` | `Integer.parseInt` |
| float | `putFloat` | `Float.parseFloat` |
| string | `putString` | olduğu gibi |
| JSON | `putString` | `new JSONObject(...)` ile doğrulanır; hata `ABPropsManager/invalid format for config; configCode=...` loglar ve prop saklanmaz |
| hiçbir map'te olmayan id | `putString` | string olarak saklanır; böyle bir id'nin tipli okuması varsayılana sahip değildir ve exception fırlatır (2.1 adım 5) |

WA Web tablosunun (bilinmeyen kodlar atılır) aksine, Android bilinmeyen kodları string olarak tutar (found).

### 2.3 Okuma seçenekleri (found, `C00F` = `AbPropsOptions`; 2.27.2.2: `X/09y`, aynı exposure-modu / ilk-erişim çiftleriyle `A03` / `A02` / `A06` / `A05` / `A04` sabitleri, found; üç mod string'i `WITHOUT_EXPOSURE_LOGGING`, `WITH_EXPOSURE_LOGGING`, `WITH_URGENT_EXPOSURE_LOGGING` hâlâ `X/09y.toString` içinde; pre-chatd store `X/0CI` flag **24317** açıkken hâlâ `A04`, aksi halde `A03` döndürür)

| Sabit | exposureOptions | firstAccessValue | Kullanım |
|-------|-----------------|------------------|----------|
| `A03` | WITH_EXPOSURE_LOGGING (1) | false | tüm düz okumalar için varsayılan (`A15`, `A0b`, ...) |
| `A02` | WITH_EXPOSURE_LOGGING | true | `A19(...)`, `A16`, MobileConfig bootstrap okumaları |
| `A06` / `A05` | WITHOUT_EXPOSURE_LOGGING (0) | false / true | `A00()` bunları türetir |
| `A04` | WITH_URGENT_EXPOSURE_LOGGING (2) | false | flag **24317** açıkken pre-chatd store |

`firstAccessValue = true`, process içinde okunan ilk değeri `C00D.A07` (ConcurrentHashMap) içinde sabitler; bu id'nin sonraki okumaları, bir sync'ten sonra bile sabitlenmiş değeri döndürür (found, `C00D.A0D`, `A0i`). Düz okumalar, her sync'ten sonra `A0s()` tarafından temizlenen `A0P` cache'ini kullanır.

### 2.4 Okuma yolu ve doğruluk kaynağı (found, `C00D.A07` smali; anahtarların adları kullanımdan çıkarıldı)

```
read(id)
  ├─ A14() true  (A0E && A0b && !A0S)  and A08 set  and MobileConfig context present
  │      └─► MobileConfig value via C34081Wt/C34091Wu  (Stable ID lookup, C054709r.B6F)
  └─ else
         ├─ legacy value: cache A0P ► prefs "ab-props" ► default map
         └─ if A0E && A0G (shadow): also read MobileConfig and compare (A0C)
```

| Alan | Kaynak | Anlam (inferred) |
|------|--------|------------------|
| `A0F` | pref `23048` (bool), yalnızca `C08J` | MobileConfig bu hesap için başlatıldı |
| `A0E` | `A0F` veya pref `27668` (int) > 0 | MobileConfig aktif (yalnızca `C08J`; `C0D9`, `C0ER` için false) |
| `A0b` | pref `24896` | MobileConfig doğruluk kaynağı |
| `A0S` | pref `25403`, `A0s()` içinde yeniden okunur | legacy yola geri dönüş override'ı |
| `A0G` | pref `22646` | shadow karşılaştırma açık |
| `A0c` | pref `38895` == 1 | MobileConfig değerleri için okuma başına cache `A0d` |
| `A08` | AtomicBoolean, `C054709r.BN4` (MobileConfig init) içinde set edilir | MobileConfig hazır; MobileConfig yolu ancak o zaman izlenir (found); constructor'da false'a sıfırlanır |

Altısı da kendileri birer AB prop'tur ve constructor sırasında doğrudan prefs dosyasından okunur (found). Shadow modu bir karşılaştırma kaydı `N25` oluşturur ve flag **22647**'de (varsayılan 10) 1/N örneklenen bir field-stats event'i (`C56612Vl`, değer `mobile_config_inconsistent_value`) gönderir (found). MobileConfig kaynak olduğunda ve bir id'nin Stable ID'si yoksa, tipli lambda varsayılan map değerini değil, değer kaynağı `INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP` ile `false` / `0` / `""` döndürür (`C34081Wt` içinde found; yalnızca varsayılanı olan 70 id üzerindeki etki inferred).

**2.27.2.2 (found, `X/07T.<init>` ve `A1I()`):** anahtar mantığı biçim olarak değişmedi; alanlar yeniden adlandırıldı ve bazı girdiler taşındı.

| 2.26.41.6 alanı | 2.27.2.2 alanı | 2.27.2.2'deki kaynak |
|-----------------|----------------|----------------------|
| `A0F` | `A0H` | pref `23048` (bool), yalnızca store `X/07U` iken |
| `A0E` | `A0F` | `A0H` veya pref `27668` (int) > 0, yalnızca `X/07U` için (`X/0CI`, `X/0Dh` için false) |
| `A0b` | `A0h` | pref `24896` |
| `A0S` | `A0W` (AtomicBoolean) | pref `25403`, `A16()` içinde yeniden okunur |
| `A0G` | `A0I` | pref `22646` (shadow karşılaştırma, log etiketi `WAMCShadowTestingLogger`) |
| `A0c` | `A0i` | pref `38895` == 1 |

`A1I()` = `A0F && A0h && !A0W` (smali okuması), yukarıdaki `A14()` ile aynı koşul. 2.27.2.2'de constructor'da ayrıca okunan ve 2.26.41.6 metninde olmayanlar: int `42418` / `42419` (alanlar `A01` / `A00`, yalnızca `X/07U`), bool `43759` (`A0J`), `46322` (`A0K`, map'te varsayılan `true`), `42714` (`A0E`), `46642` (`A0G`); anlamı unknown. 2.26.41.6 tablosundaki `A08` (MobileConfig hazır) yeniden çözülmedi; constructor'da artık `A0W` yanında iki AtomicBoolean `A0A` / `A0B` vardır.

---

## 3. MobileConfig katmanı

### 3.1 Stable ID'ler (found, `C06510El.A0J`; 2.27.2.2: `X/0E0.A00`)

Config code ile indekslenen `long[39141]`, 21.380 sıfırdan farklı giriş. `C054709r.B6F(id)` girişi döndürür (0 = yok). 21.354 id hem varsayılan map'lerde hem bu tabloda bulunur; 70 id yalnızca varsayılanda, 26 id yalnızca Stable-ID'de bulunur.

**2.27.2.2 (found, `X/0E0`'nın `aput-wide` doldurmalarından ayrıştırıldı; dizi `0xba9c` ile ayrılmış):** `long[47772]`, 24.609 sıfırdan farklı giriş (Business'ta aynı, research archive). 24.599 id hem varsayılan map'lerde hem bu tabloda bulunur; **0 yalnızca-varsayılan** (70 idi), **10 yalnızca-Stable-ID** (26 idi): 27792 (string/JSON), 27802 (int), 27957, 29077, 29774, 31360, 33000, 33045, 35211, 38041 (bool; 35211 varsayılan girişi olmayan bir GROUP id'sidir, 33000 bool-true bitini taşır). Aşağıdaki alan düzeni 24.609 girişin tamamında yeniden kontrol edildi ve geçerli: değer tipi 1 bool 19.412, 2 int 3.899, 3 string veya JSON 1.114, 4 float 184 (varsayılan map'lerle uyumsuzluk yok); unit tipi 1 SESSIONLESS 671, 2 SESSIONBASED 23.905, 6 GROUP 33; config indeksi `0..23904`, benzersiz (23.905 değer); bit 60-63 değeri `2` olan 1.615 giriş (1.614 true-varsayılanlı id'nin tamamı artı 33000). Dolayısıyla "yalnızca varsayılanı olan 70 id" etkisi (3.1 / 2.4) bu build için artık geçerli değildir.

| Bitler | Alan | Kanıt |
|--------|------|-------|
| 0-15 | slot indeksi | `C053809h.A00`: `j & 65535`; anlamı inferred |
| 32-47 | config indeksi, `0..20780` (2.27.2.2: `0..23904`), id sırasına göre her giriş için bir tane | `C06460Eg.A00`: `(j >>> 32) & 65535`, `C053409d.A08(int)` (adlar: 2.26.41.6; bit düzeni 2.27.2.2 tablosunda yeniden kontrol edildi, okuyucular değil) |
| 48-53 | değer tipi: 1 bool, 2 int, 3 string veya JSON, 4 float | varsayılan map'lerle çapraz tablo, istisnasız (2.27.2.2: yeniden çalıştırıldı, 0 uyumsuzluk) |
| 54-59 | unit tipi: 1 SESSIONLESS (564 id), 2 SESSIONBASED (20.781), 6 GROUP (35) | çapraz tablo; bölüm 3.2. 2.27.2.2: 671 / 23.905 / 33 |
| 60-63 | bool varsayılanı `true` ise ve yalnızca o zaman değer `2` | 1.231 id'nin 1.231'i; 6 true-varsayılanlı id'nin Stable ID'si yok. 2.27.2.2: 1.614 true-varsayılanlı id'nin 1.614'ü, artı yalnızca-Stable-ID 33000 |

### 3.2 Unit tipleri ve `params_map_v4_u*` (found; 2.27.2.2 değerleri tabloda ve aşağıda)

`assets/params_map_v4_u<N>.txt`, `N` = MobileConfig unit tipi (`AbstractC24817AmY.A00`) olmak üzere `N3E` tarafından yüklenir: 0 NULL_VALUE, 1 SESSIONLESS, 2 SESSIONBASED, 3 PAGEID, 4 ADMINID, 6 GROUP, 7 FAMILY_DEVICE_ID, 8 FRLID, 9 AD_ACCOUNT_ID, 10 WEARABLE_DEVICE_OWNER_ID (2.27.2.2: `X/08h` içindeki unit-tipi ad switch'i 12 GUEST_ID ekler; 5 ve 11 unit tipi değildir, `%d is not a MobileConfigUnitType`). Sonek unit tipidir, değer genişliği değildir. Native kütüphane aynı format string'ini taşır: `params_map_v4_u%d.txt` (`libmobileconfig-jni.so`).

| Dosya | Unit | Giriş | Sürüm anahtarı | WA kod aralığı içindeki id'ler |
|-------|------|-------|----------------|-------------------------------|
| `u1` | SESSIONLESS (login öncesi kullanılabilir) | 575 (2.27.2.2: 684) | 565 (672) | 564 (671) |
| `u2` | SESSIONBASED | 20.844 (23.988) | 20785 (23914) | 20.781 (23.905) |
| `u4` | ADMINID | 72 (79) | 2 (2) | 0 (id'ler 112607..121623, 2.27.2.2'de aynı aralık) |
| `u6` | GROUP | 35 (33) | 35 (33) | 35 (33) |
| `u12` (2.27.2.2'de yeni) | GUEST_ID | 11 | 1 | 0 (11 girişin tamamı kod 123447 taşır) |

Parantez içindeki değerler 2.27.2.2'ye aittir, `assets/params_map_v4_u*.txt` dosyalarından ayrıştırıldı (found). Header, u16 alanlardan oluşan 30 bayt ve ardından 32 karakterlik hash'tir; giriş sayısı = (dosya boyutu - header) / 8 ve header alan 5 ile eşleşir; sürüm anahtarı header alan 4'tür.

Giriş (8 bayt, iki little-endian u32, header düzeni dosyadaki gibi: magic `v4`, `0x7fff` kontrolü, sürüm anahtarı, sayı, 32 karakterlik hash):

| Alan | Bulgu |
|------|-------|
| `int2 >> 12` | WA config code: `u1`/`u2`/`u6` için Stable-ID tablosu (564 / 20.781 / 35 eşleşme; 2.27.2.2: 671 / 23.905 / 33 eşleşme, aralık içindeki her kod eşleşti) ve varsayılan map'lerle eşleşir; alt 12 bit birkaç giriş dışında hepsinde 0 (2.27.2.2: `u1`'de 12, `u2`'de 76, `u4`'te 79'un 77'si, `u12`'de 11'in 10'u) |
| `int1` alt 16 bit | değer tipi maskesi: `0x881` bool, `0x1001` int, `0x1801` string/JSON, `0x2001` float (`u2`); bit 15 tam olarak `true` bool varsayılanlarında set (25 + 1.206 = 1.231; 2.27.2.2: `u1`'de 41 + `u2`'de aralık içi 1.574 = 1.615 = 1.614 true varsayılan + yalnızca-Stable-ID 33000). 2.27.2.2: `u1` maskeleri fazladan bit 10 taşır (`0xc81` bool, `0x1401` int, `0x1c01` string/JSON, `0x2401` float, `0x8c81` bool true) |
| `int1 >> 16` | ardışık slot numarası (inferred) |
| `u4` id'leri | WA kod aralığı dışında; amacı unknown |

`int1`'in alt 9 biti yalnızca 1 veya 129'dur; parametre id'si değildir.

35 GROUP id'si (found, 2.26.41.6): 18205, 23245, 23246, 23397, 23398, 24075, 26013, 26269, 26270, 26862, 27009, 27025, 27247, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 33673, 34075, 34277, 34333, 35211, 35227, 35639, 35772, 36156, 36504, 36505, 37523, 37524, 38082, 38083. 2.27.2.2'de değişti (found, `params_map_v4_u6.txt` ve `X/0E0`): 33 id; **23397, 26269 ve 26270 kalktı** (varsayılan yok, Stable ID yok) ve **46220** yeni (int, varsayılan 1); diğer 32 id değişmedi. 35211'in bir GROUP Stable ID'si var ama varsayılan girişi yok (yalnızca-Stable-ID, bool). Flag **18205** `GroupAbPropsManager` tarafından grup başına okunur (bölüm 4.7).

### 3.3 MEX üzerinden MobileConfig fetch (found, `CQN`, `C29448CqB`; 2.27.2.2: `X/1qN`, `X/HB8`, `X/Ok0`)

MEX mutation `MetaConfigFetchMutation`, schema `whatsapp-android-www`, doc_id **28207206725568030** (2.27.2.2: değişmedi, 2.26.49.6 ve 2.27.2.2 persisted-id dosyalarında aynı doc_id, research archive), root field `xwa2_mobile_config_fetch` (2.27.2.2'de değişti: `X/HB8` isteği `MetaConfigFetchMutation` adı ve root field `xwa_wa_meta_config_fetch` ile kurar; `xwa2_mobile_config_fetch` string'i 2.27.2.2 ağacında hiçbir yerde yoktur, alanın yeniden adlandırılıp adlandırılmadığı veya 2.26.41.6 adının başka bir kaynaktan alınıp alınmadığı unknown). `CQN` içinde set edilen input alanları: `api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`; okunan yollarda her zaman null: `batch_size`, `bln_li_hashes`, `bool_opt_policy`, `contact_point`. Log: `WAMobileConfigFetcher/fetchWwwConfigs/request unit_type=...`. 2.27.2.2 (found, `X/1qN`): aynı input adları set edilir (`api_version`, `fetch_type`, `unit_type`, `unit_id`, `device_id`, `query_hash`, `query_string`, `bln_queries`, `mc_debug_id`, `mobile_app_universe_type`) artı bir `queries` alanı; her zaman null olan dört ad artık `X/1qN` / `X/HB8` içinde string olarak geçmez; istek logu artık ayrıca `isAuthenticated`, `queriesLen` ve `blnQueriesLen` yazdırır. Yanıt: native yöneticiye verilen bir config blob'u (`onComplete(true, blob)`), ayrıca `ep_refresh_id` ve `ab_key`. `ab_key`, `mc_expo:sys:ab_key` olarak saklanır (2.27.2.2: string hâlâ `X/0CC` ve `X/Oj4` içinde).

2.27.2.2 eklemeleri (found; her birinin 2.26.41.6'da var olup olmadığı bu raporda kayıtlı değil): `X/1qN` ayrıca şunları içerir: `GuestMetaConfigFetchMutation` (root field `xwa_wa_guest_meta_config_fetch`, doc_id `29849076458110414`, research archive'in 2.26.49.6 -> 2.27.2.2 diff'inde yeni, değişken `input`; kimliği doğrulanmamış yolda kullanılır, `isAuthenticated` log flag'inin düşündürdüğü gibi: inferred), `fetchErlangConfigs` ikinci fetch yolu ve MEX query'si `MobileConfigFetchQuery` (schema `whatsapp-android-mex`, input'lar `unit_type` `SESSIONBASED` / `SESSIONLESS`, `fetch_type` örn. `SYNC_FULL`, `api_version`, `global_value_hash`, `client_config_hash`, `ep_refresh_id`, `mc_debug_id`; log `WAMobileConfigFetcher/fetchErlangConfigs/request`), `MobileConfigConsistencyLoggingQuery` (`sendConsistencyLogging`) ve bir QE-info fetch'i `mobileconfig_qe_info` (`fetchQEInfo`). `MetaConfigNameFetchMutation` da persisted-id dosyalarında listelidir (amacı burada izlenmedi).

`C41251mA` (`MobileConfigFetchCoordinatorImpl`), bu fetch'in bir AB-props fetch'inden sonra ne zaman çalışacağına karar verir: ABPropInt **36185** (varsayılan 0) seçeneği belirler: değer 2 offline resume'u bekler (`waiting for offline resume`), diğer her değer hemen fetch eder; değer 1, saklanan unit başına fetch sürümünü `abprops` sürümüyle karşılaştırır (`C054709r.A01`), bir delta isteği en son handle'ın uygulama sürümünü `2.26.41.6` ile karşılaştırır. `C054709r.CpO`, `updateConfigs` çağırır, callback logu `WAMobileConfigFetcher/updateConfigs() callback: succeeded=`; başarı `last_full_fetch_ms:<unit>:<key>` saklar.

2.27.2.2'de değişti (found, `X/2Ha`, `X/1qK`, `X/OE4`): koordinatör `X/1qK`'dır (log `MobileConfigFetchCoordinatorImpl/runPendingFetch`, `WAMobileConfigFunctions/maybeRunFetch: fetchPlan=`); seçenek, ABPropInt descriptor'ı `X/0Bt.A0G`'dir (id **36185**, varsayılan 0), `X/2Ha` (`MobileConfigFetchCoordinatorImpl/onAbPropsFetch option=... mcEpVersion=... abPropsVersion=... abPropsFetch=...`) ve `X/1qK` içinde okunur. `X/2Ha` içinde **2, 3 ve 5** değerleri `waiting for offline resume` dalına girer (offline-resume geçidi zaten tamamlandıysa ardından `offline resume already completed`), diğer her değer `fetching now` loglar; `X/1qK` içinde 1, 3, 4 ve 5 değerleri test edilir ve 4 / 5 ayrıca MobileConfig factory'si `X/08h` üzerinde dallanır. Değer başına tam anlam çözülmedi. `X/1qK` içindeki uygulama sürümü karşılaştırması artık `2.27.2.2` literalini kullanır. `updateConfigs` callback logu `WAMobileConfigFetcher/...` değil, `WAMobileConfigFunctions/updateConfigs() callback: succeeded=`'dır (`X/OE4`; `emergencyPushConfigs() callback: succeeded=` `X/2Ft` içinde); `last_full_fetch_ms:` hâlâ `X/1qK` içinde yazılır. Init-fazı seçeneği **35778**, `X/0Bt.A0A`'dır ve `X/09A` içinde okunur.

Login'in `<success>` stanza'sı da `props` ve `abprops` yanında `mc_ep_version` (MobileConfig'in emergency-push sürümü) taşır (found, `HandlerThreadC12340b0`; 2.27.2.2: `X/0fh` içinde ayrıştırılır, `X/2Ha` `mcEpVersion` loglar); tüketicisi izlenmedi.

---

## 4. Props sync

### 4.1 İstek (found, `C27646BzW.A00(boolean force, boolean delta, int refreshId)`; 2.27.2.2: `X/NZx.A00(ZZI)V`, biçim ve kurallar yeniden okundu, değişmedi)

```xml
<iq to="s.whatsapp.net" type="get" id="..." xmlns="abt">
  <props protocol="1" hash="<stored config_hash | empty>" [refresh_id="<last_version>"]/>
</iq>
```

| Öznitelik | Kural |
|-----------|-------|
| `protocol` | sabit `1` |
| `hash` | saklanan `ab_props:sys:config_hash`; `force` veya `delta` set ise ya da hiçbir şey saklı değilse boş string |
| `refresh_id` | yalnızca `delta` set ve `refreshId > 0` ise; değer = saklanan `ab_props:sys:last_version` |
| gönderim | `MessageClient.A0W(callback, node, id, 220, 32000L)`: IQ request-type int 220, timeout 32.000 ms |

### 4.2 Yanıt (found, `C28894Cgv.CFS`; 2.27.2.2: `X/OYK`, log `AbPropProtocolHelper/onReceiveABProps`; node ve öznitelik adları, `ab-props-backup`, 86.400 s varsayılan ve 600.000 ms alt sınır yeniden okundu, değişmedi)

```xml
<iq type="result"><props ab_key="..." hash="..." refresh="86400" refresh_id="N" [delta_update="true"]>
  <prop config_code="20548" config_value="1" config_expo_key="..."/>     <!-- one per changed flag -->
  <prop event_code="1094" sampling_weight="N"/>                         <!-- event sampling, no config_code -->
</props><erid>...</erid></iq>
```

| Öğe | İşleme |
|-----|--------|
| `config_code` + `config_value` | 2.2'ye göre tipli saklama, anahtar `String.valueOf(code)` |
| `config_expo_key` | boş değilse ve değer saklandıysa `<code>_expo_key` olarak saklanır (hesabın içinde bulunduğu deneyin / grubun exposure key'i; key biçimi unknown) |
| `ab_key` | `ab_props:sys:config_key` olarak saklanır; MobileConfig kaynak değilken WAM attribute **4473** olarak set edilir (her iki kanal) |
| `hash` | tüm setin içerik hash'i; `ab_props:sys:config_hash` olarak saklanır; hash'siz ve `delta_update`'siz bir yanıt hiçbir değeri değiştirmez |
| `refresh` | saniye, varsayılan 86400; `ab_props:sys:refresh` içinde x 1000 ms olarak saklanır, alt sınır 600.000 ms; delta tarafından güncellenmez |
| `refresh_id` | setin sürümü; `ab_props:sys:last_version` olarak saklanır (delta sonrasında da) |
| `delta_update="true"` | mevcut prefs'e birleştirilir; hash, key, refresh ve `last_refresh_time` olduğu gibi bırakılır |
| hash mevcut | önceki prefs `ab-props-backup`'a kopyalanır (önce temizlenir) |
| tam güncelleme (hash mevcut, delta değil) | store temizlenir (`refresh` ve `last_exposure_keys` korunur), tüm props yazılır |
| `event_code` + `sampling_weight` | `config_code`'suz satırlar; prefs `field-stats-events-sampling` içine yeniden yazılır (key = event code, değer = weight); kod **1094** ayrıca `app_launch_event_sampling_weight` set eder |
| `<erid>` | şifreli rid: flag **3664** açıkken temizlenir, **6084** açık ve değer değişmişse `encrypted_rid` olarak saklanır |

Başarılı bir tam güncellemeden sonra: `last_refresh_time` = şimdi (ms), `fetch_app_version` = `2.26.41.6` (2.27.2.2: `X/OYK` içindeki literal `2.27.2.2`), hata sayaçları sıfırlanır, gözlemciler bilgilendirilir (4.8). 2.27.2.2: `encrypted_rid` geçidi `X/OYK` içinde yeniden okundu: flag **3664** (`0xe50`) açıkken temizler, flag **6084** (`0x17c4`) açık ve değer değişmişse saklar, değişmedi.

### 4.3 Tetikleyiciler (işaretlenmedikçe found)

2.27.2.2 konumlandırıcıları: login `<success>` ayrıştırması `X/0fh` (`props`, `abprops`, `mc_ep_version` okur), sürüm karşılaştırması ve log string'leri `MessageHandler/maybeGetNewAbProps: AB props fetch: versionMismatch:` / `AB Props too old:` `X/2Ha` içinde, push child handler'ı `X/18M` (stanza tag id `0xeb` = 235, Business `X/17x`; log `MessagingSendMethods/forceFetchABPropsAndMobileConfig/fetch`, atlama logu `.../skip: message sending not ready`). Aynı handler'ın `push-config` child'ı (tip `gcm`) bir push-token değişimini zorlar ve bir `log` child'ı (`bug_id`, `is_bug_reporter` ile) istemcide bir tanılama yakalaması tetikler (research archive, found; cihazdan neyin çıktığı unknown).

| Tetikleyici | Koşul |
|-------------|-------|
| login `<success abprops="N">` (ayrıca `props`, `mc_ep_version`) | sürüm `N` > saklanan `last_version`: `force` + `delta` + `refresh_id` ile istek; mod DELTA (log `versionMismatch`) |
| aynı yol | `last_refresh_time + refresh < now` veya `now < last_refresh_time` (saat geri alındı; dal smali'de okundu, decompile else'i atlıyor): saklanan hash ile normal istek; mod FULL (log `AB Props too old`) |
| gelen `<... abprops/>` child'ı (`log` ve `push-config` child'larıyla yönlendirilir; parent `ib` inferred) | `forceFetchABPropsAndMobileConfig`: mesaj gönderimi hazır olduğunda `A00(true, false, 0)` (boş hash, full); ardından MobileConfig `BMu` + `CpO` |
| kayıt | pre-chatd fetch (4.6); offline atama (6) |

### 4.4 Refresh aralığı ve hatalar (found)

| Öğe | Değer |
|-----|-------|
| varsayılan aralık | `ab_props:sys:refresh` varsayılanı 86.400.000 ms |
| sunucu `refresh` | saniye, x 1000, alt sınır 600.000 ms |
| sayılan hata kodları | 207, 304, 400-503 (`C28894Cgv.Brt`); diğer kodlar yalnızca `unknown error code` loglar |
| yeniden deneme muhasebesi | hata başına `fetch_attemp_count` +1; 3'te `last_refresh_time` = şimdi ve sayaç sıfırlanır, böylece sonraki deneme bir aralık bekler |
| son hata | `ab_props:sys:last_error_code`, başarıda temizlenir |
| teslim hatası (`Bog`) | no-op |

### 4.5 Fetch penceresi sırasındaki okumalar

`<props>`, ilk ekranlar flag'leri okuduktan sonra gelebilir. Veri mevcut olmadan bir id'nin ilk okuması varsayılanı kullanır; `firstAccessValue` sabitlemesiyle (2.3) sabitlenen varsayılan process boyunca kalır (found); kayıt ekranları online props için bir timeout ile bekler (log string'leri `RegisterPhoneViewModel/cancelOnlineAbPropsTimeout`, `OnlineAbpropsAsyncStatus`, found; tam bekleme süresi unknown).

### 4.6 Pre-chatd props (found, `C44707Jfc`, `C43414Iwr`, `K49`, `C0D2.A08`; 2.27.2.2: istek `X/O52` (string'ler `checkPreChatdABProps`, `reg-onboard-abprop-request`, `pref_pre_chatd_ab_hash`), store `X/0CI` (`pref_expo_keys`, `ABPreChatdProps`), durum key'leri `X/0CC` içinde; prefs `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` ve `abprop_exposure` / `ab_prechatd_exposure` funnel string'leri (`X/Nqh`) hâlâ mevcut)

Hesap bağlanmadan önce kayıt HTTP istemcisi, `ab_hash` (pref `pref_pre_chatd_ab_hash`) ile `checkPreChatdABProps` (`reg-onboard-abprop-request`) çağırır. Sonuç yeni bir hash, `{config_code, config_value, config_expo_key}` içeren bir `expConfigs` JSON dizisi, bir `ab_key` ve bir sonraki fetch gecikmesi taşır (`pref_pre_chatd_ab_next_fetch_time` = şimdi + gecikme). `C0D2.A08` pre-chatd store'u temizler (`A04`) ve aynı tipleme kurallarıyla (2.2) prefs `ab-prechatd-props` içine yeniden yazar. Exposure `pref_expo_keys` içinde tutulur (`<expo_key>,<timestamp>` JSON dizisi) ve WAM 5504 ile değil, kayıt funnel logu (`abprop_exposure` / `ab_prechatd_exposure`, `ab_key` ile birlikte `pref_pre_chatd_ab_key`'den) üzerinden gönderilir. Pre-chatd okumaları flag **24317** açıkken `A04` (urgent) seçeneklerini, aksi halde `A03` kullanır.

### 4.7 Grup düzeyi props (found, `C41861nA`, `C502324k`, `C28900Ch1`; 2.27.2.2: `X/21R`, `X/3x2`, `X/CdJ`, `X/CPd`)

```xml
<iq to="s.whatsapp.net" type="get" xmlns="abt"><props group="<group jid>" hash="<cached | empty>"/></iq>
```

4.1 ile aynı tip 220 ve 32.000 ms. İstek öznitelik dizisi iki girişe sahiptir: `group` ve `hash` (smali). Geçit: flag **16206** (master) ve açılan bir grup konuşması (`COK` / `Bnc`); `_nextRefreshTimeInSeconds`'a kadar `reason=cacheValid` ile veya `reason=disabled` ile atlanır. Yanıt: `hash`, 600..604.800 s aralığına sıkıştırılmış `refresh` (varsayılan 86.400), `refresh_id`, `<prop config_code config_value config_expo_key>`, aynı varsayılan map'lere göre tiplenir (bool, int, float, aksi halde string). Id'ler paylaşılan id uzayındadır; GROUP unit tipi (3.2) bunun için tasarlanmış 35 id'yi işaretler ve bir grup için okunan flag `A04(groupJid, id)`'dir. Grubun saklı değeri yoksa okumalar `null` döndürür (çağıran o zaman fallback yapar, izlenmedi). Grup prefs'indeki key'ler (`groupAbProps`, ad `C00E`'den inferred): `<jid>_<id>_value`, `<jid>_<id>_exposureKey`, `<jid>_exposureKeysSet`, `<jid>_nextRefreshTimeInSeconds`, `<jid>_lastRefreshHash`. Grup değerleri için JSON tipi yoktur.

2.27.2.2 (found): geçit flag'i **16206** `X/21R` içinde okunur (sabit `0x3f4e`), **18205**'in grup başına okuması `X/3x2`'den `X/21R.A04(groupJid, 0x471d)` üzerinden gider; log string'leri `GroupAbProps/fetchSkip ... reason=disabled` / `reason=cacheValid nextRefreshTime=`, `GroupAbProps/fetchSend ... cachedHash= isFirstFetch=` ve `GroupAbPropsManager/onOfflineResumeCompleted/deferring: group abprops not loaded yet` mevcuttur; `noPropsChild` / `parseFailed` ile `GroupAbPropsClient/malformedResponse` `X/CPd` içindedir. `X/21R` içinde bir key daha görünür: `<jid>_lastExposureKeyUpdateTime` (long; bir grubun exposure key'leri, ondan bu yana 86.400.000 ms'den fazla geçtiğinde yenilenir); 2.26.41.6 bölümünde kayıtlı değil, o zaman var olup olmadığı unknown. `X/3x2` ayrıca `group_abprops_blocking_load`, `group_abprops_load_start`, `group_abprops_load_end` funnel işaretlerini içerir.

### 4.8 Gözlemciler (found)

`C0NE` üç callback'e sahiptir: yeni değerler yazılmadan önce `BhX` (event 34), yazıldıktan sonra `Bfk` ve `C2K` (event 33, 32). Örnek `CY8` (`PQKeysUploadABPropsObserver`): `BhX` içinde flag **21198**'i hatırlar; `Bfk` içinde `true`'dan `false`'a geçtiyse `PQ_KEYS_UPLOAD_CODE changed from true to false, deleting all kyber prekeys` loglar ve `DeleteKyberPreKeysJob` kuyruğa alır. `C0NE`'yi 46 sınıf implemente eder (grep sayısı).

2.27.2.2'de değişti (found): arayüz `X/0Hj`'dir ve **dört** callback'e sahiptir (`Bls`, `Bn2`, `BpC`, `CDM`), `X/HHn` içindeki bir event switch'inden dağıtılır; 76 sınıf bunu implemente eder (grep sayısı). `X/EfM` (`PQKeysUploadABPropsObserver`, hâlâ flag **21198** = `0x52ce`) flag'i `BpC` içinde (yazmadan önce) hatırlar ve `Bn2` içinde (sonra) karşılaştırır, ardından aynı string'i loglar ve `DeleteKyberPreKeysJob` kuyruğa alır; `Bls`'i no-op varsayılandır. Hangi event'lerin `Bls` / `CDM`'ye eşlendiği çözülmedi.

---

## 5. Cihazda depolama

| Prefs dosyası / key | İçerik |
|---------------------|--------|
| `ab-props` (`C08J`, `C0D2.A00`; 2.27.2.2: `X/0CC` / `X/OYK` tarafından yazılır, `X/07U` tarafından okunur) | `<id>` değeri, `<id>_expo_key` ve aşağıdaki `ab_props:sys:*` key'leri |
| `ab_props:sys:config_hash`, `config_key`, `last_version`, `refresh`, `last_refresh_time`, `fetch_app_version`, `fetch_attemp_count`, `last_error_code` | sync durumu |
| `ab_props:sys:last_exposure_keys` (string set), `last_daily_expo_key_update` | exposure durumu |
| `ab_props:sys:private_experimentation_id` | cihaz üstü deneyler için rastgele id (6) |
| `ab_offline_props:offline_exposure_strings`, `ab_offline_props:offline_exposure_hash_strings` | offline-deney exposure'ı (`ab-props` içinde) |
| `ab-props-backup` | önceki store'un kopyası, her tam güncellemede yeniden yazılır. 2.27.2.2 (string'ler için found, takas için research archive): crash-loop kurtarma `X/0A6` (string'ler `ForegroundAppCrashLoop`, `BackgroundAppCrashLoop`, dosya `crash_counter`, pref `mc_instacrash_recovery_enabled`, varsayılan false, `mc_instacrash_recovery_pending`) ve `X/NWi` bu yedeği bir sunucu gidiş-dönüşü olmadan `ab-props` üzerine geri yükler; `mc_instacrash_recovery_enabled` değerinin kaynağı inferred, izlenmedi |
| `ab-prechatd-props` | pre-chatd değerleri artı `pref_expo_keys` |
| `ab-private-abprop` | `last_read_time_ms` (en fazla saatlik güncellenir) ve özel değerler |
| `mc_expo:sys:ab_key`, `mc_expo:sys:last_exposure_keys`, `mc_expo:sys:last_exposure_keys_without_logging` | MobileConfig tarafı exposure durumu |
| `ab_props:hash_v2` (2.27.2.2: `X/19P`, `X/1fy`) | `ab-props` ailesinde string pref; amacı izlenmedi (bu rapor için yeni, 2.26.41.6'da var olup olmadığı unknown) |
| `field-stats-events-sampling` | event code'dan sampling weight'e |
| `groupAbProps` | grup değerleri (4.7); 2.27.2.2 `<jid>_lastExposureKeyUpdateTime` ekler |
| `<dataDir>/mobileconfig/mc_overrides.json`, `id_name_mapping.json` | MobileConfig override tablosu, id-ad eşlemesi (dosya adları `C053409d` içinde found; APK'da yok; 2.27.2.2: `mc_overrides.json` `X/08h`, `X/08j`, `X/0DG` içinde, `id_name_mapping` `X/08h` içinde, dosyalar hâlâ paketlenmiyor) |
| `pref_pre_chatd_ab_hash`, `pref_pre_chatd_ab_key`, `pref_pre_chatd_ab_next_fetch_time`, `pref_is_blocking_prechatd_exposure` | pre-chatd durumu (kayıt prefs'i) |

(2.27.2.2: `ab_props:sys:last_error_code`, `fetch_app_version`, `last_daily_expo_key_update` (`X/23P`) ve `private_experimentation_id` string olarak yeniden bulundu; `fetch_attemp_count`, `last_refresh_time`, `refresh`, `config_hash`, `config_key`, `last_version`, `last_exposure_keys` `X/OYK` / `X/0CC` içinde.)

Tüm dosyalar `C00S.A05(name)` üzerinden açılır (uygulamaya özel veri dizininde bir `SharedPreferences` handle'ı); bu factory'nin şifreleme veya obfuscation ekleyip eklemediği kontrol edilmedi (unknown).

---

## 6. Exposure, deneyler, gruplar

### 6.1 Exposure loglama (found)

| Adım | Ayrıntı |
|------|---------|
| 1 | exposure loglamalı bir okuma (2.3) `A0B(options, this, "<id>_expo_key")` -> `A12` çağırır |
| 2 | `last_exposure_keys` içinde henüz olmayan boş olmayan expo key: eklenir ve kalıcılaştırılır |
| 3 | ana store: `C42831om.A01`, en az 1 sn debounce ile WAM event **5504** `WamWefrClientExposure` (`wam_wefr_client_exposure`) gönderir; `BxP`, virgülle birleştirilmiş key'lerle WAM runtime'ı çağırır (`C0D6.CYl(value, 5029, ...)`; "attribute" çağrı biçiminden inferred) (flag **31830** açıkken kaynak başına birleştirme) |
| 4 | tam sync sonrasında yalnızca yeni yanıtın hâlâ taşıdığı key'ler sette kalır |
| 5 | günlük yeniden gönderim: foreground callback `A0A0.BvR` üzerinde, `last_daily_expo_key_update`'ten bu yana 24 saatten fazla geçtiğinde (`sent_with_daily` = true) |
| 6 | pre-chatd: `C27952CBv` pulse thread'i funnel logunu gönderir (4.6); URGENT modu bunu hemen tetikler |

WAM 5504 alanları (Falco adları): `dedup_key`, `device_exp_id`, `exposure_key`, `from_metaconfig`, `sent_with_daily`. 2.27.2.2 (found): event sınıfı `X/28u`'dur (id `0x1580` = 5504, `wam_wefr_client_exposure`, `WamWefrClientExposure {`); serileştirmesi dokuz alan listeler: yukarıdaki beşi artı `canonical_ent_last_validation_ts_ms`, `guest_id`, `is_canonical_ent_present`, `user_lid`; dört ek ad 2.26.41.6 metninde yok, o zaman var olup olmadığı unknown. Exposure-key set yöneticisi `X/23P`'dir (key'ler virgülle birleştirilir, `ab_props:sys:last_daily_expo_key_update`'ten bu yana 86.400.000 ms'den fazla geçince günlük yeniden gönderim, `mc_expo:sys:last_exposure_keys`); WAM attribute 5029'u ve flag **31830**'u kullanan kod `X/MKh` içindedir (iki sabit de mevcut; flag **4473** attribute'u `X/OYK` içinde); `device_exp_id` `X/ZBp` içinde görünür. Yukarıdaki 1, 4 ve 6. adımlar 2.27.2.2'de yeniden izlenmedi. `device_exp_id`, cihaz kimliği nesnesinden (`C09E.A0J().A03()`) türetilen bir string'dir; türetme izlenmedi (unknown).

### 6.2 Deney ve grup id'leri

| Id | Nerede | Anlam |
|----|--------|-------|
| `config_expo_key` | `<prop>` başına | deney kolunun exposure key'i; istemci için opak, yalnızca karşılaştırılır ve loglanır |
| `ab_key` | `<props>` özniteliği | atanan setin tamamının key'i; WAM attribute 4473 |
| `refresh_id` | `<props>` özniteliği | setin sürümü; login `<success>`'ın `abprops` değeriyle karşılaştırılır |
| `hash` | `<props>` özniteliği | "değişiklik yok" için kullanılan içerik hash'i |
| `private_experimentation_id` | yerel | cihaz üstü deneylerde unit olarak kullanılan rastgele id |
| `device_id`, `unit_id` | MEX fetch | MobileConfig unit kimliği |

Sunucu tarafı hedefleme (ülke, kohort, yüzde) görünmez; istemci yalnızca ortaya çıkan değerleri görür (unknown).

### 6.3 Sampling weight'ler (found)

`<prop event_code sampling_weight>` satırları field-stats logger'ı besler: event başına 1/N örnekleme weight'i. Event **1094** (app launch) `app_launch_event_sampling_weight`'e yansıtılır. Key bir flag id'si değil, bir WAM event code'udur.

---

## 7. Yerel değerlendirme, override'lar, debug yolları

### 7.1 Offline AB (found, `C24976ApB`, `C27629BzE`, `C60839RQl`; 2.27.2.2: kısmen yeniden çözüldü, bu bölümün sonuna bakın)

APK içine derlenmiş deneyler (`C60839RQl.A00`, `ON0` -> `ON1` -> `C53973OMy` -> `ConfigVariable{id, name, value, type}` listesi) yerel bir user-info map'ine karşı değerlendirilir ve aynı tipleme kurallarıyla `ab-props` store'una yazılır. Koşullar (`RM2` ağacı) yalnızca `platform`, `app_version`, `app_build`, `release_channel`, `os_version` özelliklerini kullanabilir (`C0ER.A0B`). User-info key'leri: `device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country` (SIM ülkesi), `private_experimentation_id`. Bu beta'da `app_build` ve `release_channel` sabit `beta`'dır. Atamada sync key'leri (`config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version`) kaldırılır, böylece sonraki online fetch full olur ve atama `registration_state == 3` iken gerçekleşirse kritik bir log `abprops-offline-assigned-after-registration-verified` tetiklenir. Deney tanımları burada sıralanmadı (unknown).

2.27.2.2 (found): user-info map'i `X/NZZ` içinde aynı key'lerle kurulur (`device_id`, `app_build`, `release_channel`, `app_version`, `os_version`, `platform`, `country`, `ab_props:sys:private_experimentation_id`'den okunan `private_experimentation_id`); `app_build` ve `release_channel` hâlâ literal `beta`'dır ve `app_version` literal `2.27.2.2`'dir; sistem özelliği `fb.report_source` `jest_e2e`'ye eşitken `device_id` sabit bir test UUID literaliyle değiştirilir. Atama kodu `X/Nta` hâlâ `abprops-offline-assigned-after-registration-verified` loglar, `config_hash`, `last_refresh_time`, `fetch_app_version`, `last_version` key'lerini kaldırır ve `ab_offline_props:offline_exposure_strings` / `offline_exposure_hash_strings` yazar; `X/Nwc` funnel offline-AB parametrelerini (`exposure`, `exp_hash`, `metrics`, ayrıca `is_wifi`, `is_vpn`, `client_mcc` gibi bağlantı öznitelikleri) kurar. Deney tanımı sınıfları (`C60839RQl` ve `ON0` / `ON1` zinciri) yeniden çözülmedi.

2.27.2.2, ayrı yol (found, `com.whatsapp.infra.privateexp.PrivateABExpFetcher`; research archive bunu normal props'un yanında gizliliği koruyan bir private-experiment ataması olarak tanımlar): `fetchAndAssignIfNeeded`, private deney evrenlerini yalnızca `last_fetch_time_ms` sunucunun verdiği aralıktan eskiyse (aralık <= 0 "private deney etkin değil" demektir) ve son 7 gün içinde bir private abprop okunmuşsa (`ab-private-abprop` içinde `last_read_time_ms`, pencere `0x240c8400` ms = 604.800.000) senkronize eder; `sync_request_id`, `sync_time_delay_min` ve `encrypted_rid` gönderir, atanan kodları `ab_private_props:sys:last_assigned_codes` içine kaydeder, evren sayısını sınırlar (`universe_count_exceeded:`) ve `pe_integrity_<...>_state` key'lerini tutar; API sınıfı `PrivateExperimentConfigApi` (`fetchPrivateUniverses`). Bu yolun 2.26.41.6'da var olup olmadığı unknown; sunucu tarafı ve deney içeriği görünmez.

### 7.2 MobileConfig override'ları (found, etki inferred)

`C053809h`, `mc_overrides.json` dosyasını yükler (`hasOverridesFile`, `boolOverrideForParam`, `intOverrideForParam`, `stringOverrideForParam`, `doubleOverrideForParam`, paketlenmiş 64-bit Stable ID ile anahtarlanır), `C053409d.getOrCreateOverridesTable` bunu motora döndürür. Override'lar yalnızca MobileConfig yolu için geçerlidir, legacy prefs yolu için değil. Motorun bir release build'de tabloya başvurup başvurmadığı unknown; çalışma zamanı testine dair kanıt yok.

2.27.2.2 (found, `X/08h`, `X/095`, `X/090`, `X/091`): dosya `<dataDir>/mobileconfig/mc_overrides.json`'dır (`X/08h`); `X/091` onu ayrıştırır (UTF-8 JSON nesnesi, hatalar yutulur) ve `X/095` context'i MobileConfig değerinden önce override tablosuna sorar (`hasBoolOverrideForParam` ve int / double / string varyantları), bir isabeti `OVERRIDE` değer kaynağıyla etiketler. Yani okuma tarafı, dosya mevcutsa bu release build'de tabloya gerçekten başvurur (found); dosya paketlenmez ve uygulama kodunda bir writer yoktur: native `updateOverrideForBool` / `Int` / `Double` / `String` / `QE`, `removeAllOverrides` ve `setSandboxURL` yalnızca bildirimlere sahiptir, Java çağıranı yoktur (rg, found); bir production kurulumunda dosyayı kimin oluşturabileceği unknown kalır (uygulamaya özel yol, root olmadan diğer uygulamalar için erişilemez kılar, inferred). `X/08h` ayrıca değişen bir dosyanın yeniden okunması için bir callback kaydeder (`onOverridesFileUpdated`).

### 7.3 `override-abprops` deep link (found)

Manifest host'u `whatsapp-consumer://override-abprops` (exported `DeepLinkActivity` alias). `IJB` bunu hedef id 154'e eşler (2.27.2.2: `X/Hsh` host'u `0x9a` = 154 rota id'sine eşler; Business `whatsapp-smb://override-abprops`). `DeepLinkActivity.A0w`, `bugbash` path segmentini ve `feature_name`, `feature_id`, `category`, `min_app_version`, `ready_to_test_time` ve `variants` (`{label, abprops:[{abprop_key, abprop_value}]}` içeren base64 JSON dizisi) sorgu parametrelerini `BugBashSession` / `BugBashVariant` içine ayrıştırır. Bir hata nedeni `abprop_override_not_allowed` mevcuttur. `abprop_key` / `abprop_value` değerlerini herhangi bir prop store'una yazan kod bulunmadı: `BugBashVariant`'a yalnızca ayrıştırıcı ve serializer'ı başvurur ve `bugbash_session` yalnızca okunur (`C51723Mxj`). Geçit koşulu ve uygulama yolu unknown.

2.27.2.2'de değişti (found, `DeepLinkActivity`, `X/JLQ`, `X/Jx9`, `X/JMp`): manifest ayrıca düz `whatsapp://bugbash` host'unu tanımlar. Sorgu parametreleri `feature_id`, `feature_name`, `category`, `variants` ve `{platform, build_type, min_version}` içeren bir JSON dizisi `min_versions`'dır (`min_app_version`'ın yerine; `ready_to_test_time` artık bir `DeepLinkActivity` string'i değildir). Geçit, platform `android` ve build tipi `beta` (ikisi de literal) girişini literal uygulama sürümü `2.27.2.2` ile karşılaştırır; hata nedenleri `abprop_override_not_allowed` dahil string'lere eşlenir, tam olarak bu nedeni üreten koşul izlenmedi. Oturum modeli `com.whatsapp.bugbash.BugBashSession(featureName, featureId, category, minVersions, variants)`, `BugBashVariant(name, abProps)`, `BugBashMinVersion(platform, buildType, minVersion)`; `X/JLQ` store'u `session`, `active`, `selected_variant_index`, `variant_applied` tutar; uygulama görevi adı `bugbash_variant_override`'dır (`X/Jx9`, `X/JMp`). `BugBashVariant.abProps`, bugbash paketi dışındaki hiçbir kod tarafından okunmaz ve uygulama adımı enjekte edilmiş bir `Optional` üzerinden gider (research archive, found; eksik writer'ın sıyrılmış bir dahili modül olduğu inferred). Dolayısıyla aynı override'ın bir prop store'una ulaştığı hâlâ gösterilmemiştir. Ayrıca mevcut: `X/JMp` içinde kurulan Meta-dahili portal linki, oturuma başvuran uygulama içi hata raporlama sınıfları.

### 7.4 Diğer

| Yol | Ayrıntı |
|-----|---------|
| ABPropBoolean `debugDefaultValue` | tanımlı (182'si farklı; 2.27.2.2: tüm descriptor tiplerinde 1.108), hiç okunmaz (2.1) |
| Debug UI | `com.whatsapp.backup.debugscreen.BackupAbPropsUiState` (yalnızca sınıf adı, backup debug ekranı; 2.27.2.2: `X/K1u` içinde string) |
| Aura flag simülasyonu (2.27.2.2, found) | `AuraActivity` bir "Aura Flags" menüsünü yalnızca `X/1Hh.A00` true iken, yani int flag **25543** 16767'ye eşitken gösterir (map'te varsayılan 0); `AuraFlagsBottomSheet`, simülasyon flag'i **26086** (bool, varsayılan false) açıkken gerçek geçidi override eden `flag_override_<benefitId>` bool'larını `aura_flags_prefs` prefs'ine yazar (research archive, found; okuma tarafı burada yeniden okunmadı) |
| Dahili test kullanıcısı flag'leri (2.27.2.2, research archive tarafından found) | flag **12978** (bool false) 26 sabit-kodlu noktada okunur (`wamo.*`, uygulama içi hata raporlama, companion-device onboarding); **2945** (bool false) bir `get-country-override` IQ'sunu ve üç `is_tester` girdisinden birini geçitler; `IS_EMPLOYEE_ACCOUNT` / `IS_INTERNAL_TESTER` adları 2.26.35.8 legacy kataloğundan gelir (bu build için inferred). Tam liste: `Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md` bölüm 5 |
| Sistem özelliği override'ları (2.27.2.2, research archive tarafından found) | `X/05i`, `android.os.SystemProperties`'i reflection ile okur; `debug.wa.parallel_export_override` bir AB descriptor değerini değiştirir, `fb.report_source=jest_e2e` AB istek map'inde sabit bir device id'yi zorlar (7.1) |
| Okuma başına profiler | prefs `31165` (int) ve `32010` (bool) `C00D.A0H/A0I/A0J` ve bir sayaç sınıfını (`Pr8`) besler; amaç çözülmedi |

---

## 8. Diğer raporlarda anılan flag id'leri (2.26.41.6'da doğrulandı; 2.27.2.2'de yeniden doğrulandı)

Her id varsayılan map'lerde ve Stable-ID tablosunda arandı. Tipler map tipleridir. 2.27.2.2 (found): aşağıdaki her id `X/07U` map'lerinde ve `X/0E0` içinde burada belirtilen sonuçlarla yeniden arandı; işaretli yerler dışında tüm varsayılanlar ve tipler değişmedi ve 2.26.41.6'da var olan tüm id'lerin hâlâ bir varsayılanı ve bir Stable ID'si var (unit'ler: 24317 SESSIONLESS ve GROUP id'leri dışında hepsi SESSIONBASED).

| Rapor | Sonuç |
|-------|-------|
| `WA_BAN_SYSTEM_DEEP_EN.md` | 11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 mevcut, bool varsayılan false; 12840 ve 20278 **JSON** map'leridir (varsayılanlar eşleşiyor); 31535 / 31536 **float**, varsayılan 0.0. **34166 bir flag değildir**: varsayılanı yok, Stable ID'si yok; `ContactInfoActivity.A0K = C1XG.A0I(34166)` bir injection id'sidir (komşuları 34165, 34168, 34169 aynı türdendir). 2923 yok (raporlandığı gibi) |
| `WA_TCTOKEN_CSTOKEN.md` | 16 id'nin tamamı mevcut; varsayılanlar: 996 / 865 / 26897 = 604800, 997 / 909 = 4, 3802 / 22012 = 26, 4063 = 0, 20606 = 2000, tüm bool id'ler false. `299`, privacy-token IQ'sunun IQ request-type int'idir, flag değildir |
| `WA_META_AI.md` | 25119, 26189, 27083, 37227, 37852, 37054 bool false; **26190 JSON**, varsayılan `""` |
| `WA_USERNAME.md` | 18'inin tamamı belgelenen varsayılanlarla mevcut; **34350 bir string map girişi** (regex), **21995 bir JSON map girişi** |
| `WA_USYNC.md` | 21 flag id'sinin tamamı belgelenen varsayılanlarla mevcut (730 = 35, 471 = 1140, 9667 / 33609 / 20988 = true) |

Aynı kod uzayı WA Web'de de görünür: herkese açık WA Web prop tablosundan bilinen 11 prop adı için Android girişi aynı koda, tipe ve varsayılana sahiptir (örn. 22797 JSON `{}`, 32276 string `info_card, list_card`, 26270 int 1209600, 35639 int -1, 12539 bool true, 25071 / 1133 / 23245 / 28357 / 27009 / 6939 bool false) (Android tarafı için found, "aynı prop" için inferred). Yalnızca Web'de bulunan id'lerin (3042, 30590, 24037, 25322) Android varsayılanı yoktur. 16 Web grup düzeyi id'sinden 12'si Android GROUP unit id'leridir (3.2). 2.27.2.2'de değişti (Android için found): **32276** artık `info_card, list_card, choices, confirmation`'dır (research archive 2.26.49.6 varsayılanını `info_card, list_card, choices, confirmation, steps` olarak kaydeder, yani `steps` düşürüldü; bu rapordaki 2.26.41.6 değeri yazıldığı gibi taşınır); **26270 artık yok** (varsayılan yok, Stable ID yok, artık GROUP id'si değil), 23397 ve 26269 de öyle; 22797, 35639, 12539, 25071, 1133, 23245, 28357, 27009, 6939 değişmedi; yalnızca Web'de bulunan dört id'nin hâlâ Android varsayılanı yok. "16'dan 12" sayısı yeniden hesaplanmadı (Web anlık görüntüsü yenilenmedi; GROUP-kümesi değişikliğinden sonra bunlardan 9 ile 12 arası kalır: hangileri olduğu unknown).

---

## 9. Adlandırma ve kategoriler

| Konu | Bulgu |
|------|-------|
| Adlar | dex veya asset'lerde okunabilir ad tablosu bulunamadı (iki bilinen legacy flag adı için yapılan arama yalnızca log string'leriyle eşleşti); `id_name_mapping.json`, `C053409d` içinde yalnızca bir çalışma zamanı dosya adıdır (2.27.2.2: hâlâ yalnızca `X/08h` içinde bir string, found). Research archive, kodları daha eski 2.26.35.8 legacy ad kataloğuna bağlar: 24.599 koddan 10.753'üne (%43,7) ad verilir, 13.846'sı adsız kalır, 13.676 katalog kodundan 2.923'ü artık map'lerde yok; bu adlar 2.27.2.2 için inferred'dır, build'den okunmadı |
| Loglardaki adlar | birkaç log string'i adları yeniden kullanır: `PQ_KEYS_UPLOAD_CODE` (21198), `abprop_override_not_allowed`; eski build'lerden veya WA Web'den gelen adlar semantiğe giden tek yoldur |
| Kategoriler | kategori alanı yok. Yapı unit tipinden (SESSIONLESS 564, SESSIONBASED 20.781, GROUP 35) ve değer tipinden gelir. 2.27.2.2: SESSIONLESS 671, SESSIONBASED 23.905, GROUP 33 |
| En çok okunan | en çok okunan literal id'ler: **20548** (bool true, 511 nokta), **9970** (false, 312), **1107** (false, 151), **12267** (true, 147), **1600** (string `{"allowed_product_type":"none"}`, 146), **27008** (false, 104), **13989** (int 7, 87). Semantik çözülmedi. 2.27.2.2 (found, kendi register-tracking taramamız, yalnızca sabit-kodlu erişimci çağrıları): bu sayılar **yeniden üretilemiyor**; 20548'in 2 noktası, 9970'in 5, 1107'nin 7, 12267'nin 5, 1600'ün 2, 27008'in 11 noktası var ve herhangi bir kodun en yüksek sayısı 29'dur; dolayısıyla 2.26.41.6 rakamları yönteme bağlıdır ve karşılaştırılmamalıdır. 2.27.2.2'deki en üst kodlar: **4746** (bool true, 29 nokta), **12978** (false, 26), **18970** (false, 26), **22957** (false, 26), **22221** (false, 23), **36827** (false, 23), **13886** (false, 23), **6084** (false, 22); 112 kodun 10 veya daha fazla noktası var. Legacy kataloğun bir adı olduğunda adlar inferred'dır (4746 `USERNAME_CONTACT_DISPLAY`, 12978 `IS_EMPLOYEE_ACCOUNT`, 13886 `WAMO_IS_INTERNAL_TESTER`, 6084 `QPL_ENCRYPTED_RID_CONFIG`); 36827'nin legacy adı yok |

---

## 10. Alana göre flag kataloğu (varsayılanlar `C08J` içinde found; kullanım diğer raporlardan okundu ve burada yeniden kontrol edildi; 2.27.2.2: aşağıdaki her flag'in varsayılanı ve tipi `X/07U` içinde yeniden okundu, işaretli yerler dışında değişmedi)

### 10.1 Sync ve MobileConfig altyapısı

| Flag | Tip | Varsayılan | Kontrol ettiği |
|------|-----|------------|----------------|
| **23048** | bool | false | MobileConfig başlatıldı (`A0F`; 2.27.2.2: alan `A0H`) |
| **27668** | int | 0 | `AbstractC06100Cm.A0E`; > 0 MobileConfig'i etkinleştirir (`A0E`; 2.27.2.2: alan `A0F`) |
| **24896** | bool | false | MobileConfig doğruluk kaynağı (inferred) |
| **25403** | bool | false | legacy kaynağa geri dönüş (inferred) |
| **22646** | bool | false | shadow karşılaştırma |
| **22647** | int | 10 | shadow-log örneklemesi |
| **38895** | int | 0 | `== 1`: okuma başına MobileConfig cache'i |
| **26524**, **28443**, **30441**, **30556** | bool | false | MobileConfig factory seçenekleri (`CbW`, `BMu`). 2.27.2.2: 26524, 28443, 30441 ve 26640 `X/07T.A19()` içinde okunur (orada yeni okumalar da: id 44597 ve 44598); 28443 ve 30441 ayrıca `X/09A` içinde; 30556 yeniden konumlandırılmadı |
| **26525** | int | 600 | MobileConfig factory seçeneği (`CbW`), birim çözülmedi (2.27.2.2: `X/07T.A19()` ve `X/09A` içinde okunur) |
| **26640** | bool | false | MobileConfig init parametresi (`BN4`) |
| **35778** / **36185** | int | 0 | init fazı / fetch zamanlama seçeneği (`C054709r.APn`, `C41251mA.A00`; 2.27.2.2: `X/0Bt.A0A` `X/09A` içinde okunur, `X/0Bt.A0G` `X/2Ha` ve `X/1qK` içinde okunur) |
| **24317** | bool (SESSIONLESS) | false | pre-chatd okumaları urgent exposure kullanır |
| **31830** | bool | false | exposure attribute 5029'un kaynak başına birleştirilmesi |
| **16206** | bool | false | grup props'un master geçidi |
| **18205** | bool (GROUP) | false | `GroupAbPropsManager` içinde grup başına okuma |
| **3664** / **6084** | bool | false | `encrypted_rid`'i temizle / set et |
| **21198** | bool | false | `PQ_KEYS_UPLOAD`: Kyber prekey yüklemesi; `true`'dan `false`'a geçiş bunları siler |
| **42418** / **42419** | int | 0 | `X/07T` constructor'ında okunur (yalnızca `X/07U`), anlamı unknown (2.27.2.2) |
| **43759**, **42714**, **46642**, **46322** | bool | false (46322: true) | `X/07T` constructor'ında okunur, anlamı unknown (2.27.2.2) |

### 10.2 Ban ve bütünlük (`WA_BAN_SYSTEM_DEEP_EN.md`)

11061, 11064, 11065 (int 86400), 12709, 16349, 19793, 19893, 26697, 27269, 14837, 25631 (bool false); 12840 (JSON `{"automation_bulk_messaging":{"max_dismiss_count":7,"max_display_days":7}}`); 20278 (JSON `{"max_messages": 10000, "farthest_time_days": 30}`); 31535 / 31536 (float 0.0).

### 10.3 Privacy token ve cstoken (`WA_TCTOKEN_CSTOKEN.md`)

| Flag | Tip | Varsayılan |
|------|-----|------------|
| **996** / **997** | int | 604800 / 4 |
| **865** / **909** | int | 604800 / 4 |
| **4063** | int | 0 |
| **3802** / **22012** | int | 26 / 26 |
| **20605** / **14303** / **15491** | bool | false |
| **20606** | int | 2000 |
| **24915** / **24941** / **18639** / **25253** | bool | false |
| **26897** | int | 604800 |

### 10.4 Meta AI, username, USync

| Rapor | Flag'ler (varsayılan) |
|-------|-----------------------|
| `WA_META_AI.md` | **26189**, **27083**, **25119** (okuyucu yok), **37227**, **37852**, **37054**: bool false; **26190** JSON `""` |
| `WA_USERNAME.md` | **4745**, **20189**, **23817**, **21199**, **16033**, **8421**, **12402**, **28678**: bool false; **21995** JSON `{}`; **20494** 3, **20459** 35, **34347** 4, **34348** 6, **28127** 30, **29327** 60; **34350** string `^([0-9]{4}\|[A-Z0-9]{6})$` |
| `WA_USYNC.md` | **5751**, **5839**, **20798**, **29769**-**29771**, **9732**, **33432**, **14565**, **26739**, **31261**: bool false; **9667**, **33609**, **20988**: true; **730** 35, **471** 1140, **37780** 0 |

### 10.5 Grup düzeyi (unit GROUP, 2.26.41.6'da 35 id; 2.27.2.2'de 33, aşağıdaki liste 2.26.41.6'dır)

Bool false: 18205, 23245, 23246, 26013, 26269, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35211, 35772, 36156, 36504, 36505, 38082, 38083. Int: 26270 (1209600 s = 14 gün), 27247 (0), 23397 / 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1). String: 33673 (`none`). 26270, 23245, 23246, 26269, 30905, 30906, 28357, 28358, 27009, 27025, 35639, 35772 için adlar WA Web'den gelir (grup geçmişi ve anket ayarları; inferred).

2.27.2.2 (found, varsayılanlar `X/07U`'dan, unit `X/0E0` ve `params_map_v4_u6.txt`'den): 33 id. Bool false: 18205, 23245, 23246, 26013, 26862, 27009, 27025, 28357, 28358, 29275, 30905, 30906, 31456, 32501, 34075, 35772, 36156, 36504, 36505, 38082, 38083 (21). Int: 27247 (0), 23398 / 24075 / 34277 / 34333 / 35227 / 35639 / 37523 / 37524 (-1), **46220 (1, yeni)**. String: 33673 (`none`). **35211**'in bir GROUP Stable ID'si var ve varsayılan girişi yok (yalnızca-Stable-ID bool). **Kalktı:** 26269 (bool), 26270 (int 1209600) ve 23397 (int -1) için 2.27.2.2'de ne varsayılan ne de Stable ID vardır. Dolayısıyla yukarıda 26270 ve 26269 için listelenen WA Web adlarının bu build'de Android karşılığı yoktur.

---

## 11. Baileys (`baron-baileys-v2`, `src/Socket/chats.js`)

| Konu | Baileys | Android 2.26.41.6 (2.27.2.2: kullanıcı isteği, yanıt key'leri ve refresh yeniden okundu, değişmedi; stanza token sözlüğü sınıfı `X/1o7`) |
|------|---------|-------------------|
| kullanıcı isteği | `fetchABProps(protocol='1', hash, refreshId)`: `xmlns="abt"` içinde `<props protocol hash? refresh_id?>` | aynı biçim; `hash` her zaman mevcut (zorlandığında boş), `refresh_id` yalnızca delta ile |
| grup isteği | yalnızca `{ group }` | `group` + `hash` (smali, 2'lik dizi) |
| yanıt key'leri | `reduceBinaryNodeToDictionary(props, 'prop')`: `config_code` -> `config_value` sözlüğü | tipli store; `config_expo_key`, `event_code` satırları, `hash`, `refresh`, `refresh_id`, `delta_update` hepsi kullanılır |
| arama | flag adıyla (`abProps['stella_interop_enabled']`) | yalnızca sayısal kodla |
| legacy props | `fetchProps`: `xmlns="w"` `<props protocol="2" hash>` adlandırılmış props | builder bulunamadı; adlar yalnızca stanza token sözlüğünde görünür (`AbstractC40911lb`) |
| refresh | yok (bağlantı başına bir kez) | aralık + sürüm kontrolü + push |

| Belirti | Neden | Çözüm |
|---------|-------|-------|
| `abProps['<name>']` `undefined` | `abt` yanıtı yalnızca `config_code` taşır | kodla anahtarla; kod uzayı bölüm 8'dekidir |
| sözlükte `undefined` bir key beliriyor | `event_code` / `sampling_weight` satırlarında `config_code` yok | `config_code`'suz satırları atla |
| eski değerler | hash / refresh / `refresh_id` işleme yok, delta yok | `hash`, `refresh`, `refresh_id` sakla; sonraki istekte `hash` ve `refresh_id` gönder |
| bool, truthy string olarak okunuyor | `config_value` `"1"` / `"0"` | tipe göre ayrıştır (`!= 0`) |

---

## 12. Hata durumları

| Belirti | Neden | Çözüm |
|---------|-------|-------|
| `ABPropsManager/onABPropError; unknown error code: N` | 207 / 304 / 400-503 dışında hata | yok; sayaç ilerlemez |
| 3 başarısız fetch, bir gün boyunca yeniden deneme yok | `fetch_attemp_count` 3'e ulaştı, `last_refresh_time` = şimdi | bir aralık veya login `abprops` sürüm artışını bekle |
| `AbPropProtocolHelper/onReceiveABProps failed to parse response` (`C49828Lvo`; 2.27.2.2: `X/OYK`, log `AbPropProtocolHelper/onReceiveABProps` ve `failed to parse response` string'lerinden kurulur) | bozuk `<props>` | exception yeniden fırlatılır, store'a dokunulmaz |
| `ABPropsManager/invalid format for config; configCode=N; value=V` | sayısal olmayan int/float veya geçersiz JSON | o prop atlanır |
| `IllegalArgumentException: Unknown BooleanField: N` | map varsayılanı ve descriptor varsayılanı olmayan bir id'nin tipli okuması | varsayılan ekle; `N` bir config code'dur |
| MobileConfig okuması `false` / `0` / `""` döndürüyor | id'nin Stable ID'si yok (`INVALID_SPECIFIER_MISSING_IN_WA_LOOKUP_MAP`; 2.27.2.2: string hâlâ `X/07T`, `X/1gm`, `X/Okf` içinde; Stable ID'si olmayan varsayılan-map id'si kalmadı, dolayısıyla yalnızca map'ler dışındaki kodlar buna takılabilir) | legacy yoldan oku |
| `WAMCEvaluation/invalid json format; key=N` | JSON flag değeri MobileConfig yolunda ayrıştırılamıyor | boş `JSONObject` döndürülür |
| `GroupAbPropsClient/malformedResponse ... noPropsChild` / `parseFailed` | `<props>`'suz grup yanıtı veya kötü ayrıştırma | grup değeri saklanmaz |
| `GroupAbProps/fetchSkip reason=cacheValid` / `disabled` | `_nextRefreshTimeInSeconds` öncesi / flag 16206 kapalı | yok |
| `ABPreChatdProps/exception ... error add expo key` | bozuk `pref_expo_keys` JSON | key eklenmez |

---

## 13. Temel ayrımlar

| Karıştırma | Ayrıntı |
|------------|---------|
| config code - injection id | `A15(20548)` bir flag'dir; `C05Z.A00(66)`, `C1XG.A0I(34166)`, `C00C.A02(61)` bağımlılık id'leridir |
| config code - IQ request type | `A0W(..., 220, 32000L)` (burada 220, privacy-token IQ'sunda 299) bir request-type int'idir |
| config code - WAM id'leri | 5504 bir event'tir, 5029 ve 4473 WAM attribute'larıdır, 1094 sampling satırlarında bir event code'udur |
| config code - Stable ID | kod (<= 39140) tabloyu indeksler; Stable ID 64-bit bir MobileConfig specifier'ıdır |
| `abt` IQ - `w` props - DB `props` tablosu | `abt` = sayısal AB props; legacy `w` props = adlandırılmış sunucu props'u; SQL tablosu `props` = yerel key-value store |
| kullanıcı props - grup props | aynı id uzayı, aynı map'ler; grup değerleri `groupAbProps` içinde group jid ile anahtarlanarak yaşar, unit GROUP |
| `ab_key` - `config_expo_key` - `hash` - `refresh_id` | set key'i / prop başına deney key'i / içerik hash'i / sürüm |
| login `abprops` - `<props refresh_id>` | sunucunun güncel sürümü - son yanıttan saklanan sürüm |
| MEX `MetaConfigFetchMutation` - `abt` | MobileConfig blob'u - legacy sayısal props; MobileConfig aktifken ikisi de çalışır |
| production varsayılanı - debug varsayılanı | yalnızca production varsayılanı okunur |
| ilk erişimde sabitleme - normal cache | sabitlenen değerler process sonuna kadar sync'lerden sağ çıkar |
| offline atama - online | offline deneyler aynı store'a yazar, ardından full online fetch'i zorlar |

---

## 14. Tam akış

```
[Server]            [Login]                 [C0D2 / C27646BzW]               [C08J reads]         [WAM]
   │ <success abprops=N props mc_ep_version>   │                                   │                 │
   ├──────────────────►│ N > last_version? or  │                                   │                 │
   │                   │ last_refresh+refresh<now                                  │                 │
   │                   ├──────────────────────►│ <iq xmlns=abt>                    │                 │
   │◄───────────────────────────────────────── │  <props protocol=1 hash [refresh_id]>             │
   │ <props ab_key hash refresh refresh_id [delta_update]>                          │                 │
   │   <prop config_code config_value config_expo_key/> ... <prop event_code sampling_weight/>      │
   ├──────────────────────────────────────────►│ typed store per id (bool/int/float/string/JSON)   │
   │                                           │ backup, hash, refresh, last_version, ab_key       │
   │                                           ├─ observers BhX ► write ► Bfk / C2K ──────────────►│
   │                                           │ A0s(): clear read cache                           │
   │                                           │                                   │                 │
   │ <ib><abprops/>  (force, empty hash) ─────►│                                   │                 │
   │                                           │                                   │                 │
   │                                      A15(id) / A0b(id) / A0j(id)...           │                 │
   │                                           │          cache ► prefs ► default map ► (descriptor)│
   │                                           │          MobileConfig path if A0E && A0b && !A0S   │
   │                                           │                                   ├ first read ────►│ 5504 exposure
   │                                           │                                   │ + 24 h resend   │ 5029, 4473
   │                                           │                                   │                 │
   │ MEX MetaConfigFetchMutation ◄─────────────┼── C41251mA (option 36185) ────────┤                 │
   │ xwa2_mobile_config_fetch {blob, ep_refresh_id, ab_key} ───► native MobileConfig, Stable IDs    │
   │                                           │                                   │                 │
   │ <iq xmlns=abt><props group hash> (group opened, flag 16206) ► groupAbProps ► A04(groupJid,id)   │
```

(2.27.2.2: diyagramdaki id'ler 2.26.41.6 id'leridir, eşleme 15.2'de; akış login tetikleyicisi, istek, yanıt store'u, push child'ı, koordinatör seçeneği ve grup fetch'i için yeniden okundu ve biçim geçerli. MEX adımında root field `xwa_wa_meta_config_fetch`'tir, 3.3.)

---

## 15. 2.26.41.6'dan 2.27.2.2'ye değişiklikler

Consumer apktool ağacı (`WA-APK-BETA/2.27.2.2/apktool-base`) üzerinde smali / string / sabit rg'si, `X/07U`, `X/0E0` ve `assets/params_map_v4_u*.txt` tablo ayrıştırması ve research archive'in 2.27.2.2 taramaları (`Etc/dev-beta-features-2.27.2.2/research/ab-props-defaults.md`, `override-mechanisms.md`) ile kontrol edildi. Business 2.27.2.2 aynı 24.599 koda, varsayılanlara ve 24.609 Stable-ID girişine sahiptir (research archive, found). Hiçbir şey canlı test edilmedi. Burada 2.26.41.6 ağacı yok, dolayısıyla "idi" değerleri bu raporun kendi 2.26.41.6 metninden gelir.

### 15.1 Değişen olgular

| Öğe | 2.26.41.6 | 2.27.2.2 | Tier |
|-----|-----------|----------|------|
| En yüksek flag id | 39140 | 47771 | found |
| Varsayılanı olan id'ler | 21.424 | 24.599 (bool 19.404 / int 3.898 / string 929 / JSON 184 / float 184) | found |
| `true` bool varsayılanlar | 1.237 | 1.614 | found |
| Stable-ID tablosu | `long[39141]`, 21.380 giriş | `long[47772]`, 24.609 giriş | found |
| Yalnızca-varsayılan / yalnızca-Stable-ID id'ler | 70 / 26 | 0 / 10 | found |
| Unit dağılımı (SESSIONLESS / SESSIONBASED / GROUP) | 564 / 20.781 / 35 | 671 / 23.905 / 33 | found |
| `params_map_v4_u*` dosyaları | `u1`, `u2`, `u4`, `u6` | + `u12` (GUEST_ID, 11 giriş); giriş sayıları 684 / 23.988 / 79 / 33 | found |
| GROUP id'leri | 23397, 26269, 26270 dahil | o üçü kalktı; 46220 eklendi; 35211'in varsayılanı yok | found |
| 32276'nın Android varsayılanı | `info_card, list_card` (bu rapor) | `info_card, list_card, choices, confirmation` | found |
| Debug varsayılanı farklı olan descriptor'lar | 482 bool descriptor'ın 182'si | tüm descriptor tiplerinde 1.108 (hâlâ hiç okunmaz) | found |
| `MetaConfigFetchMutation` root field | `xwa2_mobile_config_fetch` | `X/HB8` içinde `xwa_wa_meta_config_fetch` (doc_id değişmedi); eski string yok | found |
| MobileConfig fetch yolları | yalnızca `MetaConfigFetchMutation` (bu rapor) | + `GuestMetaConfigFetchMutation`, `MobileConfigFetchQuery` (`fetchErlangConfigs`), `MobileConfigConsistencyLoggingQuery`, QE-info fetch'i | found |
| Koordinatör seçeneği 36185 | değer 2 offline resume'u bekler | 2, 3, 5 değerleri bekler | found |
| Gözlemci arayüzü | 3 callback, 46 implementer | 4 callback, 76 implementer | found |
| `bugbash` deep link | `min_app_version`, `ready_to_test_time` | `min_versions` JSON; düz `whatsapp://bugbash` host'u | found |
| En çok okunan id'ler | 20548 (511 nokta) | sayılar yeniden üretilemiyor; en yüksek sayı 29 | found |

### 15.2 Id eşlemesi (consumer)

| Rol | 2.26.41.6 | 2.27.2.2 |
|-----|-----------|----------|
| Okuyucu taban / ana store / pre-chatd / özel | `C00D` / `C08J` / `C0D9` / `C0ER` | `X/07T` / `X/07U` (Business `X/07H`) / `X/0CI` / `X/0Dh` |
| Okuma seçenekleri | `C00F` | `X/09y` |
| Descriptor'lar bool / int / string / JSON / float | `C054909t` / `C055109v` / `C055009u` / `C055209w` / `C1OT` | `X/09d` / `X/09f` / `X/09e` / `X/09g` / `X/1Ek` |
| Sync yöneticisi, istek, yanıt | `C0D2`, `C27646BzW`, `C28894Cgv` | `X/0CC`, `X/NZx`, `X/OYK` |
| Fetch tetikleyicisi, push handler'ı | `RunnableC48591z1`, `C1S0` | `X/2Ha`, `X/18M` (Business `X/17x`) |
| Grup yöneticisi, geçit | `C41861nA`, `C502324k` | `X/21R`, `X/3x2` |
| Stable-ID tablosu, MobileConfig factory | `C06510El`, `C053409d` | `X/0E0`, `X/08h` |
| MEX fetcher, koordinatör | `CQN` + `C29448CqB`, `C41251mA` | `X/1qN` (+ `X/HB8`, `X/Ok0`), `X/1qK` |
| Exposure WAM event'i, exposure yöneticisi | `C44051qo`, `C42831om` | `X/28u`, `X/23P` |
| Gözlemci arayüzü, PQ gözlemcisi | `C0NE`, `CY8` | `X/0Hj`, `X/EfM` |
| Offline-AB ataması, user-info map'i | 7.1'de adlandırılmadı | `X/Nta`, `X/NZZ` |

Yeniden çözülmedi: `C054709r`, `C34081Wt` / `C34091Wu`, `C06460Eg`, `C053809h` (kısmen: override'lar `X/08h` / `X/095` / `X/091` içinde), `BxP`, `C27952CBv`, `C24976ApB`, `C27629BzE`, `C60839RQl`, `ON0` / `ON1` / `C53973OMy`, `C44707Jfc` / `C43414Iwr` / `K49` (pre-chatd; istek `X/O52`), `HandlerThreadC12340b0` (login ayrıştırması `X/0fh`), `N3E` / `AbstractC24817AmY` (params-map yükleyicisi; unit adları `X/08h` içinde, asset yolu `X/WIR` içinde).

### 15.3 Yeniden okunduğunda değişmeyenler (found)

İstek biçimi (`protocol`, `hash`, `refresh_id`, tip 220, 32.000 ms), yanıt öznitelik adları, 86.400 s varsayılan ve 600.000 ms alt sınır, hata kodları 207 / 304 / 400-503, hashed refresh'te `ab-props-backup`, `ab_props:sys:*` key'leri, `abprops` push child'ı (stanza tag `0xeb`), tipli store ayrıştırması, ilk erişimde sabitleme seçenekleri, debug-varsayılanı-ölü-veridir sonucu, doc_id **28207206725568030**, WAM event 5504 ve attribute 4473, flag'ler 3664 / 6084 / 16206 / 18205 / 24317 / 31830 / 21198, bölüm 8'de anılan tüm id'ler (varsayılanlar ve tipler).

---

## 16. Unknown'lar

| Konu | Neden |
|------|-------|
| Flag semantiği | ad yok; semantik yalnızca bir çağrı noktası veya başka bir raporun çözdüğü yerlerde |
| Sunucu tarafı atama | hedefleme, rollout yüzdeleri, deney tanımları istemcide yok |
| `abprops` push child'ının parent stanza'sı | handler mesaj kodu 235 altında kayıtlı (2.27.2.2: `X/18M` içinde stanza tag `0xeb`); `ib` inferred |
| Login `abprops` ile tetikleyicinin sürüm argümanı arasındaki bağlantı | tetikleyici bir `Integer` alır; login ayrıştırması bir `AtomicReference` set eder; bağlantı inferred |
| Release build'lerde MobileConfig `mc_overrides.json` | tablo kodu mevcut ve okuma tarafı ona önce başvurur (2.27.2.2, 7.2); dosya paketlenmez ve Java writer'ı yoktur; kimin oluşturabileceği unknown |
| `override-abprops` geçidi ve uygulama yolu | `abprop_override_not_allowed` nedeni mevcut; bir prop store'una yazan bir writer bulunamadı |
| `device_exp_id` türetmesi, `config_expo_key` biçimi | izlenmedi |
| Stable-ID bit 0-15, `u4` unit girişleri, `int1 >> 16` | anlamı çözülmedi |
| Prefs `31165`, `32010`, flag `35778`, `36185` değer başına anlam (2.27.2.2: 1-5 değerleri `X/2Ha` / `X/1qK` içinde dallanır), constructor id'leri 42418 / 42419 / 43759 / 42714 / 46322 / 46642 | kısmen okundu (koordinatör, `X/07T` constructor'ı) |
| MobileConfig altında yalnızca varsayılanı olan 70 id'nin davranışı | tipli lambda sıfır değerler döndürür (found); özellikler üzerindeki etki izlenmedi. 2.27.2.2: geçersiz, 0 yalnızca-varsayılan id; 10 yalnızca-Stable-ID id'nin varsayılanı yok ve izlenmedi |
| Sunucu tarafı delta semantiği | bir delta'nın hangi props'u taşıdığı |
| MetaConfigFetchMutation root field'ının yeniden adlandırılıp adlandırılmadığı veya 2.26.41.6 adının yanlış olup olmadığı | `xwa2_mobile_config_fetch` 2.27.2.2'de yok; karşılaştırılacak eski ağaç yok |
| `GuestMetaConfigFetchMutation`, `MetaConfigNameFetchMutation`, `PrivateABExpFetcher` evrenleri, `ab_props:hash_v2` amacı | string'ler ve alanlar okundu, davranış izlenmedi |
| Gerçek trafik ve canlı sunulan değerler | yalnızca statik analiz |
