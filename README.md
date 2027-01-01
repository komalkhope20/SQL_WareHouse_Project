# SQL Data Warehouse and Analytics Project

[![Built with Data With Baraa](https://img.shields.io/badge/Built_with-Data_With_Baraa-F5B301?style=for-the-badge)](https://github.com/DataWithBaraa/sql-data-warehouse-project)
[![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)](LICENSE)

This repository contains an end-to-end **SQL Data Warehouse and Analytics** project built using **Microsoft SQL Server**. It demonstrates modern data engineering practices—from raw data ingestion to building an analytical Star Schema ready for business intelligence and reporting.

---

## 🏗️ Data Architecture

This project follows the **Medallion Architecture** with three distinct layers:

![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer (Raw):** Stores raw data as-is from two source systems (CRM and ERP), ingested from CSV files into SQL Server using bulk loading.
2. **Silver Layer (Cleansed):** Focuses on data cleansing, standardization, normalization, and handling missing/invalid values to prepare the data for analysis.
3. **Gold Layer (Analytical):** Houses business-ready data modeled into a **Star Schema** (facts and dimensions) optimized for reporting and analytics.

---

## 📂 Repository Structure

```text
sql-data-warehouse-project/
├── datasets/               # Raw source files (CRM & ERP CSVs)
│   ├── source_crm/
│   └── source_erp/
├── docs/                   # Architecture diagrams, data catalog, and notes
├── scripts/                # SQL scripts for each layer
│   ├── init_database.sql   # Initializes the database and schemas
│   ├── bronze/             # DDL and stored procedures for raw data loading
│   ├── silver/             # DDL and stored procedures for data cleansing
│   └── gold/               # DDL for analytical views (Star Schema)
└── tests/                  # Data quality checks for Silver and Gold layers
---

## 📖 Project Overview

### 1. Data Engineering (Building the Warehouse)
* **Objective:** Consolidate sales and customer data from CRM and ERP systems into a unified SQL Server data warehouse.
* **ETL Pipelines:** Developed automated SQL stored procedures to ingest, clean, transform, and load data across the Bronze, Silver, and Gold layers.
* **Data Quality:** Implemented validation checks to resolve duplicates, formatting inconsistencies, and null values before loading into analytical views.
* **Data Modeling:** Designed a Star Schema consisting of `dim_customers`, `dim_products`, and `fact_sales`.

### 2. Analytics & Reporting
* Enabled SQL-based analysis to answer key business questions around:
  * **Customer Behavior**
  * **Product Performance**
  * **Sales Trends**

---

## 🛠️ Tools & Technologies Used

* **Database:** Microsoft SQL Server 2025 Express
* **IDE / Management:** SQL Server Management Studio (SSMS)
* **Architecture & Modeling:** draw.io
* **Version Control:** Git & GitHub

---

## 🙌 Attribution & Credits

This project was built by following the [Data With Baraa](https://www.youtube.com/@datawithbaraa) SQL Data Warehouse tutorial. All architecture concepts and original datasets are credited to [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project).

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE).

---

## 👩‍💻 Connect with Me

**Komal Khope** — B.Tech CSE (AI & ML) Student | Aspiring Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/komal-khope-96749b316/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/komalkhope20)

🛡️ License

This project is licensed under the MIT License.

👩‍💻 Connect with Me

Komal Khope — B.Tech CSE (AI & ML) Student | Aspiring Data Analyst
