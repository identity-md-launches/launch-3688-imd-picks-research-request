# IMD PICKS market research

[Stage 2 market report](specialist-markets.md) covers the 14 requested UFC, NHL, NFL and NBA events. It uses the [Stage 1 statistics report](specialist-stats.md) for forecast probabilities and compares them with matched public prices where available.

The team quotes are a pregame snapshot from ESPN’s DraftKings feed. Live bet-slip availability was unconfirmed, and the UFC fallback supplied winner references without confirmed book-level pairs. Every event retains both forecasts with a NO BET verdict at this checkpoint.

## Stage 3 final review

The final reviewer's per-event report is delivered as `artifacts/report.md` with a matching `artifacts/report.json` (schema `imd-picks.report/5`). It re-checked ESPN's DraftKings feed at 22:05 UTC on 2026-12-07 (all lines unchanged), shrank Stage 1 probabilities halfway toward same-book margin-free market probabilities, and ranked candidates by lower-bound probability. It issues BET only where a tier is met and EV stays positive at the interval's lower bound. Four events met that rule. The other ten, including all six UFC bouts with no dated prop prices, are NO BET with forecasts kept. Limits: bet-slip availability and jurisdiction were not verified, NBA/NHL lineups were still open, and nothing here guarantees an outcome.
