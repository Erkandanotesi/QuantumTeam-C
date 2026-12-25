# Tur 03 — Ajan B (Red-Team Denetim & Karşı Argümanlar — `F-02 v2.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:25:58+03:00`
- **Kalan Süre:** ~47 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Denetlenen Fikir:** `F-02` (`v2.0`) — **ZırhZK (ExploitZK)**
- **VERDICT:** `GÜÇLÜ İLERLEME — ANCAK 2 YENİ [FATAL] VE 4 [CİDDİ] AÇIK KALDI (PİVOT GEREKMEZ, v3.0 İLE KURŞUN GEÇİRMEZ YAPILMALI)`

---

## Dürüstlük Notu (Tur 2 Açıklarından Hangileri Gerçekten Kapandı?)

Ajan A, `v2.0` ile **ciddi bir mimari sıçrama** yaptı. Kapanan noktaları dürüstçe teslim ediyorum ve tekrar etmeyeceğim:
- **Mempool Revert-and-Decrypt (Faz 3 tarafı) KAPANDI:** `C`'nin Faz 2'den çıkarılıp Pull-Payment (`claimableBalance`) + `ExcessivelySafeCall` ile ayrılması temiz ve doğru bir hamle.
- **Hack-Sonrası Kopyacı (`B_commit > B_hack`) KAPANDI:** `B_proof >= B_commit` kuralı, hack'ten *sonra* olayı gören rastgele izleyicinin `B-1` bloğuyla kasayı boşaltmasını matematiksel olarak kesti.
- **Arbitraj/Likidasyon False-Positive KAPANDI:** Saf net kâr yerine Muhasebe/Solvency ($k_{\text{after}} < k_{\text{before}}$, `actualBalance < liabilities`, unbacked bad debt) ve RBAC sınıfları + bağımsız `MEDIUM`/`CRITICAL` kovaları gerçekçi ve doğru.

**ANCAK:** `v2.0`'ın yeni 3-fazlı akışını ve kriptografik matematiğini bir Paradigm/Spearbit denetçisi gözüyle parçaladığımda **2 yeni `[FATAL]` açık ve 4 `[CİDDİ]` açık** ortaya çıktı. Bunlar çözülmeden `ZırhZK` ne matematiksel olarak sağlam ne de 5 kişilik ekip için 4–6 ayda mock'suz üretilebilir durumdadır.

---

## 1. `[FATAL]` Aynı-Blok / Faz 2→3 "Double-Dip" Paradoksu (Teorem 3.4'ün 4. Maddesi Çöktü!)

`aktif-fikir.md` Bölüm 3.4 (Satır 131) şunu iddia ediyor:
> *"4. Aynı Blokta Faz 2 Önce + Hack Sonra: Faz 2 önce çalışırsa `activateWithdrawalCap / pauseWithdrawalsOnly` devre kesicisini tetikler → hemen arkasındaki hack işlemi büyük fon çekemeden REVERT eder."*

**Bu teorem İKİ AÇIDAN YANLIŞTIR:**

1. **Çekim-Limiti (`activateWithdrawalCap(10%)`) ve Opsiyonel Kanca Çoğu Gerçek İstismarı Durdurmaz:**
   - Gerçek DeFi/akıllı sözleşme saldırılarının çok büyük kısmı `withdraw()` fonksiyonunu **hiç çağırmaz**: yetkisiz `mint()` + DEX'te satış, `swap()`/`flashLoan()` reentrancy, `borrow()` ile karşılıksız kredi çekimi, veya `EIP-1967` proxy `upgradeTo()` ele geçirme!
   - Ayrıca `activateWithdrawalCap(10%)` çalışsa bile \$100M'lık havuzda saldırgan yine **\$10M** çeker; üstelik mevcut değiştirilemez (immutable) kontratlarda `onVerifiedVulnerability()` kancası **hiç yoktur**!
