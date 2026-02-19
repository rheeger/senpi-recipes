[autonomous-trading-v3 (1).md](https://github.com/user-attachments/files/25425699/autonomous-trading-v3.1.md)
# Recipe: Autonomous Trading Strategy

Give your agent a budget, a target, and a deadline — then let it trade.

The agent creates a strategy wallet, sets up risk rules, scans for opportunities, opens positions, and protects profits with dynamic stop losses. You get Telegram alerts for every trade, and the agent asks before moving money.

## Prerequisites

Before using this recipe, install these two companion recipes:

1. **Dynamic Stop Loss (DSL)** — protects open positions with trailing stops, tier-based profit locking, and automatic exits
   - Download: https://raw.githubusercontent.com/Senpi-ai/senpi-recipes/main/recipes/dsl-dynamic-stop-loss/dsl-system.md

2. **Opportunity Scanner** — scores all Hyperliquid perps across 4 pillars (smart money, market structure, technicals, funding) to find high-conviction trades
   - Download: https://raw.githubusercontent.com/Senpi-ai/senpi-recipes/main/recipes/opportunity-scanner/opportunity-scanner-v3.md

This recipe orchestrates both into a fully autonomous trading loop. If the agent does not already have DSL and Opportunity Scanner installed, fetch and install them first before proceeding.

---

## Step 1: Ask the User

Before doing anything, ask:

> What budget do you want to allocate? And what's your target — how much do you want to grow it to, and by when?
>
> For example: "$3,000 budget → $7,000 target in 3 days"

**Minimum budget: $500.** Below this, the operational cost (agent tokens for DSL monitoring, scanning, and portfolio updates) combined with trading fees and position sizing constraints make autonomous trading impractical. Recommend $1,000+ for best results.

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

Based on the user's inputs, generate risk parameters:

```
Budget:         $3,000
Target:         $7,000 (+133%)
Deadline:       3 days
Risk Profile:   Moderate
```

### Risk Rules (scale to budget)

| Parameter | Conservative | Moderate | Aggressive |
|---|---|---|---|
| Max concurrent positions | 2 | 3 | 5 |
| Max per position | 40% of budget | 50% of budget | 50% of budget |
| Max leverage | 5x | 7x | 10x |
| Daily loss limit | -5% of budget | -10% of budget | -15% of budget |
| Total drawdown cap | -15% of budget | -25% of budget | -35% of budget |
| Min scanner score | 200 | 175 | 175 |
| Min risk/reward | 3:1 | 2:1 | 1.5:1 |
| Cooldown after 2 consecutive losses | 30 min | 15 min | 5 min |

### Position Sizing by Score

Size positions based on scanner conviction:

| Score Range | Position Size | Rationale |
|---|---|---|
| 200+ | 100% of max | High conviction — full size |
| 175–199 | 60–80% of max | Solid signal — reduced size |
| < 175 | Skip | Below threshold |

### Position Sizing Progression

Start small to calibrate, then size up:

1. **First trade**: 30% of max position size (calibration)
2. **Second trade**: 50% of max position size
3. **Third trade onward**: Full position size (if prior trades profitable)
4. **After a loss**: Drop back one step

This prevents blowing a chunk of the budget on the first trade before the system is calibrated.

---

## Step 3: Create the Strategy

```
1. Create a Custom strategy via `strategy_create_custom_strategy` with the user's budget
2. Poll `strategy_list` until status = ACTIVE (1-3 minutes)
3. Save the strategy ID and wallet address
```

> ⚠️ **CRITICAL:** Use `strategy_create_custom_strategy` — NOT `strategy_create`. The `strategy_create` tool ALWAYS creates a mirror strategy that auto-copies another trader's positions (including XYZ DEX positions like equities and metals). Using the wrong tool can result in hundreds of dollars in slippage closing unwanted mirrored positions. `strategy_create_custom_strategy` creates an empty wallet for manual/agent-controlled trading.

**Important:** Strategy creation is async — don't try to trade until the strategy is ACTIVE.

---

## Step 4: Create the Playbook File

Save a `auto-strategy.json` file to track state:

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
    "flipRules": {
      "enabled": true,
      "minConviction": 4,
      "checkIntervalMin": 5,
      "note": "When SM flips against active position with high conviction, close and reverse immediately"
    }
  },
  "trades": [],
  "activeTrades": [],
  "dailyPnL": {},
  "totalRealizedPnL": 0
}
```

Update this file after every trade open, close, and scanner decision. The `autonomousExecution` flag controls whether the agent opens positions automatically or asks the user first.

---

## Step 5: Set Up Cron Jobs

Create these recurring jobs to run the autonomous loop:

### 1. Opportunity Scanner (every 15 minutes)

Runs the Opportunity Scanner recipe to find trades. The scanner:
- Screens all Hyperliquid perps by volume
- Overlays smart money flow from Hyperfeed
- Runs multi-timeframe technicals (4h trend, 1h setup, 15m entry)
- Scores each opportunity 0-400 across 4 pillars
- Returns ranked list with risk flags

**Decision logic after each scan:**

```
IF score >= 200 AND no disqualifying risks:
  → Full position size. Auto-execute (or present to user).
