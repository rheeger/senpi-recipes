# Dynamic Stop Loss (DSL) v3 — Enhanced 2-Phase with Configurable Tier Ratcheting

## Overview

Automated trailing stop loss system for leveraged perp positions on Hyperliquid. Works for **both LONG and SHORT** positions. Monitors price via cron, ratchets profit floors upward through configurable tiers, and **auto-closes positions on breach** — no agent intervention required for the critical path.

**v3 enhancements over v2 (all backward-compatible with v2 state files):**

- Error handling: graceful degradation on API failure, retry logic on close, close verification
- Per-tier retrace tightening: lock profits tighter as you move through higher tiers (configurable)
- Breach decay: breach count decays instead of hard-resetting (configurable)
- Price velocity tracking: agent can detect flash crashes and increase urgency
- Output enrichment: tier_changed, elapsed_minutes, distance_to_next_tier, velocity

## Self-Contained Design

```
Script handles:              Agent handles:
✅ Price monitoring           📢 Telegram alerts
✅ High water tracking        🧹 Cron cleanup (disable after close)
✅ Tier upgrades              📊 Portfolio reporting
✅ Breach detection           🔄 Dynamic cron interval (from velocity)
✅ Position closing (via mcporter)
✅ State deactivation
✅ Close retry on failure
✅ Velocity computation
```

## How It Works

### Phase 1: "Let It Breathe" (uPnL < first tier)

- **Wide retrace**: configurable (default 3%) from high water mark
- **Patient**: configurable consecutive breach checks (default 3)
- **Absolute floor**: hard price floor to cap max loss
- **Breach decay**: configurable — `hard` (v2 behavior: reset to 0) or `soft` (decay by 1 per non-breach check)
- **Goal**: Don't get shaken out before the trade develops

### Phase 2: "Lock the Bag" (uPnL ≥ first tier)

- **Tight retrace**: configurable per-tier (default 1.5%, can tighten at higher tiers)
- **Quick exit**: configurable consecutive breaches (default 1-2)
- **Tier floors**: ratchet up as profit grows — never go back down
- **Effective floor**: best of tier floor and trailing floor

### Tier Ratcheting (%-Based on Leveraged Return)

Tiers are defined as `{triggerPct, lockPct}` — both based on **leveraged return** (not raw price move).

**NEW in v3:** Optional per-tier `retrace` field overrides the global Phase 2 retrace threshold. This lets you tighten trailing stops as profit grows — lock harder at higher tiers.

**Example tier config (aggressive tightening):**

| Trigger | Locks | Retrace        | Effect                        |
| ------- | ----- | -------------- | ----------------------------- |
| 10%     | 5%    | 1.5% (default) | Standard Phase 2 trailing     |
| 20%     | 14%   | 1.5% (default) | Same                          |
| 30%     | 22%   | 1.2%           | Tighter — locking real gains  |
| 50%     | 40%   | 1.0%           | Tighter still                 |
| 75%     | 60%   | 0.8%           | Protecting substantial profit |
| 100%    | 80%   | 0.6%           | Very tight — riding the top   |

> ⚠️ **CRITICAL — Direction Matters for All Formulas:**
>
> |                    | LONG                                     | SHORT                                    |
> | ------------------ | ---------------------------------------- | ---------------------------------------- |
> | **Tier floor**     | `entry × (1 + lockPct / 100 / leverage)` | `entry × (1 - lockPct / 100 / leverage)` |
> | **Absolute floor** | Below entry (e.g., entry × 0.97)         | Above entry (e.g., entry × 1.03)         |
> | **High water**     | Highest price seen                       | Lowest price seen                        |
> | **Trailing floor** | `hw × (1 - retrace)`                     | `hw × (1 + retrace)`                     |
> | **Breach**         | `price ≤ floor`                          | `price ≥ floor`                          |
> | **uPnL**           | `(price - entry) × size`                 | `(entry - price) × size`                 |

### Floor Resolution

At each check, the effective floor is the **best** of:

1. **Tier floor** — locked profit level (Phase 2 only)
2. **Trailing floor** — calculated from high water mark and retrace %
3. **Absolute floor** — hard minimum (Phase 1 only)

For LONGs, "best" = maximum (highest floor wins). For SHORTs, "best" = minimum (lowest floor wins).

## Architecture

