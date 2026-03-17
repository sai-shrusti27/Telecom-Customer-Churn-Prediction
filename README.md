Live demo-https://telecom-churn-prediction-mzt4bvqlxjt3kwzdw59bzm.streamlit.app/

📊 Telecom Customer Churn Prediction
📌 Overview

Customer churn refers to when a customer stops using a company’s service. In the telecom industry, churn leads to significant revenue loss.

This project uses Machine Learning algorithms to predict whether a customer will churn or not, helping companies take preventive actions and improve customer retention.

🎯 Objectives

Analyze telecom customer data

Understand customer behavior patterns

Build and train ML models for churn prediction

Compare multiple algorithms

Select the best-performing model

📂 Dataset

Dataset: Telecom Customer Churn Dataset

Total Records: 7043

Features: 21

Target Variable: Churn (0 = No, 1 = Yes)

Important Features:

Gender

Tenure

Monthly Charges

Total Charges

Contract Type

Internet Service

Payment Method

🔍 Data Preprocessing

Handling missing values

Encoding categorical variables

Feature scaling using StandardScaler

Train-test split (80% training, 20% testing)

🤖 Machine Learning Models Used

Logistic Regression

K-Nearest Neighbors (KNN)

Decision Tree

Random Forest

Support Vector Machine (SVM)

Gradient Boosting

📈 Model Evaluation

Models were evaluated using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

🏆 Results

Logistic Regression → 81.6% accuracy (Best Model)

Gradient Boosting → ~80.5%

Random Forest → ~79.6%

📌 Logistic Regression performed the best for this dataset.

📊 Key Insights

Customers with low tenure are more likely to churn

Higher monthly charges may increase churn risk

Dataset is imbalanced (more non-churn customers)

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib / Seaborn

Scikit-learn

