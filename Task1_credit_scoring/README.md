<div align="center">

# 💳 Credit Scoring Model
### Predicting loan default risk with Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rosiee19/CodeAlpha_Tasks/blob/main/Task1_Credit_Scoring/CodeAlpha_CreditScoring.ipynb)

**🏢 CodeAlpha Machine Learning Internship – Task 1**

</div>

---

## 🚀 Project Overview
Banks must decide whether a customer is likely to repay a loan. This project builds a **credit scoring model** that uses a person's financial history (income, debt, payment behaviour) to predict whether they will face **serious delinquency (90+ days past due) within 2 years**.

- `0` ➜ ✅ Safe customer
- `1` ➜ ⚠️ Risky customer

📂 **Dataset:** [Give Me Some Credit (Kaggle)](https://www.kaggle.com/c/GiveMeSomeCredit) — about **104,800 customers** after cleaning, with only **~6.6% defaulters** (a highly imbalanced problem).

---

## 🎯 Objective
Build and compare classification models that identify risky borrowers, and evaluate them with metrics that are **meaningful for imbalanced data** — Precision, Recall, F1-Score and ROC-AUC — instead of accuracy alone.

---

## ✨ Key Features
- 🔍 **Exploratory Data Analysis** – class imbalance check, correlation heatmap, default rate vs late payments
- 🧹 **Careful data cleaning** – fake `96/98` codes fixed, outliers capped, missing income handled with a missing-flag
- 🛡️ **No data leakage** – data split *before* cleaning; medians and caps learned from the training set only
- 🧠 **Feature engineering** – `TotalLatePayments`, `HasLatePayment`, `MonthlyDebtAmount`, `IncomePerPerson`, `AgeGroup`
- ⚖️ **Imbalance handling** – class weights plus **decision-threshold tuning** on a validation set
- 🤖 **4 models compared** – Logistic Regression, Decision Tree, Random Forest, HistGradientBoosting
- 🔁 **5-fold cross-validation** – to check that scores are stable
- 📈 **ROC and Precision-Recall curves**, plus confusion matrices
- 💡 **Explainability** – Logistic Regression coefficients and permutation importance

---

## 🛠️ Technologies Used
| Category | Tools |
|---|---|
| 💻 Language | Python |
| 📊 Data | Pandas, NumPy |
| 🧠 Machine Learning | scikit-learn |
| 📈 Visualization | Matplotlib, Seaborn |
| ☁️ Environment | Google Colab / Jupyter Notebook |

---

## ⚙️ Installation & Setup
```bash
# 1. Clone the repository
git clone https://github.com/rosiee19/CodeAlpha_Tasks.git
cd
