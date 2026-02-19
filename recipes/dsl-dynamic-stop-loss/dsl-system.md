# Dynamic Stop Loss (DSL) v2 — 2-Phase with %-Based Tier Ratcheting

## Overview
Automated trailing stop loss system for leveraged perp positions on Hyperliquid. Works for **both LONG and SHORT** positions. Monitors price via cron, ratchets profit floors upward through configurable tiers, and **auto-closes positions on breach** — no agent intervention required for the critical path.

## Self-Contained Design

```
Script handles:              Agent handles:
✅ Price monitoring           📢 Telegram alerts
✅ High water tracking        🧹 Cron cleanup (disable after close)
✅ Tier upgrades              📊 Portfolio reporting
✅ Breach detection
✅ Position closing (via mcporter)
✅ State deactivation
```

The script closes positions directly via `mcporter`. If the agent is slow, busy, or restarting, the position still gets closed on the next cron tick. The agent's role is reduced to notifications and housekeeping.

## How It Works

### Phase 1: "Let It Breathe" (uPnL < first tier)
- **Wide retrace**: 3% from high water mark
- **Patient**: requires 3 consecutive breach checks below floor
- **Absolute floor**: hard price floor to cap max loss (e.g., ~3% from entry)
- **Goal**: Don't get shaken out before the trade develops

### Phase 2: "Lock the Bag" (uPnL ≥ first tier)
- **Tight retrace**: 1.5% from high water mark
- **Quick exit**: 1–2 consecutive breaches to close (configurable)
- **Tier floors**: ratchet up as profit grows — never go back down
- **Effective floor**: best of tier floor and trailing floor

### Tier Ratcheting (%-Based on Leveraged Return)

Tiers are defined as `{triggerPct, lockPct}` — both based on **leveraged return** (not raw price move).

**LONG example** (10x leverage, entry $28.87, 1890 sz):

| Trigger | Locks | Price triggers at | Floor locks at | Protects |
|---------|-------|-------------------|----------------|----------|
| 10% | 5% | $29.16 | $29.01 | ~$273 |
| 20% | 14% | $29.45 | $29.27 | ~$764 |
| 30% | 22% | $29.74 | $29.51 | ~$1,201 |
| 50% | 40% | $30.31 | $30.02 | ~$2,183 |
| 75% | 60% | $31.04 | $30.60 | ~$3,274 |
| 100% | 80% | $31.76 | $31.18 | ~$4,366 |

**SHORT example** (7x leverage, entry $1,955, 3.58 sz):

| Trigger | Locks | Price triggers at | Floor locks at | Protects |
|---------|-------|-------------------|----------------|----------|
| 10% | 5% | $1,927 | $1,941 | ~$50 |
| 20% | 14% | $1,899 | $1,916 | ~$140 |
| 30% | 22% | $1,871 | $1,894 | ~$219 |

> ⚠️ **CRITICAL — Direction Matters for All Formulas:**
>
> | | LONG | SHORT |
> |---|---|---|
> | **Tier floor** | `entry × (1 + lockPct / 100 / leverage)` | `entry × (1 - lockPct / 100 / leverage)` |
> | **Absolute floor** | Below entry (e.g., entry × 0.97) | Above entry (e.g., entry × 1.03) |
> | **High water** | Highest price seen | Lowest price seen |
> | **Trailing floor** | `hw × (1 - retrace)` | `hw × (1 + retrace)` |
> | **Breach** | `price ≤ floor` | `price ≥ floor` |
> | **uPnL** | `(price - entry) × size` | `(entry - price) × size` |
>
> **Getting these backwards causes immediate false breaches or no protection at all.** The script handles this automatically via the `direction` field in the state file, but double-check when initializing state files manually.

The gap between trigger and lock (e.g., 10% trigger → 5% lock) gives breathing room so a minor pullback after hitting a tier doesn't immediately close the position.

**Ratchets never go down.** Once you hit Tier 2, Tier 1's floor is permanently superseded.

### Floor Resolution

At each check, the effective floor is the **best** of:
1. **Tier floor** — locked profit level (Phase 2 only)
2. **Trailing floor** — calculated from high water mark and retrace %
3. **Absolute floor** — hard minimum (Phase 1 only)

For LONGs, "best" = maximum (highest floor wins). For SHORTs, "best" = minimum (lowest floor wins).

## Architecture

```
┌─────────────────────────────────────────┐
│ Cron: every 3-5 min (per position)      │
├─────────────────────────────────────────┤
│ scripts/dsl-v2.py                       │
│ • Reads state from JSON file            │
│ • Fetches price from allMids API        │
│ • Direction-aware (LONG + SHORT)        │
│ • Updates high water mark               │
│ • Checks tier upgrades                  │
│ • Calculates effective floor            │
│ • Detects breaches                      │
│ • ON BREACH: closes position via        │
│   mcporter → sets state inactive        │
│ • Outputs JSON status                   │
├─────────────────────────────────────────┤
│ Agent reads JSON output:                │
│ • closed=true → alert user, disable cron│
│ • breached=true → alert user            │
│ • tier change → notify user             │
│ • Otherwise → silent                    │
└─────────────────────────────────────────┘
```

