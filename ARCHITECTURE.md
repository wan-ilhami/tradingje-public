# Architecture

A public-safe view of how tradingje is built: shape only, no strategy parameters, credentials or broker identifiers.

```mermaid
flowchart LR
  Owner([Owner]) --> UI[Next.js dashboard]
  UI -->|authenticated proxy| API[FastAPI service]
  Cron[Scheduled jobs: Vercel Cron, Celery locally] --> API
  API --> DB[(PostgreSQL)]
  API --> Cache[(Redis: locks, job state)]
  API --> Bars[Price bars]
  API --> Filings[SEC filings]
  API --> Broker[Simulated broker]
  API --> Alerts[Telegram alerts]
```

## Flow

1. **Data in**: daily price bars and public company filings.
2. **Rebalance**: a deterministic rule picks the holdings for each book on the quarterly calendar; sells are sent before buys.
3. **Paper execution**: orders go to a simulated broker that models spread, fees and partial fills. No real capital moves.
4. **Accounting**: every order, fill and cash movement lands in an append-only ledger; equity snapshots are stored daily.
5. **Review**: the dashboard reads the ledger and snapshots; account breakers halt new entries on a negative cash balance or an accounting error.

## Components

- **Backend**: API plus scheduled tasks (Celery locally, serverless crons in production).
- **Accounting**: the account is the unit of truth for money; positions, orders, fills and ledger are separate tables, checked by hourly invariants.
- **Dashboard**: Next.js, login-gated, read-only apart from a few operator actions. Server reads go through one query cache; the browser never holds the API key.
- **Operations**: health endpoints, a stored error log, an audit trail and a cron-health page.

## Safety posture

The only broker is simulated. Moving to real money is outside the system's configuration space and needs an explicit owner decision in a code change. In production the API refuses to start without its API key and its encryption key.

## Not described here

Rules, thresholds, backtest results and anything that would let someone rebuild the edge. Those stay private.
