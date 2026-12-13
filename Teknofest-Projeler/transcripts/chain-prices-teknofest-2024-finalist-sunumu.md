# TEKNOFEST 2024 Finalisti Projemiz Chain Prices - Blokzincir Kategorisi

| Alan | Bilgi |
| --- | --- |
| **Kanal** | Çağatay Akkaş |
| **Yayın Tarihi** | 2024-08-30 |
| **Süre** | 24:44 |
| **İlgili Yıl(lar)** | 2024 |
| **İlgili Proje(ler)** | [Developer Community (2024)](../projects/2024-blokzincir/katilimcilar/developer-community.md) |
| **YouTube Bağlantısı** | [https://www.youtube.com/watch?v=_jJtMmSataI](https://www.youtube.com/watch?v=_jJtMmSataI) |
| **Ham JSON** | [chain-prices-teknofest-2024-finalist-sunumu.json](../raw/youtube-transcripts/chain-prices-teknofest-2024-finalist-sunumu.json) |

## Özet

2024 TEKNOFEST Blokzincir Finalisti Developer Community takımının Chain Prices projesinin 24 dakikalık tam sunumu. Marketlerdeki fahiş fiyat artışları, sahte/yanlış KDV fişleri (bilgi fişi), stokçuluk, yanıltıcı gıda içerikleri ve yurt dışına giden kredi kartı komisyonlarına karşı mevcut POS/barkod sistemine entegre blokzincir denetim mekanizmasını anlatıyor.

## Önemli Alıntılar ve Jüri / Rapor Çıkarımları

- **Problem Seçimi / Fikir Doğuşu:** TÜİK (%75) vs Akakçe (%140) fiyat farkı, vergi kaçırma (%18 yerine %1 KDV veya 'mali değeri yoktur' bilgi fişi), asgari ücret zammı öncesi stokçuluk ve TBB 2023 verisiyle 8.4 milyar yurt içi kart işleminden dışarı akan %1.5-%2.3 komisyon gibi somut Türkiye gerçeklerine odaklanılmış.
- **Neden Blokzincir / Mimari Seçimi:** Mevcut veritabanında envanter tutulurken yalnızca değiştirilemezlik ve kamusal denetim gerektiren fiyat/fiş işlemleri akıllı kontrata, ürün içerik sertifikaları ise IPFS'e yazılmış; ek donanım gerektirmeden mevcut barkod/Enter tetiklemesiyle çalışıyor.
- **Jüri Soruları & Değerlendirme:** Videoda öngörülen 3 temel eleştiri yanıtlanıyor: (1) Fiyat limitinin arkada kalması gizlilik açığı değil otoyol hız sınırı gibidir; (2) Girdi ve çıktı görünür olduğu için ara kural doğrulanabilir; (3) Zabıta denetimini keyfiyetten arındırıp otomatize ettiği için serbest piyasaya aykırı değildir.
- **ÖDR / KTR / Sunum Taktikleri:** Sunuma teknik jargon yerine somut bir problem ve gerçek hayat örneğiyle başlayıp, önce veri/istatistikle problemi kanıtlamak ve yalnızca gerektiği yerde mimariye girmek izleyiciyi/jüriyi tutuyor.

### Öne Çıkan Alıntılar

> "Zincir üzerinde kaydetmek pahalı ve lüzumsuz; envanteri kendi veri merkezimizde tutup kritik fiyat/fiş kayıtlarını blokzincire yazıyoruz."
> "Hem girdiyi hem çıktıyı herkesin görebildiği şeffaf bir yapıda aradaki kuralı kanıtlanabilir kılıyoruz."
> "Sertifikaları IPFS üzerinde dağıtık olarak tutuyoruz; hukuksal delil niteliğinde inkâr edilemez kayıt sağlıyoruz."

## Ham Transkript

[Müzik]
Herkese selamlar Hepiniz hoş geldiniz bugün birlikte teknofest 2024 blok zincir finaline kalan projemiz chain Price a bakacağız sunuma başlamadan önce
bir şeyler söylemek istiyorum sunum sırasında çok fazla teknik detaya girmeyeceğiz yani Blocker teknolojisinin ne olduğunu bilmiyorsanız da hiç sıkıntı değil Çünkü sunumu gayet rahat
anlayacaksınız bir iki noktada mecburen teknolojik taraflardan bahsedeceğiz ama o kısımları da açarak örneklendir Erek sığlaştırmak
Ve videomuzun sonunda bu projenin nasıl başladığına dair küçük bir klip de izleyeceğiz diyelim ve sunumumu bir sorunla başlayalım bildiğiniz üzere
ülkemizde Market fiyatları çok yüksek ve market sahipleri bu fiyatları kafalarına göre belirleyebiliyor Devletimiz bunun için önlemler almaya çalışıyor zabıtalar
polisler memurlar görevliler bunlar için çalışıyor ama hiçbir zabıta hiçbir manuel insan tüm ülkedeki tüm marketlerdeki tüm ürünlerin tüm
fiyatlarını kontrol edemez ancak bizim sistemimiz burada devreye giriyor ve 724 transparan ve kanıtlanabilir olarak bu Market fiyatlarını bizler için
denetliyor Şimdi öncelikle Bunu nasıl yaptığımızdan ziyade böyle bir problem gerçekten var mı Çünkü biz bilimsel bir şey söylememiz lazım var mıy
sorgulayarak elimizdeki verilere Bir bakalım hemen burada sağ tarafta tukin verilerini görüyoruz sol tarafta da ben akakçeden aldım bağımsız bir kuruluş
olduğunu varsayıyorum ama zaten biz bunu Günlük hayatta da marketlerde de vesaire görüyoruz ama sağ taraftaki veri bizim için daha geçerli olan twk bize diyor ki
Mayıs 202 mayıs ayı verilerine baktığımızda Bir önceki yılla şu anki Mayıs arasında % 75'lik bir fark var ama
bu fiyat farkının % 75'in üzerinde olduğunu biz hayatımızın her alanında biliyoruz Ve bu sol tarafta da baktığımızda bunun % % 140'a vardığını
görebiliyoruz Belki çoğu üründe bundan daha fazlası da mevcut Peki şimdi biz bunu nasıl çözüyoruz buraya gelelim
Öncelikle gerçek Bir örnek üzerinden başlamak istiyorum siz Markete gittiniz bir ürün aldınız kasiyere gittiniz ürününüzü verdiniz kaser o ürünü alıp
bıt okuttu ardından Siz Ona parayı uzattınız ve kaser parayı aldığına dair bir Enter tuşuna bastı ve bu noktada
kasa açıldı kredi kartı ödeme yaptıysanız işlem başladı Yani o ürün artık kasanın marketin elinden çıkıp
Sizin elinize gelmiş oldu işte bizim sitemiz tam bu enter'a basma o kasanın açıldığı anda devreye giriyor Biz halihazırda olan bu veriyi barkodlar
üzerinden alıyoruz Ve akıllı kontratımı üzerinden geçirerek blok zinger üzerine yazıyoruz Block zinger de bütün verilerin transform olarak
değiştirilemez bir şekilde toplandığı tutulduğu ve bunun Herkes tarafından görülebildiği bir veri deposu olarak Hayal edilebilir ve biz bu veriyi oradan
çekip daha sonradan kendi Arka plandaki değerlerimizle karşılaştırıyoruz ve eğer bir cez işlem uygulanması gerekiyorsa bunu anlık olarak kesiyoruz Eğer dürüst
bir işlem yapıldıysa da bunu cezasız bırakıp tamam deyip geçmesine izin veriyoruz ve bunun sonuçlarını da kullanıcıya anlık olarak kendi aray
Yüzümü gösteriyoruz bu tarafa baktığımızda ara yüzümüzü görebilirsiniz yeşil olan işlemler dürüst işlem derken kırmızı olan işlemler cezai işlemler
gayet açık ve şekilde görülüyor burada fazlan bir şey daha var burada e Scan ikimiz var bu e Scan olmak zorunda değil ama e Scan olayı da şudur buraya da bir
parantez açalım blok zincir üzerinde olan işlemlerin tamamını bu e scen üzerinden görebiliyoruz bu farklı bir sağlayıcı da olabilir ama buradaki linke
Biz bastığımızda o işlemin gerçekten blok sincer üzerinde olup olmadığı Gerçekten bu verilerle olup olmadığı
herkes tarafından teyit edilebiliyor ve kanıtlanabilir Peki şimdi şu noktada aklımızda birden fazla soru oluştu normal Öncelikle Block singer'in ne
olduğunu bilen arkadaşlar için cevaplayalım Onlar şöyle diyecek sen bu veriyi arkaya çektiğini söylüyorsun arkada karşılaştığını söylüyorsun ama Block singer'in kendi mantığı bunun
transparan olması zincir üzerinde işlemler yapılması sen bunu arkaya çekerek bir veriyi gizlemeye çalıştın hangi veriyi bu limit verisini gizlemeye
çalıştın Çünkü zaten öndeki veri önde sen bunu arkaya Çekip bir şeyle karşılaştırıyor o karşılaştırdığınızda
Bir örnek üzerinden gidelim bir çikolata 100 lira yazılmış ceza yememiş 101 ceza yemiş o zaman ben bu limitin 100
olduğunu göreceğim ve bu sayede Sen bu gizleme işlemini başarısızlıkla sonuçlandırdı diyecekler doğru bir soru doğru bir cevap Ancak şunu unutmamaları
lazım Ben bunu gizlemeye çalışmıyorum bizim buradaki bakmamız gereken yöntem yol perspektif şudur
bir otoyol hayal edin bu otoyolda veya otoyol olmasın normal bir yol hayal edin bu yolda hız sınırı 100 ve bu herkese
ilan Ed tabelalarla belki gps'li gözükür vesaire ve herkes 99'da giderse kimseye ceza yazılmaz ve bu optimal deir bu
iyidir Burada da bizim niyetimiz Aslında bu biz oraya hız sınırını fiyat sınırını koyuyoruz Bunu herkes görebilir sıkıntı yok ama herkes bunun altında Kalmadı
diyoruz bunun üzerine çı Biz ceza keseceğiz şimdi bilmeyenler için de bir örnek vermek istiyorum dedi ki veriyi
önden arkaya alıyoruz ön tarafı görebiliyorduk arka tarafı göremiyoruz biz buna nasıl güveneceğiz güzel bir soru bilmediğimiz noktadan gelmeye çalışıyorsunuz çok hoş bunun da Cevabı
da şudur biz hemen size örnek verelim 2 tane 1'e sahip olalım girdi olarak Eğer sonucumuz bizim 0'sa biz bu birlere
yapılan işlemin yani o aradaki işlemin çıkarma olduğunu biliriz 1 -1 0 olmuş deriz Eğer sonuç 2 ise 1 + 1 2 olmuş
deriz yani Ben hem girdiği hem çıktığı bildiğim senaryolarda ortadakinin işlemini Tahmin edebiliyorum ve burada
da örneğimizde baktığımızda biz girdileri görüyoruz çıktıları görüyoruz ve o zaman ben aradaki ne olduğunu tahmin edebilirim ve bunu karşılaştırma
yoluyla sağlayabilirim denetleyebilir kanıtlayabilirim ve güvensiz bir şekilde Yani herhangi bir bireye herhangi bir
kuruma herhangi bir insana güvenmeden bunu sistem üzerinden gözlerimle okuyabilirim diyoruz ve bu sorunun cevabı da aslında buydu şimdi peki dedik
Hani sistem güzel çalışıyor transparan denetlenebilir peki ama böyle bir şey Mümkün mü Şimdi sen kalktın diyorsun ki ben marketlere fiyat koyuyorum sınır
koyuyorum E böyle şey olur mu güzel bir soru Peki şuna gitmemiz lazım buradaki soru Aslında temelde şudur bu serbest
ekonomiye aykırı mı değil mi Harika bir soru Şimdi bunu hemen gerçek hayat üzerinden tekrardan okumamız lazım bugün zabıtalar mız denetleyiciler imiz
görevlilerimiz ellerinde bir veriyle marketlere girerler bizim haklarımızı korumak için bu marketlerde faiz fiyatlı ürün satılıyor mu Kontrol ederler bu
kontrol belki iki şekilde oluyordur incisine belki diyorum ikinciden başlayalım Hatta ikinci ihtimal şudur kişi bakar fiyatın çok yüksek olduğunu
görür inisiyatif kullanır kendi zihninde bir parametre vardır Onunla karşılaştırır sonuca gider bu ikinci ihtimal Muhtemelen böyle olmuyor bunu
bir kenara atalım asıl ihtimalimiz gelelim birinci ihtimal ve böyle olduğunu biliyoruz bu kişilerin ellerinde veriler var Belki enflasyon verisi belki ürün başına konulan bir
limit verisi ve bu kişiler ürünlerin fiyatlarıyla ellerindeki kağıdı karşılaştırıyor ve sonuçta cezai işlem uygulayıp uygulamaya karar veriyorlar
yani halihazırda bu sistem Varken biz bunu alıp bütün ülkeye çekiyoruz bunu zabıtalardan alıp bir makineye veriyoruz
ve bunu transparan olarak yapıyoruz yani artık tabii ki de normalde öyle bir şey olmaz ama yani sağlıksız bir şüphe olabilir Ne olabilir işte torpiler adam
kayırmadan dıktığı öyle bir şey yok normalde de yoktur büyük ihtimalle Ama artık öyle bir şey
olmadığını sen de gözünde göreceksin ve biz bu noktada bu sorunu böyle çözüyoruz Peki bizim projemiz burada duruyor mu Hayır biz bir sorunun daha üzerine
gidiyoruz bugün ülkemizde bu çakal marketler fiş kesmeyi veya yalandan yanlış fiş keserek devletten korkunç
vergi çalıyorlar ve sizi de buna adet ediyorlar biz bu sorunu da çözüyoruz Peki hemen Buna da örneklerimiz görelim
Bir bakalım gerçekten böyle bir şey var mı yok mu şu anda tam okuyabiliyor musunuz bilmiyorum ama bu sol tarafa baktığımızda Normalde köpek maması
satmış ancak buraya güvercin yemi olarak işaretlemiş Kusura bakmayın güvercin yemi olarak
işaretlemiş yani % 118 vergi vermesi gerekirken % bir vergi vermiş sağ tarafa baktığımızda Bu benim Fotoğrafını
çektiğim bir şeydir e bu bir bilgi fişi diyelim Bunun adına artık ben bilgi fişi diyorum bir bilinçli vatandaş gidip fiş vermesini istediğinde çakal Market ona
Bu fişi veriyor ve Gördüğünüz üzere üzerinde mali değeri yoktur diyor yani bunu verdiğinde devlete KDV'yi kesmiyor % 120'lik bir vergi kaçırıyor orta
tarafta da baktığımızda bir vatandaşımız döner yemeye gitmiş ardından ona bir fiş verilmiş bu fişte Normalde döner yani yiyecek tarzında bir
vergi kesilmesi gerekirken hepsini içecekten % bir'den kestirip çakallık yapmış Peki Biz diyoruz ki bu bizim sistemimiz bu sorunu çözüyor burada bir
adım daha atmak istiyorum bizim sistemimiz ülkemizdeki büyük bir sorunu daha çözüyor nedir bu sorun Şimdi biz bu
faş fiyatları alışığız bu etiket oyunları yapılıyor arttırılıyor vesaire Ama bunun toptan yapıldığı bir an daha var mesela Asgari ücretin zam yapılacağı
açıklandı ya da herhangi bir spekülasyon oldu Herhangi bir şey oldu çakal marketler gider raflardaki ürünleri boşaltırlar depolarına kaldırırlar
stokçuluk yaparlar yeni ürün tedarik ederler gelene de yok kalmadı falan derler ve bu sayede Bir Vurgun çekerek bir de bunları Çünkü zamlı zamı da
basarak yani Hem bizim o ilk maddemiz hem de şimdi bahsettiğimiz bu 3 maddeyi kullanarak bütün vatandaşa devasa bir
artık kazık atarlar diyelim ve Aslında bu kazıklardan dolayı Yani bu temel Gıdalara temel ürünlere temel Market
ihtiyacımıza erişemem zdenek ilenir Tabii ki bu piyasanın etkilenmesinde çok fazla şey var Özellikle Lojistik tarafında Ama bu
Market fiyatlarının artması hepimizi bütün insanları toptan etkilediği için bu bütün fiyat artışına da önemli bir element olduğunu yüzdesel olarak veri
veremiyoruz ama böyle olduğu ortada ve bu toptan kazığı da bize atarlar İşte bizim sistemimiz Burada da devreye
giriyor ve bu stokçuluğu bitiriyor peki bunu nasıl yapıyor Bunu da envanter denetleme sistemiyle yapıyor şimdi iki
şeyden bahsettik bir fiş kesme olayından bahsettik Bir de bu stokçuluk Tan bahsettik şimdi gelin birlikte bunları bir toplayalım ne demek istediğimizi
veya nasıl yaptığımızı bir sunum üzerinden değerlendirelim şimdi envanter takip sistemi ile başlayalım Öncelikle bugün
halihazırda bir denetim sistemimiz bizim mevcuttur Yani bu TSE vardır standartları denetler işte bir ürün
toptan alındığında halden alındığında çokça alındığında veya taneye de alındığında veya fabrikadan çıktığında bunlar hep kayıtlıdır yani Kayıt dışı
bir şey olmaz normalde de bizim sistemimiz Zaten ondan da en son bahsedeceğiz ekstra bir donanım ya da yazılım y Tabii yazılım getiriyor ama
sisteme ekstra bir şey yazmadan var olan sistem üzerinden bu veriyi alır ve bu veri üzerinden işlem yapmaya başlar Yani bir fabrikadan ya da bir halden bir
toplan cıdan ürünler bir markete çıktığında Bunu kaydeder arkada database'e bunu on chain zincir üzerinde kay etmez Neden Çünkü zincir üzerinde
kaydetmek pahalı ve lüzumsuz Böyle bir şeye ihtiyacımız yok yani kimse hangi marketin ne kadar ürün olduğunu ilan etmesi ya da bunun transparan olması
hiçbirimize bir fayda sağlamıyor O yüzden bu noktada orada durmuyor ki normalde de durmamalı E biz bunu
database' imizde kendi veri merkezimizde tutarız ve her ürün kesildiğinde yani her fiş kesildiğinde her ürün elden
çıktığında bunu envanterden düşeriz Peki bu ne anlama geliyor mesela Siz bakkala gittiniz bir ürün aldınız elden bir
çikolata veriyor size Siz de elden ona bir 10 T verdiniz 2020 T verdiniz Her neyse ve işlem bitiyor Şimdi dijitalde hiçbir şey yok oldu mu Oldu bitti Sen
gittin o gitti hiç kimse enter'a basmadı bir şey yapmadı yakalayamadık öyle olur mu Olmaz Neden Çünkü o ürün o envanterden düşmedi ve bu Market yeni
bir ürün almak istediğinde bizim sistemimiz ona dur diyor bu sağ tarafta gördüğünüz hatayı veriyor ve diyor ki senin halihazırda elinde ürün var Sen
artık stokçuluk yapmaya gidiyorsun Eğer elinde K Bu ürünlerin olmadığını halen söylüyorsan Bu bir cezai işlem demektir
cezanı öde ve yeni ürün ancak o zaman tedarik edebilirsin ya da tedarik etme Elindekini sat Daha sonra ben sana
yenisini gönderirim diyor ve bu sayede Biz onları doğru fiş Kesmeye ve son noktada da fiş Kesmeye zorluyoruz ve
sistemde bu şekilde işliyor e ve bu sayede Tabii ki bir parantez daha açmak istiyorum burada E bu sayede Biz
ürünlerin son tüketim tarihini de geçtiğini teyit edebiliyoruz bunu şu anda toplu olarak yapıyoruz Bunun sebebi de mesela bir x çikolatasının üzerindeki
barkodla Ondan sonraki Hemen onun yanında duran x çikolatasın üzerindeki barkod aynı olduğu için bunu toplu olarak yapıyoruz yani yüzer yüzer biner
biner veya işte 11 10 biner veya 10 10 11 bunu öyle yapıyoruz E ama bizim sistemimiz bir adım daha atabilir bunu
Walmart hatta biz bunu direkt açıklama kısmına makalesini koyalım e Walmart bu blok zincirli sistemi uyguluyor bunu
böyle toplu olarak değil doğrudan Ürün bazında da birer birer yap Abili ancak biz bunu şu anda yapmıyoruz Neden Çünkü şu anda bizim barkod sistemimiz buna
uygun değil ancak Biz şu anda var olan bir sistem üzerinde çalışan bir proje yapmak istedik ve bunu yaptık ondan dolayı şu anda her ürün için % 10000
doğrulukta son kullanma tarihini hesaplayamaz da gündelik ürünler Özellikle bu günlük sü olsun vesaire Daha dar son tüketim tarihi olan
ürünlerde bunu % 100'e kadar verimlilikle yapabiliyor şimdi devam edelim bizim projemiz burada duruyor mu Hayır burada da durmuyoruz biz bu bugün
tüketicinin karşılaştığı bir sorun daha fark ettik insanlar yedikleri içtikleri şeyin içinde ne olduğunu bilmiyor Şimdi hemen örnekler üzerinden Gitmeye devam
edelim burayı büyük ihtimalle okuyabildiğin zi düşünüyorum Bu tarafa baktığımızda bir içerik var bu bir ilkokulda satılan bir ürün ve bunun
içinde e330 e211 e202 C curt bir sürü şey yazıyor ama Türkçe bir şey doğru düzgün yazmıyor sağ tarafa bakalım Türk
gıde Türk gıda konteks Pardon Türk gıda kks Türk gıda kodeksine uygun olarak üretilen bir ürünümüz var peki buradaki
Sıkıntı ne burada da tatlandırıcı % 120 demiş ama tatlandırıcının içinde ne olduğunu açıklamamış Yani bir içindekiler bölümü var ama içinde ne
olduğunu açıklamıyor ve alt tarafta da baktığımızda bir Fecaat görüyoruz bir muzlu gofretin içinde on binde be muz tozu var Ve bunun adı buzlu gofret şimdi
E burada Peki senin sistemin ne vaadediyor diye soracaksınız Burada da olayımız şu Biz aslında burada Teknik bir sorunu çözmüyor sosyal bir sorunu
çözüyoruz sen bunları görüyorsun Bu veriler farklı belki bireysel belki kanallar YouTube'da bunu yapanlar var belki internet siteleri üzerinden belki
ts'nin kendisi üzerinden belki ürün beyanı veren bu internetten toptan satış yapanlar üzerinden bu vergilere erişebilirsin Evet ama biz bunları
toptan bir sistem üzerine getiriyoruz sen bunu İstersen bu ilk başta gördüğümüz şurada da hemen gösterelim bu
işlemin Detay butonundan veya doğrudan bunun için ayırdığımız bir arayüz üzerinden görebilirsin Peki tamam diyorsun hala Tamam sen bu internetten bu bileri topladın O zaman bana
Sunuyorsun bu mudur Hayır bu da değil ama ama ondan önce Şurayı da bir bahsetmek istiyorum bakın burada okları gösterdiğimiz bir alan var burada siz isterseniz ürünün barkodunu doğrudan
yazabilirsiniz isterseniz de buradaki tuşa tıklayarak kameranızı açıp hiç uğraşmadan yattığınız yerden o barkodu taratıp ilgili ürüne gidebilirsiniz Peki
bu detaya bastığında ne görüyorsunuz burada biz Aslında normalde de internette olmayan veriler üzerinden bir hamle daha yaptık e ürünün içeriği
Tamam besin değerleri burada yazıyor ürünün gerçek manada içeriği içeriği yani gözüküyor ve burada fazladan bir hamle
daha var burada Origin dedik yani bunun menşei nere Bu da normalde kayıtlıdır ama bize gösterilmiyor tarzında bir şey olabilir
bunda da sıkıntı yok Ancak burada bir noktamız daha var burada bir sertifika butonum var ve biz bu sertifika butonuna bastığımızda artık Bu ürünün
sertifikasını buradan görebiliyoruz Peki bizim Alamet farkımız ne Biz bunu ıpfs üzerinde tutuyoruz ıpfs olmak zorunda değil ama bunu Biz Merkezi olmayan bir
sistem üzerinde tutarak bu sisteme herkes katılabiliyor herkes bunun bir düğme olabiliyor bu sertifikaların tamamı herkesin bilgisayarında bulunabiliyor ve biz bu sayede daha
sonradan bir skandal yaşandığında klasik falan üründe falan madde bulundu falan üründe falan vardı herkes başlar konuşmaya Öyle miydi değil miydi
açıklamalar yalanlamak Bunu kim imzaladı denetleyen kim satan Kim bunun lojistiğini bir
yerden bir yere götüren Kim nerede bulaştı vesaire Hayır artık öyle bir şey yok Herkesin göreceği transparan denetlenebilir bir sistem üzerinden bu
sertifikalar burada duracak bir şey mi oldu götür Sağlık Bakanlığı göster bu Sertifikayı altındaki imzalara Kim atmış colombo Emir Checker Bunlar imzalarını
attı sertifika bu Ben bunu Çünkü blo S'in özelliklerinden biri de bu denetlenebilir transfer falan Tamam da bu Kanıt niteliğinde Çünkü bu sistem
tanınan bir sistem oluyor Bu sistemin doğruluğu sabit oluyor yani bu artık hukuksal bir delil oluyor ve bu sayede hepimiz Aslında vatandaş olarak kalkıp
hesap sorma gücüne sahip oluyoruz şu anda kalk sor soramazsın Ama bu elinde belge var Sor tabii ki hukuk sisteminin yavaşlığı vesaire bir şeyler olabilir
Ama siz ne demek istediğimi anladınız artık elinizde delil Kanıt parmağınızın ucuna kadar gelmiş oluyor inkar edilemez şu anda web 2'de yani internet
kullanımımızı bugünkü dünyada inkar edilebilir değiştirilebilir kaynak yalanlanan abilir her türlü iftira atılabilir manipülasyona açık ama bu
sistemde açık değil olayımız da buydu Teknik bir sorunu çözmelik doğru ama sosyal bir soruna değindik Peki bizim projemiz Burada da duruyor mu Hayır
burada da durmuyoruz biz burada da bir adım atıyoruz ve Evet burada slayt farkı var tam da
çıktığımız üzerinde bozdum gibi oldu ama burada da bir adım atıyoruz ve ülkemizde kredi kartı kullanımından dolayı yurt dışına akan paraları da içeride
tutuyoruz Peki bu ne anlama geliyor Öncelikle burada bir verimiz var Türkiye bankalar Birliği'nin verisi 2023 yılına
baktığımızda burada kredi kartı yurtici kısmına bakmanızı istiyorum 2023'te 8.4 milyar işlem yapılmış kredi kartıyla ve
kredi kartıyla herhangi bir işlem yaptığınızda % 1,5 ila % 2.3l bir işlem ücretini Biz yurt dışına veriyoruz ve
bizim sistemimiz diyor ki sen bu parayı yurt dışına gönderme teoride % 10000 pratikte halkımızın istediği kadar ki
miktarını ülkenin içinde tut yani milyar dolarlar senin cebinde kalsın ülkende kalsın Peki bunu nasıl yapıyoruz Biz diyoruz ki sen kartlı sistem kullanmak
istiyorsun nakit kullanmak istemiyorsun ki burada da bir parantez açıyoruz Bunu biz raporumu da yazdık Bu proje nakit toplumu desteklemiyor sistemde hem nakit geçiyor hem kredi kartı geçiyor Hem de
bizim alternatif olarak sunduğumuz web3 cüzdanı geçiyor yani siz kartlı sistem kullanmak istiyorsanız bunu web3 cüzdanınız üzerinden de yapabilirsiniz
Peki biz web3 cüzdanı için her vatandaşa bir daha bir cüzdan mı koyacağız ya da bir kart mı vereceğiz Ne yapacağız Hayır Buna da gerek yok Bugün biz belediyenin
kartları olduğunu biliyoruz bunlarla gelip Siz otoparkta bir şey alabiliyorsunuz isterseniz gidiyorsunuz belediyenin artık isim vermek
istemediğim için birazcık zorlanıyorum Ama restoranları diyelim küçük Lal restoranlarında alışveriş yapabiliyorsunuz vesaire ve bizim aslında burada yaptığımız şey şu o
belediyenin verdiği kartlar üzerinde bir sayı vardır Biz sistemde bu sayıyı biliyoruz O kartın arkasına çevirdiğimizde de zaten sizin bilgileriniz Yazar işte çağtay Akkaş TCS
yazar vesaire bu veri de bizde var Yani bu sizin artık kimliğiniz doğrulanmış bir kartınız Biz buradaki o numarayı
alıp sizin web3 adresinize eşit diyoruz arka planda Siz hiçbir şey görmüyorsunuz ve bu alışverişi yaptığınızda artık o
kartlar şu anda bu kredi kart şeylerini kullanıyorlar ve yurt dışında canavar gibi para akıyorlar ama bizim sistemimizde artık bu zincir üzerinden olacağı için Bu paralar da içeride
kalacak yani sen artık normal kredi kartını kullanmayacaksın Eğer kart sistem kullanmak istiyorsan Azıcık da bilincin varsa bunu kullanacaksın ve bu sayede Hem senin kullanım açından bir
zararın olmayacak gayet kolay bir şekilde kullanacaksın hem de bu milyar dolarlar ülke içinde kalacak ki burada ileride de bahsedeceğimiz farklı
şekillerde şirketler devlet Buradan da ekstralar paralar kazanabilir tüketiciler de kazanabilir O kısma geleceğiz hemen bir adım daha
atalım burada slaytların yeri birazcık farklı olmuş Kusuruma bakmayın ama bir genel mimarimiz de var gene bu birazcık Normalde teknik detaya girmem
gereken kısım sadece üzerinden geçmek istiyorum olayımız yani şu ilk başta kullanıcıdan bize girdi geliyor bu girdi Aslında o marketteki dıt okutma anı biz
onu alıp akıllı katımız üzerinden geçirip şu anda e Scan üzerinden yani Block zinger üzerinden biz bu veriyi çekiyoruz veya direk blinger demek değil
ama anladınız ne demek istediğimi Biz o veriyi oradan çekiyoruz ardından çektiğimiz veriyi database' imizde kontrol edip kullanıcı arayüzüne sunuyoruz sağ tarafa da baktığımızda Bu
ürün içeriklerin sertifikaları olsun değerleri olsun besin değerleri vesaire olsun Tüm o bilgiyi nereden çektiğimize dair bir grafik görüyoruz kullanıcı bize
bir girdide bulunuyor Yani bir istekte bulunuyor bana bu veriyi ver diyor Biz bunu hangi veri ne istediğine dair içeride mantığımızla geçirip ardından
veri merkezimizden ve ıpsen Yani bu dağıtık sistemden over veriyi çekiyoruz ve kullanıcıya bu şekilde sunuyoruz
diyelim veu şuradan da bahsedelim E bu sistem sadece şu anda devlet tarafından mı kullanılabilir Hayır sizin mesela Bir
işletmeniz Var Bir Franchise var Bunu farklı insanlar alıyor sizin yerinize çalıştırıyorlar Siz bunların maksimum %
kar yapmasını istiyorsunuz bu sistemi kuruyorsunuz Her Bir işlemin ne kadar geçtiği gözüküyor O zaman siz bunu otomatikman denetleyebilir oluyorsunuz
müşteriler geliyor size soruyor falan nereden geldi işte etiniz helal mi vesaire bam sertifika sistemini ortaya koyuyorsun barkodu okut bütün ürün
içeriklerini gör bir adım daha atıyorsun diyorsun ki bakın tarladan sofranıza geliyor Lojistik zincirini sen açıp ortaya koyuyorsun bir adım daha
atıyorsun Bu Türk Hava Yollarının kullandığı gibi mil puanlar para puanlar vesaire Sen bu sistemi kullanırsan sana tokenizasyon gene web 3 üzerinden bir
işlem yaparım bu sayede senin sadakatini arttırırım e seni de sistemde tutarım sen de bir şeyler kazanırsın Ben marketimde harcarsın vesaire bu sistemi
getiriyor ve bunun üzerine de bir sürü adım atabiliyor devlet de yine aynı şekilde bunu kendi zinciri üzerine koyabilir ya da direkt dijital kimlikle
bağlayabilir vesaire ya bu Bu proje çok temel bir proje olduğu için çok doğal bir proje olduğu için bunu Biz yapmasak mutlaka birileri yap Çağ bir proje
olduğu için ve hiçbir teknolojiyi Biz zorlamadan doğal olarak sistemi Entegre ettiğimiz için her tarafından hem önüne
hem arkasına hem altına e yeni sistemler eklenerek var olan bu sistem üzerine devasa bir sistem bir ekosistem inşa
edilebiliyor da diyelim ve son noktada baktığımızda biz öyle bir sistem tasarladık ki marketlerdeki kontrolsüz fiyat artışını denetliyor fş kesilmeye
kaçırılan verginin önüne geçiyor envanter takibiyle stokçuluğu bitiriyor ürün içeriklerini şeffaf olarak kullanıcıya sunuyor kredi kartıyla ülke
dışına çıkan bu korkunç milyar dolarları içeride tutmayı vaadediyor teoride % 10000 pratikte halkımızın istediği kadar ve bunların tamamını transparan ve
denetlenebilir olarak yapan blok zincir tabanlı kontrol sistemi chain Price sizlerle diyelim ve sunumuzu sonlandıralım sürçü ihan ettik bol bol
affola E bir sonraki projemizde de görüşmek üzere diyelim ve şimdi bu projenin nasıl başladığına dair sözü
almak üzere sözü kendime bırakıyorum diyelim bir sonraki videoda görüşmek üzere hoşça
kal Evet gelecekteki Bizler Size selam olsun Bugün 0308 2022 sevimli ilk projemizi devirmiş buluyoruz zaten
gelecekte biz bu ikimiz bunu izliyor olacağız blockchain sistemine kaydetmiş olduk ileride bir şirket Bu ürünü yap içindekiler kısmına veya kendisine bir
itirazda bulunursa ben yapmadım etmedim onu oraya koymadım o Palm orada değildi falan filan derse biz bunu çıkartıp blain sisteminden gösterebiliriz ve sertifikasını da buradan En azından
hangi üründe hata olduğuna dair gösterip o ürünü yapan firmaya laf edebiliriz Evet bu ürünümüz böyleydi şimdi
gördüğünüz gibi Bu ilk taslağım bu taslak üzerinden bu ürünü yaptık her şey bir taslakla başlıyordu gayet güzel ve
biz bu ürünü şu anda tamamladık O yüzden yapılacağı tek bir şey kaldı ve partileme bitti ama bu bu kadar
mı Hayır Çünkü bizim için her şey yeni başlıyor artık bundan sonra 5 günde yaptığımız Bu projenin üzerine yeni
projeler yeni fikirlerle gidip Bundan sonra bu Çağ Selim ve Çağatay Çağ yapmay blok ve web development üzerinde çığır
açmaya devam edeceğiz bizi linkedin'den takip edin takipte kalın geleceğe Selamlar kendimizi takip
edelim Evet demin Partili videomuzu izlediğinize göre biliyorsunuz ki projemiz bitti geleceğe mesajımızı bırakmış olduk Evet bugün tarihler
0382 bizde durumlar bu İnşallah ileride daha da gelişmiş bir şekilde bu videonun serisinin devamını getireceğiz
[Alkış]
[Müzik]