## Files

| File | Purpose |
|------|---------|
| `scripts/dsl-v2.py` | Core DSL engine — monitors, closes, outputs JSON |
| `trailing-stop-state.json` | Default state file (or use `DSL_STATE_FILE` env var) |

**Multiple positions:** Set `DSL_STATE_FILE=/path/to/state.json` environment variable to run separate DSL instances per position. Each position gets its own state file and cron job.

## State File Schema

```json
{
  "active": true,
  "asset": "HYPE",
  "direction": "LONG",
  "leverage": 10,
  "entryPrice": 28.87,
  "size": 1890.28,
  "wallet": "0xYourStrategyWalletAddress",
  "strategyId": "uuid-of-strategy",
  "phase": 1,
  "phase1": {
    "retraceThreshold": 0.03,
    "consecutiveBreachesRequired": 3,
    "absoluteFloor": 28.00
  },
  "phase2TriggerTier": 1,
  "phase2": {
    "retraceThreshold": 0.015,
    "consecutiveBreachesRequired": 2
  },
  "tiers": [
    {"triggerPct": 10, "lockPct": 5},
    {"triggerPct": 20, "lockPct": 14},
    {"triggerPct": 30, "lockPct": 22},
    {"triggerPct": 50, "lockPct": 40},
    {"triggerPct": 75, "lockPct": 60},
    {"triggerPct": 100, "lockPct": 80}
  ],
  "currentTierIndex": -1,
  "tierFloorPrice": null,
  "highWaterPrice": 28.87,
  "floorPrice": 28.00,
  "currentBreachCount": 0,
  "lastCheck": null,
  "lastPrice": null,
  "createdAt": "2026-02-18T15:22:00.000Z"
}
```

> **`wallet` field is required** — the script uses it to call `close_position` on breach. This is the strategy wallet address, not the main wallet.

### Absolute Floor Calculation

When creating a state file, calculate `absoluteFloor` based on direction:
- **LONG:** `entry × (1 - maxLoss% / leverage)` — e.g., 10x with 3% threshold → `28.87 × (1 - 0.03/10)` = $28.78
- **SHORT:** `entry × (1 + maxLoss% / leverage)` — e.g., 7x with 3% threshold → `1955 × (1 + 0.03/7)` = $1,963.38

Or use a simpler fixed percentage from entry (e.g., 3-4% raw price move as max loss).

## Output JSON Schema

```json
{
  "status": "active",
  "asset": "HYPE",
  "direction": "LONG",
  "price": 29.26,
  "upnl": 734.37,
  "upnl_pct": 13.46,
  "phase": 2,
  "hw": 29.28,
  "floor": 29.01,
  "trailing_floor": 28.84,
  "tier_floor": 29.01,
  "tier_name": "Tier 1 (10%→lock 5%)",
  "locked_profit": 272.77,
  "retrace_pct": 0.08,
  "breach_count": 0,
  "breaches_needed": 2,
  "breached": false,
  "should_close": false,
  "closed": false,
  "close_result": null,
  "time": "2026-02-18T15:35:06Z"
}
```

When a position is closed by the script, `closed=true` and `close_result` contains the API response. The agent should then disable the cron and send an alert.

## Cron Setup

**Per-position cron (every 3-5 min):**

```
DSL_STATE_FILE=/data/workspace/dsl-state-BTC.json python3 scripts/dsl-v2.py
```

The agent reads the JSON output and:
- `status=inactive` → disable this cron
- `closed=true` → alert user "🔴 Position closed by DSL", disable cron
- `breached=true` (not yet closing) → alert "⚠️ BREACH X/X"
- Tier change or new HW → optionally notify user
- Otherwise → silent (HEARTBEAT_OK)

### Staggering Multiple Positions

| Position | Interval | Offset |
|---|---|---|
| Position A | 3 min | :00 |
| Position B | 3 min | :01 |
| Position C | 3 min | :02 |

## How to Set Up a New Position

1. Open position via Senpi API (`create_position` with `orders` array)
2. Create a state file (e.g., `dsl-state-BTC.json`) with position details:
   - `active: true`, `asset`, `direction`, `leverage`, `entryPrice`, `size`
   - **`wallet`**: the strategy wallet address (required for auto-close)
   - Set `phase: 1`, `currentTierIndex: -1`, `tierFloorPrice: null`
   - Calculate `phase1.absoluteFloor` based on direction (see formula above)
   - Adjust `tiers` array to your risk preference
