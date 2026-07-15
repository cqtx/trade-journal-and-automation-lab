# Trade Journal & Automation Lab

A workspace for finding swing trade candidates, recording the thesis behind each trade,
tracking outcomes, and reviewing results in batches to see whether the logic actually has
edge. Discretionary ideas enter as journal records; periodic reviews turn the accumulated
record into metrics, rule changes, and — eventually — logic ready for the automation lab.
Working rules live in the AI instruction file ([CLAUDE.md](CLAUDE.md) and its identical
copies), not here.

## Quick Start

1. Open this folder in VS Code and have your AI tool read its instruction file
   (`CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `.github/copilot-instructions.md`).
2. Define your first setup: copy `setups/_template.md` to `setups/{setup-name}.md` and fill
   in the rules as version v1.
3. Log a trade idea: copy `candidates/_template.md` to
   `candidates/YYYY-MM-DD-{ticker}-{setup}.md` (or ask the AI to "log a candidate").
4. As the trade progresses, the same file moves: `trades/` when entered, `archive/trades/`
   once closed and reviewed.
5. After a batch of trades has closed, run the review pipeline:
   `review-generation/prompts/Initial-prompt.md`.

## Folder Structure

```text
trade-journal-and-automation-lab/
├── README.md                        # This file — orientation only
├── STATE.md                         # Single source of truth for live state (always overwritten)
├── HISTORY.md                       # Append-only log of actions and decisions (newest first)
├── INDEX.md                         # Static file map — what each file IS, never status
│
├── candidates/                      # Trade ideas awaiting a go/no-go decision
│   └── _template.md                 # The trade file form (serves the file's whole life)
├── trades/                          # Entered/open trades — files moved here from candidates/
├── attachments/                     # Screenshots and chart images, one subfolder per trade slug
├── setups/                          # One file per setup: current rules (vN) + dated changelog
│   └── _template.md
├── market-notes/                    # Dated market observations / regime notes
│   └── _template.md
├── archive/                         # Closed trades and discarded candidates — moved, not deleted
│   ├── trades/
│   └── candidates/
├── reference/                       # READ-ONLY imports you bring in
│   ├── broker-exports/              # Fills, statements, trade confirmations
│   └── market-data/                 # Raw data, scan exports, watchlist dumps
│
├── review-generation/               # Batch review pipeline: COLLECT → ANALYZE → REPORT
│   ├── README.md                    # Usage guide + metric definitions (the single home)
│   ├── prompts/                     # Initial-prompt.md + one prompt per phase
│   └── output/                      # {YYYY-MM-DD}-{scope}/ reports (+ _notes/ working files)
│
├── lab/                             # Automation lab — scanners, backtests, analytics code
│   └── README.md                    # Reproducibility conventions (read before adding code)
│
├── .github/
│   ├── copilot-instructions.md      # Instruction file (identical to CLAUDE.md etc.)
│   └── prompts/                     # Slash-command shortcuts for the recurring workflows
├── CLAUDE.md · AGENTS.md · GEMINI.md  # Instruction files — identical independent copies
├── .markdownlint.json               # Markdown lint config
└── .vscode/settings.json            # Wires Copilot instructions + markdownlint
```

## What Gets Tracked

| Unit             | Lives in                        | Lifecycle                                       |
| ---------------- | ------------------------------- | ----------------------------------------------- |
| Trade idea       | One file, named on the day the  | `candidates/` → `trades/` (entered) →           |
|                  | idea is logged                  | `archive/trades/` (closed + reviewed), or       |
|                  |                                 | `archive/candidates/` (discarded, with reason)  |
| Setup            | `setups/{name}.md`              | Rules versioned in place: current rules on top, |
|                  |                                 | append-only changelog below                     |
| Market note      | `market-notes/YYYY-MM-DD.md`    | Written, kept; never edited retroactively       |
| Review report    | `review-generation/output/`     | Generated per run; rebuilt from trade files on  |
|                  |                                 | any conflict — trade files always win           |

## The Review Pipeline

```text
┌─────────────────────────────────────────────────────────────┐
│  1. COLLECT  → read each closed trade, one note per trade   │
│  2. ANALYZE  → metrics by setup / holding period / regime   │
│  3. REPORT   → edge findings, execution failures,           │
│                proposed rule changes (runs last)            │
└─────────────────────────────────────────────────────────────┘
```

Adopting a proposed rule change is your decision: bump the setup's version and add a
changelog entry citing the report.

## AI Tool Compatibility

| Tool           | Reads                             | Notes                                  |
| -------------- | --------------------------------- | -------------------------------------- |
| GitHub Copilot | `.github/copilot-instructions.md` | Slash commands in `.github/prompts/`   |
| Claude Code    | `CLAUDE.md`                       | Same content                           |
| OpenAI Codex   | `AGENTS.md`                       | Same content                           |
| Gemini CLI     | `GEMINI.md`                       | Same content                           |

The four instruction files are identical independent copies (never symlinks); an edit to
one is applied to all four in the same change.

## Handoff

To use this workspace with another AI tool, point the tool at this folder and have it read
the main instruction file (`CLAUDE.md` / `AGENTS.md` / `GEMINI.md` /
`.github/copilot-instructions.md`) first. Every rule it needs is there.

## Limitations

- **No live market data.** Nothing here fetches quotes or connects to a broker. Every
  price, fill, and statistic enters through you or the read-only `reference/` imports; the
  AI is instructed to never invent market facts.
- **Metrics are only as good as the logged fills.** Missing MAE/MFE or sloppy fill records
  degrade every downstream review; unknown values are marked `verify`, not guessed.
- **Small samples prove nothing.** Reviews flag any group with fewer than 10 trades as an
  insufficient sample; expectancy on a handful of trades is noise.
- **This is a journal and research aid, not trading advice.** Candidate suggestions only
  restructure data you supplied; they carry no forecast of profitability.
- Screenshots in `attachments/` are linked, not embedded — links break if you rename trade
  files (which is why the file name never changes).

## Customization

- The `reference/` subfolders (`broker-exports/`, `market-data/`) match a common broker
  workflow — rename or extend them to match your actual sources, and update INDEX.md.
- Grading scales (process grade A–F) and regime tags in the templates are suggestions —
  adjust them in the templates and the instruction files together.
- `lab/` ships empty by design; read `lab/README.md` before the first scanner or backtest
  goes in.
- If you change any working rule, edit all four instruction files in the same change.

_Document version: 1.0 | Created: 2026-07-14 | Author: Cesar Quinteros_
