<p align="center">
  <img src="assets/images/olist_banner.png" width="100%">
</p>



<p align="center">
  <img src="assets/images/bethrass_logo.png" width="120">
</p>

<h1 align="center">
End-to-End Business Intelligence Analysis of the Olist E-Commerce Dataset
</h1>

<p align="center">
SQL • Python • Power BI • Tableau
</p>


<p align="center">
<img src="assets/images/executive.png" width="900">
</p>


# End-to-End Business Intelligence Analysis of the Olist E-Commerce Dataset

## Project Overview

This project demonstrates an end-to-end **Business Intelligence and Data Analytics workflow** using the Brazilian Olist E-Commerce Dataset. It showcases how raw transactional data can be transformed into actionable business insights through SQL, Python, Power BI, and Tableau.

The project follows the complete analytics lifecycle—from data extraction and cleaning to exploratory analysis, interactive dashboard development, and executive-level business recommendations.

The primary objective is to help business stakeholders understand sales performance, customer behavior, product performance, logistics efficiency, and strategic growth opportunities through data-driven decision-making.

---

# Business Problem

Olist is one of Brazil's largest e-commerce marketplaces, connecting thousands of sellers with customers across the country.

Management wants to answer several critical business questions, including:

- How is revenue growing over time?
- Which products and categories generate the highest revenue?
- Which customer segments contribute the most value?
- How efficient is the delivery process?
- What strategic actions can improve business performance?

This project provides a complete Business Intelligence solution to answer these questions.

---

# Project Objectives

The project aims to:

- Clean and prepare a relational e-commerce dataset.
- Perform business analysis using SQL.
- Conduct exploratory data analysis with Python.
- Build interactive Business Intelligence dashboards in Power BI.
- Design executive dashboards for decision-making.
- Generate actionable business insights and strategic recommendations.

---

# Project Architecture

```text
Raw CSV Dataset
        │
        ▼
SQL Data Cleaning & Validation
        │
        ▼
Business Analysis (SQL)
        │
        ▼
Python Exploratory Data Analysis
        │
        ▼
Power BI Data Modeling
        │
        ▼
DAX Measures
        │
        ▼
Interactive Dashboards
        │
        ▼
Business Insights
        │
        ▼
Strategic Recommendations
```

---

# Project Stages

## Stage 1 — SQL Analytics

### Objective

The SQL stage focuses on transforming raw relational data into meaningful business information through querying, aggregation, and analytical calculations.

### Tools Used

- MySQL
- MySQL Workbench

### Skills Demonstrated

- Data Cleaning
- Complex Joins
- Common Table Expressions (CTEs)
- Window Functions
- Aggregations
- Subqueries
- Customer Segmentation
- Product Performance Analysis
- Delivery Performance Analysis
- Revenue Analysis

---

# SQL Business Questions

## Revenue Analysis

- How does revenue change monthly?
- How does revenue change yearly?
- Which months generate the highest revenue?

---

## Customer Analysis

- One-time vs Repeat Customers
- Average Order Value
- Customer Purchase Behaviour
- Customer Revenue Contribution

---

## Product Analysis

- Best Selling Categories
- High Revenue Products
- Low Demand Products
- Product Segmentation

---

## Logistics Analysis

- Delivery Performance
- Freight Cost Analysis
- Estimated vs Actual Delivery
- Geographic Delivery Performance

---

# Sample SQL Query

## Monthly Revenue Trend

```sql
SELECT
    YEAR(order_purchase_timestamp) AS year,
    MONTHNAME(order_purchase_timestamp) AS month_name,
    SUM(price) AS revenue
FROM orders o
JOIN order_items oi
ON o.order_id = oi.order_id
GROUP BY 1,2
ORDER BY YEAR(order_purchase_timestamp),
MONTH(order_purchase_timestamp);
```

### Business Insight

This query identifies seasonal revenue trends and helps management recognize peak sales periods for inventory planning and marketing campaigns.

---

# Sample SQL Query

## Customer Segmentation

