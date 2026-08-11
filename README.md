# Credit Card Financial Dashboard | Power BI + PostgreSQL

## Overview

This project focuses on developing a comprehensive Credit Card Weekly Dashboard that provides real-time insights into key business metrics and trends. The dashboard enables stakeholders to effectively monitor credit card operations, analyze customer behavior, track financial performance, and make data-driven decisions.

The solution was built using PostgreSQL for data storage and Power BI for data visualization and reporting.

---

## Project Objective

To develop an interactive and comprehensive credit card dashboard that:

* Tracks weekly and year-to-date performance metrics.
* Monitors revenue, transactions, customer growth, and interest earnings.
* Provides customer segmentation based on age and income.
* Enables stakeholders to identify trends and make informed business decisions.
* Delivers real-time analytical insights through intuitive visualizations.

---

## Tech Stack

* **Power BI** – Dashboard Development & Visualization
* **PostgreSQL** – Database Management
* **SQL** – Data Import & Querying
* **DAX** – Data Modeling & KPI Calculations
* **CSV Files** – Source Data

---

## Project Workflow

### 1. Data Preparation

* Collected customer and transaction datasets in CSV format.
* Performed data validation and preprocessing.

### 2. Database Creation

* Created PostgreSQL tables for:

  * Customer Details
  * Credit Card Transaction Details

### 3. Data Import

* Imported CSV datasets into PostgreSQL using SQL commands.

### 4. Data Modeling

* Connected PostgreSQL database to Power BI.
* Established relationships between customer and transaction tables.

### 5. DAX Calculations

Created custom DAX measures and calculated columns for:

* Revenue Calculation
* Current Week Revenue
* Previous Week Revenue
* Age Group Segmentation
* Income Group Segmentation
* Weekly Trend Analysis

---

## DAX Calculations

### Age Group

```DAX
AgeGroup =
SWITCH(
TRUE(),
'public cust_detail'[customer_age] < 30, "20-30",
'public cust_detail'[customer_age] >= 30 &&
'public cust_detail'[customer_age] < 40, "30-40",
'public cust_detail'[customer_age] >= 40 &&
'public cust_detail'[customer_age] < 50, "40-50",
'public cust_detail'[customer_age] >= 50 &&
'public cust_detail'[customer_age] < 60, "50-60",
'public cust_detail'[customer_age] >= 60, "60+",
"Unknown"
)
```

### Income Group

```DAX
IncomeGroup =
SWITCH(
TRUE(),
'public cust_detail'[income] < 35000, "Low",
'public cust_detail'[income] >= 35000 &&
'public cust_detail'[income] < 70000, "Medium",
'public cust_detail'[income] >= 70000, "High",
"Unknown"
)
```

### Week Number

```DAX
week_num2 =
WEEKNUM('public cc_detail'[week_start_date])
```

### Revenue

```DAX
Revenue =
'public cc_detail'[annual_fees] +
'public cc_detail'[total_trans_amt] +
'public cc_detail'[interest_earned]
```

### Current Week Revenue

```DAX
Current_week_Revenue =
CALCULATE(
SUM('public cc_detail'[Revenue]),
FILTER(
ALL('public cc_detail'),
'public cc_detail'[week_num2] =
MAX('public cc_detail'[week_num2]
)))
```

### Previous Week Revenue

```DAX
Previous_week_Revenue =
CALCULATE(
SUM('public cc_detail'[Revenue]),
FILTER(
ALL('public cc_detail'),
'public cc_detail'[week_num2] =
MAX('public cc_detail'[week_num2]) - 1
))
```

---

# Dashboard Pages

## Page 1: Credit Card Customer Dashboard

![Customer Dashboard](images/customers.png)

**Key Features**

* Revenue by Customer Demographics
* Revenue by Income Group
* Revenue by Age Group
* Revenue by State
* Customer Acquisition Trends
* Gender-wise Revenue Analysis

---

## Page 2: Credit Card Transaction Dashboard

![Transaction Dashboard](images/transactions.png)

**Key Features**

* Weekly Revenue Analysis
* Transaction Count Trends
* Transaction Amount Trends
* Card Category Performance
* Interest Earned Analysis
* Activation & Delinquency Monitoring

---

## Week 53 Insights (31st December)

### Week-over-Week Performance

* Revenue increased by **28.8%**
* Total Transaction Amount increased significantly
* Total Transaction Count increased significantly
* Customer Count showed positive growth

### Year-to-Date Performance

| Metric                   | Value |
| ------------------------ | ----- |
| Overall Revenue          | 57M   |
| Total Interest Earned    | 8M    |
| Total Transaction Amount | 46M   |
| Male Customer Revenue    | 31M   |
| Female Customer Revenue  | 26M   |
| Activation Rate          | 57.5% |
| Delinquency Rate         | 6.06% |

### Key Business Insights

![Dashboard Insights](Dashboard%20Insights.pdf)

* Male customers contributed higher revenue than female customers.
* Blue and Silver credit cards accounted for approximately 93% of total transactions.
* Texas (TX), New York (NY), and California (CA) contributed nearly 68% of overall revenue.
* Customer activation rate remained strong at 57.5%.
* Delinquency rate was maintained at 6.06%.

---

## Business Impact

This dashboard enables stakeholders to:

* Monitor weekly business performance.
* Track revenue and transaction growth.
* Analyze customer demographics and spending behavior.
* Identify high-performing customer segments.
* Support strategic business decision-making using data-driven insights.

---

## Future Improvements

* Automated database refresh using scheduled ETL pipelines.
* Real-time dashboard updates.
* Predictive analytics for customer churn and delinquency risk.
* Credit card recommendation system using machine learning.

---

## Author

**Siba Narayana Parida**

NIT Rourkela

Data Science  | Data Analytics | Machine Learning
