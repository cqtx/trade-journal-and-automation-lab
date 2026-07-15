# Review Generation — Batch Performance Reviews

> Purpose: turn a batch of closed trades into honest metrics, edge findings, and proposed
> rule changes — the bridge from discretionary journal to testable, automatable logic.

This folder is a self-contained generation pipeline embedded in the tracker workspace. It
READS the trade records and WRITES only inside `review-generation/output/`. Its reports are
derived documents: on any conflict, the trade files win and the report is rebuilt.

## When to Run

After a batch of trades has closed and been reviewed — monthly, quarterly, or whenever
STATE.md's "Reviews due" is empty and enough new trades have archived. Judging on batches
is the house rule: single-trade conclusions are noise.

## How to Run

1. Point your AI tool at `prompts/Initial-prompt.md` and follow it — it chains the three
   phases (COLLECT → ANALYZE → REPORT) in order.
2. The report lands in `output/{YYYY-MM-DD}-{scope}/REVIEW.md`.
3. Afterwards, back in the tracker: update STATE.md ("Last review run") and append a
   HISTORY.md entry. Adopting any proposed rule change is your decision — bump the setup's
   version and add a changelog entry citing the report.

Working notes accumulate in `output/_notes/{run-name}/` while the run is in progress; they
let an interrupted run resume and are safe to delete once the report is done.

## Metric Definitions

The single home of these definitions — templates and prompts point here, never restate.

| Metric         | Definition                                                               |
| -------------- | ------------------------------------------------------------------------ |
| Initial risk R | abs(actual entry − initial stop) × position size — set at entry, never   |
|                | recomputed after the stop moves                                          |
| R-multiple     | realized P&L ÷ initial risk R (a +2R win made twice what it risked)      |
| Expectancy     | mean R-multiple across the batch — equivalently                          |
|                | win% × avg win (R) − loss% × avg loss (R)                                |
| Win rate       | winners ÷ total closed trades in the batch                               |
| MAE            | max adverse excursion — the worst the price moved against the position   |
|                | while open, expressed in R                                               |
| MFE            | max favorable excursion — the best the price moved in favor while open,  |
|                | expressed in R                                                           |
| Holding period | calendar days from first entry fill to final exit fill                   |

Sample-size rule: any group (per setup, per regime, per holding bucket) with fewer than 10
trades is reported as **insufficient sample** — its numbers are shown but never used alone
to justify a rule change.

## Conflict Rule

Reports never become a second source of truth. Live state stays in the workspace's
STATE.md; per-trade facts stay in the trade files. A report that disagrees with either is
wrong and gets rebuilt.