```sql
WITH customer_orders AS (

SELECT
customer_unique_id,
COUNT(DISTINCT o.order_id) total_orders,
SUM(price) total_revenue

FROM customers c

JOIN orders o
ON c.customer_id=o.customer_id

JOIN order_items oi
ON o.order_id=oi.order_id

GROUP BY customer_unique_id

)

SELECT

CASE

WHEN total_orders=1 THEN 'One Time'

ELSE 'Repeat'

END customer_status,

COUNT(*) customers,

SUM(total_revenue) revenue,

AVG(total_revenue/total_orders) avg_order_value

FROM customer_orders

GROUP BY customer_status;
```

### Business Insight

This analysis quantifies customer retention behaviour and identifies opportunities for customer loyalty programs.

---

# Sample SQL Query

## Product Performance Ranking

```sql
WITH product_perf AS (

SELECT

product_id,

COUNT(*) total_orders,

SUM(price) total_revenue

FROM order_items

GROUP BY product_id

)

SELECT

product_id,

total_orders,

total_revenue,

NTILE(4) OVER(

ORDER BY total_revenue DESC

) revenue_quartile,

RANK() OVER(

ORDER BY total_revenue DESC

) revenue_rank

FROM product_perf;
```

### Business Insight

Ranks products based on revenue contribution to identify top-performing and underperforming products.

---

# SQL Stage Summary

### Key Findings

- Credit Cards are the dominant payment method.
- One-time customers contribute the majority of revenue.
- Revenue demonstrates strong seasonality.
- Actual deliveries generally outperform estimated delivery dates.
- Revenue is concentrated among a relatively small number of products.


# Stage 2 — Python Analytics

## Objective

The Python stage extends the SQL analysis by performing exploratory data analysis (EDA), feature engineering, customer segmentation, statistical summaries, and business-focused visualizations.

Unlike SQL, which focuses on extracting and transforming data, Python enables deeper analytical exploration, visualization, and storytelling.

---

# Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLAlchemy
- Jupyter Notebook

---

# Skills Demonstrated

- Data Cleaning with Pandas
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Customer RFM Analysis
- Product Segmentation
- Revenue Trend Analysis
- Statistical Analysis
- Business Visualization
- Data Storytelling

---

# Python Workflow

```text
SQL Cleaned Data
        │
        ▼
Import into Python
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Customer Segmentation
        │
        ▼
Business Visualizations
        │
        ▼
Business Insights
```

---

# Feature Engineering

Several new analytical variables were created during this stage, including:

- Customer Status
- Revenue Contribution
- Product Performance Segment
- Customer Revenue
- Average Order Value
- Monthly Revenue
- Revenue Percentage
- RFM Metrics

These features formed the basis for later dashboard development.

---

# Sample Analysis

## Monthly Revenue Trend

```python
monthly_revenue = (
    merged_orders
    .groupby(["year", "month_name"])
    .agg(
        revenue=("price", "sum")
    )
    .reset_index()
)
```

### Business Purpose

This analysis identifies revenue trends and seasonality across different months and years.

---

## Customer Revenue Segmentation

```python
customer_status_summary = (
    customer_summary
    .groupby("customer_status")
    .agg(
        total_orders=("order_id", "count"),
        total_revenue=("price", "sum")
    )
    .reset_index()
)

customer_status_summary["revenue_percentage"] = (
    customer_status_summary["total_revenue"] /
    customer_status_summary["total_revenue"].sum()
) * 100
```

### Business Purpose

Calculates:

- Revenue contribution
- Customer purchase behaviour
- Average order value
- Customer segment distribution

---

## Product Segmentation

```python
revenue_threshold = product_summary["total_revenue"].mean()
units_threshold = product_summary["total_orders"].mean()

def segment(row):
    if row["total_revenue"] >= revenue_threshold and row["total_orders"] >= units_threshold:
        return "High Value & High Demand"
    elif row["total_revenue"] >= revenue_threshold:
        return "High Value & Low Demand"
    elif row["total_orders"] >= units_threshold:
        return "Low Value & High Demand"
    else:
        return "Low Value & Low Demand"

product_summary["segment"] = product_summary.apply(segment, axis=1)
```

### Business Purpose

Segments products according to their revenue generation and customer demand.

---

# Visualizations

