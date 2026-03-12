# AI for Anti-Money Laundering

This project applies machine learning techniques to detect suspicious financial transactions in an anti-money laundering (AML) dataset. The goal is to build predictive models that identify potentially illicit activity while improving interpretability using explainable AI methods.

## Project Overview

Financial institutions process millions of transactions daily, making manual detection of money laundering extremely difficult. Machine learning can assist by identifying patterns that are indicative of suspicious behaviour.

In this project, several gradient boosting models were trained and evaluated to classify transactions as legitimate or potentially fraudulent. To improve transparency and trust in model predictions, SHAP explainability techniques were applied.

## Methods

### Data Preprocessing
- Feature engineering on transaction data
- Creation of cyclical time features
- Train-test split
- Handling of categorical variables
- Addressing class imbalance using oversampling techniques

### Machine Learning Models
The following models were implemented and compared:

- XGBoost
- CatBoost
- LightGBM

Additionally, an autoencoder-based anomaly detection model was explored.

### Model Evaluation
Models were evaluated using:
- ROC-AUC
- Precision-Recall metrics
- Confusion matrices

### Explainability
To interpret model predictions and identify key drivers of suspicious transactions, SHAP (SHapley Additive exPlanations) was applied to the trained models.

## Key Insights

- Gradient boosting models performed strongly on the AML classification task.
- Explainability methods such as SHAP provide valuable insights into which transaction features contribute most to suspicious activity predictions.
- Handling class imbalance is critical when modelling financial crime detection problems.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- CatBoost
- LightGBM
- SHAP
- Imbalanced-learn

## Repository Structure
