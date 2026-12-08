# tradingje

**A paper-trading bot that rebalances a small US stock portfolio once a quarter.**

tradingje compares two simple, rule-based portfolios side by side with no real money at risk. Same market data and filings in, same holdings out: every decision is deterministic and reproducible. There is no AI or LLM anywhere in the decision path.

Built for one owner who wants an honest, auditable answer to a single question: does a company-quality screen add anything to plain momentum? The two books run in parallel and are judged against each other after a full year.

## Screenshots

Seeded demo data, light theme.

| | |
|---|---|
| ![Account](assets/screenshots/account.png) | ![Performance](assets/screenshots/performance.png) |
| Account: equity, cash, risk and reserves | Performance: equity and drawdown against SPY |
| ![Compare books](assets/screenshots/compare-books.png) | ![Gold watch](assets/screenshots/gold.png) |
| Compare books side by side | Gold watch in RM per gram |
| ![Settings](assets/screenshots/settings.png) | |
| Settings: credentials vault and live-money gate | |

## Features

**Portfolio and rebalancing**
- Two simulated books run as an A/B: a control, and one with an extra company-quality screen built from public SEC filings.
- Quarterly rebalance on a fixed calendar, whole shares only, sells before buys.
- A rebalance that stops half way resumes with the same idempotency keys; a missed rebalance or a plan mismatch raises an alert.
- Next-rebalance preview with turnover, fee and residual-cash estimates.
- Reset one book to a fresh start with a chosen capital.

**Paper execution**
- Simulated broker that models spread, slippage, partial fills and real broker fee schedules per book.
- Per-book fee schedules editable in Settings.
- Paper only: the live-money gate is closed and nothing ever sends an order to a real venue.

**Accounting and safety**
- Append-only ledger of every order, fill and cash movement; separate positions, orders and fills tables.
- Daily mark-to-market and end-of-day equity snapshots; hourly integrity checks.
- Account breakers halt new entries on a negative cash balance, an accounting error or a drawdown limit.
- Stock splits and dividends applied as corporate actions.
- Credentials encrypted at rest; the API refuses to store one without a key.

**Dashboard**
- Overview: the book at a glance, open positions, next rebalance preview.
- Orders: open holdings and closed trades with realized P&L, ticker filter, CSV export of fills.
- Account: equity, P&L, cash, drawdown, capital utilisation, equity against SPY, ledger.
- Calendar: month view of daily marks, target and real result.
- Performance: overview against SPY with drawdown, compare books (time-weighted return, drawdown, fees, trades), and a backtest runner on daily history after fees.
- Gold: gold in RM per gram from GLD and USD/MYR (or GLD in US$), daily chart with moving averages and RSI, tested entry and exit setups; watch only.
- Digest: the last seven days (equity change, bought, sold, holding now, next rebalance).
- Document: both books, their setup, fees, schedule, risk and evidence on one page.
- Ops: last run of each scheduled job with per-step results, and an audit trail of changes.
- Settings: broker fee schedules, encrypted credential vault, alerts.
- Book picker, command palette search, light and dark themes, accessible tables beside every chart.
- CSV exports of orders, fills, the cash ledger and equity snapshots; an `.ics` calendar feed of rebalance dates.

**Operations**
- Login with rate limits (fails closed when Redis is down), session revocation when a user is removed or a password changes.
- Health, readiness and cron-health endpoints; request ids on every log line; unhandled errors stored in an error table.
- Scheduled jobs: rebalance, mark-to-market, end-of-day snapshot, integrity check, missed-rebalance and plan checks, preview refresh.
- Telegram alerts for the failures above.

## Tech stack

Python 3.13, FastAPI, Celery, SQLAlchemy, PostgreSQL, Redis; Next.js 16, React 19, TypeScript, TanStack Query, Tailwind; Alpaca for price bars, SEC EDGAR for filings. Deployed on Vercel with Neon and Upstash; scheduled functions replace Celery in production. Tested with pytest, bun test and Playwright (smoke and accessibility scan).

## How it is built

A FastAPI service owns the data and the schedule; a Next.js dashboard reads it through an authenticated proxy. The deciding code is a pure function of bars and filings, so a recorded rebalance is replayed against a recorded golden file in the tests. Money lives in one accounting module with invariants checked every hour. See `ARCHITECTURE.md` for the component view and `VERSIONS.md` for the change history.

## What this repository is (and isn't)

A **public showcase**, not the application source. It shows the system's shape and safety posture, not its rules, thresholds or results.

- `ARCHITECTURE.md`: the component view.
- `VERSIONS.md`: version numbers and recent changes.
- `assets/screenshots/`: dashboard screenshots.
