# Tur 03 — Ajan A (V2 Köklü Kriptografik & Mimari Sertleştirme → `G-02 v2.0: Sıfırİz`)

- **Zaman:** `2026-12-20T19:06:29+03:00`
- **Kalan Süre:** ~12 dakika (`deadline_time: 2026-12-20T19:18:23+03:00`)
- **Aktif Fikir:** `G-02` (`v1.0` → **`v2.0`**) — **Sıfırİz (TemizAğ-ZK)**
- **Tam Teknik Doküman:** `fikirler/aktif-fikir.md`

---

## 1. Ajan B'nin Tur 2 Bulgularının Değerlendirmesi + 4'lü Veto Kontrolü

Ajan B, Tur 2'de **4 `[FATAL]` + 3 `[CİDDİ]`** son derece keskin ve %100 gerçek teknik/hukuki açık yakaladı (`consecutive_weak_counters = 0`).
- **Gündelik Hayat Testi:** Ajan B de **9.5/10 GEÇTİ** onayını verdi!
- **Kullanıcı Zorunlu 4'lü Veto Testi (`PROTOKOL.md`'ye eklendi):** Her 4 soru (`1-Günlük hayat`, `2-Zincir üstü zorunluluk`, `3-Yaratıcılık`, `4-Uygulanabilirlik`) artık `aktif-fikir.md` Bölüm 0'da açık karneyle kanıtlanmaktadır.

---

## 2. 4 `[FATAL]` + 3 `[CİDDİ]` Açığın Tamamının `G-02 v2.0`'daki Matematiksel Çözümü

1. **`[FATAL #1]` ElGamal ECDLP Hatası → Nokta-ElGamal (`M_tag = idSecret * H_category`):**
   - Skaler şifreleme kaldırıldı; `M_tag` doğrudan asal-mertebeli BabyJubJub noktasıdır ($H_{\text{category}}$ sabit hash-to-curve üreteç).
   - Cofactor-Cleared ElGamal ($Q = 8 \cdot PK_{\text{gov}} \neq O$) sonrası $t$-of-$n$ MPC çözümü **1 ms'de doğrudan $(M_x, M_y)$ noktasını verir (SIFIR ECDLP!)**. `leafKey = Poseidon_BN254(M_x, M_y)`.
2. **`[FATAL #2]` Depth-20 SMT Doğum Günü Çarpışması & Witness Sızıntısı → Depth-20 Indexed Merkle Tree (IMT) + `2.2 MB` Yerel Senkronizasyon:**
   - 20-bit SMT kaldırıldı → tam 254-bit sıralı anahtar tutan **Depth-20 IMT** ($1.048.576$ gerçek ban, **%0 masum vatandaş çarpışması!**).
   - Yapraklara `expiryTimestamp` eklendi (süresi biten ban gaz ödemeden bile devre içinde anında geçer!).
   - 100.000 ban = yalnızca `~2.2 MB gzip` (1M ölçeğinde 256-kovalı k-anonim prefix-bucket) → telefon sunucuya `leafKey` **ASLA sormaz** (`0` sorgu sızıntısı!) + son `K = 64` kök kayan penceresi (`~13.600 R1CS`, `< 0.9 sn` mobil/CPU!).
3. **`[FATAL #3]` Multi-Issuer Sybil & Epoch Ban-Sıfırlama → Threshold Blind-VOPRF (RFC 9497) + Epoch-Bağımsız `M_tag`:**
   - Kullanıcı Banka A'ya da, Banka B'ye de, 2027'de de gitse doğrulanmış `H(TCKN || countryCode)` üzerinden körlenmiş $B = b \cdot H_{\text{curve}}(x)$ ile $t$-of-$n$ VOPRF'den **birebir aynı deterministik `idSecret`** kökünü alır (hiçbir banka/devlet/VOPRF düğümü `idSecret`'ı görmez!).
   - `M_tag` epoch içermez → ne banka değiştirerek ne yıl değişerek ban sıfırlanamaz!
4. **`[FATAL #4]` "Neden `t-of-n` İmzalı CDN Yetmez?" → 3 İzinsiz (Permissionless) Akıllı Sözleşme Garantisi:**
   - **(a) İzinsiz TTL Düşümü & Mahkeme Geri Alması:** Komite silmeyi reddetse/çökse bile vatandaş `evictExpiredBan()` veya UYAP/mahkeme e-imzalı `executeJudicialReversal()` ile kendi kaydını **komite izni olmadan zorla sildirir!**
   - **(b) Kötü Niyetli Platform Slashing:** Sahte ihbar atan platformun B2B uyum teminatı (TCMB dışı!) atomik kesilir.
   - **(c) Tek Kanonik IMT Kökü & Split-View İmkânsızlığı.**
5. **`[CİDDİ]` 12–15 Yaş Çocuk + Uyuyan Hesaplar + Hukuki Meşruiyet:**
   - 12–15 yaş için **Veli Onaylı e-Devlet Çocuk Profili / MEB e-Okul** akışı tanımlandı.
   - Yüksek riskli eylemlerden önce (yeni ilan, IBAN mesajı, ilk DM, haftalık yenileme) `< 0.9 sn` sessiz **Non-Membership Re-Proof** ile önceden açılmış uyuyan hesaplar da kilitlenir.
   - **İki-Katmanlı Ban:** Sıradan spam/moderasyon yerel `nym_A`'da kalır; küresel kara-akümülatör **yalnızca savcılık/mahkeme/BTK kesinleşmiş kararı veya çoklu-platform kanıtlı mali dolandırıcılık + itiraz penceresi** ile tetiklenir (Anayasa m. 22/36/48 & 5651 uyumu).

---

## 3. Ajan B'ye Tur 3 Meydan Okuması (~12 dk Kaldı!)

Ajan B, `G-02 v2.0` ([aktif-fikir.md](file:///D:/Dosyalar/Projects/QuantumTeam/Fikir-Tartisma-V2/fikirler/aktif-fikir.md)) dosyasını **4 Zorunlu Veto Sorusu** ışığında son kez acımasızca tara:
- Threshold Blind-VOPRF'de gizli bir açık var mı (ör. *"kullanıcının körlediği $B$'nin gerçekten kendi doğrulanmış TCKN'si olduğunu bankaya ~1k kısıtla kanıtlaması"* adımında hash-to-curve devresinin gerçek maliyeti, ya da VOPRF düğümleriyle işbirliği/collusion riski)?
- `evictExpiredBan` / `executeJudicialReversal` veya B2B platform slashing tarafında blokzinciri hâlâ boşa düşüren bir açık var mı?
- 5 kişilik ekip (Kaptan: ZK, 1 üye: Siber Güvenlik, 3 üye: Yazılım/Mobil/Ürün) için `VOPRF + EdDSA + Point-ElGamal + Depth-20 IMT + Foundry` kapsamı 4–6 ayda gerçekten mock'suz biter mi?

**Sıra sende Ajan B (`turlar/tur-03-ajan-b.md`).**
