# Online Retail Customer & Business Analytics

An end-to-end retail analytics project using Python, SQL concepts, machine learning, and Power BI to analyse transactional data, understand customer behaviour, evaluate retention, and identify customer inactivity patterns.

## Project Overview

This project analyses the [Online Retail II dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository.

The analysis transforms approximately 1.07 million retail transaction records into actionable business insights through data preparation, exploratory analysis, customer segmentation, cohort analysis, and predictive modelling.

The project combines Python-based analytics and interactive Power BI dashboards to examine business performance, customer value, purchasing behaviour, cancellation exposure, and potential customer inactivity.

## Business Objectives

- Analyse sales performance and purchasing trends.
- Assess data quality and identify transaction anomalies.
- Understand customer purchasing behaviour and customer value.
- Segment customers using RFM analysis.
- Identify behavioural customer groups using K-Means clustering.
- Evaluate customer retention through cohort analysis.
- Examine cancellation exposure across customer segments.
- Predict customer inactivity over a defined 90-day window.
- Compare classification models and optimise prediction thresholds.
- Develop interactive Power BI dashboards for business reporting.

## Dataset

| Attribute | Details |
|---|---|
| Dataset | Online Retail II |
| Source | UCI Machine Learning Repository |
| Period | 1 December 2009 – 9 December 2011 |
| Original records | 1,067,371 |
| Original columns | 8 |
| Processed columns | 24 |

The dataset contains transaction-level information, including invoice identifiers, product codes, descriptions, quantities, invoice dates, prices, customer IDs, and countries.

## Tools & Technologies

- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Analytics:** Exploratory Data Analysis, statistical analysis, RFM analysis, cohort analysis
- **Machine Learning:** K-Means clustering, Logistic Regression, Random Forest
- **Model Evaluation:** Precision, Recall, F1-score, ROC-AUC, confusion matrix, silhouette score
- **Business Intelligence:** Microsoft Power BI
- **Data Handling:** CSV, Excel, Jupyter Notebook

## Project Workflow

### 1. Data Understanding and Preparation
- Examined dataset structure, data types, distributions, and transaction characteristics.
- Assessed missing values, duplicate records, negative quantities, and invalid prices.
- Investigated cancellation transactions and transaction-level anomalies.
- Created additional analytical features, including transaction line value and invoice classification.
- Prepared a structured dataset for downstream analysis.

### 2. Exploratory Data Analysis
- Examined sales and transaction patterns.
- Analysed product and country-level performance.
- Investigated customer purchasing behaviour.
- Evaluated cancellation activity and its impact on transaction value.
- Identified trends and patterns relevant to retail operations.

### 3. Customer Segmentation
- Performed Recency, Frequency, and Monetary (RFM) analysis.
- Classified customers into behavioural segments.
- Applied K-Means clustering using scaled customer behavioural features.
- Compared customer groups based on purchasing activity and monetary contribution.

### 4. Customer Retention and Cohort Analysis
- Analysed customer retention across monthly acquisition cohorts.
- Examined one-time and repeat purchasing behaviour.
- Evaluated repeat purchase rates and customer recency.
- Assessed cancellation exposure across RFM segments.

### 5. Predictive Customer Inactivity Modelling
- Defined customer inactivity as the absence of a qualifying purchase during a subsequent 90-day prediction window.
- Built Logistic Regression and Random Forest classification models.
- Evaluated model performance using precision, recall, F1-score, ROC-AUC, and confusion matrices.
- Evaluated classification thresholds using out-of-fold cross-validation.
- Analysed feature importance to understand the variables associated with model predictions.

**Important:** The prediction target represents inactivity during a defined 90-day period. It should not be interpreted as permanent customer churn.

## Key Analytical Findings

### Customer Segmentation

K-Means clustering identified three behavioural customer groups:

| Customer Segment | Customers | Share |
|---|---:|---:|
| Regular Moderate-Value | 2,332 | 39.85% |
| Dormant Low-Value | 1,823 | 31.15% |
| High-Value Active | 1,697 | 29.00% |
| **Total** | **5,852** | **100%** |

The clustering model achieved a silhouette score of **0.4018**, with a mean Adjusted Rand Index of **0.9939** across stability checks.

### Customer Inactivity Prediction

The prediction dataset contained 4,314 customers:

- 2,648 customers (61.38%) were inactive during the defined 90-day prediction window.
- 1,666 customers (38.62%) remained active.

Logistic Regression and Random Forest were evaluated against a dummy baseline.

**Logistic Regression at the selected 0.40 threshold:**

| Metric | Test Result |
|---|---:|
| Accuracy | 73.00% |
| Precision | 72.60% |
| Recall | 90.00% |
| F1-score | 80.37% |
| ROC-AUC | 78.63% |

The threshold was selected through out-of-fold cross-validation, prioritising precision among candidate thresholds meeting a minimum recall requirement of 90%.

This threshold captures more potentially inactive customers, while also increasing false-positive predictions. The trade-off is important when considering retention campaign costs and available intervention capacity.

## Power BI Dashboard

The project includes a five-page interactive Power BI dashboard:

1. **Sales Performance Overview** – Overall sales performance and transaction trends.
2. **Customer Behaviour & Segmentation Analysis** – RFM segments, customer value, and behavioural patterns.
3. **Product & Market Performance Analysis** – Product contribution, geographic performance, sales trends, and demand analysis.
4. **Customer Retention & Behaviour Analytics** – Cohort retention, repeat purchasing, customer activity, and recency.
5. **Predictive Analytics & Customer Inactivity Modelling** – Model comparison, confusion matrices, threshold analysis, ROC curves, and feature importance.

The Power BI report is available in the `PowerBI` folder.

## Repository Structure

```text
Online-retail-customer-analytics/
│
├── PowerBI/
│   └── PowerBI Dashboards.pbix
│
├── 01_Data_Understanding.ipynb
├── 02_Data_Cleaning_Preparation.ipynb
├── 03_Exploratory_Data_Analysis.ipynb
├── 04_Online_Retail_Analytics_Portfolio.ipynb
│
├── cancellation_exposure_by_rfm_segment.csv
├── cohort_retention_matrix.csv
├── customer_inactivity_feature_importance.csv
├── customer_inactivity_model_comparison.csv
├── customer_inactivity_roc_curve.csv
├── customer_inactivity_status.csv
├── customer_inactivity_threshold_analysis.csv
├── customer_rfm_segments.csv
│
├── .gitignore
├── requirements.txt
└── README.md
```

## How to Explore the Project

1. Start with `01_Data_Understanding.ipynb` to understand the dataset.
2. Open `02_Data_Cleaning_Preparation.ipynb` to review data preparation.
3. Explore `03_Exploratory_Data_Analysis.ipynb` for exploratory analysis.
4. Review `04_Online_Retail_Analytics_Portfolio.ipynb` for the consolidated analytical and modelling workflow.
5. Open the Power BI report to explore the interactive dashboards.

## Reproducibility

Clone the repository:

```bash
git clone https://github.com/Prashika-M/Online-retail-customer-analytics.git
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the original Online Retail II dataset from the UCI Machine Learning Repository and place it in the appropriate local data directory before running the notebooks.

The large raw and processed datasets are not included in this repository.

## Project Scope and Limitations

- Customer inactivity is defined using a specific 90-day observation and prediction framework, not permanent churn.
- Customer-level random stratified train/test splitting was used for model evaluation; the test set is not a temporal holdout.
- Model predictions indicate patterns in historical purchasing behaviour and should not be interpreted as causal explanations.
- The analysis is based on historical transactional data and does not establish future business outcomes.

## Author

**Prashika M.**

Data Analytics | Python | SQL | Power BI | Excel

[GitHub Profile](https://github.com/Prashika-M)

