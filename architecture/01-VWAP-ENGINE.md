# 01 - VWAP Engine

## Overview

The VWAP Engine is the foundation of the entire trading system. It calculates two separate VWAP anchors and their standard deviation bands, creating the 5 critical price levels that all strategies depend on.

---

## Dual VWAP Architecture

```mermaid
flowchart LR
    subgraph "VWAP 1: Globex Session VWAP"
        A1["Anchor: 1:00 AM ET<br/>(Globex Open)"] --> B1["Captures: Asia, London,<br/>Pre-market activity"]
        B1 --> C1["PRIMARY VWAP<br/>+ Bands ±1σ, ±2σ"]
    end

    subgraph "VWAP 2: New York Session VWAP"
        A2["Anchor: 9:30 AM ET<br/>(NY Open)"] --> B2["Captures: NY session<br/>activity only"]
        B2 --> C2["SECONDARY VWAP<br/>+ Bands ±1σ, ±2σ"]
    end

    C1 --> D["When NY bands align<br/>with Globex bands =<br/>STRONGER LEVELS"]
    C2 --> D
```

---

## VWAP Calculation

### Standard VWAP Formula
```
VWAP = Σ(Typical Price × Volume) / Σ(Volume)

Where:
  Typical Price = (High + Low + Close) / 3
```

### Standard Deviation Bands
```
Variance = Σ(Volume × (Typical Price - VWAP)²) / Σ(Volume)
StdDev = √(Variance)

Upper Band 1 (+1σ) = VWAP + (1 × StdDev)
Lower Band 1 (-1σ) = VWAP - (1 × StdDev)
Upper Band 2 (+2σ) = VWAP + (2 × StdDev)
Lower Band 2 (-2σ) = VWAP - (2 × StdDev)
```

---

## 5 Critical Price Levels

```mermaid
graph TB
    subgraph levels["Price Level Hierarchy"]
        L1["+2σ — Second Upper Deviation<br/>Extreme overbought, strong reversal zone"]
        L2["+1σ — First Upper Deviation<br/>Upper band, aggressive zone boundary"]
        L3["VWAP — Volume Weighted Average Price<br/>Fair value, fortress wall"]
        L4["-1σ — First Lower Deviation<br/>Lower band, aggressive zone boundary"]
        L5["-2σ — Second Lower Deviation<br/>Extreme oversold, strong reversal zone"]
    end

    L1 --> L2 --> L3 --> L4 --> L5

    style L1 fill:#166534,color:#fff
    style L2 fill:#22c55e,color:#000
    style L3 fill:#eab308,color:#000
    style L4 fill:#ef4444,color:#fff
    style L5 fill:#991b1b,color:#fff
```

---

## Level Behavior Rules

| Level | Role in Aggressive Day | Role in Balanced Day |
|-------|----------------------|---------------------|
| **+2σ** | Price chases it on bull trend | Extreme reversal point (short entry) |
| **+1σ** | ABR entry (bull), trend channel | Band Fade entry (short toward VWAP) |
| **VWAP** | VWAP Bounce entry (fortress wall) | Fair value / primary target |
| **-1σ** | ABR entry (bear), trend channel | Band Fade entry (long toward VWAP) |
| **-2σ** | Price chases it on bear trend | Extreme reversal point (long entry) |

---

## Additional Reference Levels (from VWAP Ultimate Indicator)

```mermaid
graph LR
    subgraph "Reference Levels"
        direction TB
        OH["Overnight High<br/>Premarket highest price"]
        OL["Overnight Low<br/>Premarket lowest price"]
        PDH["Previous Day High"]
        PDL["Previous Day Low"]
        IBH["Initial Balance High<br/>First hour highest"]
        IBL["Initial Balance Low<br/>First hour lowest"]
    end
```

| Level | Description | Usage |
|-------|-------------|-------|
| **Overnight High** | Highest price from 1:00 AM ET to 9:30 AM ET | Resistance/synchronization |
| **Overnight Low** | Lowest price from 1:00 AM ET to 9:30 AM ET | Support/synchronization |
| **Previous Day High** | Previous session's high | Major resistance |
| **Previous Day Low** | Previous session's low | Major support |
| **Initial Balance High** | Highest price 9:30-10:30 AM ET | Directional bias (< 15% chance of breaking opposite side) |
| **Initial Balance Low** | Lowest price 9:30-10:30 AM ET | Directional bias |

---

## Pine Script Implementation Notes

```
// Globex Session VWAP anchor: 1:00 AM ET (6:00 UTC in winter)
// NY Session VWAP anchor: 9:30 AM ET (14:30 UTC in winter)
// Initial Balance: 9:30 AM - 10:30 AM ET

// Key: Both VWAPs are calculated independently
// When their bands converge = HIGH CONFIDENCE levels
```

### Key Implementation Requirements
1. **Two independent VWAP calculations** with separate anchor times
2. **Four deviation bands** per VWAP (±1σ, ±2σ)
3. **Session-aware anchoring** (reset at Globex open, NY open)
4. **Initial Balance tracking** (first 60 min high/low after NY open)
5. **Previous day levels** (high, low stored from prior session)
6. **Overnight levels** (high/low from Globex open to NY open)
