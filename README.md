# Data Analytics Projects

## 1. Customer Churn Prediction (`churn/`)
EDA plus Logistic Regression, Random Forest and XGBoost on IBM Telco data (7,043 customers).

| Model | Accuracy | Recall | ROC-AUC |
|---|---|---|---|
| Logistic Regression | 0.738 | 0.783 | 0.842 |
| Random Forest | 0.762 | 0.778 | 0.841 |
| XGBoost | 0.742 | 0.791 | 0.844 |

Churn rate is high for month-to-month contracts (42.7%), electronic check payers (45.3%) and fiber optic users (41.9%).

## 2. Market Basket Analysis (`basket/`)
FP-Growth on 9,835 grocery transactions: 134 rules with lift > 1.5.

Insights: place root vegetables near other vegetables and beef (beef -> root vegetables, lift 3.04); bundle yogurt with curd and milk (lift 2.76).

## Run
    pip install -r requirements.txt
Open each notebook from its own folder and Run All.
