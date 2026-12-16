# Week 4 – Sales Analytics Capstone Project

## Project Overview

This project focuses on analyzing sales performance using data analytics techniques. It uses the official Week 4 sample dataset to perform data cleaning, exploratory data analysis (EDA), sales prediction using regression, and interactive dashboard development.

The objective is to identify important business trends, understand product and regional performance, evaluate profitability, and provide data-driven recommendations to support business decisions.

## Tools and Technologies

- **Python:** Data cleaning, analysis, visualization and regression modelling
- **Pandas & NumPy:** Data manipulation and preprocessing
- **Matplotlib & Seaborn:** Data visualization
- **Scikit-learn:** Random Forest Regression
- **Excel:** Analysis workbook and summarized business metrics
- **Power BI:** Interactive sales performance dashboard
- **Jupyter Notebook / Google Colab:** Python development environment

## Project Workflow

### 1. Data Cleaning and Preprocessing
- Inspected the dataset structure and data types.
- Checked for missing values and duplicate records.
- Handled missing Discount Band values using a documented rule.
- Standardized column names and prepared the dataset for analysis.
- Retained all 700 records.

### 2. Exploratory Data Analysis (EDA)
Analyzed:
- Sales performance by country.
- Product-wise sales performance.
- Profitability across business segments.
- Monthly sales trends.
- Discounts and their relationship with sales and profit.

### 3. Regression Modelling

A Random Forest Regression model was developed to predict sales using relevant business features.

**Model evaluation results:**

| Metric | Result |
|---|---:|
| MAE | 11,262.39 |
| RMSE | 29,239.32 |
| R² Score | 0.985 |

These results are based on the project's test split and should not be interpreted as guaranteed future forecasting accuracy.

### 4. Power BI Dashboard

An interactive dashboard was developed to present key business metrics and trends.

Dashboard components:
- Total Sales
- Total Profit
- Units Sold
- Profit Margin
- Monthly Sales Trend
- Sales by Country
- Sales by Product
- Profit by Segment
- Interactive filters for Year, Country, Segment and Product

## Key Business Findings

- **Total Sales:** 118,726,350.26
- **Total Profit:** 16,893,702.26
- **Total Units Sold:** 1,125,806
- **Total Discounts:** 9,205,248.24
- **Profit Margin:** 14.23%
- **Top-performing Country:** United States of America
- **Top-performing Product:** Paseo
- **Top-performing Segment:** Government

## Business Recommendations

1. Study the sales strategies contributing to strong performance in the United States.
2. Analyze the factors driving Paseo's sales and explore opportunities to improve other product categories.
3. Review segment-wise profitability to identify opportunities for better resource allocation.
4. Monitor discount strategies to balance sales growth and profit margins.
5. Use monthly sales trends to support inventory and business planning.

## Project Deliverables

- Python EDA and Regression Notebook (`.ipynb`)
- Cleaned Dataset (`.csv`)
- Excel Analysis Workbook (`.xlsx`)
- Power BI Dashboard (`.pbix`)
- Stakeholder Insights Report (`.pdf`)
- Supporting analysis files and visualizations

## Conclusion

This project demonstrates an end-to-end data analytics workflow, from raw data preparation and exploratory analysis to regression modelling and interactive business reporting. The findings provide insights into sales performance, profitability and opportunities for improved business decision-making.

**Project:** Skillnexis Data Analytics – Week 4 Capstone  
**Focus:** Sales Analysis, Regression Modelling and Business Intelligence
