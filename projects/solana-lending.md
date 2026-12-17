# NFT-backed lending on Solana

Peer-to-peer loans with graded trading cards, held as NFTs, as collateral. The borrower locks the card in the program, a lender funds the loan in USDC, and the card goes back when the loan is repaid. If the loan expires unpaid, the lender can claim the card.

**Status:** the lending program was deployed and tested end to end on devnet, Solana's test network, in July 2026. The project requires an outside audit before it handles real funds.

**My part:** built in a small team. Most of the commits on the program and its services are mine, built with AI coding agents, and I worked on the web app.

## What it does

- **Loans without forced sales.** A peer-to-peer loan has a fixed term, so a price drop cannot trigger a liquidation.
- **Refinancing.** A new lender can take over a loan on better terms for the borrower, and the old lender is repaid with the interest earned so far.
- **Renegotiation.** A lender can offer new terms, which apply only if the borrower accepts.
- **Instant loans.** A separate service signs a price quote, and the program checks that signature before it lends from the vault. A quote is tied to one borrower.

## Testing it like an attacker

On 15 July 2026, just before loans moved from SOL to USDC, the suite had 100 passing integration tests. They ran against copies of the real NFT programs from Solana's main network. Among other things, they tried to:

- repay or claim the same loan twice
- swap in a fake card, or one from the wrong collection
- sign as the wrong person
- act at the exact second a loan expires
- borrow and repay in one transaction to pull money out of the vault

**Stack:** Rust, Anchor, TypeScript, Next.js, Node.js, LiteSVM, Docker

[← Back to profile](https://github.com/SERGDAB)
