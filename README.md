# Banking Client & Risk Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)
![EDA](https://img.shields.io/badge/Analytics-Risk%20%26%20Portfolio%20EDA-0F766E?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end **Banking Client & Credit Risk Analytics** solution combining **Python Exploratory Data Analysis (Pandas, Matplotlib, Seaborn)** with an interactive 4-page **Power BI** dashboard. Analyzing **3,000 banking client records** (`2,940` unique client IDs) spanning **1995 – 2021**, the project surfaces portfolio exposure across **$2.015bn** in bank deposits, **$1.77bn** in bank loans, **$2.60bn** in business lending, loyalty tier concentration, and AI-powered Key Influencers behind deposit behavior.

---

## Table of Contents

- [Project Overview & Objectives](#project-overview--objectives)
- [Executive KPI Summary](#executive-kpi-summary)
- [Dashboard Showcase](#dashboard-showcase)
- [Python EDA Workflow](#python-eda-workflow)
- [Key Performance Breakdowns](#key-performance-breakdowns)
- [Dataset Schema & Data Dictionary](#dataset-schema--data-dictionary)
- [Key Business Insights & Recommendations](#key-business-insights--recommendations)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)

---

## Project Overview & Objectives

Retail and commercial banks manage overlapping product lines—checking, savings, foreign currency accounts, credit cards, personal bank loans, and business lending—where risk exposure and deposit concentration vary sharply across loyalty tiers and client segments. This project unifies Python profiling and Power BI reporting to:

- **Track Core Portfolio Balances:** Monitor deposits, personal bank loans, business lending, superannuation savings, and property ownership across 25 years of client onboarding (`1995 – 2021`).
- **Evaluate Loyalty & Fee Tiers:** Compare balance concentration and credit card usage across `Jade`, `Silver`, `Gold`, and `Platinum` tiers as well as `High`, `Mid`, and `Low` fee structures.
- **Assess Risk Distribution:** Quantify Low (`1–2`), Medium (`3`), and High (`4–5`) risk-weighted clients across nationalities and fee structures.
- **Identify Deposit Drivers:** Use Power BI's **Key Influencers** visual alongside Python correlation analysis to uncover what drives Bank Deposits up or down.

---

## Executive KPI Summary

All figures below are verified directly from `data/banking-clients.csv` (**3,000 records**, **2,940 unique `Client ID` values**, **0 missing values**, **Joined Bank: 1995-01-03 to 2021-12-31**):

| Metric | Value | Notes |
| :--- | ---: | :--- |
| **Unique Client IDs** | **2,940 (2.94K)** | Across 3,000 portfolio records |
| **Average Estimated Income** | **$171,305.03 (171.31K)** | Mean annual client income |
| **Total Bank Deposits** | **$2,014,680,582 ($2.015bn)** | Avg **$671,560.19** per record |
| **Total Bank Loans** | **$1,774,158,466 ($1.77bn)** | Avg **$591,386.16** per record |
| **Total Business Lending** | **$2,600,279,425 ($2.60bn)** | Avg **$866,759.81** per record |
| **Total Superannuation** | **$76,594,799 ($76.59M)** | Long-term retirement balances |
| **Avg Saving Accounts** | **$232,908.35 (232.91K)** | Total saving balances: **$698.73M** |
| **Avg Credit Card Balance** | **$3,176.21 (3.18K)** | Across 1–3 cards per client |
| **Total Properties Owned** | **4,556 (4.56K)** | Avg **1.52** properties per record |
| **Average Risk Weighting** | **2.25 / 5.00** | **460** Medium Risk (`3`) · **482** High Risk (`4–5`) |

---

## Dashboard Showcase

### 1. Home — Executive Overview
Presents headline KPIs (**Total Clients**, **Avg. Estimated Income**, **Total Bank Deposits**, **Total Bank Loan**, **Avg. Risk Weighting** gauge), **Loyalty Tier Split** donut chart, **Clients by Nationality** by gender, **Fee Structure by Loyalty** treemap, **Client Acquisitions Over Time** (`1995 – 2021`), and interactive Nationality & Year slicers.

![Home — Executive Overview](screenshot/home.png)

---

### 2. Loan & Deposit — Product Portfolio
Displays **Total Bank Loan ($1.77bn)**, **Avg. Property Owned (1.52)**, **Total Bank Deposits ($2.01bn)**, **Avg. CC Balance ($3.18K)**, **Risk Weighting (1–5)** filter tiles, **Loan & Deposit by Nationality** heatmap matrix, **Loans vs. Deposits by Loyalty Tier**, **Credit Card Count Distribution**, and **Account Types by Fee Structure**.

![Loan & Deposit — Product Portfolio](screenshot/loan_deposit.png)

---

### 3. Deposit Analysis — Savings Behaviour
Highlights **Total Superannuation ($76.59M)**, **Avg. Saving Accounts ($232.91K)**, **Total Deposits ($2.01bn)**, **Average Deposits by Loyalty Tier** funnel, **Superannuation by Age Group** (`20's` through `50's`), **Deposit Amount Distribution** (`0–200k`, `200k–500k`, `500k–1M`, `1M+`), and **Deposit & Saving Trend by Join Year**.

![Deposit Analysis — Savings Behaviour](screenshot/deposit_analysis.png)

---

### 4. Summary — Risk & Client Insights
Combines **Avg. Risk Score (2.25)**, **Total Business Lending ($2.60bn)**, **Total Property Owned (4.56K)**, **Medium Risk Clients (460)**, and **High Risk Clients (482)** with **Average Risk Score by Fee Structure**, **Business Lending by Nationality**, and Power BI's AI **Key Influencers** visual analyzing factors that decrease or increase Bank Deposits.

![Summary — Risk & Client Insights](screenshot/summary.png)

---

## Python EDA Workflow

Two exploratory notebooks in `python/` (`BankEDA (Version 1).ipynb` and `BankEDA (Version 2).ipynb`) perform statistical profiling and feature engineering prior to Power BI modeling:

- **Data Quality Validation:** Verified **3,000 rows × 25 columns** with **zero null values**.
- **Feature Engineering:**
  - Created an **Income Band** (`Low`, `Mid`, `High`) from `Estimated Income` using `pd.cut`.
  - Parsed `Joined Bank` into datetime for cohort and acquisition trend analysis.
- **Correlation & Scatter Analysis:**
  - Evaluated correlations across `Bank Deposits`, `Saving Accounts`, `Checking Accounts`, `Superannuation Savings`, `Credit Card Balance`, `Bank Loans`, `Business Lending`, and `Properties Owned`.
  - Observed strong positive correlation between `Bank Deposits` and `Saving Accounts`, moderate correlation between `Business Lending` and `Bank Loans`, and near-zero correlation between `Properties Owned` and core banking balances.

---

## Key Performance Breakdowns

### Risk Weighting Distribution
| Risk Weighting | Risk Tier | Records | Portfolio Share |
| :---: | :--- | ---: | ---: |
| **1** | Low Risk | 836 | 27.9% |
| **2** | Low-Moderate Risk | 1,222 | 40.7% |
| **3** | Medium Risk | 460 | 15.3% |
| **4** | High Risk | 322 | 10.7% |
| **5** | Very High Risk | 160 | 5.3% |
| **Total** | **Avg Score: 2.25** | **3,000** | **100.0%** |

### Portfolio by Loyalty Classification
| Loyalty Tier | Records | Share | Total Bank Deposits | Avg. Bank Deposits | Total Bank Loans |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Jade** | 1,331 | 44.37% | $927,143,775 | $696,576.84 | $806,154,507 |
| **Silver** | 767 | 25.57% | $504,963,110 | $658,361.29 | $452,950,275 |
| **Gold** | 585 | 19.50% | $388,664,979 | $664,384.58 | $336,010,213 |
| **Platinum** | 317 | 10.57% | $193,908,717 | $611,699.42 | $179,043,472 |

### Benchmarks by Nationality
| Nationality | Records | Avg. Business Lending | Avg. Bank Deposits | Avg. Bank Loans |
| :--- | ---: | ---: | ---: | ---: |
| **European** | 1,309 | $882,947.76 | $667,658.88 | $594,053.26 |
| **Asian** | 754 | $857,107.45 | $683,437.56 | $578,497.85 |
| **American** | 507 | $832,907.88 | $661,341.73 | $603,605.28 |
| **Australian** | 254 | $894,228.39 | $665,504.38 | $606,921.47 |
| **African** | 176 | $845,587.98 | $687,868.30 | $569,144.54 |

### Account Balances by Fee Structure
| Fee Structure | Records | Checking Accounts | Saving Accounts | Foreign Currency | Avg. Risk Weighting |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **High** | 1,476 | $487.55M | $349.46M | $45.11M | 2.26 |
| **Mid** | 962 | $297.77M | $213.95M | $27.88M | 2.24 |
| **Low** | 562 | $177.96M | $135.32M | $16.66M | 2.23 |

---

## Dataset Schema & Data Dictionary

`data/banking-clients.csv` contains **3,000 rows** and **25 columns**:

<details>
<summary><strong>Click to expand the 25-column Data Dictionary</strong></summary>

| Column | Description |
| :--- | :--- |
| `Client ID` | Client identifier (`2,940` unique IDs across `3,000` records) |
| `Name` | Client full name |
| `Age` | Client age |
| `Location ID` | Branch / geographic location key |
| `Joined Bank` | Onboarding date (`1995-01-03` – `2021-12-31`) |
| `Banking Contact` | Assigned relationship manager |
| `Nationality` | Client nationality (`European`, `Asian`, `American`, `Australian`, `African`) |
| `Occupation` | Client profession / job title |
| `Fee Structure` | Account fee tier (`High`, `Mid`, `Low`) |
| `Loyalty Classification` | Loyalty tier (`Jade`, `Silver`, `Gold`, `Platinum`) |
| `Estimated Income` | Estimated annual income |
| `Superannuation Savings` | Retirement / superannuation savings balance |
| `Amount of Credit Cards` | Number of active credit cards (`1` – `3`) |
| `Credit Card Balance` | Outstanding credit card balance |
| `Bank Loans` | Personal bank loan balance |
| `Bank Deposits` | Total bank deposit balance |
| `Checking Accounts` | Checking account balance |
| `Saving Accounts` | Savings account balance |
| `Foreign Currency Account` | Foreign currency account balance |
| `Business Lending` | Commercial / business loan balance |
| `Properties Owned` | Number of properties owned by the client |
| `Risk Weighting` | Credit risk score (`1` = Lowest, `5` = Highest) |
| `BRId` | Branch reference ID |
| `GenderId` | Gender dimension key (`Female`, `Male`) |
| `IAId` | Investment advisor reference ID |

</details>

---

## Key Business Insights & Recommendations

1. **Lower Risk Weighting Strongly Associates with Lower Deposit Balances:**
   - Per Power BI's **Key Influencers** model, when **Risk Weighting is 1 or less**, average Bank Deposits drop by **~$406.6K** compared to higher-risk/higher-volume borrowing tiers.
   - *Recommendation:* Bundle high-yield savings or term-deposit incentives for low-risk (`Risk Weighting = 1`) clients to deepen share of wallet without adding credit exposure.

2. **Jade Loyalty Tier Anchors Both Assets and Liabilities:**
   - **Jade** represents **44.37% (1,331)** of records and holds **$927.14M** in deposits (highest average at **$696.58K**) alongside **$806.15M** in loans.
   - *Recommendation:* Protect Jade retention with dedicated relationship management while designing upgrade pathways for **Silver (767)** and **Gold (585)** cohorts.

3. **High-Risk Exposure Requires Targeted Monitoring:**
   - **482 records (16.1%)** carry **High Risk** scores (`4` or `5`), alongside **460 Medium Risk** (`3`) records.
   - *Recommendation:* Apply tighter covenant reviews and collateral checks on High-Risk clients holding concurrent **Business Lending** and **Bank Loans**, especially in the **High** fee-structure tier where aggregate balances are largest.

4. **European & Asian Segments Lead Commercial Lending Volume:**
   - **European** clients account for **43.6% (1,309)** of records and **$1.16bn** of total Business Lending, while **Australian** clients record the highest per-client average Business Lending (**$894,228**) and Bank Loans (**$606,921**).
   - *Recommendation:* Expand cross-border FX and commercial treasury products tailored to European and Australian business-lending segments.

---

## Project Structure

```text
banking-risk-analytics/
├── data/
│   └── banking-clients.csv             # Client banking & risk dataset (3,000 rows, 25 columns)
├── python/
│   ├── BankEDA (Version 1).ipynb       # Initial exploratory data analysis notebook
│   └── BankEDA (Version 2).ipynb       # Enhanced EDA, binning, and correlation analysis
├── power bi/
│   └── banking_project.pbix            # 4-page Power BI Desktop dashboard
├── screenshot/
│   ├── home.png                        # Home — Executive Overview
│   ├── loan_deposit.png                # Loan & Deposit — Product Portfolio
│   ├── deposit_analysis.png            # Deposit Analysis — Savings Behaviour
│   └── summary.png                     # Summary — Risk & Client Insights
└── README.md                           # Project documentation & insights
```

---

## How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ali-Arshad-110/banking-risk-analytics.git
   cd banking-risk-analytics
   ```
2. **Run Python EDA:**
   - Open `python/BankEDA (Version 2).ipynb` in Jupyter Notebook or VS Code (`pandas`, `matplotlib`, `seaborn` required) and point the CSV path to `data/banking-clients.csv`.
3. **Open the Power BI Dashboard:**
   - Launch **Microsoft Power BI Desktop** and open `power bi/banking_project.pbix`.
   - If prompted after cloning, go to **Transform data → Data source settings**, relink the source to your local `data/banking-clients.csv`, and click **Refresh**.
   - Navigate between **Home**, **Loan Deposit**, **Deposit Analysis**, and **Summary** using the left sidebar or bottom tabs.

---

## Tools & Skills Demonstrated

- **Tools:** Python (`pandas`, `matplotlib`, `seaborn`), Jupyter Notebook, Microsoft Power BI Desktop, DAX, Power Query
- **Skills:** Exploratory Data Analysis (EDA), Feature Binning, Credit Risk Profiling, AI Key Influencers Analysis, Portfolio Benchmarking, Interactive Dashboard Design
