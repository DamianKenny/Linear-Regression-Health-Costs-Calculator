# 🏥 Linear Regression Health Costs Calculator

This project implements a **Linear Regression model** to predict **healthcare costs** based on personal and demographic data. It is developed in **Python** and designed to run in **Google Colaboratory**.

The objective is to train a regression model that accurately estimates medical expenses and generalizes well to unseen data.

---

## 🧠 Project Overview

The model uses a **supervised learning regression approach** to predict healthcare expenses. A dataset containing individual attributes and corresponding medical costs is used to train and evaluate the model.

Categorical features are converted into numerical representations, and the dataset is split into **training** and **testing** subsets to measure model performance.

To successfully complete the challenge, the model must achieve a **Mean Absolute Error (MAE) below 3500**, meaning predictions are within $3500 of actual healthcare costs on average.

---

## 🛠️ Technologies Used

* Python
* Google Colaboratory
* NumPy
* Pandas
* TensorFlow / Keras
* Matplotlib

---

## ⚙️ Dataset Preparation

* Categorical data is encoded into numerical values
* The dataset is split:

  * **80%** training data
  * **20%** testing data
* The target column (`expenses`) is removed from the datasets and stored separately as:

  * `train_labels`
  * `test_labels`

---

## 📈 Model Training & Evaluation

1. A linear regression model is created and trained using the training dataset.
2. The model is evaluated using unseen test data.
3. Performance is measured using **Mean Absolute Error (MAE)**.
4. The final cell:

   * Evaluates model accuracy
   * Predicts healthcare expenses
   * Graphs predicted vs actual costs

---

## ✅ Success Criteria

To pass the challenge:

```python
model.evaluate(...)
```

must return:

* **Mean Absolute Error < 3500**

This confirms the model predicts healthcare costs with acceptable accuracy.

---

## 🚀 Getting Started

1. Open the notebook in **Google Colab**
2. Create a copy in your own account
3. Run the first two cells to import libraries and load data
4. Implement data preprocessing and model training
5. Run the final cell to evaluate and visualize results
6. Enable link sharing if submitting the Colab notebook

---

## 📖 Notes

* Additional learning resources may be required, similar to real-world ML projects
* The final evaluation uses **unseen test data** to check generalization
* Visualization helps assess prediction accuracy and model behavior

---

Now commit it.
This repo doesn’t fear regression—it **controls it**. 🦇
