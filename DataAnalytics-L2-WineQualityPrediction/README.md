# Wine Quality Prediction | Oasis Infobyte

**Data Analytics Internship - Level 2 Task 2**

## Project Overview
This project predicts red wine quality from physicochemical properties.
The original quality scores (3-8) were binned into 3 classes: Low (3-4), Medium (5-6), and High (7-8) to handle class imbalance.

## Dataset
- Source: Kaggle - Red Wine Quality
- Rows: 1599, Features: 11
- Features: fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol
- Target: quality

## Exploratory Data Analysis
- No missing values found
- Quality distribution is highly imbalanced (5 and 6 dominate)
- Alcohol has the highest positive correlation with quality (0.48)
- Volatile acidity has the highest negative correlation (-0.39)

## Models Used
1. Random Forest Classifier
2. SGD Classifier (with StandardScaler)
3. Support Vector Classifier - SVC (with StandardScaler)

Data was split 80/20 using stratified sampling.

## Results
| Model | Accuracy |
| :--- | :--- |
| Random Forest | 83.44% |
| SVC | 67.81% |
| SGD | 67.19% |

Random Forest performed best, especially on minority Low and High classes.

## Feature Importance
Top predictors: alcohol, volatile acidity, and sulphates.

## Conclusion
Random Forest is most suitable for deployment as it handles non-linear relationships, does not require scaling, and provides interpretable feature importance.

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook

#OasisInfobyte #DataAnalytics #MachineLearning
