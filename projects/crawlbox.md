# crawlbox

My own scraping and search server. AI agents use it to read pages, crawl sites and search the web, and it turns sources I'm allowed to use into training data. I started it alone in December 2026.

The crawler underneath is [Firecrawl](https://github.com/firecrawl/firecrawl), unmodified. I built the rules engine, a locked-down browser service, the proxy layer, the agent tools and the data pipeline around it.

## What it won't do

- Ignore robots.txt or a page's AI opt-out. For training data it also follows the rules aimed at AI crawlers.
- Solve CAPTCHAs. A page with a challenge is marked as blocked and skipped.
- Log in, or disguise its browser.
- Take a source without a stated licence. For code it reads the licence file too, and refuses what it doesn't recognise.

## Numbers

My own runs on one laptop, 6-7 December 2026:

| | |
|---|---|
| Page text recovered, median over the readable pages in a fixed set of 20 | 98.9% and 98.7% in two runs |
| 50-page crawl | 62.6 seconds |
| Dataset from documentation sites | 2,315 documents, 8,459 chunks |
| Pipeline tests | 2,104 passing |

## What went wrong

The browser guard and the licence checks passed all their own tests and still had serious holes. A separate AI reviewer told to attack them found those. Now that kind of code always gets one, and anything nobody reviewed is written down.

**Stack:** Python, Node.js, TypeScript, Docker, MCP

[← Back to profile](https://github.com/SERGDAB)
