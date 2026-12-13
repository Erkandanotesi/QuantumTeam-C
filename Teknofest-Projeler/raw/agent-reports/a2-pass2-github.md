# Ajan 2 — GitHub Derin Repo & Üye Tarayıcısı Ham Raporu (Pass 2 — Tamamlandı)

- **Subagent ID:** `41f9d293-fb2c-4ffa-b6b9-6690d8b05fe8`
- **Durum:** `COMPLETED / TASK_COMPLETED`
- **Host-Verified Origins:** `https://api.github.com`, `https://github.com`, `https://raw.githubusercontent.com`

## 1. Doğrulanan Yeni TEKNOFEST Blokzincir & Komşu Repoları (Tur 1 + Tur 2)
1. **SILSILE (2026 #16, İTÜ) — `itu-itis24-akgundogdum24/silsile-uods`**
   - URL: `https://github.com/itu-itis24-akgundogdum24/silsile-uods` (`main`, 7 commit; klasörler: `backend`, `blokchain`, `docs`, `omr_engine`)
   - Raw README: `https://raw.githubusercontent.com/itu-itis24-akgundogdum24/silsile-uods/main/README.md`
   - Yığın: Python (Flask), SQLite, OpenCV, NumPy (Otsu/Gaussian), Polygon PoS Testnet, Solidity, Web3.py, IPFS (Pinata API), HTML5/CSS3/JS.
   - Birebir İfade: `"2026 Blokchain Teknofest Yarışması Silisile Takımı Github Repo Dosyası"` (Mehmet Akgündoğdu).

2. **Node 1641 / DeepCheck-Chain (2026 #26, Artvin Çoruh Üni) — `erenguler16/DeepCheck-Chain`**
   - URL: `https://github.com/erenguler16/DeepCheck-Chain` (`main`, 20 commit; kök `README.md` yok; katkı sağlayanlar: `erenguler16`, `hgurgun` Hüseyin Gürgün)
   - Alt klasör dokümanları:
     - `mobile-app/README.md`: `https://raw.githubusercontent.com/erenguler16/DeepCheck-Chain/main/mobile-app/README.md` (`"*TEKNOFEST Blokzincir Yarışması Finalist Projesi*"`)
     - `ai-models/README.md`: `https://raw.githubusercontent.com/erenguler16/DeepCheck-Chain/main/ai-models/README.md`
     - `ai-models/requirements.txt`, `blockchain/chaincode/deepcheck-chaincode/go.mod`, `mobile-app/pubspec.yaml`
   - Mimari & Yığın:
     - `ai-models/`: PyTorch `2.5.1+cu121`, `models.resnet18()` deepfake sınıflandırıcı (`deepfake_detector_v4.pth`), OpenCV, scikit-learn, TensorFlow.
     - `backend-api/main.py`: FastAPI (`"Merhaba TEKNOFEST! DeepCheck-Chain Backend'i ve Blokzinciri Köprüsü Tamamen Ayakta!"`), SHA-256 medya özeti, Hyperledger Fabric `peer chaincode invoke/query` (`mychannel`, chaincode `deepcheck`, `Org1MSP` + `Org2MSP`).
     - `blockchain/chaincode/deepcheck-chaincode/main.go`: Go `1.22.5` + `fabric-contract-api-go v1.2.2` (`UploadMediaHash`, `QueryMediaHash`, `AssetExists`).
     - `mobile-app/`: Flutter (`deepfake_shield`, Dart `^3.12.0`).

3. **CyberQalxan (2026 #25, BHOS) — `imanli123/CyberQalxan` & `FeridMehtiyev/CyberQalxanKan-tlar`**
   - Ana Repo: `https://github.com/imanli123/CyberQalxan` (`main`, 18 commit, `imanli123` Narmin Imanli)
   - Raw Docs: `README.md`, `CyberQalxan.md`, `Structure.md`, `requirements.txt`, `pyproject.toml`
   - Birebir TEKNOFEST İfadesi (`CyberQalxan.md`): `"To ensure the successful delivery of the CyberQalxan middleware prior to the TEKNOFEST 2026 exhibition..."`
   - Yığın & Mimari: Python `>=3.10`, FastAPI `0.115.6`, Uvicorn, Pydantic, `cryptography==44.0.0` (RSA + TPM 2.0 `tpm2-pytss`), `numpy`, `scikit-learn`. Wazuh/OpenSearch/Splunk SIEM -> `oracle_ingestion.py` -> AI hız adaptif `TimerEnum` -> `MerkleRollupEngine` (SHA-256 mikro-kök + süper-kök) -> 5 Sentinel PoA gossip düğümü (SQLite append-only ledger) -> `stateful_auditor.py`. `CyberQalxan.md` ek olarak 5-VM Hyperledger Besu QBFT + Solidity + `web3.py` çapa tasarımı tanımlar.
   - Prototip Kanıt Deposu: `https://github.com/FeridMehtiyev/CyberQalxanKan-tlar` (`main`, `"CyberQalxan Projesinin Prototip aşaması"` — Tailscale, Wazuh SIEM ve tahrifat yakalama ekran görüntüleri).

4. **TeknoAI-T EntropyHub (2026 ÖDR Geçti #50) — `Ahmetoyann/EntropyHub_A`**
   - URL: `https://github.com/Ahmetoyann/EntropyHub_A` (`main`), Raw README: `README.md` + `blockchain/README.md`
   - Yığın: Python (FastAPI), Rust (PyO3), ML-KEM-768, Dilithium3, SHA3, Solidity (`EntropyHubOracle.sol`, `EntropyConsumer.sol`, `oracle_poc.py`, `dlt_layer.py`).

5. **Block-Architect-TR (2025/2026) — `bahattinyunus/teknofest-blokzincir-milli-zincir`**
   - URL: `https://github.com/bahattinyunus/teknofest-blokzincir-milli-zincir` (`main`)

6. **VoltLedger / Eco-Fraction (Komşu: 2026 FinTech) — `fidankarimova/eco-fraction`**
   - URL: `https://github.com/fidankarimova/eco-fraction` (`main`)

## 2. Üye Profilleri & İlişkili/Aday Repolar
- **`SiberTEPE` (2026 #2):** `https://github.com/AtahanDuryaz` biyografisi: `"Computer Engineer · Backend (C#/.NET) & security · TEKNOFEST 2026 Blockchain — 2nd in Türkiye out of 17,395 teams · IEEE-published (UBMK)"`. Diğer üye hesapları (`ozgurpirli`, `yusufozdil`, `MrKerim`): kamuya açık SiberTEPE reposu yok.
- **`ArfDEV` (2025/2026):** `https://github.com/Omeraydognn/kanarya` (`**Team:** ArfDev`, Monad testnet), `Omeraydognn/ArfheWallet` (FHE privacy wallet), `Mamusaxd` (0 repo).
- **`VigilChain` (2026 #1):** `https://github.com/Gazali47` (`blockchain-certificate-system`, `LogWatcher` — VigilChain/TEKNOFEST ibaresi yok).
- **`ITU VCAMP / DeChat` (2026 #8):** `itu-itis23-sahinemi22` (`dechat-landing-page`, `vcamp-token-frontend-demo`).
- **`Trilemma` (2024 #3):** `alperenbekci` (`atom-wallet`, `passkeys-demo`, `aleo-project` — Trilemma reposu kamuya açık değil).
- **`KTUchain` (2026 #10):** `EyupKeremBas7`, `nurefsanbozkurt`, `nurefsan-b` (kamuya açık KTUchain reposu yok).
- **`EVOLON` (2025/2026):** `omernacar-lab` (kamuya açık EVOLON/MÜHÜR reposu yok).
- **`SauBlockchain` (2025/2026):** `FurkanOguzay` (kamuya açık SauBlockchain/SecurVault reposu yok).
- **`Cankaya Blockchain`:** `cankayablockchain` org (`crescent`, `cdn`) ve `yusufsimmsek/Cankaya-blockchain-web` (kulüp altyapısı).
- **`İzci` / `Sakarya Blok Zincir`:** `OmerFarukYakut/dijital-cek-sistemi`, `mmerall/NEXAGUARD` (ayrı projeler).

## 3. Kesinleştirilen Kontroller & Elenen Sahte Eşleşmeler
- `WitchPrince/blokaid` (Solana CLI), `naimsnacel46/securvault`, `T-Crypt/halocline`, `ZeroGridApp/zerogrid`, `emrebdr` (20 repo), `iusserhat/BanuChainHO` (boş), 11 üniversite kulübü org'u ve tüm kalan ÖDR/elenen takım isimleri (`NodeX`, `TURAN`, `inspectra`, `MORVE`, `Sentinel`, `Endaze`, `Synapse`, `AEGIS`, `Asimetri`, `Smart Chain`, `GENESIS`, `GIANTS`, `TrustKey`, `LawChain`, `SecureCert`, `Digital Miras`, `CENGaverler`, `Silicon Anadolu`, `METUACMBC`) tarandı — ek TEKNOFEST Blokzincir reposu bulunamadı.


## Tur 3 Eklemeleri
- **`GHOFRANFAIROZ/emitax-ai` (`BlockSec26` — 2026 ÖDR):** Doğrulandı (`main`). Birebir ifade: `"Emitax projesi için veri denetim (yapay zekâ) katmanı — TEKNOFEST 2026 / BlockSec26."` Yığın: Python FastAPI, PyTorch, ONNX Runtime (`lstm_ae.onnx`), scikit-learn, `onchain.jsonl` akıllı kontrat çapalalama.
- **`wearesoulana/soulana-backend` & `soulana-frontend` (`wired` — 2025 #5, Ajan 4 ile teyit edildi):** Rust (`Actix-web`, `ark-groth16` ZKP), Solana, PostgreSQL + Diesel, TypeScript frontend.
- **`yiquitto/blokaid-projesi` (`SDÜ-ABTİ EVOLON` — 2025 #4 En İyi Sunum, Ajan 4 ile teyit edildi):** Solana + Anchor (Rust), NestJS, React/Vite/TS, PostgreSQL, Docker Compose tek-komut demo altyapısı.
- **`github.com/byigitt` (`wired`) & `"SubPay"` (`SauBlockchain 2025`):** `byigitt` üzerinde `Soulana` reposu yok (repoya `wearesoulana` org'u altında ulaşıldı); `SubPay` için kamuya açık TEKNOFEST/SAÜ reposu bulunamadı.
