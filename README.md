# Customer Classification using Logistic Regression

## Introduction
Customer Classification is a Machine Learning project that predicts whether a telecom customer will leave the company (Churn) or continue using its services.

This project uses Logistic Regression, a supervised Machine Learning algorithm, to classify customers based on their details.

## Dataset
**Telco Customer Churn Dataset**

Source: [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

The dataset contains customer information such as:
- Customer Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Churn Status

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load the customer dataset.
2. Select suitable features.
3. Select Churn as the target variable.
4. Preprocess categorical data.
5. Split the dataset into training and testing sets.
6. Apply feature scaling.
7. Train the Logistic Regression model.
8. Predict customer churn.
9. Calculate model accuracy.

## Data Visualization

Matplotlib is used to visualize customer data through:

- Customer Churn Count – Bar Chart
- Feature Correlation – Heatmap

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for binary classification.

In this project, it predicts:
- Yes – Customer leaves the company.
- No – Customer stays with the company.

## Model Evaluation

The model performance is evaluated using Accuracy Score.

```python
accuracy = accuracy_score(y_test, y_pred)
print("Model Accuracy:", accuracy * 100, "%")
```

## Expected Outcome

The model predicts whether a customer is likely to leave the telecom company based on selected customer features.

## Conclusion

This project demonstrates how Machine Learning can be used for customer classification and churn prediction. Data visualization helps understand customer behaviour, while Logistic Regression helps predict customer churn.

---

**Project Name:** Customer Classification  
**Algorithm:** Logistic Regression  
**Developed using:** Python
