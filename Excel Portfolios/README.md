# Excel for Data Analytics – Project Portfolio

**Programme:** HerTech Pathway Programme – Learnly Africa, Excel for Data Analytics

**Analyst:** Patrick Odhiambo | [LinkedIn](https://www.linkedin.com/in/patdevops/)

**Tools:** Microsoft Excel (Power Query, Excel Tables, PivotTables, Power Pivot, charts, lookup and conditional functions)

---

## About this repository

This repository holds three hands-on Excel projects. Together they cover the full analytics workflow, from cleaning raw data to giving a client recommendations:

1. **Clean**: turn a messy point-of-sale export into a dataset the business can trust.
2. **Analyse**: measure sales performance, find trends and recommend actions.
3. **Segment and retain**: build customer-level metrics, group customers with clear rules and find out who is churning and why.

Projects 1 and 2 use the same client and dataset. The clean file produced in Project 1 is the input for Project 2. Project 3 uses a new client and a business question about customers rather than sales.

All businesses, people and data are fictional.

---

## Projects at a glance

| # | Project | Client | Business question | Main Excel skills |
| :-: | :---- | :---- | :---- | :---- |
| 1 | [Sales Data Cleaning and Preparation](./P1_SokoFresh_Cleaning/) | Soko Fresh Mini-Marts | *Can the owner trust this data, and what did it take to make it reliable?* | Power Query, text and date functions, PivotTables for profiling |
| 2 | [Sales Performance Analysis](./P2_SokoFresh_Analysis/) | Soko Fresh Mini-Marts | *Which shops, products and staff drive sales, how did the year move, and what should the owner do?* | PivotTables, Power Pivot, SUMIFS, RANK, charts with insight titles |
| 3 | [Customer Segmentation and Retention](./P3_KitengeKollective_Retention/) | Kitenge Kollective | *Who are we losing, why, and who should we fight to keep?* | COUNTIF/SUMIF/MAXIFS, nested IF, assumption-driven formulas, churn analysis |

---

## Project 1 – Sales Data Cleaning and Preparation

**Client:** Soko Fresh Mini-Marts, six mini-marts in Western Kenya (Kisumu, Yala, Siaya, Bondo, Busia, Kakamega).

**Problem:** The owner exported a full year of 2025 sales from the POS system. The file contained duplicates, typing errors, inconsistent names, numbers stored as text and missing values.

**What I did**
- Kept the original `Raw_Export` sheet untouched and did all the work on a copy.
- Profiled every column for blanks, spelling variants, text-as-number and unusual values.
- Removed duplicates and TEST/VOID transactions.
- Standardised branch, category and product names (trim, clean, capitalise, replace values in Power Query).
- Converted dates to real Excel dates in Kenyan format (dd/mm/yyyy) using *Using Locale*.
- Stripped "KES" from prices stored as text and recalculated `LineTotal = Quantity × UnitPrice`.
- Logged every issue and fix in an `Issues_Log` sheet.

**Results**

| Check | Before | After |
| :---- | :---: | :---: |
| Rows | 6,354 | 6,201 |
| Distinct branches | 8 | 6 |
| Distinct products | 54 | 46 |
| Total revenue (KES) | 2,833,375 | 2,735,395 |

The raw file overstated revenue by about **KES 98,000 (≈3.6%)**, mainly because of duplicates and invalid entries.

📁 [Full project README](./P1_SokoFresh_Cleaning/Pat_P1_SokoFresh_Cleanining_updated.md)

---

## Project 2 – Sales Performance Analysis

**Client:** Soko Fresh Mini-Marts (continues from Project 1).

**Problem:** With clean data in hand, the owner wanted to know which branches, products and staff drive sales, how the year moved and what to do next.

**What I did**
- Loaded the clean data (6,201 rows) as an Excel Table with helper columns for Month and Half (H1/H2).
- Calculated headline KPIs: total revenue, units sold, distinct orders and average order value (AOV).
- Compared branch performance and growth or decline between H1 and H2.
- Tracked monthly revenue trends.
- Ranked categories and products by revenue.
- Compared salespeople fairly, within their own branch.
- Analysed payment methods (M-Pesa, Cash, Card).
- Wrote five findings and three recommendations, each tied to a number from the workbook.

**Note:** The data has selling prices only, so this analysis covers **revenue, not profit**.

📁 [Full project README](https://github.com/patty6339/Data-Analysis/blob/main/Excel%20Portfolios/P1_SokoFresh_Cleaning/Pat_P1_SokoFresh_Cleanining_updated.md)

---

## Project 3 – Customer Segmentation and Retention

**Client:** Kitenge Kollective, an online African-print fashion shop that sells through Instagram, WhatsApp, TikTok and its website.

**Problem:** Sales have stalled and many customers buy once and never return. The founder asked who the shop is losing, why, and who is worth fighting to keep.

**Data:** 2,450 customers and 5,657 orders (January 2024 – December 2025), linked by CustomerID.

**What I did**
- Kept the analysis date (31 Dec 2025) and all segment thresholds on an `Assumptions` sheet, so every formula reads from one place.
- Built customer-level metrics from order history: orders, total spend, last order date, days since last order, late deliveries (over 5 days) and returns.
- Classified customers as One-time or Repeat and segmented them with written rules:

| Segment | Rule |
| :---- | :---- |
| Champion | 4+ orders AND last order within 180 days |
| Loyal | 2–3 orders AND last order within 180 days |
| At Risk | 2+ orders BUT last order more than 180 days ago |
| New/One-time recent | 1 order, within 180 days |
| One-time lapsed | 1 order, more than 180 days ago |

- Compared churn rates across customer type, segment, delivery experience, channel, county and age group.
- Recommended retention actions, each with a target segment, evidence and a success measure.

**Why 180 days?** Customers who ordered in the last 90 days churn at 11%. At 91–180 days the rate is 44%, and beyond a year it is 56%. The 180-day cut-off separates customers who are still active from those drifting away.

📁 [Full project README](./P3_KitengeKollective_Retention/README.md)

---

## Repository structure

```
Excel-Data-Analytics-Portfolio/
│
├── README.md                                   ← you are here
│
├── P1_SokoFresh_Cleaning/
│   ├── README.md
│   ├── P1_[YourName]_Cleaning.xlsx             (Raw_Export, Clean_Data, Issues_Log, Summary)
│   ├── P1_[YourName]_DataQuality_Summary.pdf
│   └── screenshots/
│
├── P2_SokoFresh_Analysis/
│   ├── README.md
│   ├── P2_[YourName]_Analysis.xlsx             (Sales, KPIs, PivotTables, Charts, Findings)
│   ├── P2_[YourName]_Findings_Summary.pdf
│   └── screenshots/
│
└── P3_KitengeKollective_Retention/
    ├── README.md
    ├── P3_[YourName]_Retention.xlsx            (Assumptions, Customers, Orders, Segments, Churn_Analysis)
    ├── P3_[YourName]_Retention_Report.pdf
    └── screenshots/
```

---

## Skills demonstrated across the portfolio

| Skill area | P1 | P2 | P3 |
| :---- | :-: | :-: | :-: |
| Data profiling and quality checks | ✅ | | |
| Power Query transformations | ✅ | | |
| Text, date and number standardisation | ✅ | | |
| Documenting data issues for a non-technical audience | ✅ | | |
| Excel Tables and helper columns | | ✅ | ✅ |
| KPI calculation (distinct counts, AOV) | | ✅ | ✅ |
| PivotTables, PivotCharts and Power Pivot | ✅ | ✅ | ✅ |
| SUMIFS, COUNTIF, MAXIFS, RANK, nested IF | | ✅ | ✅ |
| Trend and period comparison | | ✅ | |
| Building customer-level tables from transactions | | | ✅ |
| Rule-based segmentation and assumption-driven models | | | ✅ |
| Churn analysis and comparing groups responsibly | | | ✅ |
| Chart design with insight titles | | ✅ | ✅ |
| Turning analysis into business recommendations | ✅ | ✅ | ✅ |

---

## How to explore this repository

1. Start with **Project 1** to see how the raw data was made reliable.
2. Move to **Project 2** to see that clean data turned into performance insights.
3. Finish with **Project 3** for customer-level modelling and retention strategy.

Each project folder has its own README with the full method, results, findings and limitations, plus a PDF summary written for the client.

---

## Contact

**[Your full name]**
[LinkedIn] · [Email] · [Portfolio link]
