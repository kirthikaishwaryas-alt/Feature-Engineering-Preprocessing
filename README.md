# Feature Engineering & Preprocessing Pipeline

## Project Overview
This project builds a reusable, leak-free machine learning preprocessing pipeline using Python and Scikit-Learn.

## Dataset
Titanic passenger dataset obtained from OpenML.

## Technologies Used
- Python
- Pandas and NumPy
- Scikit-Learn
- Matplotlib and Seaborn
- Google Colab

## Implementation
1. Dataset loading and exploration.
2. Missing-value analysis.
3. Train-test splitting before preprocessing.
4. Numerical feature imputation and scaling.
5. Categorical feature imputation and One-Hot Encoding.
6. ColumnTransformer and Pipeline implementation.
7. Correlation analysis.
8. Mutual Information feature importance.
9. Random Forest classification.
10. Model evaluation and pipeline saving.

## Data Leakage Prevention
The post-outcome columns `boat` and `body` were removed before model training.

## Final Model Result
- Model: Random Forest Classifier
- Accuracy: 85.5%

## Deliverables
- Feature_Engineering_Preprocessing.ipynb
- feature_engineering_pipeline.pkl
- README.md

## Conclusion
A reusable Scikit-Learn pipeline was developed to handle missing values, feature scaling, categorical encoding, and model training while preventing data leakage.
