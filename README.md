# SkillCraft Technology - Data Science Internship

# Task 3: Decision Tree Classifier on Bank Marketing Dataset

## Project Overview

This project builds a Decision Tree Classifier to predict whether a customer will subscribe to a bank term deposit using the Bank Marketing dataset from the UCI Machine Learning Repository.

The project demonstrates a complete machine learning workflow including data preprocessing, feature encoding, model training, evaluation, and visualization.

---

## Dataset Information

- Dataset: Bank Marketing Dataset
- Source: UCI Machine Learning Repository
- Total Records: 45,211
- Total Features: 17
- Numerical Features: 7
- Categorical Features: 10

---

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

## Project Workflow

- Load the dataset
- Explore dataset structure
- Separate features and target variable
- Encode categorical variables using Label Encoding
- Split data into training and testing sets
- Train a Decision Tree Classifier
- Predict customer subscriptions
- Evaluate model performance
- Visualize the Decision Tree

---

## Model Performance

- Accuracy: **87.40%**

### Evaluation Metrics

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Key Findings

- Call duration is the most important feature for prediction.
- The model performs well for customers who do not subscribe.
- Performance for customers who subscribe is lower because the dataset is imbalanced.
- Accuracy alone is insufficient for evaluating imbalanced datasets.

---

## Repository Structure

```
Task3/
│── task3.ipynb
│── bank-full.csv
│── README.md
```

---

## Outcome

This project demonstrates the end-to-end implementation of a Decision Tree Classification model, including preprocessing, training, evaluation, and interpretation of results.