## Monthly Revenue Trend

```python
# Visualization code
```

**Output**

![Monthly Revenue Trend](reports/visuals/monthly_revenue_trend.png)

---

## Revenue by Product Category

```python
# Visualization code
```

**Output**

![Category Revenue](reports/visuals/category_revenue.png)

---

## Customer Revenue Distribution

```python
# Visualization code
```

**Output**

![Customer Revenue Distribution](reports/visuals/customer_revenue_distribution.png)

---

## Customer RFM Segmentation

```python
# Visualization code
```

**Output**

![Customer RFM Segments](reports/visuals/customer_rfm_segments.png)

---

## Product Segmentation

```python
# Visualization code
```

**Output**

![Product Segmentation](reports/visuals/product_segmentation.png)

---

## Delivery Performance Analysis

```python
# Visualization code
```

**Output**

![Delivery Performance](reports/visuals/delivery_performance.png)

---

# Python Business Insights

## Customer Insights

- One-time customers generated the majority of revenue.
- Repeat customers represent the greatest opportunity for long-term growth.
- Customer spending is highly skewed toward a relatively small number of customers.

---

## Product Insights

- Revenue is concentrated within a few product categories.
- High-value products are not always the most frequently purchased.
- Product segmentation highlights opportunities for pricing and inventory optimization.

---

## Revenue Insights

- Revenue exhibits clear seasonal trends.
- Peak sales occur during promotional periods.
- Monthly revenue growth provides valuable forecasting signals.

---

## Logistics Insights

- Delivery performance is generally reliable.
- Delivery time varies across different states.
- Freight costs differ significantly by region and product category.

---

# Python Stage Summary

Python transformed SQL query outputs into rich analytical insights through advanced data manipulation, visualization, and customer segmentation. The outputs from this stage were later integrated into the Power BI dashboards for executive reporting.


# Stage 3 — Power BI Business Intelligence

## Objective

The Power BI stage transforms analytical outputs from SQL and Python into interactive Business Intelligence dashboards that enable executives and stakeholders to monitor business performance, identify trends, and support strategic decision-making.

The dashboards were designed using a star-schema data model, DAX measures, and interactive report navigation to provide a complete view of the Olist e-commerce business.

---

# Tools Used

- Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Modeling

---

# Skills Demonstrated

- Data Modeling (Star Schema)
- Relationship Management
- Power Query Data Transformation
- DAX Measure Development
- Time Intelligence
- KPI Design
- Interactive Dashboard Development
- Business Storytelling
- Executive Reporting
- Strategic Business Analysis

---

# Power BI Workflow

```text
SQL Cleaned Dataset
        │
        ▼
Power Query
        │
        ▼
Data Modeling
        │
        ▼
Relationship Management
        │
        ▼
DAX Measures
        │
        ▼
Interactive Dashboards
        │
        ▼
Business Insights
        │
        ▼
Strategic Recommendations
```

---

# Data Model

The Power BI report follows a relational data model connecting:

- Customers
- Orders
- Order Items
- Products
- Sellers
- Payments
- Calendar Table
- Customer RFM Table

This model supports efficient filtering, time intelligence calculations, and interactive analysis across multiple dashboards.

---

# Key DAX Measures

Some of the primary DAX measures developed include:

### Revenue Measures

- Net Revenue
- Gross Revenue
- Average Order Value (AOV)

### Time Intelligence

- Previous Month Revenue
- Month-over-Month Revenue Difference
- Month-over-Month Growth %
- Year-to-Date (YTD) Sales

### Customer Measures

- Total Customers
- Purchasing Customers
- Average Customer Value
- RFM Scores
- Customer Segments

### Logistics Measures

- Average Delivery Days
- Late Deliveries
- On-Time Delivery %
- Average Freight Cost

---

# Dashboard Pages

---

## 1. Executive Dashboard

### Purpose

Provide executives with an overall view of business performance.

### KPIs

- Net Revenue
- Total Orders
- Total Customers
- Average Order Value
- Month-over-Month Growth
- Year-to-Date Sales

### Visuals

- Revenue Trend
- Revenue by Year
- Monthly Revenue Trend
- KPI Cards

