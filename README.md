

---

## 🌸 Iris Flower Classification – Machine Learning Project

### 📚 Overview

This project uses the **Iris dataset** to classify flowers into three species: **Setosa**, **Versicolor**, and **Virginica** based on their **sepal and petal length/width**. It demonstrates the full machine learning pipeline using Python, Pandas, Seaborn, and Scikit-learn.

---

### 🚀 Features

* Exploratory Data Analysis (EDA)
* Data visualization (pairplot, heatmap, confusion matrix)
* Label encoding of categorical target
* K-Nearest Neighbors (KNN) classification
* Model evaluation (accuracy, classification report, confusion matrix)

---

### 🗂️ Dataset

* File: `iris.csv`
* Columns:

  * `sepal_length`
  * `sepal_width`
  * `petal_length`
  * `petal_width`
  * `species` (target label)

---

### 🧪 Technologies Used

* Python
* Pandas
* Seaborn
* Matplotlib
* Scikit-learn

---

### 🛠️ How to Run

1. Clone the repository or download the code.
2. Make sure you have the required libraries installed:

   ```bash
   pip install pandas seaborn matplotlib scikit-learn
   ```
3. Open the Jupyter Notebook or Python file and run step-by-step.
4. Ensure `iris.csv` is in the same directory.

---

### 📊 Visualizations

* **Pairplot:** Shows feature relationships for each species.
* **Heatmap:** Displays correlation between numeric features.
* **Confusion Matrix:** Visualizes classification performance.

---

### 📈 Model Used

* **Algorithm:** K-Nearest Neighbors (KNN)
* **Accuracy Achieved:** 100% on test data
* **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score

---

### 🧠 Learnings

This project helps you learn:

* How to load and preprocess a dataset
* How to visualize data for better understanding
* How to train and evaluate an ML model
* How to interpret ML evaluation metrics

---

### 📌 Sample Output

```
Accuracy: 1.0

Classification report:
               precision    recall  f1-score   support

    Setosa        1.00      1.00      1.00         8
    Versicolor    1.00      1.00      1.00        12
    Virginica     1.00      1.00      1.00        10

    Accuracy                           1.00        30
```

---

### 📦 Optional Extensions

* Try other algorithms like SVM or Decision Tree
* Deploy with Flask or Streamlit
* Add user input to classify a custom flower

---
