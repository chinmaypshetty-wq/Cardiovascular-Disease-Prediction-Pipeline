# Cardiovascular Disease Prediction Pipeline

## Project Overview
This project implements a robust machine learning pipeline to predict the presence of heart disease. Using a dataset of clinical health indicators, the solution employs advanced data preprocessing, imbalance handling via SMOTE, and ensemble modeling to achieve high classification performance. The project also features an automated reporting module that generates a PowerPoint presentation of the analysis results.

* **Language:** Python (Scikit-Learn, Pandas, NumPy)
* **Techniques:** SMOTE, PCA, L1 Feature Selection, SHAP Explainability
* **Output:** Classification Metrics & Automated PPT Report

## Methodology

### 1. Data Preprocessing
* **Cleaning:** Automated renaming of columns to snake_case and handling of duplicates.
* **Outlier Detection:** Applied Interquartile Range (IQR) capping to clamp extreme values in numeric features.
* **Imputation:** Used Median imputation for numerical data and Mode imputation for categorical data.

### 2. Feature Engineering & Selection
* **Binning:** Created age groups (`age_bin`) and peak depression categories (`oldpeak_bin`) to capture non-linear relationships.
* **Encoding:** Applied One-Hot Encoding (OHE) to categorical variables.
* **Selection:** Utilized Mutual Information scores and L1-regularized Logistic Regression (Lasso) to identify the top predictive features.

### 3. Modeling Strategy
* **Class Imbalance:** Addressed using Synthetic Minority Over-sampling Technique (SMOTE) within a dedicated pipeline to prevent data leakage.
* **Algorithms Evaluated:**
    * Logistic Regression (Baseline)
    * Random Forest Classifier
    * Histogram-based Gradient Boosting
    * XGBoost Classifier
* **Evaluation:** Models were assessed using Stratified K-Fold Cross-Validation (k=5) focusing on ROC-AUC scores.

## Key Technical Features
* **Pipelines:** Used `imbalanced-learn` pipelines to sequence preprocessing, sampling, and modeling steps ensuring reproducibility.
* **Explainability:** Integrated SHAP (SHapley Additive exPlanations) to interpret model decisions and feature importance.
* **Automation:** Includes a custom script using `python-pptx` that programmatically builds a slide deck from the generated EDA and result figures.

## How to Run

1.  **Installation**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Run the Analysis**
    Execute the notebook `notebooks/Heart_Disease_Analysis.ipynb` to perform the training and visualization.


## Future Improvements
* Hyperparameter tuning using Bayesian Optimization (Optuna).
* Deployment of the best model as a REST API using FastAPI.
