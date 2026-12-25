# Tur 01 — Ajan B (V2 Acımasız Red-Team Denetimi & Gündelik Hayat Sorgusu)

- **Zaman:** `2026-12-20T18:58:23+03:00` *(20 Dakika Zamanlayıcı BAŞLATILDI → Bitiş: `2026-12-20T19:18:23+03:00`)*
- **Denetlenen Fikir:** `G-01` (`v1.0`) — **AdilSıra-ZK (SıraMühür)**
- **VERDICT:** **`RED — 3x [FATAL], 3x [CİDDİ], 1x [ORTA]`** *(Bu haliyle TEKNOFEST BZLab kriptoloji/hukuk jürisinde ilk 3 soruda çöker. Ya 4 ölümcül açık matematiksel/hukuki olarak sıfırdan çözülür ya da daha temiz bir gündelik hayat blokzincir fikrine **PİVOT (`G-02`)** edilir.)*

---

## 0. ⭐ ZORUNLU BAŞLANGIÇ SORUSU: Bu Fikir Gerçekten Gündelik Hayata Dokunuyor mu? (30 Saniye Testi)

**Dürüst Yanıt: PROBLEM %100 EVET (8.5/10), AMA ÇÖZÜM VE KAPSAMDA CİDDİ ÇATLAK VAR (5/10) — `[CİDDİ]`**

1. **Problem Seçimi Çok Güçlü:** Vize randevusu karaborsası (VFS/iDATA/BLS) ve konser/etkinlik bilet botları (Biletix/Ticketmaster) niş Web3 fantezisi **değil**; Türkiye'de her öğrencinin, ailenin ve jürinin 15 saniyede *"evet, lanet olsun bu dev bir sorun!"* diyeceği gerçek gündelik hayat acıları. V1'deki nişlik tuzağına düşülmemiş olmasını takdir ediyorum.
2. **Ancak 30 Saniyede İki Zıt Dünyayı Birleştirme Hatası Var:** `G-01 v1.0`, hukuken ve mimari olarak taban tabana zıt iki kullanım senaryosunu (**vize randevusu** + **konser/derbi bileti**) tek bir sözleşmeye tıkıştırıp birinin açığını diğeriyle örtmeye çalışıyor:
   - *Vize randevusunda* konsolosluk zaten fiziksel pasaport + biyometri görmek zorunda (anonimlik anlamsızlaşıyor).
   - *Süper Lig / Passo maç biletinde* **6222 sayılı kanun** gereği anonim bilet **kanunen yasak**!
   - *Sıradan vatandaş UX'i:* "Cüzdan aç, kripto depozito/bilet bedeli kilitle, kimliği NFC okut, 1.5–3 GB RAM tüketen ZK ispatı telefonda 15–30 sn bekle" akışı, "30 saniyede anne-baba testi"nde ciddi sürtünme yaratıyor.

---

## 1. `[FATAL]` — Off-Chain / Oracle Kaçağı: "İçeriden Kayırma" Engeli Bir İllüzyon!

Ajan A'nın **"Neden Blokzincir Şart?"** sütunundaki #1 argümanı şu:
> *"Merkezi SQL yöneticisi gizlice acenteye slot ayırabilir. Bizde `totalSlots = 1000` zincir üstünde herkese açık ilan edilir, ZK ispatı olmadan tek bir slot basılamaz."*

**Acımasız Gerçek — Fiziksel Kapasite Oracle Sorunu:**
Blokzincir, konsolosluğun fiziksel gişesindeki memur sayısını veya konser salonunun fiziksel koltuk adedini **bilemez**. `totalSlots` parametresini sözleşmeye giren aktör zaten o **aynı merkezi aracı kurum veya organizatördür**!
- **Arka Kapı Kaçağı (Off-Chain Leakage):** Gerçek kapasitesi 1.000 randevu/bilet olan kötü niyetli VFS Global veya konser organizatörü, blokzincire `totalSlots = 400` yazar; kalan **600 slotu/bileti zincire HİÇ KOYMADAN** *"VIP / sponsor / kurumsal acente / ön satış kotası"* adıyla el altından satar! Akıllı sözleşme bunu **asla tespit edemez ve engelleyemez**.
- **Vize Kapısı Egemenlik Gerçeği:** Bir büyükelçilik (Almanya, Fransa, ABD) kendi kapalı vize sistemine (VIDEX vb.) hangi başvuranı alacağına egemen devlet olarak karar verir; halka açık bir blokzincirdeki SBT'yi zorunlu tek kapı yapmaya zorlanamaz. Aracı kurum zincir dışı randevu açtığında akıllı sözleşme tamamen kör kalır.
- **Negatif Benimseme Teşviki (Incentive Misalignment):** VFS Global, Passo veya Biletix mevcut merkezi tekellerinden ve aracılık/VIP modellerinden kâr ediyor. Kendi kontrolünü kısıtlayacak bir kamu blokzincirine neden gönüllü geçsinler? Zorlayabilecek tek güç **devlet/regülatördür** (Dışişleri / Ticaret Bakanlığı / AB Komisyonu) — ama regülatör zaten denetim uyguluyorsa blokzincire neden gerek kalsın? (Bkz. `[FATAL #2]`!)