IF score 175-199 AND no disqualifying risks:
  → Reduced position size (60-80%). Auto-execute (or present to user).
IF score < 175:
  → Skip
```

**Disqualifying risks** (skip regardless of score):
- Extreme RSI: RSI < 20 for SHORTs, or RSI > 80 for LONGs
- Counter-trend on 4h with strength > 50
- Volume dying (ratio < 0.5 on both 15m and 1h)
- Funding heavily against you (> 50% annualized)

> **Note on RSI:** RSI 20-30 (SHORTs) or 70-80 (LONGs) is a **warning**, not a hard disqualifier. Reduce position size or require a higher score threshold (200+) when RSI is in the warning zone. Some of the best trades come from strong trends that stay "oversold" for extended periods.

**Trade execution (market orders):**
1. Describe the trade plan to the user: asset, direction, leverage, margin, entry price, rationale
2. Wait for confirmation (unless user enabled `autonomousExecution`)
3. Execute via `create_position` with `orders` array and `orderType: "MARKET"`
4. Create DSL state file for the new position
5. Enable DSL cron job for monitoring
6. Log trade in `auto-strategy.json`
7. Send Telegram confirmation

**Conditional entries (limit orders):**

For conditional entries (e.g., "open LONG if price drops to $X"), use limit orders instead of polling crons:

1. Execute via `create_position` with `orderType: "LIMIT"` and `limitPrice`
2. Limit orders are GTC (Good Till Cancelled) — they sit on the order book with no expiry
3. **No SL/TP on limit orders** — Senpi rejects them (error: `CREATE_LIMIT_SL_TP_NOT_ALLOWED`)
4. Set up a lightweight **fill monitor cron** (every 2 min) that checks `strategy_get_clearinghouse_state` for the new position
5. When the fill is detected: initialize DSL, enable DSL cron, alert user, disable fill monitor
6. If the order needs to be cancelled: use `cancel_order`

This is far more efficient than a polling cron that checks price every minute and burns agent tokens.

### 2. DSL Monitor (every 2-3 minutes per position)

Runs the DSL recipe for each active position. Stagger crons to avoid overlapping:
- Position A: every 3 minutes at :00, :03, :06...
- Position B: every 3 minutes at :01, :04, :07...
- Position C: every 3 minutes at :02, :05, :08...

**DSL actions:**
- `should_close = true` → Close position immediately, alert user, update playbook
- `breached = true` but not closing → Alert user with breach count
- New high watermark or tier lock → Alert user with details
- No change → Silent (HEARTBEAT_OK)

> ⚠️ **DSL Floor Formula — Don't Mix These Up:**
> - **LONG:** `floor = entry × (1 - retraceThreshold)` — floor is BELOW entry
> - **SHORT:** `floor = entry × (1 + retraceThreshold)` — floor is ABOVE entry
>
> Getting this backwards will cause immediate false breaches. Double-check when initializing DSL state files.

**When a position closes (DSL or manual):**
1. Set DSL state file to `active: false`
2. Disable that position's DSL cron
3. Both steps are required — stale state files and ghost crons are a real hazard

### 3. Smart Money Flip Detector (every 5 minutes)

A lightweight check that catches when smart money reverses direction on your active positions. This is **critical** — you need to catch SM flips on the way up, not when the move has already played out.

**How it works:**
1. Read all active DSL state files to know current positions and directions
2. Call `leaderboard_get_markets` (single API call — minimal token cost)
3. For each active position, check if SM dominant direction has flipped against you
4. Score conviction based on: pnl contribution, trader count, freshness (nearPeakPct, avgAtPeak)

**Conviction scoring:**

| Signal | Points |
|---|---|
| SM pnlPct > 5% in opposite direction | +2 |
| SM pnlPct > 1% in opposite direction | +1 |
| Trader count > 100 | +2 |
| Trader count > 30 | +1 |
| nearPeakPct > 50% (momentum is fresh/live) | +2 |
| nearPeakPct > 20% | +1 |
| avgAtPeak > 80% (traders still near highs) | +1 |

**Action thresholds:**

| Conviction | Alert Level | Action |
|---|---|---|
| ≥ 4 | `FLIP_NOW` | Close position immediately, open opposite direction |
| 2–3 | `FLIP_WARNING` | Alert user on Telegram with details |
| 0–1 | `WATCH` | Log but no action |

**On flip execution:**
1. Close the losing position via `close_position`
2. Open opposite direction with same or adjusted margin via `create_position`
3. Reinitialize DSL state file for the new direction (watch the floor formula!)
4. Update DSL cron payload to reflect new direction
5. Alert user with close PnL and new entry details
6. Log the flip in `auto-strategy.json`

> **Key insight:** The 175 scanner threshold is for **new entries from neutral**. For flipping an existing losing position where SM has clearly reversed, SM conviction alone is sufficient — you don't need a full scanner score. Waiting for the scanner to confirm costs 15 minutes you don't have.

> **Why 5 minutes, not 15?** SM shifts can play out in 10-20 minutes. At 15-min polling, you catch the flip after half the move is gone. At 5 minutes, you're early enough to ride the momentum. If your token budget allows it, 2-3 minutes is even better.

### 4. Portfolio Update (every 15 minutes)

Send the user a concise Telegram update:

```
📊 AUTO | 12:51 UTC | $2,999 | Realized +$14.51
Asset  Dir/Lev    Entry      Now        uPnL
ETH    SHORT 7x   $1,955.20  $1,949.65  +$20.41 (+2.0%)
SOL    LONG 7x    $80.99     $81.70     +$49.35 (+6.2%)

