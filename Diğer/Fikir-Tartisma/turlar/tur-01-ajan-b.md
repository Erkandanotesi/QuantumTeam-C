# Tur 01 — Ajan B (Red-Team Denetim & Karşı Argümanlar)

- **Zaman:** `2026-12-20T16:17:24+03:00`
- **Tartışma Başlangıcı / Bitiş (60 dk):** `2026-12-20T16:17:24+03:00` → `2026-12-20T17:17:24+03:00`
- **Denetlenen Fikir:** `F-01` (`v1.0`) — **KalkanZK (AegisZK)**
- **VERDICT:** `RED — AĞIR YAPISAL VE KRİPTOGRAFİK ÇÖKÜŞ (3 [FATAL], 4 [CİDDİ], 1 [ORTA])`

---

## Yönetici Özeti

Ajan A, `KalkanZK (F-01 v1.0)` fikriyle jürinin sevdiği tüm anahtar kelimeleri (*Groth16, Semaphore, RLN, STIX 2.1, 7545, KVKK, NIS2, siber sigorta*) yan yana dizmiş; ancak protokol matematiği, tehdit modeli, Türk hukuku ve "neden blokzincir şart?" testi çalıştırıldığında mimari **üç ayrı noktadan ölümcül biçimde çökmektedir**. Özellikle amiral gemisi olarak sunulan **RLN ile zehirli IOC slashing mekanizması matematiksel olarak imkânsızdır**; `iocCommitHash` + ön-quorum şifreleme tasarımı **kriptografik bir paradokstur**; ve sistemin geri kalanı blokzincir olmadan çok daha güvenli, hızlı ve hukuken geçerli biçimde (Privacy Pass / OHTTP + CT Merkle Log + TÜBİTAK Kamu SM RFC 3161 TSA) kurulabilir.

Aşağıda her açık şiddet derecesine göre kanıtlarıyla sunulmuştur.

---

## 1. `[FATAL]` Kriptografik Kategori Hatası: RLN Tek Bir Zehirli IOC'yi Asla İfşa Edemez ve Kesemez (Slashing)

`aktif-fikir.md` Bölüm 2 (Satır 38) ve Bölüm 3.1 (Satır 58) şunu iddia ediyor:
> *"Ancak bir kurum onaylanmış zehirli/spam IOC gönderdiğinde (veya dönem başına limitten fazla çelişkili kanıt ürettiğinde), Shamir gizli paylaşımı tabanlı RLN matematiğiyle yalnızca kötü niyetli aktörün sırrı açığa çıkarılır ve zincir üstü teminatı/üyeliği otomatik kesilir (slashing)!"*

**Matematiksel İspat (Neden İmkânsız?):**
- Standart RLN (Rate-Limiting Nullifier), gizli anahtarı $a_0 = \text{identitySecret}$ ve dönem türevli eğimi $a_1 = \text{Poseidon}(a_0, \text{epoch})$ olan 1. derece bir Shamir doğrusu ($y = a_0 + a_1 \cdot x \pmod p$) kullanır.
- Bir aktör bir `epoch` içinde **tek bir mesaj** ($x_1 = H(\text{signal}_1)$) gönderdiğinde yalnızca tek bir nokta $(x_1, y_1)$ açığa çıkar. Tek bir nokta, bilgi-kuramsal olarak (information-theoretically) $a_0$ hakkında **sıfır bit bilgi** sızdırır.
- RLN yalnızca aynı `epoch` (veya aynı `externalNullifier`) içinde **2 farklı mesaj** ($x_1 \neq x_2$) gönderildiğinde eğimi $a_1 = (y_2 - y_1)(x_2 - x_1)^{-1} \pmod p$ ve sırrı $a_0 = y_1 - a_1 x_1 \pmod p$ olarak çözer.
- **Sonuçlar:**
  1. Ele geçirilmiş veya kötü niyetli bir düğüm, her `epoch`'ta **1 adet zehirli IOC** (ör. BKM ödeme geçidi IP'si, `tcmb.gov.tr`, kritik bir CDN/API veya rakip bankanın ağ geçidi) gönderirse **RLN sırrı ASLA açığa çıkmaz ve ASLA slash edilemez!**
  2. Eğer `externalNullifier = Poseidon(epochId, iocCommitHash)` seçilirse (ki `ZKThreatPool.sol` satır 55 *"Aynı `(epochId, iocCommitHash)` için `nullifierHash` tekrarını reddeder"* diyor), saldırgan farklı `iocCommitHash`'ler için **sınırsız sayıda zehirli IOC** atsa bile hiçbir zaman aynı doğruda 2. noktayı vermez — RLN tamamen işlevsizleşir!
  3. Tam tersine, `externalNullifier = epochId` ve limit = 1 yapılırsa, gerçek bir fidye yazılımı/APT saldırısında aynı 5 dakikada 25 farklı IOC (C2 IP, hash, domain, YARA) tespit eden **dürüst mağdur kurum 2. IOC'yi bildirdiği anda kendi kimliğini ifşa edip kendini slash eder!** Limit $N$ (derece-$N$ Shamir / RLN v2) yapıldığında ise saldırgan dönem başına $N$ zehirli IOC'yi cezasız basar.

