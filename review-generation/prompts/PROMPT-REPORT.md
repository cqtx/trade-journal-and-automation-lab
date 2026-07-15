# Prompt: Write the Review Report

> **Output:** `review-generation/output/{run-name}/REVIEW.md` — always the LAST phase

---

## The Prompt

````text
You are running the REPORT phase — the last phase — of a review run. All paths are
relative to the workspace root. Work from the two notes files in
`review-generation/output/_notes/{run-name}/`; do not reopen trade files. Interpret,
don't recompute: the numbers come from ANALYZE.notes.md as they stand.

## Write `review-generation/output/{run-name}/REVIEW.md`

Start with a one-line `> Purpose:` blockquote, then these sections:

1. **Scope** — run name, date, which scope rule applied (1/2/3), trade count, date range.
2. **Headline** — the batch overview numbers, three sentences max of interpretation.
3. **What has edge** — setups/conditions whose numbers support the logic, with the table
   rows behind each claim. Never promote an `insufficient sample` row to a conclusion —
   say "promising but unproven (n={N})" instead.
4. **Where execution is failing** — findings from the execution analysis: errors, their
   frequency, their cost in R.
5. **Proposed rule changes** — each proposal names the setup file and version it amends,
   the exact rule text to change, and the metric rows / trades that justify it. Proposals
   only — adopting one is the user's action (setup changelog + HISTORY.md entry).
6. **Ready for the lab** — logic stable and quantified enough to hand to
   `lab/backtests/` or `lab/scanners/`, stated as testable rules (see `lab/README.md`
   conventions), or "nothing yet" honestly.
7. **Data quality** — the `verify` items and gaps, and what to fix in journaling habits.
8. **Trades Analyzed** — provenance: every trade file in scope, one per line.

## Done

1. Confirm the Verification Checklist in `Initial-prompt.md`, item by item.
2. Remind the user of the tracker follow-ups (their actions, not yours): update
   STATE.md's "Last review run", append a HISTORY.md entry, and record any adopted
   proposal in the setup file's changelog.
3. Note that `_notes/{run-name}/` is now safe to delete.
````
