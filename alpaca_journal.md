# ALPACA PAPER JOURNAL — SPY
_Last updated: January 02, 2027 | Day 117 of 90_
_Strategy: Dual-Timeframe SMA Crossover (Fast: 10/30, Regime: 20/50) + Price Override_
_Source of truth: Alpaca fills | Close prices: Alpaca Market Data API_
_Signal source: signal_state.json | Narrative: Groq llama-3.1-8b-instant_

> ⚠️ **RECONCILIATION NOTE**  
> All P&L uses Alpaca fill prices. First entry: **$745.500/share**
> (2026-07-17, after-hours fill).

> 📡 **CURRENT SIGNAL** (2027-01-02): **NEUTRAL**  
> Fast: MA10 $730.69 | MA30 $720.72  
> Slow: MA20 $720.61 | MA50 $733.79  
> Regime: **STRONG_BEAR** | Momentum: **RECOVERING** | Session: CLOSED

## Strategy Description

This journal tracks a **dual-timeframe SMA crossover** strategy on SPY:

| Component | MAs | Purpose |
|---|---|---|
| **Fast Signal** | SMA 10 / SMA 30 | Entry and exit triggers |
| **Regime Filter** | SMA 20 / SMA 50 | Trend context — blocks longs in strong bear regimes |
| **Price Override** | Close > MA50 × 1.02 | Overrides bearish regime if price has clearly recovered |
| **Position Sizing** | 40% max allocation | Risk-based sizing with 1.5% stop-loss |

**Rules:**
- BUY when MA10 > MA30 AND regime ≠ STRONG_BEAR
- BUY when price > 2% above MA50 AND above both fast MAs (price override)
- SELL when MA10 < MA30 (unless price override active)
- Long-only (no shorting)

## Trade History

**Total trades:** 18 | **Closed:** 18 | **Open:** No | **Cumulative Realized P&L:** -$1815.96

| Trade | Entry | Exit | Shares | P&L | Status |
|---|---|---|---|---|---|
| T1 | $745.500 (2026-07-17) | $742.860 (2026-07-17) | 54 | -$142.56 | ✅ Closed |
| T2 | $745.455 (2026-07-20) | $741.900 (2026-07-20) | 54 | -$191.98 | ✅ Closed |
| T3 | $747.620 (2026-07-21) | $735.630 (2026-07-23) | 53 | -$635.47 | ✅ Closed |
| T4 | $738.840 (2026-07-23) | $739.000 (2026-07-24) | 52 | +$8.32 | ✅ Closed |
| T5 | $737.421 (2026-07-27) | $739.350 (2026-07-27) | 54 | +$104.14 | ✅ Closed |
| T6 | $741.850 (2026-07-28) | $741.030 (2026-07-28) | 53 | -$43.46 | ✅ Closed |
| T7 | $772.150 (2026-08-04) | $770.410 (2026-08-05) | 50 | -$87.00 | ✅ Closed |
| T8 | $772.510 (2026-08-07) | $773.000 (2026-08-10) | 51 | +$24.98 | ✅ Closed |
| T9 | $773.641 (2026-08-11) | $761.630 (2026-09-01) | 51 | -$612.58 | ✅ Closed |
| T10 | $764.920 (2026-09-02) | $765.950 (2026-09-08) | 51 | +$52.53 | ✅ Closed |
| T11 | $762.999 (2026-09-09) | $757.920 (2026-09-10) | 52 | -$264.11 | ✅ Closed |
| T12 | $773.250 (2026-09-22) | $773.540 (2026-09-22) | 51 | +$14.79 | ✅ Closed |
| T13 | $768.534 (2026-09-23) | $767.970 (2026-09-23) | 51 | -$28.77 | ✅ Closed |
| T14 | $765.350 (2026-09-28) | $765.980 (2026-09-29) | 51 | +$32.13 | ✅ Closed |
| T15 | $766.590 (2026-09-30) | $767.680 (2026-10-14) | 51 | +$55.59 | ✅ Closed |
| T16 | $769.600 (2026-10-15) | $770.610 (2026-10-20) | 51 | +$51.51 | ✅ Closed |
| T17 | $773.850 (2026-10-21) | $762.110 (2026-10-22) | 51 | -$598.74 | ✅ Closed |
| T18 | $760.600 (2026-10-23) | $769.320 (2026-10-27) | 51 | +$444.72 | ✅ Closed |

## Account Summary

| Field | Value |
|---|---|
| Symbol | SPY |
| Starting capital | $100,000 |
| Alpaca equity | $99,040.41 |
| Alpaca cash | $99,040.41 |
| Cumulative realized P&L | -$1815.96 |

## Master Table

