# Train-Test-and-Evaluation
# Heart Disease Prediction Using Logistic Regression

This project uses a Machine Learning model to predict whether a patient has heart disease based on medical attributes. The model is trained using Logistic Regression and evaluated using standard classification metrics.

---

## Dataset
Dataset source:
https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

The dataset contains features such as:
- Age
- Sex
- Chest pain type
- Blood pressure
- Cholesterol
- Heart rate
- ECG results

Target variable:
- 0 → No Heart Disease
- 1 → Heart Disease

---

## Project Objective
To train a Logistic Regression model that predicts heart disease and evaluate its accuracy, precision, recall, and F1-score.

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

---

## Machine Learning Model
Model used: Logistic Regression

Why Logistic Regression?
- Suitable for binary classification
- Easy to interpret
- Performs well in medical prediction tasks

---

## Train–Test Split
- 80% Training Data
- 20% Testing Data

This ensures the model is tested on unseen data.

---

## Model Performance

| Metric    | Score |
|----------|-------|
| Accuracy | 79.51% |
| Precision | 75.63% |
| Recall | 87.38% |
| F1-Score | 79% |

---

## Evaluation Summary
- The model achieved nearly 80% accuracy
- High recall means the model effectively detects heart disease cases
- Suitable for early medical screening

---

## Confusion Matrix Insight
- True Positives: Correct heart disease predictions
- True Negatives: Correct no-disease predictions
- False Positives: Incorrect disease prediction
- False Negatives: Missed disease cases

Reducing false negatives is important in healthcare.