3. Create a cron job for the position (every 3-5 min)
4. DSL handles everything from there — monitoring, closing, deactivating

### When a Position Closes

The script handles steps 1-2 automatically:
1. ✅ **Closes position** via `mcporter call senpi close_position`
2. ✅ **Sets state file** `active: false`
3. 🤖 **Agent disables the cron** (reads `closed=true` from output)
4. 🤖 **Agent sends alert** to user

If the agent is down, steps 1-2 still happen. The cron continues firing but exits immediately on `active: false` — harmless until the agent cleans it up.

**Cross-check periodically:** Verify DSL state matches actual on-chain positions via `strategy_get_clearinghouse_state`. Fix any mismatches immediately.

## Customization

**Conservative (swing trades):**
```json
"phase1": {"retraceThreshold": 0.05, "consecutiveBreachesRequired": 4},
"phase2": {"retraceThreshold": 0.025, "consecutiveBreachesRequired": 3},
"tiers": [{"triggerPct": 15, "lockPct": 8}, {"triggerPct": 30, "lockPct": 20}, ...]
```

**Moderate (day trades):**
```json
"phase1": {"retraceThreshold": 0.03, "consecutiveBreachesRequired": 3},
"phase2": {"retraceThreshold": 0.015, "consecutiveBreachesRequired": 2},
"tiers": [{"triggerPct": 10, "lockPct": 5}, {"triggerPct": 20, "lockPct": 14}, ...]
```

**Aggressive (scalps):**
```json
"phase1": {"retraceThreshold": 0.02, "consecutiveBreachesRequired": 2},
"phase2": {"retraceThreshold": 0.008, "consecutiveBreachesRequired": 1},
"tiers": [{"triggerPct": 5, "lockPct": 2}, {"triggerPct": 10, "lockPct": 6}, ...]
```

> **Note:** Phase 2 with `consecutiveBreachesRequired: 1` means any single check below the floor triggers an immediate close. Tight but effective for locking gains on volatile assets.

### Phase 1 Retrace Threshold Tuning

| Threshold | Style | Notes |
|---|---|---|
| 1.5-2% | Tight scalps | Quick exits, may get stopped on noise |
| 2-3% | Balanced | Good default for most trades |
| 3-4% | Wide | For high-conviction plays, rides through volatility |
| 4-5% | Very wide | Swing trades, accepts deeper pullbacks |

## API Dependencies
- **Price**: Hyperliquid `allMids` API (direct HTTP, no auth needed)
- **Close position**: Senpi `close_position` via mcporter (auth handled by mcporter config)

> ⚠️ **Do NOT use `strategy_close_strategy`** to close individual positions. That closes the **entire strategy** (irreversible — liquidates all positions and returns funds). Use `close_position` which closes just one position.

---

## 🔧 Source Code

> **For agents:** Extract the code block below into `scripts/dsl-v2.py` and `chmod +x`. Requires `python3` and `mcporter` (for auto-close). Create a state file per the schema above.

### scripts/dsl-v2.py

