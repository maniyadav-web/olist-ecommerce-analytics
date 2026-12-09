# Olist E-Commerce Business Analytics

An end-to-end business analytics project exploring e-commerce operations, customer behaviour, sales performance, payments, and delivery efficiency using the Olist Brazilian E-Commerce dataset.

## Project Overview

This project analyses Olist's e-commerce data to identify business trends, evaluate operational performance, and derive actionable insights. It combines Python-based data analysis, data cleaning, SQL querying, and dashboard development.

The project follows a structured analytics workflow, from raw data exploration to business reporting and visualisation.

## Objectives

- Understand and clean raw e-commerce datasets.
- Build a relational SQLite database.
- Analyse sales, customers, products, payments, and delivery performance.
- Identify trends and patterns through SQL and Python.
- Develop an interactive-style business dashboard and an executive report.

## Tools and Technologies

- **Python:** Pandas, NumPy, Matplotlib
- **SQL:** SQLite
- **Environment:** Jupyter Notebook
- **Visualisation:** Matplotlib, Google Sheets
- **Version Control:** Git and GitHub

## Project Structure

```text
olist-ecommerce-analytics/
├── data/
│   ├── raw/
│   └── processed/
├── database/
│   └── olist_analytics.db
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_sql_database.ipynb
│   ├── 04_business_insights.ipynb
│   └── 05_business_dashboard.ipynb
├── outputs/
│   └── dashboard_charts/
├── reports/
│   ├── business_report.pdf
│   └── dashboard_screenshots/
├── .gitignore
└── README.md
```

## Workflow

### 1. Data Understanding
- Explored the nine source datasets.
- Examined data types, missing values, duplicates, and relationships.
- Identified key fields and potential data-quality issues.

### 2. Data Cleaning and Preparation
- Cleaned and prepared the datasets using Python and Pandas.
- Removed exact duplicate geolocation records.
- Exported cleaned datasets for further analysis.
- Validated row counts after processing.

### 3. SQL Database Development
- Created a relational database using SQLite.
- Imported the cleaned datasets into nine tables.
- Established and checked database relationships.
- Added indexes to support frequently used queries.
- Verified database integrity and foreign-key consistency.

### 4. Business Analysis
Analysed key business areas, including:
- Overall sales and order performance.
- Monthly revenue trends.
- Product category performance.
- Payment method distribution.
- Customer purchasing behaviour.
- Delivery performance and customer satisfaction.
- Regional sales and seller performance.

### 5. Dashboard and Reporting
- Created charts using Python and Matplotlib.
- Developed a Google Sheets business dashboard.
- Prepared an executive business report summarising the findings.

## Key Business Findings

| Metric | Result |
|---|---:|
| Total orders | 99,441 |
| Delivered orders | 96,478 |
| Product revenue | R$13,591,643.70 |
| Delivery rate | 97.02% |
| Total sellers | 3,095 |
| Total products | 32,951 |
| Repeat customer rate | 3.00% |

### Selected Insights

- **Sales performance:** Product revenue totalled approximately R$13.59 million.
- **Customer loyalty:** Approximately 3% of customers with delivered orders made repeat purchases.
- **Product categories:** Health & Beauty, Watches & Gifts, and Bed & Bath Table were the three highest-revenue categories.
- **Payment behaviour:** Credit cards contributed approximately 78.34% of total payment value.
- **Delivery and satisfaction:** Late-delivery review records had an average score of 2.57, compared with 4.29 for on-time delivery review records.
- **Regional performance:** São Paulo recorded the highest delivered-order volume and product revenue among Brazilian states.

## Dashboard Preview
### Dashboard Visualisations

**1. Total Orders vs Delivered Orders**

![Total Orders vs Delivered Orders](reports/dashboard_screenshots/Total%20Orders%20vs%20Delivered%20Orders.png)

**2. Monthly Product Revenue Trend**

![Monthly Product Revenue Trend](reports/dashboard_screenshots/Monthly%20Product%20Revenue%20Trend.png)

**3. Top 10 Product Categories by Revenue**

![Top 10 Product Categories by Revenue](reports/dashboard_screenshots/Top%2010%20Product%20Categories%20by%20Revenue.png)

**4. Payment Method Contribution to Total Payment**

![Payment Method Contribution](reports/dashboard_screenshots/Payment%20Method%20Contribution%20to%20Total%20Payment.png)

**5. Customer Loyalty Distribution**

![Customer Loyalty Distribution](reports/dashboard_screenshots/Customer%20Loyalty%20Distribution.png)

**6. Late Delivery Rate by State**

![Late Delivery Rate by State](reports/dashboard_screenshots/Late%20Delivery%20Rate%20by%20State.png)

The project includes six dashboard visualisations:

1. Total Orders vs Delivered Orders
2. Monthly Product Revenue Trend
3. Top 10 Product Categories by Revenue
4. Payment Method Contribution to Total Payment
5. Customer Loyalty Distribution
6. Late Delivery Rate by State

Dashboard screenshots and the exported business report are available in the `reports/` directory.

## Repository Contents

- **Notebooks:** Complete analysis workflow.
- **Processed Data:** Cleaned CSV datasets.
- **Database:** SQLite database containing the analytical tables.
- **Outputs:** Exported dashboard charts.
- **Reports:** Business report and dashboard screenshots.

## Limitations

- The analysis is based on historical Olist data and does not represent current market conditions.
- Customer loyalty is measured using customer identifiers and delivered-order history.
- Delivery and review-score comparisons indicate an association, not necessarily causation.
- State-level delivery comparisons should be interpreted carefully where order volumes are small.
- The analysis reflects the fields and quality of the available source datasets.

## Dataset

The project uses the Olist Brazilian E-Commerce dataset, which contains information about orders, customers, products, sellers, payments, reviews, and geolocation.

Please refer to the original dataset source and its terms of use when redistributing the data.

## Full Business Report

[View the Olist E-Commerce Business Report (PDF)](reports/business_report.pdf)

## Author

**Mani Yadav**

B.Tech Computer Science | Business Analytics Project

---

*This project was developed for practical learning and portfolio demonstration, showcasing an end-to-end data analytics workflow using Python, SQL, and dashboard reporting.*