--- MESSAGE (line 134) ---
COMPLETED / TASK_COMPLETED

Comprehensive initial GitHub research (`github.com`, `api.github.com`, `raw.githubusercontent.com`) for TEKNOFEST Blokzincir Yarışması (2022–2026), including all requested search queries and the preliminary 2024–2026 team/project leads. Ready for your targeted second-pass roster!

---

## 1. Confirmed TEKNOFEST Blokzincir Yarışması Repositories

### 1.1 `rumeysaAmak/Med-Bit`
- **Repo URL**: `https://github.com/rumeysaAmak/Med-Bit`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/rumeysaAmak/Med-Bit/main/README.md`
- **Metadata**: 2 stars, 0 forks, README-only repository, last updated Oct 14, 2025
- **Project / Team / Members**: **Med-Bit** — Members: Rumeysa Amak (`@rumeysaAmak`), Mehmet Kömbe (`@mehmetKombe`), Rana Güneş (`@ranagunes`), Gözde Altunyurt (`@gozdealtunyurt`)
- **Year / Category / Placement (verbatim)**:
  - Repo About: `"TEKNOFEST2025 Blokzincir Yarışması - Final Projesi"`
  - README: `"Med-Bit | TEKNOFEST 2025 Final Project"` and `"TEKNOFEST 2025 Blokzincir Yarışması’nda 8000 proje arasından 16. sırada yer alarak finalist olmuştur."`
- **Tech Stack & Architecture**: Health platform combining AI and blockchain (no source code or specific chain/framework details published in the repo).
- **Links**: Demo Video: `https://youtu.be/CQM-0xnu0M0?si=GariI-TxNmwK-XDl`

### 1.2 `godfreydekew/smartVote`
- **Repo URL**: `https://github.com/godfreydekew/smartVote`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/godfreydekew/smartVote/main/README.md`
- **Metadata**: 0 stars, primary language Solidity, pushed Feb 10, 2026, updated Apr 24, 2026; topics: `ethereum`, `nodejs`, `postgresql`, `smart-contracts`, `solidity`, `vite`
- **Project / Team / Contact**: **Smart Vote** (Decentralized Blockchain Voting Platform) — Contact email listed in README: `dekewgodfrey@gmail.com`
- **Year / Category / Placement (verbatim)**:
  - `"**Top 10 Finalist** — Teknofest 2025 Blockchain Competition"`
  - `"The world's largest technology festival, with over 7,000 submissions in the blockchain category alone. Our project advanced to the top 10 and was presented at the finals in Istanbul, Turkey."`
- **Tech Stack & Architecture**:
  - Blockchain: Ethereum, Solidity, Foundry, Thirdweb (`/blockchain`)
  - Backend: Express.js, PostgreSQL (`/backend`)
  - Frontend: Vite, React, TypeScript, Thirdweb (`/frontend`)
  - KYC: Didit integration (`https://docs.didit.me/reference/introduction`)
  - Problem/Architecture: One isolated Ethereum smart contract per election; immutable ballot transactions; two-phase elections (registration + voting); public/private/invite-only modes; live demographic & turnout analytics.

