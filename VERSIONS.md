# Versions

tradingje carries three version numbers, each owned by one file in the private repository.

| Version | Meaning | Current |
|---|---|---|
| Backend | API and bot | 0.0.537 |
| Dashboard | web UI | 0.0.229 |
| Release | a deliberate milestone, cut on request only | 0.0.0 |

Backend and dashboard move by one patch step per change. The release number has not been cut yet.

## Recent changes

### 2026-12-08
- Dashboard: Gold watch page (RM per gram from GLD and USD/MYR, daily chart, tested entry and exit setups; watch only).
- Dashboard: unsaved-changes guard, live-region announcements, book-name validation, compare-books trades, light and dark theme toggle, server reads moved to TanStack Query.
- Safety: sessions of a deleted user or a changed password are revoked within minutes.
- Backtest: delisted names included in the history, new experiment switches on the API and page.
- Engineering: dependencies bumped to latest, Postgres driver moved to psycopg 3, local Celery tasks fixed on macOS.

### 2026-12-04
- Dashboard: drawdown chart, book comparison, audit trail, stale-mark warning, dividends shown, accessible dialogs, chart text and tables, retry and sign-in redirect.
- Accounting: stock splits and dividends applied as corporate actions.
- Rebalance: resumes after a partial run; plan check understands splits; clearer gate detail and slippage cost.
- Export: streamed CSV with a truncation flag, new equity-snapshots export.
- Security: login, health, logging and backtest hardening; a credential is refused without an encryption key.

### 2026-11-28
- Deploy: production release requires a passing browser test and a post-deploy smoke check, with rollback on failure.
- Quality: accessibility scan in the browser tests, local load check, mutation testing of money code.

### 2026-11-24
- Dashboard: weekly digest page, operations page (cron health), CSV export of orders, fills and the cash ledger.
- Reliability: the API refuses to start in production without its encryption key; unhandled errors are stored in an error table; a stale-cron flag on the health endpoint.
- Engineering: hash-pinned Python lockfile, dependency audit target, golden-file replay test of a recorded rebalance, frontend unit tests and a browser smoke test.
