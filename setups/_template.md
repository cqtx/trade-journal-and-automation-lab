# Setup: <name>

> One file per setup. Copy this form to `setups/<kebab-case-setup-name>.md`. Current rules
> live at the top under a version number; every rule change bumps the version and adds a
> changelog entry below (append-only, newest first). Trades always record the setup AND
> version they were taken under, so review batches can compare versions honestly.

| Field           | Value                          |
| --------------- | ------------------------------ |
| Status          | <testing / proven / retired>   |
| Current version | v<N>                           |
| Created         | <YYYY-MM-DD>                   |

## Current Rules (v<N>)

- Market context: <regimes where this setup applies — match market-note tags>
- Entry trigger: <the exact condition that signals entry>
- Filters: <conditions that must also hold — volume, trend, sector, ...>
- Initial stop: <where and why>
- Position sizing: <rule — e.g. risk fixed amount or % per trade>
- Exits: <targets, trailing rules, time stop / max holding period>
- Invalidation: <what makes a pending signal void before entry>

## Performance

Judged on batches only — see the latest report in `review-generation/output/`. Do not
restate metrics here: reports are derived from the trade files and rebuilt on conflict.

## Changelog

> Append-only, newest first. Required fields: date, new version, what changed, reason
> (which review report or backtest triggered it).

- <YYYY-MM-DD> — v<N>: <what changed> — <reason, citing review-generation/output/... or a
  lab/backtests/ result>
- <YYYY-MM-DD> — v1: initial rules
