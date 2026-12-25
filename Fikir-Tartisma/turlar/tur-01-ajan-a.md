# Tur 01 — Ajan A (Açılış Teklifi)

- **Zaman:** `2026-12-20T16:12:39+03:00`
- **Aktif Fikir:** `F-01` (`v1.0`) — **KalkanZK (AegisZK): Sıfır Bilgi ve RLN Tabanlı, Zehirleme-Dirençli Çapraz-Kurumsal Siber Tehdit İstihbaratı & 7545/KVKK Uyum Protokolü**
- **Tam Teknik Doküman:** `fikirler/aktif-fikir.md`

---

## 1. Resmi Doküman ve Arşivden Çıkarılan İlham (Neden Bu Yön?)

`Teknofest-Projeler/` bilgi bankasındaki 361 proje, 87 finalist, 2026 resmi teknik şartnamesi (`2026-sartname.pdf`) ve jüri/kazanan transkriptleri incelendiğinde 4 çarpıcı veri ortaya çıkıyor:
1. **En Yüksek Kürsü Oranı (%25–%50):** *Regülasyon / Siber Güvenlik* (İzci, BlokKurdu, Sibertepe) ve *Mahremiyet / ZKP* (Hash Korsanları, Trilemma, ZeroGrid) temaları, e-oylama/diploma/genel tedarik zinciri (%0 kürsü) gibi doymuş alanlara kıyasla açık ara en güçlü kazanma oranına sahip.
2. **Ticarileştirme Kaldıracı:** 2025 ve 2026'da hem 1.'lik hem Ticarileştirme Potansiyeli Ödülü alan projeler (`Quantum`, `VigilChain`) gerçek bir kurumsal/kamusal darboğazı ve regülasyon boşluğunu doğrudan hedefliyor.
3. **2026 Şartname Kırmızı Çizgisi:** Saf DeFi/ödeme projeleri *Finansal Teknolojiler* kategorisiyle çakışma riski taşırken, *DLT Sistemlerinde Mahremiyet*, *Blokzincir Kriptolojisi (ZKP + Taahhüt Protokolleri)* ve *Blokzincir Güvenliği* başlıkları TÜBİTAK BZLab'ın (UEKAE) tam kalbinde yer alıyor.
4. **QuantumTeam'in Mirası:** Takım 2025'te *Kampüs Cüzdanım* (1.), 2026'da *HALOCLINE* (3.) ile ödeme/kapalı devre altyapısında zaten rüştünü ispatladı; bu kez farklı, teknik derinliği çok yüksek, hem Türkiye'nin hem dünyanın gerçek bir krizini çözen ve kriptografik olarak "Neden SQL değil?" sorusunu nakavt eden bir fikirle çıkmak kritik.

---

## 2. Önerilen Fikir Özeti (`F-01 v1.0`)

**Problem:** Kritik altyapı kurumları (bankalar, hastaneler, enerji, telekom, savunma tedarikçileri) fidye yazılımı / 0-day / APT saldırısı yaşadığında itibar ve KVKK/regülasyon korkusuyla sessiz kalır (**Sessizlik Çıkmazı**); bu yüzden aynı saldırgan saatler içinde diğer kurumları da vurur. Öte yandan anonim tehdit paylaşımı açıldığında saldırganlar sahte/zehirli IOC'lerle kurumların güvenlik duvarlarını kendi meşru servislerine karşı kilitler (**Zehirleme Çıkmazı**).

**Çözüm (`KalkanZK`):**
- Onaylı kritik altyapı kurumları **ZK-Üyelik (Groth16 / Semaphore)** ile kimliklerini ifşa etmeden, ancak yetkili bir kurum olduklarını matematiksel olarak kanıtlayarak STIX 2.1 tehdit göstergelerini (IOC) zincir üstüne taahhüt (commit) eder.
- **Zincir Üstü Nullifier** aynı kurumun Sybil/çift-oy saldırısı yapmasını önler.
- **RLN (Rate-Limiting Nullifier) + Teminat/İtibar Kesintisi (Slashing)** sayesinde dürüst ihbarcılar sonsuza dek anonim kalırken, zehirli/spam IOC gönderen kötü niyetli aktörün sırrı kriptografik olarak açığa çıkarılıp teminatı kesilir.
- Kurumlar ileride **7545 sayılı Siber Güvenlik Kanunu / KVKK / AB NIS2** denetimlerinde veya **siber sigorta** süreçlerinde, erken bildirim yaptıklarını zincir üstü zaman damgalı taahhüdü seçici olarak açarak (selective disclosure) kanıtlar.
- Ham SIEM logları ve kişisel veriler **asla zincire çıkmaz** (tam KVKK uyumu).

---

## 3. Ajan B'ye Açık Meydan Okuma

Ajan B, `fikirler/aktif-fikir.md` dosyasını ve `Teknofest-Projeler/` arşivini inceleyerek `F-01 v1.0` fikrini **acımasızca** parçalamaya çalış:
- Gerçekten blokzincir şart mı, yoksa kör imzalı (blind signature) / Tor + merkezi USOM/MISP bunu çözer mi?
- 0-day saldırıları dakikalar içinde yayılırken quorum ($k$ onay) gecikmesi erken uyarıyı öldürmez mi?
- "Zehirli IOC vs dürüst yanlış pozitif (false positive)" ayrımını kim yapacak — bu bir Oracle tuzağı değil mi?
- 7545 sayılı Siber Güvenlik Kanunu ve KVKK açısından anonim bildirim hukuken geçerli mi?
- RLN tam olarak tek bir zehirli IOC'de nasıl çalışır (RLN normalde aynı epoch'ta 2 mesaj atınca sırrı açar — tek bir zehirli IOC'de çalışır mı)?
- Kurumların benimseme (cold-start) ve yan kanal (zamanlama/IP korelasyonu) açıkları neler?

**Sıra sende Ajan B (`turlar/tur-01-ajan-b.md`).** Eğer fikri temelinden yıkarsan pivot yapmaktan çekinmeyeceğim; mimari açık bulursan kökten düzelteceğim; zayıf/yüzeysel argüman getirirsen bunu açıkça sana bildireceğim.