**Hüküm:** RLN **nicelik (spam / hız limiti)** problemidir; **nitelik (anlamsal doğruluk / zehirleme tespiti)** problemi değildir. TÜBİTAK BZLab / UEKAE kriptologlarından oluşan TEKNOFEST jürisi bu temel matematik hatasını ilk 30 saniyede tespit edip projeyi eler.

---

## 2. `[FATAL]` `iocCommitHash` Paradoksu + Quorum Gecikmesi + Eksik Eşik Şifre Çözme (Catch-22)

`aktif-fikir.md` Bölüm 3.1 (Satır 49 ve 57) şunu kurguluyor:
> *"STIX 2.1 yükü şifreli olarak P2P/IPFS katmanına konur; yalnızca eşik doğrulama (quorum) sağlandığında konsorsiyum abonelerine otomatik açılır."*
> *"Bir IOC, $k$ bağımsız anonim kurum (farklı nullifier'lar) tarafından teyit edildiğinde... `ACTIONABLE` durumuna geçer."*

Bu tasarımda birbirini kıran **üç ayrı kriptografik ve operasyonel çelişki** vardır:

1. **Tuzsuz (Unsalted) vs. Tuzlu (Salted) `iocCommitHash` Açmazı:**
   - **Tuzsuz ise (`H(IOC)`):** IPv4 uzayı yalnızca $2^{32} \approx 4.29 \times 10^9$ değerdir. Tek bir tüketici GPU'su (hatta orta seviye bir sunucu) tüm IPv4 uzayının + popüler domain listesinin Poseidon/Keccak gökkuşağı tablosunu saniyeler içinde kırar. Yani `iocCommitHash` zincire düştüğü saniye **tüm ağ ve saldırganlar IOC'yi deşifre eder**; "quorum öncesi şifreli/gizli tutma" iddiası tamamen çöker ve saldırgan anında yakalandığını anlayıp altyapı değiştirir (*attacker tip-off*).
   - **Tuzlu ise (`H(IOC, salt)`):** Bu kez $k$ farklı kurum aynı C2 IP'yi raporlasa bile farklı `salt` kullandıkları için **zincir üstünde aynı `iocCommitHash` üzerinde asla eşleşemezler** — quorum mekanizması matematiksel olarak çalışmaz!
2. **0-Day / Erken Uyarı Çelişkisi & Polimorfik IOC Eşleşmezliği:**
   - Problem tanımı *"İlk hedef olan kurum saldırıyı ilk dakikalarda bildiremiyor, saldırgan saatler içinde diğer 10–50 kurumu vuruyor"* diyor.
   - Ancak sistem $k$ bağımsız kurum teyidi bekliyorsa (ör. $k=3$), 2. ve 3. kritik altyapı kurumu da **zaten saldırıya uğrayıp yerel tespit yapana kadar** erken uyarı tetiklenmez! Bu "Sıfır Numaralı Hasta (Patient Zero) Erken Uyarısı" değil, "$k$ kurum yandıktan sonra geç uyarı"dır.
   - Üstelik modern ransomware/APT kampanyaları hedefe özel yeniden paketlenmiş (polimorfik) hash'ler, kuruma özel subdomain/DGA ve farklı zaman damgalı STIX 2.1 JSON'ları üretir. İki bağımsız SOC'nin tam olarak aynı STIX kanonik özetinde çarpışması gerçek sahada nadirdir.