```
┌─────────────────────────────────────────┐
│ Cron: every 1-5 min (per position)      │
├─────────────────────────────────────────┤
│ scripts/dsl-v3.py                       │
│ • Reads state from JSON file            │
│ • Fetches price (with error handling)   │
│ • Direction-aware (LONG + SHORT)        │
│ • Updates high water mark               │
│ • Checks tier upgrades                  │
│ • Per-tier retrace override             │
│ • Calculates effective floor            │
│ • Detects breaches (with decay option)  │
│ • Computes price velocity               │
│ • ON BREACH: closes with retry logic    │
│ • Optionally verifies close on-chain    │
│ • Outputs enriched JSON status          │
├─────────────────────────────────────────┤
│ Agent reads JSON output:                │
│ • status=error → alert after N failures │
│ • closed=true → alert user, disable cron│
│ • pending_close=true → manual followup  │
│ • tier_changed=true → notify user       │
│ • velocity high → reduce cron interval  │
│ • Otherwise → silent (HEARTBEAT_OK)     │
└─────────────────────────────────────────┘
```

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
    "absoluteFloor": 28.0
  },
  "phase2TriggerTier": 1,
  "phase2": {
    "retraceThreshold": 0.015,
    "consecutiveBreachesRequired": 2
  },
  "tiers": [
    { "triggerPct": 10, "lockPct": 5 },
    { "triggerPct": 20, "lockPct": 14 },
    { "triggerPct": 30, "lockPct": 22, "retrace": 0.012 },
    { "triggerPct": 50, "lockPct": 40, "retrace": 0.01 },
    { "triggerPct": 75, "lockPct": 60, "retrace": 0.008 },
    { "triggerPct": 100, "lockPct": 80, "retrace": 0.006 }
  ],
  "currentTierIndex": -1,
  "tierFloorPrice": null,
  "highWaterPrice": 28.87,
  "floorPrice": 28.0,
  "currentBreachCount": 0,
  "lastCheck": null,
  "lastPrice": null,
  "createdAt": "2026-02-18T15:22:00.000Z",

  "breachDecay": "soft",
  "closeRetries": 2,
  "closeRetryDelaySec": 3,
  "verifyClose": false,
  "consecutiveFetchFailures": 0,
  "pendingClose": false
}
```

### New v3 Fields (all optional, backward-compatible defaults)

| Field                      | Type                 | Default               | Description                                                           |
| -------------------------- | -------------------- | --------------------- | --------------------------------------------------------------------- |
| `breachDecay`              | `"hard"` or `"soft"` | `"hard"`              | `hard` = v2 behavior (reset to 0 on non-breach). `soft` = decay by 1. |
| `closeRetries`             | int                  | `2`                   | Number of close attempts per execution                                |
| `closeRetryDelaySec`       | int                  | `3`                   | Seconds between retry attempts                                        |
| `verifyClose`              | bool                 | `false`               | If true, verify position closed via clearinghouse after close         |
| `consecutiveFetchFailures` | int                  | `0`                   | Counter for consecutive API failures (auto-managed)                   |
| `pendingClose`             | bool                 | `false`               | Set true when close failed; forces retry on next cron tick            |
| `tiers[].retrace`          | float                | (global phase2 value) | Per-tier retrace override for Phase 2                                 |

> **`wallet` field is required** — the script uses it to call `close_position` on breach. This is the strategy wallet address, not the main wallet.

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
  "time": "2026-02-18T15:35:06Z",

  "tier_changed": false,
  "previous_tier": null,
  "elapsed_minutes": 13,
  "distance_to_next_tier_pct": 6.54,
  "velocity": -0.02,
  "velocity_toward_floor": 0.02,
  "pending_close": false,
  "consecutive_failures": 0
}
```

### New v3 Output Fields

| Field                       | Description                                                                    |
| --------------------------- | ------------------------------------------------------------------------------ |
| `tier_changed`              | `true` if a tier upgrade happened this check                                   |
| `previous_tier`             | Name of the previous tier (only set when tier_changed=true)                    |
| `elapsed_minutes`           | Minutes since `createdAt` — trade duration                                     |
| `distance_to_next_tier_pct` | How far uPnL% is from next tier trigger (null if at max tier)                  |
| `velocity`                  | Price change %/min since last check                                            |
| `velocity_toward_floor`     | Absolute velocity component moving toward floor (positive = approaching floor) |
| `pending_close`             | `true` if close failed and needs manual intervention                           |
| `consecutive_failures`      | Count of consecutive API fetch failures                                        |

