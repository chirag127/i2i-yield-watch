# i2i-yield-watch

## Commands

- Tests on Windows: `py -m pytest -q`.
- Before changing a scraper, fetch the real page and inspect its DOM. Use httpx
  for server-rendered pages or Playwright for JavaScript-rendered pages. Confirm
  URLs resolve; never guess selectors, column names, or URLs.
- Windows Playwright needs
  `args=["--no-sandbox","--disable-gpu","--disable-dev-shm-usage"]`.

Read [repository knowledge](./okf/index.md) and [workspace rules](C:/ws/AGENTS.md).
This repository owns its scraper, ranking, automation, and public dashboard notes.

## Ranking

- Notify sorting and auto-invest selection share one policy: return first,
  borrower credit score second, longer tenure third. Income and amount are minor
  tie-breakers.
- Missing credit scores use `config.NO_CREDIT_IMPUTED_SCORE` (720). They pass
  the 500 gate but remain High Risk / High Uncertainty, below real 750+ scores.
  Notifications must flag "no credit score".
- `scorer.py` owns the weighted score and `sort_loans`; `invest.select` owns
  auto-invest candidate ranking. Keep their policies aligned.
- `util.tenure_months` normalizes month strings, year strings, and integers.

## State and scheduled runs

- This is a Python scraper with Git-as-database and GitHub Actions cron.
  Scraped state lives in `data/*.json` and must be committed after each run.
- Preserve the workflow sequence:
  `git add data && git commit && git pull --rebase --autostash origin main && git push`.
  Missing state commits break deduplication and repeat notifications.
- Notify only on new items through Telegram bot `oriz127_bot`. Use
  `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` from GitHub secrets, sourced from
  the workspace vault. Never put their values in source or notes.
- Keep the concurrency queue (`cancel-in-progress: false`), rebase-before-push
  guard, and `if: failure()` Telegram step. GitHub schedules are best-effort;
  the queue and next run handle delays.

## Public/private boundary

- This repository is public, including its GitHub Pages dashboard. It owns
  scrape, score, notify, invest/cancel tooling and anonymized aggregate stats.
- Personal i2iFunding account records belong only in the private
  `chirag127/i2i-portfolio-data` repository.
- Never copy borrower names, per-loan account records, investor IDs, PAN,
  CIBIL reports, agreements, escrow/account numbers, or personal EMI/return
  analysis into this public repository. Keep automation and private portfolio
  analysis separate.
