# Automation Lab

> Purpose: the home for code — scanners, backtests, analytics — once journal-proven logic
> is ready to become programmatic. It ships empty on purpose; these conventions exist so
> the first piece of code lands reproducible instead of improvised.

## Layout

```text
lab/
├── scanners/     # Code that finds candidates matching a setup's rules
├── backtests/    # Code + results that test a setup version against historical data
└── analytics/    # Shared utilities: metric calculations, data loaders, plots
```

## Conventions (read before adding code)

1. **Everything declares what it tests.** Every scanner and backtest states, in a header
   comment or adjacent README: the setup file and VERSION it implements (e.g.
   `setups/breakout-pullback-long.md v3`), the exact data source (a path under
   `reference/`), the parameters, and the run date.
2. **Reproducible or it doesn't count.** Versioned code, deterministic inputs, no manual
   tweaks mid-run. A result that can't be re-run from what's committed is not evidence.
3. **`reference/` stays read-only.** Code reads imports in place; derived datasets are
   written inside `lab/`, never back into `reference/`.
4. **Results flow through reviews, not around them.** A backtest result that suggests a
   rule change becomes a proposal (cite it in the next review, or directly in the setup's
   changelog with the backtest as the stated reason). Code never silently edits setup
   files, trade files, or STATE.md.
5. **Metric parity.** Computed metrics use the definitions in
   `review-generation/README.md` — same R, same expectancy — so backtest numbers and
   journal numbers stay comparable.
6. **Local-first.** Prefer plain local tooling (Python scripts, notebooks, SQLite at
   most) runnable inside this VS Code workspace; no cloud services unless the user asks.

## Promotion Path

Journal (discretionary, logged) → review report says "ready for the lab" → backtest here
against a fixed setup version → results feed the setup changelog → only then automate the
scanner/execution. Each step keeps its evidence on disk.
