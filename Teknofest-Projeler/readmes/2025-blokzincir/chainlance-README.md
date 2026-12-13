# ChainLance - Web3 Freelance Platform

<div align="center">
  <img src="public/c.png" alt="ChainLance Logo" width="200"/>
  
  [![License](https://img.shields.io/badge/License-Proprietary-red.svg)](LICENSE)
  [![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
  [![React](https://img.shields.io/badge/React-19-blue.svg)](https://reactjs.org/)
  [![Blockchain](https://img.shields.io/badge/Blockchain-Ethereum-orange.svg)](https://ethereum.org/)
  [![AI](https://img.shields.io/badge/AI-Powered-purple.svg)](https://openai.com/)
</div>

## 🚀 Genel Bakış

ChainLance, blockchain teknolojisi, yapay zeka ve merkezi olmayan finansı birleştirerek en güvenli ve verimli freelance pazar yerini oluşturan devrimci bir Web3 destekli freelance platformudur.

### ✨ Temel Özellikler

- **🔐 Blockchain Escrow**: Akıllı sözleşme escrow ile güvenli ödemeler
- **🤖 AI Destekli Eşleştirme**: Mükemmel müşteri-freelancer eşleştirmesi için gelişmiş AI algoritmaları
- **⚖️ AI Anlaşmazlık Çözümü**: AI analizi ile otomatik anlaşmazlık çözümü
- **🌐 IPFS Entegrasyonu**: Merkezi olmayan dosya depolama ve portföy yönetimi
- **💬 Gerçek Zamanlı İşbirliği**: Yerleşik sohbet ve proje yönetimi araçları
- **📊 Gelişmiş Analitik**: Kapsamlı dashboard ile içgörüler ve metrikler
- **🔒 Gelişmiş Güvenlik**: Blockchain doğrulaması ile çok katmanlı güvenlik

## 🏗️ Mimari

```
ChainLance/
├── 📁 contracts/          # Akıllı Sözleşmeler (Solidity)
│   ├── Escrow.sol         # Ana escrow sözleşmesi
│   ├── DisputeOracle.sol  # AI oracle arayüzü
│   └── ChainLanceToken.sol # Platform tokeni
├── 📁 backend/            # Node.js/Express API
│   ├── src/services/      # AI & İş Mantığı
│   ├── src/controllers/   # API Kontrolcüleri
│   └── src/models/        # Veritabanı Modelleri
├── 📁 src/               # React Frontend
│   ├── components/       # UI Bileşenleri
│   ├── services/         # API Entegrasyonu
│   └── context/          # React Context
└── 📁 test/              # Test Dosyaları
```

## 🛠️ Teknoloji Yığını

### **Frontend**
- **React 19** - Modern UI framework
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Güzel ikonlar
- **React Router** - Client-side routing
- **Socket.io Client** - Gerçek zamanlı iletişim
- **Framer Motion** - Yumuşak animasyonlar

### **Backend**
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL veritabanı
- **Redis** - In-memory önbellekleme
- **Socket.io** - Gerçek zamanlı sunucu
- **JWT** - Kimlik doğrulama

### **AI/ML**
- **Natural** - NLP işleme
- **Compromise** - Metin analizi
- **Sentiment** - Duygu analizi
- **Node-NLP** - Doğal dil işleme
- **OpenAI API** - Gelişmiş AI yetenekleri

### **Blockchain**
- **Solidity** - Akıllı sözleşme dili
- **Hardhat** - Geliştirme framework'ü
- **Ethers.js** - Ethereum etkileşimi
- **OpenZeppelin** - Güvenlik kütüphaneleri

### **Altyapı**
- **IPFS** - Merkezi olmayan depolama
- **Docker** - Konteynerizasyon
- **Jest** - Test framework'ü
- **ESLint** - Kod kalitesi

## 📦 Kurulum

### Ön Gereksinimler
- Node.js 18+
- MongoDB 5+
- Redis 6+
- MetaMask veya Web3 cüzdanı
- Git

### 1. Repository'yi Klonlayın
```bash
git clone https://github.com/your-username/chainlance.git
cd chainlance
```

### 2. Bağımlılıkları Yükleyin
```bash
# Root bağımlılıklarını yükleyin
npm install

# Backend bağımlılıklarını yükleyin
cd backend
npm install

# Root'a geri dönün
cd ..
```

### 3. Ortam Kurulumu
```bash
# Ortam dosyalarını kopyalayın
cp backend/env.example backend/.env
cp env.example .env

# Ortam değişkenlerini yapılandırın
# Aşağıdaki Yapılandırma bölümüne bakın
```

### 4. Veritabanı Kurulumu
```bash
# MongoDB'yi başlatın
mongod

# Redis'i başlatın
redis-server
```

### 5. Blockchain Kurulumu
```bash
# Hardhat'i global olarak yükleyin
npm install -g hardhat

# Sözleşmeleri derleyin
npx hardhat compile

# Yerel ağa deploy edin
npx hardhat node
npx hardhat run scripts/deploy.js --network localhost
```

### 6. Geliştirme Sunucularını Başlatın
```bash
# Terminal 1: Backend'i başlatın
cd backend
npm run dev

# Terminal 2: Frontend'i başlatın
npm run dev

# Terminal 3: Blockchain node'unu başlatın (gerekirse)
npx hardhat node
```

## ⚙️ Yapılandırma

Ortam değişkenlerini yapılandırmak için `backend/.env` ve `.env` dosyalarını düzenleyin. Örnek dosyalar mevcuttur.

## 🧪 Test

### Tüm Testleri Çalıştırın
```bash
# Backend testleri
cd backend
npm test

# Frontend testleri
npm test

# Akıllı sözleşme testleri
npx hardhat test
```

### Belirli Testleri Çalıştırın
```bash
# AI servis testleri
npm test -- --testPathPattern=ai.test.js

# Akıllı sözleşme testleri
npx hardhat test test/Escrow.test.js

# Entegrasyon testleri
npm run test:integration
```

### Test Kapsamı
```bash
# Kapsam raporu oluşturun
npm run test:coverage
```

## 🚀 Deployment

### Production Build
```bash
# Frontend build
npm run build

# Backend build
cd backend
npm run build
```

### Docker Deployment
```bash
# Docker imajlarını oluşturun
docker-compose build

# Servisleri başlatın
docker-compose up -d
```

### Akıllı Sözleşme Deployment
```bash
# Testnet'e deploy edin
npx hardhat run scripts/deploy.js --network sepolia

# Mainnet'e deploy edin
npx hardhat run scripts/deploy.js --network mainnet
```

## 📊 API Dokümantasyonu

### Kimlik Doğrulama Endpoint'leri
- `POST /api/auth/register` - Kullanıcı kaydı
- `POST /api/auth/login` - Kullanıcı girişi
- `POST /api/auth/wallet` - Cüzdan kimlik doğrulaması
- `GET /api/auth/me` - Mevcut kullanıcıyı al

### İş Endpoint'leri
- `GET /api/jobs` - İşleri listele
- `POST /api/jobs` - İş oluştur
- `GET /api/jobs/:id` - İş detaylarını al
- `PUT /api/jobs/:id` - İşi güncelle
- `POST /api/jobs/:id/apply` - İşe başvur
- `POST /api/jobs/:id/dispute` - Anlaşmazlık oluştur

### AI Endpoint'leri
- `POST /api/ai/dispute-resolution` - AI anlaşmazlık analizi
- `POST /api/ai/analyze-job` - İş analizi
- `POST /api/ai/skill-gap` - Beceri boşluğu analizi
- `POST /api/ai/fraud-detection` - Dolandırıcılık tespiti
- `GET /api/ai/analytics` - AI analitik

### IPFS Endpoint'leri
- `POST /api/ipfs/upload` - Dosya yükle
- `GET /api/ipfs/files/:cid` - Dosyayı al
- `DELETE /api/ipfs/files/:cid` - Dosyayı sil

## 🔧 Geliştirme

### Kod Stili
```bash
# Kodu lint edin
npm run lint

# Kodu formatlayın
npm run format

# Linting sorunlarını düzeltin
npm run lint:fix
```

### Veritabanı Migrasyonları
```bash
# Migrasyonları çalıştırın
npm run migrate

# Veritabanını seed edin
npm run seed
```

### Akıllı Sözleşme Geliştirme
```bash
# Sözleşmeleri derleyin
npx hardhat compile

# Yerel node çalıştırın
npx hardhat node

# Sözleşmeleri deploy edin
npx hardhat run scripts/deploy.js --network localhost
```

## 🤝 Katkıda Bulunma

1. Repository'yi fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişikliklerinizi commit edin (`git commit -m 'Add amazing feature'`)
4. Branch'e push edin (`git push origin feature/amazing-feature`)
5. Pull Request açın

### Geliştirme Kuralları
- Mevcut kod stilini takip edin
- Yeni özellikler için test yazın
- Dokümantasyonu güncelleyin
- Tüm testlerin geçtiğinden emin olun
- Conventional commit'leri takip edin

## 📝 Lisans

## ⚠ Lisans

Bu proje **özel ve gizlidir**.  
© 2025 ChainLance-Teknofest. Tüm hakları saklıdır.

Açık yazılı izin olmadan bu kodu hiçbir şekilde kullanamaz, kopyalayamaz, değiştiremez veya dağıtamazsınız.

## 🆘 Destek

- **Dokümantasyon**: [Wiki](https://github.com/your-username/chainlance/wiki)
- **Sorunlar**: [GitHub Issues](https://github.com/your-username/chainlance/issues)
- **Tartışmalar**: [GitHub Discussions](https://github.com/your-username/chainlance/discussions)

## 🙏 Teşekkürler

- **OpenZeppelin** güvenli akıllı sözleşme kütüphaneleri için
- **Hardhat** Ethereum geliştirme framework'ü için
- **Tailwind CSS** utility-first CSS framework'ü için
- **React** harika frontend framework'ü için
- **Node.js** topluluğu sağlam backend ekosistemi için

## 📈 Yol Haritası

### Faz 1: Temel Platform ✅
- [x] Akıllı sözleşme geliştirme
- [x] Temel frontend
- [x] AI anlaşmazlık çözümü
- [x] IPFS entegrasyonu

### Faz 2: Gelişmiş Özellikler 🚧
- [ ] Gelişmiş AI analitik
- [ ] Mobil uygulama
- [ ] Çoklu zincir desteği
- [ ] DAO yönetimi

### Faz 3: Ekosistem 🎯
- [ ] Token ekonomisi
- [ ] DeFi entegrasyonu
- [ ] Cross-chain köprüler
- [ ] Kurumsal çözümler

---

**ChainLance Ekibi tarafından ❤️ ile geliştirildi**
