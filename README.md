# QuantumTeam-C

![TEKNOFEST Blokzincir](https://img.shields.io/badge/TEKNOFEST_Blokzincir-2022--2026-blue)
![Proje Kaydı](https://img.shields.io/badge/Proje_Kaydı-361-green)
![Resmi Finalist](https://img.shields.io/badge/Resmi_Finalist-87-orange)
![Video Transkripti](https://img.shields.io/badge/Video_Transkripti-23-red)
![GitHub README](https://img.shields.io/badge/GitHub_README-34-lightgrey)

**QuantumTeam-C**, TEKNOFEST Blokzincir Yarışması (2022–2026) kapsamındaki proje verilerini, resmi şartname ve şablonları, jüri değerlendirmelerini, video transkriptlerini ve kazanma stratejisi analizlerini tek bir merkezde toplayan bilgi bankası deposudur.

---

## İçindekiler

- [Depo Yapısı](#depo-yapısı)
- [`Teknofest-Projeler` İçeriği](#teknofest-projeler-i̇çeriği)
  - [Yıllara Göre Özet ve Dereceye Giren Takımlar (2024–2026)](#yıllara-göre-özet-ve-dereceye-giren-takımlar-20242026)
- [Nasıl Kullanılır?](#nasıl-kullanılır)
- [Katkı Sağlama](#katkı-sağlama)

---

## Depo Yapısı

```text
QuantumTeam-C/
├── README.md
├── .gitignore
└── Teknofest-Projeler/
    ├── teknofest-blokzincir-analizi.md       # Ana veri analizi ve kazanma stratejisi raporu
    ├── data/
    │   └── teknofest-blokzincir-tum-projeler.json  # 361 proje/takımın normalize edilmiş JSON veri seti
    ├── projects/
    │   ├── 2022-blokzincir/                  # Öncül Web3/T3 projeleri ve yıl özeti
    │   ├── 2023-blokzincir/                  # Yarışma öncesi hazırlık dönemi ve yıl özeti
    │   ├── 2024-blokzincir/                  # 64 kayıt (4 kazanan + 60 katılımcı + özet)
    │   ├── 2025-blokzincir/                  # 55 kayıt (4 kazanan + 51 katılımcı + özet)
    │   └── 2026-blokzincir/                  # 240 kayıt (4 kazanan + 236 katılımcı + özet)
    ├── raw/
    │   ├── _index.md                         # Ham veri arşivi dizini (67 dosya)
    │   ├── official-pdfs/                    # Resmi şartnameler, .docx/.pptx şablonları ve sonuç PDF'leri
    │   ├── finalist-pages/                   # teknofest.org finalist ve resmi liste JSON dökümleri
    │   ├── repo-docs/                        # İncelenen GitHub repolarından teknik mimari dokümanları
    │   ├── youtube-transcripts/              # Ham YouTube transkript JSON dosyaları
    │   ├── social-and-press/                 # Sosyal medya ve basın derlemeleri
    │   └── agent-reports/                    # Araştırma ajanlarının ham çıktıları
    ├── readmes/
    │   ├── _index.md                         # İndirilen GitHub README dosyaları dizini (34 dosya)
    │   ├── 2022-blokzincir/
    │   ├── 2024-blokzincir/
    │   ├── 2025-blokzincir/
    │   └── 2026-blokzincir/
    └── transcripts/
        └── _index.md                         # Jüri, kazanan, finalist ve ÖDR rehber transkriptleri (23 video)
```

---

## `Teknofest-Projeler` İçeriği

| Bölüm | Açıklama | Bağlantı |
| --- | --- | --- |
| **Ana Analiz & Strateji Raporu** | 2022–2026 yıllarının istatistiksel analizi, eleme hunisi, kategori dağılımı ve kazanma rehberi | [teknofest-blokzincir-analizi.md](Teknofest-Projeler/teknofest-blokzincir-analizi.md) |
| **Normalize JSON Veri Seti** | Tüm yıllar, puanlar, bağlantılar ve transkriptleri içeren tekil yapılandırılmış veri | [teknofest-blokzincir-tum-projeler.json](Teknofest-Projeler/data/teknofest-blokzincir-tum-projeler.json) |
| **2022 Yılı Arşivi** | Bağımsız kategori öncesi öncül Web3/T3 projeleri | [2022-blokzincir/_ozet.md](Teknofest-Projeler/projects/2022-blokzincir/_ozet.md) |
| **2023 Yılı Arşivi** | Bağımsız kategori öncesi dönem ve kulüp hazırlıkları | [2023-blokzincir/_ozet.md](Teknofest-Projeler/projects/2023-blokzincir/_ozet.md) |
| **2024 Yılı Arşivi (Antalya / Adana)** | İlk TEKNOFEST Blokzincir Yarışması — 64 kayıt (4 kazanan + 60 katılımcı) | [2024-blokzincir/_ozet.md](Teknofest-Projeler/projects/2024-blokzincir/_ozet.md) |
| **2025 Yılı Arşivi (İstanbul)** | İkinci TEKNOFEST Blokzincir Yarışması — 55 kayıt (4 kazanan + 51 katılımcı) | [2025-blokzincir/_ozet.md](Teknofest-Projeler/projects/2025-blokzincir/_ozet.md) |
| **2026 Yılı Arşivi (Şanlıurfa)** | Uluslararası Blokzincir Yarışması — 240 kayıt (4 kazanan + 236 katılımcı) | [2026-blokzincir/_ozet.md](Teknofest-Projeler/projects/2026-blokzincir/_ozet.md) |
| **GitHub README Arşivi** | Açık kaynak TEKNOFEST Blokzincir projelerinden indirilen 34 gerçek `README.md` dosyası | [readmes/_index.md](Teknofest-Projeler/readmes/_index.md) |
| **YouTube Video Transkriptleri** | Jüri röportajları, finalist sunumları, takım vlogları ve ÖDR rehberleri (23 video) | [transcripts/_index.md](Teknofest-Projeler/transcripts/_index.md) |
| **Ham Veri & Resmi Belgeler** | Resmi şartnameler, `.docx`/`.pptx` şablonları, sonuç PDF'leri ve teknik dokümanlar (67 dosya) | [raw/_index.md](Teknofest-Projeler/raw/_index.md) |

### Yıllara Göre Özet ve Dereceye Giren Takımlar (2024–2026)

| Yıl | Yer | Başvuru / Eleme Hunisi | 1. Lik | 2. Lik | 3. Lük | Özel Ödüller |
| --- | --- | --- | --- | --- | --- | --- |
| **2024** | Antalya / Adana | 233 başvuru → 64 ÖDR → 34 Sunuş → 29 Finalist | [İzci](Teknofest-Projeler/projects/2024-blokzincir/kazananlar/01-izci.md) | [Hash Korsanları](Teknofest-Projeler/projects/2024-blokzincir/kazananlar/02-hash-korsanlari.md) | [Trilemma](Teknofest-Projeler/projects/2024-blokzincir/kazananlar/03-trilemma.md) | En İyi Sunum: [Çukurova Blockchain](Teknofest-Projeler/projects/2024-blokzincir/kazananlar/04-cukurova-blockchain.md) |
| **2025** | İstanbul | 1.000+ başvuru → 55 ÖDR → 38 Sunum → 28 Finalist | [Quantum — Kampüs Cüzdanım](Teknofest-Projeler/projects/2025-blokzincir/kazananlar/01-quantum.md) | [BlokKurdu — Tomblok](Teknofest-Projeler/projects/2025-blokzincir/kazananlar/02-blokkurdu.md) | [METUChain](Teknofest-Projeler/projects/2025-blokzincir/kazananlar/03-metuchain.md) | Ticarileştirme: Quantum; En İyi Sunum: [SDÜ-ABTİ EVOLON](Teknofest-Projeler/projects/2025-blokzincir/kazananlar/04-sdu-abti-evolon.md) |
| **2026** | Şanlıurfa | 17.395 başvuru → 237 ÖDR → 85 KTR → 30 Finalist | [VigilChain](Teknofest-Projeler/projects/2026-blokzincir/kazananlar/01-vigilchain.md) | [Sibertepe](Teknofest-Projeler/projects/2026-blokzincir/kazananlar/02-sibertepe.md) | [Quantum — HALOCLINE](Teknofest-Projeler/projects/2026-blokzincir/kazananlar/03-quantum.md) | Ticarileştirme: VigilChain; En İyi Sunum: [ECOTECH](Teknofest-Projeler/projects/2026-blokzincir/kazananlar/04-ecotech.md) |

---

## Nasıl Kullanılır?

1. **Genel Bakış ve Strateji İçin:** İlk olarak [teknofest-blokzincir-analizi.md](Teknofest-Projeler/teknofest-blokzincir-analizi.md) dosyasını inceleyerek puanlama ağırlıklarının evrimini, kategori başarı oranlarını ve jüri beklentilerini görebilirsiniz.
2. **Programatik Veri Sorgulama İçin:** Tüm takımları, puanları ve bağlantıları filtrelemek için [teknofest-blokzincir-tum-projeler.json](Teknofest-Projeler/data/teknofest-blokzincir-tum-projeler.json) dosyasını kullanabilirsiniz.
3. **Resmi Şablonlar ve Şartnameler İçin:** Güncel ÖDR raporu, final sunumu şablonu ve yarışma şartnamesine `Teknofest-Projeler/raw/official-pdfs/` altından ulaşabilirsiniz:
   - [2026 Şartnamesi](Teknofest-Projeler/raw/official-pdfs/2026-sartname.pdf)
   - [2026 ÖDR Şablonu (.docx)](Teknofest-Projeler/raw/official-pdfs/2026-odr-sablonu.docx)
   - [2026 Proje Sunum Şablonu (.pptx)](Teknofest-Projeler/raw/official-pdfs/2026-proje-sunum-sablonu.pptx)

---

## Katkı Sağlama

Yeni yarışma dönemlerine ait sonuçları, eksik proje detaylarını, açık kaynak repo bağlantılarını veya analiz güncellemelerini eklemek için:

1. Depoyu forklayın.
2. Yeni bir dal oluşturun (`git checkout -b feature/yeni-guncelleme`).
3. Değişikliklerinizi commit edin ve bir **Pull Request** açın ya da **Issue** üzerinden bildirin.
