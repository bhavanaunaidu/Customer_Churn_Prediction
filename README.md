Customer Churn Prediction

Predicting customer churn — the rate at which customers leave a company — is a critical task for subscription-based businesses such as telecom providers and SaaS platforms. This project analyzes customer behavior and builds machine learning models to identify customers most likely to churn, enabling proactive retention strategies.

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Dataset](#dataset)
* [Installation](#installation)
* [Usage](#usage)
* [Model](#model)
* [Results](#results)
* [Contributing](#contributing)
* [License](#license)
  
## Overview

Customer churn increases business costs and reduces revenue. In this project, we explore customer data, identify churn patterns, and build predictive models to classify customers as likely to churn or stay. Features include demographic details, service usage, contract information, payment methods, and support interactions. The project leverages machine learning techniques to provide actionable insights for customer retention.

## Features

*Analyze churn patterns using exploratory data analysis (EDA).
*Handle class imbalance with SMOTE (Synthetic Minority Oversampling Technique).
*Build baseline models using Random Forest, XGBoost, and LightGBM.
*Evaluate models using accuracy, precision, recall, F1-score, ROC, and Precision-Recall curves.
*Hyperparameter tuning with RandomizedSearchCV for optimal model performance.
*Predict customers likely to churn to enable proactive retention strategies.

## Dataset

Contains ~7,043 customers of a telecommunications company.

Key columns include:

*gender, SeniorCitizen, Partner, Dependents — demographic features
*tenure, PhoneService, InternetService, Contract, PaymentMethod — service-related features
*MonthlyCharges, TotalCharges — financial features
*Churn — target variable (1 = churn, 0 = stay)

Format: CSV
Place the dataset as customer_churn.csv in your working directory.

## Installation
### Prerequisites

*Python 3.x
*Pandas
*NumPy
*Scikit-learn
*XGBoost
*LightGBM
*Seaborn
*Matplotlib
*imbalanced-learn

## Install dependencies:

pip install numpy==1.23.5 pandas scikit-learn==1.2.2 seaborn matplotlib xgboost lightgbm imbalanced-learn==0.10.1

## Usage

### Clone the repository:

git clone https://github.com/your-username/customer-churn-prediction.git
cd customer-churn-prediction


Run the main script:

python main.py


Expected outputs:

Cleaned and preprocessed dataset

Baseline model training (Random Forest, XGBoost, LightGBM)

Model evaluation metrics and visualizations: confusion matrix, ROC curve, Precision-Recall curve

Tuned Random Forest model using RandomizedSearchCV

## Model

*Baseline Models: Random Forest, XGBoost, LightGBM
*Handling Imbalance: SMOTE applied to training data
*Hyperparameter Tuning: RandomizedSearchCV on Random Forest prioritizing recall_macro to detect churn cases
*Training/Testing Split: 80% training, 20% testing, stratified by Churn

## Results

### Baseline Models Evaluation:

Model	Accuracy	Class 1 Recall	AUC
Random Forest	77.93%	0.61	0.82
XGBoost	77.50%	0.62	0.81
LightGBM	77.00%	0.61	0.83

### Tuned Random Forest:

*Accuracy: 80.70%
*Class 1 Recall: 0.53
*Prioritizing recall helps detect churn cases for proactive retention.

### Insights:

*All models perform well at identifying non-churners (class 0).
*Churners (class 1) are harder to identify due to class imbalance.
*Hyperparameter tuning improved overall accuracy and model reliability.
