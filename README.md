# 🚀 Machine Learning Boosting Practice Tasks

## 📌 Introduction
This repository contains multiple **machine learning classification tasks** implemented using **Boosting algorithms** — specifically **Gradient Boosting** and **XGBoost**.  

The goal is to practice working with real-world datasets, apply boosting models, and evaluate their performance using reliable metrics. Each task focuses on a different dataset and prediction problem, allowing hands-on exposure to preprocessing, model training, and evaluation with **cross-validation**.  

Boosting techniques are widely used in machine learning due to their strong performance on both structured and tabular datasets. Here, we explore their applications in medical, financial, and general classification domains.

---

## 📂 Tasks Overview

### 1️⃣ Predict Stroke with Gradient Boosting
- **Task:** Train a `GradientBoostingClassifier` to predict whether a person is likely to suffer a stroke.  
- **Evaluation:** 5-fold cross-validation, Accuracy, ROC-AUC.  

📊 Example Visualization:  
ROC Curve for Stroke Prediction  
![Stroke ROC Curve](IMAGES/Stroke_ROC.png)

---

### 2️⃣ Predict Bank Loan Approval with XGBoost
- **Task:** Train an `XGBClassifier` to predict `Loan_Status`.  
- **Evaluation:** 5-fold cross-validation, Accuracy, ROC-AUC.  

📊 Example Visualization:  
ROC curve for Loan Approval Prediction  
![ROC curve](IMAGES/Loan_ROC.png)

---

### 3️⃣ Predict Wine Quality with Gradient Boosting
- **Task:** Train a `GradientBoostingClassifier` to predict wine quality (converted into **binary: Good ≥ 7 → 1, Bad < 7 → 0**).  
- **Evaluation:** Accuracy, ROC-AUC.  

📊 Example Visualization:  
Confusion Matrix in Wine Quality Prediction  
![Confusion Matrix](IMAGES/Winequality_confusion_matrix.png)

ROC curve Wine Quality Prediction  
![ROC curve](IMAGES/winequality_ROC.png)

---

### 4️⃣ Predict Mushroom Edibility with XGBoost
- **Task:** Train an `XGBClassifier` to predict whether a mushroom is **Edible (0)** or **Poisonous (1)**.  
- **Evaluation:** 5-fold cross-validation, Accuracy, ROC-AUC.  

📊 Example Visualization:  
Decision Boundary Example for Mushroom Classification  
![Decision Boundary](IMAGES/Mushroom_ROC.png)

---

## 🎯 Conclusion
This repository demonstrates the use of **Gradient Boosting** and **XGBoost** for solving classification problems across diverse domains, including **healthcare**, **finance**, **food safety**, and **quality control**.  

By applying **5-fold cross-validation**, the evaluation is made more robust and less prone to overfitting. Using both **Accuracy** and **ROC-AUC** provides a comprehensive assessment of how well the models distinguish between classes.  

Overall, boosting models prove to be **powerful, versatile, and reliable** for real-world classification tasks.  # Boosting-Practice-Task