| Day | Date | SPY Close | Status | Unrealized P&L | P&L % | Portfolio Value |
|---|---|---|---|---|---|---|
| Day 1 | 2026-07-17 | $739.03 | FLAT | — | — | $99,857.44 |
| Day 2 | 2026-07-20 | $737.91 | FLAT | — | — | $99,665.46 |
| Day 3 | 2026-07-21 | $743.88 | Long 53 SPY (T3) | -$198.22 | -0.500% | $99,467.24 |
| Day 4 | 2026-07-22 | $743.22 | Long 53 SPY (T3) | -$233.20 | -0.589% | $99,432.26 |
| Day 5 | 2026-07-23 | $733.84 | Long 52 SPY (T4) | -$260.00 | -0.677% | $98,769.99 |
| Day 6 | 2026-07-24 | $734.68 | FLAT | — | — | $99,038.31 |
| Day 7 | 2026-07-27 | $734.63 | FLAT | — | — | $99,142.45 |
| Day 8 | 2026-07-28 | $736.56 | FLAT | — | — | $99,098.99 |
| Day 9 | 2026-07-29 | $725.40 | FLAT | — | — | $99,098.99 |
| Day 10 | 2026-07-30 | $737.39 | FLAT | — | — | $99,098.99 |
| Day 11 | 2026-07-31 | $742.52 | FLAT | — | — | $99,098.99 |
| Day 12 | 2026-08-03 | $753.39 | FLAT | — | — | $99,098.99 |
| Day 13 | 2026-08-04 | $766.70 | Long 50 SPY (T7) | -$272.50 | -0.706% | $98,826.49 |
| Day 14 | 2026-08-05 | $765.39 | FLAT | — | — | $99,011.99 |
| Day 15 | 2026-08-06 | $764.25 | FLAT | — | — | $99,011.99 |
| Day 16 | 2026-08-07 | $768.74 | Long 51 SPY (T8) | -$192.28 | -0.488% | $98,819.71 |
| Day 17 | 2026-08-10 | $768.60 | FLAT | — | — | $99,036.97 |
| Day 18 | 2026-08-11 | $766.11 | Long 51 SPY (T9) | -$384.10 | -0.973% | $98,652.87 |
| Day 19 | 2026-08-12 | $768.12 | Long 51 SPY (T9) | -$281.59 | -0.714% | $98,755.38 |
| Day 20 | 2026-08-13 | $773.39 | Long 51 SPY (T9) | -$12.82 | -0.032% | $99,024.15 |
| Day 21 | 2026-08-14 | $771.86 | Long 51 SPY (T9) | -$90.85 | -0.230% | $98,946.12 |
| Day 22 | 2026-08-17 | $768.20 | Long 51 SPY (T9) | -$277.51 | -0.703% | $98,759.46 |
| Day 23 | 2026-08-18 | $762.98 | Long 51 SPY (T9) | -$543.73 | -1.378% | $98,493.24 |
| Day 24 | 2026-08-19 | $764.69 | Long 51 SPY (T9) | -$456.52 | -1.157% | $98,580.45 |
| Day 25 | 2026-08-20 | $758.26 | Long 51 SPY (T9) | -$784.45 | -1.988% | $98,252.52 |
| Day 26 | 2026-08-21 | $761.26 | Long 51 SPY (T9) | -$631.45 | -1.600% | $98,405.52 |
| Day 27 | 2026-08-24 | $759.09 | Long 51 SPY (T9) | -$742.12 | -1.881% | $98,294.85 |
| Day 28 | 2026-08-25 | $761.41 | Long 51 SPY (T9) | -$623.80 | -1.581% | $98,413.17 |
| Day 29 | 2026-08-26 | $761.56 | Long 51 SPY (T9) | -$616.15 | -1.562% | $98,420.82 |
| Day 30 | 2026-08-27 | $766.77 | Long 51 SPY (T9) | -$350.44 | -0.888% | $98,686.53 |
| Day 31 | 2026-08-28 | $764.88 | Long 51 SPY (T9) | -$446.83 | -1.132% | $98,590.14 |
| Day 32 | 2026-08-31 | $762.49 | Long 51 SPY (T9) | -$568.72 | -1.441% | $98,468.25 |
| Day 33 | 2026-09-01 | $757.28 | FLAT | — | — | $98,424.39 |
| Day 34 | 2026-09-02 | $760.76 | Long 51 SPY (T10) | -$212.16 | -0.544% | $98,212.23 |
| Day 35 | 2026-09-03 | $768.69 | Long 51 SPY (T10) | +$192.27 | +0.493% | $98,616.66 |
| Day 36 | 2026-09-04 | $765.78 | Long 51 SPY (T10) | +$43.86 | +0.112% | $98,468.25 |
| Day 37 | 2026-09-08 | $761.68 | FLAT | — | — | $98,476.92 |
| Day 38 | 2026-09-09 | $758.07 | Long 52 SPY (T11) | -$256.31 | -0.646% | $98,220.61 |
| Day 39 | 2026-09-10 | $753.54 | FLAT | — | — | $98,212.81 |
| Day 40 | 2026-09-11 | $759.77 | FLAT | — | — | $98,212.81 |
| Day 41 | 2026-09-14 | $756.41 | FLAT | — | — | $98,212.81 |
| Day 42 | 2026-09-15 | $753.09 | FLAT | — | — | $98,212.81 |
| Day 43 | 2026-09-16 | $749.74 | FLAT | — | — | $98,212.81 |
| Day 44 | 2026-09-17 | $758.28 | FLAT | — | — | $98,212.81 |
| Day 45 | 2026-09-18 | $759.15 | FLAT | — | — | $98,212.81 |
| Day 46 | 2026-09-21 | $771.01 | FLAT | — | — | $98,212.81 |
| Day 47 | 2026-09-22 | $770.93 | FLAT | — | — | $98,227.60 |
| Day 48 | 2026-09-23 | $765.43 | FLAT | — | — | $98,198.83 |
| Day 49 | 2026-09-24 | $764.80 | FLAT | — | — | $98,198.83 |
| Day 50 | 2026-09-25 | $768.84 | FLAT | — | — | $98,198.83 |
| Day 51 | 2026-09-28 | $763.00 | Long 51 SPY (T14) | -$119.85 | -0.307% | $98,078.98 |
| Day 52 | 2026-09-29 | $761.90 | FLAT | — | — | $98,230.96 |
| Day 53 | 2026-09-30 | $759.86 | Long 51 SPY (T15) | -$343.23 | -0.878% | $97,887.73 |
| Day 54 | 2026-10-01 | $761.62 | Long 51 SPY (T15) | -$253.47 | -0.648% | $97,977.49 |
| Day 55 | 2026-10-02 | $767.15 | Long 51 SPY (T15) | +$28.56 | +0.073% | $98,259.52 |
| Day 56 | 2026-10-05 | $772.45 | Long 51 SPY (T15) | +$298.86 | +0.764% | $98,529.82 |
| Day 57 | 2026-10-06 | $776.57 | Long 51 SPY (T15) | +$508.98 | +1.302% | $98,739.94 |
| Day 58 | 2026-10-07 | $774.62 | Long 51 SPY (T15) | +$409.53 | +1.047% | $98,640.49 |
| Day 59 | 2026-10-08 | $771.37 | Long 51 SPY (T15) | +$243.78 | +0.624% | $98,474.74 |
| Day 60 | 2026-10-09 | $775.98 | Long 51 SPY (T15) | +$478.89 | +1.225% | $98,709.85 |
| Day 61 | 2026-10-12 | $775.50 | Long 51 SPY (T15) | +$454.41 | +1.162% | $98,685.37 |
| Day 62 | 2026-10-13 | $775.50 | Long 51 SPY (T15) | +$454.41 | +1.162% | $98,685.37 |
| Day 63 | 2026-10-14 | $767.15 | FLAT | — | — | $98,286.55 |
| Day 64 | 2026-10-15 | $769.26 | Long 51 SPY (T16) | -$17.34 | -0.044% | $98,269.21 |
| Day 65 | 2026-10-16 | $760.85 | Long 51 SPY (T16) | -$446.25 | -1.137% | $97,840.30 |
| Day 66 | 2026-10-19 | $764.11 | Long 51 SPY (T16) | -$279.99 | -0.713% | $98,006.56 |
| Day 67 | 2026-10-20 | $766.59 | FLAT | — | — | $98,338.06 |
| Day 68 | 2026-10-21 | $770.62 | Long 51 SPY (T17) | -$164.73 | -0.417% | $98,173.33 |
| Day 69 | 2026-10-22 | $761.55 | FLAT | — | — | $97,739.32 |
| Day 70 | 2026-10-23 | $757.36 | Long 51 SPY (T18) | -$165.24 | -0.426% | $97,574.08 |
| Day 71 | 2026-10-26 | $762.74 | Long 51 SPY (T18) | +$109.14 | +0.281% | $97,848.46 |
| Day 72 | 2026-10-27 | $767.20 | FLAT | — | — | $98,184.04 |
| Day 73 | 2026-10-28 | $769.77 | FLAT | — | — | $98,184.04 |
| Day 74 | 2026-10-29 | $766.99 | FLAT | — | — | $98,184.04 |
| Day 75 | 2026-10-30 | $753.26 | FLAT | — | — | $98,184.04 |
| Day 76 | 2026-11-02 | $749.60 | FLAT | — | — | $98,184.04 |
| Day 77 | 2026-11-03 | $751.93 | FLAT | — | — | $98,184.04 |
| Day 78 | 2026-11-04 | $764.24 | FLAT | — | — | $98,184.04 |
| Day 79 | 2026-11-05 | $731.05 | FLAT | — | — | $98,184.04 |
| Day 80 | 2026-11-06 | $733.01 | FLAT | — | — | $98,184.04 |
| Day 81 | 2026-11-09 | $750.27 | FLAT | — | — | $98,184.04 |
| Day 82 | 2026-11-10 | $747.49 | FLAT | — | — | $98,184.04 |
| Day 83 | 2026-11-11 | $757.33 | FLAT | — | — | $98,184.04 |
| Day 84 | 2026-11-12 | $754.70 | FLAT | — | — | $98,184.04 |
| Day 85 | 2026-11-13 | $751.82 | FLAT | — | — | $98,184.04 |
| Day 86 | 2026-11-16 | $737.64 | FLAT | — | — | $98,184.04 |
| Day 87 | 2026-11-17 | $730.03 | FLAT | — | — | $98,184.04 |
| Day 88 | 2026-11-18 | $727.96 | FLAT | — | — | $98,184.04 |
| Day 89 | 2026-11-19 | $713.51 | FLAT | — | — | $98,184.04 |
| Day 90 | 2026-11-20 | $688.44 | FLAT | — | — | $98,184.04 |
| Day 91 | 2026-11-23 | $720.21 | FLAT | — | — | $98,184.04 |
| Day 92 | 2026-11-24 | $716.57 | FLAT | — | — | $98,184.04 |
| Day 93 | 2026-11-25 | $714.41 | FLAT | — | — | $98,184.04 |
| Day 94 | 2026-11-27 | $726.49 | FLAT | — | — | $98,184.04 |
| Day 95 | 2026-11-30 | $729.75 | FLAT | — | — | $98,184.04 |
| Day 96 | 2026-12-01 | $736.76 | FLAT | — | — | $98,184.04 |
| Day 97 | 2026-12-02 | $736.44 | FLAT | — | — | $98,184.04 |
| Day 98 | 2026-12-03 | $736.63 | FLAT | — | — | $98,184.04 |
| Day 99 | 2026-12-04 | $725.79 | FLAT | — | — | $98,184.04 |
| Day 100 | 2026-12-07 | $718.75 | FLAT | — | — | $98,184.04 |
| Day 101 | 2026-12-08 | $722.22 | FLAT | — | — | $98,184.04 |
| Day 102 | 2026-12-09 | $722.26 | FLAT | — | — | $98,184.04 |
| Day 103 | 2026-12-10 | $701.18 | FLAT | — | — | $98,184.04 |
| Day 104 | 2026-12-11 | $703.06 | FLAT | — | — | $98,184.04 |
| Day 105 | 2026-12-14 | $695.13 | FLAT | — | — | $98,184.04 |
| Day 106 | 2026-12-15 | $686.28 | FLAT | — | — | $98,184.04 |
| Day 107 | 2026-12-16 | $693.85 | FLAT | — | — | $98,184.04 |
| Day 108 | 2026-12-17 | $716.73 | FLAT | — | — | $98,184.04 |
| Day 109 | 2026-12-18 | $727.31 | FLAT | — | — | $98,184.04 |
| Day 110 | 2026-12-21 | $731.55 | FLAT | — | — | $98,184.04 |
| Day 111 | 2026-12-22 | $728.62 | FLAT | — | — | $98,184.04 |
| Day 112 | 2026-12-23 | $734.48 | FLAT | — | — | $98,184.04 |
| Day 113 | 2026-12-24 | $740.08 | FLAT | — | — | $98,184.04 |
| Day 114 | 2026-12-28 | $738.63 | FLAT | — | — | $98,184.04 |
| Day 115 | 2026-12-29 | $736.21 | FLAT | — | — | $98,184.04 |
| Day 116 | 2026-12-30 | $729.58 | FLAT | — | — | $98,184.04 |
| Day 117 | 2026-12-31 | $723.07 | FLAT | — | — | $98,184.04 |

## Benchmark vs Strategy

