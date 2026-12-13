# PSR Demo Senaryosu

Bu doküman Teknofest PSR sunumu günü birebir uygulanacak demo akışını tanımlar. Süre hedefi: **8–10 dakika**.

## Ön Koşullar

- [ ] Backend `http://localhost:3001` çalışıyor
- [ ] Frontend `http://localhost:3000` çalışıyor
- [ ] Mock blockchain aktif (`USE_MOCK_BLOCKCHAIN=true`) veya Geth PoA bağlı
- [ ] Demo cüzdanlar `demo_actor_profiles` tablosunda kayıtlı (Supabase veya mock seed)
- [ ] MetaMask'ta ilgili demo cüzdanları import edilmiş

## Demo Karakterleri

| Karakter | Rol | Giriş sonrası sayfa | Cüzdan (demo) |
|----------|-----|---------------------|---------------|
| Erhan | Citizen | `/donations` | Kayıtlı Citizen cüzdanı |
| Şevval | Citizen | `/donations` | İkinci Citizen cüzdanı |
| Dr. Hazal | Health Authority | `/donations` | HealthAuthority cüzdanı |
| Ankara Şehir Hastanesi | Hospital | `/donations` | Hospital cüzdanı |
| Gizem | Governance Validator | `/audit` | GovernanceValidator cüzdanı |

**Giriş:** `/login` → MetaMask SIWE imzası. Rol dropdown yok; cüzdan adresi otomatik eşleşir.

**Rol değiştirme:** Çıkış yap → farklı cüzdanla tekrar giriş.

## Rol Bazlı Yönlendirme

| Rol | Varsayılan landing | Menü |
|-----|-------------------|------|
| Citizen | `/donations` | Bağış Oluştur, Bağışlar, Komuta Merkezi |
| Health Authority | `/donations` | Bağışlar, Audit Explorer, Komuta Merkezi |
| Hospital | `/donations` | Bağışlar, Komuta Merkezi |
| Governance Validator | `/audit` | Audit Explorer, Sistem Özeti (`/`) |

Yetkisiz URL (ör. Citizen `/audit`) otomatik olarak rolün varsayılan sayfasına yönlendirilir.

## Adım Adım Senaryo

### Adım 1 — Citizen Login (30 sn)

1. `/login` → **Erhan** cüzdanı ile MetaMask bağlan
2. Otomatik yönlendirme: **`/donations`**
3. **Yeni Bağış Oluştur** veya menüden Bağış Oluştur

**Anlatım:** "Vatandaş sisteme cüzdan imzasıyla giriş yapıyor. Blockchain'e direkt erişim yok; tüm işlemler backend gateway üzerinden."

---

### Adım 2 — Donation Create (1 dk)

1. `/donations/new` sayfasına git
2. Form doldur:
   - Organ tipi: **Kidney**
   - Kan grubu: **A+**
   - Not: "Aile onayı mevcut"
3. **Bağış Oluştur** tıkla
4. Başarı mesajı: `donationId`, status **PENDING**

**Arka planda:** AES şifreleme → IPFS upload → blockchain PENDING kaydı.

**Anlatım:** "Hassas veri blockchain'de tutulmuyor; AES-256 ile şifrelenip IPFS'e yükleniyor. Zincirde yalnızca CID ve hash var."

---

### Adım 3 — Health Authority Approve (1 dk)

1. Çıkış → **Dr. Hazal** cüzdanı ile giriş → `/donations`
2. PENDING listesinde Erhan'ın kaydını gör
3. **Onayla** tıkla
4. Status **APPROVED**; otomatik `twinId` oluşur

**Anlatım:** "Sağlık kurumu policy-based validation yapıyor. Onay sonrası digital twin otomatik oluşuyor."

---

### Adım 4 — Hospital Match (45 sn)

1. Çıkış → **Hastane** cüzdanı ile giriş → `/donations`
2. APPROVED kaydı aç → twin simülasyonuna git
3. **Eşleşme Başlat (MATCH)** tıkla
4. Twin status: **MATCHED**

---

### Adım 5 — Transport Start (30 sn)

1. `/twins/:id` simülasyon ekranına git
2. **Taşımayı Başlat (START_TRANSPORT)** tıkla
3. Status: **IN_TRANSPORT**, transportStatus: **EN_ROUTE**
4. Sıcaklık: ~4°C, viability: 100, severity: **NORMAL** (yeşil badge)

