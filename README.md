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

**Bank Transaction Analysis** is an interactive Business Intelligence project developed using **Microsoft Power BI**, exploring **13.31 million** financial transactions with a total recorded transaction value of **$571.84 million**, covering **2,000 total clients** (**1,219 active** and **781 inactive**) over the period **2010–2019**.

The project was developed and presented as part of my participation in the **DataDrip Hackathon**, sponsored by [**Qafza | قفزة**](https://www.linkedin.com/company/qafzafortech/). This experience provided an opportunity to challenge my analytical and visualization skills, transform large-scale transactional data into meaningful insights, and develop an interactive banking analytics solution.

The report features a multi-tiered **Banking Analytics Hub** branching into two dedicated sub-hubs (**Transaction And Merchant Analytics** and **Client Analytics**) with **11 analytical modules** covering transaction behavior, customer demographics, card and payment preferences, time-series trends, RFM client segmentation, cohort retention analysis, geographic performance, and merchant/client lookups.

🔗 [**View Live Interactive Power BI Dashboard**](https://app.powerbi.com/links/QY9mLzJ1ML?ctid=1158e2d5-dc24-41ad-abce-62841076dbde&pbi_source=linkShare)

🔗 [**Original Dataset – Kaggle**](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets)

---

## 🎯 Project Objectives

1. Analyze historical banking transaction activity across multiple years.
2. Understand customer demographics, credit profiles (FICO scores), and transaction behavior.
3. Evaluate card usage, number of credit cards per client, and payment method preferences.
4. Compare deposits and withdrawals across hourly, yearly, quarterly, and monthly cycles.
5. Examine yearly, quarterly, and monthly transaction growth trends (YoY, QoQ, MoM).
6. Segment clients using RFM (Recency, Frequency, Monetary) metrics and behavioral patterns.
7. Measure client retention over time using monthly, quarterly, and yearly cohort analysis.
8. Identify clients with the highest and lowest transaction values.
9. Analyze transaction distribution across merchant cities and individual merchants.
10. Deliver an organized, hierarchical Power BI navigation and reporting experience.

---

## 📊 Key Metrics at a Glance

| Metric | Value |
|---|---:|
| Total Transaction Amount | $571.84M |
| Total Transactions | 13.31M |
| Average Amount Per Transaction | $42.98 |
| Total Clients | 2,000 |
| Active Clients | 1,219 |
| Inactive Clients | 781 |
| Average Transactions Per Client | 10.92K |
| Analysis Period | 2010–2019 |
| Report Pages | 14 (3 Hubs + 11 Modules) |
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
| Total Clients / Active Clients | 2,000 / 1,219 |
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
- Customer demographic, credit card count, and FICO score attributes.
- Debit and credit card information.
- Merchant, geographic, and payment method attributes.

### Data Authenticity Disclaimer

The original dataset contains synthetic records and does not represent actual banking transactions or real customer financial activity.

It is used in this project for educational purposes, analytical exploration, and demonstrating Business Intelligence and Power BI reporting capabilities.

---

## 🗺️ Dashboard Navigation Quick Reference

The report consists of **1 main hub**, **2 domain sub-hubs**, and **11 dedicated analytical modules**.

| Page # | Module Name | Section / Hub | Theme | Primary Focus |
|---|---|---|---|---|
| **0** | **Banking Analytics Hub** | Main Hub | Clean Light | Top-level entry point linking to Client Analytics and Transaction & Merchant Analytics. |
| **0.1** | **Transaction And Merchant Analytics** | Sub-Hub | Clean Light | Navigation hub for 6 transaction, trend, geographic, and merchant modules. |
| **0.2** | **Client Analytics** | Sub-Hub | Clean Light | Navigation hub for 5 client overview, segmentation, cohort, and ranking modules. |
| **1** | **Transaction Performance Overview** | Transaction & Merchant | Forest Green | 24-hour deposit and withdrawal cycles, demographics, card and payment breakdowns. |
| **2** | **Annual Transaction Trends** | Transaction & Merchant | Burnt Terracotta | Annual deposits vs. withdrawals, YoY Growth %, and YTD. |
| **3** | **Quarterly Transaction Trends** | Transaction & Merchant | Ochre Gold | Quarterly transaction trends, QoQ Growth %, and QTD. |
| **4** | **Monthly Transaction Trends** | Transaction & Merchant | Charcoal Slate | Monthly transaction trends, MoM Growth %, and MTD. |
| **5** | **Client Transaction Rankings** | Client Analytics | Navy & Cyan | Ranking the 10 highest-value and 10 lowest-value clients. |
| **6** | **Client Segmentation And Behavioral Performance** | Client Analytics | Olive Sage | RFM KPIs, client segments (VIP/Loyal/Potential/New/At Risk), FICO scores, day type & time of day. |
| **7** | **Geographic Transaction Analysis** | Transaction & Merchant | Petrol Teal | Geographic transaction amounts and counts across merchant cities. |
| **8** | **Merchant Performance Analysis** | Transaction & Merchant | Slate Indigo | Merchant-level transaction rankings, counts, and lookup tables. |
| **9** | **Client Activity & Transaction Analysis** | Client Analytics | Deep Maroon | Individual client transaction summaries, values, and frequency. |
| **10** | **Clients Overview** | Client Analytics | Plum Charcoal | Total/active/inactive clients, gender, age, income, credit card count, and FICO distribution. |
| **11** | **Cohort Analysis** | Client Analytics | Slate Green | Client cohort sizes (2010–2017) and monthly, quarterly, and yearly retention rates. |

---

# 🖼️ Report Walkthrough & Previews

## 🏠 0. Banking Analytics Hub

Top-level landing page dividing the report into two focused domains: **Client Analytics** and **Transaction And Merchant Analytics**.

<p align="center">
  <img src="./Screenshots/0. Banking Analytics Hub.jpg" alt="Banking Analytics Hub" width="100%" />
</p>

### 0.1 Transaction And Merchant Analytics Hub

Provides direct navigation to **Transaction Performance Overview**, **Annual**, **Quarterly**, and **Monthly Transaction Trends**, **Merchant Performance Analysis**, and **Geographic Transaction Analysis**.

<p align="center">
  <img src="./Screenshots/0.1 Transaction And Merchant Analytics Hub.jpg" alt="Transaction And Merchant Analytics Hub" width="100%" />
</p>

### 0.2 Client Analytics Hub

Provides direct navigation to **Clients Overview**, **Client Segmentation And Behavioral Performance**, **Client Activity And Transaction Analysis**, **Cohort Analysis**, and **Client Transaction Rankings**.

<p align="center">
  <img src="./Screenshots/0.2 Client Analytics Hub.jpg" alt="Client Analytics Hub" width="100%" />
</p>

---

## 📈 1. Transaction Performance Overview

Provides an overview of transaction behavior, financial activity, customer demographics, and payment preferences.

### Core KPIs

- Total Transaction Amount: **$571.84M**
- Average Amount Per Transaction: **$42.98**
- Total Transactions: **13.31M**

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
| Payment Method | Swipe Transaction | $287M |
| Payment Method | Chip Transaction | $195M |
| Payment Method | Online Transaction | $89M |

<p align="center">
  <img src="./Screenshots/1. Transaction Performance Overview.jpg" alt="Transaction Performance Overview" width="100%" />
</p>

---

## 📅 2. Annual Transaction Trends

Evaluates annual transaction trends and compares deposits and withdrawals from 2010 to 2019 (deposits peaking at **1.33M** in 2017–2018 vs. **1.10M** in 2019).

### Key Metrics

- Total Transaction Amount (`$571.84M`).
- Previous Year Total Amount.
- Year-over-Year (YoY) Growth %.
- Year-to-Date (YTD) Amount.

<p align="center">
  <img src="./Screenshots/2. Annual Transaction Trends.jpg" alt="Annual Transaction Trends" width="100%" />
</p>

---

## 🗓️ 3. Quarterly Transaction Trends

Examines quarterly deposit and withdrawal volumes across Q1–Q4 (Q1: **3.15M** / **163K**, Q2: **3.20M** / **168K**, Q3: **3.25M** / **171K**, Q4: **3.03M** / **158K**).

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

## 🎯 6. Client Segmentation And Behavioral Performance

Applies RFM-style segmentation and behavioral breakdowns across the client base.

### Core RFM KPIs

- Average of Recency: **14**
- Average of Frequency: **11K**
- Average of Monetary: **$469K**

### Client Segments

| Segment | Clients (%) | Transactions | Total Amount |
|---|---:|---:|---:|
| VIP | 341 (28%) | 5.8M | $273M |
| Loyal | 244 (20%) | 2.7M | $117M |
| Potential | 245 (20%) | 2.3M | $88M |
| New | 279 (23%) | 1.7M | $63M |
| At Risk | 110 (9%) | 0.7M | $31M |

### Behavioral Breakdowns

- **By Day Type:** Weekday **$408M** vs. Weekend **$164M**.
- **By Time Of Day:** Evening **$344M** vs. Morning **$228M**.
- **FICO Score Distribution:** Stacked percentage breakdown (High, Medium, Low) per segment.

<p align="center">
  <img src="./Screenshots/6. Client Segmentation And Behavioral Performance.jpg" alt="Client Segmentation And Behavioral Performance" width="100%" />
</p>

---

## 📍 7. Geographic Transaction Analysis

Analyzes transaction amounts and transaction counts across merchant cities using interactive lookup tables and comparative bar charts.

| Merchant City | Total Amount | Transactions |
|---|---:|---:|
| Houston | $6.62M | 146.9K |
| Miami | $3.55M | 87.4K |
| Louisville | $3.20M | 66.1K |
| San Francisco | $3.18M | 47.5K |
| Atlanta | $3.13M | 54.3K |

Additional cities include Memphis, Las Vegas, Los Angeles, Minneapolis, Oakland, Orlando, Brooklyn, Dallas, and others.

<p align="center">
  <img src="./Screenshots/7. Geographic Transaction Analysis.jpg" alt="Geographic Transaction Analysis" width="100%" />
</p>

---

## 🏪 8. Merchant Performance Analysis

Provides detailed merchant-level transaction analysis, including performance rankings, transaction volumes, transaction counts, horizontal bar charts, and interactive lookup tables.

### Key Metrics

| Metric | Value |
|---|---:|
| Top Merchant ID | 27092 |
| Total Transaction Amount | Approximately $53M |
| Number of Transactions | Approximately 589K |

<p align="center">
  <img src="./Screenshots/8. Merchant Performance Analysis.jpg" alt="Merchant Performance Analysis" width="100%" />
</p>

---

## 👥 9. Client Activity & Transaction Analysis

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
  <img src="./Screenshots/9. Client Activity & Transaction Analysis.jpg" alt="Client Activity & Transaction Analysis" width="100%" />
</p>

---

## 👤 10. Clients Overview

Summarizes the full client base across demographics, credit card ownership, income brackets, and FICO score tiers.

### Core KPIs

- Total Clients: **2,000**
- Active Clients: **1,219**
- Inactive Clients: **781**
- Average Transactions Per Client: **10.92K**

### Highlights

- **Gender:** Male **1.02K (50.8%)** vs. Female **0.98K (49.2%)**.
- **Top Age Groups:** 45–54 (**385**), 25–34 (**359**), 35–44 (**349**).
- **Top Credit Card Counts:** 3 cards (**449**), 1 card (**416**), 2 cards (**388**), 4 cards (**376**).
- **Income Brackets:** $20K–$40K (**892**), $41K–$60K (**653**), $61K–$80K (**206**).
- **FICO Score Tiers:** Medium (**1,279**), High (**640**), Low (**81**).

<p align="center">
  <img src="./Screenshots/10. Clients Overview.jpg" alt="Clients Overview" width="100%" />
</p>

---

## 🔄 11. Cohort Analysis

Tracks client acquisition cohorts by year of first purchase (2010–2017) alongside monthly, quarterly, and yearly customer retention rate (%) heatmaps.

### Key Highlights

- Largest acquisition cohort: **2010** with **1,137 clients** (including **1,083** in January 2010), followed by 2011 (**30**), 2012 (**15**), and 2013 (**12**).
- Interactive filters for **Customer Segment**, **Age Group**, and **Gender**.

<p align="center">
  <img src="./Screenshots/11. Cohort Analysis.jpg" alt="Cohort Analysis" width="100%" />
</p>

---

# 💡 Key Analytical Areas

The project explores several banking and financial analytical dimensions.

| Analytical Area | Business Questions |
|---|---|
| Transaction Behavior | When do customers perform the most transactions (hour, day type, time of day)? |
| Financial Activity | How do deposits and withdrawals change over time? |
| Customer Demographics & Credit | Which age, income, and FICO score groups dominate the client base? |
| Client Segmentation (RFM) | Which client segments drive the highest volume and monetary value? |
| Retention & Cohorts | How strongly do monthly, quarterly, and yearly cohorts retain over time? |
| Payment Preferences | Which card types, brands, and payment methods are most frequently used? |
| Merchant & Geographic Analysis | Which merchants and cities account for the largest transaction volumes? |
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
| `users_data` | Dimension Table | Client demographics, including gender, age, income, and FICO score. |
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

- Dedicated Banking Analytics Hub with two domain sub-hubs.
- Interactive navigation cards across 14 report pages.
- Custom icons and back-button navigation.

### Interactive Reporting

- Year, Quarter, Month, and Date slicers on relevant pages.
- Segment, Age Group, and Gender filters on Cohort Analysis.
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
- RFM Client Segmentation & Cohort Retention.
- Time Intelligence.
- YoY, QoQ, and MoM Analysis.
- YTD, QTD, and MTD Calculations.
- Client & Merchant Ranking Analysis.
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
2. Extract `Bank_Transaction_Analysis_Screenshots.zip` into the repository root so the `Screenshots/` folder is in place (and keep `Dashboard-Cover.jpg` and `Data Model.png` inside `Screenshots/`).
3. Open the Power BI file using Microsoft Power BI Desktop.
4. Start from the **Banking Analytics Hub** and enter either **Client Analytics** or **Transaction And Merchant Analytics**.
5. Use the available Year, Month, Quarter, Date, Segment, Age Group, and Gender slicers to explore transaction activity.
6. Interact with charts, tables, and visual elements to investigate customer, merchant, and financial transaction patterns.

---

# 📌 Project Summary

**Bank Transaction Analysis** demonstrates the application of Microsoft Power BI to large-scale synthetic banking transaction data through an interactive, multi-page Business Intelligence reporting solution.

By combining transaction analysis, customer demographics, RFM segmentation, cohort retention, payment preferences, merchant performance, financial trends, data modeling, and DAX time intelligence, the project provides a structured approach to exploring historical banking activity and supporting data-driven business analysis.

**Project Focus:**

Banking Analytics | Transaction Analysis | Customer Analytics | RFM Segmentation | Cohort Analysis | Financial Analysis | Data Modeling | Data Visualization | Business Intelligence | Power BI | DAX

---

---

## 🏷️ Project Tags

#BankingAnalytics #BankTransactionAnalysis #PowerBI #BusinessIntelligence #DataAnalytics #FinancialAnalytics #CustomerAnalytics #CohortAnalysis #RFMSegmentation #TransactionAnalysis #DataVisualization #DAX #TimeIntelligence #DataModeling #FinancialTransactions #DashboardDevelopment

**Developed and presented as part of the DataDrip Hackathon, sponsored by Qafza.**
