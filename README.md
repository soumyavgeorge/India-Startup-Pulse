# 🚀 India Startup Pulse (2015–2020)

> An end-to-end data analytics mini project: turning a messy, real-world Indian startup funding dataset into a clean, analysis-ready model with Excel.

![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning%20%26%20PivotTables-217346?logo=microsoftexcel&logoColor=white)
![Records](https://img.shields.io/badge/Records-3%2C044-blue)

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Tools & Skills Demonstrated](#-tools--skills-demonstrated)
5. [Data Quality Audit (Raw Data)](#-data-quality-audit-raw-data)
6. [Data Cleaning & Preprocessing](#-data-cleaning--preprocessing)
7. [Cleaned Data Dictionary](#-cleaned-data-dictionary)
8. [Excel Analysis (PivotTables)](#-excel-analysis-pivottables)
9. [Key Insights](#-key-insights)
10. [Author](#-author)

---

## 🎯 Project Overview

**India Startup Pulse** studies how venture and private funding flowed into Indian startups between **2015 and 2020**. The source data is a crowd-compiled funding log with the kind of problems analysts meet every day: inconsistent spellings, hidden characters, malformed dates, text in numeric columns and a large share of missing values.

This repository documents the complete workflow:

| Phase | Description | Status |
|------|-------------|--------|
| **1. Data Audit & Cleaning** | Profile the raw data, find every quality issue, fix it and document it | ✅ Completed |
| **2. Excel Analysis** | Build PivotTable summaries by year, industry, city and investment type | ✅ Completed |

---

## ❓ Business Questions

The project is designed to answer:

1. How did total funding and deal volume change year by year from 2015 to 2020?
2. Which **industries** attracted the most capital?
3. Which **cities** are India's startup funding hubs?
4. Which **investment types** (Seed, Private Equity, Series A–D, Debt) dominate funding?
5. Which startups raised the most money overall?

---

## 📂 Dataset

| Item | Detail |
|------|--------|
| **Name** | Indian Startup Funding |
| **Source** | https://www.kaggle.com/datasets/sudalairajkumar/indian-startup-funding |
| **Records** | 3,044 funding transactions |
| **Period** | 2015 – 2020 |
| **Raw columns** | 10 |
| **Cleaned columns** | 12 (2 derived: Funding Year, Funding Month) |
| **Granularity** | One row = one funding round for one startup |

---


## 🛠 Tools & Skills Demonstrated

| Area | What was done |
|------|---------------|
| **Data profiling** | Checked missing values, duplicates, data types and category consistency across all 10 columns |
| **Data cleaning (Excel)** | Find & Replace standardisation, text cleanup, date and number repair, handling of blanks and placeholders |
| **Feature engineering** | Created `Funding_Year` and `Funding_Month` from the funding date |
| **Data standardisation** | Unified city names, industry labels and investment-type labels |
| **Data analysis** | PivotTables summarising funding and deal counts across four dimensions |
| **Visual analysis** | Conditional formatting (Top 10) to highlight the largest deals |
| **Documentation** | Raw-vs-clean change log, data dictionary, assumptions and limitations |
| **BI (next)** | Power BI data model, DAX measures and dashboard design |

---

## 🔍 Data Quality Audit (Raw Data)

The raw file was audited before any change was made. Main findings:

| # | Column | Issue found | Count |
|---|--------|-------------|-------|
| 1 | `Amount in USD` | Blank values | **960** |
| 2 | `Amount in USD` | Text placeholders (`undisclosed`, `unknown`, `N/A`) in a numeric column | **11** |
| 3 | `Amount in USD` | Numbers stored as text with misplaced commas, trailing symbols or hidden spaces (e.g. `14,342,000+`, `3,000,00`) | **13** |
| 4 | `Date dd/mm/yyyy` | Dates stored as text with broken separators (e.g. `05/072018`, `12/05.2015`, `22/01//2015`, `01/07/015`) | **8** |
| 5 | `Industry Vertical` | Blank values | **171** |
| 6 | `Industry Vertical` | Spelling variants of the same industry (`eCommerce`, `ECommerce`, `E-Commerce`, `Ecommerce`, `ecommerce` …) | 821 distinct values |
| 7 | `SubVertical` | Blank values | **936** |
| 8 | `City  Location` | Blank values | **180** |
| 9 | `City  Location` | Old/alternate names (`Bangalore`/`Bengaluru`, `Gurgaon`/`Gurugram`), typos (`Bhubneswar`) and multi-city entries (`Pune / US`) | 112 distinct values |
| 10 | `Investors Name` | Blank values | **24** |
| 11 | `InvestmentnType` | Blank values | **4** |
| 12 | `InvestmentnType` | Inconsistent labels (`Seed Round`, `Seed Funding Round`, `Seed/ Angel Funding`, `Pre series A` …) | 55 distinct values |
| 13 | `Remarks` | Blank values | **2,625** |
| 14 | `Startup Name` | A website URL used instead of a company name; hidden characters | 1 URL + 26 affected |
| 15 | Multiple text columns | Encoded characters and line breaks (`\xc2\xa0`, `\xe2\x80\x99`, `\n`) polluting names, investors and categories | 90+ cells |
| 16 | Whole dataset | Exact duplicate rows | **0** (checked) |
| 17 | Column headers | Typos and inconsistent naming (`InvestmentnType`, `City  Location` with double space) | 10 columns |

---

## 🧹 Data Cleaning & Preprocessing

### 1. Column headers
All headers were renamed to a consistent, analysis-friendly convention.

| Raw column | Cleaned column |
|-----------|----------------|
| `Sr No` | `Startup Id` |
| `Date dd/mm/yyyy` | `Funding Date` |
| *(new)* | `Funding _Year` |
| *(new)* | `Funding _Month` |
| `Startup Name` | `Startup_Name` |
| `Industry Vertical` | `Industry` |
| `SubVertical` | `Sub Industry` |
| `City  Location` | `City` |
| `Investors Name` | `Investor_Name` |
| `InvestmentnType` | `Investment_Type` |
| `Amount in USD` | `Amount_USD` |
| `Remarks` | `Remarks` |

### 2. Dates
- Repaired **8** malformed text dates and converted the column to a true Excel date type.
- Derived `Funding _Year` (2015–2020) and `Funding _Month` (Jan–Dec) for time-series analysis.

### 3. Funding amounts
- Converted the column to a fully numeric type (`Amount_USD`).
- Text numbers (e.g. `14,342,000+`, `1,000,000,`) were stripped of stray symbols and separators.
- Placeholder text (`undisclosed`, `unknown`, `N/A`) and blank cells were set to **0**, meaning *amount not disclosed* — **971 records (31.9 %)**. These are kept as deals but contribute $0 to funding totals.

### 4. Text standardisation
- Removed hidden characters, non-breaking spaces, line breaks and encoded apostrophes from startup names, investors and categories (**30 startup names** and **93 investor entries** were corrected).
- Replaced the URL in `Startup Name` with the company name (`https://www.wealthbucket.in/` → `Wealthbucket`).
- Fixed capitalisation variants (`BYJU\'S` → `BYJU'S`, `IBSFintech` → `IBSFinTech`).

### 5. Categorical standardisation

| Field | Before | After | Example |
|-------|--------|-------|---------|
| **City** | 112 distinct values | 90 | `Bangalore` → `Bengaluru`, `Gurgaon` → `Gurugram`, `Bhubneswar` → `Bhubaneswar`, `Pune / US` → `Pune` |
| **Investment Type** | 55 distinct values | 42 | `Seed Round`, `Seed`, `Seed funding` → `Seed Funding`; `Private Equity Round`, `PrivateEquity` → `Private Equity`; `Seed / Angle Funding` → `Seed / Angel Funding` |
| **Industry** | 821 distinct values | 814 | 6 spellings of e-commerce → `E-Commerce` (299 rows); `Fintech`, `Fin-Tech` → `FinTech`; `E-Tech` → `ED-Tech` |

### 6. Handling missing values

| Column | Raw blanks | Treatment |
|--------|-----------:|-----------|
| `Amount_USD` | 960 (+ 11 placeholders) | Set to `0` (undisclosed) |
| `Industry` | 171 | Labelled `Unknown` |
| `Sub Industry` | 936 | Labelled `Unknown` |
| `City` | 180 | Labelled `Unknown` (177 rows) |
| `Investment_Type` | 4 | Labelled `Unknown` |
| `Investor_Name` | 24 | Labelled `Undisclosed Investors` where applicable |
| `Remarks` | 2,625 | Labelled `No Remarks` |

> **Principle followed:** no rows were deleted. All 3,044 records are preserved so that deal counts remain faithful to the source, and every missing value is explicitly labelled instead of silently dropped.

### 7. Raw vs cleaned — summary

| Metric | Raw | Cleaned |
|--------|-----|---------|
| Rows | 3,044 | 3,044 |
| Columns | 10 | 12 |
| Amount column type | Mixed (int / float / text) | Numeric |
| Date column type | 3,036 dates + 8 text | 100 % valid dates |
| Blank Industry | 171 | 0 |
| Blank City | 180 | 3 |
| Blank Investment Type | 4 | 0 |
| Distinct cities | 112 | 90 |
| Distinct investment types | 55 | 42 |
| Duplicates | 0 | 0 |

---

## 📖 Cleaned Data Dictionary

| Column | Type | Description |
|--------|------|-------------|
| `Startup Id` | Integer | Unique record identifier (carried over from `Sr No`) |
| `Funding Date` | Date | Date the funding round was announced |
| `Funding _Year` | Integer | Year of funding (derived) |
| `Funding _Month` | Text | Month abbreviation of funding (derived) |
| `Startup_Name` | Text | Name of the funded startup |
| `Industry` | Text | Industry / sector of the startup |
| `Sub Industry` | Text | More specific business description |
| `City` | Text | Headquarters city of the startup |
| `Investor_Name` | Text | Investor(s) participating in the round |
| `Investment_Type` | Text | Round type (Seed, Private Equity, Series A–J, Debt, etc.) |
| `Amount_USD` | Number | Funding amount in US dollars (`0` = undisclosed) |
| `Remarks` | Text | Additional notes on the round |

---

## 📊 Excel Analysis (PivotTables)

The `Funding_Analysis` sheet in `Startup_Funding_Cleaned.xlsx` holds four PivotTables built on the cleaned data, plus a Top-10 conditional-formatting rule on `Amount_USD` to highlight the biggest deals.

### Funding by Year

| Year | Total Funding (USD) | Deals |
|-----:|--------------------:|------:|
| 2015 | $8.67 B | 936 |
| 2016 | $3.83 B | 993 |
| 2017 | $10.43 B | 687 |
| 2018 | $5.12 B | 310 |
| 2019 | $9.70 B | 111 |
| 2020 | $0.39 B | 7 |
| **Total** | **$38.14 B** | **3,044** |

### Top Industries by Funding

| Industry | Total Funding (USD) |
|----------|--------------------:|
| E-Commerce | $8.26 B |
| Consumer Internet | $6.25 B |
| Transportation | $3.92 B |
| Technology | $2.23 B |
| Finance | $1.97 B |
| FinTech | $1.36 B |

### Top Cities by Funding

| City | Total Funding (USD) | Deals |
|------|--------------------:|------:|
| Bengaluru | $18.53 B | 850 |
| Mumbai | $4.94 B | 568 |
| Gurugram | $3.88 B | 341 |
| New Delhi | $3.10 B | 428 |
| Noida | $1.28 B | 93 |

### Top Investment Types by Funding

| Investment Type | Total Funding (USD) | Deals |
|-----------------|--------------------:|------:|
| Private Equity | $27.23 B | 1,362 |
| Series B | $4.80 B | 20 |
| Series D | $1.48 B | 12 |
| Series C | $1.04 B | 14 |
| Seed Funding | $0.83 B | 1,398 |

> The industry, city and investment-type PivotTables are filtered to the top entries, so their own grand totals reflect only the displayed rows.

---

## 💡 Key Insights

1. **Funding is heavily concentrated in Bengaluru.** The city accounts for roughly **49 %** of all disclosed funding ($18.5 B of $38.1 B). Together with Mumbai, Gurugram and New Delhi, four cities capture about **80 %**.
2. **E-Commerce and Consumer Internet lead by value.** The two sectors together received over **$14.5 B**, far ahead of every other category.
3. **Private Equity dominates capital; Seed dominates deal count.** Private Equity rounds make up about **71 %** of total value, while Seed rounds are the most frequent (1,398 deals) but only about **2 %** of value — a classic "many small cheques vs. few large cheques" pattern.
4. **Deal size grew sharply over time.** The median *disclosed* deal rose from about **$1.5 M in 2015** to **$12 M in 2019**, showing a shift towards larger, later-stage rounds.
5. **2017 was the peak funding year ($10.43 B),** while 2019 reached $9.70 B from only 111 recorded deals — the highest value per deal in the series.
6. **Roughly one in three deals (31.9 %) has an undisclosed amount,** so real funding is higher than the totals shown here.

---


## 👩‍💻 Author

**Soumya V George**
Aspiring Data Analyst
Kottayam, Kerala, India

Combining 4+ years of experience in accounting and banking with data analytics skills in Excel, Power BI, SQL and Python.

- 💼 LinkedIn: www.linkedin.com/in/soumyavgeorge
- 🐙 GitHub: https://github.com/soumyavgeorge

> *Project completed as part of the Entri Data Analytics programme. Dataset is publicly available on Kaggle and is used here for educational purposes.*

---

⭐ If you found this project useful, consider giving the repository a star!
