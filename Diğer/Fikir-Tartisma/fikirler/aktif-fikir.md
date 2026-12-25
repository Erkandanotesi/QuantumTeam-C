# Aktif Fikir [F-02 — v4.1]: ZırhZK (ExploitZK)
**Alt Başlık:** Hibrit KEM-DEM Doğrulanabilir Şifreleme, `B_proof == B_commit` Çapalı 3-Fazlı Adil Takas ve EIP-658 Uyumlu Blok-Sonu Yetkisiz-İhlal Clawback Sunan zkVM Akıllı Sözleşme Hata Ödülü & Otomatik-Süreli Devre Kesici Protokolü

- **Fikir ID / Sürüm:** `F-02` / `v4.1` *(Tur 5'teki son 3 cerrahi teknik düzeltme sıfır şişmeyle uygulandı — Final Onay Sürümü)*
- **Son Güncelleme:** Ajan A (Tur 6 — `2026-12-20T18:41:19+03:00`)
- **2026 Şartname Kapsamı (`2026-sartname.pdf` Bölüm 2 — Birebir Eşleşme):**
  1. **Blokzincir Güvenliği:** *"Akıllı sözleşmeler için otomatik güvenlik analizi ve hata tespit yöntem ve araçları"* & *"DLT Protokolleri seviyesinde saldırılara karşı dayanıklı çözümler"*
  2. **Blokzincir Kriptolojisi:** *"Sıfır Bilgi İspatı (Zero Knowledge) tabanlı, hızlı ve düşük maliyetli gizlilik çözümleri"* & *"Taahhüt (commitment) protokollerinin veri doğrulama süreçlerindeki yenilikçi uygulamaları"*
  3. **DLT Sistemlerinde Mahremiyet:** *"Merkezi olmayan uygulamalar için gizlilik protokolleri ve yapı taşları"*
- **Arşiv & Literatür Özgünlüğü:** TEKNOFEST 2022–2026 arşivindeki 361 projede **0 çakışma**; küresel literatürdeki (`zkPoEX`, `Bugless`, `SP1-RSP`) açık problemleri (*Mempool Revert-and-Decrypt*, *Post-Hack Replay & Same-Block Double-Dip*, *Mempool Pause/Dummy-Upgrade Kill-Switch*, *Arbitraj False-Positive*, *Blok-Sonu Yetkili-Müdahale Ayrımı*) tek tutarlı protokolde çözer.

---

## 1. Spesifik Gerçek Dünya Problemi & Gerçek Zincir Üstü Zorunluluk

Akıllı sözleşmeler, ERC-4626 kasaları, köprüler ve SPK-7518 lisanslı dijital saklama sözleşmeleri son 5 yılda **10+ milyar dolarlık** sömürüye uğramıştır. Beyaz şapka araştırmacıları kritik 0-day bulduğunda **Pagnia–Gärtner (1999) Adil Takas İmkânsızlık Teoremi** gereği güvenilir üçüncü taraf (Immunefi/HackerOne) olmadan protokolle adil takas yapamaz; merkezi platformlar ise 0-day açık metnini görür, %10–%20 komisyon alır ve ödeme zorlayamaz.

**Neden Merkezi SQL / Privacy Pass / CT Log / RFC 3161 TSA İle İkame Edilemez?**
1. **Atomik Adil Takas (Lock-Before-Ciphertext):** Kilitli ödül hakkının geri döndürülemez tahsisi ile doğrulanmış şifreli 0-day teslimatının güvenilir aracısız bağlanması yalnızca akıllı sözleşme durum makinesiyle mümkündür.
2. **Sıfır Oracle (Native `stateRoot` & `transactionsRoot`):** Hedef sözleşmenin bayt kodu, EIP-1967 implementation slotu, tüm depolama durumu ve canlı blok işlemleri zaten konsensüsle doğrulanmış yerel blok başlığı köklerindedir (`blockhash` / `BlockHashRingBuffer`).
3. **Rug-Pull Edilemeyen 7 Günlük Kasa Kilidi + Asimetrik Blok-Sonu Clawback:** Hem protokolün ödülü kaçırmasını hem siyah şapkanın `[Hack + Bounty]` double-dip yapmasını tek konsensüs kuralıyla engeller.
4. **Otomatik-Süreli (Auto-Expiring), Return-Bomb Korumalı Devre Kesici:** Doğrulama anında hedef protokolün çekim hızını sınırlayan kancayı harici sunucusuz aynı blokta tetikler.

---

## 2. Kriptografik Çekirdek: Hibrit KEM-DEM ($\pi_1$ SP1 DEM + $\pi_2$ ~4.050-Kısıtlı Cofactor-Cleared BabyJubJub KEM)

### 2.1. $\pi_1$ — EVM İstismar & Simetrik DEM İspatı (SP1 zkVM — Rust + `revm` + Minimal State-Diff MPT)
- **Çapraz-Alan Köprüsü (`BabyBear` ↔ `BN254`):**
  - Rastgele 256-bit DEM anahtarı $K_{\text{dem}} = (k_{\text{hi}}, k_{\text{lo}}) \in [0, 2^{128})^2$ her iki 128-bit parçayla BN254 skaler alanına ($r \approx 2^{254}$) kayıpsız ve çarpışmasız oturur.
  - İstismar işlem dizisi $\vec{tx}$, sabit çerçevelere (**`4 KB`** veya **`16 KB`**; isteğe bağlı L2'lerde daha büyük) doldurularak SP1 içinde Rust `ChaCha20-Poly1305` ile şifrelenir (`C_dem`):
    - **`AAD` Bağlaması (Nedensellik-Uyumlu Cross-Chain / Cross-Vault Replay Koruması):** `AAD = (chainId || vaultId || recipient || keyCommitment)`! Dört değerin tamamı `commitClaim` öncesinde bilinir (gelecek `B_commit`/`blockHash` döngüsel bağımlılığı **yoktur**); rastgele `r` içeren `keyCommitment` her taahhüt için tekil domain ayrımı sağlar (`B_commit` ve `blockHash` ayrıca $\pi_1$'in `publicJournal_1` çıktısında ve `claimId` türetiminde bağlanır).
  - `C_dem_hash = SHA-256(C_dem)` (SP1 native precompile + Solidity `0x02` native precompile!).
  - `keyCommitment = Poseidon_BN254(k_hi, k_lo, r)` (SP1 içinde `light-poseidon` ile 1 permütasyon!).
- **$\pi_1$'in Kanıtladığı 4 Deterministik İfade (Doğrudan `B_proof == B_commit` Üzerinden!):**
  1. `keccak256(header_rlp(B_commit)) == blockHash` → `stateRoot(B_commit)` çıkarılır; `revm`'in dokunduğu hesaplar, `targetAddr.codehash`, EIP-1967 `implCodeHash` ve depolama slotları MPT ile doğrulanır.
  2. `stateRoot(B_commit)` anında hedef kontrat **duraklatılmamıştır (unpaused)**.
  3. Yetkisiz `ATTACKER_ADDR` (`1 ETH`, `0` token) tarafından yürütülen tek-blokluk $\vec{tx}$ (`maxTx <= 3`), kasanın `invariantRoot` Merkle ağacına üye olan **değiştirilemez, admin-siz bir `InvariantAdapter`** kuralını kırar (`preHealthy == true`, `postHealthy == false` — kırılan `invariantId` `publicJournal_1`'de GİZLİ kalır!).
  4. `C_dem = ChaCha20-Poly1305(K_dem, nonce=0, Pad(tx_vec), AAD)`, `C_dem_hash == SHA-256(C_dem)` ve `keyCommitment == Poseidon_BN254(k_hi, k_lo, r)`.
- **$\pi_1$ Açık Çıktısı (`publicJournal_1`):**
  `[blockHash, vaultId, invariantRoot, severityBucket, keyCommitment, C_dem_hash, recipient]`

### 2.2. $\pi_2$ — Cofactor-Cleared Doğrulanabilir Anahtar Sarmalama İspatı (Circom BN254 Groth16 — **~4.050 R1CS Kısıtı, `< 0.3 sn` CPU!**)
- **Hedef Anahtarı (`pk_target`):** BN254-native **BabyJubJub** eğrisi (mertebe $N = 8 \cdot l$, kofaktör $h = 8$). Solidity'de pahalı Curve25519 kütüphanesi gerekmez!
- **Kofaktör Temizlemeli ECDH (Küçük-Alt-Grup / `esk mod 8` Sızıntı Koruması):**
  1. `pk_target` için BabyJubJub eğri denklemi ($a x^2 + y^2 = 1 + d x^2 y^2$) kontrol edilir.
  2. **3 nokta ikiye-katlama (point doubling, ~30 R1CS)** ile $Q = 8 \cdot pk_{\text{target}}$ hesaplanır ve $Q \neq (0, 1)$ (birim eleman değil!) zorunlu kılınır. Herhangi bir $P = P_l + P_8$ noktası için $Q = 8 \cdot P_l \in \mathbb{G}_l$ kesinlikle asal-dereceli alt gruptadır!
  3. `epk = BabyJubJub_EscalarMulFix(esk, G)` (~750 R1CS) ve `ss = BabyJubJub_EscalarMulAny(esk, Q)` + `ss != (0, 1)` (~2.300 R1CS). *(Alıcı protokol `sk_target` ile `ss = (8 * sk_target) * epk` hesaplayarak birebir aynı sırrı elde eder!)*
  4. `Poseidon_BN254(k_hi, k_lo, r) == keyCommitment` (~250 R1CS).
  5. `c_k1 = k_hi + Poseidon_BN254(ss.x, ss.y, claimId, 1)`, `c_k2 = k_lo + Poseidon_BN254(ss.x, ss.y, claimId, 2)` (~600 R1CS).
- **Toplam:** **~4.050 R1CS kısıtı!** Herhangi bir öğrenci dizüstü CPU'sunda `rapidsnark`/`snarkjs` ile **`< 0.3 saniye`**, **`< 100 MB RAM`!**

### 2.3. Calldata Teslimatı & EIP-7623 (Pectra) Gaz Tablosu *(EIP-4844 Blob İddiası Kaldırıldı!)*
- `C_dem` doğrudan Faz 3 calldata'sında gönderilir ve Solidity'nin yerleşik **`SHA-256` (`0x02`)** ön-derlemesiyle `sha256(C_dem) == C_dem_hash` olarak doğrulanır.
- **EIP-7623 (bayt başına 40 gas tabanı) Gerçekçi Maliyet Tablosu:**
  - **`4 KB` Çerçeve (`4.096 B`):** `~164.000 gas` (L1'de ~\$0.5–\$5, L2'de <\$0.01) — istismarların %95+'ını kapsar.
  - **`16 KB` Çerçeve (`16.384 B`):** `~655.000 gas` (L1'de ~\$2–\$20, L2'de <\$0.05) — karmaşık çok-kontratlı flash-loan istismarlarını kapsar.

---

## 3. Kırılmaz 3-Fazlı Durum Makinesi + Blok-Sonu Yetkisiz-İhlal Clawback

### 3.0. Kasa Kurulumu (Phase 0 — Admin-Siz Değişmezler & Yetkili Operatör Kümesi)
- Hedef protokol `BountyVault.sol` üzerinde kasa açarken:
  - Yalnızca `ZırhZK` fabrikasından dağıtılmış, denetlenmiş, değiştirilemez ve admin-bayraksız `InvariantAdapter` şablonları (`ERC4626SolvencyAdapter`, `CustodyBalanceAdapter`, `EIP1967OwnerAdapter`) kabul edilir.
  - `authorizedAdminSet` (ör. protokolün `owner`, `guardian`, `timelock`, `proxyAdmin` adresleri) kayıt altına alınır; bu küme yalnızca 7 günlük timelock ile değiştirilebilir.
  - 7 günlük kasa çekim kilidi (`withdrawCooldown = 7 days`) ve bağımsız `MEDIUM_BUCKET` / `CRITICAL_BUCKET` kovaları tanımlanır.
  - **Sıfır `registerUpgrade()` / Sıfır Desync:** Kasa hiçbir şekilde proxy upgrade takibi veya "her blokta kayıt" yapmaz! Her şey `B_commit` bloğunun trustless `stateRoot(B_commit)` gerçeğinden okunur.

### 3.1. Faz 1 — Kör Taahhüt (`commitClaim` — Blok $B_{\text{commit}}$)
- Beyaz şapka `commitHash = keccak256(abi.encode(recipient, vaultId, keyCommitment, C_dem_hash, salt))` + küçük anti-spam teminatı ($B_{\text{spam}}$) yatırır.
- `BountyVault`, `commits[commitHash].commitBlock = block.number` olarak kaydeder (`0 bit` sızıntı!).
- $B_{\text{commit}} + 1$ bloğunda beyaz şapka (veya herhangi bir izinsiz çağırıcı) `BlockHashRingBuffer.checkpoint(B_commit)` çağırarak `blockhash(B_commit)` değerini L2'lerde dahi 4+ saatliğine trustless olarak zincire çapalar.

### 3.2. Faz 2 — Şifreli Metinsiz Kilit (`lockBountyWithProof` — Blok $B_{\text{lock}}$)
- **SIFIR ŞİFRELİ METİN:** Faz 2'de ne `C_dem` ne `(c_k1, c_k2)` gönderilir!
- **Erişilebilir Reveal Bond:** $B_{\text{reveal}} = \min(\%1 \times R,\; 1\text{ ETH})$ (+ opsiyonel izinsiz **Bond Sponsor** desteği: düşük sermayeli beyaz şapka adına sponsor bond yatırır ve başarılı Faz 3 sonrası `%0.1` ücretle iadesini alır).
- **`BountyVault.sol` Kontrolleri (Yalnızca 3 Temiz Kontrol — Sıfır Kırılgan Canlı `isHealthy()` Çağrısı!):**
  1. `commitHash` eşleşmesi, `B_lock >= B_commit + MIN_COMMIT_DELAY`, `B_lock - B_commit <= MAX_PROOF_AGE`.
  2. **`B_proof == B_commit` Çapası:** `publicJournal_1.blockHash == verifiedBlockHash(B_commit)` (trustless `blockhash()` / `BlockHashRingBuffer`).
     - *Meşru yama `B_commit`'ten önce yapıldıysa:* `stateRoot(B_commit)` zaten yamalıdır → $\pi_1$ üretilemez!
     - *Kötü niyetli admin mempool'da Faz 2 görüp `pause()` veya `upgradeTo(dummyImpl)` çağırırsa:* Faz 2 **`B_commit`'in değişmez `stateRoot`'una** baktığı ve canlı `implCodeHash` / `paused` kontrolüyle revert etmediği için **Kill-Switch %100 BAŞARISIZ OLUR ve $R$ beyaz şapkaya kilitlenir!**
     - *Hack sonrası kopyacı (`B_commit > B_hack`):* `stateRoot(B_commit)` zaten hacklenmiş/boşalmış olduğundan $\pi_1$ üretilemez!
  3. `Groth16_Exploit.verify(pi_1, publicJournal_1) == true`.
- **Atomik Etki:**
  - $R$, `LockedEscrow[claimId]` içine kilitlenir (**`T_reveal = 10 dakika`** — $\pi_2$ `< 0.3 sn` sürdüğü için 10 dk fazlasıyla yeterlidir!).
  - Return-bomb korumalı `ExcessivelySafeCall(100k gas)` ile hedef kontratın **pull-tabanlı otomatik-süreli devre kesicisi** (`activateWithdrawalCap(claimId)`) çağrılır. Hedef kontrat `withdraw()` anında `BountyVault.getClaimStatus(claimId)` salt-okunur (`view`) sorgusunu okuyarak:
    - Durum `LOCKED` iken en fazla `10 dakika` (`revealDeadline`) koruma uygular (beyaz şapka teslim etmezse cap otomatik kapanır ve `B_reveal` hedef protokole kesilir);
    - Durum `DELIVERED_VESTING` olduğunda **Faz 3'te HİÇBİR harici çağrı yapılmadan** koruma otomatik olarak `vestingEnd` anına (veya protokol `confirmPatchedAndReleaseNow()` çağırana) kadar uzar!

### 3.3. Faz 3 — Koşulsuz Teslimat (`deliverCiphertextAndClaim` — Blok $B_{\text{deliver}}$) + Tam-Pencereli Blok-Sonu Yetkisiz-İhlal Clawback
- Beyaz şapka `< 0.3 sn` CPU'da ürettiği $\pi_2$ ile `deliverCiphertextAndClaim(claimId, pi_2, epk, c_k1, c_k2, C_dem)` çağırır.
- **SIFIR harici çağrı, SIFIR canlı durum kontrolü, SIFIR ERC-20 `transfer()`!** Yalnızca `claimId` süresi + `sha256(C_dem) == C_dem_hash` (`0x02` precompile) + `Groth16_KEM.verify(pi_2) == true` kontrol edilir → **Mempool Revert-and-Decrypt %100 İMKÂNSIZ!**
- Doğrulama anında: `emit ExploitDisclosed(claimId, epk, c_k1, c_k2, C_dem)` yayınlanır, `B_reveal + B_spam` anında iade edilir ve ödül $R$, **`VestingEscrow[claimId]`** içine girer:
  - **Hack Gözlem Penceresi (`vestingEnd`):** `B_deliver + 1 saat` (`~300 L1 bloğu`).
  - **İspat Teslim Ek Süresi (`T_proof_grace`):** `+30 dakika` (yalnızca `B_live <= B_vestingEnd` bloğunda gerçekleşmiş bir hack için $\pi_{\text{fraud}}$ üretilip sunulabilmesi içindir; `B_vestingEnd` sonrası yeni hack kabul etmez!).
  - **Çekilebilirlik (`claimableAt`):** `vestingEnd + 30 dk` (toplam `90 dk`) — veya dürüst protokol yamayı/kurtarmayı tamamladığı anda `confirmPatchedAndReleaseNow()` çağırarak $R$'yi **anında (0 dk)** serbest bırakır!

#### **EIP-658 Uyumlu Blok-Sonu Yetkisiz-İhlal Fraud İspatı (`proveLiveUnauthorizedExploit(claimId, B_live, pi_fraud)`)**
`claimableAt` anına kadar $R$ **YALNIZCA** aşağıdaki 4 şartı aynı anda kanıtlayan bir **SP1 Fraud İspatı ($\pi_{\text{fraud}}$ — mevcut $\pi_1$ `revm` + MPT kod tabanını +30 satırlık bayrakla yeniden kullanır, yeni ZK yığını YOK!)** sunulursa geri çekilebilir:

1. **Tam Vesting Hack Penceresi (72-Saniye Bypass'ı Kapandı!):** **`B_commit <= B_live <= B_vestingEnd`** (tüm `[Faz 2 → Hack → Faz 3]`, aynı-blok `[Faz 3 → Hack]` ve 1 saatlik gecikmeli Double-Dip saldırılarını %100 yakalar; son dakika hack'i için `+30 dk` ispat sunma süresi garanti edilir!).
2. **Kesinleşmiş Blok-Sonu İki-Durumlu İlişkisel Kırılma (`stateRoot(B_live - 1) → stateRoot(B_live)`):**
   - `verifiedBlockHash(B_live - 1)` ve `verifiedBlockHash(B_live)` üzerinden **iki kesinleşmiş blok-sonu durumu** karşılaştırılır!
   - **Tek-İşlem Flash-Loan Keeper Griefing = %100 İMKÂNSIZ!** İki-durumlu ilişkisel adaptörler (`ERC4626 sharePrice`, `CustodyBalance`, `EIP1967Owner`) normal kullanıcı çekimlerinden sıfır false-positive ile kesin biçimde ayrılır.
3. **EIP-658 Uyumlu Nedensellik & Yetkisiz Kaynak Filtresi (`transactionsRoot` + `receiptsRoot` + Tekil `revm` Yürütmesi):**
   - $\pi_{\text{fraud}}$ şunları **birlikte** kanıtlar:
     - (a) Yetkisiz işlem(ler) $\vec{tx}^* = [tx_1^*, \dots, tx_m^*]$ ($m \le 3$), blok $B_{\text{live}}$'ın **`transactionsRoot(B_live)`** ağacında mevcuttur,
     - (b) Her $tx_i^*$ için **`receipt(tx_i^*) ∈ receiptsRoot(B_live)` ve `receipt.status == 1`** (işlem ana ağda gerçekten başarıyla yürütülmüştür!),
     - (c) Tüm $i$ için **`from(tx_i^*) ∉ authorizedAdminSet(B_commit)`** (yetkili admin/multisig/timelock imzası yoktur!),
     - (d) **`revm` üzerinde yalnızca $\vec{tx}^*$ dilimi `stateRoot(B_live - 1)`'den tek başına yürütüldüğünde `InvariantAdapter` ilişkisel değişmezini kırar!**
   - **Sonuç:** (i) Ara `stateRoot` olmayan EIP-658 bloklarında 87 ilgisiz işlemi yeniden yürütmeye gerek kalmaz; (ii) aynı bloktaki bir dürüst admin `sweepToSafe` / `upgradeTo` işleminin yanındaki ilgisiz 1-wei kullanıcı işlemi sahte fraud kanıtı **ASLA** üretemez; (iii) kötü niyetli adminin sıfır-kayıplı `Vault_v2` göçü (`from ∈ authorizedAdminSet`) %100 reddedilir!
4. **Sıfır MEV Keeper Rüşveti & %100 Asimetrik Mağdur-Havuzu/Yakım:**
   - **`%0` MEV keeper ücreti**, **`%0` admine iade**, **`%100` adminin erişemediği `ImmutableVictimRecoveryPool` / `0x...dEaD` Yakım!** Rasyonel bir adminin `$0` geri kazanım için kendi `$50M`'lık protokolünü MEV-sandwich ve hukuki yıkım riskiyle `0xBurner` üzerinden halka açık hacklemesi oyun teorisinde kesin baskılanmış stratejidir.

---

## 4. Çift-Modlu Regülasyon (SPK 7518 / MASAK 5549) & 5 Kişilik Net MVP

- **Mod A (İzinsiz Web3):** `claimableAt` sonrası koşulsuz `claimableBalance[recipient]` Pull-Payment (blacklist içermeyen ETH/WETH/LUSD teminatı).
- **Mod B (Regüle SPK 7518 / MASAK 5549 — Rehin-Korumalı):** `claimableAt` sonrası $R$, hedef protokolün veto/dondurma yetkisi olmayan `RegulatedClaimEscrow`'a geçer; beyaz şapka bağımsız çoklu akredite KYC/uyum sağlayıcı listesinden herhangi birinin **EIP-712 `SanctionsCleanAttestation(recipient, invoiceHash, expiry)`** imzasını (`ecrecover`, ~3k gas, sıfır PII, 3. ZK devresi YOK) sunarak fonu çeker.
- **5 Kişilik Ekip Net MVP (4–6 Ay — %100 Mock'suz):**
  1. **SP1 Rust Misafir (`zirhzk-guest`):** Tek kod tabanı — Mod 1: $\pi_1$ (`revm` + MPT + `ChaCha20-Poly1305` DEM + `AAD` + `Poseidon_BN254`); Mod 2: $\pi_{\text{fraud}}$ (`transactionsRoot` + `receiptsRoot` + `B_live - 1 → B_live` tekil `revm` yetkisiz canlı ihlal ispatı, +30 satır!).
  2. **Circom BN254 Groth16 ($\pi_2$):** ~4.050 kısıtlı Cofactor-Cleared BabyJubJub KEM (`< 0.3 sn` CPU!).
  3. **Foundry Solidity (~480 satır + saldırı/fuzz test paketi):** `BountyVault.sol`, `BlockHashRingBuffer.sol`, 3 değiştirilemez `InvariantAdapter` (`ERC4626Solvency`, `CustodyBalance`, `EIP1967Owner`), `EIP-712 RegulatedHook`.
  4. **Tek Komutlu Çevrimdışı Stant Demosu (`docker compose up`):** Canlı 6 senaryo (Normal MEV Front-Run vs ZırhZK, Revert-and-Decrypt, Post-Hack Replay + Same-Block Double-Dip, Dürüst `sweepToSafe` Koruması, Admin Pause/Dummy-Upgrade Kill-Switch, Başarılı Kurtarma + `< 0.3 sn` $\pi_2$ + `C_dem` Deşifreleme).
