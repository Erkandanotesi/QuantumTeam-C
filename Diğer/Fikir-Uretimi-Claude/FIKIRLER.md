# Quantum için Yeni Fikirler: 4 Soruluk Filtreden Geçenler

> Kaynak: `Teknofest-Projeler/` (361 proje, 23 transkript, analiz raporu) + `Fikir-Tartisma` (V1: ZırhZK) + `Fikir-Tartisma-V2` (AdilSıra, Sıfırİz).
> Ekip varsayımı: 5 kişi (Kaptan: ZK, 1 siber güvenlik, 3 yazılım/mobil/ürün), 4–6 ay.

---

## 0. Önce kural: "Zincir gerçekten gerekli mi?" sorusunu nasıl cevapladım

Gemini'nin turlarında görülen sorun şu: her fikre "değiştirilemez kayıt" diye blokzincir ekleniyor, karşı taraf da haklı olarak "RFC 3161 zaman damgası / CT log yeter" diyor. Sonra fikir jargonla kurtarılmaya çalışılıyor.

**Sadece kayıt tutmak (log) zincir için yeterli bir gerekçe değil.** Bir fikir ancak şu üç koşulun **hepsini** sağlarsa zincir testini geçiyor:

| # | Koşul | Soru |
|---|---|---|
| Z1 | **Birden fazla yazan taraf var** | Ortak kayda veri yazan, birbirine güvenmeyen en az 2–3 taraf var mı? |
| Z2 | **Tarafsız bir işletmeci yok** | İşletmeci olabilecek her aday (şirket, kurum, devlet) aynı zamanda rakip ya da anlaşmazlığın tarafı mı? |
| Z3 | **Kuralları otomatik işleten bir durum makinesi gerekiyor** | Kapasite, tekillik, envanter denkliği ya da iki tarafın imzası gibi, kimsenin tek başına esnetememesi gereken kurallar var mı? |

Ayrıca Türkiye'ye özgü iki eleme kuralım var: **Zincirde para yok** (TCMB 2021 kripto ile ödeme yasağı ve Finansal Teknolojiler kategorisiyle çakışmamak için) ve **zincirde kişisel veri yok** (KVKK).

Türkiye'de e-Devlet, KKB, BKM, TRAMER, HKS, İYS gibi güçlü merkezi sistemler var. Bu yüzden günlük hayat fikirlerinin çoğu Z2'de eleniyor. Geriye kalanların ortak özelliği şu: **işletmeci olabilecek herkes aynı zamanda rakip.**

---

## 1. Kısa sonuç tablosu

| Fikir | 1. Günlük hayat | 2. Zincir gerekli mi | 3. Özgünlük | 4. Uygulanabilirlik | Öneri |
|---|---|---|---|---|---|
| **A. Ortak Emanet Ağı** (rakip kargo firmaları için tarafsız teslim dolabı) | ✅ Güçlü | ✅ Orta-Güçlü | ✅ Yüksek | ✅ Yüksek (donanım demosu) | **1. tercih** |
| **B. MaaşAyna** (kimliği gizli ama doğrulanmış maaş ve zam endeksi) | ✅ Güçlü | ⚠️ Orta | ✅ Yüksek | ⚠️ Orta (zkTLS riski) | **2. tercih**, ZK derinliği en yüksek fikir |
| **C. Kurban Hisse Defteri** (vakıflar arası hisse tekilliği) | ⚠️ Yılda bir | ✅ Güçlü | ✅ Çok yüksek | ✅ Yüksek | Joker |
| **D. Barınak Kara Kutusu** (7527 sonrası barınak envanter denkliği) | ⚠️ Orta | ✅ Orta-Güçlü | ✅ Çok yüksek | ✅ Yüksek | Siyasi riski yüksek |

Gemini'nin iki fikri aynı filtreden geçince:

| Fikir | 1 | 2 | 3 | 4 | Not |
|---|---|---|---|---|---|
| ZırhZK (V1) | ❌ | ✅ | ✅ | ⚠️ | Sadece Web3 protokollerine hitap ediyor. CryptoTEK'in 2026'da 30. olmasının sebebi de buydu. |
| Sıfırİz (V2) | ✅ | ⚠️ | ⚠️ | ❌ | NullID (2026) ve World ID'ye yakın. Meta/TikTok/Discord'un entegre olmasını gerektiriyor. Çapraz platform kara liste ve "komite" hukuken çok zor. |

---

## A. Ortak Emanet Ağı: Rakip kargo firmaları için tarafsız teslim dolabı

**30 saniyelik anlatım:**
> "Kargonuz geldi, evde yoktunuz, şubeye döndü." Aynı metro istasyonunda HepsiMat, Trendyol dolabı ve PTT Kargomat yan yana duruyor ve her biri sadece kendi firmasına hizmet veriyor. Ortak Emanet ile mahalle bakkalının, apartmanın ya da belediyenin tek bir dolabını **bütün kargo firmaları** kullanıyor. Kurye sizin adınızı ve telefonunuzu hiç görmüyor. Dolabı telefonunuzdaki tek kullanımlık kanıtla açıyorsunuz.

### Nasıl çalışır
1. **Dolap sahibi (bakkal, site, belediye):** Dolabını ağa kaydeder. Gelir, kullanım başına tahakkuk eder.
2. **Kargo firması:** Bölme rezerve eder. Zincirdeki kural bir bölmenin aynı anda iki firmaya verilmesini engeller.
3. **Teslim zinciri:** Kurye ile dolap arasındaki teslimi ve dolap ile alıcı arasındaki teslimi iki taraf da imzalar. "Teslim ettim / almadım" tartışmasında hiçbir firmanın kendi veritabanına güvenmek gerekmez.
4. **Alıcı mahremiyeti:** Kurye ve dolap sahibi alıcının adını, telefonunu ya da adresini görmez. Alıcı, siparişe bağlı bir kimlik bilgisiyle ZK kanıtı üretir ve bölmeyi açar.
5. **Zaman aşımı:** Gönderi 3 gün içinde alınmazsa iade durumu otomatik açılır.
6. **Ödeme:** Para zincirde dolaşmaz. Aylık TL mutabakatı bankadan yapılır, zincirdeki kullanım kaydı yalnızca fatura dayanağıdır. Firmaların hacimleri birbirinden gizli kalır ve mutabakat ZK toplam kanıtıyla yapılır.

### 4 soru
1. **Günlük hayatta kullanılır mı? Evet.** E-ticaret kentte günlük bir alışkanlık. "Şubeye döndü" ve "kurye numaramı alıp mesaj attı" şikâyetleri yaygın, ikincisi özellikle kadın kullanıcılar için gerçek bir güvenlik sorunu.
2. **Zincir gerekli mi? Orta-Güçlü.**
   - Z1: Rakip kargo firmaları, binlerce küçük dolap sahibi ve alıcı aynı kayda yazıyor.
   - Z2: Tarafsız işletmeci adayı yok. PTT de bir kargo firması. Dolap ağını işleten bağımsız bir şirket ise bütün firmaların hacim ve müşteri verisini görür ve kapı bekçisine dönüşür. Nitekim her büyük oyuncu kendi dolabını kurdu, çünkü rakibin ağına veri vermek istemiyor.
   - Z3: Bölme rezervasyonunda çifte kullanım olmamalı, teslim iki imza olmadan tamamlanmamalı, zaman aşımında iade ve dolap sahibinin tahakkuku otomatik işlemeli.
   - **En güçlü itiraz:** "Bankaların BKM'yi kurduğu gibi kargo firmaları da ortak bir şirket kurar." Cevap: Bu da mümkün, ama ortaklık sözleşmesi, regülasyon ve tek bir operatör gerektiriyor. Zincir aynı ortak altyapıyı kimsenin sahibi olmadığı bir yapıyla sunuyor. Bu itirazı jüriye kendimiz açıkça söylemeliyiz.
