<p align="center">
  <img src="assets/images/olist_banner.png" width="100%" alt="Olist E-Commerce Business Intelligence and Customer Analytics Project">
</p>

<p align="center">
  <img src="assets/images/bethrass_logo.png" width="140" alt="Bethrass Solution Limited Logo">
</p>

<h1 align="center">
  End-to-End Business Intelligence Analysis of the Olist E-Commerce Dataset
</h1>

<p align="center">
  <strong>SQL • Python • Power BI • Tableau</strong>
</p>

<p align="center">
  <img src="assets/images/executive.png" width="900" alt="Executive Dashboard">
</p>

---

## Project Overview

This project demonstrates an end-to-end **Business Intelligence and Data Analytics workflow** using the Brazilian Olist E-Commerce Dataset.

The project showcases how raw transactional data can be transformed into actionable business insights through:

* SQL data cleaning and business analysis
* Python exploratory data analysis and visualization
* Power BI data modeling and interactive dashboard development
* Tableau visualization and analytical storytelling

The complete workflow follows the analytics lifecycle from **data preparation and analysis to visualization, business insights, and strategic recommendations**.

The primary objective is to help business stakeholders understand:

* Sales performance
* Customer behavior
* Product performance
* Revenue trends
* Logistics efficiency
* Customer retention opportunities
* Strategic growth opportunities


# Business Problem

E-commerce businesses generate large volumes of transactional, customer, product, payment, and logistics data. However, raw data alone does not provide decision-makers with the information required to improve business performance.

This project analyzes the Brazilian Olist E-Commerce Dataset to answer key business questions related to:

* Revenue growth and sales performance
* Customer purchasing behavior and retention
* Product and category performance
* Delivery and logistics efficiency
* Geographic revenue concentration
* Strategic growth opportunities

The objective is to transform raw relational data into reliable business intelligence that can support data-driven decision-making.

---

# Project Objectives

The project aims to:

* Clean and validate a relational e-commerce dataset.
* Perform exploratory and business analysis using SQL.
* Conduct deeper exploratory data analysis using Python.
* Perform customer segmentation using RFM analysis.
* Analyze revenue, products, customers, and logistics performance.
* Build interactive Business Intelligence dashboards using Power BI.
* Develop analytical visualizations and storytelling dashboards using Tableau.
* Translate analytical findings into actionable business recommendations.

---

# Project Architecture

The project follows a structured end-to-end analytics workflow:

```text
Raw E-Commerce Dataset
        │
        ▼
Data Cleaning & Validation
        │
        ▼
SQL Business Analysis
        │
        ▼
Python Exploratory Data Analysis
        │
        ▼
Customer & Product Segmentation
        │
        ▼
Power BI Data Modeling
        │
        ▼
DAX Measures & KPI Development
        │
        ▼
Interactive BI Dashboards
        │
        ▼
Business Insights
        │
        ▼
Strategic Recommendations
```

---

# Project Stages

The project is organized into four analytical stages:

| Stage       | Primary Focus                                         | Main Tools |
| ----------- | ----------------------------------------------------- | ---------- |
| **Stage 1** | Data cleaning, validation, and business analysis      | MySQL      |
| **Stage 2** | Exploratory analysis, segmentation, and visualization | Python     |
| **Stage 3** | Interactive Business Intelligence reporting           | Power BI   |
| **Stage 4** | Advanced visualization and analytical storytelling    | Tableau    |

Each stage builds on the previous one, demonstrating how the same business problem can be analyzed progressively using different analytical and Business Intelligence tools.


# Stage 1 — SQL Analytics

## Objective

The SQL stage establishes the analytical foundation of the project.

The relational Olist dataset was explored, cleaned, validated, and analyzed using MySQL to transform multiple transactional tables into business-ready insights.

This stage focused on understanding the relationships between customers, orders, products, sellers, payments, reviews, and delivery information.

---

## Tools Used

* MySQL
* MySQL Workbench

---

## Skills Demonstrated

* Relational Data Analysis
* Data Cleaning and Validation
* Complex SQL Joins
* Common Table Expressions (CTEs)
* Window Functions
* Aggregations
* Subqueries
* Customer Segmentation
* Product Performance Analysis
* Revenue Analysis
* Delivery Performance Analysis

---

## SQL Business Questions

