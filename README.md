# 🚗 Rusty Bargain — Used Car Market Value Prediction

Estimating the market value of used cars for the Rusty Bargain platform, evaluating models on three criteria at once: **prediction quality (RMSE), training time, and prediction speed**.

## 📁 Data

- 354,369 used-car listings × 16 columns (price, vehicle type, registration year/month, gearbox, power, model, mileage, fuel type, brand, repair history…)
- After cleaning inconsistent values and filling missing categorical data: **294,796 rows**
- 80/20 train/test split (235,836 / 58,960); ordinal encoding for tree models, native categorical support for LightGBM

## 🛠️ Models Compared

Linear Regression (baseline) · Decision Tree (GridSearchCV) · Random Forest · LightGBM (manual hyperparameter grid)

## 📈 Results (test set)

| Model | RMSE (€) | Train time | Prediction time |
|---|---|---|---|
| Linear Regression | 2,912.75 | 0.04s | 0.004s |
| Decision Tree | 1,770.00 | 0.62s | 0.012s |
| Random Forest | 1,678.89 | 19.63s | 0.42s |
| **LightGBM (500 trees, lr 0.05, 63 leaves)** | **1,508.08** | 12.19s | 1.62s |

## ✅ Model Choice

**LightGBM.** Pricing error is what directly affects customer trust and platform competitiveness — a mispriced car means a direct loss or a missed sale. LightGBM delivers the lowest RMSE and trains faster than Random Forest; its slower prediction time (1.6s per batch, not per car) has minimal practical impact. The Decision Tree is the balanced fallback when speed matters more than maximum accuracy.

## 🧰 Technologies

Python · pandas · NumPy · scikit-learn · LightGBM · Seaborn · Matplotlib · Jupyter Notebook

## 👩‍💻 Author

**Andreia Medeiros Lima** — [GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-m-lima)
