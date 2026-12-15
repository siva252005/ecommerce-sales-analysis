
<div align="center">

# 🛒 E-Commerce Sales Analysis Dashboard

### End-to-End Data Analytics | SQL Analytics | Business Intelligence

Transforming raw e-commerce transaction data into actionable
business insights using Python, MySQL and Power BI.

![Status](https://img.shields.io/badge/Status-In_Progress-orange?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

[Overview](#-project-overview) •
[Dashboard](#-dashboard-preview) •
[Business Insights](#-key-business-insights) •
[SQL Analytics](#-sql-analytics) •
[Installation](#-installation-and-setup)

</div>

---

## 📌 Project Overview

The E-Commerce Sales Analysis Dashboard is an end-to-end
data analytics project designed to analyze historical retail
transactions from a US-based e-commerce store operating
across 49 states.

The project analyzes sales performance, customer purchasing
behavior, product categories, regional contributions and
seasonal trends to support data-driven business decisions.

The solution integrates Python-based data preprocessing,
exploratory data analysis, advanced SQL queries, Power BI
data modeling and dashboard development into a structured
business intelligence workflow.

The analysis covers four years of historical sales data
from 2015 to 2018.

---

## 🎯 Business Objectives

- Analyze historical sales trends and business growth.
- Identify high-performing product categories and products.
- Evaluate regional and state-level sales performance.
- Understand customer segment contributions.
- Identify seasonal purchasing patterns.
- Analyze customer and product performance.
- Develop an interactive business intelligence dashboard.
- Generate actionable business recommendations.
- Maintain data accuracy and analytical consistency.

---

## 📊 Executive Summary

| Business Metric | Value |
|-----------------|------:|
| Total Sales | $2,261,536.78 |
| Total Transaction Records | 9,800 |
| Unique Orders | 4,922 |
| Unique Customers | 793 |
| Unique Products | 1,861 |
| Average Order Value | $459.48 |
| Overall Sales Growth (2015–2018) | 50.5% |
| Product Categories | 3 |
| Product Sub-Categories | 17 |
| Geographical Coverage | 49 US States |
| Analysis Period | 2015–2018 |

> Average Order Value is calculated as Total Sales
> divided by the number of unique orders.

---

## 📸 Dashboard Preview

### Page 1 — Executive Sales Overview

Provides a high-level overview of business performance,
sales trends, customer segments, product categories
and geographical sales distribution.

<div align="center">
<img src="images/dashboard_preview.png"
     width="950"
     alt="Executive Sales Overview Dashboard Prototype">
</div>

Planned dashboard components:

- Total Sales KPI
- Total Orders KPI
- Total Customers KPI
- Average Order Value KPI
- Monthly and yearly sales trends
- Category-wise sales performance
- Regional sales distribution
- Customer segment performance
- Top 5 states by sales
- Interactive filters and slicers

### Page 2 — Product & Customer Analysis

Provides a detailed view of product performance,
customer purchasing behavior and shipping preferences.

<div align="center">
<img src="images/product_customer_dashboard_preview.png"
     width="950"
     alt="Product and Customer Analysis Dashboard Prototype">
</div>

Planned dashboard components:

- Top 10 products by sales
- Top 10 customers by sales
- Sub-category performance
- Shipping mode analysis
- Customer segment analysis

> [!NOTE]
> The dashboard images are design prototypes.
> The Power BI data model and KPI measures are completed,
> while the final interactive dashboard visuals are
> currently under development.

---

## 📈 Key Business Insights

### 1. Sales Growth

Sales increased from approximately $479,856 in 2015
to $722,052 in 2018, representing overall growth of 50.5%.

| Year | Total Sales |
|------|------------:|
| 2015 | $479,856 |
| 2018 | $722,052 |
| Overall Growth | 50.5% |

This indicates positive overall business growth
during the analysis period.

### 2. Product Category Performance

Technology is the highest-performing product category,
generating approximately $836,000 in sales.

| Category | Performance |
|----------|-------------|
| Technology | Highest sales |
| Furniture | Second-highest sales |
| Office Supplies | Third-highest sales |

Technology products contribute approximately 37%
of total sales.

### 3. Regional Performance

The West region is the leading geographical market,
generating approximately $710,000 in sales and
contributing 31.4% of total sales.

The analysis covers four geographical regions:

- West
- East
- Central
- South

### 4. Customer Segment Analysis

The Consumer segment represents approximately 50.8%
of transaction records and is the largest
customer segment by transaction volume.

Customer segments analyzed:

- Consumer
- Corporate
- Home Office

### 5. Seasonal Sales Patterns

November and December show strong seasonal sales peaks.

This highlights the importance of year-end demand,
seasonal campaigns and inventory planning.

### 6. Transaction Value Distribution

| Statistical Metric | Value |
|--------------------|------:|
| Mean Transaction Sales | $230.77 |
| Median Transaction Sales | $54.49 |
| Maximum Transaction Sales | $22,638.48 |

The significant difference between the mean and median
indicates a right-skewed sales distribution, where
a smaller number of high-value transactions influence
the overall average.

---

## 🗂️ Dataset Overview

The analysis uses the cleaned e-commerce transactional
dataset available at:

[📥 View Cleaned Dataset](data/sales_cleaned.csv)

| Attribute | Description |
|-----------|-------------|
| Total Records | 9,800 |
| Total Columns | 22 |
| Unique Orders | 4,922 |
| Unique Customers | 793 |
| Unique Products | 1,861 |
| Start Date | January 3, 2015 |
| End Date | December 30, 2018 |
| Categories | Technology, Furniture, Office Supplies |
| Sub-Categories | 17 |
| Regions | West, East, Central, South |
| States | 49 |
| Total Sales | $2,261,536.78 |

### Key Dataset Attributes

| Attribute | Purpose |
|-----------|---------|
| Order ID | Unique order identification |
| Order Date | Time-based sales analysis |
| Ship Date | Shipping analysis |
| Ship Mode | Shipping preference analysis |
| Customer ID | Customer identification |
| Customer Name | Customer-level analysis |
| Segment | Customer segmentation |
| State | State-level sales analysis |
| Region | Regional performance analysis |
| Product ID | Product identification |
| Category | Product category analysis |
| Sub-Category | Detailed product segmentation |
| Product Name | Individual product performance |
| Sales | Transaction sales amount |
| Year | Annual sales analysis |
| Month | Monthly sales analysis |
| Month Name | Monthly reporting |
| Year-Month | Historical trend analysis |

> [!IMPORTANT]
> The source dataset does not contain a verified Profit
> metric. Therefore, this project analyzes gross sales
> without fabricating profit, profit margin, expenses
> or other unavailable financial metrics.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Raw E-Commerce Dataset] --> B[Python Data Cleaning]
    B --> C[Data Validation]
    C --> D[Feature Engineering]
    D --> E[Exploratory Data Analysis]
    C --> F[Cleaned CSV Dataset]
    F --> G[MySQL Database]
    G --> H[Advanced SQL Analytics]
    F --> I[Power BI Power Query]
    I --> J[Power BI Data Model]
    J --> K[DAX Measures]
    K --> L[Interactive Dashboard]
    E --> M[Business Insights]
    H --> M
    L --> M
    M --> N[Business Recommendations]
```

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database | MySQL 8.0+ |
| Query Language | SQL |
| Advanced SQL | CTEs, Window Functions |
| Business Intelligence | Power BI Desktop |
| Data Transformation | Power Query (M) |
| Analytical Calculations | DAX |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
ecommerce-sales-analysis/
│
├── README.md
│
├── data/
│   ├── sales.csv
│   └── sales_cleaned.csv
│
├── notebook/
│   └── sales_analysis.ipynb
│
├── sql/
│   ├── README.md
│   ├── 01_database_setup.sql
│   └── Analytical Scripts (02–13)
│
├── dashboard/
│   └── sales_dashboard.pbix
│
├── images/
│   ├── dashboard_preview.png
│   └── product_customer_dashboard_preview.png
│
└── docs/
    └── power_bi/
        ├── README.md
        ├── DAX Measures
        ├── Power Query M Code
        └── Dashboard Theme Files
```

---

## 📋 Implementation Phases

| Phase | Implementation | Status |
|-------|----------------|--------|
| Phase 1 | Data Cleaning & Preprocessing | ✅ Completed |
| Phase 2 | Exploratory Data Analysis | ✅ Completed |
| Phase 3 | Python Business Analysis | ✅ Completed |
| Phase 4 | Advanced SQL Analytics | ✅ Completed |
| Phase 5 | Power BI Data Modeling | ✅ Completed |
| Phase 6 | Dashboard Visual Development | 🔄 In Progress |

---

### 🟩 Phase 1 — Data Cleaning & Preprocessing

Performed data cleaning and preprocessing using Python
and Pandas to ensure data quality and consistency.

#### Activities Performed

- Inspected dataset structure and data types.
- Identified missing values.
- Identified 11 missing Postal Code values associated
  with Burlington, Vermont.
- Preserved missing postal codes without introducing
  synthetic values.
- Converted Order Date and Ship Date into datetime formats.
- Created time-based analytical features.
- Exported the cleaned dataset for further analysis.

#### Feature Engineering

| Feature | Purpose |
|---------|---------|
| Year | Annual sales performance |
| Month | Monthly sales analysis |
| Month Name | Human-readable monthly reporting |
| Year-Month | Chronological trend visualization |

#### Output

```text
Cleaned Dataset
-------------------------
Rows    : 9,800
Columns : 22
Format  : CSV
```

[📓 View Analysis Notebook](notebook/sales_analysis.ipynb)

---

### 🟨 Phase 2 — Exploratory Data Analysis

Performed exploratory data analysis using Pandas,
Matplotlib and Seaborn.

#### Sales Distribution Analysis

- Mean transaction value
- Median transaction value
- Maximum transaction value
- Sales distribution patterns
- High-value transaction identification

#### Time-Series Analysis

- Annual sales trends
- Monthly sales trends
- Seasonal purchasing patterns
- Year-end sales performance

#### Customer Analysis

- Customer segment distribution
- Transaction frequency by segment
- Customer purchasing behavior

#### Regional Analysis

- Region-wise sales contribution
- Geographical sales distribution
- Identification of leading markets

---

### 🟦 Phase 3 — Python Business Analysis

Transformed exploratory analysis into meaningful
business findings.

Key outcomes:

- Identified 50.5% overall sales growth.
- Identified Technology as the leading product category.
- Identified West as the leading sales region.
- Identified strong November and December sales peaks.
- Analyzed the Consumer segment's transaction contribution.
- Examined transaction value distribution.

---

### 🟧 Phase 4 — Advanced SQL Analytics

Implemented structured SQL analysis using MySQL 8.0+
to answer business-focused analytical questions.

The project contains 13 SQL scripts covering database
setup and analytical queries.

#### SQL Analysis Areas

| Analysis | Business Question |
|----------|-------------------|
| Sales KPIs | What is the overall business performance? |
| Order Analysis | How many unique orders were placed? |
| Yearly Sales | How has the business grown over time? |
| Monthly Sales | Which months generate the highest sales? |
| Category Analysis | Which categories perform best? |
| Sub-Category Analysis | Which product groups generate the most sales? |
| Regional Analysis | Which regions contribute the most sales? |
| State Analysis | Which states are the strongest markets? |
| Customer Analysis | Who are the highest-value customers? |
| Segment Analysis | Which customer segments perform best? |
| Product Ranking | Which products generate the most sales? |
| Shipping Analysis | Which shipping modes are most frequently used? |

#### SQL Concepts Demonstrated

- SELECT, WHERE and ORDER BY
- GROUP BY and HAVING
- Aggregate functions
- DISTINCT and COUNT
- Date-based calculations
- Common Table Expressions (CTEs)
- Window functions
- Product and customer ranking
- Percentage contribution analysis

[📖 View SQL Documentation](sql/README.md)

---

## 🗄️ SQL Analytics

### Sample Business Queries

The following queries illustrate the analytical
approach used in this project.

Adjust table and column names if required to match
the actual database schema.

#### 1. Sales Performance KPIs

```sql
SELECT
    ROUND(SUM(Sales), 2) AS total_sales,
    COUNT(DISTINCT `Order ID`) AS total_orders,
    COUNT(DISTINCT `Customer ID`) AS total_customers,
    ROUND(
        SUM(Sales) /
        NULLIF(COUNT(DISTINCT `Order ID`), 0),
        2
    ) AS average_order_value
FROM sales;
```

#### 2. Yearly Sales Performance

```sql
SELECT
    YEAR(`Order Date`) AS sales_year,
    ROUND(SUM(Sales), 2) AS total_sales
FROM sales
GROUP BY YEAR(`Order Date`)
ORDER BY sales_year;
```

#### 3. Category Performance Ranking

```sql
SELECT
    Category,
    ROUND(SUM(Sales), 2) AS total_sales,
    DENSE_RANK() OVER (
        ORDER BY SUM(Sales) DESC
    ) AS category_rank
FROM sales
GROUP BY Category;
```

#### 4. Regional Sales Contribution

```sql
SELECT
    Region,
    ROUND(SUM(Sales), 2) AS regional_sales,
    ROUND(
        SUM(Sales) * 100.0 /
        SUM(SUM(Sales)) OVER (),
        2
    ) AS contribution_percentage
FROM sales
GROUP BY Region
ORDER BY regional_sales DESC;
```

#### 5. Year-over-Year Sales Growth

```sql
WITH yearly_sales AS (
    SELECT
        YEAR(`Order Date`) AS sales_year,
        SUM(Sales) AS total_sales
    FROM sales
    GROUP BY YEAR(`Order Date`)
),
sales_comparison AS (
    SELECT
        sales_year,
        total_sales,
        LAG(total_sales) OVER (
            ORDER BY sales_year
        ) AS previous_year_sales
    FROM yearly_sales
)
SELECT
    sales_year,
    ROUND(total_sales, 2) AS total_sales,
    ROUND(
        (total_sales - previous_year_sales) * 100.0 /
        NULLIF(previous_year_sales, 0),
        2
    ) AS yoy_growth_percentage
FROM sales_comparison;
```

---

## 📊 Power BI Data Modeling

### 🟪 Phase 5 — Data Model Development

Developed the Power BI data model using the cleaned
transactional dataset.

#### Completed Components

- Imported all 9,800 transaction records.
- Created a dedicated DateTable using DAX.
- Established a one-to-many date relationship.
- Configured the analytical data model.
- Created core business KPI measures.

### Data Model Relationship

```mermaid
erDiagram
    DateTable ||--o{ sales_cleaned : "Date to Order Date"

    DateTable {
        date Date PK
    }

    sales_cleaned {
        date OrderDate FK
        string OrderID
        string CustomerID
        string ProductID
        string Category
        string Region
        float Sales
    }
```

The DateTable supports time-based analysis and provides
a consistent foundation for historical reporting.

---

## 🧮 DAX Measures

### Total Sales

```dax
Total Sales =
SUM(sales_cleaned[Sales])
```

### Total Orders

```dax
Total Orders =
DISTINCTCOUNT(sales_cleaned[Order ID])
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(sales_cleaned[Customer ID])
```

### Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

### Suggested Additional Measures

The following measures can support future
dashboard enhancements.

#### Previous Year Sales

```dax
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DateTable[Date])
)
```

#### Year-over-Year Growth

```dax
YoY Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales]
)
```

#### Sales Contribution by Category

```dax
Category Sales Contribution % =
DIVIDE(
    [Total Sales],
    CALCULATE(
        [Total Sales],
        REMOVEFILTERS(sales_cleaned[Category])
    )
)
```

[📖 View Power BI Documentation](docs/power_bi/README.md)

---

## 🎨 Phase 6 — Dashboard Development

### Executive Sales Overview

Designed to support business-level performance monitoring.

| Visual | Business Purpose |
|--------|------------------|
| KPI Cards | Monitor core business metrics |
| Line Chart | Identify historical sales trends |
| Category Chart | Compare category performance |
| Regional Chart | Compare geographical markets |
| Segment Chart | Analyze customer groups |
| Top States | Identify leading state markets |
| Date Slicer | Filter historical periods |
| Category Slicer | Explore product categories |

### Product & Customer Analysis

Designed to support detailed product and customer analysis.

| Visual | Business Purpose |
|--------|------------------|
| Top 10 Products | Identify best-selling products |
| Top 10 Customers | Identify high-value customers |
| Sub-Category Chart | Compare product groups |
| Shipping Mode Chart | Analyze shipping preferences |

**Status:** 🔄 Dashboard visual development in progress.

---

## 🔍 Data Quality & Analytical Integrity

Data accuracy is a central focus of this project.

| Validation Area | Approach |
|-----------------|----------|
| Missing Values | Identified and preserved where appropriate |
| Postal Codes | No artificial values introduced |
| Date Fields | Converted to appropriate datetime formats |
| Transaction Count | Maintained 9,800 records |
| Order Metrics | Used unique Order IDs |
| Customer Metrics | Used unique Customer IDs |
| Sales Metrics | Based on actual dataset values |
| Profit Metrics | Excluded because source data is unavailable |

### Metric Definitions

```text
Total Sales
= Sum of transaction sales

Total Orders
= Count of distinct Order IDs

Total Customers
= Count of distinct Customer IDs

Average Order Value
= Total Sales / Total Orders

Sales Growth %
= ((Current Sales - Previous Sales)
   / Previous Sales) × 100

Regional Contribution %
= (Regional Sales / Total Sales) × 100
```

These definitions ensure that analytical metrics are
consistent, interpretable and reproducible.

---

## 💡 Business Recommendations

Based on the observed sales patterns:

| Business Finding | Recommendation |
|------------------|----------------|
| Technology leads category sales | Prioritize further analysis of high-performing technology products. |
| November and December show sales peaks | Prepare seasonal inventory and promotional campaigns. |
| West region generates the highest sales | Investigate successful regional sales strategies. |
| Consumer segment leads transaction volume | Explore consumer-focused engagement campaigns. |
| High-value transactions influence average sales | Monitor both average and median transaction values. |
| Sales increased over the analysis period | Continue monitoring annual growth and seasonal performance. |

These recommendations are based on observed historical
sales patterns and should be evaluated alongside
operational costs, inventory and profitability data
before implementation.

---

## 🧩 Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| Missing postal codes | Preserved missing values instead of introducing inaccurate data. |
| Date-based analysis | Converted date columns and created time-based analytical features. |
| Distinguishing transactions from orders | Used distinct Order IDs for order-level KPIs. |
| Customer-level metrics | Used distinct Customer IDs. |
| Large differences in transaction values | Compared mean and median sales values. |
| Historical sales comparisons | Used SQL CTEs and window functions. |
| Missing profitability data | Excluded unverified financial metrics. |
| Time-based Power BI reporting | Created a dedicated DateTable and relationship. |

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.x
- MySQL 8.0+
- MySQL Workbench or MySQL CLI
- Power BI Desktop
- Jupyter Notebook
- Git

### Step 1 — Clone the Repository

```bash
git clone https://github.com/siva252005/ecommerce-sales-analysis.git

cd ecommerce-sales-analysis
```

### Step 2 — Install Python Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 3 — Run Python Analysis

```bash
jupyter notebook notebook/sales_analysis.ipynb
```

Execute the notebook cells to reproduce the data
cleaning and exploratory data analysis.

### Step 4 — Execute MySQL Analysis

1. Open MySQL Workbench or MySQL CLI.

2. Execute the database setup script:

   [01_database_setup.sql](sql/01_database_setup.sql)

3. Import the cleaned dataset:

   [sales_cleaned.csv](data/sales_cleaned.csv)

4. Execute SQL scripts 02 through 13.

5. Review the analytical results.

### Step 5 — Open Power BI

Open the Power BI project:

[📊 sales_dashboard.pbix](dashboard/sales_dashboard.pbix)

If the original CSV source path is unavailable,
update the data source location in Power Query.

Explore:

- Data model
- DateTable relationship
- DAX measures
- Dashboard development

### Complete Execution Workflow

```text
Clone Repository
        ↓
Install Python Dependencies
        ↓
Run Jupyter Notebook
        ↓
Generate / Verify Cleaned Dataset
        ↓
Import Dataset into MySQL
        ↓
Execute Analytical SQL Queries
        ↓
Open Power BI Project
        ↓
Explore Data Model and Dashboard
        ↓
Interpret Business Insights
```

---

## 💻 Technical Skills Demonstrated

### Data Analytics

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Descriptive Statistics
- Time-Series Analysis
- Customer Segmentation Analysis
- Sales Performance Analysis
- Business KPI Development
- Data Validation

### Python

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

### SQL

- MySQL Database Management
- Aggregate Functions
- Grouping and Filtering
- Common Table Expressions
- Window Functions
- Ranking Functions
- Date-Based Analysis

### Power BI

- Data Import and Transformation
- Power Query
- Data Modeling
- DateTable Creation
- DAX Measures
- KPI Development
- Dashboard Design

### Business Intelligence

- Business Problem Solving
- Analytical Reporting
- Data Storytelling
- Performance Monitoring
- Business Recommendations
- Data-Driven Decision-Making

---

## 📚 Project Documentation

| Resource | Description |
|----------|-------------|
| [Cleaned Dataset](data/sales_cleaned.csv) | Processed transactional dataset |
| [Python Notebook](notebook/sales_analysis.ipynb) | Data cleaning and exploratory analysis |
| [SQL Documentation](sql/README.md) | SQL implementation and analytical queries |
| [SQL Setup](sql/01_database_setup.sql) | Database initialization |
| [Power BI Documentation](docs/power_bi/README.md) | Data model, DAX and dashboard specifications |
| [Power BI Project](dashboard/sales_dashboard.pbix) | Power BI data model and dashboard |

---

## 🔮 Future Enhancements

- [ ] Complete interactive Power BI dashboard visuals.
- [ ] Add advanced time-intelligence DAX measures.
- [ ] Implement RFM customer segmentation.
- [ ] Develop customer retention analysis.
- [ ] Implement product affinity analysis.
- [ ] Develop sales forecasting models.
- [ ] Automate periodic data ingestion.
- [ ] Build a Streamlit analytics application.
- [ ] Publish the dashboard using Power BI Service.
- [ ] Integrate profitability analysis when verified
      cost and profit data becomes available.

---

## 🏆 Project Outcome

Developed a structured e-commerce data analytics
solution covering the complete workflow from raw
transaction records to business intelligence.

### Achievements

- Analyzed over $2.26 million in historical sales.
- Processed 9,800 transaction records.
- Evaluated 4,922 unique orders and 793 customers.
- Analyzed four years of business performance.
- Implemented 13 SQL scripts.
- Identified major product and regional sales patterns.
- Developed a Power BI analytical data model.
- Established consistent business KPI definitions.
- Generated actionable business recommendations.

This project demonstrates practical capabilities
in Python, SQL, Power BI, analytical problem-solving
and business intelligence.

---

## 👨‍💻 Author

<div align="center">

### Siva S

**Aspiring Data Analyst | Business Intelligence Enthusiast**

B.Tech — Artificial Intelligence and Data Science

Python | SQL | Power BI | Excel | Data Visualization

Passionate about transforming raw data into meaningful
business insights and supporting data-driven
decision-making.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/siva252005)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sivasivakumar252005)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://siva252005.github.io/siva-portfolio)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:msdsiva762@gmail.com)

</div>

---

<div align="center">

⭐ If you find this project useful, consider starring
the repository.

Developed by **Siva S**

</div>
