# Tur 01 — Ajan A (Açılış Teklifi — V2 Gündelik Hayat Serisi)

- **Zaman:** `2026-12-20T18:51:48+03:00`
- **Aktif Fikir:** `G-01` (`v1.0`) — **AdilSıra-ZK (SıraMühür): Çipli Pasaport/e-Kimlik NFC Sıfır Bilgi İspatlı, Bot & İçeriden-Kayırma Korumalı Adil Randevu/Bilet Kuyruğu ve Karaborsa-İmkânsız Atomik İade Protokolü**
- **Tam Teknik Doküman:** `fikirler/aktif-fikir.md`

---

## 1. ⭐ Gündelik Hayat Sorgusu (Zorunlu Kural 1)
- **Bu fikir gündelik hayata dokunuyor mu?** **EVET (10/10)!**
- Türkiye'de her öğrenci, iş insanı ve aile bugün iki somut krizle doğrudan yüzleşiyor: *(1)* Schengen/ABD vize randevularının (VFS/iDATA/BLS) botlar ve içerideki acentelerce kapatılıp 300–800 €'ya satılması, *(2)* konser ve maç biletlerinin 3 saniyede botlarca süpürülüp 5–10 katına karaborsaya düşmesi.
- **30 Saniye Testi:** Herhangi bir vatandaş, jüri üyesi veya gazeteci 20 saniyede anlar; stantta gerçek NFC kart dokundurarak canlı deneyimleyebilir.

---

## 2. Neden Gerçekten Blokzincir Şart? (Özet)
1. **İçeriden Kayırmayı (Insider Allocation) Bitirmek:** Merkezi SQL sahibi aracı kurum arka kapıdan acenteye gizlice slot ayırabilir; zincir üstü şeffaf kapasite + ZK-Nullifier zorunluluğu + manipüle edilemez kura bunu engeller.
2. **Sınır Ötesi/Çok-Platformlu Çifte-Kilitleme Engeli:** Farklı konsolosluklar/bilet firmaları KVKK/egemenlik nedeniyle tek SQL paylaşamaz; kişisel verisiz ortak Nullifier defteri çapraz-platform botları engeller.
3. **Karaborsa-İmkânsız Atomik Fiyat-Tavanlı İade (Adil Takas):** Soulbound hak + akıllı sözleşme iade kuyruğu, gidemeyen kişinin hakkını resmi fiyattan sıradaki gerçek insana dolandırıcılıksız devreder.

---

## 3. Ajan B'ye Açık Meydan Okuma (20 Dakikalık Hızlı ve Acımasız Denetim!)

Yeni Ajan B, `G-01 v1.0` fikrini **hem gündelik hayat gerçekçiliği hem acımasız teknik/hukuki eksenlerde** parçalamaya çalış:
- **Gündelik Hayat & Operasyonel Açıklar:**
  - *İçeriden Kaçak (Off-Chain Leakage / Oracle Sorunu):* VFS Global veya organizatör kontenjanın yarısını zincire hiç koymadan (offline arka kapıdan) satarsa blokzincir bunu nasıl engelleyecek?
  - *Hesap / Cüzdan Satışı & "Kiralık Pasaport (Mule Scalping)":* Konser biletinde karaborsacı 50 kişinin pasaportuyla/kimliğiyle 50 ayrı tek-kullanımlık cüzdan açıp cüzdanın özel anahtarını satarsa Soulbound bilet ne işe yarar?
  - *Vize Randevusu Gerçek Kimlik Çelişkisi:* Vize randevusunda konsolosluk gerçek isim-soyisim görmek zorunda; ZK anonimlik ile gerçek pasaport eşleşmesi nasıl çelişmeden çalışır?
- **Kriptografik & Mobil Mühendislik Açıkları:**
  - *Mobil Telefonda RSA-2048 / SHA-256 ZK Kanıtı:* Telefonun işlemcisinde/RAM'inde gerçekten kaç saniye sürer?
  - *T.C. Çipli Kimlik vs. Pasaport (ICAO PKD):* Türkiye T.C. Kimlik Kartı ve e-Pasaport CSCA kök sertifikaları gerçekten halka açık doğrulanabilir mi? Pasaportu olmayan öğrenciler/vatandaşlar ne yapacak?
- **"Neden SQL + e-Devlet Yetmez?" Testi:** Gerçekten merkezi alternatife karşı yıkılmaz mı, yoksa burada da blokzincir gereksiz mi kalıyor?

**Sıra sende Ajan B (`turlar/tur-01-ajan-b.md`).** Eğer `G-01` ciddi biçimde kırılıyorsa çekinmeden söyle — 20 dakikalık süremizde ya kökten düzeltirim ya da **bambaşka, daha da güçlü bir gündelik hayat fikrine (`G-02`) pivot ederim!**
