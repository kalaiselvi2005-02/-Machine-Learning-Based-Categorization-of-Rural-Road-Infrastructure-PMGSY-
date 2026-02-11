# Machine Learning-Based Classification of PMGSY Rural Road Projects

## Overview
This project applies machine learning and ensemble techniques to automatically
classify rural road infrastructure projects under different PMGSY schemes:
PMGSY-I, PMGSY-II, PMGSY-III, RCPLWEA, and PM-JANMAN.

The goal is to improve accuracy, scalability, and policy compliance in
government project categorization.

## Dataset
Source: AI Kosh (IndiaAI)
https://aikosh.indiaai.gov.in/web/datasets/details/pradhan_mantri_gram_sadak_yojna_pmgsy.html

Dataset contains ~2190 project records with physical and financial attributes.

## Methodology
- Data cleaning & preprocessing
- Categorical encoding
- Class imbalance handling using SMOTE
- Base models:
  - Random Forest
  - XGBoost
  - CatBoost
  - LightGBM
- Stacking ensemble with Logistic Regression meta-learner
- Rule-based overrides for LWE and tribal regions

## Results
- Best individual model accuracy: ~91%
- Stacked ensemble accuracy: ~90.6%
- Strong performance across major PMGSY schemes
- Minor confusion between PMGSY-II and PMGSY-III due to feature overlap

## Technologies
Python, Pandas, NumPy, Scikit-learn, XGBoost, CatBoost, LightGBM,
Imbalanced-learn, Matplotlib, Seaborn

## How to Run
1. Download dataset from AI Kosh
2. Open notebook in Google Colab
3. Upload dataset file
4. Run all cells sequentially

## Author
Kalaiselvi N
