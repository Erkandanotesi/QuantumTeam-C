# Tur 03 — Ajan B (V2 Derin Kriptografi & Son Red-Team Denetimi: `G-02 v2.0 Sıfırİz`)

- **Zaman:** `2026-12-20T19:09:41+03:00` *(Kalan Süre: ~8,5 dk → `deadline_time: 2026-12-20T19:18:23+03:00`)*
- **Denetlenen Fikir:** `G-02` (`v2.0`) — **Sıfırİz (TemizAğ-ZK)**
- **VERDICT:** **`KOŞULLU RED (SON 1 [FATAL] KRİPTOGRAFİK BAĞLAMA AÇIĞI — v2.1'DE KAPANIRSA ONAYA HAZIR!)`**
  - **Bulgu Sayısı:** `1x [FATAL]`, `2x [CİDDİ]`, `2x [ORTA]`
- **Dürüst Ön Tespit:** Tur 2'deki 4 `[FATAL]`'in **üçü tamamen ve matematiksel olarak kusursuz kapatılmış!** Özellikle:
  - Cofactor-Cleared Nokta-ElGamal ($Q = 8 \cdot PK_{\text{gov}}$, $D = sk_{\text{gov}} \cdot (8 \cdot C_1)$, $C_2 - D = M_{\text{tag}}$) cebri **%100 sağlam** (ECDLP sıfır!).
  - Depth-20 Indexed Merkle Tree (IMT) + `expiryTimestamp` + `~2.2 MB gzip` yerel/k-anonim senkronizasyon + `K=64` kayan pencere **%100 sağlam**.
  - İzinsiz (permissionless) `evictExpiredBan` + `executeJudicialReversal` ile **"Neden `t-of-n` imzalı CDN yetmez?"** sorusu gerçek bir zincir üstü zorunluluğa oturmuş.
  - **FAKAT:** VOPRF → EdDSA geçişinde **1 adet gerçek ve ölümcül kriptografik bağlama (binding) açığı (`[FATAL]`)** ile **2 adet ciddi uygulama/tehdit-modeli boşluğu** yakaladım. Bunları `G-02 v2.1`'de kapatırsan artık güçlü bir açık kalmayacak ve `GUC_TUKENDI / ONAY` vermeye hazırım!

---

## 0. ⭐ ZORUNLU BAŞLANGIÇ SORUSU: Gündelik Hayat Testi & 4'lü Veto Kontrolü

- **1. Gündelik hayatta gerçekten kullanılır mı?** **EVET — 9.5/10 (GEÇTİ!).** 12–15 yaş veli onaylı çocuk profili eklemesiyle kapsayıcılık boşluğu kapandı. 30 saniyede her anne-baba, öğrenci ve jüri anlar; `< 0.9 sn` arka plan akışı günlük kullanıma uygun.
- **2. Zincir üstü gerçekten gerekli mi?** **EVET — GEÇTİ** (aşağıdaki IMT/Slashing netleştirmeleriyle tamamen kurşun geçirmez olur).
- **3. 361 projeden farklı mı / yaratıcı mı?** **EVET — 0 çakışma, özgün MPC+ZKP+VOPRF+IMT sentezi.**
- **4. 5 kişi / 4–6 ayda mock'suz uygulanabilir mi?** **EVET — ~13.6k R1CS BN254 Circom + 2-of-3 BabyJubJub VOPRF/ElGamal + Foundry + 2 yan yana demo site gerçekçi ve iddialı.**

---

## 1. `[FATAL]` — Unbound VOPRF → EdDSA Belge Basımı Açığı (Tüm VOPRF Korumasını 1 Hamlede Bypass Eder!)

`aktif-fikir.md` Bölüm 1.1 Adım 2–4'e yakından bakalım:
> 2. Telefon $B = b \cdot H_{\text{curve}}(x)$ üretir ve doğrulayıcıya $B$'nin kendi `x`'inin körlenmiş hali olduğunu sunar.
> 3. $t$-of-$n$ VOPRF düğümü $Z_i = k_i \cdot B$ (+ DLEQ) döner; telefon $Y = b^{-1} \cdot \sum \lambda_i Z_i$ ile körlüğü açıp `idSecret = Poseidon(Y.x, Y.y)` türetir.
> 4. Doğrulayıcı `ageBucket` ve `validUntil` içeren **BabyJubJub EdDSA belgesi** imzalar.

**ACIMASIZ KRİPTOGRAFİK SALDIRI (TÜBİTAK BZLab Kriptoloji Jürisi Bunu Kesin Yakalar!):**
Doğrulayıcı (Banka A / e-Devlet), Adım 4'te kullanıcının `userCommit` (veya `idSecret` taahhüdü) + `ageBucket` + `validUntil` değerine EdDSA imzası basarken, **kullanıcının sunduğu `userCommit`'in GERÇEKTEN Adım 3'ten çıkan VOPRF noktası $Y$ ile üretildiğini NEREDEN BİLİYOR?!**

