# <TICKER> — <setup name> — <YYYY-MM-DD>

> One file per trade idea, for its whole life. Copy this form to
> `candidates/YYYY-MM-DD-<ticker>-<setup>.md` (idea date; kebab-case; the name NEVER
> changes, so attachment links survive the moves). Fill sections as the trade progresses —
> later sections stay blank until they happen. Required fields per stage are listed in the
> instruction file (CLAUDE.md and copies).

| Field            | Value                                                       |
| ---------------- | ----------------------------------------------------------- |
| Date logged      | <YYYY-MM-DD>                                                |
| Ticker           | <SYMBOL>                                                    |
| Direction        | <long / short>                                              |
| Setup            | <setups/setup-name.md> v<N>                                 |
| Market condition | <regime tags from the latest market note>                   |
| Status           | <candidate / entered / closed / reviewed / discarded>       |

## Thesis

<Why this trade — what the setup's rules see here, in a few sentences. Cite the data that
triggered the idea (a market note, a scan export under reference/market-data/).>

## Plan

| Entry            | Stop    | Target(s) | Size            | R at risk              |
| ---------------- | ------- | --------- | --------------- | ---------------------- |
| <price/trigger>  | <price> | <price(s)>| <shares/contracts> | <abs(entry−stop)×size> |

- Max holding period: <days — from the setup rules>
- Invalidation before entry: <what kills the idea while it waits>

## Decision

<go / no-go, date, and reason. If discarded: state the reason here, then move this file to
archive/candidates/ and remove it from the STATE.md watchlist.>

## Fills

| Date         | Action     | Price   | Qty   |
| ------------ | ---------- | ------- | ----- |
| <YYYY-MM-DD> | <buy/sell> | <price> | <qty> |

After the first fill, recompute R at risk from the ACTUAL entry and stop; note it here.

## Excursions

- MAE (max adverse excursion): <worst move against the position while open, in R>
- MFE (max favorable excursion): <best move in favor while open, in R>

Definitions live in `review-generation/README.md`. Source the values from broker data or
your own tracking; mark `verify` if unknown — never estimate from memory.

## Exit & Outcome

- Exit date: <YYYY-MM-DD>
- Realized P&L: <amount>
- Outcome: <±N.N R  (realized P&L ÷ initial R at risk)>

## Review (process ≠ outcome — graded separately)

- Process grade: <A–F — did execution follow setup v<N>'s rules AS WRITTEN at entry time?>
- Outcome: <R result, restated>
- What worked: <...>
- What failed: <...>
- Execution errors: <late entry, moved stop, early exit, sizing error — or "none">
- Rule implications: <what this trade suggests about the setup's rules — proposals go to
  the next review batch, not straight into the setup file>

When the review is done: set Status to reviewed and move this file to `archive/trades/`.

## Attachments

- <attachments/YYYY-MM-DD-ticker-setup/entry.png — chart at entry>
- <attachments/YYYY-MM-DD-ticker-setup/exit.png — chart at exit>
