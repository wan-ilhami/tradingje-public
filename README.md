# tradingje

**A paper-trading bot that rebalances a small US stock portfolio once a quarter.**

tradingje compares two simple, rule-based portfolios side by side with no real money at risk. Same market data and filings in, same holdings out: every decision is deterministic and reproducible. There is no AI or LLM anywhere in the decision path.

## What it does

- Rebalances two simulated books on a fixed quarterly calendar, whole shares only.
- Runs one book as a control and the other with an extra company-quality screen, so the gap between them measures what the screen adds.
- Executes on a simulated broker (fees and slippage modelled). Nothing ever sends an order to a real venue.
- Keeps an auditable ledger of every order, fill and cash movement, with equity curves stored daily.
- Serves a web dashboard: overview, orders, account, calendar, performance, a weekly digest, CSV exports and an operations page.

## Status

A research and validation system, not a trading product. Everything runs on paper.

## Stack

Python, FastAPI, Celery, PostgreSQL, Redis, Next.js, Docker. Deployed on Vercel with scheduled functions.

## What this repository is (and isn't)

A **public showcase**, not the application source. It shows the system's shape and safety posture, not its rules, thresholds or results.

- `ARCHITECTURE.md`: the component view.
- `VERSIONS.md`: version numbers and recent changes.
- `assets/screenshots/`: dashboard screenshots go here.
