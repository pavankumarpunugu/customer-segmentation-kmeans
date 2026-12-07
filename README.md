# Customer Segmentation using K-Means Clustering

## Project Overview

Customer Segmentation is an unsupervised machine learning project that groups mall customers based on their annual income and spending behaviour.

The objective is to identify distinct customer segments so that businesses can understand customer behaviour and develop targeted marketing strategies.

## Problem Statement

A shopping mall has customer data but lacks insights into different customer spending patterns.

Using K-Means Clustering, this project identifies groups of customers with similar income and spending characteristics.

## Dataset

**Mall Customer Segmentation Dataset**

- Total records: 200 customers
- Total columns: 5
- Features used for clustering:
  - Annual Income (k$)
  - Spending Score (1–100)

Dataset: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Kaggle Notebooks

## Project Workflow

1. Dataset acquisition
2. Data understanding
3. Data cleaning
4. Exploratory Data Analysis (EDA)
5. Feature selection
6. Feature scaling using StandardScaler
7. Optimal K selection using Elbow Method and Silhouette Score
8. K-Means model training
9. Model evaluation
10. Cluster visualization
11. Business insights and customer segmentation

## Data Preprocessing

- Checked missing values.
- Checked duplicate records.
- Inspected numerical feature ranges.
- Examined categorical values.
- Selected Annual Income and Spending Score for clustering.
- Applied StandardScaler to normalize feature scales.

## Model Selection

The Elbow Method and Silhouette Score were used to determine the appropriate number of clusters.

**Selected number of clusters: K = 5**

## Model Evaluation

| Metric | Result |
|---|---:|
| Number of clusters | 5 |
| Inertia (WCSS) | 65.5684 |
| Silhouette Score | 0.5547 |
| Total customers | 200 |

## Customer Segmentation Results

| Cluster | Customers | Average Income ($K) | Average Spending Score |
|---|---:|---:|---:|
| 0 | 81 | 55.30 | 49.52 |
| 1 | 39 | 86.54 | 82.13 |
| 2 | 22 | 25.73 | 79.36 |
| 3 | 35 | 88.20 | 17.11 |
| 4 | 23 | 26.30 | 20.91 |

## Business Insights

- **Cluster 0 – Average Customers:** Medium income and medium spending behaviour.
- **Cluster 1 – Premium Customers:** High income and high spending behaviour.
- **Cluster 2 – High-Spending Budget Customers:** Low income and high spending behaviour.
- **Cluster 3 – Careful Spenders:** High income and low spending behaviour.
- **Cluster 4 – Low-Income, Low-Spending Customers:** Low income and low spending behaviour.

These segments can help businesses design targeted marketing campaigns, personalized offers, and customer loyalty programs.

## Project Outputs

- Customer cluster summary CSV
- Customer segmentation visualization
- Cluster evaluation metrics
- Jupyter Notebook implementation

## Conclusion

This project demonstrates how K-Means Clustering can be applied to customer segmentation using Python and Scikit-learn.

The final model divided 200 customers into five groups based on annual income and spending score, providing useful insights into customer behaviour.

## Author

**Pavankumar Punugu**