### 1.3 `SweetieBirdX/Teknofest-Frontend` (METUChain)
- **Repo URL**: `https://github.com/SweetieBirdX/Teknofest-Frontend`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/SweetieBirdX/Teknofest-Frontend/main/README.md`
- **Metadata**: 0 stars, primary language JavaScript, pushed/updated Sep 13, 2025
- **Project / Team**: **METUChain Drone Simülasyonu** — `Takım ID: 736026`, `Başvuru ID: 3614435` (owner `@SweetieBirdX`)
- **Year / Category / Status (verbatim)**:
  - `"METUChain Drone Simülasyonu / Blokzincir Destekli İHA/SİHA ve Orijin Takip Sistemi / 2025 Teknofest Blokzincir Yarışması / Takım ID: 736026 / Başvuru ID: 3614435"`
- **Tech Stack & Architecture**:
  - Frontend simulation repo: React, Vite, TailwindCSS, React Router, Leaflet & React-Leaflet (`DroneSimulator.js`, `DroneDataAPI.js`, live map, 2Hz flight log history, anomaly control panel, drone part supplier/serial/assembly origin tracking). Note: blockchain contracts/backend live outside this frontend repo.

### 1.4 `sadikbilal/nullid-zk-identity` (Team ZeroTrace)
- **Repo URL**: `https://github.com/sadikbilal/nullid-zk-identity`
- **Default branch & Raw README URL**: `master` — `https://raw.githubusercontent.com/sadikbilal/nullid-zk-identity/master/README.md`
- **Metadata**: 0 stars, languages: Solidity 58.8%, JavaScript 27.6%, Circom 8.7%, Shell 4.9%, updated Oct 19, 2026
- **Project / Team / University / Members**: **NullID: Zero-Knowledge Attribute Proofs** — Team **ZeroTrace** (AYZEK, **Selçuk University**): Sadık Bilal Şan (Team Captain, `@sadikbilal`), Ehlinaz Gümüş
- **Year / Category / Status (verbatim)**:
  - `"Status: TEKNOFEST 2026 Blockchain Technologies competition project (team ZeroTrace). Passed the preliminary design review with 83.33/100. Deployed and tested on the Polygon Amoy testnet."`
  - `"This is a curated public subset of a private team repository. It contains the circuits, contracts, tests and prover module. The mobile wallet, verifier kiosk, organisation portal and backend services are not included."`
- **Tech Stack & Architecture**:
  - ZK & Blockchain: Circom 2, circomlib (Poseidon, comparators), snarkjs (Groth16, BN254), Solidity 0.8.20, Hardhat (39 passing unit tests), ethers v6, Polygon Amoy
  - Circuits: `ageCheck` (14 constraints), `citizenCheck` (3 constraints), `incomeCheck`, `memberCheck` (depth-16 Poseidon Merkle tree, 8,323 constraints)
  - Contracts: `CredentialStore`, `NullIDVerifier`, `NullIDRegistry`, `*CheckVerifier.sol`
  - In-repo benchmark doc: `reports/benchmark-report.md` (31–35 ms small circuits, 431 ms `memberCheck`, ~0.7 KB proof).

### 1.5 `hasanersooz26/SafeIdent-Wallet-Showcase`
- **Repo URL**: `https://github.com/hasanersooz26/SafeIdent-Wallet-Showcase`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/hasanersooz26/SafeIdent-Wallet-Showcase/main/README.md`
- **Metadata**: 0 stars, pushed/updated Oct 5, 2026; topics: `blockchain`, `digital-identity`, `expo`, `privacy`, `solidity`, `typescript`, `verifiable-credentials`, `zero-knowledge-proofs`
- **Project / Developer**: **SafeIdent Wallet** — Hasan Ersöz (`@hasanersooz26`, Computer Engineering student; showcase repo with private source)
- **Year / Category / Status (verbatim)**:
  - `"SafeIdent Wallet; kullanıcıların kimlik bilgilerini merkezi bir profilde açığa çıkarmadan taşımasını, doğrulanabilir credential almasını ve gerektiğinde yalnızca gerekli sonucu kanıtlamasını hedefleyen bir TEKNOFEST 2026 Blokzincir Yarışması MVP'sidir."`
  - `"Kaynak kod, yarışma süreci nedeniyle özel depoda tutuluyor."`
- **Tech Stack & Architecture**:
  - Blockchain & ZKP: Solidity, Foundry, viem, Anvil (Sepolia prep, no public deployment), Circom, snarkjs (Groth16 18+ proof), EIP-712 2-of-3 guardian wallet rotation/social recovery, SAFE/WARNING/RISKY transfer preflight
  - Credentials: W3C VCDM 2.0, `vc+jwt`, Ed25519/EdDSA, RFC 8785, salted commitments on-chain
  - App/API: Expo / React Native (TypeScript), TypeScript Institution Web UI, Node.js, Fastify, Prisma, PostgreSQL; CI + Slither. Claims 11/11 unified local scenario passes.
- **Files/Links**: `SECURITY.md`, LinkedIn linked in README.

### 1.6 `yorulmazkagan/CryptoTEK`
- **Repo URL**: `https://github.com/yorulmazkagan/CryptoTEK`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/yorulmazkagan/CryptoTEK/main/README.md`
- **Metadata**: 0 stars, primary language Python (44.5 KB README; multi-language Rust + Solidity + Python), pushed/updated Sep 20, 2026
- **Project / Team / Members**: **Q-ADAPTIVE (AI Guardian)** — Team **CryptoTEK**: Eray (Cryptography Core Lead), Kağan (AI / ZK Constraints Engineer), Tuna (Smart Contract Architect)
- **Year / Category / Status (verbatim)**:
  - Badge: `TEKNOFEST-2026-Blockchain Track`
  - Footer: `"**Q-ADAPTIVE (AI Guardian)** · Team CryptoTEK · TEKNOFEST 2026 Blockchain Track"`
