# Stock_Price_prediction
This is a prediction app used to predict stock market price using 3 different algorithm based on average of past 10 days and 50 days
<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/440e378f-7bf8-4660-b5f4-9c4a0bff0ba3" />
<img width="386" height="448" alt="image" src="https://github.com/user-attachments/assets/6b55bec4-b074-46a3-9a2e-c236f484c7ab" />
<img width="405" height="403" alt="image" src="https://github.com/user-attachments/assets/65eef3eb-0d1c-4b4b-8621-ee51251e1a6d" />
Project Proposal: Stock market Price  Prediction

1. Data Collection
For this project, historical stock market data will be collected programmatically to ensure accuracy and real-time availability.
Primary Data Source: Yahoo Finance (using the yfinance Python library)
Stock Symbol: Apple Inc. (AAPL)
Time Period: January 2020 to January 2025
Data Frequency: Daily trading data
Collected Features:
Open price
High price
Low price
Close price
Trading volume
The collected data will be stored locally in CSV format for further analysis and reproducibility.


2. Data Preprocessing
To prepare the raw stock data for machine learning models, the following preprocessing steps will be applied:
Handling Missing Values: Rows containing missing values generated during indicator calculations will be removed.
Feature Engineering: Several technical indicators will be computed to enhance predictive power:
10-Day Moving Average (MA10): Captures short-term price trends.
50-Day Moving Average (MA50): Identifies long-term market trends.
Relative Strength Index (RSI): Measures momentum and overbought/oversold conditions.
Target Variable Creation:
A binary classification target is created:
1 → Price goes UP the next day
0 → Price goes DOWN the next day
Train-Test Split:
A time-series split is used (80% training, 20% testing) without shuffling to prevent data leakage.

3. Machine Learning Algorithms
This project implements and compares three supervised machine learning classification models:
i. ML Algorithm 01: Random Forest Classifier
Type: Ensemble Learning (Bagging)
Role: Combines multiple decision trees to improve prediction accuracy and reduce overfitting.
Advantage: Handles non-linear patterns effectively and is robust to noisy financial data.
Task: Binary Classification (UP / DOWN)
ii. ML Algorithm 02: Logistic Regression
Type: Linear Supervised Learning
Role: Serves as a baseline model to evaluate performance against more complex algorithms.
Advantage: Fast, interpretable, and effective for binary classification problems.
Task: Binary Classification
iii. ML Algorithm 03: K-Nearest Neighbors (KNN)
Type: Instance-Based Learning
Role: Predicts price movement based on similarity to past market conditions.
Advantage: Simple yet effective for capturing local patterns in feature space.
Task: Binary Classification
Each trained model is saved using Python’s pickle library for later deployment.

4. Evaluation Metrics
To evaluate and compare model performance, the following classification metrics will be used:
Accuracy: Measures the overall correctness of predictions.
Precision: Indicates how many predicted UP/DOWN movements were correct.
Recall: Measures the model’s ability to capture actual market movements.
F1-Score: Provides a balanced measure between precision and recall.
Confusion Matrix: Visualizes correct and incorrect predictions for both classes.


5. Model Deployment
A user-friendly web application will be developed using Streamlit:
Users can select a trained model (Random Forest, Logistic Regression, or KNN).
Users input current market indicators:
Close price
MA10
MA50
RSI
The application predicts:
Whether the stock price will go UP or DOWN
The confidence level of the prediction
This deployment demonstrates the real-world applicability of machine learning in financial decision support systems.

6. Expected Outcomes
Accurate prediction of next-day stock price direction.
Performance comparison between multiple machine learning models.
A fully functional interactive web application for real-time predictions.
Practical understanding of financial data preprocessing, classification models, and ML deployment.


Procedure:

Train model.py:
code:
import streamlit as st
import pickle
import numpy as np
import os
st.title("Stock Price Movement Predictor")
st.sidebar.header("Model Settings")
model_choice = st.sidebar.selectbox(
    "Select AI Model",
    ["RandomForest", "LogisticRegression", "KNN"]
)
model_filename = f"{model_choice}_model.pkl"

