Auto MPG Prediction Using Linear & Regularized Regression

Project Overview

This project explores regression techniques to predict vehicle fuel efficiency using structured numerical features.

The goal was not just to build a predictive model, but to analyze model behavior, understand multicollinearity, and compare regularization techniques in a practical workflow.

## Dataset

The dataset used in this project can be accessed from:
Dataset: UCI Machine Learning Repository
Data link : https://archive.ics.uci.edu/ml/datasets/auto+mpg

Objective
---------

Build a baseline Linear Regression model

Diagnose multicollinearity and coefficient instability

Apply Ridge and Lasso regularization

Tune hyperparameters using cross-validation

Compare model behavior and generalization

Key Concepts Explored
---------------------

This project focuses on applied machine learning fundamentals:

Linear Regression assumptions

Multicollinearity and its impact on coefficients

L2 Regularization (Ridge) for stability

L1 Regularization (Lasso) for feature selection

Bias–Variance tradeoff

Cross-validation for hyperparameter tuning

Model interpretability vs model complexity

Workflow
--------

Data preprocessing and cleaning

Handling missing values

Encoding categorical variables

Train–test split

Feature scaling

Baseline Linear Regression

Ridge Regression with cross-validation

Lasso Regression with cross-validation

Model comparison and interpretation

Model Insights
--------------

Baseline Linear Regression performed well with strong generalization.

Correlation analysis revealed moderate multicollinearity among predictors.

Ridge Regression improved coefficient stability without significantly changing predictive performance.

Lasso Regression demonstrated automatic feature selection but required careful tuning to avoid underfitting.

Cross-validation played a crucial role in selecting optimal regularization strength.

Overall, the dataset was well-structured, and aggressive regularization was not required.

Tech Stack
----------

Python

Pandas

NumPy

Scikit-learn

Matplotlib / Seaborn

Future Improvements
-------------------

Explore interaction effects and polynomial regression

Compare with tree-based models

Extend analysis to larger datasets

Perform residual diagnostics

Links
-----

Kaggle Notebook: https://www.kaggle.com/code/tsumathy/linear-reg-car-mpg)

Medium Article: https://medium.com/@jeffashu.mca/from-linear-regression-to-regularization-understanding-model-behavior-beyond-metrics-0ab9d0c1c611

Author: Sumathy T.



