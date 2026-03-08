# ML Assignment 1 – Boston Housing Price Prediction

**Course:** MSCS – Machine Learning | FAST-NUCES Islamabad  
**Reference Paper:** Zhang, Y. (2021). *Housing Price Prediction Based on Multiple Linear Regression.* Scientific Programming, Wiley.

---

## Overview

This repository contains a **step-by-step solution** to ML Assignment 1.  
Each task is a **separate, self-contained Jupyter notebook**.  
Run them **one at a time** — each task saves its outputs so the next task can load them.

---

## How to Run (Step by Step)

### 1 · Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels notebook
```

### 2 · Start Jupyter
```bash
jupyter notebook
```

### 3 · Open and run each notebook in order

| Step | Notebook | Marks | What it does |
|------|----------|-------|-------------|
| **Step 1** | `Task1_EDA.ipynb` | 10 | Load data, distributions, skewness, correlation, outlier detection |
| **Step 2** | `Task2_Preprocessing.ipynb` | 15 | Winsorize, encode, Z-score scale, 80/20 split |
| **Step 3** | `Task3_Paper_Replication.ipynb` | 15 | OLS via Spearman selection, metrics vs paper |
| **Step 4** | `Task4_Assumption_Verification.ipynb` | 20 | Linearity, normality, homoscedasticity, VIF |
| **Step 5** | `Task5_Regularisation.ipynb` | 20 | Ridge + Lasso with 10-fold CV, model comparison |
| **Step 6** | `Task6_Critical_Analysis.ipynb` | 20 | 650-word structured critique of Zhang (2021) |

> **Important:** Each notebook saves its results to the `outputs/` folder.  
> The next notebook loads from there. Always run in order: 1 → 2 → 3 → 4 → 5 → 6.

---

## Data Flow Between Tasks

```
Task 1 ──saves──▶ outputs/data_raw.pkl
Task 2 ──loads──▶ data_raw.pkl  ──saves──▶ outputs/preprocessed.pkl
Task 3 ──loads──▶ preprocessed.pkl  ──saves──▶ outputs/ols_results.pkl
Task 4 ──loads──▶ preprocessed.pkl + ols_results.pkl  ──saves──▶ outputs/assumption_results.pkl
Task 5 ──loads──▶ preprocessed.pkl + ols_results.pkl  ──saves──▶ outputs/regularisation_results.pkl
Task 6 ──loads──▶ assumption_results.pkl + regularisation_results.pkl
```

---

## Dataset

Boston Housing Dataset loaded from open-source CSV (no sklearn dependency —
`load_boston` was removed in sklearn ≥ 1.2).  
**506 samples · 13 predictor features · 1 target (`medv` = median home value, $1000s)**

---

## Key Results

### Task 3 – OLS Replication
| Metric | Our OLS (Train) | Our OLS (Test) | Paper (Zhang 2021) |
|--------|-----------------|----------------|-------------------|
| R²     | 0.709           | 0.655          | 0.740             |
| Adj R² | 0.703           | 0.625          | 0.735             |
| RMSE   | 5.031           | 5.033          | 4.823             |
| MAE    | 3.613           | 3.267          | 3.382             |

### Task 4 – Assumption Verification
| Assumption | Verdict | Key Evidence |
|-----------|---------|-------------|
| Linearity | Partial ⚠️ | LOWESS shows mild curve |
| Normality | **VIOLATED** ✗ | Shapiro-Wilk p ≈ 0.000 |
| Homoscedasticity | **VIOLATED** ✗ | Breusch-Pagan LM = 43.42, p ≈ 0.000 |
| Multicollinearity | OK ✓ | Max VIF = 4.35 < 10 |

### Task 5 – Model Comparison (Test Set)
| Model | R² | RMSE | MAE | Best λ |
|-------|----|------|-----|--------|
| OLS (Paper Replication) | 0.655 | 5.033 | 3.267 | N/A |
| Ridge Regression | 0.692 | 4.753 | 3.119 | ~11.50 |
| **Lasso Regression** ✅ | **0.696** | **4.725** | **3.144** | ~0.016 |

**Recommended model:** Lasso — best test R², implicit feature selection, robust under heteroscedasticity.

---

## Alternative: Single Notebook

If you prefer everything in one file, `ML_Assignment_1.ipynb` contains all 6 tasks
merged into a single notebook that also runs top-to-bottom without errors.
