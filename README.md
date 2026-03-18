# Insurance Fraud Detection

## Overview
This project builds machine learning models to detect fraudulent insurance claims.  
The pipeline loads claim data, prepares features, handles class imbalance, trains several models, and evaluates their performance.  

The final results are saved in a single Excel file with separate sheets for each model and metric.

## Dataset
- Place `train.csv` and `test.csv` inside the `data/` folder  
- The last column in each file must be the fraud label  
- If labels are stored as `Yes` or `No`, the script converts them to:  
  - `Yes` → 1  
  - `No` → 0  

## Pipeline Steps
- Load data  
- Split features and target  
- Encode categorical variables using one-hot encoding  
- Handle class imbalance using SMOTE  
- Tune model parameters using randomized search  
- Train multiple models  
- Evaluate model performance  
- Save results to an Excel file  

## Models Used
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- Stacking Ensemble (uses the three base models and a Gradient Boosting final estimator)  

## Evaluation Metrics
- Accuracy  
- Confusion Matrix  
- Classification Report  
- Cross-validation Score  

## Output File
- Excel file: `data/output_fraud_detection.xlsx`  
- Contains multiple sheets for each model with predictions, evaluation metrics, and cross-validation scores  

## Run the Project
```
python insurance_fraud_pipeline.py
```
- The console prints training progress and evaluation results  
- The Excel file with model outputs appears in the `data/` folder  

## Project Structure
```
insurance-fraud-detection
│
├── data
│   ├── train.csv
│   ├── test.csv
│   └── output_fraud_detection.xlsx
│
├── Insurance_Fraud.ipynb
└── README.md
```

## Requirements
- Python 3.x  
- Libraries: `pandas`, `numpy`, `scikit-learn`, `imbalanced-learn`, `openpyxl`  

Install dependencies:
```
pip install pandas numpy scikit-learn imbalanced-learn openpyxl
```
