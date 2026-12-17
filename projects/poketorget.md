# PokeTorget

[poketorget.no](https://poketorget.no) is a Norwegian marketplace for trading cards: auctions, fixed-price sales, offers, chat and card scanning. One Fastify API serves both the website and the iOS app. The waiting list is open and trading hasn't started yet.

We're a small team. Most of the backend commits are mine, about half on the website and around 40% on the app. A teammate owns payments.

![The marketplace with five sample listings](../images/poketorget-market.jpg)

*Screens on this page come from a local test server with sample listings and made-up users.*

## One bid, start to finish

```mermaid
sequenceDiagram
    participant A as Buyer's phone
    participant S as Fastify API
    participant P as PostgreSQL
    participant B as Other buyers
    A->>S: bid 3 150 kr, request ID
    S->>S: buyer comes from the verified JWT
    S->>P: begin, lock the auction row
    P->>P: read the clock after the lock
    P->>P: save bid, receipt, price, new end time, event
    P-->>S: commit
    S-->>A: receipt
    P-->>B: new price and time left
```

**Two bids at once.** The row lock puts them in line. The clock is read after the lock, so a bid that waited past the deadline is rejected even if it arrived in time.

**A lost reply.** Each bid has a request ID. If the phone never hears back, it sends the same ID again. If the bid went through the first time, it gets the original receipt instead of bidding twice.

**Sniping.** A bid in the last 120 seconds sets the end time to 120 seconds after that bid.

![Two buyers bidding on the same card. The second bid lands with 23 seconds left and the clock goes back to two minutes.](../images/poketorget-auction.webp)

**A server restart.** End times are rows in the database. After a restart, workers look for overdue auctions and claim them with `SKIP LOCKED`. A unique index stops two workers from creating the winner's order twice. If the winner never pays, another bidder can be offered the card, and that gets its own order.

**Faking another buyer.** The API takes the bidder from the verified login and never from what the client sends. Live updates carry no buyer or seller IDs.

**Rounding.** Prices are integers in øre.

## Tests and releases

The auction tests start a real PostgreSQL 17 in a new temporary folder for each run. No mocks for the locking code, since the locking is what I want to test.

Deploys are blue-green. The new version starts next to the old one and takes over once it's healthy.

**Stack:** TypeScript, Node.js 24, Fastify, PostgreSQL, Supabase, React, Vite, Expo, Docker, Cloudflare, GitHub Actions

[← Back to profile](https://github.com/SERGDAB)
