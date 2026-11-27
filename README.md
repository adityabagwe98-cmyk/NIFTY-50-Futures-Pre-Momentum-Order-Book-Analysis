# NIFTY-50-Futures-Pre-Momentum-Order-Book-Analysis
A real-time market microstructure analysis system designed to monitor NIFTY 50 Futures order book behaviour and identify potential early signs of bullish or bearish momentum before a significant price movement develops.

## Project Overview


The system analyses six key order book symptoms to evaluate liquidity conditions, market pressure, order-flow behaviour and potential changes in market structure.

Unlike conventional technical indicators that primarily analyse historical price movements, this tool focuses on order book dynamics and liquidity behaviour.

## Core Analysis Modules

### 1. Order Book Resiliency
Monitors how quickly liquidity returns after orders are executed or removed.

### 2. Liquidity Vacuum Detection
Identifies areas of thin order book liquidity and potential price-movement vulnerability.

### 3. Bid-Ask Spread Analysis
Monitors spread expansion and contraction to identify changing liquidity conditions.

### 4. VPIN (Volume-Synchronized Probability of Informed Trading)
Measures order-flow toxicity using volume-based buy/sell classification.

### 5. Absorption Detection
Attempts to identify situations where aggressive buying or selling is met by opposing liquidity without substantial price movement.

### 6. Order Sweep Detection
Identifies aggressive order activity that consumes multiple price levels.

## Signal Generation

The system evaluates six symptoms and classifies their directional contribution.

- Bullish signal count
- Bearish signal count
- Neutral market conditions
- Weighted symptom analysis
- Minimum signal confirmation threshold

The current configuration displays a waiting state until at least 3 out of 6 signals are detected.

## Sample Analysis Output

**Instrument:** NIFTY Futures  
**Futures Price:** 25,699.30

| Metric | Reading |
|---|---|
| Bullish Signals | 0/6 |
| Bearish Signals | 0/6 |
| Resiliency | Normal Refill |
| Liquidity Vacuum | Dense |
| Bid Depth | 17.5 |
| Ask Depth | 0.6 |
| Spread | 0.9 |
| VPIN | 0.00 |
| Absorption | None |
| Sweeps | No Sweep |
| Overall Signal | Neutral |

**System Decision:** Waiting for at least 3/6 signals.

## Project Objectives

- Detect potential pre-momentum conditions.
- Analyse real-time liquidity imbalances.
- Monitor aggressive order-flow behaviour.
- Identify potential absorption and liquidity vacuum conditions.
- Reduce false signals through multi-factor confirmation.
- Develop a structured framework for futures market analysis.

## Important Note

This project is intended for quantitative research, market observation and paper-trading experimentation. Its signals are not guaranteed predictions of future price movements. Further historical testing, execution-aware validation and performance evaluation are required before live trading use.
