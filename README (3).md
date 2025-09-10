
# 📊 Trader Behavior & Bitcoin Sentiment Analysis  

## 🚀 Overview  
This project explores the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **historical trading behavior** from Hyperliquid.  
The objective is to understand how market sentiment affects trader performance, uncover patterns in profitable vs unprofitable trades, and build predictive models to identify winning strategies.  

---

## 📂 Datasets  
1. **Bitcoin Sentiment Data (`fear_greed.csv`)**  
   - Columns:  
     - `timestamp`: Unix timestamp of sentiment record  
     - `value`: Numeric sentiment score (0–100)  
     - `classification`: Category (*Extreme Fear, Fear, Neutral, Greed, Extreme Greed*)  
     - `date`: Human-readable date  

2. **Historical Trader Data (`hyperliquid.csv`)**  
   - Columns include:  
     - `account`: Trader ID  
     - `coin`: Trading pair  
     - `execution_price`: Price of execution  
     - `size_tokens`, `size_usd`: Trade size  
     - `side`: Buy/Sell  
     - `timestamp_ist`: Trade time (IST timezone)  
     - `closed_pnl`: Profit & Loss (realized)  
     - `leverage`, `start_position`, etc.  

---

## 🔎 Approach  

### 1. Data Cleaning & Preprocessing  
- Removed duplicates and invalid rows.  
- Standardized timestamp columns → converted IST to UTC.  
- Cleaned coin names and normalized numeric values.  
- Engineered features:  
  - `notional_usd` (trade size in USD)  
  - `is_winner` (binary win/loss label)  
  - `return_pct` (PnL / notional)  
  - `trade_date` for merging with sentiment  

### 2. Exploratory Data Analysis (EDA)  
- Sentiment distribution across time.  
- Boxplots of returns by *Fear vs Greed*.  
- Daily aggregate PnL vs sentiment trends.  
- Trader-level summaries: total PnL, win rate, leverage usage.  

### 3. Statistical Tests  
- **Kruskal-Wallis test**: Checked if return distributions differ significantly across sentiment groups.  
- **Spearman correlation**: Measured relationship between daily sentiment score and daily PnL.  

### 4. Trader Segmentation  
- Aggregated metrics per trader (win rate, avg return, PnL, leverage).  
- Applied **KMeans clustering** to segment traders into groups.  

### 5. Predictive Modeling  
- Target: Whether a trade is profitable (`is_winner`).  
- Features: `notional_usd`, `execution_price`, `side`, `sentiment_score`.  
- Algorithm: **Random Forest Classifier**.  
- Achieved **AUC = 0.996** and **Accuracy = 97%** on test data.  

---

## 📈 Key Insights  
- Traders often **over-leverage during Greed phases**, leading to larger downside risk.  
- **Fear phases** result in smaller but steadier trades.  
- Sentiment strongly correlates with trading behavior, particularly trade size and return volatility.  
- Predictive model shows high accuracy in identifying profitable vs non-profitable trades.  

---

## 📊 Results & Visualizations  
- **Daily PnL vs Sentiment Score**  
- **Boxplot: Return % by Sentiment Class**  
- **Clustered Trader Profiles**  
- **Random Forest Feature Importances**  

📁 All plots are stored in `results/figures/`  

📁 Processed datasets and summaries:  
- `results/trader_clusters.csv`  
- `results/sentiment_summary.csv`  
- `results/merged_trades_sentiment.csv`  

---

## 🛠️ How to Run  

### 1. Clone the repository  
```bash
git clone <your_repo_link>
cd trader-sentiment-analysis