### Revenue Analysis

* How does revenue change over time?
* Which months and years generate the highest revenue?
* Which states generate the most revenue?
* Which product categories contribute the most revenue?

### Customer Analysis

* How many customers make only one purchase?
* How many customers make repeat purchases?
* What is the revenue contribution of one-time and repeat customers?
* What is the average order value by customer type?

### Product Analysis

* Which products generate the highest revenue?
* Which products have the highest demand?
* Which products generate high revenue but have relatively low demand?
* How can products be segmented according to value and demand?

### Logistics Analysis

* What is the average delivery time?
* How does actual delivery time compare with the estimated delivery date?
* Which regions experience slower delivery?
* How does freight cost vary across the marketplace?

---

## Sample SQL Analysis

### 1. Monthly Revenue Trend

```sql
SELECT
    YEAR(order_purchase_timestamp) AS year,
    MONTHNAME(order_purchase_timestamp) AS month_name,
    SUM(price) AS revenue
FROM orders AS o
JOIN order_items AS oi
    ON o.order_id = oi.order_id
GROUP BY
    YEAR(order_purchase_timestamp),
    MONTH(order_purchase_timestamp),
    MONTHNAME(order_purchase_timestamp)
ORDER BY
    year,
    MONTH(order_purchase_timestamp);
```

### Business Purpose

This analysis creates a monthly revenue trend that can be used to identify:

* seasonal patterns;
* peak sales periods;
* revenue growth trends;
* periods requiring additional inventory or marketing investment.

---

### 2. Customer Segmentation: One-Time vs Repeat Customers

```sql
WITH customer_orders AS (

    SELECT
        c.customer_unique_id,
        COUNT(DISTINCT o.order_id) AS total_orders,
        SUM(oi.price) AS total_revenue

    FROM customers AS c

    JOIN orders AS o
        ON c.customer_id = o.customer_id

    JOIN order_items AS oi
        ON o.order_id = oi.order_id

    GROUP BY
        c.customer_unique_id
)

SELECT
    CASE
        WHEN total_orders = 1 THEN 'One-Time Customer'
        ELSE 'Repeat Customer'
    END AS customer_status,

    COUNT(*) AS customers,
    SUM(total_revenue) AS revenue,
    AVG(total_revenue / total_orders) AS average_order_value

FROM customer_orders

GROUP BY
    customer_status;
```

### Business Purpose

This analysis measures customer retention behavior by comparing:

* one-time customers;
* repeat customers;
* customer population size;
* revenue contribution;
* average order value.

The results help identify customer retention and loyalty opportunities.

---

### 3. Product Performance Ranking

```sql
WITH product_performance AS (

    SELECT
        product_id,
        COUNT(*) AS total_orders,
        SUM(price) AS total_revenue

    FROM order_items

    GROUP BY
        product_id
)

SELECT
    product_id,
    total_orders,
    total_revenue,

    NTILE(4) OVER (
        ORDER BY total_revenue DESC
    ) AS revenue_quartile,

    RANK() OVER (
        ORDER BY total_revenue DESC
    ) AS revenue_rank

FROM product_performance;
```

### Business Purpose

This analysis ranks products according to revenue contribution and groups them into revenue quartiles.

It supports:

* product prioritization;
* revenue concentration analysis;
* identification of high-value products;
* product portfolio analysis.

---

# SQL Stage Findings

The SQL analysis revealed several important business patterns:

### Payment Behavior

* Credit cards were the dominant payment method.

### Customer Behavior

* The customer base is heavily dominated by one-time buyers.
* Repeat customers represent an important opportunity for long-term retention and revenue growth.

### Revenue Performance

* Revenue demonstrates seasonal patterns.
* Revenue is geographically concentrated, with São Paulo generating the highest revenue.

### Product Performance

* Revenue is concentrated among a relatively small number of products and categories.
* High-revenue products are not always the products with the highest purchase frequency.

### Logistics

* Actual delivery performance generally compares favorably with estimated delivery timelines.
* Delivery performance varies across geographic regions.

---

## SQL Stage Summary

The SQL stage transformed the raw relational Olist dataset into structured business information.

It established the foundation for the subsequent Python analysis and Power BI data model by identifying key business metrics, customer behavior patterns, product performance trends, revenue drivers, and logistics insights.


