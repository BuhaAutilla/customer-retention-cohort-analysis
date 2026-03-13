# Customer Retention Cohort Analysis

Cohort-based analysis of customer retention using transactional retail data.

## Objective

Measure how customer cohorts behave after their first purchase and identify retention patterns over time.

## Scope

The analysis includes:

- transaction cleaning
- first-purchase cohort assignment
- monthly retention calculation
- cohort and retention visualization
- export of summary result tables

## Dataset

Online Retail transactional dataset.

Core fields used in the analysis:

- `InvoiceNo`
- `InvoiceDate`
- `CustomerID`
- `Quantity`
- `UnitPrice`
- `Country`

## Key Insights

- retention is strongest in the acquisition month
- repeat purchase behavior declines over time
- cohort performance varies across months
- the output can support CRM, remarketing, and lifecycle analysis

## Visuals

### Retention Matrix

![Retention Matrix](images/cohort_retention_heatmap.png)

### Cohort Sizes

![Cohort Sizes](images/cohort_sizes_heatmap.png)

### Average Retention Trend

![Average Retention Trend](images/average_retention_by_month.png)

## Outputs

- `results/cohort_counts.csv`
- `results/retention_matrix_pct.csv`
- `results/average_retention_by_month.csv`
- `results/summary_metrics.csv`

## Project Structure

```text
customer-retention-cohort-analysis/
├── data/
│   └── raw/
│       └── online_retail.csv
├── images/
├── notebooks/
│   └── customer_retention_cohort_analysis.ipynb
├── results/
├── src/
├── .gitignore
└── README.md

## Stack

Python, Jupyter Notebook, pandas, numpy, matplotlib, seaborn