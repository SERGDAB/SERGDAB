# Styra

Styra is a lending protocol on Solana for real-world assets, starting with graded trading cards. The physical card sits in a vault and an NFT represents it. The borrower locks the NFT in our program and a lender pays out USDC. Repay and the NFT comes back. Miss the deadline and the lender can claim it.

The lending program went live on mainnet in July 2026. Counted from the chain on 17 December 2026:

| | |
|---|---|
| Loans funded | 26 |
| Refinancings | 41 |
| Repaid | 20 |
| Claimed by the lender after the deadline | 5 |
| Still open | 1 |
| Wallets | 14 |

Loans were small, up to about 235 USDC. An outside audit has to come before anything bigger. The website is offline now.

We were a small team. Most of the commits on the program and its services are mine, and I worked on the web app.

## How a loan works

**Peer to peer.** The borrower sets the terms and a lender accepts them. The term is fixed and there's no price feed, so a loan only defaults if it passes its deadline.

**Refinancing.** Another lender can take over on better terms for the borrower. The first lender gets the money back plus interest to that second, minus our fee, in the same transaction.

**Renegotiation.** A lender can offer new terms. Nothing changes until the borrower accepts.

**Instant loans.** A vault lends straight away against a price quote. Our quote service signs it with ed25519. The program rebuilds the signature instruction it expects, byte for byte, and refuses anything that differs. A quote only works for the borrower it was made for, and it expires.

## What the tests cover

By 15 July 2026 the program had 100 passing integration tests. They run in LiteSVM against copies of the real NFT programs from mainnet. Some of what they try:

- repay or claim the same loan twice
- use a fake card, or one from the wrong collection
- sign as someone else
- act in the exact second a loan expires
- borrow and repay in one transaction to pull money out of the vault

My LiteSVM build had no ed25519 support, since I'd built it without OpenSSL, so it rejected valid signatures. I patched in a pure Rust verifier and added tests that fail if the patch goes missing.

Loans were in SOL when those 100 tests ran. After the move to USDC we ran refinancing, renegotiation and instant loans end to end on devnet before launch.

**Stack:** Rust, Anchor, TypeScript, Next.js, Node.js, LiteSVM, Docker

[← Back to profile](https://github.com/SERGDAB)
