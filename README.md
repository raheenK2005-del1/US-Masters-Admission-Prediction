# US Master's Admission Prediction Using Machine Learning

## Project Overview

This project focuses on analysing student admission-related factors and developing machine learning models to predict admission competitiveness for Master's programmes in the United States.

The objective is to understand how academic performance, standardised test scores, research experience and other student-related attributes contribute to admission outcomes.

## Problem Statement

Admission to Master's programmes in the United States depends on several academic and profile-related factors. Analysing these factors can help identify patterns associated with admission competitiveness.

This project uses supervised machine learning classification techniques to analyse student profiles and predict admission outcomes.

## Objectives

- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA) to identify meaningful patterns.
- Analyse relationships between student attributes and the target variable.
- Build and compare multiple classification models.
- Handle class imbalance using SMOTE.
- Evaluate model performance using appropriate classification metrics.

## Dataset

The dataset contains student admission-related information, including academic and profile characteristics.

The analysis considers features such as academic scores, test performance and other admission-related attributes.

*Note: The original dataset is maintained separately. Refer to the dataset source or obtain the dataset independently before running the notebook.*

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn

## Project Workflow

### 1. Data Loading and Understanding
Loaded the dataset and examined its structure, dimensions, data types and statistical summaries.

### 2. Data Cleaning and Preprocessing
Performed data quality checks and prepared the features for machine learning.

### 3. Exploratory Data Analysis
Used statistical summaries and visualisations to understand feature distributions, relationships and patterns in the dataset.

### 4. Handling Class Imbalance
Applied the Synthetic Minority Over-sampling Technique (SMOTE) to address class imbalance in the training data.

### 5. Model Building
Implemented and evaluated the following classification algorithms:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### 6. Model Evaluation
Compared model performance using classification evaluation metrics, including:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 7. Model Selection
Compared the classification models and selected Logistic Regression with SMOTE based on the evaluation results obtained during the analysis.

## Key Learning Outcomes

- Understanding the end-to-end supervised machine learning workflow.
- Applying preprocessing techniques to real-world-style datasets.
- Understanding and addressing class imbalance.
- Comparing classification algorithms using evaluation metrics.
- Interpreting model performance to support data-driven conclusions.

## Repository Structure

```text
US-Masters-Admission-Prediction/
│
├── data/
├── notebooks/
│   └── admission_prediction.ipynb
├── images/
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries using:

   `pip install -r requirements.txt`

3. Place the dataset in the `data` folder.
4. Open the Jupyter Notebook inside the `notebooks` folder.
5. Update the dataset path in the notebook if required.
6. Run the notebook cells sequentially.

## Conclusion

This project demonstrates the application of supervised machine learning to student admission analysis. Through data preprocessing, exploratory analysis, class imbalance handling and model evaluation, the project explores how machine learning can support the understanding of admission competitiveness.

---

**Project Category:** Machine Learning | Supervised Learning | Classification

**Developed using:** Python and Scikit-learn