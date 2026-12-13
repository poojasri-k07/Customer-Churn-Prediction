# Customer Churn Prediction

## Project Overview
This project predicts whether a telecom customer is likely to leave the company using Machine Learning techniques.

The project uses the IBM Telco Customer Churn dataset and demonstrates data preprocessing, machine learning pipelines, cross-validation, and hyperparameter tuning.

## Dataset
- Dataset: IBM Telco Customer Churn
- Total Records: 7,043
- Total Columns: 21
- Target Variable: Churn

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Workflow
1. Data Collection and Exploration
2. Data Cleaning and Preprocessing
3. Numerical and Categorical Feature Handling
4. ColumnTransformer
5. Machine Learning Pipelines
6. Random Forest Classification
7. Gradient Boosting Classification
8. 5-Fold Cross-Validation
9. Hyperparameter Tuning using GridSearchCV
10. Feature Importance Analysis
11. Model Evaluation and Export

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 77.79% | 60.34% | 47.59% | 53.21% | 81.62% |
| Gradient Boosting | 80.62% | 67.35% | 52.41% | 58.95% | 84.34% |
| Tuned Random Forest | 79.63% | 64.75% | 51.07% | 57.10% | 83.24% |
| Tuned Gradient Boosting | 80.06% | 66.32% | 50.53% | 57.36% | 84.52% |

## Key Findings
- Contract type (Month-to-month) was the most important feature.
- Customer tenure was the second most important feature.
- Monthly charges and total charges also influenced predictions.
- The original Gradient Boosting model achieved the highest test F1-score of 58.95%.

## Project Files
- `Customer_Churn_Pred
