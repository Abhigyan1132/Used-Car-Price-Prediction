# Used Car Price Prediction 

## Project Overview
This project predicts used car prices using a machine learning pipeline. I moved from baseline average models to an optimized **XGBoost Regressor** to achieve a more precise market valuation.

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, XGBoost, Matplotlib, Seaborn

## The Pipeline
1. **EDA:** Analyzed price distributions and handled missing values.
2. **Feature Engineering:** Implemented One-Hot Encoding for categorical brands and engine specs.
3. **Model Selection:** Compared Baseline, Random Forest, and XGBoost models.
4. **Optimization:** Used `RandomizedSearchCV` to fine-tune hyperparameters and minimize RMSE.

## Final Results
* **Mean Absolute Error (MAE):** 9713.87
* **Key Insight:** Luxury brand identity (e.g., Rolls-Royce, Lamborghini) is the strongest predictor of price, carrying more weight than technical engine specifications in this dataset.
