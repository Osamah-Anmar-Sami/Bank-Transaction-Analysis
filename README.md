# 🏦 Bank Transaction Analysis | Power BI

\<p align="center">   \<img     src="./Screenshots/Dashboard-Cover.jpg"     alt="Bank Transaction Analysis Power BI Dashboard"     width="100%"   /> \</p>

## 📌 About the Project

This project focuses on **Bank Transaction Analysis and Financial Analytics** using Power BI. It explores transaction patterns, customer demographics, payment preferences, merchant performance, and geographic transaction activity through an interactive dashboard.

The project was presented at the **DataDrip Hackathon**, sponsored by **Qafza**, providing an opportunity to apply Power BI skills and transform transactional data into meaningful analytical insights.

The dashboard consists of **9 pages**: one centralized navigation hub and eight analytical modules covering financial performance, time-based analysis, customer behavior, and merchant activity.

> **Dataset Disclaimer:** The dataset used in this project is synthetic. It does not represent real banking transactions, actual customers, or real financial activity. All findings and figures should therefore be interpreted as analysis of simulated data.

## 📊 Project Overview

| Metric                  |           Value |
| ----------------------- | --------------: |
| Total Transactions      |   13.31 Million |
| Total Transaction Value | $571.84 Million |
| Unique Clients          |           1,219 |
| Analysis Period         |       2010–2019 |
| Currency                |             USD |
| Dashboard Pages         |               9 |
| Analytical Modules      |               8 |

## 🔗 Dashboard & Dataset