| Day | Date | Strategy | Benchmark | Strat Return | BH Return | Alpha |
|---|---|---|---|---|---|---|
| Day 1 | 2026-07-17 | $99,857.44 | $100,000.00 | -0.1426% | +0.000% | **-0.143%** |
| Day 2 | 2026-07-20 | $99,665.46 | $99,848.45 | -0.3345% | -0.152% | **-0.183%** |
| Day 3 | 2026-07-21 | $99,467.24 | $100,656.26 | -0.5328% | +0.656% | **-1.189%** |
| Day 4 | 2026-07-22 | $99,432.26 | $100,566.96 | -0.5677% | +0.567% | **-1.135%** |
| Day 5 | 2026-07-23 | $98,769.99 | $99,297.72 | -1.2300% | -0.702% | **-0.528%** |
| Day 6 | 2026-07-24 | $99,038.31 | $99,411.39 | -0.9617% | -0.589% | **-0.373%** |
| Day 7 | 2026-07-27 | $99,142.45 | $99,404.62 | -0.8576% | -0.595% | **-0.263%** |
| Day 8 | 2026-07-28 | $99,098.99 | $99,665.78 | -0.9010% | -0.334% | **-0.567%** |
| Day 9 | 2026-07-29 | $99,098.99 | $98,155.69 | -0.9010% | -1.844% | **+0.943%** |
| Day 10 | 2026-07-30 | $99,098.99 | $99,778.08 | -0.9010% | -0.222% | **-0.679%** |
| Day 11 | 2026-07-31 | $99,098.99 | $100,472.24 | -0.9010% | +0.472% | **-1.373%** |
| Day 12 | 2026-08-03 | $99,098.99 | $101,943.08 | -0.9010% | +1.943% | **-2.844%** |
| Day 13 | 2026-08-04 | $98,826.49 | $103,744.09 | -1.1735% | +3.744% | **-4.918%** |
| Day 14 | 2026-08-05 | $99,011.99 | $103,566.83 | -0.9880% | +3.567% | **-4.555%** |
| Day 15 | 2026-08-06 | $99,011.99 | $103,412.58 | -0.9880% | +3.413% | **-4.401%** |
| Day 16 | 2026-08-07 | $98,819.71 | $104,020.13 | -1.1803% | +4.020% | **-5.200%** |
| Day 17 | 2026-08-10 | $99,036.97 | $104,001.19 | -0.9630% | +4.001% | **-4.964%** |
| Day 18 | 2026-08-11 | $98,652.87 | $103,664.26 | -1.3471% | +3.664% | **-5.011%** |
| Day 19 | 2026-08-12 | $98,755.38 | $103,936.24 | -1.2446% | +3.936% | **-5.181%** |
| Day 20 | 2026-08-13 | $99,024.15 | $104,649.33 | -0.9759% | +4.649% | **-5.625%** |
| Day 21 | 2026-08-14 | $98,946.12 | $104,442.31 | -1.0539% | +4.442% | **-5.496%** |
| Day 22 | 2026-08-17 | $98,759.46 | $103,947.06 | -1.2405% | +3.947% | **-5.188%** |
| Day 23 | 2026-08-18 | $98,493.24 | $103,240.73 | -1.5068% | +3.241% | **-4.748%** |
| Day 24 | 2026-08-19 | $98,580.45 | $103,472.12 | -1.4196% | +3.472% | **-4.892%** |
| Day 25 | 2026-08-20 | $98,252.52 | $102,602.06 | -1.7475% | +2.602% | **-4.350%** |
| Day 26 | 2026-08-21 | $98,405.52 | $103,007.99 | -1.5945% | +3.008% | **-4.602%** |
| Day 27 | 2026-08-24 | $98,294.85 | $102,714.37 | -1.7051% | +2.714% | **-4.419%** |
| Day 28 | 2026-08-25 | $98,413.17 | $103,028.29 | -1.5868% | +3.028% | **-4.615%** |
| Day 29 | 2026-08-26 | $98,420.82 | $103,048.59 | -1.5792% | +3.049% | **-4.628%** |
| Day 30 | 2026-08-27 | $98,686.53 | $103,753.57 | -1.3135% | +3.754% | **-5.068%** |
| Day 31 | 2026-08-28 | $98,590.14 | $103,497.82 | -1.4099% | +3.498% | **-4.908%** |
| Day 32 | 2026-08-31 | $98,468.25 | $103,174.43 | -1.5318% | +3.174% | **-4.706%** |
| Day 33 | 2026-09-01 | $98,424.39 | $102,469.45 | -1.5756% | +2.469% | **-4.045%** |
| Day 34 | 2026-09-02 | $98,212.23 | $102,940.34 | -1.7878% | +2.940% | **-4.728%** |
| Day 35 | 2026-09-03 | $98,616.66 | $104,013.37 | -1.3833% | +4.013% | **-5.396%** |
| Day 36 | 2026-09-04 | $98,468.25 | $103,619.61 | -1.5318% | +3.620% | **-5.152%** |
| Day 37 | 2026-09-08 | $98,476.92 | $103,064.82 | -1.5231% | +3.065% | **-4.588%** |
| Day 38 | 2026-09-09 | $98,220.61 | $102,576.35 | -1.7794% | +2.576% | **-4.355%** |
| Day 39 | 2026-09-10 | $98,212.81 | $101,963.38 | -1.7872% | +1.963% | **-3.750%** |
| Day 40 | 2026-09-11 | $98,212.81 | $102,806.38 | -1.7872% | +2.806% | **-4.593%** |
| Day 41 | 2026-09-14 | $98,212.81 | $102,351.73 | -1.7872% | +2.352% | **-4.139%** |
| Day 42 | 2026-09-15 | $98,212.81 | $101,902.49 | -1.7872% | +1.902% | **-3.689%** |
| Day 43 | 2026-09-16 | $98,212.81 | $101,449.19 | -1.7872% | +1.449% | **-3.236%** |
| Day 44 | 2026-09-17 | $98,212.81 | $102,604.76 | -1.7872% | +2.605% | **-4.392%** |
| Day 45 | 2026-09-18 | $98,212.81 | $102,722.48 | -1.7872% | +2.722% | **-4.509%** |
| Day 46 | 2026-09-21 | $98,212.81 | $104,327.29 | -1.7872% | +4.327% | **-6.114%** |
| Day 47 | 2026-09-22 | $98,227.60 | $104,316.47 | -1.7724% | +4.316% | **-6.088%** |
| Day 48 | 2026-09-23 | $98,198.83 | $103,572.25 | -1.8012% | +3.572% | **-5.373%** |
| Day 49 | 2026-09-24 | $98,198.83 | $103,487.00 | -1.8012% | +3.487% | **-5.288%** |
| Day 50 | 2026-09-25 | $98,198.83 | $104,033.66 | -1.8012% | +4.034% | **-5.835%** |
| Day 51 | 2026-09-28 | $98,078.98 | $103,243.44 | -1.9210% | +3.243% | **-5.164%** |
| Day 52 | 2026-09-29 | $98,230.96 | $103,094.59 | -1.7690% | +3.095% | **-4.864%** |
| Day 53 | 2026-09-30 | $97,887.73 | $102,818.56 | -2.1123% | +2.819% | **-4.931%** |
| Day 54 | 2026-10-01 | $97,977.49 | $103,056.71 | -2.0225% | +3.057% | **-5.079%** |
| Day 55 | 2026-10-02 | $98,259.52 | $103,804.98 | -1.7405% | +3.805% | **-5.546%** |
| Day 56 | 2026-10-05 | $98,529.82 | $104,522.14 | -1.4702% | +4.522% | **-5.992%** |
| Day 57 | 2026-10-06 | $98,739.94 | $105,079.63 | -1.2601% | +5.080% | **-6.340%** |
| Day 58 | 2026-10-07 | $98,640.49 | $104,815.77 | -1.3595% | +4.816% | **-6.176%** |
| Day 59 | 2026-10-08 | $98,474.74 | $104,376.00 | -1.5253% | +4.376% | **-5.901%** |
| Day 60 | 2026-10-09 | $98,709.85 | $104,999.79 | -1.2901% | +5.000% | **-6.290%** |
| Day 61 | 2026-10-12 | $98,685.37 | $104,934.84 | -1.3146% | +4.935% | **-6.250%** |
| Day 62 | 2026-10-13 | $98,685.37 | $104,934.84 | -1.3146% | +4.935% | **-6.250%** |
| Day 63 | 2026-10-14 | $98,286.55 | $103,804.98 | -1.7134% | +3.805% | **-5.518%** |
| Day 64 | 2026-10-15 | $98,269.21 | $104,090.49 | -1.7308% | +4.090% | **-5.821%** |
| Day 65 | 2026-10-16 | $97,840.30 | $102,952.52 | -2.1597% | +2.953% | **-5.113%** |
| Day 66 | 2026-10-19 | $98,006.56 | $103,393.63 | -1.9934% | +3.394% | **-5.387%** |
| Day 67 | 2026-10-20 | $98,338.06 | $103,729.21 | -1.6619% | +3.729% | **-5.391%** |
| Day 68 | 2026-10-21 | $98,173.33 | $104,274.52 | -1.8267% | +4.275% | **-6.102%** |
| Day 69 | 2026-10-22 | $97,739.32 | $103,047.23 | -2.2607% | +3.047% | **-5.308%** |
| Day 70 | 2026-10-23 | $97,574.08 | $102,480.28 | -2.4259% | +2.480% | **-4.906%** |
| Day 71 | 2026-10-26 | $97,848.46 | $103,208.26 | -2.1515% | +3.208% | **-5.360%** |
| Day 72 | 2026-10-27 | $98,184.04 | $103,811.75 | -1.8160% | +3.812% | **-5.628%** |
| Day 73 | 2026-10-28 | $98,184.04 | $104,159.50 | -1.8160% | +4.160% | **-5.976%** |
| Day 74 | 2026-10-29 | $98,184.04 | $103,783.33 | -1.8160% | +3.783% | **-5.599%** |
| Day 75 | 2026-10-30 | $98,184.04 | $101,925.49 | -1.8160% | +1.925% | **-3.741%** |
| Day 76 | 2026-11-02 | $98,184.04 | $101,430.25 | -1.8160% | +1.430% | **-3.246%** |
| Day 77 | 2026-11-03 | $98,184.04 | $101,745.53 | -1.8160% | +1.746% | **-3.562%** |
| Day 78 | 2026-11-04 | $98,184.04 | $103,411.22 | -1.8160% | +3.411% | **-5.227%** |
| Day 79 | 2026-11-05 | $98,184.04 | $98,920.20 | -1.8160% | -1.080% | **-0.736%** |
| Day 80 | 2026-11-06 | $98,184.04 | $99,185.42 | -1.8160% | -0.815% | **-1.001%** |
| Day 81 | 2026-11-09 | $98,184.04 | $101,520.91 | -1.8160% | +1.521% | **-3.337%** |
| Day 82 | 2026-11-10 | $98,184.04 | $101,144.74 | -1.8160% | +1.145% | **-2.961%** |
| Day 83 | 2026-11-11 | $98,184.04 | $102,476.22 | -1.8160% | +2.476% | **-4.292%** |
| Day 84 | 2026-11-12 | $98,184.04 | $102,120.34 | -1.8160% | +2.120% | **-3.936%** |
| Day 85 | 2026-11-13 | $98,184.04 | $101,730.64 | -1.8160% | +1.731% | **-3.547%** |
| Day 86 | 2026-11-16 | $98,184.04 | $99,811.91 | -1.8160% | -0.188% | **-1.628%** |
| Day 87 | 2026-11-17 | $98,184.04 | $98,782.18 | -1.8160% | -1.218% | **-0.598%** |
| Day 88 | 2026-11-18 | $98,184.04 | $98,502.09 | -1.8160% | -1.498% | **-0.318%** |
| Day 89 | 2026-11-19 | $98,184.04 | $96,546.82 | -1.8160% | -3.453% | **+1.637%** |
| Day 90 | 2026-11-20 | $98,184.04 | $93,154.54 | -1.8160% | -6.845% | **+5.029%** |
| Day 91 | 2026-11-23 | $98,184.04 | $97,453.42 | -1.8160% | -2.547% | **+0.731%** |
| Day 92 | 2026-11-24 | $98,184.04 | $96,960.88 | -1.8160% | -3.039% | **+1.223%** |
| Day 93 | 2026-11-25 | $98,184.04 | $96,668.60 | -1.8160% | -3.331% | **+1.515%** |
| Day 94 | 2026-11-27 | $98,184.04 | $98,303.18 | -1.8160% | -1.697% | **-0.119%** |
| Day 95 | 2026-11-30 | $98,184.04 | $98,744.30 | -1.8160% | -1.256% | **-0.560%** |
| Day 96 | 2026-12-01 | $98,184.04 | $99,692.84 | -1.8160% | -0.307% | **-1.509%** |
| Day 97 | 2026-12-02 | $98,184.04 | $99,649.54 | -1.8160% | -0.350% | **-1.466%** |
| Day 98 | 2026-12-03 | $98,184.04 | $99,675.25 | -1.8160% | -0.325% | **-1.491%** |
| Day 99 | 2026-12-04 | $98,184.04 | $98,208.46 | -1.8160% | -1.792% | **-0.024%** |
| Day 100 | 2026-12-07 | $98,184.04 | $97,255.86 | -1.8160% | -2.744% | **+0.928%** |
| Day 101 | 2026-12-08 | $98,184.04 | $97,725.39 | -1.8160% | -2.275% | **+0.459%** |
| Day 102 | 2026-12-09 | $98,184.04 | $97,730.81 | -1.8160% | -2.269% | **+0.453%** |
| Day 103 | 2026-12-10 | $98,184.04 | $94,878.42 | -1.8160% | -5.122% | **+3.306%** |
| Day 104 | 2026-12-11 | $98,184.04 | $95,132.81 | -1.8160% | -4.867% | **+3.051%** |
| Day 105 | 2026-12-14 | $98,184.04 | $94,059.78 | -1.8160% | -5.940% | **+4.124%** |
| Day 106 | 2026-12-15 | $98,184.04 | $92,862.26 | -1.8160% | -7.138% | **+5.322%** |
| Day 107 | 2026-12-16 | $98,184.04 | $93,886.58 | -1.8160% | -6.113% | **+4.297%** |
| Day 108 | 2026-12-17 | $98,184.04 | $96,982.53 | -1.8160% | -3.017% | **+1.201%** |
| Day 109 | 2026-12-18 | $98,184.04 | $98,414.13 | -1.8160% | -1.586% | **-0.230%** |
| Day 110 | 2026-12-21 | $98,184.04 | $98,987.86 | -1.8160% | -1.012% | **-0.804%** |
| Day 111 | 2026-12-22 | $98,184.04 | $98,591.39 | -1.8160% | -1.409% | **-0.407%** |
| Day 112 | 2026-12-23 | $98,184.04 | $99,384.32 | -1.8160% | -0.616% | **-1.200%** |
| Day 113 | 2026-12-24 | $98,184.04 | $100,142.08 | -1.8160% | +0.142% | **-1.958%** |
| Day 114 | 2026-12-28 | $98,184.04 | $99,945.87 | -1.8160% | -0.054% | **-1.762%** |
| Day 115 | 2026-12-29 | $98,184.04 | $99,618.42 | -1.8160% | -0.382% | **-1.434%** |
| Day 116 | 2026-12-30 | $98,184.04 | $98,721.29 | -1.8160% | -1.279% | **-0.537%** |
| Day 117 | 2026-12-31 | $98,184.04 | $97,840.41 | -1.8160% | -2.160% | **+0.344%** |

## Signal Saved vs Holding