# Stage 2 — Python Analytics and Exploratory Data Analysis

## Objective

The Python stage extends the SQL analysis through exploratory data analysis, feature engineering, customer segmentation, product analysis, statistical summaries, and data visualization.

Python was used to investigate patterns in the data, identify relationships between business variables, and prepare analytical outputs for visualization and dashboard development.

---

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SQLAlchemy

---

## Skills Demonstrated

* Data Loading and Integration
* Data Cleaning and Transformation
* Exploratory Data Analysis (EDA)
* Feature Engineering
* Statistical Analysis
* Customer Segmentation
* RFM Analysis
* Product Performance Analysis
* Data Visualization
* Business Insight Generation

---

## Key Python Analyses

### Revenue Trend Analysis

Monthly and yearly revenue trends were analyzed to identify:

* revenue growth patterns;
* seasonal sales behavior;
* peak revenue periods;
* changes in business performance over time.

### Customer Behavior Analysis

Customer purchasing behavior was analyzed to understand:

* one-time versus repeat purchasing;
* customer revenue contribution;
* average customer value;
* purchase frequency;
* customer retention opportunities.

### RFM Customer Segmentation

RFM analysis was used to segment customers according to:

* **Recency** — how recently a customer made a purchase;
* **Frequency** — how often a customer made a purchase;
* **Monetary Value** — how much revenue a customer generated.

Customers were assigned RFM scores and grouped into behavioral segments such as:

* Champions;
* Loyal Customers;
* Potential Loyalists;
* New Customers;
* At Risk Customers;
* Lost Customers.

This analysis provided a framework for identifying customer retention and reactivation opportunities.

---

## Sample Python Analysis

### 1. Monthly Revenue Trend

```python id="7pkqly"
monthly_revenue = (
    merged_orders
    .groupby(["year", "month_name"])
    .agg(
        revenue=("price", "sum")
    )
    .reset_index()
)
```

### What it does

This transformation:

* groups transactions by year and month;
* calculates total revenue;
* creates a dataset suitable for trend visualization.

---

### 2. Customer Revenue Segmentation

```python id="jj9hsp"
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
    customer_status_summary["total_revenue"]
    / customer_status_summary["total_revenue"].sum()
) * 100
```

### What it does

This analysis calculates:

* customer groups;
* total orders;
* total revenue;
* percentage contribution to overall revenue.

---

### 3. Product Performance Segmentation

```python id="cq7r8d"
revenue_threshold = product_summary["total_revenue"].mean()

units_threshold = product_summary["total_orders"].mean()


def segment(row):

    if (
        row["total_revenue"] >= revenue_threshold
        and row["total_orders"] >= units_threshold
    ):
        return "High Value & High Demand"

    elif row["total_revenue"] >= revenue_threshold:
        return "High Value & Low Demand"

    elif row["total_orders"] >= units_threshold:
        return "Low Value & High Demand"

    else:
        return "Low Value & Low Demand"


product_summary["segment"] = (
    product_summary.apply(segment, axis=1)
)
```

### What it does

Products are classified according to two dimensions:

* revenue contribution;
* purchase demand.

This produces four analytical segments:

| Revenue | Demand | Segment                  |
| ------- | ------ | ------------------------ |
| High    | High   | High Value & High Demand |
| High    | Low    | High Value & Low Demand  |
| Low     | High   | Low Value & High Demand  |
| Low     | Low    | Low Value & Low Demand   |

---

# Python Visualizations

## Monthly Revenue Trend

This visualization shows how revenue changes over time and helps identify seasonal sales patterns and peak revenue periods.

![Monthly Revenue Trend](python/images/monthly_trends.jpg)

---

## Product Performance Segmentation

A scatter plot was used to compare product revenue against demand.

This helps identify:

* high-value products;
* high-demand products;
* products with strong revenue but lower demand;
* products with lower revenue and lower demand.

![Product Performance Segmentation](python/images/product_segmentation.jpg)

---

## Customer Segmentation

Customer segments were visualized to understand the composition of the customer base.

![Customer Segmentation](python/images/customer_segmentation.jpg)

---

# Python Stage Key Findings

### Customer Insights

* The customer base is dominated by one-time buyers.
* Repeat customers represent an important retention opportunity.
* RFM segmentation identifies different customer behaviors requiring different engagement strategies.

