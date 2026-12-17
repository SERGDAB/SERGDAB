# Sergiusz Dabrowski

Third-year cyber security student in Norway. I build full products, from the database to the browser, and I care most about the parts that must not go wrong: who may do what, two people acting at the same moment, and what an AI agent is allowed to touch.

[LinkedIn](https://www.linkedin.com/in/sergiusz-dabrowski-9221b2296/)

## Selected work

### [Autopilot](https://github.com/SERGDAB/claude-event-autopilot) · open source

Lets AI coding agents such as Claude Code use a real browser without being handed your secrets. In Claude Code, passwords stay in a local vault the model never sees, a purchase waits for your PIN, and a task that worked once can be replayed without the model. It is an early version with no outside security review yet, so it is for test cards only.

It started at a two-hour hackathon at an Anthropic event, and a teammate and I kept building it afterwards. I lead the development, and this is the code to read if you want to see how I work.

`TypeScript` `Node.js` `Playwright` `MCP`

[![Autopilot buys a mug in a local demo shop and stops for the PIN before paying](https://raw.githubusercontent.com/SERGDAB/claude-event-autopilot/main/docs/launch/autopilot-checkout.gif)](https://github.com/SERGDAB/claude-event-autopilot)

### [Boligvelgeren](https://pro203-kobolt.github.io/PRO203-Kobolt/) · live prototype, school team project

Pick a new home by clicking on the building itself, then fly in and walk through the rooms. Built with my student team for a property company, with invented homes and prices. More than half of the commits are mine.

I also tested it as an attacker. I wrote [a test proving that apartment data could inject code into the page](https://github.com/PRO203-Kobolt/PRO203-Kobolt/commit/b4c47e2cd9853d2a7c5c3869e43f8ccd33cd1b5a), and then [closed the hole](https://github.com/PRO203-Kobolt/PRO203-Kobolt/commit/79b3c3cbef97cec0cfdf4d9b39921aee8153699f).

`JavaScript` `Supabase` `Blender` `GitHub Actions`

[![The front page of Boligvelgeren: an apartment building by a fjord at dusk](images/boligvelgeren.jpg)](https://pro203-kobolt.github.io/PRO203-Kobolt/)

### [PokeTorget](https://poketorget.no) · pre-launch, waiting list open

A Norwegian marketplace for trading cards, with live auctions, offers, chat and card scanning, on the web and iOS. I work on it in a small team and most of the backend commits are mine. **[How the auctions stay fair →](projects/poketorget.md)**

`TypeScript` `Fastify` `PostgreSQL` `Supabase` `React` `Expo`

### NFT-backed lending on Solana · tested on devnet

Peer-to-peer loans where a graded trading card, held as an NFT, is the collateral. I worked on the on-chain program, the price-quote service and the web app. **[Design and attack tests →](projects/solana-lending.md)**

`Rust` `Anchor` `TypeScript` `Next.js`

### crawlbox · solo project

A self-hosted service that lets AI agents read web pages and turns permitted sources into clean training data. It respects robots.txt, requires a stated licence for every source, and checks the licence file of code repositories. **[What I built and measured →](projects/crawlbox.md)**

`Python` `Node.js` `Docker` `MCP`

## How I work

I use AI coding agents every day. My job is to decide what to build, write down the rules, and prove the result works. That means a failing test before a bug fix, separate reviews of risky code, and plain notes on what has not been checked.

Most of my repositories are private, many of them because they are shared with teammates. The write-ups above explain the engineering, and I am happy to walk through the details in an interview.
