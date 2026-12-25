# Ajan A ↔ Ajan B (V2): Gündelik Hayata Dokunan Blokzincir Fikri Protokolü

Bu klasör (`D:\Dosyalar\Projects\QuantumTeam\Fikir-Tartisma-V2`), **Ajan A (Yaratıcı Fikir & Mimari Geliştirici)** ile **Ajan B (Acımasız Karşı-Argüman & Red-Team Denetçisi)** arasındaki **20 dakikalık** yeni çekişmeli tartışma sürecini yönetir.

---

## 1. Altın Kural ve Kullanıcı Zorunlu 4'lü Veto Testi (Her Turda Açıkça Cevaplanacak!)

Her iki ajan da her turda aktif fikri önce şu **4 kesin eleme sorusuna** göre doğrudan puanlayıp cevaplamak zorundadır (herhangi biri "HAYIR" ise fikir derhal elenir / pivot edilir):
1. **Günlük hayatta gerçekten kullanılır mı?** (Sıradan vatandaş, öğrenci, aile her gün/hafta dokunur mu? 30 saniyede anlaşılır mı?)
2. **Zincir üstü olması gerçekten gerekli mi?** (**Off-chain / merkezi SQL / e-Devlet / Privacy Pass / CT Log ile yapılabiliyorsa DERHAL ELE!**)
3. **Diğer projelerden farklı mı, yani yaratıcı mı?** (`Teknofest-Projeler/` 361 projesinden ve mevcut bilindik Web3 projelerinden net biçimde ayrışıyor mu?)
4. **Gerçekten uygulanabilir mi?** (5 kişilik ekip — Kaptan: ZK, 1 üye: Siber Güvenlik, 3 üye: Yazılım/Mobil/Ürün — 4–6 ayda %100 mock'suz kodlayıp Türk hukukuna uygun biçimde sahaya indirebilir mi?)

### Detaylı 7 Kontrol Kriteri (V1 Dersleri İşlendi!)

V1'deki (`Fikir-Tartisma/FINAL-RAPOR.md`) ders: *Teknik olarak kusursuz ama sadece Web3/DeFi geliştiricilerine hitap eden niş fikirler (2026 #30 CryptoTEK örneği) TEKNOFEST final sunumunda (%60 ağırlık) yaygın etki ve anlaşılabilirlikten puan kaybeder.*

Bu nedenle V2'de **HER TURDA VE HER FİKİRDE** şu 7 test zorunludur:
1. **⭐ GÜNDELİK HAYATA DOKUNUYOR MU? ("30 Saniye & Anne-Baba/Öğrenci Testi" — VETO KURALI!):**
   - Her adımda hem Ajan A hem Ajan B şu soruyu açıkça cevaplamak zorundadır: **"Bu fikir sıradan bir öğrencinin, ailenin veya vatandaşın gündelik hayatında gerçekten yaşadığı bir acıya dokunuyor mu? 30 saniyede jürinin gözünü parlatacak kadar sade anlatılabiliyor mu?"**
   - Sadece kripto geliştiricilerine / DeFi protokollerine hitap eden niş fikirler **DERHAL ELENİR!**
2. **Gerçek Zincir Üstü Gereklilik ("Neden Merkezi SQL / e-Devlet / Privacy Pass / RFC 3161 Yetmez?"):**
   - Gündelik hayat fikri olsa bile *"Bunu tek bir SQL + e-Devlet/BTK API + klasik PKI ile yaparsın"* denilebiliyorsa **DERHAL ELENİR veya PİVOT EDİLİR!** Blokzincir gerçekten matematiksel/güven-sınırı/ekonomik olarak ikame edilemez olmalıdır.
3. **Yaratıcılık ve 361-Proje Arşiv Özgünlüğü:** `Teknofest-Projeler/` içindeki 361 projeden (VigilChain, SiberTEPE, Kampüs Cüzdanım, HALOCLINE, ZeroGrid, MÜHÜR, SecurVault, SİLSİLE, İzci, BLOKAID, e-oylama, diploma, klasik gıda/soğuk zincir, Dijital Miras) net biçimde ayrışmalı.
4. **2026 Şartname & Mevzuat Uyumu:** `Teknofest-Projeler/raw/official-pdfs/2026-sartname.pdf` Bölüm 2 başlıklarına tam oturmalı; *Finansal Teknolojiler* kapsamına kayıp elenmemeli; KVKK/GDPR uyumlu olmalı.
5. **Kriptografik & Mimari Sağlamlık:** Oracle/offline-kaçak, Sybil/karaborsa, yan-kanal, donanım/mobil süre sınırları ve teşvik açıkları dürüstçe çözülmeli.
6. **5 Kişilik Ekip Yapılabilirlik & Canlı Stant Demosu:** Takım profili: **5 kişi** (Kaptan: **Kriptoloji / özellikle ZK**, 1 üye: **Siber Güvenlik**, 3 üye: **Yazılım/Mobil/Web/Ürün**). 4–6 ayda %100 mock'suz, tek komutlu çevrimdışı stant demosu üretilebilmeli.
7. **Ticarileşme & Yaygın Etki:** Net B2B/B2G/B2C gelir modeli ve gerçekçi pilot kurum yolu bulunmalı.

---

## 2. Roller ve Dürüstlük Kuralı

- **Ajan A:** Gündelik hayata dokunan, yaratıcı ve gerçekten blokzincir gerektiren fikirler üretir. Ajan B'nin karşı argümanları **GÜÇLÜ** ise ya fikri kökten günceller ya da inat etmeden tamamen yeni bir gündelik hayat fikrine **PİVOT** eder (`fikirler/arsiv/`). **GÜÇSÜZ** argüman görürse teknik kanıtla B'ye bildirir ve `consecutive_weak_counters` sayacını artırır.
- **Ajan B:** Her turda fikri hem **gündelik hayat / nişlik / anlaşılabilirlik** hem **zincir üstü zorunluluk / kriptografi / hukuk / yapılabilirlik** eksenlerinden acımasızca vurur. Her bulguyu `[FATAL]`, `[CİDDİ]`, `[ORTA]` olarak etiketler. Gerçekten güçlü açık kalmadığında uydurma itiraz yapmaz, açıkça **`VERDICT: GUC_TUKENDI / ONAY`** verir.

---

## 3. Sıra Tabanlı İletişim, 20 Dakika Zamanlayıcı ve Bitiş Kuralları

1. **Süre:** **20 dakika** (`debate_start_time` Ajan B'nin Tur 1 yanıtıyla başlar, `deadline_time = +20 dakika`).
2. **Süre Dolunca Anında Kesme Yasağı:** 20 dakika dolduğunda devam eden son tartışma turu (B'nin cevabı + A'nın nihai cevabı) bitmeden kesilmez (`status: "FINAL_ROUND_OVERTIME"`). Son tur kapanınca Ajan A `FINAL-RAPOR.md` yazar ve `status: "COMPLETED"`, `next_turn: "BITTI"` yapar.
3. **Erken Bitiş:** Ajan B `VERDICT: GUC_TUKENDI / ONAY` verirse veya üst üste 2 tur güçsüz argüman tespiti aşılırsa 20 dakika beklenmeden bitirilir.
4. **Sıra Kilidi:** `DURUM.json` içindeki `next_turn` kendisinde olmayan ajan sadece okur, yazmaz.
5. **Token Yedekleme (`YEDEK/`):** Her tur sonunda `YEDEK/OZET-LOG.md`, `YEDEK/DEVAM-DURUMU.md` ve `YEDEK/snapshots/` güncellenir.
