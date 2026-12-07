# Data Warehouse and Analytics Project

## 📌 Project Overview

This project demonstrates the end-to-end development of a modern data warehouse, covering data ingestion, transformation, data modeling, and analytical reporting.

The objective is to build a structured data warehouse using **Microsoft SQL Server** and implement the **Medallion Architecture (Bronze, Silver, and Gold layers)** to transform raw CRM and ERP data into clean, structured, and business-ready datasets.

This portfolio project showcases practical skills in SQL development, data engineering, data quality management, and exploratory business analysis.

## 🎯 Project Objectives

The project focuses on the following key activities:

- **Data Architecture:** Design a modern data warehouse using the Bronze, Silver, and Gold layered architecture.
- **ETL Development:** Build ETL pipelines to extract data from source files, transform it, and load it into the data warehouse.
- **Data Cleaning:** Handle missing values, duplicates, inconsistent formats, and data standardization.
- **Data Modeling:** Develop fact and dimension tables using a Star Schema for analytical reporting.
- **Data Analysis:** Write SQL queries to answer business questions and generate actionable insights.
- **Data Quality:** Implement validation checks to ensure data accuracy, consistency, and reliability.

## 🏗️ Data Architecture
<img width="821" height="755" alt="image" src="https://github.com/user-attachments/assets/e10c438b-9373-43d3-91ec-37ba5c1cc671" />


The project follows the **Medallion Architecture**, which organizes data into three layers: Bronze, Silver, and Gold.

### 1. Bronze Layer – Raw Data

- Stores raw data as received from the source systems without applying transformations.
- Ingests data from CSV files originating from CRM and ERP systems.
- Maintains the original structure of source data for traceability.

### 2. Silver Layer – Cleaned and Transformed Data

- Performs data cleansing and standardization.
- Handles duplicate records, null values, and inconsistent data formats.
- Applies data transformation and normalization where required.
- Ensures data quality and consistency before further processing.

### 3. Gold Layer – Business-Ready Data

- Contains business-ready datasets prepared for analytical consumption.
- Organizes data into fact and dimension tables.
- Implements a Star Schema to support efficient analytical queries.
- Serves as the foundation for reporting and business intelligence.

## 📂 Repository Structure

```text
sql-data-warehouse-project/
│
├── 00_setup/               # Setup guide and Docker configuration
│
├── 01_datasets/            # Six source CSV files
│   ├── source_crm/         # CRM source datasets
│   └── source_erp/         # ERP source datasets
│
├── 02_docs/                # Requirements, architecture diagrams, and documentation
│
├── 03_scripts/             # SQL scripts organized by processing layer
│   ├── init_database.sql   # Database initialization script
│   ├── bronze/             # Raw data ingestion scripts
│   ├── silver/             # Data cleaning and transformation scripts
│   └── gold/               # Analytical data modeling scripts
│
└── 04_tests/               # Data quality and validation checks
```

## 🛠️ Technologies Used

- Microsoft SQL Server
- SQL
- SQL Server Management Studio (SSMS)
- Git
- Draw.io - For creating the flows
- Notion - To track the progress

## 📊 Key Skills Demonstrated

- Data Warehousing
- ETL Pipeline Development
- Medallion Architecture
- Data Cleaning and Transformation
- SQL Joins and Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Fact and Dimension Modeling
- Star Schema
- Data Quality Testing
- Business-Oriented SQL Analysis

## 🚀 Project Outcome

The project establishes an end-to-end data warehouse that transforms raw CRM and ERP data into structured, reliable, and business-ready datasets, enabling further analysis