- **Tech Stack & Architecture**:
  - Post-quantum ERC-4337 Account Abstraction Moving Target Defense against Harvest Now, Decrypt Later (HNDL):
  - Stage 1 (AI): Python, ONNX Runtime, Isolation Forest (300 trees, 3 behavioral features) + Sliding Window Dynamic Threshold Calibrator + Platt scaling, FastAPI (`Q-Adaptive-AI`)
  - Stage 2/3 (ZK): Rust **Winterfell ZK-STARK** prover & AIR (`Q-Adaptive-ZK`, ~3.7–4.2 KB proof, ~98.2% L2 calldata savings vs 50 ML-DSA/NIST FIPS 204 signatures)
  - Stage 4 (On-chain): EVM Solidity ERC-4337 (`QAdaptiveAccount.sol`, `QAdaptiveAICore.sol`, `QAdaptivePaymaster.sol`, `IWinterfellVerifier`), ~148k gas `verifyProof`, 244 automated tests (Rust 61, Solidity 146, parity 9, attestation 18, API-contract 10).

### 1.7 `Erhan5570/Organ_Nakli_Digital_Twin`
- **Repo URL**: `https://github.com/Erhan5570/Organ_Nakli_Digital_Twin`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/Erhan5570/Organ_Nakli_Digital_Twin/main/README.md` (boilerplate Hardhat 3; actual project docs in `docs/README.md`, `docs/architecture.md`, `docs/blockchain-design.md`, `docs/demo-scenario.md`, `docs/geth-rootchain.md`)
- **Metadata**: 0 stars; TypeScript 79.4%, JS 10.0%, Solidity 7.8%, PowerShell 1.7%, Other 1.1%; updated Jul 13, 2026
- **Project / Team**: **GRAVITON / Organ Nakli Digital Twin Platform** (`@Erhan5570`)
- **Year / Category / Status (verbatim)**:
  - About: `"Teknofest PSR - Organ nakli blockchain + GRAVITON digital twin simülasyon platformu"`
  - `docs/demo-scenario.md`: `"PSR günü adım adım demo senaryosu"` (Preliminary Design Review / Ön Tasarım Raporu stage, 2026)
- **Tech Stack & Architecture**:
  - Blockchain: Private Ethereum **Go-Ethereum (Geth) PoA**, Solidity (`AccessControlRegistry.sol`, `Registry.sol`), Hardhat 3 + viem (`ViemBlockchainGateway`), SIWE auth
  - Storage: Real IPFS + AES-256 encryption gateway (encrypted sensitive donor data off-chain; CID + SHA/keccak hash + non-sensitive organ/blood metadata on-chain)
  - Backend/Frontend/Twin: Express + TypeScript, XState FSM (`PENDING -> APPROVED -> MATCHED -> IN_TRANSPORT -> ARRIVED -> TRANSPLANTED | CANCELLED`), Next.js + Tailwind + shadcn/ui, Supabase persistence.

### 1.8 `sacelikk/Chain_Force_Teknofest`
- **Repo URL**: `https://github.com/sacelikk/Chain_Force_Teknofest`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/sacelikk/Chain_Force_Teknofest/main/README.md`
- **Metadata**: 1 star, primary language Python (codebase includes `contracts/`, `circuits/`, `backend/`, `frontend/`, `ignition/`, `setup_zkp.ps1`, `circom.exe`), pushed Sep 26, 2026, updated Oct 1, 2026
- **Project**: **Chain_Force — Decentralized Credential Verification System (TEKNOFEST)** (owner `@sacelikk`)
- **Year / Category / Status (verbatim)**:
  - `"# Chain_Force — Decentralized Credential Verification System (TEKNOFEST)"`
  - `"Note: The source code and contract artifacts are partially maintained under competition confidentiality."`