### Dashboard Preview

![Executive Dashboard](dashboards/powerbi/images/executive_dashboard.png)

---

## 2. Sales Performance Dashboard

### Purpose

Analyze revenue drivers and sales performance.

### Visuals

- Revenue by State
- Revenue by Product Category
- Top Performing Categories
- Orders by State
- Revenue Contribution

### Dashboard Preview

![Sales Dashboard](dashboards/powerbi/images/sales.png)

---

## 3. Customer Analysis Dashboard

### Purpose

Understand customer behaviour through RFM Analysis.

### Visuals

- Customer Segmentation
- Top Customers
- Customer Value Distribution
- Recency Analysis
- Frequency Analysis
- Monetary Analysis

### Dashboard Preview

![Customer Dashboard](dashboards/powerbi/images/customers.png)

---

## 4. Logistics & Delivery Dashboard

### Purpose

Evaluate operational efficiency and delivery performance.

### KPIs

- Average Delivery Days
- On-Time Delivery Rate
- Late Deliveries
- Average Freight Cost

### Visuals

- Delivery Status
- Delivery Trend
- Delivery by State
- Freight Analysis

### Dashboard Preview

![Logistics Dashboard](dashboards/powerbi/images/logistics.png)

---

## 5. Business Insights Dashboard

### Purpose

Summarize the most important analytical findings for management.

### Revenue Insights

- Highest Revenue State
- Best Performing Category
- Peak Sales Month

### Customer Insights

- Largest Customer Segment
- Average Customer Value
- Customer Retention Opportunity

### Operational Insights

- Delivery Performance
- Logistics Efficiency

### Dashboard Preview

![Business Insights](dashboards/powerbi/images/business.png)

---

## 6. Strategic Recommendations

### Purpose

Convert analytical findings into actionable business recommendations.

### Key Recommendations

- Introduce a customer loyalty program to improve customer retention.
- Increase marketing investment in São Paulo, the company's highest revenue-generating market.
- Expand the Health & Beauty category, the strongest-performing product category.
- Improve delivery performance in slower regions to enhance customer satisfaction.
- Promote cross-selling strategies to increase Average Order Value.

### Dashboard Preview

![Strategic Recommendations](dashboards/powerbi/images/recommendation.png)

---

# Power BI Business Insights

## Revenue

- São Paulo generated approximately **$5.2M**, making it the company's strongest market.
- Health & Beauty generated approximately **$1.26M**, making it the highest-performing product category.
- November 2017 recorded the highest monthly revenue.

---

## Customers

- Loyal Customers represent **39.33%** of the customer base.
- Average Customer Value is approximately **$142**.
- Average customer recency is **244 days**.
- Approximately **96.27%** of customers made only one purchase, highlighting a significant customer retention opportunity.

---

## Operations

- Delivery performance remains reliable overall.
- Regional delivery times vary across states.
- Freight cost analysis highlights opportunities for logistics optimization.

---

# Executive Summary

The Power BI dashboards transform complex transactional data into meaningful business intelligence.

The analysis demonstrates that while Olist maintains strong revenue performance, future growth depends largely on improving customer retention, optimizing logistics performance, and investing in high-performing markets and product categories.

The report provides executives with a complete view of business performance while supporting strategic decision-making through interactive dashboards and actionable recommendations.


# Stage 4 — Tableau Business Intelligence (Planned)

## Objective

The Tableau stage extends the Business Intelligence workflow by recreating selected dashboards using Tableau to demonstrate dashboard development across multiple BI platforms.

While the primary reporting solution for this project was developed in Power BI, Tableau will be used to showcase additional visualization techniques and interactive storytelling capabilities.

---

## Planned Dashboards

### Executive Dashboard

- Revenue KPIs
- Monthly Revenue Trend
- Year-over-Year Growth
- Average Order Value

**Preview**

![Tableau Executive Dashboard](dashboards/tableau/images/executive.png)

---

### Sales Performance Dashboard

- Revenue by Product Category
- Revenue by State
- Product Contribution
- Geographic Performance

**Preview**

![Tableau Sales Dashboard](dashboards/tableau/images/tableau_sales_dashboard.png)

