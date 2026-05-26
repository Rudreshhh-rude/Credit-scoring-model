# Credit Risk Prediction Using Machine Learning
## Overview
This project predicts whether an individual is creditworthy or likely to default on credit using machine learning classification algorithms.

The system analyzes historical financial data such as age, loan amount, savings, checking account status, and loan duration to classify customers into risk categories.
---
## Objective
To develop a machine learning model that helps financial institutions evaluate customer credit risk and improve loan approval decisions.
---
## Dataset
The project uses the German Credit Risk Dataset from Kaggle.
Dataset Features:
* Age
* Sex
* Job
* Housing
* Saving Accounts
* Checking Account
* Credit Amount
* Loan Duration
* Purpose of Loan
* Risk Label
Dataset Source:
German Credit Risk Dataset on Kaggle
---
## Technologies Used
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Kaggle Notebook
---
## Machine Learning Algorithms
The following models were used:
* Logistic Regression
* Random Forest Classifier
Random Forest produced the best performance.
---
## Feature Engineering
A custom feature called DebtIncomeRatio was created to improve prediction accuracy.
Formula:
DebtIncomeRatio = Credit Amount / (Age + 1)
---
## Model Evaluation Metrics
The model was evaluated using:
* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix
---
## Results
### Model Accuracy
76%
### ROC-AUC Score
0.77
### Important Features
* Credit Amount
* DebtIncomeRatio
* Age
* Loan Duration
---
## Project Workflow
1. Data Collection
2. Data Preprocessing
3. Feature Encoding
4. Feature Engineering
5. Train-Test Split
6. Model Training
7. Model Evaluation
8. Credit Risk Prediction
---
## How To Run The Project
### Install Dependencies
pip install -r requirements.txt
### Run Notebook
Open the Jupyter notebook or Kaggle notebook and execute all cells.
---
## Future Improvements
* Hyperparameter tuning
* Streamlit web application
* Real-time loan prediction system
* Advanced ensemble models
* Explainable AI integration
---
## Conclusion
This project demonstrates how machine learning can be used to analyze customer financial behavior and predict credit risk effectively. The model can help financial institutions reduce loan default risk and improve decision-making.
