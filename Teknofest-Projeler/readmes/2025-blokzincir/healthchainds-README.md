# HealthChainDS: Sağlık Hizmetleri için Blokzincir Tabanlı Bağış Sistemi

## Proje Amacı

HealthChainDS, sağlık hizmetlerine erişimde fırsat eşitliğini teşvik eden, şeffaf ve güvenilir blokzincir tabanlı bir bağış platformudur. Projenin ana amacı, sağlık bağış süreçlerini şeffaf, güvenilir ve erişilebilir hale getirerek sınıfsal eşitsizlikleri azaltmak ve sağlık hizmetlerine erişimde fırsat eşitliğini artırmaktır.

Bireyler, tıbbi masraflarını karşılamakta zorlandıklarında, HealthChainDS üzerinden güvenli ve anonim şekilde bağış alabilirler. Blokzincir teknolojisi ve kriptografik doğrulama sayesinde, tıbbi kitlesel fonlamada güveni artırmayı, dolandırıcılık, şeffaflık eksikliği ve fonların kötü yönetimi gibi geleneksel bağış platformlarında sıkça karşılaşılan sorunları çözmeyi hedefliyoruz.

Topluluk odaklı, yenilikçi ve benzersiz bir merkeziyetsiz otonom organizasyon (DAO) modeliyle çalışan HealthChainDS, sağlık hizmetlerine erişimde eşitliği kolaylaştırır. Sağlık kuruluşları, doğrulanmış açık adresler ve dijital olarak imzalanmış belgeler aracılığıyla bağış taleplerini başlatır, böylece kampanyaların gerçekliği garanti altına alınır.

Sistem, hastaların özel verilerini ifşa etmeden finansal ihtiyaçlarını kanıtlamak için Büyük Dil Modelleri (LLM) ve sıfır bilgi ispatları (ZKP) kullanır. Bağışçılar, blokzincir üzerinden sağlanan kapsamlı dokümantasyon ve operasyonel şeffaflık sayesinde bilinçli bağış kararları verebilir, kampanyaların yetkili tıbbi kurumlarca imzalandığını kontrol edebilir.

HealthChainDS, geleneksel bankacılık sistemlerine kıyasla çok daha düşük işlem ücretleriyle küresel bağış imkanı sunar, uluslararası katılımı ve dayanışmayı teşvik eder. Bağışçılar, anonimliklerini korurken fonlarının nasıl kullanıldığını tam şeffaflıkla izleyebilir; açık blokzincir defteri sayesinde sağlık kuruluşlarının denetimi sağlanır.

Akıllı kontratlar, bağış toplama, güvenli dağıtım ve hedefe ulaşılamazsa iade süreçlerini otomatikleştirerek hem bağışçıların hem de hastaların haklarını korur. Kamu anahtarı ve cüzdan sistemleriyle güvenli ve gizliliği koruyan ödeme süreçleri garanti edilir. Böylece HealthChainDS, sağlık sektöründe şeffaflık, hesap verebilirlik ve verimliliği artırarak küresel ölçekte sağlık hizmetlerinin iyileştirilmesine ve eşitliğe katkı sağlar.

Bu çözüm, sağlık kurumlarıyla iş birliği ve doğrulanabilir kimlik yönetimi gerektirir ve Ethereum, Solana gibi çeşitli blokzincir ağlarında sorunsuz çalışabilir.

---

## Gereksinimler ve Ortam Kurulumu

### Geliştirme Ortamı için Zorunlu Araçlar

- **Ganache**: Yerel bir Ethereum blokzinciri simülatörü. Akıllı kontratları test etmek ve geliştirmek için gereklidir.
- **MetaMask**: Tarayıcı eklentisi olarak çalışan bir Ethereum cüzdanı. DApp'lerle etkileşim ve test ağlarına bağlanmak için kullanılır.

### Neden Gerekliler?
- **Ganache** ile kendi bilgisayarınızda hızlıca bir Ethereum ağı başlatabilir, akıllı kontratları risksiz şekilde test edebilirsiniz.
- **MetaMask** ile bu yerel ağa bağlanıp, gerçek bir kullanıcı gibi işlemleri (bağış, imza, çekim) test edebilirsiniz.