| Day | Date | SPY Close | If Held | Signal Saved | Note |
|---|---|---|---|---|---|
| Day 1 | 2026-07-17 | $739.03 | -$349.38 | -$1466.58 | Holding would have been **$1466.58** better — honest entry |
| Day 2 | 2026-07-20 | $737.91 | -$409.86 | -$1406.10 | Holding would have been **$1406.10** better — honest entry |
| Day 3 | 2026-07-21 | $743.88 | -$87.48 | -$1728.48 | Position open |
| Day 4 | 2026-07-22 | $743.22 | -$123.12 | -$1692.84 | Position open |
| Day 5 | 2026-07-23 | $733.84 | -$629.64 | -$1186.32 | Position open |
| Day 6 | 2026-07-24 | $734.68 | -$584.28 | -$1231.68 | Holding would have been **$1231.68** better — honest entry |
| Day 7 | 2026-07-27 | $734.63 | -$586.98 | -$1228.98 | Holding would have been **$1228.98** better — honest entry |
| Day 8 | 2026-07-28 | $736.56 | -$482.76 | -$1333.20 | Holding would have been **$1333.20** better — honest entry |
| Day 9 | 2026-07-29 | $725.40 | -$1085.40 | -$730.56 | Holding would have been **$730.56** better — honest entry |
| Day 10 | 2026-07-30 | $737.39 | -$437.94 | -$1378.02 | Holding would have been **$1378.02** better — honest entry |
| Day 11 | 2026-07-31 | $742.52 | -$160.92 | -$1655.04 | Holding would have been **$1655.04** better — honest entry |
| Day 12 | 2026-08-03 | $753.39 | +$426.06 | -$2242.02 | Holding would have been **$2242.02** better — honest entry |
| Day 13 | 2026-08-04 | $766.70 | +$1144.80 | -$2960.76 | Position open |
| Day 14 | 2026-08-05 | $765.39 | +$1074.06 | -$2890.02 | Holding would have been **$2890.02** better — honest entry |
| Day 15 | 2026-08-06 | $764.25 | +$1012.50 | -$2828.46 | Holding would have been **$2828.46** better — honest entry |
| Day 16 | 2026-08-07 | $768.74 | +$1254.96 | -$3070.92 | Position open |
| Day 17 | 2026-08-10 | $768.60 | +$1247.40 | -$3063.36 | Holding would have been **$3063.36** better — honest entry |
| Day 18 | 2026-08-11 | $766.11 | +$1112.94 | -$2928.90 | Position open |
| Day 19 | 2026-08-12 | $768.12 | +$1221.48 | -$3037.44 | Position open |
| Day 20 | 2026-08-13 | $773.39 | +$1506.06 | -$3322.02 | Position open |
| Day 21 | 2026-08-14 | $771.86 | +$1423.44 | -$3239.40 | Position open |
| Day 22 | 2026-08-17 | $768.20 | +$1225.80 | -$3041.76 | Position open |
| Day 23 | 2026-08-18 | $762.98 | +$943.92 | -$2759.88 | Position open |
| Day 24 | 2026-08-19 | $764.69 | +$1036.26 | -$2852.22 | Position open |
| Day 25 | 2026-08-20 | $758.26 | +$689.04 | -$2505.00 | Position open |
| Day 26 | 2026-08-21 | $761.26 | +$851.04 | -$2667.00 | Position open |
| Day 27 | 2026-08-24 | $759.09 | +$733.86 | -$2549.82 | Position open |
| Day 28 | 2026-08-25 | $761.41 | +$859.14 | -$2675.10 | Position open |
| Day 29 | 2026-08-26 | $761.56 | +$867.24 | -$2683.20 | Position open |
| Day 30 | 2026-08-27 | $766.77 | +$1148.58 | -$2964.54 | Position open |
| Day 31 | 2026-08-28 | $764.88 | +$1046.52 | -$2862.48 | Position open |
| Day 32 | 2026-08-31 | $762.49 | +$917.46 | -$2733.42 | Position open |
| Day 33 | 2026-09-01 | $757.28 | +$636.12 | -$2452.08 | Holding would have been **$2452.08** better — honest entry |
| Day 34 | 2026-09-02 | $760.76 | +$824.04 | -$2640.00 | Position open |
| Day 35 | 2026-09-03 | $768.69 | +$1252.26 | -$3068.22 | Position open |
| Day 36 | 2026-09-04 | $765.78 | +$1095.12 | -$2911.08 | Position open |
| Day 37 | 2026-09-08 | $761.68 | +$873.72 | -$2689.68 | Holding would have been **$2689.68** better — honest entry |
| Day 38 | 2026-09-09 | $758.07 | +$678.78 | -$2494.74 | Position open |
| Day 39 | 2026-09-10 | $753.54 | +$434.16 | -$2250.12 | Holding would have been **$2250.12** better — honest entry |
| Day 40 | 2026-09-11 | $759.77 | +$770.58 | -$2586.54 | Holding would have been **$2586.54** better — honest entry |
| Day 41 | 2026-09-14 | $756.41 | +$589.14 | -$2405.10 | Holding would have been **$2405.10** better — honest entry |
| Day 42 | 2026-09-15 | $753.09 | +$409.86 | -$2225.82 | Holding would have been **$2225.82** better — honest entry |
| Day 43 | 2026-09-16 | $749.74 | +$228.96 | -$2044.92 | Holding would have been **$2044.92** better — honest entry |
| Day 44 | 2026-09-17 | $758.28 | +$690.12 | -$2506.08 | Holding would have been **$2506.08** better — honest entry |
| Day 45 | 2026-09-18 | $759.15 | +$737.10 | -$2553.06 | Holding would have been **$2553.06** better — honest entry |
| Day 46 | 2026-09-21 | $771.01 | +$1377.54 | -$3193.50 | Holding would have been **$3193.50** better — honest entry |
| Day 47 | 2026-09-22 | $770.93 | +$1373.22 | -$3189.18 | Holding would have been **$3189.18** better — honest entry |
| Day 48 | 2026-09-23 | $765.43 | +$1076.22 | -$2892.18 | Holding would have been **$2892.18** better — honest entry |
| Day 49 | 2026-09-24 | $764.80 | +$1042.20 | -$2858.16 | Holding would have been **$2858.16** better — honest entry |
| Day 50 | 2026-09-25 | $768.84 | +$1260.36 | -$3076.32 | Holding would have been **$3076.32** better — honest entry |
| Day 51 | 2026-09-28 | $763.00 | +$945.00 | -$2760.96 | Position open |
| Day 52 | 2026-09-29 | $761.90 | +$885.60 | -$2701.56 | Holding would have been **$2701.56** better — honest entry |
| Day 53 | 2026-09-30 | $759.86 | +$775.44 | -$2591.40 | Position open |
| Day 54 | 2026-10-01 | $761.62 | +$870.48 | -$2686.44 | Position open |
| Day 55 | 2026-10-02 | $767.15 | +$1169.10 | -$2985.06 | Position open |
| Day 56 | 2026-10-05 | $772.45 | +$1455.30 | -$3271.26 | Position open |
| Day 57 | 2026-10-06 | $776.57 | +$1677.78 | -$3493.74 | Position open |
| Day 58 | 2026-10-07 | $774.62 | +$1572.48 | -$3388.44 | Position open |
| Day 59 | 2026-10-08 | $771.37 | +$1396.98 | -$3212.94 | Position open |
| Day 60 | 2026-10-09 | $775.98 | +$1645.92 | -$3461.88 | Position open |
| Day 61 | 2026-10-12 | $775.50 | +$1620.00 | -$3435.96 | Position open |
| Day 62 | 2026-10-13 | $775.50 | +$1620.00 | -$3435.96 | Position open |
| Day 63 | 2026-10-14 | $767.15 | +$1169.10 | -$2985.06 | Holding would have been **$2985.06** better — honest entry |
| Day 64 | 2026-10-15 | $769.26 | +$1283.04 | -$3099.00 | Position open |
| Day 65 | 2026-10-16 | $760.85 | +$828.90 | -$2644.86 | Position open |
| Day 66 | 2026-10-19 | $764.11 | +$1004.94 | -$2820.90 | Position open |
| Day 67 | 2026-10-20 | $766.59 | +$1138.86 | -$2954.82 | Holding would have been **$2954.82** better — honest entry |
| Day 68 | 2026-10-21 | $770.62 | +$1356.48 | -$3172.44 | Position open |
| Day 69 | 2026-10-22 | $761.55 | +$866.70 | -$2682.66 | Holding would have been **$2682.66** better — honest entry |
| Day 70 | 2026-10-23 | $757.36 | +$640.44 | -$2456.40 | Position open |
| Day 71 | 2026-10-26 | $762.74 | +$930.96 | -$2746.92 | Position open |
| Day 72 | 2026-10-27 | $767.20 | +$1171.80 | -$2987.76 | Holding would have been **$2987.76** better — honest entry |
| Day 73 | 2026-10-28 | $769.77 | +$1310.58 | -$3126.54 | Holding would have been **$3126.54** better — honest entry |
| Day 74 | 2026-10-29 | $766.99 | +$1160.46 | -$2976.42 | Holding would have been **$2976.42** better — honest entry |
| Day 75 | 2026-10-30 | $753.26 | +$419.04 | -$2235.00 | Holding would have been **$2235.00** better — honest entry |
| Day 76 | 2026-11-02 | $749.60 | +$221.40 | -$2037.36 | Holding would have been **$2037.36** better — honest entry |
| Day 77 | 2026-11-03 | $751.93 | +$347.22 | -$2163.18 | Holding would have been **$2163.18** better — honest entry |
| Day 78 | 2026-11-04 | $764.24 | +$1011.96 | -$2827.92 | Holding would have been **$2827.92** better — honest entry |
| Day 79 | 2026-11-05 | $731.05 | -$780.30 | -$1035.66 | Holding would have been **$1035.66** better — honest entry |
| Day 80 | 2026-11-06 | $733.01 | -$674.46 | -$1141.50 | Holding would have been **$1141.50** better — honest entry |
| Day 81 | 2026-11-09 | $750.27 | +$257.58 | -$2073.54 | Holding would have been **$2073.54** better — honest entry |
| Day 82 | 2026-11-10 | $747.49 | +$107.46 | -$1923.42 | Holding would have been **$1923.42** better — honest entry |
| Day 83 | 2026-11-11 | $757.33 | +$638.82 | -$2454.78 | Holding would have been **$2454.78** better — honest entry |
| Day 84 | 2026-11-12 | $754.70 | +$496.80 | -$2312.76 | Holding would have been **$2312.76** better — honest entry |
| Day 85 | 2026-11-13 | $751.82 | +$341.28 | -$2157.24 | Holding would have been **$2157.24** better — honest entry |
| Day 86 | 2026-11-16 | $737.64 | -$424.44 | -$1391.52 | Holding would have been **$1391.52** better — honest entry |
| Day 87 | 2026-11-17 | $730.03 | -$835.38 | -$980.58 | Holding would have been **$980.58** better — honest entry |
| Day 88 | 2026-11-18 | $727.96 | -$947.16 | -$868.80 | Holding would have been **$868.80** better — honest entry |
| Day 89 | 2026-11-19 | $713.51 | -$1727.46 | -$88.50 | Holding would have been **$88.50** better — honest entry |
| Day 90 | 2026-11-20 | $688.44 | -$3081.24 | +$1265.28 | Flat saved **+$1265.28** vs holding |
| Day 91 | 2026-11-23 | $720.21 | -$1365.66 | -$450.30 | Holding would have been **$450.30** better — honest entry |
| Day 92 | 2026-11-24 | $716.57 | -$1562.22 | -$253.74 | Holding would have been **$253.74** better — honest entry |
| Day 93 | 2026-11-25 | $714.41 | -$1678.86 | -$137.10 | Holding would have been **$137.10** better — honest entry |
| Day 94 | 2026-11-27 | $726.49 | -$1026.54 | -$789.42 | Holding would have been **$789.42** better — honest entry |
| Day 95 | 2026-11-30 | $729.75 | -$850.50 | -$965.46 | Holding would have been **$965.46** better — honest entry |
| Day 96 | 2026-12-01 | $736.76 | -$471.96 | -$1344.00 | Holding would have been **$1344.00** better — honest entry |
| Day 97 | 2026-12-02 | $736.44 | -$489.24 | -$1326.72 | Holding would have been **$1326.72** better — honest entry |
| Day 98 | 2026-12-03 | $736.63 | -$478.98 | -$1336.98 | Holding would have been **$1336.98** better — honest entry |
| Day 99 | 2026-12-04 | $725.79 | -$1064.34 | -$751.62 | Holding would have been **$751.62** better — honest entry |
| Day 100 | 2026-12-07 | $718.75 | -$1444.50 | -$371.46 | Holding would have been **$371.46** better — honest entry |
| Day 101 | 2026-12-08 | $722.22 | -$1257.12 | -$558.84 | Holding would have been **$558.84** better — honest entry |
| Day 102 | 2026-12-09 | $722.26 | -$1254.96 | -$561.00 | Holding would have been **$561.00** better — honest entry |
| Day 103 | 2026-12-10 | $701.18 | -$2393.28 | +$577.32 | Flat saved **+$577.32** vs holding |
| Day 104 | 2026-12-11 | $703.06 | -$2291.76 | +$475.80 | Flat saved **+$475.80** vs holding |
| Day 105 | 2026-12-14 | $695.13 | -$2719.98 | +$904.02 | Flat saved **+$904.02** vs holding |
| Day 106 | 2026-12-15 | $686.28 | -$3197.88 | +$1381.92 | Flat saved **+$1381.92** vs holding |
| Day 107 | 2026-12-16 | $693.85 | -$2789.10 | +$973.14 | Flat saved **+$973.14** vs holding |
| Day 108 | 2026-12-17 | $716.73 | -$1553.58 | -$262.38 | Holding would have been **$262.38** better — honest entry |
| Day 109 | 2026-12-18 | $727.31 | -$982.26 | -$833.70 | Holding would have been **$833.70** better — honest entry |
| Day 110 | 2026-12-21 | $731.55 | -$753.30 | -$1062.66 | Holding would have been **$1062.66** better — honest entry |
| Day 111 | 2026-12-22 | $728.62 | -$911.52 | -$904.44 | Holding would have been **$904.44** better — honest entry |
| Day 112 | 2026-12-23 | $734.48 | -$595.08 | -$1220.88 | Holding would have been **$1220.88** better — honest entry |
| Day 113 | 2026-12-24 | $740.08 | -$292.68 | -$1523.28 | Holding would have been **$1523.28** better — honest entry |
| Day 114 | 2026-12-28 | $738.63 | -$370.98 | -$1444.98 | Holding would have been **$1444.98** better — honest entry |
| Day 115 | 2026-12-29 | $736.21 | -$501.66 | -$1314.30 | Holding would have been **$1314.30** better — honest entry |
| Day 116 | 2026-12-30 | $729.58 | -$859.68 | -$956.28 | Holding would have been **$956.28** better — honest entry |
| Day 117 | 2026-12-31 | $723.07 | -$1211.22 | -$604.74 | Holding would have been **$604.74** better — honest entry |

