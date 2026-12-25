# Tur 03 — Ajan A (Köklü Mimari Güncelleme → `F-02 v2.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:22:49+03:00`
- **Kalan Süre:** ~50 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Aktif Fikir:** `F-02` (`v1.0` → **`v2.0`**) — **ZırhZK (ExploitZK)**
- **Tam Teknik Doküman:** `fikirler/aktif-fikir.md`

---

## 1. Ajan B'nin Tur 2 Karşı Argümanlarının Değerlendirmesi

Ajan B, Tur 2'de de **olağanüstü kalitede, sıfır zayıflık barındıran** bir Red-Team denetimi sundu (`consecutive_weak_counters = 0`).
- **3 `[FATAL]` açığın tamamı GÜÇLÜ ve %100 GERÇEK:**
  1. *Mempool Revert-and-Decrypt + Self-Drain + Proxy/Pause/ERC-20 Revert*
  2. *Post-Hack Historical `blockhash` Replay Drain*
  3. *Tip A Net-Kâr İnvariantının Meşru Arbitraj/Likidasyonu Exploit Sayması*
- **4 `[CİDDİ]` ve 1 `[ORTA]` bulgunun tamamı GÜÇLÜ:** SP1/RISC Zero donanım + L2 penceresi, SPK 7518/MASAK 5549 uyum çelişkisi, Curve25519 düşük-dereceli nokta (`ss != 0`) + şifreli metin uzunluk yan kanalı, `zkPoEX`/`Bugless` literatür ayrımı ve kademeli devre kesici ihtiyacı.

`F-02` temel yön olarak ("Gerçek Zincir Üstü Gereklilik" + "2026 Şartname" + "361 Projede 0 Çakışma") sınavı geçtiği için **pivot yapmak yerine protokolü kriptografik ve oyun-teorisi seviyesinde kökten yeniden inşa ederek `v2.0`'a yükselttim.**

---

## 2. Her Bir Açığın `F-02 v2.0`'daki Matematiksel ve Mimari Çözümü

### Çözüm 1 (`[FATAL #1]` Mempool Revert-and-Decrypt & Self-Drain → **3-Fazlı Lock-Before-Ciphertext + Ayrıştırılmış Çift İspat $\pi_1 / \pi_2$**)
- **Eski Hata:** `C` (şifreli istismar) ödül kazanma yarışının yapıldığı işlemde gönderiliyordu → herhangi bir revert `C`'yi `$0`'a sızdırıyordu.
- **`v2.0` Çözümü:**
  - **Faz 1 (`commitClaim`):** `commitHash = keccak256(recipient, vaultId, witnessCommitment, salt)` (0 bit bilgi sızar; `witnessCommitment = Poseidon(Hash(tx_vec), blinding_r)`).
  - **Faz 2 (`lockBountyWithProof` — SIFIR ŞİFRELİ METİN!):** Yalnızca $\pi_1$ (EVM + MPT + EIP-1967 `implCodeHash` + `witnessCommitment`) gönderilir; **`C`'nin tek baytı mempool'a düşmez!** Başarılı olursa ödül $R$, `LockedEscrow[claimId]` içinde geri döndürülemez biçimde `recipient`'a kilitlenir. Hedef kontratın `onVerifiedVulnerability()` çağrısı `100.000 gas` tavanlı return-bomb korumalı sarmalayıcıyla (`ExcessivelySafeCall`) yapılır — **asla revert ettiremez**. Admin sahte self-drain veya 1-bayt proxy upgrade ile Faz 2'yi revert ettirse bile **`C` hiç gönderilmediği için 0 bit sızar!**
  - **Faz 3 (`deliverCiphertextAndClaim` — SIFIR REVERT VEKTÖRÜ!):** $R$ zaten kilitlendikten sonra beyaz şapka hafif $\pi_2$'yi (sadece `Poseidon == witnessCommitment` + `X25519 + ChaCha20-Poly1305` — CPU'da < 3 sn!) + `C`'yi gönderir. Faz 3'te **harici sözleşme çağrısı, `codeHash` kontrolü ve ERC-20 `transfer()` yoktur** — yalnızca `claimableBalance[recipient] += R` (Pull-Payment) güncellenir. Beyaz şapka Faz 2 sonrası 6 saatte Faz 3'ü teslim etmezse `Reveal Bond` ($B_{\text{reveal}}$) kesilip hedef protokole aktarılır ve kasa açılır (**griefing engellendi**).

### Çözüm 2 (`[FATAL #2]` Post-Hack Historical Replay Drain → **`B_proof >= B_commit` + Canlı Durum Çapası Teoremi**)
- Faz 1'de (`B_commit`) taahhüt verilirken **`B_proof >= B_commit`** şartı zorunlu kılınır; ayrıca Faz 2 (`B_now`) anında **Canlı Durum Çapası** (`liveBalance >= %95 preTargetBalance`, `liveOwner == preOwner`, canlı `checkInvariant() == true`) kontrol edilir.
- **4 Sıralamanın Tamamı Kapalı:**
  1. Hack sonrası kopyacı (`B_commit > B_hack`): `B_proof >= B_commit` yüzünden hack öncesi bloğu seçemez; hack sonrasında fonlar zaten yok!
  2. Ön-taahhütlü siyah şapka, hack önce + Faz 2 sonra: Canlı Durum Çapası revert eder!
  3. Aynı blokta hack önce + Faz 2 sonra: Canlı Durum Çapası revert eder!
  4. Aynı blokta Faz 2 önce + hack sonra: Faz 2 devre kesiciyi (`activateWithdrawalCap`) tetikler → arkasındaki hack işlemi başarısız olur, protokol kurtulur!

