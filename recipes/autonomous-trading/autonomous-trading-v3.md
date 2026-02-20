# Recipe: Autonomous Trading Strategy v4

Give your agent a budget, a target, and a deadline — then let it trade.

**v4 enhancements over v3 (all configurable, backward-compatible):**

- Trade journaling: logs full scanner snapshot at entry for post-hoc learning
- Directional exposure guard: checks total LONG vs SHORT notional before opening
- Time-aware scan frequency: optional schedule for different market sessions
- References DSL v3 and Scanner v4 for improved protection and scoring

## Prerequisites

Install these two companion recipes first:

1. **Dynamic Stop Loss (DSL) v3** — enhanced trailing stops with per-tier retrace, velocity tracking, error handling
2. **Opportunity Scanner v4** — parallel fetches, BTC macro filter, cross-scan tracking, volatility-adjusted leverage

## Step 1: Ask the User

> What budget do you want to allocate? And what's your target — how much do you want to grow it to, and by when?

**Minimum budget: $500.**

From their answer, extract:

- **Budget** (e.g. $3,000) — minimum $500
- **Target** (e.g. $7,000)
- **Deadline** (e.g. 3 days from now)

Then ask about risk tolerance:

- **Conservative**: max 2 positions, max 5x leverage, tight stops
- **Moderate**: max 3 positions, max 7x leverage, balanced stops
- **Aggressive**: max 5 positions, max 10x leverage, wider stops

Default to **Moderate** if they don't have a preference.

---

## Step 2: Calculate the Playbook

### Risk Rules (scale to budget)

| Parameter                           | Conservative     | Moderate          | Aggressive        |
| ----------------------------------- | ---------------- | ----------------- | ----------------- |
| Max concurrent positions            | 2                | 3                 | 5                 |
| Max per position                    | 40% of budget    | 50% of budget     | 50% of budget     |
| Max leverage                        | 5x               | 7x                | 10x               |
| Daily loss limit                    | -5% of budget    | -10% of budget    | -15% of budget    |
| Total drawdown cap                  | -15% of budget   | -25% of budget    | -35% of budget    |
| Min scanner score                   | 200              | 175               | 175               |
| Min risk/reward                     | 3:1              | 2:1               | 1.5:1             |
| Cooldown after 2 consecutive losses | 30 min           | 15 min            | 5 min             |
| Max net directional exposure (v4)   | 100% of budget   | 150% of budget    | 200% of budget    |
| BTC macro filter (v4)               | Enabled (strict) | Enabled (default) | Enabled (relaxed) |

### v4: Directional Exposure Guard

Before opening any position, compute net directional exposure:

```
total_long_notional = sum(margin * leverage for all LONG positions)
total_short_notional = sum(margin * leverage for all SHORT positions)
net_exposure = abs(total_long_notional - total_short_notional)
net_exposure_pct = net_exposure / budget * 100
```

**Rules (configurable per risk profile):**

| Profile      | Max Net Exposure | Action when exceeded                      |
| ------------ | ---------------- | ----------------------------------------- |
| Conservative | 100% of budget   | Only opposite-direction trades allowed    |
| Moderate     | 150% of budget   | Same-direction trades reduced 50% in size |
| Aggressive   | 200% of budget   | Same-direction trades reduced 50% in size |

This prevents the "all eggs in one basket" scenario where you hold 3 LONG positions and a market-wide dump wipes all of them simultaneously.

### Position Sizing by Score

| Score Range | Position Size | Rationale                  |
| ----------- | ------------- | -------------------------- |
| 200+        | 100% of max   | High conviction            |
| 175–199     | 60–80% of max | Solid signal, reduced size |
| < 175       | Skip          | Below threshold            |

### Position Sizing Progression

1. **First trade**: 30% of max position size (calibration)
2. **Second trade**: 50% of max position size
3. **Third trade onward**: Full position size (if prior trades profitable)
4. **After a loss**: Drop back one step

---

## Step 3: Create the Strategy

```
1. Create a Custom strategy via `strategy_create_custom_strategy` with the user's budget
2. Poll `strategy_list` until status = ACTIVE (1-3 minutes)
3. Save the strategy ID and wallet address
```

> ⚠️ **CRITICAL:** Use `strategy_create_custom_strategy` — NOT `strategy_create`. The latter ALWAYS creates a mirror strategy.

---

## Step 4: Create the Playbook File