- **Tech Stack & Architecture**:
  - Blockchain/ZKP: Solidity, Hardhat, OpenZeppelin (dynamic NFT/academic credential logic + RBAC), EVM, Circom ZKP (`circuits/`, `setup_zkp.ps1` present in repo tree)
  - Backend/DB/Frontend: Node.js, Express REST APIs, MongoDB, `frontend/`.

### 1.9 `mertosteron/AgroChain`
- **Repo URL**: `https://github.com/mertosteron/AgroChain`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/mertosteron/AgroChain/main/README.md`
- **Metadata**: 0 stars; Python 32.5%, Go 31.0%, Java 24.4%, Shell 5.7%, JS 4.2%, HTML 1.1%; pushed/updated Sep 28, 2026
- **Project / Developer**: **AgroChain** — Mert Semih Şener (`@mertosteron`)
- **Year / Category / Status (verbatim)**:
  - About: `"AgroChain, tarımsal ürünlerin (bu pilotta domates) üreticiden tüketiciye kadar olan yolculuğunu blok zinciri üzerinde şeffaf ve değiştirilemez biçimde kaydeden bir TEKNOFEST pilot projesidir."`
  - README: `"TEKNOFEST agricultural traceability pilot using Hyperledger Fabric."` and `"Stage 8 teslim paketi: kurulum rehberi, sabit iki demo senaryosu, mimari, 12 slaytlık PPTX, üç dakikalık akış ve bağımsız çevrimdışı HTML."`
- **Tech Stack & Architecture**:
  - Blockchain: **Hyperledger Fabric** (4 organization peers, 3 Raft orderers, TLS `agrochannel`, 3 Private Data Collections, Go chaincode)
  - Backend/UI: Spring Boot API + Java Fabric Gateway, Python test suite, Turkish actor/inspector & consumer QR UI (`http://localhost:8080`). Institutional data explicitly simulated; local Fabric transactions real.
- **In-repo docs**: `ARCHITECTURE.md`, `docs/STAGE2_REPORT.md`–`STAGE6_UI.md`, `chaincode/agrochain/README.md`, `backend/README.md`.

### 1.10 `KeremYagiz124/ChainLance-Teknofest`
- **Repo URL**: `https://github.com/KeremYagiz124/ChainLance-Teknofest`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/KeremYagiz124/ChainLance-Teknofest/main/README.md`
- **Metadata**: 1 star, primary language JavaScript, pushed Aug 4, 2025, updated Aug 14, 2026
- **Project / Team**: **ChainLance - Web3 Freelance Platform** (`@KeremYagiz124`)
- **Year / Status (verbatim)**:
  - `"© 2025 ChainLance-Teknofest. Tüm hakları saklıdır."` (no explicit placement/stage claimed)
- **Tech Stack & Architecture**:
  - Blockchain/Storage: Solidity (`Escrow.sol`, `DisputeOracle.sol`, `ChainLanceToken.sol`), Hardhat, Ethers.js, OpenZeppelin, IPFS
  - Backend/AI: Node.js, Express.js, MongoDB, Redis, Socket.io, JWT, OpenAI API, Natural/Compromise/Sentiment/Node-NLP
  - Frontend/Infra: React 19, Tailwind CSS, Framer Motion, Docker Compose, Nginx.

### 1.11 `bahattinyunus/teknofest_blokzincir`
- **Repo URL**: `https://github.com/bahattinyunus/teknofest_blokzincir`
- **Default branch & Raw README URL**: `main` — `https://raw.githubusercontent.com/bahattinyunus/teknofest_blokzincir/main/README.md`
- **Metadata**: 3 stars; JavaScript 50.0%, Solidity 30.7%, HTML 18.6%, CSS 0.7%; MIT license; updated Dec 11, 2026
- **Project / Author**: **Block-Architect-TR: TEKNOFEST Kurumsal Blokzinciri Referans Mimarisi** — Bahattin Yunus Çetin (`@bahattinyunus`, Arat Dynamics, Trabzon / Of)
- **Year / Category (verbatim)**:
  - Badges: `TEKNOFEST 2025 | 2026`, `Kategori: Blokzinciri`, `TEKNOFEST 2026`
  - README: `"Block-Architect-TR, TEKNOFEST Blokzinciri Yarışması standartlarında tasarlanmış; Sıfır Güven (Zero Trust Architecture) prensipleri üzerine inşa edilen kurumsal düzeyde bir blokzinciri... referans platformudur."`
