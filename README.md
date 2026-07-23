````markdown
# Breast Cancer Classification using K-Nearest Neighbors (KNN)

## Student Details

- **Name:** Avnish Singh
- **Registration Number:** 23BCE11090
- **Enrollment Number:** IN26011337
- **Batch Number:** 1A
- **Assignment:** Assignment 4

---

# Objective

The objective of this project is to develop a Machine Learning model using the **K-Nearest Neighbors (KNN)** algorithm to classify breast tumors as **Malignant (M)** or **Benign (B)** based on diagnostic measurements.

---

# Dataset

**Dataset Name:** Breast Cancer Wisconsin Diagnostic Dataset

**Kaggle Link:**  
https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data

> **Note:** The dataset is not included in this repository. Please download it from Kaggle before running the notebook.

---

# Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

# Methodology

1. Imported the required libraries.
2. Loaded the dataset using Pandas.
3. Displayed the first five records.
4. Identified the numerical features and target variable.
5. Displayed dataset information and summary statistics.
6. Checked for missing values.
7. Removed unnecessary columns (`id` and `Unnamed: 32`).
8. Encoded the target variable using `LabelEncoder`.
9. Standardized the feature values using `StandardScaler`.
10. Split the dataset into **80% training** and **20% testing**.
11. Trained a **K-Nearest Neighbors (KNN)** classifier with **K = 5**.
12. Predicted the class labels for the test dataset.
13. Evaluated the model using:
    - Accuracy
    - Precision
    - Recall
    - F1-Score
    - Confusion Matrix
14. Analyzed the model performance.

---

# Results

The KNN classifier achieved high classification performance in predicting whether a breast tumor is **Malignant** or **Benign**.

### Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

The confusion matrix showed only a few incorrect classifications, indicating good model performance.

---

# Conclusion

The K-Nearest Neighbors (KNN) model successfully classified breast tumors using diagnostic measurements from the Breast Cancer Wisconsin Diagnostic dataset. After preprocessing the data, removing unnecessary columns, encoding the target variable, and applying feature scaling, the model achieved high accuracy with strong precision, recall, and F1-score values. Feature scaling was essential because KNN is a distance-based algorithm and performs best when all features are on the same scale. One limitation of KNN is that prediction becomes slower for large datasets since it calculates the distance between the test sample and every training sample.

---

# Repository Structure

```text
Breast-Cancer-Classification-KNN/
│── Assignment-4.ipynb
│── README.md
│── requirements.txt
└── images/
    └── confusion_matrix.png
````

---

# How to Run

### Clone the Repository

```bash
git clone https://github.com/Avnish2005Singh/ASSIGNMENT4_MP_ONLINE.git
```

### Move into the Project Directory

```bash
cd Breast-Cancer-Classification-KNN
```

### Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Run the Notebook

Open **Assignment-4.ipynb** in **Jupyter Notebook**  and run all cells.

---

# Author

**Name:** Avnish Singh

**Registration Number:** 23BCE11090

```
```
