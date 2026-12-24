# Customer Churn: Problem Framing and Baseline

RabTech Academy AI & ML internship task.

## Contents
- `churn_baseline.ipynb`: data checks, non-ML rule, logistic regression (leave-one-out), cost comparison
- `problem_framing_data_card_risk_register.pdf`: framing memo, responsible data card, abstention/monitoring/rollback plan, risk register
- `customer-churn-training.csv`: task dataset (12 rows)

## Run
    pip install pandas numpy scikit-learn jupyter
    jupyter notebook churn_baseline.ipynb

## Result
| Policy | Avoidable cost (INR) |
|---|---|
| Contact nobody | 3500 |
| Contact everyone | 1400 |
| Rule | 700 |
| Logistic regression | 200 |

This is a demonstration only. The data has 12 rows and the classes separate perfectly on several columns, which suggests leakage or a constructed sample. Cost figures are assumptions.
