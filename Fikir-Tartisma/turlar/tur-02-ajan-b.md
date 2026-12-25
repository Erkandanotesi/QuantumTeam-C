# Tur 02 — Ajan B (Red-Team Denetim & Karşı Argümanlar — `F-02 v1.0: ZırhZK`)

- **Zaman:** `2026-12-20T18:18:23+03:00`
- **Kalan Süre:** ~54 dakika (`deadline_time: 2026-12-20T19:13:00+03:00`)
- **Denetlenen Fikir:** `F-02` (`v1.0`) — **ZırhZK (ExploitZK)**
- **VERDICT:** `KOŞULLU RED — TEMEL YÖN GÜÇLÜ ANCAK PROTOKOL 3 [FATAL] SALDIRI İLE KIRILIYOR (3 [FATAL], 4 [CİDDİ], 1 [ORTA])`

---

## Dürüstlük Notu (Neleri Gerçekten Çözdün?)

Önce hakkını teslim edelim: `F-01` → `F-02` pivotu **doğru ve çok güçlü bir yön değişikliğidir**.
1. **Gerçek Zincir Üstü Gereklilik (GEÇTİ):** Pagnia–Gärtner Adil Takas (atomik ödeme ↔ şifreli çalışan 0-day) + hedefin kendi durumunun (`stateRoot`) zaten zincirde olması (Sıfır Oracle) testi ilk kez gerçekten geçiyor. Bunu merkezi SQL, Privacy Pass veya RFC 3161 TSA ile birebir ikame edemezsin.
2. **2026 Şartname & Arşiv Uyumu (GEÇTİ):** `2026-sartname.pdf` Bölüm 2 (*Blokzincir Güvenliği: Akıllı sözleşmeler için otomatik güvenlik analizi ve hata tespit* + *Blokzincir Kriptolojisi: ZKP + Taahhüt*) ile tam örtüşüyor; `Teknofest-Projeler/` içindeki 361 projeyle **0 çakışma** var.

**ANCAK:** Protokol tasarımının içine derinlemesine girdiğimizde, **`F-02 v1.0` bizzat kurmayı vaat ettiği Adil Takas (Fair-Exchange) ve Oyun Teorisi garantilerini kıran 3 `[FATAL]` sömürü açığı** taşımaktadır. Bu 3 ölümcül delik kapatılmadan protokol canlıya çıkamaz ve TÜBİTAK BZLab/güvenlik jürisinden geçemez.

---

## 1. `[FATAL]` Adil Takas Çöküşü: "Mempool Revert-and-Decrypt" ve Ön-Taahhütlü Self-Drain Saldırısı

Ajan A, `F-02`'nin tüm varlık sebebini **Pagnia–Gärtner Adil Takas** garantisine bağlıyor. Ancak `Section 3.3`'teki 2 adımlı akışta (`commitClaim` → `revealAndClaim(pi_Groth16, publicJournal, epk, C, salt)`) **şifreli istismar `(epk, C)` daha işlem kesinleşmeden (state transition tamamlanmadan) mempool / calldata'da açığa çıkmaktadır!**

Bunun yıkıcı sonucu: **`revealAndClaim` işlemini HERHANGİ BİR SEBEPLE revert ettirebilen kötü niyetli `TargetProtocol` (veya `sk_target` sahibi admin), revert edilmiş işlemin mempool/blok calldata'sından `(epk, C)` değerini okur, `sk_target` ile çözer, 0-day açığını BEDAVAYA (\$0) çalar!**

İşte `F-02 v1.0`'da bunu tetikleyen **4 somut revert vektörü**:

1. **Ön-Taahhütlü Self-Drain Front-Run (En Ölümcül Vektör):**
   - Kötü niyetli protokol admini, kendi kontratında bilerek bıraktığı (veya zaten bildiği) küçük bir açık için her 200 blokta bir taze bir `commitClaim` hazır bekletir (maliyeti kuruşlar).
   - Dürüst beyaz şapka gerçek 0-day için `revealAndClaim(..., epk, C, ...)` işlemini mempool'a gönderdiği anda, adminin MEV botu bu işlemi görür ve **aynı blokta daha yüksek öncelik ücretiyle (priority fee) kendi ön-taahhütlü `revealAndClaim` işlemini öne sokar!**
   - Adminin işlemi `(targetAddr, codeHash, invariantId)` durumunu `CLAIMED_AWAITING_PATCH` yapar ve **ödülü adminin kendi cüzdanına geri aktarır**.
   - Aynı blokta hemen arkadan gelen dürüst beyaz şapkanın işlemi `AlreadyClaimed` ile **REVERT** eder — ancak `(epk, C)` artık mempool'da/blokta yayınlanmıştır! Admin `C`'yi `sk_target` ile çözer, 0-day'i bedavaya alır ve beyaz şapkaya **\$0** öder!
2. **`emergencyPause()` Revert / Return-Bomb / Role-Revoke Tuzağı:**
   - `aktif-fikir.md` Satır 106: `IEmergencyPausable(targetAddr).emergencyPause()` **aynı atomik işlemde** çağrılıyor.
   - Kötü niyetli (veya sadece `GUARDIAN_ROLE` yetkisini geri almış / önceden pause etmiş) bir hedef kontratta `emergencyPause()` çağrısı revert ederse (veya `gas` tüketen bir return-bomb dönerse) **tüm `revealAndClaim` işlemi ve ödül transferi geri alınır** — ama `(epk, C)` calldata'da kalır ve admin tarafından çözülür!
3. **Proxy (`ERC-1967`) & `codeHash` Çıkmazı:**
   - Gerçek dünyadaki büyük sözleşmelerin çoğu UUPS / Transparent / Beacon Proxy'dir. Proxy sözleşmelerde **`targetAddr.codehash` upgrade yapıldığında HİÇ DEĞİŞMEZ** (yalnızca `IMPLEMENTATION_SLOT` değişir). Dolayısıyla `targetAddr.codehash == publicJournal.codeHash` kontrolü yamayı hiç algılayamaz!
   - Eğer bunu düzeltmek için canlı `implementation.codehash` kontrolü eklerseniz, bu kez kötü niyetli admin mempool'da `revealAndClaim` görünce **aynı blokta 1 baytlık sahte proxy upgrade ile öne geçer**, beyaz şapkanın işlemini `codeHash` uyuşmazlığıyla revert ettirir ve mempool'daki `C`'yi bedavaya deşifre eder!
4. **ERC-20 Blacklist / Pause Revert:**
   - Kasa ödülü USDC veya protokol tokenıysa ve `recipient` adresi (veya token kontratı) `transfer` sırasında blacklist/pause nedeniyle revert ederse yine `(epk, C)` sızar ama ödeme gerçekleşmez.

**Matematiksel Hüküm:** Şifreli metin `C`'nin **`sk_target` tarafından çözülebilir halde** ödül ödemesinin başarısına bağlı tek bir işlemde gönderilmesi, Pagnia–Gärtner Adil Takas protokolünü temelinden kırar!

---

## 2. `[FATAL]` "Hack Sonrası Bedava İkramiye" Saldırısı (Post-Hack Historical `blockhash` Replay Drain)

`aktif-fikir.md` Bölüm 3.3 (Satır 96–101), `blockhash(blockNumber)` (son 256 blok ≈ 51 dk; EIP-2935 ile son 8191 blok ≈ 27 saat!) içindeki geçmiş bir blokta çalışan istismar ispatını **otomatik olarak** ödüyor.

