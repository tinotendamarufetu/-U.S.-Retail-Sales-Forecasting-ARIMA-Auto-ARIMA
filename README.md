# 🧠 U.S. Retail Sales Forecasting — ARIMA & Auto-ARIMA with Exogenous Variables

> 📈 A time series forecasting project analyzing **U.S. monthly retail sales** using classical **ARIMA models**  
> and advanced **Auto-ARIMA with exogenous macroeconomic indicators** (unemployment rate & consumer sentiment).  
> Developed as part of the **CSIT 554: Machine Learning for Time Series Forecasting** midterm project.

---

## 📊 Project Overview

This project explores and forecasts **U.S. Retail Sales (Monthly)** using data from the **Federal Reserve Economic Data (FRED)** API.  
The workflow follows a rigorous, industry-standard forecasting pipeline — from exploratory analysis and model diagnostics  
to classical ARIMA modeling, automated model selection (Auto-ARIMA), and final production forecasting with confidence intervals.

The project is presented in a single **interactive Jupyter notebook**, featuring:
- Clean, readable Python code (no unnecessary abstractions)
- Detailed step-by-step explanations
- An embedded **Plotly + ipywidgets dashboard** for interactive visualization

---

## 🧰 Tools & Technologies

| Category | Tools / Libraries |
|-----------|-------------------|
| Data & Computation | Python (pandas, numpy, scipy) |
| Visualization | seaborn, matplotlib, plotly |
| Modeling | statsmodels (ARIMA / SARIMAX), pmdarima (conceptual), Box-Cox transform |
| Statistical Tests | ADF (stationarity), ACF/PACF (lag selection), D’Agostino K² (normality) |
| Dashboard | ipywidgets + Plotly interactive notebook app |
| Data Source | FRED API (U.S. Retail Sales, Unemployment Rate, Consumer Sentiment) |

---

## 📈 Project Structure
├── data/ # Raw and processed data (FRED sources)
├── task1_model_results.csv # Classical model comparison (AR, MA, ARMA, ARIMA)
├── task1_test_forecast.csv # Test forecast for best classical model
├── task2_model_search_results.csv # Auto-ARIMA model search leaderboard
├── task2_test_forecast.csv # Test forecast (Auto-ARIMA + exogenous)
├── task2_prod_forecast_12m.csv # 12-month production forecast (final)
├── CSIT554_Midterm_Phase1-3.ipynb # Main project notebook
└── README.md # You’re here



---

## 🔍 Methodology & Key Steps

### **1. Exploratory Data Analysis (EDA)**
- Visualized long-run trends of retail sales, unemployment, and consumer sentiment.  
- Identified macroeconomic turning points (e.g., 2008 crisis, COVID-19 dip & rebound).  
- Analyzed seasonality, correlations, and year-over-year growth.

<img width="1811" height="411" alt="image" src="https://github.com/user-attachments/assets/9de1cd23-cfe0-4d63-b5c7-2ca7f8f44418" />

<img width="1811" height="411" alt="image" src="https://github.com/user-attachments/assets/315b47c7-e3fa-49c7-881e-ef0fb25d0595" />

---

### **2. Pre-Model Diagnostics**
- **ADF Test** to check for stationarity.  
- **Differencing (d=1)** applied to stabilize the mean.  
- **ACF / PACF plots** guided initial AR and MA order selection.  

Result:  
The series became stationary after one difference → **ARIMA(d=1)** confirmed.

<img width="1811" height="411" alt="image" src="https://github.com/user-attachments/assets/27f6cfcc-1480-4958-81b8-6442ca259279" />

<img width="1811" height="411" alt="image" src="https://github.com/user-attachments/assets/804b217c-6850-4f1e-85ec-0c61e52e11be" />

---

### **3. Classical Models — Baseline**
Compared multiple classical models:
- AR(p), MA(q), ARMA(p,q), ARIMA(p,d,q)
- Evaluated using **AIC, BIC, MAE, RMSE, MAPE, SMAPE**

Best classical model:  
**AR(12,1,0)** → Captured annual seasonality with SMAPE ≈ **2.1%**

<img width="1479" height="375" alt="image" src="https://github.com/user-attachments/assets/a0a148ea-66cb-440f-8cca-cc646c969291" />

---

