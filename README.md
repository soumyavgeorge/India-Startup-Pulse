# India Startup Pulse (2015–2020)

### Excel Data Cleaning, Standardisation & Pivot Analysis of Indian Startup Funding

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Records](https://img.shields.io/badge/Records-3%2C044-blue)
![Columns](https://img.shields.io/badge/Columns-10%20%E2%86%92%2015-blue)
![Data Quality](https://img.shields.io/badge/Blank%20Cells-0-brightgreen)

---

## 1. Project Overview

**India Startup Pulse** turns a messy, real-world dataset of **3,044 Indian startup funding deals (2015–2020)** into a clean, standardised and analysis-ready Excel table. The raw file contained missing values, text mixed into numeric columns, malformed dates, corrupted special characters and dozens of spelling variants of the same category.

This repository documents the complete Excel workflow: **auditing the raw data → cleaning and standardising every column → engineering grouped and time-based columns → validating the result → summarising funding with pivot tables.**

| Metric | Value |
|---|---|
| Deals analysed | 3,044 |
| Total disclosed funding | USD 38.14 billion |
| Period covered | 2 Jan 2015 – 13 Jan 2020 |
| Raw → final columns | 10 → 15 |
| Blank cells in final data | 0 |

## 2. Objectives

- Audit the raw dataset and document every data-quality issue
- Standardise dates, text labels and numeric values
- Reduce inconsistent categories (cities, industries, investment types) to clean, uniform values
- Create grouped columns (**Industry Category**, **Investment Category**) and time fields for analysis
- Validate the final dataset and document each transformation
- Summarise funding patterns with pivot tables

## 3. Files in this Repository

| File | Description |
|---|---|
| `Indian_Startup_Funding_raw.xlsx` | Original raw dataset (3,044 rows × 10 columns) |
| `India_Startup_Pulse_Cleaned.xlsx` | Cleaned dataset (Excel Table `India_Startup_Pulse`) plus the `Funding_Analysis` pivot sheet |
| `README.md` | Project documentation |

## 4. Data Dictionary

### Column mapping: raw to cleaned

| Raw column | Cleaned column | Type | Notes |
|---|---|---|---|
| `Sr No` | **Startup Id** | Number | Unique record ID (1–3,044) |
| `Date dd/mm/yyyy` | **Funding Date** | Date | Converted to true Excel dates |
| – | **Funding Year** | Number | *New:* extracted from Funding Date |
| – | **Funding Month** | Text | *New:* month name (Jan–Dec) |
| – | **Month Number** | Number | *New:* 1–12, used for correct month ordering |
| `Startup Name` | **Startup Name** | Text | Standardised (upper case) |
| `Industry Vertical` | **Industry** | Text | Spelling variants unified |
| – | **Industry Category** | Text | *New:* 11 consolidated groups |
| `SubVertical` | **Sub Industry** | Text | Cleaned |
| `City  Location` | **City** | Text | Standardised to 54 cities |
| `Investors Name` | **Investor Name** | Text | Cleaned |
| `InvestmentnType` | **Investment Type** | Text | Standardised to 40 values |
| – | **Investment Category** | Text | *New:* 8 consolidated groups |
| `Amount in USD` | **Amount USD** | Number | Text values converted to numbers |
| `Remarks` | **Remarks** | Text | Cleaned |

## 5. Data Quality Audit (Raw Data)

| Issue found in raw data | Extent |
|---|---|
| Blank **Remarks** | 2,625 |
| Blank **Amount in USD** | 960 |
| Blank **SubVertical** | 936 |
| Blank **City / Location** | 180 |
| Blank **Industry Vertical** | 171 |
| Blank **Investors Name** | 24 |
| Blank **Investment Type** | 4 |
| Text stored in the amount column (`undisclosed`, `n/a`, `unknown`, `14,342,000+`, values with hidden spaces and misplaced commas) | 24 cells |
| Malformed dates stored as text (for example `05/072018`, `12/05.2015`, `22/01//2015`) | 8 cells |
| Corrupted characters and line breaks (for example `\xe2\x80\x99`, `\xc2\xa0`, `\n`) | 179 rows |
| Duplicate records | 0 |
| Distinct values before cleaning | City 112 · Investment Type 55 · Industry 821 · Startup Name 2,459 |

## 6. Cleaning & Standardisation Process

### 6.1 Dates
- Converted the 8 text dates to valid dates by correcting the separators and the truncated year (`01/07/015` became 1 Jul 2015)
- Removed a hidden non-breaking space from one date entry
- Formatted the whole column as a proper date field, then derived **Funding Year**, **Funding Month** and **Month Number**
- Cross-check: the year and month of every one of the 3,044 dates match the derived columns

### 6.2 Amount (USD)
- Removed hidden characters and misplaced commas, and converted 13 text amounts to numbers (for example `14,342,000+` became 14,342,000 and `1,000,000,` became 1,000,000)
- Replaced placeholders (`undisclosed`, `n/a`, `unknown`) and 960 blank cells with **0**, so that every row holds a numeric value
- Result: a fully numeric column (2,073 deals with a disclosed amount, 971 with 0)

### 6.3 Startup Name
- Converted to **upper case** for consistency (about 2,965 records)
- Replaced curly, escaped and corrupted apostrophes with a straight apostrophe (`Byju\xe2\x80\x99s` became `BYJU'S`)
- Removed web-address fragments and domain suffixes (`Cashkaro.com` became `CASHKARO`, `https://www.wealthbucket.in/` became `WEALTHBUCKET`)
- Removed hidden spaces and line breaks (`Alef\nMobitech` became `ALEFMOBITECH`)
- Unified variants of the same company (`Active AI` / `Active.ai` became `ACTIVE`) and separated joined words (`BookMyShow` became `BOOK MY SHOW`)
- Distinct names reduced from **2,459 to 2,334**

### 6.4 Industry
- Unified spelling variants of the same sector: `eCommerce`, `ECommerce`, `E-commerce`, `Ecommerce` to **E-Commerce**; `Finance`, `Fin-Tech` to **FinTech**; `Education`, `Ed-Tech`, `Edtech`, `Online Education Platform` to **EdTech**; `Transportation`, `Transport`, `Logistics Tech` to **Logistics**; `Food & Beverage`, `Food and Beverage` to **Food Beverages**
- Filled 171 blank values with **Unknown**
- Distinct values reduced from 821 to 792 (the remaining detail is rolled up into *Industry Category*, section 6.8)

### 6.5 Sub Industry
- Filled 936 blank values with **Unknown**
- Repaired corrupted characters and non-breaking spaces, and standardised capitalisation (`E-commerce` became `E-Commerce`) in about 36 further records

### 6.6 City
**112 raw values reduced to 54**, with 1,274 records standardised:

| Fix | Records |
|---|---:|
| `Bangalore` to **Bengaluru** | 700 |
| `Gurgaon` to **Gurugram** | 287 |
| `Delhi` to **New Delhi** | 34 |
| Blank cells to **Unknown** | 180 |
| State- or country-level values (`Haryana`, `California`, `India/US`) to **Unknown** | 15 |
| Remaining: multi-location entries reduced to the primary Indian city (`Pune / US` to Pune, `Bangalore / SFO` to Bengaluru, `Mumbai/Bengaluru` to Mumbai), spelling errors (`Ahemadabad` to Ahmedabad, `Bhubneswar` to Bhubaneswar), localities mapped to the parent city (`Kormangala` to Bengaluru, `Andheri` to Mumbai) and hidden spaces | 58 |

Final **Unknown** total: 195 records.

### 6.7 Investor Name and Investment Type

**Investor Name**
- Replaced corrupted apostrophes and removed hidden spaces (for example `L\xe2\x80\x99Occitane` became `L'Occitane`)
- Filled 24 blank entries: 21 as **Unknown** and 3 as **Undisclosed Investors**, matching the label already used in the data

**Investment Type** (147 records standardised, **55 distinct values reduced to 40**)

| Raw variants | Standardised to |
|---|---|
| `Seed/ Angel Funding`, `Seed/Angel Funding`, `Seed / Angle Funding` | **Seed / Angel Funding** |
| `Seed Round`, `Seed`, `Seed funding`, `Seed Funding Round`, `Seed\nFunding` | **Seed Funding** |
| `Private Equity Round`, `PrivateEquity`, `Private\nEquity` | **Private Equity** |
| `pre-Series A`, `Pre-series A`, `Pre Series A` | **Pre-Series A** |
| Blank (4 records) | **Unknown** |

### 6.8 Remarks
- Cleaned hidden characters and line breaks (`\xa0Series A` became `Series A`)
- Filled 2,625 blank cells: 2,611 as **No Remarks** and 14 as **Unknown**

### 6.9 Derived grouping columns

**Industry Category** groups the many raw industry labels into **11 analysis-ready categories**. Fashion and retail labels, too small to stand alone, are merged into *Others*.

| Industry Category | Deals |
|---|---:|
| Consumer Internet | 942 |
| Technology & IT | 588 |
| E-Commerce | 538 |
| Others | 240 |
| Unknown | 171 |
| Healthcare | 123 |
| EdTech | 117 |
| FinTech | 107 |
| Logistics & Mobility | 100 |
| Food & Beverages | 78 |
| Real Estate & Hospitality | 40 |

**Investment Category** groups the 40 investment types into **8 categories**.

| Investment Category | Deals |
|---|---:|
| Seed / Angel Funding | 1,554 |
| Private Equity | 1,367 |
| Series C+ | 34 |
| Debt Funding | 32 |
| Series A | 24 |
| Series B | 21 |
| Venture / Others | 8 |
| Unknown | 4 |

### 6.10 Structure and formatting
- Renamed all headers to a consistent, readable style (for example `City  Location` became `City`, `InvestmentnType` became `Investment Type`)
- Converted the data into an Excel Table named **`India_Startup_Pulse`** (A1:O3045) with filters and banded rows

## 7. Final Validation

| Check | Result |
|---|---|
| Blank cells | 0 (3,044 rows × 15 columns = 45,660 cells checked) |
| Duplicate records | 0 |
| Text left in the amount column | 0 (fully numeric) |
| Corrupted characters or line breaks left in text columns | 0 |
| Year and month of Funding Date match the derived columns | 3,044 of 3,044 |

## 8. Key Data Observation: Why Sub Industry Has So Many "Unknown" Values

After cleaning, **938 records (30.8%)** still show `Unknown` in **Sub Industry**. Splitting them by year shows where they come from:

| Funding Year | Records | Sub Industry = Unknown |
|---|---:|---:|
| **2015** | **936** | **936 (100%)** |
| 2016 | 993 | 1 |
| 2017 | 687 | 0 |
| 2018 | 310 | 1 |
| 2019 | 111 | 0 |
| 2020 | 7 | 0 |

**Explanation:** The 2015 records do not separate *Industry* and *Sub Industry*. The business description sits in the Industry column (719 distinct descriptive values in 2015, against 79 in all later years combined), and the sub-industry field is empty for every 2015 deal. **936 of the 938 Unknown values therefore come from 2015 alone**; only 2 records from other years are genuinely missing.

**How it was handled:** The 2015 descriptions were kept as recorded and rolled up into the **Industry Category** column so that 2015 deals can still be analysed by sector. Sub Industry was left as `Unknown` rather than guessed, so no information was invented.

## 9. Excel Analysis (Pivot Tables)

The `Funding_Analysis` sheet holds four pivot tables on the `India_Startup_Pulse` table, each showing **Total Funding ($)** and **Total Deals**: by **Funding Year**, **Industry Category**, **City** and **Investment Category**.

**Funding by year**

| Year | Total Funding (USD) | Deals |
|---|---:|---:|
| 2015 | 8.67 B | 936 |
| 2016 | 3.83 B | 993 |
| 2017 | 10.43 B | 687 |
| 2018 | 5.12 B | 310 |
| 2019 | 9.70 B | 111 |
| 2020 | 0.39 B | 7 |
| **Total** | **38.14 B** | **3,044** |

**Top cities by funding**

| City | Total Funding (USD) | Deals |
|---|---:|---:|
| Bengaluru | 18.82 B | 855 |
| Mumbai | 4.96 B | 575 |
| Gurugram | 3.88 B | 342 |
| New Delhi | 3.37 B | 464 |
| Noida | 1.28 B | 94 |

**Top industry categories by funding:** E-Commerce (11.84 B, 538 deals), Consumer Internet (6.25 B, 942 deals), Logistics & Mobility (6.08 B, 100 deals), Technology & IT (3.87 B, 588 deals), FinTech (3.55 B, 107 deals) and Others (2.05 B, 240 deals).

**Funding by investment category**

| Investment Category | Total Funding (USD) | Deals |
|---|---:|---:|
| Private Equity | 27.40 B | 1,367 |
| Series B | 4.81 B | 21 |
| Series C+ | 3.03 B | 34 |
| Venture / Others | 1.20 B | 8 |
| Seed / Angel Funding | 1.11 B | 1,554 |

### Insights
- **Bengaluru** attracted about half of all funding (18.82 B of 38.14 B), far ahead of any other city.
- **Deal count and funding amount move independently:** 2016 had the most deals (993), while 2017 had the highest funding (10.43 B) from far fewer deals.
- **Large rounds dominate value:** Private Equity holds 45% of deals but about 72% of the total funding.
- **Seed and angel rounds drive deal volume** (1,554 deals) but contribute only a small share of total value (1.11 B).

## 10. Data Notes

- **971 records have an Amount USD of 0**, meaning the amount was undisclosed or blank in the source. They are kept as recorded, so all funding totals reflect disclosed amounts only (2,073 deals).
- **Largest single value:** one 2019 record (Startup Id 61, Rapido Bike Taxi, Series B) carries 3.9 billion in the source. Published reports put this round at about INR 391 crore (roughly USD 55 million), so the figure appears to be an INR amount recorded in the USD column. It is retained as it appears in the source and accounts for a large share of the 2019 and Logistics & Mobility totals.
- Where an amount was typed with a misplaced comma (for example `3,000,00`), the commas were removed and the number was kept as written.
- `Unknown` is used consistently as the placeholder for missing text values.
- The City, Industry Category and Investment Category pivot tables show only the top-ranked items, so their grand totals can be lower than the full-dataset totals.

## 11. Skills Demonstrated

- Data auditing and data-quality assessment
- Data cleaning and standardisation (Find & Replace, TRIM, text functions, date and number conversion)
- Handling missing values, text-in-number columns and character-encoding errors
- Feature engineering (grouped categories, year, month and month-number fields)
- Excel Tables and structured data layout
- Pivot tables and summary analysis
- Validation and documentation

## 12. Tools Used

- Microsoft Excel (Find & Replace, text and date functions, Excel Tables, Pivot Tables)

## 👩‍💻 Author

**Soumya V George**

Aspiring Data Analyst | Kottayam, Kerala, India

Combining 4+ years of experience in accounting and banking with data analytics skills in Excel, Power BI, SQL and Python.

- 💼 LinkedIn: www.linkedin.com/in/soumyavgeorge
- 🐙 GitHub: https://github.com/soumyavgeorge

> *Project completed as part of the Entri Data Analytics programme. Dataset is publicly available on Kaggle and is used here for educational purposes.*

---

⭐ If you found this project useful, consider giving the repository a star!
