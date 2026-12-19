
# Customer Churn Prediction

## Project Overview

This project explores customer churn in the telecommunications industry using machine learning.

The objective is to identify customers who are likely to leave a telecommunications company and investigate which customer characteristics are associated with churn.

The project uses the IBM Telco Customer Churn dataset and follows a machine learning workflow covering data exploration, preprocessing, model training, evaluation, and business recommendations.

## Business Problem

Customer churn can have a significant impact on a company's revenue and long-term growth.

By identifying customers who are at risk of leaving, a company may be able to take targeted actions to improve customer retention.

This project investigates how machine learning can support that process.

## Dataset

The project uses the IBM Telco Customer Churn dataset.

- Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Observations: 7,043 customers
- Features: 20 original columns, including the target variable
- Target variable: `Churn` (Yes/No)

The dataset contains information about customer demographics, services, contracts, and charges.

## Project Structure

```text
customer_churn_prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   └── 03_model_training.ipynb
│
├── src/
├── images/
├── README.md
└── requirements.txt
```

## Methodology

The project consists of three main stages.

### 1. Data Exploration

- Investigated dataset structure and data types.
- Examined missing and empty values.
- Analysed customer churn distribution.
- Explored relationships between customer characteristics and churn.

### 2. Data Preprocessing

- Converted `TotalCharges` to a numeric data type.
- Handled 11 missing values in `TotalCharges`.
- Removed the irrelevant `customerID` column.
- Separated features and target variable.
- Split the data into training and testing sets.
- Applied StandardScaler and OneHotEncoder using Scikit-learn pipelines.

### 3. Model Training and Evaluation

Three classification models were investigated:

- Balanced Logistic Regression
- Random Forest
- Gradient Boosting

The models were compared using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrices

Classification thresholds were also investigated to examine the trade-off between precision and recall.

## Results

Gradient Boosting achieved the highest validation F1-score among the three models.

The selected classification threshold was 0.4.

### Test Set Performance

| Metric | Score |
|---|---:|
| Accuracy | 79.0% |
| Precision | 59.7% |
| Recall | 64.4% |
| F1-score | 62.0% |

The confusion matrix showed:

- True Negatives: 872
- False Positives: 163
- False Negatives: 133
- True Positives: 241

The model correctly identified 241 of the 374 customers who actually churned.
## Key Findings

The exploratory analysis and feature importance results highlighted several interesting patterns:

- Month-to-month contracts were associated with a substantially higher churn rate.
- Customers who churned generally had shorter tenure.
- Fiber optic customers showed a relatively high churn rate.
- Electronic check users had a higher churn rate than customers using automatic payment methods.
- Contract type was the most important feature in the Gradient Boosting model.

These findings represent associations and model patterns, not proven causal relationships.

## Visualizations

### Customer Churn Distribution

![Customer Churn Distribution](images/churn_distribution.png)

### Customer Churn by Contract Type

![Customer Churn by Contract Type](images/churn_by_contract.png)

### Customer Tenure by Churn Status

![Customer Tenure by Churn Status](images/tenure_by_churn.png)

### Feature Importance

![Feature Importance](images/feature_importance.png)

## Business Recommendations

Based on the findings, potential business actions include:

- Investigating incentives for customers to switch to longer-term contracts.
- Improving onboarding and retention initiatives for newer customers.
- Investigating customer satisfaction among fiber optic users.
- Reviewing pricing structures and service packages.
- Evaluating additional security and technical support services.

These recommendations should be investigated further before implementation.

## Limitations

- The dataset represents a single telecommunications company.
- The model identifies patterns rather than causal relationships.
- The test dataset was inspected during earlier model comparisons, so the final test results are not based on a completely untouched holdout dataset.
- Further cross-validation, hyperparameter tuning, and independent testing could improve the evaluation process.

## Future Improvements

Potential future improvements include:

- Hyperparameter tuning using cross-validation.
- Testing additional machine learning algorithms.
- Applying SHAP for more detailed model explainability.
- Evaluating the model on a completely untouched test dataset.
- Exploring additional feature engineering techniques.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code
