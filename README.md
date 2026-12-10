# Beyond The Order
### A data-driven business analysis of Talabat Egypt

**DEPI Data Analytics • Round 5**  
**Group:** YAT771A _CAI5_DAT3_G3_DEPI5  
**Instructor:** Amr Ayyad

> Better data. Better decisions. Better delivery.

## Project Idea

Beyond The Order is an educational, end-to-end analytics case study exploring commercial performance, delivery reliability, customer behavior and cancellations in a food-delivery marketplace. We connect Python data preparation with Aiven-hosted PostgreSQL, business-oriented SQL queries and a three-page Power BI report to turn recorded orders into decision-support insights.

## Business Objectives

- Understand order volume, placed and delivered order value, and regional demand.
- Examine fulfillment, delivery duration, traffic, distance and observed driver workload.
- Investigate cancellation patterns and quantify illustrative recovery opportunities.
- Provide a consistent, interactive business intelligence solution, while documenting limitations and data quality.

## Team Members / Roles & Responsibilities

| Team member | Assigned role | Responsibilities |
|---|---|---|
| Magdy Shalby | TBD | TBD |
| Yousif Ayman | TBD | TBD |
| Mai Haleem | TBD | TBD |
| Ahmed Osama | TBD | TBD |
| Asmaa Assaf | TBD | TBD |

Team leader: **TBD — confirm before submission.**

## Data Source & Scope

- Project input datasets: `talabat_orders.csv`, `Customer Info.csv`, `Driver Info.csv`, and `Restaurant Info.csv`. Each supplied file contains 100,000 rows.
- Orders: 1 June 2025 at 10:00 to 16 June 2025 at 10:00; seven Egyptian cities.
- Team order table: 100,000 rows, 30 columns, 14 engineered time fields.
- Supporting tables: Customer, Restaurant and Drivers; intended ID relationships are shown in the ERD.
- Analysis scope: the four supplied CSV files and the observed reporting period.

## Work Plan

| Phase | Work | Output | Status |
|---|---|---|---|
| 1. Business understanding | Questions, scope, KPI definitions | Project charter | Drafted |
| 2. Data preparation | Profiling, timestamps, duplicate/null checks, derived fields | Python notebook, CSV tables | Evidence supplied |
| 3. Database | SSL connection, upload, relational schema | Aiven PostgreSQL, ERD | Evidence supplied; keys pending validation |
| 4. SQL | 31 business questions across eight sections | SQL script | Evidence supplied; live results to confirm |
| 5. BI | Measures, visualizations and filters | Three Power BI report pages | Evidence supplied; Import Mode confirmed; DAX validation pending |
| 6. Storytelling | Business findings, recommendations and presentation | PPTX, reports, infographic | Drafted |
| 7. Submission | Assign owners, remove secrets, test links | Public repository and project link | Pending |

## Technical Architecture

```mermaid
flowchart LR
    A[Four input CSVs] --> B[Python / Jupyter]
    B --> C[Aiven PostgreSQL]
    C --> D[SQL business queries]
    C --> E[Power BI - Import Mode]
    D --> F[Business insights]
    E --> F
```

Tools: pandas, Jupyter Notebook, SQLAlchemy, psycopg2, Aiven PostgreSQL, SQL and Power BI. Power BI uses Import Mode, confirmed by the team. Database changes require a dataset refresh.

## KPIs

Independent baseline calculations from the supplied team `talabat_orders.csv`; clear report filters and reconcile actual DAX measures before submission.

| Metric | Baseline | Definition |
|---|---:|---|
| Placed orders | 100,000 | Distinct Order_ID |
| Placed order value | EGP 26,892,573.36 | SUM(Total_Price), all statuses |
| Delivered order value | EGP 22,917,382.88 | SUM(Total_Price), delivered only |
| Cancelled order value | EGP 2,616,705.91 | SUM(Total_Price), cancelled only |
| Average order value | EGP 268.93 | Placed value / placed orders |
| Delivered rate | 85.20% | Delivered / placed |
| Cancellation rate | 9.81% | Cancelled / placed |
| In-transit rate | 4.99% | In transit / placed |
| Average delivery duration | 37.55 min | Delivered orders only |
| P90 delivery duration | 51 min | 90th percentile, delivered only |
| Within 45 minutes | 75.73% | Delivered within illustrative target / delivered |
| Observed customers | 9,000 | Distinct User_ID |
| Repeat ordering rate | 99.97% | IDs with at least two placed orders / distinct IDs in window |

