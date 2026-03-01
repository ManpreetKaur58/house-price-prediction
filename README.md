
# House Price Prediction – Regression Analysis

## Overview
This project predicts housing prices using regression techniques and evaluates model assumptions, multicollinearity, and model complexity.

Models implemented:
- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression
- PCA + Linear Regression

## Dataset
- Kaggle USA Housing Dataset
- Target variable: Price
- Dropped non-numeric 'Address' column

## Key Results

| Model                      | R²   | RMSE     |
|----------------------------|------|----------|
| Simple Linear Regression   | 0.39 | 275,603  |
| Multiple Linear Regression | 0.91 | 99,971   |
| PCA + Linear Regression    | 0.87 | 126,257  |

Multiple Linear Regression achieved the best performance. Polynomial regression demonstrated overfitting at higher degrees.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Scikit-learn
