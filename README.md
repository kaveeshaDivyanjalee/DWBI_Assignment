# TheLook Ecommerce: Data Warehousing & Business Intelligence

An end-to-end BI solution built for **IT3021 Data Warehousing and Business Intelligence** at SLIIT. Raw multi-source ecommerce data goes through SSIS ETL into a star-schema data warehouse, is exposed through an SSAS cube, explored with Excel OLAP, and reported through Power BI.

**Pipeline:** CSV / SQL Server / Excel → SSIS Staging → Ecommerce_DW (SQL Server) → SSAS Cube → Excel OLAP → Power BI Service

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Dataset](#dataset)
3. [Architecture](#architecture)
4. [Data Warehouse Design](#data-warehouse-design)
5. [ETL with SSIS](#etl-with-ssis)
6. [SSAS Cube](#ssas-cube)
7. [OLAP Operations in Excel](#olap-operations-in-excel)
8. [Power BI Reports](#power-bi-reports)
9. [Challenges & Lessons Learned](#challenges--lessons-learned)
10. [Tech Stack](#tech-stack)
11. [Repository Structure](#repository-structure)
12. [How to Run](#how-to-run)
13. [Author](#author)

---

## Project Overview

The project was done in two phases.

| Phase | Focus | What was built |
|---|---|---|
| **Phase 1** | Data Engineering & Data Warehousing | Source preparation, staging DB, star schema, 8 SSIS packages, SCD Type 2, accumulating fact table |
| **Phase 2** | Business Intelligence & Analytics | SSAS multidimensional cube, Excel OLAP operations, 4 Power BI reports published to Power BI Service |

---

## Dataset

**TheLook Ecommerce** is a synthetic dataset of a fictitious online clothing retailer, originally created by Google's Looker team. It is OLTP-style transactional data, so it has no ready-made fact or dimension tables.

- Source: [Kaggle: mustafakeser4 / Looker Ecommerce BigQuery Dataset](https://www.kaggle.com/datasets/mustafakeser4/looker-ecommerce-bigquery-dataset)
- Time coverage: 2019 to 2024
- 7 CSV files: `users`, `orders`, `order_items`, `products`, `inventory_items`, `events`, `distribution_centers`

### Data sources (3 source types)

| Source type | Files | Used for |
|---|---|---|
| CSV flat files | `users.csv`, `events.csv`, `distribution_centers.csv` | Dim_Customer, Dim_Geography, Dim_DistributionCenter, Fact_WebEvents |
| SQL Server OLTP DB (`Ecommerce_Source_DB`) | `orders`, `order_items`, `products`, `inventory_items` | Fact_OrderItems, Dim_Product |
| Excel file | `product_category_hierarchy.xlsx` (88 rows, created manually) | Adds the `sub_category` level to Dim_Product |

### Source ER diagram

![Source ER Diagram](images/01_source_er_diagram.png)

---

## Architecture

```
 SOURCE LAYER            STAGING             DATA WAREHOUSE          BI / REPORTING
┌──────────────┐      ┌────────────┐      ┌──────────────────┐     ┌────────────────┐
│ CSV files    │      │            │      │ Ecommerce_DW     │     │ SSAS Cube      │
│ SQL Server   │ ───► │ Ecommerce_ │ ───► │ 5 Dimensions     │ ──► │ Excel OLAP     │
│ Excel file   │ SSIS │ Staging    │ SSIS │ 2 Fact tables    │     │ Power BI       │
└──────────────┘      └────────────┘      └──────────────────┘     └────────────────┘
```

Three databases are used:

- `Ecommerce_Source_DB`: raw OLTP tables
- `Ecommerce_Staging`: staging tables that mirror the sources
- `Ecommerce_DW`: the star-schema data warehouse

---

## Data Warehouse Design

A **star schema** with 5 dimensions and 2 fact tables.

![Star Schema](images/02_star_schema.png)

### Dimensions

| Table | Notes |
|---|---|
| `Dim_Date` | Generated for 2019 to 2024 (2,192 rows) |
| `Dim_Customer` | **SCD Type 2** on city, state, country |
| `Dim_Product` | Enriched with `sub_category` from the Excel hierarchy file |
| `Dim_Geography` | Conformed dimension shared by both fact tables |
| `Dim_DistributionCenter` | Fulfilment centres with a derived `region` column |

### Fact tables

| Table | Grain | Key measures |
|---|---|---|
| `Fact_OrderItems` | One row per order line item | `sale_price`, `cost`, `profit_margin`, `txn_process_time_hours` |
| `Fact_WebEvents` | One row per web event | `event_count` |

### Slowly Changing Dimension (Type 2)

`Dim_Customer` tracks history using the SSIS Slowly Changing Dimension transformation:

| Attribute type | Columns |
|---|---|
| Historical (Type 2) | city, state, country, postal_code |
| Changing (Type 1) | email, age, traffic_source |
| Fixed | first_name, last_name, gender |

Each version of a customer is tracked with `effective_date`, `expiry_date` and `is_current_row`.

### Accumulating fact table

`Fact_OrderItems` tracks the lifecycle of an order item:

- `accm_txn_create_time`: set when the row is first loaded
- `accm_txn_complete_time`: starts as `NULL`, updated later by a separate SSIS package
- `txn_process_time_hours`: `DATEDIFF(HOUR, create_time, complete_time)`

### Hierarchies

- **Date:** Year → Quarter → Month → Day
- **Product:** Department → Category → Sub-Category → Product Name
- **Geography:** Country → State → City

---

## ETL with SSIS

Eight SSIS packages, run in dimension-before-fact order.

| # | Package | What it does |
|---|---|---|
| 01 | `01_Load_Staging.dtsx` | Extracts all 7 sources into `Ecommerce_Staging` |
| 02 | `02_Load_Dim_DistCenter.dtsx` | Loads distribution centres and derives `region` |
| 03 | `03_Load_Dim_Geography.dtsx` | Union All of users and events locations, sort and de-duplicate, derive region |
| 04 | `04_Load_Dim_Product.dtsx` | Merge Join of products with the Excel hierarchy file |
| 05 | `05_Load_Dim_Customer_SCD.dtsx` | SCD Type 2 load |
| 06 | `06_Load_Fact_OrderItems.dtsx` | 5 sequential Lookups, derived measures, load |
| 07 | `07_Load_Fact_WebEvents.dtsx` | 3 Lookups, load |
| 08 | `08_Accumulating_Update.dtsx` | Loads `txn_completions.csv` to staging, then updates completion time and process hours |

### Transformations used

Flat File / OLE DB / Excel Sources, Data Conversion, Derived Column, Union All, Sort, Merge Join, Lookup, Slowly Changing Dimension, OLE DB Destination, Execute SQL Task.

### Staging row counts

| Table | Rows |
|---|---|
| stg_users | 200,000 |
| stg_orders | 250,452 |
| stg_order_items | 363,518 |
| stg_products | 58,240 |
| stg_inventory_items | 981,410 |
| stg_events | 2,431,963 |
| stg_distribution_centers | 10 |

### Data warehouse row counts

| Table | Rows |
|---|---|
| Dim_Date | 2,192 |
| Dim_Customer | 100,000 |
| Dim_Geography | 10,147 |
| Dim_DistributionCenter | 10 |
| Dim_Product | 223,974 |
| Fact_OrderItems | 2,204,944 |
| Fact_WebEvents | 2,431,963 |

### Fact_OrderItems pipeline

![Fact_OrderItems Data Flow](images/03_fact_orderitems_dataflow.png)

### SCD Type 2 pipeline

![SCD Type 2 Data Flow](images/04_scd_type2_dataflow.png)

---

## SSAS Cube

An SSAS **Multidimensional** cube named `Ecommerce_Cube`, built in Visual Studio on top of `Ecommerce_DW`.

- **Measure groups:** Fact Order Items (Sale Price, Cost, Profit Margin, Txn Process Time Hours) and Fact Web Events (Event Count)
- **Dimensions:** Dim Date, Dim Customer, Dim Product, Dim Geography, Dim Distribution Center
- **Hierarchies:** Calendar Hierarchy, Product Hierarchy, Geography Hierarchy

![Cube Browser](images/05_cube_browser.png)

---

## OLAP Operations in Excel

Excel was connected live to the SSAS cube (Data → Get Data → From Analysis Services) and used to demonstrate all five OLAP operations.

| Operation | Demonstration |
|---|---|
| **Roll-Up** | Collapsed Calendar Hierarchy to show total sales per year |
| **Drill-Down** | Expanded Year → Quarter → Month |
| **Slice** | Department slicer set to Women |
| **Dice** | Department = Women and Year = 2022 |
| **Pivot** | Years as rows, departments as columns |

![Excel Drill-Down](images/06_excel_drilldown.png)
![Excel Pivot](images/07_excel_pivot.png)

---

## Power BI Reports

Power BI Desktop was connected to `Ecommerce_DW` (Import mode) and the reports were published to **Power BI Service**.

| Report | Description |
|---|---|
| **Report 1: Matrix** | Department and category as rows, years as columns, sale price and profit margin as values with subtotals |
| **Report 2: Cascading Slicers** | Department slicer filters the category slicer, with a bar chart and a line chart |
| **Report 3: Drill-Down** | Year → Quarter → Month → Day on a column chart |
| **Report 4: Drill-Through** | Right-click a department bar to open a detail page of products |

![Power BI Matrix](images/08_powerbi_matrix.png)
![Power BI Service](images/09_powerbi_service.png)

---

## Challenges & Lessons Learned

- **Unicode vs non-unicode mismatches:** SSIS Data Conversion needed careful handling (`DT_STR` vs `DT_WSTR`) between flat files and SQL Server columns.
- **Date formats:** Source dates carried a timezone suffix, so they were imported as text and converted in SSIS before the Date lookup.
- **Large IDs:** `user_id` values in events overflowed a four-byte integer, which led to changing the lookup data types.
- **OLE DB Command limits:** Passing the same column to two parameters was not possible, so the accumulating update was redesigned as a staging table plus an Execute SQL Task.
- **Reloading cleanly:** `TRUNCATE` fails on tables referenced by foreign keys, so a delete-then-reseed approach was used when reloading.
- **SSAS client compatibility:** The Visual Studio Analysis Services extension had to match the SQL Server 2025 instance.

**Main takeaway:** a good dashboard starts long before Power BI. It depends on clean staging data, correct dimension relationships, a well-defined fact grain and a properly processed cube.

---

## Tech Stack

`SQL Server` · `SSIS` · `SSAS (Multidimensional)` · `Power BI` · `Excel PivotTables` · `T-SQL` · `Star Schema` · `SCD Type 2` · `ETL` · `OLAP`

---

## Repository Structure

```
.
├── README.md
├── images/                      # Screenshots used in this README
├── DataWarehouse/               # Ecommerce_DW backup (.bak) and create-table scripts
├── SSIS/                        # Ecommerce_ETL SSIS project (8 packages)
├── CubeProject/                 # Ecommerce_Cube SSAS project
├── Excel/                       # Excel workbook with OLAP operations
├── PowerBI/                     # .pbix report file
└── Documents/                   # Assignment 1 and 2 reports (PDF)
```

---

## How to Run

1. Download the dataset from Kaggle and place the CSV files in a local data folder.
2. Create the three databases (`Ecommerce_Source_DB`, `Ecommerce_Staging`, `Ecommerce_DW`) and run the table-creation script for `Ecommerce_DW`.
3. Import `orders`, `order_items`, `products` and `inventory_items` into `Ecommerce_Source_DB`.
4. Open the SSIS project in Visual Studio, update the connection managers, and run packages **01 → 08** in order.
5. Open the SSAS project, set the deployment server, then **Deploy** and **Process** the cube.
6. Connect Excel or Power BI to the cube or the data warehouse.

**Requirements:** SQL Server (with SSIS and SSAS), Visual Studio with the Integration Services and Analysis Services Projects extensions, Excel, Power BI Desktop.

---

## Author

**H. Kaveesha Divyanjalee**
BSc (Hons) in Information Technology (Data Science), Sri Lanka Institute of Information Technology (SLIIT)

- GitHub: [kaveeshaDivyanjalee](https://github.com/kaveeshaDivyanjalee)
- Portfolio: [kaveesha-portfolio-live.vercel.app](https://kaveesha-portfolio-live.vercel.app/)

*Module: IT3021 Data Warehousing and Business Intelligence, SLIIT*
