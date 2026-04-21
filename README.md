# Bitcoin Market Sentiment vs Trader Performance Analysis

> Exploring the relationship between the Bitcoin Fear & Greed Index and trader performance on Hyperliquid — uncovering hidden patterns to drive smarter Web3 trading strategies.

---

## Project Overview

This project analyzes **211,000+ trades** from 32 Hyperliquid traders and correlates their performance with the daily Bitcoin Fear & Greed Index. The goal is to answer: *does market sentiment predict trader profitability?*

**Short answer: Yes — and the contrarian signal is strong.**

---

## Datasets

| Dataset | Description | Rows |
|---------|-------------|------|
| `historical_data.csv` | Hyperliquid trade history (account, coin, execution price, size, side, PnL, fees, etc.) | 211,224 |
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index (date, value, classification) | 2,644 |

---

## Key Findings

### 1. Fear is the Most Profitable Phase
Fear periods generated the highest total PnL ($3.36M) across all sentiment phases. Traders exploit oversold, panic-driven conditions.

### 2. The Contrarian Signal is Real
| Strategy | Avg PnL/Trade | Win Rate |
|----------|--------------|----------|
| BUY during Fear | **$186.85** | 82.3% |
| BUY during Greed | $44.99 | 75.1% |
| SELL during Fear | $64.18 | 85.4% |
| SELL during Greed | $144.13 | 87.1% |

Buying during Fear yields **4× higher avg PnL** compared to buying during Greed.

### 3. Extreme Greed = Highest Win Rate (89.2%)
Momentum trading works — but with smaller per-trade returns. Traders take more, smaller wins.

### 4. Traders Size Up During Fear
Average trade size peaks at **$7,816** during Fear vs $3,112 during Extreme Greed. Professionals bet bigger when retail panics.

### 5. Two Near-Perfect Algorithmic Traders Detected
- Account `0xbaaaf6...` → 99.1% win rate across 9,997 trades (likely market maker)
- Account `0x430f09...` → 100% win rate across 599 trades (likely algo/bot)

### 6. Largest Losses Cluster in Greed Markets
4 of the top 5 largest single losses occurred during **Greed** conditions — overconfidence and leverage are the primary risk factors.

---

## Strategy Recommendations

| Strategy | Sentiment Signal | Action |
|----------|-----------------|--------|
| Fear Accumulation | FGI ≤ 30 | Increase long exposure, larger sizes |
| Greed Profit-Taking | FGI ≥ 65 | Reduce longs, book profits |
| Momentum Riding | Extreme Greed + trend intact | Ride with tight stops |
| Leverage Caution | FGI ≥ 65 | Cut leverage, tighten risk |
| Avoid FOMO | Extreme Greed + parabolic action | Wait for pullback |

---

## Repository Structure

```
trading_sentiment_analysis/
│
├── analysis.ipynb          # Main Jupyter notebook (full analysis + visualizations)
├── README.md               # This file
├── requirements.txt        # Python dependencies
│
├── historical_data.csv     # Hyperliquid trade data (add manually)
└── fear_greed_index.csv    # Bitcoin Fear & Greed Index (add manually)
```

> **Note:** The CSV data files are not included in this repo due to size. Download them from the links provided in the assignment and place them in the root directory before running the notebook.

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/trading_sentiment_analysis.git
cd trading_sentiment_analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Add your data files
# Place historical_data.csv and fear_greed_index.csv in the root directory

# 4. Launch Jupyter
jupyter notebook analysis.ipynb
```

---

## Generated Visualizations

The notebook produces 12 charts saved as PNG files:

| File | Description |
|------|-------------|
| `fig1_sentiment_distribution.png` | Trade count by sentiment phase |
| `fig2_top_coins.png` | Top 10 most traded coins |
| `fig3_pnl_by_sentiment.png` | Total & avg PnL by sentiment |
| `fig4_winrate_by_sentiment.png` | Win rate across sentiment phases |
| `fig5_trade_size_by_sentiment.png` | Avg vs median trade size |
| `fig6_contrarian_signal.png` | Buy Fear / Sell Greed strategy analysis |
| `fig7_monthly_pnl_trend.png` | Monthly PnL trend (last 12 months) |
| `fig8_extreme_trades.png` | Largest wins and losses |
| `fig9_top_accounts.png` | Top 10 traders by total PnL |
| `fig10_account_sentiment_heatmap.png` | Top 5 accounts' PnL per sentiment |
| `fig11_trader_bubble.png` | Win rate vs volume bubble chart |
| `fig12_summary_dashboard.png` | Full summary dashboard |

---

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- jupyter

---

## Author

Data Science Assignment — Web3 Trading Analysis  
Dataset source: Hyperliquid Historical Trades + Alternative.me Fear & Greed Index
