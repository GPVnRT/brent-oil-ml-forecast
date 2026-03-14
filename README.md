# 🛢️Brent Oil Price Forecasting : ML Project (Regression &amp; Classification)
Predicting Brent crude oil price direction (up/down at D+7) and price level using machine learning.
> **Status**: Work in progress — EDA & feature engineering phase

---

## Project Goal
This project applies machine learning to Brent crude oil price data with two objectives:

- **Classification** — Predict whether the price will go **up or down 7 days ahead** (binary target)
- **Regression** — Predict the **actual price level** at D+7

The broader motivation is to explore how ML can be applied in the **energy, oil & gas sector** — not just for trading signals, but as a foundation for understanding data-driven approaches in upstream and downstream contexts (production, reservoir, drilling).

--- 

## Why This Project?
 
Oil & gas is one of the most data-rich industries in the world, yet ML adoption in upstream contexts (reservoir modeling, production forecasting, drilling optimization) is still maturing. This project starts from price signals but the methods — time series features, supervised learning, interpretability — are directly transferable to production and reservoir data problems.
 
---

📦 Data
| Source | Details |
|---|---|
| **Yahoo Finance** (`yfinance`) | Brent crude daily OHLCV prices |
| **Period** | January 2015 → March 2026 |
| **Frequency** | Daily |
 
---

## ⚙️ Features Engineered (so far)
 
| Feature | Description |
|---|---|
| `return_1d` | 1-day log return |
| `return_5d` | 5-day log return |
| `ma_20` | 20-day moving average |
| `ma_50` | 50-day moving average |
| `volatility` | Rolling 20-day standard deviation of returns |
| `target_clf` | Binary label: 1 if price > current price in 7 days, else 0 |
| `target_reg` | Actual Brent price 7 days ahead |
 
---

## Exploratory Analysis

---

## Roadmap

---

## 🛠️ Tech Stack
 
- Python 3.x
- `yfinance` — data collection
- `pandas`, `numpy` — data manipulation
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — modeling
- Kaggle Notebooks — development environment

---

## 👤 Author
 
Personal ML learning project | Built with Géron's *Hands-On Machine Learning* as reference  
*Kaggle environment — learning in public, iterating as I go.*