3. **Özgün mü? Evet.** 361 projede son kilometre ya da paylaşımlı dolap fikri yok. Lojistik projeleri (6 finalist, 0 ödül) hep "ürün izleme" yaptı. Bu fikir izleme değil, rakiplerin ortak kullandığı bir altyapı.
4. **Uygulanabilir mi? Evet.** ESP32, selenoid kilit ve NFC ile 2–4 bölmeli fiziksel bir dolap prototipi yapılabilir. Quantum'un 2025 ve 2026'daki iki kürsüsünde de stantta çalışan donanım vardı. Akıllı sözleşme basit. ZK tarafında kaptan alıcı kimlik bilgisi devresini ve toplam mutabakat kanıtını üstlenir.

### Stant demosu
Fiziksel dolap, iki "rakip" kargo uygulaması (A Kargo ve B Kargo), bakkal paneli ve alıcı uygulaması. İki firma aynı dolabı kullanır, ikisi de birbirinin verisini göremez. Kurye ekranında alıcı bilgisi yok, alıcı telefonu dokundurup bölmeyi açıyor. Tümü tek komutla, internetsiz çalışır.

### Ekip
Kaptan: alıcı kimlik bilgisi ve mutabakat ZK devreleri. Siber güvenlik: kilit/NFC saldırıları ve kurye–dolap sahibi işbirliği senaryoları. Yazılım 1: sözleşmeler. Yazılım 2: donanım ve gömülü yazılım. Yazılım 3: üç mobil/web arayüzü ve iş modeli.

---

## B. MaaşAyna: Kimliği gizli ama doğrulanmış maaş ve zam endeksi

**30 saniyelik anlatım:**
> Yüksek enflasyonda her altı ayda bir zam pazarlığı yapıyorsunuz ama elinizde hiç veri yok. "Şirketimde ortalama zam ne kadar oldu, sektörün gerisinde miyim?" sorusunun cevabını bilmiyorsunuz. MaaşAyna'da e-Devlet'teki SGK hizmet dökümünüzden maaşınızı **adınız görünmeden** kanıtlıyorsunuz. Kimse sahte veri giremiyor, kimse veriyi silemiyor, kimse sizi tanıyamıyor.

### Nasıl çalışır
1. Kullanıcı e-Devlet'e **kendi tarayıcısında** girer. **zkTLS** (TLSNotary veya Reclaim türü) ile "SGK Tescil ve Hizmet Dökümü" sayfasındaki son 12 ayın Prime Esas Kazanç (PEK), prim günü ve işyeri bilgisini kanıtlar. TC kimlik numarası ve ad kanıta dahil edilmez.
2. **ZK devresi** şunları üretir:
   - Maaş kovası
   - 6 aylık zam oranı
   - İşyeri kimliğinin hash'i, ya da sektör ve il bilgisi
   - Bir **tekillik kodu (nullifier):** Aynı kişi aynı işyeri ve dönem için ikinci kez veri giremez.
3. Zincirde yalnızca kanıt doğrulaması, tekillik kodları ve kovalar tutulur. Bir işyerinde **en az 10 katkı** olmadan o işyerinin verisi gösterilmez (k-anonimlik).
4. Örnek çıktı: "X şirketinde son 6 ayda medyan zam %38, aynı dönemde enflasyon %45." PEK'in asgari ücrete yığılması da eksik bildirim için bir uyarı işareti olarak gösterilebilir.

