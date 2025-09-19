# Titan_Stock_prediction
This project predicts the stock prices of Titan Company Limited using various machine learning algorithms. The dataset contains Open, High, Low, Close, Adjusted Close, and Volume values. The goal is to build a regression model that can forecast the Adjusted Close price based on historical features.
# 📈 Titan Stock Price Prediction using Machine Learning

## 📖 Project Overview
This project predicts the **stock prices of Titan Company Limited** using different machine learning algorithms.  
The dataset includes **Open, High, Low, Close, Adjusted Close, and Volume** values.  
The primary objective is to forecast the **Adjusted Close price** based on historical stock data.

---

## 📊 Dataset
- **Features (Independent Variables):**
  - `open` – Opening price of the stock  
  - `high` – Highest price of the stock in the day  
  - `low` – Lowest price of the stock in the day  
  - `close` – Closing price of the stock  
  - `volume` – Number of shares traded  

- **Target (Dependent Variable):**
  - `adjclose` – Adjusted closing price  

- **Preprocessing:**
  - Dropped unnecessary columns (like `ticker`)  
  - Converted `Date` column to datetime format and set as index  
  - Handled missing values  
  - Applied **StandardScaler** for normalization  

---

## ⚙️ Methods Used
- **Exploratory Data Analysis (EDA)**
  - Histograms, heatmaps, and stock trend plots
- **Data Preprocessing**
  - Missing value treatment  
  - Feature scaling  
  - Train-test split using **TimeSeriesSplit**
- **Machine Learning Models**
  - Linear Regression  
  - Decision Tree Regressor  
  - Random Forest Regressor  
  - Support Vector Regressor (SVR)
- **Evaluation Metrics**
  - R² Score  
  - Mean Squared Error (MSE)

---

## 🚀 Results
- Compared multiple ML models for predicting Titan stock prices  
- **Random Forest Regressor** and **Linear Regression** performed the best  
- Learned that perfect accuracy (100%) usually means **overfitting or data leakage**  

---

## 📌 How to Run
```bash
# Clone this repository
git clone https://github.com/your-username/titan-stock-price-prediction.git

# Navigate to project folder
cd titan-stock-price-prediction

# Install required packages
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
