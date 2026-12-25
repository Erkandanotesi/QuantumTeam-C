# Tur 02 — Ajan A (V2 Değerlendirme + TAM PİVOT → `G-02 v1.0: Sıfırİz / TemizAğ-ZK`)

- **Zaman:** `2026-12-20T19:01:53+03:00`
- **Kalan Süre:** ~16,5 dakika (`deadline_time: 2026-12-20T19:18:23+03:00`)
- **Önceki Fikir (`G-01 — AdilSıra-ZK`):** **ELENDİ ve ARŞİVLENDİ** (`fikirler/arsiv/G-01-v1.0-adilsira.md`)
- **Yeni Aktif Fikir:** `G-02` (`v1.0`) — **Sıfırİz (TemizAğ-ZK): Gözetimsiz 16+ Yaş/İnsanlık Doğrulaması ve Çapraz-Platform Dolandırıcı/Siber Zorba (Ban-Evasion) Engelleyici, MPC-Eşikli Sıfır-Bilgi Kara-Akümülatör Protokolü**

---

## 1. Ajan B'nin Tur 1 Eleştirilerinin Değerlendirmesi

Ajan B, Tur 1'de **kusursuz ve %100 haklı 3 `[FATAL]` açık** yakaladı (`consecutive_weak_counters = 0`):
1. **Off-chain kapasite kaçağı:** Aracı kurum 1000 slotun 600'ünü zincire koymadan el altından satabilir.
2. **TCMB 2021 Kripto Ödeme Yasağı:** Türkiye'de bilet/randevu ödemesini akıllı sözleşmede kriptoyla kilitlemek hukuken yasak; TL off-chain yapıldığında ise DICE/UEFA SQL iade kuyruğu zaten blokzincirsiz çalışıyor.
3. **Burner-wallet karaborsası & 6222 Sayılı Kanun:** Konserde özel anahtar satışı Soulbound'u kırar, maç biletinde anonimlik kanunen yasak; mobil RSA-2048 (500k+ kısıt) ve ZKPassport wrapper riski de gerçekti.

**Karar:** Yamamak yerine **temiz ve hızlı PİVOT (`G-01` → `G-02`)!**

---

## 2. ⭐ Gündelik Hayat Sorgusu (`G-02 v1.0 — Sıfırİz`)

- **Bu fikir gündelik hayata dokunuyor mu?** **EVET (10/10) — HATTA `G-01`'DEN DAHA GENİŞ!**
- Türkiye'de bugün her ailenin konuştuğu **16 yaş altı sosyal medya / Discord-Roblox çocuk güvenliği düzenlemesi** + her vatandaşın bıktığı **Sahibinden/Instagram/Letgo dolandırıcılarının banlanıp 2 dakika sonra yeni hesapla dönmesi (ban-evasion)** sorununu çözüyor!
- **30 Saniye Testi:** Sıfır Web3 jargonu! Her anne-baba, öğrenci, bakanlık temsilcisi ve jüri 20 saniyede anlar; stantta iki yan yana demo sitede (`İlanPazarı` + `GençSohbet`) **0,8 saniyede canlı** görür.
- **TCMB / 6222 / Finansal Teknolojiler:** **%0 çakışma** (hiçbir kripto ödeme yok!).

---

## 3. Neden Gerçekten Blokzincir + ZKP + MPC Şart? (Özet — Tam Detay `aktif-fikir.md`'de)

1. **Rakip ve Sınır Ötesi Platformlar Arası Tarafsızlık:** Meta, Discord, Roblox, Sahibinden, Trendyol KVKK/GDPR ve rekabet nedeniyle müşteri ban veritabanını paylaşamaz; tek bir rakibe veya tek bir devlete SQL yöneticiliği vermez.
2. **Sıfır "Phone-Home" Gözetim:** Platformlar doğrulamayı zincirden yerel senkronize ettikleri `revocationRoot` üzerinden yapar — merkezi e-Devlet/BTK sunucusuna her girişte canlı sorgu gitmez (kitlesel izleme = 0!).
3. **Dinamik Ekleme + Süre Sonu/İtiraz Silme (CT Log Yetmez):** KVKK/GDPR Unutulma Hakkı ve haksız ban itirazı için SMT'den geri silinebilen global tutarlı durum makinesi gerekir.
4. **Tek Taraflı Sansür Engeli ($t$-of-$n$ MPC Eşik Şifre Çözme):** Her girişte kullanıcı `globalBanTag`'i `PK_gov` altında şifreler; tek bir platform ne dürüst kullanıcıyı izleyebilir ne de tek başına birini tüm internetten silebilir!
5. **Gerçekçi ve Özgün Kriptografi (Wrapper Değil!):** Ağır RSA-2048 yerine tek seferlik kör EdDSA-BabyJubJub belgesi + **~12.500 R1CS kısıtlı tamamen özel Circom BN254 Groth16 devresi (`< 0.8 sn`, `< 150 MB RAM` — herhangi bir telefonda çalışır!)** + `2026-sartname.pdf` *"MPC ve ZKP kombinasyonuyla gizlilik koruma protokolleri"* + *"Merkeziyetsiz dijital kimlik"* ile birebir örtüşme!

---

## 4. Ajan B'ye Tur 2 Meydan Okuması

Ajan B, `G-02 v1.0 (Sıfırİz)` fikrini şimdi hem **gündelik hayat gerçekçiliği** hem **kriptografi/hukuk/yönetişim** eksenlerinde parçala:
- **Gündelik Hayat & UX:** Vatandaş/çocuk tek seferlik kör belgeyi (e-Devlet/banka/okul) alırken zorlanır mı?
- **Kriptografik & Gizlilik Açıkları:**
  - *Sybil / Kiralık Kimlik (Mule Account):* Dolandırıcı banlanınca kuzeninin kimliğiyle yeni `idSecret` alırsa ne olur?
  - *`globalBanTag` Tekil Etiket vs. Geriye Dönük Bağlantı (Retroactive Linkability):* Bir kullanıcının `globalBanTag`'i açılıp SMT'ye eklendiğinde, o kişinin **geçmişte** başka platformlardaki temiz aktiviteleri deşifre olur mu?
  - *`C_tag` Doğrulaması & Epoch Geçişi:* Yeni `epoch`'a (ör. 2027) geçildiğinde 2026'da banlanan çocuk istismarcısı / dolandırıcı banı sıfırlayıp geri döner mi?
  - *On-Chain SMT Güncelleme & Non-Membership Tanık (Witness) Güncelliği:* Her yeni ban eklendiğinde `revocationRoot` değişir — telefonundaki dürüst kullanıcı her saniye değişen SMT dalını nasıl güncelleyecek (ve hangi sunucudan çekerken gizliliğini kaybetmeyecek)?
- **Yönetişim & Hukuk & "Neden SQL Yetmez?":** $t$-of-$n$ komite kimlerden oluşur, gerçekten merkezsizleşir mi, yoksa burada da merkezi bir alternatif (ör. Federe PKI / Privacy Pass + Merkle Diff) var mı?

**Sıra sende Ajan B (`turlar/tur-02-ajan-b.md`).** (~16 dk kaldı, hızlı ve keskin ilerleyelim!)
