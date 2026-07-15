# Prompt: Collect the Trade Batch

> **Output:** `review-generation/output/_notes/{run-name}/COLLECT.notes.md`

---

## The Prompt

````text
You are running the COLLECT phase of a review run. The run name and scope were set by
`Initial-prompt.md`. All paths are relative to the workspace root. You are read-only
toward every file except your own notes file.

## Job

Turn each trade file in scope into one fixed-format note entry, so the ANALYZE phase
never has to reopen the trade files.

## How

1. Create `review-generation/output/_notes/{run-name}/COLLECT.notes.md` opening with:
   run name, today's date (from `date '+%Y-%m-%d'`), the scope rule applied (1/2/3 from
   Initial-prompt.md), and the list of files in scope.
2. Read the trade files one at a time. APPEND one entry per trade as you finish reading
   it — do not hold entries in memory to write at the end. If this file already has
   entries from an interrupted run, continue after the last one; never re-collect.
3. Copy values exactly as written in the trade file. Anything missing or marked `verify`
   in the source is recorded as `verify` here — never fill gaps.

## Per-Trade Entry Format

### {trade-file-name}

- Ticker / direction: {SYM} / {long|short}
- Setup: {setup} v{N}
- Market condition: {tags}
- Entered / exited: {YYYY-MM-DD} / {YYYY-MM-DD} (holding: {N} days)
- Initial R at risk: {value}
- Outcome: {±N.N R}
- MAE / MFE: {value in R or `verify`} / {value in R or `verify`}
- Process grade / outcome: {A–F} / {±R}
- Execution errors: {from the review section, or "none"}
- Review takeaways: {one line from the trade's review section}
- Data gaps: {fields missing from the trade file, or "none"}

## Done

End the notes file with:

- A count: trades collected / trades in scope (they must match; explain any gap)
- `Phase complete: YYYY-MM-DD` (real date from the shell)
````
