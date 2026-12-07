# Task 2: Customer Segmentation with K-Means

**Track:** Data Analytics | **Level:** L1 | **Dataset:** Ecommerce Customers.csv (Kaggle)

## What I did
Segmented 500 e-commerce customers into 4 groups using K-Means clustering.

## Features used
- Length of Membership
- Yearly Amount Spent
- Time on App

## Method
1. Cleaned data - dropped Email, Address, Avatar
2. Descriptive statistics
3. StandardScaler for normalisation
4. Elbow Method to choose K=4
5. K-Means clustering
6. Visualised with 2 scatter plots + bar chart

## Results
- Cluster 1 - Champions (91): Highest membership + spend
- Cluster 3 - Loyal Regulars (155): Long membership, medium-high spend
- Cluster 2 - Growing (136): Medium membership + spend
- Cluster 0 - New / Low-Value (118): Shortest membership + lowest spend

## Insight
Length of Membership drives Yearly Amount Spent. Retaining customers is more profitable than acquiring new ones.
