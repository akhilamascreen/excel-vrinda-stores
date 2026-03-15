# Vrinda Store Sales Data Analysis (Excel)

## Project Overview

This project analyzes sales data from **Vrinda Store** using Microsoft Excel to identify key business insights related to customer demographics, sales performance, and order patterns. The goal of the project is to demonstrate how Excel can be used for **data cleaning, exploratory analysis, and dashboard creation**.

The project was completed as a **learning exercise while following a data analytics tutorial by Rishab Sharma**, and focuses on building practical skills in Excel-based data analysis.


---

## Dataset Description

The dataset contains information about **customer orders, product categories, sales channels, and demographics**.

### Key Variables

| Variable | Description |
|--------|-------------|
| Order ID | Unique identifier for each order |
| Customer ID | Unique identifier for each customer |
| Customer Gender | Gender of the customer |
| Age | Customer age |
| Date | Date of placing order |
| Order Status | Delivery status of the order |
| Channel | Sales channel (Amazon, Flipkart, Myntra, etc.) |
| SKU | Unique identifier for each product |
| Category | Product category |
| Size | Size of the product (S,M,L, etc.) |
| Quantity | Number of items ordered |
| Amount | Order value |
| State | Customer location |
| City | Customer's city |

The dataset enables analysis of **customer behavior, sales distribution, and regional performance**.

---

## Project Workflow

The analysis follows a structured workflow typically used in data analytics projects.

### 1. Data Cleaning

Data preprocessing was performed to ensure the dataset was suitable for analysis.

Tasks included:

- Removing duplicate records
- Standardizing categorical variables
- Checking for missing values
- Formatting numeric fields

These steps ensure data consistency before performing analysis.

---

### 2. Data Processing

Additional columns were created to simplify analysis.

Examples include:

- **Age Groups** to segment customers

Example formula used:

```
=IF(E2>=50,"Senior",IF(E2>=30,"Adult","Teenager"))
```

This allows demographic segmentation for further analysis.

- **Month** to check for sales by month

Example formula used:

```
=TEXT(G2,"mmm")
```
---

### 3. Exploratory Data Analysis

Excel **Pivot Tables** were used to explore relationships in the dataset.

Analyses performed include:

- Sales by **Gender**
- Sales by **Age Group**
- Sales by **State**
- Sales by **Sales Channel**
- Sales by **Product Category**

These analyses help identify patterns in customer purchasing behavior.

---

### 4. Data Visualization

Charts were created using **Excel Pivot Charts** to visually communicate key insights.

Types of charts used:

- Bar charts
- Column charts
- Pie charts
- Line charts
- Stacked charts

These visualizations make it easier to understand trends in the data.

---

### 5. Interactive Dashboard

An **Excel dashboard** was created to summarize key metrics and insights.

The dashboard includes:

- Sales by gender
- Orders by age group
- Sales distribution by state
- Channel-wise sales comparison
- Order Status
- Monthly sales

Interactive **slicers** allow users to filter the dashboard dynamically based on category, channel and size.

---

## Key Insights

Some insights that can be derived from the analysis include:

- Which **age groups generate the highest sales** ?
- Which **states contribute most to revenue** ?
- The **most popular sales channels**?
- Product categories with the highest order volume

These insights can support **business decision-making and marketing strategies**.

---

## Skills Demonstrated

This project demonstrates practical skills relevant to **data analytics roles**.

### Data Analysis
- Data cleaning
- Data transformation
- Exploratory data analysis

### Excel Techniques
- Pivot tables
- Pivot charts
- Excel formulas
- Interactive dashboards
- Data filtering using slicers

### Analytical Thinking
- Customer segmentation
- Sales trend analysis
- Business insight generation

---


## Learning Source

This project was created as a **learning exercise by following an online tutorial on Excel data analysis**.

This repository is shared for **educational and portfolio purposes**.

---
