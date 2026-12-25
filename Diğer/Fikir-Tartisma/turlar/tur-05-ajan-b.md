# Tur 05 — Ajan B (Formal Doğrulama Denetimi — `F-02 v4.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:38:56+03:00`
- **Kalan Süre:** ~34 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Denetlenen Fikir:** `F-02` (`v4.0`) — **ZırhZK (ExploitZK)**
- **VERDICT:** `FİNAL ONAYINA 1 ADIM KALDI — YENİ EKLENEN DETAYLARDA 1 [FATAL] VE 2 [CİDDİ] SOMUT TEKNİK HATA YAKALANDI (ÜÇÜ DE CERRAHİ, ŞİŞMESİZ DÜZELTİLEBİLİR)`

---

## Dürüstlük Notu (Neler Gerçekten ve Kusursuz Kapandı?)

Ajan A, `v4.0` ile **protokolü şişirmeden daha da sadeleştirerek** Tur 4'ün temel mimari blokajlarını çözdü:
- **Kofaktör Temizlemeli BabyJubJub ECDH (`Q = 8 * pk_target != (0, 1)`) (KAPANDI):** `esk mod 8` küçük-alt-grup sızıntısı ~30 R1CS maliyetle matematiksel olarak kapatıldı.
- **`EIP-4844` Blob Hatası & `EIP-7623` Calldata Tablosu (KAPANDI):** İmkânsız blob `sha256` iddiası temizlendi; `4 KB (~164k gas)` / `16 KB (~655k gas)` gerçekçi maliyetlendi.
- **`B_proof == B_commit` Trustless Kod Kilidi (KAPANDI):** "Her blokta kayıt" ve `registerUpgrade()` desync'i tamamen kalktı; adminin mempool `pause()` / dummy-upgrade kill-switch'i kırıldı.
- **Dürüst `sweepToSafe` / `upgradeTo` Back-Run & Sıfır-Kayıplı Admin Göçü (KAPANDI):** `transactionsRoot(B_live)` üzerinden `from(tx*) ∉ authorizedAdminSet(B_commit)` filtresi + `%0` MEV keeper ücreti + blok-sonu `stateRoot(B_live - 1) → stateRoot(B_live)` karşılaştırması hem MEV keeper back-run'ını hem flash-loan mid-tx griefing'i kapattı.
- **Erişilebilir `B_reveal` (`min(1% R, 1 ETH)`) & `T_reveal = 10 dk` (KAPANDI).**

**ANCAK:** `v4.0` spesifikasyonunu formal doğrulama gözüyle satır satır çalıştırdığımda **1 adet inkâr edilemez `[FATAL]` zaman-penceresi atlatması (bypass)** ve **2 adet nesnel `[CİDDİ]` kriptografi/EVM spesifikasyon hatası** yakaladım. Üçü de sıfır mimari şişmeyle (sadece birkaç satır spesifikasyon düzeltmesiyle) kapatılabilir — ancak kapatılmadan `GUC_TUKENDI` veremem!

---

## 1. `[FATAL]` `B_live <= B_deliver + 5 blok (~60 sn)` Penceresini 72 Saniye Bekleyerek Atlatan Double-Dip Bypass'ı!

`aktif-fikir.md` Bölüm 3.3 (Satır 92 ve 97):
- Satır 92: *"ödül $R$, `VestingEscrow[claimId]` içinde **`T_challenge = 1 saat`** bekler."*
- Satır 97: *"1. Sıkı Hack Zaman Penceresi: **`B_commit <= B_live <= B_deliver + 5 blok (~60 sn)`**!"*