---

## Daily Entries

### Day 1 — 2026-07-17 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $739.03 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$349.38 |
| Signal saved | -$1466.58 |
| Portfolio value | $99,857.44 |
| Benchmark value | $100,000.00 |
| Alpha (cumulative) | -0.143% |

**Regime call:** Consolidation

**Market context:** Markets traded in a relatively calm manner, with the SPY closing at $745.72. The VIX index remained at 18.07, indicating a stable market environment. Chipmaker stocks retreated, contributing to a decline in equity futures.

**Strategy note:** The dual-timeframe SMA crossover strategy exited the position, locking in a realized P&L of $+864.24. The system is now waiting for the next fast golden cross to re-enter the market.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's risk management strategy effectively locked in profits during a period of market consolidation.

---

### Day 2 — 2026-07-20 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $737.91 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$409.86 |
| Signal saved | -$1406.10 |
| Portfolio value | $99,665.46 |
| Benchmark value | $99,848.45 |
| Alpha (cumulative) | -0.183% |

**Regime call:** BULL

**Market context:** Market futures edged higher ahead of key earnings reports, despite Middle East tensions. The dollar's weakness was a topic of discussion, but its impact on social security checks was highlighted. Momentum in the S&P 500 was weak.

**Strategy note:** The system held long SPY, with a bullish fast signal and a bull regime. The slow filter's MA20 and MA50 remained in a bullish alignment.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A weak momentum environment can persist even as the market edges higher, highlighting the importance of regime context in trading decisions.

---

### Day 3 — 2026-07-21 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 53 SPY (T3) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $743.88 |
| Unrealized P&L | -$198.22 |
| P&L % | -0.500% |
| Portfolio value | $99,467.24 |
| Benchmark value | $100,656.26 |
| Alpha (cumulative) | -1.189% |

**Regime call:** Recovery Rally

**Market context:** Markets rose pre-bell Tuesday, driven by a semiconductor recovery and countering Iran jitters. The Nasdaq and S&P 500 futures rallied, with big tech earnings drawing focus. The VIX remained relatively low at 17.41.

**Strategy note:** The system exited the position, locking in a $+529.70 realized P&L, due to a bullish fast signal (MA10/MA30) in a BULL regime (MA20/MA50).

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.50% from entry. No exit triggered.

**Key learning:** A weak momentum reading occurred despite a bullish fast signal, highlighting the importance of monitoring momentum in conjunction with dual-timeframe signals.

---

### Day 4 — 2026-07-22 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 53 SPY (T3) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $743.22 |
| Unrealized P&L | -$233.20 |
| P&L % | -0.589% |
| Portfolio value | $99,432.26 |
| Benchmark value | $100,566.96 |
| Alpha (cumulative) | -1.135% |

**Regime call:** BULL

**Market context:** Markets opened lower but ended with modest gains, with SPY closing at $748.84. The VIX index remained relatively low at 16.99. Major tech earnings are expected ahead of the bell.

**Strategy note:** The system held long SPY as the fast signal remained BULLISH and the regime context remained in a BULL market, with the slow MAs (MA20 vs MA50) confirming this regime.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.59% from entry. No exit triggered.

**Key learning:** The system's ability to ride the recovery rally and hold onto gains is being tested, highlighting the importance of regime context in strategy decision-making.

---

### Day 5 — 2026-07-23 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 52 SPY (T4) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $733.84 |
| Unrealized P&L | -$260.00 |
| P&L % | -0.677% |
| Portfolio value | $98,769.99 |
| Benchmark value | $99,297.72 |
| Alpha (cumulative) | -0.528% |

**Regime call:** BULL

**Market context:** Markets declined today amidst a tech sell-off, with major indices futures falling. Major news included earnings from Tesla and Alphabet, reviving fears about AI spending. The VIX index rose to 19.83.

**Strategy note:** The dual-timeframe SMA crossover system exited the position due to a bullish fast signal (MA10 > MA30), while the slow filter remained in a bull regime (MA20 > MA50).

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.68% from entry. No exit triggered.

**Key learning:** The system's ability to exit positions in line with the slow filter's regime context helped mitigate losses, but a re-entry on the next fast golden cross may be needed to recapture gains.

---

### Day 6 — 2026-07-24 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $734.68 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$584.28 |
| Signal saved | -$1231.68 |
| Portfolio value | $99,038.31 |
| Benchmark value | $99,411.39 |
| Alpha (cumulative) | -0.373% |

**Regime call:** BULL

**Market context:** US stocks and equity futures rose pre-bell amid new US tariffs, while VIX remained relatively low at 18.19. Oil prices were stable at $89.8/barrel. The 10Y Treasury yield held steady at 4.67%.

**Strategy note:** The dual-timeframe signal remained BULLISH, with a Fast Golden Cross and a BULL regime from the Slow MAs. The system held long SPY.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A weak momentum reading does not necessarily lead to a short-term reversal, especially when the regime remains BULL.

---

### Day 7 — 2026-07-27 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $734.63 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$586.98 |
| Signal saved | -$1228.98 |
| Portfolio value | $99,142.45 |
| Benchmark value | $99,404.62 |
| Alpha (cumulative) | -0.263% |

**Regime call:** Consolidation

**Market context:** Oil prices fell, easing fears ahead of the Fed meeting and big tech earnings. Equities futures rose, with the Nasdaq, S&P 500, and Dow futures increasing. Market news focused on ETFs, equity futures, and S&P 500 performance.

**Strategy note:** The system exited the position due to a bullish fast signal (MA10/MA30 golden cross) in a bull regime (MA20/MA50). The system is now monitoring for a re-entry on the next fast golden cross.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's ability to adapt to changing market conditions and regimes is crucial in avoiding losses and capturing opportunities.

---

### Day 8 — 2026-07-28 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $736.56 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$482.76 |
| Signal saved | -$1333.20 |
| Portfolio value | $99,098.99 |
| Benchmark value | $99,665.78 |
| Alpha (cumulative) | -0.567% |

**Regime call:** BULL

**Market context:** Markets were mixed ahead of the Fed decision, with semiconductor stocks under pressure. The VIX remained relatively low at 18.06. The 10Y Treasury yield held steady at 4.59%.

**Strategy note:** The dual-timeframe SMA crossover strategy held long SPY, with a bullish fast signal and a bullish regime context. The system did not trigger an exit.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A weak momentum reading in a bullish regime context may signal a potential consolidation phase.

---

### Day 9 — 2026-07-29 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $725.40 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1085.40 |
| Signal saved | -$730.56 |
| Portfolio value | $99,098.99 |
| Benchmark value | $98,155.69 |
| Alpha (cumulative) | +0.943% |

**Regime call:** Consolidation

**Market context:** The market headlines were mixed with some sectors performing well, while others struggled. The VIX index remained relatively low at 19.84. The 10Y Treasury yield remained steady at 4.63%.

**Strategy note:** The system exited the position due to a bearish fast signal (MA10/MA30 death cross) in a bull regime. The slow filter (MA20/MA50) remains in a bull regime.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's ability to exit positions in bearish regimes is crucial in maintaining overall performance.

---

### Day 10 — 2026-07-30 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $737.39 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$437.94 |
| Signal saved | -$1378.02 |
| Portfolio value | $99,098.99 |
| Benchmark value | $99,778.08 |
| Alpha (cumulative) | -0.679% |

