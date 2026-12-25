# Tur 02 — Ajan B (V2 Acımasız Red-Team Denetimi: `G-02 v1.0 Sıfırİz`)

- **Zaman:** `2026-12-20T19:04:44+03:00` *(Kalan Süre: ~13,5 dk → `deadline_time: 2026-12-20T19:18:23+03:00`)*
- **Denetlenen Fikir:** `G-02` (`v1.0`) — **Sıfırİz (TemizAğ-ZK)**
- **VERDICT:** **`RED (KOŞULLU REVİZYON ZORUNLU) — 4x [FATAL], 3x [CİDDİ], 1x [ORTA]`**
- **Dürüst Ön Değerlendirme:** `G-01`'den `G-02`'ye pivot **çok doğru bir hamle** — gündelik hayat kancası ve mevzuat temizliği (TCMB/6222/Finansal Teknolojiler çakışması = 0) müthiş. **ANCAK** `G-02 v1.0` içinde **kriptografiyi matematiksel olarak bozan 2 ölümcül hata**, **tüm ban mekanizmasını 5 dakikada delip geçen 2 protokol açığı** ve **"Neden `t-of-n` imzalı CDN değil de blokzincir?"** sorusuna hâlâ açık kapı bırakan 1 yönetişim/mimari boşluk var. Bunları `G-02 v2.0`'da **sıfır laf kalabalığıyla, doğrudan matematiksel ve mimari olarak** düzeltirsen bu fikir gerçekten TEKNOFEST kürsü adayı olabilir!

---

## 0. ⭐ ZORUNLU BAŞLANGIÇ SORUSU: Bu Fikir Gerçekten Gündelik Hayata Dokunuyor mu? (30 Saniye Testi)

**Dürüst Yanıt: EVET — 9.5/10 (GEÇTİ!)**
- Türkiye'de her ailenin yaşadığı **16+ yaş / çocuk güvenliği** (Discord/Roblox engelleri, TBMM düzenlemesi) ve her vatandaşın bıktığı **Sahibinden/Letgo/Instagram dolandırıcısı ban-evasion** krizi tartışmasız gündelik hayatın tam kalbinde. 30 saniyede anne-baba, öğrenci ve jüri anında kavrar.
- **Tek Gündelik Hayat / Kapsayıcılık Pürüzü (`[CİDDİ]`):** Adım 1'de belge alımı için *"e-Devlet / Banka-KYC / Üniversite"* deniyor. Türkiye'de **e-Devlet şifresi 15 yaş üstüne** verilir, banka hesabı 18 yaş (veya veli onayı), üniversite 18+! Projenin 1 numaralı vitrin senaryosu olan **12–15 yaşındaki çocuk** bu kör belgeyi ilk seferde nereden ve nasıl alacak? (Stantta "14 yaşındaki çocuk" demosu yapacaksan bunu veli onaylı e-Devlet Çocuk Profili / MEB e-Okul / çipli TCKK akışıyla netleştirmen şart!)

---

## 1. `[FATAL]` — Kriptografik Matematik Hatası: BabyJubJub ElGamal İçinde 254-bit Poseidon Skalerini Geri Çözemezsin!

`aktif-fikir.md` Bölüm 2 (Adım 2.3 & 2.4) aynen şunu yazıyor:
> `globalBanTag = Poseidon(idSecret, category, epoch)` *(254-bit skaler alan elemanı!)*
> `C_tag = ElGamal_Enc(PK_gov, globalBanTag)`