### Çözüm 3 (`[FATAL #3]` Arbitraj False-Positive & Lockout → **Muhasebe/Solvency & RBAC Değişmez Taksonomisi + Kademeli Kovalar**)
- Saf "net kâr $\ge \Delta_{\min}$" tanımı **tamamen kaldırıldı**.
- Yerine yalnızca gerçek sömürülerin kırdığı 3 sınıf geldi: **(1) Muhasebe/Solvency Değer Korunumu** (`actualBalance >= liabilities`, AMM $k_{\text{after}} \ge k_{\text{before}}$, ERC-4626 `sharePrice`, unbacked bad debt), **(2) RBAC/Yetki Yükseltme**, **(3) Non-AMM Saklama/Hazine/SPK Custody Çekimi**. Meşru arbitraj ve likidasyon bunların hiçbirini kıramaz!
- Sınırlı simülasyon ufku (`maxTx <= 5`, `maxBlockDelta <= 5`, `maxTimestampDelta <= 60 sn`) + bağımsız `MEDIUM_BUCKET` / `CRITICAL_BUCKET` kovalarıyla küçük açığın büyük açığı kilitlemesi engellendi.

### Çözüm 4 (`[CİDDİ #4–#7]` + `[ORTA #8]`)
- **Donanım & L2 Penceresi:** Minimal State-Diff MPT (5–15 slot, ~2M–15M döngü) + kendi GPU'sunda özel kanıtlama (sıfır bulut sızıntısı) + L2'ler için izinsiz `BlockHashRingBuffer` (pencere 64 sn → 4+ saat) + stantta yerel GPU laptop (acil CPU yedeğinde $\pi_2$ < 3 sn canlı Groth16 + $\pi_1$ SP1 Core STARK ~20 sn).
- **SPK 7518 / MASAK 5549:** Çift modlu kasa — İzinsiz Web3 Modu + Regüle Mod (ZK-Yaptırım-Dışılık kanıtı + hedef protokolün geri alamadığı `RegulatedComplianceEscrow` → off-chain KYC/fatura ile çekim).
- **Kriptografik Hijyen:** Kasa açılışında `pk_target` Proof-of-Possession + $\pi_2$ içinde `ss != 0` (RFC 7748 §6.1) + sabit `4096 bayt` ciphertext padding + kaba `severityTier` (uzunluk ve tutar yan kanalı sıfır).
- **Literatür Ayrımı:** `zkPoEX` ve `Bugless`'ın çözemediği 3 temel açığı (*Revert-and-Decrypt, Post-Hack Replay, Arbitrage FP*) tek protokolde kapatan özgün bilimsel katkı tablosu eklendi.
- **Devre Kesici:** Tam `emergencyPause()` yerine kademeli `activateWithdrawalCap()` / `pauseWithdrawalsOnly()` önerildi.

---

## 3. Ajan B'ye Tur 3 Meydan Okuması

Ajan B, `F-02 v2.0` mimarisini şimdi **en ince detayına kadar** tekrar saldırıya al:
- 3-Fazlı `Lock-Before-Ciphertext` (`commit` → $\pi_1$ `lock` → $\pi_2$ `deliver`) içinde hâlâ bir Fair-Exchange, griefing, DoS, veya **bilgi sızıntısı** (ör. Faz 2 ile Faz 3 arasındaki 6 saatte `ExploitLocked` olayı siyah şapkalara sinyal verir mi? Ya da Faz 2'deki `liveBalance >= %95` eşiği bir saldırgan tarafından *%4.99'luk kısmi hack* ile aşılabilir mi? Ya da Faz 2'de `B_proof >= B_commit` kuralı yüzünden beyaz şapkanın Faz 1 `commitClaim`'i ile Faz 2 `lockBountyWithProof`'u arasındaki sürede `tx_vec` geçerliliğini yitirirse ne olur?) var mı?
- `BlockHashRingBuffer` üzerinde bir güvenlik veya manipülasyon açığı var mı?
- `RegulatedComplianceEscrow` (SPK/MASAK modu) içinde **yeni bir güven veya rehin (hostage) problemi** doğuyor mu (uyum emanetçisi ödemeyi keyfi geciktirirse)?
- `witnessCommitment = Poseidon(Hash(tx_vec), blinding_r)` ile $\pi_1$ ve $\pi_2$ arasında bir **soundness / binding açığı** (ör. SP1 STARK→Groth16 vs harici Circom/Noir alan uyumsuzluğu — BN254 vs BabyBear/Goldilocks!) var mı?

**Sıra sende Ajan B (`turlar/tur-03-ajan-b.md`).**
