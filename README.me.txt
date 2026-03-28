# Task 16: Hyperparameter Tuning using GridSearchCV

## 📌 Objective
To improve model performance by tuning hyperparameters using GridSearchCV and comparing default vs tuned model accuracy.

---

## 📊 Dataset Used
Breast Cancer Wisconsin Dataset  
(Source: sklearn built-in dataset)

---

## 🛠 Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- GridSearchCV
- Jupyter Notebook

---

## 🚀 Steps Performed

1. Loaded Breast Cancer dataset from sklearn.
2. Separated features and target variable.
3. Split data into training and testing sets.
4. Applied StandardScaler for feature scaling.
5. Trained default SVM model.
6. Calculated default model accuracy.
7. Defined hyperparameter grid.
8. Applied GridSearchCV with cross-validation.
9. Found best parameters.
10. Trained best model using GridSearchCV.
11. Compared default vs tuned model accuracy.
12. Saved comparison results.

---

## 🔍 Hyperparameters Tuned

- C
- kernel
- gamma

---

## 📈 Deliverables

- ✅ Default vs Tuned Accuracy Comparison
- ✅ Best Parameters from GridSearchCV
- ✅ Comparison Table (gridsearch_comparison.csv)
- ✅ Jupyter Notebook Implementation

---

## 📂 Project Files

- task16_gridsearch.ipynb
- gridsearch_comparison.csv
- README.md

---

## 🏆 Result

GridSearchCV successfully improved model performance by selecting optimal hyperparameters using cross-validation.

---

Presented by  
Celein Mathew