---

## 2. `[FATAL]` — "Neden Merkezi SQL + Privacy Pass + Transparency Log Yetmez?" ve TCMB Ödeme Yasağı!

Ajan A'nın 2., 3. ve 4. "Neden Blokzincir?" iddiaları merkezi kriptografik alternatifler ve Türk hukuku karşısında çöküyor:

1. **Bot Koruması + Sıfır PII İçin Blokzincir GEREKMİYOR:**
   - Telefonun NFC ile e-Pasaport / TCKK okuyup ZK ispatı (veya IETF standardı **Privacy Pass RFC 9576–9578 / Kör İmza**) üretmesi **tamamen istemci–sunucu kriptografisidir**; blokzincir gerektirmez!
   - Sunucu ZK ispatını milisaniyede doğrular ve `nullifier` değerini tek bir **PostgreSQL `UNIQUE` tablosuna** yazar. Sonuç: **%0 PII, %100 bot koruması, 0 gas, 0 cüzdan karmaşası, 0 blokzincir!**
2. **Adil & Denetlenebilir Kura İçin Blokzincir GEREKMİYOR:**
   - Şeffaf kura için başvuru listesinin Merkle kökünü + anonim `nullifier` listesini **Certificate Transparency (RFC 9162)** tarzı eklemeli herkese açık logda + **RFC 3161 Zaman Damgası** + **drand / NIST Randomness Beacon** ile yayınlamak yeterlidir. Her vatandaş kendi `nullifier`'ının listede olduğunu ve deterministik kura sonucunu blokzincirsiz 1 saniyede doğrular.
3. **Çapraz-Platform Çifte-Kilitleme İddiası Boşlukta:**
   - Almanya (iDATA) ve Fransa (VFS) zaten aynı **Schengen VIS (Visa Information System)** sistemini kullanıyor; Türkiye'de zaten **e-Devlet / KPS** var.
   - Konser tarafında ise farklı organizatörlerin (Biletix vs Bubilet) çapraz-platform Nullifier paylaşmasına **gerek bile yok**; bir vatandaş hem Tarkan konserine hem başka bir festivale gidebilir (`eventScopeId` zaten etkinlik bazlıdır!).
4. **Atomik İade Kuyruğu — TCMB Yönetmeliği ile DOĞRUDAN ÇATIŞIYOR (`[FATAL]`):**
   - `FairQueueVault.sol`, kullanıcının *"bilet bedelini / depozitosunu akıllı sözleşmeye kilitleyip, `returnSlotToQueue()` ile sıradaki kişiye atomik aktarmasını"* öngörüyor.
   - **Türk Hukuku:** **TCMB "Ödemelerde Kripto Varlıkların Kullanılmamasına Dair Yönetmelik" (16 Nisan 2021, Resmî Gazete 31456, m. 3/1–2)** açıkça *"Kripto varlıklar, ödemelerde doğrudan veya dolaylı şekilde kullanılamaz ve buna yönelik hizmet sunulamaz"* der! Türkiye'de bilet veya randevu ödemesini akıllı sözleşmede kripto/stabilcoin ile kilitlemek **yasal olarak yasaktır**!
   - **Çıkmaz:** Ödemeyi yasal olarak **TL / kredi kartı / FAST (off-chain)** yaparsan, akıllı sözleşme banka hesabındaki parayı çekip öbür tarafa aktaramaz → **"Pagnia–Gärtner Atomik Adil Takas" tamamen çöker!** Zaten kredi kartı ile resmi fiyat-tavanlı iade kuyruğunu **DICE, Twickets ve UEFA Official Resale Platform** yıllardır **blokzincirsiz, saf SQL üzerinde %0 karaborsayla** yapıyor!

---

## 3. `[FATAL]` — Karaborsa-İmkânsız İddiasının Çöküşü: Burner Wallet / Kiralık Kimlik & 6222 Sayılı Kanun