if os.path.exists(model_filename):
    with open(model_filename, "rb") as f:
        model = pickle.load(f)
    st.success(f"Loaded {model_choice} successfully!")
else:
    st.error(f"Error: {model_filename} not found! Please run train_model.py first.")
    st.stop()
st.sidebar.header("Market Indicators")
close_price = st.sidebar.number_input("Current Close Price", value=150.0)
ma10 = st.sidebar.number_input("MA10", value=148.0)
ma50 = st.sidebar.number_input("MA50", value=145.0)
rsi = st.sidebar.slider("Relative strength index", 0, 100, 50)

if st.button("Predict"):
    features = np.array([[close_price, ma10, ma50, rsi]])

    prediction = model.predict(features)[0]
    probabilities = model.predict_proba(features)[0]

    prob_down = probabilities[0]
    prob_up = probabilities[1]

    percentile_up = round(prob_up * 100, 2)
    percentile_down = round(prob_down * 100, 2)

    if prediction == 1:
        st.success("Prediction: Price will go UP")
        st.info(f"Confidence: {percentile_up}% (UP)")
    else:
        st.error("Prediction: Price will go DOWN")
        st.info(f"Confidence: {percentile_down}% (DOWN)")

Output:
<img width="814" height="575" alt="image" src="https://github.com/user-attachments/assets/13f38db1-adb2-4b33-8c79-5594847b72e7" />
<img width="894" height="550" alt="image" src="https://github.com/user-attachments/assets/9402712e-d6e3-4e7e-ae3d-45c26bdd2cf8" />
<img width="933" height="678" alt="image" src="https://github.com/user-attachments/assets/289a856a-100a-4d64-abc8-c968eed051c6" />
App.py:
code:
import streamlit as st
import pickle
import numpy as np
import os
st.title("Stock Price Movement Predictor")
st.sidebar.header("Model Settings")
model_choice = st.sidebar.selectbox(
    "Select AI Model",
    ["RandomForest", "LogisticRegression", "KNN"]
)
model_filename = f"{model_choice}_model.pkl"

if os.path.exists(model_filename):
    with open(model_filename, "rb") as f:
        model = pickle.load(f)
    st.success(f"Loaded {model_choice} successfully!")
else:
    st.error(f"Error: {model_filename} not found! Please run train_model.py first.")
    st.stop()
st.sidebar.header("Market Indicators")
close_price = st.sidebar.number_input("Current Close Price", value=150.0)
ma10 = st.sidebar.number_input("MA10", value=148.0)
ma50 = st.sidebar.number_input("MA50", value=145.0)
rsi = st.sidebar.slider("Relative strength index", 0, 100, 50)

if st.button("Predict"):
    features = np.array([[close_price, ma10, ma50, rsi]])

    prediction = model.predict(features)[0]
    probabilities = model.predict_proba(features)[0]

    prob_down = probabilities[0]
    prob_up = probabilities[1]

    percentile_up = round(prob_up * 100, 2)
    percentile_down = round(prob_down * 100, 2)

    if prediction == 1:
        st.success("Prediction: Price will go UP")
        st.info(f"Confidence: {percentile_up}% (UP)")
    else:
        st.error("Prediction: Price will go DOWN")
        st.info(f"Confidence: {percentile_down}% (DOWN)")

<img width="824" height="338" alt="image" src="https://github.com/user-attachments/assets/3125047d-4c8c-4316-aa98-167cdf590252" />
Interface:
<img width="975" height="459" alt="image" src="https://github.com/user-attachments/assets/ab5d9271-ebce-4bab-94c6-2b215debdc2e" />
1.	Current price
2.	Average of previous 10 days
3.	Average of previous 50 days
<img width="386" height="448" alt="image" src="https://github.com/user-attachments/assets/769419b7-d678-4e5d-9df3-13291b61f50e" />
Tells how fast the graph momentum is
30: over-sold
70: over-bought
40 to 60 = moderate
<img width="400" height="125" alt="image" src="https://github.com/user-attachments/assets/b9f525e5-72cb-4df0-9b59-757c90ba160e" />
<img width="975" height="456" alt="image" src="https://github.com/user-attachments/assets/b31b8a77-827a-4730-b3fa-f89c2febc15c" />
