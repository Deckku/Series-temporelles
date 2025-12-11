# Time Series Forecasting Project  
### *Trend · Seasonality · Noise · ARMA · ARIMA*

This project walks through a full workflow of **time series generation, analysis, and forecasting** using Python.  
We build a synthetic dataset, analyze its structure (trend, seasonality, stationarity), and evaluate forecasting models like ARMA and ARIMA.

---

## Overview

We simulate a monthly sales time series with:

- **Linear trend**
- **Seasonal sinusoidal pattern**
- **Random Gaussian noise**

The objective is to understand how classical statistical models behave on a controlled dataset.

---

## Tools & Libraries

- `numpy`, `pandas` — data creation & manipulation  
- `matplotlib`, `seaborn` — visualizations  
- `statsmodels` — ADF test, ACF/PACF, ARMA, ARIMA  
- `sklearn.metrics` — evaluation metrics  

---

## Workflow

### 1. **Synthetic Data Generation**
We construct a time series from three components:

- Trend: `β₀ + β₁ t`  
- Seasonality: `A * sin(2πt / P)`  
- Noise: `N(0, σ)`  

This produces a realistic-looking sales curve with clear periodic behavior.

---

### 2. **Visualization**
We plot:

- Full time series  
- Decomposed components  
- ACF & PACF  

This confirms:
- A trend is present  
- Seasonality is strong  
- Autocorrelation persists  

---

### 3. **Stationarity Testing**
Using the **ADF test**:

- Original series → **Non-stationary**  
- Differenced series → **Stationary**  

This step guides us toward ARIMA rather than ARMA.

---

### 4. **Train/Test Split**
We divide the dataset:

- **80%** training  
- **20%** testing  

This lets us validate forecast quality realistically.

---

### 5. **Modeling**

#### 🔹 ARMA(2,2)  
Trained on the original (non-differenced) data.  
Struggles due to non-stationarity.

#### 🔹 ARIMA(2,1,2)  
Uses differencing (d=1) to stabilize the series.  
Produces significantly better predictions.

We compare both using:

- MSE  
- MAE  
- Prediction curves  
- Residual plots  

---

## Results Summary

- ARMA captures short-term dependencies but fails to model trend/seasonality.  
- ARIMA handles the transformed series better and yields lower errors.  
- Residual analysis shows ARIMA leaves less structure unexplained.  

---

## Output Files

The code generates several visual outputs:

- `serie_temporelle_originale.png`  
- `stationnarite_et_differenciation.png`  
- `division_donnees.png`  
- `modele_arma_predictions.png`  
- `modele_arima_predictions.png`  

---

## Key Takeaways

- **Stationarity matters** — always test it.  
- **Differencing helps** remove trend effectively.
- **ACF/PACF** guide model choice.  
- **ARIMA generally outperforms ARMA** on non-stationary data.

## 6. Credits
* Author: Azami Hassani Adnane.
* Supervisor: Prof. Masrour Tawfik.

---


