# Retail Performance Analysis

## Project Objective
The objective of this project is to provide an executive-level view of
retail performance by analysing sales value, customer volume, and
profitability trends over time. The dashboard is designed to support
decision-making around growth, seasonality, customer behaviour, and
regional performance.

---

## Key Business Questions Answered
- Is the business growing year-over-year and month-over-month?
- How are sales and customer volumes trending over time?
- Are there clear seasonal patterns in sales or customers?
- Which customer segments and regions drive the most value?
- Which product sub-categories are gaining or losing customers?

---

## Key Metrics & Calculations
- Total Sales (YoY 12-month rolling)
- Total Customers (YoY 12-month rolling)
- Year-over-Year (YoY %) change
- Month-over-Month (MoM %) change
- Rolling 3-month average (Sales & Customers)
- Customer distribution by Segment, Region, and State

---

## Dashboard Pages Overview

### 1. Retail Performance Overview
An executive summary view highlighting overall sales and customer
performance using YoY and MoM comparisons. Includes segment contribution,
top and bottom sub-categories by customer growth, and regional customer
distribution.

### 2. Trends / Time Analysis
A time-series analysis of monthly sales and customer trends, including
rolling 3-month averages to smooth volatility. This page highlights
growth momentum, seasonality, and the relationship between customer
volume and average sales over time.

### 3. Customer Insights
A customer-focused view analysing geographic performance by state,
top and bottom performing regions, customer value by segment, and
category-level performance using customer volume versus total sales.

---

## Dataset
The report is built using a retail transactions dataset containing
orders, customers, products, segments, regions, and dates.

- Time period: 2015–2018
- Data modelled using a star schema
- Dedicated date dimension used for all time-based calculations

---

## Tools & Techniques Used
- Power BI
- DAX (YoY, MoM, rolling averages, ranking logic)
- Time intelligence calculations
- Star schema data modelling
- Executive-focused dashboard design

---

## How to Open the Report
1. Download the `RetailPerformance.pbix` file
2. Open the file using Power BI Desktop
3. Refresh the data if prompted

---

## Portfolio
A full business-focused case study and dashboard walkthrough is
available here:
[[Malusi Tuku | Business Intelligence Portfolio](https://www.notion.so/Sales-Performance-Trend-Analysis-2dcf8b4a931a8090a185d9f74b598a5b))
