# Claim / deploy / verify harness summary

Summary of the harness used to claim test SEI, deploy DECO, and verify the deployment on Sei Giga testnet. No secrets, private keys, or seed phrases are stored here — keep deployer keys in your wallet or a local secret store only.

## Network config

- Network: Sei Giga testnet
- Chain ID: `1330`
- RPC: `https://rpc.giga-testnet-1.platform.sei.io`
- Faucet: https://faucet.giga-testnet-1.platform.sei.io
- Explorer: https://giga.seistream.app
- Docs: https://docs.sei.io/giga/testnet

## Harness steps

1. **Claim** — request test SEI from the faucet for a dedicated testnet account; wait for the faucet transaction to confirm and check the balance on the explorer.
   - Recorded claim: https://giga.seistream.app/tx/0x5cbb636f24f963e0f0c9328cf8509143b6b9b16a8ec750f73dabdf7a44f86cae
2. **Deploy** — compile the DECO contract, deploy to chain `1330` via the RPC above from the funded account, and capture the contract address, transaction hash, gas used, and cost from the receipt.
   - Contract: `0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783`
   - Deploy tx: https://giga.seistream.app/tx/0x2e6cdcfcc9b3a59ec385e24a681317867e1dac2a84a13b37f4ec351e1350df62
   - Gas used: `894817`; cost: `0.001789634` test SEI; balance after: `99.998210366` test SEI
3. **Verify** — open the contract on the explorer, confirm the creation transaction matches, and submit source verification (compiler version, optimization, constructor args) if the explorer supports it.
   - Explorer: https://giga.seistream.app/address/0x5f1dF574015C9D044b4C9Ef658cD55aFcC13D783

## Checks

- [ ] Chain ID reported by the RPC is `1330` before sending any transaction.
- [ ] Faucet balance visible for the deployer before deploying.
- [ ] Deploy receipt status is success and the contract address has code.
- [ ] Explorer contract page shows the expected creation transaction.
- [ ] After any testnet reset, repeat claim and deploy — resets delete contracts, balances, and history.

## Disclaimers

- Testnet only; no airdrop, points, or snapshot is promised or implied.
- Use a dedicated testnet account, never a mainnet wallet with real funds.

## Built with Muse

Built with [Muse](https://muse.ai). Invite code: `3TPA8I` — redeem in **Settings > Redeem referral code**.
