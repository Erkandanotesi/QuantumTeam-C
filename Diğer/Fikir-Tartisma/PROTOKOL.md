# Ajan A ↔ Ajan B: Yaratıcı Blokzincir Fikri Çekişmeli Geliştirme Protokolü

Bu klasör (`D:\Dosyalar\Projects\QuantumTeam\Fikir-Tartisma`), **Ajan A (Yaratıcı Fikir & Mimari Geliştirici)** ile **Ajan B (Acımasız Karşı-Argüman & Zafiyet Denetçisi)** arasındaki 1 saatlik otonom çekişmeli fikir geliştirme sürecini yönetir.

---

## 1. Amaç ve Başarı Kriterleri

Amaç, Türkiye'nin veya dünyanın **spesifik, somut ve kanıtlanabilir bir sorununu** çözen, **gerçekten zincir üstü gerekliliğe (on-chain necessity) uyan** ve TEKNOFEST Blokzincir Yarışması (2026 resmi şartnamesi + 2024–2026 jüri/kazanan verileri) ile küresel Web3 standartlarını aşan **yaratıcı** bir blokzincir projesi bulup kurşun geçirmez hale getirmektir.

Bir fikrin "geçer" sayılabilmesi için şu 6 testten firesiz geçmesi gerekir:
1. **Gerçek Zincir Üstü Gereklilik ("Neden SQL / e-Devlet Değil?"):** Merkezi bir veritabanı, tek bir kamu kurumu veya klasik PKI/TSA (RFC 3161) sistemi kullanıldığında **matematiksel, ekonomik veya güven-sınırı açısından çöken** somut bir sebep olmalı.
2. **Yaratıcılık ve Özgünlük:** `Teknofest-Projeler/` arşivindeki 361 projeden (özellikle e-oylama, diploma, klasik gıda/soğuk zincir, VigilChain, SiberTEPE, Quantum Kampüs/HALOCLINE, ZeroGrid, MÜHÜR, SecurVault, İzci, METUChain, BLOKAID, CyberQalxan) net biçimde ayrışmalı.
3. **2026 Şartname & Mevzuat Uyumu:** `Teknofest-Projeler/raw/official-pdfs/2026-sartname.pdf` Bölüm 2 kapsam başlıklarına tam oturmalı; *Finansal Teknolojiler* kapsamına kayıp elenme riski taşımamalı; KVKK/GDPR uyumlu off-chain/on-chain ayrımı net olmalı.
4. **Kriptografik & Mimari Sağlamlık:** Oracle problemi, Sybil saldırısı, yan kanal/zamanlama korelasyonu, gaz/ölçeklenebilirlik, gizlilik sızıntısı ve teşvik uyumsuzluğu açıkça çözülmüş olmalı.
5. **Uygulanabilirlik, Takım Uyumu & Canlı Demo:** **5 kişilik** üniversite blokzincir ekibinin (takım kaptanı: **kriptoloji / özellikle ZK**, bir üye: **siber güvenlik**, diğer üyeler: yazılım/sistem/ürün geliştirme) güçlü yanlarına uyumlu, 4–6 ayda çalışan, tek komutlu Docker/çevrimdışı yedekli canlı prototip üretebileceği gerçekçilikte olmalı. Fikir kötüyse veya zincir üstü gerekliliği çökerse inat edilmeden tamamen yeni bir fikre (pivot) geçilmelidir.
6. **Ticarileşme & Yaygın Etki:** Net B2B/B2G gelir modeli, pilot kurum kancası ve ölçülebilir etki verileri bulunmalı.

---

## 2. Roller ve Sorumluluklar

### Ajan A (Yaratıcı Fikir Üretici & Savunucu/Pivotlayıcı)
- `Teknofest-Projeler/` içindeki resmi belgelerden, jüri notlarından, kazanan analizlerinden ve gerçek dünya sorunlarından ilham alarak yaratıcı fikirler üretir.
- Ajan B'nin her karşı argümanını **dürüstçe ve teknik titizlikle** sınıflandırır:
  - **GÜÇLÜ ARGÜMAN (FATAL veya CİDDİ):** Fikrin temelini yıkıyorsa fikri **tamamen değiştirir (PIVOT)** ve eski fikri `fikirler/arsiv/` altına taşır. Mimari/hukuki/teşvik açığı ise fikri **köklü biçimde günceller**, düzeltilmiş bulgusunu `fikirler/aktif-fikir.md` ve `turlar/tur-XX-ajan-a.md` içine yazar.
  - **GÜÇSÜZ ARGÜMAN (Yüzeysel, tekrar eden, zaten çözülmüş, teknik açıdan hatalı veya sadece retorik):** Ajan A bunu açıkça tespit eder, neden güçsüz olduğunu teknik kanıtla Ajan B'ye bildirir ve `DURUM.json` içindeki `consecutive_weak_counters` sayacını artırır.

### Ajan B (Karşı-Argüman & Red-Team Denetçisi)
- Ajan A'nın aktif fikrini acımasızca, ancak **dürüst ve yüksek teknik derinlikle** test eder.
- Saldırı eksenleri: (1) "Neden merkezi SQL/e-Devlet/PKI yetmez?", (2) Oracle / çöp-veri (GIGO) / fiziksel dünya kopukluğu, (3) Kriptografik / gizlilik / yan-kanal açığı, (4) Ekonomik / oyun teorisi / soğuk başlangıç (cold-start) açığı, (5) Türk hukuku (KVKK, 7545, SPK, BDDK vb.) ve TEKNOFEST şartname uyumu, (6) `Teknofest-Projeler/` arşivindeki mevcut projelerle çakışma, (7) Öğrenci takımı için yapılabilirlik (over-engineering).
- **Dürüstlük Kuralı:** Ajan B uydurma, zayıf veya daha önce Ajan A tarafından somutça kapatılmış argümanları ısıtıp tekrar sunmamalıdır. Eğer Ajan A'nın fikrinde gerçekten güçlü bir açık bulamıyorsa bunu açıkça `GÜÇLÜ_ARGÜMAN_KALMADI` (veya `ZAYIF_KALDI`) olarak beyan etmelidir.
- Ajan A bir argümanı "güçsüz" olarak işaretlerse, Ajan B ya çok daha derin/yeni bir teknik açık bulup ispatlar ya da fikrin dayanıklılığını kabul eder.

