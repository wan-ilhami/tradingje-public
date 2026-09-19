# tradingje

**A deterministic, quantitative research and paper-trading system for US equities.**

tradingje scans the eligible trading universe on measurable price/volume behaviour, scores candidates with rule-based technical engines, gates every candidate through code-level risk controls, paper-trades what survives, and measures outcomes to calibrate confidence into probability. Same bars in, same score out — every decision is reproducible.

## Signals are rule-based, not AI-generated

A common misconception about systems like this is that an LLM decides the trades. It doesn't. Every score, direction, and trade decision here comes from a deterministic technical engine — no AI/LLM influences a signal in any way. Optional LLM integrations exist purely for narrative/reporting features, entirely outside the decision path, and the system keeps producing signals with every one of them switched off.

## What it does

- Scans a broad, market-sourced universe of US equities (no static watchlist) on measurable technical criteria.
- Runs a suite of independent, rule-based technical engines, each producing a directional signal candidate.
- Applies risk gates and vetoes before any candidate reaches a paper-trading book.
- Executes and tracks outcomes on a paper (simulated) broker — no real capital is at risk.
- Feeds outcomes back into a calibration loop that scores how well past confidence predicted real results.

## Status: validation phase

This is a research and validation system, not a live trading product. A deliberately strict multi-criteria gate — spanning trade count, time-in-market, and risk-adjusted performance — has to be cleared before the system would even be *eligible* to consider real capital, and that gate has not been cleared. Everything running today trades on paper.

## Stack

Python · FastAPI · Celery · PostgreSQL · Redis · Next.js · Docker.

## What this repository is (and isn't)

This is a **public architecture showcase**, not the application source. It describes what the system does and how it's put together at a level that's useful for understanding the engineering, without exposing the actual trading logic.

- ❌ No strategy internals, signal thresholds, model configuration, backtest results, credentials, or broker/exchange integration details.
- ✅ Only the system's shape, its safety posture, and why it's built the way it is.

See [`ARCHITECTURE.md`](./ARCHITECTURE.md) for the component-level view.
