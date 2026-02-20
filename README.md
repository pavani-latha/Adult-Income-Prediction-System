Income Prediction Using Machine Learning

An end-to-end Machine Learning pipeline to predict whether an individual earns more than $50K per year (>50K) or less than or equal to $50K (<=50K) based on demographic and employment attributes.

The project includes multiple ML models, performance benchmarking, and an interactive Streamlit web application for real-time predictions and evaluation.

📌 Problem Statement

The objective of this project is to build a supervised classification model that predicts income category using demographic and employment-related features.

This is a binary classification problem:

<=50K

>50K

The solution compares multiple machine learning algorithms and evaluates them using advanced performance metrics.

📊 Dataset Information

Source: UCI Adult Income Dataset

Total Records: 48,842

Features: 14 (before encoding)

Target Variable: income

Key Features
Feature	Description
age	Age of individual
workclass	Employment type
education-num	Years of education
marital-status	Marital status
occupation	Type of occupation
relationship	Family relationship
race	Race
sex	Gender
capital-gain	Capital gains
capital-loss	Capital losses
hours-per-week	Weekly working hours
native-country	Country of origin
⚙️ Machine Learning Models Used

The following models were trained and compared:

Logistic Regression

Decision Tree Classifier

k-Nearest Neighbors (kNN)

Gaussian Naive Bayes

Random Forest

XGBoost

📈 Evaluation Metrics

Each model is evaluated using:

Accuracy

Precision

Recall

F1 Score

AUC Score

Matthews Correlation Coefficient (MCC)

Confusion Matrix

Classification Report

🏆 Model Performance Summary
Model	Accuracy	AUC	F1 Score	MCC
Logistic Regression	0.85	0.91	0.69	0.62
Decision Tree	0.82	0.85	0.67	0.58
kNN	0.84	0.88	0.67	0.60
Naive Bayes	0.79	0.86	0.61	0.52
Random Forest	0.86	0.93	0.71	0.65
XGBoost	0.87	0.94	0.73	0.67

Best Performing Model: XGBoost

🖥️ Streamlit Web Application

The project includes an interactive Streamlit app with the following features:

Upload custom CSV file

Select machine learning model

Real-time predictions

Performance metrics visualization

Confusion matrix display

Download predictions as CSV

📂 Project Structure
project-folder/
│
├── app.py                     # Streamlit application
├── requirements.txt           # Dependencies
├── README.md                  # Documentation
│
├── model/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   ├── naive_bayes.pkl
│   ├── random_forest.pkl
│   ├── xgboost.pkl
│   ├── scaler.pkl
│   └── feature_columns.pkl
│
└── data/
    └── sample_test_data.csv
