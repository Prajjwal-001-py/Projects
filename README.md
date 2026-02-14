## Credit Card Fraud Detection using XGBoost

### 💳 Project Overview

This project focuses on identifying fraudulent credit card transactions using Machine Learning. Fraud detection is a classic "needle in a haystack" problem, where fraudulent transactions are extremely rare compared to legitimate ones. The goal was to build a model that prioritizes catching as many frauds as possible (High Recall) to minimize financial loss.

### 📊 Performance & Results

The model was trained on the Kaggle Credit Card Fraud Detection dataset and achieved the following key metric:

Model: XGBoost Classifier

Recall: 0.86 (86%)

Why Recall matters? In fraud detection, a high recall means we successfully identified 86% of all actual fraudulent transactions, which is critical for security-sensitive applications.

### 🛠️ Technical Stack & Workflow

Languages & Tools: Python, Scikit-learn, XGBoost, Pandas, Matplotlib.

Handling Imbalanced Data: Used techniques like SMOTE (Synthetic Minority Over-sampling Technique) or adjusting scale-pos-weight in XGBoost to handle the highly skewed data distribution.

Feature Engineering: Utilized the PCA-transformed features provided in the dataset to train a robust gradient-boosted tree model.

Evaluation: Focused on the AUPRC (Area Under the Precision-Recall Curve) and Confusion Matrix rather than just Accuracy, as accuracy is misleading for imbalanced datasets.

### 📂 Repository Structure

Fraud_Detection.ipynb: The complete notebook containing data cleaning, class balancing, and model training.

requirements.txt: List of dependencies (xgboost, scikit-learn, etc.).

results/: Screenshots of the confusion matrix and classification report.

### 🚀 About Me

I am Prajjwal Gautam, a B.Tech CSE student at Jabalpur Engineering College. Currently serving as an AI/ML Intern at Inlighnx, I specialize in building end-to-end AI solutions and automation workflows.
