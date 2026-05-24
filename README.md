# Loan Default Risk Analysis

## Overview
End-to-end credit risk analysis of 150,000 real borrowers using the 
Give Me Some Credit dataset. The project identifies key predictors of 
loan default, builds a logistic regression classification model, and 
segments borrowers into risk tiers to support credit decision-making.

## Tools Used
- **PostgreSQL + DBeaver** — data storage, quality audit, and SQL-based 
  cohort analysis
- **Python (pandas, numpy, sklearn, matplotlib, seaborn)** — data cleaning,
  feature engineering, model building and evaluation
- **Tableau Public** — interactive risk dashboard

## Key Findings
- Overall default rate: 6.68% — significant class imbalance handled using 
  balanced class weights in logistic regression
- Model AUC: 0.8641 — correctly ranks a risky borrower above a safe one 
  86% of the time
- Strongest default predictors: times 60-89 days late (coef: 1.51), 
  total late payments (coef: 0.86), credit utilization (coef: 0.72)
- Age is a significant risk reducer — older borrowers default at 2.26% 
  vs 11.56% for borrowers aged 21-30
- Risk segmentation results:
  - Very High risk: 22.2% actual default rate
  - High risk: 5.0% actual default rate
  - Medium risk: 1.3% actual default rate
  - Low risk: 0.2% actual default rate

## Methodology

### Data Cleaning
- Removed 14 borrowers with invalid ages (below 18 or above 100)
- Imputed 29,731 missing income values (19.82%) with median
- Capped revolving utilization outliers above 1.0
- Capped debt ratio at 99th percentile

### Feature Engineering
- `financial_stress` — average of credit utilization and debt ratio
- `total_late_payments` — sum of all late payment counts across buckets
- `income_per_dependent` — monthly income divided by number of dependents
- `credit_per_age` — open credit lines relative to borrower age
- `ever_90_days_late` — binary flag for any prior serious delinquency

### Model
- Algorithm: Logistic Regression with balanced class weights
- Train/test split: 80/20 stratified
- Features scaled using StandardScaler
- Evaluation metric: AUC-ROC (accuracy avoided due to class imbalance)

## SQL Analysis
Three analytical queries written against PostgreSQL:
- Default rate cohort analysis by age group
- Data quality audit (null rates, invalid values, class distribution)
- Risk segmentation using NTILE window functions across utilization 
  and debt ratio quartiles

## Dashboard
[View Live Dashboard](https://public.tableau.com/app/profile/ayaz.alakbarov/viz/LoanDefaultRiskAnalysis_17796417549300/Dashboard1)

## Project Structure
- /sql — three analytical SQL queries
- /notebooks — Jupyter notebook with full analysis and model
- loan_predictions.csv — test set with predicted risk scores for Tableau