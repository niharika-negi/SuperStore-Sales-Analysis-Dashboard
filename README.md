
# 📊 SuperStore Sales Analysis | Power BI

## 📌 Project Overview

This project presents an interactive Power BI dashboard designed to analyze SuperStore sales performance, product distribution, regional sales, and profitability.

The dashboard provides meaningful insights into business performance and supports data-driven decision-making through interactive visualizations, DAX measures, and dynamic filters.

## 🎯 Project Objectives

- Analyze overall sales performance.
- Identify top revenue-generating products.
- Compare sales across different regions and categories.
- Analyze sales trends over time.
- Understand the relationship between sales and profit.
- Develop an interactive business intelligence dashboard.

## 📂 Dataset Description

- Dataset: SuperStore Sales Dataset
- Total Records: 5,900
- Data Period: 2019–2020
- Categories: Furniture, Office Supplies, Technology
- Regions: Central, East, South, West

### Key Attributes

- Order ID
- Order Date
- Customer Name
- Product Name
- Category
- Sub-Category
- Region
- Sales
- Profit
- Quantity

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Data Modeling
- Data Cleaning and Transformation
- Data Visualization

## 🔄 Project Workflow

1. Data Importing
2. Data Cleaning and Preprocessing
3. Data Transformation using Power Query
4. Data Modeling and Relationships
5. Creating Calculated Columns and DAX Measures
6. Designing Interactive Visualizations
7. Applying Filters and Slicers
8. Dashboard Development
9. Business Insights and Analysis

## 📐 DAX Measures

### Total Sales

```dax
Total Sales =
SUM('SuperStore Sales DataSet'[Sales])
```

### Average Sales

```dax
Average Sales =
AVERAGE('SuperStore Sales DataSet'[Sales])
```

Additional calculations include category-specific sales, regional sales, and profit analysis.

## 📊 Dashboard Features

- KPI Cards for key sales metrics
- Product-wise Sales Analysis
- Category-wise Sales Distribution
- Region-wise Sales Analysis
- Sales Trend by Order Date
- Sales Distribution Across Products
- Sales vs Profit Scatter Chart
- Top Products Table
- Interactive Region, Category and Date Slicers

## 🖥️ Dashboard Preview

### Overall Sales Dashboard

![SuperStore Sales Dashboard](dashboard.png)

### Interactive Dashboard – Category Filter

The dashboard dynamically updates its connected visualizations when a category is selected.

![Filtered Dashboard](Filtered_Dashboard.png)

## 📈 Key Insights

| Metric | Result |
|--------|--------|
| Total Sales | 1.57M |
| Average Sales | 265.34 |
| Highest Revenue Category | Office Supplies |
| Highest Sales Region | West |
| Lowest Sales Region | South |

- Office Supplies contributes approximately 41% of total sales.
- The West region contributes the highest share of sales.
- The South region has the lowest sales contribution.
- Product-wise analysis identifies leading revenue-generating products.
- Sales trends reveal fluctuations and multiple sales peaks over time.
- Higher sales do not always result in higher profits.
- Interactive slicers enable detailed analysis of selected categories, regions and time periods.

## 💼 Business Applications

- Retail Sales Analysis
- Product Performance Monitoring
- Regional Sales Comparison
- Profitability Analysis
- Inventory and Product Planning
- Business Decision-Making

## 📁 Repository Structure

```text
SuperStore-Sales-Analysis/
│
├── SuperStore_Sales_Dashboard.pbix
├── SuperStore_Sales_Dataset.csv
├── Dashboard.png
├── Filtered_Dashboard.png
├── Dashboard_Report.pdf
└── README.md
```

## 🚀 Future Enhancements

- Sales Forecasting
- Customer Segmentation
- Profit Margin Analysis
- Year-over-Year Growth Analysis
- Automated Data Refresh

## 📝 Conclusion

This project demonstrates the practical application of Power BI, Power Query, DAX, data modeling, and interactive data visualization to transform raw sales data into meaningful business insights.

## 👩‍💻 Author

**Niharika Negi**


⭐ If you find this project useful, feel free to star this repository.
