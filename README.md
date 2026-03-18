Insurance Fraud Detection

This project builds machine learning models to detect fraudulent insurance claims.
The pipeline loads claim data, prepares features, handles class imbalance, trains several models, and evaluates their performance.

The final results are saved in a single Excel file with separate sheets for each model and metric.

Project Structure

insurance-fraud-detection
│
├── data
│   ├── train.csv
│   ├── test.csv
│   └── output_fraud_detection.xlsx
│
├── insurance_fraud_pipeline.py
├── requirements.txt
└── README.md

Install Python Packages
Install required libraries before running the pipeline: pip install pandas numpy scikit-learn imbalanced-learn openpyxl

Dataset
The project expects two files inside the data folder: train.csv and test.csv
The last column in each file must be the fraud label.
If labels are stored as Yes or No, the script converts them to:
    Yes → 1
    No → 0

Pipeline Steps
The script performs the following steps.
    Load data
    Split features and target
    Encode categorical variables using one hot encoding
    Handle class imbalance using SMOTE
    Tune model parameters using randomized search
    Train multiple models
    Evaluate model performance
    Save results to an Excel file

Models Used
Decision Tree
Random Forest
Gradient Boosting
Stacking Ensemble
The stacking model uses the three base models and a gradient boosting final estimator.

Evaluation Metrics
Each model is evaluated using:
Accuracy
Confusion matrix
Classification report
Cross validation score

Output File
After running the script, the pipeline creates an Excel file: data/output_fraud_detection.xlsx
The file contains multiple sheets for each model. Each sheet stores predictions, evaluation metrics, or cross validation scores.

Run the Project
Execute the pipeline script: python insurance_fraud_pipeline.py
The console prints training progress and evaluation results.
The Excel file with model outputs appears in the data folder.