---
description: Run the post-trade review — process graded separately from outcome — and archive
agent: agent
---

Run the "Review a trade" workflow from `.github/copilot-instructions.md`:

1. Grade the process — did execution follow the setup's rules as written at the trade's
   version? — separately from the outcome in R.
2. Fill the review section with the user: what worked, what failed, execution errors,
   rule implications.
3. Set Status: reviewed; move the file to `archive/trades/`.
4. Update STATE.md; append a HISTORY.md entry.

Finish with a one-line recap: grades recorded, file archived, status updated.