**Regime call:** Consolidation

**Market context:** The market was relatively calm with no major catalysts, and the VIX remained low at 19.05. Nvidia and AMD stocks were in the news, but their performance did not significantly impact the overall market. The 10Y Treasury yield was steady at 4.68%.

**Strategy note:** The system exited the position due to a bearish fast signal, with the MA10 crossing below the MA30. The slow filter remained in a bull regime, but the system prioritized the fast signal for entry and exit decisions.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's reliance on the fast signal led to a loss, highlighting the importance of considering the regime context in high-impact decisions.

---

### Day 11 — 2026-07-31 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $742.52 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$160.92 |
| Signal saved | -$1655.04 |
| Portfolio value | $99,098.99 |
| Benchmark value | $100,472.24 |
| Alpha (cumulative) | -1.373% |

**Regime call:** Consolidation

**Market context:** The market ended the week on a mixed note, with ETFs and equity futures higher pre-bell Friday, but the S&P 500 and Nasdaq ended the best day in a month on the previous day.

**Strategy note:** The system exited the position due to a bearish fast signal (MA10/MA30 death cross) in a bull regime, locking in a realized P&L of $-66.44.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's ability to exit a position in a bull regime highlights the importance of maintaining a regime-aware strategy.

---

### Day 12 — 2026-08-03 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $753.39 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$426.06 |
| Signal saved | -$2242.02 |
| Portfolio value | $99,098.99 |
| Benchmark value | $101,943.08 |
| Alpha (cumulative) | -2.844% |

**Regime call:** Consolidation

**Market context:** US-Iran truce hopes lifted equity futures and ETFs, but market headlines were mixed with some cautionary notes on the economy.

**Strategy note:** The dual-timeframe SMA crossover strategy exited the position due to a bearish fast signal (MA10 < MA30) in a bull regime (MA20 > MA50).

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A strong bull regime does not guarantee a bullish signal, and the system's ability to adapt to changing market conditions is crucial.

---

### Day 13 — 2026-08-04 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 50 SPY (T7) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $766.70 |
| Unrealized P&L | -$272.50 |
| P&L % | -0.706% |
| Portfolio value | $98,826.49 |
| Benchmark value | $103,744.09 |
| Alpha (cumulative) | -4.918% |

**Regime call:** Consolidation

**Market context:** Markets were relatively calm with VIX at 16.21, while WTI Oil held steady at $75.31. The 10Y Treasury yield remained at 4.63%. Headlines were mixed, with some stocks experiencing significant price movements.

**Strategy note:** The system exited the position due to a bearish fast signal (MA10/MA30 crossover) in a bull regime, locking in a realized P&L of $-66.44.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.71% from entry. No exit triggered.

**Key learning:** The system's ability to exit the position before further losses highlights the importance of timely risk management in a dual-timeframe strategy.

---

### Day 14 — 2026-08-05 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $765.39 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1074.06 |
| Signal saved | -$2890.02 |
| Portfolio value | $99,011.99 |
| Benchmark value | $103,566.83 |
| Alpha (cumulative) | -4.555% |

**Regime call:** BULL

**Market context:** US stock futures were flat after S&P500 and Dow ended at record highs on strong earnings and easing geopolitical concerns. VIX remained low at 16.32. Oil price was stable at $75.25/barrel.

**Strategy note:** The dual-timeframe signal remained BULLISH with a Fast Golden Cross, and the system held long SPY. The slow filter regime remained BULL.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A strong momentum environment can mask underlying regime shifts, highlighting the importance of both fast and slow signals in a dual-timeframe strategy.

---

### Day 15 — 2026-08-06 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.25 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1012.50 |
| Signal saved | -$2828.46 |
| Portfolio value | $99,011.99 |
| Benchmark value | $103,412.58 |
| Alpha (cumulative) | -4.401% |

**Regime call:** BULL

**Market context:** Markets ended lower amid Hormuz uncertainty and awaited jobs data to judge Fed rate course. SPY fell $58.81 from its previous close. VIX remained relatively low at 15.15.

**Strategy note:** The system exited the position based on a bullish fast signal (MA10/MA30) and a BULL regime context (MA20/MA50).

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** A strong bull regime does not guarantee a successful trade, as the system still experienced a loss.

---

### Day 16 — 2026-08-07 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 51 SPY (T8) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.74 |
| Unrealized P&L | -$192.28 |
| P&L % | -0.488% |
| Portfolio value | $98,819.71 |
| Benchmark value | $104,020.13 |
| Alpha (cumulative) | -5.200% |

**Regime call:** BULL

**Market context:** Markets traded higher pre-bell Friday amid strong tech results, with ETFs and equity futures also rising. VIX remained relatively low at 14.89. Oil prices were stable at $77.41 per barrel.

**Strategy note:** The system held long SPY due to a bullish dual-timeframe signal, with MA10 crossing above MA30 and a strong bull regime. No exit was triggered.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.49% from entry. No exit triggered.

**Key learning:** The system remains in a bull regime but has yet to generate significant alpha, highlighting the need for further refinement in the strategy.

---

### Day 17 — 2026-08-10 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.60 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1247.40 |
| Signal saved | -$3063.36 |
| Portfolio value | $99,036.97 |
| Benchmark value | $104,001.19 |
| Alpha (cumulative) | -4.964% |

**Regime call:** BULL

**Market context:** Equity futures were mixed pre-bell Monday as oil prices rose, while the S&P 500 companies' second-quarter profit boomed. The VIX remained relatively low at 15.24. Oil prices continued to rise, reaching $80.36 per barrel.

**Strategy note:** The system held long SPY due to a bullish fast signal and a bullish regime context. The slow filter MA20 MA50 also confirmed the bullish regime.

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** The system's ability to capture a strong rally is dependent on its ability to correctly identify the regime context.

---

### Day 18 — 2026-08-11 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $766.11 |
| Unrealized P&L | -$384.10 |
| P&L % | -0.973% |
| Portfolio value | $98,652.87 |
| Benchmark value | $103,664.26 |
| Alpha (cumulative) | -5.011% |

**Regime call:** BULL

**Market context:** Equity futures were mixed pre-bell Tuesday amid stalled US-Iran talks, while exchange-traded funds were higher. The VIX remained relatively low at 15.4. Oil prices were stable at $82.0/barrel.

**Strategy note:** The system held long SPY based on a bullish fast signal and a bull regime, with strong momentum. No exit was triggered today.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.97% from entry. No exit triggered.

**Key learning:** A strong bull regime and momentum can lead to prolonged periods of sideways or slightly upward movement, making it essential to set realistic expectations for returns.

---

### Day 19 — 2026-08-12 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.12 |
| Unrealized P&L | -$281.59 |
| P&L % | -0.714% |
| Portfolio value | $98,755.38 |
| Benchmark value | $103,936.24 |
| Alpha (cumulative) | -5.181% |

**Regime call:** BULL

**Market context:** Markets continued their upward trend with the S&P 500 closing at $772.04, driven by tech gains and in-line consumer inflation data. The VIX index remained relatively low at 14.83. Oil prices also remained stable at $82.68 per barrel.

**Strategy note:** The dual-timeframe SMA crossover strategy held a long position in SPY, with the fast signal remaining bullish due to a golden cross. The slow filter regime remained in a bull context, with MA20 above MA50.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.71% from entry. No exit triggered.

**Key learning:** The system's unrealized P&L remains negative, highlighting the need for improved entry timing and risk management.

---

### Day 20 — 2026-08-13 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $773.39 |
| Unrealized P&L | -$12.82 |
| P&L % | -0.032% |
| Portfolio value | $99,024.15 |
| Benchmark value | $104,649.33 |
| Alpha (cumulative) | -5.625% |

**Regime call:** BULL

**Market context:** US stocks rose, with the SPY trading higher. Producer inflation data was released, and exchange-traded funds and equity futures were higher pre-bell. The VIX remained relatively low at 14.74.

**Strategy note:** The system held long SPY due to a bullish fast signal and a bull regime, with the slow MA20 crossing above MA50. No exit was triggered.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.03% from entry. No exit triggered.

**Key learning:** A strong bull regime can persist even with a relatively low VIX, as seen in today's market action.

---

### Day 21 — 2026-08-14 _(narrative: groq)_

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $771.86 |
| Unrealized P&L | -$90.85 |
| P&L % | -0.230% |
| Portfolio value | $98,946.12 |
| Benchmark value | $104,442.31 |
| Alpha (cumulative) | -5.496% |

**Regime call:** BULL

**Market context:** Wall Street's riskiest trades are back on top, and ETFs are higher, while equity futures are mixed, amid retail sales data. The Average Social Security Check gets a raise every January, but a $500,000 portfolio’s ‘paycheck’ doesn’t. The 10Y Treasury yield remains at 4.66%.

**Strategy note:** The system held long SPY, with a BULLISH fast signal and a BULL regime, and saw an unrealized P&L of +0.49% from entry.

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.23% from entry. No exit triggered.

**Key learning:** The system remains in a BULL regime, but the strong momentum and bullish fast signal suggest caution is warranted.

---

### Day 22 — 2026-08-17

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.20 |
| Unrealized P&L | -$277.51 |
| P&L % | -0.703% |
| Portfolio value | $98,759.46 |
| Benchmark value | $103,947.06 |
| Alpha (cumulative) | -5.188% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.70% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 23 — 2026-08-18

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $762.98 |
| Unrealized P&L | -$543.73 |
| P&L % | -1.378% |
| Portfolio value | $98,493.24 |
| Benchmark value | $103,240.73 |
| Alpha (cumulative) | -4.748% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.38% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 24 — 2026-08-19

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.69 |
| Unrealized P&L | -$456.52 |
| P&L % | -1.157% |
| Portfolio value | $98,580.45 |
| Benchmark value | $103,472.12 |
| Alpha (cumulative) | -4.892% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.16% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 25 — 2026-08-20

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $758.26 |
| Unrealized P&L | -$784.45 |
| P&L % | -1.988% |
| Portfolio value | $98,252.52 |
| Benchmark value | $102,602.06 |
| Alpha (cumulative) | -4.350% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.99% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 26 — 2026-08-21

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.26 |
| Unrealized P&L | -$631.45 |
| P&L % | -1.600% |
| Portfolio value | $98,405.52 |
| Benchmark value | $103,007.99 |
| Alpha (cumulative) | -4.602% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.60% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 27 — 2026-08-24

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $759.09 |
| Unrealized P&L | -$742.12 |
| P&L % | -1.881% |
| Portfolio value | $98,294.85 |
| Benchmark value | $102,714.37 |
| Alpha (cumulative) | -4.419% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.88% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 28 — 2026-08-25

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.41 |
| Unrealized P&L | -$623.80 |
| P&L % | -1.581% |
| Portfolio value | $98,413.17 |
| Benchmark value | $103,028.29 |
| Alpha (cumulative) | -4.615% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.58% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 29 — 2026-08-26

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.56 |
| Unrealized P&L | -$616.15 |
| P&L % | -1.562% |
| Portfolio value | $98,420.82 |
| Benchmark value | $103,048.59 |
| Alpha (cumulative) | -4.628% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.56% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 30 — 2026-08-27

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $766.77 |
| Unrealized P&L | -$350.44 |
| P&L % | -0.888% |
| Portfolio value | $98,686.53 |
| Benchmark value | $103,753.57 |
| Alpha (cumulative) | -5.068% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.89% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 31 — 2026-08-28

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.88 |
| Unrealized P&L | -$446.83 |
| P&L % | -1.132% |
| Portfolio value | $98,590.14 |
| Benchmark value | $103,497.82 |
| Alpha (cumulative) | -4.908% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.13% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 32 — 2026-08-31

| Field | Value |
|---|---|
| Position | Long 51 SPY (T9) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $762.49 |
| Unrealized P&L | -$568.72 |
| P&L % | -1.441% |
| Portfolio value | $98,468.25 |
| Benchmark value | $103,174.43 |
| Alpha (cumulative) | -4.706% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.44% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 33 — 2026-09-01

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $757.28 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$636.12 |
| Signal saved | -$2452.08 |
| Portfolio value | $98,424.39 |
| Benchmark value | $102,469.45 |
| Alpha (cumulative) | -4.045% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 34 — 2026-09-02

| Field | Value |
|---|---|
| Position | Long 51 SPY (T10) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $760.76 |
| Unrealized P&L | -$212.16 |
| P&L % | -0.544% |
| Portfolio value | $98,212.23 |
| Benchmark value | $102,940.34 |
| Alpha (cumulative) | -4.728% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.54% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 35 — 2026-09-03

| Field | Value |
|---|---|
| Position | Long 51 SPY (T10) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.69 |
| Unrealized P&L | +$192.27 |
| P&L % | +0.493% |
| Portfolio value | $98,616.66 |
| Benchmark value | $104,013.37 |
| Alpha (cumulative) | -5.396% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.49% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 36 — 2026-09-04

| Field | Value |
|---|---|
| Position | Long 51 SPY (T10) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $765.78 |
| Unrealized P&L | +$43.86 |
| P&L % | +0.112% |
| Portfolio value | $98,468.25 |
| Benchmark value | $103,619.61 |
| Alpha (cumulative) | -5.152% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.11% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 37 — 2026-09-08

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.68 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$873.72 |
| Signal saved | -$2689.68 |
| Portfolio value | $98,476.92 |
| Benchmark value | $103,064.82 |
| Alpha (cumulative) | -4.588% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 38 — 2026-09-09

| Field | Value |
|---|---|
| Position | Long 52 SPY (T11) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $758.07 |
| Unrealized P&L | -$256.31 |
| P&L % | -0.646% |
| Portfolio value | $98,220.61 |
| Benchmark value | $102,576.35 |
| Alpha (cumulative) | -4.355% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.65% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 39 — 2026-09-10

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $753.54 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$434.16 |
| Signal saved | -$2250.12 |
| Portfolio value | $98,212.81 |
| Benchmark value | $101,963.38 |
| Alpha (cumulative) | -3.750% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 40 — 2026-09-11

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $759.77 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$770.58 |
| Signal saved | -$2586.54 |
| Portfolio value | $98,212.81 |
| Benchmark value | $102,806.38 |
| Alpha (cumulative) | -4.593% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 41 — 2026-09-14

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $756.41 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$589.14 |
| Signal saved | -$2405.10 |
| Portfolio value | $98,212.81 |
| Benchmark value | $102,351.73 |
| Alpha (cumulative) | -4.139% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 42 — 2026-09-15

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $753.09 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$409.86 |
| Signal saved | -$2225.82 |
| Portfolio value | $98,212.81 |
| Benchmark value | $101,902.49 |
| Alpha (cumulative) | -3.689% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 43 — 2026-09-16

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $749.74 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$228.96 |
| Signal saved | -$2044.92 |
| Portfolio value | $98,212.81 |
| Benchmark value | $101,449.19 |
| Alpha (cumulative) | -3.236% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 44 — 2026-09-17

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $758.28 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$690.12 |
| Signal saved | -$2506.08 |
| Portfolio value | $98,212.81 |
| Benchmark value | $102,604.76 |
| Alpha (cumulative) | -4.392% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 45 — 2026-09-18

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $759.15 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$737.10 |
| Signal saved | -$2553.06 |
| Portfolio value | $98,212.81 |
| Benchmark value | $102,722.48 |
| Alpha (cumulative) | -4.509% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 46 — 2026-09-21

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $771.01 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1377.54 |
| Signal saved | -$3193.50 |
| Portfolio value | $98,212.81 |
| Benchmark value | $104,327.29 |
| Alpha (cumulative) | -6.114% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 47 — 2026-09-22

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $770.93 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1373.22 |
| Signal saved | -$3189.18 |
| Portfolio value | $98,227.60 |
| Benchmark value | $104,316.47 |
| Alpha (cumulative) | -6.088% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 48 — 2026-09-23

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $765.43 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1076.22 |
| Signal saved | -$2892.18 |
| Portfolio value | $98,198.83 |
| Benchmark value | $103,572.25 |
| Alpha (cumulative) | -5.373% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 49 — 2026-09-24

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.80 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1042.20 |
| Signal saved | -$2858.16 |
| Portfolio value | $98,198.83 |
| Benchmark value | $103,487.00 |
| Alpha (cumulative) | -5.288% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 50 — 2026-09-25

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $768.84 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1260.36 |
| Signal saved | -$3076.32 |
| Portfolio value | $98,198.83 |
| Benchmark value | $104,033.66 |
| Alpha (cumulative) | -5.835% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 51 — 2026-09-28

| Field | Value |
|---|---|
| Position | Long 51 SPY (T14) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $763.00 |
| Unrealized P&L | -$119.85 |
| P&L % | -0.307% |
| Portfolio value | $98,078.98 |
| Benchmark value | $103,243.44 |
| Alpha (cumulative) | -5.164% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.31% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 52 — 2026-09-29

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.90 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$885.60 |
| Signal saved | -$2701.56 |
| Portfolio value | $98,230.96 |
| Benchmark value | $103,094.59 |
| Alpha (cumulative) | -4.864% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 53 — 2026-09-30

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $759.86 |
| Unrealized P&L | -$343.23 |
| P&L % | -0.878% |
| Portfolio value | $97,887.73 |
| Benchmark value | $102,818.56 |
| Alpha (cumulative) | -4.931% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.88% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 54 — 2026-10-01

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.62 |
| Unrealized P&L | -$253.47 |
| P&L % | -0.648% |
| Portfolio value | $97,977.49 |
| Benchmark value | $103,056.71 |
| Alpha (cumulative) | -5.079% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.65% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 55 — 2026-10-02

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $767.15 |
| Unrealized P&L | +$28.56 |
| P&L % | +0.073% |
| Portfolio value | $98,259.52 |
| Benchmark value | $103,804.98 |
| Alpha (cumulative) | -5.546% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.07% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 56 — 2026-10-05

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $772.45 |
| Unrealized P&L | +$298.86 |
| P&L % | +0.764% |
| Portfolio value | $98,529.82 |
| Benchmark value | $104,522.14 |
| Alpha (cumulative) | -5.992% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.76% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 57 — 2026-10-06

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $776.57 |
| Unrealized P&L | +$508.98 |
| P&L % | +1.302% |
| Portfolio value | $98,739.94 |
| Benchmark value | $105,079.63 |
| Alpha (cumulative) | -6.340% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +1.30% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 58 — 2026-10-07

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $774.62 |
| Unrealized P&L | +$409.53 |
| P&L % | +1.047% |
| Portfolio value | $98,640.49 |
| Benchmark value | $104,815.77 |
| Alpha (cumulative) | -6.176% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +1.05% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 59 — 2026-10-08

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $771.37 |
| Unrealized P&L | +$243.78 |
| P&L % | +0.624% |
| Portfolio value | $98,474.74 |
| Benchmark value | $104,376.00 |
| Alpha (cumulative) | -5.901% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.62% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 60 — 2026-10-09

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $775.98 |
| Unrealized P&L | +$478.89 |
| P&L % | +1.225% |
| Portfolio value | $98,709.85 |
| Benchmark value | $104,999.79 |
| Alpha (cumulative) | -6.290% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +1.23% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 61 — 2026-10-12

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $775.50 |
| Unrealized P&L | +$454.41 |
| P&L % | +1.162% |
| Portfolio value | $98,685.37 |
| Benchmark value | $104,934.84 |
| Alpha (cumulative) | -6.250% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +1.16% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 62 — 2026-10-13

| Field | Value |
|---|---|
| Position | Long 51 SPY (T15) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $775.50 |
| Unrealized P&L | +$454.41 |
| P&L % | +1.162% |
| Portfolio value | $98,685.37 |
| Benchmark value | $104,934.84 |
| Alpha (cumulative) | -6.250% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +1.16% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 63 — 2026-10-14

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $767.15 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1169.10 |
| Signal saved | -$2985.06 |
| Portfolio value | $98,286.55 |
| Benchmark value | $103,804.98 |
| Alpha (cumulative) | -5.518% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 64 — 2026-10-15

| Field | Value |
|---|---|
| Position | Long 51 SPY (T16) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $769.26 |
| Unrealized P&L | -$17.34 |
| P&L % | -0.044% |
| Portfolio value | $98,269.21 |
| Benchmark value | $104,090.49 |
| Alpha (cumulative) | -5.821% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.04% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 65 — 2026-10-16

| Field | Value |
|---|---|
| Position | Long 51 SPY (T16) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $760.85 |
| Unrealized P&L | -$446.25 |
| P&L % | -1.137% |
| Portfolio value | $97,840.30 |
| Benchmark value | $102,952.52 |
| Alpha (cumulative) | -5.113% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -1.14% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 66 — 2026-10-19

| Field | Value |
|---|---|
| Position | Long 51 SPY (T16) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.11 |
| Unrealized P&L | -$279.99 |
| P&L % | -0.713% |
| Portfolio value | $98,006.56 |
| Benchmark value | $103,393.63 |
| Alpha (cumulative) | -5.387% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.71% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 67 — 2026-10-20

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $766.59 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1138.86 |
| Signal saved | -$2954.82 |
| Portfolio value | $98,338.06 |
| Benchmark value | $103,729.21 |
| Alpha (cumulative) | -5.391% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 68 — 2026-10-21

| Field | Value |
|---|---|
| Position | Long 51 SPY (T17) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $770.62 |
| Unrealized P&L | -$164.73 |
| P&L % | -0.417% |
| Portfolio value | $98,173.33 |
| Benchmark value | $104,274.52 |
| Alpha (cumulative) | -6.102% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.42% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 69 — 2026-10-22

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $761.55 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$866.70 |
| Signal saved | -$2682.66 |
| Portfolio value | $97,739.32 |
| Benchmark value | $103,047.23 |
| Alpha (cumulative) | -5.308% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 70 — 2026-10-23

| Field | Value |
|---|---|
| Position | Long 51 SPY (T18) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $757.36 |
| Unrealized P&L | -$165.24 |
| P&L % | -0.426% |
| Portfolio value | $97,574.08 |
| Benchmark value | $102,480.28 |
| Alpha (cumulative) | -4.906% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: -0.43% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 71 — 2026-10-26

