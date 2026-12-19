# Breast Cancer Prediction using Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Classification-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Algorithm-Logistic%20Regression-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter" />
</p>

<p align="center">
  A machine learning project that uses Logistic Regression to classify breast cancer tumors as malignant or benign based on diagnostic features.
</p>

---

## Overview

Breast cancer is one of the most common forms of cancer worldwide. Early detection and accurate diagnosis play an important role in treatment and patient care.

This project explores how machine learning can be applied to breast cancer classification using the Logistic Regression algorithm.

The model analyzes numerical features extracted from breast cell measurements and predicts whether a tumor is:

- **Benign (B):** Non-cancerous.
- **Malignant (M):** Cancerous.

The primary objective is to understand the complete machine learning workflow, from data preprocessing and exploratory data analysis to model training and evaluation.

## Objectives

- Understand and analyze a breast cancer diagnostic dataset.
- Perform data cleaning and preprocessing.
- Explore relationships between different diagnostic features.
- Implement Logistic Regression for binary classification.
- Train and evaluate a machine learning model.
- Understand how classification algorithms support medical data analysis.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Development and experimentation |

## Machine Learning Algorithm

### Logistic Regression

Logistic Regression is a supervised machine learning algorithm commonly used for binary classification problems.

In this project, it is used to predict the probability of a tumor belonging to either the benign or malignant class.

The logistic function is:

\[
\sigma(z)=\frac{1}{1+e^{-z}}
\]

Where:

\[
z=w_1x_1+w_2x_2+\cdots+w_nx_n+b
\]

The predicted probability is converted into a class label using a classification threshold.

## Project Workflow

```mermaid
flowchart TD
    A[Dataset Collection] --> B[Data Loading]
    B --> C[Exploratory Data Analysis]
    C --> D[Data Cleaning]
    D --> E[Feature Selection]
    E --> F[Data Preprocessing]
    F --> G[Train-Test Split]
    G --> H[Logistic Regression]
    H --> I[Model Prediction]
    I --> J[Model Evaluation]
```

### 1. Data Collection

Load the breast cancer diagnostic dataset containing numerical measurements associated with tumor characteristics.

### 2. Exploratory Data Analysis

Analyze the dataset to understand:

- Feature distributions.
- Target class distribution.
- Relationships between numerical features.
- Correlations between variables.
- Potential patterns in benign and malignant samples.

### 3. Data Preprocessing

Prepare the dataset for machine learning by performing the required preprocessing steps, such as:

- Handling missing values, if present.
- Removing irrelevant columns.
- Encoding categorical target labels.
- Feature scaling where required.

### 4. Model Training

Train a Logistic Regression classifier using the prepared dataset.

The dataset is divided into training and testing subsets to evaluate the model on unseen observations.

### 5. Model Evaluation

Evaluate classification performance using appropriate metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Model Evaluation

Model evaluation is important for understanding how well a classifier performs, particularly when working with medical datasets.

The following metrics can be used:

**Accuracy**

Measures the proportion of correctly classified samples.

**Precision**

Measures how many predicted positive cases are actually positive.

**Recall**

Measures how many actual positive cases are correctly identified.

**F1-score**

Provides a balance between precision and recall.

**Confusion Matrix**

Shows correct and incorrect predictions for each class.

> Note: Actual model performance metrics should be added after running the notebook. Medical predictions from this project are experimental and must not be used for clinical diagnosis.

## Repository Structure

```text
Breast-Cancer-Prediction/
│
├── LogisticRegression.ipynb
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.x
- Jupyter Notebook
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/abishekak18/Breast-Cancer-Prediction.git
```

### 2. Navigate to the Project

```bash
cd Breast-Cancer-Prediction
```

### 3. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `LogisticRegression.ipynb` and execute the cells sequentially.

## Key Learnings

Through this project, I explored:

- Supervised machine learning.
- Binary classification.
- Exploratory data analysis.
- Data preprocessing and feature scaling.
- Logistic Regression implementation.
- Training and testing machine learning models.
- Classification performance evaluation.

## Future Improvements

- Compare Logistic Regression with Random Forest, SVM, and Decision Trees.
- Perform hyperparameter tuning.
- Apply cross-validation.
- Use ROC curves and AUC for evaluation.
- Perform feature importance and interpretability analysis.
- Build an interactive prediction interface using Streamlit.

## Disclaimer

This project is developed for educational and machine learning experimentation purposes only. It is not a certified medical diagnostic system and should not be used to make healthcare decisions.

---

## Author

**Abishek E**

GitHub: [@abishekak18](https://github.com/abishekak18)

---

<p align="center">
  If you find this project useful, consider giving the repository a ⭐.
</p>