- **Power BI Dashboard:** [View Interactive Dashboard](https://app.powerbi.com/links/AGVC3F3SWV?ctid=1158e2d5-dc24-41ad-abce-62841076dbde\&pbi_source=linkShare)
- **Dataset Source:** [Financial Transactions Dataset: Analytics – Kaggle](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets)

## 📑 Dashboard Pages

### 0. Banking Analytics Hub

A centralized navigation page that provides access to all analytical modules through interactive navigation cards and custom icons.

### 1. Transactions Overview

Provides a high-level overview of transaction activity, including:

- Total transaction value and transaction count.
- Hourly deposits and withdrawals.
- Transaction distribution by gender and age group.
- Income group analysis.
- Card type and card brand distribution.
- Payment method breakdown.

**Key Insights:**

| Category         | Transaction Value |
| ---------------- | ----------------: |
| Female           |             $293M |
| Male             |             $279M |
| Debit Cards      |             $326M |
| Credit Cards     |             $226M |
| Debit (Prepaid)  |              $20M |
| Mastercard       |             $288M |
| Visa             |             $219M |
| American Express |              $47M |
| Discover         |              $18M |
| Swipe            |             $287M |
| Chip             |             $195M |
| Online           |              $89M |

**Age Group Analysis:**

| Age Group | Transaction Value |
| --------- | ----------------: |
| 45–54     |             $153M |
| 35–44     |             $115M |
| 55–64     |             $111M |

**Income Group Analysis:**

| Income Group | Transaction Value |
| ------------ | ----------------: |
| $20K–$40K    |             $212M |
| $41K–$60K    |             $189M |

### 2. Yearly Transactions Analysis

Analyzes transaction activity across years to identify annual trends and changes.

- Yearly transaction value.
- Yearly transaction count.
- Annual transaction trends.
- Year-over-Year (YoY) comparisons.

### 3. Quarterly Transactions Analysis

Examines quarterly transaction activity and changes throughout the year.

- Quarterly transaction value.
- Quarterly transaction count.
- Quarter-over-Quarter (QoQ) comparisons.
- Quarterly performance trends.

### 4. Monthly Transactions Analysis

Provides a monthly view of transaction activity and monthly performance patterns.

- Monthly transaction value.
- Monthly transaction count.
- Month-over-Month (MoM) comparisons.
- Monthly transaction trends.

### 5. Top & Bottom Clients by Transaction Value

Identifies clients with the highest and lowest recorded transaction values.

- Top-performing clients by transaction value.
- Bottom-performing clients by transaction value.
- Client transaction ranking.
- Comparison of client transaction activity.

**Top Clients:**

| Client ID | Transaction Value |
| --------- | ----------------: |
| 96        |            $2.45M |
| 1686      |            $2.17M |
| 1340      |            $2.04M |
| 840       |            $1.96M |
| 464       |            $1.88M |

**Additional Findings:**

- Highest transaction value: Client 96 — $2.45M.
- Lowest transaction value: Client 1289 — $26.61K.

### 6. Merchant City Transaction Analysis

Analyzes transaction activity across merchant cities to understand geographic distribution.

- Transaction value by merchant city.
- Transaction count by merchant city.
- Geographic comparison of merchant activity.
- Identification of cities with the highest transaction activity.

**Top Merchant Cities:**

| Merchant City | Transaction Value | Transactions |
| ------------- | ----------------: | -----------: |
| Houston       |            $6.62M |       146.9K |
| Miami         |            $3.55M |        87.4K |
| Louisville    |            $3.20M |        66.1K |
| San Francisco |            $3.18M |        47.5K |
| Atlanta       |            $3.13M |        54.3K |

### 7. Merchant Transaction Analysis

Examines transaction activity by merchant to identify merchants with the highest recorded transaction values and volumes.

- Transaction value by merchant.
- Transaction count by merchant.
- Merchant ranking.
- Comparison of merchant activity.

**Key Finding:**

- Top merchant: Merchant ID 27092.
- Recorded transaction value: approximately $53M.
- Transaction count: approximately 589K.

### 8. Client Transaction Analysis

Provides a more detailed view of client-level transaction activity.

- Transaction value by client.
- Transaction count by client.
- Client-level transaction comparisons.
- Interactive client analysis.

## 🎯 Analytical Scope

The project covers the following analytical areas:

| Analytical Area               | Description                                                 |
| ----------------------------- | ----------------------------------------------------------- |
| Transaction Analysis          | Overall transaction value, count, and activity patterns.    |
| Deposit & Withdrawal Analysis | Analysis of deposit and withdrawal activity.                |
| Customer Demographics         | Transaction distribution by gender, age, and income.        |
| Card & Payment Analysis       | Comparison of card types, card brands, and payment methods. |
| Financial Time Intelligence   | Yearly, quarterly, and monthly transaction trends.          |
| Client Analysis               | Client rankings and transaction behavior.                   |
| Merchant Analysis             | Merchant transaction value and volume.                      |
| Geographic Analysis           | Transaction distribution across merchant cities.            |

## 🗂️ Data Model

The Power BI model uses fact, dimension, summary, and measures tables.

| Table Name          | Table Type      | Purpose                                             |
| ------------------- | --------------- | --------------------------------------------------- |
| `transactions_data` | Fact Table      | Stores transaction-level records.                   |
| `cards_data`        | Dimension Table | Contains card-related information.                  |
| `users_data`        | Dimension Table | Contains client-related information.                |
| `Date`              | Date Dimension  | Supports time-based analysis and time intelligence. |
| `city_summary`      | Summary Table   | Summarizes transaction activity by city.            |
| `client_summary`    | Summary Table   | Summarizes transaction activity by client.          |
| `merchant_summary`  | Summary Table   | Summarizes transaction activity by merchant.        |
| `online_summary`    | Summary Table   | Supports online transaction analysis.               |
| `_measures`         | Measures Table  | Organizes DAX measures.                             |

## 🧮 DAX & Time Intelligence

DAX was used to create measures and calculations for financial and transactional analysis.

**Core Measures:**

- Total Transaction Amount
- Transaction Count
- Total Deposits
- Total Withdrawals

**Time Intelligence:**

- Year-over-Year (YoY) Growth
- Quarter-over-Quarter (QoQ) Growth
- Month-over-Month (MoM) Growth
- Year-to-Date (YTD)
- Quarter-to-Date (QTD)
- Month-to-Date (MTD)
- Previous Period Comparisons

**Ranking & Analysis:**

- Top N Clients
- Bottom N Clients
- Client Ranking
- Merchant Ranking
- City Ranking

## ⚙️ Dashboard Features & Interactivity

The dashboard includes interactive features designed to improve navigation and data exploration.

- Centralized navigation hub.
- Eight navigation cards with custom icons.
- Button-driven page navigation.
- Year and Month slicers.
- Quarter and Date slicers.
- Interactive charts and tables.
- Cross-filtering between visuals.
- Custom report tooltips.
- KPI cards.
- Interactive client and merchant rankings.

## 🛠️ Tools & Technologies

| Tool             | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| Power BI Desktop | Dashboard development and data visualization.            |
| Power Query      | Data transformation within Power BI.                     |
| DAX              | Measures, calculations, rankings, and time intelligence. |
| Data Modeling    | Fact, dimension, and summary table organization.         |
| Kaggle           | Dataset source.                                          |

## 📁 Dataset Structure

The original dataset includes the following files:

- `transactions_data.csv`
- `cards_data.csv`
- `users_data.csv`
- `mcc_codes.json`
- `train_fraud_labels.json`

The dataset is provided by ComputingVictor on Kaggle.

## 📂 Repository Structure

```text
Bank-Transaction-Analysis/
│
├── README.md
│
├── Screenshots/
│   ├── Dashboard-Cover.jpg
│   ├── 0. Banking Analytics Hub.jpg
│   ├── 1. Transactions Overview.jpg
│   ├── 2. Yearly Transactions Analysis.jpg
│   ├── 3. Quarterly Transactions Analysis.jpg
│   ├── 4. Monthly Transactions Analysis.jpg
│   ├── 5. Top & Bottom Clients by Transaction Value.jpg
│   ├── 6. Merchant City Transaction Analysis.jpg
│   ├── 7. Merchant Transaction Analysis.jpg
│   └── 8. Client Transaction Analysis.jpg
│
└── Bank-Transaction-Analysis.pbix
```

## 🏆 Hackathon Participation

This project was presented at the **DataDrip Hackathon**, sponsored by [Qafza](https://www.linkedin.com/company/qafzafortech/).

The experience provided an opportunity to challenge my analytical skills, develop an interactive Power BI dashboard, and communicate insights through data visualization.

## ⚠️ Limitations & Disclaimer

- The dataset is synthetic and does not represent real banking activity.
- Transaction values and customer information are simulated.
- The findings describe patterns within the provided dataset only.
- The results should not be interpreted as evidence of actual customer behavior or real financial performance.


**Data Analytics Portfolio Project**

