# Fraud Detection - Level 2 Task 3

Oasis Infobyte Data Analytics Internship

## Dataset
10,000 credit card transactions, 10 columns. Only 151 fraud (1.51%), 9,849 non-fraud. Highly imbalanced.

## EDA
- 12 missing values filled with median
- Fraud rate highest in Grocery (2.0%), then Food and Travel
- Amount alone is a weak fraud signal

## Why Accuracy is Misleading
Predicting non-fraud for all gives 98.49% accuracy but catches 0 frauds. Used Precision, Recall, F1 and AUC-ROC instead.

## Method
80/20 stratified split, StandardScaler, SMOTE on training data only (121 fraud -> 7,879 fraud), Logistic Regression vs Random Forest.

## Results
| Model | Precision | Recall | F1 | AUC-ROC |
|---|---|---|---|---|
| Logistic Regression | 0.2887 | 0.9333 | 0.4409 | 0.9933 |
| Random Forest | 0.7857 | 0.7333 | 0.7586 | 0.9981 |

Logistic Regression caught 28/30 frauds with 69 false alarms. Random Forest caught 22/30 with far fewer false alarms.

## Feature Importance
transaction_hour, device_trust_score, foreign_transaction, velocity_last_24h, location_mismatch

## Recall vs Precision
Recall matters most. Missing fraud costs money and trust, a false alarm only costs verification.

## Scalability
1M transactions/hour = 278/second. Deploy saved scaler+model as API, batch prediction, Kafka streaming, cloud auto-scaling, drift monitoring and regular retraining.

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, imbalanced-learn
