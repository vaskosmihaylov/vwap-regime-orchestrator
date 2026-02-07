# 03 - Strategy: Yo-Yo

## Overview

The Yo-Yo is an **original proprietary strategy** that uses the initial market movement after open to predict which first deviation band (±1σ) will most likely react and provide a tradeable reversal. It works on both **NQ** and **ES** (ES has slightly higher success rate). Overall win rate: **>70%**.

---

## Strategy Logic Flow

```mermaid
flowchart TD
    A["Market Opens 9:30 AM ET"] --> B["Observe initial price movement<br/>relative to VWAP"]

    B --> C{Does price move AWAY<br/>from one ±1σ band?}

    C -->|"Price drops below VWAP<br/>(shows seller strength)"| D["ACTIVATION: Short direction<br/>Expect +1σ upper band to react"]

    C -->|"Price rises above VWAP<br/>(shows buyer strength)"| E["ACTIVATION: Long direction<br/>Expect -1σ lower band to react"]

    C -->|"No clear movement"| F["NO ACTIVATION<br/>Skip Yo-Yo today"]

    D --> G{Which activation type?}
    E --> G

    G -->|"≥ 10 ticks in opposite<br/>direction from open"| H["BLITZ Entry<br/>(fastest activation)"]

    G -->|"15+ candles closed<br/>on opposite side of VWAP"| I["SAFE Entry<br/>(time-based activation)"]

    G -->|"Both: ≥10 ticks AND<br/>15+ candles"| J["COMBO Entry<br/>(strongest signal)"]

    H --> K["Wait for price to reach<br/>the TARGET BAND (±1σ)"]
    I --> K
    J --> K

    K --> L["ENTRY: At the band level<br/>(limit order preferred)"]

    L --> M["Manage: Dynamic SL + Two TPs"]
```

---

## Three Activation Types

```mermaid
graph TB
    subgraph blitz["BLITZ Activation"]
        B1["Price moves ≥ 10 ticks<br/>(2.5 NQ points) from open<br/>in the OPPOSITE direction<br/>of future trade"]
        B2["Measures: Price displacement"]
        B1 --> B2
    end

    subgraph safe["SAFE Activation"]
        S1["15+ consecutive candles<br/>close on the same side<br/>of VWAP"]
        S2["Measures: Time spent<br/>below/above VWAP"]
        S1 --> S2
    end

    subgraph combo["COMBO Activation"]
        C1["BOTH conditions met:<br/>≥10 ticks displacement<br/>AND 15+ candles on one side"]
        C2["Strongest signal<br/>Highest win rate"]
        C1 --> C2
    end

    style blitz fill:#3b82f6,color:#fff
    style safe fill:#22c55e,color:#000
    style combo fill:#f59e0b,color:#000
```

---

## Detailed Entry Rules

### Short Yo-Yo (Bearish activation)
```
TRIGGER:
  - Price drops from open (shows seller strength)
  - Blitz: Price drops ≥ 10 ticks from open price
  - Safe: 15+ candles close below VWAP
  - Combo: Both conditions met

ENTRY:
  - When price RISES to touch the UPPER band (+1σ)
  - Limit order at the +1σ level (preferred)
  - Direction: SHORT

LOGIC:
  - Sellers showed strength initially
  - They will not allow price to stay above +1σ
  - +1σ becomes "expensive" for the aggressive sellers
```

### Long Yo-Yo (Bullish activation)
```
TRIGGER:
  - Price rises from open (shows buyer strength)
  - Blitz: Price rises ≥ 10 ticks from open price
  - Safe: 15+ candles close above VWAP
  - Combo: Both conditions met

ENTRY:
  - When price FALLS to touch the LOWER band (-1σ)
  - Limit order at the -1σ level (preferred)
  - Direction: LONG

LOGIC:
  - Buyers showed strength initially
  - They will not allow price to stay below -1σ
  - -1σ becomes "cheap" for the aggressive buyers
```

