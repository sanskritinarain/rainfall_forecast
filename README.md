# Rainfall Forecasting using SARIMA and Time-Series Analysis

This project provides a comprehensive end-to-end pipeline for forecasting monthly rainfall using historical data (1901–2021). It implements data preprocessing, statistical stationarity testing, feature engineering with cyclical encoding, and a Seasonal AutoRegressive Integrated Moving Average (SARIMA) model.

## Features

**Time-Series Transformation:**  
Converts wide-format monthly data into a continuous time-series index.

**Advanced Cleaning:**  
Monthly seasonal mean imputation to handle missing values without losing dry/monsoon season patterns.

**Feature Engineering:**  
- **Cyclical Encoding:** Sin/Cos transformation of months to capture the proximity of December and January.  
- **Temporal Lags:** Memory-based features including 1-month and 12-month lags.  
- **Rolling Statistics:** 3-month rolling mean to capture short-term trends.  

**Statistical Validation:**  
Augmented Dickey-Fuller (ADF) test for data stationarity.

**Forecasting:**  
SARIMA modeling with future predictions for the year 2026.

## Tech Stack

**Language:** Python 3  

**Libraries:**  
- pandas & numpy (Data Manipulation)  
- matplotlib & seaborn (Data Visualization)  
- statsmodels (ADF Test, SARIMA Model)  
- scikit-learn (MinMaxScaler)  

## Dataset Structure

The model expects a `.csv` file with the following columns:

- `Year`: The year of recording.  
- `Jan, Feb, ..., Dec`: Monthly rainfall values.  
- `Total`: Annual rainfall sum.  

## Methodology

1. **Exploratory Data Analysis:**  
   Generation of correlation heatmaps and trend plots.

2. **Stationarity Check:**  
   Utilizes the Augmented Dickey-Fuller (ADF) test. In this project, the data was statistically confirmed to be stationary (p-value < 0.05).

3. **Modeling:**  
   Fits a SARIMAX model. The current implementation uses seasonal orders to handle yearly cycles.

4. **Forecasting:**  
   Extends predictions 60 steps (5 years) into the future to estimate rainfall levels for 2026.

## Usage

Clone the repository:

```bash
git clone https://github.com/yourusername/rainfall-forecast.git
Run in Jupyter or Google Colab:
Upload rainfall_forecast.ipynb and ensure your dataset is linked. If using Google Colab, the notebook includes a helper to mount Google Drive:

python
Copy code
from google.colab import drive
drive.mount('/content/drive')
Install dependencies:

bash
Copy code
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
Results
The model generates a monthly forecast for 2026. Sample output format:

makefile
Copy code
2026-01-01: Predicted value
2026-02-01: Predicted value
...
