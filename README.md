# Breast Cancer Diagnosis Prediction using KNN and K-Means Clustering

## Objective
The goal of this assignment was to classify breast cancer diagnoses in Malignant (M) and Benign (B) classes, using two of the most popular unsupervised and supervised machine learning techniques: K-Means clustering for data grouping and K-Nearest Neighbors (KNN) for prediction.

## Dataset
The dataset used is the Breast Cancer Diagnostic Dataset.

## Project Steps

1.  **Data Preprocessing:**
    * Values in diagnosis Column have been converted: M → 1 (Malignant), B → 0 (Benign).
    * Columns that did not need (id, Unnamed : 32) to be removed.
    * All the features were scaled from 0-1 with Min-Max Normalization.
    * Data was split into 80% Training and 20% Testing sets.

2.  **K-Means Clustering:**
    * We used the K-Means algorithm with k=2 to see class-wise clustering (natural grouping of benign and malignant) in data. (See the notebook for what this cross-tabulation looks like.)

3.  **K-Nearest Neighbors (KNN) Classification:**
    * A KNN model was trained using $k=5$ neighbors.

## Model Evaluation Results (KNN, k=5)

The model achieved the following performance metrics on the 20% test set:

| Metric | Score |
| :--- | :--- |
| **Accuracy** | 0.9649 |
| **Precision** | 1.0000 |
| **Recall** | 0.9048 |
| **F1-Score** | 0.9500 |

### Key Finding
The model exhibited Precision of **1.00**, which means all cases that the model predicted to be Malignant were indeed Malignant (False positive =0). The recall of **0.9048** means that **90.5%** of all actual Malignant cases were detected.

## Files in this Repository
* `Assignment.ipynb`: The Google Colab notebook containing the complete code for all steps.
* `Dataset.csv`: The original data file.
* `README.md`: This project summary and explanation.