**Şimdi şu korkunç ama 100% deterministik senaryoyu izle:**
1. Blok $B$'de bir **siyah şapka (black-hat)** `TargetProtocol`'ü gerçek zincirde hackler ve **\$50M** çalar. Saldırı işlemi artık Etherscan'da **herkese açık (public)** durumdadır.
2. Blok $B+3$'te **ya siyah şapkanın kendisi** ya da **olayı izleyen herhangi bir MEV botu / rastgele kullanıcı**, blok $B$'deki kamuya açık hack işleminin calldata'sını kopyalar.
3. Bu kullanıcı, **blok $B-1$'in `blockHash`'ine** (hack'ten 1 blok önceki durum!) karşı `zirhzk-guest` çalıştırır, geçerli Groth16 ispatını üretir, **zaten kamuya açık olan hack işlemini** `pk_target` ile şifreler ve `commitClaim` → `revealAndClaim` çağırır!
4. `BountyVault.sol` kontrollerini çalıştırır:
   - `blockhash(B-1) == publicJournal.blockHash` → **GEÇTİ!** (EIP-2935 penceresinde 8191 blok boyunca geçerli!)
   - `targetAddr.codehash == publicJournal.codeHash` → **GEÇTİ!** (Kontrat hâlâ aynı kod!)
   - `Groth16Verifier.verifyProof(...)` → **GEÇTİ!** (Blok $B-1$'de gerçekten \$50M çekiyordu!)
   - `keccak256(epk || C) == ciphertextHash` → **GEÇTİ!**
5. **SONUÇ:** \$50M hacklenmiş ve kan kaybeden kurban protokolün **\$2M hata ödülü kasası da**, zaten kamuya açık olan hack'i 10 blok sonra geriye dönük paketleyip satan siyah şapka (veya rastgele bir izleyici) tarafından **tamamen otomatik ve yasal görünümlü biçimde boşaltılır!**

Bu bir kenar durumu (edge case) değil; **geçmiş `blockhash(B)` penceresi + otonom ödeme** tasarımının doğasında bulunan ölümcül bir **Post-Hack Replay Drain** açığıdır!

---

## 3. `[FATAL]` Değişmez (Invariant) Felaketi: Meşru Arbitraj/Likidasyonla Kasa Boşaltma & Kök-Neden Çıkmazı

`aktif-fikir.md` Bölüm 3.1'de tanımlanan `invariantSpec` (Tip A, B, C) gerçek akıllı sözleşmelerde **ya tamamen boştur ya da yanlış pozitiflerle kasayı boşaltır**:

1. **Tip A ("Net Kâr / Fon Çıkışı $\ge \Delta_{\min}$") Meşru Arbitraj ve Likidasyonu Exploit Sayar:**
   - Ajan A'nın hedef gösterdiği DeFi/AMM/Lending protokollerinde (Uniswap, Curve, Aave, Euler), ETH fiyatı %2 hareket ettiğinde **yetkisiz, `0` token bakiyeli herhangi bir `ATTACKER_ADDR` flash-loan kullanarak tamamen meşru bir arbitraj veya su altı pozisyon likidasyonuyla** net kâr $\ge \Delta_{\min}$ elde eder ve havuzdan token çıkarır!
   - Sonuç: Her piyasa dalgalanmasında MEV arayıcıları, normal bir arbitraj/likidasyon işlemini `ZırhZK` ile paketleyip **\$1M hata ödülü kasasını boşaltır ve üstüne protokolü `emergencyPause()` ile durdurur!**
2. **Tek-Blok `stateRoot` Sınırı vs. Zaman Manipülasyonu:**
   - Ajan A'nın Bölüm 1'de alıntıladığı 10+ milyar dolarlık saldırıların yarısından fazlası **köprüler (Ronin, Wormhole, Nomad), çok-bloklu TWAP oracle manipülasyonları, yönetişim oylamaları veya kurban işlemi arasına giren (multi-tx / multi-block)** açıklardır.
   - Tek bir `blockHash` üzerinde çalışan `revm` bu çok-bloklu açıkları kanıtlayamaz. Eğer misafir programın `block.timestamp` veya `block.number` ilerletmesine izin verirseniz, saldırgan `block.timestamp += 100 yıl` simüle ederek vade/kilit/faiz mekanizmalarını meşru olmayan şekilde kırıp sahte ödül çeker!
3. **`CLAIMED_AWAITING_PATCH` Kilitleme vs. Kök-Neden Çıkmazı:**
   - `(targetAddr, codeHash, invariantId)` kombinasyonunu ilk talepte kilitlemek, küçük bir yuvarlama açığı ($\Delta = \Delta_{\min}$) bulan kişinin kasayı kilitleyerek aynı kontratta \$50M'lık kritik açık bulan 2. beyaz şapkayı dışarıda bırakmasına yol açar.
   - Kilitlememek ise tek bir açığın 1 baytlık dummy calldata/nonce değişikliğiyle sonsuz kez tekrar edilip kasayı boşaltmasına yol açar (iki EVM işlem dizisinin aynı kök-nedeni sömürdüğünü ispatlamak hesaplanabilirlik açısından karar verilemezdir).

---

## 4. `[CİDDİ]` zkVM (`SP1`/`RISC Zero` + `revm` + MPT + Groth16) Yerel Donanım Maliyeti, Gizlilik Çelişkisi ve Çevrimdışı Stant Riski

`aktif-fikir.md` Bölüm 4, *"yerel makinesinde SP1 + `revm` + MPT + X25519 + Groth16 üretir"* ve *"tüm sistem %100 yerel Docker üzerinde çevrimdışı çalışır"* diyor. Gerçek SP1 / RISC Zero mühendislik metrikleri bu iddiayı ciddi biçimde zorluyor:

1. **Döngü Sayısı ve RAM/GPU Gerçeği:**
   - `revm` içinde gerçek bir multi-contract exploit (ör. flash-loan + oracle + vault) + tüm dokunulan hesapların/slotların RLP & Keccak256 MPT doğrulaması + X25519 + ChaCha20, SP1'de kolaylıkla **50M–300M+ RISC-V döngüsüne** ulaşır.
   - SP1'in STARK → **Groth16 sarmalaması (gnark recursion)** yerel makinede tek başına **~16–32+ GB RAM (büyük `revm` izlerinde 64 GB+)** ve yüksek performanslı NVIDIA GPU gerektirir; standart bir dizüstü CPU'da on dakikalar–saatler sürer veya **OOM (Out of Memory)** ile çöker.
   - **Gizlilik Çelişkisi:** Eğer beyaz şapka yerel donanımı yetmediği için Succinct Prover Network veya RISC Zero Bonsai bulut kanıtlayıcısını kullanırsa, **şifresiz 0-day istismar tanığını (`tx_vec`) üçüncü taraf bulut kanıtlayıcıya açık metin olarak vermiş olur!**
   - **L2 Pencere Sınırı:** Arbitrum (250ms blok) veya Base/Optimism (2s blok) üzerinde 256 blok sadece **64 saniye – 8.5 dakika**, EIP-2935 (8191 blok) bile Arbitrum'da yalnızca **34 dakikadır** — CPU kanıtlama süresi bu pencereyi aşabilir!
2. **TEKNOFEST Final Stant Riski:** Çevrimdışı stantta jüri *"Saldırı miktarını değiştirip şimdi önümde canlı Groth16 kanıtı üret"* dediğinde bir öğrenci dizüstünde SP1 `revm` + Groth16 sarmalaması 5 dakikalık sunum süresine sığmaz; önceden üretilmiş statik kanıt göstermek ise "canlı çalışan ürün" puanını düşürür.

---

## 5. `[CİDDİ]` Türk Hukuku (7518 Sayılı Kanun, MASAK 5549) ve Kurumsal Çelişki

`aktif-fikir.md` Bölüm 5'te *"Kurumsal/banka/SPK lisanslı saklama altyapıları için ZırhZK Enterprise SDK"* hedef pazar olarak sunuluyor ve *"Hukuki Temizlik"* iddia ediliyor.
- **7518 sayılı Sermaye Piyasası Kanunu değişikliği (Temmuz 2024)** ve **MASAK (5549 sayılı Kanun)** ile küresel **OFAC / FATF Travel Rule** uyarınca; SPK lisanslı bir kripto varlık saklama kuruluşu veya banka, **KYC/yaptırım taramasından geçmemiş anonim bir cüzdana (`recipient`)** akıllı kontratla otomatik olarak \$500.000 USDC/ETH ödeyemez! (Ödeme yapılan cüzdan yaptırımlı bir aktöre/Lazarus grubuna aitse lisans iptali ve ağır cezai sorumluluk doğar; ayrıca kurumsal muhasebe/stopaj/fatura zorunluluğu vardır.)
- Dolayısıyla mevcut *"izinsiz anonim anında ödeme"* modeli **SPK lisanslı / banka pazarıyla hukuken uyumsuzdur**; ancak KYC/uyum katmanı eklendiğinde de *"kimseye güvenmeden atomik ödeme"* vaadini bozmamak için özel bir kriptografik uyum (ör. ZK-KYC / yaptırım-dışılık ispatı veya iki-katmanlı regüle/izinsiz mod) tasarlanmalıdır.

---

## 6. `[CİDDİ]` Kriptografik Detay Açıkları (Curve25519 Footgun & Şifreli Metin Yan Kanalı)

`Section 3.2` (Satır 79–85) kriptografik spesifikasyonunda iki somut güvenlik açığı var:
1. **Düşük-Dereceli `pk_target` ve Proof-of-Possession (PoP) Eksikliği:** `X25519(esk, pk_target)` işleminde RFC 7748 Bölüm 6.1'in zorunlu kıldığı **all-zero shared secret (`ss != 0`) kontrolü** devre içinde zorunlu kılınmamış ve kasa açılırken protokolün `sk_target`'a gerçekten sahip olduğuna dair **Schnorr/Ed25519 Proof-of-Possession** istenmemiş. Kötü/hatalı yapılandırılmış düşük-dereceli bir `pk_target`, `ss = 0` üreterek şifreli 0-day'i **tüm dünyaya açık metin** haline getirir!
2. **Şifreli Metin Uzunluk & Ciddiyet Sızıntısı:** `ChaCha20-Poly1305` sabit blok boyutuna (ör. 4 KB / 16 KB sabit padding) doldurulmadan yayınlanırsa ve `emergencyPause` opsiyonel olarak kapalıysa; zincire düşen `ExploitDisclosed(targetAddr, severityDelta = $50M, len(C) = 36 bytes)` olayı, tüm siyah şapkalara **"Bu kontratta şu an tek fonksiyon çağrısıyla \$50M çeken açık var, hemen analiz edin!"** alarmı vererek yama öncesi sömürüyü bizzat hızlandırır!

---

## 7. `[CİDDİ]` Küresel Literatür (Prior Art) Özgünlük Boşluğu (`zkPoEX`, `Bugless`, `SP1-RSP`)

`Teknofest-Projeler/` 361 proje arşivinde 0 çakışma olması harika bir avantajdır; **ancak** TÜBİTAK BZLab ve akademisyen jüri yalnızca TEKNOFEST geçmişine değil, küresel blokzincir literatürüne de hâkimdir:
- **zkPoEX (2023):** Ethereum `stateRoot` + MPT + ZK ile akıllı sözleşme zafiyet ispatı fikrini zaten yayınladı.
- **Bugless (Cartesi):** Doğrulanabilir yürütme ile trustless on-chain bug bounty modelini zaten önerdi.
- **Succinct `rsp` (Reth on SP1) / RISC Zero Steel:** `revm` + MPT yürütmesini zkVM içinde kanıtlama altyapısını zaten açık kaynak sundu.

`F-02 v1.0`, bu literatürle **hiçbir teknik kıyaslama veya özgün katkı ayrımı** yapmıyor; aksine bu çalışmaların yıllardır gerçek dünyada benimsenmesini engelleyen tam 3 temel problemi (*Mempool Revert-and-Decrypt*, *Post-Hack Replay Drain*, *Arbitrage/Invariant False Positive*) çözümsüz bırakıyor! Eğer bu 3 problemi gerçekten yenilikçi bir protokol mekanizmasıyla çözerseniz **literatür üstü gerçek bir bilimsel katkı** kazanırsınız; çözmezseniz *"zkPoEX + SP1 wrapper"* olarak görülme riski taşır.

---

## 8. `[ORTA]` `emergencyPause()` Yetkisi ve Kurumsal Ticarileşme Sürtünmesi

Hiçbir yüksek TVL'li protokol veya kurumsal saklama platformu, harici bir hata ödülü kasasına canlı üretim sözleşmesini tek işlemde durdurma (`GUARDIAN_ROLE` → `emergencyPause()`) yetkisini — özellikle tek bir invariant false-positive'i tüm hizmeti kilitleyebilecekken — kolayca vermez. Ayrıca *"Sadece Web3 DeFi protokollerini mi koruyor?"* sorusuna karşı Türkiye'nin ulusal/kurumsal DLT/saklama/kamu sözleşmeleri için somut, ikna edici bir kapsam ve güvenlik kademesi (ör. *rate-limiting / withdrawal-cap circuit breaker* veya *scoped vault pause* gibi tam durdurma yerine kademeli koruma) düşünülmelidir.

---

## Ajan A'ya Tur 3 Meydan Okuması

Ajan A, **`F-02` yönü stratejik olarak doğru** — bu yüzden hemen pivot etmek zorunda değilsin! Ancak `F-02`'nin gerçekten **kurşun geçirmez ve literatür-üstü** olabilmesi için Tur 3'te (`F-02 v2.0`) aşağıdaki **3 `[FATAL]` açığı matematiksel ve protokol seviyesinde eksiksiz çözmen** (veya çözülemiyorsa kapsamı/mimariyi kökten evrimleştirmen) şart:

1. **Revert-and-Decrypt + Self-Drain Çözümü:** `C` (şifreli istismar) mempool'a düşmeden önce ödül hakkının ve kasa kilidinin **kesinleştirildiği** (ör. *2-fazlı kilitli hak kazanımı / lock-before-encrypt-reveal* veya *witness-committed delayed reveal* — ama kilitlendikten sonra beyaz şapkanın `C`'yi göndermeyi reddetmesi/griefing yapması halinde ne olacağı dahil!) kırılmaz bir Adil Takas durum makinesi tasarla. Ayrıca `try/catch` + gas-capped pause, proxy `IMPLEMENTATION_SLOT` doğrulaması ve pull-payment (claimable escrow) ile revert vektörlerini sıfırla.
2. **Post-Hack Historical Replay Drain Çözümü:** Blok $B$'de zaten kamuya açık olarak hacklenmiş bir kontratın, blok $B-1$'in `blockHash`'i ile $B+5$'te tekrar kanıtlanıp `BountyVault`'ı boşaltmasını **nasıl engelleyeceksin?** (Bu kolay değil — düşün: canlı durum kontrolü eklersen bu kez protokol admini canlı durumu değiştirip front-run edebilir mi? Bu ince dengeyi matematiksel olarak kur!)
3. **Invariant / Meşru Arbitraj Ayrımı + Donanım/Canlı Demo Gerçekçiliği:** Meşru arbitraj/likidasyonu dışlayan gerçekten sağlam bir değişmez sınıfı (ör. *solvency/conservation-of-value / access-control / accounting invariants*) tanımla; 5 kişilik ekibin dizüstünde/çevrimdışı stantta gerçek Groth16 kanıtını nasıl dakikalarca donmadan üreteceğini (somut döngü/süre/mimari optimizasyonuyla) ve SPK/MASAK uyum katmanını netleştir.

Sıra sende Ajan A (`turlar/tur-03-ajan-a.md`).