## Customization

**Conservative (swing trades):**

```json
{
  "phase1": {
    "retraceThreshold": 0.05,
    "consecutiveBreachesRequired": 4,
    "absoluteFloor": "..."
  },
  "phase2": { "retraceThreshold": 0.025, "consecutiveBreachesRequired": 3 },
  "breachDecay": "soft",
  "tiers": [
    { "triggerPct": 15, "lockPct": 8 },
    { "triggerPct": 30, "lockPct": 20, "retrace": 0.02 },
    { "triggerPct": 50, "lockPct": 35, "retrace": 0.015 },
    { "triggerPct": 75, "lockPct": 55, "retrace": 0.012 }
  ]
}
```

**Moderate (day trades):**

```json
{
  "phase1": {
    "retraceThreshold": 0.03,
    "consecutiveBreachesRequired": 3,
    "absoluteFloor": "..."
  },
  "phase2": { "retraceThreshold": 0.015, "consecutiveBreachesRequired": 2 },
  "breachDecay": "soft",
  "tiers": [
    { "triggerPct": 10, "lockPct": 5 },
    { "triggerPct": 20, "lockPct": 14 },
    { "triggerPct": 30, "lockPct": 22, "retrace": 0.012 },
    { "triggerPct": 50, "lockPct": 40, "retrace": 0.01 },
    { "triggerPct": 75, "lockPct": 60, "retrace": 0.008 },
    { "triggerPct": 100, "lockPct": 80, "retrace": 0.006 }
  ]
}
```

**Aggressive (scalps):**

```json
{
  "phase1": {
    "retraceThreshold": 0.02,
    "consecutiveBreachesRequired": 2,
    "absoluteFloor": "..."
  },
  "phase2": { "retraceThreshold": 0.008, "consecutiveBreachesRequired": 1 },
  "breachDecay": "hard",
  "tiers": [
    { "triggerPct": 5, "lockPct": 2 },
    { "triggerPct": 10, "lockPct": 6, "retrace": 0.006 },
    { "triggerPct": 20, "lockPct": 14, "retrace": 0.005 },
    { "triggerPct": 30, "lockPct": 22, "retrace": 0.004 }
  ]
}
```

## API Dependencies

- **Price**: Hyperliquid `allMids` API (direct HTTP, no auth needed)
- **Close position**: Senpi `close_position` via mcporter
- **Verify close (optional)**: Senpi `strategy_get_clearinghouse_state` via mcporter

---

## 🔧 Source Code

> **For agents:** Extract the code block below into `scripts/dsl-v3.py` and `chmod +x`. Requires `python3` and `mcporter` (for auto-close). Create a state file per the schema above. Fully backward-compatible with v2 state files.

### scripts/dsl-v3.py

