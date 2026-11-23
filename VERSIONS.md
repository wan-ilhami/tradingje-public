# Versions

tradingje carries three version numbers, each owned by one file in the private repository.

| Version | Meaning | Current |
|---|---|---|
| Backend | API and bot | 0.0.516 |
| Dashboard | web UI | 0.0.213 |
| Release | a deliberate milestone, cut on request only | 0.0.0 |

Backend and dashboard move by one patch step per change. The release number has not been cut yet.

## Recent changes (2026-11-24)
- Dashboard: weekly digest page, operations page (cron health), CSV export of orders, fills and the cash ledger.
- Reliability: the API refuses to start in production without its encryption key; unhandled errors are stored in an error table; a stale-cron flag on the health endpoint.
- Engineering: hash-pinned Python lockfile, dependency audit target, golden-file replay test of a recorded rebalance, frontend unit tests and a browser smoke test.