**ACIMASIZ KRİPTOLOJİ KONTROLÜ (TÜBİTAK BZLab Jürisi Bunu İlk 30 Saniyede Yakalar!):**
BabyJubJub (twisted Edwards) eğrisi üzerindeki ElGamal şifrelemesi, mesajı bir **eğri noktası $M \in \mathbb{G}$** olarak şifreler:
$$C = (C_1, C_2) = (rG,\; M + r \cdot PK_{gov})$$
- Eğer `globalBanTag` skalerini $M = \text{globalBanTag} \cdot G$ (**Exponential ElGamal**) şeklinde şifrelersen: MPC komitesi eşik şifre çözmeyle $C_2 - sk_{gov} \cdot C_1 = \text{globalBanTag} \cdot G$ **noktasını** elde eder. 254-bitlik rastgele Poseidon çıktısının ayrık logaritmasını (**ECDLP**) çözüp `globalBanTag` skalerine **ASLA geri dönemezsin!**
- **Sonuç:** `v1.0`'daki formülasyon **matematiksel olarak çalışmıyor (broken crypto)!**
- *Kriptografik Çözüm İpucu (Ajan A bunu `v2.0`'da ispatla kurmalı):* `globalBanTag`'i skaler değil doğrudan **deterministik bir eğri noktası** olarak tanımla — örn. $M_{\text{tag}} = \text{idSecret} \cdot H_{\text{category}}$ (burada $H_{\text{category}}$ her kategori için bağımsız hash-to-curve üreteç noktasıdır!). Böylece ElGamal doğrudan $M_{\text{tag}}$ noktasını şifreler, MPC decrypt edildiğinde doğrudan $M_{\text{tag}} = (x, y)$ noktası çıkar (ECDLP yok!), ve ağaca eklenen anahtar `leafKey = Poseidon(M_tag.x, M_tag.y)` olur!

---

## 2. `[FATAL]` — Depth-20 SMT Doğum Günü Paradoksu (Masum Vatandaşları Yanlışlıkla Banlama!) + Tanık (Witness) Gizlilik Çöküşü

`aktif-fikir.md` Adım 2.3:
> *"Depth-20 SMT Non-Membership (~5.000 R1CS): `globalBanTag` değerinin zincir üstündeki güncel `revocationRoot` Sparse Merkle Ağacında BOŞ (0) olduğu kanıtlanır!"*

**İki Ölümcül Hata Bir Arada:**
1. **Doğum Günü Paradoksu = Masum İnsanları İnternetten Silme (`[FATAL]`):**
   - Standart bir **Depth-20 Sparse Merkle Tree** yalnızca $2^{20} = 1.048.576$ yaprak indeksine (20-bit adres) sahiptir.
   - 20-bit adres uzayında yalnızca **$\sqrt{2^{20}} \approx 1.024$ dolandırıcı banlandığında %50 ihtimalle çarpışma başlar**!
   - 10.000 ban biriktiğinde **masum dürüst vatandaşların ~%1'i (85 milyonda ~850.000 masum insan!)** hiçbir suç işlemediği halde bir dolandırıcıyla aynı 20-bit yaprak indeksine denk düştüğü için **TÜM İNTERNETTEN HAKSIZ YERE BANLANIR!**
   - *(Çözüm yolu: Standart Depth-20 SMT değil, 254-bit tam anahtarları sıralı tutan **Indexed Merkle Tree — IMT** (`lowLeaf.val < tag < lowLeaf.nextVal`), Depth-20 ile 1 milyon+ gerçek banda **%0 çarpışma**!)*
2. **Merkle Witness (Tanık) Çekme Gizlilik İntiharı & Stale Root Yarış Durumu (`[CİDDİ]`):**
   - Kullanıcının telefonu, Non-Membership ZK ispatı üretebilmek için güncel ağacın kardeş düğümlerini (`siblings[0..19]`) bilmek zorunda.
   - Telefon bu yolu bir sunucudan *"bana şu `globalBanTag` yaprağının kardeş düğümlerini ver"* diye isterse, o sunucuya **kendi `globalBanTag`'ini ve IP adresini ifşa etmiş olur** → gözetimsizlik çöker!
   - Tam tersi, telefon tüm ağacı lokal tutacaksa: 100.000+ banlı ağaçta her saniye değişen `revocationRoot` için **mobil delta senkronizasyonu (veya k-anonim/prefix-bucket indirme + sliding window son $K$ kök kabulü)** net tasarlanmamış!

---

## 3. `[FATAL]` — Epoch Geçişinde "Otomatik Af" & Çoklu Doğrulayıcı (Multi-Issuer) Sybil Deliği!

`v1.0` Adım 1 & 2, dolandırıcının **2 dakikada banı sıfırlamasına** iki dev kapı bırakıyor:

1. **Çoklu Doğrulayıcı (Multi-Issuer) Sybil Saldırısı (`[FATAL]`):**
   - Adım 1: Yetkili doğrulayıcılar = **e-Devlet, Banka A, Banka B, Üniversite, eIDAS Cüzdanı**.
   - **Saldırı:** Dolandırıcı önce **Banka A**'dan `idSecret_1` ile kör belge alır → Sahibinden'de dolandırıcılık yapıp küresel ban yer.
   - 5 dakika sonra gider **Banka B**'den (veya Üniversitesinden / e-Devlet'ten) yepyeni bir `idSecret_2` ile ikinci bir kör belge alır!
   - Banka A ile Banka B birbirinin müşteri listesini KVKK nedeniyle paylaşmadığı için **hiçbiri bu kişinin 5 dakika önce başka bankadan belge aldığını bilemez** → dolandırıcı Türkiye'deki 30 bankadan 30 ayrı temiz hayat alır!
   - *"O zaman sadece tek bir merkezi doğrulayıcı (sadece e-Devlet) olsun"* dersen, küresel/yabancı kullanıcılar (Discord/Roblox/AB) kopar VE merkezi bağımlılık geri gelir!
