# E-Commerce Sales & Profit Analysis

An exploratory data analysis of retail sales and profit trends using the Superstore dataset, with interactive visualizations built in Plotly.

## Problem Statement

Understanding which time periods, product categories, and customer segments drive the most sales and profit is critical for retail decision-making. This project analyzes transaction-level e-commerce data to uncover trends, seasonality, and segment-level profitability.

## Dataset

- **Source:** Sample - Superstore.csv
- **Fields used:** Order Date, Ship Date, Sales, Profit, Category, Sub-Category, Segment

## Approach

1. **Data Preparation**
   - Converted `Order Date` and `Ship Date` to datetime format
   - Extracted Order Year, Order Month, and Order Day of Week as new features

2. **Sales Analysis**
   - Aggregated monthly sales trends
   - Broke down sales by Category and Sub-Category

3. **Profit Analysis**
   - Aggregated monthly profit trends
   - Broke down profit by Category and Sub-Category

4. **Segment Analysis**
   - Compared sales and profit across customer segments (Consumer, Corporate, Home Office)
   - Calculated a **Sales-to-Profit Ratio** per segment to identify which segments convert sales into profit most efficiently

## Key Visualizations

- Monthly sales trend (line chart)
- Category-wise sales share (donut chart)
- Sub-category sales breakdown (bar chart)
- Monthly profit trend (line chart)
- Category-wise profit share (donut chart)
- Sub-category profit breakdown (bar chart)
- Sales vs. Profit by customer segment (grouped bar chart)

## Tools & Technologies

Python, Pandas, Plotly Express, Plotly Graph Objects

## Future Improvements

- Add year-over-year comparison if multi-year data is available
- Identify underperforming sub-categories (high sales, low profit) for targeted investigation
- Build an interactive dashboard (Power BI/Tableau) version for non-technical stakeholders
