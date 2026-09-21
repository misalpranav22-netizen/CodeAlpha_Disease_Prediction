# CodeAlpha Disease Prediction

## Project Overview

This project implements a machine learning system for classifying breast cancer cases using the Breast Cancer Wisconsin (Diagnostic) dataset.

The project compares Logistic Regression and Random Forest models and evaluates their performance using accuracy, precision, recall, F1-score, and ROC-AUC.

> **Disclaimer:** This project is an educational machine-learning demonstration and is not intended for clinical diagnosis or medical decision-making.

## Dataset

The project uses the Breast Cancer Wisconsin (Diagnostic) dataset available through scikit-learn.

- Total samples: 569
- Features: 30
- Classes: Malignant and Benign
- Missing values: None
- Duplicate rows: None

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
- Google Colab / Jupyter Notebook

## Machine Learning Workflow

1. Load the dataset
2. Explore the dataset
3. Check missing values and duplicates
4. Analyze class distribution
5. Split data into training and testing sets
6. Standardize features using StandardScaler
7. Train Logistic Regression
8. Train Random Forest
9. Evaluate both models
10. Compare model performance
11. Select the final model
12. Save the model and scaler
13. Perform sample predictions

## Models

### Logistic Regression

- Accuracy: 98.25%
- Precision: 98.61%
- Recall: 98.61%
- F1-Score: 98.61%
- ROC-AUC: 99.54%

### Random Forest

- Accuracy: 95.61%
- Precision: 95.89%
- Recall: 97.22%
- F1-Score: 96.55%
- ROC-AUC: 99.32%

## Final Model

Logistic Regression was selected as the final model for this project based on the evaluation results on the test dataset.

## Saved Model Files

- `disease_prediction_model.pkl` - trained Logistic Regression model
- `disease_scaler.pkl` - fitted StandardScaler
- `requirements.txt` - required Python packages

## Project Notebook

`CodeAlpha_Disease_Prediction.ipynb`

## Sample Prediction

The trained model was tested on a sample from the test dataset and successfully predicted the correct class.

## Internship

This project was completed as part of the CodeAlpha Machine Learning Internship.

## Author

**Pranav Misal**

AI/ML Engineering Student
