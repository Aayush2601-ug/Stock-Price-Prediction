# 📈 Stock Price Trend Analyzer & BUY/SELL Signal Generator

A lightweight stock price analysis tool built using Python, Yahoo Finance data, and Matplotlib.  
This project fetches historical stock price data, computes moving averages, visualizes trends, and generates **BUY / HOLD / SELL** signals based on price–moving-average crossover logic.

Perfect for anyone learning financial data analysis, technical indicators, or Python-based market analysis.

---

## 📌 Features
- 📥 Fetches real-time historical stock data from Yahoo Finance  
- 📊 Computes **5-day moving averages**  
- 📈 Visualizes price trends using Matplotlib  
- 💹 Generates actionable **BUY / HOLD / SELL** signals  
- 🧮 Clean, object-oriented Python implementation  
- 🔧 Easy to customize (change ticker, dates, windows, indicators)

---

## 🧠 How It Works
The system:
1. Downloads historical data using `pandas_datareader`  
2. Calculates:
   - Adjusted Close Price  
   - 5-Day Moving Average  
3. Compares price vs. moving average:
   - If price > MA → **BUY / HOLD**  
   - If price < MA → **SELL**  
4. Displays a graph with:
   - Stock price (Yellow)  
   - Moving average (Cyan)  
5. Prints the latest recommendation in the plot title  

---

## 📂 Project Structure
```

├── 5fb582e5-3980-4bc9-a346-c459ed0ecb70.py     # Main stock analysis script (Finance class)
└── README.md                                   # Project documentation

````

---

## 🛠 Installation

### 1️⃣ Clone the repository  
```bash
git clone https://github.com/<your-username>/stock-price-predictor.git
cd stock-price-predictor
````

### 2️⃣ Install required libraries

```bash
pip install pandas matplotlib pandas_datareader
```

### 3️⃣ Run the script

```bash
python 5fb582e5-3980-4bc9-a346-c459ed0ecb70.py
```

---

## 🚀 Usage

Inside the script, call the class functions:

### Example:

```python
finance = Finance()
finance.get_moving_avg("AAPL")   # Predict Apple stock trend
```

The graph will show:

* Stock Price
* Moving Average
* BUY / HOLD / SELL recommendation

---

## 📊 Example Chart

(Add your own screenshot here)

```
![Stock Trend](example_chart.png)
```

---

## 🔮 Possible Improvements

* Add multiple moving averages (20-day, 50-day)
* Incorporate technical indicators (RSI, MACD, Bollinger Bands)
* Build a Streamlit dashboard
* Add predictive models (LSTM, ARIMA)
* Export recommendations to CSV

---

## 🤝 Contributors

Developed by **Aayush**.

---

## ⭐ Support

If this project helped you, please give it a ⭐ on GitHub!
Just tell me!
```
