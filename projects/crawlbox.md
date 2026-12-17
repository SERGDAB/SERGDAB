# crawlbox

A self-hosted service that lets AI agents read, crawl and search the web from my own machine, and turns permitted sources into training data. It is a solo project, started in December 2026.

It builds on the open-source project [Firecrawl](https://github.com/firecrawl/firecrawl), which I run unmodified. Around it I built the rules engine, a guarded browser service, a proxy layer, the tools agents call, and the whole data pipeline.

## Rules it follows

- It respects robots.txt and page-level AI opt-outs. For training data, it also obeys robots.txt rules aimed at AI crawlers.
- It does not solve CAPTCHAs. A page with a challenge is marked as blocked and skipped.
- It does not log in to sites or disguise its browser.
- Every data source needs a stated licence. For code repositories, it also checks the licence file and refuses sources it cannot recognise.

## Measured results

From my own test runs on one laptop, 6-7 December 2026:

| Check | Result |
|---|---|
| Page text recovered, median over the readable pages in a fixed set of 20 | 98.9% and 98.7% in two runs |
| 50-page crawl | 62.6 seconds |
| Dataset built from documentation sources | 2,315 documents, 8,459 text chunks |
| Automated tests for the data pipeline | 2,104 passing |

## What I learned

Parts that passed their own tests still had serious holes when a separate reviewer attacked them, especially the browser guard and the licence checks. I now use separate AI reviewers for that kind of code, and write down anything that was not reviewed.

**Stack:** Python, Node.js, TypeScript, Docker, MCP

[← Back to profile](https://github.com/SERGDAB)
