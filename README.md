🚀 Azure End-to-End Data Engineering Project

Technologies: Azure Data Factory | Azure Data Lake Gen2 | Azure Databricks | PySpark | Azure Synapse Analytics | Power BI

This project demonstrates a complete modern data engineering pipeline built on Microsoft Azure, covering Bronze → Silver → Gold layers with ETL/ELT processing using Apache Spark and Azure services.

📌 Project Overview

This project implements a full data engineering solution including:
✔ Data ingestion using Azure Data Factory
✔ Staging data into Bronze layer on ADLS Gen2
✔ Data cleaning & transformation using Azure Databricks (PySpark) → Silver Layer
✔ Data warehousing using Azure Synapse Analytics → Gold Layer
✔ Reporting using Power BI
✔ Real-time + batch pipeline
✔ End-to-end automation
✔ CI/CD-ready architecture





🏗️ Solution Architecture
1️⃣ Data Ingestion (Bronze Layer)

API / CSV data ingested into Azure Data Lake Gen2

ADF used to:

Create linked services

Schedule ingestion pipelines

Move raw data to Bronze container

Output: Raw data stored as-is in ADLS.

2️⃣ Data Transformation (Silver Layer) – Databricks / PySpark

Steps implemented in Databricks notebooks:

✔ Data cleaning
✔ Removing nulls, duplicates
✔ Schema standardization
✔ Applying business rules
✔ Partitioning by date
✔ Writing optimized Parquet files

Output: Refined and clean data stored in Silver container.

3️⃣ Data Warehouse (Gold Layer) – Azure Synapse Analytics

Inside Synapse:

✔ Created SQL Dedicated Pool
✔ Created External Tables
✔ Loaded Gold Layer using OPENROWSET / COPY INTO
✔ Designed star-schema tables for analytics

Output: Analytical tables ready for reporting.

4️⃣ Data Visualization – Power BI

Connected Synapse to Power BI

Built dashboards for insights
