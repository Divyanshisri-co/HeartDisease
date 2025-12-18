# 🫀 Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project implements an **end-to-end supervised machine learning pipeline** to predict the presence of heart disease based on patient clinical attributes. The goal is to demonstrate data preprocessing, model training, evaluation, and model persistence in a real-world healthcare classification problem.

---

## 📊 Dataset

* **Source:** UCI Heart Disease Dataset
* **Type:** Structured tabular data
* **Target Variable:** Presence of heart disease (Binary classification)
* **Features Include:**

  * Age, Sex
  * Chest pain type
  * Resting blood pressure
  * Cholesterol
  * Fasting blood sugar
  * ECG results, Heart rate, etc.

---

## ⚙️ Machine Learning Approach

* **Learning Type:** Supervised Learning
* **Problem Type:** Binary Classification

### Algorithms Used

* Logistic Regression (baseline model)
* Random Forest Classifier (improved performance)

---

## 🛠️ Tech Stack & Libraries

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Joblib

---

## 🔍 Project Workflow

1. Data loading and inspection
2. Exploratory Data Analysis (EDA)
3. Data preprocessing and feature scaling
4. Train-test split
5. Model training and comparison
6. Model evaluation using accuracy, confusion matrix, and classification report
7. Saving trained model and scaler for reuse

---

## 📈 Model Evaluation

* Accuracy score
* Confusion matrix visualization
* Precision, recall, and F1-score

Random Forest outperformed Logistic Regression in overall classification accuracy.

---

## 💾 Model Persistence

Trained models and preprocessing objects are saved using **Joblib** for future inference or deployment.

---

## 🚀 How to Run the Project

1. Clone the repository
2. Install required dependencies
3. Open the Jupyter Notebook
4. Run cells sequentially to train and evaluate the model

---

## 🎯 Key Learnings

* End-to-end ML pipeline implementation
* Importance of feature scaling in classification
* Model comparison and evaluation
* Saving and loading ML models

---

## 📌 Author

Developed as a personal data science project for learning and portfolio demonstration.
