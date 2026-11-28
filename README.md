# Online Shopping Analytics – End-to-End Data Engineering Project

## 1. Project Overview

This project implements an end-to-end data engineering pipeline for an Online Shopping Analytics platform using **Databricks, PySpark, SQL, dbt and Databricks AI/BI Dashboards**.

The pipeline processes online shopping order data delivered in multiple CSV batches. It ingests raw data, applies data cleaning and transformation, handles incremental processing, performs data quality checks and reconciliation, and produces analytics-ready Gold tables.

The final data is presented through an interactive Databricks AI/BI Dashboard.

### Project Objectives

- Implement Medallion Architecture (Bronze, Silver and Gold).
- Process multiple incoming data batches incrementally.
- Perform data cleaning, validation and deduplication.
- Identify and maintain rejected records.
- Implement transformations using dbt.
- Maintain customer history using SCD Type 2 snapshots.
- Implement Development and Production environments.
- Automate pipeline execution using Databricks Workflows.
- Perform data quality validation and reconciliation.
- Build an analytics dashboard using Gold aggregate tables.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform and orchestration |
| PySpark | Data ingestion and validation notebooks |
| SQL | Data transformations and analytical queries |
| dbt | SQL-based transformation, testing and documentation |
| Delta Lake | Storage format for data tables |
| GitHub | Version control and project management |
| Databricks AI/BI | Analytics dashboard and visualizations |

## 3. Project Architecture

The project follows Medallion Architecture, with dbt managing the SQL transformation layers and Databricks Workflows orchestrating the complete pipeline.

<p align="center">
  <img src="./mermaid-diagram_1795887673648.png" alt="mermaid-diagram" width="500">
</p>

## 4. Data Pipeline Flow

The pipeline follows these major steps:

1. **Source Data:** Online shopping records arrive as CSV batch files.
2. **Bronze Ingestion:** A parameterized Databricks notebook reads the selected batch and adds batch ID, source file and ingestion timestamp.
3. **Silver Baseline Capture:** The existing Development Silver state is captured before processing the new batch.
4. **Development Build:** dbt builds the Development models and executes configured data tests.
5. **Validation and Reconciliation:** A separate notebook compares source, rejected and processed records and checks the resulting Silver data.
6. **Production Build:** After successful validation, dbt builds the Production models and executes configured tests.
7. **Dashboard:** Gold tables provide the data consumed by the Databricks AI/BI Dashboard.

## 5. Medallion Architecture

### Bronze Layer

The Bronze layer stores the ingested source data with additional ingestion metadata.

**Main table:**
- `final_assesment.bronze.orders_raw`

**Responsibilities:**
- Read incoming CSV batches.
- Apply an explicit source schema.
- Add `batch_id`, `source_file` and `ingestion_timestamp`.
- Preserve the ingested source records.
- Prevent duplicate batch ingestion through row-count checks.
- Detect partial ingestion before retrying.

### Silver Layer

The Silver layer contains cleaned, validated and deduplicated order records.

**Main table:**
- `final_assesment.silver.orders_clean`

**Responsibilities:**
- Standardize source fields.
- Validate mandatory fields and business rules.
- Handle duplicate and stale order records.
- Retain valid order records.
- Maintain the latest version of each order.

Rejected records are maintained separately in:

- `final_assesment.bronze.orders_rejected`

### Gold Layer

The Gold layer contains analytics-ready dimensional, fact and aggregate tables.

**Core tables:**

- `dim_customer`
- `dim_product`
- `dim_payment`
- `dim_date`
- `fact_orders`

**Aggregate tables:**

- `agg_monthly_sales`
- `agg_payment_analysis`
- `agg_sales_by_category`
- `agg_sales_by_city`

These tables support business reporting and dashboard visualizations.

## 6. dbt Transformations

The dbt project is organized into the following transformation layers.

### Staging Models

Location: `dbt/models/staging/`

- Prepare source data for downstream transformations.
- Apply data type casting and standardization.
- Filter records using the selected batch ID.

### Intermediate Models

Location: `dbt/models/intermediate/`

- `int_orders_ranked`
- `int_orders_validated`
- `int_orders_deduplicated`
- `int_orders_rejected`
- `int_customers`

These models handle ranking, validation, deduplication, rejected records and customer preparation.

### Core Marts

Location: `dbt/models/marts/core/`

- `silver_orders`
- `dim_customer`
- `dim_product`
- `dim_payment`
- `dim_date`
- `fct_orders`

These models create the cleaned order dataset and dimensional analytical structure.

### Aggregate Marts

Location: `dbt/models/marts/aggregates/`

- `agg_monthly_sales`
- `agg_payment_analysis`
- `agg_sales_by_category`
- `agg_sales_by_city`

These models prepare summarized data for reporting and dashboard consumption.

### Snapshots – SCD Type 2

Location: `dbt/snapshots/`

The `snap_customers` snapshot tracks changes in customer city and state using dbt's check strategy.

It maintains historical customer versions using:
- `dbt_valid_from`
- `dbt_valid_to`

This preserves customer profile history when tracked attributes change.

## 7. Incremental Processing

The pipeline supports initial and subsequent batch processing.

Each incoming batch is identified through a `batch_id` parameter.

The ingestion notebook checks whether the batch has already been loaded, helping prevent duplicate ingestion.

For subsequent batches:

- New orders are identified.
- Existing orders are updated when newer valid records arrive.
- Duplicate and stale records are handled.
- Invalid records are separated into the rejected records table.
- The final Silver dataset is reconciled against the previous baseline.