The 45-minute threshold is an analytical assumption, not a verified company SLA. Recorded order value is not platform revenue, and repeat ordering is not long-term retention.

## SQL Analysis

The supplied `SQL` addresses 31 questions in eight sections: business/operational overview, demand/customer behavior, commercial performance, driver supply/workload, delivery challenges, fleet/driver optimization, cancellation impact and strategic recommendations. Techniques include CTEs, joins, conditional aggregation, window functions, percentiles and weighted rankings.

## Power BI Report

1. **Executive Overview** — order volume, value, AOV, customer IDs, cancellations, delivery duration, city and restaurant performance, payment and time trends.
2. **Delivery, Drivers & Traffic** — delivery duration, traffic, distance, observed driver workload, vehicle comparisons and target attainment.
3. **Customers & Cancellations** — observed repeat ordering, cancelled orders, city/hour comparisons and descriptive decomposition tree.

Insert exact Power BI screenshots and the authorized report link here after verification. Do not publish precise customer locations or database credentials.

## Key Findings & Recommendations

- 9,812 recorded cancellations represent EGP 2.617 million in associated order value. Investigate cancellation reasons and evaluate controlled recovery pilots.
- Giza has the highest observed cancellation rate (10.27%), compared with 9.81% overall. A separate proposed Q31 weighted city-priority model ranks Zagazig first; validate the weights and do not conflate the two rankings.
- 20,674 delivered orders exceed the illustrative 45-minute threshold. Gather stage-level timestamps before attributing delays.
- Traffic, vehicle and demand differences are small. Avoid causal claims, forced staffing changes or major investment decisions without better evidence.
- A 20% recovery of cancelled order value would correspond to about EGP 523,341 in potentially delivered order value, not revenue or profit. This is an assumption-based scenario.

## Limitations & Validation

The observed period is short and begins/ends on partial days. Non-delivered orders contain delivery timestamps. Supporting dimension CSVs contain repeated IDs, so actual database key uniqueness and join cardinality must be verified. Driver vehicle and coordinates may be order-specific. DAX formulas and live database state have not been independently validated. No machine learning was required or claimed.

## Project Files

The following is the intended final folder structure, not a claim that every file has already been published:

```text
beyond-the-order-talabat-analytics/
├── README.md
├── documentation/
│   ├── 01_Project_Documentation.pdf
│   ├── 02_Executive_Business_Report.pdf
│   ├── 03_Presentation_Speaker_Guide.pdf
│   └── 04_Project_Registers.xlsx
├── python/              # Beyond_The_Order_Python and Beyond_The_Order_SQL (sanitized)
├── sql/                 # SQL and validation checks
├── power-bi/            # authorized PBIX or report link
├── presentation/        # final PPTX / PDF
├── infographic/         # PNG / PDF
├── assets/              # ERD, Data Flow and safe report screenshots
└── data/                # schema and CSVs only if permitted
```

**Final DEPI project link:** [Insert accessible project folder or approved link before submission]  
**Team GitHub repository URL:** [Insert new public repository URL]  
**Power BI report:** [Insert authorized report link if available]

**Presentation:**  https://docs.google.com/presentation/d/1Wau2X3IMfBi0xWo23WBCRw2XZ6O2t01t/edit?usp=sharing&ouid=109907423736233296709&rtpof=true&sd=true

## Reproducibility & Security

1. Obtain the four project input CSVs through an authorized channel. Retain the supplied files unchanged.
2. Run the preparation notebook using the four project CSVs; document transformations.
3. Set up the PostgreSQL database and use environment variables or a secure secret manager; never publish credentials. Rotate any previously exposed password.
4. Validate IDs and table counts, then execute SQL against the validated schema. Avoid repeated append loads and check for multiplying joins.
5. Open Power BI Desktop, use an authorized connection, confirm measure definitions, refresh the imported data as appropriate, and verify totals.
6. Review the presentation and reports, finalize team responsibilities, and test repository/project links while signed out.

Academic use only. Talabat is referenced for educational purposes; this project is not affiliated with or endorsed by Talabat.
