# 05 - Strategy: Aggressive Band Reaction (ABR)

## Overview

Aggressive Band Reaction is a **trend-following strategy** for aggressive days. The price follows the ±1σ band like a channel, repeatedly bouncing off it in the trend direction. It pairs with VWAP Bounce — ABR trades the band, VWAP Bounce trades the fortress wall.

---

## Core Concept

```mermaid
flowchart TD
    subgraph bear["Aggressive Bearish ABR"]
        direction LR
        A1["Price falls in bear trend"] --> A2["Reaches -1σ band"]
        A2 --> A3["Bounces up briefly<br/>(toward VWAP or ±2σ)"]
        A3 --> A4["Falls back to -1σ"]
        A4 --> A5["Continue SHORT entries<br/>at each -1σ touch"]
    end

    subgraph bull["Aggressive Bullish ABR"]
        direction LR
        B1["Price rises in bull trend"] --> B2["Reaches +1σ band"]
        B2 --> B3["Dips down briefly<br/>(toward VWAP or ±2σ)"]
        B3 --> B4["Rises back to +1σ"]
        B4 --> B5["Continue LONG entries<br/>at each +1σ touch"]
    end
```

---

## How ABR Differs from Other Strategies

```mermaid
graph TB
    subgraph comparison["Strategy Level Map on Aggressive Days"]
        direction TB
        L2["+2σ — Price chases this<br/>(or reacts from this)"]
        L1["+1σ — ABR ENTRY ZONE<br/>Trend-following bounces"]
        LV["VWAP — VWAP BOUNCE ZONE<br/>Fortress wall entries"]
        L1N["-1σ — ABR ENTRY ZONE<br/>Trend-following bounces"]
        L2N["-2σ — Price chases this<br/>(or reacts from this)"]
    end

    L2 --> L1
    L1 --> LV
    LV --> L1N
    L1N --> L2N

    style L1 fill:#f59e0b,color:#000
    style L1N fill:#f59e0b,color:#000
    style LV fill:#3b82f6,color:#fff
```

| Strategy | Entry Level | When Used |
|----------|------------|-----------|
| **ABR** | ±1σ band (first deviation) | Each touch during trend |
| **VWAP Bounce** | VWAP level | When price breaks through ±1σ to VWAP |
| **Yo-Yo** | ±1σ band (opposite to initial move) | First setup after open |

---

## Entry Rules

### The "Two-Touch" Principle

The trader wants to see **at least one prior reaction** at the ±1σ level before entering on the second touch.

```mermaid
sequenceDiagram
    participant P as Price
    participant B as ±1σ Band

    Note over P,B: Aggressive Day Confirmed
    P->>B: 1st Touch: Price reaches ±1σ
    B->>P: Reaction observed (price bounces)
    Note right of B: First reaction = EVIDENCE<br/>Level is alive
    P->>B: 2nd Touch: Price returns to ±1σ
    Note right of B: ENTRY POINT<br/>Confirmed level reacting
    B->>P: Trade in trend direction
```

### Entry Checklist
```
✅ Day is AGGRESSIVE (confirmed by regime classifier)
✅ Price is trending along the ±1σ band
✅ At least ONE prior reaction at the ±1σ level observed
✅ Current candle shows rejection at ±1σ (wick/pin bar pattern)
✅ (Optional) Failed attempt to reach VWAP adds confidence

ENTRY: At ±1σ level on second (or subsequent) touch
DIRECTION: With the trend
```

---

## Candle Patterns at Entry

```mermaid
graph LR
    subgraph patterns["Preferred Entry Candles at ±1σ"]
        direction TB
        P1["Pin Bar / Rejection Candle<br/>Long wick touching ±1σ<br/>Body closing in trend direction<br/>→ 'Like a finger pointing<br/>at the level'"]
        P2["Failed Breakout Candle<br/>Candle briefly passes ±1σ<br/>but closes back inside<br/>→ Shows level held"]
        P3["Absorption Candle<br/>Counter-trend buyers/sellers<br/>get absorbed at level<br/>→ Advanced: order flow"]
    end
```