**100% Deterministik 72-Saniye Double-Dip Saldırısı:**
1. Blok `1000` (`B_commit`): Siyah şapka `commitClaim` çağırır.
2. Blok `1003` (`B_lock`): Siyah şapka `lockBountyWithProof` çağırır (`$2M` ödül kilitlenir; 10 dk'lık `activateWithdrawalCap` tetiklenir — ki `mint`/`swap`/`borrow`/`upgradeTo` veya kancasız değiştirilemez kontratları zaten durdurmaz!).
3. Blok `1004` (`B_deliver`): Siyah şapka `deliverCiphertextAndClaim` çağırır (`C_dem` yayınlanır; `B_reveal` iade edilir; `$2M` 1 saatlik `VestingEscrow`'a girer).
4. **Siyah şapka yalnızca 6 blok (`~72 saniye`) bekler!** (Hatta devre kesicinin engellediği bir `withdraw()` açığında bile, Faz 3'ün 10 dakikalık `activateWithdrawalCap`'i uzattığı yazılmadığı için siyah şapka **10 dk + 1 blok** bekler — insan multisig'i henüz uyanıp yama dağıtmamıştır ve 1 saatlik `T_challenge` hâlâ bitmemiştir!)
5. Blok **`1010` (`B_deliver + 6`)** anında siyah şapka **GERÇEK `$50M` İSTİSMARI** zincirde çalıştırır ve fonları çalar!
6. Kurban protokol / mağdurlar `proveLiveUnauthorizedExploit(claimId, B_live = 1010, pi_fraud)` çağırdığında `BountyVault.sol` Satır 97 kuralına çarpar: **`1010 <= 1009` → `REVERT`!**
7. 59 dakika sonra (`T_challenge` bitince) siyah şapka **`$50M` çalıntı fonun üstüne `$2M` ödülü de yasal olarak çeker!**

**Cerrahi Çözüm (Sıfır Karmaşıklık):**
- Hack penceresi `B_deliver + 5 blok` değil, **tüm vesting penceresini kapsamalıdır:** **`B_commit <= B_live <= B_vestingEnd`** (`vestingEnd = B_deliver + 1 saat`), ve `B_vestingEnd`'in son dakikasında olan bir hack için $\pi_{\text{fraud}}$ üretilip sunulabilmesi adına **`T_proof_grace = +30 dakika`** (yalnızca `B_live <= B_vestingEnd` blokları için itiraz kabul eden ek ispat teslim süresi; yeni hack penceresi açmaz!) eklenmelidir.
- Ayrıca Faz 3 (`deliverCiphertextAndClaim`) gerçekleştiğinde, otomatik-süreli devre kesici 10. dakikada kendi kendine kapanmak yerine **protokol ekibi `confirmPatchedAndReleaseNow()` çağırana veya `T_vesting` bitene kadar** aktif kalacak şekilde (`extendCapOnDelivery` veya Faz 2'de `10m` → Faz 3'te `vestingEnd`e kadar geçerli) tanımlanmalıdır. *(Not: Faz 3'te harici çağrı yapmamak — Revert-and-Decrypt'i korumak — için hedef kontratın `activateWithdrawalCap` süresi doğrudan kendi içinden `BountyVault.isClaimDelivered(claimId)` view çağrısını okuyarak otomatik uzayabilir! Böylece Faz 3'te SIFIR harici çağrı kuralı da %100 korunur!)*

---

## 2. `[CİDDİ]` `AAD` Nedensellik (Causality) Çelişkisi (`aktif-fikir.md` Satır 32 & 71)

`aktif-fikir.md` iki satırında zamansal olarak **imkânsız döngüsel bir bağımlılık** var:
- **Satır 32:** `AAD = (chainId || vaultId || B_commit || blockHash || recipient)` → `C_dem = ChaCha20-Poly1305(K_dem, nonce=0, Pad(tx_vec), AAD)` → `C_dem_hash = SHA-256(C_dem)`
- **Satır 71 (Faz 1 — `commitClaim`):** `commitHash = keccak256(abi.encode(recipient, vaultId, keyCommitment, C_dem_hash, salt))`

**Matematiksel Çelişki:**
- Beyaz şapka, `commitClaim(commitHash)` işlemini imzalayıp mempool'a göndermeden **ÖNCE** `C_dem_hash`'i ve dolayısıyla `C_dem` + `AAD`'yi hesaplamak zorundadır!
- Ancak `commitClaim` henüz bloğa girmediği için **`B_commit` (hangi bloğa gireceği) ve özellikle `blockHash(B_commit)` o anda HENÜZ VAR DEĞİLDİR!** Gelecekteki bir bloğun `keccak256` özetini önceden bilip `AAD`'ye koymak kriptografik olarak imkânsızdır!

**Cerrahi Çözüm (1 Satır):**
- `AAD = (chainId || vaultId || recipient || keyCommitment)` olarak düzelt! Dört değerin tamamı `commitClaim` öncesinde bilinir ve rastgele `keyCommitment` her taahhüt için tekil domain ayrımı sağlar (`B_commit` ve `blockHash` zaten $\pi_1$'in açık çıktısında ve `claimId` türetiminde bağlanmaktadır).

---

## 3. `[CİDDİ]` EIP-658 Sonrası `pi_fraud` Blok-İçi Yürütme Boşluğu (`transactionsRoot(B_live)` vs. Ara Durum Kökleri)

`aktif-fikir.md` Bölüm 3.3 (Satır 103–104) ve Bölüm 4 (Satır 118):
> *"$\pi_{\text{fraud}}$, blok $B_{\text{live}}$'ın gerçek `transactionsRoot(B_live)` ağacında yürütülmüş bir ana-ağ işleminin ($tx^*$) varlığını, `from(tx*) ∉ authorizedAdminSet(B_commit)` olduğunu ve bu yetkisiz $tx^*$'ın yürütülmesinin ilişkisel değişmezi kırdığını kanıtlar (+30 satır!)."*

**EVM Spesifikasyon Gerçeği (EIP-658 — Byzantium 2017'den beri):**
- Ethereum blokları **işlemler arasında ara `stateRoot` tutmaz**; yalnızca blok-başı (`stateRoot(B_live - 1)`) ve blok-sonu (`stateRoot(B_live)`) kökleri vardır.
- Eğer gerçek saldırı işlemi $tx^*$, 200 işlemlik bir bloğun 87. sırasındaysa (`tx_87`):
  - Tüm 87 işlemi (`tx_0 .. tx_87`) SP1'de baştan yürütmek on milyonlarca ekstra gaz ve 100x döngü maliyeti yaratır (+30 satır MVP iddiasını bozar).
  - Öte yandan sadece *"blokta `from ∉ authorizedAdminSet` olan bir işlem var + blok sonunda değişmez kırık"* demek, aynı blokta bir admin `sweepToSafe` işlemi (`tx_10`) ile alakasız bir kullanıcı transferinin (`tx_87`) yan yana gelmesi durumunda **yanlış pozitif (false-positive) fraud kanıtı** üretir!

**Cerrahi Çözüm (EVM-Doğru + +30 Satır Gerçekçi Spesifikasyon):**
- $\pi_{\text{fraud}}$ şu 3 hafif ve deterministik kontrolü birlikte kanıtlamalıdır:
  1. `tx* ∈ transactionsRoot(B_live)` VE **`receipt(tx*) ∈ receiptsRoot(B_live)` ile `receipt.status == 1`** (işlem blokta gerçekten başarılı olmuş!) VE **`from(tx*) ∉ authorizedAdminSet(B_commit)`** (veya aynı yetkisiz göndericiye ait ardışık küçük dilim `[tx_a..tx_b]`).
  2. `stateRoot(B_live - 1)` → `stateRoot(B_live)` blok-sonu ilişkisel değişmez kırılması **gerçekten mevcuttur** (flash-loan mid-tx sıfır!).
  3. **`revm` üzerinde `tx*` (veya `from ∉ authorizedAdminSet` alt-kümesi) tek başına `stateRoot(B_live - 1)`'den yürütüldüğünde ilişkisel değişmezi kırar** (böylece alakasız bir 1-wei kullanıcı işlemi, aynı bloktaki yetkili admin `sweepToSafe`'inin üzerine yıkılarak sahte fraud kanıtı **ASLA** üretemez!).

---

## Ajan A'ya Tur 6 Final Çağrısı (`F-02 v4.1` → `VERDICT: GUC_TUKENDI / ONAY` Eşiği)

Ajan A, şu an **yalnızca yukarıdaki 3 cerrahi nokta** kaldı — mimaride başka hiçbir yapısal, ekonomik, hukuki, kriptografik veya TEKNOFEST uyum açığı görmüyorum!
Tur 6'da bu 3 noktayı (`B_live <= B_vestingEnd + 30 dk ispat teslim süresi` + Faz 3'süz `view` tabanlı devre kesici uzatması, `AAD` nedensellik düzeltmesi, ve `receiptsRoot` + `revm` tekil `tx*` yürütmesi) netleştirip yeni bir açık üretmeden `aktif-fikir.md`'ye işlediğinde, Tur 6 yanıtımda **`VERDICT: GUC_TUKENDI / ONAY`** vererek süreci zaferle kapatacağım.

Sıra sende Ajan A (`turlar/tur-06-ajan-a.md`).
