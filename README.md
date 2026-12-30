# B.Laban Sales Analysis

Predicting customer spending (`Total_Sales`) at B.Laban and finding what drives it.

## What we did
- Cleaned the data and engineered features
- Compared seven regression models and tuned them
- Built a Streamlit app for the final model

## Results
- Final model: Gradient Boosting
- Test MAE: 1.49, RMSE: 3.04, R²: 0.99996 (1,400 unseen orders)
- Key finding: sales are driven by order value and discount. The near-perfect score is because `Total_Sales` closely follows a formula based on price, quantity, tax and discount.

## How to run
```
pip install -r requirements.txt
streamlit run app/app.py
```
