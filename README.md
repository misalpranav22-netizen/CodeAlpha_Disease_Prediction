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

## Model Performance Comparison

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 98.25% | 95.61% |
| Precision | 98.61% | 95.89% |
| Recall | 98.61% | 97.22% |
| F1-Score | 98.61% | 96.55% |
| ROC-AUC | 0.9954 | 0.9932 |

## Final Model Selection

Logistic Regression was selected as the final model because it achieved:

- Highest test accuracy: 98.25%
- Highest F1-Score: 98.61%
- Highest ROC-AUC: 0.9954
- Better overall classification performance than Random Forest.

The trained model and fitted StandardScaler were saved using Joblib for future inference.


## Project Structure

```text
CodeAlpha_Disease_Prediction/
├── CodeAlpha_Disease_Prediction.ipynb
├── disease_prediction_model.pkl
├── disease_scaler.pkl
├── requirements.txt
└── README.md
```

## Installation and Usage

### 1. Download the repository

Download or clone this repository and open its directory.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

- Open `CodeAlpha_Disease_Prediction.ipynb` in Jupyter Notebook or Google Colab.
- Execute the notebook cells to preprocess data, train models and evaluate performance.

### 4. Saved Model

- `disease_prediction_model.pkl`: Trained Logistic Regression model.
- `disease_scaler.pkl`: Fitted StandardScaler.

Use the saved scaler to transform input features before generating predictions with the trained model.


## Sample Prediction

The trained model was tested on a sample from the test dataset and successfully predicted the correct class.

## Internship

This project was completed as part of the CodeAlpha Machine Learning Internship.

## Author

**Pranav Misal**

AI/ML Engineering Student
