# India Startup Pulse (2015–2020)

### Excel Data Cleaning, Pivot Analysis & Power BI Dashboard of Indian Startup Funding

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX%20%26%20Power%20Query-102B46)
![Records](https://img.shields.io/badge/Records-3%2C044-blue)
![Dashboard](https://img.shields.io/badge/Dashboard-3%20Pages-orange)

---

## 1. Project Overview

**India Startup Pulse** is an end-to-end data analytics project built on **3,044 Indian startup funding deals (2015–2020)**. It runs in two phases:

1. **Excel**: a messy, real-world dataset (missing values, text in numeric columns, malformed dates, corrupted characters and dozens of spelling variants) is audited, cleaned, standardised and summarised with pivot tables.
2. **Power BI**: the cleaned table is loaded into a data model with a Calendar table and a set of DAX measures, and presented as a **3-page interactive dashboard** covering funding trends, industries, investors, investment types and cities.

| Metric | Value |
|---|---|
| Deals analysed | 3,044 |
| Unique startups | 2,334 |
| Total disclosed funding | USD 38.14 billion |
| Deals with a disclosed amount | 2,073 |
| Period covered | 2 Jan 2015 – 13 Jan 2020 |
| Raw → final columns | 10 → 15 in Excel (16 in Power BI, with the added Country column) |
| Blank cells in cleaned data | 0 |
| Dashboard pages | 3 (1920 × 1080 canvas) |

## 2. Objectives

- Audit the raw dataset and document every data-quality issue
- Standardise dates, text labels and numeric values
- Reduce inconsistent categories (cities, industries, investment types) to clean, uniform values
- Create grouped columns (**Industry Category**, **Investment Category**) and time fields for analysis
- Validate the final dataset and document each transformation
- Summarise funding patterns with pivot tables
- Build a data model in Power BI with a Calendar table and reusable DAX measures
- Design an interactive, multi-page dashboard that answers: *how much funding, in which years, to which industries and cities, from which investors and through which investment types?*

## 3. Project Structure

```
India-Startup-Pulse/
│
├── 01_Raw_Data/               Original raw dataset (Indian_Startup_Funding_raw.xlsx)
├── 02_Excel_Preprocessing/    India_Startup_Pulse_Cleaned.xlsx (Excel Table + Funding_Analysis pivot sheet)
├── 03_PowerBI/                India_Startup_Pulse_dashboard.pbix
├── 04_Dashboard_Exports/      Dashboard screenshots (3 JPG) and the PDF export of the report
├── 05_Documentation/          Supporting documentation
├── 06_Final_Submission/       Final submission files
└── README.md                  Project documentation
```

| File | Description |
|---|---|
| `Indian_Startup_Funding_raw.xlsx` | Original raw dataset (3,044 rows × 10 columns) |
| `India_Startup_Pulse_Cleaned.xlsx` | Cleaned dataset (Excel Table `India_Startup_Pulse`) plus the `Funding_Analysis` pivot sheet |
| `India_Startup_Pulse_dashboard.pbix` | Power BI report: data model, DAX measures and 3 dashboard pages |
| `India_Startup_Pulse.jpg` | Screenshot of dashboard page 1 (Executive Overview) |
| `Startup_Ecosystem_Analysis.jpg` | Screenshot of dashboard page 2 (Ecosystem Analysis) |
| `Startup_Funding_Landscape.jpg` | Screenshot of dashboard page 3 (Funding Landscape) |
| `India_Startup_Pulse_dashboard.pdf` | PDF export of the full 3-page Power BI report |
| `README.md` | Project documentation |

## 4. Workflow

```
Raw Excel data  →  Excel cleaning & standardisation  →  Pivot analysis
                                  │
                                  ▼
          Power Query (load, type, enrich)  →  Data model + DAX  →  3-page dashboard
```

## 5. Data Dictionary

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
| `InvestmentnType` | **Investment Type** | Text | Standardised to 40 values in Excel (39 after the Power Query merge, see section 8.2) |
| – | **Investment Category** | Text | *New:* 8 consolidated groups |
| `Amount in USD` | **Amount USD** | Number | Text values converted to numbers |
| `Remarks` | **Remarks** | Text | Cleaned |
| – | **Country** | Text | *New in Power BI:* derived from City (section 8.2) |

---

# PHASE 1: EXCEL DATA CLEANING & PIVOT ANALYSIS

## 6. Data Quality Audit (Raw Data)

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

## 7. Cleaning & Standardisation Process (Excel)

### 7.1 Dates
- Converted the 8 text dates to valid dates by correcting the separators and the truncated year (`01/07/015` became 1 Jul 2015)
- Removed a hidden non-breaking space from one date entry
- Formatted the whole column as a proper date field, then derived **Funding Year**, **Funding Month** and **Month Number**
- Cross-check: the year and month of every one of the 3,044 dates match the derived columns

### 7.2 Amount (USD)
- Removed hidden characters and misplaced commas, and converted 13 text amounts to numbers (for example `14,342,000+` became 14,342,000 and `1,000,000,` became 1,000,000)
- Replaced placeholders (`undisclosed`, `n/a`, `unknown`) and 960 blank cells with **0**, so that every row holds a numeric value
- Result: a fully numeric column (2,073 deals with a disclosed amount, 971 with 0)

### 7.3 Startup Name
- Converted to **upper case** for consistency (about 2,965 records)
- Replaced curly, escaped and corrupted apostrophes with a straight apostrophe (`Byju\xe2\x80\x99s` became `BYJU'S`)
- Removed web-address fragments and domain suffixes (`Cashkaro.com` became `CASHKARO`, `https://www.wealthbucket.in/` became `WEALTHBUCKET`)
- Removed hidden spaces and line breaks (`Alef\nMobitech` became `ALEFMOBITECH`)
- Unified variants of the same company (`Active AI` / `Active.ai` became `ACTIVE`) and separated joined words (`BookMyShow` became `BOOK MY SHOW`)
- Distinct names reduced from **2,459 to 2,334**

### 7.4 Industry
- Unified spelling variants of the same sector: `eCommerce`, `ECommerce`, `E-commerce`, `Ecommerce` to **E-Commerce**; `Finance`, `Fin-Tech` to **FinTech**; `Education`, `Ed-Tech`, `Edtech`, `Online Education Platform` to **EdTech**; `Transportation`, `Transport`, `Logistics Tech` to **Logistics**; `Food & Beverage`, `Food and Beverage` to **Food Beverages**
- Filled 171 blank values with **Unknown**
- Distinct values reduced from 821 to 792 (the remaining detail is rolled up into *Industry Category*, section 7.9)

### 7.5 Sub Industry
- Filled 936 blank values with **Unknown**
- Repaired corrupted characters and non-breaking spaces, and standardised capitalisation (`E-commerce` became `E-Commerce`) in about 36 further records

### 7.6 City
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

### 7.7 Investor Name and Investment Type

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

### 7.8 Remarks
- Cleaned hidden characters and line breaks (`\xa0Series A` became `Series A`)
- Filled 2,625 blank cells: 2,611 as **No Remarks** and 14 as **Unknown**

### 7.9 Derived grouping columns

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

### 7.10 Structure and formatting
- Renamed all headers to a consistent, readable style (for example `City  Location` became `City`, `InvestmentnType` became `Investment Type`)
- Converted the data into an Excel Table named **`India_Startup_Pulse`** (A1:O3045) with filters and banded rows

### 7.11 Final Validation

| Check | Result |
|---|---|
| Blank cells | 0 (3,044 rows × 15 columns = 45,660 cells checked) |
| Duplicate records | 0 |
| Text left in the amount column | 0 (fully numeric) |
| Corrupted characters or line breaks left in text columns | 0 |
| Year and month of Funding Date match the derived columns | 3,044 of 3,044 |

### 7.12 Key Data Observation: Why Sub Industry Has So Many "Unknown" Values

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

## 7.13 Excel Analysis (Pivot Tables)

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

---

# PHASE 2: POWER BI DASHBOARD

## 8. Power BI Data Model

### 8.1 Tables

| Table | Type | Description |
|---|---|---|
| `StartupFunding` | Imported (Power Query) | The cleaned Excel table: 3,044 rows, 16 columns |
| `Calendar` | DAX calculated table | Continuous date table from the first to the last funding date (1,838 days, 2015–2020), used for time analysis |

**Calendar table (DAX):**

```DAX
Calendar =
ADDCOLUMNS(
    CALENDAR(
        MIN(StartupFunding[Funding Date]),
        MAX(StartupFunding[Funding Date])
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Year Month", FORMAT([Date], "YYYY-MM"),
    "Quarter", "Q" & FORMAT([Date], "Q")
)
```

The Calendar table links to `StartupFunding` through the date field (`Calendar[Date]` to `StartupFunding[Funding Date]`) and drives the *Annual Funding Trend* chart.

### 8.2 Power Query Transformations

The cleaned workbook (`India_Startup_Pulse_Cleaned.xlsx`) is loaded with Power Query, and these steps are applied:

| Step | What it does |
|---|---|
| Promote headers and set data types | Startup Id, Funding Year and Month Number as whole numbers; Funding Date as date; Amount USD as decimal number; all other fields as text |
| Remove empty columns | Three empty trailing columns picked up from the worksheet (`Column16`–`Column18`) are removed |
| **Add `Country` column** | Conditional column derived from City: US cities (San Francisco, San Jose, Burnsville, Menlo Park, Palo Alto, Santa Monica, New York, Missouri, Boston) → **USA**; Singapore → **Singapore**; London → **UK**; Nairobi → **Kenya**; Tulangan → **Indonesia**; `Unknown` city → left blank (null); every other city → **India** |
| Reorder columns | Places Country next to Amount USD |
| Standardise investor | `SoftBank Group` → `SoftBank` in **Investor Name** |
| Standardise investment type | `Seed Funding` → `Seed/Angel Funding` in **Investment Type**, which merges the two labels and reduces the distinct Investment Types from 40 to 39 |

**Resulting Country split:** India 2,828 deals · USA 10 · Singapore 8 · UK 1 · Indonesia 1 · Kenya 1 · blank (Unknown city) 195.

### 8.3 DAX Measures

| Measure | Table | DAX | Purpose |
|---|---|---|---|
| **Total Funding** | StartupFunding | `SUM(StartupFunding[Amount USD])` | Total disclosed funding in USD |
| **Total Deals** | StartupFunding | `COUNTROWS(StartupFunding)` | Number of funding deals |
| **Total Startups** | StartupFunding | `DISTINCTCOUNT(StartupFunding[Startup Name])` | Unique startups funded |
| **Average Funding** | StartupFunding | `DIVIDE([Total Funding], [Total Deals], 0)` | Average funding per deal |
| **Disclosed Deals** | StartupFunding | `CALCULATE([Total Deals], StartupFunding[Amount USD] > 0)` | Deals with a disclosed amount |
| **Average Disclosed Funding** | StartupFunding | `CALCULATE(AVERAGE(StartupFunding[Amount USD]), StartupFunding[Amount USD] > 0)` | Average deal size, ignoring undisclosed deals |
| **Total Investors** | StartupFunding | `CALCULATE(DISTINCTCOUNT(StartupFunding[Investor Name]), StartupFunding[Investor Name] <> "Unknown")` | Distinct investors, excluding `Unknown` |
| **Total Cities** | StartupFunding | `CALCULATE(DISTINCTCOUNT(StartupFunding[City]), StartupFunding[City] <> "Unknown")` | Distinct cities, excluding `Unknown` |
| **Average Funding per Startup** | StartupFunding | `DIVIDE([Total Funding], [Total Startups], 0)` | Average funding raised per startup |
| **Previous Year Funding** | Calendar | `CALCULATE([Total Funding], DATEADD(Calendar[Date], -1, YEAR))` | Funding of the previous year (time intelligence) |
| **Funding YoY Growth %** | Calendar | `DIVIDE([Total Funding] - [Previous Year Funding], [Previous Year Funding], 0)` | Year-over-year funding growth |
| **Investor Rank** | Calendar | `RANKX(ALL('StartupFunding'[Investor Name]), [Total Funding], , DESC, Dense)` | Dense rank of investors by total funding |

> **Why a disclosed-amount measure?** 971 deals carry an amount of 0 (undisclosed in the source). `Disclosed Deals` and `Average Disclosed Funding` keep averages from being pulled down by those zero values.

**Headline values on the dashboard:** Total Startups **2,334** · Total Deals **3,044** · Total Investors **2,378** · Total Funding **USD 38.14 B** · Total Cities **53**.

## 9. Dashboard Design

- **Canvas:** 1920 × 1080 (Full HD), three pages with consistent navy-blue styling
- **Layout:** KPI cards across the top, main charts below, and a column of dropdown slicers on the right
- **Interactivity:** all slicers and charts cross-filter each other; charts are ranked with **Top N filters** so that only the most relevant items are shown
- **Typography:** Segoe UI throughout, with centred chart titles

### Page 1: INDIA STARTUP PULSE (Executive Overview)
*"A Comprehensive Analysis of India's Startup Funding Landscape · 2015 – 2020 | Funding • Investors • Industries • Cities"*

| Visual | Fields | Notes |
|---|---|---|
| **KPI cards (4)** | Total Startups · Total Deals · Total Investors · Total Funding | Headline numbers |
| **Top Industries** (clustered bar) | Industry Category × Total Funding | Top 10 industry categories by funding |
| **Annual Funding Trend** (line chart) | Calendar Year × Total Funding | Funding movement 2015–2020 |
| **Investment Category** (donut) | Investment Category × Total Deals | Top 5 categories by deal count, with percent of total |
| **Slicers (4)** | Funding Year · City · Investment Category · Industry Category | Dropdown filters for the whole page |

### Page 2: STARTUP ECOSYSTEM ANALYSIS
*"Cities • Industries • Investors • Investment Types"*

| Visual | Fields | Notes |
|---|---|---|
| **KPI cards (3)** | Total Cities · distinct count of Investment Type · distinct count of Industry | Breadth of the ecosystem |
| **Top Investors** (clustered bar) | Investor Name × Total Funding | Top 10 investors by funding |
| **Industry vs Funding Deals** (scatter) | Industry Category · Total Deals · Average Funding · Total Funding | Compares deal volume with ticket size for every industry category |
| **Investment Types** (treemap) | Investment Type × Total Deals | Top 7 investment types by deal count |
| **Top Cities by Funding** (clustered column) | City × Total Funding | Top 10 cities by funding |
| **Slicers (5)** | Funding Year · Investor Name · City · Industry Category · Investment Type | Dropdown filters for the whole page |

### Page 3: STARTUP FUNDING LANDSCAPE
*"Geographical Distribution of Startup Investments Across Indian Cities"*

| Visual | Fields | Notes |
|---|---|---|
| **City-wise Startup Funding Distribution** (map) | City · Total Funding · Total Deals · Average Funding | Bubble map of funding by city, with deals and average funding in the tooltip |

### Dashboard Preview

**Page 1: India Startup Pulse (Executive Overview)**

![Page 1: India Startup Pulse](India_Startup_Pulse.jpg)

**Page 2: Startup Ecosystem Analysis**

![Page 2: Startup Ecosystem Analysis](Startup_Ecosystem_Analysis.jpg)

**Page 3: Startup Funding Landscape**

![Page 3: Startup Funding Landscape](Startup_Funding_Landscape.jpg)

📄 **Full report as PDF:** (India Startup Pulse dashboard.pdf) (all 3 pages, exported from Power BI Desktop)

## 10. Key Insights

**Funding over time**
- **2017** was the peak year (USD 10.43 B), followed by **2019** (9.70 B) and **2015** (8.67 B). 2016 had the most deals (993) but raised only 3.83 B.
- **Deal count and funding amount move independently:** deal volume fell every year after 2016, while funding jumped in 2017 and 2019 on a small number of very large rounds.
- 2020 holds only 7 deals because the data ends on 13 Jan 2020.

**Industries**
- **E-Commerce** attracted the most funding (11.84 B, about 31% of the total), followed by **Consumer Internet** (6.25 B), **Logistics & Mobility** (6.08 B) and **Technology & IT** (3.87 B).
- **Consumer Internet** has the most deals (942) but a small average deal (about 6.6 M), while **Logistics & Mobility**, **FinTech** and **E-Commerce** have the largest average deal sizes.

**Cities**
- **Bengaluru** attracted about **49%** of all funding (18.82 B of 38.14 B) and 855 deals, far ahead of Mumbai (4.96 B), Gurugram (3.88 B), New Delhi (3.37 B) and Noida (1.28 B).
- Of the 3,044 deals, 2,828 are in Indian cities; a small number of deals are in the USA (10), Singapore (8) and other countries.

**Investment types**
- **Large rounds dominate value:** Private Equity holds 45% of deals but about **72%** of the total funding.
- **Seed and angel rounds drive deal volume** (1,554 deals) but contribute only 1.11 B of total value.

**Investors**
- The top investors by funding are led by **SoftBank** (about 3.96 B across 3 deals); a large part of the funding is concentrated in a handful of very large rounds into Flipkart, Paytm and Rapido.

## 11. Data Notes

- **971 records have an Amount USD of 0**, meaning the amount was undisclosed or blank in the source. They are kept as recorded, so all funding totals reflect disclosed amounts only (2,073 deals).
- **Largest single value:** one 2019 record (Startup Id 61, Rapido Bike Taxi, Series B, investor Westbridge Capital) carries 3.9 billion in the source. Published reports put this round at about INR 391 crore (roughly USD 55 million), so the figure appears to be an INR amount recorded in the USD column. It is retained as it appears in the source, and it **inflates the 2019 total, the Logistics & Mobility category, Westbridge Capital in the Top Investors chart and the average deal size of Logistics & Mobility**. Without this one record, 2019 funding would be about 5.8 B instead of 9.7 B.
- Where an amount was typed with a misplaced comma (for example `3,000,00`), the commas were removed and the number was kept as written.
- `Unknown` is used consistently as the placeholder for missing text values. The **Total Investors** and **Total Cities** measures exclude `Unknown`.
- **Investor Name** is recorded as free text, so a deal with several investors appears under one combined investor entry (for example `Microsoft, eBay, Tencent Holdings`). Investor rankings are therefore based on the investor entry as written in the source.
- The Excel pivot tables for City, Industry Category and Investment Category show only the top-ranked items, so their grand totals can be lower than the full-dataset totals. The Power BI charts likewise apply Top N filters.
- Sub Industry is `Unknown` for all 2015 deals because the 2015 source does not separate Industry from Sub Industry (see section 7.12).

## 12. Skills Demonstrated

- Data auditing and data-quality assessment
- Data cleaning and standardisation in Excel (Find & Replace, TRIM, text functions, date and number conversion)
- Handling missing values, text-in-number columns and character-encoding errors
- Feature engineering (grouped categories, year, month and month-number fields, Country)
- Excel Tables, structured data layout and pivot tables
- Power Query (data import, type conversion, conditional columns, value replacement)
- Data modelling with a Calendar (date) table
- DAX measures, including time intelligence (`DATEADD`) and ranking (`RANKX`)
- Dashboard design: KPI cards, bar, column, line, donut, scatter, treemap and map visuals, slicers and Top N filters
- Data storytelling, validation and documentation

## 13. Tools Used

- Microsoft Excel (Find & Replace, text and date functions, Excel Tables, Pivot Tables)
- Power BI Desktop (Power Query, DAX, data modelling, report design)
- GitHub (version control and documentation)

## 14. How to Open the Dashboard

To view the dashboard without Power BI, open the screenshots or the PDF in `04_Dashboard_Exports`. To explore it interactively:

1. Download `India_Startup_Pulse_dashboard.pbix` from the `03_PowerBI` folder.
2. Open it in **Power BI Desktop**.
3. The report reads the cleaned Excel file from its original local path. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings → Change Source** and point it to `India_Startup_Pulse_Cleaned.xlsx` in the `02_Excel_Preprocessing` folder, then click **Refresh**.

## 👩‍💻 Author

**Soumya V George**

Aspiring Data Analyst | Kottayam, Kerala, India

Combining 4+ years of experience in accounting and banking with data analytics skills in Excel, Power BI, SQL and Python.

- 💼 LinkedIn: www.linkedin.com/in/soumyavgeorge
- 🐙 GitHub: https://github.com/soumyavgeorge

> *Project completed as part of the Entri Data Analytics programme. Dataset is publicly available on Kaggle and is used here for educational purposes.*

---

⭐ If you found this project useful, consider giving the repository a star!
