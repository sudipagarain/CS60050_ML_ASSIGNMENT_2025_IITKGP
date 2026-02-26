# Machine Learning (CS60050) — Assignment 2  
### Support Vector Machine (SVM) Analysis, Implementation, and Optimization  

**Student Name:** Sudipa  
**Roll Number:** 25CS92F06  
**Semester:** Autumn 2025-26  
**Department:** Computer Science and Engineering 
**Dataset:** Pima Indians Diabetes Dataset 

---

## 📘 Project Overview
This project implements and analyzes different **Support Vector Machine (SVM)** kernels on the **Pima Indians Diabetes Dataset** (even roll number).  
It focuses on:
- Kernel behavior (Linear, Polynomial, RBF)
- Hyperparameter optimization using GridSearchCV
- Performance evaluation with various metrics
- Analysis of regularization and dataset characteristics

---

## 🧩 Dataset
**Dataset:** Pima Indians Diabetes Dataset  
**Source:** UCI Machine Learning Repository  
**Features:** 8 numerical attributes (e.g., glucose, BMI, age)  
**Target:** Binary classification — diabetic (1) or non-diabetic (0)

---

## 🧠 Learning Objectives
By completing this assignment, you will:
- Implement and analyze SVM kernels from scratch and using `sklearn`
- Understand how hyperparameters (C, γ, degree) affect model performance
- Visualize decision boundaries, margins, and learning curves
- Evaluate models using accuracy, precision, recall, F1-score

---

## 🔍 Implementation Details

### 1️⃣ Data Analysis and Preprocessing
- Missing values handled, outliers removed using **Z-score method**  
- Features scaled using **StandardScaler**
- 75%-25% **stratified train-test split** with fixed random seed

### 2️⃣ SVM Implementation
- Kernels: Linear, Polynomial (d=2,3), RBF  
- Hyperparameter tuning using **GridSearchCV (5-fold CV)**  
- Parameter grid reduced for runtime efficiency:
  ```python
  param_grid = [
      {'kernel': ['linear'], 'C': [0.1, 1, 10]},
      {'kernel': ['poly'], 'C': [1], 'degree': [2, 3], 'gamma': [0.01]},
      {'kernel': ['rbf'], 'C': [1, 10], 'gamma': [0.01]}
  ]

Results Summary

|   Kernel   |      Parameters      | CV Score | Test Acc | Precision | Recall |   F1  | Support Vectors |
| :--------: | :------------------: | :------: | :------: | :-------: | :----: | :---: | :-------------: |
|   Linear   |      {'C': 0.1}      |   0.788  |   0.719  |   0.618   |  0.508 | 0.557 |       308       |
| Poly (d=2) |  {'C': 1, 'γ': 0.01} |   0.660  |   0.651  |   0.000   |  0.000 | 0.000 |       407       |
|     RBF    | {'C': 10, 'γ': 0.01} |   0.786  |   0.724  |   0.640   |  0.478 | 0.547 |       301       |

