---
type: Architecture
description: Module layout and data flow of the i2i_watch Python package and its GitHub Actions.
tags: [python, scraper, github-actions, git-as-db]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

Python 3.11+ package `i2i_watch` in `src/`. Entry point `src/i2i_watch/__main__.py`.

## Flow

1. `sources/i2i.py` lists active loans via direct HTTP (`client.list_loans`). Playwright XHR scraper is debug-only, behind `I2I_ALLOW_BROWSER_FALLBACK=1`.
2. `transform.py` normalises raw rows into loan dicts.
3. `scorer.py` computes the yield score, priority and sort order.
4. `storage.py` writes state to `data/*.json` (default) or Firestore (`I2I_STORAGE=firebase`).
5. `pipeline.py` orchestrates the steps and calls `notify/channels.py` (Telegram, ntfy) for new qualifying loans.

## Money paths

- `client.py`: all i2i HTTP (login, wallet, invest, cancel, top-up). `auth.py` handles login.
- `invest.py`: pure select/rank/size logic plus orchestrator.
- `cancel.py`, `topup.py`: reverse fundings, escrow top-up.
- `accounts.py`: multi-account support (default account plus a secondary one).

## Other modules

- `bot.py`: Telegram command bot. `drill.py`: synthetic alert drill. `emireport.py`: EMI analytics snapshot.
- `config.py`: gates and defaults. `util.py`: helpers such as `tenure_months`.

## Workflows

`.github/workflows/`: `scrape.yml` (no cron; dispatched by `tick.yml`/`supervisor.yml`; continuous `--iterations 0`, 30s poll, 60s state commits, self-handoff before 340-min timeout), `invest.yml`, `cancel.yml`, `wallet-check.yml`, `digest.yml`, `emi-report.yml`, `telegram-bot.yml`, `supervisor.yml`, `tick.yml`, `alert-drill.yml`, `ci.yml`, `deploy.yml` (own `*/5` cron, deploys `main`), `megalinter.yml`. Shared setup action: `.github/actions/setup-i2i/action.yml`.

## Dashboard

`dashboard/` is a vanilla JS page that fetches `data/*.json`. Deployed to GitHub Pages.

Scraper path (verified in `sources/i2i.py` `fetch_all_loans`): direct HTTP primary; failure raises unless `I2I_ALLOW_BROWSER_FALLBACK=1`.
