# Machine Learning Skills

A collection of hands-on Machine Learning implementations developed to understand and apply fundamental regression and classification techniques using Python and Scikit-learn.

## About the Project

This repository contains practical Machine Learning tasks covering supervised learning techniques, regression, and classification. Each implementation demonstrates data preprocessing, model training, prediction, performance evaluation, and data visualization.

The objective is to build a strong foundation in Machine Learning through practical implementation using real-world datasets.

## Projects Included

### 1. Simple Linear Regression

**Objective:** Predict Sales based on Quantity.

- Dataset: Sample Superstore
- Independent Variable: Quantity
- Dependent Variable: Sales
- Algorithm: Simple Linear Regression
- Evaluation Metrics:
  - R² Score
  - Mean Absolute Error (MAE)
- Visualization: Actual data points and regression line.

### 2. Multiple Linear Regression

**Objective:** Predict Sales using multiple independent variables.

- Dataset: Sample Superstore
- Input Features:
  - Quantity
  - Discount
  - Profit
- Target Variable: Sales
- Algorithm: Multiple Linear Regression
- Evaluation Metrics:
  - R² Score
  - Adjusted R²
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
- Visualization: Actual vs. Predicted Sales.

### 3. Logistic Regression

**Objective:** Predict customer churn based on customer information.

- Dataset: Telco Customer Churn
- Algorithm: Logistic Regression
- Data Preprocessing:
  - Missing Value Imputation
  - One-Hot Encoding
  - Feature Scaling
- Evaluation Metrics:
  - Accuracy
  - Precision
  - Recall
- Visualization: Predicted Churn Probabilities.

### 4. Email Spam Detection Using Machine Learning

**Objective:** Classify messages as Spam or Not Spam (Ham).

- Dataset: SMS Spam Collection Dataset
- Algorithm: Multinomial Naive Bayes
- Feature Extraction: TF-IDF Vectorization
- Data Preprocessing:
  - Data Cleaning
  - Duplicate Record Removal
  - Text Feature Extraction
- Evaluation Metrics:
  - Accuracy: 96.62%
  - Precision: 98.98%
  - Recall: 74.05%
- Visualization: Confusion Matrix.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook / VS Code | Development Environment |

## Machine Learning Workflow

1. Dataset Collection
2. Data Loading and Exploration
3. Data Cleaning and Preprocessing
4. Feature Selection and Extraction
5. Train-Test Splitting
6. Model Training
7. Prediction
8. Model Evaluation
9. Data Visualization

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aswini1228/ML-SKILLS.git
```

### 2. Navigate to the Project Directory

```bash
cd ML-SKILLS
```

### 3. Install the Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn
```

### 4. Run the Projects

Open the respective project folder in VS Code or Jupyter Notebook and execute the Python files or notebooks.

## Datasets

The projects use the following datasets:

- Sample Superstore Dataset
- Telco Customer Churn Dataset
- SMS Spam Collection Dataset

Ensure the required CSV datasets are available in the appropriate project directories before executing the programs.

## Learning Outcomes

Through these implementations, I gained practical experience in:

- Understanding supervised Machine Learning algorithms.
- Implementing Simple and Multiple Linear Regression.
- Applying Logistic Regression for classification.
- Performing data preprocessing and feature engineering.
- Working with Natural Language Processing and TF-IDF.
- Implementing Naive Bayes classification.
- Evaluating model performance using different metrics.
- Visualizing actual and predicted results.

## Author

**ASWINI**

B.Sc. Computer Science with Artificial Intelligence

GitHub: [ASWINI](https://github.com/aswini1228)

GitHub Repository: [ML-SKILLS](https://github.com/aswini1228/ML-SKILLS)

---

*This repository is part of my continuous Machine Learning learning journey.*
