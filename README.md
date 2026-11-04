# 🚆 Forecasting Urban Rail Passenger Demand in Bangkok

Comparing **statistical, machine learning, and deep learning** models to forecast **7-day-ahead daily ridership** for three Bangkok rail lines — **BTS Green Line, MRT Blue Line, and Airport Rail Link (ARL)**.

> Master's Independent Study — M.Sc. in Data Science and Analytics, KMITL Digital Analytics and Intelligence Center, School of Science, KMITL (2026).

---

## 📌 Overview
Accurate short-term ridership forecasts help transit operators plan **train scheduling, staffing, crowd management, and maintenance**. This study compares **13 models** under **three approaches** — no external variables, all external variables, and selected external variables — using **1,339 days** of daily data (Oct 2022 – May 2026). Every model uses only information known at forecast time.

## 🎯 Objectives
- Characterize the daily ridership time series of the three lines (trend, seasonality, holiday and external effects).
- Build 7-day-ahead forecasting models under three approaches (no / all / selected external variables).
- Compare performance with **RMSE** and **MAPE**, and test significance with the **Diebold-Mariano test** (Holm-corrected).
- Recommend a practical model for operational planning.

## 🗂️ Data
- **Target:** daily passenger counts for BTS, MRT and ARL (1,339 days, 1 Oct 2022 – 31 May 2026).
- **External features (13):** calendar (day of week, weekday flag, month, week of year), holidays (public holiday, long holiday, day before / after a holiday), seasonal weather normals (temperature, rainfall, rain probability), gasohol 95 price (7-day lag), and Suvarnabhumi airport passengers (7-day lag).
- **Sources:** Department of Rail Transport (ridership), Office of the Prime Minister announcements and cabinet resolutions (holidays), Energy Policy and Planning Office (fuel price), Visual Crossing (weather), and the Civil Aviation Authority of Thailand (airport passengers, obtained on request).
- The dataset (`featured_dataset.xlsx`) is **not included** in this repository.

## 🧪 Methodology
- **Split (chronological, no shuffling):** Training 1,096 days (Oct 2022 – Sep 2025) · Validation 123 days (Oct 2025 – Jan 2026) · Test 120 days (Feb – May 2026).
- **Evaluation:** **Walk-Forward Validation** with a fixed **7-day horizon** — forecast a 7-day block, reveal the actual values, then forecast the next block — so every model is compared over the same horizon.
- **Model selection:** by **Validation MAPE only**; stochastic models (XGBoost, MLP, LSTM) use the mean of **5 random seeds**. The Test set is used only for reporting and statistical testing.
- **Feature engineering:** 17 lag / rolling features of the target plus the 13 external features; approach 3 keeps 6–7 external variables chosen with quantitative criteria.
- **Statistical test:** Diebold-Mariano on squared errors (h = 7), Holm-corrected across 36 comparisons; **stability:** multi-seed runs (mean ± SD).

| Approach | Models |
|----------|--------|
| 1 — No external variables | Seasonal-Naive (baseline), SARIMA-Auto, Holt-Winters, XGBoost-Uni, LSTM-Uni |
| 2 — All 13 external variables | SARIMAX+Feat, XGBoost+Feat, MLP+Feat, LSTM+Feat |
| 3 — Selected 6–7 external variables | SARIMAX+Sel, XGBoost+Sel, MLP+Sel, LSTM+Sel |

## 📊 Results (Test set)
| Line | Selected model (by Validation) | Validation / Test MAPE | Test RMSE (passengers/day) |
|------|-------------------------------|-----------------------:|---------------------------:|
| BTS Green Line | XGBoost+Feat | 5.16% / **5.69%** | 42,917 |
| MRT Blue Line | XGBoost+Feat | 4.28% / **4.45%** | 25,572 |
| Airport Rail Link | XGBoost+Feat | 4.26% / **4.04%** | 3,701 |

Test values are from random seed 42. Averaged over 5 seeds, XGBoost+Feat reaches a Test MAPE of 5.66 ± 0.16%, 4.65 ± 0.15% and 3.90 ± 0.11%.

## 🔑 Key Findings
1. **XGBoost with all external variables (XGBoost+Feat) was selected for all three lines.**
2. After Holm correction, XGBoost+Feat is **significantly more accurate than the Seasonal-Naive benchmark on BTS and MRT** (adjusted p = 0.014 and 0.016), but not on ARL (adjusted p = 0.061).
3. **Holiday information provides most of the gain:** adding the holiday variables alone lowers XGBoost's Validation MAPE from 9.29 / 8.31 / 6.48% to 5.57 / 4.53 / 3.79%.
4. **Deep learning models were unstable across random seeds** (e.g., MLP+Feat on ARL: Test MAPE 11.54 ± 12.08%).
5. **Feature selection did not help XGBoost** (Validation MAPE +0.03 to +0.19 points) but did help SARIMAX on BTS and MLP / LSTM on some lines.

## 🛠️ Tech Stack
`Python 3.12` · `pandas` · `NumPy` · `SciPy` · `scikit-learn` · `statsmodels` · `pmdarima` · `XGBoost` · `TensorFlow / Keras` · `SHAP` · `matplotlib` · `seaborn`

## ▶️ How to Run
1. Install the pinned dependencies: `pip install -r requirements.txt` (Python 3.12).
2. Place `featured_dataset.xlsx` next to the notebook or in a `data/` folder (Google Colab with Google Drive also works).
3. **Run all.** Training every model from scratch (`RESUME = False`) takes around 7–8 hours on a laptop CPU. With `RESUME = True` the notebook reloads saved results from `outputs/ckpt_results.pkl`, which is not included here.

## 📁 Repository Structure
```
├── bangkok_rail_forecasting.ipynb   # EDA → features → 13 models × 3 approaches → multi-seed → DM test (Holm) → ablation, SHAP, error analysis
├── requirements.txt
└── README.md
```