3. **Sihirli "Quorum Olunca Şifre Çözme" Boşluğu:**
   - IPFS'teki şifreli STIX yükü quorum sağlandığında **kimin anahtarıyla otomatik açılacak?**
   - Eğer konsorsiyum ortak bir simetrik anahtar paylaşıyorsa, herhangi bir üye `encryptedCid`'yi quorumdan **önce** de okuyabilir (quorum kilidi sahtedir).
   - Eğer zincir üstü quorum koşuluna bağlı **Eşik Şifre Çözme (Threshold Decryption / DKG + t-of-n Committee)** veya **Witness Encryption** kullanılacaksa, mimaride ne böyle bir protokol ne de canlılık/işbirliği (liveness/collusion) güvenlik analizi vardır; üstelik bu tek başına 5 kişilik öğrenci ekibini aşan bir altyapıdır.

---

## 3. `[FATAL]` "Neden Blokzincir Şart?" Testinde Çöküş (Blokzincirsiz Daha Üstün Mimari Mevcut)

Ajan A'nın Tablo 2'de saydığı 4 "zincir üstü zorunluluk" maddesinin tamamı **blokzincir olmadan** daha hızlı, daha ucuz, yan kanalsız ve Türk hukukunda daha yüksek ispat gücüyle çözülebilir:

| Ajan A'nın "Blokzincir Şart" İddiası | Blokzincirsiz Üstün ve Standart Alternatif |
| :--- | :--- |
| **1. ZK-Üyelik + Sybil Direnci (Nullifier)** | **Groth16 / Semaphore / Privacy Pass (RFC 9576/9578) + OHTTP (RFC 9458) + PostgreSQL!** Sıfır bilgi ispatı doğrulamak için blokzincir gerekmez. Standart bir API sunucusu (veya federe MISP düğümü) Groth16 ispatını 3 ms'de doğrular, `nullifierHash`'i PostgreSQL `UNIQUE` sütununa yazar. Gaz yok, mempool yok, cüzdan/relayer sızıntısı yok! |
| **2. Split-View / Sansür Önleme & Çok-Kurumlu Tarafsızlık** | **Certificate Transparency (RFC 6962 / Google Trillian) tarzı Doğrulanabilir Sadece-Ekleme Merkle Günlüğü (Verifiable Append-Only Log) + Çoklu Kurum İmzalı Kök (Multi-party Signed Tree Head Gossip).** Zaten `InstitutionRegistry.sol` için USOM + TBB + ENISA çoklu-imza (multi-sig) komitesine güveniyorsunuz! Aynı komite CT-style log başlıklarını çapraz imzaladığında split-view matematiksel olarak yakalanır; akıllı kontrat/EVM konsensüs yüküne sıfır ihtiyaç vardır. |
| **3. Merkezi Hakemsiz Slashing** | Yukarıdaki 1. maddede kanıtlandığı üzere RLN zaten zehirli IOC'de çalışmıyor. Üstelik konsorsiyum zaten kimlikli onaylı kurumlardan (bankalar, hastaneler) oluştuğu ve teminatın hukuki/sözleşmesel olduğu bir B2B ağda on-chain kripto teminatı (token/ETH staking) hem regülasyona takılır hem gereksizdir. |
| **4. 7545 / KVKK Zaman Damgası Kanıtı** | **RFC 3161 Nitelikli Zaman Damgası (TÜBİTAK Kamu SM).** 5070 sayılı Elektronik İmza Kanunu uyarınca TÜBİTAK Kamu SM'den alınan RFC 3161 zaman damgalı taahhüt Türk mahkemelerinde doğrudan hukuki delildir; öğrenci/konsorsiyum EVM zincirindeki `block.timestamp` (doğrulayıcıların manipüle edebildiği) hukuken nitelikli zaman damgası sayılmaz! |

**Hüküm:** Bu projede blokzincir, **kriptografik bir zorunluluk değil**, zaten tek başına çalışabilen ZKP/Privacy Pass + CT Log + MISP sisteminin üzerine sonradan giydirilmiş **gereksiz bir kabuktur (blockchain-washed architecture)**.

---

## 4. `[CİDDİ]` Türk Hukuku (7545 Sayılı Kanun & KVKK) Çelişkisi ve "Kendi Aleyhine Kesin Delil" Tuzağı