### Product Insights

* Revenue is concentrated among a smaller number of products and categories.
* High-value products are not always the products with the highest purchase frequency.
* Product segmentation supports differentiated product strategies.

### Revenue Insights

* Revenue demonstrates clear seasonal patterns.
* Certain periods generate significantly higher sales than others.

### Analytical Value

The Python stage provided deeper exploratory analysis and prepared analytical insights for the Power BI and Tableau dashboard stages.


# Stage 3 — Power BI Business Intelligence

## Objective

The Power BI stage transforms the analytical outputs from the SQL and Python stages into an interactive Business Intelligence reporting solution.

The dashboard was designed to provide stakeholders with a consolidated view of:

* Sales performance
* Revenue trends
* Customer behavior
* Customer segmentation
* Product performance
* Logistics performance
* Geographic revenue distribution
* Strategic business opportunities

---

## Power BI Data Model

The Power BI solution uses a relational data model connecting the major business entities in the Olist marketplace.

The model includes:

* Customers
* Orders
* Order Items
* Products
* Sellers
* Payments
* Reviews
* Geolocation
* RFM Customer Analysis

The data model supports analysis across:

* customer behavior;
* orders and revenue;
* product performance;
* seller performance;
* payment behavior;
* customer reviews;
* delivery performance;
* geographic distribution.

---

## Power BI Skills Demonstrated

* Data Import and Transformation
* Data Modeling
* Relationship Management
* Star Schema Concepts
* DAX Measures
* Calculated Columns
* KPI Development
* RFM Analysis
* Customer Segmentation
* Interactive Filtering
* Drill-Through Analysis
* Dashboard Design
* Business Intelligence Storytelling

---

# Power BI Dashboard Structure

The Power BI solution is organized into dedicated analytical dashboards.

---

## 1. Executive Dashboard

The Executive Dashboard provides a high-level overview of overall business performance.

### Key Metrics

* Total Revenue
* Total Orders
* Total Customers
* Average Order Value
* Average Customer Value
* Average Recency
* Total Products
* On-Time Delivery Rate

### Key Visuals

* Revenue trend over time
* Revenue by state
* Revenue by product category
* Order performance
* Customer segment distribution

![Executive Dashboard](dashboards/powerbi/images/executive.png)

---

## 2. Sales Performance Dashboard

The Sales Performance Dashboard focuses on revenue and order performance.

### Analysis Includes

* Monthly revenue trends
* Year-over-year revenue performance
* Monthly order trends
* Average Order Value
* Revenue by customer state
* Revenue contribution by product category
* Payment method distribution

### Key Business Question

> When, where, and through which categories is the business generating the most revenue?

![Sales Performance Dashboard](dashboards/powerbi/images/sales.png)

---

## 3. Customer Analysis Dashboard

The Customer Analysis Dashboard focuses on customer behavior, value, and retention.

### Analysis Includes

* Total customer population
* One-time versus repeat customers
* Average Customer Value
* Average Recency
* Purchase frequency
* RFM customer segmentation
* Customer segment distribution
* Top customers by revenue

### Key Customer Insights

The analysis revealed a highly concentrated one-time customer base, highlighting a significant opportunity to improve customer retention and repeat purchasing.

The RFM analysis also identified customer groups with different behavioral characteristics, allowing retention strategies to be targeted according to customer value and engagement.

![Customer Analysis Dashboard](dashboards/powerbi/images/customers.png)

---

## 4. Product Performance Dashboard

The Product Performance Dashboard evaluates product and category performance.

### Analysis Includes

* Revenue by product category
* Top products by revenue
* Top products by demand
* Product revenue contribution
* High-value versus high-demand products
* Category performance comparison

### Key Business Question

> Which products and categories are driving revenue, and which products have the greatest growth potential?

---

## 5. Logistics Dashboard

The Logistics Dashboard evaluates delivery and operational performance.

### Analysis Includes

* Average delivery time
* Estimated versus actual delivery performance
* On-time delivery performance
* Delivery performance by state
* Freight cost analysis
* Delivery trends

### Key Business Question

> How efficiently is the marketplace fulfilling customer orders?

![Logistics Dashboard](dashboards/powerbi/images/logistics.png)

---

## 6. Business Insights and Recommendations

