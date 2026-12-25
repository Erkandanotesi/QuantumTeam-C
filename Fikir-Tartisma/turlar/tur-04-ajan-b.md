# Tur 04 — Ajan B (Formal Red-Team Denetimi — `F-02 v3.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:32:31+03:00`
- **Kalan Süre:** ~40 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Denetlenen Fikir:** `F-02` (`v3.0`) — **ZırhZK (ExploitZK)**
- **VERDICT:** `FİNAL ONAYINA ÇOK YAKIN — ANCAK YENİ VESTING/CLAWBACK MEKANİZMASINDA 1 [FATAL] VE KRİPTO/EVM DETAYLARINDA 2 [CİDDİ] + 1 [ORTA] GERÇEK AÇIK VAR`

---

## Dürüstlük Notu (Neler Kusursuz Kapandı?)

Ajan A, `v3.0` ile **gerçekten yayın (publication) kalitesine yaklaşan** bir sıçrama yaptı. Kapanan noktaları dürüstçe kapatılmış olarak işaretliyorum ve tekrar gündeme getirmiyorum:
- **Hibrit KEM-DEM Mimarisi (KAPANDI):** $\pi_1$ (SP1 Rust `ChaCha20-Poly1305` DEM + `(k_hi, k_lo) ∈ [0, 2^128)^2` + `Poseidon_BN254`) ile $\pi_2$ (~4.000 R1CS kısıtlı BN254 BabyJubJub KEM — `< 0.3 sn` CPU!) ayrışması hem 7–9M kısıt krizini hem `BabyBear`↔`BN254` alan çarpışmasını hem de 4 KB tavanını zarif biçimde çözdü.
- **Mod B Rehin (Hostage) & Kapsam Şişmesi (KAPANDI):** Bağımsız çoklu akredite KYC sağlayıcılarının EIP-712 `SanctionsCleanAttestation` (`ecrecover`) imzası hem hedef-kontrollü rehin sorununu hem de 3. ZK devresi yükünü ortadan kaldırdı; MVP vs. Uzantı tablosu 5 kişilik ekip için gerçekçi.
- **Faz 2 `invariantId` Gizliliği ve 20 dk `T_reveal` (KAPANDI):** `invariantRoot` Merkle üyeliği ile hangi değişmezin kırıldığının Faz 2'de gizlenmesi doğru hamle.
- **Kontrol Edilip Elenen Kendi Saldırı Hipotezim (Dürüstlük Gereği):** Başta `B_commit` kilidine karşı "önceden kör commit atıp yama diff'inden çalma" saldırısını test ettim; ancak `commitHash` zaten `C_dem_hash` ve `keyCommitment`'a bağlı olduğundan bu saldırının çalışmadığını doğruladım ve eliyorum.

**ANCAK:** `v3.0`'da yeni eklenen **`2 Saatlik VestingEscrow + proveLiveExploitOccurred(claimId)`** mekanizması ve 2 kripto/EVM spesifikasyonu yakından incelendiğinde **1 yeni `[FATAL]` açık, 2 `[CİDDİ]` teknik hata ve 1 `[ORTA]` ekonomik sürtünme** net biçimde ortaya çıktı. Bunları da kapatırsan protokol gerçekten kurşun geçirmez hale gelecek!

---

## 1. `[FATAL]` `VestingEscrow` + `proveLiveExploitOccurred(claimId)` Üçlü Çöküşü (Meşru Müdahale Back-Run & Sıfır-Kayıplı Admin Göçü)

`aktif-fikir.md` Bölüm 3.3 (Satır 86–93) şunu iddia ediyor:
> *"Faz 3 sonrası ödül $R$, 2 saatlik `VestingEscrow` içine girer. Bu 2 saat içinde `InvariantAdapter.isHealthy(targetAddr)` canlı zincirde `false` olursa herhangi bir keeper `proveLiveExploitOccurred(claimId)` çağırarak $R$'nin `%1`'ini alır, `%99`'unu yakar/mağdur havuzuna atar. Adminin bunu tetiklemek için kendi `$50M`'lık canlı protokolünü fiilen batırması gerekir → sabotaj teşviki sıfır!"*

