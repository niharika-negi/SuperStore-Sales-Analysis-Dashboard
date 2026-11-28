# 📊 SuperStore Sales Analysis | Power BI

## 📌 Project Overview

This project presents an interactive Power BI dashboard designed to analyze SuperStore sales performance, product distribution, regional sales, and profitability.

The dashboard transforms raw sales data into meaningful business insights through data cleaning, DAX calculations, data modeling, and interactive visualizations.

## 🎯 Project Objectives

- Analyze overall sales performance.
- Identify top revenue-generating products.
- Compare sales across different regions and categories.
- Analyze sales trends over time.
- Understand the relationship between sales and profit.
- Support data-driven business decision-making.

## 📂 Dataset Description

| Attribute | Description |
|-----------|-------------|
| Dataset | SuperStore Sales Dataset |
| Total Records | Approximately 5,900 |
| Data Period | 2019–2020 |
| Categories | Furniture, Office Supplies, Technology |
| Regions | Central, East, South, West |

### Key Dataset Attributes

- Order ID
- Order Date
- Ship Date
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
- Business Intelligence

## 🔄 Project Workflow

1. Data Importing
2. Data Cleaning and Preprocessing
3. Data Transformation using Power Query
4. Data Modeling and Table Relationships
5. Creating Calculated Columns and DAX Measures
6. Creating Interactive Visualizations
7. Applying Filters and Slicers
8. Dashboard Designing and Formatting
9. Business Insights and Analysis

## 🧹 Data Cleaning & Transformation

The dataset was prepared using Power Query Editor through various data transformation techniques:

- Removing duplicate and blank records
- Handling missing values
- Changing column data types
- Trimming unnecessary spaces
- Changing text case
- Splitting and merging columns
- Extracting date components
- Filtering unwanted records
- Preparing structured data for analysis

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

| Visualization | Purpose |
|---------------|---------|
| KPI Cards | Display key sales metrics |
| Bar Chart | Compare product-wise sales |
| Category Pie Chart | Analyze category-wise sales contribution |
| Region Pie Chart | Compare regional sales distribution |
| Line Chart | Analyze sales trends over time |
| Product Pie Chart | Analyze sales distribution across selected products |
| Scatter Chart | Analyze the relationship between sales and profit |
| Table | Display top-performing products and sales values |
| Slicers | Enable interactive data filtering |

## 🖥️ Dashboard Preview

### 1. Overall Sales Analysis Dashboard

The dashboard provides a comprehensive overview of sales performance, product distribution, regional sales, and profitability.

![SuperStore Sales Analysis Dashboard](./sales%20dashboard.png)

### 2. Interactive Dashboard – Category Filter

The dashboard allows users to filter data by region, category, and order date.

The following dashboard demonstrates the results after selecting the Office Supplies category.

![Filtered Dashboard](./Filtered_Dashboard.png)

## 📈 Key Performance Indicators

| KPI | Value |
|-----|-------|
| Total Sales | 1.57M |
| Average Sales | 265.34 |
| Sales by Category (Defined Measure) | 470.59K |
| Sales in North America (Defined Measure) | 450.23K |

## 💡 Key Insights

- Total sales revenue is approximately 1.57 million.
- The average sales value is 265.34.
- Office Supplies is the highest revenue-generating category, contributing approximately 41% of total sales.
- The West region contributes the highest share of total sales, at approximately 33%.
- The South region has the lowest sales contribution.
- Product-wise analysis identifies leading revenue-generating products.
- Sales trends show fluctuations and multiple peaks throughout the selected period.
- Higher sales do not always guarantee higher profits.
- Interactive filters enable detailed analysis of specific regions, categories, and time periods.

## 🎛️ Interactive Filtering

The dashboard includes three interactive slicers:

- **Region:** Filters sales according to geographical regions.
- **Category:** Filters Furniture, Office Supplies, and Technology.
- **Order Date:** Filters sales within a selected date range.

These slicers dynamically update connected visualizations and provide a more detailed view of business performance.

## 💼 Business Applications

- Retail Sales Analysis
- Product Performance Monitoring
- Regional Sales Comparison
- Profitability Analysis
- Inventory and Product Planning
- Sales Strategy Development
- Data-Driven Decision-Making

## 📁 Repository Structure

```text
SuperStore-Sales-Analysis-Dashboard/
│
├── SuperStore Sales Analysis.pbix
├── SuperStore Sales DataSet.csv
├── SuperStore_Clean.csv
├── sales dashboard.png
├── Filtered_Dashboard.png
└── README.md
```

## ▶️ How to Run the Project

1. Download or clone this repository.
2. Install Microsoft Power BI Desktop.
3. Open the SuperStore Sales Analysis.pbix file.
4. Update the dataset source path if required.
5. Refresh the dataset.
6. Explore the dashboard using interactive slicers and visualizations.

## 🚀 Future Enhancements

- Sales Forecasting
- Customer Segmentation
- Profit Margin Analysis
- Year-over-Year Growth Analysis
- Automated Data Refresh
- Advanced Business Analytics

## 📚 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Data Transformation
- DAX Calculations
- Data Modeling
- Dashboard Development
- Business Intelligence
- Analytical Thinking
- Data Storytelling

## 📝 Conclusion

This project demonstrates the practical application of Power BI, Power Query, DAX, and interactive data visualization to transform raw sales data into actionable business insights.

The dashboard provides an effective way to monitor sales performance, identify business trends, and support informed decision-making.

## 👩‍💻 Author

**Niharika Negi**

---

⭐ If you find this project useful, feel free to star this repository.
