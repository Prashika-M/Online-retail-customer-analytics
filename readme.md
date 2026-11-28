# Online Retail Business Analytics

## Project Overview

An end-to-end retail analytics project using the Online Retail II dataset to investigate sales performance, customer purchasing behaviour, customer segmentation, cancellation exposure, and customer inactivity.

The project combines Python-based data analysis, statistical techniques, machine learning, and Power BI dashboard development to translate transactional data into actionable business insights.

## Business Objectives

- Analyse retail transaction patterns and purchasing trends.
- Assess data quality and identify transaction anomalies.
- Understand customer purchasing behaviour and value.
- Segment customers using RFM analysis.
- Identify behavioural customer clusters using K-Means.
- Evaluate customer inactivity using classification models.
- Develop interactive Power BI dashboards for business reporting.

## Dataset

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository  
**Period:** 1 December 2009 – 9 December 2011

The dataset contains retail transactions with information including invoice identifiers, product codes, descriptions, quantities, invoice dates, prices, customer IDs, and countries.

**Processed dataset dimensions:**
- 1,067,371 transaction records
- 23 columns

## Project Workflow

### 1. Data Understanding and Cleaning
- Inspected dataset structure, data types, and missing values.
- Examined duplicate transactions and transaction anomalies.
- Investigated cancellations, negative quantities, and zero or negative prices.
- Created derived variables for transaction classification and analysis.
- Prepared a processed dataset for downstream analysis.

### 2. Exploratory Data Analysis
- Analysed transaction patterns and customer purchasing behaviour.
- Investigated product and country-level activity.
- Examined purchase values, quantities, and cancellation patterns.
- Evaluated missing customer identification and transaction quality.

### 3. RFM Customer Segmentation

Applied Recency, Frequency, and Monetary analysis to identify customer behaviour and value.

**Eligible customer population:** 5,852 customers.

The analysis identified ten customer segments, including:
- Champions
- Loyal Customers
- Potential Loyalists
- New Customers
- Developing Customers
- At Risk
- Cannot Lose Them
- Hibernating
- Recent Low-Value Customers
- Other Mixed Profiles

### 4. K-Means Clustering

Applied K-Means clustering using:
- Recency
- Log-transformed Frequency
- Log-transformed Monetary value

StandardScaler was used for feature scaling.

**Selected model:** K = 3  
**Silhouette score:** 0.4018  
**Mean stability ARI:** 0.9939

The three resulting behavioural groups were interpreted as:
- Regular Moderate-Value Customers
- Dormant Low-Value Customers
- High-Value Active Customers

A gross-versus-net sensitivity analysis was also conducted to examine the impact of cancellation adjustments on customer cluster assignments.

### 5. Customer Inactivity Prediction

Developed classification models to identify customers who made no qualifying purchase during a subsequent 90-day prediction window.

Models evaluated:
- Logistic Regression
- Random Forest
- Dummy Classifier baseline

The evaluation included stratified train-test splitting, classification metrics, ROC-AUC, confusion matrices, and threshold analysis.

**Logistic Regression – test set results at threshold 0.40:**
- Accuracy: 73.00%
- Precision: 72.60%
- Recall: 90.00%
- F1-score: 80.37%
- ROC-AUC: 0.7863

The 0.40 threshold was selected through out-of-fold cross-validation based on a precision-recall criterion.

**Important:** The target represents inactivity over the defined prediction window, not permanent customer churn. The evaluation used a random customer-level stratified split rather than a temporal holdout.

## Power BI Dashboard

The Power BI report is being developed to communicate the analytical findings through interactive visualisations.

### Page 1 – Retail Sales Performance Overview
- Purchase value and transaction KPIs
- Monthly purchase value trends
- Monthly order volume
- Average order value
- Country-level purchase analysis
- Units sold

### Page 2 – Customer Behaviour & Segmentation Analysis
- RFM customer segment distribution
- Gross purchase value by segment
- Average purchase frequency
- Average recency
- Customer-level frequency versus monetary scatter plot
- RFM segment performance matrix
- Cancellation burden by segment

Additional dashboard pages covering retention, inactivity prediction, and model quality are planned.

## Technology Stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Data visualisation | Matplotlib, Seaborn |
| Machine learning | Scikit-learn |
| Notebook environment | Jupyter Notebook |
| Business intelligence | Microsoft Power BI |
| Version control | Git and GitHub |

## Repository Structure

```text
Online-Retail-Business-Analytics/
│
├── Data/
│   ├── Raw/
│   └── Processed/
│
├── Notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_Data_Cleaning_Preparation.ipynb
│   └── 03_Exploratory_Data_Analysis.ipynb
│
├── PowerBI/
│
├── Visualizations/
│
├── src/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Business Applications

The analysis can support retail business decisions involving:

- Customer retention and re-engagement strategies.
- Identification of high-value customer groups.
- Customer prioritisation based on purchasing behaviour.
- Monitoring cancellation exposure.
- Data-driven customer inactivity monitoring.
- Sales and customer performance reporting.

## Project Status

**In Progress**

Python-based data analysis, customer segmentation, clustering, and inactivity modelling have been developed. Power BI dashboard development and final GitHub documentation are ongoing.

---

*This project is intended for analytical demonstration and portfolio purposes. Model predictions represent the defined inactivity target and should not be interpreted as definitive customer churn predictions.*