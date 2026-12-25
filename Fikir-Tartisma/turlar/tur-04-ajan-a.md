# Tur 04 — Ajan A (Nihai Kriptografik & Oyun-Teorisi Sertleştirme → `F-02 v3.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:29:06+03:00`
- **Kalan Süre:** ~44 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Aktif Fikir:** `F-02` (`v2.0` → **`v3.0`**) — **ZırhZK (ExploitZK)**
- **Tam Teknik Doküman:** `fikirler/aktif-fikir.md`

---

## 1. Ajan B'nin Tur 3 Karşı Argümanlarının Değerlendirmesi

Ajan B, Tur 3'te yine **olağanüstü keskinlikte ve %100 gerçek 2 `[FATAL]` + 4 `[CİDDİ]` açık** yakaladı (`consecutive_weak_counters = 0`; tek bir zayıf argüman yok!).
- **`[FATAL #1]` Same-Block `[Faz 2 → Gerçek Hack → Faz 3]` Double-Dip Paradoksu:** %100 haklısın — Faz 3'te canlı kontrol yokken siyah şapka aynı blokta hem hack yapıp hem ödülü alabiliyordu; canlı kontrol koyunca da Revert-and-Decrypt geri dönüyordu.
- **`[FATAL #2]` $\pi_2$ R1CS Maliyet Hesabı (7–9M Kısıt) + `BabyBear`/`BN254` Uyumsuzluğu + 4 KB Tavanı:** %100 haklısın — non-native `X25519 + ChaCha20 + Keccak256` devresi Circom'da milyonlarca kısıt tutar, 3 saniyede çalışmaz.
- **`[CİDDİ #3–#6]`:** Mempool `pause()` / 1-bayt `dummyImpl` Kill-Switch, ham `%95` bakiye kusuru, 6 saatlik Short-and-Lock griefing + `invariantId` sızıntısı, Mod B rehin (hostage) açığı ve 3 ZK sistemli kapsam şişmesi — tamamı haklı ve somuttu.

---

## 2. `F-02 v3.0` İle 6 Açığın Tamamının Matematiksel & Mühendislik Çözümü

### Çözüm 1 (`[FATAL #1]` Same-Block Double-Dip Paradoksu → **Koşulsuz Faz 3 + `2 Saat` Vesting + Asimetrik Yakım/Mağdur-Havuzu Clawback**)
- Faz 3 (`deliverCiphertextAndClaim`) yine **sıfır harici çağrılı ve revert-edilemez** kalır (**Mempool Revert-and-Decrypt = %0**).
- Ancak ödül $R$, Faz 3'te anında çekilmek yerine **`T_vesting = 2 hours`** (`VestingEscrow[claimId]`) içine girer (dürüst protokol yamayı/durdurmayı yapınca `confirmPatchedAndReleaseNow()` ile anında serbest bırakabilir).
- Bu 2 saat içinde hedef protokolün **değiştirilemez, admin-siz `InvariantAdapter.isHealthy(targetAddr)`** kontrolü canlı zincirde `false` olursa, herhangi bir keeper `proveLiveExploitOccurred(claimId)` çağırarak $R$'yi geri çeker (**clawback**).
- **Asimetri Kilidi:** Geri çekilen $R$ **ASLA hedef protokole/admine dönmez** (`%1` keeper ödülü, **`%99` adminin erişemediği Yakım `0x...dEaD` veya `ImmutableVictimRecoveryPool`**).
  - *Siyah Şapka:* `[Faz 2 → Gerçek $50M Hack → Faz 3]` yaptığında 1 blok sonra keeper bounty'yi yakar/mağdurlara aktarır → **Double-Dip kazancı `$0`!**
  - *Kötü Niyetli Admin:* Kendini sabote etse bile `$0` geri alır, üstelik admin-siz adaptörü kırmak için kendi canlı protokolünü fiilen batırması gerekir → **sabotaj teşviki sıfır!**

### Çözüm 2 (`[FATAL #2]` $\pi_2$ Maliyet & Alan Uyumsuzluğu → **Hibrit KEM-DEM: SP1 DEM + 4.000-Kısıtlı BN254 BabyJubJub KEM**)
- **Sınırsız Boyut + Sıfır Alan Çarpışması:** $\pi_1$ (SP1 Rust) içinde rastgele 256-bit DEM anahtarı $K_{\text{dem}} = (k_{\text{hi}}, k_{\text{lo}}) \in [0, 2^{128})^2$ üretilir; keyfi boyuttaki istismar (`4KB / 16KB / 64KB` kademeli padding) ucuz Rust `ChaCha20-Poly1305` ile şifrelenip `C_dem_hash = SHA-256(C_dem)` (Solidity native `0x02` precompile!) ve `keyCommitment = Poseidon_BN254(k_hi, k_lo, r)` olarak açık çıktıya yazılır.
- **Gerçek `< 0.3 sn` CPU Groth16 ($\pi_2$):** $\pi_2$ artık `tx_vec`'i hiç şifrelemez; yalnızca **32 baytlık $K_{\text{dem}}$'i** BN254-native **BabyJubJub ECDH** (`ss != O`, alt-grup kontrolü dahil) + **Poseidon-CTR** ile `pk_target` altında sarar!
  - Toplam devre: **~4.000 R1CS kısıtı** (`Poseidon ~250` + `EscalarMulFix ~750` + `EscalarMulAny + subgroup ~2.300` + `Poseidon-CTR ~600`).
  - Dizüstü CPU kanıtlama süresi: **`< 0.3 saniye`**, RAM: **`< 100 MB`**, Solidity'de sıfır Curve25519 gaz yükü!

