# Class 03: Multiple Linear Regression using the Normal Equation

Finding the best-fit regression equation for a dataset with three independent variables using only the closed-form matrix method:

$$W = (X^T X)^{-1} X^T Y$$

No sklearn, no model training and no gradient descent. The weights come only from matrix transpose, multiplication and inverse.

**Name:** Kunal Shaw | **Roll No:** 2405508 | **Section:** CSE 48, KIIT

## Question

Given the dataset below with independent variables X1, X2, X3 and dependent variable Y, find the best-fit regression equation using the closed-form matrix method (Normal Equation), draw a scatter plot of the data, and plot the best-fit line against the data points.

| No. | Y  | X1   | X2  | X3  |
|-----|----|------|-----|-----|
| 1   | 35 | 8.4  | 8   | 1   |
| 2   | 10 | 2    | 6.5 | 8.5 |
| 3   | 9  | 3.5  | 6.2 | 6.5 |
| 4   | 30 | 10.4 | 5   | 1.5 |
| 5   | 20 | 6.5  | 6.5 | 7.5 |
| 6   | 23 | 6.2  | 7.3 | 4.5 |
| 7   | 28 | 12.4 | 6.4 | 4   |
| 8   | 8  | 7    | 6   | 10  |
| 9   | 29 | 5.8  | 6.1 | 3   |
| 10  | 4  | 3    | 5.4 | 11  |
| 11  | 18 | 6    | 7.3 | 4.5 |
| 12  | 14 | 5.5  | 6.6 | 5.5 |
| 13  | 32 | 9    | 6.5 | 2.5 |
| 14  | 6  | 1.1  | 5.8 | 7   |
| 15  | 8  | 2.1  | 7.1 | 9   |
| 16  | 37 | 10   | 8.5 | 2   |
| 17  | 25 | 7    | 5.5 | 3   |
| 18  | 15 | 5    | 5   | 4.5 |
| 19  | 30 | 9.3  | 7.9 | 3   |
| 20  | 10 | 4.4  | 4.5 | 7.9 |

## Method

The model is:

$$\hat{Y} = w_0 + w_1 X_1 + w_2 X_2 + w_3 X_3$$

1. **Build X and Y.** X is a 20 x 4 matrix with a column of ones (for the intercept w0) followed by X1, X2, X3. Y is a 20 x 1 vector.
2. **Compute X<sup>T</sup>X** (4 x 4).
3. **Compute (X<sup>T</sup>X)<sup>-1</sup>** and check that multiplying it by X<sup>T</sup>X gives the identity matrix.
4. **Compute X<sup>T</sup>Y** (4 x 1), which holds the sums of Y, X1Y, X2Y and X3Y.
5. **Compute W = (X<sup>T</sup>X)<sup>-1</sup> X<sup>T</sup>Y.**

### Intermediate matrices

$$X^T X = \begin{bmatrix} 20 & 124.6 & 128.1 & 106.4 \\ 124.6 & 953.78 & 816.01 & 542.91 \\ 128.1 & 816.01 & 841.87 & 661.1 \\ 106.4 & 542.91 & 661.1 & 731.66 \end{bmatrix}$$

$$(X^T X)^{-1} = \begin{bmatrix} 3.739545 & -0.098741 & -0.357360 & -0.147649 \\ -0.098741 & 0.011100 & -0.001867 & 0.007810 \\ -0.357360 & -0.001867 & 0.053284 & 0.005208 \\ -0.147649 & 0.007810 & 0.005208 & 0.012337 \end{bmatrix}$$

$$X^T Y = \begin{bmatrix} 391 \\ 2952.9 \\ 2606.8 \\ 1537.5 \end{bmatrix}$$

## Result

| Weight | Value |
|--------|-------|
| w0 (Intercept) | 12.011393 |
| w1 (X1) | 1.308941 |
| w2 (X2) | 1.667202 |
| w3 (X3) | -2.123030 |

**Best-fit equation:**

$$\hat{Y} = 12.0114 + 1.3089 X_1 + 1.6672 X_2 - 2.1230 X_3$$

**Goodness of fit:** SSE = 159.47, SST = 2158.95, **R² = 0.9261**, so the model explains about 92.6% of the variation in Y.

X1 and X2 increase Y, while X3 decreases it.

## Plots

All plots are drawn without a grid.

### Scatter plot of the data
![Scatter plot](images/scatter_plot.png)

### Best-fit line against the data points
With three variables the real fit is a hyperplane in 4D. To draw a 2D line for each variable, the other two are held at their mean values, using the weights from W.

![Best-fit lines](images/best_fit_lines.png)

### Actual vs fitted values by observation
![Actual vs fitted](images/actual_vs_fitted.png)

### Actual vs predicted
The closer the points are to the red y = x line, the better the fit.

![Actual vs predicted](images/actual_vs_predicted.png)

## Files

```
class_3/
├── ML_MLR.ipynb
├── README.md
└── images/
    ├── scatter_plot.png
    ├── best_fit_lines.png
    ├── actual_vs_fitted.png
    └── actual_vs_predicted.png
```

[Back to all classes](../README.md)