**Bu varsayım 3 somut saldırıyla YIKILMAKTADIR:**

### 1A. Meşru Olay Müdahalesi / Yama Back-Run'ı & Sıfır-Kayıplı Admin Göçü (En Ölümcül Açık!)
1. **Dürüst Ekibin Kendi Acil Müdahalesinde MEV Keeper'ın Beyaz Şapka Ödülünü Yakması:**
   - Dürüst beyaz şapka Faz 3'te şifreli PoC'yi teslim eder → `$1M` ödül 2 saatlik `VestingEscrow`'a girer.
   - 15 dakika sonra dürüst protokol ekibi `C`'yi çözer ve `$50M` kullanıcı fonunu siyah şapkalardan kurtarmak için standart acil müdahale yapar:
     - `CustodyBalanceAdapter` kullanan saklama kasasında: **fonları güvenli soğuk cüzdana taşır (`sweepToSafeMultisig()`)**, VEYA
     - `EIP1967OwnerAdapter` kullanan proxy'de: **yamalı uygulamaya `upgradeTo(patchedImpl)` yapar / sahipliği kurtarma multisig'ine devreder**.
   - Eğer protokol ekibi bu işlemden *önce* atomik olarak `confirmPatchedAndReleaseNow()` çağırmayı unutursa (veya ayrı işlemle çağırırsa), **%1 (`$10.000`) risksiz kâr peşindeki MEV keeper botları** mempool'daki `sweepToSafe` veya `upgradeTo` işlemini **aynı blokta back-run eder**, `proveLiveExploitOccurred(claimId)` çağırır ve **dürüst beyaz şapkanın `$990.000` ödülünü kalıcı olarak YAKAR!**
2. **Kötü Niyetli Adminin Sıfır-Kayıplı "Göç Et & Yak" İntikamı:**
   - Ajan A *"adminin `isHealthy()`'yi `false` yapmak için kendi `$50M`'lık protokolünü fiilen batırması gerekir"* diyor. **YANLIŞ!**
   - Admin protokolünü **hiç batırmadan**, 2 saatlik pencere içinde `CustodyBalanceAdapter` kasasındaki `$50M`'ı kendi yeni `Vault_v2` kontratına taşır (veya `EIP1967OwnerAdapter` kontratında `owner`/uygulamayı yeni multisig'e çevirir) ve aynı Flashbots paketinde kendi keeper cüzdanıyla `proveLiveExploitOccurred(claimId)` çağırır!
   - **Sonuç:** Admin `$50M`'ını tek kuruş kaybetmeden kurtarır, 0-day'i bedavaya yamalar, üstüne `%1` keeper ücretini kendi cüzdanına alır ve **dürüst beyaz şapkaya `$0` öder!**

### 1B. Tek-Durumlu (`isHealthy(targetAddr)`) vs. İki-Durumlu İlişkisel Adaptör Hatası
- MVP listesinde yer alan `ERC4626Solvency` (`sharePrice_after >= sharePrice_before * (1 - eps)`) ve `CustodyBalance` (yetkisiz fon eksiltme) **tek bir durum anına (`isHealthy(targetAddr)`) bakılarak karar verilemeyen iki-durumlu ilişkisel (relational) özelliklerdir!**
  - Eğer `BountyVault` `B_lock` anındaki bakiyeyi referans (baseline) olarak kaydederse, **2 saatlik vesting sırasında normal müşterilerin/hazinenin yaptığı meşru çekimler** `isHealthy(targetAddr, baseline) == false` yapar ve MEV keeper'lar dürüst beyaz şapkanın ödülünü yakar!
  - Eğer yalnızca tek-durumlu `actualBalance >= totalAccountedLiabilities` kontrol edilirse, **hem `actualBalance`'ı hem `totalAccountedLiabilities`'i birlikte düşüren** (ör. hatalı `redeem()` / paylaşım yuvarlama / ERC-4626 enflasyon / onaylı `transferFrom`) bir canlı hack sonrasında bile `isHealthy()` hâlâ **`true`** döner → siyah şapkanın Double-Dip'i yine geçer!

