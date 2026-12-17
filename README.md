# Home Credit Default Risk Prediction

## Project Overview
This project focuses on predicting whether a loan applicant is likely to experience payment difficulties using machine learning techniques.

The goal is to analyze applicant data, identify relevant patterns and features, and build classification models that can estimate the probability of loan repayment difficulties.

## Dataset
The project uses the **Home Credit Default Risk** dataset.

The target variable is:
- `TARGET = 0`: No payment difficulties.
- `TARGET = 1`: Payment difficulties.

The dataset contains information about loan applicants, including financial details, external credit scores, and personal characteristics.

## Project Workflow

### 1. Data Exploration and Analysis
- Explored the dataset and examined feature distributions.
- Investigated missing values and their patterns.
- Analyzed relationships between features and the target variable.
- Used correlation analysis to identify potentially relevant numerical features.

### 2. Feature Engineering
Created additional features to improve model performance, including:
- `AGE_YEARS`: Converted applicant age from days into years.
- Explored financial ratios and other potentially useful features.

### 3. Data Preprocessing
Applied preprocessing techniques based on feature types:
- Median and mean imputation for numerical features.
- Most frequent imputation for categorical features.
- Ordinal Encoding for loan contract type.
- Count Encoding for organization type.
- One-Hot Encoding for binned car age.
- ColumnTransformer and Pipeline to organize preprocessing and model training.

### 4. Model Building
Two classification algorithms were explored:

- **Logistic Regression**
- **Random Forest Classifier**

### 5. Model Evaluation
Used Stratified 5-Fold Cross-Validation to evaluate model performance.

The primary evaluation metric was **ROC-AUC**, supported by the mean score and standard deviation across folds.

#### Preliminary Results

| Model | Feature Set | Mean ROC-AUC | Std |
|---|---|---:|---:|
| Logistic Regression | New Features | 0.7229 | 0.0063 |
| Random Forest | New Features | 0.7270 | 0.0051 |

*These are preliminary cross-validation results using the tested configurations, not final test-set results.*

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Category Encoders
- Google Colab
- Jupyter Notebook

## Repository Structure

```text
Home-Credit-Default-Risk/
│
├── README.md
├── tutorial (1).ipynb
└── requirements.txt
```

## Future Improvements
- Further hyperparameter tuning.
- Experimenting with additional classification algorithms.
- Evaluating the final model on unseen test data.
- Exploring additional feature engineering techniques.

## Acknowledgments
Dataset: [Home Credit Default Risk – Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk)
