# AI for Anti-Money Laundering

## Overview
This project explores how machine learning techniques can be used to detect suspicious financial transactions related to money laundering.

The notebook performs exploratory data analysis (EDA), visualizes transaction patterns, addresses class imbalance, and evaluates machine learning models for identifying potentially illicit transactions.

The goal is to demonstrate how AI can support **transaction monitoring systems in Anti-Money Laundering (AML)** by improving detection of suspicious activities.

---

## Dataset

This project uses a **synthetic AML transaction monitoring dataset** available on Kaggle:

Dataset:  
`berkanoztas/synthetic-transaction-monitoring-dataset-aml`

The dataset is automatically downloaded in the notebook using `kagglehub`.

The dataset contains transaction-level information such as:

- Transaction date
- Transaction amount
- Payment type
- Transaction labels indicating potential laundering activity (`Is_laundering`)

The dataset is **highly imbalanced**, reflecting real-world AML detection challenges where suspicious transactions are rare.

---

## Project Workflow

### 1. Data Import
- Import required Python libraries
- Download dataset from Kaggle
- Load transaction data into a Pandas dataframe

### 2. Exploratory Data Analysis (EDA)

Initial analysis of the transaction data including:

- Class distribution of suspicious vs normal transactions
- Transaction trends over time
- Distribution of suspicious transaction amounts
- Suspicious transactions by payment type

Visualizations include:
- Pie charts
- Time series plots
- Scatter plots
- Aggregated transaction analyses

### 3. Data Preparation

Key preprocessing steps include:

- Converting transaction dates to datetime
- Removing invalid or missing timestamps
- Preparing data for machine learning models

### 4. Handling Class Imbalance

Because suspicious transactions are rare, the notebook applies:

- **Random Oversampling** using `imblearn`

This helps prevent the model from being biased toward the majority class.

### 5. Model Evaluation

Model performance is evaluated using multiple metrics:

- Accuracy
- Precision
- Recall
- ROC AUC
- Precision–Recall AUC
- Confusion matrix

These metrics are important in AML contexts where **false negatives (missed suspicious transactions)** can be particularly costly.

---

## Technologies Used

The project uses the following Python libraries:

- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- imbalanced-learn  
- scipy  
- kagglehub  

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/aml-ai-project.git
cd aml-ai-project
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn scipy kagglehub
```

---

## Running the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

```
AI for Anti-Money Laundering.ipynb
```

Run the cells sequentially.

The dataset will automatically download from Kaggle the first time the notebook runs.

---

## Key AML Challenges Demonstrated

This project illustrates several real-world AML challenges:

- Extreme **class imbalance**
- Large volumes of transactions
- Detecting suspicious patterns in noisy data
- Trade-offs between false positives and false negatives

---

## Disclaimer

The dataset used in this project is **synthetic** and does not contain real financial transaction data.

This notebook is intended for **educational and experimental purposes only** and should not be used as a production AML detection system.