---



![Tableau Charts](dashboards/tableau/images/pareto_category.png)
![Tableau Charts](dashboards/tableau/images/pareto_product.png)
![Tableau Charts](dashboards/tableau/images/revenue_category.png)
![Tableau Charts](dashboards/tableau/images/monthly_revenue_trend.png)
![Tableau Charts](dashboards/tableau/images/monthly_moving_average.png)


---

## Tableau Concepts to be Demonstrated

- Parameters
- Sets
- Groups
- Bins
- Histograms
- Level of Detail (LOD) Expressions
- Table Calculations
- Dashboard Actions
- Interactive Filters
- Story Points

---

## Tableau Status

- ✅ SQL Analytics Completed
- ✅ Python Analytics Completed
- ✅ Power BI Dashboards Completed
- 🚧 Tableau Dashboards Planned

---

# Repository Structure

```text
olist-ecommerce-business-intelligence/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── sql/
│   ├── data_cleaning.sql
│   ├── exploratory_queries.sql
│   └── business_analysis.sql
│
├── python/
│   ├── notebooks/
│   ├── scripts/
│   └── visuals/
│
├── dashboards/
│   ├── powerbi/
│   │   ├── Olist_Business_Intelligence.pbix
│   │   └── images/
│   │       ├── executive_dashboard.png
│   │       ├── sales_dashboard.png
│   │       ├── customer_dashboard.png
│   │       ├── logistics_dashboard.png
│   │       ├── business_insights_dashboard.png
│   │       └── strategic_recommendations_dashboard.png
│   │
│   └── tableau/
│       ├── workbook.twbx
│       └── images/
│
├── reports/
│   ├── documentation/
│   └── visuals/
│
├── README.md
│
└── LICENSE
```

---

# Technologies Used

### Database

- MySQL

### Programming

- Python

### Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLAlchemy

### Business Intelligence

- Power BI
- Power Query
- DAX
- Tableau

### Version Control

- Git
- GitHub

---

# Key Business Insights

### Revenue

- São Paulo generated the highest revenue.
- Health & Beauty is the highest-performing category.
- November 2017 recorded peak sales.

---

### Customers

- Loyal Customers form the largest customer segment.
- Average Customer Value is approximately **$142**.
- Customer retention is the largest business opportunity.

---

### Operations

- Delivery performance remains strong.
- Freight costs vary significantly by region.
- Logistics optimization can improve customer satisfaction.

---

# Strategic Recommendations

- Introduce customer loyalty programs to improve repeat purchases.
- Increase marketing investment in São Paulo.
- Expand high-performing product categories.
- Improve delivery performance in slower regions.
- Implement cross-selling strategies to increase Average Order Value.

---

# Skills Demonstrated

This project demonstrates practical experience in:

### Data Analytics

- Data Cleaning
- Exploratory Data Analysis
- Business Analysis

### SQL

- Joins
- CTEs
- Window Functions
- Aggregations
- Advanced Queries

### Python

- Pandas
- Data Manipulation
- Statistical Analysis
- Business Visualization

### Power BI

- Data Modeling
- DAX
- Time Intelligence
- Dashboard Development
- KPI Design
- Business Storytelling

### Business Intelligence

- Executive Reporting
- Customer Segmentation (RFM)
- Sales Analytics
- Logistics Analytics
- Strategic Decision Support

---

# Future Enhancements

- Tableau Dashboard Development
- Sales Forecasting
- Customer Churn Prediction
- Market Basket Analysis
- Recommendation System
- Interactive Web Deployment
- Power BI Service Publishing

---

# Author

**Abe Temitope Moses**

**Data Analyst | Business Intelligence Developer**

Bethrass Solution Limited

### Connect with Me

- LinkedIn: https://www.linkedin.com/in/abelytics
- GitHub: https://github.com/abe-temitope
- Tableau Public: https://public.tableau.com/app/profile/abelytics
- Website: https://sites.google.com/view/abelytics

---

# License

This project is intended for educational, portfolio, and demonstration purposes.

---

# Acknowledgements

Dataset provided by **Olist** and made publicly available through Kaggle for educational and analytical purposes.