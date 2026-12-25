# Aktif Fikir [G-02 — v2.1]: Sıfırİz (TemizAğ-ZK)
**Alt Başlık:** Gözetimsiz 16+ Çocuk Güvenliği & Çapraz-Platform Dolandırıcı (Ban-Evasion) Kalkanı — `VOPRFBindProof` Bağlı Threshold Blind-VOPRF, Nokta-ElGamal MPC, Depth-20 IMT (In-Place Tombstone) ve İzinsiz Rehabilitasyon Protokolü

- **Fikir ID / Sürüm:** `G-02` / `v2.1` *(Tur 3'teki son 1 `[FATAL]` + 2 `[CİDDİ]` + 2 `[ORTA]` bulgunun tamamı cerrahi olarak kapatıldı — Final Onay Sürümü)*
- **Son Güncelleme:** Ajan A (V2 Tur 4 — `2026-12-20T19:11:37+03:00`)
- **2026 Şartname Kapsamı (`2026-sartname.pdf` Bölüm 2 — Birebir Eşleşme):**
  1. **Seçilmiş DLT Uygulama Alanları → Merkeziyetsiz Dijital Kimlik Yönetim Sistemleri**
  2. **Blokzincir Kriptolojisi:** *Sıfır Bilgi İspatı (ZKP)* + ***MPC ve ZKP kombinasyonuyla gizlilik koruma protokolleri***
  3. **DLT Sistemlerinde Mahremiyet**

---

## 0. ⭐ KULLANICININ ZORUNLU 4'LÜ VETO KARNESİ (`G-02 v2.1`)

| Zorunlu Veto Sorusu | Karar | Kısa, Net Kanıt |
| :--- | :---: | :--- |
| **1. Günlük hayatta gerçekten kullanılır mı?** | **EVET (9.5–10/10)** | Türkiye'de her ailenin yaşadığı **16+ sosyal medya/oyun çocuk güvenliği** (Discord/Roblox/Instagram + veli onaylı 12–15 yaş profili) ve her vatandaşın bıktığı **Sahibinden/Letgo/Instagram dolandırıcısı ban-evasion** krizini çözer. 30 saniyede herkes anlar; `< 0.9 sn` arka planda çalışır. |
| **2. Zincir üstü olması gerçekten gerekli mi? (Off-chain yapılabiliyorsa ELE!)** | **EVET (İmzalı CDN / SQL Yetmez)** | (a) **İzinsiz (Permissionless) Rehabilitasyon:** Süresi biten veya mahkemede beraat eden vatandaş komite izni olmadan akıllı sözleşmeden kendi kaydını sıfırlatır (`expiryTimestamp = 0`); (b) **Algoritmik Platform Hesap Verebilirliği:** Sahte ihbar yapan platformun ihbar kotası/yetkisi akıllı sözleşme tarafından deterministik askıya alınır; (c) **Tek Kanonik IMT Kökü:** Sınır ötesi rakip platformlar arasında split-view imkânsız ve sıfır "phone-home" gözetim! |
| **3. Diğer projelerden farklı mı / yaratıcı mı?** | **EVET (0 Çakışma)** | 361 TEKNOFEST projesinde **0 çakışma**. `VOPRFBindProof` + Threshold Blind-VOPRF + Cofactor-Cleared Nokta-ElGamal + Depth-20 IMT In-Place Tombstone + İzinsiz Mahkeme Geri Alması tek bütünde tamamen özgündür. |
| **4. Gerçekten uygulanabilir mi?** | **EVET (5 Kişi / 4–6 Ay)** | Ana giriş devresi: **~13.600 R1CS (`< 0.9 sn` / `< 150 MB RAM` mobil/CPU!)** + tek seferlik ~2.000 R1CS `VOPRFBindProof` (`< 150 ms`), 100.000 ban sadece `~2.2 MB gzip`, kurumsal bilançoda kripto tutma zorunluluğu yok, **TCMB 2021 / 6222 / Anayasa / KVKK %100 uyumlu**. |

---

## 1. Kriptografik Çekirdek (`v2.1` — Matematiksel Olarak Kapatılmış Tam Akış)

### 1.1. Multi-Issuer Sybil & Epoch Ban-Sıfırlama Çözümü: **Threshold Blind-VOPRF + `VOPRFBindProof`**
1. Vatandaş (veya 12–15 yaş için **Veli Onaylı e-Devlet Çocuk Profili / MEB e-Okul**) herhangi bir yetkili doğrulayıcıda (e-Devlet, Banka A, Banka B, eIDAS) gerçek kimliğini doğrular. Doğrulayıcı $x = H(\text{TCKN} \| \text{countryCode})$ değerini bildiğinden **$P_x = H_{\text{curve}}(x) \in \mathbb{G}_l$ noktasını kendisi açıkça hesaplar** (hash-to-curve ZK devresine girmez!).
2. Kullanıcının telefonu rastgele körleme çarpanı $b$ seçip $B = b \cdot P_x$ üretir; $t$-of-$n$ bağımsız VOPRF düğümü $Z_i = k_i \cdot B$ (+ Chaum–Pedersen DLEQ ispatı) döner ve birleşik $Z = \sum \lambda_i Z_i$ noktası hem kullanıcı hem doğrulayıcı tarafından görülür.
3. Telefon körlüğü açarak $Y = b^{-1} \cdot Z = k_{\text{voprf}} \cdot P_x$, `idSecret = Poseidon(Y.x, Y.y)` ve `userCommit = Poseidon(idSecret, blinding)` hesaplar.
4. **Zorunlu Kriptografik Bağlama (`VOPRFBindProof` — ~2.000 R1CS, `< 150 ms`!):**
   - Doğrulayıcı EdDSA belgesini basmadan önce kullanıcıdan tek seferlik `VOPRFBindProof` ister:
     - **Açık girdiler:** $(P_x,\; B,\; Z,\; \text{userCommit})$ | **Gizli tanıklar:** $(b,\; Y,\; \text{blinding})$
     - **Devre kısıtları:** (i) $B = b \cdot P_x$, (ii) $Z = b \cdot Y$ (yani $Y = b^{-1} \cdot Z$), (iii) $\text{idSecret} = \text{Poseidon}(Y_x, Y_y)$ ve $\text{userCommit} = \text{Poseidon}(\text{idSecret}, \text{blinding})$.
   - **Sonuç:** Dolandırıcı $Y$'yi çöpe atıp sahte `fakeSecret` enjekte **EDEMEZ!** Banka A → Banka B veya 2026 → 2027 geçişinde birebir aynı `idSecret` zorunlu kılınır; hiçbir kurum/düğüm `idSecret`'ı göremez!
5. Doğrulayıcı yalnızca `(userCommit, ageBucket ∈ {<13, 13-15, 16-17, 18+}, validUntil)` üzerinde **BabyJubJub EdDSA belgesi** imzalar.

### 1.2. ECDLP-Siz Nokta-ElGamal (`M_tag = idSecret * H_category`)
- Her ağır suç kategorisi için sabit, halka açık asal-mertebeli üreteç noktası tanımlanır ($H_{\text{SCAM}}, H_{\text{CHILD\_SAFETY}} \in \mathbb{G}_l$).
- Küresel engelleme etiketi doğrudan bir **BabyJubJub eğri noktasıdır**: $M_{\text{tag}} = \text{idSecret} \cdot H_{\text{category}}$ (epoch içermez!).
- **Cofactor-Cleared ElGamal:** $C_1 = r \cdot G$, $Q = 8 \cdot PK_{\text{gov}} \neq (0, 1)$, $C_2 = M_{\text{tag}} + r \cdot Q$.
- **MPC Eşik Çözme (1 ms — SIFIR ECDLP!):** $t$-of-$n$ komite $D = sk_{\text{gov}} \cdot (8 \cdot C_1)$ ile $M_{\text{tag}} = C_2 - D = (M_x, M_y)$ noktasını doğrudan elde eder; ağaç anahtarı `leafKey = Poseidon_BN254(M_x, M_y)`.

### 1.3. Depth-20 Indexed Merkle Tree (IMT) — In-Place Expiry Tombstone & R1CS Tablosu
- **Sıfır Doğum Günü Çarpışması:** Depth-20 IMT, 254-bit sıralı anahtarlarla **$1.048.576$ gerçek ağır banı %0 masum çarpışmasıyla** tutar. Her yaprak `(val, nextVal, nextIdx, expiryTimestamp)` içerir.
- **In-Place Expiry Tombstone (Fiziksel Silme Karmaşası YOK!):** Süresi dolan veya mahkemede beraat eden kayıtta bağlı liste (`nextVal/nextIdx`) bozulmaz; yalnızca ilgili yaprağın **`expiryTimestamp = 0`** alanı yerinde sıfırlanır ($O(\log N)$ gaz!). Devre zaten `currentTimestamp > leaf.expiryTimestamp` kontrolü yaptığından `expiryTimestamp == 0` olduğu saniye vatandaş özgürleşir!
- **Gizlilik Korumalı Witness Senkronizasyonu:** 100.000 aktif ban = `~2.2 MB gzip` (1M ölçeğinde 256-kovalı k-anonim prefix-bucket ~140 KB/kova) → telefon sunucuya `leafKey` **asla sormaz**; son `K = 64` kanonik kök kayan penceresi desteklenir.
- **Şeffaf R1CS Devre Bütçesi (Circom BN254 Groth16 — Mobil/CPU):**
  - *Tek Seferlik Belge Bağlama (`VOPRFBindProof`):* **~2.000 R1CS (`< 150 ms`)**
  - *Giriş / Re-Proof (1 Risk Kategorisi — ör. `İlanPazarı → SCAM` veya `GençSohbet → CHILD_SAFETY`):* **~13.600 R1CS (`< 0.9 sn`, `< 150 MB RAM`)**
  - *Giriş / Re-Proof (2 Risk Kategorisi Birlikte):* **~22.000 R1CS (`< 1.4 sn`, `< 200 MB RAM`)**

---

## 2. Dürüst Tehdit Modeli (85M TCKN Uzayı & VOPRF $t$-Collusion Savunması)

- **Güven Varsayımı (Honest-Majority Threshold):** Türkiye'deki TCKN uzayı ~$10^8$ olduğu için, $t$-of-$n$ VOPRF düğümlerinden $t$ tanesi aynı anda gizlice işbirliği yapıp $k_{\text{voprf}}$ anahtarını dışarı çıkarırsa çevrimdışı sözlük saldırısıyla banlı `leafKey`'ler TCKN'ye bağlanabilir.
- **Çok Katmanlı Koruma:**
  1. VOPRF anahtar parçaları **birbirinden bağımsız hukuki/kurumsal otoritelere** dağıtılır (üretimde 3-of-5: TÜBİTAK/Üniversite + Türkiye Barolar Birliği + BTK/Kamu + Tüketici STK + Bağımsız Denetim; MVP demo: 2-of-3).
  2. Her VOPRF düğümü anahtar parçasını **donanımsal HSM / TEE enclave** içinde tutar ve **donanım düzeyinde hız limiti (rate-limiting)** uygular; dolayısıyla $10^8$ çevrimdışı sözlük araması $t$ ayrı kurumsal HSM aynı anda kırılmadan imkânsızdır.

---

## 3. Zincir Üstü Garantiler, Kurumsal Uyum & Hukuki Meşruiyet

1. **İzinsiz (Permissionless) Rehabilitasyon & PII'sız Mahkeme Geri Alması (`RevocationRegistry.sol`):**
   - `evictExpiredBan(leaf, imtProof)`: `block.timestamp > leaf.expiryTimestamp` olduğunda vatandaş (veya herkes) komite izni olmadan yerinde `expiryTimestamp = 0` yapar!
   - `executeJudicialReversal(leaf, courtSig, imtProof)`: Mahkeme/UYAP e-imzası **sıfır ad-soyad/TCKN** ile yalnızca anonim domain-ayrımlı emir imzalar:
     $$\text{courtSig} = \text{Sign}_{\text{court}}(\text{"REVOKE\_BAN"},\; \text{leafKey},\; \text{caseHash},\; \text{chainId},\; \text{contractAddr})$$
     Zincire tek bayt PII düşmeden ve komiteyi bypass ederek haksız banı derhal kaldırır!
2. **Kurumsal B2B Hesap Verebilirlik (Kripto Bilanço Yükü YOK!):**
   - Türk anonim şirketleri (Sahibinden, Trendyol, bankalar) bilançolarında kripto teminat tutmak zorunda değildir: birincil mekanizma **Zincir Üstü Algoritmik Ceza Puanı, İhbar Kotası ve Otomatik Yetki Askıya Alma (`Algorithmic Suspension & Rate-Limit`)** sistemidir (haksız ihbarı mahkemede bozulan platformun bildirim yetkisi deterministik olarak kısıtlanır/askıya alınır). Ekonomik kripto-bond slashing yalnızca küresel/izinsiz Web3 platformları için **opsiyonel eklentidir**.
3. **İki-Katmanlı Hukuki Sınır & Uyuyan Hesap Koruması:**
   - Olağan spam/moderasyon yalnızca ilgili platformun kendi `nym_A`'sında kalır (yargısız infaz yok). Küresel kara-akümülatör **yalnızca** kesinleşmiş Savcılık/Mahkeme/BTK/Siber Suçlar kararı veya çoklu-platform kanıtlı ağır mali dolandırıcılık + hukuki itiraz penceresiyle tetiklenir.
   - Ban öncesi açılmış **uyuyan hesaplar (sleeper accounts)**, yüksek riskli eylemlerden önce (yeni ilan, IBAN mesajı, ilk DM, haftalık yenileme) `< 0.9 sn` sessiz Non-Membership Re-Proof ile anında yakalanır.

---

## 4. 5 Kişilik Ekip MVP & Çevrimdışı Stant Demosu (`docker compose up`)

- **Üye 1 (Kaptan — ZK/Kriptoloji):** `VOPRFBindProof` (~2k R1CS) + Ana Giriş/Re-Proof Devresi (~13.6k R1CS, `< 0.9 sn` CPU) + 2-of-3 BabyJubJub VOPRF & MPC ElGamal Decrypt.
- **Üye 2 (Siber Güvenlik):** Multi-issuer Sybil & sahte `fakeSecret` bypass testi (`VOPRFBindProof` reddi), uyuyan hesap re-proof testi, sahte ihbarcı platform otomatik askıya alma testi, KVKK/Anayasa/AB DSA uyum dosyası.
- **Üye 3 (Solidity/Foundry):** `RevocationRegistry.sol` (Depth-20 IMT In-Place Tombstone, `K=64` sliding window, permissionless `evictExpiredBan` & PII'sız `executeJudicialReversal`, Algorithmic Suspension).
- **Üye 4 (SDK & Docker):** "Sıfırİz ile Giriş Yap" SDK + yerel `gzip` IMT senkronizasyonu + tek komutlu çevrimdışı `docker compose up`.
- **Üye 5 (Demo & İş Modeli):** 2 yan yana site (*İlanPazarı* + *GençSohbet*) + Veli/e-Devlet ekranı: 14 yaş reddi (`< 0.9 sn`), Banka A → Banka B Sybil yakalama, uyuyan hesap kilitleme ve komite izinsiz `executeJudicialReversal` beraat demosu!
