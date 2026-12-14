# 🏦 Bank Transaction Analysis | Power BI

[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?logo=powerbi&logoColor=black)](https://app.powerbi.com/links/AGVC3F3SWV?ctid=1158e2d5-dc24-41ad-abce-62841076dbde&pbi_source=linkShare)

<p align="center">
  <img
    src="./Screenshots/Dashboard-Cover.jpg"
    alt="Bank Transaction Analysis Power BI Dashboard"
    width="100%"
  />
</p>

## 📌 About the Project

**Bank Transaction Analysis** is an interactive Business Intelligence project developed using **Microsoft Power BI**, exploring 13.31 million financial transactions with a total recorded transaction value of **$571.84 million**, covering **1,219 unique clients** over the period **2010–2019**.

The project was developed and presented as part of my participation in the **DataDrip Hackathon**, sponsored by [**Qafza | قفزة**](https://www.linkedin.com/company/qafzafortech/). This experience provided an opportunity to challenge my analytical and visualization skills, transform large-scale transactional data into meaningful insights, and develop an interactive banking analytics solution.

The report features a centralized **Banking Analytics Hub** with eight analytical modules, covering transaction behavior, customer demographics, card and payment preferences, financial trends, client activity, and merchant performance.

🔗 [**View Live Interactive Power BI Dashboard**](https://app.powerbi.com/links/AGVC3F3SWV?ctid=1158e2d5-dc24-41ad-abce-62841076dbde&pbi_source=linkShare)

🔗 [**Original Dataset – Kaggle**](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets)

---

## 🎯 Project Objectives

1. Analyze historical banking transaction activity across multiple years.
2. Understand customer demographics and transaction behavior.
3. Evaluate card usage and payment method preferences.
4. Compare deposits and withdrawals across different time periods.
5. Examine yearly, quarterly, and monthly transaction patterns.
6. Identify clients with the highest and lowest transaction values.
7. Analyze transaction distribution across merchant cities.
8. Evaluate merchant-level and client-level transaction activity.
9. Examine transaction frequency and transaction value patterns.
10. Develop an interactive and organized Power BI reporting experience.

---

## 📊 Key Metrics at a Glance

| Metric | Value |
|---|---:|
| Total Transaction Amount | $571.84M |
| Total Transactions | 13.31M |
| Unique Clients | 1,219 |
| Analysis Period | 2010–2019 |
| Report Pages | 9 |
| Analytical Modules | 8 |
| BI Platform | Microsoft Power BI |

---

## 📁 Dataset Information

This project uses the **Financial Transactions Dataset: Analytics**, published by ComputingVictor on Kaggle.

🔗 [**View Original Dataset on Kaggle**](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets)

The dataset contains synthetic financial transaction records designed to simulate consumer banking and card payment activity. It provides transaction-level information, customer demographics, card attributes, merchant categories, and fraud labels.

### Dataset Overview

| Attribute | Description |
|---|---|
| Dataset Name | Financial Transactions Dataset: Analytics |
| Publisher | ComputingVictor |
| Source | Kaggle |
| Dataset Type | Synthetic Data |
| Domain | Banking & Financial Transactions |
| Data Granularity | Transaction-Level |
| Transactions Analyzed | 13.31 Million |
| Unique Clients Analyzed | 1,219 |
| Analysis Period | 2010–2019 |
| Transaction Currency | USD |

### Original Dataset Files

| File Name | Description |
|---|---|
| `transactions_data.csv` | Transaction records, amounts, timestamps, merchant information, and payment methods. |
| `cards_data.csv` | Card attributes, brands, types, and credit information. |
| `users_data.csv` | Customer demographics and financial attributes. |

### Dataset Characteristics

- Synthetic financial transaction records.
- Historical transaction activity across multiple years.
- Customer demographic and financial attributes.
- Debit and credit card information.
- Merchant and payment method attributes.

### Data Authenticity Disclaimer

The original dataset contains synthetic records and does not represent actual banking transactions or real customer financial activity.

It is used in this project for educational purposes, analytical exploration, and demonstrating Business Intelligence and Power BI reporting capabilities.

---

## 🗺️ Dashboard Navigation Quick Reference

The report consists of one centralized navigation hub and eight dedicated analytical modules.

| Page # | Module Name | Theme | Primary Focus |
|---|---|---|---|
| **0** | **Banking Analytics Hub** | Centralized Hub | Interactive landing page with eight navigation cards. |
| **1** | **Transaction Performance Overview** | Forest Green | 24-hour deposit and withdrawal cycles, demographics, card and payment breakdowns. |
| **2** | **Annual Transaction Trends** | Burnt Terracotta | Annual deposits vs. withdrawals, YoY Growth %, and YTD. |
| **3** | **Quarterly Transaction Trends** | Ochre Gold | Quarterly transaction trends, QoQ Growth %, and QTD. |
| **4** | **Monthly Transaction Trends** | Charcoal Slate | Monthly transaction trends, MoM Growth %, and MTD. |
| **5** | **Client Transaction Rankings** | Navy & Cyan | Ranking the 10 highest-value and lowest-value clients. |
| **6** | **Geographic Transaction Analysis** | Petrol Teal | Geographic transaction amounts and counts across merchant cities. |
| **7** | **Merchant Performance Analysis** | Slate Indigo | Merchant-level transaction rankings, counts, and lookups. |
| **8** | **Client Activity & Transaction Analysis** | Deep Maroon | Individual client transaction summaries, values, and frequency. |

---

# 🖼️ Report Walkthrough & Previews

## 🏠 0. Banking Analytics Hub

A centralized landing page providing access to all eight analytical modules through custom navigation cards, icons, and interactive page navigation.

<p align="center">
  <img src="./Screenshots/0. Banking Analytics Hub.jpg" alt="Banking Analytics Hub" width="100%" />
</p>

---

## 📈 1. Transaction Performance Overview

Provides an overview of transaction behavior, financial activity, customer demographics, and payment preferences.

### Core KPIs

- Total Transaction Amount: **$571.84M**
- Total Transactions: **13.31M**
- Unique Clients: **1,219**

### Hourly Transaction Analysis

- Analyzes hourly deposits and withdrawals across the 24-hour cycle.
- Identifies peak transaction periods.
- Compares transaction activity throughout the day.

### Customer Demographics

| Dimension | Segment | Transaction Amount |
|---|---|---:|
| Gender | Female | $293M |
| Gender | Male | $279M |
| Age Group | 45–54 | $153M |
| Age Group | 35–44 | $115M |
| Age Group | 55–64 | $111M |
| Income | $20,000–$40,000 | $212M |
| Income | $41,000–$60,000 | $189M |

### Card & Payment Analysis

| Dimension | Category | Transaction Amount |
|---|---|---:|
| Card Type | Debit | $326M |
| Card Type | Credit | $226M |
| Card Type | Debit (Prepaid) | $20M |
| Card Brand | Mastercard | $288M |
| Card Brand | Visa | $219M |
| Card Brand | Amex | $47M |
| Card Brand | Discover | $18M |
| Payment Method | Swipe | $287M |
| Payment Method | Chip | $195M |
| Payment Method | Online | $89M |

<p align="center">
  <img src="./Screenshots/1. Transaction Performance Overview.jpg" alt="Transaction Performance Overview" width="100%" />
</p>

---

## 📅 2. Annual Transaction Trends

Evaluates annual transaction trends and compares deposits and withdrawals from 2010 to 2019.

### Key Metrics

- Total Transaction Amount.
- Previous Year Total Amount.
- Year-over-Year (YoY) Growth %.
- Year-to-Date (YTD) Amount.

<p align="center">
  <img src="./Screenshots/2. Annual Transaction Trends.jpg" alt="Annual Transaction Trends" width="100%" />
</p>

---

## 🗓️ 3. Quarterly Transaction Trends

Examines quarterly deposit and withdrawal volumes, identifying seasonal transaction patterns across Q1, Q2, Q3, and Q4.

### Key Metrics

- Quarterly Total Amount.
- Previous Quarter Total Amount.
- Quarter-over-Quarter (QoQ) Growth %.
- Quarter-to-Date (QTD) Amount.

<p align="center">
  <img src="./Screenshots/3. Quarterly Transaction Trends.jpg" alt="Quarterly Transaction Trends" width="100%" />
</p>

---

## 📆 4. Monthly Transaction Trends

Provides a January–December breakdown of deposits, withdrawals, and monthly transaction trends.

### Key Metrics

- Monthly Total Amount.
- Previous Month Total Amount.
- Month-over-Month (MoM) Growth %.
- Month-to-Date (MTD) Amount.

<p align="center">
  <img src="./Screenshots/4. Monthly Transaction Trends.jpg" alt="Monthly Transaction Trends" width="100%" />
</p>

---

## 🏆 5. Client Transaction Rankings

Identifies clients with the highest and lowest transaction values using ranked tables and horizontal bar charts.

| Ranking Tier | Highlight | Client ID | Total Amount |
|---|---|---:|---:|
| Top 10 Clients | Highest-ranking client | 96 | $2.45M |
| Bottom 10 Clients | Lowest-ranking client | 1289 | $26.61K |

<p align="center">
  <img src="./Screenshots/5. Client Transaction Rankings.jpg" alt="Client Transaction Rankings" width="100%" />
</p>

---

## 📍 6. Geographic Transaction Analysis

Analyzes transaction amounts and transaction counts across merchant cities using interactive tables and comparative bar charts.

| Merchant City | Total Amount | Transactions |
|---|---:|---:|
| Houston | $6.62M | 146.9K |
| Miami | $3.55M | 87.4K |
| Louisville | $3.20M | 66.1K |
| San Francisco | $3.18M | 47.5K |
| Atlanta | $3.13M | 54.3K |

Additional cities include Memphis, Las Vegas, Los Angeles, Minneapolis, Oakland, Orlando, Brooklyn, Dallas, and others.

<p align="center">
  <img src="./Screenshots/6. Geographic Transaction Analysis.jpg" alt="Geographic Transaction Analysis" width="100%" />
</p>

---

## 🏪 7. Merchant Performance Analysis

Provides detailed merchant-level transaction analysis, including performance rankings, transaction volumes, transaction counts, horizontal bar charts, and interactive lookup tables.

### Key Metrics

| Metric | Value |
|---|---:|
| Top Merchant ID | 27092 |
| Total Transaction Amount | Approximately $53M |
| Number of Transactions | Approximately 589K |

<p align="center">
  <img src="./Screenshots/7. Merchant Performance Analysis.jpg" alt="Merchant Performance Analysis" width="100%" />
</p>

---

## 👥 8. Client Activity & Transaction Analysis

Provides detailed client-level transaction summaries, comparing transaction values and frequency through interactive lookup tables and horizontal bar charts.

### Top 5 Clients by Transaction Value

| Rank | Client ID | Total Amount |
|---:|---:|---:|
| 1 | 96 | $2.45M |
| 2 | 1686 | $2.17M |
| 3 | 1340 | $2.04M |
| 4 | 840 | $1.96M |
| 5 | 464 | $1.88M |

<p align="center">
  <img src="./Screenshots/8. Client Activity & Transaction Analysis.jpg" alt="Client Activity & Transaction Analysis" width="100%" />
</p>

---

# 💡 Key Analytical Areas

The project explores several banking and financial analytical dimensions.

| Analytical Area | Business Questions |
|---|---|
| Transaction Behavior | When do customers perform the most transactions? |
| Financial Activity | How do deposits and withdrawals change over time? |
| Customer Demographics | Which age and income groups account for the largest transaction values? |
| Payment Preferences | Which card types, brands, and payment methods are most frequently used? |
| Client Analysis | Which clients have the highest transaction values and activity? |
| Merchant Analysis | Which merchants account for the largest transaction volumes? |
| Geographic Analysis | How is transaction activity distributed across merchant cities? |
| Time Intelligence | How do transaction values change across yearly, quarterly, and monthly periods? |

---

# 🏗️ Data Model Architecture

The Power BI data model incorporates transaction-level records, supporting dimension tables, pre-aggregated analytical tables, and a centralized measures table.

### Data Model Diagram

The following diagram illustrates the Power BI data model, including the fact table, dimension tables, relationships, and supporting analytical tables.

<p align="center">
  <img
    src="./Screenshots/Data Model.png"
    alt="Bank Transaction Analysis Power BI Data Model Architecture"
    width="100%"
  />
</p>

### Data Model Tables

| Table Name | Table Role | Purpose |
|---|---|---|
| `transactions_data` | Fact Table | Core transaction-level records. |
| `cards_data` | Dimension Table | Card types, brands, and card attributes. |
| `users_data` | Dimension Table | Client demographics, including gender, age, and income. |
| `Date` | Date Dimension | Calendar attributes and time intelligence. |
| `city_summary` | Summary Table | Pre-aggregated city-level transaction metrics. |
| `client_summary` | Summary Table | Pre-aggregated client-level transaction metrics. |
| `merchant_summary` | Summary Table | Pre-aggregated merchant-level transaction metrics. |
| `online_summary` | Summary Table | Pre-aggregated online transaction metrics. |
| `_measures` | Measures Table | Centralized DAX calculations. |

### Main Data Model Components

- Transaction Fact Table.
- Customer and Card Dimension Tables.
- Date Dimension Table.
- Pre-aggregated Analytical Tables.
- Centralized DAX Measures Table.

---

# 🧮 DAX Measures & Time Intelligence

The project uses custom DAX measures to calculate transaction values, transaction counts, financial activity, period comparisons, and time-based performance metrics.

### Core DAX Measures

| Measure | Purpose |
|---|---|
| Total Transaction Amount | Calculates the total recorded transaction value. |
| Transaction Count | Counts transaction records. |
| Total Deposits | Calculates total deposit amounts. |
| Total Withdrawals | Calculates total withdrawal amounts. |
| Previous Year Amount | Retrieves the previous year's transaction amount. |
| Previous Quarter Amount | Retrieves the previous quarter's transaction amount. |
| Previous Month Amount | Retrieves the previous month's transaction amount. |
| YoY Growth % | Measures annual transaction growth. |
| QoQ Growth % | Measures quarterly transaction growth. |
| MoM Growth % | Measures monthly transaction growth. |
| YTD Amount | Calculates year-to-date transaction amounts. |
| QTD Amount | Calculates quarter-to-date transaction amounts. |
| MTD Amount | Calculates month-to-date transaction amounts. |
| Top N Clients | Ranks clients by transaction value. |
| Bottom N Clients | Identifies clients with the lowest transaction values. |

### Time Intelligence Framework

| Analysis Granularity | Comparison | Growth Metric | Period-to-Date |
|---|---|---|---|
| Yearly | Year vs. Previous Year | YoY Growth % | YTD |
| Quarterly | Quarter vs. Previous Quarter | QoQ Growth % | QTD |
| Monthly | Month vs. Previous Month | MoM Growth % | MTD |

### DAX Code Examples

**1. Total Transaction Amount**

```dax
total_amount = SUM(fact_transactions_data[amount])
```

**2. Transaction Count**

```dax
total_transaction = COUNT(fact_transactions_data[id])
```

**3. Previous Year Amount**

```dax
PreviousYearTotalAmount =
CALCULATE(
    [total_amount],
    PREVIOUSYEAR('dim_Date'[Date])
)
```

**4. YoY Growth %**

```dax
total_amount_YoY% =
DIVIDE(
    [total_amount] - [PreviousYearTotalAmount],
    [PreviousYearTotalAmount]
)
```

**5. Year-to-Date Amount**

```dax
total_amount_YTD =
IF(
    HASONEVALUE('dim_Date'[Year]) &&
    HASONEVALUE('dim_Date'[DayMonth]),
    TOTALYTD(
        [total_amount],
        'dim_Date'[Date]
    ),
    BLANK()
)
```

---

# 🎨 Dashboard Features & UI/UX

### Centralized Navigation Hub

- Dedicated Banking Analytics Hub.
- Eight interactive navigation cards.
- Custom icons and visual navigation elements.
- Button-driven report page navigation.

### Interactive Reporting

- Year and Month slicers.
- Quarter and Date slicers on relevant pages.
- Cross-visual filtering.
- Interactive tables and rankings.
- Custom report tooltips.
- KPI summary cards.
- Dynamic analytical views.
- Consistent visual themes across report pages.

### Dashboard Design

- Dedicated color theme for each analytical module.
- Consistent layout and visual hierarchy.
- Organized KPI presentation.
- Interactive navigation and filtering.
- Clear separation of analytical topics.

---

# 🛠️ Tools & Technologies

### Business Intelligence & Visualization

- Microsoft Power BI Desktop.
- Interactive Dashboard Development.
- Data Visualization.
- Report Navigation & UX Design.
- Interactive Slicers.
- Cross-Filtering.
- Custom Tooltips.

### Data Modeling

- Fact and Dimension Tables.
- Date Dimension.
- Analytical Summary Tables.
- Data Relationships.
- Centralized Measures Table.

### DAX & Analytics

- Custom DAX Measures.
- Financial Transaction Analysis.
- Time Intelligence.
- YoY, QoQ, and MoM Analysis.
- YTD, QTD, and MTD Calculations.
- Client Ranking Analysis.
- Transaction Frequency Analysis.

---

# ⚠️ Limitations & Assumptions

- The dataset is synthetic and does not represent actual banking customers or financial transactions.
- The analysis covers the historical period from 2010 to 2019.
- Analytical findings demonstrate patterns within the generated dataset and should not be interpreted as actual real-world banking behavior.
- Transaction values represent recorded transaction amounts, not bank revenue or profit.
- Deposits and withdrawals represent transaction activity, not necessarily changes in overall bank profitability.
- Customer and merchant rankings are based on recorded transaction values, not a comprehensive assessment of their business performance.
- Customer retention, lifetime value, and profitability require additional validated data and appropriate analytical definitions.
- Findings should not be used for real-world banking, credit, or financial risk decisions without independent validation.

---

# 🏆 Hackathon Participation & Acknowledgment

Proud to have participated in the **DataDrip Hackathon**, sponsored by [**Qafza | قفزة**](https://www.linkedin.com/company/qafzafortech/).

The experience provided an opportunity to challenge my Power BI and data analytics skills, explore financial transaction data, and transform analytical findings into an interactive reporting solution.

Special thanks to **Qafza** for supporting the event and providing an opportunity to learn, build, and showcase analytical skills.

---

# 🚀 How to Use

1. Clone this repository or download the `.pbix` file.
2. Open the Power BI file using Microsoft Power BI Desktop.
3. Start from the **Banking Analytics Hub**.
4. Select any of the eight navigation cards to access the corresponding analytical module.
5. Use the available Year, Month, Quarter, and Date slicers to explore transaction activity.
6. Interact with charts, tables, and visual elements to investigate customer, merchant, and financial transaction patterns.

---

# 📌 Project Summary

**Bank Transaction Analysis** demonstrates the application of Microsoft Power BI to large-scale synthetic banking transaction data through an interactive, multi-page Business Intelligence reporting solution.

By combining transaction analysis, customer demographics, payment preferences, merchant performance, financial trends, data modeling, and DAX time intelligence, the project provides a structured approach to exploring historical banking activity and supporting data-driven business analysis.

**Project Focus:**

Banking Analytics | Transaction Analysis | Customer Analytics | Financial Analysis | Data Modeling | Data Visualization | Business Intelligence | Power BI | DAX

---

---

## 🏷️ Project Tags

#BankingAnalytics #BankTransactionAnalysis #PowerBI #BusinessIntelligence #DataAnalytics #FinancialAnalytics #CustomerAnalytics #TransactionAnalysis #DataVisualization #DAX #TimeIntelligence #DataModeling #FinancialTransactions #DashboardDevelopment 



**Developed and presented as part of the DataDrip Hackathon, sponsored by Qafza.**
