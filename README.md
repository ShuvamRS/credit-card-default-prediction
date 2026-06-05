# Credit Card Default Prediction

This project predicts whether a credit card client is likely to default on the next payment.

It uses customer credit information, repayment history, bill amounts, payment amounts, and demographic features to build and compare classification models.

## Project Goal

The goal is to identify clients with higher default risk.

Since the dataset is imbalanced, the project focuses on precision, recall, and F1-score instead of accuracy alone.

## Models Used

- Dummy Classifier
- Logistic Regression
- Random Forest
- HistGradientBoosting
- CatBoost

## Main Steps

- Load and inspect the dataset
- Perform exploratory data analysis
- Create new repayment and credit utilization features
- Build preprocessing pipelines
- Train and compare multiple models
- Tune the best model
- Evaluate final test performance
- Review feature importance

## Final Model

The tuned CatBoost model was selected as the final model.

Approximate test results:

- Precision: 0.50
- Recall: 0.61
- F1-score: 0.55

Repayment status, delay behavior, payment history, bill amounts, and credit utilization were among the most important predictors.

## Project Structure

```text
.
├── data/
│   └── UCI_Credit_Card.csv
├── notebooks/
│   └── credit_card_default_prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open and run:

```text
notebooks/credit_card_default_prediction.ipynb
```

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- CatBoost
