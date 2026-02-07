# 06 - Strategy: Band Fade (Return to Value)

## Overview

Band Fade is the **primary strategy for balanced days** (63% of all trading days). The logic: on balanced days, price oscillates between extremes and returns to fair value (VWAP). We trade **from the extremes toward the center**, fading the move away from VWAP.

---

## Core Concept

```mermaid
flowchart TD
    subgraph concept["Band Fade Logic"]
        direction TB
        A["Balanced day: Neither side<br/>strong enough to trend"]
        A --> B["Price moves to extreme<br/>(±1σ or ±2σ)"]
        B --> C["Extreme = Unsustainable<br/>in balanced market"]
        C --> D["Price returns to fair value<br/>(VWAP = magnet)"]
        D --> E["TRADE: From extreme<br/>toward VWAP center"]
    end
```

### The Real Estate Analogy (from transcripts)
> Properties have a fair price (~$150K). Some sell at $250K (expensive), some at $100K (cheap). Most transactions happen at fair value. In a stable market, extreme prices revert to the mean. Only a fundamental shock (war, crisis) changes the range.

---

## Two Entry Zones

```mermaid
graph TB
    subgraph zones["Band Fade Entry Zones"]
        Z1["+2σ — BEST short entry<br/>Extreme overbought"]
        Z2["+1σ — Good short entry<br/>Upper band"]
        ZV["VWAP — TARGET<br/>Fair value (magnet)"]
        Z3["-1σ — Good long entry<br/>Lower band"]
        Z4["-2σ — BEST long entry<br/>Extreme oversold"]
    end

    Z1 -->|"SHORT to VWAP"| ZV
    Z2 -->|"SHORT to VWAP"| ZV
    ZV -->|"LONG to VWAP"| Z3
    ZV -->|"LONG to VWAP"| Z4

    Z4 -->|"LONG"| ZV
    Z3 -->|"LONG"| ZV

    style Z1 fill:#166534,color:#fff
    style Z2 fill:#22c55e,color:#000
    style ZV fill:#eab308,color:#000
    style Z3 fill:#ef4444,color:#fff
    style Z4 fill:#991b1b,color:#fff
```

---

## Strategy Variants

### Band Fade from First Deviation (±1σ)

```
ENTRY: When price reaches ±1σ and shows rejection
DIRECTION: Toward VWAP
TP: VWAP level
SL: Beyond ±1σ (above +1σ for shorts, below -1σ for longs)

Notes:
  - Standard band fade entry
  - Works well when regime is clearly balanced
  - First deviation is the minimum entry zone
```

### Band Fade from Second Deviation (±2σ) — PREFERRED

```
ENTRY: When price reaches ±2σ and shows failure to continue
DIRECTION: Toward VWAP (through ±1σ)
TP1: ±1σ band (first target)
TP2: VWAP level (full target)
SL: Beyond ±2σ

Notes:
  - BETTER risk/reward than ±1σ entry
  - ±2σ on balanced days is EXTREME — very likely to reject
  - "Even better to trade from 2σ to center" (from transcripts)
  - More room for profit, tighter relative stop
```

---

## Entry Logic Flow

```mermaid
flowchart TD
    A["Day confirmed as BALANCED"] --> B["Monitor price position"]

    B --> C{Price reaches<br/>which level?}

    C -->|"+2σ zone"| D["HIGH PRIORITY SHORT<br/>Best R:R setup"]
    C -->|"+1σ zone"| E["Standard SHORT<br/>Good setup"]
    C -->|"-1σ zone"| F["Standard LONG<br/>Good setup"]
    C -->|"-2σ zone"| G["HIGH PRIORITY LONG<br/>Best R:R setup"]

    D --> H{Confirmation?}
    E --> H
    F --> H
    G --> H

    H -->|"Price fails to continue<br/>and starts reversing"| I["ENTER TRADE<br/>toward VWAP"]
    H -->|"Price breaks through<br/>convincingly"| J["DO NOT ENTER<br/>Possible regime change"]

    I --> K["TP1: Next band toward center<br/>TP2: VWAP"]
```

---

## The "Failed Auction" Pattern

A particularly strong Band Fade signal:

```mermaid
sequenceDiagram
    participant P as Price
    participant B2 as ±2σ Band
    participant B1 as ±1σ Band
    participant V as VWAP

    Note over P,V: Balanced Day
    P->>B2: Price pushes to ±2σ<br/>(ambitious move)
    B2->>P: Rejection! Price bounces back
    P->>B2: Price tries AGAIN to break ±2σ
    B2->>P: SECOND rejection!
    Note right of B2: Failed Auction confirmed<br/>Side exhausted, cannot continue
    P->>B1: Price falls back through ±1σ
    Note right of B1: ENTRY: SHORT (or LONG on other side)
    P->>V: Price returns to VWAP = TARGET
```

### From the transcripts:
> "The option failed, we tried, we'll go up. Why did it fail? Because we went back to the green level. Not only that, but we retested it and couldn't get out again. So VWAP is the next target."

---

## Bias-Adjusted Band Fade

When the balanced day has a slight directional bias:

```mermaid
graph TB
    subgraph bias["Trading with Balanced Bias"]
        direction TB

        subgraph red_bias["Red-Biased Balance (Bears slightly stronger)"]
            RB1["Prefer SHORT entries from green zone"]
            RB2["LONG entries from red zone<br/>have lower probability"]
            RB3["More likely: price spends<br/>time below VWAP"]
        end

        subgraph green_bias["Green-Biased Balance (Bulls slightly stronger)"]
            GB1["Prefer LONG entries from red zone"]
            GB2["SHORT entries from green zone<br/>have lower probability"]
            GB3["More likely: price spends<br/>time above VWAP"]
        end
    end
```

### Decision Rules with Bias
```
If balanced + red-biased (red% > green%):
  - SHORT from green zone: HIGH probability
  - LONG from red zone: LOWER probability (still tradeable)
  - Reason: Bears are slightly stronger, shorts are "with the flow"

If balanced + green-biased (green% > red%):
  - LONG from red zone: HIGH probability
  - SHORT from green zone: LOWER probability (still tradeable)
  - Reason: Bulls are slightly stronger, longs are "with the flow"
```

---

## Key Rules

1. **Never trade Band Fade on aggressive days** — the extreme will NOT hold, price will trend through it
2. **Second deviation is preferable** — better R:R and higher probability of rejection
3. **Wait for failure confirmation** — don't just blindly enter at the band, watch for reversal
4. **VWAP is the primary target** — it's the magnet, the fair value, the point of most transactions
5. **Don't chase the break** — if ±2σ breaks convincingly on a balanced day, the regime may be changing
6. **Late-day regime changes are rare** — if balanced for 4+ hours, it's very likely to stay balanced
7. **Multiple trades per day** — balanced days offer 3-4+ band fade opportunities

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> REGIME_CHECK

    REGIME_CHECK --> MONITORING: Day is BALANCED
    REGIME_CHECK --> INACTIVE: Day is AGGRESSIVE

    MONITORING --> EXTREME_REACHED: Price at ±1σ or ±2σ

    EXTREME_REACHED --> CONFIRMING: Watch for rejection
    CONFIRMING --> ENTRY: Price fails and reverses
    CONFIRMING --> SKIP: Price breaks through<br/>(possible regime change)

    ENTRY --> IN_TRADE: Position opened toward VWAP

    IN_TRADE --> TP1_HIT: Reaches intermediate band
    IN_TRADE --> TP2_HIT: Reaches VWAP
    IN_TRADE --> BREAK_EVEN: Move SL after crossing key level
    IN_TRADE --> STOPPED: Price reverses against trade

    TP1_HIT --> MONITORING: Look for next setup
    TP2_HIT --> MONITORING: Look for opposite side
    BREAK_EVEN --> TP2_HIT
    BREAK_EVEN --> STOPPED
    STOPPED --> MONITORING: Re-evaluate

    MONITORING --> [*]
    INACTIVE --> [*]
```

---

## Implementation Notes

1. **Primary condition**: Day must be classified as BALANCED
2. **Entry zones**: ±1σ and ±2σ (prefer ±2σ for better R:R)
3. **Confirmation**: Look for reversal candle/failed auction at the band
4. **Target**: Always toward VWAP (fair value)
5. **Bias adjustment**: Consider which side is slightly stronger for trade direction preference
6. **Break-even management**: Move SL to entry once price crosses the intermediate band
7. **Time filter**: Avoid new entries in last 30 minutes of session (regime change risk)
