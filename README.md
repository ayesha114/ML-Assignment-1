# ML Assignment 1 – Boston Housing Dataset
## FAST-NUCES Islamabad | MSCS – Machine Learning

Replication and critical extension of:
> Zhang, Y. (2021). *Housing Price Prediction Based on Multiple Linear Regression.*
> Scientific Programming, Wiley Online Library.
> https://onlinelibrary.wiley.com/doi/10.1155/2021/7678931

---

## Files

| File | Description |
|------|-------------|
| `ML_Assignment_1.ipynb` | Main Jupyter notebook – all 6 tasks |
| `boston_housing.csv` | Boston Housing dataset (synthetic fallback, mirrors real statistics) |
| `requirements.txt` | Python dependencies |

---

## Tasks Implemented

| Task | Marks | Description |
|------|-------|-------------|
| Task 1 | 10 | Exploratory Data Analysis (EDA) |
| Task 2 | 15 | Data Cleaning & Preprocessing |
| Task 3 | 15 | Replication of Zhang (2021) using OLS MLR |
| Task 4 | 20 | Assumption Verification (Linearity, Normality, Homoscedasticity, VIF) |
| Task 5 | 20 | Ridge & Lasso Regularisation with 10-Fold CV |
| Task 6 | 20 | Critical Analysis of Zhang (2021) |

---

## Setup & Run

```bash
pip install -r requirements.txt
jupyter notebook ML_Assignment_1.ipynb
```

The notebook loads data in the following order:
1. **CMU Statistics Library** (original source – requires internet)
2. **Local `boston_housing.csv`** (synthetic fallback with matching statistics)
3. **Generated synthetic data** (last resort – no files needed)
