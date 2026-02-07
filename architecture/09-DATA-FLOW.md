# 09 - Data Flow & Pine Script Integration Architecture

## Complete System Data Flow

```mermaid
flowchart TD
    subgraph inputs["INPUT DATA"]
        I1["Price Data<br/>(OHLCV per 1-min candle)"]
        I2["Time Data<br/>(Session times, day of week)"]
        I3["Volume Data<br/>(Per-candle volume)"]
    end

    subgraph engine["VWAP ENGINE"]
        E1["Globex Session VWAP<br/>Anchor: 1:00 AM ET"]
        E2["NY Session VWAP<br/>Anchor: 9:30 AM ET"]
        E3["±1σ, ±2σ Bands<br/>(both VWAPs)"]
        E4["Reference Levels<br/>OH, OL, PDH, PDL, IBH, IBL"]
    end

    subgraph classifier["MARKET REGIME CLASSIFIER"]
        C1["Zone Counter<br/>Green / Neutral / Red %"]
        C2["Regime Decision<br/>Aggressive vs Balanced"]
        C3["Bias Detection<br/>Bull vs Bear leaning"]
    end

    subgraph strategies["STRATEGY SELECTOR"]
        S1["Yo-Yo Strategy"]
        S2["VWAP Bounce"]
        S3["Aggressive Band Reaction"]
        S4["Band Fade"]
    end

    subgraph sync["SYNCHRONIZATION ENGINE"]
        SY1["Other Instrument Levels"]
        SY2["Level Alignment Check"]
        SY3["Confidence Score"]
    end

    subgraph risk["RISK MANAGER"]
        R1["Dynamic SL Calculation"]
        R2["TP1 + TP2 Levels"]
        R3["Position Sizing"]
        R4["Break-even Logic"]
    end

    subgraph output["OUTPUT / EXECUTION"]
        O1["Entry Signal<br/>+ Direction"]
        O2["Stop Loss Level"]
        O3["Take Profit Levels"]
        O4["Visual Labels<br/>on Chart"]
    end

    I1 --> E1 & E2
    I2 --> E1 & E2 & E4
    I3 --> E1 & E2

    E1 & E2 --> E3
    E3 --> C1
    I2 --> C1

    C1 --> C2 --> C3

    C2 -->|"Aggressive"| S1 & S2 & S3
    C2 -->|"Balanced"| S4

    E3 --> S1 & S2 & S3 & S4
    E4 --> SY1
    SY1 --> SY2 --> SY3

    S1 & S2 & S3 & S4 --> R1
    SY3 --> R3
    R1 --> R2

    R1 & R2 & R3 --> O1 & O2 & O3
    C2 & C3 --> O4
    S1 & S2 & S3 & S4 --> O4
```

---

## Pine Script Module Architecture

```mermaid
graph TB
    subgraph modules["Pine Script Modules"]
        direction TB

        M0["main.pine<br/>Strategy entry point<br/>Combines all modules"]

        M1["vwap_engine.pine<br/>- Globex VWAP + bands<br/>- NY VWAP + bands<br/>- Reference levels"]

        M2["regime_classifier.pine<br/>- Zone counting<br/>- % calculation<br/>- Regime label output"]

        M3["strategy_yoyo.pine<br/>- Activation detection<br/>- Blitz/Safe/Combo<br/>- Band target tracking"]

        M4["strategy_vwap_bounce.pine<br/>- VWAP touch detection<br/>- Failed breakout logic<br/>- Fortress wall entries"]

        M5["strategy_abr.pine<br/>- ±1σ touch counting<br/>- Two-touch confirmation<br/>- Channel trading"]

        M6["strategy_band_fade.pine<br/>- ±2σ fade entries<br/>- ±1σ fade entries<br/>- Return-to-value logic"]

        M7["sync_engine.pine<br/>- Cross-instrument levels<br/>- Sync scoring<br/>- Position size adj."]

        M8["risk_manager.pine<br/>- Dynamic SL<br/>- TP1/TP2 calculation<br/>- Break-even management"]
    end

    M0 --> M1
    M0 --> M2
    M0 --> M3
    M0 --> M4
    M0 --> M5
    M0 --> M6
    M0 --> M7
    M0 --> M8

    M1 --> M2
    M1 --> M3 & M4 & M5 & M6
    M2 --> M3 & M4 & M5 & M6
    M1 --> M7
    M3 & M4 & M5 & M6 --> M8
    M7 --> M8
```

---

## Per-Candle Processing Pipeline

```mermaid
sequenceDiagram
    participant C as New Candle
    participant VE as VWAP Engine
    participant RC as Regime Classifier
    participant SS as Strategy Selector
    participant SE as Sync Engine
    participant RM as Risk Manager
    participant EX as Execution

    C->>VE: OHLCV data
    VE->>VE: Update VWAP, bands, levels
    VE->>RC: Current VWAP levels + candle position

    RC->>RC: Update zone counts
    RC->>RC: Calculate percentages

    alt After Initial Balance (60 candles)
        RC->>SS: Regime = AGGRESSIVE or BALANCED + bias
    end

    SS->>SS: Check active strategy conditions
    SS->>SS: Check for entry signals

    alt Entry Signal Detected
        SS->>SE: Request synchronization check
        SE->>SE: Compare with other instrument
        SE->>RM: Sync score

        SS->>RM: Entry level, direction
        RM->>RM: Calculate dynamic SL
        RM->>RM: Calculate TP1, TP2
        RM->>RM: Determine position size

        RM->>EX: Entry order + SL + TP1 + TP2
    end

    alt In Active Trade
        RM->>RM: Check break-even conditions
        RM->>RM: Check TP/SL hit
        RM->>EX: Update or close position
    end
```