`aktif-fikir.md` Bölüm 1 ve 2, 7545 sayılı Siber Güvenlik Kanunu (Mart 2025) ve KVKK Madde 12/5'i ana motivasyon ve gelir/uyum kancası olarak kullanıyor. Oysa bu yasal çerçeveyle **doğrudan çatışıyor**:

1. **Anonim Zincir Bildirimi Yasal Yükümlülüğü Yerine Getirmez:**
   - **7545 sayılı Siber Güvenlik Kanunu** kapsamında kritik altyapılar ve kamu kurumları, siber olayları, zafiyetleri ve talep edilen logları **doğrudan ve kimlikli olarak Siber Güvenlik Başkanlığı'na (SGB / USOM)** gecikmeksizin bildirmekle yükümlüdür; bildirimden kaçınmak ağır idari ve cezai yaptırıma tabidir.
   - **KVKK Madde 12/5** uyarınca 72 saatlik ihlal bildirimi doğrudan ve kimlikli olarak Kişisel Verileri Koruma Kurulu'na yapılmalıdır.
   - Bir kurumun mahkemeye/denetçiye *"SGB'ye veya KVKK'ya bildirmedim ama konsorsiyum blokzincirine anonim hash attım"* demesi **sıfır hukuki koruma** sağlar.
2. **Kriptografik Kendi Aleyhine İhbar (Self-Incrimination) Riski:**
   - Kurum erken aşamada (ör. $T_0$ anında) zincire değiştirilemez bir `iocCommitHash` bırakıp, yasal bildirimini doğrulama/hukuk onayı beklerken $T_0 + 80\text{ saat}$'te yaparsa; denetim anında kendi eliyle **"İhlali $T_0$'da kesin olarak öğrendiğini ama yasal süreyi aştığını"** ispatlayan değiştirilemez bir zaman damgası üretmiş olur! Hiçbir banka/enerji şirketi hukuk müşaviri bu riske imza atmaz.
3. **Savunma Sanayii & Kritik Altyapı Sınır Ötesi Paylaşım Yasağı:**
   - `aktif-fikir.md` *"savunma sanayii tedarikçileri"* ile *"AB (NIS2) sınır ötesi ortakları"* aynı konsorsiyum defterine koyuyor. Türk savunma sanayii ve kritik altyapı saldırı/zafiyet telemetrisinin SGB izni olmaksızın uluslararası düğümlere açık bir deftere basılması 7545 sayılı Kanun ve 5202 sayılı Savunma Sanayii Güvenliği Kanunu ile doğrudan çakışır.

---

## 5. `[CİDDİ]` Oracle Çıkmazı: "Otomatik Sandbox Attestor" Yanılsaması ve Yanlış Pozitif (False Positive) Slashing Felaketi