### Ganache Kurulumu ve Kullanımı
1. [Ganache'ı indirin](https://trufflesuite.com/ganache/) ve bilgisayarınıza kurun.
2. Ganache'ı başlatın ve "Quickstart" ile yeni bir workspace oluşturun.
3. Ganache arayüzünde, size 10 adet test hesabı ve özel anahtarları ile birlikte bir yerel blockchain sunulur.
4. Her hesabın adresini ve özel anahtarını görebilirsiniz.

### MetaMask Kurulumu ve Ganache'a Bağlanma
1. [MetaMask'ı indirin](https://metamask.io/) ve tarayıcınıza ekleyin.
2. MetaMask'ı açın ve "Import Account" seçeneğiyle Ganache'daki bir hesabın özel anahtarını kullanarak bir test hesabı ekleyin.
3. MetaMask'ta "Ağlar" bölümünden "Özel RPC" veya "Custom Network" ekleyin:
   - Ağ Adı: Ganache
   - RPC URL: `http://127.0.0.1:7545` (Ganache'ın varsayılan portu)
   - Chain ID: 1337 (veya Ganache arayüzünde gösterilen ID)
   - Para Birimi Sembolü: ETH
4. MetaMask'ı bu ağa geçirin ve eklediğiniz test hesabını seçin.

### Akıllı Kontratları Dağıtma
```bash
cd SmartContracts
truffle compile
truffle migrate --network development
```
> `truffle-config.js` dosyasında development ağı için RPC URL'sinin `http://127.0.0.1:7545` olduğundan emin olun.

### Frontend'i Çalıştırma
- `FrontEnd` klasörünü bir HTTP sunucusunda çalıştırın (ör. VSCode Live Server, Python SimpleHTTPServer, http-server npm paketi).
- Örnek:
```bash
cd FrontEnd
npx http-server
```
- Tarayıcıda `http://localhost:8080` adresine gidin.

### Kullanım
- MetaMask ile Ganache ağına bağlı olduğunuzdan emin olun.
- Ana sayfadan kampanyaları görüntüleyin, rolünüze göre filtreleyin.
- Yeni kampanya oluşturun veya mevcut kampanyalara bağış yapın.
- Kampanya detaylarında imza atın, fon çekin veya iade alın.
- Tüm işlemler blokzincir üzerinde şeffaf ve güvenli şekilde gerçekleşir.

---

## Proje Modülleri

### 1. AI (Yapay Zeka)
- **Amaç:** Belgelerin otomatik olarak analiz edilmesi, hasta ihtiyaçlarının doğrulanması ve ZKP için veri hazırlanması.
- **İçerik:**
  - `parse_document.py`: Belgeleri işleyip anlamlandıran ve LLM tabanlı analiz yapan Python scripti.
  - `document_analyzer_gui.py`: Basit ve modern bir arayüzle belge analizi yapmanızı sağlayan, tkinter tabanlı bir GUI uygulaması. Kullanıcıdan bir belge seçmesini ister, ardından LLM ile analiz edip sonuçları etiketli ve okunaklı şekilde ekranda gösterir.
  - LLM ve ZKP entegrasyonu için temel altyapı.

> **Gelecekteki Plan:**
> Belge analizinden elde edilen sonuçlar, ZKP (Zero-Knowledge Proof) modülüne iletilecek ve burada bir kriptografik ispat (proof) üretilecektir. Bu ispat, kampanya oluşturma sürecinde gizlilik ve doğruluk sağlamak amacıyla kullanılacaktır.

#### Belge Analiz GUI'si Kullanımı

1. Gerekli bağımlılıkları yükleyin (örn. `pip install -r requirements.txt`).
2. Komut satırında `AI` klasörüne geçin:
   ```bash
   cd AI
   python document_analyzer_gui.py
   ```
3. Açılan pencerede "Belge Seç" butonuna tıklayın ve analiz etmek istediğiniz resmi seçin.
4. Sonuçlar, modern ve sade bir arayüzde, aşağıdaki gibi etiketli olarak gösterilir:

   - **Ad Soyad:** Belgeden çıkarılan isim
   - **Maaş (₺):** Belgeden çıkarılan veya tahmin edilen maaş (Türk Lirası cinsinden)
   - **Orijinallik Skoru:** Belgenin özgünlük ve doğruluk puanı (0-100 arası)

Örnek çıktı:

```
Ad Soyad: John Doe
Maaş (₺): 210000
Orijinallik Skoru: 92
```

Arayüz, HealthChainDS logosu ve renkleriyle uyumlu, sade ve modern bir tasarıma sahiptir. Sonuçlar her zaman etiketli ve kolay okunur şekilde sunulur.

### 2. FrontEnd
- **Amaç:** Kullanıcıların (bağışçı, hasta, yönetici, doktor) kampanya oluşturma, listeleme, bağış yapma ve fon çekme işlemlerini kolayca gerçekleştirebileceği modern ve kullanıcı dostu bir arayüz sunmak.
- **İçerik:**
  - `index.html`: Ana sayfa, öne çıkan kampanyalar ve rol tabanlı filtreleme butonları.
  - `campaigns.html`: Tüm kampanyaların listelendiği ve filtrelenebildiği sayfa.
  - `create_campaign.html`: Yeni kampanya oluşturma formu.
  - `campaign_details.html`: Kampanya detayları, imza ve bağış işlemleri.
  - `assets/js/`: Tüm sayfalar için modern ve modüler JavaScript dosyaları.
  - `assets/css/`: Her sayfa için ayrı, modern ve responsive CSS dosyaları.

### 3. SmartContracts
- **Amaç:** Bağış kampanyalarının, fon yönetiminin ve imza süreçlerinin blokzincir üzerinde güvenli ve otomatik şekilde yürütülmesi.
- **İçerik:**
  - `CampaignManager.sol`: Yeni kampanya oluşturma ve kampanyaları yönetme kontratı.
  - `Campaign.sol`: Her kampanya için ayrı, hasta, yönetici ve doktor imzalarını ve fon akışını yöneten kontrat.
  - `migrations/`: Truffle ile dağıtım scriptleri.
  - `test/`: Akıllı kontratların birim testleri.
  - `truffle-config.js`: Truffle yapılandırması.

### 4. Web3
- **Amaç:** Frontend ile akıllı kontratlar arasında güvenli ve kolay etkileşim sağlamak.
- **İçerik:**
  - `campaignManager.js`: Kampanya oluşturma ve listeleme işlemleri için Web3 fonksiyonları.
  - `campaign.js`: Bireysel kampanya işlemleri (bağış, çekim, imza, iade) için Web3 fonksiyonları.

### 5. ZKP (Zero-Knowledge Proof)
- **Amaç:** Hastaların finansal ihtiyaçlarını gizlilikten ödün vermeden kanıtlamak için ZKP altyapısı.
- **İçerik:**
  - ZKP entegrasyonu için temel dokümantasyon ve örnekler.
  - LLM ile ZKP'nin birlikte çalışmasını sağlayan altyapı.

---

## Katkı ve Geliştirme
- Projeye katkı sağlamak için pull request gönderebilir veya issue açabilirsiniz.
- Her modül için ayrı dokümantasyon ve örnekler klasörlerde mevcuttur.

---

## Lisans
MIT