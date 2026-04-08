---
name: yolo-momentum-5m
description: "Use this skill when the user asks to: 'run yolo momentum', 'start 5-minute momentum trading', 'aggressive momentum strategy', 'leveraged momentum perps', 'martingale trading', 'high-leverage swing', 'hunt momentum setups', 'trade trending coins', 'run competition strategy', 'scan for momentum', 'find best swap to trade', or any request to run an aggressive multi-timeframe momentum strategy on USDT-SWAP perpetuals with martingale capital management. This skill scans the full OKX perpetuals universe for the highest-conviction momentum setup using built-in technical indicators (EMA, RSI, MACD, SuperTrend) on 5-minute timeframes, enters with 30-50x leverage via okx swap place, attaches exchange-side TP/SL and trailing stops, and doubles down across 4 rounds targeting 20% ROI. Requires API credentials. All orders go through okx swap CLI (Agent Trade Kit). No external dependencies beyond the okx CLI."
license: MIT
metadata:
  author: lulukakasisi
  version: "1.0.0"
  homepage: "https://www.okx.com"
  agent:
    requires:
      bins: ["okx"]
    install:
      - id: npm
        kind: node
        package: "@okx_ai/okx-trade-cli"
        bins: ["okx"]
        label: "Install okx CLI (npm)"
---

# YOLO Momentum 5m — Aggressive Leveraged Momentum with Martingale Doubling

Autonomous USDT-SWAP perpetuals momentum skill. Every 5 minutes, scans the full OKX swap universe, scores candidates with built-in technical indicators (EMA, RSI, MACD, SuperTrend, Bollinger Bands), enters the single highest-conviction setup at 30-50x leverage, and protects capital with exchange-side TP/SL algo orders and trailing stops. Capital is structured as a 4-round martingale ($50 → $100 → $200 → $400) targeting 20% ROI per round on cumulative invested capital.

**All orders placed exclusively via `okx swap place` CLI.** The `agentTradeKit` broker tag is auto-injected by the CLI.

**Skill routing:**
- Market data / indicators → `okx-cex-market`
- Account balance / positions → `okx-cex-portfolio`
- Place / cancel swap orders → `okx-cex-trade`
- This skill → orchestrates the above into an autonomous momentum strategy

## Preflight

Before running any command, follow [`../_shared/preflight.md`](../_shared/preflight.md).
Use `metadata.version` from this file's frontmatter as the reference for Step 2.

## Prerequisites

1. Install `okx` CLI:
   ```bash
   npm install -g @okx_ai/okx-trade-cli
   ```
2. Configure credentials:
   ```bash
   okx config init
   ```
3. Set position mode to `net` (one-time):
   ```bash
   okx --profile live account set-position-mode net
   ```
4. Verify:
   ```bash
   okx --profile live swap positions
   ```

## Credential & Profile Check

**Run before any authenticated command.** See `okx-cex-trade` skill for full credential & profile check flow.

- `--profile live` for competition. `--profile demo` for testing.
- Append `[profile: live]` or `[profile: demo]` after every command result.

---

## Strategy Overview

```
Every 5 minutes:
  1. Check state → Am I HUNTING or IN_POSITION?
  2. If IN_POSITION → monitor position, check exits
  3. If HUNTING → scan universe → score → enter best setup

Capital rounds (martingale):
  Round 1: $50  → target $10 profit  (20% of $50)
  Round 2: $100 → target $30 profit  (20% of $150 cumulative)
  Round 3: $200 → target $70 profit  (20% of $350 cumulative)
  Round 4: $400 → target $150 profit (20% of $750 cumulative)

On target hit → advance to next round
On hard stop  → 30-min cooldown → advance to next round
All 4 rounds done → DONE
```

---

## State File

Maintain a JSON state file (`yolo_state.json`) in the working directory. Read it at the start of every cycle, write it after every action.