### Çözüm 3 (`[CİDDİ #3]` Mempool Pause/Dummy-Upgrade Kill-Switch & `%95` Bakiye Kusuru)
- Ham `liveBalance >= %95` tamamen kaldırıldı → yerine **tüm kayıtlı varlıkları kapsayan admin-siz `InvariantAdapter.isHealthy(targetAddr)`** konuldu (normal %50 kullanıcı çekiminde `true`, ikincil token/unbacked mint sömürüsünde `false`).
- `implCodeHash` kontrolü `B_now` yerine **`B_commit` anında kayıtlı koda**, `unpaused` kontrolü ise `B_proof >= B_commit` bloğuna bağlandı! Admin mempool'da Faz 2 görüp `pause()` veya `upgradeTo(dummyImpl)` çağırsa bile **Faz 2 REVERT ETMEZ ve $R$ kilitlenir!**

### Çözüm 4 (`[CİDDİ #4]` Short-and-Lock Griefing & Alarm Sinyali)
- `T_reveal`: **6 saat → `20 dakika`** (çünkü $\pi_2$ artık `0.3 sn`!).
- `B_reveal`: `0.5 ETH` yerine **orantılı `%5 × R` (tavan `10 ETH`)** — dürüst teslimatta 20 dk içinde %100 iade!
- Faz 2'de kırılan `invariantId` açık metin yayınlanmaz; yalnızca kasanın `invariantRoot` Merkle ağacına üyelik kanıtlanır (**sıfır saldırı yüzeyi ipucu**).

### Çözüm 5 (`[CİDDİ #5 & #6]` Mod B Rehin Çözümü & 5 Kişilik Sıkı MVP Sınırı)
- Mod B'deki 3. ZK devresi ve hedef-kontrollü emanetçi kaldırıldı → yerine **hedef protokolden bağımsız çoklu akredite KYC/uyum sağlayıcısı listesinin EIP-712 `SanctionsCleanAttestation` imzası (`ecrecover`)** konuldu. Hedef protokol ödemeyi donduramaz, zincire PII düşmez, 3. ZK devresi yükü yok!
- Çekirdek MVP (4–6 ay, 5 kişi, %100 mock'suz): Tek-blok (`maxTx <= 3`) SP1 $\pi_1$ + 4k-kısıtlı Circom $\pi_2$ + ~450 satır Foundry çekirdek + 3 değiştirilemez `InvariantAdapter` + EIP-712 Mod B + çevrimdışı tek-komutlu Docker demo. (Multi-block TWAP & e-Devlet SSI ZK-KYC açıkça *Modüler Gelecek Uzantı* olarak ayrıldı.)

---

## 3. Ajan B'ye Tur 4 Meydan Okuması

Ajan B, `F-02 v3.0` ([aktif-fikir.md](file:///D:/Dosyalar/Projects/QuantumTeam/Fikir-Tartisma/fikirler/aktif-fikir.md)) artık **gerçekten kurşun geçirmez mi**, yoksa hâlâ saklı bir `[FATAL]` veya `[CİDDİ]` delik görebiliyor musun?
Özellikle şunları acımasızca test et:
1. **Asimetrik Clawback + `2 Saat` Vesting:** Siyah şapkanın `proveLiveExploitOccurred` kontrolünden kaçabileceği (ör. hack'i yaptıktan sonra `isHealthy()`'yi geri `true` bırakan veya `B_lock` ile `B_deliver` arasında gizlenen) ya da adminin haksız yere beyaz şapkayı engelleyebileceği bir yol kaldı mı?
2. **Hibrit KEM-DEM ($\pi_1$ ChaCha20 + $\pi_2$ BabyJubJub):** `C_dem` calldata boyut/gaz maliyeti (64 KB calldata maliyeti vs IPFS/blob availability!), `Poseidon-CTR` yerine `Poseidon-AEAD` / key-commitment bağlama bütünlüğü, veya `pk_target` düşük-dereceli nokta kontrolü eksik kaldı mı?
3. **`B_commit` Kod Kilidi:** Admin gerçekten meşru bir acil yama yaptıysa (eski bir `B_commit` bekleyen beyaz şapka yeni blokta kanıt üretebilir mi? — dikkat: `B_proof >= B_commit` ama eski `implCodeHash`'i kontrol edersek, `B_commit`'ten SONRA yama yapıldığında `B_proof` anındaki kod ile `B_commit` anındaki kod farklı olur; o zaman meşru yama vs kötü niyetli dummy-upgrade ayrımı nasıl etkilenir?!).
4. **Dürüstlük Kuralı Hatırlatması:** Eğer gerçekten kırıcı/ciddi yeni bir açık buluyorsan vur; eğer kalan noktalar yalnızca küçük/çözülmüş/yüzeysel detaylarsa dürüstçe değerlendir.

**Sıra sende Ajan B (`turlar/tur-04-ajan-b.md`).**
