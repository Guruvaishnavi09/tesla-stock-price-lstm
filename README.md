# Tesla Stock Price Prediction using LSTM

## 📌 Project Overview
This project predicts Tesla (TSLA) stock prices using a **Long Short-Term Memory (LSTM)** neural network.  
Historical stock price data is used to train a deep learning model that learns time-series patterns and predicts future prices.

---

## 📊 Dataset
- **Source:** Yahoo Finance
- **Method:** Data fetched using the `yfinance` Python library
- **Time Period:** 2015 – 2024
- **Feature Used:** Closing Price

---

## 🛠️ Technologies Used
- Python  
- Jupyter Notebook  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  
- TensorFlow / Keras  
- yfinance  

---

## ⚙️ Methodology
1. Download Tesla stock price data using `yfinance`
2. Select closing price as the main feature
3. Normalize data using MinMaxScaler
4. Create time-series sequences (window size = 60)
5. Split data into training and testing sets
6. Train LSTM model
7. Predict stock prices
8. Compare actual vs predicted prices
9. Evaluate model using RMSE

---

## 📈 Output
The graph below compares **Actual vs Predicted Tesla Stock Prices**:

![Actual vs Predicted](actual_vs_predicted.png)

---

## 📉 Model Evaluation
- **Metric Used:** Root Mean Squared Error (RMSE)
- **RMSE Value:** ~27.91

---

## 🚀 Conclusion
The LSTM model successfully captures the overall trend of Tesla stock prices.  
Although short-term fluctuations are hard to predict, the model performs well in learning long-term patterns.

---

## 📁 Files in this Repository
- `tesla_stock_price_lstm.ipynb` – Jupyter Notebook with full implementation  
- `actual_vs_predicted.png` – Output graph  
- `README.md` – Project documentation  

---

## 👩‍💻 Author
**Guru Vaishnavi Sankaranarayanan**

