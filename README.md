# ML Assignment 1 – Boston Housing Price Prediction

**Course:** MSCS – Machine Learning | FAST-NUCES Islamabad  
**Reference Paper:** Zhang, Y. (2021). *Housing Price Prediction Based on Multiple Linear Regression.* Scientific Programming, Wiley.

## Overview

This repository contains a complete solution to ML Assignment 1, implementing the full machine learning pipeline described in the assignment brief using the Boston Housing Dataset.

## Contents

| File | Description |
|------|-------------|
| `ML_Assignment_1.ipynb` | Main Jupyter notebook — runs top-to-bottom without errors |

## Task Summary

| Task | Marks | Description |
|------|-------|-------------|
| Task 1 | 10 | Exploratory Data Analysis (EDA) |
| Task 2 | 15 | Data Cleaning & Preprocessing |
| Task 3 | 15 | Paper Replication (OLS MLR + Spearman feature selection) |
| Task 4 | 20 | Assumption Verification (Linearity, Normality, Homoscedasticity, VIF) |
| Task 5 | 20 | Regularisation & Model Comparison (Ridge, Lasso, 10-fold CV) |
| Task 6 | 20 | Critical Analysis of Zhang (2021) |

## Setup

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels notebook
jupyter notebook ML_Assignment_1.ipynb
```

## Dataset

The Boston Housing Dataset is loaded directly from an open-source CSV (no sklearn dependency since `load_boston` was deprecated in sklearn ≥ 1.2). The dataset has **506 samples**, **13 predictor features**, and 1 target variable (`medv` — median house value in $1000s).

## Key Results

| Model | Test R² | Test RMSE | Test MAE | Best λ |
|-------|---------|-----------|---------|--------|
| OLS (Paper Replication) | 0.655 | 5.033 | 3.267 | N/A |
| Ridge Regression | 0.692 | 4.753 | 3.119 | ~11.50 |
| Lasso Regression | 0.696 | 4.725 | 3.144 | ~0.016 |

**Recommended model:** Lasso Regression (best test R², implicit feature selection, robust under heteroscedasticity)