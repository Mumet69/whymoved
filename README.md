# WhyMoved — Solana token analyst agent

**One-liner:** Give WhyMoved any Solana token (mint address, CoinGecko id, or symbol) and the agent cross-checks CoinGecko market data against live Solana on-chain state, then issues a cited **INVESTIGATE / WATCH / AVOID** decision with the numbers behind it.

Built for the Superteam Earn hackathon track **“Long Tail: AI Agents with CoinGecko Data.”**

## Live link / run it

Static site, no build step. Host the `app/` folder anywhere (GitHub Pages works):

```bash
cd app
python3 -m http.server 8000
# open http://localhost:8000
# deep link: http://localhost:8000/?token=DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263
```

Or just open `app/index.html` in a browser (internet required for the live APIs).

No API key is required to start. CoinGecko's public endpoints answer without a key
(subject to public rate limits); a free demo key from
<https://www.coingecko.com/en/api/pricing> can be pasted into the app's
“Optional” panel — it is stored only in your browser's `localStorage` and sent
only as the `x-cg-demo-api-key` header to CoinGecko. A custom Solana RPC URL
(e.g. a free Helius/QuickNode endpoint) can be set the same way.

## What the agent does

1. **Resolves the token.** A mint address is resolved through CoinGecko's
   contract lookup; a symbol/name goes through CoinGecko search; a CoinGecko
   id is used directly. The Solana mint is taken from CoinGecko's platform map.
2. **Fetches market data from CoinGecko** — price, 1h/24h/7d/30d change,
   market cap, 24h volume, turnover, distance from ATH, categories, trending
   rank, top tickers (sanity-filtered), and a 7-day price chart.
3. **Fetches live Solana on-chain state** — mint account (supply, decimals,
   mint authority, freeze authority), recent signature activity and failure
   rate, and top-10 holder concentration when the RPC allows it.
4. **Decides.** A transparent rule engine scores cited signals (momentum,
   liquidity/turnover, market-cap size, ATH overhang, trending attention,
   ticker trust, authority renouncement, holder concentration, on-chain
   activity) into a 0–100 score and an INVESTIGATE / WATCH / AVOID call, with
   every point explained next to the live number that caused it, plus
   “what would change my mind.”
5. **Monitors.** Tokens can be saved to a watchlist (localStorage) and
   re-checked in one click; reports can be copied as Markdown.

Every figure is fetched live and timestamped. Nothing is hardcoded except
preset mint addresses. When a data source is unavailable (rate limit, RPC
restriction), the app says so in a “Data notes” section instead of guessing —
no data, no signal.

## CoinGecko endpoints used

| Endpoint | Purpose |
|---|---|
| `GET /api/v3/coins/solana/contract/{mint}` | Resolve a Solana mint address → CoinGecko coin |
| `GET /api/v3/search?query={q}` | Resolve symbol/name → coin id |
| `GET /api/v3/coins/{id}?market_data=true…` | Price, changes (1h/24h/7d/30d), market cap, volume, ATH, supply, categories, platform mint |
| `GET /api/v3/coins/{id}/market_chart?vs_currency=usd&days=7` | 7-day price series for the chart |
| `GET /api/v3/coins/{id}/tickers` | Top exchange tickers by volume + trust score (sanity-filtered) |
| `GET /api/v3/search/trending` | Trending-rank attention signal |

Optional demo key is sent as `x-cg-demo-api-key`. Verified 2026-12-11:
all endpoints above return live data without a key; CORS is open
(`access-control-allow-origin: *`), so the browser app works from any static host.

## Solana integration

JSON-RPC against Solana mainnet-beta (default: PublicNode public RPC with
`api.mainnet-beta.solana.com` fallback; user-configurable):

| Method | Purpose |
|---|---|
| `getAccountInfo` (jsonParsed) | Mint supply, decimals, **mint authority**, **freeze authority**, slot |
| `getSignaturesForAddress` (limit 20) | Recent on-chain activity, recency, failed-tx share, latest tx link |
| `getTokenLargestAccounts` | Top-10 holder concentration % of supply |

Why this matters: CoinGecko tells you what the market thinks; the chain tells
you whether the issuer can still inflate supply or freeze your account, whether
supply on-chain matches the reported circulating supply, and whether anyone is
actually transacting. WhyMoved is the cross-check between the two — that only
works because Solana mint state is public, cheap to read, and final in ~400 ms,
so an agent can verify a token in seconds before a human trades it.

Known RPC reality (verified 2026-12-11): the public
`api.mainnet-beta.solana.com` endpoint returns HTTP 403 to browser origins and
rate-limits `getTokenLargestAccounts` (429); PublicNode serves reads but also
blocks `getTokenLargestAccounts`. The app therefore defaults to PublicNode with
fallback, degrades holder-concentration to “unknown” with an explanation, and
accepts a custom RPC to unlock it.

## Architecture

Single static file: `app/index.html` (HTML/CSS/vanilla JS, no build, no
dependencies, no backend, no tracking). All calls go browser → CoinGecko /
Solana RPC directly. State (API key, RPC URL, watchlist) lives in
`localStorage` only.

## Honest scope / limitations

- Rule-based signals, not ML and not financial advice. The score is a
  research triage tool; weights are visible in the source (`decide()`).
- Holder concentration includes LP/treasury accounts, so top-10 % overstates
  whale risk for tokens with big pools — the report says so.
- Ticker data can contain broken DEX entries; the app filters tickers whose
  price/volume are implausible vs. the coin's own price/market cap.
- Stablecoins get reduced authority penalties (issuer controls are expected),
  flagged as a trust assumption rather than a rug signal.
- Public CoinGecko/RPC rate limits apply without keys; the app surfaces 429s
  honestly and retries once.
- Token-2022 mints with extensions may not parse as a plain SPL mint; the app
  reports “unknown” instead of claiming authorities are renounced.

## Demo

`demo.mp4` (<3 min) walks through a live BONK analysis and a USDC authority
check. Screenshots in `shots/`.