- **Tech Stack & Architecture**:
  - 14 Solidity 0.8.20 contracts (`BlockArchitectCore`, `IdentityRegistry`, `SupplyChainTracker`, `ZKProofVerifier`, `JuryScoringProtocol`, `TeknofestBadgeNFT` EIP-5192, `TelemetryOracleHub`, `TeknofestPaymaster` ERC-4337, `TeknofestRollupSettlement`, `VerifiableStorageRegistry`, `MultiSigTimelockVault`, `CrossChainBridgeAnchor`, `TeknofestToken`, `GovernanceDAO`), Hardhat, Node.js SDK/REST API/CLI, 15-tab HTML/CSS/JS Web3 console, 41/41 custom tests.
- **In-repo docs**: `docs/ARCHITECTURE.md`, `docs/WHITE_PAPER.md`, `docs/API_REFERENCE.md`.

### 1.12 `dev-fatih/quantum-baslangic` & `60nisanurbas-web/quantum-baslangic`
- **Repo URLs**: `https://github.com/dev-fatih/quantum-baslangic` and `https://github.com/60nisanurbas-web/quantum-baslangic`
- **Default branch & Raw README URLs**: `main` — `https://raw.githubusercontent.com/dev-fatih/quantum-baslangic/main/README.md` and `https://raw.githubusercontent.com/60nisanurbas-web/quantum-baslangic/main/README.md`
- **Metadata**: Both 0 stars, JavaScript, pushed/updated Nov 27, 2026
- **Project / Team**: **Quantum Team** Teknofest Club Blockchain Team orientation/study repositories (`dev-fatih` & `60nisanurbas-web`)
- **Verbatim**: `"Bu depo, QuantumTeam Teknofest Kulübü Blokzincir Takımı oryantasyon süreci boyunca hazırladığım araştırma notlarını ve uygulamalı çalışmaları bir arada tutmak için oluşturulmuştur."` (`QuantumKayit.sol` Sepolia test contract `0x81Dd700C459BF2806A1B5F2a349c89f0106A9036`, `BlockChainKayitV3.sol`, `etkinlik-dAPP`).

---

## 2. Preliminary Lead Matches & Adjacent TEKNOFEST Blockchain-Related Repos

### 2.1 `RuzgarErik/turkeyfoodpassport-app` (2022)
- **Repo URL**: `https://github.com/RuzgarErik/turkeyfoodpassport-app`
- **Default branch & Raw README URL**: `master` — `https://raw.githubusercontent.com/RuzgarErik/turkeyfoodpassport-app/master/README.md`
- **Metadata**: 0 stars, JavaScript (React Native / Expo), pushed Aug 29, 2022
- **Claimed Status (verbatim)**: `"⚠ Bu Proje Teknofest ve T3 Vakfı Tarafından Maddi Destek Almıştır ⚠"` (Note: TEKNOFEST / T3 Foundation financial support for an NFT/blockchain wallet app for Turkish geographically-indicated foods; does not explicitly specify the Blokzincir Yarışması track.)
- **Links**: `https://ruzgarerik.com/yemekpasaportu/`

