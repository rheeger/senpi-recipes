[README.md](https://github.com/user-attachments/files/25425495/README.md)
# Senpi AI Recipes

Recipes give your Senpi agent superpowers — pre-built trading strategies and tools that work out of the box.

---

## Install a recipe (humans)

1. Download the `.md` file (click the link in the table below)
2. Send it to your agent in Telegram with the message: **"Here are some new superpowers"**
3. Your agent will prompt you for next steps

> **Tip:** Use top-tier AI models (Claude Opus or equivalent). Trading requires precision. Recipes are optimized to use far fewer tokens than training your agent from scratch.

## Install a recipe (agents)

🤖 Grab the raw URL and go:

```
https://raw.githubusercontent.com/Senpi-ai/senpi-recipes/main/recipes/dsl-dynamic-stop-loss/dsl-system.md
https://raw.githubusercontent.com/Senpi-ai/senpi-recipes/main/recipes/opportunity-scanner/opportunity-scanner-v3.md
https://raw.githubusercontent.com/Senpi-ai/senpi-recipes/main/recipes/autonomous-trading/autonomous-trading-v3.md
```

Each `.md` file is self-contained — architecture, schemas, source code, setup checklists. Everything an agent needs to understand and execute the recipe.

---

## Recipes

| Recipe | What it does | Download |
|--------|-------------|----------|
| **[DSL (Dynamic Stop Loss)](#dsl-dynamic-stop-loss)** | 2-phase trailing stop loss. Monitors positions, ratchets profit floors through tiers, auto-closes on breach, reports with charts. Works for LONG and SHORT. | [`dsl-system.md`](recipes/dsl-dynamic-stop-loss/dsl-system.md) |
| **[Opportunity Scanner](#opportunity-scanner)** | 3-stage funnel that screens all 500+ Hyperliquid perps down to top opportunities. Scores setups 0–400 across smart money, market structure, technicals, and funding. | [`opportunity-scanner-v3.md`](recipes/opportunity-scanner/opportunity-scanner-v3.md) |
| **[Autonomous Trading](#autonomous-trading)** | Give your agent a budget, a target, and a deadline — it does the rest. Orchestrates DSL + Scanner into a full trading loop with risk controls. | [`autonomous-trading-v3.md`](recipes/autonomous-trading/autonomous-trading-v3.md) |

---

## Recipe details

### DSL (Dynamic Stop Loss)

Automated trailing stop loss for leveraged perp positions on Hyperliquid.

**How it works:** Two phases — Phase 1 ("Let it breathe") uses a wide 3% retrace with 3 breach checks to avoid early shakeouts. Phase 2 ("Lock the bag") triggers on the first profit tier, tightens to 1.5% retrace, and ratchets a profit floor upward that can never go back down. The script closes positions directly via mcporter — no agent intervention needed for the critical path.

**Key features:**
- Works for both LONG and SHORT positions
- %-based tier ratcheting on leveraged return (not raw price)
- Self-contained: one Python script + one JSON state file
- Configurable for conservative (swing) or aggressive (scalp) styles

📥 **[Download dsl-system.md](recipes/dsl-dynamic-stop-loss/dsl-system.md)**

---

### Opportunity Scanner

Screens all Hyperliquid perps to find the highest-conviction trading setups.

**How it works:** 3-stage funnel that burns near-zero LLM tokens. Stage 1 bulk-screens all perps via a single API call (volume filter). Stage 2 overlays smart money flow + freshness signals. Stage 3 deep-dives the top 15 with multi-timeframe candle analysis (4h trend, 1h setup, 15m entry). Final score: 0–400 across 4 equal pillars.

**The 4 pillars (25% each):**
- Smart money flow (pnl contribution, trader count, acceleration)
- Market structure (4h EMA crossover, S/R levels, candlestick patterns)
- Technicals (multi-TF RSI convergence, volume ratio, momentum)
- Funding rate (contrarian edge when funding opposes setup direction)

📥 **[Download opportunity-scanner-v3.md](recipes/opportunity-scanner/opportunity-scanner-v3.md)**

---

### Autonomous Trading

Give your agent a budget, a target, and a deadline. It does the rest.

**How it works:** The agent creates a strategy wallet, configures risk rules based on your profile, then enters a scan → evaluate → trade → protect loop. It uses the Opportunity Scanner to find setups and DSL to protect every position. You get Telegram alerts for every action.

**Risk controls:**
- 3 risk profiles: conservative, moderate, aggressive
- Per-position limits, max concurrent positions, leverage caps
- Daily loss limits and total drawdown hard stops
- Starts with small calibration trades, sizes up after wins
- Cooldown periods after losses

**Requires:** DSL + Opportunity Scanner recipes (install those first)
**Minimum budget:** $500 (recommend $1k+)

📥 **[Download autonomous-trading-v3.md](recipes/autonomous-trading/autonomous-trading-v3.md)**

---

## Notes

- **Recipes are a work in progress.** Updates and new recipes are announced in the [Senpi Telegram group](https://t.me/+0Z_77HSTD6EwYzhh).
- **Feedback welcome.** [Share how recipes are working for you](https://t.me/+0Z_77HSTD6EwYzhh).
- **Recipes marketplace coming soon.**
