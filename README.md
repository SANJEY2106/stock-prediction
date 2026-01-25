# 📈 Stock Prediction Using Time Series Analysis

## 📌 Introduction
Stock market analysis plays a crucial role in financial decision-making. This project focuses on analyzing and forecasting Amazon’s stock prices using historical market data. By applying time-series analysis techniques, the project aims to identify trends, understand price movements, and generate a reliable short-term stock price forecast.

---

## 🔍 Project Overview
The **Stock Prediction** project performs a comprehensive time-series analysis on Amazon’s historical stock price data (`AMZN.csv`). The workflow includes data cleaning, preprocessing, exploratory data analysis, visualization, and forecasting using the **SARIMA (Seasonal AutoRegressive Integrated Moving Average)** model.  
The final output provides a **30-day stock price forecast** along with confidence intervals, helping users gain insights into potential future price movements.

---

## 🚀 Features
- Historical stock data analysis  
- Data cleaning and preprocessing  
- Time-series visualization of stock trends  
- Daily price range and trading volume analysis  
- Monthly average closing price analysis  
- SARIMA-based 30-day stock price forecasting  
- Confidence interval visualization  
- Clear and interpretable plots for analysis  

---

## 🛠️ Technologies Used
- **Python 3.7+**
- **Pandas** – data manipulation and analysis  
- **Matplotlib** – data visualization  
- **Statsmodels** – SARIMA forecasting model  
- **Streamlit** (optional) – interactive dashboard  
- **Git & GitHub** – version control  

---

## 📁 Project Structure
stock-prediction/
│
├── data_cleaning/
│ └── clean_preprocess.py
│
├── images/
│ ├── daily-price-range.jpg
│ ├── monthly-avg.jpg
│ ├── trading-volume.jpg
│ └── closing-price.jpg
│
├── AMZN.csv
├── README.md
└── requirements.txt

---

## ▶️ How It Works
1. Load historical stock data (`AMZN.csv`)
2. Convert date column and set it as index
3. Perform data validation and preprocessing
4. Visualize trends and volatility
5. Train SARIMA model on closing price data
6. Generate 30-day forecast with confidence intervals

---

## ✅ Final Conclusion
This project successfully demonstrates the application of time-series analysis for stock price forecasting. By leveraging SARIMA modeling, it provides meaningful insights into Amazon’s stock price behavior and delivers a reliable short-term forecast. The visualizations and structured workflow make this project a practical tool for financial analysis and a strong foundation for further enhancements such as real-time data integration and advanced predictive models.

---

## 👨‍💻 Author
**Sanjey S**  
GitHub: https://github.com/SANJEY2106