### **4. Auto-ARIMA with Exogenous Variables**
Enhanced model using:
- **Automatic order selection** (p,d,q,P,D,Q,m)
- **Box-Cox transformation** (λ ≈ 0.20) for variance stabilization
- **Exogenous regressors**: Unemployment rate & Consumer Sentiment Index

Best model:  
**ARIMA(1,1,3) × (0,0,0,12)** with **SMAPE = 0.95%**

Key findings:
- Unemployment rate significantly improved forecast accuracy (p < 0.001)
- Consumer sentiment had a weaker but directionally consistent effect

<img width="1034" height="413" alt="image" src="https://github.com/user-attachments/assets/e1788d0e-4c25-4606-9f27-1d859a46e156" />

---

### **5. Model Evaluation & Forecast Visualization**
- Forecasts visualized with **95% Confidence Intervals**  
- Residual diagnostics confirmed white-noise residuals and no major autocorrelation
- Produced **12-month ahead production forecast**

<img width="1044" height="396" alt="image" src="https://github.com/user-attachments/assets/f503bc9f-9a23-4ce1-87fc-0867c3659a30" />


---

### **6. Interactive Dashboard (Plotly + ipywidgets)**

An in-notebook dashboard was built for quick, interactive exploration:

| Tab | Description |
|------|--------------|
| **Overview / EDA** | Correlations, YoY growth, trend visualization |
<img width="1804" height="876" alt="image" src="https://github.com/user-attachments/assets/48005786-041d-4f8d-9992-804b14a89545" />

| **Task 1 Summary** | Classical models leaderboard + forecast |
<img width="1809" height="872" alt="image" src="https://github.com/user-attachments/assets/c261b59d-8aee-4446-9c85-b50b8560a1dd" />

| **Task 2: Auto + Exog + CI** | Auto-ARIMA search results + forecast CI |
<img width="1802" height="869" alt="image" src="https://github.com/user-attachments/assets/76202fc6-ee2d-4735-a5a7-36db1d545c9e" />

| **Production Forecast** | 12-month ahead forecast visualization |
<img width="1809" height="516" alt="image" src="https://github.com/user-attachments/assets/cefc3ca7-f3aa-4c2e-9583-fd3a3650f57f" />

---

## 📂 Key Outputs

| File | Description |
|------|--------------|
| `task1_model_results.csv` | AIC/BIC and error metrics for all classical models |
| `task1_test_forecast.csv` | Actual vs predicted (best classical model) |
| `task2_model_search_results.csv` | SMAPE-ranked Auto-ARIMA model search |
| `task2_test_forecast.csv` | Test forecast + 95% confidence intervals |
| `task2_prod_forecast_12m.csv` | Final 12-month production forecast |

---

## 📑 Key Results Summary

| Model | SMAPE (%) | AIC | Exogenous | Box-Cox |
|--------|------------|-----|------------|----------|
| AR(12,1,0) | 2.13 | 7744.7 | No | No |
| **ARIMA(1,1,3)** | **0.95** | **-172.0** | **Yes** | **λ=0.20** |

- ✅ **Improvement:** SMAPE reduced by **~55%** using Auto-ARIMA + exogenous variables  
- ✅ **Interpretability:** Coefficients match economic intuition (↑ Unemployment → ↓ Sales)  
- ✅ **Stability:** Residuals ≈ white noise, validated via Ljung–Box & Q–Q tests  

---

## 💡 Insights & Takeaways

- Retail sales are strongly trend-driven with mild seasonality.
- Incorporating macroeconomic indicators (like unemployment) improves forecasts significantly.
- Auto-ARIMA, when tuned correctly, can match expert-designed ARIMA models efficiently.
- Box-Cox transformation stabilizes variance in real-world economic time series.
- Forecast uncertainty (CI width) grows proportionally with horizon — essential for planning.

---

## 🚀 Skills Demonstrated

- Time Series Forecasting (ARIMA, SARIMAX, Auto-ARIMA)  
- Feature Engineering (stationarity, differencing, transformations)  
- Statistical Testing (ADF, K², ACF, PACF)  
- Model Evaluation (AIC/BIC/SMAPE/Residual Diagnostics)  
- Interactive Visualization (Plotly Dashboards in Jupyter)  
- Data storytelling & technical communication

---

## 🧾 License & Credits

- **Data Source:** Federal Reserve Economic Data (FRED)  
- **Course:** CSIT 554 — *Big Data Analytics*  
- **Author:** *Tinotenda Muchenje*  
- **Institution:** Montclair State University  

---

