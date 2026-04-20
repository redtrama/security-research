# Smart Contract Security Research

Blockchain security researcher focused on finding critical vulnerabilities in DeFi protocols, bridges, and token systems. I participate in competitive audit contests on Sherlock and CodeHawks, with a track record of validated high and medium severity findings across multiple protocols.

**Profiles:** [redtrama (Sherlock)](https://sherlock.xyz) · [vidus (Sherlock)](https://sherlock.xyz) · [0xredtrama (CodeHawks)](https://codehawks.com)

> Over $10,000 earned across solo and collaborative audit contests, with **10 high** and **5 medium** severity findings validated.

---

## Audits as redtrama

### Sherlock

| Contest | Date | Rank | Severity | Finding | Report |
|---|---|---|---|---|---|
| Rezerve Money | Sep '25 | #93 | — | Private contest | — |
| USG - Tangent | Aug '25 | #61 | High | Authorization bypass via malicious ControlTower parameter | [Link]() |
| USG - Tangent | Aug '25 | #61 | Medium | USDT zap can be DoS'd | [Link]() |
| DODO Cross-Chain DEX | Jun '25 | #73 | High | Any user can claim refunds for chains with wallets of length != 20 | [Link]() |
| Crestal Network | Mar '25 | #12 | High | Unauthorized token transfer vulnerability in payment contract | [Link]() |
| Symmio Staking & Vesting | Mar '25 | #18 | Medium | Attacker can grief `notifyRewardAmount` via multiple 1 wei positions | [Link]() |
| Yieldoor | Feb '25 | #8 | High | Protocol loses all liquidation fee revenue due to decimal scaling error | [Link]() |

### CodeHawks

| Contest | Severity | Finding | Report |
|---|---|---|---|
| Core Contracts | High | ZENO token redemption returns negligible USDC vs purchase price | [Link]() |
| Core Contracts | High | Incorrect decimal handling in `Auction::buy()` leads to massive overpayment | [Link]() |
| Core Contracts | High | Users can borrow more assets than deposited as collateral | [Link]() |
| Core Contracts | High | NFTs permanently locked in stability pool after liquidation | [Link]() |
| Core Contracts | Medium | Treasury deposit function can be frontrun to deny protocol operations | [Link]() |

---

## Audits as vidus

Audits conducted under an alternate account.

| Contest | Date | Rank | Severity | Finding | Report |
|---|---|---|---|---|---|
| Aave v3.3 | Jan '25 | #20 | — | Multiple findings (private) | [Profile]() |
| Plaza Finance | Jan '25 | #100 | High | Incorrect period in `transferReserveToAuction()` causes `endAuction()` to always revert | [Link]() |
| Numa | Dec '24 | #5 | High | Attacker can use malicious contract as collateral to steal funds or manipulate protocol state | [Link]() |
| Debita Finance V3 | Nov '24 | #24 | Medium | Attacker can lock all lender funds and disable lending/borrowing matching | [Link]() |
| Debita Finance V3 | Nov '24 | #24 | Medium | Attacker can replace all active borrow orders with malicious orders | [Link]() |

**#5 on Numa** — Top 5 finish on a high-stakes DeFi lending protocol audit

---

## Tooling & Stack

**Security:** Foundry, manual Solidity review, fuzzing and invariant testing with Foundry, Echidna and Medusa.

**Full Stack Development:** Next.js, Node.js, PostgreSQL, Solidity, REST APIs, Web3 integrations.

---

## Contact

Interested in a private audit or security review? Reach out via [X]() or email [0xredtrama@proton.me](mailto:0xredtrama@proton.me).
