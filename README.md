# Market Parity Scanner

An automated system for detecting and capitalizing on pricing inefficiencies in prediction markets. The software implements five distinct arbitrage approaches that run across 5-minute, 15-minute, and hourly intervals.

## Summary

Market Parity Scanner monitors prediction market order books and executes trades when mispricings appear. The system evaluates multiple market structures and time horizons to identify executable opportunities before they disappear.

<img width="1905" height="1036" alt="wmremove-transformed (1)" src="https://github.com/user-attachments/assets/e8b89950-a672-47ca-8f6b-62a5d458e484" />

---

## Approach A: Binary Spread Capture

Binary markets price YES and NO contracts that together should total one dollar. Profitable execution occurs when the combined cost of both contracts falls below one dollar after accounting for fees.

### Procedure

1. Execute orders for both YES and NO contracts
2. Consolidate positions into full sets
3. Redeem sets at the guaranteed payout
4. Realize profit upon redemption

### Parameters

| Parameter        | Default | Description                  |
|------------------|---------|------------------------------|
| min_spread_pct   | 1.5     | Minimum profit margin        |
| max_position_usd | 500     | Position limit per trade     |
| fee_pct          | 2.0     | Platform fee assumption      |

---

## Approach B: Multi-Outcome Set Construction

Markets with three or more outcomes require the sum of all outcome prices to equal one dollar. When the aggregate price is below par, buying every outcome locks in a positive return.

### Procedure

1. Acquire all outcome contracts
2. Merge into complete sets
3. Redeem at face value
4. Lock in profit

### Parameters

| Parameter         | Default | Description                  |
|-------------------|---------|------------------------------|
| min_deviation_pct | 2.0     | Required deviation from par  |
| max_position_usd  | 300     | Position limit               |
| min_outcomes      | 3       | Minimum outcome count        |

---

## Approach C: Spot-Market Convergence

This approach compares prediction market odds against reference prices from spot exchanges. When the divergence exceeds a threshold, the system assumes the prediction market will move toward the fair value implied by spot data.

### Fair Value Estimation

Probability estimates incorporate:
- Spot price distance from the relevant strike
- Recent price movement
- Time remaining until resolution

### Procedure

Take a position in the undervalued contract and hold until the market reprices.

### Parameters

| Parameter          | Default | Description            |
|--------------------|---------|------------------------|
| min_price_diff_pct | 3.0     | Minimum divergence     |
| max_position_usd   | 1000    | Position limit         |
| stale_threshold_sec| 30      | Price data freshness   |

---

## Approach D: Resolution-Near Capture

Markets approaching resolution with a heavily favored outcome can offer small but high-probability returns. The system targets situations where one outcome exceeds 93% implied probability.

### Procedure

Buy the dominant outcome and hold through resolution.

### Parameters

| Parameter                 | Default | Description             |
|---------------------------|---------|-------------------------|
| min_probability           | 0.93    | Minimum outcome prob    |
| max_time_to_resolution_hrs| 48      | Max hours to expiry     |
| min_annualized_return_pct | 100     | Minimum return hurdle   |
| max_position_usd          | 2000    | Position limit          |

---

## Approach E: Statistical Oscillation

This approach treats contract prices as time series and uses technical indicators to identify mean-reversion points:

- **Z-score**: Deviation from rolling mean
- **RSI**: Overbought and oversold levels
- **Rate of Change**: Short-term momentum
- **VWAP divergence**: Price versus volume-weighted average

### Entry Rules

**Long (oversold):**
- Z-score below negative threshold
- RSI below 35
- Rate of change above -0.5%
- Action: Buy YES

**Short (overbought):**
- Z-score above positive threshold
- RSI above 65
- Rate of change below 0.5%
- Action: Buy NO

### Timeframe Settings

| Timeframe | Lookback | Z-score Entry | Take Profit | Stop Loss |
|-----------|----------|---------------|-------------|-----------|
| 5m        | 12 bars  | 2.0           | 1.5%        | 1.0%      |
| 15m       | 16 bars  | 1.8           | 3.0%        | 2.0%      |
| 1h        | 24 bars  | 1.5           | 5.0%        | 3.0%      |

---

## Signal Prioritization

The `StrategyAggregator` computes a score from 0.0 to 1.0 for each candidate signal. Weights:

- Expected profit: 30%
- Confidence: 25%
- Strategy type: 20%
- Urgency: 15%
- Risk/reward: 10%

Strategy-type weights (higher = favored):

1. Binary spread capture: 1.0
2. Multi-outcome set construction: 0.95
3. Resolution-near capture: 0.90
4. Spot-market convergence: 0.80
5. Statistical oscillation: 0.70

---

## Risk Controls

- Per-trade position caps
- Portfolio-level exposure limits
- Daily loss limits
- Stop-loss and take-profit rules
- Consecutive-loss backoff

Configuration details: `risk_manager.py`.

---

## System Flow

1. **Discovery**: Scan markets for supported symbols (BTC, ETH, XRP, SOL).

2. **Scanning**: For each market, run all applicable approaches in parallel:
   - Binary spread (binary markets only)
   - Multi-outcome (markets with 3+ outcomes)
   - Spot convergence (when strike is available)
   - Resolution-near (all markets)
   - Statistical oscillation (binary markets, per timeframe)

3. **Filtering**: Drop signals below 0.35 confidence or 0.5% expected profit.

4. **Ranking**: Sort remaining signals by composite score.

5. **Execution**: Execute up to three top signals per scan cycle.

### Composite Score

```
score = (profit_score * 0.30) +
        (confidence_score * 0.25) +
        (strategy_priority * 0.20) +
        (urgency_score * 0.15) +
        (risk_reward_score * 0.10)
```

Components:
- profit_score: min(expected_profit_pct / 10, 1.0)
- confidence_score: raw confidence in [0, 1]
- strategy_priority: per-strategy weight
- urgency_score: HIGH=1.0, MEDIUM=0.67, LOW=0.33
- risk_reward_score: min(risk_reward * 5, 1.0)

### Multi-Signal Example

For a market such as "Will BTC be above $100k by Friday?" several signals may appear:

1. Binary spread: YES=0.45, NO=0.50, combined 0.95 (arbitrage) - score 0.85
2. Spot convergence: fair prob 70%, YES=0.45 (cheap) - score 0.72
3. Statistical oscillation (5m): oversold - score 0.58
4. Resolution-near: YES=0.96, resolves in 2h - score 0.91

Order of execution: 4, 1, 2, 3. The risk manager prevents duplicate exposure to the same market.

---

## Configuration

Parameters live in `config.py`. Per-approach classes:

- IntraMarketConfig
- CombinatorialConfig
- CrossPlatformConfig
- EndgameConfig
- MomentumConfig

Use the `enabled` flag in each config to turn approaches on or off.

### Strategy Priority

Edit `STRATEGY_PRIORITY` in `StrategyAggregator`:

```python
STRATEGY_PRIORITY = {
    "intra_market": 1.0,
    "combinatorial": 0.95,
    "endgame": 0.90,
    "cross_platform": 0.80,
    "momentum_mean_reversion": 0.70,
}
```

### Score Weights

Adjust `_composite_score()` in the aggregator:

```python
composite = (
    profit_score * 0.30 +
    confidence_score * 0.25 +
    strategy_score * 0.20 +
    urgency_score * 0.15 +
    rr_score * 0.10
)
```

---

## Disclaimer

Do not run this project. This software is provided for educational and informational purposes only. Use at your own risk.
