# DECO on Sei Giga

DECO is deployed on the **Sei Giga testnet** (chain ID **1330**). This repository records the deployment proof and a step-by-step guide to claim test SEI, deploy, and verify a contract on Sei Giga.

> Testnet only. Test SEI has no monetary value. This deployment does **not** promise any airdrop, points, or snapshot — none is stated or implied. Testnet resets can delete contracts, balances, and history, so treat every address and transaction here as disposable testnet state.

## Deployment

| Item | Value |
| --- | --- |
| Network | Sei Giga testnet |
| Chain ID | `1330` |
| Contract | [`0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783`](https://giga.seistream.app/address/0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783) |
| Explorer | https://giga.seistream.app/address/0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783 |
| Faucet transaction | https://giga.seistream.app/tx/0x5cbb636f24f963e0f0c9328cf8509143b6b9b16a8ec750f73dabdf7a44f86cae |
| Deploy transaction | https://giga.seistream.app/tx/0x2e6cdcfcc9b3a59ec385e24a681317867e1dac2a84a13b37f4ec351e1350df62 |
| Deploy gas used | `894817` |
| Deploy cost | `0.001789634` test SEI |
| Balance after deploy | `99.998210366` test SEI |
| Docs | https://docs.sei.io/giga/testnet |
| Faucet | https://faucet.giga-testnet-1.platform.sei.io |
| RPC | https://rpc.giga-testnet-1.platform.sei.io |

## Step by step: claim, deploy, verify

### 1. Add the network

Add Sei Giga testnet to your wallet (or use it directly in your tooling):

- Chain ID: `1330`
- RPC URL: `https://rpc.giga-testnet-1.platform.sei.io`
- Explorer: https://giga.seistream.app
- Reference docs: https://docs.sei.io/giga/testnet

### 2. Claim test SEI from the faucet

1. Open the faucet: https://faucet.giga-testnet-1.platform.sei.io
2. Enter your testnet wallet address and complete any checks the faucet presents.
3. Submit the claim and wait for confirmation.
4. Confirm the balance arrived in your wallet or on the explorer (https://giga.seistream.app).

Our faucet claim transaction:
https://giga.seistream.app/tx/0x5cbb636f24f963e0f0c9328cf8509143b6b9b16a8ec750f73dabdf7a44f86cae

### 3. Deploy the contract

1. Compile the DECO contract source with your usual EVM toolchain (Solidity compiler compatible with the source in this repo's summary files).
2. Point your deploy script or wallet at chain ID `1330` using RPC `https://rpc.giga-testnet-1.platform.sei.io`.
3. Deploy from the funded testnet account and confirm the transaction in your wallet.
4. Record the contract address and transaction hash from the receipt.

Our deploy transaction:
https://giga.seistream.app/tx/0x2e6cdcfcc9b3a59ec385e24a681317867e1dac2a84a13b37f4ec351e1350df62

It used `894817` gas, cost `0.001789634` test SEI, and left a balance of `99.998210366` test SEI.

### 4. Verify on the explorer

1. Open the contract on the explorer: https://giga.seistream.app/address/0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783
2. Check the contract creation transaction matches the deploy transaction above.
3. If the explorer offers source verification, submit the same compiler version, optimization settings, and constructor arguments used at deploy time, then confirm the verified badge / readable source appears.
4. Re-check after any testnet reset — a reset deletes the contract and its history, and the deployment must be repeated.

## Files in this repo

- `README.md` — this guide and deployment record.
- `CONTRACT.md` — contract and deployment summary.
- `HARNESS.md` — claim / deploy / verify harness summary (network config, steps, and checks). No secrets, keys, or seed phrases are stored in this repository.

## Notes

- No airdrop, points, or snapshot is promised by this testnet deployment.
- A testnet reset deletes contracts, balances, and transaction history.
- Never use a mainnet wallet or real funds for testnet experiments; use a dedicated testnet account.

## Built with Muse

Built with [Muse](https://muse.ai). Invite code: `3TPA8I` — redeem it in Muse under **Settings > Redeem referral code**.