---

### Adım 6 — Temperature Update / Canlı Telemetri (2 dk)

1. Simülasyon ekranında canlı grafik açık (SSE stream)
2. 30–60 saniye bekle; tick'ler otomatik akar
3. Sıcaklık yavaşça yükselir (5–6°C)
4. Viability düşer → severity **WARNING** (sarı badge)
5. Grafikte `TwinSnapshot` noktaları birikir

**Anlatım:** "Digital twin organ taşıma koşullarını gerçek zamanlı simüle ediyor. Kidney için 24 saatlik canlılık penceresi var; sıcaklık sapması viability'yi düşürüyor."

---

### Adım 7 — Arrive (30 sn)

1. **Varış Bildir (ARRIVE)** tıkla
2. Status: **ARRIVED**
3. Telemetri tick durur

---

### Adım 8 — Transplant (30 sn)

1. **Nakil Tamamla (TRANSPLANT)** tıkla
2. Status: **TRANSPLANTED** (terminal, yeşil)
3. Audit timeline tamamlanmış görünür

---

### Adım 9 — Audit Gösterimi (1 dk)

1. Çıkış → **Gizem** (Governance Validator) cüzdanı ile giriş
2. Otomatik yönlendirme: **`/audit`**
3. Tüm adımlar timestamp + actor + txHash ile listelenir
4. Menüden **Sistem Özeti** → salt okunur komuta merkezi görünümü

**Anlatım:** "Sistem yöneticisi denetim kayıtlarını görür; işlem yapmak için Audit Explorer ana ekrandır."

---

## Bonus Senaryo — İptal (Jüri Sorusu)

Jüri "bağış iptal edilirse ne olur?" derse:

1. Erhan cüzdanı ile yeni bağış oluştur
2. Dr. Hazal onayla → twin APPROVED
3. Hastane MATCH yap → twin MATCHED
4. Dr. Hazal **İptal Et (REVOKE)** tıkla
5. Blockchain: REVOKED, Twin: **CANCELLED**
6. Gizem ile `/audit` → iptal kaydı görünür

**Anlatım:** "Bağış iptalinde twin CANCELLED terminal durumuna geçer. IN_TRANSPORT sonrası iptal demo politikası gereği kısıtlıdır."

---

## Beklenen Ekran Görüntüleri (PSR)

| # | Ekran | Dosya adı önerisi |
|---|-------|-------------------|
| 1 | MetaMask login | `00-metamask-login.png` |
| 2 | Citizen bağış formu | `01-citizen-donation-form.png` |
| 3 | PENDING liste (Health Authority) | `02-pending-donations.png` |
| 4 | Twin dashboard IN_TRANSPORT | `03-twin-transport-live.png` |
| 5 | Severity WARNING durumu | `04-severity-warning.png` |
| 6 | TRANSPLANTED tamamlandı | `05-transplant-complete.png` |
| 7 | Audit log ekranı (Gizem) | `06-audit-trail.png` |
| 8 | CANCELLED iptal senaryosu | `07-cancelled-scenario.png` |

---

## Sorun Giderme

| Sorun | Çözüm |
|-------|-------|
| Cüzdan kayıtlı değil | Supabase `demo_actor_profiles` veya `schema-update-demo-actors.sql` |
| Nonce expired | Backend restart sonrası tekrar «Bağlan» |
| SSE bağlanmıyor | Backend CORS + `text/event-stream` header kontrol |
| Twin oluşmuyor | EventBus listener + DonationApproved mock event |
| Grafik boş | `/twins/:id/snapshots` endpoint yanıtını kontrol et |
| Blockchain hatası | `USE_MOCK_BLOCKCHAIN=true` ile devam et |

---

## Demo Sonrası Konuşma Noktaları

1. Hibrit on-chain/off-chain mimari (CID + AES + IPFS)
2. İki ayrı FSM: bağış vs taşıma ikizi
3. TwinSeverity ile erken uyarı sistemi
4. TwinSnapshot ile replay ve audit
5. Modüler adapter yapısı — ekip paralel geliştirme
6. Rol bazlı SIWE giriş ve route guard