### 4 soru
1. **Günlük hayatta kullanılır mı? Evet.** Kayıtlı çalışan herkesi ilgilendiriyor. Ocak ve temmuz zam dönemlerinde gündemin ilk maddesi. Ek kanca: AB Ücret Şeffaflığı Direktifi (2023/970) Haziran 2026'dan itibaren AB'de geçerli, bu da AB ile çalışan Türk şirketleri için uyum gerekçesi sunuyor.
2. **Zincir gerekli mi? Orta.** Bunu dürüstçe söylemek gerek.
   - Z1: Binlerce anonim kullanıcı veri yazıyor.
   - Z2: Bir maaş platformunun çıkar çatışması var. İşverenler reklam ve işveren markası için para ödüyor, Glassdoor'a yöneltilen eleştiri de buydu. Bağımsız bir dernek ise hukuki baskıyla kayıt **kabul etmeyebilir**. Böyle bir sansürü dışarıdan tespit etmek mümkün değil.
   - Z3: Tekillik kuralı ve k-anonimlik eşiği sözleşmede yazılı. Herkes istatistiği zincirden yeniden hesaplayabilir.
   - **En güçlü itiraz:** "Bir vakıf kanıtları doğrular ve GitHub'da yayınlar." Bu, sansürü ve gizli eklemeyi kısmen önler, ama girişteki sansürü önleyemez. Sonuç: zincir burada **zorunlu değil, en sağlam seçenek**. Filtreniz en katı haliyle uygulanırsa bu fikir sınırda kalır.
3. **Özgün mü? Evet.** 361 projede maaş ya da emek konulu proje yok. Dünyada zkEmail ile anonim çalışan forumları var (Nozee gibi), ama e-Devlet ve SGK verisiyle zkTLS kullanımı yeni.
4. **Uygulanabilir mi? Orta.** Riskler:
   - e-Devlet'in TLS sürümü ve sayfa boyutu zkTLS'nin performansını belirler.
   - PEK tavanı en yüksek gelirlileri kesiyor.
   - Elden ödenen maaşlar sistemde görünmez.
   - Stantta internet olmayabilir. Çözüm: önceden üretilmiş gerçek kanıtları canlı doğrulamak, internet varsa canlı kanıt da üretmek.
   - **İlk iş:** 2 haftalık bir teknik doğrulama yapın. zkTLS ile e-Devlet'ten tek bir PEK satırı kanıtlanabiliyor mu? Kanıtlanamıyorsa bu fikri bırakın.

### Aynı altyapıyla genişleme
- **Ev Karnesi:** e-Devlet adres kaydı ile kiracılığı kanıtlayıp "depozito iade edildi mi?" gibi yapılandırılmış ev sahibi değerlendirmeleri.
- **Doktor yorumu:** e-Nabız ile muayene olduğunu kanıtlayıp doktor değerlendirmesi.

İkisi de aynı ZK motorunu kullanır. Yasal kaldırma kararı geldiğinde içerik silinir, zincirde yalnızca "X sayılı kararla kaldırıldı" izi kalır. Yani silme mümkün, ama **gizli silme** mümkün değil.

---

## C. Kurban Hisse Defteri: Vakıflar arası hisse tekilliği

**30 saniyelik anlatım:**
> Vekâletle kurban bağışlıyorsunuz. Hayvanınız gerçekten kesildi mi, bir büyükbaş 7'den fazla kişiye satıldı mı, size gönderilen video başka bir bağışçıya da gönderildi mi, bilemiyorsunuz. Kurban Hisse Defteri'nde hiçbir hayvan 8. hisseye satılamıyor, aynı video iki kez kullanılamıyor. Bunu rakip vakıfların hepsini birlikte denetleyen ortak bir kural sağlıyor.

