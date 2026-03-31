# Steps - Deploy & Verify Guide

## 1. Prerequisites
- Create account at [alchemy.com](https://alchemy.com)
- Create a new app → Network: Ethereum Sepolia → copy HTTP URL
- Create account at [etherscan.io](https://etherscan.io)
- Go to API Keys → Add → copy the key
- Get Sepolia ETH from [Google Cloud Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia)

## 2. Setup
```bash
npm init -y
npm pkg set type="module"
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox-mocha-ethers
npm install @openzeppelin/contracts dotenv
npx hardhat --init  # → Hardhat 3 → minimal
```

## 3. Configure .env
```
ALCHEMY_SEPOLIA_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
PRIVATE_KEY=0xYOUR_WALLET_PRIVATE_KEY
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_KEY
```

## 4. Configure hardhat.config.ts
```typescript
import { defineConfig, vars } from "hardhat/config";
import hardhatToolboxMochaEthers from "@nomicfoundation/hardhat-toolbox-mocha-ethers";

export default defineConfig({
  plugins: [hardhatToolboxMochaEthers],
  solidity: { version: "0.8.28" },
  networks: {
    sepolia: {
      type: "http",
      url: process.env.ALCHEMY_SEPOLIA_URL,
      accounts: [process.env.PRIVATE_KEY]
    }
  },
  verify: {
    etherscan: {
      apiKey: process.env.ETHERSCAN_API_KEY
    }
  }
});
```

## 5. Deploy
```bash
npx hardhat deploy --network sepolia
# Copy the deployed contract address
```

## 6. Verify
```bash
npx hardhat verify --network sepolia DEPLOYED_ADDRESS "Constructor arg 1" "Constructor arg 2"
```

## Result
✅ Contract deployed on Sepolia
✅ Source code verified on Etherscan
✅ Anyone can read and interact with the contract