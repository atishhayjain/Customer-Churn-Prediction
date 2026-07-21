# Customer Churn Prediction using Logistic Regression

## Objective

This project builds a Logistic Regression model to predict whether a telecommunications customer is likely to churn. The prediction is based on customer demographic details, account information, and telecom service usage.

## Dataset

The dataset used is the [Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

> The dataset is not included in this repository. Please download it from Kaggle using the link above.

## Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

1. Loaded the Telco Customer Churn dataset using Pandas.
2. Displayed and examined the first five records.
3. Identified numerical, categorical, and target variables.
4. Checked the dataset for missing values.
5. Converted `TotalCharges` into numeric format and handled missing values.
6. Removed `customerID` because it is only an identifier.
7. Encoded categorical variables using One-Hot Encoding.
8. Split the data into 80% training data and 20% testing data.
9. Built and trained a Logistic Regression model.
10. Evaluated the model using Accuracy, Precision, Recall, F1-Score, and a Confusion Matrix.

## Results

| Metric | Score |
|---|---:|
| Accuracy Score | 0.8055 |
| Precision | 0.6572 |
| Recall | 0.5588 |
| F1-Score | 0.6040 |

The model correctly predicted approximately 80.55% of the customer churn outcomes.

### Confusion Matrix Summary

- Correctly predicted no-churn customers: 926
- Incorrectly predicted churn customers: 109
- Churn customers missed by the model: 165
- Correctly predicted churn customers: 209

## Key Observations

- The model achieved good overall accuracy, correctly classifying most customer churn outcomes.
- When the model predicted churn, approximately 65.72% of those predictions were correct.
- The recall score shows that the model identified 55.88% of customers who actually churned. Improving recall could help the company identify more at-risk customers.

## Conclusion

This project developed a Logistic Regression model to predict customer churn using demographic information, account details, and telecom service usage. The dataset was explored, cleaned, and preprocessed by handling missing values and encoding categorical variables. The model achieved an accuracy of 80.55%, demonstrating reasonable performance in predicting churn. Factors such as tenure, contract type, monthly charges, payment method, and service usage can influence customer churn. One limitation of Logistic Regression is that it may not capture complex non-linear relationships between customer characteristics and churn. More advanced machine-learning models could be explored to improve churn prediction performance.

## Repository Contents

- `Assignment-2.ipynb` - Complete Google Colab notebook containing data preprocessing, model development, evaluation, and visualizations.
- `README.md` - Project documentation.
