# Sergiusz Dabrowski

I build [PokeTorget](https://poketorget.no), a marketplace for trading cards in Norway. Before that I worked on Styra, a lending protocol on Solana. I'm also a third-year cyber security student.

[poketorget.no](https://poketorget.no) · [LinkedIn](https://www.linkedin.com/in/sergiusz-dabrowski-9221b2296/)

## PokeTorget

Auctions, fixed-price sales, offers, chat and card scanning, on the web and iOS. We're a small team. Most of the backend commits are mine, and about half of the ones on the website. The waiting list is open, trading hasn't started yet.

[![Two buyers bidding on the same card. The second bid lands with 23 seconds left and the clock goes back to two minutes.](images/poketorget-auction.webp)](projects/poketorget.md)

The hard cases are two bids landing together, and a phone that loses the reply.

- Every bid takes a row lock on the auction, then reads the clock. Bids on one auction go through one at a time.
- The bid, the receipt, the new price and the live event commit in one transaction. A retry sends the same request ID, so a dropped connection can't bid twice.
- A bid in the last 120 seconds puts the clock back to 120.
- Closing times live in Postgres. Workers claim finished auctions with `SKIP LOCKED`, and a unique index stops two of them from creating the winner's order twice.

TypeScript, Fastify, PostgreSQL, Supabase, React, Expo. **[How the auctions work →](projects/poketorget.md)**

## Styra

A Solana protocol for borrowing against real-world assets, starting with graded trading cards. The card sits in a vault, its NFT is locked in our program, and a lender pays out USDC. Repay and you get the card back. Miss the deadline and the lender can claim it.

It went live on mainnet in July 2026 with real USDC, at a small scale: 26 loans funded, 41 refinancings, 20 loans repaid. Most of the commits on the on-chain program and its services are mine.

Rust, Anchor, TypeScript, Next.js. **[How the loans work and what we tested →](projects/styra.md)**

## [Autopilot](https://github.com/SERGDAB/claude-event-autopilot)

A browser for coding agents like Claude Code. The agent writes `{{vault:shop/password}}` and Autopilot types the real password. In Claude Code the model never sees it, and a payment waits until I type my PIN. Other agents get weaker protection, which the README spells out.

[![Autopilot buys a mug in a demo shop. The password comes from a local vault, and the payment waits for a PIN.](images/autopilot-demo.webp)](https://github.com/SERGDAB/claude-event-autopilot)

It started at a two-hour hackathon at an Anthropic event, and a teammate and I kept going. It's open source, so this is the code to read. It's early and nobody outside has reviewed its security, so use test cards only.

TypeScript, Playwright, MCP.

## [Boligvelgeren](https://pro203-kobolt.github.io/PRO203-Kobolt/)

An apartment viewer in 3D. You click a home on the building, fly in and look around the rooms. School team project for a property company, with made-up homes and prices. More than half of the commits are mine. [Try it in the browser.](https://pro203-kobolt.github.io/PRO203-Kobolt/)

[![Boligvelgeren: an apartment building by a fjord at dusk](images/boligvelgeren.jpg)](https://pro203-kobolt.github.io/PRO203-Kobolt/)

I also tried to break it. Apartment data could inject code into the page, so I wrote [a test that proved it](https://github.com/PRO203-Kobolt/PRO203-Kobolt/commit/b4c47e2cd9853d2a7c5c3869e43f8ccd33cd1b5a) and then [the fix](https://github.com/PRO203-Kobolt/PRO203-Kobolt/commit/79b3c3cbef97cec0cfdf4d9b39921aee8153699f).

## crawlbox

My own scraping and search server for AI agents, running on my laptop. It also builds training data, and refuses any source without a licence it recognises. **[Numbers and limits →](projects/crawlbox.md)**

---

I write code with AI agents every day. I try to start a bug fix with a test that fails, and I get risky code reviewed separately.

Most of my repos are private, many of them shared with teammates. I'm happy to go through the engineering in a call.
