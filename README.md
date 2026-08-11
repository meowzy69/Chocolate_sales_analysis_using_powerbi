# Chocolate Sales Analysis Using Power BI

## Project Overview

This Power BI project analyzes chocolate sales performance across products, sales channels, regions, and time periods. The dashboard provides insights into sales, profitability, product performance, and geographic performance to help identify the key drivers of business performance.

## Project Objective

The objective of this project is to analyze chocolate sales data and answer key business questions such as:

- Which sales channels generate the most sales?
- Which products generate the highest profit?
- Which product categories perform best?
- Which regions generate the highest sales and profit?
- How do sales and profit change over time?
- Which areas present opportunities for improving business performance?

## Tools Used

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel / CSV

## Dataset Structure

The project uses a fact-and-dimension data model consisting of:

- `FactSales` — Contains transaction-level sales, quantity, pricing, discounts, costs, revenue, and profit information.
- `DimProduct` — Contains product names, categories, subcategories, cocoa percentage, pack size, pricing, and product attributes.
- `DimChannel` — Contains sales channel information.
- `DimGeography` — Contains geographic information including regions, states, and cities.
- `DimDate` — Contains date-related information used for time-based analysis.

## Data Cleaning and Transformation

The data was prepared using Power Query before building the dashboard.

Key preparation steps included:

- Reviewing and validating the fact and dimension tables.
- Checking and correcting data types.
- Checking for missing and inconsistent values.
- Preparing date fields for time-based analysis.
- Establishing relationships between fact and dimension tables.
- Structuring the data model for interactive reporting.

## Dashboard Analysis

The dashboard focuses on sales performance, profitability, product performance, sales channels, geography, and time-based trends.

### Sales Channel Analysis

A pie chart is used to analyze sales contribution by sales channel and understand how different channels contribute to overall sales.

### Product-wise Profit Analysis

A clustered column chart compares profit across individual products to identify the products contributing the most to overall profitability.

### Product Category Analysis

The dashboard analyzes sales and profit across product categories to identify high-performing categories and understand their contribution to overall business performance.

### Geographic Analysis

Regional analysis is used to identify areas generating higher levels of sales and profit.

### Time-based Analysis

Date fields are used to analyze sales and profitability across different time periods and identify changes in business performance.

## Key Insights

- Retail is the leading sales channel by net sales.
- Gift Boxes generate the highest sales and profit among product categories.
- New Year Hamper is the highest-profit individual product in the dataset.
- South is the leading region by net sales and profit.
- Sales and profit trends can be analyzed across different time periods to identify changes in business performance.

## Key Metrics

The analysis includes the following important business metrics:

- Gross Sales
- Discount Amount
- Net Sales
- Quantity Sold
- Unit Price
- Cost of Goods
- Profit
- Discount Percentage

These metrics allow the dashboard to evaluate both revenue generation and profitability.

## Dashboard Preview


## 📊 Dashboard

![Chocolate Sales Dashboard](reports/Chocolate_sales_dashboard.png)

## Repository Structure

```text
Chocolate_sales_analysis_using_powerbi
│
├── Clean_data
│   └── Cleaned dataset files
│
├── raw_data
│   └── Original dataset files
│
├── reports
│   ├── Power BI dashboard (.pbix)
│   └── Dashboard screenshot (.png)
│
└── README.md
```
