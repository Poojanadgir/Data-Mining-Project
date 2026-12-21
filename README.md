# Data-Mining-Project

# Adult Income Prediction with Naive Bayes

A group data mining project that predicts whether a person earns more than $50K a year.

## Data
UCI Adult Census Income: 48,842 rows, 14 features

## What I did
- Cleaned the data (missing values, duplicates, repeated columns)
- Explored how education and marital status relate to income
- Worked through Bayes' theorem step by step
- Built Categorical, Gaussian, and combined Naive Bayes models
- Tested the independence assumption, smoothing, and thresholds

## Results (test set)
- Always guessing <=50K: 76.1% accuracy
- Combined model: 81.4% accuracy, 0.884 ROC-AUC (best ranking)
- Categorical model: 82.2% accuracy (best accuracy and F1)

## Tools
Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib
