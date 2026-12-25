# FİNAL RAPORU (V2) — Sıfırİz (TemizAğ-ZK) (`G-02 v2.1`)

- **Tamamlanma Zamanı:** `2026-12-20T19:14:25+03:00` *(20 dakikalık süre içinde erken bitiş!)*
- **Nihai Red-Team Kararı:** **`VERDICT: GUC_TUKENDI / ONAY`** *(0 `[FATAL]`, 0 `[CİDDİ]`, 0 `[ORTA]` açık kaldı!)*
- **Hedef Ekip:** QuantumTeam — 5 kişi (Kaptan: Kriptoloji / ZK, 1 üye: Siber Güvenlik, 3 üye: Yazılım / Mobil / Ürün)
- **Tam Teknik Spesifikasyon:** `fikirler/aktif-fikir.md`

---

## 1. En Sade Haliyle Proje Nedir? (Sıfır Jargon — 30 Saniye Özeti)

**Sıfırİz**, internette her ailenin ve vatandaşın bugün yaşadığı iki dev sorunu aynı anda çözen **gözetimsiz çocuk güvenliği ve çapraz-platform dolandırıcı kalkanıdır**:

1. **Çocuk Güvenliği (16+ Yaş Doğrulaması):** Türkiye'de Discord/Roblox engelleri ve 16 yaş altı sosyal medya düzenlemesi gündemdeyken, vatandaşların ve çocukların T.C. kimlik fotokopisini yabancı sosyal medya şirketlerine yüklemeden, **kimse tarafından izlenmeden** yaş grubunu (`<13`, `13-15`, `16-17`, `18+`) 0,9 saniyede doğrulaması.
2. **Dolandırıcı & Tacizci Ban-Evasion Engeli:** Sahibinden'de kapora dolandırıcılığı yapan, Instagram'da sahte mağaza açan veya Discord/Roblox'ta çocuk tacizi yapan bir kişi banlandığında **2 dakika sonra yeni e-posta + sanal telefonla yeni hesap açıyor** ve başka sitede sıfır sabıkayla avlanmaya devam ediyor. **Sıfırİz** ile ağır suç/dolandırıcılığı kesinleşen aktörün **kimliği internete ifşa edilmeden** yalnızca anonim kriptografik engelleme etiketi ortak blokzincir kalkanına düşer — ve tüm üye sitelerde (önceden açtığı uyuyan hesaplar dahil!) yeni işlem yapması engellenir.

---

## 2. Kullanıcının 4 Zorunlu Eleme (Veto) Sorusunun Nihai Karnesi

| Zorunlu Veto Sorusu | Sonuç | Neden? |
| :--- | :---: | :--- |
| **1. Günlük hayatta gerçekten kullanılır mı?** | **EVET (9.5/10)** | Her aile (çocuk güvenliği — 12–15 yaş veli onaylı e-Devlet/MEB profili dahil), her öğrenci ve ikinci el/sosyal medya kullanıcısı doğrudan dokunur. Arka planda `< 0.9 sn` çalışır; 30 saniyede herkes anlar. |
| **2. Zincir üstü olması gerçekten gerekli mi? (Off-chain yapılabiliyorsa ele!)** | **EVET (Şart)** | (a) Rakip ve yabancı platformlar (Meta, Discord, Sahibinden) KVKK/rekabet yüzünden ortak SQL paylaşamaz; e-Devlet canlı sorgusu ise herkesin hangi siteye girdiğini izler; (b) **İmzalı CDN yetmez:** Süresi dolan veya mahkemede beraat eden vatandaş **komitenin iznine gerek kalmadan (permissionless)** kendi kaydını akıllı sözleşmeden zorla sıfırlatır (`expiryTimestamp = 0`), sahte ihbar yapan platformun yetkisi sözleşmeyle otomatik askıya alınır (`Algorithmic Suspension`), ve split-view imkânsızdır. |
| **3. Diğer projelerden farklı mı / yaratıcı mı?** | **EVET (0 Çakışma)** | `Teknofest-Projeler/` 361 projesinde **0 çakışma** (`NullID` yalnızca statik yaş ispatı yaptı). `VOPRFBindProof` + Threshold Blind-VOPRF + Cofactor-Cleared Nokta-ElGamal + Depth-20 IMT In-Place Tombstone + İzinsiz Mahkeme Geri Alması küresel düzeyde özgündür. |
| **4. Gerçekten uygulanabilir mi?** | **EVET (5 Kişi / 4–6 Ay)** | Ana giriş devresi ~13.600 R1CS (`< 0.9 sn`, `< 150 MB RAM`), belge bağlama `~2.000 R1CS (< 150 ms)`, 100.000 ban sadece `~2.2 MB gzip` yerel sync. **TCMB 2021 kripto ödeme yasağı, 6222, Anayasa m. 22/36/48, 5651, KVKK ve 2026 Şartnamesi** ile %100 uyumlu (kurumsal bilançoda kripto tutma yükü yok!). |

---

## 3. V2 Tartışma Evrimi (4 Tur — 8 `[FATAL]` + 8 `[CİDDİ]` Aşıldı)

- **Tur 1 (`G-01: AdilSıra-ZK` → ELENDİ):** Ajan B haklı olarak off-chain bilet/randevu kapasite kaçağı, TCMB 2021 kripto ödeme yasağı, burner-wallet ve 6222 sayılı kanun çakışmasını yakaladı → **Tam Pivot (`G-02: Sıfırİz`)**.
- **Tur 2 (`G-02 v1.0` → `v2.0`):** Gündelik hayat 9.5/10 geçti; Ajan B'nin 4 `[FATAL]` bulgusu (ElGamal ECDLP, Depth-20 SMT doğum günü çarpışması, Multi-Issuer/Epoch ban sıfırlama, imzalı CDN kıyası) **Nokta-ElGamal ($M_{\text{tag}} = \text{idSecret} \cdot H_{\text{cat}}$)**, **Depth-20 IMT (`2.2 MB gzip` sync)**, **Threshold Blind-VOPRF** ve **Permissionless `evictExpiredBan` / `executeJudicialReversal`** ile kapatıldı.
- **Tur 3 (`G-02 v2.0` → `v2.1`):** Ajan B'nin son `[FATAL]` bulgusu (Unbound VOPRF → EdDSA) **`VOPRFBindProof` (~2.000 R1CS)** ile kapatıldı; IMT **In-Place Expiry Tombstone (`expiryTimestamp = 0`)**, PII'sız `courtSig`, 85M TCKN HSM/TEE tehdit modeli ve kurumsal `Algorithmic Suspension` eklendi.
- **Tur 4 (`G-02 v2.1` → `GUC_TUKENDI / ONAY`):** 0 kalan açıkla nihai onay alındı!

---

## 4. Kodlama Aşaması İçin 2 Kriptografik Hijyen Kuralı (Ajan B Final Notları)

1. **`VOPRFBindProof` Alt-Grup Hijyeni (`b_0 == 1`):** Körleme çarpanı $b$'nin en düşük biti `1` sabitlenir (tek sayı → $\gcd(b, 8) = 1$, maliyet: 1 R1CS kısıtı) veya $Y$'nin asal-mertebeli alt-grupta ($Y = 8 \cdot Y'$) olduğu kontrol edilir; böylece aynı TCKN için 8-burulmalı sapma üretilemez.
2. **Mükerrer Suçlu İçin `insertOrUpdateBan()`:** In-Place Tombstone (`expiryTimestamp = 0`) ile rehabilite edilmiş bir `leafKey` ileride tekrar kesinleşmiş ağır suç işlerse, `RevocationRegistry.sol` mevcut yaprağı yerinde yeni `expiryTimestamp` ile günceller.

---

## 5. 5 Kişilik QuantumTeam Uygulama & Çevrimdışı Stant Planı (4–6 Ay)

| Rol | Sorumluluk (%100 Mock'suz Çekirdek MVP) |
| :--- | :--- |
| **Üye 1 — Kaptan (ZK / Kriptoloji)** | `VOPRFBindProof` (~2k R1CS, `b_0 == 1`) + Ana Giriş/Re-Proof Circom BN254 Groth16 devresi (~13.6k R1CS, `< 0.9 sn` CPU) + 2-of-3 BabyJubJub VOPRF & MPC ElGamal Decrypt. |
| **Üye 2 — Siber Güvenlik** | Banka A → Banka B Sybil & `fakeSecret` reddi testi, uyuyan hesap (sleeper) re-proof testi, sahte ihbarcı platform otomatik askıya alma testi, 85M TCKN HSM/TEE tehdit modeli + KVKK/Anayasa/AB DSA uyum dosyası. |
| **Üye 3 — Akıllı Sözleşme (Foundry)** | `RevocationRegistry.sol` (Depth-20 IMT In-Place Tombstone, `insertOrUpdateBan`, `K=64` sliding window, permissionless `evictExpiredBan` & PII'sız `executeJudicialReversal`, Algorithmic Suspension) + fuzz/güvenlik testleri. |
| **Üye 4 — SDK & Altyapı** | "Sıfırİz ile Giriş Yap" SDK + `gzip` yerel IMT sync + tek-komutlu çevrimdışı `docker compose up`. |
| **Üye 5 — Canlı Demo, Rapor & Ticarileştirme** | 2 yan yana canlı site (*İlanPazarı* + *GençSohbet*) + Veli/e-Devlet ekranı (14 yaş reddi, Banka A→B dolandırıcı yakalama, uyuyan hesap kilitleme, komite izinsiz mahkeme beraati) + B2B SaaS ticarileşme & ÖDR/KTR/Final sunumu. |