### 2.2 Preliminary Lead Matches (from your 2024–2026 list)
- **2024 `Chain Prices`** -> **`CagatayAkkas/Chain-Prices`** (`https://github.com/CagatayAkkas/Chain-Prices`, branch `main`, raw `https://raw.githubusercontent.com/CagatayAkkas/Chain-Prices/main/README.md`, 0 stars, 2 forks, JavaScript, pushed/updated Jan 9, 2026). Contains `chain-prices-backend/` and `chain-prices-frontend/` (README screenshots dated `SCR-20240607-*` link to `emrebdr/chain-prices-backend`, which returns HTTP 404). Stack: Polygon Network, Hardhat, Solidity, PostgreSQL, React, Redux Toolkit, Axios, Material UI, AG-Grid, Docker. *Caveat*: README does not mention TEKNOFEST.
- **2024 `ArticleChain`** -> **`KutayKaan/ArticleChain-FrontEnd`** (`main`, 0 stars, JS, updated Sep 30, 2024, `homepage: https://article-chain.com/`, React 18 + Firebase + Bootstrap) & **`dev-zgr/ArticleChainFrontEnd`** (`master`, updated Mar 11, 2024). Both have generic Create React App READMEs with no TEKNOFEST or blockchain details inside.
- **2025 `BanüChain`** -> **`iusserhat/BanuChainHO`** (`main`, pushed May 31, 2025). Name matches `BanuChain`, but contains no `README.md`, `readme.md`, or `package.json`.
- **2025 `METUChain` & `Quantum`** -> Matched above (`SweetieBirdX/Teknofest-Frontend` and `quantum-baslangic` repos).

### 2.3 Other TEKNOFEST Categories (Distinguished to Avoid Misattribution)
- **`malikovziya/eco-fraction-final`** (and `fidankarimova/eco-fraction`): **Eco-Fraction** by Takım **VoltLedger** (Takım ID `932890`) — explicitly `"Teknofest Finansal Teknolojiler Yarışması"` (not Blokzincir Yarışması), though it uses 8 Solidity contracts / ERC-1155 on Polygon-compatible EVM + MQTT/Kafka + XGBoost/LSTM.
- **`Ferhtbydr269/agrishield-web`**: **AgriShield** — explicitly `"TEKNOFEST 2026 Finansal Teknolojiler finali (AlgoVest)"` (parametric drought insurance with simulated blockchain record).
- **`OmerAltundagX/Stellar-Sentry`**: Stellar/Soroban TTL monitoring dashboard by Ömer Altundağ (METU); mentions `"experience in Avalanche and TEKNOFEST hackathons"` only in author bio.
- **`bahattinyunus/teknofest_cevre_ve_enerji`**: TEKNOFEST Çevre ve Enerji Teknolojileri Yarışması.
- **`beyziki/personacore`**: TÜBİTAK 2242 / TEKNOFEST 2025 modular mobile identity hardware concept.
- Non-blockchain TEKNOFEST hits inspected & excluded: `efsayilmaz/nema` (AI public docs), `kocaemre/teknofest-hackathon` (Sekase investment map), `Ahmetoyann/EntropyHub_A` (Chaos RNG), `SeferCinar/awasome-teknofest` (resource list).

---

## 3. Queries & Leads With Zero GitHub Repo Matches
- **Year/Org queries with 0 matches**: `teknofest 2022 blockchain`, `teknofest 2022 blokzincir`, `teknofest 2023 blockchain`, `teknofest 2023 blokzincir`, `"b3lab" teknofest`, `b3lab teknofest in:readme`, `https://github.com/orgs/TEKNOFEST-YARISMALAR/repositories` (HTTP 404).
- **Preliminary leads with 0 relevant GitHub matches**: `İZCİ`/`izci`, `KTUN Firmo`, `KLY Network`, `Inspiration Inc`, `InnovateX`, `R2Y Blokzincir`, `saublockchain`, `Kampüs Cüzdanım`, `BlokKurdu`, `Tomblok` (2 unrelated repos), `BlockLabs`, `Asic`, `VigilChain`, `Gazali Kepenç`, `SiberTEPE`, `MetaDipGuard`, `BlockSisters`.

---
*Ready for the full official 2022–2026 team/project rosters for the targeted second pass!*

--- MESSAGE (line 164) ---
COMPLETED / TASK_COMPLETED

Completed the targeted second-pass search across `github.com` and `raw.githubusercontent.com` for all 2024, 2025, and 2026 official Finalist & Award-winning teams provided by Agent 1.

---

## 1. Newly Discovered Relevant Repositories (Second Pass)

