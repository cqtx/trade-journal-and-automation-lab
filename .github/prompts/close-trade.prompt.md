---
description: Record exit fills, MAE/MFE, and the outcome in R for an open trade
agent: agent
---

Run the "Close a trade" workflow from `.github/copilot-instructions.md`:

1. Record the exit fills and exit date in the trade file.
2. Record MAE and MFE from user or broker data — mark `verify` if unknown, never estimate.
3. Compute the outcome: realized P&L ÷ initial R. Set Status: closed.
4. Update STATE.md (out of open trades, into Reviews Due); append a HISTORY.md entry.

Finish with a one-line recap: the outcome recorded and a reminder that the post-trade
review is due (`/review-trade`).
