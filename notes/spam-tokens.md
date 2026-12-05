# Spam Tokens Observed Across Wallets

Documented from public blockchain explorers and wallet screenshots (November–December 2026). All data is observational. No private keys, seeds, or personal allegations are included.

## Summary of Patterns
Multiple addresses received unsolicited spam / airdrop tokens. Common traits:
- Fake or inflated displayed balances with $0 real value or tiny dollar amounts
- Phishing text embedded in token names or metadata (e.g. t.ly links, "Redeem within", seed-phrase bait NFTs)
- Very low or dust ETH/SOL balances
- Tokens flagged as suspicious by Blockaid or similar tools
- Recent airdrops of brand-new tokens (days old) with low liquidity and high concentration
- Duplicate or near-identical token names appearing with different balances

**Safety rule:** Do not interact with, approve, swap, claim, or click links on unknown tokens. Hide them in the wallet UI.

## Observed Addresses & Examples (from screenshots)

### Base / Ethereum
- `0x791793802C7d121489114031d22f0A7b97220f4D`
  - Dust ETH, 43 tokens at $0 value
  - Basename: gaimchng3rjacob6.base.eth
  - Funded by edenkeysecurity.base.eth (~2 years ago)
  - Spam examples: SHIB with t.ly/uSHIB phishing text

- `0x7712A63e9bB2D535922137971588fA22C2C1e2a1`
  - 0 ETH, ~50 tokens (~$0.03)
  - Basename: termite13.base.eth
  - Funded by hoeassbitch.base.eth (~2 years ago)
  - Spam: SHIB phishing, GENESIS via ERC-4337

- `0x3Fb332A587b87BF90f8399BbcbF79fCc9fdAf359`
  - Received +50,000 USDG ($0 value) on 2026-11-24

### Recent Robinhood / self-custody wallet receives (Nov 23–27, 2026)
All flagged suspicious by Blockaid:
- BONER (Boner Coin) — +74.6K on Nov 23
- cCAT (Confidential Cat Airdrop) — +9,393 on Nov 23
- BASKET — +300 and +280 on Nov 25
- SpaceXCoin — +270 on Nov 27
- WLFI (“We Literally Fuck Investors”) — +270 on Nov 27
- CROWD (Crowded) — +66 on Nov 24

### Additional Robinhood / self-custody wallet receives (December 4, 2026)
Observed in Manage crypto visibility and Holdings screens. Most show large token quantities with $0 or very small dollar values. Multiple entries of the same name with different balances are common:

- Quantum Inu / QI (60000 QI and 256 QI)
- Santa Ai / SANTA (65000 SANTA)
- Statics (35000 STATICS and 15000 STATICS · ~$23.50)
- Warren Currency / Warren (100000 WARREN, 255 Warren, 1521 Warren · ~$9.24)
- Warren RIP Airdrop (~41755 Warren · ~$8.58)
- Yield (45000 YIELD)
- Confidential Cat Airdrop / cCAT (~9393 cCAT)
- Boner Coin / BONER (~74580 BONER)
- Flaset (60000 FLASET)
- Hooja (45000 HOOJA)
- So Did Jesus (258 Jesus and 60000000 Jesus)
- Minerva / MRV (120000 MRV and 60000 MRV)
- Pompompurin (60000 Pompom · ~$18.99)
- Texel (45000 TEXEL · ~$17.12)
- Ramcoin Hold & Earn Cash (~5927 RAM · ~$12.69)
- NVIDIA GeForce (100 NVIDIA · ~$12.51)
- BuffettCoin (~75343 BUFFETT · ~$11.11)
- ROBIN CAT / RCAT (50000 RCAT · ~$6.54)
- Pois Stake Airdrop (~11585 Pois · ~$6.04)
- 币安量化 (~18847)

### Solana
- USELESSCOIN (USELESS) — Pump.fun token, ~458k held in one wallet, low security score (32/100), thin liquidity
- Small SOL dust balances observed

### Other
- Tydro Ink Points (Ink chain) — security score 0/100, dust balance
- Just a jacket (Jacket) on BNB Chain — high transfer count, low value
- Phishing NFT bait: fake MetaMask seed-phrase images claiming a “gift” of USDT. **Never use any seed phrase shown in an NFT or airdrop.**

## Additional Notes
- Many addresses show basenames related to prior experiments (gaimchng3rjacob*, edenkey*, termite*).
- Older activity mixed with recent spam receives is common.
- Multichain views consistently show near-zero net worth outside of the spam tokens themselves.
- Spam continues to arrive in batches on self-custody wallets even with no recent interaction.

## Recommendations
1. Hide spam tokens in wallet UIs (Manage crypto visibility).
2. Revoke any unexpected approvals at revoke.cash.
3. Never connect wallets to sites linked from token metadata.
4. Treat all unsolicited airdrops as spam unless independently verified.

---
*Observational notes only. Updated from public explorer and wallet screenshots. No private information included.*
