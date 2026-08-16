<<<<<<< HEAD
# ChurnModel

Customer Churn Prediction

A machine learning project that predicts whether a bank customer is likely to churn (leave the bank) using customer demographic, account, and engagement data.

Project Overview
=======
# Customer Churn Prediction

A machine learning project that predicts whether a bank customer is likely to churn (leave the bank) using customer demographic, account, and engagement data.

## Project Overview
>>>>>>> 21b27d5 (Readme)

Customer churn directly affects retention, revenue, and customer acquisition costs. This project builds a classification pipeline to identify customers who are more likely to exit, allowing a bank to prioritize retention efforts toward higher-risk customers.

The project covers the complete workflow from exploratory data analysis and feature engineering to model benchmarking and hyperparameter tuning.

<<<<<<< HEAD
Dataset

The dataset contains 10,000 customer records with customer profile and banking-related attributes.

Key Features

Feature

Description

CreditScore

Customer credit score

Geography

Customer location

Gender

Customer gender

Age

Customer age

Tenure

Number of years with the bank

Balance

Account balance

NumOfProducts

Number of bank products used

HasCrCard

Whether the customer owns a credit card

IsActiveMember

Whether the customer is an active member

EstimatedSalary

Estimated customer salary

Exited

Target variable: 1 = churned, 0 = retained

Identifiers such as CustomerId and Surname are not treated as meaningful predictive information.

Workflow

1. Exploratory Data Analysis

Inspected dataset structure, data types, and descriptive statistics

Examined numerical and categorical variables

Analysed customer churn patterns

Checked numerical variables for outliers

Visualised relationships between customer characteristics and churn

2. Feature Engineering

Additional features were created to improve the representation of customer behaviour:

NewTenure — tenure relative to customer age

NewCreditsScore — grouped credit-score bands

NewAgeScore — grouped age bands

NewBalanceScore — grouped balance bands

NewEstSalaryScore — grouped estimated-salary bands

Encoded categorical variables for modelling

3. Model Benchmarking

Seven classification algorithms were compared using cross-validation:

Model

Cross-Validation Accuracy

Logistic Regression

82.38%

K-Nearest Neighbors

81.96%

Decision Tree

78.47%

Random Forest

86.14%

Support Vector Classifier

84.69%

Gradient Boosting

86.46%

LightGBM

86.25%

4. Model Tuning

The strongest tree-based models were tuned further.

The final tuned LightGBM model achieved approximately:

86.73% cross-validated accuracy

Tuned LightGBM parameters used in the notebook:

=======
## Dataset

The dataset contains **10,000 customer records** with customer profile and banking-related attributes.

### Key Features

| Feature | Description |
|---|---|
| `CreditScore` | Customer credit score |
| `Geography` | Customer location |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `Tenure` | Number of years with the bank |
| `Balance` | Account balance |
| `NumOfProducts` | Number of bank products used |
| `HasCrCard` | Whether the customer owns a credit card |
| `IsActiveMember` | Whether the customer is an active member |
| `EstimatedSalary` | Estimated customer salary |
| `Exited` | Target variable: 1 = churned, 0 = retained |

Identifiers such as `CustomerId` and `Surname` are not treated as meaningful predictive information.

## Workflow

### 1. Exploratory Data Analysis
- Inspected dataset structure, data types, and descriptive statistics
- Examined numerical and categorical variables
- Analysed customer churn patterns
- Checked numerical variables for outliers
- Visualised relationships between customer characteristics and churn

### 2. Feature Engineering
Additional features were created to improve the representation of customer behaviour:

- `NewTenure` — tenure relative to customer age
- `NewCreditsScore` — grouped credit-score bands
- `NewAgeScore` — grouped age bands
- `NewBalanceScore` — grouped balance bands
- `NewEstSalaryScore` — grouped estimated-salary bands
- Encoded categorical variables for modelling

### 3. Model Benchmarking

Seven classification algorithms were compared using cross-validation:

| Model | Cross-Validation Accuracy |
|---|---:|
| Logistic Regression | 82.38% |
| K-Nearest Neighbors | 81.96% |
| Decision Tree | 78.47% |
| Random Forest | 86.14% |
| Support Vector Classifier | 84.69% |
| Gradient Boosting | 86.46% |
| LightGBM | 86.25% |

### 4. Model Tuning

The strongest tree-based models were tuned further.

The final tuned **LightGBM** model achieved approximately:

**86.73% cross-validated accuracy**

Tuned LightGBM parameters used in the notebook:

```python
>>>>>>> 21b27d5 (Readme)
{
    "colsample_bytree": 0.5,
    "learning_rate": 0.01,
    "max_depth": 6,
    "n_estimators": 500
}
<<<<<<< HEAD

The tuned Gradient Boosting model achieved approximately 86.69% cross-validated accuracy.

Tech Stack

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

LightGBM

XGBoost

CatBoost

Jupyter Notebook

Repository Structure

=======
```

The tuned Gradient Boosting model achieved approximately **86.69%** cross-validated accuracy.

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- XGBoost
- CatBoost
- Jupyter Notebook

## Repository Structure

```text
>>>>>>> 21b27d5 (Readme)
ChurnModel/
│
├── churn-prediction-project.ipynb   # EDA, feature engineering and modelling
├── churn.csv                        # Customer churn dataset
└── README.md                        # Project documentation
<<<<<<< HEAD

How to Run

1. Clone the repository

git clone https://github.com/Ansh-Kotwal/ChurnModel.git
cd ChurnModel

2. Install the required libraries

pip install pandas numpy matplotlib seaborn scikit-learn lightgbm xgboost catboost jupyter

3. Launch Jupyter Notebook

jupyter notebook

Open:

churn-prediction-project.ipynb

and run the cells sequentially.

Business Interpretation

A churn model can help a bank move from broad retention campaigns to risk-based customer targeting. Customers with higher predicted churn probability can be prioritised for retention offers, relationship-manager outreach, product recommendations, or service interventions.

This makes the model useful not only as a classification exercise but also as a foundation for a customer-retention decision system.

Potential Improvements

Future versions of the project can extend the current modelling work by:

Optimising for recall, F1-score, ROC-AUC, or PR-AUC instead of accuracy alone

Handling class imbalance using class weights or resampling

Comparing SHAP-based feature importance across models

Adding probability-based churn risk bands

Building a Streamlit prediction dashboard

Converting the notebook workflow into reusable training and inference scripts

Tracking experiments and model versions

Deploying the final model through an API

Author

Ansh Kotwal

GitHub: Ansh-Kotwal
=======
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Ansh-Kotwal/ChurnModel.git
cd ChurnModel
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm xgboost catboost jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
churn-prediction-project.ipynb
```

and run the cells sequentially.

## Business Interpretation

A churn model can help a bank move from broad retention campaigns to **risk-based customer targeting**. Customers with higher predicted churn probability can be prioritised for retention offers, relationship-manager outreach, product recommendations, or service interventions.

This makes the model useful not only as a classification exercise but also as a foundation for a customer-retention decision system.

## Potential Improvements

Future versions of the project can extend the current modelling work by:

- Optimising for **recall, F1-score, ROC-AUC, or PR-AUC** instead of accuracy alone
- Handling class imbalance using class weights or resampling
- Comparing SHAP-based feature importance across models
- Adding probability-based churn risk bands
- Building a Streamlit prediction dashboard
- Converting the notebook workflow into reusable training and inference scripts
- Tracking experiments and model versions
- Deploying the final model through an API

## Author

**Ansh Kotwal**

GitHub: [Ansh-Kotwal](https://github.com/Ansh-Kotwal)
>>>>>>> 21b27d5 (Readme)
