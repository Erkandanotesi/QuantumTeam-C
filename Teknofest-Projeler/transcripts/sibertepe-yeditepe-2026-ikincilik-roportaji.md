# Yeditepe Üniversitesi Öğrencilerinden İnternetin Güvenliğine Blokzincir Kalkanı!

| Alan | Bilgi |
| --- | --- |
| **Kanal** | Yeditepe Üniversitesi |
| **Yayın Tarihi** | 2026-11-05 |
| **Süre** | 08:24 |
| **İlgili Yıl(lar)** | 2026 |
| **İlgili Proje(ler)** | [Sibertepe (2026)](../projects/2026-blokzincir/kazananlar/02-sibertepe.md) |
| **YouTube Bağlantısı** | [https://www.youtube.com/watch?v=lGreMbkORQk](https://www.youtube.com/watch?v=lGreMbkORQk) |
| **Ham JSON** | [sibertepe-yeditepe-2026-ikincilik-roportaji.json](../raw/youtube-transcripts/sibertepe-yeditepe-2026-ikincilik-roportaji.json) |

## Özet

TEKNOFEST 2026 Blokzincir Yarışması 2.'si SiberTEPE takımının Yeditepe Üniversitesi resmi röportajı. Stajlarda fark ettikleri DNS ve DHCP saldırılarına karşı ~1 yıllık geliştirme sürecini, merkezi tek hata noktasını dağıtık nodlara taşıma mantığını ve Sanayi Bakanlığı / SSB ile ticarileşme görüşmelerini aktarıyorlar.

## Önemli Alıntılar ve Jüri / Rapor Çıkarımları

- **Problem Seçimi / Fikir Doğuşu:** Staj deneyimlerinden doğan, 2016 DNS saldırısı (Netflix/Facebook kesintisi) gibi gerçek kritik altyapı açığına odaklanan B2B/devlet kurumu problemi.
- **Neden Blokzincir / Mimari Seçimi:** 1983'ten beri merkezi olan DNS/DHCP adres defterindeki tek hata noktasını (single point of failure) değiştirilemez çoklu düğüm mutabakatıyla ortadan kaldırmak.
- **Jüri Soruları & Değerlendirme:** 17.600 başvuru içinden 30 finaliste kalma ve kurum/savunma sanayii ölçeğinde uygulanabilirlik vurgusu.
- **ÖDR / KTR / Sunum Taktikleri:** En az 1 yıl boyunca kesintisiz AR-GE yapmak, tüketici yerine kritik devlet/kurum altyapısına odaklanmak ve ticarileşme yol haritası sunmak.

### Öne Çıkan Alıntılar

> "DNS ve DHCP tarafından gelen siber saldırılar çok gizli ve tespit edilmesi zor saldırılardır; yaptığımız stajlarda fark ettik."
> "Tek bir merkezde tutmak yerine farklı bölgelerde ve farklı nodlar üzerinde tuttuğumuz için bir taraf bozulduğu zaman diğer nodlar tarafından kontrol edilip önüne geçiliyor."
> "Şu anda Sanayi Bakanlığıyla ve Savunma Sanayii Genel Başkanlığıyla iletişime geçiyoruz; 2027'de şirketler, 2028'de global kullanım hedefliyoruz."

## Ham Transkript

Orada çıkar şey bir çıkar gerek yok
zaten şey ol bir ş
parayı çıkartacağım gibi aracın olacak yaman Tam
ya daha yeni başladık zaten. Daha model eğitimi falan yapmadık. Yalan ne zaman çıktı?
Kendiminkine bağım.
Şöyle karşılaştırma falan koydum.
haft normalde şey
bir şey şey
Biz yaklaşık bir yıldır bu proje üstüne çalışıyoruz. eee DNS ve DSP tarafından gelen siber saldırılar çok gizli ve eee
tespit edilmesi zor saldırılardır. Biz de bu sorunu fark ettik. Eee yaptığımız stajlarda fark ettik daha çok ve bunu
düzeltebilecek eee onarabilecek bir sistem geliştirmeye çalıştık. Eee bu sistemi geliştirmeye başladıktan sonra da Teknofest yarışmasını fark ettik ve
oraya katılmak istedik. Orada da ikincilik derecesi elde ettik. Yaklaşık bir yıldır da bu projeyi geliştiriyoruz okulumuzla beraber.
Hı hı. oldukça yoğundu. Hem hazırlanma süreci hem de Teknofest'te gittiğimiz dönem çok yoğundu. Hazırlanma sürecinde çalışmadığımız gün yoktu. Her gün
okuldan sonra akşam belki sabahlara kadar çalışıyorduk. Çünkü şu an dünyada olmayan bir projeyi getirmeye çalıştık.
Bir sistem getirmeye çalıştık. Bu güvenliği eklemek eee bizim çok zamanımızı ve emeğimizi de aldı. Hı hı.
Teknofest'e gittiğimizde de sabah eee mesela gidiyorduk 6'da, akşam dönüyorduk 10'da. Orası da oldukça yoğundu.
Hı hı. Çok güzeldi ama her şey.
Yani bizimkisi tam sizin bilgisayarınızla odaklı bir şey değil.
Biz bu güvenlik sistemini kurumlar için yaptık. Özellikle devlet kurumları, büyük holdingler, büyük şirketler kendi
DNS ve eee DSP altyapılarını korumak için eee bu sistemi kullanacak ve dolaylı yoldan her vatandaşı etkileyecek
bir sistem. Eee, şu an bizim sistemimiz 1983'ten beri kullanılan DNS sistemine bir güvenlik katmanı ekliyor ve bu
güvenlik katmanı sayesinde merkezi olan bir sistemi merkeziyetsiz bir yapıya taşıyarak, eee, gelen saldırıları, o
sinsi, siber saldırıları engellemiş olacağız. Şimdi DNS'i şöyle özetleyelim.
DNS siz mesela internete girdiğinizde aradığınız adrese ulaşmanızı sağlayan sistem. DSCP denen sistem de internete
girdiğinizde size otomatik bir numara atayan sistem, IP atayan sistem. Biz bu iki sistemi birleştirip blok zincir
tabanlı bir sistemde güvenlik olarak tutmak istedik. Peki bu blok zincirine normal bir veri tabanından farkı ne? Biz
tek bir merkezde tutmak yerine bu bilgileri farklı bir sürü adreste tuttuğumuz için, farklı bölgelerde tuttuğumuz için siber saldırıların eee
tek bir merkeze gelmesini ve sistemi çökertmesini engelliyoruz. Hani bir eee siber saldırı olduğunda sistem ayakta
kalmaya devam edecek ve blok zincirin kuralı hani değiştirilemezlikten dolayı bir siber saldırı olduğunda biz onun eee
gerçekleştiğini ve değiştiğini anlayabileceğizim.
2016 yılında eee bir saldırı gerçekleştiriliyor. Bu saldırının sonucunda çok büyük şirketler Netflix gibi, Facebook gibi şirketler 3-4 saat
boyunca erişime kapanıyor ve bu hacklenmemelerine rağmen yani bir saldırı olmamasına rağmen gerçekleşiyor.
Olmasının nedeni de DNS yani adres defterinin ortaya çıkmasından dolayı böyle bir sistem gerçekleşiyor. Böyle bir sorun gerçekleşiyor. bizim
yaptığımız sistemde ise bu DNS'i yani bu adres defterini farklı bir blockchain, blok zincir yapısıyla şifreleyip bir
bozulma ya da bir farklılaşma gerçekleştiği zaman eee bunun önüne geçerek bu sıkıntıların önüne geçmeye amaçlıyoruz. Şöyle söyleyeyim. Az önce
dediğim gibi adres defterinde eee bozulmalar gerçekleştirilebiliyor. Bazen kişilerin eline geçtiği zaman sıkıntılar gerçekleşebiliyor. Bizim yaptığımız
sistemde ise eee bu adres yapılarını biz farklı farklı bölgelerde ve farklı farklı nodlar üzerinde tuttuğumuz için
bir taraf bozulduğu zaman diğer nodlar tarafından kontrol edilip bunun önüne geçiliyor. Yani yaptığımız sistem bir zincir yapısına benziyor. zincir
yapısındaki bir halka koptuğu zaman bu halkanın koptuğu anlaşılıyor ve bunun sonucunda farklı halkalar farklı yapılara geçiliyor ve onların üzerine
ilerleme geçiliyor. Bunun sonucunda da hacklenmenin öne geçirmiş oluyor. Eee tabii ki de şu anda zaten yaptığımız sistemin ana amaçlarından biri startuplaşmak, şirketleşmek ve bunun
sonucunda da kendimiz şu anda Sanayi Bakanlığıyla eee iletişime geçiyoruz.
Savunma Sanayi Genel Başkanlığıyla iletişime geçiyoruz. onlarla belli başlı toplantılar gerçekleşiyoruz ve büyük ihtimalle onlarla ortaklaşır bir şekilde
ilk başta küçük şartlı şirketler üzerinde, sonra ülke genelinde ve en sonunda da dünya genelinde yayılacak bir şekilde şifreleme mekanizması kurmayı
planlıyoruz. Eee, gerçekten çok büyük ve çığır açıcı bir proje ve bunun sonucunda da çok büyük şeyler olacağına inanıyorum.
Eee, dediğimiz gibi tam olarak tüketici derken şirketlerden bahsediyoruz. eee şirketlerin kullanımına ise şu anda ilk şirket katmanında 2027'lerin ortalarına
doğru eee ülke kapsamında 2020'nin sonunda doğru ve dünya kapsamında ise 2028 yılında olacak şekilde düşünmekteyiz.
Ben birazcık eee takımda çalışan arkadaşlarımız 4 kişi, takım danışmanı şey 3 kişi, takım danışmanıyla beraber 4 kişiyiz. O
şekilde bir ilerliyoruz ve gerçekten çok yorucu bir maratondu bizim için başlangıcından sonuna kadar. Yarışma heyecanı da zaten ayrı bir hava kattı
bunun üzerine. Çok güzel bir ortamın içine gittik. Eee ve çok keyifli, sıkıntısız bir şekilde ilerleme gerçekleştirdik ve ödülümüzü de elde etmiş olduk.
Kaç?
17.000 kadar bir başvuru oldu. 17.600 olması lazım bir başvuru gerçekleştirildi proje üzerine. Eee bunun sonucunda tabii ki sene boyunca elemeler gerçekleştirildi birden fazla.
En sonunda 30 kişilik bir eleme gerçekleştirdikten sonra 30 kişiye ulaştı. Finalist takım olarak 30 kişinin içinden de ikinci olduk. Eee, insanların
veri defterleri ile alakalı zaten kendileri çok fazla kullanmayacak ama bireysel kullanımdaysa, eee, girdikleri sitelerde, normalde okuyabilecekleri
sitelerde, HTTP sistemlerine girdikleri zaman sitelerde dikkatli bir şekilde girmeleri gerektiğini söyleyebilirim.
Bir bilgilerini yazmamaları gerektiğini söyleyebilirim. güvendikleri yerler dışında kendi bilgilerini başkalarıyla paylaşmamaları gerekiyor. eee bunları
söyleyebilirim ve siber güvenlik açısından dediğim gibi projemiz çok büyük bir önem taşıyor.
