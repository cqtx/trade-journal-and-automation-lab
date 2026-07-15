---
description: Run the batch performance review pipeline (COLLECT → ANALYZE → REPORT)
agent: agent
---

Run the "Run a performance review" workflow from `.github/copilot-instructions.md`:

1. Follow `review-generation/prompts/Initial-prompt.md` through all three phases in
   order. It sets the run name and scope and ends with a verification checklist.
2. Afterwards, update STATE.md's "Last review run" and append a HISTORY.md entry.
3. Remind the user: adopting any proposed rule change is their decision — bump the setup's
   version and add a changelog entry citing the report.

Finish with a one-line recap: the report's path and the headline expectancy.
