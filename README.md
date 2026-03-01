House Price Prediction – Regression Analysis

This project predicts housing prices using regression techniques and evaluates model assumptions, multicollinearity, and model complexity.

Models compared:
Simple Linear Regression
Multiple Linear Regression
Polynomial Regression
PCA + Linear Regression

Dataset:
Kaggle USA Housing Dataset 
Target: 'Price'
Dropped non-numeric 'Address' column

Key Findings (EDA):
Avg Area Income shows strongest correlation with Price (~0.64).
Most relationships appear linear.
High multicollinearity observed among predictors.

Model Performance:
Model	R²	RMSE
Simple Linear Regression	0.39	275,603
Multiple Linear Regression	0.91	99,971
PCA + Linear Regression	0.87	126,257

Multiple Linear Regression achieved the best performance.
Polynomial regression showed overfitting at higher degrees.
PCA reduced multicollinearity but slightly decreased accuracy.

Tools Used:
Python, Pandas, NumPy, Matplotlib, Scikit-learn