The final Power BI analysis translates the analytical findings into actionable business recommendations.

| Priority  | Recommendation                             | Expected Impact               |
| --------- | ------------------------------------------ | ----------------------------- |
| 🔴 High   | Introduce a customer loyalty program       | Increase repeat purchases     |
| 🔴 High   | Increase marketing investment in São Paulo | Maximize revenue growth       |
| 🟡 Medium | Expand the Health & Beauty category        | Increase category sales       |
| 🟡 Medium | Improve logistics in slow-delivery states  | Improve customer satisfaction |
| 🟢 Low    | Cross-sell related products                | Increase average order value  |

![Business Recommendations](dashboards/powerbi/images/recommendation.png)

---

# Power BI Key Findings

### Sales Performance

* São Paulo generated the highest revenue, contributing approximately **$5.2 million**.
* November 2017 recorded the highest monthly revenue.
* Health & Beauty was the highest-revenue product category, generating approximately **$1.26 million**.

### Customer Performance

* Loyal Customers represent the largest RFM customer segment.
* Loyal Customers account for approximately **39.33%** of the customer base.
* The average customer value is approximately **$142**.
* Average customer recency is approximately **244 days**.
* One-time customers represent approximately **96.27%** of the customer base.

### Strategic Implication

The extremely high proportion of one-time buyers represents one of the largest opportunities identified in the project.

Even a modest improvement in repeat purchase behavior could significantly improve:

* customer lifetime value;
* revenue stability;
* marketing efficiency;
* long-term customer retention.

---

## Power BI Dashboard File

The completed Power BI dashboard is available in the repository:

```text
dashboards/powerbi/
```

The Power BI report contains interactive dashboards designed for business performance monitoring, customer analysis, product analysis, logistics analysis, and strategic decision-making.


# Stage 4 — Tableau Analytics and Visualization

## Objective

The Tableau stage focuses on advanced data visualization, analytical storytelling, and interactive exploration of the Olist e-commerce data.

While Power BI was used primarily for Business Intelligence reporting and KPI monitoring, Tableau was used to explore advanced visual analytics, trends, relationships, rankings, and analytical patterns.

---

## Tableau Skills Demonstrated

* Interactive Dashboard Design
* Advanced Data Visualization
* Calculated Fields
* Parameters
* Sets
* Groups
* Bins
* Histograms
* Clustering
* Table Calculations
* Level of Detail (LOD) Expressions
* Window Functions
* Running Totals
* Moving Averages
* Pareto Analysis
* Trend Analysis
* Dashboard Actions
* Analytical Storytelling

---

# Tableau Analytical Visualizations

The Tableau analysis includes a collection of analytical charts designed to explore different dimensions of business performance.

---

## Revenue Trend Analysis

Revenue trends were analyzed over time to identify:

* monthly sales patterns;
* seasonal fluctuations;
* revenue growth;
* periods of peak performance.

![Monthly Revenue Trend](dashboards/Tableau/images/monthly_revenue_trend.png)

---

## Month-over-Month Revenue Analysis

Month-over-month analysis was used to evaluate changes in revenue performance between periods.

This helps identify:

* positive growth periods;
* revenue declines;
* seasonal performance changes.

![Month-over-Month Revenue Analysis](dashboards/Tableau/images/mom.png)

---

## Monthly Moving Average

A moving average was used to smooth short-term fluctuations and reveal the underlying revenue trend.

![Monthly Moving Average](dashboards/Tableau/images/monthly_moving_average.png)

---

## Monthly Running Total

The running total visualization tracks cumulative revenue performance over time.

![Monthly Running Total](dashboards/Tableau/images/monthly_running_total.png)

---

## Customer Segmentation

Customer segmentation was visualized to understand the composition of the customer base and identify important customer groups.

![Customer Segmentation](dashboards/Tableau/images/customer_segmentation.png)

---

## Delivery Time Distribution

A distribution analysis was used to understand how delivery times vary across customer orders.

This helps identify:

* typical delivery durations;
* delivery variability;
* unusually long delivery times.

![Delivery Time Distribution](dashboards/Tableau/images/delivery_time_destribution.png)

---

## Revenue by Product Category

Category-level analysis was used to identify the product categories contributing the most revenue.

![Revenue by Product Category](dashboards/Tableau/images/revenue_category.png)

---