### 1.1 `AbdulrazakZakieh/HealthchainDS` (2025 Finalist Team: `HealthChainDS`)
- **Repo URL**: `https://github.com/AbdulrazakZakieh/HealthchainDS`
- **Default branch**: `main`
- **Exact raw README URL**: `https://raw.githubusercontent.com/AbdulrazakZakieh/HealthchainDS/main/readme.md` (lowercase `readme.md`, 8,511 chars; also has `ZKP/readme.md`)
- **Stars / Forks**: 1 star / 0 forks
- **Primary languages**: JavaScript (53.5%), HTML (23.9%), CSS (9.9%), Python (8.5%), Solidity (4.2%)
- **Last updated**: June 30, 2025 (`bf86a5a` — *"Added proof generation"*)
- **Project name**: **HealthChainDS: Sağlık Hizmetleri için Blokzincir Tabanlı Bağış Sistemi**
- **Team / Contributors**: `AbdulrazakZakieh` (Abdul razak Zakieh, Turkey — `https://abdulrazakzakieh.com/`), `Kaan-1` (no university or explicit TEKNOFEST placement string is written in `readme.md`).
- **Claimed year / category / status**: Not explicitly stated verbatim in `readme.md`; timestamps (`Jun 3–30, 2025`) align with the **2025** TEKNOFEST cycle.
- **Blockchain / DLT & Full Tech Stack**:
  - **Smart Contracts**: Solidity (`SmartContracts/contracts/Campaign.sol`, `CampaignManager.sol`), Truffle (`truffle compile` / `truffle migrate --network development`), Ganache (local RPC `http://127.0.0.1:7545`, Chain ID 1337), MetaMask (`Web3/campaignManager.js`, `Web3/campaign.js`).
  - **ZKP**: ZoKrates (`zokrates_salary_proof/salary_check.zok`, `ZKP/generate_proof.py` calling `zokrates compile` to generate and verify a zk-SNARK proof that `salary < threshold` without revealing patient salary).
  - **AI / Document Analysis**: Python + OpenAI Vision/LLM API (`openai`, `python-dotenv` in `requirements.txt`; `AI/parse_document.py`, `AI/document_analyzer_gui.py` using `tkinter` GUI to extract `Ad Soyad`, `Maaş (₺)`, and `Orijinallik Skoru`).
  - **Frontend**: Static HTML/CSS/JS (`index.html`, `campaigns.html`, `create_campaign.html`, `campaign_details.html`, `assets/js/`, `assets/css/`), served via `npx http-server`.
- **Architecture & Problem Solved**: A decentralized autonomous organization (DAO)-oriented medical crowdfunding and donation platform designed to reduce fraud and opacity in healthcare fundraising. Verified medical institutions sign and initiate campaigns; an LLM parses patient financial documents and passes income data to a ZoKrates zk-SNARK circuit to prove financial need privately; donors fund campaigns, verified doctors/admins/patients co-sign fund withdrawals, and smart contracts handle automated refunds if campaign targets are not met.
- **Demo / PDF links in README**: None (only external links to Ganache and MetaMask downloads).

---

### 1.2 `firatblockchain/Sui-Workshop-Battle` (2025 Finalist Organization: `Fırat Blockchain`)
- **Repo URL**: `https://github.com/firatblockchain/Sui-Workshop-Battle`
- **Default branch**: `main`
- **Exact raw README URL**: `https://raw.githubusercontent.com/firatblockchain/Sui-Workshop-Battle/main/README.md` (3,634 chars)
- **Stars / Forks**: 1 star / 0 forks (Public template)
- **Primary languages**: TypeScript (85.4%), Move (11.1%), CSS (1.7%), Other (1.8%)
- **Last updated**: August 26, 2026 (`aaad334`)
- **Contributor**: `merndvlper` (Musa Eren)
- **Org check (`github.com/orgs/firatblockchain/repositories`)**: Only 1 public repository exists under the `firatblockchain` organization (`Sui-Workshop-Battle`).
- **About / Relevance Note**: Described as *"Votejoy is a Web3 application developed for the Sui Workshop Battle organized by Fırat Blockchain"* (Sui Move `votejoy.move` smart contract + React/Vite/TailwindCSS/`@mysten/dapp-kit`/`@mysten/sui`/React Query frontend for NFT minting and leaderboard voting). It is a community workshop repo belonging to the **Fırat Blockchain** organization rather than their TEKNOFEST competition submission repo (which is not public on GitHub).