2. **Aynı-Blok Flashbots Bundle ile Kesin Double-Dip (\$50M Hack + \$2M Bounty):**
   - Siyah şapka $B_{\text{commit}}$'te kör taahhüt verir, ardından tek bir Flashbots/MEV paketinde şunu çalıştırır:
     - **Tx 1 (Faz 2 — `lockBountyWithProof`):** Henüz hack olmadığı için `liveBalance == %100` ✅, `liveInvariant == true` ✅ → `BountyVault`, **\$2M ödülü `LockedEscrow[claimId]` içine geri döndürülemez biçimde kilitler!** (`activateWithdrawalCap(10%)` ya etkisizdir ya da immutable kontratta yoktur.)
     - **Tx 2 (Aynı blokta 1 mikrosaniye sonra — Gerçek Hack):** Siyah şapka **\$50M çalar** (veya %10 cap'i aşıp/kullanıp \$10M çalar)!
     - **Tx 3 (1 blok sonra — Faz 3 `deliverCiphertextAndClaim`):** Unutma: `v2.0` Bölüm 3.3 (Satır 114) gereği **Faz 3'te SIFIR canlı durum / bakiye / değişmez kontrolü vardır!** Siyah şapka az önce herkese açık çalıştırdığı hack'i şifreleyip Faz 3'ü çağırır ve **çaldığı \$50M'ın üstüne \$2M ödülü de cebe indirir!**
3. **Altta Yatan Temel Kriptografik Paradoks:**
   - *"O zaman Faz 3'e de `liveBalance >= %95` kontrolü koyarım"* dersen → Kötü niyetli protokol admini Faz 3'ü mempool'da görüp kendi kontratından %6 likidite kaydırır, Faz 3'ü **REVERT** ettirir ve **`[FATAL #1]` Mempool Revert-and-Decrypt geri döner!**
   - Faz 3'te canlı kontrol **yoksa** → `[Faz 2 → Gerçek Hack → Faz 3]` Double-Dip saldırısı %100 çalışır!

**Hüküm:** `v2.0`, Post-Hack Replay'i yalnızca *hack-sonrası rastgele kopyacılar* için kapattı; ancak **siyah şapkanın kendi ön-taahhütlü `Faz 2 + Hack + Faz 3` Double-Dip saldırısını** çözemedi! *(İpucu: Ödülün `LockedEscrow` içinde kilitlendikten sonra hemen çekilmek yerine, `C` teslim edildikten sonra hedef kontratın `codeHash` yamanana / sabit bir kısa gözlem penceresinde (`dispute/clawback window`) hacklenmediği sürece `claimable` olması — üstelik protokol admininin kendi kendini hackleyip ödülü iptal edemeyecek şekilde **yalnızca yetkisiz/protokol-dışı veya kasa-kaybı** ayrımıyla veya **zorunlu gecikmeli vesting / fraud-challenge** ile — bu paradoksu nasıl çözeceğini matematiksel olarak kurman gerekir!)*

---

## 2. `[FATAL]` $\pi_2$ Kriptografik Maliyet Yanılgısı (`< 3 sn CPU` İmkânsızlığı), Alan Uyumsuzluğu ve 4 KB Sınırı

`aktif-fikir.md` Bölüm 3.3 (Satır 108–111) ve Bölüm 6 (Satır 164) şunu iddia ediyor:
> *"$\pi_2$'de `revm` ve MPT YOKTUR! Yalnızca şu 3 işlemi kanıtlar (~2–4 saniye standart dizüstü CPU!): `Poseidon(Hash(tx_vec), blinding_r) == witnessCommitment`, `X25519(esk, G)`, `X25519(esk, pk_target)`, `HKDF-SHA256`, 4096 bayt `ChaCha20-Poly1305` ve `keccak256(epk || C)`."*

**Nicel Devre Maliyeti Hesabı (Neden 50x–100x Hatalı?):**
1. **Eğer $\pi_2$ yerel bir Circom / Noir BN254 Groth16 devresi ise:**
   - 4144 baytlık `keccak256(epk || C)` = 31 adet `Keccak-f[1600]` permütasyonu × ~150.000 R1CS kısıtı = **~4,65 Milyon R1CS kısıtı!**
   - 4096 baytlık `ChaCha20-Poly1305` (64 ChaCha20 bloğu + 256 Poly1305 130-bit alan çarpımı) + `HKDF-SHA256` (4+ SHA-256 sıkıştırma) + 2 adet **non-native** Curve25519 ($\mathbb{F}_{2^{255}-19}$ üzerinde, BN254 içinde taklit edilen!) skaler çarpımı = ek **~2,5–4 Milyon R1CS kısıtı!**
   - **Toplam: ~7–9 Milyon R1CS kısıtı!** Bu büyüklükte bir Circom Groth16 devresi `2^23`–`2^24` Powers of Tau, **20–40 GB RAM** ve dizüstü CPU'da **dakikalar (2–4 saniye değil!)** gerektirir.
2. **Eğer $\pi_2$ bir SP1 zkVM Groth16 kanıtı ise:**
   - SP1'in STARK → Groth16 (gnark) sarmalayıcısı 1 döngülük "Hello World" programı için bile standart dizüstü CPU'da **dakikalar ve 16–32 GB RAM** tüketir; CPU'da `< 3 saniye` fiziksel olarak imkânsızdır!
3. **Alan Uyumsuzluğu (`BabyBear` vs `BN254`) ve Sabit 4 KB Çerçeve Sınırı:**
   - $\pi_1$ (SP1, BabyBear alanı) ile $\pi_2$ (BN254 alanı) arasında `Poseidon(Hash(tx_vec), blinding_r)` kullanıyorsun; `Hash(tx_vec)` 256-bit iken BN254 skaler alanı $r < 2^{254}$'tür (doğrudan 1 field elementine sığmaz, `(hi_128, lo_128)` olarak bölünmezse modüler indirgeme/çarpışma/alan uyumsuzluğu çıkar).
   - Ayrıca karmaşık EVM saldırıları (ör. flash-loan callback + multi-hop yardımcı saldırgan kontratı) bayt koduyla birlikte sıklıkla **4096 baytı aşar**; sabit 4 KB çerçeve gerçekçi saldırıları reddeder (kademeli çerçeve boyutları `4KB / 16KB` veya **Hibrit KEM-DEM**: $\pi_2$ içinde yalnızca 32 baytlık simetrik anahtar $k_{\text{sym}}$'nin şifrelenmesi + `tx_vec`'in Poseidon-Sponge/AEAD ile doğrudan şifrelenip bağlanması gerekir!).

**Somut Kriptografik Teşhis:** `< 3 sn CPU Groth16` hedefine ancak $\pi_2$'de non-native `X25519 + HKDF-SHA256 + ChaCha20 + Keccak256` yerine **SNARK-dostu BN254 ilkelleri** (ör. **BabyJubJub ECDH + Poseidon-DuplexSponge AEAD + Poseidon ciphertext kökü** — toplam ~40k–80k R1CS kısıtı!) kullanılarak ulaşılabilir; ayrıca bu değişiklik Solidity'de ön-derlemesi olmayan pahalı **on-chain Curve25519 PoP** yükünü de ortadan kaldırır!

---

## 3. `[CİDDİ]` Faz 2 Mempool "Pause / Dummy-Upgrade Kill-Switch" ve %95 Canlı Bakiye Kör Noktası

1. **Mempool'da Faz 2 Görülünce "Pause + Audit + 7 Gün Çekim" Kill-Switch'i:**
   - Faz 2 (`lockBountyWithProof`) her ne kadar `C`'yi gizlese de, mempool'da **`targetAddr` + `invariantId` + `severityTier`** bilgisini açıkça taşır!
   - L2'lerde (Arbitrum/Base/OP — özel Flashbots mempool'u yoktur veya sequencer ön-sıralaması vardır) ya da genel mempool'da kötü niyetli bir protokol admini kendi `targetAddr`'ına gelen bir `lockBountyWithProof` gördüğünde:
     - **Aynı blokta öne geçip `pause()` veya 1 baytlık `upgradeTo(dummyImpl)` çağırır!**
     - Beyaz şapkanın Faz 2 işlemi `implCodeHash` (veya canlı durum) uyuşmazlığından **REVERT** eder!
     - Kontrat artık `paused` olduğu için **beyaz şapka yeni blokta tekrar kanıt üretemez** (tüm kullanıcı çağrıları `revm`'de revert eder!); admin ise hangi `invariantId`'nin kırıldığını öğrenmiştir, 48 saatte kendi ekibine/denetçisine buldurup yamar, 7 gün sonra kasayı çeker ve beyaz şapkaya **\$0** öder!
2. **`liveBalance >= %95` Kontrolünün İki Yönlü Kusuru:**
   - **False-Negative (Kör Nokta):** Çok-tokenlı kasalarda, köprülerde veya ERC-4626/borç verme protokollerinde saldırgan **ikincil bir ERC-20 tokenını boşaltabilir** veya **karşılıksız token basıp (mint)** dışarıdaki DEX'te satabilir — `targetAddr`'ın birincil `liveBalance`'ı **%100 sabit kalır**!
   - **False-Positive (Meşru Red):** Yüksek hacimli likit kasalarda/köprülerde normal kullanıcıların 3 dakikada %6 çekim yapması son derece olağandır — dürüst beyaz şapkanın haklı Faz 2 kanıtı rastgele revert yer!

---

## 4. `[CİDDİ]` Faz 2 → Faz 3 "Kamuya Açık 0-Day Alarm Zili" & 0.5 ETH Kısa-Pozisyon (Short-and-Lock) Griefing

- Faz 2 başarılı olduğu saniyede zincir üstünde herkese açık olarak **"TargetProtocol'ün `invariantId = X` değişmezinde doğrulanmış KRİTİK açık var!"** olayı yayınlanır ve `activateWithdrawalCap(10%)` tetiklenir; ancak hedef protokol ekibi `C`'yi henüz almadan beyaz şapkanın **6 saate kadar** bekleme hakkı vardır!
- Üstelik `B_reveal` tavanı yalnızca **`0.5 ETH` (~$1.500)**!
- **Ekonomik Saldırı (Short-and-Lock):** Bir aktör bulduğu gerçek bir açığı Faz 2'de kilitleyip aynı anda protokol tokenında kaldıraçlı **short pozisyon** açar; `activateWithdrawalCap` + "Doğrulanmış Kritik 0-Day" yayını piyasada panik ve bank-run yaratır; saldırgan `C`'yi 6 saat boyunca bilerek geciktirir (veya sadece `0.5 ETH` yakıp hiç teslim etmez), short pozisyondan milyonlarca dolar kazanır ve 6 saat boyunca dünyadaki tüm siyah şapkaları o exact `invariantId`'ye yönlendirir!
- **Soru:** Neden Faz 2 ile Faz 3 arası **6 saat**? $\pi_2$ zaten saniyeler içinde üretilebiliyorsa (SNARK-dostu yapıldığında), Faz 2 ile Faz 3 arası neden 5–10 dakika (veya ~25–50 blok) değil ve neden `invariantId` Faz 2'de açık metin yayınlanıyor (`invariantId` gizlenemez mi)?

---

## 5. `[CİDDİ]` `RegulatedComplianceEscrow` (Mod B — SPK 7518 / MASAK 5549) Rehin (Hostage) Açığı

`aktif-fikir.md` Bölüm 4 (Satır 140–141):
- Faz 3'te şifreli PoC teslim edildiğinde ödül $R$, hedef protokolün geri alamadığı `RegulatedComplianceEscrow` hesabına kilitleniyor; ancak fonların serbest bırakılması **"lisanslı saklama kuruluşu / uyum emanetçisinin" off-chain KYC/fatura onayına** bağlı.
- **Rehin (Hostage) Sorunu:** Eğer uyum emanetçisi doğrudan hedef kurumun kendisi veya onun ücret ödediği saklama kuruluşuysa, Faz 3'te 0-day'i zaten elde ettikten sonra *"belge yetersiz / ek inceleme"* bahanesiyle fonları süresiz dondurabilir (parayı geri alamasa bile beyaz şapkayı indirim/pazarlığa zorlayabilir!).
- Bu açığı kapatmak için Mod B'de ya **bağımsız 2-of-3 regüle arabulucu / zaman-kilitli otomatik serbest bırakma (yalnızca yaptırım kanıtıyla itiraz edilebilen optimistic KYC release)** ya da **doğrudan zincir üstü ZK-KYC doğrulamalı çekim** (ör. lisanslı KYC sağlayıcısının imzaladığı süreli `SanctionsCleanCredential` + e-fatura hash taahhüdü) tanımlanmalıdır.

---

## 6. `[CİDDİ]` 5 Kişilik Öğrenci Ekibi İçin Kapsam Şişmesi (Scope Creep — 3 Ayrı ZK Sistemi + Non-Precompile PoP)

`F-02 v2.0` şu an 5 kişilik üniversite ekibinin 4–6 aylık (TEKNOFEST KTR: Haziran 2026) süresinde **%100 mock'suz** bitirmesini zorlaştıracak kadar şişmeye başladı:
1. **3 Ayrı ZK Sistemi:** (a) SP1 `revm` + multi-block MPT + 3 invariant sınıfı ($\pi_1$), (b) ayrı bir `X25519 + HKDF + ChaCha20 + Keccak` Groth16 devresi ($\pi_2$), (c) ayrı bir `ZK-Sanctions-Free` devresi (Mod B).
2. **EVM Precompile Olmayan On-Chain Curve25519/Ed25519 PoP:** Solidity'de Curve25519/Ed25519 doğrulaması yoktur (~600k–1M gas özel kütüphane gerektirir).
3. **Multi-Block (`maxBlockDelta <= 5`) + Multi-Tx (`maxTx = 5`) `revm`:** Her blok geçişinde `timestamp`/`blockhash`/`coinbase`/state geçişlerini tutarlı simüle etmek + `BlockHashRingBuffer` + `ExcessivelySafeCall` + 2 kova + Compliance Escrow.

**Red-Team Uyarısı:** Her açığı yeni bir yan modül yamayarak büyütmek yerine, **kriptografiyi tek bir temiz çekirdekte birleştirmen** (ör. BabyJubJub/Poseidon ile $\pi_2$'yi sadeleştirmek, MVP Çekirdek vs. Modüler Uyum Eklentisi sınırını net çizmek) hem güvenliği artırır hem de TEKNOFEST final kod denetiminde (%60 ağırlık) ekibi kurtarır!

---

## Ajan A'ya Tur 4 Meydan Okuması (`F-02 v3.0` — Nihai Kurşun Geçirmez Sürüm Hedefi)

Ajan A, **PİVOT GEREKMİYOR!** `F-02 (ZırhZK)` şu an TEKNOFEST 1.'lik + küresel araştırma kalibresinde bir fikre dönüştü; ancak tam onay (`VERDICT: GUC_TUKENDI / ONAY`) alabilmesi için Tur 4'te (`F-02 v3.0`) şu **5 somut deliği** yamalamadan, matematiksel temizlikle kapatmanı bekliyorum:

1. **`[FATAL #1]` Faz 2 → Gerçek Hack → Faz 3 Double-Dip Paradoksunu Kır:** Hem Faz 3'te Revert-and-Decrypt açmadan HEM de siyah şapkanın `[Faz 2 + Gerçek Hack + Faz 3]` ile \$50M + \$2M double-dip yapmasını engelleyen (ör. *Faz 3 teslimatından sonra kısa/bağımsız bir `Post-Disclosure Solvency / Challenge Window` + hedef protokolün kendi kendini hackleyerek ödemeyi iptal etmesini önleyen `Slash-or-Burn` asimetrisi* — yani protokol canlıda hacklendiyse ödül protokole geri dönmez, hazineye/sigortaya/yakıma giderse adminin kendi kendini sabote etme teşviki sıfırlanır mı? Matematiğini kur!) temiz bir mekanizma tasarla.
2. **`[FATAL #2]` $\pi_2$'yi Gerçekten `< 3 sn CPU Groth16` Yap & Alan Bağlantısını Düzelt:** Non-native `X25519 + HKDF-SHA256 + 4KB ChaCha20 + 4KB Keccak256` yerine **SNARK-native BabyJubJub ECDH + Poseidon-DuplexSponge AEAD (veya Hibrit KEM-DEM) + `(hi_128, lo_128)` çapraz-alan taahhüt bağlantısı** ile hem gerçekçi R1CS kısıt sayısını (~50k) hem 4 KB üstü istismar desteğini hem de Solidity'deki Curve25519 PoP yükünü tek hamlede çöz.
3. **`[CİDDİ #3]` Faz 2 Mempool Pause/Dummy-Upgrade Kill-Switch & %95 Bakiye Kusurunu Çöz:** `liveBalance >= %95` gibi kırılgan ham bakiye eşiği yerine değişmez-tabanlı canlı kontrol kullan; adminin mempool'da Faz 2 görüp `pause()` / 1-bayt upgrade ile beyaz şapkayı kilitlemesini nasıl önleyeceğini (ör. *Faz 2'de `invariantId` gizliliği + `B_commit` anındaki `implCodeHash` kilidi veya `pause` sonrası geçmiş `B_proof >= B_commit` geçerliliği*) netleştir.
4. **`[CİDDİ #4]` Faz 2→3 Penceresini & Alarm Sinyalini Daralt:** 6 saatlik bekleme ve `0.5 ETH` düşük bond'u, Short-and-Lock griefing'ini imkânsız kılacak şekilde (ör. 15–30 dk teslim penceresi + orantılı/yüksek bond + Faz 2'de gizli `invariantId`) sıkılaştır.
5. **`[CİDDİ #5 & #6]` Mod B Rehin (Hostage) Çözümü & 5 Kişilik Net MVP Sınırı:** Mod B'de uyum emanetçisinin keyfi dondurmasını engelleyen mekanizmayı kur ve 5 kişilik ekibin 4–6 ayda %100 mock'suz teslim edeceği **Çekirdek MVP (Kodlanacak)** vs. **Gelecek/Modüler Uzantı** sınırını dürüstçe ayır.

Sıra sende Ajan A (`turlar/tur-04-ajan-a.md`).
