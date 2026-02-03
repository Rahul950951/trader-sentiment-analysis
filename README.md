# Trader Behavior vs Market Sentiment Analysis

## 📌 Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear vs Greed) and trader behavior on the Hyperliquid trading platform. The goal is to understand how sentiment impacts trader performance and decision-making, and to derive actionable insights that can inform smarter trading strategies.

The analysis combines historical trade-level data with the Bitcoin Fear & Greed Index and focuses on behavior-driven metrics rather than complex modeling.

---

## Objective
- Study how trader performance (PnL, win rate, volatility) differs during Fear vs Greed market conditions
- Analyze behavioral changes such as trade frequency, trade size, and directional bias
- Segment traders based on activity and consistency
- Propose actionable, sentiment-aware trading strategies

---

## Project Structure
trader-sentiment-analysis/
│
├── data/
│ ├── fear_greed_index.csv
│ └── historical_data.csv
│
├── notebooks/
│ └── analysis.ipynb


---

## Datasets
1. **Bitcoin Fear & Greed Index**
   - Daily sentiment classification (Fear / Extreme Fear / Greed / Extreme Greed)
   - Used to represent overall market sentiment

2. **Historical Trader Data (Hyperliquid)**
   - Trade-level data including execution price, size, side, PnL, and timestamps
   - Aggregated at daily trader level for analysis

---

## Methodology

### 1. Data Preparation
- Loaded and inspected both datasets for missing values and duplicates
- Converted timestamps and aligned data at daily granularity
- Simplified sentiment into two categories: **Fear** and **Greed**

### 2. Feature Engineering
Daily trader-level metrics were created:
- Daily PnL
- Trades per day (activity level)
- Average trade size (risk exposure)
- Long/Short ratio
- Win rate (profitable vs non-profitable days)

### 3. Analysis
- Compared trader performance and behavior across Fear vs Greed days
- Visualized PnL distributions, trade frequency, and win rates
- Segmented traders into frequent vs infrequent and winners vs non-winners

---

## Key Insights
- **Greed days exhibit higher trade frequency and PnL volatility**, indicating aggressive risk-taking behavior.
- **Fear days encourage more conservative trading**, with lower activity and reduced exposure.
- Increased trading activity during Greed benefits only historically consistent traders, not all participants.

---

## Actionable Strategy Recommendations
- **Fear Market Regime:** Reduce trade frequency and risk exposure to control downside volatility.
- **Greed Market Regime:** Allow higher activity only for traders with consistent positive win rates.

---

## How to Run
1. Install dependencies:
```bash
pip install -r requirements.txt