### Nasıl çalışır
- Her hayvanın bir küpe numarası olur. Yurt içinde TÜRKVET küpesi, yurt dışında vakfın NFC küpesi ve fotoğrafı kullanılır. Kapasite büyükbaş için 7, küçükbaş için 1 hissedir.
- Bağışçının hissesi zincirde hayvana bağlanır. 8. hisseyi sözleşme **reddeder**. Bütün vakıflar aynı kaydı kullandığı için bir hayvan iki ayrı vakıfta da satılamaz.
- Kesim kaydını veteriner ya da gözlemci imzalar. Videonun hash'i ve **algısal hash'i** (pHash) zincire yazılır. Aynı video farklı bir hayvanda veya farklı bir vakıfta kullanılırsa sistem otomatik uyarı verir.
- Bağışçı kendi hissesini kimliğini açmadan görür. Vakıfların bağışçı listeleri birbirinden gizli kalır.
- Ödeme bankadan TL olarak yapılır. Zincirde para yoktur.

### 4 soru
1. **Günlük hayatta kullanılır mı? Kısmen.** Kurban yılda bir kez, adak ve akika yıl boyunca. Kullanan kişi sayısı çok, ama kullanım sıklığı düşük. Filtreniz "her gün" anlamına geliyorsa bu fikir sınırda.
2. **Zincir gerekli mi? Güçlü.** Dört fikir içinde en net olanı.
   - Z1: Rakip vakıflar ve veterinerler kayda yazıyor.
   - Z2: Tarafsız bir aday yok. Diyanet ve TDV da kurban bağışı toplayan taraflar. Afrika'daki kesimlere Türk devletinin sistemleri ulaşmıyor.
   - Z3: "Hayvan başına en fazla 7 hisse" kuralı, rakiplerin hepsini aynı anda bağlayan bir kural.
3. **Özgün mü? Çok.** Ne arşivde ne de bilinen Web3 projeleri arasında benzeri var.
4. **Uygulanabilir mi? Evet.** Sözleşme basit. Mobil uygulama ve pHash tekrar tespiti 4 ayda rahatça yapılır.
   - Risk 1: Bağış teması kürsü oranı en düşük kategori (%7).
   - Risk 2: Vakıfların katılması gerekiyor. "Doğrulanmış Kurban" rozeti dürüst vakıflar için bir pazarlama avantajı olabilir.
   - Risk 3: ZK tarafı hafif kalıyor, kaptanın uzmanlığı yeterince kullanılmıyor.

---

## D. Barınak Kara Kutusu: Sahipsiz köpek envanter denkliği

> **Önemli düzeltme:** 2 Ağustos 2024 tarihli 7527 sayılı kanunla köpeklerin "alındığı yere geri bırakılması" kuralı **kaldırıldı**. Toplanan köpekler artık sahiplendirilinceye kadar barınakta kalıyor. Fikir bu yeni duruma göre kuruldu.

**30 saniyelik anlatım:**
> Mahallenizdeki köpek toplandı. Nerede, yaşıyor mu, sahiplenebilir misiniz? Hayvanseverler "barınaklarda köpekler kayboluyor" diyor, belediyeler "her şey kayıtlı" diyor. Kimse kimseye inanmıyor. Barınak Kara Kutusu'nda her barınağın envanteri herkesin doğrulayabileceği şekilde **tutmak zorunda**: giren hayvan sayısı, çıkanlar ile mevcut hayvanların toplamına eşit olmalı.

### Nasıl çalışır
- Çip numarasına bağlı olaylar kaydedilir: toplandı, kısırlaştırıldı, aşılandı, transfer edildi, sahiplendirildi, öldü.
- **Kurallar:**
  - Her çıkışın imzalı bir nedeni olmak zorunda.
  - Ötanazi, yasal gerekçe kodu ve iki imza (veteriner ile ikinci bir veteriner veya STK) olmadan kaydedilemez.
  - Barınaklar arası transfer iki tarafın imzası olmadan tamamlanmaz. Böylece bir köpek "yolda kaybolamaz".
- **ZK:** Belediye istatistikleri kanıtlı olarak yayımlanır. Sahiplenen kişinin kimliği ve tıbbi ayrıntılar gizli kalır.

