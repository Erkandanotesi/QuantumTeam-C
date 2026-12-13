# Mimari Dokümantasyonu

## Proje Özeti

Organ Nakli Digital Twin Platformu, organ bağışı süreçlerinin blockchain tabanlı güvenli kayıt altına alınması ve organ taşıma yaşam döngüsünün dijital ikiz simülasyonu ile izlenmesini amaçlar.

Bu doküman **yazılım simülasyon katmanını** tanımlar. Fiziksel prototip (ESP32/HIL) kapsam dışıdır; sensör verisi `ISensorDataProvider` arayüzü ile soyutlanır.

## Katmanlar

```
┌─────────────────────────────────────────────────────────────┐
│  Frontend (Next.js + Tailwind + shadcn/ui)                  │
│  Rol tabanlı demo paneli — blockchain'e direkt erişim YOK   │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP / SSE
┌──────────────────────────▼──────────────────────────────────┐
│  Backend (Express + TypeScript)                               │
│  API Gateway, EventBus, SimulationOrchestrator                │
└──────┬───────────────────────────────┬────────────────────────┘
       │                               │
       ▼                               ▼
┌──────────────────┐         ┌─────────────────────┐
│  Digital Twin    │         │  Adapter Layer       │
│  (XState FSM)    │         │  Blockchain / IPFS   │
└──────────────────┘         └──────────┬──────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    ▼                   ▼                   ▼
              Geth PoA           Smart Contracts      IPFS + AES-256
           (Blockchain ekibi)   (Blockchain ekibi)   (IPFS/AES ekibi)
```

## İki Ayrı Durum Makinesi

| Katman | Sahip | Durumlar |
|--------|-------|----------|
| Bağış kaydı (on-chain) | Blockchain ekibi | `PENDING → APPROVED \| REVOKED` |
| Organ taşıma ikizi (simülasyon) | Simülasyon ekibi | `PENDING → APPROVED → MATCHED → IN_TRANSPORT → ARRIVED → TRANSPLANTED` ve `CANCELLED` |

Blockchain modelleri ile digital twin modelleri **birbirinden ayrıdır**. Entegrasyon noktası: `DonationApproved` event'i twin oluşturur; `DonationRevoked` event'i twin'i `CANCELLED` durumuna geçirir.

## Monorepo Yapısı

```
Organ_Nakli_Digital_Twin/
├── contracts/                    # Solidity + Hardhat (blockchain ekibi)
├── apps/
│   ├── backend/                  # Express API Gateway
│   └── frontend/                 # Next.js demo paneli
├── packages/
│   ├── shared/                   # Ortak tipler, enum'lar, DTO'lar
│   ├── digital-twin/             # XState FSM + telemetri motoru
│   └── adapters/
│       ├── blockchain/           # IBlockchainGateway + Mock + Viem
│       └── ipfs/                 # IIpfsGateway stub
├── docs/                         # Bu dokümantasyon seti
├── hardhat.config.ts
└── package.json                  # npm workspaces
```

## Roller

| Rol | Katman | Sorumluluk |
|-----|--------|------------|
| Citizen | User | Bağış kaydı oluşturur, kendi durumunu takip eder |
| Health Authority | Authority | Bağışı doğrular, APPROVED/REVOKED kararı verir |
| Hospital | Service | Onaylı kayıtları görür, eşleşme ve taşıma başlatır |
| Governance Validator | Governance + Consensus | Node yönetimi, ağ doğrulama, acil durum |

## Temel Tasarım İlkeleri

1. **Clean Architecture** — domain logic framework'ten bağımsız (`packages/digital-twin`)
2. **Service Layer** — Express route'ları doğrudan FSM'e değil servislere konuşur
3. **Dependency Injection** — gateway'ler interface üzerinden inject edilir
4. **Mock-first** — blockchain/IPFS gerçek implementasyon gelene kadar mock provider
5. **Deterministik simülasyon** — testlerde sabit seed ve manuel tick
6. **Event-driven** — `EventBus` ile donation onayı → twin oluşturma orchestration
7. **TypeScript strict mode** — tüm paketlerde zorunlu

## Sprint Sırası (Güncellenmiş)

| Sprint | Paket | Açıklama |
|--------|-------|----------|
| 0 | `docs/` | Mimari, kurallar, API sözleşmesi (bu aşama) |
| 0 | `docs/` + iskelet | Mimari, sözleşmeler, monorepo yapısı |
| 1 | `packages/shared` | Tipler, enum'lar, DTO'lar, adapter arayüzleri |
| 2 | `packages/adapters/blockchain` | Mock blockchain gateway |
| 3 | `apps/backend` | Express iskelet, route'lar, EventBus |
| 4 | `packages/digital-twin` | XState FSM, telemetri, TwinSnapshot |
| 5 | `apps/frontend` | Next.js demo paneli |
| 6 | Entegrasyon | Mock → Viem, IPFS swap, uçtan uca demo |

**Neden bu sıra?** Backend route'ları hazır olunca frontend geliştirmesi hızlanır. Mock blockchain backend'in blockchain ekibinden bağımsız çalışmasını sağlar. Digital twin FSM backend API üzerinden test edilir.

## İlgili Dokümanlar

- [system-flow.md](./system-flow.md) — uçtan uca veri akışı
- [fsm-design.md](./fsm-design.md) — digital twin durum makinesi
- [api-contract.md](./api-contract.md) — REST/SSE endpoint sözleşmesi
- [blockchain-design.md](./blockchain-design.md) — on-chain tasarım (ekip referansı)
- [simulation-rules.md](./simulation-rules.md) — organ kuralları, telemetri formülleri
- [demo-scenario.md](./demo-scenario.md) — PSR demo senaryosu