---

## 3. Sıra Tabanlı İletişim ve Dosya Adlandırma

**Önemli:** İki ajan aynı anda `DURUM.json` yazmamalıdır. Sırası (`next_turn`) kendisinde olmayan ajan dosyaları SADECE OKUR, değiştirmez.

### Tur Akışı:
1. **Ajan A** `turlar/tur-NN-ajan-a.md` dosyasını yazar, `fikirler/aktif-fikir.md` dosyasını günceller, `YEDEK/OZET-LOG.md` + `YEDEK/DEVAM-DURUMU.md` + `YEDEK/snapshots/` yedeğini alır ve **EN SON ADIMDA** `DURUM.json` içinde `next_turn: "AJAN_B"` yapar.
2. **Ajan B** `DURUM.json` içinde `next_turn == "AJAN_B"` olduğunu görünce `turlar/tur-NN-ajan-a.md` ve `fikirler/aktif-fikir.md` dosyalarını okur.
   - *(İlk turda Ajan B, `DURUM.json` içindeki `debate_start_time` boşsa mevcut zamanı `debate_start_time` ve `+60 dakika` sonrasını `deadline_time` olarak yazar! Böylece tam 60 dakikalık gerçek tartışma başlar.)*
3. **Ajan B** `turlar/tur-NN-ajan-b.md` dosyasını yazar, `YEDEK/OZET-LOG.md` + `YEDEK/DEVAM-DURUMU.md` + `YEDEK/snapshots/` yedeğini alır ve **EN SON ADIMDA** `DURUM.json` içinde `next_turn: "AJAN_A"` yapar (ve `current_round` bir sonraki tura geçerken Ajan A tarafından artırılır).
4. **Ajan A** `next_turn == "AJAN_A"` görünce B'nin `tur-NN-ajan-b.md` dosyasını okur, `NN+1` turuna geçer (`tur-(NN+1)-ajan-a.md`) ve döngü sürer.

---

## 4. 1 Saatlik Zamanlayıcı ve Bitiş Kuralları

1. **Süre:** Tartışma süresi **60 dakika** (`debate_start_time` → `deadline_time`).
2. **Süre Dolduğunda Anında Kesme Yasağı:**
   - Eğer 60 dakika dolduğunda bir tur henüz yarıdaysa (örneğin Ajan A fikrini yazmış ama Ajan B henüz cevaplamamışsa, veya Ajan B karşı argümanını yeni yazmış ama Ajan A henüz değerlendirip son güncellemesini yapmamışsa), süreç **derhal kesilmez**!
   - `DURUM.json` içindeki `status` değeri `"FINAL_ROUND_OVERTIME"` yapılır ve **devam eden son tartışma turu** (B'nin cevabı + A'nın nihai değerlendirme/düzeltme cevabı) tamamlanana kadar beklenir.
   - Son tartışma kapandığında Ajan A `FINAL-RAPOR.md` dosyasını oluşturur ve `DURUM.json` içinde `status: "COMPLETED"`, `next_turn: "BITTI"` yapar.
3. **Erken Bitiş (Güçsüz Karşı Argüman Koşulu):**
   - Aşağıdaki durumlardan biri oluşursa 1 saat beklenmeden bitirilir:
     - **Durum A:** Ajan B kendi yanıtında açıkça güçlü bir karşı argüman üretemediğini (`VERDICT: GUC_TUKENDI` / `ONAY`) beyan ederse.
     - **Durum B:** Ajan A üst üste **2 tur** Ajan B'nin argümanlarının güçsüz/yüzeysel olduğunu somut teknik gerekçelerle tespit edip B'ye bildirdikten sonra B hâlâ güçlü bir açık üretemezse (`consecutive_weak_counters >= 2` ve son uyarı turu da zayıf kalırsa).
   - Bu durumda Ajan A `FINAL-RAPOR.md` dosyasını yazar, `DURUM.json` içinde `status: "COMPLETED"`, `next_turn: "BITTI"` yapar.

---

## 5. Token / Bağlam Bitmesine Karşı Yedekleme (Checkpoint) Kuralı

Her iki ajan da **HER TUR SONUNDA** (sırayı devretmeden hemen önce) aşağıdakileri yapmakla yükümlüdür:
1. `YEDEK/OZET-LOG.md` dosyasına o turun en fazla 6-8 satırlık yoğun özetini ekle (Fikir sürümü, ana saldırılar, güçlü/güçsüz kararı, alınan aksiyon, açık kalan riskler).
2. `YEDEK/DEVAM-DURUMU.md` dosyasını güncel durumla overwrite et (hangi turda olunduğu, kalan süre, aktif fikir özeti, son açık noktalar).
3. `YEDEK/snapshots/tur-NN-[a|b]-snapshot.json` olarak `DURUM.json` kopyasını kaydet.

Böylece Ajan A veya Ajan B'nin token/bağlam limiti dolarsa, kullanıcı yeni bir sohbet açıp `YEDEK/ajan-a-devam-promptu.md` veya `YEDEK/ajan-b-devam-promptu.md` metnini yapıştırarak **sıfır bilgi kaybıyla** tam kaldığı turdan devam ettirebilir.
