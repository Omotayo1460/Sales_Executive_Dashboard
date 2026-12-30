# Cafe Sales Executive Dashboard (Looker Studio)

## Executive Overview
This interactive dashboard translates cleaned sales transaction data into executive-level business intelligence using Looker Studio. Designed for cafe operational leads and decision-makers, it provides visibility into overall revenue performance, product demand, payment channel preferences, and core sales metrics across the 2023 reporting period.

> **Data Cleaning Note:** 460 rows (4.6%) with missing transaction dates were excluded from analysis (revised from 10,000 raw orders / $88,952 to 9,540 dated orders / $84,787).

---

## Live Dashboard: Click link below to view
🔗 **[Sales Executive Live Dashboard](https://datastudio.google.com/s/p9mWXOCa5us)**

---

## Executive Key Performance Indicators (KPIs)
Based on the validated dated transactions in the dashboard:
- **Total Revenue**: **$84,787.00** across filtered transactions.
- **Total Orders**: **9,540** completed transactions.
- **Total Quantity Sold**: **28,721** individual items.
- **Average Order Value (AOV)**: **$8.89** per transaction.
- **Top Fulfilling Channel**: **In-Store** dining generated the highest overall volume compared to takeaway orders.

---

## Key Dashboard Sections & Business Findings

### 1. Monthly Revenue Performance Over Time
- **Trend Analysis**: Review the updated monthly line chart after excluding undated rows (`[check: confirm monthly range/averages against updated export]`).
- **Peak Months**: `[check: re-verify June/October peaks and February/July dips after filtering out the 460 undated rows]`.

### 2. Top Products by Revenue
- **Primary Revenue Driver**: **Salad** remains at the top of the revenue bar chart (`[check: confirm exact revenue figure against updated Looker Studio view]`).
- **Food vs. Beverage Insights**: High-value food items (**Salad**, **Sandwich**, **Smoothie**) lead overall revenue contribution, while core beverages (**Coffee**, **Tea**, **Juice**) support order volume at lower price points.
- **Product Ranking**: `[check: confirm order still matches after excluding undated rows]`
  1. Salad
  2. Sandwich
  3. Smoothie
  4. Juice
  5. Cake
  6. Coffee
  7. Tea
  8. Unknown Items
  9. Cookie

### 3. Customer Payment Preferences
- `[check: confirm donut chart percentages after excluding undated rows; previous raw-data snapshot showed Others 31.2%, Credit Card 23.0%, Digital Wallet 22.9%, Cash 22.9%]`
- **Takeaway**: Multi-channel POS support remains important across card, digital wallet, cash, and secondary payment options.

---

## Project Structure
```text
cafe-sales-lookerstudio-dashboard/
├── dashboard/
│   └── dashboard_screenshot.png    # High-resolution executive dashboard export
├── data/
│   └── cleaned_cafe_sales.csv      # Cleaned backend dataset
└── README.md                       # Comprehensive documentation & analytical findings
