# Hypertension Risk Prediction Using Machine Learning

## Overview
This project uses the 2022 Canadian Community Health Survey (CCHS) dataset to predict high blood pressure risk using demographic, socioeconomic, and behavioural factors. The goal was to compare machine learning models and select a model that is useful for health-risk screening.

## Problem Statement
High blood pressure is an important public health risk factor. This project explores whether survey-based variables such as age group, sex, smoking status, alcohol consumption, BMI risk, income, education, household size, region, immigration status, food security, and stress can help identify people with a higher likelihood of hypertension.

## Tools Used
- Python
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn
- Jupyter Notebook

## Data Preparation
Key preparation steps included:
- Parsed and reviewed the CCHS data dictionary.
- Selected variables based on relevance, coverage, and leakage risk.
- Excluded minors and focused the modeling dataset on adults.
- Recoded categorical survey responses into modeling ready variables.
- Treated “Not Stated” responses as missing values.
- Treated some valid skips contextually, such as alcohol related skips representing no alcohol consumption.
- Removed variables with leakage risk or poor interpretability.
- Created a final recoded modeling dataset with 63,318 adult respondents.

## Modeling Approach
The target variable was hypertension status. A train, validation, and test split was used with stratification to preserve the class ratio.

Models compared:
- Logistic Regression
- Logistic Regression with class balancing
- Decision Tree
- Random Forest
- Gradient Boosting

The preprocessing pipeline used:
- SimpleImputer for missing values
- OneHotEncoder for nominal variables
- scikit-learn Pipeline for consistent preprocessing and model training

## Model Selection
The selected model was **Logistic Regression with class balancing**.

Although this model did not produce the highest overall accuracy, it performed better for identifying the positive class, meaning people who actually had hypertension. In a health-risk screening context, reducing false negatives is important because missing a true hypertension case is more serious than flagging someone for follow-up.

## Key Results
Final test performance for the selected model:
- Accuracy: approximately 65%
- Recall for hypertension: approximately 81%
- Precision for hypertension: approximately 43%
- ROC-AUC: approximately 0.764

Interpretation:
The model is better at identifying people with hypertension than avoiding false positives. This is acceptable for a screening-style project, where the goal is to identify potentially high-risk individuals for further review.

## Visualization Screenshots
### Predicted Probability Distribution
![Predicted Probability Distribution](images/predicted_probability_distribution.png)

### Probability Distribution by Class
![Probability Distribution by Class](images/probability_distribution_by_class.png)

### Predicted Probability Violin Plot
![Predicted Probability Violin Plot](images/predicted_probability_violinplot.png)

## Limitations
- The model is based on survey data, not clinical measurements.
- Missingness patterns were not fully tested for missing not at random behaviour.
- Some health-related predictors could introduce leakage and should be handled carefully.
- The model should not be used for medical diagnosis.
- More validation would be required before real world use.

## My Contribution
This was a team machine learning project. My contribution included supporting the analytics workflow, understanding the data preparation and feature engineering process, reviewing model results, contributing to interpretation of findings, and preparing the project for portfolio presentation.

## Repository Contents
- `README.md` — project summary and results
- `images/` — project screenshots and model visualizations
- `notebook/` — notebook file, if included after cleaning