---

## 2. Confirmation of Previously Found Repos Matching Agent 1's 2026 Roster

Already inspected in detail in the first pass, now confirmed against Agent 1's official 2026 Final rankings:
1. **2026 Final #27 — `Graviton` (Sakarya Uygulamalı Bilimler Üniversitesi, 59.83)** → **`Erhan5570/Organ_Nakli_Digital_Twin`** (`https://github.com/Erhan5570/Organ_Nakli_Digital_Twin`, branch `main`, About: `"Teknofest PSR - Organ nakli blockchain + GRAVITON digital twin simülasyon platformu"`). Re-verified via `Graviton teknofest` search (only 1 matching repo on GitHub).
2. **2026 Final #30 — `CryptoTEK` (İstanbul Bilgi Üniversitesi, 48.10)** → **`yorulmazkagan/CryptoTEK`** (`https://github.com/yorulmazkagan/CryptoTEK`, branch `main`, Team CryptoTEK: Eray, Kağan, Tuna — Q-ADAPTIVE AI Guardian + Rust Winterfell ZK-STARK + ERC-4337 Account Abstraction).

---

## 3. Roster Teams Checked with Zero Matching TEKNOFEST / Turkish Blockchain Repos

All remaining teams from the 2024, 2025, and 2026 rosters were searched on `github.com/search?type=repositories`. Disambiguated false positives inspected via `raw.githubusercontent.com` / `github.com` are noted below:

- **2024 Finalists (0 relevant public repos found)**:
  `Hash Korsanları`, `Trilemma`, `TAU Blockchain` (only unrelated `tau-blockchain-course` repos), `SolvayFest`, `YAZGİT Feza`, `WEAR`, `Sakarya Blok Zincir`, `Çukurova Blockchain`, `Paymonia`, `Asic Web3`, `Blocktech`, `Zincir Gözetim`, `CHAINGUARD`, `THE GROUPCHAIN`, `MedicineChain` (only unrelated `Krishnapushpan/Medicinechain`, `dutraa/medicinechain`), `MOBİ`, `Bloksoft`, `EruChain Team`, `DijiMinds`, `robATA-M` (only unrelated `yangliu0238-lgtm/robata-mjpeg-player`).
- **2025 Finalists (other than `HealthChainDS` and `Fırat Blockchain` org above — 0 relevant public repos found)**:
  `SauBlockchain`, `SDÜ-ABTİ EVOLON` / `EVOLON` (only unrelated `ChrisF93/Evolon`, `KDG-Evolon/Evolon`, etc.), `wired`, `EvoGenius`, `grit`, `HomeChain`, `Digistory`, `ColdLedger`, `ArfDEV`, `Kapsül Flowpass`, `IZTECH CHAIN`, `Altaylar'dan Tuna'ya`, `OnayNet`, `MERGEN`, `UDİ`, `AeroChain`, `QChainX`, `İtimad` (`hasanablak/itimadder-2` verified as an unrelated 2022 WordPress site), `CreatorsVerse` (`wiinc355/creatorsverse_project` verified as Derrick Woodall's WEB103 prework CRUD app).
- **2026 Finalists (other than `Graviton` and `CryptoTEK` above — 0 relevant public repos found)**:
  `Privedge` (`smartcameras/PrivEdge` verified as an unrelated 2020 IEEE TIFS ML privacy paper repo), `Zero-K`, `ITU VCAMP Blockchain`, `DumaX`, `KTUchain`, `ECOTECH`, `EPOCHCHAIN` (`L1rul1n/epochChain_AICrediLend` verified as an unrelated Chinese AI DeFi lending repo), `BHOSec`, `SÜDEV`, `SILSILE`, `Brixen Labs`, `Tufandag BHOS`, `Nodexis`, `METU BC`, `SIGNUM-42.32`, `METUChain Qore`, `CyberQalxan`, `Node 1641`, `Genç STEM`, `Blockchain ve Gelecek`.