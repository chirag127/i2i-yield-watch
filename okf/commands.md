---
type: Reference
description: CLI subcommands of i2i_watch and local checks, with healthy output examples.
tags: [cli, commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repo root. On Windows use the `py` launcher. Without an editable install, set `PYTHONPATH=src`.

## Install

```bash
pip install -e ".[browser,dev]"
playwright install chromium
```

## Scrape loop (default, no subcommand)

`py -m i2i_watch --iterations 1 -v`. Flags: `--iterations` (default 1; `0` = forever), `--interval` (default 60 s), `--reset-notify-state`, `--account`. CI runs `--iterations 0 --interval ${POLL_INTERVAL_S:-30}`. Needs network.

## Subcommands

| Command | Purpose | Money |
|---|---|---|
| `config` | Print effective gates | none |
| `wallet` | Print investable escrow balance | none, needs login |
| `invest [--live]` | Place investments | dry-run unless `--live` |
| `cancel [ids] [--all-invested] [--live]` | Reverse fundings | dry-run unless `--live` |
| `topup [--live]` | Start escrow top-up | dry-run unless `--live` |
| `digest` | Portfolio summary to Telegram | none |
| `drill-alert [--rate N]` | Send one synthetic loan alert | none |
| `emireport [--out PATH]` | EMI/default analytics JSON | none |

Most accept `--account` and `-v`.

### Healthy `config` output (verified 2026-12-07, offline)

```text
=== effective config (env -> account override -> default) ===
  account=chirag: rate >100% | credit >= 500 (no-score imputed 720) | top-up >150%
  per-loan cap: Rs 5,000 | min invest: Rs 1,000 | idle watchdog: 3d | notify gates: >40% (loud >100%)
  credit gate is centralized in config.py
```

## Tests

`py -m pytest -q`. Healthy output ends with `N passed`. UNTESTED on 2026-12-07: pytest was not installed in the local interpreter.
