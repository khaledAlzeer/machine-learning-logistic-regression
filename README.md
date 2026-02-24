# Logistic Regression – Social Network Ads Classification

## 📖 Project Overview

This project demonstrates **Logistic Regression** using Python and Scikit-Learn.

The goal is to **predict whether a user will purchase a product** based on Age and Estimated Salary.

The model uses:

- Feature Scaling (StandardScaler)
- Binary Logistic Regression
- Decision boundary visualization for training and test sets

Logistic Regression models **linear relationships** in the feature space and converts them into probabilities using the Sigmoid function, then classifies into two classes (0 or 1).

---

## 📂 Dataset Description

The dataset (`Social_Network_Ads.csv`) contains:

| Column           | Description                               |
|------------------|-------------------------------------------|
| Age              | User age (feature)                        |
| EstimatedSalary  | Estimated salary of user (feature)        |
| Purchased        | Target variable (0 = Not Purchased, 1 = Purchased) |

The dataset contains **401 rows**.

---

## 🛠 Steps Performed

1. Importing Libraries (NumPy, Pandas, Matplotlib, Scikit-Learn)
2. Loading Dataset and Splitting Features & Target
3. Splitting dataset into Training and Test sets
4. Feature Scaling
5. Training the Logistic Regression model on the Training set
6. Predicting new results
7. Predicting the Test set results
8. Making the Confusion Matrix & calculating Accuracy
9. Visualising Training and Test set results

---

## 📊 Key Takeaways

- Logistic Regression is a **linear model** in feature space but produces **probabilities (S-Curve)**
- Decision boundary in 2D feature space is a **straight line**
- Useful for **binary classification problems**
- Works best when data is **linearly separable**
