--- MESSAGE (line 246) ---
COMPLETED / TASK_COMPLETED

Comprehensive research findings from official TEKNOFEST, T3 Vakfı, T3KYS, and TÜBİTAK/BİLGEM portals for **TEKNOFEST Blokzincir Yarışması (2022–2026)**:

---
## 1. Portal Access & Source Status
- **`https://www.teknofest.org`** (`cdn.teknofest.org`, `cdn.t3kys.com`): Fully accessible. All competition pages (2024–2026), Duyurular (2022–2026), Finalist Takımlar database (`competition=387`), 2026 Teknik Şartnamesi PDF, 2026 Rapor Şablonları, and all 8 official result PDFs (2024 ÖDR, 2024 Proje Sunuş, 2024 Final; 2025 ÖDR, 2025 Proje Sunum, 2025 Final; 2026 ÖDR, 2026 Final) were retrieved and verified.
- **`https://www.t3vakfi.org`**: Accessible (`https://www.t3vakfi.org/tr/`, `https://www.t3vakfi.org/tr/haberler/`). No Blokzincir Yarışması news items found on the main news feed; header "GİRİŞ YAP" links to login-gated `https://www.t3kys.com/tr/accounts/login/?next=/tr/`.
- **`https://www.t3kys.com`**: Login-gated. Public `https://www.t3kys.com/tr/` redirects (HTTP 200) to `https://www.t3kys.com/en/accounts/login/?next=/tr/` (`Log In | T3 KYS`). Only public `cdn.t3kys.com` PDF uploads linked from `teknofest.org` are publicly accessible without login.
- **`https://blokzincir.bilgem.tubitak.gov.tr/`**: Connection failed (`ERR_CONNECTION_RESET`, blank page with `textLen: 0`).
- **`https://bilgem.tubitak.gov.tr/`**: Timed out (`ERR_CONNECTION_TIMED_OUT` / navigation timeout at 15s).
- **`https://www.tubitak.gov.tr/`**: Timed out (30s script timeout).

---
## 2. Launch Confirmation & 2022–2023 Archive Verification
- **2024 Launch Confirmed:** The standalone TEKNOFEST Blokzincir Yarışması launched in **2024**.
  - TEKNOFEST Duyurular (`27.02.2024`, `"Dijital Geleceğin Anahtarı Blok Zincir Yarışması TEKNOFEST’te"`): states *"TEKNOFEST kapsamında TÜBİTAK yürütücülüğünde düzenlenen Blok Zincir Yarışması"*, and the 2024 announcement banner carries the **"YENİ"** badge.
  - **Organizer Attribution:** Official `teknofest.org` pages and announcements for 2024, 2025, and 2026 explicitly confirm **"TÜBİTAK yürütücülüğünde"** (and 2026 template filename includes `TBTK`). However, the specific sub-unit attribution **"TÜBİTAK BİLGEM UEKAE B3LAB"** is **Kamuya açık kayıtlarda doğrulanamadı** directly from `tubitak.gov.tr` / `bilgem.tubitak.gov.tr` / `blokzincir.bilgem.tubitak.gov.tr` because those domains reset/timed out during access.
- **2022–2023 Archives:**
  - `https://www.teknofest.org/tr/sezon/2022` -> `/tr/yarismalar/`: lists 3 archived competitions (`TEKNOFEST Girişim Programı`, `Turizm Teknolojileri Yarışması`, `Karma Sürü Simülasyon Yarışması`); **0** blockchain/fintech competitions or sub-tracks.
  - `https://www.teknofest.org/tr/sezon/2023` -> `/tr/yarismalar/`: lists 3 archived competitions (`TEKNOFEST Girişim Yarışması`, `Turizm Teknolojileri Yarışması`, `Akıllı Ulaşım Yarışması`); **0** blockchain/fintech competitions or sub-tracks.
  - `https://www.teknofest.org/tr/duyurular/?q=Blokzincir&y=2022` and `?q=Blokzincir&y=2023`: **0** announcements (`"Aradığınız kriterlere uygun duyuru bulunmamaktadır."`).
  - `https://www.teknofest.org/tr/yarismalar/finalist-takimlar`: `Blokzincir Yarışması` (`competition=387`) contains **87** finalist records exclusively for **2024 (29)**, **2025 (28)**, and **2026 (30)** — **0** records for 2021, 2022, or 2023. (Note: `Fintech Ideathon Yarışması` and `Finansal Teknolojiler Yarışması` exist as separate competitions in the filter list, unrelated to `Blokzincir Yarışması`).

---
## 3. Sub-Categories Check (Lise vs Üniversite)
- **No Lise vs. Üniversite split in any year (2024, 2025, 2026).**
- In **2024, 2025, and 2026**, Blokzincir Yarışması ran as a **single unified category** (2026 Şartname §3 explicitly specifies *"uluslararası nitelikte"*, open to *"ön lisans, lisans, yüksek lisans, doktora öğrencisi ve/veya mezunu adaylar (mezuniyetlerinden sonra en fazla 3 yıl geçmiş olanlar)"* in teams of 2–5 members excluding 1 advisor max; 2024 & 2025 pages list *"lisans, yüksek lisans, doktora öğrencisi ve/veya mezunu adaylar (mezuniyetlerinden sonra en fazla 3 yıl geçmiş olanlar)"*, 2–5 members).

---
## 4. Year-by-Year Details: Specs, Rubrics, Prizes, URLs & FULL Team Rosters

