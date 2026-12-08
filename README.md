# 📈 AI-Powered Stock Market Analyser for NIFTY 50

An interactive web app that predicts next-day closing prices for **41 NIFTY 50 stocks** using machine learning, and combines technical indicators with real-time news sentiment to produce buy/sell/hold signals.

Built with **Python, Streamlit, scikit-learn, Plotly, yfinance and VADER**.

> **Disclaimer:** This is an educational project. Nothing here is financial advice. Do not make real investment decisions based on its output.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📊 **Interactive technical chart** | Candlestick chart with Bollinger Bands, moving averages, volume, RSI and MACD panels (Plotly) |
| 🤖 **3 ML models** | Linear Regression, Random Forest and Gradient Boosting, trained on every page load |
| 📏 **Transparent evaluation** | RMSE, MAE, R² and Directional Accuracy for each model, with the best model auto-selected |
| 📰 **News sentiment** | Latest headlines fetched via Yahoo Finance and scored with VADER NLP |
| 💬 **StockBot** | Rule-based chatbot for price, RSI, sentiment, model accuracy and buy/sell/hold advice |
| 🔀 **Compare Stocks page** | Side-by-side comparison of two stocks with an AI verdict on which is the better pick |
| ⚡ **Caching** | 10-minute TTL cache so repeat selections load almost instantly |

---

## 🖼️ Screenshots

| Dashboard | Model Comparison |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Models](screenshots/models.png) |

| News Sentiment | StockBot | Compare Stocks |
|---|---|---|
| ![News](screenshots/news.png) | ![Chatbot](screenshots/chatbot.png) | ![Compare](screenshots/compare.png) |

---

## 🏗️ Architecture

```
User selects stock + period
        │
        ▼
Yahoo Finance (yfinance)  ──►  Feature Engineering  ──►  Model Training (LR / RF / GB)
        │                                                        │
        ▼                                                        ▼
  News headlines  ──►  VADER sentiment  ──────────►  Streamlit dashboard + StockBot
```

### Project structure

```
Stock-Analyser/
├── app.py                      # Main dashboard (KPIs + 4 tabs)
├── pages/
│   └── 1_Compare_stocks.py     # Two-stock comparison + AI verdict
├── utils/
│   ├── data_fetcher.py         # NIFTY 50 ticker list, yfinance data + current price
│   ├── feature_engineering.py  # RSI, MACD, Bollinger Bands, MAs, volume, volatility
│   ├── model_trainer.py        # Train 3 models, evaluate, predict next day
│   ├── news_sentiment.py       # Fetch headlines + VADER scoring
│   ├── chatbot_logic.py        # StockBot keyword routing + scoring engine
│   └── graph.py                # Plotly multi-panel chart
├── assets/
├── requirements.txt
└── README.md
```

---

## 🧮 How it works

### 1. Features (9 used by the models)
`Close`, `MA10`, `MA20`, `MA50`, `RSI`, `MACD`, `BB_Width`, `Volume_Ratio`, `Volatility`

Additional indicators (MACD signal/histogram, Bollinger upper/lower bands, volume MA, daily return) are computed for display on the dashboard.

### 2. Models
- **Target:** next trading day's closing price
- **Split:** 80/20 chronological split (`shuffle=False`) to avoid look-ahead leakage
- **Models:** `LinearRegression`, `RandomForestRegressor(n_estimators=100)`, `GradientBoostingRegressor(n_estimators=100)`
- **Metrics:** RMSE, MAE, R², Directional Accuracy

### 3. Sentiment
Up to 8 recent headlines are scored with VADER's compound score:

| Compound score | Label |
|---|---|
| ≥ +0.05 | Positive |
| ≤ −0.05 | Negative |
| in between | Neutral |

### 4. StockBot buy/sell/hold logic
Three signals are combined into a score from −4 to +4:

| Signal | Weight |
|---|---|
| Predicted price change (avg of models) | ±2 |
| RSI zone (<35 oversold, >65 overbought) | ±1 |
| News sentiment | ±1 |

| Score | Verdict |
|---|---|
| ≥ 3 | 🚀 Strong Buy |
| ≥ 1 | 📈 Buy |
| 0 | ⚠️ Hold |
| −1 | 📉 Weak Sell |
| ≤ −2 | ❌ Sell |

### 5. Compare Stocks verdict
Each stock is scored on six signals: predicted price change, RSI zone, 1-year return, MACD crossover, volatility and model confidence (R²). The higher score is declared the better pick, with every reason listed.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9 or higher
- Internet connection (data is fetched live from Yahoo Finance)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py
```

The app opens at `http://localhost:8501`.

### Requirements

```
streamlit>=1.32.0
pandas
numpy
scikit-learn
yfinance
matplotlib
plotly
requests
beautifulsoup4
vaderSentiment
```

---

## 💬 Example StockBot queries

| You type | StockBot replies with |
|---|---|
| `predict` / `price` / `tomorrow` | Next-day prediction from all 3 models with % change |
| `rsi` | Current RSI with overbought/oversold interpretation |
| `news` / `sentiment` | Overall sentiment label |
| `buy` / `sell` / `advice` | Multi-signal score and final verdict |
| `accuracy` / `model` | RMSE, MAE, R² and directional accuracy per model |

---

## 📊 Results

Performance varies by stock, time period and market conditions, since models are retrained on each load. In testing across NIFTY 50 stocks:

- Gradient Boosting and Random Forest generally outperformed Linear Regression on RMSE.
- Directional accuracy typically ranged between **52% and 68%**, so treat predictions as a signal, not a guarantee.
- First load takes roughly 3–5 seconds, and cached loads are near-instant.

---

## ⚠️ Limitations

- Single-step forecasting only (next trading day)
- No fundamental data (P/E, earnings) or macroeconomic indicators
- Sentiment comes only from Yahoo Finance headlines, and coverage varies per stock
- Models are retrained on every load rather than pre-trained
- Relies on the unofficial Yahoo Finance API, which may change or rate-limit
- Rule-based chatbot, not an LLM

---

## 🔮 Future Scope

- [ ] LSTM / Transformer models for multi-step forecasting
- [ ] FinBERT for finance-specific sentiment
- [ ] Fundamental analysis module (P/E, EPS, revenue growth)
- [ ] Portfolio optimisation (Markowitz mean-variance)
- [ ] Backtesting engine for StockBot signals
- [ ] Real-time price streaming and email/SMS alerts

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)

---

## 👤 Author

**Samarth Anant Pardeshi**
Advanced Course in Data Science & Artificial Intelligence
Savitribai Phule Pune University, Pune
Guide: Mrs. Priti Edgaonkar

---

## 📄 License

This project is released under the [MIT License](LICENSE). Add a `LICENSE` file to the repo, or change this line if you prefer a different license.

---

## 🙏 Acknowledgements

[yfinance](https://github.com/ranaroussi/yfinance) · [Streamlit](https://streamlit.io) · [scikit-learn](https://scikit-learn.org) · [VADER Sentiment](https://github.com/cjhutto/vaderSentiment) · [Plotly](https://plotly.com)
