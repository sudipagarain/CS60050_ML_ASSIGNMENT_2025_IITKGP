# Naive Bayes Classifier Assignment

###  Course: Machine Learning
**Institution:** IIT Kharagpur  
**Assignment:** 2 — Naive Bayes Classifier  
**Student:** Sudipa Garain  
**Roll No:** 25CS91F06  
**Section:** Section 1  
**Dataset:** UCI Mushroom Dataset

---

##  Project Overview
This assignment focuses on building and analyzing a **Naive Bayes Classifier** from scratch using the **UCI Mushroom dataset**. The goal is to:
- Understand the concept of conditional probability and Laplace smoothing.
- Evaluate classifier performance across different smoothing parameters (alpha).
- Visualize results using confusion matrices and performance metric plots.
- Investigate the **conditional independence assumption** by duplicating a highly discriminative feature.

---

##  Directory Structure
```
|-- 2_Naive_Bayes_Classifier.ipynb
|-- report.pdf
|-- README.md
|-- figures/
|   |-- confusion_matrix_train.png
|   |-- confusion_matrix_test.png
|   |-- metrics_plot_accuracy.png
|   |-- metrics_plot_precision.png
|   |-- metrics_plot_recall.png
|   |-- metrics_plot_f1.png
```

---

##  Installation and Setup
```bash
# Create a conda environment
conda create -n naive_bayes python=3.9
conda activate naive_bayes

# Install required libraries
pip install pandas numpy matplotlib jupyterlab
```

---

##  Running the Notebook
1. Open the Jupyter Notebook:
   ```bash
   jupyter notebook 2_Naive_Bayes_Classifier.ipynb
   ```
2. Run all cells sequentially to:
   - Train and evaluate the model
   - Generate plots and confusion matrices
   - Save the figures in the `figures/` folder

---

##  Results Summary
| Alpha (α) | Train Accuracy | Test Accuracy |
|------------|----------------|----------------|
| 0.0001     | 0.9956         | **0.9951**     |
| 0.001      | 0.9940         | 0.9932         |
| 0.01       | 0.9922         | 0.9914         |
| 0.1        | 0.9810         | 0.9809         |
| 1.0        | 0.9521         | 0.9508         |
| 10         | 0.9315         | 0.9280         |

**Best α = 0.0001 (Highest Test Accuracy = 0.9951)**

---

##  Key Insights
- Smaller α values yield better accuracy as the dataset is large and well-distributed.
- Larger α (excessive smoothing) reduces model sensitivity, leading to underfitting.
- Duplicating a discriminative feature (e.g., `gill-size`) confirms that **violating independence assumption** can inflate model confidence artificially but does not always improve accuracy.

---

##  Visualizations Included
- Confusion matrices for training and test sets.
- Performance plots (Accuracy, Precision, Recall, F1 vs. α).
- Analysis of the effect of duplicating a feature.

---

##  References
- [UCI Mushroom Dataset](https://archive.ics.uci.edu/ml/datasets/Mushroom)
- Lecture notes and lab materials from **IIT Kharagpur** Machine Learning course.

---

##  Author
**Sudipa Garain**  
Department of Computer Science and Engineering  
IIT Kharagpur  