## Pareto Analysis

Pareto analysis was used to identify the products and categories contributing the largest share of revenue.

This supports the business principle that a relatively small number of products or categories may contribute a disproportionately large share of total revenue.

### Analysis Includes

* cumulative revenue contribution;
* product ranking;
* category concentration;
* identification of high-impact products.

![Pareto Analysis by Category](dashboards/Tableau/images/pareto_category.png)

![Pareto Analysis by Product](dashboards/Tableau/images/pareto_product.png)

---

## Category Performance and Customer Reviews

Product category performance was compared against customer review ratings to explore the relationship between commercial performance and customer satisfaction.

![Top Categories by Review Rating](dashboards/Tableau/images/top_category_by_review.png)

---

## Late Delivery Analysis

Late delivery patterns were analyzed to identify relationships between delivery performance and customer experience.

![One-Time Customer Late Delivery Analysis](dashboards/Tableau/images/one-time_late_delivery.png)

---

# Tableau Dashboard

The Tableau dashboards combine multiple visualizations into interactive analytical views.

The dashboards enable users to explore:

* revenue trends;
* product categories;
* customer segments;
* delivery performance;
* product concentration;
* analytical trends over time.

![Tableau Executive Dashboard](dashboards/Tableau/images/executive.png)

---

## Tableau Stage Summary

The Tableau stage demonstrates the use of advanced visualization techniques to move beyond basic reporting.

The analysis focuses on:

* discovering patterns;
* comparing business segments;
* identifying trends;
* understanding distribution;
* analyzing concentration;
* communicating insights through interactive visual storytelling.

The Tableau dashboards complement the Power BI solution by providing a different analytical perspective on the same e-commerce business.


# Repository Structure

```text
olist-ecommerce-business-intelligence-and-customer-analytics-project/
│
├── assets/
│   └── images/
│       ├── bethrass_logo.png
│       ├── customers.png
│       ├── executive.png
│       ├── logistics.png
│       ├── olist_banner.png
│       ├── sales.png
│       └── ...
│
├── data/
│   ├── raw/
│   │   └── .gitkeep
│   │
│   └── cleaned/
│       └── .gitkeep
│
├── sql/
│   ├── data_cleaning/
│   ├── exploratory_analysis/
│   └── business_analysis/
│
├── python/
│   ├── notebooks/
│   └── images/
│       ├── customer_segmentation.jpg
│       ├── monthly_trends.jpg
│       └── product_segmentation.jpg
│
├── dashboards/
│   │
│   ├── Excel/
│   │   ├── icons/
│   │   └── images/
│   │
│   ├── PowerBI/
│   │   ├── icons/
│   │   └── images/
│   │       ├── business.png
│   │       ├── cover.png
│   │       ├── customers.png
│   │       ├── executive.png
│   │       ├── logistics.png
│   │       ├── recommendation.png
│   │       └── sales.png
│   │
│   └── Tableau/
│       ├── icons/
│       └── images/
│
├── reports/
│   ├── data_profiling/
│   └── visuals/
│
├── README.md
└── .gitignore
```

---

# Technology Stack

## Database and SQL

* MySQL
* MySQL Workbench

### Used For

* Relational data analysis
* Data cleaning
* Data validation
* Business analysis
* Revenue analysis
* Customer analysis
* Product analysis
* Logistics analysis

---

## Python Analytics

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* SQLAlchemy

### Used For

* Exploratory Data Analysis
* Data transformation
* Feature engineering
* Statistical analysis
* Customer segmentation
* RFM analysis
* Product analysis
* Data visualization

---

## Business Intelligence

* Microsoft Power BI
* DAX
* Power Query

### Used For

* Data modeling
* KPI development
* Interactive dashboards
* Customer segmentation
* RFM analysis
* Business performance monitoring
* Strategic recommendations

---

## Data Visualization

* Tableau

### Used For

* Advanced visual analytics
* Analytical storytelling
* Pareto analysis
* Moving averages
* Running totals
* Trend analysis
* Distribution analysis
* Dashboard interactivity

---

# Project Status

## Completed

