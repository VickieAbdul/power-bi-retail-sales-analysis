# Aura Gear Global — Retail Sales & Returns Analysis (Power BI)

## Project Overview

This project is an end-to-end retail sales analysis built in Power BI using transactional order data from a fictitious company, Aura Gear Global.

The goal of the project is to demonstrate how a Data Analyst:

- Works with real-world retail data

- Builds a clean data model

- Analyzes sales, profit, discounts, and returns

- Translates raw data into business-ready insights

The project follows a practical analytics workflow aligned with how Power BI is used in professional environments.


## Business Context

Aura Gear Global is a retail business selling physical products across multiple regions in the United States.

The business wants to understand:

- Overall sales and profit performance

- Which product categories and sub-categories drive revenue

- The effect of returned orders on business performance

- Regional performance trends over time

## Datasets Used

### Orders Table

Contains transaction-level sales data, including:

- Order and shipping dates

- Customer and geographic details

- Product category and sub-category

- Sales revenue, discounts, quantity sold, and profit


### Returns Table

Contains return status by Order ID:

- Identifies orders that were returned

- Used to analyze the impact of returns on sales and profit

### Data Modeling

- A Calendar (Date) table was created in Power BI to support accurate time-based analysis.

- One-to-many relationships were established:

- Calendar → Orders (Order Date)

- Orders → Returns (Order ID)

This structure ensures:

- Reliable filtering across visuals

- Correct time intelligence calculations

- Clean, performant reporting

### Key Metrics & Analysis

The dashboard focuses on core retail KPIs, including:

Total Sales

Total Profit

Returned Orders Analysis

Sales & Profit Trends over Time

Category and Sub-Category Profit Performance

Sales distribution by product segments

geographic profit Performance

Insights & Business Value

This analysis helps stakeholders:

Identify profitable and unprofitable product categories, subcategories and segments

Understand how discounts affect margins

Monitor sales trends across regions and time periods

Assess the business impact of returned orders

The dashboard is designed to support data-driven decision-making, not just reporting.

Tools & Skills Demonstrated

Power BI

Power Query (data cleaning & transformation)

Data modeling & relationships

DAX measures for KPIs

Business-focused dashboard design

Author

Victoria Abdulkadir
Data Analyst | SQL • Python • Power BI
