# Stan-Free Backtesting Engine (Google Colab)

A lightweight, fully self-contained **quant backtesting engine** built for Google Colab.  
It uses **Holt-Winters / EMA forecasting**, **technical indicators (RSI, MACD)**, and optional **news sentiment analysis** — all without requiring `cmdstan` or Prophet.  
Designed for fast experimentation, educational use, and algorithmic strategy prototyping.

---

## Features

- **Stan-free forecasting:** Uses Holt–Winters (trend-only) with EMA+drift fallback for speed and portability.  
- **Technical indicators:** RSI, MACD, and moving averages for entry/exit logic.  
- **Sentiment integration:** Optional news sentiment weighting (quiet or time-boxed).  
- **Risk controls:** Stop-loss, take-profit, and per-trade transaction costs.  
- **Performance metrics:** Sharpe ratio, max drawdown, and equity curve visualization.  
- **Benchmarking:** Auto-calculates buy-and-hold baseline returns.  
- **Fast mode:** EMA-only forecasting + stride-based evaluation for snappy runs in Colab.

---

## How It Works

1. **Downloads** price data via `yfinance`  
2. **Forecasts** short-term price movement (default horizon = 5 days)  
3. **Computes** RSI, MACD, and optional sentiment signals  
4. **Simulates** trades with stop-loss / take-profit rules  
5. **Tracks** portfolio equity, returns, and risk metrics  

The engine evaluates buy/sell/hold decisions step-by-step, producing an **equity curve plot** and trade log at the end.

---

##  Example Usage

## 🧮 Example Usage

You can interactively set your **ticker**, **forecast horizon**, and analyze the **results**:

```python
# 🔹 Step 1: Choose your stock and forecast length
ticker = input("Enter stock ticker (e.g., AAPL, TSLA, NVDA): ").upper()
horizon = int(input("Enter forecast horizon in days (e.g., 3, 5, 10): "))

# 🔹 Step 2: Run the backtest
trade_log, equity_curve = backtest_strategy(
    ticker,
    start_date="2021-01-01",
    horizon=horizon,
    fast_mode=True,      # use EMA-only for faster execution
    stride=5,            # evaluate every 5th bar
    use_sentiment=False, # disable sentiment for speed
    last_n_bars=1000     # limit dataset to ~4 years
)

# 🔹 Step 3: View results
# Automatically displays:
# - Equity curve graph (strategy vs buy & hold)
# - Scorecard with Total Return, Sharpe Ratio, Max Drawdown
# - Trade log of BUY / SELL events