* [x] Dataset exploration
* [x] Data cleaning and validation
* [x] SQL business analysis
* [x] Python exploratory data analysis
* [x] Customer segmentation
* [x] RFM analysis
* [x] Excel analysis
* [x] Power BI data modeling
* [x] Power BI executive dashboard
* [x] Power BI sales performance dashboard
* [x] Power BI customer analysis dashboard
* [x] Power BI logistics dashboard
* [x] Business insights and recommendations
* [x] Tableau analytical visualizations
* [x] Tableau dashboard development
* [x] Portfolio documentation

---

# Project Deliverables

The project includes:

| Deliverable                      | Tool            |
| -------------------------------- | --------------- |
| Relational data analysis         | MySQL           |
| Exploratory data analysis        | Python          |
| Spreadsheet analysis             | Microsoft Excel |
| Business Intelligence dashboards | Power BI        |
| Advanced visual analytics        | Tableau         |
| Business recommendations         | Power BI        |
| Project documentation            | Markdown        |

---

# Portfolio Value

This project demonstrates the ability to work through a complete analytics workflow:

```text
Data
  ↓
Cleaning
  ↓
Validation
  ↓
SQL Analysis
  ↓
Python EDA
  ↓
Customer & Product Segmentation
  ↓
Excel Analysis
  ↓
Power BI Modeling
  ↓
Interactive Dashboards
  ↓
Tableau Visualization
  ↓
Business Insights
  ↓
Strategic Recommendations
```

The project demonstrates practical skills in:

* Data Analytics
* Business Intelligence
* SQL Development
* Python Analytics
* Data Visualization
* Data Modeling
* DAX
* Customer Analytics
* RFM Segmentation
* Dashboard Engineering
* Business Storytelling
* Strategic Decision Support


# Future Enhancements

The project can be extended with additional analytical capabilities, including:

### Customer Analytics

* Customer cohort analysis
* Retention rate analysis
* Customer lifetime value modeling
* Churn prediction

### Product Analytics

* Product demand forecasting
* Product recommendation systems
* Market basket analysis
* Cross-selling analysis

### Advanced Analytics

* Revenue forecasting
* Time-series forecasting
* Customer churn prediction
* Machine learning-based customer segmentation

### Review Analytics

* Natural Language Processing (NLP)
* Sentiment analysis
* Review topic modeling
* Relationship between review sentiment and repeat purchases

### Application Development

* Streamlit analytics application
* Cloud-based Business Intelligence solution
* Automated data pipelines
* Scheduled dashboard data refreshes

---

# Conclusion

This project demonstrates an end-to-end approach to transforming raw e-commerce data into actionable business intelligence.

Starting with a relational dataset, the analysis progressed through:

1. Data cleaning and validation
2. SQL-based business analysis
3. Python exploratory data analysis
4. Customer and product segmentation
5. Excel analysis
6. Power BI data modeling and dashboard development
7. Tableau analytical visualization
8. Business insights and strategic recommendations

The analysis revealed several important business opportunities, including:

* improving customer retention;
* increasing repeat purchases;
* investing in high-performing geographic markets;
* expanding high-performing product categories;
* improving logistics performance;
* increasing customer value through cross-selling.

The project demonstrates that effective analytics is not simply about producing charts or calculating metrics.

The complete analytical process is:

> **Data → Analysis → Insight → Decision**

---

# Portfolio Value

This project demonstrates practical experience in:

* Data Analytics
* Business Intelligence
* SQL
* Python
* Microsoft Excel
* Power BI
* Tableau
* Data Cleaning
* Data Modeling
* DAX
* Exploratory Data Analysis
* Customer Analytics
* RFM Segmentation
* Product Analytics
* Logistics Analytics
* Dashboard Development
* Data Visualization
* Business Storytelling
* Strategic Decision Support

---

# Author

## Abe Temitope Moses

**Freelance Data Analyst | Business Intelligence Analyst | Data Science Learner**

Founder — **Bethrass Solution Limited**

### Technical Skills

* SQL
* Python
* Excel
* Power BI
* Tableau
* Data Cleaning
* Data Visualization
* Business Intelligence
* Customer Analytics

### Connect With Me

* LinkedIn: [Abe Temitope Moses](https://www.linkedin.com/in/abelytics)
* GitHub: [abe-temitope](https://github.com/abe-temitope)
* Website: [Bethrass Solution Limited](https://sites.google.com/view/abelyticsviz)
* Tableau Public: [Abelytics](https://public.tableau.com/app/profile/abelytics)