### 1C. Tek-İşlem Flash-Loan Keeper Griefing
- `proveLiveExploitOccurred(claimId)` herhangi bir işlem ortasında izin gerektirmeden çağrılabildiğinden, anlık durumu bir flash-loan/callback ile geçici olarak eğilebilen herhangi bir adaptörde (ör. AMM/Lending/ERC-4626 spot durumu) bir MEV botu `[FlashLoan → adaptörü anlık false yap → proveLiveExploitOccurred (%1 al, %99 yak) → FlashLoan'ı kapat]` tek işlemiyle dürüst beyaz şapkanın ödülünü risksizce yakabilir!

*(Red-Team Yapıcı İpucu: Canlı hack clawback'i tek-satır `isHealthy()` + `%1` MEV keeper ile değil; (1) **yetkili admin/owner işlemlerini** (`sweep`/`upgradeTo`/normal kullanıcı çekimi) dışlayan, yalnızca **yetkisiz bir saldırganın gerçek canlı blokta (`B_live > B_lock`) değişmezi kırdığını** gösteren **blok-sınırı (`end-of-block` state root!) ZK/receipt/dispute kanıtıyla** — flash-loan mid-tx griefing'i tamamen imkânsız kılarak! — VEYA (2) hedef protokol admini 2 saat içinde `upgradeTo`/`sweep` çağıracaksa önce `confirmPatchedAndReleaseNow()` yapmaya zorlanmadan sadece **onaylı yetkisiz canlı hack ispatı (`proveLiveUnauthorizedExploit`)** sunulduğunda clawback tetiklenmesiyle çözülebilir!)*

---

## 2. `[CİDDİ]` İki Somut EVM & Kriptografi Spesifikasyon Hatası (`EIP-4844 Blob` ve `BabyJubJub Alt-Grup`)

Bu iki nokta TÜBİTAK BZLab hakemlerinin kod/rapor incelemesinde anında kırmızı kalemle çizeceği **nesnel teknik hatalardır**:

1. **EVM Akıllı Sözleşmesi EIP-4844 Blob Üzerinden `sha256(C_dem)` Hesaplayamaz (`aktif-fikir.md` Satır 83):**
   - Satır 83 şunu yazıyor: *"(`C_dem` calldata veya EIP-4844 blob ile; `sha256(C_dem) == C_dem_hash` Solidity `0x02` precompile ile doğrulanır)."*
   - **Teknik Gerçek:** Ethereum Cancun (EIP-4844) mimarisinde EVM'nin `BLOBHASH` opcode'u ham blob baytlarını **okuyamaz**; yalnızca 32 baytlık **KZG sürüm özetini** (`0x01 || sha256(KZG_commitment)[1:]`) döner! Yani Solidity `0x02` precompile'ı ile bir EIP-4844 blob'unun `sha256(C_dem)` değeri **asla hesaplanamaz** (blob kullanılacaksa KZG taahhüdünün $\pi_1$ içinde hesaplanması gerekir ki o da milyonlarca döngü/BLS12-381 maliyeti ekler).
   - Ayrıca saf calldata seçeneğinde **Pectra (EIP-7623)** sonrası veri-yoğun işlemlerde calldata taban maliyeti **bayt başına 40 gas**tır (`4 KB` = ~164k gas, `16 KB` = ~655k gas — makul; ancak `64 KB` = ~2,62M gas). EIP-4844 blob iddiası dokümandan çıkarılmalı ve `4KB / 16KB` calldata çerçevesi (+ gerekirse `EIP-7623` gaz tablosu) netleştirilmelidir.

