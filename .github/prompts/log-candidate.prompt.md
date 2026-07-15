---
description: Log a new trade candidate with its thesis and plan
agent: agent
---

Run the "Log a candidate" workflow from `.github/copilot-instructions.md`:

1. Get today's date from the shell (`date '+%Y-%m-%d'`).
2. Copy `candidates/_template.md` to `candidates/YYYY-MM-DD-{ticker}-{setup}.md`.
3. Fill the header, thesis, and plan with the user; compute R at risk =
   abs(entry − stop) × size. Set Status: candidate.
4. Add the idea to STATE.md's watchlist; append a HISTORY.md entry.

Finish with a one-line recap: the file created and the status updates made.
