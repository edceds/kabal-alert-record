# Kabal alert record and bot rounds

Every phone alert [Kabal](https://kabal.markets/record?from=gh2) sent when a curated Solana wallet made a big first buy of a coin, and how the coin did after (peak market cap, peak multiple). Plus every closed round of Kabal's own trading bots, wins and losses together. Refreshed daily. CC0.

| file | rows | what |
|---|---|---|
| `alerts.csv` | 217 | alerted_at, mint, symbol, mc_usd_at_alert, peak_mc_usd, peak_multiple, peak_at (since 2026-11-19; 71 reached 2x or more) |
| `bot-rounds.csv` | 30 | closed_at, bot, venue, pct, usd, result (totals per round, losses included) |

Live pages: [alert record](https://kabal.markets/record?from=gh2), [bots P&L](https://kabal.markets/bots?from=gh2). Live CSVs: `https://91-90-81-119.sslip.io/api/record.csv`, `/api/bots.csv`. Atom feeds of this repo's commits: `/commits/main.atom`.

Live badges to embed: `[![Kabal alerts](https://91-90-81-119.sslip.io/api/record/badge.svg)](https://kabal.markets/record?from=gh2)` and `[![Kabal bots](https://91-90-81-119.sslip.io/api/bots/badge.svg)](https://kabal.markets/bots?from=gh2)`.

Peak multiple is peak market cap over market cap at the alert, so a 1.00 is a coin that never went up. Nothing is filtered out.
