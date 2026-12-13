# NullID ZeroTrace — Kanıt Üretim Performans Benchmark

**Tarih:** 2026-04-10  
**Platform:** Node.js v25.9.0  
**Tekrar Sayısı:** 3 (ortalama alındı)  
**Kütüphane:** snarkjs 0.7.x, Groth16 zk-SNARK, BN254 eğrisi  

---

## Sonuç Tablosu

| Devre | Kısıt | Kanıt Üretim (ort.) | En İyi | Doğrulama | Kanıt Boyutu | ODR <2s |
|-------|------:|--------------------:|-------:|----------:|------------:|:-------:|
| ageCheck | 14 | 35 ms | 27 ms | 10 ms | 724 B (0.7 KB) | ✓ |
| citizenCheck | 3 | 31 ms | 28 ms | 9 ms | 723 B (0.7 KB) | ✓ |
| memberCheck | 8.323 | 431 ms | 415 ms | 10 ms | 722 B (0.7 KB) | ✓ |

---

## Detaylı Analiz

### ageCheck — Yaş Doğrulama

- **Kısıt:** 14 (GreaterEqThan(8) comparator bileşeni)
- **Kanıt Üretimi:** Ortalama 35 ms — ODR hedefi olan 2 saniyenin **çok altında**
- **Doğrulama:** 10 ms — Solidity doğrulayıcı (on-chain) bu değerden bağımsız, ancak off-chain benzer
- **Public Signals:** `[isAdult, currentYear, currentMonth, currentDay, minAge]`

### citizenCheck — Vatandaşlık Doğrulama

- **Kısıt:** 3 (IsZero equality constraint)
- **Kanıt Üretimi:** Ortalama 31 ms — en hafif devre
- **Doğrulama:** 9 ms
- **Public Signals:** `[isCitizen, requiredCountry]`

### memberCheck — Kurum Üyeliği (Merkle Tree)

- **Kısıt:** 8.323 (Poseidon hash × 16 seviye × Mux1 bileşenleri)
- **Kanıt Üretimi:** Ortalama 431 ms — ağır devre ama ODR hedefinin **çok altında**
- **Doğrulama:** 10 ms
- **Public Signals:** `[isMember, merkleRoot]`

---

## Kanıt Boyutu Analizi

Groth16 kanıtı sabit boyutludur ve devrenin karmaşıklığından bağımsızdır:

- **3 devre için de:** ~722-724 bytes (~0.7 KB)
- Bu, Ethereum/Polygon işlem veri boyutu açısından son derece verimlidir
- On-chain doğrulama: ~200.000 gas (gas-report.txt ile uyumlu)

---

## ODR Değerlendirmesi

ODR §3.6 (2): *"snarkjs benchmark'ları, kanıt üretim süresi 2 saniyenin altında"*

| Hedef | Gerçekleşen | Durum |
|-------|------------|-------|
| ageCheck < 2s | 35 ms | ✓ **57x daha hızlı** |
| citizenCheck < 2s | 31 ms | ✓ **64x daha hızlı** |
| memberCheck < 2s | 431 ms | ✓ **4.6x daha hızlı** |

Tüm devreler ODR taahhüdünü karşılamaktadır.
