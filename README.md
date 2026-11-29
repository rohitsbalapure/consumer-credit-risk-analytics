
# Consumer Credit Risk Analytics & Portfolio Monitoring

**Tools:** Databricks SQL | Power BI | DAX | SQL

## 1. Project Overview

This project focuses on analysing consumer credit risk and monitoring portfolio performance across 307K customers.

The objective is to provide a consolidated view of portfolio health, identify high-risk customer segments, understand behavioural drivers of default, and support deeper investigation through interactive reporting.

The solution combines data from multiple credit-related sources, transforms the data using Databricks SQL, and presents key risk indicators through an interactive Power BI dashboard.

## 2. Business Problem

Credit risk teams need a consistent view of portfolio performance across customer demographics, lending activity, external credit history, and repayment behaviour.

Looking only at overall portfolio figures does not reveal where risk is concentrated or which customer behaviours are associated with higher default rates.

This project addresses the following questions:

- What is the overall default rate and loan exposure?
- Which customer and product segments have higher default rates?
- How do external debt and overdue amounts relate to default risk?
- Do late payments and underpayments indicate higher default risk?
- Does previous credit application history provide useful risk signals?
- Which segments contribute disproportionately to portfolio defaults?

## 3. Project Highlights

- Processed 7 source tables containing 58M+ records using Databricks SQL.
- Built 3 analysis-ready tables for reporting and analysis.
- Validated transformed data against source records, covering 307K customers and 24,825 defaults.
- Handled invalid values, missing categories, and customers without historical records.
- Designed a Power BI star schema for analytical reporting.
- Created 17 DAX measures covering 15 business KPIs.
- Developed an interactive dashboard with KPI cards, charts, slicers, and cross-filtering.
- Analysed default patterns across customer, credit, and repayment behaviour.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks SQL | Data exploration, cleaning, transformation and aggregation |
| Power BI | Interactive reporting and visualisation |
| DAX | KPI calculations and analytical measures |
| SQL | Data validation and business logic |

## 5. Data Sources

The project uses seven interconnected datasets covering:

- Customer application and demographic information
- Existing credit bureau records
- Historical credit repayment behaviour
- Previous loan applications
- Previous application outcomes
- Point-of-sale and cash loan instalment history
- Credit card repayment and balance history

The source datasets were transformed into three analysis-ready tables to support portfolio-level, segment-level, and behavioural analysis.

## 6. Data Transformation – Databricks SQL

The SQL transformation layer was developed to prepare consistent and reliable reporting tables.

Key activities:

- Explored source tables and examined relationships between datasets.
- Analysed record counts, missing values, invalid values, and duplicate records.
- Aggregated historical records before combining datasets to control join duplication.
- Handled customers with missing historical credit or repayment information.
- Created consolidated analytical tables for Power BI.
- Validated customer counts and default counts against the source data.

**Data validation:**
- Customer population: 307,511
- Default customers: 24,825

## 7. Power BI Data Modelling & DAX

A star schema was designed to organise the transformed data and support consistent analytical reporting.

Created 17 DAX measures covering 15 business KPIs.

### Key Performance Indicators

| KPI | Business Purpose |
|---|---|
| Total Customers | Monitor portfolio size |
| Total Loan Exposure | Measure lending exposure |
| Default Customers | Track default volume |
| Default Rate | Measure portfolio credit risk |
| Average Loan Amount | Understand lending profile |
| Average Income | Assess customer income profile |
| Total Bureau Debt | Monitor external credit exposure |
| Total Overdue Amount | Identify external delinquency |
| Maximum DPD | Assess worst observed credit delinquency |
| Late Payment Rate | Measure repayment discipline |
| Underpayment Rate | Identify payment stress |
| Average Days Late | Measure payment delay severity |
| Previous Approval Rate | Understand historical application outcomes |
| Previous Refusal Rate | Identify historical refusal patterns |
| Credit Card Utilization | Assess revolving credit usage |

## 8. Key Business Insights

The analysis identified several patterns associated with default outcomes:

- **Late Payments:** Default rate increased from 6.8% to 12.7% as late-payment behaviour increased.
- **Age:** Default rate declined from 12.3% to 3.7% across the analysed age segments.
- **Loan Type:** Cash loans showed an 8.4% default rate compared with 5.5% for revolving loans.

These findings help identify customer segments and repayment behaviours that require further credit risk investigation.

*Note: These are observed associations in the dataset and do not establish causation.*

## 9. Dashboard & Reporting

The Power BI dashboard provides an interactive view of portfolio performance and credit risk.

Key reporting capabilities:

- Portfolio-level KPI monitoring.
- Customer and demographic risk segmentation.
- Product-level default and exposure analysis.
- Credit bureau and repayment behaviour analysis.
- Historical application analysis.
- Interactive filtering and cross-highlighting.

### Dashboard Screenshots

Add your actual dashboard screenshots below.
<img width="1320" height="736" alt="image" src="https://github.com/user-attachments/assets/4edd7f38-6f9b-43ff-9510-a6c4866e86a4" />![Uploading credit-risk-hero.svg git.svg…]()



<img width="1867" height="742" alt="image" src="https://github.com/user-attachments/assets/67ba8eaa-295e-447c-8968-416b1d457842" />


## 10. Repository Structure

```text
consumer-credit-risk-analytics/
│
├── README.md
│
├── Documentation/
│   ├── Business_Requirements.md
│   ├── KPI_Definitions.md
│   └── Data_Model.md
│
├── SQL/
│   ├── 01_data_exploration.sql
│   ├── 02_data_cleaning.sql
│   ├── 03_data_transformation.sql
│   └── 04_final_analysis.sql
│
├── PowerBI/
│   └── Consumer_Credit_Risk.pbix
│
└── Dashboard_Screenshots/
    ├── dashboard_overview.png
    ├── default_analysis.png
    └── portfolio_analysis.png
```

## 11. Business Value

This solution provides a consolidated approach to consumer credit risk monitoring by connecting portfolio performance with customer characteristics, external credit exposure, and repayment behaviour.

It enables analysts and business stakeholders to identify higher-risk segments, monitor portfolio concentration, and investigate behavioural patterns associated with loan defaults.

---

**Project Category:** Data Analytics | Credit Risk Analytics | Business Intelligence

**Tools:** Databricks SQL | Power BI | DAX