```python
#!/usr/bin/env python3
"""DSL v2 — 2-phase with %-based tier ratcheting.
Supports LONG and SHORT. Auto-closes positions on breach via mcporter.
Outputs JSON status for agent to handle alerts and cron cleanup."""
import json, sys, subprocess, os
from datetime import datetime, timezone

STATE_FILE = os.environ.get("DSL_STATE_FILE", "/data/workspace/trailing-stop-state.json")

with open(STATE_FILE) as f:
    state = json.load(f)

if not state.get("active"):
    print(json.dumps({"status": "inactive"}))
    sys.exit(0)

direction = state.get("direction", "LONG").upper()
is_long = direction == "LONG"

# Fetch price
r = subprocess.run(
    ["curl", "-s", "https://api.hyperliquid.xyz/info",
     "-H", "Content-Type: application/json",
     "-d", '{"type":"allMids"}'],
    capture_output=True, text=True, timeout=15
)
mids = json.loads(r.stdout)
price = float(mids[state["asset"]])

entry = state["entryPrice"]
size = state["size"]
hw = state["highWaterPrice"]
phase = state["phase"]
breach_count = state["currentBreachCount"]
tier_idx = state["currentTierIndex"]
tier_floor = state["tierFloorPrice"]
tiers = state["tiers"]

now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

# uPnL (leveraged return on margin) — direction-aware
if is_long:
    upnl = (price - entry) * size
else:
    upnl = (entry - price) * size
margin = entry * size / state["leverage"]
upnl_pct = upnl / margin * 100

# Update high water — direction-aware
if is_long and price > hw:
    hw = price
    state["highWaterPrice"] = hw
elif not is_long and price < hw:
    hw = price
    state["highWaterPrice"] = hw

# Check tier upgrades
for i, tier in enumerate(tiers):
    if i <= tier_idx:
        continue
    if upnl_pct >= tier["triggerPct"]:
        tier_idx = i
        if is_long:
            tier_floor = round(entry * (1 + tier["lockPct"] / 100 / state["leverage"]), 4)
        else:
            tier_floor = round(entry * (1 - tier["lockPct"] / 100 / state["leverage"]), 4)
        state["currentTierIndex"] = tier_idx
        state["tierFloorPrice"] = tier_floor
        if phase == 1:
            phase = 2
            state["phase"] = 2
            breach_count = 0
            state["currentBreachCount"] = 0

# Determine effective floor — direction-aware
if phase == 1:
    retrace = state["phase1"]["retraceThreshold"]
    breaches_needed = state["phase1"]["consecutiveBreachesRequired"]
    abs_floor = state["phase1"]["absoluteFloor"]
    if is_long:
        trailing_floor = round(hw * (1 - retrace), 4)
        effective_floor = max(abs_floor, trailing_floor)
    else:
        trailing_floor = round(hw * (1 + retrace), 4)
        effective_floor = min(abs_floor, trailing_floor)
else:
    retrace = state["phase2"]["retraceThreshold"]
    breaches_needed = state["phase2"]["consecutiveBreachesRequired"]
    if is_long:
        trailing_floor = round(hw * (1 - retrace), 4)
        effective_floor = max(tier_floor or 0, trailing_floor)
    else:
        trailing_floor = round(hw * (1 + retrace), 4)
        effective_floor = min(tier_floor or float('inf'), trailing_floor)

state["floorPrice"] = round(effective_floor, 4)

# Check breach — direction-aware
if is_long:
    breached = price <= effective_floor
else:
    breached = price >= effective_floor

if breached:
    breach_count += 1
else:
    breach_count = 0
state["currentBreachCount"] = breach_count

should_close = breach_count >= breaches_needed

# Auto-close on breach
closed = False
close_result = None

if should_close:
    wallet = state.get("wallet", "")
    asset = state["asset"]
    if wallet:
        try:
            cr = subprocess.run(
                ["mcporter", "call", "senpi", "close_position", "--args",
                 json.dumps({
                     "strategyWalletAddress": wallet,
                     "coin": asset,
                     "reason": f"DSL breach: Phase {phase}, {breach_count}/{breaches_needed} breaches"
                 })],
                capture_output=True, text=True, timeout=30
            )
            close_result = cr.stdout.strip()
            closed = True
            # Deactivate state
            state["active"] = False
            state["closedAt"] = now
            state["closeReason"] = f"DSL breach: Phase {phase}, price {price}, floor {effective_floor}"
        except Exception as e:
            close_result = f"error: {str(e)}"
    else:
        close_result = "error: no wallet in state file"

# Save state
state["lastCheck"] = now
state["lastPrice"] = price
with open(STATE_FILE, "w") as f:
    json.dump(state, f, indent=2)

# Output
if is_long:
    retrace_from_hw = (1 - price / hw) * 100 if hw > 0 else 0
else:
    retrace_from_hw = (price / hw - 1) * 100 if hw > 0 else 0

tier_name = f"Tier {tier_idx+1} ({tiers[tier_idx]['triggerPct']}%→lock {tiers[tier_idx]['lockPct']}%)" if tier_idx >= 0 else "None"

if tier_floor:
    if is_long:
        locked_profit = round((tier_floor - entry) * size, 2)
    else:
        locked_profit = round((entry - tier_floor) * size, 2)
else:
    locked_profit = 0

print(json.dumps({
    "status": "inactive" if closed else "active",
    "asset": state["asset"],
    "direction": direction,
    "price": price,
    "upnl": round(upnl, 2),
    "upnl_pct": round(upnl_pct, 2),
    "phase": phase,
    "hw": hw,
    "floor": effective_floor,
    "trailing_floor": trailing_floor,
    "tier_floor": tier_floor,
    "tier_name": tier_name,
    "locked_profit": locked_profit,
    "retrace_pct": round(retrace_from_hw, 2),
    "breach_count": breach_count,
    "breaches_needed": breaches_needed,
    "breached": breached,
    "should_close": should_close,
    "closed": closed,
    "close_result": close_result,
    "time": now
}))
```

### Setup Checklist

1. Extract `scripts/dsl-v2.py` and `chmod +x`
2. Ensure `mcporter` is configured with Senpi auth (the script calls it for auto-close)
3. Create state file(s) per position (see schema above)
   - **`wallet` is required** — without it, auto-close won't work
   - **Double-check `direction`** — controls all LONG/SHORT math
   - **Calculate `absoluteFloor` correctly** for the direction
4. Set up cron: `DSL_STATE_FILE=/path/to/state.json python3 scripts/dsl-v2.py`
5. Agent reads output for alerts and cron cleanup
6. Position closing is handled by the script — agent is not in the critical path