```python
#!/usr/bin/env python3
"""DSL v3 — Enhanced 2-phase with configurable tier ratcheting.
Supports LONG and SHORT. Auto-closes positions on breach via mcporter.
v3 adds: error handling, retry logic, per-tier retrace, breach decay,
velocity tracking, and enriched output. All new features are configurable
and backward-compatible with v2 state files."""
import json, sys, subprocess, os
from datetime import datetime, timezone

STATE_FILE = os.environ.get("DSL_STATE_FILE", "/data/workspace/trailing-stop-state.json")

with open(STATE_FILE) as f:
    state = json.load(f)

if not state.get("active"):
    if state.get("pendingClose"):
        pass  # continue to retry close
    else:
        print(json.dumps({"status": "inactive"}))
        sys.exit(0)

direction = state.get("direction", "LONG").upper()
is_long = direction == "LONG"
now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

# ─── Configurable behavior (v3, with v2 defaults) ───
breach_decay_mode = state.get("breachDecay", "hard")
close_retries = state.get("closeRetries", 2)
close_retry_delay = state.get("closeRetryDelaySec", 3)
verify_close = state.get("verifyClose", False)

# ─── Fetch price (with error handling) ───
try:
    r = subprocess.run(
        ["curl", "-s", "https://api.hyperliquid.xyz/info",
         "-H", "Content-Type: application/json",
         "-d", '{"type":"allMids"}'],
        capture_output=True, text=True, timeout=15
    )
    mids = json.loads(r.stdout)
    price = float(mids[state["asset"]])
except Exception as e:
    state["consecutiveFetchFailures"] = state.get("consecutiveFetchFailures", 0) + 1
    state["lastCheck"] = now
    with open(STATE_FILE, "w") as f:
        json.dump(state, f, indent=2)
    print(json.dumps({
        "status": "error",
        "error": f"price_fetch_failed: {str(e)}",
        "asset": state.get("asset"),
        "consecutive_failures": state["consecutiveFetchFailures"],
        "pending_close": state.get("pendingClose", False),
        "time": now
    }))
    sys.exit(1)

state["consecutiveFetchFailures"] = 0

entry = state["entryPrice"]
size = state["size"]
hw = state["highWaterPrice"]
phase = state["phase"]
breach_count = state["currentBreachCount"]
tier_idx = state["currentTierIndex"]
tier_floor = state["tierFloorPrice"]
tiers = state["tiers"]

# ─── If pending close from a previous failed attempt, force close logic ───
force_close = state.get("pendingClose", False)

# ─── Velocity tracking ───
velocity = 0
velocity_toward_floor = 0
if state.get("lastPrice") and state.get("lastCheck"):
    try:
        last_time = datetime.fromisoformat(state["lastCheck"].replace("Z", "+00:00"))
        elapsed_sec = (datetime.now(timezone.utc) - last_time).total_seconds()
        elapsed_min = elapsed_sec / 60
        if elapsed_min > 0:
            price_chg_pct = (price - state["lastPrice"]) / state["lastPrice"] * 100
            velocity = round(price_chg_pct / elapsed_min, 4)
    except (ValueError, TypeError):
        pass

# ─── uPnL (leveraged return on margin) — direction-aware ───
if is_long:
    upnl = (price - entry) * size
else:
    upnl = (entry - price) * size
margin = entry * size / state["leverage"]
upnl_pct = upnl / margin * 100

# ─── Update high water — direction-aware ───
if is_long and price > hw:
    hw = price
    state["highWaterPrice"] = hw
elif not is_long and price < hw:
    hw = price
    state["highWaterPrice"] = hw

# ─── Check tier upgrades ───
previous_tier_idx = tier_idx
tier_changed = False

for i, tier in enumerate(tiers):
    if i <= tier_idx:
        continue
    if upnl_pct >= tier["triggerPct"]:
        tier_idx = i
        tier_changed = True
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

# ─── Determine effective floor — direction-aware ───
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
    # v3: per-tier retrace override — falls back to global phase2 value
    if tier_idx >= 0:
        retrace = tiers[tier_idx].get("retrace", state["phase2"]["retraceThreshold"])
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

# ─── Compute velocity toward floor ───
if effective_floor and velocity != 0:
    if is_long:
        velocity_toward_floor = max(0, -velocity)
    else:
        velocity_toward_floor = max(0, velocity)

# ─── Check breach — direction-aware ───
if is_long:
    breached = price <= effective_floor
else:
    breached = price >= effective_floor

# v3: configurable breach decay
if breached:
    breach_count += 1
else:
    if breach_decay_mode == "soft":
        breach_count = max(0, breach_count - 1)
    else:
        breach_count = 0
state["currentBreachCount"] = breach_count

should_close = breach_count >= breaches_needed or force_close

# ─── Auto-close on breach (with retry logic) ───
closed = False
close_result = None
close_verified = None

if should_close:
    wallet = state.get("wallet", "")
    asset = state["asset"]
    if wallet:
        for attempt in range(close_retries):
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
                if cr.returncode == 0 and "error" not in close_result.lower():
                    closed = True
                    state["active"] = False
                    state["pendingClose"] = False
                    state["closedAt"] = now
                    state["closeReason"] = f"DSL breach: Phase {phase}, price {price}, floor {effective_floor}"
                    break
                else:
                    close_result = f"api_error_attempt_{attempt+1}: {close_result}"
            except Exception as e:
                close_result = f"error_attempt_{attempt+1}: {str(e)}"
            if attempt < close_retries - 1:
                import time; time.sleep(close_retry_delay)

        if not closed:
            state["pendingClose"] = True

        # v3: optional close verification
        if closed and verify_close:
            try:
                vr = subprocess.run(
                    ["mcporter", "call", "senpi", "strategy_get_clearinghouse_state", "--args",
                     json.dumps({"strategyWalletAddress": wallet})],
                    capture_output=True, text=True, timeout=15
                )
                ch_state = json.loads(vr.stdout)
                positions = ch_state.get("data", {}).get("assetPositions", [])
                still_open = any(
                    p.get("position", {}).get("coin") == asset
                    for p in positions
                )
                close_verified = not still_open
                if still_open:
                    state["pendingClose"] = True
                    state["active"] = True
                    close_result += " | VERIFY_FAILED: position still open"
            except Exception:
                close_verified = None
    else:
        close_result = "error: no wallet in state file"
        state["pendingClose"] = True

# ─── Save state ───
state["lastCheck"] = now
state["lastPrice"] = price
with open(STATE_FILE, "w") as f:
    json.dump(state, f, indent=2)

# ─── Build output ───
if is_long:
    retrace_from_hw = (1 - price / hw) * 100 if hw > 0 else 0
else:
    retrace_from_hw = (price / hw - 1) * 100 if hw > 0 else 0

tier_name = f"Tier {tier_idx+1} ({tiers[tier_idx]['triggerPct']}%→lock {tiers[tier_idx]['lockPct']}%)" if tier_idx >= 0 else "None"
previous_tier_name = None
if tier_changed and previous_tier_idx >= 0:
    t = tiers[previous_tier_idx]
    previous_tier_name = f"Tier {previous_tier_idx+1} ({t['triggerPct']}%→lock {t['lockPct']}%)"
elif tier_changed:
    previous_tier_name = "None (Phase 1)"

if tier_floor:
    if is_long:
        locked_profit = round((tier_floor - entry) * size, 2)
    else:
        locked_profit = round((entry - tier_floor) * size, 2)
else:
    locked_profit = 0

# Elapsed minutes since trade opened
elapsed_minutes = 0
if state.get("createdAt"):
    try:
        created = datetime.fromisoformat(state["createdAt"].replace("Z", "+00:00"))
        elapsed_minutes = round((datetime.now(timezone.utc) - created).total_seconds() / 60)
    except (ValueError, TypeError):
        pass

# Distance to next tier
distance_to_next_tier = None
next_tier_idx = tier_idx + 1
if next_tier_idx < len(tiers):
    distance_to_next_tier = round(tiers[next_tier_idx]["triggerPct"] - upnl_pct, 2)

print(json.dumps({
    "status": "inactive" if closed else ("error" if state.get("pendingClose") else "active"),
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
    "close_verified": close_verified,
    "time": now,
    # v3 enriched fields
    "tier_changed": tier_changed,
    "previous_tier": previous_tier_name,
    "elapsed_minutes": elapsed_minutes,
    "distance_to_next_tier_pct": distance_to_next_tier,
    "velocity": velocity,
    "velocity_toward_floor": round(velocity_toward_floor, 4),
    "pending_close": state.get("pendingClose", False),
    "consecutive_failures": state.get("consecutiveFetchFailures", 0)
}))
```

