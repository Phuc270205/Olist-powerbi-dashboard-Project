# Olist E-Commerce Sales, Delivery & Customer Experience Dashboard (Power BI)

## Project Overview
This project is an interactive Power BI dashboard built using the Olist Brazilian E-Commerce dataset. It analyzes sales performance, product category trends, delivery performance, payment behavior, and customer review patterns to support business decision-making.

## Objective
The goal of this project was to build a business-focused dashboard that answers questions such as:
- How is overall revenue performing over time?
- Which product categories generate the most revenue and orders?
- Which states contribute the most revenue?
- How efficient is delivery performance?
- How do customers rate their experience?
- Which payment methods and installment patterns are most common?

## Dataset
👉 **[Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)**       

Main tables used:
- Orders
- OrderItems
- Payments
- Customers
- Products
- Reviews

Additional work completed:
- Created a Date table
- Merged product category translation into Products
- Built a relational Power BI data model
- Created DAX measures for KPI reporting

## Tools Used
- Power BI
- Power Query
- DAX
- CSV data files

## Dashboard Pages

### 1. Executive Overview
Includes:
- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Cancellation Rate
- Revenue trend by quarter
- Revenue by state
- Delivered orders and order status distribution

### 2. Product Performance
Includes:
- Revenue by category
- Orders by category
- Category performance table
- Revenue vs freight by category

### 3. Delivery Performance
Includes:
- Average delivery days
- On-time delivery rate
- Late delivery rate
- Average delivery days by state
- Late orders by quarter

### 4. Reviews and Payments
Includes:
- Total payment value by payment type
- Average review score
- Average review score by category
- Average review score by state
- Orders by payment installments

## Key KPIs
- Total Revenue: 13,406,593.94
- Total Orders: 97,256
- Total Customers: 96,096
- Average Order Value: 137.85
- Cancellation Rate: 0.46%
- Average Delivery Days: 12.49 days
- On-Time Delivery Rate: 91.89%
- Late Delivery Rate: 8.10%
- Average Review Score: 4.11

## Key Insights
1. Revenue was concentrated in a small number of states, with SP contributing the most by a large margin.
2. Product performance was uneven across categories; health_beauty, watches_gifts, and bed_bath_table were among the strongest revenue drivers.
3. Bed_bath_table generated the highest number of orders, showing that high order volume and high revenue are not always led by the same category.
4. Delivery performance was generally strong, with an on-time delivery rate above 90%, although some states showed much longer average delivery times than others.
5. Credit card payments dominated total payment value, while higher installment counts were much less common.
6. Customer review scores were relatively stable overall, with an average rating above 4.0.

## What I Learned
Through this project, I practiced:
- data modeling in Power BI
- creating DAX measures
- designing multi-page dashboards
- building business KPIs
- translating raw e-commerce data into practical insights