---

## Risk Management (Yo-Yo Specific)

```mermaid
flowchart TD
    A["Entry at ±1σ band"] --> B{Distance from<br/>VWAP to Band?}

    B -->|"Distance ≥ 20 ticks"| C["Stop Loss = 40 ticks<br/>(2x the distance)"]
    B -->|"Distance < 20 ticks"| D["Stop Loss = 20 ticks<br/>(fixed minimum)"]

    A --> E["Take Profit 1:<br/>20 ticks (fixed)"]
    A --> F["Take Profit 2:<br/>VWAP level (dynamic)"]

    style C fill:#ef4444,color:#fff
    style D fill:#ef4444,color:#fff
    style E fill:#22c55e,color:#000
    style F fill:#22c55e,color:#000
```

### Dynamic Stop Loss Logic
```
vwap_to_band_distance = abs(VWAP - Band_1σ) in ticks

if vwap_to_band_distance >= 20:
    stop_loss = 40 ticks
else:
    stop_loss = 20 ticks

// Rationale: The distance measures daily volatility
// Wider bands = more room needed for price to oscillate
```

### Take Profits
| TP | Level | Type |
|----|-------|------|
| **TP1** | 20 ticks from entry | Fixed |
| **TP2** | VWAP level | Dynamic (moves with VWAP) |

---

## Win Rate Statistics

| Entry Type | Approximate Win Rate |
|-----------|---------------------|
| **Blitz** | ~83-86% |
| **Safe** | ~67-70% |
| **Combo** | ~83%+ |
| **Monday discount** | ~68% (lowest day) |
| **Friday discount** | Reduced (indicator flags it) |

### Day-of-Week Adjustments
- **Mondays** have the lowest win rate (~68%)
- **Fridays** also have a notably reduced success rate
- The indicator displays a warning label for both days
- Consider trading the **other instrument** on discount days (if NQ Monday/Friday is weak, check ES for stronger setup)
- Weekly real-world sample: 7W / 1L = 87.5% (Jan 2025 week)

---

## State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE: Market opens

    IDLE --> WATCHING: First candle after open
    WATCHING --> BLITZ_ACTIVATED: Price moves ≥10 ticks from open
    WATCHING --> SAFE_ACTIVATED: 15+ candles on one side of VWAP
    WATCHING --> NO_SIGNAL: No conditions met by IB end

    BLITZ_ACTIVATED --> COMBO_ACTIVATED: 15+ candles also met
    SAFE_ACTIVATED --> COMBO_ACTIVATED: 10+ ticks also met

    BLITZ_ACTIVATED --> WAITING_FOR_BAND: Signal confirmed
    SAFE_ACTIVATED --> WAITING_FOR_BAND: Signal confirmed
    COMBO_ACTIVATED --> WAITING_FOR_BAND: Signal confirmed

    WAITING_FOR_BAND --> ENTRY: Price touches target band (±1σ)
    WAITING_FOR_BAND --> NO_TRADE: Band never reached today

    ENTRY --> TP1_HIT: Price reaches 20 ticks profit
    ENTRY --> TP2_HIT: Price reaches VWAP
    ENTRY --> STOPPED: Price hits stop loss

    TP1_HIT --> [*]
    TP2_HIT --> [*]
    STOPPED --> [*]
    NO_TRADE --> [*]
    NO_SIGNAL --> [*]
```

---

## Implementation Notes

1. **Track opening price** precisely (first candle open of NY session)
2. **Count ticks from open** in real-time (1 tick = 0.25 NQ points)
3. **Count candles** closing above/below VWAP continuously
4. **Display activation label** with type (Blitz/Safe/Combo) and win rate
5. **Display entry label** when band is touched ("Short Entry" / "Long Entry")
6. **Auto-calculate dynamic SL** based on current VWAP-to-band distance at entry time
7. **Monitor for band touch** — entry is a limit order at the ±1σ level
