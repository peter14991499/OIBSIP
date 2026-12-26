# Task 3: Data Cleaning and Preprocessing

## Dataset
Titanic dataset, 891 rows and 12 columns.

## Data Quality Issues Found
- Age: 177 missing (19.87%)
- Cabin: 687 missing (77.10%)
- Embarked: 2 missing (0.22%), and inconsistent case ('s' instead of 'S')
- Duplicates: 0
- Outliers: Age 66, Fare 116 using IQR method

## Cleaning Decisions
- Age filled with median (28) to avoid outlier influence and retain rows
- Cabin dropped due to 77.10% missing
- Embarked filled with mode (S) and standardised to uppercase
- Sex standardised to lowercase, text fields stripped of extra spaces
- Age converted to int, Sex/Embarked/Pclass converted to category

## Outliers
Kept, because they are genuine values: children, elderly passengers, and high first-class fares. Removing them would bias survival analysis.

## Final Result
891 rows, 11 columns, 0 missing values, 0 duplicates.
Cleaned file saved as titanic_cleaned.csv
