<div align="center">

<img src="assets/banner.svg" width="100%" alt="Olist Marketplace Analytics">

<img src="https://img.shields.io/badge/MySQL-0f766e?style=flat-square" alt="MySQL">
<img src="https://img.shields.io/badge/Power_BI-0f766e?style=flat-square" alt="Power BI">
<img src="https://img.shields.io/badge/Python-0f766e?style=flat-square" alt="Python">
<img src="https://img.shields.io/badge/pandas-0f766e?style=flat-square" alt="pandas">

</div>

I used SQL (CTEs, window functions, stored procedures) to answer business questions about the Brazilian Olist marketplace, then built a 5-page Power BI report for the KPIs.

## Key questions

| Question | Script |
| --- | --- |
| Which categories drive most of the revenue? | `03_revenue_analysis.sql` (Pareto) |
| Who are our most valuable customers? | `04_customer_rfm.sql` (RFM with window functions) |
| Where do deliveries go wrong, and does it hurt reviews? | `05_delivery_analysis.sql` |
| Which sellers underperform? | `06_seller_performance.sql` |
| Do customers come back? | `07_cohort_analysis.sql` |

## Key findings

Every number below comes from the query outputs in [`results/`](results).

| Finding | Source |
| --- | --- |
| The top 10 product categories bring in **62.4%** of item sales (top 5: 39.7%), led by health & beauty and watches & gifts. | `03_revenue_q2.csv` |
| Delivered-order revenue rose **53.6%** in Nov 2017 (Black Friday month), then fell **26.9%** in Dec 2017. | `03_revenue_q1.csv` |
| São Paulo (SP) generated **R$5.77M** from 40,500 orders, about 2.8× the next state (RJ). | `03_revenue_q4.csv` |
| Delivery takes **12.5 days** on average, 9.3 of them in shipping. **8.1%** of orders arrive after the estimate. | `05_delivery_q1.csv`, `05_delivery_q4.csv` |
| Late orders average a **2.57** review score, against **4.29** for on-time orders. | `05_delivery_q5.csv` |
| Northern and north-eastern states have long waits: Roraima averages 29.3 days (41 orders) and Alagoas has a 23.9% late rate. | `05_delivery_q3.csv` |
| 386 sellers flagged as underperforming average a **17.1%** cancellation rate and a 1.94 review score, against 0.25% and 4.27 for average sellers. These two measures also define the tier, and many of these sellers have very few orders. | `06_sellers_q2.csv` |

**Note on RFM:** only about 3% of customers ordered more than once, so the frequency score splits tied one-time buyers arbitrarily. Segment sizes can change between runs and should not be read as firm.

## The report

<div align="center">
<img src="powerbi/image.png" width="90%" alt="Power BI executive summary page">
</div>

The report has five pages: Executive Summary, Customer Intelligence, Delivery Performance, Category Details (drill-through) and Seller Performance. The model and measures are described in the [Power BI notes](powerbi/README.md), and the report file is [`Dashboard.pbix`](Dashboard.pbix).

## SQL used

| Technique | Where it is used |
| --- | --- |
| CTEs (`WITH`) | Revenue, RFM, cohorts |
| Window functions (`RANK`, `DENSE_RANK`, `LAG`, `ROW_NUMBER`, `NTILE`) | RFM scoring, seller ranking, MoM growth |
| Multi-table joins (up to 4 tables) | Revenue, RFM, delivery, sellers |
| Subqueries and `CASE WHEN` | Pareto cut-off, segmentation |
| Date functions | Cohorts, delivery timing |
| Stored procedures and indexes | Reusable KPI reports, query speed |

## About the data

[Olist Brazilian E-Commerce (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): **99,441 orders**, 112,650 order items, 3,095 sellers, Sep 2016 to Oct 2018. The download has 9 CSV files; this project uses 8 (geolocation is left out).

## Folder guide

```text
olist-ecommerce-analytics/
├── sql/              01_schema_setup to 08_stored_procedures
├── data/             Olist CSVs (see data/README.md)
├── results/          CSV output of every analysis query
├── powerbi/          Dashboard guide + screenshots
├── Dashboard.pbix    Power BI report
├── load_data.py      Loads the CSVs into the database
└── run_analysis.py   Runs the SQL files and saves results/
```

## Run it yourself

```bash
pip install pandas mysql-connector-python
export MYSQL_PASSWORD="your_password"   # Windows PowerShell: $env:MYSQL_PASSWORD="your_password"

mysql -u root -p < sql/01_schema_setup.sql
python load_data.py
python run_analysis.py
```

## Author

Built by [Amit Kumar Behera](https://github.com/akbehera07-debug).