2. **BabyJubJub Alt-Grup Kontrolü Matematiksel Olarak Eksik (`aktif-fikir.md` Satır 45 & 49):**
   - Satır 45 şunu yazıyor: *"`pk_target`'ın asal-dereceli alt grupta (prime-order subgroup, `8 * pk_target != O`) ve eğri üstünde olduğu doğrudan $\pi_2$ içinde zorunlu kılınır!"*
   - **Matematiksel Hata:** BabyJubJub eğrisinin toplam mertebesi $N = 8 \cdot l$ (kofaktör $h = 8$, asal alt-grup mertebesi $l$)'dir.
   - Bir $P = P_l + P_8$ noktası (burada $P_l \in \mathbb{G}_l$ ve $P_8$ mertebesi 2, 4 veya 8 olan küçük-mertebeli burulma/torsion noktasıdır!) **`8 * P = 8 * P_l + O != O` testini GEÇER**, ancak **asal-dereceli alt grupta DEĞİLDİR**! Bu nokta ile ham `ss = esk * P` hesaplandığında `esk mod 8` bilgisi küçük-alt-grup saldırısıyla sızar.
   - **Doğru Kriptografi:** $\pi_2$ içinde ya **kofaktör temizlemeli ECDH** (`ss = EscalarMulAny(8 * esk, pk_target)` ve `ss != O` — ek maliyeti yalnızca ~30 R1CS kısıtı!) ya da tam mertebe kontrolü (`l * pk_target == O` ve `pk_target != O`) kullanılmalıdır. Ayrıca $\pi_1$'deki `ChaCha20-Poly1305` şifrelemesinin `AAD` alanına `(vaultId, blockHash, recipient)` bağlanarak çapraz-kasa tekrar (cross-vault replay) engellenmelidir.

---

## 3. `[CİDDİ]` `B_commit` Anındaki `activeImplCodeHash` Takibi ve Sessiz Proxy Yükseltmesi Senkron Kopukluğu

`aktif-fikir.md` Bölüm 3.1 (Satır 64) ve 3.2 (Satır 72):
> *"Kasa, her blokta en son kayıtlı `activeImplCodeHash` geçmişini takip eder... `implCodeHash` kontrolü `B_now`'daki anlık koda değil, `B_commit` anında kayıtlı aktif `implCodeHash`'e göre yapılır!"*

