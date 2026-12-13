<div align="center">

# 🏆 Sui Workshop Battle: Votejoy dApp

*A decentralized NFT voting and interaction platform built on the Sui blockchain.*

[![Sui](https://img.shields.io/badge/Sui-Move-blue?logo=sui)](https://sui.io/)
[![React](https://img.shields.io/badge/React-18.x-blue?logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-Ready-purple?logo=vite)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-Styled-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Enabled-3178C6?logo=typescript)](https://www.typescriptlang.org/)

</div>

---

## 📖 About The Project

**Votejoy** is a Web3 application developed for the **Sui Workshop Battle** organized by **Fırat Blockchain**. It allows users to actively participate in the ecosystem by creating (minting) their own unique NFTs, putting them up for voting, and climbing the real-time leaderboard. 

Experience the power of decentralization through seamless wallet integrations and fast on-chain interactions on the Sui network!

---

## ✨ Key Features

- 🎨 **NFT Minting (Joy):** Seamlessly mint your own customized NFTs directly into your wallet.
- 🚀 **Candidate Registration:** Elevate your NFT by registering it as a candidate in the competitive voting arena.
- 🗳️ **Voting & Leaderboard:** Cast your vote for the best candidates and watch the real-time leaderboard update instantly.
- 🔐 **Web3 Wallet Integration:** Secure and smooth interactions using `@mysten/dapp-kit` and Sui wallets.

---

## 🛠 Tech Stack

### Frontend
- **Framework:** React (TypeScript) powered by Vite
- **Styling:** TailwindCSS for modern, responsive UI
- **Web3 Integration:** `@mysten/dapp-kit` & `@mysten/sui`
- **State Management:** React Query

### Smart Contract (Backend)
- **Language:** Sui Move
- **Architecture:** `votejoy` custom package

---

## 📂 Project Structure

```text
Sui-Workshop-Battle/
├── frontend/             # React application and UI components
│   ├── src/              # React source code & hooks
│   └── package.json      # Frontend dependencies
└── move/                 # Sui Move smart contracts
    ├── sources/          # Move source code (votejoy.move, etc.)
    └── Move.toml         # Move package configuration
```

---

## ⚙️ Quick Start

Follow these steps to get the project up and running locally.

### Prerequisites
- [Node.js](https://nodejs.org/) (v16 or higher)
- [Sui CLI](https://docs.sui.io/guides/developer/getting-started/sui-install) installed and configured
- A Sui-compatible Web3 wallet (e.g., Sui Wallet, Suiet)

### 1️⃣ Smart Contract Setup (Move)

Navigate to the Move directory, build, and publish your contract to the Sui network (testnet/devnet).

```bash
cd move

# Compile the smart contract
sui move build

# Publish the contract to the network
sui client publish --gas-budget 100000000
```

> ⚠️ **Important:** After a successful deployment, the terminal will output a **Package ID** and other essential object IDs. Make sure to copy these! You will need to update the `constants.ts` (or similar config files) in the frontend with these new IDs.

### 2️⃣ Frontend Setup

Open a new terminal or navigate to the frontend directory to run the React app.

```bash
cd frontend

# Install the necessary dependencies
npm install

# Start the development server
npm run dev
```

The application will typically be running at `http://localhost:5173`. Open this URL in your browser, connect your Sui wallet, and start interacting!

---

<div align="center">
  <p>Built with ❤️ for the <b>Fırat Blockchain</b> Community</p>
</div>