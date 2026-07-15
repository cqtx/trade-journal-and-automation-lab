---
description: Promote a candidate to an open trade and record the actual fills
agent: agent
---

Run the "Enter a trade" workflow from `.github/copilot-instructions.md`:

1. Move the candidate file from `candidates/` to `trades/` (file name unchanged); set
   Status: entered.
2. Record the actual fills; recompute R at risk from the actual entry and stop.
3. Save screenshots to `attachments/{trade-slug}/` and link them from the trade file.
4. Move the trade from watchlist to open trades in STATE.md; append a HISTORY.md entry.

If the user decided no-go instead: record the reason under Decision, move the file to
`archive/candidates/`, remove it from the watchlist, and append HISTORY.md.

Finish with a one-line recap: the file moved and the status updates made.