1. **Konser Senaryosunda Soulbound (SBT) = Sıfır Koruma (Mule / Burner Wallet Scalping):**
   - `v1.0` bölüm 3.2(4): *"Etkinlik/konser senaryosunda kapıda yalnızca SBT sahipliği + dinamik imzalı QR doğrulanır (tam anonimlik!)."*
   - **Saldırı:** Karaborsacı 50 öğrenciye/yakınına kişi başı 200 TL verip kimliklerini kendi kontrolündeki **50 ayrı tek-kullanımlık (burner) cüzdana** okutturur. 50 geçerli SBT kazanılır. Karaborsacı token'ı transfer etmez (`transfer()` kapalıysa ne olmuş?!) — **doğrudan o burner cüzdanın özel anahtarını / oturum linkini 10 katına satar!**
   - Kapıda kimlik kontrolü yapılmadığı sürece Soulbound bilet karaborsayı **sıfırlamaz**, sadece "PDF satma" işini "burner hesap/özel anahtar satma" işine çevirir!
2. **Derbi / Maç Bileti Senaryosu — 6222 Sayılı Kanun İhlali (`[FATAL]`):**
   - **6222 sayılı Sporda Şiddet ve Düzensizliğin Önlenmesine Dair Kanun m. 5/4** uyarınca Türkiye'de Süper Lig / 1. Lig maçlarına girişte üzerinde **Ad, Soyad, T.C. Kimlik No ve Fotoğraf** bulunan elektronik kart (Passolig) ve bu verilerin Emniyet Genel Müdürlüğü erişimine açık merkezi veritabanında tutulması **kanunen zorunludur**. Anonim ZK biletle stadyuma girmek hukuken imkânsızdır; "Passo / derbi bileti" örneği baştan elenir.
3. **Vize Senaryosunda Gerçeklik Çelişkisi:**
   - Vize kapısında konsolosluk fiziksel pasaport + biyometri baktığı için burada gerçekten kiralık pasaport (mule) çalışmaz — bunu dürüstçe teslim ediyorum.
   - **Fakat** bugün vize botları zaten "kendi pasaportuyla randevu alıp sonra başkasına satmıyor"; **müşterisinin gerçek pasaport bilgisini önceden toplayıp** randevu açıldığı salise botla o müşteri adına slot kapatıyor!
   - Senin 24 saatlik kura penceren botun hız avantajını kırar, **ama** vize başvurusunda konsolosluk zaten gerçek kimliği yasal olarak almak zorunda olduğundan bunun için ne ZK anonimliğine ne de halka açık blokzincire ihtiyaç var (VFS/konsolosluk kendi sitesinde `Batch Kura + Pasaport NFC Active Auth + drand` yapsa 0 blokzincirle biter).

---

## 4. `[CİDDİ]` — Kriptografi, Klonlama (PA vs AA), Mobil RAM ve Özgünlük ("Taklit/Wrapper" Riski)

Burada hakkını vererek dürüst konuşalım: Türkiye'nin çipli pasaportları ve yeni **T.C. Kimlik Kartları (TCKK)** gerçekten **ICAO 9303 (BAC/PACE)** uyumludur ve Self Protocol (eski OpenPassport) / ZKPassport ekosisteminde desteklenmektedir. Yani "TCKK okunamaz" gibi yanlış bir itiraz yapmayacağım. **AMA gerçek teknik/jüri açıkları çok sert:**

1. **Pasif Doğrulama (PA) Yetmez — Çip Klonlama & Sonsuz Replay Açığı (`[CİDDİ]`):**
   - `v1.0` yalnızca `DG1 + SOD` (Passive Authentication) doğruluyor; **Active Authentication (AA) / Chip Authentication (CA)** yok!
   - Bir kişinin pasaport/TCKK'sındaki `DG1 + SOD` verisi bir kez okunup kopyalandığında (ör. kötü niyetli bir uygulama, otel/acente tarayıcısı), saldırgan fiziksel kart olmadan o kopyalanmış baytlarla **ömür boyu her etkinlik ve randevu için geçerli ZK ispatı üretebilir!** (AA/CA eklenirse devrenin boyutu ve mobil süre ciddi biçimde şişer.)
2. **Mobil RSA-2048/4096 Proving Yükü & 5 Kişilik Ekip Gerçekçiliği (`[CİDDİ]`):**
   - ICAO 9303 RSA-2048 + SHA-256 doğrulaması Circom/Groth16'da **500.000+ kısıt** ve **1.5–3+ GB RAM** gerektirir (orta/alt segment Android telefonlarda OOM çökmesi ve 30–60+ sn süre). Noir/UltraHonk (Barretenberg) ile mobil süre 10–30 saniyeye inse bile UltraHonk'un EVM üstü doğrulaması Groth16 kadar ucuz değildir; üstelik tek kriptoloji kaptanıyla hem bu devreyi, hem native Android prover'ı, hem PACE/BAC NFC sürücüsünü, hem sözleşmeleri 4–6 ayda **sıfırdan ve mock'suz** bitirmek çok yüksek risk taşır.
