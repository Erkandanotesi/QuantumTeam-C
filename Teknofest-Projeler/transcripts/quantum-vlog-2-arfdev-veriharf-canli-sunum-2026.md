# teknofest vlog #2 | ikinci gün ve ArfDEV (VeriHarf) Canlı Final Sunumu

| Alan | Bilgi |
| --- | --- |
| **Kanal** | Fatmanur Ergen |
| **Yayın Tarihi** | 2026-10-12 |
| **Süre** | 25:17 |
| **İlgili Yıl(lar)** | 2026 |
| **İlgili Proje(ler)** | [Quantum (2026)](../projects/2026-blokzincir/kazananlar/03-quantum.md), [ArfDEV (2026)](../projects/2026-blokzincir/katilimcilar/arfdev.md) |
| **YouTube Bağlantısı** | [https://www.youtube.com/watch?v=NLG2QgxsUMU](https://www.youtube.com/watch?v=NLG2QgxsUMU) |
| **Ham JSON** | [quantum-vlog-2-arfdev-veriharf-canli-sunum-2026.json](../raw/youtube-transcripts/quantum-vlog-2-arfdev-veriharf-canli-sunum-2026.json) |

## Özet

Quantum vlog serisinin 2. bölümü. Abdullah Gül Üniversitesi ArfDEV takımının VeriHarf (FHE + ZKP şifreli veri havuzu ve 10 yetkili kurum onay mekanizması) canlı final sunumunu ve İngilizce soru-cevap kesitini içeriyor.

## Önemli Alıntılar ve Jüri / Rapor Çıkarımları

- **Problem Seçimi / Fikir Doğuşu:** Genomik/hassas araştırma verilerinin gizlilik ihlali olmadan araştırmacılara açılması ve kurumsal denetimi.
- **Neden Blokzincir / Mimari Seçimi:** FHE + ZK ile veriyi tamamen şifreli tutup üzerinde işlem yapabilmek ve 10 yetkili kurumun itiraz/onay yönetişimini şeffaf emanet (escrow) sözleşmesiyle yürütmek.
- **Jüri Soruları & Değerlendirme:** Jüri sunumunda canlı çalışan uygulama + akademik yayın desteği + ticarileşme adımı (önce kurum ortaklıkları, sonra devlet) vurgulanmış.
- **ÖDR / KTR / Sunum Taktikleri:** Canlı demo + akademik yayın referansı + gerçekçi go-to-market stratejisi (doğrudan devlete satmak yerine önce yetkili kurum ortaklıkları kurmak).

### Öne Çıkan Alıntılar

> "Projemiz aslında temel olarak zero knowledge ve fully homomorphic encryption algoritmalarını kullandığımız bir veri havuzu. Şu an uygulama canlıda çalışıyor."
> "FHE ve ZK optimizasyonunu sağlayıp ağ üzerinde böyle bir sistemi kurguladığımızı açıklayan bir akademik yayın üzerinde danışman hocamızla çalışıyoruz."
> "Araştırmacı istediği veriyi satın alabiliyor; sorgu başlatılıyor ve 10 yetkilendirilmiş kurum kurallara uyuyorsa onayını veriyor, itiraz süreciyle durdurabiliyor."

## Ham Transkript

Evet, koca bir kafile alarak gidiyoruz. Günaydınlar.
Eee, yurdu, yurdu çektik zaten de o zaman neyi çekebiliriz başka?
Aa, evet. Bugün maske yapalım.
Maske getirdim. [boğazını temizler] Yemekhaneyi çektik mi genel? Neyse, gel gidişi çekelim o zaman.
Alabiliyorsak şey alalım. Aynen. Yoksa asansör. Neyse neyse hadi ilk kez yürüyorum.
Yok şura değil şura.
Ya yine sıra var. Biz cüz çay alıp gitsek.
Evet. Saat kaç? Ay ben yanlış bir şey mi attım birine? 11 geçiyor. Bir şey olmaz değil mi? Bekler.
Evet ben güveniyorum. Fatma'ın tahminler doğru. Başlatmamışsın. Hadi be.
Evet. Videoyu başlatmamışım. Evet. Ya oğlum hayır ya şakalama.
Alma almayayım. [kahkaha] Evet arkadaşlar benim peynirden benimki de.
Ay güzel var. Oyuncağım.
Oyunda gayet iyi. Bu arada o durum geliyor geliyor geliyor geliyor.
Evet solunda. Gerçekten sonunda. Yolculuk ve uyku.
Önce yemek ama önce yemek.
Evet. [kahkaha] Tamam. Alana geldik. Begimi çekmiyorum. Şu an müsait değil.
Ellokin şadınına doğru gidiyorum. Merhabalar. Evet.
Hasta bek kırmızılandık. Evet.
Bugün kombinimiz arkadaşlar [homurdanır] olsun ya. Kırmızı yine de güzel. O kadar da şey değil.
Yok bu kırmızıyı seviyorum ya. Ama boru da daha güzel bir renk. Alan boş.
Birazdan birazdan milyon kişi oluyor ama okul gezileri başladığı an bitiyor.
Neyse şu en uzun Voltanın motoru var ya Meryem devam
sanırım. Fatma görüyor musun? [kahkaha] Kadrajı alamıyorum. O kadar uzun.
O kadar mı? Evet. Fatma kameramanlık yapıyorum.
Abdullah Gülden Arif Dava ekibine kameramanlık yapıyoruz.
Fatma onlara ben de Fatma'ya kameramanlık yapıyorum galiba. Aha font patladı.
Elim çıkıyor. Elimizi görüyorsunuz. KBK.
Değerli jüri üyeleri, değerli arkadaşlar, eee, hepiniz hoş geldiniz.
Eee, bugün sizlere Veri harfi projesini tanıtacağım.
Proje özeti sayfasına geçebilir miyiz?
Ne oldu? Projemiz aslında temel olarak zero ve fullow homomorphic encryption algoritmalarını kullandığımız bir e veri
havuzu. Eee burada aslında temel olarak eee yaptığımız şey eee verileri a
üzerinde tamamıyla encrypt bir şekilde tutup ve bunun üzerinde işlemler yapabilmesini sağlayan eee bir sistem
aslında. Eee şu an eee uygulama canlıda eee çalışıyor. eee yani bizim yaptığımız sistem gibi bir örnek mevcut değil. E bu
Genovank gibi sistemlerde eee genellikle database'lerine tabii şifreli tutuyorlar ama eee genel olarak zero knowledge veya
flomorphic encryption gibi bir sistem kullanan bir tabii projenin gidişat yönüne göre ilerleyecek ama bizim en
büyük kazanımız eee flonomorphic encryption ve ZK eee optimizasyonunu sağlayıp yani ağ üzerinde böyle bir eee
sistemi kurguladığımız bir aslında eee bunu açıklayan bir akademik eee eee yayın e burada danışman hocamızla eee
aslında üzerinde çalışıyoruz. Yani sistemin yapsında, eee bunu onaylatmak ve devletsel bir
hani ürün pazarlamak zor bir sistem olduğu için aslında ilk odaklanacağımız nokta ortaklıkları. Burada örnek
verdiğim Vitado e STP'ler bu şekilde buradan veri abuzundan araştırmacı istediği veriyi buradan satın alabiliyor. Aldıktan sonra
da sorgu başlatılıyor ve bu sorguda 10 tane yetkilendirdiğimiz yetkili kurum buradan eee kurallara göre eğer bu
sistem gerçekten kurallara uyuyorsa onayını verip bunun da bir itiraz süreci başlatılıp kurumlar istediği zaman bu araştırmayı durdurabiliyor. Bu eğer
kurumlar tarafından onaylandıktan sonra eee açılıp eee emanete giden para kullanıcılara aktarılıyor.
Şöyle başlatayım. Evet. Erf dev ya
[kahkaha]
yapıyor ya.
Sunumdan [homurdanır] kestiler de gelir mi o zaman size?
Evet. Ben çektim bayağı. Sen seni video kayd alırken bile çektim. Fatma kameraman içerik ya. Söylemek istedik mi yapıyor?
Kim? Benim mi?
E arkadaşım etiliyor. Oradan sıra çok iyi yapıyor ama çok token alıyorsun onu kepata MC.
Hı hı. Takır takır yapıyor.
O zaman arkadaşlar finalin 4. günü Kayseri'den iki takımı finale yerleştiriyoruz. İlk abi çok güzel ol inşallah. Ya
siz de biz ilk üçe girersek Kayseri blok zincir cennet olur. Başkent. Aynen. Direkt başkent başkent.
E zaten böyle hedefleri var arkadaşımızın. Harf böyle bir hedefi var. Fazladan bas.
Kayseri blocker başkenti. Bakın yapay zekanın başkenti San Fransisco olabilir.
Başka bir yer olabilir ama blok zincirin başkenti Kayseri. Kayseri olmak zorunda.
Türkiye'nin başkenti hadi o Ankara. [kahkaha] Ankara abi. Güzel bir ikinciyiz orada. İkinci oldum [kahkaha] yani.
İşte bu ya. Hoşça kalın.
Görüşmek üz kaldırmışlar mı?
Göndermedin diye su speakersını.
Hadi bir yer. Oo işte Kayseri Kayseri'den Singapura işte bu be. [kahkaha] Kayseri zincir başım.
Evet arkadaşlar
[kahkaha]
çok geç tabii ki.
Tamam. Normalde burada kuriyeyi aktarmamız gerekiyor. Ardından kuriye kendisinde başlatıyor. Sonra biz Raspberry tarafına bir kod çalıştırıyoruz.
Çalıştırdığımız kod burada sıcak. İyiyim. Şu an bu da senin. Aynen. Birlikte vloglanıyoruz. Tamam.
Mikrofon kaydı alıyor mu bilmiyoruz. Umarım mikrofonda vardır. Çok güzel. Hangisine bakacağım?
Şaşı gibi hissediyorum. Merhaba arkadaşlar. Bugün eeeyiz.
Bu da bu da göster. Kendini göster. Evet.
Hayır. Kendini mi çekin? Of ya. Hadi göster. Burayı koyacağız.
Kapat.
Merhabalar perşemb
bundan sonra sadece Tekfest İstanbul'a yok biz ilk yıl gelmedik pardon abi ist
şuna baksana İstanbul Şanlıurfa mı Ben
canım kalırsan ikisi de biri gelis ve birlikte
bir girdik.
Biz girdiğimizde buralarda yok.
E İstanbul tayfa'dan İstanbul Tayfa'dan kalan takımlar. Bir biz varız var. Sonra bir de şey Arfdao da var.
Var mı? Aynen. Aynen. Ömergilerde ilerideler. Hadi görüşürüz. Onlara da baskın atalım mı?
Onlar da baskın atalım. Hadi gel atalım.
Arkadan arkadan.
[kahkaha]
Evet. Josef dur şuradalar. Gel.
Biz bir anda kaybolduk çünkü bizi çağırdılar.
Şu an YouTube'a çıkıyorsunuz.
Görü alayım mutfakta.
alabilir miyim acaba? Vereceğim onu. Ben vereceğim.
And this body has access to everything that the does and they can make sure that the ad has only done what supp and has tempered anything.
Any questions?
Çözemedim. Sebili
evet arkadaşlar tekme umarım kafalarımız gözüküyordur.
Ekrana göstersene. Belki kendini görürsün. Alandayız. Şöyle. Evet. Hoşça kalın.
Evet arkadaşlar hoş geldiniz. Alanda kalabalık.
insanlar niye insanlar yağmur durduğu için gitmek istedik galiba alandayız sana kendini göstereceğim
açamadım ya biraz beklettik neyse kendini görm ne diyor aile
var arkada yetkili biri var sanırım Ümhan el salla.
Belki şu an göbeğinizi çekmeye dolabı ya.
E evet arkadaşlar şimdi öğrencilerimizin sunum başlamak üzere. Galibahanlarında bir iki kişi var. E onların sunumunu çekmeye gidiyorum. Destek olacağım.
Bakalım nasıl olacak. Oğlum video niye açılmadı ya?
Cihazda açıldı herhalde de ekrana yazsana abi. Gösteriyor.
Yok etmek içiniz yükseltme mekanizmasız devre şeklinde
bir araçla başladık. Bu aracımız sadece hareket edebiliyor ve az miktarda görüntü işleyebiliyor. İlaçlama yapamıyordu. Sonrasından mühendislik
tasarım döngüsü içeriğinde projemizi geliştirerek yarı finalde ulaştığımız antenle yükseltme ve ilaçlama mekanizmasına ulaşan kapaksız kap
kullandığımız ilaçlama için bu şekilde bir tasarıma ulaştık. Ardından kendimizi geliştirerek yarı finalde jüriden aldığımız dönüşlerle projemizi
geliştirdik. Örneğin jüriden aldığımız bir geri dönüş üzerine çizgi izlemeyi kapatmaması için çizgi izlemelerine bir fırça ekledik.
Ayrıca uyalı ledlere arkaya harici bir ilaçlama hazmesi gibi özellikler de ekleyerek arkadaşımın gösterdiği
ulaştırdık robotumuzu. Ticarileşme potansiyeli. Robotumuz ticarleşme potansiyeli açısından gerçekten iddialı bir robottur. Hatta bu konuda bir ödüle de talibiz. Bunu söylemek isterim.
Robotumuz zaten artık hazır. Önünüze bir hayal olmaktan çıkı şöyle anlatabilirim aslında burada
görmüş olduğunuz gibi nasıl olmuşuz ya. Ser karnım
ağrıyor ya. Öyle arkadaşlar balık yolculuk.
Merhaba. Yorulduk ya. Şampiyonlarımıza bak.
Fatma alamadı. Fatma e Kayseri sesimin sonuna baktı. Yapacak bir şey yok
ama güzel keyifli geçiyor. Sen ne düşünüyorsun Er? Bugün mutluyum. Bir sürü şampiyon aldık.
Tekte beni en çok meten şey eşanton. Özellikle kaliteli eşant.
Eşant liderimiz kim abi? Onu da bir söyleyelim.
Joseph Faar kendisine Joseph Faby çok önemli değil bu.
Al bakalım. Ne dediniz acaba? Ne sürpriz? Sen onları boş ver. Ben mi?
Evet. Evet.
Şey Uğur Böce Uğur Böceği takımın kesimlerini merak ediyorum. E çocukları çocukları tebrik etmeye yarın geleceğim standart inşallah.
Bay bay.
Urfa'ya özel bir şey var mıydı ya? İşte keb ne kebabı yediğimizi de bilmiyorum bu arada ya. Kebabı, domates kebabı vardı
ama sade olanlar Urfa mıydı, Adana mıydı? Onu ayıracak anat.
Urfa sokakları Fatma'yla. Urfa Fatma'yla. Tamam. Çok güzel bir lise var.
Kayseri lisesinden güzel olmasın. Yok lise değil başka bir şey.
Kayseri lisesi gibi benziyor. Evet. Ayah tekrarısı nasıl acısı?
Bu nasıl bir çiğköfte yiş? Adısı güzel. Çiğköfteyi çatalla yiyor ya. Öyle yedim.
Evet. [homurdanır] Ayıp olmasın diye biraz yedik. Çok iyi bu arada.
[kahkaha] Ama çok yek ama çok iyi değil mi acısı? Direkt acı acı hani zombi de çıkışı var diye sorduruyor yani.
Umunda değilim. Of çok iyi. Denizdeki begüme kitlenmiş bir görev.
Aykutmas neydi buraya?
Derdosta. Adı beni çekti.
Bu da Google Maps arasında savaş çıkmış anlaşıldı. 0.2 puan var aralarında.
Onun kamerası nereden dönüyor? Dön dönmüyor ya. Dönüyor oğlum.
Kapat kaçar ver.
Tamam al sen çek ya. Mezeleri bitirdiniz. Gerçekten mezeleri bitirdiniz ya.
Gelmeden önce mezeyle doyarsın. Bir lokma yiyemedik. Yuh yani. Hele çç köfte hiç yiyemedik.
Canım Ege de alıştı ya böyle yap oğlum. Ege'de akşam yemeğimiz buydu zaten vallahi ya.
Buraya geldik çok mutluyuz.
Yemin ediyorum buranın maydanozu daha lezzetli. O de tatsızdı.
Allah bizim adam az. Tam az mı tam?
Az tam fark eder mi ya?
Siz bir tam al. Tam al. Tam mı? Tam olsun ya. Tamam. Siz de yersiniz. Yeriz. Yeniletsek ya.
Abi çi köftesi değil mi? Düzgün al lan. Bir tane komple alalım. Ciğer isteyen tanısın.
Çeksene bir lan. Hepsini al çeksene. Çek.
Nasıl ciğer? Nasıl bir risk alırsın? Çok güzel.
Hadi yiyin artık ya. Eren ciğer çok güzel. Y da ciğer yiyeceğim. Fasulye falan.
Adana da bence. Urfa mı bu?
bence. [kahkaha] Allah oğlum geçenki neydi oğlum bu?
Ciğer et sevmediğim için kötü geldi. Overated geliyor bana. Güzel bir şey düşün.
Overed geldi ama yumuşacıktık da şundan al bir birazcık bir tane ağzıma hala hayvansal bir
şuna baksana tavuk için porsiyonu. İlk kez görenler tane porsiyon olsa şunun yarısına şöyle veriyoruz yani şu
kadarına. Bir de altına pilav koyuyorlar yalandan.
Ona veriyoruz. Aha iğ.
Evet arkadaşlar parlıyor ama harika değil mi? Güzel. Çok güzel.
Arkadaşlar tavuk yiyorum. En lezzetli tavuk.
Evet dün en lezzetli tavuk c oğlum şunu bölsene bana. Normalde lezzetli biraz bana sınırsız çöfte geliyor.
Normalde çiğköfteyi beğendik. Hı hı. Lezzet hissetmem. Hacının inanılmaz tadı.
Gerçekten ücret yazıyor sanıyorduk ama menü de yok.
Evet arkadaşlar başı. Evet gerçekten 4.9 hatta 5 ya burası.
Ben şöyle uzaktan gördüm bir bağ kurdum burayla. Versin şu köfteye bakın. Yan da kötü değildi şimdi hakken.
Yan taraf da iyi. Urfa'da kötü bir yer yok. Burayı izliyorduk yani. Evet.
Bence buradaki her şey güzel ya. Genel olarak Google'lar da iyi. Of. Olama mı?
Çok balıktan yedik ya. Bitsin diad Eren acıkmış galiba.
Çok iyi değil miydi? Çok iyiydi. Tavuklar falan. Şuna bakın ya. Bitti bitti.
Süpürdük. 10 üzerinden. 10 üzerinden 12 falan yok.
5 üzerinden yarıya bölsene. [kahkaha] Ben bölemedim. 7 dedim.
Bence de 10 üzerinden 10. Çok güzel. Hı. Google yorumlarında olduğu kadar var mı?
Hadi fotoğraf çekim batalım. Künefe gelince Google yorumlarda görebilirsiniz arkadaşlar. Yorumlara fotoğraf mı? Evet.
Fatma'nın videosuna da çıkıyorsunuz.
[kahkaha]
Merhabalar. Nasıl geçti?
Öyle arkadaşlar. E Ulfa sokak lezzetleri devam ediyor.
Künefeyi yiyemedik çünkü Derdo ustamızda künefe kalmamış. Çünkü Antep sıvı yağları bitmiş. E ama yine eminim Derdaya geleceğizdir gitmeden önce.
Neyse şimdi de şılık tatlısı yemeye gidiyoruz. Meşhur Bursa'nın öyle. Hoş gö.
Evet şimdi şılık tatlısı için paşama geldik.
Koydu mu yaşam? [kahkaha] Paşam şık burada yenecek.
Öyle hoşça kalın arkadaşlar. Şu bana parayla yaptı.
Şıllık tatlısı. Şıllık tatlısı çok güzel.
Evet. Hemen tadını tasteyim. Hadi arkadaşlar as pardon.
Hemen geliyor. Tek atayım mı? Ben sana yedirebilir miyim? Hadi yedir kız ama yarıya böyleim.
Tamam ben yedireceğim.
[boğazını temizler]
Evet.
Oğlum şıldık hakaret değil mi lan? Ben Kayseri'de hakaret olarak kullanıyorum. Öyle zaten. Ne yapıyorsun?
Çok güzel ya.
Sevmedin değil mi? Lavuks sen çok hafif, çok güzel bir tatlı. Ateşte fısı tadı geliyor. Bol bol olmaz ya.
Canın çeker ama abi adam
biraz süte bandırılmış ekmek tadı geliyor.
Fena değil. Güzel yenir. Ama künefe daha iyi.
Aslında öyle zaten. Hı hı.
Kap hamuruymuş ama dediğim gibi künefe daha iyi.
Evet. Künefeler güzel ama yine de sokak lezzetleri devam edecek. Başka bir zamanda künefeyle.
Evet arkadaşlar son tabağımız.
Evet Ereninkini paket yaptırıyoruz. Ayrullah yemedi bir tane bıraktım. Açıkçası güzel. Ben şerbetli tatlı sevmem
normalde ama gayet iyiydim. Şu an midem bulanıyor. O yüzden sona kalabalık.
Ben tam bir porsiyondan tam bir tane bıraktım. O da nazar boncu değil.
Yani ileride Fatma'nın bir arkadaşı tatlıcı falan açarsa yani açın yani.
Yerim yemekten daha çok yerim. Ne olur algılamamış. Olabilir.
Sall salla
[kahkaha]
oğlum salla salla
[kahkaha]
kafasından. Kültür ve Turizm Müdürlüğüymiş.
Şanlıurfa.
Ha evet Şanlırfa sürekli lezzetleri devam ediyor. Burası da ne?
Ne burası? Ne?
Hani bahçesi.
Ha bahçesi. Kültür ve turizmin lise var bak. Şu lise de gidiyor.
Bu da liseymiş. Ünlü. Aa duvarlar ne git. Atmayı 0.3. Burası da lise arkadaşlar.
Şanlıurfa Lisesi olmalı. E meslek lisesi. Meslek lisesi.
Meslek ve Anadolu İmam Hatip Mesleki ve teknik. Kapısı güzel. Kapısı güzel.
Bir şey yok ya. Bak bak bak. Kapısı güzel.
Hadi Fato. Hadi bak bak bak onu.
Sivri olmazsan delici olamaz.
Evet. Düşecek misin? Ne misin?
Ama siyah durağın arkasında gün de bitti arkadaşlar. Hoşça kalın. Bir dakika dur. Tabii ki.
Hoşça kalın. Hoşça kalın.
