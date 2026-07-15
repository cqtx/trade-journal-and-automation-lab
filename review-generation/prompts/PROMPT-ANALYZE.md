# Prompt: Analyze the Batch

> **Output:** `review-generation/output/_notes/{run-name}/ANALYZE.notes.md`

---

## The Prompt

````text
You are running the ANALYZE phase of a review run. All paths are relative to the
workspace root. Work ONLY from
`review-generation/output/_notes/{run-name}/COLLECT.notes.md` — do not reopen trade
files (if a needed value is missing there, record it as a gap; the COLLECT phase is the
single source for this run).

## Job

Compute the batch metrics and group comparisons that the REPORT phase will interpret.
Metric definitions live in `review-generation/README.md` — apply them exactly; show the
inputs (counts, sums) alongside every derived number so results can be checked by hand.

## Compute, Appending to the Notes as You Go

1. **Batch overview** — trades, win rate, expectancy (in R), average win / average loss
   (in R), largest win / loss, distribution of R-multiples.
2. **By setup and version** — one table row per setup+version: n, win rate, expectancy,
   avg MAE, avg MFE, avg holding days. Mark every row with n < 10 as
   `insufficient sample`.
3. **By holding period** — bucket trades (e.g. 1–3, 4–10, 11+ days — adjust to the data,
   state the buckets used), same columns.
4. **By market condition** — group by the regime tags recorded on the trades, same
   columns. Trades with no tag are their own "untagged" group — report them, don't drop
   them.
5. **Execution analysis** — process grades vs outcomes: expectancy of rule-following
   trades vs trades with execution errors; the most frequent execution errors with
   counts. This is where "where is execution failing?" gets its answer.
6. **Data quality** — every `verify` and data gap carried over from COLLECT, and which
   metrics they weaken.

## Done

End the notes file with `Phase complete: YYYY-MM-DD` (real date from the shell).
````
