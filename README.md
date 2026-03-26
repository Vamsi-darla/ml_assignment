# Understanding Why Ensemble Models Outperform Single Trees
### A Tutorial on Bias–Variance, Bagging, and Boosting

This tutorial investigates why ensemble methods such as Random Forest and Gradient Boosting often outperform a single Decision Tree. The tutorial explains the bias–variance tradeoff and demonstrates how ensemble learning improves model accuracy and stability through both theoretical discussion and practical experiments.

The project compares three models:

- Decision Tree
- Random Forest (bagging)
- Gradient Boosting (boosting)

Using both a synthetic dataset and a real-world dataset, the tutorial shows how ensemble models produce smoother decision boundaries, more stable predictions, and improved generalization performance.

---

## Datasets Used

Two datasets are used in the experiments.

**Two Moons Dataset**
- Generated using `sklearn.datasets.make_moons`
- Useful for visualizing non-linear decision boundaries.

**Breast Cancer Dataset**
- Provided by `sklearn.datasets.load_breast_cancer`
- Real-world dataset for binary classification of tumors.

---

## Requirements

The code is written in Python and requires the following libraries:

- Python 3
- scikit-learn
- NumPy
- pandas
- matplotlib
- Jupyter Notebook

You can install the required libraries using:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
