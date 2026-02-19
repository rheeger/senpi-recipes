# Autonomous Trading

> 📥 **[Download autonomous-trading-v3.md](autonomous-trading-v3.md)** — send this file to your agent in Telegram

Give your agent a budget, a target, and a deadline — it does the rest. Creates a strategy wallet, scans for opportunities, opens positions, protects profits with DSL, and enforces risk controls. You get Telegram alerts for every trade.

**Created by:** Jason Goldberg

## Prerequisites

Install these two recipes first (the agent needs them):

1. **[DSL (Dynamic Stop Loss)](../dsl-dynamic-stop-loss/)** — trailing stops and auto-closing
2. **[Opportunity Scanner](../opportunity-scanner/)** — market scanning and scoring

**Minimum budget:** $500 (recommend $1k+)

## Changelog

### v3 — 19 Feb 2026

- **3 risk profiles** — conservative, moderate, aggressive with full parameter matrices.
- **Calibration phase** — agent starts with small trades to verify execution before sizing up.
- **Cooldown periods** after losses.
- **Daily loss limits + total drawdown hard stops.**
- **Full Senpi API tool reference** — every tool the agent needs, with correct parameters and known gotchas.
