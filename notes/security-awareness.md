# Security Awareness — EdenKey Universe

**Public Summary**  
EdenKey Universe is built with a deliberate focus on security, awareness, and protecting people who explore crypto and digital systems.

This page shares high-level principles and observations. It is not the internal threat model. Full technical details remain private.

## Core Principles

- **Never trust unsolicited gifts.** Fake seed phrases, “claim your reward” tokens, and phishing NFTs are common. Legitimate services never ask you to enter a seed phrase that appeared in an airdrop or message.
- **Spam tokens are normal.** Many wallets receive tokens with inflated balances or phishing text. They are usually worthless. The risk comes from interacting with them (approving, swapping, or clicking links), not from simply holding them.
- **Protect recovery methods.** Strong, unique passwords, 2FA or passkeys, and verified recovery contacts reduce the chance of permanent account loss.
- **Hardware wallets and least privilege.** Significant funds belong on hardware wallets. API keys and permissions should be scoped to the minimum required.
- **Observe and document.** Real-world patterns (spam airdrops, phishing attempts, suspicious sign-ins) are worth recording so they can be recognized and avoided.

## Common Patterns We Watch For

- Tokens with phishing URLs or “redeem” language in the name
- Fake MetaMask-style seed-phrase images promising USDT or other rewards
- Dust balances paired with large numbers of $0-value tokens
- Unexpected token approvals or connections to unknown sites
- Account alerts for new sign-ins or recovery changes

## Practical Habits

1. Hide spam tokens in wallet UIs instead of interacting with them.
2. Revoke unused token approvals periodically (tools such as revoke.cash).
3. Never enter a seed phrase that appeared in an NFT, airdrop, email, or website.
4. Use hardware wallets for meaningful amounts.
5. Enable the strongest available authentication on accounts that matter.
6. Treat all unsolicited airdrops as potentially hostile until verified.

## Why This Matters

EdenKey Universe is intended to be more than experiments. Part of making it real is treating security and user awareness as first-class concerns rather than afterthoughts. Public notes like this one exist so others can benefit from patterns that have already been observed.

---

*This is a public, non-confidential summary. It contains no proprietary controls, internal endpoints, risk scores, or sensitive details. Full internal documentation remains private.*