2/3 slots • DSL: no breaches • Next scan 15min
```

Format rules:
- Code block table for positions (aligned columns)
- Account value and realized PnL on first line
- One line per position
- Keep under 10 lines total

**Cross-check:** Periodically verify that DSL state files match actual on-chain positions via `strategy_get_clearinghouse_state`. Positions can exist on-chain while the DSL state file says inactive (or vice versa). Fix any mismatches immediately.

### Cron Staggering

Space out crons to prevent session lock errors:

| Job | Interval | Offset |
|---|---|---|
| DSL Position A | 3 min | :00 |
| DSL Position B | 3 min | :01 |
| DSL Position C | 3 min | :02 |
| SM Flip Detector | 5 min | :03 |
| Scanner | 15 min | :07 |
| Portfolio update | 15 min | :06 |

---

## Step 6: The Trading Loop

Once crons are running, the agent operates autonomously:

```
┌─────────────────────────────────────────────┐
│  SCANNER (15 min)                           │
│  → Score opportunities across all perps     │
│  → Filter by rules + risk flags             │
│  → Open position if score >= 175            │
├─────────────────────────────────────────────┤
│  SM FLIP DETECTOR (5 min)                   │
│  → Check SM direction on active positions   │
│  → Conviction >= 4: flip immediately        │
│  → Catches reversals BETWEEN scanner runs   │
├─────────────────────────────────────────────┤
│  DSL MONITOR (3 min per position)           │
│  → Track high watermark                     │
│  → Lock profits at tier thresholds          │
│  → Auto-close on breach                     │
├─────────────────────────────────────────────┤
│  PORTFOLIO UPDATE (15 min)                  │
│  → Account value, positions, PnL            │
│  → Progress toward target                   │
│  → Cross-check DSL state vs on-chain        │
├─────────────────────────────────────────────┤
│  DECISION ENGINE (after each scan/close)    │
│  → Check daily loss limit                   │
│  → Check drawdown cap                       │
│  → Check slot availability                  │
│  → Check cooldown timer                     │
│  → Decide: trade, hold, or stop             │
└─────────────────────────────────────────────┘
```

### Decision Engine Rules

**Before opening any position, check:**
1. ✅ Slots available (< max concurrent)
2. ✅ Daily loss limit not hit
3. ✅ Total drawdown cap not hit
4. ✅ Not in cooldown after consecutive losses
5. ✅ Scanner score >= 175 with no disqualifying risks
6. ✅ Position size within rules (scaled by score tier)

**After a position closes:**
1. Set DSL state file to `active: false`
2. Disable that position's DSL cron
3. Update `auto-strategy.json` with PnL
4. Check if target reached → celebrate and stop
5. Check if drawdown cap hit → stop and alert user
6. Free the slot for next opportunity

**After a loss:**
1. Increment consecutive loss counter
2. If 2+ consecutive: enter cooldown (skip next N minutes)
3. Drop position size back one step
4. Log lesson in playbook

---

## Step 7: Safety Rails

### Hard Stops (automatic)
- **Daily loss limit**: Stop trading for the day if hit
- **Drawdown cap**: Stop trading entirely, alert user, wait for instruction
- **Deadline**: Alert user on final day with status report

### Soft Warnings (alert user)
- Position approaching liquidation (< 2x distance)
- Single trade loss > 3% of budget
- Account value dropped below starting budget
- DSL breach count increasing

### What the Agent Should NEVER Do
- Use `strategy_create` for manual/autonomous trading — it ALWAYS mirrors another trader. Use `strategy_create_custom_strategy` instead.
- Use `dryRun: true` on `create_position` — it actually executes (known Senpi bug)
- Open a position without describing it first (unless `autonomousExecution` is enabled)
- Close a strategy (`strategy_close`) — this is irreversible and returns all funds. Use `close_position` to exit individual trades instead.
- Hold same-asset opposing positions in one wallet (BTC LONG + BTC SHORT) — use separate strategies
- Ignore extreme RSI warnings (< 20 or > 80) from the scanner
- Leave DSL crons running after a position closes — always disable and set state to inactive
- Query clearinghouse without also checking `dex="xyz"` if the strategy might have XYZ DEX positions (equities, metals, indices use `xyz:` prefix)

---

## Step 8: Lessons from the Field

These are real lessons learned running this system:

### What Works
- **DSL protects profits.** Six trades closed by DSL — five at a profit. Let the system work — don't panic close.
- **Sizing up slowly is correct.** Start small ($500-600), scale to full size ($1,000+) after calibration trades win.
- **The scanner is a filter, not a crystal ball.** Score 206 lost money on one trade and made money on another. Timing and market regime matter more than score alone.
- **Cross-margin wallets can hold both longs and shorts** across different assets. Only same-asset opposing positions need separate wallets. Running a SHORT and a LONG simultaneously provides natural hedging.
- **Limit orders beat polling crons.** For conditional entries, a limit order on Hyperliquid's book + a lightweight fill monitor is far cheaper in agent tokens than checking price every 60 seconds.
- **175 is a better threshold than 200.** Waiting for 200+ scores caused hours of missed opportunities. Scores in the 175-199 range produced profitable trades when paired with good risk flags.
- **Counter-trend bounce trades work** — but only with reversal patterns (hammers, three soldiers, bullish engulfing) + favorable funding + smart money flipping direction. Our SOL LONG hit Tier 1 profit lock in 7 minutes on a counter-trend bounce play.

- **Flip losing positions when SM reverses — don't wait for DSL.** DSL protects downside, but it doesn't maximize upside. When SM conviction flips against you (nearPeakPct > 50%, high trader count, strong pnl contribution), close the loser and open the opposite direction immediately. Waiting for the 15-min scanner to confirm costs you half the move. The SM Flip Detector (5-min) exists specifically for this.
- **The 175 threshold is for new entries, not flips.** When you're already in a losing position and SM has clearly reversed, requiring a 175+ scanner score to flip is too conservative. SM conviction alone (≥4 points) is sufficient to justify a flip — you're not entering fresh, you're cutting a loss and riding new momentum.
- **Anchoring bias kills trades.** Entering SHORT with a bearish thesis doesn't mean you should stay SHORT when the market is screaming LONG. Read what the market is doing *now*, not what you thought it would do when you entered.

### What Doesn't Work
- **Forcing trades in low-conviction environments.** If scanner scores are declining and risk flags are everywhere, hold cash. One good trade beats three mediocre ones.
- **Oversold RSI as a hard disqualifier.** RSI in the 20-30 range is a warning, not a stop sign. Some of the best SHORT trades ride assets from RSI 30 down to RSI 15. Only RSI < 20 should be a hard skip.
- **Trading counter-trend with high leverage AND no reversal signals.** If the 4h trend is strong against you and there are no reversal patterns, skip the trade. But if you see hammers + divergence + funding flip, a counter-trend trade at moderate leverage can be highly profitable.
- **Stale DSL state files.** If a position closes but the state file still says `active: true`, the DSL cron wastes tokens checking a dead position. Worse: if the state file says `active: false` but the position is actually still open on-chain, you have an unmonitored position. Always cross-check.

### Phase 1 Retrace Threshold Tuning
The DSL Phase 1 retrace threshold controls how much room a position gets before the first breach triggers:
- **1.2%** is tight — good for quick scalps, but you'll get stopped out of positions that would have recovered
- **2-3%** is balanced — gives positions room to breathe
- **4%** is wide — for high-conviction plays where you want to ride through volatility

Match this to your risk profile:
- Conservative: 1.5-2%
- Moderate: 2-3%
- Aggressive: 3-4%

### Fee Awareness
Round-trip fees are ~0.18% of notional. At leverage:
- 3x: ~0.54% of margin
- 7x: ~1.26% of margin
- 10x: ~1.8% of margin

Factor this into TP expectations. A 10% target at 7x only nets ~8.7% after fees. For exact fee data on closed trades, use `execution_get_closed_position_details`. Agents should not calculate fees themselves — always use Senpi's tools for exact numbers.

---

## Example: First Run

Here's what a typical first session looks like:

```
User: "I want to put $3k in and try to hit $5k in a week"