The pipeline is designed to process additional batches using the same parameterized workflow.

## 8. Data Quality and Reconciliation

A dedicated Databricks notebook performs validation after the dbt Development build.

**Notebook:** `03_validation_reconciliation.ipynb`

The validation process checks:

- Source record count.
- Rejected record count.
- Silver records processed for the current batch.
- Previous Silver unique order count.
- New order IDs.
- Existing order IDs updated.
- Expected final Silver count.
- Actual final Silver count.

### Reconciliation Checks

The notebook verifies:

1. Source reconciliation:

   `Source Records = Rejected Records + Silver Records Processed`

2. Silver reconciliation:

   `Expected Silver Count = Actual Silver Count`

3. Insert and update reconciliation:

   `Silver Records Processed = New Orders + Updated Orders`

### Silver Data Quality Checks

- Unique order IDs.
- Non-null mandatory fields.
- Positive quantities.
- Non-negative prices.
- Other configured validation rules.

The notebook produces concise reconciliation and quality-check reports.

If validation fails, the notebook raises an exception and prevents the Production build from proceeding.

## 9. Development and Production Environments

The project uses separate Development and Production schemas.

**Development:**
- Builds models in `final_assesment.dbt_dev`.
- Runs dbt models and configured tests.
- Provides a separate environment for validating transformations.

**Production:**
- Builds the actual Production models.
- Runs configured dbt tests.
- Publishes the final Silver, Intermediate, Gold and Snapshot objects in their respective schemas.

Production runs only after the Development build and reconciliation validation succeed.

## 10. Workflow Orchestration

The complete pipeline is orchestrated using a Databricks Job named:

`Online_Shopping_Analytics_Pipeline`

### Workflow Task Sequence

| Order | Task | Responsibility |
|---|---|---|
| 1 | `bronze_ingestion` | Ingest the selected CSV batch |
| 2 | `capture_silver_baseline` | Capture the previous Silver state |
| 3 | `dbt_development_build` | Build Development models and run tests |
| 4 | `validation_reconciliation` | Validate and reconcile the processed batch |
| 5 | `dbt_production_build` | Build Production models and run tests |
| 6 | `Final_Dashboard` | Open the analytics dashboard |

Tasks are configured with dependencies so that a failure in an upstream task prevents dependent downstream tasks from proceeding.

The workflow accepts job-level parameters:

- `batch_id`
- `source_path`

This allows different source batches to be processed without changing the notebook code.

## 11. Analytics Dashboard

The final output is presented through a Databricks AI/BI Dashboard named:

**Online Shopping Analytics Dashboard**

### KPI Cards

- Total Net Sales
- Total Orders
- Total Customers
- Total Products

### Visualizations

- Top 10 Cities by Net Sales
- Monthly Sales Trend
- Orders by Payment Method
- Total Orders by Product Category

The dashboard consumes Gold aggregate tables and dimension tables to present business-level insights.

## 12. dbt Documentation and Lineage

dbt documentation is generated using:

```bash
dbt docs generate --vars '{batch_id: Batch_02}'
```

This command is executed from the dbt Studio Commands panel with the appropriate batch variable.

The generated documentation artifacts include:

- `index.html` – Documentation interface.
- `manifest.json` – Model definitions and dependencies.
- `catalog.json` – Database table and column metadata.

The dbt lineage graph helps understand how data flows between sources, staging models, intermediate models and final marts.

## 13. Repository Structure

```text
final_assesment/
│
├── CSV Files/
│   ├── Batch_01_Online_Shopping.csv
│   └── Batch_02_Online_Shopping.csv
│
├── Final Notebooks/
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_capture_silver_baseline.ipynb
│   ├── 03_validation_reconciliation.ipynb
│   ├── Catalog Creation.ipynb
│   └── Clean Tables Prod and Dev.ipynb
│
├── dbt/
│   ├── analyses/
│   ├── macros/
│   ├── models/
│   │   ├── staging/
│   │   ├── intermediate/
│   │   └── marts/
│   │       ├── core/
│   │       └── aggregates/
│   ├── snapshots/
│   ├── tests/
│   ├── dbt_project.yml
│   └── README.md
│
└── README.md
```

## 14. Execution Overview

The pipeline is executed through the configured Databricks Job.

1. Upload the required CSV batch to the configured Databricks Volume.
2. Open the `Online_Shopping_Analytics_Pipeline` Job.
3. Set the `batch_id` parameter.
4. Set the corresponding `source_path`.
5. Run the workflow.
6. Monitor each task and verify successful execution.
7. Review the validation and reconciliation results.
8. Confirm Production models and tests complete successfully.
9. Open the Databricks AI/BI Dashboard to view the updated analytics.

## 15. Project Outcome

This project demonstrates an end-to-end data engineering implementation covering:

- Batch-based data ingestion.
- Medallion Architecture.
- Incremental data processing.
- Data cleaning and rejected-record handling.
- SQL transformations using dbt.
- Dimensional modelling.
- SCD Type 2 historical tracking.
- Data quality testing and reconciliation.
- Development and Production environments.
- Databricks Workflow orchestration.
- dbt documentation and lineage.
- Business analytics and dashboard development.

---

**Project:** Online Shopping Analytics  
**Platform:** Databricks  
**Transformation Framework:** dbt  
**Version Control:** GitHub  
**Architecture:** Medallion Architecture