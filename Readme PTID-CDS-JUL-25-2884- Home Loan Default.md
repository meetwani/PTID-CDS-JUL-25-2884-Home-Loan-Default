# 🏠 Home Loan Default – Risk Management

### 

### Project Team ID: PTID-CDS-JUL-25-2884

### 

### 

### 📌Team Members



### 1.Meet Wani

### 2.Deepak Jadhav





### 📌 Project Overview

### 

### This project focuses on predicting the risk of home loan defaults using machine learning models. Loan defaults are a major concern for banks and financial institutions as they affect profitability and financial stability. By leveraging historical loan application data, this project aims to identify risky borrowers before approving loans.

### 

### 🎯 Objectives

### 

### Analyze applicant and financial data to detect key risk factors.

### 

### Build predictive models to classify customers as likely to default or not default.

### 

### Compare different machine learning models and select the best-performing one.

### 

### Provide actionable insights for banks to improve credit risk assessment.

### 

### 📂 Dataset

### 

### The dataset includes:

### 

### Applicant financial and demographic details

### 

### Loan history and repayment records

1. ### 

### Credit bureau data

### 

### (Exact dataset source not provided in the notebook, you can update here if required.)

### 

### 🛠️ Methodology

### 

1. ### Business Understanding – Define the problem in the context of banking.

### 

### 2.Data Understanding \& Preprocessing – Handle missing values, encoding, and balancing.

### 

### 3.Exploratory Data Analysis (EDA) – Visualize patterns, correlations, and risk factors.

### 

### 4.Model Selection – Train and evaluate multiple models.

### 

* ### Logistic Regression

### 

* ### Random Forest

### 

* ### XGBoost

### 

* ### LightGBM

### 5.Evaluation Metrics – ROC-AUC, Accuracy, Precision, Recall, F1-Score



### ============================================================

### MODEL PERFORMANCE COMPARISON

### ============================================================

### &nbsp;                Model  ROC-AUC  Accuracy  Precision  Recall  F1-Score

### 3             LightGBM   0.7326    0.9183     0.3821  0.0189    0.0361

### 2              XGBoost   0.7307    0.9181     0.3886  0.0260    0.0487

### 1        Random Forest   0.6547    0.8807     0.1593  0.1116    0.1312

### 0  Logistic Regression   0.6475    0.8172     0.1555  0.2854    0.2013





### 📌 Conclusion

### 

* ### LightGBM achieved the highest performance (ROC-AUC 0.7326).
* ### Random Forest was less suitable since it is rule-based and didn’t capture complex patterns.
* ### The project demonstrates how machine learning can improve risk assessment and reduce financial losses for banks.

### 

### 📖 References

### 

* ### Scikit-learn Documentation
* ### XGBoost \& LightGBM official docs
* ### Credit risk modeling research papers
