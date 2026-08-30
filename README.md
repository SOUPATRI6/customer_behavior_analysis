# Customer Shopping Behavior Analysis

## 📌 Project Overview

This project presents an end-to-end analysis of customer shopping behavior using Python, PostgreSQL, SQL, and Power BI.

The objective is to transform raw customer transaction data into actionable insights related to customer spending, purchasing patterns, discounts, subscriptions, product performance, and customer segmentation.

## 🎯 Business Objectives

- Understand customer purchasing and spending patterns
- Evaluate subscription and discount behavior
- Identify high-value and repeat customer segments
- Analyze product and category performance
- Examine revenue contribution across customer demographics
- Develop an interactive dashboard for business reporting

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data preparation and analysis |
| Pandas | Data cleaning and transformation |
| PostgreSQL | Data storage |
| SQL | Business analysis and segmentation |
| Power BI | Interactive visualization and reporting |

## 🔄 Project Workflow

**Data → Python/Pandas → PostgreSQL → SQL Analysis → Power BI → Insights**

### 1. Data Preparation

Python and Pandas were used to prepare the dataset for analysis.

Key steps included:

- Handling missing review ratings using category-level median values
- Standardizing column names
- Creating customer age groups
- Converting purchase frequency into an analytical format
- Removing redundant fields

### 2. SQL Analysis

The cleaned dataset was loaded into PostgreSQL and analyzed using SQL.

The analysis covered:

- Average and total customer spending
- Discount usage and spending behavior
- Subscriber vs. non-subscriber performance
- Customer segmentation based on previous purchases
- Product and category performance
- Repeat buyer behavior
- Revenue contribution by age group
- Shipping and review patterns

### 3. Power BI Dashboard

An interactive Power BI dashboard was developed to communicate the analysis through:

- KPI cards
- Revenue and sales analysis
- Subscription analysis
- Category-level performance
- Age-group analysis
- Interactive slicers and filters

## 📊 Key Metrics

- **3,900** Transactions
- **$59.76** Average Purchase Amount
- **3.75** Average Review Rating
- **27%** Subscribers
