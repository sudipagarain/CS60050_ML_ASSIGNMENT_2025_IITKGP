# Decision Tree Classifier (Custom ID3 vs scikit-learn)

This project implements a **custom Decision Tree classifier** using the **ID3 algorithm** with two splitting criteria:
- Information Gain (Entropy)
- Gini Index

It also compares the performance with scikit-learn’s `DecisionTreeClassifier`, including pruning strategies.

---

##  Dataset

The project uses the **Wine Quality Dataset (Red Wine)**:  
`winequality-red.csv`

- Original target column: `quality` (integer score 0–10).  
- Modified for classification into **three classes**:
  - **0** → Low quality (quality < 5)  
  - **1** → Medium quality (quality = 5 or 6)  
  - **2** → High quality (quality > 6)

### Preprocessing
1. Features are **standardized** (z-score normalization).  
2. Features are **discretized into 4 bins** using `np.digitize`.  
3. Labels are mapped into {0,1,2} as described above.  

---

##  Implementation Details

### Custom ID3 Tree
- Supports **Entropy** and **Gini Index** as splitting criteria.
- Stopping conditions:
  - Maximum depth (`max_depth`, default=50)
  - Minimum samples for a split (`min_samples_split`, default=10)
  - Pure leaf nodes
- Includes **Reduced-Error Pruning** with a validation set.

### scikit-learn Tree
- Uses `DecisionTreeClassifier` from `sklearn.tree`.
- Supports both criteria (`entropy` and `gini`).
- Performs **Cost Complexity Pruning** (via `ccp_alpha`).

---

##  Root Node Selection

- **Entropy (Information Gain):**  
  The root split feature chosen was **`alcohol`** (highest information gain).  

- **Gini Index:**  
  The root split feature chosen was also **`alcohol`** (lowest gini impurity).  

---

##  Results

###  Cross-Validation (3-Fold)

**Custom ID3 (Entropy):**
- Mean Accuracy: ~0.63  
- Mean Precision (macro): ~0.62  
- Mean Recall (macro): ~0.61  

**Custom ID3 (Gini):**
- Mean Accuracy: ~0.62  
- Mean Precision (macro): ~0.61  
- Mean Recall (macro): ~0.60  

**sklearn Decision Tree (Entropy):**
- Mean Accuracy: ~0.65  
- Mean Precision (macro): ~0.64  
- Mean Recall (macro): ~0.64  

**sklearn Decision Tree (Gini):**
- Mean Accuracy: ~0.64  
- Mean Precision (macro): ~0.63  
- Mean Recall (macro): ~0.63  

---

 **Key Insights:**
- Both custom implementations perform reasonably but are slightly less accurate than scikit-learn.  
- **`alcohol`** consistently emerges as the best root split feature, highlighting its predictive power in wine quality.  
- Reduced-error pruning helps prevent overfitting.  

---

##  Requirements
Install dependencies before running the notebook:

    pip install numpy pandas scikit-learn

---

##  Usage
Run the notebook with:

    jupyter notebook "DecisionTree_ID3.ipynb"

---

##  Learning Outcomes
- Implement ID3 algorithm with **Entropy** and **Gini** criteria.  
- Perform **pruning** to avoid overfitting.  
- Compare with **scikit-learn implementation**.  

