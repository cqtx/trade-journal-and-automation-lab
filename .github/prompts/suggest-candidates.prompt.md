---
description: Suggest swing trade candidates from setups, market notes, and imported data
agent: agent
---

Run the "Suggest candidates" workflow from `.github/copilot-instructions.md`:

1. Read the current rules in `setups/` and the most recent `market-notes/` entry.
2. Look for user-imported scans or data under `reference/market-data/`. If there is no
   usable data, say so and ask for an export — never propose tickers or prices from memory.
3. Propose candidates only from that data, citing per idea: source file, setup matched,
   and why its current rules apply.
4. For each accepted idea, run the "Log a candidate" workflow (`/log-candidate`).

Finish with a one-line recap: how many ideas proposed, from which sources, and which were
logged.
