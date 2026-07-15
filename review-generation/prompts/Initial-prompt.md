# Review Run Instructions

## Objective

Generate a performance review from a batch of closed trades: per-setup metrics, execution
findings, and proposed rule changes, so the user can see which logic has edge and what is
ready for backtesting or automation. All paths are relative to the workspace root (the
folder containing this workspace's README.md).

## Critical Constraints

- **Read-only toward the records.** Never edit trade files, setup files, market notes, or
  anything in `reference/` — the pipeline only reads them.
- **Write only inside `review-generation/output/`.** The report goes in
  `review-generation/output/{run-name}/`; working notes in
  `review-generation/output/_notes/{run-name}/`.
- **Never invent numbers.** Every metric comes from fields in the trade files. A missing
  field (MAE, fill, exit) is reported as missing and marked `verify` — never estimated.
- **Batches, not single trades.** Conclusions rest on groups; any group with fewer than 10
  trades is labeled insufficient sample (rule in `review-generation/README.md`).
- **No second source of truth.** The report proposes; it never updates STATE.md, setup
  files, or HISTORY.md. Adopting a proposal is the user's action, done in the tracker.

## Locations

```text
Trades in scope:  archive/trades/                    (closed + reviewed — the normal batch)
                  trades/                            (only if the user includes still-open trades)
Context:          setups/*.md, market-notes/*.md     (read-only)
Metric rules:     review-generation/README.md        (definitions — use, don't restate)
Report:           review-generation/output/{run-name}/REVIEW.md
Notes:            review-generation/output/_notes/{run-name}/  (deletable after the run)
```

## Run Naming Rules

The run name is `{YYYY-MM-DD}-{scope}` (real date from `date '+%Y-%m-%d'`). Determine the
scope with these rules, first match wins, and record which rule applied in the report:

1. The user names a scope ("July", "Q3", "breakout trades only") → kebab-case it, e.g.
   `2026-07-14-july`, and include exactly the trades they mean.
2. A previous run is recorded in HISTORY.md or visible in `review-generation/output/` →
   scope is every trade closed since that run's date; name it `{date}-since-{last-run-date}`.
3. Otherwise → all trades in `archive/trades/`; name it `{date}-all-time`.

## Workflow

```text
┌─────────────────────────────────────────────────────────────┐
│  1. COLLECT  → one fixed-format note per trade, appended    │
│                as each file is read                         │
│  2. ANALYZE  → metric tables by setup / holding period /    │
│                market condition, from the notes only        │
│  3. REPORT   → findings + proposals, written LAST           │
└─────────────────────────────────────────────────────────────┘
```

## Execution Order

1. Run `PROMPT-COLLECT.md` — produces `_notes/{run-name}/COLLECT.notes.md`
2. Run `PROMPT-ANALYZE.md` — produces `_notes/{run-name}/ANALYZE.notes.md`
3. Run `PROMPT-REPORT.md` **last** — produces `output/{run-name}/REVIEW.md`

Each notes file ends with a `Phase complete: YYYY-MM-DD` line. When resuming an
interrupted run, continue from the first phase whose marker is missing — never redo a
completed phase from scratch.

## Verification Checklist

Before declaring the run done, confirm:

- [ ] The report exists at `review-generation/output/{run-name}/REVIEW.md`
- [ ] The scope rule applied (1/2/3) is stated in the report
- [ ] Every trade in scope appears in the "Trades Analyzed" provenance section
- [ ] Every proposal cites the trades or metric rows behind it
- [ ] Groups under 10 trades are labeled insufficient sample
- [ ] No file outside `review-generation/output/` was created or modified
- [ ] The user was reminded to update STATE.md and HISTORY.md back in the tracker
