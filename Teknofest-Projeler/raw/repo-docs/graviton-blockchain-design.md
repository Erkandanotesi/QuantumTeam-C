# Blockchain Tasarımı (Ekip Referansı)

Bu doküman `contracts/contracts/` altındaki **gerçek Solidity kaynaklarına** göre güncellenmiştir.

## Kaynak Contract'lar

| Contract | Konum |
|----------|-------|
| AccessControlRegistry | `contracts/contracts/root/AccessControlRegistry.sol` |
| Registry | `contracts/contracts/local/Registry.sol` |

## Ağ Yapılandırması

| Parametre | Değer |
|-----------|-------|
| İstemci | Go-Ethereum (Geth) |
| Ağ tipi | Private Ethereum |
| Konsensüs | Proof of Authority (PoA) |
| Geliştirme | Hardhat 3 + viem |

## Registry.sol — Donation Durumları

```solidity
enum Status { PENDING, APPROVED, REVOKED }
```

Twin durumları on-chain **tutulmaz**.

## Registry.sol — Kayıt Yapısı

```solidity
struct Donation {
    uint256 id;
    address donor;
    string cid;        // IPFS CID (IPFS/AES ekibi)
    bytes32 hash;        // şifreli veri hash'i (IPFS/AES ekibi)
    string metadata;     // organType, bloodType, donorLabel (JSON)
    Status status;
    uint256 timestamp;
}
```

## Roller (AccessControlRegistry.sol)

| Solidity Enum | Yetki |
|---------------|-------|
| CITIZEN | `createDonation()` |
| HEALTH_AUTHORITY | `approveDonation()`, `revokeDonation()` |
| HOSPITAL | `getDonation()` — yalnızca APPROVED |
| GOVERNANCE_VALIDATOR | `assignRole()`, `grantRole()` |

## Events

```solidity
event DonationCreated(uint256 indexed id, address indexed donor, string cid, bytes32 hash, uint256 timestamp);
event DonationApproved(uint256 indexed id, address indexed approvedBy, uint256 timestamp);
event DonationRevoked(uint256 indexed id, address indexed revokedBy, uint256 timestamp);
```

Simülasyon backend'i `DonationApproved` / `DonationRevoked` dinleyerek twin orchestration yapar.

## Veri Akışı (Hibrit)

```
Citizen hassas veri
    → IIpfsGateway.storeEncrypted()     # IPFS/AES ekibi
    → cid + bytes32 hash
    → Registry.createDonation(cid, hash, metadataJson)
    → Health Authority: approve / revoke
    → EventBus → Digital Twin FSM
```

## metadata JSON (On-Chain, Non-Sensitive)

```json
{
  "version": 1,
  "organType": "KIDNEY",
  "bloodType": "A+",
  "donorLabel": "ayse"
}
```

Builder: `@organ-nakli/shared` → `buildOnChainMetadata()`

## Backend Environment

```env
USE_MOCK_BLOCKCHAIN=true
REGISTRY_CONTRACT_ADDRESS=0x...    # veya DONATION_CONTRACT_ADDRESS
BLOCKCHAIN_RPC_URL=http://127.0.0.1:8545
USE_MOCK_IPFS=true                 # IPFS/AES ekibi hazır olunca false
```

## Ekip Sınırları

| Ekip | Sorumluluk | Adapter |
|------|------------|---------|
| Blockchain | Registry.sol, AccessControlRegistry.sol, deploy | `ViemBlockchainGateway` |
| IPFS/AES | Şifreleme + IPFS upload | `RealIpfsGateway` |
| Simülasyon | Twin FSM, API, frontend | `SimulationOrchestrator` |
