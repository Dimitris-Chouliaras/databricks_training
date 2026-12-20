# Databricks Medallion Lakehouse Pipeline

An end-to-end Data Engineering pipeline built on **Databricks** following the **Medallion Architecture (Bronze → Silver → Gold)**, using **PySpark**, **Spark SQL**, **Delta Lake**, and **Unity Catalog**.

## Tech Stack
* **Platform:** Databricks (Serverless Compute & Unity Catalog)
* **Processing:** PySpark & Spark SQL
* **Storage:** Delta Lake
* **Orchestration:** Databricks Jobs (Workflows)

## Architecture Overview
1. **Bronze Layer (`01_bronze/`):** Metadata-driven ingestion of raw CRM and ERP CSV files into Delta tables.
2. **Silver Layer (`02_silver/`):** Table-level cleaning and standardization (dynamic string trimming, null handling, date casting, business rule fixes, and schema enforcement).
3. **Gold Layer (`03_gold/`):** Analytics-ready **Star Schema** (`dim_customers`, `dim_products`, `fact_sales`) built with Spark SQL, data integration across sources, and surrogate keys (`ROW_NUMBER()`).

## Pipeline Orchestration
The entire workflow is orchestrated via a **Databricks Job DAG**, executing independent Silver transformations and Gold dimensions in parallel before building the final `fact_sales` table.

![Databricks Job Pipeline](assets/jobs_and_pipeline.png)

## Repository Structure
```text
├── 01_bronze/          # Raw CSV to Delta ingestion notebook
├── 02_silver/          # Data cleaning & transformation notebooks
├── 03_gold/            # Star Schema (Dimensions & Fact) notebooks
├── datasets/           # Source CRM & ERP CSV datasets
├── assets/             # Pipeline screenshots & visuals
└── README.md