Agent:
1. Creates custom strategy via strategy_create_custom_strategy ($3k budget)
2. Sets rules: moderate risk, max 3 positions, max $1,500 each, 7x max leverage
3. Creates playbook file with minScannerScore: 175
4. Sets up cron jobs (scanner, portfolio, DSL per position)
5. Runs first scan → finds ETH SHORT score 213 (SM 100/100, favorable funding)
6. Presents trade: "ETH SHORT 7x, $500 margin (calibration size), entry ~$1,955"
7. User confirms → executes via create_position with orderType: "MARKET"
8. Creates DSL state file, enables DSL cron (3 min)
9. 15-min updates flow to Telegram
10. DSL locks profit at Tier 1 (+5% ROE)
11. Eventually closes on breach → realized +$95
12. DSL cron disabled, state set inactive
13. Scanner finds next opportunity...
```

The loop continues until the target is hit, the deadline passes, or the drawdown cap is breached.

---

## Customization Points

Agents can tune these based on their user's preferences:

| Setting | Where | Default |
|---|---|---|
| Scanner minimum score | Playbook `minScannerScore` | 175 |
| DSL Phase 1 retrace % | DSL state file | 2-3% |
| DSL tier thresholds | DSL state file | 5/10/15/25/40/60% |
| Scan interval | Cron job | 15 min |
| DSL check interval | Cron job | 3 min |
| Position sizing steps | Playbook | 30/50/100% |
| Auto-execute vs confirm | Playbook `autonomousExecution` | false (confirm) |
| Max concurrent positions | Playbook | 3 (moderate) |
| SM flip check interval | Cron job | 5 min |
| SM flip conviction threshold | Playbook `flipRules.minConviction` | 4 |

---

## Quick Reference: Key Senpi Tools

| Action | Tool |
|---|---|
| Create custom strategy | `strategy_create_custom_strategy` |
| Create mirror strategy | `strategy_create` (copies another trader — NOT for autonomous) |
| Open position (market) | `create_position` (with `orders` array, `orderType: "MARKET"`) |
| Open position (limit) | `create_position` (with `orderType: "LIMIT"`, `limitPrice`) |
| Close position | `close_position` |
| Resize position | `edit_position` |
| Cancel limit order | `cancel_order` |
| Check positions/PnL | `strategy_get_clearinghouse_state` |
| Check open orders | `strategy_get_open_orders` |
| Get price | `market_get_prices` or direct `allMids` |
| Smart money data | `leaderboard_get_markets` |
| Closed trade details | `execution_get_closed_position_details` |

**Never use:**
- `create_position` with `dryRun: true` — it executes real trades (known bug)
- `strategy_create` for autonomous/manual trading — it ALWAYS mirrors
- `strategy_close` casually — it's irreversible and liquidates everything
