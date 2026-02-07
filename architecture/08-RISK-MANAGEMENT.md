# 08 - Risk Management

## Overview

Risk management rules are strategy-specific but follow common principles: **dynamic stop losses** based on VWAP-band distance, **VWAP as the primary target**, and **break-even management** at key levels.

---

## Stop Loss Rules by Strategy

```mermaid
graph TB
    subgraph sl_rules["Stop Loss Rules"]
        direction TB

        subgraph yoyo["Yo-Yo Strategy"]
            Y1["If VWAP-to-Band ≥ 20 ticks:<br/>SL = 40 ticks"]
            Y2["If VWAP-to-Band < 20 ticks:<br/>SL = 20 ticks"]
        end

        subgraph vwap_bounce["VWAP Bounce"]
            V1["SL: Beyond VWAP<br/>(opposite side)"]
            V2["Conservative: Above/below<br/>±1σ on wrong side"]
        end

        subgraph abr["Aggressive Band Reaction"]
            A1["SL: Beyond ±1σ band"]
            A2["Conservative: Above VWAP"]
            A3["Option: Wider SL covering<br/>both ±1σ and VWAP"]
        end

        subgraph band_fade["Band Fade"]
            B1["SL: Beyond the band<br/>where entry was taken"]
            B2["From ±2σ: SL just<br/>beyond ±2σ"]
            B3["From ±1σ: SL just<br/>beyond ±1σ"]
        end
    end
```

---

## Take Profit Rules by Strategy

| Strategy | TP1 (Conservative) | TP2 (Full Target) | Notes |
|----------|-------------------|-------------------|-------|
| **Yo-Yo** | 20 ticks (fixed) | VWAP level | Dynamic TP2 moves with VWAP |
| **VWAP Bounce** | ±1σ band (trend dir) | ±2σ band (trend dir) | With the aggressive trend |
| **ABR** | ±2σ band | Trail with trend | Can pyramid on new touches |
| **Band Fade** | ±1σ (intermediate) | VWAP | From ±2σ → ±1σ → VWAP |

---

## Dynamic Stop Loss Calculation

```mermaid
flowchart TD
    A["At Entry Time"] --> B["Measure: Distance from<br/>VWAP to ±1σ band<br/>(in ticks)"]

    B --> C{Distance ≥ 20 ticks?}

    C -->|"Yes (wide bands,<br/>volatile day)"| D["SL = 2x Distance<br/>(e.g., 40 ticks for 20)"]

    C -->|"No (narrow bands,<br/>calm day)"| E["SL = 20 ticks<br/>(minimum floor)"]

    D --> F["Rationale: Wide bands =<br/>more room for price oscillation<br/>Need larger SL to avoid<br/>premature stops"]

    E --> G["Rationale: Narrow bands =<br/>price should react quickly<br/>20 ticks is sufficient buffer"]
```

---

## Break-Even Management

```mermaid
sequenceDiagram
    participant E as Entry
    participant K as Key Level
    participant T as Target

    E->>K: Price moves toward target
    Note over K: Price crosses key level<br/>(e.g., crosses ±1σ heading to VWAP)
    K->>K: MOVE STOP LOSS TO ENTRY<br/>(Break-even)
    K->>T: Price continues to target
    Note over T: Take full profit at VWAP

    alt Price reverses after break-even
        K-->>E: Hits break-even<br/>Exit at 0 profit/loss
        Note over E: Protected from loss<br/>after crossing key level
    end
```

### When to Apply Break-Even
```
1. After reaching ~50% of target distance
2. After crossing an intermediate VWAP level
3. After the other instrument (sync) shows reversal
4. When holding a winning position near end of day
```

---

## Position Sizing