### Setup Checklist

1. Extract `scripts/dsl-v3.py` and `chmod +x`
2. Ensure `mcporter` is configured with Senpi auth
3. Create state file(s) per position (see schema above)
   - **`wallet` is required** — without it, auto-close won't work
   - **Double-check `direction`** — controls all LONG/SHORT math
   - **Calculate `absoluteFloor` correctly** for the direction
   - **Optional v3 fields**: `breachDecay`, per-tier `retrace`, `verifyClose`, `closeRetries`
4. Set up cron: `DSL_STATE_FILE=/path/to/state.json python3 scripts/dsl-v3.py`
5. Agent reads output for alerts and cron cleanup
6. **v3 agent behavior**: if `velocity_toward_floor > 0.5` (%/min), consider reducing cron interval to 1 min
7. **v3 agent behavior**: if `pending_close = true`, alert user for manual intervention
8. **v3 agent behavior**: if `consecutive_failures >= 3`, alert user about API issues

### Migration from v2

Drop-in replacement. v2 state files work as-is:

- `breachDecay` defaults to `"hard"` (v2 behavior)
- Per-tier `retrace` fields are optional (falls back to global `phase2.retraceThreshold`)
- All new output fields are additive
- `pendingClose` and `consecutiveFetchFailures` auto-initialize to defaults

To enable v3 features, add the optional fields to state files as desired.
