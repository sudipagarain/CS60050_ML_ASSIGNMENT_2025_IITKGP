# Linear Regression on Advertising Dataset

This project demonstrates how to build, train, and evaluate **linear regression models** using the [Advertising dataset](https://www.statlearning.com/s/Advertising.csv). The goal is to analyze how different types of advertising (TV, Radio, Newspaper) influence sales and to compare different regression techniques, including **polynomial regression**.

---

##  Project Structure
- `Linear_regression_advertising_25CS91F06.ipynb` — Jupyter Notebook containing the full workflow (data loading, preprocessing, training, evaluation, visualization).
- `Advertising-Dataset.csv` — Dataset used in the project (must be placed in the same folder as the notebook).

---

## Key Steps
1. **Data Loading**  
   - Import dataset (`TV`, `Radio`, `Newspaper`, and `Sales`).
   - Inspect basic statistics and relationships.

2. **Train/Test Split**  
   - Shuffle dataset with a fixed random seed.
   - Split into 80% training and 20% testing.

3. **Visualization**  
   - Scatter plots showing relationships between each advertising channel and sales.

4. **Modeling**
   - **Simple Linear Regression**: Using TV as a single predictor.
   - **Polynomial Regression**: Generating polynomial features of different degrees.
   - **Feature Scaling**: Min-Max scaling for stable training.

5. **Evaluation**
   - Plot **SSE (Sum of Squared Errors)** for different polynomial degrees.
   - Compare train vs test errors to detect underfitting/overfitting.
   - Visualize regression lines and prediction accuracy.

---

## Results
- **TV advertising** shows the strongest positive correlation with sales.
- **Polynomial regression** of moderate degree improves fit, but higher degrees may cause overfitting.
- The suitable degree is n = 2, because it gives the lowest test SSE (2.9393).¶
n=1 underfits (higher error).
n>2 overfits (train error drops but test error rises). So quadratic regression best balances bias and variance
- Visualizations confirm the effectiveness of regression models in capturing trends.

---

##  Requirements
Install the following Python libraries before running the notebook:

```bash
pip install numpy pandas matplotlib scikit-learn
```

---

##  Usage
1. Clone this repository or download the notebook and dataset.  
2. Place `Advertising-Dataset.csv` in the same directory as the notebook.  
3. Open the notebook in Jupyter Lab/Notebook:

```bash
jupyter notebook Linear_regression_advertising_25CS91F06.ipynb
```

4. Run all cells to reproduce results.

---

##  Learning Outcomes
- Understand how advertising channels affect sales.  
- Learn to apply **linear regression** and **polynomial regression**.  
- Explore **train/test split, scaling, and error evaluation**.  
- Gain experience in **visualizing regression performance**.
