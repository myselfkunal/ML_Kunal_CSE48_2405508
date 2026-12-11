# Class 02: Simple Linear Regression

**Date:** 10 December 2026

## Objective

Implement simple linear regression from scratch using the least squares formulas, without any built-in machine learning model.

## Mathematical Model

$$\hat{y} = a + bx$$

- `x`: independent variable, `y`: dependent variable
- `a`: intercept, `b`: slope

Least squares formulas:

$$b = \frac{n\sum xy - \sum x \sum y}{n\sum x^2 - \left(\sum x\right)^2} \qquad a = \frac{\sum y - b\sum x}{n}$$

Goodness of fit:

$$R^2 = 1 - \frac{\sum (y - \hat{y})^2}{\sum (y - \bar{y})^2}$$

## Problem 1: Fit y = a + bx

| x | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| y | 2 | 4 | 5 | 4 | 5 |

| Σx | Σy | Σx² | Σxy |
|----|----|-----|-----|
| 15 | 20 | 55  | 66  |

**Result:** b = 0.6, a = 2.2, so **ŷ = 2.2 + 0.6x** with R² = 0.60.

![Problem 1 best-fit line](images/p1_best_fit.png)

## Problem 2: Sales Trend (2019 to 2023)

| Year  | 2019 | 2020 | 2021 | 2022 | 2023 |
|-------|------|------|------|------|------|
| Sales | 10   | 12   | 15   | 14   | 19   |

- Using the actual years gives Sales = -4028 + 2 × Year. The slope is correct, but the intercept (sales in year 0) has no real meaning.
- Using a time index **t = Year - 2019** gives the same slope and fitted values, with a meaningful intercept: **Sales = 10 + 2t**, R² = 0.87.
- **Forecast for 2024 (t = 5): 20**

![Problem 2 best-fit line](images/p2_best_fit.png)

## Files

```
class_2/
├── ML_Regression.ipynb
├── README.md
└── images/
```

## Libraries Used

NumPy, Pandas (for calculation tables), Matplotlib

[Back to all classes](../README.md)
