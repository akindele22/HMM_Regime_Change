# Hidden Markov Model-Based Market Regime Detection & Dynamic Asset Rotation Strategy

## Overview

This project implements a quantitative investment strategy that uses **Hidden Markov Models (HMM)** to detect latent volatility regimes and dynamically allocate capital among three major asset classes:

| Ticker | Asset Class | Description |
|--------|-------------|-------------|
| **SPY** | U.S. Equities | S&P 500 Index ETF |
| **TLT** | Long Bonds | 20+ Year Treasury Bond ETF |
| **GLD** | Physical Gold | SPDR Gold Shares ETF |
| **^VIX** | Volatility Signal | CBOE Volatility Index (regime detection only) |

## Key Results

### Performance Summary (April 2005 – March 2026)

| Strategy | Cum. Return | Ann. Return | Ann. Vol | Sharpe Ratio | Max Drawdown |
|----------|-------------|-------------|----------|--------------|--------------|
| **Regime Strategy** | **1,746.78%** | **14.93%** | 12.17% | **1.227** | **-21.52%** |
| Equal Weight | 439.96% | 8.38% | 9.81% | 0.855 | -23.99% |
| Buy & Hold SPY | 714.04% | 10.52% | 19.10% | 0.551 | -59.58% |

> **The regime strategy outperforms SPY by 2.44x and equal-weight by 3.97x with significantly lower drawdown.**

## Research Questions

1. Can daily VIX changes successfully identify different market regimes using HMM?
2. Do TLT, GLD, and SPY exhibit different return patterns across volatility regimes?
3. Can a regime-based approach deliver superior risk-adjusted returns?

## Methodology

### Data

- **Period:** April 2005 – March 2026 (5,282 trading days)
- **Source:** Yahoo Finance (yfinance)
- **Returns:** Logarithmic returns for all assets

### Feature Engineering

Regime signal variable: `ΔVIX_t = VIX_t - VIX_{t-1}`

| Statistic | ΔVIX Value |
|-----------|------------|
| Mean | 0.0021 |
| Std Dev | 1.9249 |
| Skewness | 1.4196 |
| Excess Kurtosis | 25.33 |

> Extreme kurtosis (25.33) justifies HMM over arbitrary threshold-based methods.

### Hidden Markov Model (HMM)

- **Regime as latent variable** evolving via Markov chain
- **Observable:** Daily ΔVIX sampled from state-specific Gaussian distributions
- **Parameter estimation:** Baum-Welch (EM) algorithm
- **State decoding:** Viterbi algorithm

### Model Selection: 2-State vs. 3-State

| Model | Log-Likelihood | AIC | BIC |
|-------|---------------|-----|-----|
| HMM 2-State | -47,938,159 | 95,876,332 | 95,876,378 |
| **HMM 3-State** | **-46,174,458** | **92,348,945** | **92,349,037** |

**3-State model decisively preferred** on both AIC and BIC.

## Regime Classification

### Emission Parameters

| State | Label | μ (ΔVIX) | σ (ΔVIX) | Interpretation |
|-------|-------|----------|----------|----------------|
| 0 | **Low-Vol** | -0.0638 | 0.6296 | Calm markets, VIX stable or falling |
| 1 | **Med-Vol** | -0.0069 | 1.7729 | Transitional, moderate uncertainty |
| 2 | **High-Vol** | 0.6515 | 6.0555 | Crisis/stress, VIX spiking |

### Transition Matrix (Persistence)

| From \ To | Low-Vol | Med-Vol | High-Vol |
|-----------|---------|---------|----------|
| **Low-Vol** | 0.9382 | 0.0609 | 0.0009 |
| **Med-Vol** | 0.0750 | 0.9085 | 0.0165 |
| **High-Vol** | 0.0000 | 0.1272 | 0.8728 |

> High self-transition probabilities (0.94, 0.91, 0.87) confirm strong regime clustering.

### State Occupancy (21 Years)

| Regime | Days | Proportion | Typical Context |
|--------|------|------------|------------------|
| Low-Vol | 2,784 | 52.7% | Bull markets, low fear |
| Med-Vol | 2,244 | 42.5% | Corrections, uncertainty |
| High-Vol | 254 | 4.8% | Crises (GFC, COVID, etc.) |

## Strategy Design

### Conditional Return Analysis by Regime

