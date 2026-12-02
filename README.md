# Bank Transaction & Financial Behavior Analytics (Power BI)

An end-to-end interactive **Power BI** reporting suite analyzing **13.31 million bank transactions** totaling **$571.84M** across **1,219 unique clients** (2010–2019). Designed with a centralized **Home Page** navigation hub and color-coded analytical modules, the dashboard delivers executive visibility into customer demographics, card usage, time-series cash flows (yearly, quarterly, and monthly), merchant performance, and geographic revenue distribution.

---

## 📊 Key Metrics at a Glance
- **Total Transaction Volume:** $571.84M
- **Total Transactions:** 13.31M
- **Active Clients:** 1,219
- **Timeframe:** 2010 – 2019 (Interactive Year & Month filtering)
- **Report Structure:** 9 Interactive Pages (1 Landing Navigation Hub + 8 Analytical Views)

---

## 🗂️ Dashboard Architecture (9 Report Pages)

### 🏠 0. Home Page (Navigation Hub)
- Central landing page featuring a clean 3×3 card navigation grid with custom icons, descriptive subtitles, and interactive page-navigation actions for one-click access to every analytical module (plus a reserved placeholder for future expansion).

### 📈 1. Analysis Bank Transaction (Executive Overview)
- **Hourly Cash Flow:** Area charts tracking **Hourly Deposits** (peaking around 1.0M) and **Hourly Withdrawals** across the 24-hour cycle.
- **Demographic Breakdown:** Total transaction amount segmented by **Gender** (Female: $293M, Male: $279M), **Age Group** (led by 45–54 at $153M, followed by 35–44 at $115M and 55–64 at $111M), and **Income Tier** (led by $20,000–$40,000 at $212M and $40,000–$60,000 at $189M).
- **Card & Payment Insights:** Spend distribution by **Card Type** (Debit: $326M, Credit: $226M, Prepaid: $20M), **Card Brand** (Mastercard: $288M, Visa: $219M, Amex: $47M, Discover: $18M), and **Payment Method** (Swipe: 287M, Chip: 195M, Online: 89M).

### 📅 2. Yearly Analysis
- **Yearly Deposits vs. Withdrawals:** Multi-year comparison from 2010 to 2019 showing annual deposit and withdrawal volumes.
- **Yearly Transaction Amount & YoY Growth:** Area and trend charts tracking long-term revenue progression (peaking around $60M between 2015–2018) and **Year-Over-Year Growth %** fluctuations.

### 🗓️ 3. Quarterly Analysis
- **Quarterly Deposits vs. Withdrawals:** Seasonal comparison across Quarters 1 through 4 (highlighting Q3 peak volume at 3.25M).
- **Quarterly Transaction Amount & QoQ Growth:** Time-series tracking of seasonal cash flows and **Quarter-Over-Quarter Growth %** stability.

### 📆 4. Monthly Analysis
- **Monthly Deposits vs. Withdrawals:** Granular 12-month breakdown from January to December (with August peaking at 1.10M).
- **Monthly Transaction Amount & MoM Growth:** Month-by-month performance tracking and **Month-Over-Month Growth %** trends.

### 🏆 5. Top And Bottom Clients
- Dual-section visual ranking comparing the **Top 10 Highest-Spending Clients** (led by Client ID `96` at $2.45M, `1686` at $2.17M, and `1340` at $2.04M) against the **Bottom 10 Clients** (e.g., Client ID `1151` at $70K down to `1289` at $27K) using paired tables and bar charts.

### 📍 6. Merchant City Summarize
- Geographic performance breakdown comparing **Total Amount** and **Number of Transactions** across merchant cities—highlighting top-performing hubs such as **Houston ($6.62M / 146.9K transactions)**, **Miami ($3.55M / 87.4K transactions)**, and **Louisville ($3.20M / 66.0K transactions)**—complete with custom hover tooltips.

### 🏪 7. Merchant Summarize
- Granular vendor-level lookup matrix and comparative bar chart displaying **Total Amount** and **Number of Transactions** per `Merchant ID` (led by Merchant ID `27092` at $53M) to identify high-revenue and high-frequency partners.

### 👥 8. Client Summarize
- Complete customer-level matrix and ranked bar chart displaying **Total Amount** and **Number of Transactions** per `Client ID` for detailed individual account auditing.

---

## 🎨 UI/UX Design Highlights
- **Centralized Navigation:** Dedicated **Home Page** (`Page 1 of 9`) with interactive buttons and hover tooltips guiding users directly to each report section.
- **Color-Coded Page Themes:** Each analytical page uses a distinct, cohesive color palette (Forest Green, Terracotta, Ochre Gold, Charcoal Slate, Navy/Cyan, Petrol Teal, Slate Indigo, and Maroon) to visually separate analytical domains.

---

## 🛠️ Tools & Techniques Used
- **Power BI Desktop:** Star-schema data modeling (`transactions_data`, `users_data`, `cards_data`, `Date`, and summary tables), interactive cross-filtering, custom tooltips, and button-driven page navigation.
- **DAX:** Custom `_measures` for total transaction volume, transaction counts, deposits, withdrawals, period-over-period growth rates (YoY, QoQ, MoM), and top/bottom client rankings.

---

## 🚀 How to Use
1. Clone this repository or download the `.pbix` file (tracked via **Git LFS**).
2. Open the file in **Power BI Desktop**.
3. Start on the **Home Page** and click any module card to jump directly to that report view, or use the **Year** and **Month** slicers on the analytical pages to filter results dynamically.
