# Credit Card Fraud Detection Using Machine Learning

This project builds a fraud detection pipeline using supervised machine learning techniques on a highly imbalanced credit card transaction dataset.

## Dataset
- Total transactions: 284,807
- Fraudulent transactions: 492
- Target column: Class (0 = Legitimate, 1 = Fraud)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- Matplotlib
- Seaborn

## Workflow
1. Data Loading & Exploration
2. Data Preprocessing
3. SMOTE Oversampling
4. Logistic Regression
5. Random Forest
6. Hyperparameter Tuning
7. Model Evaluation

## Evaluation Metrics
- Precision
- Recall
- F1-Score
- ROC-AUC

## Conclusion
Random Forest generally outperforms Logistic Regression for fraud detection on this highly imbalanced dataset.