Save `auto-strategy.json` to track state:

```json
{
  "strategyId": "<from step 3>",
  "wallet": "<strategy wallet address>",
  "initialBudget": 3000,
  "target": 7000,
  "startDate": "2026-02-18",
  "deadline": "2026-02-21",
  "riskProfile": "moderate",
  "rules": {
    "maxConcurrentPositions": 3,
    "maxSingleAllocation": 1500,
    "maxLeverage": 7,
    "dailyLossLimit": -300,
    "totalDrawdownCap": -750,
    "minScannerScore": 175,
    "minRiskReward": 2,
    "cooldownAfterConsecutiveLosses": 2,
    "autonomousExecution": false,
    "maxNetExposurePct": 150,
    "flipRules": {
      "enabled": true,
      "minConviction": 4,
      "checkIntervalMin": 5
    },
    "schedule": {
      "highActivity": {
        "hours": [13, 14, 15, 16, 17, 18, 19, 20],
        "scanInterval": 10
      },
      "mediumActivity": {
        "hours": [6, 7, 8, 9, 10, 11, 12, 21, 22],
        "scanInterval": 15
      },
      "lowActivity": { "hours": [0, 1, 2, 3, 4, 5, 23], "scanInterval": 30 }
    }
  },
  "trades": [],
  "activeTrades": [],
  "dailyPnL": {},
  "totalRealizedPnL": 0
}
```

### v4: Trade Journaling

When logging a trade to `trades[]`, include the full scanner snapshot that triggered it:

```json
{
  "tradeId": "trade-001",
  "asset": "ETH",
  "direction": "SHORT",
  "entry": 1955.2,
  "leverage": 7,
  "margin": 500,
  "notional": 3500,
  "openedAt": "2026-02-18T15:22:00Z",
  "scannerSnapshot": {
    "finalScore": 213,
    "scoreDelta": 33,
    "scanStreak": 3,
    "pillarScores": {
      "smartMoney": 100,
      "marketStructure": 50,
      "technicals": 63,
      "funding": 40
    },
    "risks": ["oversold RSI"],
    "btcContext": { "trend": "down", "chg1h": -1.2 },
    "atrPct": 1.85
  },
  "dslConfig": {
    "breachDecay": "soft",
    "phase1Retrace": 0.03,
    "tierRetrace": [null, null, 0.012, 0.01, 0.008, 0.006]
  },
  "closedAt": null,
  "exitPrice": null,
  "realizedPnl": null,
  "closeReason": null,
  "holdDurationMin": null
}
```

When a trade closes, update the entry with exit data. This creates a dataset for tuning scoring weights and risk parameters over time.

**Why this matters:** After 50+ trades, you can analyze: "What pillar scores correlated with winning trades? What risk flags appeared on losing trades? Does scoreDelta > 20 predict profitability?"

---

## Step 5: Set Up Cron Jobs

### 1. Opportunity Scanner (v4, every 10-30 minutes)

Runs the Scanner v4 recipe. Decision logic:

```
IF score >= 200 AND no disqualifying risks AND exposure guard passes:
  → Full position size
IF score 175-199 AND no disqualifying risks AND exposure guard passes:
  → Reduced position size (60-80%)
IF score < 175:
  → Skip
```

**v4: Exposure check before execution:**

```python
def check_exposure(new_direction, new_notional, active_trades, budget, max_pct):
    long_ntl = sum(t["margin"] * t["leverage"] for t in active_trades if t["direction"] == "LONG")
    short_ntl = sum(t["margin"] * t["leverage"] for t in active_trades if t["direction"] == "SHORT")

    if new_direction == "LONG":
        long_ntl += new_notional
    else:
        short_ntl += new_notional

    net = abs(long_ntl - short_ntl)
    net_pct = net / budget * 100

    if net_pct > max_pct:
        if new_direction == ("LONG" if long_ntl > short_ntl else "SHORT"):
            return "reduce"  # same direction as dominant — reduce size 50%
        else:
            return "ok"  # opposite direction — always allowed (reduces net exposure)
    return "ok"
```

**Disqualifying risks** (skip regardless of score):

- Extreme RSI: RSI < 20 for SHORTs, or RSI > 80 for LONGs
- Counter-trend on 4h with strength > 50
- Volume dying (ratio < 0.5 on both TFs)
- Funding heavily against you (> 50% annualized)
- BTC macro headwind > 30 pts (v4)

