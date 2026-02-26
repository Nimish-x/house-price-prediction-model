# House Price Prediction

This repository contains my solution pipeline for the House Price Prediction Kaggle competition. It demonstrates end-to-end data processing and the application of multiple machine learning models to predict real estate prices accurately.

## 📊 Overview

Predicting house prices relies on finding relationships between various property features and their final selling price. This project involves structured preprocessing and compares several robust predictive algorithms, finally generating a submission based on the most accurate model.

## ✨ Features and Processing

- **Data Imputation**: Handles missing `PropertyAge` using median imputation to maintain dataset integrity.
- **Cross-Validation Setup**: Utilizes 10-fold Cross-Validation (8-fold for Random Forest to speed testing) ensuring the models are generalizable and robust against overfitting.
- **Model Comparison**: Explores a variety of tree-based and regularized linear models:
  - Ridge Regression (Baseline Linear Model)
  - LightGBM (Best Performing)
  - XGBoost 
  - Random Forest

## ⚙️ How to run locally
The core analysis and predictive modeling exists in the Jupyter Notebook:
[`House_Price_Prediction.ipynb`](House_Price_Prediction.ipynb)

Requirements to run the notebook locally:
- `numpy`
- `pandas`
- `scikit-learn`
- `xgboost`
- `lightgbm`

## 📈 Results
The performance of the models was evaluated using Cross-Validation RMSE (Root Mean Squared Error). LightGBM was ultimately chosen for the final dataset prediction file (`submission.csv`) due to its leading accuracy metric and speed.