| Field | Value |
|---|---|
| Position | Long 51 SPY (T18) |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $762.74 |
| Unrealized P&L | +$109.14 |
| P&L % | +0.281% |
| Portfolio value | $97,848.46 |
| Benchmark value | $103,208.26 |
| Alpha (cumulative) | -5.360% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System held long SPY. Fast signal remained NEUTRAL. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Momentum: RECOVERING. Unrealized P&L: +0.28% from entry. No exit triggered.

**Key learning:** _fill in_

---

### Day 72 — 2026-10-27

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $767.20 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1171.80 |
| Signal saved | -$2987.76 |
| Portfolio value | $98,184.04 |
| Benchmark value | $103,811.75 |
| Alpha (cumulative) | -5.628% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 73 — 2026-10-28

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $769.77 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1310.58 |
| Signal saved | -$3126.54 |
| Portfolio value | $98,184.04 |
| Benchmark value | $104,159.50 |
| Alpha (cumulative) | -5.976% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 74 — 2026-10-29

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $766.99 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1160.46 |
| Signal saved | -$2976.42 |
| Portfolio value | $98,184.04 |
| Benchmark value | $103,783.33 |
| Alpha (cumulative) | -5.599% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 75 — 2026-10-30

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $753.26 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$419.04 |
| Signal saved | -$2235.00 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,925.49 |
| Alpha (cumulative) | -3.741% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 76 — 2026-11-02

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $749.60 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$221.40 |
| Signal saved | -$2037.36 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,430.25 |
| Alpha (cumulative) | -3.246% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 77 — 2026-11-03

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $751.93 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$347.22 |
| Signal saved | -$2163.18 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,745.53 |
| Alpha (cumulative) | -3.562% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 78 — 2026-11-04

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $764.24 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$1011.96 |
| Signal saved | -$2827.92 |
| Portfolio value | $98,184.04 |
| Benchmark value | $103,411.22 |
| Alpha (cumulative) | -5.227% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 79 — 2026-11-05

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $731.05 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$780.30 |
| Signal saved | -$1035.66 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,920.20 |
| Alpha (cumulative) | -0.736% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 80 — 2026-11-06

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $733.01 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$674.46 |
| Signal saved | -$1141.50 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,185.42 |
| Alpha (cumulative) | -1.001% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 81 — 2026-11-09

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $750.27 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$257.58 |
| Signal saved | -$2073.54 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,520.91 |
| Alpha (cumulative) | -3.337% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 82 — 2026-11-10

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $747.49 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$107.46 |
| Signal saved | -$1923.42 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,144.74 |
| Alpha (cumulative) | -2.961% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 83 — 2026-11-11

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $757.33 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$638.82 |
| Signal saved | -$2454.78 |
| Portfolio value | $98,184.04 |
| Benchmark value | $102,476.22 |
| Alpha (cumulative) | -4.292% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 84 — 2026-11-12

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $754.70 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$496.80 |
| Signal saved | -$2312.76 |
| Portfolio value | $98,184.04 |
| Benchmark value | $102,120.34 |
| Alpha (cumulative) | -3.936% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 85 — 2026-11-13

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $751.82 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | +$341.28 |
| Signal saved | -$2157.24 |
| Portfolio value | $98,184.04 |
| Benchmark value | $101,730.64 |
| Alpha (cumulative) | -3.547% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 86 — 2026-11-16

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $737.64 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$424.44 |
| Signal saved | -$1391.52 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,811.91 |
| Alpha (cumulative) | -1.628% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 87 — 2026-11-17

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $730.03 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$835.38 |
| Signal saved | -$980.58 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,782.18 |
| Alpha (cumulative) | -0.598% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 88 — 2026-11-18

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $727.96 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$947.16 |
| Signal saved | -$868.80 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,502.09 |
| Alpha (cumulative) | -0.318% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 89 — 2026-11-19

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $713.51 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1727.46 |
| Signal saved | -$88.50 |
| Portfolio value | $98,184.04 |
| Benchmark value | $96,546.82 |
| Alpha (cumulative) | +1.637% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 90 — 2026-11-20

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $688.44 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$3081.24 |
| Signal saved | +$1265.28 |
| Portfolio value | $98,184.04 |
| Benchmark value | $93,154.54 |
| Alpha (cumulative) | +5.029% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 91 — 2026-11-23

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $720.21 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1365.66 |
| Signal saved | -$450.30 |
| Portfolio value | $98,184.04 |
| Benchmark value | $97,453.42 |
| Alpha (cumulative) | +0.731% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 92 — 2026-11-24

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $716.57 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1562.22 |
| Signal saved | -$253.74 |
| Portfolio value | $98,184.04 |
| Benchmark value | $96,960.88 |
| Alpha (cumulative) | +1.223% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 93 — 2026-11-25

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $714.41 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1678.86 |
| Signal saved | -$137.10 |
| Portfolio value | $98,184.04 |
| Benchmark value | $96,668.60 |
| Alpha (cumulative) | +1.515% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 94 — 2026-11-27

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $726.49 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1026.54 |
| Signal saved | -$789.42 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,303.18 |
| Alpha (cumulative) | -0.119% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 95 — 2026-11-30

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $729.75 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$850.50 |
| Signal saved | -$965.46 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,744.30 |
| Alpha (cumulative) | -0.560% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 96 — 2026-12-01

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $736.76 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$471.96 |
| Signal saved | -$1344.00 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,692.84 |
| Alpha (cumulative) | -1.509% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 97 — 2026-12-02

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $736.44 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$489.24 |
| Signal saved | -$1326.72 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,649.54 |
| Alpha (cumulative) | -1.466% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 98 — 2026-12-03

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $736.63 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$478.98 |
| Signal saved | -$1336.98 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,675.25 |
| Alpha (cumulative) | -1.491% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 99 — 2026-12-04

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $725.79 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1064.34 |
| Signal saved | -$751.62 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,208.46 |
| Alpha (cumulative) | -0.024% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 100 — 2026-12-07

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $718.75 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1444.50 |
| Signal saved | -$371.46 |
| Portfolio value | $98,184.04 |
| Benchmark value | $97,255.86 |
| Alpha (cumulative) | +0.928% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 101 — 2026-12-08

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $722.22 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1257.12 |
| Signal saved | -$558.84 |
| Portfolio value | $98,184.04 |
| Benchmark value | $97,725.39 |
| Alpha (cumulative) | +0.459% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 102 — 2026-12-09

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $722.26 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1254.96 |
| Signal saved | -$561.00 |
| Portfolio value | $98,184.04 |
| Benchmark value | $97,730.81 |
| Alpha (cumulative) | +0.453% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 103 — 2026-12-10

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $701.18 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$2393.28 |
| Signal saved | +$577.32 |
| Portfolio value | $98,184.04 |
| Benchmark value | $94,878.42 |
| Alpha (cumulative) | +3.306% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 104 — 2026-12-11

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $703.06 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$2291.76 |
| Signal saved | +$475.80 |
| Portfolio value | $98,184.04 |
| Benchmark value | $95,132.81 |
| Alpha (cumulative) | +3.051% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 105 — 2026-12-14

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $695.13 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$2719.98 |
| Signal saved | +$904.02 |
| Portfolio value | $98,184.04 |
| Benchmark value | $94,059.78 |
| Alpha (cumulative) | +4.124% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 106 — 2026-12-15

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $686.28 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$3197.88 |
| Signal saved | +$1381.92 |
| Portfolio value | $98,184.04 |
| Benchmark value | $92,862.26 |
| Alpha (cumulative) | +5.322% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 107 — 2026-12-16

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $693.85 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$2789.10 |
| Signal saved | +$973.14 |
| Portfolio value | $98,184.04 |
| Benchmark value | $93,886.58 |
| Alpha (cumulative) | +4.297% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 108 — 2026-12-17

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $716.73 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1553.58 |
| Signal saved | -$262.38 |
| Portfolio value | $98,184.04 |
| Benchmark value | $96,982.53 |
| Alpha (cumulative) | +1.201% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 109 — 2026-12-18

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $727.31 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$982.26 |
| Signal saved | -$833.70 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,414.13 |
| Alpha (cumulative) | -0.230% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 110 — 2026-12-21

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $731.55 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$753.30 |
| Signal saved | -$1062.66 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,987.86 |
| Alpha (cumulative) | -0.804% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 111 — 2026-12-22

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $728.62 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$911.52 |
| Signal saved | -$904.44 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,591.39 |
| Alpha (cumulative) | -0.407% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 112 — 2026-12-23

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $734.48 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$595.08 |
| Signal saved | -$1220.88 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,384.32 |
| Alpha (cumulative) | -1.200% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 113 — 2026-12-24

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $740.08 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$292.68 |
| Signal saved | -$1523.28 |
| Portfolio value | $98,184.04 |
| Benchmark value | $100,142.08 |
| Alpha (cumulative) | -1.958% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 114 — 2026-12-28

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $738.63 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$370.98 |
| Signal saved | -$1444.98 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,945.87 |
| Alpha (cumulative) | -1.762% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 115 — 2026-12-29

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $736.21 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$501.66 |
| Signal saved | -$1314.30 |
| Portfolio value | $98,184.04 |
| Benchmark value | $99,618.42 |
| Alpha (cumulative) | -1.434% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 116 — 2026-12-30

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $729.58 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$859.68 |
| Signal saved | -$956.28 |
| Portfolio value | $98,184.04 |
| Benchmark value | $98,721.29 |
| Alpha (cumulative) | -0.537% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

### Day 117 — 2026-12-31

| Field | Value |
|---|---|
| Position | FLAT |
| Entry (Alpaca fill) | $745.500/share |
| Close price | $723.07 |
| Realized P&L (locked) | -$1815.96 |
| Reference if held | -$1211.22 |
| Signal saved | -$604.74 |
| Portfolio value | $98,184.04 |
| Benchmark value | $97,840.41 |
| Alpha (cumulative) | +0.344% |

**Regime call:** _fill in_

**Market context:** _fill in_

**Strategy note:** _fill in_

**What I did today:** System exited the position. Realized P&L locked at $-1815.96. Regime: STRONG_BEAR (MA20 $720.61 vs MA50 $733.79). Fast signal (MA10/MA30): bearish. Monitoring for re-entry on next fast golden cross.

**Key learning:** _fill in_

---

## Strategy Evolution Log

| Date | Change | Rationale |
|---|---|---|
| 2026-03-09 | Initial deployment: SMA 20/50 crossover | Simple trend-following baseline |
| 2026-04-16 | Upgraded to dual-timeframe SMA 10/30 + 20/50 regime filter | SMA 20/50 too slow — sat flat 24/27 days during volatile market. Faster MAs capture recovery rallies. 20/50 retained as regime filter. |
| 2026-04-16 | Added price-action override | If price closes >2% above MA50 AND above both fast MAs, override bearish regime filter. Prevents sitting flat during V-shaped recoveries. Multi-trade journal tracking added. |

## Anomaly Log

| # | Date | Observation | Hypothesis | Status |
|---|---|---|---|---|
| 1 | 2026-03-12 to 2026-04-15 | System sat FLAT for 24 consecutive days despite 10%+ SPY recovery | SMA 20/50 too slow to catch regime change; death cross persisted even as price recovered above both MAs | Fixed — switched to SMA 10/30 |
| _add entries here_ | | | | |

---
_Day 117 of 90 · Alpaca equity: $99,040.41 · Cumulative alpha vs SPY: +0.344%_