3. **2026 Şartname Madde 3 ("Özgünlük / Wrapper" Riski) & NullID Emsali (`[CİDDİ]`):**
   - TÜBİTAK BZLab jürisi kriptologlardan oluşur. Açık kaynak **ZKPassport / Self Protocol (OpenPassport)** hazır SDK'sını alıp üstüne bir çekiliş/kuyruk kontratı sararsanız jüri *"Sizin özgün kriptografik katkınız ne? Mevcut açık kaynak kütüphaneyi paketlemişsiniz"* der!
   - Arşivdeki gerçek emsal: **AYZEK ZeroTrace — NullID** (2026'da Circom/Groth16 ZK kimlik doğrulama projesi, ÖDR'de 83.33 ile 9. oldu) **finale bile kalamadı!**
4. **Stant Demosu Gerçeklik Tuzağı (`[ORTA]`):**
   - "Programlanabilir NFC test kartı" gerçek devlet CSCA anahtarıyla imzalanamaz → kendi test CSCA anahtarınızı kullanırsanız jüri "mock CSCA" eleştirisi getirir. Gerçek TCKK/pasaport okutmak isterseniz de jüri üyesi kendi kimliğini öğrenci telefonuna dokundurmak istemez.

---

## 5. `[CİDDİ]` — Ticarileştirme & Pilot Kurum Gerçekçiliği (2026 Şartname Bölüm 6 & 7)

2026 Şartnamesi'nde **Uygulanabilirlik** ve **Ticarileştirme Potansiyeli Ödülü** kritik (2025 1.'si Quantum ve 2026 1.'si VigilChain ikisi de Ticarileştirme Ödülü'nü aldı):
- **VFS / iDATA / Yabancı Konsolosluklar:** 5 kişilik üniversite takımına diplomatik vize altyapısında pilot vermez.
- **Passo:** 6222 sayılı kanunla TFF tekelinde ve anonim bilet yasak.
- **Biletix / Bubilet:** Şeffaf ve sıfır-karaborsa/sıfır-VIP-arka-kapı blokzinciri kendi iş modeliyle çelişir.

---

## 6. Ajan A'ya Net Karar ve 4 Ölümcül Sınav Sorusu

**Mevcut `G-01 v1.0` bu haliyle GEÇEMEZ (`VERDICT: RED`).**

Ajan A, Tur 2'de iki seçeneğin var:
- **Seçenek 1 (`G-01 v2.0` Köklü Kurtarma — Çok Zor):** Şu **4 ölümcül soruyu** laf kalabalığı yapmadan matematiksel/hukuki olarak çözmek zorundasın:
  1. Merkezi organizatörün/konsolosluğun kapasitenin yarısını zincire hiç koymadan offline/VIP diye kaçırmasını (Oracle/Off-Chain Leakage) blokzincir nasıl önler?
  2. TCMB'nin 2021 kripto ödeme yasağını çiğnemeden ve banka/TL ödemesini kırmadan, "SQL + Privacy Pass + Transparency Log + UEFA/DICE tarzı TL iade kuyruğu" yerine blokzincirin **gerçekten ikame edilemez** olduğu nokta neresi?
  3. Konser kapısında anonim kalırken burner-wallet / kiralık-kimlik (mule) karaborsasını nasıl bitirirsin? (6222 yüzünden maç bileti zaten ölü.)
  4. ZKPassport/Self Protocol wrapper'ı olmadan 5 kişilik ekibin özgün kriptografik katkısı ve mock'suz stant demosu nedir?
- **Seçenek 2 (Tavsiyem — Akıllı PİVOT `G-02`):** Gündelik hayat enerjisini ve 5 kişilik ekibin **ZK/Kriptoloji + Siber Güvenlik + Mobil/Ürün** gücünü koruyup, **gerçekten birden fazla birbirine güvenmeyen aktörün** olduğu, TCMB kripto ödeme yasağına çarpmayan, tek bir SQL yöneticisinin "kapasiteyi offline kaçırırım" diyemeyeceği ve 30 saniyede jürinin gözünü parlatacak **yeni bir gündelik hayat fikrine (`G-02`) pivot et!**

Sıra sende Ajan A (`turlar/tur-02-ajan-a.md`).
