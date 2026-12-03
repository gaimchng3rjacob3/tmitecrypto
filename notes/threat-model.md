# Threat Model — EdenKey Universe

**Status:** Living document (created December 2026)  
**Private full version:** Kept separately on Apple devices / iCloud. This public version contains only general, non-sensitive risks and mitigations.

## Assets
- Wallets and seed phrases / private keys
- GitHub account and repositories
- Email and account recovery methods
- Related accounts (exchanges, Zora, basenames, social)
- Project documentation and experimental work

## Threat Actors
1. Opportunistic scammers (airdrop spam, fake NFTs, phishing sites)
2. Targeted attackers who recognize usernames, basenames, or public activity
3. Account takeover attempts (email, Google, GitHub, exchanges)
4. Accidental self-inflicted damage (deleting accounts, clicking malicious links, poor recovery setup)

## High-Priority Risks

### 1. Phishing and Fake Seed Phrases
- **Observed:** Fake MetaMask-style seed-phrase NFTs and images promising gifts (e.g. USDT).
- **Risk:** Entering a displayed seed phrase into a real wallet or site drains funds or gives the attacker control.
- **Mitigation:** Never use or enter any seed phrase that appears in an NFT, airdrop, message, or website. Legitimate wallets never send seed phrases this way.

### 2. Spam Tokens and Malicious Approvals
- **Observed:** Multiple wallets received spam tokens with phishing text (t.ly links, “Redeem”, fake large balances at $0 value). Some flagged by Blockaid.
- **Risk:** Interacting (approve, swap, claim, connect) can lead to token approval drains or phishing.
- **Mitigation:** Hide spam tokens. Never approve or interact with unknown tokens. Use revoke.cash regularly. Do not click links inside token names or metadata.

### 3. Account Takeover and Recovery Loss
- **Observed:** Previous loss of GitHub account, email/phone issues, Google alerts for suspicious sign-ins.
- **Risk:** Losing access permanently or having an attacker take over accounts.
- **Mitigation:** Unique strong passwords, 2FA / passkeys where available, verified recovery methods, avoid reusing old exposed passwords. Keep critical backups offline or in a secure password manager.

### 4. Wallet Drains
- **Observed:** Reports of funds disappearing after interacting with recommended apps or sites.
- **Risk:** Malicious contracts, fake interfaces, or signed malicious transactions.
- **Mitigation:** Use hardware wallet for significant funds. Verify contract addresses. Never connect wallet to unknown sites. Check transaction simulations when available.

## Medium-Priority Risks
- Social engineering using public usernames or past activity
- Malicious code or contributions if the repo grows and accepts external PRs
- Cloud backups of wallets or seeds being compromised
- Reusing passwords that may have been exposed in past incidents

## Low-Priority / Future Risks
- Supply-chain issues in dependencies (if code experiments expand)
- Platform-specific risks on Zora, Base, or other chains used for experiments

## Current Mitigations in Place
- Public documentation of spam patterns so they can be recognized
- Separation of private files (Apple) from public repo
- Fresh GitHub account after previous deletion
- Intent to keep private keys and sensitive data out of the repository

## Recommended Ongoing Actions
1. Review and revoke unexpected token approvals periodically.
2. Keep seed phrases offline and never photograph or store them in cloud photos.
3. Enable strongest available 2FA / passkeys on GitHub, email, and exchanges.
4. Treat all unsolicited airdrops and “gift” messages as hostile by default.
5. Update this document when new patterns are observed.

---

*This is a practical, observational threat model. It will evolve as the universe grows. Full private notes remain with the owner.*
