# stock-prediction
This project presents a time-series analysis and forecast of Amazon's stock  prices using historical data provided in AMZN.csv. The goal is to understand  trends in stock prices and provide a reliable short-term (30-day) forecast  using SARIMA modeling. 
Step 1: Install Required Libraries 
If not already installed, run: 
pip install pandas matplotlib statsmodels 
Step 2: Python Code 
python 
import pandas as pd 
import matplotlib.pyplot as plt 
from statsmodels.tsa.statespace.sarimax import SARIMAX 
from datetime import timedelta 
# Load your data 
df = pd.read_csv('AMZN.csv') 
df['Date'] = pd.to_datetime(df['Date']) 
df.set_index('Date', inplace=True) 
# Use only the 'Close' column 
ts_data = df['Close'] 
# Fit SARIMA model 
model = SARIMAX(ts_data, order=(1, 1, 1), seasonal_order=(1, 1, 1, 12)) 
results = model.fit(disp=False) 
# Forecast 30 days 
forecast_steps = 30 
forecast = results.get_forecast(steps=forecast_steps) 
forecast_index = pd.date_range(start=ts_data.index[-1] + timedelta(days=1), 
periods=forecast_steps, freq='D') 
forecast_series = pd.Series(forecast.predicted_mean, index=forecast_index) 
conf_int = forecast.conf_int() 
# Plot 
plt.figure(figsize=(14, 6)) 
plt.plot(ts_data[-100:], label='Historical Close Price') 
plt.plot(forecast_series, label='Forecast (Next 30 Days)', color='orange') 
plt.fill_between(forecast_index, 
conf_int.iloc[:, 0], 
conf_int.iloc[:, 1], 
color='orange', alpha=0.2) 
plt.title('30-Day Forecast for Amazon Stock (Close Price)') 
plt.xlabel('Date') 
plt.ylabel('Price ($)') 
plt.legend() 
plt.tight_layout() 
plt.show()
