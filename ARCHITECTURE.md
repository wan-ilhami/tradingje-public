# Architecture

High-level, public-safe view of how tradingje is built. No strategy internals, thresholds, credentials, or broker/exchange identifiers — just the shape of the system.

## Pipeline shape

The system moves through three broad stages before anything reaches a paper-trading book:

1. **Universe discovery** — a broad candidate pool is pulled from the market at large, not a hand-picked watchlist.
2. **Scoring** — a suite of independent, rule-based technical engines evaluates candidates against measurable price/volume behaviour and produces ranked, directional signal candidates.
3. **Risk gating** — every candidate passes through code-level risk controls (position sizing, exposure limits, participation limits) before it's allowed anywhere near an order. A candidate that fails any gate is recorded but never traded.

Signals that clear every gate are simulated on a paper-trading broker — no real capital moves. Outcomes are tracked and fed into a calibration layer that measures how well predicted confidence matched realized results, closing the loop for future scoring.

## Deterministic by design

Every stage is deterministic: identical market data in produces identical decisions out. This is a conscious choice — the system is built to be auditable and reproducible, not to chase a black-box edge. Optional LLM-backed features exist for reporting/narrative purposes only, isolated from the decision path by an explicit architectural boundary that the test suite pins.

## Safety posture

Real-money trading is gated behind a deliberately strict, multi-dimensional review before it's even eligible for consideration — spanning sustained paper performance across enough time and enough closed trades to be statistically meaningful, not just a lucky streak. The default and fallback state is always simulated (paper) trading. This gate exists specifically so that a single good week can't accidentally graduate the system to real capital.

## Components

- **Prediction engines** — the rule-based scoring layer; multiple independent engines, each producing its own signal candidates on its own logic.
- **Risk & execution** — sizing, exposure limits, and the paper-broker integration that simulates fills realistically (slippage, commissions) without touching a real venue.
- **Feedback & calibration** — outcome tracking that turns raw win/loss data into calibrated confidence for future scoring.
- **Dashboard** — a web UI for monitoring signals, paper-book performance, and system health.
- **Backend** — API + background workers + scheduled tasks orchestrating the scan → score → gate → paper-trade → feedback loop on a recurring cycle.

## What this repo doesn't describe

Engine-specific logic, exact thresholds, gate parameters, backtest results, broker/exchange names, and anything that would let someone reconstruct the actual trading edge. Those stay in the private repository.
