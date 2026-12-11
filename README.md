# Machine Learning Laboratory | Semester VI

A collection of classroom implementations, mathematical derivations, data analysis exercises and machine learning algorithms completed as part of the sixth-semester Machine Learning coursework at KIIT University.

## Student Information

| Attribute | Details |
|-----------|---------|
| Name | Kunal Shaw |
| Roll Number | 2405508 |
| Section | CSE 48 |
| Branch | Computer Science and Engineering |
| Semester | VI |
| University | KIIT University |
| Subject | Machine Learning |
| Academic Session | 2026-27 |

## About the Repository

This repository documents my Machine Learning coursework, class by class, from fundamental data analysis to mathematical implementations of machine learning algorithms.

The focus is on understanding the underlying mathematics, statistics and algorithmic logic before using high-level machine learning libraries. Each class has its own folder with a notebook and a README explaining the work.

## Coursework Progress

| Class | Date | Topic | Notebook |
|-------|------|-------|----------|
| 01 | 08 Dec 2026 | Exploratory Data Analysis | [class_1](class_1) (to be added) |
| 02 | 10 Dec 2026 | Simple Linear Regression | [`ML_Regression.ipynb`](class_2/ML_Regression.ipynb) |
| 03 | 11 Dec 2026 | Multiple Linear Regression | [`ML_MLR.ipynb`](class_3/ML_MLR.ipynb) |

## Topics Covered

### 01. Exploratory Data Analysis
- Dataset inspection and descriptive statistics
- Missing value analysis
- Data distribution and visualisation
- Trend and pattern identification

### 02. Simple Linear Regression
- Relationship between one independent and one dependent variable
- Finding the slope and intercept of the best-fit line
- Plotting the regression line against the data
- Sales trend forecast using a time index (t = Year - 2019)

### 03. Multiple Linear Regression
- Regression with three independent variables
- Closed-form matrix method (Normal Equation): W = (XᵀX)⁻¹XᵀY
- Weights computed using only matrix transpose, multiplication and inverse (no sklearn)
- Scatter plots, best-fit lines, actual vs predicted plots and R² score

## Repository Structure

```
ML_Kunal_CSE48_2405508/
├── README.md
├── requirements.txt
├── class_1/
├── class_2/
│   ├── ML_Regression.ipynb
│   ├── README.md
│   └── images/
└── class_3/
    ├── ML_MLR.ipynb
    ├── README.md
    └── images/
```

## How to Run

```bash
git clone https://github.com/myselfkunal/ML_Kunal_CSE48_2405508.git
cd ML_Kunal_CSE48_2405508
pip install -r requirements.txt
jupyter notebook
```

Open the notebook inside any class folder and run all cells. Notebooks can also be opened in Google Colab.