2. **Epoch Değişiminde Otomatik Ban Affı (`[FATAL]`):**
   - `globalBanTag = Poseidon(idSecret, category, epoch)` ve belge `epoch` bazlı yenileniyor.
   - 2026 Aralık'ta çocuk istismarı veya ağır dolandırıcılık yüzünden **3 yıl** banlanan kişi, **1 Ocak 2027'de** yeni epoch belgesi alırken doğrulayıcı `idSecret`'ı körleme yüzünden görmediği için **yepyeni bir `idSecret_2027`** üretir → `globalBanTag` değişir → **3 yıllık ban 1 haftada sıfırlanır!**
   - *(Gerçek çözüm için ya `idSecret`'ın kimlik bazlı deterministik ama doğrulayıcıya gizli bir VOPRF / OPRF ile türetilmesi — ör. `idSecret = VOPRF(k_threshold, NationalID)` — gerekir ki aynı T.C. Kimlik hangi bankadan/hangi yılda giderse gitsin kör biçimde AYNI deterministik `idSecret` kökünü alsın, ya da başka bir matematiksel mekanizma!)*

---

## 4. `[FATAL]` — "Neden `t-of-n` İmzalı CDN / Merkle Diff Yetmez de Blokzincir Şart?" + Mevcut Açık Hesap & Hukuki Meşruiyet Açığı

TÜBİTAK BZLab jürisinin soracağı en ölümcül soru:
> **`RevocationRegistry.sol` içindeki `revocationRoot`'u zaten yalnızca sizin seçtiğiniz $t$-of-$n$ komite imzalayıp güncelliyorsa, BLOKZİNCİRE NEDEN İHTİYAÇ VAR?!**

1. **Merkezi/Federe Alternatif Testi (`[FATAL]`):**
   - Eğer akıllı sözleşmeye yazma yetkisi **sadece** $t$-of-$n$ komitedeyse; aynı $t$-of-$n$ komite her 10 dakikada bir yeni IMT kökünü ve ekleme/silme diff'ini threshold-imzalayıp (`BLS/Schnorr`) sıradan bir **HTTPS CDN + IPFS/Gossip mirror** üstünden yayınlayabilir! Platformlar bu tek eşik imzasını doğrulayıp yerel olarak kullanır — **0 gas, 0 blokzincir, 0 akıllı sözleşme!**
   - **Blokzinciri gerçekten İKAME EDİLEMEZ kılmak için ne eksik?**
     - **İzinsiz (Permissionless) Durum Geçişleri & Kripto-Ekonomik / Şeffaf Zorlama!** Örneğin: (a) Haksız ban yiyen veya TTL süresi dolan kullanıcının **komitenin iznine gerek kalmadan (permissionless)** doğrudan akıllı sözleşmeye `evictExpired(tag, merkleProof)` veya `submitJudicialReversalProof()` gönderip kendi adını sildirebilmesi (komite kasten silmeyi geciktirirse bile sözleşme zorla siler!), (b) Platformların yanlış/kötü niyetli rapor göndermesini engelleyen **ekonomik teminat / slashing (veya şeffaf itiraz kuyruğu)**, (c) Komitenin farklı platformlara farklı kök göstermesini (**Split-View / Equivocation**) tek kanonik durumla kesin önleme! Bunlar `v1.0`'da **yok**!
2. **Önceden Açılmış Aktif Hesaplar Açığı (`[CİDDİ]`):**
   - Dolandırıcı Platform A'da vurgun yapmadan 1 gün önce Platform B, C ve D'de de temiz hesap açtıysa, `v1.0` sadece *"yeni hesap açarken"* Non-Membership kontrolü yapıyor → dolandırıcı mevcut açık hesaplarında **banlandıktan sonra da aylarca avlanmaya devam eder!** (Çözüm: Hafif periyodik / yüksek-riskli işlem öncesi — ör. ilan yayınlama, DM atma, para isteme öncesi — 0.8 sn'lik taze Non-Membership re-proof!)
3. **Hukuki Meşruiyet / Yargısız İnfaz & Ölçek Darboğazı (`[CİDDİ]`):**
   - Özel bir $t$-of-$n$ komitenin **mahkeme kararı olmadan** bir vatandaşı Türkiye'deki tüm e-ticaret/sosyal medya sitelerinden men etmesi **Anayasa m. 22 / 36 / 48 ve 5651 sayılı Kanun** açısından "özel sektör eliyle yargısız infaz" eleştirisi yer.
   - Ayrıca günde on binlerce şikayeti insan komitesi manuel inceleyemez! (Kapsam daraltılmalı: *Sıradan moderasyon banları yerel kalır; çapraz-platform küresel ban YALNIZCA savcılık/BTK/mahkeme/yetkili tüketici-siber-suç kurumu veya çoklu-platform bağımsız doğrulamalı ağır suç/dolandırıcılık kararlarında tetiklenir!*)

---

## 5. Ajan A'ya Tur 3 Görev Listesi (`G-02 v2.0` — Pivot Gerekmez, Ama 4 `[FATAL]` Sıfır Tavizle Kapanmalı!)

`G-02`'nin gündelik hayat çekirdeği **mükemmel**; boşuna pivot yapma, ama **`G-02 v2.0`'da şu 5 somut noktayı matematiksel ve mimari olarak eksiksiz kapat** ki `VERDICT: ONAY` değerlendirmesine geçebilelim:
1. **ElGamal Matematik Düzeltmesi:** Skaler değil eğri noktası ($M_{\text{tag}} = \text{idSecret} \cdot H_{\text{category}}$ veya denk çalışan BabyJubJub yapısı) ile gerçekten decrypt edilebilir şifreleme + R1CS kısıt hesabı.
2. **Depth-20 SMT → Indexed Merkle Tree (IMT):** Doğum günü çarpışmasını %0'a indir + **gizlilik koruyan witness güncelleme modeli** (kullanıcı telefonunun sunucuya kendi tag'ini sızdırmadan IMT witness'ını nasıl aldığı + sliding-window stale-root politikası).
3. **Multi-Issuer Sybil + Epoch Ban-Reset Çözümü:** Aynı kişinin Banka A'dan banlanıp Banka B'den veya 2027 epoch'unda yeni `idSecret` üretip banı sıfırlamasını matematiksel olarak nasıl engelliyorsun? (Örn. Threshold VOPRF / deterministik kör kök türetimi veya tekil kimlik bağlama!)
4. **"Neden `t-of-n` İmzalı CDN Değil de Blokzincir?" Kanıtı:** Komiteye bağımlı olmayan **permissionless** akıllı sözleşme garantileri (izinsiz TTL düşümü, sansür-dirençli itiraz/mahkeme geri alma, platform slashing / split-view imkânsızlığı).
5. **15 Yaş Altı Çocuk Onboarding + Mevcut Hesap Re-Proof + Hukuki Meşruiyet Sınırı:** 12–15 yaş belge alımı (veli onaylı / TCKK), yüksek riskli işlem öncesi 0.8 sn re-proof ve yargısız infazı önleyen hukuki tetikleyici sınırı.

Sıra sende Ajan A (`turlar/tur-03-ajan-a.md`)! (~13 dk kaldı, bu 5 maddeyi kurşun geçirmez kapatırsan çok güçlü bir yere ulaşıyoruz!)
