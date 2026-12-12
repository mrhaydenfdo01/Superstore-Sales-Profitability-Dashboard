# Superstore Sales & Profitability Dashboard

## Project Overview

An interactive Power BI dashboard developed to analyze Superstore retail sales, customer segments, regional performance, product profitability, and discount patterns from 2014 to 2017.

This project was completed as part of Task 02 – Data Visualization and Storytelling for a Data Analyst Internship.

## Project Objectives

- Analyze overall sales and profitability.
- Identify monthly sales trends and seasonal patterns.
- Evaluate regional sales performance.
- Understand customer segment contributions.
- Identify profitable and loss-making product categories.
- Explore the relationship between discounts and profit.
- Provide actionable business recommendations.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset
- GitHub

## Dataset

- Dataset: Sample Superstore
- Total Records: 9,994
- Total Variables: 21
- Period: 2014–2017

## Data Cleaning & Preparation

- Corrected column data types.
- Converted dates using the appropriate locale.
- Checked missing values and data quality.
- Checked unique Row IDs.
- Preserved negative profit values for loss analysis.
- Formatted currency and percentage values.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $2.30 Million |
| Total Orders | 5,009 |
| Total Profit | $286K |
| Profit Margin | 12.47% |

## DAX Measures

```dax
Total Sales = SUM('Sample - Superstore'[Sales])

Total Profit = SUM('Sample - Superstore'[Profit])

Total Orders = DISTINCTCOUNT('Sample - Superstore'[Order ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)

Total Orders Display = FORMAT([Total Orders], "#,##0")

Discount (%) = AVERAGE('Sample - Superstore'[Discount])

Profit ($) = SUM('Sample - Superstore'[Profit])
```

## Dashboard Preview

### 1. Home Page

Interactive navigation menu providing access to all analytical pages.

![Home Page](Home.png)

### 2. Sales Overview

- Total Sales, Orders, Profit and Profit Margin
- Monthly sales trend
- Interactive Region, Category, Segment and Year slicers
- Key business insights

![Sales Overview](Sales%20Overview.png)

### 3. Sales Analysis

- Regional sales performance
- Customer segment contribution
- Gradient-based conditional formatting
- Regional and customer insights

![Sales Analysis](Sales%20Analysis.png)

### 4. Profitability Analysis

- Profit by product category
- Profit by product sub-category
- Discount vs. Profit scatter chart
- Positive and negative profit visualization
- Business recommendations

![Profitability Analysis](Profitability.png)

## Key Business Insights

- Superstore generated approximately $2.30M in sales.
- The overall profit margin was 12.47%.
- The West region recorded the highest sales, approximately $725K.
- The Consumer segment contributed 50.56% of total revenue.
- Technology was the most profitable category, generating approximately $145K.
- Tables recorded the largest sub-category loss, approximately $18K.
- Higher discounts were associated with losses on several transactions.

## Business Recommendations

- Review discount strategies to improve profitability.
- Investigate pricing and costs of loss-making products.
- Explore growth opportunities in lower-performing regions.
- Monitor monthly sales trends for better business planning.
- Focus on profitable product categories and customer segments.

## Dashboard Features

- Interactive slicers
- Dynamic KPI cards
- Page navigation buttons
- Conditional formatting
- Gradient-based bar charts
- Consistent navy blue and emerald green theme
- Business insights and data storytelling

## Project Files

- Power BI Dashboard (.pbix)
- Sample Superstore Dataset (.csv)
- Dashboard Report (.pdf)
- Dashboard Screenshots (.png)

[View Dashboard PDF](Superstore%20Dashboard.pdf)

## Skills Demonstrated

- Data Cleaning
- Data Visualization
- Business Intelligence
- DAX
- Exploratory Data Analysis
- Dashboard Design
- Business Analysis
- Data Storytelling

## Conclusion

This project demonstrates how raw retail sales data can be transformed into meaningful business insights using Power BI. The interactive dashboard supports data-driven decision-making by highlighting sales performance, customer contributions, profitability patterns and potential areas for improvement.

## Acknowledgments

- Elevate Labs – Data Analyst Internship
- Sample Superstore Dataset
- Lucide Icons – Navigation icons
