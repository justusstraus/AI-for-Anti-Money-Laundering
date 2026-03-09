# AI for Anti-Money Laundering

## Overview

This project applies machine learning techniques to detect potential money-laundering activity in financial transaction data. The objective is to build models that distinguish **suspicious transactions from legitimate ones**, improving upon traditional rule-based monitoring systems.

Anti-money laundering (AML) systems traditionally rely on static rules, which often generate large numbers of false positives and may fail to detect complex laundering patterns. Machine learning offers a data-driven approach that can identify behavioural anomalies and hidden transaction patterns in large financial datasets.

This project explores how supervised and unsupervised machine learning models can detect suspicious financial activity.

---

## Problem Statement

Financial institutions process millions of transactions daily. Among these, a small fraction may involve **illicit financial activity such as money laundering**.

The goal of this project is to:

- identify suspicious transaction patterns
- reduce false positives compared to rule-based detection
- evaluate the effectiveness of machine learning models for AML detection

---

## Dataset

The analysis uses a **synthetic financial transaction dataset** designed to simulate real-world banking activity.

The dataset includes information such as:

- transaction timestamp
- sending and receiving institutions
- payment amount
- transaction currency
- payment type

The dataset contains both **legitimate and suspicious transactions**, enabling the training and evaluation of classification models.

---

## Methodology

The project follows a typical machine learning workflow:

### 1. Data Preprocessing

- data cleaning
- feature selection
- handling missing values
- scaling numerical features

### 2. Exploratory Data Analysis

- transaction distribution analysis
- identification of anomalous transaction values
- correlation analysis

### 3. Model Development

Machine learning models are trained to classify transactions as **suspicious or legitimate**.

Models explored include:

- Random Forest
- Gradient Boosting / XGBoost
- other classification models

### 4. Model Evaluation

Models are evaluated using metrics such as:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

These metrics help assess how well the model identifies suspicious activity while limiting false positives.

---


---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Jupyter Notebook  

---

## Key Insights

The project demonstrates that machine learning models can detect **complex behavioural patterns in transaction data** that may not be captured by static AML rules.

Such approaches can help financial institutions:

- detect suspicious activity earlier
- reduce manual review workload
- improve compliance monitoring systems

---

## Future Improvements

Possible extensions include:

- graph-based analysis of transaction networks
- anomaly detection models
- deep learning approaches
- real-time AML monitoring systems
