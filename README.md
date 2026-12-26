# 📈 Salary Prediction: Linear vs. Polynomial Regression

This notebook demonstrates a comparative study of **Linear Regression** and **Polynomial Regression** models used to predict an employee's salary based on their position level.

## 📝 Project Overview
The goal is to fit models to historical level-vs-salary data and determine which model provides a better fit. This is a classic problem of handling non-linear relationships in data.

### 🗃️ Dataset Summary
The dataset consists of two primary columns:
* **`Level`**: The position level of the employee (independent variable, $X$ ranging from 1 to 10).
* **`Salary`**: The corresponding salary (dependent variable, $Y$ ranging from $45,000 to $1,000,000).

```python
# Shape of the dataset
(10, 2)
```

---

## ⚙️ Steps Executed in this Notebook

### 1. 📤 Data Ingestion & Preparation
* Uploaded `dataset.csv` using Colab's file upload interface.
* Loaded and parsed the data into a Pandas DataFrame (`dataset`).
* Separated features into:
  * $X$ = Position Levels
  * $Y$ = Salaries

### 2. 📉 Simple Linear Regression
* Trained a standard `LinearRegression` model from `scikit-learn` directly on $(X, Y)$.
* Visualized the prediction line versus the actual data points. 
* *Observation:* The simple linear model underperforms significantly due to the non-linear, exponential-like curve of actual salaries at higher levels.

### 3. 🌀 Polynomial Regression (Degree = 3)
* Transformed the feature $X$ into polynomial features of degree 3 ($x, x^2, x^3$) using `PolynomialFeatures`.
* Trained a new `LinearRegression` model using the transformed polynomial space.
* *Observation:* The polynomial curve fits the data points much closer, capturing the rapid salary growth at higher position levels.

### 4. 🔮 Salary Prediction Example
Using our trained Polynomial Regression model, we predicted the salary for an employee at **Level 10**:
* **Predicted Salary:** ~$950,461.54
* **Actual Salary:** $1,000,000

---