---

## Key Time Events

```mermaid
gantt
    title Trading Session Timeline (ET)
    dateFormat HH:mm
    axisFormat %H:%M

    section Pre-Market
    Globex Open (VWAP 1 anchor)     :milestone, m1, 01:00, 0m
    Asia Session                     :a1, 01:00, 06:00
    London Session                   :a2, 03:00, 09:30

    section NY Session
    NY Open (VWAP 2 anchor)          :milestone, m2, 09:30, 0m
    Initial Balance Period           :crit, ib, 09:30, 10:30
    IB Label Generated               :milestone, m3, 10:30, 0m
    Yo-Yo Activation Window          :yo, 09:30, 10:30
    Main Trading Window              :active, mt, 10:30, 15:30
    Mid-day Label                    :milestone, m4, 13:00, 0m
    Avoid New Entries                :done, ne, 15:30, 16:00
    Market Close                     :milestone, m5, 16:00, 0m
```

---

## Variable State Tracking

### Global State (reset daily)
```
// VWAP Engine
float globex_vwap
float globex_upper_1, globex_lower_1     // ±1σ
float globex_upper_2, globex_lower_2     // ±2σ
float ny_vwap
float ny_upper_1, ny_lower_1
float ny_upper_2, ny_lower_2

// Reference Levels
float overnight_high, overnight_low
float prev_day_high, prev_day_low
float ib_high, ib_low

// Regime Classifier
int green_count, neutral_count, red_count
float green_pct, neutral_pct, red_pct
string regime  // "AGGRESSIVE_BULL", "AGGRESSIVE_BEAR", "BALANCED"
string bias    // "bullish", "bearish", "neutral"

// Yo-Yo State
float open_price
int ticks_from_open
int candles_below_vwap, candles_above_vwap
string yoyo_activation  // "NONE", "BLITZ", "SAFE", "COMBO"
string yoyo_direction    // "LONG", "SHORT"
bool yoyo_entry_triggered

// Active Trade
bool in_trade
string trade_direction
float entry_price
float stop_loss
float take_profit_1
float take_profit_2
bool break_even_active
```

---

## Implementation Priority Order

```mermaid
flowchart TD
    P1["Phase 1: VWAP Engine<br/>Calculate all VWAP levels + bands<br/>Display on chart"] --> P2

    P2["Phase 2: Market Regime Classifier<br/>Zone counting + percentages<br/>Labels on chart"] --> P3

    P3["Phase 3: Band Fade Strategy<br/>(most common: 63% of days)<br/>Entry/exit signals"] --> P4

    P4["Phase 4: Yo-Yo Strategy<br/>Activation detection<br/>Entry signals with dynamic SL/TP"] --> P5

    P5["Phase 5: VWAP Bounce<br/>+ Aggressive Band Reaction<br/>Aggressive day strategies"] --> P6

    P6["Phase 6: Synchronization Engine<br/>Cross-instrument comparison<br/>Confidence scoring"] --> P7

    P7["Phase 7: Risk Manager Integration<br/>Unified SL/TP/position sizing<br/>Break-even automation"] --> P8

    P8["Phase 8: Backtesting & Optimization<br/>Historical validation<br/>Parameter tuning"]

    style P1 fill:#22c55e,color:#000
    style P2 fill:#22c55e,color:#000
    style P3 fill:#3b82f6,color:#fff
    style P4 fill:#3b82f6,color:#fff
    style P5 fill:#f59e0b,color:#000
    style P6 fill:#f59e0b,color:#000
    style P7 fill:#ef4444,color:#fff
    style P8 fill:#ef4444,color:#fff
```

---

## Pine Script Constraints & Notes

1. **TradingView limits**: Max ~500 lines of code per indicator, max 5 indicators on free plan
2. **Strategy vs Indicator**: Use `strategy()` for backtesting, `indicator()` for live signals
3. **Security function**: Use `request.security()` for NQ data when trading ES (or vice versa) for synchronizations
4. **Session handling**: Use `time()` with session strings for NY session detection
5. **VWAP anchor**: Use `ta.vwap(hlc3, anchor_condition)` or manual calculation for custom anchors
6. **Alert conditions**: Use `alertcondition()` for entry signals that can trigger notifications
7. **Overlay vs pane**: Main VWAP levels as overlay, regime classifier as separate pane

---

## Testing Plan

| Phase | Test | Expected Result |
|-------|------|-----------------|
| 1 | VWAP levels match TradingView built-in | Within 0.1 tick tolerance |
| 2 | Regime labels match manual classification | >90% agreement on sample days |
| 3 | Band Fade signals on balanced days | Positive expectancy over 100+ trades |
| 4 | Yo-Yo activation matches indicator | Exact match with activation types |
| 5 | VWAP Bounce on aggressive days | ~80% win rate on sample |
| 6 | Sync scoring adds value | Higher win rate with high sync scores |
| 7 | Full system backtest | Positive P&L over 6+ months |