### YEAR 2024
#### Official URLs
- Archived Competition Page (season `2024`): `https://www.teknofest.org/tr/yarismalar/blokzincir-yarismasi/` (via `https://www.teknofest.org/tr/season/2024`)
- Promo Announcement (`27.02.2024`): `https://www.teknofest.org/tr/duyurular/dijital-gelecegin-anahtari-blok-zincir-yarismasi-teknofestte/`
- ÖDR Results Announcement (`30.04.2024`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-on-degerlendirme-raporu-sonuclari-aciklandi/`
  - ÖDR PDF: `https://cdn.t3kys.com/media/upload/user_form_upload/2024/5/10/LulEIroMMlUhHjCIa9yzszKfxTVh792o.pdf`
- Proje Sunuş Raporu Results Announcement (`15.08.2024`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-proje-sunus-raporu-sonuclari-aciklandi/`
  - Proje Sunuş PDF: `https://cdn.t3kys.com/media/upload/user_form_upload/2024/8/15/2CmXAWt39NnVyVSo4nkNH4CRMM7f6yLH.pdf`
- Final Results Announcement (`20.09.2024`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-final-siralamalari-aciklandi/`
  - Final PDF: `https://cdn.t3kys.com/media/uploads/2024/09/20/2024_Blokzincir_Yar%C4%B1%C5%9Fmas%C4%B1_Final_De%C4%9Ferlendirme_Sonu%C3%A7lar%C4%B1-2024-09-14.pdf`
- Finalist Takımlar URLs (29 teams): `https://www.teknofest.org/tr/yarismalar/finalist-takimlar/5292` through `5320` (filtered via `?competition=387`)

#### Specs, Schedule, Themes, Prizes & Rubrics (2024)
- **Şartname PDF & Rapor Şablonları:** **Kamuya açık kayıtlarda doğrulanamadı** (tabs `#tabs_file858` and `#tabs_file1242` on the 2024 archive page are empty HTML).
- **Exact Stage Point Weights (%):** **Kamuya açık kayıtlarda doğrulanamadı** (4 stages listed: Proje Ön Değerlendirme Raporu, Proje Sunum Raporu, Proje Sunum Aşaması (Çevrim İçi), Final Sunumu).
- **Themes:**
  - `27.02.2024` announcement lists 5 themes: (1) Yüksek Başarımlı ve Ölçeklenebilir DLT Altyapıları, (2) DLT Sistemlerinde Mahremiyet, (3) Dijital Cüzdanlar, (4) Seçilmiş DLT Uygulama Alanları, (5) Web3 Geliştirici ve Topluluk Araçları.
  - Archived `2024` competition page displays 7 themes (adding Blokzincir Kriptolojisi, Blokzincir Güvenliği, and Kripto Varlık Regülasyon Altyapıları, and absorbing Web3 tools into Seçilmiş DLT Uygulama Alanları).
- **Schedule (2024):** Son Başvuru `29.02.2024`; ÖDR Son Teslim `21.03.2024 - 22:00`; ÖDR Sonuç Açıklanması `19.04.2024` (published `30.04.2024`); Proje Sunum Raporu Teslim `26.06.2024 - 17:00`; Özet Proje Sunum Raporu Teslim `30.06.2024 - 17:00`; Çevrim İçi Sunum `22-28.07.2024`; Finalistlerin Açıklanması `05.08.2024` (published `15.08.2024`); Yarışma Finalleri `5-8 Eylül 2024 - Antalya ANFAŞ`; TEKNOFEST Festival `2-6 Ekim 2024 - Adana - Şakirpaşa Havalimanı`.
- **Prizes (2024):** Birinci `100.000 TL`, İkinci `80.000 TL`, Üçüncü `60.000 TL` (total 240.000 TL) + `En İyi Sunum Ödülü` (awarded in Final PDF).

#### 2024 FULL Team Roster — Ön Değerlendirme Raporu (ÖDR) [64 Teams: 47 Passed, 17 Failed]
Format: `SIRA | BAŞVURU ID | TAKIM | TOPLAM PUAN | DURUM`
1 | 1977820 | CHAINGUARD | 76,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
2 | 2187836 | Inspiration Inc. | 75,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
3 | 2077762 | ArticleChain | 73,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
4 | 2193047 | DijiMinds | 72,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
5 | 1740956 | Zincir Gözetim | 72,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
6 | 2204375 | Verita-ZK | 69,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
7 | 2197192 | YAZGİT Feza | 68,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
8 | 1957515 | Creatiny | 67,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
9 | 2042463 | Chain Crafters | 66,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
10 | 2205498 | EruChain Team | 66,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
11 | 2205455 | Bakırchain | 66,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
12 | 1997724 | Hash Korsanları | 65,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
13 | 2195101 | Asic Web3 | 64,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
14 | 2006868 | Çukurova Blockchain | 63,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
15 | 1292450 | KLY Network | 60,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
16 | 1468434 | robATA-M | 59,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
17 | 1994748 | Reality2You Blokzincir | 59,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
18 | 2168331 | Developer Community | 59,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
19 | 2025775 | SolvayFest | 58,60 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
20 | 2142958 | WEAR | 57,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
21 | 1842528 | EduBlock | 56,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
22 | 1934161 | Buta Chain | 56,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
23 | 1968543 | MedicineChain | 55,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
24 | 1457958 | Green Scan | 55,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
25 | 2174595 | CLYSOFT | 55,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
26 | 1961932 | İzci | 55,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
27 | 2205377 | CubSec | 55,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
28 | 2205533 | Sakarya Blok Zincir | 54,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
29 | 2032245 | THE GROUPCHAIN | 53,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
30 | 2176817 | KTUN Firmo | 53,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
31 | 1902856 | Bloksoft | 52,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
32 | 1945353 | InnovateX | 52,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
33 | 2202180 | CryptoFile | 51,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
34 | 2191231 | SelcukChain | 50,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
35 | 2176603 | NFT ART | 49,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
36 | 2199628 | Blocktech | 49,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
37 | 1290286 | Saymatik | 49,40 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
38 | 2026920 | TAU Blockchain | 49,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
39 | 2161904 | Red Lotus | 48,80 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
40 | 2205489 | Zincirsiz Blok | 48,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
41 | 2120478 | MATKİM | 48,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
42 | 2204784 | Paymonia | 47,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
43 | 2139628 | StarChain | 46,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
44 | 2198382 | SauBlockchain | 46,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
45 | 1832061 | Trilemma | 45,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
46 | 1976160 | zaimchain | 45,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
47 | 2177512 | MOBİ | 45,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
48 | 2008957 | Ulublock | 44,40 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
49 | 1402882 | Blockteam | 43,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
50 | 2074648 | Dietmate | 41,20 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
51 | 1600495 | BitEngineers | 38,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
52 | 2139883 | volvero | 37,60 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
53 | 1959462 | Elmas blok | 33,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
54 | 2205236 | Real Wind | 32,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
55 | 2181519 | ArfDAO | 31,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
56 | 2177698 | KARAMANOĞLU MEHMETBEY ÜNİVERSİTESİ WEP.3TÜZE | 31,25 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
57 | 1302151 | School Team | 27,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
58 | 2167774 | DatAvengers | 26,75 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
59 | 1996129 | W- ALL ET | 25,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
60 | 1608496 | NOTRINO | 25,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
61 | 2071068 | Blockchain ve Gelecek | 22,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
62 | 1998049 | HYPE CHAİN | 11,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
63 | 2020310 | Bozok Blok Öncüleri | 0,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.
64 | 2140986 | V.D.İ. ANKARA MEB | 0,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanamamıştır.

#### 2024 FULL Team Roster — Proje Sunuş Raporu Aşaması [34 Teams: 30 Passed, 4 Failed]
Format: `SIRA | BAŞVURU ID | TAKIM ADI | TOPLAM PUAN | DURUM`
1 | 2197192 | YAZGİT Feza | 87,40 | Final Aşamasına Geçmeye Hak Kazanmıştır.
2 | 2177512 | MOBİ | 84,92 | Final Aşamasına Geçmeye Hak Kazanmıştır.
3 | 2077762 | ArticleChain | 81,14 | Final Aşamasına Geçmeye Hak Kazanmıştır.
4 | 2032245 | THE GROUPCHAIN | 79,64 | Final Aşamasına Geçmeye Hak Kazanmıştır.
5 | 2142958 | WEAR | 76,80 | Final Aşamasına Geçmeye Hak Kazanmıştır.
6 | 1832061 | Trilemma | 76,30 | Final Aşamasına Geçmeye Hak Kazanmıştır.
7 | 1292450 | KLY Network | 75,35 | Final Aşamasına Geçmeye Hak Kazanmıştır.
8 | 2176817 | KTUN Firmo | 74,78 | Final Aşamasına Geçmeye Hak Kazanmıştır.
9 | 2199628 | Blocktech | 74,35 | Final Aşamasına Geçmeye Hak Kazanmıştır.
10 | 2195101 | Asic Web3 | 74,30 | Final Aşamasına Geçmeye Hak Kazanmıştır.
11 | 2205533 | Sakarya Blok Zincir | 74,01 | Final Aşamasına Geçmeye Hak Kazanmıştır.
12 | 1994748 | Reality2You Blokzincir | 73,40 | Final Aşamasına Geçmeye Hak Kazanmıştır.
13 | 1968543 | MedicineChain | 71,05 | Final Aşamasına Geçmeye Hak Kazanmıştır.
14 | 2187836 | Inspiration Inc. | 70,70 | Final Aşamasına Geçmeye Hak Kazanmıştır.
15 | 2026920 | TAU Blockchain | 69,83 | Final Aşamasına Geçmeye Hak Kazanmıştır.
16 | 1997724 | Hash Korsanları | 69,59 | Final Aşamasına Geçmeye Hak Kazanmıştır.
17 | 2168331 | Developer Community | 69,45 | Final Aşamasına Geçmeye Hak Kazanmıştır.
18 | 1945353 | InnovateX | 67,88 | Final Aşamasına Geçmeye Hak Kazanmıştır.
19 | 1468434 | robATA-M | 67,82 | Final Aşamasına Geçmeye Hak Kazanmıştır.
20 | 2006868 | Çukurova Blockchain | 67,60 | Final Aşamasına Geçmeye Hak Kazanmıştır.
21 | 1902856 | Bloksoft | 67,50 | Final Aşamasına Geçmeye Hak Kazanmıştır.
22 | 2025775 | SolvayFest | 65,34 | Final Aşamasına Geçmeye Hak Kazanmıştır.
23 | 1740956 | Zincir Gözetim | 64,52 | Final Aşamasına Geçmeye Hak Kazanmıştır.
24 | 2204784 | Paymonia | 64,42 | Final Aşamasına Geçmeye Hak Kazanmıştır.
25 | 1961932 | İzci | 62,30 | Final Aşamasına Geçmeye Hak Kazanmıştır.
26 | 1842528 | EduBlock | 58,47 | Final Aşamasına Geçmeye Hak Kazanmıştır. *(Note: did not appear in 29-team Final rankings)*
27 | 2193047 | DijiMinds | 57,53 | Final Aşamasına Geçmeye Hak Kazanmıştır.
28 | 2205498 | EruChain Team | 57,15 | Final Aşamasına Geçmeye Hak Kazanmıştır.
29 | 2198382 | SauBlockchain | 55,75 | Final Aşamasına Geçmeye Hak Kazanmıştır.
30 | 1977820 | CHAINGUARD | 55,66 | Final Aşamasına Geçmeye Hak Kazanmıştır.
31 | 1957515 | Creatiny | 52,00 | Final Aşamasına Geçmeye Hak Kazanmamıştır.
32 | 1290286 | Saymatik | 50,84 | Final Aşamasına Geçmeye Hak Kazanmamıştır.
33 | 2176603 | NFT ART | 48,50 | Final Aşamasına Geçmeye Hak Kazanmamıştır.
34 | 1934161 | Buta Chain | 36,78 | Final Aşamasına Geçmeye Hak Kazanmamıştır.

#### 2024 FULL Team Roster — Final Aşaması Sıralaması [29 Teams]
Format: `SIRA | BAŞVURU ID | TAKIM ADI | NİHAİ TOPLAM PUAN | TAKIM İL | TAKIM OKULU | ÖDÜLLER`
1 | 1961932 | İzci | 80,58 | ELAZIĞ | FIRAT ÜNİVERSİTESİ | BİRİNCİLİK ÖDÜLÜ
2 | 1997724 | Hash Korsanları | 78,53 | ANKARA | ORTA DOĞU TEKNİK ÜNİVERSİTESİ | İKİNCİLİK ÖDÜLÜ
3 | 1832061 | Trilemma | 74,89 | İSTANBUL | KARABÜK ÜNİVERSİTESİ | ÜÇÜNCÜLÜK ÖDÜLÜ
4 | 2026920 | TAU Blockchain | 74,74 | İSTANBUL | TÜRK-ALMAN ÜNİVERSİTESİ | -
5 | 2025775 | SolvayFest | 71,20 | ADANA | ÇUKUROVA ÜNİVERSİTESİ | -
6 | 2197192 | YAZGİT Feza | 70,77 | KONYA | KONYA TEKNİK ÜNİVERSİTESİ | -
7 | 2142958 | WEAR | 69,01 | KASTAMONU | KASTAMONU ÜNİVERSİTESİ | -
8 | 1292450 | KLY Network | 67,93 | KONYA | GAZİ ÜNİVERSİTESİ | -
9 | 2205533 | Sakarya Blok Zincir | 66,87 | SAKARYA | SAKARYA ÜNİVERSİTESİ | -
10 | 2006868 | Çukurova Blockchain | 64,95 | ADANA | ÇUKUROVA ÜNİVERSİTESİ | En İyi Sunum Ödülü
11 | 2187836 | Inspiration Inc. | 64,02 | BALIKESİR | BANDIRMA ONYEDİ EYLÜL ÜNİVERSİTESİ | -
12 | 2204784 | Paymonia | 63,69 | KAYSERİ | GAZİ ÜNİVERSİTESİ | -
13 | 2195101 | Asic Web3 | 62,93 | ISPARTA | GÜMÜŞHANE ÜNİVERSİTESİ | -
14 | 2199628 | Blocktech | 62,56 | MUĞLA | MUĞLA SITKI KOÇMAN ÜNİVERSİTESİ | -
15 | 2077762 | ArticleChain | 61,57 | ANKARA | ANKARA ÜNİVERSİTESİ | -
16 | 1740956 | Zincir Gözetim | 61,43 | İZMİR | EGE ÜNİVERSİTESİ | -
17 | 1945353 | InnovateX | 61,15 | ISPARTA | SÜLEYMAN DEMİREL ÜNİVERSİTESİ | -
18 | 1977820 | CHAINGUARD | 60,74 | İZMİR | İZMİR EKONOMİ ÜNİVERSİTESİ | -
19 | 2032245 | THE GROUPCHAIN | 59,85 | ÇANKIRI | ÇANKIRI KARATEKİN ÜNİVERSİTESİ | -
20 | 1994748 | Reality2You Blokzincir | 59,78 | İSTANBUL | YALOVA ÜNİVERSİTESİ | -
21 | 2168331 | Developer Community | 59,77 | İSTANBUL | GEBZE TEKNİK ÜNİVERSİTESİ | -
22 | 1968543 | MedicineChain | 59,70 | SAMSUN | ONDOKUZ MAYIS ÜNİVERSİTESİ | -
23 | 2177512 | MOBİ | 58,05 | KASTAMONU | KASTAMONU ÜNİVERSİTESİ | -
24 | 2198382 | SauBlockchain | 57,08 | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | -
25 | 1902856 | Bloksoft | 56,51 | KOCAELİ | KOCAELİ ÜNİVERSİTESİ | -
26 | 2205498 | EruChain Team | 55,34 | KAYSERİ | ERCİYES ÜNİVERSİTESİ | -
27 | 2193047 | DijiMinds | 55,26 | ANKARA | GAZİ ÜNİVERSİTESİ | -
28 | 2176817 | KTUN Firmo | 53,74 | KONYA | KONYA TEKNİK ÜNİVERSİTESİ | -
29 | 1468434 | robATA-M | 49,50 | SAMSUN | FIRAT ÜNİVERSİTESİ | -

*(2024 Finalist Takımlar detail pages: `/tr/yarismalar/finalist-takimlar/5292` ArticleChain through `5320` Zincir Gözetim).*

---
### YEAR 2025
#### Official URLs
- Archived Competition Page (season `2025`): `https://www.teknofest.org/tr/yarismalar/blokzincir-yarismasi/` (via `https://www.teknofest.org/tr/season/2025`)
- Promo Announcement (`14.02.2025`): `https://www.teknofest.org/tr/duyurular/blokzincir-teknolojisinde-sinirlari-zorlama-zamani-teknofestin-heyecan-verici-yarismasi-icin-basvurular-devam-ediyor/`
- ÖDR Results Announcement (`16.05.2025`): `https://www.teknofest.org/tr/duyurular/teknofest-2025-blokzincir-yarismasi-on-degerlendirme-raporu-sonuclari-aciklandi/`
  - ÖDR PDF: `https://cdn.t3kys.com/media/uploads/2025/05/16/CVYy1JXoqc9wPwbY5nRZKnkBL3y7kjVX.pdf`
- Proje Sunum Results Announcement (`19.08.2025`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-proje-sunum-asamasi-sonuclari-aciklandi/`
  - Proje Sunum PDF: `https://cdn.t3kys.com/media/uploads/2025/08/19/vkaCdrplvrwn0bS7bTw2codUYa64XRtO.pdf`
- Final Results Announcement (`14.10.2025`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-final-asamasi-sonuclari-aciklandi/`
  - Final PDF: `https://cdn.t3kys.com/media/uploads/2025/10/11/IlMTvOqRxyJAUKUj6eMeYUgdbL1JPRMG.pdf`
- Google Group (listed on 2025 page): `https://groups.google.com/g/2024-blok-zncr-yarimasi`
- Finalist Takımlar URLs (28 teams): `https://www.teknofest.org/tr/yarismalar/finalist-takimlar/7799` through `7826`

#### Specs, Schedule, Themes, Prizes & Rubrics (2025)
- **Şartname PDF & Rapor Şablonları:** **Kamuya açık kayıtlarda doğrulanamadı** (tabs `#tabs_file2348` and `#tabs_file3156` on the 2025 archive page are empty HTML).
- **Exact Stage Point Weights (%):** **Kamuya açık kayıtlarda doğrulanamadı** (4 stages listed: Proje Ön Değerlendirme Raporu, Proje Sunum Raporu, Proje Sunum Aşaması (Çevrim İçi), Final Sunumu).
- **Themes:** 7 core themes on competition page (same as 2026); `14.02.2025` promo lists DLT Sistemlerinde Mahremiyet, Dijital Cüzdanlar, Blokzincir Kriptolojisi, Blokzincir Güvenliği, Kripto Varlık Regülasyon Uygulama Altyapıları, Seçilmiş DLT Uygulama Alanları, Orijin Takibi, Merkeziyetsiz Finans (DeFi), Tokenizasyon ve Web3 Yönetişim, Geliştirici ve Topluluk Araçları.
- **Schedule (2025):** Son Başvuru `01.03.2025`; ÖDR Son Teslim `21.03.2025-17:00`; ÖDR Sonuçları `25.04.2025` (published `16.05.2025`); Proje Sunum Raporu Teslim `01.07.2025-17:00`; Özet Proje Sunum Raporu Teslim `11.07.2025`; Proje Sunum Aşaması (Çevrim İçi) `04.08-07.08.2025`; Finalistlerin Açıklanması `11.08.2025` (published `19.08.2025`); Yarışma Finalleri `Ağustos-Eylül 2025`; TEKNOFEST İstanbul `Eylül 2025`.
- **Prizes (2025):** Birinci `120.000 ₺`, İkinci `100.000 ₺`, Üçüncü `90.000 ₺` + `Ticarileştirme Potansiyeli Ödülü` & `En İyi Sunum Ödülü` (awarded in Final PDF).

#### 2025 FULL Team Roster — Ön Değerlendirme Raporu (ÖDR) [55 Passed Teams Published; Eliminated Teams Not Published]
Format: `SIRA | BAŞVURU ID | TAKIM ADI | TOPLAM PUAN | DURUM`
1 | 3485013 | SauBlockchain | 91,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
2 | 3233020 | OnayNet | 89,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
3 | 3183141 | ArfDEV | 82,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
4 | 3607343 | Altaylar'dan Tuna'ya | 81,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
5 | 3614435 | METUChain | 80,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
6 | 3153609 | ColdLedger | 79,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
7 | 3326793 | BlokKurdu | 79,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
8 | 3118169 | Quantum | 78,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
9 | 3416774 | Fırat Blockchain | 78,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
10 | 3472055 | UDİ | 78,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
11 | 3619044 | Kapsül Flowpass | 76,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
12 | 3410487 | QChainX | 76,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
13 | 3489870 | HealthChainDS | 74,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
14 | 3629141 | MedBit | 74,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
15 | 3269732 | Chainfinity | 73,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
16 | 3497213 | Asic | 73,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
17 | 3626283 | BanüChain | 71,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
18 | 3458525 | MORVE | 71,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
19 | 3629413 | ChainNova | 70,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
20 | 3629237 | HZMB | 70,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
21 | 3625269 | MERGEN | 69,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
22 | 3482902 | GeMi | 67,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
23 | 3620621 | ARI BLOK | 67,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
24 | 3275345 | Tomris | 66,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
25 | 3624587 | TeknoDestek | 66,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
26 | 3308988 | Fabrikam | 65,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
27 | 3453997 | SDÜ-ABTİ EVOLON | 65,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
28 | 3313199 | BlockNova | 64,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
29 | 3598290 | İstiklal Blokzincir Uygulaması Takımı | 64,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
30 | 3611878 | Antalya Blockchain Topluluğu | 64,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
31 | 3623165 | BlockLabs | 64,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
32 | 3475743 | EvoGenius | 63,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
33 | 3483111 | wired | 61,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
34 | 3458444 | grit | 61,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
35 | 3371625 | DevelopChain | 60,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
36 | 3468926 | CreatorsVerse | 59,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
37 | 3468034 | AcademicChain | 59,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
38 | 3626642 | AGITPRO-J | 59,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
39 | 3629804 | Digistory | 58,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
40 | 3623368 | AeroChain | 57,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
41 | 3255411 | HomeChain | 55,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
42 | 3149876 | Asimetri | 55,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
43 | 3199979 | T1 Developer Community | 54,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
44 | 3624858 | Selcukchain 2. Team | 53,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
45 | 3227342 | CoinMinters | 51,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
46 | 3602414 | KAF Studios | 51,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
47 | 3629649 | SEPYA LABS | 51,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
48 | 3614284 | Smart Chain | 50,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
49 | 3468265 | PharmaChain Sakarya | 49,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
50 | 3627063 | GENESIS | 49,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
51 | 3403617 | ChainLance | 48,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
52 | 3606516 | TrustKey | 46,33 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
53 | 3391944 | Astro Tech | 45,67 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
54 | 3473670 | IZTECH CHAIN | 45,50 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.
55 | 3612869 | GIANTS | 45,00 | Proje Sunum Raporu Aşamasına Geçmeye Hak Kazanmıştır.

#### 2025 FULL Team Roster — Proje Sunum Aşaması [38 Teams: 28 Passed, 10 Failed]
Format: `SIRA | ID | TAKIM ADI | ÜLKE | ŞEHİR | TOPLAM PUAN | DURUM`
1 | 3485013 | SauBlockchain | TÜRKİYE | SAKARYA | 84,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
2 | 3326793 | BlokKurdu | TÜRKİYE | KOCAELİ | 83,40 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
3 | 3483111 | wired | TÜRKİYE | ANKARA | 83,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
4 | 3255411 | HomeChain | TÜRKİYE | SAMSUN | 79,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
5 | 3183141 | ArfDEV | TÜRKİYE | KAYSERİ | 78,75 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
6 | 3473670 | IZTECH CHAIN | TÜRKİYE | İZMİR | 77,60 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
7 | 3458444 | grit | KUZEY KIBRIS TÜRK CUMHURİYETİ | LEFKE | 77,60 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
8 | 3489870 | HealthChainDS | TÜRKİYE | İSTANBUL | 76,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
9 | 3475743 | EvoGenius | TÜRKİYE | KIRKLARELİ | 75,40 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
10 | 3118169 | Quantum | TÜRKİYE | KAYSERİ | 74,90 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
11 | 3623165 | BlockLabs | TÜRKİYE | SAKARYA | 73,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
12 | 3614435 | METUChain | TÜRKİYE | ANKARA | 73,20 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
13 | 3623368 | AeroChain | TÜRKİYE | YALOVA | 72,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
14 | 3453997 | SDÜ-ABTİ EVOLON | TÜRKİYE | ISPARTA | 71,75 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
15 | 3468926 | CreatorsVerse | TÜRKİYE | SAKARYA | 71,50 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
16 | 3629804 | Digistory | TÜRKİYE | SAKARYA | 71,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
17 | 3153609 | ColdLedger | TÜRKİYE | BURDUR | 71,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
18 | 3472055 | UDİ | TÜRKİYE | SAKARYA | 69,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
19 | 3607343 | Altaylar'dan Tuna'ya | TÜRKİYE | ELAZIĞ | 68,80 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
20 | 3416774 | Fırat Blockchain | TÜRKİYE | ELAZIĞ | 68,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
21 | 3625269 | MERGEN | TÜRKİYE | KOCAELİ | 67,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
22 | 3619044 | Kapsül Flowpass | TÜRKİYE | KONYA | 66,75 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
23 | 3629141 | MedBit | TÜRKİYE | BALIKESİR | 65,10 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
24 | 3233020 | OnayNet | TÜRKİYE | MALATYA | 65,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
25 | 3410487 | QChainX | TÜRKİYE | MARDİN | 64,25 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
26 | 3497213 | Asic | TÜRKİYE | ISPARTA | 63,15 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
27 | 3308988 | İtimad | TÜRKİYE | SAKARYA | 63,00 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
28 | 3626283 | BanüChain | TÜRKİYE | BALIKESİR | 62,20 | Proje Sunum Aşaması Başarılı/ Finalist Durumu
29 | 3629237 | HZMB | TÜRKİYE | SAKARYA | 61,00 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
30 | 3458525 | MORVE | TÜRKİYE | EDİRNE | 54,00 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
31 | 3482902 | GeMi | TÜRKİYE | KASTAMONU | 50,00 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
32 | 3403617 | ChainLance | TÜRKİYE | İSTANBUL | 44,00 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
33 | 3371625 | DevelopChain | TÜRKİYE | BURDUR | 43,25 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
34 | 3468034 | AcademicChain | TÜRKİYE | SAKARYA | 43,00 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
35 | 3468265 | PharmaChain Sakarya | TÜRKİYE | SAKARYA | 34,20 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
36 | 3606516 | TrustKey | TÜRKİYE | İSTANBUL | 33,20 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
37 | 3391944 | Astro Tech | PAKİSTAN | LAHORE | 31,50 | Proje Sunum Aşaması Başarısız / Elenenler Durumu
38 | 3602414 | KAF Studios | TÜRKİYE | BALIKESİR | 8,20 | Proje Sunum Aşaması Başarısız / Elenenler Durumu

#### 2025 FULL Team Roster — Final Sıralamaları [28 Teams]
Format: `SAYI | BAŞVURU ID | TAKIM ADI | ÜLKE | ŞEHİR | TAKIM OKUL | TOPLAM PUAN | ÖDÜLLER`
1 | 3118169 | Quantum | TÜRKİYE | KAYSERİ | ERCİYES ÜNİVERSİTESİ | 78,38 | BİRİNCİ / Ticarileştirme Potansiyeli Ödülü
2 | 3326793 | BlokKurdu | TÜRKİYE | KOCAELİ | GEBZE TEKNİK ÜNİVERSİTESİ | 76,84 | İKİNCİ
3 | 3614435 | METUChain | TÜRKİYE | ANKARA | ORTA DOĞU TEKNİK ÜNİVERSİTESİ | 75,51 | ÜÇÜNCÜ
4 | 3453997 | SDÜ-ABTİ EVOLON | TÜRKİYE | ISPARTA | SÜLEYMAN DEMİREL ÜNİVERSİTESİ | 73,41 | En İyi Sunum Ödülü
5 | 3483111 | wired | TÜRKİYE | ANKARA | OSTİM TEKNİK ÜNİVERSİTESİ | 73,22 | -
6 | 3416774 | Fırat Blockchain | TÜRKİYE | ELAZIĞ | FIRAT ÜNİVERSİTESİ | 71,42 | -
7 | 3475743 | EvoGenius | TÜRKİYE | KIRKLARELİ | KIRKLARELİ ÜNİVERSİTESİ | 70,73 | -
8 | 3458444 | grit | KUZEY KIBRIS TÜRK CUMHURİYETİ | LEFKE | LEFKE AVRUPA ÜNİVERSİTESİ | 70,13 | -
9 | 3485013 | SauBlockchain | TÜRKİYE | SAKARYA | SAKARYA ÜNİVERSİTESİ | 68,49 | -
10 | 3255411 | HomeChain | TÜRKİYE | SAMSUN | ONDOKUZ MAYIS ÜNİVERSİTESİ | 67,79 | -
11 | 3629804 | Digistory | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 67,74 | -
12 | 3153609 | ColdLedger | TÜRKİYE | BURDUR | BURDUR MEHMET AKİF ERSOY ÜNİVERSİTESİ | 66,67 | -
13 | 3489870 | HealthChainDS | TÜRKİYE | İSTANBUL | KOÇ ÜNİVERSİTESİ | 65,62 | -
14 | 3183141 | ArfDEV | TÜRKİYE | KAYSERİ | ABDULLAH GÜL ÜNİVERSİTESİ | 65,01 | -
15 | 3619044 | Kapsül Flowpass | TÜRKİYE | KONYA | KTO KARATAY ÜNİVERSİTESİ | 64,98 | -
16 | 3629141 | MedBit | TÜRKİYE | BALIKESİR | BANDIRMA ONYEDİ EYLÜL ÜNİVERSİTESİ | 62,91 | -
17 | 3473670 | IZTECH CHAIN | TÜRKİYE | İZMİR | İZMİR YÜKSEK TEKNOLOJİ ENSTİTÜSÜ | 61,94 | -
18 | 3497213 | Asic | TÜRKİYE | ISPARTA | SÜLEYMAN DEMİREL ÜNİVERSİTESİ | 58,65 | -
19 | 3626283 | BanüChain | TÜRKİYE | BALIKESİR | BANDIRMA ONYEDİ EYLÜL ÜNİVERSİTESİ | 58,27 | -
20 | 3607343 | Altaylar'dan Tuna'ya | TÜRKİYE | ELAZIĞ | FIRAT ÜNİVERSİTESİ | 58,15 | -
21 | 3233020 | OnayNet | TÜRKİYE | MALATYA | İNÖNÜ ÜNİVERSİTESİ | 57,05 | -
22 | 3623165 | BlockLabs | TÜRKİYE | SAKARYA | SAKARYA ÜNİVERSİTESİ | 56,70 | -
23 | 3625269 | MERGEN | TÜRKİYE | KOCAELİ | KARABÜK ÜNİVERSİTESİ | 56,49 | -
24 | 3472055 | UDİ | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 55,27 | -
25 | 3623368 | AeroChain | TÜRKİYE | YALOVA | YALOVA ÜNİVERSİTESİ | 51,95 | -
26 | 3410487 | QChainX | TÜRKİYE | MARDİN | İSTANBUL ÜNİVERSİTESİ | 51,42 | -
27 | 3308988 | İtimad | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 48,85 | -
28 | 3468926 | CreatorsVerse | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 44,66 | -

*(2025 Finalist Takımlar detail pages: `/tr/yarismalar/finalist-takimlar/7799` AeroChain through `7826` wired).*

---
### YEAR 2026
#### Official URLs
- Competition Page (2026): `https://www.teknofest.org/tr/yarismalar/blokzincir-yarismasi/` (EN: `https://www.teknofest.org/en/competitions/blockchain-competition/`)
- Teknik Şartnamesi PDF (V1 `02.01.2026`, V1.1 `20.02.2026`): `https://cdn.teknofest.org/media/upload/userFormUpload/2026_BLOKZ%C4%B0NC%C4%B0R_YARI%C5%9EMASI_%C5%9EARTNAMES%C4%B0_TR.20_02_rBh8h.pdf`
- Rapor Şablonları:
  - ÖDR Şablonu (`.docx`): `https://cdn.teknofest.org/media/upload/userFormUpload/BlokzincirYar%C4%B1%C5%9Fmas%C4%B12026%C3%96DR%C5%9Eablonu.TR_EX2RH.docx`
  - Proje Sunum Raporu Şablonu (`.pptx`): `https://cdn.teknofest.org/media/upload/userFormUpload/2026-Blokzincir_Yar%C4%B1%C5%9Fmas%C4%B1_TR_TBTK_41E8U.pptx`
- Google Group: `https://groups.google.com/g/2026-blok-zncr-yarimasi`
- Promo Announcement (`17.02.2026`): `https://www.teknofest.org/tr/duyurular/dijital-guvenin-temeli-blokzincir-yarismasi/`
- ÖDR Results Announcement (`05.05.2026`): `https://www.teknofest.org/tr/duyurular/teknofest-blokzincir-yarismasi-on-degerlendirme-raporu-sonuclari-aciklandi/`
  - ÖDR PDF: `https://cdn.t3kys.com/media/uploads/2026/05/05/iZyVmTetFnEsPoKfPdRfd8PzSc11WEKd.pdf` (linked as `http://cdn.t3kys.com/...`)
- Proje Sunum Raporu / Çevrim İçi Sunum Results: **Kamuya açık kayıtlarda doğrulanamadı** (no public announcement or PDF published on `teknofest.org/tr/duyurular/`).
- Final Results Announcement (`03.10.2026`): `https://www.teknofest.org/tr/duyurular/blokzincir-yarismasi-final-siralamalari-aciklandi-2/`
  - Final PDF: `https://cdn.t3kys.com/media/uploads/2026/10/03/J9dDTN3tvntK3f2U52yLs1A93GnUwgOH.pdf`
- Finalist Takımlar URLs (30 teams): `https://www.teknofest.org/tr/yarismalar/finalist-takimlar/9913` through `9942` (each detail page includes university, member names, and team description; e.g., `9942` Zero-K).

#### Specs, Schedule, Themes, Scoring & Prizes (2026 Teknik Şartnamesi V1.1)
- **Eligibility:** International competition; teams of 2–5 members (excluding advisor, max 1 advisor) from any field: ön lisans, lisans, yüksek lisans, doktora students and/or graduates (max 3 years post-graduation). All process management via KYS; member changes allowed until Proje Sunum deadline; objections via KYS within 48 hours of result announcement (`iletisim@teknofest.org` for higher appeals); travel/accommodation support capped at max 3 people per finalist team (including advisor).
- **7 Themes & Sub-Topics:**
  1. *Yüksek Başarımlı ve Ölçeklenebilir DLT Altyapıları* (high-perf DLT architectures, state channels/sidechain/rollup/sharding, interoperability, on-chain/off-chain double-spend prevention, high-perf consensus)
  2. *DLT Sistemlerinde Mahremiyet* (privacy protocols/building blocks for dApps/digital assets/DLT, decentralized storage privacy e.g. IPFS/Filecoin)
  3. *Dijital Cüzdanlar* (hybrid identity+asset wallets, strengthened wallets, hardware wallets, MPC capabilities, custody, backup/recovery, cold storage/multisig)
  4. *Blokzincir Kriptolojisi* (ZKP fast/low-cost privacy, post-quantum protocols, MPC+ZKP, homomorphic encryption on-chain computation, innovative commitment protocols, energy/perf optimization of hash functions)
  5. *Blokzincir Güvenliği* (automated smart contract security analysis & bug detection, DLT network-layer vulnerability analysis, DLT protocol-level attack resilience)
  6. *Kripto Varlık Regülasyon Uygulama Altyapıları* (Proof of Reserve, blockchain analytics, crypto-asset crime analysis/tracing, Travel Rule infrastructure)
  7. *Seçilmiş DLT Uygulama Alanları*: Merkeziyetsiz dijital kimlik yönetim sistemleri; Orijin Takibi (food/valuable assets, anti-counterfeit, AI/big data on on-chain data); Merkeziyetsiz Finans (DeFi); Tokenizasyon (security, cross-chain, NFT cost/speed/metadata); Web3 Yönetişim, Geliştirici ve Topluluk Araçları (DAO design/ops, IDEs, test automation, compilers, simulators).
- **4 Stages & Exact Scoring Rubric (Tablo 3):**
  1. `Proje Ön Değerlendirme Raporu` — **%10**
  2. `Proje Sunum Raporu` — **%15** (source code also inspected by referees if available)
  3. `Özet Proje Sunum Puanlaması (Çevrim İçi)` — **%15**
  4. `Final Sunum Puanlaması` — **%60**
- **5 Evaluation Pillars (§6):** Katma değer ve yenilikçilik; Teknoloji kullanımı; Uygulanabilirlik; Yaygın etki; Sürdürülebilirlik.
- **Schedule (2026, Tablo 2):** Son Başvuru `28.02.2026` (20.02.2026 in 17.02.2026 promo & V1.1 cover, updated to `28.02.2026` on page & Tablo 2); ÖDR Son Teslim `27.03.2026 – 17.00`; ÖDR Sonuçları `24.04.2026` (published `05.05.2026`); Proje Sunum Raporu `26.06.2026 – 17.00`; Özet Proje Sunum Raporu `10.07.2026`; Çevrim İçi Sunum `20-25.07.2026`; Finalistlerin Açıklanması `31.07.2026`; Yarışma Finalleri `Ağustos-Eylül 2026` / `30 Eylül – 4 Ekim 2026 / ŞANLIURFA HAVALİMANI`.
- **Prizes (2026, Tablo 4):**
  - Birincilik: `200.000 TL` (Danışman Ödülü: `15.000 TL`)
  - İkincilik: `150.000 TL` (Danışman Ödülü: `12.000 TL`)
  - Üçüncülük: `100.000 TL` (Danışman Ödülü: `10.000 TL`)
  - `En İyi Sunum Ödülü` (1 team, prestige only, non-monetary)
  - `Ticarileştirme Potansiyeli Ödülü` (1 team, prestige only, non-monetary)

#### 2026 FULL Team Roster — Ön Değerlendirme Raporu (ÖDR) [237 Teams: 85 Passed, 152 Failed]
Format: `SIRA | ID | TAKIM | PUAN | TAKIM ÜLKE | TAKIM İL | DURUM`
1 | 5220645 | SILSILE | 90,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
2 | 5140181 | Genç STEM | 86,33 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
3 | 5224663 | Nodexis | 86,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
4 | 4911063 | Ludopoly Analytics | 86,00 | TÜRKİYE | MERSİN | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
5 | 4912738 | Duacın | 85,67 | TÜRKİYE | TRABZON | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
6 | 5180642 | Quantum | 85,33 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
7 | 5193942 | BlockSec26 | 84,67 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
8 | 4813883 | NodeX | 84,67 | TÜRKİYE | İZMİR | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
9 | 4988334 | AYZEK ZeroTrace | 83,33 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
10 | 4817896 | Chain Force | 83,00 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
11 | 5191007 | Robold | 83,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
12 | 4703611 | TURAN | 82,67 | TÜRKİYE | KÜTAHYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
13 | 4710575 | hashMaster | 82,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
14 | 5295203 | HIDUEP UMN | 82,00 | ENDONEZYA | -DİĞER | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
15 | 4907328 | İSTİKLAL TEKNOLOJİ TAKIMI | 81,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
16 | 4913066 | Privedge | 81,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
17 | 5224136 | Brixen Labs | 80,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
18 | 4892670 | EPOCHCHAIN | 79,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
19 | 4804757 | BinaryQueens | 78,33 | TÜRKİYE | RİZE | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
20 | 4986807 | VigilChain | 78,33 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
21 | 5204276 | SEBAT GM | 78,00 | TÜRKİYE | ELAZIĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
22 | 5212435 | inspectra | 77,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
23 | 4382507 | MORVE | 76,67 | TÜRKİYE | EDİRNE | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
24 | 4998564 | ArfDEV | 75,67 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
25 | 4861676 | Koza-Furkan | 75,67 | TÜRKİYE | AFYONKARAHİSAR | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
26 | 5002540 | Sentinel | 75,33 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
27 | 4889526 | BHOS NeuroX | 74,67 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
28 | 5223667 | BHOSec | 74,67 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
29 | 4819055 | ITU VCAMP Blockchain | 74,67 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
30 | 4680687 | MetaDipGuard | 74,67 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
31 | 5014533 | KTUchain | 74,33 | TÜRKİYE | TRABZON | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
32 | 4999749 | Tufandag BHOS | 74,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
33 | 5075165 | METUChain Qore | 74,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
34 | 4866198 | MilliZincir | 74,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
35 | 5029358 | Viona-Ayzek | 74,00 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
36 | 4572113 | Endaze | 73,67 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
37 | 5013056 | Sibertepe | 73,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
38 | 4878128 | Synapse | 73,33 | TÜRKİYE | YALOVA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
39 | 4839463 | Together | 73,00 | TÜRKİYE | SİVAS | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
40 | 4996522 | SÜDEV | 72,67 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
41 | 4910779 | CHAINLAB | 71,67 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
42 | 4852828 | NeuroTürk | 71,67 | TÜRKİYE | SİVAS | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
43 | 4916177 | Graviton | 71,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
44 | 5018080 | CryptoTEK | 70,67 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
45 | 4767111 | Genç Rota | 70,67 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
46 | 5014163 | DumaX | 70,00 | TÜRKİYE | UŞAK | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
47 | 5004154 | EduNode | 70,00 | TÜRKİYE | RİZE | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
48 | 4946891 | ALTAY YILDIZLARI | 69,67 | TÜRKİYE | BARTIN | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
49 | 4862703 | EVOLON | 69,67 | TÜRKİYE | ISPARTA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
50 | 4912938 | Tedü Blockchain A | 69,67 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
51 | 4819988 | SIGNUM-42.32 | 69,00 | TÜRKİYE | KOCAELİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
52 | 4908062 | Tufandag BHOS | 69,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
53 | 5009370 | Brendly | 68,67 | TÜRKİYE | VAN | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
54 | 5005436 | Zero-K | 68,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
55 | 4816380 | CyberQalxan | 68,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
56 | 4880538 | Node 1641 | 68,00 | TÜRKİYE | ARTVİN | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
57 | 5015448 | CryptoMania | 67,33 | TÜRKİYE | KİLİS | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
58 | 5212200 | BlockSisters | 67,00 | TÜRKİYE | SİVAS | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
59 | 5227003 | DealChain | 67,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
60 | 5222484 | TOMRİS3 | 66,67 | TÜRKİYE | ELAZIĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
61 | 5221700 | METU BC | 66,33 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
62 | 4994496 | OtoSicil | 65,33 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
63 | 4886262 | BVG | 65,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
64 | 4648672 | TeknoZincir | 65,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
65 | 4999863 | Tufandag BHOS | 65,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
66 | 4863513 | SauBlockchain | 64,33 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
67 | 5010988 | ChainMind | 64,00 | TÜRKİYE | KARAMAN | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
68 | 4993989 | ECOTECH | 63,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
69 | 4315113 | NebulaFChain | 63,00 | TÜRKİYE | ELAZIĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
70 | 5012684 | TEDU BLOCKCHAIN B | 63,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
71 | 5217087 | İstiklal | 62,67 | TÜRKİYE | ISPARTA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
72 | 5055232 | TeknoAI-T EntropyHub | 62,67 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
73 | 4980323 | Tim-Nova | 62,33 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
74 | 5202357 | AEGIS | 62,00 | TÜRKİYE | MUĞLA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
75 | 5222583 | ROOT | 62,00 | TÜRKİYE | BİNGÖL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
76 | 5191210 | Axiom | 61,33 | TÜRKİYE | KIRIKKALE | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
77 | 5195026 | Dijital Maden | 61,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
78 | 5210334 | VitaMesh | 61,00 | TÜRKİYE | KIRKLARELİ | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
79 | 4538806 | Web3_Blockchain Enthusiasts | 61,00 | RUANDA | KIGALI | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
80 | 4988072 | HistoCrypto | 60,33 | TÜRKİYE | YOZGAT | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
81 | 5216916 | AGENTCHAIN | 60,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
82 | 4890259 | Blockchain ve Gelecek | 60,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
83 | 5160728 | SauBlockchain | 60,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
84 | 4994012 | VOLT | 60,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
85 | 4893207 | Zero Knowledge | 60,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanmıştır.
86 | 4863647 | Covalent | 57,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
87 | 5204068 | EylCore | 57,00 | TÜRKİYE | MUŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
88 | 5134243 | BlockNova | 56,00 | TÜRKİYE | NİĞDE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
89 | 5005235 | Digital Miras | 55,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
90 | 4768570 | CyberReality | 54,67 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
91 | 4890798 | HyperCore | 54,67 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
92 | 5141241 | NEXUS | 54,67 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
93 | 5219059 | CENGaverler | 52,33 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
94 | 4970824 | Silicon Anadolu | 52,00 | TÜRKİYE | HATAY | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
95 | 4915363 | İstiklal Yazılım Blokzincir Uygulaması Takımı | 51,67 | TÜRKİYE | KAHRAMANMARAŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
96 | 5010907 | METUACMBC | 51,67 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
97 | 4948272 | HashElect | 51,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
98 | 5165373 | TechnoChain | 51,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
99 | 5216288 | VisiQon | 51,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
100 | 4556042 | KOZA_QuadCore | 50,67 | TÜRKİYE | AFYONKARAHİSAR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
101 | 4712048 | METUBT | 50,67 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
102 | 4873337 | APEX-B | 50,50 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
103 | 5213684 | TENGİZ | 50,33 | TÜRKİYE | BALIKESİR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
104 | 5140240 | Genç STEM | 50,00 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
105 | 5138801 | KökAğ | 49,67 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
106 | 5006765 | YoruzuyAI | 49,50 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
107 | 4513838 | Khatai BHOS | 49,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
108 | 4926192 | Cankaya Blockchain | 49,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
109 | 4876872 | Bibiheybat | 48,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
110 | 5183837 | Argus | 48,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
111 | 5193020 | PAGİT - RoleTek | 48,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
112 | 4862501 | Karatekinkripto | 47,33 | TÜRKİYE | ÇANKIRI | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
113 | 5136795 | LawChain | 46,67 | TÜRKİYE | KONYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
114 | 4996207 | KGM Dijital Miras TAKIMI | 46,00 | TÜRKİYE | KIRKLARELİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
115 | 4540080 | Cimcimeler2 | 45,67 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
116 | 5101788 | Farabi Gençlik Merkezi Kitana Takımı | 45,00 | TÜRKİYE | SİVAS | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
117 | 4915943 | Graviton | 45,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
118 | 4953082 | Tedu_Blockchain_C | 45,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
119 | 4981566 | Kriptova | 44,67 | TÜRKİYE | SİİRT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
120 | 5137095 | Genz | 44,50 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
121 | 4845267 | SecureCert | 44,00 | TÜRKİYE | MALATYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
122 | 4540092 | Cimcimeler2 | 43,67 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
123 | 4540065 | Cimcimeler2 | 43,00 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
124 | 4883551 | OwnIt | 43,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
125 | 5213445 | PAGİT-ChainLinks | 43,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
126 | 4818324 | TCR | 43,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
127 | 5280238 | NUST-TechTitans | 42,33 | ZIMBABVE | BULAWAYO | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
128 | 5193484 | ANKA | 42,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
129 | 4911225 | Öksüz Intelligence | 42,00 | TÜRKİYE | İZMİR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
130 | 4623738 | TeknocREATERS | 42,00 | TÜRKİYE | ISPARTA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
131 | 4860069 | toprakkale şehitler diyarı | 41,67 | TÜRKİYE | OSMANİYE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
132 | 5014114 | DumaX | 41,50 | TÜRKİYE | UŞAK | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
133 | 4613720 | LatteDev | 41,33 | TÜRKİYE | BAYBURT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
134 | 5224583 | Sancakyildizlari | 41,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
135 | 4722198 | VBT 80Math | 41,00 | TÜRKİYE | BURSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
136 | 5095100 | TwiceChain | 40,67 | TÜRKİYE | ÇANKIRI | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
137 | 4597250 | TeknoTürk | 40,50 | TÜRKİYE | BAYBURT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
138 | 4353023 | BAMchain | 40,00 | TÜRKİYE | ISPARTA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
139 | 4539621 | Cimcimeler | 40,00 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
140 | 5221065 | CyberConstellation | 40,00 | TÜRKİYE | BİNGÖL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
141 | 5183854 | Nova | 40,00 | TÜRKİYE | BİTLİS | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
142 | 4860613 | toprakkale şehitler diyarı | 40,00 | TÜRKİYE | OSMANİYE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
143 | 5200342 | BlockNova | 38,00 | TÜRKİYE | MERSİN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
144 | 4691492 | OuroborosTech | 38,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
145 | 5106818 | Şehit Ramazan Konuş Gençlik Merkezi Tomrilla | 38,00 | TÜRKİYE | NİĞDE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
146 | 4528672 | OPTI-BLOCK | 37,50 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
147 | 5227175 | Evo | 37,33 | TÜRKİYE | ISPARTA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
148 | 4904404 | OMZO TEAM | 37,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
149 | 5210106 | ProtoFund | 37,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
150 | 4994734 | BlockWave | 36,67 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
151 | 5134758 | AI2X - Coin | 36,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
152 | 5188629 | TriNode | 36,33 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
153 | 4576891 | BlokTim | 36,00 | TÜRKİYE | ELAZIĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
154 | 5034755 | BaybYBS | 35,00 | TÜRKİYE | BAYBURT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
155 | 5096722 | Kırklareli Gençlik Merkezi TrueMotion | 34,67 | TÜRKİYE | KIRKLARELİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
156 | 5205819 | XEMSE BHOS | 34,33 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
157 | 4975474 | KAY-TİM | 34,00 | TÜRKİYE | KAYSERİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
158 | 4973497 | TerraSafe | 34,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
159 | 5047938 | AidChain | 33,67 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
160 | 5173376 | Dev_Tester | 33,67 | TÜRKİYE | SAMSUN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
161 | 5220118 | RootChain | 33,67 | TÜRKİYE | BİNGÖL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
162 | 5004475 | TURAN - BHOS | 33,67 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
163 | 4858870 | CERTICHAIN | 33,50 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
164 | 5008114 | 4Node | 32,33 | TÜRKİYE | İZMİR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
165 | 5203523 | EylCore | 32,33 | TÜRKİYE | MUŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
166 | 4883615 | YOBUBC | 31,50 | TÜRKİYE | YOZGAT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
167 | 4882884 | EmanetLab | 31,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
168 | 4871688 | ZincirBlok | 31,00 | TÜRKİYE | TEKİRDAĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
169 | 4903277 | Bakur | 30,67 | TÜRKİYE | VAN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
170 | 5180566 | Sağlık Zinciri | 30,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
171 | 5222389 | BARUChain | 29,67 | TÜRKİYE | BARTIN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
172 | 4908953 | TeKnomonu | 29,50 | TÜRKİYE | KASTAMONU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
173 | 5144365 | PROOFLAYER | 29,00 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
174 | 5137581 | AkıldanAlgıya | 28,67 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
175 | 5119436 | Hexoria | 28,00 | TÜRKİYE | SİVAS | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
176 | 5184777 | Toplama Bilgisayar | 28,00 | TÜRKİYE | MUĞLA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
177 | 5203564 | EylCore | 26,33 | TÜRKİYE | MUŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
178 | 5211047 | SHELLER | 26,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
179 | 5185862 | KentDAO | 25,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
180 | 4865578 | UnderMask | 24,67 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
181 | 4881113 | Gökkuş | 24,00 | TÜRKİYE | MALATYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
182 | 4903132 | Koza_Tech | 24,00 | TÜRKİYE | MERSİN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
183 | 5190203 | Cay Muhasebe Takımı | 23,33 | TÜRKİYE | AFYONKARAHİSAR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
184 | 4999533 | TopRaze07 | 23,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
185 | 5221801 | MetateKh | 22,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
186 | 4958498 | XE7 | 21,33 | TÜRKİYE | RİZE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
187 | 5221034 | NeuralForge Aviation | 21,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
188 | 4583980 | UluTech | 20,67 | TÜRKİYE | BURSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
189 | 4539913 | Cimcimeler | 19,33 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
190 | 4650972 | MetaZincir | 19,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
191 | 5007276 | KANDAŞ | 17,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
192 | 4509704 | TEKNOKARGO | 16,00 | TÜRKİYE | GAZİANTEP | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
193 | 4916236 | TEKNO-SENTEZ | 16,00 | TÜRKİYE | MALATYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
194 | 4818048 | SecureHash | 15,67 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
195 | 5015853 | BHOS Future Minds | 15,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
196 | 4964696 | TK0 | 15,00 | TÜRKİYE | MALATYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
197 | 4817534 | CyberBörü | 13,33 | TÜRKİYE | ARTVİN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
198 | 5041298 | zincirlab | 13,00 | TÜRKİYE | KAHRAMANMARAŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
199 | 4540049 | Cimcimeler2 | 12,67 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
200 | 5184759 | Personalized Wallet Systems | 12,67 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
201 | 5192682 | TEK MÜHÜR | 12,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
202 | 5019377 | Sosyal Zincir | 11,50 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
203 | 4725162 | Erkin Blockchain | 11,33 | TÜRKİYE | AKSARAY | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
204 | 5001202 | CrypGen | 10,67 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
205 | 5211305 | Albert Einstein torunları | 9,33 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
206 | 4646229 | LifeLog | 8,67 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
207 | 5000619 | Optimizasyon Ekibi | 7,67 | TÜRKİYE | KAHRAMANMARAŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
208 | 5220719 | Azerbaycan Gencleri | 6,67 | TÜRKİYE | NİĞDE | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
209 | 4641561 | Afettech | 0,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
210 | 5226295 | Agriculture_Masters | 0,00 | TÜRKİYE | BURDUR | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
211 | 5207387 | BlokNF | 0,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
212 | 5031919 | Blokzincir | 0,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
213 | 5141013 | ChainSpark | 0,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
214 | 5009272 | ComUni | 0,00 | AZERBAYCAN | XANKƏNDİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
215 | 5009270 | ComUni | 0,00 | AZERBAYCAN | XANKƏNDİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
216 | 5009273 | ComUni | 0,00 | AZERBAYCAN | XANKƏNDİ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
217 | 4640614 | CRATA TEAM | 0,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
218 | 4906182 | CYBERMATX | 0,00 | TÜRKİYE | VAN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
219 | 4339135 | Çevre Duyarlıları | 0,00 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
220 | 4561763 | Delice | 0,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
221 | 4801398 | EduChain | 0,00 | TÜRKİYE | SAKARYA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
222 | 5200769 | Equalis | 0,00 | TÜRKİYE | GAZİANTEP | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
223 | 4359433 | EylCore | 0,00 | TÜRKİYE | MUŞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
224 | 4548631 | gazi anadolu lisesi | 0,00 | TÜRKİYE | MERSİN | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
225 | 5166350 | Girl power | 0,00 | TÜRKİYE | MANİSA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
226 | 5019397 | Gokturk_Chain | 0,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
227 | 4687609 | hullgem | 0,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
228 | 5195593 | İz Bırakanlar | 0,00 | TÜRKİYE | ŞANLIURFA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
229 | 4718357 | Mantissa | 0,00 | TÜRKİYE | ANKARA | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
230 | 5019517 | MARC | 0,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
231 | 4996289 | Parite | 0,00 | TÜRKİYE | İSTANBUL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
232 | 4870169 | RootofTrust | 0,00 | TÜRKİYE | BİNGÖL | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
233 | 4712674 | ShushaBHOS | 0,00 | AZERBAYCAN | BAKU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
234 | 4374619 | TAMAMENTEST9 | 0,00 | KUZEY KIBRIS TÜRK CUMHURİYETİ | GÜZELYURT | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
235 | 4649168 | Teknozincir | 0,00 | TÜRKİYE | ERZURUM | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
236 | 4858822 | TuranTech | 0,00 | TÜRKİYE | KASTAMONU | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.
237 | 5131857 | VaultX | 0,00 | TÜRKİYE | ELAZIĞ | Proje Sunum Aşamasına Geçmeye Hak Kazanamamıştır.

#### 2026 FULL Team Roster — Final Sıralamaları [30 Teams]
Format: `SAYI | BAŞVURU ID | TAKIM ADI | ÜLKE | ŞEHİR | TAKIM OKUL | TOPLAM PUAN | ÖDÜLLER`
1 | 4986807 | VigilChain | TÜRKİYE | KONYA | KONYA TEKNİK ÜNİVERSİTESİ | 75,70 | BİRİNCİ / Ticarileştirme Potansiyeli Ödülü
2 | 5013056 | Sibertepe | TÜRKİYE | İSTANBUL | YEDİTEPE ÜNİVERSİTESİ | 74,26 | İKİNCİ
3 | 5180642 | Quantum | TÜRKİYE | KAYSERİ | ERCİYES ÜNİVERSİTESİ | 72,87 | ÜÇÜNCÜ
4 | 4913066 | Privedge | TÜRKİYE | İSTANBUL | İSTANBUL TEKNİK ÜNİVERSİTESİ | 72,82 | -
5 | 4862703 | EVOLON | TÜRKİYE | ISPARTA | SÜLEYMAN DEMİREL ÜNİVERSİTESİ | 72,63 | -
6 | 5160728 | SauBlockchain | TÜRKİYE | SAKARYA | SAKARYA ÜNİVERSİTESİ | 71,31 | -
7 | 5005436 | Zero-K | TÜRKİYE | İSTANBUL | İSTANBUL MEDİPOL ÜNİVERSİTESİ | 70,97 | -
8 | 4819055 | ITU VCAMP Blockchain | TÜRKİYE | İSTANBUL | İSTANBUL TEKNİK ÜNİVERSİTESİ | 68,58 | -
9 | 5014163 | DumaX | KKTC | LEFKE | LEFKE AVRUPA ÜNİVERSİTESİ | 68,36 | -
10 | 5014533 | KTUchain | TÜRKİYE | TRABZON | KARADENİZ TEKNİK ÜNİVERSİTESİ | 67,79 | -
11 | 4993989 | ECOTECH | TÜRKİYE | ANKARA | HACETTEPE ÜNİVERSİTESİ | 66,88 | En İyi Sunum Ödülü
12 | 4892670 | EPOCHCHAIN | AZERBAYCAN | BAKU | BAKÜ YÜKSEK PETROL OKULU | 66,84 | -
13 | 5223667 | BHOSec | AZERBAYCAN | BAKU | BAKÜ YÜKSEK PETROL OKULU | 65,74 | -
14 | 4996522 | SÜDEV | TÜRKİYE | KONYA | SELÇUK ÜNİVERSİTESİ | 65,65 | -
15 | 4680687 | MetaDipGuard | TÜRKİYE | KONYA | NECMETTİN ERBAKAN ÜNİVERSİTESİ | 65,65 | -
16 | 5220645 | SILSILE | TÜRKİYE | İSTANBUL | İSTANBUL TEKNİK ÜNİVERSİTESİ | 65,58 | -
17 | 5224136 | Brixen Labs | AZERBAYCAN | BAKU | BAKÜ YÜKSEK PETROL OKULU | 64,86 | -
18 | 4999749 | Tufandag BHOS | AZERBAYCAN | BAKU | BAKÜ YÜKSEK PETROL OKULU | 64,78 | -
19 | 5224663 | Nodexis | TÜRKİYE | İSTANBUL | FENERBAHÇE ÜNİVERSİTESİ | 64,08 | -
20 | 5221700 | METU BC | TÜRKİYE | ANKARA | ORTA DOĞU TEKNİK ÜNİVERSİTESİ | 64,05 | -
21 | 5212200 | BlockSisters | TÜRKİYE | SİVAS | SİVAS CUMHURİYET ÜNİVERSİTESİ | 63,74 | -
22 | 4998564 | ArfDEV | TÜRKİYE | KAYSERİ | ABDULLAH GÜL ÜNİVERSİTESİ | 63,19 | -
23 | 4819988 | SIGNUM-42.32 | TÜRKİYE | KOCAELİ | GEBZE TEKNİK ÜNİVERSİTESİ | 63,05 | -
24 | 5075165 | METUChain Qore | TÜRKİYE | ANKARA | ORTA DOĞU TEKNİK ÜNİVERSİTESİ | 61,34 | -
25 | 4816380 | CyberQalxan | AZERBAYCAN | BAKU | BAKÜ YÜKSEK PETROL OKULU | 60,89 | -
26 | 4880538 | Node 1641 | TÜRKİYE | ARTVİN | ARTVİN ÇORUH ÜNİVERSİTESİ | 59,84 | -
27 | 4916177 | Graviton | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 59,83 | -
28 | 5140181 | Genç STEM | TÜRKİYE | ŞANLIURFA | ŞANLIURFA STEM VE BİLİM MERKEZİ | 59,79 | -
29 | 4890259 | Blockchain ve Gelecek | TÜRKİYE | SAKARYA | SAKARYA UYGULAMALI BİLİMLER ÜNİVERSİTESİ | 58,98 | -
30 | 5018080 | CryptoTEK | TÜRKİYE | MANİSA | İSTANBUL BİLGİ ÜNİVERSİTESİ | 48,10 | -

*(2026 Finalist Takımlar detail pages: `/tr/yarismalar/finalist-takimlar/9913` ArfDEV through `9942` Zero-K).*

---
## 5. Gaps Marked "Kamuya açık kayıtlarda doğrulanamadı"
1. **TÜBİTAK BİLGEM UEKAE B3LAB** explicit sub-unit attribution & any B3LAB-hosted documents (`blokzincir.bilgem.tubitak.gov.tr` reset connection; `bilgem.tubitak.gov.tr` and `www.tubitak.gov.tr` timed out).
2. **2024 and 2025 Şartname PDFs, Rapor Şablonları, and exact stage percentage weights (%)** (empty in `teknofest.org` 2024/2025 archived tabs).
3. **2025 ÖDR eliminated teams** (only the 55 passing teams are published in the 2025 ÖDR PDF).
4. **2026 Proje Sunum Raporu / Çevrim İçi Proje Sunumu (Yarı Final) results PDF** (not published on `teknofest.org/tr/duyurular/`).
5. **T3KYS portal internal data** (`https://www.t3kys.com/en/accounts/login/?next=/tr/` is login-gated).

--- MESSAGE (line 283) ---
COMPLETED / TASK_COMPLETED

Fetched and extracted all **87 official Finalist Takımlar detail pages** from `https://www.teknofest.org/tr/yarismalar/finalist-takimlar/<id>` across 2024, 2025, and 2026 (verified 87/87 pages returned HTTP 200 and full DOM content).

---
## 1. Saved JSON Output Files (Complete Raw/Structured Data)
All 12 batch JSON files are saved untruncated under `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\`:

### 2024 (29 Teams: IDs `5292`–`5320`)
1. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_253.json` — IDs `5292`–`5301` (10 teams; `rawCard` field contains university + `Takım Üyeleri` + `Takım Hakkında` full text)
2. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_256.json` — IDs `5302`–`5309` (8 teams; structured `{id, year, url, teamName, university, members, description}`)
3. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_258.json` — IDs `5310`–`5315` (6 teams; structured)
4. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_260.json` — IDs `5316`–`5320` (5 teams) + 2025 IDs `7799`–`7800` (2 teams; structured)

### 2025 (28 Teams: IDs `7799`–`7826`)
4. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_260.json` — IDs `7799`–`7800` (2 teams)
5. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_262.json` — IDs `7801`–`7807` (7 teams; structured)
6. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_264.json` — IDs `7808`–`7814` (7 teams; structured)
7. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_266.json` — IDs `7815`–`7821` (7 teams; structured)
8. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_268.json` — IDs `7822`–`7826` (5 teams) + 2026 IDs `9913`–`9914` (2 teams; structured)

### 2026 (30 Teams: IDs `9913`–`9942`)
8. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_268.json` — IDs `9913`–`9914` (2 teams)
9. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_273.json` — IDs `9915`–`9921` (7 teams; structured)
10. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_275.json` — IDs `9922`–`9928` (7 teams; structured)
11. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_277.json` — IDs `9929`–`9935` (7 teams; structured)
12. `C:\Users\erkan\.gemini\antigravity\brain\03dfb378-82b8-480e-9b3b-31a43de92856\browser_sandbox\outputs\step_279.json` — IDs `9936`–`9942` (7 teams; structured)

---
## 2. Page Schema & Notable Observations
- **Published Fields on Detail Pages**: Each detail page publishes `teamName` (`<h1>`), optional `university` badge above `Takım Üyeleri`, `members` list (`Takım Üyeleri`), and `description` (`Takım Hakkında`). There are **no separate `projectName`, `city`, or `advisor` fields** in the HTML template (where advisors or project names exist, they appear inside `Takım Üyeleri` and/or `Takım Hakkında` narrative text).
- **2026 University Field Difference**: `9913` (`ABDULLAH GÜL ÜNİVERSİTESİ`) and `9914` (`Bakü Yüksek Petrol Okulu`) display the university badge, whereas `9915`–`9942` genuinely omit the university badge in the sidebar HTML (verified directly via `innerHTML` on `9915`). Many of those teams name their universities inside `Takım Hakkında` (e.g., `9916` Sivas Cumhuriyet Üni., `9925` Sakarya Uygulamalı Bilimler Üni., `9926` İTÜ, `9927` KTÜ, `9928` Necmettin Erbakan Üni., `9929` ODTÜ/Hacettepe, `9930` ODTÜ, `9936` Yeditepe Üni., `9937` Gebze Teknik Üni., `9940` Baku Higher Oil School).
- **Empty/Placeholder Descriptions**:
  - `7807` (CreatorsVerse, 2025) and `7825` (UDİ, 2025) have literal `"None"` as their `Takım Hakkında` text on the site.
- **Project Names / Themes Surfaced in `Takım Hakkında` (Examples)**:
  - **2024**: `5292` ArticleChain (academic publishing), `5293` Asic Web3 (RWA tokenization), `5294` Blocktech → **Rota Noktası / Rota Token** (DePIN mapping), `5295` Bloksoft → **Gitgel** (blockchain taxi app), `5296` CHAINGUARD (disaster aid tracking), `5297` Çukurova Blockchain → **Tyche** (multi-chain address/portfolio tracker), `5298` Developer Community → **Chain Prices**, `5299` DijiMinds (anonymous academic feedback + AI filter), `5300` EruChain Team (avionics/UAV security), `5301` Hash Korsanları (**ZKML** privacy-preserving AI), `5316` THE GROUPCHAIN (**Evoting System**), `5317` Trilemma (**Trilemma Smart Wallet** / Account Abstraction + ZK), `5318` WEAR (**Arga Metaverse / Arga Coin** cultural tourism), `5319` YAZGİT Feza (DID + IoT donation vending), `5320` Zincir Gözetim (**Orijin Muhafızı** supply chain).
  - **2026**: `9919` CyberQalxan (advisor Nihad Alili, team leader Ferid Mehtiyev), `9920` DumaX (blockchain-based voting), `9921` ECOTECH (advisor Prof. Özgür Teoman, Hacettepe), `9925` Graviton (nuclear energy software), `9927` KTUchain (advisor Arş. Gör. Dr. Hakan Aydın), `9928` MetaDipGuard (advisor Dr. Öğr. Üyesi Alperen Eroğlu), `9933` Privedge (edge cyber-physical security/privacy), `9939` SÜDEV (notes reaching TEKNOFEST 2025 semifinal).

---
## 3. Summary Index of All 87 Extracted Finalist IDs
- **2024 (29)**: `5292` ArticleChain, `5293` Asic Web3, `5294` Blocktech, `5295` Bloksoft, `5296` CHAINGUARD, `5297` Çukurova Blockchain, `5298` Developer Community, `5299` DijiMinds, `5300` EruChain Team, `5301` Hash Korsanları, `5302`–`5320` (incl. `5316` THE GROUPCHAIN, `5317` Trilemma, `5318` WEAR, `5319` YAZGİT Feza, `5320` Zincir Gözetim; full details in `step_253.json`, `step_256.json`, `step_258.json`, `step_260.json`).
- **2025 (28)**: `7799` AeroChain, `7800` Altaylar'dan Tuna'ya, `7801`–`7821` (full details in `step_260.json`, `step_262.json`, `step_264.json`, `step_266.json`), `7822` Quantum, `7823` SauBlockchain, `7824` SDÜ-ABTİ EVOLON, `7825` UDİ, `7826` wired.
- **2026 (30)**: `9913` ArfDEV, `9914` BHOSec, `9915` Blockchain ve Gelecek, `9916` BlockSisters, `9917` Brixen Labs, `9918` CryptoTEK, `9919` CyberQalxan, `9920` DumaX, `9921` ECOTECH, `9922` EPOCHCHAIN, `9923` EVOLON, `9924` Genç STEM, `9925` Graviton, `9926` ITU VCAMP Blockchain, `9927` KTUchain, `9928` MetaDipGuard, `9929` METU BC, `9930` METUChain Qore, `9931` Node 1641, `9932` Nodexis, `9933` Privedge, `9934` Quantum, `9935` SauBlockchain, `9936` Sibertepe, `9937` SIGNUM-42.32, `9938` SILSILE, `9939` SÜDEV, `9940` Tufandag BHOS, `9941` VigilChain, `9942` Zero-K.