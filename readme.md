# Data Mining & Predictive Modeling — MSc UCM

This is my data mining assignment for the MSc in Data Science at Universidad Complutense de Madrid (2025/26). The project covers the full analytical pipeline across three different datasets and methodological blocks — from data cleaning and regression all the way to time series and unsupervised learning.

It was a good exercise in making decisions under uncertainty and justifying them — which, coming from a clinical background where you're always reasoning from incomplete data, felt pretty familiar.

---

## Structure

The assignment is divided into three blocks, each with its own dataset and set of techniques.

---

### Block 1 — Data Cleaning & Regression
**Dataset:** `Datos_agricultura_25.csv` — agricultural data with continuous and binary target variables

This block covers the full preprocessing and modeling workflow:

- Data validation against variable specifications — type checking, range corrections, error detection
- Outlier and missing value analysis — detection, treatment decisions, and justification
- Variable selection using Cramér's V ranking and random control variables
- **Linear regression** — full reference model, R², residual analysis
- **Lasso regression** — automatic variable selection, model comparison
- Sequential backward feature selection with variable transformations
- **Logistic regression** — full and reduced models for binary target, cross-validation comparison

---

### Block 2 — Time Series
**Dataset:** `IPI_Esp.xlsx` — Spanish Industrial Production Index

- Time series decomposition and stationarity testing
- **Holt-Winters exponential smoothing** — model selection and residual validation
- **SARIMAX via auto-arima** — parameter significance, Ljung-Box test, predictive comparison between models

---

### Block 3 — Unsupervised Learning
**Dataset:** `Datos_drones_25.xlsx` — drone delivery operational data

- Correlation matrix analysis — multicollinearity identification and interpretation
- **KMO test** — dimensionality reduction adequacy assessment
- **PCA** — Kaiser criterion for component retention, component naming and characterization
- **K-means clustering** — optimal k selection, silhouette score, explained variance, biplot visualization, cluster profiling

---

## Tools & Libraries

- **Python** — Google Colab
- `pandas`, `numpy`, `statsmodels`, `scikit-learn`
- `matplotlib`, `seaborn`

---

## Context

This project was completed as part of the *Data Mining and Predictive Modeling* module of the MSc in Data Science at UCM Madrid, under Professor Guillermo Villarino.

---

*Bruno Inuggi — Nutritionist | MSc Data Science, UCM Madrid*
