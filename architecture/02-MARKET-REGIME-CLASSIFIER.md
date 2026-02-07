# 02 - Market Regime Classifier

## Overview

The Market Regime Classifier determines whether the current day is **Aggressive** or **Balanced**. This is the **most critical decision** in the system — applying the wrong strategy set to the wrong regime will consistently produce losses.

---

## Classification Logic

```mermaid
flowchart TD
    A["Market Opens 9:30 AM ET"] --> B["Track every 1-min candle's position<br/>relative to VWAP bands"]

    B --> C{"Where does each<br/>candle close?"}

    C -->|"Close > +1σ"| D["Count as GREEN zone"]
    C -->|"-1σ ≤ Close ≤ +1σ"| E["Count as NEUTRAL zone"]
    C -->|"Close < -1σ"| F["Count as RED zone"]

    D --> G["Calculate zone percentages<br/>after Initial Balance<br/>(9:30 - 10:30 AM ET)"]
    E --> G
    F --> G

    G --> H{Evaluate percentages}

    H -->|"Green ≥ ~60% AND Red ≤ ~10%"| I["AGGRESSIVE BULLISH<br/>Trade: VWAP Bounce, ABR, Yo-Yo<br/>(all LONG direction)"]

    H -->|"Red ≥ ~60% AND Green ≤ ~10%"| J["AGGRESSIVE BEARISH<br/>Trade: VWAP Bounce, ABR, Yo-Yo<br/>(all SHORT direction)"]

    H -->|"Mixed percentages<br/>Neither side dominates"| K["BALANCED<br/>Trade: Band Fade<br/>(both directions to center)"]

    K --> L{Which side slightly stronger?}
    L -->|"Red > Green"| M["Balanced Bearish Bias<br/>Prefer SHORT from green zone"]
    L -->|"Green > Red"| N["Balanced Bullish Bias<br/>Prefer LONG from red zone"]
    L -->|"≈ Equal"| O["Pure Balance<br/>Trade both directions equally"]
```

---

## Zone Definitions

```mermaid
graph TB
    subgraph "Candle Zone Assignment"
        direction LR

        subgraph zone_above["EXTREME (above +2σ)"]
            EA["Counted as GREEN+"]
        end

        subgraph zone_green["GREEN ZONE (+1σ to +2σ)"]
            GA["Bull territory"]
        end

        subgraph zone_neutral["NEUTRAL ZONE (-1σ to +1σ)"]
            NA["Fair value around VWAP"]
        end

        subgraph zone_red["RED ZONE (-1σ to -2σ)"]
            RA["Bear territory"]
        end

        subgraph zone_below["EXTREME (below -2σ)"]
            EB["Counted as RED+"]
        end
    end

    style zone_green fill:#22c55e,color:#000
    style zone_neutral fill:#6b7280,color:#fff
    style zone_red fill:#ef4444,color:#fff
    style zone_above fill:#166534,color:#fff
    style zone_below fill:#991b1b,color:#fff
```

---

## Three Evaluation Timestamps

The High-Mid-Low indicator provides labels at three checkpoints:

| Checkpoint | Time Window | Purpose |
|-----------|------------|---------|
| **Label 1** | 9:30 AM - 10:30 AM ET (Initial Balance) | First assessment - early bias |
| **Label 2** | 10:30 AM - 1:00 PM ET | Mid-day confirmation |
| **Label 3** | 1:00 PM - Market Close | Full-day assessment |

---

## Classification Examples (from transcripts)

### Aggressive Bullish Example
```
Label output: Green 83% | Neutral 17% | Red 0%
→ Classification: AGGRESSIVE BULLISH
→ Strategies: VWAP Bounce LONG, ABR LONG, Yo-Yo LONG
→ Key behavior: Price cannot enter red zone, stays green/neutral
```

### Aggressive Bearish Example
```
Label output: Green 0% | Neutral 20% | Red 80%
→ Classification: AGGRESSIVE BEARISH
→ Strategies: VWAP Bounce SHORT, ABR SHORT, Yo-Yo SHORT
→ Key behavior: Price cannot reach VWAP, trapped in red channel
```

### Balanced Example
```
Label output: Green 5% | Neutral 37% | Red 58%
→ Classification: BALANCED (red-biased)
→ Strategies: Band Fade (prefer SHORT from green, LONG from red)
→ Key behavior: Price rotates between zones like a cardiogram
```

---

## Visual Patterns for Recognition

```mermaid
graph LR
    subgraph aggressive["Aggressive Day Pattern"]
        direction TB
        A1["Price moves directionally"] --> A2["VWAP slopes clearly<br/>up or down"]
        A2 --> A3["Price stays in one<br/>colored channel"]
        A3 --> A4["Cannot reach opposite<br/>side of VWAP"]
    end

    subgraph balanced["Balanced Day Pattern"]
        direction TB
        B1["Price rotates around VWAP"] --> B2["VWAP relatively flat"]
        B2 --> B3["Price visits both<br/>green and red zones"]
        B3 --> B4["Cardiogram pattern<br/>up-down-up-down"]
    end

    style aggressive fill:#f59e0b,color:#000
    style balanced fill:#3b82f6,color:#fff
```

---

## Additional Signals

### Strong Aggressive Indicators
- Price cannot touch VWAP at all in first 30 minutes
- Price chases the ±2σ band continuously
- Reactions at ±1σ are very brief (sellers/buyers too impatient to wait)
- VWAP is sloping sharply in one direction

### Strong Balance Indicators
- Price opens at/near VWAP (not above/below bands)
- Price enters green zone, immediately returns to red, repeats
- Second deviation on both sides acts as firm boundary
- VWAP is relatively flat

---

## Implementation Pseudocode

```
// On each candle close during NY session:
candle_zone =
    close > upper_band_1 ? "green" :
    close < lower_band_1 ? "red" :
    "neutral"

// Track counts
green_count += (candle_zone == "green" ? 1 : 0)
neutral_count += (candle_zone == "neutral" ? 1 : 0)
red_count += (candle_zone == "red" ? 1 : 0)
total_candles = green_count + neutral_count + red_count

// Calculate percentages
green_pct = green_count / total_candles * 100
neutral_pct = neutral_count / total_candles * 100
red_pct = red_count / total_candles * 100

// Classification after Initial Balance (60 candles on 1-min)
if (green_pct >= 60 and red_pct <= 15):
    regime = "AGGRESSIVE_BULLISH"
elif (red_pct >= 60 and green_pct <= 15):
    regime = "AGGRESSIVE_BEARISH"
else:
    regime = "BALANCED"
    bias = green_pct > red_pct ? "bullish" : "bearish"
```

---

## Key Rules

1. **The Initial Balance (first hour) usually predicts the day** — if balanced early, likely balanced all day
2. **Regime changes mid-day are rare** — they require fundamental news catalysts
3. **The regime determines which strategy SET to use** — never mix aggressive strategies on balanced days or vice versa
4. **When uncertain, default to balanced** — it's 63% of all days
5. **VWAP slope direction provides additional confirmation** of regime
