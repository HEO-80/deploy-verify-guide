<div align="center">

<br/>

# 🚀 Deploy & Verify Guide

### From local to mainnet — step by step.

A complete guide to deploying and verifying Solidity smart contracts
on Sepolia testnet using Hardhat 3, Alchemy and Etherscan.

<br/>

[![Solidity](https://img.shields.io/badge/Solidity-0.8.28-363636?style=for-the-badge&logo=solidity&logoColor=white)](https://soliditylang.org/)
[![Hardhat](https://img.shields.io/badge/Hardhat-3.x-f7df1e?style=for-the-badge)](https://hardhat.org/)
[![Sepolia](https://img.shields.io/badge/Network-Sepolia-6f3ff5?style=for-the-badge)](https://sepolia.etherscan.io/)
[![Etherscan](https://img.shields.io/badge/Verified-Etherscan-21325b?style=for-the-badge)](https://etherscan.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-c792ea?style=for-the-badge)](LICENSE)

<br/>

> Part of the [Solidity Portfolio](https://github.com/HEO-80/solidity-portfolio) by HEO-80

</div>

---

## 📋 Overview

This guide walks through the complete deployment and verification flow
for any Solidity contract — from local compilation to verified source
code visible on Etherscan.

| Step | Action |
|------|--------|
| 1 | Set up Hardhat with Sepolia network |
| 2 | Configure Alchemy RPC endpoint |
| 3 | Add Etherscan API key |
| 4 | Deploy contract to Sepolia |
| 5 | Verify source code on Etherscan |

---

## 🔧 Requirements

- Node.js 22+
- MetaMask wallet with Sepolia ETH
- [Alchemy](https://alchemy.com) account (free RPC)
- [Etherscan](https://etherscan.io) account (free API key)
- [Sepolia faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)

---

## 🚀 Quickstart
```bash
git clone https://github.com/HEO-80/deploy-verify-guide.git
cd deploy-verify-guide
npm install
cp .env.example .env
# Fill in your keys in .env
npx hardhat build
npx hardhat deploy --network sepolia
npx hardhat verify --network sepolia DEPLOYED_ADDRESS
```

---

## 📁 Project Structure
```
deploy-verify-guide/
├── contracts/
│   └── SimpleToken.sol     # Example contract to deploy
├── ignition/
│   └── modules/
│       └── SimpleToken.js  # Deployment module
├── .env.example            # Environment variables template
├── hardhat.config.ts       # Network + verify config
├── README.md
├── STEPS.md                # Exact commands used
├── EXPLANATION.md          # How deployment and verification works
└── EXAMPLE.md              # Real-world use case
```

---

## 👤 Author

**Héctor Oviedo** — Full Stack Developer & DeFi Researcher

[![GitHub](https://img.shields.io/badge/GitHub-HEO--80-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HEO-80)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hectorob-0077b5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/hectorob)

---

<div align="center">

*Deploy once. Verify forever.*

</div>