# Explanation - Deploy & Verify Guide

## What is contract verification?

When you deploy a contract to Ethereum, only the **bytecode** is stored
on-chain — the compiled binary. Nobody can read it directly.

Verification means uploading your **original Solidity source code** to
Etherscan, which compiles it and checks it matches the deployed bytecode.
Once verified, anyone can read, audit and interact with your contract
directly from Etherscan.

## Why does it matter?

| Without verification | With verification |
|---------------------|-------------------|
| Bytecode only — unreadable | Full source code visible |
| No trust from users | Auditable by anyone |
| Cannot interact via Etherscan UI | Read/write directly on Etherscan |
| Red flag for investors | Standard for serious projects |

## How Hardhat verification works

Hardhat uses the `@nomicfoundation/hardhat-verify` plugin which:
1. Takes your contract source + compiler settings
2. Recompiles it deterministically
3. Submits it to Etherscan API
4. Etherscan confirms the bytecode matches

## What is Alchemy?

Alchemy is an RPC provider — it gives you an HTTP endpoint to connect
to Ethereum networks without running your own node. Free tier is
enough for development and testnet deployments.

## What is a .env file?

A `.env` file stores sensitive keys locally — never committed to GitHub.
It contains your wallet private key and API keys. Always add `.env`
to `.gitignore`.

## Deployment flow
```
Local machine
    │
    ├── hardhat build → compiles Solidity to bytecode
    │
    ├── hardhat deploy --network sepolia
    │       │
    │       └── sends transaction via Alchemy RPC
    │               │
    │               └── contract deployed at 0xABC...
    │
    └── hardhat verify --network sepolia 0xABC...
            │
            └── submits source to Etherscan API
                    │
                    └── ✅ Verified — source code public
```