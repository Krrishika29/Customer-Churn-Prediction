# Customer Churn Prediction

## Problem Statement

Predict whether a telecom customer will churn based on demographic, account, and service-related information.

## Dataset

IBM Telco Customer Churn Dataset

- Rows: 7043
- Columns: 21

Place the dataset inside:

data/WA_Fn-UseC_-Telco-Customer-Churn.csv

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- Jupyter Notebook

## Progress

### Day 1

- Loaded dataset.
- Performed initial data inspection.
- Identified data types.
- Detected blank values in `TotalCharges`.
- Checked duplicates.
- Created a data dictionary.

### Day 2

### Data Cleaning

- Converted `TotalCharges` from object to float.
- Detected 11 hidden missing values represented as blank strings.
- Removed affected records (<0.2% of the dataset).
- Final dataset size: 7032 rows.

## Initial Findings

1. The dataset contains 7032 records after cleaning.
2. Approximately 26.5% of customers churned.
3. The problem is a binary classification task.
4. The dataset exhibits moderate class imbalance.

## Exploratory Data Analysis

Completed analyses:

- Churn Distribution
- Gender vs Churn
- Senior Citizen vs Churn
- Contract Type vs Churn

Key Findings:

1. Gender has minimal impact on churn.
2. Senior citizens churn more frequently.
3. Month-to-month customers exhibit significantly higher churn rates.

## Key Findings

- Approximately 26.5% of customers churned.
- Month-to-month customers exhibit the highest churn rates.
- Senior citizens churn more frequently.
- Customers with higher monthly charges are more likely to churn.
- Fiber optic users exhibit elevated churn rates.
- Electronic check is associated with higher churn.
- Tenure is strongly correlated with TotalCharges.

### Day 3

## Feature Engineering

Created custom features:

1. TenureGroup
2. AvgMonthlySpend
3. HasFamily
4. NumServices
5. HighMonthlyCharge

Preprocessing:

- One-hot encoding
- Label encoding
- Feature scaling
- Stratified train-test split
