# Optimal Trading Strategy - System Architecture Overview

## System Summary

This is a **VWAP-based intraday trading system** for **NQ (NASDAQ 100 futures)** and **ES (S&P 500 futures)**, operating on **1-minute charts** during the **New York session** (9:30 AM - 4:00 PM ET / 4:30 PM - 11:00 PM Bulgarian time).

The system uses a **two-phase decision framework**:
1. **Classify the market regime** (Aggressive vs Balanced)
2. **Execute the appropriate strategy** for that regime

---

## Master Decision Flow

```mermaid
flowchart TD
    A[Market Opens - 9:30 AM ET] --> B[Initial Balance Period<br/>9:30 - 10:30 AM ET]
    B --> C{Classify Market Regime<br/>Using High-Mid-Low Indicator}

    C -->|"Green ≥ 60% OR Red ≥ 60%<br/>Price trending away from VWAP"| D[AGGRESSIVE DAY]
    C -->|"Mixed zones, price rotating<br/>around VWAP"| E[BALANCED DAY]

    D --> F{Which side dominates?}
    F -->|"Green zone dominant<br/>Bulls control"| G[Aggressive Bullish]
    F -->|"Red zone dominant<br/>Bears control"| H[Aggressive Bearish]

    G --> I[Strategy: VWAP Bounce LONG<br/>+ Aggressive Band Reaction LONG<br/>+ Yo-Yo LONG]
    H --> J[Strategy: VWAP Bounce SHORT<br/>+ Aggressive Band Reaction SHORT<br/>+ Yo-Yo SHORT]

    E --> K{Which side slightly stronger?}
    K -->|"Slightly bullish"| L[Band Fade SHORT from upper bands<br/>to VWAP center]
    K -->|"Slightly bearish"| M[Band Fade LONG from lower bands<br/>to VWAP center]
    K -->|"Neutral"| N[Band Fade BOTH directions<br/>from extremes to center]

    I --> O[Check Synchronizations<br/>ES ↔ NQ alignment]
    J --> O
    L --> O
    M --> O
    N --> O

    O --> P[Execute Trade with<br/>defined Entry/SL/TP]
```

---

## Core Components

| Component | Purpose | Pine Script Module |
|-----------|---------|-------------------|
| **VWAP Engine** | Calculate Globex Session VWAP + NY VWAP with ±1σ and ±2σ bands | `vwap_engine.pine` |
| **Market Regime Classifier** | Determine Aggressive vs Balanced using zone time analysis | `regime_classifier.pine` |
| **Yo-Yo Strategy** | Trade first deviation reaction based on initial market move | `strategy_yoyo.pine` |
| **VWAP Bounce Strategy** | Trade VWAP as fortress wall on aggressive days | `strategy_vwap_bounce.pine` |
| **Aggressive Band Reaction** | Trade ±1σ band reactions on trending days | `strategy_abr.pine` |
| **Band Fade Strategy** | Trade extremes back to center on balanced days | `strategy_band_fade.pine` |
| **Synchronization Engine** | Cross-instrument ES/NQ confirmation | `sync_engine.pine` |
| **Risk Manager** | Dynamic SL/TP based on VWAP-to-band distance | `risk_manager.pine` |

---

## Key VWAP Levels (5 Critical Lines)

```mermaid
graph LR
    subgraph "VWAP Level Structure"
        A["+2σ Band<br/>(Second Upper Deviation)"]
        B["+1σ Band<br/>(First Upper Deviation)"]
        C["VWAP<br/>(Volume Weighted Average Price)"]
        D["-1σ Band<br/>(First Lower Deviation)"]
        E["-2σ Band<br/>(Second Lower Deviation)"]
    end

    A -.->|"Extreme High<br/>Strong resistance"| B
    B -.->|"Upper Band<br/>Aggressive zone boundary"| C
    C -.->|"Fair Value<br/>Fortress wall"| D
    D -.->|"Lower Band<br/>Aggressive zone boundary"| E
    E -.->|"Extreme Low<br/>Strong support"| A
```

---

## Zone Classification System

```mermaid
graph TB
    subgraph zones["Three Trading Zones"]
        direction TB
        G["GREEN ZONE<br/>Between +1σ and +2σ<br/>Bulls' Territory"]
        N["NEUTRAL ZONE<br/>Between +1σ and -1σ<br/>Around VWAP<br/>Fair Value"]
        R["RED ZONE<br/>Between -1σ and -2σ<br/>Bears' Territory"]
    end

    style G fill:#22c55e,color:#000
    style N fill:#6b7280,color:#fff
    style R fill:#ef4444,color:#fff
```

---

## Statistical Foundation

| Market Type | Frequency | Percentage |
|-------------|-----------|------------|
| **Balanced** | 153 days/year | ~63% |
| **Highly Aggressive** | 56 days/year | ~23% |
| **Aggressive** | 32 days/year | ~13% |

---

## Supplementary Filters

| Filter | Description | Scope |
|--------|-------------|-------|
| **80% Rule** | If price breaks out of previous day's range and re-enters, expect move to opposite side (~80%) | Directional bias for all strategies |
| **Day-of-Week** | Mondays and Fridays have reduced Yo-Yo win rates; indicator flags these days | Yo-Yo strategy adjustment |

> **Note — Volume Profile**: The trader also references Volume Profile (POC, VAH, VAL) for pre-market bias on a 5-minute timeframe. This is a discretionary overlay and is **not included in the automated system**. It may be considered as a future enhancement for additional confluence.

---

## Documents in This Architecture

| # | Document | Description |
|---|----------|-------------|
| 00 | System Overview (this file) | High-level architecture |
| 01 | [VWAP Engine](./01-VWAP-ENGINE.md) | VWAP calculations, bands, dual VWAP |
| 02 | [Market Regime Classifier](./02-MARKET-REGIME-CLASSIFIER.md) | Aggressive vs Balanced classification |
| 03 | [Strategy: Yo-Yo](./03-STRATEGY-YOYO.md) | Yo-Yo strategy rules and logic |
| 04 | [Strategy: VWAP Bounce](./04-STRATEGY-VWAP-BOUNCE.md) | VWAP Bounce for aggressive days |
| 05 | [Strategy: Aggressive Band Reaction](./05-STRATEGY-ABR.md) | Band reaction trend-following |
| 06 | [Strategy: Band Fade](./06-STRATEGY-BAND-FADE.md) | Band fade for balanced days |
| 07 | [Synchronization Engine](./07-SYNCHRONIZATION-ENGINE.md) | ES/NQ cross-instrument logic |
| 08 | [Risk Management](./08-RISK-MANAGEMENT.md) | SL/TP rules, position sizing |
| 09 | [Data Flow & Integration](./09-DATA-FLOW.md) | Complete data flow and Pine Script integration |
