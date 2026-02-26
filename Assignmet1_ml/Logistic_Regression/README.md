# Logistic Regression on Student Performance Dataset

This project demonstrates how to implement and evaluate **Logistic Regression** using the [UCI Student Performance Dataset](https://archive.ics.uci.edu/ml/datasets/student+performance). The aim is to predict whether a student’s final grade (`G3`) is **good (≥ 13)** or **poor (≤ 12)** based on demographic, social, and academic features.  

---

## Project Structure
- `Logistic Regression_25CS91F06.ipynb`  Main notebook with code and explanations.
- `student-mat.csv`  Student performance dataset for **Mathematics**.
- `student-por.csv`  Student performance dataset for **Portuguese**.
- `student_combine.csv`  Combined dataset created by merging the two subjects.

---

##  Key Steps
1. Data Preparation  
2. Feature Engineering  
3. Logistic Regression (Scratch Implementation)  
4. Logistic Regression (Scikit-learn)  
5. Cross-validation  

---

##  Requirements
Run the following to install dependencies:

    pip install numpy pandas scikit-learn

---

##  Usage
Run the notebook with:

    jupyter notebook "Logistic Regression_25CS91F06.ipynb"

---

##  Learning Outcomes
- Implement logistic regression from scratch  
- Compare with scikit-learn  
- Apply cross-validation for evaluation  

## Results
- Sklearn Logistic Regression (saga solver, no regularization penalty)

Accuracy: 0.9330

Confusion Matrix:
[[128   6]
 [  8  67]]

Classification Report:

Class 0 (Poor): Precision = 0.94, Recall = 0.96, F1 = 0.95

Class 1 (Good): Precision = 0.92, Recall = 0.89, F1 = 0.91

- Overall Accuracy = 93%
- Cross-Validation (3-Fold)

Scratch Logistic Regression

Mean Accuracy: 0.7462

Mean Precision (class 1): 0.8114

Mean Recall (class 1): 0.4570

Scikit-learn Logistic Regression

Mean Accuracy: 0.9262

Mean Precision (class 1): 0.9065

Mean Recall (class 1): 0.9042