---

## ABR as a Channel Strategy

```mermaid
graph TB
    subgraph channel["ABR Channel (Bearish Example)"]
        direction TB
        UP["-1σ Band — UPPER boundary<br/>ABR SHORT entries here"]
        MID["Price oscillates in channel<br/>between -1σ and -2σ"]
        DOWN["-2σ Band — LOWER boundary<br/>Take profit zone"]
    end

    UP -->|"SHORT entry"| MID
    MID -->|"Reaches -2σ"| DOWN
    DOWN -->|"Bounces back"| MID
    MID -->|"Returns to -1σ"| UP

    style UP fill:#ef4444,color:#fff
    style DOWN fill:#22c55e,color:#000
```

### Key Channel Behavior
- On aggressive days, price oscillates **between ±1σ and ±2σ**
- Each touch of ±1σ (toward VWAP side) = potential ABR entry
- Each touch of ±2σ (extreme side) = potential take profit
- If price breaks ±1σ and reaches VWAP → switch to VWAP Bounce strategy

---

## Risk Management

```
STOP LOSS:
  - Above the ±1σ level (for shorts) or below it (for longs)
  - Conservative: Above VWAP
  - Can use VWAP as ultimate stop with larger position risk

TAKE PROFIT:
  - TP1: ±2σ band (opposite side of channel)
  - TP2: If price momentum continues, trail with -2σ
  - Break-even: Move SL to entry when TP1 distance is covered

POSITION SIZING:
  - Standard position for confirmed ABR
  - Can ADD to position on subsequent ±1σ touches
    (pyramid within the channel)
```

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> REGIME_CHECK

    REGIME_CHECK --> WATCHING: Day is AGGRESSIVE
    REGIME_CHECK --> INACTIVE: Day is BALANCED

    WATCHING --> FIRST_TOUCH: Price touches ±1σ band
    FIRST_TOUCH --> EVIDENCE: Reaction observed at ±1σ
    EVIDENCE --> READY: Level confirmed alive

    READY --> ENTRY: Price returns to ±1σ<br/>with rejection candle
    ENTRY --> IN_TRADE: Position opened

    IN_TRADE --> TP_HIT: Price reaches ±2σ
    IN_TRADE --> STOPPED: Price breaks through ±1σ
    IN_TRADE --> BREAK_EVEN: Move SL after partial profit

    STOPPED --> VWAP_BOUNCE: If price reaches VWAP<br/>switch strategy

    TP_HIT --> READY: Look for next touch
    BREAK_EVEN --> TP_HIT
    BREAK_EVEN --> STOPPED

    TP_HIT --> [*]
    STOPPED --> [*]
    INACTIVE --> [*]
```

---

## Advanced: Impatient Sellers/Buyers Signal

From the transcripts, a powerful ABR signal:

> "When we see that sellers are so impatient that they don't even wait for the ±1σ level to react — they start selling BEFORE price reaches ±1σ — this shows extreme aggression."

```
If price consistently fails to reach ±1σ on bounces:
  → Sellers/buyers are EXTREMELY aggressive
  → The ±1σ will react even MORE strongly when finally touched
  → Entry can be taken slightly before ±1σ
  → Higher confidence trade
```

---

## Implementation Notes

1. **Track ±1σ touches** — count how many times the band has been touched today
2. **First touch = evidence only** — do not enter on first touch
3. **Second+ touch = entry zone** — enter with confirmation candle
4. **Monitor channel behavior** — price should oscillate between ±1σ and ±2σ
5. **Escalation to VWAP Bounce** — if ±1σ breaks, prepare VWAP Bounce entry
6. **Multiple entries allowed** — each new ±1σ touch after a ±2σ bounce is a new setup
