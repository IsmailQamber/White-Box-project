🧮 Classification Project — Credit Risk Scoring
🏦 Problem Statement

A global finance bank wants to improve the credit risk scoring process to remove human bias and standardize decisions.
The goal is to train a white-box classification model that predicts the credit rating of customers based on financial attributes.

📊 Dataset

Features include Monthly_Inhand_Salary, Num_Bank_Accounts, Num_Credit_Card, Interest_Rate, Delay_from_due_date, Credit_Utilization_Ratio, etc.

Target variable: Credit_Score (Good, Standard, Bad)

🔧 Preprocessing

Missing values handled using .dropna() and replacements.

Outliers removed.

Non-numeric values converted using pd.to_numeric(errors='coerce').

Encoding performed for categorical variables.

Data scaled using StandardScaler.

🤖 Models Used

Logistic Regression (White-box)

K-Nearest Neighbors (KNN)

📈 Results Summary
Model	Accuracy	Key Observations
Logistic Regression	~82%	Performed best overall; strong global linear relationship between features and target
KNN Classifier	~75%	Slower and more sensitive to scaling; performed worse on sparse data

📉 Regression Project — Video Game Global Sales Prediction
🎮 Problem Statement

A gaming company wants to predict which video games will be commercially successful in the global market to optimize development and marketing strategies.

📊 Dataset

Contains features such as Platform, Genre, Publisher, and regional sales.

Target variable: Global_Sales

🔧 Preprocessing

Data cleaning using pd.to_numeric(errors='coerce')

Encoding categorical variables

Feature scaling using StandardScaler

🤖 Models Used

Linear Regression

K-Nearest Neighbors Regressor

📈 Results Summary
Model	R² Score	RMSE	Observations
Linear Regression	Higher	Lower	Performed better overall; global linear trend captured
KNN Regressor	Lower	Higher	Slower and noisy; underperformed due to distance metric issues

