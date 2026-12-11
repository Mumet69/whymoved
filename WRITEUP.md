# Submission write-up — Long Tail: AI Agents with CoinGecko Data

**Product name:** WhyMoved

**One-liner:** An autonomous Solana token analyst agent that cross-checks CoinGecko market data against live Solana on-chain state and issues a cited INVESTIGATE / WATCH / AVOID decision in seconds.

**Live link:** https://mumet69.github.io/whymoved/
**Repo:** https://github.com/Mumet69/whymoved
**Demo video:** `demo.mp4` in the repo (<3 min)

## What I built

WhyMoved answers the question every Solana trader asks before aping a token:
“why did it move — and is it safe to touch?” Paste a mint address (or a
CoinGecko id/symbol) and the agent:

1. Resolves the token via CoinGecko's Solana contract lookup / search.
2. Pulls CoinGecko market data: price, 1h/24h/7d/30d change, market cap,
   24h volume and turnover, distance from ATH, categories, trending rank,
   top tickers, and a 7-day chart.
3. Pulls live Solana on-chain state for the same mint: supply, decimals,
   mint authority, freeze authority, recent transaction activity/failure
   rate, and top-10 holder concentration when the RPC allows it.
4. Scores cited signals into a 0–100 agent score and an
   INVESTIGATE / WATCH / AVOID decision — every point is printed next to the
   live number that caused it — plus risks and “what would change my mind.”
5. Lets you copy the report as Markdown and save tokens to a watchlist for
   one-click re-checks (monitoring).

It is a single static page (no build step, no backend), so judges can open
the live link, click BONK/JUP/WIF/PYTH/USDC presets, and see real decisions
on real data immediately. Deep links work too: `?token=<mint>`.

Example (live, 11 Dec 2026): BONK scored INVESTIGATE — authorities renounced,
8.5% turnover, live on-chain activity — with explicit risks (7d/30d downtrend,
−96.8% from ATH). USDC correctly flags active mint/freeze authorities, with
reduced penalties and a trust-assumption note because it is an issuer-backed
stablecoin.

## CoinGecko endpoints used

- `GET /coins/solana/contract/{mint}` — mint → coin resolution
- `GET /search?query=` — symbol/name resolution
- `GET /coins/{id}` (market_data) — price, changes, mcap, volume, ATH, supply, categories
- `GET /coins/{id}/market_chart?days=7` — 7-day price chart
- `GET /coins/{id}/tickers` — top tickers + trust (sanity-filtered against broken DEX entries)
- `GET /search/trending` — attention/trending signal

Works with no key (public limits); an optional user demo key
(`x-cg-demo-api-key`) raises limits and is stored only in the browser.

## Solana integration

Direct JSON-RPC to mainnet-beta: `getAccountInfo` (jsonParsed mint:
supply/decimals/mint+freeze authority), `getSignaturesForAddress` (activity,
recency, failed share, latest-tx Solscan link), `getTokenLargestAccounts`
(top-10 concentration, with honest degradation on public RPCs that block it
and a custom-RPC option to unlock it).

## Why Solana

The agent's edge is verifying market claims against chain state before a
trade: is supply really fixed, can the issuer freeze you, does on-chain
supply match CoinGecko's circulating figure, is anyone actually transacting?
That check is only practical because Solana mint state is public, reads are
cheap, and finality is ~400 ms — the whole cross-check completes in seconds,
inside the window where a “why did it move?” decision is still useful. On a
slow or expensive chain this agent would be a report generator; on Solana it
is a pre-trade safety check.

## Honest scope

Rule-based, transparent scoring (weights in source), not ML and not financial
advice. No hardcoded prices — every figure is live and timestamped; when a
source is rate-limited or blocked, the app says so instead of faking a
signal. Top-10 concentration includes LP/treasury accounts and is labelled
as such.
