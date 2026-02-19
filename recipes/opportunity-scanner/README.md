# Opportunity Scanner

> 📥 **[Download opportunity-scanner-v3.md](opportunity-scanner-v3.md)** — send this file to your agent in Telegram

Screens all 500+ Hyperliquid perps to surface the highest-conviction trading setups. 3-stage funnel burns near-zero LLM tokens by doing all heavy computation in scripts, then hands a scored shortlist to the agent for final analysis.

**Created by:** Jason Goldberg

## Changelog

### v3 — 19 Feb 2026

- **3-stage funnel architecture** — bulk screen → smart money overlay → multi-timeframe deep dive.
- **4-pillar scoring** (0–400) — smart money, market structure, technicals, funding (25% each).
- **Freshness signal** from top trader peak data — detects whether smart money moves are live or stale.
- **Multi-timeframe candle analysis** — 4h trend (EMA crossover), 1h setup (RSI, S/R, patterns), 15m entry (momentum, divergence).
- **Candlestick pattern detection** — hammer, engulfing, doji, three soldiers/crows, and more on both 15m and 1h.
- **Volume-price divergence** — early reversal warning from 15m data.
- **Self-contained scripts** — `opportunity-scan.py` + `opportunity-report.sh`. Agent just forwards the formatted output.
