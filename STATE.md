# STATE — Where Things Stand

> Read this first when returning to the workspace. This file is ALWAYS OVERWRITTEN to
> reflect current state — never appended. It is a derived rollup: if it disagrees with the
> trade files, the trade files win and this file is rebuilt from them (the "Update status"
> workflow in the instruction file). Keep entries as short pointers, not restated detail.

Last updated: <YYYY-MM-DD>

## Open Trades

| Trade file                        | Ticker   | Dir    | Setup (version) | Next action     |
| --------------------------------- | -------- | ------ | --------------- | --------------- |
| <trades/YYYY-MM-DD-ticker-setup.md> | <SYM>  | <l/s>  | <setup vN>      | <what's next>   |

## Watchlist (Active Candidates)

| Candidate file                        | Ticker | Setup   | Waiting for          |
| ------------------------------------- | ------ | ------- | -------------------- |
| <candidates/YYYY-MM-DD-ticker-setup.md> | <SYM> | <setup> | <trigger/condition>  |

## Reviews Due

<closed trades in `trades/` not yet reviewed and archived — none if empty>

## Setup Versions

| Setup                | Current | Status                       |
| -------------------- | ------- | ---------------------------- |
| <setups/name.md>     | v<N>    | <testing / proven / retired> |

## Last Review Run

<none yet — run review-generation/ once a batch of trades has closed>

## Next Actions

- <short, dated, pointing at the file where the work happens>