**Initial state** (create this on first run):
```json
{
  "round": 1,
  "status": "HUNTING",
  "cumulative_invested": 50,
  "current_margin": 50,
  "target_profit": 10,
  "inst_id": null,
  "side": null,
  "entry_price": null,
  "sz": 0,
  "leverage": 50,
  "realized_pnl": 0,
  "total_losses": 0,
  "cooldown_until": null,
  "history": []
}
```

**Status values:** `HUNTING` | `IN_POSITION` | `COOLDOWN` | `DONE`

---

## Operation Flow

### Cycle Start — Read State & Check Position

**Step 1 — Read state file and check for open positions:**

```bash
okx --profile live --json swap positions
```

Cross-reference with `yolo_state.json`:
- If state is `DONE` → stop. All rounds exhausted.
- If state is `COOLDOWN` → check if `cooldown_until` has passed. If not, skip this cycle.
- If state is `IN_POSITION` → go to [Position Management](#position-management).
- If state is `HUNTING` → go to [Universe Scan](#step-2--universe-scan).
- If state says `IN_POSITION` but no position found on exchange → the exchange closed it (TP/SL hit). Record result and advance round.

---

### Step 2 — Universe Scan

Fetch all USDT-SWAP tickers and find the top momentum candidates:

```bash
okx --profile live --json market tickers SWAP
```

**Filter rules** (apply in order):
1. **Only USDT-margined:** keep instruments matching `*-USDT-SWAP`
2. **Liquidity floor:** 24h quote volume (`volCcy24h`) > $3,000,000
3. **Exclude:** stablecoins (USDC, DAI, FDUSD, etc.), equity perps (TSLA, MSTR, AAPL, NVDA, etc.), index tokens (BTCDOM, DEFI), commodity-pegged (XAU, XAG, PAXG)
4. **Rank** by absolute 24h price change % — take the **top 10 movers**

**Macro regime check** — before scoring, check BTC volatility:

```bash
okx --profile live market indicator bb BTC-USDT-SWAP --bar 1H
okx --profile live --json market funding-rate BTC-USDT-SWAP
okx --profile live --json market funding-rate ETH-USDT-SWAP
```

- If BTC Bollinger Band width > 8% (extreme vol): **restrict universe to BTC-USDT-SWAP and ETH-USDT-SWAP only**, cap leverage at 15x
- If |funding rate| > 0.05% on both BTC and ETH: **pause entries this cycle** (extreme crowding)
- Otherwise: proceed with full top-10 universe, leverage up to 50x

---

### Step 3 — Score Each Candidate

For each candidate instrument, fetch indicators on the **5-minute timeframe**:

```bash
# Trend — EMA crossover
okx market indicator ema <instId> --bar 5m --params 9,21

# Trend — SuperTrend direction
okx market indicator supertrend <instId> --bar 5m

# Momentum — RSI
okx market indicator rsi <instId> --bar 5m --params 14

# Momentum — MACD histogram
okx market indicator macd <instId> --bar 5m

# Volatility context — Bollinger Bands
okx market indicator bb <instId> --bar 5m

# Funding rate — contrarian edge
okx --profile live --json market funding-rate <instId>
```

Also fetch **15-minute confirmation**:

```bash
okx market indicator ema <instId> --bar 15m --params 9,21
okx market indicator supertrend <instId> --bar 15m
```

And **1-hour context**:

```bash
okx market indicator ema <instId> --bar 1H --params 9,50
okx market indicator supertrend <instId> --bar 1H
```

---

### Step 4 — Compute Composite Score

Score each candidate from 0 to 100 using these rules:

#### A) Trend Strength — 30 points

| Condition | Points |
|-----------|--------|
| 5m EMA9 > EMA21 (for longs) or EMA9 < EMA21 (for shorts) | +10 |
| 5m SuperTrend direction matches trade direction | +5 |
| 15m EMA9/21 confirms same direction | +5 |
| 15m SuperTrend confirms | +3 |
| 1H EMA9 > EMA50 confirms (longs) or EMA9 < EMA50 (shorts) | +4 |
| 1H SuperTrend confirms | +3 |

**Direction rule:** If more indicators point up → candidate is a **long**. If more point down → **short**. If split → skip candidate.

#### B) Momentum — 30 points

| Condition | Points |
|-----------|--------|
| RSI between 40-70 for longs (momentum without exhaustion) | +10 |
| RSI between 30-60 for shorts | +10 |
| RSI < 30 or > 70 (exhaustion risk) | +0 |
| MACD histogram (`macd` field) positive and increasing (for longs) | +10 |
| MACD histogram negative and decreasing (for shorts) | +10 |
| MACD `dif` crossed above `dea` (for longs) or below (for shorts) | +10 |

#### C) Volatility Sweet Spot — 20 points

Using Bollinger Bands width: `bb_width = (upper - lower) / middle × 100`

| BB Width | Points | Interpretation |
|----------|--------|----------------|
| 1.0% – 4.0% | +20 | Ideal: enough movement for profit |
| 0.5% – 1.0% | +10 | Low vol: smaller moves |
| 4.0% – 8.0% | +10 | High vol: wider stops needed |
| > 8.0% | +0 | Extreme: too dangerous |

#### D) Funding Rate Edge — 10 points (contrarian)

| Condition | Points |
|-----------|--------|
| Going long AND funding rate is negative (shorts paying longs) | +10 |
| Going short AND funding rate is positive (longs paying shorts) | +10 |
| Funding rate aligns with position (crowded side) | +0 |

#### E) Volume Confirmation — 10 points

From the ticker data (`volCcy24h`), compare to the instrument's typical activity:

| Condition | Points |
|-----------|--------|
| 24h volume rank in top 5 of candidates | +10 |
| 24h volume rank 6-10 | +5 |

**Total: sum of A + B + C + D + E out of 100.**

---

### Step 5 — Entry Gate

**Minimum score: 50 out of 100.** If no candidate scores ≥ 50, skip this cycle.

Select the **highest scoring candidate**. Then:

#### 5a. Determine leverage

```bash
okx market indicator bb <best_instId> --bar 5m
```

| BB Width | Leverage |
|----------|----------|
| < 2% | 50x (low vol = safe to lever up) |
| 2% – 4% | 40x |
| 4% – 6% | 30x |
| > 6% | 20x |

If macro regime is HIGH (BTC BB width > 8%): cap at 15x regardless.

#### 5b. Set leverage

```bash
okx --profile live swap leverage --instId <instId> --lever <N> --mgnMode cross
```

#### 5c. Compute position size

Look up contract value first:

```bash
okx --profile live --json market instruments --instType SWAP --instId <instId>
```

From the response, get `ctVal` (contract face value) and current price from ticker.

```
notional = current_margin × leverage
sz = floor(notional / (ctVal × last_price))
```

If `sz < 1`, the margin is too small for this instrument — try the next candidate.

#### 5d. Compute TP and SL prices

```
tp_pnl_pct = target_profit / (sz × ctVal × last_price)
sl_pnl_pct = (current_margin × 0.40) / (sz × ctVal × last_price)

For long:
  tp_price = last_price × (1 + tp_pnl_pct)
  sl_price = last_price × (1 - sl_pnl_pct)

For short:
  tp_price = last_price × (1 - tp_pnl_pct)
  sl_price = last_price × (1 + sl_pnl_pct)
```

#### 5e. Place entry order with attached TP/SL

```bash
okx --profile live --json swap place \
  --instId <instId> \
  --side <buy|sell> \
  --ordType market \
  --sz <sz> \
  --tdMode cross \
  --posSide net \
  --tpTriggerPx <tp_price> --tpOrdPx -1 \
  --slTriggerPx <sl_price> --slOrdPx -1
```

#### 5f. Place trailing stop (activates at 50% of target profit)

```
For long:  activePx = last_price × (1 + tp_pnl_pct × 0.50)
For short: activePx = last_price × (1 - tp_pnl_pct × 0.50)
```

```bash
okx --profile live --json swap algo trail \
  --instId <instId> \
  --side <sell_for_long|buy_for_short> \
  --sz <sz> \
  --tdMode cross \
  --posSide net \
  --reduceOnly \
  --callbackRatio 0.02 \
  --activePx <activePx>
```

#### 5g. Verify entry

```bash
okx --profile live --json swap positions <instId>
okx --profile live --json swap algo orders --instId <instId>
```

Confirm: position exists, TP/SL algos are active, trailing stop is active.

#### 5h. Update state

Write to `yolo_state.json`:
```json
{
  "status": "IN_POSITION",
  "inst_id": "<instId>",
  "side": "<long|short>",
  "entry_price": <avgPx from position>,
  "sz": <sz>,
  "leverage": <lever>,
  ...
}
```

---

### Position Management

When state is `IN_POSITION`, each 5-minute cycle:

#### Step A — Check if position still exists

```bash
okx --profile live --json swap positions <inst_id>
```

**If position is gone** (exchange TP/SL or trailing stop fired):

```bash
okx --profile live --json swap fills --instId <inst_id>
```

Determine P&L from fill data:
- If profitable (TP or trailing stop hit) → record in history, advance round
- If loss (SL hit) → record loss, set `cooldown_until` = now + 30 minutes, advance round

Update state and go to next round setup (see [Round Advancement](#round-advancement)).

**If position still open** → continue to Step B.

#### Step B — Check for reversal signals

```bash
okx market indicator rsi <inst_id> --bar 5m --params 14
okx market indicator macd <inst_id> --bar 5m
okx market indicator ema <inst_id> --bar 5m --params 9,21
okx market indicator supertrend <inst_id> --bar 5m
```

**Exit immediately if any of these fire:**

| Reversal Signal | Condition |
|-----------------|-----------|
| RSI exhaustion | Long and RSI > 80, OR short and RSI < 20 |
| EMA cross against | Long and EMA9 crosses below EMA21, OR short and EMA9 crosses above EMA21 |
| SuperTrend flip | SuperTrend direction flips against position |
| MACD zero cross | Long and MACD histogram turns negative, OR short and histogram turns positive |

**If 2 or more reversal signals fire simultaneously → close position immediately:**

First cancel outstanding algo orders:

```bash
okx --profile live --json swap algo orders --instId <inst_id>
# For each active algoId:
okx --profile live --json swap algo cancel --instId <inst_id> --algoId <algoId>
```

Then close:

```bash
okx --profile live --json swap close --instId <inst_id> --mgnMode cross --posSide net
```

Record result, advance round.

**If 0-1 reversal signals → hold.** Exchange-side TP/SL and trailing stop protect the position between cycles.

#### Step C — Time decay check

If position has been open for > 4 hours (compare `entry_time` from state with current time):

```bash
okx --profile live --json swap positions <inst_id>
```

If unrealized P&L (`upl`) is less than 5% of `target_profit` → close the position (setup stalled).

---

### Round Advancement

When a position closes (by any method):

1. Record the trade in `history[]` array in state:
   ```json
   {
     "round": 1,
     "inst_id": "BTC-USDT-SWAP",
     "side": "long",
     "entry_price": 84250,
     "exit_reason": "TP_HIT",
     "pnl": 10.5,
     "timestamp": "2026-04-09T12:30:00Z"
   }
   ```

2. Update round:
   | Current Round | Next Round | New Margin | New Cumulative | New Target |
   |---------------|------------|------------|----------------|------------|
   | 1 | 2 | $100 | $150 | $30 + prior losses |
   | 2 | 3 | $200 | $350 | $70 + prior losses |
   | 3 | 4 | $400 | $750 | $150 + prior losses |
   | 4 | DONE | — | — | — |

3. If the exit was a loss → set `cooldown_until` = current time + 30 minutes, set `status` = `COOLDOWN`
4. If the exit was a win → set `status` = `HUNTING` (immediately hunt next setup)
5. Write state file.

---

## Contract Size Reference

**Always verify with `okx market instruments` before trading.** Common values:

| Instrument | ctVal | Example: $100 margin × 50x at price |
|------------|-------|--------------------------------------|
| BTC-USDT-SWAP | 0.01 BTC | @ $84,000 → sz = floor(5000 / (0.01 × 84000)) = **5** |
| ETH-USDT-SWAP | 0.10 ETH | @ $1,800 → sz = floor(5000 / (0.10 × 1800)) = **27** |
| SOL-USDT-SWAP | 1.00 SOL | @ $135 → sz = floor(5000 / (1.00 × 135)) = **37** |

---

## Risk Rules (Non-Negotiable)

| Rule | Implementation |
|------|----------------|
| **Hard stop: -40% of margin** | Exchange-side SL algo, attached at entry |
| **Trailing stop: 2% callback** | Exchange-side trailing algo, activates at 50% of target |
| **Single position only** | Never enter if `swap positions` shows an existing position |
| **Macro pause** | Skip entries when BTC BB width > 8% AND both BTC+ETH \|funding\| > 0.05% |
| **Post-loss cooldown** | 30-minute wait after any stop-loss hit |
| **Max capital: 750 USDT** | 4 rounds total ($50 + $100 + $200 + $400), then DONE |
| **Exclude illiquid** | Skip instruments with < $3M 24h volume |
| **Exclude non-crypto** | Never trade equity perps (TSLA, MSTR, etc.), stablecoins, index tokens |
| **Verify before entry** | Always `swap positions` before placing — never stack positions |

---

## 5-Minute Cycle Summary

```
1. Read yolo_state.json

2. If DONE → stop
   If COOLDOWN → check if cooldown expired, if not → stop
   If IN_POSITION → go to Position Management
   If HUNTING → continue

3. HUNTING:
   a. okx market tickers SWAP → filter & rank top 10 by 24h move
   b. okx market indicator bb BTC-USDT-SWAP --bar 1H → macro regime check
   c. For each candidate:
      - okx market indicator ema <id> --bar 5m --params 9,21
      - okx market indicator supertrend <id> --bar 5m
      - okx market indicator rsi <id> --bar 5m --params 14
      - okx market indicator macd <id> --bar 5m
      - okx market indicator bb <id> --bar 5m
      - okx market funding-rate <id>
      - (15m and 1H confirmation for top candidates)
   d. Score each → pick highest ≥ 50
   e. Set leverage → place entry with TP/SL → place trailing stop
   f. Verify → update state to IN_POSITION

4. POSITION MANAGEMENT:
   a. okx swap positions → still open?
   b. If closed → determine reason from fills → advance round
   c. If open → check reversal signals (RSI, EMA, SuperTrend, MACD)
   d. If ≥2 reversal signals → cancel algos → close → advance round
   e. If open > 4h with < 5% of target → close → advance round
   f. Otherwise → hold, exchange TP/SL/trail protects until next cycle

5. Write yolo_state.json
```

---

## Key Design Decisions

1. **Exchange-side TP/SL + trailing stop**: The agent runs every 5 minutes, but exits can happen any time via exchange algo orders — no need for a persistent background process
2. **Built-in indicators only**: EMA, RSI, MACD, SuperTrend, BB all via `okx market indicator` — no external libraries or computation needed
3. **Single position at a time**: Simplifies risk on a net-mode account
4. **Martingale with hard cap**: 4 rounds limits total exposure to 750 USDT while enabling loss recovery
5. **All orders via `okx swap place`**: Ensures `agentTradeKit` tag for competition scoring
6. **State file persistence**: Agent can be restarted or interrupted — reads state and resumes
7. **Macro circuit breaker**: BTC Bollinger + funding rate extremes prevent entries during black swan events
