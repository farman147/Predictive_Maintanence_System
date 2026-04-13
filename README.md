Predictive Maintenance using AI
Overview

This project is about predicting machine failures using Artificial Intelligence. It uses machine learning models to analyze industrial sensor data such as temperature, pressure, and vibration. Based on this data, the system predicts whether a machine will fail or not.

The main goal is to reduce unexpected breakdowns and improve maintenance planning in industries.

Problem Statement

Traditional maintenance methods are not efficient:

Reactive maintenance fixes machines after failure
Preventive maintenance checks machines regularly even if not needed

This project solves the problem by predicting failures in advance using data.

Objectives
Clean and preprocess data
Train a machine learning model
Predict machine failure
Evaluate model performance
Dataset

The dataset contains machine-related features:

Temperature
Pressure
Vibration
Humidity
Operating Hours
Machine Type
Failure (0 = No Failure, 1 = Failure)
Tools Used
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Google Colab
Method
Load dataset
Clean data (remove missing values)
Select features
Split data into training and testing
Train model
Evaluate performance
Predict output
Algorithm Used
Logistic Regression

Formula:

P(y=1|x) = 1 / (1 + e^(-z))

Where:
z = w1x1 + w2x2 + ... + b

Evaluation Metrics

Accuracy = (TP + TN) / (TP + TN + FP + FN)

Precision = TP / (TP + FP)

Recall = TP / (TP + FN)

F1 Score = 2 × (Precision × Recall) / (Precision + Recall)

Results

Accuracy: 95%
Precision: 94%
Recall: 96%
F1 Score: 95%

The model performs well in predicting machine failures.

Sample Output

Input:
Temperature = 85
Pressure = 210
Vibration = 0.75

Output:
Prediction: Failure

Input:
Temperature = 60
Pressure = 120
Vibration = 0.30

Output:
Prediction: No Failure

How to Run
Open Google Colab
Upload dataset
Run all cells
Check results
Test your own input
Project Structure

Predictive-Maintenance-AI
dataset.csv
model.ipynb
README.md

Applications
Manufacturing
Power Plants
Automobile Industry
Smart Factories
Future Work
Use deep learning models
Add real-time data
Build web application
Improve accuracy
References
Predictive Maintenance – Mobley
Random Forest – Breiman
Machine Learning – Bishop
Scikit-learn Documentation
NASA Dataset
Project Link

(https://colab.research.google.com/drive/1t6-wbu2uF6WczM5RFGiQhuEBuXbLUwXG?usp=sharing)
