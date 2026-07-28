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


## Model Building

Implemented and evaluated the following machine learning models:

1. Logistic Regression
2. Random Forest Classifier
3. XGBoost Classifier

### Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

### Model Comparison

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|------|------|------|------|------|------|
| Logistic Regression | 0.789 | 0.699 | 0.361 | 0.476 | 0.652 |
| Random Forest | 0.788 | 0.640 | 0.465 | 0.539 | 0.685 |
| XGBoost | 0.772 | 0.577 | 0.532 | 0.554 | 0.695 |

### Selected Model

XGBoost was selected as the final model due to:

- Highest Recall
- Highest F1 Score
- Highest ROC-AUC Score

This makes it more suitable for identifying customers who are likely to churn.

## Feature Importance Analysis

Top features identified by XGBoost:

1. InternetService_Fiber optic
2. Contract_Two year
3. InternetService_No
4. Contract_One year
5. tenure
6. StreamingMovies_Yes
7. MultipleLines_Yes
8. PaymentMethod_Electronic check
9. OnlineSecurity_Yes
10. TechSupport_Yes

## Business Insights

- Fiber optic customers are more likely to churn.
- Long-term contracts improve customer retention.
- New customers exhibit higher churn rates.
- Electronic check users have a higher probability of churning.
- Additional services such as Online Security and Tech Support contribute to customer retention.

## Recommendations

1. Promote one-year and two-year contracts.
2. Improve Fiber Optic customer experience.
3. Introduce loyalty programs for new customers.
4. Encourage adoption of Tech Support and Online Security services.
5. Investigate churn trends among Electronic Check users.

## Installation

```bash
git clone https://github.com/Krrishika29/Customer-Churn-Prediction.git

cd Customer-Churn-Prediction

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt
```

## Usage

1. Download the IBM Telco Customer Churn dataset.
2. Place the CSV file inside the `data/` directory.
3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

- `notebooks/churn_analysis.ipynb`

5. Run all cells sequentially.