```mermaid
flowchart TD
    A["Base Position Size<br/>(your standard size)"] --> B{Synchronization Score}

    B -->|"4+ syncs aligned"| C["Full Size (100%)"]
    B -->|"2-3 syncs aligned"| D["Standard Size (100%)"]
    B -->|"1 sync or none<br/>but primary setup valid"| E["Reduced Size (50-75%)"]
    B -->|"Counter-signals from<br/>other instrument"| F["Minimum Size (25-50%)<br/>or Skip"]
```

---

## The 80% Rule (Previous Day Range)

A supplementary directional filter that increases confidence in entries.

```mermaid
flowchart TD
    A["Price breaks OUT of<br/>previous day's range"] --> B["Price re-enters<br/>previous day's range"]
    B --> C["80% RULE ACTIVATED"]
    C --> D["Expect price to travel to<br/>the OPPOSITE side of<br/>previous day's range"]

    E["Example: Price breaks<br/>below prev day low"] --> F["Price recovers back<br/>ABOVE prev day low"]
    F --> G["80% chance price<br/>reaches prev day HIGH"]

    style C fill:#3b82f6,color:#fff
```

### How to Use
```
If price breaks below previous day's low, then re-enters the range:
  → LONG bias — expect move toward previous day's high
  → Adds confidence to any LONG strategy signals

If price breaks above previous day's high, then re-enters the range:
  → SHORT bias — expect move toward previous day's low
  → Adds confidence to any SHORT strategy signals

Implementation:
  - Track prev_day_high and prev_day_low (already in VWAP Engine)
  - Detect breakout: close < prev_day_low OR close > prev_day_high
  - Detect re-entry: close returns inside [prev_day_low, prev_day_high]
  - Set directional bias flag for the remainder of the session
```

### Integration with Strategies
- Acts as a **confirmation layer**, not a standalone entry
- When 80% Rule aligns with a strategy signal → higher confidence
- When 80% Rule opposes a strategy signal → exercise caution / reduce size

---

## Trading Session Rules

```
Session: New York (9:30 AM - 4:00 PM ET)
Timeframe: 1-minute candles

Avoid:
  - New entries in last 30 minutes (regime change risk near close)
  - Aggressive strategies after 2/3 of the day if not confirmed
  - Trading during major news events (uncharacterized volatility)

Maximum trades:
  - Preferred: Up to 3 trades per day
  - Possible: 4+ on very clear balanced days
  - Risk limit: Follow prop firm rules if applicable
```

---

## Risk Parameters Summary Table

| Parameter | Yo-Yo | VWAP Bounce | ABR | Band Fade |
|-----------|-------|-------------|-----|-----------|
| **SL Type** | Dynamic | Level-based | Level-based | Level-based |
| **SL Size** | 20-40 ticks | Beyond VWAP | Beyond ±1σ | Beyond entry band |
| **TP1** | 20 ticks | ±1σ | ±2σ | ±1σ (intermediate) |
| **TP2** | VWAP | ±2σ | Trail | VWAP |
| **Break-even** | At TP1 | At ±1σ | At partial profit | At intermediate band |
| **Max daily** | 1 | 1-2 | 2-3 | 3-4 |

---

## Risk Flow

```mermaid
flowchart TD
    A["Entry Signal"] --> B["Calculate Dynamic SL<br/>based on VWAP-band distance"]
    B --> C["Set TP1 and TP2"]
    C --> D["Enter Trade"]

    D --> E{Price Movement}

    E -->|"Moves toward TP1"| F["Hit TP1?"]
    F -->|"Yes"| G["Take partial profit<br/>Move SL to break-even"]
    F -->|"No, reverses"| H["Hit SL?"]

    G --> I{Continue to TP2?}
    I -->|"Yes, hits TP2"| J["Full profit taken"]
    I -->|"Reverses"| K["Exit at break-even<br/>(zero loss)"]

    H -->|"Yes"| L["Accept loss<br/>Move to next setup"]
    H -->|"No, resumes"| F

    E -->|"Moves against entry"| H

    style L fill:#ef4444,color:#fff
    style J fill:#22c55e,color:#000
    style K fill:#eab308,color:#000
```
