# CPG Sales Analytics (Power BI)

End-to-end BI pet project: **SQL Server (Docker) → star schema → Power BI semantic model → DAX time intelligence → Row-Level Security**.

Built as a portfolio piece for a BI / Data Analyst role in the CPG (FMCG) domain. All data is **synthetic** (generated for this project).

## Stack

- SQL Server 2022 in Docker, T-SQL (same engine as Azure SQL)
- Power BI Desktop and Service, Import mode (VertiPaq)
- DAX, Power Query
- Row-Level Security (regional roles)

## Data model

Star schema, one-to-many, single-direction filtering. `dim_date` is marked as the date table.

```
dim_product  ─┐
dim_customer ─┼──▶  fact_sales   (~20k rows, 2024–2025)
dim_date     ─┘
```

- `fact_sales` is kept thin: foreign keys + numeric measures (`quantity`, `sales_amount`, `cost_amount`)
- descriptive attributes live in dimensions (`category`, `brand`, `channel`, `region`, calendar attributes)

## Measures (DAX)

```dax
Total Sales = SUM ( fact_sales[sales_amount] )

Margin % =
DIVIDE ( [Total Sales] - SUM ( fact_sales[cost_amount] ), [Total Sales] )

Sales LY =
IF (
    HASONEVALUE ( dim_date[year] ),
    CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( dim_date[full_date] ) )
)

YoY % =
IF (
    HASONEVALUE ( dim_date[year] ),
    DIVIDE ( [Total Sales] - [Sales LY], [Sales LY] )
)
```

Time-intelligence measures are guarded with `HASONEVALUE`: on grand-total rows the year context contains more than one year, "previous year" is undefined there, and an unguarded `SAMEPERIODLASTYEAR` produces a misleading total (e.g. +99% YoY while both years actually declined). The guard returns BLANK instead.

## Row-Level Security

Role **`West only`**, defined as a DAX filter `'dim_customer'[region] = "West"`, validated with **View as** in Power BI Desktop: the role sees only its region across every visual, while time intelligence keeps working inside the reduced filter context.

Notes learned hands-on:

- in the Service, RLS restricts data only for users with **Viewer** permission; workspace Admins, Members and Contributors bypass it
- **Publish to web does not support RLS-enabled reports** (and is a tenant setting controlled by the Fabric admin), so a public demo copy must have roles removed and must only ever contain non-sensitive data

## Repository layout

```
CPG_Sales_Analytics.pbix     Power BI report (Import mode, opens standalone)
sql/cpg_demo_azuresql.sql    T-SQL script: schema + synthetic data
```

The `.pbix` uses Import mode, so it opens in Power BI Desktop without any database. The SQL script is included to rebuild the source from scratch.

## Reproduce the source database

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=<YourStrong!Passw0rd>" \
  -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
```

1. Connect with Azure Data Studio or SSMS (`localhost,1433`, user `sa`)
2. `CREATE DATABASE cpg_demo;` and switch to it
3. Run `sql/cpg_demo_azuresql.sql`
4. In Power BI Desktop: Get Data → SQL Server → `localhost,1433`, database `cpg_demo`, **Import**

## Design decisions

- **Import over DirectQuery**: small dataset, full DAX surface, VertiPaq compression and speed; DirectQuery is reserved for data too large for memory or near-real-time needs
- **Measures over calculated columns** for all business logic: single definition, correct recalculation in every filter context
- **Thin fact / wide dimensions**: descriptive attributes belong in dimensions, the fact stays at transaction grain
