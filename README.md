# 🚆 Forecasting Urban Rail Passenger Demand in Bangkok

Comparing **statistical, machine learning, and deep learning** models to forecast **7-day-ahead daily ridership** for three Bangkok rail lines — **BTS Green Line, MRT Blue Line, and Airport Rail Link (ARL)**.

> Master's Independent Study — M.Sc. in Data Science and Analytics, KMITL.

---

## 📌 Overview
Accurate short-term ridership forecasts help transit operators plan **train scheduling, staffing, crowd management, and maintenance**. This study builds and rigorously compares **13+ models** under two approaches — with and without external explanatory variables — using **1,300+ days** of daily data (Oct 2022 – Apr 2026).

## 🎯 Objectives
- Characterize the daily ridership time series of the three lines (trend, seasonality, external effects).
- Build 7-day-ahead forecasting models under two approaches (univariate vs. with external features).
- Compare performance with **RMSE** and **MAPE**, and test significance with the **Diebold-Mariano test**.
- Recommend a practical model for operational planning.

## 🗂️ Data
- **Target:** daily passenger counts for BTS, MRT, ARL (1,308 days).
- **External features:** day type (workday / weekend / holiday / long holiday), public holidays, weather (rain, temperature), gasohol price, and airport passenger volume.

## 🧪 Methodology
- **Split (chronological, no shuffling):** Train 1,128 days · Validation 90 · Test 90.
- **Evaluation:** **Walk-Forward Validation** with a fixed **7-day horizon**, refit every 7 days — controlling the forecast horizon equally across all models for a fair comparison.
- **Feature engineering:** lag features, rolling statistics, calendar / Fourier terms, external variables.
- **Statistical test:** Diebold-Mariano; **stability:** multi-seed runs (mean ± SD).

| Group | Models |
|-------|--------|
| Baseline | Seasonal-Naive |
| Statistical | SARIMA (auto & manual), Holt-Winters, SARIMAX |
| Machine Learning | XGBoost (univariate & with features) |
| Deep Learning | MLP, LSTM |

## 📊 Results (Test set)
| Line | Best model | MAPE | RMSE |
|------|-----------|-----:|-----:|
| BTS Green Line | MLP + Selected Features | **4.77%** | 41,293 |
| MRT Blue Line | XGBoost + Features | **5.03%** | 27,837 |
| Airport Rail Link | XGBoost + Features | **4.30%** | 3,867 |

## 🔑 Key Findings
1. **External features improve accuracy** consistently across every model family.
2. **XGBoost is the most accurate *and* most stable** model — beating both classical statistical and deep-learning models (significant by Diebold-Mariano test).
3. **LSTM performs worst and is highly unstable** (MAPE ranged 10.9 %–19.2 % across random seeds) given the limited data size.
4. **Feature-selection method must match the model type** — linear-correlation selection helps linear models (SARIMAX) but can hurt tree-based models.

## 🛠️ Tech Stack
`Python` · `pandas` · `NumPy` · `scikit-learn` · `statsmodels` · `pmdarima` · `XGBoost` · `TensorFlow / Keras` · `matplotlib`

## ▶️ How to Run
1. Open the notebook in **Google Colab** (recommended) or Jupyter.
2. Place `featured_dataset.xlsx` in the expected path (or mount Google Drive).
3. **Runtime → Run all.** Heavy models (SARIMA, LSTM) take time; a GPU runtime speeds up training.

## 📁 Repository Structure
```
├── bangkok_rail_forecasting.ipynb   # EDA → models → comparison → DM test → dashboard
├── requirements.txt
└── README.md
```