**Trade execution:**

1. Describe the trade plan to the user (unless `autonomousExecution` is true)
2. **v4: Check directional exposure** — reduce or skip if over threshold
3. Execute via `create_position` with `orderType: "MARKET"`
4. Create DSL v3 state file for the new position (include per-tier retrace config)
5. Enable DSL cron
6. **v4: Log trade with full scanner snapshot** to `auto-strategy.json`
7. Send Telegram confirmation

### 2. DSL Monitor (v3, every 2-3 minutes per position)

Uses DSL v3 recipe. Stagger crons as before.

**v4 agent behavior for DSL v3 output:**

- `velocity_toward_floor > 0.5` → consider increasing DSL cron frequency to 1 min
- `pending_close = true` → alert user, attempt manual close
- `consecutive_failures >= 3` → alert user about API issues
- `tier_changed = true` → notify user with details
- `distance_to_next_tier_pct < 2` → position approaching next tier lock

### 3. Smart Money Flip Detector (every 5 minutes)

Same as v3. No changes needed.

### 4. Portfolio Update (every 15 minutes)

```
📊 AUTO | 12:51 UTC | $2,999 | Realized +$14.51
Asset  Dir/Lev    Entry      Now        uPnL
ETH    SHORT 7x   $1,955.20  $1,949.65  +$20.41 (+2.0%)
SOL    LONG 7x    $80.99     $81.70     +$49.35 (+6.2%)

2/3 slots • DSL: no breaches • BTC: down (macro: -20 LONG)
Net exposure: 65% SHORT • Next scan 15min
```

v4 additions to portfolio update:

- BTC macro context
- Net directional exposure percentage

### v4: Time-Aware Scan Schedule (optional)

If `rules.schedule` is configured, the scanner cron interval adjusts by hour:

| Session         | Hours (UTC) | Scan Interval | Notes                             |
| --------------- | ----------- | ------------- | --------------------------------- |
| High activity   | 13-20       | 10 min        | US market overlap, highest volume |
| Medium activity | 6-12, 21-22 | 15 min        | EU/Asia sessions                  |
| Low activity    | 0-5, 23     | 30 min        | Low volume, wider DSL stops       |

During low-activity hours, the agent should also widen DSL Phase 1 retrace by 20% to avoid stops from thin-book wicks (configurable via `schedule.lowActivityRetraceMultiplier`).

---

## Step 6: The Trading Loop

```
┌─────────────────────────────────────────────┐
│  SCANNER v4 (10-30 min, time-aware)         │
│  → BTC macro filter applied to all scores   │
│  → Score opportunities across all perps     │
│  → Cross-scan tracking (scoreDelta, streak) │
│  → Filter by rules + risk flags             │
│  → Check directional exposure guard (v4)    │
│  → Open position if score >= threshold      │
│  → Log trade with scanner snapshot (v4)     │
├─────────────────────────────────────────────┤
│  SM FLIP DETECTOR (5 min)                   │
│  → Same as v3                               │
├─────────────────────────────────────────────┤
│  DSL v3 MONITOR (2-3 min per position)      │
│  → Per-tier retrace tightening              │
│  → Velocity tracking for urgency            │
│  → Error handling + close retry             │
│  → Breach decay (configurable)              │
├─────────────────────────────────────────────┤
│  PORTFOLIO UPDATE (15 min)                  │
│  → Account value, positions, PnL            │
│  → Net directional exposure (v4)            │
│  → BTC macro context (v4)                   │
├─────────────────────────────────────────────┤
│  DECISION ENGINE                            │
│  → Check daily loss limit                   │
│  → Check drawdown cap                       │
│  → Check slot availability                  │
│  → Check directional exposure (v4)          │
│  → Check cooldown timer                     │
│  → Decide: trade, hold, or stop             │
└─────────────────────────────────────────────┘
```

---

## Step 7: Safety Rails

### Hard Stops (automatic)

- **Daily loss limit**: Stop trading for the day if hit
- **Drawdown cap**: Stop trading entirely, alert user
- **Deadline**: Alert user on final day
- **Net exposure limit (v4)**: Only allow opposite-direction trades when exceeded

### Soft Warnings (alert user)

- Position approaching liquidation (< 2x distance)
- Single trade loss > 3% of budget
- Account value dropped below starting budget
- DSL breach count increasing
- **v4: DSL velocity high toward floor** — consider manual intervention
- **v4: BTC macro headwind active** — all LONG scores penalized