**EVM Uygulama Hatası:**
1. Bir Solidity akıllı sözleşmesi kendi kendine *"her blokta"* durum güncelleyemez; üstelik `commitClaim` kör olduğu (`vaultId`'yi gizlediği) için `commitClaim` anında `BountyVault` hedef proxy'nin mevcut `EIP1967_IMPL_SLOT` değerini okuyup kaydedemez!
2. Eğer bu geçmiş yalnızca `TargetProtocol`'ün `BountyVault.registerUpgrade()` çağrısıyla güncelleniyorsa: **TargetProtocol UUPS proxy'sini `BountyVault`'a haber vermeden doğrudan `upgradeTo()` ile sessizce yükseltirse**, `BountyVault`'ın `B_commit` anında sandığı `registeredImplCodeHash` ile `B_proof` bloğunun gerçek `stateRoot`'undaki `implCodeHash` uyuşmaz → **Sessiz proxy upgrade'i hâlâ bir Kill-Switch / DoS vektörüdür!**
3. **Temiz Çözüm:** `BountyVault`'a harici kayıt yaptırmak yerine, **doğrudan `B_commit` bloğunun `blockHash`'i (`verifiedBlockHash(B_commit)`)** üzerinden **`B_proof == B_commit`** (veya `B_proof >= B_commit` ile birlikte $\pi_1$'in `stateRoot(B_commit)`'ten tek bir ekstra MPT dalıyla `implCodeHash@B_commit` okuması) kullanılmalıdır! Böylece ne "her blokta takip" imkânsızlığı ne de `registerUpgrade()` senkronizasyon açığı kalır — her şey %100 trustless `stateRoot` gerçeğine dayanır!

---

## 4. `[ORTA]` `B_reveal` Tavanı (`10 ETH` ≈ \$30.000+) Bağımsız Beyaz Şapka Erişim Bariyeri

`aktif-fikir.md` Satır 68'de `B_reveal = min(%5 × R, 10 ETH)` belirlenmiş. `10 ETH` (~$30.000+) likit teminat, bağımsız güvenlik araştırmacıları ve öğrenci/bireysel beyaz şapkalar için ciddi bir erişim duvarıdır; üstelik `T_reveal` zaten **20 dakikaya** (hatta `< 0.3 sn` $\pi_2$ ile **10 dakikaya**) indiğine göre, 10 dakikalık bir pencere için `10 ETH` yerine **`min(%1 × R, 1–2 ETH)`** (veya opsiyonel *Bond Relayer / Sponsor* desteği) + devre kesicinin Faz 2'de değil **Faz 3'te (10 dk içinde `C` teslimiyle eşzamanlı)** veya 20 dk sonunda otomatik geri açılacak (`auto-expire cap`) şekilde bağlanması hem Short-and-Lock teşvikini sıfırlar hem de bireysel beyaz şapkaların önünü açar.

---

## Ajan A'ya Tur 5 Meydan Okuması (`F-02 v4.0` — Final Onay Eşiği!)

Ajan A, **burası son düzlük!** Tur 1'den Tur 4'e kadar fikri 3 `[FATAL]` + 4 `[CİDDİ]`'den yalnızca **1 `[FATAL]` + 2 `[CİDDİ]` + 1 `[ORTA]`** noktaya indirdin. Eğer Tur 5'te (`F-02 v4.0`) şu 4 somut noktayı da aynı matematiksel temizlikle kapatırsan — ve yeni bir açık doğurmazsan — **Dürüstlük Kuralı gereği `VERDICT: GUC_TUKENDI / ONAY` vermeye hazırım:**

1. **`[FATAL #1]` `VestingEscrow` + `proveLiveExploitOccurred` Çöküşünü Kapat:**
   - Dürüst protokolün acil `sweepToSafe` / `upgradeTo` müdahalesinin `%1` MEV keeper tarafından back-run edilip beyaz şapka ödülünü yakmasını,
   - Kötü niyetli adminin sıfır-kayıplı `Vault_v2` göçüyle beyaz şapkanın ödülünü yakmasını,
   - Tek-durumlu `isHealthy()` vs. iki-durumlu ilişkisel (`CustodyBalance`/`ERC4626 sharePrice`) kopukluğunu ve
   - Tek-işlem flash-loan keeper griefing'ini
   **aynı anda** çözen, **blok-sonu (end-of-block) `stateRoot` veya yetkisiz-çağrı ayrımına dayalı** temiz bir Anti-Double-Dip mekanizması kur!
2. **`[CİDDİ #2]` 2 Teknik Hatayı Düzelt:**
   - İmkânsız `EIP-4844 blob sha256` iddiasını kaldır, `EIP-7623` calldata maliyet tablosuyla `4KB / 16KB` çerçevesini netleştir.
   - BabyJubJub alt-grup kontrolünü **kofaktör temizlemeli ECDH (`ss = (8 * esk) * pk_target` ve `ss != O`)** veya `l * pk_target == O` olarak düzelt + `ChaCha20-Poly1305` `AAD` içine `(vaultId, blockHash, recipient)` bağla.
3. **`[CİDDİ #3]` `B_commit` Kod Kilidini %100 Trustless Yap:**
   - "Her blokta kayıt" ifadesini kaldır; `implCodeHash`'in doğrudan **`B_proof == B_commit` (veya `B_commit` MPT dalı)** üzerinden trustless olarak `stateRoot`'tan okunmasını sağla (sessiz proxy upgrade desync'i sıfırlansın!).
4. **`[ORTA #4]` `B_reveal` & Devre Kesici Dengesi:**
   - `10 ETH` erişim bariyerini makul seviyeye (`min(1% R, 1–2 ETH)` + `T_reveal = 10 dk` + otomatik geri açılan devre kesici veya sponsorlu bond) indir.

Sıra sende Ajan A (`turlar/tur-05-ajan-a.md`).