| Regime | TLT Mean | GLD Mean | SPY Mean | TLT σ | GLD σ | SPY σ |
|--------|----------|----------|----------|-------|-------|-------|
| Low-Vol | -0.0165% | 0.0480% | **0.1345%** | 0.75% | 0.95% | 0.56% |
| Med-Vol | 0.0312% | 0.0415% | -0.0063% | 0.97% | 1.23% | 1.25% |
| High-Vol | **0.1593%** | 0.0177% | -0.5926% | 1.81% | 2.05% | 3.52% |

### Allocation Rules (60/40 Split)

| Regime | Primary (60%) | Secondary (40%) | Excluded (0%) |
|--------|---------------|-----------------|---------------|
| **Low-Vol** | SPY | GLD | TLT |
| **Med-Vol** | GLD | TLT | SPY |
| **High-Vol** | TLT | GLD | SPY |

> Allocation shifts defensively as regime severity increases.

### Key Implementation Detail

**Signals are lagged one period** to eliminate look-ahead bias. Portfolio allocation uses only data available up to previous market close.

## Backtesting Results

### Performance Metrics

| Metric | Regime Strategy | Equal Weight | SPY Only |
|--------|----------------|--------------|----------|
| Cumulative Return | **1,746.78%** | 439.96% | 714.04% |
| Annualized Return | **14.93%** | 8.38% | 10.52% |
| Annualized Volatility | 12.17% | 9.81% | 19.10% |
| Sharpe Ratio | **1.227** | 0.855 | 0.551 |
| Maximum Drawdown | **-21.52%** | -23.99% | -59.58% |
| Daily Hit Rate | 55.54% | 54.80% | 55.07% |

### Key Observations

- **Cumulative Return:** 2.44× SPY, 3.97× equal-weight
- **Drawdown Reduction:** Avoids 38 percentage points of losses vs. SPY
- **Sharpe Improvement:** 123% higher than SPY, 43% higher than equal-weight
- **Hit Rate Similar:** Outperformance comes from asymmetric gain/loss magnitudes, not direction prediction

## Why Does the Strategy Work?

### Low-Vol Regime (52.7% of days)
- SPY delivers strong positive returns with low volatility
- 60% SPY + 40% GLD captures equity risk premium with gold diversification

### Med-Vol Regime (42.5% of days)
- Equity returns become negative on average
- Switch to GLD/TLT avoids negative alpha exposure

### High-Vol Regime (4.8% of days)
- SPY suffers severe losses (-0.59% daily ≈ -70% annualized)
- TLT benefits from flight-to-safety; GLD provides crisis/inflation hedge
- 60/40 TLT/GLD prevents catastrophic equity losses

### Regime Persistence
High self-transition probabilities make one-day-lagged signals highly reliable for multi-day positioning.

**Expected Regime Half-Lives:**
- Low-Vol: ~11 days
- Med-Vol: ~7 days
- High-Vol: ~5 days

## Limitations & Risks

### Backtest Limitations
- **Look-ahead bias:** HMM trained on full sample (real-time rolling needed)
- **No transaction costs:** Bid-ask spread, market impact, rebalancing fees excluded
- **Survivorship bias:** All ETFs existed for full 21-year period
- **Data snooping:** Allocation rules and HMM structure chosen using entire dataset

### Model Assumptions
- **Normality of emissions:** ΔVIX exhibits heavy tails (kurtosis 25.33)
- **Markov property:** First-order may not capture volatility persistence fully
- **Stationarity:** Regime parameters assumed fixed (may drift over time)

### Implementation Risks
- **Signal lag:** Daily frequency may miss intraday regime changes during crises
- **Crowding risk:** Popular strategies may see arbitrage profits erode
- **Correlation breakdown:** Stock-bond negative correlation may fail in inflationary environments

## Potential Modifications

### Methodology Improvements
- Student-t emission distributions for better tail risk modeling
- Multivariate HMM (market breadth, credit spreads, yield curve)
- Regime-switching GARCH
- Rolling-window out-of-sample validation

### Portfolio Construction Extensions
- Mean-variance optimization within regimes (replacing fixed 60/40)
- Risk parity (inverse volatility weighting)
- Expanded asset universe (commodities, REITs, international equities, factor ETFs)
- Low-vol regime leverage with drawdown constraints
