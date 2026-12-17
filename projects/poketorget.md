# PokeTorget: auctions that stay fair

[poketorget.no](https://poketorget.no) is a Norwegian marketplace for trading cards, with a website and an iOS app on one shared backend. The site is in pre-launch with a waiting list.

**My part:** I work in a small team. Most of the backend commits are mine, and a large share of the website and app, built with AI coding agents. A teammate owns the payment work.

## The problem

In the last seconds of an auction, two people can bid at the same moment, a phone can lose its connection halfway through a bid, and a server can restart just as the auction ends. None of that may produce two winners or a lost bid.

## How it works

- **One bid at a time.** The database locks the auction before it reads the clock. The bid, the new price and the event to other users are saved together or not at all.
- **Safe retries.** Every bid carries its own ID. If the reply is lost, the app sends the same ID again and gets the original result back instead of bidding twice.
- **No last-second sniping.** A bid in the final two minutes resets the clock to two minutes.
- **Restarts are harmless.** Closing times live in the database. Several workers can close auctions at once, and each auction can create only one order.
- **The server decides who you are.** The bidder comes from the verified login, never from what the app sends. Live updates contain no buyer or seller IDs.
- **Money is whole numbers.** Prices are stored in øre, so there are no rounding errors.

## Releases and testing

The auction tests run against a real, temporary PostgreSQL database instead of a mock. A new version starts next to the old one and takes over only when it is healthy. Many of my bug fixes begin with a commit that reproduces the fault.

**Stack:** TypeScript, Node.js, Fastify, PostgreSQL, Supabase, React, Vite, Expo, Docker, Cloudflare, GitHub Actions

[← Back to profile](https://github.com/SERGDAB)
