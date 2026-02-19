# DSL (Dynamic Stop Loss)

> 📥 **[Download dsl-system.md](dsl-system.md)** — send this file to your agent in Telegram

Automated trailing stop loss for leveraged perp positions on Hyperliquid. Works for both LONG and SHORT. Monitors price, ratchets profit floors through configurable tiers, auto-closes positions on breach. Self-contained — the script handles closing directly, no agent intervention needed for the critical path.

**Created by:** Jason Goldberg

## Changelog

### v3 — 19 Feb 2026

- **Self-closing via mcporter** — script now closes positions directly. Agent is no longer in the critical path for exits.
- **Full SHORT support** — all formulas, tier calculations, and floor logic are direction-aware.
- **`wallet` field required** in state — enables direct position closing.
- **`DSL_STATE_FILE` env var** — run multiple DSL instances for different positions.

### v2 — 18 Feb 2026

- **2-Phase system** — Phase 1 "Let it breathe" (wide retrace, patient) → Phase 2 "Lock the bag" (tight retrace, quick exit).
- **%-Based tier ratcheting** — replaces hard-coded dollar floors. Works for any position size, entry, or leverage.
- **Leveraged return calculation** — v1 used raw price % (wrong for leveraged positions). v2 calculates actual return on margin.
- **Smart floor resolution** — effective floor = max(tierFloor, trailingFloor). Tier protects early, trailing captures more as price runs.
