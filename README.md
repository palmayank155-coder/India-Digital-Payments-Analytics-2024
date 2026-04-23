
**Tools:** Python · MySQL · Power BI  
**Data Source:** NPCI Public Statistics  
**Timeline:** January 2024 – December 2024

---

## Problem Statement

India's digital payment ecosystem includes 11 different payment systems — but how dominant is UPI really, and is it actively replacing older systems like IMPS? This project analyzes the full year of 2024 NPCI transaction data to answer that question with real numbers.

**Business question:** In 2024, how did India's payment systems compete — and is UPI cannibalising IMPS?

---

## Project Architecture

```
Raw CSVs (NPCI)
      ↓
Python (pandas) — clean, merge, standardise
      ↓
MySQL — structured database + 5 analysis queries
      ↓
Power BI — 4-page interactive dashboard
```

---

## Dataset

- **Source:** NPCI Monthly Product Statistics (publicly available)
- **Coverage:** 11 payment systems × 12 months = 132 rows
- **Systems included:** UPI, IMPS, NETC, NFS, NACH (Credit/Debit/APBS), CTS, AePS (Aadhaar/Cash/Transfer)
- **Fields:** Month, Transaction Volume (Mn), Avg Daily Volume (Mn)

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python (pandas) | Data cleaning, merging 11 CSVs, fixing formats |
| MySQL | Database creation, 5 analytical SQL queries |
| Power BI | 4-page interactive dashboard, 6 DAX measures |

---

## Python Data Pipeline

Script: `clean_data.py`

- Loaded 11 separate CSV files
- Removed unnamed/corrupt columns
- Standardised date format (`24-Jan` → `2024-01-01`)
- Stripped commas from numeric fields
- Added `payment_system` label column
- Exported single master CSV (`payments_master.csv`)

**Output:** 132 rows × 4 columns — clean, structured, ready for MySQL

---

## MySQL Analysis — 5 Key Queries

**Query 1 — Market share by payment system**
```sql
SELECT payment_system,
       ROUND(SUM(volume_mn), 2) AS total_volume_mn,
       ROUND(SUM(volume_mn) / (SELECT SUM(volume_mn) 
             FROM payment_transactions) * 100, 2) AS market_share_pct
FROM payment_transactions
GROUP BY payment_system
ORDER BY total_volume_mn DESC;
```

**Query 2 — Monthly UPI growth trend**
```sql
SELECT month, volume_mn,
       ROUND(volume_mn - LAG(volume_mn) OVER (ORDER BY month), 2) AS mom_change,
       ROUND((volume_mn - LAG(volume_mn) OVER (ORDER BY month)) /
             LAG(volume_mn) OVER (ORDER BY month) * 100, 2) AS mom_growth_pct
FROM payment_transactions
WHERE payment_system = 'UPI'
ORDER BY month;
```

**Query 3 — Peak month per payment system**
```sql
SELECT payment_system, month, volume_mn
FROM payment_transactions p1
WHERE volume_mn = (
    SELECT MAX(volume_mn) FROM payment_transactions p2
    WHERE p2.payment_system = p1.payment_system)
ORDER BY volume_mn DESC;
```

**Query 4 — UPI vs IMPS monthly comparison**
```sql
SELECT month,
       MAX(CASE WHEN payment_system = 'UPI' THEN volume_mn END) AS upi_volume,
       MAX(CASE WHEN payment_system = 'IMPS' THEN volume_mn END) AS imps_volume,
       ROUND(MAX(CASE WHEN payment_system = 'UPI' THEN volume_mn END) /
             MAX(CASE WHEN payment_system = 'IMPS' THEN volume_mn END), 1) AS upi_vs_imps_ratio
FROM payment_transactions
WHERE payment_system IN ('UPI', 'IMPS')
GROUP BY month ORDER BY month;
```

**Query 5 — Average daily volume efficiency**
```sql
SELECT payment_system,
       ROUND(AVG(avg_daily_volume_mn), 2) AS avg_daily_vol,
       ROUND(MAX(avg_daily_volume_mn), 2) AS peak_daily_vol,
       ROUND(MIN(avg_daily_volume_mn), 2) AS lowest_daily_vol
FROM payment_transactions
GROUP BY payment_system
ORDER BY avg_daily_vol DESC;
```

---

## Key Findings

### 1. UPI Monopoly
UPI captured **89.15% of all digital payment volume** in India in 2024, processing over 172,000 million transactions. Every other payment system combined accounts for just 10.85%.

### 2. Consistent Growth
UPI grew every single month in 2024 — from 12,203 million transactions in January to 16,730 million in December. That's a **37% increase in a single year**.

### 3. UPI is Replacing IMPS
The UPI-to-IMPS ratio grew from **24x in January to 38x in December 2024**. Over the same period, IMPS volumes declined from 508 million to 441 million — a **13% drop**. UPI is not just growing, it is actively cannibalising IMPS usage.

### 4. Recommendation
Banks and fintech players should accelerate migration of IMPS-based use cases to UPI infrastructure. Consumer preference has already shifted — the business infrastructure should follow.

---

## Power BI Dashboard — 4 Pages

| Page | Content |
|------|---------|
| Overview | 4 KPI cards, line chart (all systems), donut chart (market share), bar chart (ranking) |
| UPI vs IMPS Analysis | Side-by-side trend lines, ratio growth chart, bar comparison, insight text |
| Payment Systems Full Breakdown | Ranked bar chart, seasonality line chart, full matrix table |
| Key Findings & Recommendations | 3 KPI cards, 4 structured finding boxes |

**DAX Measures built:**
- Total Volume
- UPI Volume
- IMPS Volume  
- UPI Market Share %
- UPI vs IMPS Ratio
- Avg Daily Vol
- Avg Monthly Volume
- Peak Volume

---

## How to Run This Project

**Step 1 — Python cleaning**
```bash
pip install pandas
python clean_data.py
```
Output: `payments_master.csv`

**Step 2 — MySQL setup**
```sql
CREATE DATABASE payments_db;
USE payments_db;
-- Run schema in schema.sql
-- Import payments_master.csv using Table Data Import Wizard
```

**Step 3 — Power BI**
- Open `UPI_Transaction_Analysis.pbix`
- Data is embedded — no reconnection needed
- All 4 pages load automatically

---

## Project Structure

```
India-Digital-Payments-Analytics-2024/
│
├── data/
│   ├── raw/                  # Original 11 NPCI CSVs
│   └── payments_master.csv   # Cleaned master file 
│
├── python/
│   └── clean_data.py         # Data cleaning script
│
├── sql/
│   └── analysis_queries.sql  # All 5 analysis queries
│
├── powerbi/
│   └── UPI_Transaction_Analysis.pbix
│
├── screenshots/
│   ├── page1_overview.png
│   ├── page2_upi_vs_imps.png
│   ├── page3_full_breakdown.png
│   └── page4_findings.png
│
└── README.md
```

## About

Built to demonstrate end-to-end data analytics skills — from raw data ingestion to business insights — using real NPCI payment system data.

**Skills demonstrated:** Python data wrangling · SQL window functions · DAX measures · Data visualization · Business insight writing
