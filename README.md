# 📊 Data Warehouse and Analytics Project



## 📌 Project Overview

This project demonstrates the development of a modern **Data Warehouse using Microsoft SQL Server**.

The objective is to integrate raw sales data from two different source systems (CRM and ERP), transform and clean the data, and create a centralized data warehouse for analytical reporting and business intelligence.

The project follows the **Medallion Architecture**, consisting of three layers:

- Bronze Layer – Raw data ingestion.
- Silver Layer – Data cleaning and transformation.
- Gold Layer – Business-ready data for analytics.

The final data warehouse provides structured and reliable data to support business decision-making.

## 🎯 Project Objectives

- Design a modern data warehouse using SQL Server.
- Import data from CRM and ERP CSV files.
- Develop ETL pipelines for data extraction, transformation, and loading.
- Identify and resolve data quality issues.
- Integrate data from multiple source systems.
- Build fact and dimension tables using Star Schema.
- Perform SQL-based exploratory data analysis.
- Generate insights into customer behavior, product performance, and sales trends.

## 🏗️ Data Architecture

This project follows the Medallion Architecture.

### 1. Bronze Layer – Raw Data

- Stores raw data from CRM and ERP source systems.
- Loads CSV files into SQL Server.
- Preserves the original source data.
- Performs minimal transformations.

### 2. Silver Layer – Cleaned Data

- Handles missing and duplicate values.
- Standardizes data formats.
- Resolves data quality issues.
- Cleans and transforms customer and product information.
- Integrates CRM and ERP datasets.

### 3. Gold Layer – Business-Ready Data

- Creates analytical fact and dimension tables.
- Implements Star Schema data modeling.
- Prepares structured datasets for reporting.
- Supports business analysis and analytical queries.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database management |
| SQL / T-SQL | Data manipulation and analysis |
| SQL Server Management Studio (SSMS) | Database development |
| Excel | Data inspection |
| Git & GitHub | Version control and project documentation |
| draw.io | Data architecture and modeling |

## 📂 Project Structure

```text
sql-data-warehouse-project/
│
├── 00_setup/
│   └── setup_guide.md
│
├── 01_datasets/
│   ├── source_crm/
│   │   ├── cust_info.csv
│   │   ├── prd_info.csv
│   │   └── sales_details.csv
│   │
│   └── source_erp/
│       ├── CUST_AZ12.csv
│       ├── LOC_A101.csv
│       └── PX_CAT_G1V2.csv
│
├── 02_docs/
│   ├── requirements.md
│   ├── data_architecture.png
│   └── data_model.png
│
├── 03_scripts/
│   ├── init_database.sql
│   │
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── proc_load_bronze.sql
│   │
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   │
│   └── gold/
│       └── ddl_gold.sql
│
└── 04_tests/
    ├── quality_checks_silver.sql
    └── quality_checks_gold.sql
```

## 🔄 ETL Process

The project implements an ETL workflow:

**1. Extract**
- Import raw CRM and ERP data from CSV files.
- Load source data into the Bronze Layer.

**2. Transform**
- Clean and standardize the raw data.
- Handle NULL values and duplicates.
- Resolve inconsistencies.
- Integrate data from multiple sources.

**3. Load**
- Load transformed data into the Silver Layer.
- Build analytical fact and dimension tables in the Gold Layer.

## ⭐ Data Modeling

The Gold Layer uses a Star Schema consisting of:

- Fact Tables: Store measurable business transactions, such as sales.
- Dimension Tables: Store descriptive information about customers, products, and dates.

This structure makes analytical queries easier and improves reporting efficiency.

## 📈 Business Analytics

SQL queries are developed to analyze the following business areas:

### Customer Behavior
- Customer segmentation.
- Customer purchasing patterns.
- Customer demographics.
- Customer contribution to sales.

### Product Performance
- Best-selling products.
- Product category performance.
- Product revenue analysis.
- Product demand trends.

### Sales Trends
- Total sales and revenue.
- Monthly and yearly sales trends.
- Sales performance by product.
- Revenue contribution and growth patterns.

## 🧪 Data Quality Testing

Data quality checks are performed to ensure reliable analytical results.

Testing includes:

- Duplicate record identification.
- NULL value validation.
- Data consistency checks.
- Primary key validation.
- Referential integrity checks.
- Fact and dimension table validation.

## 🚀 How to Run This Project

1. Install Microsoft SQL Server and SQL Server Management Studio (SSMS).
2. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/sql-data-warehouse-project.git
```

3. Open SQL Server Management Studio.
4. Connect to your SQL Server instance.
5. Open and execute `03_scripts/init_database.sql`.
6. Configure the six CSV file paths in `proc_load_bronze.sql`.
7. Execute the Bronze Layer scripts.
8. Execute the Silver Layer scripts.
9. Execute the Gold Layer scripts.
10. Run the SQL scripts inside `04_tests` to validate data quality.

## 📚 Key Learning Outcomes

Through this project, I am developing practical skills in:

- SQL Server database development.
- Data Warehousing concepts.
- ETL pipeline development.
- Data cleaning and transformation.
- Advanced SQL queries.
- Joins, CTEs, subqueries, and window functions.
- Fact and dimension modeling.
- Star Schema.
- Medallion Architecture.
- Data quality testing.
- Business analytics and reporting.

## 👩‍💻 About Me

Hi! I'm **Jyoti Dhotre**, a Computer Engineering graduate interested in Data Analytics and Data Engineering.

I have knowledge of SQL, Excel, and Power BI, and I enjoy working with data, solving problems, and discovering meaningful business insights.

I'm continuously improving my technical skills through hands-on projects and practical learning.

**Skills:** SQL | Microsoft SQL Server | Excel | Power BI | Data Analysis | Data Warehousing

📌 LinkedIn: https://www.linkedin.com/in/jyoti-dhotre-4b8b871aa

## 🙏 Acknowledgement

This project is inspired by the Data Warehouse and Analytics Project created by **Data With Baraa**.

Original Repository: https://github.com/DataWithBaraa/sql-data-warehouse-project

Educational resources and project concepts are credited to the original creator.

## 📄 License

This project follows the MIT License. Please refer to the original repository for its license and attribution requirements.

---

⭐ If you find this project useful, feel free to star this repository!

**Thank you for visiting my GitHub repository!**
