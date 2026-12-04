# Customer Segmentation Analysis

## Project Overview
This project was completed as part of the **Oasis Infobyte Data Analytics Internship**. The objective was to analyse customer purchasing behaviour and identify meaningful customer groups using **RFM Analysis** and **K-Means Clustering**.

## Dataset
- **File:** `global_ecommerce_sales.csv`
- **Records:** 2,000 orders
- **Columns:** 15
- **Unique customer names:** 1,534
- **Date range:** 2 January 2023 – 31 December 2025
- **Missing values:** 0
- **Duplicate rows:** 0

## Tools & Technologies
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- RFM Analysis
- K-Means Clustering

## Analysis Performed
1. Data loading and initial inspection
2. Data quality checks
3. Recency, Frequency and Monetary (RFM) calculation
4. RFM scoring and customer segmentation
5. K-Means clustering using scaled RFM features
6. Cluster evaluation using inertia and silhouette scores
7. Visualisations and business insights
8. Customer retention recommendations

## Key Results

| Metric | Result |
|---|---:|
| Total customers | 1,534 |
| Total revenue | 484,559.34 |
| Repeat customers | 392 |
| One-time customers | 1,142 |
| At-risk customers | 80 |
| RFM segments | 5 |
| K-Means clusters | 5 |

### RFM Segment Distribution

| Segment | Customers |
|---|---:|
| Others | 978 |
| Loyal Customers | 276 |
| Big Spenders | 164 |
| At Risk | 80 |
| Champions | 36 |

### K-Means Findings
The K-Means model was evaluated for cluster counts from 2 to 8. Five clusters were selected based on the silhouette-score comparison.

- **Cluster 0:** Inactive or long-lapsed customers
- **Cluster 1:** Frequent, higher-value customers
- **Cluster 2:** Premium spenders
- **Cluster 3:** Regular customers
- **Cluster 4:** Mostly one-time customers

These descriptions are interpretations of the cluster averages.

## Business Recommendations
- Offer VIP rewards to Champions.
- Encourage Loyal Customers through loyalty programmes and cross-selling.
- Provide personalised premium offers to Big Spenders.
- Run targeted win-back campaigns for At Risk customers.
- Use introductory promotions to encourage repeat purchases among Others.


