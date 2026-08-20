# Loan Default Risk Analysis — Practical Exam

**Course:** Mathematics & Advanced Statistics
**Dataset:** `loan_applications.csv` (5,000 records, AI-generated)

## 📌 Project Overview

This project applies statistical and probability theory, combined with Python-based
analysis, to evaluate loan default risk using a simulated bank loan applications dataset.

## 📁 Files

| File | Description |
|---|---|
| `loan_applications.csv` | Dataset of 5,000 customer loan records |
| `Practical Part_B` | Jupyter notebook with all Part B calculations & plots |
| `Practical Part A` | Final report: theory answers, outputs, insights |
| `README.md` | This file |

## 📊 Dataset Schema

| Column | Type | Description |
|---|---|---|
| `Customer_ID` | string | Unique customer identifier |
| `Age` | int | Customer age (21–65) |
| `Income` | int | Annual income |
| `Loan_Amount` | int | Loan amount requested |
| `Credit_Score` | int | Credit score (300–850) |
| `Loan_Term` | int | Loan term in months |
| `Default_Status` | Yes/No | Whether the customer defaulted on the loan |

## 🧮 Exam Structure

**Part A — Theory:** Mean/Median/Mode, Std Dev vs Variance, Random Variables,
Conditional Probability, Bayes Theorem, Empirical vs Theoretical Probability,
Poisson Distribution, Eigenvalues & Eigenvectors.

**Part B — Practical (Python):**
1. Central Tendency & Dispersion (Income, Loan_Amount)
2. Probability & Events (default probability, contingency table, conditional probability)
3. Distributions & Visualization (histogram + Gaussian curve, skewness/kurtosis, Q-Q plot)
4. Linear Algebra Application (dot product, Norm 2, angle between customer vectors)

## 🔑 Key Insights

- Overall loan default rate: **~22.9%**
- P(Default | Credit_Score < 600): **~55%**
- Credit Score is the strongest visible driver of default risk
- Income and Loan_Amount are right-skewed distributions
- Customer financial vectors show varying similarity (angle) in Income-to-Loan profile


## 🛠 Tools Used

Python · pandas · numpy · matplotlib · scipy · Jupyter Notebook
