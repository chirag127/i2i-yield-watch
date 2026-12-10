---
type: Policy
description: Evident design decisions in i2i-yield-watch.
tags: [decisions, ranking, safety, pii]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- **Ranking**: return first, then credit score, then tenure (longer is better), then income/amount. No credit score is ranked as 720 (`config.NO_CREDIT_IMPUTED_SCORE`) and flagged in alerts. Shared by `scorer.py` and `invest.select`.
- **git-as-DB**: state lives in committed `data/*.json`. Firestore was dropped as default after free-tier 429 errors. Cron must commit data back or dedup breaks.
- **Notify new only**: a loan is announced once, tracked in notify state files.
- **Safe-off money**: invest, cancel and top-up are dry-run unless `--live`. Default invest gate is rate above 100%.
- **PII boundary**: this repo is public. Account and borrower data lives in a separate private repo, enforced by `tests/test_pii_boundary.py`.
- **EMI report paused (2026-12-10)**: `emi-report.yml` cron removed, manual dispatch kept. Every run since 2026-11-26 failed (auto-login fails, fallback tokens get HTTP 403) and its push target `chirag127/i2i-funding-data` is archived. Re-enable only after login is fixed and the data repo is unarchived.
- **Cron reliability**: continuous scraper job with self-handoff; `tick.yml` (5-min cron) and `supervisor.yml` (workflow_run) restart dead runs; deploy split into `deploy.yml`; concurrency queue, rebase before push, failure ping to Telegram.