### 4 soru
1. **Günlük hayatta kullanılır mı? Orta.** Konu kamuoyunun en sıcak tartışmalarından biri. Ama köpekler sokaktan alındığı için günlük temas azaldı.
2. **Zincir gerekli mi? Orta-Güçlü.**
   - Z1: Farklı partilerden belediyeler, veterinerler, bakanlık ve STK'lar kayda yazıyor.
   - Z2: Merkezi yönetim tartışmanın taraflarından biri. İtiraz olarak "PETVET'e bir denetim modülü eklenir" denebilir.
   - Z3: Envanter denkliği ve iki imza kuralı.
3. **Özgün mü? Çok.** Arşivde hayvanlarla ilgili hiçbir proje yok.
4. **Uygulanabilir mi? Evet.** Teknik olarak kolay. Ancak **siyasi risk yüksek**: kanun Anayasa Mahkemesi'ne kadar gitti. Jüri önünde anlatım "her iki tarafın da istediği şeffaflık" diye tamamen tarafsız kurulmalı.

---

## 2. Elenen cazip fikirler: neden elendiler?

| Fikir | Elendiği soru | Gerekçe |
|---|---|---|
| "Anne ben, telefonum bozuldu" dolandırıcılığına karşı aile doğrulaması | 2 | Anahtarlar cihazda tutulur, uçtan uca çözülür. Zincire gerek yok. |
| Apartman aidat şeffaflığı | 2 | Yönetici tek yazar. Apsiyon gibi bir SaaS yeterli. |
| Çiftçi ile tüketici arasındaki fiyat farkı (hal) | 2 | HKS künye sistemi zaten merkezi olarak var. |
| "Teslim edildi ama gelmedi" kargo sorunu | 2 | Teslimat kodu (OTP) çözüyor. Fikir A farklı bir problemi ele alıyor. |
| Sahte indirim kanıtı | 2, 3 | Zaman damgası ve fiyat takip siteleri yeterli. Chain Prices (2024) benzerini yaptı. |
| İkinci el araç kilometre geçmişi | 2, 3 | TRAMER var. OtoSicil (2026) benzerini yaptı. |
| Okul, kreş ya da TOKİ kurası | 2 | Listenin hash'i Resmî Gazete'de yayımlanır ve drand kullanılırsa yeterli. |
| Altın günü / kabul günü | Hukuk | Para içeriyor. TCMB yasağına ve Fintech kategorisine takılıyor. |
| Askıda ekmek | 2 | İşletme tek yazar. Ekmeğin verildiği kanıtlanamıyor (garbage-in). |
| Deprem için beton numune takibi | 2 | Bakanlık sistemi ve çipli numune zaten var. Garbage-in sorunu. |
| Elektrikli araç şarj roaming'i | 2 | Roaming hub'ları ve OCPI ile merkezi çözüm mevcut. |
| Afette enkaz talebi koordinasyonu | 1 | Günlük değil. afetharita merkezi bir yapıyla çalıştı. |
| VAR ses kayıtlarının bütünlüğü | 2 | RFC 3161 zaman damgası ve hash zinciri yeterli. Konu da siyasi. |

---

## 3. Önerilen sonraki adım

1. **Bu hafta:** A ile B arasında seçim yapın. Donanımlı stant demosu ve daha sağlam bir zincir gerekçesi istiyorsanız **A**. ZK kaptanının uzmanlığını en çok kullanan ve "vay" etkisi en yüksek fikri istiyorsanız **B**.
2. **B seçilirse:** Önce 2 haftalık zkTLS teknik doğrulamasını yapın (e-Devlet'ten tek bir PEK satırı kanıtlanabiliyor mu?). Sonuç olumsuzsa A'ya geçin.
3. Seçilen fikri V2 protokolündeki red-team ajanına verin. Ama ona bu dosyadaki Z1–Z3 testini de verin. Böylece itirazlar "CT log yeter" gibi kalıp cevaplarla değil, somut kriterlerle yapılır.