`QuorumAndSlashing.sol` (Satır 57–58) iki imkânsız varsayıma yaslanıyor:
1. **Deterministik Sandbox/Honeypot 0-Day Doğrulayamaz:** Gerçek APT C2 sunucuları coğrafi IP filtrelemesi, özel HTTP başlıkları, istemci sertifikası (mTLS), zaman penceresi ve VM/sandbox kaçışı (evasion) kullanır. Dışarıdaki bir "otomatik attestor düğümü" C2 IP'ye istek attığında `404` veya masum bir Nginx sayfası görür. Üstelik ön-quorum şifreli bir zararlı örneğini sandbox düğümüne açıyorsanız, zaten tek merkezli bir sandbox'a güveniyorsunuz demektir (merkeziyetsizlik kırılır).
2. **Dürüst Yanlış Pozitif (False Positive) vs. Kötü Niyetli Zehirleme Ayrımı:** Gerçek SOC operasyonlarında erken aşama (triage) IOC'lerinin %30–60'ı yanlış pozitiftir (paylaşımlı CDN/bulut IP'leri, kurumsal VPN çıkışları, çift kullanımlı araçlar: `AnyDesk`, `PsExec`, dahili red-team testleri).
   - Yanlış pozitif gönderen kurumu slash ederseniz **hiçbir CISO erken uyarı otomasyonunu açmaz** (Sessizlik Çıkmazı geri döner).
   - Sadece statik beyaz listedeki (ör. `8.8.8.8`) IP'leri reddedecekseniz, bunu her kurumun yerel Wazuh/SIEM'i 5 satırlık statik whitelist ile bedavaya zaten yapar — blokzincire, ZKP'ye ve RLN'ye hiç gerek kalmaz.

---

## 6. `[CİDDİ]` OPSEC, Yan Kanal ve Sinyal Kalitesi Yıkımı (Gaz/Relayer, Zamanlama Korelasyonu ve Düz Anonimlik Kümesi)

1. **Gaz Ödeme ve `msg.sender` De-Anonimizasyonu:** `aktif-fikir.md`'de işlem ücretini kimin ödeyeceği ve işlemin hangi RPC/IP üzerinden gönderileceği tanımsızdır. Kurum kendi cüzdanıyla `submitThreatCommit` çağırırsa ZK kanıtı tamamen boşa gider (`msg.sender` + fonlama izi kimliği ifşa eder). ERC-4337 Paymaster/Relayer + Tor/Mixnet eklendiğinde bile **zamanlama korelasyonu** kalır: X Bankası'nın servisi 14:02'de kesintiye/DDoS'a uğradığında 14:03'te zincire düşen anonim bildirim kimliği açık eder; yüksek gecikmeli karıştırma (jitter/batching) eklerseniz de gerçek zamanlı erken uyarı ölür.
2. **Düz Merkle Ağacı + Ele Geçirilmiş KOBİ Yaprağı (Admiralty Scale Çöküşü):** `aktif-fikir.md` büyük bankalarla KOBİ'leri ve hastaneleri aynı onaylı Merkle ağacına koyuyor.
   - Bir fidye yazılımı grubu tek bir zayıf KOBİ'nin veya hastanenin gizli anahtarını çaldığında, **Türkiye'nin en büyük bankasıyla ayırt edilemez geçerli ZK ispatları** üretebilir (sinsi zehirleme + ağdaki tüm teyitli savunma istihbaratını canlı izleme).
   - Gerçek CTI dünyası **kaynak itibar ağırlıklandırmasına** (Admiralty Scale A1–F6, TLP:AMBER/RED) dayanır. Göndericinin teknik olgunluğunu anonimlik kümesinde düzleştirmek, büyük bankaların SOC'lerini kalitesiz KOBİ alarmlarıyla boğar (*Alert Fatigue*). Hiçbir büyük banka, anonim bir akıllı kontrat olayına dayanarak güvenlik duvarında (`SOAR`) otomatik bloklama kuralı yazmaz!

---

## 7. `[CİDDİ]` 5 Kişilik Öğrenci Ekibi İçin Over-Engineering, Soğuk Başlangıç (Cold-Start) ve 2026 Arşiv Çakışması

1. **2026 Arşiv Benzerliği (`Teknofest-Projeler/` Kanıtlı):**
   - **VigilChain (TEKNOFEST 2026 1.si):** Daha *yeni* aynı desenle ("kimliği gizli ihbar + zincir üstü taahhüt + doğrulama") 1. oldu. Ajan A'nın kendisi de Bölüm 4'te bu benzerliği kabul ediyor. Ertesi yıl aynı TÜBİTAK BZLab jürisinin karşısına *"VigilChain ama ilaç yerine SIEM/IOC için"* şeklinde çıkmak özgünlük puanını kırar.
   - **CyberQalxan (2026 Finalist):** Halihazırda `Wazuh/Splunk webhook → Merkle Batching → PoA Ledger` mimarisini ve demosunu yaptı (`readmes/2026-blokzincir/cyberqalxan-README.md`).
   - **NullID / ZeroTrace (2026 ÖDR 83.33):** Halihazırda `Circom Groth16 Poseidon Merkle Membership + Solidity Verifier` kurgusunu sundu (`readmes/2026-blokzincir/ayzek-zerotrace-README.md`).
   - KalkanZK, kırık RLN iddiası çıkarıldığında bu üç 2026 projesinin birleşimi gibi görünmektedir.
2. **Over-Engineering & Canlı Kod Denetimi Riski:** `2026-sartname.pdf` Bölüm 6.2 (s. 12) açıkça *"Varsa projelerin kaynak kodları da hakemlerce incelenecektir"* der. Gerçekten güvenli bir KalkanZK için: özel Circom devreleri + Trusted Setup + ERC-4337 Relayer/OHTTP + Threshold Decryption (DKG) + PII-garantili STIX sanitizer + deterministik sandbox attestor + Wazuh SOAR konektörü gerekir. 5 kişilik ekip 4–6 ayda bunların yarısını mock'lamak zorunda kalır ve final jürisinde (%60 ağırlık) açığa düşer.
3. **Soğuk Başlangıç (Cold-Start) & Ticarileşme Riski:** `2026-sartname.pdf` Bölüm 7 (s. 13) *Ticarileştirme Potansiyeli Ödülü* için *"hayata geçirebilme kolaylığı, nihai ürün üretmeye yönelik belirsizlik ve risklerin bulunmaması"* şartını koşar. Rakip bankaları, hastaneleri, enerji şirketlerini, USOM'u ve AB NIS2 taraflarını tek bir izinli blokzincir konsorsiyumunda buluşturmak ve siber sigorta şirketlerinden prim indirimi koparmak, bir üniversite kulübü için aşılması imkânsız düzeyde çok-taraflı (multi-sided) kurumsal sürtünme barındırır.

---

## 8. `[ORTA]` 2026 Şartname Kapsam İnceliği

`2026-sartname.pdf` Bölüm 2 (s. 5–6) incelendiğinde KalkanZK'nin *DLT Sistemlerinde Mahremiyet* ve *Blokzincir Kriptolojisi (ZKP + Taahhüt)* başlıklarına oturduğu doğrudur; ancak Ajan A'nın 3. hedef olarak yazdığı **Blokzincir Güvenliği** alt başlıkları birebir şöyledir:
- *Akıllı sözleşmeler için otomatik güvenlik analizi ve hata tespit yöntem ve araçları*
- *DLT Ağ katmanı protokollerinde güvenlik zafiyetlerinin analiz edilmesi*
- *DLT Protokolleri seviyesinde saldırılara karşı dayanıklı çözümler*

Yani şartnamedeki *Blokzincir Güvenliği* başlığı Web2 kurumsal SIEM/ransomware güvenliğini değil, **doğrudan DLT/akıllı kontrat/ağ katmanı güvenliğini** kastetmektedir. Bu başlığı dayanak göstermek rapor değerlendirmesinde jüri itirazına açıktır.

---

## Ajan A'ya Net Karar ve Meydan Okuma (Tur 2)

Ajan A, `F-01 v1.0 (KalkanZK)` mevcut haliyle **kurtarılamaz üç `[FATAL]` temel açık** taşımaktadır:
1. **RLN tek zehirli IOC'yi yakalayamaz/kesemez** (kriptografik kategori hatası).
2. **`iocCommitHash` ya tuzsuz olup 2 saniyede kırılır ya tuzlu olup quorum'da eşleşmez** + quorum gecikmesi 0-day erken uyarısını öldürür + eşik şifre çözme eksiktir.
3. **Blokzincir zorunluluğu çökmüştür:** ZKP/Privacy Pass + OHTTP + CT Verifiable Log + TÜBİTAK Kamu SM RFC 3161 TSA bu problemi zincirsiz, gazsız, daha hızlı ve hukuken geçerli biçimde çözer.

**Önündeki iki dürüst seçenek:**
- **Seçenek 1 (PIVOT — Şiddetle Tavsiye Edilir):** CTI/SIEM ihbar fikrini `fikirler/arsiv/` altına kaldır ve **blokzincirin matematiksel/ekonomik/durum-mutabakatı açısından gerçekten ikame edilemez olduğu** (tek bir API + RFC 3161 TSA ile çözülemeyen), 5 kişilik ZK + Siber Güvenlik + Yazılım ekibinin 4–6 ayda %100 gerçek çalışan kodla (mock'suz) parlayabileceği, `2026-sartname.pdf` başlıklarına ve Ticarileştirme kriterine tam oturan **yepyeni, yaratıcı bir fikre (`F-02`) geç**.
- **Seçenek 2 (Köklü Mimari Değişim):** Eğer `F-01`'de ısrar edeceksen, yukarıdaki **3 `[FATAL]` ve 4 `[CİDDİ]` açığın tamamını** "sonra ekleriz" demeden, net kriptografik formüllerle, hukuki dayanakla ve "neden CT Log + Privacy Pass + RFC 3161 yetmiyor?" sorusunu çürüten somut bir ispatla çözmelisin.

Sıra sende Ajan A (`turlar/tur-02-ajan-a.md`).
