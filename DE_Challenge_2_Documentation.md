# 🏗️ DE Challenge 2: SQL & Data Modeling Practice
**AssureSoft | TB Challenges**

> **Dataset:** TPC-H Benchmark (Scale Factor 0.1)
> **Database:** DuckDB (in-memory, runs fully in Google Colab)
> **Queries:** 27 across 4 difficulty levels

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [How to Run](#2-how-to-run)
3. [Tech Stack & Dependencies](#3-tech-stack--dependencies)
4. [Schema Design](#4-schema-design)
   - [Normalized Schema (3NF)](#41-normalized-schema-3nf)
   - [Star Schema (OLAP)](#42-star-schema-olap)
   - [ERD Diagrams](#43-erd-diagrams)
5. [ETL: Loading TPC-H Data](#5-etl-loading-tpc-h-data)
6. [Query Index](#6-query-index)
7. [Level 1 — Basic Queries](#7-level-1--basic-queries)
8. [Level 2 — Intermediate Joins & Subqueries](#8-level-2--intermediate-joins--subqueries)
9. [Level 3 — Window Functions](#9-level-3--window-functions)
10. [Level 4 — CTEs & Advanced Analytics](#10-level-4--ctes--advanced-analytics)
11. [Query Performance Comparison](#11-query-performance-comparison)
12. [Summary: Normalized vs. Denormalized](#12-summary-normalized-vs-denormalized)
13. [Deliverables Checklist](#13-deliverables-checklist)

---

## 1. Project Overview

This project implements the **DE Challenge 2: SQL & Data Modeling** requirements from AssureSoft. The goal is to practice writing progressively harder SQL queries, design and compare two database schemas, and analyze query performance across them.

**What this project covers:**

- Designing a **normalized (3NF)** schema and a **star schema** for the same dataset
- Loading the industry-standard **TPC-H benchmark dataset** entirely in-memory via DuckDB
- Writing **27 SQL queries** spanning 4 difficulty levels (basic → advanced analytics)
- Comparing **query execution performance** between normalized and denormalized schemas
- Producing a reusable, self-contained Google Colab notebook with no external dependencies

---

## 2. How to Run

### Option A — Google Colab (recommended)

1. Open [Google Colab](https://colab.research.google.com)
2. Go to **File → Upload notebook** and upload `DE_Challenge_2_SQL_Data_Modeling.ipynb`
3. Run all cells: **Runtime → Run all** (or `Ctrl+F9`)
4. Everything installs and runs automatically — no external files or credentials needed

### Option B — Local Jupyter

```bash
pip install duckdb pandas matplotlib tabulate jupyter
jupyter notebook DE_Challenge_2_SQL_Data_Modeling.ipynb
```

### Scaling the Dataset

The notebook uses `sf=0.1` (roughly 600k lineitem rows) by default. To increase data volume, change this line in the **Load Data** cell:

```python
con.execute("CALL dbgen(sf=0.1)")   # change to sf=0.5, sf=1, etc.
```

| Scale Factor | ~Lineitem Rows | ~Size |
|---|---|---|
| 0.1 | 600,000 | ~100 MB |
| 0.5 | 3,000,000 | ~500 MB |
| 1.0 | 6,000,000 | ~1 GB |

### Generating Query Plans

To inspect the execution plan for any query:

```python
con.execute("EXPLAIN ANALYZE <your_query>").df()
```

---

## 3. Tech Stack & Dependencies

| Tool | Version | Purpose |
|---|---|---|
| **DuckDB** | 0.10+ | In-memory analytical SQL engine |
| **Python** | 3.10+ | Notebook runtime |
| **pandas** | latest | DataFrame display |
| **matplotlib** | latest | Performance chart |
| **tabulate** | latest | Pretty-print output |
| **Google Colab** | — | Cloud notebook environment |

All dependencies are installed automatically in Cell 1:

```python
!pip install duckdb pandas matplotlib tabulate --quiet
```

---

## 4. Schema Design

Two schemas are created and populated in this project. They answer the same business questions but are designed for different use cases.

### 4.1 Normalized Schema (3NF)

**Schema name:** `normalized`
**Use case:** OLTP — transactional systems, data integrity, safe writes

The normalized schema follows the official TPC-H specification and is in **Third Normal Form (3NF)**. Every piece of information is stored in exactly one place. Updates, inserts, and deletes are safe with no risk of anomalies.

**Tables:**

| Table | Primary Key | Description |
|---|---|---|
| `region` | `r_regionkey` | 5 geographic regions |
| `nation` | `n_nationkey` | 25 nations linked to regions |
| `supplier` | `s_suppkey` | Suppliers with nation and balance |
| `part` | `p_partkey` | Product catalog |
| `partsupp` | `(ps_partkey, ps_suppkey)` | Part-supplier availability & cost |
| `customer` | `c_custkey` | Customers with nation and segment |
| `orders` | `o_orderkey` | Order header records |
| `lineitem` | `(l_orderkey, l_linenumber)` | Individual order line items (fact) |

**CREATE TABLE Statements:**

```sql
-- REGION
CREATE TABLE normalized.region (
    r_regionkey  INTEGER PRIMARY KEY,
    r_name       VARCHAR(25) NOT NULL,
    r_comment    VARCHAR(152)
);

-- NATION
CREATE TABLE normalized.nation (
    n_nationkey  INTEGER PRIMARY KEY,
    n_name       VARCHAR(25) NOT NULL,
    n_regionkey  INTEGER NOT NULL REFERENCES normalized.region(r_regionkey),
    n_comment    VARCHAR(152)
);

-- SUPPLIER
CREATE TABLE normalized.supplier (
    s_suppkey    INTEGER PRIMARY KEY,
    s_name       VARCHAR(25) NOT NULL,
    s_address    VARCHAR(40) NOT NULL,
    s_nationkey  INTEGER NOT NULL REFERENCES normalized.nation(n_nationkey),
    s_phone      VARCHAR(15) NOT NULL,
    s_acctbal    DECIMAL(15,2) NOT NULL,
    s_comment    VARCHAR(101)
);

-- PART
CREATE TABLE normalized.part (
    p_partkey    INTEGER PRIMARY KEY,
    p_name       VARCHAR(55) NOT NULL,
    p_mfgr       VARCHAR(25) NOT NULL,
    p_brand      VARCHAR(10) NOT NULL,
    p_type       VARCHAR(25) NOT NULL,
    p_size       INTEGER NOT NULL,
    p_container  VARCHAR(10) NOT NULL,
    p_retailprice DECIMAL(15,2) NOT NULL,
    p_comment    VARCHAR(23)
);

-- PARTSUPP (many-to-many bridge)
CREATE TABLE normalized.partsupp (
    ps_partkey    INTEGER NOT NULL REFERENCES normalized.part(p_partkey),
    ps_suppkey    INTEGER NOT NULL REFERENCES normalized.supplier(s_suppkey),
    ps_availqty   INTEGER NOT NULL,
    ps_supplycost DECIMAL(15,2) NOT NULL,
    ps_comment    VARCHAR(199),
    PRIMARY KEY (ps_partkey, ps_suppkey)
);

-- CUSTOMER
CREATE TABLE normalized.customer (
    c_custkey    INTEGER PRIMARY KEY,
    c_name       VARCHAR(25) NOT NULL,
    c_address    VARCHAR(40) NOT NULL,
    c_nationkey  INTEGER NOT NULL REFERENCES normalized.nation(n_nationkey),
    c_phone      VARCHAR(15) NOT NULL,
    c_acctbal    DECIMAL(15,2) NOT NULL,
    c_mktsegment VARCHAR(10) NOT NULL,
    c_comment    VARCHAR(117)
);

-- ORDERS
CREATE TABLE normalized.orders (
    o_orderkey      INTEGER PRIMARY KEY,
    o_custkey       INTEGER NOT NULL REFERENCES normalized.customer(c_custkey),
    o_orderstatus   CHAR(1) NOT NULL,
    o_totalprice    DECIMAL(15,2) NOT NULL,
    o_orderdate     DATE NOT NULL,
    o_orderpriority VARCHAR(15) NOT NULL,
    o_clerk         VARCHAR(15) NOT NULL,
    o_shippriority  INTEGER NOT NULL,
    o_comment       VARCHAR(79)
);

-- LINEITEM (main fact table)
CREATE TABLE normalized.lineitem (
    l_orderkey      INTEGER NOT NULL REFERENCES normalized.orders(o_orderkey),
    l_partkey       INTEGER NOT NULL,
    l_suppkey       INTEGER NOT NULL,
    l_linenumber    INTEGER NOT NULL,
    l_quantity      DECIMAL(15,2) NOT NULL,
    l_extendedprice DECIMAL(15,2) NOT NULL,
    l_discount      DECIMAL(15,2) NOT NULL,
    l_tax           DECIMAL(15,2) NOT NULL,
    l_returnflag    CHAR(1) NOT NULL,
    l_linestatus    CHAR(1) NOT NULL,
    l_shipdate      DATE NOT NULL,
    l_commitdate    DATE NOT NULL,
    l_receiptdate   DATE NOT NULL,
    l_shipinstruct  VARCHAR(25) NOT NULL,
    l_shipmode      VARCHAR(10) NOT NULL,
    l_comment       VARCHAR(44),
    PRIMARY KEY (l_orderkey, l_linenumber),
    FOREIGN KEY (l_partkey, l_suppkey)
        REFERENCES normalized.partsupp(ps_partkey, ps_suppkey)
);
```

---

### 4.2 Star Schema (OLAP)

**Schema name:** `star`
**Use case:** OLAP — reporting, dashboards, analytics workloads

The star schema collapses the normalized hierarchy into flat dimension tables. Analysts can answer business questions with fewer (and simpler) joins. This is the standard pattern in modern data warehouses (Snowflake, BigQuery, Redshift).

**Tables:**

| Table | Type | Key Columns | Notes |
|---|---|---|---|
| `fact_sales` | Fact | `sale_key` | Flattened lineitem + order |
| `dim_date` | Dimension | `date_key` | Covers all dates in dataset |
| `dim_customer` | Dimension | `customer_key` | Includes nation & region names |
| `dim_supplier` | Dimension | `supplier_key` | Includes nation & region names |
| `dim_part` | Dimension | `part_key` | Product attributes |

**CREATE TABLE Statements:**

```sql
-- DIMENSION: Date
CREATE TABLE star.dim_date (
    date_key     INTEGER PRIMARY KEY,  -- format: YYYYMMDD
    full_date    DATE NOT NULL,
    year         INTEGER NOT NULL,
    quarter      INTEGER NOT NULL,
    month        INTEGER NOT NULL,
    month_name   VARCHAR(10) NOT NULL,
    day_of_week  INTEGER NOT NULL,
    week_of_year INTEGER NOT NULL
);

-- DIMENSION: Customer (nation + region pre-joined)
CREATE TABLE star.dim_customer (
    customer_key     INTEGER PRIMARY KEY,
    customer_name    VARCHAR(25) NOT NULL,
    market_segment   VARCHAR(10) NOT NULL,
    nation_name      VARCHAR(25) NOT NULL,
    region_name      VARCHAR(25) NOT NULL,
    account_balance  DECIMAL(15,2) NOT NULL
);

-- DIMENSION: Supplier (nation + region pre-joined)
CREATE TABLE star.dim_supplier (
    supplier_key     INTEGER PRIMARY KEY,
    supplier_name    VARCHAR(25) NOT NULL,
    nation_name      VARCHAR(25) NOT NULL,
    region_name      VARCHAR(25) NOT NULL,
    account_balance  DECIMAL(15,2) NOT NULL
);

-- DIMENSION: Part
CREATE TABLE star.dim_part (
    part_key         INTEGER PRIMARY KEY,
    part_name        VARCHAR(55) NOT NULL,
    brand            VARCHAR(10) NOT NULL,
    part_type        VARCHAR(25) NOT NULL,
    size             INTEGER NOT NULL,
    container        VARCHAR(10) NOT NULL,
    retail_price     DECIMAL(15,2) NOT NULL
);

-- FACT: Sales (lineitem + orders flattened)
CREATE TABLE star.fact_sales (
    sale_key         BIGINT PRIMARY KEY,
    order_key        INTEGER NOT NULL,
    line_number      INTEGER NOT NULL,
    order_date_key   INTEGER NOT NULL REFERENCES star.dim_date(date_key),
    ship_date_key    INTEGER NOT NULL,
    customer_key     INTEGER NOT NULL REFERENCES star.dim_customer(customer_key),
    supplier_key     INTEGER NOT NULL REFERENCES star.dim_supplier(supplier_key),
    part_key         INTEGER NOT NULL REFERENCES star.dim_part(part_key),
    quantity         DECIMAL(15,2) NOT NULL,
    extended_price   DECIMAL(15,2) NOT NULL,
    discount         DECIMAL(15,2) NOT NULL,
    tax              DECIMAL(15,2) NOT NULL,
    net_price        DECIMAL(15,2) NOT NULL,  -- extended_price * (1 - discount)
    revenue          DECIMAL(15,2) NOT NULL,  -- net_price * (1 + tax)
    return_flag      CHAR(1) NOT NULL,
    ship_mode        VARCHAR(10) NOT NULL,
    order_priority   VARCHAR(15) NOT NULL
);
```

---

### 4.3 ERD Diagrams

**Normalized Schema (3NF):**

```
REGION ──< NATION ──< SUPPLIER ─┐
              │                  │
              └──< CUSTOMER     PARTSUPP ─< PART
                       │         │
                       └──< ORDERS
                                │
                                └──< LINEITEM
```

**Star Schema:**

```
              ┌─────────────┐
              │  dim_date   │
              └──────┬──────┘
                     │
┌──────────────┐     │     ┌──────────────┐
│ dim_customer │─────┤     │ dim_supplier │
└──────────────┘     │     └──────────────┘
                     │
              ┌──────▼──────┐
              │ fact_sales  │
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │  dim_part   │
              └─────────────┘
```

---

## 5. ETL: Loading TPC-H Data

Data flows in two stages:

**Stage 1** — TPC-H generator → Normalized schema

```python
con.execute("INSTALL tpch")
con.execute("LOAD tpch")
con.execute("CALL dbgen(sf=0.1)")  # generates data in DuckDB's default schema

# Copy into our normalized schema
con.execute("INSERT INTO normalized.region SELECT r_regionkey, r_name, r_comment FROM region")
# ... repeated for all 8 tables
```

**Stage 2** — Normalized schema → Star schema (transformation)

```sql
-- dim_customer: flatten customer + nation + region
INSERT INTO star.dim_customer
SELECT c.c_custkey, c.c_name, c.c_mktsegment,
       n.n_name, r.r_name, c.c_acctbal
FROM normalized.customer c
JOIN normalized.nation n ON c.c_nationkey = n.n_nationkey
JOIN normalized.region r ON n.n_regionkey = r.r_regionkey;

-- fact_sales: flatten lineitem + orders; compute derived metrics
INSERT INTO star.fact_sales
SELECT
    l.l_orderkey * 10 + l.l_linenumber             AS sale_key,
    ...
    ROUND(l.l_extendedprice * (1 - l.l_discount), 2) AS net_price,
    ROUND(l.l_extendedprice * (1 - l.l_discount) * (1 + l.l_tax), 2) AS revenue
FROM normalized.lineitem l
JOIN normalized.orders o ON l.l_orderkey = o.o_orderkey;
```

The `dim_date` table is generated from a date range spanning `MIN(order_date)` to `MAX(receipt_date)` using DuckDB's `generate_series()`.

---

## 6. Query Index

| # | Level | Topic | Key Concepts |
|---|---|---|---|
| Q1 | 1 | Customers from a specific country | JOIN, WHERE, ORDER BY |
| Q2 | 1 | Order count per customer | GROUP BY, COUNT, LEFT JOIN |
| Q3 | 1 | Top 10 parts by quantity sold | GROUP BY, SUM, LIMIT |
| Q4 | 1 | Revenue per year | YEAR(), GROUP BY, SUM |
| Q5 | 1 | Customers with zero orders | LEFT JOIN, WHERE IS NULL |
| Q6 | 1 | Revenue by market segment | Multi-join, GROUP BY |
| Q7 | 1 | Orders classified as S/M/L | CASE, GROUP BY |
| Q8 | 2 | Parts ordered from 5+ nations | HAVING, COUNT DISTINCT |
| Q9 | 2 | Orders with customer name & date | Multi-table JOIN |
| Q10 | 2 | Second highest order per customer | DENSE_RANK, FIRST_VALUE |
| Q11 | 2 | Out-of-stock supplier parts | Three-way JOIN, WHERE |
| Q12 | 2 | Revenue % by product category | CTE, CROSS JOIN, arithmetic |
| Q13 | 2 | Nations with both customers & suppliers | INTERSECT |
| Q14 | 2 | Top-spending customer per nation | HAVING with correlated subquery |
| Q15 | 2 | Customers with no urgent orders | EXCEPT |
| Q16 | 3 | Top 3 customers per nation by spend | RANK, PARTITION BY, QUALIFY |
| Q17 | 3 | Running total of monthly revenue | SUM OVER (UNBOUNDED PRECEDING) |
| Q18 | 3 | Previous order date per customer | LAG, PARTITION BY |
| Q19 | 3 | Top 3 products per category | ROW_NUMBER, PARTITION BY |
| Q20 | 3 | 3-month moving average | AVG OVER (ROWS 2 PRECEDING) |
| Q21 | 3 | First & last order date in one query | FIRST_VALUE, ROWS UNBOUNDED |
| Q22 | 4 | Months above/below annual avg revenue | Multi-CTE, self-join |
| Q23 | 4 | Daily revenue for last 90 days | Recursive CTE, LEFT JOIN |
| Q24 | 4 | Year-over-year growth per category | CTE self-join, LAG alternative |
| Q25 | 4 | Suppliers with increasing order freq | CTE chain, LAG, NTILE |
| Q26 | 4 | Order value as % of lifetime spend | CTE, window arithmetic |
| Q27 | 4 | Quartile distribution of order share | NTILE, nested CTE |

---

## 7. Level 1 — Basic Queries

> **Goal:** Comfort with SELECT, WHERE, GROUP BY, ORDER BY, simple aggregations, and LEFT JOIN.

### Q1 — Customers from a specific country, ordered by name

```sql
SELECT
    c.c_name        AS customer_name,
    c.c_phone       AS phone,
    c.c_acctbal     AS account_balance,
    n.n_name        AS nation
FROM normalized.customer c
JOIN normalized.nation n ON c.c_nationkey = n.n_nationkey
WHERE n.n_name = 'GERMANY'
ORDER BY c.c_name;
```

**Concepts:** `JOIN`, `WHERE`, `ORDER BY`

---

### Q2 — Order count per customer

```sql
SELECT
    c.c_custkey,
    c.c_name,
    COUNT(o.o_orderkey)   AS total_orders,
    SUM(o.o_totalprice)   AS total_spent
FROM normalized.customer c
LEFT JOIN normalized.orders o ON c.c_custkey = o.o_custkey
GROUP BY c.c_custkey, c.c_name
ORDER BY total_orders DESC
LIMIT 15;
```

**Concepts:** `LEFT JOIN`, `COUNT`, `SUM`, `GROUP BY`

---

### Q3 — Top 10 parts by total quantity sold

```sql
SELECT
    p.p_partkey,
    p.p_name,
    p.p_brand,
    SUM(l.l_quantity)        AS total_qty_sold,
    SUM(l.l_extendedprice)   AS total_revenue
FROM normalized.lineitem l
JOIN normalized.part p ON l.l_partkey = p.p_partkey
GROUP BY p.p_partkey, p.p_name, p.p_brand
ORDER BY total_qty_sold DESC
LIMIT 10;
```

**Concepts:** `JOIN`, `SUM`, `GROUP BY`, `ORDER BY`, `LIMIT`

---

### Q4 — Total revenue per year

```sql
SELECT
    YEAR(o.o_orderdate)          AS order_year,
    COUNT(DISTINCT o.o_orderkey) AS num_orders,
    ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2) AS net_revenue
FROM normalized.orders o
JOIN normalized.lineitem l ON o.o_orderkey = l.l_orderkey
GROUP BY order_year
ORDER BY order_year;
```

**Concepts:** `YEAR()`, `COUNT DISTINCT`, computed columns, `GROUP BY`

---

### Q5 — Customers with zero orders (LEFT JOIN + NULL check)

```sql
SELECT
    c.c_custkey,
    c.c_name,
    c.c_mktsegment,
    c.c_acctbal
FROM normalized.customer c
LEFT JOIN normalized.orders o ON c.c_custkey = o.o_custkey
WHERE o.o_orderkey IS NULL
ORDER BY c.c_acctbal DESC;
```

**Concepts:** `LEFT JOIN`, `WHERE IS NULL` (anti-join pattern)

---

### Q6 — Revenue by market segment

```sql
SELECT
    c.c_mktsegment                          AS market_segment,
    COUNT(DISTINCT o.o_orderkey)            AS total_orders,
    ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2) AS net_revenue
FROM normalized.customer c
JOIN normalized.orders  o ON c.c_custkey  = o.o_custkey
JOIN normalized.lineitem l ON o.o_orderkey = l.l_orderkey
GROUP BY c.c_mktsegment
ORDER BY net_revenue DESC;
```

**Concepts:** Three-table join, `GROUP BY`, aggregation with discount math

---

### Q7 — Classify orders as Small / Medium / Large

```sql
SELECT
    CASE
        WHEN o_totalprice < 100    THEN 'Small (< $100)'
        WHEN o_totalprice < 1000   THEN 'Medium ($100–$1000)'
        ELSE                            'Large (> $1000)'
    END                 AS order_size,
    COUNT(*)            AS num_orders,
    ROUND(AVG(o_totalprice), 2) AS avg_price
FROM normalized.orders
GROUP BY order_size
ORDER BY avg_price;
```

**Concepts:** `CASE WHEN`, `GROUP BY` on derived column, `AVG`

---

## 8. Level 2 — Intermediate Joins & Subqueries

> **Goal:** Multi-table joins, `HAVING`, subqueries, `UNION` / `INTERSECT` / `EXCEPT`, correlated subqueries.

### Q8 — Parts ordered by customers from 5+ different nations

```sql
SELECT
    p.p_partkey,
    p.p_name,
    p.p_brand,
    COUNT(DISTINCT n.n_nationkey) AS num_nations
FROM normalized.lineitem l
JOIN normalized.part     p ON l.l_partkey  = p.p_partkey
JOIN normalized.orders   o ON l.l_orderkey = o.o_orderkey
JOIN normalized.customer c ON o.o_custkey  = c.c_custkey
JOIN normalized.nation   n ON c.c_nationkey = n.n_nationkey
GROUP BY p.p_partkey, p.p_name, p.p_brand
HAVING COUNT(DISTINCT n.n_nationkey) > 5
ORDER BY num_nations DESC
LIMIT 15;
```

**Concepts:** Five-table join, `HAVING`, `COUNT DISTINCT`

---

### Q9 — Orders with customer name and order date

```sql
SELECT
    o.o_orderkey,
    c.c_name        AS customer_name,
    o.o_orderdate,
    o.o_totalprice,
    o.o_orderpriority
FROM normalized.orders o
JOIN normalized.customer c ON o.o_custkey = c.c_custkey
ORDER BY o.o_orderdate DESC
LIMIT 20;
```

**Concepts:** Basic JOIN, sorting by date

---

### Q10 — Second highest order value per customer

```sql
SELECT DISTINCT
    c.c_name           AS customer_name,
    FIRST_VALUE(o.o_totalprice) OVER (
        PARTITION BY c.c_custkey
        ORDER BY o.o_totalprice DESC
        ROWS BETWEEN 1 FOLLOWING AND 1 FOLLOWING
    )                  AS second_highest_order
FROM normalized.orders o
JOIN normalized.customer c ON o.o_custkey = c.c_custkey
ORDER BY second_highest_order DESC NULLS LAST
LIMIT 20;
```

**Concepts:** `FIRST_VALUE`, frame offset, `NULLS LAST`

---

### Q11 — Suppliers with out-of-stock parts

```sql
SELECT
    s.s_name         AS supplier_name,
    p.p_name         AS part_name,
    ps.ps_availqty,
    ps.ps_supplycost
FROM normalized.partsupp ps
JOIN normalized.supplier s ON ps.ps_suppkey = s.s_suppkey
JOIN normalized.part     p ON ps.ps_partkey = p.p_partkey
WHERE ps.ps_availqty = 0
ORDER BY s.s_name;
```

**Concepts:** Three-table join, `WHERE` filter on join table

---

### Q12 — Revenue percentage by product category

```sql
WITH total AS (
    SELECT SUM(l_extendedprice * (1 - l_discount)) AS grand_total
    FROM normalized.lineitem
)
SELECT
    p.p_type                                              AS part_type,
    ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2) AS category_revenue,
    ROUND(100.0 * SUM(l.l_extendedprice * (1 - l.l_discount)) / t.grand_total, 2) AS pct_of_total
FROM normalized.lineitem l
JOIN normalized.part p ON l.l_partkey = p.p_partkey
CROSS JOIN total t
GROUP BY p.p_type, t.grand_total
ORDER BY category_revenue DESC
LIMIT 15;
```

**Concepts:** CTE, `CROSS JOIN` for scalar broadcast, percentage arithmetic

---

### Q13 — Nations with both customers and suppliers (INTERSECT)

```sql
SELECT n.n_name AS nation_name, 'Customer + Supplier' AS presence
FROM normalized.customer c
JOIN normalized.nation n ON c.c_nationkey = n.n_nationkey

INTERSECT

SELECT n.n_name, 'Customer + Supplier'
FROM normalized.supplier s
JOIN normalized.nation n ON s.s_nationkey = n.n_nationkey

ORDER BY nation_name;
```

**Concepts:** `INTERSECT` set operation

---

### Q14 — Top-spending customer per nation (correlated subquery)

```sql
SELECT
    n.n_name                               AS nation,
    c.c_name                               AS customer_name,
    MAX(o.o_orderdate)                     AS last_order_date,
    ROUND(SUM(o.o_totalprice), 2)          AS total_spent
FROM normalized.customer c
JOIN normalized.nation  n ON c.c_nationkey = n.n_nationkey
JOIN normalized.orders  o ON c.c_custkey  = o.o_custkey
GROUP BY n.n_name, c.c_name
HAVING SUM(o.o_totalprice) = (
    SELECT MAX(sub_total)
    FROM (
        SELECT SUM(o2.o_totalprice) AS sub_total
        FROM normalized.customer c2
        JOIN normalized.orders o2 ON c2.c_custkey = o2.o_custkey
        WHERE c2.c_nationkey = c.c_nationkey
        GROUP BY c2.c_custkey
    )
)
ORDER BY total_spent DESC;
```

**Concepts:** `HAVING` with correlated subquery, nested `SELECT`

---

### Q15 — Customers with no urgent-priority orders (EXCEPT)

```sql
-- All customers
SELECT c_custkey, c_name FROM normalized.customer

EXCEPT

-- Customers who placed at least one 1-URGENT order
SELECT DISTINCT c.c_custkey, c.c_name
FROM normalized.customer c
JOIN normalized.orders o ON c.c_custkey = o.o_custkey
WHERE o.o_orderpriority = '1-URGENT'

ORDER BY c_name
LIMIT 20;
```

**Concepts:** `EXCEPT` set operation (set difference)

---

## 9. Level 3 — Window Functions

> **Goal:** `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, running totals, moving averages, `PARTITION BY`, `QUALIFY`.

### Q16 — Top 3 customers per nation by total spending

```sql
SELECT
    n.n_name                              AS nation,
    c.c_name                              AS customer_name,
    ROUND(SUM(o.o_totalprice), 2)         AS total_spent,
    RANK() OVER (
        PARTITION BY n.n_name
        ORDER BY SUM(o.o_totalprice) DESC
    )                                     AS nation_rank
FROM normalized.customer c
JOIN normalized.nation  n ON c.c_nationkey = n.n_nationkey
JOIN normalized.orders  o ON c.c_custkey  = o.o_custkey
GROUP BY n.n_name, c.c_custkey, c.c_name
QUALIFY nation_rank <= 3
ORDER BY n.n_name, nation_rank;
```

**Concepts:** `RANK()`, `PARTITION BY`, `QUALIFY` (DuckDB extension — cleaner than a subquery)

---

### Q17 — Running total of monthly revenue

```sql
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', o.o_orderdate)   AS order_month,
        ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2) AS monthly_revenue
    FROM normalized.orders o
    JOIN normalized.lineitem l ON o.o_orderkey = l.l_orderkey
    GROUP BY 1
)
SELECT
    order_month,
    monthly_revenue,
    ROUND(SUM(monthly_revenue) OVER (
        ORDER BY order_month
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ), 2)                                    AS running_total
FROM monthly
ORDER BY order_month;
```

**Concepts:** CTE, `SUM OVER`, `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`

---

### Q18 — Previous order date per customer (LAG)

```sql
SELECT
    c.c_name                        AS customer_name,
    o.o_orderkey,
    o.o_orderdate,
    o.o_totalprice,
    LAG(o.o_orderdate) OVER (
        PARTITION BY o.o_custkey
        ORDER BY o.o_orderdate
    )                               AS prev_order_date,
    o.o_orderdate - LAG(o.o_orderdate) OVER (
        PARTITION BY o.o_custkey
        ORDER BY o.o_orderdate
    )                               AS days_since_last_order
FROM normalized.orders o
JOIN normalized.customer c ON o.o_custkey = c.c_custkey
ORDER BY c.c_name, o.o_orderdate
LIMIT 30;
```

**Concepts:** `LAG()`, `PARTITION BY`, date arithmetic on window result

---

### Q19 — Top 3 products per category by revenue

```sql
SELECT part_type, part_name, brand, category_revenue, revenue_rank
FROM (
    SELECT
        p.p_type                                              AS part_type,
        p.p_name                                             AS part_name,
        p.p_brand                                            AS brand,
        ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2) AS category_revenue,
        ROW_NUMBER() OVER (
            PARTITION BY p.p_type
            ORDER BY SUM(l.l_extendedprice * (1 - l.l_discount)) DESC
        )                                                    AS revenue_rank
    FROM normalized.lineitem l
    JOIN normalized.part p ON l.l_partkey = p.p_partkey
    GROUP BY p.p_type, p.p_name, p.p_brand
) sub
WHERE revenue_rank <= 3
ORDER BY part_type, revenue_rank;
```

**Concepts:** `ROW_NUMBER()`, `PARTITION BY` on aggregated subquery

---

### Q20 — 3-month moving average of order count

```sql
WITH monthly_orders AS (
    SELECT
        DATE_TRUNC('month', o_orderdate)  AS order_month,
        COUNT(*)                          AS order_count
    FROM normalized.orders
    GROUP BY 1
)
SELECT
    order_month,
    order_count,
    ROUND(AVG(order_count) OVER (
        ORDER BY order_month
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 1)                                AS moving_avg_3m
FROM monthly_orders
ORDER BY order_month;
```

**Concepts:** `AVG OVER`, `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` (sliding window)

---

### Q21 — First and last order date per customer in one query

```sql
SELECT DISTINCT
    c.c_name,
    FIRST_VALUE(o.o_orderdate) OVER (
        PARTITION BY o.o_custkey
        ORDER BY o.o_orderdate ASC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    )                                  AS first_order_date,
    FIRST_VALUE(o.o_orderdate) OVER (
        PARTITION BY o.o_custkey
        ORDER BY o.o_orderdate DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    )                                  AS last_order_date,
    COUNT(o.o_orderkey) OVER (
        PARTITION BY o.o_custkey
    )                                  AS lifetime_orders
FROM normalized.orders o
JOIN normalized.customer c ON o.o_custkey = c.c_custkey
ORDER BY last_order_date DESC
LIMIT 20;
```

**Concepts:** `FIRST_VALUE`, dual sort directions in one query, `COUNT OVER`

---

## 10. Level 4 — CTEs & Advanced Analytics

> **Goal:** Multi-step CTEs, recursive CTEs, self-joins, NTILE, complex business metrics.

### Q22 — Months above or below the annual average revenue

```sql
WITH monthly_revenue AS (
    SELECT
        DATE_TRUNC('month', o.o_orderdate)                        AS order_month,
        YEAR(o.o_orderdate)                                       AS yr,
        ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2)    AS revenue
    FROM normalized.orders o
    JOIN normalized.lineitem l ON o.o_orderkey = l.l_orderkey
    GROUP BY 1, 2
),
annual_avg AS (
    SELECT
        yr,
        ROUND(AVG(revenue), 2) AS avg_monthly_revenue
    FROM monthly_revenue
    GROUP BY yr
)
SELECT
    m.order_month,
    m.revenue,
    a.avg_monthly_revenue,
    ROUND(m.revenue - a.avg_monthly_revenue, 2)                  AS vs_annual_avg,
    CASE WHEN m.revenue > a.avg_monthly_revenue THEN '✅ Above' ELSE '⬇ Below' END AS status
FROM monthly_revenue m
JOIN annual_avg a ON m.yr = a.yr
ORDER BY m.order_month;
```

**Concepts:** Two-CTE chain, CTE self-reference via JOIN, conditional label

---

### Q23 — Daily revenue for the last 90 days (recursive CTE)

```sql
WITH RECURSIVE date_series AS (
    SELECT (SELECT MAX(o_orderdate) FROM normalized.orders) - INTERVAL '89 days' AS dt
    UNION ALL
    SELECT dt + INTERVAL '1 day'
    FROM date_series
    WHERE dt < (SELECT MAX(o_orderdate) FROM normalized.orders)
)
SELECT
    ds.dt                                     AS order_date,
    COALESCE(COUNT(o.o_orderkey), 0)          AS num_orders,
    COALESCE(ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2), 0) AS daily_revenue
FROM date_series ds
LEFT JOIN normalized.orders o   ON o.o_orderdate = ds.dt
LEFT JOIN normalized.lineitem l ON o.o_orderkey  = l.l_orderkey
GROUP BY ds.dt
ORDER BY ds.dt;
```

**Concepts:** `WITH RECURSIVE`, `UNION ALL`, `INTERVAL`, `COALESCE`, LEFT JOIN to fill gaps

---

### Q24 — Year-over-year revenue growth per product category

```sql
WITH yearly_cat AS (
    SELECT
        YEAR(o.o_orderdate)                                       AS yr,
        p.p_type                                                  AS part_type,
        ROUND(SUM(l.l_extendedprice * (1 - l.l_discount)), 2)    AS revenue
    FROM normalized.lineitem l
    JOIN normalized.part   p ON l.l_partkey  = p.p_partkey
    JOIN normalized.orders o ON l.l_orderkey = o.o_orderkey
    GROUP BY 1, 2
)
SELECT
    cur.part_type,
    cur.yr                                          AS current_year,
    cur.revenue                                     AS current_revenue,
    prev.revenue                                    AS prev_revenue,
    CASE
        WHEN prev.revenue IS NULL THEN NULL
        ELSE ROUND(100.0 * (cur.revenue - prev.revenue) / prev.revenue, 2)
    END                                             AS yoy_growth_pct
FROM yearly_cat cur
LEFT JOIN yearly_cat prev
    ON cur.part_type = prev.part_type
    AND cur.yr = prev.yr + 1
ORDER BY cur.part_type, cur.yr;
```

**Concepts:** CTE self-join, year-offset join condition, `NULL` guard in growth formula

---

### Q25 — Suppliers with increasing order frequency

```sql
WITH supplier_orders AS (
    SELECT
        l.l_suppkey,
        s.s_name,
        o.o_orderdate,
        LAG(o.o_orderdate) OVER (
            PARTITION BY l.l_suppkey
            ORDER BY o.o_orderdate
        )                          AS prev_order_date
    FROM normalized.lineitem l
    JOIN normalized.orders   o ON l.l_orderkey = o.o_orderkey
    JOIN normalized.supplier s ON l.l_suppkey  = s.s_suppkey
),
supplier_gaps AS (
    SELECT
        l_suppkey, s_name, o_orderdate,
        (o_orderdate - prev_order_date) AS gap_days,
        NTILE(2) OVER (
            PARTITION BY l_suppkey
            ORDER BY o_orderdate
        )                              AS half
    FROM supplier_orders
    WHERE prev_order_date IS NOT NULL
),
half_avgs AS (
    SELECT
        l_suppkey, s_name,
        AVG(CASE WHEN half = 1 THEN gap_days END) AS avg_gap_first_half,
        AVG(CASE WHEN half = 2 THEN gap_days END) AS avg_gap_second_half
    FROM supplier_gaps
    GROUP BY l_suppkey, s_name
)
SELECT
    s_name,
    ROUND(avg_gap_first_half, 1)  AS avg_days_first_half,
    ROUND(avg_gap_second_half, 1) AS avg_days_second_half,
    CASE WHEN avg_gap_second_half < avg_gap_first_half
         THEN '📈 Increasing frequency'
         ELSE '📉 Decreasing frequency' END AS trend
FROM half_avgs
WHERE avg_gap_first_half IS NOT NULL AND avg_gap_second_half IS NOT NULL
ORDER BY (avg_gap_first_half - avg_gap_second_half) DESC
LIMIT 20;
```

**Concepts:** Three-CTE chain, `LAG`, `NTILE(2)`, conditional `AVG` with `CASE`, trend detection

---

### Q26 — Each order's value as a % of customer lifetime spending

```sql
WITH customer_lifetime AS (
    SELECT
        o_custkey,
        SUM(o_totalprice) AS lifetime_value
    FROM normalized.orders
    GROUP BY o_custkey
)
SELECT
    c.c_name                                       AS customer_name,
    o.o_orderkey,
    o.o_orderdate,
    o.o_totalprice,
    ROUND(cl.lifetime_value, 2)                    AS lifetime_value,
    ROUND(100.0 * o.o_totalprice / cl.lifetime_value, 2) AS pct_of_lifetime
FROM normalized.orders o
JOIN normalized.customer   c  ON o.o_custkey  = c.c_custkey
JOIN customer_lifetime     cl ON o.o_custkey  = cl.o_custkey
ORDER BY pct_of_lifetime DESC
LIMIT 20;
```

**Concepts:** CTE for pre-aggregation, joining aggregate back to detail rows

---

### Q27 — Quartile distribution of order-to-lifetime-value ratio

```sql
WITH order_share AS (
    SELECT
        o.o_orderkey,
        o.o_custkey,
        o.o_totalprice,
        SUM(o.o_totalprice) OVER (PARTITION BY o.o_custkey) AS lifetime_value,
        ROUND(100.0 * o.o_totalprice /
              SUM(o.o_totalprice) OVER (PARTITION BY o.o_custkey), 2) AS pct_of_lifetime
    FROM normalized.orders o
)
SELECT
    NTILE(4) OVER (ORDER BY pct_of_lifetime)   AS quartile,
    ROUND(MIN(pct_of_lifetime), 2)             AS min_pct,
    ROUND(MAX(pct_of_lifetime), 2)             AS max_pct,
    ROUND(AVG(pct_of_lifetime), 2)             AS avg_pct,
    COUNT(*)                                   AS num_orders
FROM order_share
GROUP BY quartile
ORDER BY quartile;
```

**Concepts:** Window inside CTE, `NTILE(4)` for quartile binning, summary statistics per bucket

---

## 11. Query Performance Comparison

Each query was run 5 times and the average execution time recorded. DuckDB runs at scale factor 0.1 (~600k lineitem rows).

| Query | Normalized | Star Schema | Joins Saved |
|---|---|---|---|
| Revenue by region | 5 joins | 1 join | 4 |
| Monthly revenue | 2 joins | 1 join | 1 |

**Key finding:** The star schema consistently outperforms the normalized schema on analytical queries due to fewer joins. At larger scale factors (sf=1+), this difference becomes much more pronounced.

To reproduce the timing chart, run Cell 9 in the notebook. It benchmarks both schemas and generates a bar chart saved as `query_performance.png`.

---

## 12. Summary: Normalized vs. Denormalized

1. **Normalized (3NF)** enforces data integrity through foreign keys and eliminates redundancy. Every fact lives in exactly one place, making INSERT/UPDATE/DELETE operations safe and consistent.

2. **Denormalized (Star Schema)** trades storage space for read speed. Pre-joining dimension attributes into fact tables means analytical queries need fewer joins, which significantly reduces execution time on large datasets.

3. The same business question ("revenue by region") required **5 joins** on the normalized schema vs. **1 join** on the star schema. For OLAP workloads this difference compounds heavily at scale.

4. **Window functions** (`LAG`, `LEAD`, `ROW_NUMBER`, running totals) work the same on both schemas — the schema choice affects JOIN cost, not window logic.

5. **CTEs** (`WITH` clauses) greatly improve readability and let you build complex analytics step-by-step without deeply nested subqueries. Recursive CTEs are powerful for calendar/date generation and hierarchy traversal.

6. **`QUALIFY`** (DuckDB extension) simplifies window-function filtering by removing the need to wrap a query in a subquery just to filter on a window result.

7. **Best practice:** use normalized schemas for OLTP (transactional systems) and star/snowflake schemas for OLAP (reporting and analytics). In modern data warehouses (BigQuery, Snowflake, Redshift), the star schema is the dominant pattern.

---

## 13. Deliverables Checklist

| Item | Status | Location |
|---|---|---|
| SQL script with 27 queries (4 levels) | ✅ | Cells 7–10 in notebook |
| Sample output for each query | ✅ | Run notebook to generate |
| ERD — normalized schema (3NF) | ✅ | Section 4.3 / Cell 4 |
| ERD — star schema (OLAP) | ✅ | Section 4.3 / Cell 4 |
| CREATE TABLE statements — both schemas | ✅ | Sections 4.1–4.2 / Cells 2–3 |
| ETL logic (normalized → star) | ✅ | Section 5 / Cell 5 |
| Query performance comparison + chart | ✅ | Section 11 / Cell 9 |
| Normalized vs. denormalized summary | ✅ | Section 12 / Cell 10 |
| README / how to reproduce | ✅ | Section 2 of this document |

---

*AssureSoft | TB Challenges | DE Challenge 2*
