# 04 - Strategy: VWAP Bounce

## Overview

The VWAP Bounce is a strategy for **aggressive days** where one side (bulls or bears) dominates. VWAP acts as a **fortress wall** — the last line of defense that the dominant side will aggressively defend. When price reaches VWAP from the dominant side, it bounces back in the trend direction. Win rate: **~80%** when VWAP is touched on aggressive days.

---

## Core Concept

```mermaid
flowchart LR
    subgraph "Aggressive Bearish Day"
        direction TB
        A1["Bears dominate"] --> A2["Price trapped in<br/>RED zone (-1σ to -2σ)"]
        A2 --> A3["Price occasionally<br/>reaches VWAP"]
        A3 --> A4["VWAP = Fortress Wall<br/>Buyers cannot push through"]
        A4 --> A5["SHORT at VWAP<br/>Target: -1σ band"]
    end

    subgraph "Aggressive Bullish Day"
        direction TB
        B1["Bulls dominate"] --> B2["Price trapped in<br/>GREEN zone (+1σ to +2σ)"]
        B2 --> B3["Price occasionally<br/>drops to VWAP"]
        B3 --> B4["VWAP = Fortress Wall<br/>Sellers cannot push through"]
        B4 --> B5["LONG at VWAP<br/>Target: +1σ band"]
    end
```

---

## Entry Logic

```mermaid
flowchart TD
    A["Confirm AGGRESSIVE regime"] --> B{Price reaches VWAP}

    B -->|"On aggressive BEARISH day<br/>price rises to VWAP"| C["Prepare SHORT"]
    B -->|"On aggressive BULLISH day<br/>price drops to VWAP"| D["Prepare LONG"]

    C --> E{Entry style?}
    D --> E

    E -->|"Aggressive entry"| F["Enter immediately at VWAP touch<br/>(limit order on VWAP level)"]
    E -->|"Conservative entry"| G["Wait for price to touch VWAP,<br/>FAIL to break through,<br/>and start reversing back"]

    F --> H["Set SL and TP"]
    G --> H

    H --> I["TP1: First deviation band<br/>in trend direction"]
    H --> J["TP2: Second deviation band<br/>in trend direction"]
    H --> K["SL: Above/below VWAP<br/>(opposite band or fixed)"]
```

---

## Entry Conditions Checklist

### For SHORT VWAP Bounce (Aggressive Bearish)
```
✅ Day classified as AGGRESSIVE BEARISH
✅ Price has been predominantly in RED zone
✅ Price cannot stay in GREEN zone
✅ VWAP is sloping downward
✅ Price rises to touch/approach VWAP level
✅ (Optional) Price fails to break above VWAP and reverses

ENTRY: SHORT at or near VWAP
SL: Above VWAP (typically above +1σ or fixed)
TP1: -1σ (first lower deviation)
TP2: -2σ (second lower deviation)
```

### For LONG VWAP Bounce (Aggressive Bullish)
```
✅ Day classified as AGGRESSIVE BULLISH
✅ Price has been predominantly in GREEN zone
✅ Price cannot stay in RED zone
✅ VWAP is sloping upward
✅ Price drops to touch/approach VWAP level
✅ (Optional) Price fails to break below VWAP and reverses

ENTRY: LONG at or near VWAP
SL: Below VWAP (typically below -1σ or fixed)
TP1: +1σ (first upper deviation)
TP2: +2σ (second upper deviation)
```

---

## Why VWAP is a "Fortress Wall"

```mermaid
graph TB
    subgraph fortress["VWAP as Fortress"]
        direction TB
        F1["Institutional algorithms<br/>use VWAP as benchmark"]
        F2["Large orders execute<br/>at/near VWAP"]
        F3["Creates massive liquidity<br/>at VWAP level"]
        F4["On aggressive days,<br/>dominant side defends VWAP"]
        F5["Price bounces off VWAP<br/>back into trend direction"]
    end

    F1 --> F2 --> F3 --> F4 --> F5
```

### Statistical Evidence
- On aggressive days, when price touches VWAP, ~80% of the time it reacts in the trend direction
- The **opposite band** (±1σ on the other side) is effectively the stop loss boundary
- If VWAP breaks convincingly, the day's regime may be changing (rare, requires fundamental catalyst)

---

## VWAP Bounce vs Other Strategies Interaction

```mermaid
flowchart TD
    A["Aggressive day confirmed"] --> B["Price in trend channel<br/>(between ±1σ and ±2σ)"]

    B --> C["Price touches ±1σ band<br/>in trend direction"]
    C --> D["Trade: Aggressive Band Reaction<br/>(bounces off ±1σ toward ±2σ)"]

    B --> E["Price breaks through ±1σ<br/>reaches VWAP"]
    E --> F["Trade: VWAP Bounce<br/>(bounces off VWAP toward ±1σ)"]

    D -->|"If ABR fails<br/>price continues to VWAP"| F

    F -->|"If VWAP Bounce fails<br/>day may be changing"| G["Reassess regime<br/>Possible shift to balanced"]
```

---

## Key Observations

1. **VWAP Bounce is more patient** than Aggressive Band Reaction — you wait for VWAP to be reached
2. **Entry with a single clean candle** (pin bar / rejection candle) at VWAP is the ideal pattern
3. **If no balance at the beginning and directly aggressive**, the VWAP bounce is even stronger (no buyers were active at all)
4. **The first VWAP touch of the day** on an aggressive day is the highest probability bounce
5. **Never trade VWAP Bounce on balanced days** — VWAP is not a fortress when both sides are equal

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> REGIME_CHECK: Market opens

    REGIME_CHECK --> WATCHING: Day is AGGRESSIVE
    REGIME_CHECK --> INACTIVE: Day is BALANCED

    WATCHING --> APPROACH: Price moving toward VWAP<br/>from trend side
    APPROACH --> TOUCH: Price touches VWAP

    TOUCH --> ENTRY_AGGRESSIVE: Enter immediately at VWAP
    TOUCH --> WAIT_FAIL: Wait for failed breakout

    WAIT_FAIL --> ENTRY_CONSERVATIVE: Price fails to break VWAP<br/>and reverses
    WAIT_FAIL --> REGIME_CHANGE: Price breaks through VWAP<br/>convincingly

    ENTRY_AGGRESSIVE --> IN_TRADE
    ENTRY_CONSERVATIVE --> IN_TRADE

    IN_TRADE --> TP1_HIT: Reaches ±1σ band
    IN_TRADE --> TP2_HIT: Reaches ±2σ band
    IN_TRADE --> STOPPED: Hits stop loss

    TP1_HIT --> [*]
    TP2_HIT --> [*]
    STOPPED --> [*]
    REGIME_CHANGE --> [*]
    INACTIVE --> [*]
```
