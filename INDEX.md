# INDEX — File Map

> Static map of what each file and folder IS — never its current state (that lives in
> [STATE.md](STATE.md) only). Rebuildable from disk at any time with the "Reindex"
> workflow. One line per entry; update when files are added, moved, or removed.

## Top Level

- [README.md](README.md) — orientation: purpose, quick start, structure, limitations
- [STATE.md](STATE.md) — single source of truth for live state, always overwritten
- [HISTORY.md](HISTORY.md) — append-only dated log of actions and decisions
- [INDEX.md](INDEX.md) — this file
- [CLAUDE.md](CLAUDE.md) — working rules for Claude Code (identical copy)
- [AGENTS.md](AGENTS.md) — working rules for OpenAI Codex (identical copy)
- [GEMINI.md](GEMINI.md) — working rules for Gemini CLI (identical copy)

## Records

- [candidates/](candidates/) — trade ideas awaiting a go/no-go decision, one file per idea
- [candidates/_template.md](candidates/_template.md) — the whole-life trade file form
- [trades/](trades/) — entered/open trades (files promoted from candidates/)
- [attachments/](attachments/) — screenshots per trade slug, linked from trade files
- [setups/](setups/) — one file per setup: current rules + changelog
- [setups/_template.md](setups/_template.md) — setup definition form
- [market-notes/](market-notes/) — dated market/regime observations
- [market-notes/_template.md](market-notes/_template.md) — market note form
- [archive/trades/](archive/trades/) — closed and reviewed trades
- [archive/candidates/](archive/candidates/) — discarded ideas, each with a reason
- [reference/broker-exports/](reference/broker-exports/) — READ-ONLY broker statements/fills
- [reference/market-data/](reference/market-data/) — READ-ONLY raw data and scan exports

## Review Pipeline

- [review-generation/README.md](review-generation/README.md) — pipeline guide + metric
  definitions
- [review-generation/prompts/](review-generation/prompts/) — Initial-prompt.md + 3 phases
- [review-generation/output/](review-generation/output/) — generated review reports per run

## Automation Lab

- [lab/README.md](lab/README.md) — reproducibility conventions for code
- [lab/scanners/](lab/scanners/) — candidate-scanning code (empty until code arrives)
- [lab/backtests/](lab/backtests/) — backtest code and results (empty until code arrives)
- [lab/analytics/](lab/analytics/) — analysis utilities (empty until code arrives)

## Tooling

- [.github/copilot-instructions.md](.github/copilot-instructions.md) — working rules for
  Copilot (identical copy)
- [.github/prompts/](.github/prompts/) — slash-command shortcuts to the workflows
- [.markdownlint.json](.markdownlint.json) — markdown lint config
- [.vscode/settings.json](.vscode/settings.json) — wires Copilot instructions + markdownlint
