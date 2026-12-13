# NullID: Zero-Knowledge Attribute Proofs

| Alan | Bilgi |
| --- | --- |
| **Yarışma Yılı & Kategori** | 2026 — Blokzincir Yarışması |
| **Durum / Derece** | ÖDR Aşamasını Geçti (9. sıra, 83.33 puan; Finalist listesine kalamadı) *(Kaynak Notu: GitHub reposu (`nullid-zk-identity`) Selçuk Üniversitesi (AYZEK) ekibi olduğunu belirtirken, LinkedIn paylaşımında Karamanoğlu Mehmetbey Üniversitesi ifadesi geçmektedir.)* |
| **Takım Adı & Üyeler / Üniversite** | AYZEK ZeroTrace | Üyeler: Sadık Bilal Şan (Kaptan), Ehlinaz Gümüş | Kurum/İl: Selçuk Üniversitesi (AYZEK) (KONYA) |
| **Kullanılan Blokzincir & Teknoloji Yığını** | Polygon Amoy Testnet • Circom 2 / circomlib (Poseidon) • snarkjs (Groth16 BN254) • Solidity 0.8.20 • Hardhat / ethers v6 • 39 Geçen Birim Testi • Benchmark Raporu (31-431 ms ispat süresi) |
| **Tema / Sektör Grubu** | Dijital Kimlik & Cüzdan (SSI / AA) |

## Proje Açıklaması

NullID, kullanıcıların yaş (`ageCheck`), vatandaşlık (`citizenCheck`), gelir (`incomeCheck`) ve üyelik (`memberCheck`, depth-16 Poseidon Merkle ağacı) niteliklerini kişisel veriyi ifşa etmeden Zero-Knowledge Proof (Circom 2 + snarkjs Groth16 BN254) ile doğrulayıp Polygon Amoy Testnet üzerinde kanıtlayan gizlilik odaklı dijital kimlik sistemidir.

## Teknik Mimari, Jüri / Post-Mortem Notları

Kullanıcıların yaş (`ageCheck`), vatandaşlık (`citizenCheck`), gelir (`incomeCheck`) ve üyelik (`memberCheck`, depth-16 Poseidon Merkle ağacı) niteliklerini kişisel veriyi ifşa etmeden ZK ispatıyla doğruladığı sistem. ÖDR'de 83,33 puanla Türkiye 9.'su olarak Proje Sunum aşamasına geçmiş ancak 30 kişilik finale kalamamıştır.

Resmi Aşama Puanları: ÖDR: 9. sıra (83,33 puan).

## Bağlantılar ve Kaynaklar

- **GitHub Deposu:** [https://github.com/sadikbilal/nullid-zk-identity](https://github.com/sadikbilal/nullid-zk-identity)
- **Yerel İndirilen README:** [2026-blokzincir/ayzek-zerotrace-README.md](../../../readmes/2026-blokzincir/ayzek-zerotrace-README.md)
- **Takım Portföyü / Sosyal Medya / Blog:** [https://www.linkedin.com/search/results/content/?keywords=NullID%20ZeroTrace%20TEKNOFEST](https://www.linkedin.com/search/results/content/?keywords=NullID%20ZeroTrace%20TEKNOFEST)
- **Resmi TEKNOFEST Kaynağı:** [https://cdn.t3kys.com/media/uploads/2026/05/05/iZyVmTetFnEsPoKfPdRfd8PzSc11WEKd.pdf](https://cdn.t3kys.com/media/uploads/2026/05/05/iZyVmTetFnEsPoKfPdRfd8PzSc11WEKd.pdf)