### What the Agent Should NEVER Do

- Use `strategy_create` for autonomous trading — use `strategy_create_custom_strategy`
- Use `dryRun: true` on `create_position` — it actually executes
- Open a position without checking exposure guard (v4)
- Close a strategy (`strategy_close`) casually — irreversible
- Hold same-asset opposing positions in one wallet
- Ignore extreme RSI warnings (< 20 or > 80)
- Leave DSL crons running after a position closes

---

## Step 8: Lessons from the Field

### What Works (v3 + v4 additions)

- **DSL protects profits.** v3 per-tier retrace tightening locks more at higher tiers.
- **Sizing up slowly is correct.**
- **The scanner is a filter, not a crystal ball.** v4 cross-scan tracking helps — rising `scoreDelta` increases confidence.
- **BTC macro filter prevents the worst losses.** Going LONG on alts during a BTC breakdown was the #1 source of catastrophic losses. The macro filter catches this.
- **Trade journaling enables learning.** After 20+ trades with full scanner snapshots, you can see which pillar scores predict winners.
- **Exposure guard prevents correlated blowups.** Three same-direction positions in correlated alts = portfolio-level risk. The guard forces diversification.
- **Limit orders beat polling crons** for conditional entries.
- **175 is a better threshold than 200.**
- **Counter-trend bounce trades work** with reversal patterns + favorable funding + SM flip.
- **Flip losing positions when SM reverses** — don't wait for DSL.

### What Doesn't Work

- **Forcing trades in low-conviction environments.**
- **Oversold RSI as a hard disqualifier** (< 20 is hard skip, 20-30 is warning).
- **Trading counter-trend with high leverage AND no reversal signals.**
- **Ignoring BTC macro trend.** If BTC is dumping, don't go long on alts no matter what the alt's scanner score says.
- **All positions in one direction.** Even if three different alts score well for LONG, opening all three gives you 3x the downside when the market turns.

---

## Customization Points

| Setting                  | Where           | Default  | Conservative     | Aggressive        |
| ------------------------ | --------------- | -------- | ---------------- | ----------------- |
| Scanner minimum score    | Playbook        | 175      | 200              | 175               |
| DSL Phase 1 retrace      | DSL state file  | 3%       | 5%               | 2%                |
| DSL Phase 2 retrace      | DSL state file  | 1.5%     | 2.5%             | 0.8%              |
| DSL per-tier retrace     | DSL tiers array | (global) | Yes, gentle      | Yes, tight        |
| DSL breach decay         | DSL state file  | "hard"   | "soft"           | "hard"            |
| Scan interval            | Cron / schedule | 15 min   | 15 min           | 10 min            |
| DSL check interval       | Cron            | 3 min    | 3 min            | 2 min             |
| Max concurrent positions | Playbook        | 3        | 2                | 5                 |
| Max net exposure (v4)    | Playbook        | 150%     | 100%             | 200%              |
| BTC macro filter (v4)    | scanner-config  | Enabled  | Strict modifiers | Relaxed modifiers |
| Trade journaling (v4)    | Playbook        | On       | On               | On                |

---

## Quick Reference: Key Senpi Tools

| Action                 | Tool                                                        |
| ---------------------- | ----------------------------------------------------------- |
| Create custom strategy | `strategy_create_custom_strategy`                           |
| Open position (market) | `create_position` (with `orderType: "MARKET"`)              |
| Open position (limit)  | `create_position` (with `orderType: "LIMIT"`, `limitPrice`) |
| Close position         | `close_position`                                            |
| Check positions/PnL    | `strategy_get_clearinghouse_state`                          |
| Smart money data       | `leaderboard_get_markets`                                   |
| Closed trade details   | `execution_get_closed_position_details`

## Quick Reference: Key Senpi Tools

| Action | Tool |
|---|---|
| Create custom strategy | `strategy_create_custom_strategy` |
| Open position (market) | `create_position` (with `orderType: "MARKET"`) |
| Open position (limit) | `create_position` (with `orderType: "LIMIT"`, `limitPrice`) |
| Close position | `close_position` |
| Check positions/PnL | `strategy_get_clearinghouse_state` |
| Smart money data | `leaderboard_get_markets` |
| Closed trade details | `execution_get_closed_position_details` |