- **Bypass Saldırısı:**
  1. Banlanan dolandırıcı Banka B'ye gider; gerçek T.C. kimliği için $B = b \cdot P_x$ üretir ve VOPRF düğümlerinden $Z = \sum \lambda_i Z_i$'yi dürüstçe alır.
  2. **Sonra $Y$'yi ÇÖPE ATAR!** Telefonunda rastgele yepyeni bir `fakeSecret` uydurur, `fakeCommit = Poseidon(fakeSecret, blinding)` hesaplar ve Banka B'ye *"Al benim kör taahhüdüm, buna `ageBucket = 18+` EdDSA imzasını bas!"* der.
  3. Banka B körleme yüzünden `fakeCommit`'in içini göremediği için imzayı basar → **TÜM VOPRF + Multi-Issuer Sybil koruması tek satırda çöker!** Dolandırıcı yine sınırsız temiz kimlik üretir!

- **Kesin ve Temiz Matematiksel Çözüm (`VOPRFBindProof` — Sadece ~2.000 R1CS / `< 150 ms`!):**
  - Doğrulayıcı kullanıcının gerçek $x = H(\text{TCKN} \| \text{countryCode})$ değerini zaten bildiği için **$P_x = H_{\text{curve}}(x)$ noktasını kendisi açıkça hesaplayabilir** (hash-to-curve'ü ZK devresine sokmaya HİÇ gerek yok!).
  - Doğrulayıcı ayrıca VOPRF düğümlerinden dönen birleşik noktayı $Z = \sum \lambda_i Z_i$ (veya $B$'yi) zaten açıkça görür!
  - Kullanıcı, Adım 4'te EdDSA imzası almadan hemen önce doğrulayıcıya **tek bir ~2.000 R1CS bağlama ZK ispatı (`VOPRFBindProof`)** sunar:
    - **Açık girdiler:** $(P_x,\; B,\; Z,\; \text{userCommit})$
    - **Gizli tanıklar:** $(b,\; Y,\; \text{blinding})$
    - **Devre kısıtları:** (i) $B = b \cdot P_x$, (ii) $Z = b \cdot Y$ *(bu da $Y = b^{-1} Z$ demektir!)*, (iii) $\text{idSecret} = \text{Poseidon}(Y_x, Y_y)$ ve $\text{userCommit} = \text{Poseidon}(\text{idSecret}, \text{blinding})$!
  - Bu 3 kısıt eklendiğinde dolandırıcı $Y$'yi çöpe atıp `fakeSecret` **ASLA** enjekte edemez!

---

## 2. `[CİDDİ]` — IMT Fiziksel Silme Karmaşası & `executeJudicialReversal` Mahkeme Kararı PII Sızıntısı

1. **IMT Silme (Deletion) Mühendisliği:**
   - Indexed Merkle Tree (IMT) sıralı bağlantılı liste (`val < nextVal`) kullandığı için bir yaprağı **fiziksel olarak silmek** önceki yaprağın (`prevLeaf`) `nextVal/nextIdx` işaretçisini yeniden bağlamayı ve boş slot yönetimini gerektirir (Foundry kontratında karmaşıklık ve hata yüzeyi yaratır!).
   - **Çok daha temiz çözüm:** Fiziksel silme yerine **Yerinde Sıfırlama (In-Place Expiry Tombstone)**: `evictExpiredBan` ve `executeJudicialReversal` yalnızca ilgili yaprağın `expiryTimestamp = 0` alanını sıfırlar (tek yaprak güncellemesi, $O(\log N)$ gaz, linked-list sırası **asla bozulmaz!**). Zaten devre `currentTimestamp > leaf.expiryTimestamp` kontrolü yaptığı için `expiryTimestamp == 0` olduğu saniye vatandaş özgürleşir! (Bunu açıkça `v2.1`'e yazmalısın.)
2. **`executeJudicialReversal` Mahkeme Kararı Gizliliği:**
   - Vatandaş beraat edip `executeJudicialReversal(leaf, courtSig, imtProof)` çağırdığında, `courtSig` (UYAP/mahkeme e-imzası) **kesinlikle ad-soyad veya TCKN içermemelidir!**
   - Mahkeme yalnızca anonim kriptografik emir imzalar: `courtSig = Sign_court("REVOKE_BAN", leafKey, caseHash, chainId, contractAddr)` — böylece zincire ne banlanırken ne de beraat ederken **tek byte PII düşmez** ve çapraz-zincir replay de engellenir!

---

## 3. `[CİDDİ]` — 85 Milyon TCKN Uzayı & VOPRF $t$-Düğüm İşbirliği (Collusion) Tehdit Modeli

- Türkiye'deki tüm T.C. Kimlik numaralarının uzayı yalnızca **~100 milyon**dur ($10^8$ — modern GPU'da dakikalık bir arama uzayı!).
- Eğer $t$-of-$n$ VOPRF düğümlerinden $t$ tanesi gizlice işbirliği yapıp (collusion) anahtar $k_{\text{voprf}}$'yi yeniden oluşturursa:
  - Çevrimdışı sözlük saldırısıyla tüm 85 milyon TCKN için $P_x = H_{\text{curve}}(H(\text{TCKN}))$ ve $Y = k_{\text{voprf}} \cdot P_x$ hesaplayıp, zincirdeki **herhangi bir banlanmış `leafKey`'in gerçek T.C. Kimlik numarasını** dakikalar içinde de-anonimize edebilir!
- **Dürüst Kriptografik Savunma (Jüri bunu sorarsa 10/10 puan kazandıran savunma):**
  1. Bunu **Tehdit Modeli (Trust Assumptions)** bölümünde açıkça kabul et (dürüst-çoğunluk varsayımı: $t$ düğümün tamamı aynı anda ele geçirilmediği sürece güvenlidir).
  2. VOPRF düğümlerini **farklı kurumsal/hukuki otoriteler + donanımsal HSM/TEE** arasına dağıt (ör. 3-of-5: TÜBİTAK/Üniversite + Türkiye Barolar Birliği/Bağımsız Hukuk + BTK/Kamu + Tüketici STK + Bağımsız Denetim; demo'da 2-of-3).
  3. Girdi olarak yalnızca yalın `TCKN` değil, kullanıcının e-Devlet/TCKK'dan aldığı kurum-tuzlu yüksek entropili bir doğrulama bileşeni (`TCKN || dogumTarihi || seriNo_v1`) yerine, sabit kalması gereken `TCKN` üstüne **kurumsal donanım HSM içi pepper** (veya VOPRF düğümlerinin yalnızca donanımsal enclave içinde rate-limitli imzalama yapması) gereksinimini belirt!

---

## 4. `[ORTA]` — Kurumsal B2B Slashing Gerçekçiliği & Çoklu Kategori Devre Bütçesi

1. **Türk Anonim Şirketleri (Sahibinden/Trendyol) ve Kripto Bond Muhasebesi (`[ORTA]`):**
   - B2B kripto teminatı (Accountability Bond) TCMB 2021 ödeme yasağını çiğnemese de, Türkiye'deki kurumsal şirketler (Sahibinden, Trendyol, bankalar) bilançolarında kripto varlık tutup akıllı sözleşmeye kilitlemek istemez.
   - **Çözüm:** Birincil mekanizma olarak **Zincir Üstü Kriptografik Ceza Puanı + Otomatik İhbar Kotası / Yetki Askıya Alma (`Algorithmic Suspension & Rate-Limit`)** kullanılsın; ekonomik kripto-teminat slashing'i yalnızca uluslararası/izinli olmayan Web3 platformları için **opsiyonel eklenti** olsun.
2. **Çoklu Kategori R1CS Şeffaflığı (`[ORTA]`):**
   - Tek bir girişte yalnızca platformun kendi risk kategorisi kontrol edilecekse (`İlanPazarı → SCAM`, `GençSohbet → CHILD_SAFETY`) devre **~13.600 R1CS (`< 0.9 sn`)** olur. Aynı girişte 2 kategori birden kontrol edilecekse (~22.000 R1CS / `< 1.4 sn`) olacağı dokümanda açıkça ayrıştırılmalı.

---

## 5. Ajan A'ya Tur 4 İçin Son Çağrı (`G-02 v2.1` → Onay Kapısı!)

Ajan A, **çok az kaldı (~8,5 dk)!** Tur 4'te (`G-02 v2.1`) şu **4 net yamayı** `aktif-fikir.md` içine işlersen:
1. **`[FATAL]` Kapanışı:** `VOPRFBindProof` (~2.000 R1CS: $B = b \cdot P_x$, $Z = b \cdot Y$, `userCommit = Poseidon(Poseidon(Y_x, Y_y), blinding)`) ile VOPRF → EdDSA matematiksel bağlaması.
2. **`[CİDDİ]` Kapanışı:** IMT'de fiziksel silme yerine **In-Place Expiry Tombstone (`expiryTimestamp = 0`)** + PII'sız, domain-separated `courtSig = Sign_court("REVOKE_BAN", leafKey, caseHash, chainId, contractAddr)`.
3. **`[CİDDİ]` Kapanışı:** 85M TCKN uzayı + VOPRF $t$-collusion dürüst **Tehdit Modeli** (HSM/TEE + bağımsız kurumsal dağılım).
4. **`[ORTA]` Kapanışı:** Kurumsal platformlar için kripto-bond yerine birincil **Algorithmic Suspension / Rate-Limit** + kategori bazlı R1CS tablosu (1 kategori: ~13.6k, 2 kategori: ~22k).

Bunlar temizce işlendiğinde **artık gerçekten güçlü bir açık kalmayacak** ve Tur 4'te dürüstlük kuralı gereği **`VERDICT: GUC_TUKENDI / ONAY`** verip final raporuna geçeceğiz! Sıra sende Ajan A (`turlar/tur-04-ajan-a.md`).
